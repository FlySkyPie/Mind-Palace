# DSPy 中的 FewShot

## 摘要

在 DSPy 中，「FewShot」並不是單一類別，而是一組「將示範範例（demonstrations，簡稱 demos）自動放進提示詞（prompt）」的優化器（optimizer，舊稱 teleprompter）家族。目前 DSPy 原始碼中查無名為 `dspy.FewShot` 的獨立類別，也沒有名為 FewShot 的 adapter；實際存在的是 `dspy.LabeledFewShot`、`dspy.BootstrapFewShot`、`dspy.BootstrapFewShotWithRandomSearch`（別名 `dspy.BootstrapRS`）、`dspy.BootstrapFewShotWithOptuna`、`dspy.KNNFewShot` 等名稱含 FewShot 的優化器[^optimizers-index][^teleprompt-init][^no-fewshot-class]。這些優化器會在 `compile()` 時把 `dspy.Example` 物件指派到各 predictor 的 `demos` 屬性，之後由 adapter 在推論時將這些 demos 排版成提示詞中的 few-shot 範例[^labeled-docs][^predictor-demos]。

## 1. 名詞釐清：DSPy 沒有 `dspy.FewShot` 類別

截至 DSPy 官方 API 文件與 GitHub `main` 分支，`dspy` 套件匯出的名稱中沒有單純的 `FewShot` 類別或函式；`dspy/predict/` 目錄下也沒有 `few_shot.py`。`dspy/__init__.py` 的 TYPE_CHECKING 匯入區塊只包含 `BestOfN`、`ChainOfThought`、`KNN`、`MultiChainComparison`、`Parallel`、`Predict`、`ReAct`、`ReActV2`、`Refine`、`RLM`、`majority`、`Flex`[^dspy-init][^predict-init]。官方 Optimizers API 索引也未列出 `FewShot` 項目[^optimizers-index]。

因此，當文件或社群討論提到「DSPy 的 FewShot」時，通常是指以下兩者之一：

1. DSPy 用 `demos` 機制實現的 few-shot prompting（提示詞中放入示範範例）。
2. 名稱含 FewShot 的優化器家族（`LabeledFewShot`、`BootstrapFewShot`、`BootstrapFewShotWithRandomSearch`、`KNNFewShot` 等）[^optimizers-index][^bootstrap-family]。

此外，DSPy 的 adapter 只有 `Adapter`、`ChatAdapter`、`JSONAdapter`、`XMLAdapter`、`TwoStepAdapter` 等，並沒有「FewShot adapter」[^adapters-init]；DSPy 原始碼與文件中也沒有名為 `TipOfTheDay` 的類別或模組[^no-fewshot-class]。

## 2. 核心機制：`predictor.demos`

DSPy 的 few-shot 學習正式做法不是手動在 prompt 中拼貼文字，而是把 `dspy.Example` 物件存進 predictor 的 `demos` 清單，再由 adapter 負責格式轉換。以最簡單的 `LabeledFewShot` 為例，其原始碼會走訪學生程式的所有 predictor，並把從 `trainset` 抽出的範例指定給 `predictor.demos`[^vanilla-source]。

```python
for predictor in self.student.predictors():
    if sample:
        predictor.demos = rng.sample(self.trainset, min(self.k, len(self.trainset)))
    else:
        predictor.demos = self.trainset[: min(self.k, len(self.trainset))]
```

換句話說，Demos 的生命週期如下：

```mermaid
flowchart LR
    A["trainset: dspy.Example 列表"] --> B{"FewShot 優化器 compile()"}
    B --> C["LabeledFewShot 抽樣 k 筆"]
    B --> D["BootstrapFewShot 以 metric 篩選成功軌跡"]
    B --> E["KNNFewShot 檢索最近鄰後即時編譯"]
    C --> F["predictor.demos"]
    D --> F
    E --> F
    F --> G["Adapter 將 demos 排版進 prompt"]
    G --> H["LLM 推論"]
```

編譯完成後，`demos` 會存在 predictor 上，並隨程式狀態被序列化保存；官方文件指出編譯後的程式可透過 `program.save(path)` 儲存，之後再載入重用以攤提編譯成本[^choosing-optimizer]。

## 3. `dspy.Example` 與 `with_inputs`

`dspy.Example` 是 DSPy 用於訓練、驗證與測試資料的容器，行為類似字典也支援點號存取（例如 `example.question` 與 `example["question"]` 皆可）[^example-source]。`with_inputs()` 用來標明哪些欄位是程式呼叫時要傳入的輸入，未列出的欄位則被視為標籤（labels，即期望輸出）[^example-source][^metrics-docs]。

```python
import dspy

trainset = [
    dspy.Example(question="What is the capital of France?", answer="Paris").with_inputs("question"),
    dspy.Example(question="What is the capital of Germany?", answer="Berlin").with_inputs("question"),
]
```

`with_inputs()` 會回傳新的 `Example` 副本而不修改原物件；呼叫 `example.inputs()` 可取得只含輸入欄位的新 `Example`，`example.labels()` 則取得只含標籤欄位的新 `Example`。若未先呼叫 `with_inputs()` 就呼叫 `.inputs()`，會引發 `ValueError`[^example-source]。

## 4. FewShot 優化器家族

### 4.1 `dspy.LabeledFewShot`

`LabeledFewShot` 是最簡單的 few-shot 優化器，簽名為 `dspy.LabeledFewShot(k=16)`[^labeled-docs]。它從 `trainset` 隨機抽取（或依 `sample=False` 取前 `k` 筆）最多 `k` 筆標註範例，指派為每個 predictor 的 demos；整個編譯過程不呼叫語言模型、不需要 metric，也不產生任何中間推理軌跡[^labeled-docs][^vanilla-source]。官方文件建議把它當作「誠實的基準線」：若 `LabeledFewShot(k=16)` 已達成目標，就不必再花成本做更重的優化[^choosing-optimizer]。

### 4.2 `dspy.BootstrapFewShot`

`BootstrapFewShot` 會在編譯期間讓 teacher 執行程式於訓練範例上，並用 metric 判斷每一次輸出是否正確；通過檢查的完整軌跡（trace，包含所有中間模組的輸入與輸出）會被保留作為 bootstrapped demos[^bootstrap-docs][^bootstrap-source]。其簽名為：

```python
dspy.BootstrapFewShot(
    metric=None,
    metric_threshold=None,
    teacher_settings=None,
    max_bootstrapped_demos=4,
    max_labeled_demos=16,
    max_rounds=1,
    max_errors=None,
)
```

重點參數如下[^bootstrap-docs]：

| 參數 | 預設值 | 說明 |
|---|---|---|
| `metric` | `None` | 判斷輸出是否正確的函式；決定軌跡能否成為 demo |
| `max_bootstrapped_demos` | `4` | bootstrapped（含中間軌跡）demo 的上限數量 |
| `max_labeled_demos` | `16` | 原始標註範例 demo 的上限數量 |
| `max_rounds` | `1` | 每個訓練範例的重試次數，每輪以 temperature=1.0 取得多樣軌跡 |
| `teacher_settings` | `None` | teacher 的設定；teacher 預設為學生程式的深層副本 |

官方文件提醒：若程式只有單一 `Predict` 模組、沒有多步管線，`BootstrapFewShot` 的行為會等同於 `LabeledFewShot`，因為沒有中間軌跡可捕捉[^bootstrap-family]。另外，`BootstrapFewShot` 在 bootstrapping 每個範例時，會先將該範例從 teacher 的 demos 中移除，避免作弊；metric 若不穩定，整個家族的優化品質都會受影響[^bootstrap-family]。

### 4.3 `dspy.BootstrapFewShotWithRandomSearch`

此優化器（別名 `dspy.BootstrapRS`）會以不同隨機種子多次執行 `BootstrapFewShot`，在驗證集上評估每個候選程式，最後回傳分數最高者[^rs-docs][^rs-source]。官方文件說明其候選數量：除了 `num_candidate_programs` 個隨機候選外，永遠會多評估三個基準候選，分別是 zero-shot（無 demos）、只做 `LabeledFewShot`、以及未打亂 `trainset` 的 `BootstrapFewShot`；因此 `num_candidate_programs=16` 實際上會評估 19 個候選[^rs-docs][^rs-source]。它適合用在「單次 bootstrap 產生的 demo 品質不穩定」的情況[^choosing-optimizer]。

### 4.4 `dspy.KNNFewShot`

`KNNFewShot` 把 demo 的選擇延後到推論階段（test time）。建構時先以 vectorizer 將 `trainset` 向量化；每次 forward 時，將輸入向量化並找出 `k` 個最近鄰訓練範例，再以這些範例即時編譯一個 `BootstrapFewShot` 程式來執行[^knn-docs][^bootstrap-family]。簽名為：

```python
dspy.KNNFewShot(k, trainset, vectorizer, **few_shot_bootstrap_args)
```

此優化器需要安裝 numpy（`pip install dspy[numpy]`）[^knn-docs]。由於每次 forward 都要付出一次小型編譯成本，推論成本較高；官方文件建議在「沒有任何單一 demo 集合能泛化到整個輸入分布」時使用，尤其適合大型且多樣的 trainset[^choosing-optimizer][^bootstrap-family]。

### 4.5 `dspy.MIPROv2` 中的 few-shot 部分

`MIPROv2` 同時優化指令（instructions）與 few-shot 範例，使用貝氏優化（Bayesian Optimization）搜尋最佳組合[^mipro-docs]。它也有 `max_bootstrapped_demos`（預設 4）與 `max_labeled_demos`（預設 4）參數；若兩者都設為 0，就成為 zero-shot 優化器[^mipro-docs]。換句話說，few-shot 範例的挑選只是 MIPROv2 整體優化的一部分，而不是獨立的 FewShot 類別。

## 5. 使用範例

以下範例示範以 `LabeledFewShot` 編譯一個簡單的問答程式：

```python
import dspy

lm = dspy.LM("openai/gpt-4o-mini")
dspy.configure(lm=lm)

qa = dspy.ChainOfThought("question -> answer")

trainset = [
    dspy.Example(question="What is the capital of France?", answer="Paris").with_inputs("question"),
    dspy.Example(question="What is the capital of Germany?", answer="Berlin").with_inputs("question"),
    dspy.Example(question="What is the capital of Japan?", answer="Tokyo").with_inputs("question"),
]

optimizer = dspy.LabeledFewShot(k=3)
compiled_qa = optimizer.compile(qa, trainset=trainset)

result = compiled_qa(question="What is the capital of Italy?")
print(result.answer)
```

若使用 `BootstrapFewShot`，則需提供 metric，讓系統從成功軌跡中挑出 bootstrapped demos[^bootstrap-docs]：

```python
def metric(example, prediction, trace=None):
    return prediction.answer.strip().lower() == example.answer.strip().lower()

optimizer = dspy.BootstrapFewShot(metric=metric, max_bootstrapped_demos=4, max_labeled_demos=8)
compiled_qa = optimizer.compile(qa, trainset=trainset)
```

## 6. 比較與選擇指引

下表整理各名稱含 FewShot 的優化器差異[^labeled-docs][^bootstrap-docs][^rs-docs][^knn-docs][^choosing-optimizer]：

| 優化器 | demo 選擇方式 | 需要 metric | 需要 LM 呼叫 | 適合情境 |
|---|---|---|---|---|
| `LabeledFewShot` | 從 trainset 隨機抽 k 筆 | 否 | 否 | 誠實基準線、快速驗證 demos 是否有幫助 |
| `BootstrapFewShot` | 標註範例 + 以 metric 篩選的成功軌跡 | 是 | 是 | 剛開始、不確定什麼有效 |
| `BootstrapFewShotWithRandomSearch` (`BootstrapRS`) | 多次 bootstrap 隨機搜尋並依驗證集挑最佳 | 是 | 是 | 單次 bootstrap 品質不穩 |
| `KNNFewShot` | 推論時以 KNN 檢索最近鄰並即時編譯 | 是（bootstrapping 時） | 是（含每次推論） | 大型多樣 trainset、不同輸入需要不同 demos |
| `MIPROv2` | 聯合指令與 few-shot 範例，以貝氏優化搜尋 | 是 | 是 | 指令與範例都需優化且有預算 |

官方選擇指南的核心原則包括：先從 `BootstrapFewShot` 起手；若 demos 品質不穩改用 `BootstrapFewShotWithRandomSearch`；若輸入需要不同 demos 則用 `KNNFewShot`；若是指令有問題而非 demos，則考慮 `COPRO` 或 `GEPA`；若兩者都弱且有預算，考慮 `MIPROv2` 或 `GEPA`[^choosing-optimizer]。此外，官方文件指出 demo-tuning 較容易過擬合，instruction-tuning 較能泛化，且多數團隊會先做 prompt-only 優化，待遇到瓶頸才進入微調[^choosing-optimizer]。

## 7. 常見誤解

- **誤解一：`dspy.FewShot` 是 DSPy 的內建模組。** 事實上不存在此類別或模組；官方匯出的是上述名稱含 FewShot 的優化器[^optimizers-index][^no-fewshot-class]。
- **誤解二：DSPy 有一個專門處理 few-shot 的 adapter。** DSPy 的 adapter（`ChatAdapter`、`JSONAdapter` 等）負責輸入輸出格式轉換；demos 是直接存放在 predictor 的 `demos` 屬性，並由 adapters 在組裝 prompt 時一併渲染[^adapters-init][^predictor-demos]。
- **誤解三：FewShot 只是一種手動在 prompt 塞範例的技巧。** DSPy 的重點在於把 demo 的挑選自動化為可編譯的優化流程，並區分「原始標註範例」（`LabeledFewShot`）與「含中間推理軌跡的成功範例」（`BootstrapFewShot`）[^labeled-docs][^bootstrap-docs]。
- **誤解四：`TipOfTheDay` 是 FewShot 相關元件。** DSPy 原始碼與文件中查無此名稱；MIPROv2 雖有 `tip_aware_proposer` 參數，會在產生指令候選時加入隨機 tip（例如「be creative」），但與 FewShot 類別無關[^mipro-docs][^no-fewshot-class]。

## 8. 批判性反思與限制

- **官方文件變動性**：DSPy 的 API 與文件名稱近期仍快速演進（例如優化器曾稱為 teleprompter，部分類別或別名有更動）。本報告以 2026-12-18 擷取到的官方網站與 GitHub `main` 分支為準；若使用較舊版本 DSPy，實際可用的類別名稱與參數可能不同[^optimizers-index][^teleprompt-init]。
- **來源權威性**：本報告主要依賴 DSPy 官方文件與官方 GitHub 原始碼，屬於一手來源；少數部落格文章僅作為交叉印證的輔助參考，未作為關鍵事實的唯一依據。
- **實作驗證**：報告中的參數與行為描述取自官方 API 文件與原始碼閱讀，未在本機實際安裝 DSPy 執行版本測試；實際使用前建議以所安裝版本的原始碼或 API 文件確認。
- **資訊完整性**：官方文件對 `BootstrapFewShot` 的 bootstrapping 細節（例如 teacher 設定、快取行為、錯誤容忍）分散於不同頁面，本報告僅整理與「FewShot 範例選擇」直接相關的部分；metric 設計與評估流程屬於另一主題，本文未深入展開。

## 參考文獻

[^optimizers-index]: Stanford NLP. (n.d.). *DSPy API — Optimizers*. Retrieved 2026-12-18, from https://dspy.ai/current/api/optimizers/

[^teleprompt-init]: Stanford NLP. (n.d.). *dspy/teleprompt/__init__.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/teleprompt/__init__.py

[^no-fewshot-class]: Stanford NLP. (n.d.). *stanfordnlp/dspy repository* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy

[^dspy-init]: Stanford NLP. (n.d.). *dspy/__init__.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/__init__.py

[^predict-init]: Stanford NLP. (n.d.). *dspy/predict/__init__.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/predict/__init__.py

[^adapters-init]: Stanford NLP. (n.d.). *dspy/adapters/__init__.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/adapters/__init__.py

[^labeled-docs]: Stanford NLP. (n.d.). *LabeledFewShot*. Retrieved 2026-12-18, from https://dspy.ai/current/api/optimizers/LabeledFewShot/

[^vanilla-source]: Stanford NLP. (n.d.). *dspy/teleprompt/vanilla.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/teleprompt/vanilla.py

[^bootstrap-docs]: Stanford NLP. (n.d.). *BootstrapFewShot*. Retrieved 2026-12-18, from https://dspy.ai/current/api/optimizers/BootstrapFewShot/

[^bootstrap-source]: Stanford NLP. (n.d.). *dspy/teleprompt/bootstrap.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/teleprompt/bootstrap.py

[^bootstrap-family]: Stanford NLP. (n.d.). *The BootstrapFewShot family*. Retrieved 2026-12-18, from https://dspy.ai/current/diving-deeper/bootstrap-fewshot-family/

[^rs-docs]: Stanford NLP. (n.d.). *BootstrapFewShotWithRandomSearch*. Retrieved 2026-12-18, from https://dspy.ai/current/api/optimizers/BootstrapFewShotWithRandomSearch/

[^rs-source]: Stanford NLP. (n.d.). *dspy/teleprompt/random_search.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/teleprompt/random_search.py

[^knn-docs]: Stanford NLP. (n.d.). *KNNFewShot*. Retrieved 2026-12-18, from https://dspy.ai/current/api/optimizers/KNNFewShot/

[^mipro-docs]: Stanford NLP. (n.d.). *MIPROv2*. Retrieved 2026-12-18, from https://dspy.ai/current/api/optimizers/MIPROv2/

[^example-source]: Stanford NLP. (n.d.). *dspy/primitives/example.py* [Source code]. Retrieved 2026-12-18, from https://github.com/stanfordnlp/dspy/blob/main/dspy/primitives/example.py

[^metrics-docs]: Stanford NLP. (n.d.). *DSPy — Metrics*. Retrieved 2026-12-18, from https://dspy.ai/current/getting-started/metrics/

[^choosing-optimizer]: Stanford NLP. (n.d.). *Choosing an optimizer*. Retrieved 2026-12-18, from https://dspy.ai/current/diving-deeper/choosing-an-optimizer/

[^predictor-demos]: Stanford NLP. (n.d.). *DSPy API — LabeledFewShot (demos attribute description)*. Retrieved 2026-12-18, from https://dspy.ai/current/api/optimizers/LabeledFewShot/
