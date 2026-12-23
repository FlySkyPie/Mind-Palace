# WebProtégé 是否支援 SPARQL 查詢

## 摘要

**結論：不支援。** WebProtégé（`protegeproject/webprotege`）目前並未提供 SPARQL 查詢介面、SPARQL 端點，也未在程式碼中實作 SPARQL 引擎。它是一個以 OWL 2 本體編輯與協作為核心的網頁應用程式[^repo][^readme]。WebProtégé 內建的「Query」分頁提供的是**表單式的結構化篩選查詢**，而非可撰寫 SPARQL 語句的查詢編輯器[^rel400b1][^rel400]。若需對 WebProtégé 上的本體執行 SPARQL，實務做法是匯出本體（RDF/XML、Turtle、OWL/XML、OBO 等格式），再載入外部三元組儲存庫或桌面版 Protégé 查詢[^readme][^plugin]。

## 背景

WebProtégé 是由史丹佛生物醫學資訊研究中心（BMIR）Protégé 團隊開發的自由開源協作式本體開發環境，支援 OWL 2 與 OBO 本體的編輯、變更追蹤、版本歷史、權限分享、討論註記與通知等功能，使用者透過瀏覽器即可使用，無需安裝軟體[^repo][^wikipage]。截至 2026-12-23，GitHub 儲存庫 `protegeproject/webprotege` 約有 827 顆星，最後推送時間為 2026-07-28[^api]。

```mermaid
flowchart TD
    A["使用者想在 WebProtégé 上查詢本體"] --> B{"需要 SPARQL 語句嗎？"}
    B -- "否，只需基本篩選" --> C["使用內建 Query 分頁（表單式條件）"]
    B -- "是" --> D["WebProtégé 無 SPARQL 介面／端點"]
    D --> E["從 WebProtégé 匯出本體<br/>RDF/XML、Turtle、OWL/XML、OBO"]
    E --> F["載入外部工具查詢<br/>Apache Jena Fuseki、RDF4J、GraphDB<br/>或桌面版 Protégé + SPARQL 外掛"]
```

## 主要證據

### 1. 官方 README 的功能清單未提及 SPARQL

儲存庫 README 列出的功能包括：編輯 OWL 2 本體、預設簡易編輯介面、完整變更追蹤與版本歷史、協作工具（分享與權限、討論註記、追蹤與通知）、可自訂介面、編輯 OBO 本體，以及多種上傳／下載格式（RDF/XML、Turtle、OWL/XML、OBO 等）；文中完全沒有提到查詢或 SPARQL[^readme]。

### 2. 主要維護者的明確回覆（GitHub Issue #606）

2019-01-29，使用者 Vonisoa 在 Issue #606 詢問能否在 WebProtégé 上執行 DL Query 或 SPARQL query，以及是否有 REST API[^issue606]。主要維護者 Matthew Horridge 於 2019-02-05 回覆：

> "You can't make a DL query in WebProtege. WebProtege is simply an editing tool and it's not designed to be used by applications. We don't have a general publicly accessible REST API (or any Web API) that you can use."[^issue606]

該議題隨後被標記為已完成並關閉[^issue606]。

### 3. 程式碼與文件搜尋結果

對 `protegeproject/webprotege` 及其 Next Gen 相關儲存庫（`webprotege-backend-service`、`webprotege-ontology-processing-service`、`webprotege-gwt-ui`）進行原始碼與 Wiki 搜尋，皆未發現 SPARQL 的實作或端點描述[^search][^nextgen]。Next Gen 架構文件描述的是以 Apache Pulsar 非同步訊息、MongoDB、MinIO、Keycloak 組成的微服務架構，對外 API 以實體框架（entity frames）與專案事件為主，沒有任何 SPARQL 查詢服務[^nextgen]。

### 4. 內建「Query」分頁是表單式查詢，不是 SPARQL

WebProtégé 4.0.0-beta-1（2019-04-03 發布）與 4.0.0（2020-07-02 發布）的版本說明指出：

> "We have added a simple structural query capability to WebProtege. There is a new 'Query' tab for this that exposes a query view. Queries can be built up using a form, and entities can be queried by the presence or absence of annotation values, hierarchical position, etc. We plan to add more querying capabilities in the future."[^rel400b1][^rel400]

此功能讓使用者以表單新增條件，例如依註釋值、階層位置、實體類型、標籤、註解、變更歷史、物件／資料屬性限制等進行篩選，本質上是受限的結構化搜尋，使用者無法輸入 SPARQL 查詢語句，也沒有對外開放的 SPARQL 端點[^rel400b1][^rel400]。各版本發布說明（至最新標籤 v4.0.2，2020-07-31）中皆未出現 SPARQL 字樣[^releases]。

## 常見誤解來源

2019 年 WWW 會議伴隨論文集中的論文《WebProtégé: A Cloud-Based Ontology Editor》曾寫道，WebProtégé 提供簡單的使用者介面來執行複雜本體查詢，且「支援的查詢類型基本上涵蓋常見搜尋條件與 SPARQL 查詢語言的基本表達力」（"The kinds of queries supported essentially cover common search criteria and the basic expressivity of the SPARQL query language."）[^paper][^issue606]。

這段文字經常被解讀為 WebProtégé 支援 SPARQL，但實際上它描述的是前述表單式 Query 介面的表達能力「相當於」SPARQL 的基本表達力，而非提供 SPARQL 語法輸入或 SPARQL 端點。2022-10-12，使用者在 Issue #606 中引用該論文提出質疑，但維護團隊後續未再回覆，該議題維持關閉狀態[^issue606]。考量維護者先前的明確聲明、官方文件與程式碼均無 SPARQL 實作，論文該段宜理解為對表單查詢能力的描述，而非 SPARQL 支援的承諾。

## 桌面版 Protégé 與 WebProtégé 的區別

`protegeproject/sparql-query-plugin` 是**桌面版 Protégé** 的外掛，提供撰寫與執行 SPARQL 查詢的功能，並非 WebProtégé 的一部分，也無法用於網頁版[^plugin]。此點常造成混淆：桌面版 Protégé 可透過外掛執行 SPARQL 與 DL Query，但 WebProtégé 不行。

## 比較整理

| 能力 | WebProtégé | 桌面版 Protégé |
| :--- | :--- | :--- |
| 撰寫並執行 SPARQL 查詢 | 不支援 | 支援（SPARQL Query 外掛） |
| SPARQL HTTP 端點 | 不支援 | 不支援（需外部三元組儲存庫） |
| DL Query | 不支援 | 支援（DL Query 外掛） |
| 表單式結構化篩選（Query 分頁） | 支援（v4.0.0-beta-1 起） | 有搜尋／篩選功能 |
| 公開 REST API | 無（依維護者說明） | 不適用 |

## 替代作法

若需要在 WebProtégé 的本體上執行 SPARQL，可採以下流程：

1. 從 WebProtégé 匯出本體，支援 RDF/XML、Turtle、OWL/XML、OBO 等格式[^readme]。
2. 以外部工具載入並查詢，例如 Apache Jena Fuseki、RDF4J、GraphDB 等支援 SPARQL 1.1 的三元組儲存庫，或桌面版 Protégé 搭配 SPARQL Query 外掛[^plugin]。
3. 若僅需基本篩選（例如依註釋值、階層位置、標籤等），直接使用 WebProtégé 內建的 Query 分頁即可[^rel400]。

## 參考文獻

[^repo]: protegeproject. (n.d.). *webprotege* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/protegeproject/webprotege

[^readme]: protegeproject. (n.d.). *WebProtégé README* [Source code documentation]. GitHub. Retrieved 2026-12-23, from https://raw.githubusercontent.com/protegeproject/webprotege/master/README.md

[^api]: GitHub. (2026-07-28). *protegeproject/webprotege repository metadata* [Data set]. GitHub REST API. Retrieved 2026-12-23, from https://api.github.com/repos/protegeproject/webprotege

[^wikipage]: Stanford Center for Biomedical Informatics Research. (n.d.). *WebProtege*. Protege Wiki. Retrieved 2026-12-23, from https://protegewiki.stanford.edu/wiki/WebProtege

[^issue606]: Vonisoa. (2019-01-29). *Query on webprotege* [Online forum post]. GitHub. Retrieved 2026-12-23, from https://github.com/protegeproject/webprotege/issues/606

[^rel400b1]: protegeproject. (2019-04-03). *WebProtégé 4.0.0 Beta-1* [Software release notes]. GitHub. https://github.com/protegeproject/webprotege/releases/tag/v4.0.0-beta-1

[^rel400]: protegeproject. (2020-07-02). *WebProtégé 4.0.0* [Software release notes]. GitHub. https://github.com/protegeproject/webprotege/releases/tag/v4.0.0

[^releases]: protegeproject. (n.d.). *Releases* [Software release notes]. GitHub. Retrieved 2026-12-23, from https://github.com/protegeproject/webprotege/releases

[^search]: protegeproject. (n.d.). *Code and issue search results for "sparql" in webprotege* [Search results]. GitHub. Retrieved 2026-12-23, from https://github.com/protegeproject/webprotege/issues?q=sparql

[^nextgen]: protegeproject. (2022-03-18). *WebProtégé Next Generation Overview*. GitHub Wiki. Retrieved 2026-12-23, from https://github.com/protegeproject/webprotege-next-gen/wiki/WebProt%C3%A9g%C3%A9-Next-Generation-Overview

[^paper]: Horridge, M., Gonçalves, R. S., Nyulas, C. I., Tudorache, T., & Musen, M. A. (2019). WebProtégé: A cloud-based ontology editor. In *Companion proceedings of The 2019 World Wide Web Conference* (pp. 686–689). Association for Computing Machinery. https://doi.org/10.1145/3308560.3317707

[^plugin]: protegeproject. (n.d.). *sparql-query-plugin* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/protegeproject/sparql-query-plugin
