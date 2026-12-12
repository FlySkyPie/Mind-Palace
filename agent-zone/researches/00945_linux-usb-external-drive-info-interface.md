# Linux 應用程式取得 USB 外接硬碟資訊：該選用哪個介面才可靠？

## 摘要

當一支 Linux 應用程式需要辨識、列舉或監控 USB 外接硬碟時，可用的介面從最底層的 `sysfs`、核心事件通道，一路到 `udev` 資料庫、`udisks2` 的 D-Bus 服務、`libblockdev` 函式庫，以及 `libusb` 等，選擇繁多且職責重疊。本文先拆解「取得硬碟資訊」實際上包含哪些子問題，再逐層分析各介面的職責、穩定性承諾與已知缺陷，最後給出依使用情境而定的選型建議。

核心結論如下：**沒有任何單一介面能可靠地回答全部問題**。可靠的作法是把需求拆成「事件通知」與「屬性查詢」兩類，分別選用對應介面——事件通知使用 udev 事件訂閱（建議新專案採用 `sd-device` 而非已進入維護模式的 `libudev`）；屬性查詢則在桌面情境使用 `udisks2`，在伺服器或容器情境直接讀取 `/sys` 與 udev 資料庫。此外，USB 外接硬碟的「序號」本身可能是橋接晶片偽造或重複的，這是所有高階介面都無法替應用程式解決的物理層問題。

---

## 一、問題拆解：所謂「取得硬碟資訊」其實是五個子問題

應用程式常見的需求可以拆解為以下五項，它們的可靠來源並不相同：

1. **熱插拔事件通知**：裝置插入、移除、狀態改變時要被即時喚醒，而不是輪詢。
2. **裝置身分識別**：廠牌、型號、序號、韌體版本，以及「這是 USB 介面接上的裝置」這件事。
3. **容量與拓樸**：容量大小、是磁碟還是分割區、位於哪個 USB 埠與匯流排路徑。
4. **檔案系統層資訊**：檔案系統類型、標籤、UUID、掛載點。
5. **底層診斷**：SMART 健康狀態、ATA 特性等需要繞過 USB 橋接晶片的資訊。

這五項分別落在 Linux 儲存堆疊的不同層，理解分層是選型的基礎。

---

## 二、儲存堆疊分層

```mermaid
flowchart TD
    A["實體 USB 外接硬碟<br/>(SATA/NVMe 碟 + USB 橋接晶片)"] --> B["USB 裝置描述元<br/>idVendor / idProduct / iSerial"]
    B --> C["核心 USB 子系統<br/>usb-storage (BOT) 或 uas 驅動"]
    C --> D["SCSI 層<br/>磁碟裝置 /dev/sdX<br/>SCSI INQUIRY 取得 VPD 序號"]
    D --> E["區塊層 /sys/block/sdX<br/>分割區 /dev/sdX1"]
    E --> F["檔案系統層<br/>blkid 探測 UUID / LABEL / TYPE"]
    D --> G["udev 資料庫<br/>by-id / by-uuid / by-path 符號連結"]
    F --> G
    G --> H["udisks2 (D-Bus 服務)<br/>物件模型聚合"]
    E --> I["sysfs 直接讀取"]
    H --> J["應用程式"]
    G --> J
    I --> J
    B --> K["libusb (使用者空間 USB 存取)<br/>繞過核心儲存堆疊"]
```

此圖可看出：`libusb` 走的是完全不同的路徑，它看到的是 USB 協定層的裝置，而不是核心建立出來的區塊裝置；這也是它不適合一般儲存列舉的根本原因[^libusb]。

---

## 三、候選介面逐一分析

### 3.1 sysfs（`/sys`）

`sysfs` 是核心把內部資料結構、屬性與連結關係匯出到使用者空間的虛擬檔案系統，USB 拓樸位於 `/sys/bus/usb/devices/`，區塊裝置位於 `/sys/block/`[^sysfs]。其可靠性來自它在核心文件中被明確定位為核心與使用者空間之間的 ABI：

> The sysfs directory structure and the attributes in each directory define an ABI between the kernel and user space. As for any ABI, it is important that this ABI is stable and properly documented.[^sysfs]

**職責**：提供原始的裝置拓樸與逐裝置屬性（USB 端的 `idVendor`、`idProduct`、`serial`；區塊端的 `size`、`capability`），且裝置路徑本身即編碼了完整拓樸，例如 `/sys/devices/pci0000:00/0000:00:14.0/usb1/1-1/1-1:1.0/host0/target0:0:0/0:0:0:0/block/sda` 就呈現了 PCI 匯流排 → USB 控制器 → 埠 → 裝置 → 介面 → SCSI → 區塊裝置的階層[^sysfs]。

**不負責**：事件通知（`sysfs` 只是靜態快照，要自行輪詢或改用 udev）、檔案系統中介資料（標籤、UUID、掛載點皆不存在於此）[^sysfs]。

### 3.2 udev / libudev / sd-device

udev 常駐程式（`systemd-udevd.service`）直接從核心接收裝置「uevent」，透過規則集比對裝置屬性後，把結果存入 udev 資料庫並向外發送給訂閱者[^udev]：

> All device information udev processes is stored in the udev database and sent out to possible event subscribers. Access to all stored data and the event sources is provided by the library libudev.[^udev]

**這是 Linux 上最可靠、最標準的熱插拔事件通道**。應用程式以 `udev_monitor_new_from_netlink()` 建立監聽器後，可用 `udev_monitor_filter_add_match_subsystem_devtype()` 在核心端過濾子系統與裝置型態；核心端過濾的效益在文件中被特別強調：

> This filter is efficiently executed inside the kernel, and libudev subscribers will usually not be woken up for devices which do not match.[^libudev-monitor]

同時，訂閱時應選擇 `"udev"` 事件源而非 `"kernel"` 事件源，因為核心原始事件發生在 udev 完成設定與建立裝置節點之前：

> Applications should usually not connect directly to the 'kernel' events, because the devices might not be usable at that time, before udev has configured them, and created device nodes.[^libudev-monitor]

**穩定性警訊**：`libudev` 本身已被官方標示為不建議新專案使用，其 man page 明言：

> This library is supported, but should not be used in new projects. Please see sd-device(3) for an equivalent replacement with a more modern API.[^libudev-api]

因此新專案應改用 `libsystemd` 中的 `sd-device`（標頭檔 `<systemd/sd-device.h>`）取代 `libudev` 的對應 API。`sd-device(3)` 的 man page 亦確認：

> This API is a replacement for libudev(3) and libudev.h.[^sd-device]

`sd-device` 的三個核心進入點與 `libudev` 一一對應[^sd-device]：

| `libudev`（舊） | `sd-device`（新） | 用途 |
|---|---|---|
| `udev_new()` + `udev_device_new_from_syspath()` | `sd_device_new_from_syspath()` | 由 sysfs 路徑建立裝置物件 |
| — | `sd_device_new_from_devnum()`、`sd_device_new_from_subsystem_sysname()`、`sd_device_new_from_device_id()`、`sd_device_new_from_ifname()`、`sd_device_new_from_devname()` | 由 devnum、子系統/系統名稱、device ID、介面名、裝置節點建立裝置物件 |
| `udev_enumerate_new()` | `sd_device_enumerator_new()`（自 systemd 240 起） | 建立列舉器，可依子系統、屬性、標籤、父裝置過濾 |
| `udev_monitor_new_from_netlink()` | `sd_device_monitor_new()` | 建立事件監聽器，接收 `sd_device` 物件 |

新舊 API 最顯著的差異在於：`libudev` 需要先建立 `struct udev *` 脈絡物件再傳入各函式，`sd-device` 則免除此步驟，直接呼叫 `sd_device_new_from_syspath(&dev, syspath)` 即可[^sd-device]。編譯時以 `pkg-config --cflags --libs libsystemd` 取得旗標[^sd-device]。舊的 `libudev` 函式實際上只是 `sd-device` 的薄包裝，仍受維護但屬相容層。

**診斷工具**：開發與除錯時，`udevadm info --query=property /dev/sdX` 可列出裝置的所有 udev 屬性，`udevadm info --attribute-walk` 可走訪 sysfs 父鏈以找出可於規則中使用的屬性，`udevadm monitor --kernel --property` 則即時印出核心與 udev 事件[^udevadm]。常見屬性的語意如下[^udevadm][^persistent]：

| 屬性 | 語意 |
|---|---|
| `ID_BUS` | 裝置所連接的匯流排，USB 裝置為 `usb` |
| `ID_VENDOR` / `ID_MODEL` | 廠牌與型號的可讀名稱 |
| `ID_SERIAL` | 完整序號識別，通常為 `VENDOR_MODEL_SERIAL` 形式，用於建立 `by-id` 連結 |
| `ID_SERIAL_SHORT` | 硬體實際回報的序號本體，不含廠牌型號前綴 |
| `ID_PATH` | 硬體拓樸中的實體位置路徑（如 `pci-0000:00:14.0-usb-0:3:1:0`），用於建立 `by-path` 連結 |
| `ID_FS_UUID` | 偵測到的檔案系統 UUID，用於建立 `by-uuid` 連結 |

**udev 規則的職責邊界（重要）**：udev 規則**不能**用來掛載檔案系統，也不能啟動常駐程式，這是因為 `systemd-udevd.service` 被施加了沙箱限制：

> Note that running programs that access the network or mount/unmount filesystems is not allowed inside of udev rules, due to the default sandbox that is enforced on systemd-udevd.service.[^udev]

> Starting daemons or other long-running processes is not allowed; the forked processes, detached or not, will be unconditionally killed after the event handling has finished.[^udev]

若要在裝置出現時執行長時間工作，正確作法是提供一個 systemd service unit，並由 udev 規則設定 `SYSTEMD_WANTS` 裝置屬性來拉起該 unit[^udev]。

### 3.3 udev 資料庫的 `by-id` / `by-uuid` / `by-path` 符號連結

udev 內建規則在 `/dev/disk/` 下建立持久符號連結，讓裝置不受核心動態命名（如 `/dev/sda` 會變動）影響[^persistent]：

| 目錄 | 命名依據 | 特性 |
|---|---|---|
| `/dev/disk/by-id/` | 硬體序號 / WWN | 與硬體綁定，但若橋接晶片序號重複則會碰撞 |
| `/dev/disk/by-uuid/` | 檔案系統 UUID | 碰撞機率最低，但與檔案系統綁定而非硬體 |
| `/dev/disk/by-path/` | sysfs 中最短的實體硬體路徑 | 換插槽即改變，但**保證在同一主機上唯一** |
| `/dev/disk/by-label/` | 使用者自訂標籤 | 同一系統內必須唯一 |

此表是後續「可靠性陷阱」一節的關鍵伏筆：`by-id` 看似最適合當作裝置識別碼，實際上在廉價 USB 橋接晶片上經常不可靠，而 `by-path` 反而是唯一性最強的一種[^persistent]。

### 3.4 udisks2（D-Bus 服務）

`udisks2` 是系統匯流排上的常駐服務（`udisksd`），服務名稱 `org.freedesktop.UDisks2`，它把核心的「USB 裝置 → SCSI → 區塊裝置 → 分割區 → 檔案系統」階層聚合為一致的物件模型[^udisks-api]。物件樹包含：

- `/org/freedesktop/UDisks2/drives/<id>`：`org.freedesktop.UDisks2.Drive`，代表實體磁碟機。
- `/org/freedesktop/UDisks2/block_devices/<id>`：`org.freedesktop.UDisks2.Block`，代表區塊裝置，可再掛上 `Filesystem`、`Partition`、`Encrypted` 等介面。
- `/org/freedesktop/UDisks2/Manager`：全域操作的單例物件。

**單次列舉**即可透過 `org.freedesktop.DBus.ObjectManager.GetManagedObjects()` 取得全部物件[^udisks-api]。

Drive 介面上與 USB 身分識別直接相關的屬性[^udisks-drive]：

| 屬性 | 型別 | 說明 |
|---|---|---|
| `Vendor` | `s` | 廠牌，可能為空字串 |
| `Model` | `s` | 型號 |
| `Serial` | `s` | 序號，可能為空字串 |
| `Revision` | `s` | 韌體版本 |
| `ConnectionBus` | `s` | 實體連接匯流排，USB 裝置為 `"usb"` |
| `Size` | `t` | 容量（位元組） |
| `Removable` | `b` | 是否可移除 |
| `SiblingId` | `s` | 同一實體裝置內多磁碟的群組識別（如多卡讀卡機） |

其中 `ConnectionBus` 的語意需要特別注意，官方文件明確區分了它與底層指令集：

> This is typically used to draw a USB or Firewire emblem on top of an icon in a user interface. Note that this property has nothing to do with the low-level command-set used (such as ATA-8) or what low-level connection bus (such as SATA, eSATA, PATA, SAS2 etc) is used.[^udisks-drive]

Block 介面則提供 `Device`、`Size`、`Drive`（指向對應 Drive 物件的物件路徑）、`IdUsage`、`IdType`、`IdLabel`、`IdUUID`、`Symlinks` 等屬性；`Filesystem` 介面再提供 `MountPoints` 與 `Mount()` / `Unmount()` 方法[^udisks-block][^udisks-fs]。Block 與 Drive 的關係是：多個區塊裝置可能指向同一個 Drive 物件——

> if /dev/sda and /dev/sdb are block devices for two paths to the same drive, there will be only one Drive object but two Block objects.[^udisks-drive]

**授權與相依性**：`udisksd` 與命令列工具為 GPLv2+，`libudisks2` 為 LGPLv2+；核心相依包含 `libblockdev`（≥ 3.6）、`glib`、`polkit`、`gudev`、`blkid`、`libmount`、`libsystemd`，並以 `udisks2.service` 由 D-Bus 活化啟動[^udisks-repo]。Debian/Ubuntu 的套件名為 `udisks2` 與 `libudisks2-0`，Fedora/RHEL 則另有 `udisks2-lvm2`、`udisks2-btrfs` 等模組化子套件[^udisks-repo]。

**最重要的風險：官方明確勸退第三方應用相依它**。`udisks(8)` 的 AUDIENCE 章節說明其目標對象是作業系統開發者（例如桌面外殼與磁碟管理工具），並直接寫道[^udisks-man]：

> It may not be an appropriate dependency for third party applications.

原因在於版本耦合風險：udisks 的 D-Bus API 只保證在同一主版本內穩定，若作業系統升級到 N.x 而應用程式只支援 (N-1).x，應用程式就會損壞，除非舊版被一併安裝；文件因而直言，若應用程式不希望把自己綁死在特定作業系統版本上，就不應該使用 udisks[^udisks-man]。此外，其存取控制預設綁定「作用中登入工作階段」的使用者（透過 polkit 與 logind/elogind），伺服器上沒有互動登入時需要額外覆寫政策[^udisks-man]。文件也對不想相依 udisks 的應用程式建議了替代方案：低階可用 `sysfs`、`libudev`、`/proc/self/mountinfo`、util-linux；桌面高階可用 `GVolumeMonitor`[^udisks-man]。

### 3.5 libblockdev

`libblockdev` 是一套支援 GObject introspection 的 C 函式庫，用於**操作**區塊裝置，採外掛式架構，各技術（分割表、檔案系統、加密、LVM、MD RAID、NVMe、SMART 等）分別實作於獨立外掛[^libblockdev]。它的職責是「對已被核心發現的區塊裝置進行建立、調整大小、刪除與檔案系統探測」；**它不負責裝置列舉，也不提供熱插拔事件通知**，更不涉及 USB 匯流排拓樸[^libblockdev]。換言之，`libblockdev` 是 udisks2 的實作基礎之一，而不是應用程式用來「取得硬碟清單」的介面。其外掛架構在功能缺失時的行為是安全的：缺少外掛時對應函式退化為僅輸出警告的 no-op，不會使應用程式崩潰[^libblockdev]。

### 3.6 libusb

`libusb` 提供跨平台的使用者空間 USB 存取，版本無關地支援 USB 1.0 至 4.0，且不需要特殊權限[^libusb]。然而它工作在 **USB 協定層**：對 `libusb` 而言，一支 USB 隨身碟只是一個 mass storage class 的通用 USB 裝置。要用它讀取儲存內容，等於必須在使用者空間自行實作整套 USB mass storage / UASP 與 SCSI 指令集，繞過核心的 `usb-storage` 與 `uas` 驅動——對一般儲存列舉而言不切實際[^libusb]。

它真正適合的場合是：需要讀取「USB 裝置描述元」（`idVendor`、`idProduct`、`iSerialNumber`、組態與介面描述元），或需要與非儲存類的 USB 硬體通訊時。也就是說，**當應用程式要的是 USB 描述元本身而非區塊裝置時，`libusb` 才是對的工具**[^libusb]。

### 3.7 util-linux lsblk

`lsblk` 是 util-linux 提供的命令列工具，其 man page 明確說明資料來源：

> The lsblk command reads the sysfs filesystem and udev db to gather information.[^lsblk]

它可輸出 `NAME`、`KNAME`、`MODEL`、`SERIAL`、`VENDOR`、`TRAN`（傳輸類型，USB 裝置為 `usb`）、`SIZE`、`TYPE`、`MOUNTPOINTS`、`FSTYPE`、`UUID`、`LABEL`、`RM`、`HOTPLUG` 等欄位[^lsblk]。程式化使用的重點：

- **務必顯式指定欄位**。man page 警告預設輸出可能變動：「The default output, as well as the default output from options like --fs and --topology, is subject to change. So whenever possible, you should avoid using default outputs in your scripts.」[^lsblk]
- 需要穩定輸出時應搭配 `--list` 與 `--output`，並可選用 `--json` 或 `--pairs` 取得機器可解析格式[^lsblk]。
- 其探測方法預設為 `file,udev,blkid`：先讀 udev 資料庫，失敗才以 `libblkid` 直接讀取裝置（後者需要 root）；若系統無 udev 支援則退回直接讀取[^lsblk]。

對「寫一支小工具快速取得資訊」的應用程式而言，呼叫 `lsblk --json` 並顯式指定欄位，是成本最低且相對穩定的做法；但它是行程外的外部相依，不適合需要事件驅動的常駐程式。

---

## 四、可靠性陷阱：為什麼「有介面」不等於「有正確答案」

即使選對了介面，USB 外接硬碟的資訊本身在物理層就可能不可靠。以下四項是所有高階介面都無法替應用程式解決的。

### 4.1 序號可能重複或由橋接晶片偽造

一支 USB 外接硬碟其實有**兩層序號**：

| udev 屬性 | 來源 | 特性 |
|---|---|---|
| `ID_USB_SERIAL` / `ID_USB_SERIAL_SHORT` | USB 裝置描述元的 `iSerialNumber`，由**橋接晶片韌體**設定 | 廉價晶片常留空或所有同型號共用同一值 |
| `ID_SERIAL` / `ID_SERIAL_SHORT` | 核心經 SCSI INQUIRY 取得的 Unit Serial Number（或 ATA Identify Device 序號），由橋接晶片以 SAT 轉譯 | 若橋接正確透傳，才是硬碟真正的序號 |

udev 的 `60-persistent-storage.rules` 使用 `ID_SERIAL`（SCSI 層）建立 `/dev/disk/by-id/usb-*` 連結；當橋接晶片不透傳硬碟序號時，`ID_SERIAL` 就會退化為橋接層序號，導致符號連結碰撞[^usb-serial]。

真實案例可見 udisks 專案 issue #490：兩個位於同一 USB 集線器上的 eMMC 裝置擁有**完全相同**的 Vendor ID、Product ID 與 USB 序號（`058F63666485`），使得 `by-id/usb-Multiple_Card_Reader_058F63666485-0:0` 同時指向兩台裝置，udisks 最終只建立了一個 Drive 物件；回報者因而指出 `/dev/disk/by-path/` 的符號連結「比 `/dev/disk/by-id` 更具唯一性保證」[^udisks-490]。另一例是 openmediavault issue #1683 中的 QNAP TR-002 多槽外接盒：兩顆硬碟共用同一個 USB `ID_USB_SERIAL_SHORT`（`51323341423030393130`），但 `ID_SERIAL_SHORT` 不同（`WW62NQRY` 與 `WD-WCC7K3LZ8T2U`），顯示橋接層只對「磁碟層序號」做了正確透傳；社群的最終解法是自訂 udev 規則，把 `ID_INSTANCE` 附加到序號以消歧[^omv-1683]。

**實務對策**：若需要硬體層級的持久識別，應優先使用 `/dev/disk/by-path/`（同一主機上保證唯一），或直接以檔案系統的 UUID/PARTUUID 掛載；`by-id` 只能當作「可讀性好但可能碰撞」的輔助資訊[^persistent][^usb-serial]。

### 4.2 透過 USB 讀 SMART / ATA 資訊的先天限制

USB 儲存走 SCSI over USB，而 SATA 硬碟說 ATA 指令，兩者之間需要橋接晶片的 **SAT（SCSI/ATA Translation）** 轉譯[^smartmontools-usb]：

> To access USB storage devices, the operating system sends SCSI commands through the USB transport to the device. If the USB device is actually a (S)ATA or NVMe drive in an USB enclosure, the firmware of its USB bridge chip translates these commands into the corresponding ATA or NVMe commands.[^smartmontools-usb]

問題在於許多廉價橋接晶片只實作 SAT 的子集：可能不處理 ATA pass-through 指令、可能攔截 SMART 子集並回傳自身偽造資料、也可能回報橋接晶片自身而非硬碟的資訊[^bigiron-smart]。因此在 USB 外接硬碟上執行 `smartctl` / `hdparm -I` 經常失敗或得到錯誤結果。

更棘手的是驅動模式差異。Linux 對 USB 儲存有兩套驅動：`usb-storage`（BOT，無指令佇列）與 `uas`（USB Attached SCSI，支援指令佇列、速度較快）。部分 USB-SATA 橋接晶片在 UAS 模式下無法正確透傳 SAT 指令，核心因而自動為這些晶片啟用 `NO_ATA_1X` 旗標、關閉 SAT passthrough：

> The problem is that certain USB-SATA-bridge chipsets do not properly pass SAT commands on to the SATA device when running in UAS mode, and to work around this problem Linux automatically enables the NO_ATA_1X flag for those chipsets. This turns off SAT passthrough ... which in turn means that smartmontools is prevented from communicating with the device.[^smartmontools-uas]

核心針對已知問題裝置提供了三種 quirk 旗標：`IGNORE_UAS`（`u`，強制改用 `usb-storage`）、`NO_ATA_1X`（`t`，停用 ATA pass-through）、`NO_REPORT_OPCODES`（`o`，避免核心探測支援的 opcode）[^smartmontools-uas]。實務上可以 `/etc/modprobe.d/usb-storage-quirks.conf` 撰寫 `options usb-storage quirks=VID:PID:u`，或於核心開機參數使用 `usb-storage.quirks=VID:PID:o` 套用[^bigiron-smart]。有一份針對 Seagate OneTouch USB 硬碟的深入分析更指出，SAT 失敗的真正元凶未必是橋接晶片，而是核心自身的 `REPORT SUPPORTED OPERATION CODES`（SCSI MAINTENANCE IN / 0xA3）探測——橋接晶片對該探測的回應讓核心誤判 A1/85 pass-through 不受支援，因而以 INVALID FIELD IN CDB 短路指令；套用 `o` quirk 後，SAT pass-through 即可在保留快速 `uas` 驅動的前提下恢復正常[^seagate-gist]。

**重點**：應用程式若需要底層硬碟健康資訊，USB 只是「初步判斷」的管道，真正可信的診斷必須把硬碟接上原生 SATA[^bigiron-smart]。

### 4.3 udisks2 的版本耦合與伺服器適用性

如 3.4 節所述，udisks2 的 D-Bus API 只保證主版本內穩定，且官方明確表示它未必適合作為第三方應用程式的相依[^udisks-man]。在伺服器或容器情境中，udisks2 相依 udev、polkit 與 logind/elogind，且其掛載行為（掛載於 `/run/media/$USER/`）是為桌面熱插拔設計的；若應用程式只需要列舉裝置並讀取身分資訊，直接使用 udev/sysfs 或 `lsblk --json` 反而更輕量[^udisks-man]。

### 4.4 事件通知與屬性查詢的時序問題

由於「udev 事件源」是在 udev 完成規則處理、節點建立**之後**才送出，訂閱它通常能拿到完整屬性；反之，若直接訂閱核心事件源，應用程式可能在裝置尚未可用的狀態下就被喚醒[^libudev-monitor]。此外，若應用程式在啟動時先做一次列舉、再開始訂閱事件，兩者之間存在競態窗口，可能漏掉剛好在此期間插入的裝置——正確做法是先訂閱事件再列舉一次，或使用 `udevadm settle` 同步[^lsblk]。

---

## 五、建議選型

### 5.1 依需求對應介面

| 需求 | 建議介面 | 理由 |
|---|---|---|
| 熱插拔事件通知（常駐程式） | `sd-device` 事件監聽（新專案）／`libudev` 監聽（既有程式） | 核心直送的標準事件通道，可在核心端過濾[^libudev-monitor][^libudev-api] |
| 廠牌、型號、序號 | udev 資料庫的 `ID_VENDOR`、`ID_MODEL`、`ID_SERIAL`，或 udisks2 Drive 介面 | 兩者皆源自核心填寫的裝置描述元[^udev][^udisks-drive] |
| 容量 | `/sys/block/<dev>/size`（× 512）或 udisks2 `Block.Size` | 直接、無需額外探測[^sysfs][^udisks-block] |
| 檔案系統類型、標籤、UUID | udisks2 `Block.IdType` / `IdLabel` / `IdUUID`，或 `libblkid` | udisks2 內部即使用 blkid[^udisks-block] |
| 掛載點 | udisks2 `Filesystem.MountPoints`，或讀取 `/proc/self/mountinfo` | udisks2 整合掛載管理；proc 檔案則免相依[^udisks-fs][^udisks-man] |
| USB 匯流排拓樸 | 走訪 udev/sysfs 的裝置父鏈，或讀取 `DEVPATH` | 拓樸資訊只存在於核心裝置樹[^sysfs] |
| 持久裝置識別（避免碰撞） | `/dev/disk/by-path/` 或檔案系統 UUID/PARTUUID | `by-id` 在廉價橋接晶片上可能重複[^persistent][^usb-serial] |
| 快速撰寫小工具 | `lsblk --json --list --output <欄位>` | 直接彙整 sysfs 與 udev，輸出可機器解析[^lsblk] |
| USB 描述元、非儲存類 USB 裝置 | `libusb` | 唯一能直接存取 USB 協定層的選項[^libusb] |
| 底層硬碟診斷（SMART/ATA） | 原生 SATA 連線；USB 上僅能以 `smartctl -d sat` 等旗標盡力嘗試 | SAT passthrough 在 USB 上不可靠[^smartmontools-usb][^bigiron-smart] |

### 5.2 決策流程

```mermaid
flowchart TD
    Start["應用程式需要 USB 外接硬碟資訊"] --> Q1{"需要即時事件通知嗎？"}
    Q1 -->|是| E1["訂閱 udev 事件<br/>新專案用 sd-device<br/>既有程式用 libudev"]
    Q1 -->|否| E2["單次列舉即可"]
    E1 --> Q2{"是否為第三方應用<br/>且需跨 OS 版本相容？"}
    E2 --> Q2
    Q2 -->|是| L1["直接讀取 sysfs 與 udev 資料庫<br/>或呼叫 lsblk --json"]
    Q2 -->|否，桌面情境| L2["使用 udisks2 D-Bus API"]
    L1 --> Q3{"需要硬體級持久識別嗎？"}
    L2 --> Q3
    Q3 -->|是| I1["使用 by-path 或檔案系統 UUID/PARTUUID<br/>不要只依賴 by-id"]
    Q3 -->|否| I2["使用 udisks2 Drive.Serial<br/>或 udev ID_SERIAL"]
    I1 --> Q4{"需要 SMART / ATA 診斷嗎？"}
    I2 --> Q4
    Q4 -->|是| D1["改用原生 SATA 連線<br/>或嘗試 smartctl -d sat 與 usb-storage quirk"]
    Q4 -->|否| End["完成"]
```

### 5.3 綜合建議

1. **事件與查詢分離**：事件用 udev/sd-device 訂閱，屬性用 udev 資料庫或 udisks2 查詢，不要試圖用單一介面解決全部需求。
2. **新專案避開 libudev**：`libudev` 官方已標示不建議用於新專案，應改用 `libsystemd` 的 `sd-device`[^libudev-api]。
3. **udisks2 只在不需跨版本相容時使用**：第三方應用若須長期跨 OS 版本運作，應改採 sysfs + udev 資料庫或 `lsblk --json`[^udisks-man]。
4. **不要假設序號唯一**：以 `by-path` 或檔案系統 UUID/PARTUUID 作為持久識別，並在 UI 上把序號視為「可能重複的顯示用資訊」[^persistent][^usb-serial]。
5. **底層診斷不要走 USB**：SMART/ATA 資訊在 USB 橋接晶片上不可靠，必要時以原生 SATA 連線取得[^smartmontools-usb][^bigiron-smart]。

---

## 參考文獻

[^sysfs]: The kernel development community. (n.d.). *sysfs - The filesystem for exporting kernel objects*. The Linux Kernel documentation. Retrieved 2026-12-11, from https://www.kernel.org/doc/html/latest/filesystems/sysfs.html

[^udev]: systemd project. (n.d.). *udev(7) - Dynamic device management*. freedesktop.org. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/latest/udev.html

[^libudev-monitor]: systemd project. (n.d.). *libudev - Monitor device events*. Retrieved 2026-12-11, from https://www.kernel.org/pub/linux/utils/kernel/hotplug/libudev/libudev-udev-monitor.html

[^libudev-api]: systemd project. (n.d.). *libudev(3) - libudev API*. Retrieved 2026-12-11, from https://www.man7.org/linux/man-pages/man3/libudev.3.html

[^sd-device]: systemd project. (n.d.). *sd-device(3) - device access API*. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/latest/sd-device.html

[^udevadm]: systemd project. (n.d.). *udevadm(8) - udev management tool*. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/latest/udevadm.html


[^persistent]: ArchWiki contributors. (n.d.). *Persistent block device naming*. ArchWiki. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Persistent_block_device_naming

[^udisks-api]: storaged project. (n.d.). *UDisks2 reference manual (Version 2.11.0)*. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/

[^udisks-drive]: storaged project. (n.d.). *gdbus-org.freedesktop.UDisks2.Drive*. UDisks2 reference manual. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/gdbus-org.freedesktop.UDisks2.Drive.html

[^udisks-block]: storaged project. (n.d.). *gdbus-org.freedesktop.UDisks2.Block*. UDisks2 reference manual. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/gdbus-org.freedesktop.UDisks2.Block.html

[^udisks-fs]: storaged project. (n.d.). *gdbus-org.freedesktop.UDisks2.Filesystem*. UDisks2 reference manual. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/gdbus-org.freedesktop.UDisks2.Filesystem.html

[^udisks-man]: storaged project. (n.d.). *udisks(8) - The udisks command line tool*. UDisks2 reference manual. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/udisks.8.html

[^udisks-repo]: storaged project. (n.d.). *udisks*. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/udisks

[^libblockdev]: storaged project. (n.d.). *libblockdev*. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/libblockdev

[^libusb]: libusb project. (n.d.). *libusb - A cross-platform library that gives apps easy access to USB devices*. Retrieved 2026-12-11, from https://libusb.info/

[^lsblk]: util-linux project. (n.d.). *lsblk(8) - List block devices*. Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/lsblk.8.html

[^usb-serial]: storaged project. (2018). *Two devices with identical Serial Number* [Issue #490]. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/udisks/issues/490

[^omv-1683]: OpenMediaVault project. (2021). *Add UDEV rule to fix duplicate serial numbers on QNAP TR-002* [Issue #1683]. GitHub. Retrieved 2026-12-11, from https://github.com/openmediavault/openmediavault/issues/1683

[^smartmontools-usb]: smartmontools project. (n.d.). *USB devices*. smartmontools Wiki. Retrieved 2026-12-11, from https://www.smartmontools.org/wiki/USB

[^smartmontools-uas]: smartmontools project. (n.d.). *SAT with UAS under Linux*. smartmontools Wiki. Retrieved 2026-12-11, from https://www.smartmontools.org/wiki/SAT-with-UAS-Linux

[^bigiron-smart]: Big Iron. (n.d.). *Why your USB-attached drive's SMART data is lying to you*. Retrieved 2026-12-11, from https://www.bigiron.cc/guides/usb-attached-drives-lying-smart

[^seagate-gist]: Benhassen, A. (n.d.). *Reading SMART from a Seagate OneTouch USB HDD on Linux (0bc2:ab62): uas + NO_REPORT_OPCODES quirk* [Gist]. GitHub. Retrieved 2026-12-11, from https://gist.github.com/adambenhassen/e0dee572336380c5d9fbc0ef086bddb9
