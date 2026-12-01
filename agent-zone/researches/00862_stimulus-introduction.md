# Stimulus 介紹：一個「謙遜」的 JavaScript 框架

## 摘要

Stimulus 是由 Basecamp（37signals）團隊開發、以 MIT 授權釋出的開源 JavaScript 框架，自我定位為「為你既有的 HTML 而生的謙遜 JavaScript 框架」（A modest JavaScript framework for the HTML you already have）[^gh]。它不負責渲染 HTML，而是透過 `data-*` 屬性為伺服器端渲染的 HTML 加上行為，並與同屬 Hotwire 體系的 Turbo 搭配使用[^origin][^hotwire]。截至 2026-12-01，GitHub 倉庫累積約 13,101 顆星、446 個 fork，主要語言為 TypeScript，最新正式版本為 2023-08-07 發布的 v3.2.2[^ghapi][^rel322]。

本報告說明其定位、歷史脈絡、核心概念、與主流前端框架的差異，以及安裝與導入方式。

---

## 一、這是什麼

Stimulus 的官方描述為「為你既有的 HTML 而生的謙遜 JavaScript 框架」[^gh]。其核心設計哲學是：**框架不接管整個前端，也不負責渲染 HTML**，而是「為 HTML 加上剛好足夠的行為，讓它發光」[^gh]。

官方文件將 Stimulus 定位為「設計用來增強*靜態*或*伺服器端渲染* HTML」的框架，透過簡單的標註把 JavaScript 物件連接到頁面元素上[^intro]。這與現代主流前端框架（以 JSON 資料驅動畫面渲染）形成對比。

### 基本運作方式

在 HTML 上灑入 controller、target、action 三種屬性[^gh]：

```html
<div data-controller="hello">
  <input data-hello-target="name" type="text">

  <button data-action="click->hello#greet">Greet</button>

  <span data-hello-target="output"></span>
</div>
```

再撰寫對應的 controller[^gh]：

```js
// hello_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = [ "name", "output" ]

  greet() {
    this.outputTarget.textContent =
      `Hello, ${this.nameTarget.value}!`
  }
}
```

Stimulus 會持續觀察頁面，只要屬性出現或消失就自動生效，無論 DOM 更新來自整頁載入、Turbo 換頁或 Ajax 請求皆然[^gh]。

---

## 二、專案基本資料

| 項目 | 內容 |
|---|---|
| 倉庫 | `hotwired/stimulus`[^ghapi] |
| 描述 | A modest JavaScript framework for the HTML you already have[^ghapi] |
| 授權 | MIT License[^ghapi] |
| 主要語言 | TypeScript[^ghapi] |
| GitHub 星數 | 13,101[^ghapi] |
| Fork 數 | 446[^ghapi] |
| 建立時間 | 2016-12-17[^ghapi] |
| 預設分支 | `main`[^ghapi] |
| 最新正式版 | v3.2.2（2023-08-07）[^rel322] |
| npm 套件 | `@hotwired/stimulus`[^npm] |
| 維護者 | David Heinemeier Hansson、Javan Makhmali、Sam Stephenson[^npm] |
| 組織 | Basecamp, LLC[^npm] |

值得注意的是：**最新正式版本 v3.2.2 發布於 2023-08-07**，但倉庫在 2026 年仍有提交活動（例如 2026-11-22 的合併提交）[^rel322][^commits]。這表示專案處於「維護與小幅修正」階段，而非頻繁推出新功能。

---

## 三、歷史與脈絡

### 出身：Basecamp 的內部做法

Stimulus 由 Basecamp（37signals）開發。在 Stimulus 出現之前，Basecamp 使用「零散的 jQuery、少量原生 JavaScript，以及較大型的物件導向子系統」，多半依賴掛在 `data-behavior` 屬性上的明確事件處理；這些做法雖容易新增程式碼，卻缺乏一致性，導致難以重複利用、也讓新進開發者難以學習統一模式[^origin]。Stimulus 即是把這些模式「提煉並統整」成一個小框架，圍繞三個核心概念：controllers、actions、targets[^origin]。

### 與 Turbo 的關係：Hotwire

Hotwire（HTML Over The Wire）是 Basecamp 用來「不寫太多 JavaScript 就打造現代網頁應用」的整體方案，旗下包含三個框架[^hotwire]：

- **Turbo**：處理粗粒度的頁面切換與表單提交，官方稱可涵蓋傳統上約 80% 需要 JavaScript 的互動情境[^hotwire]。
- **Stimulus**：處理 Turbo 無法顧及的細粒度互動（顯示/隱藏元素、複製到剪貼簿、新增待辦項目等），以「HTML 為中心的狀態與接線方式」實現[^origin][^hotwire]。
- **Native**：以 Web 為優先的原生行動 App 框架[^hotwire]。

Stimulus 與 Turbo 是互補而非互斥：Turbo 負責把 HTML 換進換出，Stimulus 的 controller 則自動連接到新 DOM 並管理狀態[^gh]。Turbo 本身為獨立倉庫 `hotwired/turbo`，約 7,407 顆星、MIT 授權[^turbo]。

下圖呈現 Hotwire 體系與 Stimulus 在其中的定位：

```mermaid
graph TD
    HW["Hotwire (HTML Over The Wire)"]
    HW --> T["Turbo<br/>粗粒度：頁面切換 / 表單提交"]
    HW --> S["Stimulus<br/>細粒度：頁面內互動行為"]
    HW --> N["Native<br/>原生行動 App"]
    S --> C["Controllers"]
    C --> A["Actions"]
    C --> TG["Targets"]
    C --> V["Values"]
    C --> O["Outlets"]
    C --> CL["CSS Classes"]
```

### 版本沿革（正式版）

| 版本 | 發布日期 | 備註 |
|---|---|---|
| v0.9.0（首個公開發布） | 2018-01-30 | Initial public release[^rel090] |
| v1.0.0 | 2018-01-30 | 穩定版，新增 linked target 等[^rel100] |
| v2.0.0 | 2020-12-04 | 新增 Values 與 CSS Classes API，target 屬性改為以 identifier 界定範圍[^rel200] |
| v3.0.0 | 2021-09-24 | 單一 `@hotwired/stimulus` 套件、不再支援 IE11[^rel300] |
| v3.1.0 | 2022-07-18 | 新增 `:stop`、`:prevent`、`:self` 等 action option[^rel310] |
| v3.2.0 | 2022-11-28 | 新增 Outlets API[^rel320] |
| v3.2.2 | 2023-08-07 | 最新正式版[^rel322] |

---

## 四、核心概念

Stimulus 的官方入門文件將主要概念歸為 controllers、actions、targets、values 四類[^intro]；官方參考文件另涵蓋 outlets、CSS classes 與 lifecycle callbacks[^controllers][^outlets][^cssclasses][^lifecycle]。以下逐一說明。

### 1. Controllers

Controller 是 Stimulus 應用程式的基本組織單位，是繼承自 `Controller` 基底類別的 JavaScript 類別[^controllers]。每個 controller 隸屬於一個 Stimulus `Application` 實例，並與一個 HTML 元素關聯，可在類別內透過 `this.application`、`this.element`、`this.identifier` 存取對應資訊[^controllers]。

慣例上每個 controller 一個檔案，檔名為 `[identifier]_controller.js`，identifier 對應 HTML 中 `data-controller` 的值；多字詞以 kebab-case 表示，檔名中的底線或連字號會對應到 identifier 的連字號，子資料夾的斜線則轉為兩個連字號[^controllers]。

### 2. Actions

Actions 是 controller 中處理 DOM 事件的方式[^actions]。其描述子（descriptor）格式為 `event->controller#method`，例如 `click->gallery#next`[^actions]。Stimulus 亦支援省略事件名稱的簡寫（如 button 的 `click`），以及鍵盤事件過濾器（如 `.esc`）、全域事件（`@window`、`@document`）與多種 action option（`:capture`、`:once`、`:passive`、`:!passive`、`:stop`、`:prevent`、`:self`）[^actions]。Actions 可帶參數，格式為 `data-[identifier]-[param-name]-param`，並自動型別轉換[^actions]。

### 3. Targets

Targets 讓 controller 以名稱參照範圍內的重要元素，標記為 `data-search-target="results"` 之類的屬性，並在 controller 以 `static targets = [...]` 宣告[^targets]。每個 target 會產生三種屬性：單數 `this.[name]Target`、複數 `this.[name]Targets`、存在性 `this.has[Name]Target`[^targets]。Target 亦支援 connected/disconnected 回呼，於目標元素新增或移除時觸發[^targets]。

### 4. Values

Values 讓 controller 把 HTML data 屬性當成型別化的值來讀寫，例如 `data-loader-url-value="/messages"` 搭配 `static values = { url: String }`，即可透過 `this.urlValue` 存取[^values]。支援型別為 `Array`、`Boolean`、`Number`、`Object`、`String`[^values]。每個 value 產生 getter、setter 與存在性屬性，並可定義 `[name]ValueChanged` 變更回呼，接收新值與前一個值[^values]。

### 5. Outlets

Outlets 讓 controller 以 CSS 選擇器參照*其他* controller 的實例與其元素，用於跨 controller 溝通，是「在 controller 元素上派送自訂事件」之外的替代方案[^outlets]。與 target 的差異在於：target 是 controller 自身範圍內的特定元素，而 outlet 可位於頁面任意位置[^outlets]。Outlets 於 v3.2.0 引入[^rel320]。

### 6. CSS Classes

CSS Classes 讓 controller 以邏輯名稱參照 CSS class，而非在 JavaScript 中硬編碼字串，透過 `static classes` 陣列宣告並以 `data-[identifier]-[logical-name]-class` 對應[^cssclasses]。

### 7. Lifecycle Callbacks

生命週期回呼讓 controller 回應連接與斷開：`initialize()`、`connect()`、`disconnect()`，以及 target 的 `[name]TargetConnected()`、`[name]TargetDisconnected()`[^lifecycle]。Stimulus 使用 DOM 的 `MutationObserver` API 非同步觀察頁面變化，因此回呼會在下一個 microtask 觸發，但順序保持一致[^lifecycle]。

下圖呈現這些概念在一個 controller 中的關係：

```mermaid
graph LR
    HTML["HTML 元素<br/>(data-* 標註)"]
    HTML -->|data-controller| CTRL["Controller 類別"]
    CTRL -->|static targets| TGT["Targets<br/>範圍內元素"]
    CTRL -->|static values| VAL["Values<br/>型別化 data 屬性"]
    CTRL -->|static classes| CLS["CSS Classes<br/>邏輯名稱"]
    CTRL -->|static outlets| OUT["Outlets<br/>其他 controller"]
    HTML -->|data-action| ACT["Actions<br/>事件 -> 方法"]
    ACT --> CTRL
```

---

## 五、與主流框架的差異

官方文件指出 Stimulus 與主流框架的差異在於「狀態存放位置」：多數框架把狀態維持在 JavaScript 物件中，再據此渲染 HTML；Stimulus 則相反——**狀態存放在 HTML 中**，因此 controller 可在頁面切換間被丟棄，並在快取的 HTML 再次出現時重新初始化[^origin]。

此外，Stimulus「不太理會建立 HTML」，而是附著在既有的 HTML 文件上；HTML 在大多數情況下由伺服器渲染[^origin]。框架著重於*操作*既有元素（隱藏、動畫、重排、改變內容），而非*建立*元素[^origin]。DHH 在原文中也明言，若開發者滿意 React + Redux 等技術的複雜度，Stimulus 搭配 Turbo 未必吸引人；但若覺得工作內容不值得如此繁複的複雜度，則可能在此找到出路[^origin]。

值得注意的是，這套做法並非全有全無：Stimulus 與 Turbo 可與較重量級方案並存，把不需要「大機器」的 80% 部分交給它們，需要高保真度之處再動用較重的工具（例如 Basecamp 的行事曆採客戶端渲染、文字編輯器使用 Trix）[^origin]。

---

## 六、安裝與導入

Stimulus 可用於任何資產打包系統，也支援完全不需要建置步驟的方式（直接在頁面放 `<script>` 標籤）[^gh]。官方安裝文件列出數種途徑[^install]：

- **npm 套件**：把 `@hotwired/stimulus` 加入 JavaScript bundle，或在 `<script type="module">` 中匯入 `stimulus.js`[^install]。
- **Stimulus for Rails**：搭配 import map 時會自動從 `app/javascript/controllers` 載入所有 controller 檔案[^install]。
- **Webpack Helpers**：使用 `@hotwired/stimulus-webpack-helpers` 套件取得自動載入行為[^install]。
- **其他建置系統**：需以 `application.register(...)` 手動載入與註冊每個 controller[^install]。

官方亦說明數項設定能力：可覆寫 `data-controller`、`data-action`、`data-target` 等核心屬性預設值以避免與其他函式庫衝突；所有 Stimulus 呼叫應用程式碼之處都包在 `try ... catch` 中，可透過 `Application#handleError` 自訂錯誤處理；也可開啟 debug 模式（`Stimulus.debug = true`）[^install]。瀏覽器支援方面，Stimulus 3+ 支援所有 evergreen 瀏覽器，但不支援 Internet Explorer 11（IE11 需改用 Stimulus 2 搭配 polyfill）[^install]。

---

## 七、觀察與評估

- **成熟度**：專案自 2016 年建立、2018 年發布 1.0，具備長期維護紀錄與清楚的版本沿革[^ghapi][^rel100]。13,101 顆星與 Basecamp/37signals 的背書，代表社群信任度與實際採用基礎[^ghapi][^origin]。
- **維護節奏**：最新正式版停在 2023-08-07 的 v3.2.2，但 2026 年仍有提交活動，顯示專案以維護為主、功能新增趨緩[^rel322][^commits]。導入時應將此視為「穩定但演進緩慢」的訊號。
- **適用場景**：最適合伺服器端渲染（如 Rails、Django、Laravel 等）且只需「局部互動」的應用；若專案本質是重客戶端邏輯的 SPA，官方本身也承認 Stimulus + Turbo 未必是首選[^origin]。
- **來源反思**：本報告以官方一手來源（GitHub 倉庫、官方文件、npm registry、GitHub API）為主。官方文件與 DHH 撰寫的〈The Origin of Stimulus〉帶有明顯的立場與推廣語氣（例如對主流框架複雜度的評論），閱讀時應意識到其為「開發者自述的設計理念」，而非中立比較[^origin]。

---

## 參考資料

[^gh]: hotwired. (n.d.). *GitHub - hotwired/stimulus: A modest JavaScript framework for the HTML you already have*. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus

[^ghapi]: GitHub. (n.d.). *REST API: repository metadata for hotwired/stimulus* [Data file]. Retrieved 2026-12-01, from https://api.github.com/repos/hotwired/stimulus

[^npm]: npm, Inc. (n.d.). *@hotwired/stimulus* [Computer software]. Retrieved 2026-12-01, from https://registry.npmjs.org/@hotwired/stimulus

[^rel322]: hotwired. (2023, August 7). *v3.2.2* [Software release]. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/releases/tag/v3.2.2

[^rel090]: hotwired. (2018, January 30). *v0.9.0* [Software release]. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/releases/tag/v0.9.0

[^rel100]: hotwired. (2018, January 30). *v1.0.0* [Software release]. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/releases/tag/v1.0.0

[^rel200]: hotwired. (2020, December 4). *v2.0.0* [Software release]. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/releases/tag/v2.0.0

[^rel300]: hotwired. (2021, September 24). *v3.0.0* [Software release]. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/releases/tag/v3.0.0

[^rel310]: hotwired. (2022, July 18). *v3.1.0* [Software release]. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/releases/tag/v3.1.0

[^rel320]: hotwired. (2022, November 28). *v3.2.0* [Software release]. GitHub. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/releases/tag/v3.2.0

[^commits]: hotwired. (2026, November 22). *Commit history* [Repository commit list]. GitHub. Retrieved 2026-12-01, from https://api.github.com/repos/hotwired/stimulus/commits

[^origin]: Hansson, D. H. (n.d.). The origin of Stimulus. In *Stimulus Handbook*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/handbook/origin

[^intro]: hotwired. (n.d.). Introduction. In *Stimulus Handbook*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/handbook/introduction

[^install]: hotwired. (n.d.). Installing Stimulus in your application. In *Stimulus Handbook*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/handbook/installing

[^controllers]: hotwired. (n.d.). Controllers. In *Stimulus Reference*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/reference/controllers

[^actions]: hotwired. (n.d.). Actions. In *Stimulus Reference*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/reference/actions

[^targets]: hotwired. (n.d.). Targets. In *Stimulus Reference*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/reference/targets

[^values]: hotwired. (n.d.). Values. In *Stimulus Reference*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/reference/values

[^outlets]: hotwired. (n.d.). Outlets. In *Stimulus Reference*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/reference/outlets

[^cssclasses]: hotwired. (n.d.). CSS classes. In *Stimulus Reference*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/reference/css-classes

[^lifecycle]: hotwired. (n.d.). Lifecycle callbacks. In *Stimulus Reference*. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/reference/lifecycle-callbacks

[^hotwire]: 37signals. (n.d.). *HTML Over The Wire*. Hotwire. Retrieved 2026-12-01, from https://hotwired.dev/

[^turbo]: GitHub. (n.d.). *REST API: repository metadata for hotwired/turbo* [Data file]. Retrieved 2026-12-01, from https://api.github.com/repos/hotwired/turbo
