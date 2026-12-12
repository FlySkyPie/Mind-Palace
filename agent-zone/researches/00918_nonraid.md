# NonRAID 是什麼？

## 摘要

**NonRAID** 是一套自由且開放原始碼的 Linux 核心驅動程式，它是商業軟體 UnRAID 系統中 `md_unraid` 核心驅動的分支（fork）。它的目的是讓使用者能在標準的 Linux 發行版（主要為 Ubuntu LTS 與 Debian 12/13，另支援 Arch 與 Proxmox VE）上，建立具備容錯（parity）保護的 UnRAID 式儲存陣列，而不需要購買 UnRAID 授權或執行整套商業化的 UnRAID 作業系統[^repo]。本文將說明其定位、運作原理、與傳統 RAID 及 UnRAID 的差異、功能特性，以及適用對象。

## 專案定位

根據專案 README 的說明：

> "NonRAID is a fork of the unRAID system's open-source `md_unraid` kernel driver for supported kernels, but targeting primarily Ubuntu LTS releases, and Debian 12/13, enabling UnRAID-style storage arrays with parity protection outside of the commercial UnRAID system."[^repo]

也就是說，NonRAID 針對的是 **DIY 玩家與自架（homelab）族群**，讓他們在不進入 UnRAID 商業生態系的前提下，取得類似 UnRAID 的容錯儲存體驗[^repo]。

專案由 GitHub 使用者 `qvr` 開發，主要倉庫位於 [github.com/qvr/nonraid](https://github.com/qvr/nonraid)，採用 GPL-2.0 授權（與 Linux 核心及 `md_unraid` 驅動本身相同）[^repo]。專案並明確聲明與 UnRAID 母公司 Lime Technology, Inc. 無任何關聯[^repo]。

## 運作原理

### 架構：不分割的容錯 JBOD

NonRAID 本質上是一個「具備容錯保護的 JBOD（Just a Bunch Of Disks）」陣列。它把多顆區塊裝置（硬碟）組成一個陣列，其中 1 至 2 顆硬碟作為 **容錯磁碟（parity disk）**，其餘為 **資料磁碟（data disk）**[^repo]。

- **單一容錯**：以 XOR 方式計算容錯資料（類似 RAID-5），可承受任一顆磁碟損毀。
- **雙重容錯**：可承受任意兩顆磁碟同時損毀（類似 RAID-6）[^repo]。

與傳統 RAID 最大的差異在於：NonRAID **不做資料分割（no striping）**。單一檔案完整存在於單一資料磁碟上，因此每顆資料磁碟都擁有**各自獨立的檔案系統**，可以混用不同格式（例如一顆用 XFS、另一顆用 BTRFS、再一顆用 LUKS 加密的 ZFS 等）[^repo]。

> "Each data disk can have different filesystems - you can format one with XFS, another with BTRFS, have LUKS encryption with ZFS on one, etc."[^repo]

若要將多顆磁碟呈現為單一邏輯池，通常再搭配 [mergerfs](https://github.com/trapexit/mergerfs) 之類的工具進行合併[^repo]。

### 核心驅動（md_nonraid）

不同於上游 UnRAID 會「取代」核心標準 `md` 驅動，NonRAID 將其驅動獨立成一個核心模組 `md_nonraid`，可透過 DKMS 安裝在支援的核心版本上，無需修補核心或替換標準 `md` 驅動[^repo]。

> "Unlike in UnRAID, where the driver replaces the kernel's standard `md` driver, the NonRAID driver has been separated into it's own kernel module (`md_nonraid`)."[^repo]

在容錯計算方面：

- 單一容錯使用系統既有的 `raid6_pq` 模組進行 XOR 計算。
- 雙重容錯則由 NonRAID 另外提供的 `nonraid6_pq` 模組負責（內含上游 UnRAID 的容錯修補），與未修改的系統 `raid6_pq` 模組並存而不衝突[^repo]。

### 區塊裝置與讀寫行為

陣列啟動後會產生對應的虛擬區塊裝置（如 `/dev/nmd1p1`、`/dev/nmd2p1`，每個資料槽一個）。寫入透過 **讀取-修改-寫入（read-modify-write）** 循環進行：先讀取原有資料與容錯資料，計算出新的容錯值，再同時寫入新資料與新容錯，因此寫入吞吐量約為單碟的三分之一[^repo]。

另提供 **turbo write（reconstruct write）** 模式，改為讀取所有磁碟重新計算容錯，以提升寫入效能，代價是需轉動所有磁碟。讀取方面，單一檔案受限於單碟速度，但不同磁碟上的並行讀取可同時進行[^repo]。

陣列組態儲存在陣列之外的 **superblock 檔案**（預設為 `/nonraid.dat`），而非寫在磁碟本身上[^repo]。

### 管理工具（nmdctl）

`nmdctl` 是一支命令列工具，負責陣列的建立、啟動／停止、新增／更換磁碟、掛載、容錯檢查與監控，並附帶 systemd 服務與 timer，可實現開機自動啟動與排程容錯檢查[^repo]。

## 與傳統 RAID 及 UnRAID 的比較

| 特性 | NonRAID | 傳統 RAID（5/6） | UnRAID（商業版） |
|------|---------|------------------|------------------|
| 資料配置 | 每顆磁碟各自獨立檔案系統（JBOD 式） | 資料分割於所有磁碟 | 每顆磁碟各自獨立檔案系統 |
| 混用磁碟容量 | 支援（容錯碟 ≥ 最大資料碟） | 不支援或受限 | 支援 |
| 單檔讀取速度 | 單碟速度 | 彙整多碟頻寬（分割） | 單碟速度 |
| 寫入速度 | 約單碟 1/3（RMW） | 有容錯負擔但可並行寫入 | 約單碟 1/3 |
| 超過容錯能力的損毀 | 僅損毀磁碟的資料遺失 | 整個陣列可能無法還原 | 僅損毀磁碟的資料遺失 |
| 核心整合 | 獨立 DKMS 模組（`md_nonraid`） | 內建於核心 `md` 驅動 | 取代核心 `md` 驅動 |
| 使用者介面 | 命令列（`nmdctl`），社群 Web UI 開發中 | 多樣（CLI/Web/GUI） | 完善 Web UI 與外掛生態 |
| 授權 | GPL-2.0（自由開放） | 依實作而異 | 商業（專有，核心元件為 GPL） |
| 作業系統 | 標準 Linux 發行版 | 任意 OS | 需專用 UnRAID OS |

（表格整理自專案 README 與說明文件[^repo]）

其中一項關鍵差異在於**災難性損毀時的資料保全**。README 指出：

> "In catastrophic disk failures where more drives fail than parity would allow, only the data on the failed drives can be lost — all data disk filesystems can still be accessed individually even without the array running."[^repo]

相對地，傳統分割式 RAID 在此情境下可能整組無法還原；而 UnRAID 則本身即採用相同的不分割設計[^repo]。

## 主要功能特性

- 支援 1 或 2 顆容錯碟，對應單碟／雙碟損毀保護[^repo]。
- 支援混用檔案系統（XFS、BTRFS、ZFS、ext4、LUKS）與混用磁碟容量[^repo]。
- 每顆磁碟的檔案系統可獨立掛載，即使陣列未啟動亦能單獨存取[^repo]。
- `nmdctl` 命令列管理工具：建立、啟停、新增／更換／取消指派磁碟、掛載、容錯檢查[^repo]。
- turbo／reconstruct 寫入模式以提升寫入效能[^repo]。
- 排程容錯檢查（corrective 或 check-only），可透過 systemd timer 執行[^repo]。
- 支援 LUKS 加密，並可於開機時以 keyfile 自動解鎖。
- 支援快取碟（SSD/NVMe + mergerfs + mover script）以改善寫入效能。
- systemd 整合，可於開機自動啟動並掛載陣列。
- 陣列健康狀態異常通知（透過 `NONRAID_NOTIFY_CMD`，可串接 Apprise、Discord、Email 等）。
- 提供 New Config 模式以重新組織陣列拓樸，以及容錯碟升級（parity swap）流程。
- 實驗性的 UnRAID 陣列移轉支援。
- 以 DKMS 為基礎，核心更新時會自動重建模組；並提供 Ubuntu/Debian 的 PPA 與 Arch 的 AUR 套件。
- 支援 Prometheus 輸出格式以供監控整合。

（功能清單整理自專案說明文件[^repo]）

## 系統需求與核心相容性

**支援的核心分支對照：**

| 核心範圍 | NonRAID 分支 | 上游基準 | 已測試發行版 |
|----------|--------------|----------|--------------|
| 6.1 – 6.4 | `nonraid-6.1` | unRAID 6.12.15 | Debian 12 |
| 6.5 – 6.8 | `nonraid-6.6` | unRAID 7.0.1 | Ubuntu 24.04 LTS GA 核心 |
| 6.11 – 7.2 | `nonraid-6.18` | unRAID 7.3.0 | Ubuntu 26.04 LTS、Ubuntu 24.04 LTS HWE、Debian 13、Arch、Proxmox VE 9 |

（資料取自專案 README 之核心支援矩陣[^repo]）

核心 6.9 與 6.10 不在支援之列。此外，最低需求包含：Linux 發行版（主要為 Ubuntu LTS／Debian）、核心標頭與建置工具（gcc、make、DKMS）、熟悉命令列操作、至少 2 顆硬碟（1 容錯 + 1 資料，且容錯碟容量須 ≥ 最大的資料碟），以及具備穩定的 `/dev/disk/by-id/` 裝置路徑[^repo]。

**版本資訊：** 專案包含兩個獨立版號的套件，分別為核心驅動 `nonraid-dkms` 與工具 `nonraid-tools`（含 `nmdctl` 與 systemd 單元）[^repo]。

## 適用對象

NonRAID 主要面向 **進階 Linux 使用者與自架玩家**：

- 想要類似 UnRAID 的容錯儲存、能彈性混用不同容量硬碟，但不願購買 UnRAID 授權或使用其專有作業系統者。
- 偏好以標準 Ubuntu／Debian／Arch／Proxmox 作為基底系統者。
- 熟悉命令列、願意接受較低寫入速度、且自行架設 mergerfs／快取／mover 等配套者。
- 以 homelab／媒體伺服器（如 Plex、Jellyfin、檔案儲存）等**讀取為主、寫入不頻繁**的工作負載為主者。

專案 README 明確提醒：

> "This project requires being comfortable with the Linux command line, and carefully following how `nmdctl` is meant to be used. Use at your own risk, and always have backups!"[^repo]

因此，它**不適合**初學者、無法備份卻又要求關鍵任務可靠性的企業部署，或需要高持續寫入吞吐的工作負載（如資料庫、影片剪輯）。

## 社群與維護狀態

專案在 GitHub 上約有 369 顆星（截至擷取時）。作者自述此專案是「出於興趣與好玩」而開發，不保證上游變更能多快同步、甚至是否會同步[^repo]：

> "This was done out of interest and for fun — no guarantees on how quickly upstream changes are synced, or if they are done at all."[^repo]

儘管如此，作者也提到已有不少使用者將其用於（homelab）正式環境，包含一位使用者在半 PB（petabyte）規模的陣列上運行[^repo]。官方支援管道為 GitHub Discussions，並強調應使用該專案自身的論壇而非 UnRAID 的論壇尋求協助[^repo]。

## 參考資料

[^repo]: qvr. (n.d.). *NonRAID* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid
