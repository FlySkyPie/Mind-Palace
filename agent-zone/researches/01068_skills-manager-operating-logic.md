# Skills Manager（xingkongliang/skills-manager）運作邏輯分析

## 摘要

**Skills Manager** 是一套以 Tauri 2 打造的桌面應用程式，並附帶一個共用同一核心函式庫的命令列工具（CLI），用來集中管理、部署、備份與同步 AI 編碼代理（AI coding agents）所需的「技能（skills）」檔案。專案宣稱可支援 56 種以上的代理工具，例如 Claude Code、Codex、GitHub Copilot、Gemini CLI、Cursor、OpenCode、Cline、Goose、Windsurf 等[^readme]。截至 2026-12-23，該專案約有 8,200 顆星、689 次 fork、772 次提交，最新版本為 v1.48.0（2026-12-23），採用 MIT 授權[^repo][^release]。

其核心運作邏輯可以濃縮為一句話：**「中央技能庫（Central Library）→ 預設組合（Preset）→ 代理工作區（Agent Workspace）→ 各代理實際的 skills 目錄」**，並以 symlink 或複製方式將技能部署到各代理工具所預期的路徑[^readme][^sync]。

---

## 1. 問題背景與設計定位

各 AI 編碼代理各自定義了自己的技能目錄與格式（多為 `SKILL.md` 驅動的資料夾），使用者若同時使用多個代理，往往必須手動把同一份技能複製到不同位置，且難以掌握「哪個代理目前看得到哪些技能」。Skills Manager 的定位是**統一控制平面（unified control plane）**：技能只維護一份正本，再依需要部署到各代理的目錄，同時提供版本化備份與跨裝置同步[^readme]。

專案亦提供一項「讓代理自我管理」的能力：將內建的 `manage-skills` 技能部署給指定代理後，代理即可透過 `skills-manager-cli` 自行安裝、部署或查詢技能狀態，而不必直接繞過管理工具寫入代理目錄[^readme]。

---

## 2. 整體技術架構

系統採**雙層架構**，桌面應用與 CLI 共用同一套 Rust 核心與 SQLite 資料庫[^readme][^cargo]：

```mermaid
graph TD
    subgraph Desktop["桌面應用程式（Tauri 2）"]
        FE["前端：React 19 + TypeScript + Vite + Tailwind CSS"]
        IPC["Tauri IPC 命令層<br/>src-tauri/src/commands/"]
        FE <--> IPC
    end

    subgraph CLI["命令列工具（skills-manager-cli）"]
        CLIBIN["Rust 二進位程式<br/>clap 子命令：repo / agents / skills / presets / git / projects"]
    end

    subgraph Core["共用 Rust 核心（src-tauri/src/core/）"]
        LIB["核心函式庫 app_lib<br/>skill_store、installer、sync_engine、<br/>scanner、git_backup、merge、well_known 等"]
    end

    IPC --> LIB
    CLIBIN --> LIB

    LIB --> DB[("SQLite 資料庫<br/>~/.skills-manager/skills-manager.db")]
    LIB --> REPO["中央技能庫<br/>~/.skills-manager/skills/"]
    LIB --> AGENTS["各代理技能目錄<br/>~/.claude/skills、~/.codex/skills ..."]
    LIB <--> GIT["Git 遠端備份倉庫<br/>（私有 GitHub repo 或任意 Git remote）"]
```

| 層次 | 技術 | 備註 |
|---|---|---|
| 前端 | React 19、TypeScript、Vite 7、Tailwind CSS | 內含 `react-router-dom`、`react-i18next`、`@dnd-kit`、`react-markdown` 等[^readme] |
| 桌面外殼 | Tauri 2 | 使用 dialog、shell、opener、clipboard、updater 等外掛[^readme] |
| 後端／核心 | Rust | `rusqlite`（SQLite）、`git2`（libgit2）、`reqwest`、`clap`、`notify`、`aes-gcm`、`keyring` 等[^readme][^cargo] |
| 儲存 | SQLite + 檔案系統 | SQLite 採 WAL 模式並開啟外鍵，支援 CLI 與桌面端同時存取[^store] |
| 國際化 | react-i18next | 多語系介面[^readme] |

**關鍵設計**：CLI 不是獨立專案，而是同一 Cargo crate 內的第二個二進位目標，直接編譯連結同一份核心函式庫 `app_lib`，因此與桌面應用共用同一資料庫、同一中央倉庫與同一同步引擎[^readme][^cargo]。

---

## 3. 核心資料模型與中央技能庫

### 3.1 目錄佈局

中央技能庫預設位於 `~/.skills-manager`，可由設定頁變更；庫路徑記錄於系統設定目錄的 `repo-config.json`，因此搬移技能庫不會遺失設定[^readme][^central]。

```text
~/.skills-manager/
├── skills/                     # 每個技能一個目錄（<skill-name>[-N]），內含 SKILL.md 等檔案
├── skills-manager.db           # SQLite 中介資料（名稱、來源、部署狀態、預設組合、標籤等）
├── .secret.key                 # AES-256-GCM 金鑰，用於加密敏感設定
├── bin/
│   ├── skills-manager-cli      # 應用程式啟動時自動發佈的 CLI（與執行中的應用版本一致）
│   └── .version                # 版本戳記，複製驗證成功後才寫入
└── external/<name>-<hash>/     # 以 --skills-root 操作外部倉庫時隔離的狀態目錄
```

專案明確區分「檔案」與「中繼資料」：技能檔案、標籤、預設組合、各代理的部署開關會被備份至 Git；SQLite 資料庫本身**不**進入備份，而是於需要時由技能檔案重建[^readme]。

### 3.2 SQLite 資料表（結構描述版本 10）

中介資料的核心資料表包括[^migrations][^store]：

| 資料表 | 用途 |
|---|---|
| `skills` | 中央庫中每個技能一列：名稱、描述、來源類型（local／git／site）、來源參照（分支、修訂、子路徑）、中央路徑（唯一）、內容雜湊、狀態、更新狀態、最後檢查時間等 |
| `skill_targets` | 部署紀錄：技能、目標代理鍵（`tool`）、目標路徑、部署模式（symlink／copy）、狀態、同步時間、來源雜湊；以（skill_id, tool）為唯一鍵 |
| `discovered_skills` | 在磁碟上（代理目錄內）發現但尚未匯入中央庫的技能 |
| `settings` | 鍵值設定：同步模式、代理排序、停用代理、自訂代理、代理伺服器等 |
| `scenarios` / `scenario_skills` / `scenario_skill_tools` | 預設組合（Preset）及其與技能、代理之間的多對多關係 |
| `projects` | 已登記的專案工作區（類型、連結的代理鍵等） |
| `skill_tags` | 技能標籤 |
| `audit_log` | 僅追加的操作歷程 |
| `pending_conflicts` | 待處理的合併衝突投影（由 Git 參照重建） |
| `skill_content_stamps` | 啟動時重新索引的內容戳記，用於略過未變更技能 |
| `skill_notes` | 使用者備註（不隨技能列刪除） |

`SkillStore` 以互斥鎖包裝 SQLite 連線，WAL 模式與 5 秒忙碌逾時讓 GUI 與 CLI 能同時存取；敏感設定（如代理 URL、Git 備份遠端 URL）以 AES-256-GCM 加密存放，金鑰來自 `.secret.key`[^store]。

---

## 4. 技能安裝流程（Installer）

技能可從四種來源安裝進中央庫[^readme][^installer]：

1. **Git 倉庫**：任意 URL，亦支援簡寫如 `vercel-labs/agent-skills@react-best-practices`；
2. **本機資料夾**；
3. **`.zip` / `.skill` 壓縮檔**：解壓時具 Zip Slip（路徑穿越）防護；
4. **skills.sh 市集**：於應用程式內瀏覽並安裝[^readme]。

安裝函式 `install_from_local` 的邏輯如下[^installer]：

```mermaid
flowchart TD
    A["來源（資料夾 / 壓縮檔 / Git / 市集）"] --> B["PreparedSource::open<br/>必要時安全解壓縮"]
    B --> C["尋找技能目錄<br/>（向上最多 4 層尋找 SKILL.md）"]
    C --> D["決定技能名稱<br/>指定名稱或由 SKILL.md 推斷後清理"]
    D --> E{"中央庫是否已有同名技能？"}
    E -- "內容雜湊相同" --> F["沿用既有技能（不重複建立）"]
    E -- "內容不同" --> G["配置新名稱：<name>-2、<name>-3 ..."]
    E -- "不存在" --> H["使用 <name>"]
    F --> I["寫入中央庫目錄"]
    G --> I
    H --> I
    I --> J["計算內容雜湊並寫入 SQLite skills 資料表"]
```

重要行為[^readme][^installer]：

- **安裝不等於部署**：把技能安裝到中央庫**不會**自動部署到任何代理，必須另行部署。
- **同名衝突處理**：若同名技能內容雜湊相同則重用；內容不同則自動配置 `-2`、`-3` 後綴。
- **複製時的安全措施**：會略過 `.git`、`.DS_Store` 以及所有符號連結，避免符號連結造成檔案外洩。

---

## 5. 部署到各代理：Symlink 與 Copy 的雙模式

部署由 `sync_engine` 模組負責，是整套系統的核心[^sync]。部署模式可在設定中選擇：

- **Symlink（符號連結）**：預設模式；代理目錄中的項目指向中央庫的正本，修改中央庫即時生效。Unix 使用 `symlink`；Windows 先嘗試 `symlink_dir`，失敗則退回 NTFS junction，再失敗才改為複製。
- **Copy（複製）**：把技能實際複製到代理目錄，並記錄來源雜湊以偵測後續變更。

`sync_skill` 的主要步驟如下[^sync]：

1. **新鮮度檢查**：若目標已是目前狀態（symlink 模式檢查連結是否指向來源；copy 模式比對來源雜湊並確認目標仍存在），直接跳過。
2. **替換授權**：透過 `ReplacePolicy` 判斷是否允許覆寫磁碟上的既有內容。
3. **暫停檔案監看器**：避免自己寫入後觸發刷新回圈（echo）。
4. **遞迴防護**：`ensure_dst_not_inside_src` 拒絕把目標設在來源目錄內部，避免無限遞迴或誤刪來源。
5. **依類型移除舊目標**：`remove_classified_target` 依目標實際類型（連結、真目錄、一般檔案）移除，而非呼叫遞迴刪除，避免「符號連結被替換成真目錄」的競態風險。
6. **建立部署**：依模式建立 symlink 或執行遞迴複製。

### 5.1 替換策略（ReplacePolicy）決策表

為避免覆蓋使用者手動維護的檔案，系統依目標磁碟狀態與授權等級做出決策[^sync]：

| 目標狀態 | NoClobber（無授權） | Recorded（紀錄為 copy） | Recorded（紀錄為 symlink） | UserConfirmed（--force 或使用者確認） |
|---|---|---|---|---|
| 目標不存在 | 允許 | 允許 | 允許 | 允許 |
| 指向來源的連結 | 允許 | 允許 | 允許 | 允許 |
| 指向他處的連結 | 拒絕 | 拒絕 | 允許 | 允許 |
| 真實目錄 | 拒絕 | 允許 | 拒絕 | 允許 |
| 真實檔案 | 拒絕 | 拒絕 | 拒絕 | 允許 |

### 5.2 已編輯副本的保護

在複製模式下，解除部署前會以位元組層級比對已部署副本與來源（含權限位元），若使用者改過副本內容，系統會拒絕直接移除，需使用者明確確認，以免吞掉手動編輯[^sync]。

### 5.3 各代理工具的自適應（Tool Adapters）

每個受支援代理都以一筆 `ToolAdapter` 描述，內含代理鍵、顯示名稱、相對 skills 目錄（例如 `claude_code` 對應 `.claude/skills`）、偵測用目錄、覆寫目錄、是否遞迴掃描、專案內的相對 skills 目錄與分類等欄位；系統以偵測目錄是否存在來判斷代理是否已安裝[^tool][^adapters]。

內建預設優先順序（節錄）為：`claude_code`、`codex`、`cursor`、`github_copilot`、`gemini_cli`、`opencode`、`openclaw`、`hermes`、`openhands`、`cline`、`goose`、`windsurf`、`continue`、`grok`、`antigravity`、`qwen_code`、`crush`、`kilo_code`、`roo_code`、`deepagents`、`amp`、`kiro`、`omp_agent` 等[^tool]。自訂代理以 JSON 形式存於 `settings` 資料表（`custom_tools` 等鍵）；新增內建代理時會依優先順序插在其前導代理之後，同時保留使用者的自訂排序[^tool]。

值得注意的是，官方 README 明載 Windows 桌面應用無法在 WSL 內建立連結，只能複製；變通做法是在 WSL 內執行 Linux 版 CLI，即可使用真正的 symlink 部署[^readme]。

---

## 6. 四種工作區模型與預設組合（Presets）

### 6.1 工作區類型

系統以「工作區」檢視並管理不同範圍的技能[^readme]：

| 工作區 | 說明 |
|---|---|
| **全域工作區（Global Workspace）** | 每個代理一頁，列出其全域技能目錄中的所有技能（包含非經由 Skills Manager 安裝者），提供「所有代理」總覽批次管理 |
| **專案工作區（Project Workspace）** | 管理專案本地的技能資料夾，與中央庫雙向比對與同步，支援巢狀技能目錄與匯出時指定代理 |
| **連結工作區（Linked Workspace）** | 將任意目錄視為獨立技能根目錄，但不參與全域預設組合的同步 |
| **代理工作區（Agent Workspace）** | 全域工作區內針對單一代理的檢視 |

### 6.2 預設組合

**Preset** 是技能的具名群組，可一鍵套用到指定代理範圍[^readme]：

- 在工作區點擊預設組合「藥丸」按鈕，可補齊該代理範圍缺少的技能；點擊旁邊的 × 可移除。
- **套用預設組合是一次性複製，而非持續同步**：之後修改預設組合內容不會自動反映到已套用的代理[^readme]。
- 側邊欄列出所有預設組合；已套用顯示勾號，部分套用顯示數量徽章。
- v1.48.0 起，專案預設組合可透過「Use presets for」列限定套用於特定代理[^readme]。
- CLI 提供 `presets create`、`update`、`delete`、`organize`、`deploy`、`undeploy`、`inspect` 等子命令[^readme]。

### 6.3 三種狀態的明確分離

CLI 文件把系統操作明確拆成三個互不混淆的狀態[^cli]：

    ┌──────────────────────────────────────────────────────────────────┐
    │ 1. 中央庫（Library）                                              │
    │    skills install / remove  → 決定 Skills Manager 擁有什麼        │
    │ 2. 預設隸屬（Preset membership）                                  │
    │    presets add-skill / remove-skill → 分組，不觸碰任何代理        │
    │ 3. 部署（Deployment）                                             │
    │    skills deploy / undeploy、presets deploy / undeploy            │
    │    → 決定某代理看得到什麼                                         │
    └──────────────────────────────────────────────────────────────────┘

---

## 7. CLI 的命令結構

CLI 以 `clap` 定義子命令，並支援 `--json`（機器可讀輸出）、`--skills-root <path>`（直接操作外部技能倉庫）、`--dry-run`、`--force`、`--shared`、`--yes`、`--offline` 等旗標[^readme][^cli]。

| 命令群組 | 子命令／用途 |
|---|---|
| `repo` | 檢視或變更技能庫根目錄 |
| `agents`（別名 `tools`） | 列出代理、全域啟用／停用、新增自訂代理（`add-custom`） |
| `skills` | 中央庫與實際部署：`install`、`list`、`show db`、`deploy`、`undeploy`、`status`、`check`、`update`、`adopt`、`remove`、`sync` |
| `presets` | 建立、更新、刪除、整理、部署、解除部署、檢視預設組合 |
| `git` | 操作以 Git 備份的 `skills/` 倉庫：`clone`、`pull`、`push`、`commit`、`versions`、`restore` |
| `projects` | 專案工作區的加入、檢視、部署、匯入 |

典型使用範例[^readme]：

```bash
# 安裝到中央庫（不會部署到任何代理）
skills-manager-cli skills install vercel-labs/agent-skills@react-best-practices

# 部署到指定代理
skills-manager-cli skills deploy react-best-practices --agent claude_code --agent codex

# 查詢部署狀態
skills-manager-cli skills status react-best-practices

# 上游更新檢查與收養既有代理目錄的技能
skills-manager-cli skills check --all
skills-manager-cli skills adopt ~/.claude/skills --dry-run
```

CLI 也可透過 `npm run cli` 從原始碼執行；應用程式每次啟動會將執行中的 CLI 複製到 `~/.skills-manager/bin/skills-manager-cli`，並僅在複製驗證成功後才寫入 `.version`，避免把失敗的複製當成可用版本[^readme]。

---

## 8. 備份與跨裝置同步（Git 為底層）

### 8.1 連線與儲存

- **建議方式**：以 GitHub 裝置流程（8 位數代碼）登入，自動建立私有倉庫 `skills-manager-backup`；權杖存放於作業系統金鑰庫，不落在檔案或 repo 設定中[^readme]。
- **進階方式**：可於設定中貼入任意 Git URL（HTTPS + PAT、SSH 或自架 remote）[^readme]。
- 新機器首次啟動且中央庫為空時，會詢問要「從零開始」或「從備份還原」[^readme]。

### 8.2 自動同步流程

- 停止編輯後約 2 分鐘自動提交並推送本機變更；其他裝置的更新會自動合併後再推回；亦可手動按「立即備份」[^readme]。
- **技能感知合併（skill-aware merging）**：以「每個技能」為單位合併，而非逐行程式碼比對，因此在一台機器重新命名、在另一台編輯內容時仍可乾淨合併[^readme]。
- 衝突不會阻塞也不會被覆寫：衝突技能保留本機版本並列於「需注意」區，可選擇保留本機、使用遠端或兩者皆留，套用任何選擇前都會先建立安全快照[^readme]。
- 備份包含技能、標籤、預設組合、逐代理的技能開關；**不含**密鑰、機器特定設定、超過 100 MB 的技能以及 SQLite 資料庫[^readme]。

### 8.3 物件合併引擎（Object Merge Engine）

系統內建一套自製的三方合併引擎，以物件（技能）為單位處理合併，存放於 `src-tauri/src/core/merge/`，模組分工為：`protocol.rs`（協定標記與新舊客戶端識別）、`snapshot.rs`（由 Git 樹讀寫完整狀態）、`treebuild.rs`（由規劃的變更建立 Git 樹 OID）、`decision.rs`（逐技能決策）、`pending.rs`（衝突參照管理）、`apply.rs`（主流水線）、`resolve.rs`（衝突解決）、`validate.rs`（合併後結構驗證）[^merge]。

主流水線 `object_merge_pull_unlocked` 大致如下[^merge]：

```mermaid
flowchart TD
    P1["P1：將資料庫狀態投影為中繼資料檔案<br/>並提交任何未存的變更"] --> P2["P2：確保工作樹乾淨"]
    P2 --> F["擷取遠端分支"]
    F --> OLD["舊客戶端偵測<br/>容忍單親舊寫入（若樹可驗證），阻擋雙親線性合併"]
    OLD --> DIFF["讀取 base / ours / theirs 快照並比對"]
    DIFF --> PEND["交叉比對待處理衝突集合"]
    PEND --> FF["Fast-forward 防護<br/>（遠端未動到本地待決技能時才允許）"]
    FF --> DEC["逐技能決策：保留我方／採用遠端／衝突"]
    DEC --> BUILD["建立合併樹並驗證無孤兒節點"]
    BUILD --> BLOCK["檢查未追蹤或被忽略檔案是否會被覆寫"]
    BLOCK --> APPLY["原子化套用：寫入 applying 參照 → 比較並交換分支 → 檢出 → 升級暫存 → 清除標記"]
    APPLY --> REC["啟動時崩潰復原：偵測中斷套用，重播或將未完成工作保留於救援快照標籤"]
```

衝突以位於 `refs/skills-manager/conflict/<skill_id>` 的 Git 參照追蹤，並投影到 SQLite 的 `pending_conflicts` 資料表[^merge]。設定鍵 `merge_engine` 預設為 `object`（新引擎），可切換為 `system` 以退回舊的逐行 Git 合併[^merge]。

---

## 9. 網站同步技能（Well-Known）與安全限制

除 Git 與本機來源外，`well_known` 模組可透過網站上的 `/.well-known/agent-skills/index.json` 或 `/.well-known/skills/index.json` 發現技能（例如 skills.sh 市集的 `https://www.skills.sh/site/...` 參照）[^wellknown]。其支援兩種版本：

- **v1**：以檔案清單描述，逐檔下載並受總預算限制；
- **v2**：以壓縮檔描述，並驗證 SHA-256 摘要[^wellknown]。

安全限制包括：僅允許 HTTPS、下載上限 50 MB、解壓後上限 100 MB、最多 4,096 個項目、路徑深度預算、Zip Slip 與符號連結防護，以及 Windows 保留檔名過濾[^wellknown]。

---

## 10. 關鍵設計取捨與觀察

1. **「安裝／分組／部署」三階段分離**：中央庫只管理正本，預設組合只管分組，部署只管代理可見性。這讓同一技能可依需求部署到多個代理，且更換預設組合不會意外改動既有部署[^cli][^readme]。
2. **以 symlink 為預設、copy 為備援**：symlink 讓中央庫成為單一真相來源，但 Windows／WSL 的權限限制使部分情境退回複製；複製模式因此需要雜湊比對與「已編輯副本保護」機制來維持正確性[^readme][^sync]。
3. **不信任磁碟上的既有內容**：替換策略表、依類型移除、遞迴防護、Zip Slip 防護、略過符號連結等設計，顯示系統把「使用者或外部工具可能已在代理目錄放了東西」視為常態，並以授權等級而非直接覆寫來處理[^sync][^installer]。
4. **技能感知的 Git 合併**：一般 Git 合併以行為單位，對「資料夾即技能」的模型常產生無意義衝突；此系統改以技能為單位做三方決策，並以安全快照與崩潰復原機制降低資料遺失風險[^merge][^readme]。
5. **中繼資料可重建**：SQLite 資料庫不進備份，而是由技能檔案與標籤等檔案重建，備份內容因此保持可讀、可版本控管且不綁定特定機器[^readme]。

---

## 結語

Skills Manager 的運作邏輯本質上是把分散於數十種 AI 編碼代理的技能目錄，抽象為「中央正本 + 部署關係 + 預設組合」三層狀態，再以 symlink／複製引擎將正本投影到各代理目錄，並以 Git 為底層搭配自製的技能層級合併引擎完成備份與跨裝置同步。桌面應用與 CLI 共用同一 Rust 核心與 SQLite 資料庫，使代理工具本身也能透過 CLI 安全地管理自身技能[^readme][^cli]。

---

## 參考文獻

[^readme]: xingkongliang. (n.d.). *skills-manager* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager

[^repo]: xingkongliang. (n.d.). *skills-manager repository page*. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager

[^release]: xingkongliang. (2026-12-23). *skills-manager v1.48.0* [Release]. GitHub. https://github.com/xingkongliang/skills-manager/releases/latest

[^cargo]: xingkongliang. (n.d.). *Cargo.toml* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/Cargo.toml

[^central]: xingkongliang. (n.d.). *central_repo.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/central_repo.rs

[^store]: xingkongliang. (n.d.). *skill_store.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/skill_store.rs

[^migrations]: xingkongliang. (n.d.). *migrations.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/migrations.rs

[^installer]: xingkongliang. (n.d.). *installer.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/installer.rs

[^sync]: xingkongliang. (n.d.). *sync_engine.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/sync_engine.rs

[^tool]: xingkongliang. (n.d.). *tool_service.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/tool_service.rs

[^adapters]: xingkongliang. (n.d.). *tool_adapters.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/tool_adapters.rs

[^cli]: xingkongliang. (n.d.). *skills-manager-cli.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/bin/skills-manager-cli.rs

[^merge]: xingkongliang. (n.d.). *merge module* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/tree/main/src-tauri/src/core/merge

[^wellknown]: xingkongliang. (n.d.). *well_known.rs* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/xingkongliang/skills-manager/blob/main/src-tauri/src/core/well_known.rs
