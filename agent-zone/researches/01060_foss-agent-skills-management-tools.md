# 管理多個 Agent Skills（SKILL.md）的自由開源軟體工具調查

## 摘要

Agent Skills 是一種以 `SKILL.md` 為核心、用於擴充 AI 編碼代理能力的開放格式。當技能數量成長到數十甚至數百個時，手動在每個工具（Claude Code、Codex、Cursor、Crush 等）的目錄之間複製或建立符號連結便成為負擔。本報告彙整截至 2026-12-23 實際存在、採自由開源授權（多為 MIT）的工具，涵蓋萬用 CLI、桌面應用、套件管理器、安全掃描與 MCP 伺服器等類型，並附上已查證的 GitHub 星數與版本資訊。

## 背景：為何需要技能管理工具

Agent Skills 標準以含 YAML frontmatter 的 `SKILL.md` 描述技能，並可附帶資源檔案；不同代理工具會從各自的目錄（例如 `~/.claude/skills`、`~/.agents/skills`）載入技能[^spec]。由於各家路徑與格式略有差異，實務上需要一套「單一真實來源、同步到多個工具」的管理層，這正是下列工具的共通定位[^skills-cli]。

## 工具分類

```mermaid
mindmap
  root((Agent Skills 管理工具))
    通用 CLI 與套件管理器
      vercel-labs/skills
      SkillMD
      dotagents
      Skilz
      qvr
    桌面應用與視覺化管理
      xingkongliang/skills-manager
      jiweiyeah/Skills-Manager
      skills-hub
      Skill Zoo
      agent-skills-guard
    單一來源同步
      Skillshare
    輕量與實驗性工具
      Grimoire
      Quiver
      mode-io/skill-manager
      skill-sync
      ackness/skill-manager
```

## 主要工具詳述

### 1. vercel-labs/skills（`npx skills`）

目前生態系中星數最高的通用 CLI，GitHub 星數約 44,781，MIT 授權，以 TypeScript 撰寫，最新版本 v1.12.2 發佈於 2026-12-22[^vercel-skills]。提供 `add`、`find`、`install`、`sync`、`list`、`check`、`update`、`remove`、`init`、`config` 等指令，並以 `skills-lock.json`（含 SHA-256 內容雜湊與 Git commit SHA）鎖定版本以實現可重現安裝[^vercel-skills]。支援 70 種以上的代理工具。

### 2. xingkongliang/skills-manager

星數約 8,219，MIT 授權，以 Rust 與 Tauri 2 打造的桌面應用並附帶 CLI，最新版本 v1.48.0（2026-12-23）[^xkl-skills-manager]。核心功能包含統一技能庫、預設集（presets）、全域／專案／連結工作區、透過 Git 進行多裝置備份與同步，支援約 56 種代理工具，並內建可讓代理自行操作管理器的 `manage-skills` 技能[^xkl-skills-manager]。

### 3. runkids/skillshare

星數約 3,823，MIT 授權，Go 撰寫，最新版本 v0.38.8（2026-12-20）[^skillshare]。訴求「以宣告式設定作為單一真實來源，再以符號連結同步到所有目標工具」，同時管理技能、代理、MCP 連線、hooks 與外掛；內建 `skillshare audit` 安全稽核與 `skillshare ui` 網頁儀表板[^skillshare]。

### 4. qufei1993/skills-hub

星數約 1,938，MIT 授權，以 Rust 與 Tauri 打造，最新版本 v1.2.1（2026-12-20）[^skills-hub]。主打「安裝一次、隨處同步」，支援約 66 種 AI 編碼工具，可從 Git 儲存庫、本機資料夾或 `.skill` 壓縮檔匯入，並透過 GitHub、GitLab 或 Gitee 進行跨裝置同步[^skills-hub]。

### 5. jiweiyeah/Skills-Manager（`skm`）

星數約 1.1k（頁面顯示），MIT 授權，Rust 與 Tauri 桌面應用，並提供 `skm` CLI 供無頭或 SSH 環境使用[^jiweiyeah]。以符號連結同步到約 32 種工具，支援在命令面板中啟用／停用技能、瀏覽市集、AI 翻譯技能內容，以及 `skm doctor`、`skm fix` 等診斷指令[^jiweiyeah]。

### 6. bruc3van/agent-skills-guard

星數 391，MIT 授權，Rust 撰寫，最新版本 v1.3.7（2026-09-26）[^guard]。定位為技能安全掃描器與視覺化管理工具，可在安裝前檢查技能是否含危險指令，並提供市集瀏覽介面[^guard]。

### 7. getsentry/dotagents

星數 280，MIT 授權，TypeScript 撰寫，最新版本 v3.5.0（2026-11-22）[^dotagents]。以單一 `agents.toml` 宣告技能、MCP 伺服器、hooks、子代理與外掛，再寫入各代理工具的執行時設定；提供 `init`、`install`、`add`、`remove`、`sync`、`mcp`、`trust`、`doctor`、`list` 等指令，並具備來源信任白名單機制[^dotagents]。

### 8. luochang212/skill-zoo

星數 139，MIT 授權，TypeScript 與 Rust（Tauri）撰寫，最新版本 v1.5.1（2026-12-17）[^skill-zoo]。訴求輕量，主打跨 OpenCode、Codex 等代理工具管理技能[^skill-zoo]。

### 9. 其他值得關注的小型專案

- **jeffreytse/grimoire**：星數 48，MIT，Go，v0.4.0（2026-12-07）；以 `grimoire.toml` 與 `grimoire.lock` 管理技能套件，並提供語意合規檢查與 MCP 模式[^grimoire]。
- **skillmds/SkillMD**：星數 47，MIT，JavaScript，v1.5.2（2026-12-10）；CLI、MCP 伺服器與 GitHub Action 三合一，具 9 條 lint 規則、0–100 品質分數與安全掃描能力[^skillmd]。
- **SpillwaveSolutions/skilz-cli**：星數 39，MIT，Python，v1.10.0（2026-01-24）；跨 30 種以上代理的套件管理器，以 `.skilz-manifest.yaml` 追蹤安裝[^skilz]。
- **try-agora/qvr**：星數 26，MIT，Go，v0.30.0（2026-06-30）；鎖檔優先（`qvr.toml` + `qvr.lock`）、內容定址儲存、15 類安全偵測分類與 SARIF 匯出[^qvr]。
- **mode-io/skill-manager**：星數 21，MIT，Python 與 TypeScript；同時管理技能、MCP 伺服器、斜線指令與 CLI 工具，並具 LLM 安全掃描[^modeio]。
- **kheif/quiver**：星數 7，Apache-2.0，Go；將集中技能庫以 MCP 伺服器形式提供，內建語意搜尋與 hooks 注入[^quiver]。
- **ackness/skill-manager（`sm`）**：星數 2，MIT，Python，v0.3.0（2026-02-07）；支援 35 種以上代理（含 Crush），具三層下載策略與安全解除安裝[^ackness]。
- **vicode117/skill-sync**：星數 0，MIT，Rust，v0.1.0（2026-08-29）；以 `~/.agents/skills` 為正規儲存，提供衝突解決與逐技能啟用矩陣[^skillsync]。

## 選型建議

- **只要 CLI 與最大生態**：優先評估 `vercel-labs/skills`，星數與維護活性最高[^vercel-skills]。
- **需要圖形介面與多裝置備份**：`xingkongliang/skills-manager` 或 `skills-hub` 功能最完整[^xkl-skills-manager][^skills-hub]。
- **以宣告式設定同步多工具與 MCP**：`Skillshare` 與 `dotagents` 皆以一組設定檔驅動所有代理[^skillshare][^dotagents]。
- **重視安全稽核**：可搭配 `agent-skills-guard`、`SkillMD` 或 `qvr` 的掃描功能[^guard][^skillmd][^qvr]。
- **極簡或實驗性需求**：`Grimoire`、`Quiver`、`skill-sync` 等小專案可作為替代方案，但須留意其社群規模與維護頻率[^grimoire][^quiver][^skillsync]。

## 來源品質與限制

本報告的星數與版本資訊均於 2026-12-23 透過 GitHub 頁面與 API 查證，但星數會隨時間變動，引用時應重新確認。部分小型專案（星數低於 100）社群規模有限，採用前宜自行檢視授權、依賴與維護狀況。各工具所宣稱支援的代理工具數量多為專案自述，實際相容性可能因版本而異。

## 參考文獻

[^spec]: Open-Dot-Agents. (n.d.). *SKILL.md* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/Open-Dot-Agents/SKILL.md
[^skills-cli]: Vercel Labs. (2026). *skills* (Version 1.12.2) [Computer software]. GitHub. https://github.com/vercel-labs/skills
[^vercel-skills]: Vercel Labs. (2026). *skills* (Version 1.12.2) [Computer software]. GitHub. https://github.com/vercel-labs/skills
[^xkl-skills-manager]: Xingkongliang. (2026). *Skills Manager* (Version 1.48.0) [Computer software]. GitHub. https://github.com/xingkongliang/skills-manager
[^skillshare]: Runkids. (2026). *Skillshare* (Version 0.38.8) [Computer software]. GitHub. https://github.com/runkids/skillshare
[^skills-hub]: Qufei1993. (2026). *Skills Hub* (Version 1.2.1) [Computer software]. GitHub. https://github.com/qufei1993/skills-hub
[^jiweiyeah]: Jiweiyeah. (n.d.). *Skills-Manager* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/jiweiyeah/Skills-Manager
[^guard]: Bruc3van. (2026). *Agent Skills Guard* (Version 1.3.7) [Computer software]. GitHub. https://github.com/bruc3van/agent-skills-guard
[^dotagents]: Sentry. (2026). *dotagents* (Version 3.5.0) [Computer software]. GitHub. https://github.com/getsentry/dotagents
[^skill-zoo]: Luochang212. (2026). *Skill Zoo* (Version 1.5.1) [Computer software]. GitHub. https://github.com/luochang212/skill-zoo
[^grimoire]: Jeffrey Tse. (2026). *Grimoire* (Version 0.4.0) [Computer software]. GitHub. https://github.com/jeffreytse/grimoire
[^skillmd]: Skillmds. (2026). *SkillMD* (Version 1.5.2) [Computer software]. GitHub. https://github.com/skillmds/SkillMD
[^skilz]: SpillwaveSolutions. (2026). *Skilz CLI* (Version 1.10.0) [Computer software]. GitHub. https://github.com/SpillwaveSolutions/skilz-cli
[^qvr]: Try Agora. (2026). *qvr* (Version 0.30.0) [Computer software]. GitHub. https://github.com/try-agora/qvr
[^modeio]: Mode IO. (n.d.). *Skill Manager* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/mode-io/skill-manager
[^quiver]: Kheif. (n.d.). *Quiver* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/kheif/quiver
[^ackness]: Ackness. (2026). *Agent Skill Manager* (Version 0.3.0) [Computer software]. PyPI. https://pypi.org/project/agent-skill-manager/
[^skillsync]: Vicode117. (2026). *Skill Sync* (Version 0.1.0) [Computer software]. GitHub. https://github.com/vicode117/skill-sync
