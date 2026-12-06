# 不自行維護知識圖譜、而是整合 SPARQL 的開源資料治理／中介層方案調查

## 摘要

本報告調查「是否存在自由／開源軟體（FOSS）的資料治理（data governance）或中介層（meta layer）方案，其設計是**整合既有的 SPARQL 端點**，而非自行維護一套知識圖譜（knowledge graph, KG）或三元組儲存（triplestore）」。

核心結論如下：

- **存在，但屬小眾生態**。最貼近需求的是 **HERITRACE**——一個以 SHACL 驅動、直接掛載於既有 SPARQL 三元組儲存之上、不需資料搬遷的 RDF 策展／治理層[^heritrace-paper]。
- **多數通用型資料治理平台（DataHub、Apache Atlas、Amundsen、OpenMetadata）皆自行維護中介資料圖**，並不以 SPARQL 為操作後端，因此**不符合**上述判準[^datahub][^atlas][^amundsen]。
- **真正「不自建 KG」的技術，主要落在三類**：(1) 聯邦查詢引擎（Comunica、Jena ARQ、Apache Jena Fuseki）[^comunica][^jena]；(2) 虛擬知識圖譜／SPARQL-to-SQL 層（Ontop、D2RQ、Teiid）[^ontop][^d2rq][^teiid]；(3) 驗證層（pySHACL 的遠端 SPARQL 模式、shex.js 的 SPARQL neighborhood）[^pyshacl][^shexjs]。
- 若需求是「治理」而非單純查詢，目前**沒有成熟、高星等的現成 FOSS 產品**；HERITRACE 是最接近者，但 GitHub 星數僅約 11 顆，屬新興、小規模專案[^heritrace-gh]。

---

## 一、問題定義與判準

要回答本報告的核心問題，必須先拆解兩個概念。

### 1.1 什麼是「中介層／資料治理層」

資料治理層通常負責：資料模型定義（schema）、驗證（validation）、變更追蹤與來源溯洄（provenance）、存取控制（access control）、以及供使用者檢視與編輯資料的介面。傳統上這類平台（如資料目錄 data catalog）會**自行建立並維護一份中介資料圖（metadata graph）**，把各來源的詮釋資料集中存放。

### 1.2 關鍵判準

本報告所要找的是一種**相反**的架構：治理層**不自己擁有知識圖譜**，而是把既有的 SPARQL 端點當作資料後端，直接對其發出 SPARQL 查詢與更新。可用下圖區分兩者：

```mermaid
flowchart LR
    subgraph A["傳統資料治理平台（有自建 KG）"]
        C1["Catalog / Governance UI"] --> M1[("自建 Metadata Graph<br/>Neo4j / JanusGraph / 自製 store")]
        M1 -.抓取.-> S1[("外部資料來源")]
    end
    subgraph B["所要的架構（無自建 KG，整合 SPARQL）"]
        C2["Governance / Meta Layer"] -->|SPARQL 查詢/更新| S2[("既有 SPARQL 端點<br/>Virtuoso / Blazegraph / QLever / Wikidata ...")]
    end
```

只有 **B 類**架構才符合「整合 SPARQL、不自建知識圖譜」的定義。以下各節以此判準逐一檢視 FOSS 方案。

---

## 二、最貼近需求的方案：治理／策展層

### 2.1 HERITRACE（最符合判準）

HERITRACE 是一個開源的網頁版語意資料編輯器，隸屬 OpenCitations 生態系[^heritrace-gh]。其 arXiv/ISWC 2026 論文摘要明確寫道：

> "HERITRACE is an open-source web application that enables users without Semantic Web expertise to curate RDF data through form-based interfaces with automatic provenance documentation and change tracking in RDF. It uses SHACL for data model definition and form generation, **connects to existing SPARQL-accessible stores without data migration**, and records every modification as a provenance snapshot that can be browsed and restored."[^heritrace-paper]

關鍵特性與判準的對應：

| 面向 | HERITRACE 的做法 | 是否符合「不自建 KG」 |
|---|---|---|
| 資料儲存 | 透過 `DATASET_DB_URL` 連到**既有** SPARQL 三元組儲存，官方強調 "no data transformation needed"[^heritrace-site] | ✅ 不自建主要 KG |
| 資料模型 | 以 SHACL shapes 定義類別與屬性，並驅動表單生成與即時驗證[^heritrace-gh] | ✅ |
| 來源溯洄 | 每次修改記為 provenance snapshot；使用**獨立**的 `PROVENANCE_DB_URL` 儲存 provenance（以 RDF 記錄）[^heritrace-paper] | ⚠️ 僅 provenance 需一份額外 store |
| 存取控制 | demo 模式免認證；正式環境建議 **ORCID** OAuth 認證[^heritrace-site] | — |
| 支援的三元組儲存 | 文件以 **Virtuoso** 為預設；因走 SPARQL 端點，理論上可接任何 SPARQL 相容儲存（論文中提及測試過 Virtuoso、Blazegraph、QLever）[^heritrace-paper] | ✅ |
| 授權 | ISC license（寬鬆）[^heritrace-gh] | — |
| 星數 | 約 11 顆，屬新興小專案[^heritrace-gh] | — |

值得注意的是，HERITRACE **幾乎完全符合判準**：它是一個掛在既有 SPARQL 儲存上的治理／策展外殼。唯一需要留意的，是它另外需要一個「provenance 專用」三元組儲存來記錄變更歷史；但這並非「自建知識圖譜」，而是治理層自身的稽核紀錄，主體資料仍留在外部端點。

論文亦指出 HERITRACE 已被用於生產環境（ParaText 專案），並計畫成為 OpenCitations 的編輯介面，以及 GRAPHIA（Horizon Europe 計畫）中社會科學與人文引用索引的策展層[^heritrace-paper]。

### 2.2 RAMOSE（OpenCitations）

RAMOSE 是「在 SPARQL 端點之上建立 REST API」的應用，同樣出自 OpenCitations[^ramose]。它把既有 SPARQL 端點的內容包裝成受控的 REST 介面，可視為一種輕治理層，但不具備表單編輯、變更追蹤或 provenance 功能，功能範圍比 HERITRACE 窄。

### 2.3 OpenMetadata Standards（部分相關）

OpenMetadata 主平台是一套大型資料治理平台（Apache 2.0），其週邊的 **OpenMetadataStandards** 儲存庫提供 OWL 本體、SHACL 驗證形狀與 PROV-O 血緣定義，可與語意網互通[^openmetadata-std]。但它**並不查詢外部 SPARQL 端點**，本體定義主要在 schema 標準層次、實際治理操作仍走自家 API，因此**不完全符合**判準。

---

## 三、聯邦查詢與虛擬化層（不自建 KG 的技術核心）

這一類工具本身不儲存知識圖譜，而是把查詢「轉送」或「改寫」到外部來源，是實現此類架構最成熟的技術基礎。

### 3.1 Comunica

Comunica 是 JavaScript 生態的模組化 SPARQL 聯邦查詢引擎，能同時查詢多個異質來源：SPARQL 端點、本機 RDF 檔（Turtle、N-Triples、HDT）、記憶體內 store，以及 Triple Pattern Fragments（TPF）伺服器，並支援 Solid 與 GraphQL[^comunica]。它**本身不儲存任何資料**，是純粹的查詢／聯邦層，星數約 630，MIT 授權[^comunica]。

### 3.2 Apache Jena（ARQ / Fuseki）

Apache Jena 的 ARQ 引擎支援 SPARQL 1.1 Federated Query（`SERVICE` 關鍵字），可跨多個遠端 SPARQL 端點查詢；Fuseki 則可作為聯邦端點。Jena 亦內含 `jena-shacl`（SHACL 驗證）與 `jena-shex`（ShEx 驗證）模組。它是 Java 生態中建構聯邦 SPARQL 應用最完整、最成熟的框架，星數約 1,500，Apache 2.0[^jena]。雖然 Jena 也可作為三元組儲存（TDB），但其聯邦查詢與 SHACL 模組使其可作為「不自建 KG」的查詢／驗證層。

### 3.3 Ontop（虛擬知識圖譜）

Ontop 是 Apache 2.0 的 **Virtual Knowledge Graph（VKG）**系統：它把關聯式資料庫以 **R2RML 映射**虛擬化成 RDF 知識圖譜，把 SPARQL 查詢**改寫為 SQL**在來源資料庫執行，資料不需搬遷[^ontop]。它可與資料虛擬化工具（Teiid、Dremio、Denodo）聯邦，也被整合進 GraphDB 做關聯式虛擬化。星數約 1,100[^ontop]。它與判準的關係是：**治理層可透過 Ontop 取得一個虛擬 SPARQL 端點**，而無需真正落地一份三元組。

### 3.4 D2RQ

D2RQ 是 Apache 2.0 的 **SPARQL-to-SQL 改寫器**，其 D2R Server 可透過 SPARQL Protocol、Linked Data、HTML 曝露關聯式資料庫[^d2rq]。星數約 324，但**自 2021 年起已封存（archived）**，屬停止維護狀態[^d2rq]。

### 3.5 Teiid

Teiid 是 Apache 2.0 的資料虛擬化系統，可整合多個異質資料源；與 Ontop 搭配時，Ontop 將 SPARQL 轉譯為 SQL 並在 Teiid 虛擬資料庫上執行[^teiid][^ontop-federation]。星數約 321。它本身是虛擬化層，而非知識圖譜。

### 3.6 SPARQL Anything

SPARQL Anything 以 Apache 2.0 授權，星數約 312，透過 `x-sparql-anything:` 自訂 URI scheme 在 SPARQL `SERVICE` 子句中，於查詢時即時把非 RDF 資料（CSV、JSON、XML、Excel、HTML、Parquet 等）三角化（triplify）成 RDF[^sparql-anything]。它不落地儲存，屬於 Façade-X 風格的虛擬 RDF 層。

### 3.7 SPARQL-Generate

SPARQL-Generate（Apache 2.0，約 72 星）在 SPARQL 1.1 上擴充 `GENERATE` 產生器，能讀取非 RDF 來源並輸出 RDF，也能以標準 `SERVICE` 查詢外部 SPARQL 端點，屬查詢時生成層，不自建 KG[^sparql-generate]。

---

## 四、驗證層（把治理約束施加在遠端端點上）

治理的核心之一是驗證。以下工具可在**不搬資料**的前提下對遠端 RDF 施加約束。

### 4.1 pySHACL（遠端 SPARQL 模式）

pySHACL（Apache 2.0，約 382 星）內建 **SPARQL Remote Graph Mode**，可直接對**遠端 SPARQL 端點**上的資料圖進行 SHACL 驗證，並以唯讀模式操作遠端端點；此模式下會停用 RDFS/OWL 推論、SHACL Rules、SHACL-JS，因為遠端圖不可被修改。它另提供 OpenAPI 3.0 相容的 HTTP REST 驗證服務[^pyshacl]。

### 4.2 shex.js（ShEx）

shex.js（MIT，約 62 星）是 Shape Expressions 驗證器，其中 `@shexjs/neighborhood-sparql` 套件會**查詢 SPARQL 端點**以取得節點鄰域供驗證，另有 Wikibase 版鄰域套件[^shexjs]。它屬驗證層，不儲存 KG。

### 4.3 其他 SHACL 工具

- **SHACL Play**（sparna-git，約 58 星，Java）：SHACL 驗證 UI、文件與 UML 產生器，但主要操作**上傳的 RDF 檔**，非直接對遠端端點治理[^shaclplay]。
- **SHACL Playground**（zazuko，約 35 星，JS）：純前端 SHACL 驗證[^shaclplayground]。
- **Astrea**（oeg-upm，約 20 星，Java）：用 SPARQL 查詢從 OWL 本體**產生** SHACL shapes，屬形狀產生器[^astrea]。

這些工具可作為此類架構中的「驗證元件」，但本身並非完整的治理層。

---

## 五、中介資料／服務轉接層

### 5.1 Linked Data Fragments（TPF）Server

TPF Server（MIT，約 181 星）以 HTTP API 提供 triple pattern 查詢，後端可接 SPARQL 端點（作為代理／資料源）、HDT 檔或 RDF 檔。伺服器本身**不儲存知識圖譜**，只是把 SPARQL 查詢分解為 triple pattern 請求的薄代理層[^tpf]。

### 5.2 LinkedWiki（MediaWiki 擴充）

LinkedWiki 是 MediaWiki 的解析器擴充（CC-BY-SA 4.0，約 5 星），讓 wiki 頁面可內嵌 SPARQL 查詢並以表格／圖表呈現，查詢**外部** SPARQL 端點（可指向 Wikidata、DBpedia 等）。它另有可選的 SaveRDF 特殊頁面，能把頁面 RDF 寫入可設定的 RDF 資料庫，但核心仍是端點查詢＋渲染[^linkedwiki]。

### 5.3 Owlery

Owlery（VirtualFlyBrain，MIT，0 星）以 REST 服務封裝 OWL reasoner，可作為 SPARQL 聯邦查詢中的 `SERVICE`，扮演「可 SPARQL 存取的 OWL 推論層」，但無治理功能、且為實驗性專案[^owlery]。

---

## 六、不符合判準的常見方案（釐清邊界）

下列知名 FOSS 方案雖然常被歸類為「資料治理／目錄」，但**皆自建中介資料圖**，不以 SPARQL 為操作後端，故不符合判準：

| 方案 | 星數 | 授權 | 後端儲存 | 為何不符 |
|---|---|---|---|---|
| DataHub | 約 13,100 | Apache 2.0 | 自家 metadata graph（Neo4j/Elasticsearch 架構） | 走 GraphQL/REST，不原生對外部 SPARQL 端點發查詢[^datahub] |
| Apache Atlas | 約 2,200 | Apache 2.0 | JanusGraph（TinkerPop） | 自建型別系統與 metadata graph[^atlas] |
| Amundsen | 約 4,800 | Apache 2.0 | Neo4j 或 Apache Atlas | 2026-09 已封存；不發 SPARQL[^amundsen] |
| OpenMetadata | 約 5,800+ | Apache 2.0 | 自家 metadata store | 治理走自家 API；RDF 僅在標準層[^openmetadata-std] |

此外，純 SPARQL 資料庫（QLever 約 957 星、Blazegraph 約 987 星、Virtuoso 約 981 星）**自身即為知識圖譜儲存**，雖支援 `SERVICE` 聯邦，但其定位是「被查詢的目標」而非「治理層」，同樣不符判準[^qlever][^blazegraph][^virtuoso]。

---

## 七、整體比較與建議

### 7.1 總覽比較表

| 方案 | 類型 | 星數 | 授權 | 是否自建 KG | 與 SPARQL 的關係 |
|---|---|---|---|---|---|
| **HERITRACE** | 治理／策展層 | ~11 | ISC | ❌（僅另存 provenance） | 直接連既有 SPARQL 端點[^heritrace-paper] |
| RAMOSE | REST 封裝層 | ~33 | ISC | ❌ | SPARQL 端點 → REST API[^ramose] |
| Comunica | 聯邦查詢引擎 | ~630 | MIT | ❌ | 同時查多個 SPARQL 端點／TPF／檔[^comunica] |
| Apache Jena (ARQ) | 聯邦查詢＋驗證 | ~1,500 | Apache 2.0 | 可選 | `SERVICE` 聯邦、SHACL/ShEx[^jena] |
| Ontop | 虛擬知識圖譜 | ~1,100 | Apache 2.0 | ❌ | SPARQL→SQL，提供虛擬端點[^ontop] |
| D2RQ | SPARQL→SQL | ~324（已封存） | Apache 2.0 | ❌ | 改寫 SPARQL 至 RDB[^d2rq] |
| Teiid | 資料虛擬化 | ~321 | Apache 2.0 | ❌ | 搭配 Ontop 提供 SPARQL[^teiid] |
| SPARQL Anything | 查詢時三角化 | ~312 | Apache 2.0 | ❌ | `SERVICE` 即時 triplify[^sparql-anything] |
| SPARQL-Generate | 查詢時生成 | ~72 | Apache 2.0 | ❌ | `GENERATE`＋`SERVICE`[^sparql-generate] |
| pySHACL | 驗證層 | ~382 | Apache 2.0 | ❌ | 遠端 SPARQL 唯讀驗證[^pyshacl] |
| shex.js | 驗證層 | ~62 | MIT | ❌ | 查端點取鄰域驗證[^shexjs] |
| TPF Server | 代理／分片層 | ~181 | MIT | ❌ | triple pattern 後端可為 SPARQL[^tpf] |
| LinkedWiki | Wiki 查詢渲染 | ~5 | CC-BY-SA 4.0 | ❌ | 查外部 SPARQL 端點[^linkedwiki] |
| DataHub | 資料治理平台 | ~13,100 | Apache 2.0 | ✅ | 不發 SPARQL[^datahub] |
| Apache Atlas | 資料治理平台 | ~2,200 | Apache 2.0 | ✅ | 不發 SPARQL[^atlas] |
| OpenMetadata | 資料治理平台 | ~5,800+ | Apache 2.0 | ✅ | RDF 僅標準層[^openmetadata-std] |

### 7.2 建議架構組合

若要「不自建知識圖譜、純整合 SPARQL」地做資料治理，較務實的組合是：

```mermaid
flowchart TB
    U["治理 / 策展使用者"] --> H["HERITRACE<br/>（SHACL 表單 + provenance + ORCID）"]
    H -->|SPARQL 讀寫| DS[("既有 Dataset SPARQL 端點")]
    H -->|SPARQL 寫入 provenance| PV[("Provenance 端點")]
    V["pySHACL / Jena SHACL<br/>（遠端驗證）"] -.讀取.-> DS
    Q["Comunica / Jena ARQ<br/>（聯邦查詢）"] -.查詢.-> DS
    Q -.查詢.-> OTHER[("其他 SPARQL 端點 / TPF")]
    VIRT["Ontop（虛擬 KG）<br/>SPARQL→SQL"] -.虛擬端點.-> RDB[("關聯式資料庫")]
    H -.可選接入.-> VIRT
```

- **治理／策展主體**：HERITRACE（目前唯一貼合判準的現成 FOSS）。
- **驗證**：pySHACL 遠端模式或 Jena SHACL。
- **跨源查詢**：Comunica 或 Jena ARQ 聯邦。
- **涵蓋關聯式資料**：Ontop 提供虛擬 SPARQL 端點，無需另存三元組。

---

## 八、批判性反思（來源評估）

1. **HERITRACE 的星數極低（約 11）**[^heritrace-gh]，這點必須誠實呈現。依本專案規範，低星專案需特別說明：本報告所探討的方向屬相當利基（niche）的方向——「不自建 KG 的 SPARQL 治理層」本來就少有專案涉足，因此低星不代表品質差。HERITRACE 有同儕審查論文（ISWC 2026）、Zenodo 與 Software Heritage 封存、以及生產部署案例，學術嚴謹度仍具一定可信度[^heritrace-paper]。
2. **論文時序需留意**：主要論文為 2026 年（arXiv:2605.01941），屬非常新的研究，長期維護與生態成熟度尚待觀察[^heritrace-paper]。
3. **「資料治理」一詞的歧義**：業界所稱的「資料治理平台」（DataHub 等）與學術／語意網所稱的「RDF 策展／治理層」（HERITRACE）是**不同層次**的東西。前者管理企業資料資產的中介資料，後者管理 RDF 資料集的模型與變更。本報告若指前者，則**目前幾乎沒有以 SPARQL 為後端的 FOSS 產品**；若指後者，則 HERITRACE 是最佳答案。
4. **Ontop／D2RQ 的定位**：它們解決的是「關聯式資料如何以 SPARQL 呈現」的虛擬化問題，嚴格說不是「治理」，但可作為治理層取得虛擬端點的基礎設施。此區分應避免混淆[^ontop][^d2rq]。
5. **部分數據為動態**：GitHub 星數為報告撰寫時（2026-12-06）之近似值，會隨時間變動；引用時應視為快照。

---

## 九、結論

- **有，但很稀少且集中**。真正「設計來整合既有 SPARQL 端點、不自建知識圖譜」的 FOSS 治理／中介層方案，代表作為 **HERITRACE**（ISC，約 11 星），另有 **RAMOSE** 等輔助層。
- **成熟的「不自建 KG」技術主要在查詢與驗證層**：Comunica、Apache Jena、Ontop、pySHACL、shex.js、TPF Server 等，可作為治理層的技術積木，但它們本身不是完整的資料治理平台。
- **通用資料治理平台（DataHub、Atlas、Amundsen、OpenMetadata）皆自建 metadata graph**，不發 SPARQL，故不符合判準。
- 實務上，若要在不落地知識圖譜的前提下做治理，**HERITRACE（策展）＋ pySHACL（驗證）＋ Comunica/Jena（聯邦）＋ Ontop（關聯式虛擬化）** 是最接近此一需求的組合。

---

## 參考文獻

[^heritrace-paper]: Massari, A., & Peroni, S. (2026). HERITRACE: A domain-agnostic framework for SHACL-driven RDF curation with provenance and change tracking. arXiv. Retrieved 2026-12-06, from https://arxiv.org/abs/2605.01941

[^heritrace-gh]: OpenCitations. (n.d.). HERITRACE: An RDF data editor with integrated provenance and change tracking [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/opencitations/heritrace

[^heritrace-site]: OpenCitations. (n.d.). HERITRACE documentation. Retrieved 2026-12-06, from https://opencitations.github.io/heritrace/

[^ramose]: OpenCitations. (n.d.). RAMOSE: REST APIs on top of SPARQL endpoints [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/opencitations/ramose

[^comunica]: Comunica Association. (n.d.). Comunica: A knowledge graph querying framework for JavaScript [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/comunica/comunica

[^jena]: Apache Software Foundation. (n.d.). Apache Jena [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/apache/jena

[^ontop]: Ontop. (n.d.). Ontop: Virtual Knowledge Graph system [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/ontop/ontop

[^ontop-federation]: Ontop. (n.d.). Federation with Teiid. Ontop VKG Tutorial. Retrieved 2026-12-06, from https://ontop-vkg.org/tutorial/federation/teiid/

[^d2rq]: D2RQ. (n.d.). D2RQ: Accessing relational databases as virtual RDF graphs [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/d2rq/d2rq

[^teiid]: Teiid. (n.d.). Teiid: Data virtualization system [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/teiid/teiid

[^sparql-anything]: SPARQL Anything. (n.d.). SPARQL Anything [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/SPARQL-Anything/sparql.anything

[^sparql-generate]: SPARQL-Generate. (n.d.). SPARQL-Generate [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/sparql-generate/sparql-generate

[^pyshacl]: RDFLib. (n.d.). pySHACL: A Python validator for SHACL [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/RDFLib/pySHACL

[^shexjs]: ShEx.js. (n.d.). Shape Expressions for JavaScript [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/shexjs/shex.js

[^shaclplay]: Sparna. (n.d.). SHACL Play [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/sparna-git/shacl-play

[^shaclplayground]: Zazuko. (n.d.). SHACL Playground [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/zazuko/shacl-playground

[^astrea]: Ontology Engineering Group (OEG-UPM). (n.d.). Astrea: Automatic generation of SHACL shapes from ontologies [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/oeg-upm/astrea

[^tpf]: Linked Data Fragments. (n.d.). Server.js: Linked Data Fragments server [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/LinkedDataFragments/Server.js

[^linkedwiki]: Wikimedia. (n.d.). LinkedWiki MediaWiki extension [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/wikimedia/mediawiki-extensions-LinkedWiki

[^owlery]: VirtualFlyBrain. (n.d.). Owlery [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/VirtualFlyBrain/owlery

[^openmetadata-std]: OpenMetadata. (n.d.). OpenMetadataStandards [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/open-metadata/OpenMetadataStandards

[^datahub]: DataHub Project. (n.d.). DataHub: A metadata platform for the modern data stack [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/datahub-project/datahub

[^atlas]: Apache Software Foundation. (n.d.). Apache Atlas [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/apache/atlas

[^amundsen]: Amundsen. (n.d.). Amundsen: Data discovery and metadata engine [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/amundsen-io/amundsen

[^qlever]: AD-Freiburg. (n.d.). QLever: A SPARQL engine [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/ad-freiburg/qlever

[^blazegraph]: Blazegraph. (n.d.). Blazegraph database [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/blazegraph/database

[^virtuoso]: OpenLink Software. (n.d.). Virtuoso Open-Source [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/openlink/virtuoso-opensource
