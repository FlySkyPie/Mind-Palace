# Podman 巢狀掛載能力研究：在已掛載目錄下再掛載唯讀子目錄

**研究日期**：2026-12-25  
**研究問題**：Podman 是否能在同一容器內先掛載一個目錄，再將另一個目錄掛載到其子路徑，且子目錄以唯讀模式掛載？

## 摘要

**可以。** Podman 支援在同一容器內設定重疊的掛載目的路徑，例如 `--volume /host/a:/data --volume /host/b:/data/child:ro`，也支援以 `--mount type=bind` 做出相同配置[^podman-docs][^discussion-18593]。Podman 會在產生 OCI runtime 設定前，依目的路徑深度排序掛載，確保父層 `/data` 先於子層 `/data/child` 被掛載[^sortmounts][^issue-24309]。

不過，實務上有三個重要條件：

1. **子目錄應先存在**：若父層來源目錄中沒有 `child` 目錄，OCI runtime 為了滿足 Linux 核心「掛載目標必須存在」的要求，會自動建立空檔案或空目錄；由於父層本身是 bind mount，這個新建動作會回寫到主機來源目錄，即使該掛載標示為 `:ro` 也可能發生[^issue-24309]。若主機來源所在檔案系統本身是唯讀的，則建立失敗會導致容器無法啟動。因此應預先建立子目錄。
2. **唯讀需要各自指定**：`:ro` 只對該次掛載本身生效，不會遞迴套用到其下的其他掛載或子掛載；父層 `:ro` 不會自動讓子層變成唯讀[^issue-24229]。若父層與子層都要唯讀，兩者都應明確加上 `:ro`。
3. **來源目錄中的核心 submount 行為取決於掛載語法**：`--volume` 預設使用非遞迴的 `bind`，來源目錄下既有的 submount 不會被帶入容器，需加上 `rbind` 才會遞迴掛入；相對地，`--mount type=bind` 預設為遞迴，若要不遞迴則需加上 `bind-nonrecursive`。無論哪種語法，`:ro` 都不是遞迴唯讀[^podman-docs][^issue-24229]。

## 1. 背景與名詞定義

Podman 是無常駐程序（daemonless）的容器引擎，專案在 GitHub 上約有 33,604 顆星（2026-12-25 擷取）[^podman-repo]。它支援 OCI runtime（例如 crun、runc），並以 Linux mount namespace 實作容器內的檔案系統視圖。

本報告使用以下名詞：

- **Bind mount**：將主機上的一個目錄或檔案直接映射到容器內某個路徑的掛載方式。
- **Volume mount**：將 Podman 管理的具名或匿名 volume 掛載到容器內路徑；對容器而言，它最終仍是以 bind mount 形式呈現。
- **巢狀掛載（nested mount）**：在容器內某個已掛載路徑的子路徑上，再掛載另一個來源，例如 `/data` 與 `/data/child` 同時是掛載點。
- **唯讀（read-only, `:ro`）**：該掛載點在容器內不可寫入。

Podman 的 `podman-run(1)` 文件明確指出可以指定多個 `--volume` 選項來掛載一個或多個 volume[^podman-docs]。文件在說明 `--volume` 的 `rbind` 時指出，預設的 `bind` 不會把來源目錄的 submount 掛進容器；若要把來源目錄及其所有 submount 一併遞迴掛載，必須使用 `rbind`。另一方面，`--mount type=bind` 的 `bind-nonrecursive` 選項說明指出，`--mount type=bind` 預設是遞迴的，必須明確指定 `bind-nonrecursive` 才會改成非遞迴[^podman-docs]。

下圖說明本研究關注的配置：主機的 `/srv/app/data` 掛載到容器 `/data`，主機的 `/srv/app/child` 再掛載到 `/data/child`，兩者都要求唯讀。

```mermaid
flowchart LR
    subgraph Host["主機檔案系統"]
        HA["/srv/app/data<br/>（內含預先建立的 child/ 目錄）"]
        HB["/srv/app/child<br/>（要唯讀呈現的資料）"]
    end

    subgraph Container["容器掛載命名空間"]
        D["/data<br/>bind mount :ro"]
        DC["/data/child<br/>bind mount :ro"]
    end

    HA -->|"bind mount :ro"| D
    HB -->|"bind mount :ro，覆蓋 /data/child"| DC
    D -.->|"父層 child 目錄的內容被遮蔽"| DC
```

## 2. Podman 的實際行為

### 2.1 支援重疊的目的路徑

Podman 接受巢狀路徑的掛載設定。官方維護者 Luap99 在討論區以 bind mount 加上匿名 volume 示範：在 `/test` 這層 bind mount 之下，再把匿名 volume 掛到 `/test/subdir`，兩個掛載都存在，內層掛載會覆蓋父層 `/test/subdir` 的內容[^discussion-18593]。

Podman 的 issue #17129 也直接使用巢狀 bind mount 作為重現指令：

```bash
podman run --rm \
  -v /nfs/folder_A/:/toplevel \
  -v /nfs/folder_B:/toplevel/subdir \
  ...
```

該 issue 的失敗原因是 NFS 搭配 uid mapping 與 `DAC_OVERRIDE` 的權限問題，而不是 Podman 不接受巢狀掛載；維護者 giuseppe 說明這是 NFS 在 user namespace 下的預期限制，並建議預先建立子目錄[^issue-17129]。這反而佐證了 `/toplevel` 與 `/toplevel/subdir` 這種巢狀掛載語法本身是 Podman 所支援的。

### 2.2 Podman 會自動把父層排在子層之前

在 Linux 上，父層掛載點必須先存在，子層的目標路徑才能被掛載。Podman 在將掛載清單交給 OCI runtime 前會先排序。原始碼中的 `sortMounts` 會依目的路徑的 `/` 數量排序，並特例將根目錄 `/` 視為第 0 層，因此 `/data` 會排在 `/data/child` 之前[^sortmounts]。

Luap99 在 issue #24309 中明確說明：

> "Podman will sort the mount order properly for you, so for first mount `/dir` then `/dir/arm64`. If we do not do that the file would just be overmounted and not be visible at all."[^issue-24309]

這表示即使使用者把命令列參數寫成子層在前、父層在後，Podman 仍會把父層排到子層前面；不過，將父層寫在前面、子層寫在後面較容易閱讀與維護。

### 2.3 子目錄不存在時：OCI runtime 會建立目標，且可能回寫主機

Linux 核心要求 bind mount 的目標 inode 必須存在。若父層來源目錄中沒有 child 目錄，OCI runtime 會在目標路徑建立空檔案或空目錄，再進行掛載。因為父層 `/data` 本身就是一個 bind mount，這個新建動作實際上會落到主機的 `/srv/app/data` 目錄中。

Issue #24309 提供了完整重現案例：使用者以 `--mount type=bind,source=/tmp/24309/dir,destination=/dir,ro=true` 掛載父層，再以 `--mount type=bind,source=/tmp/24309/dir.arm64,destination=/dir/arm64,ro=true` 掛載子層。當時 `/tmp/24309/dir/arm64` 不存在；容器執行後，主機上出現了 root 擁有的零位元組空檔案 `/tmp/24309/dir/arm64`。Luap99 回覆：

> "It is a requirement by the kernel that the target must exists when doing a mount so the oci runtime will create an empty file there so that in can mount it. Now because `/dir` itself is already a bind mount it will leak onto the host directory, there is no way to avoid this."[^issue-24309]

值得注意的是，#24309 的父層與子層掛載都設定了 `ro=true`，但 runtime 仍在主機來源目錄建立了空檔案；這表示不能只依賴父層的 `:ro` 來防止目標建立，唯讀掛載也不能保證子目錄不存在時啟動必然失敗。若主機來源所在檔案系統本身是唯讀的，建立掛載目標才會因 `EROFS` 之類的錯誤而失敗。因此，實務上應在主機上先建立子目錄，例如：

```bash
mkdir -p /srv/app/data/child
```

### 2.4 `:ro` 不是遞迴唯讀

Podman 的 `:ro` 只設定該次掛載的唯讀旗標，不會讓該掛載路徑底下所有子掛載或 submount 一律變成唯讀。Issue #24229 的重現結果顯示：以 `:ro` 掛載 `/tmp/mounts` 後，`/tmp/mounts` 本身是 `ro`，但 `/tmp/mounts/foo` 與 `/tmp/mounts/bar` 仍為 `rw`：

```text
1605 ... / /tmp/mounts ro,relatime - tmpfs tmpfs rw,inode64
1606 ... / /tmp/mounts/foo rw,relatime - tmpfs tmpfs rw,inode64
1607 ... / /tmp/mounts/bar rw,relatime - tmpfs tmpfs rw,inode64
```

Luap99 在該 issue 中表示，`:ro` 不套用到 child mounts 違反 POLA（Principle of Least Astonishment），若使用者設定 `ro`，通常希望容器無法修改該處內容[^issue-24229]。Linux 核心 5.12 以後提供 `mount_setattr()`，可實現遞迴唯讀 bind mount（`rro`）；crun 與 runc 已支援 `rro`，但 Podman 尚未把 `rro` 轉送給 runtime。此次檢索時該 issue 仍為開啟狀態，最後活動時間為 2025-03-21[^issue-24229]。

因此，若你的需求是「父層與子層都唯讀」，正確做法是：

```bash
podman run --rm \
  --volume /srv/app/data:/data:ro \
  --volume /srv/app/child:/data/child:ro \
  ...
```

只設定父層 `:ro` 而沒有在子層掛載上指定 `:ro`，子層會是讀寫的。

### 2.5 其他巢狀掛載注意事項

- **來源目錄的 submount**：若 `/srv/app/data` 本身是掛載點，或其下有其他核心掛載點，`--volume` 預設的 `bind` 不會把它們帶入容器，需要遞迴帶入時要使用 `rbind`；`--mount type=bind` 則預設遞迴，需要非遞迴時要指定 `bind-nonrecursive`。這與「唯讀遞迴」是不同層次的問題，且 `:ro` 仍不會遞迴套用到所有 submount[^podman-docs][^issue-24229]。
- **tmpfs 子掛載的 copy-up 行為**：若子層不是 bind mount 而是 tmpfs，Podman 預設會把父層內容複製到 tmpfs，因此父層內容仍可能可見；要讓 tmpfs 真正遮蔽父層子樹，需使用 `notmpcopyup`，例如 `--tmpfs /data/sub:notmpcopyup` 或 `--mount type=tmpfs,destination=/data/sub,notmpcopyup`[^issue-28684]。這不是本次 bind mount 問題的主軸，但若混合使用 tmpfs 需特別注意。
- **NFS 與 idmap 的限制**：在 NFS 上搭配 rootless uid mapping 做巢狀掛載時，可能因 NFS 不支援 user namespace 下的 `DAC_OVERRIDE` 而出現權限錯誤；維護者認為這是核心與 NFS 的限制，建議預先建立子目錄並確認權限[^issue-17129]。一般本機檔案系統不會遇到這個特定問題。

## 3. 建議配置與驗證方式

以下範例假設主機目錄 `/srv/app/data` 與 `/srv/app/child` 都存在，且 `/srv/app/data/child` 已事先建立：

```bash
mkdir -p /srv/app/data/child

podman run --rm \
  --volume /srv/app/data:/data:ro \
  --volume /srv/app/child:/data/child:ro \
  alpine:latest \
  sh -c 'ls -la /data /data/child; cat /proc/self/mountinfo | grep /data'
```

等價的 `--mount` 寫法如下：

```bash
podman run --rm \
  --mount type=bind,source=/srv/app/data,destination=/data,ro=true \
  --mount type=bind,source=/srv/app/child,destination=/data/child,ro=true \
  alpine:latest \
  sh -c 'cat /proc/self/mountinfo | grep /data'
```

驗證重點：

- `/proc/self/mountinfo` 應同時看到 `/data` 與 `/data/child` 兩個掛載點，且兩者的掛載選項都包含 `ro`。
- 測試寫入時，`touch /data/test` 與 `touch /data/child/test` 都應失敗。
- 若子層沒有指定 `:ro`，即使父層是 `:ro`，子層仍可能是 `rw`，因此不應只依賴父層的唯讀設定。

## 4. 結論

Podman 可以處理巢狀 volume / bind mount，也可以在父層掛載目錄的子路徑上再掛載另一個目錄並設為唯讀；但必須注意以下幾點：

- **技術上可行**：`--volume /host/a:/data --volume /host/b:/data/child:ro` 與 `--mount type=bind` 皆為 Podman 支援的重疊掛載配置，且 Podman 會自動排序，先掛載父層再掛載子層[^podman-docs][^discussion-18593][^sortmounts]。
- **唯讀要各自標示**：父層 `:ro` 不會遞迴保護子層；若子層要唯讀，必須在子層掛載上明確加 `:ro`[^issue-24229]。
- **先建立子目錄**：避免 OCI runtime 自動建立掛載目標而回寫主機來源目錄；即使父層標示 `:ro` 仍可能發生，因此應預先建立子目錄[^issue-24309]。
- **`rro` 尚未由 Podman 支援**：若需要「整棵子樹遞迴唯讀」，目前 Podman 仍未實作 `rro` 的轉送；issue #24229 仍為開啟狀態[^issue-24229]。
- **特殊檔案系統需另測**：NFS、rootless uid mapping、tmpfs 子掛載等情境有各自的限制與額外選項，不能直接套用一般本機 bind mount 的結論[^issue-17129][^issue-28684]。

## 來源批判

本報告的主要事實來自 Podman 官方手冊、Podman 原始碼，以及 GitHub 上由維護者回覆的 issue 與 discussion。官方手冊對「多個 `-v`」與「`rbind`」有明確說明，但未詳細描述巢狀掛載目標不存在時的行為；這部分由 issue #24309 的重現步驟與維護者 Luap99 的說明補足，該 issue 被關閉為 not planned，代表這是預期行為而非待修 bug。該 issue 的重現結果（父層與子層皆為 `ro=true` 時仍建立空檔案）比單純的機制推論更具參考性，因此本報告不採用「父層 `:ro` 必然因 `EROFS` 失敗」的假設[^issue-24309]。Issue #24229 是尚未實作的 feature request，不能把「支援 `rro`」當成現況[^issue-24229]。Issue #17129 的 NFS 權限問題屬特定環境限制，不代表一般巢狀掛載不受支援[^issue-17129]。

## 註腳

[^podman-docs]: Podman. (n.d.). *podman-run(1)*. Retrieved 2026-12-25, from https://docs.podman.io/en/latest/markdown/podman-run.1.html
[^podman-repo]: GitHub. (n.d.). *podman-container-tools/podman repository metadata* [Data set]. Retrieved 2026-12-25, from https://api.github.com/repos/containers/podman
[^sortmounts]: Holzinger, P. (2025-05-20). *libpod: fix mount order for '/' volume* (Commit 953e385) [Source code]. GitHub. https://github.com/containers/podman/commit/953e385bd2f0f2341aeb5b0ab372b8ecf2190780
[^discussion-18593]: *Anonymous volume inside a bind mount*. (n.d.). [Online forum post]. GitHub. Retrieved 2026-12-25, from https://github.com/containers/podman/discussions/18593
[^issue-24309]: srcshelton. (2024-10-17). *`podman run --mount` creates empty files on host filesystem* (Issue #24309) [Online forum post]. GitHub. https://github.com/containers/podman/issues/24309
[^issue-24229]: danishprakash. (2024-10-10). *Support recursive read-only bind mounts (kernel >= 5.12)* (Issue #24229) [Online forum post]. GitHub. https://github.com/containers/podman/issues/24229
[^issue-17129]: Toseban. (2023-01-16). *[Bug]: OCI Permission Denied when mapping uids and mounting nested NFS volumes* (Issue #17129) [Online forum post]. GitHub. https://github.com/containers/podman/issues/17129
[^issue-28684]: libohad-dev. (2026-05-11). *Cannot shadow volume subtree via a tmpfs mount* (Issue #28684) [Online forum post]. GitHub. https://github.com/containers/podman/issues/28684
