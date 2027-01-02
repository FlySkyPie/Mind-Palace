# FastAPI 專案結構最佳實踐研究報告

## 摘要

本報告彙整 FastAPI 官方文件與三個具代表性的社群專案（`fastapi-best-practices`、`full-stack-fastapi-template`、`FastAPI Best Architecture`），比較其專案目錄、分層、路由、設定、資料庫工作階段、測試與部署慣例，並提出可操作的目錄骨架與檢查清單。核心結論是：**FastAPI 沒有單一「官方標準結構」，只有官方在「大型應用」教學中示範的最小多檔結構；實務上應依專案規模，在「依檔案類型分層」與「依領域（domain）分層」之間選擇，並以 `APIRouter`、`Depends`、`pydantic-settings` 與 `lifespan` 作為共通的骨架原則**[^official-bigger][^best-practices][^fullstack][^fba]。

---

## 1. 研究範圍與方法

本報告聚焦下列問題：

1. FastAPI 官方對「較大型應用程式」建議的檔案結構與 `APIRouter` 用法。
2. 社群主流的三種結構範式：功能／領域導向、分層式全端模板、三層企業架構。
3. 設定管理、生命週期（lifespan）、資料庫非同步工作階段、測試、遷移與部署的建議做法。
4. 這些建議的適用範圍、取捨與常見反模式。

資料來源為 FastAPI 官方文件、SQLAlchemy 官方文件、PyPI 版本資訊，以及 GitHub 上的三個開源專案（含星數與最近更新狀態）。所有事實陳述均附註腳；對於訓練資料中可能過時的內容，本報告一律以線上查得的資料為準[^fastapi-pypi][^template-repo][^fba-repo][^zhanymkanov-repo]。

---

## 2. FastAPI 官方建議的結構

### 2.1 「大型應用」的最小多檔結構

官方文件在 *Bigger Applications - Multiple Files* 章節示範下列結構[^official-bigger]：

```
.
└── app
    ├── __init__.py
    ├── main.py
    ├── dependencies.py
    ├── routers
    │   ├── __init__.py
    │   ├── items.py
    │   └── users.py
    └── internal
        ├── __init__.py
        └── admin.py
```

官方強調每個目錄都必須有 `__init__.py` 才能被視為 Python 套件，且模組可用 `import app.main`、`import app.routers.items` 的形式匯入[^official-bigger]。

### 2.2 `APIRouter` 的組織原則

- `APIRouter` 被官方描述為「迷你版 `FastAPI` 類別」，接受與 `FastAPI` 相同的參數（`prefix`、`tags`、`dependencies`、`responses` 等）[^official-bigger]。
- 路由器層級的 `prefix` 不可包含結尾斜線；`tags`、`dependencies`、`responses` 會與單一路由層級的設定合併，而非覆蓋[^official-bigger]。
- 路由器可以透過 `router.include_router(other_router)` 相互嵌套，且在加入主應用前或後皆可執行[^official-bigger]。
- 在 `main.py` 中匯入子模組而非直接匯入 `router` 變數（例如 `from .routers import items, users`），可避免多個路由器同名的衝突[^official-bigger]。
- `app.include_router()` 可在加入時覆寫 `prefix`、`tags`、`dependencies`、`responses`，而不需修改原始路由器；同一路由器也能以不同前綴重複加入（例如 `/api/v1` 與 `/api/latest`）[^official-bigger]。

```mermaid
flowchart LR
    A["app/routers/users.py<br/>router = APIRouter()"] --> C["app/main.py<br/>app.include_router(users.router)"]
    B["app/routers/items.py<br/>router = APIRouter(prefix='/items')"] --> C
    D["app/internal/admin.py<br/>router = APIRouter()"] -->|"prefix='/admin',<br/>dependencies=[Depends(get_token_header)]"| C
    C --> E["FastAPI 實例<br/>單一 OpenAPI 結構"]
```

### 2.3 模組層級的依賴與設定

官方示範將共用依賴放在 `app/dependencies.py`，再以相對匯入（`from ..dependencies import ...`）取用；全域依賴則宣告於 `FastAPI(dependencies=[...])`，並與路由器層級依賴合併[^official-bigger]。

設定管理方面，官方建議：

- 以 `pydantic-settings` 的 `BaseSettings` 建立 `Settings` 類別，透過型別註記與預設值宣告設定[^official-settings]。
- 以 `SettingsConfigDict(env_file=".env")` 讀取 dotenv 檔[^official-settings]。
- 以 `@lru_cache` 包裝 `get_settings()` 依賴，避免每個請求重讀設定檔，同時保留以 `app.dependency_overrides` 覆寫的能力[^official-settings]。
- 官方明確偏好「依賴注入＋`lru_cache`」而非「模組層級全域 `settings = Settings()`」，因為前者較易測試[^official-settings]。

### 2.4 專案入口設定

官方文件建議在 `pyproject.toml` 宣告入口，讓 `fastapi dev` 與其他工具能自動找到應用[^official-bigger]：

```toml
[tool.fastapi]
entrypoint = "app.main:app"
```

### 2.5 應用生命週期（lifespan）

官方已將 `@app.on_event("startup")` 與 `@app.on_event("shutdown")` 標記為棄用，改推 `lifespan` 非同步上下文管理器，或較新的 `Depends(..., scope="lifespan")` 生命週期依賴[^official-lifespan]：

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # 啟動：建立連線池、載入模型
    yield
    # 關閉：釋放資源

app = FastAPI(lifespan=lifespan)
```

官方指出，若傳入 `lifespan` 處理器，舊的事件處理器會被完全略過；生命週期依賴適合資料庫連線池、HTTP 客戶端與機器學習模型，且每個 worker 行程會各自持有自己的實例[^official-lifespan]。

---

## 3. 社群主流結構範式比較

### 3.1 范式 A：領域導向（Domain-Driven）

`zhanymkanov/fastapi-best-practices`（約 18.4k 星）主張依「領域／功能」而非「檔案類型」分層，靈感來自 Netflix 的 Dispatch[^zhanymkanov-repo]。其骨架為[^zhanymkanov-repo]：

```
fastapi-project
├── alembic/
├── src/
│   ├── auth/
│   │   ├── router.py
│   │   ├── schemas.py
│   │   ├── models.py
│   │   ├── dependencies.py
│   │   ├── service.py
│   │   ├── config.py
│   │   ├── constants.py
│   │   ├── exceptions.py
│   │   └── utils.py
│   ├── posts/
│   ├── aws/
│   ├── config.py
│   ├── database.py
│   └── main.py
├── tests/
├── requirements/
└── alembic.ini
```

各檔案的職責定義如下[^zhanymkanov-repo]：

| 檔案 | 職責 |
| :--- | :--- |
| `router.py` | 該模組的所有端點 |
| `schemas.py` | Pydantic 模型 |
| `models.py` | SQLAlchemy 資料庫模型 |
| `service.py` | 商業邏輯 |
| `dependencies.py` | 路由依賴（驗證、認證） |
| `constants.py` | 模組常數與錯誤代碼 |
| `config.py` | 環境變數設定（pydantic-settings） |
| `exceptions.py` | 模組專屬例外 |
| `utils.py` | 非商業邏輯輔助函式 |

其優點是**高內聚、易於依領域擴充**；跨模組匯入時建議使用明確模組名稱（例如 `from src.auth import constants as auth_constants`）以提高可讀性[^zhanymkanov-repo]。

### 3.2 范式 B：分層式全端模板（官方維護）

`fastapi/full-stack-fastapi-template`（約 46.6k 星，最新版本 v0.12.0，發布於 2026-08-12，最近提交於 2026-12-31）為 FastAPI 團隊維護的官方全端模板[^template-repo]。其後端結構為[^template-repo]：

```
backend/
├── app/
│   ├── main.py
│   ├── models.py
│   ├── crud.py
│   ├── api/
│   │   ├── main.py          # 主路由器，前綴 /api/v1
│   │   ├── deps.py          # get_current_user、get_db 等依賴
│   │   └── routes/
│   │       ├── login.py
│   │       ├── users.py
│   │       ├── items.py
│   │       ├── private.py
│   │       └── utils.py     # 健康檢查
│   ├── core/
│   │   ├── config.py        # Pydantic Settings
│   │   ├── db.py            # engine 與 SessionDep
│   │   └── security.py      # 密碼雜湊、JWT
│   ├── alembic/
│   └── email-templates/
├── tests/
├── scripts/
├── Dockerfile
└── alembic.ini
```

特點是**技術分層明確**（`api` / `core` / `models` / `crud` / `tests`），且 API 統一掛在 `/api/v1` 之下，並使用 SQLModel 作為 ORM、Alembic 管理遷移、Pytest 進行後端測試[^template-repo]。此範式適合單一領域或中小型全端專案，不適合非常大的多領域後端，因為 `routes/`、`crud.py` 會隨功能增長而膨脹。

### 3.3 范式 C：三層企業架構（FastAPI Best Architecture）

`fastapi-practices/fastapi_best_architecture`（約 2,653 星，最新版本 v2.0.0 發布於 2026-11-13，最近推送於 2026-12-31，MIT 授權）採嚴格的 **API → Service → CRUD/DAO → Model** 三層架構[^fba-repo]。其目錄依工程關切點組織[^fba-docs]：

```
backend/
├── alembic/
├── app/
│   ├── admin/                     # 領域模組
│   │   ├── api/v1/sys/user.py
│   │   ├── crud/crud_dept.py
│   │   ├── model/                 # __init__.py 必須匯入所有模型
│   │   ├── schema/dept.py
│   │   ├── service/dept_service.py
│   │   ├── task/                  # Celery 任務
│   │   └── tests/
│   ├── common/                    # 共用快取、例外、分頁、統一回應
│   ├── core/
│   │   ├── conf.py                # 集中式 Settings
│   │   └── registrar.py           # 註冊快取、限流、中介層
│   ├── database/
│   │   ├── db.py                  # 非同步 session 依賴
│   │   └── redis.py
│   ├── middleware/
│   ├── plugin/
│   └── utils/
├── deploy/
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

其核心原則被文件總結為：「API 只負責接收與回傳，Service 只負責判斷與組織，CRUD 只負責資料存取」，且禁止 API 直接呼叫 CRUD，以免繞過商業驗證、快取失效與例外語意[^fba-docs]。資料庫依賴分為兩類：`CurrentSession`（唯讀）與 `CurrentSessionTransaction`（寫入，自動管理提交／回滾），交易邊界由 API 層控制而非 Service 層[^fba-docs]。此範式適合大型、多領域、需要 RBAC、JWT、Celery、國際化與外掛系統的企業級專案[^fba-repo]。

### 3.4 三種範式取捨

| 面向 | 領域導向（A） | 分層全端模板（B） | 三層企業架構（C） |
| :--- | :--- | :--- | :--- |
| 主要分層依據 | 領域／功能 | 技術類型 | 領域＋技術三層 |
| 適用規模 | 中大型多領域 | 中小型全端 | 大型企業應用 |
| 學習曲線 | 中 | 低 | 高 |
| 路由器組織 | 每領域一個 `router.py` | `api/routes/*.py` | `domain/api/v1/...` |
| 商業邏輯位置 | `service.py` | `crud.py` 與路由混合 | 獨立 `service/` |
| 代表專案星數 | 約 18.4k | 約 46.6k | 約 2.6k |
| 維護活躍度 | 活躍 | 官方維護，活躍 | 活躍，版本迭代快 |

### 3.5 選擇建議

```mermaid
flowchart TD
    A["專案規模？"] -->|"小型／原型"| B["單檔 main.py<br/>或官方最小多檔結構"]
    A -->|"中型／單一領域"| C["分層式<br/>api / core / models / tests"]
    A -->|"中大型／多領域"| D["領域導向<br/>src/domain/..."]
    A -->|"大型企業／多團隊"| E["三層架構<br/>api / service / crud / model"]
    C --> F["隨功能成長<br/>可再拆為領域"]
    D --> G["共用核心放 src/core"]
    E --> H["導入 RBAC、Celery、<br/>外掛與觀測性"]
```

---

## 4. 關鍵元件的最佳實踐

### 4.1 依賴注入作為驗證層

`fastapi-best-practices` 建議把請求驗證與商業前置檢查放進依賴，而非每個端點重複撰寫：例如驗證資料庫約束（Email 唯一性）、確認資源存在，並將依賴串接（`valid_post_id` → `parse_jwt_data` → `valid_owned_post`）[^zhanymkanov-repo]。要點包括：

- 依賴在單一請求內會被快取，重複使用時只呼叫一次[^zhanymkanov-repo]。
- 優先使用 `async` 依賴；同步依賴會線上程池中執行，帶來額外開銷[^zhanymkanov-repo]。
- 測試時以 `app.dependency_overrides` 覆寫，而非 monkeypatching[^zhanymkanov-repo][^official-testdeps]。

### 4.2 設定管理

- 以 `pydantic-settings` 的 `BaseSettings` 管理設定，忽略大小寫讀取環境變數[^official-settings]。
- 以 `@lru_cache` 快取 `get_settings()`，並保留 `dependency_overrides` 覆寫能力[^official-settings]。
- 對多領域專案，可採「每個模組各自一個 `BaseSettings`」而非單一全域設定，`fastapi-best-practices` 如此建議以降低模組間耦合[^zhanymkanov-repo]。
- 環境變數優先順序建議：系統環境變數 → `.env` 檔 → 程式預設值（fba 文件亦採此順序）[^fba-docs]。

### 4.3 非同步資料庫工作階段

SQLAlchemy 2.0 官方文件對非同步工作階段的建議如下[^sqlalchemy-asyncio]：

- 以 `create_async_engine()` 建立 `AsyncEngine`，方言需相容非同步（如 `asyncpg`、`aiosqlite`）[^sqlalchemy-asyncio]。
- 以 `async_sessionmaker(engine, expire_on_commit=False)` 建立工作階段工廠；`expire_on_commit=False` 為非同步下的推薦設定，避免提交後存取屬性觸發不允許的隱式 IO[^sqlalchemy-asyncio]。
- **每個請求／每個非同步任務使用獨立的 `AsyncSession`**，以 `async with` 確保自動關閉；不建議新專案使用 scoped session 模式（依賴可變全域狀態）[^sqlalchemy-asyncio]。
- 應用關閉時以 `await engine.dispose()` 釋放連線池，否則可能出現 `RuntimeError: Event loop is closed` 警告[^sqlalchemy-asyncio]。

與 FastAPI 的整合模式為：在 `lifespan` 建立引擎並於關閉時 dispose，再以請求層級依賴提供工作階段[^official-lifespan][^sqlalchemy-asyncio]：

```python
from collections.abc import AsyncGenerator
from typing import Annotated

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine(settings.database_url)
session_factory = async_sessionmaker(engine, expire_on_commit=False)

async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with session_factory() as session:
        yield session

SessionDep = Annotated[AsyncSession, Depends(get_session)]
```

值得注意的是，FastAPI 官方關聯式資料庫教學目前採用 **SQLModel 的同步 `Session` 與 `def` 端點**，示範以 `Depends(create_db_and_tables, scope="lifespan")` 建立資料表，而非直接示範 `AsyncSession`[^official-sql-db]。這反映官方教材偏向簡潔易懂，非同步 SQLAlchemy 的細節需參考 SQLAlchemy 官方文件與社群實踐[^sqlalchemy-asyncio]。

### 4.4 測試策略

官方與社群對測試的共識如下：

- 簡單同步測試使用 `fastapi.testclient.TestClient`，測試函式為一般 `def`[^official-async-tests]。
- 需要非同步操作（如非同步資料庫）時，改用 `httpx.AsyncClient` 搭配 `ASGITransport(app=app)`，並以 `@pytest.mark.anyio` 標記 `async def` 測試[^official-async-tests]。
- 若非同步測試需要啟動／關閉生命週期事件，可在外層包覆 `asgi-lifespan` 的 `LifespanManager`[^official-async-tests]。
- 依賴覆寫使用 `app.dependency_overrides[原依賴] = 覆寫`，並以 fixture 的 `yield` 在測試後執行 `clear()`，避免測試間洩漏[^official-testdeps]。
- 覆寫的鍵必須是 `Depends(...)` 中使用的**完全相同函式物件**，包裝器、lambda 或 partial 會靜默失效[^official-testdeps]。
- 測試目錄建議鏡射原始領域結構（`tests/auth/`、`tests/posts/`），並從第一天就使用非同步測試客戶端[^zhanymkanov-repo]。
- `fastapi-best-practices` 指出應避免使用已停止維護的 `async_asgi_testclient`，改用 `httpx.AsyncClient`[^zhanymkanov-repo]。

### 4.5 遷移、背景任務與效能

- **Alembic 遷移**：遷移應靜態且可逆；使用具描述性的檔名與 slug（如 `file_template = %%(year)d-%%(month).2d-%%(day).2d_%%(slug)s`），產出如 `2022-08-24_post_content_idx.py`；SQLAlchemy 模型應設定明確的索引命名慣例（`MetaData(naming_convention=...)`）[^zhanymkanov-repo]。
- **生命週期前的前置步驟**：官方部署文件指出遷移應在啟動 worker 前以單一流程執行一次（例如 Kubernetes Init Container 或腳本）[^official-deployment]。
- **背景任務**：`BackgroundTasks` 僅適合快速、射後不理的工作（小於約 1 秒）；需要重試、可視性或排程的工作應使用 Celery、Arq 或 RQ[^zhanymkanov-repo]。
- **CPU 密集工作**：應卸載至 worker 行程（`multiprocessing` 或任務佇列），因 GIL 使執行緒池效果有限；同步 SDK 則以 Starlette 的 `run_in_threadpool` 包裝[^zhanymkanov-repo]。
- **OpenAPI 文件**：正式環境可將 `openapi_url` 設為 `None` 以隱藏文件；並善用 `response_model`、`status_code`、`description`、`responses` 讓文件更清楚[^zhanymkanov-repo]。

### 4.6 部署與多程序

官方部署概念文件建議[^official-deployment]：

- 多程序（workers）適用於單一行程無法處理負載且伺服器有多個 CPU 核心時；各 worker 不共享記憶體，記憶體用量隨 worker 數線性成長[^official-deployment]。
- 同一 IP 與埠只能由一個行程監聽，因此由管理者行程負責監聽並分派流量[^official-deployment]。
- 在 Kubernetes 中，建議每個容器執行一個 Uvicorn 行程，透過多個容器副本進行水平擴展，而非在單一容器內使用 `--workers`[^official-deployment]。
- HTTPS 由 TLS 終止代理（Traefik、Caddy、Nginx、HAProxy、Kubernetes Ingress 或雲端業者）提供；程序自動啟動與重啟交由 Docker、Kubernetes、Systemd 或 Supervisor 等外部工具[^official-deployment]。
- 資源使用率建議目標為 50–90%，若長期處於 100% 應擴增伺服器[^official-deployment]。

### 4.7 工具鏈

- 套件管理：官方文件範例與社群多採 `uv`（含 `uv.lock`），fba 與官方模板皆使用 `uv`[^official-bigger][^template-repo][^fba-repo]。
- 靜態檢查與格式化：`fastapi-best-practices` 推薦 **Ruff** 取代 black、autoflake、isort，支援 600 條以上規則[^zhanymkanov-repo]；fba 亦採用 Ruff[^fba-repo]。
- ORM 選擇：官方全端模板使用 SQLModel（建構於 SQLAlchemy 與 Pydantic 之上）[^template-repo]；fba 使用 SQLAlchemy 2.0 與 Pydantic v2[^fba-repo]。
- 伺服器：fba 自 v1.13.2 起以 Granian 取代 Uvicorn[^fba-repo]；FastAPI 官方部署文件則以 `fastapi run`（底層為 Uvicorn）為主[^official-deployment]。

---

## 5. 建議的專案骨架

### 5.1 小型至中型專案（呼應官方最小結構）

```
project/
├── pyproject.toml            # 含 [tool.fastapi] entrypoint
├── .env
├── alembic.ini
├── alembic/
│   └── versions/
├── app/
│   ├── __init__.py
│   ├── main.py               # 建立 app、lifespan、include_router
│   ├── dependencies.py       # 共用依賴
│   ├── core/
│   │   ├── config.py         # Settings + get_settings()
│   │   ├── db.py             # async engine、sessionmaker、get_session
│   │   └── security.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── users.py
│   │   └── items.py
│   ├── models.py
│   ├── schemas.py
│   └── crud.py
└── tests/
    ├── conftest.py
    ├── test_users.py
    └── test_items.py
```

### 5.2 中大型專案（領域導向）

```
project/
├── pyproject.toml
├── alembic.ini
├── alembic/
├── src/
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── users/
│   │   ├── router.py
│   │   ├── schemas.py
│   │   ├── models.py
│   │   ├── service.py
│   │   ├── dependencies.py
│   │   ├── exceptions.py
│   │   └── constants.py
│   ├── items/
│   │   └── ...
│   └── shared/
│       └── ...
└── tests/
    ├── users/
    └── items/
```

此骨架整合了官方最小結構（`main.py`、`dependencies.py`、路由器）與 `fastapi-best-practices` 的領域導向命名[^official-bigger][^zhanymkanov-repo]。若專案進一步需要嚴格的商業邏輯隔離，可再引入獨立的 `service.py` 與 `crud.py` 分層，對齊三層架構[^fba-docs]。

---

## 6. 常見反模式

| 反模式 | 問題 | 替代做法 |
| :--- | :--- | :--- |
| 單一 `main.py` 包含所有路由 | 難以維護與測試 | 以 `APIRouter` 拆分[^official-bigger] |
| 在端點內直接操作資料庫 | 商業邏輯與 HTTP 層耦合 | 抽出 service／crud 層[^fba-docs] |
| 全域 `settings = Settings()` | 難以覆寫測試 | 依賴注入＋`lru_cache`[^official-settings] |
| 使用 `@app.on_event` | 已棄用 | `lifespan` 或生命週期依賴[^official-lifespan] |
| 所有請求共用一個 `AsyncSession` | 非執行緒／任務安全 | 每請求獨立 session[^sqlalchemy-asyncio] |
| 同步依賴大量使用 | 執行緒池額外開銷 | 優先 `async def` 依賴[^zhanymkanov-repo] |
| 以 `BackgroundTasks` 處理重要工作 | 無重試、無可視性 | Celery／Arq／RQ[^zhanymkanov-repo] |
| 用 `async_asgi_testclient` | 已停止維護 | `httpx.AsyncClient`[^zhanymkanov-repo] |
| 未 dispose 非同步引擎 | 關閉時可能出現事件迴圈錯誤 | `await engine.dispose()`[^sqlalchemy-asyncio] |

---

## 7. 版本與生態現況

截至本報告撰寫日（2027-01-01）查得的版本資訊如下：

| 套件／專案 | 最新版本 | 發布日期 | Python 需求／備註 |
| :--- | :--- | :--- | :--- |
| FastAPI | 0.170.9 | 2026-12-31 | >=3.11，支援 3.11–3.15[^fastapi-pypi] |
| Starlette | 1.11.2 | 2026-12-19 | >=3.11[^fastapi-pypi] |
| Pydantic | 2.14.4 | 2026-11-19 | >=3.10[^fastapi-pypi] |
| full-stack-fastapi-template | v0.12.0 | 2026-08-12 | 最近提交 2026-12-31[^template-repo] |
| fastapi_best_architecture | v2.0.0 | 2026-11-13 | 最近推送 2026-12-31，MIT[^fba-repo] |

---

## 8. 來源批判與限制

1. **官方文件的範圍限制**：FastAPI 官方僅在「大型應用」教學中示範最小多檔結構，並未對領域分層、三層架構等給予規範性建議；這些屬於社群慣例而非官方標準[^official-bigger][^fba-docs]。
2. **官方教學對非同步資料庫著墨有限**：官方關聯式資料庫教學使用同步 SQLModel，非同步 SQLAlchemy 的細節主要來自 SQLAlchemy 官方文件與社群範例，兩者在型別與習慣上（例如 `expire_on_commit=False`、每請求一個 session）需自行整合[^official-sql-db][^sqlalchemy-asyncio]。
3. **範本與專案的規模偏誤**：`full-stack-fastapi-template` 星數最高（約 46.6k），但其結構是為全端範例設計，不代表大型後端的最佳解；`fastapi-best-practices` 為文件型專案而非可執行模板，部分建議（如每模組一個 `BaseSettings`）需要依實際專案搭配[^template-repo][^zhanymkanov-repo]。
4. **星數與活躍度僅為參考**：fba 星數較低（約 2.6k），但其版本迭代與功能完整度高（RBAC、Celery、外掛、OTel），適合有明確企業需求的團隊；不應僅以星數判斷適用性[^fba-repo]。
5. **時效性**：FastAPI 與其生態更新頻繁（FastAPI 最新版發布於 2026-12-31），本報告的版本資訊與「最新做法」（例如 `Depends(..., scope="lifespan")`）應在採用前再次確認對應版本的官方文件[^fastapi-pypi][^official-lifespan]。

---

## 9. 結論與檢查清單

**結論**：FastAPI 的專案結構沒有唯一正解，但有一組穩定的共通原則：以 `APIRouter` 拆分路由、以 `Depends` 集中驗證與共用邏輯、以 `pydantic-settings` 加依賴注入管理設定、以 `lifespan` 管理啟動與關閉、以每請求一個非同步工作階段存取資料庫、以依賴覆寫進行測試。專案規模小時採官方最小多檔結構即可；中大型專案建議改採領域導向；需要嚴格商業邏輯隔離與企業功能時再採用三層架構[^official-bigger][^zhanymkanov-repo][^fba-docs]。

**實作檢查清單**：

- [ ] 每個套件目錄都有 `__init__.py`[^official-bigger]
- [ ] `pyproject.toml` 設有 `[tool.fastapi] entrypoint`[^official-bigger]
- [ ] 路由以 `APIRouter` 拆分，且 `prefix` 不以 `/` 結尾[^official-bigger]
- [ ] 設定以 `BaseSettings` + `@lru_cache` 提供，可用 `dependency_overrides` 覆寫[^official-settings]
- [ ] 啟動與關閉使用 `lifespan`，不使用已棄用的 `on_event`[^official-lifespan]
- [ ] 非同步引擎在關閉時 `await engine.dispose()`，工作階段工廠設 `expire_on_commit=False`[^sqlalchemy-asyncio]
- [ ] 每請求使用獨立 `AsyncSession`[^sqlalchemy-asyncio]
- [ ] 測試以 `TestClient` 或 `httpx.AsyncClient` + `ASGITransport`，並在 fixture 中清除 `dependency_overrides`[^official-async-tests][^official-testdeps]
- [ ] 遷移為靜態且可逆，並有具描述性的檔名[^zhanymkanov-repo]
- [ ] 重要背景工作交由任務佇列，而非 `BackgroundTasks`[^zhanymkanov-repo]

---

[^official-bigger]: FastAPI. (n.d.). *Bigger applications - Multiple files*. Retrieved 2027-01-01, from https://fastapi.tiangolo.com/tutorial/bigger-applications/

[^official-settings]: FastAPI. (n.d.). *Settings and environment variables*. Retrieved 2027-01-01, from https://fastapi.tiangolo.com/advanced/settings/

[^official-lifespan]: FastAPI. (n.d.). *Lifespan*. Retrieved 2027-01-01, from https://fastapi.tiangolo.com/advanced/lifespan/

[^official-sql-db]: FastAPI. (n.d.). *SQL (relational) databases*. Retrieved 2027-01-01, from https://fastapi.tiangolo.com/tutorial/sql-databases/

[^official-async-tests]: FastAPI. (n.d.). *Async tests*. Retrieved 2027-01-01, from https://fastapi.tiangolo.com/advanced/async-tests/

[^official-testdeps]: FastAPI. (n.d.). *Testing dependencies*. Retrieved 2027-01-01, from https://fastapi.tiangolo.com/advanced/testing-dependencies/

[^official-deployment]: FastAPI. (n.d.). *Deployment concepts*. Retrieved 2027-01-01, from https://fastapi.tiangolo.com/deployment/concepts/

[^fastapi-pypi]: FastAPI. (n.d.). *fastapi* (Version 0.170.9) [Computer software]. PyPI. Retrieved 2027-01-01, from https://pypi.org/project/fastapi/

[^sqlalchemy-asyncio]: SQLAlchemy. (n.d.). *Asynchronous I/O (asyncio)*. Retrieved 2027-01-01, from https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html

[^zhanymkanov-repo]: Zhanymkanov, V. (n.d.). *fastapi-best-practices* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/zhanymkanov/fastapi-best-practices

[^template-repo]: FastAPI. (n.d.). *full-stack-fastapi-template* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/fastapi/full-stack-fastapi-template

[^fba-repo]: fastapi-practices. (2026-11-13). *fastapi_best_architecture* (Version v2.0.0) [Computer software]. GitHub. https://github.com/fastapi-practices/fastapi_best_architecture

[^fba-docs]: fastapi-practices. (n.d.). *FastAPI Best Architecture 文件*. Retrieved 2027-01-01, from https://fastapi-practices.github.io/fastapi_best_architecture_docs/
