# 以 NFS 作為 Kubernetes CSI 後端：使用體驗與「子目錄掛載」可行性

## 摘要（先講結論）

針對核心問題：**若 NFS 伺服器只 export `/var/foo`，Kubernetes 端能否掛載 `/var/foo/boo/moo`？**

答案是可以，而且這正是目前兩個主流方案的運作方式。

- **協定層面**：NFS 的 export 語意是「開放一棵目錄樹」，而非「逐一列舉可掛載的路徑」。客戶端只要請求的路徑位於已 export 的樹之內，伺服器的 `mountd` 就會解析出對應的 filehandle 並允許掛載，**伺服器端不需要為該子目錄另外寫一行 `/etc/exports`**[^exports5][^archnfs]。
- **Kubernetes 層面**：`kubernetes-sigs/nfs-subdir-external-provisioner` 與 `kubernetes-csi/csi-driver-nfs` 兩者的設計核心，都是「在單一 export 之下動態建立子目錄」[^nfssubdir][^csinfs]。因此 NFS 端對 K8s 端確實可以維持「無知」狀態：**只需 export 一個根路徑，不必為每個 PV/PVC 客製化 export**。

但這份「方便」伴隨著必須理解的代價：**容量不被強制、檔案鎖不可靠、單點故障、效能瓶頸，以及兩個專案本身的維護能量問題**。以下分章說明。

---

## 一、背景：Kubernetes 的儲存抽象

Kubernetes 把儲存拆成三層概念[^k8spv]：

| 概念 | 角色 |
| --- | --- |
| `PersistentVolume`（PV） | 叢集層級的實際儲存資源，由管理員或動態供應器建立 |
| `PersistentVolumeClaim`（PVC） | 使用者對儲存的需求宣告（容量、存取模式） |
| `StorageClass` | 描述「如何動態供應」的模板，指向某個 provisioner |

「NFS 作為後端」在 K8s 的實作上其實有兩條截然不同的路：

```mermaid
flowchart TD
    A["使用者建立 PVC"] --> B{"StorageClass 指向誰？"}
    B -->|"provisioner: nfs.csi.k8s.io"| C["csi-driver-nfs<br/>（CSI 架構，Kubernetes 官方 CSI 專案）"]
    B -->|"provisioner: k8s-sigs.io/nfs-subdir-external-provisioner"| D["nfs-subdir-external-provisioner<br/>（舊式 out-of-tree provisioner）"]
    B -->|"無 StorageClass，手寫 PV"| E["靜態供應：直接使用 in-tree nfs volume type"]
    C --> F["在 NFS export 之下建立子目錄"]
    D --> F
    E --> F
    F --> G["Pod 掛載該子目錄"]
```

無論走哪條路，最後都是「在既有的 NFS export 之下的某個子目錄」被掛載進 Pod。

---

## 二、NFS 協定本質：export 的是「樹」，不是「點」

### 2.1 export 與子目錄掛載的差異

很多人會把兩件事混為一談：

1. **Export 一個子目錄**：在 `/etc/exports` 中針對 `filesystem` 的子目錄寫一行設定。這是 `exports(5)` 所警告的做法。
2. **客戶端掛載某個 export 底下的子路徑**：伺服器只 export 上層目錄，客戶端請求較深的路徑。

`exports(5)` 手冊頁對第一種情境的說明為[^exports5]：

> "If a subdirectory of a filesystem is exported, but the whole filesystem isn't then whenever a NFS request arrives, the server must check not only that the accessed file is in the appropriate filesystem (which is easy) but also that it is in the exported tree (which is harder). This check is called the subtree_check."

換句話說，`subtree_check` 這個選項之所以存在，正是因為「export 子目錄」需要額外驗證路徑是否仍落在被 export 的子樹內。而這個檢查本身會帶來副作用：伺服器必須把檔案位置資訊編進 filehandle，因此當客戶端開著檔案而檔案被重新命名時，就可能出問題[^exports5]。

`exports(5)` 同時警告，export 子目錄可能讓惡意使用者以「猜測 filehandle」的方式存取到子目錄之外、甚至其他檔案系統的內容[^exports5]：

> "First, it may be possible for a malicious user to access files on the filesystem outside of the exported subdirectory, by guessing filehandles for those other files."

由於這些問題，nfs-utils 自 1.1.0 版起，預設由 `subtree_check` 改為 `no_subtree_check`[^exports5]：

> "Since release 1.1.0, the default is no_subtree_check as subtree checking tends to cause more problems than it is worth."

### 2.2 客戶端掛載子路徑：位於同一檔案系統時直接可行

若 `/var/foo` 與 `/var/foo/boo/moo` 位於**同一個檔案系統**，客戶端只要執行：

```
mount -t nfs server:/var/foo/boo/moo /mnt/local
```

即可成功。伺服器的 `mountd` 會沿著已 export 的 `/var/foo` 往下解析路徑，確認請求落在受控子樹內，並回傳對應子目錄的 filehandle。**這個過程不需要在 `/etc/exports` 額外增加任何一行。** ArchWiki 的 NFS 條目也示範了客戶端直接以子路徑掛載的用法[^archnfs]。

### 2.3 跨檔案系統時：需要 `crossmnt` 或 `nohide`

唯一的例外是**子目錄其實是另一個檔案系統的掛載點**（例如 `/var/foo/boo` 是另一顆磁碟或 bind mount 上去的）。此時 NFSv3 的預設行為是把子檔案系統「藏起來」，客戶端在該位置只會看到一個空目錄[^exports5]：

> "Normally, if a server exports two filesystems one of which is mounted on the other, then the client will have to mount both filesystems explicitly to get access to them. If it just mounts the parent, it will see an empty directory at the place where the other filesystem is mounted. That filesystem is 'hidden'."

要讓子檔案系統可見，有兩種選項[^exports5]：

| 選項 | 設在誰身上 | 行為 |
| --- | --- | --- |
| `nohide` | **子**檔案系統 | 子檔案系統需要**自己**有一行 export 設定，但設定後就不會被藏起來 |
| `crossmnt` | **父**檔案系統 | 父底下所有被掛載的檔案系統都會被**隱式 export**，沿用父的選項（`fsid=` 除外） |

`crossmnt` 的說明為[^exports5]：

> "With nohide the child filesystem needs to be explicitly exported. With crossmnt it need not. If a child of a crossmnt file is not explicitly exported, then it will be implicitly exported with the same export options as the parent, except for fsid=."

### 2.4 NFSv4 的差異

若使用 NFSv4，上述「隱藏子檔案系統」的問題不存在。`exports(5)` 明確寫道[^exports5]：

> "This option is not relevant when NFSv4 is used. NFSv4 never hides subordinate filesystems. Any filesystem that is exported will be visible where expected when using NFSv4."

因此若採用 NFSv4，只要父目錄被 export，底下所有內容（含子檔案系統）自然可見，無須 `crossmnt` 或 `nohide`。這也是許多實務部署選擇 `nfsvers=4.x` 的原因之一[^csinfs]。

```mermaid
flowchart LR
    S1["NFS Server<br/>只 export /var/foo"] --> Q{"/var/foo/boo/moo<br/>是否為同一檔案系統？"}
    Q -->|"是（同一 FS）"| R1["直接可掛載<br/>無需額外 export"]
    Q -->|"否（跨 FS 掛載點）"| V{"NFS 版本？"}
    V -->|"NFSv3"| R2["預設被隱藏<br/>需 crossmnt（父）或 nohide（子）"]
    V -->|"NFSv4"| R3["永遠可見<br/>無需特殊選項"]
```

---

## 三、Kubernetes 上的兩個主流方案

### 3.1 `kubernetes-sigs/nfs-subdir-external-provisioner`

這是 SIG-Storage 底下的舊式動態供應器，約 **3,053 顆星**（依 GitHub API，2026-12-03 之快照）[^nfssubdir]。其設計正是「單一 export + 動態子目錄」[^nfssubdir]：

> "NFS subdir external provisioner is an automatic provisioner that use your **existing and already configured** NFS server to support dynamic provisioning of Kubernetes Persistent Volumes via Persistent Volume Claims. Persistent volumes are provisioned as `${namespace}-${pvcName}-${pvName}`."

README 兩度強調伺服器必須「已經存在且配置完成」，且**從未要求為每個 PVC 建立獨立的 export**[^nfssubdir]：

> "To note again, you **must already have an NFS Server**."

它支援以 `pathPattern` 自訂目錄命名模板，可用 Go template 語法取出 PVC 的 namespace、name、labels、annotations[^nfssubdir]：

| 參數 | 說明 | 預設 |
| --- | --- | --- |
| `pathPattern` | 以 PVC metadata 產生目錄路徑模板，例如 `${.PVC.namespace}-${.PVC.name}` | n/a（未設時用 `${namespace}-${pvcName}-${pvName}`） |
| `onDelete` | `delete` 刪除目錄、`retain` 保留目錄 | 未設時目錄被改名為 `archived-<volume.Name>` |
| `archiveOnDelete` | 設為 `false` 時刪除目錄；若 `onDelete` 有值則被忽略 | 同上 |

需注意社群回報 `pathPattern` 在含多層資料夾時，刪除行為可能有 bug（issue #347），且有人建議不要使用 `pathPattern`[^issue347]。

### 3.2 `kubernetes-csi/csi-driver-nfs`

這是 Kubernetes CSI 官方專案，約 **1.4k 顆星**，專案狀態為 **GA**[^csinfs]。README 描述[^csinfs]：

> "The driver requires an existing and already configured NFSv3 or NFSv4 server. It supports dynamic provisioning of Persistent Volumes via Persistent Volume Claims by creating a new sub directory under the NFS server."

其動態供應的 StorageClass 參數如下[^csiparams]：

| 參數 | 意義 | 必填 | 預設 |
| --- | --- | --- | --- |
| `server` | NFS 伺服器位址（域名或 IP） | 是 | |
| `share` | NFS 共享路徑 | 是 | |
| `subDir` | share 底下的子目錄；不存在時驅動會自動建立 | 否 | |
| `mountPermissions` | 掛載後 `chmod` 的權限；`0` 表示不執行 | 否 | `0` |
| `uid` / `gid` | `CreateVolume` 時對「新建子目錄」執行 `chown`（僅 Linux） | 否 | |
| `onDelete` | 刪除時保留目錄的行為 | 否 | `delete`（另有 `retain`、`archive`） |

`subDir` 支援以 PVC/PV metadata 變數展開[^csiparams]：

> "if `subDir` value contains following strings, it would be converted into corresponding pv/pvc name or namespace
> - `${pvc.metadata.name}`
> - `${pvc.metadata.namespace}`
> - `${pv.metadata.name}`"

這裡最關鍵的是 **VolumeID 格式**[^csiparams]：

```
{nfs-server-address}#{share-name}#{sub-dir-name}
```

例如靜態 PV 範例中 `volumeHandle: nfs-server.default.svc.cluster.local/share##`，搭配 `volumeAttributes.share: /`[^csipv]。這個三段式格式正是「伺服器 + export 根 + 子目錄」的編碼，直接對應本章開頭的問題：**子目錄是掛載來源的一部分，而不是一個獨立 export**[^csiparams]。

### 3.3 靜態供應（手寫 PV）

若不想引入動態供應器，也可直接使用 in-tree 的 `nfs` volume type。官方文件指出[^k8svol]：

> "You must have your own NFS server running with the share exported before you can use it."

且 Pod spec 中的 `nfs.path` 就是指向某個 export 路徑[^k8svol]：

```yaml
volumes:
- name: test-volume
  nfs:
    server: my-nfs-server.example.com
    path: /my-nfs-volume
    readOnly: true
```

Kubernetes 本身不限制 `path` 必須是 export 的根，也不限制 `path` 必須是獨立的 export——它只是把該字串交給核心的 mount 指令。是否可行，取決於 NFS 伺服器端的樹狀結構與選項[^k8svol]。

---

## 四、直接回答：`export /var/foo`，可否掛載 `/var/foo/boo/moo`？

**可以。** 綜合前述：

1. **NFS 層**：只要 `/var/foo/boo/moo` 不是跨檔案系統的掛載點，客戶端即可直接掛載；`mountd` 會沿著已 export 的 `/var/foo` 解析路徑[^exports5][^archnfs]。
2. **K8s 動態供應層**：`nfs-subdir-external-provisioner` 會掛載整個 `/var/foo`，然後在其中建立子目錄（如 `default-myclaim-pvc-xxxx`）給各 PVC 使用[^nfssubdir]。
3. **K8s CSI 層**：`csi-driver-nfs` 以 `share: /var/foo` 搭配 `subDir: boo/moo`（或靜態 PV 的 `volumeHandle: server#/var/foo#boo/moo`）來描述同一個掛載[^csiparams]。
4. **跨檔案系統時**：若 `boo` 或 `moo` 是另一顆磁碟的掛載點，NFSv3 下需在父 export 加 `crossmnt`，或改用 NFSv4[^exports5]。

也就是說，**NFS 端確實可以對 K8s 端「保持無知」**：只需 export 一個根目錄，不必為每個 PV/PVC 客製化 export 或是事先建立對應目錄（動態供應器會自動建立）[^nfssubdir][^csinfs]。

```mermaid
sequenceDiagram
    participant U as 使用者
    participant K as Kubernetes API
    participant P as Provisioner (CSI 或 subdir)
    participant N as NFS Server
    U->>K: 建立 PVC (2Gi, RWX)
    K->>P: 觸發動態供應
    P->>N: 掛載既有 export /var/foo
    P->>N: 建立子目錄 /var/foo/boo/moo
    N-->>P: 成功
    P-->>K: 回傳 PV (volumeHandle = server#/var/foo#boo/moo)
    K-->>U: PVC Bound
    Note over N: NFS 端未新增任何 export 設定
```

---

## 五、使用體驗：優點

| 優點 | 說明 |
| --- | --- |
| **支援 ReadWriteMany（RWX）** | 官方文件明確指出 NFS 可被多個寫入者同時掛載[^k8svol]，這是 in-tree 儲存型別中少數原生支援者（對比 iSCSI 僅允許單一寫入者[^k8svol]） |
| **協定單純、易於理解與除錯** | NFS 是成熟且廣泛部署的協定，網路與權限問題多半已有既有工具與經驗可循 |
| **NFS 端可保持無知** | 不需為每個 PVC 開 export，維運面大幅簡化[^nfssubdir][^csinfs] |
| **與既有基礎設施整合容易** | 企業既有的 NAS／檔案伺服器可直接沿用，無須另建 Ceph、Longhorn 等分散式儲存[^nfssubdir] |
| **csi-driver-nfs 功能較完整** | 自 v4.3.0 起支援快照與 Volume 複製（clone）；快照以 `tar`／`tar.gz` 實作，並拒絕 archive 中的路徑穿越[^csinfs] |
| **可動態供應** | 兩個方案都支援由 PVC 觸發、自動建立子目錄的動態供應[^nfssubdir][^csinfs] |

---

## 六、使用體驗：限制與痛點

### 6.1 容量不被強制（最高頻的抱怨）

`nfs-subdir-external-provisioner` README 明文列出三項限制[^nfssubdir]：

> - "The provisioned storage is not guaranteed. You may allocate more than the NFS share's total size. The share may also not have enough storage space left to actually accommodate the request."
> - "The provisioned storage limit is not enforced. The application can expand to use all the available storage regardless of the provisioned size."
> - "Storage resize/expansion operations are not presently supported in any form."

社群 issue #379 具體描述了此現象，並被專案以「not planned」關閉[^issue379]：

> "When a Persistent Volume Claim (PVC) is created with a specific storage request (e.g., 5GB), the nfs-provisioner allows users/applications to write data beyond this requested limit, utilizing the full capacity of the underlying NFS server's shared directory... The reported capacity within the pod reflects the entire share's size, not the PVC's requested size."

有使用者回應認為這其實是「特性而非 bug」，因為他們只在意底層儲存總量[^issue379]。這反映出 NFS 後端的本質：**它是一個共享檔案系統，而非具備隔離的區塊儲存**。NFS 本身沒有原生的 project quota 機制；配額只能靠底層檔案系統（如 XFS／ext4 的 project quota）在伺服器端實現，且無法透過 NFS 對每個子目錄或每個客戶端強制[^nfssubdir]。

### 6.2 檔案鎖不可靠（對資料庫致命）

NFSv3 的檔案鎖由另一套 sideband 協定 **NLM（Network Lock Manager）** 處理[^nfslock]，在容器化環境中常見失效。SQLite 官方 FAQ 直白警告[^sqlitefaq]：

> "This is because fcntl() file locking is broken on many NFS implementations. You should avoid putting SQLite database files on NFS if multiple processes might try to access the file at the same time."

SQLite 的「When To Use」頁面補充[^sqliteuse]：

> "If file locking does not work correctly, two or more clients might try to modify the same part of the same database at the same time, resulting in corruption."

PostgreSQL 官方文件則列出使用 NFS 的硬性要求[^pgdocs]：

> "The only firm requirement for using NFS with PostgreSQL is that the file system is mounted using the `hard` option. With the `hard` option, processes can 'hang' indefinitely if there are network problems, so this configuration will require a careful monitoring setup."
>
> "It is strongly recommended to use the `sync` export option on the NFS server on systems where it exists (mainly Linux). Otherwise, an fsync or equivalent on the NFS client is not actually guaranteed to reach permanent storage on the server, which could cause corruption similar to running with the parameter fsync off."

意即：**有狀態資料庫（SQLite、PostgreSQL、MySQL）放在 NFS 上，要嘛靠 `hard`+`sync` 換取資料安全（但可能無限卡住），要嘛承擔損毀風險。** 這不是 K8s 的問題，而是 NFS 一致性模型的固有限制。

### 6.3 單點故障與缺乏 HA

兩個方案都假設存在「一台」NFS 伺服器[^nfssubdir][^csinfs]。若該伺服器掛掉，搭配 `hard` 掛載選項的 Pod 會無限卡住，且無法被排程到其他節點。NFSv4 雖有名義上的 multi-server namespace（pNFS）能力，但兩個供應器皆未支援，實務上難以設定[^pgdocs]。

### 6.4 效能瓶頸

所有流量集中於單一 NFS 伺服器的磁碟 I/O、網路頻寬與 CPU。此外 NFS 的 **close-to-open 一致性模型**會在每次檔案關閉時強制 flush 快取，對大量小檔案的工作負載傷害極大[^archnfsts]：

> "When you are writing lots of small files from the client, this means that the server spends most of its time waiting for small files to be written to its disk, which can cause a significant reduction in throughput."

### 6.5 權限與安全議題

- **fsGroup 與 chown 需要伺服器配合**：`csi-driver-nfs` 文件指出，`mountPermissions` 或 `uid`/`gid` 的 `chown` 需要 NFS export 允許（`no_root_squash`，或採用的 squash uid 擁有該路徑）；被 root squash 的 export 常會以 nobody 擁有目錄，導致供應或掛載失敗[^csiparams]。
- **`mountPermissions: "0777"` 不安全**：文件警告這會讓 share 變成 world-writable，且無法解決跨 GID 隔離問題，不應用於多租戶或跨信任邊界的環境[^csiparams]。
- **fsGroup 會覆蓋 StorageClass 的 gid**：若 Pod 設了 `securityContext.fsGroup`，kubelet 的遞迴 `chown` 會把 GID 換掉，並蓋過先前設定的 `gid`[^csiparams]。
- **舊式供應器預設 777 權限**：社群 issue #377 回報 `nfs-subdir-external-provisioner` 建立的 volume 預設為 777，被視為安全隱憂[^issue377]。

### 6.6 stale file handle

當伺服器重啟、檔案系統重新掛載，或目錄被改名時，客戶端手上的 filehandle 可能失效，回傳 `NFS4ERR_STALE`。搭配 `pathPattern` 使用時尤其容易觸發，因為目錄結構可能被重新命名[^exports5][^issue347]。

### 6.7 mountOptions 傳遞問題

`nfs-subdir-external-provisioner` 的 README 完全未記載 `mountOptions` 參數[^nfssubdir]，社群 issue 也回報 StorageClass 上的 mountOptions 實際未被套用[^issue305]：

> "The options appear on the storage class, but doesn't get mounted with that option (the mount point I see running mount shows timeo=600, the default value)."

`csi-driver-nfs` 在 `DeleteVolume`／`DeleteSnapshot` 時也因 CSI 規格限制無法直接傳遞 mountOptions，須改用 Kubernetes secret 的 workaround[^csiparams]。

此外，in-tree 的 `nfs` volume type 對 mountOptions 的限制相當嚴格。社群 issue 回報，諸如 `root_squash`、`all_squash`、`anonuid=`、`anongid=` 等選項在 Pod 排程階段就會報錯[^k8snex260]。因此若打算靠 K8s 端的 mountOptions 來處理權限映射，往往行不通，必須回到 NFS 伺服器端設定。

### 6.8 `crossmnt` 的傳遞限制

需特別留意，`crossmnt` **不會傳遞 `fsid=`**。若子目錄本身又是另一個 NFS 檔案系統（NFS re-export 情境），`crossmnt` 無法讓客戶端跨越該層，必須為該 NFS 檔案系統顯式 export[^kernreexport]：

> "The `crossmnt` export does not propagate `fsid=`, so it will not allow traversing into further nfs filesystems; if you wish to export nfs filesystems mounted under the exported filesystem, you'll need to export them explicitly."

這是「NFS 端保持無知」原則的少數例外之一。

### 6.9 舊式供應器的專案維護能量

`nfs-subdir-external-provisioner` 的多個 issue 都被 triage bot 以「缺乏足夠貢獻者」為由自動關閉為 not planned[^issue379][^issue350][^issue377]。這代表該專案實質上處於維護模式，新功能開發停滯。

### 6.10 舊式供應器的 fsGroup 支援

舊式供應器不支援自動 chown 子目錄內容，社群 issue #350 請求實作 fsGroup 支援但被關閉[^issue350]。

---

## 七、綜合評估：何時適合、何時不適合

```mermaid
flowchart TD
    A["工作負載需要共用檔案儲存嗎？"] -->|"否，需要資料庫或區塊儲存"| B["改用區塊儲存<br/>（Ceph RBD、Longhorn、雲端 SSD）"]
    A -->|"是，且為 RWX 共享"| C{"對效能/鎖的要求？"}
    C -->|"SQLite/PostgreSQL 等有狀態 DB"| D["不建議 NFS<br/>鎖與一致性風險高"]
    C -->|"AI 訓練資料、日誌、媒體、組態共享"| E["適合 NFS<br/>特別是 csi-driver-nfs"]
    C -->|"需要容量隔離與強制配額"| F["不適合<br/>NFS 不強制容量"]
```

| 情境 | 建議 |
| --- | --- |
| 多 Pod 共享讀寫的資料集、模型、日誌、媒體檔 | 適合，且是 NFS 的長處（RWX）[^k8svol] |
| 有狀態資料庫（SQLite／PostgreSQL／MySQL） | 不建議，鎖與一致性風險高[^sqlitefaq][^pgdocs] |
| 需要嚴格容量隔離與配額的 SaaS 多租戶 | 不適合，NFS 不強制容量[^nfssubdir][^issue379] |
| 需要高效能小檔案隨機 I/O | 不適合，close-to-open 一致性造成嚴重症能損失[^archnfsts] |
| 需要 HA 與容錯 | 不適合，單一伺服器即單點故障[^pgdocs] |
| 既有 NAS 基礎設施、想要低維運成本 | 適合，NFS 端可保持無知[^nfssubdir][^csinfs] |

---

## 八、實務建議

1. **優先選 `csi-driver-nfs`**：它是 Kubernetes CSI 官方專案、狀態為 GA、功能較完整（快照、clone），且比舊式 provisioner 有更活躍的維護[^csinfs]。
2. **使用 NFSv4**：可避免 NFSv3 的子檔案系統隱藏與 NLM 鎖相關問題[^exports5]。
3. **NFS 端只需 export 單一根目錄**：例如 `export /var/foo`，並視需要加上 `crossmnt`（若底下有跨檔案系統掛載點）[^exports5]。
4. **若 Pod 需要寫入權限**：優先使用 `securityContext.fsGroup` 並搭配相符的 GID，避免使用 `mountPermissions: "0777"`[^csiparams]。
5. **若目錄所有權需要事先調整**：善用 `csi-driver-nfs` 的 `uid`／`gid` 與 `subDir` metadata 模板[^csiparams]。
6. **避免將資料庫放在 NFS 上**；若不得已，務必在伺服器端設定 `sync` export 並使用 `hard` 掛載，同時建立監控[^pgdocs]。
7. **容量規劃要靠伺服器端**：由於 K8s 不會強制 PVC 容量，請在 NFS 伺服器端以底層檔案系統的 project quota 或獨立 volume 進行總量控管[^nfssubdir]。

### 範例：csi-driver-nfs 動態供應的 StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: nfs-server.example.com
  share: /var/foo
  subDir: "${pvc.metadata.namespace}/${pvc.metadata.name}"
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.1
```

對應的靜態 PV 則以三段式 `volumeHandle` 描述同一個掛載[^csipv]：

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-static-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteMany
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: nfs-server.example.com#/var/foo#boo/moo
    volumeAttributes:
      server: nfs-server.example.com
      share: /var/foo
```

---

## 參考文獻

[^exports5]: Linux NFS Server. (n.d.). *exports(5) — NFS server export table*. Retrieved 2026-12-12, from https://www.man7.org/linux/man-pages/man5/exports.5.html

[^archnfs]: ArchWiki. (n.d.). *NFS*. Retrieved 2026-12-12, from https://wiki.archlinux.org/title/NFS

[^archnfsts]: ArchWiki. (n.d.). *NFS/Troubleshooting*. Retrieved 2026-12-12, from https://wiki.archlinux.org/title/NFS/Troubleshooting

[^nfssubdir]: Kubernetes SIG Storage. (n.d.). *nfs-subdir-external-provisioner*. Retrieved 2026-12-12, from https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner

[^csinfs]: Kubernetes CSI. (n.d.). *csi-driver-nfs*. Retrieved 2026-12-12, from https://github.com/kubernetes-csi/csi-driver-nfs

[^csiparams]: Kubernetes CSI. (n.d.). *Driver parameters — csi-driver-nfs*. Retrieved 2026-12-12, from https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/docs/driver-parameters.md

[^csipv]: Kubernetes CSI. (n.d.). *pv-nfs-csi.yaml*. Retrieved 2026-12-12, from https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/deploy/example/pv-nfs-csi.yaml

[^k8spv]: The Kubernetes Authors. (n.d.). *Persistent volumes*. Retrieved 2026-12-12, from https://kubernetes.io/docs/concepts/storage/persistent-volumes/

[^k8svol]: The Kubernetes Authors. (n.d.). *Volumes*. Retrieved 2026-12-12, from https://kubernetes.io/docs/concepts/storage/volumes/

[^sqlitefaq]: SQLite. (n.d.). *Frequently asked questions*. Retrieved 2026-12-12, from https://www.sqlite.org/faq.html

[^sqliteuse]: SQLite. (n.d.). *Appropriate uses for SQLite*. Retrieved 2026-12-12, from https://www.sqlite.org/whentouse.html

[^pgdocs]: The PostgreSQL Global Development Group. (n.d.). *Creating a database cluster*. Retrieved 2026-12-12, from https://www.postgresql.org/docs/current/creating-cluster.html

[^nfslock]: Wikimedia Foundation. (n.d.). *Network File System — File locking*. Retrieved 2026-12-12, from https://en.wikipedia.org/wiki/Network_File_System

[^issue379]: dhamoder24. (2025, November 13). *NFS Provisioner does not enforce PVC storage capacity limits, allowing data writes beyond requested size* [Issue #379]. Retrieved 2026-12-12, from https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner/issues/379

[^issue377]: Cris-GarGon. (2025, August 22). *Volumes created with nfs-client-provisioner have 777 permissions by default* [Issue #377]. Retrieved 2026-12-12, from https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner/issues/377

[^issue350]: mossroy. (2024, August 27). *Please implement fsGroup, to automatically chown subdir contents* [Issue #350]. Retrieved 2026-12-12, from https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner/issues/350

[^issue347]: uniit. (2024, August 5). *onDelete: delete doesn't work if pathPattern contains folders* [Issue #347]. Retrieved 2026-12-12, from https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner/issues/347

[^issue305]: dstieglitz. (2023, September 7). *mountOptions on EKS* [Issue #305]. Retrieved 2026-12-12, from https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner/issues/305

[^k8snex260]: kmarokas. (2018, August 3). *fsGroup securityContext does not apply to NFS mount* [Issue #260]. Retrieved 2026-12-12, from https://github.com/kubernetes/examples/issues/260

[^kernreexport]: The Linux Kernel Organization. (n.d.). *Reexporting NFS filesystems*. Retrieved 2026-12-12, from https://www.kernel.org/doc/html/latest/filesystems/nfs/reexport.html
