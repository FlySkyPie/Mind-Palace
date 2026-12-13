# mergerfs 是否存在第三方的 GUI FOSS 解決方案？

## 摘要

mergerfs 是一套以 FUSE 實作的聯合檔案系統（union filesystem），可將多個硬碟或資料夾合併成單一掛載點，常用於自架 NAS 與媒體伺服器的儲存層[^mergerfs-repo]。本報告回答的核心問題是：**在 mergerfs 官方專案之外，是否存在第三方、自由開源（FOSS）的圖形化（GUI／Web UI）管理方案？**

結論是「**存在，但多為小型專案**」。可概分為三類：

1. **mergerfs 專屬的獨立 Web UI**：由 mergerfs 作者本人維護的 `mergerfs-webui`，以及數個社群自製的輕量儀表板。
2. **NAS 作業系統／平台內建的 Web 管理介面**：OpenMediaVault、CasaOS／ZimaOS、Cosmos Server 等，將 mergerfs 池的管理整合進各自的網頁後台。
3. **all-in-one 儲存管理 Web UI**：如 DiskFlux，將 mergerfs 池與 SnapRAID 同位（parity）保護整合於同一介面。

需注意的是，**mergerfs 本體並不內建 GUI**，官方只以命令列與執行期擴充屬性（xattr）介面操作[^mergerfs-tooling]。以下逐一說明並比較。

---

## 一、mergerfs 本體是否有 GUI？

**沒有。** mergerfs 本體是純命令列工具，執行期透過 POSIX 擴充屬性（xattr）與 CLI 工具進行設定與查詢，官方文件並未提供任何圖形介面[^mergerfs-tooling]。官方「Tooling（工具）」頁面中，唯一被列為圖形化工具的只有獨立專案 `mergerfs-webui`，其餘（`mergerfs.collect-info`、`fsck.mergerfs`、`preload.so`）皆為 CLI 或函式庫[^mergerfs-tooling]。

在官方「Related Projects（相關專案）」頁面中，被明確標示為 GUI 工具的同樣是 `mergerfs-webui`，其餘多為 NAS 作業系統、搭配使用的工具（如 SnapRAID、rclone、ZFS）或發行版套件[^mergerfs-related]。

---

## 二、mergerfs 專屬的獨立 GUI 工具

### 1. mergerfs-webui（官方作者維護）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `https://github.com/trapexit/mergerfs-webui` |
| 作者 | Antonio SJ Musumeci（即 mergerfs 作者 trapexit） |
| 授權 | ISC[^webui-repo] |
| GitHub 星數 | 約 11[^webui-repo] |
| 維護狀態 | 活躍；最新版本標籤 `v20260930233430`（2026-10-01 發布），最後提交約 2026-09-30[^webui-repo] |
| 型態 | 瀏覽器網頁工具；單一靜態執行檔內含網頁伺服器與前端頁面[^webui-repo] |

功能包含：安裝 mergerfs、建立掛載（透過 `/etc/fstab` 或 systemd `.mount` 單元）、掛載／卸載、探索執行中的掛載並檢視／修改其執行期設定、在執行中的掛載上新增／移除分支（branch）與變更策略（policy）、以結構化預覽方式編輯啟動設定，並可將自身設為 systemd 服務[^webui-repo]。官方文件特別提醒：**執行期的變更不會自動持久化**，若要在重新掛載後保留，必須同時更新啟動設定[^mergerfs-tooling]。此專案為 pre-1.0，UI／UX 仍在演進[^webui-repo]。

### 2. mergerfs-ui（zenxedo）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `https://github.com/zenxedo/mergerfs-ui` |
| 授權 | MIT[^ui-repo] |
| GitHub 星數 | 約 1[^ui-repo] |
| 維護狀態 | 極早期；8 次提交集中於 2026-09-27 至 2026-09-28，之後無更新[^ui-repo] |
| 型態 | FastAPI（Python）單檔 Web 儀表板，以 Docker 映像（`ghcr.io/zenxedo/mergerfs-ui`）部署[^ui-repo] |

顯示單一 mergerfs 池的容量、可用空間、成員磁碟清單（裝置、型號、序號、大小、即時讀寫與使用率）、主機指標（uptime、CPU 負載、記憶體、待更新套件），並可從網頁表單執行 `mergerfs-tools`（balance、consolidate、ctl、dedup、dup、fsck）並即時串流輸出、可中止，且具背景執行再連結能力[^ui-repo]。**無身分驗證**，設計上僅供區域網路使用[^ui-repo]。依賴 Python 3.12、FastAPI、uvicorn，映像中另裝 `rsync` 並內嵌 `mergerfs-tools`[^ui-repo]。

### 3. mergerfs-dash（ItsMeRitch）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `https://github.com/ItsMeRitch/mergerfs-dash` |
| 授權 | 未標示 LICENSE 檔[^dash-repo] |
| GitHub 星數 | 約 1[^dash-repo] |
| 維護狀態 | 停滯；8 次提交集中於 2026-08-05 至 2026-08-07，之後無活動[^dash-repo] |
| 型態 | 純 Python 標準函式庫單檔（唯讀）Web 儀表板，Docker 或本機 `python3` 執行[^dash-repo] |

提供各分支（branch）的已用／總計／可用空間與平衡計（fill-% 差距）、以 mergefs 建立策略（create policy）即時判斷「下一個寫入會落到哪個分支」、各頂層共享資料實際分布於哪個分支、依檔案類型（video／audio／images／docs／archives／other）分類統計、池中最大檔案、各分支檔案／目錄／inode 計數；深度掃描結果會快取，僅手動重掃時更新[^dash-repo]。因**完全唯讀**，操作上相對安全[^dash-repo]。

### 4. mergerfs-gui（zim2323，桌面型 GUI）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `https://github.com/zim2323/mergerfs-gui` |
| 授權 | 未標示[^zgui-repo] |
| GitHub 星數 | 0[^zgui-repo] |
| 維護狀態 | 早期開發；約 15 次提交，最後更新約 2026-10，作者自述為 AI 輔助的實驗性專案[^zgui-repo] |
| 型態 | **PyQt6 桌面應用程式**（非網頁），透過 `/etc/fstab` 管理池[^zgui-repo] |

探索既有 mergerfs 池、建立新池（可格式化磁碟、寫入 fstab、掛載、建立資料夾）、支援 Windows DrivePool 的 `PoolPart.*` 目錄、可自訂檔案系統（EXT4／XFS／BTRFS／ZFS／F2FS／NTFS）、池重新命名、加入／移除磁碟、儀表板（池下拉選單、使用率圓餅圖、成員清單、未指派磁碟）[^zgui-repo]。這是目前唯一找到的**原生桌面 GUI**（而非 Web UI）[^zgui-repo]。

---

## 三、NAS 作業系統／平台內建的 Web 管理介面

這一類並非「mergerfs 專用工具」，而是將 mergerfs 池管理整合進其網頁後台的 NAS 平台。

### 1. OpenMediaVault mergerfs 外掛（openmediavault-mergerfs）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `https://github.com/OpenMediaVault-Plugin-Developers/openmediavault-mergerfs` |
| 授權 | 外掛程式碼 GPL-3+；內含的 mergerfs 元件為 ISC[^omv-repo] |
| GitHub 星數 | 約 9[^omv-repo] |
| 維護狀態 | 活躍；最後提交約 2026-11-29，維護者為 ryecoaaron（Aaron Murray）[^omv-repo] |
| 型態 | OpenMediaVault 外掛，整合進 OMV 網頁管理後台[^omv-repo] |

在 OMV 後台 **Storage → mergerfs** 提供完整 GUI：建立並管理 mergerfs 池（可整顆磁碟或資料夾兩種模式）、設定儲存策略（例如「Existing path - Most Free Space」與「Most Free Space」）、Balance Pool（將各磁碟填充率平衡至約 2% 內）、Restart pool、Deduplicate（含 practice 乾跑模式），並可與 OMV 的共享資料夾／SMB／NFS 整合；建立後會以 `FUSE.MERGERFS` 型別出現在檔案系統清單中[^omv-wiki]。其 Balance 與 Deduplicate 功能實際上是呼叫 `mergerfs-tools` 的腳本[^mergerfs-tools]。此為目前部署量最大、最成熟的 mergerfs GUI 之一，但需先安裝 OMV-Extras[^omv-wiki]。

> 註：另有已被封存的 `openmediavault-mergerfsfolders` 外掛（2024-02 封存），其功能已由主外掛涵蓋[^omv-repo]。

### 2. Cosmos Server（azukaar/Cosmos-Server）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `https://github.com/azukaar/Cosmos-Server` |
| 授權 | Apache 2.0 加上 Commons Clause 1.0 與 Anti Tampering Clause（可自由使用與分支，但不得轉售或提供 SaaS）[^cosmos-repo] |
| GitHub 星數 | 約 6.2k[^cosmos-repo] |
| 維護狀態 | 非常活躍（逾 1,000 次提交，最新版約 v0.24.x）[^cosmos-repo] |
| 型態 | 自架伺服器平台（以 Docker 執行），具 Storage Manager 網頁模組[^cosmos-docs] |

其官方文件在 Storage 章節專闢 MergerFS 說明：使用者可於 **Storage > MergerFS > New** 依精靈步驟選擇掛載點與多個磁碟、調整選項並建立池，並可與同位磁碟（Parity disks）搭配[^cosmos-docs]。此功能自 v0.15.0 起加入[^cosmos-docs]。由於授權含 Commons Clause，嚴格說並非 OSI 認可的純 FOSS 授權，使用前需留意[^cosmos-repo]。

### 3. CasaOS／ZimaOS（IceWhale）

CasaOS 為開源家庭雲系統，其 LocalStorage 服務（Go 撰寫）提供 API 以從既有檔案系統建立 mergerfs 池；授權 Apache-2.0，主專案星數約 27k[^casaos]。ZimaOS 為 CasaOS 作者團隊（IceWhale）推出、商業導向較強的 NAS 作業系統，內建整合 mergerfs 於其儲存管理介面[^mergerfs-related]。此二者的 mergerfs 支援是內建於系統，而非可獨立安裝的外掛[^casaos]。

---

## 四、All-in-one 儲存管理 Web UI（含 mergerfs）

### DiskFlux（paleka/diskflux）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `https://github.com/paleka/diskflux` |
| 授權 | GPL-3.0-or-later[^diskflux-repo] |
| GitHub 星數 | 約 1[^diskflux-repo] |
| 維護狀態 | 非常活躍；逾 1,231 次提交，最新版 1.4.1（2026-11-28）[^diskflux-repo] |
| 型態 | C 撰寫的常駐程式（daemon）＋內嵌 Web UI，預設埠 7700[^diskflux-repo] |

DiskFlux 是 SnapRAID Daemon（作者 Andrea Mazzoleni）的**非官方延伸分支**，所有 mergerfs 相關功能位於 `storage` 分支；專案自述「非 SnapRAID 的一部分，亦未經其作者審查或背書」[^snapraid-daemon]。其 mergerfs 功能相當完整：精靈式建立池、設定放置策略（placement policy）與平衡、於「My files」頁瀏覽池內容並顯示每個檔案實際落在哪顆磁碟、將資料夾固定在指定磁碟、在池前加入 SSD 快取層（cache tier）、於池上提供 Samba／NFS 共享，並自動安裝 mergerfs[^diskflux-repo]。它同時提供 SnapRAID 同位保護（sync／scrub、多達 6 層同位、位元腐蝕偵測與修復）[^diskflux-repo]。若想要「mergerfs ＋ SnapRAID」的整合式 Web UI，此為功能最全面者，但範疇較廣、非 mergerfs 專用，且星數極低[^diskflux-repo]。

> 註：上游 SnapRAID Daemon 本身星數約 148、採 GPL-3.0-or-later，並內建 Web UI，但**不原生支援 mergerfs 池管理**[^snapraid-daemon]。

---

## 五、明確「不是」mergerfs GUI 的常見誤解

| 專案 | 為何不算 mergerfs GUI |
| --- | --- |
| `mergerfs-tools`（trapexit） | 星數約 501、ISC 授權，但為**命令列** Python 腳本集（`mergerfs.ctl`、`mergerfs.dup`、`mergerfs.dedup`、`mergerfs.balance`、`mergerfs.consolidate`），官方定位為「示範自訂行為的範例」，並非 GUI[^mergerfs-tools]。 |
| cockpit-file-sharing（45Drives） | 星數約 1,000、GPL-3.0，是 Cockpit 的 Samba／NFS／iSCSI 管理外掛，**不含** mergerfs 池管理；Cockpit 本身亦無官方或第三方 mergerfs 外掛[^cockpit]。 |
| Yacht／Homarr | 分別為 Docker 容器管理與首頁儀表板，與儲存池無關[^cockpit]。 |
| snapraid-ui（firsttris） | 星數約 24、AGPL-3.0 的 SnapRAID Web UI，**不管理** mergerfs 池[^snapraid-daemon]。 |

---

## 六、方案比較與選擇建議

```mermaid
graph TD
    Q{需求為何？} --> A[只要管理 mergerfs 掛載<br/>輕量、單一執行檔]
    Q --> B[已在用 NAS 作業系統]
    Q --> C[要 mergerfs 加 SnapRAID<br/>的整合式 Web UI]
    Q --> D[要原生桌面 GUI]

    A --> A1["mergerfs-webui<br/>官方作者 · ISC · 約 11 星"]
    A --> A2["mergerfs-ui（zenxedo）<br/>MIT · 約 1 星 · 唯讀監控為主"]
    A --> A3["mergerfs-dash<br/>無授權 · 約 1 星 · 純唯讀"]

    B --> B1["OpenMediaVault 外掛<br/>GPL · 約 9 星 · 最成熟"]
    B --> B2["Cosmos Server<br/>Apache2+Commons Clause · 約 6.2k 星"]
    B --> B3["CasaOS / ZimaOS<br/>內建 · Apache-2.0"]

    C --> C1["DiskFlux<br/>GPL-3.0+ · 約 1 星 · 功能最全"]

    D --> D1["mergerfs-gui（zim2323）<br/>PyQt6 · 無授權 · 0 星 · 實驗性"]
```

| 方案 | 型態 | 授權 | 星數 | 維護 | 是否 mergerfs 專用 |
| --- | --- | --- | --- | --- | --- |
| mergerfs-webui | 獨立 Web UI | ISC | 約 11 | 活躍（作者本人） | 是 |
| OpenMediaVault 外掛 | NAS 平台外掛 | GPL-3+ | 約 9 | 活躍 | 是（整合於 OMV） |
| DiskFlux | All-in-one Web UI | GPL-3.0+ | 約 1 | 非常活躍 | 否（含 SnapRAID） |
| mergerfs-ui | 獨立 Web UI | MIT | 約 1 | 極早期 | 是 |
| mergerfs-dash | 獨立 Web UI | 未標示 | 約 1 | 停滯 | 是 |
| mergerfs-gui | 桌面 PyQt6 | 未標示 | 0 | 早期實驗 | 是 |
| Cosmos Server | 平台 Web UI | Apache2+CC | 約 6.2k | 活躍 | 否（平台功能之一） |
| CasaOS／ZimaOS | NAS OS | Apache-2.0 | 約 27k／3.2k | 活躍 | 否（OS 內建） |

**建議**：

- 若只要一個**專注、由官方作者維護**的 mergerfs 管理介面，選 `mergerfs-webui`（ISC，輕量、單一執行檔），但需注意其 pre-1.0 狀態與執行期變更不持久化的限制。
- 若**已經／願意使用 OpenMediaVault**，其 mergerfs 外掛是目前最成熟、部署量最大的 GUI 選擇。
- 若想要**mergerfs ＋ SnapRAID 的同位保護與統一管理介面**，`DiskFlux` 功能最完整，惟星數極低、需自行評估風險。
- 若僅需**唯讀監控**（容量、分支分布、檔案類型統計），`mergerfs-ui` 或 `mergerfs-dash` 輕巧安全，但皆為單人極早期專案。
- 若偏好**原生桌面應用程式**，目前僅有實驗性的 `mergerfs-gui`（PyQt6）。

---

## 七、來源評論（Critical Reflection）

- **權威性**：`mergerfs-webui` 由 mergerfs 作者本人維護，並被官方文件列為唯一圖形化工具，權威性最高[^mergerfs-tooling][^webui-repo]。OpenMediaVault 外掛由 OMV 社群主要維護者長期維護，於 OMV 生態系中屬事實標準[^omv-repo][^omv-wiki]。
- **時效性**：mergerfs 本體最新版本為 v2.42.0（2026-05-08）[^mergerfs-repo]。多個第三方小工具（`mergerfs-ui`、`mergerfs-dash`、`mergerfs-gui`）皆為 2026 年下半年的新專案，提交集中於數日內，可能隨時停更；本報告的維護狀態以擷取當日（2026-12-11）所見為準。
- **星數偏低**：本主題的專屬 GUI 工具星數普遍極低（多為 0～11 星）。依研究規範，低星數通常需審慎，但此主題本身即屬小眾，故仍予以收錄並標註星數與維護狀態供判斷。唯 `Cosmos Server`（約 6.2k）與 `CasaOS`（約 27k）星數較高，但並非 mergerfs 專用工具。
- **授權差異**：多數方案為 OSI 認可的 FOSS 授權（ISC、MIT、GPL-3.0+、Apache-2.0）；但 `Cosmos Server` 為 Apache 2.0 加上 Commons Clause（禁止轉售／SaaS），嚴格而言非純 FOSS；`mergerfs-dash` 與 `mergerfs-gui` 未附授權檔，使用前應向作者確認[^cosmos-repo][^dash-repo][^zgui-repo]。
- **資訊來源**：星數、提交與版本日期主要取自 GitHub 儲存庫頁面與 GitHub API，屬第一手來源；功能描述以各專案 README 與官方文件為準，並以官方 mergerfs 文件交叉驗證[^mergerfs-tooling][^mergerfs-related]。

---

## 參考文獻

[^mergerfs-repo]: Musumeci, A. S. J. (2026). *trapexit/mergerfs* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs

[^mergerfs-tooling]: Musumeci, A. S. J. (2026). *Tooling* [Documentation]. mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/tooling/

[^mergerfs-related]: Musumeci, A. S. J. (2026). *Related projects* [Documentation]. mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/related_projects/

[^webui-repo]: Musumeci, A. S. J. (2026). *trapexit/mergerfs-webui* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs-webui

[^mergerfs-tools]: Musumeci, A. S. J. (2026). *trapexit/mergerfs-tools* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs-tools

[^omv-repo]: OpenMediaVault-Plugin-Developers. (2026). *openmediavault-mergerfs* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/OpenMediaVault-Plugin-Developers/openmediavault-mergerfs

[^omv-wiki]: OpenMediaVault-Extras. (2026). *Mergerfs* [Wiki]. Retrieved 2026-12-11, from https://wiki.omv-extras.org/doku.php?id=omv8:omv8_plugins:mergerfs

[^diskflux-repo]: Paleka, R. (2026). *paleka/diskflux* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/paleka/diskflux

[^snapraid-daemon]: Mazzoleni, A. (2026). *amadvance/snapraid-daemon* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/amadvance/snapraid-daemon

[^ui-repo]: zenxedo. (2026). *zenxedo/mergerfs-ui* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/zenxedo/mergerfs-ui

[^dash-repo]: ItsMeRitch. (2026). *ItsMeRitch/mergerfs-dash* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/ItsMeRitch/mergerfs-dash

[^zgui-repo]: zim2323. (2026). *zim2323/mergerfs-gui* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/zim2323/mergerfs-gui

[^cosmos-repo]: azukaar. (2026). *azukaar/Cosmos-Server* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/azukaar/Cosmos-Server

[^cosmos-docs]: Cosmos Cloud. (2026). *Storage* [Documentation]. Retrieved 2026-12-11, from https://cosmos-cloud.io/docs/storage/

[^casaos]: IceWhaleTech. (2026). *CasaOS-LocalStorage* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/IceWhaleTech/CasaOS-LocalStorage

[^cockpit]: 45Drives. (2026). *cockpit-file-sharing* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/45Drives/cockpit-file-sharing
