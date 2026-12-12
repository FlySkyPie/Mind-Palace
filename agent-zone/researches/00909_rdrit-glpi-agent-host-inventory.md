# 如何正確設定 `rdrit/glpi-agent` 容器，讓 GLPI Agent 讀取「宿主機」資訊

> 本報告探討第三方 Docker 映像 `rdrit/glpi-agent` 的設定方式，並回答一個核心問題：**當 GLPI Agent 被放進 Docker 容器執行時，如何讓它盤點（inventory）真正的宿主機（host machine），而不是容器本身。** 報告為獨立文件，所有背景與脈絡均收錄於內文。

---

## 1. 摘要（TL;DR）

- `rdrit/glpi-agent` 是法國 IT 部落格 RDR-IT（作者 Romain Drouche）維護的第三方映像，把官方的 GLPI Agent 打包進 Debian 13 容器，並內建 **Toolbox** 外掛與 **network task** 外掛[^rdrithub][^rdrit-desc]。
- 該映像**只透過少數環境變數對外設定**（`GLPI_SERVER`、`GLPI_TAG`、`GLPI_HTTPD` 等），沒有任何「盤點宿主機」的專用開關[^rdrit-env]。
- GLPI Agent **本質上是設計來盤點「它自己執行的這台機器」**。它有一組偵測邏輯（`Vmsystem.pm`），一旦發現自己在容器內，就會把 `VMSYSTEM` 標記為 `Docker`、用容器 ID 覆蓋硬體 UUID、並清空 BIOS 序號（SSN）[^vmsystem]。
- 因此，**單靠掛載宿主機的 `/sys`、`/proc`、`/etc` 並不足以**讓代理「以為」自己在宿主機上；它仍會偵測到 Docker 環境[^amy]。
- GLPI Agent **沒有** `--chroot`、`--root-dir` 之類的「指定替代根目錄」選項，無法原生地盤點另一台機器[^amy]。
- 依「你真正想達成的目的」有三條路線，見 [第 5 節](#5-三條可行路線與範例)。

---

## 2. 映像概述

| 項目 | 內容 |
| --- | --- |
| 映像名稱 | `rdrit/glpi-agent`（私有 registry 鏡像：`forge.rdr-it.com/dockerfiles/glpi-agent`）[^rdrithub] |
| 維護者 | Romain Drouche（RDR-IT）[^rdrit-desc] |
| 底層系統 | Debian 13 "Trixie" |
| 架構 | 僅 `linux/amd64`[^rdrit-tags] |
| 版本標籤 | `latest`、`1.21`、`1.20`、`1.19`、`1.18`、`1.17`、`1.16`、`1.15`[^rdrit-tags] |
| 最後更新 | `1.21` 約 2026-10-16 推送[^rdrit-tags] |
| 對外連接埠 | `62354/tcp`（內建 Web 介面與 Toolbox）[^rdrit-env] |
| Entrypoint | `/usr/local/bin/docker-entrypoint.sh`[^rdrit-env] |
| 內建外掛 | `glpi-agent-task-network`（SNMP 網路探索／盤點）、Toolbox 外掛[^rdrit-desc] |
| 已宣告 Volume | `/etc/glpi-agent`（設定）、`/var/lib/glpi-agent`（執行期資料）[^rdrit-env] |
| Docker Hub 拉取數 | 約 28,889 次（截至資料取得時）[^rdrit-tags] |

> 上游官方專案 `glpi-project/glpi-agent` 約 532 顆星[^ghstars]；`rdrit/glpi-agent` 本身是社群封裝，並非官方發行版。官方並未以 Docker 形式發佈代理[^amy]。

### 2.1 支援的環境變數

映像的 entrypoint 會讀取下列變數並轉成 `glpi-agent` 的命令列參數[^rdrit-env]：

| 變數 | 說明 | 預設值 |
| --- | --- | --- |
| `GLPI_SERVER` | GLPI 伺服器 URL，**必填**（未設定則容器不啟動） | `""` |
| `GLPI_SERVER_SSL_FINGER_PRINT` | 以憑證指紋（fingerprint）信任伺服器 | `""` |
| `GLPI_SERVER_NO_SSL_CHECK` | 停用 SSL 憑證驗證（`true`/`false`） | `false` |
| `GLPI_TAG` | 加在盤點結果上的標籤 | `docker-glpi-agent` |
| `GLPI_DEBUG` | 除錯模式（`true`/`false`） | `false` |
| `GLPI_HTTPD` | 啟用內建 Web 伺服器（`true`/`false`） | `true` |
| `GLPI_HTTPD_PORT` | 內建 Web 伺服器連接埠 | `62354` |
| `GLPI_TOOLBOX_ENABLE` | 啟用 Toolbox 外掛 | `1` |
| `GLPI_TOOLBOX_AUTH_ENABLE` | 啟用 Toolbox 基本驗證 | `false` |
| `GLPI_TOOLBOX_AUTH_USER` | Toolbox 驗證使用者 | `""` |
| `GLPI_TOOLBOX_AUTH_PASSWORD` | Toolbox 驗證密碼 | `""` |
| `GLPI_TOOLBOX_AUTH_PORT` | Toolbox 驗證連接埠 | `62354` |

映像 Dockerfile 另以**建置期**變數 `GLPI_AGENT_VERSION`、`GLPI_AGENT_URL` 等從官方 GitHub Releases 下載 `.deb` 套件，這些並非執行期設定[^rdrit-env]。

### 2.2 官方 `glpi-agent` 的關鍵命令列參數

映像的 entrypoint 最終是呼叫官方 `glpi-agent` 執行檔，因此官方參數同樣適用[^config][^manpage]：

| agent.cfg 參數 | 命令列旗標 | 說明 |
| --- | --- | --- |
| `server` | `-s`, `--server=URI` | 目標 GLPI 伺服器；不以 `http(s)://` 開頭時會被改寫為 `http://host/inventory` |
| `local` | `-l`, `--local=PATH` | 將結果寫到本機（目錄、檔案，或 `-` 代表 STDOUT） |
| `tag` | `-t`, `--tag=TAG` | 為盤點結果加上任意標籤 |
| `backend-collect-timeout` | `--backend-collect-timeout=TIME` | 盤點模組執行逾時秒數（預設 180） |
| `no-ssl-check` | `--no-ssl-check` | 停用伺服器 SSL 驗證 |
| `ssl-fingerprint` | `--ssl-fingerprint=FPR` | 以指紋信任伺服器憑證 |
| `proxy` | `-P`, `--proxy=PROXY` | HTTP 代理 |
| `httpd-port` | `--httpd-port=PORT` | 內建 Web 介面連接埠（預設 62354） |
| `httpd-trust` | `--httpd-trust=IP` | 免驗證即可下指令的信任 IP/網段 |
| `logfile` | `--logfile=FILE` | 記錄檔路徑 |
| `assetname-support` | `--assetname-support=1\|2\|3` | 資產名稱格式：1=短名稱、2=原主機名（可為 FQDN）、3=盡量用 FQDN |

> 注意：**不存在** `--hostname`、`--extra`、`--httpd`（裸參數）這幾個選項；主機名稱並非可任意指定，若要重新推導需刪除 `var` 目錄下的 `GLPI-Agent.dump`[^config]。

---

## 3. GLPI Agent 如何判斷自己在哪種環境執行

代理內的 `lib/GLPI/Agent/Task/Inventory/Vmsystem.pm` 會依序偵測執行環境，並決定 `VMSYSTEM` 值[^vmsystem]：

```mermaid
flowchart TD
    A[開始 _getType 偵測] --> B{/proc/1/environ<br/>含 container= ?}
    B -- 是 --> C[systemd-nspawn / LXC]
    B -- 否 --> D{存在 /.dockerinit<br/>或 /.dockerenv ?}
    D -- 是 --> E[Docker]
    D -- 否 --> F{/proc/self/status<br/>含 envID ?}
    F -- 是 --> G[OpenVZ / Virtuozzo]
    F -- 否 --> H{WSLInterop 等指標?}
    H -- 是 --> I[WSL]
    H -- 否 --> J{BIOS/DMI 廠商字串<br/>dmidecode 判定}
    J -- VMware/Hyper-V/QEMU/Xen/VirtualBox --> K[對應 Hypervisor]
    J -- 都不符 --> L[Physical 實體機]
```

### 3.1 容器內的特殊處理

當偵測結果為 `Docker` 時，代理會做三件事[^vmsystem]：

1. 先用 `/proc/self/mountinfo` 的 `/docker/containers/([0-9a-f]{12})` 取出 **12 碼容器短 ID**（cgroup v2）。
2. 失敗時退回讀 `/proc/1/cgroup` 的 `/docker/([0-9a-f]{12})`（cgroup v1）。
3. 將 `HARDWARE.UUID` 設為該容器 ID，並**清空 `BIOS.SSN`**，避免回報宿主機的序號。

此邏輯的用意是：當代理跑在容器內時，`dmidecode` 讀到的其實是**宿主機**的 DMI 資料，所以必須用容器 ID 覆蓋，避免與宿主機的資產在 GLPI 內互相衝突[^vmsystem]。

> 相關修正：Issue #979（2025 年 7 月）把 Docker 偵測順序提到硬體虛擬化偵測之前，解決「Docker 容器跑在 VirtualBox 內卻被回報為 virtualbox」的問題[^issue979]。

### 3.2 代理會讀取的系統資源

| 資源 | 用途 |
| --- | --- |
| `/proc/cpuinfo`、`/proc/meminfo` | CPU、記憶體資訊 |
| `/proc/mounts` | 檔案系統掛載 |
| `/proc/1/environ`、`/.dockerenv`、`/proc/1/cgroup`、`/proc/self/mountinfo` | 容器／虛擬化偵測 |
| `/sys/class/dmi/id/*` | BIOS、系統 UUID、機箱類型 |
| `dmidecode`、`lspci`、`hdparm`（外部指令） | DMI、PCI、磁碟資訊 |
| `docker ps`、`docker inspect` | 列出宿主機上的容器 |

（資料來源：官方原始碼模組[^vmsystem][^dockerpm][^amy]。）

---

## 4. 為什麼「在容器內跑代理」預設只盤點到容器

當你把 `rdrit/glpi-agent` 用最直覺的方式啟動：

```bash
docker run -d \
  --name glpi-agent \
  -p 62354:62354 \
  -e GLPI_SERVER=https://glpi.example.com \
  rdrit/glpi-agent:latest
```

代理會[^vmsystem][^amy]：

1. 偵測到 `/.dockerenv`，判定 `VMSYSTEM = Docker`。
2. 以容器短 ID 作為硬體 UUID，清空 BIOS 序號。
3. 讀到的 CPU／記憶體／磁碟是**容器可見範圍**（受 cgroup 限制）。
4. 預設**看不到**宿主機的 PCI 裝置、實體磁碟、完整網路介面。

結果就是：GLPI 上出現的是一台「名為 container-id 的 Docker 虛擬機」，而不是你的實體伺服器。

---

## 5. 三條可行路線與範例

依你真正想要的結果，有三種策略。**請先釐清目標**，因為它們互不相容：

### 路線 A：真的要在容器內盤點宿主機（可行但需「繞過偵測」）

這是原始問題最直接的解讀。要點有二：

1. **掛載宿主機資源**並賦予足夠權限，讓 `dmidecode`／`lspci`／讀取 DMI 成功。
2. **讓代理不要把自己當成 Docker**（否則 UUID 會被覆蓋）。

範例 `docker-compose.yml`：

```yaml
services:
  glpi-agent-host:
    image: rdrit/glpi-agent:latest
    container_name: glpi-agent-host
    network_mode: host        # 與宿主機共用網路身分
    pid_mode: host            # /proc 反映宿主機
    privileged: true          # 讓 dmidecode / lspci 可存取 DMI、PCI
    restart: unless-stopped
    environment:
      - GLPI_SERVER=https://glpi.example.com
      - GLPI_SERVER_NO_SSL_CHECK=true
      - GLPI_TAG=host-inventory
    volumes:
      - /sys/class/dmi/id:/sys/class/dmi/id:ro   # 宿主機 BIOS/DMI
      - /etc/hostname:/etc/hostname:ro           # 宿主機主機名
      - /etc/machine-id:/etc/machine-id:ro       # 宿主機 machine-id
      - /var/log:/var/log:ro                     # dmesg 等
      - /var/run/docker.sock:/var/run/docker.sock:ro  # 讓代理可列出宿主機容器
    cap_add:
      - SYS_RAWIO    # dmidecode 讀取 DMI 表
      - SYS_ADMIN
```

**關鍵限制**：即使做了上述掛載，`Vmsystem.pm` 仍會因為 `/.dockerenv`、`/proc/1/environ` 而判定為 Docker，進而覆蓋 UUID、清空 SSN[^vmsystem][^amy]。若你希望它以「實體機」身分回報，唯一可靠作法是**修改（patch）`Vmsystem.pm`**，例如在 `_getType()` 內加一個環境變數開關，設定該變數時直接 `return 'Physical'`[^amy]。這需要自建映像，且升級代理時要重新套用修補。

> 官方維護者（g-bougard）對「在容器內盤點宿主機」的立場，是**建議直接在宿主機上原生安裝代理**，容器內代理則用於盤點容器自身[^amy]。

### 路線 B：在宿主機原生安裝代理（官方建議）

若目的是**正確、穩定地盤點宿主機**，最受推薦且最少坑的做法，是在宿主機作業系統上直接安裝 GLPI Agent[^rdrit-parc][^amy]：

```bash
wget https://github.com/glpi-project/glpi-agent/releases/download/1.21/glpi-agent-1.21-linux-installer.pl
sudo perl glpi-agent-1.21-linux-installer.pl
sudo systemctl status glpi-agent
```

如此代理會以 systemd 服務執行、內建 Web 介面在 `http://127.0.0.1:62354`，並**正確**讀取宿主機的硬體、OS、軟體清單、防毒、Docker 容器清單等[^rdrit-parc]。

### 路線 C：容器只做「盤點容器自身」或「網路盤點」，宿主機另裝代理

`rdrit/glpi-agent` 的設計初衷其實是**網路盤點**（透過內建的 network task 與 Toolbox 掃描交換器、印表機等 SNMP 裝置）[^rdrit-desc][^rdrit-net]。若你要盤點的是「宿主機上跑的一堆容器」，建議：

- 宿主機原生代理負責盤點實體機與列出所有容器（見 `Virtualization/Docker.pm`，只要 `docker` 指令可用就會執行 `docker ps -a`，於 GLPI 以 `VMTYPE=docker` 呈現）[^dockerpm]。
- 各容器內再各跑一個代理盤點自身軟體，透過**容器 ID 作為 UUID** 與宿主機清單對應，避免資產衝突[^vmsystem][^amy]。

### 5.1 GLPI 伺服器端必要設定

無論走哪條路線，若要讓 Docker 容器正確出現在 GLPI，需在 GLPI 後台確認[^issue787][^issue1035]：

- **Administration → Inventory → Configuration** 勾選匯入虛擬機（Import VirtualMachine）。
- 決定是否啟用「為虛擬機建立電腦資產」；若啟用，每個容器會變成獨立電腦資產，可能不是你想要的結果。

---

## 6. 風險與限制總表

| 面向 | 結論 |
| --- | --- |
| 有 `--chroot` / `--root-dir` 嗎？ | **沒有**，代理無法指定替代根目錄盤點他機[^amy] |
| 掛載 `/proc`、`/sys`、`/etc` 足夠嗎？ | **不足**，代理仍會偵測到 Docker[^vmsystem][^amy] |
| `--pid=host` 有用嗎？ | 部分有用（`/proc` 反映宿主機），但 `/.dockerenv` 與 `/proc/1/environ` 仍存在[^amy] |
| `--network=host` 有用嗎？ | 僅影響網路，不改變盤點內容[^amy] |
| `--privileged` / `--cap-add=SYS_RAWIO`？ | 讓 `dmidecode` 可用；否則只能退回讀 `/sys/class/dmi/id/*`[^amy] |
| `lspci` 在容器內？ | 通常失敗，除非能存取 `/dev/bus/pci` 與 PCI 資料庫，PCI 匯流排本質上難以容器化[^amy] |
| 容器 UUID 衝突？ | 代理會用容器 ID 當 UUID 以避免與宿主機衝突[^vmsystem] |
| 映像架構 | 僅 `linux/amd64`，ARM 需自行建置[^rdrit-tags] |
| 升級維護 | 若採 patch `Vmsystem.pm` 的方式，每次升級代理都需重新套用[^amy] |

---

## 7. 結論

- `rdrit/glpi-agent` 是一個方便的社群封裝，**其定位是網路盤點與容器自身盤點**，並非為「在容器內盤點宿主機」而設計[^rdrit-desc]。
- GLPI Agent 的 `Vmsystem.pm` 會主動辨識容器並改寫 UUID／序號，因此**光靠掛載與權限無法讓它回報成宿主機**[^vmsystem]。
- 要「正確」讓代理讀取宿主機資訊，**最可靠的是在宿主機原生安裝代理（路線 B）**；若堅持容器化，則必須自建映像並修補 `Vmsystem.pm`，同時以 `--privileged`、`--pid=host`、`--network=host` 及掛載宿主機 `/sys/class/dmi/id`、`/etc/hostname`、`/etc/machine-id` 才能逼近宿主機視角（路線 A）[^amy]。
- 若目標是「盤點宿主機上的多個容器」，建議採路線 C：宿主機原生代理 + 各容器內代理，靠容器 ID 對應[^vmsystem][^dockerpm]。

---

## 參考文獻

[^rdrithub]: RDR-IT. (n.d.). *rdrit/glpi-agent*. Docker Hub. Retrieved 2026-12-12, from https://hub.docker.com/r/rdrit/glpi-agent

[^rdrit-desc]: RDR-IT. (n.d.). *rdrit/glpi-agent — 記述與說明（Conteneur Docker pour déployer l'agent GLPI et centraliser l'inventaire réseau）*. Docker Hub repository API. Retrieved 2026-12-12, from https://hub.docker.com/v2/repositories/rdrit/glpi-agent/

[^rdrit-env]: RDR-IT. (n.d.). *rdrit/glpi-agent — 映像標籤與層（ENV / VOLUME / EXPOSE / ENTRYPOINT）*. Docker Hub. Retrieved 2026-12-12, from https://hub.docker.com/r/rdrit/glpi-agent

[^rdrit-tags]: RDR-IT. (n.d.). *rdrit/glpi-agent tags*. Docker Hub. Retrieved 2026-12-12, from https://hub.docker.com/r/rdrit/glpi-agent/tags

[^config]: GLPI Project. (n.d.). *Configuration*. GLPI Agent Documentation. Retrieved 2026-12-12, from https://glpi-agent.readthedocs.io/en/latest/configuration.html

[^manpage]: GLPI Project. (n.d.). *glpi-agent(1) — Man page*. GLPI Agent Documentation. Retrieved 2026-12-12, from https://glpi-agent.readthedocs.io/en/latest/man/glpi-agent.html

[^vmsystem]: GLPI Project. (n.d.). *lib/GLPI/Agent/Task/Inventory/Vmsystem.pm*. GLPI Agent source code (develop branch). Retrieved 2026-12-12, from https://raw.githubusercontent.com/glpi-project/glpi-agent/develop/lib/GLPI/Agent/Task/Inventory/Vmsystem.pm

[^dockerpm]: GLPI Project. (n.d.). *lib/GLPI/Agent/Task/Inventory/Virtualization/Docker.pm*. GLPI Agent source code (develop branch). Retrieved 2026-12-12, from https://raw.githubusercontent.com/glpi-project/glpi-agent/develop/lib/GLPI/Agent/Task/Inventory/Virtualization/Docker.pm

[^issue979]: GLPI Project. (2025). *Docker VmSystem detected as VirtualBox (Issue #979)*. GitHub. Retrieved 2026-12-12, from https://github.com/glpi-project/glpi-agent/issues/979

[^issue787]: GLPI Project. (2024). *Docker containers not reported in GLPI (Issue #787)*. GitHub. Retrieved 2026-12-12, from https://github.com/glpi-project/glpi-agent/issues/787

[^issue1035]: GLPI Project. (2025). *docker containers not inventorized correctly (Issue #1035)*. GitHub. Retrieved 2026-12-12, from https://github.com/glpi-project/glpi-agent/issues/1035

[^rdrit-parc]: Drouche, R. (2025, June 20). *GLPI 11 – configurer l'inventaire de parc avec GLPI Agent*. RDR-IT. Retrieved 2026-12-12, from https://rdr-it.com/glpi-11-configurer-inventaire-de-parc-avec-glpi-agent/

[^rdrit-net]: Drouche, R. (2025, August 15). *GLPI 11 : configurer l'inventaire automatique du réseau avec GLPI Agent*. RDR-IT. Retrieved 2026-12-12, from https://rdr-it.com/glpi-11-configurer-inventaire-automatique-reseau-glpi-agent/

[^ghstars]: GLPI Project. (n.d.). *glpi-agent — 上游官方專案*. GitHub. Retrieved 2026-12-12, from https://github.com/glpi-project/glpi-agent

[^amy]: 本報告之宿主機盤點分析（Vmsystem 偵測順序、掛載與權限限制、無 chroot 選項、維護者建議等）綜合整理自上述官方原始碼與文件，以及 GLPI Agent `RemoteInventory` 任務文件：GLPI Project. (n.d.). *Remote Inventory task*. GLPI Agent Documentation. Retrieved 2026-12-12, from https://glpi-agent.readthedocs.io/en/latest/tasks/remote-inventory.html
