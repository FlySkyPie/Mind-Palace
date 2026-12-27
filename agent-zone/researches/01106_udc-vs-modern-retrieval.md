# UDC（國際十進分類法）與現代檢索技術（全文搜尋、向量資料庫）之優劣比較

## 摘要

UDC（Universal Decimal Classification，國際十進分類法）是一套 19 世紀末誕生、至今仍由 UDC Consortium 維護的「分析—合成式」（analytico-synthetic，亦稱分面式 faceted）圖書分類法，用語言無關的數字與符號來描述複雜主題及其關係[^udc-wiki][^udcc-structure]。現代檢索技術則以三種典範為主：以倒排索引與 BM25 為核心的全文／關鍵字搜尋、以嵌入向量與近似最近鄰（ANN）為核心的向量資料庫／語意搜尋，以及融合兩者的混合檢索（hybrid search）[^beir][^hybrid-techsy]。本報告以「知識組織方式、成本、精確率與召回率、可擴展性、多語言、可解釋性、更新速度」等面向，系統比較 UDC 與現代檢索技術的優劣，並指出兩者並非互斥，而是分別擅長「概念層級的知識組織與瀏覽」與「文件層級的即時檢索與排序」，在實務上可藉由「UDC 作為結構化中介詮釋資料（metadata）＋BM25＋向量檢索＋重排序」的混合架構互補[^medley-slavic][^beir]。

---

## 一、UDC 是什麼

### 1.1 歷史與定位

UDC 由比利時文獻學家 Paul Otlet 與 Henri La Fontaine 於 19 世紀末在《Universal Bibliographic Repertory》計畫中發展而來。他們原本想把 Melvil Dewey 的十進分類法（DDC）翻譯成法文，但最終將 Dewey 純粹列舉式（enumerative）的分類改造成可「合成」複合主題的分類法，並把重複出現的概念抽離成獨立的輔助號碼表，因而成為歷史上第一套分析—合成式（分面式）分類法[^udcc-history][^udc-wiki]。第一版於 1905 年前後出版，約有 33,000 個細類；1991 年成立 UDC Consortium（UDCC），1992 年 1 月 1 日所有權移轉，同年完成權威版本 Master Reference File（MRF）[^udcc-history][^udcc-about]。

### 1.2 結構

UDC 的基本結構包括：10 個主類（main classes）、各主類的特別輔助表，以及適用於所有主題的通用輔助表（common auxiliary tables）[^udcc-structure]。

| 主類代號 | 主題 |
|---|---|
| 0 | 科學與知識、組織、電腦科學、資訊、文獻、圖書館學 |
| 1 | 哲學、心理學 |
| 2 | 宗教、神學 |
| 3 | 社會科學 |
| 4 | 空缺（原語言學已併入 8） |
| 5 | 數學、自然科學 |
| 6 | 應用科學、醫學、技術 |
| 7 | 藝術、娛樂、運動 |
| 8 | 語言學、文學 |
| 9 | 地理、歷史 |

主要輔助符號包括 `+`（併列）、`/`（連續擴展）、`:`（簡單關係）、`::`（固定順序）、`[ ]`（群組）、`*`（非 UDC 符號）、`A/Z`（字母延伸）；通用輔助號碼則涵蓋語言 `=...`、形式 `(0...)`、地點 `(1/9)`、人類族裔 `(=...)`、時間 `"..."`，以及性質／材料／關係與過程／人物等 `-0...` 特性[^udcc-structure]。透過這些分面元素，UDC 可以表達如「20 世紀英國歷史教科書」之類的複合主題（`94(410)"19"(075)`），或主題間的關係（`37:2` 表示教育與宗教的關係）[^udc-wiki][^udcc-structure]。

### 1.3 規模與應用現況

UDC Consortium 的官方事實表指出：UDC 現有大約 72,000 個細類（subdivisions），被翻譯為 57 種語言（詳細程度不一），使用於 135 個國家、約 150,000–250,000 個館藏或文獻集；最新 MRF 為 MRF12（2018 年 12 月），MRF13 規劃於 2026 年發布[^udcc-factsheet]。UDC 也被用於約 30 個國家的國家書目，以及大型索引資料庫（例如俄羅斯的 VINITI RAS 約 2,800 萬筆紀錄）[^udcc-collections][^udcc-users]。UDC 具有機讀格式（MRF，早期為 CDS/ISIS，現在以 MySQL 維護），並曾以 RDF／Linked Data 形式（udcdata.info、SKOS 化）發布，提供機器可讀的類目結構[^slavic-ld][^udcc-factsheet]。

---

## 二、現代檢索技術是什麼

### 2.1 全文搜尋與 BM25

全文搜尋的核心是**倒排索引**（inverted index）：對語料庫中每個詞彙，記錄它出現在哪些文件，並常結合 BM25 等排序函數，依詞頻（TF，含飽和參數 k1）、逆文件頻率（IDF）與文件長度正規化（參數 b）計算相關度[^bm25-beyond]。BM25 純屬詞彙層（lexical）比對，速度快、成本低、可解釋性高，能將分數拆解為各查詢詞的貢獻；但無法處理同義詞、改寫與跨語言語意對應[^hybrid-techsy][^beir]。

### 2.2 向量資料庫與語意搜尋

向量檢索以 transformer 等嵌入模型（如 Sentence-BERT）把文件與查詢編碼成固定維度的稠密向量，語意相近者在向量空間中距離相近，再以近似最近鄰（ANN，常見為 HNSW 圖索引）取回候選[^beir][^rag-survey]。其優點是能以「意義」而非「字面重疊」匹配，對改寫、同義詞與多語言查詢有較佳召回；缺點是對精確識別碼（SKU、錯誤碼、人名）不敏感、可解釋性低、需要嵌入模型與向量索引的運算成本，且領域落差大時零樣本表現可能不如 BM25[^beir][^hybrid-techsy]。

### 2.3 混合檢索

實務上常將 BM25 與向量檢索並行，再以倒數排名融合（Reciprocal Rank Fusion, RRF）或分數加權合併，必要時加上交叉編碼器重排序[^hybrid-techsy][^rrf]。研究顯示兩者互補：BM25 補足向量檢索對精確詞彙的不足，向量檢索補足 BM25 的語意落差[^beir][^hybrid-techsy]。

```mermaid
flowchart LR
  Q[使用者查詢] --> U[UDC 分面／類號篩選]
  Q --> B[BM25 倒排索引檢索]
  Q --> V[向量嵌入 ANN 檢索]
  U --> F[候選集合與 faceted 導覽]
  B --> F
  V --> F
  F --> R[重排序 Rerank／RRF 融合]
  R --> O[結果呈現與解釋]
  D[UDC 類目表 MRF／SKOS] --> U
  D --> X[自動分類 LLM／BERT 指派 UDC]
  X --> M[文件詮釋資料]
  M --> U
```

---

## 三、優劣比較總表

| 面向 | UDC（分面分類法） | 全文搜尋（倒排索引＋BM25） | 向量資料庫（嵌入＋ANN） | 混合檢索（BM25＋向量） |
|---|---|---|---|---|
| 匹配基礎 | 人工／專家建立的概念分類與符號組合 | 詞彙重疊與統計權重 | 向量空間中的語意鄰近 | 詞彙與語意並行 |
| 檢索對象 | 館藏／文件在知識體系中的位置 | 文件中的詞 | 文件與查詢的語意表徵 | 兩者 |
| 精確率 | 主題明確時高，但依分類員一致性而定 | 精確詞彙查詢（代號、姓名、法規）高 | 精確識別碼與罕用詞較弱 | 通常最佳 |
| 召回率 | 跨領域／綜合主題易漏（單一安置） | 同義詞、改寫時召回低 | 改寫與語意查詢召回高 | 高 |
| 複雜主題表達 | 強，可用分面合成表達關係與面向 | 僅能靠查詢詞組合 | 隱含於語意空間，難以表達結構化關係 | 可搭配中繼資料 |
| 多語言 | 符號語言無關，可作為跨語言切換語言 | 弱，詞形不同即失效 | 多語言嵌入模型可跨語言 | 視嵌入模型而定 |
| 建置成本 | 高（需專業分類員逐件分類） | 低（自動索引） | 中（嵌入模型＋向量索引維運） | 中高（兩套系統與融合邏輯） |
| 運算成本／延遲 | 查詢便宜，但前期人工成本高 | 低，CPU 即可，毫秒級 | 中，需 GPU 推論與 ANN 索引 | 疊加，需重排序更貴 |
| 可擴展性 | 差（人工分類無法隨資料量線性擴張） | 極佳 | 佳（取決於 ANN 索引） | 佳 |
| 一致性 | 中，分類員間歧異時有所聞 | 高（規則決定性） | 依模型版本而變 | 依融合方法而變 |
| 可解釋性 | 高（類號階層與符號語法可解讀） | 高（可拆解各詞貢獻） | 低（距離難以說明原因） | 中高 |
| 新概念更新速度 | 慢（委員會修訂，MRF 年度更新） | 快（新增文件即索引） | 快（重新嵌入即可） | 快 |
| 偏見 | 有，源於 19 世紀歐洲學科觀與分類員視角 | 有，源於語料與分詞 | 有，源於訓練資料與嵌入模型 | 疊加 |
| 最適合場景 | 實體排架、書目瀏覽、主題導覽、跨語言概念對照 | 精確查詢、代碼查詢、低成本大規模檢索 | 自然語言問答、語意相似、跨語言檢索 | 一般生產級搜尋與 RAG |

（表中各項判準分別整理自 UDC Consortium 結構與事實表、Slavic 的分面分類管理研究、BEIR 基準、BM25 與混合檢索技術文獻[^udcc-structure][^udcc-factsheet][^slavic-faceted][^beir][^bm25-beyond][^hybrid-techsy]。）

---

## 四、UDC 的優勢

### 4.1 分面合成，能精確描述複雜與關係型主題

UDC 是史上第一套分析—合成式分類法，可透過輔助表與連接符號，把地點、時間、語言、形式、材料、人物等面向任意組合，並表達主題之間的關係；這種語法使複合主題不必事先逐一列舉，也能維持階層與語法上的可解析性[^udcc-history][^udcc-structure][^udc-wiki]。相較之下，單純的關鍵字檢索只能靠查詢字串的共現，難以明確區分「A 對 B 的影響」與「A 與 B 的比較」等語意關係。

### 4.2 語言無關的符號系統，可作為跨語言切換語言

UDC 以數字與符號表示概念，不依賴特定自然語言，因此可作為不同語言主題詞表之間的中介「切換語言」（switching language），協助跨語言檢索與多語言館藏的主題對齊；UDC 已被翻譯成 57 種語言，並以 MRF 及 SKOS／Linked Data 形式提供機器可讀結構[^udcc-factsheet][^slavic-ld][^francu]。

### 4.3 階層性與學科安置，利於瀏覽與探索

UDC 的十進位階層記號具有「記號越長、主題越專指」的性質，刪去末位即可得到上位類；以學科為基礎的安置則讓同一學科領域的文獻集中排架（collocation），利於實體書架瀏覽與主題導覽[^udc-wiki][^udcc-structure]。這是搜尋引擎結果清單較難提供的「知識地圖」功能。

### 4.4 可控詞彙與權威性

作為受控的知識組織系統（KOS），UDC 以權威的 MRF 維護類目與修訂，能提供搜尋系統所缺乏的編輯權威性、概念正規化與穩定的主題標示；這對於書目控制、館際合作與長期典藏特別重要[^udcc-factsheet][^slavic-faceted]。

### 4.5 已有的機器可讀基礎

UDC 自 1993 年起以資料庫形式維護 MRF，並有 XML、標籤文字等匯出格式，也曾以 RDF／Linked Data 發布；這使其具備與現代語意網、知識圖譜整合的潛力，而非只能停留在紙本表[^udcc-factsheet][^slavic-ld]。

---

## 五、UDC 的劣勢

### 5.1 人工分類成本高，難以擴展

套用 UDC 需要受過訓練的分類人員逐件判讀主題並選擇類號與分面，勞力密集、速度慢、成本高；即使自動分類研究自 1970 年代就已開始，實務上仍以人工為主[^springer-ddc][^slavic-faceted]。在大規模數位資料與網路資源的時代，這種成本結構難以跟上資料成長速度。

### 5.2 分類員間不一致與主觀性

分類本質上是人的判斷，受分類員背景、觀點與對學科的理解影響，不同分類員對同一文件可能給出不同類號或分面組合；分面分析本身在概念安置上也有難題，相關研究以建築主題為例說明即使專家也會面臨取捨與歧異[^slavic-faceted][^vukadin][^glushko]。

### 5.3 單一安置與跨領域問題

學科式分類依「主題被研究的學科」安置，一份跨領域文件只能放在一個主要位置（單一安置問題），可能讓從另一學科入口尋找的使用者漏掉它；相對地，全文與向量檢索可讓同一文件因不同查詢而被多路徑取回[^slavic-faceted][^glushko]。

### 5.4 更新速度落後於新知識

UDC 的修訂是委員會主導的緩慢程序，MRF 以年度為單位釋出（MRF12 為 2018 年、MRF13 規劃於 2026 年），面對快速演變的領域（如 AI、合成生物學、區塊鏈）容易出現類目不足或關係過時；分類表的維護本身也是龐大工程[^udcc-factsheet][^slavic-maintenance][^lis-academy]。

### 5.5 記號複雜、學習門檻高

分面組合會產生複雜的合成記號；對未受訓練的使用者而言，`94(410)"19"(075)` 之類的類號不易直覺理解，需要學習符號語法與輔助表規則。UDC 的複雜性也是歷史上 Dewey 拒絕 Otlet 修訂提案的原因之一[^udc-wiki][^svenonius][^wright]。

### 5.6 西方中心與時代偏見

UDC 誕生於 19 世紀末歐洲，主類結構反映當時西方的學科劃分與世界觀，對非西方知識體系與新興領域的代表性可能不足；分類體系的偏見是知識組織研究長久以來的批判焦點[^glushko][^bowker][^wright]。

### 5.7 對數位全文檢索的直接助益有限

UDC 原為實體排架與人工索引而設計，若未經機器化處理與系統整合，對數位環境的全文檢索、排序與即時互動幫助有限；Slavic 亦指出分類法必須被「揭露並提供給機器處理」，才能在資訊檢索中充分發揮[^slavic-revisited][^slavic-faceted]。

---

## 六、現代檢索技術的優勢

### 6.1 自動化、低成本、可擴展

倒排索引與 BM25 可在文件進來時自動建立索引，不需要人工分類，能以相對低的 CPU 成本處理數十億文件；BEIR 基準顯示 BM25 在 100 萬份文件上的索引僅約 0.4GB，單次查詢約 20 毫秒（CPU）[^beir][^bm25-beyond]。向量索引亦可隨語料擴展，代價主要是嵌入模型推論與 ANN 索引維運[^beir]。

### 6.2 自然語言查詢與語意召回

向量／語意搜尋能理解改寫與同義詞，使用者不必猜測受控詞彙或類號，即可用自然語言取得語意相關的文件；多語言嵌入模型還能跨語言匹配，這是一般關鍵字搜尋與傳統分類難以提供的[^beir][^rag-survey][^hybrid-techsy]。

### 6.3 零樣本與即時性

BM25 與預訓練嵌入模型都能對新文件即時生效，無需等待分類表修訂或人工標示；對新興主題、長尾主題與動態網頁內容特別有利[^beir][^slavic-revisited]。

### 6.4 混合檢索可兼顧精確與語意

BM25 與向量檢索覆蓋不同的失敗模式：前者擅長精確詞彙與代號，後者擅長語意與改寫；以 RRF 等融合方法合併後，通常能同時改善精確率與召回率，已成為生產級搜尋與檢索增強生成（RAG）的常見預設架構[^beir][^hybrid-techsy][^rrf][^rag-survey]。

### 6.5 可解釋性與成本仍可選擇

若採 BM25 或混合架構中的關鍵字分支，分數可拆解到各查詢詞，具備相當的可解釋性；相較之下，純向量檢索較難解釋排名原因[^hybrid-techsy][^tengence]。此外，傳統機器學習（如 TF-IDF 加邏輯迴歸）在部分文字分類任務上仍以極低成本取得與嵌入模型相當甚至更好的結果，顯示「現代」不等於一定要用最貴的模型[^rahman][^cunha]。

---

## 七、現代檢索技術的劣勢

### 7.1 BM25：詞彙落差

BM25 完全依賴字面詞彙重疊，對同義詞、改寫、縮寫、跨語言與概念查詢無能為力；查詢「automobile repair」可能漏掉只寫「car maintenance」的文件[^hybrid-techsy][^beir]。

### 7.2 向量檢索：精確識別碼與結構關係失效

嵌入模型傾向把語意相近者拉近，但對 SKU、錯誤碼、人名、法規編號等精確字串沒有理由將其置於彼此附近；對於需要精確階層或代碼結構的查詢，餘弦相似度也無法捕捉類號的結構語意[^beir][^hybrid-techsy][^borovic]。

### 7.3 向量檢索：可解釋性低、成本與偏見

向量排名難以向使用者或稽核者說明「為何這份文件排第一」；需要嵌入模型、向量索引與相似度檢索路徑，運算與維運成本高於 BM25；嵌入模型的訓練資料與領域落差也會帶來偏見與領域外表現下降[^hybrid-techsy][^beir][^tengence][^rag-survey]。

### 7.4 缺乏編輯權威與知識結構

搜尋引擎回傳的是「相關文件清單」，而不是對知識體系的系統性安置；它不提供主題間的明示關係、學科脈絡或穩定的概念識別，也不具備分類法的權威維護機制。對於需要瀏覽、教學、館藏管理或長期保存的場景，單純搜尋結果無法取代知識組織系統[^slavic-faceted][^slavic-revisited]。

### 7.5 LLM 輔助分類的幻覺與成本問題

以大型語言模型自動指派 UDC／DDC 類號的研究顯示：模型在第 3 層級以上的準確度尚可，但更深的階層表現下降；部分模型會「幻覺」出不存在的 UDC 類號，或在跨領域主題上顛倒類號組合順序；此外 LLM 運算成本高、速度慢（分類基準顯示 LLM 比傳統方法慢約 590 倍、碳排放可高出兩個數量級），難以在缺乏基礎設施的圖書館大規模部署[^borovic][^roy][^cunha][^springer-ddc]。

### 7.6 評估與基準本身的限制

BEIR 等基準指出，不同檢索方法在不同資料集上的表現差異很大，沒有單一方法全面勝出；且許多基準的標註池本身偏向詞彙檢索，可能低估語意檢索的真實表現（例如 TREC-COVID 的未標註空洞分析顯示密集檢索的表現被低估）[^beir]。因此「向量一定優於 BM25」或反之的斷言都需謹慎。

---

## 八、關鍵實證與研究發現

1. **BEIR（18 個資料集、9 類任務、10 種系統）**：BM25 是強韌的零樣本基準，許多稠密檢索模型在領域或任務轉移時反而不如 BM25；BM25 加上交叉編碼器重排序整體最佳（平均較 BM25 提升約 11% nDCG@10），但延遲與成本最高；論文結論是「沒有任何單一方法能在所有資料集上持續勝出」[^beir]。
2. **UDC 自動分類**：以 17 個 LLM 對 900 篇英文與斯洛維尼亞文論文指派 UDC 的研究發現，GPT-4o 整體最佳，模型在第 3 階層前表現良好，但會捏造不存在的類號，且常把跨領域主題的類號順序顛倒；模型可作為人工分類的輔助，而非完全取代[^borovic]。以 BERT 進行 UDC 主題辨識的研究則呈現高 AUC 但偏低的分類準確率[^roy]。
3. **分類與嵌入的比較**：一項研究文章分類研究比較 TF-IDF、Count Vectorizer、Sentence-BERT、USE、Mirror-BERT 等特徵與多種分類器，結果 TF-IDF 加邏輯迴歸以 69% 準確率最佳，顯示在部分主題分類任務上，詞彙特徵不一定輸給稠密語意嵌入[^rahman]。
4. **自動文字分類的成本效益**：涵蓋 22 個資料集的基準顯示，LLM 的 Macro-F1 平均較傳統方法高約 7%（最高 26%），但慢約 590 倍、碳排放可達約 170 kg CO2e；小型語言模型（如 RoBERTa）提供較佳的效果—效率折衷[^cunha]。
5. **UDC 應用調查**：UDC 在全球約 135 個國家、150,000–250,000 個文獻集使用，約 30 個國家用於國家書目；大型資料庫如 VINITI RAS 有約 2,800 萬筆 UDC 索引紀錄[^udcc-factsheet][^udcc-users][^udcc-collections]。

```mermaid
flowchart TD
  A[UDC 優勢] --> A1[分面合成表達複雜主題與關係]
  A --> A2[符號語言無關、可跨語言對照]
  A --> A3[階層與學科安置、利於瀏覽]
  A --> A4[受控詞彙與編輯權威]
  A --> A5[機器可讀 MRF／SKOS 基礎]
  B[UDC 劣勢] --> B1[人工分類成本高、難擴展]
  B --> B2[分類員不一致與主觀]
  B --> B3[單一安置、跨領域弱]
  B --> B4[修訂慢、新概念落後]
  B --> B5[記號複雜、學習門檻]
  B --> B6[西方中心與時代偏見]
  C[現代檢索優勢] --> C1[自動化、低成本、可擴展]
  C --> C2[自然語言與語意召回]
  C --> C3[零樣本、即時]
  C --> C4[混合檢索兼顧精確與語意]
  D[現代檢索劣勢] --> D1[BM25 詞彙落差]
  D --> D2[向量精確識別碼與結構弱]
  D --> D3[可解釋性低、成本與偏見]
  D --> D4[缺乏編輯權威與知識結構]
  D --> D5[LLM 自動分類幻覺與成本]
```

---

## 九、兩者的互補與整合方向

UDC 與現代檢索不必然是替代關係。較合理的方向是把 UDC 當作**結構化詮釋資料與分面導覽層**，而把全文／向量檢索當作**文件層級的召回與排序層**：

- **UDC 作為 facet 篩選與導覽**：利用 UDC 的階層與輔助表，把類號轉為可篩選的分面（學科、地點、時間、形式），提供「以類號縮小範圍」的瀏覽體驗；UDC 的 SKOS／Linked Data 化可讓類目結構進入知識圖譜與語意應用[^slavic-ld][^slavic-revisited]。
- **自動分類降低人工成本**：以小型語言模型、BERT 或 LLM 對新進文件推薦 UDC 類號，再由人工覆核，可在品質與成本間取得折衷；相關研究指出模型可作為 human-in-the-loop 的編目助手，但需處理幻覺、階層深度與跨領域順序等問題[^borovic][^roy][^kragelj]。
- **混合檢索提升召回與精確**：以 BM25、向量檢索與重排序處理文件內容，再以 UDC 類號與詮釋資料作為過濾、加權與解釋機制；BEIR 的結果支持「多方法互補」而非單一方法獨大[^beir][^hybrid-techsy][^rrf]。
- **以 UDC 補足可解釋性與權威性**：搜尋結果可附上 UDC 類號與類目路徑，讓使用者理解文件在知識體系中的位置，並提供與分類表一致的穩定概念標示，這正是純向量檢索較弱之處[^slavic-faceted][^hybrid-techsy]。

---

## 十、結論與選型建議

- **若目標是實體館藏排架、書目控制、學科瀏覽、跨語言概念對照與長期典藏**：UDC（或其他受控分類法）仍是不可取代的知識組織工具，其分面合成、階層性、語言無關符號與編輯權威性是現代檢索技術難以提供的[^udc-wiki][^udcc-factsheet][^slavic-faceted]。
- **若目標是大規模數位全文搜尋、自然語言問答、即時檢索與跨語言召回**：全文／向量／混合檢索在成本、擴展性、即時性與語意召回上明顯佔優[^beir][^hybrid-techsy][^rag-survey]。
- **若目標是主題分類本身**：傳統 ML（TF-IDF 加線性模型或小型語言模型）往往是成本效益最佳選擇；LLM 可提升效果但成本與幻覺風險須納管[^cunha][^rahman][^borovic]。
- **綜合建議**：在生產系統中採用「UDC／受控分類作為結構化 metadata 與 facet 層」＋「BM25 與向量並行的混合檢索」＋「人工覆核的自動分類流程”，可同時取得 UDC 的知識組織優勢與現代檢索的規模、語意與即時性[^beir][^hybrid-techsy][^slavic-ld]。

---

## 參考文獻

[^udc-wiki]: Wikipedia. (n.d.). *Universal Decimal Classification*. Retrieved 2026-12-27, from https://en.wikipedia.org/wiki/Universal_Decimal_Classification
[^udcc-history]: UDC Consortium. (n.d.). *UDC History*. Retrieved 2026-12-27, from https://udcc.org/index.php/site/page?view=about_history
[^udcc-about]: UDC Consortium. (n.d.). *About UDC Consortium*. Retrieved 2026-12-27, from https://udcc.org/index.php/site/page?view=about_udcc
[^udcc-structure]: UDC Consortium. (n.d.). *UDC Structure and Tables*. Retrieved 2026-12-27, from https://udcc.org/index.php/site/page?view=about_structure
[^udcc-factsheet]: UDC Consortium. (n.d.). *UDC Fact Sheet*. Retrieved 2026-12-27, from https://udcc.org/index.php/site/page?view=factsheet
[^udcc-collections]: UDC Consortium. (n.d.). *UDC Collections*. Retrieved 2026-12-27, from https://udcc.org/index.php/site/page?view=collections
[^udcc-users]: UDC Consortium. (n.d.). *UDC Users Worldwide*. Retrieved 2026-12-27, from https://udcc.org/index.php/site/page?view=users_worldwide
[^slavic-faceted]: Slavic, A. (2008). Faceted classification: Management and use. *Axiomathes*, *18*(2), 211–228. https://doi.org/10.1007/s10516-007-9030-z
[^slavic-revisited]: Slavic, A. (2011). Classification revisited: A web of knowledge. In A. Foster & J. Rafferty (Eds.), *Innovations in information retrieval* (pp. 23–48). Facet. https://arxiv.org/abs/1705.07058
[^slavic-ld]: Slavic, A., Siebes, R., & Scharnhorst, A. (2021). Publishing a knowledge organization system as linked data: The case of the Universal Decimal Classification. In *Linking knowledge* (pp. 69–98). Ergon-Verlag. https://doi.org/10.5771/9783956506611-69
[^slavic-maintenance]: Slavic, A., Cordeiro, M. I., & Riesthuis, G. (2008). Maintenance of the Universal Decimal Classification: Overview of the past and preparations for the future. *International Cataloguing and Bibliographic Control*, *37*(2), 23–29. https://hdl.handle.net/10150/105220
[^francu]: Francu, V. (2003). *Multilingual access to information using an intermediate language* [Doctoral thesis, Universiteit Antwerpen]. https://hdl.handle.net/10150/106319
[^vukadin]: Vukadin, A., & Slavic, A. (2014). Challenges of facet analysis and concept placement in universal classifications: The example of architecture in UDC. In *Proceedings of the 13th International ISKO Conference*. https://arxiv.org/abs/1706.07931
[^glushko]: Glushko, R. J. (Ed.). (2020). *The discipline of organizing* (4th professional ed.). Pressbooks. https://berkeley.pressbooks.pub/tdo4p/chapter/faceted-classification/
[^svenonius]: Svenonius, E. (2000). *The intellectual foundation of information organization*. MIT Press.
[^wright]: Wright, A. (2014). *Cataloging the world: Paul Otlet and the birth of the information age*. Oxford University Press.
[^bowker]: Bowker, G. C., & Star, S. L. (2000). *Sorting things out: Classification and its consequences*. MIT Press.
[^lis-academy]: LIS Academy. (2026-03-18). *The challenges and limitations of classification systems*. https://lis.academy/organising-and-managing-information/challenges-limitations-classification-systems/
[^bm25-beyond]: Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. *Foundations and Trends in Information Retrieval*, *3*(4), 333–389. https://doi.org/10.1561/1500000019
[^beir]: Thakur, N., Reimers, N., Rücklé, A., Srivastava, A., & Gurevych, I. (2021). BEIR: A heterogeneous benchmark for zero-shot evaluation of information retrieval models. *Advances in Neural Information Processing Systems 34 (NeurIPS 2021)*. https://arxiv.org/abs/2104.08663
[^hybrid-techsy]: Batur, M. (2026-10-21). *Hybrid search: BM25 vs vector (and why you need both)*. Techsy. https://techsy.io/en/blog/hybrid-search-bm25-vs-vector
[^tengence]: Tengence. (2026-12-17). *Semantic search vs keyword search: Recall, latency, cost*. https://www.tengence.com/en/blog/article/semantic-search-vs-keyword-search/
[^rrf]: Cormack, G. V., Clarke, C. L. A., & Buettcher, S. (2009). Reciprocal rank fusion outperforms Condorcet and individual rank learning methods. In *Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval* (pp. 758–759). https://doi.org/10.1145/1571941.1572114
[^rag-survey]: Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., Dai, Y., Sun, J., Wang, M., & Wang, H. (2024). Retrieval-augmented generation for large language models: A survey. *arXiv*. https://arxiv.org/abs/2312.10997
[^medley-slavic]: Slavic, A. (2004). UDC implementation: From library shelves to a structured indexing language. *International Cataloguing and Bibliographic Control*, *33*(3), 60–65. https://hdl.handle.net/10150/105685
[^borovic]: Borovič, M., Tomovski, E., Dobnik, T. L., & Majninger, S. (2025). Evaluating proprietary and open-weight large language models as Universal Decimal Classification recommender systems. *Applied Sciences*, *15*(14), Article 7666. https://doi.org/10.3390/app15147666
[^roy]: Roy, A., & Ghosh, S. (2023). Automated subject identification using the Universal Decimal Classification: The ANN approach. *Journal of Information and Knowledge*, *60*(2), 69–76. https://doi.org/10.17821/srels/2023/v60i2/170963
[^kragelj]: Kragelj, M., & Borštnar, M. K. (2020). Automatic classification of older electronic texts into the Universal Decimal Classification—UDC. *Journal of Documentation*, *77*(3), 755–776. https://doi.org/10.1108/JD-06-2020-0092
[^rahman]: Rahman, S., Shanto, H. K., Koana, U. A., & Danish, S. M. (2025). *Automated research article classification and recommendation using NLP and ML* [Preprint]. arXiv. https://arxiv.org/abs/2510.05495
[^cunha]: Cunha, W., Rocha, L., & Gonçalves, M. A. (2025). *A thorough benchmark of automatic text classification: From traditional approaches to large language models* [Preprint]. arXiv. https://arxiv.org/abs/2504.01930
[^springer-ddc]: *Towards multilingual LLM-based approaches for automatic Dewey Decimal Classification*. (2024). In *Proceedings of the 28th International Conference on Theory and Practice of Digital Libraries (TPDL 2024)*. Springer. https://doi.org/10.1007/978-3-031-72440-4_3
