# 既有 Docker 化 Web 應用轉為多租戶（Multi-tenancy）的 FOSS 方案調查

## 摘要（TL;DR）

**結論：目前不存在任何一套「通用、一鍵、無需改動應用程式碼」的自由開源（FOSS）工具，能把任意單租戶 Docker 映像檔自動轉換成多租戶系統。** 實務上可行的做法，是採用「**一個租戶一份執行個體（per-tenant instance，又稱 silo / pool 模型）**」的架構：由一個控制平面（control plane）與身份感知反向代理（identity-aware proxy）在前端負責驗證、路由與生命週期管理，後端則為每個租戶啟動一份未經修改的原始映像檔。真正能做到「無需修改應用程式碼」的，幾乎都屬於這個模式；而試圖在「同一個行程內」硬切多租戶的做法，都不免需要應用本身支援（例如多 schema 資料庫、tenant-aware 程式邏輯）。

本報告先釐清多租戶的三種資料隔離模型與它們對「是否需改程式碼」的影響，再依技術路線分類盤點 FOSS 專案，並以「是否能直接吃任意 Docker 映像檔」作為關鍵篩選條件。

---

## 一、背景：什麼是「多租戶」，以及為什麼沒有通用轉換器

多租戶（multi-tenancy）指單一軟體系統同時服務多個客戶（租戶），且租戶之間彼此隔離。業界普遍區分三種資料隔離模型：

| 模型 | 隔離層級 | 是否需要改動應用程式碼 | 備註 |
|---|---|---|---|
| **Silo（一租戶一執行個體）** | 每租戶獨立容器／VM／資料庫 | **否** | 本報告主要可行路線 |
| **Pool（共享執行個體、共享 schema）** | 同一行程內以 `tenant_id` 欄位區分 | **是** | 需應用本身支援多租戶邏輯 |
| **Bridge（共享執行個體、每租戶獨立 schema）** | 同一資料庫內每租戶一個 schema | **通常是** | 需資料庫連線切換邏輯 |

對「一個已經打包好的 Docker 映像檔」而言，唯一**完全不需碰應用程式碼**的做法，就是 **Silo 模型**：不去改應用，而是「複製多份執行個體」，並在外面加上一層負責身份驗證與租戶路由的代理。

因此，問題可重新定義為：**有沒有 FOSS 的控制平面／代理層，能替我「動態地為每個租戶啟動一份任意 Docker 映像檔、配發子網域與 TLS、並在前面加上登入驗證」？** 答案是「有，但要自己組合」。以下分類盤點。

---

## 二、路線 A：通用「每使用者／每租戶一份容器」的控制平面

這條路線的核心抽象是「**控制平面 + Spawner + 反向代理**」：控制平面處理登入，Spawner 依使用者建立容器，代理把流量導向正確容器。這也正是「不需改應用程式碼即可多租戶化」最直接的實作方式。

### A-1. JupyterHub（含 DockerSpawner / KubeSpawner）

JupyterHub 是這類架構最成熟、抽象最乾淨的實作。其架構為 Hub（認證 + 生命週期）→ Spawner（建立容器／Pod）→ 反向代理（configurable-http-proxy）→ 每使用者一個容器[^hub]。Spawner 是可插拔的抽象層，官方提供 `DockerSpawner`（每使用者一個 Docker 容器）與 `KubeSpawner`（每使用者一個 Kubernetes Pod）[^dockerspawner]。

由於 Spawner 抽象與「被啟動的東西是什麼」解耦，**理論上可直接把 Jupyter 映像檔換成任意 Docker 化的 Web 應用**，讓 Hub 負責登入、路由與生命週期。授權為 BSD-3-Clause，GitHub 星數約 8,400[^hub]。這是本報告中最貼近「通用轉換器」定位的框架，但實務上仍需自行調整映像檔的啟動方式與代理設定。

### A-2. BinderHub

BinderHub 建構在 JupyterHub 之上，用 `repo2docker` 從 Git 儲存庫建置映像檔，再為每次使用者連線啟動一個**臨時**容器[^binder]。授權 BSD-3-Clause、約 2,700 星[^binder]。它與 Jupyter 生態綁定較深，對「任意 Web 應用」的通用性不如直接用 JupyterHub。

### A-3. Coder

Coder 以 Terraform 樣板定義「工作區（workspace）」，可為每個使用者建立獨立的 Docker 容器、Kubernetes Pod 或 VM，並透過 WireGuard 隧道提供存取；控制平面 `coderd` 負責認證、生命週期與路由[^coder]。由於樣板本身即為 Terraform，把既有映像檔包成一個 workspace 相對容易，**通用性佳**。授權為 AGPL-3.0（核心開源，企業版另有付費功能），約 17,500 星[^coder]。需注意 AGPL 對商業部署的授權影響。

### A-4. Eclipse Che / Gitpod / Open OnDemand / Posit Workbench

- **Eclipse Che**（EPL-2.0，約 7,200 星）：以每個工作區一個 K8s Pod 隔離，但其 dashboard、Devfile、CRD 高度偏向 IDE／開發環境，通用性中等[^che]。
- **Gitpod**（AGPL-3.0，約 13,800 星）：每工作區一 Pod，但與 Git 供應商、IDE 工具鏈緊密耦合，且專案已更名為 Ona、舊碼以「Gitpod Classic」維護[^gitpod]。
- **Open OnDemand**（MIT，約 543 星）：採「每使用者一個 NGINX 行程（PUN）」再加上 HPC 批次排程，並非容器模型，通用性低[^ood]。
- **Posit Workbench**：核心 IDE 為 AGPL-3.0，但 Workbench 本體為**商業閉源**，其 Launcher/Kubernetes 需付費授權，不列入 FOSS 選項[^posit]。

### A-5. Kasm Workspaces

Kasm 是「每使用者一容器 + 瀏覽器串流」最純粹的實作，且專門設計來「把任意 Docker 化應用（GUI 或 Web）以每使用者方式提供」[^kasm]。然而其**控制平面為 source-available，並非完整開源**：社群版免費但限非商業用途與 5 個並行工作階段，商業使用需付費授權。因此不算完全符合 FOSS 條件，但若可接受授權限制，是最貼合需求的成品。

---

## 三、路線 B：自架 PaaS／部署控制平面

這類工具不談「行程內多租戶」，而是提供一個平台，讓你以**同一份映像檔部署多個專案／團隊**，並自動處理子網域與 TLS。

| 專案 | 授權 | GitHub 星數 | 可部署任意映像檔 + 自動子網域/HTTPS | 原生多租戶／帳號 | 備註 |
|---|---|---|---|---|---|
| **Coolify** | Apache-2.0 | 約 67,300[^coolify] | 是 | 是（Team → Project → Environment）[^coolify-docs] | 成熟、生態大 |
| **Dokploy** | Apache-2.0（核心）+ 專有目錄 | 約 38,800[^dokploy] | 是（Traefik） | 是（Organization → Project → Environment）[^dokploy-docs] | 成長快、支援 Swarm |
| **CapRover** | Apache-2.0（附條款） | 約 15,200[^caprover] | 是（nginx + Let's Encrypt） | **否**（單一管理員）[^caprover-issue] | 輕量但無 RBAC |
| **Portainer** | zlib | 約 38,900[^portainer] | 部分（子網域需手動） | 商業版才有完整 RBAC[^portainer-roles] | 容器管理 UI，非 PaaS |
| **Komodo** | GPL-3.0 | 約 13,100[^komodo] | 部分（網路需自管） | 是（RBAC、群組）[^komodo-perm] | 伺服器/容器管理 |
| **Kamal** | MIT | 約 14,800[^kamal] | 否（僅 CLI 部署工具） | 否 | 無帳號概念 |
| **Preevy** | Apache-2.0 | 約 2,200[^preevy] | 是（臨時預覽環境，自帶隧道子網域） | 否（僅私有環境驗證） | 面向 PR 預覽 |

**觀察**：Coolify 與 Dokploy 是此路線中最完整的兩個選擇，兩者都具備階層式多租戶與「一鍵部署任意映像檔 + 自動子網域 + SSL」。但要留意：它們的「多租戶」是**平台層級的團隊／專案隔離**，同一台主機上共用 Docker daemon，對「互不信任的租戶」並不保證硬隔離；若要真正強隔離（如各家客戶互不可見），仍應搭配路線 D 的命名空間或虛擬叢集。

---

## 四、路線 C：身份感知反向代理（加登入與租戶路由，不動應用）

若你的目標只是「在既有應用前面加上登入，並依使用者／租戶導向不同後端」，這一層最輕量、最不需要改動應用。多數工具以 nginx `auth_request` 或 Traefik/Caddy 的 ForwardAuth 中介層運作。

| 工具 | 授權 | 星數 | 能把不同使用者導向不同後端執行個體？ | 說明 |
|---|---|---|---|---|
| **oauth2-proxy** | MIT | 約 15,400[^oauth2proxy] | **否** | 僅能依 URL 路徑選 upstream；多租戶為未實作的許願需求[^oauth2proxy-issue] |
| **Authelia** | Apache-2.0 | 約 29,700[^authelia] | **否** | 官方建議「每租戶跑一個實例」（各約 20MB RAM）[^authelia-disc] |
| **Authentik** | MIT（核心） | 約 26,500[^authentik] | **是** | 以 Outpost 代理將不同 provider 對應不同後端 |
| **Pomerium** | Apache-2.0 原始碼／官方建置另授權 | 約 5,100[^pomerium] | **是（原生）** | 以 route policy 依使用者／群組導向不同後端；官方二進位自 v0.34 起改用社群授權 |
| **Ory Oathkeeper** | Apache-2.0 原始碼／企業版另授權 | 約 3,600[^oathkeeper] | **是（access rules）** | 規則式存取代理，需搭配 Ory 生態其他元件 |
| **Caddy + caddy-security** | Apache-2.0 | 約 2,300[^caddysec] | 是（需手動設定） | 需以 xcaddy 自行編譯；單一開發者維護 |
| **ZITADEL** | AGPL-3.0 | 約 15,700[^zitadel] | 是（透過 token 內的 org 資訊） | 本身是 IdP，不含反向代理 |
| **Logto** | MPL-2.0 | 約 15,000[^logto] | 是（透過 token） | 本身是 IdP，不附代理 |
| **Casdoor** | Apache-2.0（部分目錄除外） | 約 15,000[^casdoor] | 是（需搭 companion）[^casdoor-fa] | 提供 casdoor-forward-auth 等元件 |
| **Traefik ForwardAuth** | MIT | Traefik 約 55,000[^traefik] | 中介層本身否，需外部服務 | 內建中介層，非獨立專案 |
| **Vouch Proxy** | MIT | 約 3,300[^vouch] | 否 | 僅 nginx auth_request 驗證端點；維護活躍度偏低 |
| **Keycloak + Louketo/gatekeeper** | Apache-2.0 | Keycloak 約 26,000 | Louketo 已 EOL | Louketo 於 2020 年封存，勿使用[^louketo] |

**重點**：若只要「單一應用的登入閘道」，**Authelia** 或 **oauth2-proxy** 最簡。若要「依租戶導向不同後端容器」，則應選 **Pomerium**、**Authentik**、**Ory Oathkeeper** 或 **Caddy + caddy-security**。

---

## 五、路線 D：Kubernetes 命名空間／虛擬叢集層級隔離

若你的部署環境是 Kubernetes（或 k3s），可用 CNCF 生態的多租戶工具，為每個租戶提供獨立的命名空間或「虛擬叢集」，映像檔完全不需修改。

| 專案 | 授權 | 星數 | 狀態 | 隔離模型 |
|---|---|---|---|---|
| **vcluster**（loft-sh） | Apache-2.0 | 約 11,400[^vcluster] | 極活躍（CNCF 認證 Kubernetes 發行版） | **強**：每租戶一個獨立控制平面（自己的 API server、RBAC） |
| **Capsule**（projectcapsule） | Apache-2.0 | 約 2,200[^capsule] | 活躍（CNCF Sandbox） | 中：命名空間 + 准入 Webhook 政策（配額、網路政策等） |
| **Kiosk**（kiosk-sh） | Apache-2.0 | 約 1,100[^kiosk] | **已封存**（2024-04） | 命名空間 + Account／Template |
| **HNC**（階層式命名空間） | Apache-2.0 | 約 664[^hnc] | **已封存**（2025-04，kubernetes-retired） | 命名空間政策繼承 |

**建議**：新專案應選 **vcluster**（強隔離，最接近「每租戶一個叢集」）或 **Capsule**（共享叢集內的軟隔離，較輕量）。**Kiosk 與 HNC 均已封存，勿用於新生產部署。**

---

## 六、重要反例：Sandstorm 看起來像答案，其實不是

**Sandstorm** 常被誤認為「把 Web 應用變成多租戶」的工具。它確實是自架的應用平台，以「grain（每份文件一個沙箱容器）」實現細緻隔離，授權 Apache-2.0，約 7,100 星[^sandstorm]。

但 Sandstorm **不能直接執行任意既有的 Docker 映像檔**。它要求應用打包成專屬的 `.spk` 格式，且必須符合其嚴格的沙箱環境（無任意網路存取、須透過 HTTP bridge 提供服務等）。社群工具 `docker-spk` 可用 Docker「建置」套件，但官方立場明確：無法自動轉換任意映像檔，檔案系統必須特別調校才能在其沙箱內運作[^dockerspk]。因此 Sandstorm **不符合**「既有映像檔直接多租戶化」的需求。

另補充：Sandstorm 原專案自 2023 年後停滯，2024 年由社群接手，並於 2026 年 10 月發布社群版 build 310 與新版 App Market，社群分支目前活躍[^sandstorm-news]；但這不改變它「需重新打包、非通用轉換器」的本質。

---

## 七、架構總覽

```mermaid
flowchart TD
    U[使用者瀏覽器] --> P[身份感知反向代理<br/>Authentik / Pomerium / Caddy-Security / Authelia]
    P -->|驗證與租戶路由| C{控制平面}
    C -->|Silo：每租戶一份| I1[租戶 A：原始 Docker 映像檔]
    C -->|Silo：每租戶一份| I2[租戶 B：原始 Docker 映像檔]
    C -->|Silo：每租戶一份| I3[租戶 C：原始 Docker 映像檔]
    I1 --> D1[(獨立資料庫／儲存)]
    I2 --> D2[(獨立資料庫／儲存)]
    I3 --> D3[(獨立資料庫／儲存)]
```

圖中「控制平面」可為 JupyterHub、Coder、Coolify、Dokploy 等；Kubernetes 環境下則以 vcluster 或 Capsule 提供命名空間隔離。

---

## 八、實務建議

1. **最通用的自建路線**：以 **JupyterHub + DockerSpawner/KubeSpawner** 或 **Coder** 作為控制平面，把原始映像檔當成「每使用者一份」的工作負載。這是最貼近「通用多租戶轉換器」的 FOSS 框架，但需自行調整映像檔啟動與代理設定。
2. **想要現成平台**：**Coolify** 或 **Dokploy** 可快速以同一映像檔建立多個團隊／專案，並自動配發子網域與 SSL；但平台層隔離非硬隔離，互不信任的租戶需改用 K8s 隔離。
3. **只要加登入、輕量改造**：**Authelia**（單應用閘道）或 **Pomerium / Authentik**（需依租戶導向不同後端時）。
4. **已是 Kubernetes 環境**：以 **vcluster**（強隔離）或 **Capsule**（軟隔離）為每租戶建立命名空間／虛擬叢集。
5. **避免誤用**：**Sandstorm**（需重新打包、非任意映像檔）、**Kiosk** 與 **HNC**（已封存）、**Louketo/gatekeeper**（已 EOL）、**CapRover/Yacht**（無原生多使用者）、**Kasm Workspaces**（控制平面非完整開源）。

**根本限制**：若租戶需要「共享同一份資料、同一行程內的細緻權限」，那屬於 Pool/Bridge 模型，**必然需要應用本身支援多租戶**，任何外部工具都無法在完全不改程式碼的前提下做到。外部工具能解決的，只有「隔離」與「路由」這兩件事。

---

## 參考文獻

[^hub]: JupyterHub. (n.d.). *JupyterHub* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/jupyterhub/jupyterhub
[^dockerspawner]: JupyterHub. (n.d.). *DockerSpawner* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/jupyterhub/dockerspawner
[^binder]: JupyterHub. (n.d.). *BinderHub* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/jupyterhub/binderhub
[^coder]: Coder. (n.d.). *Coder* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/coder/coder
[^che]: Eclipse Foundation. (n.d.). *Eclipse Che* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/eclipse-che/che
[^gitpod]: Gitpod. (n.d.). *Gitpod* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/gitpod-io/gitpod
[^ood]: Ohio Supercomputer Center. (n.d.). *Open OnDemand* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/OSC/ondemand
[^posit]: Posit. (n.d.). *Software license descriptions*. Retrieved 2026-11-27, from https://posit.co/about/software-license-descriptions
[^kasm]: Kasm Technologies. (n.d.). *Kasm Workspaces licensing*. Retrieved 2026-11-27, from https://docs.kasm.com/docs/reference/license
[^coolify]: Coolify. (n.d.). *Coolify* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/coollabsio/coolify
[^coolify-docs]: Coolify. (n.d.). *Team members overview*. Retrieved 2026-11-27, from https://coolify.io/docs/core/team/members/overview
[^dokploy]: Dokploy. (n.d.). *Dokploy* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/Dokploy/dokploy
[^dokploy-docs]: Dokploy. (n.d.). *Multi-tenancy*. Retrieved 2026-11-27, from https://docs.dokploy.com/docs/core/multi-tenancy
[^caprover]: CapRover. (n.d.). *CapRover* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/caprover/caprover
[^caprover-issue]: CapRover. (n.d.). *Multi-user support* (Issue #492). GitHub. Retrieved 2026-11-27, from https://github.com/caprover/caprover/issues/492
[^portainer]: Portainer. (n.d.). *Portainer* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/portainer/portainer
[^portainer-roles]: Portainer. (n.d.). *Roles*. Retrieved 2026-11-27, from https://docs.portainer.io/admin/user/roles
[^komodo]: Moghtech. (n.d.). *Komodo* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/moghtech/komodo
[^komodo-perm]: Moghtech. (n.d.). *Permissioning*. Retrieved 2026-11-27, from https://komo.do/docs/configuration/permissioning
[^kamal]: Basecamp. (n.d.). *Kamal* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/basecamp/kamal
[^preevy]: Livecycle. (n.d.). *Preevy* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/livecycle/preevy
[^oauth2proxy]: OAuth2 Proxy. (n.d.). *oauth2-proxy* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/oauth2-proxy/oauth2-proxy
[^oauth2proxy-issue]: OAuth2 Proxy. (n.d.). *Multi-tenant / separate config per upstream* (Issue #2742). GitHub. Retrieved 2026-11-27, from https://github.com/oauth2-proxy/oauth2-proxy/issues/2742
[^authelia]: Authelia. (n.d.). *Authelia* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/authelia/authelia
[^authelia-disc]: Authelia. (n.d.). *Multi-tenant deployment discussion* (Discussion #5438). GitHub. Retrieved 2026-11-27, from https://github.com/authelia/authelia/discussions/5438
[^authentik]: Authentik. (n.d.). *authentik* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/goauthentik/authentik
[^pomerium]: Pomerium. (n.d.). *Pomerium* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/pomerium/pomerium
[^oathkeeper]: Ory. (n.d.). *Ory Oathkeeper* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/ory/oathkeeper
[^caddysec]: Greenpau. (n.d.). *caddy-security* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/greenpau/caddy-security
[^zitadel]: ZITADEL. (n.d.). *ZITADEL* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/zitadel/zitadel
[^logto]: Logto. (n.d.). *Logto* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/logto-io/logto
[^casdoor]: Casdoor. (n.d.). *Casdoor* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/casdoor/casdoor
[^casdoor-fa]: Casdoor. (n.d.). *casdoor-forward-auth* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/casdoor/casdoor-forward-auth
[^traefik]: Traefik Labs. (n.d.). *Traefik ForwardAuth middleware*. Retrieved 2026-11-27, from https://doc.traefik.io/traefik/master/reference/routing-configuration/http/middlewares/forwardauth/
[^vouch]: Vouch. (n.d.). *Vouch Proxy* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/vouch/vouch-proxy
[^louketo]: Keycloak. (2020, August). *Sunsetting the Louketo project*. Retrieved 2026-11-27, from https://www.keycloak.org/2020/08/sunsetting-louketo-project.adoc
[^vcluster]: vCluster Labs. (n.d.). *vcluster* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/loft-sh/vcluster
[^capsule]: Project Capsule. (n.d.). *Capsule* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/projectcapsule/capsule
[^kiosk]: Loft Labs. (n.d.). *Kiosk* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kiosk-sh/kiosk
[^hnc]: Kubernetes SIG Auth. (n.d.). *Hierarchical Namespace Controller* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kubernetes-retired/hierarchical-namespaces
[^sandstorm]: Sandstorm. (n.d.). *Sandstorm* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/sandstorm-io/sandstorm
[^dockerspk]: Denhardt, I. (n.d.). *docker-spk* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/zenhack/docker-spk
[^sandstorm-news]: Sandstorm. (2026, October 13). *A new era for Sandstorm*. Retrieved 2026-11-27, from https://sandstorm.org/news/2026-10-13-a-new-era-for-sandstorm
