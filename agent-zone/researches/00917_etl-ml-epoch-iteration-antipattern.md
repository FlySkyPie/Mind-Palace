# 在 ETL 框架（以 Luigi 為例）中處理機器學習迭代訓練：為何「一個 epoch 一個 task」是反模式，以及正確的做法

## 摘要

想像一個常見需求：用 Luigi 這類批次 ETL／工作流程編排器（workflow orchestrator）來跑機器學習訓練。使用者直覺地想：「既然框架是拿來串接 task 的，那我是不是可以建立一個 `epoch=10` 的 task，並讓它 require `epoch=9` 的 task，再 require `epoch=8`，如此層層往後展開，把整個訓練迴圈拆成一長串 task？」

**短答：這是一個反模式（anti-pattern），不建議這樣做。** 這個做法之所以錯，不是因為語法寫不出來，而是因為它違背了這類框架的三個核心設計前提：（一）DAG 必須在解析期（parse time）就靜態確定；（二）每個 task 必須是可冪等（idempotent）且確定的（deterministic）；（三）DAG 不允許循環，而「一直訓練到收斂」本質上是一個**迴圈**，其迭代次數只有在執行期才會知道。Luigi 官方文件的設計限制章節明言其「focus is on batch processing」[^luigi-design]，而社群對「把迭代式訓練拆成 Luigi task」的提案直接被標記為 `wontfix`[^gh2643]。

**正確做法：把整個訓練迴圈（epoch loop）收進「單一 task」的 `run()` 方法內，讓框架只負責編排外層的資料前處理、訓練、評估、部署；迭代的細節與進度則交給實驗追蹤工具（MLflow、Weights & Biases、Optuna、Ray Tune）或支援任務內檢查點（intra-task checkpoint）的框架（Metaflow、Flyte）處理。** 若真的需要「迴圈」語意，Apache Airflow 3.4 之後提供了原生 Task Loops 功能，才是官方認可的表達方式[^airflow-loops]。

---

## 1. 名詞釐清：編排器（orchestrator）與實驗（experiment）是兩種不同東西

在討論之前，必須先分清楚兩種系統的職責差異。這是一個反覆出現在各家文件中的區分：

| 面向 | 工作流程編排器（Luigi、Airflow、Prefect） | 實驗管理／超參數搜尋（MLflow、Optuna、Ray Tune、W&B） |
|---|---|---|
| 工作單位 | Task／Operator：一次資料轉換 | Run／Trial／Study：一次訓練設定 |
| 執行次數 | 每次排程執行一次 DAG | `study.optimize(n_trials)` 跑 N 個 trial |
| 狀態 | 成功／失敗（任務層級） | 保存所有 trial 的歷史與指標 |
| 迭代語意 | 靜態圖，拓樸不變 | 內建迭代、剪枝（pruning）、早停 |
| 產出粒度 | 檔案、資料列 | 逐步（per-step／per-epoch）指標、artifact |

這一區分貫穿了後續所有論證。MLflow 的核心概念是 **run**——「executions of some piece of data science code, for example, a single `python train.py` execution」，而 **experiment** 是「groups together runs and models for a specific task」[^mlflow-tracking]。W&B 的標準範式則是在一個 run 內「Log metrics over time in a training loop」[^wandb-track]。Optuna 的 **study** 定義為「a set of trials」，並提供 `optimize()`、`ask()`／`tell()` 來管理迭代[^optuna-study]。Ray Tune 的六大元件中，**trials** 與 scheduler 的存在，正是為了「stop, pause, or tweak the hyperparameters of running trials」[^ray-tune-concepts]。

換句話說，**迭代是這些工具的內建職責，而不是編排器的職責**。

```mermaid
graph LR
    A[資料前處理<br/>ETL task] --> B[訓練 task<br/>run 內含 epoch 迴圈]
    B --> C[評估 task]
    C --> D[部署 / 註冊模型]
    B -.每 epoch 上報指標.-> E[(MLflow / W&B / Optuna)]
    E -.早停 / 剪枝決策.-> B
```

上圖的關鍵在於：**epoch 迴圈被包在「訓練 task」的內部**（虛線是上報與回饋，而不是 task 依賴），對外層編排器而言，訓練就是一個黑盒子任務。

---

## 2. 為何「一個 epoch 一個 task」是反模式

### 2.1 DAG 必須在解析期靜態確定，但迭代次數是執行期才知道的

Luigi 的概念模型「similar to GNU Make where you have certain tasks and these tasks in turn may have dependencies on other tasks」[^luigi-index]，其依賴圖是透過追蹤 `requires()` 鏈建立的。這意味著圖的形狀必須在**排程之前**就被完整推導出來。

如果你寫：

```python
for e in range(MAX_EPOCHS):
    TrainEpoch(epoch=e)  # 依賴 TrainEpoch(epoch=e-1)
```

這個 `for` 迴圈是在**解析期**展開的，所以你必須在程式被解析時就知道 `MAX_EPOCHS`。但真實的訓練往往是「一直訓練到驗證損失不再改善」的早停（early stopping），執行期可能在第 30 個 epoch 就停止——此時你已經靜態建立了 100 個 task 節點，其中 70 個永遠不會執行，白白造成排程器負擔。Luigi 已提醒「The assumption is that each task is a sizable chunk of work」，且「it's not meant to scale beyond tens of thousands」[^luigi-design]。Airflow 官方文件對此也有明確建議：應盡量「keep the topology (the layout) of your Dag tasks relatively stable; dynamic Dags are usually better used for dynamically loading configuration options or changing operator options」[^airflow-dags]。

```mermaid
graph LR
    subgraph 反模式[反模式：每個 epoch 一個 task]
        E1[epoch 0] --> E2[epoch 1] --> E3[epoch 2] --> ED[...] --> E100[epoch 99]
    end
```

當早停發生在 epoch 29，後續 70 個節點即成為無意義的排程負擔。

### 2.2 違反冪等性與確定性要求

Luigi 對動態依賴（在 `run()` 中 `yield` 其他 task）有明確要求：「you should make sure your Task.run method is idempotent. (This is good practice for all Tasks in Luigi, but especially so for tasks with dynamic dependencies)」[^luigi-tasks]。而且，動態依賴還附帶一個嚴重的限制：「the Task.run method will resume from scratch each time a new task is yielded」[^luigi-tasks]。

一個 epoch 的訓練結果，取決於前一個 epoch 的模型權重——這是**有狀態（stateful）**且**天生非冪等**的。重跑 `epoch=5` 若沒有明確載入 `epoch=4` 的檢查點，就無法重現相同結果。這與 ETL 假設「相同輸入永遠產生相同輸出、可以安全重跑」的模型直接衝突。

### 2.3 Luigi 社群的態度：提案被標為 `wontfix`

在 Luigi 的 GitHub 上，最貼近此情境的討論是 Issue #2643「Optimize pipeline parameters」。其中有使用者直接指出：

> 「I wouldn't make CV logic as a luigi task due to it's probably iterative and unidempotent nature, but if you want to, you could benefit from luigi's dynamic dependencies, with your CV task yielding a set of train-test tasks at each iteration but keep in mind, that the `run` function will be rerun from scratch each time next dependency chunk is resolved.」[^gh2643]

該 issue 最終被標記為 **`wontfix`**——這是專案明確表達「此用途超出 Luigi 的預期範疇」的訊號。另一則 Issue #3118 則展示了以 `n_epochs` 作為參數建立 `TrainModel` task 的實例，暴露出以參數化 task 表達訓練迴圈時的各種困難[^gh3118]。值得注意的是，Luigi 官方文件**從未**出現「Luigi 不適合迭代式演算法」這類直白字句；但設計限制章節明言其「focus is on batch processing so it's probably less useful for near real-time pipelines or continuously running processes」[^luigi-design]，這已足以說明迭代式訓練並非其設計目標。

### 2.4 Airflow 的對照：核心開發者稱之為「completely unmaintainable」

Airflow 社群對同一問題有更直白的表態。在 GitHub Discussion #21726 中，核心貢獻者 Jarek Potiuk 評論「以迴圈濫用 task 依賴」的做法：

> 「What you've done is completely unmaintainable and is really trying to use hammer to turn the screw. Probably you can do it if you try hard enough, but does it make sense? Not at all. Better use screwdriver.」[^potiuk-21726]

並補充建議：

> 「Simply treat DAG Run as single loop pass and control it externally. You need to do it anyway, because you need to know when to stop/start experiment.」[^potiuk-21726]

這段話點出了核心問題：**「何時停止／開始」的判斷本身就是迴圈控制邏輯，而 DAG 不是表達迴圈控制的合適抽象**。

---

## 3. 正確的做法

### 3.1 首選：把整個 epoch 迴圈收進單一 task 的 `run()` 內

最簡單也最穩健的方式，是讓一個 task 內部跑完所有 epoch：

```python
import luigi

class TrainModel(luigi.Task):
    def requires(self):
        return PreprocessData()          # 外層依賴仍是靜態 DAG

    def output(self):
        return luigi.LocalTarget("model.pt")

    def run(self):
        model = build_model()
        for epoch in range(MAX_EPOCHS):   # 迭代完全在 task 內部
            loss = train_one_epoch(model)
            log_metric("loss", loss, step=epoch)   # 上報給實驗追蹤工具
            if early_stopping(loss):
                break
        save_checkpoint(model, self.output().path)
```

對編排器而言，這只是一個「產出 `model.pt`」的任務；DAG 維持靜態、可重跑、拓樸穩定。這也正是 Airflow 官方在面對「迴圈」需求時，最推薦的替代方案[^astronomer-loops]。

### 3.2 加入檢查點（checkpoint）與可續跑性

若單一 task 執行時間很長，怕中途失敗要重來，應在 task **內部**做檢查點，而非把 epoch 拆成 task。Metaflow 的 `@checkpoint` 正是此用途——它「checkpoint the flow's state at step boundaries」，並支援「train a model for a few epochs, interrupt training, change code, and use the resume command to resume training from the latest checkpoint」[^metaflow-checkpoint]。Flyte 的 intra-task checkpoint 更直接以 epoch 為節奏，文件寫道「Saving repeatedly overwrites the same checkpoint object, so the cost of frequent checkpointing is upload bandwidth, not unbounded storage growth. Checkpoint how often you can afford to lose work: **every epoch is typical for training loops.**」[^flyte-checkpoint]

這是一個關鍵洞見：**「以 epoch 為單位的持久化」是正確的，但持久化的載體是 checkpoint 檔案，而不是 DAG 節點。**

### 3.3 用專門的實驗管理工具處理迭代與超參數搜尋

迭代的最佳歸屬是實驗管理工具。MLflow 以 run 為單位、支援巢狀 run 做超參數網格搜尋[^mlflow-tracking]；Optuna 以 study／trial 為單位並提供 `optimize()`、`ask()`／`tell()`[^optuna-study]；Ray Tune 以 trainable、search algorithm、scheduler、trial 為核心[^ray-tune-concepts]，且與 MLflow／W&B 有原生整合（`MLflowLoggerCallback`、`WandbLoggerCallback`）[^ray-tune-concepts]。

正確架構是：**編排器觸發一個任務，該任務呼叫實驗工具，實驗工具在內部掌握整個 trial／epoch 迴圈。**

```mermaid
graph TD
    A[Luigi / Airflow DAG] -->|觸發| B[單一訓練 task]
    B --> C[呼叫 Optuna study / Ray Tune Tuner]
    C --> D{迭代 epoch / trial}
    D -->|每步上報| E[(MLflow / W&B)]
    D -->|早停 / 剪枝| D
    D -->|完成| F[註冊最佳模型]
```

### 3.4 進階：若你確實需要編排器層級的迴圈語意

如果需求是「讓編排器能逐次觀察每個迭代」，Apache Airflow 3.4 之後提供了原生 **Task Loops**。官方文件特意解釋了「迴圈如何存在於有向無環圖中」：

> 「Before we go any further, it is worth addressing one thing: 'How can you have loops in a Dag, given Dag stands for Directed Acyclic Graph'. The answer to that is by being very careful. Essentially, there is no dependency loop introduced, the tasks in the Dag still do form a cycle-free graph. The looping nature is handled at runtime only.」[^airflow-loops]

且 AIP-111 強調其有界性：「Airflow constrains dynamism to the loop count and the stop condition: the steps inside the loop stay deterministic, observable per iteration in the Grid, versioned, and bounded by a hard cap.」[^aip111] Astronomer 的文件亦將「訓練機器學習模型，每次迭代訓練一個或多個 epoch」列為 Task Loops 的標準用例[^astronomer-loops]。相對地，動態任務映射（dynamic task mapping）**不是**用來做循序迴圈的——官方清楚區分：「Repeat a group of tasks, each iteration building on the result of the previous one, until a condition is met → Loops」[^airflow-loops-mapped]。

---

## 4. 反方觀點：什麼情況下「一個 epoch 一個 task」其實說得通？

為求公允，也存在一些讓此模式「部分合理」的邊界情境：

1. **迭代次數極小且事先固定。** 例如只需要固定跑 3 個階段的課程學習（curriculum learning），且不會早停——此時靜態展開 3 個 task 並無害處。
2. **需要在編排器層級做 per-epoch 的可觀測性與人工介入。** 例如每個 epoch 後要人工審核、或要跨系統協調資源。此時 Airflow 的 Task Loops[^airflow-loops] 才是正解，而非手寫依賴鏈。
3. **研究性、一次性、可接受不可重跑的實驗。** 但即使如此，Luigi 的冪等性假設與 `wontfix` 定位[^gh2643]仍讓它成為彆扭的選擇。

即便如此，這些情境的正解仍是「有界的迴圈原語」（如 Task Loops）或「單一任務內的迴圈」，而不是「手動建立 N 個 task 並兩兩相連」。

---

## 5. 決策指引

```mermaid
flowchart TD
    Q1{迭代次數是否<br/>執行期才知道？} -->|是| A1[把迴圈收進單一 task<br/>或以實驗工具管理]
    Q1 -->|否，且事先固定| Q2{是否需要編排器<br/>逐次觀測每個迭代？}
    Q2 -->|是| A2[使用具備有界迴圈原語的框架<br/>如 Airflow 3.4+ Task Loops]
    Q2 -->|否| A3[單一 task 內迴圈即可<br/>或直接固定展開少量 task]
    A1 --> A4[搭配 checkpoint 續跑<br/>與 MLflow / Optuna 追蹤]
```

| 做法 | 解析期需知迭代數 | 支援執行期早停 | 官方立場 |
|---|---|---|---|
| 手動建立 epoch task 依賴鏈 | 需要 | 差 | 反模式（Airflow 核心開發者稱 unmaintainable[^potiuk-21726]；Luigi 提案 wontfix[^gh2643]） |
| 清除並重跑 task 以模擬迴圈 | 不需要 | 可，但脆弱 | 不建議[^potiuk-21726] |
| 單一 task 內含 epoch 迴圈 | 不需要 | 佳 | 推薦[^astronomer-loops] |
| 有界迴圈原語（Airflow Task Loops） | 不需要 | 佳，且可觀測 | 官方一級功能[^airflow-loops] |
| 實驗工具（MLflow／Optuna／Ray Tune）＋編排器外層 | 不需要 | 最佳（含剪枝） | 最佳實務[^mlflow-tracking][^optuna-study][^ray-tune-concepts] |

---

## 6. 結論

回到原始提問：「建立一個 `epoch=10` 的 task 並 require `epoch=n-1` 的 task，層層 spawn 出滿足 epoch 的任務——這樣正確嗎？」

**不正確，這是反模式。** 具體理由有三：

1. **靜態 DAG vs 動態迭代數**：這類框架要求圖在解析期確定，而 ML 訓練的迭代次數（早停）只有執行期才知道；為此展開的長鏈 task 大多成為無用節點，且違反 Luigi「每個 task 應是有份量的工作」的假設[^luigi-design]。
2. **冪等性與確定性衝突**：Luigi 要求 task 冪等[^luigi-tasks]，但一個 epoch 依賴前一 epoch 的權重，天生有狀態且非冪等；動態依賴還會「每次 yield 就從頭重跑」[^luigi-tasks]，讓問題雪上加霜。
3. **正確抽象錯位**：迭代控制（何時停止、剪枝、超參數搜尋）是實驗管理工具的職責[^mlflow-tracking][^optuna-study][^ray-tune-concepts]，而非 DAG 編排器的職責；社群也因此將此類提案標為 `wontfix`[^gh2643]。

**建議的落地方式：**
- 讓**單一訓練 task** 內部跑完 epoch 迴圈，對外層編排器呈現為一個黑盒任務[^astronomer-loops]。
- 在 task **內部**以 checkpoint 支援中斷續跑（Metaflow `@checkpoint`[^metaflow-checkpoint]、Flyte intra-task checkpoint[^flyte-checkpoint]）。
- 以 **MLflow／W&B／Optuna／Ray Tune** 追蹤每步指標與超參數搜尋[^mlflow-tracking][^wandb-track][^optuna-study][^ray-tune-concepts]。
- 若確需編排器層級的迴圈語意，改用 **Airflow 3.4+ Task Loops**[^airflow-loops][^aip111]，而非手寫依賴鏈。

---

## 參考文獻

[^luigi-design]: Luigi. (n.d.). *Design and limitations*. Retrieved 2026-12-12, from https://luigi.readthedocs.io/en/stable/design_and_limitations.html
[^luigi-tasks]: Luigi. (n.d.). *Tasks*. Retrieved 2026-12-12, from https://luigi.readthedocs.io/en/stable/tasks.html
[^luigi-exec]: Luigi. (n.d.). *Execution model*. Retrieved 2026-12-12, from https://luigi.readthedocs.io/en/stable/execution_model.html
[^luigi-index]: Luigi. (n.d.). *Luigi documentation*. Retrieved 2026-12-12, from https://luigi.readthedocs.io/en/stable/
[^gh2643]: Spotify. (n.d.). Optimize pipeline parameters [Issue #2643]. In *luigi* [GitHub repository]. Retrieved 2026-12-12, from https://github.com/spotify/luigi/issues/2643
[^gh3118]: Spotify. (n.d.). Tasks look the same for scheduler but they have different output [Issue #3118]. In *luigi* [GitHub repository]. Retrieved 2026-12-12, from https://github.com/spotify/luigi/issues/3118
[^airflow-loops]: Apache Software Foundation. (n.d.). *Loops*. Apache Airflow Documentation. Retrieved 2026-12-12, from https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/loops.html
[^airflow-loops-mapped]: Apache Software Foundation. (n.d.). *Loops and mapped tasks*. Apache Airflow Documentation. Retrieved 2026-12-12, from https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/loops-and-mapped-tasks.html
[^airflow-dags]: Apache Software Foundation. (n.d.). *DAGs*. Apache Airflow Documentation. Retrieved 2026-12-12, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html
[^aip111]: Apache Software Foundation. (n.d.). *AIP-111: Task Loops*. Apache Airflow Wiki. Retrieved 2026-12-12, from https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/440303747/AIP-111+Task+Loops
[^astronomer-loops]: Astronomer. (n.d.). *Airflow task loops*. Astronomer Documentation. Retrieved 2026-12-12, from https://www.astronomer.io/docs/airflow/airflow-task-loops
[^potiuk-21726]: Potiuk, J. (n.d.). Comment on "How to implement loops in Airflow" [Discussion #21726]. In *apache/airflow* [GitHub repository]. Retrieved 2026-12-12, from https://github.com/apache/airflow/discussions/21726
[^mlflow-tracking]: MLflow. (n.d.). *MLflow Tracking*. MLflow Documentation. Retrieved 2026-12-12, from https://www.mlflow.org/docs/latest/ml/tracking/index.html
[^wandb-track]: Weights & Biases. (n.d.). *Track experiments*. W&B Documentation. Retrieved 2026-12-12, from https://docs.wandb.ai/guides/track
[^optuna-study]: Optuna. (n.d.). *optuna.study.Study*. Optuna Documentation. Retrieved 2026-12-12, from https://optuna.readthedocs.io/en/stable/reference/generated/optuna.study.Study.html
[^ray-tune-concepts]: Ray. (n.d.). *Key concepts of Ray Tune*. Ray Documentation. Retrieved 2026-12-12, from https://docs.ray.io/en/latest/tune/key-concepts.html
[^metaflow-checkpoint]: Metaflow. (n.d.). *Checkpointing introduction*. Metaflow Documentation. Retrieved 2026-12-12, from https://docs.metaflow.org/scaling/checkpoint/introduction
[^flyte-checkpoint]: Union.ai. (n.d.). *Intra-task checkpoints*. Flyte User Guide. Retrieved 2026-12-12, from https://www.union.ai/docs/v2/flyte/user-guide/tasks/task-programming/intra-task-checkpoints/
