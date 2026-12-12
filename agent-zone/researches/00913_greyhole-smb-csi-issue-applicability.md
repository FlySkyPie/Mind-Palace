# Greyhole 是否具有 csi-driver-smb 的 SMB 儲存問題？逐點比對報告

## 摘要

本報告檢驗一個具體問題：GitHub 專案 **Greyhole**（`gboudreau/Greyhole`）是否具有一份針對 **Kubernetes `csi-driver-smb`** 所列出的十項 SMB/CIFS 儲存問題。結論是：**Greyhole 並非 Kubernetes CSI 驅動，專案內完全沒有 Kubernetes 相關支援或討論，因此那十點不能整體套用到 Greyhole**；但其中「SMB/CIFS 在 Linux 上的底層語意落差」這一類問題（權限、檔案鎖定、符號連結、效能、伺服器單點），在 Greyhole 身上**以不同形式真實存在**，且 Greyhole 自己還額外引入符號連結架構、序列化守護程序、MySQL 依賴等專屬痛點。

一句話判準：**被比對的清單是「Kubernetes 以 SMB/CIFS 當儲存後端」的問題集；Greyhole 是「以 Samba 為前端的 JBOD 儲存池」，兩者重疊的是 SMB/CIFS 本身，而非 Kubernetes 那一層。**

---

## 1. 背景：被檢驗的兩方各是什麼

### 1.1 Greyhole

Greyhole 是一個 **JBOD（Just a Bunch Of Disks）儲存池**應用，它「使用 Samba 把你所有可用硬碟（不論大小、不論連接方式）組成一個儲存池，並讓你建立檔案的冗餘副本，以便在部分硬體故障時避免資料遺失」[^gh-readme]。其主要架構有四層[^gh-how]：

1. **Samba VFS 模組**（`vfs objects = greyhole`）：掛載於 `smb.conf` 的各 share 上，**攔截所有寫入、更名、刪除**操作，並在 `/var/spool/greyhole/` 產生對應的操作記錄檔[^gh-how]。
2. **Greyhole 守護程序**（PHP-CLI）：消費 spool 記錄檔，把任務寫入 **MySQL** 資料庫的 `tasks` 表，並**依序（sequentially）** 執行[^gh-how]。
3. **MySQL 資料庫**：保存任務、設定、檔案 MD5 校驗值、磁碟用量統計等[^gh-schema]。
4. **Landing Zone（LZ）與儲存池目錄**：用戶端寫入 LZ（share 路徑），守護程序把檔案複製到儲存池目錄，**刪除 LZ 中的原始檔，再以符號連結（symlink）指回儲存池中的某一份副本**[^gh-how]。

儲存池的副本本身是「一般檔案」，把硬碟拔到別台機器也看得見[^gh-readme]。截至報告擷取時，專案約 **284 顆星**、36 個 fork，最新版本為 **v0.15.30**[^gh-repo]。它**僅支援 MySQL（或相容資料庫），不支援 SQLite**[^gh-conf]。

### 1.2 被比對的對象：Kubernetes `csi-driver-smb`

被檢驗的清單描述的是一套 **Kubernetes CSI 驅動**（`csi-driver-smb`）把 SMB 分享以 **PersistentVolume** 形式掛進 Pod 時的問題，涵蓋 POSIX 權限與 `fsGroup`、檔案鎖定、資料庫損毀、不支援的檔案系統操作、inode/連線限制、效能、伺服器單點、維運、snapshot、生態採用度等面向[^csi-smb]。**這整份清單的前提是 Kubernetes 與 CSI 這套編排層。**

### 1.3 關鍵事實：兩者並非同一類別

在 Greyhole 的 GitHub 問題追蹤、wiki、程式碼與討論中，**「Kubernetes」出現次數為零**；專案唯一有官方支援的容器化途徑是 Docker 映像 `gboudreau/samba-greyhole`[^gh-search][^gh-docker]。也就是說，清單中大量以 Kubernetes 為前提的敘述（如 `fsGroup`、PersistentVolume、`subDir` 路徑遍歷 CVE、volume snapshot）**在 Greyhole 上根本沒有對應的執行環境**。

```mermaid
graph LR
  subgraph 清單假設的架構["清單假設的架構 (Kubernetes + CSI)"]
    POD[Pod] -->|csi-driver-smb| SMB1[SMB 伺服器 / NAS]
  end
  subgraph Greyhole的架構["Greyhole 的架構 (Samba + JBOD)"]
    CLIENT[SMB 用戶端] -->|Samba VFS| LZ[Landing Zone 符號連結]
    LZ -.->|指向| POOL[儲存池目錄 hdd0/hdd1]
    VFS[Greyhole VFS 模組] -->|spool 記錄| DAEMON[Greyhole 守護程序]
    DAEMON --> DB[(MySQL)]
    DAEMON -->|複製/刪除/建連結| POOL
  end
```

---

## 2. 逐點比對：清單各項在 Greyhole 上是否成立

下表先給總覽，其後逐節說明。

| 清單項目 | 在 Greyhole 上是否成立 | 說明 |
|---|---|---|
| 4.1 POSIX 權限與 `fsGroup` 落差 | **部分成立（形式不同）** | `fsGroup` 不適用（無 K8s）；但權限/擁有權是 Greyhole **最常見的官方排錯主題** |
| 4.2 檔案鎖定模型不相容 | **成立（有官方 workaround）** | 官方文件明列 CIFS client 的 oplock 問題與停用方法 |
| 4.3 資料庫／SQLite 損毀風險 | **類比成立** | 官方未提 SQLite，但明確警告「長期開啟/鎖定的檔案」會拖垮整個 share；且 Greyhole 自身資料庫只支援 MySQL |
| 4.4 部分檔案系統操作不支援 | **成立** | symlink 需靠 `mfsymlinks`、大小寫、xattr/ACL 不同步等，皆有官方或 issue 佐證 |
| 4.5 Inode 與連線數限制 | **部分成立** | 無 NFS 式 inode 重寫問題（底層是真 POSIX FS）；但有 spool 用盡 inode 的案例 |
| 4.6 效能開銷 | **成立（不同成因）** | 守護程序序列化處理，官方列為已知效能特性 |
| 4.7 Samba 伺服器本身是單點 | **成立** | Greyhole 與 Samba 深度綁定，非 HA 方案 |
| 4.8 維運痛點 | **部分成立（內容不同）** | 無 PVC/密碼輪替語意；有 spool、VFS 模組編譯等維運痛點 |
| 4.9 不支援 Volume Snapshot | **不適用** | Greyhole 無 CSI/PV 概念 |
| 4.10 生態採用度較低 | **不適用於相對比較** | Greyhole 284 星[^gh-repo]，與 CSI 驅動無直接可比性 |

### 4.1 POSIX 權限與 `fsGroup` 語意落差

**清單論點**：SMB 無原生 POSIX uid/gid，Linux CIFS 用戶端只能以掛載選項靜態模擬擁有者；Kubernetes 依賴 `chown`/`chgrp` 以符合 `fsGroup`，在不支援 Unix Extensions 的 SMB 分享上會失敗或被忽略[^csi-smb]。

**在 Greyhole 上**：**`fsGroup` 完全不適用**（Greyhole 沒有 Kubernetes 整合[^gh-search]）。但 Greyhole 的權限問題是**官方最重視的排錯主題之一**，而且成因與清單不同：Greyhole 的底層儲存池目錄是**真實的 POSIX 檔案系統**（ext4 等），不是 CIFS 模擬，所以 `chown` 本身是有效的。真正會出問題的是**符號連結的目標擁有權**。官方 wiki 指出：

> 「檔案在建立後幾秒從你的 share 消失或變得無法取用？……你的問題最可能是儲存池磁碟（資料夾）的權限。Greyhole 的運作方式是把檔案移到其他磁碟或資料夾，因此當 Greyhole 移動檔案並在 share 留下符號連結後，若你的使用者沒有存取『現在位於其他磁碟的檔案』所需的權限，他們能讀到符號連結、卻讀不到其目標，檔案就會被 Samba 隱藏。」[^gh-perm]

官方維運建議是 `chown -R` 與 `chmod` 對齊儲存池目錄，並在 `[global]` 設定 `wide links = yes` 與 `unix extensions = no`[^gh-perm]。值得注意的是，**Greyhole 反而刻意關閉 Unix Extensions**（`unix extensions = no`）以讓符號連結變成「不透明（opaque）」的普通檔案[^gh-usage]。這與清單「只有在啟用 CIFS Unix Extensions 時才有完整 POSIX 行為」的論述方向一致，但 Greyhole 是為了自身架構**主動關閉**它。

**小結**：清單第 4.1 的核心（權限落差難以理解、常被誤判）在 Greyhole 上成立，但**根因與 `fsGroup`／K8s 無關**；Greyhole 的權限痛點來自其符號連結架構，官方甚至有專門的 `Permissions-Data-Drives` 排錯頁[^gh-perm]。

### 4.2 檔案鎖定模型不相容

**清單論點**：SQLite 等應用依賴 POSIX advisory lock（`fcntl`），但 SMB 使用強制性 byte-range lock 與 oplock，語意不同；核心提供 `nobrl` 選項完全停用伺服器端鎖定[^csi-smb]。

**在 Greyhole 上**：**成立，且有官方佐證**。Greyhole 官方 wiki 將「**CIFS client 的 oplock 問題**」列為已知事項，並給出 workaround：`echo 0 > /proc/fs/cifs/OplockEnabled` 或 `modprobe cifs enable_oplocks=0`[^gh-whatnot]。這正是清單所述「CIFS 強制鎖弄壞應用」的同一類現象。

此外，Greyhole 的**序列化守護程序**放大了鎖定的影響。官方警告：

> 「可以被長期開啟/鎖定的檔案……Greyhole 需要依檔案變更的順序處理，一旦遇到仍被開啟或鎖定的檔案，它會等到該變更完成後才處理該 Greyhole share 上的任何其他事。這可能大幅延遲你 share 上的大量檔案操作。」[^gh-whatnot]

社群 issue 也印證此點：例如 Issue #183「Another Samba File locking problem」描述檔案被 smbd 鎖住而無法處理[^gh-183]，Issue #179「Everything seems to be locked by Samba」則是資料庫中未完成的寫入旗標（`samba-vfs-writer`）造成整個 share 被跳過[^gh-179]。

**小結**：第 4.2 在 Greyhole 上**成立**，且 Greyhole 因為任務序列化，對鎖定的容忍度比一般 SMB 分享**更低**。

### 4.3 資料庫／SQLite 損毀風險

**清單論點**：SQLite 官方警告網路檔案系統的鎖定不可靠，WAL 模式無法在網路檔案系統運作，多 Pod 透過 SMB 共用同一 SQLite 資料庫是高風險場景[^csi-smb]。

**在 Greyhole 上**：

1. **Greyhole 本身不支援 SQLite**：其設定檔明載「**Only MySQL (or compatible) is supported.**」[^gh-conf]，因此「SQLite 檔放在 Greyhole share 上」的情境在 Greyhole 官方設計中並未被納入。
2. **但其警告的「類別」相同**：`WhatNotToPutInGreyholeShares` 頁面把「頻繁變更的檔案」與「長期開啟/鎖定的檔案」列為**不應放入 Greyhole share** 的對象[^gh-whatnot]，資料庫檔（尤其是被持續寫入的檔案）正好落在這兩類。
3. **Greyhole 自己的 MySQL 資料庫**也有已知連線問題，例如 Issue #304「MySQL server has gone away」與 Issue #299「failed to initialize Greyhole database」[^gh-dbissues]。

**小結**：第 4.3 不能直接套用（Greyhole 不用 SQLite），但「**把需要檔案鎖定/持續寫入的資料庫檔放在共享儲存上很危險**」這個結論對 Greyhole **同樣適用**，官方甚至用更廣義的「長期開啟/鎖定」條款涵蓋它。

### 4.4 部分檔案系統操作不支援或為權宜式實作

**清單論點**：SMB 對符號連結、device file/FIFO/socket、擴充屬性（xattr）、大小寫敏感等支援不完整，多為相容性 hack[^csi-smb]。

**在 Greyhole 上**：**多項成立**，且部分有官方文件與 open issue：

- **符號連結**：Greyhole 官方 `CreateSymlinks` wiki 說明，伺服器端關閉 Unix Extensions 以讓 Greyhole 的符號連結成為不透明檔案；若要在 share 上**自行建立**符號連結，Linux 用戶端必須以 **`mfsymlinks`** 掛載選項掛載，否則 `ln` 會回報 `Operation not supported`。macOS 預設可行，**Windows 上則會把符號連結顯示成純文字檔**[^gh-symlink]。這與清單所述 `mfsymlinks` 相容性 hack 完全一致。
- **擴充屬性／POSIX ACL**：Greyhole 有一條**自 2015 年開啟至今的 open issue #134**——「POSIX ACLs not kept in sync across greyhole directories」，指出透過 share 變更 ACL 時，**只有 Landing Zone 的符號連結與其指向的那一份副本會被更新，其他冗餘副本不會**[^gh-134]。若主副本所在磁碟故障、改用備份副本，ACL 會是過時的。
- **硬連結**：Greyhole **不使用硬連結**；Issue #93 的功能請求被作者關閉，理由是「檔案內容若之後分歧會導致錯誤行為」[^gh-93]。
- **大小寫敏感**：Greyhole 資料庫的 `full_path` 欄位使用 `utf8mb4_unicode_ci` 大小寫不敏感排序規則[^gh-schema]，但底層 Linux 檔案系統原生大小寫敏感；官方文件並未針對此點明確說明，屬未明示的潛在落差。

**小結**：第 4.4 在 Greyhole 上**成立度最高**——符號連結、xattr/ACL、硬連結皆有官方或 issue 層級的明確佐證。

### 4.5 Inode 與連線數限制

**清單論點**：`serverino`/`noserverino` 各有問題，依賴持久 inode 的應用會受影響；Windows 端同一使用者對同一伺服器僅一條連線（System Error 1219）等[^csi-smb]。

**在 Greyhole 上**：**部分成立、但成因不同**。Greyhole 的儲存池目錄是**真實的本機 POSIX 檔案系統**，不像 CIFS 用戶端需要合成 inode，因此清單所述「`serverino`/`noserverino` 造成的持久 inode 問題」在 Greyhole 的儲存池層**不直接存在**。真正的問題在 Greyhole 的 **spool 目錄**：Amahi 官方排錯 wiki 有「Out Of iNodes」一節，指出 spool 目錄過大可能耗盡 inode，並提供清空與改用 memory spool 的修復步驟（對應 Greyhole Issue #123）[^gh-inode]。

**小結**：第 4.5 的核心（inode 與連線限制）在 Greyhole 上**以 spool inode 耗盡**的形式局部存在，但成因與清單的 CIFS inode 合成無關。

### 4.6 效能開銷

**清單論點**：SMB 歷史上比 NFS 更「多話」且對延遲敏感，SMB 3.0 加密與簽章增加 CPU 負擔，寫入快取行為存疑[^csi-smb]。

**在 Greyhole 上**：**成立，但主要來自 Greyhole 架構而非 SMB 協定本身**。Greyhole 官方明確列出效能特性：

- **序列化處理**：守護程序依序執行任務，遇到鎖定檔會等待，導致後續操作延遲[^gh-whatnot]。
- **大量小檔**：官方稱「數百萬個小檔（每個小於幾 KB），除非你非常有耐心」，因為每個檔案都有中繼資料處理開銷，且每週 fsck 會很慢，造成不必要的 CPU 與 I/O 負擔，尤其在低階伺服器上[^gh-whatnot]。
- **頻繁變更的大檔**：每次變更都觸發完整複製操作[^gh-whatnot]。
- **同步複製瓶頸**：Issue #94 討論「同時建立所有副本」時，維護者與社群擔心遇到**慢速 NFS/USB2 儲存池**時的行為[^gh-94]。

**小結**：第 4.6 在 Greyhole 上**成立且更嚴重**——Greyhole 的序列化守護程序與完整檔案複製模型，比單純的 SMB 協定開銷帶來更大的效能限制。

### 4.7 Samba 伺服器本身是單點

**清單論點**：CSI 驅動只是用戶端外掛，不提供伺服器端備援；SMB 3.0 的 Continuous Availability/Transparent Failover 需特定伺服器組態；伺服器一斷，所有 SMB 磁碟區的 Pod 都會 hang[^csi-smb]。

**在 Greyhole 上**：**成立且更根本**。Greyhole **與 Samba 深度綁定**：share 必須設定 `vfs objects = greyhole`，且 `[global]` 需 `wide links = yes`、`unix extensions = no`[^gh-usage]。Greyhole **沒有 NFS 伺服器端**；NFS 只能以「掛載點作為儲存池目錄」的**後端**形式使用（透過 `.greyhole_uses_this` 旗標檔）[^gh-remote]。因此 Samba 一旦中斷，所有 Greyhole share 即不可用。

此外，Greyhole **本身即非高可用方案**。官方明言：

> 「絕對需要一直保持可用的檔案……如果存放『主要』檔案副本的磁碟消失，該檔案會從你的 Greyhole share 中消失，直到 Greyhole 掃描並修復損壞的連結。你應該使用 RAID-1（或等效方案）來確保那些檔案永遠可用。」[^gh-whatnot]

**小結**：第 4.7 在 Greyhole 上**完全成立**；清單談的是 CSI 驅動不提供伺服器端備援，Greyhole 則是**連備援的抽象層都沒有**，官方直接建議改用 RAID-1。

### 4.8 維運痛點

**清單論點**：密碼輪替困難、PVC 大小不是配額、變更掛載選項需逐節點 drain、CVE-2026-3865 路徑遍歷等[^csi-smb]。

**在 Greyhole 上**：**部分成立，但項目不同**：

- **密碼輪替**：Greyhole 的 Samba 使用者以 `smbpasswd` 管理[^gh-usage]，並無 Kubernetes Secret 快取語意，故此點**不適用**。
- **PVC 大小／配額**：Greyhole 透過 `dfree command = /usr/bin/greyhole-dfree` 讓 Samba 回報**整個儲存池**的用量，而非 LZ 的用量[^gh-usage]；與清單「`df` 顯示整個伺服器磁碟」的觀察方向一致，但 Greyhole 是刻意如此設計。
- **Greyhole 專屬維運痛點**：
  - **VFS 模組編譯**：Samba 4.26+ 的使用者必須**自行編譯** VFS 模組，預編譯的 `.so` 可能無法載入[^gh-repo]。
  - **Spool 目錄維護**：inode 耗盡、mem-spool 設定等[^gh-inode]。
  - **Docker cron**：容器化時 cron 任務不會自動執行，需以 host 端 `docker exec` 處理[^gh-218]。
- **安全漏洞**：本次檢驗未在 Greyhole 找到與清單 CVE-2026-3865 對應的路徑遍歷漏洞紀錄；此點**無法證實**，應明確保留。

**小結**：第 4.8 部分成立，但 Greyhole 的維運痛點是**模組編譯、spool 維護、容器化排程**，而非清單的 PVC/密碼輪替。

### 4.9 不支援 Volume Snapshot

**清單論點**：`csi-driver-smb` 未提供 volume snapshot 支援[^csi-smb]。

**在 Greyhole 上**：**不適用**。Greyhole 沒有 CSI、沒有 PersistentVolume、沒有 snapshot API 的概念。它提供的是 `--fsck`（校驗與修復副本）與 `.gh_trash` 資源回收桶[^gh-how]，與「volume snapshot」不是同一層次的機制。

### 4.10 生態採用度較低

**清單論點**：`csi-driver-smb` 約 680 星，約為 `csi-driver-nfs` 的一半，社群對 SMB 當 K8s 儲存普遍偏負面[^csi-smb]。

**在 Greyhole 上**：**無法直接比較**。Greyhole 約 **284 顆星**[^gh-repo]，但它是 JBOD 儲存池工具，不是 CSI 驅動，兩者的生態位置不同。以「星數」單一指標評判 Greyhole 的適用性並不恰當；應回到其功能定位與官方限制來評估。

---

## 3. 綜合判斷

**直接回答**：**Greyhole 並不「具有」清單所指的那個問題**，因為清單的前提是 **Kubernetes 與 `csi-driver-smb` CSI 驅動**，而 Greyhole 完全不在這個生態內（Kubernetes 相關提及為零[^gh-search]）。清單中的 `fsGroup`、PersistentVolume、`subDir` 路徑遍歷 CVE、volume snapshot 等項目，在 Greyhole 上**沒有對應的執行環境**。

**但若要問「清單描述的底層 SMB/CIFS 病症，Greyhole 是否也中招」**，答案是**大部分中招，且部分更嚴重**：

- **真的中招且更嚴重**：檔案鎖定（4.2）、效能開銷（4.6）、伺服器單點（4.7）、不支援的檔案系統操作（4.4）。Greyhole 的符號連結架構、序列化守護程序、非 HA 定位，使它比一般 SMB 分享更脆弱。
- **以不同形式存在**：權限問題（4.1）、資料庫風險（4.3）、inode/維運（4.5、4.8）。
- **不適用**：snapshot（4.9）、與 CSI 驅動的星數比較（4.10）。

**方法論反思**：本比對的最大風險是「**把兩個不同層級的對象混為一談**」。清單是「Kubernetes CSI + SMB」的複合問題集；Greyhole 是「Samba 前端 + JBOD 儲存池」。雖然兩者共用 SMB/CIFS 這個底層，但 Greyhole 的許多行為（例如 `unix extensions = no`、`wide links = yes`、`dfree command`）是**它自己的架構選擇**，不能直接以清單的成因解釋。反之，Greyhole 有清單完全未涵蓋的專屬限制（VFS 模組編譯、MySQL 依賴、spool inode、符號連結的 metadata 不同步）。**因此正確的表述應是「Greyhole 共用一部分 SMB/CIFS 病症，但它是獨立類別的工具，不適用 Kubernetes CSI 的問題清單。」**

**證據強度說明**：
- 官方 wiki 與 README 的敘述（權限、鎖定、符號連結、效能、HA）為**高可信度**，直接引自專案文件。
- GitHub issue（#134、#179、#183、#93、#94、#123）為**社群／維護者一手紀錄**，可信但可能受個別環境影響。
- 未找到來源的項目（如 Greyhole 是否曾有路徑遍歷 CVE）**本報告明確標示為無法證實**，不臆測。

---

## 參考文獻

[^gh-repo]: Boudreau, G. (2026). *Greyhole* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole

[^gh-readme]: Boudreau, G. (2026). *README*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/README.md

[^gh-how]: Boudreau, G. (2026). *How Greyhole works*. In Greyhole Wiki. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/HowGreyholeWorks

[^gh-whatnot]: Boudreau, G. (2026). *What you shouldn't put in Greyhole shares*. In Greyhole Wiki. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/WhatNotToPutInGreyholeShares

[^gh-usage]: Boudreau, G. (2026). *USAGE*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/USAGE

[^gh-conf]: Boudreau, G. (2026). *greyhole.example.conf*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/blob/master/greyhole.example.conf

[^gh-schema]: Boudreau, G. (2026). *schema-mysql.sql*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/blob/master/schema-mysql.sql

[^gh-perm]: Boudreau, G. (2026). *Permissions data drives*. In Greyhole Wiki. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/Permissions-Data-Drives

[^gh-symlink]: Boudreau, G. (2026). *Create symlinks*. In Greyhole Wiki. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/CreateSymlinks

[^gh-remote]: Boudreau, G. (2026). *Remote storage pool drives*. In Greyhole Wiki. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/RemoteStoragePoolDrives

[^gh-93]: Boudreau, G. (2014). *Support hard links for deduplication* [Issue #93]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues/93

[^gh-94]: Boudreau, G. (2013). *Create all file copies simultaneously* [Issue #94]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues/94

[^gh-134]: Boudreau, G. (2015). *POSIX ACLs not kept in sync across greyhole directories* [Issue #134]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues/134

[^gh-179]: Boudreau, G. (2017). *Everything seems to be locked by Samba* [Issue #179]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues/179

[^gh-183]: Boudreau, G. (2017). *Another Samba file locking problem* [Issue #183]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues/183

[^gh-inode]: Amahi. (n.d.). *Greyhole troubleshooting*. Amahi Wiki. Retrieved 2026-12-11, from https://wiki.amahi.org/index.php/Greyhole_troubleshooting

[^gh-dbissues]: Boudreau, G. (2026). *Issues*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues

[^gh-218]: Boudreau, G. (2020). *Greyhole in Docker - cron jobs* [Issue #218]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues/218

[^gh-docker]: Boudreau, G. (2026). *samba-greyhole-docker* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/samba-greyhole-docker

[^gh-search]: GitHub. (2026). *Search results for "kubernetes" and "NFS" in gboudreau/Greyhole* [Search results]. GitHub. Retrieved 2026-12-11, from https://github.com/search?q=repo%3Agboudreau%2FGreyhole+kubernetes&type=issues

[^csi-smb]: Kubernetes CSI. (2026). *SMB CSI driver for Kubernetes* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/kubernetes-csi/csi-driver-smb
