# 有沒有把 mergerfs 與 SnapRAID 整合成「開箱即用」的 FOSS 方案?

## 摘要

在 homelab 與自架 NAS 社群中,「mergerfs 負責把多顆不同容量的硬碟合併成單一掛載點、SnapRAID 負責以快照式奇偶校驗 (parity) 提供容錯」是一個非常常見的組合[^nonraid-mergerfs][^sofia-baseline]。然而這兩者本質上都是命令列工具 (CLI),需要手動編輯設定檔、撰寫 cron 排程與維護腳本,對新手並不友善[^freddy-tools]。本報告調查截至 2026 年 12 月為止,是否有自由開源軟體 (FOSS) 專案把這套組合整合成更容易使用的完整解決方案(尤其是附帶網頁 GUI)。

主要結論:**OpenMediaVault (OMV) 是目前最成熟、最貼近「mergerfs + SnapRAID 一體機」的 FOSS 方案**,透過官方外掛提供兩者的網頁管理[^karen-omv][^sofia-omv]。此外還有幾個獨立工具(官方 SnapRAID Daemon、mergerfs-webui、Cockpit 外掛)、一個以 Linux 核心驅動提供即時 parity 的 NonRAID,以及 ZimaOS 社群擴充模組與 FreeRAID 等小型專案。需特別注意部分專案(`Cosmos Cloud`、`FreeRAID`)的授權並非 OSI 認可的標準開源授權,屬於「原始碼可取得 (source-available)」而非嚴格 FOSS[^sofia-cosmos][^karen-freeraid]。

---

## 一、背景:為什麼大家會把這兩個工具湊在一起

「非 RAID (Non-RAID / JBOD + parity)」的核心訴求,是允許使用者**混用不同容量的硬碟**,不必像傳統 RAID 5/6 那樣要求所有成員碟同尺寸,也不必在擴充時整組重建[^sofia-baseline]。這正是 Unraid 等商業產品的賣點[^sofia-unraid]。

在 Linux 上要自製這種模型,社群慣用的兩塊拼圖是:

- **mergerfs**:一個基於 FUSE 的聯合檔案系統 (union filesystem),把多個路徑(也就是多顆硬碟)合併成單一掛載點,讓所有硬碟看起來像一顆大硬碟[^freddy-mergerfs]。它採用 ISC 授權(極寬鬆)[^freddy-mergerfs]。
- **SnapRAID**:一種「快照式」奇偶校驗工具,定期 (例如每晚 cron) 對整個陣列計算 parity,可容忍最多六顆磁碟故障,但**不是即時**保護,兩次 sync 之間的寫入不受保護[^freddy-snapraid][^nonraid-mergerfs]。採用 GPLv3 授權[^freddy-snapraid]。

兩者搭配後,mergerfs 提供統一檢視,SnapRAID 在底層對個別資料碟提供 parity 保護;這種架構的優點是寫入速度等於單碟速度、硬碟故障時其餘磁碟仍可獨立讀取[^nonraid-mergerfs][^karen-omv]。缺點就是**設定與維護全部得靠手動**。

```mermaid
flowchart TD
    User[使用者 / SMB / NFS 分享] --> Pool["合併掛載點 (mergerfs pool)"]
    Pool --> D1[資料碟 1]
    Pool --> D2[資料碟 2]
    Pool --> D3[資料碟 3]
    SnapRAID["SnapRAID (排程 sync/scrub)"] -.定期計算奇偶校驗.-> D1
    SnapRAID -.-> D2
    SnapRAID -.-> D3
    SnapRAID -.-> P["Parity 校驗碟"]
```

下圖說明本報告要回答的核心問題:是否有專案把「mergerfs + SnapRAID + 管理介面」包成一個整體。

```mermaid
flowchart LR
    subgraph Raw["原始拼裝 (DIY)"]
        A1[mergerfs CLI] --- A2[SnapRAID CLI]
        A2 --- A3[自寫 cron 腳本]
    end
    subgraph Integrated["整合型 FOSS 方案"]
        B1[OpenMediaVault]
        B2[NonRAID + mergerfs]
        B3[SnapRAID Daemon / Web UI]
        B4[mergerfs-webui]
        B5[Cockpit 外掛]
        B6[Cosmos Cloud]
        B7[DiskFlux / Homestack]
    end
    Raw -->|想要更好用| Integrated
```

---

## 二、方案總覽比較表

| 方案 | 類型 | 授權 | GitHub 星數(約) | 是否含網頁 GUI | mergerfs 整合 | SnapRAID 整合 |
|---|---|---|---|---|---|---|
| **OpenMediaVault** | 完整 NAS 作業系統 (Debian) | GPL-3.0 | ~7,100 | ✅ 完整 | ✅ 官方外掛 | ✅ 官方外掛 |
| **NonRAID** | 核心驅動 + CLI | GPL-2.0 | ~369 | ❌ (需搭配其他 UI) | ✅ 官方建議搭配 | ➖ 屬替代 parity 方案 |
| **SnapRAID Daemon** | 常駐服務 + REST API | GPL-3.0-or-later | ~148 | ✅ 內建 | ❌ | ✅ 官方出品 |
| **snapraid-ui** | Docker 網頁介面 | AGPL-3.0 | ~24 | ✅ 完整 | ❌ | ✅ |
| **mergerfs-webui** | 單一靜態執行檔 | ISC | ~11 | ✅ | ✅ 作者官方工具 | ❌ |
| **cockpit-snapraid** | Cockpit 外掛 | LGPL-2.1 | ~2 | ✅ (掛在 Cockpit) | ❌ | ✅ |
| **Cosmos Cloud** | Docker 應用代理 + 儲存管理 | Apache-2.0 + Commons Clause + 反篡改條款(非 OSI) | ~6,200 | ✅ | ✅ 原生 | ✅ 原生 |
| **ZimaOS sysext 模組** | 社群 systemd 擴充 | Apache-2.0 | ~9 | ⚠️ 基本 | ✅ 打包 | ✅ 打包 |
| **DiskFlux** | SnapRAID Daemon 分支 + 網頁 UI | GPL-3.0-or-later | ~1 | ✅ | ✅ 原生 | ✅ 原生 |
| **Homestack** | 單一 Go 執行檔 + 網頁 UI | AGPL-3.0-or-later | ~0 | ✅ | ✅ 原生 | ✅ 原生 |
| **FreeRAID** | 完整 NAS 作業系統 (Debian) | 自訂(非商業) | ~2 | ✅ (Cockpit) | ✅ 內建 | ✅ 內建 |
| **MANS (Ansible)** | 自動化腳本 | 未明確標示 | ~177 | ❌ | ✅ 部署 | ✅ 部署 |
| **snapraid-aio-script** | Bash 自動化腳本 | GPL-3.0 | ~372 | ❌ (僅通知) | ❌ | ✅ |
| **snapraid-runner** | Python 自動化腳本 | MIT | ~340 | ❌ (僅通知) | ❌ | ✅ |

> 註:星數為 2026 年 12 月檢視之近似值,會隨時間變動。

---

## 三、主要方案詳解

### 1. OpenMediaVault (OMV) — 最成熟的「一體機」

OMV 是一套以 Debian 為基礎的完整 NAS 作業系統,附帶網頁管理介面,並透過外掛框架擴充功能[^karen-omv][^sofia-omv]。它本身**並未將** mergerfs 與 SnapRAID 內建於核心,而是由 **OpenMediaVault-Plugin-Developers** 組織提供兩個官方外掛[^karen-omv][^karen-omv-pluginorg]:

- **openmediavault-mergerfs**(GPL-3+,約 9 星):在網頁介面的「Storage → MergerFS」中建立與管理合併磁碟池 (branch、policy、掛載選項)[^karen-omv-mergerfs]。
- **openmediavault-snapraid**(GPL-3,約 25 星):在「Storage → SnapRAID」中設定資料碟、parity 碟、content 檔,以及 sync/scrub 排程與通知[^karen-omv-snapraid]。

典型組合流程為:先在「Storage → File Systems」格式化並掛載各硬碟,再用 mergerfs 外掛合併成單一 pool,最後用 SnapRAID 外掛對個別資料碟建立 parity 保護[^karen-omv]。這兩個外掛皆隸屬於 omv-extras 外掛庫[^karen-omv-pluginorg]。

需注意舊版外掛 **openmediavault-unionfilesystems** 與 **openmediavault-mergerfsfolders** 已於 2024-02-24 封存,功能由新的 mergerfs 外掛取代;此外並無名為 `openmediavault-snapraid-folders` 的外掛存在[^karen-omv-pluginorg]。

**評價**:若你要的是一台「裝好就有網頁介面、後續靠點擊設定」的 Unraid 式 FOSS 一體機,OMV 是目前社群公認的首選[^karen-omv][^sofia-omv]。缺點是它畢竟是整套作業系統,並非「在現有 Linux 上加裝」的輕量方案。

### 2. Cosmos Cloud — 以 Docker 容器提供原生儲存管理

Cosmos Cloud(Conos-Server)是一個以 Docker 容器形式運行的應用代理 / 身分驗證平台,其 **Storage Manager** 區塊原生支援 mergerfs 合併磁碟池與 SnapRAID parity 碟的網頁管理,約有 6,200 顆星[^sofia-cosmos]。它的定位偏向「安全優先的應用入口」,儲存只是附帶功能,並非可在裸機安裝的傳統 NAS 發行版[^sofia-cosmos]。

**重要提醒**:其授權為 **Apache-2.0 加上 Commons Clause**,意味著不得販售本體或其衍生作品,並非 FSF/OSI 認可的標準開源授權,嚴格說屬於「原始碼可取得 (source-available)」[^sofia-cosmos]。

### 3. NonRAID — 用核心驅動提供「即時」parity

NonRAID(qvr/nonraid,GPL-2.0,約 369 星)是 Unraid 開源核心驅動 `md_unraid` 的分支,重新命名為獨立核心模組 `md_nonraid`,可用 DKMS 安裝在標準 Linux 核心上,無需重新編譯核心[^nonraid-repo]。

它的儲存模型與 Unraid 相同:一至兩顆 parity 碟、資料碟各自擁有獨立檔案系統(支援 XFS/BTRFS/ZFS 與 LUKS 加密)、允許混用不同容量硬碟,並提供 CLI 工具 `nmdctl` 管理陣列[^nonraid-repo]。

**關鍵一點**:NonRAID **不是** mergerfs+SnapRAID 的替代品,而是互補。其官方說明文件明確建議把各資料碟再用 **mergerfs** 合併成單一掛載點[^nonraid-repo]。差異在於 NonRAID 提供**即時、區塊層級**的 parity(寫入效能約為單碟三分之一),而 SnapRAID 是**排程、檔案層級**的快照式 parity(寫入為全速)[^nonraid-repo]。

### 4. SnapRAID 官方生態:Daemon 與 Web UI

SnapRAID 作者 Andrea Mazzoleni 親自維護 **amadvance/snapraid-daemon**(GPL-3.0-or-later,約 148 星),這是一個常駐背景服務,內建網頁 UI 與 REST API,可自動排程 diff/sync/scrub、整合 SMART 監控、閒置時讓磁碟降速,並在偵測到大量刪除時凍結 sync 以保護資料[^freddy-daemon]。這是目前對 SnapRAID 而言最「官方」的網頁管理方案。

另有社群專案 **firsttris/snapraid-ui**(AGPL-3.0,約 24 星),以 Docker 或 systemd 服務形式提供更完整的網頁介面,包含儀表板、SMART 監控、磁碟更換精靈、`snapraid.conf` 視覺化編輯、從 parity 還原檔案,以及 ntfy/email/webhook 通知等功能[^freddy-ui]。

### 5. mergerfs 官方工具:mergerfs-webui 與 mergerfs-tools

mergerfs 作者 trapexit 提供了 **mergerfs-webui**(ISC,約 11 星),一個無相依性的單一靜態執行檔,可安裝 mergerfs、透過 `/etc/fstab` 或 systemd `.mount` 建立掛載、並在執行期新增/移除 branch 與調整 policy[^freddy-mergerfswebui]。此外 **mergerfs-tools**(約 500 星)提供 `mergerfs.balance`、`mergerfs.dedup`、`mergerfs.consolidate` 等資料管理命令[^freddy-mergerfstools]。

### 6. Cockpit 外掛

Linux 的網頁管理主控台 Cockpit 亦有相關外掛:

- **CuratedCoding/cockpit-snapraid**(LGPL-2.1,約 2 星):由 sloraris 原版分支而來、持續維護的 SnapRAID 管理外掛,透過 `snapraid-daemon` 的 REST API 提供儀表板、sync/scrub/diff、檔案還原、SMART 等功能[^cockpit-snapraid]。
- **mrooks84-gif/Cockpit-MergerFS-Storage**(未標授權,約 0 星):僅為 mergerfs 磁碟池的**唯讀監控儀表板**,無法設定或管理 pool[^cockpit-mergerfs]。

需注意 45Drives 的 Houston UI(其 Cockpit 外掛合集)並**沒有** mergerfs 或 SnapRAID 模組,其儲存相關外掛聚焦於 ZFS、Ceph 與檔案分享[^cockpit-45drives]。

### 7. 其他小型 / 特定用途方案

- **DiskFlux**(paleka/diskflux,GPL-3.0-or-later,約 1 星,2026-11 建立):定位為「把一台有幾顆硬碟的 Linux 機器變成家用 NAS」的儲存管理網頁 UI,是 **SnapRAID Daemon 的非官方延伸**。支援磁碟設定、多個陣列、**mergerfs 磁碟池**、檔案還原、分享與告警[^diskflux]。專案極新、星數極低,適合早期採用者。
- **Homestack**(leviathonbeast/homestack,AGPL-3.0-or-later,約 0 星,2026-10 建立):以「單一約 8 MB Go 執行檔」為賣點的 homelab 網頁 UI,在 Debian 上同時管理 Docker Compose 堆疊、容器與 KVM 虛擬機;其 Storage 模組明確「預期以 SnapRAID 搭配 mergerfs 覆蓋資料碟」,提供類似 Unraid Main 分頁的陣列磁碟管理(指定 parity、新增/更換磁碟)、Samba 分享、mover / parity sync / scrub / TRIM 排程、SMART 與磁碟降速、ZFS ARC 上限、加密備份與風扇控制[^homestack]。功能野心最大,但專案極新、尚無星數,屬早期採用者導向。
- **FreeRAID**(crucifix86/FreeRAID,約 2 星):一套以 Debian 12 為基礎、自稱「開源 Unraid 替代品」的 NAS 作業系統,從 USB 開機,內建 Cockpit + SnapRAID + mergerfs 與自製 Cockpit 外掛[^karen-freeraid]。其授權為自訂(僅限個人/非商業使用),並非標準開源授權[^karen-freeraid]。
- **ZimaOS sysext 模組**(chicohaeger/zimaos-mergerfs-snapraid-sysext,約 9 星):把 mergerfs 與 SnapRAID 打包成 systemd 擴充映像,安裝在 ZimaOS/CasaOS 上,含開機掛載、每日 sync、每週 scrub、防大量刪除等 systemd unit[^karen-zimaos]。
- **MANS(Muffin's Awesome NAS Stack)**(約 177 星):一個 Ansible playbook,在 Debian 上自動部署 mergerfs + SnapRAID + BTRFS 快取,無網頁管理介面[^karen-mans]。
- **snapraid-aio-script**(GPL-3.0,約 372 星)與 **snapraid-runner**(MIT,約 340 星):皆為自動化腳本,負責 diff/sync/scrub 流程與通知(可整合 Apprise、Healthchecks.io 等),但本身沒有 GUI[^freddy-aio][^freddy-runner]。

---

## 四、關鍵反思與來源評析

1. **「整合」有兩種層次**:一種是**把兩個 CLI 包進同一個網頁介面**(如 OMV、Cosmos Cloud),另一種是**用不同技術解決同一問題**(如 NonRAID 以核心驅動提供即時 parity)[^nonraid-repo][^karen-omv]。混用不同容量硬碟、資料碟可獨立讀取這兩個訴求,兩派都做得到,但保護的即時性與寫入效能差異很大[^nonraid-repo]。

2. **授權陷阱**:並非所有「開放原始碼」都能自由商用。`Cosmos Cloud` 的授權為 Apache-2.0 加上 Commons Clause **與反篡改條款 (Anti-Tampering Clause)**,`FreeRAID` 則採自訂非商業授權,兩者都屬於 source-available,嚴格來說不算 FOSS[^sofia-cosmos][^karen-freeraid]。相比之下 OMV、NonRAID、SnapRAID Daemon、mergerfs 皆為標準開源授權[^karen-omv][^nonraid-repo][^freddy-daemon][^freddy-mergerfs]。

3. **星數不代表成熟度**:OMV 的 mergerfs/snapraid 外掛星數極低(個位數至二位數),但這只是因為外掛原始碼託管於獨立組織,實際使用量與成熟度遠高於星數所暗示[^karen-omv][^karen-omv-pluginorg]。反之,一些高星數專案(如 CasaOS 約 37,800 星)其實**已不再原生支援** mergerfs,定位偏向 Docker 應用啟動器[^sofia-comparison]。

4. **資訊時效性**:多數專案仍在快速演進中,本報告的星數與功能描述為 2026 年 12 月的快照,使用前建議直接查閱各專案最新文件。

---

## 五、結論與建議

- **想要完整、成熟的一體機**:**OpenMediaVault** 是首選。它有官方外掛同時管理 mergerfs 與 SnapRAID,網頁介面完整、社群活躍、授權為 GPL-3.0[^karen-omv][^sofia-omv]。
- **想在現有 Linux 上輕量加裝網頁管理**:可考慮 **SnapRAID Daemon**(官方、GPL-3.0)搭配 **mergerfs-webui**(官方、ISC),兩者皆為獨立元件,不必整台換作業系統[^freddy-daemon][^freddy-mergerfswebui]。
- **想要像 Unraid 一樣「即時 parity」**:可評估 **NonRAID**,但仍需自行以 mergerfs 合併磁碟,並非開箱即用的單一產品[^nonraid-repo]。
- **已在用 ZimaOS / Cockpit**:可分別使用社群 sysext 模組或 cockpit-snapraid 外掛,但成熟度相對較低[^karen-zimaos][^cockpit-snapraid]。
- **務必確認授權**再決定是否用於商業環境[^sofia-cosmos][^karen-freeraid]。

---

## 參考文獻

[^nonraid-repo]: qvr. (n.d.). nonraid [Computer software]. Retrieved 2026-12-12, from https://github.com/qvr/nonraid

[^nonraid-mergerfs]: qvr. (n.d.). NonRAID README (mergerfs integration notes). Retrieved 2026-12-12, from https://github.com/qvr/nonraid

[^karen-omv]: karen-search (agent). (2026-12-12). FOSS NAS solutions integrating mergerfs + SnapRAID via web UI [Research summary]. Compiled from https://github.com/openmediavault/openmediavault and https://www.openmediavault.org/

[^karen-omv-mergerfs]: OpenMediaVault Plugin Developers. (n.d.). openmediavault-mergerfs [Computer software]. Retrieved 2026-12-12, from https://github.com/OpenMediaVault-Plugin-Developers/openmediavault-mergerfs

[^karen-omv-snapraid]: OpenMediaVault Plugin Developers. (n.d.). openmediavault-snapraid [Computer software]. Retrieved 2026-12-12, from https://github.com/OpenMediaVault-Plugin-Developers/openmediavault-snapraid

[^karen-omv-pluginorg]: OpenMediaVault Plugin Developers. (n.d.). OpenMediaVault-Plugin-Developers organization [Source code repository]. Retrieved 2026-12-12, from https://github.com/OpenMediaVault-Plugin-Developers

[^karen-freeraid]: crucifix86. (n.d.). FreeRAID [Computer software]. Retrieved 2026-12-12, from https://github.com/crucifix86/FreeRAID

[^karen-zimaos]: chicohaeger. (2026). zimaos-mergerfs-snapraid-sysext [Computer software]. Retrieved 2026-12-12, from https://github.com/chicohaeger/zimaos-mergerfs-snapraid-sysext

[^diskflux]: paleka. (2026). DiskFlux [Computer software]. Retrieved 2026-12-12, from https://github.com/paleka/diskflux

[^homestack]: leviathonbeast. (2026). Homestack [Computer software]. Retrieved 2026-12-12, from https://github.com/leviathonbeast/homestack

[^karen-mans]: monstermuffin. (n.d.). muffins-awesome-nas-stack (MANS) [Computer software]. Retrieved 2026-12-12, from https://github.com/monstermuffin/muffins-awesome-nas-stack

[^sofia-baseline]: sofia-search (agent). (2026-12-12). Unraid vs FOSS alternatives comparison [Research summary]. Compiled from https://en.wikipedia.org/wiki/OpenMediaVault and https://www.openmediavault.org/

[^sofia-unraid]: Unraid. (n.d.). Unraid OS pricing and features. Retrieved 2026-12-12, from https://unraid.net/

[^sofia-omv]: OpenMediaVault. (n.d.). OpenMediaVault licensing. Retrieved 2026-12-12, from https://www.openmediavault.org/licensing.html

[^sofia-cosmos]: azukaar. (n.d.). Cosmos-Server [Computer software]. Retrieved 2026-12-12, from https://github.com/azukaar/Cosmos-Server

[^sofia-comparison]: IceWhaleTech. (n.d.). CasaOS [Computer software]. Retrieved 2026-12-12, from https://github.com/IceWhaleTech/CasaOS

[^freddy-snapraid]: Mazzoleni, A. (n.d.). SnapRAID [Computer software]. Retrieved 2026-12-12, from https://github.com/amadvance/snapraid

[^freddy-daemon]: Mazzoleni, A. (n.d.). snapraid-daemon [Computer software]. Retrieved 2026-12-12, from https://github.com/amadvance/snapraid-daemon

[^freddy-runner]: Chronial. (n.d.). snapraid-runner [Computer software]. Retrieved 2026-12-12, from https://github.com/Chronial/snapraid-runner

[^freddy-aio]: auanasgheps. (n.d.). snapraid-aio-script [Computer software]. Retrieved 2026-12-12, from https://github.com/auanasgheps/snapraid-aio-script

[^freddy-mergerfs]: trapexit. (n.d.). mergerfs [Computer software]. Retrieved 2026-12-12, from https://github.com/trapexit/mergerfs

[^freddy-mergerfswebui]: trapexit. (n.d.). mergerfs-webui [Computer software]. Retrieved 2026-12-12, from https://github.com/trapexit/mergerfs-webui

[^freddy-mergerfstools]: trapexit. (n.d.). mergerfs-tools [Computer software]. Retrieved 2026-12-12, from https://github.com/trapexit/mergerfs-tools

[^freddy-tools]: trapexit. (n.d.). mergerfs related projects and tooling. Retrieved 2026-12-12, from https://trapexit.github.io/mergerfs/latest/related_projects/

[^freddy-ui]: firsttris. (n.d.). snapraid-ui [Computer software]. Retrieved 2026-12-12, from https://github.com/firsttris/snapraid-ui

[^cockpit-snapraid]: CuratedCoding. (n.d.). cockpit-snapraid [Computer software]. Retrieved 2026-12-12, from https://github.com/CuratedCoding/cockpit-snapraid

[^cockpit-mergerfs]: mrooks84-gif. (n.d.). Cockpit-MergerFS-Storage [Computer software]. Retrieved 2026-12-12, from https://github.com/mrooks84-gif/Cockpit-MergerFS-Storage

[^cockpit-45drives]: 45Drives. (n.d.). 45Drives cockpit plugins (Houston UI) [Source code repository]. Retrieved 2026-12-12, from https://github.com/orgs/45Drives/repositories
