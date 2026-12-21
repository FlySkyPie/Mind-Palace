# K3s 與 Docker 共存時以 dockerd 作為容器後端之副作用

## 摘要

K3s 預設內建 containerd 作為容器執行環境，但同時提供實驗性的 `--docker` 選項，讓 K3s 透過內嵌的 cri-dockerd 改用主機上的 Docker daemon（dockerd）作為 Pod 的容器後端。此模式讓 K3s Pod 與一般 Docker 容器共用同一個 Docker 引擎、映像儲存庫與 iptables 規則集，因而帶來多項可預期的副作用：Pod 會出現在 `docker ps` 中並可能被 `docker system prune` 誤刪、重啟 Docker daemon 會中斷所有 Pod、Docker 與 K3s 的 iptables/nftables 規則互相干擾、cgroup driver 必須一致，以及網路 CIDR 與連接埠可能衝突。官方文件將 `--docker` 列為實驗性選項，K3s 維護者也明確表示內建 containerd 與獨立 Docker 的 containerd 會互相衝突，建議改用 `--docker` 或將工作負載全面遷入 K3s。本報告整理上述副作用的成因、實際案例與緩解方式。

## 背景：K3s 的容器執行環境選項

K3s 預設包含並使用 containerd 作為容器執行環境[^k3s-advanced]。自 Kubernetes 1.24 起，kubelet 移除了 dockershim，不再直接與 dockerd 溝通[^k8s-runtimes][^k3s-advanced]。K3s 1.24 以上版本內含 cri-dockerd，可讓使用者繼續以 Docker 作為容器執行環境[^k3s-advanced]。使用方式為先在節點安裝 Docker，再以 `--docker` 選項安裝 K3s[^k3s-advanced]。

`--docker` 旗標的歷史如下：

- K3s 1.24.0 至 1.24.3 期間曾移除 `--docker`，要求使用者自行安裝 cri-dockerd[^k3s-pr-5916]。
- 由於社群回饋，K3s 於 PR #5916 恢復 `--docker`，改為啟用內嵌的 cri-dockerd[^k3s-pr-5916]。該 PR 於 2022-08-05 合併[^k3s-pr-5916]，v1.24.4+k3s1 版本說明亦記載恢復 `--docker` 旗標作為啟用內嵌 cri-dockerd 的捷徑[^k3s-release-1244]。
- 在目前最新的伺服器 CLI 文件中，`--docker` 仍列於「Experimental Options」，說明為「Use cri-dockerd instead of containerd」，CLI 說明則標註為 `(agent/runtime) (experimental)`[^k3s-cli-server]。
- 截至 2026-12-16 發布的最新 K3s 版本為 v1.37.4+k3s1[^k3s-latest-release]。

```mermaid
flowchart LR
    subgraph K3sDefault["K3s 預設模式"]
        K1[kubelet] --> C1[內嵌 containerd]
        C1 --> P1[Pod 容器]
    end
    subgraph K3sDocker["K3s --docker 模式"]
        K2[kubelet] --> CD[內嵌 cri-dockerd]
        CD --> D2[主機 dockerd]
        D2 --> P2[Pod 容器與一般 Docker 容器]
    end
```

## 主要副作用

### 1. Pod 與一般容器共用 Docker 命名空間

使用 `--docker` 時，K3s 的 Pod 容器由 dockerd 管理，因此會直接出現在 `docker ps` 輸出中，名稱帶有 `k8s_` 前綴，並包含 `rancher/pause` 基礎容器[^k3s-advanced]。這帶來以下風險：

- `docker system prune` 或 `docker container prune` 可能刪除已停止的 K3s Pod 容器，導致 Pod 異常。
- `k3s-killall.sh` 不會停止 Docker 容器，`k3s-uninstall.sh` 也不會移除 Docker 容器，解除安裝後容器可能持續殘留執行[^k3s-issue-1469]。K3s 維護者於該議題表示，使用外部容器執行環境（包含 `--docker`）時，使用者必須自行清理該環境中的 Pod[^k3s-issue-1469]。
- 映像儲存庫與一般 Docker 共用，`docker images` 會同時看到 K3s 與一般容器的映像，映像清理與名稱碰撞的影響範圍擴大。

### 2. Docker daemon 重啟會中斷 K3s

cri-dockerd 透過 Docker socket 與 dockerd 溝通，dockerd 停止或重啟時，所有由 K3s 管理的 Pod 容器也會隨之中斷。因此 Docker 必須先於 K3s 啟動。K3s 曾因未等待 cri-dockerd socket 就緒而發生 agent 崩潰重啟的競爭條件（issue #6811，2023-01-23 提出，已修復）[^k3s-issue-6811]。

### 3. iptables／nftables 規則互相干擾

K3s（kube-proxy、kube-router、flannel）與 Docker 都會寫入主機的 iptables 規則。Docker 在 `FORWARD` 鏈加入跳轉至 `DOCKER-USER`、`DOCKER-FORWARD` 等鏈的規則，且附加到 `FORWARD` 的自訂規則會排在 Docker 規則之後[^docker-firewalls]。兩者共存時曾出現以下問題：

- 在預設拒絕轉送的防火牆環境中，K3s v1.26.3 的 kube-router 將 ACCEPT 規則附加在 `FORWARD` 鏈尾端，排在 Docker 與使用者 DROP 規則之後，造成 Pod 網路完全中斷（issue #7203，2023-04-03 提出，v1.26.4 修復）[^k3s-issue-7203]。
- 安裝 K3s 後，主機上的 Docker 容器可能失去 DNS 解析能力，表現為 `nslookup` 逾時（issue #13016，2025-10-02 提出）[^k3s-issue-13016]。K3s 維護者在該議題指出，K3s 內附的 containerd 與 Docker 背後的 containerd 是兩份獨立實例，會互相衝突並造成問題，建議不要同時以 containerd 模式執行 K3s 與獨立 Docker，或改用 `--docker`[^k3s-issue-13016]。
- 重啟 Docker daemon 會重建其 iptables 鏈，可能暫時打亂 kube-proxy 與 kube-router 的規則順序，造成短暫網路中斷[^k3s-issue-7203]。
- K3s 直接呼叫主機的 iptables 指令；若主機 iptables 版本有已知缺陷（例如 1.6.1 以前或 1.8.0 至 1.8.4），可能出現重複規則累積、系統負載升高或 Pod 崩潰（issue #3117、#10882）[^k3s-known-issues][^k3s-issue-3117][^k3s-issue-10882]。官方建議以 `--prefer-bundled-bin` 使用 K3s 內附的 iptables v1.8.8[^k3s-known-issues]；但須注意此選項本身也被列為實驗性選項[^k3s-cli-server]。

### 4. cgroup driver 必須一致

當 systemd 作為 init 系統、而 kubelet 與容器執行環境使用 cgroupfs 時，系統會同時有兩個 cgroup 管理器，在資源壓力下可能變得不穩定[^k8s-runtimes]。在 K3s 的 `--docker` 模式下，cri-dockerd 啟動時會設定 cgroup driver 為 systemd（日誌顯示 `Setting cgroupDriver systemd`）[^k3s-issue-12700]。Docker daemon 端也應採用 systemd driver（例如於 `daemon.json` 設定 `native.cgroupdriver=systemd`），避免與 kubelet 不一致。早期 CentOS 7.8 曾出現以 `--docker` 啟動失敗的相容性問題（issue #2548，2020-11-18 提出，已修復）[^k3s-issue-2548]。

### 5. 網路 CIDR 重量與連接埠衝突

K3s 預設 Pod CIDR 為 `10.42.0.0/16`、Service CIDR 為 `10.43.0.0/16`，Docker 預設 `docker0` 橋接為 `172.17.0.0/16`，預設情況下不重疊。但以下情況會出問題：

- 若主機區域網路使用 `10.42.x.x` 或 `10.43.x.x`，可能與 K3s CIDR 衝突；早期 issue #179 即記載主機路由表被 flannel 路由污染、主機網路全面中斷的案例（2019-03-07 提出，已關閉）[^k3s-issue-179]。
- 自訂 Docker 網路子網時，應避免與 `--cluster-cidr`、`--service-cidr` 及 flannel 子網重疊。
- 連接埠方面，K3s 使用 TCP 6443（API Server）、TCP 10250（kubelet）、UDP 8472（Flannel VXLAN）、NodePort 範圍 30000 至 32767，以及預設 Traefik 的 80 與 443 埠[^k3s-requirements]。使用 host 網路的 Docker 容器或已發布的連接埠若佔用這些埠，會造成啟動失敗或服務衝突。K3s 元件亦使用多個僅監聽 loopback 的埠（例如 10248、10249、10256、10010 等），官方提醒避免其他工作負載使用[^k3s-requirements]。

### 6. 效能與維運成本

`--docker` 模式多了一層 cri-dockerd 轉接層，Pod 容器經由 dockerd 建立，映像拉取與容器生命週期由 Docker 處理，與 containerd 的原生 CRI 路徑不同。Docker daemon 也會佔用額外記憶體與 CPU。本次研究未找到官方針對兩者效能差異的量化基準測試，因此僅能定性描述為「較 containerd 多一層轉接與 Docker daemon 額外開銷」，不宜引用具體數字。

### 7. 實驗性支援與生態維護風險

- `--docker` 在 K3s CLI 文件中列為實驗性選項[^k3s-cli-server]，官方進階文件雖未在該段落標註實驗性，但預設仍為 containerd[^k3s-advanced]。
- Kubernetes 上游已於 1.24 移除 dockershim[^k8s-runtimes]，Docker 作為 Kubernetes 執行環境目前依賴 cri-dockerd 轉接層。cri-dockerd 為 Mirantis 維護的開源專案，GitHub 約 1,380 顆星，最新版本 v0.4.11 發布於 2026-11-18[^cri-dockerd-repo][^cri-dockerd-release]；相較之下 K3s 約 34,758 顆星[^k3s-repo]、moby/moby 約 72,432 顆星[^moby-repo]。
- 單純以 `--docker` 搭配 `--container-runtime-endpoint` 曾導致 cri-dockerd 崩潰（issue #12700，2025-08-01 提出，已修復）[^k3s-issue-12700]，顯示此路徑的邊界情境仍在持續修補。
- 官方已知問題指出，若計畫以 Docker 作為 K3s 的容器執行環境，不建議使用 Docker snap 套件，應以作業系統原生套件管理員安裝 Docker[^k3s-known-issues]。
- K3s 升級時安裝腳本會先清除 `KUBE-` 與 flannel 相關 iptables 規則再重啟，造成服務流量短暫中斷（issue #15040，2026-11-23 提出）[^k3s-issue-15040]；此為 K3s 升級的通用行為，Docker 共存時影響範圍更大。

```mermaid
flowchart TD
    A[同機安裝 K3s 與 Docker] --> B{K3s 執行環境}
    B -->|預設 containerd| C[兩份 containerd 並存]
    C --> C1[維護者稱會互相衝突]
    C --> C2[K3s 修改 iptables 導致 Docker 容器 DNS 失效]
    B -->|--docker / cri-dockerd| D[共用 dockerd]
    D --> D1[Pod 出現在 docker ps]
    D --> D2[docker prune 可能刪除 Pod 容器]
    D --> D3[Docker daemon 重啟中斷 Pod]
    D --> D4[Docker 與 K3s iptables 規則互相干擾]
    D --> D5[cgroup driver 需一致為 systemd]
    D --> D6[CIDR 與連接埠需避免重疊]
```

## 建議與替代方案

若必須在同一台機器上同時使用 K3s 與 Docker：

1. 選擇 `--docker` 模式而非預設 containerd，避免兩份 containerd 並存的衝突[^k3s-issue-13016]。
2. 確保 Docker 先於 K3s 啟動，並避免在 K3s 運行期間重啟 Docker。
3. 避免使用 `docker system prune` 等全域清理指令；如需清理，明確排除 `k8s_` 前綴容器與相關映像。
4. 統一 cgroup driver 為 systemd[^k8s-runtimes][^k3s-issue-12700]。
5. 規劃不重疊的子網與連接埠，並使用 K3s 內附的 iptables（`--prefer-bundled-bin`）[^k3s-known-issues]。
6. 使用原生套件安裝 Docker，避免 Docker snap[^k3s-known-issues]。
7. 若保留 firewalld 或 ufw，需開放 6443/tcp 並信任 Pod 與 Service CIDR；官方的建議是關閉它們[^k3s-requirements]。

替代方案方面，K3s 維護者建議的兩條路徑是：將所有容器工作負載遷入 K3s 並停止使用獨立 Docker，或讓 K3s 以 `--docker` 使用 dockerd[^k3s-issue-13016]。若只是需要建置映像，可考慮將 Docker 放在獨立主機或虛擬機，或改用不需與 K3s 共用 daemon 的建置工具。

## 來源批判與限制

- 官方文件（K3s、Kubernetes、Docker）屬第一手權威來源；`docs.k3s.io` 與 Docker 文件頁面未標示固定更新日期，屬持續變動的活文件，因此引用時加上擷取日期。Kubernetes 容器執行環境頁面標示最後修改時間為 2026-11-17[^k8s-runtimes]。
- GitHub 議題（#179、#1469、#2548、#3117、#6811、#7203、#10882、#12700、#13016、#15040）多為個別使用者的問題回報，具情境特定性，且部分已修復或關閉，不能直接視為現行版本的普遍缺陷；但維護者回覆（如 #13016、#1469）提供了官方立場的佐證。
- cri-dockerd 的星數（約 1,380）遠低於 K3s 與 Docker，但在 Kubernetes 移除 dockershim 後，它仍是 Docker 作為 Kubernetes 執行環境的主要橋接方案，屬利基但必要的專案。
- 本報告未找到官方或可信第三方針對 `--docker` 與 containerd 的效能量化比較，相關敘述僅為架構層面的定性推論。
- 部分網路問題（CIDR 重疊、防火牆政策）並非 `--docker` 模式獨有，任何同機運行的容器網路與 K3s CNI 共存時都可能發生。

## 參考文獻

[^k3s-advanced]: K3s. (n.d.). *Advanced options*. Retrieved 2026-12-21, from https://docs.k3s.io/advanced
[^k8s-runtimes]: Kubernetes. (2026-11-17). *Container runtimes*. https://kubernetes.io/docs/setup/production-environment/container-runtimes/
[^k3s-cli-server]: K3s. (n.d.). *k3s server*. Retrieved 2026-12-21, from https://docs.k3s.io/cli/server
[^k3s-known-issues]: K3s. (n.d.). *Known issues*. Retrieved 2026-12-21, from https://docs.k3s.io/known-issues
[^k3s-requirements]: K3s. (n.d.). *Requirements*. Retrieved 2026-12-21, from https://docs.k3s.io/installation/requirements
[^docker-firewalls]: Docker. (n.d.). *Packet filtering and firewalls*. Retrieved 2026-12-21, from https://docs.docker.com/engine/network/packet-filtering-firewalls/
[^k3s-pr-5916]: brandond. (2022-08-05). *Restore `--docker` flag backed by embedded cri-dockerd* (Pull request #5916) [GitHub pull request]. GitHub. https://github.com/k3s-io/k3s/pull/5916
[^k3s-release-1244]: k3s-io. (2022-08-25). *v1.24.4+k3s1* [GitHub release]. GitHub. https://github.com/k3s-io/k3s/releases/tag/v1.24.4%2Bk3s1
[^k3s-latest-release]: k3s-io. (2026-12-16). *v1.37.4+k3s1* [GitHub release]. GitHub. https://github.com/k3s-io/k3s/releases/tag/v1.37.4%2Bk3s1
[^k3s-issue-1469]: Lohann. (2020-02-29). *Clear k3s docker containers after stop/uninstall* (Issue #1469) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/1469
[^k3s-issue-6811]: dereknola. (2023-01-23). *K3s crashes because it doesn't wait for CRI-dockerd to be ready* (Issue #6811) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/6811
[^k3s-issue-7203]: mgabeler-lee-6rs. (2023-04-03). *Container networking is broken on hosts with default-deny iptables rules after upgrading to v1.26.3* (Issue #7203) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/7203
[^k3s-issue-13016]: cctv130. (2025-10-02). *iptables rules conflict* (Issue #13016) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/13016
[^k3s-issue-10882]: shakibamoshiri. (2024-09-12). *k3s server kube-system CrashLoopBackOff after installing nftables v1.1.0* (Issue #10882) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/10882
[^k3s-issue-12700]: heitorPB. (2025-08-01). *Can't use cri-dockerd (`--docker`) with `--container-runtime-endpoint`* (Issue #12700) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/12700
[^k3s-issue-2548]: kingsd041. (2020-11-18). *Cannot start K3s with docker container runtime on centos7.8* (Issue #2548) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/2548
[^k3s-issue-179]: charlieye-dev. (2019-03-07). *Network break down on host after cni0 or veth up* (Issue #179) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/179
[^k3s-issue-15040]: ethan3011. (2026-11-23). *install.sh clears KUBE- and flannel iptables rules before restarting k3s, so Service and LoadBalancer traffic through the node fails for 10-25 s on every upgrade* (Issue #15040) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/15040
[^k3s-issue-3117]: wursterje. (2021-03-25). *High load due to ksoftirqd, growing iptables rules* (Issue #3117) [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/3117
[^cri-dockerd-repo]: Mirantis. (n.d.). *cri-dockerd* [Computer software]. GitHub. Retrieved 2026-12-21, from https://github.com/Mirantis/cri-dockerd
[^cri-dockerd-release]: Mirantis. (2026-11-18). *v0.4.11* [GitHub release]. GitHub. https://github.com/Mirantis/cri-dockerd/releases/tag/v0.4.11
[^k3s-repo]: k3s-io. (n.d.). *k3s* [Computer software]. GitHub. Retrieved 2026-12-21, from https://github.com/k3s-io/k3s
[^moby-repo]: Moby. (n.d.). *moby* [Computer software]. GitHub. Retrieved 2026-12-21, from https://github.com/moby/moby
