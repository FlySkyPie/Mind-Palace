# RDFLib 是否支援 TSV 序列化輸出？

## 結論摘要

RDFLib **不支援將 RDF 圖（triple graph）序列化為 TSV**；但針對 **SPARQL SELECT 查詢結果**，RDFLib 已提供 TSV 結果序列化器 `TSVResultSerializer`，且該功能在 `main` 分支上可用，但截至最新正式版 **7.6.0（2026-02-13）** 仍未發布[^repo][^releases][^changelog]。

| 對象 | API | 是否支援 TSV 輸出 | 狀態 |
|---|---|---|---|
| RDF 圖 / triples | `Graph.serialize(format="tsv")` | ❌ 不支援 | 無 `tsv` 圖序列化外掛 |
| SPARQL SELECT 結果 | `Result.serialize(format="tsv")` | ✅ 支援 | `main` 分支；尚未進入正式版 |
| SPARQL TSV 結果解析 | `Result.parse(..., format="tsv")` | ✅ 支援 | 既有功能 |

## RDF 圖序列化：不支援 TSV

RDFLib 的圖序列化外掛位於 `rdflib/plugins/serializers/`，其中沒有 `tsv.py`；`rdflib/plugin.py` 的 `Serializer` 註冊清單僅包含 RDF/XML、Turtle、N3、N-Triples、JSON-LD、N-Quads、TriX、TriG、HexTuples、RDF Patch 與 Jelly 等格式，並未註冊 `tsv` 或 `text/tab-separated-values` 作為圖序列化格式[^plugin][^serializers]。官方「Loading and saving RDF」文件列出的序列化格式也不包含 TSV[^docs]。

因此若呼叫：

```python
graph.serialize(format="tsv")
```

RDFLib 找不到對應的 `Serializer` 外掛，會拋出 `PluginException`。

## SPARQL SELECT 結果序列化：支援 TSV

RDFLib 在 SPARQL 結果模組中新增了 `TSVResultSerializer`，實作 W3C **SPARQL 1.1 Query Results TSV Format**，格式名稱為 `tsv` 與 `text/tab-separated-values`[^tsvresults][^plugin]。

```python
from rdflib import Graph

g = Graph()
result = g.query("SELECT ?s ?p ?o WHERE { ?s ?p ?o }")
result.serialize(format="tsv")
```

此序列化器限制只能處理 `result.type == "SELECT"` 的結果，否則會拋出錯誤[^tsvresults]。輸出格式為：首列是以 `?` 開頭的變數名稱、以 tab 分隔；後續每列為一組 solution，欄位以 tab 分隔，RDF term 以 Turtle/SPARQL 語法編碼，literal 內的 tab、newline、carriage return 會轉義為 `\t`、`\n`、`\r`[^tsvresults]。

```mermaid
flowchart LR
    A["SPARQL SELECT 查詢"] --> B["Result 物件"]
    B -->|"result.serialize(format='tsv')"| C["TSV 結果序列化器"]
    C --> D["W3C SPARQL 1.1 TSV 輸出"]
    E["RDF Graph"] -->|"graph.serialize(format='tsv')"| F["PluginException：不支援"]
```

## 發布狀態與版本脈絡

`TSVResultSerializer` 被列在 `CHANGELOG.md` 的 **Unreleased** 區段，代表它存在於 `main` 分支但尚未包含在任何正式發布版本中[^changelog]。RDFLib 最新正式版為 **7.6.0**，發布日期為 **2026-02-13**[^releases]。相對地，`TSVResultParser`（解析 SPARQL TSV 結果）早已存在於正式版本，CHANGELOG 中過去也曾有解析器的修正紀錄[^changelog][^tsvresults]。

若要在目前正式版中輸出 SPARQL 結果的 TSV，需等待包含 `TSVResultSerializer` 的新版本發布，或直接使用 `main` 分支；若需求是將 RDF 圖輸出成表格，則需自行轉換，或使用 RDFLib 支援的其他序列化格式（例如 N-Triples、Turtle、JSON-LD）。

## 專案背景

RDFLib 是 Python 的 RDF 處理函式庫，GitHub 專案為 `RDFLib/rdflib`，約有 **2,600 顆星**[^repo]。

## 參考文獻

[^repo]: RDFLib. (n.d.). *RDFLib/rdflib: RDFLib is a Python library for working with RDF*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib

[^releases]: RDFLib. (2026-02-13). *Releases · RDFLib/rdflib*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib/releases

[^changelog]: RDFLib. (n.d.). *CHANGELOG.md*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib/blob/main/CHANGELOG.md

[^plugin]: RDFLib. (n.d.). *rdflib/plugin.py*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib/blob/main/rdflib/plugin.py

[^serializers]: RDFLib. (n.d.). *rdflib/plugins/serializers/*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib/tree/main/rdflib/plugins/serializers

[^tsvresults]: RDFLib. (n.d.). *rdflib/plugins/sparql/results/tsvresults.py*. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib/blob/main/rdflib/plugins/sparql/results/tsvresults.py

[^docs]: RDFLib. (n.d.). *Loading and saving RDF*. RDFLib Documentation. Retrieved 2026-12-25, from https://rdflib.readthedocs.io/en/stable/intro_to_parsing/
