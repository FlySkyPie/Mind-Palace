# 自助註冊入口頁自動開資源：以 Docker 或 Kubernetes 為後端的 FOSS 方案調查

## 摘要（TL;DR）

本報告研究一個具體需求：**做一個入口頁（entry page），讓使用者自行註冊，系統在使用者註冊後自動在 Docker 或 Kubernetes 上建立資源**（例如一個命名空間、一個容器、一個資料庫，或一整套應用實例）。

核心結論：

1. **這類系統在業界有成熟的名字與模式**，稱為 **self-service portal / internal developer platform（IDP）** 或 **cloud development environment（CDE）平台**。其共通架構是：**入口頁（表單／註冊）→ 控制平面（認證、配額、生命週期）→ 佈建器（Spawner／Operator／Terraform）→ Docker 或 K8s API**。
2. **有兩條互補路線**：
   - **(A) 現成平台**：直接部署就能拿到「註冊 → 自動開容器」的完整體驗，代表是 **Coder（AGPL-3.0）**、**Eclipse Che（EPL-2.0）**、**JupyterHub（BSD-3-Clause）**。這條路線最省事，但開出來的通常是「開發環境」而非任意應用。
   - **(B) 入口框架 + 佈建引擎**：用 **Backstage Scaffolder** 做使用者表單，接 **Crossplane / Kratix / ArgoCD ApplicationSets** 做實際佈建。彈性最大、最像「通用自助開資源」，但整合工作要自己做。
3. **直接呼叫 API 自建**是最貼合「任意應用」的做法：**Docker Engine API**（`docker-py` / `dockerode`）或 **Kubernetes client**（`client-go` / `python-kubernetes`），在註冊流程中建立命名空間、ServiceAccount、RBAC、ResourceQuota、容器與網路。這條路線控制力最高，但**安全責任完全自負**。
4. **最重要的安全警告**：**Docker 與 Kubernetes 的預設隔離都不是安全邊界**。單靠「一個使用者一個命名空間」或「一個使用者一個容器」不足以對抗惡意租戶；必須疊加 **Pod Security Standards（restricted）、NetworkPolicy、ResourceQuota**，或在需要強隔離時改用 **vcluster / Kata Containers / gVisor / Firecracker** 等技術。
5. **須排除的清單**：**Daytona** 與 **Hocus** 均已封存；**Gitpod** 已更名 Ona、開源版不再建議使用；**DevPod / Devbox / Flox** 是純客戶端 CLI，**沒有** web 註冊頁；**code-server / OpenVSCode Server** 是單使用者伺服器，**不是**多租戶平台；**Humanitec / Port / OpsLevel / Cortex / Kasm 核心 / DevZero** 為商業或閉源。

---

## 一、先把需求拆成三段式架構

任何「註冊後自動開資源」的系統，都可拆成三個階段。理解這三段，就能判斷任何工具落在哪一層。

```mermaid
flowchart LR
    U[使用者瀏覽器] -->|1. 註冊 / 填表| P[入口頁 Portal]
    P -->|2. 驗證身分與配額| C[控制平面 Control Plane]
    C -->|3. 觸發佈建| PR[佈建器 Spawner / Operator / Terraform]
    PR -->|4. API 呼叫| K[Docker Engine API 或 Kubernetes API]
    K --> R[命名空間 / 容器 / DB / 網路 / 儲存]
    R -->|5. 回傳存取位址| U
```

| 階段 | 職責 | FOSS 選項 |
|---|---|---|
| **1. 入口頁** | 註冊、登入、填寫申請表單 | Backstage Scaffolder、Cyclops，或自建（Django／Next.js） |
| **2. 控制平面** | 認證、授權、配額、生命週期、稽核 | Coder、Eclipse Che、JupyterHub；或自建 + IdP |
| **3. 佈建器** | 把「請求」翻譯成 Docker／K8s 資源 | Crossplane、Kratix、KubeVela、ArgoCD ApplicationSets、各語言的 Docker／K8s client |

**判斷原則**：多數「看起來像答案」的專案其實只覆蓋其中一層。例如 Crossplane 是很棒的佈建引擎，卻**沒有**使用者入口頁[^crossplane]；反過來，Port 有很好的入口頁，但核心是**閉源 SaaS**[^port]。

---

## 二、路線 A：現成的「註冊即開環境」平台

這一類平台本身就含「web 登入 + 自動開容器／Pod」，**部署即可用**，是需求最直接的對應。缺點是開出來的通常是「開發環境」樣板，未必是你想要的任意應用。

| 平台 | 授權 | GitHub 星數 | 有 web 自助註冊並自動開資源？ | 隔離單位 | 狀態 |
|---|---|---|---|---|---|
| **Coder** | AGPL-3.0（核心） | 約 17,500[^coder] | ✅ 是（自架、使用者登入後以 Terraform 樣板佈建） | K8s Pod／Docker 容器／VM | 活躍 |
| **Eclipse Che** | EPL-2.0 | 約 7,200[^che] | ✅ 是（自架、以 Devfile 佈建工作區） | K8s Pod | 活躍 |
| **JupyterHub** | BSD-3-Clause | 約 8,400[^jupyterhub] | ✅ 是（KubeSpawner／DockerSpawner 每使用者一資源） | K8s Pod／Docker 容器／本機行程 | 活躍 |
| **BinderHub** | BSD-3-Clause | 約 2,700[^binderhub] | ✅ 是（輸入 Git 網址後即時建置並啟動） | K8s Pod | 活躍 |
| **Sealos** | **自訂授權（非 OSI 開源）** | 約 18,400[^sealos] | ✅ 是（桌面＋雲，自動部署到 K8s） | K8s Pod／命名空間 | 活躍 |
| **Rainbond** | **自訂授權（基於 Apache 2.0 加註）** | 約 6,300[^rainbond] | ✅ 是（web console，自動佈建到 K8s） | K8s Pod | 活躍 |
| **Open OnDemand** | MIT | 約 543[^ood] | ✅ 是（web 入口，啟動 HPC 工作） | HPC 排程工作（非容器） | 活躍 |
| **Kasm Workspaces** | **核心為專有**（KasmVNC 為 GPL-2.0） | 核心未公開[^kasm] | ✅ 是（每使用者一容器並以瀏覽器串流） | Docker 容器 | 活躍 |
| **Okteto** | Apache-2.0（僅 CLI）；平台為專有 | 約 3,600[^okteto] | ⚠️ 僅完整平台有；開源 CLI **無**入口頁 | K8s Pod | 活躍 |
| **Gitpod（現名 Ona）** | AGPL-3.0 | 約 13,800[^gitpod] | ⚠️ 曾是，但**開源版已不再建議使用** | Docker／K8s Pod | ⚠️ 已棄用 |
| **Daytona** | 曾為開源 | 約 71,200[^daytona] | ⛔ **已封存**（2026-06 移至私有碼庫） | OCI 沙箱 | 🔴 封存 |
| **Hocus** | MIT | 約 3,200[^hocus] | ⛔ **已封存**（2024-09） | Firecracker 微 VM | 🔴 封存 |

**判讀重點**：

- **Coder 是此類最成熟的自架選擇**：使用者以 web UI 登入後，平台依 **Terraform 樣板**佈建工作區，樣板即為 HCL，可定義命名空間、Pod、VM、映像檔與資源限制[^coder]。
- **Eclipse Che** 是 Kubernetes 原生、由 Eclipse 基金會治理的企業級選擇，以 **Devfile** 描述環境，以 `DevWorkspace` 自訂資源驅動佈建[^che]。
- **JupyterHub** 的價值在於其**可插拔的 Spawner 抽象**：`KubeSpawner` 每使用者開一個 Pod，`DockerSpawner` 每使用者開一個容器；這個抽象與「被啟動的是什麼」解耦，因此常被借用作通用樣板[^jupyterhub]。
- **Sealos 與 Rainbond** 雖然功能完整，但**採自訂授權、非 OSI 認可之開源授權**（Sealos 的授權明文限制「對第三方提供雲端服務」），採用前務必確認法遵[^sealos][^rainbond]。

---

## 三、路線 B：入口框架（表單）+ 佈建引擎（開資源）

若你要的是「**通用**自助開資源」而非固定樣板的開發環境，業界標準做法是**把入口頁與佈建引擎分開**，各自選最強的工具。

### 3-1. 入口層（使用者表單）

| 專案 | 授權 | 星數 | 是否為使用者入口 | 備註 |
|---|---|---|---|---|
| **Backstage（Software Templates / Scaffolder）** | Apache-2.0 | 約 35,000[^backstage] | ✅ 是（表單式腳手架，填表→執行後端動作） | CNCF 專案；**開發者入口的事實標準** |
| **Cyclops** | Apache-2.0 | 約 3,300[^cyclops] | ✅ 是（由 Helm chart 產生表單的 web UI） | 「表單→開 K8s 資源」最直接的現成品 |

**Backstage Scaffolder** 是這一層的核心：它提供 web 表單，送出後執行一連串「動作（actions）」，這些動作可以呼叫 API、套用 Terraform、或建立 K8s 資源，因此能接上任何佈建引擎[^backstage]。**Cyclops** 則更輕量：以 Helm chart 為模板自動生成表單，使用者填完即部署，不必自行拼裝[^cyclops]。

### 3-2. 佈建層（把請求變成資源）

| 專案 | 授權 | 星數 | 型態 | 適用 |
|---|---|---|---|---|
| **Crossplane** | Apache-2.0 | 約 12,300[^crossplane] | 控制平面框架（XRD／Composition／Claim） | 以 K8s 自訂資源宣告雲端與叢集資源；CNCF 專案 |
| **ArgoCD ApplicationSets** | Apache-2.0 | 約 24,700[^argocd] | GitOps 應用產生器 | 由 Git 或清單產生 Application 並部署 |
| **Kratix** | Apache-2.0 | 約 796[^kratix] | 平台框架（Promise） | 以 Promise 定義平台能力；無 UI |
| **KubeVela** | Apache-2.0 | 約 7,900[^kubevela] | 應用交付平台（OAM） | 內建工作流程引擎（建命名空間→部署→設 ingress） |
| **Kubefirst** | MIT | 約 2,100[^kubefirst] | 平台啟動器（CLI） | 一次裝好 ArgoCD／Crossplane／Vault 等；非入口頁 |
| **Digger** | MIT | 約 5,100[^digger] | IaC 於 CI 內執行 | 以 PR 觸發 Terraform；非入口頁 |

**最推薦的組合**：

- **Backstage + Crossplane**：Backstage 出表單，Crossplane 以 `Composition` 一次建立命名空間、RBAC、Deployment、PVC、Service、Ingress。權限由平台團隊以 Composition 控制，使用者只建立 `Claim`，治理性最佳[^backstage][^crossplane]。
- **Backstage + ArgoCD ApplicationSets**：表單提交後寫入 Git，ApplicationSet 偵測變更並部署，屬 GitOps 原生路線[^argocd]。

### 3-3. 商業（閉源）對照組

這些產品功能最完整，但**核心閉源、不可自架**，僅供對照：**Humanitec**（平台編排器，開源的僅 Score 與 CLI）[^humanitec]、**Port**（開發者入口 SaaS，開源的僅 Ocean 整合框架）[^port]、**OpsLevel** 與 **Cortex**（偏服務目錄與成熟度評分，非主要佈建引擎）[^opslevel][^cortex]、**Roadie**（代管式 Backstage SaaS）[^roadie]。

---

## 四、路線 C：自建入口頁並直接呼叫 Docker / Kubernetes API

若「任意應用」是硬需求，最直接的做法是自己寫入口頁，在註冊流程中呼叫 API。以下是被業界廣泛使用的機制。

### 4-1. Docker Engine API

| 語言 | 函式庫 | 授權 | 星數 |
|---|---|---|---|
| Python | **docker-py** | Apache-2.0 | 約 7,200[^dockerpy] |
| Node.js | **dockerode** | Apache-2.0 | 約 5,000[^dockerode] |

兩者皆封裝完整的 Docker Engine API，可於註冊時建立網路、磁碟區與容器：

```python
import docker, secrets
client = docker.from_env()

uid = "user-123"
net = client.networks.create(f"{uid}-net", driver="bridge")
vol = client.volumes.create(name=f"{uid}-data")
client.containers.run(
    image="app:latest", detach=True, name=f"{uid}-app",
    network=net.name,
    volumes={vol.name: {"bind": "/data", "mode": "rw"}},
    environment={"TENANT_ID": uid},
    ports={"80/tcp": secrets.randbelow(50000) + 10000},
    mem_limit="1g", pids_limit=256,
    security_opt=["no-new-privileges"],
    cap_drop=["ALL"],
)
```

Node.js（dockerode）的對應寫法為 `createNetwork`、`createVolume`、`createContainer` 搭配 `HostConfig`（`NetworkMode`、`Binds`、`PortBindings`）[^dockerode]。

### 4-2. Kubernetes client（每使用者一命名空間）

| 語言 | 函式庫 | 授權 | 星數 |
|---|---|---|---|
| Go | **client-go** | Apache-2.0 | 約 9,900[^clientgo] |
| Python | **kubernetes-client/python** | Apache-2.0 | 約 7,700[^k8spy] |
| Java | **fabric8** | Apache-2.0 | 約 2,000[^fabric8] |

標準的自助註冊佈建流程如下（以 Python 為例）：

```python
from kubernetes import client, config
config.load_in_cluster()
core, rbac = client.CoreV1Api(), client.RbacAuthorizationV1Api()
ns = f"user-{user_id}"

core.create_namespace(client.V1Namespace(
    metadata=client.V1ObjectMeta(name=ns)))
core.create_namespaced_service_account(ns, client.V1ServiceAccount(
    metadata=client.V1ObjectMeta(name="user-sa", namespace=ns)))
rbac.create_namespaced_role(ns, client.V1Role(
    metadata=client.V1ObjectMeta(name="user-role", namespace=ns),
    rules=[client.V1PolicyRule(
        api_groups=[""], resources=["pods", "services", "configmaps"],
        verbs=["get", "list", "create", "update", "delete"])]))
rbac.create_namespaced_role_binding(ns, client.V1RoleBinding(
    metadata=client.V1ObjectMeta(name="user-binding", namespace=ns),
    subjects=[client.V1Subject(kind="ServiceAccount", name="user-sa", namespace=ns)],
    role_ref=client.V1RoleRef(api_group="rbac.authorization.k8s.io",
                              kind="Role", name="user-role")))
token = core.create_namespaced_service_account_token(ns, "user-sa")
```

**關鍵**：Kubernetes 自 1.24 起不再自動產生長期 token，需以 **TokenRequest API** 取得具時效的 token，這對自助註冊情境反而更安全[^k8spy]。

### 4-3. 其他佈建機制

| 機制 | 專案 | 授權 | 特點 |
|---|---|---|---|
| **Operator／CRD 模式** | **DevWorkspace Operator** | Apache-2.0[^devworkspace] | 監看 `DevWorkspace` 自訂資源後開 Pod；Eclipse Che 的底層引擎 |
| **KubeVela** | Apache-2.0[^kubevela] | 以 CUE 樣板與工作流程定義「建命名空間→部署→設 ingress」 |
| **Nomad** | **BUSL-1.1（非開源）** | 17,100 星[^nomad] | 以 Job 定義每使用者資源；**已非 OSI 開源**，採用前留意 |
| **Podman REST API** | Apache-2.0 | 33,400 星[^podman] | **Rootless** 容器，天然使用者命名空間隔離 |
| **Quadlet** | GPL-2.0（已併入 Podman） | — | 以 `.container` 檔案描述容器，交由 systemd 管理[^quadlet] |
| **工作流程編排** | **Hatchet** | MIT | 8,400 星[^hatchet] | 用來編排「註冊事件→開資源→寄信」的非同步流程 |

**特別提醒**：**Nomad 自改採 BUSL-1.1 後已非 OSI 認可之開源授權**[^nomad]；若需求嚴格限定 FOSS，應以 Podman／Quadlet 或 Kubernetes 路線為主。

---

## 五、安全：這是最容易被低估的部分

**核心警告：Docker 與 Kubernetes 的預設隔離「不是」安全邊界。** 若租戶彼此不可信任，只做「一個使用者一個命名空間」或「一個使用者一個容器」並不足夠。

### 5-1. Docker 路線的風險與對策

| 風險 | 對策 |
|---|---|
| 特權容器可逃逸 | **絕不使用 `--privileged`**；加上 `--security-opt no-new-privileges`、`--cap-drop=ALL` |
| 共享宿主核心 | 需強隔離時改用 **Kata Containers**、**gVisor** 或 **Firecracker** |
| Docker socket 等同 root | 不要直接暴露 socket；以具驗證的 API 代理轉發 |
| 資源耗盡 | 一律設定 `mem_limit`、`cpu_quota`、`pids_limit` |
| 網路橫向移動 | 每使用者一條獨立 bridge 網路，**不接宿主網路**[^dockerpy][^dockerode] |

### 5-2. Kubernetes 路線的風險與對策

| 風險 | 對策 |
|---|---|
| 命名空間非安全邊界（可攻擊 API server、劫持 DNS） | 需強隔離時使用 **vcluster**（每租戶一個虛擬 API server） |
| 特權 Pod | 強制 **Pod Security Standards**：命名空間標註 `pod-security.kubernetes.io/enforce=restricted` |
| 跨命名空間流量 | 每租戶套用 **NetworkPolicy**，預設拒絕所有進出流量 |
| 資源耗盡（DoS） | 每命名空間設定 **ResourceQuota** 與 **LimitRange** |
| 權限過大 | Role 僅授權所需資源；**絕不給** `cluster-admin` 或存取 `nodes`、`persistentvolumes` 等叢集級資源 |
| 長期憑證外洩 | 以 OIDC 聯邦或 TokenRequest API 取代靜態 token[^k8spy][^vcluster] |

### 5-3. 隔離技術選型

| 技術 | 授權 | 星數 | 隔離層級 |
|---|---|---|---|
| **vcluster** | Apache-2.0 | 約 11,400[^vcluster] | 每租戶獨立虛擬 Kubernetes API server |
| **Kata Containers** | Apache-2.0 | 約 9,200[^kata] | 每容器一輕量 VM（獨立核心） |
| **gVisor** | Apache-2.0 | 約 20,200[^gvisor] | 使用者空間應用程式核心（沙箱） |
| **Firecracker** | Apache-2.0 | 約 38,300[^firecracker] | KVM 微 VM（AWS Lambda／Fargate 底層） |
| **Sysbox** | Apache-2.0 | 約 4,000[^sysbox] | 使用者命名空間虛擬化；⚠️ 已被 Docker 收購，社群版僅盡力維護 |
| **KubeVirt** | Apache-2.0 | 約 7,300[^kubevirt] | 在 K8s 上執行 KVM 虛擬機 |

**選擇原則**：容器共享核心 → 適合**可信任**租戶；需要對抗**惡意**租戶 → 選 Kata／gVisor／Firecracker，或 vcluster 做 API 層隔離。

---

## 六、參考架構

```mermaid
flowchart TD
    U[使用者] -->|註冊 / 登入 / 填表| BE[入口頁<br/>Backstage Scaffolder 或自建]
    BE -->|驗證身分| IDP[身分提供者<br/>ZITADEL / Keycloak / OIDC]
    BE -->|檢查配額與授權| POL[政策引擎<br/>OPA Gatekeeper / Cerbos]
    BE -->|提交請求| WF[工作流程編排<br/>Hatchet / Temporal]
    WF -->|K8s 路線| XP[Crossplane Composition<br/>或 KubeVela / ApplicationSets]
    WF -->|Docker 路線| DK[Docker Engine API<br/>docker-py / dockerode]
    XP --> K8S[Kubernetes]
    DK --> HOST[Docker 宿主]
    K8S --> NS[每租戶命名空間<br/>PSS=restricted + NetworkPolicy + ResourceQuota]
    NS --> W1[使用者 A：容器 / Pod]
    NS --> W2[使用者 B：容器 / Pod]
    POL -.強制.-> NS
```

**自建清單**：上圖中「入口頁」與「工作流程編排」是**沒有現成通用產品**、必須自建或整合的兩個環節；其餘各層都有成熟的 FOSS 專案。

---

## 七、依情境的建議

1. **只想最快拿到「註冊 → 自動開環境」**：直接部署 **Coder**（Terraform 樣板驅動，通用性佳）或 **Eclipse Che**（K8s 原生、Devfile 驅動）。若環境本質是筆記本運算，選 **JupyterHub**。
2. **要「通用自助開任意資源」**：採 **Backstage Scaffolder + Crossplane**（治理性最佳）或 **Backstage + ArgoCD ApplicationSets**（GitOps 原生）。想要更輕量的一體成品，可考慮 **Cyclops**。
3. **要完全掌控、開任意應用**：自建入口頁（Django／Next.js），在註冊流程以 **docker-py／dockerode** 或 **client-go／python-kubernetes** 直接建資源；以 **Hatchet** 編排非同步流程。
4. **無論哪條路線，安全必須疊加**：Docker 端做 capability 收斂與資源限制；K8s 端強制 **PSS restricted + NetworkPolicy + ResourceQuota**；面對不可信任租戶時，改用 **vcluster／Kata／gVisor／Firecracker**。

**市場觀察（本調查最重要的結論）**：**「有漂亮入口頁」與「能開任意資源」這兩件事，在 FOSS 世界裡分屬不同專案。** 前者如 Backstage、Cyclops；後者如 Crossplane、Crossplane 的 Provider、Docker／K8s client。**沒有任何單一 FOSS 專案能同時把兩者做到位並內建強隔離** —— 這正是整合工作的所在。

---

## 八、須排除或特別留意的清單

| 專案 | 問題 |
|---|---|
| **Daytona** | 已封存（2026-06 核心移入私有碼庫）[^daytona] |
| **Hocus** | 已封存（2024-09），官方建議改用 DevPod／Coder[^hocus] |
| **Gitpod（Ona）** | 已更名 Ona，開源版明文「不再建議使用」[^gitpod] |
| **DevPod / Devbox / Flox** | 純客戶端 CLI，**沒有 web 註冊頁**[^devpod] |
| **code-server / OpenVSCode Server** | 單使用者伺服器，**非多租戶平台**[^codeserver] |
| **Eclipse Theia** | 是 IDE 框架，非平台[^theia] |
| **Okteto（開源部分）** | 開源 CLI 功能受限，完整平台為專有[^okteto] |
| **Nomad** | 授權已改 BUSL-1.1，**非 OSI 開源**[^nomad] |
| **Sealos / Rainbond** | 採自訂授權，非 OSI 認可開源[^sealos][^rainbond] |
| **Kasm Workspaces / DevZero / Humanitec / Port / OpsLevel / Cortex** | 核心為商業或閉源[^kasm][^humanitec][^port] |
| **Sysbox** | 已被 Docker 收購，社群版僅盡力維護[^sysbox] |

---

## 九、資料可信度說明

本報告所有專案資訊係透過網路擷取（web fetch）取得。**GitHub 星數會隨時間變動**，且不同檢索來源、不同時點可能出現差異；本報告採「約」值表示，僅供**量級比較**，不應視為精確數字。活躍度判斷同時參考最新 release、提交時間與官方說明。**授權欄位請以各專案倉庫與官方文件為準**，並特別留意 **Sealos、Rainbond（自訂授權）、Nomad（BUSL-1.1）、Sysbox（已被收購）、Okteto 與 Kasm（核心非 FOSS）** 等容易誤判的案例。凡未能直接查證者，已於行文中保留不確定語氣或標註。

---

## 參考文獻

[^coder]: Coder. (n.d.). *Coder* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/coder/coder
[^che]: Eclipse Foundation. (n.d.). *Eclipse Che* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/eclipse-che/che
[^jupyterhub]: Project Jupyter. (n.d.). *JupyterHub* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/jupyterhub/jupyterhub
[^binderhub]: Project Jupyter. (n.d.). *BinderHub* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/jupyterhub/binderhub
[^sealos]: Sealos. (n.d.). *Sealos* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/labring/sealos
[^rainbond]: Rainbond. (n.d.). *Rainbond* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/goodrain/rainbond
[^ood]: Ohio Supercomputer Center. (n.d.). *Open OnDemand* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/OSC/ondemand
[^kasm]: Kasm Technologies. (n.d.). *Kasm Workspaces*. Retrieved 2026-11-27, from https://www.kasmweb.com
[^okteto]: Okteto. (n.d.). *Okteto* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/okteto/okteto
[^gitpod]: Gitpod. (n.d.). *Gitpod* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/gitpod-io/gitpod
[^daytona]: Daytona. (n.d.). *Daytona* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/daytonaio/daytona
[^hocus]: Hocus. (n.d.). *Hocus* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/hocus-dev/hocus
[^backstage]: Backstage. (n.d.). *Software templates (Scaffolder)*. Retrieved 2026-11-27, from https://backstage.io/docs/features/software-templates/
[^cyclops]: Cyclops. (n.d.). *Cyclops* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/cyclops-ui/cyclops
[^crossplane]: Crossplane. (n.d.). *Crossplane* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/crossplane/crossplane
[^argocd]: Argo Project. (n.d.). *ApplicationSet*. Retrieved 2026-11-27, from https://argo-cd.readthedocs.io/en/stable/user-guide/application-set/
[^kratix]: Syntasso. (n.d.). *Kratix* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/syntasso/kratix
[^kubevela]: KubeVela. (n.d.). *KubeVela* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kubevela/kubevela
[^kubefirst]: Konstruct. (n.d.). *Kubefirst* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/konstructio/kubefirst
[^digger]: Digger. (n.d.). *Digger* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/diggerhq/digger
[^humanitec]: Humanitec. (n.d.). *Pricing*. Retrieved 2026-11-27, from https://humanitec.com/pricing
[^port]: Port. (n.d.). *Port*. Retrieved 2026-11-27, from https://www.port.io
[^opslevel]: OpsLevel. (n.d.). *OpsLevel*. Retrieved 2026-11-27, from https://www.opslevel.com
[^cortex]: Cortex. (n.d.). *Cortex*. Retrieved 2026-11-27, from https://www.cortex.io
[^roadie]: Roadie. (n.d.). *Roadie*. Retrieved 2026-11-27, from https://roadie.io
[^dockerpy]: Docker. (n.d.). *Docker SDK for Python* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/docker/docker-py
[^dockerode]: Dockerode. (n.d.). *dockerode* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/apocas/dockerode
[^clientgo]: Kubernetes. (n.d.). *client-go* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kubernetes/client-go
[^k8spy]: Kubernetes. (n.d.). *kubernetes-client/python* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kubernetes-client/python
[^fabric8]: Fabric8. (n.d.). *kubernetes-client* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/fabric8io/kubernetes-client
[^devworkspace]: Devfile. (n.d.). *DevWorkspace Operator* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/devfile/devworkspace-operator
[^nomad]: HashiCorp. (n.d.). *Nomad* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/hashicorp/nomad
[^podman]: Podman. (n.d.). *Podman* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/containers/podman
[^quadlet]: Podman. (n.d.). *quadlet* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/containers/quadlet
[^hatchet]: Hatchet. (n.d.). *Hatchet* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/hatchet-dev/hatchet
[^vcluster]: vCluster Labs. (n.d.). *vcluster* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/loft-sh/vcluster
[^kata]: Kata Containers. (n.d.). *Kata Containers* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kata-containers/kata-containers
[^gvisor]: Google. (n.d.). *gVisor* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/google/gvisor
[^firecracker]: Amazon Web Services. (n.d.). *Firecracker* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/firecracker-microvm/firecracker
[^sysbox]: Nestybox. (n.d.). *Sysbox* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/nestybox/sysbox
[^kubevirt]: KubeVirt. (n.d.). *KubeVirt* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kubevirt/kubevirt
[^devpod]: Loft Labs. (n.d.). *DevPod* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/loft-sh/devpod
[^codeserver]: Coder. (n.d.). *code-server* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/coder/code-server
[^theia]: Eclipse Foundation. (n.d.). *Theia* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/eclipse-theia/theia
