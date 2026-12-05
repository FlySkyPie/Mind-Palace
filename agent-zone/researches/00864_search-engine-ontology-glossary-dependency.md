# 搜尋引擎是否也仰賴 Glossary／本體論基礎設施？——從 SKOS 到 LLM 資料治理的三波知識組織浪潮

## 摘要

本報告檢驗一個命題：當代圍繞大型語言模型（LLM）建立的資料治理體系，普遍要求建構「詞彙表（Glossary）」與本體論（Ontology），而這套需求在 2004 年前後已由 SKOS（Simple Knowledge Organization System，簡易知識組織系統）體系先行處理；SKOS 較靠近圖書館典藏、知識治理與本體論領域。問題是：**這是否暗示搜尋引擎這種早於 LLM 發展的體系，背後其實也仰賴 Glossary／本體論基礎設施的支撐？**

結論是：**是，而且這個依賴關係不僅存在，更是搜尋引擎自 1950 年代資訊檢索（Information Retrieval, IR）誕生以來從未中斷的核心工程前提。** LLM 時代的 Glossary 需求並非全新發明，而是同一種「詞彙控制」需求在第三個技術世代的重演。本報告以三個世代的知識組織系統（KOS, Knowledge Organization System）為主軸，逐層拆解其技術證據。

需要先修正一個事實：SKOS 並非單一「2004 年發布」的標準，其發展可追溯至 1997–2000 年的歐洲 DESIRE II 計畫，2002–2004 年由 SWAD-Europe 計畫產出第一批 SKOS Core 與 SKOS Mapping 規格，2004–2005 年由 W3C 接手，最終在 **2009 年 8 月 18 日**成為 W3C 正式推薦標準（W3C Recommendation）[^skos-wiki][^skos-w3c-rec]。換言之，問題中「2004 年」對應的是 SKOS 由 W3C 接手、尚未定案的階段，而非最終發布年。

---

## 1. 問題拆解：三個需要分別驗證的子命題

要回答原問題，必須先把隱含的推理鏈拆成三個可獨立驗證的子命題：

1. **子命題 A**：SKOS 真的是「圖書館／本體論」領域的產物嗎？還是它本來就被設計成跨越圖書館與 Web 社群的橋樑？
2. **子命題 B**：搜尋引擎在 LLM 出現之前，是否確實依賴 Glossary／本體論這類 KOS 基礎設施？
3. **子命題 C**：如果 A、B 成立，那麼 LLM 時代的詞彙表需求，是同一問題的延續，還是全新的需求？

下圖描繪本報告的整體論證結構：

```mermaid
graph TD
    A["子命題 A<br/>SKOS 的定位"] --> D["核心主張<br/>詞彙控制是搜尋與生成<br/>共通的底層需求"]
    B["子命題 B<br/>搜尋引擎的隱性依賴"] --> D
    C["子命題 C<br/>LLM 詞彙表需求"] --> D
    D --> E["結論：三波浪潮<br/>同一種基礎設施需求"]
```

---

## 2. 子命題 A：SKOS 是橋樑，不是圖書館的孤島

### 2.1 SKOS 的技術定位

SKOS 是 W3C 的正式推薦標準（2009-08-18），由 W3C Semantic Web Deployment Working Group 制定，主要編輯者為 Alistair Miles 與 Sean Bechhofer[^skos-wiki]。它建立在 RDF（Resource Resource Framework）與 RDFS 之上，用於表達詞庫（thesauri）、分類法（classification schemes）、主題標目（subject headings）、taxonomy、folksonomy 等任何形式的結構化受控詞彙[^skos-wiki][^skos-odi]。

SKOS 的核心設計目標，其規範文件《SKOS Reference》開宗明義寫道：

> 「The Simple Knowledge Organization System therefore aims to provide a bridge between different communities of practice within the library and information sciences involved in the design and application of knowledge organization systems.」
> （簡易知識組織系統因此旨在為圖書資訊科學中，參與知識組織系統設計與應用的不同實務社群之間，提供一座橋樑。）[^skos-ref]

W3C 在 2009 年發布時的公告更明確指出，SKOS「在知識組織系統（含詞庫、分類法、主題標目、taxonomy、folksonomy）的世界與 linked data 社群之間搭建了一座橋樑，使雙方都受益」[^skos-wiki-recv]。

### 2.2 關鍵事實：SKOS 明確對接 RDF／OWL，而非自限於圖書館

SKOS 的定位本身就是「跨域」的。維基百科（引述 SKOS 規範與相關文獻）指出：

- SKOS 以 RDF 為基礎，每個 SKOS 概念都是一個以 URI 識別的 RDF 資源[^skos-wiki]。
- SKOS 被設計成比 OWL（Web Ontology Language）「更簡單」——OWL 用來表達複雜的概念結構，但建構可用的網路本體論在專業、人力與成本上要求很高，許多情況下這種投入是多餘或不合需求的，於是 SKOS 成為更適切的選擇[^skos-wiki-sw]。
- SKOS 可「單獨使用，或與 OWL 這類形式化知識表示語言結合使用」[^skos-ref]。

因此，子命題 A 的答案是否定的：**SKOS 不是「比較靠近圖書館」的孤島標準，它從誕生第一天就是為了把圖書館既有的知識組織資產，搬進 Semantic Web／Linked Data 生態而設計的橋樑。** 問題中所觀察到的「靠近圖書館典藏、知識治理、本體論領域」是它的來源血統，而非它的應用邊界。

### 2.3 SKOS 的血統：一套早在 1970 年代就標準化的技術

SKOS 並非憑空出現，它有清楚的前身標準鏈：

| 標準 | 首次發布 | 內容 |
|---|---|---|
| ISO 2788 | 1974 | 單語詞庫的建立與發展指南（2011 年撤銷） |
| ISO 5964 | 1985 | 多語詞庫指南（2011 年撤銷） |
| ANSI/NISO Z39.19 | 1993（2005 修訂） | 單語受控詞彙的建構、格式與管理指南 |
| ISO 25964-1 | 2011-08 | 資訊檢索用詞庫，取代 ISO 2788 與 ISO 5964 |
| ISO 25964-2 | 2013-03 | 詞庫與其他詞彙類型的互通性 |

上述標準資訊見 ISO／NISO 相關頁面與百科整理[^iso2788][^iso25964][^niso-z3919]。

SKOS 與這套血統的關係是明示的：SKOS 的開發「同時納入 RDF 社群與圖書館社群的專家」，並「意圖讓依循 NISO Z39.19-2005 或 ISO 25964 等標準定義的詞庫能簡易地遷移」[^skos-wiki-thes]。SKOS 後設模型（metamodel）被描述為「與 ISO 25964-1 的資料模型大致相容」[^skos-ieko]。ISO 25964 本身也把 SKOS 列為相關標準，並指出「W3C 推薦標準 SKOS 在 Semantic Web 脈絡下與 ISO 25964 關係密切」[^skos-ieko]。

換言之，SKOS 是「1970 年代圖書館詞庫標準」與「2000 年代 Semantic Web」兩條技術線的交會點。這條血統鏈本身就證明了：**詞彙控制不是某一領域的偏門技術，而是跨越半個世紀、被反覆標準化的通用需求。**

---

## 3. 子命題 B：搜尋引擎從一開始就依賴 KOS 基礎設施

這是原問題真正的核心。答案是明確的「是」，而且可以分成「前知識圖譜時代」與「知識圖譜時代」兩個階段來檢視。

### 3.1 前知識圖譜時代：詞庫、同義詞環與查詢擴展

資訊檢索領域最早、最根本的問題是**詞彙不匹配問題（vocabulary mismatch problem）**：索引者與檢索者可能用不同的詞指涉同一個概念[^iso25964-intro]。解決方案就是受控詞彙：

- **同義詞環（synonym rings）**：把等同詞歸為一組（如「汽車／轎車／車輛」）。
- **查詢擴展（query expansion）**：檢索時自動加入同義詞、窄義詞、相關詞以提高召回率。
- **USE／UF、BT／NT／RT 關係**：詞庫以「使用／用於」、「廣義詞／窄義詞／相關詞」關係連結索引者與檢索者的詞彙[^thesaurus-ir]。

ISO 25964 的導言總結了這套邏輯：「如果索引者與檢索者都被引導針對同一概念選擇同一個詞，那麼相關文件就會被檢索出來。」[^iso25964-intro]

這套機制在早期的**布林檢索與倒排索引（inverted index）** 中即以「同義詞環或詞庫查找表」的形式實作：當使用者搜尋「automobile」，系統會查閱詞庫，同時比對含「car」或「vehicle」的文件[^controlled-vocab][^thesaurus-ir]。

歷史節點也支撐這一點：

- **1852 年**，Peter Mark Roget 出版《Thesaurus of English Words and Phrases》，以主題／分類方式組織詞彙，建立「詞庫即語意關聯網路」的模型[^roget]。
- **1950–60 年代**，IBM 的 Hans Peter Luhn 推動 KWIC 索引（1960）、SDI 選擇性資訊傳播（1958）等自動化資訊檢索技術，把詞庫從「寫作參考工具」轉型為「索引與檢索工具」[^luhn]。
- **1959 年**，DuPont 公司開發出第一個資訊檢索用詞庫；**1960 年**《Thesaurus of ASTIA Descriptors》、**1961 年**《Chemical Engineering Thesaurus》相繼出版；**1967 年**由 Engineers Joint Council 與美國國防部推出的《Thesaurus of Engineering and Scientific Terms》（TEST）確立了沿用至今的規則與慣例[^controlled-vocab][^thesaurus-ir]。
- **1898 年**，美國國會圖書館主題標目（LCSH）首次出版，作為書目控制的權威工具，負責一致性、同義詞控制、階層關係與聚集（collocation）[^lcsh]。

因此，在 Google 出現之前，搜尋／檢索體系就已經深度依賴詞庫這類 KOS。**搜尋引擎不是「後來才需要」詞彙表，它是在詞彙表的基礎上被建造出來的。**

### 3.2 知識圖譜時代：實體化與本體論的顯性化

2010 年代，搜尋從「字串比對」轉向「實體理解」，使 KOS 依賴從隱性變為顯性。

**Google 知識圖譜（Knowledge Graph）** 於 **2012 年 5 月 16 日**由 Amit Singhal 發表，標題即為《Introducing the Knowledge Graph: things, not strings》[^kg-blog]。文中直指舊時代的極限：

> 「For more than four decades, search has essentially been about matching keywords to queries. To a search engine the words [taj mahal] have been just that—two words.」
> （四十多年來，搜尋本質上一直是把關鍵詞與查詢做比對。對搜尋引擎而言，[taj mahal] 就只是兩個詞。）[^kg-blog]

其解方是建立「理解真實世界實體及其相互關係」的圖模型——「things, not strings」[^kg-blog]。發布時，知識圖譜已包含 **超過 5 億個物件**，以及 **超過 35 億條關於這些物件的事實與關係**[^kg-blog]。此後規模持續膨脹：2012 年 12 月達 5.7 億物件／180 億事實；2016 年中達 700 億事實；2020 年 5 月達 **50 億實體／5000 億事實**[^kg-wiki]。

知識圖譜的核心能力正是**消歧（disambiguation）**與**查詢理解**：同一個「Taj Mahal」可以是陵墓，也可以是音樂家，圖譜透過實體類型與關係加以區分[^kg-blog][^kg-wiki]。這正是詞庫與本體論長年處理的同義、多義與概念映射問題，只是規模被放大到網際網路等級。

**schema.org** 於 **2011 年 6 月 2 日**由 Google、Bing（Microsoft）、Yahoo! 共同創立，Yandex 於 2011 年 11 月加入[^schema-wiki][^schema-google]。它提供一套共用詞彙，讓網站以 Microdata、RDFa 或 JSON-LD 標註結構化資料，供所有主要搜尋引擎消費以產生豐富結果（knowledge panel、輪播、星等、FAQ 摘要等）[^schema-wiki]。截至 2026 年 6 月，schema.org 已有 **823 種以上型別**；到 2024 年，已有 **超過 4500 萬個網域** 使用過 schema 標記[^schema-wiki]。

**Bing 的 Satori** 是對應的實體引擎，約 2012 年推出（名稱源自日文「理解」），2013 年 3 月 21 日大規模升級[^satori-ars][^satori-tc]。它建立在 Microsoft Research 的 **Trinity** 圖資料庫上，採 RDF 與 SPARQL，可處理數十億條 RDF triple 並在 **50 毫秒**內回應查詢[^satori-ars]。2012 年 6 月時，Satori 已映射 **4 億以上實體**[^satori-ars]。Satori 特別強調「Active Objects」——把動作綁定到實體類型（如樂團對應買音樂、餐廳對應訂位）[^satori-ars]。

這三個系統（Google Knowledge Graph、schema.org、Bing Satori）都證明了同一件事：**現代搜尋引擎的核心競爭力，就是一層龐大的本體論／知識圖譜／受控詞彙基礎設施。** 這與 SKOS 所屬的技術家族是同一條血脈。

### 3.3 查詢理解技術：本體論依賴的技術細節

搜尋引擎的查詢理解流程，本身就是一連串以 KOS 為前提的技術：

- **命名實體辨識（NER）**：把文字中的實體提及分類為人物、組織、地點等預定義類別[^ner]。
- **實體連結（Entity Linking，又稱命名實體消歧）**：為實體指派唯一身分，包含 NER、候選生成（從 Wikipedia、Wikidata、DBpedia 等知識庫挑選）、消歧三步[^entity-linking]。Wikipedia 約 900 萬個實體即扮演參考知識庫角色[^entity-linking]。
- **詞義消歧（WSD）**：判斷詞在語境中的哪個義項被使用；此問題最早在 1940 年代為機器翻譯而提出（Warren Weaver, 1949）；到 2009 年，粗粒度（同形異義）準確率普遍超過 90%，部分方法可達 96% 以上，但細粒度區辨的最高準確率仍在 59.1%–69.0% 之間[^wsd]。常用資源包括 WordNet、Roget's Thesaurus、Wikipedia、BabelNet[^wsd]。
- **Google Hummingbird（2013-09-26 宣布）**：被 Amit Singhal 稱為 2001 年以來最重要的演算法改版，強調自然語言查詢，重視關鍵詞之間的「概念與關係」而非精確字面比對[^hummingbird]。
- **Google RankBrain（2015-10-26）**：以機器學習把詞轉為詞向量，透過相似向量推測未見過的詞義；2015 年時在約 200 個排名因素中排名第三，且「涉及每一次查詢」[^rankbrain]。

上述每一項技術都預設了「概念」與「詞彙」之間的映射關係，而這正是 Glossary／本體論所承載的知識。**沒有這層基礎設施，NER、實體連結與消歧都無從運作。**

```mermaid
graph LR
    Q["使用者查詢<br/>taj mahal"] --> NER["NER<br/>辨識實體"]
    NER --> EL["實體連結<br/>候選＋消歧"]
    EL --> KG["知識圖譜／本體論<br/>實體類型與關係"]
    KOS["受控詞彙／詞庫<br/>同義環·BT/NT/RT"] --> EL
    KG --> R["消歧後結果<br/>陵墓 vs 音樂家"]
    KOS --> QE["查詢擴展"] --> R
```

---

## 4. 子命題 C：LLM 詞彙表需求是同一問題的第三波

### 4.1 LLM 時代的 Glossary 需求

當代企業資料治理平台普遍把「業務詞彙表（business glossary）」列為核心功能。Collibra 的定義為：

> 「A business glossary is a collection of data related terms described in clear language that everyone in an organization can understand. A business glossary ensures organizations speak the same language by clearing up ambiguity in business terminology. Those definitions form part of a business ontology – helping organizations understand how different terms relate to one another.」
> （業務詞彙表是以組織中人人可懂的清楚語言描述的一組資料相關詞彙。它確保組織說同一種語言，釐清業務術語的歧義。這些定義構成業務本體論的一部分，協助組織理解不同詞彙之間的關係。）[^collibra-blog]

值得注意的是，這段定義幾乎是 ISO 25964 導言的現代翻版：兩者都在解決「同一概念有多個名稱（同義）」與「同一名稱有多個概念（多義）」的問題[^collibra-blog][^iso25964-intro]。Collibra 文件甚至明說詞彙表具有「語意層（semantic layer）」角色，是「業務意義與技術實作之間的橋樑」[^collibra-doc]。

主要平台（Collibra、Alation、Atlan、Informatica CDGC、Microsoft Purview、DataHub、Apache Atlas）都把業務詞彙表列為核心功能[^collibra-doc][^alation]。相關統計顯示詞彙不統一的代價：近五分之一的商業領袖表示曾因溝通不良而失去業務；63% 的人表示曾因職場溝通問題浪費時間；知識工作者平均每週花 **11.6 小時** 尋找所需關鍵資訊；使用者有 **30–40% 的時間** 浪費在尋找與辨識有用資訊上[^collibra-usecase][^datagalaxy]。

### 4.2 LLM 如何依賴 Glossary／本體論：以知識圖譜增補為例

LLM 的核心缺陷是幻覺（hallucination），根源在於模型內部的知識缺口。一篇發表於 NAACL 2024 的綜述（arXiv:2311.07914）指出，研究者採用多種策略以外部知識增補 LLM，其中「以知識圖譜作為外部資訊來源」展現了良好成果，並將方法分為預訓練、微調、推論三階段整合[^kg-halluc-survey]。

一項 2025 年《Journal of Biomedical Informatics》研究指出：

> 「Ontology-grounded knowledge graphs provide a reliable and verifiable method for mitigating hallucinations in LLM-based clinical question answering.」
> （以本體論為基礎的知識圖譜，為緩解 LLM 臨床問答的幻覺提供了可靠且可驗證的方法。）[^biomed-kg]

其機制是：詞彙表／本體論為業務術語提供**結構化、權威的定義**。當 LLM 被問到「營收」時，業務詞彙表把查詢錨定在組織**特定**的定義上（例如 GAAP 與非 GAAP、已認列與遞延），而非模型訓練資料中的泛用定義[^collibra-blog]。

### 4.3 GraphRAG：把知識圖譜直接內建成 RAG 管線

微軟研究院的 **GraphRAG** 是這條路線的代表。它以 LLM 建立語料庫專屬的知識圖譜，取代單純的向量相似度檢索。關鍵時程：

- **2024-04-02**：微軟研究院部落格與論文（arXiv:2404.16130）發布[^graphrag-blog]。
- **2024-07**：GitHub 預覽版釋出。
- **2024-12**：GraphRAG 1.0 正式發布，CLI 啟動時間從約 148 秒降至約 2 秒，Parquet 磁碟用量節省 80%，總磁碟用量減少 43%，88 個繁瑣工作流程收斂為 11 個[^graphrag-1]。

其管線為：文本切塊（約 600 token 的 TextUnit）→ LLM 抽取實體與關係（結構化 triple）→ 建構知識圖譜 → 以 Leiden 演算法做社群偵測 → LLM 為每個社群生成摘要；查詢時分為 Local Search（實體遍歷）、Global Search（社群摘要）與 DRIFT Search[^graphrag-blog]。

值得注意的對照：GraphRAG 抽取「實體」與「關係」的動作，與 SKOS 的 `skos:Concept` 及 `skos:broader/narrower/related` 關係在概念上是同構的[^skos-wiki][^graphrag-blog]。差別只在於：SKOS 由人工與詞庫標準定義，GraphRAG 由 LLM 自動抽取。

### 4.4 語意層：可計算的詞彙表

第三塊拼圖是語意層（semantic layer）。dbt Semantic Layer（以 MetricFlow 定義指標）與 Cube 等工具，把「營收」「活躍客戶」等指標的定義集中管理，透過 API 提供一致的計算口徑[^collibra-doc]。當 LLM 被整合進企業（如 ChatBI／Text-to-SQL），若沒有語意層，LLM 可能產生與組織意圖不符的 SQL，或無法區分「本月活躍客戶」（計算指標）與「總客戶數」（原始維度）[^collibra-doc]。

這再一次對應到 ISO 25964 的核心關切：讓不同角色對同一概念採用一致的表達[^iso25964-intro]。

---

## 5. 綜合分析：三波浪潮，同一種基礎設施需求

把三個世代並置，可以清楚看到同一種需求的遞迴出現：

| 面向 | 第一波：圖書館／IR（1852–1990s） | 第二波：搜尋引擎／Semantic Web（2001–2010s） | 第三波：LLM 資料治理（2020s–） |
|---|---|---|---|
| 代表技術 | Roget's Thesaurus、LCSH、ISO 2788、Z39.19 | RDF、OWL、SKOS、Google KG、schema.org、Satori | 業務詞彙表、GraphRAG、語意層 |
| 核心問題 | 詞彙不匹配、同義／多義 | 字串比對無法理解實體 | LLM 幻覺、術語定義不一致 |
| 解決手段 | 受控詞彙、BT/NT/RT、查詢擴展 | 本體論、實體連結、消歧 | 知識圖譜增補、權威定義錨定 |
| 標準化載體 | ISO 2788／25964、Z39.19 | RDF／OWL／SKOS | 各平台專有＋GraphRAG 模式 |

```mermaid
timeline
    title 知識組織系統（KOS）的三波浪潮
    1852 : Roget's Thesaurus 以語意分類組織詞彙
    1898 : LCSH 建立權威控制
    1958-1967 : Luhn KWIC、詞庫成為檢索工具、TEST 詞庫
    1974 : ISO 2788 詞庫標準化
    1993-2005 : ANSI/NISO Z39.19
    2001 : Semantic Web 願景提出
    2003-2004 : SKOS Core 於 SWAD-Europe 產出
    2009 : SKOS 成為 W3C 推薦標準
    2011 : schema.org 創立
    2012 : Google 知識圖譜、Bing Satori
    2024 : 微軟 GraphRAG
    2020s : 企業業務詞彙表與語意層成為 LLM 治理核心
```

### 5.1 為何「Semantic Web 失敗」卻反而證實了本報告的主張

Semantic Web 常被描述為「失敗」的願景。Berners-Lee 等人在 2006 年的《The Semantic Web Revisited》中即承認這個簡單構想「remains largely unrealized（大致未實現）」[^semantic-web]。批評者指出其認知負擔過高（作者必須成為熟練的知識工程師）、推論鏈脆弱（缺少一環即失敗）、以及「metacrap」問題（人們會提供誤導性中介資料）[^semantic-web]。

然而，**「失敗」的是「要求全體網頁出版者採用 RDF/OWL」的普及策略，而不是本體論／KOS 這個技術本身。** 其後繼者——知識圖譜——保留了本體論的核心（實體、關係、結構化資料），但改採由平台集中、務實的自建路線[^kg-wiki]。Google 知識圖譜、schema.org、Bing Satori 都是這個轉向的產物。

換言之：**當「要求所有人標註本體論」行不通時，搜尋引擎選擇「自己把本體論建起來」。這恰恰證明了本體論基礎設施對搜尋是剛需，而非可有可無的裝飾。**

### 5.2 對原問題的直接回答

原問題問：「這是否暗示搜尋引擎這種早於 LLM 發展的體系，背後其實也需要仰賴 Glossary／本體論基礎設施的支撐？」

回答如下：

1. **是，而且是結構性依賴，不是偶然借用。** 從 1950 年代的詞庫檢索、倒排索引的同義詞環，到 2012 年之後的知識圖譜與本體論，搜尋引擎始終建立在 KOS 之上（見 §3）。
2. **SKOS 的存在本身就是這條依賴鏈的證據。** SKOS 是「圖書館詞庫標準」（ISO 2788／25964）與「Semantic Web」（RDF／OWL）的交會點，其明示設計目標就是充當兩者的橋樑（見 §2）。因此，把 SKOS 歸類為「靠近圖書館典藏／本體論領域」的技術，是低估了它的跨域本質。
3. **LLM 時代的 Glossary 需求是同一問題的第三波，而非全新發明。** 三波浪潮處理的都是「詞彙不匹配」與「概念定義一致性」（見 §5 表格）。
4. **因此，原問題的因果箭頭應反轉。** 不是「LLM 的 Glossary 需求暗示搜尋引擎也需要本體論」，而是**搜尋引擎早已證明了本體論是理解語言的基礎設施；LLM 只是重新發現了這個事實，並以業務詞彙表、知識圖譜增補、語意層等形式重新實作。**

---

## 6. 批判性反思：來源限制與反方觀點

為符合嚴謹性，以下列出本報告的侷限與需保留的觀點：

- **「依賴」的層次差異**：早期布林檢索使用詞庫的方式（人工維護的同義詞環），與現代知識圖譜的規模與自動化程度不可同日而語。稱其為「同一種依賴」時，應理解為**問題同構**，而非**實作等同**。
- **時間線的精確性**：本報告大量依賴維基百科與官方部落格。維基百科條目本身可能滯後或含未標註來源的敘述，官方部落格則帶有行銷色彩。關鍵日期（如 SKOS 2009-08-18、知識圖譜 2012-05-16、schema.org 2011-06-02）已盡量以多個來源交叉驗證，但仍建議以 W3C 規範文件與 ISO 標準原文為最終依據。
- **語料偏差（英語中心）**：所引技術脈絡（LCSH、Roget、Luhn、Google、Bing）以英語世界為主。非英語系國家（如日本、中國）的資訊檢索與詞庫傳統未納入，可能遺漏不同路徑的知識組織實踐。
- **反方論點**：「搜尋引擎需要本體論」與「搜尋引擎需要 Glossary」並不等價。部分搜尋技術（如純統計的 BM25、純向量的 embedding 檢索）在缺乏明示詞彙表的情況下仍能運作，其「概念」是隱含在向量空間中的。因此更精確的說法是：**明示的 KOS 是搜尋理解力的骨幹，而非唯一路徑；統計與神經方法提供了替代性的、隱含的知識表徵。** 但即使如此，現代混合檢索（lexical + semantic）與知識圖譜增補仍普遍回歸到明示結構，這本身即說明了明示 KOS 的不可替代性[^semantic-search][^kg-halluc-survey]。
- **優先閱讀順序建議**：對技術細節有興趣的讀者，建議直接閱讀 W3C《SKOS Reference》、ISO 25964-1 導言、以及 Google 2012 年知識圖譜部落格原文；本報告為便於理解而做了大量濃縮。

---

## 參考文獻

[^skos-wiki]: Simple Knowledge Organization System. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Simple_Knowledge_Organization_System
[^skos-w3c-rec]: World Wide Web Consortium. (2009, August 18). *SKOS Simple Knowledge Organization System Reference* (W3C Recommendation). Retrieved 2026-05-12, from https://www.w3.org/TR/skos-reference/
[^skos-ref]: Miles, A., & Bechhofer, S. (Eds.). (2009, August 18). *SKOS Simple Knowledge Organization System Reference*. W3C Recommendation. Retrieved 2026-05-12, from https://www.w3.org/TR/skos-reference/
[^skos-wiki-recv]: Simple Knowledge Organization System. (n.d.). In *Wikipedia* (citing the W3C news release of 2009-08-18). Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Simple_Knowledge_Organization_System
[^skos-wiki-sw]: Simple Knowledge Organization System. (n.d.). In *Wikipedia* (section: Other Semantic Web standards). Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Simple_Knowledge_Organization_System
[^skos-wiki-thes]: Simple Knowledge Organization System. (n.d.). In *Wikipedia* (section: Thesaurus standards). Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Simple_Knowledge_Organization_System
[^skos-ieko]: Smith, A. (2022). Simple Knowledge Organization System (SKOS). In *ISKO Encyclopedia of Knowledge Organization*. Retrieved 2026-05-12, from https://www.isko.org/cyclo/skos.htm
[^skos-odi]: Open Data Institute. (n.d.). *W3C SKOS*. Retrieved 2026-05-12, from https://theodi.org/standards-hub/data-standards/w3c-skos/
[^iso2788]: ISO 2788. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/ISO_2788
[^iso25964]: ISO 25964. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/ISO_25964
[^niso-z3919]: National Information Standards Organization. (2010, May 13). *ANSI/NISO Z39.19-2005 (R2010): Guidelines for the Construction, Format, and Management of Monolingual Controlled Vocabularies*. Retrieved 2026-05-12, from https://www.niso.org/publications/ansiniso-z3919-2005-r2010
[^iso25964-intro]: National Information Standards Organization. (n.d.). *ISO 25964: Thesauri and interoperability with other vocabularies*. Retrieved 2026-05-12, from https://www.niso.org/schemas/iso25964
[^thesaurus-ir]: Thesaurus (information retrieval). (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Thesaurus_(information_retrieval)
[^controlled-vocab]: Controlled vocabulary. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Controlled_vocabulary
[^roget]: Roget's Thesaurus. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Roget%27s_Thesaurus
[^luhn]: Hans Peter Luhn. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Hans_Peter_Luhn
[^lcsh]: Library of Congress Subject Headings. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Library_of_Congress_Subject_Headings
[^kg-blog]: Singhal, A. (2012, May 16). Introducing the Knowledge Graph: Things, not strings. *Google Official Blog*. Retrieved 2026-05-12, from https://blog.google/products/search/introducing-knowledge-graph-things-not/
[^kg-wiki]: Google Knowledge Graph. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Knowledge_Graph_(Google)
[^schema-wiki]: Schema.org. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Schema.org
[^schema-google]: Google. (2011, June 2). Introducing schema.org: Search engines come together for a richer web. *Google Official Blog*. Retrieved 2026-05-12, from https://googleblog.blogspot.com/2011/06/introducing-schemaorg-search-engines.html
[^satori-ars]: Binstock, A. (2012, June 26). Inside the architecture of Google's Knowledge Graph and Microsoft's Satori. *Ars Technica*. Retrieved 2026-05-12, from https://arstechnica.com/information-technology/2012/06/inside-the-architecture-of-googles-knowledge-graph-and-microsofts-satori/
[^satori-tc]: Lardinois, F. (2013, March 21). Bing just got a lot smarter: Now knows more about people and places. *TechCrunch*. Retrieved 2026-05-12, from https://techcrunch.com/2013/03/21/bing-just-got-a-lot-smarter-now-knows-more-about-people-and-places/
[^ner]: Named-entity recognition. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Named-entity_recognition
[^entity-linking]: Entity linking. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Entity_linking
[^wsd]: Word-sense disambiguation. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Word-sense_disambiguation
[^hummingbird]: Google Hummingbird. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Google_Hummingbird
[^rankbrain]: RankBrain. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/RankBrain
[^semantic-search]: Semantic search. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Semantic_search
[^collibra-blog]: Collibra. (n.d.). *What is a business glossary?* Retrieved 2026-05-12, from https://www.collibra.com/blog/what-is-a-business-glossary
[^collibra-doc]: Collibra. (n.d.). *Business Glossary*. Retrieved 2026-05-12, from https://productresources.collibra.com/docs/collibra/latest/Content/BusinessGlossary/to_business-glossary.htm
[^collibra-usecase]: Collibra. (n.d.). *Business Glossary use case*. Retrieved 2026-05-12, from https://www.collibra.com/use-cases/solution/business-glossary
[^alation]: Alation. (n.d.). *Data governance tools*. Retrieved 2026-05-12, from https://www.alation.com/blog/data-governance-tools/
[^datagalaxy]: DataGalaxy. (n.d.). *The complete guide to metadata management*. Retrieved 2026-05-12, from https://www.datagalaxy.com/en/blog/the-complete-guide-to-metadata-management-in-2026-definition-benefits-challenges-why-its-now-a-business-imperative/
[^kg-halluc-survey]: Pan, S., Luo, L., Wang, Y., Chen, C., Wang, J., & Wu, X. (2023, November 14). *Can Knowledge Graphs Reduce Hallucinations in LLMs? A Survey*. arXiv:2311.07914. Retrieved 2026-05-12, from https://arxiv.org/abs/2311.07914
[^biomed-kg]: Journal of Biomedical Informatics. (2025). *Ontology-grounded knowledge graphs for mitigating hallucinations in LLM-based clinical question answering*. Retrieved 2026-05-12, from https://www.sciencedirect.com/science/article/pii/S1532046426000171
[^graphrag-blog]: Microsoft Research. (2024, April 2). *GraphRAG: Unlocking LLM discovery on narrative private data*. Retrieved 2026-05-12, from https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/
[^graphrag-1]: Microsoft Research. (2024, December). *Moving to GraphRAG 1.0: Streamlining ergonomics for developers and users*. Retrieved 2026-05-12, from https://www.microsoft.com/en-us/research/blog/moving-to-graphrag-1-0-streamlining-ergonomics-for-developers-and-users/
[^semantic-web]: Semantic Web. (n.d.). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Semantic_Web
