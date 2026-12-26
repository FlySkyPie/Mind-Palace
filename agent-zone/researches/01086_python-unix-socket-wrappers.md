# Python Unix Domain Socket 包裝函式庫調查

## 摘要

本報告調查 Python 生態系中針對 Unix domain socket（AF_UNIX）提供包裝或高階抽象層的套件。整體結論是：Python 標準函式庫已內建相當完整的高階支援，因此第三方「通用型 Unix socket 包裝函式庫」數量稀少且採用度低；實務上最常被使用的專用套件是針對 HTTP over Unix socket 的 `requests-unixsocket`（約 223 顆星），其餘多為小型、低星數或已停止維護的專案。

## 調查範圍

本報告聚焦於「對 AF_UNIX socket 提供包裝／高階 API」的 Python 套件，包含：

- HTTP over Unix domain socket 的客戶端包裝
- 可於 Unix domain socket 上使用的通用 IPC／socket 包裝函式庫
- Unix socket 對等憑證（peer credentials）讀取工具
- 提供內建 Unix socket 支援的主流框架

不含僅是「內建支援 Unix socket」但非以包裝 Unix socket 為主的通用 Web 框架細節，惟仍會於文中提及以利比較。

## 主要套件

### 1. requests-unixsocket

`requests-unixsocket` 是最受關注的專用套件，讓使用者以熟悉的 `requests` API 透過 Unix domain socket 發送 HTTP 請求，支援 `http+unix://` URL scheme、Session 用法與 monkeypatching，並支援 Linux abstract namespace socket[^rus-github][^rus-pypi]。其授權為 Apache-2.0、最新版本 0.4.1（2025-03-07），支援 Python >= 3.9，GitHub 上約有 223 顆星、31 個 fork[^rus-github]。

### 2. httpie-unixsocket

`httpie-unixsocket` 是 HTTPie 命令列 HTTP 客戶端的 Unix socket 傳輸外掛，底層依賴 `requests-unixsocket`，可讓使用者以 `http http+unix://%2Fvar%2Frun%2Fdocker.sock/info` 之類的語法存取 Unix socket 上的 HTTP 服務[^rus-github][^httpie]。GitHub 上約 53 顆星。

### 3. procbridge（Python 實作）

`procbridge` 是輕量的 IPC 協定，可在 TCP socket 或 Unix domain socket 上交換 JSON 訊息，Python 版本提供 `Client.from_unix(path)` 與 `Server.from_unix(path, delegate)`，直接以 `AF_UNIX` 建立連線與監聽[^procbridge-pypi][^procbridge-gh]。Python 實作倉庫約 25 顆星，主要協定倉庫約 124 顆星[^procbridge-gh]。

### 4. socketwrapper

`socketwrapper` 提供高階的 socket 與 pipe I/O 包裝，支援執行緒安全、asyncio 與 multiprocessing，並透過 `SocketLike` 協定與 `SocketDuplex` 包裝任意檔案描述符[^socketwrapper-pypi]。它並未提供 Unix domain socket 專屬輔助函式，但由於可包裝任何標準 socket，`AF_UNIX` socket 亦可直接使用[^socketwrapper-pypi]。最新版本 0.2.0（2026-09-08），需 Python >= 3.12，倉庫託管於 GitLab 而非 GitHub[^socketwrapper-pypi]。

### 5. unixsocketcs

`unixsocketcs` 是較高階的 Unix domain socket client/server 框架，可快速建立 Unix socket 的 client-server 配對[^unixsocketcs-pypi]。最新版本 0.0.3（2019-04-01），無外部相依，GitHub 倉庫約 1 顆星，已多年未更新[^unixsocketcs-pypi][^unixsocketcs-gh]。

### 6. unix-socket-server

`unix-socket-server` 是單執行緒伺服器，用於透過 Unix socket 提供記憶體中的檔案，支援原始位元組串流與 HTTP 協定處理，提供 `UnixSocketServerContext` 與 `UnixSocketServer` 類別[^uss-pypi]。最新版本 0.0.5，MIT 授權，Python >= 3.4，零外部相依[^uss-pypi]。

### 7. unix-cred

`unix-cred` 專注於簡化讀取 Unix domain socket 對等憑證（UID、GID、PID），封裝 `SO_PEERCRED` / `LOCAL_PEERCRED`，跨平台支援 Linux、macOS 與 BSD[^unixcred-gh]。屬於窄範圍工具，並非通用 socket 包裝，GitHub 上約 1 顆星[^unixcred-gh]。

### 8. sockets-io（已封存）

`sockets-io` 是內建 `socket` 模組的包裝，提供 Server/Client 類別、通訊協定與 Pub/Sub 系統，支援 TCP、UDP 等[^socketsio-pypi]。惟其 GitHub 倉庫已於 2026-02 起封存為唯讀，不建議新專案採用[^socketsio-pypi][^socketsio-gh]。

## 標準函式庫與主流框架

Python 標準函式庫本身就提供了最高的 Unix domain socket 抽象層：`socketserver` 內含 `UnixStreamServer`、`UnixDatagramServer`、`ThreadingUnixStreamServer`、`ThreadingUnixDatagramServer`、`ForkingUnixStreamServer`、`ForkingUnixDatagramServer` 等類別，負責連線管理、執行緒／fork 與請求分派[^socketserver-docs]。`asyncio` 亦提供 `asyncio.start_unix_server()`、`loop.create_unix_server()` 與 `asyncio.open_unix_connection()` 等非同步高階 API[^asyncio-docs]。

在框架層級，`aiohttp` 支援以 Unix domain socket 綁定伺服器，用戶端亦有對應 connector，GitHub 上約 16.7k 顆星[^aiohttp-gh]；`trio` 亦完整支援 Unix domain socket，GitHub 上約 7.4k 顆星[^trio-gh]。此外 `werkzeug` 開發伺服器可透過 `unix://` 主機位址綁定 Unix socket[^werkzeug]。

## 比較表

| 套件 | 類型 | 最新版本 | GitHub 星數 | 狀態 |
|---|---|---|---|---|
| requests-unixsocket | HTTP over UDS | 0.4.1 | 約 223 | 活躍 |
| httpie-unixsocket | HTTPie 外掛 | - | 約 53 | 活躍 |
| procbridge | JSON IPC over UDS/TCP | 1.2.2 | 約 25（主協定 124） | 活躍 |
| socketwrapper | 通用 socket/pipe 包裝 | 0.2.0 | -（GitLab） | 活躍 |
| unixsocketcs | UDS client/server 框架 | 0.0.3 | 約 1 | 停滯 |
| unix-socket-server | 記憶體檔案分享伺服器 | 0.0.5 | - | 小型專案 |
| unix-cred | UDS 對等憑證讀取 | - | 約 1 | 窄範圍工具 |
| sockets-io | 通用 socket 包裝 | 0.0.0 | - | 已封存 |

## 結論與建議

若需求是透過 Unix socket 呼叫 HTTP 服務（例如 Docker daemon），`requests-unixsocket` 是目前最成熟、採用度最高的選擇[^rus-github][^rus-pypi]。若需要通用型的跨程序 JSON IPC，`procbridge` 提供了簡潔的 `from_unix()` API[^procbridge-pypi]。若只是需要基本的伺服器／用戶端或非同步操作，直接使用標準函式庫的 `socketserver` 與 `asyncio` 反而最穩定且無外部相依[^socketserver-docs][^asyncio-docs]。至於通用型高階 AF_UNIX 包裝函式庫，目前生態系仍相當稀疏，多數專案星數偏低或已停止維護，採用前應評估維護風險[^unixsocketcs-gh][^socketsio-pypi]。

## 參考文獻

[^rus-github]: Abramowitz, M. (2025). *msabramo/requests-unixsocket*. GitHub. Retrieved 2026-12-25, from https://github.com/msabramo/requests-unixsocket
[^rus-pypi]: Abramowitz, M. (2025-03-07). *requests-unixsocket*. PyPI. https://pypi.org/project/requests-unixsocket/
[^httpie]: *httpie-unixsocket*. (n.d.). GitHub. Retrieved 2026-12-25, from https://github.com/httpie/httpie-unixsocket
[^procbridge-pypi]: Zhang, G. (n.d.). *procbridge*. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/procbridge/
[^procbridge-gh]: Zhang, G. (n.d.). *gongzhang/procbridge-python*. GitHub. Retrieved 2026-12-25, from https://github.com/gongzhang/procbridge-python
[^socketwrapper-pypi]: Hernandez, F. A. (2026-09-08). *socketwrapper*. PyPI. https://pypi.org/project/socketwrapper/
[^unixsocketcs-pypi]: phoenix.lv. (2019-04-01). *unixsocketcs*. PyPI. https://pypi.org/project/unixsocketcs/
[^unixsocketcs-gh]: hellstein. (n.d.). *hellstein/py-unix-socket-cs*. GitHub. Retrieved 2026-12-25, from https://github.com/hellstein/py-unix-socket-cs
[^uss-pypi]: Shekari, E. (n.d.). *unix-socket-server*. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/unix-socket-server/
[^unixcred-gh]: cptpcrd. (n.d.). *cptpcrd/unix_cred*. GitHub. Retrieved 2026-12-25, from https://github.com/cptpcrd/unix_cred
[^socketsio-pypi]: Shahaf-F-S. (2024-01-20). *sockets-io*. PyPI. https://pypi.org/project/sockets-io/
[^socketsio-gh]: Shahaf-F-S. (n.d.). *Shahaf-F-S/socketsio*. GitHub. Retrieved 2026-12-25, from https://github.com/Shahaf-F-S/socketsio
[^socketserver-docs]: Python Software Foundation. (n.d.). *socketserver — A framework for network servers*. Python Documentation. Retrieved 2026-12-25, from https://docs.python.org/3/library/socketserver.html
[^asyncio-docs]: Python Software Foundation. (n.d.). *Streams*. Python Documentation. Retrieved 2026-12-25, from https://docs.python.org/3/library/asyncio-stream.html
[^aiohttp-gh]: aio-libs. (n.d.). *aio-libs/aiohttp*. GitHub. Retrieved 2026-12-25, from https://github.com/aio-libs/aiohttp
[^trio-gh]: python-trio. (n.d.). *python-trio/trio*. GitHub. Retrieved 2026-12-25, from https://github.com/python-trio/trio
[^werkzeug]: Pallets. (n.d.). *werkzeug.serving*. GitHub. Retrieved 2026-12-25, from https://github.com/pallets/werkzeug/blob/main/src/werkzeug/serving.py
