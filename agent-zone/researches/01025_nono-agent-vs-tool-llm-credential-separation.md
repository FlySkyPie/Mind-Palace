# nono 如何區分「Agent 本身的 LLM API 呼叫凭證」與「Agent 透過 bash 呼叫 LLM API」

## 摘要

在 nono（`nolabs-ai/nono`）的模型裡，這兩個情境不是靠「看請求內容是不是 LLM API」來區分，而是靠**憑證是否進入沙箱**與**行程邊界（session sandbox vs. command sandbox）**兩層機制結合來區分：

1. **Session 層的 LLM API 呼叫**：使用 proxy 式憑證注入（`network.credentials` 或 `--credential`）時，真正的 API key 只存在於沙箱外的 supervisor 行程記憶體中；agent 行程只看到 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` 指向本機 reverse proxy，以及環境變數中的**幽靈 token（phantom token）**。agent 自己的 SDK 呼叫會自動走 proxy，proxy 驗證 phantom token 後才把真憑證注入 HTTP 標頭送往上游[^credential-injection][^networking][^security-model]。
2. **Command 層（bash 工具）的呼叫**：nono 以 `command_policies` 的**命令中介（command mediation）**把「工具呼叫」當成主要能力邊界；被中介的命令會在**全新的 command sandbox** 中執行，**不繼承** session sandbox 的檔案權限、工作目錄、環境變數與網路政策，也不繼承 session 的網路白名單；命令 sandbox 若需要憑證，必須在該命令政策中**明確宣告**（`use_credentials` / `credentials`）並附上 `endpoint_policy`，且只會拿到該命令專屬的本機代理與新憑證[^tool-sandbox][^credential-injection][^security-model]。
3. **命令層的網路限制**：命令 sandbox 從最小執行期基線開始，預設沒有 session 的網路授權；session 的 `network.credentials` 與 `allow_domain` 不會自動套用到命令 sandbox，因此 agent 用 bash 跑 `curl` 預設打不到 upstream，也拿不到真憑證[^credential-injection][^tool-sandbox]。

換句話說，**proxy 憑證解決「真憑證不落地到 agent 行程」；命令中介解決「agent 自己的行程與它用 bash 啟動的子行程不是同一組權限」**。兩者都要設定，才能得到「agent 的 LLM API 呼叫可用、agent 用 bash 呼叫 LLM API 不可用」的效果。

## 1. 問題拆解

使用者想區分的兩種情境，在作業系統層面實際上是：

| 情境 | 行為主體 | 需要的資源 |
|------|----------|------------|
| A. 運行 Agent 本身的 LLM API call | agent 主行程（例如 `claude`、`codex` 或自訂 agent） | 連線到 LLM API 並附上有效憑證 |
| B. Agent 自己用 bash call LLM API | agent 啟動的子行程（如 `bash` → `curl`） | 同一個 LLM API 憑證 |

如果真憑證以環境變數（例如 `OPENAI_API_KEY=sk-...`）注入 session 沙箱，則 A 與 B 的子行程都在同一個 session sandbox 裡，**子行程會繼承環境變數**，兩者將無法區分。nono 因此提供 proxy 式注入，並把命令中介作為第二道邊界。

## 2. 第一層：proxy 式憑證注入讓真憑證不進入沙箱

### 2.1 注入模型

nono 提供兩種憑證注入方式[^credential-injection]：

| 模型 | CLI 旗標 | 特性 |
|------|----------|------|
| Proxy 注入（建議） | `--credential` 或 profile 的 `network.credentials` | agent 只與本機 reverse proxy 通訊；真憑證永不進入沙箱，連環境變數都不是真值 |
| 環境變數注入 | `--env-credential` 或 `env_credentials` | 真憑證以環境變數注入沙箱；子行程會直接看到真值 |

要達成「bash 拿不到憑證」的目標，必須使用 **proxy 注入**；`env_credentials` 會把真憑證放進 session 沙箱環境，子行程一樣可讀取[^credential-injection]。

### 2.2 Proxy 注入的實際流向

以 `--credential openai` 為例，流程如下[^credential-injection][^networking][^security-model]：

```mermaid
flowchart LR
    A[Agent 主行程] -->|POST http://127.0.0.1:PORT/openai/v1/chat/completions<br/>Authorization: phantom token| P[nono reverse proxy<br/>位於 supervisor 行程]
    P -->|剝除 service prefix、驗證 phantom token、<br/>注入真實 Authorization: Bearer sk-...| U[上游 LLM API]
    U -->|TLS 回應串流| P --> A
    S[supervisor 記憶體<br/>Zeroizing 真憑證] -.-> P
```

- Proxy 對每個設定路由設定 SDK 慣用的 base URL 環境變數：`OPENAI_BASE_URL=http://127.0.0.1:<port>/openai`、`ANTHROPIC_BASE_URL=http://127.0.0.1:<port>/anthropic`[^credential-injection]。
- Agent 行程的環境變數值只是**幽靈 token**（預設為 256-bit 隨機會話 token `nono_sess_...`，另有 `NONO_PROXY_TOKEN`），不是真憑證[^credential-injection][^security-model]。
- Proxy 驗證 phantom token 後，才把真憑證注入上游請求的 HTTP 標頭，並以 TLS 送往上游[^credential-injection][^networking]。
- 真憑證儲存在 supervisor 行程的 `Zeroizing<String>` 記憶體中，不寫入磁碟、不記錄於日誌，且子行程無法讀取（不同行程、無共享記憶體、無 `ptrace`）[^credential-injection][^security-model]。

### 2.3 Session token 防止其他行程盜用 proxy

Proxy 每個 session 產生一個 256-bit 隨機 token；子行程必須在每個請求帶上它（CONNECT 用 `Proxy-Authorization`，reverse proxy 用 `X-Nono-Token`），proxy 以常數時間比較驗證。這可防止其他本機行程即使猜到 port 也無法使用 proxy[^networking][^security-model]。認證失敗時，credential route 回 `401 Unauthorized`，無憑證 reverse route 回 `407 Proxy Authentication Required`[^credential-injection]。

## 3. 第二層：命令中介（command mediation）才是行程邊界

### 3.1 Session sandbox 與 command sandbox

nono 的安全模型文件明確區分兩種沙箱[^security-model]：

> "The initial workload runs in the **session sandbox**. A policy-controlled command runs in a fresh **command sandbox**, whose policy may contain its own filesystem and network policies, environment rules, credentials, and resource limits."

其設計理由是[^security-model]：

> "This makes the **tool invocation** the main capability boundary. A build tool and a deployment tool do not need to share authority merely because the same agent invokes both."

並強調 supervisor 位於命令沙箱之外，屬於 nono 的受信任運算基礎，不是比 agent 更低權限的同儕[^security-model]。

### 3.2 命令沙箱不繼承 session 的授權

當 profile 的 `command_policies.commands` 為非空物件時，命令中介即啟用：supervisor 攔截每次工具呼叫，依該次呼叫選出的政策，把工具啟動到**全新的 command sandbox**。命令沙箱[^tool-sandbox][^credential-injection]：

- 從最小執行期基線開始；
- **不繼承** session sandbox 的 `--allow` 授權、CWD 存取、廣泛的 profile groups、原始憑證路徑或網路政策；
- 取得自己專屬的 loopback proxy 與全新的 proxy 憑證，且**不繼承** session 的網域白名單（不過 session 網路政策的網域拒絕規則仍會套用）；
- 命令沙箱政策若授予 proxy 憑證但未設定 `network.allow_domain`，會得到一個網域白名單為空的專屬 proxy，只有其明確授予的憑證路由可用；
- 命令沙箱只能連線到其選定的 proxy，因此變更 proxy 環境變數、設定 `NO_PROXY` 或直接開 socket 都無法繞過網路政策，除非命令沙箱政策另外授予原始 TCP 存取[^tool-sandbox]；
- 需要憑證時，必須在該命令政策中以 `use_credentials` / `credentials` 明確宣告，且每個命令層 proxy 憑證授權都**必須**附上 `endpoint_policy`[^tool-sandbox][^credential-injection]。

### 3.3 環境變數與 `NONO_*` 的過濾

命令沙箱的環境來自主管政策的顯式規則[^tool-sandbox][^nep-0002]：

- `environment.allow_vars` 只允許明確列出的變數（或受限的 wildcard 模式）；未列出者不會傳入；
- `PATH` 與 `NONO_*` 前綴是保留名稱，不可由 `set_vars` 設定；
- `export_env` 只會把呼叫者環境中符合模式的變數傳給子命令，且 NEP-0002 明確指出**秘密資料不應用於 `export_env`**：
  > "Profiles should not use `export_env` for secret material; credentials continue to use the existing credential-provider and proxy mechanisms."[^nep-0002]
- 無法確認呼叫者身分時不匯出任何變數[^nep-0002]。

因此 session 環境中的 `NONO_PROXY_TOKEN`、`OPENAI_BASE_URL` 等不會預設傳入命令沙箱；即使傳入，命令沙箱也沒有 session 的網路授權。

### 3.4 PATH shim 與萬用字元政策

命令中介靠啟動時建立的 PATH shim 攔截命令[^tool-sandbox][^nep-0002]：

- 中介啟用時，session 沙箱的 execute 授權由掃描 `PATH` 上每個不可寫目錄的所有執行檔，加上其共享函式庫依賴閉包構成；`PATH` 之外的 binary 需要 `executable_dirs` 或自己的政策條目[^tool-sandbox]。
- `commands."*"` 萬用字元政策可中介所有原本未列出的外部執行檔（shell builtin、alias、function、啟動後才加入 `PATH` 的命令不在涵蓋範圍）；啟動時記錄執行檔名稱與身分，首次使用時解析、驗證、雜湊並快取，路徑或身分變更即拒絕[^nep-0002]。
- 一旦某命令成為政策條目，它呼叫的一切都受 `can_use` / `from` 邊緣規則管制[^tool-sandbox]。
- 說明文件提醒：命令中介的邊界是「政策控制的命令」，不是 session 沙箱層級的「可執行 vs. 不可執行」；每條命令路徑都可獨立設定沙箱[^tool-sandbox]。

### 3.5 命令層憑證的端點限制

命令層 proxy 憑證的 grant 必須包含 `endpoint_policy`，可限制到特定 HTTP method 與 path[^credential-injection][^networking]：

```json
{
  "name": "bedrock",
  "endpoint_policy": {
    "default": "deny",
    "allow": [
      { "method": "POST", "path": "/model/**" }
    ]
  }
}
```

session 層亦可用 `--allow-endpoint 'openai:POST:/v1/chat/completions'` 限制特定服務只能呼叫特定端點[^networking]。

## 4. 具體設定：讓「Agent 自己」可用 API，讓「bash」不可用

以下為依文件推導的設定骨架，示範如何組合上述機制。核心原則是「session 用 proxy 憑證；啟用命令中介；命令政策預設不給網路與憑證」。

### 4.1 Session 層：只給 proxy 憑證，不給真環境變數

```json
{
  "meta": { "name": "my-agent" },
  "workdir": { "access": "readwrite" },
  "network": {
    "network_profile": "minimal",
    "credentials": ["anthropic"]
  }
}
```

`network_profile: "minimal"` 只允許 LLM API 網域[^networking]；`credentials: ["anthropic"]` 啟動 reverse proxy 並設定 `ANTHROPIC_BASE_URL` 與 phantom token[^credential-injection]。注意**不要**在此使用 `env_credentials`，否則真憑證會進入環境[^credential-injection]。

### 4.2 命令層：啟用命令中介，拒絕 bash 取得網路與憑證

```json
{
  "extends": "my-agent",
  "command_policies": {
    "commands": {
      "git": {
        "sandbox": {
          "fs_read": ["."],
          "fs_write": ["."],
          "environment": { "allow_vars": ["PATH", "HOME", "LANG", "LC_*"] }
        }
      },
      "curl": {
        "from": {
          "session": "deny"
        }
      },
      "*": {
        "sandbox": {
          "fs_read": ["."],
          "environment": { "allow_vars": ["PATH", "LANG", "LC_*"] }
        }
      }
    }
  }
}
```

- `commands."*"` 使所有 PATH 上的外部命令都進入命令中介流程，各自在最小沙箱執行，且未宣告 `network`、未宣告 `credentials`、未列出 `NONO_*` 環境，因此無法連網也拿不到 session 的 proxy token[^tool-sandbox][^nep-0002]。
- 若明確要讓某工具呼叫特定 API，可在該命令的政策中加 `credentials: [{ "name": "...", "endpoint_policy": {...} }]`，但只套用於該命令的執行期間，且仍需端點規則[^credential-injection]。
- 記得避免使用 `allow_direct_exec_bypass`、`allow_writable_executables` 等逃生口，否則會繞過 shim 控制[^tool-sandbox]。

### 4.3 若要允許特定子命令，用 `from` / `can_use` 精細分權

命令政策支援 `from`（依呼叫者區分）與 `can_use`（允許呼叫的其他命令）[^tool-sandbox]。例如可只允許某個腳本命令呼叫另一個工具，而禁止 session 直接啟動它；中介邊界以呼叫者身分與政策邊緣決定，而非靠指令名稱猜測[^tool-sandbox][^nep-0002]。

## 5. 這個區分的邊界與限制

### 5.1 沒有啟用命令中介時，session 內的子行程與 agent 共用同一沙箱

nono 的 session sandbox 是以行程樹為單位繼承能力[^security-model]；在此模式下，agent 啟動的 `bash` / `curl` 子行程與 agent 主行程位於同一個沙箱，會共享環境變數與網路授權。Proxy 產生 256-bit 的 session token 並透過 `NONO_PROXY_TOKEN` 環境變數傳給子行程，proxy 只驗證此 token，並未以行程身分（例如「是否為 agent 主行程」）區分請求來源[^credential-injection][^networking][^security-model]。

因此僅設定 proxy 憑證**不足以**阻止 agent 用 bash 呼叫 LLM API；必須同時啟用命令中介（`command_policies`），並明確讓 `bash`、`curl`（或以 `commands."*"` 萬用字元）成為政策控制命令，強制該工具呼叫進入獨立 command sandbox。若某命令未被列入政策條目，它仍會以 session 沙箱能力執行（例如文件所述：`/usr/bin/tool` runs with session sandbox capabilities, not the command sandbox's capabilities），此時仍可觸及 session proxy[^tool-sandbox][^nep-0002]。

### 5.2 `endpoint_policy` 是端點層限制，不是行程身分驗證

Session 層的 `--allow-endpoint` 與命令層的 `endpoint_policy` 限制的是「允許哪些 method + path」[^credential-injection][^networking]；它能縮小被濫用時的可用面，但無法單獨回答「誰在呼叫」。要區分呼叫者仍需命令中介。

### 5.3 環境變數注入模式會破壞此區分

使用 `env_credentials` / `--env-credential` 時，真憑證在套用沙箱前載入並以環境變數注入，子行程直接可見；即使啟用命令中介，若命令政策允許 `OPENAI_API_KEY` 等變數通過（例如 `allow_vars` 包含它或 `export_env` 匯出），bash 仍可取得真憑證[^credential-injection][^nep-0002]。文件建議此模式僅在無法使用 proxy 時採用（例如 WSL2 預設阻擋 proxy 注入）[^credential-injection]。

### 5.4 命令中介是命令名稱 + 政策比對，不是內容偵測

nono 不會檢查 HTTP body 是否為 LLM API 請求；它只管「這個命令在什麼沙箱、能不能連網、能不能拿到憑證」[^tool-sandbox][^security-model]。因此若要精確限制「哪些工具可以呼叫 LLM API」，應以命令政策與端點政策表達意圖，而不是期待 nono 解析請求語意。

### 5.5 信任前提

整個模型假設 supervisor/broker 是受信任的（它位於所有命令沙箱之外、以呼叫使用者的主機權限執行，屬於 nono 受信任運算基礎），而 agent 與工具輸入不被信任去選擇政策；profile 與 command policy 被視為受信任設定[^security-model]。這代表本清單中的安全保證以「政策檔本身未被篡改」為前提；若要保護政策與技能檔本身，需搭配 trust policy 與 Sigstore 簽章機制（詳見 `01024_nono-agent-config-skill-handling.md`）。

## 6. 總結對照表

| 機制 | 解決的問題 | Session 的 LLM 呼叫 | 命令（bash）的 LLM 呼叫 |
|------|------------|--------------------|-------------------------|
| Proxy 憑證注入 | 真憑證不進沙箱、不可從環境或記憶體讀取 | 可（透過本機 reverse proxy + phantom token） | 若無明確授權則不可 |
| Session token | 阻止其他本機行程使用 proxy | 使用 session token | 命令沙箱有專屬 proxy 與新憑證，不繼承 session token 與路由 |
| 命令中介（`command_policies`） | 以工具呼叫為能力邊界，命令不繼承 session 授權 | 不適用（session 本身） | 於全新命令沙箱執行，預設無網路、無憑證 |
| `endpoint_policy` | 限制可用的 HTTP method/path | 可限制 | 命令層憑證授權強制要求 |
| `environment.allow_vars` | 過濾傳入命令的環境變數 | 不適用 | 需明確列出才會傳入，`NONO_*` 為保留名稱 |

## 參考資料

[^credential-injection]: nolabs-ai. (n.d.). Credential injection. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/credential-injection.mdx

[^networking]: nolabs-ai. (n.d.). Networking. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/networking.mdx

[^tool-sandbox]: nolabs-ai. (n.d.). Tool sandbox. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/tool-sandbox.mdx

[^security-model]: nolabs-ai. (n.d.). Security model. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/internals/security-model.mdx

[^nep-0002]: nolabs-ai. (n.d.). NEP-0002: Tool Sandbox invocation-scoped filesystem approvals. nono NEPs. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/neps/0002-invocation-scoped-commands.md
