# HermiT 與 Pellet：OWL 本體推理器調查報告

## 摘要

HermiT 與 Pellet 是語意網（Semantic Web）社群中最常被提及的兩個 OWL 2 DL 推理器（reasoner）。兩者都以 Java 撰寫、都能處理描述邏輯（Description Logic, DL）語言 SROIQ(D) 與 SHOIQ(D) 等級的表達力，但走的是不同演算法路線：HermiT 首創「超 tableau（hypertableau）」演算，主打分類（classification）效能與完整的 OWL 2 DL 支援；Pellet 採用傳統 tableau 演算，強項在於解釋（explanation / axiom pinpointing）、SWRL 規則推理、增量推理與 SPARQL-DL 查詢。兩者的開源版本目前都處於低度維護狀態，生態上分別由 Protégé 整合專案與 Openllet 分支承接[^hermit-site][^pellet-gh][^openllet-gh]。

## 背景：什麼是本體推理

OWL（Web Ontology Language）是 W3C 制定的本體語言，屬於描述邏輯的形式化知識表示。本體中宣告的類別、屬性、個體與公理（axioms）構成 TBox（術語公理）與 ABox（斷言公理）。推理器的工作是從這些公理推導出未明示的邏輯結論，例如[^ghmsw14][^sirin07]：

- **一致性檢查（consistency）**：本體是否自相矛盾
- **分類（classification）**：計算類別與屬性的包含（subsumption）階層
- **實現（realization）**：推導個體的所屬類型
- **可滿足性（satisfiability）**：找出不可滿足的類別
- **查詢回答**：回答關於個體與類別的複雜查詢

若沒有推理器，本體只是結構化資料；有了推理器，才能從「狗是哺乳類、哺乳類是動物」自動得到「狗是動物」，並偵測「某個體同時屬於互斥的兩個類別」這類邏輯錯誤。

## HermiT 推理器

### 定位與基本資料

HermiT 是首個以「超 tableau 演算」為基礎的公開發表 OWL 2 DL 推理器，由牛津大學計算機科學系的 Boris Motik、Rob Shearer、Ian Horrocks 等人開發，Birte Glimm（後於烏爾姆大學）與 Giorgos Stoilos 參與後續阻塞策略與分類最佳化[^hermit-site][^ghmsw14]。

| 項目 | 內容 |
| :--- | :--- |
| 語言 | Java |
| 支援語言 | OWL 2 DL（SROIQ(D)），採用直接語意（direct semantics），通過 OWL 2 直接語意一致性測試 |
| 授權 | GNU LGPL v3 或後續版本 |
| 主要儲存庫 | `phillord/hermit-reasoner`（GitHub 約 85 顆星，約 1,164 次 commit）[^hermit-gh] |
| 原始儲存庫 | `rvcx/hermit`（牛津原始碼，約 8 顆星）[^hermit-rvcx] |
| 最後公開版號（官網） | 1.3.8；Protégé 內建則為 1.4.3.456 系列[^hermit-readme][^protege-828] |
| 主要使用途徑 | Protégé 外掛（自 4.3 版起內建）、命令列（`HermiT.jar`）、Java 的 OWL API `OWLReasoner` 介面 |

### 超 tableau 演算

傳統 tableau 推理器（包含 Pellet、FaCT++）在處理一般包含公理（general concept inclusion axioms, GCI）時會產生大量非決定性分支，模型也可能膨脹得極大。HermiT 的超 tableau 演算針對這兩個瓶頸設計[^motik09][^ghmsw14]：

1. **減少非決定性**：先將公理轉為子句形式（clausal form），再套用確定性的 hyperresolution 規則與 hypertableau 規則，取代傳統 tableau 中會產生任意分支的展開規則。
2. **縮小模型**：採用「anytime pairwise blocking」與後來的「core blocking」等阻塞（blocking）策略，比標準阻塞更早偵測到重複的模型建構，從而停止不必要的展開。
3. **名目個體引入規則**：OWL 2 DL 同時包含名目個體（nominals）、反關係（inverse roles）與數量限制（number restrictions）時，模型會失去樹狀結構，HermiT 提出改進的 nominal introduction rule 處理此類交互作用。

這項演算最早發表於 CADE-2007，完整期刊版見 JAIR 2009[^motik09]，實作與評估見 *Journal of Automated Reasoning* 2014[^ghmsw14]。

### 功能與版本重點

依據官方 README 的版本紀錄[^hermit-readme]：

| 版本 | 重點 |
| :--- | :--- |
| 1.0 | 首度支援完整 OWL 2 |
| 1.1 | 新增 DL-safe SWRL 規則支援 |
| 1.2 | 新的阻塞策略 |
| 1.2.3 | 非決定性本體的類別分類演算法、物件屬性分類 |
| 1.2.4 | 新的析取（disjunction）排序策略、資料屬性分類 |
| 1.3.4 | 支援簡單 ABox（不含複雜類別表達式之斷言）的增量載入與卸載 |
| 1.3.7 | 修正 core blocking、`HasKey` 子句化、屬性鏈編碼等問題 |
| 1.3.8 | 修正增量變更後宣告類別／屬性被忽略的問題、空屬性鏈的越界錯誤 |

需要注意的是，HermiT 的 DL-safe SWRL 推理在「本體含有屬性鏈或遞移性公理，且規則主體（body）使用複雜屬性」時**是不完整的**，官方 README 明確註記此限制[^hermit-readme]。

### 效能與已知強項

- 官方與文獻主張：超 tableau 演算大幅減少非決定性與模型大小，使其能分類以往其他推理器無法在合理時間內處理的本體，包括原始版本的 GALEN 醫學術語本體[^hermit-site][^ghmsw14]。
- HermiT 宣稱能完整分類物件屬性與資料屬性，這在當時是同類推理器少見的能力[^hermit-site][^ghmsw14]。
- 由於屬性鏈、名目個體與數量限制的交互作用，超 tableau 的理論較為複雜；其對 ABox 的處理在超大規模實例資料上仍可能不如專為實例推理設計的方法。

## Pellet 推理器

### 定位與基本資料

Pellet 是馬里蘭大學 MINDSWAP 研究群（Evren Sirin、Bijan Parsia、Aditya Kalyanpur、Yarden Katz 等，Bernardo Cuenca Grau 參與期刊論文）開發的開源 OWL 2 DL 推理器，以傳統 tableau 演算為核心，號稱是首個「可靠且完備（sound and complete）」並廣泛支援個體推理、名目個體、合取查詢與自訂資料型別的 OWL DL 推理器[^sirin07][^pellet-gh]。

| 項目 | 內容 |
| :--- | :--- |
| 語言 | Java |
| 支援語言 | OWL 2 DL（SHOIQ(D) 等），支援 OWL 2 EL 側寫（profile） |
| 授權 | 雙授權：AGPL-3.0 或商業授權[^pellet-gh] |
| 主要儲存庫 | `stardog-union/pellet`（GitHub 約 359 顆星）[^pellet-gh] |
| 最後開源版號 | 2.3.1（2013-05-07，依 `CHANGES.txt`）[^pellet-changes] |
| 後續版本 | Pellet 3.0 不再開源，被整合進 Stardog RDF 資料庫[^stardog] |
| 活躍分支 | Openllet（`Galigator/openllet`，約 139 顆星，官網列有 2026-09 的 2.6.x 發行）[^openllet-gh][^openllet-rel] |
| 主要使用途徑 | 命令列（`pellet.sh`）、Java（Jena 或 OWL API）、Protégé 外掛、Owlready2 的 `sync_reasoner_pellet()`[^owlready2] |

### Tableau 演算

Pellet 實作針對 SHOIN(D)（後續擴展至 OWL 2 DL）的 tableau 演算法：從本體中的斷言出發，逐步套用 tableau 展開規則建構模型；若模型能無矛盾地建成，本體一致，否則即找到矛盾。其效率來自一系列標準最佳化[^sirin07]：

- **Lazy unfolding（延遲展開）**：需要時才展開概念定義
- **Absorption（吸收）**：改寫一般包含公理以減少非決定性
- **Dependency-directed backjumping（相依導向回溯）**：找到矛盾時跳過無關分支
- **Semantic branching（語意分支）**：較有效率地處理析取
- **Early blocking（早期阻塞）**：避免循環展開
- **名目個體最佳化**：名目個體在 tableau 中成本高昂，Pellet 提出專門的最佳化

### 功能特色

Pellet 的差異化功能相當明確，也多半是其最常被引用的優勢[^sirin07][^pellet-gh]：

| 功能 | 說明 |
| :--- | :--- |
| **解釋與除錯** | 以公理追蹤服務計算「justification」（最小公理集合），解釋任何推論為何成立，`pellet.sh explain` 與 Protégé 均可用 |
| **SWRL 規則推理** | 主流推理器中對 W3C SWRL 支援最完整者；規則在推理器內部觸發，推論結果可被追蹤與解釋（不同於 Drools 的獨立引擎） |
| **增量推理** | 本體變更後只重算受影響的部分，而非全部重推理；亦支援模組抽取（module extraction） |
| **合取查詢／SPARQL-DL** | 首個支援 OWL-DL 合取查詢的推理器；可回答 SPARQL-DL 與（搭配 Jena）部分 SPARQL 查詢 |
| **OWL 2 EL 側寫** | 支援可處理的 EL 片段（適合大型生醫本體，如 SNOMED CT） |
| **自訂資料型別** | 支援內建 XML Schema 型別以外的自訂資料型別 |
| **其他** | 一致性檢查、分類、實現、蘊含檢查、本體除錯、Pellint 靜態檢查工具、ε-連接（跨本體關聯推理） |

## 兩者比較

```mermaid
flowchart TD
    A["OWL 2 DL 本體"] --> B{"推理器選擇"}
    B -->|"重點：分類效能、寬鬆授權"| C["HermiT"]
    B -->|"重點：解釋、SWRL、查詢、EL"| D["Pellet（或 Openllet）"]
    C --> C1["超 tableau 演算"]
    C --> C2["hyperresolution 確定性規則"]
    C --> C3["core blocking 縮小模型"]
    C --> C4["Protégé 預設內建"]
    D --> D1["傳統 tableau 演算"]
    D --> D2["吸收、回溯、語意分支"]
    D --> D3["公理追踪 justification"]
    D --> D4["SWRL、SPARQL-DL、模組抽取"]
```

### 演算法與效能

| 面向 | HermiT | Pellet |
| :--- | :--- | :--- |
| 核心演算 | 超 tableau（子句化＋hyperresolution）[^motik09] | 標準 tableau＋多項最佳化[^sirin07] |
| 非決定性處理 | 以確定性規則大幅削減分支 | 吸收、語意分支、相依回溯 |
| 模型大小控制 | anytime pairwise blocking、core blocking | 早期阻塞策略 |
| 表達力 | 完整 OWL 2 DL（SROIQ(D)） | 完整 OWL 2 DL（+ EL 側寫） |
| 大致效能 | 在複雜、高度表達的 TBox 分類上通常較快 | 小到中型本體表現良好；極複雜本體較吃力 |

### 功能與工具鏈

| 面向 | HermiT | Pellet |
| :--- | :--- | :--- |
| 解釋／除錯 | 基本（透過 Protégé 提供有限支援） | 強項：justification、`explain` 指令 |
| SWRL | 支援 DL-safe 規則（有屬性鏈時不完整） | 支援最完整 |
| 增量推理 | 簡單 ABox 增量載入／卸載（1.3.4+） | 支援增量推理與模組抽取 |
| 查詢 | 基本查詢 | SPARQL-DL／合取查詢 |
| 授權 | LGPL-3.0（較寬鬆） | AGPL-3.0 或商業授權（商用需注意） |
| 預設整合 | Protégé 自 4.3 起內建；Owlready2 的 `sync_reasoner()` 預設用它[^owlready2] | Protégé 需另裝外掛；Owlready2 提供 `sync_reasoner_pellet()`[^owlready2] |
| 現況 | 開源主線沉寂，但 Protégé 團隊持續相容性維護（如 1.4.3.456）[^protege-828] | 開源版自 2.3.1（2013）後停更；Pellet 3.0 閉源併入 Stardog；社群分支 Openllet 活躍[^stardog][^openllet-gh] |

### 生態系現況

- **HermiT**：最後一次由官網發布的版本是 1.3.8（OWL API 3.4.3）[^hermit-readme]；Protégé 5.x 內建的是相容於 OWL API 4 的 1.4.3.456[^protege-828]，而 Protégé 6 的遷移討論則提到更新至 OWL API 5 的 HermiT 1.5.0 系列。開源專案另稱有純 Python 移植版 PyHermit（PyPI `hermit-reasoner`）[^pyhermit]。整體而言，HermiT 的**開源主線處於低度維護**，實質維護由 Protégé 專案帶動。
- **Pellet**：開源儲存庫 `stardog-union/pellet` 未被 GitHub 標記為 archived，但停留於 2013 年的 2.3.1 版；後繼的 Pellet 3.0 為 Stardog 的閉源元件（Stardog 9.0 之後更以自研的 Blackout、Stride 推理器取代）[^stardog]。想持續使用 Pellet 技術棧的開源使用者，實務上應考慮 **Openllet**（支援 Java 11+、OWL API 5、Jena 3，2026-09 仍有 2.6.x 發行）[^openllet-gh][^openllet-rel]。

## 選用建議

| 情境 | 建議 |
| :--- | :--- |
| 需要高表達力 OWL 2 DL 本體的高效分類 | HermiT |
| 希望授權寬鬆（LGPL 而非 AGPL）、可嵌入商業產品 | HermiT |
| 使用 Protégé 做本體開發 | HermiT（預設）；要解釋再用 Pellet／Openllet 外掛 |
| 需要解釋不合理推論、除錯本體 | Pellet／Openllet |
| 大量 SWRL 規則 | Pellet／Openllet |
| 需要對本體跑 SPARQL-DL／合取查詢 | Pellet／Openllet |
| 大型生醫 EL 本體 | Pellet（EL 側寫）或 ELK 等 EL 專用推理器 |
| 使用 Stardog | 其內建推理器（Pellet 3.0 之後為 Blackout／Stride） |

## 批判性反思

- **效能的量測基準不一**：HermiT 與 Pellet 的效能主張多來自原作者論文與 2009–2014 年間的基準測試[^ghmsw14][^motik09]。當時的硬體、本體庫（如 GALEN、SNOMED）與今天的使用情境不同，選型時應以實際本體重新測試，而不應直接沿用舊文獻結論。
- **「支援」的程度不同**：兩者都宣稱完整支援 OWL 2 DL，但細節有落差：HermiT 在含屬性鏈的 SWRL 推理上不完整[^hermit-readme]；Pellet 的 SWRL 支援則相對完整。解讀「支援」時需看清範圍。
- **授權是隱藏成本**：Pellet 的 AGPL-3.0 對閉源商業整合有實質限制，需購買商業授權；HermiT 的 LGPL-3.0 對多數商業使用較無負擔。選型時常被忽略。
- **維護狀態是最大風險**：兩個開源主專案都非活躍開發。若是長期專案，應評估專案維護能力或改用活躍分支（Openllet）／商業產品（Stardog），並鎖定版本與建置環境。
- **代表性的 GitHub 星數**：在 GitHub 上，Pellet 官方儲存庫（約 359 星）與 Openllet（約 139 星）聲量不大，不及主流軟體專案；這反映的是學術工具的真實使用族群而非品質優劣，但若以「社群規模」作為選型依據，應理解此類學術專案的特性。

## 參考文獻

[^hermit-site]: Motik, B., & Horrocks, I. (n.d.). *HermiT reasoner*. Retrieved 2026-12-25, from http://www.hermit-reasoner.com/

[^hermit-readme]: Motik, B., Shearer, R., & Horrocks, I. (n.d.). *HermiT README.txt* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/phillord/hermit-reasoner/blob/master/README.txt

[^hermit-gh]: Lord, P. (n.d.). *hermit-reasoner* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/phillord/hermit-reasoner

[^hermit-rvcx]: Shearer, R. (n.d.). *hermit* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/rvcx/hermit

[^motik09]: Motik, B., Shearer, R., & Horrocks, I. (2009). Hypertableau reasoning for description logics. *Journal of Artificial Intelligence Research*, *36*, 165–228. https://doi.org/10.1613/jair.2811

[^ghmsw14]: Glimm, B., Horrocks, I., Motik, B., Stoilos, G., & Wang, Z. (2014). HermiT: An OWL 2 reasoner. *Journal of Automated Reasoning*, *53*(3), 245–269. https://doi.org/10.1007/s10817-014-9305-1

[^sirin07]: Sirin, E., Parsia, B., Grau, B. C., Kalyanpur, A., & Katz, Y. (2007). Pellet: A practical OWL-DL reasoner. *Journal of Web Semantics*, *5*(2), 51–53. https://doi.org/10.1016/j.websem.2007.03.004

[^pellet-gh]: Stardog Union. (n.d.). *pellet* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/stardog-union/pellet

[^pellet-changes]: Stardog Union. (n.d.). *CHANGES.txt* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/stardog-union/pellet/blob/master/CHANGES.txt

[^protege-828]: Protégé Project. (2019-01-09). *HermiT bundled version issue #828* [Online issue]. GitHub. Retrieved 2026-12-25, from https://github.com/protegeproject/protege/issues/828

[^openllet-gh]: Galigator. (n.d.). *openllet* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Galigator/openllet

[^openllet-rel]: Galigator. (n.d.). *Releases — openllet* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Galigator/openllet/releases

[^stardog]: Stardog Union. (n.d.). *Inference engine*. Retrieved 2026-12-25, from https://docs.stardog.com/inference-engine/

[^owlready2]: Lamy, J.-B. (n.d.). *Reasoning — Owlready2 documentation*. Retrieved 2026-12-25, from https://owlready2.readthedocs.io/en/latest/reasoning.html

[^pyhermit]: PyPI. (n.d.). *hermit-reasoner*. Retrieved 2026-12-25, from https://pypi.org/project/hermit-reasoner/
