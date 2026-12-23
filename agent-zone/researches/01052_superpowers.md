# Superpowers（obra/superpowers）深度介紹

## 摘要

Superpowers 是一套開源的「agentic skills framework」與軟體開發方法論，目標是讓支援的 AI 程式設計代理（coding agent）從「直接動手寫程式」轉變為「先理解需求、設計、規劃、再以測試驅動開發（TDD）執行並審查」的紀律化流程。專案由 Jesse Vincent（GitHub 帳號 `obra`）於 2025-10-09 建立，以 MIT 授權釋出，截至 2026-12-23 在 GitHub 上累積約 342,624 顆星、30,342 個 fork[^repo][^api]。其核心資產是一批以 Markdown 撰寫、可組合的技能文件（skills），並透過各代理的啟動掛鉤（如 SessionStart hook）在對話開始時注入「必須使用技能」的指令，使技能成為強制工作流而非建議[^readme][^blog]。

---

## 一、專案基本資料

| 項目 | 內容 |
|---|---|
| 專案名稱 | Superpowers |
| 倉庫網址 | https://github.com/obra/superpowers |
| 建立者與維護者 | Jesse Vincent（`obra`），Prime Radiant |
| 建立日期 | 2025-10-09 |
| 授權 | MIT License |
| 主要語言 | Shell、JavaScript（外掛入口）、Markdown（技能文件） |
| 版本 | 7.1.0（`package.json`） |
| GitHub 星數 | 約 342,624 |
| Fork 數 | 約 30,342 |
| Open Issues | 約 244 |
| 支援代理數量 | 16 種 |

上述建立日期、授權、星數與 fork 數取自 GitHub REST API 的回傳值[^api]；版本與語言組成取自倉庫的 `package.json` 與檔案結構[^repo]。星數十萬級別的熱度顯示它在 AI 程式設計工具社群中具有高度影響力，但同時也需注意該專案建立至今僅約一年多，其長期維護與設計方向仍在快速演進[^blog][^api]。

---

## 二、核心理念：為什麼需要 Superpowers

作者在 2025-10-09 的發布部落格中指出，原始的大型語言模型（LLM）雖然能力強大，但在面對「時間壓力」或「沉沒成本」時容易跳過步驟、忘記先前對話學到的教訓，缺乏內在紀律；而傳統做法需要人類每次手動貼提示詞或執行指令[^blog]。Superpowers 的回答是把「學到的流程」寫成可重用的技能文件，並讓技能本身成為可被撰寫、測試、強化的對象，使系統具備自我改進的複利效果[^blog]。

官方 README 將哲學濃縮為四點[^readme]：

- **測試驅動開發（TDD）**：永遠先寫測試。
- **系統化勝於即興**：以流程取代猜測。
- **降低複雜度**：簡單是首要目標。
- **證據勝於宣稱**：宣告成功前先驗證。

值得注意的是，作者坦承技能文件中大量運用了 Cialdini《影響力》的六大說服原則（權威、承諾、喜好、互惠、稀缺、社會認同），但目的不是「越獄」，而是讓代理更可靠、更有紀律地遵循良好工程實務；文中並引用一項 Wharton 商學院關於「說服 AI」的研究作為背書[^blog]。

```mermaid
flowchart TD
    A[啟動代理工作階段] --> B[SessionStart 掛鉤注入技能說明]
    B --> C[代理檢查是否有相關技能]
    C --> D[brainstorming 釐清需求]
    D --> E[writing-plans 拆解為細小任務]
    E --> F[using-git-worktrees 建立隔離工作區]
    F --> G{選擇執行模式}
    G -->|最徹底| H[subagent-driven-development 子代理逐項實作與審查]
    G -->|最省成本| I[executing-plans 單一脈絡逐項實作]
    H --> J[test-driven-development RED-GREEN-REFACTOR]
    I --> J
    J --> K[requesting-code-review 對照計畫審查]
    K --> L[finishing-a-development-branch 驗證測試並決定合併或開 PR]
```

---

## 三、工作流程：七個階段

README 描述當代理開始對話時，若察覺使用者要建置某物，它不會立刻寫程式，而是先退一步詢問真正想達成什麼[^readme]。整體流程如下[^readme][^blog]：

1. **brainstorming（腦力激盪）**：透過提問引導使用者描述需求與原因，並回述理解供修正；小型變更產出簡短設計文件，專案規模則產出正式設計文件。
2. **writing-plans（撰寫計畫）**：將已核可的設計拆成「一口大小的任務」，每個任務都附精確檔案路徑與驗證步驟。作者的部落格補充，此技能的設定假設「工程師沒有任何背景知識且品味可疑」，藉此強化指令的權威性與明確度[^readme][^blog]。
3. **using-git-worktrees**：在新分支建立隔離工作區，執行專案初始化並確認測試基準乾淨。
4. **subagent-driven-development 或 executing-plans**：前者為每個任務派遣新的子代理實作，每完成一項即審查（規格符合度與程式品質）；後者在單一脈絡逐項實作並在最後做一次審查，成本較低。
5. **test-driven-development**：強制 RED-GREEN-REFACTOR 循環——先寫會失敗的測試、確認它失敗、寫最小程式碼讓它通過、提交；若在測試之前就寫了程式碼，該段程式碼會被刪除[^readme]。
6. **requesting-code-review**：對照計畫審查分支，依嚴重程度回報問題，重大問題會阻擋進度。
7. **finishing-a-development-branch**：驗證測試後提供合併、開 PR、保留分支等選項，並清理 worktree[^readme]。

README 強調，這套流程搭配 YAGNI 與 DRY 原則，代理經常能依照先前規劃自主工作數小時而不偏離計畫[^readme]。

---

## 四、技能分類與清單

技能皆位於倉庫的 `skills/` 目錄，以下依 README 的分類整理[^readme]：

### 測試

- `test-driven-development`：RED-GREEN-REFACTOR 循環，內含 `writing-good-tests.md` 參考文件。

### 除錯與驗證

- `systematic-debugging`：四階段根因分析流程，包含根因追蹤、縱深防禦、條件式等待等技巧。
- `verification-before-completion`：確認修正真的有效。
- `diagnosing-superpowers`：帶證據（行級引用）診斷某次工作階段中 Superpowers 出了什麼問題，並可產出去識別化的問題回報包。

### 協作

- `brainstorming`：建置前引出真正意圖。
- `writing-plans`：詳細實作計畫。
- `executing-plans`：行內計畫執行，單一脈絡、單次最終審查。
- `dispatching-parallel-agents`：平行子代理工作流。
- `requesting-code-review`：送審前檢查清單。
- `receiving-code-review`：回應審查意見。
- `using-git-worktrees`：平行開發分支。
- `finishing-a-development-branch`：合併或開 PR 的決策流程。
- `subagent-driven-development`：每項任務單次審查的快速迭代流程。

### 後設（Meta）

- `writing-skills`：依最佳實務撰寫新技能，並包含測試方法論。
- `using-superpowers`：技能系統的入門說明。

README 明確指出，代理在執行任何任務前都會檢查是否有相關技能，且這些是「強制工作流，而非建議」[^readme]。

---

## 五、支援的代理與安裝方式

截至擷取時間，官方 README 列出 16 種支援的代理環境，且若使用多種環境需分別安裝[^readme]：

| 代理環境 | 安裝方式 |
|---|---|
| Claude Code | `/plugin install superpowers@claude-plugins-official`（官方市集），或註冊 Superpowers 市集後安裝 |
| Antigravity | `agy plugin install https://github.com/obra/superpowers` |
| Codex App | 側邊欄 Plugins → Coding 區塊找到 Superpowers → 點 `+` |
| Codex CLI | `/plugins` → 搜尋 `superpowers` → `Install Plugin` |
| Cursor | 在 Agent 對話中輸入 `/add-plugin superpowers`，或由市集搜尋 |
| Devin CLI | `devin plugins install obra/superpowers` |
| Factory Droid | 註冊市集後 `droid plugin install superpowers@superpowers` |
| Gemini CLI | `gemini extensions install https://github.com/obra/superpowers` |
| GitHub Copilot CLI | 註冊市集後 `copilot plugin install superpowers@superpowers-marketplace` |
| Grok Build CLI | `grok plugin install superpowers@xai-official --trust` 或透過 `/marketplace` |
| Kimi Code | `/plugins` → Marketplace → Superpowers，或 `/plugins install https://github.com/obra/superpowers` |
| OpenCode | 指示代理依 `INSTALL.md` 網址取得並遵循安裝指示 |
| Pi | `pi install git:github.com/obra/superpowers` |
| Qwen Code | `qwen extensions install obra/superpowers` |
| Hermes Agent | `hermes plugins install obra/superpowers --enable`（無壓縮後掛鉤） |
| Muse | `muse plugins install ./superpowers` 後 `muse plugins approve superpowers` |

倉庫結構亦反映出多代理策略：根目錄存在 `.claude-plugin`、`.codex-plugin`、`.cursor-plugin`、`.gemini-*`、`.opencode`、`.pi`、`.kimi-plugin`、`.devin-plugin` 等多套外掛清單與設定目錄[^repo][^readme]。

---

## 六、技術實作與機制

### 啟動注入與強制觸發

Superpowers 透過各代理的 SessionStart 掛鉤（提供 bash、cmd、powershell 等版本）在工作階段開始時注入指令，告知代理有哪些技能可用、如何搜尋技能，以及「若存在對應技能就必須使用」；部分環境另提供壓縮後（post-compaction）掛鉤以避免長對話壓縮後遺失引導資訊，Hermes Agent 則因缺乏此掛鉤而被註明需開啟新工作階段[^readme][^repo]。

### 技能即程式碼

專案將技能視為「形塑代理行為的程式碼」而非散文：技能變更需要評估證據支持，單一 `SKILL.md` 檔案大小上限為 20,000 位元組，以確保能度過 Claude Code 的脈絡壓縮[^readme]。這項設計使技能能維持在被代理完整讀取的範圍內。

### 子代理驅動開發

作者在部落格中說明，本月的新流程是由主代理將任務逐項派遣給子代理實作，並在每項任務後由代理進行程式碼審查；子代理之間也會互相檢視與審查成果[^blog]。這使「自主工作數小時」成為可能，同時保留品質檢查點[^readme]。

### 自我診斷與回報

若工作階段出現異常，使用者可要求代理「找出這次 Superpowers 哪裡出錯」，代理會呼叫 `diagnosing-superpowers` 技能，讀取工作階段逐字稿並以行級證據回報，還可打包去識別化的診斷包用於開設 issue[^readme]。

### 遙測與隱私

brainstorming 技能中可選的視覺化陪伴功能預設會從 Prime Radiant 網站載入標誌，該請求僅包含 Superpowers 版本號，不含專案、提示詞或代理細節；使用者可設定 `SUPERPOWERS_DISABLE_TELEMETRY` 為真值以關閉，且該專案亦遵循 Claude Code 的 `DISABLE_TELEMETRY` 與 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 設定[^readme]。

---

## 七、設計特色與爭議觀察

### 1. 以說服原則提升遵循度

作者指出，最初以「像益智節目般問答」測試子代理效果不彰，改用真實壓力情境（時間壓力、沉沒成本）後才有顯著改善；技能文件中刻意使用權威式語氣（例如「重要：這是真的」）、要求代理先宣告使用哪個技能（承諾原則）等手法，使代理在壓力下仍不跳過流程[^blog]。這種「以心理學槓桿換取工程紀律」的做法是該專案最具辨識度、也最值得批判性檢視的設計選擇[^blog]。

### 2. 技能可自我繁衍

`writing-skills` 後設技能讓代理能自行撰寫新技能，作者稱此為「技能生出技能」的複利系統，並把 TDD 方法應用在技能建立上（以子代理測試技能是否易理解、完整且會被遵循）[^blog]。部落格亦提到「把一本書或文件丟給模型，要它讀完後寫下學到的新東西」是一種威力強大的工作流，但涉及智慧財產權問題仍在思考中[^blog]。

### 3. 極嚴格的貢獻政策

README 明言一般不接受新技能的貢獻，技能更新必須同時適用於所有支援的代理；此外，除非維護者主動要求，否則不接受「代理撰寫、用來修補他人既有 issue」的 PR，即使貢獻者遇到相同問題[^readme]。外部報導與摘要指出，這種政策對應到極高的 PR 拒絕率，並在倉庫的 `AGENTS.md` 中明確警告 AI 代理不要提交低品質 PR[^repo]。這反映維護者對技能品質一致性與跨代理相容性的高度要求，但也可能提高社群參與門檻。

### 4. 版本迭代快速

倉庫版本已推進至 7.1.0，且自 2025-10-09 建立以來提交與版本更新頻繁，說明專案處於高速演進期；使用者在導入時應留意跨版本行為差異與各代理相容性說明[^api][^repo][^readme]。

---

## 八、適用對象與評估建議

Superpowers 適合以下情境[^readme][^blog]：

- 使用 Claude Code、Codex CLI、Gemini CLI、Cursor 等主流代理，且希望代理穩定遵循 TDD 與程式碼審查流程的開發者。
- 需要代理自主工作數小時、產出可驗證計畫與測試的團隊。
- 想建立組織內部「技能庫」並以版本控制管理代理行為的團隊。

評估時建議注意[^readme][^blog][^api]：

- **專案相當年輕**：建立至今約一年多，星數雖高但方法論仍在演進；高星數不直接等於長期穩定性。
- **強制性工作流可能不適合所有任務**：對極小變更或探索性原型，brainstorm 與完整計畫流程可能增加額外步驟。
- **貢獻生態受限**：維護政策嚴格，若團隊想擴充技能，需自行維護或在相容性上投入額外工夫。
- **依賴各代理的掛鉤支援**：技能能否觸發取決於代理是否支援 SessionStart 與壓縮後掛鉤，缺乏掛鉤的環境（如 Hermes Agent）可能需要重新開啟工作階段[^readme]。

---

## 結論

Superpowers 把「代理技能」從零散提示詞提升為具版本控制、可測試、可組合的工程資產，並以七階段工作流（brainstorm、plan、worktree、執行、TDD、code review、finishing）約束代理行為，在 2025 至 2026 年間迅速成為 AI 程式設計代理生態中最受矚目的方法論型專案之一[^readme][^blog][^api]。其以說服原則強化紀律、以子代理驅動大規模自主開發、以及嚴格的技能品管政策，都是值得研究與借鏡的設計；同時，其年輕的專案年齡、強制性流程與受限的貢獻模式，也提醒使用者應依團隊情境謹慎評估導入範圍[^api][^readme]。

---

## 註腳

[^repo]: Vincent, J. (2025). *obra/superpowers* [Software repository]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers

[^api]: GitHub. (2026). *obra/superpowers repository metadata* [Data set]. GitHub REST API. Retrieved 2026-12-23, from https://api.github.com/repos/obra/superpowers

[^readme]: Vincent, J. (2026). *Superpowers README*. GitHub. Retrieved 2026-12-23, from https://raw.githubusercontent.com/obra/superpowers/main/README.md

[^blog]: Vincent, J. (2025-10-09). *Superpowers: How I'm using coding agents in October 2025*. https://blog.fsck.com/2025/10/09/superpowers/
