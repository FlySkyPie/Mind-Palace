# nono 如何處理代理程式的設定檔、技能與組態檔

## 摘要

**nono**（`nolabs-ai/nono`）是一套以作業系統核心強制實作的代理程式執行期安全沙箱，截至 2026-12-19，其 GitHub 倉庫約有 5.5k stars、366 forks[^nono-repo]。nono 對「代理程式自己的 config、skill 等組態檔」採用的是**三層分離**的處理方式，而不是把設定檔收斂成單一格式或集中管理：

1. **沙箱邊界授權**：由 profile 明確列出代理程式設定目錄（例如 `~/.claude`、`~/.codex`、`~/.opencode`）的讀寫權限，並以內建 deny group 保護憑證與 shell 設定等敏感路徑[^profiles-groups][^claude-policy]。
2. **供應鏈信任驗證**：由 `trust-policy.json` 的 `includes` glob 指定哪些設定檔／技能檔（例如 `SKILLS*`、`CLAUDE*`、`.claude/**/*.md`）必須具備 Sigstore 簽章，於沙箱啟動時驗證，未簽章或遭竄改者預設直接拒絕啟動[^trust]。
3. **套件化佈建（packs + wiring）**：透過 registry 發佈的 pack 以 `package.json` 宣告 `profile`、`plugin`、`instruction`、`trust_policy`、`groups` 等 artifact，並以 `write_file`、`symlink`、`json_merge` 等 wiring 指令，把技能、hook、設定片段安全地安裝或連結進代理程式的設定目錄；整個 pack 以 Sigstore（keyless OIDC）簽章，安裝時驗證簽章者與 namespace 綁定[^managing-packs][^package-publishing]。

整體而言，nono 不把技能與設定檔當成「無害的文字」，而是當成**需要授予檔案權限、需要驗證來源與完整性、且可以像套件一樣發佈與移除的執行期供應鏈產物**。

## 1. nono 的定位與支援的代理程式

nono 是一套零信任、零設定、低延遲的 agent runtime security 工具，支援 macOS、Linux 與 Windows（WSL2），以單一非特權執行檔運作，不需要 root；其核心強制機制在 Linux 為 Landlock + seccomp，在 macOS 為 Seatbelt[^nono-repo]。nono 官方標榜「bring your own agent」，支援的代理程式包含 Claude Code、Codex、Copilot、OpenCode、Goose、OpenClaw、Hermes、Pi，以及以 ADK、Mastra、Pydantic AI、LangChain 等框架自訂的代理程式[^nono-repo]。各代理程式的 profile 與整合套件由 `registry.nono.sh` 提供[^nono-repo][^managing-packs]。

## 2. nono 自身的設定檔佈局

nono 自己的設定根目錄為 `$XDG_CONFIG_HOME/nono/`（未設定時為 `~/.config/nono/`），其配置方式如下[^environment]：

| 路徑 | 用途 |
|------|------|
| `~/.config/nono/config.toml` | 全域 TOML 設定（例如 `[updates] check = false`） |
| `~/.config/nono/profiles/` | 使用者撰寫的 profile（`*.json` 或 `*.jsonc`） |
| `~/.config/nono/packages/<namespace>/<name>/` | 由 `nono pull` 安裝的已驗證 pack（profile、plugin、hook、skill 等） |
| `~/.config/nono/trust-policy.json` | 使用者層級的信任政策（信任錨點） |
| `~/.config/nono/trust/` | 檔案式簽章金鑰（例如 `default.pem`） |
| `~/.config/nono/hooks/` | session hook 腳本的建議放置位置 |

此外，前次報告已指出 nono 另外提供 `nono run`、`nono pull`、`nono profile`、`nono trust` 等 CLI 指令操作這些檔案[^nono-repo][^trust]。

## 3. 第一層：以 profile 界定代理程式設定檔的檔案邊界

### 3.1 profile 的來源與繼承

nono 的 profile 有三種來源[^profiles-groups]：

| 來源 | 位置 | 信任層級 |
|------|------|----------|
| 內建 profile | 編譯於 nono 執行檔內 | 基礎，已審核的預設值 |
| Pack profile | `~/.config/nono/packages/<ns>/<name>/`，以 `<namespace>/<name>` 定址 | 基礎，已簽章套件的預設值 |
| 使用者 profile | `~/.config/nono/profiles/*.json` 或 `*.jsonc` | 使用者自訂 |

使用者 profile 可用 `extends` 繼承其他 profile（可為字串或陣列，鏈結上限 10 層），陣列欄位聯集去重、單值欄位右側覆寫、map 合併（子層優先）[^environment][^profiles-groups]。Profile 的 `filesystem` 支援 `allow`（讀寫）、`read`、`write`、`allow_file`、`read_file`、`write_file`、`deny` 與 `bypass_protection`；另外有 `groups`（含 `include` / `exclude`）、`network`、`environment`、`env_credentials`、`workdir`、`session_hooks`、`rollback`、`skipdirs` 等區塊[^profiles-groups][^environment]。

### 3.2 代理程式設定目錄的授權方式

以官方 `nolabs-ai/claude` pack 的 `policy.json` 為例，其 `extends` 為 `default`，`workdir.access` 為 `readwrite`，對 Claude Code 自身的組態目錄授予以下權限[^claude-policy]：

| 欄位 | 路徑 | 說明 |
|------|------|------|
| `filesystem.allow` | `$HOME/.claude` | Claude Code 狀態、debug log、專案設定 |
| `filesystem.allow` | `$HOME/.local/state/claude/locks` | Claude 鎖檔目錄 |
| `filesystem.allow` | `$HOME/.cache/claude` | Claude 快取 |
| `filesystem.allow` | `$NONO_CONFIG/profile-drafts` | 供代理程式撰寫 profile 草稿 |
| `filesystem.allow` | `$HOME/Library/Keychains`（macOS） | 憑證儲存，搭配 `bypass_protection` |
| `filesystem.read` | `$NONO_PACKAGES` | 唯讀讀取 pack store |
| `filesystem.read` | `$NONO_CONFIG/profiles` | 唯讀讀取使用者 profile |
| `filesystem.allow_file` | `$HOME/.claude.json`、`$HOME/.claude.json.lock`、`$HOME/.claude.lock` | 設定檔與鎖檔 |
| `filesystem.unix_socket_dir_bind` | `$XDG_RUNTIME_DIR/cc-socks`（Linux） | Claude 的 Unix socket 目錄 |

同時，profile 以 `environment.set_vars` 設定 `CLAUDE_CODE_TMPDIR=$HOME/.claude/tmp`、`TMPDIR=$HOME/.claude/tmp/claude-$UID`、`LC_MESSAGES=C`，並透過 `session_hooks.before` 執行 `$PACK_DIR/bin/ensure-dirs.sh`，在沙箱啟動前先建立必要目錄；`security` 設定 `signal_mode: isolated`、`capability_elevation: false`；`open_urls` 限制可開啟的來源網域；`rollback` 排除 `node_modules`、`.next`、`__pycache__`、`target` 等目錄[^claude-policy]。

官方文件對 Claude Code 的整合另有兩點說明[^claude-client]：

- **自訂 `CLAUDE_CONFIG_DIR`**：若使用非預設設定目錄，必須同時授予該目錄與其兄弟目錄 `$CLAUDE_CONFIG_DIR.lock`（Claude Code 在 OAuth token 更新協調時會建立該目錄），例如 `nono run --profile nolabs-ai/claude --allow ~/.claude-work --allow ~/.claude-work.lock -- claude`。
- **設定檔遷移**：文件指出 nono 使用預設設定目錄時會設定 `CLAUDE_CONFIG_DIR=~/.claude`，並設定 `CLAUDE_SECURESTORAGE_CONFIG_DIR` 為空字串，同時把舊版 `~/.claude.json` 遷移至 `~/.claude/.claude.json` 並以 symlink 保留相容性。**注意**：此為文件描述，實際 `nolabs-ai/claude` 的 `policy.json` 中並未出現 `CLAUDE_CONFIG_DIR` 的 `set_vars` 設定，兩者存在版本落差，使用前應以實際 CLI 版本驗證[^claude-client][^claude-policy]。

其他代理程式的 pack 也採相同模式授予各自設定目錄[^profiles-groups]：

- **Codex**（`nolabs-ai/codex`）：授予 `~/.codex`、`~/.agents`、`$NONO_CONFIG/profile-drafts` 讀寫，平台快取讀寫，macOS Keychains 搭配 bypass，支援 OAuth2 登入。
- **OpenCode 2**（`nolabs-ai/opencode`）：授予 `~/.opencode` 唯讀，OpenCode 的 config、cache、data、state 目錄讀寫。
- **OpenCode 1**（`nolabs-ai/opencode-v1`）：與 v2 相同的 runtime groups，授予 OpenCode 安裝、config、cache、data、state 目錄讀寫。
- **OpenClaw**（`nolabs-ai/openclaw`）：授予 `~/.openclaw`、`~/.config/openclaw`、`~/.local`、`$TMPDIR/openclaw-$UID` 讀寫。

### 3.3 敏感組態檔的保護

nono 內建多個 deny group 以避免代理程式直接碰觸敏感檔[^profiles-groups][^environment]：

- 憑證類：`deny_credentials`、`deny_keychains_macos`、`deny_keychains_linux`
- 瀏覽器資料：`deny_browser_data_macos`、`deny_browser_data_linux`
- 系統私有資料：`deny_macos_private`
- Shell 歷史與設定：`deny_shell_history`、`deny_shell_configs`
- 其他：`unlink_protection`（全域禁止刪檔）、`dangerous_commands` 系列

使用者若確有必要，可以透過 `filesystem.bypass_protection` 搭配明確的 filesystem 或 Unix socket 授權對 deny group 打洞，但 `bypass_protection` 本身不授予存取權[^profiles-groups]。

另外值得注意的是，profile 中的 `binary` 欄位（指定要執行的執行檔）**只對使用者自訂 profile 有效**，對 pack profile 與內建 profile 會被忽略，避免套件層級偷偷替換代理程式執行檔[^environment]。

## 4. 第二層：Trust 與技能簽章機制

### 4.1 驗證的對象與流程

nono 的 trust 系統在沙箱啟動前，會掃描符合 trust policy `includes` glob 的檔案並逐一驗證簽章；任何 instruction 檔、設定檔、腳本、模板都可以納入，文件中明確列出的例子包含 `CLAUDE.md`、`SKILLS.md`、hooks、`.claude/**` 內容等。驗證流程如下[^trust]：

1. 以 SHA-256 計算檔案 digest
2. 檢查 blocklist（命中者一律拒絕，即使 enforcement 為 `warn` 或 `audit`）
3. 載入並驗證對應的 `.bundle`（Sigstore bundle v0.3）
4. 比對簽章者身分是否符合信任政策中的 publisher
5. 全部通過才放行執行；若 `enforcement` 為 `deny` 而有任何一項失敗，沙箱中止並輸出診斷

檔案探索**不尊重 `.gitignore`**，避免被隱藏的檔案逃過驗證；為降低啟動延遲，`.git`、`node_modules`、`target`、`dist` 與常見快取目錄會被跳過，並可用 `--skip-dir` 或 profile 的 `skipdirs` 擴充跳過清單[^trust]。

### 4.2 `trust-policy.json` 的結構

`trust-policy.json` 位於專案根目錄，與沙箱用的 `policy.json` 分開。主要欄位如下[^trust]：

```json
{
  "predicate": "https://nono.sh/attestation/trust-policy/v1",
  "includes": ["SKILLS*", "CLAUDE*", "*.py", ".claude/**/*.md"],
  "publishers": [
    {
      "name": "local-dev",
      "key_id": "default",
      "public_key": "<BASE64_DER_SPKI>"
    }
  ],
  "blocklist": {
    "digests": [
      {
        "sha256": "a1b2c3...",
        "description": "Known malicious SKILLS.md variant",
        "added": "2026-02-20"
      }
    ],
    "publishers": []
  },
  "enforcement": "deny"
}
```

- `includes`：glob 樣式陣列，指定受驗證的檔案[^trust]。
- `publishers`：受信任的簽章者。可分為兩種：
  - **keyed**：以 `key_id` + `public_key`（Base64 DER SPKI，可由 `nono trust export-key` 匯出）比對[^trust]。
  - **keyless（OIDC）**：以 Fulcio 憑證中的身分宣告比對，欄位包含 `issuer`、`repository`（支援 `org/*` 通配）、`workflow`（支援 `*`）、`ref_pattern`（例如 `refs/tags/v*`）[^trust]。
- `enforcement`：`deny`（硬拒絕，代理程式不啟動）、`warn`（記錄警告、允許繼續）、`audit`（允許存取、記錄結果供事後審查）[^trust]。

### 4.3 簽章格式：keyed 與 keyless

簽章產物為 Sigstore bundle v0.3（`.bundle` 副檔名）[^trust]：

- **Per-file sidecar（預設）**：如 `SKILLS.md.bundle`、`trust-policy.json.bundle`；子目錄檔案如 `src/config.py` 則為 `src/config.py.bundle`。
- **Multi-subject**：使用 `--multi-subject` 時產生單一 `.nono-trust.bundle` 涵蓋所有主體；但 `trust-policy.json.bundle` 永遠維持 per-file。

金鑰模式有三種[^trust]：

| 模式 | 金鑰儲存 | 適用場景 |
|------|----------|----------|
| keyed（keystore） | 系統 keystore（macOS Keychain / Linux Secret Service） | 桌面環境，預設 |
| keyed（file） | 本機檔案（權限 0600），以 `--keyref file:///path/to/key.pem` 指定 | headless Linux、容器、SSH 主機 |
| keyless（OIDC） | 短效金鑰 + Fulcio 憑證 + Rekor transparency log | CI/CD（例如 GitHub Actions 搭配 `permissions: id-token: write`） |

### 4.4 三層合併與信任錨點

信任政策分三層：內建（編譯於執行檔）、使用者（`~/.config/nono/trust-policy.json`）、專案（`<project-root>/trust-policy.json`）[^trust][^environment]。合併規則為：publishers、blocklist digests、includes 皆取聯集；`enforcement` 取最嚴格者（`deny` > `warn` > `audit`）；**專案層級政策不得弱化使用者層級或內建政策**。文件強調使用者層級政策定義「你信任誰」（publishers、enforcement floor、blocklist），專案層級只定義「要驗哪些檔案」（includes）；若只有專案層政策而無使用者層政策，nono 會提出警告，指出專案政策缺乏信任錨點[^trust]。

### 4.5 驗證失敗與執行期攔截

- **啟動前掃描**：若 `enforcement=deny` 且有檔案未簽章、遭竄改或被列入 blocklist，沙箱中止、代理程式不啟動[^trust]。
- **Linux 執行期攔截**：在 supervised 模式下，seccomp-notify supervisor 會攔截每個 `openat()`；若目標路徑符合 include pattern，supervisor 會在允許讀取前驗證 bundle，未通過者回傳 `EPERM`。驗證結果以 (path, inode, mtime, size) 快取；工作階段中途出現的檔案（例如 `curl` 或 `git pull` 下載）會在第一次開啟時驗證[^trust]。
- **macOS 啟動時強制**：僅在啟動時驗證，並為每個已驗證檔案在 Seatbelt profile 中加入 `(deny file-write-data ...)` 規則，讓檔案在工作階段中結構性不可寫；macOS 沒有執行期 open 攔截[^trust]。
- **開發覆寫**：`--trust-override`（或 `NONO_TRUST_OVERRIDE=1`）仍會驗證並記錄結果，但把失敗降級為警告；此選項只能由 CLI 使用，不能寫在 profile 或 trust policy[^trust]。

需注意的是，簽章與信任驗證僅能證明**來源（provenance）與完整性（integrity）**，不證明內容本身安全或正確[^trust]。

### 4.6 相關 CLI 指令

| 指令 | 用途 |
|------|------|
| `nono trust init --include <glob> [--user]` | 產生 `trust-policy.json` |
| `nono trust keygen [--id <name>] [--keyref <uri>]` | 產生 ECDSA P-256 金鑰 |
| `nono trust sign <file> [--all] [--multi-subject] [--keyless]` | 簽章單檔或全部符合政策檔案 |
| `nono trust sign-policy [--user]` | 對 `trust-policy.json` 本身簽章（修改後必跑） |
| `nono trust verify <file> [--all]` | 驗證簽章 |
| `nono trust list` | 列出符合政策的檔案與其驗證狀態（VERIFIED / UNSIGNED 等） |
| `nono trust export-key [--pem]` | 匯出公鑰供政策使用 |

以上皆取自官方 trust 文件[^trust]。

## 5. 第三層：Pack、藝術品（artifacts）與 wiring

### 5.1 Pack 與 registry

nono 透過 `registry.nono.sh`（預設 API 為 `https://registry.nono.sh/api/v1`）發佈與安裝 agent pack；pack 被安裝到 `~/.config/nono/packages/<namespace>/<name>/`，並以 `nono pull <namespace>/<name>` 取得、`nono run --profile <namespace>/<name> -- <agent>` 執行[^managing-packs][^package-publishing]。Pack profile 不能以裸名稱遮蔽或別名使用，公開 profile 必須設定 `install_as` 等於套件名稱[^package-publishing]。

### 5.2 `package.json` 與 artifact 類型

每個 pack 根目錄必須有 `package.json`，必要欄位為 `schema_version`（目前為 1）、`name`、`version`（必須為合法 semver），另有 `description`、`license`、`platforms`、`min_nono_version`、`keywords`、`wiring` 等選填欄位[^package-publishing]。

支援的 artifact 類型[^package-publishing]：

| `type` | 用途 | 備註 |
|--------|------|------|
| `profile` | nono 沙箱 profile | 公開 profile 必須設定 `install_as` |
| `instruction` | Markdown 指示檔（例如 `CLAUDE.md`） | 設定 `placement: "project"` 時，`nono pull --init` 會複製到目前工作目錄 |
| `trust_policy` | trust policy bundle | 合併進使用者本機信任狀態 |
| `groups` | 額外的 capability group | 必填 `prefix` 避免與內建 group 衝突 |
| `plugin` | 位於 pack store 相對路徑的檔案（plugin manifest、hook、skill 等） | 無 `install_dir` 時留在 pack store，透過 symlink 暴露；有 `install_dir` 時會散佈複製到使用者家目錄 |

### 5.3 wiring：套件如何注入技能、hook 與設定

Pack 透過 `wiring` 陣列描述「如何接線到代理程式的設定環境」，由 CLI 在 `nono pull` / `nono resolve` 時執行，並可在 `nono remove` 時反轉[^managing-packs][^package-publishing]。主要動作有三種：

- **`write_file`**：把 pack 內檔案複製到代理程式設定目錄，例如把 `skills/nono-sandbox/SKILL.md` 寫入 `$HOME/.dsh/skills/nono-sandbox/SKILL.md`，或把 `hooks/hooks.json` 寫入 Claude Code 的插件目錄[^managing-packs]。
- **`symlink`**：從代理程式設定目錄建立 symlink 指向 pack store（`$PACK_DIR`），例如 OpenCode 的 `$XDG_CONFIG_HOME/opencode/skills/nono-sandbox` → `$PACK_DIR/skills/nono-sandbox`，或 Claude Code 的 `$HOME/.claude/plugins/cache/$NS/nono/<version>` → `$PACK_DIR`[^managing-packs]。
- **`json_merge`**：把 patch JSON 合併進代理程式設定檔，例如更新 `~/.claude/plugins/known_marketplaces.json`、`~/.claude/plugins/installed_plugins.json`、`~/.claude/settings.json`（寫入 `enabledPlugins["nono@nolabs-ai"]`）[^managing-packs][^claude-client]。

`wiring` 路徑支援 `$PACK_DIR`、`$NS`、`$NONO_CONFIG`、`$HOME`、`$XDG_CONFIG_HOME` 等變數與 `when` 平台謂詞[^managing-packs][^package-publishing]。Claude pack 的 marketplace、cache、plugin 安裝紀錄全部以 symlink 或 registry entry 指回 pack store，**pack store 是唯一真實來源**；`nono remove nolabs-ai/claude` 會移除 pack store 目錄、marketplace 目錄、cache 子樹、相關 JSON 條目與 `enabledPlugins` 開關，還原成安裝前狀態[^claude-client][^managing-packs]。

Codex pack 則寫入 `~/.codex/config.toml` 的**圍籬區塊**（以 `# >>> nono:nolabs-ai-codex >>>` / `# <<< ... <<<` 標記），內容包含 `developer_instructions`、`marketplaces.nolabs-ai` 註冊與 `plugins."nono@nolabs-ai"` 啟用；重新 pull 或 remove 不會動到區塊外的設定[^managing-packs]。

### 5.4 套件簽章與安裝驗證

`nono pull` 的安裝流程包含[^managing-packs][^package-publishing]：

1. 從 registry 取得 pull manifest。
2. 下載 artifacts 與對應 `.bundle` 簽章檔。
3. 在本機驗證 Sigstore bundle（keyed 或 keyless）。
4. 驗證簽章所屬 repository 的 org 必須與 pack namespace 相符（namespace binding）。
5. 將簽章者身分釘選於本機 lockfile。
6. 安裝至 pack store 並執行 wiring。

發佈端則採 GitHub OIDC 的信任發佈握手：GitHub 發放 OIDC token → action 把 token 送到 `POST {registry-url}/auth/oidc/exchange`（附 `package_namespace`、`package_name`）→ registry 比對 trusted publisher（repository、workflow、ref pattern、environment）→ 回傳短效上傳 token[^package-publishing]。Action 以 `nono trust sign --keyless` 對每個檔案簽章；trust 決策來自簽章 bundle 與 publisher 身分，而非 registry 本身[^package-publishing]。

### 5.5 代理程式端的配套：技能與 hook

除安裝檔案外，pack 也會掛入協助推斷沙箱問題的 hook 與技能。以 Claude pack 為例，其插件透過 `hooks/hooks.json` 註冊兩個 hook[^claude-client]：

- `PostToolUseFailure`：當 Read/Write/Edit/Bash 工具觸發沙箱拒絕時，注入 `additionalContext`，告知 Claude 這是 nono 沙箱邊界、列出允許路徑，並指示執行 `nono why` 診斷。
- `PostToolUse`（Bash）：針對含權限拒絕訊息的 Bash 輸出做相同處理。

同時 pack 附帶 `skills/nono-sandbox/SKILL.md`，教導代理程式在沙箱內偵測 `NONO_CAP_FILE`、先用 `nono why` 查詢原因、建議以 `--allow` 或建立 profile 修正，而不要建議 `chmod` 或重試相同動作[^tool-sandbox]。Codex pack 則因 Codex 會在 TUI 顯示 hook 輸出，改用 `nono-sandbox` 技能加受管理的 `developer_instructions`，hook 腳本僅保留為相容用途[^managing-packs]。官方 Claude 文件也建議以 nono 作為唯一沙箱層；若保留 Claude Code 內建沙箱，應設 `allowUnsandboxedCommands: false` 關閉其逃逸開關[^claude-client]。

## 6. 設計重點整理

| 面向 | nono 的做法 |
|------|-------------|
| 設定檔格式 | 不統一、不轉換；尊重各代理程式原生格式（JSON、TOML、Markdown、hooks、skills） |
| 設定檔存取 | 以 profile 的 filesystem grant 明確授權每個設定目錄與檔案，預設以 deny group 擋敏感路徑 |
| 技能與指示檔完整性 | 以 trust policy + Sigstore bundle 驗證來源與完整性；啟動前掃描，Linux 另做 `openat` 執行期攔截 |
| 發佈與散佈 | 以 pack（`package.json` + artifacts + wiring）封裝 profile、技能、hook、指示與信任政策，經 registry 簽章發佈 |
| 安裝與移除 | wiring 宣告式接線（寫檔、symlink、JSON 合併），`nono remove` 可反轉 |
| 代理程式自我修復能力 | pack 注入技能與 hook，教導代理程式以 `nono why` 診斷而非猜測 |

## 7. 對自訂代理程式（以 Crush 為例）的啟示

依官方文件推導，若要把同樣模式套用到沒有官方 pack 的代理程式（例如 Crush），可採以下做法：

1. **撰寫使用者 profile**：將 Crush 的設定與資料目錄（例如 `~/.config/crush`、`~/.local/share/crush`）列入 `filesystem.allow`，並用 `environment.set_vars` 控制暫存目錄；其他需求以 `extends` 疊加[^profiles-groups][^environment]。
2. **保護設定檔內容**：若 Crush 的 `crushrc` 或技能檔被視為高風險執行內容，可在專案層 `trust-policy.json` 的 `includes` 納入對應 glob，並先用 `nono trust init`、`nono trust sign` 簽章[^trust]。
3. **以 pack 封裝**：若要團隊共用，可仿照 `nolabs-ai/claude` 的 `package.json` 結構，將 profile、技能、hook 與 wiring 打包後發佈到私有 registry 或本地目錄[^package-publishing][^managing-packs]。

此段為依 nono 文件推導的通用流程，並非 nono 內建的 Crush 整合；實際可行路徑需以實際版本驗證。

## 8. 限制與注意事項

- **信任不等於安全**：簽章只證明 provenance 與 integrity，不保證內容沒有惡意或錯誤[^trust]。
- **平台差異**：Linux 有執行期 `openat` 攔截；macOS 僅在啟動時驗證，之後新出現的符合 include 檔案若父目錄可讀仍可被讀取[^trust]。
- **文件與實作落差**：Claude 客戶端文件稱 nono 會設定 `CLAUDE_CONFIG_DIR`，但 `nolabs-ai/claude` 的 `policy.json` 並未列出此設定；此類差異可能來自版本演進，實務上應以實際安裝的 pack 與 CLI 行為為準[^claude-client][^claude-policy]。
- **Pack profile 限制**：pack 與內建 profile 不能設定 `binary` 欄位（會被忽略），只有使用者自訂 profile 可指定執行檔[^environment]。
- **`.gitignore` 不適用於信任掃描**：這代表被忽略的檔案仍會被驗證，但也可能增加啟動掃描成本，需以 `skipdirs` 或 `--skip-dir` 控制[^trust]。

## 參考資料

[^nono-repo]: nolabs-ai. (n.d.). nono [Computer software]. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono

[^trust]: nolabs-ai. (n.d.). Trust & attestation. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/trust.mdx

[^tool-sandbox]: nolabs-ai. (n.d.). Tool sandbox. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/tool-sandbox.mdx

[^profiles-groups]: nolabs-ai. (n.d.). Profiles and groups. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/profiles-groups.mdx

[^managing-packs]: nolabs-ai. (n.d.). Managing packs. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/managing-packs.mdx

[^package-publishing]: nolabs-ai. (n.d.). Package publishing. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/package-publishing.mdx

[^environment]: nolabs-ai. (n.d.). Environment and configuration. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/environment.mdx

[^claude-client]: nolabs-ai. (n.d.). Claude Code. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/clients/claude.mdx

[^claude-policy]: nolabs-ai. (n.d.). Claude pack policy.json. nono-packs. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono-packs/blob/main/claude/policy.json
