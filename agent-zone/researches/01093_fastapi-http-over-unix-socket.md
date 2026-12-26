# 使用 FastAPI 建立「HTTP over Unix Socket」伺服器

## 摘要

FastAPI（與背後的 Starlette）本身只是 ASGI 應用程式框架，不負責建立任何 socket；真正能監聽 Unix domain socket（UDS）的是 ASGI 伺服器 **Uvicorn**。因此「用 FastAPI 提供 HTTP over Unix Socket」的做法是：照常撰寫 FastAPI 應用程式，然後以 Uvicorn 的 `--uds <path>` 參數（或 `uvicorn.run(uds=...)`）將它綁定到一個 Unix domain socket 檔案上即可[^uds-settings][^starlette-uds]。以下整理伺服器端設定、用戶端呼叫方式、部署整合與常見注意事項。

```mermaid
flowchart LR
    A["客戶端<br/>curl / httpx / nginx"] -->|"HTTP over AF_UNIX SOCK_STREAM"| B["Unix socket 檔案<br/>/tmp/uvicorn.sock"]
    B --> C["Uvicorn<br/>(ASGI server, bind_socket)"]
    C --> D["FastAPI / Starlette<br/>應用程式"]
```

## 一、伺服器端設定

### 1. 命令列（最簡單）

```bash
uvicorn main:app --uds /tmp/uvicorn.sock
```

- `main.py` 內定義了 FastAPI 的 `app` 物件。
- 使用 `--uds` 時不需要（也不應）再指定 `--host` / `--port`；兩者是互斥的綁定方式[^uds-settings]。
- Uvicorn 會在綁定後將 socket 權限設為 `0o666`（實際生效值還會受 umask 影響）[^uvicorn-config]。

### 2. 在程式內啟動（`uvicorn.run`）

```python
import uvicorn

if __name__ == "__main__":
    uvicorn.run("main:app", uds="/tmp/uvicorn.sock")
```

`uvicorn.run()` 的 `uds` 參數型別為 `str`，內容是 socket 的檔案系統路徑，屬於正式支援的參數[^run-params]。

### 3. 低階設定（`Config` + `Server`）

若需要更細緻控制，可直接建構 `Config` 與 `Server`：

```python
from uvicorn import Config, Server

config = Config("main:app", uds="/tmp/uvicorn.sock")
server = Server(config)
server.run()
```

`Config.bind_socket()` 的實作會呼叫 Python 的 `socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)`、執行 `sock.bind(path)`，並以 `os.chmod(self.uds, 0o666)` 設定權限[^uvicorn-config]。

### 4. `main.py` 範例（FastAPI 應用本體不變）

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/hello")
def hello():
    return {"message": "hello over unix socket"}
```

FastAPI/Starlette 內沒有任何 UDS 專屬程式碼；透過 UDS 進來的請求在 ASGI scope 中不會有 TCP 位址（`scope["client"]` 可能為 `None`）[^starlette-uds][^uvicorn-deployment]。

## 二、客戶端如何呼叫

### 1. curl

```bash
curl --unix-socket /tmp/uvicorn.sock http://localhost/hello
```

`--unix-socket` 會讓 curl 改走 Unix domain socket，URL 中的主機名稱只作為 `Host` header 使用，不會進行 DNS 解析[^curl-uds]。

### 2. httpx（同步）

```python
import httpx

transport = httpx.HTTPTransport(uds="/tmp/uvicorn.sock")
with httpx.Client(transport=transport) as client:
    r = client.get("http://localhost/hello")
    print(r.json())
```

### 3. httpx（非同步）

```python
import httpx

transport = httpx.AsyncHTTPTransport(uds="/tmp/uvicorn.sock")
async with httpx.AsyncClient(transport=transport) as client:
    r = await client.get("http://localhost/hello")
    print(r.json())
```

httpx 的 UDS 支援是透過傳輸層參數 `uds=` 提供（`HTTPTransport` / `AsyncHTTPTransport`），不是在 `Client` 建構子直接指定；URL 的 host 可用任意名稱，主要影響 `Host` header[^httpx-transports]。

### 4. requests（第三方 `requests-unixsocket`）

`requests` 本身沒有內建 UDS 支援，需安裝 `requests-unixsocket`，並使用 URL 編碼後的 socket 路徑：

```python
import requests_unixsocket

session = requests_unixsocket.Session()
r = session.get("http+unix://%2Ftmp%2Fuvicorn.sock/hello")
```

注意 scheme 為 `http+unix://`，路徑中的 `/` 需編碼為 `%2F`[^requests-unixsocket]。

### 5. 測試時不必真的開 socket

若只是要測試 FastAPI 應用邏輯，用 httpx 的 `ASGITransport` 在行程內呼叫即可，速度遠快於啟動真的 UDS 伺服器：

```python
import httpx

transport = httpx.ASGITransport(app=app)
async with httpx.AsyncClient(transport=transport, base_url="http://testserver") as client:
    r = await client.get("/hello")
```

這是行程內 ASGI 呼叫、不經過任何 socket[^httpx-transports]。

## 三、部署整合

### 1. Nginx 反向代理

Uvicorn 官方部署文件建議在 Nginx 與 Uvicorn 之間使用 Unix domain socket[^uvicorn-deployment]：

```nginx
http {
  upstream uvicorn {
    server unix:/tmp/uvicorn.sock;
  }
  server {
    listen 80;
    location / {
      proxy_pass http://uvicorn;
      proxy_set_header Host $http_host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
    }
  }
}
```

### 2. Proxy headers 注意事項

- 走 UDS 時，Uvicorn 看到的初始用戶端位址可能是 `None`（沒有 TCP peer 位址）；Nginx 經 UDS 代理時也可能在 `X-Forwarded-For` 放入字面值 `unix:`[^uvicorn-deployment]。
- 若要信任代理標頭，需設定 `--forwarded-allow-ips`，可帶入 UDS 路徑或 `*`（僅在完全掌控代理時使用）[^uvicorn-deployment]。

### 3. 多 worker

`--workers N` 與 `--uds` 可併用：父行程綁定一次 socket，再將同一個 file descriptor 傳給各 worker 共享，由作業系統分配連線[^uvicorn-workers]。

### 4. systemd 啟動前清理舊 socket

由於異常終止可能留下 stale socket 檔案，常見做法是在 systemd unit 以 `ExecStartPre` 先刪除：

```ini
[Service]
ExecStartPre=/bin/rm -f /tmp/uvicorn.sock
ExecStart=/usr/local/bin/uvicorn main:app --uds /tmp/uvicorn.sock
```

## 四、常見注意事項與限制

| 項目 | 說明 | 因應方式 |
|---|---|---|
| Stale socket 造成 `EADDRINUSE` | 行程被 SIGKILL 或崩潰後，socket 檔案仍存在，重啟時 `bind()` 失敗，Uvicorn 以代碼 3（STARTUP_FAILURE）結束[^uvicorn-config] | 啟動前手動或由 process manager 刪除舊檔 |
| socket 權限固定 `0o666` | 無 CLI 參數可調，實際權限受 umask 影響[^uvicorn-config] | 以 umask 收斂權限，或依部署需求另行處理 |
| Windows 不支援 | 綁定邏輯標註為非 Windows（`# pragma: py-win32`）[^uvicorn-config] | 僅在 Linux/macOS 等 POSIX 環境使用 |
| `scope["client"]` 為 `None` | UDS 沒有 TCP 對端位址[^uvicorn-deployment] | 應用若依賴 client IP，需改由 proxy header 取得 |
| FastAPI 文件未直接提 `--uds` | FastAPI 官方部署頁主要示範 `fastapi run` / `uvicorn` 的 TCP 用法；UDS 細節以 Uvicorn 文件為準[^fastapi-manually] | 查閱 Uvicorn 設定與部署文件 |

## 結論

重點只有一句：**FastAPI 應用照常寫，Unix socket 綁定交給 Uvicorn**。本機或反向代理場景以 `uvicorn --uds` 啟動，用戶端以 `curl --unix-socket` 或 `httpx` 的 `uds=` 傳輸層連線；部署時留意 proxy headers、stale socket 清理與權限即可。

## 參考資料

[^uds-settings]: Uvicorn. (n.d.). *Settings — Socket binding*. Retrieved 2026-12-26, from https://uvicorn.dev/settings/#socket-binding

[^starlette-uds]: Kludex. (2023, May 16). *Can Starlette be bound to a Unix socket?* [Discussion]. GitHub. Retrieved 2026-12-26, from https://github.com/Kludex/starlette/discussions/2150

[^uvicorn-config]: Uvicorn. (n.d.). *uvicorn/config.py (bind_socket)*. Retrieved 2026-12-26, from https://github.com/Kludex/uvicorn/blob/master/uvicorn/config.py

[^run-params]: Uvicorn. (n.d.). *uvicorn.run() parameters — uds*. Retrieved 2026-12-26, from https://uvicorn.run/parameters/#uds

[^uvicorn-deployment]: Uvicorn. (n.d.). *Deployment — Running behind Nginx / UNIX domain sockets (UDS)*. Retrieved 2026-12-26, from https://uvicorn.dev/deployment/

[^curl-uds]: Simplified Guide. (n.d.). *How to connect to a Unix domain socket using curl*. Retrieved 2026-12-26, from https://www.simplified.guide/curl/unix-connect-socket

[^httpx-transports]: Encode. (n.d.). *Transports*. Retrieved 2026-12-26, from https://www.python-httpx.org/advanced/transports/

[^requests-unixsocket]: Abramo, M. (n.d.). *requests-unixsocket*. PyPI. Retrieved 2026-12-26, from https://pypi.org/project/requests-unixsocket/

[^uvicorn-workers]: FastAPI. (n.d.). *Server Workers*. Retrieved 2026-12-26, from https://fastapi.tiangolo.com/deployment/server-workers/

[^fastapi-manually]: FastAPI. (n.d.). *Run a Server Manually*. Retrieved 2026-12-26, from https://fastapi.tiangolo.com/deployment/manually/
