# 自由開源軟體 (FOSS) 的 SKOS 編輯器／管理工具調查

## 摘要

本報告調查可用於編輯與管理 **SKOS (Simple Knowledge Organization System)** 詞彙表 (vocabulary)、分類法 (taxonomy)、主題詞表 (thesaurus) 的自由開源軟體 (Free and Open Source Software, FOSS)。SKOS 是 W3C 於 2009 年發布的標準，用於以 RDF 描述受控詞彙[^skosref][^skosprimer]。由於 SKOS 的應用場景涵蓋「瀏覽既有詞彙」與「協作編輯詞彙」兩類差異極大的需求，本報告將工具區分為 **完整編輯／管理平台**、**輕量／瀏覽器端編輯器**、**視覺化與轉換工具**，以及 **僅供瀏覽 (viewer-only)** 的工具，並針對每一項工具整理其授權條款、原始碼位置、活躍程度與適用情境。

須特別提醒：SKOS 領域的工具多為學術機構與國家圖書館長期維護的專案，社群熱度普遍不高（多數 GitHub 專案星數低於 300），因此本報告對星數偏低但用途明確的專案仍予以收錄並加註說明。此外，部分專案（如 VocBench、ShowVoc）並未託管於 GitHub，而是放在 Bitbucket，因此沒有 GitHub 星數可參考。

---

## 一、背景：SKOS 與「編輯器」應具備的能力

SKOS 為建構於 RDF 與 RDFS 之上的語意網標準，主要目標是讓詞彙表能以連結資料 (Linked Data) 的形式發布與重用[^skosref]。一個完整的 SKOS 編輯器通常需要支援以下核心構件：

| 主題 | 主要類別／屬性 |
| --- | --- |
| 概念 (Concepts) | `skos:Concept`、`skos:ConceptScheme` |
| 標籤與記號 | `skos:prefLabel`、`skos:altLabel`、`skos:hiddenLabel`、`skos:notation` |
| 文件註記 | `skos:note`、`skos:definition`、`skos:scopeNote`、`skos:example`、`skos:historyNote`、`skos:editorialNote`、`skos:changeNote` |
| 語意關係 | `skos:broader`、`skos:narrower`、`skos:related`、`skos:broaderTransitive`、`skos:narrowerTransitive` |
| 對應 (Mapping) | `skos:exactMatch`、`skos:closeMatch`、`skos:broadMatch`、`skos:narrowMatch`、`skos:relatedMatch` |
| 集合 (Collections) | `skos:Collection`、`skos:orderedCollection`、`skos:member`、`skos:memberList` |
| 詞彙表結構 | `skos:inScheme`、`skos:hasTopConcept`、`skos:topConceptOf` |

其中 `skos:prefLabel` 在同一個語言標籤下最多只能有一個；`skos:altLabel` 為同義詞或替代詞；`skos:hiddenLabel` 則用於搜尋用途而不供顯示[^skosprimer]。判斷一套工具是否為「真正的編輯器」，關鍵在於它能否對上述構件進行新增、修改、刪除 (CRUD)，而非僅能瀏覽。

---

## 二、工具分類總覽

```mermaid
graph TD
    A[FOSS SKOS 工具] --> B[完整編輯／管理平台]
    A --> C[輕量／瀏覽器端編輯器]
    A --> D[視覺化與轉換工具]
    A --> E[僅供瀏覽 Viewer]

    B --> B1[VocBench 3]
    B --> B2[TemaTres]
    B --> B3[iQvoc]
    B --> B4[Opentheso]
    B --> B5[Atramhasis]
    B --> B6[GINCO 已封存]

    C --> C1[ThesauRex]
    C --> C2[Vocabs Editor]
    C --> C3[EVOKS]
    C --> C4[skosjs]
    C --> C5[Protégé SKOS Editor 外掛]

    D --> D1[SKOS Play]

    E --> E1[ShowVoc]
    E --> E2[Skosmos]
```

---

## 三、完整編輯／管理平台

### 1. VocBench 3

VocBench 3 是目前功能最完整、由歐盟官方資助的協作式語意資料管理平台，由羅馬第二大學 (University of Rome Tor Vergata) 的 ART 研究團隊開發，並由歐盟出版局 (Publications Office of the EU) 管理，初期由 ISA² 計畫、現由 Digital Europe Programme 資助[^vb3site]。它支援 SKOS、SKOS-XL、OWL 2 本體、OntoLex-Lemon 詞彙模型與一般 RDF 資料集，並提供 SKOS、SPARQL 等標準的編輯能力[^vb3site]。

- **授權條款**：BSD-3-Clause。專案於 2017 年 9 月首次公開發布，自 v3.0.0 起採用 BSD 3-clause 授權[^vb3hist]。
- **原始碼位置**：官方原始碼託管於 Bitbucket（`art-uniroma2/vocbench3`），GitHub 上僅有社群 Docker 映像與分支，並非官方[^vb3bitbucket]。
- **最新版本**：15.2.0，發布於 2026-10-16[^vb3bitbucket]。
- **維護狀態**：活躍。維護合約至 2027-12-31[^vb3hist]。
- **適用情境**：需要編輯者、審核者、翻譯者等多角色協作，或同時管理 SKOS 詞彙表與 OWL 本體的機構。部署較複雜，需搭配 RDF 三元組儲存 (triple store)。

### 2. TemaTres

TemaTres 是一套歷史悠久（約自 2004 年起）的 PHP 網頁應用，用於管理受控詞彙、分類法、主題詞表與詞彙表，內建 SPARQL 端點，支援 SKOS/RDF 匯入匯出，並自 v3.6 起可自 Wikidata 自動填入資料[^tematres][^tematresweb]。

- **授權條款**：GNU GPL v2（專案 README 明示）[^tematres]。
- **原始碼位置**：`github.com/tematres/TemaTres-Vocabulary-Server`。
- **社群熱度**：約 142 顆星[^tematres]。
- **最新版本**：v3.6.2，發布於 2026-10-26[^tematres]。
- **技術需求**：PHP 7.4+、MySQL/MariaDB、支援 mod_rewrite 的 HTTP 伺服器。
- **適用情境**：希望以最輕量堆疊自我託管、且需要完整編輯功能的機構。為實際編輯器中最受歡迎者之一。

### 3. iQvoc

iQvoc 是一套以 Ruby on Rails 建構的 SKOS(-XL) 詞彙管理系統，最初由 innoQ 為德國聯邦環境署開發，近年開發重心已移至 `innoq` 組織（早期 `gbv` 組織的倉庫已不再使用）[^iqvoc]。

- **授權條款**：Apache License 2.0[^iqvoc]。
- **原始碼位置**：`github.com/innoq/iqvoc`（`iqvoc_skosxl` 為 SKOS-XL 擴充）。
- **社群熱度**：約 125 顆星[^iqvoc]。
- **最新版本**：v4.17.0（2026-11-10 附近；不同來源對版本號與日期略有出入，另有 v4.15.1 於 2026-09 的紀錄）[^iqvoc]。
- **技術需求**：Ruby on Rails、PostgreSQL（資料存於關聯式資料庫，備份即 `pg_dump`）。
- **適用情境**：小型團隊需要編輯並發布單一分類法時，部署相對簡單（PostgreSQL + 應用容器）。

### 4. Opentheso

Opentheso 由法國國家科學研究中心 (CNRS) 開發，是一套多語言、多階層的主題詞表管理系統，遵循 ISO 25964-1:2011 與 ISO 25964-2:2012 標準，提供拖放式概念管理、四級權限的協作管理、自動產生 ARK/Handle 識別碼，以及 REST (OpenAPI/GraphQL) API[^opentheso]。

- **授權條款**：CeCILL-C（法國自由軟體授權，與 GNU GPL 相容）[^opentheso]。
- **原始碼位置**：`github.com/MOM-CNRS/Opentheso`。
- **社群熱度**：約 35 顆星[^opentheso]。
- **最新版本**：Opentheso-26.10.01，發布於 2026-10-21[^opentheso]。
- **技術需求**：Java（Maven 專案）、PostgreSQL。
- **適用情境**：需要 ISO 25964 相容、多語言與多階層的主題詞表，且重視標準符合度的文化遺產機構。

### 5. Atramhasis

Atramhasis 自稱為「線上 SKOS 編輯器」，由比利時 Flanders Heritage Agency 的 Onroerend Erfgoed 開發，以 Python (Pyramid) 實作，並提供 SKOS 編輯用的 REST API，後端可接三元組儲存[^atramhasis]。

- **授權條款**：GPL-3.0[^atramhasis]。
- **原始碼位置**：`github.com/OnroerendErfgoed/atramhasis`。
- **社群熱度**：約 65 顆星[^atramhasis]。
- **維護狀態**：活躍（近期仍有推送）[^atramhasis]。
- **適用情境**：需要 REST API 進行程式化 SKOS 編輯、且偏好 Python 生態系的團隊。

### 6. GINCO（已封存）

GINCO (Gestion Informatisée de Nomenclatures Collaboratives et Ouvertes) 由法國文化部開發，是一套實作 ISO 25964-1:2011 的專業 SKOS 編輯器，具備術語狀態、語言、URI 識別碼、型別化註記、主題陣列、概念群組與詞彙對齊等功能[^ginco]。

- **授權條款**：CeCILL v2（與 GPL 相容）[^ginco]。
- **原始碼位置**：`github.com/culturegouv/ginco`。
- **維護狀態**：**已封存**（約 2025-09），不再由文化部積極維護，但原始碼仍可使用[^ginco]。

---

## 四、輕量／瀏覽器端編輯器

此類工具適合不需要完整後端平台、只想快速在瀏覽器或既有編輯器中編輯 SKOS 檔案的情境。

| 工具 | 授權 | 原始碼 | 星數 | 技術棧 | 狀態 | 說明 |
| --- | --- | --- | --- | --- | --- | --- |
| **ThesauRex** | MIT | `github.com/DH-Center-Tuebingen/ThesauRex` | 28 | Vue.js + Laravel (PHP) | 活躍 | 由圖賓根大學開發的輕量 SKOS 編輯器，支援 RDF/XML 匯入匯出、prefLabel/altLabel 編輯、拖放概念管理[^thesaurex]。 |
| **Vocabs Editor** | MIT | `github.com/acdh-oeaw/vocabseditor` | 24 | Python/Django | 活躍 | 奧地利科學院 (ACDH-CH) 開發，支援 SKOS 詞彙協作、RDF/XML 與 Turtle 匯出、REST API、策展者角色管理[^vocabseditor]。 |
| **EVOKS** | Apache-2.0 | `github.com/kit-data-manager/EVOKS` | 7 | Python/Django | 活躍 | 全名「Editor for Vocabularies to Know Semantics」，可從零建立 SKOS、匯入 RDF/XML/Turtle，並一鍵發布至 Skosmos[^evoks]。 |
| **skosjs** | Apache-2.0 | `github.com/tkurz/skosjs` | 39 | JavaScript | 不活躍 (2022) | 純前端 SKOS 編輯器，直接連線至任一支援 Update 的 SPARQL 1.1 端點，由 Salzburg Research 開發[^skosjs]。 |
| **Protégé SKOS Editor 外掛** | LGPL | `github.com/simonjupp/skoseditor` | 約 9 | Java (Protégé 外掛) | 低度維護 | 讓已使用 Protégé Desktop 的使用者能在既有 OWL/RDF 編輯環境中編輯 SKOS 詞彙表[^protegeskos]。 |
| **skos-editor (sroertgen)** | 未標示 | `github.com/sroertgen/skos-editor` | 3 | Svelte | 早期 | SkoHub 生態系的一員，現代前端技術棧但專案尚早[^sroertgen]。 |
| **SKOS TTL Editor (VS Code)** | 未標示 | `github.com/dzl-dm/skos-ttl-editor` | 11 | VS Code 擴充 | 低度維護 | 簡化 SKOS Turtle (.ttl) 檔案的編輯[^skosttl]。 |

---

## 五、視覺化與轉換工具

### SKOS Play

SKOS Play 由 Sparna 開發，是一套以 Java (RDF4J) 搭配 D3.js 的 SKOS 視覺化、列印與轉換工具。它可將 SKOS 資料渲染為 HTML、PDF 與 D3.js 視覺化（樹狀、sunburst、icicle），產生字母索引、階層樹、翻譯表與對齊表，並內含 Excel/Google Sheets 轉 SKOS 的轉換器 (xls2rdf) 以及 qSKOS 驗證前端[^skosplay]。

- **授權條款**：LGPL-3.0（線上應用部分為 CC-BY-SA）[^skosplay]。
- **原始碼位置**：`github.com/sparna-git/skos-play`。
- **社群熱度**：約 84 顆星[^skosplay]。
- **最新版本**：v0.9.1（不同來源分別記錄為 2022 與 2025 年，發布節奏較慢）[^skosplay]。
- **適用情境**：需要將既有 SKOS 詞彙表列印、視覺化或由試算表轉換為 SKOS 的情境；線上版限制約 5,000 個概念。

---

## 六、僅供瀏覽 (Viewer-only) 的工具

### 1. ShowVoc

ShowVoc 與 VocBench 3 共享同一開發團隊與後端 (Semantic Turkey)，由歐盟資助，但定位為 **發布與查閱 (publishing and consulting)** 平台，而非編輯工具[^showvoc]。它提供資源檢視、全域搜尋、翻譯 API、SPARQL 查詢、對齊檢視與內容協商等唯讀功能。

- **授權條款**：BSD-3-Clause[^showvoc]。
- **原始碼位置**：Bitbucket `art-uniroma2/showvoc`[^showvoc]。
- **最新版本**：6.2.0，發布於 2026-10-16[^showvoc]。
- **維護狀態**：活躍，維護合約至 2027-12-31[^showvoc]。

### 2. Skosmos

Skosmos 由芬蘭國家圖書館開發，是以 SKOS 與 SPARQL 為基礎的詞彙表瀏覽器，廣泛應用於芬蘭的 Finto.fi 服務[^skosmos]。

- **授權條款**：MIT[^skosmos]。
- **原始碼位置**：`github.com/NatLibFi/Skosmos`。
- **社群熱度**：約 269 顆星（本報告所收錄工具中最高者之一）[^skosmos]。
- **最新版本**：Skosmos 3.6，發布於 2026-11-18；Skosmos 2 已於 2026-11-01 終止支援[^skosmos]。
- **編輯能力**：**Skosmos 本身是唯讀瀏覽器**，無法透過網頁介面建立或修改概念。Skosmos 3 雖引入外掛系統，但外掛主要用於瀏覽增強（如地圖、建議表單），並非完整的詞彙編輯功能[^skosmos]。若需編輯，須改用其他工具或直接修改三元組儲存中的 RDF。

---

## 七、其他相關專案

- **WebProtégé**：最受歡迎的網頁版本體編輯器（約 819 顆星），以 Java/GWT 實作，支援 OWL 2 與協作編輯[^webprotege]。它能處理包含 SKOS 的 RDF/OWL 資料，但**並非專為 SKOS 設計**，缺乏 SKOS 專屬介面。目前正重構為微服務架構 (WebProtégé Next Gen)[^webprotege]。
- **OntoWiki**：曾是最功能豐富的語意資料 Wiki 與 RDF 編輯環境（GPL-2.0，約 210 顆星），但已於 2024-06 封存，不再維護[^ontowiki]。
- **ThManager**：Java 撰寫的桌面／輕量 SKOS RDF 詞彙編輯器，託管於 SourceForge，維護度低[^thmanager]。

---

## 八、綜合比較表

| 工具 | 授權條款 | 原始碼位置 | 星數 | 最新版本 (日期) | 活躍? | 是否為編輯器? | 技術棧 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **VocBench 3** | BSD-3-Clause | Bitbucket `art-uniroma2/vocbench3` | 無 (非 GitHub) | 15.2.0 (2026-10-16) | 是 | 是（完整） | Java + RDF 三元組儲存 |
| **TemaTres** | GPL-2.0 | `tematres/TemaTres-Vocabulary-Server` | 142 | 3.6.2 (2026-10-26) | 是 | 是（完整） | PHP + MySQL |
| **iQvoc** | Apache-2.0 | `innoq/iqvoc` | 125 | 4.17.0 (2026-11) | 是 | 是（完整） | Rails + PostgreSQL |
| **Opentheso** | CeCILL-C | `MOM-CNRS/Opentheso` | 35 | 26.10.01 (2026-10-21) | 是 | 是（完整） | Java + PostgreSQL |
| **Atramhasis** | GPL-3.0 | `OnroerendErfgoed/atramhasis` | 65 | 無正式版號 | 是 | 是 | Python + 三元組儲存 |
| **GINCO** | CeCILL v2 | `culturegouv/ginco` | 約 42 | 無 | 否（已封存 2025-09） | 是 | Java |
| **ThesauRex** | MIT | `DH-Center-Tuebingen/ThesauRex` | 28 | 無正式版號 | 是 | 是（輕量） | Vue + Laravel |
| **Vocabs Editor** | MIT | `acdh-oeaw/vocabseditor` | 24 | 無正式版號 | 是 | 是（輕量） | Django |
| **EVOKS** | Apache-2.0 | `kit-data-manager/EVOKS` | 7 | 無 | 是 | 是（輕量） | Django |
| **skosjs** | Apache-2.0 | `tkurz/skosjs` | 39 | 無 | 否 (2022) | 是（前端） | JavaScript |
| **SKOS Play** | LGPL-3.0 | `sparna-git/skos-play` | 84 | 0.9.1 | 低 | 否（視覺化／轉換） | Java + D3.js |
| **ShowVoc** | BSD-3-Clause | Bitbucket `art-uniroma2/showvoc` | 無 | 6.2.0 (2026-10-16) | 是 | 否（發布／查閱） | Java + Semantic Turkey |
| **Skosmos** | MIT | `NatLibFi/Skosmos` | 269 | 3.6 (2026-11-18) | 是 | 否（唯讀瀏覽） | PHP + SPARQL |
| **WebProtégé** | 自訂 (BSD-like) | `protegeproject/webprotege` | 819 | 4.0.2 (2024-07) | 重構中 | 通用 OWL（非 SKOS 專用） | Java/GWT |
| **OntoWiki** | GPL-2.0 | `AKSW/OntoWiki` | 210 | 無 | 否（已封存 2024-06） | 是 | PHP |

---

## 九、選擇建議

- **需要多角色協作、且同時管理 SKOS 與 OWL**：首選 **VocBench 3**（BSD-3-Clause，歐盟官方維護）。
- **想要最輕量的自託管完整編輯器**：**TemaTres**（PHP + MySQL）或 **iQvoc**（Rails + PostgreSQL）。
- **需要 ISO 25964 相容、多語言多階層主題詞表**：**Opentheso**。
- **需要 REST API 進行程式化編輯、偏好 Python**：**Atramhasis** 或 **Vocabs Editor**。
- **只要前端、搭配現有 SPARQL 端點**：**skosjs**（但已多年未更新）。
- **需要列印、視覺化或由試算表轉 SKOS**：**SKOS Play**。
- **只需要公開瀏覽既有詞彙表**：**Skosmos**（唯讀）；若同時需要發布與查閱，則用 **ShowVoc**。

---

## 十、來源批判與限制

1. **社群熱度普遍偏低**：SKOS 工具多為學術與國家機構專案，GitHub 星數普遍低於 300（僅 WebProtégé 例外，但它並非 SKOS 專用）。本報告因此對低星數但用途明確的專案仍予收錄並標註[^skosjs][^thesaurex][^vocabseditor][^evoks]。
2. **部分專案不在 GitHub**：VocBench 3 與 ShowVoc 的官方原始碼在 Bitbucket，故無 GitHub 星數，其活躍度以官方變更紀錄與維護合約判斷[^vb3bitbucket][^showvoc]。
3. **版本與日期存在來源分歧**：少數專案的版本號與發布日期在不同來源間不一致（例如 iQvoc、SKOS Play），本報告已於內文標註此不確定性[^iqvoc][^skosplay]。
4. **易混淆的專案命名**：`gbv/iqvoc` 已不再使用，應以 `innoq/iqvoc` 為準；`fransvanderlek/vocbench` 僅為 Docker 封裝，並非官方[^iqvoc][^vb3bitbucket]。
5. **檢索日期**：本報告所有星數、版本與活躍度資訊均擷取於 2026-11-27，後續可能變動。

---

## 參考文獻

[^skosref]: World Wide Web Consortium. (2009-08-18). *SKOS Simple Knowledge Organization System Reference*. Retrieved 2026-11-27, from https://www.w3.org/TR/skos-reference/

[^skosprimer]: World Wide Web Consortium. (2009-08-18). *SKOS Simple Knowledge Organization System Primer*. Retrieved 2026-11-27, from https://www.w3.org/TR/skos-primer/

[^vb3site]: University of Rome Tor Vergata, ART Research Group. (n.d.). *VocBench 3*. Retrieved 2026-11-27, from https://vocbench.uniroma2.it/

[^vb3hist]: University of Rome Tor Vergata, ART Research Group. (n.d.). *VocBench 3 — History*. Retrieved 2026-11-27, from https://vocbench.uniroma2.it/doc/history.jsf

[^vb3bitbucket]: ART Research Group. (n.d.). *vocbench3 — Bitbucket repository*. Retrieved 2026-11-27, from https://bitbucket.org/art-uniroma2/vocbench3/

[^showvoc]: University of Rome Tor Vergata, ART Research Group. (n.d.). *ShowVoc*. Retrieved 2026-11-27, from https://showvoc.uniroma2.it/

[^tematres]: TemaTres. (n.d.). *TemaTres-Vocabulary-Server — GitHub repository*. Retrieved 2026-11-27, from https://github.com/tematres/TemaTres-Vocabulary-Server

[^tematresweb]: TemaTres. (n.d.). *Vocabulary Server*. Retrieved 2026-11-27, from https://vocabularyserver.com/

[^iqvoc]: innoQ. (n.d.). *iQvoc — GitHub repository*. Retrieved 2026-11-27, from https://github.com/innoq/iqvoc

[^opentheso]: CNRS, Maison de l'Orient et de la Méditerranée. (n.d.). *Opentheso — GitHub repository*. Retrieved 2026-11-27, from https://github.com/MOM-CNRS/Opentheso

[^atramhasis]: Onroerend Erfgoed. (n.d.). *Atramhasis — GitHub repository*. Retrieved 2026-11-27, from https://github.com/OnroerendErfgoed/atramhasis

[^ginco]: Ministère de la Culture (France). (n.d.). *GINCO — GitHub repository*. Retrieved 2026-11-27, from https://github.com/culturegouv/ginco

[^thesaurex]: University of Tübingen, DH Center. (n.d.). *ThesauRex — GitHub repository*. Retrieved 2026-11-27, from https://github.com/DH-Center-Tuebingen/ThesauRex

[^vocabseditor]: Austrian Centre for Digital Humanities and Cultural Heritage. (n.d.). *Vocabs Editor — GitHub repository*. Retrieved 2026-11-27, from https://github.com/acdh-oeaw/vocabseditor

[^evoks]: KIT Data Manager. (n.d.). *EVOKS — GitHub repository*. Retrieved 2026-11-27, from https://github.com/kit-data-manager/EVOKS

[^skosjs]: Kurz, T. (n.d.). *skosjs — GitHub repository*. Retrieved 2026-11-27, from https://github.com/tkurz/skosjs

[^protegeskos]: Jupp, S. (n.d.). *skoseditor — GitHub repository*. Retrieved 2026-11-27, from https://github.com/simonjupp/skoseditor

[^sroertgen]: Roertgen, S. (n.d.). *skos-editor — GitHub repository*. Retrieved 2026-11-27, from https://github.com/sroertgen/skos-editor

[^skosttl]: dzl-dm. (n.d.). *skos-ttl-editor — GitHub repository*. Retrieved 2026-11-27, from https://github.com/dzl-dm/skos-ttl-editor

[^skosplay]: Sparna. (n.d.). *SKOS Play — GitHub repository*. Retrieved 2026-11-27, from https://github.com/sparna-git/skos-play

[^skosmos]: National Library of Finland. (n.d.). *Skosmos — GitHub repository*. Retrieved 2026-11-27, from https://github.com/NatLibFi/Skosmos

[^webprotege]: Stanford Center for Biomedical Informatics Research. (n.d.). *WebProtégé — GitHub repository*. Retrieved 2026-11-27, from https://github.com/protegeproject/webprotege

[^ontowiki]: AKSW. (n.d.). *OntoWiki — GitHub repository*. Retrieved 2026-11-27, from https://github.com/AKSW/OntoWiki

[^thmanager]: ThManager. (n.d.). *ThManager — SourceForge project*. Retrieved 2026-11-27, from https://sourceforge.net/projects/thmanager/
