# Linux 應用程式取得 USB 資訊與拓樸：該選用哪個介面才可靠？

## 摘要

要開發一套需要「讀取 USB 裝置資訊與實體拓樸、並偵測熱插拔」的 Linux 應用程式，實務上並不存在單一「最可靠」的介面，而是取決於需求分層。本文的結論是：

- **唯讀列舉與拓樸**：直接讀取 **sysfs**（`/sys/bus/usb/devices/`）最為可靠，因為它由核心維護、免特權、且是唯一能還原實體樹狀結構的來源。
- **跨平台裝置 I/O 與熱插拔**：使用 **libusb 1.0**，它在 Linux 上正是以 sysfs 做列舉、以 udev/netlink 做熱插拔。
- **事件驅動的熱插拔通知**：使用 **libudev / sd-device** 的 monitor 介面（現代 systemd 建議改用 `sd-device`），或直接訂閱 **netlink `NETLINK_KOBJECT_UEVENT`**。
- **不建議**用於新專案：`/sbin/hotplug`（已淘汰）、debugfs `usb/devices`（僅供除錯）。

建議採「**sysfs 讀取現況 + udev/netlink 訂閱事件**」的混合架構，兼顧可靠性與即時性。

---

## 1. 背景：Linux USB 子系統提供哪些使用者空間入口

Linux 核心的 USB 子系統同時透過數個不同層級、不同用途的介面將 USB 狀態暴露給使用者空間。理解它們各自的定位，是選對介面的前提。核心文件明確指出，使用者空間驅動「通常以應用程式或函式庫的形式打包」，這些函式庫「會透過包裝底層字元裝置的方式」存取 USB[^kernusb]。

可用的主要介面包括：

| 介面 | 路徑／形式 | 主要用途 |
|---|---|---|
| sysfs | `/sys/bus/usb/devices/` | 裝置屬性與實體拓樸（唯讀） |
| usbfs | `/dev/bus/usb/BBB/DDD` | 低階 USB I/O（ioctl） |
| libusb | 函式庫（包裝 usbfs/sysfs/udev） | 跨平台裝置存取與熱插拔 |
| libudev / sd-device | 函式庫（包裝 netlink + sysfs） | 裝置列舉與事件監控 |
| 原始 netlink | `AF_NETLINK` / `NETLINK_KOBJECT_UEVENT` | 核心事件的傳輸層 |
| debugfs | `/sys/kernel/debug/usb/devices` | 除錯用文字清單 |
| usbmon | debugfs `/sys/kernel/debug/usb/usbmon/` 與 `/dev/usbmonN` | USB 匯流排流量側錄 |
| udev rules | `/etc/udev/rules.d/` | 建立穩定裝置名稱／權限 |

[^kernusb]: The Linux Kernel Organization. (n.d.). *USB support — The Linux Kernel documentation*. Retrieved 2026-11-12, from https://www.kernel.org/doc/html/latest/driver-api/usb/usb.html

---

## 2. 逐一評估各介面的可靠性

### 2.1 sysfs（`/sys/bus/usb/devices/`）：拓樸的權威來源

sysfs 是核心驅動模型的一部分，將每個 USB 裝置、介面、端點都以目錄與文字檔形式呈現[^kernusb]。它是**唯一能完整還原 USB 實體樹狀結構**的介面，因為目錄名稱本身就編碼了拓樸。

目錄命名規則如下[^sysfsabi][^lsusbt]：

- **根集線器**（root hub）：`usb1`、`usb2` …，數字為 USB 匯流排編號。
- **裝置**：`<busnum>-<port>[.<port>...]`，例如 `1-1` 代表 bus 1 的第 1 埠；`1-1.3` 代表 `1-1` 這個 hub 的第 3 埠；`1-1.3.2` 再往下一層。
- **介面**：`<裝置名>:<config>.<interface>`，例如 `1-1:1.0`。

常用屬性檔案包括[^sysfsabi]：

| 屬性 | 說明 | 穩定度 |
|---|---|---|
| `busnum` | USB 匯流排編號 | 開機間可能變動 |
| `devnum` | 裝置位址（動態指派） | 重新插拔即變動 |
| `devpath` | sysfs 裝置路徑 | — |
| `port` | 連接埠編號 | 穩定（實體位置） |
| `idVendor` / `idProduct` | 廠商／產品 ID | 依裝置 |
| `bDeviceClass` | 裝置類別碼 | 依裝置 |
| `bConfigurationValue` | 目前作用中的組態 | — |
| `speed` | 連線速度（Mbit/s，如 1.5 / 12 / 480 / 5000） | — |
| `maximum_speed` | 裝置支援的最高速度（USB 版本而定） | — |
| `rx_lanes` / `tx_lanes` | USB 3.2 雙通道的收發通道數 | — |
| `manufacturer` / `product` / `serial` | 字串描述元 | 依裝置 |
| `descriptors` | 二進位描述元快取 | — |
| `authorized` | 授權狀態（可寫） | — |

**為何可靠**：`lsusb -t`（樹狀模式）本身即完全不使用 libusb，而是直接 `opendir`/`readdir` 掃描 `/sys/bus/usb/devices`，再解析目錄名稱與屬性檔來重建樹狀結構；此段程式碼由 USB 子系統維護者 Greg Kroah-Hartman 貢獻[^lsusbt]。這代表 sysfs 命名慣例就是官方認可的拓樸還原方式。

**缺點**：屬性是核心在裝置列舉時快取的結果，若裝置自行重新組態（例如更新後改變描述元），需重新列舉才會反映；純讀取不需特權，但也**無法做 I/O**。

[^sysfsabi]: The Linux Kernel Organization. (n.d.). *sysfs-bus-usb*. Retrieved 2026-11-12, from https://www.kernel.org/doc/Documentation/ABI/stable/sysfs-bus-usb
[^lsusbt]: Kroah-Hartman, G. (n.d.). *lsusb-t.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/gregkh/usbutils/master/lsusb-t.c

### 2.2 匯流排編號 vs 連接埠路徑：穩定性的關鍵陷阱

sysfs 名稱 `<busnum>-<port>...` 中，**只有連接埠部分穩定，匯流排編號不穩定**。核心模組載入順序在每次開機可能不同，且 xHCI 控制器會為 USB 2.0 與 USB 3.0 各建立一條邏輯匯流排，導致 `1` 與 `2` 的指派可能互換[^archudev]。因此同一實體埠的裝置，這次開機在 `1-2.3`，下次可能變成 `2-2.3`。

systemd 的 `path_id` 內建功能正是為此**刻意把匯流排編號以 `0` 取代**，並在 systemd v254 之後加入 USB 修訂版後綴（`usbv2`/`usbv3`）以解決 xHCI 兩條匯流排路徑碰撞的問題，例如[^pathid][^sysd19406]：

```
pci-0000:00:14.0-usbv2-0:2:1.0
```

**實務結論**：跨開機要穩定識別，應組合「匯流排 ＋ 連接埠鏈」或使用 udev 提供的 `ID_PATH`，而**不要**直接以原始 `KERNELS=="1-2.3"` 這種含匯流排編號的字串做長期依據[^archudev][^pathid]。

[^archudev]: ArchWiki contributors. (n.d.). *Udev — ArchWiki*. Retrieved 2026-11-12, from https://wiki.archlinux.org/title/Udev
[^pathid]: systemd Project. (n.d.). *udev-builtin-path_id.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://github.com/systemd/systemd/blob/main/src/udev/udev-builtin-path_id.c
[^sysd19406]: systemd Project. (2023). *ID_PATH collision between USB 2.0 and USB 3.0 devices (Issue #19406)*. GitHub. Retrieved 2026-11-12, from https://github.com/systemd/systemd/issues/19406

### 2.3 usbfs（`/dev/bus/usb/BBB/DDD`）：低階但難用

usbfs 是字元裝置檔案系統，慣例掛載於 `/dev/bus/usb/`，提供 `ioctl()` 操作（`USBDEVFS_CLAIMINTERFACE`、`USBDEVFS_BULK`、`USBDEVFS_CONTROL` 等）[^kernusb]。其特點：

- 路徑中的 `BBB`/`DDD` 是**動態指派**，重新列舉即改變，**不是穩定識別碼**[^kernusb]。
- 需要 `CAP_SYS_RAWIO` 能力與檔案權限；在許多發行版上節點預設為 `root:root` 且模式 `660`[^libusbsrc]。
- 一次僅能有一個同步 ioctl（半雙工），控制傳輸上限約 4 KB、bulk 約 128 KB[^kernusb]。
- 直接使用它通常意味著是在「重造 libusb 的輪子」。

[^libusbsrc]: libusb Project. (n.d.). *libusb/os/linux_usbfs.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/libusb/libusb/master/libusb/os/linux_usbfs.c

### 2.4 libusb 1.0：跨平台首選，Linux 上以 sysfs/udev 為底

libusb 是使用者空間存取 USB 的**事實標準**跨平台函式庫，Linux 與 macOS 支援狀態為「Stable」，最新穩定版為 v1.0.30（2026-05-17），GitHub 約 6.2k 星、2,223 次提交，維護活躍[^libusbrepo]。被 OpenOCD、avrdude、CUPS、SANE、usbutils、sigrok 等大量專案採用[^libusbrepo]。

在 Linux 上，libusb 的內部架構為三層[^libusbsrc]：

1. **列舉層**：優先讀取 sysfs（`/sys/bus/usb/devices`）；若 sysfs 不可用才退回掃描 usbfs。原始碼註解明言「sysfs 較佳，因為若使用 usbfs 會喚醒（resume）處於自動休眠的 USB 裝置」[^libusbsrc]。
2. **描述元層**：於列舉時讀取核心快取的 `descriptors` 檔案並在記憶體中快取；字串描述元（manufacturer/product/serial）則每次即時讀取 sysfs 屬性[^libusbsrc]。
3. **I/O 層**：開啟 `/dev/bus/usb/BBB/DDD` 進行 `ioctl()` 傳輸[^libusbsrc]。

拓樸 API 與 sysfs 的對應關係為[^libusbdev][^libusbsrc]：

| libusb API | sysfs 來源 |
|---|---|
| `libusb_get_bus_number()` | `.../busnum` |
| `libusb_get_device_address()` | `.../devnum`（動態） |
| `libusb_get_port_number()` | 目錄名最後一段 |
| `libusb_get_port_numbers()` | `busnum-` 之後以 `.` 分隔的完整埠鏈 |
| `libusb_get_device_speed()` | `.../speed` |

**重要限制**：`libusb_get_port_numbers()` 只回傳「自根集線器算起的埠路徑」，在多個根集線器（現代 PC 常見）下埠號並不唯一，必須**結合匯流排編號**（例如 `1.1.3`）才能得到全域唯一識別[^libusb113]。此外已知問題包括：session ID 使用 `busnum << 8 | devaddr` 而位址會回收，原始碼註記「不保證唯一」；以及 netlink 事件與 usbfs 節點建立之間的競態（以 10ms × 3 次重試規避）[^libusbsrc]。

**熱插拔 API**：libusb 提供 `libusb_hotplug_register_callback()`（需 libusb ≥ 1.0.16），事件為 `LIBUSB_HOTPLUG_EVENT_DEVICE_ARRIVED` / `LIBUSB_HOTPLUG_EVENT_DEVICE_LEFT`，可用 `LIBUSB_HOTPLUG_MATCH_ANY` 萬用比對，並以 `LIBUSB_HOTPLUG_ENUMERATE` 旗標在註冊時先對現有裝置回呼[^libusbhotplug]。使用前應以 `libusb_has_capability(LIBUSB_CAP_HAS_HOTPLUG)` 檢查，且必須呼叫 `libusb_handle_events()` 才會派送回呼[^libusbhotplug]。

在 Linux 上，hotplug 有兩個後端[^libusbhotplug][^libusbsrc]：

- **udev 後端（預設、建議）**：`linux_udev.c`，使用 `udev_monitor_new_from_netlink(..., "udev")`，事件在 udev 處理完（權限設定、firmware 上傳、`usb_modeswitch` 完成）之後才送達，可避免競態[^libushotplug2]。
- **netlink 後端（備援）**：`linux_netlink.c`，直接開 `NETLINK_KOBJECT_UEVENT` socket，於核心事件發生**當下**即收到，但可能在 udev 完成處理前就抵達，較易有競態[^libushotplug2]。

[^libusbrepo]: libusb Project. (n.d.). *libusb/libusb* [Repository]. GitHub. Retrieved 2026-11-12, from https://github.com/libusb/libusb
[^libusbdev]: libusb Project. (n.d.). *libusb API documentation — Device handling*. Retrieved 2026-11-12, from https://libusb.sourceforge.io/api-1.0/libusb_api.html
[^libusb113]: libusb Project. (n.d.). *Port numbers are not unique across buses (Issue #113)*. GitHub. Retrieved 2026-11-12, from https://github.com/libusb/libusb/issues/113
[^libusbhotplug]: libusb Project. (n.d.). *libusb.h* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/libusb/libusb/master/libusb/libusb.h
[^libushotplug2]: Rosen, N. (n.d.). *Hardware hotplug events on Linux, the gory details*. Arcane Nibble. Retrieved 2026-11-12, from https://arcanenibble.com/hardware-hotplug-events-on-linux-the-gory-details.html

### 2.5 libudev / sd-device：事件驅動與豐富屬性的首選

libudev 是 systemd 專案提供的 C 函式庫，包裝 netlink 並回傳已解析的裝置物件[^libudev]。典型監控流程為[^udevmonitor]：

```c
struct udev *udev = udev_new();
struct udev_monitor *mon = udev_monitor_new_from_netlink(udev, "udev");
udev_monitor_filter_add_match_subsystem_devtype(mon, "usb", "usb_device");
udev_monitor_enable_receiving(mon);
int fd = udev_monitor_get_fd(mon);   /* 搭配 poll()/epoll() */
/* 事件到達後： */
struct udev_device *dev = udev_monitor_receive_device(mon);
```

列舉則使用 `udev_enumerate_new()` → `udev_enumerate_add_match_subsystem(enumerate, "usb")` → `udev_enumerate_scan_devices()` → 走訪 `udev_list_entry`[^udevenum]。

**優點**：回傳結構化裝置物件，內含完整屬性（`ID_VENDOR`、`ID_MODEL`、`ID_SERIAL` 等由 udev 資料庫充實）；可在核心層即依子系統過濾，僅在相關裝置變動時喚醒行程[^libudev][^udevmonitor]。

**缺點與現代建議**：systemd 262 的 libudev 文件明白表示「此函式庫仍受支援，但**不應用於新專案**，請改用 `sd-device(3)`，其為更現代的等效替代」[^libudev]。此外它相依於 systemd/udev 守護行程，在無 systemd 的精簡環境不可用[^libushotplug2]。

[^libudev]: systemd Project. (n.d.). *libudev*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/libudev.html
[^udevmonitor]: systemd Project. (n.d.). *udev_monitor_new_from_netlink*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/udev_monitor_new_from_netlink.html
[^udevenum]: systemd Project. (n.d.). *udev_enumerate_new*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/udev_enumerate_new.html

### 2.6 原始 netlink（`NETLINK_KOBJECT_UEVENT`）：無相依但不可靠

這是核心把 uevent 廣播給使用者空間的**傳輸層**，udev 本身也只是其中一個監聽者[^netlink7]。直接使用的方式是：

```c
fd = socket(AF_NETLINK, SOCK_RAW, NETLINK_KOBJECT_UEVENT);
```

**優點**：零外部相依、無需特權即可監聽（netlink(7) 明確允許一般使用者接收此類訊息）、延遲最低[^netlink7]。

**缺點（關鍵）**：netlink(7) 明文指出「netlink **不是可靠協定**，它盡力投遞訊息，但在記憶體不足或其他錯誤時可能丟棄訊息」[^netlink7]。若 socket 接收緩衝區滿（例如開機時事件暴量），`recvmsg()` 會回傳 `ENOBUFS` 而遺失事件；只能靠 `SEQNUM` 欄位遞增偵測缺口，無法還原遺失事件[^libushotplug2]。此外需自行解析以 NUL 分隔的 `KEY=VALUE` 字串，且只拿到核心層欄位，沒有 udev 充實過的屬性[^libushotplug2]。

**建議用途**：僅在無 systemd/udev 的嵌入式環境使用，且必須處理 `ENOBUFS` 與 `SEQNUM` 缺口偵測[^libushotplug2]。USBGuard 即採此路線（自建 netlink 監聽 + 讀寫 sysfs 的 `authorized` 做政策強制），並設定 1 MiB 接收緩衝以降低 `ENOBUFS` 風險[^usbguard]。

[^netlink7]: Kerrisk, M. (n.d.). *netlink(7) — Linux manual page*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man7/netlink.7.html
[^usbguard]: USBGuard Project. (n.d.). *USBGuard*. Retrieved 2026-11-12, from https://usbguard.github.io/

### 2.7 debugfs 與 usbmon：僅限除錯

**debugfs `/sys/kernel/debug/usb/devices`** 是文字檔，逐行以 `T:`、`B:`、`D:`、`P:`、`S:`、`C:`、`I:`、`E:` 標籤描述裝置與描述元，並可 `poll()` 得知新裝置[^kernusb]。但核心文件明言此行為「僅供資訊與除錯用途，初始化裝置或啟動使用者空間 helper 應改用 udev 或 HAL 等程式」[^kernusb]。**不應作為應用程式的主要介面。**

**usbmon** 是核心的 USB 匯流排 I/O 追蹤設施，相當於 USB 界的 tcpdump，透過 debugfs 文字介面（`/sys/kernel/debug/usb/usbmon/`）與 `/dev/usbmonN` 字元裝置（二進位 ABI，支援 `read`/`ioctl`/`poll`/`mmap`）提供資料[^usbmon]。它記錄的是驅動程式提交給 HCD 的請求，若 HCD 有 bug，軌跡未必精確對應實際匯流排交易；事件也可能因緩衝區溢位而遺失[^usbmon]。**適用於除錯與流量分析，不適合作為拓樸或事件來源。**

[^usbmon]: The Linux Kernel Organization. (n.d.). *usbmon — The Linux Kernel documentation*. Retrieved 2026-11-12, from https://www.kernel.org/doc/html/latest/usb/usbmon.html

### 2.8 udev rules：建立穩定名稱與權限

若應用程式需要**穩定的裝置路徑**或**非 root 存取權限**，udev rules 是標準解法[^udevman]。匹配鍵的差異很重要[^udevman]：

- **不帶 `S` 的鍵**（`SUBSYSTEM`、`ATTR`、`KERNEL`）只比對產生事件的裝置本身。
- **帶 `S` 的鍵**（`SUBSYSTEMS`、`ATTRS`、`KERNELS`）會**向上走訪父裝置鏈**比對。

`SUBSYSTEM=="usb"` 比對的是 USB **裝置**（有 `idVendor`/`idProduct`/`serial`）；`SUBSYSTEM=="usb", DEVTYPE=="usb_interface"` 比對的是**介面**（有 `bInterfaceClass` 等，但廠商／產品 ID 需用 `ATTRS{...}` 向父層取得）[^udevman]。

建立穩定符號連結的範例[^udevman]：

```
SUBSYSTEM=="usb", ATTR{idVendor}=="0403", ATTR{idProduct}=="6001", KERNELS=="1-2.3", SYMLINK+="my_device"
```

**注意**：由於匯流排編號會變動，長期穩定的匹配應優先使用 `ENV{ID_PATH}` 或 `ATTRS{idVendor}` + `ATTRS{idProduct}` + `ATTRS{serial}`，而非含匯流排編號的原始 `KERNELS`[^archudev][^pathid]。

[^udevman]: systemd Project. (n.d.). *udev*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/udev.html

---

## 3. 綜合比較

| 介面 | 拓樸 | 描述元/I/O | 熱插拔 | 可靠性 | 特權 | 跨平台 |
|---|---|---|---|---|---|---|
| **sysfs** | 完整（權威） | 僅基本屬性 | 需自行輪詢/搭配事件 | 高 | 免（唯讀） | 僅 Linux |
| **usbfs** | 無 | 完整 | 需輪詢 | 中（路徑不穩） | 需寫入權限 | 僅 Linux |
| **libusb** | 支援（源自 sysfs） | 完整 | 支援（udev/netlink） | 高 | 列舉免、I/O 需權限 | 是 |
| **libudev / sd-device** | 可用 udev 樹 | 僅屬性 | 支援（netlink） | 高 | 免（監聽） | 僅 systemd |
| **原始 netlink** | 無 | 無 | 支援 | **低（可能丟棄）** | 免 | 僅 Linux |
| **debugfs** | 有（文字） | 有（文字） | 可 poll | 僅除錯 | — | 僅 Linux |

---

## 4. 建議架構

綜合以上，最可靠的作法是**以 sysfs 為資料來源、以 udev/sd-device 或 netlink 為事件來源**。下圖說明推薦的資料流：

```mermaid
flowchart TD
    App[應用程式] --> Enum[初始列舉]
    App --> Watch[事件監控]

    Enum -->|讀取屬性與拓樸| Sysfs["/sys/bus/usb/devices/"]
    Enum -->|需要 I/O 時| Libusb[libusb 1.0]
    Libusb -->|列舉| Sysfs
    Libusb -->|I/O| Usbfs["/dev/bus/usb/BBB/DDD"]

    Watch -->|首選| Sddev[sd-device / libudev monitor]
    Watch -->|嵌入式備援| Netlink["NETLINK_KOBJECT_UEVENT"]

    Sddev -->|add / remove| App
    Netlink -->|add / remove| App

    App -->|需要穩定名稱或權限| Rules["udev rules"]
    Rules --> Sysfs
```

**決策指引**：

1. **純粹要顯示 USB 資訊與樹狀圖** → 直接讀 sysfs；這是 `lsusb -t` 的作法，免特權且最可靠[^lsusbt]。
2. **需要跨平台或要做裝置 I/O** → 使用 libusb；列舉與熱插拔皆已封裝，但記得結合 `bus_number` 與 `port_numbers` 形成唯一識別[^libusb113]。
3. **只需事件驅動且環境有 systemd** → 使用 `sd-device`（新專案）或 libudev monitor[^libudev]。
4. **無 systemd 的嵌入式環境** → 直接使用 netlink，但務必處理 `ENOBUFS` 與 `SEQNUM` 缺口[^libushotplug2]。
5. **需要非 root 存取或穩定裝置節點** → 撰寫 udev rules，優先以 `ID_PATH` 或 `ATTRS{serial}` 匹配[^udevman][^archudev]。

**語言綁定補充**：Python 可用 pyudev（libudev 綁定）做監控[^pyudev]、用 pyusb（透過 ctypes 載入 libusb）做 I/O[^pyudev]；C/GTK 生態可用 libgudev，其為 libudev 的 GObject 薄包裝，並以 GLib 主迴圈監看 netlink fd[^gudev]。注意 Qt 本身**沒有**內建 USB 監控類別，常見第三方的 QDeviceWatcher 是直接使用原始 netlink（在 udev 處理完成前即收到事件，較不安全）[^gudev]。

[^pyudev]: pyudev Project. (n.d.). *pyudev API documentation*. Retrieved 2026-11-12, from https://pyudev.readthedocs.io/en/latest/api/pyudev.html
[^gudev]: GNOME Project. (n.d.). *GUdevClient — libgudev*. Retrieved 2026-11-12, from https://gnome.pages.gitlab.gnome.org/libgudev/libgudev/GUdevClient.html

---

## 5. 結論

對「需要可靠取得 USB 資訊與拓樸的 Linux 應用程式」而言，**答案是組合而非單一介面**：

- **可靠性最高的資訊來源是 sysfs**，因為它是核心驅動模型的一部分，也是唯一原生編碼實體拓樸的介面；`lsusb -t` 即以此實作[^lsusbt]。
- **事件通知應使用 libudev / sd-device**（有 systemd 時）或**原始 netlink**（嵌入式），而非輪詢[^libudev][^netlink7]。
- **libusb 是兼顧跨平台與 I/O 的首選函式庫**，其 Linux 實作本就以 sysfs 列舉、以 udev/netlink 監控[^libusbsrc]。
- **避開** `/sbin/hotplug` 與以 debugfs 作為主要介面的作法[^kernusb]。
- **小心穩定性陷阱**：匯流排編號會變動，穩定識別須結合「匯流排＋埠鏈」或使用 udev 的 `ID_PATH`[^archudev][^pathid]。

---

## 參考文獻

- ArchWiki contributors. (n.d.). *Udev — ArchWiki*. Retrieved 2026-11-12, from https://wiki.archlinux.org/title/Udev
- GNOME Project. (n.d.). *GUdevClient — libgudev*. Retrieved 2026-11-12, from https://gnome.pages.gitlab.gnome.org/libgudev/libgudev/GUdevClient.html
- Kerrisk, M. (n.d.). *netlink(7) — Linux manual page*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man7/netlink.7.html
- Kroah-Hartman, G. (n.d.). *lsusb-t.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/gregkh/usbutils/master/lsusb-t.c
- libusb Project. (n.d.). *libusb/libusb* [Repository]. GitHub. Retrieved 2026-11-12, from https://github.com/libusb/libusb
- libusb Project. (n.d.). *libusb API documentation*. Retrieved 2026-11-12, from https://libusb.sourceforge.io/api-1.0/libusb_api.html
- libusb Project. (n.d.). *libusb/os/linux_usbfs.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/libusb/libusb/master/libusb/os/linux_usbfs.c
- libusb Project. (n.d.). *Port numbers are not unique across buses (Issue #113)*. GitHub. Retrieved 2026-11-12, from https://github.com/libusb/libusb/issues/113
- pyudev Project. (n.d.). *pyudev API documentation*. Retrieved 2026-11-12, from https://pyudev.readthedocs.io/en/latest/api/pyudev.html
- Rosen, N. (n.d.). *Hardware hotplug events on Linux, the gory details*. Arcane Nibble. Retrieved 2026-11-12, from https://arcanenibble.com/hardware-hotplug-events-on-linux-the-gory-details.html
- systemd Project. (n.d.). *libudev*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/libudev.html
- systemd Project. (n.d.). *udev*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/udev.html
- systemd Project. (n.d.). *udev-builtin-path_id.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://github.com/systemd/systemd/blob/main/src/udev/udev-builtin-path_id.c
- systemd Project. (2023). *ID_PATH collision between USB 2.0 and USB 3.0 devices (Issue #19406)*. GitHub. Retrieved 2026-11-12, from https://github.com/systemd/systemd/issues/19406
- The Linux Kernel Organization. (n.d.). *sysfs-bus-usb*. Retrieved 2026-11-12, from https://www.kernel.org/doc/Documentation/ABI/stable/sysfs-bus-usb
- The Linux Kernel Organization. (n.d.). *USB support — The Linux Kernel documentation*. Retrieved 2026-11-12, from https://www.kernel.org/doc/html/latest/driver-api/usb/usb.html
- The Linux Kernel Organization. (n.d.). *usbmon — The Linux Kernel documentation*. Retrieved 2026-11-12, from https://www.kernel.org/doc/html/latest/usb/usbmon.html
- USBGuard Project. (n.d.). *USBGuard*. Retrieved 2026-11-12, from https://usbguard.github.io/
