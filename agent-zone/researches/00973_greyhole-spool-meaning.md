# Greyhole 專案中的「spool」是什麼？

## 摘要

在 Greyhole 這套以 Samba 為基礎的硬碟集區（storage pool）軟體中，「**spool**」指的是 `/var/spool/greyhole/` 這個**佇列目錄**：Samba 的 Greyhole VFS 模組會在每一次檔案寫入、更名或刪除時，於此目錄建立一個記錄操作內容的小檔案，而 Greyhole 常駐程式（daemon）再逐一「消費」這些檔案，轉成資料庫任務後執行[^how]。換句話說，spool 是「**待處理工作的暫存佇列**」，其命名沿用 Unix 系統自 `/var/spool` 以來的傳統[^fhs]。要理解 Greyhole，必須把 **spool（操作佇列）** 與 **Landing Zone（實際檔案落地的分享目錄）** 區分清楚，兩者常被混淆。

## 什麼是「spool」？從通用定義談起

「spool」一詞源自 **SPOOL**，意為 *Simultaneous Peripheral Operations On-Line*（週邊設備線上同時操作），是一種在快速裝置與慢速週邊之間居中協調的技術[^wiki-spooling]。其核心概念是：資料先被**暫時寫入緩衝區（即 spool）**，讓運算主體可以立即繼續其他工作，後續再由背景程式以自己的步調消化這些資料。它本質上是「緩衝（buffering）」與「排隊（queueing）」的結合[^wiki-spooling]。最常見的日常例子是列印：應用程式把文件以電腦速度寫入列印佇列（spool），再由 spooler 程序以印表機速度送出[^wiki-print]。

在 Unix/Linux 檔案系統階層標準（FHS）中，`/var/spool` 被定義為「**存放等待後續處理之資料**」的目錄；其中的資料代表「未來要執行的工作」，且通常在處理完畢後即被刪除[^fhs]。常見的子目錄包括 `/var/spool/lpd`（印表機佇列）、`/var/spool/mqueue`（待寄郵件）、`/var/spool/cron`（排程工作）等[^fhs]。

## Greyhole 如何運作：spool 在架構中的位置

Greyhole 的基本架構如下[^how]：

- 使用者以設定檔列出多顆硬碟路徑，組成所謂的**儲存集區（storage pool）**。
- 當檔案被寫入 Greyhole 分享（share）的 **Landing Zone** 時，Greyhole 常駐程式會把檔案搬移到集區中的一至多個路徑，並在原處建立**符號連結**指向集區中的複本。
- Samba 被設定為使用不透明符號連結（opaque symbolic links），因此對客戶端而言，分享中的符號連結看起來就像普通檔案。

而在這套流程中，**spool 是事件記錄的暫存區**：

> Samba 透過 Greyhole VFS 模組記錄 Greyhole 分享中所有的寫入、更名與刪除；`/var/spool/greyhole` 就是保存這些記錄操作的地方：**VFS 模組會為每一次記錄的操作，在該資料夾中建立一個新檔案**[^how]。

Greyhole 常駐程式接著**消費（consume）**這些記錄，將其轉為自訂資料庫（MySQL）中的 *tasks*，再依序執行每一項任務[^how]。

### 一次寫入的完整流程

當客戶端寫入檔案（例如 `echo 1 > /mnt/Backups/file1`）時，伺服器依序執行[^how]：

1. **（Samba）** 將檔案寫入 `/shares/Backups/file1`（即 Landing Zone）。
2. **（Samba VFS 模組）** 在 **`/var/spool/greyhole/`** 寫入一個記錄檔，檔名是一串數字。
3. **（Greyhole 常駐程式）** 讀取 `/var/spool/greyhole/` 目錄，把每個檔案匯入 MySQL 資料庫（tasks 表），然後從 `/var/spool/greyhole/` 移除已處理的檔案。
4. **（Greyhole 常駐程式）** 讀取 tasks 表並依序執行。以 `num_copies = 2` 的寫入為例：

   ```
   cp /shares/Backups/file1 /mnt/hdd1/gh/Backups/file1
   rm /shares/Backups/file1
   ln -s /mnt/hdd1/gh/Backups/file1 /shares/Backups/file1
   cp /mnt/hdd1/gh/Backups/file1 /mnt/hdd0/gh/Backups/file1
   ```

5. **（Greyhole 常駐程式）** 在 `/mnt/hdd[0-1]/gh/.gh_metastore/Backups/file1` 寫入中介資料（metadata）。

### 關係示意圖

```mermaid
flowchart TD
    Client["Samba 客戶端<br/>寫入 / 讀取檔案"] -->|SMB/CIFS| Samba["Samba smbd<br/>vfs objects = greyhole"]
    Samba -->|攔截 open / write / close /<br/>rename / link / unlink| VFS["Greyhole VFS 模組"]
    VFS -->|每次操作建立一個記錄檔| Spool["/var/spool/greyhole/<br/>操作佇列 spool"]
    Spool -->|常駐程式消費並刪除記錄| Daemon["Greyhole 常駐程式"]
    Daemon -->|插入 tasks| DB[("MySQL tasks 表<br/>DBSpool")]
    Daemon -->|依序執行任務| Pool["儲存集區<br/>/mnt/hdd0/gh, /mnt/hdd1/gh"]
    Daemon -->|建立符號連結| LZ["Landing Zone<br/>/shares/Backups"]
    Pool -->|複本指向| LZ
```

## 三種常被混稱的「spool」

在 Greyhole 的脈絡下，「spool」可能指涉以下幾個相關但不同的層次：

| 名稱 | 內容 | 角色 |
|---|---|---|
| **檔案系統 spool**（`/var/spool/greyhole/`） | VFS 模組為每一次操作寫下的記錄檔（檔名為一串數字）[^how] | 一個持久、有序的操作佇列，供常駐程式消費 |
| **DB spool / 資料庫佇列** | 常駐程式把 spool 記錄轉成的 MySQL `tasks` 表項目[^how] | 消費後的可靠工作佇列 |
| **Landing Zone** | 客戶端實際寫入檔案的分享路徑（如 `/shares/Backups`）[^how] | 檔案資料的暫存落腳處，最終被搬入集區並以符號連結取代 |

**關鍵區別**：spool 目錄記錄的是「**操作的中介資料**」（誰對哪個檔案做了什麼），而 Landing Zone 存放的是「**檔案本身的資料**」[^how]。兩者都在檔案被正式安置到儲存集區前扮演暫存角色，但用途不同。

## Spool 為何存在？設計意涵

把 spool 理解為「**生產者—消費者**」模型中的緩衝佇列最為貼切：VFS 模組是**生產者**，負責在極短的 I/O 路徑上快速落下記錄；Greyhole 常駐程式是**消費者**，以自己的步調把記錄轉為任務並搬移檔案[^how]。這種解耦帶來幾個好處：

- **不阻塞客戶端 I/O**：VFS 模組只寫入一個小記錄檔，不需在該次系統呼叫中完成耗時的跨磁碟複製。
- **持久性與順序性**：記錄以檔案形式落地，即使常駐程式暫時停止，事件也不會遺失；檔名為時序數字，天然提供排序依據[^how]。
- **可重播（replay）**：常駐程式重新啟動後可繼續消費尚未處理的 spool 記錄。

由於 spool 是「待處理工作」而非長期資料，FHS 的通則也指出這類資料在處理後即被刪除[^fhs]，這與 Greyhole 常駐程式消費後即移除 spool 檔案的行為一致[^how]。

## 與備份軟體「Landing Zone」概念的對照

值得注意的是，在分層備份儲存（tiered backup storage）領域，類似的「快速前端緩衝、解耦生產者與消費者」模式常以 **Landing Zone** 之名出現。例如 ExaGrid 的 Landing Zone 會以未壓縮、未去重（deduplication）的形式存放最近的備份資料，以確保快速寫入與即時還原（無需 rehydration）[^veeam]。其設計精神與 spool 相同：以一個高速前端暫存區，讓來源與後端處理各自以最佳速度運作。Greyhole 恰好同時使用了「spool」（操作佇列）與「Landing Zone」（檔案落腳處）兩個名稱，兩者在此架構中各司其職[^how]。

## 專案背景與可信度評估

- **專案**：gboudreau/Greyhole，主要語言為 PHP，授權為 GNU GPL v3.0[^repo]。
- **活躍度**：截至 2026-12-11 檢視時，約 **284 顆星、36 個 fork**，最後推送時間為 2026-10-22[^repo]。星數雖非極高，但對於「以 Samba 整合多硬碟、支援檔案層級冗餘的儲存集區」這一相對小眾且成熟的應用場景而言，已屬該領域中辨識度最高的專案之一，因此仍具參考價值。
- **來源批判**：本報告的核心事實主要來自專案官方 wiki 的〈How Greyhole Works〉頁面[^how]，屬於**第一手且具權威性**的來源；通用 spool 定義則來自維基百科與 FHS 標準文件[^wiki-spooling][^fhs]。需留意的是，`/var/spool/greyhole/` 的具體檔名格式與內部函式（如 `gh_spoolf`、`parse_samba_spool`）屬實作細節，可能隨版本演進而變動，閱讀原始碼時應以當前版本為準。此外，維基百科屬社群編輯內容，用來支撐通用定義尚可，但不宜作為唯一權威；本報告已輔以 FHS 官方標準互相印證[^fhs]。

## 結論

在 Greyhole 中，「spool」並非某種磁碟或儲存體，而是**位於 `/var/spool/greyhole/` 的操作佇列目錄**：VFS 模組把每一次檔案操作寫成一個記錄檔，常駐程式再消費這些記錄、轉為資料庫任務並執行[^how]。它承襲了 Unix `/var/spool` 的通用語意——「等待後續處理的資料」[^fhs]——並以檔案作為生產者與消費者之間的解耦緩衝。理解 spool 時最關鍵的一點，是將它與 **Landing Zone**（實際檔案落腳的分享目錄）明確區分：前者存的是「操作」，後者存的是「資料」。

[^how]: Greyhole. (n.d.). How Greyhole works. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/HowGreyholeWorks
[^fhs]: Filesystem Hierarchy Standard. (n.d.). /var/spool. Retrieved 2026-12-11, from https://specifications.freedesktop.org/fhs/latest/varSpool.html
[^wiki-spooling]: Wikipedia. (n.d.). Spooling. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Spooling
[^wiki-print]: Wikipedia. (n.d.). Print spooler. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Print_spooler
[^repo]: GitHub. (2026). gboudreau/Greyhole. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole
[^veeam]: Veeam Software. (n.d.). ExaGrid backup repository. Retrieved 2026-12-11, from https://bp.veeam.com/vbr/2_Design_Structures/D_Veeam_Components/D_backup_repositories/exagrid.html
