# NASA Open MCT 前後端通訊協定研究

## 摘要

NASA 的 **Open MCT**（Open Mission Control Technologies）是一個以瀏覽器為執行環境的「任務控制」資料視覺化框架，主要語言為 JavaScript，授權為 Apache 2.0，GitHub 星數約 13.2k[^repo]。本報告回答一個核心問題：**Open MCT 的前端與後端之間用什麼通訊協定？**

結論是：**Open MCT 本身不綁定任何特定的前後端通訊協定。** 它是一個純前端框架，透過外掛式的「遙測提供者（Telemetry Provider）」與「持久化提供者（Persistence Provider）」抽象層，讓開發者自行決定要用 HTTP、WebSocket 或任何其他機制與後端溝通[^api]。官方教學與實際生產級外掛則分別示範了 **HTTP/REST（歷史資料）** 與 **WebSocket（即時資料）** 這兩種最常見的組合[^tut-hist][^tut-rt]。

---

## 背景：Open MCT 是什麼

Open MCT 由 NASA 開發，用於太空任務的資料視覺化、分析與操作，可部署於桌機與行動裝置。README 將其定位為「用於規劃、操作與分析任何會產生遙測資料之系統」的應用程式建構平台[^repo]。其核心程式碼本身也是以外掛（plugin）形式組織[^repo]。

Open MCT 在瀏覽器中被建置為一個 `dist/openmct.js` 檔案搭配 HTML、CSS 與圖檔執行[^api]。這表示資料來源的串接必須由開發者撰寫「轉接器（adapter）」來完成：官方文件明確將遙測整合稱為 **telemetry adapter**，並指向 Open MCT Tutorials 作為逐步教學[^api]。

---

## 核心架構：提供者抽象層

Open MCT 透過兩種抽象層與外界互動，它們都是「純 JavaScript 物件」，因此底層要用什麼協定完全由實作者決定[^api]：

```mermaid
graph LR
    A[Open MCT 前端<br/>瀏覽器] --> B[Telemetry Provider<br/>遙測提供者]
    A --> C[Persistence Provider<br/>持久化提供者]
    B --> D[後端 / 資料源]
    C --> D
    D --> E[(資料庫或<br/>遙測系統)]
```

### Telemetry Provider（遙測資料）

Telemetry Provider 是可選配四個方法的一般 JS 物件[^api]：

| 方法 | 必要性 | 用途 |
|---|---|---|
| `supportsRequest(domainObject, options)` | 可選 | 提供**歷史資料**時實作，回傳 boolean |
| `request(domainObject, options)` | 實作 `supportsRequest` 時必要 | 回傳 Promise，解析為遙測資料陣列；`options` 含 `start`、`end`、`domain` |
| `supportsSubscribe(domainObject, callback, options)` | 可選 | 提供**即時資料**時實作，回傳 boolean |
| `subscribe(domainObject, callback, options)` | 實作 `supportsSubscribe` 時必要 | 建立訂閱，每收到一筆資料就呼叫 `callback`，且**必須回傳一個取消訂閱函式** |

此外還有可選的 `supportsMetadata`/`getMetadata` 與 `supportsLimits`/`getLimitEvaluator`。官方文件提醒：不強制在單一 provider 內實作全部方法，可依需求把即時、歷史與中介資料拆成不同 provider 個別註冊[^api]。註冊方式是 `openmct.telemetry.addProvider(provider)`[^api][^tut-hist]。

值得注意的是，`API.md` 全文的 Telemetry 章節**完全沒有提到 HTTP、REST 或 WebSocket**；整份文件中唯一出現「HTTP」的地方是與遙測無關的 URL 狀態指示器（URL Status Indicator）功能[^api]。這佐證了「協定由實作者決定」的設計立場。

### Persistence Provider（物件持久化）

Open MCT 內建唯一的 HTTP 式持久化提供者是 **CouchDB 外掛**。`CouchObjectProvider` 位於 `src/plugins/persistence/couch/CouchObjectProvider.js`，透過瀏覽器 `fetch()` 與 CouchDB 的標準 REST API 溝通[^couch]：

| 操作 | HTTP 方法 | 路徑 |
|---|---|---|
| 取得單一物件 | `GET` | `/{objectKey}` |
| 批次取得 | `POST` | `/_all_docs?include_docs=true` |
| 新增/更新單一物件 | `PUT` | `/{objectKey}` |
| 批次新增/更新 | `POST` | `/_bulk_docs` |
| Mango 條件查詢 | `POST` | `/_find` |
| 檢視 view 是否存在 | `HEAD` | `/_design/{designDoc}/_view/{viewName}` |
| 查詢 view | `POST` | `/_design/{designDoc}/_view/{viewName}` |
| 即時變更串流（SSE） | `GET`（EventSource） | `/_changes?feed=eventsource&style=main_only&since=now&heartbeat=50000` |

這裡出現了一個重要細節：CouchDB 外掛的即時物件變更通知使用的是 **SSE（Server-Sent Events）** 而非 WebSocket，路徑為 `/_changes?feed=eventsource`[^couch]。這說明 Open MCT 生態中前後端通訊並非只有「HTTP + WebSocket」兩招，而是視資料來源而定。

---

## 官方示範：HTTP 歷史 + WebSocket 即時

最具代表性的參考實作出自官方教學倉庫 `nasa/openmct-tutorial`，其 `completed` 分支展示了最小可用的前後端組合。

### 歷史資料走 HTTP GET

`historical-telemetry-plugin.js` 定義的 provider 在 `request()` 中組出 URL 並發出 HTTP GET[^tut-hist]：

```javascript
var url = '/history/' +
    domainObject.identifier.key +
    '?start=' + options.start +
    '&end=' + options.end;
```

即端點格式為 `GET /history/{pointId}?start={timestamp}&end={timestamp}`。伺服器端（`example-server/history-server.js`）以 Express 路由 `router.get('/:pointId', ...)` 接收，切分 `pointId`、讀取 `start`/`end` 查詢參數，過濾出落在區間內的資料後以 JSON 陣列回傳[^tut-tutorial]。

### 即時資料走 WebSocket

`realtime-telemetry-plugin.js` 開啟 WebSocket 連線，URL 由頁面來源動態推導[^tut-rt]：

```javascript
var socket = new WebSocket(location.origin.replace(/^http/, 'ws') + '/realtime/');
```

- 訂閱訊息（client → server）為純文字：`subscribe {pointId}`
- 取消訂閱訊息：`unsubscribe {pointId}`
- 伺服器推播（server → client）為 JSON 字串，解析後依 `point.id` 分派給對應的 callback[^tut-rt]

伺服器端（`example-server/realtime-server.js`）維護 `subscribed` 表，收到 `subscribe`/`unsubscribe` 後增刪訂閱，並在資料點更新時透過 `ws.send(JSON.stringify(point))` 推送[^tut-tutorial]。

### 端點與資料格式總覽

`example-server/server.js` 掛載三個子應用[^tut-tutorial]：

```javascript
app.use('/realtime', realtimeServer);
app.use('/history', historyServer);
app.use('/', staticServer);
```

預設連接埠為 `8080`（可由 `PORT` 環境變數覆寫），即歷史端點 `http://localhost:8080/history`、即時端點 `ws://localhost:8080/realtime`[^tut-tutorial]。

遙測資料點（telemetry datum）的 JSON 格式為[^tut-tutorial]：

```json
{ "timestamp": 1701859200000, "value": 245.2, "id": "pwr.temp" }
```

其中 `timestamp` 為 Unix 毫秒、`value` 為量測值（數值或字串）、`id` 為遙測點識別碼。

下圖整理整個流程：

```mermaid
sequenceDiagram
    participant UI as Open MCT 前端
    participant Provider as Telemetry Provider
    participant BE as 後端伺服器

    Note over UI,BE: 歷史資料（HTTP/REST）
    UI->>Provider: request(domainObject, {start, end})
    Provider->>BE: GET /history/{id}?start=...&end=...
    BE-->>Provider: 200 OK, JSON 陣列
    Provider-->>UI: Promise 解析為資料陣列

    Note over UI,BE: 即時資料（WebSocket）
    Provider->>BE: ws 連線 + "subscribe {id}"
    loop 每次資料更新
        BE-->>Provider: JSON 字串（推播）
        Provider-->>UI: callback(datum)
    end
    UI->>Provider: 呼叫 unsubscribe 函式
    Provider->>BE: "unsubscribe {id}"
```

---

## 生產級實作：Open MCT YAMCS 外掛

教學示範過於精簡；實際生產環境最成熟、最廣泛使用的遙測提供者是 **openmct-yamcs**，它將 Open MCT 接到 YAMCS（一個開源任務控制／遙測框架）[^yamcs]。

其配置物件同時包含三種端點，清楚呈現「歷史走 HTTP、即時走 WebSocket」的慣例[^yamcs]：

```javascript
openmct.install(installYamcsPlugin({
    "yamcsDictionaryEndpoint": "http://localhost:8090/",
    "yamcsHistoricalEndpoint": "http://localhost:8090/",
    "yamcsWebsocketEndpoint": "ws://localhost:8090/",
    "yamcsInstance": "myproject",
    "yamcsFolder": "myproject"
}));
```

- 歷史遙測：`GET {yamcsHistoricalEndpoint}/api/archive/{instance}/parameters/{qualifiedName}?start={ISO}&stop={ISO}&limit={size}&order={asc|desc}`[^yamcs-src]
- 即時遙測：WebSocket 訂閱訊息為結構化 JSON，帶 `type`（如 `parameters`、`events`、`commands`、`alarms`）、`id` 與 `options`；取消訂閱則送出 `type: "cancel"`；伺服器回覆為 `type: "reply"` 加上 `data.values` 陣列[^yamcs-src]

與教學版相比，YAMCS 的 WebSocket 訊息是**結構化 JSON**（而非 `subscribe pwr.temp` 這種純文字），更適合傳遞多型態資料（參數、事件、指令、警報），也顯示 Open MCT 對後端訊息格式完全開放[^yamcs-src]。

---

## Open MCT 核心的 WebSocket 基礎設施

雖然 Open MCT 核心不內建任何特定協定的遙測 provider，但它在 `src/api/telemetry/` 下提供了通用 WebSocket 工具[^api-src]：

- `BatchingWebSocket.js`：WebSocket 包裝層，可設定節流率（throttle rate）與最大緩衝大小，將收到的訊息批次化後派發（`batch`、`message`、`reconnected` 事件）
- `WebSocketWorker.js`：在 Web Worker 中維持 WebSocket 連線，提升穩定性

此模組是通用工具而非綁定特定後端，任何採 WebSocket 的 provider 都可沿用[^api-src]。

---

## 綜合結論

1. **沒有單一「官方協定」。** Open MCT 是純前端框架，透過 Telemetry Provider 與 Persistence Provider 抽象層與後端互動，協定由開發者實作[^api]。
2. **事實上的慣例是 HTTP/REST + WebSocket。** 官方教學與 YAMCS 外掛皆採此組合：歷史／可查詢資料走 HTTP GET，即時串流走 WebSocket[^tut-hist][^tut-rt][^yamcs]。
3. **資料格式無強制規範。** 教學用極簡 JSON 陣列與純文字指令；YAMCS 用結構化 JSON。端點命名（`/history`、`/realtime`、`/api/archive`）亦非標準[^tut-tutorial][^yamcs-src]。
4. **核心提供通用 WebSocket 基礎設施**（`BatchingWebSocket`、`WebSocketWorker`）但不綁定後端[^api-src]。
5. **持久化層預設走 CouchDB 的 REST，即時變更用 SSE。** 這提示即時通訊在 Open MCT 脈絡下不限於 WebSocket[^couch]。

```mermaid
graph TD
    Q[Open MCT 前後端用什麼協定？] --> A1[核心不指定協定<br/>純前端框架]
    Q --> A2[事實慣例]
    A2 --> B1[歷史資料：HTTP/REST GET]
    A2 --> B2[即時資料：WebSocket / SSE]
    A1 --> C1[Telemetry Provider 抽象層]
    A1 --> C2[Persistence Provider 抽象層<br/>內建 CouchDB REST + SSE]
```

---

## 來源批判性反思

- **來源權威性**：本報告主要依據 NASA 官方倉庫（`nasa/openmct`）、官方教學倉庫（`nasa/openmct-tutorial`）與實際生產外掛（`akhenry/openmct-yamcs`）。三者皆為一手程式碼與官方文件，可信度高。
- **時效性**：`nasa/openmct` 與外掛持續更新，`API.md` 反映現行 `master`。教學倉庫雖較舊，但因其目的即為示範最小實作，其「HTTP 歷史 + WebSocket 即時」模式仍是現行外掛遵循的骨架，具參考價值。
- **佐證關係**：官方 `API.md` 明確「不指定協定」[^api]，與教學及 YAMCS 兩份實作「都用 HTTP + WebSocket」[^tut-hist][^yamcs] 相互印證——抽象層開放、慣例收斂。
- **可能的偏誤**：本報告偏向以最主流的 YAMCS 外掛為生產範例；社群另有其他廠商／客製 provider，其協定可能不同（例如 gRPC、DDS 或私有格式）。本報告未找到 Open MCT 官方對 gRPC 或 DDS 的原生支援證據，故不主張其存在。此外，星數（約 13.2k[^repo]）為擷取時點之數值，會隨時間變動。

---

[^repo]: National Aeronautics and Space Administration. (n.d.). *nasa/openmct* [Source code repository]. GitHub. Retrieved 2026-05-12, from https://github.com/nasa/openmct

[^api]: National Aeronautics and Space Administration. (n.d.). *API.md* [Open MCT API documentation]. GitHub. Retrieved 2026-05-12, from https://github.com/nasa/openmct/blob/master/API.md

[^api-src]: National Aeronautics and Space Administration. (n.d.). *src/api/telemetry/* [Source code]. GitHub. Retrieved 2026-05-12, from https://github.com/nasa/openmct/blob/master/src/api/telemetry/BatchingWebSocket.js

[^couch]: National Aeronautics and Space Administration. (n.d.). *src/plugins/persistence/couch/CouchObjectProvider.js* [Source code]. GitHub. Retrieved 2026-05-12, from https://github.com/nasa/openmct/blob/master/src/plugins/persistence/couch/CouchObjectProvider.js

[^tut-tutorial]: National Aeronautics and Space Administration. (n.d.). *openmct-tutorial* [Source code repository, completed branch]. GitHub. Retrieved 2026-05-12, from https://github.com/nasa/openmct-tutorial/tree/completed

[^tut-hist]: National Aeronautics and Space Administration. (n.d.). *historical-telemetry-plugin.js* [Source code]. GitHub. Retrieved 2026-05-12, from https://github.com/nasa/openmct-tutorial/blob/completed/historical-telemetry-plugin.js

[^tut-rt]: National Aeronautics and Space Administration. (n.d.). *realtime-telemetry-plugin.js* [Source code]. GitHub. Retrieved 2026-05-12, from https://github.com/nasa/openmct-tutorial/blob/completed/realtime-telemetry-plugin.js

[^yamcs]: Henry, A. (n.d.). *openmct-yamcs* [Source code repository]. GitHub. Retrieved 2026-05-12, from https://github.com/akhenry/openmct-yamcs

[^yamcs-src]: Henry, A. (n.d.). *src/providers/messages.js and historical-telemetry-provider.js* [Source code]. GitHub. Retrieved 2026-05-12, from https://github.com/akhenry/openmct-yamcs/blob/master/src/providers/messages.js
