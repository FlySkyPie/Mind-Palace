# 缺少 metric 評分函式時，DSPy 還能運作嗎？

> 本報告的目標讀者：正在評估是否採用 [DSPy](https://github.com/stanfordnlp/dspy)[^repo] 的工程師或研究者。報告為獨立文件，不需要任何先前的對話或背景知識。

## 1. 摘要：一句話回答

**可以，但要看你說的「運作」是哪一層。**

DSPy 的「**執行**」與「**最佳化**」是兩個可分離的階段[^metrics][^dataquarry2]：

- 若只是**跑推論**（用 `Signature` + `Module` 呼叫語言模型），**完全不需要 metric**——程式可以正常執行並產生輸出[^theneuralbase]。
- 若要**評估品質**（`dspy.Evaluate`）或**編譯／最佳化**（optimizer），則**幾乎都需要 metric**；它是 optimizer 唯一能判斷「何謂更好」的訊號[^metrics][^optimizers]。
- 例外：少數 optimizer（如 `LabeledFewShot`）在設計上根本不使用 metric，另有一些（如 `BootstrapFewShot(metric=None)`）會退化為「無條件接受所有軌跡」的狀態，可執行但失去最佳化意義[^bootstrap][^vanilla]。

換句話說：**沒有 metric，DSPy 仍是「宣告式提示框架」；有了 metric，它才變成「可編譯的最佳化器」。** 缺 metric 並不會讓 DSPy 壞掉，只會讓它退回前者[^dataquarry1][^sureprompts]。

截至 2026-12-11，該專案在 GitHub 上有約 **39,493 顆星**、3,613 個 fork、928 個未關閉議題，授權為 MIT，主要語言為 Python[^ghapi]。

---

## 2. 先釐清：「作用」的兩種層次

把 DSPy 想成一台可有可無「編譯階段」的程式語言[^site]：

```mermaid
flowchart TD
    subgraph R["執行期（Runtime）— 不需要 metric"]
        A["Signature<br/>(宣告輸入/輸出)"] --> B["Module<br/>(Predict / ChainOfThought / ReAct)"]
        B --> C["LM 呼叫"]
        C --> D["Prediction 輸出"]
    end
    subgraph O["最佳化期（Compile）— 通常需要 metric"]
        E["你的 DSPy 程式"] --> F["Optimizer"]
        G["trainset / valset"] --> F
        H["Metric<br/>(評分函式)"] --> F
        F --> I["調校後的提示 + few-shot demos"]
    end
    D -.->|"可選：把輸出拿去評分或編譯"| E
```

- **執行期**：`dspy.configure(lm=...)` 之後直接呼叫模組，DSPy 負責把 `Signature` 轉成提示、解析回應。這一層**與 metric 無關**[^metrics][^theneuralbase]。
- **最佳化期**：`optimizer.compile(program, trainset=...)` 會反覆生成候選、比較分數、挑選最佳者。這一層**需要一個「比較器」**，也就是 metric[^optimizers][^metrics]。

---

## 3. 不需要 metric 也能運作的部分

### 3.1 純推論：Signatures + Modules

`dspy.Predict`、`dspy.ChainOfThought`、`dspy.ReAct` 等內建模組，本質是「把既有提示技巧一般化」的元件，執行時只依賴 `Signature`、adapter 與 LM 設定[^mod]。因此下列流程**不需要任何 metric**[^dataquarry2][^sureprompts]：

```python
import dspy

dspy.configure(lm=dspy.LM("openai/gpt-5"))

qa = dspy.ChainOfThought("question -> answer")
print(qa(question="What is the capital of France?").answer)
```

社群文件明確指出：**只有在使用 optimizer 時才需要 metric**[^theneuralbase]。官方 FAQ 描述八步開發流程時，雖把「定義要最大化的 metric」列為第一步，但同一流程中「自由地在 Python 程式碼中呼叫模組」本身並不以 metric 為前提[^faq]。

### 3.2 唯一的「零 metric」optimizer：`LabeledFewShot`

`LabeledFewShot` 完全**不接收也不使用 metric**——它的 `__init__` 只有 `k` 一個參數，`compile()` 只是從 `trainset` 取樣幾筆範例塞進各 predictor 的 `demos`[^vanilla]：

```python
class LabeledFewShot(Teleprompter):
    def __init__(self, k=16):
        self.k = k

    def compile(self, student, *, trainset, sample=True):
        ...
        predictor.demos = rng.sample(self.trainset, min(self.k, len(self.trainset)))
```

它做的只是「示範選擇」，不是「依分數搜尋」，因此不需要評分函式也能產出結果[^vanilla]。文件也把它定位為不需 metric 的誠實基準線[^optimizers]。

---

## 4. 需要 metric 才能運作的部分

### 4.1 評估：`dspy.Evaluate`

`dspy.Evaluate` 的輸入之一就是 metric；它把 metric 的輸出（`bool` 轉百分比、`float` 取平均）聚合成 `EvaluationResult(.score, .results)`[^metrics]。沒有 metric，評估層無法給分。

### 4.2 最佳化：optimizer 的建構子簽章

官方最佳化文件強調，一個典型的 optimizer 需要三樣東西：**你的程式、你的 metric、你的訓練資料**[^optimizers]。從原始碼看，metric 的必要性因 optimizer 而異[^gepasrc][^bootstrap][^vanilla]：

| Optimizer | metric 是否必填？ | 缺 metric 時的行為 |
|---|---|---|
| `LabeledFewShot` | 否 | 正常運作（設計上不用 metric）[^vanilla] |
| `BootstrapFewShot` | 選填（預設 `None`） | 可執行，但所有軌跡無條件視為成功[^bootstrap] |
| `BootstrapFinetune` | 選填（預設 `None`） | 可執行，蒸餾教師輸出而不做篩選[^finetune] |
| `COPRO` | 選填（預設 `None`） | 內部 `Evaluate` 會拿到 `metric=None`，評估失效[^optimizers] |
| `MIPROv2` | **是**（無預設值） | 建構即失敗[^optimizers] |
| `GEPA` | **是**（無預設值，且驗證簽章） | 建構即失敗[^gepasrc] |

#### 原始碼證據：`BootstrapFewShot`

`BootstrapFewShot.__init__` 的 `metric` 預設為 `None`，而在自舉時的分支是[^bootstrap]：

```python
if self.metric:
    metric_val = self.metric(example, prediction, trace)
    if self.metric_threshold is not None:
        success = metric_val >= self.metric_threshold
    else:
        success = metric_val
else:
    success = True          # 沒有 metric → 所有軌跡都算成功
```

也就是說：**沒有 metric 不會讓 `BootstrapFewShot` 崩潰**，但它失去了「哪條軌跡比較好」的判別能力，會把所有嘗試都當成合格示範。這可執行，但不是最佳化[^bootstrap][^theneuralbase]。

#### 原始碼證據：`GEPA`

`GEPA` 把 metric 設為**第一個必填位置參數**，且在 `__init__` 中顯式驗證其簽章[^gepasrc]：

```python
try:
    inspect.signature(metric).bind(None, None, None, None, None)
except TypeError as e:
    raise TypeError(
        "GEPA metric must accept five arguments: "
        "(gold, pred, trace, pred_name, pred_trace). "
    ) from e
```

因此對 `MIPROv2`、`GEPA` 這類旗艦 optimizer 而言，**metric 是不可妥協的前提**[^gepasrc][^optimizers]。

---

## 5. 關鍵陷阱：「沒有 metric」≠「沒有評分訊號」

這是最容易混淆的地方。DSPy 把「metric」定義為**函式**，而不是「標籤」[^metrics]：

> A DSPy metric is the function that turns a prediction into a number an optimizer can chase.[^metrics]

> A metric is any callable that takes `(gold, pred, ...)` and returns a score.[^metrics]

注意 `gold` 只是**參數**，不是硬性內容。因此即使你**沒有任何標籤資料**，你仍然可以寫出一個 metric，只要它能評分即可[^deeper][^gepafaq]：

- **LLM-as-judge**：用另一個 LM 依據自訂標準打分[^metrics]。
- **Groundedness（有無依據）**：DSPy 內建的 `CompleteAndGrounded` 檢查回應是否被檢索到的 `pred.context` 支持，**不需 gold 答案**[^deeper]。
- **行為型指標**：GEPA 的 metric 可讀取 `program_trace`，用以評分「答案怎麼產生」（例如 LM 呼叫次數），而非「答案是否正確」[^gepa]。
- **`feedback` 通道**：metric 可回傳 `dspy.Prediction(score=..., feedback=...)`，讓 GEPA 讀取自然語言批評來反思改進[^metrics][^gepa]。

GEPA 的問答文件亦明確支持此路線：面對沒有標準答案的模糊或創意任務，可「**建立一個基於 LLM 的評估器（即使沒有 ground truth 標籤）**」[^gepafaq]。官方分類微調教學則示範了 500 筆**無標籤**資料搭配教師模型的 `BootstrapFinetune`，全程不使用 metric；該教學並指出，當有標籤而加上 metric 時，準確率可由約 51% 提升到約 85%～87%[^finetune]——正好說明「有沒有評分訊號」的差別。

結論：**optimizer 要的不是「標籤」，而是「可比較的分數」。** 前者可省，後者不可省[^metrics][^deeper]。

---

## 6. 決策流程：我該不該準備 metric？

```mermaid
flowchart TD
    A["我要用 DSPy 做什麼？"] --> B{"只是跑推論 /<br/>要結構化輸出？"}
    B -->|是| C["不需要 metric<br/>Signature + Module 即可"]
    B -->|否| D{"要評估品質？"}
    D -->|是| E["需要 metric<br/>dspy.Evaluate 的輸入"]
    D -->|否| F{"要自動調校提示？"}
    F -->|否| C
    F -->|是| G{"有標籤嗎？"}
    G -->|有| H["寫 gold-based metric<br/>MIPROv2 / GEPA / BootstrapFewShot"]
    G -->|沒有| I["寫無標籤 metric<br/>LLM-as-judge / groundedness / 行為指標"]
    G -->|完全無評分構想| J["退回 LabeledFewShot<br/>或用 BootstrapFinetune 蒸餾"]
```

---

## 7. 實務建議

1. **先不要 metric，先寫 Signature 與 Module。** 社群共識是「優化是可選的，且初期不該關注優化」；先把流程端到端跑通，觀察基準表現[^dataquarry2][^sureprompts]。
2. **只有當你有「真實的評估集」與「重新調校的節奏」時，才升級到 optimizer。** 官方與第三方指南都建議採分層採用策略[^sureprompts]。
3. **若完全沒有標籤，不要放棄最佳化。** 改用 LLM-as-judge、groundedness 或行為指標作為 metric，而非急著去找標籤[^gepafaq][^deeper]。
4. **若連「怎麼打分」都想不出來，代表任務目標未定義清楚**，此時應先定義成功標準；`LabeledFewShot` 或 `BootstrapFinetune` 只是暫時的無評分替代方案[^vanilla][^finetune]。
5. **注意成本不對稱。** optimizer 在編譯期會呼叫大量 LM 以搜尋候選，推論期則便宜；缺 metric 時若硬跑 `BootstrapFewShot(metric=None)`，等於付了搜尋成本卻得不到篩選效益[^optimizers][^bootstrap]。
6. **單一提示的簡單任務，DSPy 本身可能就過重。** 若只是「對穩定模型下一個提示」，人工檢視過的提示加測試集往往更單純；DSPy 的結構價值在多步驟、會變動的流程上才顯現[^csorba][^sureprompts]。

---

## 8. 參考資料

[^repo]: Stanford NLP. (n.d.). *dspy* [Computer software]. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy

[^ghapi]: GitHub. (2026). *stanfordnlp/dspy — repository statistics* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/stanfordnlp/dspy

[^metrics]: DSPy. (n.d.). *Metrics*. Retrieved 2026-12-11, from https://dspy.ai/learn/evaluation/metrics/

[^deeper]: DSPy. (n.d.). *Metrics and evaluation*. Retrieved 2026-12-11, from https://dspy.ai/current/diving-deeper/metrics-and-evaluation/

[^optimizers]: DSPy. (n.d.). *Optimizers*. Retrieved 2026-12-11, from https://dspy.ai/current/api/optimizers/ and https://dspy.ai/current/diving-deeper/choosing-an-optimizer/

[^bootstrap]: DSPy. (n.d.). *bootstrap.py* [Source code]. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/blob/main/dspy/teleprompt/bootstrap.py

[^vanilla]: DSPy. (n.d.). *vanilla.py* [Source code]. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/blob/main/dspy/teleprompt/vanilla.py

[^gepa]: DSPy. (n.d.). *GEPA overview*. Retrieved 2026-12-11, from https://dspy.ai/current/api/optimizers/GEPA/overview/

[^gepasrc]: DSPy. (n.d.). *gepa.py* [Source code]. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/blob/main/dspy/teleprompt/gepa/gepa.py

[^gepafaq]: GEPA. (n.d.). *FAQ*. Retrieved 2026-12-11, from https://gepa.dev/guides/faq/

[^faq]: DSPy. (n.d.). *FAQs*. Retrieved 2026-12-11, from https://dspy.ai/current/faqs/

[^finetune]: DSPy. (n.d.). *Classification fine-tuning*. Retrieved 2026-12-11, from https://dspy.ai/current/tutorials/classification_finetuning/

[^mod]: DSPy. (n.d.). *Modules*. Retrieved 2026-12-11, from https://dspy.ai/learn/programming/modules/

[^site]: DSPy. (n.d.). *DSPy: Program, don't prompt*. Retrieved 2026-12-11, from https://dspy.ai/

[^theneuralbase]: The Neural Base. (n.d.). *Why a metric is required for optimization*. Retrieved 2026-12-11, from https://theneuralbase.com/dspy/learn/intermediate/why-a-metric-is-required-for-optimization/

[^dataquarry1]: Rao, P. (n.d.). *Learning DSPy (1): The power of good abstractions*. The Data Quarry. Retrieved 2026-12-11, from https://thedataquarry.com/blog/learning-dspy-1-the-power-of-good-abstractions/

[^dataquarry2]: Rao, P. (n.d.). *Learning DSPy (2): Understanding the internals*. The Data Quarry. Retrieved 2026-12-11, from https://thedataquarry.com/blog/learning-dspy-2-understanding-the-internals/

[^sureprompts]: SurePrompts. (n.d.). *DSPy introduction guide*. Retrieved 2026-12-11, from https://sureprompts.com/blog/dspy-introduction-guide

[^csorba]: Csorba, B. (n.d.). *DSPy review*. Retrieved 2026-12-11, from https://balazscsorba.com/blog/dspy
