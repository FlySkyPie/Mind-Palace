# 與 mergerfs 搭配使用的開源冗餘（Redundancy）解決方案調查

## 摘要

mergerfs 是一套以 FUSE（Filesystem in Userspace）實作的聯合檔案系統（union filesystem），它把多個各自獨立、已格式化的檔案系統（目錄、硬碟、網路共享等）「疊合」成單一掛載點，行為類似於 JBOFS（Just a Bunch of FileSystems）。它只負責彙整與代理檔案操作，本身**不切割檔案、不使用區塊層條帶（striping），也不提供任何同位檢查（parity）或冗餘**。[^mergerfs-readme][^mergerfs-docs]

因此，實務上若要保護資料，mergerfs 幾乎總是與另一套獨立的冗餘工具「搭配」使用。本報告調查這些工具的種類、運作方式、與 mergerfs 的關係，以及社群與官方文件中的推薦程度。核心結論：**官方與維護者背書的同位檢查方案首選是 SnapRAID（排程式）與 NonRAID（即時式）；檔案層級複製則推薦 rsync／rclone 或官方 mergerfs-tools 中的 `mergerfs.dup`；對資料完整性與快照有更高需求者，常見做法是把 ZFS 或 Btrfs 的資料集一併納入 mergerfs 的 branch 中混合使用。**[^mergerfs-compare][^mergerfs-issue847]

```mermaid
flowchart LR
  subgraph POOL["mergerfs 掛載點（無冗餘）"]
    D1["/mnt/disk1"]
    D2["/mnt/disk2"]
    D3["/mnt/disk3"]
  end
  P["同位硬碟 / 複製來源"]
  D1 -. "SnapRAID 排程同位<br/>或 NonRAID 即時同位<br/>或 rsync / dup 複製" .- P
  D2 -. 同上 .- P
  D3 -. 同上 .- P
```

---

## 背景：mergerfs 為何需要外掛冗餘工具

### mergerfs 的定位與「非功能」

mergerfs 的官方文件把「類似 RAID 的冗餘」與「冗餘」明確列在**非功能（non-features）**清單中，並直接指向 SnapRAID 與 NonRAID 兩個專案作為替代方案[^mergerfs-readme][^mergerfs-docs]。在官方專案比較文件中，維護者也寫明：

> 「mergerfs 不提供同位檢查或冗餘功能，因此在此方面這些技術無法相較。**SnapRAID** 或 **NonRAID** 可以與 mergerfs 結合以提供冗餘。」[^mergerfs-compare]

### 維護者的立場

維護者 trapexit 在 GitHub Issue #847 中明確拒絕把冗餘功能直接做進 mergerfs，理由是邊界情況與錯誤條件的安全處理遠比多數使用者想像的複雜，交由頻外（out-of-band）工具處理才是更好的做法。他提到：

> 「取得冗餘與複製的方式有很多種……為什麼要把它做進 mergerfs，而不是像其他人現在做的一樣，跨硬碟用 rsync，或使用 `dup` 工具，然後讓 mergerfs 的政策去管理其餘部分？」[^mergerfs-issue847]

### 官方建議的整體架構

| 需求類型 | 官方／社群推薦工具 | 特性 |
|---|---|---|
| 排程式同位檢查 | **SnapRAID** | 官方文件首要推薦，支援混合容量硬碟、最多 6 層同位[^mergerfs-docs][^mergerfs-compare] |
| 即時式同位檢查 | **NonRAID** | 官方文件列為替代方案，Unraid 核心驅動分支[^mergerfs-compare] |
| 檔案層級複製 | **rsync／rclone**、**mergerfs.dup** | 維護者偏好的做法[^mergerfs-issue847][^mergerfs-tools] |
| 完整性＋快照 | **ZFS／Btrfs** 資料集混入 pool | 社群常見混合模式[^perfect-media-server][^ktz-zfs-mergerfs] |
| 版本化備份 | **Restic／Borg／Duplicacy／rsnapshot** | 社群用法，非即時同位[^mergerfs-compare] |
| 位元腐蝕防護 | **Scorch／PAR2／SnapRAID scrub** | 官方 how-to 文件[^mergerfs-howtos] |

---

## 一、SnapRAID（排程式同位檢查，最主流的搭配）

### 專案資訊

| 項目 | 內容 |
|---|---|
| 儲存庫 | `amadvance/snapraid`（GitHub） |
| 授權 | GPLv3[^mergerfs-compare] |
| 星數 | 約 2,608 ★（2026-12 查詢）[^snapraid-repo] |
| 最近推送 | 2026-12-10[^snapraid-repo] |
| 專案起源 | 約 2011 年開始[^mergerfs-compare] |

### 運作方式

SnapRAID 是一套**快照式同位工具**：它依排程（通常透過 cron 或 systemd timer 執行 `snapraid sync`）計算一組資料硬碟的同位資料，並寫入一至多顆專用同位硬碟，最多支援 6 層同位。每個資料硬碟各自保有完整且可獨立掛載的檔案系統，因此任一硬碟可單獨抽出、在另一台 Linux 上直接讀取。[^mergerfs-compare][^mergerfs-docs]

與 mergerfs 搭配時的典型流程為：先將每顆硬碟獨立格式化，掛載到固定路徑（如 `/mnt/disk1`），設定 `snapraid.conf`，執行初始 `snapraid sync`，再**只把資料硬碟（不含同位硬碟）**納入 mergerfs 的 branch 進行彙整。[^rhomelab][^datahoarder]

```mermaid
flowchart TB
  U["使用者 / 應用"] --> M["mergerfs 掛載點 /mnt/storage"]
  M --> D1["/mnt/disk1（ext4）"]
  M --> D2["/mnt/disk2（ext4）"]
  M --> D3["/mnt/disk3（ext4）"]
  S["snapraid sync（排程）"] -. 讀取 .-> D1
  S -. 讀取 .-> D2
  S -. 讀取 .-> D3
  S --> P["/mnt/parity1（同位檔）"]
  SC["snapraid scrub（排程）"] -. 比對校驗和 .-> D1
  F["snapraid fix -d d3（復原）"] -. 重建 .-> D3
```

### 關鍵特性與限制

- **非即時**：最後一次 `sync` 之後寫入的資料，在下次 sync 前不受保護。[^mergerfs-compare]
- **適合大型、靜態檔案**：影音媒體庫（Plex／Jellyfin）最佳；資料庫、VM 映像、下載中檔案應排除。[^mergerfs-compare]
- **每檔案完整落於單一硬碟**：mergerfs 不切割檔案，因此遺失單一硬碟只損失該硬碟上的檔案，可重建至替換硬碟。[^mergerfs-compare]
- **允許容量不一的硬碟**：唯一限制是同位硬碟容量須不小於最大的資料硬碟。[^mergerfs-compare]
- **位元腐蝕偵測**：`snapraid scrub` 會重讀檔案並與儲存的校驗和比對。[^mergerfs-compare]
- **復原限制**：`snapraid fix` 會還原檔案內容、名稱、時間戳、符號連結與硬連結，但**不會還原權限、擁有者與擴充屬性**。若未啟用 `snapshot` 選項，其他硬碟上自上次 sync 後被刪除或變更的檔案，可能使失效硬碟無法完整復原。[^mergerfs-compare]
- **注意**：SnapRAID 應指向**個別資料硬碟的掛載點**，而**不是** mergerfs 的彙整掛載點。[^mergerfs-compare]
- **記憶體需求**：約每 16 TB 資料需 1 GiB RAM。[^mergerfs-compare]

### 生態系管理工具

| 工具 | 用途 | 星數／狀態 |
|---|---|---|
| `amadvance/snapraid-daemon` | 官方 Web UI、排程、SMART 監控、REST API | 約 148 ★[^snapraid-daemon-repo] |
| `auanasgheps/snapraid-aio-script` | cron 式 sync／scrub 自動化腳本 | 約 372 ★，GPL-3.0[^snapraid-aio-repo] |
| `Chronial/snapraid-runner` | cron 式 sync／scrub 執行器 | 約 340 ★，MIT（最近推送 2024）[^snapraid-runner-repo] |
| OpenMediaVault 外掛 | mergerfs 與 SnapRAID 皆有 Web UI 外掛 | 見官方比較文件[^mergerfs-compare] |

---

## 二、NonRAID（即時式同位檢查的替代方案）

### 專案資訊

| 項目 | 內容 |
|---|---|
| 儲存庫 | `qvr/nonraid`（GitHub） |
| 授權 | GPLv2[^mergerfs-compare] |
| 星數 | 約 369 ★[^nonraid-repo] |
| 最近推送 | 2026-09-26[^nonraid-repo] |

### 運作方式

NonRAID 是 Unraid 開源核心驅動 `md_unraid` 的分支，以 DKMS 核心模組形式運作，可在商業 Unraid 之外提供 Unraid 風格的儲存陣列與同位保護。它將多個區塊裝置組成陣列，其中 1 至 2 顆作為同位硬碟，且**每次寫入都即時更新同位**。每顆資料硬碟仍保有各自獨立的檔案系統（可混用 XFS、Btrfs、ZFS）。[^mergerfs-compare][^mergerfs-docs]

### 關鍵特性與限制

- **即時同位**：寫入時同步更新同位，沒有 SnapRAID 的 sync 空窗期。[^mergerfs-compare]
- **寫入效能折衷**：每次寫入觸發讀取–修改–寫入循環，官方估計約為單碟速度的 1/3；可搭配 SSD 快取（如 `mergerfs-cache-mover`）改善。[^mergerfs-compare]
- **同位數量**：最多 2 顆同位硬碟，官方不計畫增加。[^mergerfs-compare]
- **平台限制**：需受支援的核心版本，測試於 Ubuntu、Debian、Arch、Proxmox VE。[^mergerfs-compare]
- **定位**：適合熟悉命令列、想要即時同位但不想付費使用 Unraid 的進階使用者。[^mergerfs-compare]
- **第三方 Web UI**：`domgregori/nonraid-webui` 為實驗性介面，星數極低（約 1 ★）[^nonraid-webui-repo]，採用前需評估成熟度。

---

## 三、Greyhole（Samba VFS 檔案層級複製）

### 專案資訊

| 項目 | 內容 |
|---|---|
| 儲存庫 | `gboudreau/Greyhole`（GitHub） |
| 授權 | GPLv3[^mergerfs-compare] |
| 星數 | 約 284 ★[^greyhole-repo] |
| 最近推送 | 2026-10-22[^greyhole-repo] |

### 運作方式與與 mergerfs 的關係

Greyhole 並非以同位為基礎，而是透過 **Samba 的 VFS 模組**攔截檔案操作，將每個檔案的多份副本分散到不同實體硬碟，提供**檔案層級複製**的冗餘。可依共享設定副本數量，且檔案為一般可讀格式，抽出硬碟後可直接讀取。[^mergerfs-compare]

官方比較文件描述其為：「一套可選配每共享冗餘的開源儲存彙整應用，透過 Samba VFS 攔截檔案操作並分散至多顆硬碟。」[^mergerfs-compare]

**重要定位澄清**：Greyhole 常被視為 mergerfs + SnapRAID 的**替代方案**，而非互補元件。社群中有使用者從 Greyhole **遷移**至 mergerfs + SnapRAID，原因是 Greyhole 維護活躍度較低，且對小型或頻繁變動檔案的處理表現不佳。[^reddit-greyhole]

---

## 四、檔案／目錄複製工具（rsync、rclone、mergerfs.dup）

除了同位方案，維護者偏好的冗餘方式是頻外的檔案複製。

### mergerfs-tools / `mergerfs.dup`

`mergerfs-tools` 是維護者提供的 Python 3 輔助腳本集合，內含 5 個工具，其中 `mergerfs.dup` 專門負責檔案層級冗餘。[^mergerfs-tools]

| 旗標 | 預設 | 說明 |
|---|---|---|
| `-c, --count=N` | `2` | 維持的副本數（跨 branch） |
| `-d, --dup=` | `newest` | 來源選擇策略：`newest`／`oldest`／`smallest`／`largest`／`mergerfs` |
| `-p, --prune` | 關閉 | 刪除超過 `--count` 的多餘副本 |
| `-e, --execute` | 關閉 | 實際執行（否則僅印出命令） |
| `-I, --include=` | — | fnmatch 包含樣式（可重複） |
| `-E, --exclude=` | — | fnmatch 排除樣式（可重複） |

運作邏輯：掃描各 branch → 依 `--dup` 策略挑選最佳副本 → 透過底層 `rsync` 複製到剩餘空間最多的硬碟 → 選擇性以 `--prune` 移除多餘副本。這提供檔案層級冗餘：單一硬碟失效時，同一檔案仍存在於其他 branch。[^mergerfs-tools]

```bash
mergerfs.dup -c 2 -d newest -p -e /pool/videos
```

`mergerfs-tools` 其餘工具：`mergerfs.ctl`（xattr 介面控制 branch）、`mergerfs.dedup`（找出並移除重複檔）、`mergerfs.balance`（在硬碟間重新平衡）、`mergerfs.consolidate`（將單一目錄內檔案集中到一顆硬碟）。採用 ISC 授權，約 500 ★。[^mergerfs-tools-repo]

### rsync 與 rclone

維護者在 Issue #847 中指出，使用 rsync 或 rclone 「像平常一樣複製資料」，能更容易捕捉錯誤，並完整掌控複製的時機與方式。[^mergerfs-issue847] 常見模式包括：在兩組獨立硬碟的 mergerfs pool 之間以 rsync 鏡像；由 pool 以 rsync 備份至遠端；以 rclone 進行雲端複製（rclone 的 `union` 功能即受 mergerfs 政策系統啟發）。[^mergerfs-compare][^mergerfs-issue847]

---

## 五、ZFS 與 Btrfs（完整性＋快照混合模式）

### ZFS 混合模式

社群常見做法是把需要完整性與快照的資料放在 ZFS 上，再**把 ZFS 資料集掛載點當作 mergerfs 的 branch 之一**，與其他 ext4／XFS 硬碟混合彙整。ZFS 自行處理校驗和、快照與複製（`zfs send`／`zfs receive`／syncoid），mergerfs 對其毫不知情，只負責彙整路徑。[^perfect-media-server][^ktz-zfs-mergerfs]

官方比較文件對 ZFS 的評價：「ZFS 是進階檔案系統，把儲存彙整、快照、資料完整性檢查與內建類 RAID 冗餘整合於一套件中」，並在「優於 mergerfs 之處」列出整合的資料完整性、快照、校驗和與內建冗餘。[^mergerfs-compare]

```mermaid
flowchart LR
  M["mergerfs /mnt/storage"] --> A["/mnt/disk1（ext4）"]
  M --> B["/mnt/disk2（ext4）"]
  M --> C["/mnt/tank/fuse（ZFS 資料集）"]
  C --> Z["ZFS：校驗和、快照（Sanoid）、<br/>複製（syncoid / zfs send）"]
  A -. SnapRAID 同位 .- P["/mnt/parity1"]
  B -. SnapRAID 同位 .- P
```

### Btrfs

Btrfs 見於維護者的 `backup-and-recovery-howtos` 儲存庫，內含設定、復原、位元腐蝕管理與維護指南。使用模式為：在各 branch 的底層檔案系統使用 Btrfs，並於各硬碟上直接進行排程快照（而非透過 mergerfs 掛載點）。需注意社群指出 Btrfs 的 RAID 5/6 並不穩定。[^mergerfs-howtos][^mergerfs-compare]

---

## 六、版本化備份工具（Restic／Borg／Duplicacy／rsnapshot）

這些去重複備份工具常被用來把 mergerfs pool 備份至本地或遠端儲存庫，提供**版本化**而非即時同位的保護，因此與 SnapRAID 互補而非取代。[^mergerfs-compare]

- **Borg**：Borg 的 FAQ 指出 mergerfs 在不同執行間可能回傳不一致的 inode 編號，導致 Borg 誤判檔案已變更，為已知注意事項。[^mergerfs-compare]
- **Restic**：可用於把 pool 備份至本地或遠端儲存庫。[^mergerfs-compare]
- **Duplicacy**：在社群討論中被提及為可跨 mergerfs pool 運作的免鎖去重備份工具。[^mergerfs-compare]
- **rsnapshot**：以硬連結與 rsync 建立快照式備份，社群討論中被推薦用於保留檔案變更歷史。[^reddit-redundancy]

此外，官方 `backup-and-recovery-howtos` 儲存庫中也包含 CrashPlan 的歷史教學（CrashPlan 為過去流行的異地備份方案）。[^mergerfs-howtos]

---

## 七、位元腐蝕（Bit Rot）防護工具

來自官方 `backup-and-recovery-howtos` 的「Managing Bit Rot」章節：[^mergerfs-howtos]

| 工具 | 說明 | 狀態 |
|---|---|---|
| **Scorch** | 維護者 trapexit 撰寫的校驗與位元腐蝕偵測工具 | 約 211 ★，ISC，最近推送 2023-02[^scorch-repo] |
| **SnapRAID** | scrubbing 以儲存的校驗和驗證檔案 | 約 2,608 ★[^snapraid-repo] |
| **PAR2** | 針對個別檔案的錯誤更正同位檔 | — |
| **Btrfs** | 底層原生校驗和 | — |
| **ZFS** | 原生校驗和與自我修復 | — |

---

## 綜合比較表

| 方案 | 類型 | 即時？ | 混合硬碟？ | 官方提及程度 |
|---|---|---|---|---|
| **SnapRAID** | 排程式同位 | 否 | 是 | 官方文件首要推薦[^mergerfs-docs] |
| **NonRAID** | 即時式同位 | 是 | 是 | 官方文件列為替代方案[^mergerfs-compare] |
| **Greyhole** | Samba VFS 檔案複製 | 近即時 | 是 | 官方比較文件列為替代整合方案[^mergerfs-compare] |
| **mergerfs.dup** | 檔案複製 | 否（手動／排程） | 是 | 官方 mergerfs-tools[^mergerfs-tools] |
| **rsync／rclone** | 檔案複製 | 否 | 是 | 維護者偏好做法[^mergerfs-issue847] |
| **ZFS** | 檔案系統＋快照＋內建冗餘 | 是 | 受限（vdev） | 社群混合模式[^perfect-media-server] |
| **Btrfs** | 檔案系統＋快照 | 是 | 有限 | 官方 how-to 文件[^mergerfs-howtos] |
| **Restic／Borg／Duplicacy／rsnapshot** | 版本化備份 | 否 | 是 | 社群用法[^mergerfs-compare] |
| **Scorch／PAR2** | 位元腐蝕防護 | 否 | 是 | 官方 how-to 文件[^mergerfs-howtos] |

---

## 來源批判性反思

1. **官方文件的權威性最高**：mergerfs 官方文件與專案比較頁對 SnapRAID 與 NonRAID 的推薦，來自專案維護者本身，可信度最高；這些頁面同時明確標示各方案的限制（如 SnapRAID 的非即時性、NonRAID 的寫入效能折衷），並非單純行銷。[^mergerfs-docs][^mergerfs-compare]
2. **社群教學的時效與偏誤**：`rhomelab`、`datahoarder`、`easyhtpc` 等教學偏向媒體伺服器（Plex／Jellyfin）情境，對資料庫或高頻變動檔案不適用，讀者須自行對照使用情境。[^rhomelab][^datahoarder]
3. **星數僅為參考**：星數反映關注度而非品質保證。NonRAID、Greyhole 星數較低但皆為活躍專案；`nonraid-webui` 僅約 1 ★，屬實驗性，不建議生產使用。[^nonraid-repo][^greyhole-repo][^nonraid-webui-repo]
4. **部分工具已停止更新**：`Chronial/snapraid-runner` 最近推送為 2024-05、`trapexit/scorch` 為 2023-02、`trapexit/backup-and-recovery-howtos` 為 2023-12，採用時須評估是否仍相容當前版本。[^snapraid-runner-repo][^scorch-repo][^howtos-repo]
5. **未找到項目已明確標示**：本報告未涵蓋任何無法查證的來源；所有數據均來自本次查詢所得之 GitHub API 與官方文件。
6. **授權相容性**：mergerfs 為 ISC 授權，SnapRAID 為 GPLv3，NonRAID 為 GPLv2，Greyhole 為 GPLv3。若需將上述工具整合進自有產品，須個別確認授權條款。[^mergerfs-compare]

---

## 結論

mergerfs 本身刻意不提供冗餘，其生態系的標準做法是「mergerfs 負責彙整，外部工具負責保護」。依使用情境可歸納為三條主線：

- **要排程式同位、混合容量硬碟、最大相容性** → **mergerfs + SnapRAID**（最主流，官方首要推薦）。
- **要即時同位、類 Unraid 體驗** → **mergerfs + NonRAID**（官方替代方案，寫入效能有折衷）。
- **要簡單檔案複製或版本化備份** → **rsync／rclone／mergerfs.dup／Restic／Borg**（維護者偏好做法）。
- **要資料完整性＋快照** → 將 **ZFS／Btrfs** 資料集混入 pool 的混合模式。

---

## 參考文獻

[^mergerfs-readme]: trapexit. (n.d.). *mergerfs* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/trapexit/mergerfs

[^mergerfs-docs]: trapexit. (n.d.). *mergerfs documentation*. Retrieved 2026-12-12, from https://trapexit.github.io/mergerfs/latest/

[^mergerfs-compare]: trapexit. (n.d.). *Project comparisons*. mergerfs documentation. Retrieved 2026-12-12, from https://trapexit.github.io/mergerfs/latest/project_comparisons/

[^mergerfs-issue847]: trapexit. (n.d.). *Redundancy* [Issue #847]. GitHub. Retrieved 2026-12-12, from https://github.com/trapexit/mergerfs/issues/847

[^mergerfs-tools]: trapexit. (n.d.). *mergerfs-tools* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/trapexit/mergerfs-tools

[^mergerfs-tools-repo]: trapexit. (n.d.). *mergerfs-tools* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/trapexit/mergerfs-tools

[^mergerfs-howtos]: trapexit. (n.d.). *backup-and-recovery-howtos* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/trapexit/backup-and-recovery-howtos

[^howtos-repo]: trapexit. (n.d.). *backup-and-recovery-howtos* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/trapexit/backup-and-recovery-howtos

[^snapraid-repo]: amadvance. (n.d.). *SnapRAID* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/amadvance/snapraid

[^snapraid-daemon-repo]: amadvance. (n.d.). *snapraid-daemon* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/amadvance/snapraid-daemon

[^snapraid-aio-repo]: auanasgheps. (n.d.). *snapraid-aio-script* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/auanasgheps/snapraid-aio-script

[^snapraid-runner-repo]: Chronial. (n.d.). *snapraid-runner* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/Chronial/snapraid-runner

[^nonraid-repo]: qvr. (n.d.). *NonRAID* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/qvr/nonraid

[^nonraid-webui-repo]: domgregori. (n.d.). *nonraid-webui* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/domgregori/nonraid-webui

[^greyhole-repo]: gboudreau. (n.d.). *Greyhole* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/gboudreau/Greyhole

[^scorch-repo]: trapexit. (n.d.). *scorch* [Repository metadata]. GitHub API. Retrieved 2026-12-12, from https://api.github.com/repos/trapexit/scorch

[^rhomelab]: rhomelab. (n.d.). *SnapRAID + mergerfs guide*. Retrieved 2026-12-12, from https://rhomelab.com/data-hoarding/snapraid-mergerfs-guide/

[^datahoarder]: datahoarder. (n.d.). *SnapRAID + mergerfs*. Retrieved 2026-12-12, from https://datahoarder.io/snapraid-mergerfs/

[^perfect-media-server]: Perfect Media Server. (n.d.). *Combine ZFS and others*. Retrieved 2026-12-12, from https://perfectmediaserver.com/05-advanced/combine-zfs-and-others/

[^ktz-zfs-mergerfs]: KTZ Systems. (n.d.). *Combining ZFS with other filesystems using mergerfs*. Retrieved 2026-12-12, from https://blog.ktz.me/combining-zfs-with-other-filesystems-using-mergerfs/

[^reddit-greyhole]: Reddit. (n.d.). *Greyhole with SnapRAID, some mergerfs questions too*. r/HomeServer. Retrieved 2026-12-12, from https://www.reddit.com/r/HomeServer/comments/fgvpiu/greyhole_with_snapraid_some_mergerfs_questions_too/

[^reddit-redundancy]: Reddit. (n.d.). *mergerfs but with redundancy, anyone?*. r/DataHoarder. Retrieved 2026-12-12, from https://www.reddit.com/r/DataHoarder/comments/14sa2v1/mergerfs_but_with_redundancy_anyone/
