# 在 Linux 中可靠判斷 USB 裝置對應哪個 `/dev/*` 節點

## 摘要

在 Linux 上，一個實體 USB 裝置可能對應到兩大類裝置節點：一是**區塊裝置**（如 `/dev/sdb`、`/dev/sdb1`），對應 USB 隨身碟、外接硬碟、讀卡機等儲存媒體；二是**字元／序列裝置**（如 `/dev/ttyUSB0`、`/dev/ttyACM0`），對應 USB 轉序列埠、USB 序列介面等。核心提供多種「介面」（指令、虛擬檔案系統、函式庫）可查詢此對應關係，但可靠性差異很大。本報告逐一說明各介面的原理、可讀取的欄位、可靠度與適用情境，並給出建議的判斷流程。

判斷可靠度的核心觀念是：**核心動態指派的裝置名稱（`sdb`、`ttyUSB0`）本身不穩定**，每次插拔或開機順序不同都可能改變；真正可靠的是 udev 依硬體序號或實體連接路徑建立的**穩定符號連結**（`/dev/disk/by-id/`、`/dev/disk/by-path/`），以及可回溯硬體拓樸的 **sysfs 路徑**。因此，「可靠」的定義必須區分「當下這次插拔的識別」與「跨開機重現同一裝置」。

---

## 背景：Linux 如何為 USB 裝置產生 `/dev` 節點

USB 儲存裝置插入後，核心會經過一連串子系統（USB core → usb-storage／uas 驅動 → SCSI 層 → `sd` 驅動 → 區塊層）才產生一個區塊裝置節點。udev（systemd-udevd）會在使用者空間接收核心的 uevent，並依規則檔（如 `60-persistent-storage.rules`）建立符號連結與屬性資料庫[^udev7]。整體流程如下：

```mermaid
flowchart TD
    A[插入 USB 裝置] --> B[核心偵測 USB 描述元: idVendor/idProduct/serial]
    B --> C{裝置類型}
    C -->|mass storage| D[usb-storage / uas 驅動]
    D --> E[SCSI 層 sd 驅動]
    E --> F[產生 /dev/sdX 節點]
    C -->|serial 介面| G[pl2303 / ftdi / cdc-acm 等驅動]
    G --> H[產生 /dev/ttyUSBn 或 /dev/ttyACMn]
    F --> I[systemd-udevd 接收 uevent]
    H --> I
    I --> J[建立 /dev/disk/by-id, /dev/disk/by-path 符號連結]
    I --> K[填入 udev 屬性資料庫: ID_SERIAL, ID_VENDOR, DEVPATH...]
```

`strace`／`udevadm monitor` 可觀察此流程中核心與 udev 交換的事件[^udevadm8]。

---

## 各介面逐一說明

### 1. `lsusb`（usbutils 套件）

`lsusb` 讀取 USB 子系統資訊，列出匯流排上每個 USB 裝置，以匯流排編號（Bus）、裝置編號（Device）、廠商:產品 ID（`idVendor:idProduct`）與描述字串呈現[^lsusb8]。它以 `-t` 參數顯示樹狀結構並標出驅動名稱，例如 `Driver=usb-storage` 或 `uas` 即代表該介面是大量儲存裝置，之後會得到一個區塊裝置節點[^lsusb8]。

```text
$ lsusb
Bus 001 Device 003: ID 0781:5581 SanDisk Corp. Ultra Fit
```

```text
$ lsusb -t
/:  Bus 01.Port 001: Dev 001, Class=root_hub, Driver=uhci_hcd/2p, 12M
    |__ Port 002: Dev 003, If 0, Class=mass_storage, Driver=usb-storage, 480M
```

**可靠度**：`lsusb` **無法直接顯示**對應的 `/dev` 節點，只能確認識別（廠商、型號、序號、匯流排位置）。必須再與 `lsblk`、`dmesg` 或 `udevadm` 交叉比對才能連結到 `/dev/*`[^baeldung]。

### 2. `lsblk`（util-linux 套件）

`lsblk` 讀取 sysfs 與 udev 資料庫，列出所有區塊裝置。其 `TRAN` 欄位顯示傳輸類型，USB 裝置會顯示 `usb`，是最**直接**找出 USB 儲存裝置 `/dev` 名稱的方式[^lsblk8]。

```text
$ lsblk -o NAME,TRAN,SIZE,TYPE,MODEL,SERIAL,MOUNTPOINTS
NAME   TRAN  SIZE TYPE MODEL            SERIAL   MOUNTPOINTS
sda    sata   50G disk QEMU HARDDISK    QM00001
├─sda1       48.8G part                            /
sdb    usb   29.3G disk SanDisk Ultra Fit 123456
└─sdb1       29.3G part                            /mnt/usb
```

僅列 USB 磁碟可用：`lsblk -d -o NAME,TRAN,SIZE,MODEL | grep -w usb`[^lsblk8]。

**可靠度**：高（對「當下」的對應）。`NAME` 直接給出 `/dev` 名稱、`TRAN=usb` 確認傳輸匯流排、`MODEL`/`SERIAL` 確認實體身分。但 `NAME` 本身跨開機會變動，故不適合作為永久識別[^archwiki]。

### 3. `udevadm`（systemd 套件）— 最權威的查詢工具

`udevadm info` 查詢 udev 資料庫，是**最完整且最權威**的對應工具。可依裝置節點（`--name=/dev/sdb`）或 sysfs 路徑（`--path=/class/block/sda`）查詢[^udevadm8]。

```text
$ udevadm info --query=all --name=/dev/sdb
P: /devices/pci0000:00/0000:00:14.0/usb3/3-1/3-1:1.0/host6/target6:0:0/6:0:0:0/block/sdb
N: sdb
S: disk/by-id/usb-SanDisk_Ultra_Fit_123456-0:0
S: disk/by-path/pci-0000:00:14.0-usb-0:1:1.0-scsi-0:0:0:0
E: DEVPATH=/devices/pci0000:00/0000:00:14.0/usb3/3-1/3-1:1.0/host6/target6:0:0/6:0:0:0/block/sdb
E: DEVNAME=/dev/sdb
E: DEVTYPE=disk
E: SUBSYSTEM=block
E: ID_BUS=usb
E: ID_VENDOR=SanDisk
E: ID_MODEL=Ultra_Fit
E: ID_SERIAL=SanDisk_Ultra_Fit_123456
E: ID_SERIAL_SHORT=123456
```

輸出各欄位前綴的意義如下[^udevadm8]：

| 前綴 | 意義 |
|------|------|
| `P:` | 裝置在 `/sys/` 中的路徑（`DEVPATH`） |
| `N:` | 核心裝置節點名稱（如 `sdb`） |
| `S:` | 裝置節點符號連結（`by-id`、`by-path` 等） |
| `E:` | 裝置屬性鍵值對（`ID_SERIAL`、`ID_VENDOR`、`ID_BUS`…） |
| `D:` | 核心裝置節點 major:minor |

其中 `DEVPATH`（即 `P:`）編碼了完整硬體鏈：PCI 匯流排 → USB 控制器 → USB 埠 → SCSI 層 → 區塊裝置。`ID_BUS=usb` 直接確認此節點來自 USB 匯流排[^udevadm8]。

其他實用形式：

```bash
udevadm info --attribute-walk /dev/sdb        # 逐層列出父裝置屬性（撰寫 udev 規則用）
udevadm info --query=symlink /dev/sdb         # 只列符號連結
udevadm info --name=/dev/ttyUSB0              # 序列裝置同樣適用
udevadm monitor --udev --property             # 即時觀察 hotplug 事件與屬性
```

**可靠度**：最高。它同時給出 `/dev` 節點、穩定符號連結、USB 描述元屬性與硬體拓樸路徑，是判斷「哪個 USB 裝置對應哪個 `/dev`」的決定性工具[^udevadm8][^baeldung]。

### 4. `/dev/disk/by-id/` — 依廠商與序號的穩定連結

udev 依 `ID_SERIAL`（或 `ID_MODEL` + `ID_SERIAL_SHORT`）自動在 `/dev/disk/by-id/` 建立符號連結，指向當下的核心節點[^udev7][^archwiki]。

```text
$ ls -l /dev/disk/by-id/
lrwxrwxrwx ... usb-SanDisk_Ultra_Fit_123456-0:0      -> ../../sdb
lrwxrwxrwx ... usb-SanDisk_Ultra_Fit_123456-0:0-part1 -> ../../sdb1
```

常見命名前綴[^archwiki]：

| 前綴 | 範例 | 來源 |
|------|------|------|
| `usb-` | `usb-Kingston_DataTraveler_2.0-1A2B3C4D` | USB 裝置序號 |
| `ata-` | `ata-WDC_WD2500BEVT-22ZCT0_WD-WXE908VF0470` | ATA 序號 |
| `nvme-` | `nvme-Samsung_SSD_970_EVO_Plus_2TB_S4J...` | NVMe 型號與序號 |
| `wwn-` | `wwn-0x60015ee0000b237f` | World Wide Name |

**可靠度**：高且**跨開機穩定**。名稱編碼了廠商、型號與序號，即便核心改派 `sdc`，`by-id` 仍指向同一實體裝置[^archwiki]。限制是當硬碟從內部 SATA 移到 USB 外接盒時 `by-id` 可能改變；只有 `wwn-*` 與 `nvme-eui.*` 是完全持久的[^archwiki]。

### 5. `/dev/disk/by-path/` — 依實體連接埠的連結

udev 的 `path_id` 程式讀取 `DEVPATH` 產生依「實體連接路徑」命名的符號連結[^udev7][^archwiki]。

```text
$ ls -l /dev/disk/by-path/
lrwxrwxrwx ... pci-0000:00:14.0-usb-0:1:1.0-scsi-0:0:0:0      -> ../../sdb
lrwxrwxrwx ... pci-0000:00:14.0-usb-0:1:1.0-scsi-0:0:0:0-part1 -> ../../sdb1
```

命名格式為 `pci-<PCI位址>-<子系統>-<埠>-...`，編碼了 PCI 插槽、USB 埠、SCSI 目標的完整鏈路[^archwiki]。

**可靠度**：在「同一實體埠」下穩定，可用來判斷裝置插在哪個 USB 埠。反面而言，換插到不同埠時名稱會改變，故不適合當作跨埠的持久識別[^archwiki]。

### 6. `/sys/` 與 `/sys/block/` — 核心的裝置視圖

sysfs 是核心導出的虛擬檔案系統，`/sys/block/` 下每個區塊裝置都是一個符號連結，指回完整的裝置路徑，可用 `readlink` 回溯[^baeldung]。

```bash
$ readlink /sys/block/sdb
../devices/pci0000:00/0000:00:14.0/usb3/3-1/3-1:1.0/host6/target6:0:0/6:0:0:0/block/sdb

$ cat /sys/block/sdb/device/vendor
SanDisk
$ cat /sys/block/sdb/device/model
Ultra Fit
$ cat /sys/block/sdb/device/serial
123456
```

路徑中出現 `usb3/3-1` 即確認此區塊裝置來自 USB。對序列裝置，`/sys/class/tty/` 下的符號連結同樣可回溯到 USB 路徑[^baeldung]。

**可靠度**：高（核心第一手資料），適合程式化存取，但讀取的 `sdb` 名稱本身仍屬動態，且缺乏 udev 已解析的高階屬性[^baeldung]。

### 7. `dmesg` — 核心環形緩衝區

`dmesg` 顯示核心訊息；插入 USB 裝置時，核心會記錄偵測到的裝置與指派的節點名稱[^dmesg1]。

```text
$ dmesg -w
[10526.331968] sd 6:0:0:0: [sdb] 61472960 512-byte logical blocks: (31.5 GB/29.3 GiB)
[10526.365116] sdb: sdb1
```

序列裝置範例：

```text
[10530.127000] usb 3-1: pl2303 converter now attached to ttyUSB0
```

**可靠度**：對「插拔當下」的即時識別很好用，但屬歷史紀錄、需自行解析、且不具持久性。可用 `dmesg | grep -i usb` 過濾[^dmesg1]。

### 8. `usb-devices`（usbutils 套件）

`usb-devices` 是走訪 `/sys/bus/usb/devices/` 的 shell 腳本，輸出詳細的 USB 描述元，類似舊的 `/proc/bus/usb/devices`[^usbdevices1]。

```text
T:  Bus=01 Lev=01 Prnt=01 Port=00 Cnt=01 Dev#=  2 Spd=12 MxCh= 0
P:  Vendor=0781 ProdID=5581 Rev=00.00
S:  Manufacturer=SanDisk
S:  Product=Ultra Fit
S:  SerialNumber=123456
I:  If#= 0 Alt= 0 #EPs= 1 Cls=08(mass st) Sub=06 Prot=50 Driver=usb-storage
```

**可靠度**：提供詳盡的廠商/型號/序號與驅動資訊，但**不直接顯示 `/dev` 節點**，需以序號與 `lsblk`／`by-id` 交叉比對[^usbdevices1]。

### 9. `udisksctl`（udisks2 套件）

`udisksctl` 透過 D-Bus 與 `udisksd` 精靈互動，提供高階的儲存管理資訊[^udisksctl1]。

```text
$ udisksctl status
NAME               DEV_PATH   DEV_SIZE  SYSTEM  USED
SanDisk Ultra Fit  /dev/sdb     29.3 GiB  GPT       -
```

```text
$ udisksctl info --block-device /dev/sdb
    org.freedesktop.UDisks2.Drive:
      Model:          Ultra Fit
      Vendor:         SanDisk
      Serial:         123456
      ConnectionBus:  usb
      Removable:      true
```

**可靠度**：`status` 直接對映 `/dev` 名稱與型號，`info` 的 `ConnectionBus: usb` 與序號確認實體身分。資訊來自精靈，非核心第一手，但對桌面環境很方便[^udisksctl1]。

### 10. `pyudev` — libudev 的 Python 綁定

`pyudev` 是 libudev 的純 Python 綁定，可程式化列舉、查詢與監控熱插拔事件[^pyudev]。

```python
import pyudev
context = pyudev.Context()
for device in context.list_devices(subsystem='block'):
    if device.get('ID_BUS') == 'usb':
        print(device.device_node, device.get('ID_MODEL'), device.get('ID_SERIAL'))

# 由 /dev 節點回溯父 USB 裝置
dev = pyudev.Device.from_device_file(context, '/dev/sdb')
parent = dev.find_parent('usb', 'usb_device')
print(parent.get('ID_VENDOR'), parent.get('ID_MODEL'), parent.get('ID_SERIAL_SHORT'))
```

**可靠度**：與 `udevadm` 同源（皆讀 libudev），適合撰寫自動化腳本與常駐監控[^pyudev]。

---

## 綜合比較

| 介面 | 直接顯示 `/dev` 節點 | 顯示 USB 身分 | 跨開機穩定 | 主要用途 |
|------|:---:|:---:|:---:|------|
| `lsusb` | 否 | 是（廠商、產品、匯流排） | 不適用 | 確認 USB 匯流排上有哪些裝置 |
| `lsblk` | 是 | 是（`TRAN=usb`、型號、序號） | 否（名稱會變） | 快速找出儲存裝置的 `/dev` 名稱 |
| `udevadm info` | 是 | 是（完整屬性） | 是（含符號連結） | 最權威的對應查詢工具 |
| `/dev/disk/by-id/` | 是（連結目標） | 是（名稱即身分） | 是 | 腳本、`/etc/fstab` 使用穩定路徑 |
| `/dev/disk/by-path/` | 是（連結目標） | 是（實體埠路徑） | 埠不變時穩定 | 依實體連接埠識別 |
| `/sys/block/` | 是 | 是（vendor/model 檔） | 否 | 核心層程式化存取 |
| `dmesg` | 是 | 是（廠商/產品行） | 不適用 | 插拔當下的即時識別 |
| `usb-devices` | 否 | 是（序號、廠商） | 不適用 | 詳細 USB 描述元傾印 |
| `udisksctl` | 是 | 是（`ConnectionBus`、序號） | 否 | 桌面環境高階管理 |
| `pyudev` | 是 | 是（全部 udev 屬性） | 是（程式化） | 自訂腳本與監控 |

---

## 建議的判斷流程

### 情境 A：USB 儲存裝置（區塊裝置）

1. `lsblk -o NAME,TRAN,SIZE,TYPE,MODEL,SERIAL` 找出 `TRAN=usb` 的裝置，取得 `/dev/sdX`。
2. `udevadm info --query=all --name=/dev/sdX` 確認 `ID_BUS=usb` 並取得 `ID_SERIAL`、`ID_VENDOR`。
3. 需要持久識別時，改用 `ls -l /dev/disk/by-id/` 或 `/dev/disk/by-path/` 的符號連結。
4. 若資訊不足，`lsusb`／`usb-devices` 交叉比對序號與匯流排位置。

### 情境 B：USB 序列／字元裝置（如 `/dev/ttyUSB0`）

這類裝置不是區塊裝置，`lsblk`、`by-id`、`by-path` 均不適用：

1. 插入後 `dmesg -w` 觀察 `attached to ttyUSB0`／`ttyACM0`。
2. `readlink /sys/class/tty/ttyUSB0` 確認路徑含 `usb`。
3. `udevadm info --name=/dev/ttyUSB0` 取得 `ID_VENDOR`、`ID_MODEL`、`ID_SERIAL`。
4. `lsusb` 以匯流排／裝置編號比對。
5. 若需固定名稱，撰寫 udev 規則以 `ATTRS{serial}=="..."` 建立自訂符號連結。

---

## 來源評析

本報告的技術細節以 Linux man-pages（man7.org）與 ArchWiki 等一手或社群權威文件為主。`udevadm(8)`、`udev(7)`、`lsblk(8)`、`lsusb(8)`、`dmesg(1)`、`usb-devices(1)` 為對應工具的官方手冊頁，權威性最高。ArchWiki 的 persistent block device naming 條目對 `by-id`／`by-path` 命名規則與穩定性的說明完整且經常更新，可信度高。Baeldung、TechOverflow、LinuxForDevices 等為社群教學文，內容與官方文件一致，可作為補充但非權威。`udisksctl` 與 `pyudev` 分別採用發行版手冊與官方文件站。須留意的是，具體輸出格式會隨發行版、核心版本與 systemd 版本略有差異，實際操作時仍應以本機 `man` 與 `udevadm info` 實測為準。

---

[^udev7]: udev(7) — Linux manual page. (n.d.). Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man7/udev.7.html

[^udevadm8]: udevadm(8) — Linux manual page. (n.d.). Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man8/udevadm.8.html

[^lsusb8]: lsusb(8) — Linux manual page. (n.d.). Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man8/lsusb.8.html

[^lsblk8]: lsblk(8) — Linux manual page. (n.d.). Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man8/lsblk.8.html

[^dmesg1]: dmesg(1) — Linux manual page. (n.d.). Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man1/dmesg.1.html

[^usbdevices1]: usb-devices(1) — Linux manual page. (n.d.). Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man1/usb-devices.1.html

[^archwiki]: ArchWiki. (n.d.). Persistent block device naming. Retrieved 2026-11-12, from https://wiki.archlinux.org/title/Persistent_block_device_naming

[^baeldung]: Baeldung. (n.d.). Figuring out which files in /dev are block USB devices. Retrieved 2026-11-12, from https://www.baeldung.com/linux/usb-devices-dev

[^udisksctl1]: udisksctl(1) — Arch manual pages. (n.d.). Retrieved 2026-11-12, from https://man.archlinux.org/man/udisksctl.1

[^pyudev]: pyudev. (n.d.). pyudev guide. Retrieved 2026-11-12, from https://pyudev.readthedocs.org/en/latest/guide.html
