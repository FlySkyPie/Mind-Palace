# 以 RDF／RDFS／OWL／SKOS 標準化資料治理層：FOSS 方案盤點與可行性評估

## 摘要

資料治理領域的開放原始碼生態確實呈現分裂：OpenMetadata 與 DataHub 各自發展實體—面向（entity‑aspect）模型，前者以 JSON Schema 為主、後者以 Pegasus Data Language（PDL）為主，兩者的中繼資料模型、API 與治理功能互不相通。語意網（Semantic Web）標準是否提供了統一解方？本文以網路檢索為基礎，區分「執行期原生以 RDF 儲存」與「輸出／匯入 RDF 作為互通層」兩種層次，盤點主要 FOSS 專案。結論是：**目前沒有任何單一 FOSS 專案能完整標準化整個資料治理層**；原生 RDF／OWL／SKOS 的專案（如 TerminusDB、LinkedDataHub、FAIR Data Point、Skosmos、VocBench、CKAN＋DCAT）都只覆蓋治理層的局部（目錄、詞彙、本體、權限），而具備自動化盤點、血緣、資料品質與工作流程的完整平台（OpenMetadata、DataHub、Egeria、Apache Atlas）其核心模型並非 RDF，RDF 僅是選配的衍生或匯入層。較務實的路線是以治理平台做營運層，再以 RDF／SKOS／SHACL 作為跨工具的語意交換與詞彙層。

---

## 一、問題界定：什麼叫「標準化整個資料治理層」

資料治理層通常包含下列能力，各自由不同子系統承擔：

| 能力 | 典型內容 |
| :--- | :--- |
| 中繼資料盤點（Catalog） | 資料庫、資料表、儀表板、管線、ML 模型的實體登錄 |
| 自動化擷取（Ingestion） | 從數百種資料源爬取結構與註解 |
| 血緣（Lineage） | 欄位級、管線級的來源與影響分析 |
| 詞彙與語意（Glossary／Ontology） | 業務術語、分類法、概念階層 |
| 政策與權限（Policy／Access） | 角色、標籤、遮罩、存取控制 |
| 資料品質（Quality） | 完整性、新鮮度、斷言與測試 |
| 工作流程（Workflow） | 審核、指派、變更管理 |

「以 RDF／RDFS／OWL／SKOS 標準化」的嚴格意義，是指上述所有實體、關係與規則都以資源描述框架（RDF）三元組表示，以 RDFS／OWL 定義類別與推論，以 SKOS 表達詞彙階層，並可透過 SPARQL 查詢、SHACL 驗證。寬鬆意義則只是能匯出或匯入 RDF。兩者差距極大，也是本題混亂的來源。

---

## 二、OpenMetadata 與 DataHub 的實際狀態

### 2.1 OpenMetadata：語意標準齊備，但 RDF 是衍生且選配

OpenMetadata 是最接近「語意網化」的主流治理平台。其官網與架構文件強調 schema‑first 設計，並把中繼資料標準獨立為 **OpenMetadata Standards** 專案，宣稱提供 1,140 個 JSON Schema、RDF 本體、SHACL 形狀與 JSON‑LD 上下文[^om-home][^oms-home]。其 RDF 與 OWL 文件描述一份完整的 OWL 2 本體，涵蓋所有實體類別、物件與資料屬性、關係與限制，並列出 RDF 1.1、OWL 2、PROV‑O、SKOS 等 W3C 標準相容性[^oms-rdf]。JSON‑LD 上下文則讓 OpenMetadata 的 JSON 文件可被解讀為連結資料[^oms-jsonld]。

然而關鍵在於執行期架構：OpenMetadata 的主要儲存是 MySQL 或 PostgreSQL，搜尋索引是 Elasticsearch 或 OpenSearch，實體以 JSON 文件存於資料庫，語意標準是「定義與輸出」而非主要儲存[^om-arch][^om-hld]。文件明確指出 RDF 知識圖譜是**選配功能**，以 Apache Jena Fuseki 為三元組儲存，且「OpenMetadata 是唯一真實來源，RDF 圖是它的衍生副本」，直接寫入 Fuseki 的內容不會在重建索引後保留[^om-rdfkg]。推論能力也有限制：伺服器行程內不再執行推論器，針對 `rdfs` 或 `owl` 推論的 SPARQL 請求會失敗，改以預先物化的推論結果支援部分推理[^om-rdfkg]。換言之，OpenMetadata 把語意標準當成**互通與驗證層**，而非治理資料的規範化模型。

### 2.2 DataHub：內部模型為 PDL／JSON，RDF 僅是匯入來源

DataHub 的中繼資料模型文件明確說明，它採用 schema‑first 的 **PDL（Pegasus Data Language）** 並加上自訂註解來建模，所有的 aspect 都會序列化為 JSON，並非 RDF[^dh-model]。其治理核心是實體（Entity）、面向（Aspect）、關係（Relationship）與 URN 識別碼，透過實體註冊表與 PDL 定義。

DataHub 確實有 RDF 擷取來源（狀態為 Alpha），可透過 `dialect` 參數選擇 `default`（SKOS）、`fibo`、`generic`，並把 `skos:Concept` 對映到業務詞彙術語、`owl:Class` 對映到術語[^dh-rdf-source]。但官方文件同時揭露多項限制：匯入器只讀取 SKOS 的 `broader`／`narrower`，不讀 OWL 的 `rdfs:subClassOf`，也不處理 `broaderTransitive`；含 `#` 片段的 IRI 會發生命中衝突；標籤少於三個字元的概念會被無聲略過；不設語言偏好[^dh-rdf]。因此 DataHub 的 RDF 支援是**詞彙匯入**，不是以 OWL 驅動的語意治理。

### 2.3 為何兩者仍然分裂

兩者的分裂不只是 RDF 與否，而是**中繼資料模型的正典來源不同**：OpenMetadata 以 JSON Schema 為中央定義，DataHub 以 PDL 為中央定義，兩者都各自定義實體與關係、各自產生 API 與事件格式。即使 OpenMetadata 額外產生 OWL／SHACL／JSON‑LD，DataHub 也不會以 OWL 推論；反之 DataHub 的 PDL 也不被 OpenMetadata 採用。兩邊的最新版本（OpenMetadata 2.1.2 於 2026‑12‑16 發布、DataHub v1.10.0 於 2026‑12‑11 發布）仍是各自演進[^om-release][^dh-release]。

---

## 三、原生 RDF／OWL／SKOS 的 FOSS 方案盤點

以下專案的共同特徵是**執行期即以 RDF 為核心模型**，但各自只覆蓋治理層的一部分。星數為 GitHub 公開數字，擷取於 2026‑12‑28，屬動態值。

| 專案 | 授權 | GitHub 星數 | RDF 原生程度 | 主要治理能力 | 明顯缺口 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TerminusDB | Apache 2.0 | 約 3,500[^tdb] | RDF／JSON‑LD 原生，具版本控制 | 類 Git 分支合併、時光回溯、schema 規則 | 無自動化資料源擷取、無欄位級血緣、無資料品質框架 |
| LinkedDataHub | Apache 2.0 | 約 646[^ldh] | RDF／OWL／SKOS 原生，Fuseki 後端 | SKOS 詞彙管理、SHACL／SPIN 驗證、W3C Web ACL、Memento 版本 | 無自動化來源盤點、無業務詞彙對映至資料資產、屬應用平台 |
| FAIR Data Point | MIT | 約 77[^fdp] | RDF 原生，依 FAIR 規範提供中繼資料 | FAIR 中繼資料發布、版本狀態、持久識別碼 | 非完整治理平台，無血緣、無品質、無詞彙管理 |
| Skosmos | MIT | 約 270[^skosmos] | SKOS 原生，SPARQL 查詢 | SKOS 詞彙瀏覽、多語標籤、REST API | 僅發佈與瀏覽，無資料資產治理 |
| VocBench | 開放原始碼（係由社群維護，授權依版本而異） | 未能確認，尚待查證[^vb] | RDF／OWL／SKOS 原生 | 協作式本體與詞彙編輯、審核工作流程 | 僅詞彙編輯，無資料源盤點與血緣 |
| CKAN ＋ ckanext‑dcat | AGPL v3 | 約 5,200（ckanext‑dcat 約 196）[^ckan] | 核心為 PostgreSQL／JSON，RDF 由擴充套件提供 | 資料集目錄、DCAT‑AP 序列化與收穫 | RDF 非原生，無 SPARQL 三元組儲存，無治理工作流程 |
| DPV（Data Privacy Vocabulary） | 開放詞彙規範 | 詞彙專案[^dpv] | RDFS／OWL／SKOS 詞彙 | 隱私與個資處理的語意詞彙，可作政策與詞彙骨幹 | 僅詞彙，不是可部署工具 |

另有兩個常見被期待的候選，但並非 RDF 原生：

- **Eclipse Egeria**（Apache 2.0，約 931 星）採用自有的 Open Metadata Type System（以實體、關係、分類為核心，基底型別為 Java 基本型別），並非以 RDF／RDFS 建構；其 OWL／RDF 支援是透過 Apache Jena 撰寫的剖析器，把外部 OWL 詞彙匯入為詞彙術語與封存檔，且官方議題中明確表示尚未新增專用的本體型別[^egeria]。Egeria 的治理 breadth 在 FOSS 中數一數二，但語意標準只是匯入管道。
- **Apache Atlas**（Apache 2.0，約 2,200 星）以 JanusGraph 圖資料庫為儲存，其型別系統是自有的圖模型，並非 RDF／OWL[^atlas]。

---

## 四、為什麼沒有單一 FOSS 方案能「標準化整個治理層」

### 4.1 標準本身是模組化而非整合式

語意網堆疊提供了許多可組合的標準：RDF 表達三元組、RDFS／OWL 定義類別與推論、SKOS 表達詞彙階層、SHACL 做形狀驗證、PROV‑O 表達來源與血緣、DCAT 表達資料集目錄、DPV 表達隱私政策。它們**各自規範一個切面**，但沒有任何一個標準規定「一個資料治理平台應如何整合盤點、血緣、品質、權限與工作流程」。因此即使全部採用 RDF，實作仍會因選用哪些詞彙、如何建模而分裂。

### 4.2 營運需求與語意純度存在張力

主流治理平台的價值在於自動化擷取數百種資料源、從 SQL 解析欄位級血緣、執行資料品質測試、提供業務詞彙與審核流程。這些功能高度依賴關聯式儲存、搜尋索引、事件串流與特定版本的 API，而不易直接以三元組與 OWL 推論實作。務實的廠商因此選擇以關聯式或文件式模型作為真實來源，把 RDF 當成輸出格式（OpenMetadata 的路線），或以 RDF 作為詞彙匯入來源（DataHub 的路線）。

### 4.3 RDF 原生專案的覆蓋範圍有限

如第三節所示，RDF 原生專案各自專精：TerminusDB 強在版本控制與知識圖譜，LinkedDataHub 強在 RDF 應用與存取控制，FAIR Data Point 專注 FAIR 中繼資料發布，Skosmos 與 VocBench 專注詞彙生命週期，CKAN＋DCAT 專注開放資料目錄。它們沒有形成一個具備自動化擷取、欄位血緣、品質監控與審核流程的完整治理平台。換言之，**語意標準能統一「意義層」，但統一不了「營運層」**。

---

## 五、可行的整合架構

在缺乏單一標準化方案的前提下，較務實的架構是分層：以治理平台作為營運層的真實來源，以 RDF／SKOS／SHACL 作為跨工具語意層，並以詞彙規範（如 DPV、SKOS、DCAT）作為共同語意契約。

```mermaid
flowchart TB
    subgraph Operational["營運治理層（真實來源）"]
        OM["OpenMetadata 或 DataHub"]
        EG["Eclipse Egeria（可選）"]
        CAT["資料源與管線"]
    end

    subgraph Semantic["語意標準化層（RDF／OWL／SKOS）"]
        FUSEKI["RDF 三元組儲存<br/>（Apache Jena Fuseki）"]
        ONTO["OWL 本體與 SHACL 形狀"]
        VOCAB["SKOS 詞彙<br/>與 DPV 政策詞彙"]
    end

    subgraph Specialized["專用工具層"]
        LDH["LinkedDataHub<br/>詞彙管理與存取控制"]
        VBB["VocBench／Skosmos<br/>詞彙編修與發佈"]
        TDB["TerminusDB<br/>知識圖譜版本控制"]
    end

    CAT --> OM
    CAT --> EG
    OM -->|"輸出 JSON‑LD／RDF 或選擇性同步"| FUSEKI
    EG -->|"Jena 剖析 OWL／RDF 詞彙"| VOCAB
    VOCAB --> FUSEKI
    ONTO --> FUSEKI
    LDH --> FUSEKI
    VBB --> VOCAB
    TDB --> FUSEKI
    FUSEKI -->|"SPARQL／SHACL 查詢與驗證"| OM
    FUSEKI -->|"SPARQL／SHACL 查詢與驗證"| EG
```

在此架構中：

- OpenMetadata 或 DataHub 負責自動化盤點、血緣、品質與工作流程；OpenMetadata 已可選擇性同步至 Fuseki 並載入本體與 SHACL 形狀[^om-rdfkg]。
- 詞彙與本體以 SKOS／OWL 在 VocBench 或 LinkedDataHub 編修，於 Skosmos 發佈，再以匯入方式對映到治理平台的業務詞彙（DataHub 的 RDF 來源即支援此路線）[^dh-rdf-source]。
- 隱私與合規政策可採 DPV 詞彙作為共同語意，再於治理平台以標籤與政策規則實作。
- 若需要可回溯的知識圖譜版本控制，可另以 TerminusDB 承載部分語意資料。

---

## 六、結論

1. **嚴格意義上，目前沒有單一 FOSS 方案以 RDF／RDFS／OWL／SKOS 標準化整個資料治理層。** 沒有任何 FOSS 專案同時具備原生 RDF 模型與完整治理能力（自動擷取、血緣、品質、政策、工作流程）。
2. **OpenMetadata 最接近但仍是半套。** 它提供 OWL 2 本體、SHACL、JSON‑LD 與選擇性 Fuseki 同步，但執行期真實來源仍是 MySQL／PostgreSQL 與 Elasticsearch，且 RDF 是衍生副本[^om-rdfkg]。
3. **DataHub 的 RDF 支援限於詞彙匯入。** 其核心模型為 PDL／JSON，RDF 擷取來源為 Alpha，且不讀 OWL 的 `rdfs:subClassOf`[^dh-model][^dh-rdf]。
4. **Egeria 與 Atlas 雖治理功能完整，但皆非 RDF 原生。** Egeria 以自有型別系統為主，僅以 Jena 剖析器匯入 OWL／RDF[^egeria]。
5. **RDF 原生專案是治理層的零件而非整機。** TerminusDB、LinkedDataHub、FAIR Data Point、Skosmos、VocBench 各有專長但覆蓋不全。
6. **可行的替代是分層組合**：營運治理平台 ＋ RDF／SKOS／SHACL 語意層 ＋ 詞彙規範（DCAT、PROV‑O、DPV）。

---

## 七、來源批判與研究限制

- 關於 OpenMetadata 與 DataHub 的語意支援描述，多數來自其官方網站與文件，屬第一方陳述，具有推廣動機，且檢索時無法以獨立第三方基準測試交叉驗證其實際效能與推論強度，因此本文僅採用文件明確記載的功能與限制，不宣稱其語意治理效果優於他者。
- 星數、版本號與發布日期皆為檢索當下（2026‑12‑28）之動態值，可能隨時間變動；版本資訊取自 GitHub 發布頁面與官方文件。
- VocBench 的現行維護倉庫與授權未能取得可靠星數與單一權威來源，本文僅就其功能定位描述，未採用具體星數。
- 部分關於 RDF 原生專案的治理缺口分析，係由其官方文件列出的功能推得，並未對每個專案做實際部署驗證。
- 本文未主張存在統一的「資料治理語意標準」；現行標準（RDF、OWL、SKOS、SHACL、PROV‑O、DCAT、DPV）是模組化且可組合，實作差異本身就是分裂的來源之一。

---

[^om-home]: OpenMetadata. (n.d.). *OpenMetadata* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/open-metadata/OpenMetadata

[^oms-home]: OpenMetadata Standards. (n.d.). *OpenMetadata Standards*. Retrieved 2026-12-28, from https://openmetadatastandards.org/

[^oms-rdf]: OpenMetadata Standards. (n.d.). *RDF & OWL ontologies*. Retrieved 2026-12-28, from https://openmetadatastandards.org/metadata-standards/rdf-ontology/

[^oms-jsonld]: OpenMetadata Standards. (n.d.). *JSON-LD contexts*. Retrieved 2026-12-28, from https://openmetadatastandards.org/metadata-standards/jsonld-contexts/

[^om-arch]: OpenMetadata. (n.d.). *Architecture*. Retrieved 2026-12-28, from https://docs.open-metadata.org/v2.1.x/developers/architecture

[^om-hld]: OpenMetadata. (n.d.). *High level design*. Retrieved 2026-12-28, from https://docs.open-metadata.org/v2.1.x/api-reference/main-concepts/high-level-design

[^om-rdfkg]: OpenMetadata. (n.d.). *RDF knowledge graph*. Retrieved 2026-12-28, from https://docs.open-metadata.org/v2.1.x/deployment/rdf-knowledge-graph

[^om-release]: OpenMetadata. (2026-12-16). *2.1.2 release* [Computer software release]. GitHub. https://github.com/open-metadata/OpenMetadata/releases/tag/2.1.2-release

[^dh-model]: DataHub. (n.d.). *Metadata model*. Retrieved 2026-12-28, from https://datahubproject.io/docs/metadata-modeling/metadata-model

[^dh-rdf-source]: DataHub. (n.d.). *RDF source*. Retrieved 2026-12-28, from https://datahubproject.io/docs/generated/ingestion/sources/rdf

[^dh-rdf]: DataHub. (n.d.). *What is RDF? Turtle, SKOS and OWL for data teams*. Retrieved 2026-12-28, from https://datahubproject.io/docs/standards/rdf

[^dh-release]: DataHub. (2026-12-11). *v1.10.0* [Computer software release]. GitHub. https://github.com/datahub-project/datahub/releases/latest

[^egeria]: Eclipse Egeria. (n.d.). *Open metadata and governance* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/odpi/egeria ; Eclipse Egeria. (n.d.). *Types*. Retrieved 2026-12-28, from https://egeria-project.org/types/

[^atlas]: Apache Software Foundation. (n.d.). *Apache Atlas* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/apache/atlas

[^tdb]: TerminusDB. (n.d.). *TerminusDB* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/terminusdb/terminusdb

[^ldh]: AtomGraph. (n.d.). *LinkedDataHub* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/AtomGraph/LinkedDataHub

[^fdp]: FAIR Data Team. (n.d.). *FAIR Data Point* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/FAIRDataTeam/FAIRDataPoint

[^skosmos]: National Library of Finland. (n.d.). *Skosmos* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/NatLibFi/Skosmos

[^vb]: VocBench. (n.d.). *VocBench 3*. Retrieved 2026-12-28, from https://vocbench.uniroma2.it/

[^ckan]: CKAN. (n.d.). *CKAN* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/ckan/ckan ; CKAN. (n.d.). *ckanext-dcat* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/ckan/ckanext-dcat

[^dpv]: Data Privacy Vocabulary. (n.d.). *Data Privacy Vocabulary (DPV)* [Computer software]. GitHub. Retrieved 2026-12-28, from https://github.com/w3c-cg/dpv
