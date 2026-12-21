# K3s 與 Docker 是否能安裝在同一台機器？副作用與衝突分析

## 摘要

K3s 與 Docker Engine 可以安裝在同一台 Linux 主機上，K3s 官方安裝腳本不會因偵測到 Docker 而中止[^install-sh]。但是，K3s 預設使用內建的 containerd，而 Docker Engine 也使用自己的 containerd 作為後端，兩者同時運行會產生執行期與網路規則層面的衝突[^i13016]。K3s 核心維護者明確表示不支援這種「各自使用預設執行期並存」的配置，並建議二選一：把獨立 Docker 容器遷移到 K3s，或讓 K3s 以 `--docker` 模式改用 Docker 作為容器執行期[^i13016]。本報告整理可行做法、已知副作用、官方立場與建議配置。

---

## 1. 為什麼可以安裝，但仍有風險

### 1.1 安裝層面：不會互相阻擋

K3s 的安裝腳本以單一靜態執行檔部署，內含 containerd、runc、Flannel、CoreDNS、kubelet 等元件，不需要系統預先安裝 Docker[^k3s-readme]。官方 `install.sh` 原始碼中沒有偵測或拒絕既有 Docker 的邏輯[^install-sh]。Docker 官方安裝套件也不會檢查 K3s。因此在安裝階段，兩者可以同時存在。

### 1.2 執行期層面：兩套 containerd 並存

問題出在執行期。K3s 預設啟動自己的 containerd（Socket 位於 `/run/k3s/containerd/containerd.sock`），Docker 也啟動自己的 `dockerd` 與 containerd（Socket 位於 `/var/run/docker.sock`）[^i13016]。兩套執行期分別管理映像、快照與網路命名空間，並非官方測試與支援的組合[^i13016]。

```mermaid
flowchart TB
    subgraph Host["同一台 Linux 主機"]
        subgraph K3S["K3s 預設模式"]
            KUBELET["kubelet"]
            KCONTAINERD["K3s 內建 containerd<br/>/run/k3s/containerd/containerd.sock"]
            KUBELET --> KCONTAINERD
        end
        subgraph DOCKER["Docker Engine"]
            DOCKERD["dockerd"]
            DCONTAINERD["Docker 自有 containerd<br/>/var/run/docker.sock"]
            DOCKERD --> DCONTAINERD
        end
        IPT["iptables / nftables<br/>KUBE-*、FLANNEL-*、DOCKER-* 鏈"]
        KUBELET -.-> IPT
        DOCKERD -.-> IPT
    end
```

---

## 2. 主要副作用與衝突

### 2.1 主機既有 Docker 容器 DNS 失效

K3s 安裝後，原本正常的 Docker 容器可能無法解析外部網域名稱。GitHub Issue #13016 重現步驟為：乾淨主機先執行 `docker run busybox nslookup www.google.com` 成功，安裝 K3s 後同一指令逾時並回報 `connection timed out; no servers could be reached`；暫時的繞過方式是在容器加上 `--dns 8.8.8.8`[^i13016]。此問題與 K3s 寫入的 iptables 規則干擾 Docker NAT／DNS 流量有關，維護者將此配置視為不支援[^i13016]。

### 2.2 iptables／nftables 規則互相干擾

K3s 透過 Flannel 與 kube-router 操作 `KUBE-*`、`FLANNEL-*` 等鏈，Docker 則管理 `DOCKER-*`、`DOCKER-USER`、`DOCKER-ISOLATION-*` 等鏈[^i7203]。兩者共用同一組核心封包過濾規則時，常見副作用包括：

- **FORWARD 鏈順序問題**：kube-router 規則若附加在使用者或防火牆的 DROP 規則之後，容器流量會被丟棄；Issue #7203 記錄了使用預設拒絕原則的主機會出現容器網路中斷，並於 v1.26.4+k3s1 修復[^i7203]。
- **iptables 版本缺陷**：iptables 1.8.0–1.8.4 在 nftables 模式下可能累積重複規則，造成效能與穩定性下降；官方建議改用 legacy 模式或 `--prefer-bundled-bin` 使用 K3s 內建 iptables 1.8.8[^known-issues][^i3117]。
- **反向代理轉發異常**：社群討論 #11658 回報安裝 K3s 後 Caddy 無法轉發到其他容器、網域回應 404；維護者回覆一般不建議在同一主機管理多個容器執行期，因為它們會爭奪資源與 iptables 規則控制權，並建議改用第二台主機逐步遷移[^d11658]。

### 2.3 Cgroup driver 不一致

Docker 在 cgroup v1 主機預設使用 `cgroupfs`，在 cgroup v2 主機且有 systemd 時預設使用 `systemd`[^docker-cgroup]。若 K3s（kubelet）與 Docker 採用不同 cgroup driver，可能出現 cgroup 父層級錯誤，例如 `cgroup-parent for systemd cgroup should be a valid slice named as 'xxx.slice'`[^i797]。Issue #797 指出 K3s 後續已支援 systemd cgroup driver，但使用 Docker 時需要讓 kubelet 顯式設定相同的 cgroup driver[^i797]。

### 2.4 使用 `--docker` 模式的相容性風險

`--docker` 讓 K3s 透過內嵌的 `cri-dockerd` 呼叫 Docker Engine，而非使用 K3s 自帶 containerd[^k3s-advanced]。此選項在官方 CLI 文件中列為**實驗性選項**（experimental），而非已棄用選項[^k3s-cli]。歷史上曾發生相容性問題：Docker Engine 25.0.0 的 API v1.44 移除 `VirtualSize` 欄位，導致 K3s 內建 cri-dockerd 回報 `ImageInspectError`，所有 Pod 無法啟動，直到 v1.29.2+k3s1 才修復[^i9279]。

### 2.5 連接埠與網路範圍

K3s 節點會使用多個固定連接埠與網段；預設情況下與 Docker 的 `docker0` 網段（`172.17.0.0/16`）不重疊[^req]。但若自訂 `--cluster-cidr` 或 Docker 的 bridge 網段則可能衝突。

| 類型 | 預設值／連接埠 | 說明 |
| :--- | :--- | :--- |
| K3s Pod CIDR | `10.42.0.0/16` | 預設 Pod 網段[^req] |
| K3s Service CIDR | `10.43.0.0/16` | 預設 Service 網段[^req] |
| Docker `docker0` | `172.17.0.0/16` | 預設 bridge 網段[^req] |
| Flannel VXLAN | UDP 8472 | 僅 VXLAN 後端需要[^req] |
| K3s API Server | TCP 6443 | supervisor 與 Kubernetes API Server[^req] |
| Kubelet | TCP 10250 | metrics 與 API[^req] |
| etcd | TCP 2379–2380 | 僅內嵌 etcd 高可用需要[^req] |
| loopback 保留 | TCP 2381–2382、6444、10010、10248–10259 | 其他工作負載應避免佔用[^req] |

### 2.6 Docker Snap 與 firewalld

官方 Known Issues 明確指出：若計畫讓 K3s 使用 Docker 作為執行期，**不建議使用 Docker snap 套件**，因為已知會造成 K3s 執行問題，應改用作業系統原生套件管理系統安裝 Docker[^known-issues]。另外官方需求頁建議關閉 firewalld（`systemctl disable firewalld --now`）；若保留 firewalld，需為 `10.42.0.0/16` 與 `10.43.0.0/16` 加入特定規則，否則防火牆的 DROP 規則會與 K3s 及 Docker 的網路規則衝突[^req]。

```mermaid
flowchart TD
    A["同機安裝 K3s 與 Docker"] --> B{"K3s 是否使用 --docker？"}
    B -- "否（預設 containerd）" --> C["兩套 containerd 並存<br/>風險：高"]
    C --> C1["Docker DNS 失效"]
    C --> C2["iptables FORWARD 規則衝突"]
    C --> C3["cgroup driver 可能不一致"]
    B -- "是（cri-dockerd）" --> D["共用 Docker 執行期<br/>實驗性選項，風險：中"]
    D --> D1["Docker API 相容性風險"]
    D --> D2["cgroup driver 仍需對齊"]
    A --> E["建議做法"]
    E --> E1["A. 只保留 K3s（最佳實務）"]
    E --> E2["B. K3s --docker 搭配原生 Docker 套件"]
    E --> E3["C. 拆分成不同主機（最乾淨）"]
```

---

## 3. 建議做法

### 方案 A：只安裝 K3s，不保留 Docker（生產環境建議）

以 K3s 預設 containerd 執行所有容器[^k3s-advanced]。原本由 Docker 執行的獨立服務應遷移為 K3s Pod、Deployment 或其他工作負載。維護者將「把獨立 Docker 容器遷移到 K3s 並停止使用 Docker」列為首選方案之一[^i13016]。

### 方案 B：K3s 使用 `--docker`（必須保留主機 Docker 時）

依官方進階文件步驟[^k3s-advanced]：

1. 以原生套件管理系統安裝 Docker（避免 snap）[^known-issues]。
2. 使用 `--docker` 安裝 K3s：

```bash
curl -sfL https://get.k3s.io | sh -s - --docker
```

注意此選項為實驗性[^k3s-cli]，且需確保 Docker 與 kubelet 使用相同的 cgroup driver[^i797]，並留意 Docker API 版本與內嵌 cri-dockerd 的相容性歷史[^i9279]。

### 方案 C：分開不同主機（最乾淨）

如社群討論中維護者所建議，應避免在同一主機管理多個容器執行期；可建立第二台主機運行 K3s，逐步將服務遷移過去[^d11658]。

### 解除安裝的注意事項

若決定移除 K3s，官方 `k3s-uninstall.sh` 會停止系統服務並呼叫 `k3s-killall.sh`；後者會移除 `cni0`、`flannel.1` 等網路介面，並刪除含 `KUBE-`、`CNI-`、`flannel` 的 iptables／ip6tables 規則，但會保留其他不相關的 iptables 規則[^uninstall][^killall]。解除安裝腳本**不會移除 Docker**，也不會清除外部資料儲存或外部 PersistentVolume 資料[^uninstall]。換言之，移除 K3s 後 Docker 應可繼續運作，但仍建議確認殘留的網路規則與 Docker 服務狀態。

---

## 4. 官方立場與資料時效性說明

各來源之間存在一個值得注意的差異：K3s 官方文件將 Docker 描述為受支援的替代執行期，並提供完整的 `--docker` 安裝步驟，僅在 Known Issues 警告不要使用 Docker snap 以及特定 iptables 版本問題[^known-issues][^k3s-advanced]；但**官方文件中並未直接說明「預設 containerd 與 Docker 自有 containerd 會衝突」**。這項衝突說明主要來自維護者在 GitHub Issue #13016（2025-10-02）與 Discussion #11658（2025-01-27）的回覆[^i13016][^d11658]。

此外，K3s 官方文件屬於持續更新的動態文件，未標示固定版本日期，本報告以擷取日期 2026-12-21 記錄；`--docker` 的實驗性狀態與 cri-dockerd 行為可能隨版本變動，實作前應核對當時的官方文件與 K3s 發行資訊。K3s 儲存庫截至 2026-12-21 約有 34.8k 顆星，最新穩定版為 v1.37.4+k3s1（2026-12-16 發布），顯示專案活躍維護[^repo]。

---

## 結論

- **可以安裝在同一台機器**：K3s 安裝腳本不阻擋既有 Docker，且兩者預設網段不重疊[^install-sh][^req]。
- **但不建議以「K3s 預設 containerd + Docker 預設執行期」並存**：會產生雙 containerd、iptables 規則干擾、Docker DNS 失效與 cgroup driver 不一致等副作用[^i13016][^i7203][^i797]。
- **若必須共存**：選擇 `--docker` 讓 K3s 透過 cri-dockerd 共用 Docker 執行期，使用原生 Docker 套件、對齊 cgroup driver，並接受其為實驗性選項；或更乾淨地拆到不同主機[^k3s-advanced][^k3s-cli][^d11658]。

---

## 參考文獻

[^install-sh]: k3s-io. (n.d.). *install.sh* [Source code]. GitHub. Retrieved 2026-12-21, from https://github.com/k3s-io/k3s/blob/main/install.sh

[^k3s-readme]: k3s-io. (n.d.). *k3s: Lightweight Kubernetes* [Computer software]. GitHub. Retrieved 2026-12-21, from https://github.com/k3s-io/k3s

[^repo]: k3s-io. (2026-12-16). *Release v1.37.4+k3s1* [Computer software release]. GitHub. https://github.com/k3s-io/k3s/releases

[^k3s-advanced]: Rancher. (n.d.). *Advanced options*. K3s Documentation. Retrieved 2026-12-21, from https://docs.k3s.io/advanced

[^k3s-cli]: Rancher. (n.d.). *Server configuration*. K3s Documentation. Retrieved 2026-12-21, from https://docs.k3s.io/cli/server

[^known-issues]: Rancher. (n.d.). *Known issues*. K3s Documentation. Retrieved 2026-12-21, from https://docs.k3s.io/known-issues

[^req]: Rancher. (n.d.). *Requirements*. K3s Documentation. Retrieved 2026-12-21, from https://docs.k3s.io/installation/requirements

[^uninstall]: Rancher. (n.d.). *Uninstall K3s*. K3s Documentation. Retrieved 2026-12-21, from https://docs.k3s.io/installation/uninstall

[^killall]: Rancher. (n.d.). *K3s-killall.sh*. K3s Documentation. Retrieved 2026-12-21, from https://docs.k3s.io/upgrades/killall

[^docker-cgroup]: Docker. (n.d.). *Runtime metrics*. Docker Docs. Retrieved 2026-12-21, from https://docs.docker.com/engine/containers/runmetrics/

[^i13016]: cctv130. (2025-10-02). *iptables rules conflict* [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/13016

[^i7203]: K3s contributors. (2023-04). *Container networking broken on hosts with default-deny iptables* [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/7203

[^i3117]: K3s contributors. (2021-03). *High load / growing iptables rules* [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/3117

[^i797]: christian-schlichtherle. (2019-09-06). *Can't use Docker with CGroup driver systemd* [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/797

[^i9279]: jstewart612. (2024-01-19). *cri-dockerd incompatible with docker api v1.44+* [GitHub issue]. GitHub. https://github.com/k3s-io/k3s/issues/9279

[^d11658]: K3s contributors. (2025-01-27). *How to install K3s alongside existing docker* [GitHub discussion]. GitHub. https://github.com/k3s-io/k3s/discussions/11658
