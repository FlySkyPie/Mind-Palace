# 在 Linux 掛載 USB 儲存裝置：只能使用 `/dev/sdX` 嗎？`/dev/disk` 也可以嗎？

## 摘要

結論先講：**不需要**只能使用 `/dev/sdX`（或 `/dev/nvmeXnY`、`/dev/mmcblkX`）這種核心裝置節點，`/dev/disk/by-*` 路徑也**完全可以用來掛載**，甚至用 `UUID=`、`LABEL=`、`PARTUUID=`、`PARTLABEL=` 這類「標籤（tag）」更被官方推薦。

關鍵在於理解 `/dev/disk` 不是另一種裝置，而是一層**由使用者空間的 udev 建立的符號連結（symlink）目錄**。這些符號連結最終都指向同一個核心裝置節點（例如 `/dev/sda1`）[^udev7][^archpbn]。因此 `mount /dev/sda1 /mnt`、`mount /dev/disk/by-uuid/XXXX /mnt` 與 `mount UUID=XXXX /mnt` 三者指向的是同一個裝置，差別只在「名字的穩定性」與「可讀性」[^mount8]。

`mount(8)` 手冊明確指出：核心裝置名稱本身不穩定，硬體重設或增減裝置都會導致名稱改變，因此強烈建議改用 `UUID` 或 `LABEL` 這類檔案系統／分割區識別碼；而且因為 `mount` 內部本來就會解析 udev 符號連結，把符號連結寫進 `/etc/fstab` **相對標籤沒有任何好處**[^mount8]。

---

## 背景：為什麼會有「只能用 `/dev/sdX`」的誤解

核心（kernel）本身只認得依「探索順序」動態指派的裝置名稱，例如 `/dev/sda`、`/dev/sdb`、`/dev/nvme0n1`、`/dev/mmcblk0`[^udev7]。這些名稱的問題是：

- 名稱由探索順序決定，順序是任意的。
- 因此同一顆硬碟在不同開機、不同插槽、增減其他裝置後，可能從 `/dev/sda` 變成 `/dev/sdb`[^archpbn]。
- 嚴重時會導致系統無法開機、kernel panic，或裝置「消失」[^archpbn]。

`/dev/disk/by-*` 就是為了解決這個問題而存在的「持久化裝置命名（persistent block device naming）」機制[^archpbn]。

---

## `/dev/disk` 是什麼？它與 `/dev/sdX` 的關係

`udev(7)` 手冊說明：udev 負責供給系統裝置事件、管理裝置節點權限，並且**可能在 `/dev/` 目錄中建立額外的符號連結**；核心通常只指派不可預測的裝置名稱，而「有意義的符號連結」提供了依裝置屬性可靠識別裝置的方法[^udev7]。

換句話說：

| 路徑 | 是什麼 | 誰建立 | 是否持久 |
|---|---|---|---|
| `/dev/sda1`、`/dev/nvme0n1p1` | 真正的核心裝置節點 | Linux 核心 | 否，依探索順序變動[^archpbn] |
| `/dev/disk/by-uuid/` | 指向核心節點的符號連結 | udev | 是（檔案系統 UUID）[^archpbn] |
| `/dev/disk/by-label/` | 指向核心節點的符號連結 | udev | 是（使用者指定的檔案系統標籤）[^archpbn] |
| `/dev/disk/by-id/` | 指向核心節點的符號連結 | udev | 是（硬碟序號／WWN；USB 裝置會是 `usb-*`）[^archpbn][^sd60] |
| `/dev/disk/by-path/` | 指向核心節點的符號連結 | udev | 是，但換插槽即改變[^archpbn] |
| `/dev/disk/by-partuuid/` | 指向核心節點的符號連結 | udev | 是（GPT 分割區 UUID）[^archpbn][^sd60] |
| `/dev/disk/by-partlabel/` | 指向核心節點的符號連結 | udev | 是（GPT 分割區名稱）[^archpbn][^sd60] |
| `/dev/disk/by-diskseq/` | 指向核心節點的符號連結 | udev | 是（裝置序號）[^sd60] |

以下是它們的關係示意圖：

```mermaid
graph LR
    K["Linux 核心<br/>指派裝置節點"] --> SD["/dev/sda1<br/>(真正的裝置節點)"]
    U["systemd-udevd<br/>套用 60-persistent-storage.rules"] -->|建立符號連結| D1["/dev/disk/by-uuid/&lt;FS-UUID&gt;"]
    U -->|建立符號連結| D2["/dev/disk/by-label/&lt;LABEL&gt;"]
    U -->|建立符號連結| D3["/dev/disk/by-id/usb-&lt;序號&gt;-part1"]
    U -->|建立符號連結| D4["/dev/disk/by-path/pci-...-usb-0:1:1-part1"]
    U -->|建立符號連結| D5["/dev/disk/by-partuuid/&lt;PART-UUID&gt;"]
    D1 -.->|symlink 指向| SD
    D2 -.->|symlink 指向| SD
    D3 -.->|symlink 指向| SD
    D4 -.->|symlink 指向| SD
    D5 -.->|symlink 指向| SD
    M["mount / fstab"] -->|"UUID= / LABEL= (內部解析)"| D1
    M -->|可直接指定路徑| D3
```

`/dev/disk/by-*` 目錄中的每一項都是**符號連結**，且使用相對路徑回指核心節點。例如 Arch Wiki 上的 `by-uuid` 範例輸出[^archpbn]：

```text
$ ls -l --time-style=+ /dev/disk/by-uuid/
total 0
lrwxrwxrwx 1 root root 10  0a3407de-014b-458b-b5c1-848e92a327a3 -> ../../sda2
lrwxrwxrwx 1 root root 10  b411dc99-f0a0-4c87-9e05-184977be8539 -> ../../sda3
lrwxrwxrwx 1 root root 10  CBB6-24F2 -> ../../sda1
lrwxrwxrwx 1 root root 10  F4CA-5D75 -> ../../mmcblk0p1
```

`../../sda2` 的意思是「從 `/dev/disk/by-uuid/` 往上兩層回到 `/dev/`，再指向 `sda2`」[^archpbn]。

---

## 誰建立了 `/dev/disk`？——udev 與 60-persistent-storage.rules

建立流程如下：

1. 核心偵測到硬體（例如插入 USB 隨身碟），發出 uevent。
2. `systemd-udevd` 收到事件，依序讀取規則目錄：`/etc/udev/rules.d`（優先權最高）> `/run/udev/rules.d` > `/usr/lib/udev/rules.d` > `/usr/local/lib/udev/rules.d`；規則檔必須是 `.rules` 結尾[^udev7]。
3. 內建的 `60-persistent-storage.rules` 比對區塊裝置，預設提供四種命名方案：`by-label`、`by-uuid`、`by-id`、`by-path`；若磁碟使用 GPT（GUID Partition Table），則額外提供 `by-partlabel` 與 `by-partuuid`[^archpbn]。
4. 每條規則透過 `SYMLINK+=` 增加要建立的符號連結名稱。`udev(7)` 對 `SYMLINK` 的說明是：「**The name of a symlink targeting the node. Every matching rule adds this value to the list of symlinks to be created.**」[^udev7]
5. `/dev/disk/` 底下的目錄是**動態建立與銷毀**的，取決於當下是否存在對應裝置[^archpbn]。

在 systemd 原始碼中，這個規則是 Meson 模板檔 `rules.d/60-persistent-storage.rules.in`，實際產生的符號連結包含 `by-label`、`by-uuid`、`by-id`（`nvme-*`、`virtio-*`、`scsi-*`、`usb-*`、`wwn-*` 等）、`by-path`、`by-partlabel`、`by-partuuid`、`by-diskseq`[^sd60]。其中 `by-uuid` 的規則行如下[^sd60]：

```udev
ENV{ID_FS_USAGE}=="filesystem|other|crypto", ENV{ID_FS_UUID_ENC}=="?*", SYMLINK+="disk/by-uuid/$env{ID_FS_UUID_ENC}"
```

對 USB 儲存裝置而言，`by-id` 會出現 `usb-<廠商>_<型號>_<序號>` 形式的名稱，這也是 udev 針對 USB 匯流排（`ID_BUS=="usb"`）建立的方案之一[^sd60]。

---

## 直接用答案回答：`/dev/disk` 可以掛載嗎？

可以。以下四種寫法在現代 Linux 上都有效，指向同一個裝置：

```bash
# 1. 原始核心節點（可行，但不建議寫進 fstab）
mount /dev/sdb1 /mnt

# 2. udev 的 by-uuid 符號連結（可行）
mount /dev/disk/by-uuid/0a3407de-014b-458b-b5c1-848e92a327a3 /mnt

# 3. udev 的 by-id 符號連結（可行；USB 裝置常見）
mount /dev/disk/by-id/usb-Generic_Flash_Disk_12345678-0:1 /mnt

# 4. 標籤（官方推薦；mount 內部會解析）
mount UUID=0a3407de-014b-458b-b5c1-848e92a327a3 /mnt
mount LABEL=MyUSB /mnt
```

`mount(8)` 手冊在「Indicating the device and filesystem」一節寫道：「**The device names of disk partitions are unstable; hardware reconfiguration, and adding or removing a device can cause changes in names. This is the reason why it's strongly recommended to use filesystem or partition identifiers like UUID or LABEL.**」並列出支援的標籤 `LABEL=`、`UUID=`、`PARTLABEL=`、`PARTUUID=`[^mount8]。

同一節又說：「**The recommended setup is to use tags (e.g. UUID=uuid) rather than /dev/disk/by-{label,uuid,id,partuuid,partlabel} udev symlinks in the /etc/fstab file. Tags are more readable, robust and portable. The mount(8) command internally uses udev symlinks, so the use of symlinks in /etc/fstab has no advantage over tags.**」[^mount8]

這段話是整題的核心：`/dev/disk/by-*` **可以**用，但既然 `mount` 內部本來就會把 `UUID=` 解析成 udev 符號連結，直接寫符號連結並沒有額外好處，反而較不可讀[^mount8]。

---

## 符號連結會被跟隨嗎？——canonicalize 行為

會。`mount` 預設會「canonicalize」所有路徑（不論來自命令列或 fstab），也就是解析掉符號連結、取得不含符號連結的絕對路徑[^mount8]。

若要停用此行為，`mount(8)` 提供 `-c` / `--no-canonicalize`，其說明為「**Do not canonicalize any paths or tags during the mount process.**」，並註明它主要供 mount helper 使用（其內部會呼叫 `mount -i`），一般掛載操作**極不建議**使用[^mount8]。另外還有 fstab 選項 `X-mount.nocanonicalize[=type]`，可針對 source 或 target 停用 canonicalization，但**不影響** `LABEL=`、`UUID=` 這類標籤的轉換[^mount8]。

實務意義：除非你有「刻意在符號連結上做 bind mount」之類的特殊需求，否則不需要理會這兩個選項。

---

## fstab 該怎麼寫？

`fstab(5)` 在「The first field (fs_spec)」一節說明：此欄位描述要掛載的區塊特殊裝置；對一般掛載而言，它會存放**指向**區塊特殊裝置節點的連結，例如 `/dev/cdrom` 或 `/dev/sdb7`[^fstab5]。同一節接著寫道[^fstab5]：

> **LABEL=\<label\> or UUID=\<uuid\> may be given instead of a device name. This is the recommended method, as device names are often a coincidence of hardware detection order, and can change when other disks are added or removed.**

並補充「**It's also possible to use PARTUUID= and PARTLABEL=.**」[^fstab5]

也就是說，`fstab` 的裝置欄位本來就接受「指向裝置節點的連結」，而官方建議的寫法是標籤。USB 儲存裝置的實務範例如下：

```fstab
# <device>   <dir>          <type>  <options>                                <dump> <fsck>
UUID=0a3407de-014b-458b-b5c1-848e92a327a3  /mnt/usb-ext4  ext4  defaults,nofail,x-systemd.device-timeout=5  0  2
LABEL=MyUSB                                /mnt/usb-vfat  vfat  nofail,users,uid=1000,gid=1000              0  0
```

其中 `nofail` 與 `x-systemd.device-timeout=5` 對「外接、可能沒插的裝置」特別重要：可避免開機時因找不到裝置而卡住。

如何取得這些值（唯讀查詢）：

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,PARTUUID
ls -l /dev/disk/by-uuid/ /dev/disk/by-id/
```

---

## 各種命名方案的優劣比較

| 寫法 | 優點 | 缺點 |
|---|---|---|
| `/dev/sdX` | 直觀、手動除錯最快 | 名稱隨探索順序變動，不應寫進設定檔[^mount8][^archpbn] |
| `UUID=`（檔案系統 UUID） | 唯一、跨機器可攜、官方推薦[^fstab5] | 重新格式化後會改變；人眼不易辨識 |
| `LABEL=`（檔案系統標籤） | 可讀性高、硬體變動時仍有效[^fstab5] | 可能重複（兩顆都叫 `MyUSB`）；不是所有檔案系統都支援 |
| `PARTUUID=` / `PARTLABEL=` | 不因 `mkfs`/`mkswap` 而改變，適用 GPT[^mount8] | 僅 GPT 支援；可讀性較低 |
| `/dev/disk/by-id/...` | 硬體層級穩定（序號／WWN）[^archpbn][^sd60] | 名稱冗長；分割區編號可能因重排而變；`mount(8)` 認為相對標籤無優勢[^mount8] |
| `/dev/disk/by-path/...` | 可對應實體插槽位置[^archpbn] | 換插槽即失效 |

---

## 需要注意的細節

1. **`/dev/disk/by-id/` 對 USB 的穩定性有例外**：其名稱來自裝置序號／WWN[^sd60]，若隨身碟本身不提供序號，`by-id` 可能不產生或無法唯一識別。這種情況下 `UUID=` 通常更可靠。
2. **`by-uuid` 是「檔案系統」層級**：重新格式化（`mkfs`）會產生新 UUID，舊的 `fstab` 條目就會失效；相對地 `PARTUUID=`／`PARTLABEL=` 不受 `mkfs`／`mkswap` 影響[^mount8]。
3. **`/dev/disk` 底下的目錄是動態的**：沒有對應裝置時目錄可能不存在，`fstab` 檢查與自動化腳本不應假設它一定存在[^archpbn]。
4. **`/dev/disk` 不是一種新的裝置類型**：它只是符號連結的集合，真正的裝置節點永遠在 `/dev/` 下[^udev7][^archpbn]。
5. **`by-diskseq` 的存在**：除了常被討論的四到六種方案，systemd 的規則檔也會建立 `/dev/disk/by-diskseq/`[^sd60]，網路上的舊教學常未提及。
6. **桌面自動掛載走的路徑不同**：GNOME／KDE 等桌面環境透過 udisks2 自動掛載時，通常會以 `UUID=`／`LABEL=` 為基礎尋找裝置，而不是寫死 `/dev/sdX`；這與本報告的手動掛載結論一致。

---

## 結論

- **不是**只能使用 `/dev/sdX`。`/dev/disk/by-*` 路徑**可以**直接用於 `mount`。
- `/dev/disk` 是 udev 建立的**符號連結目錄**，由 `60-persistent-storage.rules` 產生，內容指向真正的核心裝置節點[^archpbn][^udev7][^sd60]。
- `mount(8)` 預設會跟隨符號連結並做 canonicalization[^mount8]。
- 官方建議：`/etc/fstab` 使用 `UUID=` 或 `LABEL=`（GPT 另可用 `PARTUUID=`／`PARTLABEL=`），因為 `mount` 內部本來就會解析 udev 符號連結，直接寫符號連結並無優勢[^mount8][^fstab5]。
- 對 USB 外接裝置，記得加上 `nofail` 與合理的裝置逾時，避免未插裝置時開機卡住。

---

## 參考文獻

[^archpbn]: Arch Wiki. (n.d.). *Persistent block device naming*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Persistent_block_device_naming

[^mount8]: Arch Linux. (n.d.). *mount(8) — mount a filesystem*. Retrieved 2026-12-11, from https://man.archlinux.org/man/mount.8

[^fstab5]: Arch Linux. (n.d.). *fstab(5) — static information about the filesystems*. Retrieved 2026-12-11, from https://man.archlinux.org/man/fstab.5

[^udev7]: Arch Linux. (n.d.). *udev(7) — Dynamic device management*. Retrieved 2026-12-11, from https://man.archlinux.org/man/udev.7

[^sd60]: systemd. (n.d.). *rules.d/60-persistent-storage.rules.in* [Computer software]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/systemd/systemd/main/rules.d/60-persistent-storage.rules.in
