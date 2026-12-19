# 開源 LLM Agent Sandbox 完整平台調查：以 OpenCode、Crush 等 Coding Agent Harness 為中心

## 摘要

本報告調查可自我託管、以自由暨開源軟體（FOSS）授權釋出、且屬於「完整平台／工具」而非僅是函式庫的 LLM Agent Sandbox 方案，目標是隔離與執行 OpenCode、Crush、Claude Code、Codex CLI、Gemini CLI 等 coding agent harness。調查發現，市場上真正「附帶控制平面、執行時期、CLI 或編排器」的開源方案約可分為三類：通用沙箱基礎設施平台（OpenSandbox、CubeSandbox、E2B、microsandbox、Kubernetes Agent Sandbox、pullrun、Rivet Agents）、直接包裝 agent harness 的 CLI 沙箱工具（agents-sandbox、coi、agentbox、cloudroom、cplt、oh-my-agentic-coder、omk），以及作業系統層級的沙箱執行期（Anthropic sandbox-runtime、nono）。各方案支援 harness 的整合方式可歸納為五種模式：在沙箱內直接執行原版 CLI、以 hook／plugin 改導工具呼叫、MCP server 介面、launcher／wrapper CLI，以及 OS 層級包裝任意行程；其中前兩類多數不需修改 harness 原始碼，但 hook／plugin 與 MCP 模式須在 harness 端註冊設定。多數平台已對 OpenCode 有官方或範例等級整合，但對 Crush 幾乎沒有官方整合，僅見少數低星數的社群工具。此外 Daytona 與 container-use 已於 2026 年封存，不宜作為新專案基礎。

---

## 問題定義

「LLM agent sandbox」在本報告中指：在受隔離的執行環境（容器、microVM、系統容器或 OS 層級限制）中，執行一個完整的 coding agent harness（包含其模型呼叫迴圈、工具呼叫、終端機 bash 執行與檔案操作），而非只是提供程式庫讓開發者自行組裝。所謂「完整平台」需具備下列至少一項：可獨立部署的伺服器／守護程序、編排器或控制器、CLI 工具與其配套執行時期，或可管理的生命週期 API，且能以內建方式啟動至少一種 agent harness。

### 為什麼 harness 本身需要外部沙箱

OpenCode（`anomalyco/opencode`，MIT 授權，約 23.4 萬星）與 Crush（`charmbracelet/crush`，FSL-1.1-MIT 授權）本身並未提供 OS 層級沙箱。OpenCode 官方文件以「Permissions」與「Policies」兩套規則式存取控制來限制工具呼叫，包含 allow／deny／ask 與 shell 指令掃描，但這些機制屬於程式層級存取控制，並非檔案系統與網路的作業系統隔離；官方亦提供 `ghcr.io/anomalyco/opencode` 容器映像，但只是部署方式，不構成整合沙箱功能[^opencode-docs][^opencode-repo]。Crush 則提供 `permissions allow/deny/safe/block/unblock` 與 `PreToolUse`／`PostToolUse` 等 hook 事件，可攔截危險指令或改寫輸入，但官方文件明言「Crush doesn't sandbox or review plugins」，`crushrc` 與 plugins 皆為受信任程式碼；Crush 的權限模型同樣不是 OS 沙箱，真正的隔離邊界須由外部容器或 VM 提供[^crush-security][^crush-hooks]。

```mermaid
flowchart LR
  subgraph Host["主機（使用者權限）"]
    H["Agent Harness（OpenCode／Crush／Claude Code…）"]
  end
  subgraph Sandbox["隔離邊界"]
    S["Sandbox 執行時期"]
    W["Workspace（受限掛載）"]
    N["網路代理／白名單"]
  end
  H -- "LLM API 呼叫（可經倫理／代理層）" --> M["模型提供者"]
  H -- "bash／檔案工具呼叫" --> S
  S --> W
  S --> N
```

---

## 一、通用沙箱基礎設施平台

### 1. OpenSandbox（Alibaba／AAIF 治理）

- 儲存庫：`opensandbox-group/OpenSandbox`（原 `alibaba/OpenSandbox`），Apache-2.0，約 18.5k 星、1.9k fork、6,783 次提交，最新版本 v1.3.1（2026-12-14）[^opensandbox-repo][^opensandbox-release]。
- 類型：完整平台。包含 FastAPI 控制平面（`server/`）、`execd` 執行守護程序、`egress` 網路策略 sidecar、`ingress` 閘道、Kubernetes operator 與 Helm chart、`osb` CLI、五種語言 SDK（Python、Java/Kotlin、TypeScript、C#、Go）、MCP server 與可選 Developer Console[^opensandbox-repo]。
- 隔離技術：多層級，包含標準 Docker 容器、Kata Containers、機密運算 PeerPods，以及基於 Firecracker 與 OverlayBD 的 Fast Sandbox（P50 建立時間約 65.3 毫秒、每節點最多 800 個同時存活的 MicroVM）[^opensandbox-repo]。
- Agent 整合：官方文件有 OpenCode 範例（`docs/examples/opencode.md`）、Claude Code、Codex CLI、Gemini CLI 專用範例，MCP server 可供 Claude Code 與 Cursor 等 MCP 用戶端呼叫；另列出 LangGraph、DeerFlow、Google ADK、GitHub Copilot CLI、Qwen Code、Kimi CLI 等。Crush 未被列入官方範例，但原則上可透過通用執行 API 在其容器內啟動[^opensandbox-repo][^opensandbox-examples]。
- 其他功能：暖池（warm client pools）、快照、閒置自動暫停與存取喚醒、入站閘道與每沙箱出向策略、Credential Vault（TLS 憑證注入，不向沙箱暴露真實金鑰）[^opensandbox-repo]。

### 2. CubeSandbox（TencentCloud）

- 儲存庫：`TencentCloud/CubeSandbox`，Apache-2.0，約 13,679 星、1,271 fork、1,582 次提交，最新版本 v0.9.0（2026-12-11），專案建立於 2026-04-10[^cubesandbox-repo][^cubesandbox-release]。
- 類型：完整平台／自託管服務，包含 CubeAPI 閘道、CubeMaster 編排器、Cubelet 節點代理、CubeProxy、CubeShim（containerd shim）、Cubestor 儲存引擎、WebUI 與 CLI[^cubesandbox-repo]。
- 隔離技術：以 RustVMM／Cloud Hypervisor 搭配 KVM 建立硬體隔離 MicroVM，每個沙箱有自己的核心；並以 eBPF 虛擬交換器（CubeVS）做核心層網路隔離、OpenResty L7 出向代理與 CoW 快照引擎。標榜冷啟動平均低於 60 毫秒、每沙箱記憶體開銷低於 5MB[^cubesandbox-repo]。
- Agent 整合：與 E2B SDK 相容，只需切換環境變數即可替換；官方整合文件包含 Claude Code（以 PreToolUse hook 將 Bash 重導至 MicroVM）、OpenCode（以 `tool.execute.before` plugin hook 重導 bash）、Pi Agent、LangChain、LangGraph、OpenAI Agents SDK、Google ADK。Crush 與 Gemini CLI 無官方整合文件[^cubesandbox-repo][^cubesandbox-integrations]。
- 注意：LICENSE 檔帶有 Tencent 前言並列出第三方元件授權（如 kata-containers／cloud-hypervisor 為 Apache-2.0、cilium／bpf 為 BSD-2-Clause），故 GitHub API 分類為 "Other"，實質為 Apache-2.0 相容授權[^cubesandbox-repo]。

### 3. E2B

- 儲存庫：`e2b-dev/E2B`（Apache-2.0，約 15.3k 星、5,338 次提交）與其後端 `e2b-dev/runtime`（Apache-2.0，約 2.0k 星、8,655 次提交）[^e2b-repo][^e2b-runtime]。
- 類型：完整平台，包含雲端服務、自我託管的 `embed/` 部署（單一 Docker Compose、需 Linux KVM）、控制平面 API、編排器、edge router 與模板建構器；提供 JavaScript／TypeScript 與 Python SDK[^e2b-repo][^e2b-runtime]。
- 隔離技術：每個沙箱一個 Firecracker microVM，具有獨立 cgroup、network namespace 與每沙箱 nftables 出向防火牆，支援記憶體與磁碟快照、暫停／恢復、從執行中沙箱 fork[^e2b-runtime]。
- Agent 整合：官方整合頁列出 OpenCode、Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、OpenHands、Pi、Amp、Kimi Code CLI 等 coding agent，以及大量 agent 框架與評測工具；Crush 未出現在官方整合頁[^e2b-integrations]。
- 成熟度：生產級，宣稱累計啟動超過 30 億個沙箱，並提供 Cloud、BYOC 與 Embed 三種部署模式[^e2b-repo][^e2b-integrations]。

### 4. microsandbox（Superrad Company）

- 儲存庫：`superradcompany/microsandbox`，Apache-2.0，約 9.5k 星、577 fork、1,759 次提交，最新穩定版 v0.8.7（另有 v0.9.0-rc.2）[^microsandbox-repo]。
- 類型：完整本地優先平台，含 `msb` CLI、五種語言 SDK（TypeScript、Rust、Python、Go、Ruby）與 MCP server；可獨立當工具使用，也可嵌入程式碼[^microsandbox-repo]。
- 隔離技術：以 libkrun 實作硬體隔離 microVM，Linux 使用 KVM、macOS 使用 Hypervisor.framework、Windows 使用 WHP；支援 OCI 映像、fork 與快照、detached 長時執行、主機端密鑰注入（密鑰不進入 VM）[^microsandbox-repo]。
- Agent 整合：官方 how-to 有 OpenCode 指南；Agent Skills 支援 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot；README 未提及 Crush[^microsandbox-repo]。
- 成熟度：README 明示仍為 beta 軟體（v0.x、1,759 次提交），但已有相容性政策與版本發布節奏[^microsandbox-repo]。

### 5. Kubernetes Agent Sandbox（Kubernetes SIG）

- 儲存庫：`kubernetes-sigs/agent-sandbox`，Apache-2.0，約 5.0k 星、686 fork、1,565 次提交，最新版本 v1.0.15[^k8s-sandbox-repo]。
- 類型：Kubernetes 原生平台（Sandbox／SandboxTemplate／SandboxClaim／SandboxWarmPool 等 CRD 與控制器），附 Go SDK、Python SDK、TypeScript SDK、Sandbox Router HTTP 反向代理、Helm chart 與 OLM operator[^k8s-sandbox-repo]。
- 隔離技術：本身為「沙箱編排器」，透過 Kubernetes `RuntimeClass` 將底層隔離委由 gVisor 或 Kata Containers 等沙箱執行時期負責[^k8s-sandbox-repo]。
- Agent 整合：專為 AI agent runtime 與 RL 工作負載設計，具備暖池（claims 約 90 毫秒）、穩定網路識別與持久儲存；未針對特定 harness 提供專用整合文件[^k8s-sandbox-repo]。
- 適用情境：已有 Kubernetes 叢集且想要以 CRD 方式管理沙箱者。

### 6. pullrun

- 儲存庫：`pullrun/pullrun`，Apache-2.0，約 139 星、613 次提交、版本 0.11.5[^pullrun-repo]。
- 類型：完整平台（CLI `pullrun` 約 14MB 與守護程序 `pullrun-runtime` 約 6MB），附原生 MCP server（15 個工具，支援 stdio 與 SSE）、Docker Compose 相容工作流程與 Kubernetes CRI shim（beta）[^pullrun-repo]。
- 隔離技術：後端包含 Linux 容器（runc，約 400 毫秒啟動）、Firecracker microVM（冷啟動約 500 毫秒、暖池約 200 毫秒）、Apple Virtualization（約 160 毫秒）與 macOS 專屬沙箱群組[^pullrun-repo]。
- Agent 整合：README 明確列出 OpenCode、Claude Code、Cursor 可透過 `pullrun mcp` 的原生 MCP server 接入；Crush 與 Codex 未被提及[^pullrun-repo]。
- 成熟度：前 1.0、單一作者主導，README 明列控制平面為 stub（僅單節點）、部分情境未強制 rootless egress、Python SDK 有 UDS 問題等限制[^pullrun-repo]。

### 7. Rivet Agents（含 Sandbox Agent）

- 儲存庫：`rivet-dev/agents`，Apache-2.0，約 1.7k 星、537 次提交、版本約 0.5.x[^rivet-repo]。
- 類型：兼具平台與程式庫。提供 Sandbox Agent（可跑在 E2B、Daytona、Modal、Cloudflare Containers、Docker 內部的輕量 Rust 二進位）、HTTP server 或 TypeScript SDK 模式，以及 agentOS（以 WebAssembly＋V8 isolates 實作的 in-process VM，冷啟動約 6 毫秒、每實例約 22MB）[^rivet-repo]。
- Agent 整合：明確列出 Claude Code、Codex、OpenCode、Cursor、Amp、Pi；Crush 未出現在任何文件或 README 中[^rivet-repo]。
- 成熟度：活躍開發但屬早期至中期（v0.x），OpenCode SDK 與 TUI 支援標記為 experimental[^rivet-repo]。

---

## 二、直接包裝 Agent Harness 的 CLI 沙箱工具

這類工具通常最接近「完整 harness 沙箱」的需求：使用者以 `tool --agent opencode` 或 `tool run -- crush` 的方式啟動，工具負責建立隔離環境並在其中執行 harness。

### 1. inoio/agents-sandbox

- `inoio/agents-sandbox`，GPL-3.0，約 100 星、5,630 次提交，建立於 2026-08-21[^inoio-sandbox]。
- 隔離技術：以 microsandbox 建立每專案／每 agent 一個 microVM（獨立核心，Linux KVM 或 Apple Silicon 虛擬化），支援主機端密鑰注入（`env.secret`）、可組合網路出向設定檔（public／private／host／none）與每專案持久 `/home/dev` 磁碟區，`/workspace` 以讀寫掛載主機專案[^inoio-sandbox]。
- Agent 整合：預設且測試過的 OpenCode 2（`opencode2`）、Claude Code、Codex、pi；Hermes、Oh My Pi、Kimi Code CLI、Qwen Code、Goose 等為 experimental；OpenCode v1 已棄用；Crush 不在支援清單中[^inoio-sandbox]。
- 特色：可自我供應 microsandbox runtime、不需系統級安裝、`.agents-sandbox/` 設定變更需逐 checkout 核准[^inoio-sandbox]。

### 2. coipond/coi（Code on Incus）

- `coipond/coi`，MIT，約 822 星[^coi-repo]。
- 隔離技術：以 Incus（LXD 分支）建立系統容器，每個 agent 取得完整作業系統（root、systemd、原生 Docker、套件管理員），共享主機核心但非同一般應用容器；支援 nftables 出向控制五種模式（open、learn、restricted、allowlist、none）、DNS pinning、每主機連接埠範圍、可選主動防禦（偵測反向 shell、C2、外洩與 DNS tunneling）[^coi-repo]。
- Agent 整合：Claude Code（預設）、Codex CLI（建置時選用）、OpenCode v1（建置時選用）、OpenCode v2（內建）、pi、Oh My Pi、goose；Crush 未被列為支援 agent，但因其提供完整 OS，可以自訂 profile 的建置腳本手動安裝 Crush[^coi-repo]。

### 3. madarco/agentbox

- `madarco/agentbox`，MIT，約 604 星、2,358 次提交、npm 套件 `@madarco/agentbox`[^agentbox-repo]。
- 隔離技術：可選擇多種 provider，包括本機 Docker 容器（含 FUSE overlay）、macOS Apple Virtualization.framework 的 Linux／macOS／Omarchy 客體 VM（預覽）、遠端 Docker over SSH、Hetzner／DigitalOcean VPS、Vercel Firecracker microVM、E2B 與 Daytona 託管沙箱[^agentbox-repo]。
- Agent 整合：內建 `agentbox claude`、`agentbox codex`、`agentbox opencode`、`agentbox pi`；可透過 npm 套件擴充自訂 agent；Crush 未被提及[^agentbox-repo]。
- 特色：憑證不進入沙箱，git 推送由主機 relay 處理；具備 menu bar app、hub web UI 與 HTTP API[^agentbox-repo]。

### 4. davidondrej/cloudroom

- `davidondrej/cloudroom`，Apache-2.0，約 2.8k 星、265 次提交[^cloudroom-repo]。
- 類型：完整平台，包含桌面應用（macOS 13+、Linux x64、Windows 11）、Rust 核心服務（可自我託管於 Ubuntu 24.04，無需資料庫）、HTTP API 與雲端服務[^cloudroom-repo]。
- 隔離技術：雲端 microVM 沙箱、每個沙箱以獨立 Linux 使用者執行且無管理員權限、每 agent 一個 Git 分支、cgroup 資源限制、靜態加密儲存（AES-256-GCM，登入資訊在沙箱休眠前抹除）、出向濫用過濾；支援 session「teleport」在 Mac 與雲端之間搬移[^cloudroom-repo]。
- Agent 整合：Claude Code、Codex、Pi、OpenCode（透過 ACP，支援 OpenCode 1 與 2）、fx、Hermes、OpenClaw、Devin、Droid、Kimi Code、Antigravity、Agent Zero、Cursor（preview）、omp；Crush 不支援[^cloudroom-repo]。

### 5. navikt/cplt

- `navikt/cplt`（挪威 NAV 開發），MIT，約 158 星、988 次提交，建立於 2026-04-09，最新發布 2026-12-16[^cplt-repo]。
- 類型：單一 Rust 二進位 CLI（非程式庫；README 自述對比 Anthropic srt 為「Binary only vs Embeddable library」）[^cplt-repo]。
- 隔離技術：macOS 使用 Apple Seatbelt（`sandbox-exec`）；Linux 使用 Landlock LSM＋seccomp-BPF＋可選 bubblewrap namespace 隔離（核心 5.13+，完整網路過濾需 6.7+）；Windows 僅能透過 WSL2；不需要 Docker 或 VM[^cplt-repo]。
- 功能：每 repo 的 `.cplt.toml` 策略隨版本控制提交、預設拒絕憑證與敏感檔案、以指令層級攔截 git／gh（阻擋推送預設分支、強制推送、合併與 release）、出向網路過濾與稽核日誌[^cplt-repo]。
- Agent 整合：GitHub Copilot CLI、OpenCode、Antigravity CLI（Gemini CLI 系）、Pi、Claude Code、goose、DeepSeek Harness 與 plain shell；Crush 與 Codex 非支援 agent[^cplt-repo]。

### 6. TNG/oh-my-agentic-coder（omac）

- `TNG/oh-my-agentic-coder`，Apache-2.0，約 64 星、1,173 次提交，最新版本 v0.16.0（2026-12-11）[^omac-repo]。
- 類型：Go CLI 工具，以 OS 原生沙箱執行 harness；不提供 LLM 或 agent 本身，負責沙箱、橋接與稽核[^omac-repo]。
- 隔離技術：macOS 使用 Seatbelt；Linux 使用 bubblewrap＋Landlock，網路以 seccomp 過濾封鎖 UDP／ICMP，出向 TCP 經代理且未知主機會跳出核准提示；密鑰存於 OS keychain，只注入主機端 skill helper 程式而不進入沙箱[^omac-repo]。
- Agent 整合：OpenCode v1（stable）、Claude Code（stable）、Copilot（stable）；OpenCode v2、Codex（macOS 不支援）、Pi、CodeWhale 為 experimental；WSL2（Ubuntu 24.04）支援 Windows；Crush 未被提及[^omac-repo]。

### 7. dmae97/omk（Open Multi-Agent Kit）

- `dmae97/omk`，MIT，約 157 星、19,595 次提交、最新版本 v3.1.4，npm 套件 `open-multi-agent-kit`[^omk-repo]。
- 類型：fail-closed CLI harness（自述為 Pi 的 provider-neutral hard fork），並非單純沙箱外殼，而是內建沙箱的完整 agent harness[^omk-repo]。
- 隔離技術：內建 bash 工具透過 Linux `bwrap` 或 macOS `sandbox-exec` 執行，封鎖網路並限制寫入至 workspace／tmp；後端無法啟動時採 fail-closed；另有 git worktree 隔離、以 SHA-256 鎖定測試檔案防篡改、完成閘門重新驗證[^omk-repo]。
- Agent 整合：provider-neutral，可透過 `/model` 切換提供者與模型；未明確列出 OpenCode、Crush、Codex 的整合設定[^omk-repo]。

### 8. AIDotNet/Octopus

- `AIDotNet/Octopus`，MIT，約 243 星[^octopus-repo]。
- 類型：開放原始碼 Agentic Development Environment（ADE）桌面應用，.NET 11＋Avalonia＋NativeAOT，具 ACP 視覺化 GUI、原生終端與行動遠端控制[^octopus-repo]。
- Agent 整合：內建 62 種 coding agent，包含 OpenCode（Native ACP＋Terminal 類別）與 Crush（Terminal CLI 類別），是本次調查中唯一在同一清單明確列入 Crush 與 OpenCode 的成熟 UI 工具[^octopus-repo]。
- 隔離技術：以 Git worktree 提供平行分支工作區，插件在 Jaunt JavaScript 引擎中受權限控管；但 README 未描述 OS 層級或 microVM 沙箱，其「sandbox」主要指 worktree 與插件隔離，嚴格程度低於前述平台[^octopus-repo]。

### 9. themanyone/sbx（Crush 專用）

- `themanyone/sbx`，Public Domain，僅 2 星[^sbx-repo]。
- 類型：Fedora 專用的 shell 腳本工具，以 bubblewrap 掛載 namespace 沙箱化 agent，README 明確以 Crush 為例[^sbx-repo]。
- 隔離技術：只將專案目錄以 `--bind` 可寫掛載，其餘 `$HOME`、`/tmp`、`/var/tmp`、`/var/cache`、`/var/log`、`/run` 皆為 tmpfs 並於結束後丟棄；`/usr`、`/etc`、`/opt` 唯讀；不掛載 `/run/user/$UID`，使 ssh-agent、gpg-agent、D-Bus、X11／Wayland 無法觸及；使用 `--new-session` 防止終端機按鍵注入；無 daemon、不需 Docker socket，啟動約 200 毫秒[^sbx-repo]。
- Crush 整合：`--agent` 旗標會唯讀掛載 `~/.config/crush/crush.json` 與 `~/.config/crush/skills/`，並將 `~/.local/share/crush/` 複製為可寫 tmpfs／暫存目錄，結束後刪除，避免修改主機資料；無 `--agent` 時 Crush 完全看不到憑證與 skills[^sbx-repo]。
- 注意：星數極低、Fedora 專屬（依賴 usrmerge 與 systemd-resolved 非 stub resolver），僅適合個人實驗或作為自製沙箱的參考實作。

### 10. 其他 Crush 相關低星專案與已封存方案

- `boaworm/coding-agent-container`（MIT，0 星）：以 Apple `container` 在 macOS 上為 Claude Code、Codex CLI 與 Crush 各自啟動輕量 Linux VM；README 列為支援 Crush，但屬極早期個人專案[^boaworm-repo]。
- `dictybase-docker/crusher`（0 星）：建立 Crush 沙箱容器的 CLI 工具，文件極少[^dictybase-repo]。
- `dagger/container-use`：Apache-2.0，約 4.1k 星，原以 Dagger 提供每 agent 一容器與 git 分支，但已於 2026-12-17 由作者封存，README 表示專案不再維護；不建議新專案採用[^container-use-repo]。
- `daytonaio/daytona`：AGPL-3.0，約 71.1k 星，2026-10-03 封存，核心開發已移至私有程式碼庫，最後發布 v0.190.0（2026-06-23）；不建議新專案採用[^daytona-repo]。

### 11. nolabs-ai/nono

- `nolabs-ai/nono`，Apache-2.0，約 5.5k 星、2,010 次提交，最新版本 v0.84.0（2026-12-16）；由 Sigstore 團隊開發，標榜「agent runtime security — zero trust, zero setup, zero latency agent sandboxing」[^nono-repo]。
- 類型：同時提供完整 CLI 工具（`nono` 二進位）與程式庫（`crates/nono/` 的 `CapabilitySet` 沙箱原語），另有 `nono-proxy`（網路過濾與憑證注入）、`nono-host`（主機端監督程式）與 C FFI 綁定；是本次調查中少數兼具「OS 層級沙箱執行期」與「完整 agent runtime 安全工具鏈」的方案[^nono-repo]。
- 隔離技術：Linux 使用 Landlock LSM（核心 5.13+，不可撤銷的檔案系統 allow-list，無需 root）、macOS 使用 Seatbelt（`sandbox_init`）、Windows 透過 WSL2 內的 Landlock；沙箱一經套用不可放寬、子程序自動繼承、執行期核心層零額外開銷[^nono-repo]。
- 功能：以每個工具為單位建立短命沙箱（與 agent 及其他工具彼此隔離），明確控管檔案、網路、環境變數與憑證權限；透過代理注入憑證與 phantom token，使真實 API key 不進入 agent 沙箱；支援網域過濾與 HTTP 方法／路徑層級 API 規則、Sigstore 驗證 skills／hooks／指示檔來源、密碼學稽核記錄、檔案變更檢視與快照回滾[^nono-repo]。
- Agent 整合：README 明確列出 Claude Code、Codex、Copilot、OpenCode、Goose、OpenClaw、Hermes、Pi，以及 ADK、Mastra、Pydantic AI、LangChain 等框架；並於 `registry.nono.sh` 提供 agent profile（打包檔案範圍、網路白名單、hooks、skills）。Crush 未被提及[^nono-repo]。
- 成熟度：前 1.0 但屬成熟且活躍（v0.84.0、OpenSSF Best Practices badge、GOVERNANCE.md 與 NEP 流程）；README 表示 API 在 1.0 前將趨於穩定[^nono-repo]。

### 12. Anthropic Sandbox Runtime（srt）與 OpenCode 插件

- `anthropics/sandbox-runtime`，Apache-2.0，約 7.6k 星、704 fork，最新版本 v0.0.84（2026-12-18）[^srt-repo]。
- 類型：CLI 工具與可嵌入 TypeScript 程式庫（npm `@anthropic-ai/sandbox-runtime`），是本次調查中少數同時提供程式庫與 OS 層級沙箱執行期的方案；README 表示為 Claude Code 開發的研究預覽，但可用於沙箱化 agent、本機 MCP server、bash 指令與任意程序[^srt-repo]。
- 隔離技術：macOS 使用 `sandbox-exec` 與動態 Seatbelt profile；Linux 使用 bubblewrap（移除網路 namespace，流量經 Unix domain socket 上的 HTTP／SOCKS5 代理）；Windows 以專用本機帳號 `srt-sandbox` 加上 Windows Filtering Platform egress fence 與 write-restricted token 執行；Linux 另有 BPF seccomp 濾鏡防止建立新 user namespace 以逃避 bubblewrap 掛載[^srt-repo]。
- 雙重隔離模型：檔案系統讀取採 deny-then-allow、寫入採 allow-only；網路採 allow-only（預設全拒，須明確允許網域），流量經主機上的 HTTP/HTTPS／SOCKS5 代理並可做 MITM TLS 終止與請求檢查[^srt-repo]。
- OpenCode 套用案例：`isanchez31/opencode-sandbox-plugin`（MIT，約 75 星，npm 套件 `opencode-sandbox`）以 plugin 形式包裝 OpenCode 的 shell／bash 工具，底層即使用 `@anthropic-ai/sandbox-runtime`，在 macOS／Linux 提供檔案寫入僅限專案與 `/tmp`、封鎖 `~/.ssh`、`~/.aws` 等敏感讀取、網域白名單，且設定檔置於專案目錄外以防 prompt injection 削弱沙箱[^opencode-sandbox-plugin][^srt-repo]。

---

## 三、整合方式與導入成本

各方案「支援」一個 harness 的技術路徑，以及是否需要在 harness 端加裝 adapter／plugin，是評估導入成本的關鍵。綜合調查結果，可歸納為五種整合模式：

| 整合模式 | 運作方式 | 是否修改 harness 或加裝 adapter | 平台端需求 | 代表方案 |
|---|---|---|---|---|
| 在沙箱內直接執行原版 CLI | 把官方 harness 安裝進容器映像或 microVM 模板，由平台 exec API 啟動行程 | 否；不改原始碼、不需 plugin | 需要映像／template／profile、workspace 掛載、網路與憑證設定 | OpenSandbox（以 Python SDK 建立容器後 `npm install -g opencode-ai@latest` 再 `opencode run`）、microsandbox（`msb run` 或 `msb install` 包成可重複使用的 `opencode-project` 指令）、E2B、agents-sandbox、coi、agentbox、cloudroom、sbx |
| Hook／Plugin 改導工具呼叫 | harness 留在主機處理模型呼叫，於 hook 攔截 bash 等工具呼叫並送往沙箱執行 | 是；需在 harness 設定 hook 或 plugin | 需提供沙箱連線與 hook 設定 | CubeSandbox（OpenCode 用 `tool.execute.before` plugin hook、Claude Code 用 `PreToolUse` hook 將 bash 導向 MicroVM）、`opencode-sandbox-plugin`（以 plugin 包裝 OpenCode 的 shell 工具並呼叫 `srt`） |
| MCP Server 介面 | 平台把沙箱建立、執行與檔案操作公開為 MCP 工具，由 MCP 相容 harness 呼叫 | 是；需在 harness 註冊 MCP server | 需啟動並提供平台 MCP server | pullrun（`pullrun mcp`，stdio／SSE 供 OpenCode、Claude Code、Cursor 使用）、OpenSandbox MCP、microsandbox MCP、container-use（已封存） |
| Launcher／Wrapper CLI | 以工具的專用指令啟動 harness（如 `agentbox opencode`、`coi shell`、`cplt --agent opencode`、`sbx run -- crush`） | 否；改由工具啟動 harness | 需要每種 harness 的 profile、映像或設定 | agents-sandbox、coi、agentbox、cloudroom、cplt、oh-my-agentic-coder、sbx、nono |
| OS 層級包裝任意行程 | 把 agent 或其子程序包進 Landlock／Seatbelt／bubblewrap 限制 | 否；不改 harness | 需撰寫 policy 或 profile | Anthropic sandbox-runtime（`srt` CLI 或 TS 程式庫）、nono、cplt、omac 底層 |

「無痛導入」需分三點理解：

1. **不改 harness 程式碼不等於零設定**：OpenSandbox 與 microsandbox 的官方 OpenCode 指南皆為示範性質，實務上仍需自備映像、處理憑證與設定持久化（例如 microsandbox 以具名 volume 保存 `~/.config/opencode`、`~/.local/share/opencode`、`~/.local/state/opencode`），並設定網路 allowlist 與 session 狀態[^opensandbox-opencode-example][^microsandbox-opencode-guide]。
2. **「官方支援」存在等級差異**：部分方案是內建或預設（例如 agents-sandbox 以 OpenCode 2 為預設、coi 內建 OpenCode v2、cloudroom 透過 ACP 支援、nono 提供 registry profile、microsandbox 可用 `msb install` 產生常駐指令），部分僅為文件範例（OpenSandbox、E2B），需使用者自行組裝[^inoio-sandbox][^coi-repo][^cloudroom-repo][^nono-repo][^microsandbox-opencode-guide][^opensandbox-opencode-example]。
3. **Hook／Plugin 與 MCP 模式必須改動 harness 設定**：例如 CubeSandbox 的 OpenCode 整合需安裝其 plugin 並以 `tool.execute.before` 攔截工具呼叫，`opencode-sandbox-plugin` 也需在 `opencode.json` 的 plugins 清單中啟用；相對地，純 CLI 包裝或 OS 層級包裝不需 harness 端 adapter，但隔離強度與設定完整度取決於平台端 profile[^cubesandbox-integrations][^opencode-sandbox-plugin]。

```mermaid
flowchart LR
  subgraph Mode1["沙箱內直接執行原版 CLI"]
    M1["平台建立容器／microVM<br/>安裝官方 harness 並 exec"] --> H1["Harness（未修改）"]
  end
  subgraph Mode2["Hook／Plugin 改導"]
    H2["Harness（主機）<br/>bash 工具呼叫"] --> P2["Plugin／Hook"] --> S2["沙箱"]
  end
  subgraph Mode3["MCP Server"]
    H3["Harness（支援 MCP）"] --> M3["平台 MCP Server"] --> S3["沙箱"]
  end
  subgraph Mode4["Launcher／OS 包裝"]
    L4["Wrapper CLI／OS sandbox"] --> H4["Harness（未修改）"]
  end
```

至此，Crush 仍幾乎沒有 first-class 支援：可走「在沙箱映像中安裝 Crush 後直接執行」或 wrapper 通用包裝（例如 `sbx --agent` 會唯讀掛載 Crush 設定並以暫存目錄保存資料），尚無類似 OpenCode 的專用 plugin／profile 生態[^sbx-repo]。

---

## 四、平台比較

| 方案 | 星數 | 授權 | 類型 | 隔離技術 | OpenCode 支援 | Crush 支援 | 成熟度 |
|---|---:|---|---|---|---|---|---|
| OpenSandbox | 18.5k | Apache-2.0 | 完整平台 | Docker／Kata／Firecracker | 官方範例 | 無專用整合 | 高（v1.3.1） |
| CubeSandbox | 13.7k | Apache-2.0 | 完整平台 | RustVMM＋KVM MicroVM | 官方 plugin 整合 | 無 | 高（v0.9.0） |
| E2B | 15.3k | Apache-2.0 | 完整平台 | Firecracker microVM | 官方整合頁 | 無 | 生產級 |
| microsandbox | 9.5k | Apache-2.0 | 完整平台＋SDK | libkrun microVM | 官方指南 | 無 | Beta（v0.8.7） |
| K8s Agent Sandbox | 5.0k | Apache-2.0 | K8s operator | gVisor／Kata（委派） | 無專用 | 無 | 高（v1.0.15） |
| pullrun | 139 | Apache-2.0 | 完整平台 | Firecracker／容器／Apple VM | MCP 整合 | 無 | 前 1.0（v0.11.5） |
| Rivet Agents | 1.7k | Apache-2.0 | 平台＋SDK | WASM/V8＋外部沙箱 | 列為支援（experimental） | 無 | 早期（v0.x） |
| agents-sandbox | 100 | GPL-3.0 | CLI／平台 | microVM（microsandbox） | 預設（v2） | 無 | 活躍 |
| coi | 822 | MIT | CLI／平台 | Incus 系統容器 | v1／v2 支援 | 無（可自訂） | 活躍 |
| agentbox | 604 | MIT | CLI＋GUI | Docker／VZ／雲端多種 | 內建 | 無 | 活躍（v0.x） |
| cloudroom | 2.8k | Apache-2.0 | 完整平台＋App | microVM／獨立使用者／cgroup | ACP 支援 | 無 | 活躍 |
| cplt | 158 | MIT | CLI | Landlock／seccomp／Seatbelt | 支援 | 無 | 活躍 |
| oh-my-agentic-coder | 64 | Apache-2.0 | CLI | Seatbelt／bwrap／Landlock | v1 穩定 | 無 | 活躍（v0.16） |
| omk | 157 | MIT | 完整 harness | bwrap／sandbox-exec | 未明示 | 未明示 | 活躍（v3.1.4） |
| Octopus | 243 | MIT | 桌面 ADE | worktree／插件沙箱 | 支援 | 列入清單 | 活躍 |
| sbx | 2 | Public Domain | 腳本工具 | bubblewrap | 無 | 專用 | 實驗性 |
| sandbox-runtime（srt） | 7.6k | Apache-2.0 | CLI＋程式庫 | bwrap／Seatbelt／WFP | 透過 plugin | 無 | 研究預覽 |
| nono | 5.5k | Apache-2.0 | CLI＋程式庫 | Landlock／Seatbelt | 列出支援 | 無 | 前 1.0（v0.84.0） |
| container-use | 4.1k | Apache-2.0 | 平台 | Dagger 容器 | 無 | 無 | 已封存（2026-12-17） |
| Daytona | 71.1k | AGPL-3.0 | 完整平台 | OCI 容器／VM | 曾支援 | 無 | 已封存（2026-10-03） |

```mermaid
flowchart TD
  A["需求：完整平台隔離 OpenCode／Crush"] --> B{"是否已有 Kubernetes？"}
  B -- "是" --> C["Kubernetes Agent Sandbox<br/>（委派 gVisor／Kata）"]
  B -- "否" --> D{"偏好本地 microVM 或自託管伺服器？"}
  D -- "本地 microVM" --> E["microsandbox 或其上層 agents-sandbox"]
  D -- "單機自託管平台" --> F["OpenSandbox／CubeSandbox／E2B Embed"]
  D -- "桌面或輕量 CLI" --> G["agentbox／coi／cplt／oh-my-agentic-coder"]
  A --> H{"主要 harness 為 Crush？"}
  H -- "是" --> I["皆無官方整合：自建 bwrap／容器包裝<br/>或參考 themanyone/sbx"]
  H -- "否（OpenCode 等）" --> J["OpenSandbox／CubeSandbox／E2B／microsandbox 皆有整合"]
```

---

## 五、綜合分析與建議

### 針對 OpenCode

OpenCode 已是開源沙箱平台最普遍支援的 harness：OpenSandbox 有官方範例、CubeSandbox 有官方 plugin hook 整合、E2B 官方整合頁列名、microsandbox 有官方指南、agents-sandbox 以 OpenCode 2 為預設、coi 支援 OpenCode v1／v2、cloudroom 透過 ACP 支援、cplt 與 omac 支援，另有 srt 為底的 opencode-sandbox-plugin 可在指令層級做 OS 沙箱。若需要最完整的平台能力（控制平面、K8s、Credential Vault、MCP、Console），OpenSandbox 與 CubeSandbox 為首選；若要走 E2B 生態與現有 SDK 相容性，選 E2B 或 CubeSandbox；若只要單機本地 microVM，microsandbox 或 inoio/agents-sandbox 較輕；若只要指令層 OS 隔離且不引入容器或 daemon，cplt、omac、nono、opencode-sandbox-plugin（srt）最適合。

### 針對 Crush

Crush 在所有調查到的主要平台與 CLI 工具中均未被列為官方支援的 agent。最接近的選項是 `themanyone/sbx`（Crush 專用 bubblewrap 腳本，但僅 2 星且 Fedora 專屬）、`AIDotNet/Octopus`（把 Crush 列入 62 種 agent 的桌面 ADE，但其隔離主要是 git worktree 而非 OS 沙箱）、`boaworm/coding-agent-container` 與 `dictybase-docker/crusher`（各 0 星的個人專案）。由於 OpenSandbox、CubeSandbox、E2B、microsandbox、coi、agentbox、cloudroom 等平台本質上都是在受隔離環境中啟動任意 CLI，Crush 可以透過「在沙箱內以通用指令安裝並執行 Crush」的方式使用，只是缺少專用 profile、憑證掛載與 hook 調整。若要可靠地在沙箱中使用 Crush，需自行撰寫容器映像或 profile（例如在 coi 自訂 profile 的建置腳本安裝 Crush，或在 OpenSandbox 定義自訂映像），並注意 Crush 的 `crushrc` 與 plugins 在沙箱內仍為受信任程式碼，應以唯讀組態與丟棄式資料目錄處理。

### 授權與風險提醒

- 多數平台採用 Apache-2.0 或 MIT，適合商業使用；但 agents-sandbox 為 GPL-3.0，Daytona 為 AGPL-3.0（且已封存），需留意授權相容性。
- 部分新興平台版本仍在 0.x（microsandbox、agentbox、cloudroom、cplt、omac、pullrun、Rivet），介面與行為可能變動。
- 部分專案（CubeSandbox、OpenSandbox）由大型雲端廠商主導且版本迭代極快（CubeSandbox 約 8 個月內由 v0.1.0 至 v0.9.0），應評估治理與長期維護風險。
- 本報告所引用的星數與版本號皆為 2026-12-18 擷取之網頁數據，隨時間變動。

---

## 參考資料

[^opencode-docs]: OpenCode. (n.d.). *Docs*. Retrieved 2026-12-18, from https://opencode.ai/docs/

[^opencode-repo]: Anomaly. (n.d.). *opencode: The open source coding agent* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/anomalyco/opencode

[^crush-security]: Charm. (n.d.). *Configuration*. Retrieved 2026-12-18, from https://crush.charm.land/configuration/index

[^crush-hooks]: Charm. (n.d.). *Hooks*. Retrieved 2026-12-18, from https://crush.charm.land/integrations/hooks

[^opensandbox-repo]: OpenSandbox. (n.d.). *Secure, Fast, and Extensible Sandbox runtime for AI agents* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox

[^opensandbox-release]: OpenSandbox. (2026-12-14). *Release v1.3.1* [Release notes]. GitHub. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/releases/tag/release-1.3.1

[^opensandbox-examples]: OpenSandbox. (n.d.). *Examples index*. GitHub. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/examples/index.md

[^cubesandbox-repo]: TencentCloud. (n.d.). *CubeSandbox: Instant, Concurrent, Secure & Lightweight Sandbox for AI Agents* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/TencentCloud/CubeSandbox

[^cubesandbox-release]: TencentCloud. (2026-12-11). *CubeSandbox v0.9.0* [Release notes]. GitHub. Retrieved 2026-12-18, from https://github.com/TencentCloud/CubeSandbox/releases

[^cubesandbox-integrations]: CubeSandbox. (n.d.). *Integrations*. Retrieved 2026-12-18, from https://cubesandbox.com/guide/integrations/

[^e2b-repo]: E2B. (n.d.). *E2B: Open-source, secure environment with real-world tools for enterprise-grade agents* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/e2b-dev/E2B

[^e2b-runtime]: E2B. (n.d.). *E2B runtime* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/e2b-dev/runtime

[^e2b-integrations]: E2B. (n.d.). *Integrations*. Retrieved 2026-12-18, from https://e2b.dev/integrations

[^microsandbox-repo]: Superrad Company. (n.d.). *microsandbox: local-first microVM runtime* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/superradcompany/microsandbox

[^k8s-sandbox-repo]: Kubernetes SIGs. (n.d.). *agent-sandbox* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/kubernetes-sigs/agent-sandbox

[^pullrun-repo]: Pullrun. (n.d.). *pullrun: The AI agent sandbox runtime* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/pullrun/pullrun

[^rivet-repo]: Rivet. (n.d.). *agents: A durable process per agent, with memory that survives restarts* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/rivet-dev/agents

[^inoio-sandbox]: inoio. (n.d.). *agents-sandbox: Sandbox for AI coding agents* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/inoio/agents-sandbox

[^coi-repo]: coipond. (n.d.). *coi: Give the agent a machine. Just not yours* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/coipond/coi

[^agentbox-repo]: D'Alia, M. (n.d.). *AgentBox* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/madarco/agentbox

[^cloudroom-repo]: Ondrej, D. (n.d.). *Cloudroom: Cloud agents for any harness* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/davidondrej/cloudroom

[^cplt-repo]: NAV. (n.d.). *cplt: Sandbox for AI coding agents* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/navikt/cplt

[^omac-repo]: TNG Technology Consulting GmbH. (n.d.). *oh-my-agentic-coder* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/TNG/oh-my-agentic-coder

[^omk-repo]: dmae97. (n.d.). *Open Multi-Agent Kit (omk)* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/dmae97/omk

[^octopus-repo]: AIDotNet. (n.d.). *Octopus* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/AIDotNet/Octopus

[^sbx-repo]: themanyone. (n.d.). *sbx: Fedora sandbox for agents; e.g. crush* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/themanyone/sbx

[^boaworm-repo]: boaworm. (n.d.). *coding-agent-container* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/boaworm/coding-agent-container

[^dictybase-repo]: dictybase-docker. (n.d.). *crusher* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/dictybase-docker/crusher

[^container-use-repo]: Dagger. (n.d.). *container-use: Development environments for coding agents* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/dagger/container-use

[^daytona-repo]: Daytona. (n.d.). *Daytona: Secure and Elastic Infrastructure for Running AI-Generated Code* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/daytonaio/daytona

[^srt-repo]: Anthropic. (n.d.). *sandbox-runtime: A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/anthropics/sandbox-runtime

[^opencode-sandbox-plugin]: Sanchez, I. (n.d.). *opencode-sandbox-plugin* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/isanchez31/opencode-sandbox-plugin

[^nono-repo]: nolabs-ai. (n.d.). *nono: agent runtime security* [Repository]. GitHub. Retrieved 2026-12-18, from https://github.com/nolabs-ai/nono

[^opensandbox-opencode-example]: OpenSandbox. (n.d.). *Run OpenCode inside OpenSandbox*. GitHub. Retrieved 2026-12-18, from https://raw.githubusercontent.com/opensandbox-group/OpenSandbox/main/docs/examples/opencode.md

[^microsandbox-opencode-guide]: Microsandbox. (n.d.). *How to run OpenCode in microsandbox*. Retrieved 2026-12-18, from https://docs.microsandbox.dev/how-to/agents/opencode
