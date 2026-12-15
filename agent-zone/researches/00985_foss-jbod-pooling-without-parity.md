# 是否有一種像 NonRAID 但「不做奇偶校驗、只把檔案複製/分散」的 FOSS 方案？

## 摘要

有，而且不只一種。NonRAID 是 Unraid 陣列核心（`md_unraid` 驅動）的 GPL 開源分支，它保留的正是 **奇偶校驗（parity）** 機制：用 1～2 顆專用校驗碟，讓多顆大小不一的資料碟組成可容錯的陣列[^nonraid]。因此嚴格來說，「像 NonRAID 但不做奇偶校驗」並不是 NonRAID 的替代品，而是 **同一使用情境（混合大小硬碟、整檔存放、可逐碟讀取）下的『純 JBOD 匯集（pooling）』路線**。

這條路線的代表是 **mergerfs**：它把多個檔案系統邏輯上合併成單一掛載點，每份檔案完整地寫在某一顆碟上，不做條帶化、也不做校驗與備援[^mergerfs]。除此之外還有 **Greyhole**（檔案層複製，非校驗）、**unionfs-fuse**、**mhddfs**、**nofs** 等。若想要「不校驗但仍有備援」，Greyhole 提供的是 **整檔複製（replication）** 而非 parity[^greyhole]。

---

## 背景：NonRAID、Unraid 陣列與「pool」的差別

| 概念 | 是否用 parity | 說明 |
|---|---|---|
| Unraid 主陣列 | 是 | 檔案整檔存在個別碟上、不條帶化；1～2 顆校驗碟可重建任一單（或雙）碟故障；parity 碟容量須 ≥ 最大資料碟[^unraid-array] |
| Unraid cache pool | 是（依 BTRFS/ZFS 的 RAID 等級） | 另一套機制，多半是 SSD/NVMe 以 BTRFS 或 ZFS 組成 RAID0/1/10/5/6 或 RAIDZ；作為 Mover 的快取落地區[^unraid-pool] |
| NonRAID | 是 | Unraid `md_unraid` 驅動的 GPL-2.0 分支，以 DKMS 形式發佈於 Ubuntu LTS、Debian 12/13 等，附 CLI 工具 `nmdctl`；混合碟大小與檔案系統（XFS/BTRFS/ZFS/LUKS），但**仍以 parity 容錯**[^nonraid] |
| 本文主題（純匯集） | 否 | 只把多顆碟合併成一個檢視，不做 parity；要備援就靠**整檔複製**或外掛 SnapRAID[^mergerfs] |

NonRAID 的 README 明確寫道：驅動會「取多顆區塊裝置，讓其中 1～2 顆作為校驗碟，儲存計算出的 parity 資料，以便在任一（或雙）碟故障時重建」[^nonraid]。也就是說，**NonRAID 本身就是 parity 方案**；若使用者要的是「不要 parity、只要把檔案放到不同碟上」，真正對應的是 union/pooling 類工具，而 NonRAID 專案自己反而建議「再用 mergerfs 之類工具把各檔案系統呈現成單一掛載點」[^nonraid]。

---

## 純匯集（無 parity）的 FOSS 方案

### 1. mergerfs（最主流，強烈推薦）

mergerfs 是 FUSE 使用者空間的 union 檔案系統，自稱「JBOFS（Just a Bunch of FileSystems）」，把多個分支路徑合併為單一掛載點，用可設定的 **placement policy**（如 `mfs`、`epmfs`、`ff`、`lfs`、`rand`、`pfrd` 等）決定新檔案落到哪個分支。它明確把「RAID 式 parity 計算」「備援」「把檔案切分到多個分支」列為 **Non-features**，並建議需要 parity 時自行搭配 SnapRAID[^mergerfs]。每份檔案完整存放於單一分支，因此單碟故障只影響該碟資料，其餘碟仍可讀；硬碟可逐顆抽出、直接以一般檔案系統讀取[^mergerfs]。

- 授權：ISC（寬鬆授權，商用亦可）[^mergerfs]
- 星數：約 6,000（GitHub API 即時抓取約 6,016）[^mergerfs]
- 最新版本：v2.42.0，2026-05-08[^mergerfs]（第三方追蹤站另有 2.42.1/2.42.2 的紀錄，但 GitHub 官方 releases 頁、tags、Atom feed 均仍顯示 2.42.0，未能於官方來源核實，讀者宜自行確認）[^mergerfs]
- 維護狀態：非常活躍，由主要作者 trapexit 持續開發[^mergerfs]

### 2. Greyhole（無 parity，但可整檔複製）

Greyhole 不是 FUSE 檔案系統，而是以 **Samba VFS 模組**攔截檔案操作，把任意大小、任意介面的硬碟匯集成 JBOD 池（池容量約等於各碟剩餘空間總和）。它可 **逐共用設定檔案要保留幾份複本**，並把複本分散到不同實體碟；複本是一般檔案、正常檔名，抽出的碟可直接他處讀取。它**不使用 parity**，靠的是整檔複製，因此 N 份複本佔用 N 倍空間[^greyhole]。

- 授權：GPL-3.0[^greyhole]
- 星數：284[^greyhole]
- 最新版本：0.15.30 / 重新標記 0.15.30-1（2026-10-16 / 2026-10-22），主要為 Samba 4.23–4.25 相容性[^greyhole]
- 維護狀態：仍在維護，但幾乎只有單一維護者、更新以相容性為主，版本長年停在 0.15.x[^greyhole]
- 注意：需搭配 Samba 與資料庫，且為非同步（cron/daemon）處理，對大量小檔或高變動工作負載較不適合[^greyhole]

### 3. unionfs-fuse

FUSE 使用者空間的 union 檔案系統，把多個目錄（branch）合併為單一虛擬檢視，主打 **read-only 底層 + 可寫上層的 copy-on-write（CoW）疊加**，常用於 Live USB、無碟開機、容器式情境。它不做 parity、也不做複製，語意上較接近 overlayfs 而非儲存池[^unionfs]。

- 授權：New BSD（3-clause）[^unionfs]
- 星數：381[^unionfs]
- 最新標記：v3.8，2026-10-10；無 GitHub Releases，僅以 git tag 發佈[^unionfs]
- 維護狀態：仍在維護，但實質上為單一兼職維護者，議題處理與發佈節奏不固定；近期 commit 甚至標註 AI 協助[^unionfs]

### 4. mhddfs（已淘汰，勿用）

早期的 FUSE union 檔案系統，依剩餘空間把新檔寫到各分支，並有 `mlimit` 門檻避免寫滿單碟。但已知有目錄走訪時 segfault 等長年可靠性問題，作者本人已改用 mergerfs；mergerfs 作者維護的 stub repo 直接寫明「PLEASE DON'T USE THIS」[^mhddfs]。

- 授權：GPL-3.0[^mhddfs]
- 維護狀態：實質廢棄，無官方 GitHub 活躍倉庫[^mhddfs]

### 5. nofs（新興、低星、非 FUSE）

純使用者空間的 mergerfs/unionfs/overlayfs 替代品，**不是** FUSE 掛載，而是以子命令（`ls`、`cp`、`mv`、`create` 等）操作合併後的多碟檢視，支援 `pfrd`、`mfs`、`lfs`、`epmfs` 等 policy。無 parity、無備援，每顆分支若故障即遺失該分支資料[^nofs]。

- 授權：MIT[^nofs]
- 星數：19（非常低，屬小眾/早期專案）[^nofs]
- 最新版本：v0.2.0（2026-04-02）[^nofs]

### 6. btrfs `single` profile（核心內建，非 FUSE）

btrfs 支援多裝置檔案系統，其中 **`single` profile** 對每個 chunk 只存 **一份**、既無鏡像也無 parity，但檔案系統可橫跨多顆裝置，因此這些單份 chunk 會分散到各碟。ArchWiki 形容它為「無鏡像、無條帶、無 parity，可把多顆裝置映射成單一檔案系統，等同 mdadm 的 LINEAR」[^btrfs]。它以約 1 GiB 的 data chunk、256 MiB 的 metadata chunk 為單位，依「剩餘空間最多」的裝置放置；**大檔可能跨多個 chunk、橫跨多顆碟**[^btrfs]。

關鍵警訊：**在 `single` profile 下，單顆裝置故障的損失不只是「該碟上的檔案」**。資料在存活碟上的位元組仍在，但：

- 若 metadata/system 也用 `single`，遺失部分 metadata tree 可能導致整個檔案系統無法掛載或大範圍檔案消失；多裝置檔案系統**至少應使用 `-m raid1`**[^btrfs]。
- 即使 metadata 用 `raid1`，橫跨到壞碟 chunk 的大檔或檔案的片段仍可能無法讀取，需以 `ddrescue` 等方式搶救；實際案例顯示檔案系統只能以 `-o ro,degraded` 唯讀掛載[^btrfs]。

`single` **完全沒有 parity**；parity 僅存在於 `raid5`（1 份 parity）與 `raid6`（2 份 parity），而官方文件明言 raid5/raid6 不適合生產環境、僅供測試評估[^btrfs]。換言之，btrfs `single` 提供的是「核心內建、無 parity、非 FUSE 的 JBOD 匯集」，與 mergerfs 的定位相近，但在單碟故障後的復原敘事上比 mergerfs「每檔整份存單碟」更不利，代價與風險需自行斟酌[^btrfs][^mergerfs]。

- 授權：GPL-2.0（Linux 核心內建）[^btrfs]
- 維護狀態：核心主線持續維護[^btrfs]

### 7. 其他與 Windows／NAS OS 的對照

- **StableBit DrivePool**：非 FOSS，為 Windows（10/11/Server 2016–2025）的商業軟體（約 US$29.95），以 NTFS/ReFS 存放一般檔案，僅做逐資料夾複製（x2/x3），**不做 parity**；常與 SnapRAID 搭配補上校驗[^drivepool]。
- **Drive Bender**：Windows 商業軟體，僅複製、無 parity，已於 2023-04-01 停止[^drivebender]。
- **Liquesce**：Windows 上的 FOSS 合集方案，僅 union、無 parity，實質停滯[^liquesce]。
- **OpenMediaVault（OMV 8）**：FOSS（GPL-3.0）NAS 發行版，本身不含匯集；需外掛 mergerfs 外掛（匯集）與 SnapRAID 外掛（校驗）[^omv]。
- **MOS**：AGPL-3.0、以 Devuan 為底，預設以 mergerfs/SnapRAID 匯集混合碟並支援可選 parity[^mos]。

---

## 對照表

| 專案 | 類型 | 授權 | 星數 | 做 parity？ | 會複製檔案？ | 維護狀態 |
|---|---|---|---|---|---|---|
| mergerfs | FUSE union FS | ISC | ~6,000 | 否 | 否（單份） | 非常活躍 |
| Greyhole | Samba VFS 池 | GPL-3.0 | 284 | 否 | 是（可逐共用設定份數） | 低度維護 |
| unionfs-fuse | FUSE overlay | BSD-3 | 381 | 否 | 否 | 低度維護 |
| mhddfs | FUSE union FS | GPL-3.0 | — | 否 | 否 | 已廢棄 |
| nofs | 使用者空間子命令 | MIT | 19 | 否 | 否 | 早期/活躍 |
| btrfs `single` | 核心內建多裝置 FS | GPL-2.0 | — | 否 | 否 | 核心主線維護 |
| NonRAID（對照） | 核心模組（Unraid 分支） | GPL-2.0 | ~370 | **是（1～2 校驗碟）** | 否 | 活躍 |

---

## 決策流程

```mermaid
flowchart TD
    A[需求：混合大小硬碟組成單一儲存空間] --> B{要不要容錯？}
    B -- 不要，只要能合併 --> C[mergerfs：單一掛載點、每檔整份存一碟]
    B -- 要，且接受整檔複製 --> D[Greyhole：逐共用設定複本份數]
    B -- 要，且要 parity 容錯 --> E[NonRAID / SnapRAID + mergerfs]
    C --> F{之後想加容錯？}
    F -- 是 --> E
    F -- 否 --> C
```

---

## 結論與建議

- **要「像 NonRAID 但不做 parity」→ 首選 mergerfs**：成熟、活躍、ISC 授權、約 6,000 星，且是 NonRAID 專案本身建議搭配的呈現層[^nonraid][^mergerfs]。
- **要「不校驗但仍有備援」→ Greyhole 的整檔複製**（或 mergerfs + SnapRAID 補校驗）[^greyhole]。
- **避免 mhddfs**（已廢棄且有可靠性問題）；unionfs-fuse 偏 overlay 情境、並非為 NAS 池而生[^mhddfs][^unionfs]。
- 重要提醒：mergerfs 與 unionfs-fuse 本身**對硬碟故障毫無保護**；Greyhole 只有在複本份數 ≥2 時才有備援；SnapRAID 僅保護到上次 `sync` 為止[^mergerfs][^greyhole]。無論採哪種方案，仍應獨立備份。

---

[^nonraid]: qvr. (n.d.). *nonraid: NonRAID - Unraid array without the Unraid OS*. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid
[^mergerfs]: trapexit. (n.d.). *mergerfs - a featureful union filesystem*. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs
[^greyhole]: Boudreau, G. (n.d.). *Greyhole*. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole
[^unionfs]: Podgorny, R. (n.d.). *unionfs-fuse*. GitHub. Retrieved 2026-12-11, from https://github.com/rpodgorny/unionfs-fuse
[^mhddfs]: Mamedov, R. (n.d.). *mhddfs*. Retrieved 2026-12-11, from https://romanrm.net/mhddfs
[^nofs]: chapmanjacobd. (n.d.). *nofs*. GitHub. Retrieved 2026-12-11, from https://github.com/chapmanjacobd/nofs
[^btrfs]: Btrfs project. (n.d.). *Volume management* and *mkfs.btrfs*. Btrfs documentation. Retrieved 2026-12-11, from https://btrfs.readthedocs.io/en/latest/Volume-management.html ; https://btrfs.readthedocs.io/en/latest/mkfs.btrfs.html ; ArchWiki. (n.d.). *Btrfs*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Btrfs
[^unraid-array]: Lime Technology. (n.d.). *Array overview*. Unraid Docs. Retrieved 2026-12-11, from https://docs.unraid.net/unraid-os/using-unraid-to/manage-storage/array/overview/
[^unraid-pool]: Lime Technology. (n.d.). *Cache pools*. Unraid Docs. Retrieved 2026-12-11, from https://docs.unraid.net/unraid-os/using-unraid-to/manage-storage/cache-pools/
[^drivepool]: Covecube. (n.d.). *StableBit DrivePool*. Retrieved 2026-12-11, from https://stablebit.com/DrivePool
[^drivebender]: Division-M. (n.d.). *Drive Bender*. Retrieved 2026-12-11, from https://www.drivebender.com/
[^liquesce]: Smurf-IV. (n.d.). *Liquesce*. GitHub. Retrieved 2026-12-11, from https://github.com/Smurf-IV/Liquesce
[^omv]: OpenMediaVault. (2025). *openmediavault 8 "Synchrony" released*. Retrieved 2026-12-11, from https://www.openmediavault.org/blog/2025/12/omv8-synchrony-released/
[^mos]: homeserver.page. (n.d.). *MOS*. Retrieved 2026-12-11, from https://homeserver.page/nas-os/mos
