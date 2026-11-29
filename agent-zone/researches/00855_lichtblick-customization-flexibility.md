# Lichtblick 的客製化彈性調查

## 摘要

Lichtblick（前身為 BMW 集團自 Foxglove Studio 分叉出來的專案）是一套用於機器人領域的整合式視覺化與診斷工具，可於瀏覽器或桌面端（Linux、Windows、macOS）執行[^gh]。本報告調查其「客製化彈性」——也就是使用者或開發團隊能在多大程度上改造它的外觀、面板、資料來源與整體產品行為。

結論先講：Lichtblick 的客製化彈性在最上層（擴充套件：自訂面板、訊息轉換器、Topic 別名、相機模型）到最底層（直接分叉整個 monorepo，替換 AppBar、主題、資料來源工廠）之間，提供了完整且分層的切入點。其 MPL-2.0 授權採「檔案層級」的 copyleft，使廠商能在保留 MPL 檔案的同時，將自己新增的檔案以專有授權發布[^mpl]。

---

## 1. 專案基本資料

| 項目 | 內容 |
| --- | --- |
| 名稱 | Lichtblick（Lichtblick Suite） |
| 維護組織 | BMW Group（GitHub 組織 `lichtblick-suite`）[^gh] |
| 授權 | Mozilla Public License 2.0（MPL-2.0），屬 open core 模式[^license] |
| 起源 | Foxglove Studio 的分叉（fork）；LICENSE 同時載明 BMW AG（2024）與 Foxglove Technologies Inc.（2021–2024）版權[^license] |
| GitHub 星數 | 約 1.3k stars（調查時）[^gh] |
| 相關分叉 | Flora（`flora-suite/flora`）為 Lichtblick 的再分叉[^flora] |

Lichtblick 移除了對 Foxglove 雲端服務（如 `assets.foxglove.dev`）的依賴，操作時不需要 Foxglove 帳號或雲端連線[^gh]。此外它內建 Opt-in 的 OpenTelemetry 遙測（預設關閉，不收集 PII），官方公開建置版本除非明確編入 `OTLP_ENDPOINT`，否則不啟用遙測[^gh]。

```mermaid
graph LR
  A["Foxglove Studio<br/>(foxglove/studio)"] -->|fork| B["Lichtblick<br/>(BMW Group)"]
  B -->|fork| C["Flora<br/>(flora-suite)"]
```

---

## 2. 客製化的四個層次

Lichtblick 的客製化彈性可分為四個由外而內的層次。越靠外層，使用者（非工程師）即可操作；越靠內層，需要具備 TypeScript／React 與建置能力。

```mermaid
graph TD
  L1["第 1 層：使用者設定<br/>主題、版面配置、URDF、面板設定"]
  L2["第 2 層：擴充套件 (.foxe)<br/>自訂面板、訊息轉換器、Topic 別名、相機模型"]
  L3["第 3 層：自訂資料來源<br/>WebSocket 伺服器、Player / IDataSourceFactory"]
  L4["第 4 層：分叉整個 monorepo<br/>白標、替換 AppBar、主題套件、嵌入式 App"]
  L1 --> L2 --> L3 --> L4
```

---

## 3. 第 1 層：使用者設定層級的客製化

### 3.1 色彩主題（Themes）

於「Settings → General → Color scheme」可選擇 Light、Dark 或 Follow OS[^settings]。主題由 monorepo 中的 `packages/theme` 套件（`@lichtblick/theme`）管理，底層使用 MUI（Material UI）搭配 `tss-react`；預設強調色為橘色 `#EF833A`[^theme]。面板可透過 `RenderState.colorScheme`（值為 `"dark"` 或 `"light"`）在執行期得知目前配色並自行調整[^pec]。

### 3.2 版面配置（Layouts）

- 使用者可建立、編輯、命名、複製、匯入、匯出與刪除版面配置。
- Web 版儲存於 IndexedDB，桌面版則儲存於本機；可匯入／匯出為 JSON 檔案[^layouts]。
- 支援以 Cmd/Ctrl 或 Shift 進行多選批次操作[^layouts]。
- 桌面版可從 `~/.lichtblick-suite/layouts/` 目錄自動載入 `.json` 版面（以名稱為識別，同名不重複匯入）[^layouts][^gh]。
- 啟動時可透過命令列參數 `--defaultLayout="layout_name"` 指定預設版面[^layouts]。

### 3.3 我的最愛版面（Favorite Layouts）

Lichtblick 新增「favorite layouts」功能，可將常用版面加星號釘選到側邊欄頂端；啟動時會自動選取第一個最愛版面（組織層級的最愛優先於個人最愛）[^fav]。

### 3.4 3D 面板中的 URDF 資產

3D 面板支援透過「Custom Layers → URDF Layer」載入 URDF 模型，來源型別包括[^3d]：

| 來源型別 | 說明 |
| --- | --- |
| URL | HTTP/HTTPS 連結或 `package://` 路徑 |
| File | 本機檔案路徑（僅桌面版） |
| Parameter | 含 URDF 內容的 ROS 參數 |
| Topic | 含 URDF 資料的訊息串流 |

顯示設定包含 frame prefix（用於 transform 命名空間隔離）、顯示模式（Visual、Collision、Automatic geometry）、顏色／透明度 fallback、外框與座標軸輔助、手動關節定位、逐連結（per-link）可見性與偏移調整等[^3d]。連上 ROS 後，模型可自動自 `/robot_description` 參數載入[^3d]。

### 3.5 實驗性功能開關

Lichtblick 提供獨立的實驗性功能設定區塊（例如記憶體使用量指示器），預設關閉，由使用者自行選擇啟用[^gh]。

---

## 4. 第 2 層：擴充套件（Extensions）

擴充套件是 Lichtblick 最核心、文件最完整的客製化機制。一個擴充套件是一個 `.foxe` 檔案（本質為 ZIP 壓縮檔），內含編譯後的程式碼與由 `package.json` 衍生的 manifest[^ext-intro]。

### 4.1 擴充套件型別

Lichtblick 的擴充套件 API 提供四種註冊能力[^ext-ctx]：

| 能力 | 註冊方法 | 用途 |
| --- | --- | --- |
| 自訂面板 | `registerPanel()` | 以 React/JS 建立自己的 UI 元件，訂閱 Topic、發布訊息 |
| 訊息轉換器 | `registerMessageConverter()` | 將訊息從一種 schema 轉為另一種（1:1 對應） |
| Topic 別名 | `registerTopicAliases()` | 在不更動資料來源的前提下，對外提供更友善或標準化的 Topic 名稱 |
| 自訂相機模型 | `registerCameraModel()` | 支援非針孔（如魚眼）的畸變模型 |

延伸閱讀：`registerCameraModel` 的 `name` 必須與 `CameraInfo.distortion_model` 完全一致[^cam]。

### 4.2 擴充套件進入點：`activate()`

擴充套件必須匯出單一的 `activate` 函式，接收 `ExtensionContext`[^ext-mod]：

```typescript
import { ExtensionContext } from "@lichtblick/suite";
import { initMyPanel } from "./MyPanel";

export function activate(extensionContext: ExtensionContext): void {
  extensionContext.registerPanel({
    name: "my-panel",
    initPanel: initMyPanel,
  });
}
```

`ExtensionContext` 的完整介面如下[^ext-ctx]：

- 屬性 `mode`：`"production" | "development" | "test"`
- `registerPanel({ name, initPanel })`
- `registerMessageConverter({ fromSchemaName, toSchemaName, converter, panelSettings?, supportsLatestPerRenderTick? })`
- `registerTopicAliases(({ topics, globalVariables }) => TopicAlias[])`
- `registerCameraModel({ name, modelBuilder })`

### 4.3 面板 API：`PanelExtensionContext`

`PanelExtensionContext` 是面板與 Lichtblick 互動的主要介面[^pec]。摘要其關鍵方法：

| 方法 | 說明 |
| --- | --- |
| `watch(field)` | 訂閱 `RenderState` 特定欄位的變更（如 `topics`、`currentFrame`、`variables`） |
| `subscribe(subs)` | 訂閱 Topic，可帶 `convertTo`、`preload`、`sampling` 等選項 |
| `onRender((state, done) => void)` | 設定繪製回呼 |
| `saveState(partial)` | 將面板狀態持久化進版面配置 |
| `updatePanelSettingsEditor(tree)` | 顯示設定編輯器 UI |
| `setVariable(name, value)` | 設定全域變數 |
| `setParameter(name, value)` | 設定資料來源參數 |
| `setSharedPanelState(state)` | 在同性質面板間共享狀態 |
| `setPreviewTime(time)` / `seekPlayback(time)` | 共享預覽時間／跳轉播放 |
| `advertise()` / `publish()` / `unadvertise()` | 發布訊息 |
| `callService(service, request)` | 呼叫 ROS 服務 |
| `unstable_subscribeMessageRange(args)` | 串流完整訊息歷史（實驗性） |
| `getMessageAtTime(topic, time)` | 取得特定時間點的訊息 |
| `getTopicSchema(topic)` / `getSchema(schemaName)` | Schema 內省 |

可被 `watch` 的 `RenderState` 欄位包含 `currentFrame`、`allFrames`、`didSeek`、`parameters`、`variables`、`topics`、`services`、`currentTime`、`startTime`、`endTime`、`previewTime`、`colorScheme`、`appSettings` 等[^pec]。

`Subscription` 物件支援的欄位為[^pec]：

```typescript
type Subscription = {
  topic: string;
  convertTo?: string;   // 要求轉換後的 schema
  preload?: boolean;     // 預先載入完整歷史
  sampling?: { mode: "latest-per-render-tick" };
};
```

### 4.4 訊息轉換器（Message Converters）

訊息轉換器以 **schema 為單位**（而非 Topic）進行轉換，採 `fromSchemaName → toSchemaName` 對應[^mc]：

```typescript
extensionContext.registerMessageConverter({
  fromSchemaName: "custom/Point2D",
  toSchemaName: "foxglove.Point2",
  converter: (msg) => ({ x: msg.x, y: msg.y }),
});
```

重點特性[^mc]：

- `supportsLatestPerRenderTick: true` 可啟用取樣，每個繪製週期只解碼最新一筆訊息，以優化效能。
- 轉換器可存取 `globalVariables` 與 `MessageConverterContext`（含 `emitAlert()` 用於發出診斷警示）。
- 可透過 `panelSettings` 定義每個 Topic 的設定，並在轉換時以 `event.topicConfig` 存取。

### 4.5 Topic 別名（Topic Aliases）

Topic 別名讓擴充套件在不改動資料來源的前提下，對外提供標準化或更友善的 Topic 名稱[^ta]：

```typescript
extensionContext.registerTopicAliases(({ topics, globalVariables }) => {
  return [{ name: "/pose", sourceTopicName: "/robot/pose" }];
});
```

支援的能力包括：簡單重新命名、依全域變數條件切換、命名空間前綴（如 `/sim/*`）、依 schema 過濾等[^ta]。面板訂閱別名後，Lichtblick 會自動路由到真正的來源 Topic[^ta]。

### 4.6 設定樹（Settings Tree）與設定 API

面板可透過 `updatePanelSettingsEditor()` 呈現設定編輯器，其「設定樹」支援的欄位型別相當豐富[^st]：

`autocomplete`、`boolean`、`rgb`、`rgba`、`gradient`、`messagepath`、`number`、`select`、`string`、`toggle`、`slider`、`vec2`、`vec3`、`legendcontrols`。

動作（actions）型別包含 `update`、`perform-node-action`、`reorder-node`，並支援節點動作、分隔線、可見性切換、可重排節點等[^st]。訊息轉換器則透過 `PanelSettings<ExtensionSettings>`（`settings()`、`handler()`、`defaultConfig`）定義每個 Topic 的設定 UI[^sa]。

### 4.7 開發與打包流程

| 步驟 | 指令 | 說明 |
| --- | --- | --- |
| 產生專案骨架 | `npm init lichtblick-extension@latest my-extension` | 使用 `create-lichtblick-extension` 工具，需求 Node.js 18+ |
| 建置 | `npm run build` | 產出 `.foxe` 於 `dist/` |
| 本機安裝 | `npm run local-install` | 建置並安裝到本機擴充套件資料夾 |
| 打包 | `npm run package` | 產生可散布的 `.foxe` |

安裝方式有二：將 `.foxe` 檔拖放進 Lichtblick，或手動複製到 `~/.lichtblick/extensions/`（捆綁安裝則位於 `~/.lichtblick/extensions/<publisher>.<name>-<version>/`）[^ext-intro]。`.foxe` 格式源自 Foxglove，Lichtblick 維持與 Foxglove 1.x 的向後相容[^ext-intro]。

`package.json` 的必要欄位包含 `name`、`displayName`、`description`、`publisher`、`version`、`license`、`main`（必須為 `"./dist/extension.js"`）等[^ext-intro]。

### 4.8 擴充套件 API 型別來源

所有型別定義集中於 `packages/suite/src/index.ts`，並以 `@lichtblick/suite` 套件發布至 npm[^npm]：

```typescript
import type {
  ExtensionContext,
  PanelExtensionContext,
  RenderState,
  Topic,
  Subscription,
  MessageEvent,
  LayoutActions,
  Immutable,
  SettingsTree,
  SettingsTreeNode,
  SettingsTreeField,
  SettingsTreeAction,
  ParameterValue,
  VariableValue,
  AppSettingValue,
  RegisterMessageConverterArgs,
  TopicAliasFunction,
  ExtensionPanelRegistration,
  MessageConverterContext,
  MessageConverterAlert,
} from "@lichtblick/suite";
```

---

## 5. 第 3 層：自訂資料來源

### 5.1 內建支援的資料格式

**本機檔案**[^local]：

| 格式 | 副檔名 | 實作類別 |
| --- | --- | --- |
| ROS 1 bag | `.bag` | `Ros1LocalBagDataSourceFactory` |
| ROS 2 bag | `.db3` | `Ros2LocalBagDataSourceFactory` |
| ROS 2 / MCAP | `.mcap` | `McapLocalDataSourceFactory` |
| PX4 ULog | `.ulg`, `.ulog` | `UlogLocalDataSourceFactory` |

**即時／串流來源**[^live]：

| 來源 | 協定 | 說明 |
| --- | --- | --- |
| Foxglove WebSocket | WebSocket | 支援發布、呼叫服務、讀寫參數 |
| Rosbridge | WebSocket | 支援發布與呼叫服務，不支援 action 與參數讀寫 |
| ROS 1（直連） | TCP/XMLRPC | 僅桌面版，使用 `ROS_MASTER_URI` 與 `ROS_HOSTNAME` |
| Velodyne Lidar | UDP | 僅桌面版，直讀光達資料 |
| 遠端檔案（URL） | HTTP(S) | 需 CORS 與 range request 支援 |

此外另提供 NuScenes 範例資料（MCAP）[^local]。

**能力對照表**[^live]：

| 功能 | Foxglove WebSocket | Rosbridge | ROS 1（直連） |
| --- | --- | --- | --- |
| 串流 ROS 1 資料 | 可 | 可 | 可 |
| 串流 ROS 2 資料 | 可 | 可 | 不可 |
| 串流自訂資料 | 可 | 不可 | 不可 |
| 自訂訊息 schema | 可 | 可 | 可 |
| 發布訊息 | 可 | 可 | 可 |
| 呼叫服務 | 可 | 可 | 不可 |
| 呼叫 action | 不可 | 不可 | 不可 |
| 讀寫參數 | 可 | 不可 | 不可 |

### 5.2 三種自訂資料來源途徑

1. **擴充套件層**：透過自訂面板與訊息轉換器，將自訂 schema 轉為 Lichtblick 已知 schema（如 `lichtblick.LocationFix`）；或以 Topic 別名整理 Topic 名稱[^ext-intro]。
2. **自訂 WebSocket 伺服器**：官方文件提供「Create Custom WebSocket Server」指南，可用 Foxglove WebSocket 協定實作任意自訂資料來源[^live][^wsguide]。
3. **原始碼層**：實作 `Player` 介面並註冊 `IDataSourceFactory`，即可新增資料來源；現有實作（`RosbridgePlayer`、`FoxgloveWebSocketPlayer`、`Ros1Player`、`VelodynePlayer`、`IterablePlayer`）可作為範本[^ds]。

Lichtblick 亦正在開發自家的 `@lichtblick/ws-protocol` 套件，以逐步取代對 `@foxglove/ws-protocol` 的依賴[^gh]。

### 5.3 WebSocket 協定相容性

Lichtblick 早期僅支援 `foxglove.websocket.v1` 子協定，而 Foxglove 新版 SDK 使用 `foxglove.sdk.v1`，造成不相容。自 v1.22.0（2025 年 12 月）起，Lichtblick 在 WebSocket 握手時同時宣告兩種子協定，因此可同時相容舊版 ws-protocol 伺服器（含 `foxglove_bridge` 0.8.x）與新版 Foxglove SDK 伺服器（含 `foxglove_bridge` 3.x）[^gh]。

---

## 6. 第 4 層：分叉整個 monorepo（白標與嵌入）

### 6.1 Monorepo 套件結構

Lichtblick 採用 Yarn Workspaces 管理，`packages/` 下的主要套件如下[^contrib]：

| 套件 | npm 名稱 | 用途 |
| --- | --- | --- |
| `suite` | `@lichtblick/suite` | 核心型別與訊息定義（公開發布至 npm） |
| `suite-base` | `@lichtblick/suite-base` | 應用主體：面板、播放器、資料來源、workspace、主題、providers、UI 元件 |
| `suite-desktop` | `@lichtblick/suite-desktop` | Electron 專屬：webpack 設定、electron-builder 設定、IPC、原生選單／視窗（private） |
| `suite-web` | `@lichtblick/suite-web` | Web 專屬：webpack 設定與 entrypoint（private） |
| `theme` | `@lichtblick/theme` | MUI 主題：dark/light 調色盤、字型、元件樣式 |
| `hooks` | `@lichtblick/hooks` | 共用 React hooks |
| `log` | `@lichtblick/log` | 日誌工具 |
| `den` | `@lichtblick/den` | 資料與非同步工具（如以 `race` 取代 `Promise.race`） |
| `mcap-support` | `@lichtblick/mcap-support` | MCAP 檔案格式支援 |
| `message-path` | `@lichtblick/message-path` | Message path 解析 |
| `comlink-transfer-handlers` | `@lichtblick/comlink-transfer-handlers` | Comlink 傳輸處理工具 |
| `eslint-plugin-suite` | `@lichtblick/eslint-plugin-suite` | 自訂 ESLint 規則 |
| `typescript-transformers` | `@lichtblick/typescript-transformers` | TypeScript 自訂 transformer |

其他頂層 workspace：`desktop/`（Electron 進入點）、`web/`（Web 進入點）、`benchmark/`（效能基準）、`e2e/`（Playwright 端對端測試）[^contrib]。

### 6.2 建置流程

- 套件管理器：Yarn 3.6.3（透過 Corepack 啟用）[^contrib]
- 建置工具：Webpack 5（Web 與桌面皆同）[^contrib]
- TypeScript：v6.0.3（strict 模式）[^contrib]
- 格式化：Biome（lineWidth: 100）；Lint：ESLint[^contrib]
- 測試：Jest（單元）、Playwright（E2E）；元件開發：Storybook[^contrib]

```sh
corepack enable
yarn install

yarn desktop:serve        # Webpack dev server（終端 1）
yarn desktop:start        # 啟動 Electron（終端 2）
yarn web:serve            # Web 版於 http://localhost:8080

yarn desktop:build:prod    # 桌面版 production 建置
yarn package:linux         # 打包 Linux（另有 package:win / package:darwin）
yarn web:build:prod        # Web 版建置
yarn build:packages        # 僅建置 packages/*
```

桌面版使用 Electron v45.3.3，打包工具為 electron-builder v26.18.0，設定委派至 `@lichtblick/suite-desktop/src/electronBuilderConfig`；產物輸出至 `dist/`，並內含 `electron-updater` 自動更新機制[^contrib]。macOS 另支援 Quick Look 擴充[^contrib]。

### 6.3 白標（White-label）與嵌入

`@lichtblick/suite-base` 匯出三個關鍵元件，構成白標的切入點[^base]：

- **`App`**：主應用元件，公開所有客製化 props。
- **`SharedRoot`**：提供主題、CSS baseline、error boundary 與 context 的外層包裝。
- **`StudioApp`**：自足版本，從 `SharedRootContext` 讀取設定，適合嵌入。

`App` 元件的客製化 props（`AppProps`）[^base]：

| Prop | 白標用途 |
| --- | --- |
| `appConfiguration` | 提供自訂的設定儲存（如 localStorage、遠端 API） |
| `appParameters` | 啟動時傳入自訂參數 |
| `dataSources: IDataSourceFactory[]` | 自行增減可用的資料協定 |
| `extensionLoaders` | 提供自訂的擴充套件載入機制 |
| `layoutLoaders` | 控制版面配置的載入／儲存（如改用遠端 API 取代 IndexedDB） |
| `nativeAppMenu` | 桌面版：自訂原生選單 |
| `nativeWindow` | 桌面版：視窗控制回呼 |
| `extraProviders` | 注入自訂 React context provider（如分析、驗證） |
| `appBarLeftInset` | 為自訂標題列元素預留空間 |
| `onAppBarDoubleClick` | 自訂最大化／還原行為 |
| `showCustomWindowControls` | 顯示／隱藏自訂視窗控制項 |
| `AppBarComponent`（透過 `SharedRoot`） | **以自訂元件完全替換上方工具列**，是改變品牌／Logo／導覽的主要方式 |

嵌入範例[^base]：

```tsx
import { SharedRoot, StudioApp } from "@lichtblick/suite-base";

<SharedRoot
  appConfiguration={myConfig}
  appParameters={myParams}
  dataSources={myDataSources}
  extensionLoaders={myExtensions}
  deepLinks={[]}
  AppBarComponent={MyCustomAppBar}
>
  <StudioApp />
</SharedRoot>
```

此外，應用支援從遠端 API 載入版面配置：當 `APP_CONFIG.apiUrl` 設定後，會讀取 URL 的 `?workspace=...` 並使用 `LayoutsAPI` / `LayoutFavoritesAPI`，因此可實現伺服器端的版面管理，適合白標部署[^base]。

### 6.4 主題重品牌化

`@lichtblick/theme` 的 `palette.ts` 定義 dark 與 light 兩組調色盤，強調色為 `#EF833A`[^theme]。重品牌化的兩條路徑為[^theme]：

1. 分叉並修改 `createMuiTheme.ts` 與 palette 檔案。
2. 以自訂 MUI theme 包裝 `ColorSchemeThemeProvider`。

### 6.5 MPL-2.0 對分叉的授權意涵

MPL-2.0 是**檔案層級**的 copyleft，與 GPL／LGPL 的「整份作品」層級不同，這對白標極為關鍵[^mpl]：

**允許：**
- 分叉、修改、重新品牌化、新增功能。
- 散布修改版本。
- 將 MPL 程式碼與專有程式碼組合成「Larger Work」（第 3.3 條）——這是 MPL 與 GPL 的關鍵差異。
- 對副本收費（但仍須提供原始碼）。

**要求：**
1. **MPL 涵蓋的檔案須維持開源**：任何源自 Lichtblick 的檔案（或其修改版）必須以 MPL-2.0 散布，不得更改個別包含 MPL 程式碼之檔案的授權。
2. **保留授權聲明**：所有涵蓋檔案的 MPL 標頭（`// SPDX-License-Identifier: MPL-2.0`）必須保留，不得移除或變更（第 3.4 條）。
3. **提供原始碼**：若以二進位／執行檔形式散布，必須同時以不超過散布成本的方式提供原始碼（第 3.2 條）。
4. **貢獻以 MPL-2.0 授權**：你對上游專案的貢獻將以 MPL-2.0 授權。

**專有使用的可行性：**
- 若修改了既有的 MPL 檔案（例如 `palette.ts`），該檔案仍為 MPL-2.0。
- 若在**全新檔案**中建立自訂 `AppBarComponent`、後端伺服器、驗證系統、workspace API，這些新檔案可維持專有。

值得注意的是，README 載明 Lichtblick 採「open core licensing model」，暗示部分功能可能存在於未收錄於本 repo 的專有擴充中；MPL 僅涵蓋 repo 之內容[^mpl]。

---

## 7. 內建面板清單

依 `packages/suite-base/src/panels/index.ts`，Lichtblick 內含約 23 個內建面板，全部以 MPL-2.0 開源[^panels]：

| 面板 | 型別識別碼 |
| --- | --- |
| 3D | `"3D"` |
| ROS Diagnostics Detail | `"DiagnosticStatusPanel"` |
| ROS Diagnostic Summary | `"DiagnosticSummary"` |
| Image | `"Image"` |
| Indicator | `"Indicator"` |
| Gauge | `"Gauge"` |
| Teleop | `"Teleop"` |
| Map | `"map"` |
| Parameters | `"Parameters"` |
| Plot | `"Plot"` |
| Pie Chart | `"PieChart"` |
| Publish | `"Publish"` |
| Call Service | `"CallService"` |
| Raw Messages | `"RawMessages"` |
| Raw Messages (Virtual) | `"RawMessagesVirtual"` |
| Log (RosOut) | `"RosOut"` |
| State Transitions | `"StateTransitions"` |
| Table | `"Table"` |
| Topic Graph | `"TopicGraph"` |
| Data Source Info | `"SourceInfo"` |
| Variable Slider | `"GlobalVariableSliderPanel"` |
| User Script Editor | `"NodePlayground"` |
| Playback Performance | `"PlaybackPerformance"` |

相較於原始的開源 Foxglove Studio，Lichtblick **新增**了 Call Service、Raw Messages (Virtual)、Playback Performance、User Script Editor 等面板；沒有證據顯示有面板遭到移除或加鎖[^panels]。Foxglove 現行商業產品中的部分面板（如 Problem Solver、Occupancy Grid 等）則不在 Lichtblick 開源 repo 中[^panels]。

---

## 8. 整體評估

### 8.1 彈性優勢

1. **分層完整**：從使用者設定到原始碼分叉，四個層次各自獨立，可依需求選擇切入點，無須一次改到底。
2. **擴充套件 API 成熟**：面板、訊息轉換器、Topic 別名、相機模型四類擴充涵蓋了絕大多數「自訂視覺化」與「自訂資料詮釋」的需求，且以獨立 `.foxe` 檔散布，部署簡單。
3. **白標明確支援**：`App` / `SharedRoot` / `StudioApp` 的 props 設計，將 AppBar、主題、資料來源、版面儲存都開放為注入點。
4. **授權友善商用**：MPL-2.0 的檔案層級 copyleft 允許專有檔案共存，對商業白標相對友善。
5. **資料來源可擴**：既有 `Player` / `IDataSourceFactory` 抽象與自訂 WebSocket 伺服器指南，使新增協定有清楚範式。
6. **協定相容性改善**：v1.22.0 起同時支援新舊 Foxglove WebSocket 子協定，降低生態整合摩擦。

### 8.2 限制與風險

1. **星數與生態規模有限**：GitHub 約 1.3k stars，相較 Foxglove 商業產品或主流開源工具，第三方擴充生態仍在早期[^gh]。
2. **瀏覽器支援受限**：官方僅支援 Chrome 76+[^gh]。
3. **部分主題客製無專屬文件**：主題系統目前無專門文件頁，需直接閱讀 `packages/theme` 原始碼；自行調校需投入學習成本[^theme]。
4. **open core 的界線**：README 明示 open core，代表部分進階功能可能僅存在於未開源的專有部分，長期需留意功能落差[^mpl]。
5. **Rosbridge 功能受限**：不支援 action 與參數讀寫，若倚賴該協定將受限[^live]。
6. **分叉維護成本**：深度白標若直接修改核心 `suite-base`，將承擔後續與上游同步（rebase／merge）的維護負擔。

### 8.3 適用情境建議

| 需求 | 建議切入層次 |
| --- | --- |
| 只想調整外觀、版面、URDF | 第 1 層（使用者設定） |
| 需要自訂視覺化面板或詮釋自家訊息格式 | 第 2 層（擴充套件 `.foxe`） |
| 需要接入自有的非標準資料協定 | 第 3 層（自訂 WebSocket／`IDataSourceFactory`） |
| 要推出品牌化的自有產品、嵌入既有系統 | 第 4 層（分叉 monorepo + `SharedRoot` 注入） |

---

## 參考文獻

[^gh]: Lichtblick-Suite. (n.d.). *Lichtblick* [GitHub repository]. Retrieved 2026-11-27, from https://github.com/lichtblick-suite/lichtblick
[^license]: Lichtblick-Suite. (n.d.). *LICENSE*. Retrieved 2026-11-27, from https://github.com/lichtblick-suite/lichtblick/blob/develop/LICENSE
[^mpl]: Mozilla. (n.d.). *Mozilla Public License Version 2.0*. Retrieved 2026-11-27, from https://www.mozilla.org/en-US/MPL/2.0/
[^contrib]: Lichtblick-Suite. (n.d.). *CONTRIBUTING.md*. Retrieved 2026-11-27, from https://github.com/lichtblick-suite/lichtblick/blob/develop/CONTRIBUTING.md
[^base]: Lichtblick-Suite. (n.d.). *packages/suite-base/src/index.ts*. Retrieved 2026-11-27, from https://github.com/lichtblick-suite/lichtblick/blob/develop/packages/suite-base/src/index.ts
[^theme]: Lichtblick-Suite. (n.d.). *packages/theme*. Retrieved 2026-11-27, from https://github.com/lichtblick-suite/lichtblick/tree/develop/packages/theme
[^npm]: Lichtblick-Suite. (n.d.). *@lichtblick/suite* [npm package]. Retrieved 2026-11-27, from https://www.npmjs.com/package/@lichtblick/suite
[^flora]: Flora-Suite. (n.d.). *Flora* [GitHub repository]. Retrieved 2026-11-27, from https://github.com/flora-suite/flora
[^ext-intro]: Lichtblick-Suite. (n.d.). *Extensions*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/introduction
[^ext-mod]: Lichtblick-Suite. (n.d.). *Extension module*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/extension-module
[^ext-ctx]: Lichtblick-Suite. (n.d.). *ExtensionContext*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/extension-context
[^pec]: Lichtblick-Suite. (n.d.). *PanelExtensionContext*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/panel-extension-context
[^mc]: Lichtblick-Suite. (n.d.). *Message converters*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/message-converters
[^ta]: Lichtblick-Suite. (n.d.). *Topic aliases*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/topic-aliases
[^cam]: Lichtblick-Suite. (n.d.). *Custom camera models*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/custom-camera-models
[^st]: Lichtblick-Suite. (n.d.). *Settings tree*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/settings-tree
[^sa]: Lichtblick-Suite. (n.d.). *Settings API*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/extensions/extension-api/settings-api
[^settings]: Lichtblick-Suite. (n.d.). *Settings*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/settings
[^layouts]: Lichtblick-Suite. (n.d.). *Layouts*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/visualization/layouts
[^fav]: Lichtblick-Suite. (n.d.). *Favorite layouts*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/visualization/favorite-layouts
[^3d]: Lichtblick-Suite. (n.d.). *3D panel*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/visualization/panels/3d
[^local]: Lichtblick-Suite. (n.d.). *Local data*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/connecting-to-data/local-data
[^live]: Lichtblick-Suite. (n.d.). *Live data*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/docs/connecting-to-data/live-data
[^wsguide]: Lichtblick-Suite. (n.d.). *Create custom WebSocket server*. Retrieved 2026-11-27, from https://lichtblick-suite.github.io/docs/guides/create-custom-websocket-server
[^ds]: Lichtblick-Suite. (n.d.). *packages/suite-base/src/dataSources*. Retrieved 2026-11-27, from https://github.com/lichtblick-suite/lichtblick/tree/develop/packages/suite-base/src/dataSources
[^panels]: Lichtblick-Suite. (n.d.). *packages/suite-base/src/panels/index.ts*. Retrieved 2026-11-27, from https://github.com/Lichtblick-Suite/lichtblick/blob/develop/packages/suite-base/src/panels/index.ts
