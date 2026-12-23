# mini-swe-agent 通常被如何使用？

## 摘要

mini-swe-agent 是由 SWE-bench 與 SWE-agent 團隊（普林斯頓大學與史丹佛大學）開發的極簡 AI 軟體工程代理，核心代理類別僅約 100 行 Python，卻在 SWE-bench Verified 上取得超過 74% 的成績[^readme][^front]。其設計原則是「只用 bash、線性歷史、每個動作獨立以 `subprocess.run` 執行」，因此能以任何支援 LiteLLM、OpenRouter 或 Portkey 的模型運作，不需要模型原生工具呼叫能力[^faq]。本文整理官方文件、GitHub 儲存庫、PyPI 套件頁與研究生態，說明 mini-swe-agent 常見的使用方式，涵蓋互動式命令列介面（CLI）、Python 程式化呼叫、SWE-bench 批次評測、軌跡檢視、強化學習（RL）與微調研究，以及自訂擴充等情境，並整理其限制與實務注意事項。

## 1. 專案概觀

mini-swe-agent 的 GitHub 儲存庫為 `SWE-agent/mini-swe-agent`，授權為 MIT，於 2025-06-28 建立，截至 2026-12-23 約有 10,818 顆星、1,487 個分支（fork），預設分支為 `main`[^repo]。專案首頁將其定位為「解決 GitHub 議題或協助命令列工作的 100 行 AI 代理」，強調「極度簡單、沒有龐大設定檔、沒有大型 monorepo」，但仍可在 SWE-bench Verified 上取得超過 74% 的成績[^readme][^front]。PyPI 上最新版本為 3.1.0，發佈於 2026-12-18，要求 Python 3.10 以上[^pypi]。

官方文件指出，mini-swe-agent 已被 Meta、NVIDIA、Essential AI、IBM、Nebius、Anyscale、普林斯頓大學與史丹佛大學等採用，並為 Ramp SWE-Bench 排行榜提供執行框架，也在 DeepSWE 上擊敗 Claude Code 與 Codex[^readme][^front]。

## 2. 核心設計

mini-swe-agent 相較於其他代理有三項關鍵簡化[^readme][^faq]：

1. **除了 bash 之外沒有任何工具**：代理不使用語言模型的工具呼叫（tool-calling）介面，而是以正規表示式解析模型輸出中的三反引號程式碼區塊（或可設定的 XML 標籤），再交給 shell 執行；因此任何模型皆可使用，沙盒環境也只需安裝 bash[^faq][^yaml]。
2. **每個動作以 `subprocess.run` 獨立執行**：不存在持續運作的 shell 工作階段，避免「指令何時結束」、「壞指令導致 shell 崩潰」、「中斷造成 shell 狀態錯亂」等問題，也讓沙盒化（例如改用 `docker exec`）變得容易[^faq]。
3. **完全線性的歷史**：每一步都只是將訊息附加到訊息串，代理軌跡即等同送出給模型的訊息內容，便於除錯與微調[^readme][^faq]。

整體架構由三個可替換元件組成：負責控制流程的 Agent 類別（如 `DefaultAgent`、`InteractiveAgent`）、負責執行動作的 Environment 類別（本地、Docker、Singularity 等），以及負責查詢模型的 Model 類別（LiteLLM、OpenRouter 等）[^cookbook][^front]。下圖顯示常見的執行流程：

```mermaid
flowchart TD
    A[使用者提供任務 task] --> B[模型查詢 Model.query]
    B --> C[解析動作：程式碼區塊或 XML 標記]
    C --> D[環境執行 Environment.execute]
    D --> E[將輸出附加為觀察訊息]
    E --> B
    C -->|格式錯誤| F[回傳格式錯誤提示模板]
    F --> B
    D -->|submit 指令| G[結束並輸出軌跡與提交內容]
```

## 3. 安裝與首次設定

官方提供四種安裝方式[^readme][^quickstart]：

- 以 `uv` 在匿名虛擬環境中試用：`pip install uv && uvx mini-swe-agent`
- 以 `pipx` 在獨立環境中安裝：`pipx run mini-swe-agent`，或永久安裝 `pipx install mini-swe-agent`
- 以 `pip` 安裝於目前環境：`pip install mini-swe-agent`，之後直接執行 `mini`
- 由原始碼安裝：`git clone https://github.com/SWE-agent/mini-swe-agent.git && cd mini-swe-agent && pip install -e .`

安裝後會提供兩個命令列工具：`mini`（主要 CLI）與 `mini-extra`（設定與評測等額外工具）[^quickstart]。第一次執行 `mini` 時會出現模型與 API 金鑰的設定精靈；若錯過，可執行 `mini-extra config setup` 重新設定[^quickstart]。模型名稱必須包含供應商前綴（例如 `anthropic/claude-opus-4-6-20260205`），也可透過 `mini-extra config set MSWEA_MODEL_NAME <模型名稱>` 設定預設模型[^quickstart][^mini][^faq]。常用環境變數包括 `MSWEA_MODEL_NAME`、`MSWEA_COST_TRACKING`（免費模型可設為 `ignore_errors`）、`MSWEA_GLOBAL_CALL_LIMIT`、`MSWEA_GLOBAL_COST_LIMIT` 與 `LITELLM_MODEL_REGISTRY_PATH`[^readme][^local]。

## 4. 典型使用情境

### 4.1 互動式命令列介面（`mini`）

最常見的用法是在終端機以 `mini` 啟動 REPL 式介面，輸入自然語言任務，代理便一步步提出 bash 指令並執行[^mini]。CLI 主要選項包含[^mini]：

| 選項 | 說明 |
| --- | --- |
| `-t` / `--task` | 直接指定任務文字，否則進入提示輸入 |
| `-c` / `--config` | 指定設定檔，可多次指定並遞迴合併 |
| `-m` / `--model` | 指定模型 |
| `-y` / `--yolo` | 以不需確認的模式啟動 |
| `-l` / `--cost-limit` | 成本上限（設為 0 可停用） |
| `-o` / `--output` | 軌跡輸出檔案（預設為 `~/.minisweagent/last_mini_run.traj.json`） |
| `--agent-class`、`--model-class`、`--environment-class` | 指定自訂類別 |
| `--exit-immediately` | 完成後直接離開而不再次提示 |

`mini` 提供三種可於執行中切換的模式[^mini]：

- **confirm**（預設，`/c`）：模型提出動作，使用者按 Enter 確認，或輸入訊息拒絕。
- **yolo**（`/y`）：模型動作直接執行，不需確認。
- **human**（`/u`）：使用者接管，自行輸入指令執行。

可用斜線指令包含 `/y`、`/c`、`/u`、`/m`（多行輸入）與 `/h`（說明）[^mini]。代理依據系統提示建議的流程為：分析程式碼庫、撰寫重現問題的腳本、修改原始碼、以重現腳本驗證修正、測試邊界情況，最後執行 `echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT` 提交並結束任務[^mini]。官方快速入門列出的典型提示範例如下[^quickstart]：

- 「在 `sudoku` 資料夾中以 Python 實作數獨求解器，程式碼需模組化並以 pytest 完整測試。」
- 「在目前專案執行 pytest，找出失敗的單元測試並協助修正，最後務必測試修正結果。」
- 「協助為程式碼庫加上簡短 docstring 與型別註記，完成文件化與型別標註。」

### 4.2 Python API 程式化呼叫

mini-swe-agent 也可作為 Python 函式庫嵌入，依需求混搭 Agent、Model 與 Environment 三類元件[^cookbook][^front]：

```python
from minisweagent.agents.default import DefaultAgent
from minisweagent.models import get_model
from minisweagent.environments.local import LocalEnvironment

agent = DefaultAgent(
    get_model(input_model_name="anthropic/claude-sonnet-4-5-20250929"),
    LocalEnvironment(),
)
agent.run("Write a sudoku game")
```

若要改用 Docker 環境，可將 `LocalEnvironment()` 換成 `DockerEnvironment()`；若要人機協作，可改用 `InteractiveAgent`[^cookbook]。這種模式適合批次任務、整合進其他工具，或在自訂腳本中控制模型與環境[^cookbook]。官方也提供 `hello_world.py` 範例作為自訂命令列腳本的起點，並可透過環境變數 `MSWEA_DEFAULT_RUN` 覆寫預設執行入口[^cookbook]。

### 4.3 SWE-bench 批次評測

SWE-bench 評測是 mini-swe-agent 的核心用途之一，官方提供批次與單一實例兩個命令[^swebench]：

```bash
mini-extra swebench \
    --model anthropic/claude-sonnet-4-5-20250929 \
    --subset verified \
    --split test \
    --workers 4
```

單一實例的除錯則可執行[^swebench]：

```bash
mini-extra swebench-single \
    --subset verified \
    --split test \
    --model anthropic/claude-sonnet-4-5-20250929 \
    -i sympy__sympy-15599
```

`--subset` 支援 `lite`（預設）、`verified`、`full`、`multimodal`、`multilingual`、`smith`（SWE-smith）與 `rebench`（SWE-rebench），也可傳入自訂資料集路徑[^swebench]。環境預設使用 Docker 映像 `docker.io/swebench/sweb.eval.x86_64.<instance_id>:latest`，在沒有 Docker 的 HPC 叢集上可改用 `--environment-class singularity`[^swebench]。評測可交由免費的雲端 `sb-cli`，或使用本機 SWE-bench 評測工具[^swebench]。每個實例的軌跡儲存於 `<output>/<instance_id>/<instance_id>.traj.json`，完成紀錄累積在 `<output>/preds.json`；若刪除軌跡後任務仍被略過，需從 `preds.json` 移除對應項目[^swebench]。預設設定檔的 `step_limit` 為 250、`cost_limit` 為 3.0 美元[^swebench]。

### 4.4 軌跡檢視與除錯

每次執行都會產生 `.traj.json` 軌跡檔，官方提供以 textual 套件實作的終端機檢視器（Inspector），可用 `mini-extra inspector`（簡寫 `mini-e i`）啟動，依序瀏覽每一步的訊息，支援顯示或隱藏模型的推理內容（按 `r`）、以 `h`/`l` 切換步驟、以 `H`/`L` 切換軌跡檔，以及按 `e`/`E` 以 jless 檢視原始 JSON[^inspector]。此工具常用於檢視失敗軌跡、比較不同執行結果與即時重新載入執行中的軌跡檔[^inspector]。

### 4.5 研究與強化學習訓練

由於 mini-swe-agent 的線性歷史與簡潔控制流程不易讓模型過度擬合特定代理框架（scaffold），它常被研究用於微調（FT）與強化學習（RL）[^faq]。在生態方面：

- **SWE-smith**（NeurIPS 2025 資料集與評測軌）以 mini-swe-agent（與 SWE-agent）作為代理框架，蒐集專家軌跡以訓練 SWE-agent-LM-32B，並釋出約 66k 筆由 mini-swe-agent 產生的軌跡資料集[^swesmith]。
- **SkyRL** 提供與 mini-swe-agent 的整合，於 `examples/train/mini_swe_agent/` 中以 mini-swe-agent 作為黑箱代理，搭配 SWE-Gym 資料集進行線上強化學習（GRPO）訓練[^skyrl]。
- **PSRL** 的 SWE 代理式 RL 配方同樣將 mini-swe-agent 視為黑箱代理，透過攔截其 OpenAI 相容端點計算獎勵，支援 SWE-smith-py、SWE-Gym 與 SWE-bench Verified 等資料集[^psrl]。
- **VeRL 的 uni-agent** 生態提供 `MiniSweAgentAgent` 黑箱介面，可用於線上 RL 訓練[^unagent]。

### 4.6 自訂與擴充

三個核心元件皆可透過子類別化調整[^cookbook]：

- **自訂 Agent**：例如覆寫 `execute_actions`，在 `submit` 指令出現時拋出 `Submitted` 例外以提前結束，或在執行前以正規表示式檢查禁止的指令樣式（例如 `rm -rf /`）並拋出 `FormatError`。
- **自訂 Environment**：例如覆寫 `execute`，在指令以特定前綴開頭時改呼叫 Python 函式，其餘照舊交給 shell；或以擴充設定類別新增 `forbidden_patterns` 欄位。
- **自訂 Model**：透過自訂模型類別調整查詢語言模型的方式；例如官方的 roulette 模式即隨機在兩個模型間切換[^roulette]。

官方 cookbook 也示範以 Ray 進行大規模平行代理模擬[^cookbook]。

## 5. 設定檔與模型設定

### 5.1 YAML 設定結構

設定檔由四個頂層區塊組成：`agent`、`environment`、`model` 與 `run`，可用 `-c` 指定多個設定檔並遞迴合併，部分覆寫（例如只修改 `step_limit` 與 `cost_limit`）即可，其餘沿用預設[^yaml]。常見欄位與預設值如下表[^yaml]：

| 區塊 | 欄位 | 預設值／說明 |
| --- | --- | --- |
| `agent` | `system_template`、`instance_template`、`format_error_template` | Jinja2 模板 |
| `agent` | `step_limit` | 0（無限制） |
| `agent` | `cost_limit` | 3.0（美元） |
| `agent` | `mode` | `confirm` |
| `agent` | `action_regex` | 預設擷取三反引號 `mswea_bash_command` 區塊 |
| `agent.context` | `context_class` | `compact`（可選 `truncate`、`full`） |
| `agent.context` | `threshold` | 0.9 |
| `environment` | `cwd` | `/testbed` |
| `environment` | `timeout` | 60 秒 |
| `environment` | `interpreter` | `["bash", "-c"]` |
| `environment` | `env` | 例如 `PAGER: cat`、`TQDM_DISABLE: '1'` 等 |
| `environment` | `environment_class` | `local`（可選 `docker` 等） |
| `model` | `model_name`、`model_class`、`model_kwargs`、`observation_template` | 模型設定與輸出模板 |

此外，v3.0.0 起加入可設定的上下文管理與壓縮功能，v3.1.0 進一步將「上下文視窗使用達 90% 時壓縮」設為預設，並支援由模型自動偵測上下文視窗大小[^releases]。設定檔也可用命令列覆寫，例如 `-c mini.yaml -c model.model_kwargs.temperature=0.5 -c agent.mode=yolo`；但要注意若使用 `-c`，預設設定檔不會自動載入，需明確納入[^mini][^swebench]。

### 5.2 模型與本地模型

所有 LiteLLM 支援的模型皆可使用，並支援 OpenRouter 與 Portkey，以及 `/completion` 與 `/response` 端點與交錯思考（interleaved thinking）[^readme][^front]。官方推薦的模型包含 `anthropic/claude-opus-4-6-20260205`、`openai/gpt-5.4` 等，並建議依 SWE-bench 排行榜選擇[^quickstart]。使用本地模型時，需在 `model_kwargs` 設定 `custom_llm_provider` 與 `api_base`，例如[^local]：

```yaml
model:
  model_name: "hosted_vllm/ricdomolm/mini-coder-1.7b"
  model_kwargs:
    api_base: "http://localhost:8000/v1"
```

由於本地模型不在 LiteLLM 的成本表內，需設定 `cost_tracking: "ignore_errors"`，或在 LiteLLM 模型登錄 JSON 檔中註冊模型（包含 `max_tokens`、`input_cost_per_token`、`output_cost_per_token`、`litellm_provider` 等欄位，並以 `LITELLM_MODEL_REGISTRY_PATH` 指向該檔）[^local]。

## 6. 限制與實務注意事項

官方常見問答列舉了預設設定下的三項限制[^faq]：

1. **沒有 bash 以外的工具**：沒有專用的檔案編輯或搜尋工具。
2. **動作由三反引號區塊解析**：若模型未依格式輸出程式碼區塊，代理無法得知要執行什麼，會回傳格式錯誤提示讓模型重試。
3. **動作彼此獨立**：無法跨步驟保留 `cd` 或 `export` 狀態，需要時得在每個指令前加上 `cd /path` 或環境變數設定。

其他實務注意事項包括[^faq][^swebench]：

- 可透過設定或 `mini-extra config set` 將 API 金鑰與預設模型寫入全域 `.env` 設定檔，臨時 `export` 不會持久化。
- SWE-bench 的 Docker 映像為 x86_64 Linux，其他架構可能無法執行。
- Docker 映像拉取預設逾時為 120 秒，遇到逾時可調整 `environment.pull_timeout`。
- 軌跡僅在完成時儲存，若以 `KeyboardInterrupt` 中斷可能遺失進行中的內容。
- 官方明確指出，若需要特定工具、想實驗不同的歷史處理器，或需要強大的純 YAML 設定而不用改程式碼，應改用 SWE-agent 而非 mini-swe-agent[^faq]。
- 模型若輸出格式錯誤，官方設定可限制連續格式錯誤次數，避免無限重試[^releases]。

## 7. 與 SWE-agent 的比較

官方文件與常見問答將兩者差異整理如下[^faq]：

| 面向 | mini-swe-agent | SWE-agent |
| --- | --- | --- |
| 目標使用者 | 可立即使用的本地 CLI 工具 | 實驗工具與設定 |
| 工具 | 僅 bash，不需工具呼叫介面 | 特定工具，可實驗不同工具 |
| 控制流程 | 極為簡單、線性歷史 | 較複雜、可設定 |
| 歷史處理 | 完全線性，每步附加訊息 | 支援不同歷史處理器 |
| 動作執行 | `subprocess.run`（無狀態 shell） | 具狀態的 shell 工作階段 |
| 設定 | 精簡（`.env` 與簡單 YAML） | 強大的 YAML 設定 |
| 沙盒與評測 | 更快、更簡單、更穩定 | 較有彈性 |
| 微調／RL 研究 | 較佳，不易過擬合特定代理框架 | 較不適用 |

## 8. 採用情形、版本與生態近況

- mini-swe-agent 為 SWE-bench 的純 bash 排行榜提供一致的代理框架，用於比較不同語言模型[^front]。
- 官方新聞指出 mini-swe-agent 已用於 Ramp SWE-Bench、在 DeepSWE 上勝過 Claude Code 與 Codex，且 Gemini 3 Pro 以 mini-swe-agent 在 SWE-bench Verified 達到 74%（2025-11-19）[^front]。
- 2025-08-19 的 SWE-bench 部落格文章展示「roulette 模式」：在每一步隨機切換 GPT-5 與 Sonnet 4 可提升表現，在 50 個實例上得分 39（單獨使用分別為 33 與 32），在完整 500 個實例上以交替方式達到 66.6%[^roulette]。這說明 mini-swe-agent 的簡潔架構適合進行這類模型混用實驗。
- 版本演進方面，v3.0.0 與 v3.1.0 於 2026-12-18 發佈，主要新增可設定的上下文管理與壓縮策略[^releases]。文件首頁仍標示「目前版本為 v2」並提供 v2 遷移指南，而 PyPI 與發布頁顯示已至 3.1.0，讀者使用時應以實際安裝版本為準[^front][^pypi][^releases]。
- 官方另提供 `minimal-agent.com` 教學，以約 50 至 60 行 Python 從零實作與 mini-swe-agent 相同原理的代理，涵蓋查詢模型、解析動作、以 `subprocess.run` 執行、系統提示、例外回饋與環境變數設定，並宣稱可依此達到最高 74% 的 SWE-bench Verified 成績[^minimal]。這常被用來理解 mini-swe-agent 原始碼與自建簡易代理。

## 9. 結論

mini-swe-agent 的典型使用方式可歸納為五類：一是以 `mini` 命令在終端機進行互動式編碼協助與問題修正；二是以 Python API 將代理嵌入自訂腳本或服務；三是以 `mini-extra swebench` 搭配 Docker 或 Singularity 進行 SWE-bench 批次評測與基準比較；四是以 Inspector 檢視 `.traj.json` 軌跡進行除錯；五是在研究上以其線性歷史與黑箱介面，作為微調與強化學習訓練（如 SkyRL、PSRL、VeRL uni-agent、SWE-smith）的代理框架。其典型設定為僅使用 bash、`confirm` 或 `yolo` 模式、搭配 LiteLLM 系列模型與 `step_limit`／`cost_limit` 上限，並依需要調整 YAML 設定與自訂元件。使用者若需要豐富工具或複雜歷史處理，官方建議改用 SWE-agent[^faq]。

## 參考文獻

[^readme]: SWE-agent. (n.d.). *mini-swe-agent* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/SWE-agent/mini-swe-agent

[^front]: mini-swe-agent. (n.d.). *mini-swe-agent documentation*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/

[^repo]: GitHub. (n.d.). *SWE-agent/mini-swe-agent repository metadata* [Data set]. Retrieved 2026-12-23, from https://api.github.com/repos/SWE-agent/mini-swe-agent

[^faq]: mini-swe-agent. (n.d.). *FAQ*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/faq/

[^quickstart]: mini-swe-agent. (n.d.). *Quickstart*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/quickstart/

[^mini]: mini-swe-agent. (n.d.). *Usage: Simple UI*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/usage/mini/

[^cookbook]: mini-swe-agent. (n.d.). *Cookbook*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/advanced/cookbook/

[^yaml]: mini-swe-agent. (n.d.). *YAML configuration*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/advanced/yaml_configuration/

[^local]: mini-swe-agent. (n.d.). *Local models*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/models/local_models/

[^swebench]: mini-swe-agent. (n.d.). *SWE-bench evaluation*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/usage/swebench/

[^inspector]: mini-swe-agent. (n.d.). *Inspector: Browse agent trajectories*. Retrieved 2026-12-23, from https://mini-swe-agent.com/latest/usage/inspector/

[^pypi]: mini-swe-agent. (2026-12-18). *mini-swe-agent* (Version 3.1.0) [Computer software]. PyPI. https://pypi.org/project/mini-swe-agent/

[^releases]: SWE-agent. (2026-12-18). *Releases*. GitHub. Retrieved 2026-12-23, from https://github.com/SWE-agent/mini-swe-agent/releases

[^roulette]: Lieret, K. (2025-08-19). *Roulette mode! Randomly switching between models at every step can boost performance*. SWE-bench. https://www.swebench.com/post-250820-mini-roulette.html

[^minimal]: Minimal Agent. (n.d.). *Building a minimal AI agent from scratch*. Retrieved 2026-12-23, from https://minimal-agent.com/

[^swesmith]: Yang, J., et al. (2025). *SWE-smith: Scaling data for software engineering agents*. arXiv. https://arxiv.org/abs/2504.21798

[^skyrl]: NovaSky-AI. (n.d.). *mini-SWE-agent*. SkyRL Documentation. Retrieved 2026-12-23, from https://docs.skyrl.ai/docs/examples/mini_swe_agent

[^psrl]: PSRL. (n.d.). *SWE agentic RL*. Retrieved 2026-12-23, from https://psrl.readthedocs.io/en/latest/examples/agentic_rl/swe/index.html

[^unagent]: verl-project. (n.d.). *Mini-swe-agent (black box harness)*. Uni-Agent. Retrieved 2026-12-23, from https://deepwiki.com/verl-project/uni-agent/5.3-mini-swe-agent-(black-box-harness)
