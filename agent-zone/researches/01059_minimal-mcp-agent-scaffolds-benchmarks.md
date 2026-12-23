# 以工具呼叫（MCP）為核心的 Agent Scaffold 與評測生態調查

> 檢索日期：2026-12-23  
> 研究問題：mini-swe-agent 以 Bash 作為唯一操作介面，是否也存在專門針對工具（MCP）進行 benchmark 的 Agent scaffold，可視為「MCP 版的 mini-swe-agent」？

## 摘要

截至 2026 年底，**沒有找到一個被廣泛採用、名稱或定位明確等同於「mini-swe-agent for MCP」的單一專案**。不過，MCP 生態中已出現數個專門評測工具使用能力的 benchmark，其內部都附帶一個可重用的 agent harness；其中 **MCPMark** 最接近 mini-swe-agent 的精神：它使用一個「minimal agent framework」，以純粹的 tool-calling loop 驅動模型呼叫 MCP 工具，並以可程式化驗證器檢查任務是否完成[^mcpmark-paper][^mcpmark-repo]。

若目標是「拿一個極簡 scaffold 來公平比較模型或 agent framework 的 MCP 工具使用能力」，可優先考慮：

- **MCPMark**：最小的 tool-calling loop、127 個任務、5 種 MCP 服務、附自動驗證腳本[^mcpmark-paper][^mcpmark-repo]。
- **MCP-Bench**：28 個真實 MCP 伺服器、250 個工具，使用簡單多輪 tool-calling 迴圈評估工具選擇、參數控制、規劃與任務完成[^mcpbench-paper][^mcpbench-repo]。
- **MCP-Universe**：提供 ReAct、Function Call 與 Agent Track，可直接比較不同 agent 框架；但它本身是較完整的評測框架，不是極簡 scaffold[^mcpuniverse-paper][^mcpuniverse-repo]。
- **Hugging Face Tiny Agents**：若只要「極簡 MCP agent loop」而非 benchmark，JS 版約 50 行、Python 版約 70 行，是最接近「mini-swe-agent 精神」的教學型實作[^tiny-js][^tiny-py]。

## 問題界定：mini-swe-agent 與 MCP agent 的差異

mini-swe-agent 的核心設計是「只給模型 Bash」：它不依賴模型原生的 tool-calling 介面，而是把每個動作都當成 shell 指令執行，核心 agent 類別約 100 行 Python，並在 SWE-bench Verified 上達到超過 74% 的成績[^miniswe]。這種設計的優點是模型無關、狀態簡單、幾乎沒有自訂工具 schema。

MCP 的評測問題不同。MCP 伺服器提供的是**有 schema 的結構化工具**，通常涉及工具探索、多伺服器路由、參數組合、認證、外部副作用與多輪狀態；因此「只給 Bash」無法直接測試 MCP 工具選擇與參數正確性。MCP benchmark 的 scaffold 通常必須：

1. 以 MCP client 連線到一個或多個 MCP servers；
2. 取得 `tools/list` 並轉成模型可用的工具描述；
3. 在 tool-calling loop 中執行 `tools/call`；
4. 記錄軌跡，並以規則、狀態檢查或 LLM-as-a-Judge 評分。

```mermaid
flowchart TD
    A["mini-swe-agent 式 scaffold"] --> B{"操作介面"}
    B -->|"Bash only"| C["SWE-bench 類任務"]
    B -->|"MCP tools/list + tools/call"| D["MCP benchmark 類任務"]
    D --> E["最小 tool-calling loop"]
    D --> F["多 agent / workflow 框架"]
    E --> E1["MCPMark"]
    E --> E2["MCP-Bench"]
    E --> E3["MCPToolBench++"]
    F --> F1["MCP-Universe"]
    F --> F2["LiveMCPBench MCP Copilot"]
    F --> F3["MCPAgentBench AutoGen sandbox"]
```

## 專門針對 MCP 的 benchmark 與其 agent scaffold

### MCPMark：最接近「極簡 MCP scaffold」的選項

MCPMark 由 EVAL SYS 與 NUS TRAIL、LobeHub 等合作提出，論文標題為 *MCPMark: A Benchmark for Stress-Testing Realistic and Comprehensive MCP Use*，於 2025-09-28 投稿[^mcpmark-paper]。官方網站與 GitHub 將其定位為 MCP 壓力測試 benchmark，覆蓋 Notion、GitHub、Filesystem、Postgres、Playwright 等服務，提供 127 個任務，每個任務包含初始狀態、`description.md` 與自動化 `verify.py`[^mcpmark-repo][^mcpmark-site]。

其 agent scaffold 是內建的 `MCPMarkAgent`，另有 ReAct 模式可選；核心流程是：

1. 啟動 stdio 或 HTTP MCP server；
2. 呼叫 `list_tools()` 取得工具；
3. 將工具轉成 Anthropic 或 OpenAI function-calling 格式；
4. 執行最多 100 回合的 tool-calling loop；
5. 以 `verify.py` 檢查最終環境狀態。

論文明確將其評測設定描述為「a minimal agent framework operating in a tool-calling loop」，並指出最強模型在 pass@1 約 52.56%，平均需要 16.2 個執行回合與 17.4 次工具呼叫[^mcpmark-paper]。GitHub 擷取當日約 479 顆星，Apache 2.0 授權[^mcpmark-repo]。

**評價**：若你要找的是「MCP 版的 mini-swe-agent」，MCPMark 是目前最接近的公開選項，因為它同時提供（a）極簡 tool-calling scaffold、（b）標準化任務、（c）可重現的自動驗證。不過其 scaffold 仍是針對 benchmark 設計的完整 runner，包含 auto-compaction、auto-resume 與 Docker 支援，並非像 mini-swe-agent 那樣刻意壓縮到單一檔案。

### MCP-Bench：多伺服器、多工具的真實任務評測

MCP-Bench 由 Accenture 提出，論文於 2025-08-28 投稿，使用 28 個 live MCP servers、約 250 個工具，涵蓋金融、旅遊、科學計算、學術搜尋等領域，並評估 20 個以上 LLM[^mcpbench-paper]。任務分為單伺服器、雙伺服器與三伺服器組合，要求模型從模糊指令中選擇工具、規劃多跳軌跡、協調跨工具流程。

其 GitHub 文件與程式結構顯示，agent 端使用 `agent/executor.py` 的多輪執行器，搭配重試邏輯與 MCP 連線管理；模型在 loop 中逐步呼叫工具並根據結果決定下一步[^mcpbench-repo]。評分包含四個面向：規則式 schema 理解、LLM 判斷的任務完成度、工具使用與規劃效率[^mcpbench-paper][^mcpbench-repo]。GitHub 擷取當日約 521 顆星，Apache 2.0 授權[^mcpbench-repo]。

**評價**：MCP-Bench 的 scaffold 比 MCPMark 更像「簡單 baseline」：沒有 reflection、memory 等進階機制，適合觀察模型在真實多工具場景下的原始能力。但它需要安裝多個外部 MCP server 與 API 金鑰，重現成本較高。

### MCP-Universe：可直接比較 agent framework 的評測框架

MCP-Universe 由 Salesforce AI Research 提出，論文於 2025-08-20 投稿，包含 6 個領域、11 個真實 MCP servers：位置導航、儲存庫管理、金融分析、3D 設計、瀏覽器自動化與網路搜尋[^mcpuniverse-paper]。其 GitHub 提供四層架構：application、orchestration、agent 與 foundation layer，內建 `BasicAgent`、`ReActAgent`、`FunctionCallAgent`、`ReflectionAgent`、`ClaudeCodeAgent` 等 agent 類型，並支援 workflow 組合[^mcpuniverse-repo]。

MCP-Universe 最具特色的設計是 **Agent Track**：除了比較 LLM 在 ReAct 或原生 function calling 下的表現，也直接評測完整 agent 系統（例如 Cursor Agent、OpenAI Agent SDK 等）[^mcpuniverse-paper][^mcpuniverse-repo]。論文指出，即便是 GPT-5 在整體成功率上也僅約 43.72%，且企業級 agent 如 Cursor 並未顯著優於標準 ReAct 框架[^mcpuniverse-paper]。

GitHub 擷取當日約 606 顆星，Apache 2.0 授權，最新版本為 v1.1.3（2026-03-25）[^mcpuniverse-repo]。

**評價**：MCP-Universe 不是 mini-swe-agent 式的極簡 scaffold，而是完整的 benchmark 與 agent 實驗框架。若你的問題是「哪個 agent scaffold 在 MCP 工具上更好」，它的 Agent Track 與可插拔 agent 介面最直接可用。

### MCPEval：自動生成任務與深度評估

MCPEval 由 Salesforce AI Research 提出，論文於 2025-07-17 投稿，目標是自動化 MCP 任務生成與 LLM agent 評估[^mcpeval-paper]。它包含 15 個以上的內建 MCP servers，流程涵蓋任務生成、任務驗證、依實際執行結果重新驗證任務描述、執行 agent、統計分析與 LLM 判斷；後者從澄清處理、上下文維持、工具使用效率、目標達成與回應品質等五個面向評分[^mcpeval-repo]。

GitHub 擷取當日約 155 顆星，Apache 2.0 授權；不過該倉庫已於 2026-12-10 標記為 archived（唯讀）[^mcpeval-repo]。

**評價**：MCPEval 的價值在於「自動產生任務」與多面向軌跡評估，而不是提供一個可直接套用到新 benchmark 的極簡 scaffold。若需要長期維護，需注意其已封存。

### LiveMCPBench：大規模工具檢索與組合

LiveMCPBench 由中國科學院 ICIP 團隊提出，論文於 2025-08-03 投稿，包含 95 個真實日常生活任務、70 個 MCP servers 與 527 個工具[^livemcp-paper]。其 baseline agent 稱為 **MCP Copilot**，具備工具檢索、抽象 API 與多工具組合能力；評測使用 LLM-as-a-Judge 的 LiveMCPEval 框架，直接檢查任務結果而非固定軌跡[^livemcp-paper][^livemcp-repo]。

GitHub 擷取當日約 106 顆星，Apache 2.0 授權[^livemcp-repo]。論文指出檢索錯誤幾乎占所有失敗的一半，顯示「從大量工具中找對工具」是主要瓶頸[^livemcp-paper]。

**評價**：LiveMCPBench 的 scaffold 不是極簡 loop，而是帶有 retrieval 層的 MCP Copilot；它更適合研究「海量工具環境下的檢索與組合」，而非純粹比較模型原始 tool-calling 能力。

### MCPToolBench++：大規模 MCP 工具呼叫資料集

MCPToolBench++ 由 Fan 等人提出，論文於 2025-08-11 投稿，建立在超過 4,000 個 MCP servers、超過 40 個類別的市集資料上，任務包含單步與多步工具呼叫[^mcptoolbench-paper]。其 repo 提供 marketplace client、`run.py` 與 `agent_loop`，將模型產生的 function call 路由到對應 MCP server，並以 pass@k、工具名稱正確率與參數正確率評估，部分參數以 AST 與 LLM-as-a-Judge 輔助判斷[^mcptoolbench-repo]。

GitHub 擷取當日約 46 顆星[^mcptoolbench-repo]。

**評價**：它的重點是「大規模、多領域的 MCP 工具使用資料」，scaffold 相對樸素，適合做模型工具呼叫能力的廣度測試；但星數與社群規模較小，文件與維護程度不如 MCPMark 或 MCP-Universe。

### MCPAgentBench：以干擾工具測試工具選擇

MCPAgentBench 由 Liu 等人提出，論文於 2025-12-31 投稿，包含 178 個任務與 141 個本地模擬 MCP servers[^mcpagentbench-paper]。其 sandbox 建構在 Microsoft AutoGen 上，對每個任務隨機抽樣干擾伺服器，要求 agent 在大量無關工具中選出正確工具；評分使用 TFS（Task Finish Score）與 TEFS（Task Efficiency Finish Score），前者忽略平行與循序差異，後者要求執行結構完全正確[^mcpagentbench-repo][^mcpagentbench-paper]。

GitHub 擷取當日約 10 顆星[^mcpagentbench-repo]。

**評價**：它專注於「工具選擇與干擾容忍度」，但 scaffold 綁定 AutoGen，且社群規模很小；較適合當作特定研究問題的參考，而非通用 scaffold。

### MCP-RADAR：早期 MCP 多維度 benchmark

MCP-RADAR 由 Gao 等人提出，論文於 2025-05-22 投稿，包含 507 個任務、6 個領域（數學、網路搜尋、郵件、行事曆、檔案管理、終端機）與 49 個工具，最多 10 輪互動；評估指標包含結果正確率（RA）、對話回合成功率（DTSR）與計算資源效率（CRE）[^mcpradar-paper]。論文將程式碼指向匿名審稿倉庫，未找到以 MCP-RADAR 為名的公開 GitHub 組織倉庫[^mcpradar-paper]。

**評價**：它提供了早期且多維度的 MCP 評測設計，但沒有公開、可持續維護的 scaffold 專案；較適合作為文獻背景。

## 非 benchmark 的輕量 MCP agent scaffold

如果你的需求不是「跑標準 benchmark」，而是「找一個像 mini-swe-agent 一樣小、可改的 MCP agent loop」，以下專案更接近：

- **Hugging Face Tiny Agents**：2025-04-25 的 JS 版示範「一個 MCP-powered agent 只要 50 行」，2025-05-23 的 Python 版約 70 行；核心就是 MCP client 加上一個 while loop[^tiny-js][^tiny-py]。這是最能體現 mini-swe-agent 極簡精神的 MCP 對應概念，但它本身不是 benchmark。
- **mcp-eval**：由 lastmile-ai 建立在 `mcp-agent` 之上，使用真實 agent 與 MCP server，透過 OpenTelemetry 追蹤工具呼叫，並提供 `Expect.tools`、`Expect.path`、`Expect.judge` 等斷言 API；適合測試 MCP server 與 CI 回歸，擷取當日約 42 顆星[^mcpeval-tool]。
- **mcp-agent**：lastmile-ai 的完整框架，實作多種 workflow pattern 與 MCP 整合，擷取當日約 8,600 顆星；功能完整但距離「極簡」較遠[^mcpa-agent]。
- **mozilla-ai/tinyagent**：以 any-llm 為基礎的極簡 agent 迴圈，支援 stdio、SSE、streamable HTTP MCP 工具與 OpenTelemetry，擷取當日約 47 顆星[^mozilla-tinyagent]。
- **albertvillanova/tinyagents**：提供 `TinyToolCallingAgent` 與 `TinyCodeAgent`，前者是一般 MCP 工具呼叫 agent，後者以 Python 程式碼解任務，擷取當日約 75 顆星[^albert-tinyagents]。

## 綜合比較與選型建議

```mermaid
flowchart LR
    Q["你的目標"] --> A["要公平比較 MCP 工具能力"]
    Q --> B["要比較不同 agent scaffold"]
    Q --> C["要測試自家 MCP server"]
    Q --> D["只要極簡可改的 MCP loop"]
    A --> A1["MCPMark 或 MCP-Bench"]
    B --> B1["MCP-Universe Agent Track"]
    C --> C1["mcp-eval 或 MCPEval"]
    D --> D1["Hugging Face Tiny Agents"]
```

- **要找「MCP 版 mini-swe-agent」**：先看 **MCPMark**。它的論文明確使用 minimal agent framework 與 tool-calling loop，且任務有自動驗證，最接近你要的定位[^mcpmark-paper]。
- **要評測多伺服器、多工具的真實任務**：選 **MCP-Bench** 或 **MCP-Universe**；前者偏簡單 tool-calling baseline，後者偏完整 agent framework 比較[^mcpbench-paper][^mcpuniverse-paper]。
- **要評測海量工具中的檢索與組合**：選 **LiveMCPBench**；其 MCP Copilot 已內建 retrieval 層[^livemcp-paper]。
- **要測試自家 MCP server 的正確性與 CI 回歸**：選 **mcp-eval**，因為它直接對 MCP server 執行真實 agent 測試，不需要先建立大型 benchmark[^mcpeval-tool]。
- **要自己寫一個極簡 harness**：以 **Hugging Face Tiny Agents** 的 50–70 行 loop 為起點，再接上 MCPMark 或 MCP-Bench 的任務集，通常比直接改造大型 benchmark runner 更可控[^tiny-js][^tiny-py]。

## 限制與來源反思

1. **星數為動態資料**：本報告中的 GitHub 星數皆為 2026-12-23 擷取值，僅供衡量社群規模參考，不宜視為品質保證[^mcpmark-repo][^mcpbench-repo][^mcpuniverse-repo][^mcpeval-repo][^livemcp-repo][^mcptoolbench-repo][^mcpagentbench-repo][^mcpeval-tool][^mcpa-agent][^mozilla-tinyagent][^albert-tinyagents]。
2. **多數為預印本**：MCPMark、MCP-Bench、MCP-Universe、MCPEval、LiveMCPBench、MCPToolBench++、MCP-RADAR 與 MCPAgentBench 均以 arXiv 預印本形式取得，部分雖標示投稿或 workshop 接受，仍應留意後續同儕審查與版本差異[^mcpmark-paper][^mcpbench-paper][^mcpuniverse-paper][^mcpeval-paper][^livemcp-paper][^mcptoolbench-paper][^mcpradar-paper][^mcpagentbench-paper]。
3. **「minimal」並非統一用語**：只有 MCPMark 論文明確以 minimal agent framework 描述其評測設定；其他專案多以「simple」「ReAct」或「baseline」描述，這代表「MCP 版 mini-swe-agent」目前仍是概念上的類比，而非已被標準化的產品類別[^mcpmark-paper][^mcpbench-paper][^mcpuniverse-paper]。
4. **評測可重現性差異大**：MCPMark 與 MCP-Bench 需要外部服務或 API 金鑰；MCPAgentBench 與 MCP-RADAR 使用較多模擬工具；MCPToolBench++ 依賴 marketplace 與多個第三方 server。選用時應先確認任務是否能在自己環境重現[^mcpmark-repo][^mcpbench-repo][^mcpagentbench-repo][^mcpradar-paper][^mcptoolbench-repo]。

## 參考文獻

[^miniswe]: SWE-agent. (n.d.). *mini-swe-agent* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/SWE-agent/mini-swe-agent

[^mcpmark-paper]: Wu, Z., Liu, X., Zhang, X., Chen, L., Meng, F., Du, L., Zhao, Y., Zhang, F., Ye, Y., Wang, J., Wang, Z., Ni, J., Yang, Y., Xu, A., & Shieh, M. Q. (2025). *MCPMark: A benchmark for stress-testing realistic and comprehensive MCP use* [Preprint]. arXiv. https://arxiv.org/abs/2509.24002

[^mcpmark-repo]: eval-sys. (n.d.). *mcpmark* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/eval-sys/mcpmark

[^mcpmark-site]: MCPMark. (n.d.). *MCPMark: A benchmark for stress-testing realistic and comprehensive MCP use*. Retrieved 2026-12-23, from https://mcpmark.ai

[^mcpbench-paper]: Wang, Z., Chang, Q., Patel, H., Biju, S., Wu, C.-E., Liu, Q., Ding, A., Rezazadeh, A., Shah, A., Bao, Y., & Siow, E. (2025). *MCP-Bench: Benchmarking tool-using LLM agents with complex real-world tasks via MCP servers* [Preprint]. arXiv. https://arxiv.org/abs/2508.20453

[^mcpbench-repo]: Accenture. (n.d.). *mcp-bench* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/Accenture/mcp-bench

[^mcpuniverse-paper]: Luo, Z., Shen, Z., Yang, W., Zhao, Z., Jwalapuram, P., Saha, A., Sahoo, D., Savarese, S., Xiong, C., & Li, J. (2025). *MCP-Universe: Benchmarking large language models with real-world Model Context Protocol servers* [Preprint]. arXiv. https://arxiv.org/abs/2508.14704

[^mcpuniverse-repo]: Salesforce AI Research. (n.d.). *MCP-Universe* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/SalesforceAIResearch/MCP-Universe

[^mcpeval-paper]: Liu, Z., Qiu, J., Wang, S., Zhang, J., Liu, Z., Ram, R., Chen, H., Yao, W., Heinecke, S., Savarese, S., Wang, H., & Xiong, C. (2025). *MCPEval: Automatic MCP-based deep evaluation for AI agent models* [Preprint]. arXiv. https://arxiv.org/abs/2507.12806

[^mcpeval-repo]: Salesforce AI Research. (n.d.). *MCPEval* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/SalesforceAIResearch/MCPEval

[^livemcp-paper]: Mo, G., Zhong, W., Chen, J., Yuan, Q., Chen, X., Lu, Y., Lin, H., He, B., Han, X., & Sun, L. (2025). *LiveMCPBench: Can agents navigate an ocean of MCP tools?* [Preprint]. arXiv. https://arxiv.org/abs/2508.01780

[^livemcp-repo]: ICIP-CAS. (n.d.). *LiveMCPBench* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/icip-cas/LiveMCPBench

[^mcptoolbench-paper]: Fan, S., Ding, X., Zhang, L., & Mo, L. (2025). *MCPToolBench++: A large scale AI agent Model Context Protocol MCP tool use benchmark* [Preprint]. arXiv. https://arxiv.org/abs/2508.07575

[^mcptoolbench-repo]: mcp-tool-bench. (n.d.). *MCPToolBenchPP* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/mcp-tool-bench/MCPToolBenchPP

[^mcpagentbench-paper]: Liu, Z., Liu, W., Dai, E., Yu, W., Yu, L., Yang, T., Han, Y., & Gao, H. (2025). *MCPAgentBench: A real-world task benchmark for evaluating LLM agent MCP tool use* [Preprint]. arXiv. https://arxiv.org/abs/2512.24565

[^mcpagentbench-repo]: Brunestuder. (n.d.). *MCPAgentBench* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/Brunestuder/MCPAgentBench

[^mcpradar-paper]: Gao, X., Xie, S., Zhai, J., Ma, S., & Shen, C. (2025). *MCP-RADAR: A multi-dimensional benchmark for evaluating tool use capabilities in large language models* [Preprint]. arXiv. https://arxiv.org/abs/2505.16700

[^tiny-js]: Hugging Face. (2025-04-25). *Tiny Agents: An MCP-powered agent in 50 lines of code*. https://huggingface.co/blog/tiny-agents

[^tiny-py]: Hugging Face. (2025-05-23). *Tiny Agents in Python: An MCP-powered agent in ~70 lines of code*. https://huggingface.co/blog/python-tiny-agents

[^mcpeval-tool]: lastmile-ai. (n.d.). *mcp-eval* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/lastmile-ai/mcp-eval

[^mcpa-agent]: lastmile-ai. (n.d.). *mcp-agent* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/lastmile-ai/mcp-agent

[^mozilla-tinyagent]: mozilla-ai. (n.d.). *tinyagent* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/mozilla-ai/tinyagent

[^albert-tinyagents]: albertvillanova. (n.d.). *tinyagents* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/albertvillanova/tinyagents
