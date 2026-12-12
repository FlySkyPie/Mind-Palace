# GLPI Agent 能否以 Docker 容器方式部署？

## 摘要

**可以，但沒有官方映像。** GLPI Agent 的官方倉庫 `glpi-project/glpi-agent` 內並未提供 `Dockerfile`、`docker-compose.yml` 或 `docker/` 目錄[^repo-root]，官方安裝文件也完全沒有提及 Docker 或容器[^install-doc]。在 `glpi-project` 組織的 GitHub Container Registry (ghcr.io) 套件清單中，只有 GLPI 伺服器本體（`glpi`）與開發環境（`glpi-development-env`）等映像，**不存在名為 `glpi-agent` 的官方套件**[^ghcr-packages]。

因此實務上要容器化 GLPI Agent，只有兩條路：

1. 使用**社群維護**的第三方映像（如 `rdrit/glpi-agent`、`finonex/glpi-agent`）；
2. 自行以官方 Perl 安裝腳本撰寫 `Dockerfile`。

無論採用哪一種，容器化都會帶來一個本質性問題：**容器預設看不到主機的硬體與網路**，必須額外掛載主機的 `/proc`、`/sys`、`/etc` 並使用 `network_mode: host`，資產盤點才有意義。

---

## 一、研究對象：GLPI Agent 是什麼

GLPI Agent 是 GLPI ITSM（IT 服務管理）生態系的**盤點代理程式**，以 Perl 撰寫，用於蒐集電腦的硬體、軟體、網路介面等資訊，並回報給 GLPI 伺服器[^repo-main]。

| 項目 | 內容 |
|---|---|
| 倉庫 | `github.com/glpi-project/glpi-agent`[^repo-main] |
| Stars | 532[^repo-api] |
| Forks | 127[^repo-api] |
| 授權 | GPL-2.0[^repo-api] |
| 主要語言 | Perl（倉庫中的 `go.mod` 屬於 `glpi-injector` 子元件）[^repo-main] |
| 最新版本 | v1.21，發佈於 2026-10-08[^release-api] |
| 預設分支 | `develop`[^repo-api] |

v1.21 的發佈資產包含 Windows MSI、macOS PKG/DMG、Linux Perl 安裝腳本、AppImage、Snap、RPM/DEB 套件，以及各種任務套件（network、esx、collect、deploy、wakeonlan、iec61850），**但沒有任何容器映像**[^release-api]。

---

## 二、官方立場：為何沒有官方 Docker 映像

### 2.1 倉庫中沒有任何 Docker 相關檔案

檢視 `glpi-project/glpi-agent` 預設分支的根目錄，僅有 `.github`、`bin`、`contrib`、`debian`、`etc`、`lib`、`resources`、`share`、`snap`、`src`、`t`、`tools` 等目錄，以及 `Makefile.PL`、`README.md`、`LICENSE` 等檔案；**根目錄不存在 `Dockerfile`、`docker-compose.yml` 或 `docker/` 目錄**[^repo-root]。

### 2.2 官方文件完全未提及 Docker

官方安裝指南列出的安裝方式包括[^install-doc]：

- Windows：MSI 安裝檔、Winget、VBScript 大量部署、Agent Monitor
- macOS：PKG 安裝檔、Homebrew
- Linux：Perl 安裝腳本、AppImage、Snap、RPM/DEB、COPR 倉庫
- 通用：從原始碼以 `Makefile.PL` 編譯、離線安裝

整份文件中 **"Docker" 與 "container" 兩個詞一次都沒有出現**[^install-doc]。

### 2.3 GLPI 官方的 Docker 資源僅涵蓋伺服器

`glpi-project` 組織在 GitHub Container Registry 上共有 18 個容器套件，絕大多數是 CI 用的 `githubactions-*` 輔助映像，生產用途的只有 `glpi`（GLPI 伺服器，約 58.1k 次下載）、`glpi-development-env` 與 `plugin-builder`[^ghcr-packages]。官方維護的 Docker 映像定義位於另一個倉庫 `glpi-project/docker-images`，其中同樣**只有伺服器，沒有 agent**[^docker-images-repo]。

> **推論**：GLPI 專案把容器化的投資放在伺服器端（`ghcr.io/glpi-project/glpi`），代理程式端則維持「安裝在受管主機上」的傳統模型。這是因為盤點代理的價值來自**存取主機的真實硬體視野**，而這正是容器最不擅長的事。

---

## 三、社群維護的 Docker 映像

| 映像 | 發佈者 | Docker Hub 拉取數 | 最後更新 | 標籤 | 狀態 |
|---|---|---|---|---|---|
| `rdrit/glpi-agent` | rdrit（法國 IT 服務商 RDR-IT） | 28,877[^rdrit] | 2026-10-16[^rdrit] | `latest`, `1.15`–`1.21`[^rdrit] | **最活躍，推薦** |
| `finonex/glpi-agent` | finonex | 37,473[^finonex] | 2026-02-09[^finonex] | `latest`, `1.15`, `1.15-multiarch`[^finonex] | 多架構（amd64/arm64） |
| `gzoratti/glpi-agent` | gzoratti（個人） | 174[^gzoratti] | 2023-05-19[^gzoratti] | `1.4`[^gzoratti] | **已停止維護** |
| `ersinesen/glpi-agent-docker` | ersinesen（個人） | 未發佈至registry | 2023-03（fork） | 無 | 僅提供 Dockerfile，需自行建置[^ersinesen] |

`rdrit/glpi-agent` 是最貼近上游節奏的映像，其標籤涵蓋 GLPI Agent 1.15 至 1.21，對應上游每一次發佈，映像大小約 118.9 MB，架構為 amd64[^rdrit]。其原始碼託管於 RDR-IT 自家的 Forgejo 實例 `forge.rdr-it.com/Dockerfiles/GLPI-Agent`[^rdrit-forge]。

---

## 四、如何在 Docker 中部署

### 4.1 使用 `rdrit/glpi-agent`

以下為社群文件所示的等效用法[^rdrit-image-doc]：

```yaml
services:
  glpi-agent:
    container_name: docker-glpi-agent
    image: rdrit/glpi-agent:latest
    network_mode: host
    volumes:
      - /proc:/proc:ro
      - /sys:/sys:ro
      - /etc:/host/etc:ro
    environment:
      - GLPI_SERVER=https://your-glpi-server/
      - GLPI_SERVER_NO_SSL_CHECK=true
      - GLPI_TAG=docker-glpi-agent
    restart: unless-stopped
```

`rdrit/glpi-agent` 支援的環境變數包括[^rdrit-image-doc]：

| 變數 | 說明 | 預設值 |
|---|---|---|
| `GLPI_SERVER` | GLPI 伺服器 URL | （必填） |
| `GLPI_SERVER_SSL_FINGER_PRINT` | 伺服器 SSL 指紋 | 無 |
| `GLPI_SERVER_NO_SSL_CHECK` | 略過 SSL 憑證檢查 | `false` |
| `GLPI_TAG` | 代理標籤 | `docker-glpi-agent` |
| `GLPI_DEBUG` | 除錯模式 | `false` |
| `GLPI_HTTPD` | 啟用內嵌網頁伺服器 | `true` |
| `GLPI_HTTPD_PORT` | 網頁伺服器埠號 | `62354` |
| `GLPI_TOOLBOX_ENABLE` | 啟用 Toolbox 外掛 | `1` |
| `GLPI_TOOLBOX_AUTH_ENABLE` | 啟用 Toolbox 驗證 | `false` |

> **注意**：不同映像的環境變數命名不一致。例如較早期的 `gzoratti/glpi-agent` 使用小寫的 `url` 與 `tag`[^gzoratti]，社群教學文中的 `GLPI_TOKEN` 亦非所有映像都支援[^pp-guide]。部署前務必先讀該映像的 README。

### 4.2 決策流程

```mermaid
flowchart TD
    A[需要容器化 GLPI Agent] --> B{能接受第三方映像嗎?}
    B -- 是 --> C[rdrit/glpi-agent<br/>最活躍, 緊跟上游]
    B -- 是, 需 arm64 --> D[finonex/glpi-agent<br/>多架構]
    B -- 否, 要完全掌控 --> E[自行撰寫 Dockerfile]
    E --> F[以官方 Perl 安裝腳本<br/>--no-service 安裝]
    F --> G[CMD glpi-agent --daemon --no-fork]
    C --> H[掛載 /proc /sys /etc<br/>network_mode: host]
    D --> H
    G --> H
    H --> I[驗證盤點資料正確性]
    I --> J{資料完整?}
    J -- 否 --> K[比對原生安裝結果<br/>檢查遺漏的模組]
    J -- 是 --> L[上線]
```

### 4.3 自行建置映像

社群教學提供的最小 `Dockerfile` 如下[^pp-guide]：

```dockerfile
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y perl curl \
    && rm -rf /var/lib/apt/lists/*
ADD https://github.com/glpi-project/glpi-agent/releases/download/1.21/glpi-agent-1.21-linux-installer.pl /tmp/installer.pl
RUN perl /tmp/installer.pl --install --no-service --server=https://your-glpi/
CMD ["glpi-agent", "--daemon", "--no-fork"]
```

兩個關鍵旗標：

- `--no-service`：跳過 systemd unit 安裝（容器內沒有 systemd）[^pp-guide]。
- `--no-fork`：讓行程留在前景，容器才不會立即結束[^pp-guide]。

建議將安裝腳本的 URL **鎖定到特定版本**（如 `1.21`），避免上游更新導致重建時行為改變[^pp-guide]。

---

## 五、執行模式與容器的對應關係

GLPI Agent 有三種執行模式[^usage-doc]，對應到容器的適用性如下：

| 模式 | 觸發方式 | 說明 | 容器適用性 |
|---|---|---|---|
| **Managed（受管）** | `--daemon` | 常駐背景執行，依伺服器 `PROLOG_FREQ` 週期喚醒，並在 62354 埠監聽 | **最適合**。搭配 `--daemon --no-fork` 讓行程留在前景 |
| **Half-managed（半受管）** | 無 `--daemon` | 執行一次即結束，需外部排程器（cron） | 可行，但需容器內 cron 或 entrypoint 迴圈 |
| **Autonomous（自主）** | 使用任務專用執行檔 | 執行固定任務，結果輸出為 JSON | 適合一次性容器，例如 `glpi-inventory --json` |

可用的任務專用執行檔包含 `glpi-inventory`、`glpi-netdiscovery`、`glpi-netinventory`、`glpi-esx`、`glpi-injector`、`glpi-remote`、`glpi-collect`[^usage-doc]。v1.21 另以獨立套件形式提供 network、esx、collect、deploy、wakeonlan、iec61850 等任務[^release-api]。

---

## 六、容器化的限制與陷阱

### 6.1 主機視野問題（最關鍵）

容器預設只能看到自己的 CPU、記憶體、磁碟與網路介面，這對資產盤點毫無價值。要取得有意義的資料，必須[^pp-guide]：

- 以 `network_mode: host` 讓代理看到主機真實的網路堆疊與網卡 MAC；
- 讀取模式掛載主機的 `/proc`（CPU、記憶體、行程）、`/sys`（硬體拓樸、區塊裝置）、`/etc`（軟體與套件盤點）；
- 部分情境另需掛載 `/run/udev` 以取得裝置資訊。

即使完成上述掛載，某些盤點模組的行為仍與原生安裝不同，可能產生不完整資料[^pp-guide]。

### 6.2 網路探索與 SNMP

網路探索任務需要 `Net::SNMP` Perl 模組，而 SNMP 需要原始 socket 存取權限，容器可能須加上 `--cap-add=NET_RAW` 或 `--cap-add=NET_ADMIN`；SNMPv3 另需 `Crypt::DES`、`Crypt::Rijndael` 等模組，精簡映像未必內建[^pp-guide]。上游亦曾回報 SNMPv3 在特定平台（macOS ARM）的問題[^issue-1077]。

### 6.3 已知的 Docker 相關問題

| Issue | 內容 | 狀態 |
|---|---|---|
| [#1272](https://github.com/glpi-project/glpi-agent/issues/1272) | 在 Docker 中執行時，無 MAC 的介面導致 `networks[].mac is null`，盤點驗證失敗 | 開啟 |
| [#1035](https://github.com/glpi-project/glpi-agent/issues/1035) | 容器未被正確盤點（實為伺服器端設定問題） | 已釐清 |
| [#979](https://github.com/glpi-project/glpi-agent/issues/979) | Docker 中的虛擬化偵測被誤判為 VirtualBox | 已修正 |
| [#787](https://github.com/glpi-project/glpi-agent/issues/787) | 容器資訊未回報至 GLPI | 已處理 |
| [#168](https://github.com/glpi-project/glpi-agent/issues/168) | 功能請求：取得執行中容器的版本資訊 | 開啟 |
| [PR #262](https://github.com/glpi-project/glpi-agent/pull/262) | 修正 Docker 虛擬網路介面的處理 | 已合併（2022-11） |

值得注意的是，GLPI Agent 本身內建 `GLPI::Agent::Task::Inventory::Virtualization::Docker` 模組，會偵測**主機上執行的容器**；當代理程式本身也在容器內時，可能把「自己與兄弟容器」誤判為主機的一部分[^issue-979]。

### 6.4 部署任務（deploy task）的侷限

`glpi-deploy` 任務可在代理上執行任意程式碼，但在容器情境中僅限於容器自身的檔案系統，除非額外掛載磁碟區[^usage-doc]。其 P2P 功能依賴 `Net::Ping` 與 `Parallel::ForkManager`[^usage-doc]。

### 6.5 若僅需一次性盤點

官方提供的 **AppImage** 可在任何 Linux 發行版上可攜執行，會自行在腳本旁建立 `etc/` 與 `var/` 子目錄，對於一次性或漫遊式部署比 Docker 更簡單[^pp-guide]。v1.21 的發佈資產中即包含 `glpi-agent-1.21-x86_64.AppImage`[^release-api]。

---

## 七、結論與建議

| 情境 | 建議 |
|---|---|
| 想要最省事、緊跟上游 | 使用 `rdrit/glpi-agent:latest`，並掛載 `/proc`、`/sys`、`/etc` 與 `network_mode: host`[^rdrit-image-doc] |
| 需要 arm64 | 使用 `finonex/glpi-agent:1.15-multiarch`，但注意其最後更新為 2026-02[^finonex] |
| 需要完全掌控與可重現性 | 自建 `Dockerfile`，以 `--no-service` 安裝、`--daemon --no-fork` 啟動，並鎖定版本[^pp-guide] |
| 只是要跑一次盤點 | 直接用官方 AppImage，避開容器的主機視野問題[^pp-guide] |
| 需要完整、不受折扣的盤點能力 | 採用原生套件安裝（RPM/DEB/Perl 腳本），容器化並非首選[^install-doc] |

**核心判斷**：GLPI Agent 在技術上「可以」容器化，社群映像也確實可用；但因為盤點代理的本質是**深入主機內部**，容器化等於用一層隔離去對抗自己的目的，必須透過大量掛載與 `network_mode: host` 來「拆掉」這層隔離。若沒有明確的營運理由（如以 Kubernetes DaemonSet 統一派送），原生安裝仍是更合理的選擇。

---

## 參考資料

[^repo-main]: GLPI Project. (n.d.). *glpi-project/glpi-agent*. GitHub. Retrieved 2026-12-11, from https://github.com/glpi-project/glpi-agent

[^repo-api]: GitHub REST API. (2026). *Repository: glpi-project/glpi-agent* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/glpi-project/glpi-agent

[^repo-root]: GitHub REST API. (2026). *Contents of glpi-project/glpi-agent at default branch* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/glpi-project/glpi-agent/contents/

[^release-api]: GitHub REST API. (2026). *Latest release: GLPI Agent v1.21* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/glpi-project/glpi-agent/releases/latest

[^install-doc]: GLPI Agent Documentation. (n.d.). *Installation*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/installation/index.html

[^usage-doc]: GLPI Agent Documentation. (n.d.). *Usage*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/usage.html

[^ghcr-packages]: GLPI Project. (n.d.). *Packages* [Container registry listing]. GitHub. Retrieved 2026-12-11, from https://github.com/orgs/glpi-project/packages

[^docker-images-repo]: GLPI Project. (n.d.). *glpi-project/docker-images*. GitHub. Retrieved 2026-12-11, from https://github.com/glpi-project/docker-images

[^rdrit]: Docker Hub. (2026). *rdrit/glpi-agent* [Container image]. Retrieved 2026-12-11, from https://hub.docker.com/r/rdrit/glpi-agent

[^rdrit-forge]: RDR-IT. (n.d.). *GLPI-Agent Dockerfiles*. Forge RDR-IT. Retrieved 2026-12-11, from https://forge.rdr-it.com/Dockerfiles/GLPI-Agent

[^rdrit-image-doc]: Docker Hub. (2026). *rdrit/glpi-agent — Tags and configuration* [Container image documentation]. Retrieved 2026-12-11, from https://hub.docker.com/r/rdrit/glpi-agent

[^finonex]: Docker Hub. (2026). *finonex/glpi-agent* [Container image]. Retrieved 2026-12-11, from https://hub.docker.com/r/finonex/glpi-agent

[^gzoratti]: Docker Hub. (2023). *gzoratti/glpi-agent* [Container image]. Retrieved 2026-12-11, from https://hub.docker.com/r/gzoratti/glpi-agent

[^ersinesen]: Ersinesen. (2023). *ersinesen/glpi-agent-docker*. GitHub. Retrieved 2026-12-11, from https://github.com/ersinesen/glpi-agent-docker

[^pp-guide]: Port & Patch. (n.d.). *Running GLPI Agent in a Docker Container: Community Images and Setup Guide*. Retrieved 2026-12-11, from https://portandpatch.com/linux-open-source/glpi-agent-docker-container-setup/

[^issue-1077]: GLPI Project. (n.d.). *Issue #1077: SNMPv3 support on macOS ARM*. GitHub. Retrieved 2026-12-11, from https://github.com/glpi-project/glpi-agent/issues/1077

[^issue-979]: GLPI Project. (2025). *Issue #979: Docker VmSystem detected as VirtualBox*. GitHub. Retrieved 2026-12-11, from https://github.com/glpi-project/glpi-agent/issues/979
