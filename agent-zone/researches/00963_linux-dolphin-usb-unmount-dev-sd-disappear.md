# 為何在 Dolphin 卸載 USB 磁碟機後，`/dev/sd*` 裝置節點會消失？

## 摘要

在 KDE 的 Dolphin 檔案管理員中對 USB 隨身碟執行「安全移除（Safely Remove）」後，對應的裝置節點（例如 `/dev/sdb`、`/dev/sdb1`）會從檔案系統中消失。這並非單純的「卸載檔案系統（unmount）」所致，而是因為「安全移除」對 USB 裝置觸發了**整條裝置鏈的拆除**：udisks2 先以 SCSI 命令要求裝置停止，再透過 sysfs 的 `remove` 介面讓 USB 裝置從匯流排上除役，核心隨後以 `device_del()` 流程移除對應的區塊裝置，而 `/dev/` 下的節點本身則由核心的 **devtmpfs** 直接 `unlink`，並非由 udev 刪除。本報告逐層拆解此因果鏈。

---

## 1. 問題界定：兩種操作，兩種結果

使用者常把「卸載（Unmount）」與「安全移除（Safely Remove / Eject）」混為一談，但在 Linux 上這是兩件不同層級的事：

| 操作 | 作用層級 | `/dev/sd*` 是否消失 | 裝置是否仍供電 |
|---|---|---|---|
| **卸載（Unmount）** | 檔案系統層 | 否 | 是 |
| **安全移除（PowerOff）** | 整台裝置／匯流排層 | 是 | 否（除役） |

- 單純卸載只會把檔案系統從掛載點脫離，核心仍然知道該區塊裝置的存在，`/dev/sdb` 依然存在，可立即重新掛載。
- 安全移除則會進一步要求裝置停止、讓 USB 裝置從匯流排除役，核心因此移除區塊裝置，節點才隨之消失。

因此「為什麼節點會消失」的核心答案是：**安全移除讓核心移除了整個區塊裝置（`del_gendisk`），而不只是卸載檔案系統。**

---

## 2. 整體因果鏈

下圖描述從使用者點擊 Dolphin 選單，到 `/dev/sdb` 消失的完整流程：

```mermaid
flowchart TD
    A["使用者在 Dolphin 點擊『安全移除』"] --> B["Dolphin Places 面板<br/>呼叫 Solid::StorageAccess::teardown()"]
    B --> C["KDE Solid 框架<br/>UDisks2 後端"]
    C --> D["udisksd 常駐程式<br/>org.freedesktop.UDisks2"]
    D --> D1["1. Filesystem.Unmount<br/>卸載各掛載的檔案系統"]
    D1 --> D2["2. Drive.PowerOff<br/>SCSI SYNCHRONIZE CACHE 0x35"]
    D2 --> D3["3. SCSI START STOP UNIT 0x1b"]
    D3 --> D4["4. 寫入 USB sysfs 的 remove 檔案<br/>USB 裝置除役"]
    D4 --> E["核心 USB 子系統<br/>usb_stor_disconnect()"]
    E --> F["核心 SCSI 層<br/>scsi_remove_host() → sd_remove()"]
    F --> G["核心區塊層<br/>del_gendisk() 移除區塊裝置"]
    G --> H["devtmpfs 核心執行緒<br/>vfs_unlink() 直接刪除 /dev/sdb"]
    G --> I["kobject_uevent(KOBJ_REMOVE)<br/>netlink 廣播 remove 事件"]
    I --> J["udev 移除符號連結與資料庫項目<br/>/dev/disk/by-id/* 等"]
```

關鍵在於：**「移除 `/dev/` 節點」與「送出 remove 事件」是兩個先後發生、由不同元件負責的動作**，且順序是「核心先刪節點，再通知 udev」。以下逐層說明。

---

## 3. 第一階段：Dolphin 如何下達指令

### 3.1 Dolphin 只呼叫一個抽象方法

Dolphin 本身並不區分「卸載」與「安全移除」的底層差異，它透過 KDE 的 **Solid** 裝置抽象框架呼叫同一個方法 `Solid::StorageAccess::teardown()`[^solid-readme]。Solid 是 KDE 的硬體抽象層，在 Linux 上使用 **UDisks2 後端**，把請求轉譯為對 udisksd 的 D-Bus 呼叫[^solid-teardown]。

### 3.2 Solid 的多步拆除流程

在 Solid 的 UDisks2 後端實作（`udisksstorageaccess.cpp`）中，`teardown()` 會依序執行[^solid-teardown]：

1. 對每個已掛載的區塊裝置物件呼叫 **`Filesystem.Unmount`**。
2. 若為已解鎖的 LUKS 加密容器，呼叫 **`Encrypted.Lock`** 關閉加密層。
3. 卸載完成後，檢查 Drive 物件：
   - 若 `MediaRemovable=true`、`MediaAvailable=true` 且非光碟，呼叫 **`Drive.Eject`**。
   - 否則若 `CanPowerOff=true` 且非光碟，呼叫 **`Drive.PowerOff`**。

對一般 USB 隨身碟而言，走的是 **`Drive.PowerOff`** 路徑，這正是節點消失的關鍵。

---

## 4. 第二階段：udisks2 的三個 D-Bus 方法

UDisks2 在 D-Bus 上提供了三個層級不同的方法，理解其差異即能理解節點存亡[^udisks-drive][^udisks-fs]：

### 4.1 `Filesystem.Unmount`

位於介面 `org.freedesktop.UDisks2.Filesystem`，作用於區塊裝置物件（如 `/org/freedesktop/UDisks2/block_devices/sdb1`）。它只卸載該檔案系統（底層為 `umount`），若掛載點由 udisks 建立則一併移除。**不會**對裝置發出 SCSI 命令，也**不會**移除 `/dev` 節點[^udisks-fs]。

### 4.2 `Drive.Eject`

位於介面 `org.freedesktop.UDisks2.Drive`，作用於 Drive 物件。官方文件說明[^udisks-drive]：

> 「從磁碟機退出媒體。這只對具有可移除媒體的磁碟機有意義。在某些硬體上媒體可能被實體退出，在其他硬體上僅退出光碟；在某些硬體上可能不做任何實體動作，但可能使硬體顯示『現在可以安全移除裝置』。」

對光碟機而言，它使用 `CDROMEJECT` ioctl 實體退出托盤；對讀卡機等則可能僅釋放媒體。

### 4.3 `Drive.PowerOff`（安全移除的核心）

同樣位於 `org.freedesktop.UDisks2.Drive` 介面。官方文件說明[^udisks-drive]：

> 「安排磁碟機被安全移除並關閉電源。在作業系統端，這包括確保沒有行程正在使用該磁碟機，然後要求將進行中的緩衝區與快取提交至穩定儲存。關閉電源的確切步驟取決於磁碟機本身與所用的互連。對於透過 USB 連接的磁碟機，效果是 USB 裝置將被除役（deconfigured），接著停用其上遊的 hub 埠。」

對應的原始碼實作（`udiskslinuxdrive.c` 的 `handle_power_off`）步驟如下[^udisks-src]：

1. **準備階段**：逐一對磁碟機關聯的區塊裝置呼叫 `fsync()`，沖刷待寫資料。
2. **SCSI `SYNCHRONIZE CACHE (10)`（opcode `0x35`）**：透過 `SG_IO` 送出，確保裝置的寫入快取已落實到穩定儲存。
3. **SCSI `START STOP UNIT`（opcode `0x1b`）**：其餘 CDB 位元組清零，要求裝置停止。
4. **USB sysfs 除役**：透過 udev 找到 USB 父裝置，對其 sysfs 路徑下的 `remove` 檔案寫入換行，觸發 USB 熱插拔除役。

`udisksctl(1)` 手冊頁對 `power-off` 的敘述與此一致[^udisksctl]。

> 註：上述兩個 SCSI 命令的失敗會被記錄但不視為致命，因為部分 USB 轉 SATA 橋接晶片未必支援[^udisks-src]。

---

## 5. 第三階段：核心如何拆除裝置

當 `PowerOff` 對 USB sysfs 寫入 `remove` 後，核心依序執行以下拆除動作：

### 5.1 USB 子系統：`usb_stor_disconnect()`

USB 大量儲存類別驅動（`drivers/usb/storage/usb.c`）的 `usb_stor_disconnect()` 會呼叫 `quiesce_and_remove_host()`[^linux-usb-storage]：

```c
static void quiesce_and_remove_host(struct us_data *us) {
    struct Scsi_Host *host = us_to_host(us);
    ...
    cancel_delayed_work_sync(&us->scan_dwork);
    scsi_remove_host(host);   /* 觸發後續有序拆除 */
    ...
}
```

### 5.2 SCSI 層：`scsi_remove_host()` 與 `sd_remove()`

`scsi_remove_host()` 將 SCSI host 狀態設為 `SHOST_CANCEL`、`SHOST_DEL`，使得該 host 上的所有 SCSI 裝置被拆除；對磁碟型裝置即呼叫 **sd** 驅動的 `sd_remove()`[^linux-hosts][^linux-sd]：

```c
static void sd_remove(struct scsi_device *sdp) {
    ...
    if (scsi_autopm_get_device(sdkp->device) < 0)
        blk_mark_disk_dead(sdkp->disk);   /* 避免 I/O 永久阻塞 */
    device_del(&sdkp->disk_dev);
    del_gendisk(sdkp->disk);              /* 移除區塊裝置與其分割區 */
    ...
}
```

原始碼註解說明了為何先呼叫 `blk_mark_disk_dead()`：若裝置在執行期暫停時被拔除，請求佇列會停留在僅電源管理狀態，任何由 `del_gendisk()` 提交的 I/O 都將無限等待[^linux-sd]。

### 5.3 區塊層：`del_gendisk()` 移除區塊裝置

`del_gendisk()` → `__del_gendisk()` 會清除所有分割區並把區塊裝置從系統登錄中移除[^linux-genhd]。至此，核心已經不再擁有 `/dev/sdb` 這個區塊裝置的登錄。

---

## 6. 第四階段：`/dev/sdb` 節點是誰刪除的？

這是本問題最容易被誤解的一點。答案是：**核心本身（devtmpfs）刪除節點，不是 udev。**

### 6.1 現代 Linux 的 `/dev` 是 devtmpfs

現代散布版普遍啟用核心選項 `CONFIG_DEVTMPFS`，並由 `CONFIG_DEVTMPFS_MOUNT` 讓核心在開機時自動把 devtmpfs 掛載於 `/dev`[^udev-man][^wiki-udev]。可用以下指令確認：

```
$ mount | grep "^devtmpfs "
devtmpfs on /dev type devtmpfs (rw,nosuid,noexec,relatime,...)
```

devtmpfs 由核心維護，當硬體增減時，核心會**自動建立與刪除實際的裝置節點檔案**；udev 的角色則限於設定權限、建立符號連結、執行程式與維護資料庫[^udev-man]。

### 6.2 核心的刪除呼叫鏈

核心透過 `device_del()`（`drivers/base/core.c`）在裝置除役時處理節點[^linux-core]：

```
put_device(dev) / device_del(dev)
  → bus_notify(dev, BUS_NOTIFY_DEL_DEVICE)
  → dpm_sysfs_remove(dev)
  → if (MAJOR(dev->devt)) {
        devtmpfs_delete_node(dev);      /* ← 核心直接刪除 /dev/<name> */
        ...
    }
  → kobject_uevent(&dev->kobj, KOBJ_REMOVE)   /* 節點已不存在，才通知 udev */
```

`devtmpfs_delete_node()`（`drivers/base/devtmpfs.c`）以 `mode = 0` 作為刪除訊號，交由 `kdevtmpfs` 核心執行緒處理[^linux-devtmpfs]：

```c
int devtmpfs_delete_node(struct device *dev) {
    ...
    req.mode = 0;                 /* 0 代表刪除 */
    req.dev = dev;
    return devtmpfs_submit_req(&req, tmp);
}
```

執行緒迴圈把請求分派給 `handle()`，因 `mode == 0` 而進入 `handle_remove()`[^linux-devtmpfs]：

```c
static int handle_remove(const char *nodename, struct device *dev) {
    ...
    if (dev_mynode(dev, inode)) {
        ...
        err = vfs_unlink(&nop_mnt_idmap, d_inode(parent.dentry),
                         dentry, NULL);   /* ← 核心直接 unlink */
        ...
    }
    ...
}
```

`dev_mynode()` 會三重驗證：(1) 該 inode 確實由 devtmpfs 建立、(2) 型別（block/char）相符、(3) 裝置編號（`dev_t`）相符，通過後才執行 `vfs_unlink()`[^linux-devtmpfs]。因此 `/dev/sdb` 是由核心的 `vfs_unlink()` 直接刪除，**發生在 udev 收到 `KOBJ_REMOVE` 事件之前**。

### 6.3 那 udev 做了什麼？

udev 在收到 remove 事件後，處理的是**符號連結與資料庫**，而非核心節點。systemd 的 `udev-event.c` 中 `event_execute_rules_on_remove()` 會執行[^systemd-event]：

```c
if (EVENT_MODE_DESTRUCTIVE(event)) {
    r = device_tag_index(dev, /* add= */ false);
    r = device_delete_db(dev);
}
r = udev_rules_apply_to_event(rules, event);
if (EVENT_MODE_DESTRUCTIVE(event)) {
    if (sd_device_get_devnum(dev, NULL) >= 0)
        (void) udev_node_remove(dev);   /* 只移除符號連結 */
}
```

而 `udev_node_remove()`（`udev-node.c`）只遍歷並 `unlink` udev 建立的符號連結（如 `/dev/disk/by-id/*`、`/dev/block/8:16`），並刪除 `/run/udev/data/`、`/run/udev/tag/` 下的資料庫與標籤檔案，**不刪除核心的 `/dev/sdb` 節點**。`udev(7)` 手冊也明言：裝置節點的名稱無法由 udev 變更，udev 只能建立額外的符號連結[^udev-man]。

---

## 7. 兩種移除情境的比較

| 情境 | 觸發者 | 對裝置的作用 | `/dev/sd*` 消失原因 |
|---|---|---|---|
| **單純卸載** | Dolphin「卸載」→ `Filesystem.Unmount` | 僅脫離檔案系統 | **不會消失**（核心仍持有區塊裝置） |
| **安全移除** | Dolphin「安全移除」→ `Drive.PowerOff` | SCSI 同步快取＋停止，USB sysfs `remove` 除役，上遊 hub 埠停用 | 核心 `del_gendisk()` 移除區塊裝置，devtmpfs `vfs_unlink()` 刪節點 |
| **實體拔除** | 使用者直接拔線 | USB 匯流排突發移除 | 同安全移除路徑，但 sd 驅動會先 `blk_mark_disk_dead()` 避免 I/O 卡死 |

三者最終都收斂到同一條核心拆除路徑，差別只在於「安全移除」是由軟體主動、有序地先同步快取再除役，因此能避免資料損毀；而實體拔除則是突發、無序的。

對非熱插拔裝置（如內接 SATA 硬碟），`CanPowerOff=false`，Dolphin 會退回僅執行 `Filesystem.Unmount`，此時節點不會消失[^udisks-drive]。

---

## 8. 實務驗證方式

若想自行觀察此流程，可在終端機執行下列唯讀指令：

1. **確認 `/dev` 為 devtmpfs**：
   ```
   mount | grep "^devtmpfs "
   ```
2. **觀察 udisks2 所暴露的物件與方法**（需安裝 udisks2）：
   ```
   udisksctl status
   busctl introspect org.freedesktop.UDisks2 /org/freedesktop/UDisks2/drives/<drive>
   ```
3. **以 udisksctl 手動驗證**：
   ```
   udisksctl unmount -b /dev/sdb1     # 僅卸載，節點仍在
   udisksctl power-off -b /dev/sdb    # 安全移除，節點消失
   ```
4. **監看核心事件**（需 root）：
   ```
   udevadm monitor --kernel --subsystem-match=block
   ```
   點擊「安全移除」時會觀察到連續的 `remove` 事件。

---

## 9. 結論

Dolphin「安全移除」後 `/dev/sd*` 消失的原因可歸納為三層：

1. **使用者層**：Dolphin 經 KDE Solid 呼叫 udisks2，實際執行的是 `Drive.PowerOff`，而非單純的 `Filesystem.Unmount`。
2. **裝置層**：udisks2 先發出 SCSI `SYNCHRONIZE CACHE` 與 `START STOP UNIT`，再對 USB sysfs 的 `remove` 寫入，使 USB 裝置從匯流排除役；核心因此經 `usb_stor_disconnect()` → `scsi_remove_host()` → `sd_remove()` → `del_gendisk()` 移除整個區塊裝置。
3. **節點層**：`/dev/sdb` 節點由核心的 **devtmpfs** 透過 `vfs_unlink()` 直接刪除（`device_del()` 流程），且發生在 udev 收到 `KOBJ_REMOVE` 事件之前；udev 只負責清理符號連結與資料庫。

換言之，節點消失不是「卸載」的副作用，而是「裝置被核心移除」的結果，而安全移除之所以讓核心移除裝置，是為了先確保資料已落實、再讓裝置安全離線。

---

## 參考文獻

[^solid-readme]: KDE. (n.d.). *Solid* [Computer software]. Retrieved 2026-11-12, from https://github.com/KDE/solid

[^solid-teardown]: KDE. (n.d.). *src/solid/devices/backends/udisks2/udisksstorageaccess.cpp* [Source code]. Retrieved 2026-11-12, from https://github.com/KDE/solid/blob/master/src/solid/devices/backends/udisks2/udisksstorageaccess.cpp

[^udisks-drive]: UDisks Project. (n.d.). *org.freedesktop.UDisks2.Drive*. Retrieved 2026-11-12, from https://storaged.org/doc/udisks2-api/latest/gdbus-org.freedesktop.UDisks2.Drive.html

[^udisks-fs]: UDisks Project. (n.d.). *org.freedesktop.UDisks2.Filesystem*. Retrieved 2026-11-12, from https://storaged.org/doc/udisks2-api/latest/gdbus-org.freedesktop.UDisks2.Filesystem.html

[^udisks-src]: UDisks Project. (n.d.). *src/udiskslinuxdrive.c* [Source code]. Retrieved 2026-11-12, from https://github.com/storaged-project/udisks/blob/main/src/udiskslinuxdrive.c

[^udisksctl]: Arch Linux. (n.d.). *udisksctl(1)*. Retrieved 2026-11-12, from https://man.archlinux.org/man/udisksctl.1

[^linux-usb-storage]: Torvalds, L. (n.d.). *drivers/usb/storage/usb.c* [Source code]. Linux kernel. Retrieved 2026-11-12, from https://github.com/torvalds/linux/blob/master/drivers/usb/storage/usb.c

[^linux-hosts]: Torvalds, L. (n.d.). *drivers/scsi/hosts.c* [Source code]. Linux kernel. Retrieved 2026-11-12, from https://github.com/torvalds/linux/blob/master/drivers/scsi/hosts.c

[^linux-sd]: Torvalds, L. (n.d.). *drivers/scsi/sd.c* [Source code]. Linux kernel. Retrieved 2026-11-12, from https://github.com/torvalds/linux/blob/master/drivers/scsi/sd.c

[^linux-genhd]: Torvalds, L. (n.d.). *block/genhd.c* [Source code]. Linux kernel. Retrieved 2026-11-12, from https://github.com/torvalds/linux/blob/master/block/genhd.c

[^linux-core]: Torvalds, L. (n.d.). *drivers/base/core.c* [Source code]. Linux kernel. Retrieved 2026-11-12, from https://github.com/torvalds/linux/blob/master/drivers/base/core.c

[^linux-devtmpfs]: Torvalds, L. (n.d.). *drivers/base/devtmpfs.c* [Source code]. Linux kernel. Retrieved 2026-11-12, from https://github.com/torvalds/linux/blob/master/drivers/base/devtmpfs.c

[^systemd-event]: systemd Project. (n.d.). *src/udev/udev-event.c* [Source code]. Retrieved 2026-11-12, from https://github.com/systemd/systemd/blob/main/src/udev/udev-event.c

[^udev-man]: systemd Project. (n.d.). *udev(7) — Dynamic device management*. Retrieved 2026-11-12, from https://www.freedesktop.org/software/systemd/man/latest/udev.html

[^wiki-udev]: Wikipedia. (n.d.). *udev*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Udev
