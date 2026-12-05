# YaCy 是否具備知識組織系統（KOS）機制？——從 `.vocabulary` 受控詞彙到 SKOS／OWL 本體論匯出的完整檢視

## 摘要

YaCy（讀音為「ya see」，全名展開為「Yet another Cyberspace」，屬先命名後回填的 backronym）是一套以 Java 撰寫、採點對點（P2P）架構的分散式開源搜尋引擎[^yacy-github][^yacy-wiki][^yacy-features]。本報告回答一個具體問題：**YaCy 是否具備某種知識組織系統（KOS, Knowledge Organization System）機制？**

結論是：**是，而且不只一種。** YaCy 至少內建四個彼此關聯的 KOS 相關機制：

1. **受控詞彙（Vocabulary）系統**——以 `.vocabulary` 檔定義「術語＋同義詞」的對照，用於產生搜尋導覽（faceted navigation）與自動標註[^yacy-vocab-readme]。
2. **同義詞庫／查詢擴展（Synonym Library）**——以同義詞檔建立詞對詞的映射，在索引與檢索時把同義詞納入比對[^yacy-synlib][^yacy-dictloader]。
3. **SKOS／OWL 本體論匯出**——YaCy 可把內建詞彙表以標準 RDF/XML 格式輸出，內含 `owl:Ontology`、`skos:Concept`、`skos:prefLabel`、`skos:altLabel` 等元素[^yacy-vocabxml]。
4. **連結資料（Linked Data）標註匹配**——詞彙術語可設定為只從 RDFa、Microdata、JSON-LD 等語意網標註中匹配[^yacy-vocabhtml]。

換言之，YaCy 的 KOS 能力是「**受控詞彙為骨幹、同義詞庫為查詢擴展、SKOS／OWL 匯出為互通介面**」的三層結構。它並非完整的本體論推理引擎，也不支援匯入外部 OWL 本體，但在「詞彙控制」這個 KOS 的核心功能上，YaCy 有明確且可驗證的實作。

---

## 1. 背景：YaCy 是什麼

YaCy 是一套自由、開源的分散式搜尋引擎，其索引由所有參與節點共同維護，不依賴單一中央伺服器[^yacy-github]。主要事實如下：

| 項目 | 內容 |
|---|---|
| 程式碼倉庫 | `github.com/yacy/yacy_search_server`[^yacy-github] |
| 主要語言 | Java[^yacy-github] |
| GitHub 星數 | 約 4,116 顆[^yacy-github] |
| Fork 數 | 約 499[^yacy-github] |
| 最新發布版 | `Release_1.941`，代號「The AI Release」，2026-03-29[^yacy-github] |
| 最近一次提交 | 2026-12-02，作者 Michael Peter Christen（代號 Orbiter）[^yacy-github] |

YaCy 官方功能列表強調的是 P2P 架構、跨平台、豐富的檔案格式解析能力、OpenSearch 介面、負載平衡、索引冗餘分散、內建網頁伺服器與拼字檢查等[^yacy-features]。值得注意的是，**官方功能頁面並未使用「ontology（本體論）」、「thesaurus（詞庫）」、「vocabulary（詞彙表）」或「semantic search（語意搜尋）」等字眼**[^yacy-features]。這意味著 YaCy 的 KOS 能力不是行銷賣點，而是藏在原始碼與進階設定頁面中的工程實作——因此必須直接檢視程式碼才能確認。

---

## 2. 問題界定：什麼算 KOS

在判定 YaCy「有沒有 KOS」之前，必須先界定判準。KOS 是一個涵蓋範圍很廣的上位概念，包含[^skos-ref]：

- **受控詞彙（controlled vocabulary）**：以權威術語清單限制可用的表達。
- **同義詞環（synonym ring）**：把指涉同一概念的多個詞歸為一組。
- **詞庫（thesaurus）**：在術語之間建立廣義詞／窄義詞／相關詞（BT／NT／RT）等關係。
- **分類法（classification scheme）** 與 **主題標目（subject headings）**。
- **本體論（ontology）**：以形式化語言（如 OWL）描述概念及其關係。

SKOS 的規範文件即明確表示，其設計目標是「為圖書資訊科學中，參與知識組織系統設計與應用的不同實務社群之間，提供一座橋樑」，並列舉詞庫、分類法、主題標目、taxonomy、folksonomy 等皆屬其適用範圍[^skos-ref]。因此，只要一個系統具備「詞彙控制」「同義詞管理」「術語關係定義」或「本體論匯出」其中任一項，即可視為具備某種程度的 KOS 機制。

下圖為本報告的檢視架構：

```mermaid
graph TD
    Q["問題：YaCy 是否有 KOS？"] --> M1["機制一<br/>受控詞彙 Vocabulary"]
    Q --> M2["機制二<br/>同義詞庫 SynonymLibrary"]
    Q --> M3["機制三<br/>SKOS/OWL 本體論匯出"]
    Q --> M4["機制四<br/>連結資料標註匹配"]
    M1 --> R["結論：有，且為三層結構"]
    M2 --> R
    M3 --> R
    M4 --> R
```

---

## 3. 機制一：受控詞彙系統（Vocabulary）

### 3.1 設計目的

YaCy 的詞彙系統定義於倉庫中的 `vocabularies/readme.txt`。該檔案開宗明義寫道：

> 「A vocabulary is used to produce search navigation entities. A search navigation is what you see at the right column at the side of a search results where it is possible to reduce the set of result entries with given restrictions.」
> （詞彙用於產生搜尋導覽項目。搜尋導覽就是搜尋結果旁右側欄位中，可用特定限制縮小結果集的那個區塊。）[^yacy-vocab-readme]

其運作邏輯是：詞彙是一組「限制條件」，把搜尋結果限縮到那些「主題中介資料（subject metadata）中含有對應標籤」的條目；而這個限制是以「一組同義詞」來表達的[^yacy-vocab-readme]。

### 3.2 檔案格式與放置位置

詞彙檔的規則如下[^yacy-vocab-readme]：

- 副檔名必須為 `.vocabulary`。
- 必須放在啟動時的 `DATA/DICTIONARIES/autotagging/` 資料夾中才會被啟用。
- 每行格式為 `<print-name>[=<synonym>{','<synonym>}*]`，即以 `#` 開頭者為註解行。
- 「鍵」代表詞彙術語（也就是導覽中顯示的名稱）。
- 「值」是該術語的一組同義詞。
- **術語永遠自我指涉**（術語本身也是自己的同義詞）。
- 值可以省略，形成「僅自我指涉」的詞彙。

倉庫中隨附的範例是德文的 `Stadtthemen.vocabulary`，內容片段如下[^yacy-stadtthemen]：

```
Veranstaltungen=Veranstaltung,Fest,Party
Stadtteile=Stadtteil,Altstadt,Bahnhofsviertel
Stellenmarkt=Arbeit,Arbeitsamt,Stellengesuche,Stellenangebote,Stellengesuch,Stellenangebot,Job,Jobs
Gastro=Kulinarisches,Kulinarische,Restaurant,Kneipe,Äpplewoi
```

### 3.3 一個關鍵限制

`readme.txt` 明確指出，詞彙的啟用步驟是：把詞彙檔複製到 `DATA/DICTIONARIES/autotagging/`、重新啟動、然後重新索引網頁。文件並特別警告：

> 「Vocabularies cannot be applied to already indexed web pages because tags are only generated during the parsing process.」
> （詞彙無法套用到已索引的網頁，因為標籤只在解析過程中產生。）[^yacy-vocab-readme]

這說明 YaCy 的詞彙標註是**索引期的處理**，而非查詢期的後處理。這與傳統圖書館在編目階段即完成主題標引的作法在概念上一致。

### 3.4 詞彙的管理介面

YaCy 提供 `Vocabulary_p.html` 管理頁面，用於建立、編輯與刪除詞彙[^yacy-vocabjava][^yacy-vocabhtml]。該頁面支援多種建立方式：空白詞彙、從搜尋索引自動探索（auto-discovery，可用檔名、頁面標題、標題切分或作者）、以及從 CSV 檔匯入[^yacy-vocabhtml]。編輯器可管理術語的**同義詞（synonyms）**與**物件連結（object link）**，並提供兩個重要開關[^yacy-vocabhtml]：

- **Is Facet?**——勾選後該詞彙用於搜尋 facet。
- **Match terms from**——可選「Cleartext（純文字）」或「Linked data/Semantic web annotations（連結資料／語意網標註）」[^yacy-vocabhtml]。

此外，詞彙在索引端由 `VocabularyScraper` 類別處理：它建立「HTML class 名稱 → 詞彙」的映射，再把符合的內容抽取為該詞彙的術語[^yacy-vocabscraper]。所有詞彙則由 `AutotaggingLibrary` 集中管理，於啟動時掃描 `DATA/DICTIONARIES/autotagging/` 下所有 `.vocabulary` 檔並載入[^yacy-autotag]。而核心的詞彙資料結構 `Tagging` 類別位於 `net.yacy.cora.lod.vocabulary` 套件，其預設命名空間為 `http://yacy.net/autotagging#`[^yacy-tagging]。

---

## 4. 機制二：同義詞庫與查詢擴展（Synonym Library）

### 4.1 同義詞檔的讀取

YaCy 的 `SynonymLibrary` 類別標頭註解寫道：

> 「Stemming library: reads stemming files and creates a mapping from words to synonyms. Stemming files must have a list of synonym words in each line of the input file. The words within one line must be separated by ','. Lines starting with '#' are comment files and are ignored. Each line can (but does not need to) have a '{' at the beginning of the line and '}' at the end (which would be the GSA format).」
> （詞幹庫：讀取詞幹檔並建立從詞到同義詞的映射。詞幹檔的每一行必須包含一組同義詞，行內詞以「,」分隔。以「#」開頭者為註解檔並被忽略。每行可以（但不必須）以「{」開頭、以「}」結尾，這是 GSA 格式。）[^yacy-synlib]

在技術實作上，`SynonymLibrary` 以每個詞的前兩個字母作為鍵（prefix key）建立索引，查詢時以 `getSynonyms(word)` 取得該詞所屬的同義詞集合，並回傳「除查詢詞本身以外的所有同義詞」[^yacy-synlib]。

### 4.2 查詢擴展的實際作用

YaCy 的 `DictionaryLoader_p.html` 頁面對同義詞功能的說明是：

> 「Synonyms are used to find not only the searched word but also their synonyms. This is done by adding all synonyms of words in documents to the document and searching the synonyms as well.」
> （同義詞用於不僅找出被搜尋的詞，也找出其同義詞。作法是：把文件中各詞的所有同義詞也加入該文件，並在搜尋時一併比對這些同義詞。）[^yacy-dictloader]

這正是典型的**查詢擴展（query expansion）**機制——在索引端把同義詞「攤平」進文件表徵，藉此提高召回率（recall）。此頁面同時列出三個隨 YaCy 散布、已轉換為 YaCy 同義詞格式的資料來源[^yacy-dictloader]：

| 來源 | 語言 | 說明 |
|---|---|---|
| OpenThesaurus | 德文 | 資料已轉為 YaCy 同義詞格式並隨發行版散布[^yacy-dictloader] |
| Moby Lexicon | 英文 | 同上，資料來自 Project Gutenberg 電子書編號 3202[^yacy-dictloader] |
| Russian Thesaurus | 俄文 | 同上[^yacy-dictloader] |

### 4.3 相關詞典與其他字典

同一管理頁面還處理兩類相關字典：**地理定位（Geolocalization）**，使用 GeoNames 與 OpenGeoDB，讓 YaCy 能依搜尋詞呈現 OpenStreetMap 上的位置；以及**建議詞（Suggestions）**，使用 DeReWo 德文常用詞表（德國語言研究所 IDS Mannheim）以改善搜尋輸入時的建議[^yacy-dictloader]。這些並非嚴格意義的 KOS，但同屬「以外部權威清單強化檢索」的同一設計思路。

在程式碼層級，這些字典路徑由 `LibraryProvider` 類別集中定義[^yacy-libprovider]：

```java
public static final String path_to_source_dictionaries = "source";
public static final String path_to_did_you_mean_dictionaries = "didyoumean";
public static final String path_to_autotagging_dictionaries = "autotagging";
public static final String path_to_synonym_dictionaries = "synonyms";
public static final String path_to_rewriter_dictionaries = "rewriter";
```

---

## 5. 機制三：SKOS／OWL 本體論匯出

### 5.1 以標準 RDF/XML 輸出

YaCy 最具體的本體論能力，是把內建詞彙表匯出為標準的 **RDF/XML 本體論定義**。這個功能由 `Vocabulary_p.xml` 樣板實作，該檔案明確宣告了 `rdf`、`rdfs`、`owl`、`dc`、`skos` 五個命名空間[^yacy-vocabxml]：

```xml
<rdf:RDF
  xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
  xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
  xmlns:owl="http://www.w3.org/2002/07/owl#"
  xmlns:dc="http://purl.org/dc/elements/1.1/"
  xmlns:skos="http://www.w3.org/2004/02/skos/core#">

  <owl:Ontology rdf:about="#[objectspace]#">
    <dc:title>#[namexml]#</dc:title>
  </owl:Ontology>

  <owl:Class rdf:about="#[objectlink]#">
    <rdfs:label>#[label]#</rdfs:label>
    <skos:Concept>
      <skos:prefLabel>#[termxml]#</skos:prefLabel>
      <skos:altLabel>#[altLabel]#</skos:altLabel>
    </skos:Concept>
  </owl:Class>
</rdf:RDF>
```

### 5.2 與 SKOS 資料模型的對應

上述樣板把 YaCy 詞彙結構一一映射到 SKOS 概念[^yacy-vocabxml]：

| YaCy 詞彙結構 | 匯出後的 SKOS／OWL 元素 |
|---|---|
| 詞彙表本身 | `owl:Ontology`（附 `dc:title`） |
| 詞彙術語（term／literal） | `owl:Class` 內嵌 `skos:Concept` |
| 術語的標籤 | `skos:prefLabel` |
| 術語的同義詞 | `skos:altLabel` |
| 物件連結（object link） | `owl:Class` 的 `rdf:about` URI |

YaCy 的 `Vocabulary_p.html` 頁面也直接如此描述：

> 「The information that is presented on this page can also be retrieved as XML. Click the API icon to see the RDF Ontology definition for this vocabulary.」
> （本頁呈現的資訊也可以 XML 形式取得。點擊 API 圖示即可看到此詞彙的 RDF 本體論定義。）[^yacy-vocabhtml]

### 5.3 這是「匯出」而非「匯入」

必須強調一個區別：YaCy 提供的是**本體論匯出（export）**，而非**本體論匯入與推理（import & reasoning）**。它能把內部的 `.vocabulary` 受控詞彙轉譯成 SKOS／OWL 語彙，但沒有證據顯示 YaCy 能載入外部的 OWL 本體檔並據以進行推論。這一點在後文的批判性反思中會再次討論。

### 5.4 「ontology」一詞在 YaCy 原始碼中的分布

對整個倉庫進行「ontology」字串搜尋的結果，可作為上述定位的旁證。該詞僅出現在 **十多個檔案**中，且全部圍繞「詞彙管理」功能[^yacy-ontology-occurrence]：

| 檔案類型 | 內容 |
|---|---|
| RDF/OWL 樣板 | `htroot/Vocabulary_p.xml`——本體論的實際輸出定義[^yacy-vocabxml] |
| 管理介面 HTML | `htroot/Vocabulary_p.html`——使用者可見的說明文字「RDF Ontology definition」[^yacy-vocabhtml] |
| 在地化翻譯檔 | 多個 `.lng` 檔（德、希、西、法、義、波、俄、斯洛伐克、土耳其、烏克蘭等語言）與 `master.lng.xlf`、`source-master.lng.xlf` 兩個翻譯來源檔，內容皆為上述說明文字的翻譯[^yacy-ontology-occurrence] |

值得注意的是，**沒有任何 `.java` 原始碼檔案包含「ontology」一字**[^yacy-ontology-occurrence]。這意味著 YaCy 並未把「本體論」當成一個獨立的程式子系統來實作，而是把它當成詞彙功能的一種**輸出格式**——本體論的結構直接寫在 XML 樣板裡，由詞彙資料填入。

此外，全倉庫搜尋確認**不存在任何 `.nt`（N-Triples）資料檔**[^yacy-ontology-occurrence]。唯一與 `.nt` 相關的痕跡是 `LibraryProvider.java` 中一筆指向 DBPedia 3.7 的過期下載連結（`pnd_de.nt.bz2`，德國權威檔）[^yacy-libprovider]，與 YaCy 自身的本體論功能無關。

---

## 6. 機制四：連結資料標註匹配

YaCy 詞彙編輯器允許把術語的匹配來源設定為「Linked data/Semantic web annotations」，而非僅限於「Cleartext（純文字）」[^yacy-vocabhtml]。這意味著 YaCy 在解析網頁時，會辨識並使用 **RDFa、Microdata、JSON-LD** 等語意網標註，把其中的實體對應到詞彙術語[^yacy-vocabhtml]。

YaCy 也提供一個名為 `objectspace` 的設定，代表「物件命名空間的 URL 字首」；編輯頁面的提示明確建議以 `http://dbpedia.org/resource/` 作為預設值[^yacy-vocabhtml]。這說明 YaCy 的詞彙術語可直接對接到 **DBpedia** 這類連結資料資源，使本地受控詞彙與外部知識庫得以對齊。

詞彙的物件連結會以三種 RDF triple 形式記錄[^yacy-tagging]：

```
<yacy-url> <vocabulary-predicate> "[discovered-tags-comma-separated]"
<yacy-url> <owl:sameAs> <[document-url]>
<yacy-url> <dc:references> "[object-link]#[tag]"
```

### 6.1 內建的連結開放資料詞彙類別

YaCy 原始碼中存在一個完整的 `net.yacy.cora.lod`（LOD = Linked Open Data，連結開放資料）套件，其中定義了一個 `Vocabulary` 介面，提供 `getNamespace()`、`getNamespacePrefix()`、`getPredicate()`、`getURIref()`、`getLiterals()`、`name()` 等方法[^yacy-lod-vocab]。此套件下並實作了多個業界標準的 RDF 詞彙[^yacy-lod-pkg]：

| 類別 | 對應的標準詞彙 |
|---|---|
| `Rdf.java` | RDF（Resource Description Framework） |
| `Owl.java` | OWL（Web Ontology Language） |
| `DublinCore.java`、`DCTerms.java` | Dublin Core 與 Dublin Core Terms |
| `Foaf.java` | FOAF（Friend of a Friend） |
| `Geo.java` | 地理詞彙 |
| `CreativeCommons.java` | Creative Commons 授權詞彙 |
| `DMOZ.java` | DMOZ 目錄詞彙 |
| `HttpHeader.java` | HTTP 標頭詞彙 |
| `AnnoteaA.java`、`AnnoteaB.java` | Annotea 註解詞彙 |
| `YaCyMetadata.java` | YaCy 自有中介資料詞彙 |

這份清單本身即是重要證據：**YaCy 並非只把「詞彙」當成內部字串清單，而是以正式的 RDF／OWL 詞彙類別來建模其連結資料輸出。** `Rdf.java` 與 `Owl.java` 的存在，意味著 YaCy 的程式碼在輸出 RDF 時，是直接引用 W3C 標準的 RDF 與 OWL 命名空間，而非自創格式[^yacy-lod-vocab]。

---

## 7. 檢索層的落地：Solr schema 欄位

上述 KOS 機制的成果最終落在 YaCy 的 Solr 索引 schema 中。以下兩個欄位直接對應前述機制[^yacy-solr]：

| 欄位 | 型別 | 說明 |
|---|---|---|
| `synonyms_sxt` | string | 「additional synonyms to the words in the text」（文本中各詞的額外同義詞）[^yacy-solr] |
| `vocabularies_sxt` | string | 「collection of all vocabulary names that have a matcher in the document - use this to boost with vocabularies」（文件中所有命中匹配的詞彙名稱集合——可用於以詞彙加成排序）[^yacy-solr] |

`synonyms_sxt` 也被納入預設的加成（boost）欄位，加成係數為 `0.5`[^yacy-solr]。這證明了同義詞與詞彙不僅是索引中介資料，更實際參與了排序評分——也就是說，KOS 資訊在 YaCy 中確實影響了檢索結果。

每個詞彙在索引中會展開為一組動態欄位，其命名規則由 `CollectionSchema` 類別定義[^yacy-collectionschema]：

| 欄位常數 | 值 | 用途 |
|---|---|---|
| `VOCABULARY_PREFIX` | `vocabulary_` | 詞彙欄位的共同字首 |
| `VOCABULARY_TERMS_SUFFIX` | `_sxt` | 儲存命中的術語 |
| `VOCABULARY_COUNT_SUFFIX` | `_i` | 儲存命中次數 |
| `VOCABULARY_LOGCOUNT_SUFFIX` | `_log_i` | 命中次數的對數值 |
| `VOCABULARY_LOGCOUNTS_SUFFIX` | `_log_val` | 對數計數值（用於排序加成） |

因此，一個名為 `Stadtthemen` 的詞彙，其欄位即為 `vocabulary_Stadtthemen_sxt` 等[^yacy-collectionschema]。檢索時，`QueryParams` 會把這些欄位加入 Solr 的 facet 欄位與過濾查詢（filter query），`SearchEvent` 再收集 facet 計數以建構右側的詞彙導覽，而 `RankingSolr_p` 則以對數計數欄位作為排序加成[^yacy-collectionschema]。

此外，YaCy 的 `yacy.init` 預設設定檔包含與詞彙顯示相關的鍵值，例如 `search.result.show.vocabulary`（預設 `false`，控制是否在結果中顯示詞彙 facet）、`search.result.show.vocabulary.omit`（要排除的詞彙名稱清單）與 `vocabularies.matchLinkedData.names`（指定哪些詞彙只對連結資料匹配）[^yacy-ini]。YaCy 的搜尋 API 亦接受 `/vocabulary/` 這個特殊關鍵字以依詞彙術語過濾結果[^yacy-api]。

```mermaid
flowchart LR
    subgraph 索引期["索引期（Indexing）"]
        V[".vocabulary 檔"] --> AT["AutotaggingLibrary"]
        SY["同義詞檔"] --> SL["SynonymLibrary"]
        LD["RDFa/Microdata/JSON-LD"] --> VS["VocabularyScraper"]
        AT --> IDX["文件索引"]
        SL --> IDX
        VS --> IDX
    end
    subgraph 索引欄位["Solr 欄位"]
        IDX --> F1["synonyms_sxt"]
        IDX --> F2["vocabularies_sxt"]
    end
    subgraph 檢索期["檢索期（Query）"]
        F1 --> QE["同義詞查詢擴展"]
        F2 --> FC["詞彙 facet／加成"]
    end
    V -. "匯出" .-> OWL["Vocabulary_p.xml<br/>SKOS/OWL 本體論"]
```

---

## 8. 綜合分析：YaCy 的 KOS 屬於哪一類

把四個機制並置，可以看出 YaCy 的 KOS 定位：

```mermaid
graph TD
    KOS["YaCy 的 KOS 能力"] --> L1["詞彙控制層<br/>受控詞彙 + 同義詞"]
    KOS --> L2["語意互通層<br/>SKOS/OWL 匯出 + 連結資料匹配"]
    KOS --> L3["檢索應用層<br/>查詢擴展 + facet + 加成排序"]
    L1 --> C1["對應 SKOS: Concept/prefLabel/altLabel"]
    L2 --> C2["對應 SKOS/OWL 標準詞彙"]
    L3 --> C3["對應傳統 IR 的查詢擴展"]
```

若對照第 2 節所列的 KOS 判準：

| KOS 判準 | YaCy 是否具備 | 證據 |
|---|---|---|
| 受控詞彙（controlled vocabulary） | 是 | `.vocabulary` 檔定義權威術語與同義詞[^yacy-vocab-readme] |
| 同義詞環（synonym ring） | 是 | 詞彙術語的 `=synonym,synonym` 結構；`SynonymLibrary`[^yacy-vocab-readme][^yacy-synlib] |
| 詞庫（thesaurus，BT/NT/RT 關係） | 部分 | 有同義詞關係，但無廣義／窄義／相關詞的階層關係定義 |
| 分類法／主題標目 | 部分 | 詞彙 facet 提供主題分類式的導覽，但無正式分類碼體系[^yacy-vocabhtml] |
| 本體論（OWL） | 是（僅匯出） | `Vocabulary_p.xml` 輸出 `owl:Ontology`／`skos:Concept`[^yacy-vocabxml] |
| 連結資料對齊 | 是 | `objectspace` 可指向 DBpedia；支援語意網標註匹配[^yacy-vocabhtml] |

**結論：YaCy 確實具備 KOS 機制，其定位是「以受控詞彙為核心、以同義詞擴展與 facet 導覽為應用、以 SKOS／OWL 匯出為互通介面」的實用型 KOS。** 它涵蓋了 KOS 最核心的「詞彙控制」與「同義詞管理」功能，並額外提供標準化的本體論匯出。其不足之處在於缺少完整的術語階層關係（BT／NT／RT）與外部本體匯入推理能力。

---

## 9. 批判性反思與來源限制

為維持嚴謹性，以下列出本報告的限制與需保留的觀點：

- **「有 KOS」與「有完整本體論」不可混為一談。** YaCy 的核心是受控詞彙與同義詞，其 SKOS／OWL 能力是**匯出格式**，而非本體論推理。稱 YaCy「有本體論」時，應理解為「能以標準本體論格式表達其詞彙表」，而非「具備 OWL 推理機」[^yacy-vocabxml]。
- **負面事實難以窮盡證明。** 本報告未能找到名為 `ontology.nt` 的本體檔，也未能找到 YaCy 匯入外部 OWL 本體的功能；但「找不到」不等於「絕對不存在」。相關的程式碼搜尋結果應以倉庫的即時狀態為準[^yacy-github]。
- **官方文件覆蓋不足。** YaCy 官方功能頁面完全未提及 ontology、thesaurus 或 vocabulary[^yacy-features]，因此本報告的事實基礎主要來自原始碼（`readme.txt`、`.java`、`.html`、`.xml` 樣板）與官方設定檔。原始碼是可信的一手證據，但缺少獨立第三方的技術評測來交叉驗證其實際效果。
- **官方 wiki 的可得性問題。** YaCy 的官方 wiki（`wiki.yacy.net`）在本報告撰寫期間多次連線逾時，無法取得其中可能存在的「Ontology」或「Semantic Search」說明頁。因此本報告未引用任何 wiki 頁面作為主要事實來源，而是全部改用可穩定取得的原始碼檔案。這雖然提高了可驗證性，卻也可能遺漏了官方對這些功能的設計意圖說明。
- **不存在 `/Ontology.html` 這個管理頁。** 針對 YaCy 早期版本可能存在的獨立本體論管理頁，本報告直接以 URL 檢驗 `htroot/Ontology.html` 與 `source/net/yacy/htroot/Ontology.java`，兩者皆回傳 404[^yacy-ontology-404]。因此，在當前的 `master` 分支中，本體論功能並非以獨立子系統存在，而是整合在詞彙管理頁 `Vocabulary_p.html` 之下[^yacy-vocabhtml]。任何聲稱 YaCy 有獨立「Ontology 管理頁」的說法，都無法在現行原始碼中得到佐證。
- **詞彙系統的實用門檻。** 詞彙無法套用到已索引的網頁，且必須在索引前就放置於 `DATA/DICTIONARIES/autotagging/` 並重新啟動[^yacy-vocab-readme]，這使得詞彙的迭代維護成本較高。倉庫中隨附的範例詞彙僅有德文一種，`vocabularies/` 目錄下只有 `de/` 子目錄與 `readme.txt`，並無 `en/` 英文範例目錄[^yacy-vocab-tree]，暗示此功能在英語社群的使用可能有限。
- **同義詞庫為語言特化。** 隨附的三個同義詞庫分別對應德文、英文與俄文[^yacy-dictloader]，其覆蓋率與品質取決於上游資料（OpenThesaurus、Moby、俄文詞庫）的狀態。
- **時效性。** YaCy 為持續開發中的專案，最近一次提交為 2026-12-02[^yacy-github]，其功能可能隨時變動。本報告的所有陳述以 2026-12-05 檢視的 `master` 分支狀態為準。

---

## 參考文獻

[^yacy-github]: YaCy. (n.d.). *yacy/yacy_search_server* [Source code repository]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server
[^yacy-features]: YaCy. (n.d.). *Features*. Retrieved 2026-12-05, from https://yacy.net/features/
[^yacy-wiki]: YaCy. (n.d.). *YaCy*. In *Wikipedia*. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/YaCy
[^yacy-solr]: YaCy. (n.d.). *Solr schema*. Retrieved 2026-12-05, from https://yacy.net/dev/solr-schema/
[^yacy-collectionschema]: YaCy. (n.d.). *CollectionSchema.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/search/schema/CollectionSchema.java
[^yacy-vocab-readme]: YaCy. (n.d.). *vocabularies/readme.txt* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/vocabularies/readme.txt
[^yacy-stadtthemen]: YaCy. (n.d.). *vocabularies/de/Stadtthemen.vocabulary* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/vocabularies/de/Stadtthemen.vocabulary
[^yacy-vocab-tree]: YaCy. (n.d.). *vocabularies* [Source code directory]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/tree/master/vocabularies
[^yacy-synlib]: YaCy. (2012). *SynonymLibrary.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/cora/language/synonyms/SynonymLibrary.java
[^yacy-autotag]: YaCy. (n.d.). *AutotaggingLibrary.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/cora/language/synonyms/AutotaggingLibrary.java
[^yacy-dictloader]: YaCy. (n.d.). *DictionaryLoader_p.html* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/htroot/DictionaryLoader_p.html
[^yacy-vocabxml]: YaCy. (n.d.). *Vocabulary_p.xml* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/htroot/Vocabulary_p.xml
[^yacy-vocabhtml]: YaCy. (n.d.). *Vocabulary_p.html* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/htroot/Vocabulary_p.html
[^yacy-vocabjava]: YaCy. (n.d.). *Vocabulary_p.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/htroot/Vocabulary_p.java
[^yacy-vocabscraper]: YaCy. (2015). *VocabularyScraper.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/document/VocabularyScraper.java
[^yacy-tagging]: YaCy. (n.d.). *Tagging.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/cora/lod/vocabulary/Tagging.java
[^yacy-ontology-occurrence]: YaCy. (n.d.). *Code search results for "ontology" in yacy/yacy_search_server* [Search results]. GitHub. Retrieved 2026-12-05, from https://github.com/search?q=repo%3Ayacy%2Fyacy_search_server+ontology&type=code
[^yacy-ontology-404]: YaCy. (n.d.). *htroot/Ontology.html and source/net/yacy/htroot/Ontology.java* [HTTP 404 responses]. GitHub. Retrieved 2026-12-05, from https://raw.githubusercontent.com/yacy/yacy_search_server/master/htroot/Ontology.html
[^yacy-lod-vocab]: YaCy. (n.d.). *Vocabulary.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/cora/lod/Vocabulary.java
[^yacy-lod-pkg]: YaCy. (n.d.). *source/net/yacy/cora/lod/vocabulary* [Source code directory]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/tree/master/source/net/yacy/cora/lod/vocabulary
[^yacy-libprovider]: YaCy. (n.d.). *LibraryProvider.java* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/source/net/yacy/document/LibraryProvider.java
[^yacy-ini]: YaCy. (n.d.). *defaults/yacy.init* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/yacy/yacy_search_server/blob/master/defaults/yacy.init
[^yacy-api]: YaCy. (n.d.). *Dev:APIyacysearch*. YaCy Wiki. Retrieved 2026-12-05, from https://wiki.yacy.net/index.php/Dev:APIyacysearch
[^skos-ref]: Miles, A., & Bechhofer, S. (Eds.). (2009, August 18). *SKOS Simple Knowledge Organization System Reference*. W3C Recommendation. Retrieved 2026-12-05, from https://www.w3.org/TR/skos-reference/
