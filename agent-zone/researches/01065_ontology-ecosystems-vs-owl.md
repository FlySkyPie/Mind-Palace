# 本體論領域是否存在比 OWL 還成熟的生態系？

## 摘要

本文檢視「本體論（ontology）」與相鄰的知識表示領域，探討是否存有在整體生態系上比 W3C 的 OWL（Web Ontology Language）更成熟的替代方案。結論取決於「成熟」的判準：若以形式語意、自動推理能力與標準化程度衡量，OWL 仍是無可取代的標竿；若以實際部署規模、開發者採用度、商業營收與工具鏈活力衡量，Schema.org、以 Neo4j 為首的屬性圖（property graph）生態系，以及 JSON-LD 等，則在各自面向比 OWL 更成熟[^owl-w3c][^owl2-rec][^schema-docs][^neo4j-pr]。此外，LinkML 與 SHACL 分別代表「資料模型框架」與「閉世界驗證」兩條與 OWL 互補的路線，並非 OWL 的直接取代者[^linkml-paper][^linkml-faq][^shacl-rec]。

## 1. 背景：什麼是本體論生態系？

本體論是對某個領域概念、屬性與關係的明確、形式化描述。在資訊科學中，最常見的實作是以 RDF（Resource Description Framework）三元組為基礎，搭配 RDFS、OWL 等語言來表達類別階層、屬性的定義域與值域，以及更複雜的邏輯限制[^owl2-overview]。

一個「本體論生態系」通常包含以下層次：

- **語言與標準**：OWL、RDFS、SKOS、SHACL、Common Logic、GQL 等。
- **序列化與交換格式**：RDF/XML、Turtle、JSON-LD 等。
- **工具**：編輯器（如 Protégé）、推理機（HermiT、ELK、Pellet）、三元組儲存（triple store）、驗證器。
- **方法論與社群**：OBO Foundry、工業本體論社群、標準組織工作組。
- **實際部署**：生物醫學知識庫、企業知識圖譜、網頁結構化資料、政府資料等。

因此，「比 OWL 更成熟」不能只看語言本身，而必須同時比較標準化、工具鏈、採用規模與長期維護狀態。

## 2. OWL 生態系的現況

### 2.1 語言與標準地位

OWL 是 W3C 的正式建議標準。OWL 第一版於 2004 年成為 W3C Recommendation；OWL 2 於 2009-10-27 成為 W3C Recommendation[^owl-w3c][^owl2-rec]。OWL 2 以描述邏輯（Description Logic）為語意基礎，並提供三個子語言（profiles）以在表達力與推理複雜度之間取捨：OWL 2 EL 適合多項式時間推理，OWL 2 QL 適合查詢資料庫，OWL 2 RL 則對應規則化推理[^owl2-profiles]。這套形式語意使 OWL 能支援自動分類、一致性檢查與蘊含（entailment）推理，是其他資料模型難以比擬的優勢[^owl2-overview]。

### 2.2 工具鏈

OWL 的工具鏈相當完整但相對小眾。Stanford 開發的 Protégé 是最主要的 OWL 編輯器，官方社群頁面列出超過 130 萬次下載與 28 個以上版本[^protege-community]；維基百科則記載其註冊使用者超過 30 萬人，並被 OBO Foundry、世界衛生組織 ICD-11、美國國家癌症研究所（NCI）等專案採用[^protege-wiki]。推理機方面，HermiT、ELK、Pellet、FaCT++ 等長期為學術與研究使用；三元組儲存則有 Apache Jena、Eclipse RDF4J、GraphDB、Stardog、Virtuoso 等[^owl2-profiles]。

### 2.3 採用規模

OWL 的採用高度集中在生物醫學與學術領域。OBO Foundry 要求每個註冊本體論至少提供一個 OWL 格式的產品（其「共同格式」原則），註冊清單約有 200 多個本體論，其中約 125 個為活躍狀態[^obo-principle][^obo-registry]。基礎形式本體論（Basic Formal Ontology, BFO）已被標準化為 ISO/IEC 21838-2:2021[^iso-21838-2]；官方使用者清單列出 726 個使用 BFO 的本體論與 86 個機構或專案（清單最後更新於 2024-05-18）[^bfo-users]，並於 2024 年被美國國防部、國家情報總監辦公室與國防部首席數位與人工智慧辦公室共同採用為正式本體論的基礎標準[^bfo-dod]。

相對地，Wikidata 雖被視為大型協作知識圖譜，擁有超過 1.24 億個項目，但其內部資料模型並非 OWL 本體論，而是以 RDF 匯出並提供 SPARQL 查詢；其屬性與 RDFS/OWL 詞彙有部分對應（例如 `instance of` 對應 `rdf:type`、`inverse property` 對應 `owl:inverseOf`），但並非以 OWL 作為主要建模語言[^wikidata-stats][^wikidata-model]。SNOMED CT 擁有數十萬個概念與百萬級關係，其形式模型基於描述邏輯（EL++ 類型的片段），但官方以 RF2 表格格式發布，並非原生 OWL 檔案[^snomed-wiki]。

### 2.4 主要限制與批評

OWL 的批評主要集中在以下幾點：

- **學習門檻高**：OWL 以描述邏輯為基礎，開發者需要理解開放世界假設（Open World Assumption, OWA）、類別表達式與限制條件，對一般軟體工程師並不直觀[^owl-w3c]。
- **推理複雜度高**：OWL 2 DL 的最壞情況推理複雜度極高（NEXPTIME 完備），大型本體論即使使用 ELK 等最佳化推理機，仍面臨擴展性挑戰[^owl2-profiles]。
- **開放世界與實務落差**：大多數資料庫與應用程式採封閉世界假設，OWL 推論出的結果常令實務工作者困惑[^owl-w3c]。
- **缺乏原生 n 元關係**：OWL 無法直接表達超過二元的關係，難以描述關係本身的性質（如時間、地點、確定性），必須以額外模式編碼，語意可能落在形式語意之外[^owl-w3c]。
- **標準停滯**：OWL 2 自 2009 年後未有新一代主要修訂；相較之下，驗證導向的 SHACL 於 2017 年成為 W3C Recommendation，反映出社群關注點向資料驗證與實用建模轉移[^owl2-rec][^shacl-rec]。
- **實際使用模式偏簡單**：對 BioPortal 生物醫學本體論的語法模型調查顯示，多數本體論只使用簡單的 OWL 建構子，複雜建構子並不普遍，顯示 OWL 的完整表達力對多數使用情境是負擔而非資產[^kindermann-2022]。

## 3. 替代與相鄰生態系的比較

```mermaid
flowchart LR
  subgraph RDFSTACK["RDF 語意網堆疊"]
    RDF["RDF 資料模型"]
    OWL["OWL 2<br/>形式語意與推理"]
    SHACL["SHACL<br/>閉世界驗證"]
    SKOS["SKOS<br/>詞彙與索引典"]
    JSONLD["JSON-LD<br/>序列化與網頁資料"]
    SCHEMA["Schema.org<br/>網頁詞彙"]
  end
  subgraph PG["屬性圖生態系"]
    GQL["ISO GQL 39075:2024"]
    NEO["Neo4j 與屬性圖資料庫"]
  end
  subgraph MODEL["資料模型框架"]
    LINKML["LinkML<br/>YAML 多目標產生"]
  end
  subgraph LEGACY["其他本體語言"]
    CL["Common Logic ISO 24707"]
    FLOGIC["F-Logic"]
    CYCL["CycL"]
    TM["Topic Maps ISO 13250"]
    UML["UML / Ecore"]
  end
  LINKML -->|產生| OWL
  LINKML -->|產生| SHACL
  LINKML -->|產生| JSONLD
  SCHEMA -->|常用序列化| JSONLD
  SKOS -->|建構於| RDF
  SHACL -->|驗證| RDF
  OWL -->|建構於| RDF
  SCHEMA -->|以 JSON-LD 發布| JSONLD
```

### 3.1 Schema.org：部署規模最大，但語意最輕

Schema.org 由 Google、Microsoft、Yahoo 與 Yandex 於 2011 年共同發起，是網頁結構化資料的業界詞彙標準。官方統計顯示其詞彙表包含 826 個型別、1,540 個屬性、96 個列舉與 544 個列舉成員（版本 30.1，日期 2026-09-16）[^schema-docs]。官方首頁指出，截至 2024 年已有超過 4,500 萬個網域使用 Schema.org 標記，描述超過 4,500 億個物件[^schema-home]。

從部署規模來看，Schema.org 遠超任何單一 OWL 本體論；但它本質上是共享詞彙，缺乏 OWL 的類別表達式、屬性限制、不一致性檢測與推理能力，通常以 JSON-LD 序列化，並非完整的形式本體論語言[^schema-docs][^jsonld]。

### 3.2 屬性圖與 ISO GQL：商業成熟度最高，形式語意最弱

以 Neo4j 為代表的屬性圖資料庫在企業市場具有顯著規模。Neo4j 於 2026 年 12 月的新聞稿宣稱其年度經常性收入超過 3 億美元，且財富前 100 大企業中有 84 家採用；其 GitHub 儲存庫約有 1.76 萬顆星[^neo4j-pr][^neo4j-github]。屬性圖以節點、邊與鍵值屬性建模，直觀且適合交易型圖形應用，但本身沒有形式邏輯語意、沒有 OWL 式分類與蘊含推理，標籤與屬性多為使用者自訂字串[^neo4j-github]。

查詢語言方面，ISO/IEC 39075:2024《GQL》於 2024-04-12 正式發布，是繼 SQL 之後首個新的 ISO 資料庫語言標準，標準化了屬性圖查詢語言，並與 SQL:2023 的 SQL/PGQ 共用圖形模式比對語法[^iso-gql]。這使屬性圖在「查詢標準化」上快速成熟；但這仍不等於「本體論成熟」。與 OWL 相比，屬性圖成熟的是資料管理與應用生態，而非知識表示與推理。

### 3.3 SHACL：補上 OWL 的驗證缺口

SHACL（Shapes Constraint Language）於 2017-07-20 成為 W3C Recommendation，提供以 RDF 為基礎的閉世界約束驗證能力[^shacl-rec]。它與 OWL 並非替代關係：OWL 用於開放世界推理，SHACL 用於資料品質與結構驗證。SHACL 已被多數 RDF 廠商與工具支援（如 GraphDB、Stardog、TopBraid、Eclipse RDF4J、pySHACL），也可透過 neosemantics 等工具驗證屬性圖資料[^shacl-wiki]。就「企業資料驗證」這個切面而言，SHACL 生態系比 OWL 推理更貼近實務，但它不是本體論語言。

### 3.4 SKOS：最成熟的輕量詞彙標準

SKOS（Simple Knowledge Organization System）於 2009-08-18 成為 W3C Recommendation，用於表達索引典、分類表與受控詞彙，建構於 RDF/RDFS 之上[^skos-w3c]。它在圖書館、博物館與文化遺產領域（如 Europeana、美國國會圖書館、UNESCO）廣泛採用。若需求是「概念階層與多語標籤」而非自動推理，SKOS 遠比 OWL 簡單且成熟；但同樣缺乏 OWL 的形式語意與推理能力[^skos-w3c]。

### 3.5 LinkML：崛起中的資料模型框架

LinkML 是一個以 YAML 撰寫結構描述（schema）的開放資料建模框架，可從單一結構描述產生 JSON-Schema、JSON-LD、OWL、SHACL、ShEx、SQL DDL、GraphQL、Python 與 TypeScript 程式碼與文件[^linkml-paper]。其正式論文於 2025-12-12 線上發表於 *GigaScience*（2026 年第 15 卷，文章編號 giaf152）[^linkml-paper]。LinkML 官方 FAQ 明確主張：OWL 適合開放世界的領域知識表示，但不應被當作資料結構描述語言使用，這是 LinkML 存在的主要理由之一[^linkml-faq]。

LinkML 在生物醫學領域快速成長，被用於 Biolink Model、Monarch Initiative、NCATS Biomedical Data Translator、Alliance of Genome Resources 等專案[^linkml-paper]。其 GitHub 儲存庫約有 752 顆星，規模遠小於 Neo4j，但成長與活躍度高[^linkml-github]。LinkML 並非取代 OWL，而是把 OWL 當成多個產生目標之一，顯示本體論生態系正走向「分層與工具鏈整合」而非單一語言稱霸。

### 3.6 其他本體語言的歷史地位

- **Common Logic**：ISO/IEC 24707 標準（2007 年初版、2018 年第二版），屬於一階邏輯框架，包含 CLIF、CGIF、XCL 等方言，工具鏈相對有限，主要用於學術與標準化場合[^iso-24707]。
- **F-Logic**：由 Kifer 與 Lausen 於 1989 年提出，結合框架與邏輯程式設計，影響了 W3C RIF BLD 的語法，但未被正式標準化，工具以 Flora-2 等為主[^flogic]。
- **KIF**：1990 年代初由 Stanford 提出，未正式標準化，其後繼者為 Common Logic；SUMO 使用其變體 SUO-KIF[^kif]。
- **CycL**：Cycorp 的專有語言，用於大型常識知識庫 Cyc/OpenCyc，未經外部標準化，工具鏈封閉[^cycl]。
- **Topic Maps**：ISO/IEC 13250 標準，2000 年代曾用於知識管理，後續聲勢被 RDF/OWL 取代，工具與維護逐漸減少[^topicmaps]。
- **UML / Ecore**：在軟體工程與模型驅動開發領域極度成熟，UML 自 1997 年由 OMG 標準化，Eclipse EMF/Ecore 提供完整工具鏈；但其目的是軟體系統建模而非語意推理，與 OWL 屬於不同問題領域[^uml][^emf]。

## 4. 綜合判斷：答案取決於「成熟」的定義

綜合比較如下：

- **若「成熟」指形式語意、可判定推理、自動分類與一致性檢查**：沒有比 OWL 更成熟的通用本體論語言。Common Logic 表達力更強但工具鏈薄弱；F-Logic、CycL 等缺乏開放標準與生態；屬性圖與 Schema.org 沒有形式推理語意。OWL 搭配 Protégé、HermiT/ELK 與三元組儲存，仍是本體論工程的黃金標準[^owl2-overview][^owl2-profiles]。
- **若「成熟」指實際部署規模與開發者採用度**：Schema.org 與 JSON-LD 遠超 OWL；Schema.org 涵蓋超過 4,500 萬個網域，而 OWL 的採用主要集中在生物醫學與學術[^schema-home][^obo-registry]。
- **若「成熟」指商業市場與企業採用**：屬性圖生態系（Neo4j 與 ISO GQL）在營收、客戶數與查詢標準化上更成熟，但它處理的是圖形資料管理而非本體論推理[^neo4j-pr][^iso-gql]。
- **若「成熟」指輕量詞彙與受控語彙**：SKOS 是圖書資訊與文化遺產領域的成熟標準，但語意能力遠低於 OWL[^skos-w3c]。
- **若「成熟」指新興的實用資料建模**：LinkML 正快速成長，但仍是新興框架（2026 年才發表正式論文），且其定位是 OWL 的上游建模工具，而非取代 OWL[^linkml-paper][^linkml-faq]。

```mermaid
quadrantChart
  title 本體論與相鄰生態系的成熟度定位
  x-axis 低形式語意 --> 高形式語意
  y-axis 低部署規模 --> 高部署規模
  quadrant-1 高語意高部署
  quadrant-2 高語意低部署
  quadrant-3 低語意低部署
  quadrant-4 低語意高部署
  OWL 2: [0.9, 0.35]
  SHACL: [0.55, 0.55]
  Schema.org: [0.25, 0.95]
  JSON-LD: [0.35, 0.9]
  Neo4j / GQL: [0.2, 0.85]
  SKOS: [0.4, 0.65]
  LinkML: [0.55, 0.45]
  Common Logic: [0.85, 0.15]
  CycL: [0.8, 0.1]
  UML / Ecore: [0.5, 0.8]
```

## 5. 結論

本體論領域並不存在一個在「所有面向」都比 OWL 更成熟的單一生態系。嚴格意義上的本體論語言中，OWL 仍是最成熟、標準化最完整、推理工具最齊備的選擇；但若把範圍擴大到知識表示、資料建模與圖形資料管理，則 Schema.org（網頁詞彙）、屬性圖與 ISO GQL（商業圖形資料庫）、SKOS（受控詞彙）、SHACL（驗證）與 LinkML（資料建模框架）都在各自的成熟度面向超越或互補 OWL。較準確的說法是：**OWL 是「形式本體論」最成熟的生態系，但已不是「知識表示與資料建模」整體最成熟或最多人使用的生態系**；實務上常見的架構是分層混用，例如以 LinkML 建模、產生 OWL 與 SHACL、以 JSON-LD 交換、必要時才啟用 OWL 推理[^linkml-faq][^shacl-rec][^jsonld]。

## 參考文獻

[^owl-w3c]: McGuinness, D. L., & van Harmelen, F. (2004-02-10). *OWL Web Ontology Language overview*. W3C. https://www.w3.org/TR/owl-features/
[^owl2-rec]: W3C. (2009-10-27). *OWL 2 Web Ontology Language document overview*. https://www.w3.org/TR/owl2-overview/
[^owl2-overview]: W3C. (2012-12-11). *OWL 2 Web Ontology Language document overview* (2nd ed.). https://www.w3.org/TR/owl2-overview/
[^owl2-profiles]: W3C. (2012-12-11). *OWL 2 Web Ontology Language profiles* (2nd ed.). https://www.w3.org/TR/owl2-profiles/
[^shacl-rec]: Knublauch, H., & Kontokostas, D. (Eds.). (2017-07-20). *Shapes Constraint Language (SHACL)*. W3C. https://www.w3.org/TR/shacl/
[^shacl-wiki]: *Shapes Constraint Language*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/SHACL
[^obo-principle]: OBO Foundry. (n.d.). *Principle 2: Common format*. Retrieved 2026-12-23, from https://obofoundry.org/principles/fp-002-format.html
[^obo-registry]: OBO Foundry. (n.d.). *Ontology registry* [Data set]. Retrieved 2026-12-23, from https://obofoundry.org/registry/ontologies.yml
[^protege-community]: Stanford University. (n.d.). *Protégé community*. Retrieved 2026-12-23, from https://protege.stanford.edu/community
[^protege-wiki]: *Protégé (software)*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Prot%C3%A9g%C3%A9_(software)
[^iso-21838-2]: International Organization for Standardization. (2021). *Information technology — Top-level ontologies (TLO) — Part 2: Basic Formal Ontology (BFO)* (ISO/IEC 21838-2:2021). https://www.iso.org/standard/74572.html
[^bfo-dod]: University at Buffalo. (2024-02-28). *Department of Defense and intelligence community adopt UB-led ontology standard*. https://www.buffalo.edu/news/releases/2024/02/department-of-defense-ontology.html
[^bfo-users]: Basic Formal Ontology. (2024-05-18). *BFO users*. https://basic-formal-ontology.org/users.html
[^wikidata-stats]: Wikimedia Foundation. (n.d.). *Wikidata statistics*. Retrieved 2026-12-23, from https://www.wikidata.org/wiki/Special:Statistics
[^wikidata-model]: Wikimedia Foundation. (n.d.). *Wikidata:Data model*. Retrieved 2026-12-23, from https://www.wikidata.org/wiki/Wikidata:Data_model
[^snomed-wiki]: *SNOMED CT*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/SNOMED_CT
[^kindermann-2022]: Kindermann, C., & Skjæveland, M. G. (2022). *A survey of syntactic modelling in biomedical ontologies* [Preprint]. arXiv. https://arxiv.org/abs/2207.14119
[^schema-docs]: Schema.org. (2026-09-16). *Schema.org vocabulary statistics* (Version 30.1). https://schema.org/docs/schemas.html
[^schema-home]: Schema.org. (2026-09-16). *Schema.org*. https://schema.org/
[^jsonld]: W3C. (2020-07-16). *JSON-LD 1.1: A JSON-based serialization for Linked Data*. https://www.w3.org/TR/json-ld11/
[^neo4j-pr]: Neo4j. (2026-12). *Neo4j showcases AI momentum*. https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/
[^neo4j-github]: Neo4j. (n.d.). *neo4j/neo4j* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/neo4j/neo4j
[^iso-gql]: International Organization for Standardization. (2024-04-12). *Information technology — Database languages — GQL* (ISO/IEC 39075:2024). https://www.iso.org/standard/76120.html
[^skos-w3c]: Miles, A., & Bechhofer, S. (Eds.). (2009-08-18). *SKOS Simple Knowledge Organization System reference*. W3C. https://www.w3.org/TR/skos-reference/
[^linkml-paper]: Moxon, S. A. T., Solbrig, H., Harris, N. L., Kalita, P., Miller, M. A., Patil, S., Schaper, K., Bizon, C., Caufield, J. H., Cuesta, S. C., Cox, C., Dekervel, F., Dooley, D. M., Duncan, W. D., Fliss, T., Gehrke, S., Graefe, A. S. L., Hegde, H., Ireland, A. J., ... Mungall, C. J. (2026). LinkML: an open data modeling framework. *GigaScience*, *15*, giaf152. https://doi.org/10.1093/gigascience/giaf152
[^linkml-faq]: LinkML. (n.d.). *Why LinkML over OWL*. Retrieved 2026-12-23, from https://linkml.io/linkml/faq/why-linkml.html
[^linkml-github]: LinkML. (n.d.). *linkml/linkml* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/linkml/linkml
[^iso-24707]: International Organization for Standardization. (2018). *Information technology — Common Logic (CL): A framework for a family of logic-based languages* (ISO/IEC 24707:2018). https://www.iso.org/standard/66249.html
[^flogic]: *F-logic*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/F-logic
[^kif]: *Knowledge Interchange Format*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Knowledge_Interchange_Format
[^cycl]: *CycL*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/CycL
[^topicmaps]: *Topic map*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Topic_map
[^uml]: *Unified Modeling Language*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Unified_Modeling_Language
[^emf]: *Eclipse Modeling Framework*. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Eclipse_Modeling_Framework
