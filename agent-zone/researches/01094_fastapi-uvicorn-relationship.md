# FastAPI 與 Uvicorn 之間的關聯

## 摘要

FastAPI 與 Uvicorn 是兩個不同層次但彼此互補的 Python 網頁開發元件：**FastAPI 是 ASGI 網頁框架**，負責定義應用程式的路由、資料驗證、序列化與 API 文件；**Uvicorn 是 ASGI 網頁伺服器**，負責監聽 TCP 連線、解析 HTTP 協定，並把請求轉換成 ASGI 事件呼叫 FastAPI 應用程式。兩者並非互相取代的關係，而是透過 **ASGI（Asynchronous Server Gateway Interface）** 規格鬆散耦合的「框架 + 伺服器」組合[^fastapi-manual][^uvicorn-home]。

## 一、兩者的核心定位

FastAPI 官方文件明確指出，FastAPI 是一個 ASGI 網頁框架，而要在遠端伺服器上執行 FastAPI 應用程式，需要像 Uvicorn 這樣的 ASGI 伺服器程式；Uvicorn 也是 `fastapi` 指令預設使用的伺服器[^fastapi-manual]。FastAPI 的 GitHub 專案將其描述為「現代、快速（高效能），基於標準 Python 型別提示來建構 API 的網頁框架」，目前約有 10.6 萬顆星[^fastapi-gh]。

相對地，Uvicorn 官方將自己定義為「Python 的 ASGI 網頁伺服器實作」，並說明它支援 HTTP/1.1、HTTP/2 與 WebSocket，目前約有 1.12 萬顆星[^uvicorn-home][^uvicorn-gh]。Uvicorn 的 PyPI 頁面則以「the lightning-fast ASGI server」作為簡短標語，最新版本為 0.58.0（2026-12-16 發布）[^uvicorn-pypi]；FastAPI 最新版本為 0.168.5（2026-12-25 發布）[^fastapi-pypi]。

| 面向 | FastAPI | Uvicorn |
| :--- | :--- | :--- |
| 角色 | ASGI 網頁框架 | ASGI 網頁伺服器 |
| 主要職責 | 路由、參數解析、Pydantic 驗證、依賴注入、OpenAPI 文件 | TCP 連線管理、HTTP 協定解析、事件迴圈、並發連線 |
| 建構基礎 | Starlette（網頁部分）與 Pydantic（資料部分） | uvloop／httptools（可選）與 h11 等 |
| 是否處理 HTTP 協定 | 否，由伺服器處理 | 是 |
| 可否單獨執行 | 否，需要 ASGI 伺服器承載 | 是，可承載任何符合 ASGI 的應用 |

## 二、ASGI 是兩者之間的契約

ASGI（Asynchronous Server Gateway Interface）是 WSGI 的非同步後繼者，提供非同步 Python 網頁伺服器、框架與應用程式之間的標準介面[^asgi-intro]。在 ASGI 規格下，應用程式是一個非同步可呼叫物件，簽章為 `async def application(scope, receive, send)`；伺服器在每個連線上呼叫它一次，並透過 `receive` 與 `send` 傳遞事件訊息[^asgi-spec]。

這個規格的重要意義在於**解耦伺服器實作與應用框架**：Uvicorn 的 README 指出，ASGI 協定的優點在於讓伺服器實作與應用框架分離，促成可互通的多種伺服器與框架生態系[^uvicorn-gh]。FastAPI 在底層實作 ASGI 介面，因此可以被任何 ASGI 伺服器承載；反過來，Uvicorn 不需要知道 FastAPI 的存在，只要對方是可呼叫的 ASGI 應用程式即可[^asgi-impl]。

## 三、請求從客戶端到 FastAPI 的流程

```mermaid
flowchart LR
    Client["瀏覽器或 API 用戶端"] -->|"HTTP 請求"| Uvicorn["Uvicorn<br/>ASGI 伺服器"]
    Uvicorn -->|"ASGI scope / receive / send"| FastAPI["FastAPI<br/>ASGI 網頁框架"]
    FastAPI --> Starlette["Starlette<br/>路由與中介層"]
    FastAPI --> Pydantic["Pydantic<br/>資料驗證與序列化"]
    FastAPI -->|"ASGI 回應事件"| Uvicorn
    Uvicorn -->|"HTTP 回應"| Client
```

### 職責分工

- **Uvicorn（伺服器）**：負責監聽 socket、接受 TCP 連線、解析 HTTP 請求、管理 keep-alive 與事件迴圈。Uvicorn 預設會自動選擇事件迴圈實作（依序嘗試 zuvloop、uvloop，最後回退到標準 asyncio），並自動選擇 HTTP 協定實作（依序嘗試 zttp、httptools，最後回退到 h11）[^uvicorn-http][^uvicorn-loop]。
- **FastAPI（框架）**：收到 ASGI 事件後，負責比對路由、解析路徑與查詢參數、以 Pydantic 驗證請求主體、執行依賴注入、呼叫端點函式，並產生回應內容與 OpenAPI 文件[^fastapi-features]。

## 四、`uvicorn main:app` 是什麼意思

執行 `uvicorn main:app` 時，`main:app` 是一個匯入字串，格式為 `path.to.module:instance.path`：Uvicorn 會匯入 `main` 模組，並取出其中名為 `app` 的物件（也就是 `FastAPI()` 實例或任何 ASGI 可呼叫物件），然後在指定的位址與連接埠上提供服務[^uvicorn-home][^uvicorn-deploy]。

典型流程如下：

1. 使用者執行 `uvicorn main:app --host 0.0.0.0 --port 80`[^fastapi-manual]。
2. Uvicorn 匯入 `main.py` 並取得 `app`。
3. Uvicorn 啟動事件迴圈與監聽 socket。
4. 請求進來後，Uvicorn 解析 HTTP，產生 ASGI 的 `scope` 與事件，呼叫 FastAPI 應用程式。
5. FastAPI 處理後透過 `send` 回傳回應，Uvicorn 再轉成 HTTP 回應送給客戶端。

FastAPI 官方文件也說明，安裝 FastAPI 時會一併安裝 Uvicorn 這個正式環境伺服器，並可用 `fastapi run` 指令啟動[^fastapi-manual]。

## 五、FastAPI CLI 與 Uvicorn 的關係

FastAPI 的命令列工具 `fastapi` 在內部使用 Uvicorn 作為伺服器[^fastapi-cli]。`fastapi dev` 與 `fastapi run` 兩個指令都會嘗試自動偵測 FastAPI 應用程式（預設為 `main:app`），然後啟動 Uvicorn 來提供服務：

- `fastapi dev`：開發模式，啟用自動重新載入，預設監聽 `127.0.0.1:8000`[^fastapi-cli]。
- `fastapi run`：正式模式，關閉自動重新載入，預設監聽 `0.0.0.0:8000`[^fastapi-cli]。

換句話說，對多數使用者而言，Uvicorn 是「隱藏在 FastAPI CLI 後面的伺服器」；直接執行 `uvicorn main:app` 只是改用較低階、較明確的方式啟動同一個伺服器。

## 六、FastAPI 在整體生態系中的堆疊位置

FastAPI 官方文件指出，FastAPI 建立在 Starlette 之上，且 `FastAPI` 類別實際上是 Starlette 的子類別，因此 FastAPI 享有 Starlette 的全部功能（網頁路由、中介層、WebSocket、背景任務、靜態檔案等）[^fastapi-features]。Starlette 本身被描述為「輕量級 ASGI 框架／工具包」，提供完整的框架能力，也可作為 ASGI 工具包單獨使用[^starlette-home]。

因此整體堆疊可理解為：

```mermaid
flowchart TB
    App["應用程式程式碼"]
    FastAPI["FastAPI<br/>驗證、依賴注入、OpenAPI 文件"]
    Starlette["Starlette<br/>路由、中介層、WebSocket、Request/Response"]
    ASGI["ASGI 規格<br/>scope / receive / send"]
    Server["Uvicorn / Hypercorn / Daphne<br/>ASGI 伺服器"]

    App --> FastAPI
    FastAPI --> Starlette
    Starlette --> ASGI
    ASGI --> Server
```

FastAPI 官方文件把 Starlette 描述為 FastAPI 的網頁基礎，把 Pydantic 描述為資料處理基礎[^fastapi-features]。若需要說明「誰負責什麼」，最簡潔的區分是：**FastAPI 決定要提供什麼內容，Uvicorn 決定如何在網路上提供這些內容**。

## 七、生產環境的部署方式與 workers

### 1. 內建 workers

Uvicorn 提供 `--workers` 選項可啟動多個工作程序，例如 `uvicorn main:app --workers 4`；它使用 Python `multiprocessing` 的 `spawn` 模式，而非 Gunicorn 的 pre-fork 模式，因此在 Windows 上也能運作。不過 `--reload` 與 `--workers` 互斥[^uvicorn-deploy]。

FastAPI 的文件同樣建議以多個 workers 來利用多核心 CPU，例如 `fastapi run --workers 4 main.py` 或 `uv run uvicorn main:app --workers 4`[^fastapi-workers]。

### 2. Gunicorn + Uvicorn workers

若需要更成熟的程序管理功能（如優雅重啟、動態調整 workers 數量、不中斷升級），可在生產環境使用 Gunicorn 搭配 Uvicorn 的 worker class：

```bash
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
```

Uvicorn 官方文件說明，`UvicornWorker` 實作使用 uvloop 與 httptools；在 PyPy 上則可改用純 Python 的 `UvicornH11Worker`[^uvicorn-deploy]。不過需注意，Uvicorn 官方已標示 `uvicorn.workers` 模組將被棄用，建議改用獨立的 `uvicorn-worker` 套件[^uvicorn-home]。

FastAPI 官方文件也列出多種 ASGI 伺服器選項，包括 Uvicorn、Hypercorn、Daphne 與 Granian，其中 Uvicorn 被描述為高效能的 ASGI 伺服器[^fastapi-manual]。

## 八、常見誤解

- **誤解一：FastAPI 內建了 HTTP 伺服器。** FastAPI 本身是應用框架，實際接聽網路連線的是 Uvicorn 等 ASGI 伺服器[^fastapi-manual]。
- **誤解二：Uvicorn 只能用於 FastAPI。** Uvicorn 是通用 ASGI 伺服器，可承載任何 ASGI 應用，包含 Starlette、Quart 等；ASGI 的設計目的正是讓伺服器與框架解耦[^uvicorn-gh][^asgi-intro]。
- **誤解三：沒有 FastAPI 就不能直接用 Uvicorn。** 可以，只要提供一個符合 `async def app(scope, receive, send)` 的 ASGI 可呼叫物件，Uvicorn 就能直接執行[^uvicorn-home]。
- **誤解四：FastAPI 基於 Uvicorn 建構。** FastAPI 建構於 Starlette 與 Pydantic 之上；Uvicorn 是執行 FastAPI 應用時常用的伺服器，兩者是協作關係而非繼承關係[^fastapi-features]。

## 九、結論

FastAPI 與 Uvicorn 的關係可歸納為：

1. **層次不同**：FastAPI 是 ASGI 框架，Uvicorn 是 ASGI 伺服器。
2. **透過 ASGI 溝通**：Uvicorn 將 HTTP 請求轉為 ASGI 事件，交給 FastAPI 處理，再將回應送回客戶端。
3. **FastAPI 建構於 Starlette 與 Pydantic**：Starlette 提供 ASGI 網頁基礎，Pydantic 提供資料驗證與序列化。
4. **實務上常一起出現**：FastAPI CLI 內部使用 Uvicorn；正式部署常搭配 `uvicorn`、`fastapi run` 或 Gunicorn + Uvicorn worker。
5. **兩者可各自替換**：FastAPI 可跑在其他 ASGI 伺服器上，Uvicorn 也可承載其他 ASGI 應用。

## 參考文獻

[^fastapi-manual]: FastAPI. (n.d.). *Run a server manually*. Retrieved 2026-12-26, from https://fastapi.tiangolo.com/deployment/manually/
[^fastapi-cli]: FastAPI. (n.d.). *FastAPI CLI*. Retrieved 2026-12-26, from https://fastapi.tiangolo.com/fastapi-cli/
[^fastapi-features]: FastAPI. (n.d.). *Features*. Retrieved 2026-12-26, from https://fastapi.tiangolo.com/features/
[^fastapi-workers]: FastAPI. (n.d.). *Server workers - Uvicorn with workers*. Retrieved 2026-12-26, from https://fastapi.tiangolo.com/deployment/server-workers/
[^fastapi-gh]: FastAPI. (n.d.). *fastapi* [Computer software]. GitHub. Retrieved 2026-12-26, from https://github.com/fastapi/fastapi
[^fastapi-pypi]: FastAPI. (2026-12-25). *fastapi* (Version 0.168.5) [Computer software]. PyPI. https://pypi.org/project/fastapi/
[^uvicorn-home]: Encode. (n.d.). *Uvicorn*. Retrieved 2026-12-26, from https://uvicorn.dev/
[^uvicorn-deploy]: Encode. (n.d.). *Deployment*. Retrieved 2026-12-26, from https://uvicorn.dev/deployment/
[^uvicorn-http]: Encode. (n.d.). *HTTP protocols*. Retrieved 2026-12-26, from https://uvicorn.dev/concepts/http-protocols/
[^uvicorn-loop]: Encode. (n.d.). *Event loop*. Retrieved 2026-12-26, from https://uvicorn.dev/concepts/event-loop/
[^uvicorn-gh]: Kludex. (n.d.). *uvicorn* [Computer software]. GitHub. Retrieved 2026-12-26, from https://github.com/Kludex/uvicorn
[^uvicorn-pypi]: Kludex. (2026-12-16). *uvicorn* (Version 0.58.0) [Computer software]. PyPI. https://pypi.org/project/uvicorn/
[^asgi-intro]: ASGI Documentation. (n.d.). *Introduction*. Retrieved 2026-12-26, from https://asgi.readthedocs.io/en/latest/introduction.html
[^asgi-spec]: ASGI Documentation. (n.d.). *ASGI specification 3.0*. Retrieved 2026-12-26, from https://asgi.readthedocs.io/en/latest/specs/main.html
[^asgi-impl]: ASGI Documentation. (n.d.). *Implementations*. Retrieved 2026-12-26, from https://asgi.readthedocs.io/en/latest/implementations.html
[^starlette-home]: Starlette. (n.d.). *Starlette*. Retrieved 2026-12-26, from https://starlette.dev/
