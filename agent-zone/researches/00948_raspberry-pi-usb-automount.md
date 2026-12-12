# 樹莓派是否預設／內建 USB 外接硬碟自動化掛載功能？

## 摘要

簡短回答：**取決於你安裝的是哪一個版本的 Raspberry Pi OS（樹莓派官方作業系統）**。

- **Raspberry Pi OS with Desktop（含桌面環境版本）**：是，**預設即具備** USB 儲存裝置的自動掛載能力。插入 USB 裝置後，系統會自動掛載熱門檔案系統（FAT、NTFS、HFS+ 等），掛載點位於 `/media/pi/<硬碟標籤>`[^official-ext]。此行為並非作業系統核心層級的功能，而是由桌面環境中的檔案管理員（PCManFM / Thunar）搭配 `gvfs` 與 `udisks2` 服務共同完成[^udisks-hints][^archwiki-pcmanfm]。
- **Raspberry Pi OS Lite（無桌面、純命令列版本）**：否。官方文件明確指出「Raspberry Pi OS Lite 並未實作自動掛載（Raspberry Pi OS Lite does not implement automounting）」[^official-ext]。要達到自動掛載必須自行設定 `fstab`、`autofs`、systemd automount，或安裝第三方套件。

換言之，**自動掛載是「桌面功能」而非「作業系統功能」**。同一個硬體、同一份 Debian 底層，只因是否登入桌面環境而行為不同[^forum-321005][^peppe8o]。

---

## 背景：幾個容易混淆的名詞

在深入討論之前，先釐清本報告會反覆出現的元件與名詞，因為「誰負責自動掛載」是這個問題的核心。

| 名稱 | 類型 | 在自動掛載中的角色 |
| --- | --- | --- |
| `udisks2`（`udisksd`） | 系統服務（D-Bus daemon） | 提供查詢與掛載／卸載裝置的 D-Bus 介面，但**本身不會主動自動掛載**，只回應來自上層用戶端的請求[^udisks-hints][^archwiki-udisks] |
| `gvfs-udisks2-volume-monitor` | 桌面工作階段服務 | 監聽 udisks2 的新裝置訊號，**實際執行自動掛載動作**的元件[^udisks-hints] |
| PCManFM / Thunar | 檔案管理員（桌面環境的一部分） | 在使用者偏好設定中啟用磁碟區管理，並向 GVFS 提出自動掛載請求；它本身不直接呼叫 udisks2[^udisks-hints][^archwiki-pcmanfm] |
| polkit | 授權框架 | 決定一般使用者是否被允許掛載；缺少規則時即使請求也會被拒[^udisks-hints] |
| `gnome-disk-utility` | 圖形化磁碟工具 | 分割、格式化、管理磁碟設定，**與自動掛載無關**[^udisks-hints] |
| `autofs` | Linux 套件 | 可設定「存取時才掛載」的自動掛載機制，支援熱插拔[^peppe8o] |
| `/etc/fstab` | 系統設定檔 | 開機時依 UUID 掛載指定裝置；**不支援熱插拔**，插入時若系統已在運作須 `mount -a` 或重開機[^peppe8o][^official-ext] |
| `pi-usb-automount` | 第三方 `.deb` 套件 | 專為無桌面環境（Lite）設計，以 udev 規則在插入時掛載至 `/media/usb0` 等位置[^pi-usb-automount] |
| `usbmount` | 舊版套件 | 過去常用的無桌面自動掛載方案，但**已不再收錄於新版（Bookworm）套件庫**，安裝會出現 `E: Unable to locate package usbmount`[^shellhacks] |

---

## 官方立場（第一手來源）

樹莓派官方文件在「External storage」一章中，對預設行為有極明確的兩句敘述：

> 「By default, your Raspberry Pi automatically mounts some of the popular file systems such as FAT, NTFS, and HFS+ at the `/media/pi/<HARD-DRIVE-LABEL>` location.」
> （預設情況下，你的 Raspberry Pi 會自動掛載一些熱門檔案系統，例如 FAT、NTFS 與 HFS+，掛載於 `/media/pi/<硬碟標籤>`。）[^official-ext]

> 「NOTE: Raspberry Pi OS Lite does not implement automounting.」
> （注意：Raspberry Pi OS Lite 並未實作自動掛載。）[^official-ext]

同一份文件接著說明手動掛載與開機自動掛載的做法，並提供 `/etc/fstab` 的範例：

```
UUID=5C24-1453 /mnt/mydisk fstype defaults,auto,users,rw,nofail 0 0
```

文件補充：若檔案系統為 FAT 或 NTFS，應在 `nofail` 之後加入 `,umask=000`，讓所有使用者對裝置上每個檔案擁有完整讀寫權限[^official-ext]。這也暗示官方認定的「自動掛載」是**開機時依據 fstab 掛載**，而與桌面環境的熱插拔自動掛載是兩件事。

另外，官方文件提醒：若使用 exFAT 檔案系統需安裝 exFAT 驅動；若使用 NTFS 則預設僅能唯讀存取，要寫入須安裝 `ntfs-3g` 驅動[^official-ext]。這點在實務上常被忽略，即使自動掛載成功也可能無法寫入。

---

## 桌面版本：由誰、如何完成自動掛載？

在 Raspberry Pi OS with Desktop 上，「自動掛載」實際上是一條多層合作的鏈路，而非單一服務。

```mermaid
flowchart LR
    A[插入 USB 裝置] --> B[核心 / udev 偵測到裝置]
    B --> C[udisksd 透過 D-Bus 得知裝置]
    C --> D[gvfs-udisks2-volume-monitor<br/>監聽 D-Bus 訊號]
    D --> E[GVFS 呼叫 udisks2 的 Mount 方法]
    E --> F[udisks2 執行實際掛載<br/>/media/pi 或 /run/media/USER]
    F --> G[PCManFM 更新側邊欄顯示磁碟區]
    E -.->|授權檢查| H[polkit]
```

udisks 專案維護者在官方 issue 追蹤系統中對其職責有直白說明：

> 「UDisks itself only provides hints to upper layers and never performs any automounting itself. If you see the hints properly set in `udisksctl dump` then you only need something else to perform the automount. Typically it's `gvfs-udisks2-volume-monitor` running in a desktop session that triggers automount along with its own other rules.」
> （UDisks 本身只對上層提供提示，從不自行執行任何自動掛載。若你在 `udisksctl dump` 中看到提示已正確設定，那你只需要「其他東西」來執行自動掛載。通常就是桌面工作階段中執行的 `gvfs-udisks2-volume-monitor`，它會連同自身其他規則一起觸發自動掛載。）[^udisks-hints]

Arch Wiki 也將自動掛載歸類在 udisks 條目的「Mount helpers（掛載輔助工具）」段落，而非 udisks 本身；其 PCManFM 條目則寫道：

> 「To run PCManFM as a background daemon (i.e. to automatically mount removable media), use: `pcmanfm --daemon-mode`」
> （若要將 PCManFM 以背景常駐程式執行，也就是自動掛載可移除媒體，請使用：`pcmanfm --daemon-mode`。）[^archwiki-pcmanfm]

### 掛載點位置

在桌面版本中，自動掛載的裝置會出現在 `/media/<使用者名稱>/<磁碟名稱>`。一份教學文件以 `pat` 為使用者名稱舉例，說明裝置會自動掛載於 `/media/pat/CES_X64FREO`[^raspberrytips]，而官方文件則以預設使用者 `pi` 描述為 `/media/pi/<HARD-DRIVE-LABEL>`[^official-ext]。相對地，部分 udisks2 實作使用 `/run/media/$USER/` 路徑[^udisks-hints]。實務上應以 `lsblk` 或 `findmnt` 實際確認，不要硬編碼路徑。

### 如何關閉自動掛載

若不需要此行為（例如為避免破壞既有 RAID、或避免裝置被掛到非預期位置），可透過 PCManFM 設定檔關閉。於 `~/.config/pcmanfm/LXDE-pi/pcmanfm.conf` 設定：

```
[volume]
mount_on_startup=0
mount_removable=0
autorun=1
```

其中 `mount_removable=0` 即停用可移除媒體的自動掛載[^disable-automount]。此設定頁面建立與最後更新日期皆為 2023-07-16[^disable-automount]。

---

## Lite 版本：為何不會自動掛載？

Raspberry Pi OS Lite 沒有桌面環境，因此上表中的 `gvfs-udisks2-volume-monitor` 與 PCManFM 都不存在，udisksd 即使偵測到裝置也只會「提供提示」而不動作[^udisks-hints]。這是自動掛載失效的根本原因，而非核心缺少驅動。

樹莓派官方論壇上經常有使用者詢問此事，論壇回覆明確指出這是桌面功能：

> 「It's a desktop feature not an OS one. Specifically, it's handled by pcmanfm which is started by the window manager immediately after a login to the desktop. Don't try installing pcmanfm on a lite system. Doing so will pull in the desktop packages and still won't automount unless you have a logged in desktop running.」
> （這是桌面功能，不是作業系統功能。具體來說，它由 pcmanfm 處理，而 pcmanfm 是在登入桌面後由視窗管理員立即啟動的。不要在 Lite 系統上嘗試安裝 pcmanfm，這麼做會拉入整套桌面套件，而且除非你有實際登入的桌面在執行，否則仍不會自動掛載。）[^forum-321005]

社群教學文件亦呼應：

> 「While Raspberry PI OS Desktop has the ability to automatically mount external USB devices on plug in, the Lite version doesn't include this feature.」
> （雖然 Raspberry Pi OS Desktop 具備在插入時自動掛載外部 USB 裝置的能力，但 Lite 版本並未包含此功能。）[^peppe8o]

---

## Lite 上要達到自動掛載的可行方案

若你使用的是 Lite，或你希望不依賴桌面環境也能自動掛載，以下是主要選項與其取捨。

| 方案 | 熱插拔支援 | 需要額外套件 | 掛載點 | 適用情境 |
| --- | --- | --- | --- | --- |
| 手動 `mount` | 否 | 無 | 自訂 | 臨時、一次性 |
| `/etc/fstab`（UUID） | 否（須 `mount -a` 或重開機） | 無 | 自訂，如 `/mnt/usb` | 固定不拔除的硬碟／開機即用 |
| `autofs` | **是** | `autofs` | 自訂 | 需要熱插拔但可接受「存取時才掛載」 |
| systemd automount（`x-systemd.automount`） | 部分（存取觸發） | 無（內建） | 自訂 | 想用系統原生機制、不想裝套件 |
| `pi-usb-automount` | **是** | 第三方 `.deb` | `/media/usb0`、`usb1`… | 真正想要「插入即掛載」的無桌面情境 |

官方文件對 fstab 的定位：

> 「You can modify the `fstab` file to define the location where the storage device will be automatically mounted when the Raspberry Pi starts up. In the `fstab` file, the disk partition is identified by the universally unique identifier (UUID).」
> （你可以修改 `fstab` 檔以定義儲存裝置在 Raspberry Pi 啟動時自動掛載的位置。在 `fstab` 中，磁碟分割是以通用唯一識別碼 UUID 來識別的。）[^official-ext]

社群文件則點出 fstab 的限制與 autofs 的優勢：

> 「this method will not automatically mount the USB storage if plugged in when the OS is already running. This will require a 'mount -a' terminal command or a system reboot.」
> （此方法不會在作業系統已運作時插入 USB 儲存裝置後自動掛載。這將需要執行 `mount -a` 指令或重新開機。）[^peppe8o]

> 「autofs can mount the USB Storage partition even when the OS is running (not only at boot time)」
> （autofs 甚至可以在作業系統運作中掛載 USB 儲存分割，而不僅限於開機時。）[^peppe8o]

若你採用 fstab，社群建議使用 UUID 而非裝置名稱，理由是裝置名稱會隨連接順序變動：

> 「Specifying the UUID instead of the device name (/dev/sda1) allows us to be sure which drive it is. When you use multiple USB keys, for example, the first connection will be sda1, but you can't know which one it is physically. With UUID, it's unique, so you can be sure it's the right one.」
> （指定 UUID 而非裝置名稱／dev／sda1 能讓我們確定是哪一顆磁碟。例如當你使用多支 USB 隨身碟時，第一支連接的會是 sda1，但你無法確定它在實體上是哪一支。使用 UUID 則具唯一性，因此能確定是正確的那一支。）[^raspberrytips]

### 第三方套件：pi-usb-automount

對想要「插入即掛載」的無桌面情境，`pi-usb-automount` 是常被引用的方案。它是一個以 udev 規則實作的 `.deb` 套件，自述如下：

> 「This is a modified version of udev-media-automount created specifically for use with Raspberry Pis and USB flash drives when a full desktop environment is not installed. (i.e. Raspberry Pi OS Lite, headless installations, kiosk and other purpose-built applications, etc.) Once pi-usb-automount is installed, a USB drive will be automatically mounted and accessible in `/media/usb0` when it is connected, and will be automatically unmounted when it is removed. If multiple USB drives are connected, they will appear as `usb1`, `usb2`, etc.」
> （這是 udev-media-automount 的修改版，專門用於未安裝完整桌面環境時搭配 Raspberry Pi 與 USB 隨身碟，例如 Raspberry Pi OS Lite、無頭安裝、kiosk 與其他特定用途應用等。安裝 pi-usb-automount 後，USB 磁碟在連接時會自動掛載並可在 `/media/usb0` 存取，移除時則自動卸載。若連接多個 USB 磁碟，會顯示為 usb1、usb2 等。）[^pi-usb-automount]

需要注意的是：**此專案的 GitHub 星數僅 17 顆**[^pi-usb-automount]，屬於小眾專案，採用前應自行評估維護風險與程式碼內容。其最新版本為 v1.0.1，發佈於 5 月 2 日（頁面未明確顯示年份）[^pi-usb-automount]。

另一方面，曾經相當流行的 `usbmount` 套件目前已無法在新版（Debian Bookworm 基礎）的 Raspberry Pi OS 上安裝，使用者回報出現 `E: Unable to locate package usbmount` 錯誤[^shellhacks]。因此不要沿用舊教學中的 `usbmount` 步驟。

---

## 結論與建議

1. **若你使用 Raspberry Pi OS with Desktop**：無須做任何設定，USB 外接硬碟在插入後會被自動掛載，位置通常在 `/media/pi/<硬碟標籤>`[^official-ext]。若無法寫入，請先檢查檔案系統（NTFS 需 `ntfs-3g`、exFAT 需對應驅動）與權限設定[^official-ext]。
2. **若你使用 Raspberry Pi OS Lite**：預設**不會**自動掛載，這是設計如此，官方文件亦明確聲明[^official-ext]。請依需求選擇 fstab（固定硬碟、開機掛載）、autofs（熱插拔）、systemd automount，或第三方 `pi-usb-automount`。
3. **不要把「桌面自動掛載」與「fstab 開機掛載」混為一談**：前者是登入桌面後由檔案管理員觸發的熱插拔行為，後者是開機時依設定檔掛載，兩者的觸發時機與掛載點都不同[^forum-321005][^peppe8o][^official-ext]。
4. **伺服器／資料碟情境建議使用 UUID 搭配 fstab 與 `nofail`**：避免裝置名稱變動造成掛載失敗，並在裝置缺席時不阻礙開機[^official-ext][^raspberrytips]。

---

## 來源品質反思

- **官方文件（最高權威）**：`raspberrypi/documentation` 倉庫中的 `external-storage.adoc` 是樹莓派基金會維護的第一手文件，其「Lite 未實作自動掛載」的敘述與社群實測完全一致，可信度最高[^official-ext]。本報告中「預設自動掛載」與「Lite 不支援」兩項核心事實即以此為主要依據。
- **上游專案說明（高權威）**：udisks 維護者對「UDisks 本身不自動掛載」的說明，是理解此機制分工的關鍵，且與 Arch Wiki 內容互相印證[^udisks-hints][^archwiki-udisks][^archwiki-pcmanfm]。
- **社群教學（中等權威）**：peppe8o、raspberrytips、shellhacks 等屬第三方教學網站，內容大致正確且與官方一致，但細節（如掛載點、套件是否仍收錄於套件庫）可能隨發行版更新而過時。本報告僅在與官方文件或上游說明相符時採用其敘述，並以之補充實務細節[^peppe8o][^raspberrytips][^shellhacks]。
- **時效性提醒**：本主題與發行版演進高度相關。`usbmount` 遭移除、桌面環境由 LXDE 轉向 Wayfire、掛載路徑可能由 `/media/pi` 轉為 `/run/media/USER` 等，都是可能變動的細節。撰寫時（2026-09）已盡量採用官方來源，但讀者仍應以自身系統的 `lsblk`／`findmnt` 實測結果為準[^official-ext][^udisks-hints][^shellhacks]。
- **未經證實的細節**：部分第三方頁面未標示明確更新日期（例如 raspberrytips 僅能由圖片檔名推測約為 2022-10），本報告已在引用時標註此不確定性[^raspberrytips]。

[^official-ext]: Raspberry Pi Ltd. (n.d.). External storage. In *Raspberry Pi Documentation*. Retrieved 2026-09-07, from https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/configuration/external-storage.adoc
[^udisks-hints]: storaged-project. (n.d.). UDisks only provides hints and never performs automounting itself [Issue comment]. In *storaged-project/udisks Issue #842*. Retrieved 2026-09-07, from https://github.com/storaged-project/udisks/issues/842
[^archwiki-udisks]: ArchWiki. (n.d.). Udisks. Retrieved 2026-09-07, from https://wiki.archlinux.org/title/Udisks
[^archwiki-pcmanfm]: ArchWiki. (n.d.). PCManFM. Retrieved 2026-09-07, from https://wiki.archlinux.org/title/PCManFM
[^forum-321005]: Raspberry Pi Forums. (n.d.). USB auto-mount used on raspberry pi OS w/ Desktop [Forum topic #321005]. Retrieved 2026-09-07, from https://forums.raspberrypi.com/viewtopic.php?t=321005
[^peppe8o]: peppe8o. (2024, April 13). Automount USB storage with Raspberry PI OS Lite (fstab and autofs). Retrieved 2026-09-07, from https://peppe8o.com/automount-usb-storage-with-raspberry-pi-os-lite-fstab-and-autofs/
[^raspberrytips]: RaspberryTips. (n.d.). How to mount a USB drive on Raspberry Pi. Retrieved 2026-09-07, from https://raspberrytips.com/mount-usb-drive-raspberry-pi/
[^pi-usb-automount]: fasteddy516. (n.d.). pi-usb-automount: USB flash drive automounting for a headless/console-only Raspberry Pi [Computer software]. Retrieved 2026-09-07, from https://github.com/fasteddy516/pi-usb-automount
[^disable-automount]: 8086.support. (2023, July 16). How do I disable automount in Raspberry Pi OS Bullseye with GUI? Retrieved 2026-09-07, from https://8086.support/content/13/122/en/how-do-i-disable-automount-in-raspberry-pi-os-bullseye-with-gui.html
[^shellhacks]: ShellHacks. (n.d.). Raspberry Pi mount USB drive automatically. Retrieved 2026-09-07, from https://www.shellhacks.com/raspberry-pi-mount-usb-drive-automatically/
