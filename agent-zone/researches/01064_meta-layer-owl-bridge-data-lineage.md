# 現代資料治理的 meta 層與 OWL 體系之間的橋樑：以 RDF 三元組描述資料血緣

## 摘要

存在橋樑，而且不是單一產品或單一 API，而是一組 W3C 語意網標準的組合：以 RDF 三元組作為資料互通格式，以 OWL 2 作為本體與推理層，以 PROV-O 描述資料血緣與歷程，以 DCAT 3 描述資料目錄，以 SKOS 描述詞彙表，以 DQV 描述資料品質，並以 SHACL 做封閉世界驗證[^prov-o][^dcat3][^skos][^dqv][^shacl]。在實務上，現代資料治理的「meta 層」通常指資料目錄、中繼資料管理、主動中繼資料（active metadata）、資料血緣、詞彙表與治理政策所在的橫向控制層；這個層與 OWL 體系的接點，主要是「語意中繼資料層」（semantic metadata layer），而非把整個資料平台改造成三元組資料庫[^data-mesh][^ibm-metadata][^ibm-fabric][^dama][^alation]。

最直接的血緣橋樑是 W3C 的 PROV-O。PROV-O 本身是以 OWL 2 定義的本體，核心類別為 `prov:Entity`、`prov:Activity`、`prov:Agent`，核心性質包含 `prov:wasGeneratedBy`、`prov:used`、`prov:wasDerivedFrom`、`prov:wasAttributedTo`、`prov:wasAssociatedWith` 等[^prov-o][^prov-overview]。一筆資料血緣可以化約為三元組，例如「清理後訂單表 v2 由 ETL 執行產生、且衍生自原始訂單表 v1」：

```turtle
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix ex:   <https://example.org/> .

ex:order_clean_v2 a prov:Entity ;
    prov:wasGeneratedBy ex:etl_run_2026_09_01 ;
    prov:wasDerivedFrom ex:order_raw_v1 ;
    prov:wasAttributedTo ex:data_platform_team .

ex:etl_run_2026_09_01 a prov:Activity ;
    prov:used ex:order_raw_v1 ;
    prov:wasAssociatedWith ex:airflow ;
    prov:startedAtTime "2026-09-01T02:00:00Z"^^xsd:dateTime ;
    prov:endedAtTime   "2026-09-01T02:15:00Z"^^xsd:dateTime .

ex:airflow a prov:SoftwareAgent .
```

上述三元組的意義是：RDF 以主語、謂語、受詞描述事實，OWL 則在 RDF 之上定義類別、性質與邏輯公理，讓機器可以檢查一致性或推論隱含知識[^rdf-primer][^owl2]。因此「以三元組描述資料血緣」在標準層面是成熟做法；真正的問題是現代治理工具是否原生採用，以及如何把事件式血緣管線對映到本體。

## 1. 先界定「meta 層」是什麼

「meta 層」不是 W3C 的正式術語，較接近資料架構與治理實務的統稱。不同框架的用法如下：

- **Data Mesh**：中繼資料被視為每個資料產品（data product）的內建組件，與程式碼、資料、基礎設施並列；治理透過聯邦式計算治理（federated computational governance）標準化語意、語法、品質與政策中繼資料的模型[^data-mesh]。
- **Data Fabric**：強調「聯邦式主動中繼資料」（federated active metadata），以知識圖譜、語意與 AI 持續分析與統一中繼資料，驅動虛擬化、自助存取、自動治理與血緣追蹤[^ibm-fabric]。
- **DAMA-DMBOK**：把「中繼資料管理」列為核心知識領域之一，涵蓋業務、技術、操作與治理中繼資料，並以中繼資料儲存庫、目錄與中繼資料架構作為橫向整合層[^dama]。
- **資料目錄**：常被描述為集中化的中繼資料層或「單一玻璃窗」，彙整描述性、技術性、治理性與操作性的中繼資料，支援探索、理解與信任[^alation]。
- **W3C DCAT**：則提供一個標準化的 RDF 詞彙表，讓資料目錄中的資料集描述可以跨目錄聯邦與互通，可視為「目錄式 meta 層」的正式語意模型[^dcat3]。

因此，本文所稱的 meta 層，是指橫跨資料平台、資料目錄、治理與消費端的「中繼資料與控制平面」。它與 OWL 體系的橋樑，是把這個平面中的實體、關係、詞彙、血緣、品質與政策，映射到 RDF/OWL 的語意模型。

## 2. 橋樑的整體形狀：W3C 語意網堆疊

OWL 不是單獨存在的；它建立在 RDF、RDFS 之上，並與其他 W3C 詞彙表共同構成資料治理的語意層。可把橋樑分成四層：

1. **語彙與目錄層**：DCAT 3、SKOS、DPROD 等，描述資料集、目錄、資料產品、詞彙與分類（其中 DPROD 為 OMG 標準化中的規格，非 W3C 標準）[^dcat3][^skos][^dprod]。
2. **血緣與歷程層**：PROV-O（以及 PROV-DM 資料模型），描述實體、活動、代理及其生成、使用、衍生與歸屬關係。
3. **品質與驗證層**：DQV 描述品質度量與詮釋資料；SHACL 以形狀（shapes）驗證 RDF 圖是否滿足規則。
4. **推理與查詢層**：OWL 2 提供本體公理與推理；SPARQL 提供圖形查詢；JSON-LD 提供 JSON 生態的語意序列化。

```mermaid
flowchart LR
  subgraph MG["現代資料治理 meta 層"]
    CAT["資料目錄"]
    GL["業務詞彙表"]
    LIN["資料血緣"]
    DQ["資料品質"]
    POL["政策與所有權"]
  end

  subgraph SW["W3C 語意網橋樑"]
    RDF["RDF 三元組"]
    OWL["OWL 2 本體與推理"]
    PROV["PROV-O 血緣本體"]
    DCAT["DCAT 3 目錄本體"]
    SKOS["SKOS 詞彙本體"]
    DQV["DQV 品質本體"]
    SHACL["SHACL 驗證"]
  end

  CAT --> DCAT
  GL --> SKOS
  LIN --> PROV
  DQ --> DQV
  POL --> SHACL
  DCAT --> RDF
  PROV --> RDF
  SKOS --> RDF
  DQV --> RDF
  RDF --> OWL
  SHACL --> RDF
```

這個架構的重點不是「所有東西都存成三元組」，而是「治理中繼資料可以用三元組表達，並透過本體與查詢語言互通」。實務上可以由事件式系統或關聯式目錄作為操作層，再將需要的治理視角匯出或對映成 RDF 圖。

## 3. 血緣的核心橋樑：PROV-O 是以 OWL 2 定義的本體

W3C 的 PROV-O 是 PROV 家族的一員，於 2013-04-30 成為 W3C Recommendation；它提供 OWL 2 本體，將 PROV 資料模型中的實體、活動、代理與關係表達成 RDF/OWL[^prov-o][^prov-overview]。其命名空間為 `http://www.w3.org/ns/prov#`，核心詞彙包括：

- **類別**：`prov:Entity`（被生成、使用或衍生的東西）、`prov:Activity`（隨時間發生並作用於實體的事情）、`prov:Agent`（對活動或實體負有責任的人、組織或軟體）。
- **關係**：`prov:wasGeneratedBy`（實體由某活動生成）、`prov:used`（活動使用某實體）、`prov:wasDerivedFrom`（實體衍生自另一實體）、`prov:wasInformedBy`（活動受另一活動影響）、`prov:wasAttributedTo`（實體歸屬於某代理）、`prov:actedOnBehalfOf`（代理代表另一代理行動）。
- **時間與角色**：`prov:startedAtTime`、`prov:endedAtTime`，以及限定關係（qualified relations）中的角色與活動連結。

PROV-O 也採用「限定關係」模式，避免把時間、角色、活動等細節硬塞進單一三元組。例如要表達欄位層級的血緣與轉換活動，可用 `prov:qualifiedDerivation` 連到 `prov:Derivation` 節點，再描述其活動、來源實體與角色：

```turtle
ex:column_order_id_v2 a prov:Entity ;
    prov:wasDerivedFrom ex:column_order_id_v1 ;
    prov:qualifiedDerivation [
        a prov:Derivation ;
        prov:hadActivity ex:etl_run_2026_09_01 ;
        prov:entity ex:column_order_id_v1 ;
        prov:hadRole ex:sourceColumn
    ] .
```

這種表達方式的優點是：血緣不只是「表 A 到表 B」的邊，而是可追溯的「哪個活動、在什麼時間、用什麼角色、從哪個版本、經過什麼轉換」的圖。對資料治理而言，這正是審計、影響分析、資料品質責任歸屬與法規遵循所需的結構化證據。

### 3.1 與現代血緣事件標準的對映

現代資料平台常見的 OpenLineage 以事件為核心，定義 `Dataset`、`Job`、`Run` 三個主要實體，並以 facets 擴充中繼資料；其規格以 OpenAPI/JSON 表示，並非 RDF 或 OWL[^openlineage][^openlineage-repo]。這不妨礙對映：

- `Dataset` 可概念對映到 `prov:Entity`。
- `Job` 可概念對映到 `prov:Activity` 或其計畫（plan）；`Run` 是一次具體的 `prov:Activity` 執行。
- 執行者、排程器或平台可對映到 `prov:Agent` 或 `prov:SoftwareAgent`。
- `used`、`wasGeneratedBy`、`wasDerivedFrom` 可承接血緣事件中的輸入、輸出與衍生關係。
- OpenLineage 的 facets 可視為對限定關係或實體屬性的擴充；實際對映時應保留原始事件 ID、時間戳與版本資訊。

需強調這是「概念對映」，不是 OpenLineage 官方定義的 RDF 綁定。若要正式落地，應在治理平台建立明確的對映規則與可逆的識別碼策略。

## 4. 目錄與血緣的對齊：DCAT 3 直接匯入 PROV-O

若說 PROV-O 是血緣本體，DCAT 3 就是資料目錄的正式本體，而且兩者之間有 W3C 層級的對齊機制。DCAT 3 於 2024-08-22 成為 W3C Recommendation，規格明言 DCAT 是「以 OWL 2 本體形式、使用 RDF Schema 形式化」的詞彙表，命名空間為 `http://www.w3.org/ns/dcat#`[^dcat3][^w3c-press-dcat]。其核心類別包括：

- `dcat:Catalog`：策展後的資源目錄，為 `dcat:Dataset` 的子類。
- `dcat:Dataset`：由單一來源發布或策展的資料集合，為 `dcat:Resource` 的子類。
- `dcat:Distribution`：資料集的可存取形式，例如下載檔案或 API。
- `dcat:DataService`：提供資料探索、存取或處理功能的站點或端點。
- `dcat:DatasetSeries`：DCAT 3 新增，表示一組分別發布但共享特徵的資料集。

更重要的是 DCAT 3 與 PROV-O 的對齊機制[^dcat3][^dcat-prov]：

- DCAT 3 本體以 `owl:imports` 匯入 PROV-O。
- 在 DCAT-PROV 對齊圖中，`dcat:Resource`、`dcat:CatalogRecord`、`dcat:Distribution` 被宣告為 `prov:Entity` 的子類；`dcat:Relationship` 為 `prov:EntityInfluence` 的子類。
- `dcat:Catalog` 被連結到 `prov:Collection`，目錄成員關係使用 `prov:hadMember` 的子性質，如 `dcat:dataset`、`dcat:catalog`、`dcat:service`。
- `dcat:qualifiedRelation` 是 `prov:qualifiedInfluence` 的子性質；DCAT 也直接使用 `prov:qualifiedAttribution`。
- Dublin Core 的 `dct:publisher`、`dct:creator` 被對齊為 `prov:wasAttributedTo` 的子性質；`dct:source` 對齊為 `prov:wasDerivedFrom`；`dcat:previousVersion` 對齊為 `prov:wasRevisionOf`。

DCAT 3 的「Dataset provenance」章節也明確建議：資料集的來源或業務脈絡可用 PROV-O 描述，主要起點是 `prov:wasGeneratedBy`，並可用 `prov:wasAttributedTo` 連結生產代理、用 `prov:wasDerivedFrom` 連結前身資料集[^dcat3]。需要注意，`dcat-prov.ttl` 自身的註解指出該對齊圖是暫行且不完整的（provisional and incomplete），主要是為了後續發展與展示模組化對齊策略；因此實務上應把它視為官方提供的對齊起點與可檢驗的公理集合，而不是宣稱所有 DCAT 與 PROV 概念都已完備對應[^dcat-prov]。儘管如此，這表示「資料目錄的 meta 層」與「OWL/PROV 血緣層」之間不只有概念相似，而是已有標準本體的匯入與可機器檢驗的對齊公理。

## 5. 治理所需的其它本體：SKOS、DQV、DPROD 與 SHACL

### 5.1 SKOS：業務詞彙表與受控詞彙

SKOS 於 2009-08-18 成為 W3C Recommendation，提供 RDF 詞彙表來表達詞彙表、分類法、主題標目與受控詞彙[^skos]。核心概念包括 `skos:Concept`、`skos:ConceptScheme`、`skos:prefLabel`、`skos:altLabel`、`skos:definition`、`skos:broader`、`skos:narrower`、`skos:related`，以及跨詞彙對映的 `skos:exactMatch`、`skos:closeMatch`、`skos:broadMatch`、`skos:narrowMatch`。對資料治理而言，SKOS 的價值在於：業務術語、資料欄位定義、分類階層與跨系統同義詞可以用 URI 與三元組表達，並與資料集、血緣、品質註記連結。它不等同於 OWL 的邏輯公理，但可作為 OWL 本體的詞彙基礎與對齊層。

### 5.2 DQV：資料品質詞彙

W3C 的 Data Quality Vocabulary（DQV）於 2016-12-15 發布，是 W3C Working Group Note（非 Recommendation），提供描述資料品質度量、品質註記、品質政策與品質詮釋資料的 RDF 詞彙；其核心類別包括 `dqv:QualityMeasurement`、`dqv:Metric`、`dqv:QualityAnnotation`、`dqv:QualityPolicy`，並以 `dqv:computedOn` 連結到 `dcat:Dataset` 或 `dcat:Distribution`[^dqv]。DQV 明確定位為 DCAT 的延伸，並重用 PROV-O 表達品質資訊的衍生與歸屬（例如 `prov:wasDerivedFrom`、`prov:wasGeneratedBy`、`prov:wasAttributedTo`、`prov:Activity`）[^dqv]。DCAT 3 也在品質章節中示範如何組合 DQV、PROV-O 與 EARL 來表達「對某品質標準的符合程度」及「符合性測試的細節」，並把測試活動視為 `prov:Activity`[^dcat3]。因此，品質治理不是獨立於血緣之外的孤島：一次品質測試可以被描述成 PROV 活動，測試結果可以連結到被測資料集與測試代理。

### 5.3 DPROD：資料產品詞彙

DPROD（Data Product Ontology）不是 W3C 標準，而是由 Enterprise Knowledge Graph Foundation（EKGF）資料產品工作組發起、提交至 Object Management Group（OMG）標準化的規格；截至 2026-09，版本為 1.0 beta 2，命名空間為 `https://www.omg.org/spec/DPROD/`[^dprod]。其核心類別 `dprod:DataProduct` 是 `dcat:Resource` 的子類，本體以 `owl:imports` 匯入 DCAT；`dprod:dataProductOwner` 的範圍是 `prov:Agent`，並與 ODRL、SHACL、DQV 等詞彙整合，另有 `dprod:inputPort`、`dprod:outputPort`、`dprod:inputDataset`、`dprod:outputDataset` 等屬性描述資料產品的輸入與輸出介面[^dprod]。OpenMetadata Standards 的本體也使用 DPROD 前綴來表示資料產品[^om-standards][^om-ttl]。DPROD 的定位是把「資料產品」的產品、介面、所有權、生命周期與品質承諾等治理概念，接到 DCAT/PROV 的目錄與血緣模型上；對於採用 Data Mesh 或資料產品治理的組織，這是將資料產品管理與 OWL 體系連接的另一個接點，但應注意其標準化狀態仍在 beta，而非已凍結的 W3C Recommendation[^dprod]。

### 5.4 SHACL：封閉世界驗證，補 OWL 的不足

OWL 以開放世界假設（open-world assumption）與描述邏輯推理為核心：資料中沒說的事不代表不存在，某個「違反」在 OWL 中可能只是推論出新知識，而不是錯誤[^shacl][^owl2]。但資料治理需要的是「這筆中繼資料是否符合規則」的封閉世界檢查，例如：每個資料集必須有 owner、`prov:wasGeneratedBy` 至少出現一次、版本日期必須符合 `xsd:date` 格式、敏感欄位必須有分類標籤。SHACL 正是為此設計的 W3C Recommendation（2017-07-20）；它以 `sh:NodeShape`、`sh:PropertyShape`、`sh:targetClass`、`sh:minCount`、`sh:maxCount`、`sh:datatype`、`sh:pattern`、`sh:in`、`sh:class` 等描述形狀，並產生標準化的 `sh:ValidationReport`，包含 `sh:Violation`、`sh:Warning`、`sh:Info` 等嚴重度[^shacl]。SHACL 與 OWL 是互補而非替代：OWL 定義領域本體與推理，SHACL 驗證實例資料與治理規則；SHACL Advanced Features 也提供規則式推論，適合輕量、確定的推論需求[^shacl]。

### 5.5 OWL 2 的推理與查詢

OWL 2 於 2009-10-27 成為 W3C Recommendation，提供基於描述邏輯（OWL 2 DL 對應 SROIQ(D)）的正式語意，以及三個可計算性較佳的子語言[^owl2][^owl2-profiles]：

- **OWL 2 EL**：多項式時間分類，適合大型分類體系（如生醫本體）。
- **OWL 2 QL**：以查詢為導向，可將本體查詢改寫為 SQL，適合關聯式資料庫上的語意查詢。
- **OWL 2 RL**：以規則為導向，可用規則引擎或 RDF 儲存上的規則實作，適合可擴展的實例推論。

對資料治理的啟示是：不需要一開始就採用 OWL 2 DL 的完整推理。若目標是「用本體查詢資料目錄與血緣」，OWL 2 QL 或 RL 往往更務實；若目標是複雜的一致性檢查與分類，才考慮 OWL 2 DL 與描述邏輯推理器。查詢層則可用 SPARQL 1.1 對 RDF 圖進行查詢[^sparql]；JSON 生態可用 JSON-LD 1.1 的 context 將 JSON 文件映射到 RDF[^jsonld]。

## 6. 現代治理工具的實際落點

### 6.1 OpenLineage：事件式血緣的事實標準，但不是 RDF

OpenLineage 是事件式開放標準，核心模型為 `Dataset`、`Job`、`Run`，以 facets 擴充中繼資料；規格以 OpenAPI/JSON Schema 定義，參考實作 Marquez 使用 PostgreSQL[^openlineage][^openlineage-repo][^marquez]。截至 2026-12-23 的 GitHub 星數，OpenLineage 約 2.8k stars，Marquez 約 2.3k stars[^openlineage-repo][^marquez]。它的強項是管線執行期的血緣事件捕獲與跨工具互通；弱項是沒有原生 RDF/OWL 模型。因此，OpenLineage 與 OWL 體系的橋樑是「對映層」：將事件中的 Dataset/Job/Run 與 facets 映射到 PROV-O 的 Entity/Activity/Agent，再匯出或儲存為 RDF 圖。

### 6.2 OpenMetadata：有明確 RDF/OWL 匯出的目錄平台

OpenMetadata 主專案約 16.2k stars（2026-12-23），自稱是中繼資料知識圖譜，涵蓋技術中繼資料、資料品質、血緣、欄位層級血緣、所有權、政策、詞彙表、分類與資料產品等[^om-repo]。其 Standards 子專案提供 OpenMetadata Standards v2.1.1（2026-12），文件宣稱包含 OWL 2 本體、RDF 1.1、SHACL 形狀、JSON-LD context，並使用 PROV-O 追蹤血緣、SKOS 組織知識、DCAT/DPROD 描述目錄與資料產品[^om-standards]。

在其 OWL 本體中，`openmetadata.ttl` 宣告為 `owl:Ontology`（`owl:versionInfo "2.0.0"`），並以 `owl:imports` 匯入 DCAT、PROV-O、SKOS 等詞彙[^om-ttl]。血緣相關的三元組模式包括[^om-ttl][^om-prov]：

- `om:hasLineage rdfs:subPropertyOf prov:wasGeneratedBy`。
- `om:hasUpstream rdfs:subPropertyOf prov:used`。
- `om:lineageTo rdfs:subPropertyOf prov:wasDerivedFrom`。
- `om:lineageFrom rdfs:subPropertyOf prov:wasGeneratedBy`。
- 欄位層級血緣以 `om:ColumnLineage` 表示，宣告為 `prov:Usage` 的子類，並以 `om:sourceColumn`、`om:targetColumn`、`om:transformationExpression` 描述來源、目標與轉換表達式。

這顯示 OpenMetadata 已經把「現代目錄的血緣模型」直接接上 PROV-O 的性質與類別，讓治理中繼資料可用 RDF/OWL 表達。但需注意：OpenMetadata Standards 是獨立子專案，GitHub 星數僅約 31 stars（2026-12-23），版本與生態仍在早期；主平台的主要儲存與查詢也不必然以三元組儲存庫為核心，較可能是以主平台模型運作、再由 Standards 提供 RDF/OWL/SHACL/JSON-LD 的匯出與對齊能力[^om-std-repo][^om-standards]。因此，它是「有明確橋樑」的案例，但不應簡化成「整個平台是 OWL 三元組資料庫」。

### 6.3 DataHub 與 Egeria：自有中繼資料圖，非原生 RDF/OWL

DataHub 約 13.2k stars（2026-12-23），以自有實體與關係模型（Pegasus/PDL）描述中繼資料，使用關聯式資料庫與搜尋引擎，並透過 GraphQL/REST 查詢；它支援 OpenLineage 事件匯入，但其「context graph」不是 RDF/OWL 知識圖譜[^datahub]。Egeria 約 931 stars（2026-12-23），以自有開放中繼資料型別系統（open metadata type system）與分散式知識圖譜為架構，血緣以自有關係型別（如 DataFlow、ProcessCall、ControlFlow、LineageMapping）描述，並非以 RDF 三元組為核心；它也支援 OpenLineage 作為血緣來源[^egeria][^egeria-lineage]。這兩者與 OWL 體系的橋樑，同樣需要透過對映或匯出，而不是原生本體。

### 6.4 成熟度小結

截至 2026-12-23，可觀察到三個層次：

- **規範層**：PROV-O、DCAT 3、SKOS、SHACL、OWL 2、SPARQL 都是 W3C Recommendation；DQV 則是 W3C Working Group Note，屬於社群實務詞彙而非正式背書的 Recommendation，但仍在 DCAT 3 與學術/產業實作中被引用[^prov-o][^dcat3][^skos][^dqv][^shacl][^owl2][^sparql]。
- **工具層**：OpenLineage 是管線血緣的事件標準，但非 RDF；OpenMetadata 有明確 RDF/OWL 匯出與 PROV-O 對齊；DataHub、Egeria 主要是自有模型中繼資料圖[^openlineage][^om-standards][^datahub][^egeria]。
- **實作層**：大多數企業目錄仍以關聯式或搜尋引擎儲存，RDF/OWL 常作為治理視角、匯出格式或聯邦查詢層，而非唯一操作儲存。

## 7. 建議的橋樑架構與對映步驟

若要把現代的 meta 層接到 OWL 體系，可採用以下架構：操作層保留事件式或關聯式系統，語意層建立 RDF 圖，治理層以 SHACL 與 SPARQL 提供驗證與查詢。

```mermaid
flowchart TB
  subgraph OP["操作層：血緣與目錄"]
    OL["OpenLineage 事件<br/>Dataset / Job / Run + facets"]
    CAT["資料目錄 / 欄位中繼資料"]
    GL["業務詞彙表"]
    DQ["品質測試結果"]
  end

  subgraph MAP["對映與匯出層"]
    MAP1["OpenLineage → PROV-O 對映"]
    MAP2["目錄 → DCAT 3"]
    MAP3["詞彙 → SKOS"]
    MAP4["品質 → DQV"]
    JSONLD["JSON-LD context / RDF 序列化"]
  end

  subgraph SEM["語意層：RDF / OWL"]
    PROV["PROV-O 血緣圖"]
    DCAT["DCAT 3 目錄圖"]
    SKOS["SKOS 詞彙圖"]
    DQV["DQV 品質圖"]
    SHACL["SHACL 形狀與驗證報告"]
    REASON["OWL 2 RL/QL 推理"]
    SPARQL["SPARQL 查詢"]
  end

  OL --> MAP1 --> PROV
  CAT --> MAP2 --> DCAT
  GL --> MAP3 --> SKOS
  DQ --> MAP4 --> DQV
  MAP1 --> JSONLD
  MAP2 --> JSONLD
  MAP3 --> JSONLD
  MAP4 --> JSONLD
  JSONLD --> SEM
  SEM --> SHACL
  SEM --> REASON
  SEM --> SPARQL
```

具體步驟如下：

1. **以事件標準收集血緣**：在 ETL/ELT、排程與查詢引擎埋入 OpenLineage 事件，記錄 Dataset、Job、Run、輸入、輸出、時間與 facets[^openlineage]。
2. **建立穩定的識別碼**：為資料集、欄位、版本、活動與代理指派可持久化的 IRI 或可對映的 URN，避免以實體名稱直接當識別碼。
3. **對映到 PROV-O**：把 Job/Run 對映為 `prov:Activity`，Dataset/欄位版本對映為 `prov:Entity`，執行者對映為 `prov:Agent`；以 `prov:used`、`prov:wasGeneratedBy`、`prov:wasDerivedFrom`、`prov:wasAttributedTo` 建立三元組；需要角色、時間與活動細節時使用限定關係節點。
4. **以 DCAT 3 描述目錄**：把資料集的業務描述、發布者、版本、分布、服務與目錄歸屬對映到 DCAT 3；利用 DCAT 3 對 PROV-O 的 `owl:imports` 與對齊公理，讓目錄與血緣在同一圖中互通[^dcat3][^dcat-prov]。
5. **以 SKOS 管理詞彙**：建立 `skos:ConceptScheme` 與 `skos:Concept`，以 `skos:prefLabel`、`skos:definition`、`skos:broader` 與跨詞彙對映連結業務術語，並用 `skos:exactMatch`/`closeMatch` 對齊外部標準[^skos]。
6. **以 DQV 描述品質**：把品質度量、測試結果、品質政策與品質註記連到資料集與分布；把品質測試活動連到 PROV-O 的 Activity[^dqv][^dcat3]。
7. **以 SHACL 驗證治理規則**：撰寫形狀檢查必填屬性（如 owner、分類、血緣來源、版本日期）、資料型別、值域與基數；將驗證報告納入治理工作流程[^shacl]。
8. **以 OWL 2 RL/QL 與 SPARQL 消費**：依需求選擇推理強度；以 SPARQL 查詢「某欄位的所有上游來源」、「某資料集的所有下游影響」、「未具 owner 的資料集」等問題[^owl2-profiles][^sparql]。

## 8. 限制與批判性反思

第一，「meta 層」是架構與行銷語彙，不是單一標準。Data Mesh、Data Fabric、DAMA-DMBOK、資料目錄與 W3C DCAT 對它的定義與邊界不同；把它直接等同於 OWL 本體會過度簡化[^data-mesh][^ibm-fabric][^dama][^alation][^dcat3]。較準確的說法是：meta 層是治理中繼資料的控制平面，而 OWL 體系是這個平面的一種標準化語意表達方式。

第二，OWL 的開放世界語意不適合直接當作「資料治理規則引擎」。OWL 推理會從公理推論新知識，但不會把「缺少 owner」自動判定為違規；這正是 SHACL 存在的理由[^shacl][^owl2]。實務上應以 OWL 描述本體與分類，以 SHACL 執行封閉世界的資料品質與合規驗證。

第三，PROV-O 表達力強，但成本也高。限定關係、活動、角色、時間與版本會使圖變得龐大；若每個管線事件都完整實例化 PROV-O，查詢與儲存成本可能高於事件式模型。折衷做法是：操作層保留 OpenLineage 事件，語意層只物化治理需要的血緣視角，或採 OWL 2 RL/QL 與 SPARQL 的查詢導向設計[^openlineage][^owl2-profiles][^sparql]。

第四，標準成熟不等於工具原生採用。W3C 的 PROV-O、DCAT 3、SKOS、SHACL、OWL 2 是權威且穩定的 Recommendation，DQV 則是 Working Group Note；但主流治理工具仍以自有模型與關聯式/搜尋儲存為主。OpenMetadata Standards 提供了明確的 RDF/OWL/SHACL/JSON-LD 路徑，但其 GitHub 星數約 31 stars，屬於較新、較小的子專案；OpenLineage 則以 JSON/OpenAPI 為核心，沒有原生 RDF 綁定[^om-std-repo][^openlineage][^openlineage-repo]。因此，評估廠商宣稱的「知識圖譜」或「語意層」時，應區分：是原生 RDF/OWL 儲存與推理，還是 JSON/關聯式模型加上匯出與對映。

第五，來源權威性與時效性需分層看待。W3C Recommendation 屬於高權威的一手來源；W3C Working Group Note（如 DQV）不代表 W3C 會員背書；GitHub 星數是 2026-12-23 的快照，會隨時間變動；廠商文件與顧問文章（如 IBM、Alation）具有行銷與實務導向，適合用來理解產業語彙，但不應取代規範文本。OpenMetadata Standards 的版本與日期來自其官網與本體檔，屬於專案自身陳述，導入前仍應以實際檔案與測試驗證[^om-standards][^om-ttl][^om-prov]。

## 9. 結論

現代資料治理的 meta 層與 OWL 體系之間確實存在橋樑，且可分成三種具體形式：

1. **本體橋樑**：PROV-O 以 OWL 2 定義血緣與歷程的類別與性質；DCAT 3 以 OWL 2 定義目錄，並直接匯入與對齊 PROV-O；SKOS、DQV、DPROD 補足詞彙、品質與資料產品語意[^prov-o][^dcat3][^dcat-prov][^skos][^dqv][^dprod]。
2. **表示橋樑**：RDF 三元組把血緣表示為 `Entity —wasDerivedFrom→ Entity`、`Activity —used→ Entity`、`Entity —wasGeneratedBy→ Activity` 等事實；SPARQL 查詢、OWL 2 推理、JSON-LD 序列化讓這些事實可被機器消費[^rdf-primer][^sparql][^owl2][^jsonld]。
3. **實作橋樑**：OpenLineage 事件可經對映轉成 PROV-O；OpenMetadata Standards 直接提供 OWL/RDF/SHACL/JSON-LD 匯出與 PROV-O 對齊； DataHub、Egeria 等則需透過自模型中繼資料的對映或匯出接入[^openlineage][^om-standards][^datahub][^egeria]。

因此，對「例如以三元組描述資料血緣」的直接回答是：可以，標準做法就是以 PROV-O 為核心，將資料集與欄位視為 `prov:Entity`、將管線執行視為 `prov:Activity`、將人與系統視為 `prov:Agent`，並以 `prov:wasDerivedFrom`、`prov:wasGeneratedBy`、`prov:used` 等三元組描述血緣；若要做到目錄、詞彙、品質與驗證的整合，則以 DCAT 3、SKOS、DQV 與 SHACL 補齊，形成一個以 RDF/OWL 為語意骨幹的治理 meta 層。

## 參考文獻

[^prov-o]: World Wide Web Consortium. (2013-04-30). *PROV-O: The PROV Ontology*. https://www.w3.org/TR/prov-o/
[^prov-overview]: World Wide Web Consortium. (2013-04-30). *PROV-Overview*. https://www.w3.org/TR/prov-overview/
[^dcat3]: World Wide Web Consortium. (2024-08-22). *Data Catalog Vocabulary (DCAT) - Version 3*. https://www.w3.org/TR/vocab-dcat-3/
[^dcat-prov]: World Wide Web Consortium. (n.d.). *DCAT-PROV alignment graph*. Retrieved 2026-12-23, from https://www.w3.org/ns/dcat/prov
[^w3c-press-dcat]: World Wide Web Consortium. (2024-08-22). *Data Catalog Vocabulary (DCAT) - Version 3 is a W3C Recommendation*. https://www.w3.org/news/2024/data-catalog-vocabulary-dcat-version-3-is-a-w3c-recommendation/
[^owl2]: World Wide Web Consortium. (2012-12-11). *OWL 2 Web Ontology Language Overview* (2nd ed.). https://www.w3.org/TR/owl2-overview/
[^owl2-profiles]: World Wide Web Consortium. (2012-12-11). *OWL 2 Web Ontology Language Profiles* (2nd ed.). https://www.w3.org/TR/owl2-profiles/
[^shacl]: World Wide Web Consortium. (2017-07-20). *Shapes Constraint Language (SHACL)*. https://www.w3.org/TR/shacl/
[^skos]: World Wide Web Consortium. (2009-08-18). *SKOS Simple Knowledge Organization System Reference*. https://www.w3.org/TR/skos-reference/
[^dqv]: World Wide Web Consortium. (2016-12-15). *Data on the Web Best Practices: Data Quality Vocabulary* (W3C Working Group Note). https://www.w3.org/TR/vocab-dqv/
[^rdf-primer]: World Wide Web Consortium. (2014-02-25). *RDF 1.1 Primer*. https://www.w3.org/TR/rdf11-primer/
[^sparql]: World Wide Web Consortium. (2013-03-21). *SPARQL 1.1 Query Language*. https://www.w3.org/TR/sparql11-query/
[^jsonld]: World Wide Web Consortium. (2020-07-16). *JSON-LD 1.1*. https://www.w3.org/TR/json-ld11/
[^om-standards]: OpenMetadata. (2026-12). *OpenMetadata Standards* (Version 2.1.1). https://openmetadatastandards.org/
[^om-ttl]: OpenMetadata. (n.d.). *openmetadata.ttl* (Version 2.0.0). https://raw.githubusercontent.com/open-metadata/OpenMetadataStandards/main/rdf/ontology/openmetadata.ttl
[^om-prov]: OpenMetadata. (n.d.). *openmetadata-prov.ttl*. https://raw.githubusercontent.com/open-metadata/OpenMetadataStandards/main/rdf/ontology/openmetadata-prov.ttl
[^om-repo]: OpenMetadata. (n.d.). *OpenMetadata* [GitHub repository]. Retrieved 2026-12-23, from https://github.com/open-metadata/OpenMetadata
[^om-std-repo]: OpenMetadata. (n.d.). *OpenMetadataStandards* [GitHub repository]. Retrieved 2026-12-23, from https://github.com/open-metadata/OpenMetadataStandards
[^openlineage]: OpenLineage. (n.d.). *OpenLineage Documentation*. Retrieved 2026-12-23, from https://openlineage.io/docs/
[^openlineage-repo]: OpenLineage. (n.d.). *OpenLineage* [GitHub repository]. Retrieved 2026-12-23, from https://github.com/OpenLineage/OpenLineage
[^marquez]: Marquez Project. (n.d.). *Marquez* [GitHub repository]. Retrieved 2026-12-23, from https://github.com/MarquezProject/marquez
[^datahub]: DataHub Project. (n.d.). *DataHub* [GitHub repository]. Retrieved 2026-12-23, from https://github.com/datahub-project/datahub
[^egeria]: ODPi. (n.d.). *Egeria* [GitHub repository]. Retrieved 2026-12-23, from https://github.com/odpi/egeria
[^egeria-lineage]: Egeria Project. (n.d.). *Lineage*. Retrieved 2026-12-23, from https://egeria-project.org/concepts/lineage/
[^data-mesh]: Dehghani, Z. (2020-12-03). *Data Mesh Principles and Logical Architecture*. https://martinfowler.com/articles/data-mesh-principles.html
[^ibm-metadata]: IBM. (n.d.). *What is metadata management?*. Retrieved 2026-12-23, from https://www.ibm.com/think/topics/metadata-management
[^ibm-fabric]: IBM. (n.d.). *What is a data fabric?*. Retrieved 2026-12-23, from https://www.ibm.com/think/topics/data-fabric
[^dama]: DAMA International. (n.d.). *DAMA-DMBOK*. Retrieved 2026-12-23, from https://www.dama.org/cpages/body-of-knowledge
[^alation]: Alation. (n.d.). *What is a data catalog?*. Retrieved 2026-12-23, from https://www.alation.com/blog/what-is-a-data-catalog/
[^dprod]: Object Management Group. (2026-09). *Data Product Ontology (DPROD)* (Version 1.0 beta 2). https://www.omg.org/spec/DPROD/
