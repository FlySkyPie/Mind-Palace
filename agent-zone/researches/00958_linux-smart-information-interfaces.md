# Linux 上可靠取得 S.M.A.R.T. 資訊的介面與工具調查

## 摘要

S.M.A.R.T.（Self-Monitoring, Analysis and Reporting Technology，自我監控、分析與報告技術）是硬碟與固態硬碟內建的健康監測機制[^smartwiki]。在 Linux 上，「介面」一詞可涵蓋多個層次：核心層的裝置存取機制（ioctl / SG_IO / NVMe admin command）、使用者空間的命令列工具（`smartctl`、`nvme-cli`）、函式庫（libatasmart、libblockdev、libnvme）、行程間通訊中介層（udisks2 的 D-Bus 介面），以及圖形化或網頁化的前端（GNOME Disks、GSmartControl、KDE Plasma Disks、Cockpit、Scrutiny 等）。

本報告的結論是：**最可靠、支援最廣、層級最低的介面是 smartmontools 的 `smartctl`**；它直接對裝置送出 ATA/SCSI/NVMe 命令，不依賴任何常駐服務、D-Bus 或桌面環境[^archwiki]。若需程式化存取且系統已運行 udisks2，則 `org.freedesktop.UDisks2.Drive.Ata` D-Bus 介面是最佳的高階選擇[^udisksata]。本報告逐一整理各介面的運作原理、可靠性、限制與適用情境。

---

## 一、什麼是 S.M.A.R.T.

S.M.A.R.T. 是一套內建於大多數現代 ATA/SATA、SCSI/SAS 與 NVMe 磁碟的監測技術，用以回報磁碟的各種健康指標（如溫度、通電時數、重新分配磁區數、可用備用區、耗損百分比等），在多數情況下可提供磁碟劣化與故障的早期預警[^smartmontools]。S.M.A.R.T. 並非單一協定：ATA/SCSI 磁碟以「屬性表（attributes）」與「整體健康狀態」呈現，NVMe 磁碟則以規格定義的「SMART/Health Information Log（Log ID 02h）」頁面呈現[^nvmesmartlog]。

---

## 二、底層存取機制

所有工具最終都必須透過核心提供的裝置存取路徑向磁碟下命令。理解這一層有助於判斷各工具「可靠與否」：

- **ATA/SATA**：透過 Linux 的 libata 子系統，以 SCSI-ATA Translation（SAT）或原生 IDE 命令送出 ATA pass-through 命令。核心以 ioctl 對外暴露[^archwiki]。
- **SCSI/SAS**：透過 SCSI generic（`/dev/sgX`）介面送出 INQUIRY、READ LOG 等命令[^smartctl]。
- **NVMe**：透過 NVMe 字元裝置（`/dev/nvme0`）的 ioctl，送出 NVMe Admin Command「Get Log Page」（opcode 0x02）以取得 SMART/Health 記錄頁[^nvmeman]。

換言之，`smartctl`、`nvme-cli`、udisks2 等上層工具只是以不同的方式包裝同一組核心命令。

```mermaid
flowchart TB
    subgraph Userspace[使用者空間]
        A[smartctl / smartd]
        B[nvme-cli]
        C[udisksd 常駐服務]
        D[libatasmart / libblockdev]
        E[libnvme]
    end
    subgraph GUI[前端]
        F[GNOME Disks]
        G[GSmartControl]
        H[KDE Plasma Disks]
        I[Cockpit / Scrutiny / Netdata]
    end
    A -->|ioctl / SG_IO| K[Linux Kernel]
    B -->|NVMe ioctl| K
    E --> B
    D --> C
    C --> K
    F -->|D-Bus| C
    H -->|KAuth 執行 smartctl| A
    G -->|執行 smartctl| A
    I -->|執行 smartctl| A
    K --> HW[(ATA / SCSI / NVMe 磁碟)]
```

---

## 三、命令列工具（最底層、最可靠）

### 1. smartmontools：`smartctl` 與 `smartd`

smartmontools 是 Linux/Unix 上事實上的 S.M.A.R.T. 標準工具組，採 GNU GPL v2 授權[^smartmontools]。內含兩個主程式：

- **`smartctl`**：命令列工具，直接對裝置送出 ATA/SCSI/NVMe 的 S.M.A.R.T. 命令，可查詢健康狀態、讀取屬性、執行自我測試（short/long/conveyance/selective）、檢視錯誤記錄與自我測試記錄，並可啟用/停用 S.M.A.R.T.[^archwiki]。支援 ATA/SATA、SCSI/SAS、NVMe，以及多種 RAID 控制器（3ware、MegaRAID、Areca、HP、HighPoint 等）與多種 USB 橋接晶片[^smartctl]。
- **`smartd`**：常駐守護行程，依 `/etc/smartd.conf` 週期性（預設每 30 分鐘）輪詢裝置、記錄屬性變化、執行排程自我測試，並可於偵測到故障時寄送郵件或執行自訂腳本[^smartd]。

自 7.0 版起支援 JSON 輸出（`-j` / `--json`），便於腳本與其他程式解析，是自動化監控與資料庫整合的關鍵[^smartctljson]。

```bash
smartctl -H /dev/sda            # 檢查整體健康狀態
smartctl -a /dev/sda           # 顯示所有資訊
smartctl -x /dev/sda           # 顯示延伸資訊
smartctl -a --json /dev/sda    # JSON 格式
smartctl --scan                # 掃描可用裝置
```

**可靠性評估**：極高。它繞過所有常駐服務、D-Bus 與 polkit，直接與核心通訊，裝置支援最廣、輸出最完整、歷史最悠久，是腳本、監控、診斷與鑑識的首選[^archwiki]。

### 2. nvme-cli：`nvme log smart`

nvme-cli 是官方 NVMe 命令列工具，以 libnvme 為基礎，透過核心 NVMe 驅動的 ioctl 送出 NVMe Admin 命令[^nvmeman]。NVMe 磁碟不使用 ATA 屬性表，而是以規格定義的 SMART/Health Information Log（Log ID 02h）呈現[^nvmesmartlog]。

```bash
nvme log smart /dev/nvme0       # 現行指令
nvme smart-log /dev/nvme0       # 舊版別名（已棄用）
nvme log smart /dev/nvme0 -o json
```

回報欄位包含：Critical Warning、溫度、Available Spare、Percentage Used、Data Units Read/Written、Power Cycles、Power-On Hours、Error Log Entries 等[^nvmeman]。此工具與 ATA 的 S.M.A.R.T. 體系完全獨立，是 NVMe 專用的健康資訊來源。專案採 GPL-2.0 授權，GitHub 星數約 1.9k（擷取於 2026-12-11）[^nvmegithub]。另支援 NVMe-MI（NVM Express Management Interface）進行頻外（out-of-band）管理[^nvmeman]。

### 3. libatasmart：`skdump` 與 `sktest`

libatasmart 是由 Lennart Poettering 撰寫的輕量 C 函式庫，用於讀取與解析 ATA S.M.A.R.T. 資料，設計上可嵌入其他軟體，**不**以取代 smartmontools 為目標[^archwiki]。它隨附 `skdump`（列出 S.M.A.R.T. 資料，輸出類似 `smartctl -a`）與 `sktest`（啟動/中止自我測試）兩個小工具[^archwiki]。其限制是僅支援 ATA、缺乏完整磁碟資料庫，歷史上曾為 GNOME Disks 的後端，現多被 udisks2/libblockdev 取代[^archwiki]。

### 4. hdparm（S.M.A.R.T. 支援極有限）

hdparm 主要用於取得/設定 ATA/SATA 裝置參數（DMA、AAM、電源管理、寫入快取等），S.M.A.R.T. 支援極為有限，主要僅 `-H` 可讀取部分（多為 Hitachi）磁碟的溫度，無法讀取完整屬性表或執行自我測試[^archwiki]。**不建議**作為 S.M.A.R.T. 資訊來源。

### 5. openSeaChest（Seagate，MPL-2.0）

openSeaChest 是 Seagate 釋出的開源儲存診斷與管理工具組，包含 18 個任務導向工具、200 多個命令，支援 SATA、SAS、NVMe 與 USB 介面[^seachest]。其中 `openSeaChest_SMART` 專門用於檢視與分析 S.M.A.R.T.，支援 `--smartCheck`、`--smartAttributes`、`--smartInfo`、`--showSMARTErrorLog`、`--showNvmeHealth`、`--deviceStatistics`、`--showFARM` 等命令[^seachest]。Linux 上以 SG_IO ioctl v3 進行 ATA/SCSI passthrough，NVMe 則使用核心 NVMe 驅動的 ioctl[^seachest]。GitHub 星數約 928（擷取於 2026-12-11）[^seachest]。

---

## 四、函式庫層

| 函式庫 | 語言 | S.M.A.R.T. 範圍 | 存取方式 |
|---|---|---|---|
| libatasmart | C | 僅 ATA | 直接送出 ATA 命令[^archwiki] |
| libblockdev | C/GObject | ATA、SCSI（後端插件） | 插件架構，見下[^libblockdev] |
| libnvme | C | NVMe | NVMe ioctl[^nvmeman] |

**libblockdev** 是 storaged-project 的區塊裝置操作函式庫，採插件架構，內含 SMART 插件。它有兩種後端：預設的 **libatasmart** 後端（直接呼叫 libatasmart，僅支援 ATA、磁碟怪癖處理精簡），以及實驗性的 **smartmontools** 後端（執行 `smartctl` 並解析其 JSON 輸出，支援 ATA 與 SCSI、具備完整磁碟資料庫，但 I/O 較重）[^libblockdev]。

---

## 五、D-Bus 中介層：udisks2 / libblockdev

**udisks2** 是系統層級的 D-Bus 常駐服務（`udisksd`），為儲存裝置的列舉、查詢與操作提供高階介面[^archwiki]。在 S.M.A.R.T. 方面，它對每個磁碟物件暴露 `org.freedesktop.UDisks2.Drive.Ata` 介面[^udisksata]：

- **屬性**：`SmartSupported`、`SmartEnabled`、`SmartUpdated`、`SmartFailing`、`SmartPowerOnSeconds`、`SmartTemperature`、`SmartNumAttributesFailing`、`SmartNumBadSectors`、`SmartSelftestStatus` 等[^udisksata]。
- **方法**：`SmartUpdate()`（重新向磁碟抓取）、`SmartGetAttributes()`（取得完整屬性陣列）、`SmartSelftestStart()`、`SmartSelftestAbort()`、`SmartSetEnabled()`[^udisksata]。

底層 udisksd 透過 libblockdev 的 SMART 插件與磁碟通訊[^libblockdev]。可用 `busctl`、`gdbus` 或 `udisksctl info -b /dev/sda` 查詢[^archwiki]。

**重要限制**：D-Bus 上的 S.M.A.R.T. 資料**非即時**，代表的是最後一次 `SmartUpdate()` 的快取；udisksd 會週期性輪詢，ArchWiki 指出這可能干擾硬碟的待機計時器（待機逾時長於輪詢間隔的硬碟可能無法進入待機）[^archwiki]。此外，此路徑鏈較長（D-Bus → polkit → libblockdev → 核心），高階應用正確但不若 `smartctl` 直接[^archwiki]。

---

## 六、圖形化前端

### 1. GNOME Disks（gnome-disk-utility）

GNOME Disks 是 GNOME 桌面的官方磁碟管理工具（LGPL v2+，C 語言），為 udisks2 的圖形前端[^gnomedisks]。它提供「**SMART Data & Self-Tests…**」視窗：Overall Assessment 會顯示「Disk is OK」，可檢視 SMART Attributes，並可按下「Start Self-test」執行自我測試；GNOME 亦會在磁碟出現關鍵 SMART 值時發出通知[^gnomehelp]。

**存取路徑**：GNOME Disks 透過 udisks2 的 D-Bus 介面（主要是 `org.freedesktop.UDisks2.Drive.Ata`）取得資料，並非直接使用 libatasmart；libatasmart 僅為 udisks2 內部可選（且已於 2.11.0 起標示棄用）的後端插件[^gnomedisks][^udisksata]。支援 IDE/PATA、SATA、NVMe 與 USB 磁碟[^smarttools]。

### 2. GSmartControl

GSmartControl 是 `smartctl`（smartmontools）的圖形前端，採 GPLv3 授權，現行版本 2.0.2[^gsmartcontrol]。它**不自行實作** S.M.A.R.T. 查詢，而是呼叫 `smartctl` 並將輸出以圖形介面呈現[^gsmartcontrol]。特色包含：自動回報並標示異常、啟用/停用 S.M.A.R.T.、執行自我測試（short/long 等）、檢視磁碟身分/能力/屬性/裝置統計、可讀取已存檔的 `smartctl` 輸出作為唯讀虛擬裝置[^gsmartcontrol]。平台支援 Linux、Windows、macOS、FreeBSD 及多種 BSD、Solaris[^gsmartcontrol]。因直接包裝 `smartctl`，其裝置與 USB 橋接支援與 `smartctl` 一致[^gsmartcontrol]。

### 3. KDE Plasma Disks（plasma-disks）

KDE Plasma Disks 是 KDE Plasma 的磁碟健康監控模組（自 Plasma 5.20 起納入），以 **KDED** 守護行程背景執行，並提供 System Settings 的「SMART Status」設定頁[^plasmadisks]。

**關鍵架構**：與常見誤解不同，它**不**使用 udisks2 或 libatasmart 取得 S.M.A.R.T. 資料。裝置探索使用 KDE Solid（其 Linux 後端以 udisks2 列舉裝置），但實際 S.M.A.R.T. 資料是透過 **KAuth** 特權輔助程式以 root 執行 `smartctl --json=c` 取得並解析 JSON，`smartmontools` 為其直接相依套件[^plasmadisks]。背景監控每 24 小時輪詢一次，並透過 Solid 處理熱插拔[^plasmadisks]。它會發送桌面通知（故障為紅色警告、潛在不穩定為黃色資訊），並提供每裝置的「忽略/監控」切換與完整 `smartctl` 報告檢視[^plasmadisks]。

---

## 七、網頁化與集中監控方案

### 1. Cockpit（storage 模組）

Cockpit 是 Red Hat 的網頁式伺服器管理主控台。其儲存模組**使用 udisks2**（透過 D-Bus）取得所有 S.M.A.R.T. 資料，**不**直接呼叫 `smartctl`[^cockpit]。前端查詢 `org.freedesktop.UDisks2.Drive.Ata`（ATA/SATA）與 `org.freedesktop.UDisks2.NVMe.Controller`（NVMe）；udisks2 再委由 libblockdev 的 SMART 插件處理（預設 libatasmart，另存實驗性 smartmontools 後端）[^cockpit]。顯示內容包含：整體評估（Disk is OK / failing）、溫度、通電時數、自我測試狀態、壞軌數、屬性失敗數，並可執行/中止 short、extended 自我測試[^cockpit]。

### 2. Scrutiny

Scrutiny 是硬碟健康儀表板與監控方案，建立於 `smartd`/`smartctl` 之上，補足 `smartd` 缺少的網頁 UI、歷史趨勢記錄、自訂閾值、溫度追蹤與可設定的告警（webhook、email、Discord、Slack、Telegram 等）[^scrutiny]。其 collector 執行 `smartctl --scan --json`、`--info --json`、`--xall --json` 取得裝置資訊與全部 S.M.A.R.T. 資料，解析後上傳 Web API，資料存入 InfluxDB（時序資料庫）[^scrutiny]。預設每日午夜執行一次（可以 `COLLECTOR_CRON_SCHEDULE` 調整）[^scrutiny]。部署支援 all-in-one（omnibus）、hub/spoke（分散式）與免 Docker 手動安裝三種模式，容器需 `--cap-add SYS_RAWIO`（NVMe 另需 `SYS_ADMIN`）[^scrutiny]。GitHub 星數約 8.5k（擷取於 2026-12-11）[^scrutiny]。

### 3. smartctl_exporter（Prometheus）

smartctl_exporter 是 prometheus-community 的 Prometheus exporter，週期性執行 `smartctl`、解析其 JSON 輸出，並在 HTTP 端點（預設 `:9633`）以 Prometheus 指標形式暴露[^smexport]。預設每 60 秒輪詢（`--smartctl.interval`）、每 10 分鐘重新掃描裝置（`--smartctl.rescan`），需 smartmontools >= 7.0[^smexport]。適合已使用 Prometheus/Grafana 生態的環境，便於與既有監控整合。GitHub 星數約 620（擷取於 2026-12-11）[^smexport]。

### 4. Netdata

Netdata 透過 go.d.plugin 的 **`smartctl` 模組**收集 S.M.A.R.T. 資料，使用 Netdata 的特權輔助程式 `ndsudo` 安全地執行 `smartctl --json --scan` 與 `smartctl --json --all <device>`（需 smartmontools 7.0+）[^netdata]。它不使用 `smartd`，而是依自身排程按需執行 `smartctl`[^netdata]。提供每裝置的圖表：SMART 整體狀態、ATA 錯誤記錄數、通電時間、溫度、電源循環次數、SCSI 讀/寫/驗證錯誤率，以及動態解碼的各 S.M.A.R.T. 屬性（標準化與原始值）[^netdata]。**注意**：此整合預設不附帶任何告警，需自行建立[^netdata]。Netdata 專案 GitHub 星數約 81.9k（擷取於 2026-12-11）[^netdata]。

---

## 八、USB 橋接與特殊情境的限制

對外接（USB）磁碟而言，能否取得 S.M.A.R.T. **取決於 USB 橋接晶片**。`smartctl` 支援多種橋接型別，可透過 `-d` 指定：`sat`（SCSI to ATA Translation，最常見，優先嘗試）、`usbjmicron`、`usbcypress`、`usbprolific`、`usbsunplus`，以及 NVMe 橋接的 `sntasmedia`、`sntjmicron`、`sntrealtek`[^smartctl]。已知限制包括：

- **UAS 模式**可能停用 SAT 傳輸，導致 smartmontools 與 hdparm 無法與 SATA 裝置正確通訊，需以 `usb-storage.quirks` 停用 UAS[^archwiki]。
- 部分 Prolific 舊韌體需以 `-d usbjmicron,0` 存取，且不支援 SMART 狀態命令[^smartctl]。
- 許多廉價或老舊的 USB-SATA 轉接器**完全不**通過 ATA 命令，永遠無法取得 S.M.A.R.T.[^smartctl]。

上層堆疊（udisks2/libblockdev/GNOME Disks）理論上具備相同橋接支援，但實務上依賴自動偵測，彈性不及可明確指定型別的 `smartctl`[^archwiki]。

---

## 九、綜合比較

| 介面／工具 | 類型 | S.M.A.R.T. 範圍 | 存取機制 | 相對可靠性 |
|---|---|---|---|---|
| **smartctl / smartd** | CLI + 守護行程 | ATA、SCSI/SAS、NVMe | 直接 ioctl/SG_IO | ★★★★★ 最高[^archwiki] |
| nvme-cli（`nvme log smart`） | CLI | NVMe | NVMe ioctl | ★★★★★（NVMe 專用）[^nvmeman] |
| openSeaChest_SMART | CLI | ATA、SCSI、NVMe | SG_IO / NVMe ioctl | ★★★★☆[^seachest] |
| libblockdev SMART 插件 | C 函式庫 | ATA、SCSI | libatasmart 或 smartctl | ★★★★☆[^libblockdev] |
| libatasmart / skdump | C 函式庫 + CLI | 僅 ATA | 直接 ATA 命令 | ★★★☆☆[^archwiki] |
| udisks2（D-Bus） | 常駐服務 + API | ATA（NVMe 另有介面） | libblockdev | ★★★★☆（有快取延遲）[^udisksata] |
| GNOME Disks | GUI | ATA、SCSI、NVMe、USB | udisks2 D-Bus | ★★★☆☆（僅供人工檢視）[^gnomedisks] |
| GSmartControl | GUI | 同 smartctl | 包裝 smartctl | ★★★★☆[^gsmartcontrol] |
| KDE Plasma Disks | GUI + 背景服務 | 同 smartctl | KAuth 執行 smartctl | ★★★★☆[^plasmadisks] |
| Cockpit storage | Web UI | ATA、NVMe | udisks2 D-Bus | ★★★★☆[^cockpit] |
| Scrutiny | Web UI + 收集器 | 同 smartctl | 執行 smartctl（+InfluxDB） | ★★★★☆[^scrutiny] |
| smartctl_exporter | Prometheus exporter | 同 smartctl | 執行 smartctl | ★★★★☆[^smexport] |
| Netdata | 監控代理 | 同 smartctl | ndsudo 執行 smartctl | ★★★★☆[^netdata] |
| hdparm | CLI | 極有限（多數僅溫度） | ATA ioctl | ★☆☆☆☆[^archwiki] |

```mermaid
flowchart LR
    A[可靠性: 高] --> B[smartctl / smartd]
    A --> C[nvme-cli]
    A --> D[openSeaChest]
    B --> E[以 smartctl 為後端的前端<br/>GSmartControl / KDE / Scrutiny / Netdata / smartctl_exporter]
    F[可靠性: 中高] --> G[udisks2 D-Bus]
    G --> H[GNOME Disks / Cockpit]
    I[可靠性: 低] --> J[hdparm]
```

---

## 十、建議

1. **要最可靠的原始資料**：使用 `smartmontools` 的 `smartctl`（搭配 `--json` 便於程式解析）。它繞過所有中介層，裝置與 USB 橋接支援最廣，是腳本、監控與診斷的基準[^archwiki]。
2. **NVMe 磁碟**：使用 `nvme-cli` 的 `nvme log smart`，因為 NVMe 的健康資訊是規格獨立的 SMART/Health Log 頁面，與 ATA 屬性體系不同[^nvmeman]。
3. **要持續自動監控**：以 `smartd` 做本機告警；若需網頁儀表板與歷史趨勢，選 Scrutiny；若已使用 Prometheus/Grafana，選 smartctl_exporter；若已用 Netdata，啟用其內建 smartctl 模組並自建告警[^scrutiny][^smexport][^netdata]。
4. **要圖形介面人工檢視**：GNOME 桌面用 GNOME Disks、KDE 桌面用 Plasma Disks、需要跨平台且貼近 `smartctl` 完整輸出者用 GSmartControl[^gnomedisks][^plasmadisks][^gsmartcontrol]。
5. **要程式化存取且系統已運行 udisks2**：使用 `org.freedesktop.UDisks2.Drive.Ata` D-Bus 介面，但須注意其資料為快取、非即時，且輪詢可能影響磁碟待機[^udisksata][^archwiki]。
6. **外接 USB 磁碟**：先以 `smartctl -d sat /dev/sdX` 測試；若失敗再依橋接晶片嘗試對應 `-d` 型別；若遇 UAS 問題，以 `usb-storage.quirks` 停用後重試[^smartctl][^archwiki]。

---

## 註腳

[^smartwiki]: S.M.A.R.T. — Wikipedia. (n.d.). Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/S.M.A.R.T.
[^smartmontools]: smartmontools. (n.d.). smartmontools — Home page. Retrieved 2026-12-11, from https://www.smartmontools.org/
[^archwiki]: ArchWiki. (n.d.). S.M.A.R.T. — ArchWiki. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/S.M.A.R.T.
[^smartctl]: smartmontools. (n.d.). smartctl(8) — smartctl man page. Retrieved 2026-12-11, from https://man.archlinux.org/man/smartctl.8
[^smartd]: smartmontools. (n.d.). smartd(8) — smartd man page. Retrieved 2026-12-11, from https://man.archlinux.org/man/smartd.8
[^smartctljson]: smartmontools. (n.d.). smartctl JSON output. Retrieved 2026-12-11, from https://www.smartmontools.org/wiki/JsonOutput
[^nvmesmartlog]: linux-nvme. (n.d.). nvme-log-smart(1) — nvme log smart man page. Retrieved 2026-12-11, from https://man.archlinux.org/man/nvme-log-smart.1.en
[^nvmeman]: linux-nvme. (n.d.). nvme(1) — nvme-cli man page. Retrieved 2026-12-11, from https://man.archlinux.org/man/nvme.1.en
[^nvmegithub]: linux-nvme. (n.d.). nvme-cli. GitHub. Retrieved 2026-12-11, from https://github.com/linux-nvme/nvme-cli
[^archwiki-udisks]: ArchWiki. (n.d.). Udisks — ArchWiki. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Udisks
[^udisksata]: storaged-project. (n.d.). gdbus-org.freedesktop.UDisks2.Drive.Ata — UDisks2 API reference. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/gdbus-org.freedesktop.UDisks2.Drive.Ata.html
[^libblockdev]: storaged-project. (n.d.). libblockdev — A library for manipulating block devices. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/libblockdev
[^gnomedisks]: GNOME Disks — Wikipedia. (n.d.). Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/GNOME_Disks
[^gnomehelp]: GNOME. (n.d.). Check a drive for errors. GNOME Help. Retrieved 2026-12-11, from https://help.gnome.org/users/gnome-help/stable/disk-check.html
[^gsmartcontrol]: Shaduri, A. (n.d.). GSmartControl — Graphical user interface for smartctl. Retrieved 2026-12-11, from https://gsmartcontrol.shaduri.dev/
[^plasmadisks]: KDE. (n.d.). plasma-disks — Monitors S.M.A.R.T. capable devices for imminent failure. GitHub. Retrieved 2026-12-11, from https://github.com/KDE/plasma-disks
[^cockpit]: Cockpit Project. (n.d.). Storage — Cockpit guide. Retrieved 2026-12-11, from https://cockpit-project.org/guide/latest/feature-storaged
[^scrutiny]: AnalogJ. (n.d.). Scrutiny — Hard Drive S.M.A.R.T Monitoring, Historical Trends & Real World Failure Thresholds. GitHub. Retrieved 2026-12-11, from https://github.com/AnalogJ/scrutiny
[^smexport]: prometheus-community. (n.d.). smartctl_exporter — Prometheus exporter for S.M.A.R.T. metrics. GitHub. Retrieved 2026-12-11, from https://github.com/prometheus-community/smartctl_exporter
[^netdata]: Netdata. (n.d.). Netdata — smartctl collector. GitHub. Retrieved 2026-12-11, from https://github.com/netdata/netdata
[^seachest]: Seagate. (n.d.). openSeaChest — Open source cross-platform storage utilities. GitHub. Retrieved 2026-12-11, from https://github.com/Seagate/openSeaChest
[^smarttools]: S.M.A.R.T. tools comparison — Wikipedia. (n.d.). Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Comparison_of_S.M.A.R.T._tools
