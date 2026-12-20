# nono 的「命令中介」是如何實現的？PATH shim、Supervisor 與 harness 相容性

## 摘要

nono（`nolabs-ai/nono`）的**命令中介（command mediation）不是靠 system call 層級來區分「Agent 本身的 system call」與「Agent 用 bash 產生的 system call」**。Linux 的 Landlock/seccomp 與 macOS 的 Seatbelt 只負責強制沙箱能力邊界，本身不帶有「這個 syscall 是 Agent 主行程發的還是 bash 子行程發的」這種語意。nono 實際上用的是**PATH 前置 shim 的行程攔截架構**：

1. 啟用命令中介時，supervisor 在私有執行期目錄建立 `shims/`，把 nono 自己這個執行檔以 hard link 形式複製成每個受政策控制命令的名稱（例如 `shims/git`、`shims/curl`），並把 `shim_dir` 前置到 session 的 `PATH`[^tool-sandbox][^shim-mod]。
2. 當任何行程（包括 bash）以命令名稱解析 PATH 時，會先找到 shim；shim 啟動後辨識自身位於 `nono-tool-sandbox-*/shims/`，透過 Unix socket 把 `command`、`argv`、`env`、`cwd`、是否為 TTY 等資訊送給沙箱外的 supervisor，並以 fd 傳遞 stdio[^shim-rs][^protocol]。
3. supervisor 驗證 shim 身分與連線憑證、透過**行程祖先鏈（Linux 另用 per-command cgroup；macOS 用 POSIX session）**判定呼叫者是 session 還是另一個受中介命令、依 `from` / `can_use` 政策邊緣選擇沙箱規則，最後在**全新的 command sandbox** 中啟動真正的執行檔（Linux 以 `O_RDONLY|O_NOFOLLOW` 開啟並驗證 dev/ino/size/mtime/SHA-256，再透過 `/proc/self/fd/<fd>` exec；macOS 驗證後以路徑 execve）[^tool-sandbox][^shim-mod][^linux-launch]。
4. 因為攔截點是「PATH 解析出來的可執行檔」，而不是 syscall 層級的 execve 監聽，所以**一般 harness（Claude Code、Codex 等）不需要為命令中介撰寫專屬 adapter**：只要它用正常 PATH 查找來跑 shell 命令，就會透明命中 shim；官方文件也沒有任何 harness/adapter 修改步驟[^tool-sandbox]。但這個設計有明確邊界：以**絕對路徑**直接執行、shell builtin／alias／function、啟動後才加進 PATH 的命令，或 harness 自己重設 PATH 的情況，都可能繞過或漏掉中介，需要用政策（`deny_direct_exec_bypass`、明確列出命令、`executable_dirs` 等）處理[^tool-sandbox][^nep-0002]。

換言之：nono 區分「Agent 自己的 LLM API 呼叫」與「Agent 用 bash 呼叫 LLM API」，不是用 syscall 歸屬，而是用**「這個執行檔有沒有經過 shim 進入 command sandbox」**，再加上**session sandbox 與 command sandbox 的能力隔離（網路、憑證、環境、檔案）**來達成。harness 本身不需客製化命令中介 adapter；需要客製化的是**政策設定**（哪些命令列入 `commands`、command sandbox 給不給網路與憑證）以及**憑證 proxy 的相容性**（代理程式是否支援 `*_BASE_URL` 環境變數等）。

## 1. 先釐清：為什麼 syscall 層級做不到

使用者的直覺是正確的：**單看 system call，無法知道某個 `connect()` 或 `execve()` 是「Agent 自己」發的，還是「Agent 叫 bash 去做的」**。nono 的沙箱實作確實使用核心強制機制[^security-model]：

- Linux：Landlock + seccomp（含 seccomp-notify）
- macOS：Seatbelt

但這些機制處理的是**能力（capability）**，例如路徑讀寫、是否能連網、是否能 exec；它們不提供「行程角色」的語意判斷。nono 的安全模型文件也明言，nono 提供的是精細的能力控制，而不是建立新的核心邊界[^security-model]。

nono 因此把邊界定義在兩個沙箱層次[^security-model]：

> "The initial workload runs in the **session sandbox**. A policy-controlled command runs in a fresh **command sandbox**, whose policy may contain its own filesystem and network policies, environment rules, credentials, and resource limits."

其中的關鍵是：**command sandbox 內的命令是重新啟動的**，而不是在原本的 session 行程樹中直接 fork 後套用不同能力。要讓這個「重新啟動」發生，必須在 exec 發生前攔截到命令呼叫——nono 選擇的攔截方式是 PATH shim，而不是 system call hook。

## 2. 實作機制總覽

### 2.1 Shim 目錄與硬連結

根據 `crates/nono-cli/src/tool-sandbox/` 的原始碼分析，命令中介的初始化包含以下步驟[^shim-mod]：

1. 在暫存目錄建立私有執行期目錄，名稱格式為 `nono-tool-sandbox-<pid>-<timestamp>-<nonce>`。
2. 在執行期目錄下建立 `shims/` 子目錄，權限設為 `0o500`。
3. 以 hard link 把 nono 執行檔連結進 `shims/`，先建立一個 `nono-shim-src`，再為每個政策控制命令建立同名 hard link（例如 `shims/git`、`shims/curl`）。
4. 透過 `build_session_path()` 把 `PATH` 改為 `<shim_dir>:<original_PATH>`。

執行期目錄結構如下[^shim-rs]：

```mermaid
flowchart TD
    R["/tmp/nono-tool-sandbox-&lt;id&gt;/"] --> S["shims/（權限 0500）"]
    R --> U["supervisor.sock"]
    R --> U2["url.sock"]
    S --> G["git（指向 nono 執行檔的 hard link）"]
    S --> C["curl（指向 nono 執行檔的 hard link）"]
    S --> O["open（URL-open shim）"]
```

需要注意：shim 不是 shell wrapper 腳本，也不是指向某個 wrapper 的 symlink，而是**實際的 nono 執行檔副本（hard link）**；之所以能這麼做，是因為 session sandbox 的 exec 授權以檔案身分（dev/inode 或內容）綁定，只有已知的 nono 執行檔能通過 exec gate[^tool-sandbox][^shim-mod]。

### 2.2 Shim 如何辨識自己並找到 supervisor

`crates/nono-cli/src/tool-sandbox/shim.rs` 的設計是**不依賴環境變數**，而是從 `std::env::current_exe()` 推導[^shim-rs]：

- 檢查執行檔的父目錄名稱是否為 `shims`；
- 檢查祖父目錄名稱是否以 `nono-tool-sandbox-` 開頭；
- 兩者皆符合才視為 shim；否則回傳 `None`，走正常 nono 執行路徑。

找到執行期目錄後，一般命令的 shim 連線到 `<runtime_dir>/supervisor.sock`；名為 `open` 的 URL-open shim 則連線到 `<runtime_dir>/url.sock`[^shim-rs]。

### 2.3 Shim 與 Supervisor 的協議

`crates/nono-cli/src/tool-sandbox/protocol.rs` 與 `mod.rs` 顯示的請求流程如下[^protocol][^shim-mod]：

```mermaid
sequenceDiagram
    participant B as bash（session sandbox）
    participant S as shim（nono 執行檔，路徑 shims/git）
    participant P as supervisor（沙箱外，Capability Broker）
    B->>S: PATH 解析 git → 執行 shims/git
    S->>P: 連線 supervisor.sock
    S->>P: 傳送 shim 執行檔 fd（身分驗證）
    S->>P: ToolSandboxShimRequest {command, argv, env, cwd, stdio_tty}
    P-->>S: ACK
    S->>P: 以 SCM_RIGHTS 傳送 stdin/stdout/stderr fd
    P->>P: 驗證 + 解析呼叫者 + 選擇政策 + 建立 launch spec
    P->>P: 在全新 command sandbox 啟動真正的 /usr/bin/git
    P-->>S: ToolSandboxShimResponse {exit_code, error, captured_stdout}
    S-->>B: 以相同 exit code 結束
```

請求結構約為[^protocol]：

```rust
struct ToolSandboxShimRequest {
    command: String,      // shim 檔名，例如 "git"
    argv: Vec<Vec<u8>>,   // 完整 argv
    env: Vec<Vec<u8>>,    // 完整環境變數（KEY=VALUE）
    cwd: Vec<u8>,         // 目前工作目錄
    stdio_tty: [bool; 3], // stdin/stdout/stderr 是否為 TTY
}
```

對應的回應包含 `exit_code`、錯誤原因與捕獲輸出；supervisor 以 Unix domain socket 的長度前綴 JSON 訊框通訊，並以 `SCM_RIGHTS` 傳遞檔案描述符[^protocol][^shim-mod]。

### 2.4 Supervisor 如何驗證與啟動真正的命令

Supervisor 是沙箱外的 nono 行程，文件稱其為 **Capability Broker**，位於所有 command sandbox 之外並以呼叫使用者的主機權限執行，屬於 nono 的受信任運算基礎[^security-model]。收到 shim 請求後，它會[^tool-sandbox][^shim-mod]：

1. **驗證連線**：使用 peer credentials 與 shim 執行檔 fd 的 inode 比對，確認連線者確實是授權的 shim。
2. **解析呼叫者**：走行程祖先鏈到 session 根行程；對 daemon 斷鏈情況，Linux 讀取 per-command cgroup、macOS 用 POSIX session 或 `daemon_pid_source` 輔助判定[^tool-sandbox][^shim-mod]。
3. **選擇有效政策**：依呼叫者是 `Session` 或某個 `Command`，決定使用 `commands.<name>.sandbox`、`from.session` 或 `from.<caller>`（且需通過 `can_use` 邊緣）；intercept 規則可覆蓋為特定 action（passthrough / respond / capture / capture_credential / approve / exec）[^tool-sandbox]。
4. **建立子行程啟動規格**：包含 `real_binary` 的正規化路徑、期望的 dev/ino/size/mtime/SHA-256、argv、過濾後的 env、stdio 模式、`caps`（檔案、網路、Unix socket 等）、`allowed_exec_paths` 與 `exec_paths`[^shim-mod][^protocol]。
5. **在全新 command sandbox 啟動**：Linux 以 `O_RDONLY|O_NOFOLLOW` 開啟真正的執行檔、檢查 dev/ino/size/mtime/SHA-256，再以 `/proc/self/fd/<fd>` 執行，並在 `pre_exec` 套用 Landlock exec gate + seccomp[^shim-mod][^linux-launch]；macOS 先驗證釘選檔案，再以 `execve()` 路徑執行[^tool-sandbox]。

Command sandbox 從**最小執行期基線**開始，不繼承 session sandbox 的 `--allow`、CWD 存取、廣泛 profile groups、原始憑證路徑或網路政策；若命令政策的網路政策包含 `network.allow_domain`，它會得到自己專屬的 loopback proxy 與新 proxy 憑證，且不繼承 session 的較大網域白名單（但 session 的網域拒絕仍適用）[^tool-sandbox]。

### 2.5 為什麼不是 syscall 攔截

nono 確實有 seccomp-notify，但公開文件描述它的執行期攔截是用在 **trust 驗證的 `openat()`** 上（符合 `includes` 的檔案開啟時驗證簽章），而不是用來判斷 execve 的呼叫者是誰[^trust]。命令中介的攔截點是「PATH 前綴 + shim」，Linux 的 kernel sandbox 只是在 shim 請求後、真正啟動命令時負責強制 command sandbox 能力[^tool-sandbox][^shim-mod]。

## 3. 這樣如何區分「Agent 本身」與「Agent 用 bash」？

答案是：**它不是按行程角色區分，而是按「執行檔是否經由 shim 進入 command sandbox」以及「command sandbox 的政策是否授予網路與憑證」區分。** 具體拆解如下。

### 3.1 Agent 本身的 LLM API 呼叫（session sandbox）

Agent 主行程（例如 `claude`、`codex` 本身）是 session 的初始工作負載，直接跑在 **session sandbox** 中。它的 HTTP client 直接在行程內發起連線，使用 session 的網路政策（通常是 ProxyOnly，只連得到本機 proxy port）；如果用 proxy 式憑證注入，環境中只有指向本機 reverse proxy 的 `ANTHROPIC_BASE_URL` / `OPENAI_BASE_URL` 與 phantom token[^credential-injection][^networking][^security-model]。

### 3.2 Agent 用 bash 呼叫 LLM API（command sandbox）

當 agent 透過 Bash 工具跑例如 `curl https://api.anthropic.com/...`：

- 若 `curl` 是 `command_policies.commands` 的政策條目，bash 的 PATH 解析會先找到 `shims/curl`，shim 請求 supervisor，supervisor 啟動真正的 `/usr/bin/curl` 到**全新的 command sandbox**[^tool-sandbox][^shim-mod]。
- 該 command sandbox 不繼承 session 的網路政策與憑證路由；若未明確授予 `network` 與 `credentials`，curl 無法連上 LLM API 或 proxy，也拿不到 phantom token[^tool-sandbox]。
- 若 `curl` 不是政策條目，bash 直接執行 PATH 上的真 `/usr/bin/curl`，它仍留在 session sandbox 中，會繼承 session 的網路與環境；此時就無法阻止它使用 session 的 proxy[^tool-sandbox]。因此若要讓「bash call LLM API 不允許」成立，必須把 `curl`、`wget` 等相關命令列入政策，或使用 NEP-0002 描述的 `commands."*"` 萬用字元（若所用版本支援），讓未列出的外部命令也進入同一條政策與核准路徑[^nep-0002]。

### 3.3 呼叫者溯源與 `from` / `can_use`

Supervisor 會走行程祖先鏈來判定呼叫者，但這是在**受中介命令之間**區分「由 session 直接呼叫」與「由另一個受中介命令呼叫」[^tool-sandbox][^shim-mod]：

- 若 `curl` 的呼叫鏈是 agent → bash → shim，而 bash 本身不是受中介命令，祖先鏈一路走到 session 根行程，呼叫者被歸為 `Session`，使用 `commands.curl.sandbox`（或 `from.session`）。
- 若 `bash` 本身被列為政策控制命令，且它的 command sandbox 有 `can_use: ["curl"]`，而 `curl` 有 `from.bash` 政策，則 curl 以 `Caller::Command { command: "bash" }` 取得 `from.bash` 的沙箱規則[^tool-sandbox][^nep-0002]。
- 無法確認呼叫者時，不會匯出任何環境變數；daemon 斷鏈在缺少 cgroup 或 `daemon_pid_source` 時會被拒絕[^tool-sandbox][^nep-0002]。

因此，**bash 本身是否需要政策條目，取決於你想要多細的分權**：不把 bash 列入政策也能讓其子命令經由 PATH shim 被中介（呼叫者歸為 session）；但若要針對「bash 呼叫」設定不同於「session 直接呼叫」的規則，或要限制 bash 可呼叫哪些命令，就需要把 bash 也納入政策並設定 `can_use` / `from` 邊緣[^tool-sandbox][^nep-0002]。

## 4. 絕對路徑與其他繞過情境

PATH shim 的設計意味著「用命令名稱走 PATH」才會被攔截。文件明講：

> "Policy-controlled commands are meant to be reached through shims. A direct path like `/usr/bin/ssh` is denied unless explicitly configured."[^tool-sandbox]

`deny_direct_exec_bypass` 欄位用來列出「不得繞過 shim 控制的絕對路徑」；錯誤碼 `command policy direct exec bypass denied` 表示某個政策控制命令被以絕對路徑而非 shim 呼叫[^tool-sandbox]。`allow_direct_exec_bypass` 則是相容性逃生口，且有以下限制[^tool-sandbox]：

- 透過 PATH 呼叫仍走命令中介；
- 以 `/usr/bin/tool` 直接執行會得到 session sandbox 能力，而不是 command sandbox 能力；
- 只設 deny 的命令永遠不適用；
- 使用憑證的命令還必須設 `allow_direct_exec_bypass_with_credentials: true`。

至於這個拒絕在核心層如何對**後代行程**生效（例如 bash 直接 exec `/usr/bin/ssh`），依 `platform/linux.rs` 原始碼分析，答案是兩層核心閘門[^linux-launch]：

- **Outer（session）Landlock execute 閘門**：`build_outer_exec_files` 建立 session sandbox 的 execute 允許清單時，會納入所有 shim、`nono-shim-src`、`allow_direct_exec_bypass` 路徑、未受控的初始程式與 `executable_dirs` 中的非受控執行檔；而 `controlled_exec_ids` 計算出的受控與 deny-only binary 身分（dev/ino）會被明確排除。換言之，受政策控制命令（如 `/usr/bin/ssh`）的真實執行檔**不會**被授予 session 的 `AccessFs::Execute`，後代行程以絕對路徑 exec 時，Landlock 於核心層拒絕（kernel 回傳 `EPERM` 或動態連結器缺失時的 `ENOENT`）[^linux-launch]。
- **初始命令身分閘門**：`validate_initial_exec` 與 `check_exec_gate` 在啟動時以 binary 身分（dev/ino）檢查初始程式；裸命令名若在 `shims_by_command` 中則允許走 shim，落在 `allow_direct_exec_bypass` 的 inode 則放行，其餘受控或 deny-only binary 直接以 `BlockedCommand` 拒絕，錯誤訊息為 `command policy direct exec bypass denied for policy-controlled command '<name>'`。此閘門僅適用於初始程式，後代行程靠上述 outer exec 閘門與 shim 流程[^linux-launch][^shim-mod]。
- **macOS 差異**：Seatbelt 的 `process-exec*` 與可讀路徑綁定（可執行的前提是可讀）；若受控 binary 仍位於可讀目錄（例如 `/usr/bin` 已被讀取授權），單靠檔案讀取授權無法排除它，需依賴 tool-sandbox 提供的額外 exec 限制與 shim 政策[^macos-sandbox]。

另外要區分**舊版「命令封鎖」**與命令中介：`--block-command`、`add_deny_commands` 等是僅在啟動時檢查頂層程式 argv 的名稱封鎖，不具核心強制力、子行程可直接繞過，已於 v0.33.0 標記為 deprecated，文件建議改用檔案權限、網路與命令政策[^command-blocking-deprecation]。

若 threat model 要求阻止絕對路徑繞過，應明確配置 `deny_direct_exec_bypass`、避免使用 `allow_direct_exec_bypass`，並在部署版本上實測確認行為（相關行為以實際版本原始碼與測試為準）[^tool-sandbox][^linux-launch]。

其他已知邊界與限制：

- **Shell wrapper 不影響中介**：`sh -c 'git ls-remote ...'` 仍會透過 shim 前綴的 PATH 命中同一個 `git` 政策[^tool-sandbox]。
- **Shell builtin、alias、function 與啟動後新增到 PATH 的命令**不在 NEP-0002 的萬用字元中介涵蓋範圍；路徑或身分與啟動時清單不符的命令會被拒絕[^nep-0002]。
- **直接 exec 的 bypass**：`allow_direct_exec_bypass` 會讓命令以 session 能力執行，等於繞過 command sandbox 的限制[^tool-sandbox]。
- **路徑可寫風險**：supervisor 會過濾「沙箱可寫」的 PATH 項目，避免代理程式植入特洛伊執行檔；`writable_path_dirs()` 等在 `crates/nono/src/broker_path.rs` 實作[^security-model][^broker-path]。
- **初始命令身分閘門**：`validate_initial_exec` 會檢查初始程式的名稱或 inode 是否屬於 shim 或 `allow_direct_exec_bypass`；直接執行受控 binary 會被拒絕[^shim-mod]。

## 5. 這是否代表需要針對 harness 客製化的 adapter 層？

**針對命令中介本身：不需要。** 原因如下：

1. 攔截發生在 PATH 解析層，而不是 harness 的 API 層；任何透過 shell 或 `execvp` 依 PATH 尋找命令的 harness 都會透明命中 shim[^shim-mod][^tool-sandbox]。
2. 官方 tool-sandbox 文件沒有提到任何 harness、adapter 或修改代理程式程式碼的需求；它描述的是 `nono run --profile ... -- <command>` 這種「整包在 nono 下執行」的模式[^tool-sandbox]。
3. 命令的環境變數過濾、憑證 proxy、檔案授權都由 nono 的 supervisor 與 profile 控制，harness 只看到一般的 PATH 與環境變數[^tool-sandbox][^credential-injection]。

**但 harness 相容性仍可能在以下層面需要「整合工作」（不是命令中介 adapter）**：

| 面向 | 是否需要 harness 調整 | 說明 |
|------|----------------------|------|
| 命令中介（PATH shim） | 不需要 | shell / PATH 解析路徑透明命中；harness 不改程式碼[^tool-sandbox] |
| Proxy 憑證注入 | 需確認 SDK 支援 `*_BASE_URL` | 文件指出 OpenAI/Anthropic SDK 等會遵循 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL`；不支援的 harness（或自訂 provider）需手動指定 base URL 或改用其他注入方式[^credential-injection] |
| 代理程式設定目錄 | 需要 profile 授權 | 例如 `~/.claude`、`~/.codex` 的讀寫授權；不同 harness 目錄不同，官方以 pack policy 提供[^profiles-groups][^claude-policy] |
| 技能／hook／plugin／settings | 需要 pack wiring | 不同 harness 的設定格式與安裝點不同，由 `package.json` 的 `wiring`（`write_file`/`symlink`/`json_merge`）處理[^managing-packs] |
| 絕對路徑執行的命令 | 需要政策調整，或檢查 harness 行為 | harness 若硬編碼 `/usr/bin/xxx` 會繞過 shim，需用 `deny_direct_exec_bypass` 或 `allow_direct_exec_bypass` 等政策處理[^tool-sandbox] |
| Shell builtin／alias／function | 不在命令中介範圍 | 這些不是外部執行檔，不會經 shim；若需限制其影響，需靠 session sandbox 能力[^nep-0002] |

另外，官方為 Claude Code、Codex 等提供的 pack 確實在 harness 端安裝了 plugin、skill 與 hook（例如用 `PostToolUseFailure` hook 提示 `nono why`、用 `nono-sandbox` skill 教 agent 診斷沙箱拒絕）[^claude-client][^managing-packs]。但這些是**診斷與 UX 整合**，不是命令中介的實作前提；沒有這些 pack，`nono run` 仍能透過 PATH shim 中介命令[^tool-sandbox][^managing-packs]。

## 6. 具體流程示意：LLM API 憑證的兩個情境

```mermaid
flowchart TD
    A[Agent 主行程<br/>session sandbox] -->|HTTPS 直接連線<br/>OPENAI_BASE_URL 指向本機 proxy<br/>附 phantom token| P[nono reverse proxy<br/>位於 supervisor 行程]
    P -->|注入真實 Authorization<br/>TLS 送往上游| API[LLM API]
    A -->|Bash 工具：執行 curl| B[bash<br/>PATH 解析到 shims/curl]
    B -->|Unix socket + shim fd| S[nono supervisor]
    S -->|驗證、呼叫者溯源、選 policy<br/>全新 command sandbox| C[真正的 /usr/bin/curl<br/>無 session 網路與憑證]
    C -.->|預設無法連線到 LLM API 或 session proxy| API
```

- 上半部是 Agent 本身行程內發出的 LLM API 呼叫：走 session sandbox 的 proxy 與 phantom token。
- 下半部是 bash 發起的 `curl`：經 PATH shim 進入 command sandbox；除非該命令政策明確授予網路與憑證，否則無法連到 LLM API。
- 如果 `curl` 沒有被列入 `command_policies.commands`，它會在 session sandbox 內執行（走下半部但沒有 shim），此時就無法區分——這是政策設定必須涵蓋的關鍵點。

## 7. 結論

- nono 的命令中介實作是 **PATH 前綴 shim（hard link 的 nono 執行檔）+ Unix socket Capability Broker + 行程祖先／cgroup／POSIX session 呼叫者溯源 + 每次呼叫重新啟動的 command sandbox**，不是 syscall 層級的行程角色判斷[^shim-mod][^shim-rs][^tool-sandbox]。
- 因此 syscall 層級確實無法直接區分「Agent 自己的 syscall」與「bash 子行程的 syscall」；nono 的區分來自「是否經過 shim 進入 command sandbox」與「command sandbox 的政策內容」[^tool-sandbox]。
- 命令中介本身**不需要 harness 專屬 adapter**；但 proxy 憑證注入需要 harness/SDK 支援 `*_BASE_URL`，而設定目錄授權、技能與 hook 安裝則透過各 harness 的 pack wiring 處理[^credential-injection][^managing-packs]。
- 若要真正阻止 bash 發起的 LLM API 呼叫，必須確認所有可能被使用的命令（例如 `curl`、`wget`、語言 runtime 的 HTTP client 等）都在 `command_policies.commands` 內（或使用版本支援的 `commands."*"`），且 command sandbox 沒有被授予網路或憑證；任何未列出的命令仍可能在 session sandbox 能力下執行[^tool-sandbox][^nep-0002]。

## 參考資料

[^tool-sandbox]: nolabs-ai. (n.d.). Tool sandbox. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/tool-sandbox.mdx

[^security-model]: nolabs-ai. (n.d.). Security model. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/internals/security-model.mdx

[^nep-0002]: nolabs-ai. (n.d.). NEP-0002: Tool Sandbox invocation-scoped filesystem approvals. nono NEPs. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/neps/0002-invocation-scoped-commands.md

[^shim-mod]: nolabs-ai. (n.d.). crates/nono-cli/src/tool-sandbox/mod.rs. nono source code. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/crates/nono-cli/src/tool-sandbox/mod.rs

[^shim-rs]: nolabs-ai. (n.d.). crates/nono-cli/src/tool-sandbox/shim.rs. nono source code. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/crates/nono-cli/src/tool-sandbox/shim.rs

[^protocol]: nolabs-ai. (n.d.). crates/nono-cli/src/tool-sandbox/protocol.rs. nono source code. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/crates/nono-cli/src/tool-sandbox/protocol.rs

[^linux-launch]: nolabs-ai. (n.d.). crates/nono-cli/src/tool-sandbox/platform/linux.rs. nono source code. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/crates/nono-cli/src/tool-sandbox/platform/linux.rs

[^broker-path]: nolabs-ai. (n.d.). crates/nono/src/broker_path.rs. nono source code. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/crates/nono/src/broker_path.rs

[^credential-injection]: nolabs-ai. (n.d.). Credential injection. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/credential-injection.mdx

[^networking]: nolabs-ai. (n.d.). Networking. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/networking.mdx

[^trust]: nolabs-ai. (n.d.). Trust & attestation. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/trust.mdx

[^profiles-groups]: nolabs-ai. (n.d.). Profiles and groups. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/profiles-groups.mdx

[^managing-packs]: nolabs-ai. (n.d.). Managing packs. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/features/managing-packs.mdx

[^claude-client]: nolabs-ai. (n.d.). Claude Code. nono documentation. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/docs/cli/clients/claude.mdx

[^claude-policy]: nolabs-ai. (n.d.). Claude pack policy.json. nono-packs. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono-packs/blob/main/claude/policy.json

[^macos-sandbox]: nolabs-ai. (n.d.). crates/nono/src/sandbox/macos.rs. nono source code. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/crates/nono/src/sandbox/macos.rs

[^command-blocking-deprecation]: nolabs-ai. (n.d.). crates/nono-cli/src/command_blocking_deprecation.rs. nono source code. Retrieved 2026-12-19, from https://github.com/nolabs-ai/nono/blob/main/crates/nono-cli/src/command_blocking_deprecation.rs
