# 如何以 NFS 作為 Kubernetes 的儲存後端

## 摘要

NFS（Network File System，網路檔案系統）是 Kubernetes 少數原生支援 `ReadWriteMany`（多節點同時讀寫）的儲存類型之一，因此常被用於需要跨節點共享檔案的場景，例如內容管理系統、CI/CD 工作區、共用檔案倉庫與開發測試環境。Kubernetes 本身「不會」內建 NFS 伺服器，也不內建 NFS provisioner，使用者必須自行準備已匯出（export）的 NFS 共享，再透過三種主要路徑之一接入：原生 in-tree `nfs` volume plugin（靜態佈建）、`nfs-subdir-external-provisioner`（舊式 external provisioner，支援動態佈建），或新一代的 CSI 驅動 `csi-driver-nfs`（`nfs.csi.k8s.io`，支援動態佈建、快照、複製與擴容）。

本報告說明這三種路徑的原理、安裝方式、StorageClass 參數、存取模式，以及 NFS 在 Kubernetes 中的關鍵缺陷（無硬性配額、單點失效、缺乏認證與傳輸加密）與替代方案比較。

---

## 1. 背景：為什麼要用 NFS？

Kubernetes 的儲存抽象分為三層概念：

- **Volume**：定義在 Pod spec 中的儲存掛載點。
- **PersistentVolume（PV）**：由管理員或 provisioner 建立的叢集層級儲存資源。
- **PersistentVolumeClaim（PVC）**：使用者對儲存的需求宣告，會與符合條件的 PV 綁定。

NFS 的核心價值在於**存取模式**。Kubernetes 支援的存取模式包括 `ReadWriteOnce`（RWO，僅單節點讀寫）、`ReadOnlyMany`（ROX）、`ReadWriteMany`（RWX，多節點同時讀寫）與 `ReadWriteOncePod`。多數雲端區塊儲存（如 AWS EBS、GCE PD、Azure Disk）僅支援 RWO，而 **NFS 同時支援 RWX、ROX 與 RWO**，是「多個 Pod 跨節點同時寫入同一份檔案」的少數通用選項之一[^k8saccessmode][^k8snfsref]。

官方文件對 NFS volume 的描述為：NFS volume 允許將既有的 NFS 共享掛載進 Pod；與 `emptyDir` 不同，其內容在 Pod 移除後仍會保留，只是被卸載（unmount），因此可預先填充資料並在 Pod 之間共享，且「可被多個寫入者同時掛載」[^k8snfsref]。

```mermaid
flowchart LR
    subgraph Cluster["Kubernetes 叢集"]
        P1["Pod A<br/>(node-1)"]
        P2["Pod B<br/>(node-2)"]
        P3["Pod C<br/>(node-3)"]
    end
    NFS[("NFS Server<br/>/exported/share")]
    P1 -->|"RWX 掛載"| NFS
    P2 -->|"RWX 掛載"| NFS
    P3 -->|"RWX 掛載"| NFS
```

---

## 2. 三種接入路徑總覽

| 路徑 | 類型 | 動態佈建 | 快照 | 擴容 | 專案成熟度 |
|---|---|---|---|---|---|
| 原生 in-tree `nfs` volume | 內建 volume plugin | 否（僅靜態） | 否 | 否 | 隨 Kubernetes 內建 |
| `nfs-subdir-external-provisioner` | SIG Storage external provisioner | 是 | 否 | 否 | ★ 約 3.1k[^subdirrepo] |
| `csi-driver-nfs`（`nfs.csi.k8s.io`） | CSI 驅動（GA） | 是 | 是 | 是（best-effort） | ★ 約 1.4k[^csidriverrepo] |

此外，社群另有 `nfs-ganesha-server-and-external-provisioner`（★ 約 485），可在叢集內「自行架設」NFS 伺服器（Ganesha）並提供動態佈建，屬於在叢集內部署 NFS server 的方案[^ganesharepo]。

---

## 3. 路徑一：原生 in-tree NFS volume plugin（靜態佈建）

Kubernetes 內建 `nfs` volume 類型，可**直接**在 Pod spec 或 PV 中引用既有的 NFS server 與路徑。此路徑**不需要任何 provisioner**，但必須手動建立 PV。

### 3.1 直接在 Pod 中使用

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pd
spec:
  containers:
  - image: registry.k8s.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /my-nfs-data
      name: test-volume
  volumes:
  - name: test-volume
    nfs:
      server: my-nfs-server.example.com
      path: /my-nfs-volume
      readOnly: true
```

**重要限制**：官方文件明確指出，**無法在 Pod spec 中指定 NFS 掛載選項（mount options）**；只能改在 NFS 伺服器端設定，或使用節點上的 `/etc/nfsmount.conf`，或改用 PersistentVolume（PV 允許設定掛載選項）[^k8snfsref]。

### 3.2 靜態 PV + PVC

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv
spec:
  capacity:
    storage: 100Gi
  accessModes:
    - ReadWriteMany
  nfs:
    server: nfs-server.example.com
    path: "/exported/path"
  persistentVolumeReclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 100Gi
  storageClassName: ""   # 留空以進行靜態綁定
```

官方文件強調：「你必須自己有一個正在執行且已匯出共享的 NFS 伺服器，才能使用它。」這也隱含 Kubernetes 不提供內建的 NFS provisioner，伺服器需由使用者自行維護[^k8snfsref]。

值得注意的是，NFS **並未**被列入 Kubernetes「已移除的 in-tree volume 類型」清單。已移除的類型包含 `awsElasticBlockStore`、`azureDisk`、`azureFile`、`cephfs`、`cinder`、`gcePersistentDisk`、`glusterfs`、`rbd`、`vsphereVolume` 等，但 NFS 不在其中，代表在近期版本（文件對應至 1.37）仍為有效且支援的 in-tree volume 類型[^k8snfsref]。

---

## 4. 路徑二：nfs-subdir-external-provisioner（動態佈建）

**專案**：`kubernetes-sigs/nfs-subdir-external-provisioner`（★ 約 3.1k、約 837 forks、約 504 commits，源自 `kubernetes-incubator/external-storage`）[^subdirrepo]。

### 4.1 原理

它是一個「舊式 external provisioner」，底層仍使用 in-tree 的 `nfs` volume plugin，**不是 CSI 驅動**。部署為單一 Deployment，將 NFS 共享掛載到容器內的 `/persistentvolumes`；當 PVC 建立時，在該共享下建立子目錄 `${namespace}-${pvcName}-${pvName}`；PVC 刪除時移除或封存該子目錄[^subdirrepo]。

其預設 provisioner 名稱為 `k8s-sigs.io/nfs-subdir-external-provisioner`。

### 4.2 安裝（Helm）

```bash
helm repo add nfs-subdir-external-provisioner \
  https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/
helm install nfs-subdir-external-provisioner \
  nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
  --set nfs.server=x.x.x.x \
  --set nfs.path=/exported/path
```

### 4.3 StorageClass 與 PVC

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-client
provisioner: k8s-sigs.io/nfs-subdir-external-provisioner
parameters:
  onDelete: delete        # 或 retain（封存為 archived-<volume.Name>）
---
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: test-claim
spec:
  storageClassName: nfs-client
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Mi
```

主要參數[^subdirrepo]：

| 參數 | 說明 | 預設 |
|---|---|---|
| `onDelete` | `delete` 刪除目錄、`retain` 保留目錄（封存為 `archived-<volume.Name>`） | 封存為 `archived-<volume.Name>` |
| `archiveOnDelete` | 若為 `false` 則刪除目錄（若已設定 `onDelete` 則忽略） | — |
| `pathPattern` | 以 PVC metadata 為樣板的目錄路徑，例如 `${.PVC.namespace}/${.PVC.annotations.nfs.io/storage-path}` | 自動 `{namespace}-{pvcName}-{pvName}` |

---

## 5. 路徑三：NFS CSI 驅動 `csi-driver-nfs`（建議做法）

**專案**：`kubernetes-csi/csi-driver-nfs`（★ 約 1.4k、約 325 forks、約 2,282 commits），狀態為 **GA（General Availability）**，CSI plugin 名稱為 `nfs.csi.k8s.io`，最新版本為 `v4.13.6`，支援 Kubernetes 1.21+[^csidriverrepo][^csiinstall]。

### 5.1 功能

- 動態佈建（StorageClass + PVC，於 NFS 共享下建立子目錄）
- 靜態佈建（手動建立 PV + PVC）
- **Volume 快照**（可選 gzip 壓縮、可設定封存大小上限）
- **Volume 複製（cloning）**
- `fsGroupPolicy`（`File` 模式，使 Pod 層級 `securityContext.fsGroup` 生效）
- Volume 擴容（`allowVolumeExpansion: true`）
- 子目錄 metadata 轉換（`${pvc.metadata.name}`、`${pvc.metadata.namespace}`、`${pv.metadata.name}`）
- 佈建時控制 uid/gid 擁有者、逐 volume 的掛載權限[^csiinstall][^csiparams]

### 5.2 安裝（Helm）

```bash
# 二選一加入 repo
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
# 或（自 4.13.0 起，不受 GitHub rate limit 影響）
helm repo add csi-driver-nfs https://kubernetes-csi.github.io/csi-driver-nfs

helm repo update csi-driver-nfs
helm search repo csi-driver-nfs --versions
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs --namespace kube-system --version 4.13.6
```

> 注意：自 `4.11.0` 起，Helm chart 版本移除 `v` 前綴以符合 semver，因此 `--version` 應寫 `4.13.6` 而非 `v4.13.6`[^csiinstall]。

### 5.3 安裝（kubectl 腳本）

```bash
# 遠端安裝
curl -skSL https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/v4.13.6/deploy/install-driver.sh | bash -s v4.13.6 --

# 或本地安裝
git clone https://github.com/kubernetes-csi/csi-driver-nfs.git
cd csi-driver-nfs
./deploy/install-driver.sh v4.13.6 local
```

驗證：

```bash
kubectl -n kube-system get pod -o wide -l app=csi-nfs-controller
kubectl -n kube-system get pod -o wide -l app=csi-nfs-node
```

### 5.4 動態佈建

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: nfs-server.default.svc.cluster.local
  share: /
reclaimPolicy: Delete
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-dynamic-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: nfs-csi
```

### 5.5 靜態佈建

靜態 PV 的 `volumeHandle` 格式為 `{nfs-server-address}#{share-name}#{sub-dir-name}`，例如 `nfs-server.default.svc.cluster.local/share#subdir#`。官方建議以「NFS server 位址 + 子目錄名 + 共享名」組合出唯一值[^csiparams]。

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-static-pv
spec:
  capacity:
    storage: 100Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: nfs-server.example.com/share#subdir1#
    volumeAttributes:
      server: nfs-server.example.com
      share: /share
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-static-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 100Gi
  storageClassName: ""
  volumeName: nfs-static-pv
```

### 5.6 CSI StorageClass 參數

| 參數 | 意義 | 必填 | 預設 |
|---|---|---|---|
| `server` | NFS 伺服器主機名稱/IP | 是 | — |
| `share` | NFS 匯出（export）路徑 | 是 | — |
| `subDir` | 共享下的子目錄（支援 `${pvc.metadata.name}`、`${pvc.metadata.namespace}`、`${pv.metadata.name}`） | 否 | 自動產生 |
| `mountPermissions` | 掛載根目錄的八進位權限（如 `"0777"`、`"0755"`；`0` 表示不 chmod） | 否 | `0` |
| `uid` | 對子目錄 `chown` 的數值 UID（僅 Linux） | 否 | 省略（保持 root） |
| `gid` | 對子目錄 `chown` 的數值 GID（僅 Linux） | 否 | 省略（保持 root） |
| `onDelete` | PVC 刪除時的處置：`delete`、`retain`、`archive` | 否 | `delete` |

掛載選項在 StorageClass 的 `mountOptions` 中設定，用於 `NodePublishVolume`（掛載進 Pod）；若要在 `DeleteVolume` 時也套用，需額外以 secret 方式繞道[^csiparams]。

---

## 6. 存取模式（Access Modes）

| 存取模式 | NFS 支援 | 說明 |
|---|---|---|
| `ReadWriteMany`（RWX） | 支援 | 多個節點上的多個 Pod 可同時讀寫，NFS 專為此設計 |
| `ReadOnlyMany`（ROX） | 支援 | 多個 Pod 可唯讀掛載 |
| `ReadWriteOnce`（RWO） | 支援 | 可用，但無法發揮 NFS 的共享優勢 |

CSI 驅動同時支援 NFSv3 與 NFSv4，兩者皆允許並行寫入[^k8snfsref][^csiinstall]。NFS 是 Kubernetes 中少數真正支援 RWX 的儲存類型，這也是它在共享檔案場景廣泛被採用的主因[^k8saccessmode]。

---

## 7. 主要缺陷與風險

### 7.1 無硬性配額（No Hard Quota）

`nfs-subdir-external-provisioner` 的 README 明確列出以下限制[^subdirrepo]：

> **The provisioned storage is not guaranteed.** You may allocate more than the NFS share's total size. The share may also not have enough storage space left to actually accommodate the request.
>
> **The provisioned storage limit is not enforced.** The application can expand to use all the available storage regardless of the provisioned size.
>
> **Storage resize/expansion operations are not presently supported** in any form.

換言之，PVC 中 `resources.requests.storage: 10Gi` 只是「宣告」，NFS 在協定層級**不會**對個別目錄強制配額，應用程式可寫滿整台 NFS 共享。若要限額，只能仰賴伺服器端 NFS quota 或檔案系統層級配額（如 `xfs_quota`），且 Kubernetes 對此無感知[^subdirrepo]。

### 7.2 效能（Performance）

- NFS 相較於本機或直連儲存多了網路傳輸開銷。
- 效能受限於 NFS 伺服器的網路頻寬、磁碟 I/O 與 CPU。
- NFSv3 缺乏整合式鎖定機制（依賴 `rpc.statd`/`rpc.lockd`）；NFSv4 有整合鎖定，但可能有鎖競爭（lock contention）。
- 不適合延遲敏感或高 IOPS 的工作負載（如資料庫）。

### 7.3 單點失效（Single Point of Failure）

NFS 伺服器在未做高可用（HA）時即為單點失效；一旦伺服器失效，**所有使用該 NFS 的 Pod 等同停擺**，直到伺服器恢復。CSI 驅動與 provisioner 皆**沒有**內建多路徑（multipath）或容錯移轉（failover）。

### 7.4 安全性（Security）

- 常見的 NFS 設定使用 **AUTH_SYS**，即信任客戶端宣告的 UID/GID，等同任何 Pod 都能冒充任意使用者。
- in-tree volume plugin 不直接支援 Kerberos（RPCSEC_GSS）。
- 從 Pod 內掛載需要所有節點都能連線到 NFS 伺服器，擴大了網路攻擊面。
- CSI 驅動雖支援佈建時 `uid`/`gid` 的 `chown`，但這需要匯出設定 `no_root_squash`（本身即是安全風險）。
- NFSv3 **無傳輸加密**；NFSv4 搭配 Kerberos（`krb5p`）可加密，但難以透過 Kubernetes volume plugin 輕鬆設定。

### 7.5 擴容限制

`nfs-subdir-external-provisioner` **不支援** volume 擴容，嘗試擴容會陷入錯誤狀態：`Ignoring the PVC: didn't find a plugin capable of expanding the volume; waiting for an external controller to process this PVC.`[^subdirrepo]。CSI 驅動則支援擴容（`allowVolumeExpansion: true`），但由於底層 NFS 共享無法真正動態調整大小，此功能僅屬 best-effort[^csiinstall]。

---

## 8. 與替代方案比較

| 特性 | NFS（in-tree / CSI） | AWS EFS CSI | Azure Files CSI | CephFS（CSI） | Longhorn | Rook/Ceph（Block） |
|---|---|---|---|---|---|---|
| 存取模式 | RWX | RWX | RWX | RWX | RWO | RWO |
| 動態佈建 | CSI 支援 | 支援 | 支援 | 支援 | 支援 | 支援 |
| 擴容 | 僅 CSI | 支援 | 支援 | 支援 | 支援 | 支援 |
| 快照 | 僅 CSI | 支援 | 支援 | 支援 | 支援 | 支援 |
| 硬性配額 | 否 | 否 | 否 | 是 | 是 | 是 |
| 傳輸加密 | 否（需手動） | 是 | 是 | 是 | 是（靜態） | 是 |
| 認證 | 否（信任 UID） | IAM | SAS Key | CephX | 是 | CephX |
| 高可用 | 需自行建置 | 受管 | 受管 | 分散式 | 內建 | 分散式 |
| 速度 | 中等 | 中等 | 中等 | 快 | 快（本機 SSD） | 快 |
| 複雜度 | 低 | 低 | 低 | 中 | 中 | 高 |

**建議**：

- 簡單共享儲存（開發測試、CI/CD、內容倉庫）：使用 `nfs-subdir-external-provisioner` 或 CSI 驅動搭配既有 NFS 伺服器，最簡單且可攜。
- AWS 生產環境：使用 **AWS EFS CSI driver**（受管、HA、加密、無單點）。
- Azure 生產環境：使用 **Azure Files CSI driver**（受管、HA、加密）。
- 自建機房的高效能 RWX：使用 **Rook/CephFS**（分散式、HA、配額、強認證）。
- 資料庫或效能敏感的區塊工作負載：**不要用 NFS**，改用 Rook/Ceph RBD、Longhorn 或雲端區塊儲存 CSI。
- 多租戶叢集：NFS 缺乏內建認證與配額，屬重大風險，建議改用 CephFS、EFS 或 Azure Files。

---

## 9. 決策流程

```mermaid
flowchart TD
    A["需要 Kubernetes 共享儲存"] --> B{"需要 RWX<br/>跨節點同時寫入?"}
    B -- 否 --> C["用雲端區塊 CSI 或<br/>Rook/Longhorn RWO"]
    B -- 是 --> D{"已有自架 NFS 伺服器?"}
    D -- 是 --> E{"需要動態佈建/快照/擴容?"}
    D -- 否 --> F["雲端:EFS/Azure Files<br/>自建:CephFS"]
    E -- 否 --> G["原生 in-tree nfs<br/>靜態 PV"]
    E -- 是 --> H["csi-driver-nfs<br/>nfs.csi.k8s.io (建議)"]
    E -- "舊環境/簡單" --> I["nfs-subdir-external-provisioner"]
```

---

## 10. 結論

以 NFS 作為 Kubernetes 儲存後端有兩條成熟且互補的路線：若只需靜態綁定既有共享，使用 Kubernetes 內建的 in-tree `nfs` volume 即可；若需動態佈建，`nfs-subdir-external-provisioner`（★ 約 3.1k）是舊式但成熟、簡單的選擇；而 **NFS CSI 驅動 `nfs.csi.k8s.io`（★ 約 1.4k、GA、v4.13.6）是新一代建議做法**，額外提供快照、複製、擴容與 fsGroup 支援。無論採哪條路線，都必須認清 NFS 的根本限制：**無硬性配額、缺乏認證與傳輸加密、伺服器為單點失效**。在生產環境與多租戶場景，應優先評估受管的雲端共享檔案服務或 CephFS 等具備配額與強認證的方案。

---

## 參考資料

[^k8snfsref]: Kubernetes. (n.d.). Volume types. Retrieved 2026-12-11, from https://kubernetes.io/docs/reference/storage/volume-types/#nfs

[^k8saccessmode]: Kubernetes. (n.d.). Volumes. Retrieved 2026-12-11, from https://kubernetes.io/docs/concepts/storage/volumes/

[^subdirrepo]: Kubernetes SIG Storage. (n.d.). nfs-subdir-external-provisioner. Retrieved 2026-12-11, from https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner

[^csidriverrepo]: Kubernetes CSI. (n.d.). csi-driver-nfs. Retrieved 2026-12-11, from https://github.com/kubernetes-csi/csi-driver-nfs

[^csiinstall]: Kubernetes CSI. (n.d.). Install NFS CSI driver. Retrieved 2026-12-11, from https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/docs/install-nfs-csi-driver.md

[^csiparams]: Kubernetes CSI. (n.d.). Driver parameters. Retrieved 2026-12-11, from https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/docs/driver-parameters.md

[^ganesharepo]: Kubernetes SIG Storage. (n.d.). nfs-ganesha-server-and-external-provisioner. Retrieved 2026-12-11, from https://github.com/kubernetes-sigs/nfs-ganesha-server-and-external-provisioner
