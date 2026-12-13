# Linux `/dev/disk/` 下的檔案是如何產生的？

## 摘要

在現代 Linux 系統上，`/dev/disk/` 目錄本身**不是真正的裝置節點 (device node)**，而是一組由使用者空間常駐程式 **`systemd-udevd`** 所建立的**持久化符號連結 (persistent symlinks)** 集合[^udev7]。真正的裝置節點（例如 `/dev/sda`、`/dev/nvme0n1`）是由**核心**在 `devtmpfs` 這個虛擬檔案系統上建立的[^devtmpfs][^lfs]。核心在建立節點後會發出 **uevent**；`systemd-udevd` 接收 uevent、套用 udev 規則，其中 `60-persistent-storage.rules` 這份規則檔負責依硬體序號、檔案系統 UUID、分割區 UUID、實體路徑等屬性，在 `/dev/disk/by-*` 下建立符號連結[^rules][^archwiki]。

本報告說明從開機、核心建立裝置節點、到 `systemd-udevd` 建立 `/dev/disk/` 各子目錄符號連結的完整鏈路，並逐一拆解 `by-id`、`by-uuid`、`by-label`、`by-path`、`by-partuuid`、`by-partlabel` 等目錄的產生機制與其持久性限制。

---

## 一、先釐清：`/dev/disk/` 裡的是符號連結，不是裝置節點

`/dev/disk/` 底下的每個項目都是一個指向真實裝置節點（例如 `../../sda2`）的符號連結。真正帶有主次裝置編號 (major/minor) 的區塊／字元裝置節點，是由核心維護的；`udev` **不能改變裝置節點的名稱，只能額外建立符號連結**[^udev7]：

> "The name of a device node cannot be changed by udev, only additional symlinks can be created."[^udev7]

因此 `/dev/disk/` 是核心與使用者空間分工下的產物：核心負責「節點」，udev 負責「穩定別名」。

---

## 二、核心端：`devtmpfs` 與裝置節點的誕生

### 2.1 `devtmpfs` 是什麼

`devtmpfs` 是核心維護的 tmpfs/ramfs 實例，在開機早期、任何驅動程式註冊裝置之前就被建立。每個向驅動核心請求裝置節點的驅動程式，都會在此檔案系統中新增一個節點；預設名稱取自裝置名稱、擁有者為 root、預設權限為 `0600`，子系統可覆寫預設值[^devtmpfs][^devtmpfs_src]：

> "During bootup, before any driver core device is registered, devtmpfs, a tmpfs-based filesystem is created. Every driver-core device which requests a device node, will add a node in this filesystem. By default, all devices are named after the name of the device, owned by root and have a default mode of 0600."[^devtmpfs_src]

核心的 Kconfig 說明亦指出，`devtmpfs` 會維護所有已註冊裝置的節點（含預設名稱與權限），使用者空間可以修改內容、新增符號連結、套用權限，而「通常 udev 就跑在其上，管理權限並加入有意義的符號連結」[^kconfig]：

> "...It provides a fully functional /dev directory, where usually udev runs on top, managing permissions and adding meaningful symlinks."[^kconfig]

### 2.2 節點建立的時序

Linux From Scratch 手冊對這個分工描述得很清楚[^lfs]：

> "Device files are created by the kernel in the devtmpfs file system. Any driver that wishes to register a device node will use the devtmpfs (via the driver core) to do it. When a devtmpfs instance is mounted on /dev, the device node will initially be exposed to userspace with a fixed name, permissions, and owner."[^lfs]

> "A short time later, the kernel will send a uevent to udevd. Based on the rules specified in the files within the /etc/udev/rules.d, /usr/lib/udev/rules.d, and /run/udev/rules.d directories, udevd will create additional symlinks to the device node, or change its permissions, owner, or group..."[^lfs]

也就是說，順序是：

```mermaid
flowchart LR
    A["核心掛載 devtmpfs<br/>於 /dev"] --> B["驅動註冊裝置<br/>核心建立節點<br/>(root:root, 0600)"]
    B --> C["核心發出 uevent"]
    C --> D["systemd-udevd 接收"]
    D --> E["套用 udev 規則"]
    E --> F["調整權限/擁有者"]
    E --> G["建立 /dev/disk/by-* 符號連結"]
    E --> H["載入核心模組等"]
```

---

## 三、使用者空間端：`systemd-udevd` 如何運作

### 3.1 `systemd-udevd` 的角色

`systemd-udevd` 是裝置事件管理常駐程式，直接監聽核心的 uevents。每當裝置被加入、移除或狀態改變，核心就送出事件，udev 便把「已設定的規則集」與裝置屬性比對，命中的規則可提供額外資訊存入 udev 資料庫，或用來建立有意義的符號連結名稱[^udev7]：

> "The udev daemon, systemd-udevd.service(8), receives device uevents directly from the kernel whenever a device is added or removed from the system, or it changes its state. When udev receives a device event, it matches its configured set of rules against various device attributes to identify the device. Rules that match may provide additional device information to be stored in the udev database or to be used to create meaningful symlink names."[^udev7]

`systemd-udevd` 本身可透過 `udev.conf(5)`、命令列選項、環境變數或核心命令列參數來設定，也可用 `udevadm control` 動態調整[^udevd8]。

### 3.2 冷插拔 (coldplug)：`systemd-udev-trigger.service`

開機時序存在一個空窗：核心在 `systemd-udevd` 尚未啟動前，可能就已為早期偵測到的裝置發出 uevent，這些事件會遺失。為彌補此缺口，systemd 安排了 `systemd-udev-trigger.service`（描述為 "Coldplug All udev Devices"），其 `ExecStart` 為[^trigger]：

```ini
ExecStart=-udevadm trigger --type=all --action=add --prioritized-subsystem=module,block,tpmrm,net,tty,input
```

`udevadm trigger` 會請核心為所有已存在的裝置**重新合成 (re-synthesize)** uevent[^udevadm]：

> "udevadm trigger — Request device events from the kernel. Primarily used to replay events at system coldplug time."[^udevadm]

systemd 主要開發者 Lennart Poettering 也解釋其用途[^issue]：

> "The systemd-udev-trigger.service just tells the kernel to please retrigger all devices again, i.e. synthesize new notifications for everything that already showed up, so that udev will run its rules for that too."[^issue]

`--prioritized-subsystem=module,block,tpmrm,net,tty,input` 讓關鍵子系統（核心模組、**區塊裝置**、網路等）優先被觸發[^trigger]。

### 3.3 靜態裝置節點

除了核心動態建立的節點，`systemd-tmpfiles` 會在 `systemd-udevd` 啟動前建立「靜態裝置節點」（tmpfiles.d 的 `c`/`b` 行類型，分別對應字元／區塊裝置）[^udev7][^tmpfiles]：

> "Static device node creation is performed by systemd-tmpfiles before systemd-udevd is started. The static nodes might not have a corresponding kernel device; they are used to trigger automatic kernel module loading when they are accessed."[^udev7]

---

## 四、關鍵規則檔：`60-persistent-storage.rules`

`/dev/disk/{by-id,by-uuid,by-label,by-path}` 這套命名方案源自 2004 年的 "Linux persistent device names" 構想，負責建立它們的規則檔即為 systemd 專案中的 `rules.d/60-persistent-storage.rules.in`（安裝後為 `/usr/lib/udev/rules.d/60-persistent-storage.rules`）[^rules]。其檔頭寫明：

```
# persistent storage links: /dev/disk/{by-id,by-uuid,by-label,by-path}
# scheme based on "Linux persistent device names", 2004, Hannes Reinecke <hare@suse.de>
```

此檔開頭會先用一連串守門條件縮小範圍：略過 remove 事件、略過指定旗標、只處理 `block|ubi` 子系統，且核心名稱需符合 `loop*|mmcblk*|nvme*|sd*|sr*|vd*|xvd*|...` 等樣式，並排除「跨越整顆磁碟的分割區」[^rules]：

```
ACTION=="remove", GOTO="persistent_storage_end"
ENV{UDEV_DISABLE_PERSISTENT_STORAGE_RULES_FLAG}=="1", GOTO="persistent_storage_end"
SUBSYSTEM!="block|ubi", GOTO="persistent_storage_end"
KERNEL!="loop*|mmcblk*[0-9]|...|nvme*|sd*|sr*|vd*|...", GOTO="persistent_storage_end"
# ignore partitions that span the entire disk
TEST=="whole_disk", GOTO="persistent_storage_end"
```

### 4.1 資料從哪裡來？三種探測機制

規則檔透過 `IMPORT` 這個鍵向裝置「問出」屬性。udev(7) 對 `IMPORT{type}` 的定義指出，`program` 會執行外部程式並匯入其環境變數格式的輸出，`builtin` 則使用內建程式[^udev7]：

> "program — Execute an external program specified as the assigned value and, if it returns successfully, import its output, which must be in environment key format."[^udev7]
> "builtin — Similar to program, but use one of the built-in programs rather than an external one."[^udev7]

用於 `/dev/disk/` 的三類探測如下[^rules][^archwiki][^fedora]：

| 機制 | 型式 | 作用 |
|---|---|---|
| `blkid` | 內建 (`IMPORT{builtin}`) | 探測檔案系統與分割表中介資料，設定 `ID_FS_UUID_ENC`、`ID_FS_LABEL_ENC`、`ID_PART_ENTRY_UUID`、`ID_PART_ENTRY_NAME` 等，驅動 by-uuid / by-label / by-partuuid / by-partlabel |
| `ata_id` / `scsi_id` | 外部程式 (`IMPORT{program}`) | 以 ATA IDENTIFY DEVICE 指令或 SCSI 查詢取得序號、型號、WWN 等，供 `ata-`、`scsi-` by-id 連結使用 |
| `path_id` | 內建 | 依 sysfs 裝置階層組出精簡實體路徑字串，設定 `ID_PATH`，驅動 by-path |

建立符號連結的動作則由 `SYMLINK+=` 完成。udev(7) 說明 `SYMLINK` 會「把此值加入要建立的符號連結清單」，且多個裝置若宣稱同一名稱，連結會指向 `link_priority` 最高者[^udev7]。相對於此，`ENV{key}` 用於比對與設定裝置屬性，`ATTRS{filename}` 則會沿裝置路徑向上搜尋符合屬性的裝置[^udev7]。

---

## 五、各子目錄逐一拆解

`/dev/disk/` 下的目錄是**動態建立與銷毀**的，只有在有裝置屬於該目錄時才會存在[^archwiki]。以下依規則檔內容說明各目錄。

### 5.1 by-uuid — 檔案系統 UUID

規則[^rules]：

```
# by-label/by-uuid links (filesystem metadata)
ENV{ID_FS_USAGE}=="filesystem|other|crypto", ENV{ID_FS_UUID_ENC}=="?*", SYMLINK+="disk/by-uuid/$env{ID_FS_UUID_ENC}"
```

UUID 由 `mkfs.*` 等檔案系統工具在格式化時產生，`blkid` 讀取後設定 `ID_FS_UUID_ENC`，只要檔案系統用途屬於 `filesystem|other|crypto`（含 LUKS 等），即建立符號連結[^rules][^archwiki]。

ArchWiki 提醒其優缺點[^archwiki]：

> "The advantage of using the UUID method is that it is much less likely that name collisions occur than with labels. The disadvantage is that UUIDs make long code lines hard to read... every time a volume is reformatted a new UUID is generated..."[^archwiki]

另外，FAT、exFAT、NTFS 不原生支援 UUID，但仍會以較短的 UID 列於 `/dev/disk/by-uuid/`[^archwiki]。

### 5.2 by-label — 檔案系統標籤

規則[^rules]：

```
ENV{ID_FS_USAGE}=="filesystem|other|crypto", ENV{ID_FS_LABEL_ENC}=="?*", SYMLINK+="disk/by-label/$env{ID_FS_LABEL_ENC}"
```

標籤由 `mkfs.*` 或 `e2label`、`btrfs filesystem label`、`fatlabel`、`swaplabel`、`ntfslabel` 等工具設定，`blkid` 讀取後設定 `ID_FS_LABEL_ENC`[^rules][^archwiki]。注意事項[^archwiki]：

> "Labels have to be unambiguous to prevent any possible conflicts."[^archwiki]
> "Beware that disk cloning creates two different disks with the same name."[^archwiki]

標籤長度上限約 16 字元；由於標籤是檔案系統屬性，不適合用來持久定址單一 RAID 裝置；使用 dm-crypt 加密容器時，容器鎖定/加密狀態下無法取得內部檔案系統標籤[^archwiki]。

### 5.3 by-id — 硬體序號與 WWN

`by-id` 是最複雜的一組，使用**硬體序號**而非檔案系統中介資料，因此重新格式化後仍存在。規則依裝置類型分多條，涵蓋 NVMe、virtio、ATA、SCSI、PMEM、FireWire、MMC、Memstick 與 WWN fallback[^rules]：

NVMe[^rules]：

```
ENV{ID_WWN}=="?*", SYMLINK+="disk/by-id/nvme-$env{ID_WWN}$env{.PART_SUFFIX}"
...
ENV{ID_MODEL}=="?*", ENV{ID_SERIAL_SHORT}=="?*", ENV{ID_NSID}=="?*", OPTIONS="string_escape=replace", \
  ENV{ID_SERIAL}="$env{ID_MODEL}_$env{ID_SERIAL_SHORT}_$env{ID_NSID}", SYMLINK+="disk/by-id/nvme-$env{ID_SERIAL}$env{.PART_SUFFIX}"
```

virtio-blk[^rules]：

```
KERNEL=="vd*", ATTRS{serial}=="?*", ENV{ID_SERIAL}="$attr{serial}", SYMLINK+="disk/by-id/virtio-$env{ID_SERIAL}$env{.PART_SUFFIX}"
```

ATA 使用 `ata_id` 外部程式取得屬性[^rules]：

```
KERNEL=="sd*[!0-9]|sr*", ENV{ID_SERIAL}!="?*", SUBSYSTEMS=="scsi", ATTRS{vendor}=="ATA", IMPORT{program}="ata_id --export $devnode"
```

SCSI 使用 `scsi_id`，並以 `ID_BUS` 決定前綴[^rules]：

```
KERNEL=="sd*[!0-9]|sr*", ENV{ID_SERIAL}!="?*", IMPORT{program}="scsi_id --export --allowlisted -d $devnode", ENV{ID_BUS}="scsi"
KERNEL=="sd*|sr*|cciss*", ENV{ID_SERIAL}=="?*", SYMLINK+="disk/by-id/$env{ID_BUS}-$env{ID_SERIAL}$env{.PART_SUFFIX}"
```

WWN fallback[^rules]：

```
# by-id (World Wide Name)
ENV{ID_WWN_WITH_EXTENSION}=="?*", SYMLINK+="disk/by-id/wwn-$env{ID_WWN_WITH_EXTENSION}$env{.PART_SUFFIX}"
```

常見前綴與來源整理[^archwiki][^fedora]：

| 前綴 | 建立方式 |
|---|---|
| `ata-` | `ata_id --export $devnode`（ATA IDENTIFY DEVICE，經 SG_IO / ATA Pass-Through，或退回 `HDIO_GET_IDENTITY` ioctl） |
| `scsi-` | `scsi_id` 查詢 SCSI 裝置，前綴取自 `ID_BUS` |
| `wwn-` | 來自 `ID_WWN_WITH_EXTENSION`；WWN 連結**完全持久**，不因子系統而改變 |
| `nvme-` | 讀 sysfs 的 `serial`、`model`、`wwid`、`nsid`（含 `nvme-eui.*` 形式） |
| `virtio-` | 讀 `vd*` 裝置的 sysfs `serial` |
| `mmc-`、`memstick-` | 讀 sysfs `name` 與 `serial` |
| `usb-` | 來自 `ID_USB_SERIAL`，為向後相容的 fallback |
| `pmem-` | 讀 `ATTRS{uuid}` |
| `ieee1394-` | 讀 `ATTRS{ieee1394_id}` |

持久性警語[^archwiki]：

> "by-id and by-path links can only be considered persistent for disks, not partitions. Partitions will be referenced by their number in the partition table and that can change if the partitions are reordered."[^archwiki]
> "The by-id will change when the device is plugged into a port of a hardware controller subject to another subsystem."[^archwiki]

注意：`loop-` 前綴**不存在**於 `by-id`，因為 `loop*` 在規則檔開頭即透過 `KERNEL!=` 條件處理（另有獨立的 `by-loop-inode`、`by-loop-ref`，見 5.7）[^rules]。

### 5.4 by-path — 依 sysfs 實體路徑

規則[^rules]：

```
# by-path
ENV{DEVTYPE}=="disk", DEVPATH!="*/virtual/*", IMPORT{builtin}="path_id"
ENV{DEVTYPE}=="disk", SUBSYSTEMS=="nvme-subsystem", IMPORT{builtin}="path_id"
...
KERNEL!="mmcblk[0-9]boot[0-9]", ENV{ID_PATH}=="?*", SYMLINK+="disk/by-path/$env{ID_PATH}$env{.PART_SUFFIX}"
KERNEL!="mmcblk[0-9]boot[0-9]", ENV{ID_PATH_ATA_COMPAT}=="?*", SYMLINK+="disk/by-path/$env{ID_PATH_ATA_COMPAT}$env{.PART_SUFFIX}"
KERNEL!="mmcblk[0-9]boot[0-9]", ENV{ID_PATH_WITH_USB_REVISION}=="?*", SYMLINK+="disk/by-path/$env{ID_PATH_WITH_USB_REVISION}$env{.PART_SUFFIX}"
```

內建 `path_id` 依 sysfs 裝置階層（PCI 匯流排、ATA 埠、SCSI target 等）組出如 `pci-0000:00:1f.2-ata-1` 的字串[^rules][^archwiki]。持久性缺點[^archwiki]：

> "The by-path will already change when the device is plugged into a different port of the controller."[^archwiki]
> "The /dev/disk/by-path/pci-* paths for NVMe devices may change if a PCIe device is added or removed from the system or if the system firmware does not enumerate them deterministically."[^archwiki]

### 5.5 by-partuuid — 分割區 UUID

規則[^rules]：

```
# by-partlabel/by-partuuid links (partition metadata)
ENV{ID_PART_ENTRY_UUID}=="?*", SYMLINK+="disk/by-partuuid/$env{ID_PART_ENTRY_UUID}"
```

GPT 分割區的 UUID 存在分割表項目中，由 `blkid` 讀取。值得一提：**MBR 不支援分割區 UUID**，但 Linux 與使用 libblkid 的軟體（如 udev）可為 MBR 產生**偽 PARTUUID**，格式為 `SSSSSSSS-PP`（補零的 MBR disk signature 加十六進位分割區編號）[^archwiki]：

> "MBR does not support partition UUIDs, but Linux and software using libblkid (e.g. udev) are capable of generating pseudo PARTUUIDs for MBR partitions."[^archwiki]
> "Unlike a regular PARTUUID of a GPT partition, MBR's pseudo PARTUUID can change if the partition number changes."[^archwiki]

### 5.6 by-partlabel — 分割區標籤（僅 GPT）

規則[^rules]：

```
ENV{ID_PART_ENTRY_SCHEME}=="gpt", ENV{ID_PART_ENTRY_NAME}=="?*", SYMLINK+="disk/by-partlabel/$env{ID_PART_ENTRY_NAME}"
```

此規則以 `ID_PART_ENTRY_SCHEME=="gpt"` 明確限定僅 GPT 適用。標籤存在 GPT 分割表項目中（與檔案系統標籤不同），由 `blkid` 讀取，可用 `gdisk`/`cgdisk` 修改[^rules][^archwiki]：

> "This method is very similar to the filesystem labels, except the partition labels do not get affected if the file system on the partition is changed."[^archwiki]

依規格，GPT 分割區標籤最長可達 72 字元[^archwiki]。

### 5.7 其他目錄：by-diskseq、by-loop-inode、by-loop-ref、by-designator

較新的 systemd 版本還建立了幾個附加目錄[^rules]：

```
# by-diskseq link (if an app is told to open a path like this, they may parse
# the diskseq number from the path, then issue BLKGETDISKSEQ to verify they really got
# the right device, to access specific disks in a race-free fashion)
ENV{DISKSEQ}=="?*", ENV{ID_IGNORE_DISKSEQ}!="1", SYMLINK+="disk/by-diskseq/$env{DISKSEQ}$env{.PART_SUFFIX}"
...
ENV{ID_LOOP_BACKING_DEVICE}!="", ENV{ID_LOOP_BACKING_INODE}!="", SYMLINK+="disk/by-loop-inode/$env{ID_LOOP_BACKING_DEVICE}-$env{ID_LOOP_BACKING_INODE}$env{.PART_SUFFIX}"
ENV{ID_LOOP_BACKING_FILENAME_ENC}!="", SYMLINK+="disk/by-loop-ref/$env{ID_LOOP_BACKING_FILENAME_ENC}$env{.PART_SUFFIX}"
```

- **by-diskseq**：提供無競態 (race-free) 的磁碟存取，應用程式可從路徑解析 diskseq 編號，再以 `BLKGETDISKSEQ` 驗證是否取到正確裝置[^rules]。
- **by-loop-inode / by-loop-ref**：讓迴路裝置 (loopback device) 可依其背後檔案（backing file）的 inode 編號或 `.lo_file_name` 自由字串被引用[^rules]。
- **by-designator / gpt-auto**：由 `90-image-dissect.rules` 提供，當符合 GPT 自動掛載條件時，建立 `root`、`home`、`esp`、`srv`、`var`、`swap` 等名稱（LUKS 分割區另有 `-luks` 後綴），並產生 `/dev/gpt-auto-root` 等連結[^archwiki]。

此外，規則檔後段會為每個分割區建立「路徑 + 分割區/檔案系統中介資料」的組合連結，如 `disk/by-path/$ID_PATH-part/by-partnum/%n`、`by-partuuid`、`by-uuid`、`by-label` 等[^rules]。

---

## 六、完整流程總覽

```mermaid
flowchart TD
    K1["核心：掛載 devtmpfs 於 /dev"] --> K2["驅動註冊區塊裝置<br/>核心建立 /dev/sda 等節點"]
    K2 --> K3["核心發出 uevent"]
    K3 --> U1["systemd-udevd 接收事件"]
    U1 --> U2["比對 /usr/lib/udev/rules.d/<br/>60-persistent-storage.rules"]
    U2 --> P1["IMPORT: ata_id / scsi_id<br/>(硬體序號、WWN)"]
    U2 --> P2["IMPORT{builtin}: path_id<br/>(實體路徑)"]
    U2 --> P3["IMPORT{builtin}: blkid<br/>(FS UUID/Label, PARTUUID/Label)"]
    P1 --> S["依 SYMLINK+= 建立連結"]
    P2 --> S
    P3 --> S
    S --> D1["/dev/disk/by-id/"]
    S --> D2["/dev/disk/by-uuid/"]
    S --> D3["/dev/disk/by-label/"]
    S --> D4["/dev/disk/by-path/"]
    S --> D5["/dev/disk/by-partuuid/"]
    S --> D6["/dev/disk/by-partlabel/"]
    S --> D7["/dev/disk/by-diskseq/ 等"]
```

開機時，`systemd-udev-trigger.service` 會以 `udevadm trigger` 為既有裝置補充 (coldplug) 事件，確保早期裝置也被規則處理[^trigger][^issue]。

---

## 七、如何自行檢視與追蹤

`udevadm` 是觀察這套機制的標準工具[^udevadm][^archwiki]：

- 列出某裝置的所有符號連結：

  ```bash
  udevadm info --query=symlink --name=/dev/sda
  ```

- 查詢裝置的全部屬性（可看出 `ID_SERIAL_SHORT`、`ID_FS_UUID`、`ID_FS_LABEL` 等，解釋哪些 by-* 連結會存在）：

  ```bash
  udevadm info --query=property --name=/dev/sdb
  ```

- 沿 sysfs 向上列出可用的比對屬性（撰寫規則時用）：

  ```bash
  udevadm info --attribute-walk --name=/dev/sda
  ```

- 模擬規則處理、預測會建立的連結：

  ```bash
  udevadm test /dev/nvme0n1p1 --json=pretty 2>/dev/null | jq .node.symlinks
  ```

- 即時監看核心與 udev 事件（含屬性）：

  ```bash
  udevadm monitor --property --subsystem-match=block
  ```

`udevadm info` 的 `-q/--query=TYPE` 支援 `name`、`symlink`、`path`、`property`、`all`[^udevadm]；`udevadm monitor` 則「監聽核心 uevents 與 udev 規則送出的事件並印出 devpath」，可用來分析事件時序[^udevadm]。

---

## 八、持久性比較與實務建議

| 目錄 | 依據 | 重新格式化後 | 換連接埠後 | 主要限制 |
|---|---|---|---|---|
| by-uuid | 檔案系統 UUID | **會變** | 不變 | 重新格式化即變動 |
| by-label | 檔案系統標籤 | 可能保留 | 不變 | 需唯一；複製磁碟會撞名 |
| by-id (序號) | 硬體序號 | 不變 | 可能變 | 跨控制器子系統可能改變 |
| by-id (wwn-) | World Wide Name | 不變 | **不變** | 最持久，但非所有裝置都有 |
| by-path | sysfs 實體路徑 | 不變 | **會變** | 換埠或 PCIe 增減即變動 |
| by-partuuid | 分割區 UUID | 不變 | 不變 | MBR 為偽 UUID，可能隨編號變 |
| by-partlabel | GPT 分割標籤 | 不變 | 不變 | 僅 GPT；需唯一 |

結論：由於 `/dev/disk/` 底下的連結會隨硬體、埠位、格式化與分割表變動，`fstab` 等設定應優先採用 `by-uuid`（碰撞機率低）或 `by-id`/`wwn-`（硬體層持久），避免依賴會被核心探索順序左右的 `/dev/sdX` 一般名稱[^archwiki][^udev7]。

---

## 九、來源可信度與反思

- **一手來源**：`60-persistent-storage.rules.in`、`udev(7)`、`systemd-udevd.service(8)`、`udevadm(8)`、核心 `devtmpfs.c`、`systemd-udev-trigger.service` 單元檔皆為專案／權威手冊原文，可信度最高。規則檔內容會隨 systemd 版本演進（例如 `by-diskseq`、`by-loop-*` 為較新加入），不同發行版或 eudev 分支可能略有差異[^rules][^eudev]。
- **二手來源**：ArchWiki 與 Linux From Scratch 屬社群維護文件，內容與一手來源高度吻合，適合作為理解性說明；但細節仍應以對應版本的規則檔與手冊為準。
- **版本時效**：本報告內容擷取自 2026-12-11 前可存取的 systemd main 分支與手冊；實際系統行為請以本機 `/usr/lib/udev/rules.d/60-persistent-storage.rules` 與 `udevadm` 實測為準。

---

## 參考文獻

[^udev7]: udev(7) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man7/udev.7.html

[^udevd8]: systemd-udevd.service(8) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/systemd-udevd.service.8.html

[^udevadm]: udevadm(8) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/udevadm.8.html

[^rules]: systemd. (n.d.). rules.d/60-persistent-storage.rules.in. Retrieved 2026-12-11, from https://github.com/systemd/systemd/blob/main/rules.d/60-persistent-storage.rules.in

[^archwiki]: ArchWiki. (n.d.). Persistent block device naming. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Persistent_block_device_naming

[^archwikiudev]: ArchWiki. (n.d.). Udev. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Udev

[^lfs]: Linux From Scratch. (n.d.). Device Node Creation (Chapter 9). Retrieved 2026-12-11, from https://www.linuxfromscratch.org/lfs/view/12.0/chapter09/udev.html

[^devtmpfs]: Linux From Scratch. (n.d.). Mounting and Populating /dev (Chapter 7). Retrieved 2026-12-11, from https://www.linuxfromscratch.org/lfs/view/12.0/chapter07/kernfs.html

[^devtmpfs_src]: Torvalds, L. (n.d.). linux/drivers/base/devtmpfs.c. Retrieved 2026-12-11, from https://github.com/torvalds/linux/blob/master/drivers/base/devtmpfs.c

[^kconfig]: Cateee. (n.d.). DEVTMPFS: Maintain a devtmpfs filesystem to mount at /dev. Retrieved 2026-12-11, from https://cateee.net/lkddb/web-lkddb/DEVTMPFS.html

[^trigger]: systemd. (n.d.). units/systemd-udev-trigger.service. Retrieved 2026-12-11, from https://github.com/systemd/systemd/blob/main/units/systemd-udev-trigger.service

[^issue]: Poettering, L. (2020, November 5). Comment on systemd issue #17373. Retrieved 2026-12-11, from https://github.com/systemd/systemd/issues/17373#issuecomment-711992464

[^tmpfiles]: systemd. (n.d.). systemd-tmpfiles(8) — Creates, deletes, and cleans up files and directories. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/latest/systemd-tmpfiles.html

[^fedora]: Fedora Documentation. (n.d.). Persistent identifiers for storage devices. Retrieved 2026-12-11, from https://docs.fedoraproject.org/en-US/quick-docs/persistent-identifiers-for-storage-devices/

[^eudev]: eudev project. (n.d.). rules/60-persistent-storage.rules. Retrieved 2026-12-11, from https://github.com/eudev-project/eudev/blob/master/rules/60-persistent-storage.rules
