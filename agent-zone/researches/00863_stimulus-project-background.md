# Stimulus 專案背景調查

## 摘要

Stimulus 是一套「溫和 (modest)」的 JavaScript 前端框架，由美國芝加哥的軟體公司 37signals (前身為 Basecamp) 開發與維護[^readme]。它的設計哲學與 React、Vue、Angular 等主流框架相反：不負責渲染 HTML，而是「附加」既有的伺服器端渲染 HTML 之上，用少量 JavaScript 行為讓頁面「閃亮」起來[^origin]。Stimulus 是 Hotwire 工具組的一員，與 Turbo、Hotwire Native 搭配使用，主要服務 37signals 自家的 Basecamp 與 HEY 等產品[^hotwire]。本報告說明其歷史、所屬公司、團隊、社群規模、資金背景與技術定位。

> 註：本報告所有數據以檢索當日 (2026-12-01) 之公開資訊為準。軟體專案的星數、下載量與版本會持續變動。

---

## 一、專案定位

Stimulus 官方標語為「A modest JavaScript framework for the HTML you already have.」(一套為你既有 HTML 而生的溫和 JavaScript 框架)[^site]。它的核心只有三個概念：

- **Controllers (控制器)**：以 `data-controller` 屬性把行為綁定到一段 HTML。
- **Actions (動作)**：以 `data-action` 屬性描述事件與方法的對應。
- **Targets (目標)**：以 `data-*-target` 屬性指向控制器需要操作的 DOM 元素[^origin]。

它不建立 HTML，而是監看 DOM 變化，當屬性出現或消失時自動啟用或停用對應行為；無論 DOM 變更來自整頁載入、Turbo 換頁或 Ajax 請求皆然[^readme]。

Stimulus 官方網站目前顯示的版本為 **3.2.2**，發佈於 2023-08-07[^site]。

---

## 二、歷史與起源

### 2.1 誕生背景

Stimulus 誕生自 37signals (當時名為 Basecamp) 的內部需求。Basecamp 的產品採用「雄偉單體 (majestic monolith)」架構：以 Ruby on Rails 撰寫單一組控制器、視圖與模型，同時支撐多個平台 (含原生行動 App)。他們想在不改寫為單頁應用 (SPA) 的前提下，取得「更快速、更流暢」的介面體驗[^origin]。

在 Stimulus 出現之前，Basecamp 使用「各式各樣混雜的風格與模式」：一部分 jQuery、一部分原生 JavaScript，以及一些較大型的物件導向子系統，多半掛在 `data-behavior` 屬性上。這種做法雖易於新增，卻難以重用，也難以讓新進開發者學習一致的模式[^origin]。

為此 37signals 提出「雙拳 (two-punch)」方案：**Turbo** 負責大尺度的頁面切換與表單送出，**Stimulus** 負責單一頁面內的細緻互動[^origin]。

### 2.2 時間線

| 事件 | 日期 |
|------|------|
| GitHub 儲存庫建立 (原始位置為 `stimulusjs/stimulus`) | 2016-12-17[^api] |
| 首個公開發行版 v0.1.0 | 2017-03[^origin] |
| 首個穩定版 v1.0.0 | 2018-01-30[^releases] |
| v2.0.0 | 2020-12-04[^releases] |
| v3.0.0 | 2021-09-24[^releases] |
| 最新版本 v3.2.2 | 2023-08-07[^site] |

儲存庫後來從 `stimulusjs/stimulus` 遷移至 `hotwired` 組織底下，成為 Hotwire 品牌傘的一部分[^api]。

### 2.3 技術定位的差異

Stimulus 與主流框架最顯著的差異在於「狀態 (state)」的處理方式：多數框架把狀態存在 JavaScript 物件中，再據以渲染 HTML；Stimulus 恰好相反，**狀態儲存在 HTML 本身**，因此控制器可以在換頁時被丟棄，等快取的 HTML 再次出現時又依原樣重新初始化[^origin]。

DHH 在起源文章中直言，Stimulus 與 Turbo 特別適合「不想承受 React + Redux 之類複雜度」的團隊，是一種「讓小團隊能與大團隊在精緻度與觸及範圍上競爭」的工具組[^origin]。

---

## 三、所屬公司與組織

### 3.1 37signals 公司簡介

Stimulus 並非獨立公司，而是由 **37signals** 這家美國網路軟體公司擁有並維護的開放原始碼專案[^readme]。

| 項目 | 內容 |
|------|------|
| 公司名稱 | 37signals LLC (前身 Basecamp, LLC) |
| 成立 | 1999 年[^wiki] |
| 創辦人 | Jason Fried、Carlos Segura、Ernest Kim[^wiki] |
| 總部 | 美國伊利諾州芝加哥[^wiki] |
| 主要人物 | Jason Fried (執行長)、David Heinemeier Hansson (技術長 / 合夥人)[^wiki] |
| 員工人數 | 約 34 人 (2021 年)[^wiki] |
| 主要產品 | Basecamp、HEY、Fizzy、ONCE 系列、Ruby on Rails (開源)[^wiki] |

公司名稱沿革：1999 年成立時名為 37signals；2014 年 2 月更名為 Basecamp，專注單一旗艦產品；2022 年 5 月因同時經營 Basecamp 與 HEY，改回原名 37signals[^wiki]。公司名稱「37signals」源自天文學家 Paul Horowitz 所辨識、可能來自外星智慧的 37 個無線電訊號[^wiki]。

### 3.2 與 Ruby on Rails 的關係

37signals 與開放原始碼的淵源甚深：Ruby on Rails 最初正是 DHH 為 Basecamp 開發、於 2004 年開源釋出[^wiki]。Stimulus 可視為同一模式的延續，從真實產品工作中萃取而成，再以 MIT 授權釋出[^readme]。

---

## 四、Hotwire 生態系

**Hotwire** (HTML Over The Wire) 是 37signals 於 2020 年前後推出的工具組品牌，主張「傳送 HTML 而非 JSON」來建構現代網頁應用[^hotwire]。其組成如下：

```mermaid
graph TD
    H["Hotwire<br/>(HTML Over The Wire)"]
    H --> T["Turbo<br/>頁面切換、表單送出、<br/>WebSocket 局部更新"]
    H --> S["Stimulus<br/>單頁內的細緻互動"]
    H --> N["Hotwire Native<br/>以 web view 打造原生行動 App"]
    T -. "約 80% 互動" .-> S
```

Turbo 處理約 80% 傳統上需要 JavaScript 的互動，其餘需要客製程式碼的部分則由 Stimulus 補上，兩者搭配提供完整方案[^hotwire][^readme]。

---

## 五、團隊與維護者

Stimulus 由 37signals 內部工程團隊與社群共同維護。主要人物如下：

| 人物 | 角色 | GitHub | 備註 |
|------|------|--------|------|
| Sam Stephenson | 主要開發者 / 貢獻最多者 | `sstephenson` | 累計 446 次提交，亦為 Turbo、Trix 作者[^contrib] |
| David Heinemeier Hansson (DHH) | 專案倡議者、發行管理者 | `dhh` | 撰寫〈The Origin of Stimulus〉；GitHub 上所有發行版皆由其署名發佈[^releases] |
| Javan Makhmali | 核心維護者 | `javan` | 長期 37signals 開發者[^readme] |
| Sean Doyle | 活躍維護者 | `seanpdoyle` | 參與 outlets API、value 變更回呼等[^releases] |
| Marco Roth | 活躍維護者 | `marcoroth` | 參與 outlets API、TypeScript 型別等[^releases] |
| lb- | 活躍維護者 | `lb-` | 參與 afterLoad、action 選項等[^releases] |

GitHub API 顯示貢獻次數最高者為 `sstephenson` (446 次)[^contrib]。各版本的發行 (release) 均由 `dhh` 署名發佈，顯示其負責發行流程[^releases]。

---

## 六、社群規模與活躍度

以下數據檢索自 GitHub API 與 npm registry，時間為 2026-12-01：

| 指標 | 數值 |
|------|------|
| GitHub 星數 (stars) | 13,101[^api] |
| 追蹤者 (watchers / subscribers) | 187[^api] |
| 分支 (forks) | 446[^api] |
| 開啟中的議題 (open issues) | 55[^api] |
| 主要語言 | TypeScript[^api] |
| npm 套件 `@hotwired/stimulus` 月下載量 | 6,127,577 (2026-11)[^npm] |
| 儲存庫建立日 | 2016-12-17[^api] |

星數超過 13,000，屬高知名度專案；npm 月下載量逾 600 萬次，顯示其在實務專案中被廣泛採用[^api][^npm]。社群設有官方討論區 **Hotwire Discourse** (discuss.hotwired.dev)，作為提問與交流的場所[^site]。

---

## 七、授權條款

Stimulus 採用 **MIT 授權條款**，著作權標示為「Copyright © 2021 Basecamp, LLC.」[^license]。GitHub API 亦回報其 SPDX 授權識別碼為 `MIT`[^api]。MIT 為寬鬆授權，允許自由使用、修改、再散布與商業應用[^license]。

---

## 八、資金與商業支持

### 8.1 37signals 的資金模式

37signals 是著名的**自力更生 (bootstrapped) 且長期獲利**的私人公司，並未接受傳統創投 (VC) 資金。共同創辦人 Jason Fried 與 DHH 長期公開反對「追求成長不計代價」的創投模式，並透過《Rework》、《It Doesn't Have to Be Crazy at Work》等著作闡述其理念[^wiki]。

### 8.2 唯一已知的外部投資

37signals 唯一已知的外部投資發生在 **2006 年 7 月**：亞馬遜創辦人 **Jeff Bezos** 透過其個人投資公司 **Bezos Expeditions** 取得少數股權[^wiki]。根據當時報導，投資金額從未公開，37signals 表示他們「對現金或人脈不感興趣，只想要接近 Jeff 的機會」[^wiki]。這筆投資屬策略性個人投資，並非機構型創投。

### 8.3 Stimulus 本身的資金

Stimulus 本身**沒有獨立的資金或募資**。它是 37signals 產品開發過程的副產品，由內部工程團隊維護，並用以驅動自家產品 (Basecamp、HEY)，商業模式與 Ruby on Rails 相同：從真實產品工作中萃取、以 MIT 授權開源[^readme]。此即 37signals 慣行的「以產品養框架、再回饋社群」路線。

---

## 九、綜合評析

- **定位獨特**：Stimulus 刻意與 SPA 主流框架區隔，主打「伺服器端渲染 + 少量 JS」的漸進增強路線，對 Rails 生態系尤其契合[^origin]。
- **背靠穩定母體**：母體 37signals 為獲利穩健的私人公司，未受創投壓力影響，專案維護的持續性相對有保障[^wiki]。
- **社群規模大**：逾 13,000 星、月下載逾 600 萬次，屬成熟且被廣泛採用的專案[^api][^npm]。
- **發展節奏趨緩**：最新正式版 3.2.2 發佈於 2023 年，此後未見新的正式版本，使用者在採用時宜留意版本更新的活躍度[^site]。
- **來源偏誤提醒**：關於公司歷史與起源的敘述，多來自 37signals 自家文件 (起源文章、官網)，屬第一方資料，可能帶有行銷與理念宣傳色彩；公司層面的第三方資訊 (如 Wikipedia、TechCrunch) 可作為交叉印證，惟其細節仍以官方公告為準[^origin][^wiki]。

---

## 參考文獻

[^readme]: hotwired. (n.d.). Stimulus README. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/blob/main/README.md
[^site]: 37signals. (2026). Stimulus: A modest JavaScript framework for the HTML you already have. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/
[^origin]: Hansson, D. H. (n.d.). The Origin of Stimulus. Retrieved 2026-12-01, from https://stimulus.hotwired.dev/handbook/origin
[^hotwire]: 37signals. (2026). HTML Over The Wire | Hotwire. Retrieved 2026-12-01, from https://hotwired.dev/
[^api]: GitHub. (2026). hotwired/stimulus repository metadata [Data set]. Retrieved 2026-12-01, from https://api.github.com/repos/hotwired/stimulus
[^contrib]: GitHub. (2026). hotwired/stimulus contributors [Data set]. Retrieved 2026-12-01, from https://api.github.com/repos/hotwired/stimulus/contributors
[^releases]: GitHub. (2026). Releases of hotwired/stimulus [Data set]. Retrieved 2026-12-01, from https://api.github.com/repos/hotwired/stimulus/releases
[^npm]: npm, Inc. (2026). @hotwired/stimulus download counts [Data set]. Retrieved 2026-12-01, from https://api.npmjs.org/downloads/point/last-month/@hotwired/stimulus
[^license]: Basecamp, LLC. (2021). MIT License. Retrieved 2026-12-01, from https://github.com/hotwired/stimulus/blob/main/LICENSE.md
[^wiki]: Wikipedia. (2026). 37signals. Retrieved 2026-12-01, from https://en.wikipedia.org/wiki/37signals
