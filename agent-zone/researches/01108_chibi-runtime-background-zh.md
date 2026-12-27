# chibi-runtime 專案背景調查

## 摘要

`simulacra-inc/chibi-runtime` 是日本公司 **株式会社 Simulacra（Simulacra Inc.，福岡）** 於 2026 年 12 月釋出的開源專案，提供以 Rust 編譯為 WebAssembly 的推論執行環境，讓四個極小型日語模型（語音辨識、語音合成、讀音與重音預測、角色對話 LLM）能完全在瀏覽器端執行，不需伺服器[^repo][^hf]。專案採 Apache-2.0 授權（程式碼與模型權重皆同）[^tts-blog][^asr-blog]，問世約一週即累積 62 顆 GitHub 星、相關模型在 Hugging Face 上有數萬次月下載量[^repo][^hf]。公司由開發者「逆瀬川ちゃん」主導，目前未見公開的創投（VC）募資紀錄，僅已知入選 NVIDIA Inception 與 AWS Activate 等非股權新創支援計畫[^founding-blog]。

> 注意：日本另有同名、東京大學衍生的 AI 新創「株式会社 Simulacra」（simulacra.co.jp），與本案的福岡 Simulacra（simulacra.jp）是兩家不同公司，以下將分別說明[^founding-blog][^utokyo-about]。

---

## 一、專案定位與基本資料

| 項目 | 內容 |
|---|---|
| 專案名稱 | chibi-runtime |
| 所屬組織 | Simulacra Inc.（GitHub 組織 `simulacra-inc`）[^repo][^org] |
| 性質 | Rust 撰寫、編譯為 WebAssembly 的推論執行環境（npm 套件）[^repo] |
| 核心功能 | 讓 chibi 系列日語模型（ASR、TTS、yomi、LLM）在瀏覽器或 Node.js 端單執行緒執行[^repo] |
| 授權 | Apache License 2.0（程式碼）；模型權重亦為 Apache-2.0[^repo][^tts-blog] |
| 首次公開 | 2026-11-24 首次提交；2026-12-19 發布 v0.1.0[^repo] |
| 最新版本 | v0.6.0（2026-12-24 發布）[^repo] |
| GitHub 星數 | 約 62 星、5 個 fork（調查時點 2026-12-25）[^repo] |
| 主要語言 | Rust（WASM）、JavaScript（npm 包裝）、Python（模型轉換腳本）[^repo] |
| 貢獻者 | GitHub 提交紀錄主要為 `nyosegawa` 與 AI 協作者 `claude`[^repo] |

### 什麼是 chibi-runtime？

README 描述此專案為「chibi 模型（ASR、TTS、reading、LLM）的 Rust WebAssembly 執行環境與共用核心」；npm 套件說明則強調其提供「可在瀏覽器中執行的日語語音辨識、語音合成、讀音與聊天模型」，且「不會傳送任何資料到伺服器」[^repo]。專案由一個 Rust workspace 構成，包含共用核心 `chibi-core`（負責 GGUF 格式讀取與矩陣運算，支援 f32、f16、int8、int4），以及四個模型推論 crate：`asr`、`tts`、`yomi`、`llm`[^repo]。

各模型在瀏覽器端的檔案大小遠小於主流模型，例如 chibi-tts 的 int4 模型僅約 3.1 MB、chibi-yomi 約 6.8 MB、chibi-asr 約 18 MB（int4）或 30 MB（int8）、chibi-llm 約 42 MB（int4）或 71 MB（int8）[^tts-blog][^asr-blog][^repo]。單執行緒執行速度方面，官方在 Chrome／Apple M5 的基準測試顯示 chibi-asr 可達 29.7× 即時速度、chibi-tts 達 103.2× 即時速度[^repo]。

```mermaid
flowchart TD
    A["chibi-runtime（npm 套件）"] --> B["chibi-core<br/>GGUF 讀取與矩陣運算"]
    A --> C["chibi-asr<br/>語音辨識"]
    A --> D["chibi-tts<br/>語音合成"]
    A --> E["chibi-yomi<br/>讀音與重音預測"]
    A --> F["chibi-llm<br/>角色對話"]
    C --> G["Hugging Face<br/>simulacra-inc 模型檔"]
    D --> G
    E --> G
    F --> G
    G --> H["瀏覽器端單執行緒 WASM 推論<br/>SIMD／relaxed SIMD"]
```

---

## 二、專案歷史與時間軸

`chibi-runtime` 的開發節奏極為緊湊，從首次提交到 v0.6.0 僅約一個月[^repo]。GitHub 提交紀錄顯示，首次提交於 2026-11-24，提交訊息為「Add chibi-runtime 0.1.0, the chibi models in the browser as WebAssembly...」；其後於 12 月密集發布多個版本，最新提交日期為 2026-12-24[^repo]。

```mermaid
timeline
    title chibi 系列與 Simulacra 關鍵時間軸
    2023-11-20 : 株式会社Simulacra 設立（福岡）
    2026-12-13 : 官方部落格宣布「公司重新啟動」
    2026-12-19 : chibi-tts 與 chibi-yomi 發布、chibi-runtime v0.1.0 發布
    2026-12-20 : chibi-runtime v0.2.0（固定 chibi-tts 修訂版）
    2026-12-21 : chibi-asr 發布、chibi-runtime v0.3.0／v0.4.0（麥克風 Listener API）
    2026-12-22 : chibi-llm 發布
    2026-12-24 : chibi-runtime v0.5.0／v0.6.0（自訂讀音、逐音時長控制）
```

官方部落格的發布順序與模型推出相互呼應：先於 2026-12-19 發布 chibi-tts 與 chibi-yomi 的技術文章，再於 2026-12-21 發布 chibi-asr 文章，並在文末預告下一篇將介紹 chibi-llm[^tts-blog][^asr-blog]。GitHub 上的版本紀錄顯示 v0.1.0 於 2026-12-19 發布，後續 v0.2.0 至 v0.6.0 依序在 12 月 20 日至 24 日間推出[^repo]。

---

## 三、公司背景：兩家「Simulacra」的區別

### 3.1 福岡的 Simulacra Inc.（本專案所屬）

| 項目 | 內容 |
|---|---|
| 法人名稱 | 株式会社 Simulacra（Simulacra Inc.）[^company-profile] |
| 設立日期 | 2023-11-20[^company-profile] |
| 代表取締役 | 林雅基[^company-profile] |
| 所在地 | 〒810-0001 福岡県福岡市中央区天神二丁目2番12号 T&Jビルディング7F[^company-profile] |
| 事業內容 | 軟體產品開發（ソフトウェア製品の開発）[^company-profile] |
| 官方網站 | https://simulacra.jp[^company-profile] |
| GitHub 組織 | `github.com/simulacra-inc`[^company-profile][^org] |
| 相關人物 GitHub | `github.com/nyosegawa`[^company-profile] |

該公司雖設立於 2023 年，但依官方部落格說法，是在 2026 年 12 月「重新啟動」（再始動）[^founding-blog]。公司自我定位為打造「人與 AI 能長久相處」的 AI 夥伴型服務，並強調三項原則：使用者可隨時遷移到其他服務、模型對外公開供他人使用、若服務終止則將系統開源供本地端執行[^founding-blog]。

### 3.2 東京大學衍生的 Simulacra Inc.（同名不同公司）

| 項目 | 內容 |
|---|---|
| 法人名稱 | 株式会社 Simulacra（simulacra.co.jp）[^utokyo-about] |
| 設立 | 2025 年[^utokyo-about] |
| 代表 | 高柳剛弘（Takehiro Takayanagi）[^utokyo-about] |
| 所在地 | 東京都文京区本郷（東京大學泉研究室衍生）[^utokyo-about] |
| 事業 | 個人與社會數位孿生基礎模型、AI 訪談系統「写し身」等[^utokyo-about] |

福岡 Simulacra 的官方部落格明確指出，東京大學衍生的同名 AI 新創「其實是別家公司」，並提到常收到寄錯的郵件[^founding-blog]。兩者在 GitHub 組織、產品方向與團隊規模上皆無公開關聯，調查時應避免混淆。

---

## 四、團隊與關鍵人物

`chibi-runtime` 的 GitHub 提交歷史顯示主要開發者帳號為 `nyosegawa`，多數提交與 `claude` 共同署名[^repo]。此帳號對應開發者「逆瀬川ちゃん」（Sakasegawa-chan），在 X 上的帳號為 `@gyakuse`，個人網站為 `nyosegawa.com`[^author-blog]。其個人簡介與文章顯示，他長期投入語音對話與 AI 應用開發，2013 年左右曾開發以 Live2D 為基礎的長照語音對話系統，近年以個人開發者身分完成多個 AI 應用與 AI 代理[^founding-blog][^author-blog]。

在 `chibi-runtime` 之外，`nyosegawa` 的個人 GitHub 亦維護多個與語音 AI 相關的開源專案，包括 `speech.cpp`（基於 ggml 的 C++ 語音合成／辨識／VAD 執行環境）、`irodori-cpu`（CPU 專用的 Irodori-TTS 高速執行環境）、`muse-talk` 與 `ASIST`（桌面即時語音助理）等[^author-blog][^founding-blog]。

不過，公司官方公司概要頁僅列出代表取締役「林雅基」，未列出團隊成員名單，亦未直接說明其與 `nyosegawa` 是否為同一人[^company-profile]。因此可確認的是：`nyosegawa`（逆瀬川ちゃん）是 chibi 系列的主要開發者與對外發聲者，而公司代表取締役登記為林雅基；兩者身分關係在公開資料中未有明確佐證[^company-profile][^author-blog]。

Hugging Face 上的 `simulacra-inc` 組織頁面則顯示成員數為 1 人（`sakasegawa`），也側面顯示此組織目前規模極小[^hf]。

---

## 五、資金、投資與加速器

調查未發現福岡 Simulacra 有公開的創投募資、天使投資或股權融資輪次；官方公司概要頁與部落格均未提及募資金額或投資人名單[^company-profile][^founding-blog]。依官方部落格內容，公司至少已入選以下兩個非股權性質的新創支援計畫：

- **NVIDIA Inception**：NVIDIA 的新創支援計畫，提供 GPU 優惠、技術培訓與創投網絡管道等[^founding-blog]。
- **AWS Activate**：AWS 的新創支援計畫，提供雲端點數與技術支援等[^founding-blog]。

部落格僅說明已入選上述計畫，未揭露任何金額或合作細節[^founding-blog]。因此合理推測公司目前以自力經營（bootstrapped）為主，但由於缺少財務披露，無法完全排除未公開的資金來源[^company-profile][^founding-blog]。

---

## 六、產品與生態系

### 6.1 本業產品：Animyu（アニミュ）

官方部落格與技術文章指出，Simulacra 正在開發角色型 AI 助理應用「animyu」，使用者可與 AI 夥伴聊天、通話，並進行行程管理與資料調查；其中「裝置端模式」（on this device）即採用 chibi 系列模型在瀏覽器內完成語音辨識、對話與語音合成，以避免雲端 GPU 成本隨通話時間增加[^tts-blog][^founding-blog]。`chibi-tts` 文章明確表示，該模型正是為了 `animyu` 而建構[^tts-blog]。

### 6.2 chibi 系列模型

Hugging Face 組織 `simulacra-inc` 目前列出 5 個模型（含 mecari-web 工具），各模型定位與月下載量如下[^hf]：

| 模型 | 用途 | 參數量 | 月下載量（調查時點） |
|---|---|---|---|
| chibi-yomi | 讀音與重音預測（G2P） | 10.3M | 約 47,270 |
| chibi-tts | 日語語音合成（24 kHz） | 4.5M | 約 40,809 |
| chibi-asr | 日語語音辨識 | 27.7M | 約 12,717 |
| chibi-llm | 角色對話用小語言模型 | 66.7M | 約 2,790 |
| mecari-web | 讀音工具（WASM 與模型檔） | — | 未追蹤 |

`chibi-tts` 與 `chibi-yomi` 的官方技術文章詳述其架構：chibi-yomi 為字元級 Transformer 編碼器，具 CTC 與重音預測兩個輸出頭；chibi-tts 則採非自回歸的來源－濾波器聲碼器架構，無神經聲碼器，因此僅約 450 萬參數[^tts-blog]。`chibi-asr` 則以 12 層 Conformer 編碼器搭配 CTC 與注意力解碼器，訓練資料包含 ReazonSpeech v2 約 3.5 萬小時語音[^asr-blog]。

### 6.3 其他相關開源專案

同一開發者另維護 `speech.cpp`（C++／ggml 語音推論執行環境）、`irodori-cpu`（CPU 專用 Irodori-TTS 執行環境）、`muse-talk` 與 `ASIST`（桌面即時語音助理），構成語音 AI 的周邊生態[^author-blog][^founding-blog]。

```mermaid
flowchart LR
    subgraph 使用者端
        U["瀏覽器／Node.js<br/>應用程式"] --> R["chibi-runtime"]
        R --> T["chibi-tts"]
        R --> Y["chibi-yomi"]
        R --> A["chibi-asr"]
        R --> L["chibi-llm"]
    end
    subgraph 模型發布
        HF["Hugging Face<br/>simulacra-inc"] --> T
        HF --> Y
        HF --> A
        HF --> L
    end
    subgraph 公司產品
        AN["Animyu（AI 夥伴 App）"] --> R
    end
```

---

## 七、社群反應與採用案例

### 7.1 GitHub 與 Hugging Face 指標

截至 2026-12-25 調查時點，`chibi-runtime` 約有 62 顆星、5 個 fork[^repo]；同組織的 `chibi-tts` 約 198 星、`chibi-yomi` 約 35 星、`chibi-asr` 約 27 星、`chibi-llm` 約 3 星[^tts-repo][^yomi-repo][^asr-repo][^llm-repo]。以專案問世僅約一週而言，這樣的星數成長相當快，其中 `chibi-tts` 最受關注[^tts-repo]。

Hugging Face 上下載量亦顯示實質使用：`chibi-yomi` 月下載約 4.7 萬次、`chibi-tts` 約 4.1 萬次、`chibi-asr` 約 1.3 萬次[^hf]。由於專案發布時間尚短，這些數字可能快速變動[^hf]。

> 依調查規範，此專案星數（62 星）低於一般門檻 100 星；但因本案為使用者明確指定之調查對象，且屬於「瀏覽器端極小型日語語音模型執行環境」的利基領域，仍完整報導並註明其早期階段特性[^repo]。

### 7.2 社群討論與二創

一篇 note 文章引用 X 上相關公告貼文（`@dansyu_callenge`）的數據，指出該貼文約有 65.8 萬次曝光、7,355 次收藏，顯示 `chibi-tts` 發布在日本社群獲得可觀關注[^note-konno]。多篇 Qiita、note 與 Zenn 文章在發布後一週內湧現，主題涵蓋：

- 將 `chibi-tts` 與 `chibi-yomi` 移植到 M5Stack（ESP32-P4）微控制器，以 SIMD 達到約 4.25 倍即時速度[^qiita-tts-mcu]。
- 將 `chibi-asr` 移植到同一微控制器平台，以 4-bit 量化將模型從約 110.9 MB 壓縮至 13.3 MB，並實現即時字幕[^qiita-asr-mcu]。
- 以 `chibi-tts` 為基礎製作 NVDA 螢幕閱讀器語音附加元件 `chibi-tts-nvda`[^nvda]。
- 使用者在 Kaggle 上以約 20 分鐘微調出自訂聲音，或用約 10–30 秒錄音訓練個人語音[^tts-blog]。
- 學生以 `chibi-tts`／`chibi-yomi` 搭配雲端 LLM 製作「校長致詞生成器」等應用[^qiita-principal]。

這些案例顯示專案雖處於早期，但已在日語語音與嵌入式開發社群形成討論熱度[^qiita-tts-mcu][^qiita-asr-mcu][^note-konno]。

---

## 八、技術與產品策略觀察

`chibi-runtime` 的設計主軸可歸納為三點：

1. **極致輕量化與瀏覽器端執行**：模型權重以 int4／int8 量化，四個 WASM 模組合計約 1.9 MB，且以單執行緒 SIMD 執行，降低部署與雲端成本[^repo][^tts-blog]。
2. **Apache-2.0 雙重開放**：程式碼與模型權重皆採 Apache-2.0，有別於部分語音模型僅開放程式碼或採限制性授權，利於商業與個人再利用[^tts-blog][^asr-blog]。
3. **與自家產品垂直整合**：`chibi` 系列並非單純研究釋出，而是為 `animyu` 的裝置端語音互動需求而生，形成「自家應用驅動開源模型」的策略[^tts-blog][^founding-blog]。

同時，官方部落格與技術文章亦誠實揭露限制，例如 `chibi-asr` 在自發性語音（如講座）上的錯誤率較高、英文詞彙會轉寫為片假名、短音訊或低音量表現較差等[^asr-blog]；`chibi-tts` 與 `chibi-yomi` 的讀音準確率在多數基準上略低於字典式工具 Haqumei，但對數字與英文詞彙的處理反而較佳[^tts-blog]。這種透明揭露有助於社群理解模型適用邊界。

---

## 九、來源批判與調查限制

- **資料新鮮度**：本專案於 2026 年 12 月 19 日才首次發布，至調查日（2026-12-25）僅約一週，星數、下載量與社群討論皆可能迅速變化[^repo][^hf]。
- **主要一手來源**：專案資訊主要來自 GitHub 儲存庫、Hugging Face 組織頁與開發者個人部落格；這些來源雖具權威性，但帶有開發者自我陳述的性質[^repo][^hf][^author-blog]。
- **資金資訊不透明**：公司未公開募資輪次或財務報表；「無外部 VC 資金」是基於公開資料未見相關披露的推論，而非已證實的事實[^company-profile][^founding-blog]。
- **同名公司混淆風險**：日本存在兩家「株式会社 Simulacra」；本報告已依網域（simulacra.jp 與 simulacra.co.jp）、設立年份與業務內容區分，引用時須留意來源歸屬[^company-profile][^utokyo-about][^founding-blog]。
- **人物身分對應**：公司代表取締役登記為「林雅基」，而主要開發者對外使用「逆瀬川ちゃん／nyosegawa」名義；公開資料未明確證實兩者為同一人，讀者不宜逕行等同[^company-profile][^author-blog]。
- **社群數據**：X 曝光數、note 與 Qiita 文章之數據來自次級整理與文章自述，未經平台官方驗證，僅供趨勢參考[^note-konno][^qiita-tts-mcu]。

---

## 十、結論

`chibi-runtime` 是福岡小型新創 Simulacra Inc. 在 2026 年 12 月推出的開源專案，目的是讓四個極小型日語模型能在瀏覽器端完成語音辨識、語音合成、讀音預測與角色對話[^repo][^hf]。其背後公司設立於 2023 年、代表取締役為林雅基，核心開發者為「逆瀬川ちゃん」[^company-profile][^author-blog]。公司目前未見公開 VC 募資，僅已知參與 NVIDIA Inception 與 AWS Activate 等支援計畫[^founding-blog]。專案雖極新、星數仍低，但因其模型尺寸、Apache-2.0 開放策略與瀏覽器端執行能力，已吸引日語語音與嵌入式社群關注，並出現微控制器移植、NVDA 附加元件等衍生應用[^qiita-tts-mcu][^qiita-asr-mcu][^nvda]。後續值得觀察的是 `chibi-llm` 的正式技術文章、`animyu` 產品上線情況，以及公司是否揭露更多資金與團隊資訊[^asr-blog][^founding-blog]。

---

## 參考文獻

[^repo]: Simulacra Inc. (n.d.). *chibi-runtime* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-runtime

[^org]: Simulacra Inc. (n.d.). *simulacra-inc* [GitHub organization]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc

[^tts-repo]: Simulacra Inc. (n.d.). *chibi-tts* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts

[^yomi-repo]: Simulacra Inc. (n.d.). *chibi-yomi* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-yomi

[^asr-repo]: Simulacra Inc. (n.d.). *chibi-asr* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-asr

[^llm-repo]: Simulacra Inc. (n.d.). *chibi-llm* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-llm

[^company-profile]: 株式会社Simulacra（無日期）。*会社概要*。擷取日期 2026-12-25，取自 https://simulacra.jp/company/

[^founding-blog]: 逆瀬川ちゃん（2026-12-13）。*会社をつくりました！！*。逆瀬川ちゃんのブログ。https://nyosegawa.com/posts/simulacra/

[^tts-blog]: 逆瀬川ちゃん（2026-12-19）。*Webアプリにすぐ組み込める小さな音声合成モデルを作りました！*。逆瀬川ちゃんのブログ。https://nyosegawa.com/posts/chibi-tts-and-chibi-yomi/

[^asr-blog]: 逆瀬川ちゃん（2026-12-21）。*Webアプリにすぐ組み込める小さな音声認識モデルを作りました！*。逆瀬川ちゃんのブログ。https://nyosegawa.com/posts/chibi-asr/

[^author-blog]: 逆瀬川ちゃん（無日期）。*逆瀬川ちゃんのブログ*。擷取日期 2026-12-25，取自 https://nyosegawa.com/

[^hf]: Simulacra Inc. (n.d.). *simulacra-inc* [Hugging Face organization]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/simulacra-inc

[^utokyo-about]: 株式会社Simulacra（無日期）。*About*. Retrieved 2026-12-25, from https://www.simulacra.co.jp/en/about/

[^note-konno]: 今野健介（2026-12-21）。*社外秘の文章も外へ送らず声にする。ブラウザだけで動く日本語音声AI「chibi-tts」7つの活用法*。note。https://note.com/workwithai/n/n638931909513

[^qiita-tts-mcu]: nnn112358（2026-12-21）。*Chibi-TTS がすごい 〜マイコンで動く日本語TTS〜*。Qiita。https://qiita.com/nnn112358/items/b819723588d8851ed452

[^qiita-asr-mcu]: nnn112358（2026-12-22）。*Chibi-ASR がすごい 〜マイコンで動く日本語音声認識〜*。Qiita。https://qiita.com/nnn112358/items/c56e6d9918db1b1a182f

[^qiita-principal]: latorcmd（2026-12-24）。*校長先生の話が長かったからAIと勝負させてみた*。Qiita。https://qiita.com/latorcmd/items/1651ffd68edfa3b55d43

[^nvda]: nishimotz. (n.d.). *chibi-tts-nvda* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/nishimotz/chibi-tts-nvda
