# 以 DSPy 優化器處理「已知輸入與最終輸出、但中間產物無標籤」的兩段式提示詞鏈

## 摘要

當一個任務可拆成兩段提示詞 `P1` 與 `P2`，且資料只提供起點輸入 `D1` 與終點輸出 `D2`、中間產物 `D3 = P1(D1)` 沒有標籤時，問題本質上是**信用分配（credit assignment）**：程式錯了，但無法直接判斷是 `P1` 還是 `P2` 造成的。本報告說明 DSPy（Declarative Self-improving Python）如何僅靠「最終輸出」的評估指標，透過執行軌跡（trace）、自舉示範（bootstrapping demonstrations）與貝氏／反思式搜尋，間接為無標籤的中間模組產生監督訊號，並給出可直接套用於本命題的實作策略與程式骨架。

---

## 1. 命題形式化

### 1.1 符號定義

本報告將命題整理為下列形式：

- 已知資料集合 `D1`（輸入）與 `D2`（最終輸出），兩者配對後可視為「有標籤資料」。
- 預測器 `P1`：`D1 → D3`。`D3` 為中間產物（intermediate artifact）。
- 預測器 `P2`：`D3 → D2`。
- `P1` 與 `P2` 皆為「需要被優化的提示詞對象」（prompt 物件，在 DSPy 中對應於 predictor 的 instruction 與 demos）。

整體程式即為複合函式：

```
F(D1) = P2(P1(D1)) = P2(D3) = D2
```

### 1.2 核心困難

困難點在於監督訊號只存在於整條鏈的**終點**：

| 階段 | 輸入 | 輸出 | 是否有標籤 |
|---|---|---|---|
| `P1` | `D1` | `D3` | 否（無 ground-truth `D3`） |
| `P2` | `D3` | `D2` | 間接（`D2` 有標籤，但依賴 `D3`） |

因此不能單純對 `P1` 定義「`D3` 是否正確」的指標，也無法對 `P2` 只餵入「正確的 `D3`」來訓練，因為真實 `D3` 不存在。這正是多模組語言模型程式（multi-stage LM program）的典型情境[^mipro]。

### 1.3 為何不拆開個別訓練

最直覺的做法是「先固定 `P2` 訓練 `P1`、再固定 `P1` 訓練 `P2`」，但這在無 `D3` 標籤時不可行：

- 對 `P1` 而言，缺少可比較的 `D3` 目標，無法計算損失。
- 若改用「最終 `D2` 是否正確」作為 `P1` 的獎勵，則獎勵會被 `P2` 的品質混淆（同一組 `D3` 用不同 `P2` 會得到不同分數）。

正確做法是讓優化器把兩者視為**一個聯合搜尋空間**，僅用終點指標評分整個組合，這也是 MIPRO 等優化器的設計哲學[^mipro]。

---

## 2. 整體對應關係（Mermaid 圖示）

```mermaid
flowchart LR
    D1["D1：輸入資料<br/>(有標籤的起點)"] --> P1["P1：第一段提示詞<br/>(待優化 predictor)"]
    P1 --> D3["D3：中間產物<br/>(無標籤)"]
    D3 --> P2["P2：第二段提示詞<br/>(待優化 predictor)"]
    P2 --> D2["D2：最終輸出<br/>(有標籤)"]
    D2 -.-> M["Metric：只比較<br/>D2 與 gold D2"]
    M -.->|"軌跡回饋<br/>(trace)"| P1
    M -.->|"軌跡回饋<br/>(trace)"| P2
```

圖中虛線代表：指標只檢視 `D2`，但透過執行軌跡把「成功或失敗」的訊號同時回饋到 `P1` 與 `P2` 兩個待優化對象。

---

## 3. DSPy 基礎：把命題寫成可優化程式

### 3.1 DSPy 是什麼

DSPy 是一套讓語言模型呼叫「宣告式」化的框架：開發者用 Signature（簽章）描述輸入輸出欄位與自然語言指令，用 Module（模組）描述控制流，再由優化器（optimizer，舊稱 teleprompter）自動調整**指令（instructions）**、**示範（demos）**與**權重（weights）**三種參數，以最大化使用者定義的指標[^dspy][^optimizers]。

DSPy 優化器接收三個輸入：程式（program）、指標函式（metric）、訓練集（trainset）；輸出是 `_compiled=True` 的新程式副本，原始程式不被更動[^optimizers]。

### 3.2 三種可調參數

| 參數 | 說明 | 對應本命題 |
|---|---|---|
| Instructions | Signature 上的自然語言指令 | `P1`／`P2` 的提示詞本文 |
| Demos | 少樣本示範範例 | 餵給 `P1`／`P2` 的 `(輸入, 輸出)` 範例 |
| Weights | 模型權重（微調） | 可選，需可微調模型 |

### 3.3 把 `P1`／`P2` 寫成兩模組程式

DSPy 的 `dspy.Module` 概念對應 PyTorch 的 `nn.Module`：在 `__init__` 宣告子預測器，在 `forward` 串接控制流[^modules]。

```python
import dspy

# P1: D1 -> D3
class Stage1(dspy.Signature):
    """根據輸入 D1 產生中間產物 D3。"""
    d1: str = dspy.InputField()
    d3: str = dspy.OutputField()

# P2: D3 -> D2
class Stage2(dspy.Signature):
    """根據中間產物 D3 產生最終輸出 D2。"""
    d3: str = dspy.InputField()
    d2: str = dspy.OutputField()

class TwoStage(dspy.Module):
    def __init__(self):
        super().__init__()
        self.p1 = dspy.ChainOfThought(Stage1)   # 待優化對象 A
        self.p2 = dspy.ChainOfThought(Stage2)   # 待優化對象 B

    def forward(self, d1: str):
        out1 = self.p1(d1=d1)                   # P1(D1) = D3
        out2 = self.p2(d3=out1.d3)              # P2(D3) = D2
        # 將中間產物與最終輸出一起回傳，便於觀察與除錯
        return dspy.Prediction(d3=out1.d3, d2=out2.d2)
```

重點：優化器會自動以 `named_parameters()` 遞迴發現所有葉節點 predictor（此處為 `p1`、`p2`），並分別調整各自的 demos 與 instructions，無需額外接線[^modules][^choosing]。

### 3.4 只比較最終輸出的指標（metric）

指標是唯一的使用者定義訊號來源。在評估階段 `trace=None`，在優化階段優化器會把完整執行軌跡填入 `trace` 參數[^metrics]。

```python
def metric(gold, pred, trace=None, pred_name=None, pred_trace=None):
    # 只比較最終 D2，D3 不參與評分
    return pred.d2.strip().lower() == gold.d2.strip().lower()
```

即使指標忽略 `trace`，優化器**內部仍會**捕捉整條軌跡；只要最終 `D2` 通過指標，該次執行的所有中間輸出（包含 `D3`）就會被提升為對應模組的示範[^bootstrap][^metrics]。這是「無中間標籤也能監督中間模組」的關鍵機制。

---

## 4. 信用分配問題與 DSPy 的解法

### 4.1 信用分配問題

在 `P1 → P2` 的鏈中，最終答案錯誤時無法直接得知是哪一段出錯：壞的 `D3` 可能因 `P2` 的補救而得到正確 `D2`；好的 `D3` 也可能被 `P2` 浪費。MIPRO 論文明確指出這是多階段語言模型程式的核心難題，並提出「先為每個模組產生候選指令／示範，再對完整組合評分，最後用代理模型（surrogate）預測哪些模組級選擇能共同產生好結果」的分解策略[^mipro]。

### 4.2 執行軌跡（trace）

一次執行的軌跡是一串 `(predictor, inputs, outputs)` 三元組，覆蓋整條鏈[^metrics][^bootstrap]：

```python
trace = [
    (p1, {"d1": ...}, {"d3": ...}),
    (p2, {"d3": ...}, {"d2": ...}),
]
```

優化器在 `compile()` 期間會自動填入此結構，使用者不需手動設定 `dspy.settings.trace`[^metrics]。指標可在優化階段讀取 `trace` 以檢查中間行為；GEPA 更進一步提供 `pred_name` 與 `pred_trace`，讓指標能針對單一 predictor 給分與給回饋[^metrics][^gepa]。

### 4.3 自舉示範：用終點標籤間接監督中間模組

`BootstrapFewShot` 的核心演算法如下[^bootstrap]：

1. 複製學生程式成為 teacher（可改用更強的 LM 作為 teacher）。
2. 對訓練集中每個例子執行 teacher，過程中**先把該例子從 teacher 的 demos 中移除**以免作弊[^bootstrap]。
3. 呼叫 `metric(example, prediction, trace)` 評分。
4. 僅在指標通過（truthy 或 `>= metric_threshold`）時，把該次軌跡中每個 predictor 的 `(inputs, outputs)` 轉成 `dspy.Example(augmented=True, ...)` 存入該 predictor 的 demos。
5. 前 `max_bootstrapped_demos` 個名額放自舉示範，其餘（至 `max_labeled_demos`）放原始有標籤例子[^bootstrap]。

套用到本命題：只要整條鏈產生正確 `D2`，該次的 `D3` 就被視為「導致正確結果的良好中間產物」，自動成為 `P1` 的示範；同時 `(D3, D2)` 成為 `P2` 的示範。**不需要任何 `D3` ground truth。**[^bootstrap][^vach]

---

## 5. 針對本命題的優化器選項

下表整理官方文件中與本命題相關的優化器；「如何處理 D3」一欄說明其對中間產物的處理方式[^optimizers][^choosing]。

| 優化器 | 調整對象 | 如何處理無標籤 D3 | 適用時機 |
|---|---|---|---|
| `BootstrapFewShot` | Demos | 以終點指標過濾軌跡，成功的 `D3` 成為 `P1` demos | 首選、成本低、最安全 |
| `BootstrapRS`（RandomSearch） | Demos | 多次自舉取最佳 | 單次自舉不穩定時 |
| `MIPROv2` | Instructions + Demos | 對兩模組聯合搜尋，貝氏優化代理模型處理信用分配 | 資料量足（約 200+）、有預算 |
| `GEPA` | Instructions（含回饋） | 指標可回傳 `Prediction(score, feedback)`，反思 LM 針對個別 predictor 改寫指令 | 有強反思 LM、需可解釋回饋 |
| `COPRO` | Instructions | 僅改指令、逐模組爬山 | Demos 已夠好、只想修措辭 |
| `SIMBA` | Instructions + Demos | 取小批次挑「最具挑戰」樣本，生成規則或補 demos | 失敗案例有可命名模式 |
| `InferRules` | Instructions + Demos | 從自舉 demos 歸納可讀規則 | 想把隱含模式明文化 |
| `BootstrapFinetune` | Weights | 自舉軌跡轉訓練資料後微調 | 提示詞優化已飽和、模型可微調 |
| `BetterTogether` | 兩者串接 | 依序 `p -> w -> p` 組合優化 | 提示詞與權重可互補 |
| `KNNFewShot` | 推論期 Demos | 每次推論取最近鄰再即時自舉 | 訓練集大、輸入分佈廣 |

其中 `GEPA` 是唯一會讀取指標中自然語言回饋的優化器[^metrics][^gepa]；`MIPROv2` 則是官方文件中針對「多模組程式、需要同時調整指令與示範」的推薦方案[^choosing][^mipro]。

---

## 6. 建議實作流程

```mermaid
flowchart TD
    A["準備 (D1, D2) 配對資料<br/>切分 train / val"] --> B["建立 TwoStage 模組<br/>P1: D1->D3, P2: D3->D2"]
    B --> C["定義只比較 D2 的 metric"]
    C --> D["先跑 BootstrapFewShot<br/>取得自舉基準"]
    D --> E{"分數是否足夠?"}
    E -->|"否，且資料足"| F["改用 MIPROv2<br/>聯合優化指令與示範"]
    E -->|"否，有強反思 LM"| G["改用 GEPA<br/>指標回傳 score + feedback"]
    E -->|"是"| H["儲存 compiled program<br/>program.save()"]
    F --> H
    G --> H
```

### 6.1 步驟一：定義終點指標

```python
def metric(gold, pred, trace=None, pred_name=None, pred_trace=None):
    return pred.d2.strip().lower() == gold.d2.strip().lower()
```

若採 GEPA，改為回傳帶回饋的物件，並可依 `pred_name` 針對 `P1`／`P2` 分別給評語[^metrics][^gepa]：

```python
def gepa_metric(gold, pred, trace=None, pred_name=None, pred_trace=None):
    ok = pred.d2.strip().lower() == gold.d2.strip().lower()
    fb = None if ok else "最終輸出 D2 與期望不符，請檢查中間產物 D3 是否遺漏關鍵資訊。"
    return dspy.Prediction(score=1.0 if ok else 0.0, feedback=fb)
```

### 6.2 步驟二：先用 BootstrapFewShot 建立基準

```python
from dspy.teleprompt import BootstrapFewShot

optimizer = BootstrapFewShot(metric=metric, max_bootstrapped_demos=4, max_labeled_demos=16)
compiled = optimizer.compile(TwoStage(), trainset=trainset)
```

`BootstrapFewShot` 幾乎總能勝過零樣本，且編譯期成本低，適合作為第一站[^optimizers][^choosing]。

### 6.3 步驟三：必要時升級 MIPROv2 或 GEPA

`MIPROv2` 同時優化指令與示範，並以貝氏優化處理跨模組信用分配[^mipro][^optimizers]：

```python
from dspy.teleprompt import MIPROv2

mipro = MIPROv2(metric=metric, auto="light", num_threads=8)
compiled = mipro.compile(TwoStage(), trainset=trainset, valset=valset)
```

`GEPA` 以反思式演化改寫指令，能針對 `P1` 與 `P2` 分別取得回饋[^gepa][^metrics]：

```python
gepa = dspy.GEPA(metric=gepa_metric, auto="light", reflection_lm=dspy.LM("openai/gpt-4o"))
compiled = gepa.compile(TwoStage(), trainset=trainset, valset=valset)
```

註：截至 2025 年底，`GEPA` 已於 DSPy 3.5.0 由實驗性畢業為穩定優化器[^releases]。

### 6.4 步驟四：儲存與部署

編譯結果可序列化，避免重複支付優化成本[^choosing]：

```python
compiled.save("two_stage_compiled.json")
```

### 6.5 進階：巢狀優化與分別檢視中間產物

若只想先優化 `P2`、再固定 `P2` 優化 `P1`，可利用 `_compiled` 旗標：已編譯模組被外層程式包裹時，`named_parameters()` 會跳過它，實現「先優化內層、再嵌入外層」的巢狀優化[^choosing]。另外，由於 `forward` 已回傳 `d3`，可直接在驗證時統計中間產物品質，作為人工診斷依據。

---

## 7. 關鍵設計原則

1. **只提供終點標籤即可**：優化器以終點指標作為「守門員」，把成功軌跡的中間輸出提升為示範，無需 `D3` ground truth[^bootstrap][^vach]。
2. **指標形狀決定可用優化器**：純量／布林指標適用多數優化器；`GEPA` 需要 `Prediction(score, feedback)`[^metrics]。
3. **指令 vs 示範的取捨**：示範容易過擬合訓練集；指令改寫較能泛化，評估集小或偏斜時優先考慮指令類優化器[^choosing]。
4. **由簡入繁**：先 `BootstrapFewShot`，再視預算升級 `MIPROv2`／`GEPA`，最後才考慮 `BootstrapFinetune` 微調[^choosing][^optimizers]。
5. **`.compile()` 回傳副本**：原始程式不被更動，便於比較不同優化器結果[^optimizers]。

---

## 8. 來源評估與限制

- **權威性**：本報告主要依據 DSPy 官方文件（dspy.ai）與同團隊發表的 MIPRO（EMNLP 2024）、GEPA（ICLR 2026）論文，作者群與框架開發者高度重疊，可信度高[^dspy][^mipro][^gepa]。
- **時效性**：DSPy 迭代快速，本報告以 2025 年 11 月發布的 3.5.0 為基準；部分優化器（如 `GEPA`、`Flex`）在較早版本仍屬實驗性[^releases]。
- **官方文件外的補充**：部分實作細節（如 bootstrap 演算法逐步流程）來自官方 deep-dive 文件與社群技術部落格，後者權威性次於官方文件，但內容與官方敘述一致[^bootstrap][^vach]。
- **未涵蓋**：本報告聚焦提示詞層級（instructions/demos）優化；若需權重微調（`BootstrapFinetune`）或工具型 agent（`ReAct`），需另行評估其資料格式與成本。
- **無法查證項目**：命題中的 `D1`／`D2`／`D3` 未提供實際資料型態（文字、結構化輸出等），故範例以字串欄位示意；實際欄位型別需依真實資料調整 Signature。

---

## 參考文獻

[^dspy]: Khattab, O., Singhvi, A., Maheshwari, P., Zhang, Z., Santhanam, K., Vardhamanan, S., Haq, S., Sharma, A., Joshi, T. T., Moazam, H., Miller, H., Zaharia, M., & Potts, C. (2023). *DSPy: Compiling declarative language model calls into self-improving pipelines*. arXiv. Retrieved 2026-11-12, from https://arxiv.org/abs/2310.03714

[^mipro]: Opsahl-Ong, K., Ryan, M. J., Purtell, J., Broman, D., Potts, C., Zaharia, M., & Khattab, O. (2024). Optimizing instructions and demonstrations for multi-stage language model programs. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing* (pp. 9340-9366). Association for Computational Linguistics. Retrieved 2026-11-12, from https://aclanthology.org/2024.emnlp-main.525/

[^gepa]: Agrawal, L. A., Tan, S., Soylu, D., Ziems, N., Khare, R., Opsahl-Ong, K., Singhvi, A., Shandilya, H., Ryan, M. J., Jiang, M., Potts, C., Sen, K., Dimakis, A. G., Stoica, I., Klein, D., Zaharia, M., & Khattab, O. (2025). *GEPA: Reflective prompt evolution can outperform reinforcement learning*. arXiv. Retrieved 2026-11-12, from https://arxiv.org/abs/2507.19457

[^optimizers]: DSPy. (n.d.). *Optimizers*. Retrieved 2026-11-12, from https://dspy.ai/learn/optimization/optimizers/

[^choosing]: DSPy. (n.d.). *Choosing an optimizer*. Retrieved 2026-11-12, from https://dspy.ai/diving-deeper/choosing-an-optimizer/

[^metrics]: DSPy. (n.d.). *Metrics and evaluation*. Retrieved 2026-11-12, from https://dspy.ai/current/diving-deeper/metrics-and-evaluation/

[^bootstrap]: DSPy. (n.d.). *BootstrapFewShot family*. Retrieved 2026-11-12, from https://dspy.ai/current/diving-deeper/bootstrap-fewshot-family/

[^modules]: DSPy. (n.d.). *Modules*. Retrieved 2026-11-12, from https://dspy.ai/current/learn/programming/modules/

[^releases]: Stanford NLP. (2025). *Releases - stanfordnlp/dspy*. GitHub. Retrieved 2026-11-12, from https://github.com/stanfordnlp/dspy/releases

[^vach]: Vach, M. (n.d.). *DSPy optimizers explained*. Retrieved 2026-11-12, from https://blog.mariusvach.com/posts/dspy-optimizers
