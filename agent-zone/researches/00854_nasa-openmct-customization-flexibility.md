# NASA Open MCT 的客製化彈性調查

## 摘要

NASA Open MCT（Open Mission Control Technologies）是一套由美國太空總署（NASA）開發、以網頁為基礎的任務控制框架，用於在桌上型與行動裝置上視覺化遙測資料[^repo]。它的核心設計理念是「可擴充」：幾乎所有功能都以「外掛（plugin）」形式提供，開發者可以透過一組公開的 JavaScript API 註冊自訂物件型別、遙測來源、視圖、時間系統與持久化後端[^repo]。本報告調查 Open MCT 的客製化彈性，涵蓋外掛機制、擴充註冊表、各擴充點細節、已知限制，以及實務整合案例，並評估其作為客製化任務控制系統基礎的可行性。

---

## 1. 什麼是 Open MCT

Open MCT 是一套「下一代任務控制框架」，用於任何會產生遙測資料的系統之規劃、操作與分析[^repo]。它由 NASA Ames 研究中心開發，實際用於 NASA 的太空船任務資料分析，以及實驗性探測車（rover）系統的規劃與操作[^repo]。

| 項目 | 內容 |
| --- | --- |
| GitHub 專案 | `nasa/openmct`[^repo] |
| 授權 | Apache License 2.0[^license] |
| 最新版本 | v4.3.1（2026-08-31 發布）[^releases] |
| GitHub 星數 | 約 13.2k[^repo] |
| Node 版本需求 | >= 24.14.1[^repo] |
| 官方網站 | `https://nasa.github.io/openmct/`[^site] |

授權為 Apache License 2.0，著作權標示為 2014–2024 年由美國政府（NASA 署長代表）持有[^license]。這代表它可被自由地用於商業與私有專案，只需保留授權與著作權聲明，這對客製化與再散布非常友善。

---

## 2. 架構總覽

Open MCT 以 **外掛為核心** 的架構設計。官方文件說明：

> 「Open MCT 可以透過呼叫 Open MCT API 的外掛來擴充。外掛是一組軟體元件（包含原始碼與資源，例如圖片與 HTML 樣板），被設計為可作為單一單位加入或移除。除了提供擴充機制外，大部分的 Open MCT 核心程式碼本身也是以外掛形式撰寫。」[^repo]

核心類別 `MCT` 在建構時會實例化所有 API 註冊表（registries），並安裝預設外掛；最後呼叫 `openmct.start()` 將 Vue.js 應用程式掛載到網頁上[^mctjs]。

```mermaid
graph TD
    A["MCT 類別建構"] --> B["實例化 API 註冊表"]
    B --> C["安裝預設外掛 plugins.js"]
    C --> D["開發者自訂外掛 openmct.install()"]
    D --> E["openmct.start()"]
    E --> F["掛載 Vue.js 應用程式"]

    B --> R1["openmct.types"]
    B --> R2["openmct.objects"]
    B --> R3["openmct.composition"]
    B --> R4["openmct.telemetry"]
    B --> R5["openmct.objectViews"]
    B --> R6["openmct.time"]
    B --> R7["openmct.indicators"]
    B --> R8["openmct.actions / menus"]
```

Open MCT 以 webpack 5 建置，打包為 UMD 模組，輸出 `dist/openmct.js`（全域名稱 `openmct`）[^webpack]。自 **v2.0.0** 起，舊式的 bundle API 與 Angular 1.x 依賴已被完全移除，改為純 JavaScript/ES6+，UI 元件使用 Vue.js 3[^repo]。

---

## 3. 外掛（Plugin）機制

Open MCT 的擴充方式是「安裝外掛」。外掛是一個函式，回傳一個安裝函式，該安裝函式在應用程式啟動時被呼叫，並接收 `openmct` API 物件[^apimd]：

```javascript
openmct.install(function install(openmctAPI) {
    // 在此進行註冊
});
```

常見模式是「高階函式」：外掛本身是一個接收設定參數、回傳安裝函式的函式，讓使用時可以帶入設定[^apimd]：

```javascript
openmct.install(openmct.plugins.CouchDB("http://localhost:8002/openmct"));
```

所有外掛必須在呼叫 `openmct.start()` **之前** 安裝[^apimd]。內建外掛集中註冊於 `src/plugins/plugins.js`，透過 `openmct.plugins.*` 取用[^pluginsjs]，例如：

- `openmct.plugins.LocalStorage()`：以瀏覽器 localStorage 作為持久化[^pluginsjs]
- `openmct.plugins.MyItems()`：提供「My Items」資料夾[^pluginsjs]
- `openmct.plugins.UTCTimeSystem()`：UTC 時間系統[^pluginsjs]
- `openmct.plugins.Espresso()` / `Snow()` / `DarkmatterTheme()`：佈景主題[^pluginsjs]
- `openmct.plugins.CouchDB()`：CouchDB 持久化[^pluginsjs]
- `openmct.plugins.Conductor()`：Time Conductor UI[^pluginsjs]

一個最小啟動範例如下[^apimd]：

```javascript
openmct.install(openmct.plugins.LocalStorage());
openmct.install(openmct.plugins.MyItems());
openmct.install(openmct.plugins.UTCTimeSystem());
openmct.time.setTimeSystem('utc');
openmct.install(openmct.plugins.Espresso());
openmct.start();
```

`openmct.start()` 可接收一個元素或 CSS 選擇器字串作為參數；若不帶參數，則會自動在 `<body>` 下建立一個 `<div>` 並掛載[^apimd]。

---

## 4. 擴充註冊表（Extension Registries）一覽

`MCT` 類別在 `openmct` 物件上初始化多個註冊表，每個註冊表對應一類擴充點[^mctjs]：

| API 屬性 | 用途 |
| --- | --- |
| `openmct.types` | 註冊／取得領域物件型別（domain object types）[^apimd] |
| `openmct.objects` | 管理領域物件、物件提供者（providers）與根節點[^apimd] |
| `openmct.composition` | 管理物件組合（樹狀階層）[^apimd] |
| `openmct.telemetry` | 遙測格式化、提供者、限制[^apimd] |
| `openmct.objectViews` | 領域物件的視圖[^viewreg] |
| `openmct.inspectorViews` | Inspector 面板視圖[^mctjs] |
| `openmct.toolbars` | 工具列視圖[^mctjs] |
| `openmct.time` | 時間系統、時鐘、時間邊界[^apimd] |
| `openmct.indicators` | 狀態指示器[^apimd] |
| `openmct.actions` | 動作（actions）[^mctjs] |
| `openmct.menus` | 右鍵選單[^mctjs] |
| `openmct.priority` | 優先序常數[^apimd] |

---

## 5. 各擴充點細節

### 5.1 自訂領域物件型別：`openmct.types.addType()`

型別註冊表讓開發者定義新的領域物件型別[^apimd]：

```javascript
openmct.types.addType('example.my-type', {
    name: "My Type",
    description: "This is a type that I added!",
    creatable: true,
    cssClass: 'icon-telemetry',
    initialize: function (model) {
        model.someProperty = 'default';
    }
});
```

欄位包含：`name`（名稱）、`description`（描述）、`initialize`（新物件初始化函式）、`creatable`（是否出現在「建立」選單，預設 `false`）、`cssClass`（套用於每個表示的 CSS 類別，用於圖示）[^apimd]。實作位於 `src/api/types/TypeRegistry.js`[^typereg]。

### 5.2 物件提供者：`openmct.objects.addProvider()` 與 `addRoot()`

物件提供者負責「從某個來源（遙測字典、持久化儲存等）建構領域物件」[^apimd]：

```javascript
openmct.objects.addProvider('example.namespace', {
    get: function (identifier) {
        return Promise.resolve({
            identifier: identifier,
            name: 'Example Object',
            type: 'example-object-type'
        });
    }
});
```

`addProvider(namespace, provider)` 的第一個參數是命名空間，第二個是提供者物件；`get(identifier)` 必須回傳一個解析為領域物件的 Promise[^apimd]。若想讓物件出現在樹狀結構頂層，使用 `openmct.objects.addRoot(identifier, priority)`[^apimd]。

值得注意的是，官方 API.md 對物件提供者目前主要描述 `get` 方法，並指出「未來物件提供者將支援其他方法，以啟用建立、更新、刪除等持久化操作」[^apimd]。然而實務上，`ObjectAPI` 已支援持久化判定：`isPersistable()` 會檢查提供者是否具備 `create` 與 `update` 方法（且非唯讀）[^objectapi]：

```javascript
isPersistable(idOrKeyString) {
    let identifier = parseKeyString(idOrKeyString);
    let provider = this.getProvider(identifier);
    if (provider?.isReadOnly) {
        return !provider.isReadOnly();
    }
    return provider !== undefined
        && provider.create !== undefined
        && provider.update !== undefined;
}
```

`ObjectAPI.save()` 對新物件呼叫 `provider.create(domainObject)`、對既有物件呼叫 `provider.update(domainObject)`[^objectapi]。因此「可持久化的物件提供者」實務上是一組 **duck-typed** 介面：具備 `get`、`create`、`update`（選配 `observe`、`isReadOnly`）即可，並無專屬的基底類別檔案[^objectapi]。

### 5.3 組合提供者：`openmct.composition.addProvider()`

組合提供者定義物件的樹狀階層（父子關係）[^apimd]：

```javascript
openmct.composition.addProvider({
    appliesTo: function (domainObject) {
        return domainObject.type === 'example.my-type';
    },
    load: function (domainObject) {
        return Promise.resolve([
            { namespace: 'example', key: 'child1' },
            { namespace: 'example', key: 'child2' }
        ]);
    }
});
```

- `appliesTo(domainObject)`：回傳此提供者是否適用於該物件[^apimd]
- `load(domainObject)`：回傳一個解析為 Identifier 陣列的 Promise，這些 Identifier 再由物件提供者取回實際物件[^apimd]

### 5.4 遙測提供者：`openmct.telemetry.addProvider()`

遙測提供者是客製化彈性的核心之一，用於整合任何資料來源。一個提供者最多可實作四組方法[^apimd]：

| 方法 | 必要性 | 說明 |
| --- | --- | --- |
| `supportsRequest` / `request` | 選用 | 歷史資料查詢。`request(domainObject, options)` 回傳 Promise，解析為依 domain 升序排序的遙測資料陣列[^apimd] |
| `supportsSubscribe` / `subscribe` | 選用 | 即時資料訂閱。`subscribe` 必須回傳一個「新的」取消訂閱函式[^apimd] |
| `supportsMetadata` / `getMetadata` | 選用 | 動態中介資料（metadata）[^apimd] |
| `supportsLimits` / `getLimitEvaluator` | 選用 | 限制／警示評估器[^apimd] |

```javascript
openmct.telemetry.addProvider({
    supportsRequest: function (domainObject, options) {
        return domainObject.type === 'example.telemetry';
    },
    request: function (domainObject, options) {
        // options 包含 start, end, domain
        return http.get('/history/' + domainObject.identifier.key
            + '?start=' + options.start + '&end=' + options.end)
            .then(function (resp) { return resp.data; });
    },
    supportsSubscribe: function (domainObject) { /*...*/ },
    subscribe: function (domainObject, callback) {
        return function unsubscribe() { /*...*/ };
    }
});
```

查詢的 `options` 物件包含 `start`、`end`、`domain`，並支援請求策略（request strategies）：`latest`（以深度為基礎）與 `minmax`（供圖表使用，帶 `size` 參數）[^apimd]。`request` 也會收到一個含 `aborted` 屬性的 signal 物件，用於偵測使用者是否中止查詢[^apimd]。

開發者亦可註冊自訂的遙測格式：`openmct.telemetry.addFormat({ key, format, parse, validate })`[^apimd]。內建格式包含 `number`、`string`、`enum`、`utc`、`duration`[^apimd]。

### 5.5 自訂視圖：`openmct.objectViews.addProvider()`

視圖提供者讓開發者為領域物件定義新的呈現方式[^viewreg]：

```javascript
openmct.objectViews.addProvider({
    key: 'my-custom-view',
    name: 'My Custom View',
    cssClass: 'icon-mission',
    canView: function (domainObject) {
        return domainObject.type === 'example.telemetry';
    },
    priority: function (domainObject) {
        return openmct.priority.HIGH;
    },
    view: function (domainObject, objectPath) {
        return {
            show: function (element, isEditing, viewOptions) {
                element.innerText = 'Hello from custom view!';
            },
            destroy: function () { /* 清理資源 */ }
        };
    }
});
```

關鍵成員包含 `key`（唯一識別）、`name`、`cssClass`、`canView(domainObject)`、`canEdit`、`priority(domainObject)` 以及 `view(domainObject, objectPath)`（回傳含 `show()` 與 `destroy()` 的 View 物件）[^viewreg]。`show(element, isEditing, viewOptions)` 中的 `viewOptions.renderWhenVisible(callback)` 支援「可見性渲染」，只在視圖進入視窗時才渲染，以提升效能[^apimd]。

優先序常數由 `openmct.priority` 提供：`HIGHEST`（Infinity）、`HIGH`（1000）、`Default`（0）、`LOW`（-1000）、`LOWEST`（-Infinity）[^apimd]。

### 5.6 自訂時間系統與時鐘：`openmct.time`

Open MCT 的時間 API 允許註冊自訂時間系統與時鐘[^apimd]：

```javascript
openmct.time.addTimeSystem({
    key: 'utc',
    name: 'UTC Time',
    cssClass: 'icon-clock',
    timeFormat: 'utc',
    durationFormat: 'duration',
    isUTCBased: true
});
```

時鐘來源可自動跳動，需實作 `on`、`off`、`currentValue`，並以 `openmct.time.addClock(clock)` 註冊[^apimd]。時間模式分為 `realtime`（由時鐘驅動）與 `fixed`（固定邊界）[^apimd]。此外，Time Conductor 亦提供設定 API[^apimd]。

### 5.7 持久化後端

持久化是透過實作物件提供者的 `create`/`update` 方法來達成。Open MCT 內建兩種持久化外掛：

1. **LocalStorage**：以瀏覽器 `window.localStorage` 為後端，提供 `get`、`create`、`update`、`isReadOnly`[^localstorage]。
2. **CouchDB**：支援多資料庫、命名空間、唯讀模式與狀態指示器[^couchdb]。

以 `openmct.install(openmct.plugins.LocalStorage())` 或 `openmct.install(openmct.plugins.CouchDB('http://localhost:8002/openmct'))` 安裝[^pluginsjs]。若需要其他後端（例如關聯式資料庫或雲端儲存），開發者可自行實作提供者的 `create` 與 `update` 方法並以 `openmct.objects.addProvider()` 註冊。

### 5.8 狀態指示器與其他擴充點

- **指示器**：`openmct.indicators.add()` 可加入狀態列指示器，支援自訂顏色、圖示與文字[^apimd]。
- **動作與選單**：`openmct.actions` 與 `openmct.menus` 可加入自訂動作與右鍵選單項目[^mctjs]。
- **計畫 API**：`openmct.plan.addProvider()` 可註冊計畫執行狀態提供者[^apimd]。
- **使用者 API**：`openmct.user` 提供使用者管理[^apimd]。

### 5.9 佈景主題與品牌

Open MCT 內建三種佈景主題，全部以外掛形式實作[^pluginsjs]：

| 主題外掛 | 說明 |
| --- | --- |
| `openmct.plugins.Espresso()` | 深色主題（預設）[^pluginsjs] |
| `openmct.plugins.Snow()` | 淺色主題[^pluginsjs] |
| `openmct.plugins.DarkmatterTheme()` | 另一深色變體[^pluginsjs] |

主題以 SCSS 實作，`installTheme()` 僅是替換一個帶有 `data-theme` 屬性的 `<link>` 樣式表元素[^installtheme]。**沒有官方的品牌／Logo 替換 API**：要更換 Logo、favicon 或 About 對話框內容，需直接修改 HTML 與 SCSS 資源，屬於開發者層級的手動工作[^branding]。目前也沒有「使用者於執行時切換主題」的內建機制，這是一項已知的功能缺口[^issue4203]。

---

## 6. 客製化彈性的評估

### 6.1 優勢

- **外掛優先架構**：核心功能本身即以外掛實作，擴充點與核心使用同一套機制，學習曲線一致[^repo]。
- **完整的註冊表 API**：從物件型別、資料來源、視圖到時間系統皆有對應的註冊 API，涵蓋任務控制系統的主要客製需求[^apimd]。
- **可作為依賴使用**：官方建議「以 npm 依賴方式使用，而非 fork」，開發者只需撰寫自己的外掛，再以 webpack 打包即可[^asdep]。
- **TypeScript 型別宣告**：隨套件附帶由 JSDoc 產生的 `.d.ts` 檔，可在 `tsconfig` 中以 `paths` 指向 `node_modules/openmct/dist/openmct.d.ts`[^apimd]。
- **寬鬆授權**：Apache 2.0 允許商業與私有客製[^license]。
- **活躍生態**：官方提供教學 repo、外掛範本，社群亦有 YAMCS、GraphQL、ROS 等整合[^tutorial][^hello][^yamcs][^graphem]。

### 6.2 限制與痛點

| 限制 | 說明 |
| --- | --- |
| 缺乏品牌／主題 API | 無官方 Logo 替換或品牌設定 API，需手動改檔案[^branding] |
| 無執行時使用者偏好設定 | 無法於執行時切換主題或設定圖表顏色，社群已爭取多年[^issue4203] |
| 圖表色彩數量有限 | 單一圖表超過約 20 條遙測線後顏色會重複，而任務常需 30–50 條以上[^issue4010] |
| 使用者偏好無 API | 偏好儲存於 localStorage，無法跨裝置攜帶[^issue520] |
| 文件覆蓋不全 | 部分擴充點（自訂視圖、工具列、動作）文件尚未完整[^gettingstarted] |
| 舊版 API 移除 | v2.0.0 移除 Angular 1.x 舊 bundle API，舊外掛需移植[^repo] |
| 無 PWA／離線支援 | 有請求但尚未實作[^issue8424] |

---

## 7. 實務整合案例

Open MCT 已被多個真實專案客製化，證明其彈性：

- **YAMCS 遙測後端**：`akhenry/openmct-yamcs` 外掛將 Open MCT 連接至 YAMCS 任務控制系統，提供遙測字典、歷史資料與即時 WebSocket 訂閱，並支援 XTCE 擴充屬性[^yamcs]。已知限制是「同一時間僅能設定單一 YAMCS 實例」[^yamcs]。
- **完整堆疊範例**：`scottbell/openmct-quickstart` 以 Docker Compose 整合 Apache、YAMCS、CouchDB 與模擬器，展示接近生產環境的部署[^quickstart]。
- **NASA AMMOS MCWS**：`NASA-AMMOS/openmct-mcws` 以 YAML recipe 宣告式設定外掛、主題、持久化命名空間與顯示佈局，並支援執行時 `mcws-config.json` 覆寫，專為企業級 NASA 部署設計[^mcws]。
- **GraphQL 整合**：`marcelo-earth/graphem` 以完整 TypeScript 實作，將 GraphQL 伺服器接上 Open MCT，同時支援查詢（歷史）與訂閱（即時）[^graphem]。

---

## 8. 結論與建議

Open MCT 的客製化彈性屬於「**架構層級的高度可擴充**」：透過外掛與註冊表 API，幾乎所有核心面向（物件型別、資料來源、視圖、時間、持久化）都可替換或擴充，且官方鼓勵以依賴方式整合而非 fork，授權寬鬆、生態活躍。這使它非常適合作為客製化任務控制系統的基礎。

然而，其彈性主要集中在「**功能擴充**」而非「**外觀與使用者偏好**」：品牌／Logo 替換、執行時主題切換、圖表配色等面向缺乏官方 API，需手動介入或有已知限制。

**實務建議**：

1. 以 npm 依賴方式引入 `openmct`，撰寫自有外掛，並參考 `nasa/openmct-hello` 範本[^hello]。
2. 資料整合優先透過 `openmct.telemetry.addProvider()` 與 `openmct.objects.addProvider()`，將後端（如 YAMCS、GraphQL 或自建 API）抽象為提供者。
3. 品牌與主題客製需預期為手動工作：撰寫自訂 SCSS 主題外掛，並修改 HTML／資源以替換 Logo。
4. 若需執行時使用者偏好（主題、配色），須自行於外掛層實作，或追蹤上游 issue #4203[^issue4203]。

---

## 參考文獻

[^repo]: National Aeronautics and Space Administration. (n.d.). *nasa/openmct: Open Mission Control Technologies*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct
[^apimd]: National Aeronautics and Space Administration. (n.d.). *API.md*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/API.md
[^license]: National Aeronautics and Space Administration. (n.d.). *LICENSE.md*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/LICENSE.md
[^releases]: National Aeronautics and Space Administration. (2026, August 31). *Releases · nasa/openmct*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/releases
[^site]: National Aeronautics and Space Administration. (n.d.). *Open MCT*. Retrieved 2026-11-27, from https://nasa.github.io/openmct/
[^documentation]: National Aeronautics and Space Administration. (n.d.). *Documentation*. Retrieved 2026-11-27, from https://nasa.github.io/openmct/documentation/
[^mctjs]: National Aeronautics and Space Administration. (n.d.). *src/MCT.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/MCT.js
[^pluginsjs]: National Aeronautics and Space Administration. (n.d.). *src/plugins/plugins.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/plugins/plugins.js
[^typereg]: National Aeronautics and Space Administration. (n.d.). *src/api/types/TypeRegistry.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/api/types/TypeRegistry.js
[^objectapi]: National Aeronautics and Space Administration. (n.d.). *src/api/objects/ObjectAPI.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/api/objects/ObjectAPI.js
[^viewreg]: National Aeronautics and Space Administration. (n.d.). *src/ui/registries/ViewRegistry.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/ui/registries/ViewRegistry.js
[^webpack]: National Aeronautics and Space Administration. (n.d.). *.webpack/webpack.common.mjs*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/.webpack/webpack.common.mjs
[^localstorage]: National Aeronautics and Space Administration. (n.d.). *src/plugins/localStorage/plugin.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/plugins/localStorage/plugin.js
[^couchdb]: National Aeronautics and Space Administration. (n.d.). *src/plugins/persistence/couch/plugin.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/plugins/persistence/couch/plugin.js
[^installtheme]: National Aeronautics and Space Administration. (n.d.). *src/plugins/themes/installTheme.js*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/blob/master/src/plugins/themes/installTheme.js
[^tutorial]: National Aeronautics and Space Administration. (n.d.). *nasa/openmct-tutorial*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct-tutorial
[^hello]: National Aeronautics and Space Administration. (n.d.). *nasa/openmct-hello*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct-hello
[^asdep]: unlikelyzero. (n.d.). *openmct-as-a-dependency*. GitHub. Retrieved 2026-11-27, from https://github.com/unlikelyzero/openmct-as-a-dependency
[^yamcs]: Henry, A. (n.d.). *openmct-yamcs*. GitHub. Retrieved 2026-11-27, from https://github.com/akhenry/openmct-yamcs
[^quickstart]: Bell, S. (n.d.). *openmct-quickstart*. GitHub. Retrieved 2026-11-27, from https://github.com/scottbell/openmct-quickstart
[^mcws]: NASA AMMOS. (n.d.). *openmct-mcws*. GitHub. Retrieved 2026-11-27, from https://github.com/NASA-AMMOS/openmct-mcws
[^graphem]: Marcelo, E. (n.d.). *graphem*. GitHub. Retrieved 2026-11-27, from https://github.com/marcelo-earth/graphem
[^gettingstarted]: National Aeronautics and Space Administration. (n.d.). *Getting Started*. Retrieved 2026-11-27, from https://nasa.github.io/openmct/getting-started/
[^branding]: National Aeronautics and Space Administration. (n.d.). *nasa/openmct* (themes and branding assets; no dedicated branding API). GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct
[^issue4203]: National Aeronautics and Space Administration. (n.d.). *Global Settings [Issue #4203]*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/issues/4203
[^issue4010]: National Aeronautics and Space Administration. (n.d.). *Limited plot color palette [Issue #4010]*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/issues/4010
[^issue520]: National Aeronautics and Space Administration. (n.d.). *Store user preferences [Issue #520]*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/issues/520
[^issue8424]: National Aeronautics and Space Administration. (n.d.). *PWA/offline support [Issue #8424]*. GitHub. Retrieved 2026-11-27, from https://github.com/nasa/openmct/issues/8424
