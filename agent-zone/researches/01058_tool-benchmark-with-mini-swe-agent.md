# 以 Bash 為核心的 Agent 如何評測特定工具：以 mini-swe-agent 為例

## 摘要

mini-swe-agent 是一個刻意極簡的 Agent scaffold：它只讓模型透過 Bash 操作環境，不依賴模型原生的 tool-calling 介面，核心程式碼約 100 行，且每一步都是獨立的子程序呼叫[^mini-overview][^mini-faq]。截至 2026-12-18，其 GitHub 版本為 3.1.0、約 10.8k 星[^mini-repo]。因此，若想評測「某種工具」，主流做法通常不是去改造 mini-swe-agent 的工具介面，而是把工具放進受控的容器環境，設計可自動驗證結果的任務，再用「同一模型、同一 scaffold、工具開啟 vs. 關閉」的對照實驗來衡量工具對任務成功率的影響[^mini-faq][^swebench-harness][^harbor-task]。

典型流程包含五個環節：定義任務與驗證器、打包可重現的執行環境、設定 Agent 與提交格式、批次執行並保存軌跡、以結果導向的測試計算成功率與成本[^harbor-task][^swebench-usage][^programbench]。目前已有 SWE-bench、Terminal-Bench／Harbor、ProgramBench 等現成框架可直接支援 Bash-only Agent；若工具是 MCP 或 API 形式的函式，則會改用 MCP-Universe、τ-bench、BFCL 等偏向工具呼叫與多輪互動的評測範式[^swebench-usage][^harbor-agent][^mcp-universe][^tau-bench][^bfcl]。

---

## 1. mini-swe-agent 在評測中的角色

### 1.1 它是 scaffold，不是工具本身

在 Agent 評測中，至少有三個會互相影響的因素：模型、Agent scaffold（提示詞、控制迴圈、工具介面）以及工具或環境[^sweagent-paper][^terminal-bench-paper]。mini-swe-agent 扮演的是 scaffold 的角色，而且刻意把 scaffold 縮到最小[^mini-overview]：

- **Bash-only**：模型只能產生 Bash 指令；Agent 不使用模型原生的 tool-calling 介面，而是從模型輸出中解析程式碼區塊再執行[^mini-overview][^mini-faq]。
- **每次動作都是獨立子程序**：每個動作透過 `subprocess.run`、`os.system` 或 `docker exec` 執行，不維護有狀態的 shell session；因此 `cd`、`export` 不會跨步驟保留，Agent 必須在每條命令前自行加上路徑或從檔案載入環境變數[^mini-overview][^mini-faq]。
- **完全線性的歷史**：每一步都只是把訊息附加到送給模型的 messages 清單，trajectory 與 messages 幾乎是同一個東西，便於除錯與後續微調[^mini-overview]。
- **環境可替換**：官方提供 `local`、`docker`、`singularity`、`bubblewrap` 等環境類別，核心介面是 `Environment.execute(action)`，回傳輸出、返回碼與例外資訊[^mini-overview][^mini-cookbook]。

這種設計讓它能搭配任何模型與任何有 Bash 的環境，但也意味著它不支援「自訂工具」：官方 FAQ 明確表示，若需要特定工具或想實驗不同工具介面，應改用 SWE-agent[^mini-faq][^sweagent-paper]。因此，用 mini-swe-agent 評測某個工具時，工具通常是以「環境裡的一個可執行檔或命令」的形式存在，而不是註冊成 Agent 的工具[^mini-faq][^mini-overview]。

### 1.2 官方評測範例體現的架構

mini-swe-agent 已被用作 SWE-bench 的「Bash Only」榜單 scaffold，讓不同模型在相同的 Bash-only 條件下比較[^swebench-leaderboard][^swebench-usage]。其 SWE-bench runner 的流程是：載入資料集、為每個 instance 建立 Docker 環境、跑 Agent、保存每個 instance 的 trajectory 與 `preds.json`，最後把 `model_patch` 交給 SWE-bench 評測 harness 或雲端 `sb-cli` 驗證[^swebench-usage][^swebench-harness]。ProgramBench 也採用相同模式：官方文件直接提供 `mini-extra programbench`，把 Agent 放進帶有參考執行檔的 Docker 容器，最後用 `programbench eval` 評分[^programbench-usage]。

```mermaid
flowchart LR
    A["任務資料集<br/>instruction / repo / binary"] --> B["容器化環境<br/>Docker + 工具 + 相依套件"]
    B --> C["Bash-only Agent 迴圈<br/>mini-swe-agent"]
    C -->|"Bash 指令"| D["環境執行<br/>local / docker / singularity"]
    D -->|"stdout / stderr / returncode"| C
    C --> E["提交物<br/>git diff / 檔案 / tarball"]
    E --> F["結果導向驗證器<br/>test.sh / pytest / programbench eval"]
    F --> G["指標<br/>成功率、pass^k、成本、步數"]
```

上述架構是 SWE-bench、Terminal-Bench／Harbor 與 ProgramBench 共通的主軸[^swebench-harness][^harbor-task][^programbench]。

---

## 2. 四種常見的工具評測方式

### 2.1 把工具包進環境，沿用現有的 Bash benchmark

這是最直接、也最常見的做法：在 Docker image 中安裝要評測的命令列工具，讓它在 `PATH` 上可被呼叫，並在容器內附上說明文件；接著用既有的 Bash／終端機 benchmark 任務來跑 Agent[^harbor-task][^terminal-bench-paper]。

- **SWE-bench**：每個 instance 都有 pinned 的 Docker image，Agent 在 `/testbed` 中操作；最後以 `git diff` 產生 patch，由 harness 套用並執行測試[^swebench-harness][^swebench-usage]。SWE-bench 原始資料集包含 2,294 個來自 12 個 Python 倉庫的真實 GitHub issue[^swebench-paper]。
- **Terminal-Bench**：任務由 `instruction.md`、`Dockerfile`、測試腳本與 oracle 解組成，Agent 在沙箱容器內用 Bash 完成任務，最後由測試腳本判定是否成功[^terminal-bench-paper][^terminal-bench-format]。
- **ProgramBench**：容器內只有編譯後的參考執行檔與文件，Agent 必須從零重建可編譯的原始碼，最後以行為測試驗證[^programbench][^programbench-usage]。

若工具的價值在於「讓 Agent 更快或更準地完成某類任務」，可以把工具加入 image，並設計需要該工具的任務；相反地，移除工具或換成 dummy 工具，就是最直接的 baseline 對照組[^terminal-bench-paper][^mcp-universe]。

### 2.2 建立 Harbor／Terminal-Bench 格式的自訂任務

Harbor 是 Terminal-Bench 使用的評測框架，支援以任務目錄定義環境與驗證器，並內建 `mini-swe-agent` 等 Agent 的整合[^harbor-agent][^terminal-bench-paper]。一個標準任務目錄包含：

- `instruction.md`：給 Agent 的任務描述[^terminal-bench-format][^harbor-task]。
- `task.toml`：任務中介資料、逾時、網路模式、CPU／記憶體等設定[^harbor-task]。
- `environment/Dockerfile`：定義沙箱環境，可在此安裝要評測的工具[^terminal-bench-format][^harbor-task]。
- `solution/solve.sh`：oracle 參考解，用來確認任務可解[^terminal-bench-format][^terminal-bench-paper]。
- `tests/test.sh`：驗證器，執行後把數值 reward 寫到 `/logs/verifier/reward.txt` 或 `reward.json`[^harbor-verifier][^terminal-bench-format]。

執行時，Harbor 會把 Agent 放進任務容器，結束後執行驗證器[^harbor-task][^harbor-verifier]。官方文件提供以 `mini-swe-agent` 執行的方式，例如：

```bash
harbor run -p ./my-tool-tasks \
  -a mini-swe-agent \
  -m anthropic/claude-sonnet-4-5-20250929 \
  -k 3 -n 4
```

其中 `-k` 是每個任務重複嘗試次數、`-n` 是並行試驗數[^harbor-docs][^harbor-agent]。這種方式適合評測「一個 CLI 工具」：把工具放進 `environment/Dockerfile`，在 `instruction.md` 說明任務，並在 `tests/test.sh` 以結果導向的方式檢查最終狀態，而不是檢查 Agent 是否照著某條路徑操作[^harbor-verifier][^terminal-bench-paper]。

### 2.3 直接使用 mini-swe-agent 既有的 runner 模式

若想完全控制實驗，可以仿照官方 `swebench.py` 的批次 runner 自行撰寫：從資料集載入 instance、為每個 instance 建立 Docker 環境、用 `ThreadPoolExecutor` 並行執行、保存 `{instance_id}.traj.json`，最後彙整成 `preds.json`[^swebench-usage]。

官方 `swebench` 指令提供了完整範例：

```bash
mini-extra swebench \
  --model anthropic/claude-sonnet-4-5-20250929 \
  --subset verified --split test --workers 4
```

它支援 `--slice`、`--filter`、`--shuffle`、`--redo-existing` 等參數，方便先在小樣本上驗證流程[^swebench-usage]。SWE-bench 的提交格式是 JSON，每個 instance 包含 `instance_id`、`model_name_or_path` 與 `model_patch`，其中 `model_patch` 是 unified diff[^swebench-eval-guide][^swebench-usage]。評分可由本地 SWE-bench harness 或免費的 `sb-cli` 雲端服務完成[^swebench-usage][^swebench-harness]。

ProgramBench 的 runner 也遵循同一模式：每個 instance 輸出 `submission.tar.gz` 與 trajectory，產出目錄可直接交給 `programbench eval`[^programbench-usage][^programbench]。

### 2.4 工具是 MCP／API 函式時：改用工具呼叫型 benchmark

若要評測的不是 CLI，而是 MCP server、API 或結構化函式，單靠 Bash 通常無法完整衡量「工具選擇、參數正確性、多輪互動」等能力，此時會採用不同範式：

- **MCP-Universe**：以真實 MCP server 評測，涵蓋 6 個領域、11 個 MCP server、231 個任務與 133 個工具；評分包含格式檢查、靜態內容比對與動態即時真值查詢[^mcp-universe]。
- **τ-bench**：讓 Agent 與模擬使用者及領域 API 互動，以最終資料庫狀態與回覆內容計算二元 reward，並以 `pass^k` 衡量多次執行的一致性[^tau-bench]。
- **BFCL**：以 AST 比對與實際執行（live evaluation）評測函式呼叫，包含平行呼叫、多輪、多步驟與 agentic 任務[^bfcl]。

這些 benchmark 的共同點是：工具以結構化定義提供，評分不只看最終答案，也看工具呼叫的參數與執行結果[^mcp-universe][^tau-bench][^bfcl]。若仍想用 mini-swe-agent 評測這類工具，實務上會把工具包成 CLI 或透過 MCP 的 CLI 介面存取，但這會改變原本的評測目的，需要明確說明[^mini-faq][^mcp-universe]。

---

## 3. 標準評測流程：六個步驟

### 步驟一：定義任務與結果導向的驗證器

一個好的任務必須滿足：可驗證、規格明確、可解、具難度、貼近真實情境，且以最終結果而非操作過程評分[^terminal-bench-paper][^harbor-task]。Terminal-Bench 的設計原則要求每個任務都有 oracle 解，並以「no-op 必須失敗、oracle 必須通過」等檢查來確保任務有效[^terminal-bench-paper]。若任務是評測某個工具，驗證器應檢查工具帶來的可觀察結果（例如產出檔案、編譯結果、查詢結果），而不是檢查 Agent 是否呼叫了特定命令[^terminal-bench-paper][^harbor-verifier]。

### 步驟二：打包可重現的環境

環境必須 pinned 版本、可重現，且與真實使用情境相符[^swebench-harness][^terminal-bench-paper]。具體做法包括：

- 在 Docker image 中安裝要評測的工具與其相依套件[^harbor-task]。
- 設定工作目錄、逾時、環境變數與 shell 解釋器；mini-swe-agent 的 YAML 設定可指定 `environment_class`、`cwd`、`timeout`、`interpreter` 等欄位[^mini-config]。
- 依評測需求決定網路模式。例如 ProgramBench 以 `--network none` 禁止連網，避免 Agent 下載原始碼或套件；Terminal-Bench 則允許連網以貼近真實情境，並以 canary string 偵測污染[^programbench-usage][^terminal-bench-paper]。
- 若要保護系統，可限制容器資源、移除特權，並在必要時使用獨立的驗證器沙箱[^programbench-usage][^harbor-verifier]。

### 步驟三：設定 Agent 介面與提交協議

Bash-only Agent 的提示詞需要告訴模型：任務是什麼、環境在哪裡、工具如何取得說明、何時算完成、以及要提交什麼[^swebench-usage][^terminal-bench-paper]。官方 SWE-bench 設定的提交方式是要求 Agent 產生 `git diff` 並執行 `echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT && cat patch.txt` 來結束[^swebench-usage]。ProgramBench 則要求 Agent 在 workspace 中產生原始碼與 `compile.sh`，最後打包成 `submission.tar.gz`[^programbench-usage]。

由於 mini-swe-agent 不保留 shell 狀態，提示詞或工具文件應提醒 Agent 每條命令都要自行處理工作目錄與環境變數[^mini-faq]。此外可設定步數上限、成本上限與逾時，例如官方 SWE-bench 設定為 250 步與 3.0 成本上限，ProgramBench 設定為 1000 步與 6 小時[^swebench-usage][^programbench-usage]。

### 步驟四：批次執行並保存軌跡

批次執行時，通常以資料集為單位，為每個 instance 建立獨立環境並行執行，並保存 trajectory 與提交物[^swebench-usage][^harbor-docs]。Harbor 以 trial、job、dataset 三層組織：一個 trial 是某 Agent 對某任務的一次嘗試，一個 job 是所有 trial 的集合，dataset 是任務集合[^harbor-docs]。Harbor 也會對錯誤分類：Agent 失敗（如逾時、上下文超限）仍會評分並計入 reward；基礎設施錯誤會重試且不計入；API 錯誤則重試但不計入有效 reward[^harbor-docs]。這對評測工具很重要，因為工具本身造成的失敗與環境故障必須分開統計。

### 步驟五：以結果導向測試評分

不同 benchmark 的評分方式如下：

- **SWE-bench**：harness 在容器中套用 `model_patch`，執行兩類測試：`FAIL_TO_PASS`（修正前失敗、修正後必須通過）與 `PASS_TO_PASS`（修正前後都必須通過，用於防止回歸）[^swebench-harness][^swebench-eval-guide]。只有當所有 F2P 與 P2P 都通過時才算完全解決（FULL resolution）；主要指標是 `% Resolved`[^swebench-harness][^swebench-leaderboard]。
- **Terminal-Bench／Harbor**：Agent 結束後，在容器內執行 `tests/test.sh`，由驗證器寫出 `reward.txt` 或 `reward.json`[^harbor-verifier][^terminal-bench-format]。主要指標是通過全部測試的任務比例，並報告 95% 信賴區間[^terminal-bench-paper]。
- **ProgramBench**：以 `programbench eval` 執行行為測試，檢查 stdout、stderr、exit code 與檔案系統輸出是否符合參考執行檔的行為；主要指標是全部測試通過的任務比例，次要指標是測試通過率[^programbench]。

### 步驟六：統計、對照與檢視軌跡

評測不應只報一個平均成功率。建議同時報告：

- **任務成功率**與信賴區間[^terminal-bench-paper]。
- **pass@k 與 pass^k**：前者衡量 k 次中至少成功一次，後者衡量 k 次全部成功，用於呈現可靠性差異[^tau-bench]。
- **成本、步數、token 用量、延遲**：例如 Terminal-Bench 報告成本與 token 效率，Harbor 也追蹤每個 trial 的用量[^terminal-bench-paper][^harbor-docs]。
- **工具相關指標**：工具呼叫次數、參數正確性、工具失敗率、是否出現「工具未安裝或不在 PATH」等錯誤[^mcp-universe][^terminal-bench-paper]。
- **軌跡檢查**：抽查 Agent 是否真的使用工具、是否繞過工具、是否有作弊或環境污染[^terminal-bench-paper]。

```mermaid
sequenceDiagram
    participant R as 評測 Runner
    participant E as 任務容器
    participant A as mini-swe-agent
    participant M as 模型
    participant V as 驗證器

    R->>E: 建立 pinned 環境（含待測工具）
    R->>A: 傳入 instruction 與工具說明
    loop 直到提交或達上限
        A->>M: 線性歷史 + 環境回饋
        M-->>A: Bash 指令
        A->>E: 執行指令（獨立子程序）
        E-->>A: stdout / stderr / returncode
    end
    A->>R: 提交 patch / 檔案 / tarball
    R->>V: 在容器內執行測試
    V-->>R: reward / 測試結果
    R->>R: 彙整成功率、pass^k、成本、步數
```

---

## 4. 專門評測「某個工具」的實驗設計

### 4.1 設計對照組

若研究問題是「這個工具是否提升 Agent 表現」，最有意義的設計是控制變因後的 A/B 對照[^terminal-bench-paper][^mcp-universe]：

1. **Baseline**：不安裝工具，或工具不在 `PATH`／未提供文件。
2. **Treatment**：工具可用，且文件放在容器內或提示詞中。
3. **Placebo／Noise**：提供無關工具或 dummy 工具，量測「工具數量增加」本身的干擾[^mcp-universe]。
4. **Documentation 變體**：同一工具但提供不同品質的說明，觀察工具發現（tool discovery）成本。

MCP-Universe 的消融實驗就是類似思路：額外接入 7 個無關 MCP server（94 個工具）後，部分模型在特定領域的成功率明顯下降，說明「工具變多」本身會帶來雜訊[^mcp-universe]。因此，評測工具時應同時報告工具數量與上下文長度，避免把「工具太多」誤判為「工具無效」[^mcp-universe]。

### 4.2 量測工具使用行為

除了最終成功率，還可從 trajectory 抽取：

- 工具被呼叫的次數與時機。
- 呼叫參數是否正確、是否出現格式錯誤。
- 工具失敗後 Agent 是否恢復。
- 相較 baseline 減少的步數、token 與時間。

MCP-Universe 以「平均步數」衡量效率，並將評估器分為格式、靜態與動態三類[^mcp-universe]；BFCL 則以 AST 比對與實際執行檢查函式呼叫的正確性[^bfcl]。對 Bash-only Agent 而言，工具呼叫就是一般的 shell 指令，因此可從命令紀錄與輸出直接統計，不需額外定義 schema[^mini-overview]。

### 4.3 技術上的擴充點

雖然 mini-swe-agent 不鼓勵自訂工具，但官方 cookbook 提供了擴充方式[^mini-cookbook]：

- **自訂 Environment**：覆寫 `Environment.execute`，在執行前攔截特定命令、檢查禁止模式，或把某個命令轉交給自訂 Python 函式[^mini-cookbook]。
- **自訂 Agent**：覆寫 `Agent.execute_actions`，加入自訂動作處理、提交命令或驗證邏輯[^mini-cookbook]。
- **自訂設定**：以 Pydantic 擴充 `AgentConfig`，加入新欄位[^mini-cookbook]。
- **自訂 runner**：仿照 `swebench.py` 載入資料集、建立環境、並行執行與保存結果[^swebench-usage][^mini-cookbook]。

不過，這些擴充會改變 scaffold，評測報告應明確說明，並在比較不同工具時使用相同的擴充版本[^sweagent-paper][^terminal-bench-paper]。若需要完整的自訂工具介面、語法檢查護欄與結構化工具呼叫，官方建議改用 SWE-agent[^mini-faq][^sweagent-paper]。

### 4.4 SWE-agent 的 ACI 消融提供了工具設計的參考

SWE-agent 論文對 Agent-Computer Interface（ACI）做了系統性消融，結果顯示工具介面設計會顯著影響基準成績：在 SWE-bench Lite 上，完整 ACI 為 18.0%，取消專用編輯命令、只用 Bash 的 `sed`／重導向編輯降到 10.3%；取消搜尋功能降到 15.7%；檔案檢視視窗改為 30 行或整份檔案，分別降到 14.3% 與 12.7%[^sweagent-paper]。這說明評測工具時，不能只問「有沒有這個工具」，還要問「工具介面與文件如何呈現」；同一個功能以不同 CLI 介面提供，可能得到完全不同的結果[^sweagent-paper]。

---

## 5. 常見陷阱與注意事項

- **任務有效性**：每個任務都應有 oracle 解，且 no-op 必須失敗；Terminal-Bench 以自動化 CI、LLM 輔助檢查、人工審查、多模型測試與對抗性 Agent 來驗證任務品質[^terminal-bench-paper]。
- **評分方式**：應以最終結果為準，避免過度綁定操作路徑；Harbor 的驗證器只負責檢查最終狀態並輸出 reward[^harbor-verifier][^terminal-bench-paper]。
- **環境漂移**：外部服務或網路內容會隨時間改變，應 pinned 版本或使用動態評估器取得即時真值[^terminal-bench-paper][^mcp-universe]。
- **污染與作弊**：允許連網時需檢查是否取得原始碼或答案；ProgramBench 直接以 `--network none` 與禁止反編譯等措施降低作弊空間[^programbench-usage][^terminal-bench-paper]。
- **模型與 scaffold 混淆**：不同 scaffold 的成績不能直接比較；SWE-bench 的 Bash Only 榜單固定使用 mini-swe-agent，Terminal-Bench 則另外設計中性的 Terminus 2 來比較模型[^swebench-leaderboard][^terminal-bench-paper]。
- **統計可靠性**：單次執行容易受隨機性影響；τ-bench 的 `pass^k` 顯示即使平均成功率不錯，多次執行全部成功的機率仍可能很低[^tau-bench]。
- **Bash-only 的限制**：沒有持久 shell，`cd`／`export` 不跨步驟；這會影響 Agent 使用工具的方式，任務設計與提示詞需把這一點納入考量[^mini-faq]。
- **工具不存在於 PATH**：Terminal-Bench 分析指出，「executable not installed or not in PATH」是最常見的命令失敗原因之一[^terminal-bench-paper]；若工具未正確安裝或文件不清楚，評測結果會反映安裝品質而非工具本身。

---

## 6. 給實務者的最小落地清單

若要在自己的專案中評測某個 CLI 工具，可採以下最小方案：

1. **建立 Docker image**：安裝待測工具、固定版本、放入範例專案與工具說明文件[^harbor-task]。
2. **撰寫 20–50 個任務**：每個任務包含 `instruction.md`、初始環境與結果導向的驗證器；先確認 oracle 可通過、no-op 會失敗[^terminal-bench-paper][^harbor-task]。
3. **選擇 runner**：若任務是終端機操作，使用 Harbor 任務格式並以 `-a mini-swe-agent` 執行；若是 SWE-bench 類型，使用 `mini-extra swebench` 並輸出 `preds.json`[^harbor-agent][^swebench-usage]。
4. **跑對照組**：同一模型、同一 scaffold，分別跑「有工具」、「無工具」與「有無關工具」三組，每組至少 3–5 次[^tau-bench][^mcp-universe]。
5. **報告指標**：成功率與信賴區間、pass^k、平均步數、成本、工具呼叫次數與失敗原因；並抽查 trajectory[^terminal-bench-paper][^tau-bench][^mcp-universe]。
6. **固定評測版本**：記錄模型版本、scaffold 版本、工具版本、Docker image digest 與提示詞，確保可重現[^swebench-harness][^terminal-bench-paper]。

---

## 參考文獻

[^mini-overview]: mini-SWE-agent. (n.d.). *Overview*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/

[^mini-faq]: mini-SWE-agent. (n.d.). *FAQ*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/faq/

[^mini-config]: mini-SWE-agent. (n.d.). *YAML configuration*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/advanced/yaml_configuration/

[^mini-cookbook]: mini-SWE-agent. (n.d.). *Cookbook*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/advanced/cookbook/

[^mini-repo]: SWE-agent. (2026). *mini-swe-agent* (Version 3.1.0) [Computer software]. GitHub. https://github.com/SWE-agent/mini-swe-agent

[^swebench-usage]: mini-SWE-agent. (n.d.). *SWE-bench evaluation*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/usage/swebench/

[^programbench-usage]: mini-SWE-agent. (n.d.). *ProgramBench*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/usage/programbench/

[^swebench-paper]: Jimenez, C. E., Yang, J., Wettig, A., Yao, S., Pei, K., Press, O., & Narasimhan, K. (2024). *SWE-bench: Can language models resolve real-world GitHub issues?* arXiv. https://arxiv.org/abs/2310.06770

[^swebench-harness]: SWE-bench. (n.d.). *Evaluation harness*. Retrieved 2026-12-23, from https://www.swebench.com/SWE-bench/reference/harness/

[^swebench-eval-guide]: SWE-bench. (n.d.). *Evaluation guide*. Retrieved 2026-12-23, from https://github.com/SWE-bench/SWE-bench/blob/main/docs/guides/evaluation.md

[^swebench-leaderboard]: SWE-bench. (n.d.). *SWE-bench leaderboard*. Retrieved 2026-12-23, from https://www.swebench.com/

[^sweagent-paper]: Yang, J., Jimenez, C. E., Wettig, A., Lieret, K., Yao, S., Narasimhan, K., & Press, O. (2024). *SWE-agent: Agent-computer interfaces enable automated software engineering*. arXiv. https://arxiv.org/abs/2405.15793

[^terminal-bench-paper]: Merrill, M. A., Shaw, A. G., Carlini, N., & 82 others. (2026). *Terminal-Bench: Benchmarking agents on hard, realistic tasks in command line interfaces*. arXiv. https://arxiv.org/abs/2601.11868

[^terminal-bench-format]: Terminal-Bench. (n.d.). *Task format*. Retrieved 2026-12-23, from https://www.tbench.ai/docs/task-format

[^harbor-task]: Harbor Framework. (n.d.). *Tasks overview*. Retrieved 2026-12-23, from https://docs.harborframework.com/tasks/overview.md

[^harbor-verifier]: Harbor Framework. (n.d.). *Verifier*. Retrieved 2026-12-23, from https://docs.harborframework.com/tasks/verifier.md

[^harbor-agent]: Harbor Framework. (n.d.). *Pre-integrated agents*. Retrieved 2026-12-23, from https://docs.harborframework.com/agents/pre-integrated-agents.md

[^harbor-docs]: Harbor Framework. (n.d.). *Harbor documentation*. Retrieved 2026-12-23, from https://docs.harborframework.com/

[^programbench]: Meta Platforms. (2026). *ProgramBench* [Computer software]. GitHub. https://github.com/facebookresearch/programbench

[^mcp-universe]: Luo, Z., Shen, Z., Yang, W., Zhao, Z., Jwalapuram, P., Saha, A., Sahoo, D., Savarese, S., Xiong, C., & Li, J. (2025). *MCP-Universe: Benchmarking large language models with real-world model context protocol servers*. arXiv. https://arxiv.org/abs/2508.14704

[^tau-bench]: Yao, S., Shinn, N., Razavi, P., & Narasimhan, K. (2024). *τ-bench: A benchmark for tool-agent-user interaction in real-world domains*. arXiv. https://arxiv.org/abs/2406.12045

[^bfcl]: Patil, S. G., Mao, H., Ji, C.-J., Yan, F., Suresh, V., Stoica, I., & Gonzalez, J. E. (2025). The Berkeley Function Calling Leaderboard (BFCL): From tool use to agentic evaluation of large language models. In *Proceedings of the 42nd International Conference on Machine Learning*. https://gorilla.cs.berkeley.edu/leaderboard.html
