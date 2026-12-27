# FastAPI 連線工作階段（Connection Session）單例設定指南

- 報告編號：01099
- 撰寫日期：2026-12-25
- 語言：繁體中文（台灣）

## 摘要

本報告說明如何在 FastAPI 中為資料庫連線、工作階段（session）、HTTP 用戶端等需要長期存在且可共享的資源設計單例（singleton）。核心結論是：**共享資源（例如 engine 與連線池）應以應用程式 lifespan 為生命週期，每個 worker 行程建立一次；但資料庫 session 不應跨請求共享，而應每個請求各自建立一個，並透過 `yield` 依賴注入取得**。[^fastapi-sql][^sqlalchemy-session] FastAPI 自 0.166.0（2026-12-09）起提供 `Depends(..., scope="lifespan")` 的官方寫法[^fastapi-release]；較舊版本可用 `FastAPI(lifespan=...)` 搭配 `app.state` 達成相同效果。[^fastapi-lifespan][^starlette-lifespan]

## 1. 背景與名詞定義

- **FastAPI**：以 Python 型別提示為基礎的 Web 框架，內建依賴注入（dependency injection，DI）機制。[^fastapi-repo]
- **依賴注入**：端點函式以參數宣告所需資源，由 FastAPI 在執行時解析並注入；同一個請求內相同的依賴只會被呼叫一次並快取結果。[^fastapi-deps]
- **ASGI lifespan**：ASGI 規範定義的應用程式啟動與關閉階段協定；伺服器在開始接收請求前觸發啟動事件，並在關閉所有連線後觸發關閉事件。[^asgi-lifespan]
- **工作階段（session）**：以 SQLAlchemy 為例，`Session` 與 `AsyncSession` 是可變、有狀態的物件，代表單一資料庫交易，並在需要時向連線池借用連線。[^sqlalchemy-session]
- **單例**：本報告指的是「在一個應用程式生命週期內只建立一次的共享實例」，而不是跨越多個 worker 行程的行程級單例。[^fastapi-lifespan]

## 2. 核心觀念：三層生命週期

FastAPI 的資源管理應分為三層：應用程式 lifespan、請求（request）、交易（transaction）。

```mermaid
flowchart TD
    A["啟動 worker 行程"] --> B["FastAPI 執行 lifespan 依賴的 startup 階段"]
    B --> C["建立 AsyncEngine 與 async_sessionmaker，作為單例"]
    C --> D["開始接收請求"]
    D --> E["每個請求建立一個 AsyncSession"]
    E --> F["端點以 SessionDep 注入並執行查詢與交易"]
    F --> G["請求結束，session 關閉，連線歸還連線池"]
    G --> D
    D --> H["應用程式關閉"]
    H --> I["lifespan cleanup，await engine.dispose"]
```

- **Engine 與連線池**：整個應用程式共用一個 `engine` 物件，它負責持有資料庫連線。[^fastapi-sql]
- **Session**：每個請求各自建立一個 session；FastAPI 文件明確指出，以 `yield` 依賴提供新 session 可確保每個請求只有一個 session。[^fastapi-sql]
- **請求內快取**：FastAPI 的依賴快取只保證同一個請求內不重複呼叫；它不會讓依賴跨請求變成單例。[^discussion8054]

## 3. 方法 A：lifespan dependency（推薦，FastAPI 0.166.0 以上）

FastAPI 官方文件建議以 `Depends(..., scope="lifespan")` 建立跨請求共享的資源：依賴在啟動時呼叫一次，值在應用程式整個生命週期內可用，並在關閉時執行 `yield` 後的清理程式碼。[^fastapi-lifespan]

`scope` 參數自 FastAPI 0.121.0（2025-11-03）開始支援；`scope="lifespan"` 則於 0.166.0（2026-12-09）加入。[^fastapi-release]

```python
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends, FastAPI
from sqlalchemy.ext.asyncio import (
    AsyncEngine,
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)

DATABASE_URL = "postgresql+asyncpg://user:password@localhost/dbname"


async def get_engine() -> AsyncIterator[AsyncEngine]:
    engine = create_async_engine(
        DATABASE_URL,
        pool_pre_ping=True,
        pool_recycle=1800,
    )
    try:
        yield engine
    finally:
        await engine.dispose()


async def get_sessionmaker(
    engine: Annotated[AsyncEngine, Depends(get_engine, scope="lifespan")],
) -> AsyncIterator[async_sessionmaker[AsyncSession]]:
    yield async_sessionmaker(engine, expire_on_commit=False)


SessionMakerDep = Annotated[
    async_sessionmaker[AsyncSession],
    Depends(get_sessionmaker, scope="lifespan"),
]


async def get_session(
    sessionmaker: SessionMakerDep,
) -> AsyncIterator[AsyncSession]:
    async with sessionmaker() as session:
        yield session


SessionDep = Annotated[AsyncSession, Depends(get_session)]

app = FastAPI()


@app.get("/items")
async def read_items(session: SessionDep):
    result = await session.execute(...)
    return result.scalars().all()
```

重點如下：

- `get_engine` 與 `get_sessionmaker` 是 `lifespan` 範圍，啟動時建立一次，關閉時清理。[^fastapi-lifespan]
- `get_session` 是預設的 `request` 範圍；有 `yield` 且未指定 scope 時，預設即為 `request`，每個請求各自取得新的 `AsyncSession`。[^fastapi-yield]
- `request` 範圍的依賴可以依賴 `lifespan` 範圍的依賴；反之不行，`lifespan` 依賴只能依賴其他 `lifespan` 依賴。[^fastapi-yield]
- `scope="function"` 會在端點函式結束後、回應送出前清理；`scope="request"` 在回應送出後清理；`scope="lifespan"` 在應用程式關閉時清理。[^fastapi-yield]

## 4. 方法 B：lifespan context manager 與 app.state（相容舊版）

在 FastAPI 0.166.0 之前，或想沿用 Starlette 低階介面時，可用 `@asynccontextmanager` 定義 lifespan，並把共享資源掛在 `app.state`。[^fastapi-lifespan][^starlette-lifespan]

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI, Request
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine


@asynccontextmanager
async def lifespan(app: FastAPI):
    engine = create_async_engine(DATABASE_URL)
    app.state.engine = engine
    app.state.sessionmaker = async_sessionmaker(engine, expire_on_commit=False)
    try:
        yield
    finally:
        await engine.dispose()


app = FastAPI(lifespan=lifespan)


async def get_session(request: Request) -> AsyncIterator[AsyncSession]:
    async with request.app.state.sessionmaker() as session:
        yield session


SessionDep = Annotated[AsyncSession, Depends(get_session)]
```

重點如下：

- `yield` 之前是啟動邏輯，之後是關閉邏輯；Starlette 在 lifespan 執行完成前不會開始處理請求。[^starlette-lifespan]
- `app.state` 以屬性儲存方式使用，例如 `app.state.sessionmaker = ...`，不是 `app.state["sessionmaker"] = ...`。[^starlette-apps][^discussion8054]
- `app.state` 是整個應用程式共用的同一個狀態物件，不會隨請求改變。[^fastapi-api]
- Starlette 也支援從 lifespan 回傳 state 字典，並以 `request.state` 存取；請求收到的 state 是 lifespan state 的淺層複本。[^starlette-lifespan]
- `@app.on_event("startup")` 與 `@app.on_event("shutdown")` 已棄用，官方建議改用 lifespan 依賴或 lifespan context manager。[^fastapi-lifespan]

## 5. 方法 C：`@lru_cache` 或模組層級單例（僅限無清理需求的設定物件）

若資源是純設定資料、無需非同步清理，也不涉及跨執行緒共享可變狀態，可以使用 `@lru_cache`：

```python
from functools import lru_cache


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

官方文件對此的說明是：`@lru_cache` 讓 `Settings()` 只在第一次呼叫時建立，之後重複使用同一物件；這種行為幾乎像全域變數，但仍可透過依賴覆写（`dependency_overrides`）在測試中替換。[^fastapi-settings]

限制如下：

- `lru_cache` 保證快取資料結構本身執行緒安全，但不保證函式本體只被執行一次；在併發情況下，可能有多個執行緒同時進入函式本體。[^python-lru]
- `lru_cache` 沒有清理或關閉掛鉤，不適合需要 `close()`、`aclose()` 或 `dispose()` 的資源。[^python-lru][^discussion8054]
- 社群討論指出，LRU 快取或一般單例模式適合設定等資料物件，但資源型物件需要關閉，尤其非同步資源需要清理，且通常不設計為跨執行緒或任務共享；lifespan context manager 與 `request.state` 較適合這類情境。[^discussion8054]

## 6. 為何資料庫 Session 不應做成跨請求單例

- SQLAlchemy 官方文件指出，`Session` 是可變、有狀態的物件，代表單一資料庫交易，不能跨執行緒或 asyncio 任務共享；其併發模型是 Session per thread、AsyncSession per task。[^sqlalchemy-session]
- `AsyncSession` 只是 `Session` 的薄代理，同樣不應在多個 asyncio 任務中共享單一實例。[^sqlalchemy-session]
- `Session.close()` 會移除所有 ORM 物件並釋放交易與連線資源；連線回到連線池時，交易狀態會被 rollback。官方建議以 context manager 或明確呼叫 `close()` 限制 session 的範圍。[^sqlalchemy-session]
- 非同步使用時，官方建議設定 `expire_on_commit=False`，避免 commit 後存取已過期屬性而觸發隱式同步 I/O。[^sqlalchemy-asyncio]
- `AsyncEngine.dispose()` 是 awaitable；在 asyncio 環境中若未明確 dispose，可能出現連線警告。[^sqlalchemy-asyncio]
- FastAPI 的請求內依賴快取讓同一個請求中的多個子依賴共用同一個 session，但不會把 session 提升為跨請求單例。[^fastapi-sql][^discussion8054]

## 7. 多 worker 與部署注意事項

- 若使用多個 worker 行程，每個 worker 都有自己的 lifespan 依賴實例，例如各自的 HTTP client 與連線池。[^fastapi-lifespan]
- ASGI lifespan 規範指出，lifespan 在每個處理請求的事件迴圈執行一次；在多行程環境中，每個行程各自收到 lifespan 事件；且 lifespan 與請求必須在同一個事件迴圈中執行，以避免跨迴圈共享資料庫連線池等物件。[^asgi-lifespan]
- 因此，行程記憶體中的單例無法跨 worker 共享；若需要跨 worker 共享狀態，應使用資料庫或外部快取等外部共享儲存，而非依賴行程內全域變數。[^fastapi-lifespan][^asgi-lifespan]
- 若在 async 端點中呼叫阻塞式同步 I/O，會阻塞事件迴圈；同步 SDK 應改用執行緒池或改為非同步版本。[^fastapi-best]

## 8. 測試方式

使用 Starlette 的 `TestClient` 時，應以 context manager 形式啟動，以確保 lifespan 在進入時執行、離開時清理。[^starlette-lifespan]

```python
from fastapi.testclient import TestClient

with TestClient(app) as client:
    response = client.get("/items")
    assert response.status_code == 200
```

若使用 `@lru_cache` 建立的設定依賴，仍可用 `app.dependency_overrides` 在測試中覆寫。[^fastapi-settings]

## 9. 選型建議與檢查清單

- 資料庫 engine 與連線池、HTTP client、機器學習模型：使用 lifespan 單例，亦即 `Depends(..., scope="lifespan")` 或 `lifespan` 搭配 `app.state`。[^fastapi-lifespan]
- 資料庫 Session：每個請求建立一個，使用 `yield` 依賴注入。[^fastapi-sql]
- 設定物件：`@lru_cache` 或 lifespan 皆可；需要測試覆寫時 `@lru_cache` 較方便。[^fastapi-settings]
- 交易邊界：在端點或服務層內以 `session.begin()`、`commit()`、`rollback()` 明確控制。[^sqlalchemy-session]
- 釋放資源：在 lifespan 的 shutdown 階段執行 `await engine.dispose()` 或關閉 client。[^sqlalchemy-asyncio]
- 多 worker：確認每個 worker 各自建立資源，並計算連線池上限。[^fastapi-lifespan][^asgi-lifespan]
- 測試：以 `with TestClient(app) as client:` 觸發 lifespan。[^starlette-lifespan]

## 註腳

[^fastapi-sql]: FastAPI. (n.d.). *SQL (Relational) Databases* [Living documentation]. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/tutorial/sql-databases/
[^sqlalchemy-session]: SQLAlchemy. (2026-12-04). *Session Basics* (Version 2.0.59) [Living documentation]. https://docs.sqlalchemy.org/en/20/orm/session_basics.html
[^fastapi-release]: FastAPI. (n.d.). *Release notes* [Living documentation]. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/release-notes/
[^fastapi-lifespan]: FastAPI. (n.d.). *Lifespan dependencies* [Living documentation]. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/advanced/lifespan/
[^starlette-lifespan]: Starlette. (n.d.). *Lifespan* [Living documentation]. Retrieved 2026-12-25, from https://starlette.dev/lifespan/
[^fastapi-repo]: FastAPI. (n.d.). *fastapi/fastapi* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/fastapi/fastapi
[^fastapi-deps]: FastAPI. (n.d.). *Dependencies* [Living documentation]. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/tutorial/dependencies/
[^asgi-lifespan]: ASGI. (2019-03-20). *Lifespan Protocol* (Version 2.0). https://asgi.readthedocs.io/en/latest/specs/lifespan.html
[^discussion8054]: dmontagu. (2019-09-04). *Dependency Injection - Singleton?* [Online forum discussion]. GitHub. https://github.com/fastapi/fastapi/discussions/8054
[^fastapi-yield]: FastAPI. (n.d.). *Dependencies with yield* [Living documentation]. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/
[^starlette-apps]: Starlette. (n.d.). *Applications* [Living documentation]. Retrieved 2026-12-25, from https://starlette.dev/applications/
[^fastapi-api]: FastAPI. (n.d.). *FastAPI class reference* [Living documentation]. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/reference/fastapi/
[^fastapi-settings]: FastAPI. (n.d.). *Settings and Environment Variables* [Living documentation]. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/advanced/settings/
[^python-lru]: Python Software Foundation. (n.d.). *functools: lru_cache* [Living documentation]. Retrieved 2026-12-25, from https://docs.python.org/3/library/functools.html#functools.lru_cache
[^sqlalchemy-asyncio]: SQLAlchemy. (2026-12-04). *Asyncio Extension* (Version 2.0.59) [Living documentation]. https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
[^fastapi-best]: Zhanymkanov, V. (n.d.). *FastAPI Best Practices* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/zhanymkanov/fastapi-best-practices
