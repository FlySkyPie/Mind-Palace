# 以 Python 建立後端伺服器並透過 Unix Domain Socket 提供 HTTP 的解決方案調查

## 摘要

本報告調查以 Python 建立後端伺服器、並以 Unix domain socket（UDS，而非 TCP 埠）對外提供 HTTP 服務的可行方案。結論是：Python 生態圈的主流伺服器幾乎都已原生支援 UDS，且用法多數僅需一個旗標或參數；差異主要在於協定支援（HTTP/1.1 與 HTTP/2）、部署模型（ASGI／WSGI／框架內建）與 socket 檔權限處理方式。以下依伺服器類型整理各方案、實際用法與選型建議。

## 背景與架構

Unix domain socket 是同一主機上行程間通訊的檔案系統端點，沒有 TCP 的網路堆疊開銷，也不佔用網路埠，常被用於「本機反向代理 → 後端應用」的部署型態，或讓容器內的應用透過掛載的 socket 檔與宿主端服務溝通。

```mermaid
flowchart LR
    Client["本機客戶端 / curl --unix-socket"] --> Proxy["Nginx 等反向代理"]
    Proxy -->|"proxy_pass http://unix:/run/app.sock"| Sock(("Unix domain socket 檔案"))
    Sock --> Server["Python 伺服器<br/>Uvicorn / Gunicorn / Waitress 等"]
    Server --> App["WSGI / ASGI 應用<br/>FastAPI / Flask / Django 等"]
```

重點觀念：大多數「Python Web 框架」（FastAPI、Flask、Django、Starlette、Bottle）本身不直接綁定 socket，而是由 WSGI／ASGI 伺服器負責監聽；因此「框架能否走 UDS」取決於所選伺服器是否支援，而非框架本身。少數框架（aiohttp、Tornado、Sanic、CherryPy/Cheroot、Twisted）則內建 HTTP 伺服器，需直接查看其參數。

## ASGI 伺服器

- **Uvicorn**（GitHub 約 11.2k stars[^github-stars]）：提供 `--uds <path>` 命令列旗標，例如 `uvicorn app:app --uds /tmp/uvicorn.sock`；程式化 API 亦有 `uvicorn.run(app, uds=...)` 與 `Config(uds=...)`。source 內會建立 `AF_UNIX` socket、`chmod` 為 `0o666`，並在結束時清除 socket 檔；官方文件在「Socket Binding」段落明載此旗標[^uvicorn-docs][^uvicorn-src]。Uvicorn 亦支援 `--http2`，可在此基礎上提供 HTTP/2[^uvicorn-docs]。
- **Hypercorn**（GitHub 約 1.6k stars[^github-stars]）：`bind` 設定接受 `host:port`、`host`、`unix:path`、`fd://num` 四種格式，例如 `hypercorn app:app --bind unix:/tmp/hypercorn.sock`；另有 `user`、`group`、`umask` 設定控制所建立 Unix socket 的擁有者與權限。支援 ASGI 與 WSGI，以及 HTTP/1、HTTP/2、HTTP/3（HTTP/3 需選用 aioquic）[^hypercorn-docs]。
- **Daphne**（GitHub 約 2.7k stars[^github-stars]，Django Channels 官方伺服器）：提供 `-u`／`--uds`，例如 `daphne -u /tmp/daphne.sock django_project.asgi:application`，文件明言此選項用於置於反向代理之後的情境[^daphne-readme]。
- **Granian**（GitHub 約 5.9k stars[^github-stars]，Rust 實作）：提供 `--uds PATH`（環境變數 `GRANIAN_UDS`）與 `--uds-permissions OCTAL`（環境變數 `GRANIAN_UDS_PERMISSIONS`），支援 ASGI/3、RSGI 與 WSGI；文件並註記多 worker 共用同一個監聽 socket，因此 `backlog` 為全域設定[^granian-readme]。

## WSGI 伺服器

- **Gunicorn**（GitHub 約 10.7k stars[^github-stars]）：`bind` 設定接受 `HOST`、`HOST:PORT`、`unix:PATH`、`fd://FD` 四種格式，代表性用法為 `gunicorn app:app -b unix:/tmp/gunicorn.sock`；Unix socket 的檔案權限由通用的 `umask` 設定控制（例如 `--umask 0077`）。新版另提供 `--control-socket` 作為執行期管理用的 Unix socket（預設 `$XDG_RUNTIME_DIR/gunicorn.ctl`，25.1.0 起）[^gunicorn-settings]。
- **Waitress**（GitHub 約 1.6k stars[^github-stars]，純 Python）：以參數 `unix_socket='/tmp/waitress.sock'` 指定路徑，並以 `unix_socket_perms`（八進位字串，預設 `'600'`）設定權限；官方文件註明 Windows 不支援[^waitress-docs]。此方案只提供 HTTP/1.x，不支援 HTTP/2。
- **bjoern**（GitHub 約 3.0k stars[^github-stars]，C 語言實作）：`bjoern.run(wsgi_application, 'unix:/path/to/socket')`；在 Linux 上另支援抽象命名空間的 Unix socket，寫法為 `'unix:@socket_name'`[^bjoern-readme]。
- **gevent.pywsgi.WSGIServer**（GitHub 約 6.4k stars[^github-stars]）：`WSGIServer` 繼承自 `StreamServer`，其 `listener` 參數可接受 Unix socket 路徑字串或預先綁定的 socket 物件，因此可藉此提供 UDS[^gevent-pywsgi][^gevent-server]。
- **uWSGI**：`--http-socket /tmp/myapp.sock` 可直接以 HTTP 協定綁定 Unix socket；`--socket /tmp/myapp.sock` 則綁定 Unix socket 但使用 uWSGI 二進位協定（適合 Nginx 的 `uwsgi_pass`）[^uwsgi-options][^uwsgi-http]。
- **Werkzeug 開發伺服器**（GitHub 約 6.9k stars[^github-stars]）：`run_simple('unix:///tmp/example.sock', 0, app)`，亦即 Flask 的 `app.run(host='unix:///tmp/flask.sock')`；`hostname` 以 `unix://` 開頭即切換為 `AF_UNIX`，並會先刪除殘留的 socket 檔。官方文件明確標示此為開發用伺服器，不建議上正式環境[^werkzeug-serving]。

## 框架內建伺服器

- **aiohttp**（GitHub 約 16.7k stars[^github-stars]）：`web.run_app(app, path='/tmp/aiohttp.sock')`，其中 `path` 可為單一路徑或路徑序列；亦可使用 `web.UnixSite(runner, path)` 或 `web.SockSite(runner, sock)` 搭配 `AppRunner` 自行控制生命週期[^aiohttp-docs]。
- **Tornado**（GitHub 約 22.2k stars[^github-stars]）：先以 `tornado.netutil.bind_unix_socket(path, mode=384)` 建立監聽 socket，再交給 `HTTPServer.add_socket(sock)` 或 `add_sockets([sock])`；`HTTPServer.listen()` 本身沒有 UDS 參數[^tornado-netutil][^tornado-httpserver]。
- **Sanic**（GitHub 約 18.6k stars[^github-stars]）：CLI 提供 `-u`／`--unix`（如 `sanic path.to.server:app --unix /var/run/sanic.sock`）；程式化 API 使用 `app.run(unix="/var/run/sanic.sock")` 或 `app.prepare(unix=...)`[^sanic-running]。
- **CherryPy／Cheroot**（GitHub 約 2.0k / 205 stars[^github-stars]）：CherryPy 設定 `cherrypy.server.socket_file = '/var/run/myapp.sock'`，設定此值時會忽略 `socket_host` 與 `socket_port`；較低階的 Cheroot 則讓 `bind_addr` 接受字串路徑即綁定 `AF_UNIX`[^cherrypy-socket-file][^cheroot-server]。
- **Twisted**（GitHub 約 6.0k stars[^github-stars]）：以 endpoint 字串描述監聽位置，`serverFromString(reactor, "unix:address=/var/run/myapp.sock:mode=0666")`；或使用經典的 `strports.service("unix:address=/var/run/web.sock", site)` 搭配 `twisted.web`[^twisted-endpoints]。

## 框架層與部署注意事項

- **FastAPI、Flask、Django、Starlette**：框架本身不監聽 socket，實務上以 Uvicorn／Granian（ASGI）或 Gunicorn／Waitress（WSGI）綁定 UDS。特別注意 FastAPI CLI（`fastapi dev`、`fastapi run`）目前**沒有** `--uds` 選項，其內部僅以 `host`、`port` 呼叫 `uvicorn.run()`；需改用 `uvicorn main:app --uds ...` 或 `granian --uds ...`[^fastapi-cli-source][^fastapi-cli-docs]。
- **Bottle**：內建 `WSGIRefServer` 不支援 Unix socket；其 `GunicornServer` adapter 會把 `unix:` 開頭的 host 直接傳給 Gunicorn 的 `bind` 設定，因此可行，但其他內建 adapter（Cheroot、Waitress、Eventlet 等）多以 `(host, port)` 形式傳遞而不支援[^bottle-source]。
- **權限與清理**：各伺服器對 socket 檔權限的預設值不同（Uvicorn 固定在 source 中 `chmod 0o666`、Waitress 預設 `600`、Gunicorn 由 `umask` 決定、Hypercorn 與 Granian 各自提供 `umask`／權限旗標），正式部署應明確收斂為僅授予反向代理所需的權限[^uvicorn-src][^waitress-docs][^gunicorn-settings][^hypercorn-docs][^granian-readme]。此外，伺服器異常結束可能遺留 socket 檔，Uvicorn、Werkzeug 與 Cheroot 等會在啟動或結束時自動清除，其餘情況需自行以 systemd `RuntimeDirectory` 或啟動腳本處理[^uvicorn-src][^werkzeug-serving][^cheroot-server]。
- **平台限制**：UDS 僅支援 POSIX 環境，Windows 上不適用（Uvicorn 與 Waitress 文件皆有註記）[^uvicorn-src][^waitress-docs]。

## 選型建議

- 以 **FastAPI／Starlette** 開發：首選 **Uvicorn**（`--uds`）或 **Granian**（`--uds` 並可設權限），需要 HTTP/2／HTTP/3 則選 **Hypercorn**。
- 以 **Flask／Django** 等 WSGI 應用開發：生產環境使用 **Gunicorn**（`-b unix:`）或 **Waitress**（`unix_socket`），搭配 Nginx `proxy_pass http://unix:/path/app.sock;`。
- 單一框架自帶伺服器：**aiohttp**、**Tornado**、**Sanic**、**CherryPy** 皆有原生 UDS 寫法，不需額外引入伺服器。
- 本機以 `curl` 測試時，可使用 `curl --unix-socket /tmp/app.sock http://localhost/`。

## 參考文獻

[^uvicorn-docs]: Uvicorn. (n.d.). *Settings*. Retrieved 2026-12-25, from https://uvicorn.dev/settings/
[^uvicorn-src]: Kludex. (n.d.). *uvicorn: An ASGI web server, for Python* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Kludex/uvicorn
[^gunicorn-settings]: Gunicorn. (n.d.). *Settings*. Retrieved 2026-12-25, from https://gunicorn.org/reference/settings/
[^hypercorn-docs]: Jones, P. (n.d.). *Configuring*. Hypercorn documentation. Retrieved 2026-12-25, from https://hypercorn.readthedocs.io/en/latest/how_to_guides/configuring.html
[^daphne-readme]: Django. (n.d.). *daphne: Django Channels HTTP/WebSocket server* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/django/daphne
[^granian-readme]: Emmett Framework. (n.d.). *granian: A Rust HTTP server for Python applications* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/emmett-framework/granian
[^waitress-docs]: Pylons Project. (n.d.). *Arguments*. Waitress documentation. Retrieved 2026-12-25, from https://docs.pylonsproject.org/projects/waitress/en/latest/arguments.html
[^bjoern-readme]: Jaschagh, J. (n.d.). *bjoern: A screamingly fast Python 2/3 WSGI server written in C* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/jonashaag/bjoern
[^gevent-pywsgi]: gevent. (n.d.). *gevent.pywsgi*. Retrieved 2026-12-25, from https://www.gevent.org/api/gevent.pywsgi.html
[^gevent-server]: gevent. (n.d.). *gevent.server*. Retrieved 2026-12-25, from https://www.gevent.org/api/gevent.server.html
[^uwsgi-options]: uWSGI. (n.d.). *Options*. Retrieved 2026-12-25, from https://uwsgi-docs.readthedocs.io/en/latest/Options.html
[^uwsgi-http]: uWSGI. (n.d.). *Native HTTP support*. Retrieved 2026-12-25, from https://uwsgi-docs.readthedocs.io/en/latest/HTTP.html
[^werkzeug-serving]: Pallets. (n.d.). *Serving*. Werkzeug documentation. Retrieved 2026-12-25, from https://werkzeug.palletsprojects.com/en/stable/serving/
[^aiohttp-docs]: aio-libs. (n.d.). *Web reference*. aiohttp documentation. Retrieved 2026-12-25, from https://docs.aiohttp.org/en/stable/web_reference.html
[^tornado-netutil]: Tornado. (n.d.). *tornado.netutil*. Retrieved 2026-12-25, from https://www.tornadoweb.org/en/stable/netutil.html
[^tornado-httpserver]: Tornado. (n.d.). *tornado.httpserver*. Retrieved 2026-12-25, from https://www.tornadoweb.org/en/stable/httpserver.html
[^sanic-running]: Sanic. (n.d.). *Running Sanic*. Retrieved 2026-12-25, from https://sanic.dev/en/guide/running/running.html
[^cherrypy-socket-file]: CherryPy. (n.d.). *cherrypy._cpserver*. Retrieved 2026-12-25, from https://docs.cherrypy.dev/en/latest/pkg/cherrypy._cpserver.html
[^cheroot-server]: CherryPy. (n.d.). *cheroot: The high-performance, pure-Python HTTP server used by CherryPy* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/cherrypy/cheroot
[^twisted-endpoints]: Twisted. (n.d.). *Endpoints*. Twisted documentation. Retrieved 2026-12-25, from https://docs.twisted.org/en/stable/core/howto/endpoints.html
[^fastapi-cli-source]: FastAPI. (n.d.). *fastapi-cli* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/fastapi/fastapi-cli
[^fastapi-cli-docs]: FastAPI. (n.d.). *FastAPI CLI*. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/fastapi-cli/
[^bottle-source]: Bottle. (n.d.). *bottle.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/bottlepy/bottle
[^github-stars]: GitHub. (n.d.). *Repository metadata for uvicorn, gunicorn, hypercorn, waitress, daphne, granian, tornado, sanic, aiohttp, werkzeug, bjoern, cherrypy, cheroot, twisted, gevent* [Data set]. GitHub REST API. Retrieved 2026-12-25, from https://api.github.com/
