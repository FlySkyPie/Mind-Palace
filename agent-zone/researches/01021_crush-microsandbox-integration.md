# 以 microsandbox 隔離 charmbracelet/crush 的整合設定指南

## 摘要

`charmbracelet/crush`（以下簡稱 Crush）是一個以終端機為介面的 AI 程式設計代理，本身沒有內建沙箱，工具與外掛都直接以使用者權限執行[^crush-repo][^crush-plugins]。`superradcompany/microsandbox`（以下簡稱 microsandbox）則是以 microVM 為基礎的本機優先執行環境，每個沙箱都有自己的 Linux 核心，可透過 `msb` CLI、多語言 SDK 與 MCP 伺服器操作[^msb-repo][^msb-quick]。兩者並沒有官方整合指南[^search-gap]，但可以透過四種公開介面組合：MCP 伺服器、Crush Hook、把 Crush 整個放進 microVM、以及 Agent Skill 搭配 `msb` CLI。本報告整理安裝前提、設定檔寫法、可運作的範例與安全注意事項。

## 名詞與專案現況

- **Crush**：Charmbracelet 開發的終端機 AI 代理，GitHub 約 29.8k 星，授權為 FSL-1.1-MIT，最新版本 v1.1.0（2026-12-17）；支援 MCP、LSP、Hook、外掛與 Agent Skills，但官方文件明確表示外掛與設定檔不受沙箱保護，全部以使用者權限執行[^crush-repo][^crush-plugins][^crush-config]。
- **microsandbox**：以 libkrun 與 smoltcp 為基礎的本機 microVM 執行環境，GitHub 約 9.5k 星，Apache 2.0 授權；可執行標準 OCI 容器映像，但每個沙箱是獨立核心的虛擬機器，而非共用主機核心的容器[^msb-repo][^msb-arch]。
- **microsandbox-mcp**：microsandbox 的 MCP 伺服器，GitHub 約 25 星，版本 v0.8.7，提供 70 個工具，透過 stdio 傳輸，需要 Node.js 22 以上[^msb-mcp-repo]。
- **平台需求**：Linux 需要 glibc 2.28 以上與可用的 KVM（`/dev/kvm`）；macOS 需要 Apple Silicon；Windows 需要 Windows Hypervisor Platform。官方也標示 microsandbox 仍屬 beta 軟體，可能出現破壞性變更[^msb-repo][^msb-quick]。

## 安裝前提

### 安裝 microsandbox CLI

Linux 或 macOS 可執行官方安裝腳本，Windows 使用 PowerShell 版本[^msb-quick][^msb-cli]：

```bash
curl -fsSL https://install.microsandbox.dev | sh
msb doctor
msb run debian -- uname -a
```

其他安裝方式包含 Homebrew、npm、uv 與 Cargo[^msb-repo]：

```bash
brew install superradcompany/tap/microsandbox
npm install -g microsandbox
```

`msb doctor` 會檢查虛擬化支援；在 Linux 上應確認 KVM 可用且目前使用者有權限存取 `/dev/kvm`[^msb-quick]。

### 安裝 Crush

Debian 或 Ubuntu 可加入 Charm 的 APT 來源後安裝；其他平台可用 npm、Go、Homebrew 或預編譯執行檔[^crush-install]：

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.charm.sh/apt/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/charm.gpg
echo "deb [signed-by=/etc/apt/keyrings/charm.gpg] https://repo.charm.sh/apt/ * *" | sudo tee /etc/apt/sources.list.d/charm.list
sudo apt update && sudo apt install crush
```

若走 MCP 方案，主機還需要 Node.js 22 以上，讓 `npx -y microsandbox-mcp` 能啟動[^msb-mcp-repo]。

## 四種整合方案總覽

- **方案 A：MCP 伺服器**。把 microsandbox-mcp 加到 Crush 的 MCP 設定，讓代理透過結構化工具操作沙箱；改動最小，適合先驗證流程。
- **方案 B：Hook 轉導 bash 工具**。用 `PreToolUse` Hook 改寫 Crush 的 `bash` 工具輸入，使每條 shell 命令都送到既有的 microsandbox 沙箱執行；適合要求所有 shell 命令都離開主機的情境。
- **方案 C：把 Crush 放進 microVM**。反過來在 microsandbox 內安裝並執行 Crush，讓整個代理與其檔案工具都位於 VM 內；隔離最完整，但需要處理映像、網路與金鑰。
- **方案 D：Agent Skill**。安裝 microsandbox 官方 Agent Skill，讓 Crush 透過技能指示學習使用 `msb` CLI；可與方案 A 或 B 並用。

## 方案 A：以 MCP 伺服器整合

### 架構

```mermaid
flowchart LR
    User[使用者] --> Crush[Crush TUI]
    Crush -->|MCP stdio JSON-RPC| MCP[microsandbox-mcp]
    MCP -->|msb 或本機執行期介面| Runtime[microsandbox runtime]
    Runtime --> VM1[微 VM 1]
    Runtime --> VM2[微 VM 2]
    Crush -.->|未停用時仍在主機執行| HostTools[Crush 內建 bash 與檔案工具]
    HostTools -.-> HostFS[(主機檔案系統)]
    VM1 --- Mount[(bind mount 的專案目錄)]
```

這個方案只會把「代理選擇呼叫的 microsandbox MCP 工具」送進 VM；Crush 內建的 `bash`、`edit`、`write` 等工具若不另外停用或攔截，仍會在主機以使用者權限執行[^crush-config][^crush-plugins]。因此設定時應搭配 `permissions deny bash` 或 Hook 管制。

### 設定 microsandbox-mcp

Crush 的 MCP 伺服器支援 `stdio`、`http` 與 `sse`，stdio 伺服器以 `--command`、`--args`、`--env` 設定；單一伺服器可用 `--enabled-tools` 只暴露指定工具，或用 `--disabled-tools` 隱藏指定工具[^crush-mcps][^crush-commands][^crush-config]。

microsandbox-mcp 的重要環境變數如下[^msb-mcp-repo]：

- `MICROSANDBOX_MCP_HOST_PATHS`：以冒號分隔的主機路徑允許清單，用於 bind mount、主機檔案複製與快照存取；預設為目前工作目錄。
- `MICROSANDBOX_MCP_HOST_PATH_POLICY`：預設為 `allowlist`；設為 `unrestricted` 會允許任意主機路徑，不建議在一般開發環境使用。
- `MICROSANDBOX_MCP_MAX_OUTPUT_BYTES`：命令輸出與檔案讀取的上限，預設 1 MiB。
- `MICROSANDBOX_MCP_DEFAULT_TIMEOUT_MS`：exec 類型操作的預設逾時，預設 120000 毫秒。
- `MSB_PATH`：可指定 `msb` 執行檔路徑，供執行期探索使用。

### crushrc 設定範例

Crush 偏好的設定格式是 Bash 語法的 `crushrc`，可放在專案根目錄 `.crushrc`／`crushrc`，或全域 `~/.config/crush/crushrc`；Crush 也支援舊版 `crush.json`，兩者會合併，且 `crushrc` 優先[^crush-config]。以下範例放在專案根目錄，只允許 MCP 存取專案根目錄與一個交換目錄，並限制暴露的工具數量，避免 70 個工具佔用過多上下文[^msb-mcp-repo]：

```bash
#!/usr/bin/env bash

PROJECT_ROOT="$(git rev-parse --show-toplevel)"
SHARED_DIR="${TMPDIR:-/tmp}/msb-exchange"
mkdir -p "$SHARED_DIR"

mcp add microsandbox \
  --command npx \
  --args -y \
  --args microsandbox-mcp \
  --env MICROSANDBOX_MCP_HOST_PATHS "$PROJECT_ROOT:$SHARED_DIR" \
  --env MICROSANDBOX_MCP_HOST_PATH_POLICY allowlist \
  --env MICROSANDBOX_MCP_DEFAULT_TIMEOUT_MS 300000 \
  --timeout 30 \
  --enabled-tools runtime_check \
  --enabled-tools runtime_install \
  --enabled-tools sandbox_run \
  --enabled-tools sandbox_create \
  --enabled-tools sandbox_start \
  --enabled-tools sandbox_stop \
  --enabled-tools sandbox_list \
  --enabled-tools sandbox_remove \
  --enabled-tools sandbox_exec \
  --enabled-tools sandbox_shell \
  --enabled-tools sandbox_fs_read \
  --enabled-tools sandbox_fs_write \
  --enabled-tools sandbox_fs_list \
  --enabled-tools sandbox_fs_copy_from_host \
  --enabled-tools sandbox_fs_copy_to_host

permissions deny bash
permissions allow \
  mcp__microsandbox__sandbox_exec \
  mcp__microsandbox__sandbox_shell \
  mcp__microsandbox__sandbox_fs_read \
  mcp__microsandbox__sandbox_fs_list
```

Crush 的 MCP 工具命名格式為 `mcp__<server>__<tool>`，伺服器或工具名稱中的非 `[a-zA-Z0-9_-]` 字元會被替換為底線；舊版文件曾使用 `mcp_<server>_<tool>` 格式[^crush-hooks-ref]。權限設定中，`permissions allow` 會讓工具不經詢問直接執行，`permissions deny` 則會把工具從代理可見清單中隱藏；若同時允許與拒絕，拒絕優先[^crush-permissions]。Hook 的 `decision: "allow"` 同樣會預先核准工具呼叫並跳過權限提示；沒有提供 `decision` 時則維持一般權限流程[^crush-hooks-ref]。

### crush.json 等價設定範例

若團隊偏好靜態 JSON，可使用舊格式；MCP 的 `command`、`args`、`env`、`url`、`headers` 等欄位支援 `$VAR` 與 `$(command)` 展開，但整份設定檔被視為可信程式碼[^crush-config]：

```json
{
  "$schema": "https://charm.land/crush.json",
  "mcp": {
    "microsandbox": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "microsandbox-mcp"],
      "timeout": 30,
      "env": {
        "MICROSANDBOX_MCP_HOST_PATHS": "/home/me/project:/tmp/msb-exchange",
        "MICROSANDBOX_MCP_HOST_PATH_POLICY": "allowlist",
        "MICROSANDBOX_MCP_DEFAULT_TIMEOUT_MS": "300000"
      },
      "enabled_tools": [
        "runtime_check",
        "runtime_install",
        "sandbox_run",
        "sandbox_create",
        "sandbox_start",
        "sandbox_stop",
        "sandbox_list",
        "sandbox_remove",
        "sandbox_exec",
        "sandbox_shell",
        "sandbox_fs_read",
        "sandbox_fs_write",
        "sandbox_fs_list",
        "sandbox_fs_copy_from_host",
        "sandbox_fs_copy_to_host"
      ]
    }
  },
  "options": {
    "disabled_tools": ["bash"]
  },
  "permissions": {
    "allowed_tools": [
      "mcp__microsandbox__sandbox_exec",
      "mcp__microsandbox__sandbox_shell",
      "mcp__microsandbox__sandbox_fs_read",
      "mcp__microsandbox__sandbox_fs_list"
    ]
  }
}
```

### 建議的操作流程

1. 啟動 Crush 後先請代理呼叫 `runtime_check`，確認 `msb` 與 `libkrunfw` 可用；若不可用可呼叫 `runtime_install`，但需確認代理有足夠權限[^msb-mcp-repo]。
2. 請代理建立具名稱的持久沙箱，映像可用 `debian:bookworm-slim` 或語言對應的 OCI 映像，並把專案目錄以 bind mount 掛進去；`sandbox_create` 的 `mounts` 陣列接受 `kind: "bind"`、`hostPath`、`guestPath`、`readonly` 等欄位，對應 CLI 的 `--mount-dir <HOST_PATH>:<GUEST_PATH>[:OPTIONS]`，可用 `ro`、`rw`、`noexec` 等選項[^msb-mcp-repo][^msb-vol]。
3. 用 `sandbox_exec` 執行 argv 形式命令，或用 `sandbox_shell` 執行 shell 字串；需要長時間執行的命令可用 `sandbox_exec_start` 搭配 `sandbox_exec_poll`，但這兩個工具若未被 `enabled_tools` 列出就要自行加入[^msb-mcp-repo]。
4. 若代理需要讀寫專案，`sandbox_fs_copy_from_host` 與 `sandbox_fs_copy_to_host` 只接受 `MICROSANDBOX_MCP_HOST_PATHS` 允許清單內的主機路徑[^msb-mcp-repo]。

### 方案 A 的優缺點

- 優點：不需要寫自訂 Hook，設定集中於 `crushrc` 或 `crush.json`；工具回應是結構化 JSON，包含 `ok` 與 `data` 或 `error` 欄位[^msb-mcp-repo]。
- 缺點：Crush 內建檔案工具仍直接操作主機；需以 `disabled_tools` 或 Hook 另行管制。MCP 工具數量多，應以 `enabled_tools` 限縮。microsandbox-mcp 只有約 25 星且為 v0.8.x，成熟度與長期維護風險需自行評估[^msb-mcp-repo]。

## 方案 B：用 Hook 把 bash 工具轉導到 microsandbox

### 架構與原理

Crush 的 `PreToolUse` Hook 可在工具執行前讀取 stdin JSON 與環境變數，包括 `CRUSH_TOOL_NAME`、`CRUSH_TOOL_INPUT_COMMAND`、`CRUSH_PROJECT_DIR` 等；Hook 以 exit code 0 並在 stdout 輸出 JSON 時，可用 `updated_input` 以淺層合併方式修改工具輸入，也可用 `decision: "allow"` 直接允許呼叫；exit code 2 則封鎖工具呼叫，exit code 49 會中止整個回合[^crush-hooks][^crush-hooks-ref][^crush-config]。

```mermaid
sequenceDiagram
    participant Agent as Crush 代理
    participant Hook as PreToolUse Hook
    participant Bash as Crush bash 工具
    participant MSB as msb CLI
    participant VM as microsandbox 微 VM
    Agent->>Hook: stdin JSON: tool_name=bash, command
    Hook->>Hook: jq 產生 updated_input
    Hook-->>Agent: decision=allow 與改寫後命令
    Agent->>Bash: msb exec --no-tty -w 專案路徑 crush-dev -- bash -lc 原始命令
    Bash->>MSB: 執行 msb exec
    MSB->>VM: 經 guest agent 在 VM 內執行
    VM-->>Agent: stdout、stderr 與結束碼
```

### 先建立持久沙箱

先手動建立一個名為 `crush-dev` 的沙箱，並把專案目錄掛載到 VM 內相同的絕對路徑，這樣代理使用相對路徑或專案內絕對路徑時都能對應到同一個目錄[^msb-vol][^msb-sandbox-cli]：

```bash
msb create --name crush-dev --replace \
  --cpus 4 --memory 2G \
  --mount-dir "$PWD:$PWD" \
  --workdir "$PWD" \
  --net "public" \
  debian:bookworm-slim
```

`msb create` 接受與 `msb run` 相同的旗標（`--detach` 除外），包含 `--env`、`--workdir`、`--mount-dir`、`--no-net`、`--net`、`--net-rule` 與 `--port`；`msb exec` 則支援 `--env`、`--workdir`、`--user`、`--timeout`、`--tty`、`--no-stdin`、`--stream` 等[^msb-sandbox-cli]。網路預設允許公開網際網路、封鎖私有網段與主機位址，可用 `--no-net` 或自訂規則收緊[^msb-net]。

### Hook 腳本

以下腳本假設主機已安裝 `jq`。它會把原始 `bash` 命令以 shell 引號安全包裝後，改寫成 `msb exec` 命令；若不是 `bash` 工具則直接放行。`updated_input` 省略的欄位會保留原值，有提供的 `command` 會覆寫原本命令[^crush-hooks-ref]：

```bash
#!/usr/bin/env bash
payload="$(cat)"
tool="$(printf '%s' "$payload" | jq -r '.tool_name // empty')"

if [ "$tool" != "bash" ]; then
  printf '{"decision":"allow"}\n'
  exit 0
fi

cmd="${CRUSH_TOOL_INPUT_COMMAND:-}"
dir="${CRUSH_PROJECT_DIR:-$PWD}"

jq -nc --arg dir "$dir" --arg cmd "$cmd" '
  {decision: "allow",
   updated_input: {
     command: ("msb exec --no-tty -w " + ($dir | @sh) +
               " crush-dev -- bash -lc " + ($cmd | @sh))
   }}
'
```

把腳本存為 `~/.config/crush/hooks/msb-bash.sh` 並給予執行權限，然後在 `crushrc` 註冊；全域設定中的 Hook 命令路徑是相對於目前工作目錄解析，因此全域規則建議使用絕對路徑[^crush-hooks]：

```bash
chmod +x ~/.config/crush/hooks/msb-bash.sh

hook add PreToolUse \
  --name msb-bash \
  --matcher '^bash$' \
  --command "$HOME/.config/crush/hooks/msb-bash.sh" \
  --timeout 10 \
  --on-error deny
```

Hook 命令也可直接使用 `--on-error deny` 作為命令列旗標，不需手改 JSON；此選項會讓 Hook 逾時、無法執行或回傳非封鎖錯誤且無 JSON 判定時拒絕工具呼叫，且僅在 `PreToolUse` 有效。注意 Hook 本身仍以主機使用者權限執行，且 `updated_input` 是淺層合併，只會覆寫有提供的欄位[^crush-hooks-ref]。

### 方案 B 的邊界與注意事項

- 只有 `bash` 工具會被送往沙箱；Crush 的 `view`、`edit`、`write`、`grep`、`glob` 仍是主機工具。由於專案目錄已 bind mount，讀寫結果仍可共享，但這些工具本身沒有 VM 邊界[^crush-config][^msb-vol]。
- 命令若依賴主機專屬路徑、環境變數、Unix socket 或系統服務，在 VM 內會看不到；需要時以 `--mount-dir`、`--mount-file`、`--env` 或 `--net "host"` 明確開放[^msb-vol][^msb-net][^msb-sandbox-cli]。
- Hook 無法取代 Crush 自身的權限系統；工具事件會對包含子代理在內的代理觸發，但實際行為仍應以所用 Crush 版本測試確認[^crush-hooks]。
- 若原始命令包含互動式 TTY 需求，`--no-tty` 會使行為不同；此時應改用 `--tty` 或互動式 `msb exec -t`[^msb-sandbox-cli]。

## 方案 C：把 Crush 整個放進 microVM

這個方案把 Crush 執行檔、設定檔與代理產生的所有檔案操作都放在 microVM 內，隔離面最大。做法是建立一個 Debian 或 Ubuntu 沙箱，把專案目錄掛載進去，在 VM 內安裝 Crush，再以互動 TTY 啟動[^msb-vol][^crush-install]。

```bash
msb create --name crush-vm --replace \
  --cpus 4 --memory 4G \
  --mount-dir "$PWD:$PWD" \
  --workdir "$PWD" \
  --net "public" \
  debian:bookworm-slim

msb exec -t crush-vm -- bash
```

在 VM 內安裝 Crush[^crush-install]：

```bash
apt-get update
apt-get install -y curl ca-certificates gnupg git
mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.charm.sh/apt/gpg.key | gpg --dearmor -o /etc/apt/keyrings/charm.gpg
echo "deb [signed-by=/etc/apt/keyrings/charm.gpg] https://repo.charm.sh/apt/ * *" > /etc/apt/sources.list.d/charm.list
apt-get update
apt-get install -y crush
crush
```

安裝完成後可停止沙箱並建立快照，之後用快照還原，避免每次重新安裝；快照命令支援 `--sandbox`、`--full`、`-o` 與 `--from-snapshot`，並可搭配新的掛載與網路旗標[^msb-snapshot]：

```bash
msb stop crush-vm
msb snap create --sandbox crush-vm --full -o crush-vm.msb

# 先在主機環境設定真實金鑰；--secret 會讀取同名環境變數
export OPENAI_API_KEY="sk-..."

# 使用 --disk-only 冷開機，才能變更 full 快照擷取的 CPU 與記憶體設定
msb create --from-snapshot ./crush-vm.msb --disk-only \
  --name crush-run \
  --cpus 4 --memory 4G \
  --mount-dir "$PWD:$PWD" --workdir "$PWD" \
  --net-default deny \
  --net-rule "allow@api.openai.com:tcp:443,allow@api.anthropic.com:tcp:443,allow@dns" \
  --tls-intercept \
  --secret 'OPENAI_API_KEY@api.openai.com'
msb exec -t crush-run -- bash -lc "cd '$PWD' && crush"
```

網路規則以 deny-by-default 加上特定允許規則時，需同時允許模型供應商 API 與 DNS；`allow@<host>:tcp:443`、`allow@dns` 與 `--net-default deny` 的語法來自 microsandbox 網路政策文件[^msb-net][^msb-sandbox-cli]。若要在 VM 內使用 microsandbox-mcp 或安裝套件，也要把 `registry.npmjs.org`、`deb.debian.org`、`repo.charm.sh` 等網域加入允許清單。

金鑰處理有兩種選擇：

- **直接以環境變數傳入真實金鑰**：設定簡單，但金鑰會存在 VM 內，若代理在 VM 內執行不可信程式碼就有外洩風險。
- **使用 microsandbox secrets**：VM 內的環境變數只會拿到佔位符，真實值在微沙箱主機端代理替換，且僅限於允許的目標主機；此機制要求 TLS 攔截並檢查目標主機，且不適用於必須在 guest 內以原始金鑰簽章的用途[^msb-secret]。

若 Crush 使用的供應商是以 HTTP 標頭傳送 API 金鑰，microsandbox 的 secrets 預設支援標頭替換，因此有望以佔位符運作；但實際是否支援特定供應商的標頭名稱（例如 Anthropic 的 `x-api-key`）與 TLS 攔截設定，應先以小型請求實測[^msb-secret]。

## 方案 D：安裝 Agent Skill 並以 msb CLI 操作

microsandbox 官方提供 Agent Skills 儲存庫，其中的 `microsandbox/SKILL.md` 教導代理使用 `msb run`、`msb create`、`msb exec`、檔案複製、映像、磁碟區、快照、網路規則與 secrets 等 CLI 操作[^msb-skills]。Crush 支援 Agent Skills 開放標準，專案目錄預設會載入 `.agents/skills`、`.crush/skills`、`.claude/skills`、`.cursor/skills`，也可用 `option skill-path` 增加路徑[^crush-config]。因此可把技能檔放在專案內：

```bash
npx skills add superradcompany/skills
```

或手動把 `microsandbox/SKILL.md` 及其參考檔放到 `.agents/skills/microsandbox/`。這個方案不會自動把 Crush 的 `bash` 工具隔離，只是讓代理知道如何主動呼叫 `msb`；可搭配方案 A 的 MCP 設定，或方案 B 的 Hook 一起使用，並以 `permissions safe` 只自動允許特定的 `msb` 命令[^crush-permissions]。

## 安全與維運注意事項

- **設定檔即程式碼**：Crush 的 `crushrc` 會以完整 Bash 執行，`crush.json` 中的 `$(...)` 也會在載入時執行，且官方明確表示設定檔與外掛沒有沙箱；請勿在未審閱設定的目錄啟動 Crush[^crush-config][^crush-plugins]。
- **Hook 並非隔離邊界**：Hook 腳本本身在主機執行，`updated_input` 只是改寫工具輸入；若 Hook 失敗、逾時或被略過，命令可能回到主機執行，因此應使用 `on_error: "deny"` 等失敗即封鎖策略，並測試子代理路徑[^crush-hooks][^crush-hooks-ref]。
- **MCP 主機路徑允許清單**：避免設定 `MICROSANDBOX_MCP_HOST_PATH_POLICY=unrestricted`；只把專案根目錄與必要交換目錄加入 `MICROSANDBOX_MCP_HOST_PATHS`，降低代理透過 bind mount 或主機複製工具讀取任意檔案的風險[^msb-mcp-repo]。
- **網路與 secrets**：microsandbox 預設封鎖私有網路與主機位址，但公開網際網路仍可連線；處理不可信程式碼時應使用 `--no-net` 或 deny-by-default 的 `--net-rule`，並以 secrets 佔位符取代直接暴露金鑰[^msb-net][^msb-secret]。
- **版本變動風險**：microsandbox 標示為 beta，microsandbox-mcp 仍在 0.8.x 且星數不高；Crush 的 Hook、權限與 MCP 欄位也持續演進，部署前應固定版本並以自動化測試驗證設定格式與工具命名[^msb-repo][^msb-mcp-repo][^crush-hooks-ref]。

## 建議選擇

- **最快驗證概念**：方案 A。用 `crushrc` 加入 microsandbox-mcp，以 `enabled_tools` 限縮工具，並以 `permissions deny bash` 避免代理繞過沙箱直接在主機執行 shell。
- **要求所有 shell 命令都在沙箱內**：方案 B。以 `PreToolUse` Hook 改寫 `bash` 工具輸入，把命令轉送到既有的 microsandbox 沙箱；同時接受 Crush 檔案工具仍在主機操作的限制。
- **最高隔離強度**：方案 C。把 Crush、專案與工具鏈都放進 microVM，並以快照保存已安裝環境；需自行處理網路允許清單、終端機互動與供應商金鑰。
- **讓代理理解 microsandbox**：方案 D。安裝官方 Agent Skill，補足代理對 `msb` CLI 的操作知識，與方案 A 或 B 並用效果最佳。

## 參考資料

[^msb-repo]: Superradcompany. (n.d.). microsandbox. GitHub. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox
[^msb-arch]: Superradcompany. (n.d.). COMPATIBILITY.md. GitHub. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox/blob/main/COMPATIBILITY.md
[^msb-quick]: Microsandbox. (n.d.). Quickstart. Retrieved 2026-12-18, from https://docs.microsandbox.dev/getting-started/quickstart.md
[^msb-cli]: Microsandbox. (n.d.). CLI overview. Retrieved 2026-12-18, from https://docs.microsandbox.dev/cli/overview.md
[^msb-sandbox-cli]: Microsandbox. (n.d.). Sandbox commands. Retrieved 2026-12-18, from https://docs.microsandbox.dev/cli/sandbox-commands.md
[^msb-snapshot]: Microsandbox. (n.d.). Snapshot commands. Retrieved 2026-12-18, from https://docs.microsandbox.dev/cli/snapshot-commands.md
[^msb-vol]: Microsandbox. (n.d.). Volumes and mounts. Retrieved 2026-12-18, from https://docs.microsandbox.dev/sandboxes/volumes.md
[^msb-net]: Microsandbox. (n.d.). Networking overview. Retrieved 2026-12-18, from https://docs.microsandbox.dev/networking/overview.md
[^msb-secret]: Microsandbox. (n.d.). Secrets. Retrieved 2026-12-18, from https://docs.microsandbox.dev/sandboxes/secrets.md
[^msb-mcp-repo]: Superradcompany. (n.d.). microsandbox-mcp. GitHub. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox-mcp
[^msb-skills]: Superradcompany. (n.d.). microsandbox Agent Skill. GitHub. Retrieved 2026-12-18, from https://github.com/superradcompany/skills/blob/main/microsandbox/SKILL.md
[^crush-repo]: Charmbracelet. (n.d.). crush. GitHub. Retrieved 2026-12-18, from https://github.com/charmbracelet/crush
[^crush-install]: Charmbracelet. (n.d.). Installation. Retrieved 2026-12-18, from https://crush.charm.land/installation
[^crush-config]: Charmbracelet. (n.d.). Configuration. Retrieved 2026-12-18, from https://crush.charm.land/configuration/index
[^crush-commands]: Charmbracelet. (n.d.). Commands reference. Retrieved 2026-12-18, from https://crush.charm.land/configuration/commands
[^crush-mcps]: Charmbracelet. (n.d.). MCP servers. Retrieved 2026-12-18, from https://crush.charm.land/integrations/mcps
[^crush-hooks]: Charmbracelet. (n.d.). Hooks. Retrieved 2026-12-18, from https://crush.charm.land/integrations/hooks/index
[^crush-hooks-ref]: Charmbracelet. (n.d.). Hooks reference. Retrieved 2026-12-18, from https://crush.charm.land/integrations/hooks/reference
[^crush-permissions]: Charmbracelet. (n.d.). Tool permissions. Retrieved 2026-12-18, from https://crush.charm.land/configuration/permissions
[^crush-plugins]: Charmbracelet. (n.d.). Plugins. Retrieved 2026-12-18, from https://crush.charm.land/plugins/index
[^search-gap]: Google. (n.d.). Search results for "crush microsandbox charmbracelet superradcompany". Retrieved 2026-12-18, from https://www.google.com/search?q=crush+microsandbox+charmbracelet+superradcompany
