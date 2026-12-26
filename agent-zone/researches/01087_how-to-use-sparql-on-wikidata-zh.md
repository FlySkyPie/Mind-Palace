# 如何在 Wikidata 上使用 SPARQL

- 撰寫日期：2026-12-25
- 語言：繁體中文（台灣）
- 主題：Wikidata Query Service（WDQS）的 SPARQL 查詢入門、語法要點、API 呼叫與效能實務

## 摘要

Wikidata 是以 RDF 三元組模型公開的知識庫，使用者可透過 Wikidata Query Service（WDQS）以 SPARQL 1.1 查詢其資料。查詢介面分為網頁版查詢編輯器與 SPARQL HTTP 端點兩種，主要端點為 `https://query.wikidata.org/` 與 `https://query.wikidata.org/sparql`[^manual]。Wikidata 正在把後端從 Blazegraph（v1）遷移到 QLever（v2），v2 端點已於 2026-11-23 對所有使用者開放，v1 預計於 2027-06-30 除役[^backend]。本文整理 SPARQL 的基本結構、常用前綴、標籤服務、屬性路徑、限定詞（qualifier）、過濾與聚合、API 呼叫方式，以及避免逾時的查詢撰寫技巧。

## 1. 什麼是 Wikidata Query Service

Wikidata Query Service 是一個公開的 SPARQL 查詢服務，讓使用者對 Wikidata 的 RDF 資料執行查詢[^wdqs]。查詢結果可從網頁介面以表格或視覺化呈現，也可以透過 HTTP 端點取得 JSON、XML、CSV、TSV 等格式[^manual]。

```mermaid
flowchart LR
    A["使用者"] --> B["查詢編輯器<br/>query.wikidata.org"]
    A --> C["HTTP API<br/>query.wikidata.org/sparql"]
    B --> D["WDQS 後端<br/>Blazegraph v1 / QLever v2"]
    C --> D
    D --> E["Wikidata RDF 資料"]
    D --> F["查詢結果<br/>JSON / XML / CSV / TSV"]
```

資料模型的核心概念是「項目（item）」與「屬性（property）」：項目以 `Q` 開頭編號（例如 `wd:Q1339`），屬性以 `P` 開頭編號（例如 `wdt:P22` 代表父親）[^tutorial]。撰寫查詢前，通常需要先查好目標項目與屬性的編號。

## 2. 端點與版本

WDQS 目前同時提供兩個後端版本[^backend]：

- **v1（Blazegraph）**：網頁介面 `https://query.wikidata.org/`，API 端點 `https://query.wikidata.org/sparql`；預計 2027 年 2 月起效能可能下降，2027-06-30 除役[^backend]。
- **v2（QLever）**：網頁介面 `https://query-next.wikidata.org/`，API 端點 `https://query-next.wikidata.org/sparql`；自 2026-11-23 起對所有使用者開放[^backend]。

另有學術子集端點（`query-scholarly.wikidata.org` 與 `query-scholarly-next.wikidata.org`），以及 Wikimedia Commons 的查詢服務 `https://commons-query.wikimedia.org/`；Commons 查詢服務不在本次 v1/v2 遷移範圍內[^backend]。

遷移的主因是 Blazegraph 自 2018 年起已無人維護，且難以隨 Wikidata 資料量成長而擴展；v2 改用 QLever 後更貼近 SPARQL 1.1 標準，減少對特定廠商擴充功能的依賴[^backend]。

## 3. 基本查詢結構

一個最小的 SPARQL 查詢由 `SELECT` 與 `WHERE` 組成，`WHERE` 區塊內是「主詞—述詞—受詞」三元組，每條三元組以句點結尾，變數以 `?` 開頭[^tutorial]：

```sparql
SELECT ?child
WHERE {
  ?child wdt:P22 wd:Q1339.
}
LIMIT 10
```

上述查詢表示「找出父親是 Q1339（巴哈）的所有項目」[^tutorial]。常見的簡寫語法包括[^tutorial]：

- **分號 `;`**：同一主詞接續多個述詞—受詞配對。
- **逗號 `,`**：同一主詞與述詞接多個受詞。
- **方括號 `[]`**：匿名空白節點，用來略過不關心的中間變數。

```sparql
# 分號與逗號範例
?child wdt:P22 wd:Q1339;
       wdt:P106 wd:Q36834, wd:Q486748.

# 方括號範例：找巴哈的孫輩
wd:Q1339 wdt:P40 [ wdt:P40 ?grandChild ].
```

第二個方括號範例的語意等同於先找 `?child`，再找 `?child` 的子女 `?grandChild`[^tutorial]。

## 4. 前綴（Prefixes）

SPARQL 需要前綴來說明 `wd:`、`wdt:` 等縮寫對應的命名空間。最常用的前綴如下[^prefixes]：

- `wd:`：Wikidata 項目，命名空間 `http://www.wikidata.org/entity/`
- `wdt:`：屬性的「真值（truthy）」直接值，命名空間 `http://www.wikidata.org/prop/direct/`
- `p:`：陳述（statement）節點，命名空間 `http://www.wikidata.org/prop/`
- `ps:`：陳述的值，命名空間 `http://www.wikidata.org/prop/statement/`
- `pq:`：限定詞（qualifier），命名空間 `http://www.wikidata.org/prop/qualifier/`
- `pr:`：參考來源節點，命名空間 `http://www.wikidata.org/prop/reference/`
- `prov:`：`http://www.w3.org/ns/prov#`，用於 `prov:wasDerivedFrom` 取得參考來源
- `rdfs:`：`http://www.w3.org/2000/01/rdf-schema#`
- `xsd:`：`http://www.w3.org/2001/XMLSchema#`
- `wikibase:`：`http://wikiba.se/ontology#`
- `bd:`：`http://www.bigdata.com/rdf#`

查詢編輯器提供「Add prefixes」按鈕可自動產生標準前綴區塊[^tutorial]。在 v2（QLever）中，最常用的 Wikidata 前綴會自動注入，不一定要在每支查詢裡逐一宣告[^backend]。

一般查詢開頭的標準前綴區塊會長這樣：

```sparql
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX pq: <http://www.wikidata.org/prop/qualifier/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
```

## 5. 取得人類可讀標籤

Wikidata 的項目編號對人來說不易閱讀，SPARQL 以「標籤服務」自動為變數加上 `Label` 後綴變數[^tutorial]：

```sparql
SELECT ?item ?itemLabel
WHERE {
  ?item wdt:P31 wd:Q5.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en". }
}
LIMIT 5
```

`"[AUTO_LANGUAGE],mul,en"` 代表語言回退順序：先取使用者介面語言，再取多語標籤（`mul`），最後取英文[^tutorial]。若每個變數 `?foo` 都想要標籤，服務會自動產生 `?fooLabel`，也會產生別名與描述變數[^manual]。

使用標籤服務時有兩個重要限制[^tutorial]：

- 標籤變數是在查詢後期才產生，因此**不能**在 `FILTER` 中對 `?itemLabel` 過濾。
- 若查詢使用聚合，需在 `SERVICE` 區塊內明確宣告 `rdfs:label` 綁定。

若要在過濾階段使用標籤，應直接使用 `rdfs:label`：

```sparql
?item rdfs:label ?label.
FILTER(LANG(?label) = "en")
```

## 6. 屬性路徑（Property Paths）

屬性路徑用來濃縮多跳的屬性串接，常用符號如下[^tutorial]：

- 序列 `/`：`?item wdt:P31/wdt:P279* ?class`，先 `instance of` 再走零或多層 `subclass of`。
- 零或多跳 `*`：`wdt:P279*`。
- 一或多跳 `+`：`wdt:P40+`。
- 零或一跳 `?`：`wdt:P31?`。
- 聯集 `|`：`(wdt:P22|wdt:P25)+`。

其中 `wdt:P31/wdt:P279*` 是最常見的「找出某類的所有實例（含子類）」寫法[^tutorial]：

```sparql
SELECT ?item ?itemLabel
WHERE {
  ?item wdt:P31/wdt:P279* wd:Q5.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
LIMIT 10
```

這類路徑若搭配其他條件，效能好壞與三元組排列順序密切相關，詳見第 11 節。

## 7. 限定詞（Qualifiers）與陳述

Wikidata 的聲明（statement）除了值本身，還可帶限定詞與參考來源。`wdt:` 只給「真值」，若要存取限定詞，需改用 `p:` 取得陳述節點，再用 `ps:` 取值、`pq:` 取限定詞[^tutorial]：

```sparql
SELECT ?painting ?paintingLabel ?material ?materialLabel
WHERE {
  ?painting wdt:P31 wd:Q3305213;
            p:P186 ?statement.
  ?statement ps:P186 ?material;
             pq:P518 wd:Q861259.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
LIMIT 10
```

上述語意是：找出畫作（`Q3305213`），其材質（`P186`）的陳述中，限定詞「適用部分（`P518`）」為「畫作支撐物（`Q861259`）」者[^tutorial]。參考來源則可透過 `prov:wasDerivedFrom` 追蹤到參考節點與 `pr:` 屬性[^prefixes]。

## 8. 過濾、條件與聚合

### 8.1 FILTER

`FILTER(條件)` 用於布林過濾，可用算術、比較與邏輯運算子（`&&`、`||`）[^tutorial]：

```sparql
FILTER("2015-01-01T00:00:00"^^xsd:dateTime <= ?dob &&
       ?dob < "2016-01-01T00:00:00"^^xsd:dateTime)
```

日期過濾建議使用範圍比較，而不是 `FILTER(YEAR(?dob) = 2015)`，後者效能極差[^optim]。在 v2（QLever）中 SPARQL 1.1 語法較嚴格，`xsd:dateTime` 字面值需含秒數（`T00:00:00`）[^tutorial]。其他常見過濾寫法[^tutorial]：

```sparql
FILTER(LANG(?label) = "en")
FILTER(STRSTARTS(?label, "Mr. "))
FILTER(?item NOT IN (wd:Q4115189, wd:Q13406268))
FILTER(NOT EXISTS { ?item wdt:P21 [] })
```

### 8.2 OPTIONAL 與 BOUND

`OPTIONAL` 內的條件若不存在，不會丟掉整列結果，只會讓變數保持未綁定[^tutorial]。多個獨立屬性應各自使用一個 `OPTIONAL` 區塊：

```sparql
OPTIONAL { ?book wdt:P1476 ?title. }
OPTIONAL { ?book wdt:P110 ?illustrator. }
```

若把多個三元組放進同一個 `OPTIONAL`，則必須全部符合才會綁定[^tutorial]。

### 8.3 BIND、VALUES 與條件運算式

- `BIND(表示式 AS ?變數)`：把計算結果指定給變數[^tutorial]。
- `BOUND(?變數)`：判斷變數是否已綁定[^tutorial]。
- `IF(條件, 真值, 假值)`：條件運算式[^tutorial]。
- `COALESCE(?a, ?b, "fallback")`：取第一個有值的表示式[^tutorial]。
- `VALUES ?item { wd:Q937 wd:Q1339 }`：列舉固定值[^tutorial]。

### 8.4 聚合函數

搭配 `GROUP BY` 使用，常用函數包括 `COUNT`、`SUM`、`AVG`、`MIN`、`MAX`、`SAMPLE` 與 `GROUP_CONCAT`[^tutorial]。`HAVING` 用來過濾分組後的結果，`DISTINCT` 可去除重複[^tutorial]：

```sparql
SELECT ?publisher ?publisherLabel (COUNT(?book) AS ?books)
WHERE {
  ?book wdt:P123 ?publisher.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
GROUP BY ?publisher ?publisherLabel
HAVING(COUNT(?book) > 1)
```

若選取的變數不在 `GROUP BY` 中且未包在聚合函數內，會出現 bad aggregate 錯誤[^tutorial]。此外，計數時 `COUNT(*)` 通常比 `COUNT(?item)` 快很多[^optim]。

## 9. 透過 HTTP API 呼叫

SPARQL 端點支援 GET 與 POST；GET 的查詢需 URL 編碼，POST 則把 `query=` 形式的查詢放在請求主體[^manual]。預設輸出為 XML，可指定 JSON 等格式[^manual][^api]：

- `Accept: application/sparql-results+json` 或 `?format=json`：JSON
- `Accept: application/sparql-results+xml` 或 `?format=xml`：XML
- `Accept: text/csv`：CSV
- `Accept: text/tab-separated-values`：TSV

較大的查詢建議使用 POST；POST 查詢不會被快取，小型查詢則建議用 GET[^manual]。以下是等價的 HTTP 請求範例（端點為 v1；遷移期間可改用 v2 端點）：

```http
POST https://query.wikidata.org/sparql
Content-Type: application/x-www-form-urlencoded
Accept: application/sparql-results+json
User-Agent: my-wikidata-client/1.0 (contact@example.org)

query=SELECT%20%3Fitem%20WHERE%20%7B%20%3Fitem%20wdt%3AP31%20wd%3AQ5%20.%20%7D%20LIMIT%201
```

實際使用時查詢需正確 URL 編碼。Wikidata 要求客戶端提供合適的 `User-Agent`，未遵守政策可能被封鎖[^manual]。

## 10. 限制與配額

WDQS 對所有使用者施加下列限制[^manual][^backend]：

- 單一查詢硬性逾時：60 秒。
- 每客戶端處理時間：每 60 秒視窗最多 60 秒。
- 錯誤查詢上限：每分鐘 30 次。
- 每個 IP 並行查詢上限：5 個。
- v2 匿名配額約為每秒 4 次請求（每分鐘最多 240 次），並行查詢約 18 個；配額為暫定值，可能調整。
- 超過配額會回傳 HTTP `429`，並附 `Retry-After` 標頭；忽略 429 可能遭到暫時或永久封鎖。

除錯時可在端點加上 `explain=details` 參數查看查詢計畫分析[^manual]。

## 11. 效能最佳化實務

Wikidata 資料量龐大，查詢逾時是最常見的失敗原因。官方文件整理出以下原則[^optim]：

- **先放選擇性高的條件**：把固定值與範圍小的三元組放前面，例如先用行政區過濾再判斷類型，而不是先掃描整個「人類」類別。
- **避免 `FILTER(YEAR(?date) = N)`**：改用日期範圍比較，並可搭配 `hint:Prior hint:rangeSafe true`。
- **小心屬性路徑**：`wdt:P31/wdt:P279*` 若從過大的類別出發會逾時，可用反向路徑（`^wdt:P279*/^wdt:P31`）、`hint:Prior hint:gearing "forward"`，或 `hint:Query hint:optimizer "None"` 手動控制順序。
- **延後標籤服務**：先用子查詢過濾並 `LIMIT`，再在外層套用 `SERVICE wikibase:label`；結果超過百萬筆時，標籤服務往往會逾時，此時改用 `rdfs:label` 加上語言過濾。
- **以 `COUNT(*)` 取代 `COUNT(?item)`**：單一三元組的計數可從數十秒降到一秒內。
- **避免 `FILTER NOT EXISTS`**：視情況改用 `OPTIONAL` 加 `FILTER(!BOUND(...))`，或 `MINUS`。
- **文字搜尋用 MWAPI 服務**：不要用 `FILTER CONTAINS(?label, "Frankfurt")` 掃描全部標籤，改用 `SERVICE wikibase:mwapi` 呼叫搜尋索引。
- **使用具名子查詢**：以 `WITH { ... } AS %name` 加 `INCLUDE %name` 強制子查詢獨立執行，避免最佳化器跨邊界做出壞選擇。

v2（QLever）的最佳化行為與 Blazegraph 不同，官方另有專頁說明[^optim2]。重點包括：QLever 對「側向資訊傳遞（sideways information passing）」較弱，外層已綁定的變數不會自動傳進 `{ }` 子群組，應避免多餘的大括號；在 `UNION`、`OPTIONAL` 與子查詢中應重複放入選擇性高的三元組；已知屬性時應使用具體述詞（如 `p:P1082`）而非變數述詞。此外，`wikibase:around`、`wikibase:box`、`wikibase:mwapi`、`wikibase:decodeUri` 與多數 Blazegraph 擴充功能在 v2 尚未支援，需改寫查詢[^manual][^backend]。遷移細節可參考 Wikitech 的遷移頁面[^migration]。

## 12. 完整範例：台灣公民列表

以下查詢在 v1 與 v2 皆可執行，示範前綴、語句簡寫、標籤服務與 `LIMIT` 的組合：

```sparql
SELECT ?person ?personLabel
WHERE {
  ?person wdt:P31 wd:Q5;
          wdt:P27 wd:Q865.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "zh-tw,zh,en". }
}
LIMIT 10
```

`wd:Q5` 代表「人類」，`wd:Q865` 代表「中華民國」；查詢回傳國籍為中華民國的人類項目與其標籤[^tutorial]。實際執行前建議先以較小的 `LIMIT` 測試，並觀察是否觸發配額或逾時。

## 13. 來源評析

本文主要依據 Wikimedia 官方維基頁面與 MediaWiki 手冊。這類文件由社群維護、更新頻繁，優點是貼近服務現況（尤其是 2026 年的 v1/v2 遷移時程），缺點是頁面內容可能隨時變動，因此引用時以「檢索日期」標註。官方文件對限制與配額的描述清楚，但部分 v2 配額明言為暫定值，實際數值可能調整[^backend]。行為面的最佳化建議多來自官方彙整的社群經驗與效能測試，套用到個別查詢時仍應以 `explain=details` 實測為準[^manual][^optim]。對於遷移時程（2027-06-30 v1 除役），因屬未來事件，讀者應以官方後續公告為準。

## 參考資料

[^wdqs]: Wikimedia Foundation. (n.d.). *Wikidata:SPARQL query service*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service
[^tutorial]: Wikimedia Foundation. (n.d.). *Wikidata:SPARQL tutorial*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial
[^manual]: Wikimedia Foundation. (n.d.). *Wikidata Query Service/User Manual*. MediaWiki. Retrieved 2026-12-25, from https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual
[^prefixes]: Wikimedia Foundation. (n.d.). *Wikibase/Indexing/RDF Dump Format/Prefixes*. MediaWiki. Retrieved 2026-12-25, from https://www.mediawiki.org/wiki/Wikibase/Indexing/RDF_Dump_Format/Prefixes
[^optim]: Wikimedia Foundation. (n.d.). *Wikidata:SPARQL query service/query optimization*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/query_optimization
[^optim2]: Wikimedia Foundation. (n.d.). *Wikidata:SPARQL query service/query optimization v2*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/query_optimization_v2
[^backend]: Wikimedia Foundation. (n.d.). *Wikidata:SPARQL query service/WDQS backend update*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/WDQS_backend_update
[^api]: Wikimedia Foundation. (n.d.). *Wikidata:SPARQL query service/API*. Wikidata. Retrieved 2026-12-25, from https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/API
[^migration]: Wikimedia Foundation. (n.d.). *Wikidata Query Service/Migration*. Wikitech. Retrieved 2026-12-25, from https://wikitech.wikimedia.org/wiki/Wikidata_Query_Service/Migration
