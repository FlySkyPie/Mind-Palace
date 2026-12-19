# 自由開源 OWL 推論引擎（Inference Engine）整理

## 摘要

OWL（Web Ontology Language，網路本體語言）是 W3C 的本體描述語言標準。處理 OWL 本體時，往往需要一個「推論引擎」（reasoner / inference engine），負責檢查本體一致性、計算類別階層（classification）、實現個體類型（realization），或針對規則與查詢提供推論[^jena]。本報告整理目前可用的自由開源軟體（FOSS）OWL 推論引擎，說明各自支援的 OWL 2 profile、實作語言、授權與活躍程度，並提供選擇建議。2023 年的系統性文獻回顧曾蒐集 95 個獨立 OWL 推論引擎與使用推論引擎的系統[^abicht]；其公開資料集 `owl-reasoner-list` 的 CSV 收錄 72 個推論引擎[^list]，顯示生態系龐大，但真正仍可安裝使用的專案相對有限。

## OWL 2 Profile 與引擎類型

OWL 2 定義了多個 profile（子語言），不同 profile 對應不同計算複雜度與推論引擎設計：

- **OWL 2 DL**：描述邏輯 SROIQ(D) 的完整語意，表達力最高，推論複雜度也最高，通常由 tableau 或混合式演算法實作。
- **OWL 2 EL**：適合大型類別階層（如生醫本體），可用多項式時間完成分類。
- **OWL 2 RL**：規則化片段，可用 forward-chaining 規則引擎或 Datalog 引擎在 RDF 圖上推論。
- **OWL 2 QL**：查詢導向，常用於本體式資料存取（OBDA）與查詢改寫。

另有不完整實作 OWL/Lite 子集的規則式引擎（如 Apache Jena），以及針對特定語言（Python、Rust、.NET）的封裝。

```mermaid
flowchart TD
    OWL[OWL 本體與資料] --> DL[OWL 2 DL 引擎]
    OWL --> EL[OWL 2 EL 引擎]
    OWL --> RL[OWL 2 RL 引擎]
    OWL --> QL[OWL 2 QL 引擎]
    DL --> DL1[HermiT / Pellet / Openllet]
    DL --> DL2[Konclude / JFact / rustdl]
    EL --> EL1[ELK / Snorocket / jcel / Whelk]
    RL --> RL1[OWL-RL / reasonable / Arachne / Jena / VLog]
    QL --> QL1[Ontop]
    DL1 --> APP[Protégé、OWL API、Owlready2 等應用]
    EL1 --> APP
```

## 完整 OWL 2 DL 推論引擎

| 引擎 | 語言 | 授權 | GitHub 星數 | 狀態與備註 |
|---|---|---:|---:|---|
| **HermiT** | Java | LGPL | 85[^hermitrepo] | 基於 hypertableau 演算法，通過 OWL 2 direct semantics 一致性測試；最新版 1.3.8[^hermit] |
| **Pellet** | Java | AGPL-3.0（另有商業授權） | 357[^pellet] | OWL 2 DL，最後 push 為 2017-01[^pellet] |
| **Openllet** | Java | AGPL-3.0（另有商業授權） | 139[^openllet] | Pellet 的活躍分支，最新版 2.6.5，支援 Java 11[^openllet] |
| **Konclude** | C++ | LGPLv3 | 56[^konclude] | 平行化 tableau 引擎，宣稱支援 SROIQV(D)/OWL 2 DL；最後 push 2026-12-15[^konclude] |
| **JFact** | Java | LGPL | 23[^jfact] | FaCT++ 的 Java 實作，透過 OWL API 使用[^jfact] |
| **rustdl** | Rust | Apache-2.0 OR MIT | 25[^rustdl] | 新專案，混合式飽和／tableau 架構，提供 Python 綁定與 Protégé 外掛[^rustdl] |

**HermiT** 由牛津大學團隊開發，是最廣為人知的 OWL 2 DL 推論引擎之一，也被 Owlready2 內建使用[^hermit][^owlready2]。其官方頁面仍以 1.3.8 為最新版本[^hermit]，上游 GitHub 倉庫活動較少[^hermitrepo]。

**Pellet** 原本由 Clark & Parsia 開發，提供一致性檢查、分類、解釋與 SPARQL 查詢；開源版本以 AGPL 發佈，商業版則整合進 Stardog[^pellet]。原倉庫自 2017 年後沒有新提交[^pellet]，若要使用 Pellet 系列，實務上應優先考慮 **Openllet**[^openllet]。

**Openllet** 是 Pellet 的社群接手分支，使用 `integration` 分支開發，支援 Jena 與 OWL API，並提供 Protégé 外掛[^openllet]。注意其授權為 AGPL-3.0，將其整合進閉源產品時需留意授權義務[^openllet]。

**Konclude** 以 C++ 撰寫，主打效能與平行化，適合同時需要 OWL 2 DL 表達力與較大本體規模的情境[^konclude]。專案提供 Docker 映像與 SPARQL 查詢支援[^konclude]。

**JFact** 是 FaCT++ 的 Java 移植版，星數較少但可作為純 Java 的 DL 推論選項[^jfact]。

**rustdl** 是 2024 年後出現的新專案，以 Rust 實作 SROIQ 推論，架構類似 Konclude 的混合式設計，並提供命令列工具、Python 函式庫與 Protégé 外掛[^rustdl]。由於專案年輕、星數低，導入前應自行驗證其正確性與穩定度。

## OWL 2 EL 推論引擎

| 引擎 | 語言 | 授權 | GitHub 星數 | 狀態與備註 |
|---|---|---:|---:|---|
| **ELK** | Java | Apache-2.0 | 130[^elk] | 併發、增量推論與解釋生成；最新版 0.6.0[^elk] |
| **Snorocket** | Java | Apache-2.0 | 27[^snorocket] | EL++（含具體域），最後提交 2019-07-04[^snorocket] |
| **jcel** | Java | Apache-2.0 / LGPL-3.0 雙授權 | 18[^jcel] | EL+ 推論引擎，最新版 0.24.1[^jcel] |
| **Whelk** | Scala | BSD-3-Clause | 49[^whelk] | 以 ELK 演算法實作的不可變函式資料結構，另支援 OWL RL 與部分 SWRL[^whelk] |

**ELK** 是目前 OWL 2 EL 領域最活躍、最常被引用的開源引擎，支援多核心併發、本體變更後的增量推論、以及逐步推導的解釋功能[^elk]。若面對 SNOMED CT 等大型生醫本體，ELK 通常是首選[^elk]。

**Snorocket** 與 **jcel** 同樣針對 EL 片段設計，但維護活動較低[^snorocket][^jcel]。**Whelk** 以 Scala 函式式資料結構實作，除了 OWL EL 分類外，也支援在個體層級進行 OWL RL 與部分 SWRL 推論[^whelk]。

## OWL 2 RL 與規則式推論引擎

| 引擎 | 語言 | 授權 | GitHub 星數 | 狀態與備註 |
|---|---|---:|---:|---|
| **OWL-RL**（RDFLib） | Python | W3C Software License | 186[^owlrl] | OWL 2 RL 前向鏈結實作，可搭配 RDFLib[^owlrl] |
| **reasonable** | Rust | BSD-3-Clause | 143[^reasonable] | 建構於 DataFrog 的 OWL 2 RL 引擎，提供 Python 綁定[^reasonable] |
| **Arachne** | Scala | BSD-3-Clause | 27[^arachne] | RDF 規則引擎，可載入 OWL 本體與 Jena 語法規則[^arachne] |
| **VLog** | C++ / Java | Apache-2.0 | 58[^vlog] | Datalog 規則引擎[^vlog] |
| **Apache Jena** | Java | Apache-2.0 | 約 1.5k[^jena] | 內建規則式推論子系統，非完整 OWL 2 profile 實作[^jena] |

**OWL-RL** 是 RDFLib 生態系中的 OWL 2 RL 參考實作，會將圖形擴充為所有可由 OWL RL 規則導出的三元組，使用門檻低[^owlrl]。

**reasonable** 以 Rust 撰寫、基於 DataFrog，提供命令列工具與 Python 套件，適合需要效能的 OWL 2 RL 推論[^reasonable]。其 README 列出了尚未實作的規則（如部分 cardinality 與 key 規則），使用前應確認所需規則是否涵蓋[^reasonable]。

**Apache Jena** 提供通用規則引擎，包含 `RDFSRuleReasoner`、`OWLMicroReasoner`、`OWLMiniReasoner` 與 `OWLFBRuleReasoner` 等類別；官方文件明言這些 OWL 推論器是 OWL/Lite 子集的「不完整」實作，並非 OWL 2 EL/QL/RL 的完整實作[^jena]。若只需要 RDFS 或輕量 OWL 推論，Jena 是成熟的選擇。

**VLog** 是 Datalog 規則引擎，實作層面與 OWL 2 RL 相關，但倉庫頁面未明確列出支援的 OWL profile[^vlog]，採用前宜參考其文件。

## OWL 2 QL 與本體式資料存取

| 引擎 | 語言 | 授權 | GitHub 星數 | 狀態與備註 |
|---|---|---:|---:|---|
| **Ontop** | Java | Apache-2.0 | 約 1.1k[^ontop] | 虛擬知識圖（Virtual Knowledge Graph）系統，將 SPARQL 改寫為 SQL[^ontop] |

**Ontop** 並非傳統的離線分類器，而是透過查詢改寫，讓關聯式資料庫的內容以 RDF 知識圖形式被 SPARQL 查詢；它依賴輕量本體與 R2RML 映射[^ontop]。若需求是 OWL 2 QL 推論搭配既有關聯式資料，Ontop 是主要開源選項。

## 工具鏈與整合生態

- **Owlready2**：Python 3 的本體導向程式設計模組，內建 HermiT 與 Pellet 以進行自動分類，支援 OWL 2 匯入匯出、SPARQL 查詢與 SWRL 規則[^owlready2]。
- **OWL API**：Java 生態系中用於操作 OWL 本體的函式庫，多數 Java 推論引擎（HermiT、Openllet、JFact、ELK 等）皆透過它整合[^openllet][^jfact][^elk]，也是 Protégé 外掛生態的基礎。
- **Eclipse RDF4J**：內建 RDFS 推論器 `SchemaCachingRDFSInferencer` 與有限的 SPARQL 規則推論器 `CustomGraphQueryInferencer`，但沒有內建 OWL 推論器；SHACL Sail 用於驗證而非推論，SPIN Sail 已不再建議使用[^rdf4j]。

## 選擇建議

以下建議依需求情境整理，僅供初步篩選，實際效能與正確性仍應以自身本體測試：

1. **需要完整 OWL 2 DL、Java 生態**：優先評估 **Openllet**（活躍的 Pellet 分支）與 **HermiT**；前者較新，後者歷史悠久且被 Owlready2 內建[^openllet][^hermit][^owlready2]。
2. **需要 OWL 2 DL 且重視效能／多核心**：評估 **Konclude**（LGPLv3、C++）[^konclude]。
3. **大型 OWL 2 EL 本體**：使用 **ELK**；需要個體層級規則時可看 **Whelk**[^elk][^whelk]。
4. **規則式 OWL 2 RL／RDF 圖推論**：Python 環境可用 **OWL-RL** 或 **reasonable**；既有 Jena 系統可沿用其規則推論器，但需注意它不完整支援 OWL 2 profile[^owlrl][^reasonable][^jena]。
5. **本體式資料存取（OWL 2 QL）**：使用 **Ontop**[^ontop]。
6. **Python 整合**：**Owlready2** 直接內建 HermiT/Pellet，最省事[^owlready2]。
7. **不建議新專案採用**：原版 **Pellet**（2017 年後停更）與缺乏維護的 EL 引擎（如 Snorocket 最後提交於 2019 年）[^pellet][^snorocket]。

## 來源批判與限制

- 本報告的星數與最後提交時間取自 2026-12-18 的 GitHub 頁面[^hermitrepo][^pellet][^openllet][^konclude][^jfact][^rustdl][^elk][^snorocket][^jcel][^whelk][^owlrl][^reasonable][^arachne][^vlog][^ontop][^owlready2]，星數會隨時間變動，僅代表社群關注度，不等同於程式品質。
- **Konclude**（56 星）與 **rustdl**（25 星）星數不高，但前者被廣泛視為高效能 DL 引擎、後者是 2026 年仍持續開發的新專案；這說明低星數不必然代表不可用，但採用年輕專案時應自行驗證[^konclude][^rustdl]。
- **授權差異**：Pellet 與 Openllet 為 AGPL-3.0，ELK 為 Apache-2.0，Konclude 為 LGPLv3，HermiT 為 LGPL，Jena 與 Ontop 為 Apache-2.0，Whelk 與 reasonable 為 BSD-3-Clause[^pellet][^openllet][^elk][^konclude][^hermit][^jena][^ontop][^whelk][^reasonable]。將推論引擎嵌入產品時，AGPL 的網路服務條款與 LGPL 的動態連結義務需特別確認。
- **專案活躍度**：GitHub 沒有封存（archived）標記不代表仍在維護。Pellet 最後 push 為 2017 年、Snorocket 最後提交為 2019 年，均應視為低維護專案[^pellet][^snorocket]。
- **2023 年調查**指出 OWL 推論引擎雖仍重要，但既有綜合調查已超過 8 年未更新[^abicht]；本報告同時參考各專案第一手頁面，以降低二手資料過時的風險。
- 本報告並未執行任何效能評測，亦未對各引擎的正確性進行實測；所有功能與授權描述均引用自專案官方頁面或文件。

[^abicht]: Abicht, K. (2023). OWL Reasoners still useable in 2023. arXiv. Retrieved 2026-12-18, from https://arxiv.org/abs/2309.06888
[^list]: Abicht, K. (n.d.). owl-reasoner-list [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/k00ni/owl-reasoner-list
[^hermit]: HermiT Reasoner. (n.d.). HermiT. Retrieved 2026-12-18, from http://www.hermit-reasoner.com/
[^hermitrepo]: phillord. (n.d.). hermit-reasoner [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/phillord/hermit-reasoner
[^pellet]: Stardog Union. (n.d.). pellet [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/stardog-union/pellet
[^openllet]: Galigator. (n.d.). openllet [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/Galigator/openllet
[^konclude]: Konclude. (n.d.). Konclude [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/konclude/Konclude
[^jfact]: owlcs. (n.d.). jfact [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/owlcs/jfact
[^rustdl]: MaastrichtU-IDS. (n.d.). rustdl [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/MaastrichtU-IDS/rustdl
[^elk]: Live Ontologies Project. (n.d.). elk-reasoner [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/liveontologies/elk-reasoner
[^snorocket]: AEHRC. (n.d.). snorocket [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/aehrc/snorocket
[^jcel]: Mendez, J. (n.d.). jcel [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/julianmendez/jcel
[^whelk]: INCATools. (n.d.). whelk [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/INCATools/whelk
[^owlrl]: RDFLib. (n.d.). OWL-RL [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/RDFLib/OWL-RL
[^reasonable]: gtfierro. (n.d.). reasonable [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/gtfierro/reasonable
[^arachne]: balhoff. (n.d.). arachne [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/balhoff/arachne
[^vlog]: karmaresearch. (n.d.). vlog [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/karmaresearch/vlog
[^jena]: Apache Software Foundation. (n.d.). Inference. Apache Jena documentation. Retrieved 2026-12-18, from https://jena.apache.org/documentation/inference/
[^ontop]: Ontop. (n.d.). ontop [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/ontop/ontop
[^owlready2]: Lamy, J.-B. (n.d.). owlready2 [Source code]. GitHub. Retrieved 2026-12-18, from https://github.com/pwin/owlready2
[^rdf4j]: Eclipse Foundation. (n.d.). Repository API. Eclipse RDF4J documentation. Retrieved 2026-12-18, from https://rdf4j.org/documentation/programming/repository/
