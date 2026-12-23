# 資料治理 meta 層與 OWL 體系的橋樑：人工血緣三元組能否回流自動化治理？

## 摘要

現代資料治理所稱的「meta 層」通常是指描述資料資產、處理程序、品質、使用情形與治理政策的詮釋資料層（metadata layer），而不是資料本身[^atlan-metadata-kg]。這個層次與 W3C 的 OWL／RDF 語義網體系之間並非直接等同：治理平台多半使用自訂 metamodel、屬性圖（property graph）或事件模型，而 OWL 體系則以 RDF 三元組、OWL 2 本體、SKOS 詞彙表、DCAT 目錄與 PROV-O 血緣本體為基礎[^atlas-types][^datahub-model][^prov-o][^skos][^dcat]。

本文的核心結論是：**兩者之間存在多段式橋樑，但不是單一、原生、雙向直通的標準。** 橋樑至少包含四個層次：

1. **詞彙與模型對齊**：把治理平台中的資料集、欄位、工作、詞彙、政策對應到 DCAT、PROV-O、SKOS、OWL／RDFS 的類別與屬性[^prov-o][^skos][^dcat]。
2. **自動化擷取事件轉 RDF**：實務上已有 OpenLineage 事件到 PROV-O 的轉換模式，把執行期的 Run、Job、Input、Output 對應到 `prov:Activity`、`prov:Entity`、`prov:used`、`prov:wasGeneratedBy` 等概念[^openlineage][^praxis-kg]。
3. **映射規則自動化**：R2RML、RML、YARRRML 等宣告式映射語言本身即以 RDF 表達，能把關聯式或異質來源的 metadata 自動轉成 RDF；Ontop 等 OBDA／虛擬知識圖譜系統則把 SPARQL 改寫成 SQL，不必先實體化三元組[^r2rml][^rml][^rml-ontology][^yarrrml][^ontop][^vkg]。
4. **平台內部的語義層與回流機制**：例如 DataHub 提供 RDF 匯入來源、Business Ontology 與 SPARQL API，能把 SKOS／OWL 詞彙匯入為詞彙表節點並查詢；Apache Atlas 則有自訂 Type System、詞彙表與沿血緣傳遞的分類，但不原生支援 OWL／RDF[^datahub-rdf][^datahub-ontology][^datahub-sparql][^atlas-types][^atlas-glossary]。

因此，「**以人工建構的三元組描述資料血緣，能否回流（return）到以自動化建構的 meta 層治理領域？**」的答案是：**可以，但回流的方式不是把人工三元組直接當成自動化血緣，而是讓人工三元組扮演三種角色：語義標註、宣告式規則、以及推理／驗證前提。** 人工三元組可被匯入平台的詞彙表與業務 metadata，也可作為 RML 映射或 OWL 公理，讓自動化引擎產生更多事實；再搭配 SHACL 驗證、規則式推理與治理平台的分類傳播，形成「自動擷取 → 語義圖 → 人工治理 → 回寫平台 → 再自動擷取」的閉環[^rml-ontology][^prov-o][^datahub-rdf][^atlas-glossary]。但若平台不原生支援 RDF，或 OWL 的開放世界假設與治理所需的封閉世界驗證不一致，就必須靠中介映射與 SHACL 等機制補足[^atlas-types][^shacl]。

---

## 1. 「meta 層」指的是什麼？

「meta 層」不是單一的標準術語，在資料治理實務中至少有三種相近但不同的指涉。

### 1.1 Metadata layer：描述資料的資料

第一種指涉是詮釋資料層，也就是把技術詮釋資料、治理詮釋資料、營運詮釋資料、品質詮釋資料、使用詮釋資料、協作詮釋資料、關聯與血緣、來源（provenance）、語義層（shared vocabularies、taxonomies、domain concepts）與圖資料模型放在同一個治理圖中[^atlan-metadata-kg]。此層回答的是「有哪些資料資產、它們的 schema 與 owner 是誰、它們如何流動、被哪些規則約束」等問題[^datahub-kg-blog]。

在這種意義下，meta 層與 OWL 體系的對應是**詞彙對齊問題**：治理平台裡的資料集可以對應 `dcat:Dataset`，資料處理工作可以對應 `prov:Activity`，詞彙表概念可以對應 `skos:Concept`，欄位之間的衍生關係可以對應 `prov:wasDerivedFrom`[^dcat][^prov-o][^skos]。這種對齊不是自動發生的，而是需要本體設計與映射規則。

### 1.2 Metamodel layer：定義 metadata 型別的模型層

第二種指涉是 metamodel（詮釋資料模型）本身。以 Apache Atlas 為例，它用「型別（types）」定義可治理的 metadata 物件模型，再以「實體（entities）」表示實際的 metadata 物件；其 metatype 包含 Entity、Struct、Classification、Relationship、Enum 與 Business Metadata，且 Entity 與 Classification 支援多重繼承[^atlas-types]。這是一套自訂的輕量本體式 metamodel，但不是 W3C OWL／RDF；它用 JSON 定義型別，並以 JanusGraph 的屬性圖儲存頂點與邊[^atlas-types][^atlas-arch]。

DataHub 的 metamodel 則由 entity、aspect 與 URN 組成：entity 是 metadata 圖中的節點，aspect 是描述某個 facet 的屬性集合，key aspect 的欄位序列化為 URN；schema 以 PDL 定義，事件則以 Metadata Change Proposal（MCP）與 Metadata Change Log（MCL）傳遞[^datahub-model][^datahub-mcp]。這也是自訂模型，而非 OWL 本體。

因此，討論「meta 層與 OWL 的橋樑」時，必須區分：

- **模型層對齊**：把平台的 entity／aspect／type 對應到 OWL 類別與屬性。
- **實例層轉換**：把平台的 metadata 實例轉成 RDF 三元組，或把 RDF 三元組匯入平台。
- **自動化程度**：是由平台自動掃描擷取，還是由人撰寫映射、本體或政策規則。

### 1.3 Ontology layer：帶有邏輯公理的語義模型

第三種指涉是把治理概念提升為形式本體，使用 OWL 2 的類別、屬性、屬性鏈（property chain）、傳遞性與限制式，讓推理機從已宣告事實推導新事實[^owl2-overview]。這與前兩種的差異在於：OWL 提供的是**可推理的語義**，而不只是可查詢的圖結構；但代價是推理複雜度、開放世界假設與模型維護成本[^owl2-overview][^shacl]。

---

## 2. OWL／RDF 體系中的治理相關標準堆疊

OWL 體系不是單一語言，而是一個由多個 W3C 標準組成的堆疊，資料治理可依需求選用：

- **RDF 與 RDFS**：提供三元組資料模型與基本的類別／屬性階層，作為所有上層詞彙的共同語法基礎[^r2rml][^rml]。
- **OWL 2**：提供形式本體語言與不同設定檔（profiles），其中 OWL 2 QL 適合查詢改寫式的 OBDA，OWL 2 RL 適合規則式推理[^owl2-overview][^ontop]。
- **SKOS**：提供概念（Concept）、`prefLabel`、`broader`、`narrower` 等詞彙表結構，適合表達業務詞彙表（business glossary），且不強迫使用者一開始就採用完整的 OWL 推理[^skos][^praxis-kg]。
- **DCAT 3**：提供 Catalog、Dataset、Distribution、DataService 等目錄詞彙，用來描述資料資產與其發佈形式[^dcat][^praxis-kg]。
- **PROV-O**：提供 Entity、Activity、Agent 三個核心類別，以及 `wasGeneratedBy`、`used`、`wasDerivedFrom`、`wasAttributedTo`、`wasAssociatedWith` 等屬性，用來表達來源與血緣；它是 W3C Recommendation，以 OWL 2 表達，設計上可被領域本體擴充[^prov-o]。
- **SHACL**：提供形狀限制式（shapes），用於驗證 RDF 圖是否符合治理規則；這補充了 OWL 開放世界假設下不易表達的封閉世界驗證需求[^shacl][^praxis-tooling]。

PROV-O 對「血緣推理」特別關鍵：它以 OWL 2 表達，提供 Entity、Activity、Agent 三個核心類別，以及 `prov:wasGeneratedBy`、`prov:used`、`prov:wasDerivedFrom` 等屬性，讓血緣可以沿著「實體由活動產生、活動使用另一實體」的結構表達[^prov-o]。PROV-O 本身已為 `wasDerivedFrom` 定義 `owl:propertyChainAxiom`（由 `qualifiedDerivation` 與 `entity` 組成的鏈），使限定形式的衍生關係可推回二元屬性[^prov-o]。至於「由 `wasGeneratedBy` 與 `used` 推導 `wasDerivedFrom`」的規則，則是 PROV-CONSTRAINTS 的 Inference 12（derivation-use），屬於概念層推理規則而非 PROV-O 的 OWL 公理；實作時需以規則引擎或自訂屬性鏈補上[^prov-constraints][^owl2-overview]。

---

## 3. 橋樑一：自動化血緣事件到 RDF／OWL

### 3.1 OpenLineage 是自動化血緣的事件標準

OpenLineage 定義了以 Dataset、Job、Run 為核心的 lineage 事件模型，並提供標準 API 讓排程器、SQL 引擎與資料倉儲在執行期送出事件；其中 RunEvent 描述執行期的 Job Run State Update，JobEvent 與 DatasetEvent 則描述設計期的靜態 metadata 變更[^openlineage]。它是一個開放的產業標準，而不是 OWL 本體[^openlineage]。諸如 Airflow、Spark、dbt、Flink、Dagster 等元件可產生 OpenLineage 事件，Marquez 則是其參考實作，提供血緣圖查詢 API[^praxis-tooling]。

### 3.2 OpenLineage 到 PROV-O 的對應

實務文獻提出「OpenLineage-to-PROV-O bridge」，並給出相當細緻的對應表：OpenLineage 的 Run 對應為 `prov:Activity`（每次執行一個節點）；Job 對應為計畫（Plan，屬於 Entity），由 Run 以 `prov:qualifiedAssociation` 連到 Job 的 `prov:hadPlan`；Input dataset 對應為被活動使用的 Entity，以 `prov:used` 表達；Output dataset 對應為由活動產生的 Entity，以 `prov:wasGeneratedBy` 表達；生產者（operator／team）對應為 Agent，以 `prov:wasAssociatedWith` 與輸出資料集的 `prov:wasAttributedTo` 表達；欄位層級的血緣 facet 對應為欄位粒度的 `prov:wasDerivedFrom`；資料品質 facet 可接到 `dqv:hasQualityMeasurement`；schema facet 則以 `csvw:tableSchema` 與 `csvw:column` 表達[^praxis-kg]。這樣的對應讓自動擷取的事件能進入 RDF 圖，與 SKOS 詞彙表、DCAT 目錄及自訂 OWL 治理本體放在同一個查詢與推理環境中[^praxis-kg][^dcat][^skos]。

需要注意的是，這個 bridge 主要是實務架構文獻提出的模式，並非 W3C 的正式標準；使用時應把它視為可實作的設計模式，而非保證跨工具互通的原生協定[^praxis-kg]。

### 3.3 自動化血緣的價值與限制

自動化擷取的優點是能隨執行持續更新，捕捉實際發生的資料流，而不是文件上宣稱的流程；它可支撐表層與欄位層級的血緣，並可透過 SQL 解析、排程器與倉儲工具取得 lineage[^datahub-lineage-api][^praxis-tooling]。限制則是語義薄弱：事件通常只記錄結構性的 job／dataset 關係，無法自動說明某個轉換「為什麼」發生、業務定義是什麼、哪個關鍵資料元素（CDE）受到影響；這些仍需要人工語義標註[^praxis-kg][^atlan-active]。

---

## 4. 橋樑二：以 R2RML／RML 將關聯式與異質 metadata 自動化為 RDF

### 4.1 R2RML：關聯式資料庫到 RDF 的 W3C 標準

R2RML 是 W3C Recommendation，用於表達從關聯式資料庫到 RDF 資料集的自訂映射；映射本身是一個 RDF 圖，核心概念包含 TriplesMap、LogicalTable、SubjectMap 與 PredicateObjectMap[^r2rml]。這意味著「映射規則」與「治理三元組」使用同一種資料模型：人可以閱讀、版本控制、差異比較，引擎也可以直接執行[^r2rml][^rml-ontology]。

### 4.2 RML：擴展到 CSV、JSON、XML 等異質來源

RML 是 R2RML 的超集，將映射能力從關聯式資料庫擴展到 CSV、TSV、JSON、XML 等異質格式；它沿用 R2RML 的語法風格，映射定義本身仍以 RDF 表達，並具備向後相容性[^rml][^rml-ontology]。RML 社群在 ISWC 2023 提出模組化重構的 RML Ontology，將規格拆成 RML-Core、RML-IO、RML-CC、RML-FNML 與 RML-Star 五個模組，並以 SHACL 形狀驗證映射[^rml-ontology]。RML-Core 的社群群組草案在 2026 年仍持續更新[^rml-core]。

YARRRML 則提供 YAML 形式的人類可讀映射語法，透過解析器轉成 RML，降低手寫 Turtle 的門檻[^yarrrml]。

### 4.3 實體化與虛擬化兩條路線

RDF 產生有兩條主要路線：

- **實體化（materialization）**：由 RML 引擎執行映射，產生實際三元組。Morph-KGC 以 mapping partitions 降低大型資料的執行時間與記憶體消耗，並支援多種關聯式與異質資料來源[^morph-kgc]。SDM-RDFizer 以 RML 解譯器實作最佳化資料結構與關聯代數運算子，用於高效建立 RDF 知識圖[^sdm-rdfizer]。FlexRML 則強調彈性與記憶體效率[^flexrml]。
- **虛擬化（virtualization／OBDA）**：Ontop 讓關聯式資料庫的內容以虛擬知識圖譜呈現，SPARQL 查詢經由本體與 R2RML 映射改寫成 SQL，資料不必搬移到三元組儲存[^ontop][^vkg]。這使 ontology 成為查詢的語義層，而映射規則是連接 ontology 與關聯式 schema 的橋樑[^ontop][^vkg][^obda-survey]。

這兩條路線回答了「人工建構的 mapping 如何驅動自動化」：人工撰寫的 RML／R2RML 規則雖然是人工產物，但它是宣告式的機器可執行規格；只要來源 schema 或資料更新，引擎即可自動產生或查詢新的 RDF 三元組[^r2rml][^rml-ontology][^morph-kgc][^ontop]。

---

## 5. 橋樑三：治理平台內部的語義層

### 5.1 DataHub：RDF 匯入、Business Ontology 與 SPARQL API

DataHub 的 metadata 圖以 entity、aspect、URN 為核心，並以 MCP／MCL 事件流處理變更[^datahub-model][^datahub-mcp]。在語義整合方面，DataHub 提供原生的 RDF 匯入來源，可將 `skos:Concept`、`owl:Class`、`owl:NamedIndividual` 對應為 Glossary Terms，將 IRI 路徑階層對應為 Glossary Nodes，並把 `skos:broader`／`skos:narrower` 對應為詞彙關係；支援 Turtle、RDF/XML、JSON-LD、N3、N-Triples 等格式，並可用 SPARQL CONSTRUCT 做匯入前過濾[^datahub-rdf]。

DataHub 也提供 Business Ontology 功能，讓詞彙表詞彙之間具有具型別、有方向的關係（內建關係包含繼承、包含、同義、反義、翻譯、有效值等），並可透過 Structured Properties 的「Treat as Relationship」機制自訂關係型別，支援方向、遞移性、反向標籤與對應的 RDF 屬性（例如 `skos:broader`、`rdfs:subClassOf`）；官方文件把 ontology 描述為「從關係角度看的詞彙表」，這些邊與血緣、owner 等存在同一個 metadata 圖中[^datahub-ontology]。不過需注意成熟度標示：RDF 匯入來源在文件上標為 Alpha，目前屬 MVP 範圍，只處理詞彙表詞彙、詞彙群組與詞彙關係，不含資料集、血緣與結構化屬性抽取[^datahub-rdf]；自訂關係與 ontology 視覺化則標為 Private Beta，需在 DataHub Cloud v2.2.1 以上或以功能旗標啟用[^datahub-ontology]。

此外，DataHub 提供 SPARQL API，支援 SELECT、ASK、CONSTRUCT，並可選擇以 `X-DataHub-SPARQL-Entailment: rdfs` 啟用 RDFS 推論（包括等價屬性解析、遞移關係與類別階層展開）[^datahub-sparql]。但官方明確說明 DataHub 不是完整的 RDF 資料庫、不儲存三元組，SPARQL 是編譯成有界圖走訪；只支援 SPARQL 子集，不支援 sequence paths（`p1/p2`）、DESCRIBE、INSERT／DELETE 與 named graphs，每個查詢模式必須有已繫結的 IRI 錨點，單次掃描上限為 100,000 條邊，過大或不受支援的查詢會回傳 501 而非默默截斷[^datahub-sparql]。此 API 在 DataHub Cloud v2.2.1 以上提供，開源版需設定 `SPARQL_API_ENABLED=true`[^datahub-sparql]。這代表 DataHub 是「RDF 友善的治理平台」，而不是「RDF 原生三元組儲存」[^datahub-sparql]。

### 5.2 Apache Atlas：自訂 metamodel，而非 OWL

Apache Atlas 的 Type System 定義了 metamodel：型別（types）描述可治理的 metadata 物件，實體（entities）是型別的實例；metatype 包含 Entity、Struct、Classification、Relationship、Enum 與 Business Metadata，並支援單一與多重繼承[^atlas-types]。Atlas 以 JanusGraph 儲存 metadata 的頂點與邊[^atlas-arch]。

血緣方面，Atlas 以 `Process` 型別表示資料轉換，Process 具有 `inputs` 與 `outputs` 兩個 DataSet 陣列，據此形成資料集的血緣 DAG；Hive、HBase、Sqoop、Storm、Kafka 等 hook／bridge 可自動捕捉 metadata 並建立 Process 實體[^atlas-types][^atlas-arch]。詞彙表方面，Atlas Glossary 提供 term、category 與多種語義關係（例如 `synonyms`、`seeAlso`、`isA`、`replacedBy`），並可把詞彙指定給實體；詞彙上的 classification 會自動傳播到被指定詞彙的實體[^atlas-glossary]。

然而，Atlas **不原生支援 OWL／RDF、SPARQL 端點或 OWL 推理機**；其型別定義是 JSON 驅動的自訂模型，而不是 OWL／RDFS 檔案[^atlas-types]。社群中存在實驗性的協力專案嘗試把 OWL＋RDF 資料存入 Atlas，但這並非官方 Apache Atlas 的一部分[^atlas-owl-rdf]。

### 5.3 「Active Ontology」與實務觀點

商業平台的觀點則更務實：Atlan 將 active ontology 定義為「與資料表綁定的業務概念機器可讀模型」，強調版本化、每個定義有 owner、透過 MCP 按需提供 ontology slice 給 AI agent；並明確表示「不一定需要 OWL 或 RDF 才能開始」，大多數團隊先從既有業務詞彙開始，等到需要自動推理時再引入 OWL[^atlan-active]。這種觀點反映出治理實務與語義網理想之間的張力：先建立可維護的詞彙與綁定，再逐漸形式化。

The Data Praxis 的 2026 年分析則把供應商分為兩類：一類是內部即為知識圖的平台（如 DataHub、Atlan），另一類是目錄或血緣工具但提供圖 API（如 Collibra、OpenMetadata、Apache Atlas）；並指出受監管產業常見的架構是以 triple store（如 Stardog、GraphDB）作為標準語義層，搭配 Marquez 承接 OpenLineage，再經 PROV-O bridge 進入治理知識圖[^praxis-tooling][^praxis-kg]。這類分析來自實務部落格，並非同儕審查，但其架構描述可作為實務參考[^praxis-tooling]。

---

## 6. 核心問題：人工血緣三元組能否「返回」自動化 meta 層？

答案是**有條件地可以**。這裡的「返回」可以拆成三種可行的回流路徑，以及一組不可忽略的限制。

### 6.1 路徑 A：人工三元組作為語義標註匯入平台

第一種回流是把人工撰寫的 RDF／OWL／SKOS 三元組匯入治理平台的詞彙表與業務 metadata。DataHub 的 RDF 匯入來源就是此機制的明確例子：人工建立的 `skos:Concept`、`owl:Class` 與 `owl:NamedIndividual` 會被轉成 Glossary Terms，`skos:broader`／`skos:narrower` 會轉成詞彙關係，IRI 路徑會轉成詞彙群組階層；它支援 Turtle、RDF/XML、JSON-LD、N3、N-Triples，並可用 SPARQL CONSTRUCT 在抽取前過濾[^datahub-rdf]。DataHub 的 Business Ontology 更進一步允許人工定義具型別的關係與自訂關係型別，擴充治理圖的語義[^datahub-ontology]。但如前述，這些功能的成熟度與範圍有限，且匯入的是詞彙表層而非資料集或血緣層，因此它是「詞彙回流」的機制，而非整張血緣圖的 RDF 匯入[^datahub-rdf][^datahub-ontology]。

這條路徑的「返回」是**語義層的回寫**：人工三元組不會取代自動擷取到的血緣，而是替自動化 meta 層加上業務定義、政策與問責關係。這也回應了 Atlan 的看法：ontology 的價值在於與實際資料表綁定、被版本化、被審核，而不是脫離資料的抽象本體[^atlan-active]。

### 6.2 路徑 B：人工三元組作為宣告式規則或公理，驅動自動化推論

第二種回流更接近「自動化建構」：人工建立的三元組不是最終答案，而是**機器可執行的規格**。

- **映射規則**：人工撰寫 R2RML／RML／YARRRML 映射，定義來源 schema 與目標 ontology 的對應；映射引擎（Morph-KGC、SDM-RDFizer、FlexRML）或虛擬知識圖譜系統（Ontop）依據規則自動產生或查詢三元組[^r2rml][^rml-ontology][^morph-kgc][^sdm-rdfizer][^flexrml][^ontop]。在這種模式下，人工的映射三元組就是自動化 meta 層的生產規則。
- **本體公理與推理**：人工宣告 `prov:Activity`、`prov:Entity`、`prov:used`、`prov:wasGeneratedBy` 的對應與公理；當自動化系統記錄 activity、input、output 後，可依 PROV-CONSTRAINTS 的 Inference 12（derivation-use）以規則引擎推導 `prov:wasDerivedFrom`，或於領域本體中自訂 OWL 屬性鏈公理補上此推理[^prov-constraints][^prov-o][^owl2-overview]。這使得「人工語義」與「自動事件」在推理層匯合，而不需要人工逐一宣告每一條衍生邊。
- **驗證與治理規則**：人工撰寫 SHACL 形狀，檢查自動產生的 RDF 圖是否違反治理規則（例如缺少 owner、血緣斷裂、分類錯誤）；驗證結果可再回寫成治理平台上的標籤或品質事件[^shacl][^atlas-glossary]。

因此，人工三元組「返回自動化 meta 層」最強的形式不是直接把人工血緣邊塞回資料庫，而是：**人工語義 → 映射／公理／形狀 → 自動化引擎產生與驗證事實 → 回寫治理平台 → 再影響下一次自動擷取**。

### 6.3 路徑 C：人工血緣邊與自動血緣邊共存

第三種回流是直接把人工確認的血緣關係寫入治理平台的血緣圖，與自動擷取的邊共存。例如 DataHub 提供 Python SDK 的 `client.lineage.add_lineage()` 與 GraphQL 的 `updateLineage` mutation 新增資料集或工作層級的 lineage 邊，且 `column_lineage` 參數可接收自訂字典，以「下游欄位 → 上游欄位列表」指定欄位層級對應（僅支援 Dataset→Dataset 血緣）[^datahub-lineage-api]。Atlas 可透過 Process 實體與其 inputs／outputs 表示資料流[^atlas-types]。問題在於：平台不一定區分「系統自動擷取」與「人工宣告」的邊；若不額外標記來源與信任等級，就會把兩種不同可信度的資訊混為一談[^praxis-kg]。

The Data Praxis 將此列為治理知識圖的失敗模式之一，包括「血緣沒有採用 PROV-O」、「實體未解析」、「信任等級洗白（trust-tier laundering）」與「無聲的 schema drift」等[^praxis-kg]。這說明：人工三元組回流必須帶著 provenance 與版本資訊，否則自動化 meta 層的資料品質反而會被污染[^praxis-kg][^prov-o]。

### 6.4 需要中介的原因

之所以需要「橋」，是因為三個層面存在結構性差異：

- **模型差異**：Atlas 使用自訂 Type System 與 JanusGraph 屬性圖；DataHub 使用 entity／aspect／URN 與 PDL schema；它們都不是 RDF 原生儲存[^atlas-types][^atlas-arch][^datahub-model][^datahub-sparql]。
- **語義差異**：OWL 是開放世界假設，推理可能產生未預期的結論；治理規則通常需要封閉世界的驗證與明確的違規判定，因此需搭配 SHACL[^owl2-overview][^shacl]。
- **時間與版本差異**：血緣事件具有時間性（run、version、facet），而 OWL 本體本質上是靜態的類別與公理；若要表達時間與版本，需要 PROV-O 的活動模型、reification 或命名圖等設計[^prov-o][^praxis-kg]。

---

## 7. 建議的整合架構

下圖呈現一個可行的閉環架構：自動化資料平面產生事件與 schema metadata，經由映射與轉換進入語義治理圖，人工的詞彙、關鍵資料元素與政策也進入同一個圖；推理與驗證結果再回寫到治理平台，形成治理閉環。

```mermaid
flowchart LR
  subgraph AUTO["自動化資料平面"]
    SRC["Airflow / Spark / dbt / SQL"]
    DB["關聯式與異質資料來源"]
    SRC -->|"執行事件"| OL["OpenLineage 事件<br/>Dataset / Job / Run"]
    DB -->|"schema 與 profiling"| CAT["Metadata Catalog<br/>DataHub / Atlas / OpenMetadata"]
  end

  subgraph BRIDGE["映射與轉換橋樑"]
    OL -->|"OpenLineage→PROV-O bridge"| KG
    CAT -->|"RML / R2RML 映射"| KG
    MAP["人工撰寫的 RML / R2RML 映射<br/>（本身即 RDF 三元組）"] --> KG
    ONT["OWL 2 / RDFS + SKOS + DCAT"] --> KG
  end

  subgraph MANUAL["人工治理輸入"]
    GL["業務詞彙表 SKOS"] --> KG
    CDE["關鍵資料元素、政策、owner"] --> KG
  end

  KG["治理知識圖譜<br/>PROV-O + DCAT + SKOS + 自訂 OWL"]

  KG -->|"SPARQL 查詢 / OWL 推理<br/>屬性鏈與傳遞性"| Q["血緣追溯、影響分析、合規查詢"]
  KG -->|"SHACL 驗證"| V["治理規則與資料品質檢查"]
  Q --> GOV["治理決策與稽核"]
  V -->|"標籤、分類、事件回寫"| CAT
  GOV -->|"更新詞彙、政策與 CDE"| GL
```

這個架構有三個設計重點：

1. **標準詞彙優先**：以 PROV-O 表示來源與血緣、DCAT 表示資料資產目錄、SKOS 表示業務詞彙、OWL／RDFS 表示領域語義，並用 SHACL 表示治理限制式[^prov-o][^dcat][^skos][^shacl]。
2. **映射即文件**：把 RML／R2RML 映射以及 OpenLineage→PROV-O 的對應規則納入版本控制與審核，讓「人工撰寫的規則」成為可重複執行的自動化資產[^r2rml][^rml-ontology][^praxis-kg]。
3. **區分證據等級**：對自動擷取的血緣與人工宣告的血緣標記不同來源與信任等級；用 PROV-O 的 agent／activity 與平台 metadata 記錄誰在何時宣告了什麼[^prov-o][^datahub-mcp][^praxis-kg]。

---

## 8. 限制與批判性反思

### 8.1 OWL 推理與治理需求不完全吻合

OWL 的開放世界假設適合知識整合與推論，但資料治理常需要「缺少 owner 就是違規」這類封閉世界判定；SHACL 正是為此而存在，應與 OWL 互補而非互相取代[^owl2-overview][^shacl]。此外，不同 OWL 2 profile 的表達力與計算複雜度不同：OBDA 常採用 OWL 2 QL 以便查詢改寫，規則式推理則常用 OWL 2 RL[^ontop][^owl2-overview]。

### 8.2 平台並非 RDF 原生

Atlas、DataHub 等主流平台的儲存與 metamodel 並非 RDF 三元組；DataHub 的 SPARQL API 也是在執行期編譯成圖查詢，而非存在 triple store，且有邊數與查詢子集限制[^datahub-sparql][^atlas-types]。因此，任何「人工三元組回流」都必須經過平台 API、匯入器或自訂映射，語義可能被攤平為詞彙表節點或業務屬性；DataHub 的 RDF 匯入目前僅限詞彙表 MVP 範圍，便是一例[^datahub-rdf]。

### 8.3 人工維護成本與陳舊問題

人工建立的詞彙、CDE 與政策若沒有 owner、版本控制與審核流程，很容易過時；Atlan 強調 active ontology 必須綁定資料表、版本化並由專人審核，正是對此問題的回應[^atlan-active]。The Data Praxis 也把「CDE 計畫腐化」與「政策只以文件存在而非圖節點」列為失敗模式[^praxis-kg]。因此，回流機制必須配套治理流程，否則人工三元組只會成為另一個孤島。

### 8.4 來源偏誤

本文引用的部分架構分析來自供應商（Atlan、DataHub）與實務部落格（The Data Praxis）的文章，具有商業立場與行銷成分；相較之下，R2RML、PROV-O、SKOS、DCAT 是 W3C 標準，RML、Morph-KGC、SDM-RDFizer、Ontop 則有同儕審查論文支持[^r2rml][^prov-o][^skos][^dcat][^rml-ontology][^morph-kgc][^sdm-rdfizer][^ontop]。讀者應以標準與論文作為技術判斷基礎，把供應商文章視為實務趨勢的補充[^atlan-active][^praxis-tooling]。

---

## 9. 結論

現代資料治理的 meta 層與 OWL 體系之間存在橋樑，但它是**多段式、需要中介的橋樑**，而非單一雙向標準。自動化擷取的血緣事件（如 OpenLineage）可透過對應模式轉為 PROV-O 三元組；關聯式與異質來源的 metadata 可透過 R2RML／RML 映射自動產生或虛擬化為 RDF；治理平台的詞彙表與語義層則可透過 RDF 匯入、Business Ontology 與 SPARQL API 與 OWL／SKOS 體系接軌[^openlineage][^praxis-kg][^r2rml][^rml-ontology][^datahub-rdf][^datahub-sparql]。

至於「以人工建構的三元組描述資料血緣，能否返回自動化建構的 meta 層治理領域」：**可以，但應理解為語義、規則與驗證的回流，而不是取代自動化擷取。** 人工三元組可作為 SKOS／OWL 詞彙匯入平台、作為 RML 映射與 OWL 公理驅動自動產生事實、作為 SHACL 形狀進行驗證，並把結果回寫成平台上的詞彙、分類或血緣邊[^datahub-rdf][^rml-ontology][^prov-o][^shacl][^atlas-glossary]。成功的關鍵在於：採用標準詞彙、建立明確映射、區分自動與人工證據等級、以 SHACL 補足封閉世界治理需求，並把人工維護納入版本化與審核流程[^prov-o][^shacl][^atlan-active][^praxis-kg]。

---

[^atlan-metadata-kg]: Winks, E. (2026-02-11). *What is a metadata knowledge graph & why it matters in 2026?* Atlan. https://atlan.com/know/metadata-knowledge-graph/

[^atlas-types]: Apache Software Foundation. (n.d.). *Type system*. Apache Atlas. https://atlas.apache.org/2.0.0/TypeSystem.html

[^atlas-arch]: Apache Software Foundation. (n.d.). *Architecture*. Apache Atlas. https://atlas.apache.org/1.1.0/Architecture.html

[^atlas-glossary]: Apache Software Foundation. (n.d.). *Glossary*. Apache Atlas. https://atlas.apache.org/2.0.0/Glossary.html

[^atlas-owl-rdf]: jvprosser. (n.d.). *ins-owl-rdf-atlas* [Unversioned repository]. GitHub. Retrieved 2026-12-23, from https://github.com/jvprosser/ins-owl-rdf-atlas

[^datahub-model]: DataHub Project. (n.d.). *Metadata model*. DataHub documentation. https://docs.datahub.com/docs/metadata-modeling/metadata-model

[^datahub-mcp]: DataHub Project. (n.d.). *Metadata change proposal (MCP) and metadata change log (MCL)*. DataHub documentation. https://docs.datahub.com/docs/advanced/mcp-mcl

[^datahub-rdf]: DataHub Project. (n.d.). *RDF ingestion source*. DataHub documentation. https://docs.datahub.com/docs/generated/ingestion/sources/rdf

[^datahub-ontology]: DataHub Project. (n.d.). *Business ontology*. DataHub documentation. https://docs.datahub.com/docs/features/feature-guides/ontology/overview

[^datahub-lineage-api]: DataHub Project. (n.d.). *Lineage*. DataHub documentation. https://docs.datahub.com/docs/api/tutorials/lineage

[^datahub-sparql]: DataHub Project. (n.d.). *SPARQL API*. DataHub documentation. https://docs.datahub.com/docs/features/feature-guides/ontology/sparql-api

[^datahub-kg-blog]: DataHub. (n.d.). *What is a metadata knowledge graph?* [Unarchived blog post]. Retrieved 2026-12-23, from https://datahub.com/blog/metadata-knowledge-graph/

[^prov-o]: Lebo, T., Sahoo, S., & McGuinness, D. (2013-04-30). *PROV-O: The PROV ontology*. World Wide Web Consortium. https://www.w3.org/TR/prov-o/

[^prov-constraints]: Cheney, J., Missier, P., & Moreau, L. (2013-04-30). *PROV-CONSTRAINTS: Constraints of the PROV data model*. World Wide Web Consortium. https://www.w3.org/TR/prov-constraints/

[^skos]: Miles, A., & Bechhofer, S. (2009-08-18). *SKOS Simple Knowledge Organization System Reference*. World Wide Web Consortium. https://www.w3.org/TR/skos-reference/

[^dcat]: W3C Dataset Exchange Working Group. (2024-08-22). *Data Catalog Vocabulary (DCAT) – Version 3*. World Wide Web Consortium. https://www.w3.org/TR/vocab-dcat-3/

[^shacl]: W3C. (2017-07-20). *Shapes Constraint Language (SHACL)*. World Wide Web Consortium. https://www.w3.org/TR/shacl/

[^owl2-overview]: W3C OWL Working Group. (2012-12-11). *OWL 2 Web Ontology Language Document Overview* (2nd ed.). World Wide Web Consortium. https://www.w3.org/TR/owl2-overview/

[^r2rml]: Das, S., Sundara, S., & Cyganiak, R. (2012-09-27). *R2RML: RDB to RDF Mapping Language*. World Wide Web Consortium. https://www.w3.org/TR/r2rml/

[^rml]: Dimou, A., Vander Sande, M., Colpaert, P., Verborgh, R., Mannens, E., & Van de Walle, R. (2014). RML: A generic language for integrated RDF mappings of heterogeneous data. In *Proceedings of the 7th Workshop on Linked Data on the Web (LDOW 2014)*. http://ceur-ws.org/Vol-1184/ldow2014_paper_01.pdf

[^rml-ontology]: Iglesias-Molina, A., Van Assche, D., Arenas-Guerrero, J., De Meester, B., Debruyne, C., Jozashoori, S., Maria, P., Michel, F., Chaves-Fraga, D., & Dimou, A. (2023). The RML ontology: A community-driven modular redesign after a decade of experience in mapping heterogeneous data to RDF. In *The Semantic Web – ISWC 2023* (pp. 152–175). Springer. https://doi.org/10.1007/978-3-031-47243-5_9

[^rml-core]: Maria, P., Dimou, A., & Chaves-Fraga, D. (Eds.). (2026-03-16). *RML-Core: Specification* (Draft Community Group Report). World Wide Web Consortium. https://w3id.org/rml/core/spec

[^yarrrml]: Van Assche, D., De Meester, B., Heyvaert, P., & Dimou, A. (2026-12-17). *YARRRML* (Version 2.0.0). World Wide Web Consortium Knowledge Graph Construction Community Group. https://w3id.org/yarrrml/spec

[^morph-kgc]: Arenas-Guerrero, J., Chaves-Fraga, D., Toledo, J., Pérez, M. S., & Corcho, O. (2024). Morph-KGC: Scalable knowledge graph materialization with mapping partitions. *Semantic Web*, *15*(1), 1–20. https://doi.org/10.3233/SW-223135

[^sdm-rdfizer]: Iglesias, E., Jozashoori, S., Chaves-Fraga, D., Collarana, D., & Vidal, M.-E. (2020). SDM-RDFizer: An RML interpreter for the efficient creation of RDF knowledge graphs. In *Proceedings of the 29th ACM International Conference on Information & Knowledge Management (CIKM 2020)*. https://doi.org/10.1145/3340531.3412881

[^flexrml]: Freund, M., Schmid, S., Dorsch, R., & Harth, A. (2024). FlexRML: A flexible and memory efficient knowledge graph materializer. In *The Semantic Web – ESWC 2024* (pp. 40–56). Springer. https://doi.org/10.1007/978-3-031-60635-9_3

[^ontop]: Calvanese, D., Cogrel, B., Komla-Ebri, S., Kontchakov, R., Lanti, D., Rezk, M., Rodriguez-Muro, M., & Xiao, G. (2017). Ontop: Answering SPARQL queries over relational databases. *Semantic Web*, *8*(3), 471–487. https://doi.org/10.3233/SW-160217

[^vkg]: Xiao, G., Ding, L., Cogrel, B., & Calvanese, D. (2019). Virtual knowledge graphs: An overview of systems and use cases. *Data Intelligence*, *1*(3), 201–223. https://doi.org/10.1162/dint_a_00011

[^obda-survey]: Xiao, G., Calvanese, D., Kontchakov, R., Lembo, D., Poggi, A., Rosati, R., & Zakharyaschev, M. (2018). Ontology-based data access: A survey. In *Proceedings of the 27th International Joint Conference on Artificial Intelligence (IJCAI 2018)*.

[^openlineage]: OpenLineage. (n.d.). *Object model*. OpenLineage documentation (version 1.56.0). Retrieved 2026-12-23, from https://openlineage.io/docs/spec/object-model/

[^praxis-kg]: The Data Praxis. (n.d.). *Knowledge graphs for data governance: Lineage, CDEs, and master data as a graph* [Unarchived blog post]. Retrieved 2026-12-23, from https://thedatapraxis.com/blog/knowledge-graph-data-governance/

[^praxis-tooling]: The Data Praxis. (n.d.). *The knowledge graph tool and technology landscape: An honest vendor map for 2026* [Unarchived blog post]. Retrieved 2026-12-23, from https://thedatapraxis.com/blog/knowledge-graph-tooling-landscape/

[^atlan-active]: Winks, E. (2026-05-19). *What is an active ontology? Definition and how agents use it*. Atlan. https://atlan.com/know/what-is-active-ontology/
