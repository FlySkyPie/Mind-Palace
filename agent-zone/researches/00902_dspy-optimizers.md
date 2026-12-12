# DSPy Optimizer（優化器）運作原理深度解析

## 摘要

DSPy 是一套用於建構大型語言模型（LLM）應用程式的框架，其核心主張是：開發者應該用「程式化」的方式描述任務（稱為 Signature 與 Module），而把「提示詞（prompt）該怎麼寫」以及「要用哪些範例（demonstration）」交給一套自動化演算法去調整。這套自動調整機制就叫做 **Optimizer（優化器）**，在舊版 DSPy 中稱為 **Teleprompter**。本文將說明 Optimizer 的整體運作模型、評分函式（metric）與資料集（trainset／valset）的角色、編譯（`compile()`）流程，並逐一拆解幾個代表性演算法：`LabeledFewShot`、`BootstrapFewShot`、`MIPROv2`、`GEPA`、`COPRO`、`SIMBA`、`BootstrapFinetune` 與 `BetterTogether`。本文為獨立文件，不需任何背景知識即可閱讀。

---

## 一、Optimizer 是什麼：核心概念

### 1.1 定位

DSPy 的 Optimizer 是一類演算法，負責**調整一個 DSPy 程式（program）的參數**，使其在指定指標上表現最好[^opt-doc]。這裡所謂「參數」指的是兩類東西：

- **提示詞指令（instructions）**：每個 Predictor 模組的自然語言指示。
- **少樣本示範（few-shot demonstrations）**：每個 Predictor 要附帶的輸入／輸出範例。
- **模型權重（LM weights）**：在支援微調的情況下，連模型本身的權重都能一起調整。

換句話說，Optimizer 會在「提示空間」與（可選的）「權重空間」中搜尋，而不是靠人手反覆試錯來改 prompt。

### 1.2 為什麼叫做「編譯」

DSPy 借用編譯器的比喻：你寫好程式（宣告式模組組合），然後呼叫 Optimizer 把程式「編譯」成針對特定任務、特定 LM 最佳化的版本。所有 Optimizer 共用同一組介面[^choosing]：

```python
import dspy

optimizer = dspy.SomeOptimizer(metric=your_metric, **config)
optimized_program = optimizer.compile(YOUR_PROGRAM, trainset=YOUR_TRAINSET)
```

其中：

- `YOUR_PROGRAM` 是要被優化的 **student（學生）程式**。
- `metric` 是評分函式。
- `trainset` 是訓練資料集。

回傳值是**一個全新的**已優化程式，原始程式不會被就地修改[^opt-doc]。

---

## 二、編譯流程的內部步驟

雖然每個 Optimizer 的演算法不同，但整體骨架一致[^opt-doc][^choosing]：

```mermaid
flowchart TD
    A[原始 student 程式] --> B[reset_copy: 深拷貝一份]
    B --> C{優化器專屬階段}
    C -->|BootstrapFewShot| D1[在 trainset 上跑程式<br/>收集通過 metric 的軌跡]
    C -->|MIPROv2| D2[產生指令與示範候選<br/>再用貝氏優化搜尋]
    C -->|GEPA| D3[反思 LM 讀取軌跡與回饋<br/>在 Pareto 前緣上演化]
    D1 --> E[用 metric 評分候選]
    D2 --> E
    D3 --> E
    E --> F[依分數挑選最佳候選]
    F --> G[回傳內含最佳參數的<br/>新 dspy.Module]
```

1. **`reset_copy()`**：Optimizer 先對 student 做深拷貝，清除任何先前編譯留下的旗標，確保原始物件不被污染[^opt-doc]。
2. **候選產生（Bootstrapping／Proposal）**：依優化器不同，產生示範、指令，或兩者兼具的候選集合。
3. **評估（Evaluation）**：用 metric 在 trainset 或 valset 上為候選打分。
4. **搜尋與選擇（Search／Selection）**：依候選分數挑出最佳者。
5. **回傳**：把最佳候選的參數寫入一個新的 `dspy.Module`，並在其上標記 `_compiled = True`[^opt-doc]。

> **重要設計決策**：`compile()` 回傳的是新副本，**原始 student 不會被 mutate**[^opt-doc]。這讓你可以安全地反覆編譯、比較不同優化器的結果。

---

## 三、三個關鍵輸入：Metric、Trainset、Student／Teacher

### 3.1 Metric（評分函式）

Metric 是任何符合以下簽章的可呼叫物件[^metrics]：

```python
metric(gold, pred, trace=None, pred_name=None, pred_trace=None) -> bool | float | dspy.Prediction
```

- **多數優化器**接受單純的 `bool` 或 `float`（數值越高越好）。
- **GEPA 額外要求**回傳 `dspy.Prediction(score=float, feedback=str)`，其中 `feedback` 是自然語言評語，會被反射 LM 讀取[^metrics][^gepa-overview]。
- 對含多個 predictor 的程式，GEPA 會對每筆範例呼叫 metric 兩次：一次在模組層級（聚合分數），一次針對正在被修改的 predictor（透過 `pred_name`、`pred_trace` 區分）[^gepa-overview]。

Metric 的品質直接決定優化上限：Optimizer 只會朝 metric 所獎勵的方向前進。若 metric 無法真正反映任務成功，優化就會「適得其反」。

### 3.2 Trainset 與 Valset（資料集）

- **Trainset**：一組 `dspy.Example` 物件（可含標籤或僅含輸入）。用途有三：引導軌跡（bootstrap）、評估候選、訓練微調模型[^opt-doc]。
- **Valset**：部分優化器（如 `BootstrapFewShotWithRandomSearch`、`GEPA`、`MIPROv2`）會另外接收驗證集，用於挑選最佳候選，避免在訓練集上過擬合。GEPA 若未提供 `valset`，預設會沿用 `trainset`，但官方警告這可能導致過擬合[^gepa-overview]。

### 3.3 Student 與 Teacher（學生與老師）

- **Student**：你正在優化的 DSPy 程式。
- **Teacher**：一個可選的、通常是更強的程式／LM，用於在 bootstrap 階段產生更高品質的軌跡。在 `BootstrapFewShot` 中，若未指定 teacher，會預設為 `student.deepcopy()`，並先套用 `LabeledFewShot` 讓 teacher 手上有範例可用[^bootstrap-family]。

```mermaid
flowchart LR
    T[Teacher 程式<br/>較強 LM 或 student 副本] -->|產生軌跡| M{metric 過濾}
    M -->|通過| D[組裝成 demonstration]
    M -->|不通過| X[丟棄]
    D --> S[Student 程式<br/>寫入 demos / instructions]
    S --> O[已編譯程式]
```

---

## 四、Optimizer 全家族分類

DSPy 官方文件把 Optimizer 依「調整什麼」分成幾大類[^opt-doc]：

| 類別 | Optimizer | 調整對象 | 一句話說明 |
|---|---|---|---|
| 自動少樣本學習 | `LabeledFewShot` | 示範 | 不呼叫 LM，直接抽 k 筆標籤範例當 demos 的基準線 |
| | `BootstrapFewShot` | 示範 | 跑程式、用 metric 過濾，只留通過的軌跡當 demos |
| | `BootstrapFewShotWithRandomSearch`（`BootstrapRS`） | 示範 | 多次隨機搜尋 bootstrap，在 valset 上挑最佳 |
| | `KNNFewShot` | 示範 | 推論時取輸入的 k 個最近鄰當臨時 demos |
| 自動指令優化 | `COPRO` | 指令 | 廣度優先的指令提案與爬山搜尋 |
| | `MIPROv2` | 指令＋示範 | 先 bootstrap，再產生「有根據」的指令，最後貝氏優化搜尋組合 |
| | `SIMBA` | 指令／示範 | 像 mini-batch SGD 一樣，鎖定最差範例來修補 |
| | `GEPA` | 指令 | 用反思 LM 讀軌跡與回饋，在 Pareto 前緣上演化 |
| 自動微調 | `BootstrapFinetune` | 權重 | 用 bootstrap 出的成功軌跡微調 LM 權重 |
| 程式變換 | `Ensemble` | 組合 | 把多個已編譯程式並行執行再歸納（預設多數決） |
| 後設優化器 | `BetterTogether` | 混合 | 依序串接多個優化器（如 prompt→weight→prompt） |
| 其他 | `InferRules` | 指令 | 讓 teacher 從 demos 歸納自然語言規則並附加到指令 |
| | `AvatarOptimizer` | 指令 | 為 agent／工具使用任務設計，依 metric 切分正負範例 |

> **註**：坊間有時提到 `SignatureOptimizer`，但這個名稱在官方文件與程式碼中並不存在[^opt-doc]。另有 `BootstrapFinetune` 別名相關的舊稱呼也需以官方文件為準。

---

## 五、深入拆解：BootstrapFewShot

`BootstrapFewShot` 是最常用、也最適合作為第一步嘗試的 Optimizer[^choosing]。其步驟如下[^bootstrap-family]：

### 5.1 逐步流程

1. **初始化 teacher**：若未傳入 `teacher=`，使用 `student.deepcopy()`。若 teacher 尚未編譯且 `max_labeled_demos > 0`，先對它套用 `LabeledFewShot(k=max_labeled_demos)`，讓 teacher 有範例可參考。
2. **掃過 trainset**：對每筆範例最多嘗試 `max_rounds` 次：
   - 先從每個 predictor 的示範清單中**移除當前這筆範例**，防止 teacher 靠「偷看答案」通過。
   - 以 `rollout_id=round, temperature=1.0` 呼叫 teacher（提高溫度並繞過 LM 快取，產生多樣軌跡）。
3. **用 metric 評分**：呼叫 `metric(example, prediction, trace)`。回傳為真（或浮點數 `>= metric_threshold`）即視為通過。
4. **從通過軌跡抽取 demos**：對通過軌跡中的每次 predictor 呼叫，組出 `dspy.Example(augmented=True, **inputs, **outputs)`。
5. **指派 demos**：對每個 predictor：
   - 前 `max_bootstrapped_demos` 個名額 → 放 bootstrap 出來的成功軌跡。
   - 其餘名額（至 `max_labeled_demos`）→ 放原始的標籤範例，作為對抗過擬合的「壓艙石」。
6. **回傳**：把 demos 寫入 `predictor.demos` 的新編譯模組。

### 5.2 關鍵參數

- `max_bootstrapped_demos=4`：每個 predictor 自行生成的通過軌跡數。
- `max_labeled_demos=16`：示範名額總數（bootstrap ＋ 原始範例）。
- `max_rounds=1`：每筆範例重試次數，越高越有機會通過，但成本呈線性成長。
- `teacher_settings=None`：在 teacher 呼叫期間覆蓋 `dspy.settings` 的字典。

### 5.3 隨機搜尋變體

`BootstrapFewShotWithRandomSearch` 在此基礎上追加[^bootstrap-family]：

- `num_candidate_programs=16`：嘗試幾次 bootstrap。
- 固定三個種子：zero-shot（`-3`）、純 `LabeledFewShot`（`-2`）、未洗牌的 bootstrap（`-1`）。
- 其餘種子會洗牌 trainset 並變動 bootstrap 數量。
- 全部候選在 valset 上評估，回傳分數最高者。

---

## 六、深入拆解：MIPROv2

MIPROv2（Multiprompt Instruction PRoposal Optimizer Version 2）**同時**優化指令與少樣本示範，並用貝氏優化（Bayesian Optimization）搜尋最佳組合[^mipro]。它分為三個階段：

### 階段一：Bootstrap 少樣本示範

隨機從 trainset 抽樣，跑過程式，只有 metric 通過的軌跡才保留為候選示範，最後產生 `num_candidates` 組示範集（每組含 `max_bootstrapped_demos` 個 bootstrap 範例與 `max_labeled_demos` 個基本範例）[^mipro]。

### 階段二：有根據的指令提案（Grounded Instruction Proposal）

指令提案器會收到豐富的上下文，包括[^mipro]：

1. 訓練資料集屬性的摘要。
2. LM 程式碼與被鎖定 predictor 的摘要。
3. Bootstrap 出的少樣本範例（作為參考輸入／輸出）。
4. 隨機抽樣的「提示（tip）」（例如「be creative」「be concise」），用來探索特徵空間。

這些上下文交給 `prompt_model`（通常是更強的 LM），產生高品質的指令候選。

### 階段三：貝氏優化搜尋

- 使用 **TPE（Tree-structured Parzen Estimator）**，與 hyperopt 所用方法相同，來找指令與示範的最佳組合[^mipro]。
- 執行 `num_trials` 次試驗；當 `minibatch=True` 時，每次試驗只在 trainset 的 **minibatch**（大小 `minibatch_size`）上評估。
- 每 `minibatch_full_eval_steps` 步，會把當前最佳組合拿到完整驗證集上評估一次。
- 每輪結果會更新代理模型（surrogate model），讓後續提案越來越好。
- 最後回傳在完整驗證集上聚合表現最佳的程式。

### `auto` 預算設定

`auto` 參數（`"light"`、`"medium"`、`"heavy"`）會自動換算成提案數與評估次數的預算[^mipro]：`light` 最省（約 6 個候選），`medium` 為預設平衡點，`heavy` 做更多試驗。

---

## 七、深入拆解：GEPA（反思式提示演化）

GEPA（Genetic-Pareto）是近年最受關注的 Optimizer 之一，其論文《GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning》已被 ICLR 2026 接受為 Oral[^gepa-paper]。核心主張是：與其用稀疏純量獎勵做強化學習（RL），不如**用自然語言學習**——把 LLM 系統的中間輸出（推理鏈、工具呼叫、錯誤訊息、評估記錄）餵給一個「反思 LM」去診斷並改進指令[^gepa-paper]。

### 7.1 演算法步驟

```mermaid
flowchart TD
    A[初始化候選池<br/>僅含未優化程式] --> B[從 Pareto 前緣抽樣一個候選]
    B --> C[抽一個 minibatch 範例]
    C --> D[在 minibatch 上執行<br/>收集完整軌跡]
    D --> E[選擇要改進的模組<br/>預設 round-robin]
    E --> F[呼叫回饋函式 μf<br/>取得分數 + 文字回饋]
    F --> G[反思 LM 讀取<br/>當前提示+軌跡+分數+回饋]
    G --> H[提出新指令]
    H --> I{在 minibatch 上<br/>分數有進步?}
    I -->|是| J[在完整 Pareto 驗證集評估<br/>加入候選池]
    I -->|否| K[丟棄]
    J --> L{預算耗盡?}
    K --> L
    L -->|否| B
    L -->|是| M[回傳驗證集上聚合最佳者]
```

1. **初始化**：候選池 `𝒫` 僅含未優化的基礎程式。
2. **迴圈**（直到 rollout 預算耗盡）：
   - 從 **Pareto 前緣**抽樣一個候選（見下節）。
   - 從訓練集抽一個 minibatch（預設大小 3）。
   - 執行候選，捕獲完整軌跡（推理、工具呼叫、模組輸出）。
   - 選擇要改進的目標模組（預設 round-robin；或 `"all"` 一次更新所有 predictor）。
   - 呼叫回饋函式 `μf`，取得分數**加上**豐富文字回饋。
   - **反思 LM** 收到 `(當前提示, 軌跡, 分數, 回饋文字)`，被要求診斷問題並提出新指令。
   - 在相同 minibatch 上重跑新候選；若進步，就在完整 Pareto 驗證集上評估並加入候選池。
3. **可選的合併（Merge／crossover）**：把不同優化血脈中表現最好的模組組合起來，融合互補策略。
4. **回傳**：驗證集上聚合表現最佳的候選。

### 7.2 Pareto 前緣選擇

這是 GEPA 最關鍵的創新之一[^gepa-paper]：

1. 對每個訓練／驗證實例 `i`，記錄在該實例上得分最高的候選，形成**逐實例 Pareto 集合**。
2. 移除被嚴格支配的候選（存在另一候選在所有實例上都不差、至少一個實例更好）。
3. 從剩下的非支配（Pareto 最優）集合中，依「贏得多少實例」為機率進行隨機抽樣。

這確保 GEPA 保留**多樣化的致勝策略**，而非過早收斂。論文顯示此舉帶來 +12.44% 的聚合改進，明顯優於貪婪選擇的 +6.05% 與 beam search 的 +5.11%[^gepa-paper]。

### 7.3 反思 LM 與回饋通道

- **反思 LM**：一個獨立、通常更強的 LLM，本身不執行任務，只負責閱讀執行軌跡並提供診斷與提示改進。它會分析成功與失敗、把成敗歸因到特定提示元素（隱式信用分配），再提出修訂版的指令[^gepa-paper]。
- **回饋通道**：GEPA 是唯一會讀取 metric 回傳中 `feedback` 欄位的優化器。沒有提供回饋時，會退化為 `"This trajectory got a score of {score}."`[^gepa-overview]。
- 其他參數：`reflection_minibatch_size=3`（每次變異顯示給反思 LM 的低分範例數）、`skip_perfect_score=True`（滿分範例退出反思），`use_merge=True`（交叉合併）[^gepa-overview]。

### 7.4 多目標與測試時搜尋

- Metric 可回傳 `objective_scores`（如 `{"quality": ..., "privacy": ..., "cost": ...}`），並用 `frontier_type` 設定 `"instance"`（預設）、`"objective"`、`"hybrid"` 或 `"cartesian"`[^gepa-overview]。
- **推論時搜尋（inference-time search）**：把 `valset` 設為評估批次並開啟 `track_best_outputs=True`，即可把 GEPA 當作測試時搜尋機制使用[^gepa-overview]。
- `optimized_program.detailed_results` 是 `DspyGEPAResult` 資料類別，可取出候選、父代、聚合分數、逐實例分數、Pareto 前緣資訊與預算使用情形[^gepa-overview]。

### 7.5 論文實證結果

- 相較使用 24,000 次 rollout 的 GRPO，最多**用少 35 倍的 rollout** 就可**勝出 20%**[^gepa-paper]。
- 相較 MIPROv2 勝出超過 10%（例如 AIME-2025 上 +12%）。
- 聚合收益 +13.33%，明顯優於 MIPROv2 的 +5.64%。
- GEPA 優化出的提示詞可比 MIPROv2 短上 9.2 倍。
- 跨模型泛化：用 Qwen3-8B 優化出的提示可轉移到 GPT-4.1-Mini，且勝過直接在 GPT-4.1-Mini 上優化的基準[^gepa-paper]。

---

## 八、其他重要 Optimizer

### 8.1 COPRO

COPRO 採**廣度優先**的指令提案：在每個深度層級 `depth`，為每個 predictor 產生 `breadth` 個候選指令，逐一評分並保留最佳者，形成爬山（hill-climbing／座標上升）搜尋[^opt-doc]。

### 8.2 SIMBA

SIMBA 帶有 mini-batch 隨機梯度下降的風格：抽一個 minibatch，找出分數最差的範例，然後針對它們提出「指令修補」或「新示範」[^opt-doc]。

### 8.3 BootstrapFinetune

先用 bootstrap 收集成功軌跡（概念與 `BootstrapFewShot` 類似），再把這些軌跡當作訓練資料去**微調 LM 的權重**。需要一個可微調的 LM[^opt-doc]。

### 8.4 Ensemble

把多個已編譯的程式合併成一個，平行執行後歸納（預設為多數決）[^opt-doc]。

### 8.5 BetterTogether（後設優化器）

依設定的策略順序執行多個優化器，例如 `"p -> w -> p"` 代表「提示 → 權重 → 提示」。預設策略使用 `BootstrapRS` 優化提示、`BootstrapFinetune` 優化權重[^opt-doc]。

### 8.6 InferRules 與 AvatarOptimizer

- `InferRules` 延伸 `BootstrapFewShot`：請 teacher LM 讀取 bootstrap 出的示範，歸納出 `num_rules` 條自然語言規則，附加到每個 predictor 的指令後[^opt-doc]。
- `AvatarOptimizer` 專為 agent／工具使用任務設計：依 metric 把 trainset 切成正／負範例，請 LM 提出能解釋兩者差異的指令修改[^opt-doc]。

---

## 九、如何挑選 Optimizer

DSPy 官方建議的決策軸有兩條：**「你缺的是指令還是示範？」** 以及 **「metric 是否提供豐富回饋？」**[^choosing]。實務上的推薦如下[^choosing][^gepa-overview]：

| 情境 | 建議 Optimizer |
|---|---|
| 首次嘗試、資料約 10 筆 | `BootstrapFewShot`（最安全的起點） |
| 指令與示範都還很弱、且預算充足 | `MIPROv2` 或 `GEPA` |
| metric 能提供豐富文字回饋 | `GEPA`（唯一能吃 `feedback` 的優化器） |
| 不同輸入適合不同示範 | `BootstrapRS` 或 `KNNFewShot` |
| 純提示優化已到瓶頸 | `BootstrapFinetune`（改微調權重） |
| 需要組合多個已優化版本 | `Ensemble` |

```mermaid
flowchart TD
    Q{metric 是否提供<br/>文字回饋?} -->|是| G[GEPA]
    Q -->|否| R{缺指令還是示範?}
    R -->|示範| B[BootstrapFewShot / BootstrapRS]
    R -->|指令| M[MIPROv2 / COPRO / SIMBA]
    R -->|兩者| M2[MIPROv2]
```

---

## 十、DSPy 3.x 的版本變化

截至 2026 年，DSPy 已進入 3.x 系列，與 Optimizer 相關的重要變動包括：

- **3.4.1**：`InstructionProposer` 成為 **GEPA 的預設指令提案器**。舊版用原始提示與反引號擷取；新版改用 `dspy.Predict` 搭配 `JSONAdapter`，以結構化方式產生反思範例。同時規定**反思 LM 必須是能輸出 JSON 的 `dspy.LM`**，純函式不再可用。即便相同隨機種子，優化結果也可能與 3.4.0 不同。GEPA、RLM 與 Flex 也在此時**從實驗性畢業**[^releases]。
- **3.5.0**：`XMLAdapter` 成為**預設 Adapter**，改變了提示與輸出契約[^releases]。
- **GEPA 是否為「預設優化器」？** 否。GEPA 並非 DSPy 對所有情境自動選用的預設優化器；它仍是多個選項之一，官方在「如何挑選」文件裡仍把 `BootstrapFewShot` 列為安全的首次嘗試。GEPA 之所以被稱為「預設」，僅限於它是 GEPA 優化器**自身內部**的預設指令提案器[^releases][^choosing]。

---

## 十一、批判性反思

- **來源權威性**：本文主要依據 Stanford NLP 團隊維護的 DSPy 官方文件與 API 參考，以及 GEPA 的 arXiv 論文（已通過 ICLR 2026 審查），權威性高。DSPy 生態演進快速，`auto` 預算的具體數值、類別名稱可能在次版本間變動，實務上應以安裝版本的官方文件為準。
- **利害關係**：DSPy 與 GEPA 的主要作者群高度重疊（多數來自 UC Berkeley、Stanford、MIT），且 GEPA 論文對自家演算法相對 MIPROv2、GRPO 的比較結果偏向有利。這些基準比較雖有第三方審查把關，但讀者仍應意識到潛在的作者偏差。
- **時效性**：GEPA 論文 v2 於 2026-02-14 修訂，DSPy 3.5.0 相關敘述亦為近期變動，部分網路教學可能仍停留在舊版（如仍稱 Teleprompter，或使用已移除的 API）。
- **尚未充分驗證之處**：`auto` 預算到 `num_candidates`／`num_trials` 的精確對應數值，在不同文件中描述略有出入，本文以官方 API 文件為主並標註近似值。

---

## 參考文獻

[^opt-doc]: Stanford NLP. (n.d.). *Optimizers*. DSPy Documentation. Retrieved 2026-11-12, from https://github.com/stanfordnlp/dspy/blob/main/docs/docs/learn/optimization/optimizers.md

[^choosing]: Stanford NLP. (n.d.). *Choosing an optimizer*. DSPy Documentation. Retrieved 2026-11-12, from https://dspy.ai/current/diving-deeper/choosing-an-optimizer/

[^mipro]: Stanford NLP. (n.d.). *MIPROv2*. DSPy API Documentation. Retrieved 2026-11-12, from https://github.com/stanfordnlp/dspy/blob/main/docs/docs/api/optimizers/MIPROv2.md

[^bootstrap-family]: Stanford NLP. (n.d.). *The BootstrapFewShot family*. DSPy Documentation. Retrieved 2026-11-12, from https://dspy.ai/current/diving-deeper/bootstrap-fewshot-family/

[^gepa-overview]: Stanford NLP. (n.d.). *GEPA overview*. DSPy API Documentation. Retrieved 2026-11-12, from https://github.com/stanfordnlp/dspy/blob/main/docs/docs/api/optimizers/GEPA/overview.md

[^gepa-in-depth]: Stanford NLP. (n.d.). *GEPA in depth*. DSPy Documentation. Retrieved 2026-11-12, from https://dspy.ai/current/diving-deeper/gepa-in-depth/

[^metrics]: Stanford NLP. (n.d.). *Metrics and evaluation*. DSPy Documentation. Retrieved 2026-11-12, from https://github.com/stanfordnlp/dspy/blob/main/docs/docs/diving-deeper/metrics-and-evaluation.md

[^gepa-paper]: Agrawal, L. A., Tan, S., Soylu, D., Ziems, N., Khare, R., Opsahl-Ong, K., Singhvi, A., Shandilya, H., Ryan, M. J., Jiang, M., Potts, C., Sen, K., Dimakis, A. G., Stoica, I., Klein, D., Zaharia, M., & Khattab, O. (2025). *GEPA: Reflective prompt evolution can outperform reinforcement learning*. arXiv. Retrieved 2026-11-12, from https://arxiv.org/abs/2507.19457

[^releases]: Stanford NLP. (n.d.). *Releases*. DSPy GitHub Repository. Retrieved 2026-11-12, from https://github.com/stanfordnlp/dspy/releases
