# 開源資料治理／中介層平台的「詞彙表／本體」機制：自行維護，或透過 SPARQL 整合？

## 摘要

本報告調查的對象是**自由／開源軟體（FOSS）的資料治理（data governance）或中介層（meta layer）平台**，而非單一用途的詞彙表編輯器。判準聚焦於**這些平台當中的「詞彙表／本體（glossary／ontology）」機制**：

> **該機制的知識圖譜，是平台自行維護，還是透過 SPARQL 整合外部既有的端點？**

同時明確**排除**兩種不算「知識圖譜」的資料：**資料血緣（data lineage）**與**檔案式關聯（file-based relationship）**。也就是說，只有在平台**為詞彙表／本體建立了知識圖譜**時，才納入判斷。

核心結論如下：

- **沒有一個主流的 FOSS 資料治理平台，把它的詞彙表／本體「設計成」住在一個它不擁有、外部的 SPARQL 端點中。** 幾乎所有平台（OpenMetadata、DataHub、Apache Atlas、Amundsen、Apache Egeria、CKAN、GeoNetwork 等）都**自行維護**詞彙表／本體，存放於自家的關聯式資料庫或屬性圖中[^om-kg][^datahub][^atlas][^egeria-repo]。
- **OpenMetadata 是最接近的例外，但仍屬「自行維護」**：它的詞彙表以自家關聯式資料庫為唯一真實來源，再把 RDF **投影**到一個由它自己部署的 Apache Jena Fuseki 端點，並提供 SPARQL 查詢[^om-kg]。這是「自己擁有知識圖譜後以 SPARQL 曝露」，而非「整合外部 SPARQL」。
- **最貼合本報告判準的，其實是一個「中介層」而非「治理平台」：Semantic MediaWiki。** 它的 `SPARQLStore` 明確設計成連接到**外部**三元組儲存（Jena Fuseki、Virtuoso、Blazegraph、RDF4J/Sesame、4store），把知識圖譜本體放在外部端點、以 SPARQL 存取[^smw-sparql]。
- **結構性觀察**：資料治理平台會把「詞彙表／本體」視為**自身的中介資料真實來源（source of truth）**，因此「自行維護」是設計上的必然；只有**薄型的檢視／中介層**（Semantic MediaWiki、或前一類別中的 Skosmos、LodView）才會選擇「整合外部 SPARQL」。

---

## 一、判準與範圍

### 1.1 調查對象

本報告的調查對象是**FOSS 資料治理／中介層平台**，例如資料目錄（data catalog）、中介資料管理（metadata management）平台。**不**以單一用途的詞彙表／本體編輯器（如純 SKOS 編輯器）為主，而是檢視各平台**內建的**詞彙表／本體子系統。

### 1.2 判準

對每個平台，只問一件事：**其詞彙表／本體機制，是自行維護知識圖譜，還是以 SPARQL 整合外部端點？**

- **自行維護（self-maintained）**：詞彙表／本體的**真實來源**在平台自家資料庫（關聯式、屬性圖、文件庫等）。即使能匯出 RDF 或投影到三元組儲存，仍屬此類。
- **SPARQL 整合（SPARQL-integrated）**：詞彙表／本體的**真實來源**在一個**外部** SPARQL 端點，平台僅負責查詢與更新。

兩種架構的差異如下：

```mermaid
flowchart LR
    subgraph A["自行維護（治理平台主流做法）"]
        P1["治理平台<br/>（詞彙表／本體 UI）"] --> S1[("自家資料庫<br/>PostgreSQL / MySQL / JanusGraph / MongoDB")]
        S1 -.可選匯出或投影.-> R1[("RDF / 三元組")]
    end
    subgraph B["SPARQL 整合（薄型中介層）"]
        P2["中介層<br/>（詞彙表／本體檢視）"] -->|SPARQL 查詢 / 更新| E1[("外部 SPARQL 端點<br/>Fuseki / Virtuoso / Blazegraph / RDF4J")]
    end
```

### 1.3 排除項目

**資料血緣（data lineage）**與**檔案式關聯（file-based relationship）**雖可能以 RDF 表達，但本報告**不將其視為知識圖譜**。因此，一個平台即使能匯出 PROV-O 血緣或 DCAT 檔案關聯，只要其**詞彙表／本體**是自行維護的，就不符合本報告判準所要的「以 SPARQL 整合」。

---

## 二、主要 FOSS 資料治理平台逐項檢視

### 2.1 OpenMetadata

- **定位**：開源的資料目錄與治理平台，涵蓋詞彙表、分類、資料品質、血緣等。
- **授權**：Apache 2.0；GitHub 星數約 16,000[^om-gh]。
- **詞彙表／本體機制**：詞彙表詞條具備階層關係，並以 `owl:Class`、`skos:Concept` 或兩者（`OWL_CLASS`、`SKOS_CONCEPT`、`BOTH`）建模，可匯出 OWL／Turtle／N-Triples／JSON-LD／SKOS／CSV[^om-kg]。
- **是否自行維護**：**是**。官方文件明確寫道：

  > 「知識圖譜是**衍生的索引，不是真實來源**。它永遠可以從關聯式資料庫重建。切勿把對它的 SPARQL `UPDATE` 當成修改目錄的方式——下一次重建就會被丟棄。請透過實體 API 寫入。」[^om-kg]

  又寫道：「本體、概念、屬性、關聯型別與約束都以第一級實體的形式存於**關聯式資料庫**」[^om-kg]。RDF 需**另行部署 Apache Jena Fuseki** 作為三元組儲存，並設定 `RDF_ENABLED=true`，由 `RdfIndexApp` 從 OpenMetadata 自身資料庫批量與增量寫入[^om-kg]。
- **是否符合判準**：❌ **不符合**。它是「自行維護詞彙表知識圖譜（關聯式資料庫）＋自行部署 SPARQL 端點曝露」。它的 SPARQL 是**輸出**而非**整合**。

### 2.2 DataHub

- **定位**：中介資料平台，涵蓋資料探索、血緣、治理。
- **授權**：Apache 2.0；星數約 13,100[^datahub]。
- **詞彙表／本體機制**：有 Business Glossary（GlossaryTerm、GlossaryNode 與詞條關聯）。
- **是否自行維護**：**是**。詞彙表存於自家非 RDF 的實體模型；另有 **RDF 匯入來源（RDF ingestion source）可自 SKOS／OWL／RDFS 檔單向匯入**詞彙表，對映為 `skos:Concept` → GlossaryTerm、`owl:Class` → GlossaryTerm 等，並支援以 **SPARQL `CONSTRUCT` 查詢**在匯入前過濾 RDF 圖[^datahub-rdf]。但匯入後資料即成為 DataHub 實體，**不保留為 RDF**，且**沒有 SPARQL 端點**[^datahub-rdf]。
- **是否符合判準**：❌ **不符合**。SPARQL 僅用於匯入前的過濾，非整合。

### 2.3 Apache Atlas

- **定位**：Apache 的中介資料與治理框架，具 Business Glossary。
- **授權**：Apache 2.0；星數約 2,200[^atlas]。
- **詞彙表／本體機制**：Glossary、GlossaryTerm、Category 以頂點／邊形式存於 **JanusGraph**（屬性圖），查詢使用 Atlas 自有 DSL（ANTLR 語法），索引在 Solr／Elasticsearch[^atlas]。
- **是否自行維護**：**是**。無 RDF、無 SKOS、無 SPARQL[^atlas]。
- **是否符合判準**：❌ **不符合**。

### 2.4 Amundsen

- **定位**：資料探索與中介資料引擎。
- **授權**：Apache 2.0；星數約 4,800；**已於 2026-09-29 封存（read-only）**[^amundsen]。
- **詞彙表／本體機制**：**無**正式 Business Glossary；中介資料後端為 Neo4j、Apache Atlas 或 RDS[^amundsen]。
- **是否符合判準**：❌ **不符合**（無詞彙表機制，且已封存）。

### 2.5 Apache Egeria

- **定位**：開放式中介資料與治理型別系統（OMRS／OMAS），由 LF AI & Data 支持。
- **授權**：Apache 2.0；星數約 927[^egeria]。
- **詞彙表／本體機制**：型別系統 Area 3（0300–0399）定義完整的詞彙表模型（GlossaryTerm、GlossaryCategory、語意指派等）。它有 **OWL／RDF 詞彙表解析器（Glossary OWL Parser）**，以 Apache Jena 解析 OWL 本體並**一次性對映**進 Egeria 型別系統；亦有 **DCAT 內容包**可匯入／匯出 W3C DCAT 文件[^egeria-import][^egeria-dcat]。
- **是否自行維護**：**是**。原生儲存為**記憶體內或 PostgreSQL** 的 OMRS 儲存庫連接器；查詢走 REST（OMAG Server Platform API），**沒有任何 SPARQL 端點**，程式庫中亦查無 SPARQL 參考[^egeria-repo]。
- **是否符合判準**：❌ **不符合**。OWL／RDF 與 DCAT 都是**匯入／匯出格式**，非以 SPARQL 整合外部端點。

### 2.6 Netflix Metacat

- **定位**：聯邦式中介資料探索 API（Hive、RDS、Teradata、Redshift、S3、Cassandra 等）。
- **授權**：Apache 2.0；星數約 1,700[^metacat]。
- **詞彙表／本體機制**：**無** glossary／ontology／semantics 子系統；僅任意鍵值中介資料[^metacat]。
- **是否符合判準**：❌ **不符合**（無詞彙表機制）。

### 2.7 Magda

- **定位**：澳洲政府開源的開放資料目錄。
- **授權**：Apache 2.0；星數約 608[^magda]。
- **詞彙表／本體機制**：以 PostgreSQL 的「aspect」JSON 文件為核心，**無**正式詞彙表或本體；`magda-semantic-*` 模組屬 NLP／向量式語意搜尋，非 RDF／OWL[^magda]。
- **是否符合判準**：❌ **不符合**。

### 2.8 CKAN（與 ckanext-dcat）

- **定位**：開放資料入口平台。
- **授權**：AGPL-3.0；星數約 5,200；`ckanext-dcat` 約 195 星[^ckan][^ckan-dcat]。
- **詞彙表／本體機制**：僅有標籤「vocabulary」分組，**無**正式詞彙表／本體。`ckanext-dcat` 可把目錄以 RDF／DCAT 序列化（RDF/XML、Turtle、JSON-LD）並能採集外部 RDF，但這是**輸出／匯入**，內部儲存仍為 PostgreSQL[^ckan-dcat]。
- **SPARQL**：**無原生 SPARQL 端點**。另有一個歷史性的 `ckanext-sparql` 擴充，但它**查詢的是外部端點**（預設 DBpedia），**並非**曝露 CKAN 自身中介資料；且僅約 6 星、自 2015 年起實質停止維護[^ckan-sparql]。
- **是否符合判準**：❌ **不符合**（無詞彙表機制；RDF 僅輸出）。

### 2.9 DKAN

- **定位**：Drupal 基礎的開放資料入口。
- **授權**：GPL-2.0+；GitHub 版約 388 星（2026-10 起移至 Drupal.org）[^dkan]。
- **詞彙表／本體機制**：**無**；資料為 Drupal 節點，支援 DCAT-US 中介資料，無 RDF 原生儲存[^dkan]。
- **是否符合判準**：❌ **不符合**。

### 2.10 GeoNetwork

- **定位**：地理空間中介資料目錄（ISO 19115/19119、CSW、OAI-PMH、DCAT-AP）。
- **授權**：GPL-2.0+；星數約 522[^geonetwork]。
- **詞彙表／本體機制**：具 **SKOS 索引典管理員**，索引典以 SKOS/RDF 匯入（內部 Sesame MemoryStore）[^geonetwork]。
- **SPARQL**：**不曝露**自身中介資料的 SPARQL 端點。社群 issue 曾提議「以 SPARQL 端點查詢 SKOS 概念以供關鍵字挑選」「從 SPARQL 端點匯入索引典」，均是**查詢外部**端點（如 EEA 的 EuroVoc 端點）以供匯入，非曝露自身資料[^geonetwork-issue]。
- **是否符合判準**：❌ **不符合**（詞彙表為內部保存；SPARQL 僅見於外部匯入的提案）。

---

## 三、唯一貼合的 FOSS「中介層」：Semantic MediaWiki

- **定位**：MediaWiki 的語意擴充，讓 wiki 頁面成為語意資料；其「詞彙表／本體」即 wiki 本身的屬性、類別與概念（頁面＝實體、屬性＝RDF 述詞）。
- **授權**：GPL-2.0-or-later；星數約 634[^smw]。
- **SPARQL 整合模式（判準關鍵）**：它內建 `SPARQLStore`（位於 `src/SPARQLStore/`），其 README 明言：

  > 「儲存庫連接器負責在 Semantic MediaWiki 與**外部三元組儲存（external TDB）**之間建立通訊，主要目的是把三元組從 SMW 傳送／更新到後端，並為查詢請求回傳相符結果。」[^smw-sparql]

  它列出經測試的**外部**後端：**Jena Fuseki、Virtuoso、Blazegraph、Sesame（RDF4J）、4Store**，並提供 `FusekiRepositoryConnector`、`VirtuosoRepositoryConnector`、`FourstoreRepositoryConnector` 與通用連接器[^smw-sparql]。查詢引擎會把 SMW 的 `#ask` 查詢轉為 SPARQL 1.1 送到外部端點[^smw-sparql]。
- **是否自行維護**：**否**（就知識圖譜本體而言）。雖然 SMW 仍以 `SQLStore` 保存屬性、註釋與統計等**輔助中介資料**，但**三元組資料本身被轉送／更新到外部三元組儲存**，RDF 查詢亦在該外部端點執行[^smw-sparql]。
- **是否符合判準**：✅ **符合**。它是 FOSS、以 SPARQL 整合外部端點、且其本體（RDF 三元組）住在外部三元組儲存的「中介層」。（註：它的定位是 wiki／CMS 型的中介層，而非企業級資料治理平台。）

---

## 四、商業方案對照（非 FOSS，僅供理解落差）

為完整起見，列出商業方案。它們的詞彙表／本體**以 SPARQL 原生儲存**，但仍**自建並擁有**三元組儲存，且非 FOSS，故不符合判準：

| 方案 | 授權 | 詞彙表／本體儲存 | SPARQL |
|---|---|---|---|
| TopBraid EDG | 商業 | 自家嵌入或外部三元組儲存（可接 Neptune／GraphDB／Stardog）[^topbraid] | 內建 SPARQL 1.1；可接外部端點 |
| metaphactory | 商業 | 以 W3C 標準（RDF／OWL／SHACL／SKOS）建模；可作為多個 SPARQL 1.1 儲存庫的代理[^metaphactory] | SPARQL（可聯邦外部儲存庫） |
| Stardog | 商業 | **本身就是** RDF 三元組儲存[^stardog] | SPARQL 1.1／SPARQL*／GraphQL |
| data.world | 商業 SaaS | 自家知識圖譜（原生 RDF）[^dataworld] | 完整 SPARQL |
| PoolParty | 商業 | 自家／搭配的 GraphDB[^poolparty] | 支援 SPARQL |
| Collibra | 商業 | 專有圖＋部分 RDF 支持[^collibra] | Knowledge Graph API（GraphQL 為主） |
| Atlan | 商業 | 內部 Neo4j 屬性圖[^atlan] | 無 SPARQL（GraphQL） |

值得注意：即使是商業方案，其詞彙表／本體的**真實來源**多半仍由**平台自身**掌握（TopBraid EDG、Stardog、data.world），只有扮演「代理／前端」角色的方案（metaphactory、TopBraid EDG 可接外部三元組）才接近「整合外部 SPARQL」。

---

## 五、整體比較表

| 平台 | 類型 | 授權 | 星數（約） | 詞彙表／本體機制 | 自行維護？ | 以 SPARQL 整合外部端點？ |
|---|---|---|---|---|---|---|
| **OpenMetadata** | 治理平台 | Apache 2.0 | ~16,000 | 完整詞彙表＋本體 | ✅（關聯式資料庫） | ❌（自行部署 Fuseki 曝露）[^om-kg] |
| **DataHub** | 治理平台 | Apache 2.0 | ~13,100 | Business Glossary | ✅（非 RDF 實體模型） | ❌（SKOS 單向匯入）[^datahub-rdf] |
| **Apache Atlas** | 治理平台 | Apache 2.0 | ~2,200 | Glossary＋Category | ✅（JanusGraph） | ❌[^atlas] |
| **Amundsen** | 治理平台 | Apache 2.0 | ~4,800（封存） | 無正式詞彙表 | ✅ | ❌[^amundsen] |
| **Apache Egeria** | 治理平台 | Apache 2.0 | ~927 | 完整詞彙表型別系統 | ✅（記憶體／PostgreSQL） | ❌（OWL／DCAT 匯入匯出）[^egeria-repo] |
| **Netflix Metacat** | 中介資料聯邦 | Apache 2.0 | ~1,700 | 無 | — | ❌[^metacat] |
| **Magda** | 開放資料目錄 | Apache 2.0 | ~608 | 無（JSON aspect） | — | ❌[^magda] |
| **CKAN**（+ ckanext-dcat） | 開放資料入口 | AGPL-3.0 | ~5,200 | 僅標籤 vocabulary | ✅（PostgreSQL） | ❌（RDF 僅輸出）[^ckan] |
| **DKAN** | 開放資料入口 | GPL-2.0+ | ~388 | 無 | — | ❌[^dkan] |
| **GeoNetwork** | 地理空間目錄 | GPL-2.0+ | ~522 | SKOS 索引典管理員 | ✅（內部保存） | ❌（外部匯入僅提案）[^geonetwork] |
| **Semantic MediaWiki** | Wiki 中介層 | GPL-2.0+ | ~634 | Wiki 本體（RDF 三元組） | ❌ | ✅（SPARQLStore 接外部三元組儲存）[^smw-sparql] |

---

## 六、建議架構

```mermaid
flowchart TB
    subgraph GOV["自行維護陣營（主流 FOSS 治理平台）"]
        OM["OpenMetadata（Apache 2.0）"] --> OMDB[("自家關聯式資料庫")]
        OMDB -.投影.-> FUS[("自行部署的 Jena Fuseki")]
        DH["DataHub（Apache 2.0）"] --> DHDB[("自家非 RDF 實體模型")]
        AT["Apache Atlas（Apache 2.0）"] --> JG[("JanusGraph")]
        EG["Apache Egeria（Apache 2.0）"] --> PG[("PostgreSQL／記憶體")]
    end
    subgraph INT["SPARQL 整合陣營（薄型中介層）"]
        SMW["Semantic MediaWiki（GPL-2.0+）<br/>SPARQLStore"] -->|SPARQL 1.1| EXT[("外部三元組儲存<br/>Fuseki / Virtuoso / Blazegraph / RDF4J / 4store")]
    end
```

- **若需要企業級資料治理（血緣、分類、資料品質）且可接受「自行維護詞彙表」**：OpenMetadata、DataHub、Egeria 是主流選擇；其中若同時要 SPARQL 查詢能力，OpenMetadata 會把 RDF 投影到自架的 Fuseki。
- **若「詞彙表／本體的真實來源必須是外部 SPARQL 端點」是硬性需求**：目前唯一貼合的 FOSS 是 **Semantic MediaWiki（`SPARQLStore`）**，再搭配一個外部三元組儲存。

---

## 七、批判性反思（來源評估）

1. **時間序列的落差需注意**：OpenMetadata 的 RDF／SPARQL 能力屬 **2.1 版的新功能**（2026 年前後），不同來源對其描述不一。本報告以官方文件「KG 是衍生的索引，非真實來源」為準，這是辨別「自行維護 vs 整合」的關鍵句[^om-kg]。
2. **「自行維護」與「以 SPARQL 曝露」極易混淆**：OpenMetadata 有 SPARQL 端點、有 SKOS 模型，表面上完全符合，但其架構是**先自建、再投影**，方向與判準相反。這是最容易誤判之處[^om-kg]。
3. **低星與否不代表影響力**：Magda、OntoPortal 等星數偏低，部分是專案分散或屬公部門背景；此一主題屬利基方向，低星專案仍具參考價值。
4. **Semantic MediaWiki 的定位需誠實聲明**：它在本報告判準下完全符合（以 SPARQL 整合外部三元組儲存），但它並非傳統意義的「資料治理平台」，而是 wiki／CMS 型中介層；將其視為「資料治理平台」會失真[^smw-sparql]。
5. **未經核實的細節已剔除**：部分來源（如關於 Collibra 是否曝露 SPARQL 端點、Egeria 的具體連接器清單）細節分歧，本報告僅採納能由官方文件或程式庫佐證者，其餘標為商業對照供參考[^collibra][^egeria-repo]。
6. **數據時效**：星數為報告撰寫時（2026-12-06）之近似快照；Amundsen（2026-09 封存）、DKAN（2026-10 移倉）等狀態正在變動，引用時應注意時序。

---

## 八、結論

- **回答核心問題**：在 **FOSS 資料治理／中介層平台**中，其**詞彙表／本體機制幾乎一律「自行維護」**——把詞彙表視為自身的中介資料真實來源，存放於自家資料庫。**沒有一個主流 FOSS 治理平台把詞彙表／本體設計成住在它不擁有的外部 SPARQL 端點中。**
- **最接近但方向相反者**：**OpenMetadata**——自建詞彙表知識圖譜（關聯式資料庫）後，再把 RDF 投影到自架的 Apache Jena Fuseki，並以 SPARQL 曝露[^om-kg]。
- **真正「以 SPARQL 整合」者**：是**薄型中介層**而非治理平台。就 FOSS 而言，代表作為 **Semantic MediaWiki** 的 `SPARQLStore`，它把知識圖譜本體放在外部三元組儲存（Fuseki／Virtuoso／Blazegraph／RDF4J／4store）並以 SPARQL 存取[^smw-sparql]。
- **一句話總結**：**「會維護詞彙表的平台，傾向自己擁有它；願意把詞彙表交給外部 SPARQL 端點的，通常是薄層的檢視／中介層，而非資料治理平台。」** 因此判準下的答案是「幾乎沒有」，唯一的 FOSS 貼合者是 Semantic MediaWiki 這類中介層。

---

## 參考文獻

[^om-gh]: OpenMetadata. (n.d.). OpenMetadata: The open context platform [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadata

[^om-kg]: OpenMetadata. (n.d.). Knowledge graph and ontology: SPARQL over the OpenMetadata knowledge graph. Retrieved 2026-12-06, from https://docs.open-metadata.org/v2.1.x/how-to-guides/ontology/knowledge-graph

[^datahub]: DataHub Project. (n.d.). DataHub: A metadata platform for the modern data stack [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/datahub-project/datahub

[^datahub-rdf]: DataHub Project. (n.d.). RDF ingestion source: Import SKOS/OWL/RDFS glossaries. Retrieved 2026-12-06, from https://docs.datahub.com/docs/generated/ingestion/sources/rdf

[^atlas]: Apache Software Foundation. (n.d.). Apache Atlas [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/apache/atlas

[^amundsen]: Amundsen. (n.d.). Amundsen: Data discovery and metadata engine [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/amundsen-io/amundsen

[^egeria]: ODPi. (n.d.). Egeria: Open metadata and governance [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/odpi/egeria

[^egeria-repo]: Egeria Project. (n.d.). Open metadata repository connectors. Retrieved 2026-12-06, from https://egeria-project.org/connectors/

[^egeria-import]: Egeria Project. (n.d.). Glossary OWL/RDF archive parsing (Area 3: Glossary). Retrieved 2026-12-06, from https://egeria-project.org/types/3/

[^egeria-dcat]: Egeria Project. (n.d.). DCAT content pack. Retrieved 2026-12-06, from https://egeria-project.org/

[^metacat]: Netflix. (n.d.). Metacat: A unified metadata exploration API service [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/Netflix/metacat

[^magda]: Magda. (n.d.). Magda: An open data platform [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/magda-io/magda

[^ckan]: CKAN. (n.d.). CKAN: The world's leading open source data portal platform [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/ckan/ckan

[^ckan-dcat]: CKAN. (n.d.). ckanext-dcat: RDF/DCAT serialization and harvesting for CKAN [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/ckan/ckanext-dcat

[^ckan-sparql]: georgepm. (2015). ckanext-sparql: SPARQL query editor for CKAN [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/georgepm/ckanext-sparql

[^dkan]: DKAN. (n.d.). DKAN: Open data platform built on Drupal [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/GetDKAN/dkan

[^geonetwork]: GeoNetwork. (n.d.). core-geonetwork: Geospatial metadata catalogue [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/geonetwork/core-geonetwork

[^geonetwork-issue]: GeoNetwork. (n.d.). Issue #4021 and #5313: Querying SKOS concepts from a SPARQL endpoint. GitHub. Retrieved 2026-12-06, from https://github.com/geonetwork/core-geonetwork/issues/4021

[^smw]: Semantic MediaWiki. (n.d.). Semantic MediaWiki [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/SemanticMediaWiki/SemanticMediaWiki

[^smw-sparql]: Semantic MediaWiki. (n.d.). SPARQLStore README. GitHub. Retrieved 2026-12-06, from https://github.com/SemanticMediaWiki/SemanticMediaWiki/tree/master/src/SPARQLStore

[^topbraid]: TopQuadrant. (n.d.). TopBraid EDG: Enterprise data governance. Retrieved 2026-12-06, from https://www.topquadrant.com/products/topbraid-edg/

[^metaphactory]: metaphacts. (n.d.). metaphactory: Knowledge graph platform. Retrieved 2026-12-06, from https://metaphactory.com/

[^stardog]: Stardog. (n.d.). The Stardog platform. Retrieved 2026-12-06, from https://www.stardog.com/platform/

[^dataworld]: data.world. (n.d.). SPARQLing data.world. Retrieved 2026-12-06, from https://docs.data.world/en/114334-sparqling-data-world.html

[^poolparty]: PoolParty. (n.d.). PoolParty Semantic Suite. Retrieved 2026-12-06, from https://www.poolparty.biz/

[^collibra]: Collibra. (n.d.). Collibra developer documentation. Retrieved 2026-12-06, from https://developer.collibra.com/

[^atlan]: Atlan. (n.d.). Atlan: Data catalog and governance. Retrieved 2026-12-06, from https://atlan.com/
