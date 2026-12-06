# 以 SPARQL 為檢索後端、不自建知識圖譜的開源 RAG 方案調查

> 檢索日期：2026-12-06（所有星數、授權與最後推送時間皆為該日自 GitHub 取得之快照）

## 一、研究問題

本研究要回答的問題是：

> 是否存在自由／開源軟體（FOSS）的 RAG（Retrieval-Augmented Generation，檢索增強生成）方案，其設計是**直接整合既有的 SPARQL 端點**（SPARQL endpoint，即以 RDF 三元組為基礎的知識圖譜查詢服務），而**不是**自己維護一套知識圖譜（knowledge graph）？

為使本報告能獨立閱讀，先定義關鍵詞：

- **RAG**：一種讓大型語言模型（LLM）在生成答案前，先從外部資料來源「檢索」相關內容，再將檢索結果放入提示（prompt）中一併生成的方法，用以降低模型幻覺並引入模型訓練資料以外的知識[^rag-def]。
- **SPARQL**：RDF 資料的標準查詢語言，語法類似 SQL，可對三元組（主詞—述詞—受詞）做選擇、聯合與路徑查詢[^sparql-spec]。
- **SPARQL 端點**：對外提供 SPARQL 查詢服務的伺服器，例如 Wikidata Query Service、DBpedia、UniProt、Ontotext GraphDB、Apache Jena Fuseki 等[^wikidata-qs]。
- **自建知識圖譜 vs. 整合既有端點**：本報告關心的差別在於，系統是否在本地建立並維護一份自己的圖譜資料（例如用 LLM 從文件抽取實體關係後存入 Neo4j 或向量庫），或者只是把既有的 SPARQL 端點當成「檢索後端」來查詢。

## 二、摘要結論

**存在，但生態系明顯分成三個層次，且規模都不大。**

1. **最貼近問題定義、也最成熟的方案**是 `sib-swiss/sparql-llm`（瑞士生物資訊研究所 SIB 開發）。它用 RAG 檢索「端點的中繼資料」（查詢範例與 VoID 結構描述），再讓 LLM 產生 SPARQL 去查既有的遠端端點，本身不維護知識圖譜[^sparqllm-repo]。它贏得 ESWC 2026 的 Text2SPARQL 挑戰賽第一名[^sparqllm-repo]。
2. **通用框架（LangChain / LlamaIndex）方面**：LangChain 曾提供可連接任意 SPARQL 端點的 `GraphSparqlQAChain` 與 `RdfGraph`，但承載它們的 `langchain-community` 套件已於 2026-06-19 封存（archived）[^lc-community]；LlamaIndex 則**沒有**內建可查詢外部 SPARQL 端點的圖譜儲存整合[^llamaindex]。因此「通用框架直接接既有端點」這條路目前處於半真空狀態。
3. **2026 年真正活躍的整合點轉向了 MCP（Model Context Protocol）伺服器**：多個開源專案把「對既有 SPARQL 端點執行查詢」包成 LLM 可呼叫的工具，例如 `togomcp`（23 星）、`mcp-rdf-explorer`（56 星）、`comunica-feature-mcp`（16 星）、`sparnatural-services`（2 星）等[^togomcp][^rdfexplorer][^comunica-mcp][^sparnatural]。

換句話說：**「不自建圖譜、改查既有 SPARQL 端點」的 FOSS 方案確實存在，但除 SIB 的 `sparql-llm` 外，多數專案星數偏低（< 60），且重心已從「RAG 框架」轉移到「MCP 工具」與「text-to-SPARQL 生成」**。

## 三、方案分類

下圖整理本次調查所見的方案類型與代表專案（節點文字為 GitHub 專案名）：

```mermaid
flowchart TD
    Q["不自建 KG<br/>查既有 SPARQL 端點"]
    Q --> A["A. 完整 RAG 問答系統<br/>（含檢索＋生成＋查詢）"]
    Q --> B["B. 通用 LLM 框架的 SPARQL 整合"]
    Q --> C["C. MCP 工具伺服器<br/>（把 SPARQL 查詢包成工具）"]
    Q --> D["D. 虛擬知識圖譜<br/>（SPARQL 轉譯為 SQL，非 LLM）"]

    A --> A1["sib-swiss/sparql-llm ★136"]
    A --> A2["SwissFederalArchives/sfa-chat-graph ★9"]
    A --> A3["sebastians1999/federated-sparql-rag-agent ★0"]
    A --> A4["alvaro-serero/wikipedia-kg-rag-pipeline ★0"]

    B --> B1["LangChain GraphSparqlQAChain<br/>（已封存）"]
    B --> B2["LangChain NeptuneRdfGraph<br/>→ langchain-aws（僅 Neptune）"]

    C --> C1["togomcp ★23"]
    C --> C2["mcp-rdf-explorer ★56"]
    C --> C3["comunica-feature-mcp ★16"]
    C --> C4["sparnatural-services ★2"]
    C --> C5["mcp-server-graphdb ★17（廠商專屬）"]
    C --> C6["mcp-jena ★8（廠商專屬）"]

    D --> D1["ontop/ontop ★1053"]
```

## 四、各方案細節

### 4.1 SIB `sparql-llm`：最貼近問題定義的方案

- **專案**：`sib-swiss/sparql-llm`，瑞士生物資訊研究所（SIB Swiss Institute of Bioinformatics）[^sparqllm-repo]。
- **授權**：MIT[^sparqllm-license]。
- **星數**：136（2026-12-06）；最後推送 2026-11-28，屬活躍維護[^sparqllm-api]。
- **是否自建知識圖譜**：**否**。它把既有的 SPARQL 端點當作資料來源，只在本地向量庫中索引端點的**中繼資料**（查詢範例與結構描述），真正的資料查詢即時送到遠端端點執行[^sparqllm-repo]。
- **運作方式**：以 RAG 為核心。載入器（`SparqlExamplesLoader`、`SparqlVoidShapesLoader`）抽取端點的 SPARQL 查詢範例與 VoID（Vocabulary of Interlinked Datasets）描述，經 FastEmbed 嵌入後存入 LanceDB 向量庫，採稠密向量加 BM25 的混合檢索；使用者提問時，系統檢索相關範例與類別結構描述，注入提示讓 LLM 產生候選 SPARQL；再用端點的 VoID 結構描述驗證產生的查詢（支援聯邦查詢與路徑樣式），驗證失敗時把問題回饋給 LLM 重試[^sparqllm-repo]。
- **支援端點**：預設索引 11 個生物資訊端點（UniProt、Bgee、OMA、HAMAP、SwissLipids、Rhea、Cellosaurus、OrthoDB、METRIN-KG、MetaNetX、SIBiLS），並可自行設定任意 SPARQL 端點[^sparqllm-repo]。
- **交付形式**：完整聊天網頁服務（expasy.org/chat）、MCP 伺服器（chat.expasy.org/mcp）、以及可安裝的 Python 套件 `sparql-llm`（PyPI）[^sparqllm-pypi]。
- **學術成果**：短篇論文發表於 ISWC 2024「Harmonising Generative AI and Semantic Web Technologies」特別議程[^sparqllm-iswc]；完整論文 "SPARQL-LLM: Real-Time SPARQL Query Generation from Natural Language Questions" 刊於 ACM Transactions on the Web（2026）[^sparqllm-acm]；另有 arXiv 預印本[^sparqllm-arxiv]。

```mermaid
flowchart LR
    U["使用者問題"] --> R["向量檢索<br/>（範例＋VoID 結構描述）"]
    R --> P["組合提示"]
    P --> L["LLM 產生候選 SPARQL"]
    L --> V{"以端點 VoID<br/>驗證查詢"}
    V -- "不通過" --> F["回饋錯誤並重試"]
    F --> L
    V -- "通過" --> E["送至既有 SPARQL 端點執行"]
    E --> Ans["生成自然語言答案"]
```

### 4.2 LangChain 的通用 SPARQL 整合（已封存）

- **元件**：`GraphSparqlQAChain`（自然語言問答鏈）搭配 `RdfGraph`（rdflib 包裝）。`RdfGraph` 可接受 `query_endpoint` 與 `update_endpoint` 參數，直接連到既有的 SPARQL 端點（Wikidata、DBpedia、GraphDB、Virtuoso 等），因此**符合「查既有端點、不自建圖譜」的定義**[^lc-rdfgraph]。
- **授權**：MIT；所在套件 `langchain-community`[^lc-community]。
- **狀態**：**已於 2026-06-19 封存（read-only）**，官方公告停止維護[^lc-community][^lc-sunset]。封存後**沒有**等價的獨立套件承接通用的 `RdfGraph`／`GraphSparqlQAChain`（並無 `langchain-sparql` 或 `langchain-rdf` 這類套件）[^lc-migrate]。
- **僅存的後繼者**：Amazon Neptune 專屬整合遷移到 `langchain-aws`，提供 `NeptuneRdfGraph` 與 `create_neptune_sparql_qa_chain()`，但**只支援 Neptune 的 SPARQL 端點**，不是通用解法[^lc-migrate]。
- **實務影響**：若要以 LangChain 接任意 SPARQL 端點，目前只能沿用已封存版本、複製其原始碼，或自行撰寫整合[^lc-migrate]。

### 4.3 LlamaIndex：無原生 SPARQL 支援

LlamaIndex 是活躍維護的開源框架（MIT，約 53.2k 星），但其圖譜儲存抽象（`PropertyGraphStore`）以 **Cypher／openCypher** 為預設查詢語言，內建的圖譜儲存整合為 Neo4j、NebulaGraph、FalkorDB、Memgraph、Neptune、TiDB 等，**沒有任何一個是以 SPARQL 查詢外部 RDF 端點的實作**；其 Neptune 整合亦以屬性圖（openCypher）為主[^llamaindex]。因此 LlamaIndex **不符合**本問題的定義。

### 4.4 MCP 工具伺服器（2026 年最活躍的一類）

這一類專案把「對既有 SPARQL 端點執行查詢」包裝成 MCP 工具，讓任何支援 MCP 的 LLM 代理（agent）呼叫。它們不建立自己的知識圖譜，而是即時查詢既有端點：

| 專案 | 授權 | 星數 | 最後推送 | 對象端點 |
|---|---|---|---|---|
| `dbcls/togomcp` | MIT | 23 | 2026-12-02 | RDF Portal 50+ 生命科學端點[^togomcp][^togomcp-api] |
| `emekaokoye/mcp-rdf-explorer` | MIT | 56 | 2026-10-30 | 任意端點或本地 RDF 檔[^rdfexplorer][^rdfexplorer-api] |
| `comunica/comunica-feature-mcp` | 自訂（NOASSERTION） | 16 | 2026-09-24 | 任意端點、Linked Data、HDT、Solid[^comunica-mcp][^comunica-api] |
| `sparna-git/sparnatural-services` | LGPL-3.0 | 2 | 2026-10-23 | 以 SHACL 結構描述驅動的任意端點[^sparnatural][^sparnatural-api] |
| `keonchennl/mcp-server-graphdb` | GPL-3.0 | 17 | 2026-04-02 | Ontotext GraphDB 專屬[^graphdb-mcp][^graphdb-api] |
| `ramuzes/mcp-jena` | MIT | 8 | （未取得） | Apache Jena Fuseki 專屬[^jena-mcp] |
| `noahgorstein/mcp-server-stardog` | MIT | 2 | （未取得） | Stardog 專屬[^stardog-mcp] |
| `ekzhu/mcp-server-sparql` | MIT | 13 | 2025-04-03 | 任意端點（極簡，單一工具）[^ekzhu-mcp][^ekzhu-api] |

其中 `togomcp` 有學術論文（Database 期刊，2026），並明確指出「結構描述上下文」是準確率的關鍵因素[^togomcp-paper]；`sparnatural-services` 的論文 "MCP-over-SPARQL: Giving AI the tools to query knowledge graphs" 以 SHACL 形狀為基礎，主張用結構描述把 LLM 接地（grounding）到真實知識圖譜[^sparnatural-paper]；`comunica-feature-mcp` 的 ESWC 2026 展示論文指出 LLM 對 DBpedia／Wikidata 表現良好，但對其他知識圖譜較吃力[^comunica-paper]。

### 4.5 小型完整 RAG 問答系統（多為學術／原型）

- **`SwissFederalArchives/sfa-chat-graph`**：瑞士聯邦檔案館的原型，C#/.NET 實作，以自然語言轉 SPARQL 並查詢**既有的**外部端點 `https://lindas.admin.ch/query`（Stardog 相容），不建立自己的知識圖譜[^sfa-chat][^sfa-api]。**未附授權檔**，星數 9，最後提交 2025-06-16[^sfa-api]。授權不明使它在實務採用上有風險。
- **`sebastians1999/federated-sparql-rag-agent`**：以 LangGraph 實作的 RAG 代理，查詢既有的生物醫學端點（UniProt、Rhea、SwissLipids），產生聯邦 SPARQL[^fed-agent][^fed-agent-api]。**未附授權**，星數 0，最後推送 2025-06-02[^fed-agent-api]。
- **`alvaro-serero/wikipedia-kg-rag-pipeline`**：學術專案（ESILV 課程），MIT 授權，星數 0；自建一份 Wikipedia 知識圖譜並對齊 Wikidata，同時以 SPARQL 查詢 Wikidata 公開端點，屬「混合」架構（既自建、也查外部）[^wiki-pipeline][^wiki-pipeline-api]。

### 4.6 相關但非 LLM 的方案：虛擬知識圖譜

- **`ontop/ontop`**：Apache-2.0，星數 1,053，最後推送 2026-11-10，是活躍專案[^ontop][^ontop-api]。它把 SPARQL 查詢即時轉譯為對關聯式資料庫的 SQL（OBDA／虛擬知識圖譜），本身**不使用 LLM**，但可作為上述 LLM 問答系統的 SPARQL 端點後端，讓 LLM 能透過 SPARQL 介面查詢關聯式資料[^ontop]。

### 4.7 對照：典型「自建知識圖譜」方案（反面案例）

為避免混淆，以下專案常與本主題一起被提及，但**不符合**定義，因為它們自己建立並維護知識圖譜：

| 專案 | 授權 | 星數 | 為何不符合 |
|---|---|---|---|
| `microsoft/graphrag` | MIT | 約 36.9k | 用 LLM 從文件抽取實體關係，自建圖譜與社群摘要，不查既有 SPARQL 端點[^msft-graphrag] |
| `awslabs/graphrag-toolkit`（BYOKG-RAG） | Apache-2.0 | 約 479 | 雖支援既有知識圖譜，但以 **Cypher**（Neptune 屬性圖）為主，非 SPARQL[^awslabs] |
| `LHRLAB/ChatKBQA` | MIT | 341 | 需自架本地 Virtuoso 載入 Freebase，屬自建／自管圖譜[^chatkbqa] |
| `neo4j/NaLLM` | Apache-2.0 | 約 1.4k | 使用 Neo4j 與 Cypher，非 SPARQL[^nallm] |

## 五、綜合對照表

| 方案 | 類別 | 授權 | 星數 | 自建 KG？ | 查既有 SPARQL 端點？ | 活躍度 |
|---|---|---|---|---|---|---|
| `sib-swiss/sparql-llm` | 完整 RAG 系統 | MIT | 136 | 否 | 是（任意端點） | 活躍（2026-11） |
| LangChain `GraphSparqlQAChain` | 框架整合 | MIT | — | 否 | 是（任意端點） | **已封存（2026-06）** |
| LangChain `NeptuneRdfGraph` | 框架整合 | MIT | — | 否 | 是（僅 Neptune） | 活躍（langchain-aws） |
| LlamaIndex | 框架 | MIT | 53.2k | 不適用 | **否（無原生支援）** | 活躍 |
| `dbcls/togomcp` | MCP 工具 | MIT | 23 | 否 | 是 | 活躍（2026-12） |
| `emekaokoye/mcp-rdf-explorer` | MCP 工具 | MIT | 56 | 否 | 是 | 活躍（2026-10） |
| `comunica/comunica-feature-mcp` | MCP 工具 | 自訂 | 16 | 否 | 是 | 活躍（2026-09） |
| `sparna-git/sparnatural-services` | MCP 工具 | LGPL-3.0 | 2 | 否 | 是 | 活躍（2026-10） |
| `SwissFederalArchives/sfa-chat-graph` | 完整 RAG 系統 | 未標示 | 9 | 否 | 是（lindas.admin.ch） | 停滯（2025-06） |
| `sebastians1999/federated-sparql-rag-agent` | 完整 RAG 系統 | 未標示 | 0 | 否 | 是 | 停滯（2025-06） |
| `ontop/ontop` | 虛擬 KG（非 LLM） | Apache-2.0 | 1,053 | 否 | 是（產生端點） | 活躍（2026-11） |

## 六、批判性反思

- **來源性質**：本報告多數資料來自各專案的 GitHub 儲存庫與 GitHub API，屬第一手但**由專案作者自我陳述**。星數與活躍度僅反映社群關注，不代表程式品質或生產可用性。
- **「RAG」一詞的鬆散使用**：部分專案（如 MCP 工具）嚴格說並非完整 RAG 管線，而是「檢索增強」中的檢索工具層；把它們歸入本問題是基於「它們讓 LLM 查既有端點、不自建圖譜」這一共同點。此歸類方式已在文中明確標示。
- **時效性**：本領域變動極快。LangChain 的通用 SPARQL 整合在 2026 年中被封存即為明證；`sparql-llm` 與多個 MCP 專案則在 2026 年下半年仍持續推送。讀者引用時應重新查核。
- **低星數專案的比例偏高**：除 `sparql-llm`（136 星）與非 LLM 的 `ontop`（1,053 星）外，其餘符合定義的方案星數多低於 60。這意味著**目前沒有主流、高採用的「接既有 SPARQL 端點」RAG 框架**，多數屬於利基（niche）或研究性質，除非研究主題本身就是此利基，採用前宜評估維護風險。
- **授權風險**：`sfa-chat-graph` 與 `federated-sparql-rag-agent` 未附授權檔，法律上預設為「保留所有權利」，不應逕行商用或再散布。`comunica-feature-mcp` 的授權被 GitHub 標為 NOASSERTION（自訂授權），需個別確認。
- **未經證實或無法確認者**：本次調查中，`Coypu`、以 `KG-RAG` 為名的獨立 GitHub 專案，以及 `QAnswer` 的完整開源伺服器端，均**未能找到可驗證的公開儲存庫**；`the-qa-company/qEndpoint` 雖為開源（GPL-3.0），但它本身是三元組儲存（即端點），而非「查既有端點」的 RAG。上述項目皆不予列為符合定義的方案。

## 七、結論與建議

1. **若需要一個現成、以 RAG 檢索端點中繼資料、且主動維護的 FOSS 方案**，`sib-swiss/sparql-llm`（MIT）是目前最貼近需求、且有同儕審查論文與挑戰賽成績背書的選擇[^sparqllm-repo][^sparqllm-acm]。
2. **若目標是讓 LLM 代理具備查詢既有端點的能力**，2026 年的主流做法是採用 MCP 工具伺服器（如 `togomcp`、`comunica-feature-mcp`、`mcp-rdf-explorer`），並以端點的結構描述（VoID／SHACL／MIE）作為接地依據[^togomcp-paper][^sparnatural-paper]。
3. **若原本打算用 LangChain 或 LlamaIndex**：LangChain 的通用 SPARQL 鏈已封存，LlamaIndex 從未原生支援 SPARQL，兩者都需要自行撰寫整合或改用上述專門方案[^lc-migrate][^llamaindex]。
4. **若資料其實存在關聯式資料庫**，可考慮以 `ontop` 之類的虛擬知識圖譜先把關聯式資料曝露為 SPARQL 端點，再交由上述任一方案查詢[^ontop]。

## 參考文獻

[^rag-def]: Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *Advances in Neural Information Processing Systems, 33*, 9459–9474. Retrieved 2026-12-06, from https://arxiv.org/abs/2005.11401

[^sparql-spec]: W3C. (2013, March 21). *SPARQL 1.1 Query Language*. Retrieved 2026-12-06, from https://www.w3.org/TR/sparql11-query/

[^wikidata-qs]: Wikimedia Foundation. (n.d.). *Wikidata Query Service*. Retrieved 2026-12-06, from https://query.wikidata.org/

[^sparqllm-repo]: SIB Swiss Institute of Bioinformatics. (n.d.). *sparql-llm* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/sib-swiss/sparql-llm

[^sparqllm-license]: SIB Swiss Institute of Bioinformatics. (2024). *LICENSE.txt* [MIT License]. GitHub. Retrieved 2026-12-06, from https://github.com/sib-swiss/sparql-llm/blob/main/LICENSE.txt

[^sparqllm-api]: GitHub REST API. (2026). *Repository: sib-swiss/sparql-llm* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/sib-swiss/sparql-llm

[^sparqllm-pypi]: Python Package Index. (n.d.). *sparql-llm*. Retrieved 2026-12-06, from https://pypi.org/project/sparql-llm/

[^sparqllm-iswc]: Emonet, V., et al. (2024). LLM-based SPARQL Query Generation from Natural Language over Federated Knowledge Graphs. In *Proceedings of the ISWC 2024 Special Session on Harmonising Generative AI and Semantic Web Technologies*, CEUR Workshop Proceedings, Vol-3953. Retrieved 2026-12-06, from https://ceur-ws.org/Vol-3953/355.pdf

[^sparqllm-acm]: Emonet, V., et al. (2026). SPARQL-LLM: Real-Time SPARQL Query Generation from Natural Language Questions. *ACM Transactions on the Web*. Retrieved 2026-12-06, from https://doi.org/10.1145/3847195

[^sparqllm-arxiv]: Emonet, V., et al. (2026). *SPARQL-LLM: Real-Time SPARQL Query Generation from Natural Language Questions* [Preprint]. arXiv. Retrieved 2026-12-06, from https://arxiv.org/abs/2512.14277

[^lc-rdfgraph]: LangChain. (n.d.). *rdf_graph.py* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/langchain-ai/langchain-community/blob/main/libs/community/langchain_community/graphs/rdf_graph.py

[^lc-community]: LangChain. (n.d.). *langchain-community* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/langchain-ai/langchain-community

[^lc-sunset]: LangChain. (2026, May 22). *langchain-community has been sunset* [Issue #674]. GitHub. Retrieved 2026-12-06, from https://github.com/langchain-ai/langchain-community/issues/674

[^lc-migrate]: LangChain. (n.d.). *langchain-aws* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/langchain-ai/langchain-aws

[^llamaindex]: LlamaIndex. (n.d.). *llama_index* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/run-llama/llama_index

[^togomcp]: Database Center for Life Science (DBCLS). (n.d.). *togomcp* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/dbcls/togomcp

[^togomcp-api]: GitHub REST API. (2026). *Repository: dbcls/togomcp* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/dbcls/togomcp

[^togomcp-paper]: DBCLS. (2026). TogoMCP: Natural Language Querying of Life-Science Knowledge Graphs via Schema-Guided LLMs and the Model Context Protocol. *Database*, 2026. Retrieved 2026-12-06, from https://doi.org/10.1093/database/baag042

[^rdfexplorer]: Okoye, E. (n.d.). *mcp-rdf-explorer* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/emekaokoye/mcp-rdf-explorer

[^rdfexplorer-api]: GitHub REST API. (2026). *Repository: emekaokoye/mcp-rdf-explorer* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/emekaokoye/mcp-rdf-explorer

[^comunica-mcp]: Comunica Association. (n.d.). *comunica-feature-mcp* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/comunica/comunica-feature-mcp

[^comunica-api]: GitHub REST API. (2026). *Repository: comunica/comunica-feature-mcp* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/comunica/comunica-feature-mcp

[^comunica-paper]: Comunica Association. (2026). *Comunica MCP SPARQL: Improving the Accuracy of AI Agents using SPARQL-based Access to Decentralized Knowledge Graphs* [ESWC 2026 Demo]. Retrieved 2026-12-06, from https://rubensworks.github.io/article-eswc2026-demo-comunica-mcp/

[^sparnatural]: Sparna. (n.d.). *sparnatural-services* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/sparna-git/sparnatural-services

[^sparnatural-api]: GitHub REST API. (2026). *Repository: sparna-git/sparnatural-services* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/sparna-git/sparnatural-services

[^sparnatural-paper]: Sparna. (2026). *MCP-over-SPARQL: Giving AI the tools to query knowledge graphs* [Paper presented at Semantics 2026]. Retrieved 2026-12-06, from https://sparna-git.github.io/sparna-semantics-2026/

[^graphdb-mcp]: Chen, K. (n.d.). *mcp-server-graphdb* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/keonchennl/mcp-server-graphdb

[^graphdb-api]: GitHub REST API. (2026). *Repository: keonchennl/mcp-server-graphdb* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/keonchennl/mcp-server-graphdb

[^jena-mcp]: Ramuz, E. (n.d.). *mcp-jena* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/ramuzes/mcp-jena

[^stardog-mcp]: Gorstein, N. (n.d.). *mcp-server-stardog* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/noahgorstein/mcp-server-stardog

[^ekzhu-mcp]: Zhu, E. (n.d.). *mcp-server-sparql* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/ekzhu/mcp-server-sparql

[^ekzhu-api]: GitHub REST API. (2026). *Repository: ekzhu/mcp-server-sparql* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/ekzhu/mcp-server-sparql

[^sfa-chat]: Swiss Federal Archives. (n.d.). *sfa-chat-graph* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/SwissFederalArchives/sfa-chat-graph

[^sfa-api]: GitHub REST API. (2026). *Repository: SwissFederalArchives/sfa-chat-graph* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/SwissFederalArchives/sfa-chat-graph

[^fed-agent]: Sebastian, S. (n.d.). *federated-sparql-rag-agent* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/sebastians1999/federated-sparql-rag-agent

[^fed-agent-api]: GitHub REST API. (2026). *Repository: sebastians1999/federated-sparql-rag-agent* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/sebastians1999/federated-sparql-rag-agent

[^wiki-pipeline]: Serero, A. (n.d.). *wikipedia-kg-rag-pipeline* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/alvaro-serero/wikipedia-kg-rag-pipeline

[^wiki-pipeline-api]: GitHub REST API. (2026). *Repository: alvaro-serero/wikipedia-kg-rag-pipeline* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/alvaro-serero/wikipedia-kg-rag-pipeline

[^ontop]: Ontop. (n.d.). *ontop* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/ontop/ontop

[^ontop-api]: GitHub REST API. (2026). *Repository: ontop/ontop* [Data file]. Retrieved 2026-12-06, from https://api.github.com/repos/ontop/ontop

[^msft-graphrag]: Microsoft. (n.d.). *graphrag* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/microsoft/graphrag

[^awslabs]: Amazon Web Services. (n.d.). *graphrag-toolkit* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/awslabs/graphrag-toolkit

[^chatkbqa]: LHRLAB. (n.d.). *ChatKBQA* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/LHRLAB/ChatKBQA

[^nallm]: Neo4j. (n.d.). *NaLLM* [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/neo4j/NaLLM
