# OWL、RDF、SKOS、三元組與 SPARQL 之間的關係

## 摘要

本報告解釋語意網（Semantic Web）技術堆疊中五個常被一起討論的概念：**三元組（triple）**、**RDF**、**OWL**、**SKOS** 與 **SPARQL**。一句話總結它們的關係：三元組是資料的最小陳述單位；RDF 是以三元組為基礎的資料模型；RDFS 在 RDF 之上提供類別與屬性的基本詞彙；OWL 在 RDFS 之上加入描述邏輯（description logic）以建構正式本體；SKOS 則是建構在 RDF／RDFS（並使用部分 OWL 建構）之上、專門用來表示索引典、分類法與受控詞彙表的輕量詞彙集；SPARQL 則是查詢與操作這些 RDF 三元組（圖形）的標準查詢語言。換言之，**前四者是「資料怎麼表示」的不同層次語意約定，SPARQL 則是「怎麼問這份資料」的語言**，兩者都建立在三元組這個共同基礎上。

## 1. 三元組：最小的陳述單位

三元組（triple，也稱 statement 或 semantic triple）由三個元素組成[^w3c-rdf11][^wiki-rdf]：

- **主詞（subject）**：被描述的資源，以 IRI（Internationalized Resource Identifier）或 blank node 識別。
- **述詞（predicate）**：主詞與受詞之間的關係或屬性，以 IRI 識別。
- **受詞（object）**：屬性的值，可以是另一個資源的 IRI、blank node，或字面值（literal，例如字串、數字、日期）。

例如以 Turtle 語法表示的兩個三元組：

```turtle
@prefix ex: <http://example.org/> .
ex:John ex:hasAge "30"^^xsd:integer .
ex:John ex:worksFor ex:Acme .
```

第一個三元組表示「John 的年齡是 30」，第二個表示「John 任職於 Acme」。多個三元組聚集起來就構成一個標記有向多重圖（labeled directed multigraph），也就是所謂的 **RDF 圖（RDF graph）**，其中主詞與受詞是節點、述詞是節點之間的有向邊[^wiki-rdf]。三元組通常儲存在所謂的 triplestore，並以 SPARQL 查詢[^wiki-rdf][^wiki-sparql]。

值得注意的是，三元組本身只是一種**資料結構慣例**，並不是獨立的 W3C 標準；把它正式化為資料模型的是 RDF。

## 2. RDF：以三元組為基礎的資料模型

**資源描述框架（Resource Description Framework, RDF）**是 W3C 制定的抽象資料模型，用來在網路上表示與交換圖形結構的資料[^w3c-rdf11]。它的核心主張是：任何資訊都可以表達成一群主詞—述詞—受詞三元組[^w3c-rdf11]。RDF 本身並非檔案格式；同一份 RDF 圖可以序列化為 Turtle、RDF/XML、JSON-LD、N-Triples、TriG 等多種語法[^wiki-rdf]。

RDF 只提供一組極小的內建詞彙，例如 `rdf:type`（表示某資源是某類別的實例）、`rdf:Property`、`rdf:Statement`、`rdf:List` 等[^w3c-rdf11]。RDF **不定義**任何領域專屬的類別或屬性，這一點正是 RDFS 與 OWL 要補上的。

主要規格時間點：RDF 1.0 於 2004-02-10 成為 W3C Recommendation；RDF 1.1 於 2014-02-25 成為 W3C Recommendation；後續的 RDF 1.2 於 2026 年發布，新增 quad、用於 reification 的 triple term 與字串語言方向[^wiki-rdf][^w3c-rdf11][^w3c-rdf12]。

## 3. RDFS：在 RDF 之上加入詞彙語意

**RDF Schema（RDFS）**是一組建立在 RDF 之上的類別與屬性，用來描述類別（class）、屬性（property）及其階層，是輕量本體的基礎[^w3c-rdfs]。它新增的主要建構包括[^w3c-rdfs][^wiki-rdfs]：

| 建構 | 用途 |
|---|---|
| `rdfs:Class` | 類別的類別 |
| `rdfs:subClassOf` | 類別階層（例如 Person 是 Agent 的子類別） |
| `rdfs:subPropertyOf` | 屬性階層 |
| `rdfs:domain` | 宣告某屬性的主詞必須屬於哪個類別 |
| `rdfs:range` | 宣告某屬性的受詞必須屬於哪個類別或資料型別 |
| `rdfs:label` / `rdfs:comment` | 人類可讀的名稱與說明 |

RDFS 的關鍵貢獻是**推論（entailment）**：若 `ex:worksFor` 的 domain 是 `foaf:Person`、range 是 `foaf:Organization`，則從 `ex:John ex:worksFor ex:Acme` 可以推論出 `ex:John` 是 `foaf:Person`、`ex:Acme` 是 `foaf:Organization`[^wiki-rdfs]。但 RDFS 的表達力刻意受限，無法表達基數限制、屬性不相交或複雜的邏輯公理[^wiki-rdfs]。RDFS 1.1 於 2014-02-25 成為 W3C Recommendation[^w3c-rdfs]。

## 4. OWL：在 RDFS 之上加入本體邏輯

**Web Ontology Language（OWL）**是一族知識表示語言，用來撰寫正式本體，即對類別、屬性、個體及其關係的邏輯描述[^w3c-owl2][^wiki-owl]。OWL 明確以 RDF 與 RDFS 為基礎標準，其中 OWL Full 則是 RDF／RDFS 語意的延伸[^w3c-owl2][^wiki-owl]。

相較於 RDFS，OWL 新增了下列表達能力[^w3c-owl2][^wiki-owl]：

- **類別運算與公理**：交集（`owl:intersectionOf`）、聯集（`owl:unionOf`）、補集（`owl:complementOf`）、列舉（`owl:oneOf`）、等價（`owl:equivalentClass`）、不相交（`owl:disjointWith`）。
- **屬性特徵**：遞移性（`owl:TransitiveProperty`）、對稱性（`owl:SymmetricProperty`）、函數性（`owl:FunctionalProperty`）、反函數性。
- **基數限制**：`owl:cardinality`、`owl:minCardinality`、`owl:maxCardinality`，例如「一個人恰有兩位親生父母」。
- **值限制與個體關係**：`owl:allValuesFrom`、`owl:someValuesFrom`、`owl:hasValue`、`owl:sameAs`、`owl:differentFrom`。

OWL 的語意建立在**描述邏輯**上，因此具備正式語意與可推論性[^wiki-owl]。OWL 1 於 2004-02-10 成為 W3C Recommendation，OWL 2 於 2009-10-27 成為 W3C Recommendation[^wiki-owl][^w3c-owl2]。OWL 1 有三種方言（OWL Lite、OWL DL、OWL Full）；OWL 2 另定義 EL、QL、RL 三種 profile，以在特定應用情境換取可擴充的推論效能[^wiki-owl]。此外，OWL 採用開放世界假設（open world assumption）：未被證明為真的事情不會被當成假，只會被視為未知[^wiki-owl]。

## 5. SKOS：建構在 RDF／RDFS 上的知識組織詞彙集

**Simple Knowledge Organization System（SKOS）**是 W3C 於 2009-08-18 發布的 Recommendation，用來以 RDF 表示索引典（thesaurus）、分類法（classification scheme）、主題標目系統（subject heading system）與其他受控詞彙表（controlled vocabulary）[^w3c-skos][^wiki-skos]。SKOS 屬於語意網標準家族，建立在 RDF 與 RDFS 之上，其核心命名空間為 `http://www.w3.org/2004/02/skos/core#`[^w3c-skos][^wiki-skos]。

SKOS 的核心建構包括[^w3c-skos][^wiki-skos]：

- **概念（concept）**：`skos:Concept` 代表一個獨立於詞語之外的「想法」或「意義」；`skos:ConceptScheme` 則是一組概念的集合。
- **標籤**：`skos:prefLabel`（首選詞）、`skos:altLabel`（同義詞／替代詞）、`skos:hiddenLabel`（供檢索用、不顯示）。
- **語意關係**：`skos:broader`／`skos:narrower`（階層關係）、`skos:broaderTransitive`／`skos:narrowerTransitive`（遞移關係）、`skos:related`（非階層的關聯關係）。
- **跨詞彙集對應**：`skos:exactMatch`、`skos:closeMatch`、`skos:broadMatch`、`skos:narrowMatch`、`skos:relatedMatch`。
- **文件化屬性**：`skos:definition`、`skos:scopeNote`、`skos:note`、`skos:example` 等。

SKOS 與 OWL 的關係是**定位不同而非互斥**：SKOS 被設計成比完整 OWL 本體更簡單的替代方案，適合既有詞彙表的發佈與連結資料應用；OWL 則用來表達複雜的概念結構並支援推論[^wiki-skos]。W3C 亦指出，建構有用的網路本體需要相當的專業、心力與成本，在許多情況下 SKOS 可能是更合適的選擇[^w3c-skos]。技術上，SKOS 定義本身的結構描述即使用了 OWL 建構（例如 `skos:Concept` 被宣告為 OWL 的類別），且 RDF 的可擴充性讓 SKOS 詞彙表能進一步延伸進 OWL 本體[^w3c-skos][^wiki-skos]。

## 6. SPARQL：查詢 RDF 三元組的語言

**SPARQL**（SPARQL Protocol and RDF Query Language 的遞迴縮寫）是 W3C 標準化的 RDF 查詢語言，用來查詢與操作以 RDF 格式儲存的資料，是語意網的關鍵技術之一[^wiki-sparql]。如果說 RDF 定義了「資料長什麼樣」（一群主詞—述詞—受詞三元組），SPARQL 定義的就是「怎麼對這群三元組提問」[^wiki-sparql]。

SPARQL 的核心機制是**圖形樣式比對（graph pattern matching）**：查詢由三元組樣式（triple pattern）組成，變數以 `?` 或 `$` 標示，查詢引擎尋找符合這些樣式的三元組集合，並把變數綁定到對應的 RDF 節點[^wiki-sparql]。例如查詢所有任職於 Acme 的人：

```sparql
PREFIX ex: <http://example.org/>
SELECT ?person
WHERE {
  ?person ex:worksFor ex:Acme .
}
```

SPARQL 1.1 定義了四種基本的查詢形式[^wiki-sparql]：

| 查詢形式 | 用途 |
|---|---|
| `SELECT` | 從 SPARQL endpoint 擷取原始值，結果以表格返回 |
| `CONSTRUCT` | 擷取資訊並轉換為有效的 RDF 圖 |
| `ASK` | 對查詢返回布林值（真／假） |
| `DESCRIBE` | 擷取關於某資源的 RDF 圖，內容由 endpoint 決定 |

SPARQL 1.1 另加入屬性路徑（property path，可沿圖形做遞移式遍歷，例如 `?src ex:linksWith+ ?target`）、聯邦查詢（federated query，可跨多個 SPARQL endpoint 查詢）、更新語言（SPARQL Update，以 INSERT／DELETE 修改 RDF store）、聚合函數與子查詢等能力[^wiki-sparql]。

主要規格時間點：SPARQL 1.0 於 2008-01-15 成為 W3C Recommendation；SPARQL 1.1 於 2013-03-21 成為 W3C Recommendation[^wiki-sparql][^w3c-sparql11]。SPARQL 1.2 由 W3C RDF-star Working Group 與 RDF 1.2 同步開發，截至 2026 年 12 月仍在標準化流程中（尚未成為 W3C Recommendation），其主要新功能是支援 RDF-star 的 triple term，可在圖形模型中原生引用三元組（即對三元組做陳述）[^w3c-sparql12]。SPARQL 1.1 亦定義 entailment regimes，將 RDFS／OWL 等推論規則納入查詢語意，讓查詢可在推論後的資料上執行[^wiki-sparql]。

SPARQL 與其他四者的關係可以這樣理解：

- **對三元組／RDF**：SPARQL 查詢的對象就是 RDF 三元組；查詢本身就是三元組樣式的集合[^wiki-sparql]。
- **對 RDFS／OWL**：SPARQL 查的是**已儲存的三元組**，不會自動執行 OWL 的描述邏輯推論；若需要推論後的結果，必須先由 reasoner 產生推論三元組（materialization），或在查詢時透過屬性路徑、規則引擎等方式模擬[^wiki-sparql][^wiki-owl]。
- **對 SKOS**：SKOS 詞彙集就是 RDF 三元組，因此可直接用 SPARQL 查詢，例如以 `skos:broader*` 屬性路徑取得某概念的所有上層概念。

## 7. 五者關係總覽

```mermaid
flowchart TB
    T["三元組 (subject, predicate, object)<br/>最小陳述單位"]
    RDF["RDF<br/>以三元組構成的圖形資料模型<br/>提供 rdf:type、IRI、literal"]
    RDFS["RDFS<br/>加入 rdfs:Class、subClassOf、<br/>domain、range 與推論"]
    OWL["OWL<br/>加入描述邏輯、基數限制、<br/>類別公理與屬性特徵"]
    SKOS["SKOS<br/>索引典、分類法、受控詞彙表<br/>skos:Concept、prefLabel、broader"]
    SPARQL["SPARQL<br/>查詢與操作 RDF 三元組的語言<br/>SELECT、CONSTRUCT、ASK、DESCRIBE"]
    APP["應用資料<br/>（例如主題標目、領域知識）"]

    RDF -->|"以多個三元組組成"| T
    RDFS -->|"以 RDF 三元組定義類別與屬性語意"| RDF
    OWL -->|"以 RDF 三元組表述本體，擴充 RDFS"| RDFS
    SKOS -->|"以 RDF/RDFS（與部分 OWL）表述詞彙集"| RDF
    SKOS -.->|"可選擇性延伸為"| OWL
    SPARQL -->|"以三元組樣式查詢與更新"| T
    SPARQL -.->|"可透過屬性路徑遍歷階層"| RDFS
    SPARQL -.->|"查詢 SKOS 詞彙集"| SKOS
    APP -->|"以三元組實例化"| RDF
    APP -.->|"以 skos:Concept 標記"| SKOS
```

幾個常見誤解可以藉此釐清：

1. **OWL 不是檔案格式，也不是 RDF 的替代品**。OWL 本體本身就以 RDF 三元組序列化；差別在於這些三元組使用 OWL 詞彙並遵守其正式語意[^w3c-owl2]。
2. **SKOS 不是與 RDF 平行的另一套標準**。SKOS 是建立在 RDF／RDFS 上的一組詞彙，SKOS 資料就是 RDF 三元組[^w3c-skos]。
3. **SPARQL 不是資料模型，而是查詢語言**。它不改變資料的表示方式，只是用來查詢與更新 RDF 圖形；SPARQL 查詢本身的三元組樣式也不是資料，而是樣式[^wiki-sparql]。
4. **SPARQL 不會自動做 OWL 推論**。SPARQL 看得到的只有 triplestore 裡實際存在的三元組；推論結果需要事先由 reasoner 產生[^wiki-sparql][^wiki-owl]。
5. **三元組不只屬於 RDF**。RDF 是第一個把主詞—述詞—受詞正式化為標準資料模型的規格，但「三元組」也可用來泛指任何 s-p-o 形式的陳述。

## 8. 實務上該用哪一層？

| 需求 | 建議使用 |
|---|---|
| 只想把結構化事實表示成可查詢的圖形資料 | RDF（三元組） |
| 需要類別階層、屬性 domain/range 與簡單推論 | RDFS |
| 需要基數限制、類別等價／不相交、屬性特徵與描述邏輯推論 | OWL（OWL 2 DL 或對應 profile） |
| 要發佈索引典、分類法、主題標目等受控詞彙表，且不需要完整邏輯 | SKOS |
| 既有 SKOS 詞彙表之後需要更複雜的約束與推論 | 在 SKOS 之上延伸 OWL 本體 |
| 要查詢、過濾、轉換或更新上述任一層的資料 | SPARQL（搭配 triplestore 或 SPARQL endpoint） |

## 參考文獻

[^w3c-rdf11]: World Wide Web Consortium. (2014-02-25). *RDF 1.1 Concepts and Abstract Syntax* (W3C Recommendation). https://www.w3.org/TR/rdf11-concepts/

[^w3c-rdfs]: World Wide Web Consortium. (2014-02-25). *RDF Schema 1.1* (W3C Recommendation). https://www.w3.org/TR/rdf-schema/

[^w3c-owl2]: World Wide Web Consortium. (2012-12-11). *OWL 2 Web Ontology Language Document Overview* (2nd ed., W3C Recommendation). https://www.w3.org/TR/owl2-overview/

[^w3c-skos]: World Wide Web Consortium. (2009-08-18). *SKOS Simple Knowledge Organization System Reference* (W3C Recommendation). https://www.w3.org/TR/skos-reference/

[^w3c-sparql11]: World Wide Web Consortium. (2013-03-21). *SPARQL 1.1 Query Language* (W3C Recommendation). https://www.w3.org/TR/sparql11-query/

[^w3c-rdf12]: World Wide Web Consortium. (2026). *RDF 1.2 Concepts and Abstract Syntax*. https://www.w3.org/TR/rdf12-concepts/

[^w3c-sparql12]: World Wide Web Consortium. (2023). *SPARQL 1.2 Query Language* (First Public Working Draft). https://www.w3.org/TR/sparql12-query/

[^wiki-rdf]: Wikipedia contributors. (n.d.). *Resource Description Framework*. Wikipedia. Retrieved 2026-12-26, from https://en.wikipedia.org/wiki/Resource_Description_Framework

[^wiki-rdfs]: Wikipedia contributors. (n.d.). *RDF Schema*. Wikipedia. Retrieved 2026-12-26, from https://en.wikipedia.org/wiki/RDF_Schema

[^wiki-owl]: Wikipedia contributors. (n.d.). *Web Ontology Language*. Wikipedia. Retrieved 2026-12-26, from https://en.wikipedia.org/wiki/Web_Ontology_Language

[^wiki-skos]: Wikipedia contributors. (n.d.). *Simple Knowledge Organization System*. Wikipedia. Retrieved 2026-12-26, from https://en.wikipedia.org/wiki/Simple_Knowledge_Organization_System

[^wiki-sparql]: Wikipedia contributors. (n.d.). *SPARQL*. Wikipedia. Retrieved 2026-12-26, from https://en.wikipedia.org/wiki/SPARQL
