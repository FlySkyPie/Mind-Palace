# Google 知識圖譜是開放資料集嗎？——開放性、存取途徑與替代方案

## 摘要（直接回答）

**Google 知識圖譜（Google Knowledge Graph）是 Google 內部的私有（proprietary）資料集，不是開放資料集。** Google 從未公開發布知識圖譜本身的完整資料傾印（dump），也沒有提供可遍歷全圖的 SPARQL 端點。外界唯一能接觸到它的方式，是經過嚴格限縮的查詢 API；而 Google 在自家 API 文件中，甚至明確建議需要「互相連結的實體圖」的使用者改用 **Wikidata 的資料傾印**。歷史上曾有一個由 Google 擁有、且確實有公開資料傾印的知識庫——**Freebase**——但它在 2016 年 5 月 2 日已關閉，其資料被遷移至 Wikidata[^freebase-wiki]。

換句話說，「開放」與「封閉」在 Google 的知識圖譜生態中有清楚的層次：底層圖封閉，查詢介面有條件開放，而真正開放的替代品是 Wikidata。

---

## 1. 背景：Google 知識圖譜是什麼

Google 知識圖譜於 **2012 年 5 月 16 日**由 Amit Singhal 在 Google 官方部落格發表，標題為《Introducing the Knowledge Graph: things, not strings》。文中直指舊時代搜尋的極限：

> 「For more than four decades, search has essentially been about matching keywords to queries. To a search engine the words [taj mahal] have been just that—two words.」
> （四十多年來，搜尋本質上一直是把關鍵詞與查詢做比對。對搜尋引擎而言，[taj mahal] 就只是兩個詞。）[^kg-blog]

其解方是建立「理解真實世界實體及其相互關係」的圖模型——「things, not strings」[^kg-blog]。發布時，知識圖譜已包含超過 5 億個物件，以及超過 35 億條關於這些物件的事實與關係[^kg-blog]。此後規模持續膨脹：2012 年 12 月達 5.7 億物件／180 億事實；2016 年中達 700 億事實；2020 年 5 月達 50 億實體／5000 億事實[^kg-wiki]。Google 在 2020 年的官方部落格貼文中，亦自述該圖「已累積超過 5000 億條事實、涵蓋約 50 億個實體」[^kg2020]。

值得注意的是，這套圖並非只靠公開來源建構。Google 官方說明其事實來源包含：

> 「Facts in the Knowledge Graph come from a variety of sources that compile factual information. In addition to public sources, we license data to provide information such as sports scores, stock prices, and weather forecasts. We also receive factual information directly from content owners in various ways, including from those who suggest changes to knowledge panels they've claimed.」
> （知識圖譜中的事實來自多種彙整事實資訊的來源。除了公開來源之外，我們也授權取得資料，以提供運動比分、股價與天氣預報等資訊。我們也會透過各種方式直接向內容擁有者取得事實資訊，包括那些認領並提出知識面板修改建議者。）[^support]

Google 亦自述：「It's a system that understands facts and information about entities from materials shared across the web, as well as from open source and licensed databases.」（它是一個理解實體事實與資訊的系統，來源涵蓋網路上分享的素材，以及開源與授權資料庫。）[^kg2020]

**「使用公開/開源來源」並不等於「公開自己」。** 這些描述說的是輸入（input）的來源，而非輸出（output）的開放性。

---

## 2. Google 知識圖譜本體：封閉的私有資料集

### 2.1 沒有官方資料傾印

截至目前（2026 年），Google 並未發布任何形式的知識圖譜完整資料傾印。維基百科的 Google 知識圖譜條目亦指出：「There is no official documentation of how the Google Knowledge Graph is implemented.」（關於 Google 知識圖譜如何實作，並無官方文件。）[^kg-wiki]

### 2.2 Google 官方自承 API 的能力邊界

Google 在 Knowledge Graph Search API 文件頁面上有一段註記（Note），點明 API 只能回傳個別實體，無法提供互連的圖：

> 「Note: The Knowledge Graph Search API returns only individual matching entities, rather than graphs of interconnected entities. If you need the latter, we recommend using data dumps from Wikidata instead.」
> （註：Knowledge Graph Search API 僅回傳個別符合的實體，而非互相連結的實體圖。若你需要後者，我們建議改用 Wikidata 的資料傾印。）[^kg-api]

**這是整份報告最關鍵的一句。** Google 自己在官方文件中承認：若你要的是「一張圖」，請去用 Wikidata，而不是我們的知識圖譜。這等於由 Google 親口確認其知識圖譜並非可自由取用的開放圖資料集。

### 2.3 授權層面的空白

Google 對外文件從未說明知識圖譜底層資料的授權條款。Enterprise Knowledge Graph 文件頁面上的授權聲明，指的是「文件本身」的授權（Creative Commons Attribution 4.0）與程式範例（Apache 2.0），而非知識圖譜資料的授權[^ekgg-overview]。知識面板說明頁面同樣未提供任何資料匯出、API 或下載選項的說明[^support]。

---

## 3. 有條件開放的部分：查詢 API

圖本身封閉，但 Google 提供了一條「有條件開放」的查詢通道。

### 3.1 舊版 Knowledge Graph Search API

- 端點：`https://kgsearch.googleapis.com/v1/entities:search`[^kg-api]
- 能力：以關鍵詞搜尋知識圖譜中的實體，使用標準 schema.org 型別、相容 JSON-LD 規格[^kg-api]
- 典型用途：取得依知名度排序的實體清單、搜尋框的自動完成、用知識圖譜實體標註內容[^kg-api]

Google 正將此舊端點遷移至 Google Cloud 上的 Enterprise Knowledge Graph，並提供官方遷移指南，將舊端點 `kgsearch.googleapis.com/v1/entities` 對應到新端點 `enterpriseknowledgegraph.googleapis.com/v1/projects/PROJECT_ID/locations/global/...`[^ekgg-migrate]。遷移指南頁面與新文件頁面的「Last updated」皆為 **2026-12-03 UTC**[^ekgg-migrate][^ekgg-overview]。

**須注意**：遷移指南本身並未宣告舊 API 已關閉，也未公告具體的關閉日期；它是一份「如何搬過去」的操作文件，而非日落（sunset）通知[^ekgg-migrate]。

### 3.2 Enterprise Knowledge Graph：Basic 與 Advanced 兩版

新產品提供兩個版本，能力差異如下（依官方 Editions 頁面）[^ekgg-editions]：

- **Basic 版**：實體搜尋、實體查找、多語支援、整合式 REST API。官方形容為「optimized for simplicity」（為簡潔而最佳化），適合非生產、非高流量情境的社群應用。
- **Advanced 版**：具備 Basic 全部能力，另加整合式 gRPC API、更高的 QPS 配額、更好的資料覆蓋、連結 Google Place ID、連結第三方 ID（例如 Wikidata QID），以及雲端安全與合規支援。官方形容為「optimized for enterprise and production use cases」（為企業與生產情境最佳化）。

該頁面未列出價格或數量上限，僅指向 Quotas and limits 與 Data FAQ 兩頁；頁面亦未標示 Preview/Pre-GA 狀態，Last updated 為 2026-12-03 UTC[^ekgg-editions]。

### 3.3 API 的能力邊界（關鍵限制）

- **只回傳個別實體，不回傳互連圖**，需要圖結構者應改用 Wikidata 傾印[^kg-api]
- 需要 API key[^kg-api]
- 回應為實體清單，JSON-LD 格式，相容 schema.org 並含有限的外部擴充[^ekgg-search-api]
- `LIMIT` 參數控制回傳實體數，預設為 20[^ekgg-search-api]
- Advanced 版才提供第三方 ID（如 Wikidata QID）連結[^ekgg-editions]

換言之，這是一條「查得到單點、帶不走整張圖」的通道。

---

## 4. 歷史對照：Freebase 與「開放」承諾的落差

要理解 Google 知識圖譜為何是封閉的，Freebase 的興衰史是最好的對照。

**2010 年 7 月 16 日**，Google 宣布收購 Metaweb（Freebase 的母公司）。當時 Google 產品管理總監 Jack Menzel 在官方部落格寫道：

> 「Today, we've acquired Metaweb, a company that maintains an open database of things in the world.」
> （今天我們收購了 Metaweb，一家維護著全世界萬物之開放資料庫的公司。）[^metaweb]

> 「In addition to our ideas for search, we're also excited about the possibilities for Freebase, Metaweb's free and open database of over 12 million things, including movies, books, TV shows, celebrities, locations, companies and more. Google and Metaweb plan to maintain Freebase as a free and open database for the world. Better yet, we plan to contribute to and further develop Freebase and would be delighted if other web companies use and contribute to the data.」
> （除了我們對搜尋的想法，我們也對 Freebase 的可能性感到興奮——那是 Metaweb 旗下、超過 1200 萬個事物的免費開放資料庫，涵蓋電影、書籍、電視節目、名人、地點、公司等。Google 與 Metaweb 計畫讓 Freebase 持續作為全世界免費開放的資料庫。更好的是，我們計畫貢獻並進一步發展 Freebase，並樂見其他網路公司使用與貢獻這些資料。）[^metaweb]

Freebase 的圖模型（以節點與邊表示實體與關係）也成為後來知識圖譜「things, not strings」取向的架構藍本[^freebase-wiki]。

**然而，這個「免費開放」的承諾並未長久維持。** Freebase 的關閉時程如下[^freebase-wiki][^freebase]：

- **2014 年 12 月 16 日**：Google 宣布將協助把 Freebase 資料轉移至 Wikidata，並逐步結束 Freebase 作為獨立專案
- **2015 年 3 月 31 日**：Freebase 進入唯讀，網站停止接受編輯
- **2016 年 5 月 2 日**：`freebase.com` 與 Freebase API 正式關閉
- **資料傾印**：仍永久保留於 Google Developers 頁面，以 CC-BY 授權提供；Freebase/Wikidata 對應表則以 CC0 授權提供

Google 對這些傾印的定位很清楚：

> 「The Freebase API has been shut down, but the last available data dump is accessible.」
> 「Historical data dumps are outdated and not maintained or supported, but are hosted for their citation in studies and potential contribution to open data efforts.」
> （Freebase API 已關閉，但最後一份可用資料傾印仍可取得。歷史性資料傾印已過時、不再維護或支援，僅為學術引用與對開放資料的可能貢獻而保留。）[^freebase]

傾印規模為：Freebase Triples 約 19 億條三元組（壓縮 22 GB／未壓縮 250 GB）、Freebase Deleted Triples 約 6300 萬條（壓縮 2 GB）、Freebase/Wikidata Mappings 約 210 萬條（壓縮 21.2 MB，CC0）[^freebase]。

**重點是**：Freebase 的資料傾印是「舊系統的遺產」，而不是「現行 Google 知識圖譜的資料」。把 Freebase 傾印當成 Google 知識圖譜，是一種常見但錯誤的類比。有第三方來源（如 Wikidata 上關於 Freebase Data Dumps 的項目）將 Freebase 描述為「Google 知識圖譜公開部分的傾印」（dumps of the public part of Google's Knowledge Graph），但這僅止於歷史性的前身資料，且該資料自 2016 年起即凍結[^freebase-wiki]。

---

## 5. 真正開放的那些圖：Wikidata 與 Data Commons

### 5.1 Wikidata（Google 官方推薦的開放替代品）

Wikidata 由維基媒體基金會（Wikimedia Foundation）託管，自 2012 年 10 月 29 日上線，是供人類與機器讀取及編輯的協作式知識庫[^wikidata-main][^wikidata-wiki]。其官方自我描述為：

> 「Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.」
> （Wikidata 是一個免費且開放的知識庫，人類與機器皆可讀取與編輯。）[^wikidata-main]

**授權**：所有結構化資料（主命名空間、Property、Lexeme 與 EntitySchema 命名空間）以 Creative Commons Zero（CC0）釋出至公共領域[^wikidata-licensing]：

> 「All structured data (i.e. the main, Property, Lexeme, and EntitySchema namespaces) is released into the public domain under Creative Commons Zero.」[^wikidata-licensing]

**資料傾印**：Wikidata 提供完整資料傾印，主要位於 `https://dumps.wikimedia.org/wikidatawiki/entities/`，格式包含 JSON（每週產生一次，單一檔案可達 130 GiB 以上）、RDF（Turtle 與 NTriples，含 full／truthy／lexeme 變體）與 XML；另提供增量傾印與第三方工具 WDumper 供客製化子集[^wikidata-download]。

**規模（2026 年 12 月 5 日查核）**：Special:Statistics 頁面顯示內容頁（items）為 **124,247,312** 項、總編輯數 **2,577,386,680** 次、活躍使用者（近 30 天）**52,524** 人、註冊使用者 8,283,665 人；屬性共 **14,073** 條[^wikidata-stats][^wikidata-props]。維基百科條目另引述 Wikidata 約有 16 億條語句（2025 年初）與 RDF 展開後約 160 億條三元組[^wikidata-wiki]。

### 5.2 Google Data Commons（同樣開放，但不同資料集）

需要特別澄清：**Data Commons 不是 Google 搜尋用的知識圖譜**。它是 Google 另一項獨立的開源計畫，聚焦於公開統計資料（人口、經濟、健康等），而非人物／地點／事物的實體定義[^datacommons-whatis][^datacommons-faq]。

- 官方描述：「Data Commons offers a unified view of large-scale, public, statistical data, created by organizations across the world.」（Data Commons 提供由世界各地組織所建立之大規模公開統計資料的統一視圖。）[^datacommons-whatis]
- 授權：知識圖譜與資料集彙編為 **CC BY 4.0**；REST API 與 R/Python 函式庫為 **Apache License 2.0**；來源資料各自的授權則依來源而異[^datacommons-faq]
- 下載：**不提供全量下載**。官方 FAQ 明言：「...you cannot download all the data. You can download all the data pertaining to a specific subset of metrics (variables).」（你無法下載全部資料，但可下載特定指標子集的全部資料。）[^datacommons-faq]
- 與搜尋的關係：Data Commons 的統計資料會在 Google 搜尋中被引用（例如「越南的平均壽命」查詢會回傳 Data Commons 的時序圖），但這屬於搜尋結果層面的整合，並非把搜尋知識圖譜開放出來[^datacommons-whatis]

---

## 6. 關係圖

```mermaid
graph TD
    subgraph Closed["封閉：Google 內部"]
        GKG["Google 知識圖譜<br/>(2012-05-16 發布)<br/>約 50 億實體 / 5000 億事實<br/>無 dump、無公開編輯路徑"]
    end

    subgraph Conditional["有條件開放：查詢 API"]
        Legacy["舊版 Knowledge Graph Search API<br/>kgsearch.googleapis.com<br/>僅回傳個別實體，非互連圖"]
        EKGG["Enterprise Knowledge Graph<br/>Basic / Advanced 版<br/>需 API key"]
    end

    subgraph Open["開放：可下載、可編輯"]
        WD["Wikidata<br/>CC0 公共領域<br/>約 1.24 億項 + 完整傾印"]
        DC["Google Data Commons<br/>CC BY 4.0<br/>公開統計資料，僅可分項下載"]
    end

    subgraph Historical["歷史：已關閉但傾印尚存"]
        FB["Freebase<br/>2016-05-02 關閉<br/>CC-BY 傾印仍提供"]
    end

    GKG -->|"提供查詢"| Legacy
    GKG -->|"提供查詢"| EKGG
    FB -->|"2010 收購、曾為架構藍本"| GKG
    FB -->|"2014 宣布、2015-2016 遷移"| WD
    Legacy -.->|"Google 建議需要圖資料者改用"| WD
    EKGG -.->|"同上建議"| WD
    GKG -.->|"不同資料集，僅搜尋層整合"| DC
```

---

## 7. 結論

1. **Google 知識圖譜本體是封閉的私有資料集。** 沒有官方資料傾印，沒有公開的 SPARQL 端點，沒有公眾可循的編輯或資料取得路徑[^kg-wiki][^kg-api]。
2. **Google 自己暗示了它的不可取用性。** 官方 API 文件建議需要互連實體圖的人改用 Wikidata 傾印[^kg-api]。
3. **有條件開放的是「查詢」，不是「資料」。** Knowledge Graph Search API（及其後繼的 Enterprise Knowledge Graph Basic/Advanced 版）只能查詢個別實體，無法匯出整張圖[^kg-api][^ekgg-editions]。
4. **Google 曾擁有真正開放的知識庫（Freebase），但已於 2016 年關閉**，資料轉往 Wikidata；其歷史傾印雖仍可下載，卻不代表現行 Google 知識圖譜[^freebase][^freebase-wiki]。
5. **真正開放且可完整下載的對應物是 Wikidata（CC0）**；Google 自家的 Data Commons 雖同樣開放，卻是聚焦統計資料的另一套系統[^wikidata-licensing][^datacommons-faq]。

---

## 8. 批判性反思（來源評估）

- **一手 vs 二手**：本報告的核心結論主要建立在一手來源上，即 Google 自家的 API 文件、知識面板說明、遷移指南，以及 Freebase 傾印頁面。二手來源（維基百科）僅用於補充時間軸與規模數字。
- **一句關鍵引文的取證難度**：第 2.2 節的 API 註記（「...we recommend using data dumps from Wikidata instead.」）**未能透過直接抓取 HTML 取得**。Google Developers 網站以客戶端 JavaScript 渲染此類註記方塊，因此伺服器端 HTML 不含該文字。該句的存在由三個獨立訊號交叉佐證：Google 搜尋索引中的摘要、第三方技術部落格對該句的引用，以及 Google Cloud 文件頁面上語句相近的變體。因此對該句的「確切用字」宜保留小心，但其「Google 建議改用 Wikidata」的實質結論有多重佐證。
- **產品狀態的時效矛盾**：Enterprise Knowledge Graph 首頁標示為「Preview」（Pre-GA，按現狀提供），但 overview／editions／search-api 等子頁面在 2026-12-03 的版本中並未標示 Preview。此為官方文件內部的時效不一致，讀者引用產品成熟度時應以最新頁面為準。
- **數字的一致性**：Wikidata 不同頁面給出的數字略有出入（例如 Main Page 顯示 124,247,258 個資料實體，Special:Statistics 顯示 124,247,312 個內容頁），差異來自抓取時間點與統計口徑（資料實體含屬性與詞位，內容頁僅計 items）。本報告以 Special:Statistics 的即時數字為主，並標註查核日期。
- **偏差風險**：本主題的資訊來源高度集中於 Google 自家文件與維基媒體計畫，Google 對其知識圖譜的內部實作幾乎不公開，因此「封閉」的結論主要來自「未見任何開放措施」與官方自述的邊界，而非某份明確的「我們不開放」聲明。此屬舉證上的固有缺口，已於第 2.1 節以維基百科所述「無官方實作文件」佐證。

---

## 參考文獻

[^kg-blog]: Singhal, A. (2012, May 16). Introducing the Knowledge Graph: Things, not strings. *Google Official Blog*. Retrieved 2026-12-05, from https://blog.google/products/search/introducing-knowledge-graph-things-not/

[^kg-wiki]: Knowledge Graph (Google). (n.d.). In *Wikipedia*. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/Knowledge_Graph_(Google)

[^kg2020]: Google. (2020, May 20). About the Knowledge Graph and knowledge panels. *Google Official Blog*. Retrieved 2026-12-05, from https://blog.google/products/search/about-knowledge-graph-and-knowledge-panels/

[^support]: Google. (n.d.). How Google's Knowledge Graph works. *Knowledge Panel Help*. Retrieved 2026-12-05, from https://support.google.com/knowledgepanel/answer/9787176

[^kg-api]: Google. (n.d.). Google Knowledge Graph Search API. *Google for Developers*. Retrieved 2026-12-05, from https://developers.google.com/knowledge-graph/

[^ekgg-overview]: Google. (n.d.). Enterprise Knowledge Graph overview. *Google Cloud*. Retrieved 2026-12-05, from https://cloud.google.com/enterprise-knowledge-graph/docs/overview

[^ekgg-editions]: Google. (n.d.). Editions. *Google Cloud, Enterprise Knowledge Graph*. Retrieved 2026-12-05, from https://cloud.google.com/enterprise-knowledge-graph/docs/editions

[^ekgg-search-api]: Google. (n.d.). Search API quickstart. *Google Cloud, Enterprise Knowledge Graph*. Retrieved 2026-12-05, from https://cloud.google.com/enterprise-knowledge-graph/docs/search-api

[^ekgg-migrate]: Google. (n.d.). Migrate from legacy Google Knowledge Graph Search API. *Google Cloud, Enterprise Knowledge Graph*. Retrieved 2026-12-05, from https://cloud.google.com/enterprise-knowledge-graph/docs/migrate

[^metaweb]: Menzel, J. (2010, July 16). Deeper understanding with Metaweb. *Google Official Blog*. Retrieved 2026-12-05, from https://googleblog.blogspot.com/2010/07/deeper-understanding-with-metaweb.html

[^freebase]: Google. (2023-11-20). Freebase Data Dumps. *Google for Developers*. Retrieved 2026-12-05, from https://developers.google.com/freebase/

[^freebase-wiki]: Freebase (dataset). (n.d.). In *Wikipedia*. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/Freebase_(dataset)

[^wikidata-main]: Wikidata. (n.d.). Main Page. *Wikidata*. Retrieved 2026-12-05, from https://www.wikidata.org/wiki/Wikidata:Main_Page

[^wikidata-licensing]: Wikidata. (n.d.). Wikidata:Licensing. *Wikidata*. Retrieved 2026-12-05, from https://www.wikidata.org/wiki/Wikidata:Licensing

[^wikidata-stats]: Wikidata. (n.d.). Special:Statistics. *Wikidata*. Retrieved 2026-12-05, from https://www.wikidata.org/wiki/Special:Statistics

[^wikidata-props]: Wikidata. (n.d.). Wikidata:List of properties. *Wikidata*. Retrieved 2026-12-05, from https://www.wikidata.org/wiki/Wikidata:List_of_properties

[^wikidata-download]: Wikidata. (n.d.). Wikidata:Database download. *Wikidata*. Retrieved 2026-12-05, from https://www.wikidata.org/wiki/Wikidata:Database_download/en

[^wikidata-wiki]: Wikidata. (n.d.). In *Wikipedia*. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/Wikidata

[^datacommons-whatis]: Data Commons. (n.d.). What is Data Commons?. *Data Commons Documentation*. Retrieved 2026-12-05, from https://docs.datacommons.org/what_is.html

[^datacommons-faq]: Data Commons. (n.d.). Frequently asked questions. *Data Commons*. Retrieved 2026-12-05, from https://datacommons.org/faq
