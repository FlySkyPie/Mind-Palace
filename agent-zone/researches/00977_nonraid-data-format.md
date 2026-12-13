# NonRAID 儲存在硬碟上的資料是什麼型態？

## 摘要

NonRAID 是一套可在一般 Linux 發行版上運作、模仿 unRAID 陣列行為的開源儲存方案[^nonraid-readme]。它**不會**把資料以專屬或私有格式寫入硬碟。每一個資料硬碟上存放的，都是一個**完整、獨立、標準的 Linux 檔案系統**（例如 XFS、BTRFS 或 ZFS），可像一般硬碟一樣直接掛載與讀寫[^nonraid-readme][^unraid-fs]。陣列層的容錯（同位檢查，parity）則存放在專用的同位硬碟上，與檔案系統彼此獨立[^raidsize]。

換句話說，NonRAID 的資料是「一般檔案系統、檔案可被正常讀寫」的形式，而非某種加密或私有的特殊容器格式。

---

## NonRAID 是什麼

NonRAID 是 unRAID 系統中開源核心驅動 `md_unraid` 的分支（fork），主要目標是支援標準 Linux 發行版（以 Ubuntu LTS 以及 Debian 12/13 為主），讓使用者在沒有商業版 UnRAID 授權的情況下，也能建立具備同位保護的 unRAID 式儲存陣列[^nonraid-readme]。

專案在 GitHub 上的 `qvr/nonraid` 約有 370 顆星[^nonraid-stars]。

### 核心架構特徵

| 項目 | 說明 |
|---|---|
| 驅動模組 | `md_nonraid`，獨立核心模組，並非取代系統標準的 `md` 驅動[^nonraid-readme] |
| 同位計算模組 | `nonraid6_pq`，為 `raid6_pq` 的分支，用於雙同位（RAID-6 式）計算[^nonraid-readme] |
| 虛擬區塊裝置 | 陣列啟動後，每個資料槽會對應一個 `/dev/nmdXp1` 虛擬裝置[^nonraid-readme] |
| 超區塊（superblock） | 陣列狀態存於**陣列之外**的檔案（預設 `/nonraid.dat`），驅動載入時讀取[^nonraid-mgmt] |
| 最大規模 | 共 30 個槽位（28 個資料 + 2 個同位）[^nonraid-readme] |

---

## 資料在硬碟上的實際型態

### 每個資料硬碟都是一個獨立、完整的檔案系統

這是最關鍵的一點：NonRAID（如同 unRAID）**不做資料分散（striping）**。傳統 RAID 0/5/6/10 會把資料切片後分散寫到多顆硬碟，任何一顆單獨拔出都無法讀取；NonRAID 則相反，每一顆資料硬碟各自保存一個完整、自足的檔案系統[^raidsize][^unraid-fs]。

- 預設情況下，資料碟通常格式化為 **XFS**[^nonraid-readme][^unraid-fs]。
- 但 NonRAID **不強制**單一檔案系統，它與檔案系統無關（filesystem-agnostic）。同一陣列中，一顆可以格式化成 XFS、另一顆用 BTRFS，甚至其中一顆搭載 LUKS 加密再疊上 ZFS 都可以[^nonraid-readme]。

> 「Each data disk can have different filesystems — you can format one with XFS, another with BTRFS, have LUKS encryption with ZFS on one, etc.」[^nonraid-readme]

### 可獨立讀取，無須驅動或陣列

因為資料碟本身就是標準檔案系統，**任何一顆資料硬碟都可以直接拿到其他 Linux 機器上讀取**，不需要 NonRAID 驅動，也不需要同位硬碟[^nonraid-readme][^raidsize]。

> 「all data disk filesystems can still be accessed individually even without the array running」（即使陣列未運作，所有資料碟的檔案系統仍可個別存取）[^nonraid-readme]

專案文件也明確說明，即使發生災難性故障、損壞的硬碟數超過同位所能承受的範圍，也只有「損壞硬碟上的資料」會遺失，其餘硬碟仍可各自讀取[^nonraid-readme]。

### 分割表與分割區配置

每顆硬碟使用標準的 **GPT 分割表**，僅建立一個對齊的分割區（自 32 KiB 起，涵蓋整顆硬碟），建立指令例如[^nonraid-readme]：

```bash
sudo sgdisk -o -a 8 -n 1:32K:0 /dev/sdX
```

- `-o`：建立全新的 GPT 分割表
- `-a 8`：以 8 個磁區對齊
- `-n 1:32K:0`：建立第 1 個分割區，從 32 KiB 開始，延伸到硬碟末端

### 讀寫路徑：檔案系統位於虛擬裝置之上

檔案系統本體是寫在 NonRAID 的**虛擬區塊裝置**（`/dev/nmdXp1`）上，而非底層原始硬碟（`/dev/sdX`）。寫入虛擬裝置時，驅動會同步更新同位，以維持即時保護[^nonraid-readme]。

因此官方強烈建議**一律使用 NonRAID 的區塊裝置來建立檔案系統**；若直接對底層原始硬碟寫入，會繞過同位保護，並使陣列的同位失效[^nonraid-readme]。

> 「Always use the NonRAID block devices (`/dev/nmdXp1`) for filesystem creation, never the underlying raw drives (`/dev/sdX`).」[^nonraid-readme]

---

## 同位（Parity）如何運作

同位資料並不混入檔案系統內部，而是獨立於檔案系統之下：

- 使用 1 至 2 顆**專用同位硬碟**（槽位 0 為 P 同位，槽位 29 為 Q 同位，用於雙同位）[^nonraid-readme]。
- 同位是**在磁區／區塊層級**以 XOR（雙同位為 Reed-Solomon 計算）對所有資料碟對應磁區計算而成，因此可保護任意檔案系統（XFS、EXT4、BTRFS、ZFS 皆然）[^raidsize][^unraid-fs]。
- 同位硬碟容量必須 **大於等於** 陣列中最大的資料硬碟[^raidsize][^unraid-array]。
- 預設採 **讀取－修改－寫入（Read-Modify-Write）** 週期：每次寫入需先讀取舊資料與舊同位，計算後再寫回新資料與新同位，因此寫入效能約為單顆硬碟的 1/3[^nonraid-readme]。
- 可切換為 **Turbo／重建寫入模式**（`nmdctl set md_write_method 1`），改為讀取所有硬碟重新計算同位，以避免讀取－修改－寫入的效能損失[^nonraid-readme]。
- 提供 **同位檢查**（`nmdctl check`）掃描所有硬碟，驗證一致性並可選擇修正[^nonraid-readme]。
- 若資料碟缺失，陣列可進入 **降級模式（degraded）**，即時以同位加上其餘資料碟推算缺失內容[^nonraid-readme]。

---

## 示意圖

下圖說明 NonRAID 的資料與同位在硬碟上的相對關係：檔案系統各自獨立，同位為獨立的區塊層級資料。

```mermaid
graph TD
    subgraph 資料碟["資料硬碟（各自獨立的標準檔案系統）"]
        D1["/dev/nmd1p1<br/>XFS"]
        D2["/dev/nmd2p1<br/>BTRFS"]
        D3["/dev/nmd3p1<br/>ZFS（可選 LUKS）"]
    end
    subgraph 同位碟["專用同位硬碟"]
        P["槽位 0：P 同位（XOR）"]
        Q["槽位 29：Q 同位（雙同位時）"]
    end
    D1 --> P
    D2 --> P
    D3 --> P
    P --> Q
    SB["/nonraid.dat<br/>超區塊（陣列外，記錄陣列狀態）"]
    SB -.驅動載入時讀取.-> P
```

---

## 讀寫行為總表

| 面向 | NonRAID / unRAID 的行為 |
|---|---|
| 資料配置 | **不做分散（no striping）**，每顆資料碟為獨立檔案系統[^raidsize] |
| 檔案系統選項 | XFS（常見預設）、EXT4、BTRFS、ZFS，可逐碟混用[^nonraid-readme][^unraid-fs] |
| 同位 | 專用同位硬碟，區塊層級 XOR（雙同位為 Reed-Solomon）；容量須 ≥ 最大資料碟[^raidsize] |
| 陣列外讀取 | 任一資料碟可插入任意 Linux 系統直接讀取[^nonraid-readme][^raidsize] |
| 寫入負擔 | 每次寫入皆更新同位（RMW 或重建寫入）[^nonraid-readme] |
| 混合容量 | 支援（同位碟須 ≥ 最大資料碟）[^raidsize][^unraid-array] |
| 硬碟故障影響 | 僅故障硬碟上的資料有風險，其餘硬碟完全可讀[^nonraid-readme][^raidsize] |

---

## 結論

- NonRAID 儲存在硬碟上的資料，是**一般的、標準的 Linux 檔案系統**（如 XFS／BTRFS／ZFS），**不是某種私有或特殊格式**。
- 檔案可以**正常被讀寫與掛載**：任何一顆資料硬碟都能獨立掛載，無須 NonRAID 驅動或同位碟[^nonraid-readme]。
- 唯一的「特殊」之處在於**同位保護是額外、獨立的一層**：它存放在專用同位硬碟上，以磁區層級計算，位於檔案系統之下，因此不影響檔案系統的可讀性[^raidsize]。
- 陣列本身的組態（槽位對應、狀態）則記錄在**陣列之外**的超區塊檔案（預設 `/nonraid.dat`）[^nonraid-mgmt]。

---

## 來源反思

- **權威性**：`qvr/nonraid` 為專案官方 GitHub 儲存庫，屬第一手來源，最為可信[^nonraid-readme][^nonraid-mgmt]；UnRAID 官方文件（docs.unraid.net）為商業原專案官方說明，適合作為行為對照[^unraid-fs][^unraid-array]。
- **來源偏誤**：`raidsize.com` 為第三方教學／比較網站，內容與官方文件一致，可作為佐證，但不應單獨作為唯一依據[^raidsize]。
- **時效性**：NonRAID 文件與專案持續更新，本文引用的架構（槽位、`/dev/nmdXp1`、`/nonraid.dat` 等）以擷取當下（2026-12-11）之內容為準。
- **互相印證**：NonRAID 官方文件、UnRAID 官方文件與第三方來源三方說法一致，均指出「每顆資料碟為獨立檔案系統、同位獨立存放」的設計[^nonraid-readme][^unraid-fs][^raidsize]。

[^nonraid-readme]: qvr. (n.d.). *nonraid* [README]. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid

[^nonraid-mgmt]: qvr. (n.d.). *manual-management.md*. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid/blob/main/docs/manual-management.md

[^nonraid-stars]: qvr. (n.d.). *nonraid — GitHub repository*. Retrieved 2026-12-11, from https://github.com/qvr/nonraid

[^unraid-fs]: Lime Technology. (n.d.). *File Systems*. Unraid Docs. Retrieved 2026-12-11, from https://docs.unraid.net/unraid-os/using-unraid-to/manage-storage/file-systems/

[^unraid-array]: Lime Technology. (n.d.). *Array Overview*. Unraid Docs. Retrieved 2026-12-11, from https://docs.unraid.net/unraid-os/using-unraid-to/manage-storage/array/overview/

[^raidsize]: raidsize.com. (n.d.). *Unraid 1P*. Retrieved 2026-12-11, from https://raidsize.com/raid/unraid-1p/en
