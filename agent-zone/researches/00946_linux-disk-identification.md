# 在 Linux 中，該用哪個介面才能可靠地識別「同一顆硬碟」？

## 摘要

在 Linux 上要判斷「這顆硬碟是不是上次那顆」，關鍵是分清楚「**硬體身分**」與「**內容身分**」兩件事，並且知道哪一種識別碼在哪些情境下會失效。核心結論是：

- **識別「同一顆實體硬碟」最可靠的是 WWN / WWID**，也就是 `/dev/disk/by-id/` 底下 `wwn-0x...`（SATA/SAS/SCSI）與 `nvme-eui....`（NVMe）形式的連結。它由裝置韌體出廠指派、全球唯一，且不隨子系統、控制器、連接埠改變[^archwiki][^rhkb93943]。
- **其次可靠的是硬體序號**（`/dev/disk/by-id/ata-...`、`scsi-...`，以及 udev 屬性 `ID_SERIAL` / `ID_SERIAL_SHORT`）[^archwiki][^oracle]。
- **`/dev/sda`、`/dev/nvme0n1` 這類核心裝置名稱完全不可靠**，因為它們是依開機時的探索順序指派的[^archwiki][^openzfs]。
- **`/dev/disk/by-uuid/`、`by-label/` 識別的是「檔案系統內容」而非硬碟本身**，重新格式化就會改變[^archwiki]。
- **`/dev/disk/by-path/` 識別的是「接在哪個物理位置」**，換插槽、換控制器、增減 PCIe 裝置就可能改變，不能用來穩定識別硬碟[^archwiki][^systemd22692]。

---

## 一、問題的根源：為什麼不能只看 `/dev/sdX`

Linux 核心傳統上把區塊裝置命名為 `/dev/sda`、`/dev/sdb`、`/dev/nvme0n1` 等，這些名稱是依裝置被探索到的**順序**動態指派的。由於多個驅動程式平行列舉裝置，這個順序並非確定性的，因此名稱會在以下情況互換：重新開機、插拔硬碟、更換排線、更換控制器、增減裝置[^archwiki][^openzfs]。

Arch Wiki 對 by-path 的說明也點出同一個問題：裝置名稱與路徑會隨著拓樸改變而改變，「both are not suitable to achieve persistent naming tolerant to hardware changes」（兩者都不適合用來達成能容忍硬體變動的持久命名）[^archwiki]。因此，凡是需要「記住這顆硬碟」的場合（`/etc/fstab`、RAID、ZFS、multipath），都必須改用持久識別碼。

---

## 二、`/dev/disk/` 下的各種識別介面總覽

現代 Linux 由 udev（systemd 的一部分）透過規則檔 `60-persistent-storage.rules` 在 `/dev/disk/` 底下建立多組符號連結，預設提供 by-label、by-uuid、by-id、by-path 四種；GPT 磁碟另有 by-partlabel 與 by-partuuid[^archwiki][^systemd_rules]。

| 介面 | 依據 | 識別的是 | 重新格式化後 | 換插槽/控制器後 | 能否識別「同一顆硬碟」 |
|---|---|---|---|---|---|
| `/dev/sdX`、`/dev/nvmeXnY` | 核心探索順序 | 當下的裝置節點 | 不變 | 可能改變 | 否 |
| `by-path/` | sysfs 中最短的物理路徑 | 連接位置 | 不變 | 可能改變 | 否 |
| `by-uuid/` | 檔案系統 UUID | 檔案系統內容 | **改變** | 不變 | 否（識別內容） |
| `by-label/` | 檔案系統標籤 | 檔案系統內容 | **改變** | 不變 | 否（識別內容） |
| `by-partuuid/` | GPT 分割表 UUID | 分割表項目 | 不變 | 不變 | 部分（識別分割） |
| `by-partlabel/` | GPT 分割表名稱 | 分割表項目 | 不變 | 不變 | 部分（識別分割） |
| `by-id/ata-…`、`scsi-…` | 硬體序號 VPD 0x80 | 實體硬碟 | 不變 | 多數情況不變 | **是（次佳）** |
| `by-id/wwn-0x…`、`nvme-eui.…` | WWN / WWID，VPD 0x83 | 實體硬碟 | 不變 | **不變** | **是（最佳）** |
| `by-designator/`、`gpt-auto` | systemd 依角色指派 | 用途角色 | 不變 | 不變 | 否（識別角色） |

（表格內容依 Arch Wiki、systemd 規則檔與 Red Hat 文件整理[^archwiki][^systemd_rules][^rheldoc9]。）

---

## 三、核心概念：硬體身分 vs 內容身分

### 3.1 硬體序號（Serial Number）

硬碟出廠時會把序號燒進韌體。SCSI/SAS 裝置由 **VPD page 0x80**（Unit Serial Number，單元序號頁）提供；ATA/SATA 裝置由 **ATA IDENTIFY** 資料提供。udev 會把這些值放進屬性 `ID_SERIAL_SHORT`（原始序號）與複合的 `ID_SERIAL`（通常是廠牌、型號、序號的組合）[^oracle][^kernel_scsi_sysfs][^rhkb93943]。

在 sysfs 上，核心把序號放在 `/sys/block/<裝置>/device/serial`，而原始 VPD 位元組則在 `vpd_pg80`、`vpd_pg83` 等檔案中[^kernel_scsi_sysfs]。

用 udevadm 可以讀出：

```bash
udevadm info --query=property --name=/dev/sda | grep -E 'ID_SERIAL|ID_WWN'
# ID_SERIAL=3601666418e094990a94f6e388025315b
# ID_SERIAL_SHORT=601666418e094990a94f6e388025315b
# ID_WWN=0x601666418e094990
# ID_WWN_WITH_EXTENSION=0x601666418e094990a94f6e388025315b
```

`ID_SERIAL_SHORT` 就是印在硬碟貼紙上的那個序號，可以直接拿來核對[^oracle]。

### 3.2 WWN / WWID（World Wide Name / Identifier）

WWN 是儲存裝置的全球唯一識別碼，由廠商指派，SCSI/SAS 裝置透過 **VPD page 0x83**（Device Identification，裝置識別頁）提供。在 SCSI 標準中，「所有 SCSI 裝置都必須提供 WWID」，且它與存取該裝置的路徑無關[^rhkb93943]。

udev 會把 WWN 放進 `ID_WWN` 與 `ID_WWN_WITH_EXTENSION`，並在 `/dev/disk/by-id/` 產生 `wwn-0x...` 連結[^oracle][^systemd_rules]。Arch Wiki 明確指出：

> 與其他 by-id 連結不同，**WWN 是完全持久的，不會因為所使用的子系統而改變**[^archwiki]。

對 NVMe 裝置，等效的全球唯一識別碼是 **EUI-64**，產生 `nvme-eui.` 前綴的連結[^archwiki][^systemd_pr3136]。NVMe 也定義了 NGUID 與命名空間 UUID 等識別方式[^kernel_nvme]。

**Multipath 的黃金標準**：device-mapper multipath 正是用 WWID 來判斷多條路徑是否指向同一個儲存 LUN。Red Hat 文件寫道：「World Wide Identifier (WWID) 可用來可靠地識別裝置……保證對每個儲存裝置都唯一，且與存取該裝置所用的路徑無關」[^rhkb93943]。SUSE 文件也指出，一個 multipath map 的 WWID 永遠等於其路徑裝置的 WWID[^suse_multipath]。

---

## 四、結論：哪個介面最可靠？

```mermaid
flowchart TD
    A[需要記住同一顆硬碟] --> B{裝置有 WWN / WWID 嗎？}
    B -- 有 --> C["用 /dev/disk/by-id/wwn-0x... 或 nvme-eui...."]
    B -- 沒有 --> D{讀得到硬體序號嗎？}
    D -- 有且唯一 --> E["用 /dev/disk/by-id/ata-… 或 scsi-…"]
    D -- 沒有或重複 --> F{能用 by-path 嗎？}
    F -- 可以 --> G["用 /dev/disk/by-path/（臨時、環境固定時）"]
    F -- 不行 --> H[改用 UUID / PARTUUID 或自訂 udev 規則]
    C --> I[最可靠]
    E --> J[次可靠]
```

依可靠性排序：

1. **WWN / WWID**（`by-id/wwn-0x...`、`by-id/nvme-eui....`）：與子系統無關、全球唯一、出廠即固定，是識別實體硬碟的最佳選擇[^archwiki][^rhkb93943]。
2. **硬體序號**（`by-id/ata-…`、`by-id/scsi-…`）：韌體燒錄，通常持久，但一旦硬碟被換到不同協定的外接盒（例如 SATA 硬碟接上 USB），連結前綴可能從 `ata-` 變成 `scsi-` 或 `usb-`[^archwiki]。同樣地，`by-id` 在硬碟「換到另一個子系統的硬體控制器」時也可能改變[^archwiki]。
3. **`by-path`**：只在物理接線與控制器都不變時穩定，換插槽或增減 PCIe 裝置就可能失效[^archwiki][^systemd22692]。
4. **`by-uuid` / `by-label`**：識別的是資料內容，不是硬碟；重新格式化會變。它們適合 `/etc/fstab`（因為你通常在意的是「掛載這份資料」而非「掛載這顆硬碟」）[^archwiki][^openzfs]。
5. **`by-partuuid` / `by-partlabel`**：GPT 上的分割表層級識別，重新格式化仍保留，但重分割就會變[^archwiki]。

---

## 五、各種裝置類型的細節

### 5.1 ATA / SATA

原生 SATA 硬碟由 udev 呼叫 `ata_id --export` 讀取 ATA IDENTIFY 資料，產生 `ata-<型號>_<序號>` 連結[^systemd_rules][^kernel_scsi_sysfs]。這在硬碟維持原生 SATA 連接時很可靠。

### 5.2 SCSI / SAS

由 `scsi_id` 透過 SG_IO ioctl 送出 SCSI INQUIRY，讀取 VPD page 0x80（序號）與 0x83（WWN），產生 `scsi-...` 與 `wwn-0x...` 連結[^systemd_rules][^kernel_scsi_sysfs][^rhkb93943]。

### 5.3 NVMe

NVMe 驅動從 Identify Controller 資料結構讀出序號與型號，並從命名空間讀出 EUI-64 / NGUID / UUID[^kernel_nvme]。udev 會為一顆 NVMe 產生**多個** by-id 連結[^archwiki][^systemd_rules]：

- `nvme-eui.<hex>`：基於 EUI-64（WWN），最持久。
- `nvme-<型號>_<序號>`：**已過時（obsolete）**。Arch Wiki 明確警告：「NVMe 裝置不含命名空間識別碼（NSID）的 by-id 連結已過時」，應改用帶命名空間編號的形式[^archwiki]。
- `nvme-<型號>_<序號>_<NSID>`：含命名空間編號，例如 `_1` 代表第一個命名空間，是多命名空間裝置的正確形式[^archwiki][^systemd_rules]。

### 5.4 USB 外接（含 SATA-to-USB 橋接）

這是 `by-id` 最常失敗的地方。許多 USB-to-SATA 橋接晶片無法正確轉譯 ATA IDENTIFY 或 SCSI VPD 頁，導致：序號為空、序號為橋接晶片的（非硬碟的）序號、或所有同型號裝置回報同一組序號[^kernel_scsi_sysfs][^osso]。udev 的規則對不可移除的 USB 質量儲存裝置會嘗試 `ata_id`，失敗才退回 `usb_id`[^systemd_rules]。此時最好改用 WWN（若可得），否則以 `by-path` 搭配環境固定的實務做法因應。

### 5.5 虛擬機（VMware / KVM virtio）

- **VMware**：虛擬磁碟預設**不**提供 VPD 0x80/0x83，必須在 VMX 設定 `disk.EnableUUID = "TRUE"`，`scsi_id` 才會有輸出、才會有 WWN[^rhkb93943]。
- **KVM / virtio-blk**：只有當 hypervisor 有指定序號（libvirt XML 的 `<serial>`，或 QEMU 的 `serial=`）時，才會有 `virtio-<序號>` 連結；序號長度上限約 20 字元[^kernel_scsi_sysfs][^systemd_rules]。

### 5.6 硬體 RAID 控制器

部分 SAS RAID 控制器（LSI/Avago、Dell PERC 等）向作業系統呈現的是虛擬磁碟，不轉發個別實體硬碟的 VPD 頁，導致 `by-id` 可能為空，只剩 `by-path`[^harvester]。此時可考慮以自訂 udev 規則用序號合成一個「偽 WWN」，或直接依控制器邏輯磁碟編號管理[^harvester]。

### 5.7 當 `by-id` 不可靠時的變通做法

當外接盒偽造或重複序號、`by-id` 因而不可信時，社群歸納出幾種做法[^se679774][^superuser1663951][^unraid]：

1. **改用 GPT 分割標籤，把型號與真實序號寫進 `by-partlabel/`**：先以 `hdparm -I` 或 `smartctl -a` 讀出真實序號，建立分割後將分割命名為例如 `data-WD-WMC1S5694795`，再以 `/dev/disk/by-partlabel/` 引用。這可避開外接盒的錯誤序號，且分割標籤不受檔案系統重建影響[^se679774]。
2. **以 `by-path` 作為暫時替代**，但前提是接線與控制器固定不變[^archwiki]。
3. **優先選用支援 UASP 的外接盒**，或更換不會回報重複序號的控制器；這是根本解法[^unraid]。
4. **交叉核對多個來源**：比對 `wwn-*`、`ata-*` 連結與硬碟貼紙、`smartctl` 輸出，確認三者一致後再採用[^sf535397]。

---

## 六、實用指令：如何查詢與核對

```bash
# 1. 一次列出所有硬碟的序號、WWN、型號、傳輸介面
lsblk -d -o NAME,SERIAL,WWN,MODEL,TRAN,HCTL

# 2. 熱插拔後先讓 udev 處理完，避免讀到空值
sudo udevadm settle

# 3. 看 udev 對某裝置的全部屬性與連結
udevadm info --query=all --name=/dev/sda

# 4. 直接向裝置查詢（不需依賴 udev 資料庫）
sudo smartctl -i /dev/sda        # 看 Serial Number 與 LU WWN Device Id

# 5. 看 /dev/disk/ 底下實際產生的持久連結
ls -l /dev/disk/by-id/
```

`lsblk` 的說明文件指出，它「讀取 sysfs 與 udev 資料庫來蒐集資訊；若 udev 資料庫不可用，才嘗試直接從區塊裝置讀取 LABEL、UUID 與檔案系統型別」[^lsblk]。也就是說，`SERIAL` 與 `WWN` 這些欄位依賴 udev，剛插上硬碟時可能短暫為空，因此建議先執行 `udevadm settle`[^lsblk]。

若要驗證實體硬碟與軟體識別的對應，最保險的做法是**交叉核對**：把 `ID_SERIAL_SHORT`（或 `SERIAL` 欄）與硬碟貼紙上的序號比對[^oracle]；或使用 `smartctl -i` 讀取裝置自身回報的序號與 WWN。

---

## 七、邊界情況與陷阱

1. **`by-id` 可能為空**：裝置未提供序號也未提供 WWN 時，規則不會產生連結[^systemd_rules][^osso]。某些散裝 udev 規則集（例如缺少 `sg3-utils-udev`）也會導致序號型連結缺失，只留下 `scsi-` 與 `wwn-` 連結[^osso]。
2. **序號重複**：廉價 USB 外接盒或同批硬碟可能回報相同序號。udev 的 `SYMLINK+=` 是覆寫行為，最後處理的裝置會「贏得」該連結，且開機順序不確定，導致同一連結每次指向不同硬碟[^kernel_scsi_sysfs]。實測案例包括：JMicron 橋接晶片（USB ID `152d:0567`）讓外接盒內所有硬碟回報同一組 `ID_SERIAL_SHORT`，但 `hdparm -I` 卻能顯示各自不同的真實序號[^unraid]；也有兩個 NVMe 硬碟裝在同一個 USB-C 外接盒時，`by-id` 完全相同、僅 `ID_PATH` 不同，導致 ZFS 池重開機後遺失[^se679774]。
3. **序號被外接盒竄改**：部分橋接晶片會把序號反向輸出（例如真實序號 `12345688ACF4` 顯示為 `4FCA88654321`）或重複首字母（`SSamsung`），這是 SPC 標準解讀錯誤造成的韌體 bug[^superuser1663951][^se693355]。
4. **NVMe 缺 NSID 的舊連結已過時**，多命名空間裝置應使用含 `_<NSID>` 的形式或 `nvme-eui.`[^archwiki]。
5. **`by-path` 對 NVMe 特別不穩**：systemd 議題 #22692 中，使用者的 NVMe by-path 名稱在重開機後改變，Lennart Poettering 回覆指出是系統重新編號 PCI 匯流排，並建議「改用更好的識別碼，例如 `/dev/disk/by-id/nvme-eui*`」[^systemd22692]。
6. **`by-id` 連結可能在開機時缺席**：即使序號存在，virtio 磁碟的 `by-id` 連結仍可能延遲或未建立，需手動執行 `udevadm trigger` 才出現，開機早期讀取會落空[^sf635301]。
7. **`ID_SERIAL` 不等於純序號**：它是廠牌、型號、序號的組合字串，格式可能隨驅動或子系統而異[^oracle][^kernel_scsi_sysfs]。
8. **同一顆硬碟常同時有多個 by-id 連結**（`ata-`、`scsi-`、`wwn-` 各一），全部指向同一裝置；挑一個固定使用即可，但不宜在同一組設定中混用不同前綴，以免辨識困難[^sf535397]。

---

## 八、實務建議（依用途）

| 用途 | 建議介面 | 理由 |
|---|---|---|
| `/etc/fstab` 掛載資料 | `UUID=` 或 `PARTUUID=` | 在意的是資料/分割，非硬碟；跨硬體變動仍有效[^archwiki][^openzfs] |
| mdadm / ZFS 等軟體 RAID | `/dev/disk/by-id/wwn-0x...`（或 `nvme-eui.…`） | 必須穩定識別實體硬碟；OpenZFS 明確警告 `sdX` 只適合開發/測試池[^openzfs] |
| 多路徑（multipath）SAN | WWID（`/dev/disk/by-id/dm-uuid-mpath-<wwid>`） | multipath 以 WWID 彙整多條路徑，與路徑無關[^suse_multipath][^ubuntu_multipath] |
| 一般桌上型 SATA | `by-id/ata-…`（可行）或 `wwn-0x…`（最佳） | 序號通常持久；WWN 更佳[^archwiki] |
| NVMe | `nvme-eui.…` 或 `nvme-<型號>_<序號>_<NSID>` | EUI 最持久；含 NSID 才是非過時形式[^archwiki] |
| USB 開機碟 | `UUID` 或自訂標籤 | 外接盒的 `by-id` 常不穩[^kernel_scsi_sysfs] |
| VM（VMware/KVM） | VMware 需開啟 `disk.EnableUUID`，否則用 `by-path` | 虛擬磁碟預設無 VPD 頁[^rhkb93943][^kernel_scsi_sysfs] |

一句話總結：**要可靠識別「同一顆硬碟」，請用 `/dev/disk/by-id/` 底下的 WWN / WWID（`wwn-0x...`、`nvme-eui....`）；若不可得，退而用硬體序號（`ata-`、`scsi-`）；`/dev/sdX` 與 `by-path` 只在環境完全固定時才可接受；`by-uuid` 與 `by-label` 識別的是內容而非硬碟。**

---

## 參考文獻

[^archwiki]: ArchWiki. (n.d.). Persistent block device naming. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Persistent_block_device_naming

[^systemd_rules]: systemd project. (n.d.). 60-persistent-storage.rules.in [Source code]. Retrieved 2026-12-11, from https://github.com/systemd/systemd/blob/main/rules.d/60-persistent-storage.rules.in

[^systemd22692]: systemd project. (2022). NVMe by-path links are not persistent across reboots (Issue #22692). Retrieved 2026-12-11, from https://github.com/systemd/systemd/issues/22692

[^rhkb93943]: Red Hat. (n.d.). How to get the WWID of the disk within a RHEL guest on VMware. Retrieved 2026-12-11, from https://access.redhat.com/solutions/93943

[^rheldoc9]: Red Hat. (n.d.). Persistent naming attributes. In Managing storage devices (Red Hat Enterprise Linux 9). Retrieved 2026-12-11, from https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_storage_devices/persistent-naming-attributes_managing-storage-devices

[^openzfs]: OpenZFS. (n.d.). Selecting /dev/ names when creating a pool (Linux). In OpenZFS documentation FAQ. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/Project%20and%20Community/FAQ.html

[^suse_multipath]: SUSE. (n.d.). Managing multipath I/O. In SUSE Linux Enterprise Server documentation. Retrieved 2026-12-11, from https://documentation.suse.com/sles/15-SP7/html/SLES-all/cha-multipath.html

[^ubuntu_multipath]: Canonical. (n.d.). Introduction to device mapper multipathing. Retrieved 2026-12-11, from https://ubuntu.com/server/docs/explanation/intro-to/multipath/

[^kernel_scsi_sysfs]: The Linux Kernel. (n.d.). drivers/scsi/scsi_sysfs.c [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/drivers/scsi/scsi_sysfs.c

[^kernel_nvme]: The Linux Kernel. (n.d.). drivers/nvme/host/nvme.h [Source code]. Retrieved 2026-12-11, from https://github.com/torvalds/linux/blob/master/drivers/nvme/host/nvme.h

[^systemd_pr3136]: systemd project. (2016). Add NVMe WWN (eui) to by-id links (Pull Request #3136). Retrieved 2026-12-11, from https://github.com/systemd/systemd/pull/3136

[^oracle]: Oracle. (n.d.). View all information for a device. In Oracle Linux 9 documentation. Retrieved 2026-12-11, from https://docs.oracle.com/en/operating-systems/oracle-linux/9/udev/udev-QueryingUdevandSysfs_view_all_information_for_a_device.html

[^lsblk]: util-linux project. (n.d.). lsblk(8) — Linux manual page. Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/lsblk.8.html

[^osso]: Osso, J. (2021). Missing serial numbers in /dev/disk/by-id. Retrieved 2026-12-11, from https://www.osso.nl/blog/2021/missing-serial-scsi-disk-by-id/

[^harvester]: Harvester. (n.d.). Handle disks without WWNs. Retrieved 2026-12-11, from https://harvesterhci.io/kb/handle_disks_without_wwns/

[^unraid]: Unraid Community Forums. (2021). Fix for drive serials showing up as duplicates by certain controllers. Retrieved 2026-12-11, from https://forums.unraid.net/topic/101994-fix-for-drive-serials-showing-up-as-duplicates-by-certain-controllers-solution-included/

[^se679774]: Stack Exchange. (2021). ZFS - only one single disk/by-id for two nvme devices. Unix & Linux Stack Exchange. Retrieved 2026-12-11, from https://unix.stackexchange.com/questions/679774/zfs-only-one-single-disk-by-id-for-two-nvme-devices

[^se693355]: Stack Exchange. (2022). The two SSDs have the same name by-id. Unix & Linux Stack Exchange. Retrieved 2026-12-11, from https://unix.stackexchange.com/questions/693355/the-two-ssds-have-the-same-name-by-id

[^superuser1663951]: Stack Exchange. (2021). Disk drive serial number reversed in /dev/disk/by-id/scsi-*. Super User. Retrieved 2026-12-11, from https://superuser.com/questions/1663951/disk-drive-serial-number-reversed-in-dev-disk-by-id-scsi

[^sf635301]: Stack Exchange. (2015). Are /dev/disk/by-id symlinks unreliable? Server Fault. Retrieved 2026-12-11, from https://serverfault.com/questions/635301/are-dev-disk-by-id-symlinks-unreliable

[^sf535397]: Stack Exchange. (2014). scsi and ata entries for same hard drive under /dev/disk/by-id. Server Fault. Retrieved 2026-12-11, from https://serverfault.com/questions/535397/scsi-and-ata-entries-for-same-hard-drive-under-dev-disk-by-id
