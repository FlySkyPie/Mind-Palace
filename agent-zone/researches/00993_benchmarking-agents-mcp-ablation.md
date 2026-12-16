# 如何對 Agent 做 Benchmark：以「固定 LLM、固定 Harness，量測特定 MCP 對表現與 Token 用量的影響」為例

## 摘要

「比較兩個 agent 誰比較強」是排行榜問題；「某個 MCP server 到底有沒有幫上忙」是**因果推論問題**。本文回答後者：當 LLM 與 harness 都固定不動，只切換「有沒有接上某個 MCP server」時，該如何設計實驗、該量哪些指標、該用什麼統計方法判斷差異是否真實。全文以可操作的方式給出一套 A/B（開／關）實驗流程，並盤點現有 agent benchmark 與 MCP 專屬 benchmark 可作為任務來源的選項。

核心結論先講：**目前沒有任何一篇公開發表的研究，是在嚴格固定 LLM 與 harness 的條件下，只切換一個 MCP server 並回報成功率與 token 差**——這正是本文要補的方法論缺口。最接近的是受控的「工具數量／工具呈現方式」消融實驗，以及各家 harness 對照研究[^rutgers][^ragmcp][^bor][^deepswe]。

---

## 1. 為什麼 agent 的 benchmark 特別難

### 1.1 分數把 model、harness、environment 混在一起

一個 agent 的實測分數，本質上是**系統分數**，而不是模型分數。它至少由四層組成[^misaligned]：

| 層級 | 內容 | 例子 |
|---|---|---|
| Model | 背後 LLM 與版本 | `claude-sonnet-4.6`、`gpt-5.5` |
| Harness | 代理迴圈、提示、工具呼叫格式 | mini-swe-agent、Claude Code、Codex CLI |
| Context | 系統提示、工具 schema、記憶、壓縮策略 | 系統提示、MCP 工具定義 |
| Environment | 執行沙箱、網路、資料庫初始狀態 | Docker 容器、初始 DB state |

同一顆模型換 harness，分數可以差一個數量級。SWE-bench Lite 上 GPT-4 的成績從早期 RAG scaffold 的 **2.7%** 到 CodeR scaffold 的 **28.3%**，**10 倍差距純粹來自 scaffold**[^swescaffold]。這表示：任何沒有把 harness 固定的比較，都無法歸因。

### 1.2 Harness 本身就是一個巨大的混淆變項

DeepSWE 的受控實驗把「harness」當成自變項：同一批 SWE-Bench Pro 任務，分別用研究單位的極簡 harness（mini-swe-agent）與各模型原生 harness 跑[^deepswe]。

| 模型 | mini-swe-agent 通過率 | 原生 harness 通過率 | 原生 harness |
|---|---|---|---|
| claude-opus-4.7 | 50% | 40% | Claude Code |
| gpt-5.5 | 40% | 40% | Codex CLI |
| gemini-3.1-pro | 40% | 20% | Gemini CLI |

結論是：**極簡 harness 追平甚至超越原生 harness**[^deepswe]。這對「量測 MCP 是否有用」的啟示是：如果 harness 沒有被釘死，MCP 帶來的差異會被 harness 差異淹沒。

### 1.3 驗證器（verifier）本身會錯

基準的「對／錯」判定並非 ground truth。SWE-Bench Pro 的驗證器約有 **8.5% 偽陽性與 24% 偽陰性**，也就是接近三分之一的判定是錯的[^deepswe]。若你的實驗用一個不可靠的驗證器，任何小於這個雜訊的差異都不可信。

---

## 2. 現有可用的 Agent Benchmark 盤點

### 2.1 通用 agent benchmark

| 基準 | 量什麼 | 任務規模 | 文獻 |
|---|---|---|---|
| SWE-bench | 解決真實 GitHub issue、改動 repo | 2,294 | [^swbench] |
| SWE-bench Verified | 人工驗證過的 500 題子集 | 500 | [^swescaffold] |
| Terminal-Bench 2.0 | 終端機內長流程任務（89 題） | 89 | [^terminalbench] |
| τ-bench / τ²-bench | 工具—代理—使用者三方互動、規則遵循 | 動態產生 | [^taubench][^tau2] |
| GAIA | 需要推理、多模態、瀏覽、工具使用的真實問題 | 466 | [^gaia] |
| AgentBench | 8 個互動環境的決策能力 | 8 環境 | [^agentbench] |
| WebArena | 四個真實網站的網頁任務 | 812 | [^webarena] |
| OSWorld | 真實作業系統上的電腦操作任務 | 369 | [^osworld] |
| BrowseComp | 瀏覽代理找冷門糾纏資訊 | 1,266 | [^browsecomp] |

其中對「MCP 是否有用」最相關的是 **Terminal-Bench** 與 **τ-bench**：前者環境封閉可重現，後者可用資料庫終態自動判定成敗[^taubench][^terminalbench]。

### 2.2 MCP 專屬 benchmark

| 基準 | 機構 | 任務/工具規模 | 量什麼 | 文獻 |
|---|---|---|---|---|
| MCP-Universe | Salesforce | 11 個真實 MCP server、6 領域 | 執行式評分（格式／靜態／動態真值） | [^mcpuniverse] |
| MCPMark | UIUC 等 | 127 題、完整 CRUD | pass@1 與 pass^4 | [^mcpmark] |
| MCP-Bench | Accenture | 28 個 server、250 工具 | 工具層／軌跡層／任務完成 | [^mcpbench] |
| MCPEval | Salesforce | 自動生成任務與 deep eval | 標準化指標、原生工具整合 | [^mcpeval] |
| MCP-RADAR | 西安交大等 | 507 題、6 領域 | 答案正確性＋操作正確性＋資源效率 | [^mcpradar] |

這些基準回答的是「哪顆模型擅長用 MCP」，不是「某個特定 MCP server 值不值得接」，但它們的任務與評分器可直接回收為你 A/B 實驗的任務來源。

MCP-Universe 明確指出兩個關鍵現象[^mcpuniverse]：

> 隨互動步數增加，輸入 token 快速膨脹（long-context challenge）；且 agent 常不熟悉 MCP server 的精確用法（unknown-tools challenge）。

MCPMark 則顯示即使最強模型 `gpt-5-medium` 也只有 **52.56% pass@1、33.86% pass^4**，平均每題需 **16.2 個執行回合、17.4 次工具呼叫**[^mcpmark]。這種「高回合數」特性，正是 token 用量量測的價值所在。

---

## 3. 實驗設計：固定 LLM 與 Harness，只切換 MCP

### 3.1 設計原則

要回答「這個 MCP server 有沒有差」，必須是一個**成對（paired）的 A/B 實驗**：

- **A 條件（treatment）**：harness 接上目標 MCP server。
- **B 條件（control）**：一模一樣的 harness，但不接該 server（或以等效的 CLI/bash 工具替代）。
- 其餘一切完全相同：同一顆模型、同一版本、同一溫度、同一系統提示、同一容器映像、同一初始狀態。

```mermaid
flowchart TD
    T["任務集 (N 題)"] --> S{"逐題配對"}
    S --> A["A: harness + MCP"]
    S --> B["B: harness - MCP"]
    A --> RA["記錄成功/失敗<br/>input/output token<br/>tool calls, 回合數, 時間"]
    B --> RB["同上"]
    RA --> P["成對差分<br/>Δ成功, Δtoken"]
    RB --> P
    P --> ST["配對 SE / 95% CI<br/>power analysis"]
    ST --> C{"CI 不含 0 ?"}
    C -->|是| D1["差異顯著"]
    C -->|否| D2["無法判定<br/>需增 N 或降變異"]
```

### 3.2 必須釘死（pin）的東西

| 項目 | 做法 | 為什麼 |
|---|---|---|
| 模型版本 | 寫明完整版本字串 | 避免版本漂移造成的漂移 |
| 溫度／取樣 | 固定；能力評測常用 0 | 溫度是變異來源，不要靠調溫度降變異[^miller] |
| 系統提示 | 逐字固定，存檔 | harness 差異常來自提示 |
| Harness 程式碼 | 固定 commit hash | harness 即混淆變項[^deepswe] |
| 工具 schema | 兩條件下除目標 server 外完全一致 | 隔離變項 |
| 環境 | 同一容器映像、同一初始 DB/檔案狀態 | 環境可重現 |
| 執行順序 | A/B 隨機交錯，避免快取與限流影響 | 控制時間相關干擾 |

### 3.3 樣本數與檢定力

不要憑感覺決定「跑幾題」。Anthropic 的統計方法論文（Miller, 2024）給出檢定力公式[^miller]：

```
n = (z_{α/2} + z_β)² × (ω² + σ_A²/K_A + σ_B²/K_B) / δ²
其中 ω² = Var(x_A) + Var(x_B) - 2·Cov(x_A, x_B)
```

以「均勻難度、模型間相關 0.5」的合理設定估算，要在 80% 檢定力、5% 顯著水準下偵測 **3% 絕對差異**，大約需要 **969 題**[^miller]。這解釋了為何報告「差 2 分」卻沒附誤差線的比較，通常是無效的。

### 3.4 統計方法要點（Miller, 2024）

五個可直接套用的建議[^miller]：

1. **用中央極限定理算平均數標準誤**，二分類分數用 `SE = sqrt(s̄(1-s̄)/n)`，不需 bootstrap。
2. **題目成組出現時用 cluster-adjusted SE**。實測在 DROP 上叢集標準誤是天真標準誤的 **3 倍**；不校正會得到過窄（過度樂觀）的信賴區間。
3. **降變異用「重複取樣 K 次」或「用 next-token 機率」**，但**不要調溫度**（可能反而放大變異或引入偏誤）。
4. **比較兩個條件時，用題目層級的成對差分**。相關性 0.5 時，成對分析可降低約三分之一的估計變異。
5. **事前做檢定力分析**，判斷這個基準（或子抽樣）是否有能力檢定你想檢定的假設。

另外，Miller 明確指出「取最高分者獲勝」的表格讀法可能誤導：某範例中三個基準看似有差，配對分析後只有一個差異達到顯著[^miller]。

### 3.5 pass@k 與 pass^k：一次成功 vs 每次都成功

- **pass@k**（Chen et al., 2021）：k 次取樣中至少一次成功，無偏估計式[^passk]：

```
pass@k = E[ 1 - C(n-c, k) / C(n, k) ]
```

- **pass^k**：k 次都必須成功，用於可靠性／安全關鍵場景。τ-bench 即採用此指標，發現 `gpt-4o` 在零售域 **pass^8 < 25%**，遠低於單次的 <50% 成功率[^taubench]。

對 MCP A/B 而言，**兩者都要報**：MCP 可能提高「偶爾成功」率卻不改善「穩定成功」率。

---

## 4. 該量哪些指標

單看成功率會錯過 MCP 的真正成本。建議同時量測：

```mermaid
mindmap
  root((Agent 指標))
    成效
      pass@1
      pass^k
      任務完成率
    成本
      input tokens
      output tokens
      total tokens
      每完成任務 token
      API 費用
    行為
      工具呼叫次數
      回合數
      失敗工具呼叫
      錯誤迴圈次數
    時間
      端到端延遲
      每步延遲
    MCP 專屬
      工具 schema token 開銷
      C/P 比
      token 隨步數成長曲線
```

其中與 MCP 最相關的兩個：

- **工具 schema 的固定開銷**：MCP 工具的 JSON schema 會在每一輪被塞進 context。單一工具定義約 100–500 token；一個 10–15 工具的 server 每輪約 1,500–4,000 token；多 server 疊加可吃掉數萬 token[^codeexec][^writingtools]。
- **C/P（completion-to-prompt）比**：Rutgers 的實測研究指出，MCP 互動的 C/P 比遠低於一般聊天，Claude 3.7 Sonnet 從一般用途的 2.1% 掉到 **0.9%**，Gemini 2.0 Flash 從 9.9% 掉到 **0.18%**——也就是絕大多數付費 token 花在**餵 context 而非產生內容**[^rutgers]。同一研究也發現 **prompt 大小隨啟用工具數近乎線性成長**，且**錯誤迴圈會讓 token 失控暴增**[^rutgers]。

---

## 5. 現有針對「MCP 對表現與 token 影響」的實證數據

嚴格「單一 MCP server 開／關」的受控實驗從缺，但有幾組高度相關的受控結果可作為先驗與方法範本。

### 5.1 工具數量與選擇正確率：先升後崩

Meta 的 BoR 研究把「給 agent 看幾個工具」當成被評估對象，在三套工具選擇基準上實驗[^bor]：

| 設定 | 選擇正確率 | 平均呈現工具數 |
|---|---|---|
| 固定呈現 5 個 | 87.1% | 5 |
| 自適應（BoR） | **93.1%** | 2.2 |
| 固定 5 個（中等難題） | 60.9% | 5 |
| 自適應（中等難題） | **76.8%** | 2.2 |

在 BFCL（370 工具）上，自適應策略用平均 **7 個**工具就達到顯示 **50 個**工具覆蓋率的 90.3% vs 90.8%[^bor]。這意味著**在 context 裡多塞工具會反過來傷害選擇正確率**——直接支持「MCP 工具是成本也可能拖累表現」的假設。

### 5.2 檢索式工具選擇：三倍正確率、過半 token 減量

RAG-MCP 用語意檢索先挑相關工具再交給 LLM，在含 MCP 壓力測試的基準上把工具選擇正確率從 **13.62% 提升到 43.13%**，prompt token **減少超過 50%**[^ragmcp]。這是「控制 context 中工具數量」的價值證據。

### 5.3 把 MCP 當 code API：98.7% token 減量

Anthropic 的工程文章提出用「把 MCP server 呈現成檔案系統中的程式模組、按需載入」取代「一次載入全部工具定義」，宣稱 token 用量從 **150,000 降到 2,000**，即 **98.7% 的節省**[^codeexec]。文章同時指出：工具定義會讓 context 爆掉，中間結果（例如 2 小時的會議逐字稿約 50,000 token）也會重複付費[^codeexec]。

> 注意：這是**廠商自家工程部落格**，數字來自其內部設定，尚無同儕審查的對照實驗可完全復現，引用時宜視為「方向性證據」而非定論。

### 5.4 工具描述寫得好，可以同時省呼叫又保正確率

Anthropic 的工具設計文章建議用「產生評測任務 → 跑簡單 agent 迴圈 → 量 runtime／工具呼叫數／token 消耗／工具錯誤」的流程來迭代工具設計，並提到 Claude Code 預設把單次工具回應限制在 **25,000 token**，且「concise」回應（72 token）與「detailed」回應（206 token）差了近三倍[^writingtools]。文章亦展示 Claude 最佳化的 Slack MCP server 在留出測試集上勝過人類撰寫版本[^writingtools]。

### 5.5 ACI 消融：介面設計能帶來兩位數百分點差距

SWE-agent 的消融（SWE-bench Lite，GPT-4 Turbo，基準 18.0%）顯示介面設計的影響量級[^sweagent]：

| 變體 | 通過率 | 相對基準 |
|---|---|---|
| 完整 ACI | 18.0% | — |
| 有 lint 的編輯器 | 18.0% | — |
| 無 lint 的編輯器 | 15.0% | −3.0 |
| 無編輯器（改用 shell 編輯） | 10.3% | −7.7 |
| 摘要式搜尋 | 18.0% | — |
| 逐筆迭代搜尋 | 12.0% | −6.0 |
| 無搜尋 | 15.7% | −2.3 |

**迭代式搜尋（逐筆回傳）甚至比完全沒有搜尋工具還糟**，因為 agent 會把 context 耗盡在點開每個結果[^sweagent]。這對 MCP 的意涵很直接：**工具回傳的粒度與格式，比工具有沒有存在更關鍵**。

---

## 6. 一套可操作的最小實驗流程

```mermaid
flowchart LR
    R1["1. 選題<br/>Terminal-Bench / τ-bench<br/>或自建題"] --> R2["2. 釘死變項<br/>model, harness, prompt, 容器"]
    R2 --> R3["3. 建 A/B<br/>MCP on/off 或 MCP vs CLI"]
    R3 --> R4["4. 事前檢定力<br/>算需要題數 N"]
    R4 --> R5["5. 隨機交錯執行<br/>每題多次、固定 seed"]
    R5 --> R6["6. 收集<br/>成功/token/呼叫/時間"]
    R6 --> R7["7. 成對分析<br/>Δ + 95% CI + 檢定"]
    R7 --> R8["8. 報告<br/>含誤差線與原始軌跡"]
```

逐步說明：

1. **選題**。優先用可自動判定終態、環境可重現、且已有人回報分數的基準，例如 Terminal-Bench（封閉容器）或 τ-bench（DB 終態比對）[^terminalbench][^taubench]。題數先依 §3.3 的公式估算。
2. **釘死變項**（§3.2 表格逐項）。把 harness 與提示存成 commit 可追溯的版本。
3. **建 A/B**。最小版本是「同一 harness，MCP server 開／關」；更公平的對照是「MCP tool vs 等效 CLI/bash 指令」，因為後者沒有 schema 開銷，能分離「功能」與「格式成本」兩種效果[^codeexec]。
4. **事前檢定力**。算 N，避免跑完才發現檢定不出差異。
5. **隨機交錯、重複執行**。每題在每個條件跑 K 次，A/B 順序隨機，降低快取與限流造成的時間相關雜訊。
6. **收集指標**（§4）。至少要有：pass@1、pass^k、input/output/total token、工具呼叫數、回合數、失敗工具呼叫數、端到端延遲。
7. **成對分析**。以題為單位計算 `Δ = s_A − s_B`，用配對標準誤（必要時再加叢集校正）算 95% CI；CI 不含 0 才算有差異[^miller]。
8. **報告**。附上誤差線、信賴區間、樣本數 K 與 n、模型與 harness 的完整版本、以及原始軌跡（便於他人檢查失敗模式）。

---

## 7. 常見陷阱

| 陷阱 | 後果 | 對策 |
|---|---|---|
| 只跑一次 | 把雜訊當成效應 | 重複執行 + 信賴區間[^miller] |
| 只看成功率 | 忽略 token/成本暴增 | 同時報 token 與成本[^rutgers] |
| 沒固定 harness | 差異歸因錯誤（可達 10 倍） | 固定 harness commit[^swescaffold][^deepswe] |
| 系統提示不一致 | 把提示效果誤認為 MCP 效果 | 逐字固定提示 |
| 題目叢集未校正 | 信賴區間過窄、偽顯著 | 叢集標準誤[^miller] |
| 驗證器不可靠 | 三分之一的判定可能是錯的 | 先稽核驗證器[^deepswe] |
| 工具回傳太肥 | context 被吃光、成功率反降 | 分頁／截斷／concise 模式[^writingtools][^sweagent] |
| 訓練資料污染 | 分數虛高 | 用新題、檢查重疊[^misaligned] |
| 用排行榜心態讀結果 | 「最高分」不是「顯著較高」 | 配對分析[^miller] |

---

## 8. 結論

要判斷「特定 MCP 對 agent 表現與 token 用量的影響」，正確的框架不是排行榜，而是**受控的成對 A/B 實驗**：固定模型與 harness、逐字固定提示與環境、只切換 MCP、以題為單位成對比較、並對 token 與成本一併做統計推論。現有文獻雖然沒有直接的同型實驗，但已提供充分的方法積木——受控的 harness 對照研究證明 harness 影響可達十倍[^swescaffold]、工具數量與呈現方式會同時改變正確率與 token[^bor][^ragmcp][^codeexec]、以及一套可直接套用的評估統計方法[^miller]。把這些積木組起來，就是本文所述的流程。

---

## 參考文獻

[^agentbench]: Liu, X., Yu, H., Zhang, H., Xu, Y., Lei, X., Lai, H., Gu, Y., Ding, H., Men, K., Yang, K., Zhang, S., Deng, X., Zeng, A., Du, Z., Zhang, C., Shen, S., Zhang, T., Su, Y., Sun, H., Huang, M., Dong, Y., & Tang, J. (2023). *AgentBench: Evaluating LLMs as agents*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2308.03688

[^bor]: Repantis, V., Gawde, A., Singh, H., & Blackwell, J. II. (2026). *How many tools should an LLM agent see? A chance-corrected answer*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2605.24660

[^browsecomp]: Wei, J., Sun, Z., Papay, S., McKinney, S., Han, J., Fulford, I., Chung, H. W., Passos, A. T., Fedus, W., & Glaese, A. (2025). *BrowseComp: A simple yet challenging benchmark for browsing agents*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2504.12516

[^buildingagents]: Anthropic. (2024, December). *Building effective AI agents*. Retrieved 2026-12-11, from https://www.anthropic.com/engineering/building-effective-agents

[^codeexec]: Jones, A., & Kelly, C. (2025). *Code execution with MCP for efficient agents*. Anthropic. Retrieved 2026-12-11, from https://www.anthropic.com/engineering/code-execution-with-mcp

[^deepswe]: DeepSWE. (n.d.). *DeepSWE: Measuring frontier coding agents*. Retrieved 2026-12-11, from https://deepswe.datacurve.ai/blog/deepswe

[^gaia]: Mialon, G., Fourrier, C., Swift, C., Wolf, T., LeCun, Y., & Scialom, T. (2023). *GAIA: A benchmark for general AI assistants*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2311.12983

[^mcpbench]: Wang, Z., Chang, Q., Patel, H., Biju, S., Wu, C.-E., Liu, Q., Ding, A., Rezazadeh, A., Shah, A., Bao, Y., & Siow, E. (2025). *MCP-Bench: Benchmarking tool-using LLM agents with complex real-world tasks via MCP servers*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2508.20453

[^mcpeval]: Liu, Z., Qiu, J., Wang, S., Zhang, J., Liu, Z., Ram, R., Chen, H., Yao, W., Heinecke, S., Savarese, S., Wang, H., & Xiong, C. (2025). *MCPEval: Automatic MCP-based deep evaluation for AI agent models*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2507.12806

[^mcpmark]: Wu, Z., Liu, X., Zhang, X., Chen, L., Meng, F., Du, L., Zhao, Y., Zhang, F., Ye, Y., Wang, J., Wang, Z., Ni, J., Yang, Y., Xu, A., & Shieh, M. Q. (2025). *MCPMark: A benchmark for stress-testing realistic and comprehensive MCP use*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2509.24002

[^mcpradar]: Gao, X., Xie, S., Zhai, J., Ma, S., & Shen, C. (2025). *MCP-RADAR: A multi-dimensional benchmark for evaluating tool use capabilities in large language models*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2505.16700

[^mcpuniverse]: Luo, Z., Shen, Z., Yang, W., Zhao, Z., Jwalapuram, P., Saha, A., Sahoo, D., Savarese, S., Xiong, C., & Li, J. (2025). *MCP-Universe: Benchmarking large language models with real-world Model Context Protocol servers*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2508.14704

[^miller]: Miller, E. (2024). *Adding error bars to evals: A statistical approach to language model evaluations*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2411.00640

[^misaligned]: Gorinova, M. I., Baker, M., Heineike, A., Shaposhnikov, M., Willoughby, R., & Knox, D. (2026). *Position: Coding benchmarks are misaligned with agentic software engineering*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2606.17799

[^osworld]: Xie, T., Zhang, D., Chen, J., Li, X., Zhao, S., Cao, R., Hua, T. J., Cheng, Z., Shin, D., Lei, F., Liu, Y., Xu, Y., Zhou, S., Savarese, S., Xiong, C., Zhong, V., & Yu, T. (2024). *OSWorld: Benchmarking multimodal agents for open-ended tasks in real computer environments*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2404.07972

[^passk]: Chen, M., Tworek, J., Jun, H., Yuan, Q., Pinto, H. P. de O., Kaplan, J., Edwards, H., Burda, Y., Joseph, N., Brockman, G., Ray, A., Puri, R., Krueger, G., Petrov, M., Khlaaf, H., Sastry, G., Mishkin, P., Chan, B., Gray, S., Ryder, N., Pavlov, M., Power, A., Kaiser, L., Bavarian, M., Winter, C., Tillet, P., Such, F. P., Cummings, D., Plappert, M., Chantzis, F., Barnes, E., Herbert-Voss, A., Guss, W. H., Nichol, A., Paino, A., Tezak, N., Tang, J., Babuschkin, I., Balaji, S., Jain, S., Saunders, W., Hesse, C., Carr, A. N., Leike, J., Achiam, J., Misra, V., Morikawa, E., Radford, A., Knight, M., Brundage, M., Murati, M., Mayer, K., Welinder, P., McGrew, B., Amodei, D., McCandlish, S., Sutskever, I., & Zaremba, W. (2021). *Evaluating large language models trained on code*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2107.03374

[^ragmcp]: Gan, T., & Sun, Q. (2025). *RAG-MCP: Mitigating prompt bloat in LLM tool selection via retrieval-augmented generation*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2505.03275

[^rutgers]: Ding, Z., Zhu, M., & Liu, Y. (2025). *Network and systems performance characterization of MCP-enabled LLM agents*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2511.07426

[^sweagent]: Yang, J., Jimenez, C. E., Wettig, A., Lieret, K., Yao, S., Narasimhan, K., & Press, O. (2024). *SWE-agent: Agent-computer interfaces enable automated software engineering*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2405.15793

[^swbench]: Jimenez, C. E., Yang, J., Wettig, A., Yao, S., Pei, K., Press, O., & Narasimhan, K. (2023). *SWE-bench: Can language models resolve real-world GitHub issues?* arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2310.06770

[^swescaffold]: OpenAI. (2024, August). *Introducing SWE-bench Verified*. Retrieved 2026-12-11, from https://openai.com/index/introducing-swe-bench-verified/

[^tau2]: Barres, V., Dong, H., Ray, S., Si, X., & Narasimhan, K. (2025). *τ²-Bench: Evaluating conversational agents in a dual-control environment*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2506.07982

[^taubench]: Yao, S., Shinn, N., Razavi, P., & Narasimhan, K. (2024). *τ-bench: A benchmark for tool-agent-user interaction in real-world domains*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2406.12045

[^terminalbench]: Merrill, M. A., Shaw, A. G., Carlini, N., Li, B., Raj, H., Bercovich, I., Shi, L., Shin, J. Y., Walshe, T., Buchanan, E. K., Shen, J., Ye, G., Lin, H., Poulos, J., & Wang, M. (2026). *Terminal-Bench: Benchmarking agents on hard, realistic tasks in command line interfaces*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2601.11868

[^webarena]: Zhou, S., Xu, F. F., Zhu, H., Zhou, X., Lo, R., Sridhar, A., Cheng, X., Ou, T., Bisk, Y., Fried, D., Alon, U., & Neubig, G. (2023). *WebArena: A realistic web environment for building autonomous agents*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2307.13854

[^writingtools]: Anthropic. (n.d.). *Writing effective tools for AI agents*. Retrieved 2026-12-11, from https://www.anthropic.com/engineering/writing-tools-for-agents
