# 對「仍在使用中」的 USB 隨身碟執行 unmount 會發生什麼事？

## 摘要

在 Linux 上，當一個 USB 隨身碟（或其中任何一個分割區）仍被程式讀取或寫入時，直接執行 `umount` 通常**不會成功**。核心會回報 `EBUSY`（Device or resource busy）錯誤，`umount` 命令則印出類似 `target is busy` 的訊息，並以非零狀態碼結束[^umount8]。這是核心為了保護資料完整性所設計的防護機制：只要檔案系統還有「活躍引用」（open file、行程的當前工作目錄、子掛載、swap 檔案等），核心就拒絕拆解它[^umount2]。

本文說明 `EBUSY` 的成因、核心內部的引用計數機制、各種「仍在使用中」的情境、診斷工具，以及三種例外途徑（`--lazy`、`--force`、`--expire`）各自的行為與資料遺失風險。

---

## 一、正常 unmount 的結果：EBUSY

### 1.1 命令列層級

`umount(8)` 手冊明確指出，檔案系統在「busy」時無法被卸載，例如其上仍有開啟的檔案、某行程的工作目錄在其中，或該檔案系統上的 swap 檔案正在被使用[^umount8]。實際輸出通常為：

```
umount: /media/user/USB: target is busy.
```

`umount` 系統呼叫（`umount2(2)`）在這種情況下回傳 `-EBUSY`，對應 errno 16[^umount2][^errno]。

### 1.2 系統呼叫回傳值對照

| 錯誤碼 | 意義 |
|---|---|
| `EBUSY` | 目標為 busy，無法卸載（仍有活躍引用）[^umount2] |
| `EINVAL` | 目標不是掛載點，或旗標組合無效 |
| `EPERM` | 呼叫者缺乏權限（需要 `CAP_SYS_ADMIN`） |
| `ENOENT` | 路徑不存在 |

`umount` 命令的結束狀態碼：`0` 成功；`1` 呼叫錯誤或權限不足；`32` 掛載失敗；`64` 部分成功[^umount8]。

---

## 二、核心為何拒絕：引用計數機制

### 2.1 掛載引用計數（`mnt_count`）

Linux VFS 對每個 mount 物件維護一個引用計數。每當有行程開啟檔案、將工作目錄切換進去、`mmap` 檔案、或 `chroot` 進入該目錄，計數就加一；關閉檔案、`chdir` 離開、`munmap` 時則減一[^kernelsrc]。

卸載路徑的核心邏輯位於 `fs/namespace.c` 的 `do_umount()`：它先呼叫 `shrink_submounts()`，再以 `propagate_mount_busy()` 走訪整棵掛載樹，逐一檢查引用計數[^kernelsrc]。判斷門檻為：

- **被卸載的頂層掛載**：計數必須 ≤ 2（一個來自父掛載，一個來自本次 `umount` 呼叫本身）。
- **任何子掛載**：計數必須 ≤ 1（僅父掛載的引用）。

只要樹中任何一個 mount 超過門檻，`propagate_mount_busy()` 回傳「busy」，`do_umount()` 就回傳 `-EBUSY`，卸載失敗[^kernelsrc]。等價的輔助函式 `may_umount_tree()` 也做同樣的檢查[^kernelsrc]。

### 2.2 超級塊的活躍引用（`s_active`）

更底層還有 `struct super_block` 的 `s_active` 原子計數，代表該檔案系統上活躍掛載的數量。當最後一個活躍引用消失時，核心才會呼叫 `deactivate_locked_super()`，進而執行檔案系統專屬的 `kill_sb()`、釋放 dentry/inode 與超級塊記憶體[^kernelsrc]。換言之，只要 `s_active` 仍大於零，檔案系統的狀態就必須保持存活；`umount` 若在更早的階段被 `EBUSY` 擋下，就根本不會走到這一步。

### 2.3 流程圖

```mermaid
flowchart TD
    A["使用者執行 umount /media/usb"] --> B["umount(8) 解析路徑、檢查權限"]
    B --> C["核心 syscall: ksys_umount()"]
    C --> D["can_umount(): 權限、是否為掛載點、是否被鎖定"]
    D --> E{"帶有 MNT_EXPIRE / MNT_FORCE 旗標?"}
    E -->|MNT_EXPIRE| F["檢查是否已標記 expire；busy 則 EBUSY"]
    E -->|MNT_FORCE| G["呼叫 fs 的 umount_begin() 中止待處理請求"]
    E -->|無| H["shrink_submounts(): 遞迴卸載空閒子掛載"]
    F --> H
    G --> H
    H --> I["propagate_mount_busy(): 走訪掛載樹檢查引用計數"]
    I --> J{"任何 mount 超過門檻?"}
    J -->|是 busy| K["回傳 -EBUSY → target is busy"]
    J -->|否| L["umount_tree(): 拆解掛載、清理雜湊表、釋放資源"]
```

---

## 三、什麼情況算「仍在使用中」

「Busy」不只是「有檔案開著」這麼單純。以下情境都會讓引用計數超過門檻，導致 `EBUSY`[^umount8][^fuser][^baeldung]：

| 情境 | 說明 | `fuser` 顯示的存取類型 |
|---|---|---|
| 開啟的檔案 | 任何行程持有該檔案系統上檔案的 file descriptor，含 `mmap` | `f` / `F`、`m` |
| 行程的當前工作目錄 | 某行程的 `cwd` 位於掛載點內 | `c` |
| 行程的根目錄（chroot） | 透過 `chroot` 將根目錄設在該檔案系統 | `r` |
| 執行中的程式或共享函式庫 | 執行檔或 `.so` 被映射進行程記憶體 | `e`、`m` |
| 已刪除但仍開啟的檔案 | 檔案被 `rm` 但行程仍持有 fd | `lsof +L1` 可見 `(deleted)` |
| 子掛載 | 掛載點之下還有其他檔案系統 | 由 `findmnt -R` 檢視 |
| 綁定掛載（bind mount） | 該掛載在別處被複製 | `/proc/self/mountinfo` |
| 活躍的 swap 檔案 | 核心本身持有底層裝置的引用 | `swapon --show` |
| 迴圈裝置（loop device） | 映像檔位於該檔案系統並被掛到 `/dev/loopX` | `losetup -l` |
| 核心 NFS 伺服器匯出 | `nfsd` 匯出該目錄 | `exportfs -v` |
| 掛載命名空間（容器） | 容器或 systemd sandbox 持有私有掛載副本 | `lsns -t mnt` |
| 不可中斷睡眠（D state） | 行程卡在核心 I/O，於 I/O 完成前持有引用 | `ps -eo pid,stat,cmd` |

`umount(8)` 特別提醒一個反直覺的例子：**造成 busy 的元兇可能就是 `umount` 自己**——它會開啟 `libc`，而 `libc` 可能又去開啟語系檔（locale），若這些檔案正好位於待卸載的檔案系統上，就會自我干擾[^umount8]。這也是 `--lazy` 選項存在的理由之一。

---

## 四、診斷：找出「誰在占用」

### 4.1 `fuser`

`fuser` 顯示正在使用指定檔案或檔案系統的行程 PID。關鍵選項[^fuser]：

- `-m NAME` / `--mount NAME`：列出所有存取該掛載檔案系統上檔案的行程。
- `-M` / `--ismountpoint`：僅當 NAME 確實是掛載點時才回應，避免誤殺行程。
- `-v` / `--verbose`：顯示存取類型（`c`、`e`、`f`、`r`、`m` 等）。
- `-k` / `--kill`：對占用行程送出訊號（預設 `SIGKILL`）。

```bash
fuser -v -m /media/user/USB
```

### 4.2 `lsof`

```bash
lsof +D /media/user/USB        # 列出該檔案系統上所有開啟的檔案
lsof +L1 /media/user/USB       # 找出已刪除但仍開啟的檔案
```

`lsof` 能發現一般開啟檔案、共享函式庫、mmap、工作目錄、socket、pipe 與行程根目錄等各種引用[^baeldung]。

### 4.3 `findmnt`

`findmnt` 用於檢查掛載結構[^findmnt]：

```bash
findmnt -M /media/user/USB     # 確認是否為掛載點
findmnt -R /media/user/USB     # 遞迴列出所有子掛載（--submounts）
```

### 4.4 建議的診斷流程

```bash
findmnt -M /media/user/USB          # 1. 確認掛載點存在
findmnt -R /media/user/USB          # 2. 檢查子掛載
fuser -v -m /media/user/USB         # 3. 找出占用行程
lsof +D /media/user/USB 2>/dev/null # 4. 交叉比對
swapon --show | grep /media/user     # 5. 檢查 swap
losetup -a | grep /media/user        # 6. 檢查迴圈裝置
```

找到占用行程後，讓它正常結束或用 `fuser -k -m` 終止，再重新卸載是最安全的做法[^baeldung]。多數情況下（尤其是 shell 停在该目錄）用 `cd` 離開再 `umount` 即可解決。

---

## 五、例外途徑與其風險

### 5.1 `umount -l` / `--lazy`（`MNT_DETACH`）

自 Linux 2.4.11 起支援。手冊定義為：**立即**讓掛載點無法被新的存取觸及、立刻把它與其下所有檔案系統從彼此與掛載表中斷開，等到不再 busy 時才真正完成卸載[^umount2]。

行為細節：

- **命名空間可見性**：掛載立刻從 `/proc/mounts`、`findmnt`、`df` 等消失，新行程無法再經由該路徑存取。
- **既有的 file descriptor**：完全有效，行程可繼續 `read()`、`write()`、`fsync()`、`close()`；核心透過 VFS 為每個開啟檔案保留引用，資料結構因此繼續存活。
- **cwd 在其中的行程**：可繼續在該子樹內操作（相對路徑仍有效），但無法經由 `..` 逃出這座「孤島」。
- **髒頁面快取**：**不會**被丟棄，核心照常寫回。若在寫回完成前拔除裝置，這些寫入會失敗，資料隨之遺失[^unixse]。

手冊警告：對網路檔案系統或帶有子掛載的本機檔案系統使用此選項，「預期不久後就需要重新開機」[^umount8]。

### 5.2 `umount -f` / `--force`（`MNT_FORCE`）

自 Linux 2.1.116 起支援。要求檔案系統在嘗試卸載前**中止待處理請求**，這可能讓卸載不必等待無法存取的伺服器，但**可能造成資料遺失**；若中止後仍有行程持有活躍引用，卸載仍會失敗[^umount2]。

關鍵特性：

- 它試圖「立刻」真正卸載，告訴檔案系統驅動取消進行中的 I/O。
- 自 Linux 4.12 起，`MNT_FORCE` 僅支援 9p、ceph、cifs、fuse、lustre、NFS 等檔案系統類型[^umount2]；對 ext4、XFS、btrfs 等本機檔案系統**沒有作用**。
- 即使加了 `-f`，只要還有行程持有開啟的檔案，仍會因引用計數超過門檻而 `EBUSY`[^umount2]。
- 手冊註明此選項「不保證 `umount` 命令不會卡住」[^umount8]。

### 5.3 `umount --expire`（`MNT_EXPIRE`）

自 Linux 2.6.8 起支援。將掛載標記為「已過期」：若目前沒被使用，第一次呼叫會以 `EAGAIN` 失敗但完成標記；只要期間沒有行程存取，第二次呼叫即可卸載[^umount2]。若已 busy，則連標記都不允許，直接回傳 `EBUSY`[^kernelsrc]。

### 5.4 三種方式比較

| 行為 | `--lazy`（`MNT_DETACH`） | `--force`（`MNT_FORCE`） |
|---|---|---|
| 命名空間可見性 | 立即移除 | 成功時立即移除 |
| 既有 file descriptor | 照常運作 | 必須先關閉，否則失敗 |
| cwd 在其中的行程 | 繼續運作（被孤立） | 必須先離開，否則失敗 |
| 髒頁面快取 | 保留，正常寫回 | 進行中的 I/O 被中止 |
| 裝置真正釋放時機 | 最後一個引用消失後 | 若無剩餘引用則立即 |
| 支援的檔案系統 | 全部 | 僅 9p、ceph、cifs、fuse、lustre、NFS |
| 資料遺失風險 | 裝置保持連接時低；拔除時高 | 高（待處理寫入被中止） |

---

## 六、資料遺失與損毀的深層原因

### 6.1 Linux 的寫回（write-back）快取

在 Linux 上寫入 USB 隨身碟時，資料並非直接送往裝置[^baeldung]：

1. 應用程式呼叫 `write()`，核心把資料複製進 **page cache**，該頁被標記為 **dirty**。
2. `write()` 立刻回傳，此時資料尚未實際寫到 USB。
3. 背景 flusher 執行緒（`kworker`）依可調參數把髒頁寫回裝置：`dirty_background_ratio`（預設 10%）觸發背景寫回、`dirty_ratio`（預設 20%）強制寫入行程阻塞、`dirty_expire_centisecs`（預設 30 秒）為髒頁的最長存活時間。

這解釋了為何複製進度條跑完後，USB 的指示燈仍在閃爍、還不能立刻拔除。相對地，Windows 對 USB 裝置預設採 write-through，資料在複製完成前就已寫入裝置[^baeldung]。

### 6.2 裝置內部的第二層快取

除了作業系統的 page cache，**裝置本身也可能有揮發性寫回快取**：許多消費級儲存裝置會在資料真正落到非揮發性儲存之前，就向作業系統回報 I/O 完成[^kernelwb]。核心以 `REQ_PREFLUSH` 與 `REQ_FUA` 旗標要求裝置提交自身快取，但這只有在裝置宣告支援時才有效。因此即使核心已寫回所有髒頁，突然斷電仍可能遺失裝置內部快取中的資料。

### 6.3 `fsync`、`fdatasync`、`sync` 的角色

| 呼叫 | 行為 |
|---|---|
| `fsync(fd)` | 將該檔案所有修改過的 in-core 資料（含 metadata）寫到永久儲存，並在必要時穿過/flush 磁碟快取；**會阻塞**直到裝置回報傳輸完成[^fsync] |
| `fdatasync(fd)` | 類似 `fsync`，但省略對後續讀取無用的 metadata（如存取時間），略快 |
| `sync()` | 對所有檔案系統的所有髒頁排入寫回佇列並等待完成 |

**`umount` 在拆解之前，會隱式地對該檔案系統的所有髒頁執行一次同步**，這也是 `umount` 有時需數秒才返回的原因——它在等待裝置確認資料已提交[^baeldung]。

### 6.4 拔除裝置的兩種後果

若在仍有指向該裝置的髒頁時拔除，會發生[^baeldung]：

- **資料遺失**：排隊在 RAM 中的寫入永遠到不了裝置，你以為已存好的檔案消失或被截斷成零位元組。
- **檔案系統損毀**：metadata（目錄項、FAT 表、inode、journal）可能只寫了一半。半寫的 FAT 表可能讓整個隨身碟無法讀取，需以 `fsck` 修復。`fsck.fat` 會回報「Dirty bit is set. Fs was not properly unmounted and some data may be corrupt.」[^baeldung]。

---

## 七、`umount` 與「安全移除」的差異

| 操作 | flush OS 快取 | flush 裝置快取 | 切斷電源 | 可安全拔除 |
|---|---|---|---|---|
| `umount` | 是 | 不保證 | 否 | 對 flash 通常安全 |
| `udisksctl power-off -b /dev/sdX` | 是 | 是 | 是 | 完全安全 |
| `eject /dev/sdX` | 是 | 部分 | 是 | 通常安全 |
| 直接拔除 | 否 | 否 | 否（突斷） | **有損毀風險** |

`umount` 只把檔案系統從目錄樹拆下，**不會**關閉裝置電源；裝置仍可見於 `lsblk`，且可能被自動掛載程式重新掛上[^archwiki]。`udisksctl power-off` 則更進一步：確認無行程使用、要求進行中的緩衝與快取提交到穩定儲存、向裝置送出關機命令、並將 USB 裝置解除配置、關閉上游 hub port，效果等同於實體拔除[^udisksctl]。

Arch Wiki 針對此落差提出警告：卸載分割區後裝置仍有電，應先要求系統關閉它再移除；若未關電，可能導致（尤其較舊的）固態裝置未 flush 其快取緩衝或未更新映射表，進而遺失資料[^archwiki]。

---

## 八、實務建議

對 USB 隨身碟，最安全且可重複的流程為：

```bash
findmnt -M /media/user/USB        # 1. 確認掛載點與子掛載
fuser -v -m /media/user/USB       # 2. 找出占用行程並讓其結束
sync                              # 3. 保險性地 flush 所有髒頁
umount /media/user/USB            # 4. 正常卸載
udisksctl power-off -b /dev/sdX   # 5. 對 USB 完整安全移除
```

重點：

- **先處理占用行程**，不要一開始就用 `--lazy` 或 `--force` 繞過 `EBUSY`。
- `umount` 本身就會同步，額外跑一次 `sync` 成本極低，可作為雙重保險。
- 使用 `--lazy` 後，**切勿立刻拔除裝置**：先 `sync`、以 `/proc/self/mountinfo` 確認項目已消失、再用 `lsof` 確認無行程仍持引用[^unixse]。
- 對 USB 外接硬碟，務必用 `udisksctl power-off` 讓其正常停轉後再拔除。

---

## 九、結論

對仍在使用中（讀取或寫入）的 USB 隨身碟執行 `umount`，核心的標準反應是**拒絕並回報 `EBUSY`**。這不是缺陷，而是核心以掛載引用計數（`mnt_count`）與超級塊活躍引用（`s_active`）為基礎的資料完整性防護：只要還有 open file、cwd、子掛載、swap、loop 裝置等任何活躍引用，拆解就會被擋下[^umount2][^umount8][^kernelsrc]。正確做法是先用 `fuser`、`lsof`、`findmnt` 找出並結束占用行程，再正常卸載。

只有在特殊情境（如網路伺服器無回應、行程卡死）才考慮 `umount -l` 或 `umount -f`。前者只是延後清理，並讓「已卸載」的假象掩蓋仍在等待寫回的髒頁；後者則明確以中止待處理 I/O 換取立即卸載，兩者都伴隨資料遺失風險[^umount2][^unixse]。無論採用何種方式，在 `sync` 完成且裝置確定無引用之前，都不應實體拔除 USB。

---

## 參考資料

[^umount8]: umount(8) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://www.man7.org/linux/man-pages/man8/umount.8.html

[^umount2]: umount(2) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://www.man7.org/linux/man-pages/man2/umount.2.html

[^fuser]: fuser(1) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://www.kernel.org/doc/man-pages/online/pages/man1/fuser.1.html

[^findmnt]: findmnt(8) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://www.kernel.org/doc/man-pages/online/pages/man8/findmnt.8.html

[^errno]: errno(3) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man3/errno.3.html

[^fsync]: fsync(2) — Linux manual page. (n.d.). Retrieved 2026-12-11, from https://www.kernel.org/doc/man-pages/online/pages/man2/fsync.2.html

[^kernelsrc]: Torvalds, L. (n.d.). Linux kernel source: fs/namespace.c and fs/super.c [Computer software]. Retrieved 2026-12-11, from https://github.com/torvalds/linux/blob/master/fs/namespace.c

[^kernelwb]: Linux Kernel Documentation. (n.d.). Explicit volatile write back cache control. Retrieved 2026-12-11, from https://docs.kernel.org/block/writeback_cache_control.html

[^baeldung]: Baeldung. (n.d.). Safely remove USB drive using the Linux command line. Retrieved 2026-12-11, from https://www.baeldung.com/linux/cmd-line-remove-usb-safely

[^archwiki]: ArchWiki. (n.d.). USB storage devices. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/USB_storage_devices

[^udisksctl]: udisksctl(1) — Arch manual pages. (n.d.). Retrieved 2026-12-11, from https://man.archlinux.org/man/udisksctl.1

[^unixse]: Unix & Linux Stack Exchange. (n.d.). Why is lazy MNT_DETACH or umount -l unsafe/dangerous? Retrieved 2026-12-11, from https://unix.stackexchange.com/questions/390056/why-is-lazy-mnt-detach-or-umount-l-unsafe-dangerous
