# 怎麼對 Agent 做 Benchmark：安全沙盒、受測者的選擇，與量測統計

## 摘要

本文回答兩個實作 agent benchmark 時必備的工程問題：

1. **如何建立安全沙盒，讓 agent 在其內執行 bash 指令？**
2. **拿什麼樣的「agent」當受測對象？** 是 DSPy 這類可編程框架，還是某個現成 harness 的 ACP mode？

簡短回答：沙盒有兩條技術路線（**核心命名空間／syscall 過濾** vs **microVM 硬體隔離**），可自建也可用託管服務；而受測對象有三類可選——**極簡可編程 harness**、**商業 harness 的 headless 模式**、以及**協定驅動的 ACP mode**。DSPy 不是沙盒、也不是通用評測 harness，它是「組裝與最佳化 agent 程式」的框架，角色完全不同。本文逐一說明兩項決策，並補上判斷成敗與成本所需的量測與統計方法（第五部分）。

```mermaid
flowchart TD
    Q["你想做 agent benchmark"] --> A["問題一：在哪裡跑？"]
    Q --> B["問題二：拿誰當受測者？"]
    A --> A1["核心命名空間<br/>bubblewrap / seatbelt"]
    A --> A2["microVM 硬體隔離<br/>Firecracker / gVisor"]
    A --> A3["託管服務<br/>E2B / Modal / Daytona"]
    B --> B1["極簡可編程 harness"]
    B --> B2["商業 harness headless 模式"]
    B --> B3["協定驅動 ACP mode"]
    B --> B4["DSPy（組裝與最佳化，非評測）"]
```

---

## 第一部分：安全沙盒——讓 agent 跑 bash 而不傷主機

### 1. 為什麼 agent 的 bash 需要專門隔離

Agent 執行的 bash 指令具有三個危險特性：**非人類撰寫**（可能出自模型幻覺）、**無法事前審查**（每步動態生成）、以及**具備真實副作用**（可寫檔、可連網、可安裝套件）。因此沙盒要同時管三件事：

| 維度 | 目標 | 常見手段 |
|---|---|---|
| 檔案系統 | 寫入預設拒絕，只開放必要路徑 | bind mount、read-only rootfs、SBPL 規則 |
| 網路 | 預設斷網，只允許白名單網域 | network namespace、seccomp、代理伺服器 |
| 資源 | 限制 CPU／記憶體／時間／PID 數 | cgroup、rlimit、watchdog |
| 特權 | 降權、丟棄 capability | user namespace、seccomp-bpf、無特權使用者 |

### 2. 兩條技術路線

#### 路線一：核心命名空間與 syscall 過濾（較輕、較快）

- **bubblewrap**：以 Linux **無特權 user namespace** 為基礎的低階沙盒工具，可組合 mount／PID／IPC／network／UTS namespace 與 seccomp 過濾，是 Flatpak 等專案的底層依賴[^bwrap]。Anthropic 的 `sandbox-runtime` 與 OpenAI Codex CLI 在 Linux 上都以它為後端[^srt][^codexsandbox]。
- **macOS Seatbelt（`sandbox-exec`）**：以動態產生的 SBPL 描述檔限制行程可存取的檔案與網路[^srt][^codexsandbox]。
- **nsjail**：Google 的輕量沙盒，整合 namespace、cgroup、seccomp-bpf 與 capability 丟棄，常見於線上評測與 CTF 平台。
- **Docker + seccomp/AppArmor**：出廠 seccomp 白名單封鎖約數十個危險 syscall，可再加自訂 profile。

此路線的**根本限制**：容器與主機**共用核心**，一個核心漏洞就可能逃逸[^gvisor]。

#### 路線二：microVM 與使用者態核心（較重、較強）

- **Firecracker**：AWS 開源的 microVM，每個 VM 有**自己的核心**，並以 jailer 行程做 cgroup／namespace 隔離後降權[^firecracker]。E2B 即以「每個沙盒一個 Firecracker microVM、各自核心、不共用檔案系統與記憶體」為賣點[^e2b]。
- **gVisor**：用 Go 寫的**使用者態核心**，在應用層攔截並實作 syscall；它既不是 syscall 過濾器、也不是 VM，而是第三條路線，提供接近 VM 的隔離但開銷更低，以 `runsc` 作為 OCI runtime 接入 Docker／K8s[^gvisor]。Modal 的預設沙盒即為 gVisor，另有 KVM 硬體虛擬化的 microVM 選項[^modal]。
- **Kata Containers**：以 microVM 提供容器體驗，可搭配 Firecracker 作 VMM。

```mermaid
flowchart LR
    subgraph L1["隔離強度：低 → 高"]
      A["一般行程"] --> B["seccomp / AppArmor<br/>僅過濾 syscall"]
      B --> C["namespace 沙盒<br/>bubblewrap / nsjail"]
      C --> D["容器<br/>Docker + 自訂 profile"]
      D --> E["使用者態核心<br/>gVisor"]
      E --> F["microVM<br/>Firecracker / Kata"]
    end
```

### 3. 三條實作路線

**路線 A：直接用現成 agent 的內建沙盒。** 成本最低。但要讀清楚隔離範圍：Claude Code 的 `/sandbox` **只包住 Bash／PowerShell／Monitor 工具指令**，內建的檔案工具（Read／Edit／Write）、MCP server 與 hook 都在沙盒外於主機上執行；要連這些一起隔離，得改用 sandbox runtime、容器或 VM[^ccsandbox]。

**路線 B：自建 harness + 低階沙盒。** 以 bubblewrap 或 nsjail 包住指令。Codex CLI 的 Linux 實作可作範本，它是三層防禦[^codexsandbox]：

```bash
bwrap \
  --ro-bind / / \
  --bind "$PROJECT_ROOT" "$PROJECT_ROOT" \
  --ro-bind "$PROJECT_ROOT/.git" "$PROJECT_ROOT/.git" \
  --dev /dev --proc /proc \
  --unshare-pid \
  --die-with-parent \
  -- /bin/bash -c "$CMD"
```

對應的網路模式有三種[^codexsandbox]：

| 模式 | 機制 | 效果 |
|---|---|---|
| `Isolated` | `--unshare-net` | 完全斷網（無 loopback、無 DNS） |
| `ProxyOnly` | seccomp 過濾 `connect`／`bind`／`sendto` | 封鎖原始 socket，流量走代理 |
| `FullAccess` | 不做命名空間隔離 | 不限制 |

**路線 C：託管沙盒服務。** 適合需要大量平行、或不想維運主機的評測。各服務的隔離層級與生命週期如下：

| 服務 | 隔離技術 | 預設／最長生命週期 | 備註 |
|---|---|---|---|
| E2B | Firecracker microVM，每沙盒一核心 | 可 pause／resume，保留檔案系統與記憶體 | SOC 2 Type II、可 BYOC[^e2b] |
| Modal | gVisor（預設）或 KVM microVM | 預設 5 分鐘、可設至 24 小時 | 支援快照；GPU 僅 gVisor runtime[^modal] |
| Daytona | 容器 或 Linux/Windows VM | 閒置自動停止／暫停 | VM 沙盒支援 pause／fork |
| Vercel Sandbox | Firecracker microVM | 可至 24 小時（Pro） | 網路預設拒絕，可注入憑證 |
| Cloudflare Sandboxes | microVM 或 Dynamic Workers | 閒置後約 6 小時 | 預設 `enableInternet: false` |

### 4. 沙盒安全檢查清單

| 項目 | 建議 | 理由 |
|---|---|---|
| 檔案寫入 | **預設拒絕**，只開放工作目錄與暫存區 | 防止污染主機與憑證 |
| 檔案讀取 | **預設收斂**，明確拒絕 `~/.ssh`、`~/.aws` | 預設讀取範圍往往過寬[^srt] |
| 網路 | 預設斷網；需連網則用網域白名單代理 | 防止資料外洩與任意下載 |
| `.git`／設定目錄 | 強制唯讀 | Codex 對 `.git`、`.codex` 一律唯讀[^codexsandbox] |
| 環境變數 | 剝除 `AWS_SECRET_ACCESS_KEY`、`GITHUB_TOKEN` 等 | 憑證不應進入子行程 |
| 資源上限 | 限制 CPU／記憶體／時間／PID；設 parent-death 清理 | 避免失控迴圈拖垮主機 |
| 符號連結 | 先解析再套用政策 | 曾是真實逃逸路徑[^codexsandbox] |
| 特權 | `--dangerously-skip-permissions` 只能在容器／VM 內使用 | Claude Code 以 root 啟動時會拒絕[^ccsandbox] |

### 5. 已知的坑與逃逸面

- **Ubuntu 24.04 的 AppArmor 會與 bubblewrap 的命名空間建立衝突**，需加例外或改用 Landlock 模式[^codexsandbox]。
- **sandbox-runtime 在 Linux 上有 `mandatoryDenySearchDepth` 限制**：session 進行中才建立的巢狀 repo 不會被啟動時的拒絕清單涵蓋；macOS 因為在寫入時檢查，反而有涵蓋[^srt]。
- **未開啟 `network.tlsTerminate` 時，代理只檢查客戶端自稱的主機名**，可能被 domain fronting 繞過[^srt]。
- **`allowUnixSockets: ["/var/run/docker.sock"]` 等於給出主機存取權**，官方明確警告[^srt]。
- **macOS Seatbelt 的網路控制是二元的**（全開或全關），無法做網域層級過濾[^codexsandbox]。
- **sandbox-runtime 不改變送往模型 API 的內容**：沙盒解的是執行隔離，不是資料隱私[^srt]。
- **bubblewrap 曾出現 `TIOCSTI` 注入漏洞**（CVE-2024-28176，已於 0.9.0 修補）。

---

## 第二部分：拿什麼「agent」來測

「受測 agent」不是模型，而是**模型 + harness + 工具 + 環境**的整體。挑選受測者時要問的是：**它的 harness 可否被程式驅動、可否被固定、以及它是否已經是別人的基準對象**。

### 類型一：極簡可編程 harness（最適合做受控實驗）

這類 harness 刻意做小，讓「受測對象」的變異降到最低。

- **mini-swe-agent**（約 10.6k stars）：顧名思義約一百行的 agent，**唯一工具是 bash**，沒有 tool-calling 介面、沒有複雜設定，在 SWE-bench Verified 上超過 74%[^mini]。提供 `mini-extra swebench` 批次模式與 `--workers N` 平行執行，輸出可直接接 SWE-bench 評測。
- **SWE-agent**（約 21.0k stars）：ACI 概念的原作，有 `run-batch` 批次模式，現已轉為維護模式，發展重心移往 mini-swe-agent[^sweagent]。
- **SWE-ReX**（約 678 stars）：**執行環境抽象層**，把「agent 邏輯」與「基礎設施」解耦，同一份 agent 可跑在本地 Docker、AWS Fargate、Modal 等沙盒上——正是「換沙盒不換 harness」所需的元件[^swerex]。
- **OpenHands**（約 95.7k stars）：提供 SDK／REST API 與 `--backend-only`，可在無介面下驅動；文件明確警告「不隔離」模式會給 agent 完整檔案系統存取權。

**適用場景**：你要做的是「換一個 MCP、看成功率與 token 怎麼變」這類需要嚴謹控制的 A/B 實驗。

### 類型二：商業 harness 的 headless 模式（最貼近實務）

主流 harness 幾乎都提供非互動 CLI，可用 `-p`／`--print` 加結構化輸出驅動，適合量測「真實使用者會遇到的效果」：

| Harness | 非互動呼叫 | 結構化輸出 |
|---|---|---|
| Claude Code | `claude -p "..."` | `--output-format json`／`stream-json` |
| Codex CLI | `codex` 直接帶 prompt | `--output-format` |
| Gemini CLI | `gemini -p "..."` | `--output-format json`／`stream-json`；退出碼語意化 |
| Qwen Code | `qwen -p "..."`；`qwen serve` 守護模式 | HTTP + SSE；文件含 SWE-bench 評測設定 |
| Crush | CLI／伺服器 HTTP API | 可程式驅動 |
| Kilo | `kilo run --auto "..."` | 全自動模式，適合 CI |

**注意**：這些 harness 多半**沒有內建評測 adapter**（例外：Aider 有 `benchmark/` 目錄與排行榜、Qwen Code 有 `docs/evaluation.md`）。若要做嚴謹對照，通常得自己包一層。另外 Google 明確提醒**不要用 Gemini CLI 的 harness 去評測 Gemini 4+ 之後的模型**，因為 harness 未針對新模型調校——這正是「harness 即混淆變項」的實例。

**適用場景**：你要回答「實務上接了這個 MCP 之後，大家常用的 agent 有沒有變好」。

### 類型三：ACP mode（以協定驅動，最可攜）

**Agent Client Protocol（ACP）** 由 Zed 於 2025 年 8 月發表，是「編輯器與 AI coding agent」之間的標準協定，設計上刻意類比 LSP：以 **JSON-RPC 2.0** 走 stdio（本地）或 HTTP／WebSocket（遠端），並在初始化時協商能力[^acp]。核心方法包括 `session/new`（建立 session，可一併傳入要用的 MCP servers）與 `prompt/new`（送出提示，agent 串流回傳文字、工具呼叫、計畫與權限請求）[^acp]。

**為什麼對 benchmark 有用**：既然協定是 JSON-RPC，**任何程式都能當 Client**，不限於 GUI 編輯器。也就是說你可以寫一支評測程式，透過 ACP 驅動任意實作該協定的 agent，並在同一套工具鏈下取得一致的結構化事件流——這正是「固定 harness、只換受測者」的理想介面。官方也提到「一個 agent 可以作為 ACP Client 去執行其他 coding agent 當子代理」[^acp]。

已支援或以 adapter 支援 ACP 的 agent 包含：Gemini CLI（首個參考實作）、Claude Code（`claude-agent-acp`）、Codex CLI（`codex-acp`）、OpenCode（`opencode acp`）、Goose、Cline、Cursor CLI、Augment Code 等；ACP Registry 於 2026 年 1 月上線以便統一發布[^acp]。

**適用場景**：你要跨多個不同廠牌的 agent 跑同一套評測，且不想為每個 agent 各寫一份驅動程式。

### 補充：ACP／MCP／A2A 三者不可混用

| 協定 | 連接什麼 | 對 benchmark 的意義 |
|---|---|---|
| **ACP** | Client（編輯器／你的腳本） ↔ Agent | 驅動受測 agent 的介面 |
| **MCP** | Agent ↔ 工具／資料 | **被測的變項**（本報告實驗設定的主角） |
| **A2A** | Agent ↔ Agent（跨組織任務委派） | 多代理評測時的協調層 |

ACP 與 MCP 是**互補而非競爭**：ACP 的 `session/new` 會把 MCP server 設定傳給 agent，agent 再直接連上 MCP[^acp]。另外注意命名衝突：IBM BeeAI 曾有一個也叫「ACP」的 *Agent Communication Protocol*，該專案已於 2025 年 8 月併入 Linux Foundation 的 A2A 並封存[^acp]。

---

## 第三部分：DSPy 是什麼，以及它在 benchmark 裡的角色

### DSPy 的定位

**DSPy**（Declarative Self-improving Python）出自 Stanford NLP，主張「**programming—not prompting**」：用**宣告式的 Python 模組**取代手寫提示字串，再用 **compiler／optimizer** 依你定義的 metric 自動調整提示、示範例、甚至權重[^dspy]。repo 約 39.5k stars，MIT 授權。

核心抽象：

- **Signature**：宣告輸入輸出欄位（如 `"question -> answer"`），取代提示模板。
- **Module**：可重用積木，含 `dspy.Predict`、`dspy.ChainOfThought`，以及**內建的 agent 模組 `dspy.ReAct`**——傳入 signature 與一串 Python 函式（工具），即得一個 ReAct 迴圈 agent[^dspy]。
- **Optimizer**：如 `BootstrapFewShot`、`MIPROv2`、`GEPA`，依 metric 最佳化程式的提示與示範。

### DSPy 對 agent benchmark 的意義：是「受測者」也是「最佳化器」，但不是「評測框架」

| 角色 | DSPy 是否勝任 | 說明 |
|---|---|---|
| 沙盒 | ❌ | DSPy 不提供任何執行隔離 |
| 通用評測 harness | ❌ | `dspy.Evaluate` 只能評 DSPy 程式，無法直接評 LangGraph／CrewAI 等外部 agent |
| 受測 agent | ✅ | `dspy.ReAct` 可作為一個具體的 harness 受測 |
| Agent 最佳化器 | ✅（強項） | 用 optimizer 自動改寫 harness 本身 |

值得注意的實證：DSPy 團隊的 **GEPA**（Reflective Prompt Evolution，ICLR 2026 Oral）用自然語言反思來改進提示，在六項任務上平均勝過 GRPO 約 6%（最多 20%），且 rollouts 用量最高少 35 倍[^gepa]。同一脈絡的研究進一步**用 DSPy 的自動最佳化去改寫整個 agent harness**，在 Terminal-Bench 2 上達到 76.4%，勝過所有手寫參賽作品[^dspy]。

換句話說：**DSPy 不是拿來「評」agent 的，而是拿來「造」與「最佳化」agent 的**。它也可以是 A/B 實驗中的一個處理組（例如「手寫 harness vs DSPy 最佳化 harness」），但成敗與成本的量測仍需另立指標、以題為單位做統計推論（見第五部分）。

---

## 第四部分：決策樹——你要測什麼，就選哪個組合

```mermaid
flowchart TD
    S["目標是什麼？"] --> Q1{"要嚴謹歸因<br/>單一變項嗎？"}
    Q1 -->|是| M1["受測者：mini-swe-agent<br/>或 dspy.ReAct"]
    M1 --> H1["沙盒：自建 bwrap<br/>或 SWE-ReX 抽象層"]
    H1 --> R1["固定模型/harness/prompt<br/>成對 A/B + 信賴區間"]
    Q1 -->|否，要實務代表性| Q2{"要跨多廠牌嗎？"}
    Q2 -->|是| M2["受測者：ACP clients<br/>同一支評測程式驅動"]
    M2 --> H2["沙盒：各 agent 內建<br/>或統一託管服務"]
    Q2 -->|否| M3["受測者：單一 harness 的<br/>headless 模式 claude -p 等"]
    M3 --> H3["沙盒：E2B / Modal<br/>每題一個 microVM"]
    Q1 -->|要最佳化而非評測| M4["DSPy + GEPA<br/>自動改寫 harness"]
```

三種常見情境的建議配置：

| 情境 | 受測者 | 沙盒 | 產出 |
|---|---|---|---|
| 論文式受控實驗 | mini-swe-agent（固定） | 自建 bubblewrap，或 SWE-ReX + Docker/Modal | 可歸因的 Δ成功率與 Δtoken |
| 實務可用性評估 | `claude -p`／`codex`／`gemini -p` | 每題一個 E2B 或 Modal microVM | 貼近真實使用者體驗的數據 |
| 跨 agent 基準 | 任何 ACP-implementing agent | 統一託管沙盒 | 可攜、可重複、事件流一致 |
| Harness 最佳化研究 | DSPy `dspy.ReAct` | 同受控實驗 | 最佳化前後對照 |

---

## 第五部分：量測與統計

固定好沙盒與受測者之後，成敗與成本的判定方式本身也是一項設計決策。以下整理可直接套用的關鍵做法。

### 5.1 要量哪些指標

| 類別 | 指標 | 為何需要 |
|---|---|---|
| 成效 | 任務成功／失敗 | 最基本的訊號 |
| 可靠性 | pass@k、pass^k | pass@k 是「k 次取樣至少一次成功」；pass^k 要求「k 次全部成功」，用來區分「偶爾會做對」與「穩定做對」[^passk][^taubench] |
| 成本 | input／output／total token、每完成任務 token、API 費用 | 只看成功率會漏掉成本暴增 |
| 行為 | 工具呼叫次數、回合數、失敗工具呼叫數 | 解釋「為什麼」貴或為什麼失敗 |
| 時間 | 端到端延遲、每步延遲 | 實際可用的另一面 |

pass@k 的無偏估計式（n 為取樣數、c 為通過數）[^passk]：

```
pass@k = E[ 1 - C(n - c, k) / C(n, k) ]
```

### 5.2 為什麼必須「成對」比較

比較兩個條件（例如 MCP 開／關）時，若只在同一批題目上各自算平均，會把「題目難度」的變異算進去。正確做法是**以題為單位**計算差值 `Δ = s_A − s_B`，再對差值做推論[^miller]。當兩條件的分數相關性為 0.5 時，成對分析可降低約**三分之一**的估計變異；若題目是成組出現（同一段文本衍生多題），還須使用**叢集標準誤**，否則信賴區間會偏窄、產生偽顯著[^miller]。

### 5.3 信賴區間與檢定力

平均數的標準誤可用中央極限定理估算，二分類分數簡化為 `SE = sqrt(s̄(1-s̄)/n)`；95% 信賴區間為 `s̄ ± 1.96 × SE`[^miller]。比較兩者時，只要差異的信賴區間包含 0，就不能宣稱有差異。

事前也要估算需要多少題。以「均勻難度、模型間相關 0.5」的設定，要在 80% 檢定力、5% 顯著水準下偵測 **3% 絕對差異**，約需 **969 題**[^miller]。這是「差 2 分」在沒有誤差線時通常不可信的量化理由。

### 5.4 驗證器本身的誤差

基準的「對／錯」判定並非完美。以 SWE-Bench Pro 為例，其驗證器約有 **8.5% 偽陽性與 24% 偽陰性**；相比之下，改用人工撰寫、檢驗行為而非實作細節的驗證器（如 DeepSWE）可降到 **0.3% 偽陽性與 1.1% 偽陰性**[^deepswe]。若驗證器雜訊大於你觀測到的效應，該效應就不可信。

### 5.5 harness 是最大的混淆變項

即使模型、工具、環境都相同，**只換 harness 就能改變分數**。DeepSWE 的受控對照顯示：同一批 SWE-Bench Pro 任務，`claude-opus-4.7` 在極簡 harness（mini-swe-agent）上通過 **50%**、在原生 Claude Code 上通過 **40%**；`gemini-3.1-pro` 在極簡 harness 上 **40%**、在 Gemini CLI 上 **20%**[^deepswe]。這也印證了「coding agent 不是一顆模型，而是 harness 的整體，其中任一元件都能把分數推移到足以跨世代」的論點[^misaligned]。

---

## 第六部分：常見陷阱

| 陷阱 | 後果 | 對策 |
|---|---|---|
| 沙盒只包 bash，沒包檔案工具／MCP | 以為隔離了其實沒有 | 確認隔離範圍[^ccsandbox] |
| 讀取權限預設全開 | `~/.ssh`、`~/.aws` 可被讀 | 明確 deny read[^srt] |
| 容器當成 VM 等級隔離 | 核心漏洞即逃逸 | 不受信任程式碼用 microVM／gVisor[^gvisor] |
| 忘掉 session 中新建的巢狀 repo | 拒絕清單沒涵蓋 | 拉高掃描深度或改用寫入時檢查[^srt] |
| 用 harness 未調校的模型跑官方 CLI | 分數被 harness 拖累 | 換通用 harness，或另設對照組 |
| 把 ACP 當成 MCP 的替代 | 搞錯層級 | ACP 驅動 agent，MCP 供應工具[^acp] |
| 以為 DSPy 是評測框架 | 無法評外部 agent | DSPy 用於組裝與最佳化[^dspy] |
| 沙盒可連任意網路 | 資料外洩、下載任意內容 | 網域白名單代理 |
| 憑證留在子行程環境 | 洩漏 | 剝除敏感環境變數[^codexsandbox] |

---

## 結論

「怎麼測」可以拆成兩個獨立的設計決策。

**其一，沙盒**：強度從 seccomp／namespace 一路到 microVM。做研究用 bubblewrap 或 SWE-ReX 自建即可，但務必守住「寫入預設拒絕、讀取明確收斂、網路預設斷開、憑證不入子行程」四條底線；要跑不受信任的生成程式碼，就升級到 Firecracker 或 gVisor 等級[^gvisor][^firecracker]。託管服務（E2B、Modal）把這件事變成 API 呼叫，代價是依賴外部平台[^e2b][^modal]。

**其二，受測 agent**：極簡可編程 harness（mini-swe-agent、`dspy.ReAct`）給你可控性，商業 harness 的 headless 模式給你代表性，ACP mode 給你可攜性[^mini][^acp]。DSPy 不屬於這三類——它是**造 agent 與最佳化 agent 的框架**，在實驗中通常扮演「處理組」或「最佳化器」而非「量尺」[^dspy][^gepa]。

把這兩項決策釘死之後，再套用第五部分的量測指標（成功率、pass@k／pass^k、token 與成本、工具呼叫數、延遲）、成對差分與信賴區間，以及事前檢定力估算，才構成可重複、可歸因的 agent benchmark。

---

## 參考文獻

[^acp]: Zed Industries. (2025-08-27). *Agent Client Protocol*. Retrieved 2026-12-11, from https://agentclientprotocol.com

[^bwrap]: containers. (n.d.). *bubblewrap: Low-level unprivileged sandboxing tool*. GitHub. Retrieved 2026-12-11, from https://github.com/containers/bubblewrap

[^ccsandbox]: Anthropic. (n.d.). *Bash sandboxing overview*. Claude Code Docs. Retrieved 2026-12-11, from https://code.claude.com/docs/en/sandboxing

[^codexsandbox]: Vaughan, D. (2026-05-03). *Codex CLI sandbox internals: How Seatbelt, Bubblewrap, Landlock and Windows DACL keep agent commands in check*. Retrieved 2026-12-11, from https://codex.danielvaughan.com/2026/05/03/codex-cli-sandbox-internals-seatbelt-bubblewrap-landlock-windows-dacl/

[^dspy]: Khattab, O., Singhvi, A., Maheshwari, P., Zhang, Z., Santhanam, K., Vardhamanan, S., Haq, S., Sharma, A., Joshi, T. T., Moazam, H., Miller, H., Zaharia, M., & Potts, C. (2023). *DSPy: Compiling declarative language model calls into self-improving pipelines*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2310.03714

[^deepswe]: DeepSWE. (n.d.). *DeepSWE: Measuring frontier coding agents*. Retrieved 2026-12-11, from https://deepswe.datacurve.ai/blog/deepswe

[^e2b]: E2B. (n.d.). *Security*. Retrieved 2026-12-11, from https://e2b.dev/security

[^firecracker]: Firecracker MicroVM. (n.d.). *Firecracker: Secure and fast microVMs for serverless computing*. GitHub. Retrieved 2026-12-11, from https://github.com/firecracker-microvm/firecracker

[^gepa]: Agrawal, L. A., Tan, S., Soylu, D., Ziems, N., Khare, R., Opsahl-Ong, K., Singhvi, A., Shandilya, H., Ryan, M. J., Jiang, M., Potts, C., Sen, K., Dimakis, A. G., Stoica, I., Klein, D., Zaharia, M., & Khattab, O. (2025). *GEPA: Reflective prompt evolution can outperform reinforcement learning*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2507.19457

[^gvisor]: Google. (n.d.). *gVisor: Application kernel for containers*. GitHub. Retrieved 2026-12-11, from https://github.com/google/gvisor

[^mini]: SWE-agent. (n.d.). *mini-swe-agent*. GitHub. Retrieved 2026-12-11, from https://github.com/SWE-agent/mini-swe-agent

[^miller]: Miller, E. (2024). *Adding error bars to evals: A statistical approach to language model evaluations*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2411.00640

[^misaligned]: Gorinova, M. I., Baker, M., Heineike, A., Shaposhnikov, M., Willoughby, R., & Knox, D. (2026). *Position: Coding benchmarks are misaligned with agentic software engineering*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2606.17799

[^modal]: Modal. (n.d.). *Sandboxes*. Modal Docs. Retrieved 2026-12-11, from https://modal.com/docs/guide/sandboxes

[^passk]: Chen, M., Tworek, J., Jun, H., Yuan, Q., Pinto, H. P. de O., Kaplan, J., Edwards, H., Burda, Y., Joseph, N., Brockman, G., Ray, A., Puri, R., Krueger, G., Petrov, M., Khlaaf, H., Sastry, G., Mishkin, P., Chan, B., Gray, S., Ryder, N., Pavlov, M., Power, A., Kaiser, L., Bavarian, M., Winter, C., Tillet, P., Such, F. P., Cummings, D., Plappert, M., Chantzis, F., Barnes, E., Herbert-Voss, A., Guss, W. H., Nichol, A., Paino, A., Tezak, N., Tang, J., Babuschkin, I., Balaji, S., Jain, S., Saunders, W., Hesse, C., Carr, A. N., Leike, J., Achiam, J., Misra, V., Morikawa, E., Radford, A., Knight, M., Brundage, M., Murati, M., Mayer, K., Welinder, P., McGrew, B., Amodei, D., McCandlish, S., Sutskever, I., & Zaremba, W. (2021). *Evaluating large language models trained on code*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2107.03374

[^srt]: Anthropic. (n.d.). *Anthropic Sandbox Runtime (srt)*. GitHub. Retrieved 2026-12-11, from https://github.com/anthropics/sandbox-runtime

[^sweagent]: Yang, J., Jimenez, C. E., Wettig, A., Lieret, K., Yao, S., Narasimhan, K., & Press, O. (2024). *SWE-agent: Agent-computer interfaces enable automated software engineering*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2405.15793

[^swerex]: SWE-agent. (n.d.). *SWE-ReX: SWE-agent Remote Execution Framework*. GitHub. Retrieved 2026-12-11, from https://github.com/SWE-agent/SWE-ReX

[^taubench]: Yao, S., Shinn, N., Razavi, P., & Narasimhan, K. (2024). *τ-bench: A benchmark for tool-agent-user interaction in real-world domains*. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2406.12045
