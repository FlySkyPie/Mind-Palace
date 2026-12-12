# Ubuntu 桌面版 USB 硬碟自動掛載機制

## 摘要

在 Ubuntu 桌面版（GNOME 桌面環境）中，USB 硬碟的「插上即用」並非由單一程式完成，而是由一條跨越核心層與使用者層的元件鏈分工合作：Linux 核心（USB 儲存驅動、SCSI 子系統、區塊層）偵測裝置、`udev`／`systemd-udevd` 建立裝置節點與裝置屬性、`udisks2` 常駐程式（`udisksd`）透過 D-Bus 提供儲存管理 API 並實際執行 `mount(2)` 系統呼叫、GVfs 的 `gvfs-udisks2-volume-monitor` 將 udisks2 的物件橋接為 GIO 的磁碟區抽象、最後由 GNOME Shell 的 `AutomountManager` 依 GSettings 設定決定是否送出掛載請求，並由 Nautilus（檔案）呈現於側邊欄[^udisks-arch][^gvfs-monitor][^gnome-automount]。

值得強調的兩個反直覺結論是：

1. **`udev` 本身不掛載任何檔案系統**，且 systemd 官方明確反對在 udev 規則中呼叫 `mount`[^arch-udev]。
2. **實際的「要不要自動掛載」決策發生在 GNOME Shell，而非 Nautilus**；GSettings 描述文字中提到的「Nautilus 會自動掛載」屬過時敘述[^gsettings-schema][^gnome-automount][^nautilus-prefs]。

本文依序說明整體架構、各層元件職責、完整事件時序、掛載點與掛載選項、授權模型、設定與停用方法、Ubuntu 各版本的實際套件版本、替代方案，以及已知問題與來源可信度評估。

---

## 一、整體架構

Ubuntu 桌面版的儲存自動掛載可分為五個層次，由下而上依序為核心層、裝置管理層、儲存服務層、工作階段橋接層與桌面呈現層[^udisks-arch][^gvfs-monitor][^arch-udev]。

```mermaid
flowchart TB
    subgraph KERNEL["Linux 核心"]
        USB["USB 主機控制器與 usb-storage / uas 驅動"]
        SCSI["SCSI 子系統與 sd_mod"]
        BLK["區塊層 block layer，產生 /dev/sdX"]
        USB --> SCSI --> BLK
    end

    subgraph DEV["裝置管理層（系統空間）"]
        UDEV["systemd-udevd<br/>套用規則、建立 /dev/disk/by-* 符號連結、設定裝置屬性"]
    end

    subgraph SVC["儲存服務層（系統空間）"]
        UDISKSD["udisksd（udisks2）<br/>D-Bus: org.freedesktop.UDisks2<br/>實際執行 mount(2)"]
        POLKIT["polkit<br/>授權政策"]
    end

    subgraph SESSION["工作階段橋接層（使用者空間）"]
        GVFS["gvfs-udisks2-volume-monitor<br/>實作 GIO GVolumeMonitor"]
        SHELL["GNOME Shell AutomountManager<br/>讀取 GSettings automount"]
    end

    subgraph DESKTOP["桌面呈現層（使用者空間）"]
        NAUTILUS["Nautilus 檔案與 GtkPlacesSidebar"]
        GSD["gnome-settings-daemon 等 GIO 用戶端"]
    end

    BLK -->|uevent netlink| UDEV
    UDEV -->|libudev 事件| UDISKSD
    UDISKSD --- POLKIT
    UDISKSD -->|D-Bus 訊號| GVFS
    GVFS -->|volume-added / mount-added| SHELL
    GVFS -->|volume-added / mount-added| NAUTILUS
    GVFS -->|volume-added / mount-added| GSD
    SHELL -->|Filesystem.Mount| UDISKSD
    NAUTILUS -->|Filesystem.Mount| UDISKSD
```

---

## 二、各層元件職責

### 2.1 核心層：USB 子系統、SCSI 與區塊層

插入 USB 硬碟時，核心的 USB 主機控制器驅動會列舉裝置，`usb-storage` 或 `uas`（USB Attached SCSI）驅動認領該裝置並向 SCSI 子系統註冊邏輯單元，`sd_mod` 隨之建立區塊裝置（例如 `/dev/sda`），並掃描分割表產生 `/dev/sda1` 等分割區。核心隨後對該區塊裝置發出 `uevent`（`add` 事件）[^arch-udev][^arch-udisks]。

### 2.2 裝置管理層：udev 與 systemd-udevd

`systemd-udevd` 接收 uevent 後套用 `/usr/lib/udev/rules.d/` 與 `/etc/udev/rules.d/` 中的規則，負責：

- 載入需要的核心模組；
- 設定裝置檔的權限與擁有者；
- 建立持久性符號連結，如 `/dev/disk/by-uuid/`、`/dev/disk/by-label/`、`/dev/disk/by-id/`、`/dev/disk/by-partuuid/`；
- 透過探測設定環境變數，例如 `ID_FS_TYPE`、`ID_FS_UUID`、`ID_FS_LABEL`、`ID_FS_USAGE=filesystem`、`ID_BUS=usb`；
- 由 udisks2 自帶的規則（如 `80-udisks2.rules`）設定 `UDISKS_AUTO`、`UDISKS_IGNORE`、`UDISKS_SYSTEM` 等變數，供 udisksd 判讀[^arch-udev][^arch-udisks][^udisks-api]。

**udev 不掛載檔案系統**。Arch Wiki 明確告誡不要在 udev 規則中呼叫 `mount`，原因有二：其一，systemd 預設讓 `systemd-udevd.service` 執行於獨立的掛載命名空間（mount namespace），在該命名空間中的掛載不會被系統其餘部分看見；其二，即使調整服務參數，從 udev 啟動的程序也會在數秒後被殺死[^arch-udev]。若確實需要由裝置事件觸發掛載，官方建議改用 `systemd-mount`，或以 `TAG+="systemd"` 加上 `ENV{SYSTEMD_WANTS}+=` 交由 systemd 的掛載單元處理[^arch-udev][^systemd-mount]。

### 2.3 儲存服務層：udisks2（udisksd）

`udisks2` 是一套以 C 語言撰寫、以 D-Bus 啟動（D-Bus activated）的系統常駐程式，以 root 身分執行，在系統匯流排上提供 `org.freedesktop.UDisks2` 名稱[^udisks-arch][^arch-udisks]。專案首頁為 storaged.org，原始碼託管於 GitHub 的 `storaged-project/udisks`，截至撰寫時約有 454 顆星、195 個分支；常駐程式與工具採 GPLv2+，`libudisks2` 函式庫採 LGPLv2+[^udisks-repo]。最新上游版本為 2.12.0[^udisks-repo]。

udisksd 的主要職責包含[^udisks-arch][^udisks-api]：

- 透過 `libudev`／`libgudev` 訂閱核心裝置事件，將每個區塊裝置表示為 D-Bus 物件（路徑如 `/org/freedesktop/UDisks2/block_devices/sda1`，磁碟機為 `/org/freedesktop/UDisks2/drives/<id>`）；
- 在根物件上實作 `org.freedesktop.DBus.ObjectManager`，讓用戶端以 `GetManagedObjects()` 一次取得所有受管理物件；
- 對外提供 `Manager`、`Drive`、`Block`、`Partition`、`PartitionTable`、`Filesystem`、`Encrypted`、`Loop`、`Job` 等介面；
- 在收到 `Filesystem.Mount()` 請求時，**實際執行掛載**，並在卸載時透過 `uhelper=udisks2` 將請求導回 udisksd；
- 使用 `libblockdev` 進行分割、格式化、LUKS 加解密等低階操作；
- 以 `UDisksState` 追蹤掛載點狀態，並在常駐程式重啟時清理殘留的掛載點。

udisksd 完全不需要輪詢（polling），事件驅動地從 udev 取得裝置異動[^udisks-arch]。

### 2.4 儲存服務層：polkit 授權

udisks2 的所有敏感操作都經過 polkit 檢查[^udisks-polkit]。與掛載相關的主要動作如下：

| polkit 動作 | 預設行為 | 適用情境 |
|---|---|---|
| `org.freedesktop.udisks2.filesystem-mount` | 作用中工作階段免驗證（`yes`） | 可移除裝置（USB 隨身碟、外接硬碟、光碟） |
| `org.freedesktop.udisks2.filesystem-mount-system` | `auth_admin_keep`（需管理員驗證） | 系統／內接裝置 |
| `org.freedesktop.udisks2.filesystem-mount-other-seat` | `auth_admin_keep` | 插在別的 seat 上的裝置 |
| `org.freedesktop.udisks2.filesystem-mount-other-user` | `auth_admin_keep` | 以其他使用者身分掛載（`as-user`） |
| `org.freedesktop.udisks2.filesystem-fstab` | `auth_admin_keep` | 帶 `x-udisks-auth` 的 fstab 項目 |

換言之，**可移除裝置可由任何本機作用中工作階段的使用者免密碼掛載，而內接硬碟則需要管理員驗證**，這正是桌面版「插上就用」體驗背後的授權設計[^udisks-polkit]。

### 2.5 工作階段橋接層：GVfs 磁碟區監控器

`gvfs-udisks2-volume-monitor` 是 GVfs 專案中負責把 udisks2 的 D-Bus 物件橋接為 GIO（GObject-based I/O）抽象層 `GVolumeMonitor` 的常駐服務，屬於使用者工作階段[^gvfs-monitor][^gvfs-volume]。

其初始化與運作要點[^gvfs-monitor][^gvfs-volume]：

- 建立 `UDisksClient` 連線至系統匯流排上的 udisks2，並掛上 `changed` 訊號處理器；
- 建立 `GUnixMountMonitor` 監聽 `/proc/mounts` 的變動；
- 讀取 `org.gnome.desktop.lockdown` 的 `mount-removable-storage-devices-as-read-only` 鍵（這是它唯一讀取的 GSettings 之一），用於系統管理員政策強制以唯讀方式掛載可移除儲存裝置；
- 啟動時執行 `update_all(coldplug=TRUE)`，掃描既有裝置，使登入前已插上的硬碟也能出現在檔案管理員中；
- 收到異動後以約 100 毫秒的合併（coalesce）逾時批次處理，依序執行 `update_drives()`、`update_volumes()`、`update_fstab_volumes()`、`update_mounts()`；
- 之後發出 `drive-connected`／`volume-added`／`mount-added` 等訊號給所有 GIO 用戶端。

磁碟區監控器內部會為每個磁碟區計算一個 `should_automount` 旗標，其判準**完全來自 udisks 的啟發式資訊，而非 GSettings**：

- `UDisksBlock` 的 `HintAuto` 屬性為真（udisks2 僅對 USB、FireWire、SDIO 等可移除裝置設為真，對內接 SATA 或 SAN 裝置為假），原始碼註解即以「be careful」強調不應對 SAN 中的所有裝置自動掛載[^gvfs-volume]；
- 裝置位於本使用者所屬的 seat（`is_drive_on_our_seat()`）；
- 時間啟發式：媒體偵測時間距今 5 秒內者視為「剛插入」；
- 冷插拔（coldplug，即工作階段啟動時的掃描）例外；
- 由本使用者建立的迴路裝置（loop device）亦視為可自動掛載。

### 2.6 桌面呈現層：GNOME Shell 與 Nautilus

**GNOME Shell** 的 `js/ui/components/automountManager.js` 是真正的自動掛載守門員：它讀取 `org.gnome.desktop.media-handling` 的 `automount` 鍵，只有當該鍵為真、且 `volume.should_automount()` 與 `volume.can_mount()` 同時成立時，才呼叫 `volume.mount()`[^gnome-automount][^gnome-autorun]。同一目錄下的 `autorunManager.js` 則讀取 `autorun-never` 與 `autorun-x-content-*` 等鍵，處理插入後的 autorun／autostart 提示[^gnome-autorun]。

**Nautilus（檔案）** 使用 GTK 的 `GtkPlacesSidebar`，透過 GIO 取得 `GVolumeMonitor`，對 `volume-added`／`mount-added` 訊號更新側邊欄項目並提供退出（eject）按鈕，但**不參與自動掛載決策**；其 `nautilus-global-preferences.c` 也未載入 `org.gnome.desktop.media-handling` schema[^nautilus-prefs][^gvfs-monitor]。

```mermaid
flowchart TD
    A["插入 USB 硬碟"] --> B["核心建立 /dev/sda1 並送出 uevent"]
    B --> C["systemd-udevd 套用規則、設定 ID_FS_* 與 UDISKS_* 屬性"]
    C --> D["udisksd 建立 D-Bus 物件並發出 changed 訊號"]
    D --> E["gvfs-udisks2-volume-monitor 啟動 update_all 批次更新"]
    E --> F{"udisks 啟發式判斷<br/>HintAuto、seat、5 秒內插入？"}
    F -->|否| G["設定 should_automount = false<br/>僅顯示於側邊欄，不掛載"]
    F -->|是| H["設定 should_automount = true<br/>發出 volume-added 訊號"]
    H --> I{"GNOME Shell 讀取 GSettings<br/>automount == true？"}
    I -->|否| G
    I -->|是| J["呼叫 volume.mount()"]
    J --> K["gvfs 發出 D-Bus 呼叫<br/>Filesystem.Mount(auth.no_user_interaction=true)"]
    K --> L["udisksd 檢查 polkit 授權"]
    L --> M["udisksd 以 root 執行 mount(2)<br/>掛載至 /run/media/USER/LABEL"]
    M --> N["gvfs 發出 mount-added 訊號"]
    N --> O["Nautilus 與 GtkPlacesSidebar 更新側邊欄"]
    N --> P["GNOME Shell 依 automount-open 決定是否開啟視窗"]
```

---

## 三、完整事件時序

下圖以循序圖呈現從實體插入到圖形介面出現圖示的完整流程，時間量級為示意，用於說明因果順序而非精確延遲[^gvfs-monitor][^udisks-arch][^gnome-automount]。

```mermaid
sequenceDiagram
    autonumber
    participant U as 使用者
    participant K as Linux 核心
    participant UD as systemd-udevd
    participant D as udisksd
    participant G as gvfs-udisks2-volume-monitor
    participant S as GNOME Shell
    participant N as Nautilus

    U->>K: 插入 USB 硬碟
    K->>K: USB 驅動認領裝置、建立 /dev/sda 與分割區
    K->>UD: uevent（add, subsystem=block）
    UD->>UD: 套用規則、建立 /dev/disk/by-uuid 等連結
    UD->>D: 裝置屬性（ID_FS_TYPE、UDISKS_AUTO 等）
    D->>D: 建立 Block/Drive/Filesystem D-Bus 物件
    D->>G: changed 訊號
    G->>G: 100ms 合併逾時後執行 update_all()
    G->>G: 計算 should_automount（HintAuto、seat、時間）
    G->>S: volume-added
    G->>N: volume-added
    S->>S: 讀取 GSettings automount
    S->>G: volume.mount()
    G->>D: Filesystem.Mount(auth.no_user_interaction=true)
    D->>D: polkit 授權檢查
    D->>K: mount(2) 系統呼叫
    K-->>D: 掛載完成
    D-->>G: 回傳掛載路徑 /run/media/USER/LABEL
    G->>S: mount-added
    G->>N: mount-added
    N->>N: 更新側邊欄並顯示退出按鈕
    S->>U: 依 automount-open 決定是否開啟檔案視窗
```

---

## 四、掛載點

現代 udisks2 的預設掛載點為 **`/run/media/$USER/<label>`**，其中 `/run` 為 tmpfs，該目錄由 udisks2 設定 ACL 以確保權限正確[^udisks-api][^arch-udisks]。

較舊版本（udisks1 與早期 udisks2）直接掛載於 `/media/<label>`。若要恢復此「共享」行為，可透過 udev 規則設定環境變數 `UDISKS_FILESYSTEM_SHARED=1`，此時掛載點會變成 `/media/<label>` 而非 `/run/media/$USER/<label>`[^udisks-man][^arch-udisks]：

```ini
# /etc/udev/rules.d/99-udisks2.rules
ENV{ID_FS_USAGE}=="filesystem|other|crypto", ENV{UDISKS_FILESYSTEM_SHARED}="1"
```

由於 `/media` 預設不是 tmpfs，Arch Wiki 另建議以 `tmpfiles.d` 於開機時清理殘留目錄[^arch-udisks]：

```ini
# /etc/tmpfiles.d/media.conf
D /media 0755 root root 0 -
```

需注意 `UDISKS_FILESYSTEM_SHARED` 是設定在 udev 資料庫中、針對特定區塊裝置的變數，**不是**在 shell 中 `export` 的使用者環境變數；它也會影響 iso9660／udf 的 `mode` 與 `dmode` 計算值[^udisks-api][^udisks-man]。

---

## 五、掛載選項

udisks2 的掛載選項由三層覆寫機制決定，後者完全取代前者（逐組取代，非逐項合併）[^udisks-mountopts]：

```mermaid
flowchart LR
    A["內建選項<br/>builtin_mount_options.conf<br/>編譯進 udisksd"] --> B["設定檔<br/>/etc/udisks2/mount_options.conf"]
    B --> C["udev 規則<br/>UDISKS_MOUNT_OPTIONS_* 環境變數"]
    C --> D["最終掛載選項"]
    D --> E["無條件附加<br/>nodev、nosuid、uhelper=udisks2"]
```

### 5.1 常見檔案系統的內建預設

以下為各檔案系統的 `_defaults`（一律傳給 mount）與 `_allow`（允許呼叫端追加的子集）重點[^udisks-mountopts]：

| 檔案系統 | 預設選項 |
|---|---|
| vfat (FAT32) | `uid=$UID, gid=$GID, shortname=mixed, utf8=1, showexec, flush` |
| exfat | `uid=$UID, gid=$GID, iocharset=utf8, errors=remount-ro` |
| ntfs（ntfs-3g／FUSE） | `uid=$UID, gid=$GID, windows_names` |
| ntfs3（核心內建驅動，優先使用） | `uid=$UID, gid=$GID` |
| ext2 / ext3 / ext4 | `errors=remount-ro` |
| iso9660 | `uid=$UID, gid=$GID, iocharset=utf8, mode=0400, dmode=0500` |
| udf | `uid=$UID, gid=$GID, iocharset=utf8` |

其中 `$UID` 與 `$GID` 佔位符會在掛載時被替換為呼叫使用者的 UID 與主要 GID；`flush` 用於降低 FAT 在突然拔除時的資料遺失風險；NTFS 驅動優先序為 `ntfs_drivers=ntfs3,ntfs`，即先嘗試核心內建的 ntfs3、再退回 ntfs-3g[^udisks-mountopts]。

### 5.2 無條件附加的安全選項

無論檔案系統類型或設定為何，udisks2 一律附加**不可覆寫**的 `nodev`、`nosuid` 與 `uhelper=udisks2`。官方文件明確說明這是出於安全考量：`nodev` 阻止在該檔案系統上建立裝置節點，`nosuid` 使 setuid／setgid 位元失效，`uhelper=udisks2` 則讓卸載請求導回 udisksd[^udisks-mountopts]。`noexec`、`atime`、`noatime`、`relatime`、`lazytime` 等僅列於允許清單中，並非預設值；而 `nofail` 屬 fstab／systemd 專用選項，對 udisks 的動態掛載不具意義[^udisks-mountopts]。

### 5.3 設定檔與 udev 覆寫

設定檔 `/etc/udisks2/mount_options.conf` 為 INI 格式（以 GLib `GKeyFile` 解析），自 udisks 2.9.0 起提供[^udisks-mountopts]。其鍵名規則為 `fs_signature[:fs_driver]_defaults` 與 `..._allow`，例如[^udisks-mountopts]：

```ini
[defaults]
defaults = noatime
allow    = exec,noexec,nodev,nosuid,atime,noatime,nodiratime,relatime,ro,rw

vfat_defaults = uid=$UID,gid=$GID,shortname=mixed,utf8=1,showexec
vfat_allow    = uid=$UID,gid=$GID,flush,utf8,umask,dmask,fmask,showexec

[/dev/disk/by-uuid/18afd8f0-0000-0000-0000-000000000000]
vfat_defaults = uid=$UID,gid=$GID,noexec
```

對應的 udev 規則形式則為[^udisks-mountopts]：

```
SUBSYSTEMS=="usb", ENV{ID_FS_USAGE}=="filesystem", ENV{UDISKS_MOUNT_OPTIONS_DEFAULTS}="ro"
```

官方文件提醒：設定檔的行是「覆寫」對應的內建預設，若只想追加選項而直接寫一行，可能在不經意間移除其他預設值[^udisks-mountopts]。

### 5.4 GVfs 專屬的 fstab 選項

`x-gvfs-show`、`x-gvfs-hide`、`x-gvfs-name`、`x-gvfs-icon`、`x-gvfs-symbolic-icon` 等並非核心掛載選項，而是由 GVfs 的 `gvfs-udisks2-volume-monitor` 解讀，用於控制裝置是否出現在使用者介面、以及顯示名稱與圖示[^gvfs-shown]。GVfs 的政策是：若裝置目錄已知且在 `/media`、`$HOME`、`/run/media/$USER` 之外，則預設不顯示於介面，除非以 `x-gvfs-show` 強制顯示[^gvfs-shown]：

```
/dev/disk/by-uuid/4CAE8E5B5AF47502 /Movies auto defaults,x-gvfs-show 0 0
```

udisks 本身不解析這些選項，僅將其透傳；因為它們出現在 fstab 的選項欄中，`mount` 會把未知的 `x-*` 選項視為註解處理[^gvfs-shown]。

---

## 六、GSettings 設定鍵

`org.gnome.desktop.media-handling` schema 定義於 `gsettings-desktop-schemas` 套件，dconf 路徑為 `/org/gnome/desktop/media-handling/`[^gsettings-schema]。主要鍵如下[^gsettings-schema]：

| 鍵 | 型別 | 預設值 | 實際消費者 |
|---|---|---|---|
| `automount` | boolean | `true` | GNOME Shell `automountManager.js` |
| `automount-open` | boolean | `true` | GNOME Shell |
| `autorun-never` | boolean | `true` | GNOME Shell `autorunManager.js` |
| `autorun-x-content-start-app` | string array | `['x-content/unix-software', 'x-content/ostree-repository']` | GNOME Shell、gnome-control-center |
| `autorun-x-content-ignore` | string array | `[]` | GNOME Shell、gnome-control-center |
| `autorun-x-content-open-folder` | string array | `[]` | GNOME Shell、gnome-control-center |

需特別指出：schema 的 `description` 文字仍寫著「Nautilus 會自動掛載……」，但查閱 Nautilus 原始碼可知其 `nautilus-global-preferences.c` 並未載入該 schema，真正的消費者是 GNOME Shell 的元件，因此描述文字屬歷史遺留[^gsettings-schema][^nautilus-prefs][^gnome-automount]。

常用的調整指令如下[^gsettings-schema][^arch-udisks]：

```bash
gsettings set org.gnome.desktop.media-handling automount false
gsettings set org.gnome.desktop.media-handling automount-open false
gsettings set org.gnome.desktop.media-handling autorun-never true
```

---

## 七、Ubuntu 各版本的實際組態

Ubuntu 桌面版的 `ubuntu-desktop` 套件集預設即包含 udisks2、gvfs 與 GNOME Shell，因此自動掛載開箱即用；Ubuntu 伺服器版預設**不安裝** udisks2 或任何桌面自動掛載機制，插入 USB 硬碟後僅會出現區塊裝置，需手動掛載或自行部署方案[^arch-udisks]。

Ubuntu 24.04 LTS（Noble Numbat）的相關套件版本如下[^ubuntu-udisks2][^ubuntu-gvfs][^ubuntu-gnomeshell]：

| 套件 | 版本 | 說明 |
|---|---|---|
| udisks2 | 2.10.1-6ubuntu1.5（amd64／i386，含安全性更新） | 其他架構的基礎版本為 2.10.1-6build1 |
| gvfs | 1.54.4-0ubuntu1~24.04.5（amd64／i386，含安全性更新） | 其他架構的基礎版本為 1.54.0-1ubuntu2 |
| gnome-shell | 46.0-0ubuntu6~24.04.17（amd64，含安全性更新） | 對應 GNOME 46 |

由此可見，Ubuntu 24.04 LTS 的 udisks2 停留在 2.10.x 分支，而上游已於 2.12.0 加入 `udisksctl drive-set-standby` 等新功能，尚未進入該 LTS 版本[^udisks-repo][^ubuntu-udisks2]。

---

## 八、為何 systemd 的機制不負責熱插拔

systemd 對掛載的原生機制是 `.mount` 與 `.automount` 單元，其來源有三[^systemd-mount][^arch-systemd]：

- 由 `systemd-fstab-generator` 從 `/etc/fstab` 產生；
- 由 `systemd-gpt-auto-generator` 依 GPT 分割區型別 GUID 產生；
- 由 `systemd-mount` 動態產生暫時性單元。

其中 `systemd-gpt-auto-generator` 依據「可探索分割區規格（Discoverable Partitions Specification）」在開機早期探索內接磁碟上的 `root`、`home`、`srv`、`var`、`swap`、ESP 等分割區並建立掛載單元，其前提是所有分割區必須與 ESP 位於同一顆實體磁碟，且需為 GPT 分割表[^dps][^systemd-gpt][^arch-systemd]。這套機制**僅在開機早期執行、且僅適用於內接固定磁碟**，並非為執行期熱插拔的 USB 裝置設計[^dps][^systemd-gpt]。

至於 `systemd-remount-fs.service`，其職責是套用 fstab 或分割表提供的掛載選項到根檔案系統、`/usr` 與核心 API 檔案系統，與可移除媒體的自動掛載無關[^systemd-remount]。

結論是：**systemd 本身沒有預設的「熱插拔即掛載」服務**，這項工作由前述桌面堆疊承擔；若要在 udev 規則中整合 systemd，需自行撰寫規則呼叫 `systemd-mount`[^arch-udev][^systemd-mount]。

---

## 九、替代與補充方案

除 GNOME 桌面堆疊外，Linux 生態中尚有數種自動掛載方案，適用於伺服器、無桌面環境或需自訂行為的情境[^arch-udisks][^arch-autofs][^systemd-mount]：

| 方案 | 是否需 udisks | 是否需桌面環境 | 適用情境 | 備註 |
|---|---|---|---|---|
| GNOME Shell + GVfs + udisks2 | 是 | 是 | Ubuntu 桌面版預設體驗 | 開箱即用 |
| udiskie | 是 | 否 | 需要托盤圖示與 LUKS 密碼快取 | Python 撰寫，監聽 udisks2 D-Bus 訊號 |
| udevil + devmon | 否 | 否 | 輕量、無 D-Bus 環境 | 以 SUID 執行檔運作，可透過 `devmon@.service` 啟動 |
| autofs | 否 | 否 | 可預期、固定或網路掛載 | 核心層隨選掛載，需手動撰寫 map 檔 |
| systemd `.automount` | 否 | 否 | 已知 UUID 的單一裝置 | 支援閒置逾時自動卸載 |
| usbmount | 否 | 否 | 舊式或嵌入式系統 | 以 udev 規則觸發，維護狀態不佳 |

其中 systemd 的隨選掛載範例為在 fstab 中加入[^systemd-mount]：

```
UUID=xxxx-xxxx  /mnt/usb  auto  nofail,x-systemd.automount,x-systemd.idle-timeout=1min  0  0
```

需注意這些方案皆需事先得知裝置的 UUID 或標籤，對於任意未知的 USB 隨身碟並不適用[^arch-autofs][^systemd-mount]。

---

## 十、Snap 沙箱的存取限制

Ubuntu 以 Snap 打包的應用程式受到嚴格沙箱限制，預設**無法**存取 udisks2 掛載於 `/media`、`/run/media` 或 `/mnt` 下的裝置。需透過 `removable-media` 介面授予存取權[^snap-removable]：

- 該介面提供對 `/media`、`/run/media`、`/mnt` 中可移除儲存裝置的讀寫存取；
- **不會自動連接**，需使用者執行 `snap connect <snap>:removable-media` 或由發佈者在商店層級申請自動連接；
- 對於主要瀏覽器、媒體編輯器、播放器與錄製器等類型的 snap，商店可能允許自動連接；
- 自 snapd 2.36 起，存取範圍亦納入 `/mnt`。

因此，若某個 snap 形式的檔案管理員要能顯示自動掛載的 USB 硬碟，必須在其 `snapcraft.yaml` 中宣告 `plugs: [removable-media]` 並取得相應授權[^snap-removable]。

---

## 十一、已知問題

udisks2 與桌面自動掛載在實務上曾出現以下問題：

- **硬碟待機計時器失效**：udisks2 會定期輪詢 S.M.A.R.T. 資料，可能導致硬碟無法進入待機，Launchpad 錯誤報告 #1281588 記錄此問題[^lp-1281588]。
- **NTFS 選項變更造成的相容性問題**：udisks 2.8.2 起在 ntfs-3g 預設選項中加入 `windows_names`，會阻擋建立 `nul`、`con` 等在 Windows 上非法的檔名，曾導致 Steam Proton 在 NTFS 磁碟上初始化失敗；可於 `/etc/udisks2/mount_options.conf` 覆寫[^arch-udisks][^udisks-mountopts]。
- **VeraCrypt 支援預設關閉**：需手動建立 `/etc/udisks2/tcrypt.conf`（即使為空檔）才會探測 VeraCrypt 磁碟區，此為效能考量下的刻意設計[^udisks-issue589]。
- **polkit 未授權錯誤**：在沒有 polkit 驗證代理程式的工作階段（例如純 SSH 連線）中，掛載會因未授權而失敗[^udisks-polkit]。
- **停用自動掛載設定偶有失效**：社群曾回報在 GNOME 46（Ubuntu 24.04）中，`gsettings set org.gnome.desktop.media-handling automount false` 的行為與預期不符；由於 `should_automount` 是 gvfs 內部旗標，且 GNOME Shell 為決策者，設定變更的生效路徑可能因版本而異，遇到此情況建議同時確認 GNOME Shell 程序是否已重新載入設定[^askubuntu-automount][^gnome-automount]。

---

## 十二、來源可信度評估

本報告的事實來源可依可靠度分為三類，讀者宜據此調整採信程度：

1. **第一手程式原始碼與官方規格（最高可信度）**：GVfs 的 `gvfsudisks2volumemonitor.c`、`gvfsudisks2volume.c`、`what-is-shown.txt`，GNOME Shell 的 `automountManager.js` 與 `autorunManager.js`，`gsettings-desktop-schemas` 的 schema XML，udisks2 官方 API 文件與 man page，以及 systemd／UAPI Group 的規格文件。本報告中關於「誰讀取哪個 GSettings 鍵」「udev 不掛載」等關鍵結論，皆以此類來源為準[^gvfs-monitor][^gvfs-volume][^gnome-automount][^gsettings-schema][^udisks-mountopts][^arch-udev]。
2. **發行版套件資料庫（高可信度）**：packages.ubuntu.com 的版本資訊，用於確認 Ubuntu 24.04 LTS 的實際套件版本[^ubuntu-udisks2][^ubuntu-gvfs][^ubuntu-gnomeshell]。
3. **社群文件（中等可信度）**：Arch Wiki 與 Launchpad／AskUbuntu。Arch Wiki 技術嚴謹、更新頻繁，但描述的是 Arch 而非 Ubuntu 的預設組態，兩者在套件版本與預設值上可能不同；社群問答與錯誤報告則可能因版本而異或已被修復，僅可作為現象佐證[^arch-udev][^arch-udisks][^lp-1281588][^askubuntu-automount]。

另需說明本報告的**限制**：由於本研究以公開文件與官方原始碼為主，未在實機上以 `dbus-monitor`、`udevadm monitor` 等工具實測驗證時序圖中的毫秒級延遲，該圖僅表達因果順序；此外，gnome-shell 與 gvfs 為快速演進的專案，元件職責可能隨版本調整，實作細節應以讀者手上發行版的原始碼為最終依據。

---

## 參考文獻

[^udisks-arch]: Arch Wiki. (n.d.). *Udisks*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Udisks

[^udisks-api]: storaged-project. (n.d.). *UDisks2 API documentation*. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/

[^udisks-mountopts]: storaged-project. (n.d.). *Configurable mount options*. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/mount_options.html

[^udisks-polkit]: storaged-project. (n.d.). *UDisks polkit actions*. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/udisks-polkit-actions.html

[^udisks-man]: Debian Project. (n.d.). *udisks(8) manual page*. Retrieved 2026-12-11, from https://manpages.debian.org/testing/udisks2/udisks.8.en.html

[^udisks-repo]: storaged-project. (2026, November 12). *udisks: The UDisks project* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/udisks

[^udisks-issue589]: storaged-project. (n.d.). *VeraCrypt support requires tcrypt.conf* [Issue #589]. GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/udisks/issues/589

[^gvfs-monitor]: GNOME Project. (n.d.). *gvfsudisks2volumemonitor.c* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/GNOME/gvfs/blob/master/monitor/udisks2/gvfsudisks2volumemonitor.c

[^gvfs-volume]: GNOME Project. (n.d.). *gvfsudisks2volume.c* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/GNOME/gvfs/blob/master/monitor/udisks2/gvfsudisks2volume.c

[^gvfs-shown]: GNOME Project. (n.d.). *what-is-shown.txt* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/GNOME/gvfs/blob/master/monitor/udisks2/what-is-shown.txt

[^gnome-automount]: GNOME Project. (n.d.). *automountManager.js* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/GNOME/gnome-shell/blob/main/js/ui/components/automountManager.js

[^gnome-autorun]: GNOME Project. (n.d.). *autorunManager.js* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/GNOME/gnome-shell/blob/main/js/ui/components/autorunManager.js

[^gsettings-schema]: GNOME Project. (n.d.). *org.gnome.desktop.media-handling.gschema.xml.in* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/GNOME/gsettings-desktop-schemas/blob/main/schemas/org.gnome.desktop.media-handling.gschema.xml.in

[^nautilus-prefs]: GNOME Project. (n.d.). *nautilus-global-preferences.c* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/GNOME/nautilus/blob/main/src/nautilus-global-preferences.c

[^arch-udev]: Arch Wiki. (n.d.). *udev*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Udev

[^arch-systemd]: Arch Wiki. (n.d.). *systemd*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Systemd

[^arch-autofs]: Arch Wiki. (n.d.). *Autofs*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Autofs

[^systemd-mount]: systemd Project. (n.d.). *systemd.mount(5) manual page*. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/systemd.mount.html

[^systemd-gpt]: systemd Project. (n.d.). *systemd-gpt-auto-generator(8) manual page*. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/systemd-gpt-auto-generator.html

[^systemd-remount]: systemd Project. (n.d.). *systemd-remount-fs.service(8) manual page*. Retrieved 2026-12-11, from https://www.freedesktop.org/software/systemd/man/systemd-remount-fs.service.html

[^dps]: UAPI Group. (n.d.). *Discoverable partitions specification*. Retrieved 2026-12-11, from https://uapi-group.org/specifications/specs/discoverable_partitions_specification/

[^snap-removable]: Canonical. (n.d.). *removable-media interface*. Snapcraft documentation. Retrieved 2026-12-11, from https://snapcraft.io/docs/reference/interfaces/removable-media-interface

[^ubuntu-udisks2]: Canonical. (n.d.). *Ubuntu package: udisks2 in noble*. Retrieved 2026-12-11, from https://packages.ubuntu.com/noble/udisks2

[^ubuntu-gvfs]: Canonical. (n.d.). *Ubuntu package: gvfs in noble*. Retrieved 2026-12-11, from https://packages.ubuntu.com/noble/gvfs

[^ubuntu-gnomeshell]: Canonical. (n.d.). *Ubuntu package: gnome-shell in noble*. Retrieved 2026-12-11, from https://packages.ubuntu.com/noble/gnome-shell

[^lp-1281588]: Canonical. (2014, February 19). *Bug #1281588: udisks2 S.M.A.R.T. polling prevents disk standby*. Launchpad. Retrieved 2026-12-11, from https://bugs.launchpad.net/ubuntu/+source/udisks2/+bug/1281588

[^askubuntu-automount]: Ask Ubuntu. (n.d.). *Ubuntu 24.04 GNOME: how to disable automount*. Retrieved 2026-12-11, from https://askubuntu.com/questions/1568278/24-04-gnome-how-to-disable-automount
