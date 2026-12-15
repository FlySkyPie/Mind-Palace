# 有沒有像 NonRAID 一樣在核心空間（kernel space）處理「副本」的 FOSS 方案？

## 摘要

直接結論：**Linux 核心目前沒有任何「通用、可插拔、以檔案為單位」的複寫驅動**。核心內部的複寫機制全部落在**區塊層（block layer）**或**檔案系統內部（filesystem-integrated）**，而不是像 DRBD 之於區塊那樣、存在一個「之於檔案」的核心層[^gap]。

- **區塊層核心複寫**：md RAID1、dm-mirror、dm-raid、DRBD。它們複寫的是**原始區塊**，完全不懂檔案、目錄或檔案邊界；上層檔案系統看到的是單一裝置[^md][^dmmirror][^dmraid][^drbd]。
- **檔案系統內建複寫**：btrfs `raid1`、bcachefs `replicas`、ZFS mirror vdev。它們「懂檔案」，但複寫邏輯綁死在該檔案系統內，**不是**通用的核心模組[^btrfs][^bcachefs][^zfs]。
- **檔案層複寫**：幾乎全在使用者空間（GlusterFS、MooseFS、CephFS 的複寫邏輯、rsync/Syncthing 等）[^gluster][^ceph]。

換言之：**NonRAID 本身不是靠核心複寫檔案，而是核心（`md_nonraid`）做 parity、核心 md 做區塊層組裝**；若你要的是「核心空間處理副本」，真正對應的是上表的**區塊層**與**檔案系統內建**兩類，而非某個「核心檔案複寫模組」。

---

## 為什麼核心沒有「檔案層複寫」層？

核心的複寫能力來自明確的底層介面：區塊層有 `make_request_fn` 之類的請求函式掛鉤點，因此 DRBD、md、device-mapper 能攔截並複寫每個區塊。但 VFS 之上**沒有**一個通用的「檔案寫入複寫」介面，因為檔案層語意（metadata、目錄結構、rename、link 等）過於高階，難以在 VFS 之下用一個通用層一致處理[^gap]。

因此核心只提供兩種做法：

1. **在區塊層複寫**（透明、快，但失去年檔案粒度與逐檔可讀性）[^md][^drbd]；
2. **把複寫做進檔案系統本身**（懂檔案、可校驗自癒，但被綁在該 FS）[^btrfs][^bcachefs][^zfs]。

---

## 一、區塊層核心複寫（透明、即時、非檔案粒度）

| 方案 | 位置 | 授權 | 備註 |
|---|---|---|---|
| md RAID1（md 驅動 / mdadm） | 核心 MD 驅動 | GPL-2.0 | 歷史最久、最成熟；多顆碟鏡像成 `/dev/mdX`，其上可放任意 FS，零 parity[^md] |
| dm-mirror | device-mapper target（`CONFIG_DM_MIRROR`） | GPL-2.0 | 核心 2.6.8 起；**已被視為舊技術**，核心文件建議改用 dm-raid；主要供 LVM `pvmove` 等使用[^dmmirror] |
| dm-raid | device-mapper target（`CONFIG_DM_RAID`） | GPL-2.0 | **現行建議做法**，橋接 DM 與 MD，支援 RAID0/1/4/5/6/10；RAID1 即鏡像[^dmraid] |
| DRBD | 核心模組（跨節點） | GPL-2.0 | 網路區塊鏡像（最多 32 節點，同步／非同步）；2009 年進主線（2.6.33），DRBD 9 目前由 LINBIT 以樹外模組維護[^drbd] |

要點：這些**完全不懂檔案**。以 RAID1 為例，它鏡像的是每個區塊；單顆碟抽出後雖可救資料，但需要 RAID 工具或相容的檔案系統才能正確讀取，**沒有**「逐檔直接讀取」的便利[^md][^drbd]。

---

## 二、檔案系統內建複寫（核心內、懂檔案、但綁定 FS）

### btrfs `raid1`

btrfs 是核心主線（GPL-2.0）的寫時複製（CoW）檔案系統，內建 `raid1`/`raid1c3`/`raid1c4` 等 profile，對每個 chunk 保留 2／3／4 份並分散到不同裝置，且具校驗和與自癒能力。**不使用 parity**。但它是**在 btrfs 內部**運作，並非可套用到其他 FS 的通用複寫模組；且 `raid1` 為 chunk 層、不是整碟鏡像[^btrfs]。使用者空間工具 `btrfs-progs` 約 712 星[^btrfs-progs]。

### bcachefs `replicas`

bcachefs 是核心記憶體內的 CoW 多裝置檔案系統，以 `--replicas=N` 設定資料與 metadata 的完整副本數（2 顆碟 `replicas=2` 等同 RAID1；4 顆碟 `replicas=2` 等同 RAID10），並可分別設定 `data_replicas`／`metadata_replicas` 及其 `_required`（同步最低份數）。此外它**另有**選用的 erasure coding（Reed-Solomon，單／雙 parity，相當於 RAID5/6）[^bcachefs]。

維護狀態需留意：bcachefs 於 Linux 6.7（2024-01）進入主線，但 2025-06 Linus Torvalds 以開發流程衝突為由宣布將其移出，2025-09 於 Linux 6.18 移除約 11.7 萬行，**改以 DKMS 樹外模組維護**；2026 年推出 1.37（erasure coding 標為 stable）、1.38.x，並將程式碼轉為 Rust。主要 repo `koverstreet/bcachefs-tools` 約 253 星，舊封存 repo `koverstreet/bcachefs` 約 973 星[^bcachefs]。

### ZFS mirror vdev

OpenZFS 以 mirror vdev 在每顆碟保留完整副本，並有校驗和與自我修復；屬 record/block 層複寫，**零 parity**。但因其 CDDL 授權與 GPL-2.0 不相容，**不在 Linux 主線**，以可載入核心模組（DKMS）形式提供，`openzfs/zfs` 約 12,600 星[^zfs]。

比較：btrfs／bcachefs 在主線 GPL-2.0；ZFS 在樹外 CDDL。三者都是**檔案系統內建**、非通用模組[^btrfs][^bcachefs][^zfs]。

---

## 三、使用者空間的檔案層複寫（核心外，但以檔案為單位）

若需求是「逐檔、可選、跨不同檔案系統」，這些才是對應做法，但**都不在核心空間**：

| 專案 | 位置 | 授權 | 星數 | 複寫方式 |
|---|---|---|---|---|
| GlusterFS（AFR translator） | 使用者空間（FUSE） | GPL-2.0 / LGPL-3.0 | 5,300 | 檔案層同步複寫至多個 brick[^gluster] |
| CephFS | 核心客戶端 + 使用者空間 OSD | LGPL-2.1/3.0 | 17,300 | 複寫邏輯在 RADOS OSD（使用者空間），核心 `ceph.ko` 僅為客戶端[^ceph] |
| MooseFS | 使用者空間（FUSE） | GPL-2.0（社群版） | 2,000 | 以 chunk 為單位的檔案複寫[^moosefs] |
| LizardFS | 使用者空間（FUSE） | GPL-3.0 | 993 | chunk 複寫，另有可選 erasure coding[^lizardfs] |

注意：GlusterFS 曾有實驗性核心模組，但從未穩定；其複寫全在 FUSE 使用者空間[^gluster]。CephFS 的核心客戶端只是「客戶端」，真正的複寫在使用者空間的 OSD 進行[^ceph]。

---

## 四、最接近「核心空間檔案複寫」的新嘗試：Foxing（eBPF）

Foxing（前身 xfs-mirror）是目前最接近「在核心空間做檔案層複寫」的實驗性方案。它以 **eBPF 程式掛在 VFS 層核心鉤子**（`vfs_write_iter`、`security_inode_create`、`vfs_rename`、`notify_change` 等）攔截檔案事件，推入 33 MB 核心 ring buffer，再由使用者空間的 Rust 管線重排、過濾、重放（replay），達到近即時的持續鏡像；核心需求 Linux 6.12+[^foxing]。

- 元件：`fxcp`（智慧複製工具，支援 XFS/btrfs/ext4/F2FS，以及 NFS 4.2 目標）與 `foxingd`（eBPF 常駐鏡像守護行程）[^foxing]
- 授權：GPL-2.0-or-later[^foxing]
- 星數：Codeberg 上約 10 星（GitHub 鏡像 0 星）[^foxing]
- 狀態：**實驗性、尚未生產就緒**；目前 v0.8.1，作者自述「aspires to be production-grade」，在極端 rename 風暴等邊界情境仍有已知問題[^foxing]

重點：Foxing **只有事件擷取在核心（eBPF）**，實際資料搬移與複寫仍在使用者空間；因此嚴格來說仍非「核心處理副本」，但它是目前最接近的架構[^foxing]。

---

## 對照總表

| 方案 | 核心空間？ | 粒度 | 懂檔案？ | 授權 | 星數 | 適用 |
|---|---|---|---|---|---|---|
| md RAID1 | 是（核心 MD） | 區塊 | 否 | GPL-2.0 | 核心內建 | 單機透明鏡像[^md] |
| dm-mirror | 是（DM target） | 區塊 | 否 | GPL-2.0 | 核心內建 | 舊；建議改用 dm-raid[^dmmirror] |
| dm-raid | 是（DM target） | 區塊 | 否 | GPL-2.0 | 核心內建 | 現行 RAID1/5/6/10 做法[^dmraid] |
| DRBD | 是（核心模組） | 區塊 | 否 | GPL-2.0 | 732 | 跨節點區塊鏡像[^drbd] |
| btrfs `raid1` | 是（FS 內建） | chunk | 是 | GPL-2.0 | 712（progs） | 單機、要校驗自癒[^btrfs] |
| bcachefs `replicas` | 是（FS 內建，現為 DKMS） | extent | 是 | GPL-2.0 | 253 / 973 | 多裝置副本＋可選 EC[^bcachefs] |
| ZFS mirror | 是（樹外核心模組） | record/block | 是 | CDDL | 12,600 | 最完整、但樹外[^zfs] |
| GlusterFS | 否（FUSE） | 檔案 | 是 | GPL-2.0/LGPL-3.0 | 5,300 | 跨主機檔案複寫[^gluster] |
| CephFS | 部分（客戶端） | 物件 | 是 | LGPL-2.1/3.0 | 17,300 | 大規模物件複寫[^ceph] |
| Foxing | 部分（eBPF 事件） | 檔案 | 是 | GPL-2.0-or-later | ~10 | 實驗性核心輔助鏡像[^foxing] |

---

## 決策流程

```mermaid
flowchart TD
    A[要在核心空間處理副本] --> B{要 檔案粒度 還是 區塊粒度？}
    B -- 區塊粒度 --> C{單機 還是 跨節點？}
    C -- 單機 --> D[md RAID1 / dm-raid]
    C -- 跨節點 --> E[DRBD]
    B -- 檔案粒度 --> F{能接受綁定單一檔案系統？}
    F -- 可以 --> G[btrfs raid1 / bcachefs replicas / ZFS mirror]
    F -- 不行，要通用/跨 FS --> H[核心無此通用模組<br/>改走使用者空間 GlusterFS/CephFS]
    G --> I{要實驗性核心輔助？}
    I -- 是 --> J[Foxing eBPF]
```

---

## 結論

- **核心空間沒有「通用檔案複寫驅動」**。核心的複寫只有兩種：**區塊層**（md RAID1、dm-raid、dm-mirror、DRBD）與**檔案系統內建**（btrfs raid1、bcachefs replicas、ZFS mirror）[^gap][^md][^btrfs][^bcachefs][^zfs]。
- 若你要的是「像 NonRAID 那樣由核心處理容錯」，對應的其實是**區塊層 RAID1** 或**帶副本的檔案系統**；NonRAID 本身是核心做 parity、非核心做檔案副本，兩者定位不同[^md][^drbd]。
- **檔案級複寫幾乎都在使用者空間**（GlusterFS、CephFS、MooseFS）；唯一嘗試把部分邏輯推回核心的是實驗性的 **Foxing（eBPF）**，但尚未生產就緒[^gluster][^ceph][^foxing]。
- 實務建議：單機要透明即時鏡像用 **btrfs raid1**（主線、可校驗自癒）或 **ZFS mirror**（最完整、樹外）；跨節點用 **DRBD**；要逐檔、可選、跨 FS 則回到使用者空間方案[^btrfs][^zfs][^drbd][^gluster]。

---

[^gap]: 本節結論綜合自 Linux 核心文件與多方技術討論：核心區塊層提供 `make_request_fn` 等掛鉤點（見 DRBD、device-mapper、md 文件），而 VFS 層並無通用的檔案複寫介面。Kernel.org. (n.d.). *Device-mapper* and *MD* documentation. Retrieved 2026-12-11, from https://docs.kernel.org/admin-guide/device-mapper/index.html ; https://docs.kernel.org/admin-guide/md.html ; https://docs.kernel.org/admin-guide/blockdev/drbd/index.html
[^md]: md-raid-utilities. (n.d.). *mdadm*. GitHub. Retrieved 2026-12-11, from https://github.com/md-raid-utilities/mdadm ; Kernel.org. (n.d.). *MD*. Retrieved 2026-12-11, from https://docs.kernel.org/admin-guide/md.html
[^dmmirror]: Kernel.org. (n.d.). *Device-mapper*. Retrieved 2026-12-11, from https://docs.kernel.org/admin-guide/device-mapper/index.html ; LKDDb. (n.d.). *CONFIG_DM_MIRROR*. Retrieved 2026-12-11, from https://cateee.net/lkddb/web-lkddb/DM_MIRROR.html
[^dmraid]: Kernel.org. (n.d.). *dm-raid*. Retrieved 2026-12-11, from https://docs.kernel.org/admin-guide/device-mapper/dm-raid.html
[^drbd]: LINBIT. (n.d.). *DRBD - Distributed Replicated Block Device*. GitHub. Retrieved 2026-12-11, from https://github.com/LINBIT/drbd ; Kernel.org. (n.d.). *DRBD*. Retrieved 2026-12-11, from https://docs.kernel.org/admin-guide/blockdev/drbd/index.html
[^btrfs]: Btrfs project. (n.d.). *Volume management* and *mkfs.btrfs*. Retrieved 2026-12-11, from https://btrfs.readthedocs.io/en/latest/Volume-management.html ; https://btrfs.readthedocs.io/en/latest/mkfs.btrfs.html
[^btrfs-progs]: kdave. (n.d.). *btrfs-progs*. GitHub. Retrieved 2026-12-11, from https://github.com/kdave/btrfs-progs
[^bcachefs]: Overstreet, K. (n.d.). *bcachefs-tools*. GitHub. Retrieved 2026-12-11, from https://github.com/koverstreet/bcachefs-tools ; Overstreet, K. (n.d.). *bcachefs* (archived). GitHub. Retrieved 2026-12-11, from https://github.com/koverstreet/bcachefs ; Bcachefs. (n.d.). *Erasure Coding*. Retrieved 2026-12-11, from https://bcachefs.org/ErasureCoding/ ; ArchWiki. (n.d.). *Bcachefs*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Bcachefs
[^zfs]: OpenZFS. (n.d.). *OpenZFS*. GitHub. Retrieved 2026-12-11, from https://github.com/openzfs/zfs ; OpenZFS. (n.d.). *License*. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/License.html
[^gluster]: Gluster. (n.d.). *GlusterFS*. GitHub. Retrieved 2026-12-11, from https://github.com/gluster/glusterfs ; Gluster. (n.d.). *Automatic File Replication*. Retrieved 2026-12-11, from https://docs.gluster.org/en/main/Administrator-Guide/Automatic-File-Replication/
[^ceph]: Ceph. (n.d.). *Ceph*. GitHub. Retrieved 2026-12-11, from https://github.com/ceph/ceph ; Kernel.org. (n.d.). *Ceph*. Retrieved 2026-12-11, from https://www.kernel.org/doc/html/latest/filesystems/ceph.html
[^moosefs]: MooseFS. (n.d.). *MooseFS*. GitHub. Retrieved 2026-12-11, from https://github.com/moosefs/moosefs
[^lizardfs]: LizardFS. (n.d.). *LizardFS*. GitHub. Retrieved 2026-12-11, from https://github.com/lizardfs/lizardfs
[^foxing]: aenertia. (n.d.). *Foxing*. Codeberg. Retrieved 2026-12-11, from https://codeberg.org/aenertia/foxing ; fluid-notion-labs. (n.d.). *foxing* (mirror). GitHub. Retrieved 2026-12-11, from https://github.com/fluid-notion-labs/foxing
