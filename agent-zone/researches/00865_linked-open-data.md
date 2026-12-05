# LOD（Linked Open Data，鏈結開放資料）是什麼？

## 摘要

在 5 星開放資料（5-star Open Data）評級體系中，第 4 星（★★★★）對應的是使用 URI 標示事物、以 RDF 為原生表現格式的「資料在網路上（data *in* the Web）」；第 5 星（★★★★★）則要求「將你的資料鏈結到其他資料以提供脈絡（context）」，這個最高等級即為 **LOD（Linked Open Data，鏈結開放資料）**[^5star]。因此，本報告要回答的問題是：

> LOD 是什麼？

簡短回答：**LOD = Linked Data（鏈結資料）＋ Open Data（開放資料）**。它是既遵守 Tim Berners-Lee 四項鏈結資料原則、又在開放授權下釋出、可供任何人自由取用與再利用的資料[^wiki-linked-open][^tbl]。

---

## 1. 背景：5 星開放資料體系

5 星開放資料體系（5-star Open Data deployment scheme）由網際網路之父 **Tim Berners-Lee** 提出，以漸進的方式評估資料在網路上的可用性與開放程度[^5star]。其各等級規則如下[^5star]：

| 星級 | 規則（原文） | 意涵 |
|---|---|---|
| ★ | make your stuff available on the Web (whatever format) under an open license | 以任何格式在網路上釋出，並採用開放授權 |
| ★★ | make it available as structured data (e.g., Excel instead of image scan of a table) | 以結構化格式提供，機器可讀 |
| ★★★ | make it available in a non-proprietary open format (e.g., CSV instead of Excel) | 使用非專有的開放格式 |
| ★★★★ | use URIs to denote things, so that people can point at your stuff | 以 URI 標示事物，資料成為「在網路中（in the Web）」 |
| ★★★★★ | link your data to other data to provide context | 將資料鏈結到其他資料以提供脈絡 |

其中，**第 4 星**是首次引入 RDF 的層級。5stardata.info 指出，4 星資料的原生表現方式即為 RDF（Resource Description Framework，資源描述框架），不過其他格式（例如 Atom）在必要時也可對應轉換；此層級的資料會形成一張由 URI 識別的「資料圖（Graph）」[^5star]。

**第 5 星**則是在 4 星的基礎上，進一步**把資料鏈結到其他資料**，使資料不僅「在網路中」，更是「與網路中的其他資料互相鏈結」，消費端與出版端都能因此獲得網路效應（network effect）的好處[^5star]。這個最高等級，即通稱為 **LOD（Linked Open Data）**[^wiki-linked-open]。

---

## 2. LOD 的定義

LOD 是兩個概念的聯集：**Linked Data（鏈結資料）** 與 **Open Data（開放資料）**。Tim Berners-Lee 對其給出最清楚的定義[^wiki-linked-open]：

> **"Linked Open Data (LOD) is Linked Data which is released under an open license, which does not impede its reuse for free."**
> （LOD 是依開放授權釋出的鏈結資料，該授權不會阻礙資料被自由再利用。）

英語維基百科在「Linked data」條目中亦直接定義[^wiki-linked]：

> **"Linked open data are linked data that are open data."**
> （鏈結開放資料，就是屬於開放資料的鏈結資料。）

三個概念的關係可以區分如下[^wiki-linked]：

| 概念 | 定義 | 核心要求 |
|---|---|---|
| **Linked Data（鏈結資料）** | 以 URI 標示事物、以 HTTP 查詢、以 RDF 描述，並與其他資料互連的結構化資料 | 透過網路架構達成**互連** |
| **Open Data（開放資料）** | 任何人皆可自由取用、再利用與重新散布的資料 | **開放授權**（法律層面） |
| **Linked Open Data（LOD）** | 同時滿足上述兩者：既互連、又開放 | 互連 ＋ 開放授權 |

值得注意的是，「鏈結資料」本身**不必然要是開放的**——許多組織內部的鏈結資料屬於私有。但若資料自稱是「鏈結開放資料」，就必須確實採用開放授權[^tbl]。所謂「開放」，依 Open Definition 的定義是：「任何人都可以基於任何目的，自由取用、使用、修改與分享」（"Open means anyone can freely access, use, modify, and share for any purpose"）[^opendef]。

---

## 3. 鏈結資料的四項原則

LOD 的技術基礎，是 Tim Berners-Lee 於 2006 年發表的「Linked Data」設計筆記中所提出的四項原則[^wiki-linked][^tbl]：

1. **使用 URI 作為事物的名稱（Use URIs as names for things）。** 每個實體、概念或物件都應以 URI 識別，形成全球通用的命名系統。
2. **使用 HTTP URI，讓人們可以查詢這些名稱（Use HTTP URIs so that people can look up those names）。** URI 必須可被解參照（dereferenceable），以避免採用會破壞網路架構的其他命名方案。
3. **當 URI 被查詢時，以標準（RDF*、SPARQL）提供有用的資訊（When someone looks up a URI, provide useful information, using the standards）。** 解參照時應回傳機器可讀的結構化資料，通常為 RDF/XML、Turtle 或透過 SPARQL 端點。
4. **納入指向其他 URI 的鏈結，以便探索更多事物（Include links to other URIs, so that they can discover more things）。** 這正是把一座座「資料孤島」串成全球「資料網路（Web of Data）」的關鍵。

一個設想 LOD 運作的示意如下：

```mermaid
flowchart LR
  subgraph Open["開放授權（Open Data）"]
    direction TB
    A["★ 以任何格式上網<br/>開放授權"]
    B["★★ 結構化資料<br/>如 Excel"]
    C["★★★ 非專有開放格式<br/>如 CSV"]
  end
  subgraph Linked["鏈結資料（Linked Data）"]
    direction TB
    D["★★★★ 使用 URI 標示事物<br/>原生格式 RDF"]
    E["★★★★★ 鏈結其他資料<br/>= LOD"]
  end
  A --> B --> C --> D --> E
```

---

## 4. 技術構成：RDF、URI 與 SPARQL

LOD 建立在三項網路標準技術之上[^wiki-linked][^wiki-dbpedia]：

- **RDF（Resource Description Framework）**：LOD 的根本資料模型。資訊以**三元組（triple）** 表示，即〈主詞, 述詞, 受詞〉，例如〈柏林, 是首都, 德國〉。常見序列化格式包括 RDF/XML、Turtle、N-Triples、JSON-LD 與 Notation3。
- **URI（Uniform Resource Identifier）**：網路資料空間的骨幹。每個資料集中的每個實體，都以全球唯一的 HTTP URI 識別，例如 `http://dbpedia.org/resource/Berlin`。
- **SPARQL（SPARQL Protocol and RDF Query Language）**：RDF 的標準查詢語言，地位相當於關聯式資料庫的 SQL。多數大型 LOD 資料集（DBpedia、Wikidata、GeoNames 等）都提供 SPARQL 端點供外界查詢。

在生態系中，各種**共享詞彙表（vocabulary）與本體（ontology）** 讓不同資料集得以互通，常見者包括[^wiki-foaf]：

| 詞彙表 | 命名空間 | 用途 |
|---|---|---|
| RDF | http://www.w3.org/1999/02/22-rdf-syntax-ns# | 以三元組表示資料的基礎框架 |
| RDFS | http://www.w3.org/2000/01/rdf-schema# | RDF 的簡易型別系統 |
| OWL | http://www.w3.org/2002/07/owl# | 表達力更強的本體語言 |
| FOAF | http://xmlns.com/foaf/0.1/ | 描述人物及其社會關係 |
| Dublin Core | http://purl.org/dc/elements/1.1/ | 描述資源的標準後設資料 |
| SKOS | http://www.w3.org/2004/02/skos/core# | 表達詞庫、分類法與知識組織系統 |

---

## 5. LOD Cloud（鏈結開放資料雲）

LOD 最具體的呈現方式，是所謂的 **LOD Cloud（鏈結開放資料雲）**——一張描繪公開鏈結資料集及其相互 RDF 鏈結的圖與目錄。圖中每個圓圈代表一個資料集，圓圈之間的連線代表跨資料集的 RDF 鏈結，並依領域（如生命科學、政府、出版、地理等）分色為不同「子雲（subcloud）」[^lodcloud][^wiki-linked]。

### 5.1 起源與維護

LOD Cloud 源自 **2007 年 1 月**由 W3C 語意網教育與推廣小組（SWEO）發起的 **Linking Open Data** 社群計畫，目標是將開放資料集以 RDF 發布並建立跨來源鏈結[^wiki-linked]。目前 LOD Cloud 由 Insight Centre for Data Analytics 的 **John P. McCrae** 維護，早期重要貢獻者包括 **Richard Cyganiak** 與 **Anja Jentzsch**；專案基礎設施託管於 GitHub 的 lod-cloud 組織，官網為 lod-cloud.net[^lodcloud]。

### 5.2 規模成長

LOD Cloud 的規模自 2007 年以來大幅成長[^lodcloud][^wiki-linked]：

| 時間 | 資料集數量 | 備註 |
|---|---|---|
| 2007 年 5 月 | 12 | 最初版本 |
| 2010 年 9 月 | 203 | 彩色圖，含 9 個領域 |
| 2011 年 9 月 | 295 | State of the LOD Cloud 報告 |
| 2014 年 8 月 | 570 | 大規模爬取評估 |
| 2017 年 8 月 | 1,163 | 快速成長期 |
| 2020 年 5 月 | 1,255 | 成長趨緩 |
| 2026 年 6 月 | 1,360 | 目前最新統計 |

在 RDF 三元組數量上，2007 至 2011 年間由 **20 億** 個三元組（互連約 200 萬條鏈結）成長到 **310 億** 個三元組（互連約 5.04 億條鏈結）；2025 年的 LOD-a-lot 計畫則回報可提供更廣泛 LOD 語料庫中約 **280 億** 個唯一三元組[^lodcloud]。

### 5.3 代表性資料集

- **DBpedia**：2007 年 1 月由柏林自由大學等機構推出，從維基百科資訊框、分類與表格擷取結構化資料，被視為 LOD Cloud 的中心樞紐。截至 2025 年，收錄超過 **2.28 億** 個實體[^wiki-dbpedia]。
- **Wikidata**：2012 年 10 月 29 日由維基媒體基金會推出，是協作式、多語言的知識圖譜，並提供 Wikidata Query Service（SPARQL 端點）[^wiki-wikidata]。
- **GeoNames**：2005 年由 Marc Wick 創立的地理名稱資料庫（gazetteer），收錄超過 **2,500 萬** 個地理名稱，對應約 **1,180 萬** 個唯一地理特徵，採 Creative Commons Attribution 授權[^wiki-geonames]。

### 5.4 進入門檻與開放性的落差

資料集要進入 LOD Cloud 圖中，通常須符合以下條件[^lodcloud]：

1. 使用可解析（含內容協商）的 HTTP/HTTPS URI 指向 RDF 資料；
2. 使用標準 RDF 格式（RDF/XML、Turtle、N-Triples、JSON-LD、RDFa）；
3. 至少包含 1,000 個三元組；
4. 至少與圖中既有資料集有 50 條 RDF 鏈結；
5. 可透過 SPARQL 端點、可下載的傾印檔或可爬取方式取得。

值得批判性留意的是：這些**進入規則並不強制要求開放授權**。2011 年的報告即發現，295 個資料集中僅 43 個提供授權資訊。因此，LOD Cloud 名稱中的「Open（開放）」並不保證每個資料集都符合 Open Definition 的開放標準——這是一個容易混淆之處[^lodcloud]。

---

## 6. 小結

- **LOD（Linked Open Data，鏈結開放資料）** 是 5 星開放資料體系中的最高等級（★★★★★），亦即「鏈結資料」與「開放資料」的交集[^wiki-linked-open][^tbl]。
- 在 5stardata.info 的區分中，**第 4 星**引入了 URI 與 RDF，讓資料「在網路中」；**第 5 星（LOD）** 則進一步把資料鏈結到其他資料以提供脈絡，實現完整的「網路資料空間」[^5star]。
- LOD 的技術基礎為 **RDF（資料模型）＋ URI（識別）＋ SPARQL（查詢）**，並透過共享詞彙表（RDF、RDFS、OWL、FOAF、SKOS 等）達成跨資料集互通[^wiki-linked][^wiki-foaf]。
- LOD Cloud 是 LOD 的具體樣貌，自 2007 年 12 個資料集成長至 2026 年的 1,360 個[^lodcloud]。

---

## 註腳與參考文獻

[^5star]: 5-Star Open Data. (n.d.). *5-star Open Data*. Retrieved 2026-05-12, from https://5stardata.info/en/

[^wiki-linked-open]: Wikimedia Foundation. (2026). Linked data. In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Linked_data

[^wiki-linked]: Wikimedia Foundation. (2026). Linked data. In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Linked_data

[^tbl]: Berners-Lee, T. (n.d.). *Linked Data*. Retrieved 2026-05-12, from https://www.w3.org/DesignIssues/LinkedData.html

[^opendef]: Open Knowledge Foundation. (n.d.). *The Open Definition*. Retrieved 2026-05-12, from https://opendefinition.org/

[^lodcloud]: McCrae, J. P. (n.d.). *The Linked Open Data Cloud*. Retrieved 2026-05-12, from https://lod-cloud.net/

[^wiki-dbpedia]: Wikimedia Foundation. (2026). DBpedia. In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/DBpedia

[^wiki-wikidata]: Wikimedia Foundation. (2026). Wikidata. In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/Wikidata

[^wiki-geonames]: Wikimedia Foundation. (2026). GeoNames. In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/GeoNames

[^wiki-foaf]: Wikimedia Foundation. (2026). FOAF (ontology). In *Wikipedia*. Retrieved 2026-05-12, from https://en.wikipedia.org/wiki/FOAF_(ontology)
