# FOSS OWL 本體編輯器調查

## 摘要

OWL（Web Ontology Language）是 W3C 制訂的語意網本體描述語言，用於形式化地表達概念、屬性、個體之間的邏輯關係。編輯 OWL 本體需要專門的工具，本文調查目前市場上以自由及開放原始碼軟體（FOSS）授權釋出的 OWL 編輯器，並以授權條款、桌面或網頁形式、維護狀態（最近發布與提交時間）與 GitHub 星數作為評估依據。

調查結論如下：**Protégé Desktop** 與 **WebProtégé** 仍是 FOSS OWL 編輯器的黃金標準，分別由史丹佛大學維護、採 BSD 2-Clause 授權；**VocBench 3** 是另一個成熟且活躍的網頁協作平台，採 BSD 3-Clause 授權；**OWLGrEd** 提供 UML 風格的圖形化 OWL 2 編輯，其網頁版採 MIT 授權且近期仍持續更新；若偏好現代程式碼導向工作流，2025–2026 年出現的 **Ontosphere**、**Mentor for VSCode**、**Amethyst Ontology Editor**、**ProtegeDesk**、**OntoCode Studio** 等新專案值得關注，但多數仍屬早期階段。其餘傳統工具（SWOOP、NeOn Toolkit、MoKi）已停止維護或無法取得 FOSS 版本，TopBraid Composer 與 Fluent Editor 則為商業軟體，不符合 FOSS 條件。

## 背景：OWL 與本體編輯器

OWL 是 W3C 的語意網標準，用以撰寫本體（ontology），即一組形式化的概念、屬性、個體與邏輯公理，讓機器能進行推論[^owl-w3c]。相較於單純的 RDF 資料，OWL 提供描述邏輯（Description Logic）層次的表達能力，常搭配 HermiT、ELK、Konclude 等推論器檢查一致性與分類[^owl-w3c]。

本體編輯器的任務是讓使用者能建立、瀏覽、修改 OWL 檔案（常見序列化格式包括 RDF/XML、Turtle、OWL/XML、Functional Syntax、Manchester Syntax），整合推論器、執行 SPARQL 查詢，並提供圖形化檢視。以下依工具類型分類介紹。

## 主要 FOSS OWL 編輯器

### Protégé Desktop

- **授權**：BSD 2-Clause（SPDX：`BSD-2-Clause`），由史丹佛大學與 musen-lab 維護[^protege-license][^protege-wiki]。
- **形式**：桌面應用程式（Java/Swing），跨平台[^protege-site]。
- **維護狀態**：最新穩定版 **5.6.9**（2026-03-07），另有 **6.0.0-alpha-1**（2026-09-28，OWL API 5 升級）預覽版[^protege-releases]；GitHub 主倉庫 `protegeproject/protege` 約 **1,700 星**，最近提交 2026-09-23[^protege-gh]。
- **特色**：事實上的標準 OWL 2 編輯器，內建 HermiT、ELK 等推論器，擁有龐大的外掛架構（含 OBO 本體支援與數百個外掛）[^protege-site]。

### WebProtégé

- **授權**：BSD 2-Clause[^webprotege-license]。
- **形式**：網頁應用程式，可自架（Docker）或使用史丹佛託管實例[^webprotege-site]。
- **維護狀態**：最新版 **4.0.2**（2026-07-31），4.0.0 為 2026-07-02 的大改寫（加入實體標記、查詢檢視、視覺化、批次編輯）[^webprotege-releases]；GitHub `protegeproject/webprotege` 約 **826 星**，最近提交 2026-07-28[^webprotege-gh]。
- **特色**：協作式本體開發，支援 OWL 2 與 OBO、完整變更追蹤與版本歷史、權限分享、討論串，以及可自訂 UI；世界衛生組織的 ICD-11 即使用此工具開發[^webprotege-site]。

### VocBench 3

- **授權**：BSD 3-Clause，原始碼託管於 Bitbucket（非 GitHub）[^vocbench-license][^vocbench-bb]。
- **形式**：網頁平台（Java/JSF），建立在 Semantic Turkey 之上[^vocbench-site]。
- **維護狀態**：最新穩定版 **15.1.0**（2026-03-12），另有 15.2.0-RC.1（2026-10-12）[^vocbench-tags]。
- **特色**：多語協作平台，同時支援 OWL 本體、SKOS(/XL) 詞庫、OntoLex-lemon 詞彙表與一般 RDF 資料集編輯，最初由羅馬第二大學 ART 團隊開發，並由歐盟計畫資助[^vocbench-site][^vocbench-history]。

### OWLGrEd

- **授權**：網頁版採 MIT 授權（`LUMII-Syslab/owlgred`）[^owlgred-license]；桌面版（v1.6.11）為免費軟體（「free for any use」），無明確開源授權檔[^owlgred-getstarted]。
- **形式**：桌面版與網頁版（OWLGrEd Playground，可自架）[^owlgred-site]。
- **維護狀態**：網頁版最新標籤 **v0.6.2**（2026-09-14），GitHub 最近提交 2026-12-16，共 2,223 次提交，但星數為 **0 星**[^owlgred-gh]；桌面版 1.6.11 於官網提供下載[^owlgred-getstarted]。
- **特色**：以 UML 風格圖形化表示 OWL 2——OWL 類別畫成 UML 類別（黃色節點）、資料屬性為類別屬性、物件屬性為關聯線、個體為紫色節點，並支援基數限制、等價／互斥類別、`some`／`only`／`exactly` 限制等；可匯入匯出 OWL 與 SVG，桌面版另有 Protégé 外掛[^owlgred-site]。

### Ontosphere

- **授權**：Apache 2.0[^ontosphere-gh]。
- **形式**：瀏覽器端（TypeScript），無後端、全在客戶端執行[^ontosphere-gh]。
- **維護狀態**：GitHub `ThHanke/ontosphere` 約 **283 星**，最近推送 2026-11-23，建立於 2025-09[^ontosphere-gh]。
- **特色**：RDF/OWL 知識圖譜編輯器，支援畫布上撰寫節點與邊、以 WebAssembly 執行的 Konclude 完整 OWL 2 DL 推論、SHACL 驗證、MCP／AI 整合[^ontosphere-gh]。

### Mentor for VSCode

- **授權**：GPL v3[^mentor-gh]。
- **形式**：VS Code 擴充套件，亦可於 vscode.dev 瀏覽器版使用[^mentor-gh]。
- **維護狀態**：GitHub `faubulous/mentor-vscode` 約 **58 星**，市集安裝數約 4,773，最新版 0.7.1（2026-12 仍活躍）[^mentor-gh][^mentor-marketplace]。
- **特色**：工作區索引、RDFS／OWL／SHACL／SKOS 定義樹、Turtle／TriG／RDF/XML／SPARQL／N-Triples／N3 語法高亮、SHACL 驗證、跨檔案 IRI 重構、內建三元組儲存以執行 SPARQL 查詢、互動式 notebook[^mentor-gh]。

### Amethyst Ontology Editor

- **授權**：MIT[^amethyst-gh]。
- **形式**：網頁版，單一 Docker 容器，SQLite／PostgreSQL[^amethyst-gh]。
- **維護狀態**：GitHub `eljeffeg/amethyst-ontology-editor` 約 **19 星**，最近推送 2026-09-03，建立於 2026-06[^amethyst-gh]。
- **特色**：輕量協作的 OWL 2 編輯器，支援類別、屬性、個體、SWRL 規則、分支與合併、SPARQL、互動圖形檢視與 AI 助理[^amethyst-gh]。

### ProtegeDesk

- **授權**：MIT[^protegedesk-gh]。
- **形式**：網頁版（Next.js、React Flow）[^protegedesk-gh]。
- **維護狀態**：GitHub `aadorian/ProtegeDesk` 約 **14 星**，最近推送 2026-06-28，最早提交 2025-12，尚在 MVP（v0.2.0）階段[^protegedesk-gh]。
- **特色**：公理編輯器、階層視覺化、Turtle／RDF/XML／OWL/XML／N-Triples 多格式、客戶端推論、LLM 生成本體[^protegedesk-gh]。

### OntoCode Studio

- **授權**：MIT[^ontocode-gh]。
- **形式**：微服務架構，提供網頁、桌面（Electron）與 VS Code 擴充套件[^ontocode-gh]。
- **維護狀態**：GitHub `The-Self-Research-Institute/ontocode` 約 **8 星**，建立於 2025-11，2026-12-18 當日仍有推送，非常活躍但很新[^ontocode-gh]。
- **特色**：六種序列化格式、HermiT／ELK／JFact 推論、即時協作、SPARQL、SWRL、外掛系統[^ontocode-gh]。

### Ontor

- **授權**：GPL v3[^ontor-gh]。
- **形式**：Python 程式庫（基於 Owlready2），非圖形介面[^ontor-gh]。
- **維護狀態**：GitHub `felixocker/ontor` 約 **34 星**，最近推送 2023-03-04，已不活躍[^ontor-gh]。
- **特色**：以程式方式建立、載入、儲存本體，新增／刪除類別、屬性、實例、關係、限制與一般類別公理，並支援推論與視覺化[^ontor-gh]。

### 其他相關 FOSS 工具

- **Chowlk**（Apache 2.0，`oeg-upm/Chowlk` 約 50 星，2026 仍活躍）：將 draw.io 的 UML 風格圖轉換為 OWL 程式碼，另有網頁服務與 Docker[^chowlk-gh]。
- **WebVOWL**（MIT，`VisualDataWeb/WebVOWL` 約 1,100 星，最近提交 2026-06-04）：OWL 視覺化（VOWL 標記法），僅供檢視，非編輯器；搭配的 `OWL2VOWL` 約 157 星、MIT[^webvowl-gh][^cindy-report]。
- **OWLTools**（BSD 3-Clause，`owlcollab/owltools` 約 116 星）：命令列 OWL 工具組，廣泛用於生物本體[^cindy-report]。
- **Noctua**（BSD 3-Clause，`geneontology/noctua` 約 45 星，最近推送 2026-12-03）：針對 Gene Ontology 的圖形化 GO-CAM 編輯平台，屬領域專用[^noctua-gh]。
- **Carapace**（GPL v3，`sellsol/carapace` 約 19 星，最近推送 2026-10-10）：客戶端 Turtle 編輯器，具即時圖形視覺化與 OWL 實體辨識，屬部分 OWL 支援[^carapace-gh]。
- **OntoGraf**：Protégé 內建的互動式 OWL 關係視覺化外掛，約 24 星[^cindy-report]。

## 已停滯、非 FOSS 或不符合條件的工具

| 工具 | 狀態 |
|---|---|
| SWOOP | 原為馬里蘭大學 MINDSWAP 的開源專案，最後版本約 2008 年，已廢棄[^cindy-report] |
| NeOn Toolkit | Eclipse 架構開源本體編輯器，最後版本約 2.4.x、約 2010–2012 年間停止維護，官網已無活躍內容[^cindy-report] |
| MoKi | FBK 的 wiki 式協作本體建模工具，已無公開活躍倉庫、開發停滯[^cindy-report] |
| TopBraid Composer | 商業軟體（現稱 TQ Data Foundation），僅曾有功能受限的免費版，不符合 FOSS 定義[^cindy-report] |
| Fluent Editor | 商業軟體（Cognitum），非 FOSS[^cindy-report] |
| OntoStudio | 商業軟體（原 ontoprise），非 FOSS[^cindy-report] |

## 比較表

| 工具 | 授權（SPDX） | 形式 | 活躍維護 | 最新版本／日期 | GitHub 星數 |
|---|---|---|---|---|---|
| Protégé Desktop | BSD-2-Clause | 桌面（Java） | 是 | 5.6.9／2026-03-07 | ~1,700 |
| WebProtégé | BSD-2-Clause | 網頁 | 是 | 4.0.2／2026-07-31 | ~826 |
| VocBench 3 | BSD-3-Clause | 網頁 | 是 | 15.1.0／2026-03-12 | 無官方 GitHub（Bitbucket） |
| OWLGrEd | 網頁版 MIT／桌面版免費軟體 | 桌面＋網頁 | 是 | 網頁版 v0.6.2／2026-09-14；桌面版 1.6.11 | 0 |
| Ontosphere | Apache-2.0 | 網頁（客戶端） | 是 | 最近推送 2026-11-23 | ~283 |
| Mentor for VSCode | GPL-3.0 | VS Code 擴充 | 是 | 0.7.1／2026-12 | ~58 |
| Amethyst Ontology Editor | MIT | 網頁（Docker） | 是 | 最近推送 2026-09-03 | ~19 |
| ProtegeDesk | MIT | 網頁 | 是（MVP） | 最近推送 2026-06-28 | ~14 |
| OntoCode Studio | MIT | 網頁／桌面／VSCode | 是 | 最近推送 2026-12-18 | ~8 |
| Ontor | GPL-3.0 | Python 程式庫 | 否 | 最近推送 2023-03-04 | ~34 |
| Chowlk | Apache-2.0 | 網頁／CLI（繪圖轉 OWL） | 是 | 2026 活躍 | ~50 |
| WebVOWL | MIT | 網頁（僅檢視） | 是 | 最近提交 2026-06-04 | ~1,100 |

## 選擇建議

- **通用、成熟、功能最完整**：選 Protégé Desktop（桌面）或 WebProtégé（協作、免安裝）[^protege-site][^webprotege-site]。
- **需要多語 SKOS 詞庫與 OWL 並行管理、網頁協作**：選 VocBench 3[^vocbench-site]。
- **偏好 UML 風格圖形化建模**：選 OWLGrEd[^owlgred-site]。
- **偏好程式碼編輯器與 Git 工作流**：選 Mentor for VSCode[^mentor-gh]。
- **想要無後端、瀏覽器內執行的現代編輯器**：可評估 Ontosphere[^ontosphere-gh]。
- **新專案（Amethyst、ProtegeDesk、OntoCode Studio）**：功能描述完整但星數低、歷史短，採用前應先在小規模本體上驗證穩定性與長期維護風險[^amethyst-gh][^protegedesk-gh][^ontocode-gh]。

## 參考文獻

[^owl-w3c]: W3C. (n.d.). OWL Web Ontology Language overview. Retrieved 2026-12-18, from https://www.w3.org/TR/owl-features/
[^protege-license]: Stanford University. (n.d.). Protege license. Retrieved 2026-12-18, from https://github.com/protegeproject/protege/blob/master/license.txt
[^protege-wiki]: Wikipedia. (n.d.). Protégé (software). Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Prot%C3%A9g%C3%A9_(software)
[^protege-site]: Stanford University. (n.d.). Protégé. Retrieved 2026-12-18, from https://protege.stanford.edu/
[^protege-releases]: protegeproject. (2026, September 28). Releases. Retrieved 2026-12-18, from https://github.com/protegeproject/protege-distribution/releases
[^protege-gh]: protegeproject. (n.d.). protege. Retrieved 2026-12-18, from https://github.com/protegeproject/protege
[^webprotege-license]: Stanford University. (n.d.). WebProtege license. Retrieved 2026-12-18, from https://github.com/protegeproject/webprotege/blob/master/license.txt
[^webprotege-site]: Stanford University. (n.d.). WebProtégé. Retrieved 2026-12-18, from https://webprotege.stanford.edu/
[^webprotege-releases]: protegeproject. (2026, July 31). WebProtege releases. Retrieved 2026-12-18, from https://github.com/protegeproject/webprotege/releases
[^webprotege-gh]: protegeproject. (n.d.). webprotege. Retrieved 2026-12-18, from https://github.com/protegeproject/webprotege
[^vocbench-license]: ART Group, University of Rome Tor Vergata. (n.d.). VocBench 3 license. Retrieved 2026-12-18, from https://bitbucket.org/art-uniroma2/vocbench3/raw/master/LICENSE
[^vocbench-bb]: ART Group, University of Rome Tor Vergata. (n.d.). VocBench 3. Retrieved 2026-12-18, from https://bitbucket.org/art-uniroma2/vocbench3
[^vocbench-site]: ART Group, University of Rome Tor Vergata. (n.d.). VocBench. Retrieved 2026-12-18, from https://vocbench.uniroma2.it
[^vocbench-history]: ART Group, University of Rome Tor Vergata. (n.d.). History. Retrieved 2026-12-18, from https://vocbench.uniroma2.it/doc/history.jsf
[^vocbench-tags]: ART Group, University of Rome Tor Vergata. (n.d.). Downloads. Retrieved 2026-12-18, from https://vocbench.uniroma2.it/downloads
[^owlgred-license]: Institute of Mathematics and Computer Science, University of Latvia. (n.d.). OWLGrEd license. Retrieved 2026-12-18, from https://github.com/LUMII-Syslab/owlgred/blob/development/LICENSE
[^owlgred-getstarted]: Institute of Mathematics and Computer Science, University of Latvia. (n.d.). Get started. Retrieved 2026-12-18, from https://owlgred.lumii.lv/get_started
[^owlgred-site]: Institute of Mathematics and Computer Science, University of Latvia. (n.d.). OWLGrEd. Retrieved 2026-12-18, from https://owlgred.lumii.lv/
[^owlgred-gh]: LUMII-Syslab. (n.d.). owlgred. Retrieved 2026-12-18, from https://github.com/LUMII-Syslab/owlgred
[^ontosphere-gh]: ThHanke. (n.d.). ontosphere. Retrieved 2026-12-18, from https://github.com/ThHanke/ontosphere
[^mentor-gh]: faubulous. (n.d.). mentor-vscode. Retrieved 2026-12-18, from https://github.com/faubulous/mentor-vscode
[^mentor-marketplace]: faubulous. (n.d.). Mentor for VSCode. Retrieved 2026-12-18, from https://marketplace.visualstudio.com/items?itemName=faubulous.mentor
[^amethyst-gh]: eljeffeg. (n.d.). amethyst-ontology-editor. Retrieved 2026-12-18, from https://github.com/eljeffeg/amethyst-ontology-editor
[^protegedesk-gh]: aadorian. (n.d.). ProtegeDesk. Retrieved 2026-12-18, from https://github.com/aadorian/ProtegeDesk
[^ontocode-gh]: The-Self-Research-Institute. (n.d.). ontocode. Retrieved 2026-12-18, from https://github.com/The-Self-Research-Institute/ontocode
[^ontor-gh]: felixocker. (n.d.). ontor. Retrieved 2026-12-18, from https://github.com/felixocker/ontor
[^chowlk-gh]: oeg-upm. (n.d.). Chowlk. Retrieved 2026-12-18, from https://github.com/oeg-upm/Chowlk
[^webvowl-gh]: VisualDataWeb. (n.d.). WebVOWL. Retrieved 2026-12-18, from https://github.com/VisualDataWeb/WebVOWL
[^noctua-gh]: geneontology. (n.d.). noctua. Retrieved 2026-12-18, from https://github.com/geneontology/noctua
[^carapace-gh]: sellsol. (n.d.). carapace. Retrieved 2026-12-18, from https://github.com/sellsol/carapace
[^cindy-report]: 本報告之交叉檢視（GitHub topic 搜尋與專案 API 查詢）綜合結果，來源包含 https://github.com/protegeproject/protege、https://github.com/protegeproject/webprotege、https://github.com/protegeproject/ontograf、https://github.com/VisualDataWeb/WebVOWL、https://github.com/VisualDataWeb/OWL2VOWL、https://github.com/oeg-upm/Chowlk、https://github.com/owlcollab/owltools、https://github.com/faubulous/mentor-vscode、https://github.com/ncbo/bioportal_web_ui 等。Retrieved 2026-12-18.
