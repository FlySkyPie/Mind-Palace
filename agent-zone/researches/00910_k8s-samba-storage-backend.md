# Kubernetes 可以使用 Samba 作為儲存後端嗎？優缺點分析

## 摘要

**可以。** Kubernetes 本身沒有內建 SMB/CIFS 的 in-tree volume 外掛，但可透過 **SMB CSI Driver**（`smb.csi.k8s.io`）將 Samba 或任何 SMB/CIFS 檔案伺服器掛載為 PersistentVolume[^volumetypes][^csi-smb]。此驅動由 Kubernetes SIG Storage 維護、已達 GA（General Availability）狀態，支援 Linux 與 Windows 節點、動態佈建、ReadWriteMany（RWX）、磁碟區擴充與複製[^csi-smb]。

不過，**對以 Linux 容器為主的 Kubernetes 叢集而言，NFS 通常是更好的選擇**。SMB 的設計源自 Windows 的 ACL 安全模型，與 Kubernetes 依賴的 POSIX uid/gid、`fsGroup`、advisory file lock 語意存在根本落差，實務上被視為「可行但不理想，且坑很多」的儲存後端[^kernel-cifs][^sqlite-net]。

本報告說明技術實作方式、彙整優點與缺點，並與 NFS 做對照，最後給出適用與不適用的情境建議。

---

## 1. 背景：Kubernetes 與 SMB/CIFS 的關係

Kubernetes 官方 [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) 文件所列的 in-tree volume 型別（`configMap`、`emptyDir`、`hostPath`、`nfs`、`iscsi`、`local`、`csi` 等）中**並不包含 CIFS 或 SMB**[^k8s-volumes]。官方的 [Volume Types](https://kubernetes.io/docs/reference/storage/volume-types/) 參考頁列出所有 in-tree 型別（含已移除者）也同樣沒有 SMB/CIFS[^volumetypes]。換言之，**Kubernetes 從未內建 SMB/CIFS 外掛**，因此也**不存在 SMB 的 CSI migration 議題**（CSI migration 是把既有的 in-tree 外掛轉接到 CSI，沒有 in-tree 外掛就無從遷移）[^csi-migration]。

SMB 在 Kubernetes 上的支援一向是 out-of-tree，歷來有兩條路徑：

1. **FlexVolume（已淘汰）**：Microsoft 曾提供 Windows 節點用的 SMB FlexVolume 外掛，以 PowerShell 腳本部署[^k8s-volumes]。FlexVolume 自 Kubernetes v1.23 起 deprecated，Microsoft 的 `K8s-Storage-Plugins` 儲存庫亦已於 2026-06-11 封存[^k8s-volumes][^csi-migration]。
2. **SMB CSI Driver（現行建議）**：即 `smb.csi.k8s.io`，由 `kubernetes-csi` 組織（Kubernetes SIG Storage 專案）維護，為 GA 品質、支援 Linux 與 Windows 節點[^csi-smb]。

---

## 2. 如何在 Kubernetes 使用 Samba：SMB CSI Driver

### 2.1 專案概況

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `kubernetes-csi/csi-driver-smb`[^csi-smb] |
| GitHub 星數 | 約 680 顆（擷取時）[^csi-smb] |
| 授權 | Apache 2.0[^csi-smb] |
| CSI plugin 名稱 | `smb.csi.k8s.io`[^csi-smb] |
| 專案狀態 | GA（General Availability）[^csi-smb] |
| 支援的 Kubernetes 版本 | 1.21+（驅動 v1.20.4）[^csi-smb] |
| 主要維護者 | Kubernetes SIG Storage（`andyzhangx` 為主要維護與發行負責人）[^csi-smb] |

驅動的官方描述為：

> "This driver allows Kubernetes to access SMB server on both Linux and Windows nodes. The driver requires an existing and already configured SMB server. It supports dynamic provisioning of Persistent Volumes via Persistent Volume Claims by creating a new sub directory under the SMB server."[^csi-smb]

意即：**驅動只負責「掛載與佈建子目錄」，SMB 伺服器本身（例如 Samba）必須自行架設與維運**，驅動不會代管伺服器生命週期[^csi-smb][^driver-params]。

### 2.2 主要能力

- **動態佈建**：PVC 觸發時，在既有 SMB 分享下自動建立子目錄作為 PV[^csi-smb]。
- **ReadWriteMany（RWX）**：多個 Pod 可同時掛載同一磁碟區[^csi-smb]。
- **子目錄掛載**：`subDir` 參數支援自動建立，並可用 `${pvc.metadata.name}`、`${pvc.metadata.namespace}`、`${pv.metadata.name}` 等變數[^csi-smb]。
- **掛載選項**：StorageClass 與 PV 皆支援 `mountOptions`（如 `dir_mode`、`file_mode`、`uid`、`gid`、`mfsymlinks`、`cache`、`noserverino`、`noperm` 等）[^csi-smb]。
- **Windows 支援**：同時支援 Linux 與 Windows 節點[^csi-smb]。
- **磁碟區擴充與複製**：`allowVolumeExpansion: true`（v1.17.0 起），並支援 CSI cloning 與 inline ephemeral volume[^csi-smb]。
- **Kerberos 驗證**：支援 `sec=krb5` 及 Helm 的 `krb5AutoConfig`[^csi-smb]。
- **安裝方式**：Helm chart 或 kubectl 套用 manifest[^csi-smb]。

### 2.3 架構示意

```mermaid
graph TB
    subgraph Node["Kubernetes 節點 (Linux / Windows)"]
        Kubelet["kubelet"]
        NodePlugin["CSI Node Plugin<br/>(DaemonSet, privileged)"]
        CifsClient["Linux CIFS kernel client<br/>或 Windows SMB Global Mapping"]
        Kubelet --> NodePlugin --> CifsClient
    end
    subgraph ControlPlane["控制平面"]
        CtrlPlugin["CSI Controller<br/>(Deployment)"]
        K8sAPI["Kubernetes API"]
        K8sAPI --> CtrlPlugin
    end
    CtrlPlugin -->|"建立/刪除子目錄"| Samba
    CifsClient -->|"SMB 3.x over TCP 445"| Samba
    Samba["Samba / SMB 伺服器<br/>(須自行維運, 單點或 CTDB 叢集)"]
```

控制平面的 CSI Controller 負責在分享中建立／刪除子目錄；每個節點上的 Node Plugin 則透過核心的 CIFS 模組（Linux）或 `New-SmbGlobalMapping`（Windows）實際掛載[^csi-smb][^vitaliy]。

---

## 3. 優點（Pros）

### 3.1 原生檔案層級、支援 RWX

SMB 本質即為多寫入者的網路檔案系統，`ReadWriteMany` 存取模式可讓多個節點上的多個 Pod 同時掛載同一磁碟區，適合同時寫入共享資料的場景（如共享日誌、上傳目錄、多副本讀寫同一 dataset）[^csi-smb]。

### 3.2 與 Windows／Active Directory 環境高度整合

若叢集混用 **Windows 容器**，或組織既有的檔案伺服器即為 Windows／AD 架構，SMB 是最自然的協定：支援 SMB 3.0 signing 與 encryption、原生 AD 驗證，並可透過 Kerberos 掛載[^csi-smb][^vitaliy]。這正是 SMB 在 Kubernetes 生態中最主要的存在價值[^oneuptime]。

### 3.3 官方維護、GA 品質

相較於許多社群儲存外掛，`csi-driver-smb` 隸屬 Kubernetes SIG Storage，有正式 OWNERS、TestGrid 儀表板與穩定的發行節奏，屬 GA 專案，並非個人玩具專案[^csi-smb]。

### 3.4 Samba 是成熟的檔案服務軟體

Samba 本身歷史悠久、功能完整，且**支援高可用組態**：可搭配 GFS2／OCFS2 共享磁碟做 active/active 叢集 Samba，或使用 CTDB（Cluster Trivial Database）搭配 Pacemaker 提供 HA 與負載平衡的 CIFS 叢集，多節點對用戶端呈現為單一 SMB 伺服器[^redhat-samba-ha][^ctdb]。

### 3.5 混合環境單一分享格式

在同時有 Windows、Linux、macOS 的環境中，SMB 可作為跨平台共用的單一格式；若 NAS 已提供 SMB 分享，Kubernetes 可直接沿用[^homelabstarter]。

---

## 4. 缺點（Cons）

### 4.1 POSIX 權限與 `fsGroup` 語意落差

SMB 沒有原生 POSIX uid/gid 概念，Linux CIFS 用戶端須以掛載選項（`uid=`、`gid=`、`forceuid`、`forcegid`）**靜態模擬**檔案擁有者，而非隨檔案變動[^kernel-cifs]。完整 POSIX 行為只有在 Samba 啟用 CIFS Unix Extensions 時才有；Windows 伺服器、多數 NAS 與 Azure Files **不支援**此擴充[^kernel-cifs]。

Kubernetes 依賴 `chown`／`chgrp` 來讓磁碟區內容符合 `fsGroup`，而在不支援 Unix Extensions 的 SMB 分享上，這些操作會失敗或被靜默忽略，導致難以理解的「Permission denied」——使用者常誤以為是權限問題，實際是驗證或鎖定衝突[^kernel-cifs][^vitaliy]。實驗性的 `cifsacl` 掛載選項雖可嘗試把 Windows ACL 對映到 POSIX mode bits，但在核心中被標為 EXPERIMENTAL，生產採用有限[^kernel-cifs]。

### 4.2 檔案鎖定模型不相容

SQLite 等應用依賴 POSIX advisory lock（`fcntl`），但 SMB 使用**強制性 byte-range lock** 與 opportunistic lock（oplock），兩者語意不同，Linux CIFS 用戶端的轉譯並不完美[^kernel-cifs]。核心甚至提供 `nobrl` 選項**完全停用**對伺服器的 byte-range 鎖請求，作為「某些應用會被 cifs 強制鎖弄壞」的權宜之計——這對需要鎖的應用等同於放棄伺服器端鎖定[^kernel-cifs]。

### 4.3 資料庫／SQLite 損毀風險

SQLite 官方明確警告網路檔案系統的風險[^sqlite-net][^sqlite-corrupt]。官方文件指出：

> "SQLite depends on the underlying filesystem to do locking as the documentation says it will. But some filesystems contain bugs in their locking logic such that the locks do not always behave as advertised. This is especially true of network filesystems and NFS in particular."[^sqlite-corrupt]

WAL 模式更明文指出「**WAL 無法在網路檔案系統上運作**」，因為它需要跨程序共享記憶體，而不同主機上的程序無法共享記憶體[^sqlite-wal]。**多個 Pod 透過 SMB 共用同一 SQLite 資料庫，是高度資料損毀風險場景**[^sqlite-net][^gotosocial]。

### 4.4 部分檔案系統操作不支援或為權宜式實作

- **符號連結**：SMB 非原生支援，須靠 `mfsymlinks` 把 symlink 存成帶 `.symlink` 副檔名的文字檔，屬相容性 hack[^kernel-cifs]。
- **device file（mknod）、FIFO、socket**：在無 Unix Extensions 時不支援，`sfu` 選項僅提供有限模擬[^kernel-cifs]。
- **擴充屬性（xattr）**：需伺服器端支援 EA（Samba 3.0.6+ 或 Windows NTFS），多數伺服器預設關閉[^kernel-cifs]。
- **大小寫敏感**：SMB 預設大小寫不敏感，可能讓預期 POSIX 行為的 Linux 應用出錯[^kernel-cifs]。

### 4.5 Inode 與連線數限制

Linux CIFS 用戶端的 `serverino`／`noserverino` 各有問題：前者在單一分享內匯出多個檔案系統時 inode 可能衝突；後者產生的 inode 在卸載或重開機後會改變，**困擾依賴持久 inode 的應用**[^kernel-cifs]。Windows 端另有知名限制——同一使用者對同一伺服器僅能有一個連線，多個不同帳號連同一 `\\server\share` 會在重開機後報 Windows System Error 1219[^known-issues]。SMB 伺服器的並行開啟檔案數亦有上限，多 Pod 共用時可能觸及[^kernel-cifs]。

### 4.6 效能開銷

SMB 歷史上比 NFS 更「多話」（chatty）且對延遲更敏感；SMB 2.0/3.0 雖已大幅改善（指令數由約 100 降至 19），但每操作開銷仍較高[^wikipedia-smb]。此外 SMB 3.0 加密與簽章會增加兩端 CPU 負擔，且驅動的寫入快取行為在社群中仍有疑問（有 open issue 直接問「Is there a write cache?」）[^wikipedia-smb][^issue-1123]。實務案例中，有使用者以 `nolease`、`nobrl` 才把「Host is down」斷線從每分鐘 50–80 次降到 25 分鐘約 5–11 次，顯示特定 NAS 硬體與 CIFS 用戶端之間確有相容性問題[^vitaliy]。

### 4.7 Samba 伺服器本身是單點

CSI 驅動只是用戶端外掛，**不提供伺服器端備援**[^driver-params][^csi-smb]。SMB 3.0 的 Continuous Availability／Transparent Failover 需要 Windows Server 2012+ 或特定 Samba 叢集組態，一般 Samba 部署並未啟用；伺服器一旦中斷，所有使用 SMB 磁碟區的 Pod 都會 hang 到掛載逾時[^redhat-samba-ha][^ctdb]。此外同一節點上來自同一 SMB 伺服器的所有磁碟區共用一條 TCP session，連線一斷即同時影響全部磁碟區[^vitaliy]。

### 4.8 維運痛點

- **密碼輪替困難**：只改 Secret 不會更新既有掛載，核心會快取掛載當下的密碼；session 中斷後用戶端會以舊密碼每 10 秒重試，應用持續收到 Permission denied，建議以兩個權限相同的帳號輪替[^vitaliy]。
- **PVC 大小不是配額**：Pod 內 `df` 顯示的是整個伺服器磁碟，而非 PVC 要求的大小，配額須在伺服器端強制[^vitaliy]。
- **變更掛載選項需逐節點 drain**：因 CIFS 掛載在節點層（NodeStage）共用，單純 rollout restart 不會套用新選項，必須 drain 各節點[^vitaliy]。
- **安全弱點**：2026-04 的 **CVE-2026-3865**（CVSS 6.5）為 `csi-driver-smb` 的 `subDir` 路徑遍歷漏洞，與 `csi-driver-nfs` 的 CVE-2026-3864 共用同一段程式碼；具 PV 建立權者可設 `subDir: ../../...` 存取或刪除分享外的目錄，已於後續版本修補[^systemshardening]。

### 4.9 不支援 Volume Snapshot

相較 NFS CSI 驅動自 v4.3.0 起支援 snapshot（以 `tar` 實作），`csi-driver-smb` 的 examples 目錄**沒有** snapshot 範例，driver-parameters 文件也未提及 snapshot 參數，可判定其**未提供 volume snapshot 支援**[^csi-smb][^csi-nfs]。

### 4.10 生態採用度較低

`csi-driver-smb` 約 680 顆星，而 `csi-driver-nfs` 約 1.4k 顆星，NFS 驅動的採用度約為其兩倍[^csi-smb][^csi-nfs]。社群討論中對用 SMB 當 K8s 儲存普遍偏負面，例如 r/kubernetes 的高票評論直言這是「Rube Goldberg 式的檔案共享方案」，並警告若牽涉關鍵資料將面臨「failed mounts、可議的資料完整性、缺乏有意義的安全性、以及糟糕的效能」[^reddit-2024]；另有使用者建議「若對方能匯出 NFS，那樣會容易得多」[^reddit-2024]。

---

## 5. 與 NFS 的對照

| 面向 | NFS | SMB/CIFS |
| --- | --- | --- |
| Kubernetes 原生支援 | 有 in-tree `nfs` 型別[^k8s-volumes] | 無，須外掛 CSI[^k8s-volumes] |
| POSIX 語意 | 原生設計支援 uid/gid、`chmod`[^kernel-cifs] | 須靠 Unix Extensions 或靜態掛載選項模擬[^kernel-cifs] |
| `fsGroup` 支援 | 正常運作[^kernel-cifs] | chown/chgrp 可能靜默失敗[^kernel-cifs] |
| 檔案鎖定 | POSIX advisory lock 正確運作[^kernel-cifs] | 強制 byte-range lock，轉譯不完美[^kernel-cifs] |
| 符號連結 | 原生支援[^kernel-cifs] | 須 `mfsymlinks` hack[^kernel-cifs] |
| 資料庫安全性 | 對 SQLite 仍不安全[^sqlite-net] | 風險更高[^sqlite-net] |
| Volume Snapshot | 支援（v4.3.0 起）[^csi-nfs] | 不支援[^csi-smb] |
| Windows 容器 | 非主要目標[^oneuptime] | 原生支援[^oneuptime] |
| AD 整合 | 須額外 Kerberos 設定[^wikipedia-smb] | 原生[^oneuptime] |
| 協定效率 | 較低開銷（v3 stateless）[^wikipedia-smb] | 開銷較高[^wikipedia-smb] |
| CSI 驅動星數 | 約 1.4k[^csi-nfs] | 約 680[^csi-smb] |

總結：**NFS 與 Kubernetes 同屬 Unix 世界，語意貼合；SMB 則為 Windows 而設計，靠 Samba 提供相容層，落差即是各種坑的來源**[^kernel-cifs]。

---

## 6. 實務建議

### 6.1 適合用 Samba 的情境

1. 叢集執行 **Windows 容器**，或需與既有 Windows 檔案伺服器互通[^oneuptime][^vitaliy]。
2. 組織有 **Active Directory** 驗證需求[^oneuptime]。
3. 使用 **Azure Files** 且需要 SMB 相容性[^oneuptime]。
4. 既有 **legacy Windows 檔案伺服器無法匯出 NFS**[^reddit-2024]。
5. 混合 Windows／Linux／macOS 環境，希望以單一分享格式對外[^homelabstarter]。

### 6.2 不建議用 Samba 當後端的情境

1. **執行資料庫**（尤其 SQLite）：多 Pod 共用 SMB 上的資料庫是損毀高風險[^sqlite-net][^gotosocial]。此時應改用區塊儲存（local SSD／iSCSI，讓用戶端放上本地 ext4/XFS），或改用 client-server 型資料庫[^oneuptime]。
2. **Linux-only 且效能敏感的服務**：應選 NFS[^homelabstarter][^oneuptime]。
3. **需要 Volume Snapshot 的工作負載**：SMB CSI 不支援 snapshot[^csi-smb]。
4. **要求高可用與透明容錯**：一般 Samba 部署無 CA/Failover，伺服器即單點[^redhat-samba-ha][^ctdb]。

### 6.3 若仍要採用，請注意

- 以 `PersistentVolumeReclaimPolicy: Retain` 避免刪除 PVC 時誤刪資料[^homelabweekly]。
- 同一 SMB 伺服器在一個叢集內**只用一個 root share**，其餘以 `subPath` 區分，以避開 Windows Error 1219[^known-issues]。
- 對 `subDir` 加上 admission policy 阻擋 `..` 與開頭 `/`，並限制 PV 建立權限，以緩解路徑遍歷風險[^systemshardening]。
- 密碼輪替改用「兩個同權限帳號輪替」模式[^vitaliy]。
- 盤點核心版本相容性（特定版本曾導致 CIFS 掛載失敗）[^vitaliy]。

---

## 7. 結論

**技術上可行**：Kubernetes 可透過官方 GA 的 SMB CSI Driver 將 Samba 作為儲存後端，支援動態佈建、RWX、擴充、複製與 Kerberos，且在 Windows／AD 情境中是最自然的選擇[^csi-smb][^vitaliy]。

**但對 Linux 為主的叢集並不理想**：SMB 與 POSIX 語意的落差造成權限、鎖定、符號連結等一連串問題；資料庫有損毀風險；Samba 伺服器本身多為單點；不支援 snapshot；且社群採用度與口碑均明顯低於 NFS[^kernel-cifs][^sqlite-net][^csi-smb][^csi-nfs][^reddit-2024]。簡言之：**能用，但除非你身處 Windows／AD 生態，否則 NFS（或區塊儲存）幾乎總是更好的答案**[^oneuptime][^homelabstarter]。

---

## 參考文獻

[^csi-smb]: Kubernetes CSI. (2026). *SMB CSI Driver for Kubernetes* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/kubernetes-csi/csi-driver-smb

[^csi-nfs]: Kubernetes CSI. (2026). *NFS CSI Driver for Kubernetes* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/kubernetes-csi/csi-driver-nfs

[^k8s-volumes]: The Kubernetes Authors. (2026, September 25). *Volumes*. Kubernetes Documentation. Retrieved 2026-12-11, from https://kubernetes.io/docs/concepts/storage/volumes/

[^volumetypes]: The Kubernetes Authors. (2026). *Volume Types*. Kubernetes Documentation. Retrieved 2026-12-11, from https://kubernetes.io/docs/reference/storage/volume-types/

[^csi-migration]: The Kubernetes Authors. (2022, September 26). *Storage in-tree to CSI migration status update 1.25*. Kubernetes Blog. Retrieved 2026-12-11, from https://kubernetes.io/blog/2022/09/26/storage-in-tree-to-csi-migration-status-update-1.25/

[^known-issues]: Kubernetes CSI. (2026). *Known issues*. In csi-driver-smb. GitHub. Retrieved 2026-12-11, from https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/known-issues.md

[^driver-params]: Kubernetes CSI. (2026). *Driver parameters*. In csi-driver-smb. GitHub. Retrieved 2026-12-11, from https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/docs/driver-parameters.md

[^kernel-cifs]: The Linux Kernel Organization. (n.d.). *CIFS Client* [README]. Retrieved 2026-12-11, from https://www.kernel.org/doc/Documentation/filesystems/cifs/README

[^sqlite-net]: SQLite. (n.d.). *SQLite Over a Network, Caveats and Considerations*. Retrieved 2026-12-11, from https://sqlite.org/useovernet.html

[^sqlite-corrupt]: SQLite. (n.d.). *How To Corrupt An SQLite Database File*. Retrieved 2026-12-11, from https://www.sqlite.org/howtocorrupt.html

[^sqlite-wal]: SQLite. (n.d.). *Write-Ahead Logging*. Retrieved 2026-12-11, from https://www.sqlite.org/wal.html

[^gotosocial]: GoToSocial. (n.d.). *SQLite on networked storage*. GoToSocial Documentation. Retrieved 2026-12-11, from https://docs.gotosocial.org/en/latest/advanced/sqlite-networked-storage/

[^wikipedia-smb]: Wikipedia. (2026). *Server Message Block*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Server_Message_Block

[^vitaliy]: Leschenko, V. (2026, October 31). *Kubernetes for beginners. Part 24: Connecting SMB with csi-driver-smb*. Retrieved 2026-12-11, from https://www.vitaliy.org/en/post/k8s-for-beginners-part-24-csi-driver-smb

[^oneuptime]: OneUptime. (2025, December 15). *How to use NAS storage with Kubernetes (NFS, SMB, iSCSI)*. Retrieved 2026-12-11, from https://oneuptime.com/blog/post/2025-12-15-how-to-use-nas-storage-with-kubernetes/view

[^redhat-samba-ha]: Red Hat. (n.d.). *Samba high availability*. Red Hat Blog. Retrieved 2026-12-11, from https://www.redhat.com/en/blog/samba-high-availability

[^ctdb]: SambaWiki. (n.d.). *CTDB and Clustered Samba*. Retrieved 2026-12-11, from https://wiki.samba.org/index.php/CTDB_and_Clustered_Samba

[^homelabstarter]: HomeLab Starter. (2026, March). *Homelab Samba vs NFS share*. Retrieved 2026-12-11, from https://homelabstarter.com/homelab-samba-nfs-share/

[^homelabweekly]: Homelab Weekly. (2026, March). *Kubernetes NAS persistent volumes*. Retrieved 2026-12-11, from https://homelabweekly.com/kubernetes-nas-persistent-volumes/

[^reddit-2024]: r/kubernetes. (2024, January). *Anyone ever deal with windows file shares* [Online forum post]. Reddit. Retrieved 2026-12-11, from https://www.reddit.com/r/kubernetes/comments/19ep1wy/

[^systemshardening]: System Hardening. (2026). *Kubernetes CSI NFS and SMB driver security*. Retrieved 2026-12-11, from https://www.systemshardening.com/articles/kubernetes/csi-nfs-smb-security/

[^issue-1123]: Kubernetes CSI. (2026). *Is there a write cache?* [Issue]. In csi-driver-smb. GitHub. Retrieved 2026-12-11, from https://github.com/kubernetes-csi/csi-driver-smb/issues/1123
