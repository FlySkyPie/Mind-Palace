# 代理技能中用於拆解大型任務的技能調查

本報告調查可用於「將大型任務拆解為小型任務」的 AI 代理技能（Agent Skills，以 `SKILL.md` 為核心的套件），涵蓋 GitHub 上主要技能倉庫、其拆解方法論、任務顆粒度設計與適用情境。資料擷取日期為 2026-12-21，星數等倉庫指標取自各倉庫當下的 GitHub API。

## 研究範圍與方法

- 研究以網路搜尋與 GitHub API 查證為主，優先收錄高星數、可實際檢視 `SKILL.md` 內容的專案。
- 代理技能通常以資料夾封裝，內含一份 `SKILL.md`，其 YAML frontmatter 至少包含 `name` 與 `description`，例如 `writing-plans` 的 frontmatter 僅有 `name: writing-plans` 與描述「Use when you have a spec or requirements for a multi-step task, before touching code」[^sp-skill]。
- 以下星數與倉庫描述均取自 2026-12-21 的 GitHub API[^sp-api][^addy-api][^pwf-api][^dg-api][^kwp-api][^anth-api]。
- 星數極低（低於約 100）的同類專案本報告不列入主要推薦，因本主題已有數個高採用度方案，低星數專案僅具補充線索價值。

## 主要發現

### 1. obra/superpowers：`writing-plans` 等完整規劃流程

- 倉庫 `obra/superpowers` 描述為「An agentic skills framework & software development methodology that works.」，約 341,551 星、30,386 個 fork，最近推送時間為 2026-12-18[^sp-api]。
- 核心拆解技能為 `writing-plans`，位於 `skills/writing-plans/SKILL.md`；其 `SKILL.md` 的主要章節包含：
  - 概觀：為不熟悉該程式碼庫的工程師撰寫實作計畫，記錄的是決策（檔案、名稱、簽章、測試），而非顯而易見的實作細節，並將計畫儲存到 `docs/superpowers/plans/`[^sp-skill]。
  - 範圍檢查（Scope Check）：確認規格是否涵蓋多個獨立子系統；若是，拆成多份各自可獨立測試的計畫[^sp-skill]。
  - 檔案結構：在定義任務前先鎖定拆解決策，偏好小型且邊界清楚的檔案[^sp-skill]。
  - 任務顆粒度（Task Right-Sizing）：任務是「能攜帶自身測試循環、且值得由新審查者把关的最小單位」；設定、配置與骨架工作折入需要它們的任務中，只有在審查者能有意義地駁回某一任務而核准相鄰任務時才拆分[^sp-skill]。
  - 步驟顆粒度（Step Granularity）：每個步驟是一個動作且具可檢查的結果，例如「寫失敗測試 → 執行並確認失敗 → 實作最小程式碼 → 執行測試並確認通過 → 提交」[^sp-skill]。
  - 計畫文件標頭：包含 Goal、Architecture、Tech Stack、Spec path、Global Constraints 與 Review Focus 等欄位[^sp-skill]。
  - 自我審查（Self-Review）：檢查規格覆蓋率、步驟掃描（避免模糊或過度冗長的步驟）、型別一致性、Review Focus 覆蓋率，以及比例（計畫不應比它所描述的程式碼更長）[^sp-skill]。
  - 執行交接（Execution Handoff）：儲存計畫後提供「由子代理驅動」與「原生同工作階段執行」兩種方式[^sp-skill]。
- 同倉庫在 `skills/` 下另有與拆解流程搭配的技能資料夾，包括 `brainstorming`、`executing-plans`、`subagent-driven-development`、`dispatching-parallel-agents`、`verification-before-completion` 等[^sp-list]。

### 2. addyosmani/agent-skills：`planning-and-task-breakdown`

- 倉庫 `addyosmani/agent-skills` 描述為「Production-grade engineering skills for AI coding agents.」，約 126,014 星、13,132 個 fork，最近推送時間為 2026-12-19[^addy-api]。
- 技能 `planning-and-task-breakdown` 的 frontmatter 描述為「Breaks work into ordered tasks. Use when you have a spec or clear requirements and need to break work into implementable tasks. Use when a task feels too large to start, when you need to estimate scope, or when parallel work is possible.」[^addy-skill]。
- 其規劃流程分為五步：進入 Plan Mode、辨識相依關係圖、垂直切片（vertical slicing）、撰寫任務、排序與設置檢查點[^addy-skill]。
- 任務大小分級以 XS、S、M、L、XL 區分，並定義各級涉及的檔案數與範圍，XL 被視為需要再拆解的過大任務[^addy-skill]。
- 產出檔案包括 `tasks/plan.md` 與 `tasks/todo.md`（或外部追蹤工具），並規定不可覆寫未完成的計畫[^addy-skill]。
- 技能亦明列可平行化機會、常見藉口與反駁（例如「規劃是額外開銷」對應「規劃就是任務本身」）、紅旗警訊與實作前檢查清單[^addy-skill]。

### 3. OthmanAdi/planning-with-files：檔案化持續規劃

- 倉庫 `OthmanAdi/planning-with-files` 描述為「Planning with Files (PWF) is a Markdown planning skill for AI coding agents. Resume work after a context reset, keep parallel tasks separate and record what was tested. Works with Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Hermes Agent and Pi.」，約 28,707 星、2,371 個 fork，最近推送時間為 2026-12-19[^pwf-api]。
- 技能 `planning-with-files` 位於 `.agents/skills/planning-with-files/SKILL.md`，frontmatter 標示版本 `3.34.2`，並包含 `user-invocable: true`、`allowed-tools: "Read Write Edit Bash Glob Grep"` 以及生命週期 hooks 設定[^pwf-skill]。
- 核心設計是將規劃狀態保存到磁碟上的 `task_plan.md`、`findings.md`、`progress.md` 三個檔案：`task_plan.md` 記錄目標、階段與下一步，`findings.md` 保存耐久發現，`progress.md` 記錄結果與後續動作[^pwf-skill]。
- 技能採用三步流程：先規劃（在 `task_plan.md` 定義目標、階段與 `## Next Step`），再執行（重大決策前重讀計畫、比對方向與實際工作），最後把可長期保存的發現與進度寫入 `findings.md` 與 `progress.md`[^pwf-skill]。
- 計畫以 `.planning/<id>/` 下的目錄管理，並以 `### Phase N: Name` 搭配每階段僅一行的 `**Status:**` 進行階段狀態驗證[^pwf-skill]。
- 技能具備 hooks 注入規劃脈絡、自動恢復、檢查完成度（`check-complete`）與可選的 `verify-plan.py` 驗證流程[^pwf-skill]。

### 4. DevelopersGlobal/ai-agent-skills：`task-decomposition`

- 倉庫 `DevelopersGlobal/ai-agent-skills` 描述為「AI agent skills for production grade applications」，約 224 星、39 個 fork，最近推送時間為 2026-12-13[^dg-api]。
- 技能 `task-decomposition` 的 frontmatter 描述為「Breaks features into atomic, independently verifiable tasks. No task should take more than 4 hours. Unblocks parallel work and reduces integration risk.」[^dg-skill]。
- 該技能定義四步流程：辨識交付物、拆解為原子任務、排序與平行化、估算與調整；每個任務有 4 小時上限，並要求以可否獨立驗證來判斷拆解品質，且引用同倉庫的 `goal-driven-execution` 與 `multi-agent-orchestration` 技能[^dg-skill]。

### 5. anthropics/knowledge-work-plugins：任務管理與專案規劃（相鄰領域）

- 倉庫 `anthropics/knowledge-work-plugins` 描述為「Open source repository of plugins primarily intended for knowledge workers to use in Claude Cowork」，約 38,508 星、4,352 個 fork，最近推送時間為 2026-12-18，授權為 Apache 2.0[^kwp-api]。
- 此倉庫並非純粹的任務拆解技能庫，但包含與任務管理、規劃相關的技能：
  - `productivity/skills/task-management`：以共享的 `TASKS.md` 檔案進行任務管理，支援 Active、Waiting On、Someday、Done 等區段，並可從對話中擷取任務[^kwp-api]。
  - `product-management/skills/sprint-planning`：以衝刺週期規劃工作、容量與任務分派[^kwp-api]。
  - `product-management/skills/roadmap-update`：建立與維護產品路線圖[^kwp-api]。
  - `operations/skills/capacity-plan`：評估團隊容量與資源配置[^kwp-api]。
  - `engineering/skills/standup`：追蹤已完成、進行中與阻礙事項[^kwp-api]。

### 6. anthropics/skills：Agent Skills 官方範例與規格參考

- 倉庫 `anthropics/skills` 描述為「Public repository for Agent Skills」，約 210,401 星、24,628 個 fork，最近推送時間為 2026-12-17[^anth-api]。
- 此倉庫常作為 Agent Skills 公開範例與規格參考；就本報告查閱所見，它不是以拆解大型任務為主題的專用技能庫，主要價值在於提供 `SKILL.md` 格式與多種範例技能的參考基底[^anth-api]。

## 技能流程關係

```mermaid
flowchart TD
    A[大型任務或需求] --> B[釐清需求與發想<br/>brainstorming]
    B --> C[拆解與撰寫計畫<br/>writing-plans / planning-and-task-breakdown / planning-with-files]
    C --> D[執行計畫<br/>executing-plans / subagent-driven-development]
    D --> E[驗證與收尾<br/>verification-before-completion]
```

上圖中的技能名稱來自 `obra/superpowers` 的技能資料夾清單，而 `planning-and-task-breakdown`、`planning-with-files` 則分別屬於其他倉庫[^sp-list][^addy-skill][^pwf-skill]。

## 選型建議

- 需要完整軟體開發流程與 TDD 式步驟拆解：優先考慮 `obra/superpowers` 的 `writing-plans`，其計畫包含檔案結構、任務介面、逐步測試動作與審查交接[^sp-skill]。
- 需要一套清楚的任務大小分級、垂直切片與平行化規劃：考慮 `addyosmani/agent-skills` 的 `planning-and-task-breakdown`[^addy-skill]。
- 需要跨上下文重置仍可延續工作、或用於研究與多步驟交付：考慮 `OthmanAdi/planning-with-files` 的三檔案持久化規劃模式[^pwf-skill]。
- 需要極簡且嚴格的原子任務上限：考慮 `DevelopersGlobal/ai-agent-skills` 的 `task-decomposition`，其以 4 小時作為任務大小上限[^dg-skill]。
- 若是知識工作者的任務追蹤與專案管理，而非程式碼任務拆解：可參考 `anthropics/knowledge-work-plugins` 的 `task-management`、`sprint-planning`、`capacity-plan` 等技能[^kwp-api]。

## 限制與提醒

- GitHub 星數、fork 數與推送時間為動態資料，本報告數值僅代表 2026-12-21 擷取當時狀態[^sp-api][^addy-api][^pwf-api][^dg-api][^kwp-api][^anth-api]。
- 各技能的 `SKILL.md` 位於未標示固定版本的預設分支，內容可能隨倉庫更新而變動，本報告依擷取當日內容整理[^sp-skill][^addy-skill][^pwf-skill][^dg-skill]。
- 部分技能名稱與細節僅取自倉庫技能目錄清單或技能內文，若倉庫後續重構，路徑與章節可能改變[^sp-list][^dg-skill]。

[^sp-api]: obra. (n.d.). *superpowers* [Computer software]. GitHub. Retrieved 2026-12-21, from https://api.github.com/repos/obra/superpowers
[^sp-skill]: obra. (n.d.). *writing-plans* [Computer software documentation]. GitHub. Retrieved 2026-12-21, from https://raw.githubusercontent.com/obra/superpowers/main/skills/writing-plans/SKILL.md
[^sp-list]: obra. (n.d.). *skills directory* [Computer software documentation]. GitHub. Retrieved 2026-12-21, from https://api.github.com/repos/obra/superpowers/contents/skills
[^addy-api]: Addy Osmani. (n.d.). *agent-skills* [Computer software]. GitHub. Retrieved 2026-12-21, from https://api.github.com/repos/addyosmani/agent-skills
[^addy-skill]: Addy Osmani. (n.d.). *planning-and-task-breakdown* [Computer software documentation]. GitHub. Retrieved 2026-12-21, from https://raw.githubusercontent.com/addyosmani/agent-skills/main/skills/planning-and-task-breakdown/SKILL.md
[^pwf-api]: OthmanAdi. (n.d.). *planning-with-files* [Computer software]. GitHub. Retrieved 2026-12-21, from https://api.github.com/repos/OthmanAdi/planning-with-files
[^pwf-skill]: OthmanAdi. (n.d.). *planning-with-files* [Computer software documentation]. GitHub. Retrieved 2026-12-21, from https://raw.githubusercontent.com/OthmanAdi/planning-with-files/master/.agents/skills/planning-with-files/SKILL.md
[^dg-api]: DevelopersGlobal. (n.d.). *ai-agent-skills* [Computer software]. GitHub. Retrieved 2026-12-21, from https://api.github.com/repos/DevelopersGlobal/ai-agent-skills
[^dg-skill]: DevelopersGlobal. (n.d.). *task-decomposition* [Computer software documentation]. GitHub. Retrieved 2026-12-21, from https://raw.githubusercontent.com/DevelopersGlobal/ai-agent-skills/main/skills/task-decomposition/SKILL.md
[^kwp-api]: Anthropic. (n.d.). *knowledge-work-plugins* [Computer software]. GitHub. Retrieved 2026-12-21, from https://api.github.com/repos/anthropics/knowledge-work-plugins
[^anth-api]: Anthropic. (n.d.). *skills* [Computer software]. GitHub. Retrieved 2026-12-21, from https://api.github.com/repos/anthropics/skills
