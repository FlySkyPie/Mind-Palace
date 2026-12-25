# Python 讀取與查詢 SKOS（Simple Knowledge Organization System）檔案之解決方案調查

## 摘要

SKOS（Simple Knowledge Organization System，簡單知識組織系統）是 W3C 制定的一套以 RDF 為基礎的標準，用於表達索引典、分類法、權威檔等知識組織系統[^w3c-skos]。在 Python 生態中，讀取與查詢 SKOS 檔案的核心工具是 **RDFLib**，它提供 RDF 解析、序列化與 SPARQL 查詢能力，並內建 `SKOS` 命名空間[^rdflib]。在此之上，另有 **Skosify**、**Ontospy**、**pyLODE**、**skosprovider**、**python-skos** 等專用套件，分別處理驗證轉換、探索視覺化、文件產生、抽象查詢介面與物件模型持久化等需求[^skosify][^ontospy][^pylode][^skosprovider][^python-skos]。本報告整理各方案的定位、安裝方式、代表性程式碼與適用情境，並以比較表與決策流程圖協助讀者選擇。

## 背景：什麼是 SKOS

SKOS 以 RDF 三元組描述概念（`skos:Concept`）、概念方案（`skos:ConceptScheme`）、集合（`skos:Collection`），並提供 `skos:prefLabel`（首選標籤）、`skos:altLabel`（替代標籤）、`skos:broader`／`skos:narrower`（上下位關係）、`skos:related`（關聯）等詞彙[^w3c-skos]。SKOS 檔案常見格式包含 RDF/XML、Turtle（`.ttl`）、N-Triples、JSON-LD 等，因此任何能處理 RDF 的 Python 函式庫原則上都能讀取 SKOS[^rdflib]。

## 核心方案：RDFLib

**RDFLib** 是 Python 處理 RDF 的基礎函式庫，支援主要 RDF 格式的解析與序列化、記憶體內 Graph 儲存、SPARQL 1.1 查詢與更新，以及包含 `SKOS` 在內的命名空間綁定；多數 SKOS 專用套件皆建立於其上[^rdflib]。GitHub 約 2,600 顆星[^rdflib]。

安裝：

```bash
pip install rdflib
```

基本讀取與查詢範例：

```python
from rdflib import Graph, RDF
from rdflib.namespace import SKOS

g = Graph()
g.parse("myvocabulary.ttl", format="turtle")

for concept in g.subjects(RDF.type, SKOS.Concept):
    pref = g.value(concept, SKOS.prefLabel)
    print(concept, pref)

    for alt in g.objects(concept, SKOS.altLabel):
        print("  altLabel:", alt)
    for broader in g.objects(concept, SKOS.broader):
        print("  broader:", broader)
    for narrower in g.objects(concept, SKOS.narrower):
        print("  narrower:", narrower)

results = g.query("""
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    SELECT ?concept ?label WHERE {
        ?concept a skos:Concept ;
                 skos:prefLabel ?label .
    }
""")
```

SPARQL 屬性路徑可處理多層階層；因 `skos:broader` 預設不具遞移性，需以 `skos:broader+` 取得所有後代概念[^backendroadmap]。例如：

```sparql
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?topic ?label WHERE {
    ?topic a skos:Concept ;
           skos:broader+ <http://example.org/concept_D3> ;
           skos:prefLabel ?label .
}
```

## 專用套件

### Skosify：驗證、轉換與充實

**Skosify** 可驗證、轉換並改善 SKOS 詞彙，接受 RDFS／OWL／SKOS 輸入並輸出符合最佳實務的 SKOS；能推論 `skos:broader`／`skos:narrower` 階層關係、遞移閉包與 `skos:topConcept` 標記，同時提供 CLI 與 Python API[^skosify]。GitHub 約 68 顆星[^skosify]。

```bash
pip install skosify
```

```python
import skosify

voc = skosify.skosify('myontology.owl', label='My Ontology')
voc.serialize(destination='myontology-skos.rdf', format='xml')

from rdflib import Graph
rdf = Graph()
rdf.parse('myvocab.ttl')
skosify.infer.skos_hierarchical(rdf, narrower=True)
skosify.infer.skos_transitive(rdf, narrower=True)
skosify.infer.skos_topConcept(rdf)
```

### Ontospy：探索、檢視與文件產生

**Ontospy** 是輕量的 Python 函式庫與 CLI，用於檢視與視覺化 RDFS、OWL、SKOS、SHACL 詞彙；載入 Graph 後提供豐富物件，可列出概念、概念方案及其關係，並能產生 HTML、Markdown 文件與互動式圖表[^ontospy]。GitHub 約 258 顆星[^ontospy]。

```bash
pip install ontospy
```

```python
from ontospy import Ontospy

onto = Ontospy("myvocab.ttl")
for concept in onto.concepts:
    print(concept.prefLabel, concept.uri)
    print("  Broader:", [c.prefLabel for c in concept.parents()])
    print("  Narrower:", [c.prefLabel for c in concept.children()])

onto.html(destination="output.html")
```

### pyLODE：產生人類可讀的 HTML 文件

**pyLODE** 是 Java 版 LODE 的 Python 重實作，可從 OWL 本體與 SKOS 詞彙產生人類可讀的 HTML 頁面；其 `vocpub` 設定檔專為 SKOS 詞彙（`skos:ConceptScheme`、概念與集合）設計，可作為 CLI、Python 模組、Docker 容器或網路服務執行[^pylode]。GitHub 約 237 顆星[^pylode]。

```bash
pip install pylode
pylode my-skos-vocabulary.ttl -o my-vocab.html -p vocpub
```

```python
from pylode.profiles.vocpub import VocPub

od = VocPub(ontology="my-skos-vocabulary.ttl")
od.make_html(destination="my-vocab-documentation.html")
```

### skosprovider：統一的 SKOS 查詢抽象層

**skosprovider** 是 SKOS 詞彙（索引典、受控詞表、權威檔）的 Python 抽象層，提供 `VocabularyProvider` 介面與 `get_all()`、`get_by_id()`、`find()` 等方法；支援多種後端，其 RDF 後端（`RDFProvider`）原位於 `skosprovider_rdf`，現已併入主套件（v2.0+）[^skosprovider]。GitHub 約 18 顆星[^skosprovider]。`skosprovider_rdf` 舊套件（約 3 顆星）已棄用[^skosprovider-rdf]。

```bash
pip install skosprovider
```

```python
from rdflib import Graph
from skosprovider.providers import RDFProvider

graph = Graph()
graph.parse("products.ttl", format="turtle")

provider = RDFProvider({'id': 'PRODUCTS'}, graph)
all_concepts = provider.get_all()
results = provider.find({'label': 'jewelry'})
concept = provider.get_by_id('http://example.com/Jewellery')
```

### python-skos：SKOS 物件模型與 SQLAlchemy 持久化

**python-skos** 將 SKOS 核心元素（`Concept`、`Collection`、`ConceptScheme`）實作為 Python 物件，提供從 SKOS RDF 載入的 API，並以 SQLAlchemy 將模型持久化至 SQL 資料庫（SQLite、PostgreSQL 等）；可將 `broader`、`narrower`、`related`、`exactMatch` 等關係映射為 Python 物件關聯[^python-skos]。GitHub 約 13 顆星[^python-skos]。此套件為舊專案，要求 Python 2.6／2.7，較適合作為參考或教學用途[^python-skos]。

```python
import rdflib
import skos

graph = rdflib.Graph()
graph.parse("myvocab.rdf", format="xml")
loader = skos.RDFLoader(graph)

concept = loader['http://example.com/concept/1']
print(concept.prefLabel)
print(concept.definition)
print("Broader:", list(concept.broader.values()))
print("Narrower:", list(concept.narrower.values()))
```

### concepttordf：由 Python 物件產生 SKOS RDF

**concepttordf** 是小型函式庫，用於將概念集合（`Concept`、`Collection`、`Contact`）映射為 SKOS RDF，設計上依循挪威 SKOS 應用設定檔；適合由 Python 物件「產生」SKOS RDF，而非讀取既有 SKOS 檔案[^concepttordf]。

```bash
pip install concepttordf
```

```python
from concepttordf import Concept, Collection

c = Concept()
c.identifier = "http://example.com/concept/1"
c.pref_label = {"en": "My Concept"}
rdf_output = c.to_rdf()
```

## 比較表

| 套件 | 主要用途 | GitHub 星數 | 安裝 | 關鍵優勢 |
|---|---|---|---|---|
| **RDFLib** | 核心 RDF 解析、SPARQL、圖形操作 | 約 2,600 | `pip install rdflib` | 通用萬用工具，以 SPARQL 查詢 SKOS |
| **Skosify** | 驗證、轉換與充實 SKOS | 約 68 | `pip install skosify` | 清理／轉換非 SKOS → SKOS |
| **Ontospy** | 檢視、探索與文件化 SKOS／OWL／RDFS | 約 258 | `pip install ontospy` | 豐富物件 API＋HTML 文件產生 |
| **pyLODE** | 產生 SKOS／OWL 的 HTML 文件 | 約 237 | `pip install pylode` | SKOS 詞彙的最佳 HTML 文件 |
| **skosprovider** | 統一 SKOS 查詢抽象層 | 約 18 | `pip install skosprovider` | Provider 模式，查詢 API 簡潔 |
| **python-skos** | SKOS 物件模型＋SQLAlchemy 持久化 | 約 13 | `pip install python-skos` | SQL 後端查詢（舊專案） |
| **concepttordf** | 由 Python 物件建構 SKOS RDF | 小型 | `pip install concepttordf` | 程式化產生 SKOS RDF |

## 方案選擇流程

```mermaid
flowchart TD
    A[需要讀取/查詢 SKOS 檔案] --> B{主要需求是什麼?}
    B -->|直接解析與 SPARQL 查詢| C[RDFLib]
    B -->|清理、轉換、推論階層| D[Skosify]
    B -->|互動探索與物件 API| E[Ontospy]
    B -->|產生人類可讀 HTML 文件| F[pyLODE]
    B -->|統一 Provider 查詢介面| G[skosprovider]
    B -->|物件模型與 SQL 持久化| H[python-skos]
    B -->|由 Python 物件產生 SKOS| I[concepttordf]
    C --> D
    C --> E
    C --> F
    C --> G
```

## 建議

對於大多數「讀取與查詢 SKOS」的需求，**RDFLib** 搭配 SPARQL 即可涵蓋完整情境；若需要驗證與補強階層關係可加上 **Skosify**，需要簡潔查詢 API 可加上 **skosprovider**，需要互動探索可採用 **Ontospy**，需要產生文件則使用 **pyLODE**[^rdflib][^skosify][^skosprovider][^ontospy][^pylode]。

## 參考文獻

[^w3c-skos]: World Wide Web Consortium. (2009-08-18). *SKOS Simple Knowledge Organization System Reference*. https://www.w3.org/TR/skos-reference/

[^rdflib]: RDFLib. (n.d.). *RDFLib/rdflib*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib

[^skosify]: National Library of Finland. (n.d.). *NatLibFi/Skosify*. GitHub. Retrieved 2026-12-25, from https://github.com/NatLibFi/Skosify

[^ontospy]: Cagnoni, M. (n.d.). *lambdamusic/Ontospy*. GitHub. Retrieved 2026-12-25, from https://github.com/lambdamusic/Ontospy

[^pylode]: RDFLib. (n.d.). *RDFLib/pyLODE*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/pyLODE

[^skosprovider]: Onroerend Erfgoed. (n.d.). *OnroerendErfgoed/skosprovider*. GitHub. Retrieved 2026-12-25, from https://github.com/OnroerendErfgoed/skosprovider

[^skosprovider-rdf]: Onroerend Erfgoed. (n.d.). *OnroerendErfgoed/skosprovider_rdf*. GitHub. Retrieved 2026-12-25, from https://github.com/OnroerendErfgoed/skosprovider_rdf

[^python-skos]: geo-data. (n.d.). *geo-data/python-skos*. GitHub. Retrieved 2026-12-25, from https://github.com/geo-data/python-skos

[^concepttordf]: Informasjonsforvaltning. (n.d.). *concepttordf documentation*. Read the Docs. Retrieved 2026-12-25, from https://concepttordf.readthedocs.io/en/stable/

[^backendroadmap]: Backend Roadmap. (n.d.). *SKOS Taxonomies & Concept Schemes*. Retrieved 2026-12-25, from https://backendroadmap.com/knowledge-graphs/06-ontology-engineering/07-skos-taxonomies-and-concept-schemes/
