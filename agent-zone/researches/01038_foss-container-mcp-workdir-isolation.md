# 以容器隔離工作目錄並僅透過 MCP 暴露給 LLM Agent 的 FOSS 方案調查

## 摘要

本報告調查可用於「將宿主機的工作資料夾掛載進容器（沙箱），並僅透過 MCP（Model Context Protocol）伺服器暴露給 LLM Agent」的自由與開源軟體（FOSS）方案。核心動機是隔離與安全：避免 LLM Agent 直接讀寫宿主機檔案系統，而是讓 Agent 只能透過受控的 MCP 工具介面存取被允許的路徑。

主要發現如下：

1. **MCP 是標準化介面**：MCP 是一個開源協定，用以連接 AI 應用程式與外部資料源、工具及工作流程，常被比喻為「AI 應用的 USB-C 埠」[^mcp-intro]。
2. **最直接的官方做法**：`modelcontextprotocol/servers` 倉庫中的 filesystem 伺服器提供官方 Docker 映像 `mcp/filesystem`，以 `docker run -i --rm --mount ... mcp/filesystem /projects` 方式掛載指定目錄並限制可存取路徑[^official-fs-docker]。
3. **完整的微虛擬機沙箱方案**：`superradcompany/microsandbox`（約 9.5k stars，Apache 2.0）及其 MCP 伺服器 `superradcompany/microsandbox-mcp` 提供以 KVM 為基礎的 microVM 隔離，並以白名單環境變數 `MICROSANDBOX_MCP_HOST_PATHS` 控制可存取的主機路徑[^microsandbox][^microsandbox-mcp]。
4. **另一個微虛擬機選項**：`boxlite-ai/boxlite`（約 2.8k stars，Apache 2.0）及其 `boxlite-mcp` 提供可嵌入、無常駐守護程序的 microVM 沙箱，並支援唯讀／可讀寫的 volume 掛載[^boxlite][^boxlite-mcp]。
5. **容器層級的閘道方案**：`docker/mcp-gateway`（約 1.7k stars，MIT）以 Docker 容器執行 MCP 伺服器，預設將宿主機綁定掛載設為唯讀，並以允許路徑清單與敏感路徑封鎖來限制掛載[^docker-gateway][^docker-gateway-security]。惟此倉庫已於 2026-12-17 被標記為封存（archived）[^docker-gateway]。
6. **其他相關方案**：`agent-infra/sandbox`（約 6.5k stars，Apache 2.0）將瀏覽器、Shell、檔案、MCP 與 VSCode Server 整合於單一 Docker 容器，可掛載工作目錄至 `/home/gem/workspace`[^agent-infra-sandbox]。

以下章節將先說明問題背景與 MCP 的角色，再逐一介紹各方案，最後以比較表與選型建議作結。

---

## 1. 問題背景

### 1.1 為何要隔離工作目錄

當 LLM Agent 需要操作本機專案檔案時，若直接讓 Agent 的程序擁有宿主機檔案系統存取權，Agent 產生的錯誤指令、提示注入攻擊或惡意工具呼叫都可能導致宿主機檔案被任意讀取、修改或刪除。將工作目錄放入容器或虛擬機沙箱，並僅透過 MCP 暴露受限的檔案操作工具，可達成以下效果：

- **路徑限制**：Agent 只能看到被掛載或複製進沙箱的目錄，無法觸及其他宿主機路徑。
- **權限限制**：可將掛載設為唯讀，或限制容器為非 root 使用者、移除 Linux 能力（capabilities）。
- **網路與資源限制**：沙箱可停用或限制網路對外連線，並限制 CPU、記憶體使用量。
- **稽核與可拋棄性**：容器或微虛擬機可隨時銷毀重建，降低持久化污染風險。

### 1.2 MCP 的角色

MCP（Model Context Protocol）是一個開源標準，定義 AI 應用程式（Client）與外部系統（Server）之間的雙向通訊方式，可連接資料源（檔案、資料庫）、工具（搜尋引擎、計算器等）與工作流程（提示詞）[^mcp-intro]。官方文件將 MCP 稱為「AI 應用的 USB-C 埠」，並在協定規格中將安全（包含授權、本機伺服器安全）列為一級議題[^mcp-intro]。

在此架構下，LLM Agent 只與 MCP Client 互動，MCP Client 再透過 stdio 或 HTTP/SSE 等傳輸方式呼叫 MCP Server；MCP Server 本身可執行於容器或微虛擬機中，僅持有被允許的工作目錄。因此「容器化 MCP 伺服器」即成為隔離的做法。

```mermaid
flowchart LR
    Agent["LLM Agent / MCP Client"] -->|MCP 協定 stdio/HTTP| Server["MCP Server（容器或 microVM）"]
    Server -->|唯讀或讀寫掛載| Workdir["宿主機工作目錄"]
    Server -.->|受限或停用| Network["網路"]
    Agent -.->|不直接存取| Workdir
```

---

## 2. 方案一：官方 `mcp/filesystem` 容器映像

### 2.1 概述

`modelcontextprotocol/servers` 是 MCP 官方參考伺服器倉庫（約 93k stars），其中 `filesystem` 提供檔案系統 MCP 伺服器，並附有 Dockerfile 以建置 Docker 映像[^official-fs-docker][^official-fs-servers]。此映像以非 root 的使用者（UID 1000，`node` 使用者）執行，可存取的目錄由執行時的參數傳入，且目錄須掛載於 `/projects` 之下[^official-fs-docker]。

### 2.2 掛載方式

官方文件提供的 Docker 執行範例使用 `--mount` 語法，並可於掛載選項加上 `ro` 使其成為唯讀[^official-fs-docker]：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "--mount", "type=bind,src=/Users/username/Desktop,dst=/projects/Desktop",
        "--mount", "type=bind,src=/path/to/other/allowed/dir,dst=/projects/other/allowed/dir,ro",
        "mcp/filesystem",
        "/projects"
      ]
    }
  }
}
```

### 2.3 安全機制與特性

- **路徑允許清單**：伺服器只允許存取命令列參數指定的目錄，所有目錄須掛載於 `/projects` 之下[^official-fs-docker]。
- **唯讀掛載**：可於綁定掛載選項加上 `ro`，使該目錄對伺服器而言為唯讀[^official-fs-docker]。
- **非 root 執行**：映像預設以 UID 1000 執行；若宿主機使用者的 UID 不同，可加上 `--user <uid>:<gid>`[^official-fs-docker]。
- **適用情境**：這是最輕量、最直接的「把工作目錄掛進容器並用 MCP 暴露」方案，適合只需要檔案讀寫工具的 Agent，且信任官方映像程式碼的情境。

---

## 3. 方案二：microsandbox 與 microsandbox-mcp

### 3.1 概述

`superradcompany/microsandbox` 是一個以 Rust 撰寫的「local-first microVM runtime」，目前約 9.5k stars、Apache 2.0 授權[^microsandbox][^microsandbox-verify]。每個沙箱都是一個輕量虛擬機，擁有自己的 Linux 核心、檔案系統與網路邊界，而非與宿主機共用核心的容器[^microsandbox-mcp]。在 Linux 上使用 KVM、macOS 上使用 Apple Hypervisor、Windows 上使用 Hyper-V（透過 `libkrun`）實現硬體層級隔離，啟動時間平均低於 100 毫秒，並支援 OCI 映像、檔案系統快照、檢查點還原與各沙箱的網路對外限制[^microsandbox][^microsandbox-mcp]。

其官方 MCP 伺服器為 `superradcompany/microsandbox-mcp`（約 25 stars，Apache 2.0）[^microsandbox-mcp][^microsandbox-verify]，提供沙箱生命週期管理、命令執行、檔案系統操作、volume、映像、快照、SSH/SFTP、資源監控等工具[^microsandbox-mcp]。

### 3.2 掛載與主機路徑控制

- **白名單環境變數**：`MICROSANDBOX_MCP_HOST_PATHS` 為以冒號分隔的主機路徑允許清單，預設為目前工作目錄；只有清單中的路徑可被用於綁定掛載、主機檔案複製、快照儲存／載入等操作[^microsandbox-mcp]。
- **策略開關**：`MICROSANDBOX_MCP_HOST_PATH_POLICY` 可設為 `allowlist`（預設）或 `unrestricted`[^microsandbox-mcp]。
- **複製工具**：`sandbox_fs_copy_from_host` 與 `sandbox_fs_copy_to_host` 可在允許清單範圍內將檔案複製進出沙箱[^microsandbox-mcp]。
- **Volume 子系統**：提供 `volume_create`、`volume_list`、`volume_inspect`、`volume_remove` 等工具，可建立目錄或磁碟形式的 volume 並設定配額[^microsandbox-mcp]。

### 3.3 評價

microsandbox 提供比一般容器更強的隔離邊界（硬體虛擬化），並且 MCP 伺服器層級即內建主機路徑白名單，適合需要嚴格隔離、又不希望 Agent 直接接觸宿主機檔案系統的場合。其 MCP 伺服器可透過 `npx -y microsandbox-mcp` 安裝[^microsandbox-mcp]。

---

## 4. 方案三：BoxLite 與 boxlite-mcp

### 4.1 概述

`boxlite-ai/boxlite` 是另一個以 Rust 撰寫的 microVM runtime，主打「AI Agent 的 microVM」，目前約 2.8k stars、Apache 2.0 授權[^boxlite][^boxlite-verify]。其特色是無常駐守護程序（daemonless）、可嵌入函式庫、可直接執行 OCI（Docker）映像、啟動時間低於 50 毫秒，支援 Linux（KVM）與 macOS（Hypervisor.framework）等平台[^boxlite]。

官方 MCP 伺服器 `boxlite-ai/boxlite-mcp`（約 43 stars，Apache 2.0）提供四類工具：`computer`（Ubuntu 桌面）、`browser`（Chromium 與 CDP）、`code_interpreter`（Python 執行沙箱）與 `sandbox`（通用 shell 命令容器）[^boxlite-mcp][^boxlite-verify]，可透過 `uvx boxlite-mcp` 或 `pip install boxlite-mcp` 安裝[^boxlite-mcp]。

### 4.2 掛載與隔離

BoxLite 的 README 列出其儲存與狀態功能包含：volume 掛載（唯讀／可讀寫）、每 box 的 QCOW2 磁碟與寫時複製（copy-on-write）、雙向檔案複製、匯出／匯入 `.boxlite` 封存檔，以及可脫離父程序存活的 detached box[^boxlite]。網路方面支援對外連線、TCP 埠轉發、通道與 `allow_net` 對外允許清單[^boxlite]。

### 4.3 評價

BoxLite 與 microsandbox 定位相近，皆提供 microVM 等級隔離。BoxLite 強調無守護程序與可嵌入性，適合希望把沙箱直接嵌入應用程式或本機開發環境的使用者；其 MCP 伺服器偏向提供通用「電腦」與瀏覽器操作，而非專注於檔案系統路徑白名單。

---

## 5. 方案四：Docker MCP Gateway

### 5.1 概述與狀態

`docker/mcp-gateway` 是 Docker 的 MCP CLI 外掛與閘道，作為 AI Client 與 MCP 伺服器（以 Docker 容器執行）之間的安全邊界與路由層，約 1.7k stars、MIT 授權[^docker-gateway][^docker-gateway-verify]。需要注意的是，此倉庫已於 2026-12-17 被標記為封存（archived）而轉為唯讀[^docker-gateway][^docker-gateway-verify]。

其架構為 `AI Client → MCP Gateway → MCP Servers（Docker 容器）`，每個 MCP 伺服器在獨立 Docker 容器中執行[^docker-gateway]。

### 5.2 掛載與安全機制

官方安全文件描述的重點包括[^docker-gateway-security]：

- **綁定掛載預設唯讀**：宿主機路徑綁定預設為唯讀（read-only），且必須解析在受信任目錄（如 `~/.docker/mcp/catalogs/` 或 `MCP_GATEWAY_DOCKER_BIND_ALLOWED_PATHS` 所列路徑）之下。
- **敏感路徑封鎖**：不可掛載已知的系統或憑證敏感路徑；可寫入掛載須以 `MCP_GATEWAY_DOCKER_BIND_ALLOW_WRITABLE_PATHS` 明確開放。
- **容器強化**：啟用 `no-new-privileges`，可設定 CPU 與記憶體上限，預設不傳遞宿主機環境變數。
- **密鑰管理**：密鑰依伺服器隔離，且 `--block-secrets` 預設掃描工具呼叫參數與回應以避免密鑰外洩。
- **網路與驗證**：可透過 `--block-network` 封鎖網路，HTTP 傳輸預設要求 Bearer Token，映像簽章驗證預設啟用。

### 5.3 評價

Docker MCP Gateway 特別適合已經使用 Docker 生態、需要同時管理多個 MCP 伺服器並集中控管掛載與密鑰的團隊。它不提供 microVM 等級隔離，但提供了完整的容器層級掛載預設唯讀與允許清單機制。由於原倉庫已封存，評估採用時需留意後續維護狀態。

---

## 6. 方案五：agent-infra/sandbox（AIO Sandbox）

### 6.1 概述

`agent-infra/sandbox` 是「All-in-One Sandbox for AI Agents」，約 6.5k stars、Apache 2.0 授權[^agent-infra-sandbox][^agent-infra-verify]。它將瀏覽器（VNC 與 CDP）、Shell、檔案操作、MCP Hub、Jupyter 與 VSCode Server 整合於單一 Docker 容器中，並在 8080 埠提供 REST API 與 MCP 端點（`http://localhost:8080/mcp`）[^agent-infra-sandbox]。

### 6.2 掛載方式

官方建議以 `docker run` 或 `docker-compose` 啟動，並將工作目錄掛載至 `/home/gem/workspace`（可使用具名 volume 或宿主機綁定掛載）[^agent-infra-sandbox]。容器內的檔案 MCP 工具提供 `read`、`write`、`list`、`search`、`replace` 操作[^agent-infra-sandbox]。

### 6.3 評價

AIO Sandbox 適合需要瀏覽器自動化與完整開發環境的 Agent。需注意官方啟動指令使用 `--security-opt seccomp=unconfined`（為配合瀏覽器沙箱），因此其隔離強度主要來自容器邊界而非強化 seccomp 設定[^agent-infra-sandbox]。

---

## 7. 其他值得注意的小型方案

以下方案規模較小、stars 數較低，列舉供特定需求參考：

- **`Automata-Labs-team/code-sandbox-mcp`**（MIT，約 329 stars）：以 Docker 容器執行沙箱，提供 `sandbox_initialize`、`sandbox_exec`、`copy_project`、`copy_file` 等工具；Agent 只會取得被明確複製進容器的檔案，而非直接掛載宿主機目錄[^code-sandbox-mcp]。
- **`pottekkat/sandbox-mcp`**（MIT，約 128 stars）：以 Go 撰寫，使用預先建置的 Docker 沙箱映像執行各語言程式碼，沙箱容器預設不掛載宿主機 volume，適合純程式碼執行隔離[^pottekkat-sandbox-mcp]。

---

## 8. 方案比較

| 方案 | Stars（約） | 授權 | 隔離技術 | 工作目錄暴露方式 | 適合情境 |
|---|---|---|---|---|---|
| `mcp/filesystem`（官方） | 93k（整個 servers 倉庫） | MIT／Apache 2.0（倉庫混合） | Docker 容器 | `docker run --mount ...` 綁定掛載＋命令列參數限制可存取目錄 | 只需檔案工具、追求最簡部署 |
| `microsandbox` + `microsandbox-mcp` | 9.5k／25 | Apache 2.0 | microVM（KVM 等） | 主機路徑白名單 `MICROSANDBOX_MCP_HOST_PATHS`、volume、複製工具 | 需要嚴格隔離與路徑白名單 |
| `boxlite` + `boxlite-mcp` | 2.8k／43 | Apache 2.0 | microVM（KVM 等） | volume 掛載（唯讀／讀寫）、雙向檔案複製 | 可嵌入、無守護程序的沙箱 |
| `docker/mcp-gateway` | 1.7k | MIT | Docker 容器 | 綁定掛載預設唯讀、允許路徑清單、可寫入需明確開放 | 多 MCP 伺服器集中控管（倉庫已封存） |
| `agent-infra/sandbox` | 6.5k | Apache 2.0 | Docker 容器 | 掛載至 `/home/gem/workspace` | 需要瀏覽器與完整開發環境 |

---

## 9. 選型建議

- **只想把單一工作目錄安全地暴露給 Agent 的檔案工具**：使用官方 `mcp/filesystem` 映像，將工作目錄以 `ro` 綁定掛載，並以命令列參數限定可存取路徑[^official-fs-docker]。
- **需要抵禦惡意或高風險 Agent 行為**：優先考慮 microVM 等級隔離的 `microsandbox`（Apache 2.0，內建主機路徑白名單）或 `boxlite`，避免與宿主機共用核心的容器逃脫風險[^microsandbox][^boxlite]。
- **已在 Docker 生態中管理多個 MCP 伺服器**：評估 `docker/mcp-gateway` 的唯讀掛載預設、敏感路徑封鎖與密鑰隔離功能，但需注意其倉庫已封存[^docker-gateway][^docker-gateway-security]。
- **需要瀏覽器與多工具整合環境**：可評估 `agent-infra/sandbox`，並確認其 `seccomp=unconfined` 的取捨是否符合安全要求[^agent-infra-sandbox]。

---

## 參考資料

[^mcp-intro]: Model Context Protocol (n.d.). *Introduction*. Retrieved 2026-12-18, from https://modelcontextprotocol.io/docs/getting-started/intro

[^official-fs-docker]: Model Context Protocol (n.d.). *servers/src/filesystem/Dockerfile* [Source code]. Retrieved 2026-12-18, from https://github.com/modelcontextprotocol/servers/blob/main/src/filesystem/Dockerfile

[^official-fs-servers]: Model Context Protocol (n.d.). *modelcontextprotocol/servers* [Source code]. Retrieved 2026-12-18, from https://github.com/modelcontextprotocol/servers

[^microsandbox]: superradcompany. (n.d.). *microsandbox: local-first microVM runtime* [Source code]. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox

[^microsandbox-mcp]: superradcompany. (n.d.). *microsandbox-mcp: MCP server for microsandbox* [Source code]. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox-mcp

[^microsandbox-verify]: superradcompany. (n.d.). *microsandbox* [Repository metadata]. Retrieved 2026-12-18, from https://api.github.com/repos/superradcompany/microsandbox

[^boxlite]: boxlite-ai. (n.d.). *boxlite: The micro-VM for AI agents* [Source code]. Retrieved 2026-12-18, from https://github.com/boxlite-ai/boxlite

[^boxlite-mcp]: boxlite-ai. (n.d.). *boxlite-mcp* [Source code]. Retrieved 2026-12-18, from https://github.com/boxlite-ai/boxlite-mcp

[^boxlite-verify]: boxlite-ai. (n.d.). *boxlite* [Repository metadata]. Retrieved 2026-12-18, from https://github.com/boxlite-ai/boxlite

[^docker-gateway]: Docker. (n.d.). *mcp-gateway: docker mcp CLI plugin / MCP Gateway* [Source code]. Retrieved 2026-12-18, from https://github.com/docker/mcp-gateway

[^docker-gateway-security]: Docker. (n.d.). *mcp-gateway/docs/security.md* [Source code]. Retrieved 2026-12-18, from https://github.com/docker/mcp-gateway/blob/main/docs/security.md

[^docker-gateway-verify]: Docker. (n.d.). *mcp-gateway* [Repository metadata]. Retrieved 2026-12-18, from https://github.com/docker/mcp-gateway

[^agent-infra-sandbox]: agent-infra. (n.d.). *sandbox: All-in-One Sandbox for AI Agents* [Source code]. Retrieved 2026-12-18, from https://github.com/agent-infra/sandbox

[^agent-infra-verify]: agent-infra. (n.d.). *sandbox* [Repository metadata]. Retrieved 2026-12-18, from https://github.com/agent-infra/sandbox

[^code-sandbox-mcp]: Automata Labs. (n.d.). *code-sandbox-mcp* [Source code]. Retrieved 2026-12-18, from https://github.com/Automata-Labs-team/code-sandbox-mcp

[^pottekkat-sandbox-mcp]: pottekkat. (n.d.). *sandbox-mcp* [Source code]. Retrieved 2026-12-18, from https://github.com/pottekkat/sandbox-mcp
