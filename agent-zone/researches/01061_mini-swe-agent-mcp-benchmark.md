# 是否有任何以 mini-swe-agent 搭配 MCP 工具進行的基準測試？

## 摘要

截至 2026-12-23，**沒有找到任何公開、具公信力（如 SWE-bench、Terminal-Bench 或學術排行榜）且使用 mini-swe-agent 搭配 MCP（Model Context Protocol）工具進行評測的基準測試**。原因在於上游 mini-swe-agent 的設計哲學是「僅使用 bash」：官方文件明確表示它不使用模型工具呼叫（tool-calling）介面，也不依賴任何 MCP 整合[^repo]。維護者曾多次拒絕在 SWE-agent 與 mini-swe-agent 中加入 MCP 的提案[^issue470][^issue563][^issue861]。

不過，存在少數邊緣案例：1 個以 mini-swe-agent 為底、明確量測 MCP 效益的側車式評測框架（0 stars，合成任務，非 SWE-bench）[^harness]；數個為 mini-swe-agent 加上 MCP 客戶端的外部分支（fork），但皆未公開基準結果[^oualy][^benwong][^mcp-server]。

## 1. 上游 mini-swe-agent 對 MCP 的官方立場

- 官方 README 明言：「**不使用任何 bash 以外的工具**——甚至不需要使用模型的工具呼叫介面」[^repo]。
- Issue #470「Tools & mini」：社群成員提出應決定是否支援 MCP，維護者未正面回應 MCP 提案，該 issue 於 2026-06-11 以 `not planned` 關閉[^issue470]。
- Issue #563：維護者 klieret 建議「對 mini 來說，只要在環境中加入一個命令列程式，然後告訴 mini 它的存在，就是正確做法」[^issue563]。
- Issue #927（2026-08-07 開啟，仍開放）：再次詢問是否計畫支援 MCP，截至查詢時無任何回覆[^issue927]。
- SWE-agent 的 Issue #861 與 PR #875 也曾嘗試加入 MCP，但同樣被關閉[^issue861]。

## 2. 唯一明確「mini-swe-agent + MCP」的評測框架

- **Salem532/mini-swe-harness**（0 stars，MIT，5 次 commit，最後更新約 2026-10-18）：定位為 mini-swe-agent v2 的側車式（sidecar）評測框架，用於量測 Agent Skills 與 MCP 工具帶來的增益[^harness]。
- 其設計並不改動代理迴圈，MCP 透過 bash 的 `mcp-call` 指令呼叫 episode 層級的 HTTP 政策閘道（Streamable HTTP），而非把 MCP 工具注入 `litellm.completion(tools=...)`[^harness]。
- 使用的任務是 **合成的 15 項任務目錄（synthetic 180 episodes）**，README 明確警告「這不是 SWE-bench」，不要與任何人的 SWE-bench 分數比較[^harness]。
- 報告結果：Frozen 180（15 任務 × 4 組 × 3 種子）通關率 baseline 57.8% → skill_only 62.2% → mcp_only 91.1% → full 93.3%；平均步數 20.6 → 14.5，逾時次數 17 → 4[^harness]。
- 作者也註記 MCP 的提升屬於「可控的能力擴充（代理能讀到私有工單）」，而非「兩倍的程式能力升級」[^harness]。
- 評估限制：星數極低、無同儕審查、任務為合成且規模小，只能作為示意而非業界基準。

## 3. 為 mini-swe-agent 加上 MCP 的外部分支（未見基準結果）

| 專案 | 星數 | 性質 | 是否報告基準結果 |
|---|---|---|---|
| OUALYoss/mini-swe-agent-mcp[^oualy] | 0 | 分支，新增同步 MCP 客戶端（JSON-RPC over stdio），把 MCP 工具註冊進 `LitellmModel` | 有 `run_evaluation.sh` 跑 SWE-bench Lite 5 題，但無任何結果檔或報告 |
| BenWongCityuCS/mini-swe-agent-v2[^benwong] | 0 | 分支 v2.4.6，加入 stdio/HTTP/SSE MCP、子代理、外掛等 | 無基準設施 |
| lordofthesticks0/mini-swe-mcp[^mcp-server] | 0 | 反向：把 mini-swe-agent 的 bash 環境包成 MCP 伺服器 | 無基準結果 |

## 4. 使用 mini-swe-agent 作為評測骨架、但非 MCP 基準的論文

- PurpAgent（arXiv:2612.37651，2026-12-22）：在 SusVibes 上與 mini-SWE-agent 比較安全修補效果（SecPass 提升 2.15–14.52 個百分點），但論文未涉及 MCP[^purpagent]。
- Harness Engineering（arXiv:2609.00006，2026-07-15）：原始碼剖析 11 個程式代理骨架（含 Mini-SWE-Agent），指出 MCP 採用率 8/11、SKILL.md 9/11，但這是原始碼靜態分析，非 MCP 工具基準評測[^harness-paper]。
- Reliability Must Be A Protocol-Level Requirement（arXiv:2612.16953，2026-12-10）：比較 MCP 與 ACP 的可靠性，但文中未提及 mini-swe-agent 或任何代理骨架[^reliability]。

## 4.1 主流 MCP 工具基準所使用的代理骨架

經檢視六個主要 MCP 工具基準的論文全文，均未出現「mini-swe」或「SWE-agent」字樣，確認皆未採用 mini-swe-agent 作為評測骨架：

| 基準 | 日期 | 代理骨架 | 是否使用 mini-swe-agent |
|---|---|---|---|
| MCP-Universe[^mcp-universe] | 2025-08-20 | ReAct（主）、OpenAI Agent SDK、Cursor Agent | 否 |
| MCP-Bench[^mcp-bench] | 2025-08-28 | 自訂 ReAct 式多輪決策流程 | 否 |
| MCPEval[^mcpeval] | 2025-07-17 | 不指定骨架，直接把待測模型當 MCP 用戶端 | 否 |
| LiveMCPBench[^livemcp] | 2025-08-03 | MCP Copilot Agent（基於 ReACT） | 否 |
| MCP-RADAR[^mcparadar] | 2025-05-22 | 不指定骨架 | 否 |
| Toolathlon[^toolathlon] | 2025-10-29 | OpenAI Agents SDK (v0.0.15) 增強版 | 否 |

## 5. 結論

若需求是「用 mini-swe-agent 跑 MCP 工具基準」，目前公開生態中**沒有既有的標準做法**；可參考的僅有 mini-swe-harness 這種側車式設計（以 bash 包裝 `mcp-call` 呼叫 MCP 閘道）[^harness]，或自行在 mini-swe-agent 上擴充 MCP 客戶端（如 OUALYoss 分支）[^oualy]。上游維護者傾向以 CLI 取代 MCP 的整合方式[^issue563]。

## 圖示

```mermaid
flowchart LR
    A["mini-swe-agent (bash only)"] --> B["bash: mcp-call"]
    B --> C["MCP 政策閘道 (Streamable HTTP)"]
    C --> D["MCP 伺服器 / 工具"]
    A --> E["環境 / 測試判官"]
```

## 參考資料

[^repo]: SWE-agent. (n.d.). *SWE-agent/mini-swe-agent*. Retrieved 2026-12-23, from https://github.com/SWE-agent/mini-swe-agent
[^issue470]: klieret. (2025-08-26). *Tools & mini* [Issue #470]. GitHub. Retrieved 2026-12-23, from https://github.com/SWE-agent/mini-swe-agent/issues/470
[^issue563]: atinsood. (2025-10-03). *Using external tools via mcp, or defining an internal tool for use by minis we* [Issue #563]. GitHub. Retrieved 2026-12-23, from https://github.com/SWE-agent/mini-swe-agent/issues/563
[^issue927]: simpleusr. (2026-08-07). *Question: Is MCP support planned for mini-swe-agent?* [Issue #927]. GitHub. Retrieved 2026-12-23, from https://github.com/SWE-agent/mini-swe-agent/issues/927
[^issue861]: SWE-agent. (2024-12-11). *Implement ACI with MCP server?* [Issue #861]. GitHub. Retrieved 2026-12-23, from https://github.com/SWE-agent/SWE-agent/issues/861
[^harness]: Salem532. (n.d.). *mini-swe-harness*. GitHub. Retrieved 2026-12-23, from https://github.com/Salem532/mini-swe-harness
[^oualy]: OUALYoss. (n.d.). *mini-swe-agent-mcp*. GitHub. Retrieved 2026-12-23, from https://github.com/OUALYoss/mini-swe-agent-mcp
[^benwong]: BenWongCityuCS. (n.d.). *mini-swe-agent-v2*. GitHub. Retrieved 2026-12-23, from https://github.com/BenWongCityuCS/mini-swe-agent-v2
[^mcp-server]: lordofthesticks0. (n.d.). *mini-swe-mcp*. GitHub. Retrieved 2026-12-23, from https://github.com/lordofthesticks0/mini-swe-mcp
[^purpagent]: Ding, Y., Wang, Z., Zhai, H., Li, X., Zhou, X., Lourentzou, I., Zhang, L., & Wang, G. (2026). *PurpAgent: Integrating security reasoning into coding agents* [Preprint]. arXiv. https://arxiv.org/abs/2612.37651
[^harness-paper]: Barbaste, P., Darrigol, T., Vu, G., & Wiltberger, T. (2026). *Harness engineering: Anatomy, architecture, and evolution of coding agents — A source-code study of eleven systems* [Preprint]. arXiv. https://arxiv.org/abs/2609.00006
[^reliability]: Narayan, V., Wajid, F., & Agrawala, A. (2026). *Reliability must be a protocol-level requirement of the agentic web* [Preprint]. arXiv. https://arxiv.org/abs/2612.16953
[^mcp-universe]: Luo, Z., Shen, Z., Yang, W., Zhao, Z., Jwalapuram, P., Saha, A., Sahoo, D., Savarese, S., Xiong, C., & Li, J. (2025). *MCP-Universe: Benchmarking large language models with real-world model context protocol servers* [Preprint]. arXiv. https://arxiv.org/abs/2508.14704
[^mcp-bench]: Wang, Z., Chang, Q., Patel, H., Biju, S., Wu, C.-E., Liu, Q., Ding, A., Rezazadeh, A., Shah, A., Bao, Y., & Siow, E. (2025). *MCP-Bench: Benchmarking tool-using LLM agents with complex real-world tasks via MCP servers* [Preprint]. arXiv. https://arxiv.org/abs/2508.20453
[^mcpeval]: Liu, Z., Qiu, J., Wang, S., Zhang, J., Liu, Z., Ram, R., Chen, H., Yao, W., Heinecke, S., Savarese, S., Wang, H., & Xiong, C. (2025). *MCPEval: Automatic MCP-based deep evaluation for AI agent models* [Preprint]. arXiv. https://arxiv.org/abs/2507.12806
[^livemcp]: Mo, G., Zhong, W., Chen, J., Yuan, Q., Chen, X., Lu, Y., Lin, H., He, B., Han, X., & Sun, L. (2025). *LiveMCPBench: Can agents navigate an ocean of MCP tools?* [Preprint]. arXiv. https://arxiv.org/abs/2508.01780
[^mcparadar]: Gao, X., Xie, S., Zhai, J., Ma, S., & Shen, C. (2025). *MCP-RADAR: A multi-dimensional benchmark for evaluating tool use capabilities in large language models* [Preprint]. arXiv. https://arxiv.org/abs/2505.16700
[^toolathlon]: Li, J., Zhao, W., Zhao, J., Zeng, W., Wu, H., Wang, X., Ge, R., Cao, Y., Huang, Y., Liu, W., Liu, J., Su, Z., Guo, Y., Zhou, F., Zhang, L., Michelini, J., Wang, X., Yue, X., Zhou, S., Neubig, G., & He, J. (2025). *The Tool Decathlon: Benchmarking language agents for diverse, realistic, and long-horizon task execution* [Preprint]. arXiv. https://arxiv.org/abs/2510.25726
