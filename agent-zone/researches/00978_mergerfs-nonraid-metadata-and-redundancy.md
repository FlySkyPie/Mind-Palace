# mergerfs 與 NonRAID 的 metadata 與備援策略

本報告探討兩個常被搭配使用的 Linux 儲存工具：**mergerfs**（多磁碟聯合／池化）與 **NonRAID**（unRAID 風格的非條帶化同位陣列）。核心問題為：兩者是否存在中繼資料（metadata）？其備援（redundancy／保護）策略為何？報告為獨立文件，所有背景皆於此說明。

## 1. 背景與定位

- **mergerfs** 是一套 FUSE 檔案系統，將多個不同的檔案系統路徑（brances）「邏輯上合併」為單一掛載點。它操作的是「路徑」而非區塊裝置，扮演的是底層檔案系統的代理（proxy）[^mergerfs-repo][^mergerfs-docs]。
- **NonRAID** 是一套 Linux 核心驅動（DKMS 模組 `md_nonraid`），實作與 unRAID 相容的「非 RAID」同位陣列：支援 1 至 2 顆同位（parity）磁碟、混合容量資料碟、資料不條帶化（no striping），通常在其上以 mergerfs 疊出單一池[^nonraid-repo][^nonraid-manual]。

兩者角色分工：NonRAID 提供**同位備援**，mergerfs 提供**池化與命名整合**。下圖說明典型堆疊關係。

```mermaid
flowchart TB
    App["應用程式 / 使用者"] --> Pool["mergerfs 掛載點<br/>(單一池命名空間)"]
    Pool --> D1["資料碟 disk1<br/>(獨立檔案系統)"]
    Pool --> D2["資料碟 disk2<br/>(獨立檔案系統)"]
    Pool --> D3["資料碟 disk3<br/>(獨立檔案系統)"]
    D1 --> Par["NonRAID 同位計算"]
    D2 --> Par
    D3 --> Par
    Par --> P["同位碟 P (slot 0)<br/>XOR"]
    Par --> Q["同位碟 Q (slot 29)<br/>Reed-Solomon，選用"]
```

## 2. mergerfs 的 metadata 處理

### 2.1 無自身中繼資料

mergerfs **不寫入任何自身的中繼資料**到底層檔案系統。它沒有 superblock、沒有內部資料庫、沒有隱藏狀態檔、也沒有日誌（journal）。官方文件明確將其描述為**無狀態（stateless）的 FUSE 代理**，扮演「檔案系統反向代理」的角色，所有操作於呼叫當下即時解析[^mergerfs-docs]。

- 目錄列表：即時合併（merge）各 branch 的 `readdir` 結果並去重。
- 建立檔案：由某個 policy 即時選定 branch，**該選擇不被記錄**。
- 屬性讀取與檔案資料：直接代理轉發至底層檔案系統（可啟用 passthrough IO 以達接近原生效能）。

每顆磁碟上的資料都以原生檔案系統格式（ext4、Btrfs、XFS、NTFS 等）儲存，mergerfs 不加入任何表頭或資料庫項目[^mergerfs-docs]。

### 2.2 執行期介面（`.mergerfs` 偽檔案）

mergerfs 唯一近似「狀態」的介面，是掛載點根目錄下的偽檔案 `.mergerfs`。它**不是真實檔案**，不出現在 `readdir` 中，僅在 mergerfs 執行期間存在於記憶體，透過 xattr 工具存取[^mergerfs-runtime]：

```bash
getfattr -d /mountpoint/.mergerfs
setfattr -n user.mergerfs.branches -v '+</mnt/hdd/disk2=RO' /mountpoint/.mergerfs
```

其關鍵限制為：**執行期所做的任何變更都不會被持久化（NOT persisted）**[^mergerfs-runtime]。因此設定必須寫入 fstab、systemd unit 或 `.ini` 設定檔，而非依賴執行期修改。

### 2.3 設計取捨：為何不用資料庫

mergerfs 官方 FAQ 在討論「限制磁碟轉速（limit drive spinup）」時，直接說明它刻意**不採用**資料庫快取，理由是那將需要儲存所有底層檔案系統的 metadata、並持續同步更新，屬於「一次重大的改寫」，與現行設計根本不同[^mergerfs-spinup]。

### 2.4 遺失設定或移機的後果

由於無狀態且不在 branch 上寫入任何東西：

- **遺失 mergerfs 設定**：僅失去池化能力，底層各 branch 資料完全不受影響，重新以正確 branch 清單掛載即可。
- **將磁碟移到其他系統**：可直接以原生檔案系統掛載並存取資料，不依賴 mergerfs。
- 官方 FAQ 明確列出：mergerfs 可移除而不影響資料、檔案系統可移至其他池、池化期間亦可於帶外（out-of-band）直接使用[^mergerfs-usage]。

## 3. NonRAID 的 metadata 處理

### 3.1 單一外部 superblock 檔

NonRAID 將**整個陣列設定存於單一外部 superblock 檔**，預設路徑為 `/nonraid.dat`，位置**在陣列磁碟之外**，由核心驅動於模組載入時讀取[^nonraid-manual][^nonraid-repo]：

```bash
modprobe nonraid super=/nonraid.dat
```

此檔包含：陣列設定、哪個磁碟 ID 被指派到哪個 slot，以及各磁碟在最後一次 superblock 更新時的狀態[^nonraid-manual]。

### 3.2 無 per-disk superblock（與 mdadm 不同）

NonRAID **不**在個別成員磁碟上寫入任何 metadata 表頭。磁碟上只有標準 GPT 分割表與原始資料／同位區塊，沒有 mdadm 式的 per-disk superblock。這帶來三項後果：

- 磁碟可脫離陣列、以獨立檔案系統直接被讀取。
- 不會發生 mdadm 誤自動組裝錯誤磁碟的情形。
- 若外部 superblock 遺失，仍可用原始參數手動重新 import 重建陣列（但可能需重建同位，且啟動時缺碟情境仍需 superblock）[^nonraid-manual]。

### 3.3 superblock 結構與槽位配置

superblock 為 4096 位元組的二進位結構，含 magic（`0xb92b4efc`）、版本、校驗和、事件計數、clean/unclean 狀態、磁碟槽數，以及每個磁碟描述項（含 80 位元組磁碟識別字串，通常為型號加序號）[^nonraid-src]。槽位配置如下：

| Slot | 角色 |
|------|------|
| 0 | P（主同位，XOR） |
| 1–28 | 資料碟 disk1–disk28 |
| 29 | Q（次同位，雙同位時使用，Reed-Solomon） |

磁碟順序**完全由 superblock 中的 slot 編號決定**，與實體連接或核心裝置列舉順序無關；裝置名稱（如 `/dev/sda`）不被持久保存，僅保存磁碟 ID 字串，因此對 SATA 埠變動、外接盒更換具容忍度[^nonraid-manual][^nonraid-src]。

## 4. 備援策略

### 4.1 mergerfs：無備援

mergerfs 本身**不提供任何備援、同位、完整性檢查、快照或版本控制**。官方 FAQ 指出：若磁碟故障，mergerfs 無法還原其上的檔案，且明確將 mergerfs 定位為「檔案系統代理，而非 RAID，也不是底層檔案系統的替代品」；保護必須來自底層儲存或獨立工具，例如 SnapRAID 或 NonRAID[^mergerfs-downsides]。因此 mergerfs 的「備援」實際上是**委外**：由其下方的 NonRAID／硬體 RAID 或搭配的 SnapRAID 承擔。

### 4.2 NonRAID：同位備援與降級模式

NonRAID 承襲 unRAID 架構，提供 1 至 2 顆同位磁碟的備援[^nonraid-repo][^nonraid-manual]：

- **單同位（P）**：標準 XOR 同位，可重建任一顆磁碟故障，語意近似 RAID-4/5（專用同位碟、不條帶化）。
- **雙同位（P+Q）**：RAID-6 風格的 Reed-Solomon 加羅瓦體（Galois Field, GF(2^8)）運算，可容忍任兩顆同時故障。NonRAID 附帶獨立的 `nonraid6_pq` 模組（fork 自核心 `raid6_pq`），並含多種 SIMD 加速實作[^nonraid-src]。

**寫入策略**有兩種模式[^nonraid-manual]：

| 模式 | 行為 |
|------|------|
| 0 — Read-Modify-Write（預設） | 讀舊資料＋舊同位，算新同位後寫入；單碟寫入約三分之一速度。 |
| 1 — Reconstruct Write（turbo） | 讀取所有非目標碟重算同位；大寫入較快，但所有碟保持運轉。 |

**故障與復原流程**：

1. 資料碟故障時，slot 的狀態位被清除，狀態顯示為 `DISK_NP_MISSING` 或 `DISK_INVALID`，陣列以**降級模式**繼續運作，缺碟資料由剩餘資料碟與同位即時模擬（emulation）[^nonraid-manual]。
2. 換入新碟後以 `nmdctl replace SLOT` 指派，驅動執行重建（reconstruction），逐磁區由同位＋剩餘資料還原至新碟[^nonraid-manual]。
3. 同位碟故障時，陣列仍可存取資料但失去備援；換入新碟後以 `nmdctl check` 由資料碟重算同位[^nonraid-manual]。
4. 最多可容忍 2 顆缺碟（雙同位下）；超過則進入 `TOO_MANY_MISSING_DISKS` 錯誤狀態而拒絕啟動[^nonraid-manual]。
5. 非正常關機（unclean shutdown）後，systemd 服務會自動觸發修正性同位檢查[^nonraid-manual]。

```mermaid
flowchart LR
    Fail["資料碟故障"] --> Deg["降級模式<br/>缺碟資料由同位即時模擬"]
    Deg --> Replace["nmdctl replace SLOT<br/>換入新碟"]
    Replace --> Recon["重建：由同位＋剩餘資料<br/>逐磁區還原"]
    Recon --> Normal["回復正常模式"]
```

### 4.3 核心設計特性：災難後資料仍可讀

由於每顆資料碟擁有各自獨立的檔案系統，即使陣列未啟動，仍可直接讀取任一單碟的資料。若同時故障的磁碟數超過同位容忍上限，也只有故障碟上的資料遺失，其餘資料碟仍完整可讀——這是 unRAID 架構的明確設計目標[^nonraid-manual]。

## 5. 綜合比較

| 面向 | mergerfs | NonRAID |
|------|----------|---------|
| 自身 metadata | **無**，純無狀態代理 | **單一外部 superblock 檔**（預設 `/nonraid.dat`） |
| per-disk metadata | 無 | **無**（與 mdadm 每碟 superblock 不同） |
| 磁碟格式 | 原生檔案系統，無附加物 | 標準 GPT＋原始資料，無附加物 |
| 設定持久化 | 僅來自 fstab/systemd/ini，執行期變更不持久 | 存於外部 superblock 檔 |
| 備援能力 | **無**（委由其下層或 SnapRAID/NonRAID 承擔） | 單同位（XOR）／雙同位（P+Q），可降級運作與重建 |
| 磁碟可攜性 | 高（無依賴） | 高（單碟可直接讀取） |
| GitHub stars | 約 6.0k[^mergerfs-repo] | 約 370[^nonraid-repo] |

## 6. 批判性來源反思

- **mergerfs** 官方文件（trapexit.github.io）為權威一手來源，與其 GitHub 原始碼庫（6.0k stars，活躍維護、ISC 授權）一致；本報告引用之「無資料庫」「執行期不持久」「無備援」等陳述在文件與 FAQ 間互相佐證，可信度高。
- **NonRAID** 由 GitHub 使用者 qvr 維護，star 數約 370，屬相對小眾但主題明確的專案（unRAID 相容的開源實作本就稀少），故仍具報告價值。其 superblock 檔位置、per-disk metadata 缺失、P/Q 槽位與降級／重建行為，在本專案 README、`docs/manual-management.md`、`docs/nmdstat.5`、`docs/nmdcmd.8` 與核心原始碼（`md_unraid.h`、`md_unraid.c`）之間一致佐證。
- 需注意：mergerfs 與 NonRAID 皆為**無 per-disk metadata** 的設計，這既是其可攜性優勢（單碟可直讀），也是其風險（設定檔遺失時需人工重建陣列，且 NonRAID 遺失 `/nonraid.dat` 後可能需重建同位）。使用者應為 superblock 檔與 mergerfs 設定建立獨立備份。

## 參考文獻

[^mergerfs-repo]: trapexit. (n.d.). *mergerfs* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs

[^mergerfs-docs]: trapexit. (n.d.). *mergerfs documentation*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/

[^mergerfs-runtime]: trapexit. (n.d.). *Runtime interface*. In mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/runtime_interface/

[^mergerfs-spinup]: trapexit. (n.d.). *Limit drive spinup*. In mergerfs FAQ. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/limit_drive_spinup/

[^mergerfs-usage]: trapexit. (n.d.). *Usage and functionality*. In mergerfs FAQ. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/usage_and_functionality/

[^mergerfs-downsides]: trapexit. (n.d.). *Downsides*. In mergerfs FAQ. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/downsides/

[^nonraid-repo]: qvr. (n.d.). *nonraid* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid

[^nonraid-manual]: qvr. (n.d.). *Manual management*. In nonraid documentation. Retrieved 2026-12-11, from https://github.com/qvr/nonraid/blob/main/docs/manual-management.md

[^nonraid-src]: qvr. (n.d.). *md_unraid.h / md_unraid.c*. In nonraid source code. Retrieved 2026-12-11, from https://github.com/qvr/nonraid/blob/main/md_nonraid/6.18/md_unraid.h
