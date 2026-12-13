# udev：Linux 的使用者空間裝置管理員

## 摘要

**udev**（全名為 *userspace /dev*，即「使用者空間的 `/dev`」）是 Linux 核心的裝置管理員（device manager）與裝置 API 集合[^wiki-udev]。它的主要工作是動態管理 `/dev` 目錄下的裝置節點（device node），並處理硬體裝置被加入或移除時核心所發出的使用者空間事件，其中也包含某些裝置所需的韌體（firmware）載入[^wiki-udev]。udev 由 Greg Kroah-Hartman 與 Kay Sievers 開發，於 2003 年 11 月首次釋出[^wiki-udev]，並且是 devfsd 與 hotplug 的後繼者[^wiki-udev]。自 2012 年 4 月起，udev 的程式碼被合併進 systemd 原始碼樹，成為 systemd 套件的一部分[^wiki-udev]。

---

## 一、udev 是什麼？

### 1.1 定義

維基百科對 udev 的定義為：

> 「**udev**（userspace /dev）是 Linux 核心的裝置管理員與裝置 API 集合。作為 devfsd 與 hotplug 的後繼者，udev 主要負責管理 `/dev` 目錄下的裝置節點。與此同時，udev 也處理硬體裝置被加入系統或從系統移除時所發出的所有使用者空間事件，其中包含某些裝置所需的韌體載入。」[^wiki-udev]

Arch Linux Wiki 則從「事件處理」的角度描述它：

> 「udev（user space `/dev`）是一套使用者空間系統，讓作業系統管理者能為事件註冊使用者空間的處理程式（handler）。udev 守護行程所接收的事件，主要來自 Linux 核心針對周邊裝置的實體事件而產生。」[^arch-udev]

> 「因此，udev 的主要目的是對周邊偵測與熱插拔（hot-plugging）做出反應，其中包含將控制權交還核心的動作，例如載入核心模組或裝置韌體。這類偵測的另一個環節，是調整裝置權限，使其能被非 root 使用者與群組存取。udev 透過新增、建立符號連結（symlink）與重新命名來管理 `/dev` 目錄下的裝置節點。」[^arch-udev]

### 1.2 udev 的三個組成部分

根據維基百科，整體的 udev 可分為三個部分[^wiki-udev]：

| 組成部分 | 角色說明 |
|---|---|
| **libudev** | 函式庫，允許程式存取裝置資訊；於 systemd 183 起被納入 systemd 軟體組合[^wiki-udev] |
| **udevd**（現稱 `systemd-udevd`） | 使用者空間守護行程，管理虛擬的 `/dev`[^wiki-udev] |
| **udevadm** | 命令列管理工具，用於診斷與除錯[^wiki-udev] |

換句話說，`libudev` 提供程式化的 API、`udevd` 負責接收事件並採取行動、`udevadm` 則是使用者除錯與查詢裝置資訊的主要工具。

---

## 二、udev 如何與核心協作

udev 並非憑空運作，它依賴核心提供的三項機制：**uevent（核心事件）**、**netlink socket（通訊通道）** 與 **sysfs（裝置屬性）**。以下分別說明。

### 2.1 uevent 與 netlink socket

當硬體狀態改變（裝置插入、移除或狀態變化）時，核心會偵測到該事件，並透過 **netlink socket** 將事件送給 udev。維基百科說明：

> 「系統透過 netlink socket 接收來自核心的呼叫。較早期的版本則是使用 hotplug，為了此目的而在 `/etc/hotplug.d/default` 中加入指向自身的連結。」[^wiki-udev]

> 「udevd 是一個以守護行程形式在 Linux 系統上運行的通用裝置管理員，它（透過 netlink socket）監聽核心在裝置初始化或裝置被移出系統時所送出的 uevent。」[^wiki-udev]

系統手冊頁（`udev(7)`）也描述相同的流程：

> 「udev 守護行程 `systemd-udevd.service(8)` 在裝置被加入系統、從系統移除，或改變其狀態時，直接從核心接收裝置 uevent。」[^udev-man]

### 2.2 uevent 的動作類型

Arch Linux Wiki 列出了 udev 規則可以比對的八種動作類型[^arch-udev]：

- **add / remove** — 當 `/dev/` 中的裝置節點被建立或移除時[^arch-udev]。
- **bind / unbind** — 當驅動程式被附加到裝置或從裝置卸離時[^arch-udev]。
- **change** — 僅由驅動程式在「裝置狀態改變」時手動發出，本身沒有標準意義[^arch-udev]。
- **offline** — 當裝置（通常是記憶體或 CPU）被鎖定以進行熱插拔移除時[^arch-udev]。
- **online** — 當先前離線的裝置被解除鎖定時[^arch-udev]。
- **move** — 當裝置（通常是網路介面）被重新命名時[^arch-udev]。

關於 `change` 動作，Arch Wiki 特別說明：

> 「change 動作有些特別，因為並非所有驅動程式都以相同方式使用它，甚至根本不用。change 事件只會因為驅動程式手動發出 `KOBJ_CHANGE` 類型的使用者空間事件（即 uevent）而產生。這通常代表該裝置『發生了某件事』，但需要額外資訊才能判斷究竟是什麼。」[^arch-udev]

### 2.3 sysfs

**sysfs**（通常掛載於 `/sys`）是核心的裝置屬性樹，將每個裝置的資訊（子系統、廠商、型號、序號、實體位置等）以檔案與目錄形式公開。udev 會讀取 sysfs 中的裝置屬性來做比對判斷。Arch Linux Wiki 明確連結了兩者：

> 「裝置屬性在 udev 規則中以 `ATTR{my_attr}=="..."`（父裝置則為 `ATTRS{my_attr}=="..."`）表示，並對應到 `udevadm info --attribute-walk` 所顯示的所有裝置資訊；這些資訊是透過 sysfs 公開的，而 sysfs 則暴露了核心用來追蹤裝置狀態的『kobject』類別資訊。」[^arch-udev]

因此整體鏈路可歸納為：**核心 → sysfs（裝置屬性）＋ netlink（uevent）→ udevd → 對 `/dev` 採取行動**。

### 2.4 核心官方文件對 udev 的定位

Linux 核心自身文件並不鼓勵使用者空間程式直接存取 sysfs，而是建議改用 udev 這類抽象層。核心文件《Rules on how to access information in sysfs》明確指出：

> 「核心所匯出的 sysfs 暴露了核心內部的實作細節，且依賴於核心內部的結構與佈局。核心開發者已達成共識：Linux 核心不提供穩定的內部 API。因此，sysfs 介面有些部分可能無法跨核心版本保持穩定。為了把新核心版本破壞 sysfs 使用者的風險降到最低（這些使用者大多是低階的使用者空間程式），sysfs 的使用者必須遵循一些規則，以盡可能抽象的方式存取這個檔案系統。**目前的 udev 與 HAL 程式已實作了這些規則，我們鼓勵使用者在可能的情況下，改用這些程式所提供的抽象層，而非直接存取 sysfs。**」[^kernel-sysfs-rules]

核心文件也指出，Linux 現今已廣泛支援動態裝置編號，並可「使用 sysfs 與 udev（systemd）來處理命名需求」[^kernel-devices]。此外，在初始化記憶體磁碟（initrd）的流程中，若新根檔案系統要搭配 udev 使用，且其中沒有有效的 `/dev` 目錄，則「必須在呼叫 chroot 之前先初始化 udev，以提供 `/dev/console`」[^kernel-initrd]。

核心文件同時描述了 uevent 所攜帶的 `DEVPATH` 值，它與 sysfs 中的 devpath 性質相通：

> 「**devpath**（`/devices/pci0000:00/0000:00:1d.1/usb2/2-2/2-2:1.0`）——**等同於裝置建立與移除時，核心所送出事件中的 DEVPATH 值**；是該裝置在該時間點的唯一鍵；是核心指向裝置目錄、去掉開頭 `/sys` 後的路徑，且一律以斜線開頭。」[^kernel-sysfs-rules]

---

## 三、devtmpfs 與 `/dev`

在 udev 之前，傳統 Unix 系統的 `/dev` 是一組靜態檔案。udev 的關鍵差異在於它「動態地只提供系統上實際存在之裝置的節點」：

> 「有別於傳統 Unix 系統中 `/dev` 目錄的裝置節點是一組靜態檔案，Linux 的 udev 裝置管理員會動態地只提供系統上實際存在之裝置的節點。」[^wiki-udev]

不過，裝置節點的**建立**其實是由核心的 **devtmpfs** 負責，udev 則在其之上運作。Arch Wiki 說明裝置節點的預設狀態：

> 「當某個核心驅動程式初始化一個裝置時，裝置節點的預設狀態是擁有者為 `root:root`、權限為 `600`。除非驅動程式改變預設值，或使用者空間的 udev 規則改變權限，否則這會使一般使用者無法存取該裝置。」[^arch-udev]

由於 devtmpfs 由核心掌控，udev 並不能改變裝置節點的名稱，只能建立額外的符號連結、設定權限等。系統手冊頁指出：

> 「裝置節點的名稱無法由 udev 更改，只能建立額外的符號連結。」[^udev-man]

至於讓一般使用者存取裝置的現代建議做法，Arch Wiki 指出：

> 「在 systemd 系統上，現代建議的做法是使用 `MODE` 為 `660` 讓群組能使用裝置，然後附加一個名為 `uaccess` 的 `TAG`。這個特殊標籤會讓 udev 對裝置節點套用動態使用者 ACL，並與 `systemd-logind(8)` 協調，使裝置能供已登入的使用者使用。」[^arch-udev]

其範例規則如下[^arch-udev]：

```
ACTION!="remove", SUBSYSTEMS=="usb", ATTRS{idVendor}=="vendor_id", ATTRS{idProduct}=="product_id", MODE="0660", TAG+="uaccess"
```

---

## 四、udev 規則（rules）

udev 的核心運作邏輯是「比對規則、採取行動」。系統手冊頁說明：

> 「當守護行程接收到裝置事件時，它會將事件與其設定的一組規則進行比對，以識別該裝置。比對成功的規則可以提供額外的裝置資訊存入 udev 資料庫，或建立有意義的符號連結名稱。」[^udev-man]

### 4.1 規則檔案位置與優先順序

規則會從以下目錄讀取，並以字典序（lexicographic order）處理[^udev-man]：

- `/usr/lib/udev/rules.d`（系統規則）
- `/usr/local/lib/udev/rules.d`（系統規則）
- `/run/udev/rules.d`（揮發性的執行時期規則）
- `/etc/udev/rules.d`（本機管理規則，優先權最高）

> 「`/etc/` 中的檔案優先權最高；`/run/` 中的檔案優先於 `/usr/` 下同名的檔案。」[^udev-man]

規則檔必須以 `.rules` 為副檔名[^udev-man]。Arch Wiki 補充：

> 「udev 會自動偵測規則檔案的變更，因此變更會立即生效，不需要重新啟動 udev。不過，規則不會自動對已存在的裝置重新觸發。像是 USB 這類可熱插拔的裝置，可能需要重新插拔，或至少卸載再重新載入 `ohci-hcd` 與 `ehci-hcd` 核心模組，才能讓新規則生效。」[^arch-udev]

### 4.2 規則語法

每一行規則由鍵值對（key-value pair）組成，鍵可分為兩類[^udev-man]：

- **比對鍵（match keys）**：運算子為 `==`、`!=`；若全部比對成功，則規則被套用[^udev-man]。
- **賦值鍵（assignment keys）**：運算子為 `=`、`+=`、`-=`、`:=`[^udev-man]。

常見的鍵名稱包含 `ACTION`、`DEVPATH`、`KERNEL`、`NAME`、`SYMLINK`、`SUBSYSTEM`、`DRIVER`、`ATTR{filename}`、`ENV{key}`、`TAG`、`PROGRAM`、`RUN{type}`、`LABEL`、`GOTO`、`OPTIONS` 等[^udev-man]。

> 「比對成功的規則可以重新命名網路介面、新增指向裝置節點的符號連結，或執行指定程式作為事件處理的一部分。」[^udev-man]

此外，手冊頁特別警告：

> 「不允許啟動守護行程或其他長時間執行的程序；被 fork 出來的程序，無論是否脫離（detached），都會在事件處理結束後被無條件終止。」[^udev-man]

若確實需要從 udev 啟動長時間執行的程序，必須透過 `SYSTEMD_WANTS` 裝置屬性拉入一個 systemd 服務單元[^udev-man]。

---

## 五、udev 的歷史與演進

udev 的出現是為了取代三個先後被淘汰的機制：**devfs/devfsd**、**hotplug** 與 **HAL**。

### 5.1 取代 devfs

在 udev 之前，核心提供 **devfs**（device filesystem），由核心內部管理 `/dev`。Greg Kroah-Hartman 主張以 udev 取代 devfs，理由包括：

> 「udev 支援持久性裝置命名（persistent device naming），不依賴例如裝置插入系統的順序。」[^wiki-udev]

> 「udev 完全在使用者空間執行，相對於 devfs 的核心空間。其中一個結果是，udev 將命名策略移出核心，並且可以在節點建立之前，從裝置屬性執行任意程式來組出裝置名稱；在該處，整個過程是可中斷的，並以較低的優先權執行。」[^wiki-udev]

### 5.2 取代 hotplug

在 udev 之前，硬體事件由 **hotplug** 系統處理，而 udev 早期版本本身就使用了 hotplug 框架[^wiki-udev]。

### 5.3 取代 HAL

**HAL**（Hardware Abstraction Layer，硬體抽象層）曾被創造出來，用來在核心裝置事件之上提供更高階的抽象（以 D-Bus 做行程間通訊），但最終被 udev 本身取代[^wiki-udev]：

> 「HAL 曾被創造出來應對這些挑戰，但如今在大多數 Linux 發行版中已被棄用，其功能由 udevd 取代。」[^wiki-udev]

> 「到 2011 年中，HAL 已被大多數 Linux 發行版以及 KDE、GNOME、Xfce 等桌面環境棄用。先前由 HAL 承擔的功能，已被整合進 udev 本身，或轉移到諸如 udisks 與 upower 等獨立軟體。」[^wiki-udev]

在 udev 之上的現代高階軟體包括[^wiki-udev]：

- **udisks** — 高階儲存裝置介面（可透過 D-Bus 存取）
- **upower** — 高階電源管理介面
- **NetworkManager** — 網路設定，其「建構在 libudev 與其他核心介面之上」

維基百科以一行式子總結現代架構：

> 「Kernel ⟶ udev ⟶ NetworkManager ⟷ D-Bus ⟷ Firefox」[^wiki-udev]

### 5.4 併入 systemd

> 「2012 年 4 月，udev 的程式碼被合併進 systemd 原始碼樹，使 systemd 183 成為第一個內含 udev 的版本。」[^wiki-udev]

如今此守護行程稱為 **`systemd-udevd.service`**，udev 是 systemd 軟體套件不可分割的一部分[^wiki-udev]。此外，Gentoo 專案曾創造名為 **eudev** 的 fork，以在不依賴 systemd 的前提下提供 udev 功能[^wiki-udev]。Arch Wiki 亦提到：

> 「udev 是 systemd 的一部分，因此預設即已安裝。」[^arch-udev]

> 「systemd 預設以獨立的『mount namespace』（見 `namespaces(7)`）執行 `systemd-udevd.service`，這意味著其中的掛載不會對系統其餘部分可見。」[^arch-udev]

---

## 六、系統架構示意

下圖以 Mermaid 呈現 udev 在整個系統中的位置：核心偵測到硬體事件後，經由 netlink 與 sysfs 將資訊傳給 `systemd-udevd`，守護行程再依規則對 `/dev`（devtmpfs）採取行動，並通知上層軟體。

```mermaid
flowchart TD
    HW[硬體裝置<br/>新增 / 移除 / 狀態改變] --> K[Linux 核心]
    K -->|uevent via netlink socket| U[systemd-udevd<br/>udev 守護行程]
    K -->|裝置屬性| S[sysfs<br/>掛載於 /sys]
    S -.讀取 ATTR.-> U
    U -->|比對 rules.d 規則| R[udev 規則]
    U -->|建立節點 / 符號連結<br/>設定權限| D[/dev<br/>devtmpfs]
    U -->|發出事件| DB[D-Bus]
    DB --> NM[NetworkManager]
    DB --> UD[udisks / upower]
```

---

## 七、udevadm：管理與除錯工具

`udevadm` 是 udev 的主要管理命令列工具，提供事件觸發、資料庫查詢、事件監控與守護行程控制等功能[^udev-man]。Arch Wiki 整理了常見用法[^arch-udev]：

| 指令 | 用途 |
|---|---|
| `udevadm info --attribute-walk` | 探索裝置屬性與父裝置鏈，用於撰寫規則[^arch-udev] |
| `udevadm monitor --property --udev` | 監控帶有屬性的 uevent，便於除錯[^arch-udev] |
| `udevadm test` | 測試規則，「會處理既有裝置上的符號連結規則，但不會執行新規則中的所有動作」[^arch-udev] |
| `udevadm control --reload` | 手動重新載入規則[^arch-udev] |
| `udevadm trigger` | 手動強制 udev 觸發規則，也可用來模擬裝置事件[^arch-udev] |
| `udevadm info --query=property` | 查詢裝置屬性[^arch-udev] |
| `udevadm control --property=MY_PROPERTY=value` | 設定 udev 實例的全域屬性[^arch-udev] |

例如，觀察裝置屬性可使用：

```bash
$ udevadm info --attribute-walk --path=$(udevadm info --query=path --name=/dev/video2)
```

監控 uevent 可使用：

```bash
$ udevadm monitor --property --udev
```

---

## 八、小結

- **udev 是 Linux 核心的使用者空間裝置管理員**，主要管理 `/dev` 下的裝置節點，並處理裝置新增、移除與狀態改變所產生的事件[^wiki-udev][^arch-udev]。
- 它由三個部分組成：處理裝置資訊的 **libudev**、接收並處理事件的守護行程 **udevd（systemd-udevd）**，以及除錯工具 **udevadm**[^wiki-udev]。
- 其運作機制建立在核心的三項基礎上：**uevent（事件）**、**netlink socket（通道）** 與 **sysfs（屬性）**[^wiki-udev][^arch-udev]。
- 裝置節點本身由核心的 **devtmpfs** 建立，udev 則在其上方進行符號連結、權限與命名策略的調整[^arch-udev][^udev-man]。
- udev 是 **devfs、hotplug 與 HAL** 的後繼者，並自 2012 年起成為 **systemd** 的一部分[^wiki-udev]。

---

## 參考文獻

[^wiki-udev]: Wikipedia. (n.d.). *udev*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Udev

[^udev-man]: systemd project. (n.d.). *udev(7) — Dynamic device management*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/udev.html

[^arch-udev]: Arch Linux. (n.d.). *udev*. ArchWiki. Retrieved 2026-11-12, from https://wiki.archlinux.org/title/Udev

[^kernel-sysfs-rules]: The kernel development community. (n.d.). *Rules on how to access information in sysfs*. The Linux Kernel documentation. Retrieved 2026-11-12, from https://www.kernel.org/doc/html/latest/admin-guide/sysfs-rules.html

[^kernel-devices]: The kernel development community. (n.d.). *Linux allocated devices (4.x+ version)*. The Linux Kernel documentation. Retrieved 2026-11-12, from https://www.kernel.org/doc/html/latest/admin-guide/devices.html

[^kernel-initrd]: The kernel development community. (n.d.). *Using the initial RAM disk (initrd)*. The Linux Kernel documentation. Retrieved 2026-11-12, from https://www.kernel.org/doc/html/latest/admin-guide/initrd.html
