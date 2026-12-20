# nono（nolabs-ai/nono）的隔離模型與安全性保證

## 摘要

nono 是一個以 Rust 實作的 AI agent 執行期安全工具，主打「核心強制（kernel-enforced）」的能力沙盒，用來限制 agent 及其工具、憑證、技能與指令檔的權限[^readme][^repo]。它的隔離模型刻意不是 VM、microVM 或硬體邊界，而是**能力模型（capability model）**：針對每個被執行的程序及其子程序，明確授權檔案、網路、環境變數、憑證與命令呼叫範圍[^secmodel]。安全性保證主要來自 Linux 的 Landlock 與 seccomp、macOS 的 Seatbelt，搭配位於沙盒外的受信任 supervisor、fail-closed 設計、不可逆的核心限制、記憶體安全的 Rust 實作，以及代理層的憑證隔離與網路過濾[^secmodel][^overview]。官方文件同時明確列出多項限制：非防逃脫沙盒、尚未達 1.0、審計持久性與外部錨定仍待完成等[^secmodel]。

## 專案概況

| 項目 | 內容 |
|---|---|
| 儲存庫 | `https://github.com/nolabs-ai/nono`[^repo] |
| 組織與背景 | nolabs-ai；由建立 Sigstore 的團隊打造[^readme] |
| 授權 | Apache-2.0[^repo] |
| 語言 | Rust（edition 2024）[^overview] |
| 星數 | 約 5.5k stars、366 forks[^repo] |
| 最新版本 | v0.84.0（2026-12-16 發布）[^overview] |
| 官網 | `https://nono.sh`[^repo] |
| 平台 | macOS、Linux、Windows（透過 WSL2）[^readme] |
| 執行前提 | 單一執行檔、不需 root 或較高權限[^readme] |

## 核心定位：能力模型，而非 VM 模型

官方安全模型文件明確區分兩種沙盒思維[^secmodel]：

- **外圍模型**：container、microVM 提供一個邊界，但一旦進入邊界內，agent 仍可自由存取盒內所有檔案、憑證與程序。
- **nono 的能力模型**：不外加整個盒子的外圍，而是保護 agent「自身執行環境內部」的資產；每個可觸及的檔案、憑證與程序都來自明確授權，未授權者即使共用同一核心也不可觸及。

文件強調這是一個「能力沙盒」，而非 VM：它降低程序與其子程序可用的權限，但不建立獨立的 kernel 或硬體隔離邊界，也不提供獨立的核心[^secmodel]。其安全目標是讓每一次權限授予都「明確、狹窄、可強制執行、可審計」[^secmodel]。

## 隔離架構

nono 採 `fork()` 後分工的架構：父程序留在沙盒外作為**受信任 supervisor**，子程序套用沙盒後執行 agent 或工具[^overview][^secmodel]。

```mermaid
flowchart TD
    U["使用者 / 啟動指令"] --> S["Supervisor（受信任父程序，沙盒外）"]
    S --> B["Capability Broker（解析命令政策）"]
    S --> P["HTTP Proxy（憑證注入、網域過濾、L7 規則）"]
    S --> A["審計記錄與回滾快照"]
    S --> SS["Session Sandbox（agent 本體）"]
    SS -->|"shim 攔截命令"| B
    B --> CS1["Command Sandbox：git（獨立最小權限）"]
    B --> CS2["Command Sandbox：curl（獨立最小權限）"]
    B --> CS3["Command Sandbox：kubectl（獨立最小權限）"]
    CS1 -.->|"chained command（can_use / from）"| B
    P --> NET["上游服務（TLS）"]
```

### Supervisor 與 Capability Broker

- supervisor 是受信任且刻意位於沙盒外的元件，以呼叫者的主機權限執行，負責解析命令政策、啟動命令沙盒、中介核准、代理存取、憑證與審計[^secmodel][^overview]。
- 當命令中介啟用時，agent 呼叫命令（如 `git`、`kubectl`、`curl`）會先經過 shim，將呼叫與呼叫者身分送到 supervisor（即 Capability Broker），由 supervisor 解析政策後在「全新的命令沙盒」中啟動該工具[^overview]。
- 命令可鏈式呼叫其他命令（例如 `git` 呼叫 `ssh`），每個被呼叫端都會取得自己獨立的命令沙盒政策[^overview]。

### Session Sandbox 與 Command Sandbox

| 面向 | Session Sandbox | Command Sandbox |
|---|---|---|
| 範圍 | 初始 agent 程序 | 每一次個別工具呼叫 |
| 繼承 | 由 profile 授予 | 從最小執行基線開始，**不繼承** session 授予 |
| 邊界 | agent 層級 | 逐工具、微邊界 |
| 範例 | `claude` 可讀取專案目錄 | `git`、`curl` 各獲得彼此獨立的檔案／網路／憑證授權 |

官方將「工具呼叫」視為主要能力邊界：建置工具與部署工具不應僅因同一個 agent 呼叫就共享權限[^overview][^secmodel]。

## 提供哪些隔離

### 1. 工具隔離

每個工具在各自短暫存在的沙盒中執行，可明確控制[^readme][^overview]：

- 檔案系統讀寫（可細至目錄或單一檔案）
- 網路（網域允許清單、連接埠規則、L7 過濾）
- 環境變數（精確名稱、前綴萬用字元如 `AWS_*`、或 `*`）
- 憑證（可使用哪些具名憑證）
- 命令列參數中介（可拒絕、核准或改寫 argv）
- 命令鏈（哪些工具可呼叫哪些工具）
- 資源限制（Linux 上以 cgroups 限制記憶體與程序數）

### 2. 憑證隔離

- **代理注入（建議模式）**：API 金鑰存於系統金鑰庫，agent 只看到本機反向代理 URL（例如 `OPENAI_BASE_URL=http://127.0.0.1:<port>/openai`），金鑰不會進入沙盒、也不是環境變數；代理在轉送上游時才注入 `Authorization` 標頭[^secmodel][^readme]。
- **Phantom tokens**：用於 OAuth 流程，沙盒程序取得的是在代理 session 外無意義的 token[^readme]。
- 憑證在 supervisor 記憶體中以 `Zeroizing<String>` 保存，子程序位於不同程序、無共享記憶體且無法 `ptrace`[^secmodel]。

### 3. 網路隔離

- 使用 `--network-profile` 或 `--allow-domain` 時，supervisor 內啟動 HTTP 代理，子程序僅能連線 `localhost:<port>`[^secmodel]。
- 代理提供 CONNECT 隧道（網域允許清單，支援路徑樣式）、反向代理（憑證注入）、外部代理（企業代理穿透）等模式[^readme][^secmodel]。
- **L7 過濾**：可依 HTTP 方法與路徑設定 deny/approve/allow 端點政策[^readme]。
- **DNS rebinding 防護**：代理自行解析 DNS，並在連線前檢查所有解析出的 IP，封鎖 link-local 位址（如 `169.254.0.0/16`、`fe80::/10`）與雲端 metadata 主機名稱[^secmodel]。
- **硬封鎖**：`--block-net` 下以 seccomp 拒絕 Internet socket 建立與 `io_uring_setup()`[^overview]。
- 每個代理 session 產生 256-bit 隨機 token（`getrandom`），以固定時間比較驗證，防止繞過代理[^secmodel]。

### 4. 供應鏈隔離

以 Sigstore 驗證技能、hooks 與指令檔的來源與完整性；使用者定義信任的發布者，未簽章或被竄改且不在政策內的檔案會被拒絕[^readme]。

### 5. 審計隔離

具可偵測竄改的 session 記錄：對有序事件流建立 Merkle 化完整性結構、可選用金鑰簽署 DSSE/in-toto 證明，以及檔案系統狀態雜湊（前後 Merkle 根）[^readme][^secmodel]。

### 6. 回復隔離

以內容定址的檔案系統快照支援原子回滾，可檢視檔案變更並還原追蹤的檔案[^readme]。

### 7. 可選的命名空間隔離（Linux）

`linux.isolate` / `--isolate` 會在工作負載下建立新的 user、network、IPC、UTS 命名空間，仍位於相同的 Landlock 與 seccomp 政策之下；它移除可達性，而非中介可達性：主機的抽象 socket、netlink 與直接 IP 路由在沙盒內不存在，唯一出口是由 supervisor 提供的 loopback session 代理[^secmodel]。

## 如何提供安全性保證

### 核心強制與不可逆性

- **Linux**：以 Landlock LSM 作為檔案系統與網路存取控制的主要強制機制；權限一旦套用即不可逆、由核心強制執行、並由子程序繼承[^secmodel]。
- **Linux seccomp**：只攔截 `openat` 與 `openat2`，其餘系統呼叫全速通過；檔案開啟額外開銷約 3–10 微秒[^secmodel]。
- **macOS**：透過 `sandbox_init()` 使用 Apple Seatbelt，具備與 Landlock 等效的性質（不可逆、XNU 核心強制、子程序繼承、無使用者空間逃脫機制）[^secmodel]。
- 子程序無法自行移除套用在其身上的核心限制，其後代亦繼承之；只有位於沙盒外的受信任元件能透過受政策控制的途徑授予額外權限[^secmodel]。

### Fail-Closed 設計

官方原則是「**若任何環節出錯，子程序就得不到存取權**」，並在每個決策點皆 fail-closed[^secmodel]：

| 失效情境 | 行為 | 安全性質 |
|---|---|---|
| Supervisor 崩潰 | notification fd 關閉，待處理系統呼叫得到 `ENOSYS`，子程序退回 Landlock | 安全：Landlock 拒絕存取 |
| Supervisor 拒絕請求 | 子程序收到 `EPERM` | 安全：明確拒絕 |
| 受保護根目錄匹配 | 在詢問核准後端前即拒絕 | 安全：保護 nono 內部狀態 |
| 超過速率限制 | 自動拒絕 | 安全：防止洪水攻擊 |
| 路徑正規化失敗 | supervisor 回傳錯誤 | 安全：fail-closed |
| 代理崩潰 | 子程序失去所有網路（僅允許代理埠） | 安全：fail-closed |
| 代理 token 無效／網域不在清單／DNS 解析到拒絕網段／上游 TLS 失敗 | 分別回傳 403、403、403、502 | 安全：不會降級為明文 |

### 受信任的 Supervisor 與最小攻擊面

- supervisor 以記憶體安全的 Rust 撰寫，`unsafe` 僅限於 libc FFI（`openat`、`poll`、seccomp ioctl、`SCM_RIGHTS` fd 傳遞）[^secmodel]。
- 與子程序的 IPC 僅有狹窄通道：核心中介的 seccomp notification fd，以及以長度前綴 JSON 經 `serde` 解析的 Unix socket；子程序無法 `ptrace` 父程序（受 yama `ptrace_scope` 與自身 seccomp 限制），也無共享記憶體、訊號控制通道或注入路徑[^secmodel]。
- supervisor 不以 root 執行、無 `CAP_SYS_ADMIN`、非 setuid；它只是「向下」限制子程序的權限邊界，而非「向上」提權目標——外部攻擊者若已能入侵 supervisor，早已具備同等使用者層級權限[^secmodel]。
- 官方指出即使 supervisor 存在漏洞，影響範圍限於使用者層級程式碼執行，非取得 root 的災難性結果[^secmodel]。

### 主機端中介的安全措施

- **PATH 清理**：在執行主機端 broker（如 `op`、`bw`、`security`、`open`、`git`）前，nono 會移除所有「可被沙盒能力寫入」的 `PATH` 項目，包含目錄本身、父層與符號連結鏈的每一段；無法證明安全者一律丟棄，以防植入惡意二進位檔[^secmodel]。
- **可寫入執行檔偵測與釘選**：除非明確覆寫，會拒絕可被 session 沙盒寫入的執行檔；Linux 能以 fd 啟動已驗證的執行檔，macOS 受 API 限制仍以路徑 `execve()`[^secmodel]。

### 執行模式

- **Supervised（預設）**：`nono run` / `nono shell`，存在未沙盒化的父程序，攻擊面較大，但提供代理、審計與回滾等服務[^overview]。
- **Direct**：`nono wrap`，無父程序，先套用沙盒再 `exec()`，攻擊面最小[^overview]。

## 信任邊界

| 元件 | 信任假設 | 職責 |
|---|---|---|
| 主機核心 | 受信任 | 強制執行 Landlock、seccomp、Seatbelt |
| nono supervisor 與 broker | 受信任 | 解析政策、啟動沙盒、中介核准、代理、憑證、審計 |
| Profile 與命令政策 | 受信任設定 | 決定哪些命令與呼叫路徑取得權限；過寬的政策會產生過寬的沙盒 |
| 被選中的工具程序 | 受限制的工作負載 | 只取得其命令沙盒中的能力，且無須配合政策強制 |
| Agent 與工具輸入 | 不信任其選擇政策 | 可提出請求，但不能直接決定授予哪些能力 |
| Container 或 microVM（使用時） | 可選外層邊界 | 限制 nono、政策、核心或中介被繞過時的影響 |

## 已知限制與缺口

官方文件明確聲明以下限制與未完成事項[^secmodel]：

1. **非防逃脫沙盒**：「結果不是一個防逃脫的沙盒，而是一個用於控制 agent 如何使用工具的實用能力系統」，設計上應與更強隔離組合使用[^secmodel]。
2. **尚未達 1.0**：安全保證尚未穩定，不建議用於生產環境[^secmodel]。
3. **資訊洩漏面**：`stat` 與 `access` 未被 seccomp 攔截，沙盒子程序可列舉檔案結構（存在性、類型、權限），對合作型 agent 可接受，但對對抗性程式碼可能構成偵察途徑[^secmodel]。
4. **審計持久性**：`session.json` 與全域帳本僅於 session 結束時寫入；若 supervisor 或代理在結束前終止，近期事件可能遺失，官方稱抗崩潰審計持久性為未來工作[^secmodel]。
5. **審計完整性上限**：本機雜湊不足以單獨證明歷史完整性；無外部錨定或時間戳時，能改寫 session 檔與帳本的主機攻擊者可偽造自洽歷史；執行檔雜湊在 `exec` 前計算而非來自最終核心載入的 fd，且不涵蓋共享函式庫、直譯器鏈、以參數傳入的腳本與動態載入相依[^secmodel]。
6. **macOS 限制**：Seatbelt 無法對命令沙盒強制逐埠 TCP 過濾；被中介的命令沒有控制終端（`open("/dev/tty")` 以 `ENXIO` 失敗）；可寫入執行檔釘選較 Linux 不安全[^secmodel]。
7. **簽署證明的強度**：依賴簽署金鑰的散布模型[^secmodel]。
8. **OS／發行版差異**：各系統的檔案佈局、套件管理器與執行期服務不同，沒有預設 profile 能完整建模每台主機[^secmodel]。
9. **主機端 PATH 持久化風險**：清理 PATH 只保護 nono 自身的 broker，主機上其他後續以裸名稱查詢 PATH 的 shell、cron 或工具仍可能執行被植入的執行檔；`--strict-broker-path` 可將警告升級為硬性失敗[^secmodel]。
10. **命名空間為永久 opt-in**：部分主機（如 Ubuntu AppArmor 政策、預設容器 seccomp、強化核心）拒絕非特權 user namespace，要求隔離但主機拒絕時 nono 直接結束、不降級；且非特權 user namespace 會增加可觸及的核心攻擊面[^secmodel]。

## 與外層邊界的組合

官方建議依威脅模型選擇部署方式：當威脅包含對抗性程式碼逃逸同一使用者、共用核心邊界時，應使用 container 或 microVM 作為外層邊界，並可在其內再執行 nono 取得細緻的命令政策[^secmodel]。

| 部署 | 外層隔離 | 能力細緻度 |
|---|---|---|
| 主機上的 nono | 共用主機核心與使用者帳號 | 細緻的工具與操作政策 |
| 標準 container | namespace、cgroup、共用主機核心 | 粗粒度掛載與網路 |
| 強化 container runtime | 依 runtime 而異，常強於標準 container | 粗粒度外層 |
| microVM | 獨立 guest 核心與硬體虛擬化 | 粗粒度虛擬裝置 |
| nono 位於 container／microVM 內 | VM 或 container 外圍包住 nono 與工作負載 | 外圍內的細緻命令政策 |

## 結論

nono 提供的隔離是**逐程序、逐工具的能力沙盒**：以核心層級（Landlock／seccomp／Seatbelt）強制檔案、網路與部分系統呼叫限制，並以代理式憑證注入與網路過濾、Sigstore 供應鏈驗證、可偵測竄改審計與快照回滾構成縱深防禦[^secmodel][^readme]。其安全性保證建立在四大支柱上：核心強制且不可逆的限制、受信任且記憶體安全的 supervisor、全路徑 fail-closed 行為、以及明確劃分的信任邊界[^secmodel]。然而它明確不是 VM 等級的防逃脫邊界，且存在資訊洩漏面、審計持久性與外部錨定未完成、平台差異等已披露限制；若威脅模型涉及對抗性逃逸，官方建議以 container 或 microVM 作為外層邊界再組合使用[^secmodel]。

## 參考文獻

[^repo]: nolabs-ai. (n.d.). *nono* [GitHub repository]. Retrieved 2026-12-18, from https://github.com/nolabs-ai/nono

[^readme]: nolabs-ai. (n.d.). *README.md* [nono repository]. Retrieved 2026-12-18, from https://github.com/nolabs-ai/nono/blob/main/README.md

[^secmodel]: nono. (n.d.). *Security model*. Retrieved 2026-12-18, from https://nono.sh/docs/cli/internals/security-model

[^overview]: nono. (n.d.). *Architecture overview*. Retrieved 2026-12-18, from https://nono.sh/docs/cli/internals/overview
