# 如何在 Docker Compose 中將 Unix Domain Socket 從一個容器掛載到另一個容器

## 摘要

可以在 Docker Compose 中讓兩個容器共用一個 Unix domain socket（Unix 網域通訊端，以下簡稱 Unix socket）。核心做法是讓 producer 容器與 consumer 容器都掛載同一個共享檔案系統，並讓兩者在容器內看到相同的 socket 路徑。優先使用 Docker named volume；若需要從主機直接存取，則使用 bind mount 掛載主機目錄。Unix socket 是檔案系統中的特殊檔案，因此可以透過共享掛載在同一主機核心上交換資料，但無法跨不同主機使用[^unix7][^oneuptime]。不建議依賴 tmpfs 共享，因為 tmpfs mount 無法在容器之間共享[^docker-tmpfs]。

## 運作原理與必要條件

Linux 的 pathname Unix socket 會在檔案系統中建立一個 socket 檔案。建立新 socket 時，行程必須對所在目錄具有寫入與搜尋（execute）權限；socket 檔案的權限則由行程的 `umask` 決定，之後可用 `chmod` 調整[^unix7]。在 Linux 上，連線到 stream socket 需要該 socket 檔案的寫入權限；送出 datagram 到 datagram socket 也需要寫入權限[^unix7]。

兩個容器可以透過共享 volume 或 bind mount 取得同一個檔案系統路徑：其中一個容器建立並監聽 socket，另一個容器透過相同路徑連線。這種方式僅適用於位於同一台主機上的容器，因為 Unix socket 不會跨主機傳輸[^oneuptime]。

```mermaid
flowchart LR
    subgraph H["Docker 主機"]
        V[("Named volume<br/>socket-data")]
        A["server 容器<br/>/run/shared/app.sock"]
        B["client 容器<br/>/run/shared/app.sock"]
        A -->|"建立 socket 並 listen()"| V
        V -->|"connect() 到相同路徑"| B
    end
```

## 方法一：共享 named volume（推薦）

若 producer 會在容器內動態建立 socket，且不需要從主機直接操作該 socket，使用 named volume 是最乾淨的做法。Docker Compose 可在頂層 `volumes` 宣告具名磁碟區，並由多個 service 各自在 `volumes` 中引用[^compose-volumes]。

以下範例建立一個會回傳 `pong` 的 Python Unix socket server，另一個容器在 server 通過健康檢查後連線：

```yaml
services:
  socket-server:
    image: python:3.12-alpine
    command:
      - python
      - -c
      - |
        import os
        import socket

        path = "/run/shared/app.sock"
        try:
            os.unlink(path)
        except FileNotFoundError:
            pass

        srv = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
        srv.bind(path)
        os.chmod(path, 0o660)
        srv.listen()

        while True:
            conn, _ = srv.accept()
            conn.sendall(b"pong\n")
            conn.close()
    volumes:
      - type: volume
        source: socket-data
        target: /run/shared
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - |
          import socket
          s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
          s.connect("/run/shared/app.sock")
          s.close()
      interval: 1s
      timeout: 1s
      retries: 30

  socket-client:
    image: python:3.12-alpine
    depends_on:
      socket-server:
        condition: service_healthy
    volumes:
      - type: volume
        source: socket-data
        target: /run/shared
    command:
      - python
      - -c
      - |
        import socket
        s = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
        s.connect("/run/shared/app.sock")
        print(s.recv(16).decode().strip())
        s.close()

volumes:
  socket-data:
```

這個配置的關鍵有兩點：兩個 service 必須掛載同一個 volume，而且兩者的 `target` 路徑要一致，否則 client 無法用相同路徑找到 socket[^oneuptime]。短語法也可以寫成 `socket-data:/run/shared`，但長語法能明確表達 `type: volume` 與 source/target[^compose-spec]。

`depends_on` 的短語法只會等待依賴 service 啟動，不會等待健康檢查；使用 `condition: service_healthy` 時，Compose 會等到依賴 service 的 `healthcheck` 通過後才啟動本 service[^compose-workload]。因此上例的 client 會等 server 的 socket 可以連線後才執行。

## 方法二：掛載主機目錄作為 bind mount

若 producer 是主機上的服務，或需要從主機直接檢視 socket，可讓兩個容器 bind mount 同一個主機目錄。以下為服務片段，其他設定沿用前述 server/client 指令：

```yaml
services:
  socket-server:
    volumes:
      - type: bind
        source: ./run
        target: /run/shared

  socket-client:
    volumes:
      - type: bind
        source: ./run
        target: /run/shared
```

Docker Compose 的 bind mount 長語法支援 `source`、`target` 與 `bind` 子選項；其中 `bind.create_host_path` 預設為 `true`，可在來源路徑不存在時建立主機路徑[^compose-spec]。實務上仍建議先建立 `./run` 目錄並確認其擁有者與權限，因為 bind mount 直接使用主機檔案系統的擁有者與權限[^docker-bind]。

需注意，bind mount 會遮蔽容器目標目錄中原有的檔案；若把 bind mount 掛到容器內已有內容的目錄，原有內容在掛載期間將不可見[^docker-bind]。

官方 Compose 文件也提供直接 bind mount 單一 socket 檔案的範例，例如將 `/var/run/postgres/postgres.sock` 掛載到容器內的相同路徑[^compose-spec]。單檔掛載適合 socket 由主機上長期存在的服務持有且不會被替換的情況。若 producer 會先 `unlink` 再重新 `bind` socket，單檔 bind mount 可能仍指向舊的檔案物件；此時應改為掛載整個目錄，讓兩個容器都透過目錄取得最新建立的 socket[^unix7]。

## 權限、啟動順序與清理注意事項

- **使用相同 UID/GID 執行兩端服務**：Linux 核心只認數值 UID/GID。可在兩個 service 設定相同的 `user: "1000:1000"`，讓 producer 建立的 socket 能由 consumer 存取[^oneuptime]。
- **調整 socket 權限**：server 可在 `bind` 後執行 `os.chmod(path, 0o660)`，讓同群組成員可連線；若使用 Gunicorn，可用 `--umask 0000` 讓 socket 具備更寬鬆的權限。只有在受信任且隔離的環境中才考慮 `0666`[^unix7][^oneuptime]。
- **確認目錄可通行**：建立 socket 需要目錄的寫入與搜尋權限；consumer 也必須能存取 socket 所在目錄[^unix7]。
- **等待 socket 就緒**：除了使用 `depends_on` 的 `condition: service_healthy`，也可以在 client 啟動腳本中等待 socket 檔案出現，或嘗試連線成功後再啟動主程式[^compose-workload][^oneuptime]。
- **清理殘留 socket**：當 server 結束時，應以 `unlink` 移除不再需要的 socket；若 socket 檔案仍存在，下一次 `bind` 可能因 `EADDRINUSE` 失敗[^unix7]。可在 entrypoint 先執行 `rm -f /run/shared/app.sock`，再啟動 server[^oneuptime]。

```sh
#!/bin/sh
rm -f /run/shared/app.sock
exec "$@"
```

## Docker Desktop、跨主機與替代方案

Unix socket 只能在位於同一主機的容器之間共享，不能跨不同 Docker 主機使用[^oneuptime]。在 Docker Desktop for Mac 上，過去將主機目錄 bind mount 到容器時，Unix socket 檔案可能看似存在但無法正常通訊，GitHub issue `docker/for-mac#483` 曾於 2021 年被關閉為 Won't Fix[^for-mac]。2026-08-17 有 Docker 貢獻者在同一 issue 補充：使用 Docker Desktop 4.87、啟用 Docker VMM，且 `com.docker.sailor` 行程正在執行時，`docker run -v` 的 AF_UNIX socket 應可運作；這是隨版本與虛擬機設定而變的行為，部署前仍應實測[^for-mac]。

此外，bind mount 在 Docker Desktop 上可能呈現為 `fakeowner` 檔案系統；有實測指出在 Docker Desktop 4.55 的 macOS bind mount 上對 Unix socket 執行 `chmod` 會得到 `EINVAL`。該文建議改用 named volume，或只把 socket 放在容器原生檔案系統（例如 `/tmp`）[^layerv]。因此若在 Docker Desktop 遇到 socket 建立或權限錯誤，優先改用 named volume 可避免跨虛擬機邊界的檔案系統行為。

`tmpfs` 不適合跨容器共享：官方文件明確指出，與 volume 和 bind mount 不同，tmpfs mount 無法在容器之間共享[^docker-tmpfs]。

若無法共享檔案系統，或服務未來可能分散到不同主機，應改用 TCP 通訊；也可以使用 `alpine/socat` 這類映像在 Unix socket 與 TCP 之間轉送資料[^docker-hub-socat][^oneuptime]。

## 安全提醒

若共享的 socket 是 Docker daemon socket（通常是 `/var/run/docker.sock`），安全性風險與一般應用程式 socket 完全不同。能存取 Docker daemon socket 的容器可控制主機上的 Docker daemon，官方文件將其視為具有主機 root 等級的能力，因此只應允許受信任的容器存取[^docker-security][^docker-postinstall]。若只需要有限度的 Docker API 存取，應考慮使用可過濾 API 的 socket proxy，而非直接掛載完整的 Docker socket[^oneuptime]。

## 建議配置摘要

- 容器對容器的 Unix socket 共享，優先使用同一個 named volume，並在 producer 與 consumer 掛載到相同路徑[^compose-volumes][^oneuptime]。
- producer 需要在容器內建立 socket 時，掛載整個目錄通常比掛載單一 socket 檔案更穩妥，因為 socket 可能被刪除後重建[^unix7]。
- 兩端使用相同的 UID/GID，並將 socket 權限設為適合共享群組的模式[^unix7][^oneuptime]。
- 以 healthcheck 搭配 `depends_on` 的 `service_healthy` 條件，或等待腳本，確保 socket 可用後再啟動 consumer[^compose-workload]。
- 在 server 啟動前清除殘留 socket，避免 `EADDRINUSE`[^unix7]。
- Docker Desktop 環境遇到 bind mount socket 異常時，改用 named volume，或改用 TCP 與 socat 轉送[^layerv][^for-mac][^docker-hub-socat]。

[^unix7]: Linux man-pages project. (n.d.). *unix(7) - Linux manual page*. Retrieved 2026-12-25, from https://man7.org/linux/man-pages/man7/unix.7.html

[^oneuptime]: OneUptime. (2026-06-04). *How to set up Docker containers with Unix socket communication*. https://oneuptime.com/blog/post/2026-02-08-how-to-set-up-docker-containers-with-unix-socket-communication/view

[^docker-tmpfs]: Docker. (n.d.). *tmpfs mounts*. Retrieved 2026-12-25, from https://docs.docker.com/engine/storage/tmpfs/

[^compose-volumes]: Docker. (n.d.). *Volumes*. Retrieved 2026-12-25, from https://docs.docker.com/reference/compose-file/volumes/

[^compose-spec]: Docker. (n.d.). *Container specification*. Retrieved 2026-12-25, from https://docs.docker.com/reference/compose-file/container-spec/

[^compose-workload]: Docker. (n.d.). *Compose file reference: Services*. Retrieved 2026-12-25, from https://docs.docker.com/reference/compose-file/workload-spec/#depends_on

[^docker-bind]: Docker. (n.d.). *Bind mounts*. Retrieved 2026-12-25, from https://docs.docker.com/engine/storage/bind-mounts/

[^for-mac]: djs55. (2026-08-17). *Support for sharing unix sockets* [Online forum comment]. GitHub. https://github.com/docker/for-mac/issues/483

[^layerv]: Layerv. (2026-11-05). *Fix Docker Desktop socket chmod invalid argument*. https://layerv.ai/for-agents/fix-docker-desktop-socket-chmod-invalid-argument/

[^docker-hub-socat]: Docker Hub. (n.d.). *alpine/socat*. Retrieved 2026-12-25, from https://hub.docker.com/r/alpine/socat/

[^docker-security]: Docker. (n.d.). *Docker Engine security*. Retrieved 2026-12-25, from https://docs.docker.com/engine/security/

[^docker-postinstall]: Docker. (n.d.). *Linux post-installation steps for Docker Engine*. Retrieved 2026-12-25, from https://docs.docker.com/engine/install/linux-postinstall/
