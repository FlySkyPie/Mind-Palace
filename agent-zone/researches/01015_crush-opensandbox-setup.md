# 在 Charmbracelet Crush 中設定與整合 OpenSandbox

## 摘要

Crush（`charmbracelet/crush`，約 29.8k stars）是一套以 Go 撰寫的終端機 AI 程式助理，支援 MCP（Model Context Protocol）、hook、權限控管與非互動式的 `crush run` 模式，但目前沒有內建的作業系統層級沙箱[^crush-repo][^crush-sandbox-discussion]。OpenSandbox（`opensandbox-group/OpenSandbox`，約 18.5k stars）則是專為 AI agent 設計的開源沙箱平台，提供 Docker、Kubernetes 與 Firecracker microVM 等執行後端，並附有 Python SDK、`osb` CLI 與 MCP server[^osb-repo][^osb-arch]。

兩者目前沒有官方整合範例：在 OpenSandbox 的範例索引中列出了 Claude Code、Codex CLI、Gemini CLI、OpenCode 等 agent，但找不到 Crush 的範例[^osb-examples]。因此本報告提供兩種可自行組裝的整合路徑：

1. **方案 A：Crush 留在主機端，透過 `opensandbox-mcp` 把沙箱操作當成 MCP 工具**。適合「Crush 本身就是開發者互動介面，只把高風險的命令執行丟進沙箱」的情境。
2. **方案 B：把 Crush 安裝進自訂 Docker 映像，整支 agent 都在 OpenSandbox 沙箱內執行**。適合完全隔離、可拋棄式工作區、或 headless 自動化任務。

以下內容均以 2026-12-18 可取得之官方文件與原始碼為準。

---

## 背景說明

### Charmbracelet Crush 的組態與執行模式

Crush 的設定檔以 Bash 語法的 `crushrc` 為主，搜尋優先序為 `./.crushrc`、`./crushrc`、`~/.config/crush/crushrc`；舊版 `crush.json` 仍可使用但已不建議[^crush-config]。`crushrc` 是直接以 shell 權限執行的「受信任程式碼」，使用者可用 `mcp add`、`provider add`、`permissions`、`hook add` 等內建指令設定行為[^crush-config][^crush-commands]。

Crush 的 MCP 設定支援 `stdio`、`http`、`sse` 三種傳輸，`mcp add` 可指定 `--command`、`--args`、`--env`、`--url`、`--header`、`--timeout`、`--disabled-tools`、`--enabled-tools` 等參數[^crush-mcp][^crush-commands]。非互動模式 `crush run` 接受單一提示詞並結束，**會自動核准所有權限請求**，適合管線與自動化，但也代表必須在受控環境中使用[^crush-run]。

Crush 本身目前**沒有原生沙箱**。GitHub Discussion #1650「Support Sandboxing」仍在討論中，社群提出的替代方案包含外層包裝工具 Fence、`systemd-run` 包裝腳本 `crush-sandbox`、以及 bubblewrap 加 git worktree 等，但截至研究時點尚未有官方實作承諾[^crush-sandbox-discussion]。Crush 現有的安全機制主要是權限提示、allow/deny/block 清單、PreToolUse hook 與路徑驗證，這些屬於應用層控管，而非核心隔離[^crush-sandbox-discussion]。

### OpenSandbox 的架構與元件

OpenSandbox 是 Agentic AI Foundation（Linux Foundation 下的 directed fund）專案，最初由 Alibaba 捐贈，採用 Apache-2.0 授權，主要語言為 Go[^osb-repo]。其架構分為三個平面[^osb-arch]：

| 平面 | 內容 |
|---|---|
| 生命週期控制平面 | FastAPI server，負責認證、建立／查詢／暫停／快照／刪除沙箱，並委派給 runtime backend |
| 執行資料平面 | 用戶端 SDK 直接連線到沙箱內的 `execd` daemon（port 44772），執行命令、檔案操作、PTY 終端與 Jupyter kernel |
| 網路控制平面 | 每個沙箱的 egress sidecar 負責 DNS/nftables 過濾，另有 Credential Vault 可在對外請求時注入憑證而不讓沙箱看見明文金鑰 |

Runtime 後端包含 Docker（本機開發）、Kubernetes（正式環境）與 Fast Sandbox（Firecracker microVM，官方稱 P50 建立時間約 65ms）[^osb-arch][^osb-repo]。Docker 與 Kubernetes runtime 會自動把 `execd` 注入容器：Docker 是在容器啟動時 staged，Kubernetes 則透過 init container 複製[^osb-arch][^osb-config-guide]。自訂映像不需要自己安裝 `execd`，但 practically 需要 shell（`/bin/sh`），官方映像與範例也會使用 `/workspace` 作為工作目錄[^osb-config-guide][^osb-examples]。

官方提供的安裝與工具如下[^osb-install][^osb-mcp]：

| 元件 | 安裝方式 |
|---|---|
| 生命週期伺服器 | `uv tool install opensandbox-server` 或 `pip install opensandbox-server` |
| Python SDK | `pip install opensandbox` |
| CLI（`osb`） | `uv tool install opensandbox-cli` 或 `pip install opensandbox-cli` |
| MCP server | `uv tool install opensandbox-mcp` 或 `pip install opensandbox-mcp` |
| JS/TS SDK | `npm install @alibaba-group/opensandbox` |
| Go SDK | `go get github.com/alibaba/OpenSandbox/sdks/sandbox/go` |

MCP server `opensandbox-mcp` 以 Python SDK 為基礎，提供 `sandbox_create`、`sandbox_connect`、`sandbox_kill`、`sandbox_list`、`sandbox_get_endpoint`、`command_run`、`command_get_status`、`command_get_logs`、`command_interrupt`、`file_read`、`file_write`、`file_delete`、`file_search`、`file_move`、`file_replace_contents` 等工具[^osb-mcp-readme][^osb-mcp]。它預設使用 `stdio` 傳輸，也支援 `--transport streamable-http`；連線設定可透過 `--domain`、`--protocol`、`--api-key` 或環境變數 `OPEN_SANDBOX_DOMAIN`、`OPEN_SANDBOX_API_KEY` 提供[^osb-mcp-readme][^osb-mcp]。

---

## 整合架構選擇

```mermaid
flowchart LR
    subgraph Host["主機端"]
        U[使用者] --> C[Crush TUI 或 crush run]
        C -->|MCP stdio/http| M[opensandbox-mcp]
        M -->|OpenSandbox API| S[opensandbox-server]
        C -.->|方案 B 另外在沙箱內執行| SB
    end
    subgraph Runtime["OpenSandbox Runtime"]
        S -->|建立/管理| SB[沙箱容器或 microVM]
        SB --> E[execd :44772]
        M -->|SDK 直連資料平面| E
    end
```

- **方案 A** 中，Crush 只把 OpenSandbox 當成一組 MCP 工具，適合讓 Crush 協助開發者對沙箱內的程式碼執行建置、測試或分析；Crush 自己的檔案編輯仍為主機端工作區。
- **方案 B** 中，Crush 被安裝在沙箱映像內，透過 `osb terminal` 連入 PTY 互動，或以 `osb command run`／SDK 執行 `crush run`；此時 Crush 的所有工具都落在沙箱內。

---

## 前置準備

### 1. 安裝並啟動 OpenSandbox 伺服器

以 Docker runtime 為例[^osb-install][^osb-quickstart]：

```bash
uv tool install opensandbox-server
opensandbox-server init-config ~/.sandbox.toml --example docker
opensandbox-server
```

伺服器預設監聽 `http://localhost:8080`[^osb-quickstart]。`~/.sandbox.toml` 的 Docker 範例如下（節錄自官方範例設定）[^osb-config-guide]：

```toml
[server]
host = "127.0.0.1"
port = 8080
max_sandbox_timeout_seconds = 86400
# api_key = "your-secret-api-key"

[runtime]
type = "docker"
execd_image = "opensandbox/execd:release-1.3.1"

[docker]
network_mode = "bridge"
port_range_min = 40000
port_range_max = 60000
no_new_privileges = true
pids_limit = 4096

[ingress]
mode = "direct"

[egress]
image = "opensandbox/egress:release-1.3.1"
mode = "dns+nft"
```

其中 `[egress] mode` 可為 `dns`、`dns+nft` 或 `forward`；若要用到完整 IP/CIDR 過濾與 Credential Vault，需使用 `dns+nft`[^osb-config-guide][^osb-network-security]。

### 2. 安裝 Crush

Crush 可用多種方式安裝[^crush-install]：

```bash
# Homebrew
brew install charmbracelet/tap/crush

# npm
npm install -g @charmland/crush

# Go
go install github.com/charmbracelet/crush@latest
```

---

## 方案 A：以 MCP 模式把 OpenSandbox 接入 Crush

此方案適合在主機上使用 Crush，但把命令執行、檔案操作委派給沙箱。OpenSandbox 的 MCP 工具以 `sandbox_id` 為操作核心，因此典型流程是：`sandbox_create` → 取得 `sandbox_id` → `file_write`／`command_run` → `sandbox_kill`[^osb-mcp-readme][^osb-mcp]。

### 步驟 A1：啟動 `opensandbox-mcp`

可選擇 stdio 或 streamable-http 兩種傳輸。

**stdio（由 Crush 啟動）**：`opensandbox-mcp` 接受 `--domain`、`--protocol`、`--api-key` 參數，或讀取 `OPEN_SANDBOX_DOMAIN`、`OPEN_SANDBOX_API_KEY` 環境變數[^osb-mcp-readme][^osb-mcp]：

```bash
opensandbox-mcp --domain localhost:8080 --protocol http
```

**streamable-http（獨立服務）**：

```bash
opensandbox-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

此時 MCP endpoint 位於 `http://127.0.0.1:8000/mcp`[^osb-mcp-readme]。官方提醒：使用 streamable-http 時除非有容器網路或認證反向代理保護，否則應保持 `--host 127.0.0.1`[^osb-mcp-readme]。

### 步驟 A2：在 Crush 的 `crushrc` 加入 MCP 設定

**寫法一：HTTP 傳輸（最單純）**

```bash
mcp add opensandbox \
  --type http \
  --url "http://127.0.0.1:8000/mcp" \
  --timeout 30
```

對應的 `crush.json` 舊格式為[^crush-mcp]：

```json
{
  "mcp": {
    "opensandbox": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp",
      "timeout": 30
    }
  }
}
```

**寫法二：stdio 傳輸（由 Crush 直接啟動）**

```bash
mcp add opensandbox \
  --command opensandbox-mcp \
  --args --domain \
  --args localhost:8080 \
  --args --protocol \
  --args http \
  --timeout 30
```

若伺服器啟用了 API key，改用環境變數傳遞，避免把密鑰寫進專案設定檔[^crush-mcp][^osb-mcp]：

```bash
mcp add opensandbox \
  --command opensandbox-mcp \
  --env OPEN_SANDBOX_DOMAIN localhost:8080 \
  --env OPEN_SANDBOX_API_KEY "$OPEN_SANDBOX_API_KEY" \
  --timeout 30
```

> 注意：`crushrc` 會被 Crush 以 shell 權限直接執行，且專案目錄下的 `./.crushrc` 優先於全域設定。不要在未檢視內容的情況下，於含有不信任 `.crushrc` 的專案目錄啟動 Crush[^crush-config]。

### 步驟 A3：限制 Crush 可用的 MCP 工具與權限

OpenSandbox MCP 的 `command_run` 會在沙箱內執行任意命令，`sandbox_kill` 則會刪除沙箱；若只想暴露部分功能，可在 `mcp add` 時使用 `--enabled-tools` 或 `--disabled-tools`[^crush-commands][^crush-mcp]。例如只允許建立沙箱、執行命令與讀寫檔案：

```bash
mcp add opensandbox \
  --command opensandbox-mcp \
  --args --domain \
  --args localhost:8080 \
  --args --protocol \
  --args http \
  --enabled-tools sandbox_create \
  --enabled-tools sandbox_kill \
  --enabled-tools command_run \
  --enabled-tools file_read \
  --enabled-tools file_write
```

Crush 端的權限可用 `permissions` 指令設定 allow、deny、safe、block 規則，讓 MCP 工具呼叫需經人工核准或直接沿用既有政策[^crush-config][^crush-commands]。

### 步驟 A4：使用流程

在 Crush 對話中，模型可依下列順序呼叫 MCP 工具[^osb-mcp-readme]：

1. `sandbox_create(image="opensandbox/code-interpreter:latest", timeout_seconds=3600)`，取得 `sandbox_id`。
2. `file_write(sandbox_id=..., path="/workspace/foo.py", content=...)`。
3. `command_run(sandbox_id=..., command="cd /workspace && pytest -q")`。
4. 若命令需長時間執行，改用 `command_run(..., background=true)`，再以 `command_get_status` 與 `command_get_logs` 輪詢；`cursor` 是不透明的伺服器端位置，不可由內容長度推算[^osb-mcp-readme]。
5. 若沙箱內啟了網路服務，用 `sandbox_get_endpoint(port=...)` 取得外部 URL。
6. 任務結束呼叫 `sandbox_kill`。

**安全注意事項**：此方案中，Crush 程序本身仍跑在主機上，擁有主機端檔案工具權限；沙箱只承擔透過 MCP 執行的命令與檔案。若需完全隔離，請改用方案 B。此外，若在沙箱中設定模型 API key，可考慮使用 OpenSandbox Credential Vault：沙箱內只放佔位符，真正的憑證由 egress 代理在對外請求時注入。Credential Vault 需要 `mode = "dns+nft"`，並以 `credential_proxy=CredentialProxyConfig(enabled=True)` 啟用，再呼叫 `sandbox.credential_vault.create(...)` 綁定認證規則[^osb-credential-vault]。

---

## 方案 B：把 Crush 安裝進 OpenSandbox 沙箱

此方案把 Crush 整支程式放進沙箱映像。適合希望所有檔案讀寫、命令執行與網路存取都被沙箱邊界限制的情境，也適合 headless 自動化。

### 步驟 B1：建立含 Crush 的自訂 Docker 映像

OpenSandbox 的 Docker runtime 會在啟動時把 `execd` staged 進容器，因此映像本身不需要安裝 `execd`；映像需具備 shell 與可用的工作目錄[^osb-config-guide][^osb-arch]。`opensandbox/code-interpreter` 官方映像已包含 Node.js、Python、Go 等工具鏈，可直接在其上安裝 Crush[^osb-sandbox-images][^crush-install]。

建立 `Dockerfile`：

```dockerfile
FROM docker.io/opensandbox/code-interpreter:latest

USER root

# 方式一：透過 npm 安裝 Crush
RUN npm install -g @charmland/crush

# 方式二（替代）：下載官方 release 二進位並放到 PATH
# RUN curl -fsSL -o /tmp/crush.tar.gz \
#       https://github.com/charmbracelet/crush/releases/latest/download/crush_Linux_x86_64.tar.gz \
#     && tar -xzf /tmp/crush.tar.gz -C /usr/local/bin crush \
#     && chmod +x /usr/local/bin/crush

RUN mkdir -p /workspace && chmod 777 /workspace
WORKDIR /workspace
```

建置映像：

```bash
docker build -t crush-sandbox:latest .
```

> 若 Docker daemon 與 `opensandbox-server` 在同一主機，直接使用本機映像名稱 `crush-sandbox:latest` 即可；若伺服器與 Docker daemon 分離，需先把映像推送到可拉取的 registry[^osb-examples]。

### 步驟 B2：用 `osb` CLI 建立沙箱並進入互動終端

`osb` CLI 需要先指向 OpenSandbox 伺服器[^osb-cli]：

```bash
uv tool install opensandbox-cli

osb config init
osb config set connection.domain localhost:8080
osb config set connection.protocol http
```

建立沙箱並取得 JSON 資訊：

```bash
osb sandbox create --image crush-sandbox:latest --timeout 60m -o json
```

`osb terminal` 會把當前終端接上沙箱內真正的 PTY，色彩、`stty` 與視窗縮放皆可運作，適合執行 Crush 的互動式 TUI[^osb-cli]：

```bash
osb terminal <sandbox-id> -w /workspace
```

進入後設定模型供應商金鑰並啟動 Crush：

```bash
export ANTHROPIC_API_KEY="your-key"
crush --clean --cwd /workspace
```

Crush 內建辨識 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、`GEMINI_API_KEY`、`OPENROUTER_API_KEY` 等環境變數；也可用 `crushrc` 的 `provider add` 自訂供應商與模型[^crush-providers][^crush-custom-provider]。

若專案原始碼在主機端，可用 `osb file write` 或 SDK 上傳，或在沙箱內 `git clone`[^osb-cli][^osb-mcp-readme]：

```bash
osb file write <sandbox-id> /workspace/hello.txt -c "hello" -o json
```

### 步驟 B3：以 headless 模式在沙箱內執行 Crush

若要批次執行，可用 `osb command run` 在沙箱內呼叫 `crush run`[^osb-cli][^crush-run]：

```bash
osb command run <sandbox-id> -o raw -- \
  sh -lc 'cd /workspace && crush --clean run "分析這個專案的架構並列出待辦事項"'
```

Crush 的關鍵非互動旗標包含 `-q/--quiet`、`-v/--verbose`、`-m/--model`、`--small-model`、`--reasoning-effort`、`-s/--session`、`-C/--continue`[^crush-run]。也可搭配權限模式：`-y` 跳過提示但封鎖危險命令、`-yy` 或 `--sysadmin` 全面自動核准、`--normal` 恢復正常詢問[^crush-run]。

> 重要：`crush run` 本身會自動核准所有權限請求；若使用 `--sysadmin` 更是完全放行。放在 OpenSandbox 沙箱內可降低主機風險，但仍應搭配 egress 網路政策、不掛載不必要的宿主機目錄，並在任務結束後銷毀沙箱[^crush-run][^osb-network-security]。

### 步驟 B4：以 Python SDK 自動化管理沙箱生命週期

OpenSandbox 官方範例（如 OpenCode）採用「建立沙箱 → 在沙箱內執行命令 → 串流輸出 → `destroy`」的模式；自訂映像只需作為 `Sandbox.create()` 的第一個參數傳入，並可用 `env` 注入環境變數[^osb-opencode][^osb-quickstart]。

```python
import asyncio
from datetime import timedelta
from opensandbox import Sandbox
from opensandbox.config import ConnectionConfig

async def main() -> None:
    config = ConnectionConfig(
        domain="localhost:8080",
        request_timeout=timedelta(seconds=60),
    )

    sandbox = await Sandbox.create(
        "crush-sandbox:latest",
        connection_config=config,
        env={
            "ANTHROPIC_API_KEY": "your-key",
        },
    )

    try:
        execution = await sandbox.commands.run(
            "cd /workspace && crush --clean run '列出這個目錄的檔案'"
        )
        for msg in execution.logs.stdout:
            print(f"[stdout] {msg.text}")
        for msg in execution.logs.stderr:
            print(f"[stderr] {msg.text}")
        if execution.error:
            print(f"[error] {execution.error.name}: {execution.error.value}")
    finally:
        await sandbox.destroy()

if __name__ == "__main__":
    asyncio.run(main())
```

若需要將本機工作區同步進沙箱，可透過 SDK 的檔案 API 上傳，或先在沙箱內安裝 git 並透過受控 egress 允許 GitHub 網域[^osb-mcp-readme][^osb-network-security]。

### 步驟 B5：隔離與網路政策

在 `Sandbox.create()` 傳入 `network_policy`，可限制沙箱的對外連線[^osb-config-guide][^osb-network-security]：

```python
from opensandbox.models.sandboxes import NetworkPolicy, NetworkRule

sandbox = await Sandbox.create(
    "crush-sandbox:latest",
    connection_config=config,
    env={"ANTHROPIC_API_KEY": "__placeholder__"},
    network_policy=NetworkPolicy(
        defaultAction="deny",
        egress=[
            NetworkRule(action="allow", target="api.anthropic.com"),
            NetworkRule(action="allow", target="github.com"),
        ],
    ),
)
```

搭配 Credential Vault 時，可在環境變數放佔位符，真正的 API key 由伺服器端在 egress 代理注入，使沙箱內執行的 Crush 與 agent 不會接觸明文憑證[^osb-credential-vault]。

---

## 安全性考量與已知限制

1. **無官方 Crush 整合**：OpenSandbox 的範例清單沒有 Crush；本報告的組態是組合兩者公開能力而成，未來 API 或 CLI 參數可能變動[^osb-examples][^crush-commands]。
2. **Docker runtime 的隔離強度低於 microVM**：官方在 `sandbox.toml` 提供 `drop_capabilities`、`no_new_privileges`、`pids_limit` 等強化選項，但若需要更強隔離，應評估 Kubernetes 搭配 Kata、gVisor、或 Fast Sandbox 的 Firecracker microVM[^osb-arch][^osb-config-guide]。
3. **Crush 的設定檔是受信任程式碼**：專案內的 `.crushrc`／`crushrc` 會在 UI 出現前以 shell 權限執行，不可在未審查的倉庫中直接啟動[^crush-config]。在沙箱內處理外部專案時，使用 `--clean` 可忽略設定檔與持久狀態，降低此風險[^crush-run]。
4. **`crush run` 自動放行權限**：非互動模式沒有真人可回答提示，Crush 會自動核准所有權限請求，因此必須依賴沙箱、網路政策與 `--cwd` 範圍控制[^crush-run]。
5. **工具粒度**：`opensandbox-mcp` 提供的是通用沙箱工具，不是專為 Crush 設計的檔案系統或編輯器整合；Crush 的 MCP 工具與宿主端檔案工具是兩套獨立介面，需要自行規劃工作流與權限[^osb-mcp-readme][^crush-mcp]。
6. **GitHub stars 參考**：Crush 約 29.8k stars、OpenSandbox 約 18.5k stars，兩個專案皆屬活躍且具規模的專案；`opensandbox-group/sandbox-images` 等相關映像專案規模較小，屬配套資產[^crush-repo][^osb-repo][^osb-sandbox-images]。

---

## 驗證清單

- [ ] `opensandbox-server` 已啟動，`curl http://localhost:8080/health` 或等效健康檢查通過。
- [ ] `opensandbox-mcp --domain localhost:8080 --protocol http` 可手動啟動。
- [ ] Crush 的 `crushrc` 中 `mcp add opensandbox ...` 設定完成，Crush 的 MCP 清單可看到 `opensandbox` 工具。
- [ ] 在 Crush 中測試 `sandbox_create` → `command_run("echo hello")` → `sandbox_kill` 流程。
- [ ] 方案 B 的 `crush-sandbox:latest` 映像可被 Docker 拉取或建置成功。
- [ ] `osb terminal <sandbox-id> -w /workspace` 能進入 PTY 並執行 `crush`。
- [ ] `crush run` 在沙箱內可完成一次非互動任務，且 stdout/stderr 可回收。
- [ ] `network_policy` 已設定 allowlist，且任務結束後沙箱已銷毀。

---

## 參考資料

[^crush-repo]: Charmbracelet. (n.d.). Crush [GitHub repository]. Retrieved 2026-12-18, from https://github.com/charmbracelet/crush

[^crush-config]: Charmbracelet. (n.d.). Configuration. Crush documentation. Retrieved 2026-12-18, from https://crush.charm.land/configuration/index

[^crush-commands]: Charmbracelet. (n.d.). Configuration commands. Crush documentation. Retrieved 2026-12-18, from https://crush.charm.land/configuration/commands

[^crush-mcp]: Charmbracelet. (n.d.). MCP servers. Crush documentation. Retrieved 2026-12-18, from https://crush.charm.land/integrations/mcps/

[^crush-run]: Charmbracelet. (n.d.). CLI reference. Crush documentation. Retrieved 2026-12-18, from https://crush.charm.land/reference/cli

[^crush-install]: Charmbracelet. (n.d.). Installation. Crush documentation. Retrieved 2026-12-18, from https://crush.charm.land/installation

[^crush-providers]: Charmbracelet. (n.d.). Providers. Crush documentation. Retrieved 2026-12-18, from https://crush.charm.land/providers/index

[^crush-custom-provider]: Charmbracelet. (n.d.). Custom providers. Crush documentation. Retrieved 2026-12-18, from https://crush.charm.land/providers/custom

[^crush-sandbox-discussion]: Charmbracelet. (2025, December 2). Support sandboxing [Discussion #1650]. GitHub. Retrieved 2026-12-18, from https://github.com/charmbracelet/crush/discussions/1650

[^osb-repo]: OpenSandbox Group. (n.d.). OpenSandbox [GitHub repository]. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox

[^osb-arch]: OpenSandbox Group. (n.d.). Architecture overview. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md

[^osb-examples]: OpenSandbox Group. (n.d.). Examples index. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/examples/index.md

[^osb-opencode]: OpenSandbox Group. (n.d.). OpenCode example. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/examples/opencode.md

[^osb-quickstart]: OpenSandbox Group. (n.d.). Getting started. Retrieved 2026-12-18, from https://open-sandbox.ai/getting-started/

[^osb-install]: OpenSandbox Group. (n.d.). Installation. Retrieved 2026-12-18, from https://open-sandbox.ai/getting-started/installation

[^osb-config-guide]: OpenSandbox Group. (n.d.). Configuration guide. Retrieved 2026-12-18, from https://raw.githubusercontent.com/opensandbox-group/OpenSandbox/main/docs/getting-started/configuration.md

[^osb-network-security]: OpenSandbox Group. (n.d.). Sandbox network security guide. Retrieved 2026-12-18, from https://raw.githubusercontent.com/opensandbox-group/OpenSandbox/main/docs/guides/network-security.md

[^osb-credential-vault]: OpenSandbox Group. (n.d.). Credential vault guide. Retrieved 2026-12-18, from https://raw.githubusercontent.com/opensandbox-group/OpenSandbox/main/docs/guides/credential-vault.md

[^osb-mcp]: OpenSandbox Group. (n.d.). MCP server. Retrieved 2026-12-18, from https://open-sandbox.ai/sdks/mcp

[^osb-mcp-readme]: OpenSandbox Group. (n.d.). OpenSandbox MCP server README. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/sdks/mcp/sandbox/python/README.md

[^osb-cli]: OpenSandbox Group. (n.d.). OpenSandbox CLI README. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/cli/README.md

[^osb-sandbox-images]: OpenSandbox Group. (n.d.). sandbox-images. GitHub repository. Retrieved 2026-12-18, from https://github.com/opensandbox-group/sandbox-images
