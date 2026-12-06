# OpenMetadata 中資料資產與 Glossary 的關聯實務：從人工點選到宣告式自動化

> 撰寫日期：2026-12-06
> 研究問題：在 OpenMetadata 這套資料目錄系統中，某個資料實例（一張資料表、一個欄位，或物件儲存上的一個檔案路徑）要如何與 Glossary（業務詞彙表）建立關聯？實務上除了人工逐一標記之外，有哪些可規模化的做法？人工標籤是否真的不切實際？
>
> 本報告為獨立文件，不假設讀者具備 OpenMetadata 或資料工程的背景知識。第 0 節先解釋所有會用到的專有名詞，之後各節首次出現時也會再補一句說明。

---

## 0. 名詞解釋（第一次接觸請先讀這節）

以下名詞在本報告中反覆出現，先集中說明。讀者若已熟悉可略過。

### 0.1 資料目錄與 metadata

| 名詞 | 英文 | 白話說明 |
|---|---|---|
| 資料目錄 | data catalog | 集中登錄「公司有哪些資料、長什麼樣、誰負責、代表什麼意思」的系統。類似圖書館的館藏目錄，只是館藏換成資料。 |
| 中介資料 | metadata | 「描述資料的資料」。例如某張表叫什麼名字、有哪些欄位、欄位型別是什麼、誰是擁有者。資料目錄本身就是在管理中介資料。 |
| 實體 | entity | 目錄中被登錄的一個物件，例如一張資料表、一個欄位、一份儀表板。本報告也會用「資產」（asset）稱呼它。 |
| 資料表 / 欄位 | table / column | 關聯式資料庫中的表與其欄位。 |
| 血緣 | lineage | 資料從上游到下游的流動關係，例如「A 表經過某支排程變成 B 表」。 |
| 領域 / 等級 | domain / tier | 治理用的分類方式：領域是業務分組（例如「行銷」），等級是重要性分級（例如 Tier 1 為核心資料）。 |

### 0.2 治理相關

| 名詞 | 英文 | 白話說明 |
|---|---|---|
| 業務詞彙表 | Glossary | 公司內部業務名詞的權威定義集合，例如「客戶」「月營收」。目的是讓工程師與業務講同一種語言。 |
| 詞彙 | Glossary Term | Glossary 底下的一個詞條，例如「月經常性收入」。可階層化，例如「客戶」底下再分「忠誠客戶」「新客戶」。 |
| 分類 / 標籤 | Classification / Tag | 另一套標記體系，偏向技術或合規用途，例如 `PII.Sensitive` 代表「敏感的個人可識別資訊」。 |
| 個人可識別資訊 | PII (Personally Identifiable Information) | 可單獨或組合識別出特定個人的資料，例如姓名、身分證號、信用卡號。 |
| 完整限定名稱 | FQN (Fully Qualified Name) | 用點號串起階層的完整名稱，例如 `Test_Glossary.term_two.nested_term`。可視為該物件在目錄中的「唯一身分證字串」，自動化設定時要填的就是這個字串。 |
| 傳播 | propagation | 某處的標記自動擴散到相關物件。例如詞彙上綁了合規標籤，套用詞彙時合規標籤也跟著套上。 |
| 已棄用 | deprecated | 官方標示「未來將移除、不再修缺陷」的功能，通常會註明預計移除的版本。 |

### 0.3 工具與技術

| 名詞 | 英文 | 白話說明 |
|---|---|---|
| dbt | data build tool | 一套資料轉換工具。使用者用 SQL 寫資料模型，用 YAML 檔描述模型的欄位與測試，執行後會產生資料表。 |
| `schema.yml` | — | dbt 專案中描述模型結構的 YAML 檔。本報告提到的自動化關聯，就是把詞彙寫在這個檔案裡。 |
| `manifest.json` | — | dbt 執行後自動產生的中繼檔案，記錄所有模型、欄位與附加的 metadata。 |
| 擷取 / 匯入 | ingestion | 把外部系統的中介資料抓進目錄的過程。 |
| 連接器 | connector | 負責與某種外部系統（MySQL、S3、dbt 等）溝通的模組。 |
| 程式介面 | API (Application Programming Interface) | 讓程式互相呼叫的介面。 |
| 端點 | endpoint | API 的一個網址路徑，例如 `/api/v1/tables/{id}`。 |
| JSON Patch | RFC 6902 | 一種標準的 JSON 局部修改格式，用「操作、路徑、值」三元組描述變更，例如把某欄位的標籤陣列加一項。 |
| 軟體開發套件 | SDK | 官方提供的程式庫，把 API 呼叫包裝成函式，例如 Python SDK。 |
| 模型上下文協定 | MCP (Model Context Protocol) | 一套讓 AI 助手能呼叫外部工具的協定。 |
| AI 代理 | Agent | 能自行規劃步驟、呼叫工具來完成任務的 AI 程式。 |
| 使用者介面 | UI | 網頁操作畫面。 |
| 物件儲存 | S3 / GCS / Azure Blob | 雲端的檔案儲存服務。 |
| 桶 / 容器 | bucket / container | 物件儲存中存放檔案的頂層單位。OpenMetadata 以「Container」這個實體來表示它。 |
| 宣告式 | declarative | 描述「要什麼結果」而不是「逐步怎麼做」。相對詞是命令式（imperative，逐步指示）。 |
| 重建索引 | reindex | 重新產生搜尋用的索引，讓變更反映到搜尋結果。 |
| 基準做法 | baseline | 最低限度、最先能用的做法。 |

### 0.4 本報告的主角：OpenMetadata

OpenMetadata 是一套開源的資料目錄與中介資料管理平台，涵蓋資料探索、資料血緣、資料品質與治理（Glossary、分類標籤、領域）等能力。專案以 Apache License 2.0 釋出，GitHub 上約 1.6 萬顆星，最新釋出為 2.1.1[^repo]。

其中 Glossary 屬於「治理」子系統。需特別注意：**Glossary（業務詞彙表）與 Classification（分類標籤）是兩套並存但相關聯的概念**，例如 `PII.Sensitive` 屬於分類標籤，而「月營收」屬於詞彙[^glossary-assets]。本報告談的是前者（詞彙），但兩者在資料結構上是同一種東西，這是理解後續所有做法的關鍵（見第 2 節）。

---

## 1. 摘要（TL;DR）

OpenMetadata 的 Glossary 關聯**沒有單一的「自動對應」魔法按鈕**。它提供的是**同一套底層資料結構（`TagLabel`）搭配多個不同的寫入通道**。實務上要規模化，靠的是把關聯寫在「上游的宣告式來源」，而不是在網頁介面裡逐一點選。

可用的通道依「規模化程度」排序大致如下：

1. **dbt 的 `schema.yml` 宣告**（最推薦的規模化路徑）——在 YAML 檔寫一次，之後每次資料擷取（ingestion）都自動套用。
2. **程式介面（REST API）與 Python SDK**——用腳本批次寫入，適合自建資料流程。
3. **欄位批次操作（Column Bulk Operations，依欄位名稱跨表批次）**——網頁介面內建的批次功能，但**已標記為 deprecated，2.2 版將移除**。
4. **AI 代理（MCP）**——由 AI 讀懂欄位語意後，代為建立關聯。
5. **網頁介面的 Assets 分頁（Add > Assets）**——人工通道，是基準做法，不是終局方案。
6. **CSV 匯入**——只能建立詞彙本身，**不能指派資料資產**。

換句話說，「人工標籤不切實際」的判斷是對的；但解法不是等 OpenMetadata 長出自動對應功能，而是**把關聯來源往前推到 dbt 專案、資料契約或自家資料流程**。

---

## 2. 核心資料模型：詞彙其實就是一種標籤

理解所有實務做法的關鍵，是知道 OpenMetadata 把「分類標籤」與「詞彙表詞彙」**統一存成同一種結構 `TagLabel`**（標籤標記），只靠一個 `source`（來源）欄位區分[^taglabel][^columns-api]：

```yaml
TagLabel:
  required: [labelType, source, state, tagFQN]
  properties:
    tagFQN:      string   # 完整限定名稱，例如 "PII.Sensitive" 或 "Test_Glossary.term_one"
    source:      string   # 來源，只能是 "Classification"（分類標籤）或 "Glossary"（詞彙）
    labelType:   string   # 標記方式，見下方說明
    state:       string   # 狀態，只能是 "Suggested"（建議）或 "Confirmed"（已確認）
    description: string
    displayName: string
```

其中 `labelType`（標記方式）的語意為[^taglabel]：

- `Manual`（人工）：由**人**套用。
- `Derived`（推導）：由**關聯推導**而來，例如欄位從所屬資料表繼承詞彙。
- `Propagated`（傳播）：由**血緣上游**傳播而來，即資料從上游流到下游時標記跟著走。
- `Automated`（自動）：由**工具**判定，例如自動分類器判斷某欄位含個資。
- `Generated`（產生）：由系統產生。

這個設計有兩個重要後果：

1. **任何可以掛標籤的實體，就能掛詞彙。** 不需要為 Glossary 另外開一條專屬的關聯介面。
2. **「誰套用的」是可稽核的。** 人工、推導、血緣傳播、工具判定在資料層是可區分的，因此自動化標記不會污染人工標記的語意。

詞彙的 FQN 以「Glossary 名稱 + 階層路徑」組成，例如 `Test_Glossary.term_two.nested_term.more_nested_term`。**自動化設定時要填的就是這個字串**[^dbt-glossary]。

```mermaid
graph TD
    A["Glossary（詞彙表）"] --> B["GlossaryTerm（詞彙）"]
    B --> C["FQN: Test_Glossary.term_one"]
    C -->|"以 TagLabel 形式套用<br/>source = Glossary"| D["Table（資料表）"]
    C -->|"以 TagLabel 形式套用<br/>source = Glossary"| E["Column（欄位）"]
    C -->|"以 TagLabel 形式套用<br/>source = Glossary"| F["Container（物件儲存路徑）"]
    C -->|"詞彙附帶的分類標籤會傳播"| G["Classification Tags<br/>例如 PII.Sensitive"]
    G -.->|自動套用至同一資產| D
```

---

## 3. 實務做法逐項拆解

### 3.1 網頁介面人工通道：Assets 分頁（基準做法）

官方文件描述的標準流程是[^glossary-assets]：

> 「在 **Glossary Term > Assets Tab**（詞彙的資產分頁）中，所有與該詞彙關聯的資產都會顯示。這些資料資產會再依 Tables、Topics、Dashboards 等分組。」

> 「你可以透過 **Add > Assets** 新增更多資產。可以依類型搜尋與篩選資產，選取後點 **Save**。」

技術細節值得注意：

- **每個資產是獨立的一次變更**：各自有自己的版本號、最後修改者與變更事件。
- **逐資產檢查權限**：沒有編輯權的資產會被回報原因，其餘資產仍會被加入。
- **處於審核流程中的資產**會被標為 `Pending approval`（待審核）。
- **選取欄位時，實際上是透過其資料表儲存**。
- **若詞彙帶來的標籤與資產既有標籤互斥**（mutually exclusive，指同組標籤只能擇一），該資產會被拒絕。

限制：**一次處理一個詞彙，且要透過搜尋框手動挑選資產**。這正是「人工標籤」的來源，也是規模化痛點所在。

另有一個管理員可開啟的規則：**「Tables can only have a single Glossary Term」**（一張表只能有一個詞彙，預設關閉）。開啟後一張表只能掛一個詞彙；此規則作用在資料表層級，不限制欄位各自掛詞彙[^data-asset-rules]。

### 3.2 宣告式通道：dbt 的 `schema.yml`（規模化的正解）

這是 OpenMetadata **最主要、也最實務的自動化關聯機制**。做法是把詞彙的 FQN 寫在 dbt 專案的 `schema.yml` 檔裡，分為 model（模型，即資料表）層與 column（欄位）層[^dbt-glossary]。

**模型（資料表）層：**

```yaml
models:
  - name: customers
    meta:
      openmetadata:
        glossary: [
          'Test_Glossary.term_one',
          'Test_Glossary.term_two.nested_term.more_nested_term',
        ]
    description: This table has basic information about a customer...
    columns:
      - name: customer_id
        description: This is a unique identifier for a customer
        tests:
          - unique
          - not_null
```

**欄位層：**

```yaml
models:
  - name: customers
    meta:
      openmetadata:
        glossary: [
          'Test_Glossary.term_one',
          'Test_Glossary.term_two.nested_term.more_nested_term',
        ]
    columns:
      - name: customer_id
        description: This is a unique identifier for a customer
        meta:
          openmetadata:
            glossary: [
              'Test_Glossary.term_two.nested_term'
            ]
        tests:
          - unique
          - not_null
```

**運作流程：**

1. 使用者先確認詞彙**已存在**於 OpenMetadata（資料擷取**不會**自動建立詞彙）。
2. 執行 dbt，產生 `manifest.json`；詞彙 FQN 會被嵌入 `config.meta.openmetadata.glossary`（模型層）或 `columns.<欄位名>.meta.openmetadata.glossary`（欄位層）。
3. OpenMetadata 的 dbt 資料擷取流程讀取 `manifest.json`，依 FQN 找到對應詞彙，把 `TagLabel`（`source = Glossary`）套到對應的資料表或欄位上。

```mermaid
sequenceDiagram
    participant Dev as 資料工程師
    participant DBT as dbt 專案
    participant MF as manifest.json
    participant OM as OpenMetadata 擷取流程
    participant API as OpenMetadata 介面
    Dev->>DBT: 在 schema.yml 寫 meta.openmetadata.glossary
    DBT->>MF: 執行 dbt，產生 manifest.json（含 FQN）
    OM->>MF: 讀取 manifest.json
    OM->>API: 依 FQN 查詢詞彙是否存在
    API-->>OM: 回傳 GlossaryTerm
    OM->>API: 更新資料表／欄位，加入 TagLabel（來源為 Glossary）
    API-->>OM: 完成
```

**這個做法的意義**：關聯成為「資料模型定義的一部分」，與資料表結構一起版控、一起做程式碼審查。新增一張表時，欄位語意與詞彙對應在同一份 `schema.yml` 裡被宣告，**不需要任何人回頭進網頁介面補標**。這是回答「人工標籤不切實際」最直接的答案。

### 3.3 腳本通道：程式介面的局部修改與批次端點

若沒有使用 dbt，或需要對既有資產補標，可以走程式介面。

**（a）單一實體的 JSON Patch（RFC 6902）**

對 `/api/v1/tables/{id}` 之類的端點送出局部修改，值就是一個 `TagLabel`[^columns-api]：

```json
[
  {
    "op": "add",
    "path": "/columns/0/tags/-",
    "value": {
      "tagFQN": "BusinessGlossary.MonthlyRecurringRevenue",
      "source": "Glossary",
      "labelType": "Manual",
      "state": "Confirmed"
    }
  }
]
```

**（b）欄位批次更新**

欄位介面（Columns API）提供專門的批次端點[^columns-api]：

| 路徑 | 方法 | 用途 |
|---|---|---|
| `/v1/columns/bulk-update-async` | POST | 非同步批次更新欄位（回傳任務編號，透過 WebSocket 追蹤進度） |
| `/v1/columns/bulk-update-preview` | POST | 同上但為試跑（dry-run），回傳變更前後差異 |
| `/v1/columns/name/{fqn}?entityType=table` | PUT | 更新單一欄位 |
| `/v1/columns/import?dryRun=true` | POST | 由 CSV 匯入欄位中介資料（同步） |
| `/v1/columns/import-async` | POST | 由 CSV 匯入欄位中介資料（非同步） |
| `/v1/columns/export` | GET | 匯出欄位清單為 CSV |

批次請求支援兩種模式[^columns-api]：

- **搜尋模式**：給定欄位名稱加上篩選條件（實體型別、服務名、資料庫名、結構名、領域編號），符合的欄位全部一起改。
- **明確模式**：提供一組更新項目，逐項指定欄位的 FQN 與實體型別。

批次請求中的 `tags: TagLabel[]` 欄位即用來寫入詞彙[^columns-api]。

**（c）Python SDK**

官方 Python 套件提供 `OMetaPatchMixin`（局部修改混入類），內含 `patch_tags()`、`patch_column_tags()`、`patch_column_tag()`、`update_column_tags()` 等方法，接受 `TagLabel` 物件，以 `source="Glossary"` 表示詞彙關聯[^columns-api]。

> 註：此段介面細節來自第三方 OpenAPI 鏡像（artifacts.apis.io）與官方介面文件的綜合；`TagLabel` 的欄位定義已與官方結構定義檔交叉比對一致。批次端點的完整請求格式建議以自己部署版本的 OpenAPI 文件（`/swagger` 或 `/api/v1/openapi.yaml`）為最終依據。

### 3.4 網頁介面批次通道：欄位批次操作（已棄用）

OpenMetadata 的網頁介面內建「Column Bulk Operations（欄位批次操作）」，**依欄位名稱跨表分組**：所有同名欄位（例如散落在 MySQL、PostgreSQL、Snowflake、資料湖、搜尋索引裡的 `customer_id`）被視為同一組，一次編輯、全體生效[^column-bulk]。

官方文件明確列出支援的更新內容[^column-bulk]：

> - **Tags and classifications**：套用 PII、Sensitive 等治理標籤。
> - **Glossary terms**：把欄位連到業務概念。

這正是「依欄位名稱批次掛詞彙」在網頁介面裡的答案。但必須注意[^column-bulk]：

> **Deprecated**：Column Bulk Operations 已棄用，將於 2.2 移除。在此之前仍可用，但回報的缺陷不會修復。

因此**不應把它當成中長期方案**；長期應轉向 dbt 宣告或腳本通道。

### 3.5 AI 通道：讓代理讀懂語意後代為建立關聯

OpenMetadata 內建 MCP Server（**預設已安裝啟用**，無需額外安裝步驟），支援 OAuth 2.0 或個人存取權杖認證[^mcp]。

與 Glossary 關聯直接相關的工具[^mcp]：

| 工具 | 類型 | 說明 |
|---|---|---|
| `search_metadata` | 讀 | 依關鍵字找資料資產與業務詞彙 |
| `semantic_search` | 讀 | 向量搜尋，用於「不知道確切名稱」的探索式查詢 |
| `find_context` | 讀 | 語意搜尋公司知識層（詞彙定義、指標定義、Context Center 文章），回傳定義與候選資料資產 |
| `get_concept_context` | 讀 | 把一個詞彙解析成目錄所知的一切：定義、本體屬性、被標記的資產與欄位、欄位統計與樣本值、相關指標 |
| `find_by_tag` | 讀 | 找出所有被某分類標籤或詞彙標記的實體 |
| `patch_entity` | 寫 | 以 JSON Patch 更新既有實體（**建立關聯的寫入通道**） |
| `create_entity` | 寫 | 建立新實體（含詞彙表與詞彙） |
| `describe_entity_type` | 讀 | 查詢某實體型別可接受的屬性 |

`patch_entity` 的參數為實體型別、FQN、以及 JSON Patch 字串；文件建議先用 `get_entity_details` 取得現狀再構造修改內容[^mcp]。

這條路的意義：**「人工標籤」可以被「代理提案 + 人審」取代**。代理透過語意搜尋讀懂欄位語意，再寫入關聯；而 `labelType`（標記方式）與 `state`（狀態）欄位讓這些關聯可被標為建議或工具判定，與人工標記區分。

此外，Context Center（公司知識中心，2.0 引入、2.1 擴充）提供 **Articles（文章）/ Memories（記憶片段）/ Documents（文件）** 三種知識型別。上傳的文件（PDF、CSV、Markdown、文字、圖片）會被解析、抽取問答註記，並可透過 `company_context` 工具被 AI 助手取用；官方部落格提到可以「把代理指向這些上傳文件，用來產生記憶片段與詞彙」[^context-center]。這是一條**由文件反向生成詞彙**的路徑，但需注意：文件本身在文件中並未描述帶有詞彙欄位，**文章**才有明確的屬性面板可掛詞彙、標籤與關聯資料資產[^context-center]。

### 3.6 CSV 匯入：只能建詞彙，不能綁資產

Glossary 支援 CSV 匯入／匯出，欄位如下[^glossary-import]：

| 欄位 | 必填 | 說明 |
|---|---|---|
| `parent` | 否 | 以點號路徑定義階層，例如 `Banking.Account.Savings Account`；留空則建於根層 |
| `name` | **是** | 詞彙名稱 |
| `displayName` | 否 | 顯示名稱 |
| `description` | **是** | 描述 |
| `synonyms` | 否 | 同義詞，以分號分隔，例如 `Client;Shopper;Purchaser` |
| `relatedTerms` | 否 | 以點號階層路徑表示，多個以分號分隔；被引用的詞彙必須已存在 |
| `references` | 否 | 外部引用，格式為「名稱;網址;名稱;網址」 |
| `tags` | 否 | 以點號路徑表示的標籤，多個以分號分隔；標籤必須已存在 |

**關鍵限制：CSV 沒有指派資料資產的欄位。** 它只能匯入詞彙本身的資訊（含階層、同義詞、關聯詞、引用、標籤）。資產關聯必須在匯入之後另循網頁介面、程式介面或 dbt 通道完成[^glossary-import][^glossary-assets]。

CSV 的價值在於**快速建立大量詞彙骨架**（含階層與同義詞），這是自動化關聯的前置作業。

### 3.7 檔案與物件儲存：Container 實體

若問題中的「檔案」指的是物件儲存（例如 AWS S3、Google Cloud Storage）上的檔案，需釐清其資料模型[^s3]：

- S3 連接器**只產生 Container（容器）這一種實體**，沒有獨立的 Directory（目錄）或 File（檔案）實體。bucket 是頂層容器，其下的深層路徑（例如 `my/deep/table`）是**子容器**。
- Container 的結構定義有 `tags` 屬性（`TagLabel` 陣列），且其治理關聯圖中明確連結 GlossaryTerm，**因此容器可以掛詞彙**。
- S3 原生的標籤（S3 tags）可以被資料擷取讀入（需在設定中開啟 **Include Tags**），但**每個 S3 標籤會建立一個 Classification（分類）**（標籤鍵成為分類名、標籤值成為標籤名），且 **folder 容器不會取得標籤**，因為 S3 本身沒有資料夾層級的標籤。
- **S3 標籤不會被自動映射成詞彙。** 詞彙關聯必須另外透過網頁介面、程式介面或自家流程建立。

```mermaid
graph TD
    A["S3 Bucket（桶）"] -->|"Container"| B["Container: bucket"]
    B -->|"Container（子路徑）"| C["Container: my/deep/table"]
    C -->|"可掛 TagLabel"| D["GlossaryTerm（詞彙）"]
    E["S3 Tag（鍵=值）"] -->|"資料擷取，需開啟 Include Tags"| F["Classification: 鍵 / Tag: 值"]
    F -->|"套用於"| B
    F -.->|"不會自動轉成"| D
```

---

## 4. 兩個容易誤解的行為

### 4.1 詞彙上的分類標籤會自動傳播

若某個詞彙本身關聯了分類標籤，則**把該詞彙套用到資料資產時，這些標籤也會自動套用到該資產**[^glossary-assets]：

> 「如果 **Tags** 與某個 **Glossary Term** 關聯，則把該詞彙套用到資料資產時，也會自動把這些關聯的標籤套用到該資料資產。」

這形成一個實用的治理模式：**定義一次「敏感個資」標籤與詞彙的綁定，之後只要掛詞彙，合規標籤自動到位**。這也解釋了為什麼詞彙關聯值得規模化——它同時是業務語意與合規標籤的載體。

此傳播行為由目錄層級的偏好設定 `glossarySettings.enableTagPropagation` 控制（**預設啟用**）；關閉後，讀取資產時不再帶出詞彙衍生的分類標籤。切換此設定後**需要重建索引**才能更新既有搜尋結果[^propagation-decision]。

### 4.2 詞彙不會自動傳到子欄位（但搜尋索引會顯示為推導）

把詞彙套用在**資料表**上，**不會**自動讓其欄位也持有該詞彙。欄位在實體層各自持有自己的標籤。

但在**搜尋索引**中，欄位的搜尋條目會帶上「從所屬資料表繼承的詞彙」，並標記為 `Derived`（推導）[^column-entries]：

> 「一個欄位條目只承載 `ColumnSearchIndex` 所建構的內容：該欄位自己的標籤、**它從所屬資料表繼承的詞彙（以 `Derived` 標籤表示）**，以及資料表的擁有者、領域、等級與認證。」

實務影響：在詞彙的資產分頁或搜尋結果中看到某欄位「帶有」該詞彙，**不代表該欄位實體真的被標記**，可能只是繼承顯示。

---

## 5. 審核流程對自動化的影響

2.x 之後，詞彙關聯與**審核狀態**綁定[^glossary-assets]：

- 詞彙**必須是 Approved（已核准）**才會顯示在資料資產上。處於審核中的詞彙會被儲存，但在網頁介面、程式介面、搜尋、匯出中**都不顯示**，直到核准。
- 詞彙選擇器只提供已核准的詞彙；未核准的詞彙，其 **Add > Assets 是停用的**。
- 已在資產上的詞彙，**即使之後離開已核准狀態仍會留在該資產上**（不溯及移除）。
- 審核流程存在之前建立的詞彙沒有狀態，視同已核准。

另有社群紀錄指出（**此部分未經官方文件交叉驗證，僅供參考**）：OpenMetadata 在 2026 年下半年加入了「只有已核准詞彙可被套用」的伺服器端守衛，涵蓋建立、更新、局部修改、批次更新、`assets/add`、欄位介面、CSV 預覽等所有寫入路徑，且資料擷取與機器人不豁免；dbt 擷取亦同步只套用已核准詞彙[^issues]。**若要在正式環境依賴此行為，請以自己部署版本的原始碼或發行說明為準。**

這對自動化的意義：**自動化流程必須先確保詞彙已核准**，否則批次寫入會靜默失敗或被拒。建議把「詞彙審核通過」當成 dbt 或程式介面寫入的前置條件。

---

## 6. 社群現況：自動對應功能存在嗎？

| 議題 | 內容 | 狀態 |
|---|---|---|
| [#6908](https://github.com/open-metadata/OpenMetadata/issues/6908) | 要求「若欄位名稱與詞彙字串完全相符，就自動建立關聯」 | 已關閉，**未實作**（提案者自行找到替代做法後撤回）[^issue6908] |
| [#35248](https://github.com/open-metadata/OpenMetadata/issues/35248) | 在詞彙的「Add Assets」中增加**完全相符**選項，避免全選時誤標（例如 `item_value` 與 `item_value_adjusted` 被一起標） | 已關閉並修正[^issue35248] |
| [#34389](https://github.com/open-metadata/OpenMetadata/issues/34389) | **列級綁定**：把個別資料列連到詞彙或本體概念，並支援 CSV、程式介面與規則式批次綁定（例如「`WHERE site_code = 'SH01'` 的資料列對應到上海廠」） | **仍開啟**，持續討論中[^issue34389] |
| [#30633](https://github.com/open-metadata/OpenMetadata/issues/30633) | 欄位批次操作中標籤與詞彙無法選取（阻斷批次指派） | 已修正[^issues] |

**結論：截至 2026-12，OpenMetadata 沒有「依欄位名稱自動對應詞彙」的正式功能。** 最接近的需求（#6908）在 2022 年提出後被關閉且未實作；2026 年補上的是**批次指派時的完全相符篩選**，而不是自動對應。

因此，「靠名稱比對自動標記」這條路在 OpenMetadata 內**不存在**，需要自建（見下節）。

> 註：上述議題編號、修正編號與日期來自 GitHub 搜尋結果與次級整理，部分未能逐一開啟原始頁面確認；已開啟確認者為 #6908、#35248、#34389、#30633。引用前建議自行複查。

---

## 7. 實務建議：怎麼做才不靠人工

以下為綜合官方文件能力後提出的**可行組合**（非官方文件直接建議的流程）：

```mermaid
flowchart TD
    A["① 建立詞彙骨架"] --> A1["CSV 匯入：階層、同義詞、關聯詞<br/>（無法綁資產）"]
    A1 --> A2["設定審核流程，確保詞彙已核准"]
    A2 --> B{"② 關聯來源選擇"}
    B -->|"有 dbt 專案（首選）"| C["在 schema.yml 寫<br/>meta.openmetadata.glossary<br/>→ 每次擷取自動套用"]
    B -->|"無 dbt 或需補既有資產"| D["腳本通道：<br/>/v1/columns/bulk-update-async<br/>或局部修改資料表"]
    B -->|"語意判斷需 AI 協助"| E["AI 代理：<br/>語意搜尋 → 寫入關聯"]
    C --> F["③ 治理效果"]
    D --> F
    E --> F
    F --> G["詞彙上的分類標籤自動傳播<br/>（合規標籤一次到位）"]
    G --> H["定期稽核覆蓋率"]
```

具體建議：

1. **把詞彙 FQN 當成資料模型的一部分來版控。** 有 dbt 就用 `schema.yml` 的宣告；這是唯一「寫一次、永久自動」的通道。
2. **建立「未標記資產」的稽核報表。** 用搜尋工具的篩選條件或 `find_by_tag`，反向找出沒有詞彙的關鍵欄位，形成待辦清單。
3. **善用詞彙到分類標籤的傳播。** 把合規標籤綁在詞彙上，之後只需維護詞彙關聯，合規標籤自動跟上；這能把兩份維護工作收斂成一份。
4. **不要投資欄位批次操作。** 它將在 2.2 移除，長期方案應為 dbt 或腳本通道。
5. **注意審核前置條件。** 自動化流程要在詞彙核准之後才寫入，否則可能靜默失敗。
6. **用 `labelType` 做治理分層。** 人工標記維持 `Manual`，代理或規則產生者標為 `Automated` 或 `Suggested`，讓後續可審查、可回溯。

---

## 8. 來源批判性評估

- **官方文件（docs.open-metadata.org）**：對功能行為（dbt 擷取、資產分頁、CSV 欄位、欄位批次操作、S3 連接器、MCP 工具、資料資產規則）具最高權威性，且與本報告核心結論一致。缺點是文件分版本（`latest` 指向 2.1.x-SNAPSHOT），部分頁面路徑變動導致 404，需以官方文件索引或版本化路徑確認。
- **GitHub 專案頁**：星數（約 1.6 萬）與版本（2.1.1）為擷取當下數值，會隨時間變動。專案活躍度高（近三個月仍有大量治理相關的合併請求），代表此領域功能仍在快速演進，**任何自動化設計都應保留升級時的調整空間**。
- **OpenAPI 結構定義（第三方鏡像 artifacts.apis.io）**：非官方站點，但內容為官方 OpenAPI 規格的鏡像，`TagLabel` 定義已與官方 GitHub 結構定義檔交叉驗證一致。批次端點的完整格式仍建議以自己部署版本的 OpenAPI 文件為準。
- **GitHub 議題與次級整理**：議題編號與狀態可能因後續合併而變動；部分未經原始頁面確認者已於文中標註。這些屬「社群需求現況」而非官方承諾，**不應作為功能存在與否的唯一依據**。
- **未取得來源的事項**：本報告未找到任何官方說明支持「OpenMetadata 可依欄位名稱自動對應詞彙」；此為**否定性結論**，係基於官方文件未提及加上相關功能請求被關閉未實作，而非絕對證明。若需確定，應查閱對應版本的原始碼或洽詢官方。

---

## 參考文獻

[^repo]: OpenMetadata. (n.d.). *OpenMetadata* [GitHub repository]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata

[^glossary-assets]: OpenMetadata. (n.d.). *How to add assets to glossary terms*. Retrieved 2026-12-06, from https://docs.open-metadata.org/latest/how-to-guides/data-governance/glossary/assets

[^dbt-glossary]: OpenMetadata. (n.d.). *dbt: Glossary*. Retrieved 2026-12-06, from https://docs.open-metadata.org/latest/connectors/database/dbt/ingest-dbt-glossary

[^taglabel]: OpenMetadata. (n.d.). *tagLabel.json* [Source code]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata/blob/main/openmetadata-spec/src/main/resources/json/schema/type/tagLabel.json

[^columns-api]: apis.io. (n.d.). *OpenMetadata Columns API* [OpenAPI specification mirror]. Retrieved 2026-12-06, from https://artifacts.apis.io/openmetadata/openapi/openmetadata-columns-api-openapi.yml

[^column-bulk]: OpenMetadata. (n.d.). *Column bulk operations*. Retrieved 2026-12-06, from https://docs.open-metadata.org/v2.1.x/how-to-guides/data-governance/column-bulk-operations

[^data-asset-rules]: OpenMetadata. (n.d.). *Data asset rules*. Retrieved 2026-12-06, from https://docs.open-metadata.org/latest/how-to-guides/admin-guide/data-asset-rules

[^s3]: OpenMetadata. (n.d.). *S3*. Retrieved 2026-12-06, from https://docs.open-metadata.org/latest/connectors/storage/s3

[^glossary-import]: OpenMetadata. (n.d.). *Import glossary terms*. Retrieved 2026-12-06, from https://docs.open-metadata.org/v2.1.x/how-to-guides/data-governance/glossary/import

[^mcp]: OpenMetadata. (n.d.). *MCP*. Retrieved 2026-12-06, from https://docs.open-metadata.org/latest/how-to-guides/mcp

[^context-center]: OpenMetadata. (n.d.). *Context Center*. Retrieved 2026-12-06, from https://docs.open-metadata.org/latest/how-to-guides/context-center

[^propagation-decision]: OpenMetadata. (2026-10-09). *Glossary tag propagation is a catalog preference* [Decision document]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata/blob/main/docs/decisions/2026-10-09-glossary-tag-propagation-is-a-catalog-preference.md

[^column-entries]: OpenMetadata. (2026-10-08). *Column entries carry only their own tags* [Decision document]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata/blob/main/docs/decisions/2026-10-08-column-entries-carry-only-their-own-tags.md

[^issue6908]: trillhaa. (2022, August). *Automatically tag assets with respective glossary term* [Issue #6908]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata/issues/6908

[^issue35248]: OpenMetadata. (2026). *Add exact-match option to asset search in "Add Assets" (glossary term bulk assignment)* [Issue #35248]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata/issues/35248

[^issue34389]: OpenMetadata. (2026, October 1). *Record-level (row-level) binding: link individual table rows to glossary terms / ontology concepts* [Issue #34389]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata/issues/34389

[^issues]: OpenMetadata. (n.d.). *Issues and pull requests* [GitHub repository]. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata/issues
