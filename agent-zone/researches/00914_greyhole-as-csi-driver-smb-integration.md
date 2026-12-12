# 以 csi-driver-smb 整合 Greyhole 作為 Kubernetes 儲存後端：可行性與風險分析報告

## 摘要

本報告檢驗一個具體的整合情境：**在 Kubernetes 叢集中部署 Greyhole（Samba + Greyhole VFS 模組 + MySQL 儲存池），再透過 `csi-driver-smb` CSI 驅動把它以 PersistentVolume 形式掛載給 Pod 使用**。這相當於「把 Greyhole 當成一個自建的 SMB 伺服器，交給 `csi-driver-smb` 當用戶端」。

**核心結論**：

1. **協定層面可行**：Greyhole 的前端就是 Samba SMB，而 `csi-driver-smb` 正是 SMB 用戶端；`csi-driver-smb` 官方明言「須自備 Samba 伺服器」，Greyhole 恰好符合這個前提[^csi-params][^gh-readme]。
2. **但整合會把兩套系統的弱點相乘**：`csi-driver-smb` 沒有原生 `fsGroup` 語意、Greyhole 強制關閉 CIFS Unix Extensions；`csi-driver-smb` 預設不做 byte-range 鎖調整、Greyhole 以「單檔鎖定即凍結整個 share」的序列化模型運作。
3. **最致命的是併發模型衝突**：Greyhole 是**嚴格序列化**且**share 級鎖定**的系統，官方明言「絕不會平行處理多個檔案操作」[^gh-321]；而 Kubernetes 的典型使用模式是**多個 Pod 同時存取同一儲存**。這兩者在架構上直接對立。
4. **不建議用於資料庫、多寫者或高效能場景**；若要用，只適合**單一寫者、循序寫入、可容忍停機**的場景（例如媒體庫、備份落檔）。

因此，這個整合**技術上可搭建，但實務上違背 Greyhole 的設計前提**，且 `csi-driver-smb` 的已知限制（含 CVE-2026-3865）會直接套用到該部署。

```mermaid
graph TB
  subgraph K8S["Kubernetes 叢集"]
    POD1[Pod A] --> PVC1[PVC]
    POD2[Pod B] --> PVC2[PVC]
    POD3[Pod C] --> PVC3[PVC]
    PVC1 --> SC[StorageClass]
    PVC2 --> SC
    PVC3 --> SC
    SC --> CSI["csi-driver-smb<br/>(NodeStage: mount.cifs)"]
  end
  CSI -->|"SMB/CIFS over TCP 445"| SAMBA["Samba + VFS greyhole"]
  subgraph GH["Greyhole 主機（單點）"]
    SAMBA -->|"寫入 Landing Zone 並記錄"| SPOOL["/var/spool/greyhole"]
    SPOOL --> DAEMON["Greyhole 守護程序<br/>（嚴格序列化）"]
    DAEMON --> DB[("MySQL")]
    DAEMON -->|"複製 N 份、刪原檔、建 symlink"| POOL["儲存池 hdd0/hdd1/..."]
    SAMBA -.->|"share 內檔案即 symlink"| POOL
  end
```

---

## 1. 情境定義：把 Greyhole 接上 csi-driver-smb

### 1.1 兩端的角色

**Greyhole 端（伺服器）**：Greyhole 是一個 **JBOD（Just a Bunch Of Disks）儲存池**應用，其運作建立在四個元件上[^gh-how]：

- **Samba VFS 模組**（`vfs objects = greyhole`）：掛在 `smb.conf` 各 share 上，**攔截所有寫入、更名、刪除**，在 `/var/spool/greyhole/` 產生操作記錄[^gh-how]。
- **Greyhole 守護程序**（PHP-CLI）：消費 spool 記錄，寫入 **MySQL** 的 `tasks` 表，並**依序**執行[^gh-how]。
- **MySQL 資料庫**：保存任務、設定、MD5 校驗值等；**僅支援 MySQL（或相容），不支援 SQLite**[^gh-conf]。
- **Landing Zone（LZ）與儲存池**：用戶端寫入 LZ，守護程序複製到儲存池目錄，**刪除原始檔、改以 symlink 指回副本**[^gh-how]。

Greyhole 的關鍵設定要求是 `[global]` 區段的 `unix extensions = no` 與 `wide links = yes`，以便讓 share 內的 symlink 對用戶端「不透明」而顯示為普通檔案[^gh-usage]。

**csi-driver-smb 端（用戶端）**：這是 Kubernetes 官方 CSI 驅動，讓 K8s 以 PV/PVC 形式掛載 SMB 分享，其底層使用 **`mount.cifs`**，掛載動作發生在 CSI 流程的 **NodeStage** 階段[^csi-params]。它**不自帶伺服器**，必須「自備 Samba 伺服器」[^csi-params]。掛載時，它把 `source`（`//伺服器/share`）與選用的 `subDir` 組合成最終掛載路徑[^csi-nodeserver]。

### 1.2 整合的接點

整合的技術介面只有一個：**SMB/CIFS 協定**。Greyhole 提供 SMB 分享，`csi-driver-smb` 消費 SMB 分享。這使得整合在協定層「天生相容」，但也意味著**所有 CIFS 用戶端的限制都原封不動套用**，而 Greyhole 又在其上疊加了自身的儲存池語意。

### 1.3 既有整合紀錄

本報告在 `csi-driver-smb` 與 Greyhole 兩專案的文件、issue、wiki 中，**均未找到任何兩者整合的既有紀錄**：Greyhole 專案中「Kubernetes」出現次數為零，唯一官方容器化途徑是 Docker 映像 `gboudreau/samba-greyhole`[^gh-search][^gh-docker]；而 `csi-driver-smb` 文件中也未提及 Greyhole[^csi-readme]。也就是說，這是一個**尚未被驗證的新組合**，本報告的風險分析建立在兩份專案各自的官方文件之上。

---

## 2. 逐項風險分析

下表為總覽，其後逐節展開。這些項目是把原清單（針對「K8s + csi-driver-smb + 一般 NAS」）**重新對映到「K8s + csi-driver-smb + Greyhole」**後的結果。

| 風險軸 | 嚴重度 | 說明 |
|---|---|---|
| 2.1 身分／權限與 `fsGroup` | 高 | 驅動以 `gid=` 模擬 `fsGroup`，但 Greyhole 關閉 Unix Extensions、且權限痛點在 symlink 目標 |
| 2.2 檔案鎖定與併發 | **極高** | Greyhole 單檔鎖即凍結整個 share，與多 Pod 併發模式直接衝突 |
| 2.3 資料庫／SQLite 損毀 | **極高** | CIFS 鎖語意 + Greyhole 序列化／share 鎖的雙重風險 |
| 2.4 檔案系統操作對映 | 高 | symlink（`mfsymlinks`）、xattr/ACL 不同步、大小寫 |
| 2.5 Inode 穩定性 | 中 | 驅動建議 `noserverino`，重掛載後 inode 改變 |
| 2.6 效能 | 高 | 序列化守護程序 + SMB 開銷 + 無本機寫入快取 |
| 2.7 伺服器單點 | **極高** | Greyhole／Samba 無 HA，所有 Pod 會 hang |
| 2.8 維運 | 高 | SPI 密碼輪替、配額語意、CVE-2026-3865、節點層掛載共用 |
| 2.9 Snapshot／備援 | 中 | `csi-driver-smb` 無 snapshot，須靠 Greyhole fsck |
| 2.10 生態與成熟度 | 中 | 兩專案皆非主流；整合無先例 |

### 2.1 身分、權限與 `fsGroup` 語意

**機制面**：`csi-driver-smb` **不對外暴露 CSI 的 `VOLUME_MOUNT_GROUP` 語意於檔案層級**，而是把 Pod 的 `fsGroup`／`volumeMountGroup` 轉譯成 CIFS 掛載選項。在 `NodeStageVolume` 中，當偵測到 `volumeMountGroup` 且掛載旗標未含 `gid` 時，驅動會附加 `gid=<group>`、`file_mode=0774`、`dir_mode=0775`[^csi-nodeserver]：

```go
if !gidPresent && volumeMountGroup != "" {
    mountOptions = append(mountOptions, fmt.Sprintf("gid=%s", volumeMountGroup))
    if !raiseGroupRWXInMountFlags(mountOptions, "file_mode") {
        mountOptions = append(mountOptions, "file_mode=0774")
    }
    if !raiseGroupRWXInMountFlags(mountOptions, "dir_mode") {
        mountOptions = append(mountOptions, "dir_mode=0775")
    }
}
```

換言之，它是**以用戶端靜態模擬擁有者**，而非讓伺服器真正 `chown`——這正是 Linux CIFS 用戶端的標準行為：對不支援 Unix Extensions 的伺服器，用戶端只能以 `uid=`/`gid=` 提供預設值，實際權限檢查仍在伺服器端[^kernel-cifs]。

**與 Greyhole 的交互**：由於 Greyhole **主動要求 `unix extensions = no`**[^gh-usage]，這條路徑必然走「靜態 uid/gid 模擬」分支。這帶來兩個問題：

1. 驅動附加的 `gid=` 對 Greyhole 端的**真實檔案擁有權沒有影響**；真正決定存取權的是儲存池目錄的 POSIX 擁有權。Greyhole 官方排錯文件指出，最常見的「檔案建立後消失」現象源自 symlink **目標**的權限不符[^gh-perm]：「他們能讀到符號連結、卻讀不到其目標，檔案就會被 Samba 隱藏」[^gh-perm]。
2. Greyhole 的檔案在 LZ 是 symlink、在儲存池是真實檔案，兩者權限可能不一致；使用者從 Pod 內看到的權限資訊可能與實際存取結果不同。

**小結**：`fsGroup` 在檔案系統層**不會真正轉成 `chown`**，只是掛載選項模擬；在 Greyhole 上，這會與其 symlink 架構下的權限痛點疊加，產生「看起來有權限、實際 Permission denied」的難解症狀。

### 2.2 檔案鎖定與併發模型（最關鍵風險）

**Greyhole 的序列化本質**：Greyhole 作者在多個場合明確說明其處理模型：

> 「Greyhole 依序處理每個檔案操作……**它絕不會平行處理多個檔案操作，因為順序非常重要。**」[^gh-321]

更嚴重的是 **share 級鎖定**：只要 share 上任一檔案被開啟／鎖定，**該 share 上的所有後續操作都會被跳過**，直到鎖釋放。作者說明：

> 「你似乎有一個檔案被鎖定了；在那個鎖釋放之前，你在這個 share 上做的任何事都**不會**被處理，因為 Greyhole 必須以相同順序重播操作，否則有遺失檔案的風險。這就是為什麼守護程序日誌會說『Share is locked』。」[^gh-179]

實務案例：Issue #273 中，一個 nginx 的 `error.log` 被保持開啟，就凍結了整個 share 的處理，直到停止寫入該 share 的服務才恢復[^gh-273]。

**與 Kubernetes 的衝突**：Kubernetes 的常見模式是**多個 Pod 同時掛載同一 PV 或同一 StorageClass 下的分享**。在 Greyhole 上：

- 任一 Pod 保持檔案開啟（例如應用程式的日誌、索引、暫存檔），就會**凍結所有其他 Pod 對該 share 的操作**。
- 即使 Pod 不做長期開啟，多寫者的高頻小檔寫入也會讓序列化守護程序的 **spool 佇列不斷累積**。
- 目前**沒有任何並行化開關**：有一個 open 的功能請求要求把 spool 讀取獨立成並行任務，作者回應「不是那麼簡單就能實作」[^gh-328]。

**小結**：這是本整合最根本的架構衝突。Greyhole 適合「單一寫者、寫完即關」的自動化服務（官方舉例 Sonarr、Radarr 等媒體管理器），**不適合多 Pod 併發存取**。

### 2.3 資料庫與資料完整性

**雙重風險**：

1. **CIFS 鎖語意**：Linux CIFS 用戶端對不支援 Unix Extensions 的 SMB 伺服器，採用強制性 byte-range 鎖；核心文件指出，對某些應用需以 `nobrl`「不向伺服器送出 byte-range 鎖請求」，因為「某些應用會被 cifs 風格的強制 byte-range 鎖弄壞」[^kernel-cifs]。而 `csi-driver-smb` 的範例與文件中**並未使用 `nobrl`**，其標準範例使用 `noperm`、`mfsymlinks`、`cache=strict`、`noserverino` 等選項[^csi-readme]。
2. **Greyhole 的 share 鎖與 symlink 間接層**：即使應用能取得鎖，Greyhole 仍會在底層把檔案「移走、改為 symlink」，任何在檔案層級假設「inode/path 穩定」的資料庫都會受影響。官方明確把「可以被長期開啟／鎖定的檔案」列為**不應放入 Greyhole share** 的類別[^gh-whatnot]。

此外，Greyhole 在 0-byte 檔案議題上坦承它對寫入者一無所知——「Greyhole 不知道是誰、為什麼做了這件事；它只知道 Samba 要它這樣做」[^gh-231]，這對資料完整性事件的事後追查是負面因素。

**小結**：在 Greyhole 支撐的 SMB PV 上執行 SQLite 等資料庫，等於同時承受 CIFS 鎖語意落差與 Greyhole 序列化／share 鎖；**屬高度資料損毀風險場景，應避免**。

### 2.4 檔案系統操作對映

- **符號連結（symlink）**：`csi-driver-smb` 範例使用 `mfsymlinks`（Minshall+French symlinks）[^csi-readme]；核心文件說明此選項「啟用 Minshall+French symlinks 支援」，且「即使伺服器支援 CIFS Unix Extensions 也會使用」[^kernel-cifs]。Greyhole 端則以 `unix extensions = no` 讓**伺服器自身的** symlink 對用戶端不透明[^gh-usage]。兩者交互的結果是：用戶端自行建立的 symlink 會被存成特殊格式檔案，Greyhole 則把它當普通檔案處理（可能被複製、也可能行為不如預期）。
- **擴充屬性與 POSIX ACL**：Greyhole 有一條**自 2015 年起至今未關閉**的 open issue——「POSIX ACLs not kept in sync across greyhole directories」，指出透過 share 變更 ACL 時，**只有 LZ 的 symlink 與其指向的那一份副本會更新，其他冗餘副本不會**[^gh-134]。這對依賴 ACL/xattr 的工作負載是明確缺陷。核心 CIFS 用戶端雖支援 `user_xattr` 與 POSIX ACL（需伺服器啟用 `ea support`）[^kernel-cifs]，但 Greyhole 的多副本不同步問題在其之上。
- **硬連結**：Greyhole **不使用硬連結**，其功能請求被作者以資料完整性理由關閉[^gh-93]。任何依賴硬連結去重的工具（如 rsync 的 hardlink 模式）在此架構下失效。
- **大小寫**：Greyhole 資料庫以 `utf8mb4_unicode_ci` 大小寫不敏感排序規則儲存路徑[^gh-schema]，底層 Linux 檔案系統則為大小寫敏感；官方未針對此點明確說明，屬未明示落差。核心方面，純 Linux 環境建議的 Samba 設定包含 `case sensitive = yes`[^kernel-cifs]，但 Greyhole 的 `unix extensions = no` 會改變此行為。

### 2.5 Inode 穩定性

`csi-driver-smb` 的標準範例 mountOptions 包含 **`noserverino`，並註明「required to prevent data corruption」**[^csi-readme]。核心文件說明 `noserverino` 的後果：「用戶端自行產生 inode 號碼……這些 inode 號碼**在卸載或重開機後會改變**，可能困擾部分應用」[^kernel-cifs]。

在 Kubernetes 上，這意味著：**每次 Pod 重新排程或節點重掛載，磁碟區內檔案的 inode 都會改變**。對於以 inode 做快取鍵、硬連結偵測或檔案身分判斷的應用，會產生不可預期的行為。Greyhole 端本身的儲存池是真實 POSIX 檔案系統，不涉及伺服器端 inode 合成，因此這項風險**完全來自 CSI 用戶端**。

### 2.6 效能

Greyhole 官方明確列出多項效能特性[^gh-whatnot]：

- **序列化處理**：遇鎖定檔即等待，導致後續操作延遲。
- **大量小檔**：官方稱「數百萬個小檔（每個小於幾 KB），除非你非常有耐心」，因為每檔的中繼資料處理開銷、每週 fsck 都會造成可觀的 CPU 與 I/O 負擔，尤其在低階伺服器上。
- **頻繁變更的大檔**：每次變更觸發完整複製。

疊加 SMB/CIFS 本身的開銷，以及 `csi-driver-smb` 建議的 `cache=strict`（嚴格快取一致性，會降低快取效益）[^csi-readme]，整體效能對 Kubernetes 上常見的容器化工作負載（大量小檔、並發寫入）會相當不利。

### 2.7 伺服器單點與可用性

Greyhole **與 Samba 深度綁定**，沒有 NFS 伺服器端；NFS 只能以「掛載點作為儲存池目錄」的**後端**形式使用（透過 `.greyhole_uses_this` 旗標檔）[^gh-remote]。因此 **Samba／Greyhole 主機一旦中斷，所有掛載該分享的 Pod 都會 hang 到 CSI 掛載逾時**。

更根本的是，Greyhole **本身即非高可用方案**。官方明言：

> 「絕對需要一直保持可用的檔案……如果存放『主要』檔案副本的磁碟消失，該檔案會從你的 Greyhole share 中消失，直到 Greyhole 掃描並修復損壞的連結。你應該使用 **RAID-1**（或等效方案）來確保那些檔案永遠可用。」[^gh-whatnot]

`csi-driver-smb` 官方文件也**未提供伺服器端備援**；其 `known-issues.md` 只涵蓋兩項 Windows 相容性問題，並無高可用機制[^csi-known]。因此這個整合的可用性上限，取決於單一 Samba/Greyhole 主機的存活。

### 2.8 維運痛點

- **密碼輪替**：Greyhole 的 Samba 使用者以 `smbpasswd` 管理[^gh-usage]，而 `csi-driver-smb` 從 Kubernetes Secret 讀取帳密[^csi-params]。兩者沒有自動同步：**更新 Secret 不會自動更新既有 CSI 掛載**，需重建 PV/Pod 或重新 NodeStage。
- **配額語意**：Greyhole 以 `dfree command = /usr/bin/greyhole-dfree` 讓 Samba 回報**整個儲存池**的用量[^gh-usage]。因此 Pod 內 `df` 看到的是池的總量，**PVC 要求的大小不構成配額**，配額須在伺服器端強制。
- **節點層掛載共用**：`csi-driver-smb` 在 NodeStage 階段以 `mount.cifs` 掛載[^csi-params]，屬節點層資源。變更掛載選項或帳密需逐節點處理，單純 rollout restart 不會套用。
- **安全漏洞（直接適用）**：**CVE-2026-3865**（CVSS 6.5，CWE-22 路徑遍歷）存在於 `csi-driver-smb`：`subDir`／`volumeHandle` 未充分驗證，擁有 PV 建立權者可嵌入 `../` 序列，在卷刪除／清理期間對伺服器上非預期目錄操作，可能刪除或修改資料。受影響版本為 **< v1.20.1**，修補版本為 **>= v1.20.1**（修補 PR `kubernetes-csi/csi-driver-smb#1020`，與 `csi-driver-nfs` 的 CVE-2026-3864 同型，後者修補於 v4.13.1、GHSA-2mjq-54qg-7w6j）[^cve-smb][^cve-nfs]。**若以此整合部署，必須確保使用 >= v1.20.1。**
- **DELETE 語意與 Greyhole 的衝突**：動態佈建若採 `onDelete: delete`[^csi-params]，CSI 會刪除 `subDir`。但對 Greyhole 而言，該目錄下的檔案已被分散複製到多個儲存池磁碟，刪除操作會被 Greyhole 依序重播到各副本；**在資料仍被其他消費端引用時，可能造成跨池的非預期刪除**。

### 2.9 Snapshot 與備援

`csi-driver-smb` **未提供 volume snapshot 支援**：其範例目錄無 snapshot 範例，driver-parameters 文件亦未提及 snapshot 參數[^csi-readme][^csi-params]。因此在此整合中，**備援必須依賴 Greyhole 自身的機制**：

- `greyhole --fsck`（`-f`）會「排程一次 fsck」，並在「所有待處理任務完成後」才開始執行[^gh-cli]。官方 USAGE 指出 fsck「相當耗時，因此預設未啟用於 Greyhole crontab 中」[^gh-usage]。
- `--checksums`（`-k`）會「讀取儲存池中的所有檔案，檢查檔案副本是否一致」，官方警告「**這可能花費很長時間才能完成，因為它會讀取所有磁碟上的所有內容**」[^gh-cli]。
- `.gh_trash` 提供資源回收桶語意[^gh-how]。

這些機制與 Kubernetes 的 snapshot/restore 工作流**無法直接對接**，維運需要另行設計。

### 2.10 生態與成熟度

`csi-driver-smb` 約 **680 顆星**[^csi-readme]；Greyhole 約 **284 顆星**[^gh-repo]。兩者皆非主流，且本整合**無任何既有先例**（見 1.3）。在缺乏社群驗證的情況下導入，故障排查將高度依賴自行研讀兩份專案文件。

---

## 3. 具體整合建議（若仍要採用）

若評估後仍要採用此整合，建議如下，以降低已知風險：

1. **工作負載限制**：僅用於**單一寫者、循序寫入、寫完即關**的場景；**絕對避免**在 Greyhole 支撐的 PV 上跑資料庫、多寫者共享、或長期開啟檔案的服務[^gh-whatnot]。
2. **`num_copies` 與 RAID-1 並用**：Greyhole 的副本不是 HA；對關鍵資料仍應在儲存池層使用 RAID-1[^gh-whatnot]。
3. **版本與安全**：`csi-driver-smb` 必須 **>= v1.20.1** 以規避 CVE-2026-3865[^cve-smb]；並定期檢視 `known-issues.md`[^csi-known]。
4. **掛載選項**：採用官方範例的 `mfsymlinks`、`noperm`、`cache=strict`、`noserverino`[^csi-readme]；若遇到 CIFS 強制鎖導致應用異常，再評估 `nobrl`（核心提供的權宜選項，等同放棄伺服器端鎖定）[^kernel-cifs]。
5. **權限一致性**：依 Greyhole 官方建議，對齊儲存池目錄與 LZ 的擁有權與權限，並確認 `[global]` 的 `wide links = yes`、`unix extensions = no` 正確[^gh-perm][^gh-usage]。
6. **維運預留**：為 Greyhole fsck 排程、spool 目錄 inode 監控、以及密碼輪替流程預留人工步驟[^gh-cli][^gh-inode]。
7. **驗證順序**：先在**單一 Pod、單一寫者**下驗證寫入→複製→symlink 流程與 fsck 結果，再逐步擴充，切勿一次上多寫者。

---

## 4. 綜合判斷

**直接回答**：**Greyhole 可以作為 `csi-driver-smb` 的整合實例被掛進 Kubernetes，因為兩者共用 SMB/CIFS 介面，且 `csi-driver-smb` 官方本就要求自備 Samba 伺服器。但這是一個「把兩個各自有限的系統疊在一起」的組合，而非互補。**

- **協定相容**：唯一真正契合之處。Greyhole 是 SMB 前端，`csi-driver-smb` 是 SMB 用戶端[^gh-readme][^csi-params]。
- **併發模型直接對立**：Greyhole 的嚴格序列化與 share 級鎖定[^gh-321][^gh-179]，與 Kubernetes 的多 Pod 併發存取是本質衝突；這是**最無法靠設定繞過**的問題。
- **弱點相乘**：`fsGroup` 只以掛載選項模擬[^csi-nodeserver]、CIFS 鎖語意落差[^kernel-cifs]、Greyhole 的 ACL 不同步[^gh-134]與 symlink 權限痛點[^gh-perm]、`noserverino` 的 inode 不穩定[^csi-readme]、以及 CVE-2026-3865[^cve-smb]，都會在這個整合中同時存在。
- **可繞過的部分**：安全漏洞可升級修補；掛載選項可調整；權限可用 `chown` 對齊。**不可繞過的是序列化與單點的本質。**

**適用邊界**：此整合適合**低併發、循序寫入、可容忍停機、且願意自行維護 Greyhole 的小型自建場景**；不適合生產級、多租戶或高可用需求的 Kubernetes 工作負載。若目標是「在 K8s 上提供可用的網路儲存」，以 `csi-driver-nfs` 對接 NFS 伺服器，或改用真正的分散式儲存方案，會比「Greyhole + csi-driver-smb」更符合設計意圖。

**方法論反思**：本報告的證據分三級——(a) 兩專案的官方文件與原始碼（高可信度）；(b) 維護者與社群在 issue 中的一手說明（可信，但可能受個別環境影響）；(c) 推論性結論（例如兩者交互後的具體症狀，屬合理推論而非實測）。由於**此整合無既有先例**（見 1.3），第 (c) 類推論**必須以實際環境驗證為準**；本報告已盡量標示哪些是官方明文、哪些是推論。

---

## 參考文獻

[^csi-params]: Kubernetes CSI. (2026). *Driver parameters*. In csi-driver-smb [Computer software]. GitHub. Retrieved 2026-12-12, from https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/docs/driver-parameters.md

[^csi-readme]: Kubernetes CSI. (2026). *README*. In csi-driver-smb [Computer software]. GitHub. Retrieved 2026-12-12, from https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/README.md

[^csi-known]: Kubernetes CSI. (2026). *Known issues*. In csi-driver-smb [Computer software]. GitHub. Retrieved 2026-12-12, from https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/known-issues.md

[^csi-nodeserver]: Kubernetes CSI. (2026). *pkg/smb/nodeserver.go*. In csi-driver-smb [Computer software]. GitHub. Retrieved 2026-12-12, from https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/pkg/smb/nodeserver.go

[^gh-repo]: Boudreau, G. (2026). *Greyhole* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole

[^gh-readme]: Boudreau, G. (2026). *README*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/README.md

[^gh-how]: Boudreau, G. (2026). *How Greyhole works*. In Greyhole Wiki. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/wiki/HowGreyholeWorks

[^gh-usage]: Boudreau, G. (2026). *USAGE*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://raw.githubusercontent.com/gboudreau/Greyhole/master/USAGE

[^gh-conf]: Boudreau, G. (2026). *greyhole.example.conf*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/blob/master/greyhole.example.conf

[^gh-schema]: Boudreau, G. (2026). *schema-mysql.sql*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/blob/master/schema-mysql.sql

[^gh-whatnot]: Boudreau, G. (2026). *What you shouldn't put in Greyhole shares*. In Greyhole Wiki. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/wiki/WhatNotToPutInGreyholeShares

[^gh-perm]: Boudreau, G. (2026). *Permissions data drives*. In Greyhole Wiki. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/wiki/Permissions-Data-Drives

[^gh-remote]: Boudreau, G. (2026). *Remote storage pool drives*. In Greyhole Wiki. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/wiki/RemoteStoragePoolDrives

[^gh-cli]: Boudreau, G. (2026). *CommandLineHelper.php*. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/blob/master/includes/CLI/CommandLineHelper.php

[^gh-inode]: Amahi. (n.d.). *Greyhole troubleshooting*. Amahi Wiki. Retrieved 2026-12-12, from https://wiki.amahi.org/index.php/Greyhole_troubleshooting

[^gh-93]: Boudreau, G. (2014). *Support hard links for deduplication* [Issue #93]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/93

[^gh-134]: Boudreau, G. (2015). *POSIX ACLs not kept in sync across greyhole directories* [Issue #134]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/134

[^gh-179]: Boudreau, G. (2017). *Everything seems to be locked by Samba* [Issue #179]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/179

[^gh-231]: Boudreau, G. (2020). *0-byte files* [Issue #231]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/231

[^gh-273]: Boudreau, G. (2021). *Share is locked...* [Issue #273]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/273

[^gh-321]: Boudreau, G. (2023). *fsck parallelism* [Discussion #322]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/discussions/322

[^gh-328]: Boudreau, G. (2024). *Feature request: Make read_smb_spool a separate task running concurrent* [Issue #328]. In Greyhole [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/328

[^gh-docker]: Boudreau, G. (2026). *samba-greyhole-docker* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/samba-greyhole-docker

[^gh-search]: GitHub. (2026). *Search results for "kubernetes" in gboudreau/Greyhole* [Search results]. GitHub. Retrieved 2026-12-12, from https://github.com/search?q=repo%3Agboudreau%2FGreyhole+kubernetes&type=issues

[^kernel-cifs]: The Linux Kernel Organization. (n.d.). *CIFS Client* [README]. Retrieved 2026-12-12, from https://www.kernel.org/doc/Documentation/filesystems/cifs/README

[^cve-smb]: Kubernetes Security Response Committee. (2026, April 10). *CVE-2026-3865: CSI driver for SMB path traversal via subDir may delete unintended directories on the SMB server* [Security advisory]. Retrieved 2026-12-12, from https://www.openwall.com/lists/oss-security/2026/04/11/3

[^cve-nfs]: Kubernetes Security Response Committee. (2026, March 17). *CVE-2026-3864: CSI driver for NFS path traversal via subDir* [Security advisory]. Retrieved 2026-12-12, from https://github.com/advisories/GHSA-2mjq-54qg-7w6j
