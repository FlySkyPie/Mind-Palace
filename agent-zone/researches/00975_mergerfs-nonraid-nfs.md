# mergerfs、NonRAID 與 NFS 能否搭配使用？

## 摘要

可以。**NonRAID 與 mergerfs 是官方文件互相推薦的互補組合**：NonRAID 在核心層提供即時容錯（parity），但保留「每顆磁碟各自獨立的檔案系統」；mergerfs 則負責把這些獨立檔案系統彙整成單一掛載點（union view）。兩者搭配是社群公認的「Unraid 替代方案」之一[^cmp][^nonraid]。

至於 **NFS**，答案較為複雜且需要加上「條件」：mergerfs 官方文件確實提供「NFS 匯出」章節，並列出必要參數，但同時明確警告 NFS 與 FUSE 本質上並不相容，容易出現 stale file handle、檔案資訊不一致等問題[^remotenfs]。mergerfs 維護者更是直言「NFS 無法真正可靠地運作」[^disc1304]。

因此本報告的結論是：

| 組合 | 可行性 | 說明 |
|---|---|---|
| NonRAID + mergerfs（本機統一視圖） | ✅ 官方推薦 | 兩專案文件互相引用[^cmp][^nonraid] |
| mergerfs 直接以 NFS 匯出 | ⚠️ 可行但脆弱 | 需特定掛載參數，且效能與一致性有已知風險[^remotenfs][^disc1304] |
| NonRAID 底層磁碟 ＋ 在 NFS 客戶端執行 mergerfs | ✅ 較穩健的替代架構 | 避開直接匯出 FUSE 的固有問題[^disc1304] |

---

## 1. 三個元件的角色定位

### 1.1 mergerfs 是什麼

mergerfs 是一套以 FUSE 實作的「聯合檔案系統（union filesystem）」，可將多個既有掛載點（branch，底層路徑）合併成同一個掛載點，並提供檔案放置策略（placement policy）等機制。它**本身不提供容錯或 parity**，僅負責「彙整視圖與放置策略」[^cmp]。截至撰寫本報告時，其 GitHub 專案約有 **6.0k 顆星**，最新版本為 v2.42.x 系列[^mergerfsrepo]。

### 1.2 NonRAID 是什麼

NonRAID 是商業版 Unraid 系統所用的開源核心驅動 `md_unraid` 的一個分支（fork），由 GitHub 使用者 qvr 維護。它讓使用者在**一般的 Linux 發行版**（主要為 Ubuntu LTS、Debian 12/13，另測 Arch、Proxmox VE 等）上，也能使用 Unraid 風格的「含 parity 保護的儲存陣列」[^nonraid]。

其關鍵特性如下：

- **獨立核心模組**：模組名稱為 `md_nonraid`，透過 DKMS 安裝，**並不取代**系統原有的 `md` 驅動；另附一個 `nonraid6_pq` 模組處理 RAID-6 parity 運算，與系統的 `raid6_pq` 並存[^nonraid]。
- **僅不支援部分核心**：官方文件標示核心 6.9 與 6.10 **不受支援**[^nonraid]。
- **虛擬區塊裝置命名**：陣列啟動後，每顆資料碟會對應一個虛擬區塊裝置 `/dev/nmd1p1`、`/dev/nmd2p1`…（數字為插槽編號），使用者再自行於其上建立檔案系統[^nonraid]。
- **掛載字首**：`nmdctl mount` 預設會將所有檔案系統掛載到 `/mnt/diskN`（例如 `/mnt/disk1`），此字首可在 `/etc/default/nonraid` 中設定[^nonraid]。
- **寫入特性**：寫入採讀取-修改-寫入（read-modify-write）循環，理論寫入吞吐約為單碟的三分之一；可改用「turbo write」模式改善，或搭配 SSD/NVMe 快取碟[^nonraid]。
- 約有 **370 顆星**，最新 DKMS 版本為 `nonraid-dkms` 1.4.1[^nonraid]。

### 1.3 NFS 是什麼（簡述）

NFS（Network File System）是 Linux/Unix 環境常見的網路檔案分享協定。它的關鍵性質是**具狀態（stateful）**：用戶端與伺服器之間會維持檔案句柄（file handle）、快取與狀態；也因此對「頻外變更（out-of-band changes）」極為敏感[^disc1304]。

---

## 2. NonRAID + mergerfs：官方認可的組合

兩邊的文件都明確指出此組合可行：

- NonRAID 的 README 寫道：「你可以接著使用像 mergerfs 這樣的工具，把所有各自獨立的檔案系統呈現為單一掛載點，給你一個受 parity 保護的統一儲存池。」（原文："You can then present all the separate filesystems as a single mount point using tools like mergerfs, giving you a unified storage pool with parity protection."）[^nonraid]
- mergerfs 的專案比較頁對 NonRAID 的描述為：由於每個裝置都像傳統設定一樣擁有自己的檔案系統，「**它可以與 mergerfs 搭配使用，以滿足想要統一視圖的使用者**」[^cmp]。

典型的架構如下（示意圖，非實際檔案內容）：

```mermaid
flowchart LR
    subgraph 實體磁碟
        D1[/dev/sdX 資料碟 1/]
        D2[/dev/sdY 資料碟 2/]
        P1[/dev/sdZ parity 碟/]
    end
    D1 --> N1[/dev/nmd1p1/]
    D2 --> N2[/dev/nmd2p1/]
    P1 -. parity 保護 .-> N1
    P1 -. parity 保護 .-> N2
    N1 --> M1["/mnt/disk1 (XFS/Btrfs)"]
    N2 --> M2["/mnt/disk2 (XFS/Btrfs)"]
    M1 --> POOL["mergerfs 掛載點 /mnt/pool"]
    M2 --> POOL
```

需要注意：NonRAID **不負責**在 `nmd` 裝置上建立檔案系統，也不負責設定 mergerfs；這些都屬於使用者的手動步驟[^nonraid]。此外，mergerfs 的分支（branch）就是上述 `/mnt/diskN` 這些各自獨立的檔案系統。

---

## 3. NFS 這一層：可行，但有明確警告

### 3.1 官方立場

mergerfs 官方「Remote Filesystems」文件開宗明義寫道：

> 「必須指出，NFS 與 FUSE（mergerfs 所使用的技術）彼此搭配並不完美。它們大多可以透過變通方式處理，但如果你遇到問題，改用 Samba/SMB 可能值得一試。」[^remotenfs]

維護者 trapexit 在 GitHub 討論中的說法更直接：

> 「事實是 NFS 無法真正可靠地運作……這與 mergerfs 無關。NFS 是具狀態的協定，所有互動都必須透過它進行。如果你使用 NFS，就必須只透過 NFS 存取該儲存。」[^disc1304]

> 「NFS 對 unionfs 或一般 FUSE 而言都不是好選擇。頻外變更太多……而且 NFS 與 FUSE 的互動存在根本性問題。」[^disc1304]

### 3.2 若仍要直接匯出 mergerfs，官方列出的必要設定

**mergerfs 掛載參數（mount options）** [^remotenfs]：

| 參數 | 值 | 用途 |
|---|---|---|
| `never-forget-nodes` | `true` | NFS 會用 `name_to_handle_at` / `open_by_handle_at` 保留檔案參考；需避免 mergerfs 過早忘掉節點而導致 stale handle。舊名為 `noforget`。 |
| `inodecalc` | `path-hash` | 依相對路徑雜湊產生 inode，避免檔案被解析到不同 branch 時 inode 改變，觸發 NFS 的 "fileid changed" 錯誤。 |
| `lazy-umount-mountpoint` | `false`（或保持未設） | 惰性卸載會導致後續掛載到同一掛載點的 NFS 遠端掛載懸置，直到重新執行 `exportfs`。 |

**NFS 匯出設定（`/etc/exports`）** [^remotenfs]：

| 設定 | 值 | 用途 |
|---|---|---|
| `fsid` | 隨機 UUID（可用 `uuidgen` 產生） | FUSE 檔案系統沒有不同的 `st_dev` 值，匯出時需以 UUID 區隔。 |
| `no_root_squash` | — | 非技術上必要，但建議。若 root squash，用戶端以 root 執行之應用請求會以其他身分呈現給 mergerfs。 |

補充：mergerfs 另有 `nfsopenhack` 參數（`off`/`git`/`all`），用於繞過 NFS 非完全符合 POSIX 所導致、以唯讀模式開檔寫入的權限問題；預設為 `off`[^options]。另有 `export-support`（預設 `true`）為低階 FUSE 旗標，一般不需要更動[^options]。

### 3.3 已知問題

- **陳舊檔案句柄（stale file handle / ESTALE）**：NFS 對頻外變更敏感，若檔案在 mergerfs 底層被改動而解析到不同 branch，inode 改變即可能出錯[^disc1304][^remotenfs]。
- **目錄列表不完整／檔案遺失**：社群曾回報透過 NFS 讀取 mergerfs 時 `ls` 顯示不完整[^remotenfs]。
- **效能退化**：當啟用檔案快取（`cache.files` 非 `off`）時，核心在每次寫入前可能發出 `security.capability` 的 `getxattr` 請求，在網路檔案系統（NFS、SMB）上尤其造成效能下降[^options]。
- 維護者結論：此問題「永遠會在某種程度上存在」，即使持續改進亦然[^disc1304]。

---

## 4. 建議架構與決策

若目標是「NonRAID（本機 parity 陣列）＋ mergerfs（統一視圖）＋ 對外提供 NFS」，建議依需求選擇：

```mermaid
flowchart TD
    Q1{是否需要對外提供 NFS?}
    Q1 -- 否 --> A[NonRAID + mergerfs 本機使用<br/>官方推薦，最穩定]
    Q1 -- 是 --> Q2{一致性/穩定性是否關鍵?}
    Q2 -- 是 --> B[架構 B：各 /mnt/diskN 分別匯出<br/>在 NFS 用戶端以 mergerfs 彙整]
    Q2 -- 否 --> C[架構 C：直接匯出 mergerfs 掛載點<br/>套用 never-forget-nodes<br/>inodecalc=path-hash<br/>fsid=UUID 等設定，並接受風險]
```

- **架構 A（本機）**：直接 NonRAID + mergerfs，是最被官方背書的用法[^cmp][^nonraid]。
- **架構 B（分別匯出、用戶端彙整）**：避免直接匯出 FUSE。這樣 NFS 所看到的是傳統的實體檔案系統（XFS/Btrfs），避開 FUSE 與 NFS 的固有衝突。惟需注意此做法會讓用戶端看到多個獨立掛載點，需在用戶端自行跑 mergerfs（此為社群常見變通做法）[^disc1304]。
- **架構 C（直接匯出 mergerfs）**：僅在無法採用架構 B 時使用，並務必套用 §3.2 全部參數，且**嚴格禁止頻外變更**（所有存取都須經由 NFS）[^remotenfs][^disc1304]。
- **替代方案**：若對穩定性要求高，可考慮以 **Samba/SMB** 取代 NFS，官方明確建議遇到問題時可改試 SMB[^remotenfs]。

---

## 5. 來源評論與批判性反思

- **權威性**：本報告主要依據兩個專案的官方文件（mergerfs 官方文件站、NonRAID GitHub README），屬第一手權威來源。
- **潛在偏誤**：mergerfs 文件對 NFS 的評價偏負面，且維護者立場一貫保守；這對使用者而言是有價值的「風險揭露」，但也可能低估了在受控環境下的實際可用性。NonRAID README 對 mergerfs 的推薦則屬正面，兩者互補而非競爭。
- **時效性**：mergerfs 與 NonRAID 皆活躍維護中，參數名稱與支援核心範圍可能變動（例如 `use_ino` 已於 2.35.0 移除、`noforget` 更名為 `never-forget-nodes`）[^options]。實作前應以最新官方文件為準。
- **未取得直接佐證者**：NonRAID 的 README **未提及 NFS 或 SMB**，因此「NonRAID + NFS」的相容性推論是建立在「NonRAID 產出的是標準 Linux 檔案系統」之上，而非 NonRAID 專案的明確背書[^nonraid]。

---

## 參考資料

[^cmp]: trapexit. (n.d.). Project comparisons. mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/project_comparisons/

[^nonraid]: qvr. (n.d.). NonRAID [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid

[^remotenfs]: trapexit. (n.d.). Remote filesystems. mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/remote_filesystems/

[^options]: trapexit. (n.d.). Configuration options. mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/config/options/

[^disc1304]: trapexit. (2025). NFS and mergerfs [Online discussion comment]. GitHub Discussions. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs/discussions/1304

[^mergerfsrepo]: trapexit. (n.d.). mergerfs [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs
