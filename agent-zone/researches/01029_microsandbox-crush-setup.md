# 在 Crush 中整合 microsandbox 的安裝與使用指南

## 摘要

本文說明如何把 microsandbox（`superradcompany/microsandbox`）與 Crush（`charmbracelet/crush`）搭配使用。microsandbox 是一套以 microVM 提供硬體隔離的沙箱執行環境，設計用來執行不受信任的工作負載，例如 AI agent 產生的程式碼與指令[^msb-repo][^msb-intro]。Crush 則是一個終端機 AI coding agent，本身目前沒有內建的作業系統層級沙箱，只有工具權限與指令允許／封鎖機制[^crush-repo][^crush-config]。因此，兩者的整合必須透過外部機制完成。

截至 2026-12-18，Crush 官方文件與 microsandbox-mcp 的 README 都沒有列出 Crush 專屬的 microsandbox 整合範例；但 Crush 支援通用 stdio MCP 伺服器，也支援可改寫 bash 工具輸入的 `PreToolUse` hook，因此可以用這兩種公開機制組合出可用方案[^crush-mcp][^crush-hooks][^msb-mcp]。本文提供三種方案：

- 方案 A：把 microsandbox-mcp 加入 Crush 的 MCP 伺服器清單，讓 agent 以工具呼叫方式建立與操作 microVM。
- 方案 B：用 Crush 的 `PreToolUse` hook 攔截 `bash` 工具，把指令改寫成在 microVM 內執行。
- 方案 C：直接在 microVM 內啟動整個 Crush，讓 Crush 與其 shell 指令都位於 guest 中。

方案 C 的隔離範圍最大；方案 A 最快可以完成設定；方案 B 適合想保留 host 上 Crush 操作體驗、但希望把 shell 執行移入 microVM 的情境。

> 重要限制：microsandbox 目前仍是 beta 軟體，可能出現不相容變更[^msb-repo]。另外，Crush 的 `edit`、`write`、`read` 等檔案工具並不會因為方案 B 的 bash hook 而自動被沙箱化；若需要完整隔離，應優先考慮方案 C。

## 名詞與基本架構

### microsandbox 是什麼

microsandbox 是一個 local-first 的 microVM 執行環境，用來執行不受信任的工作負載，例如 AI agent、使用者程式碼、CI job、外掛與自動化腳本[^msb-repo][^msb-intro]。每個 sandbox 都是一台輕量虛擬機，具有自己的 Linux kernel、記憶體與 vCPU，並由 libkrun 這個 VMM 透過硬體虛擬化技術排程[^msb-repo][^msb-isolation]。

平台需求如下[^msb-cli][^msb-repo]：

- Linux：需要 glibc 2.28 以上，且必須能存取 `/dev/kvm`（通常需要將使用者加入 `kvm` 群組）。
- macOS：僅支援 Apple Silicon（M1 以上），使用 Apple Hypervisor.framework。
- Windows：需要 Windows 10 以上並啟用 Windows Hypervisor Platform（WHP）；目前為預覽狀態。

microsandbox 可執行標準 OCI 容器映像，且官方宣稱在 M1 機器上平均開機時間低於 100 毫秒[^msb-repo]。它也提供 fork、snapshot、volume、網路規則與 secrets 等功能[^msb-repo][^msb-config]。

```mermaid
flowchart LR
    H[Host 上的 msb CLI 或應用程式] --> L[libkrun VMM]
    L --> V1[Sandbox 1 microVM<br/>自己的 Linux kernel]
    L --> V2[Sandbox 2 microVM<br/>自己的 Linux kernel]
    V1 --> A[agentd PID 1<br/>virtio-console 控制通道]
    V2 --> A2[agentd PID 1<br/>virtio-console 控制通道]
    H -->|virtio-console 請求| A
    H -->|virtio-console 請求| A2
```

### Crush 的沙箱現況

Crush 的官方文件將 `crushrc` 與 `crush.json` 視為 trusted code；`crushrc` 會在完整 shell 中執行，`crush.json` 中的 `$(...)` 也會在載入時展開[^crush-config]。Crush 的安全模型主要建立在工具權限系統上，而不是作業系統層級的行程隔離[^crush-repo][^crush-config]。

Crush 的權限模式包含[^crush-config][^crush-options]：

- `normal`：預設模式，需要權限時詢問使用者。
- `yolo`（`-y`）：跳過權限詢問，但危險指令仍會被封鎖。
- `sysadmin`（`-yy`）：跳過權限詢問，並允許危險指令。
- `plan`：以規劃 agent 啟動。

Crush 也支援 `permissions allow`、`permissions deny`、`permissions safe`、`permissions block` 等設定，但這些設定控制的是 agent 可以呼叫哪些工具與哪些 shell 指令，並不是把指令放進另一個核心或 VM 中執行[^crush-commands][^crush-config]。Crush 的 CLI 參考中沒有名為 `crush sandbox` 的子命令[^crush-cli]。

Crush 社群在 2025 年底曾提出沙箱支援需求，維護者將 issue 轉為 discussion 編號 #1650，討論內容集中在 bubblewrap、seatbelt、Fence、systemd-run 等方案，尚未形成內建 microsandbox 或 microVM 的實作共識[^crush-discussion][^crush-issue]。

## 前置條件與安裝

### 1. 安裝 microsandbox CLI（`msb`）

在 Linux 或 macOS 上，官方提供的安裝方式是[^msb-cli]：

```bash
curl -fsSL https://install.microsandbox.dev | sh
```

安裝腳本會把 runtime 寫入 `~/.microsandbox/`，並在 `~/.local/bin/` 建立指令連結；安裝程式不會修改 shell 啟動檔[^msb-cli]。若 `~/.local/bin` 不在 `PATH` 中，安裝程式會提示加入的路徑[^msb-cli]。

其他安裝方式包括[^msb-repo][^msb-cli]：

```bash
brew install superradcompany/tap/microsandbox
npm i -g microsandbox
uv tool install microsandbox
cargo install microsandbox
```

Windows PowerShell 安裝方式為[^msb-repo]：

```powershell
irm https://install.microsandbox.dev/windows | iex
```

安裝完成後，執行下列指令檢查環境[^msb-cli]：

```bash
msb doctor
```

若 Linux 上 KVM 無法使用，可檢查模組與裝置權限[^msb-cli]：

```bash
lsmod | grep kvm
ls -l /dev/kvm
[ -r /dev/kvm ] && [ -w /dev/kvm ] && echo "OK" || echo "FAIL"
sudo modprobe kvm_intel   # Intel CPU
sudo modprobe kvm_amd     # AMD CPU
sudo usermod -aG kvm "$USER"
```

執行 `usermod` 後通常需要重新登入，讓群組權限生效[^msb-cli]。

### 2. 驗證 microsandbox 基本操作

建立一個具名且持續存在的 sandbox，並把目前工作目錄掛載到 guest 的 `/workspace`[^msb-sandbox-cmds]：

```bash
msb create --name devbox \
  --mount-dir "$PWD:/workspace:rw" \
  -w /workspace \
  --cpus 2 --memory 2G \
  debian:bookworm-slim
```

執行指令[^msb-sandbox-cmds]：

```bash
msb exec -w /workspace devbox -- bash -lc 'uname -a && pwd && ls'
```

停止與移除[^msb-sandbox-cmds]：

```bash
msb stop devbox
msb rm devbox
```

若使用 `msb run` 但沒有指定 `--name`，該 sandbox 是臨時的，會在指令結束後自動移除；有指定 `--name` 的 sandbox 則會保留[^msb-sandbox-cmds]。

### 3. 安裝 Crush

Crush 可透過套件管理器、`go install` 或 GitHub Releases 安裝[^crush-readme]。常見方式包括：

```bash
brew install charmbracelet/tap/crush
npm install -g @charmland/crush
go install github.com/charmbracelet/crush@latest
```

Debian/Ubuntu 可加入 Charm 的 apt 倉庫[^crush-readme]：

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.charm.sh/apt/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/charm.gpg
echo "deb [signed-by=/etc/apt/keyrings/charm.gpg] https://repo.charm.sh/apt/ * *" | sudo tee /etc/apt/sources.list.d/charm.list
sudo apt update && sudo apt install crush
```

Fedora/RHEL 可加入 Charm 的 yum 倉庫[^crush-readme]：

```bash
echo '[charm]
name=Charm
baseurl=https://repo.charm.sh/yum/
enabled=1
gpgcheck=1
gpgkey=https://repo.charm.sh/yum/gpg.key' | sudo tee /etc/yum.repos.d/charm.repo
sudo yum install crush
```

Crush 的模型 API key 可透過環境變數提供，例如 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、`GEMINI_API_KEY`、`OPENROUTER_API_KEY` 等[^crush-readme]。也可以在 `crushrc` 中以 `export` 設定[^crush-config]。

Crush 設定檔的搜尋順序為[^crush-config]：

1. `./.crushrc`
2. `./crushrc`
3. `~/.config/crush/crushrc`

專案設定會從目前工作目錄往上尋找，直到目前 Git 倉庫根目錄；同一目錄中 `crushrc` 的優先權高於舊版 JSON 設定[^crush-config]。舊版 `crush.json` 仍可使用，但官方已標示為 deprecated[^crush-config]。

## 方案 A：以 MCP 伺服器使用 microsandbox

### 適用情境

這個方案適合想讓 Crush 的 agent 主動建立 microVM、執行短指令、讀寫 sandbox 內檔案，或管理 snapshot 與 volume 的情境[^msb-mcp]。它的優點是設定最快，且不需要改寫 Crush 的 `bash` 工具；缺點是 agent 必須自行選擇呼叫 microsandbox MCP 工具，Crush 內建的 `bash` 工具仍然直接在 host 上執行[^crush-mcp][^crush-hooks]。

### 安裝 microsandbox-mcp

microsandbox-mcp 是 Superrad Company 提供的官方 MCP 伺服器，透過 stdio 傳輸，使用方式為[^msb-mcp]：

```bash
npx -y microsandbox-mcp
```

它提供 40 個以上的工具，涵蓋 runtime 檢查、sandbox 生命週期、指令執行、檔案系統、metrics、volume、image、snapshot、SSH/SFTP 等類別[^msb-mcp]。此倉庫星數約 25 顆，屬於低星數專案，但因為它是由 microsandbox 同一組織維護的官方橋接工具，所以在本文中仍納入說明[^msb-mcp]。

### 在 `crushrc` 加入 MCP 伺服器

在 `crushrc` 中使用 Crush 的 `mcp add` 指令。stdio 是預設傳輸類型，`--args` 可重複指定，`--env` 接收 key 與 value[^crush-commands][^crush-mcp]：

```bash
mcp add microsandbox \
  --type stdio \
  --command npx \
  --args "-y" \
  --args "microsandbox-mcp" \
  --env MICROSANDBOX_MCP_HOST_PATHS "$HOME/projects:/tmp" \
  --timeout 60
```

`MICROSANDBOX_MCP_HOST_PATHS` 是用冒號分隔的 host 路徑允許清單，預設值是目前工作目錄；它會影響 bind mount、host copy 與 snapshot save/load 等操作[^msb-mcp]。`--timeout` 可避免第一次透過 npx 下載套件時超過 Crush 預設的 10 秒啟動逾時[^crush-commands]。

### 等價的 `crush.json` 設定

若使用舊版 JSON 設定，可寫成[^crush-mcp]：

```json
{
  "mcp": {
    "microsandbox": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "microsandbox-mcp"],
      "env": {
        "MICROSANDBOX_MCP_HOST_PATHS": "/home/you/projects:/tmp"
      },
      "timeout": 60
    }
  },
  "permissions": {
    "allowed_tools": [
      "view",
      "ls",
      "grep",
      "mcp__microsandbox__runtime_check",
      "mcp__microsandbox__sandbox_run",
      "mcp__microsandbox__sandbox_list",
      "mcp__microsandbox__sandbox_exec",
      "mcp__microsandbox__sandbox_fs_read",
      "mcp__microsandbox__sandbox_fs_write"
    ]
  }
}
```

Crush 的 MCP 工具命名格式為 `mcp__<server>__<tool>`；舊版 `mcp_<server>_<tool>` 名稱在載入時有相容處理[^crush-mcp]。若不想讓 agent 使用某個工具，可在 MCP 設定中使用 `--disabled-tools`，或用 `--enabled-tools` 做成白名單[^crush-mcp]。

### 在 `crushrc` 中預先允許特定 MCP 工具

若希望 agent 呼叫 microsandbox 工具時不逐一跳出權限詢問，可使用[^crush-mcp]：

```bash
permissions allow \
  mcp__microsandbox__runtime_check \
  mcp__microsandbox__sandbox_run \
  mcp__microsandbox__sandbox_create \
  mcp__microsandbox__sandbox_list \
  mcp__microsandbox__sandbox_inspect \
  mcp__microsandbox__sandbox_exec \
  mcp__microsandbox__sandbox_shell \
  mcp__microsandbox__sandbox_fs_read \
  mcp__microsandbox__sandbox_fs_list \
  mcp__microsandbox__sandbox_fs_write
```

`permissions deny` 的優先權高於 `permissions allow`；若同時列出，deny 會生效[^crush-mcp]。

### 使用方式

啟動 Crush 後，agent 可以透過 MCP 工具執行例如[^msb-mcp]：

- `runtime_check`：檢查 `msb` 與 `libkrunfw` 是否可用。
- `sandbox_run`：建立臨時 sandbox、執行指令、回傳輸出後移除。
- `sandbox_create`：建立具名且持久的 sandbox。
- `sandbox_exec` 或 `sandbox_shell`：在既有 sandbox 中執行指令。
- `sandbox_fs_read`、`sandbox_fs_write`、`sandbox_fs_list`：操作 sandbox 檔案系統。
- `sandbox_metrics`：讀取 CPU、記憶體與網路統計。
- `snapshot_*`、`volume_*`、`image_*`：管理快照、volume 與映像。

### 限制與注意事項

- Crush 的內建 `bash` 工具不會自動改為使用 microsandbox；agent 必須被明確要求使用 microsandbox MCP 工具[^crush-mcp][^crush-hooks]。
- microsandbox-mcp 本身是執行在 host 上的 MCP 伺服器行程，Crush 並不會把它放進 sandbox 中執行[^crush-mcp][^crush-repo]。
- 若 agent 需要執行長時間的互動式程式，應考慮使用 `sandbox_exec_start` 系列工具，或改用方案 B 的 hook 改寫方式[^msb-mcp]。
- microsandbox 官方另提供 Agent Skills（`npx skills add superradcompany/skills`），其文件列出 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot 等客戶端[^msb-mcp][^msb-quickstart]；若要在 Crush 中使用 skill，可透過 `option skill-path` 加入自訂 skill 目錄，但需自行確認安裝器產生的目錄結構是否符合 Crush 的 skill 慣例[^crush-options]。

## 方案 B：以 `PreToolUse` hook 把 bash 指令改寫進 microVM

### 適用情境

Crush 的 hook 系統支援 13 種事件，其中 `PreToolUse` 會在工具執行前觸發，並可透過 stdout 回傳 JSON 來允許、拒絕、注入上下文，或改寫工具輸入[^crush-commands][^crush-hooks]。`updated_input` 會以淺層合併方式覆寫 `tool_input` 中的欄位，因此可以把原本的 `bash` 指令改寫成 `msb exec ...` 指令[^crush-hooks]。

這個方案讓 Crush 的內建 `bash` 工具自動在 microVM 中執行指令，適合希望保留 Crush 在 host 上操作、但把 shell 執行移入 microVM 的情境。要注意 Crush 的檔案工具（`edit`、`write`、`read` 等）不會經過 `bash` hook，仍然直接在 host 上執行。

### 流程

```mermaid
sequenceDiagram
    participant A as Crush agent
    participant T as Crush bash tool
    participant H as PreToolUse hook
    participant M as msb CLI
    participant V as microVM sandbox

    A->>T: 呼叫 bash 工具<br/>command = "go test ./..."
    T->>H: 傳入 stdin JSON 與環境變數
    H->>H: 解析 tool_input.command 與 cwd
    H->>M: 確認 sandbox 存在<br/>msb inspect
    M-->>H: 狀態
    H-->>T: 回傳 updated_input.command
    T->>M: 執行改寫後的命令<br/>msb exec ... bash -lc
    M->>V: 在 guest 中執行命令
    V-->>M: stdout / stderr / exit code
    M-->>T: 回傳輸出與狀態
    T-->>A: 顯示結果
```

### Hook 腳本範例

以下是一個參考實作。它會依目前工作目錄雜湊出一個 sandbox 名稱，第一次遇到該目錄時建立 sandbox，並把該目錄掛載到 guest 的 `/workspace`。之後每次 `bash` 呼叫都會被改寫成在該 sandbox 中執行[^crush-hooks][^msb-sandbox-cmds]。

建立檔案 `crush-msb-hook.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail

payload=$(cat)
cmd=$(printf '%s' "$payload" | jq -r '.tool_input.command // empty')
cwd=$(printf '%s' "$payload" | jq -r '.cwd // empty')

if [ -z "$cmd" ]; then
  printf '{}\n'
  exit 0
fi

if [ -z "$cwd" ]; then
  cwd=$(pwd)
fi

sandbox="crush-sbx-$(printf '%s' "$cwd" | sha256sum | cut -c1-12)"

if ! msb inspect "$sandbox" >/dev/null 2>&1; then
  msb create --name "$sandbox" \
    --mount-dir "$cwd:/workspace:rw" \
    -w /workspace \
    --cpus 2 --memory 2G \
    debian:bookworm-slim >/dev/null
fi

jq -n \
  --arg cmd "$cmd" \
  --arg sandbox "$sandbox" \
  '{
    decision: "allow",
    context: ("Running command inside microsandbox " + $sandbox),
    updated_input: {
      command: (
        "msb exec -w /workspace -q --no-tty " +
        $sandbox +
        " -- bash -lc " +
        ($cmd | @sh)
      )
    }
  }'
```

讓腳本可執行：

```bash
chmod +x crush-msb-hook.sh
```

這個範例需要 host 上已安裝 `jq` 與 `msb`。`jq` 的 `@sh` 會把原始命令安全地加上 shell 引號；Crush 的 hook 會接收 stdin JSON，並在 exit code 0 時解析 stdout 的 JSON[^crush-hooks]。

### 在 `crushrc` 註冊 hook

使用 Crush 的 `hook add` 指令註冊 `PreToolUse` hook，並用 `--matcher` 限定只比對 `bash` 工具[^crush-commands]：

```bash
hook add PreToolUse \
  --matcher '^bash$' \
  --command '/absolute/path/to/crush-msb-hook.sh' \
  --name crush-msb-bash
```

`--command` 必須是實際可執行檔路徑；若使用相對路徑，建議改成絕對路徑[^crush-commands]。`--timeout` 預設為 30 秒，若 sandbox 第一次啟動或拉取映像較久，可視情況調高[^crush-commands]。

### 事前準備映像

為了避免第一次執行時才拉取映像，可先執行[^msb-cli]：

```bash
msb pull debian:bookworm-slim
```

範例映像 `debian:bookworm-slim` 不包含 `git`、編譯器等開發工具；實際使用時，建議換成包含必要工具的 OCI 映像，或在 sandbox 建立後以 `msb exec` 安裝所需套件[^msb-sandbox-cmds]。也可以在 sandbox 建立後執行一次：

```bash
msb exec crush-sbx-xxxxxxxxxxxx -- bash -lc '
  apt-get update &&
  apt-get install -y --no-install-recommends git ca-certificates curl
'
```

其中 `crush-sbx-xxxxxxxxxxxx` 是腳本依工作目錄雜湊產生的名稱；可先用 `msb ls` 查看實際名稱[^msb-sandbox-cmds]。

### 安全性與行為注意事項

- Hook 回傳 `decision: "allow"` 會直接略過權限詢問；若不希望自動允許，可移除 `decision` 欄位，讓 Crush 仍走一般權限流程[^crush-hooks]。
- `updated_input` 是淺層合併；若原始 `bash` 工具輸入還有 `timeout` 等欄位，這些欄位會被保留[^crush-hooks]。
- `msb exec` 的 `--no-tty` 會強制以非互動模式執行，適合 Crush 的內建 bash 工具；若需要互動式終端，應改用方案 C 並加上 `-t`[^msb-sandbox-cmds]。
- Sandbox 內的指令會透過 bind mount 寫入 host 上的專案目錄；若想限制寫入，可改用唯讀掛載 `:ro`，或只掛載專用的 git worktree[^msb-sandbox-cmds][^msb-config]。
- 若要進一步限制網路，可使用 `--no-net` 或 `--net-default deny` 搭配 `--net-rule`[^msb-config][^msb-sandbox-cmds]。例如只允許特定網域[^msb-config]：

```bash
msb run alpine --net-default deny --net-rule "allow@api.github.com,allow@*.githubusercontent.com"
```

- microsandbox 預設網路設定檔是 `public`，會允許公開網際網路，但封鎖私有、loopback、link-local 與 metadata 位址[^msb-config]。
- 此方案只覆蓋 Crush 的 `bash` 工具；檔案工具與 MCP 伺服器仍不在 microVM 中執行[^crush-hooks][^crush-mcp]。

## 方案 C：在 microsandbox 內執行整個 Crush

### 適用情境

若目標是讓 Crush 本身、Crush 的檔案工具與 shell 指令都在硬體隔離的 guest 中執行，最直接的方式是把 Crush 安裝進 microVM，並在 microVM 內啟動 Crush[^msb-quickstart][^msb-claude]。Crush 是終端機 TUI，microsandbox 的 `msb exec` 支援 `-t` 配置 pseudo-terminal，可正常顯示 TUI 與處理鍵盤輸入[^msb-sandbox-cmds]。

### 建立具名 sandbox

建立一台具名 sandbox，並把目前專案目錄掛載到 guest 的 `/workspace`[^msb-sandbox-cmds]：

```bash
msb create --name crush-dev \
  --replace \
  --cpus 4 --memory 4G \
  --mount-dir "$PWD:/workspace:rw" \
  -w /workspace \
  node:24-bookworm
```

`--replace` 會在名稱已存在時先替換舊 sandbox；若不希望每次重建，請省略 `--replace` 並先檢查 sandbox 是否已存在[^msb-sandbox-cmds]。

### 安裝 Crush 並啟動

在 sandbox 內安裝 Crush 後啟動 TUI[^crush-readme][^msb-sandbox-cmds]：

```bash
msb exec -t -w /workspace crush-dev -- bash -lc '
  apt-get update &&
  apt-get install -y --no-install-recommends ca-certificates git &&
  npm install -g @charmland/crush &&
  exec crush
'
```

若模型供應商需要 API key，可在執行時透過 `-e` 傳入，或預先寫入 sandbox 內的設定[^msb-sandbox-cmds][^crush-readme]：

```bash
msb exec -t -w /workspace \
  -e ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" \
  crush-dev -- bash -lc 'exec crush'
```

離開 Crush 後，若 sandbox 仍在執行，可以重新 attach[^msb-sandbox-cmds][^msb-claude]：

```bash
msb exec -t -w /workspace crush-dev -- bash -lc 'exec crush'
```

若要停止與清理[^msb-sandbox-cmds]：

```bash
msb stop crush-dev
msb rm crush-dev
```

### 網路與 secrets

因為 Crush 需要連線到模型 API，預設的 `public` 網路設定通常可以運作；若要限制網路，可使用 `--net-default deny` 與 `--net-rule` 建立白名單[^msb-config]。進階使用者也可使用 Sandboxfile 的 `secrets` 欄位，設定允許使用該 secret 的目標網域，讓 secret 在網路層注入[^msb-config]。

```mermaid
flowchart TB
    subgraph Host["Host 作業系統"]
        P[專案目錄]
        M[msb CLI]
    end
    subgraph VM["microVM sandbox crush-dev"]
        C[Crush TUI]
        F[檔案工具]
        B[bash 工具]
        K[guest Linux kernel]
        C --> F
        C --> B
        F --> K
        B --> K
    end
    M -->|建立與 exec| VM
    P -->|bind mount :rw| K
```

### 注意事項

- 這個方案仍可讓 guest 透過 bind mount 修改 host 上的專案目錄；若需要更嚴格的隔離，可改成唯讀掛載、複製專案進 sandbox，或使用獨立的 git worktree[^msb-sandbox-cmds][^msb-config]。
- `msb exec -t` 是讓 TUI 正常運作的關鍵；若沒有配置 PTY，互動式終端介面可能無法正確渲染[^msb-sandbox-cmds]。
- 若要在 sandbox 內使用 `crush --yolo` 或 `crush -yy`，請注意 `-yy` 會連危險指令都允許；在 microVM 隔離下風險較低，但仍需考慮 host bind mount 的寫入範圍[^crush-config][^crush-repo]。
- Crush 的設定檔可在 guest 內建立，或將 host 的 `~/.config/crush` 以唯讀方式掛載進 guest；Crush 支援 `CRUSH_GLOBAL_CONFIG` 等環境變數覆寫設定位置[^crush-config]。
- microsandbox 官方針對 Claude Code 提供了在 microVM 內執行 coding agent 的範例，包含使用 `msb run -t --name ... --mount-dir ./my-project:/workspace:rw --workdir /workspace` 與 `msb exec -t ...` 重新 attach 的模式；Crush 的用法與此模式相同[^msb-claude][^msb-quickstart]。

## 三種方案比較與建議

- 若只是想讓 agent 能呼叫 microVM 執行不受信任程式碼，且不想改動 Crush 行為：使用方案 A，將 `microsandbox-mcp` 加入 `crushrc`，再用 `permissions allow` 開放所需工具[^crush-mcp][^msb-mcp]。
- 若希望 Crush 的 `bash` 工具自動進入 microVM，且可接受檔案工具仍在 host：使用方案 B，以 `PreToolUse` hook 改寫 `bash` 指令[^crush-hooks][^crush-commands]。
- 若希望 Crush 與其所有工具都在 microVM 中執行，尤其是要搭配 `--yolo` 或 `--sysadmin` 模式：使用方案 C，在 microVM 內安裝並啟動 Crush[^msb-sandbox-cmds][^crush-config]。
- 無論使用哪個方案，都應先執行 `msb doctor` 確認 KVM、`libkrunfw` 與 runtime 狀態，再進行 Crush 設定[^msb-cli]。

## 已知限制與待觀察事項

- Crush 目前沒有原生 sandbox 子命令或內建 microVM 整合；社群討論仍在進行中，未來可能出現原生沙箱方案[^crush-cli][^crush-discussion]。
- microsandbox 是 beta 軟體，CLI 與 MCP 工具介面可能變動[^msb-repo]。
- microsandbox-mcp 的 GitHub 星數約 25 顆，屬於低星數專案；其相容性與長期維護狀況應持續觀察[^msb-mcp]。
- Crush 的 hook 系統與 MCP 工具命名曾隨版本調整；實際設定時應以目前安裝版本的 `crush --version` 與官方文件為準[^crush-mcp][^crush-config]。
- 若使用 `crush.json`，需注意官方已將其標示為 deprecated，新設定選項只會加入 Bash 形式的 `crushrc`[^crush-config]。

## 參考文獻

[^msb-repo]: Superrad Company. (n.d.). superradcompany/microsandbox. GitHub. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox

[^msb-intro]: Microsandbox. (n.d.). Introduction. Retrieved 2026-12-18, from https://docs.microsandbox.dev/getting-started/introduction

[^msb-cli]: Microsandbox. (n.d.). CLI overview. Retrieved 2026-12-18, from https://docs.microsandbox.dev/cli/overview

[^msb-sandbox-cmds]: Microsandbox. (n.d.). Sandbox commands. Retrieved 2026-12-18, from https://docs.microsandbox.dev/cli/sandbox-commands

[^msb-config]: Microsandbox. (n.d.). Configuration. Retrieved 2026-12-18, from https://docs.microsandbox.dev/cli/configuration

[^msb-quickstart]: Microsandbox. (n.d.). Quickstart. Retrieved 2026-12-18, from https://docs.microsandbox.dev/getting-started/quickstart

[^msb-isolation]: Microsandbox. (n.d.). Security and isolation. Retrieved 2026-12-18, from https://docs.microsandbox.dev/security/isolation

[^msb-claude]: Microsandbox. (n.d.). Run Claude Code in microsandbox. Retrieved 2026-12-18, from https://docs.microsandbox.dev/how-to/agents/claude-code

[^msb-mcp]: Superrad Company. (n.d.). microsandbox-mcp. GitHub. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox-mcp

[^crush-repo]: Charm. (n.d.). charmbracelet/crush. GitHub. Retrieved 2026-12-18, from https://github.com/charmbracelet/crush

[^crush-readme]: Charm. (n.d.). Crush README. GitHub. Retrieved 2026-12-18, from https://raw.githubusercontent.com/charmbracelet/crush/main/README.md

[^crush-config]: Charm. (n.d.). Configuration. Crush. Retrieved 2026-12-18, from https://crush.charm.land/configuration/index

[^crush-commands]: Charm. (n.d.). Commands. Crush. Retrieved 2026-12-18, from https://crush.charm.land/configuration/commands

[^crush-hooks]: Charm. (n.d.). Hook input/output. Crush. Retrieved 2026-12-18, from https://crush.charm.land/integrations/hooks/input-output

[^crush-mcp]: Charm. (n.d.). MCPs. Crush. Retrieved 2026-12-18, from https://crush.charm.land/integrations/mcps

[^crush-options]: Charm. (n.d.). Options. Crush. Retrieved 2026-12-18, from https://crush.charm.land/configuration/options

[^crush-cli]: Charm. (n.d.). CLI reference. Crush. Retrieved 2026-12-18, from https://crush.charm.land/reference/cli

[^crush-discussion]: Charmbracelet. (n.d.). Support sandboxing (Discussion #1650). GitHub. Retrieved 2026-12-18, from https://github.com/charmbracelet/crush/discussions/1650

[^crush-issue]: dwt. (n.d.). Support sandboxing (Issue #1541). GitHub. Retrieved 2026-12-18, from https://github.com/charmbracelet/crush/issues/1541
