# 以 SPARQL 為整合對象的開源「詞彙表／本體」治理層調查：僅以 Glossary/Ontology 為知識圖譜判準

## 摘要

本報告探討的核心問題是：**是否存在開源（FOSS）方案，能整合既有的外部 SPARQL 端點來管理詞彙表與本體，而不自行維護一套知識圖譜？**為使問題明確，本報告**收窄判準**：只把**詞彙表（glossary）／本體（ontology）**視為「知識圖譜（knowledge graph, KG）」，**資料血緣（data lineage）與檔案式關聯（file-based relationship）不計入**。也就是說，「自建知識圖譜」專指「自己維護一套詞彙表或本體」，而非泛指任何關聯資料的保存。

在此判準下，核心結論如下：

- **有，而且已有可直接使用的方案**。最貼近需求的是 **Skosmos**（MIT，約 269 星）：它**只**讀取外部 SPARQL 端點上的 SKOS 詞彙表，本身不儲存任何三元組[^skosmos]。
- **可編輯**的詞彙表／本體治理層，代表作為 **VocBench 3**（BSD-3-Clause）：官方文件明確建議把資料放在**外部**獨立三元組儲存（RDF4J Server 或 GraphDB），內嵌儲存僅供小型測試[^vocbench-sys]。
- **本體典藏庫**方面，**OntoPortal／BioPortal**（BSD-2-Clause）把本體內容存於外部三元組儲存（4store、AllegroGraph、Virtuoso、GraphDB），並對外曝露 SPARQL 端點[^ontoportal-home]。
- **反面案例**：主流開源資料治理平台（OpenMetadata、DataHub、Apache Atlas、Amundsen）**都自建詞彙表儲存**——詞彙表存在自家關聯式資料庫或屬性圖中，只是選擇性地投影／匯入 RDF，因此**不符合**上述判準[^om-kg][^datahub-rdf][^atlas-glossary]。
- 值得注意的是：**OpenMetadata 是唯一內建 SPARQL 端點的主流開源治理平台**，但它的詞彙表**以自家關聯式資料庫為唯一真實來源（source of truth）**，RDF 只是「投影索引」，可重建[^om-kg]。因此它是「自己維護知識圖譜後再以 SPARQL 曝露」，與本報告所定義的「整合外部 SPARQL、不自建 KG」方向相反。

---

## 一、判準與架構區分

### 1.1 術語說明

- **SPARQL**：W3C 標準的 RDF 查詢語言；「SPARQL 端點」是可接受 SPARQL 查詢／更新的 HTTP 服務[^sparql-spec]。
- **三元組儲存（triplestore）**：儲存 RDF 三元組（主詞-述詞-受詞）的資料庫，通常曝露 SPARQL 端點。
- **SKOS**：W3C 的「簡易知識組織系統」詞彙表模型，用來表達詞彙表、索引典（thesaurus）與分類法（taxonomy）[^skos-spec]。
- **詞彙表／本體（glossary／ontology）**：本報告唯一承認的「知識圖譜」形態。

### 1.2 兩種架構

本報告所定義的目標架構，是把**既有的外部 SPARQL 端點**當成詞彙表／本體的資料後端；相反地，多數治理工具**自己擁有一套詞彙表儲存**。兩者差異如下：

```mermaid
flowchart LR
    subgraph A["✔ 符合判準：整合外部 SPARQL，不自建詞彙表 KG"]
        G1["Glossary / Ontology 治理層<br/>（瀏覽或編輯）"] -->|SPARQL 查詢 / 更新| E1[("既有外部 SPARQL 端點<br/>SKOS / OWL 資料")]
    end
    subgraph B["✘ 不符判準：自建詞彙表 KG（關聯式或屬性圖）"]
        G2["Glossary / Ontology 治理層"] --> K2[("自家詞彙表儲存<br/>MySQL / PostgreSQL / JanusGraph / MongoDB")]
        K2 -.可選投影或匯出.-> R2[("RDF / 三元組")]
    end
```

關鍵差別：A 類的**唯一真實來源**在外部端點；B 類的真實來源在自家資料庫。以下各節按此判準逐一檢視。

---

## 二、類別 A：只讀的詞彙表／本體瀏覽器（外部 SPARQL 端點、無自建儲存）

這一類工具**完全不儲存資料**，是純粹的查詢與呈現層，最貼合「不自建知識圖譜」的判準。

### 2.1 Skosmos（最接近判準）

- **定位**：以 SKOS 與 SPARQL 為基礎的索引典／受控詞彙表瀏覽器。
- **授權**：MIT[^skosmos]。
- **星數**：約 269 星；主要語言 PHP；最新版本 v3.6（2026-11-18 發布）[^skosmos]。
- **SPARQL 整合模式**：README 明言「詞彙表透過內含 SKOS 詞彙表的 SPARQL 端點存取」（"Vocabularies are accessed via SPARQL endpoints containing SKOS vocabularies."）。它**沒有**內建三元組儲存，必須指向外部的 SPARQL 1.1 端點（如 Apache Jena Fuseki、Virtuoso、GraphDB、Blazegraph）[^skosmos]。
- **是否編輯**：**只讀**。它提供瀏覽 UI 與 REST API，但不具備建立或修改詞彙條目的功能[^skosmos]。
- **是否符合**：✅ **完全符合**。它把外部 SPARQL 端點當成詞彙表的唯一來源，自身不維護知識圖譜。

### 2.2 LodView

- **定位**：IRI 解參考器／RDF-to-HTML 發布前端，把 HTTP 請求轉為 SPARQL 查詢。
- **授權**：MIT；星數約 138 星；主要語言 Java（Spring + Apache Jena）[^lodview]。
- **SPARQL 整合模式**：README 寫道「LodView 搭配 SPARQL 端點，可依 Linked Open Data 的標準發布 RDF 資料」，並強調「解參考層必須獨立於 SPARQL 端點實作」。端點 URL 由設定決定，查詢以 SPARQL 協定送往**外部**端點；**不內含任何三元組儲存**[^lodview]。
- **是否符合**：✅ 符合（為 RDF 資源瀏覽層，可用於瀏覽外部端點上的詞彙／本體，但不專為 glossary 而設）。

### 2.3 LodLive

- **定位**：以 SPARQL 端點為唯一基礎的 RDF 瀏覽器（jQuery 外掛）。
- **授權**：MIT；星數約 205 星；主要語言 JavaScript[^lodlive]。
- **SPARQL 整合模式**：專案描述「LodLive is the first navigator to use RDF resources based solely on SPARQL endpoints」，純瀏覽、零儲存[^lodlive]。
- **是否符合**：✅ 符合。

---

## 三、類別 B：可編輯的詞彙表／本體治理層（外部三元組儲存）

若需求不只是瀏覽，而是**編輯與管理**詞彙表／本體，這一類才是關鍵。

### 3.1 VocBench 3（編輯場景的主要答案）

- **定位**：網頁版、多語、協作的 **OWL 本體、SKOS(/XL) 索引典、OntoLex-lemon 辭庫與通用 RDF 資料集**開發平台，由羅馬第二大學 ART 團隊開發、由歐盟出版局（Publications Office of the EU）主導，後端為 Semantic Turkey[^vocbench-doc]。
- **授權**：BSD-3-Clause（LICENSE 標頭為 "Copyright (c) 2018, The ART Group of the University of Rome Tor Vergata"）[^vocbench-license]。
- **程式碼託管**：**Bitbucket**（`bitbucket.org/art-uniroma2/vocbench3`），**無官方 GitHub 專案**，故無 GitHub 星數。Semantic Turkey 亦為 BSD-3-Clause（2006 年版權）[^vocbench-license]。
- **SPARQL／儲存整合模式**：系統管理手冊明確寫道——「我們建議使用**獨立的專用三元組儲存**來存放資料，內嵌的**本地儲存庫**僅適合小型專案與快速試玩」。它要求一個**相容於 RDF4J 客戶端 API、且支援 RDF4J Sail Stack** 的三元組儲存，目前支援：(1) 專用 RDF4J Server（5.3.2，對應 VocBench 15.2.0）；(2) Ontotext GraphDB（10.x／11.x）[^vocbench-sys]。
- **是否符合**：✅（在生產模式下符合）。它可完全不落地自建儲存，直接把詞彙表存在使用者既有的外部三元組儲存中並以 SPARQL 存取。唯內嵌 RDF4J 也是 RDF/SPARQL 儲存（並非專有非 RDF 資料庫），故僅屬「便利模式」，非本報告所要的「外部整合」。

### 3.2 OntoWiki

- **定位**：語意資料 wiki（可編輯 RDF 資源）。
- **授權**：GPL-2.0；星數約 210 星；主要語言 PHP[^ontowiki]。
- **SPARQL／儲存整合模式**：README 寫道「OntoWiki 是後端無關的，你可以把資料存在 MySQL，也可以存在 Virtuoso 三元組儲存」。當設定為 Virtuoso（或其他 SPARQL 三元組儲存）時，它即對外部端點查詢[^ontowiki]。
- **狀態**：**已於 2024-06-11 封存**（archived），不再活躍開發[^ontowiki]。
- **是否符合**：⚠️ 部分符合（可選外部三元組儲存），但已停止維護。

### 3.3 Semantic Turkey（VocBench 後端）

- **定位**：支援 VocBench 的 RDF 服務平台（RDF4J 之上）。
- **授權**：BSD-3-Clause（2006 年版權）[^vocbench-license]。
- **SPARQL 整合模式**：以 RDF4J Sail API 為基礎，可掛載原生 RDF 儲存、記憶體儲存或**遠端 SPARQL 端點**，不內嵌專有資料庫。它**本身不是**獨立的治理前端，而是被 VocBench 使用的後端服務[^vocbench-sys]。

---

## 四、類別 C：本體典藏庫（Ontology Repository，外部三元組儲存）

### 4.1 OntoPortal／BioPortal

- **定位**：建構本體與語意資產典藏庫的開源軟體堆疊，源自 BioPortal（史丹佛），現由 OntoPortal Alliance 維護（BioPortal、AgroPortal、EcoPortal、MatPortal 等，全球逾 135 個安裝）[^ontoportal-home]。
- **授權**：BSD-2-Clause（各子專案另有 Apache 2.0／MIT／AGPL-3.0 等）[^ontoportal-home]。
- **星數**：以組織計，主專案 `ontoportal-project` 約 8 星，其餘多為個位數[^ontoportal-home]。
- **儲存與 SPARQL 整合模式**：官方首頁明言「**Generic Triple Store Backend**——透過標準 RDF 三元組儲存後端（4store、AllegroGraph、Virtuoso、GraphDB）儲存與查詢本體資料」。本體**內容**（類別、屬性、階層、對映、註釋）存於三元組儲存；網頁 UI（Rails）僅用 MySQL 存放帳號、工作階段等**應用狀態**[^ontoportal-home]。它同時曝露 **REST API（JSON-LD）與 SPARQL 端點**[^ontoportal-sparql]。
- **是否符合**：✅ 符合。本體作為其知識圖譜，被存放於**外部**三元組儲存並以 SPARQL 存取，而非專有非 RDF 儲存。惟其角色是「典藏與聚合」多個既有本體，編輯能力有限。

### 4.2 OntoPortal 的 ORM：Goo

- **定位**：以 SPARQL 與 RDF 後端互動的 Ruby ORM。
- **整合模式**：README 寫道「Goo 是提供 ORM 式能力的 Ruby 函式庫，用來與 RDF/SPARQL 後端互動」[^ontoportal-home]。它是 OntoPortal 存取三元組儲存的技術基礎。

---

## 五、類別 D：把外部 SPARQL 端點的 SKOS 當成資料源的消費端

### 5.1 Drupal Smart Glossary

- **定位**：Drupal 模組，在 **SKOS 索引典**之上呈現智慧詞彙表。
- **授權**：GPL（Drupal 生態）[^drupal-glossary]。
- **SPARQL 整合模式**：以**外部 SPARQL 端點**作為 SKOS 索引典的**資料源**來呈現詞彙表[^drupal-glossary]。它不是治理平台，而是 CMS 端消費層。
- **是否符合**：✅（就其詞彙表不落地、直接讀外部 SPARQL 端點而言）。

---

## 六、反面案例：自建詞彙表儲存的主流開源治理平台

下列平台常被視為「資料治理／資料目錄」，但其**詞彙表以自家儲存為真實來源**，故**不符合**上述判準。此處列出以釐清邊界。

| 平台 | 授權 | 星數（約） | 詞彙表儲存位置 | 是否以外部 SPARQL 端點為真實來源 |
|---|---|---|---|---|
| **OpenMetadata** | Apache 2.0 | ~16,000 | **自家關聯式資料庫**（source of truth）；RDF 為「投影索引」[^om-kg] | ❌ 相反：它自己維護 KG，再把 RDF 投影到外部 Apache Jena Fuseki |
| **DataHub** | Apache 2.0 | ~13,100 | 自家非 RDF 實體模型；RDF/SKOS 為**單向匯入**[^datahub-rdf] | ❌ 無 SPARQL 端點 |
| **Apache Atlas** | Apache 2.0 | ~2,200 | JanusGraph 屬性圖；自有 DSL，非 SPARQL[^atlas-glossary] | ❌ 無 RDF／SKOS |
| **Amundsen** | Apache 2.0 | ~4,800（2026-09-29 封存） | Neo4j／RDS／Atlas；無原生 glossary[^amundsen] | ❌ 無 RDF／SPARQL |
| **iQvoc** | Apache 2.0 | ~126 | PostgreSQL（自有儲存），可從自身資料曝露 SPARQL 端點[^iqvoc] | ❌ 自建儲存 |
| **TemaTres** | GPL-2.0 | ~142 | MySQL／MariaDB（自有儲存），可選用自身資料生成 SPARQL 端點[^tematres] | ❌ 自建儲存 |
| **WebProtégé** | Apache 2.0 | ~824 | MongoDB（NoSQL），非三元組儲存[^webprotege] | ❌ 自建儲存 |
| **Wikibase／Wikidata** | GPL-2.0 | ~146 | MySQL（主要儲存）；SPARQL 為獨立複寫服務（Blazegraph／QLever）[^wikibase] | ❌ 主要儲存非三元組，SPARQL 為輔助服務 |

### 6.1 OpenMetadata 的特別說明（最重要的反面辨析）

OpenMetadata 是**唯一**內建 SPARQL 端點與 SKOS 詞彙表模型的主流開源治理平台，表面上很接近判準，但其架構剛好相反：

- 官方文件寫道：「知識圖譜是**衍生的索引，不是真實來源**。它永遠可以從關聯式資料庫重建。切勿把對它的 SPARQL `UPDATE` 當成修改目錄的方式——下一次重建就會被丟棄。請透過實體 API 寫入。」[^om-kg]
- 又寫道：「這裡沒有任何東西需要三元組儲存：本體、概念、屬性、關聯型別與約束都以第一級 OpenMetadata 實體的形式存於**關聯式資料庫**，具備版本、擁有者與變更事件。」[^om-kg]
- 詞彙表概念對映為 `owl:Class`、`skos:Concept` 或兩者（`OWL_CLASS`、`SKOS_CONCEPT`、`BOTH`），並可匯出 OWL／Turtle／N-Triples／JSON-LD／SKOS／CSV[^om-kg]。
- RDF 需**另行部署 Apache Jena Fuseki** 作為三元組儲存，並設定 `RDF_ENABLED=true`，由 `RdfIndexApp` 從 OpenMetadata 自身資料庫**批量與增量寫入**[^om-kg]。

換言之，OpenMetadata **自己維護了一套詞彙表知識圖譜**（在關聯式資料庫中），再把 RDF **投影**到外部 SPARQL 端點。這與本報告「整合外部 SPARQL、不自建 KG」的訴求方向**相反**；它屬於「以 SPARQL 曝露自建 KG」。

---

## 七、商業方案對照（本體為 SPARQL 原生，但自建三元組儲存）

為完整起見，列出商業方案：它們的詞彙表／本體**以 SPARQL 原生儲存於自家三元組儲存**，但**仍自行維護知識圖譜**，且非 FOSS，故不符合上述判準（僅供對照）：

| 方案 | 授權 | 詞彙表／本體儲存 | SPARQL |
|---|---|---|---|
| TopBraid EDG | 商業 | 自家原生 RDF 三元組儲存；Taxonomy 用 SKOS 原生模型[^topbraid] | 內建 SPARQL 1.1 端點 |
| data.world | 商業 | 原生 RDF 三元組儲存（knowledge graph 架構）[^dataworld] | 完整 SPARQL 為核心查詢語言 |
| Metaphactory | 商業 | 原生 RDF 三元組儲存（可接 Neptune／GraphDB 等）[^metaphactory] | 完整 SPARQL |
| Stardog | 商業 | 自家原生 RDF 三元組儲存[^stardog] | SPARQL 1.1／SPARQL*／GraphQL |

這些方案「以 SPARQL 為介面」但「自建並擁有 KG」，與本報告定義不同。

---

## 八、整體比較與建議

### 8.1 總覽比較表（僅列符合或接近判準者）

| 工具 | 類型 | 授權 | 星數（約） | 是否以外部 SPARQL 端點為 glossary／ontology 真實來源 | 可否編輯 |
|---|---|---|---|---|---|
| **Skosmos** | 詞彙表瀏覽器 | MIT | ~269 | ✅ 唯一來源即外部 SPARQL 端點[^skosmos] | ❌ 只讀 |
| **LodView** | RDF 解參考／發布 | MIT | ~138 | ✅ 查詢外部 SPARQL 端點[^lodview] | ❌ 只讀 |
| **LodLive** | RDF 瀏覽器 | MIT | ~205 | ✅ 純 SPARQL 端點瀏覽[^lodlive] | ❌ 只讀 |
| **VocBench 3** | OWL／SKOS／OntoLex 編輯器 | BSD-3-Clause | Bitbucket（無星數） | ✅ 建議用外部 RDF4J Server／GraphDB[^vocbench-sys] | ✅ |
| **OntoPortal／BioPortal** | 本體典藏庫 | BSD-2-Clause | ~8（org 專案） | ✅ 本體存於 4store／AllegroGraph／Virtuoso／GraphDB[^ontoportal-home] | ⚠️ 有限 |
| **OntoWiki** | 語意 wiki | GPL-2.0 | ~210（已封存） | ⚠️ 可選 Virtuoso 外部儲存[^ontowiki] | ✅ |
| **Drupal Smart Glossary** | CMS 詞彙表呈現 | GPL | （Drupal 模組） | ✅ 讀外部 SPARQL 端點的 SKOS[^drupal-glossary] | ❌ 呈現為主 |

### 8.2 建議架構組合

若要在「不自建詞彙表 KG」的前提下，建立詞彙表／本體治理層：

```mermaid
flowchart TB
    U["治理 / 編輯使用者"] --> VB["VocBench 3<br/>（OWL / SKOS / OntoLex 編輯，BSD-3-Clause）"]
    VB -->|RDF4J API / SPARQL| TS[("既有外部三元組儲存<br/>RDF4J Server / GraphDB / Virtuoso")]
    PUB["Skosmos（MIT）<br/>只讀瀏覽 + REST API"] -->|SPARQL 查詢| TS
    OREPO["OntoPortal（BSD-2-Clause）<br/>本體典藏庫"] -->|SPARQL| TS
    DEREF["LodView / LodLive（MIT）<br/>IRI 解參考與瀏覽"] -->|SPARQL| TS
    DRUPAL["Drupal Smart Glossary（GPL）"] -->|SPARQL 讀 SKOS| TS
```

- **編輯／治理核心**：VocBench 3 搭配外部 RDF4J Server 或 GraphDB。
- **發佈／瀏覽**：Skosmos（詞彙表）、LodView／LodLive（IRI 瀏覽）。
- **典藏聚合**：OntoPortal。
- **CMS 消費**：Drupal Smart Glossary。

全部環節的詞彙表／本體**都住在同一個既有外部三元組儲存**，治理層不自建 KG。

---

## 九、批判性反思（來源評估）

1. **「知識圖譜」的定義會主導結論**：本報告把判準限定為「詞彙表／本體」，因此專注於資料查詢、驗證或血緣的工具並不在納入範圍，因為它們處理的不是詞彙表／本體本身。讀者若採用更寬鬆的「知識圖譜」定義（例如把血緣或檔案式關聯也算在內），結論將會不同；因此定義的選擇本身即是判斷的前提。
2. **Skosmos 的成熟度與其限制**：Skosmos 星數約 269、由芬蘭國家圖書館維護、最新版 v3.6（2026-11-18），是詞彙表瀏覽的事實標準之一[^skosmos]；但它是**只讀**，無法滿足需要編輯的治理流程。
3. **VocBench 3 無 GitHub 星數**：它託管於 Bitbucket，**無法以星數衡量人氣**；然其由歐盟出版局主導、被多個公部門採用，且文件對「外部三元組儲存」的建議非常明確，可信度高[^vocbench-sys]。授權為 BSD-3-Clause（經 LICENSE 檔核實）[^vocbench-license]。
4. **OntoPortal 星數極低但影響力大**：其 GitHub 組織專案星數僅個位數[^ontoportal-home]，這是因為 BioPortal／AgroPortal 等**分支眾多、個別倉庫分散**，不代表專案不重要。此一主題屬利基方向，低星專案仍具報告價值。
5. **OpenMetadata 的辨析最易誤導**：它確實有 SPARQL 端點與 SKOS 詞彙表，表面很像答案；但文件一再強調「KG 是衍生的索引、非真實來源」，**它自建 KG 而非整合外部 SPARQL**，必須明確排除[^om-kg]。
6. **數據時效**：星數為報告撰寫時（2026-12-06）之近似快照；部分專案（Amundsen 2026-09、OntoWiki 2024-06、Wikibase SPARQL 服務遷移 QLever）狀態正在變動，引用時應注意時序。

---

## 十、結論

- **在「僅以 glossary／ontology 為知識圖譜」的判準下，確實存在可用的開源方案。**
- **只讀瀏覽**：**Skosmos**（MIT，~269 星）是唯一以外部 SPARQL 端點為詞彙表唯一來源的代表；LodView、LodLive 為輔助瀏覽層。
- **可編輯治理**：**VocBench 3**（BSD-3-Clause）明確建議並支援外部三元組儲存（RDF4J Server／GraphDB），是編輯場景的主要答案。
- **本體典藏**：**OntoPortal／BioPortal**（BSD-2-Clause）把本體存於外部三元組儲存並曝露 SPARQL。
- **反面案例**：OpenMetadata、DataHub、Apache Atlas、Amundsen、iQvoc、TemaTres、WebProtégé、Wikibase **皆自建詞彙表儲存**，不符合上述判準；其中 OpenMetadata 因具 SPARQL 端點最易被誤判，但其 KG 為自家資料庫的投影，方向相反。
- 一句話總結：**若你的詞彙表已經住在某個 SPARQL 端點裡，Skosmos（讀）與 VocBench 3（寫）是目前最貼近「不自建 KG」的開源答案。**

---

## 參考文獻

[^sparql-spec]: W3C. (2013, March 21). SPARQL 1.1 Query Language. Retrieved 2026-12-06, from https://www.w3.org/TR/sparql11-query/

[^skos-spec]: W3C. (2009, August 18). SKOS Simple Knowledge Organization System Reference. Retrieved 2026-12-06, from https://www.w3.org/TR/skos-reference/

[^skosmos]: National Library of Finland. (n.d.). Skosmos: Thesaurus and controlled vocabulary browser using SKOS and SPARQL [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/NatLibFi/Skosmos

[^lodview]: LodLive. (n.d.). LodView: RDF dereferencing and HTML publishing for Linked Data [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/LodLive/LodView

[^lodlive]: LodLive. (n.d.). LodLive: RDF navigator based on SPARQL endpoints [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/LodLive/LodLive

[^vocbench-doc]: ART Research Group, University of Rome Tor Vergata, & Publications Office of the European Union. (n.d.). VocBench 3 documentation. Retrieved 2026-12-06, from https://vocbench.uniroma2.it/doc

[^vocbench-sys]: ART Research Group, University of Rome Tor Vergata. (n.d.). VocBench 3 system administration manual: Separate triple store. Retrieved 2026-12-06, from https://vocbench.uniroma2.it/doc/sys

[^vocbench-license]: ART Research Group, University of Rome Tor Vergata. (2018). VocBench 3 license (BSD 3-Clause). Bitbucket. Retrieved 2026-12-06, from https://bitbucket.org/art-uniroma2/vocbench3/raw/master/LICENSE

[^ontowiki]: AKSW. (n.d.). OntoWiki: A semantic data wiki [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/AKSW/OntoWiki

[^ontoportal-home]: OntoPortal Alliance. (n.d.). OntoPortal: Open-source software stack for building ontology repositories. Retrieved 2026-12-06, from https://ontoportal.org/

[^ontoportal-sparql]: OntoPortal Alliance. (n.d.). OntoPortal administration guide: Reference SPARQL endpoint. Retrieved 2026-12-06, from https://ontoportal.github.io/documentation/administration-guide/management/reference_sparql_endpoint

[^drupal-glossary]: Drupal Community. (n.d.). Smart Glossary (Drupal module). Retrieved 2026-12-06, from https://www.drupal.org/project/smart_glossary

[^om-kg]: OpenMetadata. (n.d.). Knowledge graph and ontology: SPARQL over the OpenMetadata knowledge graph. Retrieved 2026-12-06, from https://docs.open-metadata.org/v2.1.x/how-to-guides/ontology/knowledge-graph

[^datahub-rdf]: DataHub Project. (n.d.). RDF ingestion source: SKOS/OWL glossary import. Retrieved 2026-12-06, from https://docs.datahub.com/docs/generated/ingestion/sources/rdf

[^atlas-glossary]: Apache Software Foundation. (n.d.). Apache Atlas glossary. Retrieved 2026-12-06, from https://atlas.apache.org/2.0.0/Glossary.html

[^amundsen]: Amundsen. (n.d.). Amundsen: Data discovery and metadata engine [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/amundsen-io/amundsen

[^iqvoc]: innoQ. (n.d.). iQvoc: SKOS thesaurus management [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc

[^tematres]: TemaTres. (n.d.). TemaTres Vocabulary Server [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/tematres/TemaTres-Vocabulary-Server

[^webprotege]: Protege Project. (n.d.). WebProtégé [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/protegeproject/webprotege

[^wikibase]: Wikimedia. (n.d.). Wikibase MediaWiki extension [Computer software]. GitHub. Retrieved 2026-12-06, from https://github.com/wikimedia/mediawiki-extensions-Wikibase

[^topbraid]: TopQuadrant. (n.d.). EDG business glossaries. Retrieved 2026-12-06, from https://docs.topquadrant.com/8.5/quick_start_guides/edg_business_glossaries/index.html

[^dataworld]: data.world. (n.d.). SPARQLing data.world. Retrieved 2026-12-06, from https://docs.data.world/en/114334-sparqling-data-world.html

[^metaphactory]: metaphacts. (n.d.). Knowledge graph management. Retrieved 2026-12-06, from https://help.metaphacts.com/resource/Help:KnowledgeGraphManagement

[^stardog]: Stardog. (n.d.). The Stardog platform. Retrieved 2026-12-06, from https://www.stardog.com/platform/
