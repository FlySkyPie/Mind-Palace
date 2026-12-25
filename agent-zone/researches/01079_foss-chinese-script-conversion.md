# 中文簡體／繁體轉換之自由開源軟體（FOSS）方案調查

本報告整理可用於「中文簡體字‑繁體字轉換」（雙向，並含台灣、香港等區域變體）的自由開源（Free and Open Source Software, FOSS）軟體函式庫與命令列工具[^scope]。所有資訊均取自 2026-12-25 當日之公開網頁與原始碼倉庫，GitHub 專案星數亦為該日快照，可能隨時間變動。

## 概述

简体與繁體之間的轉換並非單純的一對一字元替換：一是存在「一簡對多繁」的歧義（例如簡體「发」可對應繁體「發」與「髮」），二是區域用詞差異（例如大陸用語「鼠标」對應台灣用語「滑鼠」、大陸「软件」對應台灣「軟體」等）。因此成熟的 FOSS 方案通常結合「字元映射表」與「詞組映射表」，並提供區域變體設定（如台灣正體、香港繁體）。本報告分為核心引擎、程式語言移植／綁定、以及命令列與網頁工具三類介紹。

## 一、核心引擎

### OpenCC（Open Chinese Convert）

OpenCC 是目前最主流、維護最活躍的開放原始碼中文轉換引擎，以 C++ 實作核心，採 Apache License 2.0，GitHub 星數約 10,200[^opencc]。其設計原則為「能分則不合」，並嚴格區分「簡繁映射」與「字形變體映射」，以避免將一簡多繁誤合併[^opencc].

OpenCC 以詞典（`.ocd2`）搭配 JSON 設定檔（pipeline）運作，內建超過 15 種轉換設定，包含[^opencc_docs]：

| 設定檔 | 轉換方向 |
|---|---|
| `s2t.json` | 簡體 → 傳統（OpenCC 標準） |
| `t2s.json` | 傳統 → 簡體 |
| `s2tw.json` / `tw2s.json` | 簡體 ↔ 台灣正體 |
| `s2hk.json` / `hk2s.json` | 簡體 ↔ 香港繁體 |
| `s2twp.json` / `tw2sp.json` | 簡體 ↔ 台灣正體（含台灣慣用詞彙轉換） |
| `t2tw.json` / `tw2t.json` | 傳統 ↔ 台灣正體 |
| `t2hk.json` / `hk2t.json` | 傳統 ↔ 香港繁體 |
| `s2hkp.json` / `hk2sp.json` | 簡體 ↔ 香港繁體（含詞彙轉換，開發中） |
| `t2jp.json` / `jp2t.json` | 日文舊字體 ↔ 新字體（實驗性） |
| `t2seal.json` 等 | 傳統／簡體 ↔ 小篆（實驗性） |

其他功能包括：內建 MMSG 風格分詞以支援詞組層級轉換、可在設定檔中內嵌自訂詞典、`--segmentation`／`--inspect`／`--ambiguities` 等除錯檢視模式，以及實驗性的 Jieba 分詞外掛[^opencc]。官方提供 C／C++、Python（`pip install opencc`）、Node.js（`npm install opencc`）綁定，並維護純 JavaScript 版 `opencc-js`、WebAssembly 版 `opencc-wasm` 與純 Python 版 `opencc-py`（預發布）[^opencc]. 專案最新版本為 1.4.2，CI 與發佈活躍，屬於積極維護狀態[^opencc].

### zhconv（Python）

`zhconv` 是以 MediaWiki 轉換表（`ZhConversion.php`）與 OpenCC 詞彙表為基礎的純 Python 輕量函式庫，GitHub 星數約 567，程式碼採 MIT 授權、轉換表採 GPLv2+[^zhconv]. 它採最大前向匹配演算法，支援 `zh-cn`、`zh-tw`、`zh-hk`、`zh-sg` 等區域變體，以及僅轉換字形的 `zh-hans`／`zh-hant`，並能解析 MediaWiki 的 `-{zh-hans:...;zh-hant:...}-` 轉換語法[^zhconv]. 無需編譯擴充、安裝輕量，適合資料清理與 wikitext 處理[^zhconv].

### zhconv-rs（Rust，含多語言綁定）

`zhconv-rs` 以 Aho–Corasick 自動機合併 MediaWiki 與 OpenCC 規則，宣稱可達單次線性時間轉換，吞吐量約 100–200 MB/s，且轉換器載入時間僅數毫秒[^zhconvrs]. 專案採 MIT OR Apache-2.0 授權，GitHub 星數約 66，提供 Rust 核心以及 Python（`zhconv-rs`）、Node.js／WASM（`zhconv`）、瀏覽器、Typst、Cloudflare Worker 等綁定與命令列工具[^zhconvrs]. 支援 `zh-Hans`、`zh-Hant`、`zh-TW`、`zh-HK`、`zh-MO`、`zh-CN`、`zh-SG`、`zh-MY` 等變體，並可自訂規則[^zhconvrs].

## 二、各程式語言移植與綁定

由於 OpenCC 已成為事實標準，各語言多有移植或綁定：

- **opencc-js**（JavaScript，MIT，約 370 星）：純 JS 實作，無原生二進位檔，於建置時打包 `opencc-data` 詞典，支援 `cn`、`tw`、`twp`、`hk`、`hkp`、`jp`、`seal` 等變體，並提供 `HTMLConverter()` 逐元素轉換網頁[^openccjs].
- **opencc-rust**（Rust，Apache-2.0，約 38 星）：以 FFI 繫結官方 C++ OpenCC，需系統安裝 OpenCC 函式庫，可選 `static-dictionaries` 靜態內嵌詞典[^openccrust].
- **opencc-rs**（Rust 純實作，WhiredPlanck）：仍屬極早期（約 0 星、僅十餘次提交），尚不建議生產使用[^openccrs_whired].
- **OpenCC for Go**（Go，Apache-2.0，約 116 星）：純 Go 實作，使用 OpenCC 詞典並可透過 `embed` 內嵌，支援 s2t／t2s／s2tw／tw2s／s2hk／hk2s／s2twp／tw2sp 等[^openccgo].
- **opencc4j**（Java，Apache-2.0，約 577 星）：純 Java 移植，支援台灣、香港、日文轉換與自訂分詞、可擴充資料映射[^opencc4j].
- **wasm-opencc**（WebAssembly，Apache-2.0，約 65 星）：以 Emscripten 將 C++ OpenCC 編譯為 WASM／asm.js，可在瀏覽器與 Node.js 使用[^wasmopencc].
- **C#／.NET**：NuGet 上有多個套件，如 `OpenCC`（純 C# 移植，0.1.8）、`OpenccNetLib`（1.8.0）與 `OpenCCNET`（1.1.0），下載量達十萬以上[^nuget].
- **其他**：Swift（`SwiftyOpenCC`）、PHP（`opencc4php`）、Dart（`opencc-dart`）、Android（`android-opencc`）、iOS（`iOSOpenCC`）等社群移植[^opencc].

### HanziConv（Python）

`HanziConv` 是更簡單的純 Python 字元層級轉換函式庫，Apache-2.0 授權，約 189 星，提供 `toSimplified()`、`toTraditional()` 與 CLI `hanzi-convert`，詞表源自香港中文大學「漢語多功能字庫」[^hanziconv]. 其限制是僅做字元轉換，不支援詞組層級與台港區域變體[^hanziconv].

## 三、命令列與網頁工具

- OpenCC 專案本身附帶命令列工具（`opencc`），可直接以設定檔轉換檔案或標準輸入[^opencc]。 
- `zhconv-rs` 提供 `npx @zhconv/cli zh-tw` 等命令列用法，並有線上網頁版（zhconv.pages.dev）與 Cloudflare Worker 版本[^zhconvrs].
- opencc-js 可透過 jsDelivr CDN 直接於 `<script>` 引入，適合靜態網頁端即時轉換[^openccjs].

## 綜合比較

| 方案 | 語言 | 星數（約） | 授權 | 區域變體 | 詞組層級 | 詞典格式 |
|---|---|---|---|---|---|---|
| OpenCC | C++（Py/Node 綁定） | 10,200 | Apache-2.0 | 中／台／港／日 | ✅ | `.ocd2` + JSON |
| zhconv | Python | 567 | MIT／GPLv2+ | 中／台／港／星 | ✅ | JSON（MediaWiki） |
| zhconv-rs | Rust（含 Py/JS/WASM） | 66 | MIT OR Apache-2.0 | 台／港／澳／中／星／馬 | ✅ | Aho–Corasick 自動機 |
| HanziConv | Python | 189 | Apache-2.0 | 無（僅字形） | ❌ | 內建字元表 |
| opencc-js | JavaScript | 370 | MIT | 中／台／港／日／篆 | ✅ | 建置時打包 |
| opencc-rust | Rust（FFI） | 38 | Apache-2.0 | 全部 OpenCC 變體 | ✅ | 須連結 C++ 函式庫 |
| OpenCC for Go | Go | 116 | Apache-2.0 | 中／台／港／日 | ✅ | Go 內嵌映射 |
| opencc4j | Java | 577 | Apache-2.0 | 中／台／港／日 | ✅ | Java 映射 |

## 選型建議

- **一般用途、追求穩定與完整變體**：首選 OpenCC（或其 Python／Node.js 綁定）[^opencc].
- **Python 環境、想要零依賴且能處理 MediaWiki 語法**：可考慮 `zhconv`[^zhconv].
- **高效能、多語言整合（含 WASM）**：可評估 `zhconv-rs`[^zhconvrs].
- **純前端瀏覽器**：`opencc-js` 或 `wasm-opencc`[^openccjs][^wasmopencc].
- **只需字元層級簡易轉換**：`HanziConv`[^hanziconv].

## 資料來源

[^scope]: 本報告範圍限於「簡體字與繁體字之間轉換」之軟體，不包含字型、輸入法或全文檢索等其他中文處理工具。檢索日期：2026-12-25。

[^opencc]: BYVoid. (n.d.). *OpenCC — Open Chinese Convert* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/BYVoid/OpenCC

[^opencc_docs]: Open Chinese Convert. (n.d.). *OpenCC 官方網站*. Retrieved 2026-12-25, from https://opencc.byvoid.com/

[^zhconv]: gumblex. (n.d.). *zhconv* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/gumblex/zhconv

[^zhconvrs]: Gowee. (n.d.). *zhconv-rs* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/Gowee/zhconv-rs

[^hanziconv]: berniey. (n.d.). *hanziconv* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/berniey/hanziconv

[^openccjs]: nk2028. (n.d.). *opencc-js* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/nk2028/opencc-js

[^openccrust]: magiclen. (n.d.). *opencc-rust* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/magiclen/opencc-rust

[^openccrs_whired]: WhiredPlanck. (n.d.). *opencc-rs* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/WhiredPlanck/opencc-rs

[^openccgo]: longbridge. (n.d.). *OpenCC for Go* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/longbridge/opencc

[^opencc4j]: houbb. (n.d.). *opencc4j* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/houbb/opencc4j

[^wasmopencc]: oyyd. (n.d.). *wasm-opencc* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/oyyd/wasm-opencc

[^nuget]: NuGet. (n.d.). *OpenCC / OpenccNetLib / OpenCCNET packages*. Retrieved 2026-12-25, from https://www.nuget.org/packages/OpenCC/
