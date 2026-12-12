# GLPI Agent 使用指南

## 摘要

GLPI Agent 是一套由 GLPI 專案維護的跨平台 IT 資產管理代理程式，用於在端點電腦上執行硬體與軟體盤點（inventory）、網路探索、網路設備盤點、套件部署等工作，並將結果傳送給 GLPI 伺服器[^gh-repo]。本報告說明 GLPI Agent 的定位、安裝方式、設定檔結構、命令列用法，以及三種執行模式，並整理與 GLPI 伺服器端搭配的注意事項。

## 什麼是 GLPI Agent

GLPI Agent 是 FusionInventory Agent 的分支（fork），由 GLPI 專案接手維護，定位為「通用、多平台的管理代理程式」[^gh-repo]。它本身可以獨立執行，也可以作為 GLPI 伺服器的受控端（control point）運作：伺服器決定執行計畫與排程，代理程式負責在端點上蒐集資料[^docs-index]。

主要能力包括[^docs-tasks]：

- **本機盤點（Inventory）**：硬體、軟體、網路、BIOS、USB、印表機、虛擬機器等。
- **遠端盤點（Remote inventory）**：透過 SSH／WinRM 對其他機器執行無代理（agentless）盤點。
- **網路探索（NetDiscovery）**：掃描網段以找出作用中的裝置。
- **網路設備盤點（NetInventory）**：以 SNMP 盤點網路設備。
- **ESX 遠端盤點**：盤點 VMware ESX／ESXi 主機。
- **套件部署（Deploy）**：軟體套件派送，支援 P2P。
- **資料蒐集（Collect）**與**網路喚醒（WOL）**。

在 GitHub 上，該專案（`glpi-project/glpi-agent`）約有 532 顆星、127 個 fork，最新穩定版為 v1.21（2026 年 10 月 8 日發布）[^gh-api][^gh-api-release]。

## 安裝方式

### GNU/Linux

官方建議使用 **Linux Perl 安裝器**，這是一個 Perl 腳本，會在目標機器上呼叫系統套件管理器（`apt`、`dnf`、`yum` 或 `snap`）完成安裝[^docs-install]：

```bash
perl glpi-agent-1.21-linux-installer.pl --help
perl glpi-agent-1.21-linux-installer.pl --server https://my-glpi-server/
```

Perl 安裝器的前提需求為：系統中存在 `perl` 指令，以及 `apt`／`dnf`／`yum`／`snap` 其中一種套件管理器。若用 `lspci` 收集 PCI 資訊，需額外安裝 `lspci`[^docs-install]。

其他安裝途徑[^docs-install][^docs-appimage]：

- **AppImage 安裝器**：適用於 Perl 安裝器不支援的發行版。
  ```bash
  chmod +x glpi-agent-1.21-x86_64.AppImage
  sudo ./glpi-agent-1.21-x86_64.AppImage --install --server https://my-glpi-server/
  ```
- **Snap**：
  ```bash
  snap install --classic --dangerous GLPI-Agent-1.21_amd64.snap
  snap set glpi-agent server=http://my-glpi-server/
  ```
- **原始碼編譯**：
  ```bash
  tar xfz GLPI-Agent-1.21.tar.gz
  cd GLPI-Agent-1.21
  perl Makefile.PL
  make
  make install
  ```
  相依的 Perl 模組可用 `cpanm .` 或 `cpanm --notest .` 安裝[^docs-install]。
- **非官方 COPR 套件庫**（Fedora／CentOS Stream／EPEL）：`ligenix/enterprise-glpi10`[^docs-install]。

### Windows

- **MSI 安裝檔**（v1.8 起僅提供 64 位元）[^docs-win-cli]：
  ```powershell
  msiexec /i GLPI-Agent-1.21-x64.msi /quiet SERVER=https://my-glpi-server/
  ```
- **Winget**[^docs-win-cli]：
  ```powershell
  winget install glpi-agent --custom="SERVER='https://my-glpi-server/' RUNNOW=1"
  ```
- **可攜版 ZIP**、以及供大規模派送用的 VBScript（`glpi-agent-deployment.vbs`）[^gh-repo][^docs-win-cli]。

MSI 常用參數包括 `SERVER`（伺服器 URL）、`LOCAL`（本機輸出目錄）、`EXECMODE`（1=服務、2=排程工作、3=手動）、`RUNNOW`、`TAG`、`DEBUG`、`ADDLOCAL`（要安裝的功能，如 `feat_NETINV`、`feat_DEPLOY`）等[^docs-win-cli]。

### macOS

下載 `.pkg`（同時提供 Intel x86_64 與 Apple Silicon arm64 版本）安裝後，於 `/Applications/GLPI-Agent/etc/conf.d/` 放置設定檔[^gh-repo]：

```bash
echo 'server = https://my-glpi-server/' > /Applications/GLPI-Agent/etc/conf.d/local.cfg
echo 'tag = MyLovelyTag' >> /Applications/GLPI-Agent/etc/conf.d/local.cfg
```

社群另提供非官方 Homebrew tap（`eduardomozart/glpi-agent`）[^gh-repo]。

## 設定檔（agent.cfg）

### 檔案位置

| 平台 | 設定檔位置 |
|---|---|
| Linux（FHS） | `/etc/glpi-agent/agent.cfg` |
| macOS（pkg 安裝） | `/Applications/GLPI-Agent/etc/agent.cfg` |
| Windows（安裝版） | 登錄檔機碼 `HKLM\SOFTWARE\GLPI-Agent` |
| Windows（可攜版） | 安裝目錄下的 `etc/agent.cfg` |

設定檔採用「`key = value`」的簡單格式，並支援以目錄形式覆寫（例如 `/etc/glpi-agent/conf.d/*.cfg`）；由於主設定檔在升級時可能被覆蓋，建議把自訂設定放在 `conf.d/` 目錄中[^docs-config]。

### 常用參數

**目標設定（至少需擇一）**[^docs-config]：

- `server = https://my-glpi-server/`：將盤點結果送往 GLPI 伺服器。
- `local = /tmp/inventory`：將結果寫入本機檔案或目錄（`-` 代表輸出到標準輸出）。

**排程與重試**：`delaytime`（首次連線前的最大隨機延遲秒數，預設 3600）、`lazy`（在下次排程時間前不主動連線）、`conf-reload-interval`（設定自動重載間隔）[^docs-config]。

**任務選擇**：`tasks = inventory,deploy,...` 定義要執行哪些任務與順序（`...` 代表其餘全部）；`no-task = Deploy` 可停用特定任務[^docs-config]。

**代理與驗證**：`proxy`（或 `none` 忽略環境變數）、`user`／`password`（HTTP 基本驗證）、`oauth-client-id`／`oauth-client-secret`（GLPI 11+ 的 OAuth2 用戶端憑證）[^docs-config]。

**SSL／TLS**：`ca-cert-dir`、`ca-cert-file`、`ssl-cert-file`、`ssl-key-file`、`ssl-fingerprint`、`no-ssl-check`（停用憑證驗證，僅建議測試環境使用）[^docs-config]。

**內建網頁介面**：`no-httpd`（停用）、`httpd-ip`、`httpd-port`（預設 62354）、`httpd-trust`（免驗證權杖的可信任來源 IP／CIDR）[^docs-config]。

**記錄**：`logger = stderr,file,syslog`、`logfile`、`logfile-maxsize`、`debug = 0|1|2`[^docs-config]。

**盤點細部選項**：`tag`（附加標籤）、`no-category`（略過的分類）、`json`／`html`（輸出格式）、`full-inventory-postpone`（部分盤點可延後幾次才送完整盤點）、`required-category`、`scan-homedirs`、`scan-profiles`、`backend-collect-timeout`（模組執行逾時，預設 300 秒）、`itemtype`（GLPI 11+ 自訂資產型別）[^docs-config]。

**遠端盤點**：`remote = hostname:5985:user:pass`、`remote-workers = 5`[^docs-config]。

### 伺服器 URL 對照表

`server` 參數需依 GLPI 版本與外掛（plugin）用法調整[^docs-config][^docs-install]：

| GLPI 版本／外掛 | server URL 格式 |
|---|---|
| GLPI 9.5.x + FusionInventory 外掛 | `https://my-glpi-server/plugins/fusioninventory/` |
| GLPI 10+（原生盤點，免外掛） | `https://my-glpi-server/` 或 `https://my-glpi-server/glpi` |
| GLPI 10 + GlpiInventory 外掛 | `https://my-glpi-server/marketplace/glpiinventory/` |
| GLPI 11+ + GlpiInventory 外掛 | `https://my-glpi-server/plugins/glpiinventory/` |

補充說明：若安裝在 IIS 上，可能需要在 URL 結尾加上 `index.php`；若值不以 `http://` 或 `https://` 開頭，會被視為主機名稱並解讀為 `http://hostname/inventory`；`server` 亦可用逗號指定多個目標[^docs-install]。

## 命令列用法

`glpi-agent` 的基本語法為 `glpi-agent [options] [--server URI | --local PATH]`[^docs-man]。

```mermaid
flowchart TD
    A[glpi-agent] --> B{目標設定}
    B -->|--server URI| C[送到 GLPI 伺服器]
    B -->|--local PATH| D[寫入本機檔案/目錄]
    C --> E{執行模式}
    D --> E
    E -->|--daemon| F[受管模式: 常駐背景, 由伺服器控制排程]
    E -->|無 --daemon, 由 cron 觸發| G[半受管模式: 代理程式控制排程]
    E -->|glpi-inventory 等獨立指令| H[自主模式: 可離線作業]
```

### 常用選項

- **目標**：`-s, --server=URI`、`-l, --local=PATH`[^docs-man]。
- **排程**：`--delaytime=LIMIT`、`--lazy`、`--set-forcerun`[^docs-man]。
- **任務**：`--list-tasks`、`--tasks=TASK1,TASK2,...`、`--no-task=TASK`[^docs-man]。
- **盤點**：`--no-category`、`--list-categories`、`--json`、`--html`、`-f, --force`、`--partial=CATEGORY`、`--full`、`--full-inventory-postpone=NUM`、`--additional-content=FILE`[^docs-man]。
- **遠端／ESX**：`--remote`、`--remote-workers`、`--esx-itemtype`[^docs-man]。
- **網路與驗證**：`-P, --proxy`、`-u, --user`、`-p, --password`、`--ca-cert-file`、`--ssl-cert-file`、`--no-ssl-check`、`-C, --no-compression`、`--timeout`[^docs-man]。
- **網頁介面**：`--no-httpd`、`--httpd-ip`、`--httpd-port`、`--httpd-trust`、`--listen`[^docs-man]。
- **設定**：`--config=file|registry|none`、`--conf-file=FILE`、`--conf-reload-interval=SECONDS`、`--features=FEATURE`[^docs-man]。
- **執行**：`-w, --wait=LIMIT`、`-d, --daemon`、`--no-fork`、`--pidfile`、`-t, --tag`、`--debug`（可重複）、`--vardir`、`--setup`、`--version`[^docs-man]。

### 執行範例

```bash
# 一次性盤點並送往伺服器
glpi-agent --server https://my-glpi-server/

# 以常駐服務（受管模式）執行
glpi-agent --server https://my-glpi-server/ --daemon

# 隨機延遲後執行（適合放進 cron 分散負載）
glpi-agent --server https://my-glpi-server/ --wait=1800

# 輸出本機 JSON 盤點檔
glpi-inventory --json > inventory.json

# 列出可用任務與盤點分類
glpi-agent --list-tasks
glpi-agent --list-categories
```

## 三種執行模式

1. **受管模式（Managed mode）**：使用 `--daemon` 常駐執行，伺服器同時控制排程與執行計畫，代理程式會監聽 62354 埠以接收臨時請求[^docs-usage]。
2. **半受管模式（Half-managed mode）**：不帶 `--daemon`，由 cron／工作排程器觸發；代理程式決定執行時機，伺服器決定執行計畫[^docs-usage]。
3. **自主模式（Autonomous mode）**：使用獨立指令（`glpi-inventory`、`glpi-netdiscovery`、`glpi-netinventory`、`glpi-esx` 等），代理程式自行控制排程與計畫，可離線作業[^docs-usage][^docs-tasks]。

## 與 GLPI 伺服器整合

- **主動上傳（remote mode）**：設定 `server` 後，代理程式會與 GLPI 伺服器進行 prolog 交換，再傳送盤點資料，支援壓縮、TLS、HTTP 基本驗證與 OAuth2[^docs-config]。
- **本機模式（local mode）**：以 `--local` 產生盤點檔後，可透過 GLPI 網頁介面（Administration > Inventory > Import）匯入，或使用 `glpi-injector` 工具注入[^docs-config][^docs-man]：
  ```bash
  glpi-injector --file inventory.json --url http://glpi/
  ```
- **OAuth2 設定（GLPI 11+）**：在 GLPI 的 Configuration > OAuth2 Clients 建立用戶端，`Grants` 設為 `Client credentials`、`Scope` 設為 `inventory`，再將取得的 `client_id` 與 `client_secret` 填入代理程式設定[^docs-config]。
- **相容性**：代理程式可向下相容舊版 FusionInventory for GLPI 外掛，會偵測伺服器版本並自動調整協定（外掛使用 XML、GLPI 原生盤點使用 JSON）[^docs-config]。

## 疑難排解

```bash
glpi-agent --version        # 顯示版本
glpi-agent --setup          # 顯示安裝目錄等環境資訊
glpi-agent --list-tasks     # 列出可用任務
glpi-agent --server http://glpi/ --debug             # 一般除錯
glpi-agent --server http://glpi/ --debug --debug     # 進階除錯
```

若連線失敗，建議依序檢查：`server` URL 是否對應正確的 GLPI 版本／外掛路徑、TLS 憑證是否被信任（`--no-ssl-check` 僅供測試）、代理伺服器設定、以及防火牆是否允許代理程式連線至伺服器，或允許伺服器連線至代理程式的 62354 埠[^docs-man][^docs-config]。

## 參考文獻

GLPI Agent. (n.d.). *GLPI Agent documentation*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/

GLPI Agent. (n.d.). *Installation*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/installation/index.html

GLPI Agent. (n.d.). *Configuration*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/configuration.html

GLPI Agent. (n.d.). *Usage*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/usage.html

GLPI Agent. (n.d.). *Tasks*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/tasks/index.html

GLPI Agent. (n.d.). *glpi-agent manual page*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/man/glpi-agent.html

GLPI Agent. (n.d.). *Windows command line installation*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/installation/windows-command-line.html

GLPI Agent. (n.d.). *Linux AppImage installation*. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/installation/linux-appimage.html

GLPI Project. (n.d.). *glpi-project/glpi-agent*. GitHub. Retrieved 2026-12-11, from https://github.com/glpi-project/glpi-agent

GLPI Project. (2026, October 8). *GLPI Agent v1.21* [Release]. GitHub. Retrieved 2026-12-11, from https://github.com/glpi-project/glpi-agent/releases

[^gh-repo]: GLPI Project. (n.d.). glpi-project/glpi-agent. GitHub. Retrieved 2026-12-11, from https://github.com/glpi-project/glpi-agent
[^gh-api]: GitHub REST API. (n.d.). Repository metadata for glpi-project/glpi-agent (stars, forks, subscribers). Retrieved 2026-12-11, from https://api.github.com/repos/glpi-project/glpi-agent
[^gh-api-release]: GitHub REST API. (2026, October 8). Latest release for glpi-project/glpi-agent (tag 1.21). Retrieved 2026-12-11, from https://api.github.com/repos/glpi-project/glpi-agent/releases/latest
[^docs-index]: GLPI Agent. (n.d.). GLPI Agent documentation. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/index.html
[^docs-install]: GLPI Agent. (n.d.). Installation. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/installation/index.html
[^docs-appimage]: GLPI Agent. (n.d.). Linux AppImage installation. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/installation/linux-appimage.html
[^docs-win-cli]: GLPI Agent. (n.d.). Windows command line installation. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/installation/windows-command-line.html
[^docs-config]: GLPI Agent. (n.d.). Configuration. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/configuration.html
[^docs-usage]: GLPI Agent. (n.d.). Usage. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/usage.html
[^docs-tasks]: GLPI Agent. (n.d.). Tasks. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/tasks/index.html
[^docs-man]: GLPI Agent. (n.d.). glpi-agent manual page. Retrieved 2026-12-11, from https://glpi-agent.readthedocs.io/en/latest/man/glpi-agent.html
