# Superpowers（obra/superpowers）專案配置與生成檔案版控慣例

## 摘要

`obra/superpowers` 是一套 agentic skills 框架與軟體開發方法論，主要透過各 AI 編碼工具（harness）的插件機制安裝，而非要求每個專案複製整份框架原始碼[^repo][^readme]。專案端通常只保留少量設定檔（如 `CLAUDE.md`、`AGENTS.md`）與工作流程產出物；其中 **設計規格（specs）與實作計畫（plans）預設會納入版本控制**，而 **agent 執行期狀態與隔離工作區（`.superpowers/`、`.claude/`、`.private-journal/`、`.worktrees/`）則加入 `.gitignore`**[^gitignore][^brainstorm][^worktrees]。此慣例並非不可更改：自 v5.0 起，專案 `CLAUDE.md` 中的指示優先於技能預設值，可覆寫計畫存放位置或是否提交[^337][^807]。

## 專案概況

| 項目 | 內容 |
| :--- | :--- |
| 儲存庫 | `obra/superpowers` |
| 授權 | MIT License |
| 預設分支 | `main` |
| 版本 | `package.json` 標示 `7.1.0` |
| 星數（2026-12-23 快照） | 342,640 |
| Fork 數（2026-12-23 快照） | 30,343 |
| 最近推送時間 | 2026-12-18 |

上述屬即時變動的 GitHub 中繼資料，取自 GitHub REST API 快照[^api]；版本號取自上游 `package.json`[^pkg]。高星數與活躍推送顯示其已被廣泛採用，但社群回報也揭露了一些版控邊界案例（詳見後文）。

## 典型安裝與配置方式

### 1. 以 harness 為單位安裝，而非逐專案複製

Superpowers 官方 README 明確指出「不同 harness 的安裝方式不同；若同時使用多個 harness，需分別安裝」[^readme]。常見安裝方式如下：

| Harness | 安裝指令（節錄） |
| :--- | :--- |
| Claude Code | `/plugin install superpowers@claude-plugins-official` 或 `/plugin marketplace add obra/superpowers-marketplace` 後安裝 |
| Cursor | `/add-plugin superpowers` |
| Gemini CLI | `gemini extensions install https://github.com/obra/superpowers` |
| Codex CLI | `/plugins` 後選擇 Superpowers |
| OpenCode | 依 `INSTALL.md` 指示安裝 |
| Copilot CLI | `copilot plugin marketplace add obra/superpowers-marketplace` 後安裝 |
| Pi | `pi install git:github.com/obra/superpowers` |
| Devin CLI | `devin plugins install obra/superpowers` |

整體而言，技能（`skills/`）、鉤子（`hooks/`）與各 harness 的插件描述檔（如 `.claude-plugin/`、`.cursor-plugin/`、`.opencode/`）都存放在 Superpowers 上游儲存庫，由安裝流程載入使用者環境；**使用者專案通常不需要、也不建議把整份框架原始碼放進自己的版控**[^readme]。下圖整理此配置關係：

```mermaid
flowchart LR
    UP["上游 obra/superpowers 儲存庫<br/>skills/・hooks/・各 harness 插件描述"] --> INSTALL["各 harness 插件安裝<br/>（使用者環境層級）"]
    INSTALL --> HARNESS["AI 編碼工具執行期"]
    HARNESS --> PROJ["使用者專案儲存庫"]
    PROJ --> CFG["專案設定<br/>CLAUDE.md / AGENTS.md"]
    PROJ --> TRACKED["納入版控的產出<br/>docs/superpowers/specs/<br/>docs/superpowers/plans/"]
    PROJ --> IGNORED["本機忽略的執行期檔案<br/>.superpowers/・.claude/<br/>.private-journal/・.worktrees/"]
```

### 2. 專案層級的設定：`CLAUDE.md` 與覆寫規則

多數專案不需要額外設定即可使用。若需調整工作流程，慣例是在專案根目錄的 `CLAUDE.md`（或 harness 對應的 `AGENTS.md`）撰寫指示；例如指定計畫儲存位置。自 v5.0 起，Superpowers 會優先採用專案 `CLAUDE.md` 的指示，而非技能文件中的預設值；維護者明確表示可用類似「Save plans to ~/.superpowers/plans/ instead of docs/plans/」的指示覆寫預設位置[^337]。

若不想讓個人偏好汙染團隊共用的 `CLAUDE.md`，社群討論提出使用 `CLAUDE.local.md`，或將 `~/.claude/rules/local/` 加入 `.gitignore`，再由 `CLAUDE.md` 以 `@` 參照[^337]。這屬於個人化覆寫的常見變體，並非 Superpowers 強制規範。

### 3. 工作樹目錄的專案偏好

`using-git-worktrees` 技能在建立隔離工作樹時，會依下列優先順序選擇目錄[^worktrees]：

1. 專案已有明確的工作樹目錄偏好時，直接採用。
2. 若專案已存在 `.worktrees/`，採用之；若同時存在 `.worktrees/` 與 `worktrees/`，以 `.worktrees/` 為準。
3. 若專案已有 `worktrees/`，採用之。
4. 否則預設使用專案根目錄的 `.worktrees/`。

## 生成的檔案：哪些納入版控、哪些被 gitignore

### 預設分類表

| 生成物 / 路徑 | 用途 | 預設版控狀態 | 依據 |
| :--- | :--- | :--- | :--- |
| `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` | Brainstorming 階段的設計規格 | **納入版控**；技能會以路徑限定方式提交 | `brainstorming/SKILL.md` 明定存放位置，並指示 `git add -- "<path>" && git commit -m "<message>" -- "<path>"`[^brainstorm] |
| `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md` | 實作計畫 | **慣例納入版控**；維護者認為計畫與規格是有助理解設計意圖的產出 | `writing-plans/SKILL.md` 指定此路徑[^planskill]；維護者在 issue #807 表示「plans and specs should get committed to git」[^807] |
| `.superpowers/` | 工作流程執行期狀態；含 `.superpowers/sdd/` 暫存工作區 | **gitignore** | 上游 `.gitignore` 忽略 `.superpowers/`[^gitignore]；SDD 目錄另含內容為 `*` 的自我忽略 `.gitignore`[^2207][^2344] |
| `.worktrees/` 或 `worktrees/` | `git worktree` 隔離工作區 | **gitignore**，且技能建立前會強制驗證 | 技能要求先執行 `git check-ignore -q "<dir>/"`；若未忽略，加入 `.gitignore` 並提交該變更[^worktrees] |
| `.claude/` | Claude Code 本機執行期狀態 | **gitignore**（上游儲存庫慣例） | 上游 `.gitignore` 明確列出[^gitignore] |
| `.private-journal/` | 代理私人日誌 | **gitignore** | 上游 `.gitignore` 明確列出[^gitignore] |
| `node_modules/`、`__pycache__/` 等 | 依賴與快取 | **gitignore** | 上游 `.gitignore`[^gitignore] |

上游 `obra/superpowers` 本身的 `.gitignore` 節錄如下[^gitignore]：

```gitignore
.worktrees/
.private-journal/
.claude/
.superpowers/
.DS_Store
node_modules/
inspo
triage/

# Eval harness lives in its own repository, cloned into evals/ for local
# development (see CLAUDE.md / README.md). It is not part of the published
# plugin, so the whole directory is ignored here.
evals/

# Python
__pycache__/
*.pyc
*.pyo
.pytest_cache/
```

值得注意的是，該 `.gitignore` **並未忽略 `docs/`**；因此 `docs/superpowers/specs/` 與 `docs/superpowers/plans/` 會隨專案版控提交。這種「設計／計畫納版控、執行期狀態忽略」的分工即為上游與技能文件的預設慣例。

### 建議的使用者專案 `.gitignore` 片段

綜合上游慣例與技能要求，採用 Superpowers 的專案通常至少包含：

```gitignore
.superpowers/
.worktrees/
worktrees/
.claude/
.private-journal/
```

其中 `.worktrees/` 並非只是「建議」：若技能選定專案本地工作樹目錄而該目錄尚未被忽略，技能會將其加入 `.gitignore` 並提交，避免整個工作樹被誤提交[^worktrees]。

## 版控邊界與已知注意事項

1. **計畫與規格被提交是刻意設計**：維護者在 issue #807 回應「plans and specs should get committed to git. They're a useful artifact for understanding design intent」，同時補充可在 `CLAUDE.md` 覆寫成不提交[^807]。若團隊視計畫為個人草稿，可透過專案或個人設定改為存放於版本控制外，或以 `.gitignore` 忽略特定目錄[^337]。
2. **規格提交可能落在主分支**：issue #1246 指出 brainstorming 會把計畫提交到 `main`，有用戶以 `AGENTS.md` 指示先建立功能分支或工作樹再撰寫規格；該 issue 尚待處理[^1246]。
3. **`docs/superpowers/` 可能外洩到發佈文件**：issue #1690 回報若專案以 Sphinx 等工具從 `docs/` 建置文件，內部計畫可能被當成公開文件頁面；建議於文件工具設定排除 `superpowers` 目錄，或改存他處[^1690]。
4. **提交範圍控制**：issue #2473 指出早期 brainstorming 只說「提交規格」，可能把已暫存的其他變更一起提交；後續已改為以路徑限定提交，確保只提交該檔案[^brainstorm][^2473]。
5. **忽略目錄的邊界缺陷**：issue #2515 回報工作樹忽略檢查在僅忽略非選定目錄時會誤通過；issue #2207 與 #2344 則指出 `.superpowers/sdd/` 被自我忽略後，工作樹清理或 `git log` 無法復原其內容。這些問題均已列入修正或修復於開發分支[^2515][^2207][^2344]。
6. **`.superpowers/sdd/` 的定位**：SDD 產出曾放在 `.git/sdd`，因觸發寫入權限詢問而於 v6.0.3 遷移至工作樹下的 `.superpowers/sdd/`，並以內容為 `*` 的 `.gitignore` 自我忽略，因此不進版控[^1780][^2207]。

## 結論

Superpowers 的典型配置是：**框架本身以 harness 插件方式安裝於使用者環境；專案端僅維護少量 `CLAUDE.md`／`AGENTS.md` 指示**。流程生成物採二分法處理：

- **納入版控**：`docs/superpowers/specs/` 下的設計規格與 `docs/superpowers/plans/` 下的實作計畫，便於團隊追溯設計意圖。
- **加入 `.gitignore`**：`.superpowers/`、`.worktrees/`（或 `worktrees/`）、`.claude/`、`.private-journal/` 等執行期與本機狀態檔案。

此預設可透過專案 `CLAUDE.md` 覆寫；是否提交計畫與規格，最終取決於團隊對「設計歷程是否屬於專案產出」的選擇。

## 來源評估

- 本報告以官方儲存庫檔案（README、`.gitignore`、技能 `SKILL.md`）與維護者／社群在 GitHub Issues 的公開回應為主要依據，屬第一手來源[^repo][^gitignore][^brainstorm][^planskill][^worktrees][^807][^337]。
- GitHub Issues 反映特定版本與時間點的社群經驗，部分缺陷可能已在後續版本修復；報告中已標註 issue 日期與狀態描述[^2473][^2515][^2207][^2344]。
- 星數、fork 數等屬即時變動資料，已標明擷取日期與 API 來源[^api]。

## 參考文獻

[^repo]: obra. (n.d.). *superpowers* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers
[^api]: GitHub. (n.d.). *Repository metadata for obra/superpowers* [Data set]. Retrieved 2026-12-23, from https://api.github.com/repos/obra/superpowers
[^readme]: obra. (n.d.). *README.md* [Computer software documentation]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers/blob/main/README.md
[^gitignore]: obra. (n.d.). *.gitignore* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers/blob/main/.gitignore
[^pkg]: obra. (n.d.). *package.json* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers/blob/main/package.json
[^brainstorm]: obra. (n.d.). *brainstorming/SKILL.md* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md
[^planskill]: obra. (n.d.). *writing-plans/SKILL.md* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md
[^worktrees]: obra. (n.d.). *using-git-worktrees/SKILL.md* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/SKILL.md
[^807]: obra. (2026-03-18). *[Discussion] Have skills not commit plans/specs by default* [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/807
[^337]: jeherve. (2026-01-23). *Make plan file save location configurable* [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/337
[^1246]: *while brainstorming, it commit the plan to git. why not commit the plan after create devlop branch??* (2026-04-22). [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/1246
[^1690]: *writing-plans/brainstorming: default docs/superpowers/ location can leak internal plans into published documentation* (2026-06-05). [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/1690
[^2473]: *brainstorming / writing-plans: commit the spec/plan by path so pre-staged changes are not swept in* (2026-10-07). [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/2473
[^2515]: *using-git-worktrees: ignore check passes when only the non-selected directory is ignored* (2026-10-14). [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/2515
[^2207]: *finishing-a-development-branch can silently delete an SDD workspace: ignored files don't make a worktree dirty* (2026-08-26). [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/2207
[^2344]: *RELEASE-NOTES say a deleted .superpowers/sdd/progress.md can be recovered from git log; it cannot* (2026-09-19). [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/2344
[^1780]: *Use a working-tree SDD directory (.superpowers/sdd) to avoid .git write approvals and improve SDD UX* (2026-06-17). [GitHub issue]. GitHub. https://github.com/obra/superpowers/issues/1780
