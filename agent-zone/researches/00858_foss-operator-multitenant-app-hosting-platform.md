# 把既有 Docker 應用包成「可代管、可管理租戶」的多租戶平台：FOSS 方案調查（營運者視角）

## 摘要（TL;DR）

在「如何把應用程式變成多租戶」這個題目上，最常被點名的專案是 **Coolify 與 Dokploy**。然而這兩者本質上是「**給開發者自己用的 Vercel/Heroku 替代品**」：由單一營運者部署自己的應用，重視的是上線方便、快速。這與本報告要處理的問題不同。本報告要問的是**營運者（operator）視角**：

> 「我手上有一個打包好的 Docker 應用，我想把它變成一個**服務**，讓**別人（客戶／租戶）**來用，我負責開通帳號、配置每個租戶的獨立實例、管理他們、最好還能算帳。」

這種系統在業界稱為 **application hosting control plane**、**white-label PaaS**、或 **SaaS-ification platform**。本報告的結論是：

1. **現成、完全 FOSS、能直接吃任意 Docker 映像檔、又內建租戶自助註冊與計費**的產品**不存在**。
2. 最接近的是 **Cloud Foundry**（org/space/quota/role 為核心，架構天生多租戶）與 **OKD/OpenShift**（Kubernetes 原生多租戶），但兩者都**缺少內建計費與租戶自助入口**，且部署維運重。
3. 其他看起來像答案的（Cloudron、Sandstorm、YunoHost）走的是「**每使用者一份獨立實例**」路線，且**沒有計費、沒有租戶自助**；Elestio、Northflank、Porter、Qovery Cloud 等有完整功能，但**控制平面為專有、無法自架**。
4. 真正要落地，通常是「**多租戶運算底座（K8s + 命名空間/虛擬叢集）+ 自建租戶入口 + 開源計費（如 Lago）**」的組合。

---

## 一、先釐清：兩種容易被混淆的產品類型

| 維度 | A. 開發者自部署工具（Vercel/Heroku 替代） | B. 營運者多租戶託管平台（本報告主題） |
|---|---|---|
| 服務對象 | **自己 / 自己的團隊** | **外部客戶（租戶）** |
| 誰來建立應用 | 你 | 你預先包好，或租戶自助開通 |
| 帳號模型 | 單一管理員或少量團隊成員 | **多租戶**：每個租戶獨立帳號、配額、隔離 |
| 是否需計費 | 通常不需要 | **常需要**（訂閱、用量、帳單） |
| 代表性專案 | Coolify、Dokploy、CapRover、Dokku、Kamal | Cloud Foundry、OKD、Cloudron、Elestio、Northflank |
| 關鍵差異 | 「部署很方便」 | 「**租戶生命週期管理**：開通、隔離、限額、停用、計費」 |

**為何要區分**：Coolify 與 Dokploy 的「多租戶」多半是**團隊成員權限**（把平台管理權分享給同事），而**不是**「讓外部客戶各自註冊、拿到一份獨立環境」。Dokploy 的文件確實有 Organization → Project → Environment 的階層式模型[^dokploy-mt]，但社群版仍以**邀請制**為主、自助註冊與 SSO 屬企業版；Coolify 官方文件則以**團隊存取控制**描述其協作模型[^coolify-team]。兩者都**沒有**面向外部租戶的計費與自助開通。因此若目標是「代管給別人用」，它們是**不合適的起點**。

---

## 二、路線 1：電信級／企業級多租戶 PaaS（架構天生多租戶）

### 2-1. Cloud Foundry —— 最貼近「營運者多租戶 PaaS」的 FOSS

Cloud Foundry 從設計之初就是**多租戶平台**：以 **Org（組織）→ Space（空間）→ Role（角色）→ Quota（配額）** 為核心抽象，原生支援記憶體／磁碟／服務實例／應用實例數等**配額管理**與**角色權限**，並提供 `cf` CLI、API 與網頁介面（Stratos）[^cf]。授權為 Apache-2.0，屬完全 FOSS[^cf]。

- **優點**：多租戶語意最完整；配額為原生功能；生態成熟（Cloud Foundry Foundation 維護）。
- **缺點**：**部署維運極重**（BOSH 等），不是單機方案；**Docker 支援有限**（傳統以 buildpack 為主，`cf push --docker-image` 屬實驗性，Kubernetes 版 Korifi 較佳）[^cf]；**無內建計費**。

### 2-2. OKD / OpenShift —— Kubernetes 原生的多租戶底座

OKD 是 Red Hat OpenShift 的**開源上游**（Apache-2.0）。多租戶靠 Kubernetes 原生機制：**Namespace / Project、RBAC、NetworkPolicy、ResourceQuota / LimitRange**，並提供網頁 Console 與 `oc` CLI[^okd]。任意容器映像檔皆可部署。

- **優點**：任意映像檔皆可；多租戶、配額、RBAC 完整；企業級成熟度最高。
- **缺點**：**需自備 Kubernetes 叢集**、維運複雜；**無內建計費、無租戶自助入口**，需自行在上層開發。

---

## 三、路線 2：Kubernetes 上的「開發者平台／PaaS」控制平面

若你已在 Kubernetes 上，這一類最實用：它們提供多租戶、RBAC 與應用部署，但仍**不含計費與租戶自助註冊**，需自建入口。

| 專案 | 授權 | GitHub 星數 | 可部署任意映像檔 | 多租戶 / RBAC | 狀態 |
|---|---|---|---|---|---|
| **Rancher** | Apache-2.0 | 約 26,100[^rancher] | 是 | Project/Namespace + RBAC（多叢集） | 活躍（SUSE） |
| **KubeSphere** | Apache-2.0 | 約 17,100[^kubesphere] | 是 | Workspace 隔離 + RBAC + 配額 | 活躍（CNCF） |
| **Devtron** | Apache-2.0 | 約 5,600[^devtron] | 是 | 細緻 RBAC（Casbin）、多叢集 | 活躍 |
| **Kubero** | GPL-3.0 | 約 4,500[^kubero] | 是 | **明列 Multi-Tenancy** + SSO | 活躍 |
| **Epinio**（SUSE） | Apache-2.0 | 約 620[^epinio] | 是（buildpack 或映像檔） | 以 Namespace 為界（較基本） | 活躍 |

**觀察**：**Kubero** 是這一類中「最像 Heroku、且把多租戶當賣點」的專案，但社群規模較小；**KubeSphere / Rancher** 生態與成熟度最好；**Devtron** 偏 CI/CD 與 GitOps（ArgoCD）整合。

**注意（已封存／停維護，勿用）**：
- **Acorn**（Apache-2.0，約 1,100 星）：**2024-03 封存**，原公司已轉向，專案實質死亡[^acorn]。
- **Waypoint**（HashiCorp）：**2024-01 封存**，開源版已終止，功能併入商業 HCP[^waypoint]。
- **Shipa**：主 repo 已 404、官網下線，**公司似已結束**[^shipa]。

**架構框架，非現成 PaaS（勿誤用）**：**Crossplane**[^crossplane] 與 **Kratix**[^kratix] 是「組合式控制平面／平台工程框架」，需自行定義能力，不是拿來直接託管的成品；**OpenFunction** 為 FaaS、**Kuma** 為服務網格，皆非應用託管平台。

---

## 四、路線 3：「每使用者一份實例」的自架應用平台

這一類看起來最像「把應用包起來給別人用」，但**都沒有計費與租戶自助**，且多半**不能直接吃任意 Docker 映像檔**。

| 專案 | 授權 | 星數 | 隔離模型 | 可跑任意 Docker 映像檔？ | 計費 / 租戶自助 | 狀態 |
|---|---|---|---|---|---|---|
| **Cloudron** | **source-available（非 FOSS）** | 主碼在自架 GitLab，無公開星數[^cloudron] | 每使用者一份容器化應用 + SSO/LDAP[^cloudron] | ⚠️ 需包成 Cloudron app（`CloudronManifest.json`） | 無計費 | 活躍 |
| **YunoHost** | AGPL-3.0 | 約 3,000[^yunohost] | 每使用者獨立實例 + SSO 入口 | ❌ 不使用 Docker，走 Debian 套件 | 無計費 | 活躍 |
| **Sandstorm** | Apache-2.0 | 約 7,100[^sandstorm] | 每份文件一個沙箱（grain） | ❌ 需打包成 `.spk` | 無計費 | 原專案停滯、社群分支活躍 |
| **Elestio** | **專有（僅 CLI 等為 MIT）** | CLI 約 2 星[^elestio] | 每客戶一台 VM/服務 | 是（400+ 模板） | **有計費**（但為其自家服務） | 活躍 |

**關鍵**：Cloudron 與 YunoHost 是「**自架應用平台**」，不是「**多租戶 SaaS 轉售平台**」；Cloudron 官方立場明確表示不做「單一安裝服務多個隔離網域」的多租戶模式[^cloudron]。Sandstorm 同樣**無法直接執行既有的任意 Docker 映像檔**，應用須重新打包成其專屬的 `.spk` 格式，因此不屬於通用映像檔轉換器[^sandstorm]。

---

## 五、路線 4：專有（不可自架）但功能最完整的選項

若你**不需要自架控制平面**，只想「以營運者身分代管別人的應用」，下列商業產品的功能其實最貼合需求，但**都不是 FOSS、無法自架**：

| 產品 | 授權 | 租戶帳號 | 計費 / 配額 | 任意 Docker 映像檔 | 備註 |
|---|---|---|---|---|---|
| **Elestio** | 專有 | 是 | 是 | 是 | 每客戶專案 + 帳單[^elestio] |
| **Northflank** | 專有 | 是（專案/團隊/RBAC/SSO） | 是 | 是 | 客戶含 Figma、Sentry 等[^northflank] |
| **Aptible** | 專有 | 是 | 是 | 是 | 面向受監管產業（HIPAA）[^aptible] |
| **Porter** | 專有（舊版曾為 MIT，已棄） | 是 | 是 | 是 | BYOC 模式[^porter] |
| **Qovery** | Engine 為 GPL-3.0，平台為專有 | 是 | 是（雲版） | 是 | 開源 Engine 可作基礎[^qovery] |
| **Zeabur** | 僅文件/模板為 MPL-2.0，平台專有 | 是 | 是 | 是 | [^zeabur] |
| **Koyeb** | 專有 | 是 | 是 | 是 | 已被 Mistral AI 收購[^koyeb] |

**Qovery Engine** 值得單獨一提：其**核心編排層為 GPL-3.0 開源**[^qovery]，理論上可作為「多租戶 K8s 部署」的基礎，但完整的租戶／計費／後台仍屬商業產品。

---

## 六、路線 5：若「必須改應用程式碼」的函式庫（本報告主題之外，但常被誤列）

以下都是**程式庫／框架**，不是平台，且**必須在應用開發時整合**，無法「包裝既有映像檔」：

| 專案 | 語言 | 授權 | 星數 | 性質 |
|---|---|---|---|---|
| **ABP Framework** | C# / .NET | LGPL-3.0（社群版；SaaS 模組為商業） | 約 14,500[^abp] | 全端框架，內建多租戶與 SaaS 模組 |
| **Finbuckle.MultiTenant** | C# / .NET | Apache-2.0（商用需注意其 EULA） | 約 1,600[^finbuckle] | ASP.NET Core 多租戶程式庫 |
| **django-tenants** | Python / Django | MIT | 約 1,900[^djangotenants] | 以 PostgreSQL schema 實現多租戶 |

這些只在「**你擁有該應用的原始碼並願意改寫**」時才有意義，與「不動應用程式碼、把它變成多租戶服務」的目標相反。

---

## 七、架構總覽：營運者多租戶託管的理想分層

```mermaid
flowchart TD
    T[租戶 / 客戶] -->|自助註冊、登入| P[租戶入口 / 自助服務入口<br/>自建，或用 IdP：Zitadel / Keycloak / Logto]
    P --> B[計費與訂閱<br/>Lago / Kill Bill / Stripe]
    P --> C[控制平面<br/>Cloud Foundry / OKD / Kubero / KubeSphere / Rancher]
    C --> Q[配額與隔離<br/>Org-Space 或 Namespace / vcluster]
    Q --> W1[租戶 A：原始 Docker 映像檔]
    Q --> W2[租戶 B：原始 Docker 映像檔]
    Q --> W3[租戶 C：原始 Docker 映像檔]
    W1 --> DB1[(獨立資料庫 / 儲存)]
    W2 --> DB2[(獨立資料庫 / 儲存)]
    W3 --> DB3[(獨立資料庫 / 儲存)]
```

**要自己補上的兩個缺口**：圖中「租戶入口（自助註冊／後台）」與「計費」在所有 FOSS 多租戶底座中**都不是內建**，需自行組合。開源計費可考慮 **Lago**（MIT，約 7,000 星）[^lago]、Kill Bill 等；身份提供者可用 ZITADEL、Keycloak、Logto 等。

---

## 八、實務建議

1. **若你的目標是「代管給客戶、我要管理租戶」**：以 **Cloud Foundry**（org/space 語意最完整）或 **OKD/OpenShift**（K8s 原生、任意映像檔）作為**多租戶運算底座**，再自建租戶入口與計費。
2. **若已在 Kubernetes、想要較輕量**：用 **Kubero / KubeSphere / Rancher / Devtron** 作為控制平面；強隔離可再疊加 **vcluster**（虛擬叢集）。
3. **若你只是要「自架應用、每個人一份」且不需計費**：**Cloudron** 或 **YunoHost** 可快速達成，但記住它們**非多租戶 SaaS 平台**（Cloudron 甚至非 FOSS）。
4. **若可接受專有產品**：**Elestio / Northflank / Aptible / Porter** 的功能最完整，但代價是**無法自架控制平面**。
5. **明確排除**：**Coolify / Dokploy / CapRover / Dokku** 屬「開發者自部署」類，**非營運者多租戶平台**；**Acorn / Waypoint / Shipa** 已封存或死亡；**Crossplane / Kratix** 是框架非成品；**ABP / Finbuckle / django-tenants** 需改應用程式碼。

**市場空白（本調查最重要的發現）**：**沒有任何一個完全 FOSS 的專案，能同時提供「任意 Docker 映像檔 + 每租戶隔離 + 租戶自助註冊 + 配額 + 計費」**。最接近的 Cloud Foundry 缺計費與 Docker 彈性；功能最完整的 Elestio / Northflank 等則不可自架。若要落地，現實做法是「**開源多租戶底座 + 自建租戶入口 + 開源計費**」的組合。

---

## 九、資料可信度說明

GitHub 星數與維護狀態係透過網路擷取（web fetch）取得，可能因擷取時點而略有差異；活躍度判斷同時參考最新 release 與提交時間。授權欄位以各專案倉庫／官方文件標示為準；**特別留意 Cloudron（source-available）、CapRover（含額外條款，不同來源對授權描述不一致）、Directus（MSCL，非 FOSS）、Qovery（僅 Engine 為 GPL-3.0）** 等授權上的細微差異。凡未能直接查證者，本報告已於行文中標註「未經查證」或保留不確定語氣。

---

## 參考文獻

[^dokploy-mt]: Dokploy. (n.d.). *Multi-tenancy*. Retrieved 2026-11-27, from https://docs.dokploy.com/docs/core/multi-tenancy
[^coolify-team]: Coolify. (n.d.). *Team members overview*. Retrieved 2026-11-27, from https://coolify.io/docs/core/team/members/overview
[^cf]: Cloud Foundry Foundation. (n.d.). *Cloud Foundry* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/cloudfoundry
[^okd]: OpenShift. (n.d.). *OKD: The community distribution of Kubernetes that powers Red Hat OpenShift*. Retrieved 2026-11-27, from https://www.okd.io
[^rancher]: Rancher. (n.d.). *Rancher* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/rancher/rancher
[^kubesphere]: KubeSphere. (n.d.). *KubeSphere* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kubesphere/kubesphere
[^devtron]: Devtron. (n.d.). *Devtron* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/devtron-labs/devtron
[^kubero]: Kubero. (n.d.). *Kubero* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kubero-dev/kubero
[^epinio]: Epinio. (n.d.). *Epinio* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/epinio/epinio
[^acorn]: Acorn. (n.d.). *Acorn runtime* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/acorn-io/runtime
[^waypoint]: HashiCorp. (n.d.). *Waypoint* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/hashicorp/waypoint
[^shipa]: Shipa. (n.d.). *Shipa Corp*. GitHub. Retrieved 2026-11-27, from https://github.com/shipa-corp
[^crossplane]: Crossplane. (n.d.). *Crossplane* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/crossplane/crossplane
[^kratix]: Syntasso. (n.d.). *Kratix* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/syntasso/kratix
[^cloudron]: Cloudron. (n.d.). *Cloudron is open source*. Retrieved 2026-11-27, from https://www.cloudron.io/opensource.html
[^yunohost]: YunoHost. (n.d.). *YunoHost* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/YunoHost/yunohost
[^sandstorm]: Sandstorm. (n.d.). *Sandstorm* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/sandstorm-io/sandstorm
[^elestio]: Elestio. (n.d.). *Elestio CLI* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/elestio/elestio-cli
[^northflank]: Northflank. (n.d.). *Northflank*. Retrieved 2026-11-27, from https://www.northflank.com
[^aptible]: Aptible. (n.d.). *Aptible*. Retrieved 2026-11-27, from https://www.aptible.com
[^porter]: Porter. (n.d.). *Porter*. Retrieved 2026-11-27, from https://porter.run
[^qovery]: Qovery. (n.d.). *Qovery Engine* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/Qovery/engine
[^zeabur]: Zeabur. (n.d.). *Zeabur* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/zeabur/zeabur
[^koyeb]: Koyeb. (n.d.). *Koyeb*. Retrieved 2026-11-27, from https://www.koyeb.com
[^abp]: ABP Framework. (n.d.). *ABP Framework* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/abpframework/abp
[^finbuckle]: Finbuckle. (n.d.). *Finbuckle.MultiTenant* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/Finbuckle/Finbuckle.MultiTenant
[^djangotenants]: django-tenants. (n.d.). *django-tenants* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/django-tenants/django-tenants
[^lago]: Lago. (n.d.). *Lago* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/getlago/lago
