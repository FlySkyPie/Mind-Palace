# behavior3js 的後繼者與替代方案調查

## 摘要

`behavior3/behavior3js` 是 JavaScript 生態中知名的行為樹 (Behavior Tree, BT) 函式庫，最後一次實質程式碼提交在 2018 年，官方從未宣布任何後繼專案，原作者也已轉向其他領域。本報告確認：**沒有官方指定的後繼者**；但社群中存在數個活躍維護的 JS/TS 行為樹函式庫可作為替代，其中以 `mistreevous` 與 `behavior3-ts` 最貼近 originally 的使用情境，跨引擎生態則有 `behaviac`、`beehave`、`limboai` 等高度活躍的方案。本報告以 zh_TW 撰寫，所有事實均附註腳與 APA 格式參考來源。

---

## 1. behavior3js 是什麼

`behavior3js` 是 Behavior3 函式庫的官方 JavaScript 實作，用於在遊戲與應用中建立智慧代理人。它基於 Marzinotto 等人 (2014) 提出的行為樹形式化定義，特色包含：[^b3js]

- 以 JSON 格式載入與儲存行為樹，便於搭配視覺化編輯器
- 針對「單一樹實例控制多個代理人」進行最佳化
- 內建 composite、decorator、action 節點，並支援自訂節點
- 以 MIT 授權釋出，可透過 `npm install behavior3js` 安裝
- 使用 Gulp 與 Babel 等較舊的工具鏈

---

## 2. 目前維護狀態

`behavior3js` 已實質停止維護，但官方並未正式封存或標記為棄用。

```mermaid
timeline
    title behavior3js 生命週期
    2014 : Marzinotto 等發表 BT 形式化定義
    2017-06 : npm 套件最後一次發佈 (v0.2.2)
    2018-10 : 最後一次程式碼提交 (README 更新)
    2021-12 : 倉庫最後一次推送 (合併一則舊 PR)
    2023-04 : Issue #39「是否仍在維護？」開啟
    2026 : 至今無維護者回應
```

| 指標 | 數值 |
|---|---|
| GitHub 星星數 | 約 430 [^b3js] |
| 最後一次程式碼提交 | 2018-10-21（僅更新 README）[^b3js] |
| 倉庫最後推送 | 2021-12（合併舊 PR）[^b3js] |
| npm 最新版本 | 0.2.2（2017-06-27 發佈）[^npm-b3] |
| 授權 | MIT [^b3js] |
| 是否封存 | 否 [^b3js] |

早在 2023 年 4 月，社群即於 Issue #39 以「Is it still maintained?」詢問維護狀態，但迄今未獲維護者回應；2024 年亦有使用者詢問棄用套件是否更新，同樣無回應。[^issue39] 此外，官網 `behavior3.com` 網域已過期、線上編輯器 `editor.behavior3.com` 亦已失效。[^luka]

---

## 3. 是否存在官方後繼者

**結論：沒有。** `behavior3` 組織在 GitHub 上僅有四個倉庫（`behavior3js`、`behavior3py`、`behavior3editor`、`behavior3.com`），全部在 2018 至 2022 年間停更，組織本身並未發布任何後繼專案、棄用聲明或推薦替代品。[^luka]

原作者 Renato de Pontes Pereira（GitHub 帳號 `renatopp`）近年已將重心轉向 Go 語言與 CLI 工具開發，其多數新專案為 Go 撰寫的命令列工具與玩具程式語言。[^renatopp] 他最新的遊戲專案以「幾何式機器人」取代行為樹作法，顯示行為樹對其而言已屬歷史專案；其個人簡介頁面亦未提及任何 `behavior3js` 的後繼者。[^renatopp]

`behavior3js` 目前有約 114 個 fork，但沒有任一個被社群公認為「官方接班」的維護版本。[^luka]

---

## 4. 活躍的 JS/TS 替代方案

雖然沒有官方後繼者，JavaScript/TypeScript 生態中仍有數個活躍維護的行為樹函式庫。以下依活躍度與貼近度排序。

| 函式庫 | 星星數 | 語言 | 最後更新 | 授權 | npm 套件 |
|---|---|---|---|---|---|
| `behavior3js`（對照基準） | 約 430 | JS | 2018/2021 | MIT | `behavior3js` |
| `mistreevous` | 約 149 | TS | 2026-12-05 | MIT | `mistreevous` |
| `Calamari/BehaviorTree.js` | 約 339 | JS | 2026-03-09 | MIT | `behaviortree` |
| `Sutra.js` | 約 189 | JS/TS | 2025-08-12 | AGPL | `@yantra-core/sutra` |
| `behavior3-ts` | 約 61 | TS | 2026-11-12 | MIT | `behavior3` |
| `modular-behavior-tree` | 約 22 | JS | 2026-10-18 | MIT | `modular-behavior-tree` |

[^compare]

### 4.1 mistreevous（最推薦的活躍選擇）

`mistreevous` 是一套輕量、以 TypeScript 為基礎的行為樹函式庫，支援 Node.js 與瀏覽器，可用 JSON 或自訂的極簡 DSL（MDSL）定義行為樹。[^mist-readme]

- 最後推送為 **2026-12-05**，是本清單中維護最活躍者[^mist]
- npm 套件為 `mistreevous`，最新版本 4.3.1（2025-07-24 發佈）[^npm-mist]
- 支援序列、選擇、平行、競賽、機率加權等複合節點；重複、重試、翻轉等裝飾節點；以及條件、非同步 action、等待等葉節點[^mist-readme]
- 內建守衛（guard）、生命週期回呼、命名子樹與可注入亂數種子，並提供瀏覽器視覺化工具[^mist-readme]
- 專案本身並未宣稱是 `behavior3js` 的替代品，但功能定位相同，且具備原專案缺乏的 TypeScript 型別支援[^mist-readme]

MDSL 範例：

```
root {
    sequence {
        action [Walk]
        action [Fall]
        action [Laugh]
    }
}
```

### 4.2 Calamari/BehaviorTree.js

JavaScript 行為樹實作，星星數高於 `mistreevous`（約 339），npm 套件為 `behaviortree`。支援序列、選擇、任務、裝飾節點、JSON 匯入與除錯用的 Introspector。[^calamari] 其最後推送為 2026-03-09，最新發佈版本為 `3.0.0-beta.2`（同於 2026-03-09 發佈）；`latest` 標籤仍指向較舊的 `3.0.0-beta.1`。[^npm-bt] 社群評估其實質程式碼變更多集中於 2021 年以前，後續多為相依套件更新，屬於「低度維護／陳舊」狀態。[^compare]

### 4.3 Sutra.js

由 `yantra-core` 維護的行為樹函式庫，約 189 顆星，採事件驅動架構，提供 `if/then/else` 風格 API 與人類可讀的匯出格式，屬 Mantra.js 遊戲框架生態系。[^compare] 最後推送為 2025-08-12，以 AGPL 授權釋出。[^compare] 因採 AGPL，商用專案採用前須留意授權相容性。

### 4.4 behavior3-ts

名稱最接近 `behavior3js`，但其官方文件與 README **並未聲稱**是 `behavior3js` 的重寫或後繼者，README 中提到的版本差異指的是該專案自身的 1.x→2.x→3.0 演進。[^b3ts] 它是原創專案（非 fork），以 TypeScript 撰寫，npm 套件為 `behavior3`，採 MIT 授權。[^b3ts]

- 最後推送為 **2026-11-12**，160 次提交，開發活躍[^b3ts]
- 架構概念包含共享樹定義搭配每個單位各自的實例與黑板、逐幀由根節點 `tick()` 執行、四態節點（success/failure/running/error）[^b3ts]
- 提供類似 Unreal Engine 的 Observer Abort 搶佔機制、透過 `Scope` 節點實作的分層（scoped）黑板，以及 VS Code 編輯器外掛[^b3ts]

### 4.5 其他

`modular-behavior-tree`（約 22 顆星）最後推送為 2026-10-18，仍在維護，支援由 XML 載入、自訂節點與非同步 await。[^compare] `fluent-behavior-tree`（約 73 顆星）與 `ts-behavior-tree`（約 14 顆星）則已停更。[^compare]

---

## 5. 跨引擎生態的活躍方案（供情境對照）

若使用情境不限於純 JS，其他引擎生態存在高度活躍的行為樹方案。以下為與 JS 生態對照的參考。

```mermaid
graph LR
    BT[行為樹生態] --> JS[JavaScript / TypeScript]
    BT --> U[Unity / C# - C++]
    BT --> G[Godot]
    JS --> mistreevous
    JS --> calamari[Calamari/BehaviorTree.js]
    JS --> b3ts[behavior3-ts]
    JS --> sutra[Sutra.js]
    U --> behaviac[Tencent/behaviac]
    G --> beehave[bitbrain/beehave]
    G --> limboai[limbonaut/limboai]
```

| 方案 | 平台 | 星星數 | 最後推送 |
|---|---|---|---|
| `behaviac`（騰訊） | Unity/C#/C++ | 約 3,054 | 2023-07-07 |
| `beehave` | Godot | 約 3,349 | 2026-09-20 |
| `limboai` | Godot | 約 3,195 | 2026-12-14 |

[^cross]

此外，`xcoding1024/behavior3editor`（約 268 顆星，最後推送 2026-08-20）是社群接手維護的行為樹編輯器，可輸出與舊版相容的 JSON，讓使用者能延續原有視覺化編輯流程。[^cross]

---

## 6. 結論與建議

1. **沒有官方後繼者。** `behavior3` 組織與原作者 `renatopp` 均未宣布任何接班專案；`behavior3js` 亦未被正式封存，屬事實上的停止維護。[^luka][^renatopp]
2. **`behavior3js` 仍可運作。** 因其 MIT 授權且功能單純，若既有專案運作正常，可選擇沿用或自行 fork 維護；但它使用過時的 Gulp/Babel 工具鏈，缺乏型別與現代 JS 支援。[^b3js][^issue39]
3. **若需活躍維護的 JS/TS 替代方案：**
   - 追求維護最活躍、型別完整與現代 DSL：**`mistreevous`**。
   - 追求較高社群基礎與成熟除錯工具：**`Calamari/BehaviorTree.js`**（留意其 TypeScript 重寫仍未定案）。
   - 需要貼近原 `behavior3` 概念、含 Visual Studio Code 編輯器：**`behavior3-ts`**。
   - 遊戲框架整合且可接受 AGPL：**`Sutra.js`**。
4. **視覺化編輯需求**可考慮社群維護的 `behavior3editor`，或改用上述各方案自帶的編輯器／除錯工具。[^cross]

---

## 參考文獻

[^b3js]: behavior3. (n.d.). behavior3js: Behavior3 client library for Javascript. Retrieved 2026-12-11, from https://github.com/behavior3/behavior3js

[^issue39]: M-Rahul1. (2024, February 22). Is it still maintained? [Issue comment]. In behavior3js [GitHub Issues]. Retrieved 2026-12-11, from https://github.com/behavior3/behavior3js/issues/39

[^npm-b3]: npm. (n.d.). behavior3js. Retrieved 2026-12-11, from https://registry.npmjs.org/behavior3js

[^mist]: nikkorn. (n.d.). mistreevous. Retrieved 2026-12-11, from https://github.com/nikkorn/mistreevous

[^mist-readme]: nikkorn. (n.d.). mistreevous [README]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/nikkorn/mistreevous/master/README.md

[^npm-mist]: npm. (n.d.). mistreevous. Retrieved 2026-12-11, from https://registry.npmjs.org/mistreevous

[^calamari]: Calamari. (n.d.). BehaviorTree.js. Retrieved 2026-12-11, from https://github.com/Calamari/BehaviorTree.js

[^npm-bt]: npm. (n.d.). behaviortree. Retrieved 2026-12-11, from https://registry.npmjs.org/behaviortree

[^b3ts]: codetypess. (n.d.). behavior3-ts: behavior tree for ts/js. Retrieved 2026-12-11, from https://github.com/codetypess/behavior3-ts

[^compare]: The following sources were consulted for star counts, last-update dates and maintenance assessment: yantra-core. (n.d.). Sutra.js. Retrieved 2026-12-11, from https://github.com/yantra-core/Sutra.js; cryptiklemur. (n.d.). fluent-behavior-tree. Retrieved 2026-12-11, from https://github.com/cryptiklemur/fluent-behavior-tree; telcy. (n.d.). modular-behavior-tree. Retrieved 2026-12-11, from https://github.com/telcy/modular-behavior-tree; robinxb. (n.d.). ts-behavior-tree. Retrieved 2026-12-11, from https://github.com/robinxb/ts-behavior-tree

[^cross]: Tencent. (n.d.). behaviac. Retrieved 2026-12-11, from https://github.com/Tencent/behaviac; bitbrain. (n.d.). beehave. Retrieved 2026-12-11, from https://github.com/bitbrain/beehave; limbonaut. (n.d.). limboai. Retrieved 2026-12-11, from https://github.com/limbonaut/limboai; xcoding1024. (n.d.). behavior3editor. Retrieved 2026-12-11, from https://github.com/xcoding1024/behavior3editor

[^renatopp]: renatopp. (n.d.). renatopp [GitHub profile]. Retrieved 2026-12-11, from https://github.com/renatopp?tab=repositories

[^luka]: For the cross-check of the behavior3 organization repositories, the community issue discussion, and the assessment that no official successor exists, this report reflects searches conducted on 2026-12-11 over the following sources: https://github.com/behavior3 (organization repositories); https://github.com/behavior3/behavior3js/issues (issue tracker); https://github.com/topics/behavior-tree (topic listing). Specific facts (repository last-update dates, star counts) were verified via the GitHub REST API at https://api.github.com/repos/behavior3/behavior3js and https://api.github.com/orgs/behavior3/repos on 2026-12-11.
