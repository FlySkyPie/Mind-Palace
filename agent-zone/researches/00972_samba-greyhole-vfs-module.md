# 「Samba 使用 Greyhole VFS 模組」是什麼意思？

## 摘要

「Samba 使用 Greyhole VFS 模組」描述的是一種**架構關係**：Greyhole 這個磁碟池（storage pool）軟體，是以「Samba 的外掛模組」形式掛載進 Samba 檔案伺服器運作，而不是一個獨立對外提供網路磁碟的服務。Greyhole 本身由兩個部分組成：一個以 C 語言撰寫的 **Samba VFS 模組**（`vfs objects = greyhole`），以及一支 PHP 撰寫的背景 **常駐程式（daemon）**；前者負責攔截並記錄 Samba 上的檔案操作，後者負責實際的複製、建立符號連結與派送任務[^howit]。因此「Samba 使用 Greyhole VFS 模組」並非指 Greyhole 取代 Samba，而是指 Greyhole **寄生（嵌入）在 Samba 之內**，借用 Samba 既有的檔案共享能力來達成磁碟池與備援。

## 背景：先理解三個關鍵詞

### 1. Samba 是什麼

Samba 是一套自由、開放原始碼的軟體套件，實作了 **SMB（Server Message Block，亦稱 CIFS）** 協定，讓 UNIX/Linux 主機能夠扮演 Windows 環境中的檔案與列印伺服器，並提供 Active Directory 網域服務[^samba7]。它的核心檔案服務常駐程式是 `smbd`，負責接收用戶端透過網路傳來的檔案讀寫請求，再落到本機檔案系統上[^samba7]。

### 2. Samba VFS 模組是什麼

**VFS 是 Virtual File System（虛擬檔案系統）的縮寫**。Samba 的 VFS 層是一組可動態載入（dynamic loadable）的「外掛（plugin）」機制：當 `smbd` 要執行檔案 I/O 時，它不必直接呼叫作業系統的檔案系統，而是可以先把操作交給一串 VFS 模組處理[^vfs8]。Samba 官方 man page 對 `vfs objects` 參數的說明為：

> "This parameter specifies the backend names which are used for Samba VFS I/O operations. By default, normal disk I/O operations are used but these can be overloaded with one or more VFS objects."[^smbconf]（此參數指定用於 Samba VFS I/O 操作的後端名稱。預設使用一般磁碟 I/O 操作，但可藉由一個或多個 VFS 物件加以覆寫。）

換言之，VFS 模組是介於「Samba」與「真實磁碟」之間的一層攔截器（interposer）。Samba 內建許多現成的 VFS 模組，例如 `audit`／`extd_audit`（稽核記錄）、`recycle`（資源回收筒）、`shadow_copy`（快照）、`acl_xattr`（Windows ACL 儲存）等[^samba7][^smbconf]。

### 3. Greyhole 是什麼

Greyhole 是一套開放原始碼應用程式，它利用 Samba 把任意數量、任意容量、任意連接方式（內接、USB、eSATA 或遠端掛載）的硬碟「串接（concatenate）」成一個 **JBOD 儲存池（storage pool）**，並允許使用者針對每個共享（share）設定要保留幾份備援複本，以防單一硬碟故障[^readme][^howit]。Greyhole 以 PHP（常駐程式）與 C（Samba VFS 模組）撰寫，授權為 GNU GPL v3[^github]。

## 「Samba 使用 Greyhole VFS 模組」的完整含意

這句話描述的是 Greyhole 的**兩元件架構（two-component architecture）**：Greyhole 不是一個獨立的網路服務，而是由「Samba VFS 模組」與「Greyhole 常駐程式」兩個部分協同運作[^howit]。

| 元件 | 類型 | 職責 |
|---|---|---|
| **VFS 模組**（`greyhole.so`，`vfs objects = greyhole`） | 由 Samba 在執行期載入的 C 共享物件 | 只負責「記錄」檔案操作（寫入、更名、刪除等）到 `/var/spool/greyhole/`[^howit] |
| **Greyhole 常駐程式**（PHP） | 獨立的背景服務 | 讀取上述記錄、寫入 MySQL 任務佇列、複製檔案至儲存池、以符號連結取代原檔、複製更名／刪除操作[^howit] |

重點在於：**兩者缺一不可**。VFS 模組單獨存在時只會寫 log，不會做任何磁碟池管理；真正負責搬移、複製、建立符號連結的，是常駐程式。

### 運作流程

當用戶端把檔案寫入某個 Greyhole 共享時，伺服器端的處理順序如下[^howit]：

1. **Samba** 依 `smb.conf` 的設定，把檔案寫入該共享的 **Landing Zone**（登陸區，即共享的 `path`）。
2. **Greyhole VFS 模組** 在 `/var/spool/greyhole/` 目錄中建立一個記錄檔；檔名是一連串數字（自 `gettimeofday` 取得的微秒時間戳），內容記錄了這次的操作類型、共享名稱、檔案路徑等[^src][^howit]。
3. **Greyhole 常駐程式** 掃描 `/var/spool/greyhole/`，把每個記錄檔匯入 MySQL 資料庫的 `tasks` 資料表，然後刪除已處理的記錄檔[^howit]。
4. **Greyhole 常駐程式** 依序執行 `tasks` 中的每一項任務。以寫入 `Backups/file1` 為例，它會執行類似以下的動作[^howit]：

    ```bash
    cp /shares/Backups/file1 /mnt/hdd1/gh/Backups/file1
    rm /shares/Backups/file1
    ln -s /mnt/hdd1/gh/Backups/file1 /shares/Backups/file1
    cp /mnt/hdd1/gh/Backups/file1 /mnt/hdd0/gh/Backups/file1
    ```

    也就是：把檔案複製到儲存池的第一顆硬碟、刪除登陸區原檔、在登陸區原本的位置建立一個**符號連結**指向池中的複本、並依設定的複本數（`num_copies`）再複製到其他硬碟[^howit]。

此外，Samba 被設定為使用 **不透明符號連結（opaque symbolic links）**，即設定 `wide links = yes` 與 `unix extensions = no`（或 `allow insecure wide links = yes`），讓這些符號連結對 SMB 用戶端而言看起來就像普通檔案，整個磁碟池對使用者完全透明[^howit][^usage]。

### 為什麼要用「VFS 模組」這種形式？

Greyhole 選擇以 VFS 模組實作，而非攔截網路流量或使用 FUSE 等其他方式，關鍵在於 VFS 模組提供了**在檔案操作層級被通知**的能力，且是 Samba 原生支援、穩定、跨多個 Samba 版本的機制。VFS 模組的運作原理是「chain-of-handlers（處理器鏈）」：每個模組註冊一組 `vfs_fn_pointers`，並在自訂函式中用 `SMB_VFS_NEXT_*` 巨集呼叫鏈中的下一個處理器，因此可在真正的磁碟 I/O 前後插入自己的邏輯[^vfsarch]。Greyhole 的模組正是利用此模式，在 `SMB_VFS_NEXT_*` 呼叫成功後才寫入 spool 記錄，確保只記錄真正成功的操作，且**完全不修改、不阻擋**原本的檔案操作，對 SMB 用戶端完全透明[^src]。

## 設定方式

要讓「Samba 使用 Greyhole VFS 模組」，需在 `smb.conf` 中針對每個共享加入 `vfs objects = greyhole`，並視需要加上 `dfree command` 以正確回報儲存池的可用空間[^usage]：

```ini
[global]
    unix extensions = no
    wide links = yes

[Backups]
    path = /shares/Backups
    create mask = 0770
    directory mask = 0770
    read only = no
    writable = yes
    dfree command = /usr/bin/greyhole-dfree
    vfs objects = greyhole
```

其中 `path` 即為該共享的 Landing Zone[^usage]。設定完成後需重新啟動 Samba。

## 專案現況

| 項目 | 內容 |
|---|---|
| 版本庫 | `gboudreau/Greyhole`（GitHub）[^github] |
| 星星數 | 約 284 顆[^github] |
| 最新版本 | v0.15.30[^releases] |
| 最新發佈日 | 2026-10-16[^releases] |
| 授權 | GNU General Public License v3.0[^github] |
| 支援的 Samba 版本 | 3.4 至 4.25（每個版本皆有對應的 VFS 模組原始檔與建置 patch）[^howto] |

Greyhole 專案自 2000 年代末持續維護至今，最新版本（0.15.30）於 2026 年 10 月發佈，主要新增對較新版 Samba 的支援[^releases]。值得注意的是，Greyhole 高度綁定 Samba，其 VFS 模組需針對每一個 Samba 版本分別編譯，因此升級 Samba 時通常也需同步更新 Greyhole 的模組[^howto]。

## 對來源的批判性反思

- 本報告的核心事實（VFS 模組與常駐程式的分工、spool 目錄、符號連結透明化設定）同時見於 Greyhole 官方 GitHub 版本庫的維基頁面（HowGreyholeWorks）與原始碼，兩者互相印證，可信度高[^howit][^src]。
- 關於「VFS 模組」的一般性定義，採用 Samba 官方文件與 man page，屬第一手權威來源[^samba7][^smbconf]。
- 星星數（284）顯示 Greyhole 屬於小眾但穩定的專案；其使用者多為自建 NAS／家庭伺服器社群。它並非商業支援的產品，維護高度依賴志願者[^github]。
- 本報告撰寫時的參考日期為 2026-12-11，最新版本資訊以該時點為準；後續版本可能已更新。

[^github]: GitHub. (n.d.). *gboudreau/Greyhole*. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole
[^readme]: gboudreau. (n.d.). *Greyhole — README*. Retrieved 2026-12-11, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/README.md
[^howit]: gboudreau. (n.d.). *How Greyhole works*. In Greyhole Wiki. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/HowGreyholeWorks
[^usage]: gboudreau. (n.d.). *Greyhole — USAGE*. Retrieved 2026-12-11, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/USAGE
[^installdoc]: gboudreau. (n.d.). *Greyhole — INSTALL*. Retrieved 2026-12-11, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/INSTALL
[^src]: gboudreau. (n.d.). *vfs_greyhole-samba-4.x.c* [Computer software source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/samba-module/vfs_greyhole-samba-4.x.c
[^howto]: gboudreau. (n.d.). *samba-module/HOWTO* [Computer software source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/samba-module/HOWTO
[^releases]: GitHub. (n.d.). *Releases · gboudreau/Greyhole*. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/releases
[^samba7]: Samba Team. (n.d.). *samba(7) — Samba overview*. Retrieved 2026-12-11, from https://www.samba.org/samba/docs/current/man-html/samba.7.html
[^smbconf]: Samba Team. (n.d.). *smb.conf(5) — vfs objects*. Retrieved 2026-12-11, from https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html
[^vfs8]: Samba Team. (n.d.). *vfs(8) — Samba VFS modules*. Retrieved 2026-12-11, from https://www.samba.org/samba/docs/current/man-html/vfs.8.html
[^vfsarch]: Samba Team. (n.d.). *source3/include/vfs.h and source3/smbd/vfs.c* [Computer software source code]. Retrieved 2026-12-11, from https://github.com/samba-team/samba
