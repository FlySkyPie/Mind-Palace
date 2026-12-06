# SPARQL 簡介

## 摘要

SPARQL（發音近似「sparkle」）是一套用於查詢與操作 RDF（Resource Description Framework）資料的查詢語言，全名為遞迴式縮寫「SPARQL Protocol and RDF Query Language」，意即「SPARQL 協定與 RDF 查詢語言」[^wiki-sparql]。它由全球資訊網協會（W3C, World Wide Web Consortium）的 RDF Data Access Working Group 制定，並被視為語意網（Semantic Web）的關鍵技術之一[^wiki-sparql]。相對應的比喻是：若 SQL 是關聯式資料庫的查詢語言，SPARQL 就像是圖形資料（特別是 RDF 知識圖譜）的查詢語言[^semantic-partners]。

本報告說明 SPARQL 的定位、資料模型（RDF 三元組）、查詢形式、語法、官方標準版本沿革、協定與聯邦查詢、常見實作與工具，以及它在真實世界（如 Wikidata、DBpedia）的應用。

## 一、SPARQL 是什麼

SPARQL 是一種**宣告式（declarative）查詢語言**：使用者描述「想要什麼資料」，而非「如何取得資料」。查詢由三元組樣式（triple patterns）、合取（conjunction）、析取（disjunction）以及可選樣式（optional patterns）組成[^wiki-sparql]。

SPARQL 建立於 RDF 資料模型之上。RDF 將資料表述為一組**主體–述詞–受體（subject–predicate–object）三元組**（triples）[^wiki-sparql][^wiki-turtle]：

- **主體（subject）**：被描述的資源，通常以 URI/IRI 表示
- **述詞（predicate）**：關係或屬性，以 URI 表示
- **受體（object）**：屬性的值，可以是 URI 或字面值（literal，如字串、數字、日期）

相較於關聯式資料庫，RDF 的「三欄式」結構高度正規化。字面值可帶型別資訊，與 XSD（XML Schema Definition）命名空間一致（整數、浮點數、日期時間、布林、字串等）[^wiki-sparql]。

下圖示意 RDF 資料與 SPARQL 查詢之間的關係。

```mermaid
flowchart LR
    subgraph KG["RDF 知識圖譜"]
        A["主體 :Alice"]
        B["述詞 foaf:knows"]
        C["受體 :Bob"]
        A -->|"三元組"| B -->|"三元組"| C
    end
    Q["SPARQL 查詢\n三元組樣式"] -->|"比對 (match)"| KG
    KG -->|"結果集 / 圖形"| R["結果"]
```

## 二、資料模型背景：RDF 與 Turtle

### RDF

RDF 是 W3C 標準的資料交換模型。除了三元組之外，還包含下列概念[^wiki-turtle]：

- **IRI（Internationalized Resource Identifier）**：用以命名資源與屬性的識別碼
- **字面值（Literal）**：字串、數字、日期等，以 XML Schema 資料型別標註
- **空白節點（Blank Node）**：沒有 IRI 的匿名資源
- **具名圖（Named Graph）**：一個 RDF 資料集（dataset）可包含預設圖與多個具名圖
- **RDF 圖（RDF Graph）**：一組三元組，構成有向、帶標籤的圖

RDF 資料可用多種序列化格式表示：RDF/XML、Turtle、JSON-LD、N-Triples、N-Quads、TriG[^wiki-turtle]。

### Turtle

Turtle（Terse RDF Triple Language）是一種緊湊、易讀的 RDF 文字語法，於 2014 年 2 月 25 日成為 W3C Recommendation（RDF 1.1 Turtle）[^wiki-turtle]。其特性包括[^wiki-turtle]：

- 副檔名 `.ttl`，MIME 型別 `text/turtle`，編碼固定為 UTF-8
- 前綴機制：`@prefix ex: <http://example.org/> .`
- 三元組語法：`subject predicate object .`
- 分號 `;` 可重用同一主體、串接多個述詞—受體對
- 逗號 `,` 可列出同一主體—述詞的多個受體
- 空白節點以 `[]` 或 `_:id` 表示；註解以 `#` 起始
- Turtle 是 N-Triples 的超集、Notation3（N3）的子集，並且**SPARQL 查詢樣式語法以 Turtle 為基礎**[^wiki-turtle]

以下為 Turtle 範例[^wiki-turtle]：

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dc:  <http://purl.org/dc/elements/1.1/> .
@prefix ex:  <http://example.org/stuff/1.0/> .

<http://www.w3.org/TR/rdf-syntax-grammar>
  dc:title "RDF/XML Syntax Specification (Revised)" ;
  ex:editor [
    ex:fullname "Dave Beckett" ;
    ex:homePage <http://purl.org/net/dajobe/>
  ] .
```

## 三、查詢形式

SPARQL 定義了四種讀取資料的查詢形式[^wiki-sparql]：

| 查詢形式 | 用途 |
|---|---|
| `SELECT` | 取出原始值，以表格形式回傳 |
| `CONSTRUCT` | 取出資訊並轉換為合法的 RDF 圖 |
| `ASK` | 回傳真/假（boolean） |
| `DESCRIBE` | 取出某資源的 RDF 圖，內容由端點自行決定 |

其中除了 `DESCRIBE` 之外，其餘皆帶有一個 `WHERE` 區塊[^wiki-sparql]。

以下為一個典型 `SELECT` 查詢範例[^wiki-sparql]：

```sparql
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?name ?email
WHERE {
  ?person  a          foaf:Person .
  ?person  foaf:name  ?name .
  ?person  foaf:mbox  ?email .
}
```

由於 SPARQL 只要有一個查詢條件未符合即排除該列（與 SQL 回傳 null 不同），因此提供 `OPTIONAL` 關鍵字來放寬非必要的條件[^wiki-sparql]：

```sparql
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
SELECT ?name ?email
WHERE {
  ?person  a          foaf:Person .
  OPTIONAL {
      ?person  foaf:name  ?name .
      ?person  foaf:mbox  ?email .
  }
}
```

## 四、語法與運算基礎

SPARQL 的基本語法特性包括[^wiki-sparql]：

- **變數**以 `?` 或 `$` 開頭（例如 `?person`、`$capital`）
- **前綴**用於縮寫 URI：`PREFIX foaf: <http://xmlns.com/foaf/0.1/>`
- **三元組以句點**結束：`?x ex:cityname ?capital .`
- **分號**串接同一主體的多個述詞：`?x ex:cityname ?capital ; ex:isCapitalOf ?y .`
- **逗號**列出同一主體—述詞的多個受體
- 關鍵字 `a` 是 `rdf:type` 的簡寫
- **註解**以 `#` 起始

在使用者自訂運算方面，SPARQL 具備[^wiki-sparql]：

- **圖形樣式管線模型**：SPARQL 運算式以「管線（pipeline）」方式評估，會依宣告順序進行過濾與連結
- **圖形走訪**：使用 `+`（一個以上）與 `*`（零個以上）運算子進行遞移路徑查詢
- **`BIND`**：計算新值，例如 `BIND(?eol - ?released AS ?duration)`
- **`FILTER`**：以比較運算、布林邏輯、日期函式（如 `YEAR()`）、數值轉型等進行限制
- **原生 dateTime 運算**：日期時間相減可產生 `xsd:duration` 值
- **數值字面值型別推論**：如 `16`（`xsd:int`）、`16.7`（`xsd:decimal`）、`1.0632e6`（`xsd:double`）、超過 32 位元的整數自動判為 `xsd:long`[^wiki-sparql]
- **完整分析運算**：`JOIN`、`SORT`、`AGGREGATE`、`GROUP BY`、`ORDER BY`、`LIMIT`[^wiki-sparql]

## 五、標準版本沿革

SPARQL 由 W3C 的 RDF Data Access Working Group 制定並標準化[^wiki-sparql]。

| 版本 | 日期 | 狀態 |
|---|---|---|
| **SPARQL 1.0** | 2008-01-15 | W3C Recommendation |
| **SPARQL 1.1** | 2013-03-21 | W3C Recommendation（共 11 份規範） |

SPARQL 1.0 於 **2008 年 1 月 15 日**成為 W3C 正式建議（Recommendation），核心包含三份規範：查詢語言、協定，以及查詢結果 XML 格式[^wiki-sparql][^wiki-w3c]。SPARQL 1.1 於 **2013 年 3 月 21 日**發布，涵蓋共 11 份規範[^wiki-sparql][^wiki-w3c]。

```mermaid
timeline
    title SPARQL 標準化時間軸
    2008-01-15 : SPARQL 1.0 成為 W3C Recommendation
    2013-03-21 : SPARQL 1.1 共 11 份規範成為 W3C Recommendation
    2026-04-07 : RDF 1.2 進入 Candidate Recommendation
    2026-10-25 : SPARQL 1.2 Query Language 最新 Working Draft
```

### SPARQL 1.1 的主要組成

SPARQL 1.1 在 1.0 之上大幅擴充，其六個主要規範領域如下[^wiki-w3c][^w3c-recs]：

1. **SPARQL 1.1 Query Language**：新增聚合（`COUNT`、`SUM`、`MIN`、`MAX`、`AVG`、`GROUP BY`、`HAVING`）、子查詢（subquery）、否定（`FILTER NOT EXISTS`、`MINUS`）、屬性路徑（Property Paths，如 `?x foaf:knows+ ?y`）、擴充函式與運算子（`BOUND()`、`IF()`、`COALESCE()`、`IN()`、`STRSTARTS()`、`REPLACE()`、`RAND()` 等）、`VALUES` 內嵌資料等。
2. **SPARQL 1.1 Update**：更新語言，包含 `INSERT DATA`、`DELETE DATA`、`DELETE`/`INSERT`、`DELETE WHERE`、`LOAD`、`CLEAR`、`CREATE`、`DROP`、`COPY`、`MOVE`、`ADD` 等操作。此更新能力（`INSERT` 與 `DELETE`）有時被稱為 SPARUL[^wiki-sparql][^wiki-w3c]。
3. **SPARQL 1.1 Protocol**：定義如何透過 HTTP 傳送查詢與更新到遠端端點（GET 或 POST），並標準化結果回傳格式（JSON、XML、CSV/TSV）[^wiki-w3c]。
4. **SPARQL 1.1 Graph Store HTTP Protocol（GSP）**：以 RESTful HTTP 介面管理整個 RDF 圖（GET、PUT、POST、DELETE、HEAD），作為 SPARQL Update 之外的替代方案[^wiki-w3c]。
5. **SPARQL 1.1 Federation Extensions**：以 `SERVICE <IRI>` 關鍵字將查詢的一部分委派給遠端端點，並以 `SILENT` 優雅處理無法連線的服務[^wiki-w3c]。
6. **SPARQL 1.1 Entailment Regimes**：允許透過 RDF Schema（RDFS）或 OWL 推論，使查詢結果包含隱含知識（RDF、RDFS、OWL、D-entailment）[^wiki-w3c]。

此外，SPARQL 1.1 亦包含端點能力的 Service Description 詞彙、查詢結果的 JSON 格式、CSV／TSV 格式等支援性規範[^wiki-w3c]。

## 六、協定、端點與聯邦查詢

SPARQL 定義了與 **SPARQL 端點（endpoint）** 通訊的協定——端點是接受 SPARQL 查詢並回傳結果的服務[^wiki-sparql]。查詢可被分散到多個端點、平行計算，再彙整結果，此程序稱為**聯邦查詢（federated query）**[^wiki-sparql]。在 SPARQL 1.1 中，聯邦查詢是一等公民功能，讓單一查詢得以跨越分散的 RDF 資料集[^wiki-sparql][^wiki-w3c]。

```mermaid
flowchart TB
    U["使用者 / 應用"] -->|SPARQL 查詢 over HTTP| EP1["端點 A"]
    U -->|SERVICE 子句| EP2["端點 B（遠端）"]
    U -->|SERVICE 子句| EP3["端點 C（遠端）"]
    EP1 --> M["彙整與連結結果"]
    EP2 --> M
    EP3 --> M
    M --> R["合併結果集"]
```

## 七、常見實作與工具

### 主要參考實作

| 實作 | 說明 | GitHub 星數 |
|---|---|---|
| Apache Jena | 開放原始碼的 Java 語意網框架，含 ARQ SPARQL 引擎、TDB 儲存與 Fuseki 伺服器 | 約 1,500 [^gh-jena] |
| Eclipse RDF4J（前身為 OpenRDF Sesame） | 可擴充的 Java RDF 框架，支援解析、儲存、推論與 SPARQL 查詢 | 約 427 [^gh-rdf4j] |
| OpenLink Virtuoso | 高效能多模型資料庫，支援 RDF/SPARQL 與關聯式資料 | 約 981 [^gh-virtuoso] |
| Oxigraph | 以 Rust 撰寫的 SPARQL 圖形資料庫，提供 Python/JS/WebAssembly 綁定 | 約 2,100 [^gh-oxigraph] |
| QLever | 兼顧 RDF/SPARQL 標準的圖形資料庫，單機可擴展至超過一兆三元組 | 約 957 [^gh-qlever] |
| Blazegraph | 高效能圖形資料庫，曾長期支撐 Wikidata Query Service；已封存 | 約 987（已封存）[^gh-blazegraph] |
| Comunica | 以 JavaScript/TypeScript 撰寫的模組化 SPARQL 查詢引擎，支援聯邦查詢 | 約 630 [^gh-comunica] |

（星數為查詢時之概略值，會隨時間變動[^gh-jena][^gh-rdf4j][^gh-virtuoso][^gh-oxigraph][^gh-qlever][^gh-blazegraph][^gh-comunica]。）

### 商用與雲端方案

- **GraphDB（Ontotext）**：商業級企業語意圖形資料庫，支援即時前向鏈結推論；核心引擎非開放原始碼[^impl-list]。
- **Stardog**：商業知識圖譜平台，核心引擎非開放原始碼[^impl-list]。
- **AllegroGraph（Franz Inc.）**：商業知識圖譜平台，具神經符號 AI 能力；核心引擎為專有[^impl-list]。
- **Amazon Neptune**：AWS 全託管雲端圖形資料庫，支援屬性圖（Gremlin/openCypher）與 RDF（SPARQL 1.1），核心為專有 SaaS[^impl-list]。

### 工具

- **Wikidata Query Service**：查詢 Wikidata 的公開 SPARQL 端點（`https://query.wikidata.org`）[^wiki-sparql]
- **DBpedia SPARQL Endpoint**：DBpedia 的公開端點（`http://dbpedia.org/sparql`）[^wiki-sparql]
- **ViziQuer**：以視覺化方式半自動建構 SPARQL 查詢的工具[^wiki-sparql]
- **D2R Server**：將 SPARQL 查詢轉譯為 SQL 的工具[^wiki-sparql]
- **SPARQL2XQuery**：將 SPARQL 查詢轉譯為 XQuery 的框架[^wiki-sparql]

## 八、擴充

SPARQL 存在若干重要擴充[^wiki-sparql]：

| 擴充 | 說明 |
|---|---|
| GeoSPARQL | 依 OGC 標準（GML、WKT）定義地理資訊系統（GIS）查詢的過濾函式 |
| SPARUL | 新增 `INSERT` 與 `DELETE` 方法以更新 RDF 儲存庫 |
| XSPARQL | 結合 XQuery 與 SPARQL，同時查詢 XML 與 RDF 資料來源 |

SPARQL 亦能與其他查詢語言互相轉譯，例如 SPARQL → SQL（D2R Server）、SPARQL → XQuery（SPARQL2XQuery）、XQuery → SPARQL（XSPARQL）[^wiki-sparql]。

## 九、真實世界應用

### Wikidata Query Service

Wikidata Query Service（WDQS）是維基媒體基金會提供的公開 SPARQL 端點與網頁介面，讓任何人都能查詢 Wikidata 知識圖譜，於 **2015 年 9 月 7 日**上線[^wdqs]。該服務原本由 Blazegraph 作為後端，目前正遷移至 QLever（「v2」服務），舊端點將提供至約 2027 年 6 月[^wdqs]。

其規模相當可觀：WDQS 中約有 **166 億** RDF 三元組（約 2025 年 3 月），設計目標上限約 200 億三元組；Wikidata 每日約有 **85 萬次**編輯，WDQS 每分鐘約處理 **6,000 次**查詢[^wdqs]。

使用者以 WDQS 進行多事實的複雜查詢、資料新聞與視覺化、維基媒體專案的工作清單產生、應用程式開發、科學研究（如文獻計量、生物醫學），以及作為 AI/LLM 檢索增強生成（RAG）的事實來源[^wdqs]。

### DBpedia SPARQL Endpoint

DBpedia 自 Wikipedia 的資訊框（infobox）與分類中擷取結構化資訊並發布為知識圖譜，於 **2007 年**首度發布，其公開 SPARQL 端點為 `http://dbpedia.org/sparql`，後端採用 OpenLink Virtuoso[^dbpedia]。其三元組數量依載入資料集而定，規模約在 **8.5 億至 16 億**之間[^dbpedia]。常見用途包括語意網／鏈結資料研究、命名實體辨識與連結（DBpedia Spotlight）、自然語言生成、跨資料集聯邦查詢、問答系統與教學[^dbpedia]。

### 在語意網堆疊中的定位

SPARQL 是語意網技術堆疊的一環，與其他技術搭配運作[^semantic-partners]：

- **URI/IRI**：全域識別碼
- **RDF**：資料模型（三元組）
- **RDFS/OWL**：結構描述／本體語言
- **SPARQL**：查詢語言的存取介面
- **SHACL**：約束與驗證語言
- **Linked Data**：以 HTTP URI 跨網路互連 RDF 資源的實踐

```mermaid
flowchart TB
    URI["URI / IRI"] --> RDF["RDF 資料模型"]
    RDF --> SCHEMA["RDFS / OWL 本體"]
    SCHEMA --> SPARQL["SPARQL 查詢語言"]
    RDF --> SPARQL
    SPARQL --> APP["知識圖譜應用 / 問答 / AI"]
```

## 十、下一代標準：RDF 1.2 與 SPARQL 1.2

截至撰寫時，SPARQL 的最新版本仍是 SPARQL 1.1，而下一代標準尚在制定中[^wiki-sparql][^puppygraph]。

**RDF 1.2** 於 **2026 年 4 月 7 日**由 W3C RDF & SPARQL Working Group 發布 Candidate Recommendation Snapshot，進入「徵求實作」階段（尚未成為正式 Recommendation）[^w3c-rdf12]。RDF 1.2 的主要新功能包括[^w3c-rdf12]：

- **三元組詞項（Triple Terms，前身即 RDF-star）**：可將三元組本身作為另一個三元組的主體或受體，語法如 `<<( :alice foaf:knows :bob )>>`，藉此原生表達語句層級的溯源
- **`rdf:reifies` 述詞**：以更精簡的方式將再述資源（reifier）與三元組詞項關聯，取代 RDF 1.1 冗長的 `rdf:Statement`／`rdf:subject`／`rdf:predicate`／`rdf:object` 樣式
- **Turtle/TriG 註釋語法**：`{| ... |}`，如 `:alice foaf:knows :bob {| ex:confidence 0.9 |}`
- **具方向性語言標籤字串**（`rdf:dirLangString`）：語言標籤字串可攜帶書寫方向（`--ltr`／`--rtl`）
- **`rdf:JSON` 字面值**：可直接以字面值內嵌 JSON 值
- **版本宣告機制**：資料可透過 `VERSION "1.2"` 宣告所用 RDF 版本

**SPARQL 1.2** 則包含約 12 份文件，進度不一[^puppygraph][^ontologyrepo]：

| 文件 | 狀態（截至 2026 年底） |
|---|---|
| SPARQL 1.2 Query Language | Working Draft（最新約 2026-10-25） |
| SPARQL 1.2 Update | Working Draft（最新約 2026-10-12） |
| SPARQL 1.2 Protocol | Working Draft / 部分進入 CR |
| 結果序列化（JSON、XML、CSV/TSV） | 草擬中 |
| Service Description、Federated Query | 草擬中 |
| What's New in SPARQL 1.2 | Group Note Draft（約 2026-07-14） |

SPARQL 1.2 的新功能多與 RDF 1.2 的三元組詞項相呼應，例如在 `WHERE` 中以 `<<( ?s ?p ?o )>>` 比對三元組詞項、新增內建函式 `TRIPLE()`、`SUBJECT()`、`PREDICATE()`、`OBJECT()`、`isTRIPLE()`、`LANGDIR()`，以及於結果序列化格式中表達三元組詞項[^ontologyrepo]。由於 SPARQL 1.2 Query Language 截至 2026 年底仍為 Working Draft，尚無確切的正式 Recommendation 發布日期[^puppygraph][^ontologyrepo]。

## 十一、小結

SPARQL 是一套成熟的 W3C 標準查詢語言，以 RDF 三元組為基礎，提供 `SELECT`、`CONSTRUCT`、`ASK`、`DESCRIBE` 四種查詢形式，並具備可選樣式、過濾、聚合、屬性路徑與聯邦查詢等能力。它自 2008 年的 SPARQL 1.0、2013 年的 SPARQL 1.1，一路支撐語意網與知識圖譜生態系，並在 Wikidata、DBpedia 等大規模公開端點上被廣泛使用。目前 RDF 1.2 與 SPARQL 1.2 正在制定中，核心亮點為原生支援三元組詞項（RDF-star 的標準化形式）。

## 參考資料

[^wiki-sparql]: SPARQL. (2026). In Wikipedia. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/SPARQL

[^wiki-turtle]: Turtle (syntax). (2026). In Wikipedia. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/Turtle_(syntax)

[^wiki-w3c]: World Wide Web Consortium. (2013, March 21). Eleven SPARQL 1.1 specifications are W3C Recommendations. Retrieved 2026-12-05, from https://web.archive.org/web/20130417015928/http://www.w3.org/blog/SW/2013/03/21/eleven-sparql-1-1-specifications-are-w3c-recommendations/

[^w3c-recs]: Apache Software Foundation. (n.d.). RDF and SPARQL standards. Retrieved 2026-12-05, from https://jena.apache.org/documentation/fuseki2/rdf-sparql-standards.html

[^semantic-partners]: Semantic Partners. (n.d.). What is SPARQL? Retrieved 2026-12-05, from https://www.semanticpartners.com/learn/what-is-sparql

[^wdqs]: Wikidata Query Service. (2025). In Wikidata. Retrieved 2026-12-05, from https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/en

[^dbpedia]: DBpedia. (2026). In Wikipedia. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/DBpedia

[^w3c-rdf12]: World Wide Web Consortium. (2026, April 7). W3C invites implementations of RDF 1.2 Concepts and Abstract Data Model and RDF 1.2 Semantics. Retrieved 2026-12-05, from https://www.w3.org/news/2026/w3c-invites-implementations-of-rdf-1-2-concepts-and-abstract-data-model-and-rdf-1-2-semantics/

[^puppygraph]: PuppyGraph. (2026, July 23). SPARQL vs Cypher. Retrieved 2026-12-05, from https://www.puppygraph.com/blog/sparql-vs-cypher

[^ontologyrepo]: OntologyRepository. (2026, October 27). W3C publishes SPARQL 1.2 Query Language Working Draft (RDF-star). Retrieved 2026-12-05, from https://www.ontologyrepository.com/blog/news-sparql-12-rdf-star-working-draft

[^impl-list]: List of SPARQL implementations. (2026). In Wikipedia. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/List_of_SPARQL_implementations

[^gh-jena]: Apache Software Foundation. (n.d.). Apache Jena [Computer software]. Retrieved 2026-12-05, from https://github.com/apache/jena

[^gh-rdf4j]: Eclipse Foundation. (n.d.). Eclipse RDF4J [Computer software]. Retrieved 2026-12-05, from https://github.com/eclipse-rdf4j/rdf4j

[^gh-virtuoso]: OpenLink Software. (n.d.). Virtuoso Open-Source Edition [Computer software]. Retrieved 2026-12-05, from https://github.com/openlink/virtuoso-opensource

[^gh-oxigraph]: Oxigraph. (n.d.). Oxigraph [Computer software]. Retrieved 2026-12-05, from https://github.com/oxigraph/oxigraph

[^gh-qlever]: University of Freiburg. (n.d.). QLever [Computer software]. Retrieved 2026-12-05, from https://github.com/ad-freiburg/qlever

[^gh-blazegraph]: Blazegraph. (n.d.). Blazegraph database [Computer software]. Retrieved 2026-12-05, from https://github.com/blazegraph/database

[^gh-comunica]: Comunica Association. (n.d.). Comunica [Computer software]. Retrieved 2026-12-05, from https://github.com/comunica/comunica
