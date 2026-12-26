# RDFLib SPARQL 實作效能評估

## 摘要

RDFLib（RDFLib Team）是一套以純 Python 實作的 RDF 程式庫，內建 SPARQL 1.1 查詢與更新引擎，最新穩定版為 7.6.0（2026-02-13），GitHub 約 2,600 顆星[^repo]。整體而言，其 SPARQL 效能屬於「可用於中小型資料集與原型開發、但不適合大規模或高吞吐生產場景」的等級：官方維護者與外部基準測試都指出，純 Python 實作、簡易查詢規劃器與 pyparsing 剖析成本，使其相較於 Apache Jena 與 Oxigraph 等原生引擎慢上一個數量級以上[^mailing][^trainmarks]。在 1,000 萬三元組的基準中，RDFLib 6 個 SPARQL 查詢耗時約為 Oxigraph（Rust 核心）的 14 至 48 倍、Apache Jena 的 1.8 至 47 倍[^trainmarks]。實務上可透過 `prepareQuery()`、手動調整三元組樣式順序、改用 `oxrdflib`（Oxigraph）儲存後端，或透過 `SPARQLStore`/`SPARQLUpdateStore` 將查詢委派給遠端三元組儲存庫等方式改善[^prepare][^oxrdflib][^sparqlstore]。

## 基本資訊

| 項目 | 內容 |
| :--- | :--- |
| 專案 | RDFLib（`RDFLib/rdflib`） |
| GitHub 星數 | 約 2,600 顆星[^repo] |
| 最新穩定版 | 7.6.0（2026-02-13）[^pypi] |
| 授權 | BSD-3-Clause[^pypi] |
| 語言／執行環境 | 純 Python，7.x 支援 Python 3.8.1 以上[^pypi] |
| SPARQL 支援 | SPARQL 1.1 Query 與 Update[^pypi] |
| 專案首頁 | <https://github.com/RDFLib/rdflib>[^repo] |

## 架構與效能相關設計

RDFLib 的 SPARQL 實作位於 `rdflib/plugins/sparql/`，處理流程為：SPARQL 文字經 pyparsing 產出剖析樹，轉換為 SPARQL 代數計畫，再由遞迴求值器對資料圖形求值[^arch]。此設計與 W3C SPARQL 1.1 規範的圖形樣式轉換流程一致，功能涵蓋 SELECT／ASK／CONSTRUCT／DESCRIBE、BGP、OPTIONAL、UNION、MINUS、GRAPH、VALUES、屬性路徑、聚合函式、子查詢與 SPARQL Update 等[^arch]。

```mermaid
flowchart LR
    A[SPARQL 文字] --> B[pyparsing 剖析樹]
    B --> C[SPARQL 代數計畫]
    C --> D[遞迴求值器]
    D --> E[圖形儲存後端]
    E --> F[查詢結果]
    D --> G[自訂求值外掛 CUSTOM_EVALS]
    D --> H[委派給 Store 提供的引擎]
```

效能相關的設計特徵包括：

- **純 Python、無原生擴充**：所有三元組比對、變數綁定與迴圈都在 Python 解譯器內執行，缺乏 C 或 Rust 內層迴圈，資料以弱型別物件與字典形式傳遞[^mailing]。
- **記憶體儲存為字典的字典**：預設 Memory store 以 Python 字典巢狀結構儲存三元組，沒有類似 SPOG（Subject-Predicate-Object-Graph）的原生索引，資料須全部放入記憶體[^trainmarks]。
- **簡易查詢規劃器**：代數轉換階段的 `reorderTriples()` 僅依「已綁定元件數量」排序三元組樣式，並未維護述詞使用頻率統計來做選擇性估計；維護者 Gunnar Aastrand Grimnes 直言此規劃器「很糟」，且沒有進一步的代數改寫[^mailing]。求值階段雖有延遲結合（lazy join）與 BGP 排序，可將左側綁定推入右側以減少無關三元組的讀取，但仍屬基本層級的啟發式[^docs]。
- **剖析成本**：首次查詢需以 pyparsing 建構 SPARQL 文法，啟動成本顯著偏高；後續查詢較快，`prepareQuery()` 可快取剖析與代數轉換結果[^issue618][^prepare]。
- **可插拔後端**：`Graph.query()` 會先將查詢交給 Store 執行，若 Store 未實作（拋出 `NotImplementedError`）才由預設 Python 引擎處理，因此可接上遠端 SPARQL 端點或其他原生引擎[^arch][^sparqlstore]。

## 量化效能數據

### 跨引擎基準測試

DataTreehouse 的 Trainmarks 基準（2026-11-09 發布）以合成電子商務圖形，在 Apple M3 Max、36 GB RAM、Python 3.14、Java 26.0.1 環境下比較多個 RDF 框架，規模為 10 萬、100 萬與 1,000 萬三元組，每個操作逾時 10 分鐘、採暖機後三次最佳值[^trainmarks]。表列 1,000 萬三元組（XLarge）規模的 SPARQL 查詢耗時：

| 查詢 | 說明 | RDFLib 7.6.0 | Oxigraph 0.5.13 | Jena 6.2.0 |
| :--- | :--- | ---: | ---: | ---: |
| Q1 | 全三元組 COUNT | 36.40 秒 | 0.77 秒 | 1.91 秒 |
| Q2 | GROUP BY + SUM + ORDER BY | 32.60 秒 | 1.81 秒 | 3.12 秒 |
| Q3 | 三實體結合 + 過濾 | 7.55 秒 | 0.35 秒 | 0.30 秒 |
| Q4 | OPTIONAL + GROUP BY | 49.46 秒 | 1.56 秒 | 2.90 秒 |
| Q5 | CONSTRUCT 子圖 | 8.88 秒 | 0.66 秒 | 0.36 秒 |
| Q6 | DELETE-INSERT 更新 | 0.78 秒 | 0.029 秒 | 0.027 秒 |

依上表換算，RDFLib 在此規模下較 Oxigraph 慢約 14 至 48 倍，較 Apache Jena 慢約 1.8 至 47 倍。該基準報告亦明確註明：RDFLib 為純 Python 實作，明顯慢於 Rust 與 Java 框架屬預期結果；在 1,000 萬三元組時，RDFLib 幾乎所有查詢都是受測框架中最慢者[^trainmarks]。在 100 萬三元組規模，RDFLib 讀取 Turtle 約需 190 秒，而 Oxigraph 約 13 秒、Jena 約 16 秒[^trainmarks]。峰值記憶體方面，RDFLib 於 1,000 萬三元組時處理程序 RSS 約 18.7 GB，Oxigraph 約 8.0 GB，Jena 約 6.4 GB（JVM 堆積，量測基準不同，不宜直接比較）[^trainmarks]。

### 管理員與歷史議題

- **首次查詢剖析過慢**：Issue #618（2016-04-12 開啟，2020-08-13 以 wontfix 關閉）回報 `ConjunctiveGraph().query('SELECT ?x WHERE { }')` 在快速機器上耗時 2.8 秒、Raspberry Pi 3 上 18 秒、Raspberry Pi 1 上超過 60 秒，並註明後續查詢很快；維護者表示此問題擱置四年多、無人處理，標記為不修復[^issue618]。
- **大資料集查詢卡住**：Issue #787（2017-11-02 開啟）回報在約 615 萬三元組的本地儲存庫上，一個聯結演員與編劇的 COUNT／GROUP BY 查詢執行兩小時仍未完成；維護者指出查詢會產生笛卡兒積，且「RDFLib 並非為速度而打造」，建議改用 Jena Fuseki 搭配 `SPARQLUpdateStore`[^issue787]。後續討論亦指出 RDFLib 不會如 Virtuoso 般重排三元組樣式，RDFLib 6 以後可用 `SERVICE` 關鍵字查詢外部三元組儲存庫[^issue787]。
- **維護者剖析**：2020 年 rdflib-dev 郵件論壇討論中，Gunnar Aastrand Grimnes 歸納三大原因：pyparsing 很慢、查詢規劃器很糟、Python 本身很慢；並稱「原生 Python SPARQL 引擎永遠不可能與 Jena/Fuseki 匹敵」[^mailing]。另一位維護者 Jörn Hees 則指出原始程式碼以簡潔與正確性為優先，而非速度[^mailing]。
- **相容性限制**：RDFLib 的 SPARQL 1.1 相容性被外部比較列為「部分」而非「完整」；其查詢引擎文件亦指出 `CREATE` 更新尚未實作，且 `SERVICE` 端點必須為 IRI、不支援如 `SERVICE ?endpoint` 的變數端點[^compliance][^docs]。

## 最佳化建議

依官方文件、議題討論與第三方實測，可採行的改善方式如下：

1. **預先編譯查詢**：以 `prepareQuery()` 建立可重複使用的查詢物件，避免每次重新剖析與轉換代數，特別能消除首次查詢的剖析啟動成本[^prepare][^issue618]。
2. **手動排序三元組樣式**：將最具選擇性（回傳結果最少）的樣式放在前面，避免查詢規劃器依已綁定元件數量排序而造成龐大中間結果，必要時調整查詢寫法[^mailing][^issue787]。
3. **改用 `oxrdflib`（Oxigraph 儲存後端）**：`oxrdflib` 為 RDFLib 的 Store 外掛，將 SPARQL 查詢與更新求值委派給 Rust 核心的 pyoxigraph，並提供 `ox-` 前綴的原生剖析器與序列化器；以 `rdflib.Graph(store="Oxigraph")` 即可作為預設儲存後端的替代品，磁碟持久化採 RocksDB[^oxrdflib]。依 Trainmarks 基準，改用 Oxigraph 後端可望帶來約數十倍的查詢加速[^trainmarks]。惟其專案自述 Oxigraph 尚未穩定、磁碟儲存格式未來可能變動，升級前可能需匯出匯入資料[^oxrdflib]。
4. **委派給遠端三元組儲存庫**：透過 `SPARQLStore` 或 `SPARQLUpdateStore` 將查詢送往 Jena Fuseki 等遠端端點，在保留 RDFLib 圖形操作介面的同時取得原生引擎效能；亦可在查詢中使用 `SERVICE` 關鍵字[^sparqlstore][^issue787]。
5. **自訂求值外掛**：透過 `CUSTOM_EVALS` 字典或 `rdf.plugins.sparqleval` 進入點掛載自訂代數求值邏輯，適合進階使用者針對特定查詢模式加速[^docs]。
6. **更新與序列化面**：RDFLib 近期已合併多項效能相關變更，例如 2026-12-25 合併的記憶體儲存全圖掃描最佳化（稱可減少 69% 至 96% 掃描時間）、2026-12-26 合併的 N-Triples/N-Quads 字面值跳脫序列化加速（44% 至 94%），以及 2026-12-09 合併的 Jelly-RDF/Jelly-SPARQL 二進位格式支援（SPARQL 結果讀取約 12 倍、寫入約 5 倍加速）[^recent]。這些改進尚未包含在 7.6.0 穩定版中，需留意後續版本[^recent]。

## 近期發展與展望

- **查詢規劃器改善仍待推進**：Issue #2256「Introduce a Query Optimizer concept」於 2023-03-10 開啟，主張在代數執行前提供查詢改寫外掛管線，目前仍為開啟狀態，雖有分支但尚無合併的拉取請求[^recent]。
- **儲存端屬性路徑求值**：PR #3450（2026-06-18 開啟）提議讓 Store 原生求值屬性路徑，以減少 `SPARQLStore` 的多次 HTTP 請求與 Python 與 Rust 邊界往返[^recent]。
- **v8 發展路線**：Issue #3302（2025-11-04 開啟）為 v8 破壞性變更追蹤清單，包含移除舊 API、預設改用 longturtle 格式、移除 pyparsing v2 支援與改用 uv 建置等；預定需求 Python 3.11 以上，但未見針對 SPARQL 引擎效能的破壞性重寫計畫[^recent]。
- **未採用原生擴充**：Issue #1250（2021 年）曾以 Cython 測試，僅獲得 14% 至 26% 加速，相關討論關閉且未導入；官方目前策略仍是純 Python 最佳化，並改善 Store 介面以讓第三方原生後端（如 oxrdflib、RDF4J、GraphDB）承擔重度運算[^recent]。

## 結論

綜合官方說明、維護者意見與外部基準測試，RDFLib 的 SPARQL 效能定位如下：

- **適合**：中小型資料集（約數十萬至數百萬三元組）、原型開發、教學、測試與簡單的 RDF 資料操弄腳本；此情境下可接受的速度與純 Python 的安裝便利性具吸引力。
- **不適合**：千萬三元組以上的大型資料集、高吞吐的生產查詢服務，以及聯結密集或需要複雜查詢規劃的 SPARQL 工作負載；此情境下應改用 Oxigraph、Apache Jena（TDB2/Fuseki）等原生引擎，或自 RDFLib 透過 Store 外掛將查詢委派給它們。

換言之，RDFLib 的 SPARQL 實作正確性與功能覆蓋度足以應付一般用途，但效能並非其強項；若應用場景重視查詢速度，應將 RDFLib 視為高階操作介面，而非實際負責執行 SPARQL 引擎的元件。

## 參考文獻

[^repo]: RDFLib Team. (n.d.). *rdflib* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib
[^pypi]: RDFLib Team. (2026). *rdflib* (Version 7.6.0) [Computer software]. PyPI. https://pypi.org/project/rdflib/
[^arch]: RDFLib Team. (2026). *rdflib.plugins.sparql* [Documentation]. RDFLib Documentation. https://rdflib.readthedocs.io/en/stable/apidocs/rdflib.plugins.sparql/
[^docs]: RDFLib Team. (2026). *SPARQL querying* [Documentation]. RDFLib Documentation. https://rdflib.readthedocs.io/en/stable/intro_to_sparql/
[^prepare]: RDFLib Team. (2026). *rdflib.plugins.sparql — prepareQuery* [Documentation]. RDFLib Documentation. https://rdflib.readthedocs.io/en/stable/apidocs/rdflib.plugins.sparql/
[^sparqlstore]: RDFLib Team. (2026). *rdflib.plugins.stores.sparqlstore* [Documentation]. RDFLib Documentation. https://rdflib.readthedocs.io/en/stable/apidocs/rdflib.plugins.stores.sparqlstore/
[^mailing]: Car, N., Turner, W., Pelakh, B., Hees, J., & Grimnes, G. A. (2020, October–November). *Slowness of executing a SPARQL query against an RDFLib Graph* [Online forum thread]. rdflib-dev Google Group. https://groups.google.com/g/rdflib-dev/c/0rZsfJRQ9KM
[^issue618]: drewp. (2016-04-12). *First sparql parse is very slow* [Issue #618]. GitHub. https://github.com/RDFLib/rdflib/issues/618
[^issue787]: ReshmaDangol. (2017-11-02). *Performance of graph.query over large local triple store* [Issue #787]. GitHub. https://github.com/RDFLib/rdflib/issues/787
[^compliance]: Inference Systems. (2026). *RDFLib vs Apache Jena* [Comparison guide]. https://inferensys.com/differences/ai-ready-website-architectures-and-geo-strategy/knowledge-graph-apis/rdflib-vs-apache-jena
[^trainmarks]: DataTreehouse. (2026-11-09). *Trainmarks: RDF framework benchmark* [Benchmark report]. GitHub Pages. https://datatreehouse.github.io/trainmarks/
[^oxrdflib]: Oxigraph contributors. (2025). *oxrdflib* (Version 0.5.0) [Computer software]. GitHub. https://github.com/oxigraph/oxrdflib
[^recent]: RDFLib Team. (2026). *RDFLib issue/PR tracker: performance, query optimizer and v8 planning* [Online repository discussions]. GitHub. Retrieved 2026-12-25, from https://github.com/RDFLib/rdflib/issues
