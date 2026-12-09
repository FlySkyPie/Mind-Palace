# Apache DevLake 與 OpenMetadata 能否協同運作？

## 摘要

**可以，但不是透過官方現成的整合套件，而是靠兩者相容的儲存層與 API 間接串接。**

Apache DevLake 是「開發者資料平台」（dev data platform），專門把 GitHub、GitLab、Jenkins、Jira 等 DevOps 工具的資料彙整成 DORA 指標與工程效能儀表板[^devlake-intro]；OpenMetadata 則是「統一中繼資料平台」（unified metadata platform），把資料庫、資料倉儲、資料管線、BI 儀表板等資產的技術與業務中繼資料彙整成知識圖譜，用於資料探索、血緣、治理與品質[^om-what]。

兩者處理的**資料領域幾乎完全不重疊**：一個管「工程流程資料」，一個管「資料資產中繼資料」。因此它們不是競爭對手，而是位於資料平台不同層次的互補工具。然而，截至 2026-12-09，**雙方官方都沒有提供彼此的連接器或外掛**[^om-connectors][^devlake-plugins]，實務上要協同運作，必須自行以資料庫連接器或 API 串接。

---

## 一、背景：兩套系統各自是什麼

### 1.1 Apache DevLake

Apache DevLake 是 Apache 軟體基金會的頂層專案（top-level project），定位為開源的開發者資料平台，用以解決 DevOps 資料碎片化問題[^devlake-intro]。

- **三個核心目標**：跨 SDLC 的統一資料整合、開箱即用的洞察（DORA、Scrum 回顧等）、以及可擴充的自訂能力[^devlake-intro]。
- **架構元件**[^devlake-arch]：

| 元件 | 說明 |
|---|---|
| Config UI | React 網頁介面，用於建立、觸發與除錯 Blueprint（資料管線） |
| API Server | 以 Go 撰寫的主要程式化介面，提供 REST API 與 Swagger UI（`/swagger/index.html`） |
| Runner | 執行管線任務；預設內嵌於 API Server，另有基於 Temporal 的執行器（beta） |
| Database | 儲存中繼資料與蒐集到的資料，支援 MySQL 與 PostgreSQL |
| Plugins | Go 外掛，負責從各 DevOps 工具蒐集與分析資料，編譯進單一 `lake` 執行檔 |
| Dashboards | 官方以 Grafana 作為儀表板工具，隨附預建 JSON 儀表板 |

- **三層 ETL 資料流**[^devlake-arch]：

```mermaid
flowchart LR
  A["DevOps 工具<br/>GitHub / Jira / Jenkins"] -->|REST / GraphQL API| B["Raw Layer<br/>原始 JSON blob"]
  B --> C["Tool Layer<br/>工具專屬關聯式 schema"]
  C --> D["Domain Layer<br/>跨工具統一實體"]
  D --> E["Grafana 儀表板<br/>DORA / Scrum 指標"]
```

- **Domain Layer 涵蓋 7 個領域、40 餘張資料表**，包含議題追蹤（`issues`、`sprints`）、原始碼管理（`repos`、`commits`）、程式碼審查（`pull_requests`）、CI/CD（`cicd_pipelines`、`cicd_deployments`）、程式碼品質（`cq_issues`）、品質保證（`qa_test_cases`）與跨領域實體（`users`、`teams`、`project`）[^devlake-schema]。
- **支援的資料來源**：原始碼管理（GitHub、GitLab、BitBucket、Gitee、Azure DevOps）、議題追蹤（Jira、YouTrack、TAPD、PagerDuty、Opsgenie）、CI/CD（Jenkins、GitHub Actions、GitLab CI、CircleCI、Azure DevOps）、程式碼品質（SonarQube 8.x/9.x）等[^devlake-sources]。
- **社群規模**：GitHub 約 3,200 顆星、854 個 fork，Apache License 2.0，最新版本 `v1.0.3`（2026-11-30 發布）[^devlake-gh][^devlake-release]。

### 1.2 OpenMetadata

OpenMetadata 是開源的統一中繼資料平台，被稱為「AI 的開放情境層」（open context layer for AI），由 Apache Hadoop、Apache Atlas 與 Uber Databook 的創始成員打造[^om-what]。

- **五大核心能力**：情境（Context）、語意（Semantics）、知識圖譜（Knowledge Graph）、記憶（Memory）與活化（Activation，透過 MCP / API / SDK）[^om-what]。
- **架構為 schema-first、API-first**，四個主要元件[^om-arch]：

| 元件 | 說明 |
|---|---|
| JSON Schemas | 700 多個開放 JSON Schema 定義，描述實體、API、設定、事件與關係 |
| REST Server（`openmetadata-service`） | 以 Java（Dropwizard / Jetty）實作的後端，提供 REST API |
| MySQL 8.x | 主要中繼資料儲存資料庫 |
| ElasticSearch 7.x | 索引中繼資料以支援搜尋與語意搜尋 |

- **資料流**：蒐集（150 多個連接器）→ 正規化（開放 schema）→ 連結（知識圖譜）→ 治理（政策、品質、資料合約）→ 活化（MCP、API、SDK）[^om-what]。
- **擷取框架**：以 Python 撰寫的模組化系統（PyPI 套件 `openmetadata-ingestion`），採拓撲式執行模型，連接來源後轉譯為標準 schema 並透過 REST API 推送至伺服器，支援排程化的擷取管線[^om-arch]。
- **API 形式**：主要為 REST API，路徑樣式如 `/api/v1/tables`、`/api/v1/dashboards`、`/api/v1/pipelines`，並提供搜尋 API `/api/v1/search/query`；**本身不提供原生 GraphQL API**，但有「GraphQL 連接器」可用來從外部 GraphQL 伺服器擷取資料[^om-api]。
- **連接器分類**包含資料庫、儀表板、管線、訊息、ML 模型、儲存、搜尋與中繼資料（Metadata）等 150 多個連接器[^om-connectors]。
- **社群規模**：GitHub 約 16,000 顆星、約 2,600 個 fork，Apache License 2.0，最新版本 `2.1.1-release`（2026-11-24 發布）[^om-gh][^om-release]。

---

## 二、核心問題：兩者能否協同運作？

### 2.1 官方整合：不存在

截至 2026-12-09 的查證結果：

- **OpenMetadata 沒有 DevLake 連接器。** OpenMetadata 的「Metadata」服務類連接器僅有三個：**AlationSink、Amundsen、Atlas**，全部為 PROD 狀態，清單中完全沒有 DevLake[^om-metadata-connectors]。
- **DevLake 沒有 OpenMetadata 外掛。** DevLake 的外掛清單為 GitHub、GitLab、Jenkins、Jira、SonarQube、BitBucket、Azure DevOps、CircleCI 等，並無 OpenMetadata 外掛[^devlake-plugins]。
- **DevLake 不支援 OpenLineage。** 在 DevLake 官方文件與 GitHub 儲存庫（程式碼、issue、PR）中搜尋「OpenLineage」均無結果，DevLake 既非 OpenLineage 的消費者也不是生產者[^devlake-openlineage]。
- **DevLake 沒有資料目錄或中繼資料匯出功能。** 沒有任何機制可把計算出的指標或 Domain Layer 資料匯出到外部目錄（如 Atlas、DataHub、Amundsen）。唯一相關的轉換機制是已於 2026-08-31 棄用的 dbt 外掛，以及可增刪欄位與匯入 CSV 的 customize 外掛[^devlake-openlineage]。

在 GitHub、Reddit、Hacker News 上搜尋同時提及兩者的文章、issue 或討論，均未找到實質結果，顯示這是社群中尚未被正式處理的整合缺口[^search-null]。

### 2.2 領域重疊分析

兩者的資料來源與產出幾乎沒有交集，這正是它們能互補的原因[^devlake-sources][^om-connectors]：

| 能力 | DevLake | OpenMetadata |
|---|---|---|
| DORA 指標 / 工程效能 | ✅ 內建儀表板 | ❌ |
| Git / SCM 資料（GitHub、GitLab） | ✅ 擷取並計算指標 | ❌ 無 git 連接器 |
| CI/CD（Jenkins、CircleCI） | ✅ 擷取並計算指標 | ❌ |
| 議題追蹤（Jira 等） | ✅ | ❌ |
| 資料庫 schema / 資料表 | ❌ | ✅ 50 多種連接器 |
| 資料倉儲（Snowflake、BigQuery） | ❌ | ✅ |
| 資料管線血緣（Airflow、dbt） | ❌ | ✅ |
| BI 儀表板中繼資料（Tableau、Power BI） | ❌ | ✅ |
| 資料品質與剖析 | ❌ | ✅ |
| 業務詞彙表與治理 | ❌ | ✅ |

---

## 三、可行的協同運作模式

雖然沒有官方整合，但因為**兩者都支援 MySQL**，且 DevLake 的 Domain Layer schema 有完整公開文件，因此存在以下幾種實務可行的串接路徑[^devlake-release][^om-arch][^devlake-schema]。

### 模式 A：以 OpenMetadata 的原生資料庫連接器目錄化 DevLake 的 Domain Layer

最直接、零客製的做法。DevLake 將處理後的資料存放於 MySQL 或 PostgreSQL[^devlake-arch]，而 OpenMetadata 原生支援 MySQL 與 PostgreSQL 連接器[^om-connectors]。

```mermaid
flowchart LR
  A["DevOps 工具<br/>GitHub / Jira / Jenkins"] --> B["Apache DevLake<br/>Domain Layer"]
  B -->|MySQL / PostgreSQL| C["OpenMetadata<br/>資料庫連接器"]
  C --> D["資料目錄<br/>血緣 / 詞彙表 / 治理"]
  B --> E["Grafana<br/>DORA 儀表板"]
```

作業要點：

1. 在 OpenMetadata 中建立一個指向 DevLake 資料庫的 MySQL 或 PostgreSQL 服務。
2. 由於 DevLake Domain Layer 是**有完整文件**的關聯式 schema（40 餘張表，含欄位型別、主鍵、外鍵與說明）[^devlake-schema]，可直接作為連接器的擷取目標。
3. 可進一步為工程指標表加上業務詞彙表、擁有者、標籤與資料品質測試，讓工程資料具備與其他資料資產同等的治理水準。
4. 限制：DevLake 的 Domain Layer 是衍生資料（derived data），其血緣上游是 DevOps 工具的 API，而非其他資料庫；OpenMetadata 無法自動推斷這層血緣，需人工以 OpenMetadata 的血緣 API 補登[^devlake-arch]。

### 模式 B：以 OpenMetadata 作為 DevLake 輸出資料的治理與探索層

若組織同時有「資料團隊」與「工程團隊」，可讓 OpenMetadata 負責資料側的目錄與治理，DevLake 負責工程側的效能分析。模式 A 是此模式的技術實作方式；差別在於此模式強調**組織分工**：OpenMetadata 服務資料分析師與資料治理人員，DevLake 服務工程主管與開源維護者[^devlake-intro][^om-what]。

### 模式 C：透過 REST API 雙向整合（需自行開發）

兩者都提供 REST API，理論上可自行撰寫橋接服務[^devlake-arch][^om-api]：

- DevLake 提供 REST API（Swagger 文件位於 `/swagger/index.html`），可程式化控制 blueprint、pipeline、task、project 與資料來源連線[^devlake-arch]。
- OpenMetadata 提供 REST API（`/api/v1/<entities>`）與 SDK，可建立與更新實體、血緣與品質結果[^om-api]。

可開發一個中介服務，讀取 DevLake 的 API 或資料庫，再透過 OpenMetadata 的 REST API 寫入自訂實體或血緣關係。然而這需要自行維護，且**兩造就此整合並無官方支援**，升級時可能面臨破壞性變更[^devlake-release][^om-release]。

### 模式 D：共用以 OpenLineage 為基礎的血緣鏈（目前不可行）

OpenLineage 是資料管線血緣的開放標準，OpenMetadata 支援 OpenLineage 管線連接器（PROD 狀態）[^om-connectors]。但 DevLake **不支援 OpenLineage**，因此無法自動產生跨工具的血緣事件[^devlake-openlineage]。此路徑目前不可行，除非社群未來為 DevLake 加入 OpenLineage 輸出。

---

## 四、對照總表

| 面向 | 結論 |
|---|---|
| 是否直接競爭？ | **否**，資料領域幾乎完全不重疊 |
| 是否互補？ | **是**，理論與實務上皆然 |
| 是否有官方整合？ | **否**，雙方都沒有彼此的連接器或外掛 |
| 社群是否討論過整合？ | **未發現**實質討論 |
| 最簡單的協同方式 | 用 OpenMetadata 原生 MySQL / PostgreSQL 連接器擷取 DevLake Domain Layer |
| 是否能自動取得血緣？ | **否**，DevLake 不產生 OpenLineage，血緣需手動補登 |
| 客製整合可行性 | 可行，兩者皆有 REST API，但需自行開發與維護 |
| 共同技術基礎 | 皆為 Apache License 2.0、皆支援 MySQL |

---

## 五、結論與建議

1. **兩者可以協同運作，但目前只能靠「資料庫連接器」這種鬆散耦合的方式。** 由於 DevLake 的輸出是標準的 MySQL / PostgreSQL 資料表，而 OpenMetadata 原生支援這兩種資料庫，因此「用 OpenMetadata 目錄化 DevLake 的 Domain Layer」是現階段最務實、零客製的整合路徑[^devlake-arch][^om-connectors][^devlake-schema]。
2. **不要期待自動化血緣。** DevLake 不輸出 OpenLineage，OpenMetadata 也無 DevLake 連接器，因此從 DevOps 工具到工程指標表再到下游消費者的完整血緣鏈，必須人工維護或自行開發[^devlake-openlineage][^om-metadata-connectors]。
3. **評估組織需求再決定整合深度。** 若需求只是「讓工程指標資料被資料目錄收錄」，模式 A 已足夠；若需要跨團隊的統一治理與血緣，才值得投入模式 C 的客製開發。
4. **留意升級風險。** 兩者都在積極發布新版本（DevLake `v1.0.3` 於 2026-11-30、OpenMetadata `2.1.1-release` 於 2026-11-24），由於沒有官方整合契約，自建橋接層在升級時需特別驗證相容性[^devlake-release][^om-release]。

> **研究限制聲明**：本次查證未能找到任何官方文件、GitHub issue、PR 或部落格文章明確說明 DevLake 與 OpenMetadata 的整合方式。第二、三節所述的協同模式，是基於兩者公開的架構文件與連接器清單所做的**推論**，並非官方認可的做法。實際導入前應自行進行概念驗證（PoC）。

---

## 參考文獻

[^devlake-intro]: Apache Software Foundation. (n.d.). Introduction. In *Apache DevLake Documentation*. Retrieved 2026-12-09, from https://devlake.apache.org/docs/Overview/Introduction

[^devlake-arch]: Apache Software Foundation. (n.d.). Architecture. In *Apache DevLake Documentation*. Retrieved 2026-12-09, from https://devlake.apache.org/docs/Overview/Architecture

[^devlake-sources]: Apache Software Foundation. (n.d.). Supported data sources. In *Apache DevLake Documentation*. Retrieved 2026-12-09, from https://devlake.apache.org/docs/Overview/SupportedDataSources

[^devlake-schema]: Apache Software Foundation. (n.d.). Domain layer schema. In *Apache DevLake Documentation*. Retrieved 2026-12-09, from https://devlake.apache.org/docs/DataModels/DevLakeDomainLayerSchema

[^devlake-plugins]: Apache Software Foundation. (n.d.). Plugins. In *Apache DevLake Documentation*. Retrieved 2026-12-09, from https://devlake.apache.org/docs/Plugins/

[^devlake-openlineage]: Apache Software Foundation. (n.d.). dbt plugin. In *Apache DevLake Documentation*. Retrieved 2026-12-09, from https://devlake.apache.org/docs/Plugins/dbt

[^devlake-gh]: Apache Software Foundation. (n.d.). *apache/devlake* [Source code repository]. GitHub. Retrieved 2026-12-09, from https://github.com/apache/devlake

[^devlake-release]: Apache Software Foundation. (2026, November 30). *v1.0.3* [Software release]. GitHub. Retrieved 2026-12-09, from https://github.com/apache/devlake/releases/latest

[^om-what]: OpenMetadata. (n.d.). *OpenMetadata — The open context layer for AI*. Retrieved 2026-12-09, from https://open-metadata.org/

[^om-arch]: OpenMetadata. (n.d.). Architecture. In *OpenMetadata Documentation*. Retrieved 2026-12-09, from https://docs.open-metadata.org/latest/developers/architecture

[^om-api]: OpenMetadata. (n.d.). APIs. In *OpenMetadata Documentation*. Retrieved 2026-12-09, from https://docs.open-metadata.org/latest/api-reference/main-concepts/metadata-standard/apis

[^om-connectors]: OpenMetadata. (n.d.). Connectors. In *OpenMetadata Documentation*. Retrieved 2026-12-09, from https://docs.open-metadata.org/latest/connectors

[^om-metadata-connectors]: OpenMetadata. (n.d.). Metadata services. In *OpenMetadata Documentation*. Retrieved 2026-12-09, from https://docs.open-metadata.org/latest/connectors/metadata

[^om-gh]: OpenMetadata. (n.d.). *open-metadata/OpenMetadata* [Source code repository]. GitHub. Retrieved 2026-12-09, from https://github.com/open-metadata/OpenMetadata

[^om-release]: OpenMetadata. (2026, November 24). *2.1.1-release* [Software release]. GitHub. Retrieved 2026-12-09, from https://github.com/open-metadata/OpenMetadata/releases/latest

[^search-null]: GitHub, Reddit, and Hacker News keyword searches for "DevLake" combined with "OpenMetadata". Retrieved 2026-12-09, from https://github.com/search?q=devlake+openmetadata&type=issues and https://www.reddit.com/search/?q=DevLake+OpenMetadata
