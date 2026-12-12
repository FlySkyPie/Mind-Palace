# 嵌入式 Linux 開發中自行掛載外接硬碟 vs. udisks2 / GNOME AutomountManager

> 檢索日期：2026-12-11

## 摘要 (TL;DR)

在嵌入式 Linux 開發中，**應用程式或系統自行負責掛載外接區塊裝置（USB 隨身碟、外接硬碟、SD 卡）不僅常見，而且在絕大多數情境下是預設做法**。桌面環境導向的自動掛載堆疊（udisks2、GNOME Shell 的 `AutomountManager`、GVfs）被刻意排除在外，原因包括相依性過重、綁定 D-Bus/polkit/使用者工作階段（session）、以及官方文件明言它「可能不適合第三方應用程式」[^udisks-audience]。

同時，嵌入式生態系普遍**自建或採用輕量的自動掛載方案**：udev 規則呼叫腳本、systemd 服務、systemd-mount、BusyBox mdev，甚至是在 C 程式裡直接呼叫 `mount(2)` 系統呼叫。OpenWrt（`block-mount`/`fstools`/`procd`）、Buildroot（`usbmount`）、Android（`vold`）、Automotive Grade Linux（Yocto/OpenEmbedded）等都是這個模式的實例，且**沒有任何一個使用 udisks2**[^openwrt-block][^buildroot-usbmount][^android-vold][^agl]。

換句話說，這不是「偏門技巧」，而是嵌入式圈子的主流工程慣例。

---

## 一、背景：被「排除」的兩套機制究竟是什麼

要理解為何嵌入式開發者刻意繞開它們，得先釐清這兩套機制的定位。

### 1.1 udisks2

udisks2 是一個儲存裝置守護行程（`udisksd`），實作 D-Bus 介面以查詢與操作儲存裝置，權限透過 polkit 管理，並隨附命令列工具 `udisksctl`[^udisks-archwiki]。它的依賴鏈相當長：D-Bus、polkit、logind/elogind 等[^udisks-gentoo]。

最關鍵的是 udisks 官方 man page 的 **AUDIENCE** 段落，白紙黑字寫出它的設計對象與限制[^udisks-audience]：

> The intended audience of udisks include operating system developers working on the higher-level parts of the operating system, for example the desktop shell (such as GNOME) and disk management applications.
>
> ... **it may not be an appropriate dependency for third party applications.** ...
> if an application does not want to tie itself to a specific version of the operating system, it should not use udisks.

同一段還建議應用程式改用更低階、生命週期更長的 API，例如 sysfs、libudev、`/proc/self/mountinfo` 與 util-linux[^udisks-audience]。這等於官方親自勸退「把 udisks 當底層依賴」的用法。

### 1.2 GVfs 的 udisks2 Volume Monitor 與 GNOME AutomountManager

在 GNOME 生態中，真正把「使用者介面顯示哪些磁碟、媒體、掛載點」串起來的是 GVfs 的 `gvfs-udisks2-volume-monitor` 行程，GNOME Shell、Nautilus 等透過 GLib API 取用其資訊[^gvfs-whatisshown]。GNOME Shell 內的 `AutomountManager` 則是頂層的行為觸發器：它連上 `Gio.VolumeMonitor` 的 `volume-added`/`drive-connected` 等訊號，檢查 GSettings 的 `org.gnome.desktop.media-handling` `automount` 開關、工作階段抑制旗標（`GNOME_SESSION_AUTOMOUNT_INHIBIT`）、volume 是否可掛載，然後在插入時自動掛載，並處理加密 volume 的密碼重問、裝置插拔音效等[^gnome-automount]。

換言之，`AutomountManager` 是**桌面體驗層**的東西：它預設「有一個已登入的圖形化使用者工作階段」。在無人操作的嵌入式裝置上，這個前提根本不成立。

```mermaid
flowchart TD
    A[插入 USB 裝置] --> B{誰負責掛載?}
    B -->|桌面環境| C[核心 uevent]
    C --> D[GVfs udisks2 volume monitor]
    D --> E[GNOME Shell AutomountManager]
    E --> F[udisksd 經 D-Bus/polkit 掛載]
    B -->|嵌入式常見做法| G[核心 uevent]
    G --> H[udev / mdev / procd]
    H --> I[自建腳本或 daemon 呼叫 mount]
    I --> J[掛載點由應用程式決定]
```

---

## 二、為何嵌入式開發不用 udisks2 / AutomountManager

綜合多份文件與討論，可歸納為五個理由：

| 面向 | udisks2 / GNOME 堆疊 | 嵌入式需求 |
| --- | --- | --- |
| **相依性** | 需 D-Bus、polkit、logind/elogind、libblockdev 等[^udisks-gentoo] | 追求最小 rootfs，常只有 BusyBox[^buildroot-manual] |
| **工作階段模型** | 綁定單一使用者 session 與 polkit 授權[^udisks-archwiki] | 常無圖形 session，開機即服務 |
| **官方定位** | 明言可能不適合第三方應用[^udisks-audience] | 需要穩定、可長期維護的底層依賴 |
| **建置系統支援** | Buildroot/OpenWrt 預設清單中不存在[^buildroot-manual][^openwrt-block] | 建置系統推薦 devtmpfs / mdev / eudev 分層[^buildroot-manual] |
| **掛載策略** | 以使用者體驗為中心（自動、通知、音效）[^gnome-automount] | 以資料完整性、固定路徑、電源中斷復原為中心 |

尤其 Buildroot 手冊明確建議「從 devtmpfs-only 開始，需要使用者空間被通知裝置增減時再考慮 devtmpfs + mdev」，並指 systemd「帶來相當多的大型相依（dbus、udev 等）」[^buildroot-manual]。整份手冊與 OpenWrt 官方文件中都**沒有 udisks2 的位置**[^buildroot-manual][^openwrt-block]。

此外，udisks 開發者本人在 issue 中也承認，為符合「企業級」需求而降低 I/O 負載是持續目標，因為大型系統上的自動探測容易觸發讀取錯誤[^udisks-issue589]；另一個 open issue 更指出 udisks 對 mount namespace 毫無感知[^udisks-issue1439]。這些都在嵌入式／容器化情境下構成實際障礙。

---

## 三、嵌入式生態系實際使用的做法

下圖與後續小節整理「自行掛載」的各種常見實作層次，從最手工到最整合。

```mermaid
flowchart LR
    subgraph 手工層
        M1["mount(2) 系統呼叫<br/>C 程式直接掛載"]
        M2["/etc/fstab + mount -a<br/>init 腳本"]
    end
    subgraph 事件驅動層
        U1[udev 規則 RUN+= 呼叫腳本]
        U2[udev 觸發 systemd service]
        U3[udev + systemd-mount]
        V1[BusyBox mdev + 腳本]
        P1[procd /hotplug.d/block]
    end
    subgraph 發行版整合層
        O1["OpenWrt: fstools + block-mount"]
        O2["Buildroot: usbmount 套件"]
        O3["Android: vold"]
    end
```

### 3.1 直接 `mount(2)` 系統呼叫或 `/bin/mount`

在資源最受限、或需要把掛載與應用邏輯緊密綁定的場合，程式直接呼叫底層掛載是常見選擇。Stack Overflow 上「Mount USB drive in linux with C」是高流量問題，而「C program to detect USB drive in Linux」的提問者正是一位嵌入式開發者（Angstrom 系統，需在 USB 插入時自動複製資料）[^so-mount-c][^so-detect-c]。

值得注意的是，直接呼叫 `mount` 在現代 udev 環境下有陷阱，詳見第四節。

### 3.2 udev 規則 + 腳本（最普及的模式）

以 udev 監聽區塊裝置事件、再執行掛載腳本，是嵌入式與極簡系統最常見的形式，橫跨 Yocto、Buildroot、Debian 系：

- **Buildroot 的 `usbmount` 套件**（Debian 系來源，GitHub 上 295 stars / 97 forks）以 udev 規則呼叫掛載腳本，掛載點為 `/media/usb0`–`/media/usb7`，README 自稱是「獨立於桌面環境的輕量方案」[^usbmount-repo]。Buildroot 的 Kconfig 顯示它相依於 `BR2_PACKAGE_HAS_UDEV` 與 `lockfile-progs`，且有兩個 patch：修正 udev 規則比對、改用 udev 環境變數取代 `blkid`[^buildroot-usbmount]。
- **`udev-media-automount`**（145 stars / 69 forks）README 直白寫道：本專案是給「不想或無法執行 udisks2 守護行程的簡單系統（udisks2 是為 GNOME/KDE 桌面設計，在純命令列環境下設定起來令人挫折）」使用的[^udev-media-automount]。
- **OpenWrt** 社群亦廣泛以 `/etc/hotplug.d/block/` 腳本呼叫 `/bin/mount`（例如以 UUID 掛載的 gist 範例）[^openwrt-gist]。
- **Yocto 郵件論壇**多次出現 USB 自動掛載議題：2014 年有開發者回報切換 init 系統後 USB 不再自動掛載、`/dev/disk` 不存在[^yocto-2014]；2016 年有 read-only rootfs 情境下的討論，開發者在 udev 自動掛載腳本把掛載點指到 `/media` 後，改用 tmpfs 覆蓋 `/media` 來繞過唯讀限制[^yocto-2016]。
- **udev 規則 + systemd 服務**：另一種做法是 udev 只負責觸發 `systemctl start`，由 systemd service 執行長時間存活的掛載邏輯[^andrea-fortuna]。

### 3.3 udev + `systemd-mount`（systemd 陣營的建議解）

對於採用 systemd 的嵌入式系統，systemd 專案建議以 `systemd-mount` 取代在 udev 規則中直接呼叫 `mount`。它會建立暫時性的 `.mount`/`.automount` 單元，交由 service manager 排程，可自動帶入相依（父掛載、fsck）並支援 automount 邏輯[^systemd-mount]。systemd 手冊提供標準 udev 規則範例[^systemd-mount]：

```
ACTION=="add", SUBSYSTEMS=="usb", SUBSYSTEM=="block", ENV{ID_FS_USAGE}=="filesystem", \
    RUN{program}+="/usr/bin/systemd-mount --no-block --automount=yes --collect $devnode"
```

systemd 主要開發者 Lennart Poettering 在 issue 中明確表示：「Really, consider using the 'systemd-mount' tool instead...」[^systemd-issue]。

### 3.4 BusyBox mdev（最精簡的嵌入式）

在只有 BusyBox、沒有 udev 的極簡系統（如 4MB flash 路由器），Gentoo Wiki 與 Timesys 的 HOWTO 都示範以 mdev 為裝置管理員，透過 `/etc/mdev.conf` 規則在區塊裝置增減時執行 shell 腳本，腳本內部再呼叫 `mount`/`umount`[^gentoo-mdev][^timesys-mdev]。Gentoo Wiki 也直言這類文件「都假設只有一個使用者，即 root」[^gentoo-mdev]，正好反映嵌入式單一用途的現實。

### 3.5 發行版層級的整合方案

| 平台 | 機制 | 是否用 udisks2 | 來源 |
| --- | --- | --- | --- |
| **OpenWrt** | `fstools`/`block-mount` 提供 `block` 工具（`info`/`mount`/`umount`/`detect`/`hotplug`），`procd` 執行 `/etc/hotplug.d/block/` 腳本（`10-swap`、`20-fsck`、`40-mount`），UCI `/etc/config/fstab` 設定，`blockd` 提供 autofs。官方套件庫中沒有 udisks2 | 否 | [^openwrt-block][^openwrt-fstab][^openwrt-hotplug] |
| **Buildroot** | 提供 `usbmount` 套件（udev 規則 + 腳本）；手冊建議 devtmpfs → mdev → eudev 分層，systemd 為選項 | 否（`udisks` 套件存在但極重、非預設） | [^buildroot-manual][^buildroot-usbmount] |
| **Android** | `vold` 守護行程直接開 `NETLINK_KOBJECT_UEVENT` socket 接收核心 uevent，`VolumeManager` 自行分類與管理，`PublicVolume::doMount()` 直接呼叫檔案系統掛載 | 否 | [^android-vold] |
| **AGL (Automotive Grade Linux)** | 以 Yocto/OpenEmbedded 建置，採 udev + systemd 單元與自訂 init 腳本 | 否 | [^agl] |
| **Yocto / Bootlin 教材** | Bootlin 的嵌入式系統開發課程直接在 `/etc/init.d/rcS` 啟動腳本中以 `mount` 指令掛載 proc/sys/tmpfs 與資料分割，教材中極少使用 `/etc/fstab` | 否 | [^bootlin] |

Android 的 `vold` 特別值得一提：它一方面是「自行掛載」哲學的極致（連 uevent 都自己接），另一方面也處理 mount namespace 與執行期權限的複雜度[^android-vold][^android-storage]，顯示自建方案雖可行，但要做到完整仍需相當投入。

Yocto 方面，針對唯讀 rootfs 的資料分割掛載，官方文件說明需把寫入導向 `/tmp`、`/var/run` 等可寫目錄[^yocto-rofs]，社群亦發展出 `volatile-binds`（以 overlayfs/bind mount 疊上可寫目錄）與 `meta-readonly-rootfs-overlay` 等層[^yocto-rofs-community]。

---

## 四、關鍵陷阱：為何「不要」直接在 udev 規則裡呼叫 `mount`

這點在 ArchWiki 有清楚說明，且對自行掛載的嵌入式開發者非常重要。直接在 udev 規則呼叫 `mount` 有兩個問題[^arch-udev]：

1. systemd 預設以獨立 mount namespace 執行 `systemd-udevd.service`，導致從 udev 掛載的檔案系統**對系統其餘部分不可見**。
2. 即使修掉 namespace 問題，**udev 啟動的行程會在數秒後被殺掉**；對 FUSE 檔案系統（如 NTFS-3G）而言，這會造成存取時出現 `Transport endpoint not connected` 錯誤。

ArchWiki 列出的可行替代方案為：(a) 由 udev 規則啟動自訂 systemd service，讓 service 執行長時間存活的行程；(b) 使用 `systemd-mount`（systemd 開發者推薦）；(c) 使用 udisks/udiskie 等套件（但「設計給單一使用者 session」）[^arch-udev]。

> 這個陷阱的意涵是：**「自行掛載」是對的方向，但實作方式必須正確**。在傳統 sysvinit、BusyBox init 或非 namespace 化的 udev 環境（含 eudev、mdev）下，udev/mdev 規則中呼叫 `mount` 通常仍可運作；但在 systemd 環境中，應改用 systemd service 或 systemd-mount，否則會踩到上述兩個坑。

---

## 五、這到底有多常見？綜合評估

| 調查角度 | 觀察結果 |
| --- | --- |
| 建置系統與發行版 | OpenWrt、Buildroot、AGL 均內建自建掛載機制，官方文件中不見 udisks2[^openwrt-block][^buildroot-manual][^agl] |
| 商用產品 | Android、NAS（Synology/QNAP 自建儲存堆疊）、數位看板／kiosk 皆自行掛載[^android-vold] |
| 社群專案 | 存在多個專門「不使用 udisks2」的輕量自動掛載專案（usbmount 295 stars、udev-media-automount 145 stars）[^usbmount-repo][^udev-media-automount] |
| 教學教材 | Bootlin 嵌入式 Linux 課程以自建 init 腳本掛載為主軸[^bootlin] |
| 開發者問答 | Stack Overflow / Unix SE 上大量「如何在 C 或極簡系統中掛載 USB」的問題與「用 mdev 取代 udev」的建議[^so-mount-c][^unix-se-136404] |

結論：在嵌入式 Linux 中，**自行掛載外接儲存是主流且被視為正常工程實務**；相對地，倚賴 udisks2/GNOME AutomountManager 反而是少數（通常只出現在「把桌面發行版縮小化」的專案，或同時保留圖形介面的裝置）。

---

## 六、實務決策建議

```mermaid
flowchart TD
    S[需要掛載外接儲存] --> Q1{系統有無 systemd?}
    Q1 -->|有| Q2{需要 automount 與 fsck?}
    Q2 -->|是| A1[udev 規則 + systemd-mount]
    Q2 -->|否| A2[udev 規則觸發自訂 systemd service]
    Q1 -->|無, 有 udev| A3[udev 規則呼叫自建腳本]
    Q1 -->|只有 BusyBox| A4[mdev.conf + 腳本]
    S --> Q3{掛載點是否固定/開機即需?}
    Q3 -->|是| A5[/etc/fstab + 啟動腳本 mount -a/]
    Q3 -->|由應用程式決定| A6[程式內 mount 2 系統呼叫]
```

要點歸納：

1. **明確避開 udisks2/GVfs**，除非你就是要做桌面體驗；官方文件本身即勸退第三方依賴[^udisks-audience]。
2. **systemd 環境優先用 `systemd-mount` 或 systemd service**，切勿在 udev 規則直接 `mount`[^arch-udev][^systemd-mount]。
3. **BusyBox/無 udev 環境用 mdev** 搭配腳本[^gentoo-mdev][^timesys-mdev]。
4. **需要發行版級整合可直接沿用 OpenWrt `block-mount` 或 Buildroot `usbmount`**，避免重造輪子[^openwrt-block][^buildroot-usbmount]。
5. **唯讀 rootfs 情境**要特別規劃可寫目錄與資料分割[^yocto-rofs]。

---

## 七、來源評估 (Critical Reflection)

- **官方一手文件的可信度高**：udisks 的 AUDIENCE 段落、systemd-mount man page、ArchWiki udev 頁、Buildroot 手冊、OpenWrt 技術文件、Android 原始碼均屬權威來源，本報告的核心論點主要建立於此。
- **社群專案 (usbmount、udev-media-automount) 屬二手中介**：其 star 數與 README 陳述可作為「此類需求普遍存在」的證據，但專案本身成熟度不一。其中 `usbmount` 最後一次提交為 2018 年[^usbmount-repo]、`ahostetler300/usb-automount` 為 0 stars 的 fork[^usb-automount-fork]，顯示部分方案維護活躍度偏低，採納前應評估。
- **Stack Overflow / Unix SE 屬社群意見**：可反映開發者實務習慣，但個別答案品質參差，且本次檢索中部分問答頁面因反爬蟲機制無法取得完整投票數與日期，引用時已標注此限制。
- **OpenWrt 與部分 wiki 內容是透過網頁存檔 (web.archive.org) 取得**：因原站點有反自動化機制，內容時點可能與最新版本有落差，但所述架構（fstools/block-mount/procd）在近期版本仍成立[^openwrt-block]。
- **未發現任何權威來源主張「嵌入式應使用 udisks2」**；相反的，多個獨立來源（GNOME 自身文件、Buildroot、OpenWrt、systemd 開發者）一致呈現「避開桌面掛載堆疊」的立場，構成交叉印證 (corroboration)。

---

## 參考文獻

[^udisks-audience]: storaged project. (n.d.). *udisks(8) — the udisks manual, AUDIENCE section*. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/udisks.8.html

[^udisks-archwiki]: ArchWiki. (n.d.). *Udisks*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Udisks

[^udisks-gentoo]: Gentoo Wiki. (n.d.). *Udisks*. Retrieved 2026-12-11, from https://wiki.gentoo.org/wiki/Udisks

[^gvfs-whatisshown]: GNOME Project. (n.d.). *gvfs/monitor/udisks2/what-is-shown.txt*. Retrieved 2026-12-11, from https://gitlab.gnome.org/GNOME/gvfs/-/blob/master/monitor/udisks2/what-is-shown.txt

[^gnome-automount]: GNOME Project. (n.d.). *gnome-shell/js/ui/components/automountManager.js*. Retrieved 2026-12-11, from https://github.com/GNOME/gnome-shell/blob/main/js/ui/components/automountManager.js

[^udisks-issue589]: storaged-project. (n.d.). *Performance concerns for large systems (Issue #589)*. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/udisks/issues/589

[^udisks-issue1439]: storaged-project. (n.d.). *How is udisksctl expected to work with mount namespaces? (Issue #1439)*. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/udisks/issues/1439

[^buildroot-manual]: Buildroot. (n.d.). *The Buildroot user manual (Section 6.2 /dev management, Section 6.3 init system, Section 18.2.6 Dependencies on udev)*. Retrieved 2026-12-11, from https://buildroot.org/downloads/manual/manual.html

[^buildroot-usbmount]: Buildroot. (n.d.). *package/usbmount/Config.in and usbmount.mk*. Retrieved 2026-12-11, from https://github.com/buildroot/buildroot/tree/master/package/usbmount

[^openwrt-block]: OpenWrt. (n.d.). *Mounting block devices (block_mount)*. Retrieved 2026-12-11, from https://openwrt.org/docs/techref/block_mount

[^openwrt-fstab]: OpenWrt. (n.d.). *Fstab configuration*. Retrieved 2026-12-11, from https://openwrt.org/docs/guide-user/storage/fstab

[^openwrt-hotplug]: OpenWrt. (n.d.). *Hotplug*. Retrieved 2026-12-11, from https://openwrt.org/docs/guide-user/base-system/hotplug

[^openwrt-gist]: lanceliao. (n.d.). *Auto mount USB storage device by uuid on OpenWrt* [Gist]. GitHub. Retrieved 2026-12-11, from https://gist.github.com/lanceliao/455687b8e9780d8e487d

[^usbmount-repo]: R. Brito. (2018). *rbrito/usbmount* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/rbrito/usbmount

[^udev-media-automount]: F. Carmona Varo. (2023). *Ferk/udev-media-automount* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/Ferk/udev-media-automount

[^usb-automount-fork]: ahostetler300. (n.d.). *usb-automount* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/ahostetler300/usb-automount

[^gentoo-mdev]: Gentoo Wiki. (n.d.). *Mdev/Automount USB*. Retrieved 2026-12-11, from https://wiki.gentoo.org/wiki/Mdev/Automount_USB

[^timesys-mdev]: Timesys. (n.d.). *HOWTO: Automount USB using mdev*. LinuxLink. Retrieved 2026-12-11, from https://linuxlink.timesys.com/docs/wiki/engineering/HOWTO_Automount_USB_using_mdev

[^andrea-fortuna]: A. Fortuna. (2019, June 26). *Automount USB devices on Linux using UDEV and Systemd*. Retrieved 2026-12-11, from https://www.andreafortuna.org/2019/06/26/automount-usb-devices-on-linux-using-udev-and-systemd/

[^systemd-mount]: systemd project. (n.d.). *systemd-mount(1) — Establish and destroy transient mount or auto-mount points*. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/latest/systemd-mount.html

[^systemd-issue]: systemd project. (n.d.). *Recommendation to use systemd-mount for automounting (Issue #11982, comment by L. Poettering)*. GitHub. Retrieved 2026-12-11, from https://github.com/systemd/systemd/issues/11982

[^arch-udev]: ArchWiki. (n.d.). *udev — Mounting drives in rules*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Udev

[^yocto-2014]: Yocto Project. (2014, March). *USB automount not working on target (yocto mailing list)*. Retrieved 2026-12-11, from https://docs.yoctoproject.org/pipermail/yocto/2014-March/018822.html

[^yocto-2016]: Yocto Project. (2016, June). *Mounting USB with read-only rootfs (yocto mailing list)*. Retrieved 2026-12-11, from https://docs.yoctoproject.org/pipermail/yocto/2016-June/030620.html

[^yocto-automount]: M. Ozcelikors. (n.d.). *yocto-automount* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/mozcelikors/yocto-automount

[^yocto-rofs]: Yocto Project. (n.d.). *Creating a read-only root filesystem*. Retrieved 2026-12-11, from https://docs.yoctoproject.org/dev-manual/read-only-rootfs.html

[^yocto-rofs-community]: M. Folkesson. (n.d.). *meta-readonly-rootfs-overlay*. Retrieved 2026-12-11, from https://www.marcusfolkesson.se/blog/meta-readonly-rootfs-overlay/

[^android-vold]: Android Open Source Project. (n.d.). *system/vold (NetlinkManager.cpp, VolumeManager.cpp, PublicVolume.cpp)*. Retrieved 2026-12-11, from https://android.googlesource.com/platform/system/vold/

[^android-storage]: Android Open Source Project. (n.d.). *Storage — permissions and traditional storage*. Retrieved 2026-12-11, from https://source.android.com/docs/core/storage

[^agl]: Automotive Grade Linux. (n.d.). *AGL documentation (Master)*. Retrieved 2026-12-11, from https://docs.automotivelinux.org/en/master/

[^bootlin]: Bootlin. (n.d.). *Embedded Linux system development training materials (sysdev-block-filesystems, sysdev-tinysystem labs)*. GitHub. Retrieved 2026-12-11, from https://github.com/bootlin/training-materials

[^so-mount-c]: Stack Overflow. (n.d.). *Mount USB drive in Linux with C*. Retrieved 2026-12-11, from https://stackoverflow.com/questions/10458549/mount-usb-drive-in-linux-with-c

[^so-detect-c]: Stack Overflow. (n.d.). *C program to detect USB drive in Linux*. Retrieved 2026-12-11, from https://stackoverflow.com/questions/44899558/c-program-to-detect-usb-drive-in-linux

[^unix-se-136404]: Unix & Linux Stack Exchange. (2014, June 11). *Automounting with udev takes too much time*. Retrieved 2026-12-11, from https://unix.stackexchange.com/questions/136404/automounting-with-udev-takes-too-much-time
