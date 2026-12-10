# 學習 DSPy 所需的心智模型、概念與先備知識

> 本報告的目標讀者：具備基礎 Python 能力、想開始學習 [DSPy](https://github.com/stanfordnlp/dspy) 的工程師或研究者。報告為獨立文件，不需要任何先前的對話或背景知識。

## 1. 摘要

DSPy 是史丹佛 NLP 團隊（Stanford NLP）開源的 Python 框架，其標語是「**Program, don't prompt, your LLMs**」（程式化，而非提示）[^repo]。它的核心主張是：與其手寫、來回微調脆弱的提示字串（prompt），不如用有型別的宣告式介面描述任務，再讓「最佳化器」（optimizer）自動產生並調校提示[^pdp]。

因此，學習 DSPy 真正需要的心智模型不是「如何寫更好的提示」，而是「**如何像寫程式、像訓練模型一樣去設計與編譯一個 LLM 系統**」。本報告把所需的心智模型拆成五個、概念拆成三層詞彙、先備知識拆成三類，並給出一條學習路徑與不適用情境。

截至 2026-12-10，該專案在 GitHub 上有約 **39,468 顆星**、3,608 個 fork、914 個未關閉議題，授權為 MIT，主要語言為 Python[^ghapi]。

---

## 2. DSPy 是什麼：定位與問題意識

官方 README 的定義是：

> DSPy is the framework for *programming—rather than prompting—language models*. It allows you to iterate fast on **building modular AI systems** and offers algorithms for **optimizing their prompts and weights**, whether you're building simple classifiers, sophisticated RAG pipelines, or Agent loops.[^repo]

> DSPy stands for Declarative Self-improving Python. Instead of brittle prompts, you write compositional *Python code* and use DSPy to **teach your LM to deliver high-quality outputs**.[^repo]

官方文件補充其設計哲學：

> DSPy is a declarative framework for programming language models. We describe our tasks as structured inputs and outputs. Often, we compose multiple tasks into multi-step programs and agents where each piece stays independently inspectable, swappable, and tunable. DSPy handles prompt construction, context management, and optimization that tunes each step to improve the whole program.[^pdp]

DSPy 的原始論文把它定位為「一種程式設計模型（programming model）」，將 LM 流程抽象化為「文字轉換圖（text transformation graph）」，其中 LM 是透過**宣告式模組**（declarative modules）被呼叫，並附帶一個「編譯器」（compiler）來針對給定指標最佳化整條流程[^paper]：

> we introduce DSPy, a programming model that abstracts LM pipelines as text transformation graphs, i.e. imperative computational graphs where LMs are invoked through declarative modules.[^paper]

該論文發表於 ICLR 2024，其前身是 2022 年 12 月的 DSP（Demonstrate–Search–Predict）框架[^paper][^dsp]。論文中「編譯器」的運作分為三個階段：**候選生成**（找出程式中所有 `Predict` 模組，透過在訓練輸入上模擬程式並以指標篩選，產生候選示範）、**參數最佳化**（以搜尋挑選最佳候選）、以及**高階程式最佳化**（改動控制流，例如集成）[^paper]。

**它想解決的三個痛點**（綜整官方文件與第三方解說）：

1. **提示脆弱性**：手寫提示與特定模型綁死，換模型或換版本就得重調[^repo][^pyres]。
2. **缺乏模組化**：多步流程難以拆解、重用與獨立檢視[^pdp]。
3. **手動調校不可規模化**：人無法窮舉提示的變化，且每個模型的偏好不同[^gepa]。

---

## 3. 五個核心心智模型

這是學習 DSPy 時最關鍵的部分。若只記 API 而沒有建立這些心智模型，會覺得 DSPy「多了一層卻不知道為什麼」。

### 心智模型 1：提示是「編譯產物」，不是原始碼

這是 DSPy 的第一原則。傳統開發中，提示字串是你親手維護的原始碼；在 DSPy 中，提示是**由編譯器產生的產物（compiled artifact）**，就像你不會手寫組譯碼（assembly）一樣[^pyres]。你寫的是「高階邏輯」：有型別的任務宣告 + 評分函式，其餘交給最佳化器[^devto]。

```mermaid
flowchart LR
    A["你撰寫：<br/>Signature + Module + Metric"] --> B["DSPy Optimizer<br/>(編譯器)"]
    C["訓練/驗證資料"] --> B
    B --> D["產物：<br/>調校後的提示 + few-shot demos"]
    D --> E["可儲存、可重載、可換模型的<br/>最佳化程式"]
```

換模型時的行為也因此改變：不是「重寫提示」，而是「**重新編譯**」[^pyres]。

### 心智模型 2：PyTorch／神經網路訓練的類比

DSPy 刻意借用 PyTorch 的設計語彙，讓「組合 LLM 步驟」感覺像「堆疊神經網路層」[^dataasp][^dzone]。對照如下：

| PyTorch 世界 | DSPy 世界 | 說明 |
|---|---|---|
| `nn.Module` 層 | `dspy.Module` / 內建模組 | 可組合、可重用的執行策略[^devto][^mod] |
| `forward()` | `forward()` | 以純 Python 控制流串接子模組[^mod] |
| `nn.Parameter` | `dspy.Parameter` | 標記「可被最佳化器調整」的屬性；`Predict` 與 `Retrieve` 都是 Parameter，普通 Python 屬性不是[^mod] |
| Loss function | **Metric** | 把預測轉成最佳化器能追逐的分數[^met] |
| SGD / Adam 最佳化器 | **Optimizer / Teleprompter** | 在提示與 few-shot 範例（或權重）的空間中搜尋[^opt] |
| 凍結層（freeze layers） | `_compiled = True` | 已編譯的子模組不再被外層最佳化器改動[^mod] |
| 資料切分 train/val | trainset / valset | 編譯時用來挑選最佳候選，避免過擬合[^myeng] |

> **注意**：DSPy 的最佳化是**離散空間的搜尋**（對文字做搜尋），不是梯度下降。因此資料切分的直覺與深度學習不同：有些指南建議較大的驗證集比例，因為你搜尋的空間小得多、更容易過擬合[^devto]。

### 心智模型 3：宣告式（Declarative）vs 命令式（Imperative）

DSPy 把「做什麼（what）」與「怎麼做（how）」徹底分離[^site]：

- **What（宣告）**：`Signature` 描述輸入欄位、輸出欄位與任務指令[^sig]。
- **How（命令）**：`Module` 決定執行策略，例如直接回答（`Predict`）、先推理再回答（`ChainOfThought`）、或帶工具的代理迴圈（`ReAct`）[^mod]。

同一個 Signature 可以換上不同 Module 而不必改寫任務定義——這是模組化的關鍵[^mod]。

### 心智模型 4：三原語的同心圓（Signature → Module → Optimizer）

官方首頁以三個原語概括 DSPy[^site]：

| 原語 | 一句話 | 官方說法 |
|---|---|---|
| **Signatures** | 宣告任務 | "Declare your task. Define your task as typed inputs and outputs instead of managing messy prompts."[^site] |
| **Modules** | 決定執行策略 | "Same interface, different strategy. Modules control how your signature executes."[^site] |
| **Optimizers** | 依指標編譯 | "Compile your program against a metric. Give DSPy examples and a scoring function. It tunes your prompts automatically until quality converges."[^site] |

心智模型上可視為同心圓：先有任務宣告，再選執行策略，最後用資料與指標把整條流程「訓練」到收斂。

### 心智模型 5：Metric 是方向盤，也是契約

幾乎所有來源都強調：**沒有可評分的指標，就沒有 DSPy**[^met][^myeng][^devto]。因為最佳化器只會最大化你量測的東西——指標寫錯，最佳化器就會「鑽漏洞」而非解決問題[^dataasp]。官方文件把它定義為：

> A DSPy metric is the function that turns a prediction into a number an optimizer can chase.[^met]

> A metric is any callable that takes `(gold, pred, ...)` and returns a score.[^met]

因此「能判斷輸出好壞」這件事，是使用 DSPy 最不可妥協的前提。

---

## 4. 核心概念詞彙表（三層）

### 第一層：一定會用到的基礎概念

| 概念 | 說明 |
|---|---|
| **Signature** | 任務的宣告式契約：輸入欄位、輸出欄位、任務指令。底層是 Pydantic 的 `BaseModel`，每個欄位都是 `FieldInfo`；類別 docstring 會成為任務指令[^sig]。 |
| **String signature** | 簡寫形式，例如 `"location, mood -> haiku"`[^first]。 |
| **Class-based signature** | 以型別註記與 `dspy.InputField()` / `dspy.OutputField()` 明確定義，可用 `Literal`、`list[str]`、自訂 Pydantic 模型等型別約束輸出[^sig]。 |
| **Module** | 執行策略的單位；子類化 `dspy.Module`、在 `__init__` 宣告子模組、在 `forward()` 串接[^mod]。 |
| **`dspy.Predict`** | 最基礎模組：直接由輸入產生輸出[^mod]。 |
| **`dspy.ChainOfThought`** | 在給最終答案前先產生逐步推理（會多出 `reasoning` 輸出欄位）[^mod]。 |
| **`dspy.ReAct`** | 帶工具的代理迴圈：模型推理 → 呼叫工具 → 提交最終輸出[^mod]。 |
| **`dspy.Prediction`** | 模組回傳值的容器，可依欄位名稱取用[^mod]。 |
| **Adapter** | Signature 與 LM 之間的轉譯層，負責把指令／欄位／範例格式化為對話訊息，並把回應解析回有型別的值[^adp]。 |
| **`dspy.configure` / `dspy.context`** | 設定與暫時覆寫全域的 LM、adapter、callbacks 等[^adp]。 |

### 第二層：做最佳化時會用到的概念

| 概念 | 說明 |
|---|---|
| **Optimizer（舊稱 Teleprompter）** | 依指標自動調校程式參數的演算法；可調校的旋鈕有三：**instructions、demos、weights**[^opt]。 |
| **Compile** | `optimizer.compile(program, trainset=..., valset=...)`；**不會改動原程式**，而是回傳一份新副本[^opt]。 |
| **Demos** | few-shot 範例（in-context learning 的示例），由最佳化器從訓練集挑選或自舉產生[^opt]。 |
| **Metric 回傳型別** | `bool`（視為百分比）、`float`（取平均）、或 `dspy.Prediction(score=..., feedback=...)`[^met]。 |
| **`dspy.Evaluate`** | 在 devset 上跑評估，回傳 `EvaluationResult(.score, .results)`[^met]。 |
| **代表性最佳化器** | `LabeledFewShot`、`BootstrapFewShot`、`COPRO`、`MIPROv2`、`SIMBA`、`GEPA`、`BootstrapFinetune`、`BetterTogether`、`Ensemble` 等[^opt]。 |
| **GEPA** | 旗艦的「反思式演化」最佳化器：用一個 reflection LM 讀取指標回饋，反思後改寫指令，並在 Pareto 前沿上組合互補的經驗[^gepa][^gepapa]。它是唯一會讀取 `feedback` 字串的最佳化器[^opt]。 |
| **儲存與載入** | 最佳化結果可用 `.save()` / `dspy.load()` 保存為 JSON 或完整程式目錄；保存內容**不含** API 金鑰等 LM 設定[^gepa]。 |

### 第三層：理解原理時會用到的概念

| 概念 | 說明 |
|---|---|
| **自舉（Bootstrap）** | 讓程式在訓練題上跑一次，把「通過指標」的軌跡留下來當作 demos[^opt]。 |
| **貝氏最佳化** | MIPROv2 在 instructions + demos 的聯合空間上所用的搜尋法[^opt]。 |
| **演化式搜尋 / Pareto 前沿** | GEPA 的核心機制：反思、產生候選、測試、保留互補經驗[^gepapa]。 |
| **反射 LM（reflection LM）** | 與「學生 LM」分離的另一個模型，負責讀取分數與軌跡並提出更好的指令[^gepa]。 |
| **過擬合與資料切分** | 需要 held-out 驗證集，避免最佳化器只記住訓練題[^myeng]。 |

---

## 5. 先備知識清單

### A. 程式能力（硬性）

- **Python 3.10 以上**：官方安裝頁明確列出此版本要求[^inst]。
- **Python 基礎**：函式、類別、`super().__init__()`、`self`、型別註記（type hints）——DSPy 的 Signature 與 Module 都直接建立在這之上[^sig][^mod]。
- **Pydantic 概念**：Signature 底層就是 Pydantic 模型，理解 `BaseModel` 與欄位型別有助於設計簽章與輸出驗證[^sig][^dzone]。
- **套件管理**：`pip install dspy`（或 `uv add dspy`）[^repo]。

### B. LLM 基礎（軟性但必要）

- **LM API 與 provider 設定**：能以 `"provider/model"` 形式指定模型並提供 API 金鑰[^inst]。
- **In-context learning / few-shot prompting**：DSPy 的 demos 機制本質上就是自動挑選 few-shot 範例[^opt]。
- **Chain-of-Thought 推理**：`ChainOfThought` 模組直接對應這個概念[^mod]。
- **工具呼叫（tool use）與代理迴圈**：`ReAct` 模組的前提[^mod]。
- **檢索增強生成（RAG）**：DSPy 最常見的應用場景之一，官方與多篇指南都以 RAG 作為範例[^repo][^dzone]。
- **手寫提示的痛點**：理解「為什麼手寫提示會脆弱」，才會理解 DSPy 的價值[^pyres][^myeng]。

**為什麼這些背景是必要條件**：DSPy 的內建模組本質上是把既有提示技巧「一般化」成可參數化、可最佳化的元件[^paper]。因此若不熟悉該技巧本身，就無法判斷何時該用它、也看不懂最佳化器在調什麼：

| DSPy 模組 | 一般化的既有技巧 | 原始出處 |
|---|---|---|
| `dspy.Predict` | 基礎的 LM 呼叫 | DSPy 本身[^paper] |
| `dspy.ChainOfThought` | 逐步推理（Chain-of-Thought） | Wei 等人，2022[^paper] |
| `dspy.ProgramOfThought` | 以程式碼生成進行計算 | Chen 等人，2022[^paper] |
| `dspy.MultiChainComparison` | 比較多條推理鏈 | Yoran 等人，2023[^paper] |
| `dspy.ReAct` | 帶工具呼叫的代理迴圈 | Yao 等人，2022[^paper] |
| `dspy.Retrieve` | 從檢索索引取回文件 | DSPy 本身[^paper] |

換言之，**「先懂提示技巧，再學 DSPy」**是最省力的順序：DSPy 不教你這些技巧的用途，它假設你已經知道，只是把它們變成可組合、可編譯的積木[^paper]。

### C. 機器學習與評估概念（決定成敗）

- **指標即損失函式**：能設計 exact match、F1、語意相似度、LLM-as-judge 等評分方式[^met]。
- **資料切分**：trainset / valset / testset 的概念[^myeng]。
- **過擬合意識**：最佳化器會鑽指標漏洞[^dataasp]。
- **搜尋／最佳化的直覺**：理解離散搜尋與梯度下降的差異（有幫助但非必要）[^devto]。
- **成本意識**：編譯會呼叫大量 LM，成本可能顯著；推論則便宜[^myeng][^devto]。

### 不需要的東西

- **不需要深度學習理論**：你不需要會訓練神經網路[^myeng]。
- **不需要成為提示工程大師**：DSPy 的賣點正是把這部分自動化[^pdp]。
- **不需要微調經驗**：多數最佳化器調的是提示與範例，不是權重（權重路線另有 `BootstrapFinetune`）[^opt]。

---

## 6. 建議的學習路徑

```mermaid
flowchart TD
    S0["先備：Python 3.10+、型別註記、類別"] --> S1
    S1["概念熱身：手寫提示的痛點、<br/>in-context learning、CoT、RAG"] --> S2
    S2["第一個程式：<br/>dspy.configure 設定 LM<br/>dspy.Predict('a -> b')"] --> S3
    S3["簽章進化：<br/>加入型別、改用 class-based Signature"] --> S4
    S4["模組替換：<br/>Predict → ChainOfThought → ReAct + tools"] --> S5
    S5["組合：<br/>子類化 dspy.Module 寫 forward()"] --> S6
    S6["評估：<br/>寫 metric、用 dspy.Evaluate 建 baseline"] --> S7
    S7["最佳化：<br/>先 BootstrapFewShot，再 GEPA / MIPROv2"] --> S8
    S8["工程化：<br/>save / load、換模型重編譯、成本監控"]
```

這條路徑對應官方教學的敘事順序：設定 LM → 寫第一個程式 → 擴充簽章 → 類別式簽章 → 更換模組 → 加入工具 → 組合模組 → 建立指標與評估 → 用最佳化器編譯 → 儲存與重載[^first][^gepa]。

**建議的第一個成功體驗**：用 `dspy.Predict("question -> answer")` 跑通一次，再把同一份 Signature 換成 `dspy.ChainOfThought`，觀察輸出多出 `reasoning` 欄位。這個對照能一次建立「宣告 vs 策略」的心智模型[^mod]。

---

## 7. 什麼情況不該用 DSPy

多篇第三方指南都提醒，DSPy 並非萬用[^dataasp][^devto][^pyres][^myeng]：

- **無法評分輸出**：沒有可用的 metric，最佳化器無從下手[^myeng]。
- **問題已被單一穩定提示解決**：引入 DSPy 只增加複雜度[^pyres]。
- **主觀創作品質**（如自由創作）難以量化[^myeng]。
- **樣本數過少**（例如少於約 20 個範例）[^myeng]。
- **還在快速原型階段**：DSPy 的價值在於系統化與可重編譯，原型階段可能拖慢速度[^myeng]。
- **模型本身能力不足**：DSPy「讓有能力的模型變可靠」，無法「讓沒能力的模型變有能力」[^dataasp]。

---

## 8. 資料來源可信度反思

- **一級來源（高可信）**：官方 GitHub repo 的 README、官方文件站 dspy.ai、arXiv 論文、以及 GitHub API 的專案統計。這些為專案維護者直接發布，且統計數據（星數、fork 數）由 API 取得，最可靠[^repo][^site][^paper][^ghapi]。
- **二級來源（中可信）**：第三方教學與部落格（DEV.to、DZone、Towards Data Science、Pype 等）。它們對「心智模型」與「先備知識」的整理最有價值，但部分文章可能由 AI 輔助撰寫、日期或細節可能有誤，且不同文章對同一概念的說法不完全一致[^devto][^dzone][^pype][^tds]。
- **時效性**：DSPy 迭代極快（官方 repo 於 2026-12-09 仍有推送[^ghapi]）。特定 API 名稱、模組與最佳化器可能隨版本變動，實作時應以官方文件為準。
- **未經查證處**：部分第三方來源所提及的具體模型名稱、成本數字與效能百分比，本報告未逐一回溯原始實驗，僅作為趨勢性參考，不應視為精確事實。

---

## 9. 參考文獻

[^repo]: Stanford NLP. (n.d.). *DSPy: The framework for programming—not prompting—language models*. GitHub. Retrieved 2026-12-10, from https://github.com/stanfordnlp/dspy

[^ghapi]: GitHub. (n.d.). *stanfordnlp/dspy* [Data file]. Retrieved 2026-12-10, from https://api.github.com/repos/stanfordnlp/dspy

[^site]: DSPy. (n.d.). *DSPy: Program, don't prompt, your LLMs*. Retrieved 2026-12-10, from https://dspy.ai/

[^pdp]: DSPy. (n.d.). *Program, don't prompt*. Retrieved 2026-12-10, from https://dspy.ai/current/getting-started/program-dont-prompt/

[^first]: DSPy. (n.d.). *Your first program*. Retrieved 2026-12-10, from https://dspy.ai/current/getting-started/first-program/

[^inst]: DSPy. (n.d.). *Installation*. Retrieved 2026-12-10, from https://dspy.ai/current/getting-started/installation/

[^sig]: DSPy. (n.d.). *Signatures in depth*. Retrieved 2026-12-10, from https://dspy.ai/current/diving-deeper/signatures-in-depth/

[^mod]: DSPy. (n.d.). *Modules: Composing your own*. Retrieved 2026-12-10, from https://dspy.ai/current/diving-deeper/modules/

[^adp]: DSPy. (n.d.). *Adapters: How signatures become prompts*. Retrieved 2026-12-10, from https://dspy.ai/current/diving-deeper/adapters/

[^opt]: DSPy. (n.d.). *Optimizers: Choosing one*. Retrieved 2026-12-10, from https://dspy.ai/current/diving-deeper/choosing-an-optimizer/

[^met]: DSPy. (n.d.). *Metrics and evaluation*. Retrieved 2026-12-10, from https://dspy.ai/current/diving-deeper/metrics-and-evaluation/

[^gepa]: DSPy. (n.d.). *GEPA optimization*. Retrieved 2026-12-10, from https://dspy.ai/current/getting-started/gepa-optimization/

[^paper]: Khattab, O., Singhvi, A., Maheshwari, P., Zhang, Z., Santhanam, K., Vardhamanan, S., Haq, S., Sharma, A., Joshi, T. T., Moazam, H., Miller, H., Zaharia, M., & Potts, C. (2023). *DSPy: Compiling declarative language model calls into self-improving pipelines*. arXiv. Retrieved 2026-12-10, from https://arxiv.org/abs/2310.03714

[^dsp]: Khattab, O., Santhanam, K., Li, X. L., Hall, D., Liang, P., Potts, C., & Zaharia, M. (2022). *Demonstrate-search-predict: Composing retrieval and language models for knowledge-intensive NLP*. arXiv. Retrieved 2026-12-10, from https://arxiv.org/abs/2212.14024

[^gepapa]: Agrawal, L. A., Tan, S., Soylu, D., Ziems, N., Khare, R., Opsahl-Ong, K., Singhvi, A., Shandilya, H., Ryan, M. J., Jiang, M., Potts, C., Sen, K., Dimakis, A. G., Stoica, I., Klein, D., Zaharia, M., & Khattab, O. (2025). *GEPA: Reflective prompt evolution can outperform reinforcement learning*. arXiv. Retrieved 2026-12-10, from https://arxiv.org/abs/2507.19457

[^devto]: kyryl. (2026, November 17). *DSPy, explained for backend engineers: Signatures, optimizers, and GEPA vs MIPROv2*. DEV Community. Retrieved 2026-12-10, from https://dev.to/code_with_kyryl/dspy-explained-for-backend-engineers-signatures-optimizers-and-gepa-vs-miprov2-4jla

[^dataasp]: DataAspirant. (2026). *DSPy explained: Program your LLMs, not prompt them*. Retrieved 2026-12-10, from https://dataaspirant.com/blog/dspy-explained/

[^pyres]: PythonResources. (2026, November 14). *DSPy explained: Programming, not prompting, language models*. Retrieved 2026-12-10, from https://pythonresources.com/guides/dspy-explained/

[^myeng]: MyEngineeringPath. (2026, March). *DSPy framework — Programmatic prompt optimization (2026)*. Retrieved 2026-12-10, from https://myengineeringpath.dev/tools/dspy-guide/

[^dzone]: Machupalli, V. (2025, August 11). *DSPy framework: A comprehensive technical guide*. DZone. Retrieved 2026-12-10, from https://dzone.com/articles/dspy-framework-technical-guide

[^pype]: Agrawal, D. (2025, January 20). *DSPy 101*. Pype Blog. Retrieved 2026-12-10, from https://pype.substack.com/p/dspy-101

[^tds]: Towards Data Science. (2025). *Programming, not prompting: A hands-on guide to DSPy*. Retrieved 2026-12-10, from https://towardsdatascience.com/programming-not-prompting-a-hands-on-guide-to-dspy/
