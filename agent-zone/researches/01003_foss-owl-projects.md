# 與 OWL（Web Ontology Language）相關的自由開源軟體專案調查

## 摘要

OWL（Web Ontology Language，網路本體語言）是 W3C 制定的知識表示語言家族，用於撰寫具備形式化語意的本體（ontology）。OWL 建立在 RDF 之上，其語意基於描述邏輯（Description Logic），是可判定的第一階邏輯片段，屬於語意網（Semantic Web）技術堆疊的核心[^owl-wiki]。OWL 1 於 2004 年成為 W3C 建議書，OWL 2 於 2009 年成為 W3C 建議書，並新增 EL、QL、RL 三個可 tractable 的 profile[^owl-wiki]。

本報告整理與 OWL 相關的自由與開源軟體（FOSS）專案，依功能分為：推理器（reasoner）、本體編輯器、程式庫與 API、命令列與處理流程工具、本體對映與資料整合、視覺化工具、三元組儲存庫與本體倉儲，並在文末列表比較 GitHub star 數。資料蒐集日期為 2026-12-18。

## 背景：OWL 與 OWL 2 Profiles

OWL 2 規格文件包含 Overview、Primer、Structural Specification and Functional-Style Syntax、Profiles、Mapping to RDF Graphs、XML Serialization、Manchester Syntax 等[^owl-wiki]。其中 Profiles 文件定義了三個子語言[^owl-profiles]：

| Profile | 全稱 | 特性 |
|---|---|---|
| OWL 2 EL | EL（ℰℒ 描述邏輯） | 多項式時間推理，適合大量類別與屬性的本體 |
| OWL 2 QL | Query Language | 基於 DL-Lite，便於以關聯式資料庫技術查詢 |
| OWL 2 RL | Rule Language | 基於 DLP，可用規則引擎進行可擴展推理 |

OWL 常見的序列化格式包括 RDF/XML、Turtle、OWL/XML、Functional Syntax 與 Manchester Syntax[^owl-wiki]。

## 一、OWL 推理器（Reasoners）

推理器是本體工具鏈中技術門檻最高的環節，主要專案如下：

### OWL 2 DL 推理器

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| Pellet | https://github.com/stardog-union/pellet | Java | AGPL-3.0（另有商業授權） | 357 |
| Openllet | https://github.com/Galigator/openllet | Java | AGPL-3.0 | 139 |
| HermiT | https://github.com/phillord/hermit-reasoner | Java | LGPL-3.0 | 85 |
| Konclude | https://github.com/konclude/Konclude | C++ | LGPL-3.0 | 56 |
| rustdl | https://github.com/MaastrichtU-IDS/rustdl | Rust | Apache-2.0 OR MIT | 25 |
| JFact | https://github.com/owlcs/jfact | Java | LGPL | 23 |
| FaCT++ | https://github.com/ethz-asl/libfactplusplus | C++ | LGPL-3.0 | 13 |

- **Pellet**：完整的 OWL 2 DL 推理器，支援 OWL API 與 Jena，可做一致性檢查、分類、推論解釋與 SPARQL 查詢；其後續商用版本 Pellet 3.0 內嵌於 Stardog[^pellet]。
- **Openllet**：Pellet 的分支與現代化版本，支援 OWL API 5.x 與 Jena，提供 Protégé 外掛模組[^openllet]。
- **HermiT**：以 hypertableau 演算法實作完整 OWL 2 DL，支援 DL-safe SWRL 規則，提供 OWL API `OWLReasoner` 介面與 Protégé 外掛，由牛津大學開發[^hermit]。
- **Konclude**：以 C++（Qt）實作的並行 tableau 推理器，支援 SROIQV(D)（SROIQ 加上 nominal schemas），提供 OWLlink、SPARQL HTTP 伺服器與實驗性 JNI 橋接[^konclude]。
- **rustdl**：Rust 實作的 OWL 2 DL（SROIQ）推理器，混合 consequence-based saturation 與 tableau/hypertableau，提供證明樹、解釋、修復（repair）報告、Python 綁定與 Protégé 外掛（需 Protégé 5.6.x）[^rustdl]。
- **JFact**：FaCT++ 的 Java 移植版，實作 OWL API 介面，可作為 Protégé 外掛[^jfact]。
- **FaCT++**：C++ 的 tableau 推理器，支援 OWL DL 與部分 OWL 2 DL；GitHub 上的 ethz-asl 鏡像已封存，活躍開發移至 BitBucket[^factpp]。

### OWL 2 EL 推理器

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| ELK | https://github.com/liveontologies/elk-reasoner | Java | Apache-2.0 | 130 |
| Whelk | https://github.com/INCATools/whelk | Scala | BSD-3-Clause | 49 |
| Whelk-rs | https://github.com/INCATools/whelk-rs | Rust | MIT | 23 |

- **ELK**：OWL 2 EL 推理器，採多項式時間 consequence-based 程序，具備並行計算、遞增推理（incremental reasoning）與證明解釋，提供 CLI、OWL API 程式庫與 Protégé 外掛[^elk]。
- **Whelk（Scala）**：ELK 演算法的函式式不可變實作，並提供部分 OWL RL 與 SWRL 支援[^whelk]。
- **Whelk-rs**：Whelk 的實驗性 Rust 移植版，提供分類與 subsumpution 的 CLI[^whelk-rs]。

### OWL 2 RL 推理器

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| Reasonable | https://github.com/gtfierro/reasonable | Rust（含 Python 綁定） | BSD-3-Clause | 143 |
| SWRLAPI Drools Engine | https://github.com/protegeproject/swrlapi-drools-engine | Java | BSD-2-Clause | 30 |

- **Reasonable**：基於 DataFrog（Datalog 引擎）的 OWL 2 RL 推理器，具備遞增推理與違規診斷，提供 Python 綁定（`pip install reasonable`）[^reasonable]。
- **SWRLAPI Drools Engine**：以 Drools 實作 OWL 2 RL 推理與 SWRL/SQWRL 規則引擎，屬於 Protégé 生態系[^swrlapi]。

### 其他推理相關

- **Owlery**：以 Scala 實作的 OWL 推理 REST Web 服務封裝，透過 HTTP 對外提供推理與 SPARQL federation，GitHub stars 17[^owlery]。
- **MORe**：模組化 OWL 2 推理器，將分類工作分配給多個推理器（預設 ELK + HermiT），GitHub stars 6[^more]。
- **OWL API 內建 StructuralReasoner**：OWL API 本身提供輕量的結構性推理器，不執行完整邏輯推理，僅依本體結構回應查詢[^owlapi]。

## 二、本體編輯器與管理工具

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| Protégé Desktop | https://github.com/protegeproject/protege | Java | BSD 2-Clause | 1,700 |
| WebProtégé | https://github.com/protegeproject/webprotege | Java（GWT 前端） | BSD 2-Clause | 826 |
| Ontology Development Kit (ODK) | https://github.com/INCATools/ontology-development-kit | Python / Shell / Docker | BSD-3-Clause | 415 |
| ROBOT | https://github.com/ontodev/robot | Java | BSD-3-Clause | 341 |
| Ontosphere | https://github.com/ThHanke/ontosphere | TypeScript | Apache-2.0 | 283 |
| Ontospy | https://github.com/lambdamusic/Ontospy | Python | MIT | 257 |
| Cellfie | https://github.com/protegeproject/cellfie-plugin | Java | BSD 2-Clause | 125 |
| Amethyst Ontology Editor | https://github.com/eljeffeg/amethyst-ontology-editor | JavaScript | MIT | 19 |
| Carapace | https://github.com/sellsol/carapace | TypeScript | GPL-3.0 | 19 |
| ProtegeDesk | https://github.com/aadorian/ProtegeDesk | TypeScript | MIT | 14 |
| OntoCode Studio | https://github.com/The-Self-Research-Institute/ontocode | Java / TypeScript | MIT | 8 |
| OWLGrEd | https://github.com/LUMII-Syslab/owlgred | JavaScript | MIT | 0 |

- **Protégé Desktop**：支援 OWL 2 的桌面本體編輯器，可外掛擴充，是該領域事實標準[^protege]。
- **WebProtégé**：協作式網頁本體開發環境，支援 OWL 2、變更追蹤、留言、權限與 OBO 支援[^webprotege]。
- **ROBOT**：命令列工具與程式庫，自動化本體開發任務（合併、推理、驗證、報告、範本等），廣泛用於生醫本體社群[^robot]。
- **ODK**：以 Docker 為基礎的工具鏈，整合 ROBOT、owltools、dosdp-tools 等，提供 CI、品質控制、釋出與動態匯入的完整生命週期工作流程[^odk]。
- **Cellfie**：Protégé 外掛，以 MappingMaster DSL 將 Excel/CSV 資料匯入 OWL 本體[^cellfie]。
- **Ontosphere**：瀏覽器端 RDF/本體知識圖譜編輯器，支援 OWL-RL 推理、多種佈局演算法、MCP 工具介面，完全在客戶端執行[^ontosphere]。
- **Amethyst Ontology Editor**：輕量、協作式網頁 OWL 2 編輯器，具備分支合併、Cytoscape.js 圖形化介面、SPARQL 1.1（Oxigraph）與 AI 輔助[^amethyst]。
- **Carapace**：客戶端 Turtle（TTL）編輯器與即時圖形視覺化，支援 OWL 感知渲染[^carapace]。
- **ProtegeDesk**：以 Next.js 與 React Flow 實作的網頁本體編輯器，具備 LLM 輔助與 WebAssembly 推理[^protegedesk]。
- **OWLGrEd**：以 UML 類別圖符號編輯 OWL 2 本體的網頁編輯器，由拉脫維亞大學開發，線上版位於 owlgred.lumii.lv[^owlgred]。
- **OntoCode Studio**：微服務架構的本體編輯平台，提供網頁、Electron 桌面與 VS Code 擴充，支援 HermiT/ELK/JFact 推理與 SWRL[^ontocode]。
- **OntoR**：Python 的 OWL 本體後設模型工具，GitHub stars 34[^ontor]。
- **Noctua**：Gene Ontology 的網頁本體編輯工具，JavaScript 實作，GitHub stars 45[^noctua]。

## 三、程式庫與 API

### Java

| 專案 | GitHub Repository | 授權 | Stars |
|---|---|---|---|
| Apache Jena | https://github.com/apache/jena | Apache-2.0 | 1,500 |
| OWL API | https://github.com/owlcs/owlapi | LGPL-3.0 AND Apache-2.0（雙授權） | 951 |
| OWL Tools (owltools) | https://github.com/owlcollab/owltools | BSD-3-Clause | 116 |
| ONT-API | https://github.com/owlcs/ont-api | Apache-2.0 / LGPL-3.0 | 51 |
| JOPA | https://github.com/kbss-cvut/jopa | — | 46 |

- **OWL API**：Java 建立、操作與序列化 OWL 2 本體的參考程式庫，是 Protégé、ROBOT、OWLTools、LogMap 等工具的基礎[^owlapi]。
- **Apache Jena**：完整的語意網框架（RDF、SPARQL、OWL），含 TDB1/TDB2 儲存與 Fuseki 伺服器[^jena]。
- **ONT-API**：以 Apache Jena 為基礎的 RDF-centric OWL2 程式庫，實作 OWL API 5.x[^ontapi]。
- **JOPA**：Java OWL Persistence API，將 Java 物件持久化至 OWL 本體[^jopa]。

### Python

| 專案 | GitHub Repository | 授權 | Stars |
|---|---|---|---|
| RDFLib | https://github.com/RDFLib/rdflib | BSD-3-Clause | 2,600 |
| Owlready2 | https://github.com/pwin/owlready2 | LGPL-3.0 | 230 |
| OWL-RL | https://github.com/RDFLib/OWL-RL | W3C Software License | 186 |
| py-horned-owl | https://github.com/ontology-tools/py-horned-owl | LGPL-3.0+ / GPL-3.0 | 30 |

- **RDFLib**：Python 核心 RDF 程式庫，包含 OWL 命名空間支援與 SPARQL 1.1，OWL 推理透過同家族的 OWL-RL 套件[^rdflib]。
- **Owlready2**：以本體為導向的 Python 程式設計程式庫，支援 OWL 2 匯入匯出，內建 HermiT、Pellet 推理，將本體類別視為 Python 物件[^owlready2]。
- **OWL-RL**：在 RDFLib 上實作 OWL 2 RL profile 的前向鏈推理[^owlrl]。
- **py-horned-owl**：Rust horned-owl 的 Python 綁定（透過 PyO3）[^pyhornedowl]。

### Rust

| 專案 | GitHub Repository | 授權 | Stars |
|---|---|---|---|
| horned-owl | https://github.com/phillord/horned-owl | LGPL-3.0+ / GPL-3.0 | 113 |

- **horned-owl**：Rust 的 OWL 2 程式庫，支援 SWRL 與主要序列化格式（RDF/XML、OWL/XML、Functional/Manchester Syntax、OBO），最初應用於 Gene Ontology 社群，初步基準測試宣稱較 OWL API 快 20-40 倍[^hornedowl]。

### JavaScript / TypeScript 與 C++

- **jOWL**：JavaScript 解析、視覺化與基本查詢 RDF/XML 本體的程式庫，GitHub stars 4，最後更新 2014 年，僅具歷史意義[^jowl]。
- C++ 方面沒有廣受採用、專屬 OWL 的獨立程式庫；RDF/OWL 相關工作通常經由 Redland librdf、Raptor、Rasqal 等 C 函式庫完成[^no-cpp]。

## 四、命令列與本體處理流程工具

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| pyLODE | https://github.com/RDFLib/pyLODE | Python | BSD-3-Clause | 237 |
| RDFUnit | https://github.com/AKSW/RDFUnit | Java | Apache-2.0 | 165 |
| OWLTools | https://github.com/owlcollab/owltools | Java | BSD-3-Clause | 116 |
| RDF Toolkit | https://github.com/edmcouncil/rdf-toolkit | Java | MIT | 81 |
| owl2jsonld | https://github.com/stain/owl2jsonld | Clojure | EPL-1.0 | 65 |
| Chowlk | https://github.com/oeg-upm/Chowlk | Python | Apache-2.0 | 50 |
| dosdp-tools | https://github.com/INCATools/dosdp-tools | Scala | MIT | 33 |
| ECCO | https://github.com/rsgoncalves/ecco | Java | LGPL-3.0 | 21 |
| Cool RDF | https://github.com/cool-rdf/cool-rdf | Java | Apache-2.0 | 33 |

- **pyLODE**：OWL 本體、SKOS 詞彙與 SHACL Shapes Graph 的 HTML 文件產生器，以 rdflib 重寫 LODE，提供 CLI、Docker 與網頁伺服器[^pylode]。
- **RDFUnit**：RDF/OWL（CWA）/SHACL 驗證測試套件，可從 schema 自動產生測試案例[^rdfunit]。
- **OWLTools**：OWL 工具集，包含命令列執行器、OORT、註解工具、相似度計算與 Solr 索引[^owltools]。
- **RDF Toolkit**：確定性 RDF 序列化器，讓 OWL 本體能以 git 版本控制並最小化 diff，用於 FIBO 等本體[^rdftoolkit]。
- **owl2jsonld**：將 RDFS/OWL 本體轉換為 JSON-LD `@context`[^owl2jsonld]。
- **Chowlk**：將 drawio/diagrams.net 繪製的本體圖轉換為 OWL 程式碼（Turtle 或 RDF/XML），提供網頁應用、REST API、Docker 與 CLI[^chowlk]。
- **dosdp-tools**：處理 Dead Simple OWL Design Patterns（DOSDP）的工具，由 YAML 樣式與 TSV 填值產生本體公理[^dosdp]。
- **ECCO**：OWL 2 本體的語意 diff 工具，基於 OWL 結構等價偵測變更[^ecco]。
- **Cool RDF**（前身 owl-cli）：OWL 本體工程命令列工具與 Java API，可產生圖示、格式化 RDF/Turtle、執行 OWL DL 推理[^coolrdf]。
- **horned-owl CLI**：原本的 CLI 封裝（owl-utils / owl-runner）已無公開活躍倉庫，查詢時回傳 404[^hornedcli]。

## 五、本體對映、對齊與資料整合

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| Ontop | https://github.com/ontop/ontop | Java | Apache-2.0 | 1,100 |
| Karma (Web-Karma) | https://github.com/usc-isi-i2/Web-Karma | Java | Apache-2.0 | 607 |
| Silk | https://github.com/silk-framework/silk | Scala | — | 252 |
| RMLMapper | https://github.com/RMLio/rmlmapper-java | Java | MIT | 205 |
| Ontodia | https://github.com/metaphacts/ontodia | TypeScript | LGPL-2.1 | 177 |
| LogMap | https://github.com/ernestojimenezruiz/logmap-matcher | Java | Apache-2.0 | 170 |
| OWL2Vec\* | https://github.com/KRR-Oxford/OWL2Vec-Star | Python | Apache-2.0 | 120 |
| AgreementMakerLight (AML) | https://github.com/AgreementMakerLight/AML-Project | Java | Apache-2.0 | 73 |
| MELT | https://github.com/dwslab/melt | Java | MIT | 61 |
| SAND | https://github.com/usc-isi-i2/sand | Python | MIT | 27 |
| LogMapLLM | https://github.com/city-artificial-intelligence/logmap-llm | Python | Apache-2.0 | 9 |

- **Ontop**：虛擬知識圖譜系統，以 R2RML 對映將關聯式資料庫虛擬化為 RDF 並以 SPARQL 查詢，支援 OBDA[^ontop]。
- **RMLMapper**：RML（RDF Mapping Language）參考實作，從 CSV、JSON、XML、Excel、關聯式資料庫產生 Linked Data[^rmlmapper]。
- **Karma**：以 GUI 將資料來源依本體建模的資料整合工具，2025 年 4 月封存，後繼為 SAND[^karma]。
- **Silk**：產生 Linked Data 資料項目連結的 link discovery 框架，含 Silk Workbench 網頁介面[^silk]。
- **Ontodia**：視覺化、導覽與探索 RDF 資料的 JavaScript 圖形程式庫，2024 年 9 月封存[^ontodia]。
- **LogMap**：可擴展的本體對齊系統，內建推理與不一致修復，曾獲 SWSA Ten-Year Award[^logmap]。
- **AML**：自動本體對齊系統，在多個 OAEI track 取得 F-measure 第一[^aml]。
- **MELT**：本體對齊系統的開發、調校與評測框架[^melt]。
- **OWL2Vec\***：以隨機漫步與 Word2Vec 產生 OWL 實體向量表示，用於本體對齊與機器學習[^owl2vec]。
- **OntoWiki**：語意資料 wiki 與 Linked Data 發佈引擎（PHP），2024 年 6 月封存，GitHub stars 210[^ontowiki]。

## 六、視覺化與本體瀏覽

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| WebVOWL | https://github.com/VisualDataWeb/WebVOWL | JavaScript | MIT | 1,100 |
| OWL2VOWL | https://github.com/VisualDataWeb/OWL2VOWL | Java | MIT | 157 |
| OWLViz（Protégé 外掛） | https://github.com/protegeproject/owlviz | Java | Protégé 專案授權 | 49 |
| OntoGraf（Protégé 外掛） | https://github.com/protegeproject/ontograf | Java | Protégé 專案授權 | 24 |
| Ontospy | https://github.com/lambdamusic/Ontospy | Python | MIT | 257 |
| VOWLGrapher | https://github.com/WebVOWL/VOWLGrapher | Rust (Leptos/WASM) | MIT | 19 |
| SOVA | https://github.com/tboinski/sova | Java | GPL-3.0 / LGPL-3.0 | 3 |
| Broadcom OWL Viewer | https://github.com/Broadcom/owlviewer | Java / React | MIT | 2 |
| RacerPorter | https://github.com/lambdamikel/RacerPorter | Common Lisp | GPL-3.0 | 9 |

- **WebVOWL**：以 VOWL（Visual Notation for OWL Ontologies）符號互動視覺化 OWL 本體的網頁應用，提供力導向佈局、篩選、搜尋與 SVG 匯出[^webvowl]。
- **OWL2VOWL**：將 OWL 本體轉換為 WebVOWL 所需 JSON 格式的後端轉換器[^owl2vowl]。
- **OWLViz**：Protégé 外掛，以 GraphViz 繪製類別階層圖[^owlviz]。
- **OntoGraf**：Protégé 外掛，互動式導覽 OWL 本體中的關聯，可展開/收合鄰域與篩選關聯[^ontograf]。
- **VOWLGrapher**：WebVOWL 的現代重寫版，使用平行化力導向模擬與硬體加速渲染[^vowlgrapher]。
- **SOVA**：Protégé 的完整本體視覺化外掛，支援類別、個體、屬性與匿名類別[^sova]。
- **OntoTrack**：早期以圖形化階層佈局搭配即時推理回饋的本體撰寫/瀏覽工具，無公開 GitHub 倉庫[^ontotrack]。

## 七、三元組儲存庫與本體倉儲

| 專案 | GitHub Repository | 語言 | 授權 | Stars |
|---|---|---|---|---|
| Apache Jena / Fuseki | https://github.com/apache/jena | Java | Apache-2.0 | 1,500 |
| Blazegraph | https://github.com/blazegraph/database | Java | GPL-2.0 | 987 |
| OpenLink Virtuoso (VOS) | https://github.com/openlink/virtuoso-opensource | C | GPL-2.0 | 983 |
| Eclipse RDF4J | https://github.com/eclipse-rdf4j/rdf4j | Java | BSD-3-Clause | 430 |
| OLS4 | https://github.com/EBISPOT/ols4 | Java / TypeScript | Apache-2.0 | 110 |
| LOV 前端 | https://github.com/pyvandenbussche/lov | JavaScript | — | 74 |
| BioPortal Web UI | https://github.com/ncbo/bioportal_web_ui | Ruby | BSD 2-Clause | 25 |
| Qanary Components | https://github.com/WDAqua/Qanary-question-answering-components | Java / Python | — | 22 |

- **Fuseki**：Apache Jena 專案內的 SPARQL 伺服器（`jena-fuseki2` 模組）[^jena]。
- **RDF4J**：Java 的可擴展 RDF 儲存與工具組，提供 RDF/SPARQL 堆疊、原生儲存、SPARQL endpoint、Workbench 網頁介面與 SHACL 驗證[^rdf4j]。
- **Blazegraph**：高效能圖資料庫，支援 Blueprints 與 RDF/SPARQL API，曾支撐 Wikidata Query Service；倉庫已於 2026 年 3 月封存[^blazegraph]。
- **Virtuoso Open-Source Edition**：多模型 RDBMS，完整支援 RDF/SPARQL 與 Linked Data 部署[^virtuoso]。
- **OLS4**：EMBL-EBI 的 Ontology Lookup Service，生醫本體倉儲，提供網站、REST API、全文搜尋與 MCP endpoint[^ols4]。
- **BioPortal**：NCBO 營運的生醫本體開放倉儲，網頁介面為 Rails 應用，另有 REST API[^bioportal]。

## 八、綜合比較表

| 分類 | 專案 | Stars | 語言 | 授權 |
|---|---|---|---|---|
| 編輯器 | Protégé Desktop | 1,700 | Java | BSD 2-Clause |
| 儲存庫 | Apache Jena / Fuseki | 1,500 | Java | Apache-2.0 |
| 視覺化 | WebVOWL | 1,100 | JavaScript | MIT |
| OBDA | Ontop | 1,100 | Java | Apache-2.0 |
| 儲存庫 | Blazegraph | 987 | Java | GPL-2.0 |
| 儲存庫 | Virtuoso (VOS) | 983 | C | GPL-2.0 |
| 程式庫 | OWL API | 951 | Java | LGPL-3.0 / Apache-2.0 |
| 編輯器 | WebProtégé | 826 | Java | BSD 2-Clause |
| 資料整合 | Karma | 607 | Java | Apache-2.0 |
| 儲存庫 | Eclipse RDF4J | 430 | Java | BSD-3-Clause |
| 工具鏈 | ODK | 415 | Python / Docker | BSD-3-Clause |
| 推理器 | Pellet | 357 | Java | AGPL-3.0 |
| CLI | ROBOT | 341 | Java | BSD-3-Clause |
| 編輯器 | Ontosphere | 283 | TypeScript | Apache-2.0 |
| 視覺化 | Ontospy | 257 | Python | MIT |
| 連結探索 | Silk | 252 | Scala | — |
| 文件產生 | pyLODE | 237 | Python | BSD-3-Clause |
| 程式庫 | Owlready2 | 230 | Python | LGPL-3.0 |
| 程式庫 | horned-owl | 113 | Rust | LGPL-3.0+ / GPL-3.0 |
| 推理器 | Reasonable | 143 | Rust | BSD-3-Clause |
| 推理器 | Openllet | 139 | Java | AGPL-3.0 |
| 推理器 | ELK | 130 | Java | Apache-2.0 |
| 推理器 | HermiT | 85 | Java | LGPL-3.0 |
| 推理器 | Konclude | 56 | C++ | LGPL-3.0 |
| 推理器 | JFact | 23 | Java | LGPL |
| 推理器 | rustdl | 25 | Rust | Apache-2.0 OR MIT |

## 九、來源批判與限制說明

1. **star 數與活躍度**：上述 star 數為 2026-12-18 搜尋時的觀測值，僅為 GitHub 熱門度的粗略代理指標，不等於專案品質或維護活躍度。部分低 star 專案（如 SOVA、Broadcom OWL Viewer、MORe、OntoCode Studio）仍具研究或實用價值，但採用度低，使用前應檢視 commit 歷史與 issue 回應。
2. **封存與授權風險**：Blazegraph（2026-03 封存）、Karma（2025-04 封存）、Ontodia（2024-09 封存）、OntoWiki（2024-06 封存）、Obo-Edit 等專案已停止開發；Pellet 與 Openllet 為 AGPL-3.0，對商業部署可能有授權相容性考量。
3. **來源可靠性**：本報告資料主要來自各專案 GitHub 倉庫頁面、README 與 GitHub 搜尋結果，並以 Wikipedia 的 OWL 條目與 W3C OWL 2 規格文件交叉參照；GitHub star 數與語言統計屬動態資料，可能隨後續變動。
4. **未找到的專案**：OntoTrack、Alignment API、YAM++、Limon、OWL2 Profile Checker 等未在 GitHub 找到活躍公開倉庫；OWL 2 profile 檢查多已整合於 OWL API 或 ROBOT（`robot validate --profile`），非獨立專案[^notfound]。

## 參考文獻

[^owl-wiki]: Wikipedia. (n.d.). Web Ontology Language. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Web_Ontology_Language

[^owl-profiles]: W3C. (2012). OWL 2 Web Ontology Language Profiles (Second Edition). Retrieved 2026-12-18, from https://www.w3.org/TR/owl2-profiles/

[^pellet]: Stardog Union. (n.d.). Pellet [Computer software]. Retrieved 2026-12-18, from https://github.com/stardog-union/pellet

[^openllet]: Galigator. (n.d.). Openllet [Computer software]. Retrieved 2026-12-18, from https://github.com/Galigator/openllet

[^hermit]: Horrocks, I., Motik, B., & Wang, Z. (n.d.). HermiT Reasoner [Computer software]. Retrieved 2026-12-18, from https://github.com/phillord/hermit-reasoner

[^konclude]: Steigmiller, A. (n.d.). Konclude [Computer software]. Retrieved 2026-12-18, from https://github.com/konclude/Konclude

[^rustdl]: Maastricht University IDS. (n.d.). rustdl [Computer software]. Retrieved 2026-12-18, from https://github.com/MaastrichtU-IDS/rustdl

[^jfact]: OWL CS. (n.d.). JFact [Computer software]. Retrieved 2026-12-18, from https://github.com/owlcs/jfact

[^factpp]: Tsarkov, D. (n.d.). FaCT++ [Computer software]. Retrieved 2026-12-18, from https://github.com/ethz-asl/libfactplusplus

[^elk]: Live Ontologies Project. (n.d.). ELK Reasoner [Computer software]. Retrieved 2026-12-18, from https://github.com/liveontologies/elk-reasoner

[^whelk]: INCATools. (n.d.). Whelk [Computer software]. Retrieved 2026-12-18, from https://github.com/INCATools/whelk

[^whelk-rs]: INCATools. (n.d.). Whelk-rs [Computer software]. Retrieved 2026-12-18, from https://github.com/INCATools/whelk-rs

[^reasonable]: Fierro, G. (n.d.). Reasonable [Computer software]. Retrieved 2026-12-18, from https://github.com/gtfierro/reasonable

[^swrlapi]: Protégé Project. (n.d.). SWRLAPI Drools Engine [Computer software]. Retrieved 2026-12-18, from https://github.com/protegeproject/swrlapi-drools-engine

[^owlery]: Phenoscape. (n.d.). Owlery [Computer software]. Retrieved 2026-12-18, from https://github.com/phenoscape/owlery

[^more]: University of Oxford. (n.d.). MORe [Computer software]. Retrieved 2026-12-18, from https://github.com/anaphylactic/MORe

[^owlapi]: OWL CS. (n.d.). OWL API [Computer software]. Retrieved 2026-12-18, from https://github.com/owlcs/owlapi

[^protege]: Protégé Project. (n.d.). Protégé Desktop [Computer software]. Retrieved 2026-12-18, from https://github.com/protegeproject/protege

[^webprotege]: Protégé Project. (n.d.). WebProtégé [Computer software]. Retrieved 2026-12-18, from https://github.com/protegeproject/webprotege

[^robot]: OBO Foundry. (n.d.). ROBOT [Computer software]. Retrieved 2026-12-18, from https://github.com/ontodev/robot

[^odk]: INCATools. (n.d.). Ontology Development Kit [Computer software]. Retrieved 2026-12-18, from https://github.com/INCATools/ontology-development-kit

[^cellfie]: Protégé Project. (n.d.). Cellfie [Computer software]. Retrieved 2026-12-18, from https://github.com/protegeproject/cellfie-plugin

[^ontosphere]: Hanke, T. (n.d.). Ontosphere [Computer software]. Retrieved 2026-12-18, from https://github.com/ThHanke/ontosphere

[^amethyst]: eljeffeg. (n.d.). Amethyst Ontology Editor [Computer software]. Retrieved 2026-12-18, from https://github.com/eljeffeg/amethyst-ontology-editor

[^carapace]: sellsol. (n.d.). Carapace [Computer software]. Retrieved 2026-12-18, from https://github.com/sellsol/carapace

[^protegedesk]: aadorian. (n.d.). ProtegeDesk [Computer software]. Retrieved 2026-12-18, from https://github.com/aadorian/ProtegeDesk

[^owlgred]: LUMII Syslab. (n.d.). OWLGrEd [Computer software]. Retrieved 2026-12-18, from https://github.com/LUMII-Syslab/owlgred

[^ontocode]: The Self-Research Institute. (n.d.). OntoCode Studio [Computer software]. Retrieved 2026-12-18, from https://github.com/The-Self-Research-Institute/ontocode

[^ontor]: Ocker, F. (n.d.). OntoR [Computer software]. Retrieved 2026-12-18, from https://github.com/felixocker/ontor

[^noctua]: Gene Ontology Consortium. (n.d.). Noctua [Computer software]. Retrieved 2026-12-18, from https://github.com/geneontology/noctua

[^jena]: Apache Software Foundation. (n.d.). Apache Jena [Computer software]. Retrieved 2026-12-18, from https://github.com/apache/jena

[^ontapi]: OWL CS. (n.d.). ONT-API [Computer software]. Retrieved 2026-12-18, from https://github.com/owlcs/ont-api

[^jopa]: KBSS CVUT. (n.d.). JOPA [Computer software]. Retrieved 2026-12-18, from https://github.com/kbss-cvut/jopa

[^rdflib]: RDFLib Team. (n.d.). RDFLib [Computer software]. Retrieved 2026-12-18, from https://github.com/RDFLib/rdflib

[^owlready2]: Lamy, J.-B. (n.d.). Owlready2 [Computer software]. Retrieved 2026-12-18, from https://github.com/pwin/owlready2

[^owlrl]: RDFLib Team. (n.d.). OWL-RL [Computer software]. Retrieved 2026-12-18, from https://github.com/RDFLib/OWL-RL

[^pyhornedowl]: Ontology Tools. (n.d.). py-horned-owl [Computer software]. Retrieved 2026-12-18, from https://github.com/ontology-tools/py-horned-owl

[^hornedowl]: Lord, P. (n.d.). horned-owl [Computer software]. Retrieved 2026-12-18, from https://github.com/phillord/horned-owl

[^jowl]: kub1x. (n.d.). jOWL [Computer software]. Retrieved 2026-12-18, from https://github.com/kub1x/jOWL

[^no-cpp]: Redland. (n.d.). Redland RDF Libraries. Retrieved 2026-12-18, from http://librdf.org/

[^pylode]: RDFLib Team. (n.d.). pyLODE [Computer software]. Retrieved 2026-12-18, from https://github.com/RDFLib/pyLODE

[^rdfunit]: AKSW. (n.d.). RDFUnit [Computer software]. Retrieved 2026-12-18, from https://github.com/AKSW/RDFUnit

[^owltools]: OWL Collab. (n.d.). OWLTools [Computer software]. Retrieved 2026-12-18, from https://github.com/owlcollab/owltools

[^rdftoolkit]: EDM Council. (n.d.). RDF Toolkit [Computer software]. Retrieved 2026-12-18, from https://github.com/edmcouncil/rdf-toolkit

[^owl2jsonld]: stain. (n.d.). owl2jsonld [Computer software]. Retrieved 2026-12-18, from https://github.com/stain/owl2jsonld

[^chowlk]: OEG-UPM. (n.d.). Chowlk [Computer software]. Retrieved 2026-12-18, from https://github.com/oeg-upm/Chowlk

[^dosdp]: INCATools. (n.d.). dosdp-tools [Computer software]. Retrieved 2026-12-18, from https://github.com/INCATools/dosdp-tools

[^ecco]: Gonçalves, R. S. (n.d.). ECCO [Computer software]. Retrieved 2026-12-18, from https://github.com/rsgoncalves/ecco

[^coolrdf]: Cool RDF. (n.d.). Cool RDF [Computer software]. Retrieved 2026-12-18, from https://github.com/cool-rdf/cool-rdf

[^hornedcli]: GitHub. (n.d.). Repository search results for owl-utils and owl-runner. Retrieved 2026-12-18, from https://github.com/search?q=owl-utils+OR+owl-runner&type=repositories

[^ontop]: Ontop. (n.d.). Ontop [Computer software]. Retrieved 2026-12-18, from https://github.com/ontop/ontop

[^rmlmapper]: RML.io. (n.d.). RMLMapper [Computer software]. Retrieved 2026-12-18, from https://github.com/RMLio/rmlmapper-java

[^karma]: USC ISI. (n.d.). Web-Karma [Computer software]. Retrieved 2026-12-18, from https://github.com/usc-isi-i2/Web-Karma

[^silk]: Silk Framework. (n.d.). Silk [Computer software]. Retrieved 2026-12-18, from https://github.com/silk-framework/silk

[^ontodia]: Metaphacts. (n.d.). Ontodia [Computer software]. Retrieved 2026-12-18, from https://github.com/metaphacts/ontodia

[^logmap]: Jiménez-Ruiz, E. (n.d.). LogMap [Computer software]. Retrieved 2026-12-18, from https://github.com/ernestojimenezruiz/logmap-matcher

[^aml]: AgreementMakerLight. (n.d.). AML Project [Computer software]. Retrieved 2026-12-18, from https://github.com/AgreementMakerLight/AML-Project

[^melt]: DWS Lab. (n.d.). MELT [Computer software]. Retrieved 2026-12-18, from https://github.com/dwslab/melt

[^owl2vec]: KRR Oxford. (n.d.). OWL2Vec-Star [Computer software]. Retrieved 2026-12-18, from https://github.com/KRR-Oxford/OWL2Vec-Star

[^ontowiki]: AKSW. (n.d.). OntoWiki [Computer software]. Retrieved 2026-12-18, from https://github.com/AKSW/OntoWiki

[^webvowl]: VisualDataWeb. (n.d.). WebVOWL [Computer software]. Retrieved 2026-12-18, from https://github.com/VisualDataWeb/WebVOWL

[^owl2vowl]: VisualDataWeb. (n.d.). OWL2VOWL [Computer software]. Retrieved 2026-12-18, from https://github.com/VisualDataWeb/OWL2VOWL

[^owlviz]: Protégé Project. (n.d.). OWLViz [Computer software]. Retrieved 2026-12-18, from https://github.com/protegeproject/owlviz

[^ontograf]: Protégé Project. (n.d.). OntoGraf [Computer software]. Retrieved 2026-12-18, from https://github.com/protegeproject/ontograf

[^vowlgrapher]: WebVOWL. (n.d.). VOWLGrapher [Computer software]. Retrieved 2026-12-18, from https://github.com/WebVOWL/VOWLGrapher

[^sova]: Boinski, T. (n.d.). SOVA [Computer software]. Retrieved 2026-12-18, from https://github.com/tboinski/sova

[^ontotrack]: Liebig, T. (n.d.). OntoTrack. Retrieved 2026-12-18, from https://ceur-ws.org/Vol-87/EON2003_Liebig.pdf

[^rdf4j]: Eclipse Foundation. (n.d.). Eclipse RDF4J [Computer software]. Retrieved 2026-12-18, from https://github.com/eclipse-rdf4j/rdf4j

[^blazegraph]: Blazegraph. (n.d.). Blazegraph Database [Computer software]. Retrieved 2026-12-18, from https://github.com/blazegraph/database

[^virtuoso]: OpenLink Software. (n.d.). Virtuoso Open-Source Edition [Computer software]. Retrieved 2026-12-18, from https://github.com/openlink/virtuoso-opensource

[^ols4]: EMBL-EBI. (n.d.). OLS4 [Computer software]. Retrieved 2026-12-18, from https://github.com/EBISPOT/ols4

[^bioportal]: National Center for Biomedical Ontology. (n.d.). BioPortal Web UI [Computer software]. Retrieved 2026-12-18, from https://github.com/ncbo/bioportal_web_ui

[^notfound]: GitHub. (n.d.). Repository search results for ontology matching tools. Retrieved 2026-12-18, from https://github.com/search?q=ontology+reasoner&type=repositories
