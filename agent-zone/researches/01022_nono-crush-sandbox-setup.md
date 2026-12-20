# 以 nono 沙箱執行 Charmbracelet Crush 的設定指南

## 摘要

本文說明如何將 **nono**（`nolabs-ai/nono`）這個以作業系統核心強制實作的代理程式沙箱，與 **Crush**（`charmbracelet/crush`）這個終端機 AI 編碼代理程式搭配使用。結論是：nono 官方文件與 registry 目前沒有 Crush 專屬設定檔（profile），但 nono 設計上可沙箱化任意 CLI，因此可自行撰寫 profile 包住 `crush` 執行檔，並用 nono 的網路白名單與憑證機制限制其行為[^nono-readme][^nono-quickstart][^nono-registry][^crush-readme]。截至 2026-12-19，GitHub 上 nono 約有 5.5k stars、Crush 約有 29.8k stars[^nono-readme][^crush-readme]。

> 重要相容性提醒：Crush 並未使用 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` 環境變數來改寫 API 端點[^crush-providers-index]，而 nono 的「代理式憑證注入」正是透過這兩個變數把流量導向本機代理[^nono-credential]。因此若直接啟用 nono 的 `network.credentials` 代理注入，Crush 可能仍連向官方 API 而收到 phantom token，導致認證失敗。實務上建議先採用「環境變數傳遞 API key + nono 網路白名單」的簡單方案；若要使用代理式憑證注入，需在 Crush 的 `crushrc` 中以 `provider add --base-url "$OPENAI_BASE_URL"` 這類方式動態註冊自訂 provider（詳見本文第 8 節，屬依文件推導、未經實測的進階方案）。

## 1. 背景：兩個工具的角色

### 1.1 nono

nono 是一套 agent runtime 安全工具，以 Linux 的 Landlock LSM（核心 5.13 以上）與 macOS 的 Seatbelt 提供核心層級的行程隔離，且以單一非特權執行檔運作、不需 root[^nono-readme]。其功能包含工具沙箱、憑證注入、網路存取控制、Sigstore 供應鏈驗證、密碼學稽核與原子回滾，並提供「自帶代理程式（bring your own agent）」模式，可沙箱化 Claude Code、Codex、OpenCode、Pi 等既有代理程式，或任意自訂 CLI[^nono-readme][^nono-quickstart]。

nono 的沙箱套用於整個行程樹，因此 Crush 啟動的子行程（shell 指令、MCP stdio 伺服器、LSP 伺服器）也會繼承相同限制[^nono-quickstart]。

### 1.2 Crush

Crush 是 Charm 所開發的終端機 AI 編碼代理程式，以單一 binary 執行，支援 macOS、Linux、Windows、BSD 等平台[^crush-readme]。Crush 使用 Bash 語法的 `crushrc` 作為主要設定格式，內建 `provider`、`model`、`mcp`、`lsp`、`hook`、`permissions`、`option` 等命令；設定檔搜尋優先序為專案 `.crushrc`、專案 `crushrc`、全域 `~/.config/crush/crushrc`[^crush-config]。Crush 的程式狀態與資料預設存放於 `~/.local/share/crush`（或 `$XDG_DATA_HOME/crush`）[^crush-config]。Crush 也支援 hooks 與 Agent Skills，且其設定檔被官方視為「受信任的程式碼」，因為 `$(...)` 會在載入時執行[^crush-config]。

### 1.3 為何要搭配

Crush 本身具有工具權限控管（例如 `--yolo` 會跳過權限詢問，但危險命令仍封鎖；`--sysadmin` 則連危險命令都允許）[^crush-cli]。nono 提供的是更底層、由核心強制的防線：即使代理程式或子行程被誘導執行未授權存取，核心仍會拒絕越界的檔案、網路與憑證存取[^nono-readme]。兩者結合可形成「代理程式層權限 + 核心層沙箱」的雙層防護。

## 2. 整體架構

```mermaid
flowchart TD
    U[使用者] -->|執行 nono run --profile crush| N[nono CLI]
    N -->|解析 profile 並套用 Landlock/Seatbelt| S[沙箱化行程樹]
    S --> C[crush]
    C --> T[Crush 工具：shell、edit、view]
    C --> M[MCP stdio 伺服器]
    C --> L[LSP 伺服器]
    C -->|HTTPS| P[nono 本機網路代理]
    P -->|白名單網域| A[LLM API / GitHub / 套件庫]
    C --> D[~/.local/share/crush]
    C --> K[~/.config/crush/crushrc]
```

## 3. 前置條件與安裝

### 3.1 系統需求

- Linux：需 Landlock LSM，核心 5.13 以上；或 macOS：使用 Seatbelt；Windows 需透過 WSL2[^nono-readme]。
- 需可執行 `crush` 與 `nono` 二進位檔。

### 3.2 安裝 nono

最簡單的方式是官方安裝腳本[^nono-install]：

```bash
curl -fsSL https://nono.sh/install.sh | sh
```

macOS / Linux 也可用 Homebrew[^nono-install]：

```bash
brew install nono
```

其他套件來源包含 Debian/Ubuntu `.deb`、Fedora COPR、Arch AUR 的 `nono-ai-bin`、Nix flake 與 nixpkgs 的 `pkgs.nono`；從原始碼建置需 Rust 1.95 以上[^nono-install]。

### 3.3 安裝 Crush

依平台選擇一種方式[^crush-readme]：

```bash
# macOS / Linux Homebrew
brew install charmbracelet/tap/crush

# npm
npm install -g @charmland/crush

# Arch AUR
yay -S crush

# Go
go install github.com/charmbracelet/crush@latest
```

Windows 可用 winget 或 scoop；FreeBSD 可用 `pkg install crush`；其他平台可從 GitHub Releases 下載[^crush-readme]。

安裝後先確認 `crush` 與 `nono` 都在 `PATH` 中，並執行 `nono --version` 與 `crush --version`。

## 4. 最快驗證：不寫 profile 的臨時沙箱

nono 可直接以命令列旗標沙箱化任意指令；`--` 用來分隔 nono 旗標與要執行的命令[^nono-quickstart]：

```bash
# 允許存取目前工作目錄，並套用 minimal 網路白名單（僅 LLM API）
nono run --allow-cwd --network-profile minimal -- crush
```

若要在離線環境測試 Crush 啟動與檔案操作，可封鎖網路[^nono-quickstart]：

```bash
nono run --allow . --block-net -- crush
```

`minimal` 網路設定檔僅包含 `llm_apis` 群組，允許 `api.openai.com`、`api.anthropic.com` 等 LLM API[^nono-network]。若 Crush 需要抓取 GitHub 或安裝套件，改用 `developer` 網路設定檔，或額外加上 `--allow-domain`：

```bash
nono run --allow-cwd \
  --network-profile developer \
  --allow-domain 'https://github.com/my-org/**' \
  -- crush
```

nono 的網路設定檔會自動啟動本機代理，並在子行程環境中設定 `HTTP_PROXY` / `HTTPS_PROXY`；代理使用每次執行產生的 256-bit session token，子行程必須在請求中帶上該 token[^nono-network]。

## 5. 建立 Crush 專屬 nono profile

臨時旗標適合試用，長期使用建議建立 profile 以固定檔案系統、網路與環境變數政策。nono 官方 registry 目前沒有 `nolabs-ai/crush` 或 charmbracelet 相關 pack，且官方文件支援清單未列出 Crush[^nono-registry][^nono-quickstart]，因此需自行建立。

### 5.1 先確認 Crush 可執行檔路徑

```bash
command -v crush
```

將下方 profile 的 `binary` 改成實際路徑，例如 `/usr/local/bin/crush` 或 `$HOME/.local/bin/crush`。nono 提供 `$HOME`、`$WORKDIR`、`$XDG_CONFIG_HOME` 等環境變數展開，可用於 profile 路徑[^nono-profile]。

### 5.2 產生與編輯 profile

可用 nono 指令產生骨架[^nono-profile]：

```bash
nono profile init crush --extends default --full
# 預設寫入 ~/.config/nono/profiles/crush.json
```

或直接建立 `~/.config/nono/profiles/crush.json`，內容如下（JSONC 格式，支援註解）[^nono-profile][^nono-groups][^nono-network]：

```jsonc
{
  "$schema": "./nono-profile.schema.json",
  "extends": "default",
  "meta": {
    "name": "crush",
    "description": "Charmbracelet Crush sandbox profile"
  },
  "binary": "/usr/local/bin/crush",
  "workdir": {
    "access": "readwrite"
  },
  "groups": {
    "include": [
      "git_config",
      "user_tools"
    ]
  },
  "filesystem": {
    "read": [
      "$HOME/.cache/crush"
    ],
    "allow": [
      "$HOME/.config/crush",
      "$HOME/.local/share/crush"
    ]
  },
  "network": {
    "network_profile": "minimal",
    "allow_domain": [
      "api.openai.com",
      "api.anthropic.com"
    ]
  },
  "environment": {
    "deny_vars": [
      "GITHUB_TOKEN",
      "*_SECRET"
    ]
  }
}
```

各欄位說明：

- `extends: "default"`：繼承 nono 預設安全群組，包含 `deny_credentials`、`deny_shell_configs`、`deny_shell_history`、`system_read_linux_core`、`user_tools` 等；`deny_credentials` 為必要群組，無法用 `groups.exclude` 移除[^nono-groups]。
- `binary`：讓 nono 直接執行此路徑，執行時可省略 `-- crush`；此欄位僅對使用者自撰 profile 有效[^nono-profile]。
- `workdir.access: "readwrite"`：允許讀寫目前工作目錄（Crush 編輯檔案所需）[^nono-profile]。
- `groups.include`：`git_config` 允許讀取 git 設定；`user_tools` 涵蓋使用者本地執行檔等路徑。若 Crush 會用到 Node、Python、Rust、Go 的 LSP 或 MCP，請按需加入 `node_runtime`、`python_runtime`、`rust_runtime`、`go_runtime` 等群組[^nono-groups]。
- `filesystem.allow`：授予讀寫權限；Crush 需要寫入資料目錄與設定目錄。`$HOME/.cache/crush` 以唯讀授予；若 Crush 需要寫入快取，請改放入 `allow`。
- `network.network_profile: "minimal"`：只允許 LLM API 網域；需要 GitHub、套件庫時改為 `developer`[^nono-network]。
- `environment.deny_vars`：從子行程環境移除不必要的高敏感變數，支援萬用字元；`environment` 區段存在但未列 `allow_vars` 時，其餘變數仍會通過[^nono-credential]。

### 5.3 驗證與檢視

```bash
nono profile validate ~/.config/nono/profiles/crush.json
nono profile show crush
nono profile diff default crush
nono profile schema --output nono-profile.schema.json
```

`nono profile show` 可檢視展開繼承與群組後的最終政策[^nono-profile]。

## 6. 執行 Crush

profile 已設定 `binary` 與工作目錄權限，理論上可直接執行：

```bash
nono run --profile crush
```

若希望明確傳入工作目錄參數，或 profile 未設定 `workdir`，可加上 `--allow-cwd`：

```bash
nono run --profile crush --allow-cwd -- crush
```

驗證沙箱是否生效，可在執行前用 `nono why` 查詢政策[^nono-quickstart]：

```bash
# 確認 ~/.ssh 讀取被拒絕
nono why --profile crush --path ~/.ssh/id_rsa --op read

# 確認目前專案可寫入
nono why --profile crush --path . --op write

# 確認非白名單網域被拒絕
nono why --profile crush --host example.com --port 443
```

Crush 可在專案中產生 `.crushrc`；Crush 設定檔會被視為受信任程式碼，`$(...)` 會在載入時執行[^crush-config]。建議只使用自己檢視過的專案設定，並注意 nono `workdir: readwrite` 讓 Crush 可寫入該專案的 `.crushrc`。

## 7. API key 與憑證處理

### 7.1 方案 A：沿用環境變數（最簡單、相容性最佳）

Crush 原生讀取各家供應商的環境變數，例如 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、`GEMINI_API_KEY`、`OPENROUTER_API_KEY` 等[^crush-providers-index]。nono 在未設定 `environment.allow_vars` 時會讓大多數環境變數通過（只移除 `deny_vars` 與內建封鎖清單）[^nono-credential]，因此可直接執行：

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
nono run --profile crush
```

此方案中，真實 API key 會存在子行程環境中（Linux 上也可從 `/proc/PID/environ` 觀察到），安全性低於代理式注入，但與 Crush 現行行為直接相容[^nono-credential]。

### 7.2 方案 B：nono `env_credentials` 環境變數注入（中等安全）

若作業系統有可用的 keyring，可把金鑰存於 keyring，再透過 profile 的 `env_credentials` 對應到環境變數名稱[^nono-credential]：

```jsonc
"env_credentials": {
  "anthropic_api_key": "ANTHROPIC_API_KEY",
  "openai_api_key": "OPENAI_API_KEY"
}
```

macOS 可用 `security` 指令寫入 keyring[^nono-credential]：

```bash
security add-generic-password -s "nono" -a "anthropic_api_key" -w "sk-ant-..."
```

命令列也可用 `--env-credential`；nono 會先讀取 keystore、套用沙箱、再將 secret 注入為環境變數，並在 `exec()` 後清除記憶體中的 secret[^nono-credential]：

```bash
nono run --profile crush --env-credential anthropic_api_key,openai_api_key
```

此方案仍會讓真實 secret 出現在子行程環境，但可避免把金鑰寫進 `crushrc` 或 shell 設定檔。

### 7.3 方案 C：代理式憑證注入（最高安全，但 Crush 需額外適配）

nono 的代理式注入會在本機啟動反向代理，子行程只會看到 `nono_sess_...` 形式的 phantom token，真實 key 由代理在轉送時替換[^nono-credential]。nono 會設定 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` 讓 SDK 將請求送往本機代理[^nono-credential]。然而，Crush 官方文件並未支援這兩個環境變數，且其 custom provider 的 `base_url` 必須在 `crushrc` / `crush.json` 或 `provider add` 中明確設定[^crush-providers-index][^crush-providers-reference]。因此，直接開啟 `network.credentials` 對 Crush 原生 provider 無法運作。

若仍要使用代理式注入，可依文件推導在 `crushrc` 中以 Bash 動態註冊 provider，把 nono 設定的 base URL 與 phantom key 傳給 Crush（此為未經實測的進階方案）：

```bash
# ~/.config/crush/crushrc
if [ -n "$OPENAI_BASE_URL" ]; then
  provider add nono-openai \
    --name "nono OpenAI" \
    --type completions \
    --base-url "$OPENAI_BASE_URL" \
    --api-key "$OPENAI_API_KEY" \
    --discover-models true
fi

if [ -n "$ANTHROPIC_BASE_URL" ]; then
  provider add nono-anthropic \
    --name "nono Anthropic" \
    --type messages \
    --base-url "$ANTHROPIC_BASE_URL" \
    --api-key "$ANTHROPIC_API_KEY" \
    --discover-models true
fi
```

使用前需將 profile 的 `network.credentials` 設為 `["openai"]` 或 `["anthropic"]`，並依 nono 文件將金鑰存入 keyring 或環境變數[^nono-credential]。由於 `OPENAI_BASE_URL`/`ANTHROPIC_BASE_URL` 屬 nono 動態設定的代理位址，且在 `crushrc` 載入時才讀取，實際是否能被 Crush 的 provider 探索機制接受，需以當下版本實測確認。

## 8. 與 Crush 功能（工具、MCP、LSP、Hooks）的互動

- **Shell 工具與子行程**：nono 的沙箱套用於整個行程樹，Crush 啟動的 shell 指令會受同一組檔案與網路規則限制[^nono-quickstart]。
- **MCP stdio 伺服器**：MCP 伺服器是 Crush 的子行程，會繼承沙箱；若伺服器需要 Node、Python 等執行環境，請在 profile 的 `groups.include` 加入對應 runtime 群組[^nono-groups]。
- **LSP 伺服器**：同樣是子行程；若 LSP 需要讀取專案外的工具鏈路徑，需把該路徑加入 `filesystem.read` 或對應 runtime 群組[^nono-groups]。
- **Crush hooks**：hooks 是 Crush 生命週期中執行的 shell 腳本，會與 Crush 同處沙箱；nono profile 的 `hooks` 則是 nono 自身的事件 hook，兩者名稱相同但屬於不同系統，設定時需區分[^crush-readme][^nono-profile]。
- **Crush `--clean`**：Crush 的 `--clean` 會忽略所有設定、技能與既有 session，並把設定與資料寫入暫存目錄[^crush-config]；在 nono 下仍可直接使用，但若該暫存目錄位於被沙箱封鎖的路徑之外，需確認 nono 對暫存目錄的授權（預設系統暫存路徑通常由 `system_write_*` 群組涵蓋）[^nono-groups]。

## 9. 常見問題與疑難排解

| 現象 | 可能原因 | 處理方式 |
|---|---|---|
| `crush: command not found` 或無法啟動 | profile 的 `binary` 路徑錯誤，或執行檔不在允許讀取的路徑 | 用 `command -v crush` 取得路徑；確認 `user_tools` 或對應套件管理路徑已允許[^nono-profile][^nono-groups] |
| Crush 無法寫入 session 或設定 | `~/.local/share/crush` 或 `~/.config/crush` 未允許寫入 | 在 `filesystem.allow` 加入該目錄[^crush-config] |
| Crush 無法連線 LLM API | 網路設定檔過嚴，或缺少該供應商網域 | 使用 `nono why --host <host> --port 443` 檢查；改用 `developer` 或加 `--allow-domain`[^nono-network] |
| 代理式憑證注入認證失敗（401） | Crush 不讀 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL`，仍連官方端點並送出 phantom token | 改用方案 A/B；或依第 7.3 節在 `crushrc` 動態註冊自訂 provider[^crush-providers-index][^nono-credential] |
| shell 指令被 nono 阻擋 | nono 預設 `dangerous_commands` 等群組或路徑保護 | 用 `nono why` 查原因；僅在充分理解風險時以 `groups.exclude` 移除對應群組[^nono-groups] |
| MCP / LSP 無法啟動 | 子行程需要的執行檔或套件路徑不在允許清單 | 加入 `node_runtime`、`python_runtime`、`rust_runtime`、`go_runtime` 等群組[^nono-groups] |

## 10. 安全建議

1. **不要使用 `crush --sysadmin`**：此選項會跳過權限詢問並允許危險命令[^crush-cli]；nono 雖有核心層防護，仍不應主動放寬 Crush 的權限。
2. **優先採用最小網路設定檔**：`minimal` 只允許 LLM API；確有需要才升級為 `developer` 或加入個別 `allow_domain`[^nono-network]。
3. **妥善處理 API key**：不要把金鑰寫入 `crushrc` 或 shell 設定檔；使用環境變數注入或 keyring[^crush-config][^nono-credential]。
4. **保護專案設定檔**：Crush 的 `crushrc` 會在載入時執行任意 Bash 與 `$(...)`[^crush-config]；nono 的 `workdir: readwrite` 讓 Crush 可寫入專案，請搭配版本控制審查 `.crushrc` 變更。
5. **定期檢視政策**：用 `nono profile show`、`nono why` 檢查有效 policy，並留意 nono 與 Crush 版本更新[^nono-profile][^nono-quickstart]。

## 11. 資料來源與評估

本報告主要依據 nono 與 Crush 的官方網站文件與 GitHub 儲存庫，屬第一手且權威性較高的來源。GitHub star 數為擷取當日快照，會隨時間變動。Crush 不支援 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` 的結論來自 Crush 官方供應商文件與 CSV 文件的交叉比對；第 7.3 節的 `crushrc` 動態註冊做法則是依兩邊文件推導，尚未經過實際執行驗證，導入前應以實際版本測試。nono registry 目前為 alpha、無 Crush 專屬 pack，因此本報告以自建 profile 為主要方案。

## 參考文獻

[^nono-readme]: Nolabs AI. (n.d.). *nono*. GitHub. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono

[^nono-install]: Nolabs AI. (n.d.). *Installation*. nono documentation. Retrieved 2026-12-19, from https://nono.sh/docs/cli/getting_started/installation

[^nono-quickstart]: Nolabs AI. (n.d.). *CLI quickstart*. nono documentation. Retrieved 2026-12-19, from https://nono.sh/docs/cli/getting_started/quickstart.md

[^nono-profile]: Nolabs AI. (n.d.). *Profile authoring*. nono documentation. Retrieved 2026-12-19, from https://nono.sh/docs/cli/features/profile-authoring.md

[^nono-groups]: Nolabs AI. (n.d.). *Profiles and groups*. nono documentation. Retrieved 2026-12-19, from https://nono.sh/docs/cli/features/profiles-groups.md

[^nono-network]: Nolabs AI. (n.d.). *Networking*. nono documentation. Retrieved 2026-12-19, from https://nono.sh/docs/cli/features/networking.md

[^nono-credential]: Nolabs AI. (n.d.). *Credential injection*. nono documentation. Retrieved 2026-12-19, from https://nono.sh/docs/cli/features/credential-injection.md

[^nono-registry]: Nolabs AI. (n.d.). *nono registry*. Registry. Retrieved 2026-12-19, from https://registry.nono.sh

[^crush-readme]: Charmbracelet. (n.d.). *Crush*. GitHub. Retrieved 2026-12-19, from https://github.com/charmbracelet/crush

[^crush-config]: Charmbracelet. (n.d.). *Configuration*. Crush documentation. Retrieved 2026-12-19, from https://crush.charm.land/configuration/index

[^crush-cli]: Charmbracelet. (n.d.). *CLI reference*. Crush documentation. Retrieved 2026-12-19, from https://crush.charm.land/reference/cli-reference

[^crush-providers-index]: Charmbracelet. (n.d.). *API keys*. Crush documentation. Retrieved 2026-12-19, from https://crush.charm.land/providers/index

[^crush-providers-reference]: Charmbracelet. (n.d.). *Provider and model commands*. Crush documentation. Retrieved 2026-12-19, from https://crush.charm.land/providers/reference
