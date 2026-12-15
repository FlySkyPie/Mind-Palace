# 不做奇偶校驗、也不做匯集：單純把檔案鏡像到多顆硬碟的 FOSS 方案

## 摘要

在自架儲存（尤其是混合大小硬碟的家用 NAS）領域，常見三種不同路線：把多顆硬碟**合併**成單一檢視但不做奇偶校驗（parity，如 mergerfs）、以奇偶校驗容錯（如 NonRAID、SnapRAID）、以及**不合併、不做 parity，只把每個檔案鏡像（複製）到多顆獨立硬碟**。本報告聚焦第三種：**不匯集、不校驗，僅保留多份完整檔案複本**。這種需求的關鍵字是「以檔案為單位的鏡像（file-level mirroring / RAID-1-by-file）」。

可分成兩大類：

- **檔案層（file-level）工具**：看得懂檔案語意，複製**整份檔案**；抽出的硬碟可直接讀取。代表：Greyhole（逐檔多複本）、Syncthing、Lsyncd、rsync、Unison、stephenh/mirror[^greyhole][^syncthing][^lsyncd][^rsync][^unison][^mirror]。
- **區塊層（block-level）鏡像**：在檔案系統之下複製每個區塊，上層檔案系統看到的是單一裝置；這其實就是軟體 RAID1 的概念。代表：mdraid RAID1、DRBD、ZFS mirror vdev、btrfs `raid1`/`dup`[^mdadm][^drbd][^zfs][^btrfs]。

若需求是「**不合併、不做 parity、但要有完整副本且可逐步讀取**」，**檔案層工具**最貼近；若在意效能與透明性，**區塊層 RAID1** 更快但失去「逐檔」的彈性[^mdadm][^drbd]。

---

## 問題釐清：三種完全不同的做法

| 做法 | 是否合併成單一檢視 | 用 parity？ | 每份檔案存幾份 | 抽出單碟可否直讀 |
|---|---|---|---|---|
| 匯集（如 mergerfs） | 是 | 否 | 1 份 | 可（整檔在單碟） |
| **鏡像（本報告主題）** | **否** | **否** | **N 份完整複本** | **可** |
| 容錯陣列（如 NonRAID／SnapRAID） | 是（通常再加 mergerfs） | 是 | 1 份 + parity | 可（整檔在單碟） |

本報告專注中間這一列：**不合併、不校驗，只保留多份完整檔案複本**[^greyhole][^syncthing]。

---

## 一、檔案層鏡像工具（重點）

### 1. Greyhole（最貼近「RAID-1 by file」的專門方案）

Greyhole 以 Samba VFS 模組攔截檔案操作，把多顆任意大小、任意介面的硬碟匯集起來，並**逐共用（per share）設定每個檔案要保留幾份複本**，每份複本存在不同實體硬碟上。複本是正常檔名的一般檔案，抽出的硬碟可直接在別處讀取。它**不使用 parity**，靠整檔複製，因此 N 份複本佔用 N 倍空間；且處理為**非同步（cron/daemon 驅動）**，寫入與複本產生之間有延遲[^greyhole]。

- 授權：GPL-3.0[^greyhole]
- 星數：284[^greyhole]
- 最新版本：0.15.30 / 0.15.30-1（2026-10-16 / 2026-10-22）[^greyhole]
- 維護狀態：低度維護、實質單一維護者，更新以 Samba 相容性為主[^greyhole]
- 注意：需搭配 Samba 與資料庫；對大量小檔或高變動負載較不利[^greyhole]

### 2. Syncthing（跨主機、即時、無中心）

持續運作的 P2P 檔案同步程式，透過檔案系統事件即時把變更同步到多個節點，傳輸加密，無需中央伺服器；支援多種版本保留策略。每份同步結果都是**一般檔案**[^syncthing]。

- 授權：MPL-2.0[^syncthing]
- 星數：約 91,700（本主題中星數最高）[^syncthing]
- 特性：即時（常駐 daemon）、跨主機、P2P[^syncthing]

### 3. Lsyncd（即時、單向目錄鏡像）

以 inotify/fsevents 監看本地目錄，彙整事件後呼叫 rsync 把變更同步到目標，屬**單向（來源 → 目標）**即時鏡像，以 Lua 設定[^lsyncd]。

- 授權：GPL-2.0[^lsyncd]
- 星數：約 6,100[^lsyncd]
- 特性：即時、事件驅動、單向[^lsyncd]

### 4. rsync（最基礎的排程鏡像）

經典增量傳輸工具，以 delta 演算法只傳差異，可遞迴鏡像整個目錄樹（`rsync -a src/ dest/`）。本身**非持續**，需以 cron 或 systemd timer 觸發；是許多上層工具（Lsyncd、rsnapshot）的底層[^rsync]。

- 授權：GPL-3.0[^rsync]
- 星數：約 5,400[^rsync]
- 特性：排程／隨選、單向或雙向皆可組合[^rsync]

### 5. Unison（雙向同步、衝突偵測）

雙向檔案同步器，會偵測並回報兩側衝突，使用類 rsync 壓縮協定，容忍中斷；可人工、可 cron，也能以 repeat 模式搭配檔案監看[^unison]。

- 授權：GPL-3.0[^unison]
- 星數：約 5,600[^unison]
- 特性：雙向、隨選／可重複[^unison]

### 6. stephenh/mirror（即時雙向、開發機情境）

以檔案系統事件（Linux inotify、watchman）驅動的即時雙向檔案同步，採整檔傳輸、自有協定，支援 hub-and-spoke 多機同步；偏向筆電＋桌機的開發工作流[^mirror]。

- 授權：Apache-2.0[^mirror]
- 星數：約 414[^mirror]
- 特性：即時、雙向、整檔[^mirror]

### 7. 其他檔案層工具（備份取向，非即時鏡像）

- **rsnapshot**：以 rsync 為底、用硬連結產生多世代快照的排程備份，GPL-2.0，約 3,700 星[^rsnapshot]。
- **rdiff-backup**：反向增量備份，最新一份即完整目錄樹，GPL-2.0，約 1,300 星[^rdiff]。
- **BorgBackup / restic**：去重、加密的備份存档格式，**不是**一般檔案複本（需還原），分別為 BSD-3-Clause／BSD-2-Clause，約 14,000／37,900 星[^borg][^restic]。若目標是「檔案直接可讀的鏡像」，這兩者不符需求。

---

## 二、區塊層鏡像工具（對照）

這些不是檔案層，而是鏡像整個區塊裝置；上層檔案系統看到單一裝置，**透明、即時、效能佳**，但抽出的單碟需靠 RAID 工具或相同 FS 才能讀取，失去「逐檔」彈性[^mdadm][^drbd][^zfs][^btrfs]。

| 工具 | 層級 | 授權 | 星數 | 即時？ | parity？ |
|---|---|---|---|---|---|
| mdraid RAID1（mdadm） | 核心 MD 區塊鏡像 | GPL-2.0 | 94 | 是（核心內） | 否[^mdadm] |
| DRBD | 核心區塊複寫（跨節點，最多 32 節點） | GPL-2.0 | 732 | 是（同步／非同步） | 否[^drbd] |
| ZFS mirror vdev | 檔案系統整併的 vdev 鏡像（含校驗和自癒） | CDDL | 12,600 | 是（核心內） | 否[^zfs] |
| btrfs `raid1`/`raid1c3`/`raid1c4` | 檔案系統內 chunk 鏡像 | GPL-2.0 | 核心內建 | 是 | 否[^btrfs] |
| btrfs `dup` | 同一裝置內兩份副本（僅防區塊損毀） | GPL-2.0 | 核心內建 | 是 | 否[^btrfs] |

補充：btrfs 的 `raid1` 是 **chunk 層**、並非整碟鏡像，且不論幾顆碟都只保留兩份（`raid1c3`/`raid1c4` 為三／四份）；`dup` 的兩份在同一裝置上，因此**不能**取代裝置層鏡像[^btrfs]。ZFS mirror 則以 vdev 為單位在每顆碟存完整副本並具自我修復能力[^zfs]。

---

## 三、分散式檔案系統（跨主機的檔案層複寫）

若鏡像目標是**跨多台主機**，而非單機多碟，可考慮分散式檔案系統：

| 專案 | 層級 | 授權 | 星數 | parity？ |
|---|---|---|---|---|
| GlusterFS（replicated volume，AFR） | 檔案層 | GPL-2.0 / LGPL-3.0 | 5,300 | 否（純複寫）[^gluster] |
| Ceph（replicated pool） | 物件層（RADOS 物件，複寫係數 2x/3x） | LGPL-2.1/3.0 | 17,300 | 否（複寫池）；erasure-coded 池才用 parity[^ceph] |
| MooseFS（goal 副本數） | 檔案層（64 KB chunk） | GPL-2.0 | 2,000 | 否[^moosefs] |
| LizardFS | 檔案層（chunk） | GPL-3.0 | 993 | 可選 erasure coding[^lizardfs] |
| SeaweedFS（volume 複寫） | 檔案／物件層 | Apache-2.0 | 36,600 | 否（EC 可選）[^seaweedfs] |

這些方案是**複寫**而非 parity，但複雜度高、適用於多主機／大規模情境，與單機「把檔案鏡像到幾顆碟」的簡單需求不同[^gluster][^ceph]。

---

## 決策流程

```mermaid
flowchart TD
    A[需求：不合併、不做 parity，只要檔案有多份複本] --> B{單機多碟 還是 跨主機？}
    B -- 單機多碟 --> C{要逐檔可讀 還是 透明高效？}
    C -- 逐檔可讀 --> D[Greyhole 逐共用複本<br/>或 rsync + cron / Lsyncd]
    C -- 透明高效 --> E[mdraid RAID1 / ZFS mirror / btrfs raid1]
    B -- 跨主機 --> F{即時 P2P 還是 分散式 FS？}
    F -- 即時 P2P --> G[Syncthing]
    F -- 分散式 FS --> H[GlusterFS / Ceph / MooseFS]
```

---

## 結論與建議

- **純單機、要逐檔可讀的多份複本**：**Greyhole** 是最貼近「RAID-1 by file」的專門方案（逐共用設定複本數、檔案為一般檔）[^greyhole]；不想引入 Samba 時，可用 **rsync + cron** 或 **Lsyncd** 自行組合[^rsync][^lsyncd]。
- **要即時、跨主機**：**Syncthing**（MPL-2.0，約 9.17 萬星，即時 P2P）為首選[^syncthing]。
- **要透明、高效、不在意逐檔**：直接用 **mdraid RAID1**、**ZFS mirror** 或 **btrfs `raid1`**，皆為零 parity 的鏡像[^mdadm][^zfs][^btrfs]。
- **備份取向（非即時鏡像）**：**BorgBackup / restic** 雖然熱門，但採用去重加密的存档格式、需還原，**不符「檔案直接可讀的鏡像」**需求[^borg][^restic]。
- 通則提醒：**鏡像不是備份**。多份複本只能防單一硬碟故障；誤刪、勒索軟體、站點災害等仍會同時波及所有複本，務必另做離線或異地備份[^greyhole][^syncthing]。

---

[^greyhole]: Boudreau, G. (n.d.). *Greyhole*. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole
[^syncthing]: Syncthing Foundation. (n.d.). *Syncthing*. GitHub. Retrieved 2026-12-11, from https://github.com/syncthing/syncthing
[^lsyncd]: lsyncd contributors. (n.d.). *Lsyncd - Live Syncing (Mirror) Daemon*. GitHub. Retrieved 2026-12-11, from https://github.com/lsyncd/lsyncd
[^rsync]: RsyncProject. (n.d.). *rsync*. GitHub. Retrieved 2026-12-11, from https://github.com/RsyncProject/rsync
[^unison]: Pierce, B. C. (n.d.). *Unison file synchronizer*. GitHub. Retrieved 2026-12-11, from https://github.com/bcpierce00/unison
[^mirror]: Hsiung, S. (n.d.). *mirror*. GitHub. Retrieved 2026-12-11, from https://github.com/stephenh/mirror
[^mdadm]: md-raid-utilities. (n.d.). *mdadm*. GitHub. Retrieved 2026-12-11, from https://github.com/md-raid-utilities/mdadm
[^drbd]: LINBIT. (n.d.). *DRBD - Distributed Replicated Block Device*. GitHub. Retrieved 2026-12-11, from https://github.com/LINBIT/drbd
[^zfs]: OpenZFS. (n.d.). *OpenZFS*. GitHub. Retrieved 2026-12-11, from https://github.com/openzfs/zfs
[^btrfs]: Btrfs project. (n.d.). *Volume management* and *mkfs.btrfs*. Btrfs documentation. Retrieved 2026-12-11, from https://btrfs.readthedocs.io/en/latest/Volume-management.html ; https://btrfs.readthedocs.io/en/latest/mkfs.btrfs.html
[^gluster]: Gluster. (n.d.). *GlusterFS*. GitHub. Retrieved 2026-12-11, from https://github.com/gluster/glusterfs
[^ceph]: Ceph. (n.d.). *Ceph*. GitHub. Retrieved 2026-12-11, from https://github.com/ceph/ceph
[^moosefs]: MooseFS. (n.d.). *MooseFS*. GitHub. Retrieved 2026-12-11, from https://github.com/moosefs/moosefs
[^lizardfs]: LizardFS. (n.d.). *LizardFS*. GitHub. Retrieved 2026-12-11, from https://github.com/lizardfs/lizardfs
[^seaweedfs]: SeaweedFS. (n.d.). *SeaweedFS*. GitHub. Retrieved 2026-12-11, from https://github.com/seaweedfs/seaweedfs
[^rsnapshot]: rsnapshot. (n.d.). *rsnapshot*. GitHub. Retrieved 2026-12-11, from https://github.com/rsnapshot/rsnapshot
[^rdiff]: rdiff-backup. (n.d.). *rdiff-backup*. GitHub. Retrieved 2026-12-11, from https://github.com/rdiff-backup/rdiff-backup
[^borg]: BorgBackup. (n.d.). *Borg*. GitHub. Retrieved 2026-12-11, from https://github.com/borgbackup/borg
[^restic]: restic. (n.d.). *restic*. GitHub. Retrieved 2026-12-11, from https://github.com/restic/restic
