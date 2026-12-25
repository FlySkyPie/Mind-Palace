# 免費查詢通用十進位分類法（UDC）API 之調查

## 摘要

本報告調查是否存在可免費查詢「通用十進位分類法」（Universal Decimal Classification, UDC）分類號與標題的 API。結論是：**UDC 聯盟（UDC Consortium, UDCC）並未提供免費、涵蓋完整 70,000 多個類目的官方 API**；完整 UDC 資料（Master Reference File, MRF）屬付費授權內容[^udcc-data]。目前最接近「免費且可程式化查詢」的選項，是芬蘭國家圖書館 Finto 服務所提供的 REST API（詞彙代號 `udcs`），它開放免費、免金鑰查詢 UDC 摘要版（UDC Summary）約 2,600 個類目，但僅含英文、芬蘭文、瑞典文三種語言，且不是完整 UDC[^finto-api][^finto-udcs]。其他可行替代包括：Wikidata Query Service 的 SPARQL 端點（查詢 `P1190`／`P8361` 屬性）、Hugging Face 上的靜態 JSONL 資料集，以及 Finto-data GitHub 儲存庫中的 SKOS/Turtle 檔[^wdqs][^wd-p1190][^hf-dataset][^finto-data]。官方 UDC 摘要版的連結資料服務 `udcdata.info` 目前仍處於改版下線狀態，尚無公開的替代 API[^udcdata]。

## 一、問題界定

「查詢 UDC 的免費 API」可分成三種需求層次，需分別判斷：

1. **由 UDC 分類號查標題**（反向查詢）：例如輸入 `93/94` 取得「History」。
2. **由關鍵字搜尋 UDC 類目**：例如輸入 `history` 或 `comput*` 取得候選類號與標題。
3. **取得完整 UDC 階層與多語言資料**：需要完整 MRF（70,000 多類）或 UDC 摘要版（約 2,600 類）的結構化資料。

以下以流程圖整理選擇路徑：

```mermaid
flowchart TD
    A[需要查詢 UDC] --> B{需要完整 70,000+ 類嗎?}
    B -- 是 --> C[付費: UDC MRF 授權或 UDC Online 訂閱]
    B -- 否 --> D{需要正式免費 REST API 嗎?}
    D -- 是 --> E[Finto REST API: vocab=udcs<br/>約 2,600 類, en/fi/sv]
    D -- 否 --> F{需要多語言或靜態批次資料嗎?}
    F -- 是 --> G[udcsummary.info 網頁<br/>或 Finto-data SKOS 檔]
    F -- 否 --> H[Wikidata SPARQL<br/>P1190 / P8361]
    C --> I[UDCC 資料服務與授權窗口]
```

## 二、官方 UDC 資料與授權現況

### 2.1 完整 UDC 為付費授權內容

UDC 的智慧財產權屬於 UDC Consortium。官方提供的資料服務主要限於 UDC 授權持有者，包括 MRF 授權、UDC Online 訂閱、客製化匯出、版本對齊與翻譯資料庫等；其中版本對齊的參考價格為 1,000–2,000 歐元，翻譯資料庫建置費 600 歐元、月費 300–400 歐元[^udcc-data][^udc-hub]。完整 UDC 的 70,000 多個類目並非免費公開資料[^udcc-data][^udcsummary-about]。

### 2.2 UDC Summary 與連結資料服務

UDC 聯盟另提供免費的 **UDC Summary**（約 2,600 個類目，取自 MRF，涵蓋主類、通用輔助號與特殊輔助號），供教學、研究與資訊組織示範使用[^udcsummary-about][^udcsummary]. 其官方網站 `udcsummary.info` 提供 57 種語言的 HTML 瀏覽介面，但沒有公開的文件化 REST API 或 SPARQL 端點；大量匯出需以電子郵件向 `udcs@udcc.org` 申請[^udcsummary-about][^udcsummary-exports]。

原本的官方連結資料服務 `udcdata.info`（提供 SKOS/RDF）因 UDC MRF12 發布後內容改版，目前顯示下線公告，表示「新的 UDC 資料服務將於近期推出」，但截至 2026-12-25 尚無公開端點、格式或時程[^udcdata]。UDC 聯盟的資料服務頁面亦未列出任何免費 API，只提供聯絡與客製匯出說明[^udcc-data]。

因此，**嚴格意義上的「官方免費 UDC API」目前不存在**；免費且可用的程式化介面主要來自第三方鏡像或再利用專案。

## 三、可用免費途徑比較

| 途徑 | 類型 | 覆蓋範圍 | 語言 | 是否需要金鑰 | 授權 | 目前狀態 |
|------|------|----------|------|--------------|------|----------|
| Finto REST API（`udcs`） | REST / JSON-LD | UDC Summary，約 2,600 類 | 英、芬、瑞典 | 否 | 詞彙資料為 CC BY-SA 3.0（Finto-data 中介資料標示） | 可用 |
| Wikidata Query Service | SPARQL | 依 Wikidata 收錄，非完整 UDC | 多語言標籤 | 否 | CC0 | 可用 |
| Hugging Face `library-classification-systems` | 靜態資料集（JSONL） | UDC Summary，2,431 筆 | 英文 | 否 | 資料集標示 CC BY 4.0 | 可用（非 API） |
| Finto-data GitHub | SKOS/Turtle 檔案 | UDC Summary | 英、芬、瑞典 | 否 | 中介資料標示 CC BY-SA 3.0 | 可用（非 API） |
| `udcsummary.info` | HTML 網頁 | UDC Summary，約 2,600 類 | 57 種 | 否 | CC BY-NC 4.0 | 可用（無 API） |
| `vocabularyserver.com/udc` | TemaTres 詞彙伺服器 | UDC Summary | 約 19 種 | 否 | 繼承 UDC Summary 授權 | 網頁可瀏覽；API 端點測試回傳 HTTP 400 |
| `udcdata.info` | 官方 SKOS/RDF 連結資料 | UDC Summary | 多語言 | 否 | 過去標示 CC BY-SA 3.0 | 下線改版中 |
| UDC MRF / UDC Online | 授權資料與訂閱 | 完整 70,000+ 類 | 多語言 | 是（授權） | 專有 | 付費可用 |

表中各項分別引自 Finto API 頁面、Finto-data 中介資料、Wikidata Query Service 手冊、Wikidata 屬性頁、Hugging Face 資料集頁、UDC Summary 關於頁與匯出頁、vocabularyserver 頁面與實測、`udcdata.info`、UDCC 資料服務頁[^finto-api][^finto-udcs][^finto-data][^wdqs][^wd-p1190][^hf-dataset][^udcsummary-about][^udcsummary-exports][^vocabserver][^vocabserver-api][^udcdata][^udcc-data].

## 四、Finto REST API：目前最接近免費 UDC 查詢 API 的選項

### 4.1 基本資訊

Finto 是芬蘭國家圖書館維運的詞彙與本體服務，提供公開的 Skosmos REST API。UDC Summary 在 Finto 中的詞彙代號為 `udcs`[^finto-api][^finto-udcs]. 官方說明目前 API 沒有使用限制、不使用 API 金鑰，但建議避免同時發出多個請求；若需大量查詢，建議直接下載詞彙資料在地處理[^finto-api]。

UDCS 詞彙的基本資訊端點 `https://api.finto.fi/rest/v1/udcs/?lang=en` 實測回傳：詞彙識別碼 `udcs`、標題 `UDC Summary`、支援語言 `en`、`fi`、`sv`[^finto-udcs-test]。

### 4.2 常用端點

| 用途 | 端點範例 |
|------|----------|
| 跨詞彙搜尋 | `https://api.finto.fi/rest/v1/search?vocab=udcs&query=history&lang=en` |
| 詞彙內搜尋（支援 `*` 萬用字元） | `https://api.finto.fi/rest/v1/udcs/search?query=93*&lang=en` |
| 取單一概念 RDF 資料 | `https://api.finto.fi/rest/v1/data?uri=http://udcdata.info/068273&format=application/ld+json` |
| 概念標籤 | `https://api.finto.fi/rest/v1/label?uri=http://udcdata.info/068273&lang=en` |
| 上層概念 | `https://api.finto.fi/rest/v1/udcs/broader?uri=http://udcdata.info/068273&lang=en` |
| 下層概念 | `https://api.finto.fi/rest/v1/udcs/narrower?uri=http://udcdata.info/068273&lang=en` |
| 階層脈絡 | `https://api.finto.fi/rest/v1/udcs/hierarchy?uri=http://udcdata.info/068273&lang=en` |
| 依標籤精確查詢 | `https://api.finto.fi/rest/v1/udcs/lookup?label=History&lang=en` |
| 互動式 API 文件 | `https://api.finto.fi/doc/` |

^ 端點列表整理自 Finto API 頁面、Swagger 文件與 Skosmos REST API 說明；搜尋與詞彙資訊端點已於 2026-12-25 實測[^finto-api][^finto-swagger][^skosmos-rest][^finto-search-test][^finto-udcs-test].

### 4.3 實測回應範例

以 `GET https://api.finto.fi/rest/v1/search?vocab=udcs&query=history&lang=en` 查詢，回傳 JSON 中的 `results` 陣列包含[^finto-search-test]：

```json
{
  "lang": "en",
  "localname": "068273",
  "notation": "93/94",
  "prefLabel": "History",
  "type": ["skos:Concept"],
  "uri": "http://udcdata.info/068273",
  "vocab": "udcs"
}
```

以 `GET https://api.finto.fi/rest/v1/udcs/search?query=93*&lang=en` 查詢，則回傳多筆結果，例如 `93/94`（History）、`930`（Science of history. Historiography）、`930.1`（History as a science）、`930.2`（Methodology of history. Ancillary historical sciences）等[^finto-prefix-test]。

### 4.4 限制

- **非完整 UDC**：僅涵蓋 UDC Summary 約 2,600 類，而非完整 MRF 的 70,000 多類[^udcsummary-about]。
- **語言僅三種**：`en`、`fi`、`sv`，不若 `udcsummary.info` 的 57 種語言[^finto-udcs-test][^udcsummary-about]。
- **資料授權仍有爭議**：Finto-data 的 `udcs-metadata.ttl` 標示 UDC Summary 為 UDC Consortium 所有，採 CC BY-SA 3.0；但 `udcsummary.info` 現行關於頁標示 CC BY-NC 4.0[^finto-data][^udcsummary-about]。使用前應確認適用條款，尤其商業用途可能受非商業條款限制。
- **正式 API 非官方 UDC 聯盟提供**：Finto 是芬蘭國家圖書館的服務，並非 UDC Consortium 的官方 API[^finto-api][^udcc-data]。

## 五、Wikidata Query Service（SPARQL）

### 5.1 端點與使用條件

Wikidata Query Service 提供公開 SPARQL 端點 `https://query.wikidata.org/sparql`，無需驗證、無 API 金鑰；支援 GET 與 POST，可輸出 JSON、XML、CSV、TSV 等格式[^wdqs]. 使用限制包括：單一查詢最長 60 秒、每個使用者代理與 IP 組合每 60 秒可有 60 秒處理時間、每分鐘最多 30 次錯誤查詢、同一 IP 最多 5 個並行查詢；超出限制會收到 HTTP 429，並應依 `Retry-After` 回應重試[^wdqs]. 客戶端應設定符合 Wikimedia 政策的 User-Agent[^wdqs]. Wikidata 資料本身採 CC0 公眾領域貢獻[^wdqs][^wd-property-license]。

### 5.2 UDC 相關屬性

- **P1190「Universal Decimal Classification」**：用於主題／概念項目的 UDC 分類號，資料型態為外部識別碼，格式正規表示式為 `\d{1,3}(\.\d{1,3})*`，例如社會科學 `3`、政治 `32`、文化社會學 `316.7`[^wd-p1190]。
- **P8361「Universal Decimal Classification (works and editions)」**：用於作品與版本；P1190 的約束指出若要用於作品主題，應改用 P8361[^wd-p1190][^wd-p8361]。

### 5.3 查詢範例

取得所有含 UDC 分類號的項目與標籤：

```sparql
SELECT ?item ?itemLabel ?udc WHERE {
  ?item wdt:P1190 ?udc .
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 100
```

查詢特定 UDC 類號（例如 `32`）：

```sparql
SELECT ?item ?itemLabel WHERE {
  ?item wdt:P1190 "32" .
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
```

查詢以特定前綴開頭的 UDC 類號（例如 `3`）：

```sparql
SELECT ?item ?itemLabel ?udc WHERE {
  ?item wdt:P1190 ?udc .
  FILTER(STRSTARTS(?udc, "3"))
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 50
```

^ 查詢語法與範例整理自 Wikidata Query Service 使用者手冊與 P1190 屬性頁[^wdqs][^wd-p1190].

### 5.4 限制

Wikidata 的 UDC 資料是社群維護、數量有限且不完整的對應關係。第三方統計快照（2022 年）顯示 P1190 約 339 個項目使用、P8361 約 1,086 個項目使用；實際數量需以 SPARQL `COUNT` 查詢確認[^dicare-p1190][^dicare-p8361]. 此外，Wikidata 資料是「概念／作品 ↔ UDC 號」的映射，並非 UDC 分類表的完整階層或標題權威資料，不適合當作 UDC 分類表查詢服務使用[^wd-p1190].

## 六、靜態資料集與開放資料檔

### 6.1 Hugging Face 資料集

`agentlans/library-classification-systems` 提供 JSONL 與 Parquet 格式，共 26,504 筆、約 521 kB，涵蓋 DDC、LCC、UDC、CLC、RVK、BBK 六套分類系統；其中 UDC 子集為 2,431 筆，欄位包含 `call_number`、`description`、`broader`、`narrower`，僅含英文標籤[^hf-dataset]. 資料集由 Alan Tseng 整理，最後更新於 2024-09-18，公開免費下載、無需登入，資料集頁面標示授權為 CC BY 4.0；其 UDC 資料來源為 ROSSIO Vocabulary Server 的 UDC Summary（MRF 2011），以 RDFlib 解析 `udc-summary.rdf` 後僅保留英文標籤[^hf-dataset]。

使用注意：此資料集是靜態檔案，不是即時 API；且其標示的 CC BY 4.0 與 UDC Summary 官方頁面的 CC BY-NC 4.0、舊連結資料的 CC BY-SA 3.0 並不一致，若用於商業或再散布，應先釐清上游授權[^hf-dataset][^udcsummary-about][^udcdata].

### 6.2 Finto-data GitHub 儲存庫

`NatLibFi/Finto-data` 的 `vocabularies/udcs/` 目錄包含 UDC Summary 的 SKOS/Turtle 檔（包含 `udcs-skos.ttl`、`udcsummary-skos.ttl`、`udcs-metadata.ttl` 等），可直接下載後自行建置查詢服務[^finto-data]. 該儲存庫約 23 顆星、維護活躍，由芬蘭國家圖書館維護；`udcs-metadata.ttl` 標示授權為 CC BY-SA 3.0、著作權屬 UDC Consortium[^finto-data].

### 6.3 官方匯出

UDC Summary 網站提供多語言匯出（MS Word、TXT、Excel、XML、SKOS 等），但須以電子郵件向 `udcs@udcc.org` 申請，並非自助下載 API[^udcsummary-exports].

## 七、其他網路服務與 GitHub 專案

### 7.1 ROSSIO / TemaTres 詞彙伺服器

`https://www.vocabularyserver.com/udc/en/` 以 TemaTres 建置，提供 UDC Summary 的網頁瀏覽，語言切換約 19 種；個別詞條頁可正常瀏覽，但頁尾的 API 連結 `services.php` 實測回傳 HTTP 400、RSS 與索引頁回傳 HTTP 403，因此目前不宜視為可用的程式化 API[^vocabserver][^vocabserver-api].

### 7.2 GitHub 專案

- **`NatLibFi/Finto-data`**（約 23 星）：Finto 詞彙資料與工具，內含 UDC Summary SKOS 檔，非 API 本身[^finto-data]。
- **`michal-josef-spacek/Business-UDC`**（0 星）：Perl 模組，用於 UDC 標記法的解析、驗證與語法樹產生，**不包含 UDC 分類資料**[^business-udc]。
- **`riuri/heron`**（3 星）：C 語言撰寫的 UDC Summary 離線閱讀器，需搭配 `udcdata.info` 的 SKOS ZIP 檔；該服務目前下線，專案最後活動約在 2018 年[^heron].
- **`moimtz/udc-library`**（0 星）：全端 UDC 圖書應用，內含 FastAPI 伺服器與自建 API，但其完整 UDC 樹（約 71,867 類）需透過付費 UDC Online 訂閱取得，且專案未標示授權，並非免費公開 API[^udc-library].

依專案星數與可用性判斷，除 Finto-data 外，上述 GitHub 專案皆不適合作為通用免費 UDC 查詢服務。

## 八、授權與來源批判性反思

1. **官方免費 API 缺位**：UDC Consortium 的商業模式建立在 MRF 授權與 UDC Online 訂閱上，免費摘要版僅作示範推廣；因此不應期待官方提供完整免費 API[^udcc-data][^udcsummary-about]。這一結構性因素也解釋了為何第三方鏡像（Finto、ROSSIO、Hugging Face、Wikidata）成為實務上的替代方案。
2. **授權版本不一致**：`udcsummary.info` 現行標示 CC BY-NC 4.0，`Finto-data` 中介資料標示 CC BY-SA 3.0，Hugging Face 資料集標示 CC BY 4.0，`udcdata.info` 過去標示 CC BY-SA 3.0[^udcsummary-about][^finto-data][^hf-dataset][^udcdata]. 這些差異可能來自資料版本、發布時間或再利用者的獨立宣告；本報告不判斷其法律效力，但建議使用者在商業或再散布情境下直接向 UDCC 確認。
3. **時效性風險**：`udcdata.info` 自 MRF12 後下線，公告稱新服務「即將推出」但多年未上線；Finto API 的長期可用性亦無正式 SLA[^udcdata][^finto-api]. 若系統高度依賴 UDC 查詢，應將 Finto-data 的 SKOS 檔本地化，或建立快取與降級方案。
4. **覆蓋率差異**：免費途徑皆只覆蓋 UDC Summary（約 2,600 類，或 Wikidata 的有限映射），與完整 MRF 的 70,000 多類差距甚大[^udcsummary-about][^udcc-data]. 若需要完整分類表，付費授權是唯一合法途徑。

## 九、建議

| 使用情境 | 建議方案 |
|----------|----------|
| 需要立即程式化查詢 UDC Summary（英文） | 使用 Finto REST API `https://api.finto.fi/rest/v1/udcs/...`[^finto-api] |
| 需要批次處理、離線查詢或避免外部依賴 | 下載 Finto-data 的 `udcs-skos.ttl` 或 Hugging Face JSONL 資料集，自建索引[^finto-data][^hf-dataset] |
| 需要多語言 UDC 摘要（最多 57 種語言） | 瀏覽 `udcsummary.info`，或向 `udcs@udcc.org` 申請匯出[^udcsummary-about][^udcsummary-exports] |
| 需要以 Wikidata 項目關聯 UDC 號 | 使用 Wikidata SPARQL 查詢 `wdt:P1190` 或 `wdt:P8361`[^wdqs][^wd-p1190] |
| 需要完整 70,000+ 類 UDC 與官方支援 | 向 UDC Consortium 洽談 MRF 授權或 UDC Online 訂閱[^udcc-data][^udc-hub] |

## 參考文獻

[^udcc-data]: UDC Consortium. (n.d.). *Data services*. Retrieved 2026-12-25, from https://udcc.org/index.php/site/page?view=data_services

[^udc-hub]: UDC Consortium. (n.d.). *UDC Online*. Retrieved 2026-12-25, from https://www.udc-hub.com/

[^udcsummary-about]: UDC Consortium. (n.d.). *UDC Summary: About*. Retrieved 2026-12-25, from https://udcsummary.info/about.htm

[^udcsummary]: UDC Consortium. (n.d.). *UDC Summary*. Retrieved 2026-12-25, from https://udcsummary.info/php/index.php

[^udcsummary-exports]: UDC Consortium. (n.d.). *UDC Summary: Data exports*. Retrieved 2026-12-25, from https://udcsummary.info/exports.htm

[^udcdata]: UDC Consortium. (n.d.). *UDC Summary linked data*. Retrieved 2026-12-25, from https://udcdata.info/

[^finto-api]: Finto. (n.d.). *Finto APIs*. Retrieved 2026-12-25, from https://api.finto.fi/

[^finto-swagger]: Finto. (n.d.). *Finto REST API Swagger specification*. Retrieved 2026-12-25, from https://api.finto.fi/rest/v1/swagger.json

[^finto-udcs]: Finto. (n.d.). *UDC Summary vocabulary information*. Retrieved 2026-12-25, from https://api.finto.fi/rest/v1/udcs/?lang=en

[^finto-search-test]: Finto. (n.d.). *Search UDC Summary for "history"* [API response]. Retrieved 2026-12-25, from https://api.finto.fi/rest/v1/search?vocab=udcs&query=history&lang=en

[^finto-prefix-test]: Finto. (n.d.). *Search UDC Summary for prefix "93\*"* [API response]. Retrieved 2026-12-25, from https://api.finto.fi/rest/v1/udcs/search?query=93*&lang=en

[^finto-udcs-test]: Finto. (n.d.). *UDC Summary vocabulary metadata* [API response]. Retrieved 2026-12-25, from https://api.finto.fi/rest/v1/udcs/?lang=en

[^skosmos-rest]: National Library of Finland. (n.d.). *REST API*. Skosmos Wiki. Retrieved 2026-12-25, from https://github.com/NatLibFi/Skosmos/wiki/REST-API

[^finto-data]: National Library of Finland. (n.d.). *Finto-data: vocabularies/udcs*. GitHub. Retrieved 2026-12-25, from https://github.com/NatLibFi/Finto-data/tree/master/vocabularies/udcs

[^wdqs]: Wikimedia Foundation. (n.d.). *Wikidata Query Service/User Manual*. MediaWiki. Retrieved 2026-12-25, from https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual

[^wd-p1190]: Wikidata contributors. (n.d.). *Property:P1190 (Universal Decimal Classification)*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Property:P1190

[^wd-p8361]: Wikidata contributors. (n.d.). *Property:P8361 (Universal Decimal Classification (works and editions))*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Property:P8361

[^wd-property-license]: Wikidata contributors. (n.d.). *Wikidata:SPARQL query service/Copyright*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/Copyright

[^dicare-p1190]: Dicare Tools. (n.d.). *Property statistics: P1190*. Retrieved 2026-12-25, from https://dicare.toolforge.org/properties/?property=1190

[^dicare-p8361]: Dicare Tools. (n.d.). *Property statistics: P8361*. Retrieved 2026-12-25, from https://dicare.toolforge.org/properties/?property=8361

[^hf-dataset]: Tseng, A. (2024-09-18). *library-classification-systems* [Data set]. Hugging Face. https://huggingface.co/datasets/agentlans/library-classification-systems

[^vocabserver]: ROSSIO Infrastructure. (n.d.). *Universal Decimal Classification*. TemaTres Vocabulary Server. Retrieved 2026-12-25, from https://www.vocabularyserver.com/udc/en/

[^vocabserver-api]: ROSSIO Infrastructure. (n.d.). *Services: Universal Decimal Classification* [HTTP 400 on retrieval]. Retrieved 2026-12-25, from https://www.vocabularyserver.com/udc/en/services.php

[^business-udc]: Špaček, M. J. (n.d.). *Business-UDC* [Perl module]. GitHub. Retrieved 2026-12-25, from https://github.com/michal-josef-spacek/Business-UDC

[^heron]: Riu, R. (n.d.). *Heron: UDC Summary reader*. GitHub. Retrieved 2026-12-25, from https://github.com/riuri/heron

[^udc-library]: moimtz. (n.d.). *udc-library*. GitHub. Retrieved 2026-12-25, from https://github.com/moimtz/udc-library
