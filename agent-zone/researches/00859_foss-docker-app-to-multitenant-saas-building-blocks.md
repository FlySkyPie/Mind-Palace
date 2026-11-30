# 把既有 Docker 化 Web 應用做成多租戶 SaaS：以「營運 SaaS 生意」為核心的 FOSS 構件調查

## 摘要（TL;DR）

本報告聚焦**單一問題**：如果你手上已經有一個可以跑起來的 Docker 化 Web 應用（單租戶），要把它變成一個**可以賣的 SaaS 服務**，需要哪些**自由開源（FOSS）**構件，以及這些構件各自的定位與限制。

核心結論：

1. **沒有任何單一 FOSS 專案能「一鍵」把 Docker 應用變成可販售的 SaaS。** 一個 SaaS 至少由六個構件疊起來：**租戶自助入口／身份、授權、租戶開通、隔離資料層、計量、計費**。每個構件都有成熟的 FOSS 選擇，但**整合工作必須自己做**。
2. **身分層（B2B 多組織）**已有原生支援：**ZITADEL、Logto、Casdoor** 提供組織（organization）為第一級物件、自助註冊與每組織 SSO；**Keycloak** 自 v24 起加入 Organizations。
3. **計費層**有真正可自架的引擎：**Lago（AGPL-3.0）、Kill Bill（Apache-2.0）** 最成熟；**OpenMeter** 專精計量；**Hyperswitch** 是支付編排而非計費引擎。
4. **隔離資料層**取決於選哪種模型（silo / bridge / pool）。Kubernetes 上可用 **CloudNativePG** 等 Operator 做到「每租戶一資料庫」，或**schemas-per-tenant**（django-tenants / Apartment）與**row-level**（acts_as_tenant / django-multitenant）。
5. **SaaS 起始套件（starter kit）**能省下大量模板工作，但**只有部分同時內建多租戶與計費**；多數小專案其實**不支援**多組織。MakerKit / Supastarter / Laravel Spark 為**商業付費**，非 FOSS。
6. **最重要的取捨**：若你要「一租戶一份實例」（silo）以滿足合規或高價值客戶，成本與維運較高但隔離最強；若要「數百租戶以上」（pool），成本低但必須改應用程式碼、且需處理 noisy neighbor。**這個取捨決定了整條技術堆疊**。

---

## 一、先把「SaaS 生意」拆成可施工的六個構件

把「單租戶 Docker 應用」變成「SaaS」，本質上不是改一行程式，而是補上六個橫向能力。下表是後續章節的地圖。

| # | 構件 | 要解決的問題 | 是否需改應用程式碼 |
|---|---|---|---|
| 1 | **租戶自助入口／身份（Identity）** | 客戶自己註冊、登入、建立組織、邀請同事 | 否（外掛 IdP） |
| 2 | **授權（Authorization）** | 每個角色在每個組織內能做什麼 | 部分（需整合 policy） |
| 3 | **租戶開通（Provisioning）** | 新租戶上線時自動建立資源 | 否（Operator／自動化） |
| 4 | **隔離資料層** | 租戶資料實體或邏輯隔離 | **是**（pool/bridge 需改） |
| 5 | **計量（Metering）** | 記錄用量以計價 | 部分（需埋事件） |
| 6 | **計費（Billing）** | 方案、訂閱、發票、催收 | 否（API 串接） |

其中只有構件 4（pool/bridge 模型）與構件 2、5 的「埋點」需要動到應用；其餘都可在應用**外部**完成。

---

## 二、關鍵決策：三種租戶隔離模型

AWS 的 Well-Architected **SaaS Lens** 把多租戶歸為三種模型，這是整個設計的起點[^awslens]：

| 模型 | 資料隔離 | 每租戶成本 | 典型適用 | 需要改程式碼 |
|---|---|---|---|---|
| **Silo** | 每租戶獨立 DB／容器／VM | 最高 | 受監管產業、高價值或契約要求隔離的客戶 | 否 |
| **Bridge** | 共享應用、**每租戶獨立 schema** | 中 | 想兼顧隔離與成本的中量級 B2B | 通常需要 |
| **Pool** | 共享應用與 DB，以 `tenant_id` 區分 | 最低 | 數百至數千租戶、需跨租戶報表 | **需要** |

```mermaid
flowchart LR
    subgraph Silo["Silo：每租戶一份"]
        A1[容器 A] --> DA[(DB A)]
        A2[容器 B] --> DB2[(DB B)]
    end
    subgraph Bridge["Bridge：共享應用、各租戶 schema"]
        B1[共享應用] --> S1[[schema A]]
        B1 --> S2[[schema B]]
    end
    subgraph Pool["Pool：共享一切"]
        C1[共享應用] --> P[(單一 DB<br/>WHERE tenant_id)]
    end
```

**對「既有 Docker 應用」的實務含意**：若你不想動應用程式碼，**Silo 是唯一可行路線**；Bridge 與 Pool 都要求應用支援 schema 切換或租戶欄位過濾。

---

## 三、六大構件的 FOSS 選項

### 3-1. 構件 1：租戶自助入口／身份（B2B 多組織 IdP）

| 專案 | 授權 | GitHub 星數 | 原生「組織／租戶」自助註冊 | 每組織 SSO/SAML | 狀態 |
|---|---|---|---|---|---|
| **ZITADEL** | AGPL-3.0（SDK 另有 Apache/MIT） | 約 15,700[^zitadel] | ✅ 最佳（Organization 為第一級物件、網域探索、B2B 上線流程） | ✅ | 活躍 |
| **Logto** | MPL-2.0 | 約 15,000[^logto] | ✅（Organizations、邀請、JIT 佈建、組織級 RBAC） | ✅ | 活躍 |
| **Casdoor** | Apache-2.0（`ee/` 另有商業授權） | 約 15,000[^casdoor] | ✅（Organization 為登入第一級欄位，內建 Casbin） | ✅ | 活躍 |
| **Keycloak** | Apache-2.0 | 約 38,100[^keycloak] | 🟡 v24+ 才有 Organizations；自助註冊非原生 | ✅ 成熟 | 活躍（CNCF） |
| **Authentik** | MIT（核心）+ 企業版 | 約 26,500[^authentik] | 🟡 以 schema 隔離為主（偏 MSP／營運者，非 B2B 自助） | ✅ | 活躍 |
| **SuperTokens** | Apache-2.0 核心 + 企業版 | 約 15,300[^supertokens] | 🟡 部分（多為「app」概念；自助組織非原生） | ✅（付費） | 活躍 |
| **Hanko** | AGPL-3.0（前端 MIT） | 約 9,100[^hanko] | 🟡 v3.0 剛加入，**尚未穩定** | ✅ | 活躍（小團隊） |
| **Ory Kratos** | Apache-2.0（**多租戶屬企業版**） | 約 14,000[^orykratos] | ❌ 開源版**僅單租戶** | ❌ 企業版 | 活躍 |
| **FusionAuth** | **專有**（非 FOSS） | 核心未公開[^fusionauth] | ✅ | ✅ | 活躍 |

**選擇建議**：要「客戶自己註冊、建立組織、每組織獨立 SSO」→ **ZITADEL**（最完整）或 **Logto**（MPL-2.0 對商業較友善）。要「最大生態、企業熟悉度」→ **Keycloak**（Organizations 仍在新興階段）。**Ory Kratos 開源版不可用於多租戶**，需付費企業版。

### 3-2. 構件 2：授權（Policy / ReBAC）

| 專案 | 授權 | 星數 | 型態 | 備註 |
|---|---|---|---|---|
| **Casbin** | Apache-2.0 | 約 20,500[^casbin] | 程式庫 | 以「RBAC with Domains」實現多租戶；可嵌入應用 |
| **OpenFGA** | Apache-2.0 | 約 6,200[^openfga] | 服務（Zanzibar ReBAC） | CNCF 專案；可用 store-per-tenant 強隔離 |
| **Cerbos** | Apache-2.0（Hub 付費） | 約 4,700[^cerbos] | 服務（PDP、YAML 政策） | 以屬性與政策作用域做多租戶；較輕量 |
| **Permify** | AGPL-3.0 | 約 6,000[^permify] | 服務（Zanzibar ReBAC） | ⚠️ **已被 FusionAuth 收購**，走向待觀察 |
| **Oso（開源版）** | Apache-2.0 | 約 3,500[^oso] | 程式庫 | 🔴 **已封存（2026-10）**，勿用於新專案 |
| **Warrant** | 曾為開源 | — | — | 🔴 **已被 WorkOS 收購並下線**（2025-11）[^warrant] |

**建議**：需要「關係型權限」（如文件分享、階層式組織）→ **OpenFGA**；需要「簡單政策即程式碼」→ **Cerbos**；只想在自家應用內嵌入 → **Casbin**。

### 3-3. 構件 3：租戶開通與每租戶資料庫（Kubernetes Operator）

若採 **Silo** 並跑在 Kubernetes 上，最成熟的做法是「**用 CRD 描述租戶 → Operator 自動佈建**」。

**資料庫 Operator**：

| 專案 | 授權 | 星數 | 用途 |
|---|---|---|---|
| **CloudNativePG** | Apache-2.0 | 約 9,700[^cnpg] | CNCF Incubating；Postgres 全生命週期（HA、備份、failover），每租戶一個 `Cluster` |
| **Zalando Postgres Operator** | MIT | 約 5,300[^zalando] | 以 Patroni 為基礎，2015 起在 Zalando 生產環境驗證 |
| **Crunchy PGO** | Apache-2.0 | 約 4,500[^crunchy] | 企業級（pgBackRest、pgBouncer、TLS、監控） |
| **Percona XtraDB Cluster Operator** | Apache-2.0 | 約 625[^percona] | MySQL/PXC 多租戶 |

**租戶生命週期 Operator**：

| 專案 | 授權 | 星數 | 用途 |
|---|---|---|---|
| **Capsule** | Apache-2.0 | 約 2,200[^capsule] | 以 Tenant CRD 群組命名空間，強制 RBAC／配額／網路政策 |
| **Stakater Multi-Tenant Operator** | 專有（免費層） | —[^stakater] | Tenant CRD → 命名空間、RBAC、配額、FinOps showback、休眠 |
| **OtterScale Tenant Operator** | Apache-2.0 | 約 3[^otterscale] | 以 `Workspace` CRD 建立命名空間、RBAC、配額、Harbor 整合 |
| **Lynq** | Apache-2.0 | 約 78[^lynq] | **表格驅動**：資料庫一列 = 一整套租戶 K8s 資源；支援分批上線（`maxSkew`） |

**開通流程（Silo）**：SaaS 主控台在資料庫插入一筆租戶記錄 → Operator 建立**命名空間 + DB Cluster + Secret + Ingress** → 應用讀取連線字串即可上線。**Lynq** 是此模式中最貼近「表格驅動開通」的專案；**CloudNativePG** 負責叢集本身。

### 3-4. 構件 4：應用層多租戶函式庫（Bridge／Pool 才需要）

| 專案 | 語言 | 授權 | 星數 | 模型 |
|---|---|---|---|---|
| **django-tenants** | Python/Django | MIT | 約 1,900[^djangotenants] | **Bridge**：PostgreSQL schema-per-tenant，依 hostname 切換 `search_path` |
| **django-multitenant** | Python/Django | MIT | 約 400[^djangomultitenant] | **Pool**：加 `tenant_id` 欄位，為 Citus 規模化設計 |
| **Apartment**（ros-apartment） | Ruby/Rails | MIT | 約 513[^apartment] | **Bridge／Silo**：schema-per-tenant 或 DB-per-tenant，v4 支援 pool-per-tenant |
| **acts_as_tenant** | Ruby/Rails | MIT | 約 1,700[^actsastenant] | **Pool**：以 `default_scope` 加 `tenant_id` 過濾 |

**取捨**：**Apartment** 用於硬隔離（法遵、B2B）；**acts_as_tenant** 用於租戶多、要跨租戶查詢的場景。**這些都必須整合進應用程式碼**，無法套用在「不動程式碼」的既有映像檔上。

### 3-5. 構件 5-6：計量與計費

| 專案 | 授權 | 星數 | 訂閱 | 用量計量 | 發票 | 催收 | 稅務 | 支付閘道 | 備註 |
|---|---|---|---|---|---|---|---|---|---|
| **Lago** | AGPL-3.0 | 約 10,900[^lago] | ✅ | ✅ | ✅ | ✅ | ✅（含 Avalara） | ✅ Stripe／Adyen／GoCardless | 最完整、最活躍 |
| **Kill Bill** | Apache-2.0 | 約 5,900[^killbill] | ✅ | ✅ | ✅ | ✅ | ✅ | ✅（外掛式） | 2010 起，最經戰火考驗 |
| **OpenMeter** | Apache-2.0 | 約 2,500[^openmeter] | ✅ | ✅✅（Kafka+ClickHouse） | 🟡 beta | ❌ | ❌ | 🟡 API-first | **專精計量**，需搭配支付處理 |
| **Meteroid** | AGPL-3.0 | 約 1,400[^meteroid] | ✅ | ✅ | ✅ | ✅ | 🟡 | ✅（Stripe 等） | 全流程，較新 |
| **Flexprice** | AGPL-3.0 + EE | 約 6,900[^flexprice] | ✅ | ✅ | ✅ | 🟡 | 🟡 | ✅ | open core，部分功能需商業授權 |
| **Hyperswitch** | Apache-2.0 | 約 45,900[^hyperswitch] | ❌ | ❌ | ❌ | ✅（復款） | ❌ | ✅✅（120+ PSP） | **支付編排**，非計費引擎 |
| **Lotus** | MIT | 約 1,800[^lotus] | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ | ⚠️ **約 8 個月未發布，疑停滯** |
| **BillaBear** | Fair Core（**非 FOSS**） | 約 760[^billabear] | ✅ | ✅ | ✅ | 🟡 | ✅ | ✅ Stripe | 授權限制競爭，非 OSI 開源 |

**建議組合**：**Lago** 或 **Kill Bill** 作為計費引擎（訂閱＋發票＋催收）；若用量事件量極大，再加 **OpenMeter** 做即時計量；若需多支付通道路由，**Hyperswitch** 與計費引擎搭配，而非取代。

### 3-6. 加碼：SaaS 起始套件（Starter Kits）

若你**願意改寫應用**（而非包裝既有映像檔），起始套件可省下數週模板工作。

| 專案 | 授權 | 星數 | 框架 | 多組織／多租戶 | 內建計費 | 狀態 |
|---|---|---|---|---|---|---|
| **Open SaaS**（Wasp） | MIT | 約 16,500[^opensaas] | React／Node／Prisma | ✅ 團隊＋角色 | ✅ Stripe／Polar／Lemon Squeezy | 活躍 |
| **Next.js SaaS Starter** | MIT | 約 16,300[^nextjssaas] | Next.js＋Drizzle | ✅ Teams＋RBAC | ✅ Stripe | 活躍（Vercel） |
| **Apptension SaaS Boilerplate** | MIT | 約 3,000[^apptension] | React＋Django＋AWS CDK | ✅ **完整多租戶**（邀請、備份還原、SAML/OIDC、2FA） | ✅ dj-stripe | 活躍 |
| **Laravel Jetstream + Cashier** | MIT | 約 6,200[^jetstream] | Laravel／PHP | ✅ Jetstream Teams | ✅ Cashier（Stripe／Paddle） | 活躍 |
| **CMSaasStarter** | MIT | 約 2,400[^cmsaas] | SvelteKit＋Supabase | ❌ | ✅ Stripe | 活躍 |
| **next-forge** | MIT | 約 7,800[^nextforge] | Next.js＋Turborepo | ❌（靠 Clerk） | ✅ Stripe | 活躍（Vercel） |
| **eriktaveras/django-saas-boilerplate** | MIT | 約 253[^eriktav] | Django | ❌（明言單帳號） | ✅ Stripe | 活躍 |
| **SaaS Pegasus（開源版）** | MIT | 約 184[^pegasusoss] | Django | ❌（Pro 版才有） | ❌（Pro 版才有） | 2026 新開源 |
| **MakerKit** | **商業付費** | 私有[^makerkit] | Next.js／Supabase | ✅ | ✅ | 活躍 |
| **Supastarter** | **商業付費** | 私有[^supastarter] | Next.js／Nuxt | ✅ | ✅ | 活躍 |
| **Laravel Spark** | **商業付費** | 未開源[^spark] | Laravel | ✅ 按席位 | ✅ | 走向不明 |

**重點**：**免費且同時具備「多組織 + 計費」**的只有 **Open SaaS**、**Next.js SaaS Starter**、**Apptension**、**Jetstream+Cashier** 這幾個；其餘不是缺多租戶，就是付費。

---

## 四、架構總覽：自建 SaaS 的參考堆疊

```mermaid
flowchart TD
    T[客戶] -->|自助註冊 / 登入| IDP[身份提供者<br/>ZITADEL / Logto / Casdoor]
    IDP -->|token 內含組織| APP[SaaS 主控台 / 應用入口]
    APP -->|授權查詢| AZ[授權引擎<br/>OpenFGA / Cerbos / Casbin]
    APP -->|建立租戶| PROV[租戶開通<br/>Lynq / Operator / Terraform]
    PROV --> NS[K8s 命名空間 / 網路政策<br/>Capsule]
    PROV --> DBOP[每租戶資料庫<br/>CloudNativePG / Zalando]
    APP -->|用量事件| MET[計量<br/>OpenMeter]
    MET --> BILL[計費<br/>Lago / Kill Bill]
    BILL --> PAY[支付編排<br/>Hyperswitch / Stripe]
    NS --> APP1[租戶 A：既有 Docker 映像檔]
    NS --> APP2[租戶 B：既有 Docker 映像檔]
```

**注意**：圖中每個方框都是**獨立可替換**的 FOSS 專案；把它們整合起來的「黏著層」（主控台、開通流程、事件管線）**沒有現成 FOSS 產品**，必須自行開發。這是本調查最重要的落差。

---

## 五、依規模的建議堆疊

### 情境 A：小型 SaaS（Pool 模型，< 100 租戶）

| 層 | 選擇 |
|---|---|
| 應用改造 | 若為 Django → **django-tenants**；若為 Rails → **acts_as_tenant** |
| 資料庫 | 單一 PostgreSQL |
| 計量 | **OpenMeter**（API-first、輕量） |
| 計費 | **Lago** 或直接用 Stripe + 用量同步 |
| 路由 | 應用層依 hostname 對應租戶 |
| 部署 | 單一 K8s 命名空間 / Docker Compose |

### 情境 B：企業 B2B SaaS（Silo／Bridge，< 50 租戶）

| 層 | 選擇 |
|---|---|
| 資料庫 Operator | **CloudNativePG** 或 **Zalando Postgres Operator** |
| 租戶開通 | **Lynq**（表格驅動）或自製 Operator |
| Schema 隔離 | **django-tenants** / **Apartment** |
| 命名空間治理 | **Capsule** |
| 身份 | **ZITADEL**（組織自助 + 每組織 SAML） |
| 計費 | **Lago** 或 **Kill Bill** |

### 情境 C：高規模 SaaS（Pool，數百租戶以上）

| 層 | 選擇 |
|---|---|
| 應用框架 | **django-multitenant**（Citus 相容）或 **acts_as_tenant** |
| 資料庫 | Citus／分散式 PostgreSQL（以 `tenant_id` 分片） |
| 計量 | **OpenMeter**（Kafka + ClickHouse） |
| 計費 | **Meteroid** 或 **Lago**（混合訂閱＋用量） |
| 開通 | **Lynq** 管理每租戶 K8s 資源 |

---

## 六、常見誤區與應排除清單

| 誤區 | 事實 |
|---|---|
| 「用 Coolify／Dokploy 就能開 SaaS 賣」 | 這兩者是**開發者自部署工具**，其「多租戶」多為團隊成員權限，**沒有面向外部客戶的自助註冊與計費** |
| 「Ory Kratos 開源版可以做多租戶」 | **不行**，開源版僅單租戶，多租戶與 SAML 屬企業版[^orykratos] |
| 「FusionAuth 是開源」 | **不是**，核心為專有授權[^fusionauth] |
| 「BillaBear 是開源」 | **不是**，採 Fair Core License，限制競爭[^billabear] |
| 「Oso 可以拿來做授權」 | 開源版**已於 2026-10 封存**[^oso] |
| 「Warrant 可以用」 | **已被 WorkOS 收購並下線**（2025-11）[^warrant] |
| 「Lotus 是 MIT 很香」 | 授權確實是 MIT，但**約 8 個月未發布**，疑已停滯[^lotus] |
| 「Cloud Foundry / OKD 就是現成 SaaS 平台」 | 它們是**多租戶運算底座**，**不含計費與租戶自助入口**，需自建[^awslens] |

---

## 七、實務建議

1. **先決定隔離模型，再選工具。** 若不能改應用程式碼，就只能是 **Silo**；一旦要 Bridge／Pool，就必須接受改寫並選定對應函式庫。
2. **身份與計費優先外購（自架）。** **ZITADEL**（或 Logto）負責 B2B 組織與 SSO，**Lago**（或 Kill Bill）負責訂閱與發票；這兩塊自建成本最高、FOSS 選擇最成熟。
3. **計量與計費分離。** 用量事件用 **OpenMeter** 聚合，方案與收款交給 **Lago／Kill Bill**；需要多支付通道再加 **Hyperswitch**。
4. **授權用 OpenFGA 或 Cerbos，別用已封存的 Oso／Warrant。**
5. **開通自動化是自建重點。** Kubernetes 上以 **CloudNativePG + Capsule + Lynq** 為骨幹；非 K8s 環境則以 Terraform／Docker API 自建佈建流程。
6. **若要「從零寫」而非「包裝既有應用」**，可用 **Open SaaS**、**Next.js SaaS Starter** 或 **Apptension** 起步；它們免費且已含多組織與計費。

**市場空白（本調查最重要的結論）**：**不存在一個完全 FOSS 的「SaaS-in-a-box」，能同時提供「租戶自助註冊 + 每租戶隔離 + 配額 + 計量 + 計費 + 管理後台」。** 最貼近的商業產品（MakerKit、Supastarter、Elestio 類服務）要嘛需付費、要嘛不可自架；FOSS 世界裡，你得到的是**六塊成熟的積木**，而不是一棟房子。整合這六塊的工作量，就是「把 Docker 應用變成 SaaS」的真實成本。

---

## 八、資料可信度說明

本報告所有專案資訊係透過網路擷取（web fetch）取得。**GitHub 星數會隨時間變動**，且不同檢索來源、不同時點可能出現差異（例如同一專案在不同來源可能相差數千星），本報告採「約」值表示，僅供**量級比較**，不應視為精確數字。活躍度判斷同時參考最新 release 與提交時間。**授權欄位請以各專案倉庫／官方文件標示為準**，並特別留意：Ory Kratos（開源版單租戶）、FusionAuth（專有）、BillaBear（Fair Core）、Casdoor 與 SuperTokens（open core，部分目錄另有商業授權）、Flexprice（open core）。凡未能直接查證者，已於行文中保留不確定語氣或標註。

---

## 參考文獻

[^awslens]: Amazon Web Services. (n.d.). *SaaS Lens: AWS Well-Architected Framework*. Retrieved 2026-11-27, from https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html
[^zitadel]: ZITADEL. (n.d.). *ZITADEL* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/zitadel/zitadel
[^logto]: Logto. (n.d.). *Logto* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/logto-io/logto
[^casdoor]: Casdoor. (n.d.). *Casdoor* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/casdoor/casdoor
[^keycloak]: Keycloak. (n.d.). *Keycloak* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/keycloak/keycloak
[^authentik]: Authentik. (n.d.). *authentik* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/goauthentik/authentik
[^supertokens]: SuperTokens. (n.d.). *supertokens-core* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/supertokens/supertokens-core
[^hanko]: Hanko. (n.d.). *Hanko* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/teamhanko/hanko
[^orykratos]: Ory. (n.d.). *Multi-tenancy (Kratos)*. Retrieved 2026-11-27, from https://www.ory.com/docs/kratos/guides/multi-tenancy-multitenant
[^fusionauth]: FusionAuth. (n.d.). *License FAQ*. Retrieved 2026-11-27, from https://fusionauth.io/license-faq
[^casbin]: Apache Software Foundation. (n.d.). *Casbin* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/apache/casbin
[^openfga]: OpenFGA. (n.d.). *Multi-tenant SaaS*. Retrieved 2026-11-27, from https://openfga.dev/docs/use-cases/multi-tenant-saas
[^cerbos]: Cerbos. (n.d.). *Hierarchies and multi-tenancy*. Retrieved 2026-11-27, from https://docs.cerbos.dev/cerbos/latest/recipes/hierarchies-and-multi-tenancy.html
[^permify]: Permify. (n.d.). *Permify* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/Permify/permify
[^oso]: Oso. (n.d.). *oso* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/osohq/oso
[^warrant]: WorkOS. (2024). *WorkOS acquires Warrant*. Retrieved 2026-11-27, from https://workos.com
[^cnpg]: CloudNativePG. (n.d.). *CloudNativePG* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/cloudnative-pg/cloudnative-pg
[^zalando]: Zalando. (n.d.). *Postgres Operator* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/zalando/postgres-operator
[^crunchy]: Crunchy Data. (n.d.). *Postgres Operator (PGO)* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/CrunchyData/postgres-operator
[^percona]: Percona. (n.d.). *Percona XtraDB Cluster Operator* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/percona/percona-xtradb-cluster-operator
[^capsule]: Project Capsule. (n.d.). *Capsule* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/projectcapsule/capsule
[^stakater]: Stakater. (n.d.). *Multi-Tenant Operator*. Retrieved 2026-11-27, from https://docs.stakater.com/mto/main/index.html
[^otterscale]: OtterScale. (n.d.). *tenant-operator* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/otterscale/tenant-operator
[^lynq]: Lynq. (n.d.). *lynq* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/k8s-lynq/lynq
[^djangotenants]: django-tenants. (n.d.). *django-tenants* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/django-tenants/django-tenants
[^djangomultitenant]: Citus Data. (n.d.). *django-multitenant* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/citusdata/django-multitenant
[^apartment]: Rails on Services. (n.d.). *Apartment* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/rails-on-services/apartment
[^actsastenant]: acts_as_tenant. (n.d.). *acts_as_tenant* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/ErwinM/acts_as_tenant
[^lago]: Lago. (n.d.). *Lago* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/getlago/lago
[^killbill]: Kill Bill. (n.d.). *Kill Bill* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/killbill/killbill
[^openmeter]: OpenMeter. (n.d.). *OpenMeter* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/openmeterio/openmeter
[^meteroid]: Meteroid. (n.d.). *Meteroid* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/meteroid-oss/meteroid
[^flexprice]: Flexprice. (n.d.). *Flexprice* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/flexprice/flexprice
[^hyperswitch]: Juspay. (n.d.). *Hyperswitch* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/juspay/hyperswitch
[^lotus]: Lotus. (n.d.). *Lotus* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/uselotus/lotus
[^billabear]: BillaBear. (n.d.). *BillaBear* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/billabear/billabear
[^opensaas]: Wasp. (n.d.). *Open SaaS* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/wasp-lang/open-saas
[^nextjssaas]: Next.js. (n.d.). *SaaS Starter* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/nextjs/saas-starter
[^apptension]: Apptension. (n.d.). *SaaS Boilerplate* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/apptension/saas-boilerplate
[^jetstream]: Laravel. (n.d.). *Jetstream teams feature*. Retrieved 2026-11-27, from https://jetstream.laravel.com/features/teams.html
[^cmsaas]: Critical Moments. (n.d.). *CMSaasStarter* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/CriticalMoments/CMSaasStarter
[^nextforge]: Vercel. (n.d.). *next-forge* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/vercel/next-forge
[^eriktav]: Taveras, E. (n.d.). *django-saas-boilerplate* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/eriktaveras/django-saas-boilerplate
[^pegasusoss]: SaaS Pegasus. (n.d.). *django-boilerplate* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/saaspegasus/django-boilerplate
[^makerkit]: MakerKit. (n.d.). *Pricing and license*. Retrieved 2026-11-27, from https://makerkit.dev/pricing
[^supastarter]: Supastarter. (n.d.). *FAQ*. Retrieved 2026-11-27, from https://supastarter.dev/faq
[^spark]: Laravel. (n.d.). *Laravel Spark*. Retrieved 2026-11-27, from https://spark.laravel.com
