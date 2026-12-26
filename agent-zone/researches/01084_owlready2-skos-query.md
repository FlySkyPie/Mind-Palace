# 使用 Owlready2 查詢 SKOS 檔案的實作指南

## 摘要

Owlready2 是一個以 Python 撰寫的本體導向程式設計（ontology-oriented programming）套件，內建最佳化的 RDF quadstore，可將 OWL 本體中的類別、個體與屬性對應為 Python 物件[^owl-github]。SKOS（Simple Knowledge Organization System）是一套以 RDF 描述知識組織系統（如詞表、分類法、主題標目）的 W3C 建議標準，其核心命名空間為 `http://www.w3.org/2004/02/skos/core#`[^skos-ref]。由於 SKOS 本質上是 RDF 資料，Owlready2 可以將其視為一般本體載入，並透過原生 SPARQL 引擎、Python 物件屬性存取或 RDFlib 圖形轉換三種方式查詢[^owl-sparql][^owl-onto]。

實務上最重要的兩個前提是：

1. **檔案格式**：Owlready2 原生支援 RDF/XML、OWL/XML 與 NTriples，**不支援 Turtle（`.ttl`）**，因此 Turtle 格式的 SKOS 檔案必須先以 RDFlib 轉成 NTriples 或 RDF/XML 再載入[^owl-onto][^turtle-issue-13][^turtle-issue-21]。
2. **不需要推理器**：SKOS 的 `broader`／`narrower` 等關聯只是一般 RDF 屬性，典型的詞表查詢以 SPARQL 屬性路徑（property path）即可完成，通常無須呼叫 `sync_reasoner()`[^owl-reasoning]。

---

## 1. Owlready2 專案概況

Owlready2 由 pwin 維護，GitHub 儲存庫為 `pwin/owlready2`，截至查證時具有 **232 顆星**、34 個 fork，授權條款為 LGPL-3.0-or-later[^owl-github][^owl-pypi]。它支援自動分類（內建 HermiT 與 Pellet 推理器）、SWRL 規則、全文搜尋，並宣稱已測試至 10 億筆 RDF triples[^owl-github]。

最新版本為 **0.51**，發佈日期為 **2026-06-22**，要求 Python `>=3.6`[^owl-pypi][^owl-pypi-json]。本指南的程式範例以該版本 API 為準。

### 1.1 為什麼可以用來查詢 SKOS？

Owlready2 並未提供專屬的 SKOS 子模組，而是將 SKOS 視為一般 OWL 本體處理：`skos:Concept` 會成為 OWL 類別，每個概念（例如 `<http://example.org/concept/animal>`）則成為該類別的個體（Individual），而 `skos:prefLabel`、`skos:broader` 等則分別被視為註解屬性（annotation property）與物件屬性（object property）[^owl-onto][^owl-annotations][^owl-properties]。

---

## 2. 安裝

```bash
pip install owlready2
```

若 SKOS 檔案為 Turtle 格式，需額外安裝 RDFlib 作為轉檔工具；RDFlib 最新版本為 7.6.0（2026-02-13 發佈，BSD-3-Clause，Python `>=3.8.1`）[^rdflib-pypi]：

```bash
pip install rdflib
```

---

## 3. 載入 SKOS 檔案

### 3.1 支援的檔案格式

Owlready2 官方文件指出，它可讀取 **RDF/XML、OWL/XML、NTriples**，格式會自動偵測；輸出則支援 RDF/XML 與 NTriples[^owl-onto]。Turtle 不在支援清單中[^owl-onto]。

Turtle 支援的缺席已有長期追蹤紀錄：GitHub Issue #13「Parsing error in Turtle/N3 ontology」自 2021-08-14 開啟，指出 Owlready2 的 NTriples 解析器嘗試將每行切分為 subject、predicate、object 三個欄位，遇到 Turtle 的空白節點語法（如 `[ rdf:type owl:AllDisjointClasses ... ]`）時會拋出 `OwlReadyOntologyParsingError: NTriples parsing error (or unrecognized file format)`；Issue #21「Feature: Import turtle flies」於 2022-03-21 提出直接匯入 Turtle 的功能請求，但維護者未回應，兩者至今仍為開啟狀態[^turtle-issue-13][^turtle-issue-21]。由於許多 SKOS 詞表以 Turtle 發佈，這個限制對 SKOS 使用者尤其關鍵。

### 3.2 載入 RDF/XML 格式的 SKOS

```python
from owlready2 import *

onto = get_ontology("file:///home/user/skos/vocabulary.rdf").load()
```

`get_ontology()` 接受本體 IRI，`.load()` 會載入指定的 `file://` 路徑；重複呼叫 `.load()` 是安全的，本體只會被載入一次[^owl-onto]。

### 3.3 載入 Turtle 格式的 SKOS（RDFlib 轉檔）

標準作法是先用 RDFlib 解析 Turtle，再序列化為 NTriples，最後交由 Owlready2 載入[^turtle-issue-13]：

```python
import rdflib
from owlready2 import get_ontology

g = rdflib.Graph()
g.parse("/home/user/skos/vocabulary.ttl", format="turtle")

with open("/tmp/skos_converted.nt", "wb") as f:
    f.write(g.serialize(format="nt", encoding="utf-8"))

onto = get_ontology("file:///tmp/skos_converted.nt").load()
```

若不想落盤，也可將 RDFlib 序列化結果寫入暫存檔後再載入；RDFlib 本身即具備完整的 SPARQL 1.1 查詢能力，若無需 OWL 推理，直接以 RDFlib 查詢亦是一種簡化路線[^owl-onto][^turtle-issue-13]。

---

## 4. 以 SPARQL 查詢 SKOS

### 4.1 原生 SPARQL 引擎與結果型態

`default_world.sparql()` 回傳一個 generator，需以 `list()` 具象化；每列結果為一個 list[^owl-sparql]：

```python
from owlready2 import default_world

results = list(default_world.sparql("""
    SELECT ?concept ?label
    WHERE {
        ?concept a skos:Concept .
        ?concept skos:prefLabel ?label .
    }
"""))
```

查詢回傳的實體會自動轉為 Owlready 的 Python 物件（Class、Individual、Property 等），而非原始 IRI 字串[^owl-sparql]。

### 4.2 前綴處理

Owlready2 原生引擎自動預先定義 `rdf:`、`rdfs:`、`owl:`、`xsd:`、`obo:`、`owlready:` 等前綴，並可從本體 IRI 自動推導前綴；文件亦說明使用者仍可自行定義 `PREFIX`[^owl-sparql]。SKOS 的 `skos:` 前綴通常不會自動出現，建議在查詢中明確宣告：

```sparql
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
```

### 4.3 常見 SKOS 查詢範例

#### (1) 列出所有概念與其 `prefLabel`（限定語言）

```python
rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT ?concept ?label
    WHERE {
        ?concept a skos:Concept .
        ?concept skos:prefLabel ?label .
        FILTER(LANG(?label) = "zh")
    }
    ORDER BY ?label
"""))
```

#### (2) 以標籤找概念（含別名）

```python
rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT DISTINCT ?concept
    WHERE {
        ?concept skos:prefLabel ?label .
        FILTER(STR(?label) = "動物")
    }
"""))
```

`skos:prefLabel`、`skos:altLabel`、`skos:hiddenLabel`、`skos:definition` 等均為 SKOS 詞彙屬性，可直接在 SPARQL 中使用；`skos:prefLabel` 在每種語言中最多一個[^skos-ref]。

#### (3) 取得某概念的直接上位概念（`broader`）

```python
rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT ?broader ?broaderLabel
    WHERE {
        <http://example.org/concept/animal> skos:broader ?broader .
        ?broader skos:prefLabel ?broaderLabel .
    }
"""))
```

#### (4) 取得所有祖先概念（多層 `broader+`）

```python
rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT DISTINCT ?ancestor ?label
    WHERE {
        <http://example.org/concept/animal> skos:broader+ ?ancestor .
        ?ancestor skos:prefLabel ?label .
    }
"""))
```

Owlready2 原生引擎支援屬性路徑表示式（例如 `rdfs:subClassOf*`），可用於 `skos:broader+`、`skos:narrower+` 等傳遞性走訪[^owl-sparql]。

#### (5) 取得某概念的所有後代概念

```python
rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT DISTINCT ?descendant
    WHERE {
        ?descendant skos:broader+ <http://example.org/concept/animal> .
    }
"""))
```

#### (6) 取得概念方案的頂層概念

```python
rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT ?top ?label
    WHERE {
        <http://example.org/scheme/my-scheme> skos:hasTopConcept ?top .
        ?top skos:prefLabel ?label .
    }
"""))
```

`skos:hasTopConcept` 由 `skos:ConceptScheme` 指向其頂層概念，其反義屬性為 `skos:topConceptOf`[^skos-ref]。

#### (7) 統計概念數量

```python
rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT (COUNT(?c) AS ?nb)
    WHERE { ?c a skos:Concept . }
"""))
```

官方文件示範以 `SELECT (COUNT(?x) AS ?nb)` 統計 `owl:Class` 數量，並回傳 `[[60448]]` 形式的結果[^owl-sparql]。

### 4.4 參數化查詢

為避免 SPARQL 注入並提升效能，Owlready2 提供 `??` 與編號參數 `??1`、`??2`[^owl-sparql]：

```python
import owlready2

rows = list(default_world.sparql("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT ?concept
    WHERE { ?? skos:prefLabel ?label . }
""", ["動物"]))
```

參數值可以是 Owlready 實體或純量資料（字串、整數等）[^owl-sparql]。

### 4.5 原生 SPARQL 引擎的支援範圍

官方文件列出原生引擎支援與不支援的語法如下[^owl-sparql]：

| 類別 | 支援 | 不支援 |
| :--- | :--- | :--- |
| 查詢型態 | `SELECT`、`INSERT`、`DELETE` | `ASK`、`DESCRIBE`、`CONSTRUCT`、`LOAD`、`ADD`、`MOVE`、`COPY`、`CLEAR`、`DROP` |
| 語句 | `UNION`、`OPTIONAL`、`FILTER`、`BIND`、`FILTER EXISTS`、`FILTER NOT EXISTS`、`GRAPH`、子查詢、`VALUES` | `MINUS`、`SERVICE`（聯邦查詢）、`FROM`／`FROM NAMED`、`INSERT DATA`／`DELETE DATA`／`DELETE WHERE` |
| 屬性路徑 | `a/rdfs:subClassOf*` 等一般表示式 | 巢狀重複（如 `(a/p*)*`）、重複內的序列、重複內的負屬性集合 |

若查詢需要 `MINUS` 或 `CONSTRUCT` 等不支援語法，可改用 RDFlib 圖形後端[^owl-sparql]：

```python
from owlready2 import default_world

graph = default_world.as_rdflib_graph()
rows = list(graph.query("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT ?concept ?label
    WHERE {
        ?concept a skos:Concept .
        ?concept skos:prefLabel ?label .
        MINUS { ?concept skos:altLabel "obsolete"@en }
    }
"""))
```

`graph.query_owlready(...)` 則會自動將結果轉換為 Python／Owlready 物件[^owl-sparql]。不過官方文件提醒 RDFlib 效能遠低於 Owlready 原生引擎，仍建議優先使用原生 SPARQL[^owl-sparql]。

---

## 5. 以 Python 物件方式存取 SKOS

若不使用 SPARQL，也可直接操作 Owlready2 的 Python 物件模型。`onto.individuals()` 可走訪本體中的所有個體，`onto.get_namespace(...)` 可取得指定命名空間下的類別與屬性[^owl-onto]。

```python
from owlready2 import get_ontology

onto = get_ontology("file:///home/user/skos/vocabulary.rdf").load()

skos = onto.get_namespace("http://www.w3.org/2004/02/skos/core#")
Concept = skos.Concept

# 走訪所有 skos:Concept 個體
for concept in Concept.instances():
    labels = concept[skos.prefLabel]        # 取得 prefLabel 清單
    broader = concept[skos.broader]          # 取得 broader 清單
    print(concept, labels, broader)
```

`.instances()` 會回傳包含子類別在內的實例[^owl-github]。註解屬性（annotation properties）在 Owlready2 中一律以清單形式存取，且支援語言標記，例如 `concept.prefLabel` 會回傳 `locstr` 清單，可用 `concept.prefLabel.zh` 篩選特定語言[^owl-annotations]。物件屬性亦可以相同方式讀取，並可用 `INDIRECT_` 前綴取得考量傳遞性與子屬性後的間接關聯，或使用 `get_relations()` 取得所有（主詞, 受詞）配對[^owl-properties]。

簡單搜尋則可使用 `onto.search(...)`，支援 `iri`、`type`、`is_a`、`subclass_of`、`subproperty_of` 與任意屬性名稱作為關鍵字，並可使用 `*` 萬用字元[^owl-onto]：

```python
concepts = onto.search(type=skos.Concept)
matched = onto.search(prefLabel="*動物*")
```

---

## 6. 常見陷阱與注意事項

### 6.1 不需要（也不建議）對純 SKOS 執行推理器

`sync_reasoner()` 預設執行 HermiT，`sync_reasoner_pellet()` 執行 Pellet；兩者皆以 Java 實作，需要 JVM[^owl-reasoning]。SKOS 的 `skos:broader`、`skos:narrower`、`skos:related` 只是一般 RDF 屬性，並非 OWL 邏輯公理，典型詞表查詢以 SPARQL 屬性路徑即可完成，通常無須推理[^owl-reasoning][^skos-ref]。僅當 SKOS 資料與具有邏輯定義的 OWL 類別混合，且需要分類推論時，才需要執行推理器[^owl-reasoning]。

### 6.2 `broader` 與 `narrower` 的對稱性

SKOS 規格定義 `skos:broader` 與 `skos:narrower` 互為反義、`skos:broaderTransitive` 與 `skos:narrowerTransitive` 互為反義且具傳遞性[^skos-ref]。然而在 RDF／OWL 的實際實作中，`skos:broader` 與 `skos:narrower` 未必被宣告為 `owl:inverseOf`，因此推理器不會自動由 `broader` 推得 `narrower`（反之亦然）。實務上應在 SPARQL 中明確查詢所需方向，或使用 `skos:broader+` 進行傳遞走訪[^skos-ref][^owl-sparql]。

### 6.3 Turtle 檔案會載入失敗

如第 3.1 節所述，Turtle 不受原生支援，載入 `.ttl` 會拋出 `OwlReadyOntologyParsingError`；必須先以 RDFlib 轉為 NTriples 或 RDF/XML[^owl-onto][^turtle-issue-13]。

### 6.4 `prefLabel` 不會自動變成 `.label`

`rdfs:label` 是內建註解屬性，可直接以 `entity.label` 存取；但 SKOS 的 `skos:prefLabel` 使用不同命名空間，通常需透過命名空間取得屬性物件再以 `concept[skos.prefLabel]` 存取，或直接以 SPARQL 查詢[^owl-annotations][^owl-sparql]。

### 6.5 效能考量

官方文件指出原生 SPARQL 引擎效能遠優於 RDFlib，並建議盡量避免未標型別的註解屬性以減少效能損失；`rdfs:label` 與 `rdfs:comment` 預設已納入資料屬性清單[^owl-sparql]。

---

## 7. 決策流程

```mermaid
flowchart TD
    A["取得 SKOS 檔案"] --> B{"檔案格式？"}
    B -->|"RDF/XML 或 OWL/XML 或 NTriples"| C["get_ontology(file://...).load()"]
    B -->|"Turtle (.ttl)"| D["RDFlib 解析 Turtle"]
    D --> E["序列化為 NTriples"]
    E --> C
    C --> F{"查詢需求？"}
    F -->|"一般 SELECT／屬性路徑"| G["default_world.sparql() 原生引擎"]
    F -->|"需要 MINUS／CONSTRUCT 等"| H["default_world.as_rdflib_graph().query()"]
    F -->|"簡單物件存取"| I["onto.individuals()／onto.search()"]
    G --> J["取得結果，實體自動轉為 Owlready 物件"]
    H --> J
    I --> J
```

---

## 8. 結論

使用 Owlready2 查詢 SKOS 檔案時，建議遵循以下流程：

1. **確認格式**：優先取得 RDF/XML 或 NTriples 版本；若只有 Turtle，先以 RDFlib 轉為 NTriples 再載入[^owl-onto][^turtle-issue-13]。
2. **載入本體**：以 `get_ontology("file:///...").load()` 載入[^owl-onto]。
3. **查詢**：以 `default_world.sparql()` 搭配 `PREFIX skos:` 執行原生 SPARQL，利用 `skos:broader+` 等屬性路徑走訪階層；需要 `MINUS`、`CONSTRUCT` 等語法時改用 `as_rdflib_graph()`[^owl-sparql]。
4. **避免不必要的推理**：純 SKOS 詞表不需要 `sync_reasoner()`；`broader`／`narrower` 的對稱性應在查詢中明確處理[^owl-reasoning][^skos-ref]。

整體而言，Owlready2 能有效將 SKOS 詞表當作本體載入並以 SPARQL 查詢，但在 Turtle 支援與部分 SPARQL 語法上存在已知限制，選型時應納入評估[^owl-sparql][^turtle-issue-21]。

---

## 參考文獻

[^owl-github]: pwin. (n.d.). *owlready2* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/pwin/owlready2

[^owl-pypi]: pwin. (2026). *owlready2* (Version 0.51) [Computer software]. PyPI. https://pypi.org/project/owlready2/

[^owl-pypi-json]: Python Package Index. (2026-06-22). *owlready2 0.51 release metadata*. https://pypi.org/pypi/owlready2/json

[^owl-onto]: pwin. (n.d.). *Managing ontologies*. Owlready2 documentation. Retrieved 2026-12-25, from https://owlready2.readthedocs.io/en/latest/onto.html

[^owl-sparql]: pwin. (n.d.). *SPARQL queries*. Owlready2 documentation. Retrieved 2026-12-25, from https://owlready2.readthedocs.io/en/latest/sparql.html

[^owl-annotations]: pwin. (n.d.). *Annotations*. Owlready2 documentation. Retrieved 2026-12-25, from https://owlready2.readthedocs.io/en/latest/annotations.html

[^owl-properties]: pwin. (n.d.). *Properties*. Owlready2 documentation. Retrieved 2026-12-25, from https://owlready2.readthedocs.io/en/latest/properties.html

[^owl-reasoning]: pwin. (n.d.). *Reasoning*. Owlready2 documentation. Retrieved 2026-12-25, from https://owlready2.readthedocs.io/en/latest/reasoning.html

[^turtle-issue-13]: pwin. (2021-08-14). *Parsing error in Turtle/N3 ontology* [Issue #13]. GitHub. https://github.com/pwin/owlready2/issues/13

[^turtle-issue-21]: markdoerr. (2022-03-21). *Feature: Import turtle flies* [Issue #21]. GitHub. https://github.com/pwin/owlready2/issues/21

[^skos-ref]: Miles, A., & Bechhofer, S. (Eds.). (2009-08-18). *SKOS Simple Knowledge Organization System reference*. World Wide Web Consortium. https://www.w3.org/TR/2009/REC-skos-reference-20090818/

[^rdflib-pypi]: RDFLib Team. (2026). *rdflib* (Version 7.6.0) [Computer software]. PyPI. https://pypi.org/project/rdflib/
