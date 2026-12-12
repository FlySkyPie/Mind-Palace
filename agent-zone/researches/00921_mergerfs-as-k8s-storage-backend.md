# mergerfs 能否作為 Kubernetes 儲存後端？

## 摘要

**可以，但需要理解其限制與適用場景。** mergerfs 本身是一個 FUSE（Filesystem in Userspace，使用者空間檔案系統）為基礎的聯合檔案系統（union filesystem），並非為 Kubernetes 設計的原生儲存方案。實務上有三種可行路徑：

1. **主機層掛載 + hostPath / local PV**：在節點上先掛載 mergerfs，再以 `hostPath` 或 local PersistentVolume 提供給 Pod。
2. **特權 DaemonSet**：利用官方容器映像以特權容器形式在每個節點執行 mergerfs。
3. **社群 CSI 驅動**：目前存在兩個社群維護、皆為零星的 CSI 驅動專案，可直接以 CSI 介面暴露 mergerfs 聯合卷。

然而，FUSE 檔案系統在 Kubernetes 中有已知的**節點穩定性風險**（尤其是 kubelet 同步迴圈被阻塞），因此在正式環境採用前必須進行完整的故障情境測試。若追求穩定，一般建議使用核心原生檔案系統（ext4、XFS、Btrfs）或成熟網路儲存（NFS、iSCSI）。

---

## 1. 背景：mergerfs 是什麼

mergerfs 是一套以 FUSE 實作的聯合檔案系統，由 Antonio SJ Musumeci（GitHub 帳號 trapexit）開發與維護[^repo]。它的核心概念是將多個檔案系統路徑（稱為 **branches**，分支）在邏輯上合併為單一掛載點，對應用程式呈現為一個虛擬的統一檔案系統[^repo]。

mergerfs 與 mhddfs、unionfs、aufs、DrivePool 概念相近，但主打簡潔、穩定、可設定性，以及接近原生效能的 IO 表現[^repo]。

### 1.1 設計定位

- **JBOFS（Just a Bunch of FileSystems）**：將任意數量的磁碟或路徑組合成單一目錄樹。
- **不做條帶化（striping）或同位檢查（parity）**：與 RAID 不同，每個檔案完整地儲存在單一底層磁碟上，不會被切分或分散[^repo]。
- **故障隔離**：若某顆磁碟故障，其他磁碟上的檔案仍可完整存取。
- **彈性擴充**：可隨時新增或移除磁碟／路徑，無需資料遷移。

mergerfs **不是備份或冗餘方案**，官方通常建議搭配 SnapRAID 提供同位檢查保護[^repo]。

### 1.2 運作方式

mergerfs 完全在使用者空間透過 FUSE 運作，扮演底層路徑的**代理（proxy）**角色[^repo]。當請求目錄內容時，mergerfs 會列出每個底層分支的檔案、去除重複項目，再回傳合併後的清單。

檔案建立時採用的**放置策略（policy）**決定新檔案落在哪個分支，例如[^repo]：

| 策略 | 說明 |
|---|---|
| `pfrd` | 路徑優先、隨機分配（預設值） |
| `epmfs` | 既有路徑優先、選擇剩餘空間最多者 |
| `mfs` | 剩餘空間最多者 |
| `lup` | 使用率最低者（v2.42.0 新增） |

自 v2.41.0 起，mergerfs 支援 **IO passthrough（直通 IO）**，在支援的 Linux 核心上可繞過 FUSE 的使用者空間資料路徑，達到接近原生的讀寫效能[^repo]。

### 1.3 專案現況

| 項目 | 內容 |
|---|---|
| 最新版本 | v2.42.0（2026-05-08 發佈）[^repo] |
| 授權 | ISC License（寬鬆的 BSD 類授權）[^repo] |
| 專案狀態 | 活躍維護中，發佈頻繁[^repo] |
| GitHub | github.com/trapexit/mergerfs，約 6,000 顆星[^repo] |

```mermaid
graph LR
    A["/disk1<br/>ext4"] --> M["mergerfs 掛載點<br/>/mnt/merged"]
    B["/disk2<br/>xfs"] --> M
    C["/disk3<br/>btrfs"] --> M
    M --> P["Pod / 應用程式<br/>看到單一統一目錄樹"]
```

---

## 2. Kubernetes 儲存後端的基本要求

要理解 mergerfs 是否適合，必須先了解 Kubernetes 對儲存後端的要求。CSI（Container Storage Interface，容器儲存介面）是目前的標準整合方式，自 Kubernetes v1.13 起進入 GA，驅動程式以 gRPC 實作 Identity、Controller、Node 三類服務，並透過 Unix Domain Socket 與 kubelet 溝通[^csi]。

### 2.1 常見的儲存提供方式

- **CSI 驅動（推薦）**：外部、可獨立部署的儲存整合標準[^csi]。
- **Local PersistentVolume**：代表節點上已掛載的本機裝置或目錄，採靜態配置，以 `nodeAffinity` 確保 Pod 被排程到正確節點，且與 Pod 生命週期無關[^localpv]。
- **hostPath**：直接將節點檔案系統中的檔案或目錄掛載進 Pod；功能強大但具安全風險，Kubernetes 官方文件建議盡量改用 local PV[^hostpath]。
- **NFS**：掛載既有的 NFS 共享，支援多個 Pod 同時寫入，但需自備 NFS 伺服器[^nfs]。

### 2.2 Kubernetes 依賴的檔案系統特性

Kubernetes 與其上執行的應用程式隱含依賴一組 POSIX 檔案系統語意[^volumes]：

| 特性 | 用途 |
|---|---|
| POSIX 相容性 | `stat`、`readdir`、`chmod`、`chown`、符號連結 |
| 原子性 rename | ConfigMap／Secret 更新、資料庫一致性 |
| `fsync` | 資料耐久性（資料庫等應用依賴） |
| 硬連結（hardlink） | 同一卷內的硬連結；跨卷則被禁止 |
| 檔案鎖（flock／fcntl） | 分散式應用協調 |
| inotify | 部分工作負載的檔案變更監控 |
| 綁定掛載（bind mount） | subPath 掛載機制 |
| `stat` 的回應性 | **kubelet 健康關鍵**：無回應的 `stat` 會阻塞整個同步迴圈 |

官方文件明確指出，**「一個卷不能包含指向不同卷中任何內容的硬連結」**，且掛載傳播（mount propagation）「並非在所有卷類型上都能一致運作」，建議僅用於 hostPath 或記憶體式 emptyDir[^volumes]。

---

## 3. mergerfs 作為 Kubernetes 儲存後端的三種方式

### 3.1 方式一：主機層掛載 + hostPath / local PV

最直接的做法是在節點上先掛載 mergerfs，再以 `hostPath` 或以指向該掛載點的 local PersistentVolume 提供給 Pod[^faq]。

```mermaid
graph TB
    subgraph Node["Kubernetes 節點"]
        D1["/dev/sdb1"] --> MF["mergerfs<br/>/mnt/merged"]
        D2["/dev/sdc1"] --> MF
        MF --> HP["hostPath 或 local PV<br/>/mnt/merged"]
        HP --> POD["Pod"]
    end
```

此方式的優點是架構簡單，mergerfs 在節點層以一般程序運作，與 Kubernetes 解耦；缺點是 Pod 對儲存的可攜性受限（節點綁定），且需自行以 systemd 等方式管理掛載與開機自動掛載。

### 3.2 方式二：特權 DaemonSet 容器

mergerfs 官方文件說明可透過 Docker／Podman／Kubernetes 以容器形式執行[^install]。官方提供的 docker-compose 範例顯示需要以下權限[^install]：

```yaml
services:
  mergerfs:
    image: ghcr.io/trapexit/mergerfs:TAG
    privileged: true
    cap_add:
      - SYS_ADMIN
    devices:
      - /dev/fuse:/dev/fuse
    command: -f '/mnt/to-merge/*' '/mnt/mergerfs'
    volumes:
      - /mnt/to-merge:/mnt/to-merge:rshared
      - /mnt/mergerfs:/mnt/mergerfs:z,shared
```

關鍵要求包括[^install]：

- 傳入主機的 `/dev/fuse` 裝置。
- 具備 `SYS_ADMIN` 能力（掛載 FUSE 檔案系統所需）。
- 常見做法是使用 `privileged: true`。
- **Rootless 容器執行環境不可行**（共享掛載命名空間在 rootless 模式下無法運作）。

維護者 trapexit 在相關 issue 中明確表示，mergerfs 使用 FUSE，因此**必須被賦予足夠權限**，「對所有 FUSE 檔案系統皆是如此，不只是 mergerfs」，且 mergerfs 也必須以 root 執行，否則需要非常小心處理使用者身分管理[^issue911]。

### 3.3 方式三：社群 CSI 驅動

目前有兩個社群維護的 CSI 驅動可直接將 mergerfs 暴露為 Kubernetes 卷。**兩者皆為零顆星、極早期專案，尚未經過大規模驗證**[^unioncsi][^blackdark]。

#### Ruakij/union-csi-driver

- 定位為「overlayfs 與 mergerfs 的 Kubernetes CSI 驅動」，後端可透過 Helm 參數 `--set backend=mergerfs` 選擇[^unioncsi]。
- 將 Pod 上已宣告的多個同層卷（siblings）合併為單一掛載點。
- 支援 PVC、generic ephemeral volume、emptyDir、configMap、secret、hostPath、NFS、iSCSI 等來源[^unioncsi]。
- 支援每分支寫入模式（`RW`、`RO`、`NC`）、管理員控制的選項政策（allowlist／denylist／defaults）、以 `fuse-sandbox` 沙箱化 mergerfs[^unioncsi]。
- 掛載可存活於驅動重啟、升級與驅逐（含 FUSE 型 mergerfs 掛載）[^unioncsi]。
- 驅動名稱：`mergerfs.csi.ruekov.eu`。
- 需求：Kubernetes 1.25 以上；mergerfs 沙箱模式需 Linux 5.12 以上[^unioncsi]。
- 授權：Apache License 2.0[^unioncsi]。
- 專案星數：0[^unioncsi]。

#### BlackDark/csi-driver-mergerfs

- 定位為 mergerfs 的 Kubernetes CSI 驅動，讓 Pod 將其自身的卷與允許的主機路徑聯合為單一合併卷[^blackdark]。
- 採用 **Mount Pod 模式**：每個 mergerfs pool 在自己的非特權 Mount Pod 中執行，使 pool 能存活於節點外掛重啟與 `helm upgrade`；pool 僅在所有分支卷掛載且可回應後才啟動[^blackdark]。
- 分支可為 Pod 自身的卷（`pvcRef`）或允許根目錄下的主機路徑，支援 `RW`／`RO`／`NC` 模式[^blackdark]。
- 若 Mount Pod 崩潰，會發出 `MountLost` 事件，並可選擇驅逐消費者 Pod 以重新排程[^blackdark]。
- 提供 Prometheus 指標與選用 Grafana 儀表板[^blackdark]。
- **狀態：pre-alpha（前 Alpha 階段）**，README 明確標示[^blackdark]。
- 需求：Kubernetes ≥ 1.34，僅限 Linux 節點；不支援 Windows 節點與 Kubernetes < 1.34[^blackdark]。
- 已知設計限制：一個 pool 無法跨 Pod 共享、不支援非 CSI PVC 作為分支、支援範圍外的宿主路徑等[^blackdark]。
- 授權：Apache-2.0（內含的 mergerfs 二進位檔為 ISC）[^blackdark]。

```mermaid
graph TB
    subgraph K8s["Kubernetes 叢集"]
        SC["StorageClass"] --> PVC["PersistentVolumeClaim"]
        PVC --> POD["應用程式 Pod"]
        POD -->|"CSI 呼叫"| CSID["社群 CSI 驅動<br/>union-csi-driver / csi-driver-mergerfs"]
        CSID -->|"mount"| MF["mergerfs FUSE 掛載"]
        MF --> BR1["分支 1<br/>PVC / hostPath"]
        MF --> BR2["分支 2<br/>NFS / iSCSI"]
    end
```

---

## 4. 風險與限制

### 4.1 FUSE 造成的 kubelet 阻塞風險（最關鍵）

這是 FUSE 檔案系統在 Kubernetes 中最危險的問題。當 kubelet 清理孤兒 Pod 目錄時，會對卷掛載點呼叫 `stat()`；若 FUSE 常駐程式（daemon）無回應（例如被 SIGSTOP、網路分區等），`stat()` **永遠不會回傳**，進而阻塞整個 kubelet 同步迴圈，導致[^k8s144846]：

- 節點顯示為 `Ready`，但無法排程新 Pod。
- Pod 卡在 `Terminating`。
- 處於 `Pending` 的 Pod 永遠無法啟動。
- 重啟 kubelet 也無效，因為會立即再次阻塞。

歷史上有大量 NFS 與 FUSE 掛載導致 kubelet 卡住的紀錄（如 Kubernetes issue #31272、#100178、#101622）[^k8s144846]。

### 4.2 subPath 清理失敗

當 subPath 目標的來源目錄在 FUSE 檔案系統（如 virtiofs）上被刪除時，掛載可能變成**陳舊／已刪除的掛載**：`stat()` 回傳 `ENOENT`，但掛載仍存在於 mountinfo 中。kubelet 會跳過清理該陳舊掛載，之後又因父目錄「非空」而無法移除，導致 Pod 無限期卡在 `Terminating`[^k8s139535]。

此外，kubelet 的 `umount` 路徑可能呼叫 FUSE 的掛載輔助程式（如 `fusermount`），而該程式在 CSI 驅動容器內可能不存在[^k8s139535]。

### 4.3 mergerfs 自身的技術限制

依官方技術行為與限制文件[^tech][^compat]：

- **inotify 半支援**：在 mergerfs 掛載點上的 inotify 可運作，但**頻外變更（直接修改底層分支，繞過 mergerfs 掛載）無法被偵測**。這是 FUSE 的根本限制，FUSE 沒有 API 可將外部事件往上傳遞[^tech]。因此依賴 inotify 做即時監控的應用（如媒體伺服器）看不到繞過掛載點的變更[^compat]。
- **硬連結跨分支不可能**：硬連結必須指向同一檔案系統／裝置上的 inode。由於每個分支是不同檔案系統，跨分支建立硬連結會回傳 `EXDEV`（跨裝置連結錯誤）[^tech]。
- **容器綁定掛載的陷阱**：若將 `/mnt/mergerfs/downloads` 與 `/mnt/mergerfs/movies` 以**分開的掛載**綁定進容器，兩者間的硬連結會失敗；必須改為掛載父目錄 `/mnt/mergerfs`[^tech]。
- **不支援 reflink／FICLONE**：FUSE 不支援 `clone_file_range`，因此 CoW reflink（如 Btrfs／ZFS 原生機制）無法透過 mergerfs 傳遞[^tech]。
- **SELinux**：FUSE 不支援逐 inode 標記，容器綁定掛載的 `:z`／`:Z` 重標記旗標在 mergerfs 路徑上等同無效[^tech]。
- **分支檔案系統阻塞會傳染**：若底層檔案系統凍結，mergerfs 執行緒會同步阻塞且無逾時機制[^tech]。
- **非 POSIX 檔案系統易出問題**：vfat、NTFS、CIFS、exfat，以及啟用 root squashing 的 NFS，可能回傳非預期錯誤而破壞 mergerfs 核心功能。ext4、Btrfs、XFS、ZFS、F2FS 相容性較佳[^tech]。

### 4.4 權限與安全成本

mergerfs 需要 `SYS_ADMIN`、`/dev/fuse` 裝置存取，通常還需 `privileged: true`，且必須以 root 執行[^install][^issue911]。在 Kubernetes 中，這意味著要在節點上執行特權工作負載，與最小權限原則相衝突，且部分受限環境（如 rootless、受限的 Pod 安全標準）無法採用。

### 4.5 缺乏官方支援

mergerfs 專案本身**沒有提供官方 CSI 驅動**[^faq]。官方文件僅說明「可以透過 Docker／Podman／Kubernetes 執行」，指的是以容器執行 mergerfs 程序，而非以 CSI 驅動向 Pod 暴露卷[^faq]。前述兩個 CSI 驅動均為第三方社群專案，且皆為零顆星、極早期階段。

---

## 5. 結論與建議

### 5.1 直接回答

**mergerfs 可以作為 Kubernetes 的儲存後端，但不是原生或推薦的生產級方案。** 它適合以下情境：

- **單節點或小型自架（homelab）叢集**，需要將多顆磁碟聯合為單一儲存池。
- **JBOFS 型媒體庫**：搭配媒體伺服器（Plex、Jellyfin 等），且能接受週期性掃描而非即時 inotify 偵測[^compat]。
- **本地快取前接雲端儲存**：合併本地磁碟與 rclone 遠端掛載等[^repo]。

### 5.2 決策建議

| 情境 | 建議 |
|---|---|
| 追求穩定與可維護性 | 使用核心原生檔案系統（ext4／XFS／Btrfs）或成熟網路儲存（NFS、iSCSI）[^k8s144846] |
| 需要單一目錄樹但可接受主機綁定 | 主機層掛載 mergerfs + hostPath／local PV[^faq] |
| 想以 CSI 介面暴露 mergerfs | 可評估社群 CSI 驅動，但須自行承擔 pre-alpha／零驗證風險[^unioncsi][^blackdark] |
| 生產環境 | 先針對故障情境（daemon 崩潰、網路分區、掛載無回應）進行完整測試再上線[^k8s144846] |

### 5.3 上線前檢查清單

- 確認節點核心為 Linux 5.12 以上（若採用沙箱化 mergerfs）[^unioncsi]。
- 確認底層分支使用 ext4／XFS／Btrfs／ZFS 等 POSIX 相容檔案系統[^tech]。
- 規劃硬連結工作流時，確保相關路徑位於同一 mergerfs 掛載內，而非分開綁定[^tech]。
- 針對依賴 inotify 的應用，改以週期性掃描或直接指向底層分支[^compat]。
- 評估以 `nosuid`／`nodev`／`noexec` 等掛載選項降低特權風險。
- 以 Chaos Engineering 方式驗證 kubelet 在掛載無回應時的行為[^k8s144846]。
- 準備好 fallback 方案（核心原生 FS／NFS），以備 FUSE 路徑出現穩定性問題。

---

## 註腳

[^repo]: trapexit. (n.d.). *trapexit/mergerfs* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs

[^tech]: trapexit. (n.d.). Technical behavior and limitations. In *mergerfs documentation*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/technical_behavior_and_limitations/

[^compat]: trapexit. (n.d.). Compatibility and integration. In *mergerfs documentation*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/compatibility_and_integration/

[^install]: trapexit. (n.d.). Installation. In *mergerfs documentation*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/setup/installation/

[^faq]: trapexit. (n.d.). Frequently asked questions. In *mergerfs documentation*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/

[^issue911]: trapexit. (2023, November 17). fuse: device not found [Issue comment]. *trapexit/mergerfs*. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs/issues/911

[^unioncsi]: Ruakij. (n.d.). *union-csi-driver: An overlayfs and mergerfs CSI driver for Kubernetes* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/Ruakij/union-csi-driver

[^blackdark]: BlackDark. (n.d.). *csi-driver-mergerfs* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/BlackDark/csi-driver-mergerfs

[^csi]: Kubernetes Authors. (n.d.). *Introduction — Kubernetes CSI developer documentation*. Retrieved 2026-12-11, from https://kubernetes-csi.github.io/docs/

[^volumes]: Kubernetes Authors. (n.d.). Volumes. In *Kubernetes documentation*. Retrieved 2026-12-11, from https://kubernetes.io/docs/concepts/storage/volumes/

[^localpv]: Kubernetes Authors. (n.d.). Storage classes and persistent volumes. In *Kubernetes documentation*. Retrieved 2026-12-11, from https://kubernetes.io/docs/concepts/storage/persistent-volumes/

[^hostpath]: Kubernetes Authors. (n.d.). Volume types. In *Kubernetes documentation*. Retrieved 2026-12-11, from https://kubernetes.io/docs/reference/storage/volume-types/

[^nfs]: Kubernetes Authors. (n.d.). Storage classes. In *Kubernetes documentation*. Retrieved 2026-12-11, from https://kubernetes.io/docs/concepts/storage/storage-classes/

[^k8s144846]: Kubernetes Authors. (2026, December). kubelet: syncLoop blocks in orphaned pod cleanup when a volume mount point does not respond [Issue #144846]. *kubernetes/kubernetes*. GitHub. Retrieved 2026-12-11, from https://github.com/kubernetes/kubernetes/issues/144846

[^k8s139535]: Kubernetes Authors. (2026). kubelet CleanSubPaths can leave pods stuck Terminating when subPath target stat returns ENOENT but mountinfo still has the mount [Issue #139535]. *kubernetes/kubernetes*. GitHub. Retrieved 2026-12-11, from https://github.com/kubernetes/kubernetes/issues/139535
