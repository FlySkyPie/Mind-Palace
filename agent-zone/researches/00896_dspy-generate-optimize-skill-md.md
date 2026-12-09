# DSPy 能否用來產生／訓練 SKILL.md？

## 摘要

**可以，而且這正是 2026 年新興且已被實證可行的做法。** DSPy 本身是「用程式設計而非手寫提示詞」的框架，其最佳化器（optimizer，舊稱 teleprompter）會自動產生與調整提示詞指令（instructions）與少量示範（few-shot demos）[^dspy-docs]。SKILL.md 本質上就是「自然語言流程指令 + YAML 中介資料」，因此可以被視為一段可最佳化的文字產物。最直接的證據有兩條：

1. GEPA 團隊於 2026 年 2 月發表的 `optimize_anything` API，官方展示案例之一就是**自動學習 coding agent 的 skill 檔**，在真實 repo 上把解題率從 24% 提升到 93%[^gepa-blog-skills]。
2. 社群已出現多個直接對 `SKILL.md` 做 DSPy/GEPA 最佳化的開源專案與部落格[^instavm][^ccopt][^mindx]。

不過要區分兩件事：**「產生草稿」與「訓練／最佳化」是不同的工作**。單純用 LLM 生成 SKILL.md 草稿的做法早已存在（各種 skill-creator）；而「用 DSPy 訓練 SKILL.md」才是 2026 年的新發展。

---

## 一、背景：DSPy 是什麼

DSPy（Declarative Self-improving Python）由 Stanford NLP 開發，是一套用來**程式化操作語言模型**的框架，GitHub 上約有 3.94 萬顆星[^dspy-gh]。它的核心抽象有三層：

| 概念 | 說明 |
| --- | --- |
| **Signature** | 以「具型別的輸入／輸出欄位」宣告任務，取代手寫提示字串 |
| **Module** | 決定 signature 的執行策略，如 `Predict`、`ChainOfThought`、`ReAct` |
| **Optimizer** | 給定**評估指標（metric）**與**訓練集（trainset）**後，自動調整程式的提示詞與示範 |

其中 optimizer 是關鍵。呼叫 `optimizer.compile(program, trainset=..., valset=...)` 後，DSPy 會回傳「編譯後」的程式副本，該副本內含**被改寫過的指令字串**與**篩選過的少量示範**，可存成 JSON 檔（`program.save("path.json")`）並在推論時載入[^dspy-saveload]。

主要 optimizer 比較如下：

| Optimizer | 調整對象 | 機制 | 論文 |
| --- | --- | --- | --- |
| `BootstrapFewShot` | 僅少量示範 | 教師模型跑訓練集，通過 metric 的軌跡留為 demo | DSPy 論文 arXiv 2310.03714[^dspy-paper] |
| `MIPROv2` | 指令 + 示範 | Bootstrap 產生 demo、提案指令候選、貝氏搜尋挑最佳組合 | arXiv 2406.11695[^miprov2] |
| **GEPA** | 指令（可延伸至程式碼） | 用反思模型讀取自然語言回饋，做演化式提示詞演化 | arXiv 2507.19457[^gepa-paper] |

GEPA 是這裡最相關的一個。它的做法是：維護一群候選程式，對每個候選在訓練集上評分，並讀取評估器回傳的**自然語言回饋**（作者稱之為 ASI，Actionable Side Information，可視為文字版的梯度），再由一個較強的「反思模型（reflection LM）」據此提出指令修改，並以 Pareto 前沿（Pareto frontier）保留多目標表現佳的候選[^gepa-paper][^gepa-indepth]。GEPA 已被 ICLR 2026 接收為 Oral[^gepa-paper]。

```mermaid
flowchart LR
    A[Signature 宣告任務] --> B[Module 執行策略]
    B --> C[Optimizer.compile]
    C --> D[Metric 評估]
    D --> E{反思 / 演化}
    E -->|產生新候選| C
    E -->|收斂| F[編譯後程式<br/>優化指令 + 少量示範]
    F --> G[存成 JSON / 文字檔]
```

---

## 二、SKILL.md 是什麼

Agent Skills 是 Anthropic 於 2025 年 12 月推廣的開放標準，一個 skill 就是**一個含 `SKILL.md` 的目錄**[^anthropic-blog][^anthropic-docs]。`SKILL.md` 由兩部分組成：

1. **YAML 中介資料（frontmatter）**：必填 `name`（≤64 字元）與 `description`（≤1024 字元）。這兩個欄位會在 agent 啟動時常駐於系統提示中，用來判斷「這個 skill 是否相關」[^anthropic-docs]。
2. **Markdown 內文**：流程、範例、分支判斷等程序性知識，建議少於 500 行[^anthropic-best]。

其設計原則是**漸進式揭露（progressive disclosure）**，分三層載入：中介資料（永遠載入，約 100 tokens）→ 指令內文（觸發時載入）→ 資源檔與腳本（按需載入）[^anthropic-blog]。標準規格公開於 agentskills.io[^agentskills-spec]。

**為什麼 SKILL.md 適合被 DSPy 最佳化？** 因為它幾乎完全是自然語言指令，且「好壞」可被量化——例如 agent 在該 skill 輔助下解決任務的成功率、耗時、工具呼叫次數等。這正好對應 DSPy optimizer 需要的兩項輸入：**可調整的文字產物**與**可計算的 metric**。

```mermaid
flowchart TD
    subgraph SKILL[SKILL.md 目錄結構]
        A[SKILL.md<br/>YAML + 指令內文] --> B[references/ 參考文件]
        A --> C[scripts/ 可執行腳本]
        A --> D[assets/ 範本與資源]
    end
    A -.可最佳化.-> E[DSPy Optimizer]
    B -.可最佳化.-> E
```

---

## 三、直接證據：DSPy / GEPA 產生與訓練 SKILL.md

### 3.1 GEPA 官方部落格：自動學習 coding agent 的 skill（最重要的證據）

GEPA 團隊於 2026 年 2 月 18 日發表部落格〈Automatically Learning Skills for Coding Agents〉，提出名為 **gskill** 的全自動管線，能為任一 repository 自動學習專屬的 `SKILL.md`[^gepa-blog-skills]。流程由兩部分組成：

- **SWE-smith**：自動把一個 GitHub repo 轉成大量可驗證的軟體工程任務（產生、執行、以既有單元測試驗證）[^gepa-blog-skills][^swesmith-paper]。
- **GEPA `optimize_anything`**：演化循環——以現有（可為空的）skill 集評估 agent → 反思模型依據回饋提案改良 → 選入候選池 → 迭代至收斂[^gepa-blog-skills]。

**實驗結果（以約 60 題 holdout 測試集評估）**[^gepa-blog-skills]：

| Repository | 無 skill 基線 | 使用 GEPA 學到的 skill | 提升 |
| --- | --- | --- | --- |
| Jinja（Python） | 55% resolve rate | 82% | +27 個百分點 |
| Bleve（Go） | 24% resolve rate | 93% | +69 個百分點（約 3.9 倍） |

更關鍵的是**遷移效果**：在較弱模型（gpt-5-mini）與簡單 agent 上學到的 skill，能直接給 Claude Code 使用並見效[^gepa-blog-skills]：

| 模型 / repo | 無 skill 通過率 | 有 skill 通過率 | 平均耗時變化 |
| --- | --- | --- | --- |
| Claude Haiku 4.5 / Bleve | 79.3% | 98.3% | 173s → 142s |
| Claude Sonnet 4.5 / Bleve | 94.8% | 100.0% | 285s → 169s |
| Claude Haiku 4.5 / Jinja | 93.9% | 約 98.5–100% | 177s → 148s |

整體而言，skill 讓 Claude Code 達到接近滿分的準確率，並把解題時間縮短約 47%[^gepa-blog-skills]。

### 3.2 GEPA `optimize_anything`：把「任何文字產物」變成最佳化對象

同日（2026-02-18）GEPA 發布 `optimize_anything` API，顧名思義可最佳化任何能序列化為文字、且品質可被量測的產物：提示詞、程式碼、agent 架構、SVG 等[^gepa-oa]。其核心簽章為[^gepa-oa]：

```python
import gepa.optimize_anything as oa

result = oa.optimize_anything(
    seed_candidate="<你的初始產物>",   # 可為 None（無種子模式）
    evaluator=your_evaluator,          # 回傳 (分數, ASI 診斷文字)
    dataset=trainset,                  # 可選
    valset=valset,                     # 可選
    objective="用自然語言描述最佳化目標",
    background="領域知識與限制",
)
print(result.best_candidate)
```

此 API 統一了三種模式[^gepa-oa]：

| 模式 | 條件 | 用途 |
| --- | --- | --- |
| Single-Task Search | 只有 seed + evaluator | 解單一難題 |
| Multi-Task Search | 加上 dataset | 一批相關問題，跨題遷移 |
| **Generalization** | 加上 dataset + valset | **訓練可泛化到未見任務的 skill** |

**Agent skill 的最佳化正好落在第三種模式**：`evaluator` 執行 coding agent 跑真實任務並評分，`dataset`/`valset` 做訓練／驗證切分，最後產出可遷移的 skill 檔。同一部落格亦指出，**工具描述（tool description）**等任何可序列化為文字、可量測的項目都能套用同一 API[^gepa-oa]。

### 3.3 直接對 SKILL.md 做 DSPy 最佳化的開源專案

| 專案 | 星數 | 做法 | 最後更新 |
| --- | --- | --- | --- |
| `instavm/skill-optimization` | 15 | 把 SKILL.md 轉成 DSPy Signature，用 `BootstrapFewShot` 以 10 個弱點程式碼範例訓練，輸出優化版 SKILL.md | 2025-12-28[^instavm] |
| `Standard-Syntax/cc-skill-optimizer` | 0 | 以 Claude Code session log 為訓練資料，用 GEPA + DSPy（MIPROv2 或原生 GEPA）最佳化 `SKILL.md` / `CLAUDE.md` / `AGENTS.md` | 2026-06-03[^ccopt] |
| `AgenticPlace/mindx-self-evolution` | 0 | 以 DSPy + GEPA 對 `SKILL.md` 程序記憶做演化式精煉，含可插拔 fitness 函式 | 2026-05-13[^mindx] |
| `j33bs/dspy-skills` | 0 | 靜態的 DSPy 主題 SKILL.md 收藏庫（並非用來最佳化 skill） | 2026-04-22[^dspyskills] |

其中 `instavm/skill-optimization` 的量化結果值得注意[^instavm]：

| 模型 | 優化前 | 優化後 | 提升 |
| --- | --- | --- | --- |
| GPT-4o | 40.6% | 38.8% | 幾乎無效 |
| Qwen3（本機 Ollama） | 42.5% | 55.1% | +12.5 個百分點 |

這與 GEPA 的研究結論一致：**提示詞最佳化對較弱／較小的模型幫助最大**；前沿強模型的基線提示往往已接近最佳，改善空間有限[^instavm][^gepa-paper]。

`Standard-Syntax/cc-skill-optimizer` 則示範了更完整的工程化路徑[^ccopt]：它把 `~/.claude/projects/**/*.jsonl` 的 session log 解析成 episode（任務、工具呼叫、錯誤訊息、token 統計、是否觸發 context compaction 等），以 GEPA 的 Select → Execute → Reflect → Mutate → Accept 迴圈，讓反思模型從**執行軌跡**診斷失敗原因（例如「EACCES 權限錯誤 → skill 應提示權限」、「47 次工具呼叫才完成簡單編輯 → skill 缺少導航指引」），再據此改寫 skill 檔。它另支援**區段級最佳化**（逐一演化 `##` 標題下的段落）與持續學習 daemon。

### 3.4 相關學術工作

- **GEPA 論文**（arXiv 2507.19457，ICLR 2026 Oral）：提出反思式提示詞演化，平均勝過 GRPO 強化學習 6%（最多 20%），且 rollout 次數少達 35 倍[^gepa-paper]。
- **SWE-smith**（arXiv 2504.21798，NeurIPS 2025 Datasets & Benchmarks Spotlight）：可把任意 **Python** repo 自動轉成 10 萬+ 等級的可驗證任務，是 gskill 管線的任務來源[^swesmith-paper][^swesmith-gh]。
- **SkillGym**（arXiv 2609.37539）：並非基於 DSPy，但同樣研究「把社群撰寫的 agent skill 轉成可驗證訓練任務」並微調模型，是此領域的鄰近工作[^skillgym]。

---

## 四、兩種「產生」路線的差異

既然問題問的是「產生／訓練」，有必要區分兩條路線：

| 面向 | 路線 A：LLM 生成草稿 | 路線 B：DSPy / GEPA 訓練最佳化 |
| --- | --- | --- |
| 代表工具 | 各種 skill-creator、meta-skill[^skillcreator][^skillforge] | GEPA `optimize_anything`、MIPROv2、BootstrapFewShot[^gepa-oa] |
| 輸入 | 一段描述或既有 SOP | 初始草稿（可為空）+ **評估指標** + **訓練資料** |
| 產出品質 | 取決於提示與模型先驗 | 由 metric 驅動，**可量化驗證** |
| 是否需訓練集 | 否 | 是（真實任務或 session log） |
| 成本結構 | 一次性生成，成本低 | 編譯階段昂貴（大量 LM 呼叫），推論階段便宜 |
| 適用時機 | 快速起步、尚無評估資料 | 已有可量測指標、欲系統性提升 |

換言之，**DSPy 不是拿來「無中生有寫一份 SKILL.md 文謅謅的草稿」，而是拿來「在已有評估指標下，把 SKILL.md 訓練到最好」**。實務上兩者互補：先用路線 A 產生草稿，再用路線 B 反覆最佳化。

---

## 五、實作藍圖：如何用 DSPy 訓練一份 SKILL.md

綜合上述來源，可用下列步驟落地[^gepa-oa][^gepa-blog-skills][^ccopt]：

```mermaid
flowchart TD
    S1[1. 準備初始 SKILL.md<br/>可用 skill-creator 產生草稿] --> S2[2. 建構任務集<br/>SWE-smith 或真實 session log]
    S2 --> S3[3. 撰寫 evaluator<br/>回傳 分數 + ASI 診斷文字]
    S3 --> S4[4. 切分 train / val]
    S4 --> S5[5. 呼叫 optimize_anything<br/>mode = Generalization]
    S5 --> S6[6. 取得 best_candidate<br/>寫回 SKILL.md]
    S6 --> S7[7. 在 holdout 測試集驗證]
    S7 -->|未達標| S3
    S7 -->|達標| S8[8. 部署至 .claude/skills 或 agent 目錄]
```

1. **準備初始 SKILL.md**：可從空白或既有草稿出發（`seed_candidate` 可為 `None`，由反思模型從 `objective` 引導生成）[^gepa-oa]。
2. **建構任務集**：靜態 repo 用 SWE-smith 生成可驗證任務[^swesmith-paper]；已有 agent 使用紀錄者則解析 session log 為 episode[^ccopt]。
3. **撰寫 evaluator**：回傳「分數 + 診斷文字」。診斷文字（ASI）是 GEPA 的關鍵，例如權限錯誤、缺套件、context 過長、工具呼叫過多等[^ccopt][^gepa-oa]。
4. **切分訓練／驗證集**：確保最佳化後的 skill 能泛化到未見任務，而非記住訓練題[^gepa-oa]。
5. **執行 `optimize_anything`**：以 Generalization 模式，設定反思模型（建議用比任務模型更強者）[^gepa-oa]。
6. **寫回並驗證**：把 `result.best_candidate` 寫回 `SKILL.md`，並在 holdout 集上量測 resolve rate、耗時等指標[^gepa-blog-skills]。

---

## 六、限制與批判性反思

- **對強模型效益有限**：`instavm` 的實驗顯示 GPT-4o 上幾乎零改善，GEPA 論文亦指出前沿模型基線已高[^instavm][^gepa-paper]。若目標是頂規模型，投報率需先評估。
- **依賴評估指標品質**：DSPy 的產出完全由 metric 決定；metric 設計不良會導致 skill 過擬合特定評分方式，這是主要風險[^gepa-oa]。
- **編譯成本高**：重型 optimizer 在編譯階段可能耗費數百美元等值的 LM 呼叫；官方建議「一次編譯、多次服務」[^gepa-saveload]。
- **現有專案成熟度低**：除 GEPA 官方與 `instavm` 外，多數直接最佳化 SKILL.md 的專案星數為 0，屬實驗階段，不宜直接視為生產工具[^ccopt][^mindx]。
- **SKILL.md 的 `description` 是特殊子問題**：中介資料會被常駐載入並用於「是否觸發」的判斷，其最佳化目標（觸發準確率）與內文（任務成功率）不同，可能需分別設計 metric[^anthropic-docs]。
- **DSPy 與 GEPA 的關係**：GEPA 既是獨立套件（`gepa-ai/gepa`，約 7,800 星，最新版 0.1.4），也已整合進 DSPy 3.0+（`dspy.GEPA`）；`cc-skill-optimizer` 同時支援兩種後端[^gepa-gh][^ccopt]。實作時需留意版本差異。

---

## 七、結論

**DSPy 可以用來產生與訓練 SKILL.md，且已有 GEPA 官方與社群專案的實證。** 最務實的結論有三點：

1. **技術上完全可行**：SKILL.md 是自然語言文字，且其成效可量化，正好符合 DSPy optimizer 的輸入要求；GEPA 的 `optimize_anything` 更把它列為官方展示案例[^gepa-oa][^gepa-blog-skills]。
2. **效益取決於模型強弱與 metric 品質**：對較弱模型與基線較差的 repo 提升最顯著（如 Bleve 24% → 93%），對已接近飽和的強模型則有限[^gepa-blog-skills][^instavm]。
3. **建議流程是「草稿生成 + 訓練最佳化」互補**：先以 skill-creator 之類工具產生草稿，再以 DSPy/GEPA 針對可量測指標反覆最佳化，才是目前最完整的做法[^skillcreator][^gepa-oa]。

---

## 參考文獻

[^dspy-gh]: Stanford NLP. (n.d.). *DSPy* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/stanfordnlp/dspy
[^dspy-docs]: DSPy. (n.d.). *DSPy documentation*. Retrieved 2026-12-09, from https://dspy.ai/
[^dspy-paper]: Khattab, O., Singhvi, A., Maheshwari, P., Zhang, Z., Santhanam, K., Vardhamanan, S., Haq, S., Sharma, A., Joshi, T. T., Moazam, H., Miller, H., Zaharia, M., & Potts, C. (2024). *DSPy: Compiling declarative language model calls into self-improving pipelines*. arXiv. Retrieved 2026-12-09, from https://arxiv.org/abs/2310.03714
[^miprov2]: Opsahl-Ong, K., Ryan, M. J., Purtell, J., Broman, D., Potts, C., Zaharia, M., & Khattab, O. (2024). *Optimizing instructions and demonstrations for multi-stage language model programs*. arXiv. Retrieved 2026-12-09, from https://arxiv.org/abs/2406.11695
[^gepa-paper]: Agrawal, L. A., Tan, S., Soylu, D., Ziems, N., Khare, R., Opsahl-Ong, K., Singhvi, A., Shandilya, H., Ryan, M. J., Jiang, M., Potts, C., Sen, K., Dimakis, A. G., Stoica, I., Klein, D., Zaharia, M., & Khattab, O. (2025). *GEPA: Reflective prompt evolution can outperform reinforcement learning*. arXiv. Retrieved 2026-12-09, from https://arxiv.org/abs/2507.19457
[^gepa-gh]: GEPA. (n.d.). *GEPA* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/gepa-ai/gepa
[^gepa-oa]: GEPA. (2026, February 18). *Introducing optimize_anything*. Retrieved 2026-12-09, from https://gepa-ai.github.io/gepa/blog/2026/02/18/introducing-optimize-anything/
[^gepa-blog-skills]: GEPA. (2026, February 18). *Automatically learning skills for coding agents*. Retrieved 2026-12-09, from https://gepa-ai.github.io/gepa/blog/2026/02/18/automatically-learning-skills-for-coding-agents/
[^gepa-indepth]: DSPy. (n.d.). *GEPA in depth*. Retrieved 2026-12-09, from https://dspy.ai/current/diving-deeper/gepa-in-depth/
[^dspy-saveload]: DSPy. (n.d.). *Saving and loading*. Retrieved 2026-12-09, from https://dspy.ai/current/diving-deeper/saving-and-loading/
[^anthropic-blog]: Anthropic. (2025, December 18). *Equipping agents for the real world with Agent Skills*. Retrieved 2026-12-09, from https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
[^anthropic-docs]: Anthropic. (n.d.). *Agent Skills overview*. Retrieved 2026-12-09, from https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview
[^anthropic-best]: Anthropic. (n.d.). *Skill authoring best practices*. Retrieved 2026-12-09, from https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/best-practices
[^agentskills-spec]: Agent Skills. (n.d.). *Specification*. Retrieved 2026-12-09, from https://agentskills.io/specification
[^instavm]: instavm. (2025, December 28). *skill-optimization: Demonstration of DSPy optimization for Skill.md files* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/instavm/skill-optimization
[^ccopt]: Standard-Syntax. (2026, June 3). *cc-skill-optimizer: Optimizes Claude Code SKILL.md, CLAUDE.md, AGENTS.md using GEPA + DSPy* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/Standard-Syntax/cc-skill-optimizer
[^mindx]: AgenticPlace. (2026, May 13). *mindx-self-evolution: Evolutionary refinement of SKILL.md procedural memory via DSPy + GEPA* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/AgenticPlace/mindx-self-evolution
[^dspyskills]: j33bs. (2026, April 22). *dspy-skills: DSPy Skills Library* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/j33bs/dspy-skills
[^swesmith-paper]: Yang, J., Lieret, K., Jimenez, C. E., Wettig, A., Khandpur, K., Zhang, Y., Hui, B., Press, O., Schmidt, L., & Yang, D. (2025). *SWE-smith: Scaling data for software engineering agents*. arXiv. Retrieved 2026-12-09, from https://arxiv.org/abs/2504.21798
[^swesmith-gh]: SWE-bench. (n.d.). *SWE-smith* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/SWE-bench/SWE-smith
[^skillgym]: Reason-Wang. (2026). *SkillGym: Training skill-use agents with automatic verifiable environment generation*. arXiv. Retrieved 2026-12-09, from https://arxiv.org/abs/2609.37539
[^skillcreator]: okjpg. (2026, March 16). *skill-creator* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/okjpg/skill-creator
[^skillforge]: AgriciDaniel. (2026, April 10). *skill-forge* [Computer software]. GitHub. Retrieved 2026-12-09, from https://github.com/AgriciDaniel/skill-forge
