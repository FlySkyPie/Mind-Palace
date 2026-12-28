# DSPy 中 GEPA 的 metric 是否支援非同步函數？

## 結論

**不支援。** 目前的 `dspy.GEPA` 不會偵測、等待或排程 `async def` metric。GEPA 的評分流程本質上是同步的，以 `ThreadPoolExecutor` 做執行緒層級的平行化，而非 `asyncio`。若直接傳入 `async def` metric，呼叫時只會得到一個未被 `await` 的 coroutine 物件，不會真的執行評分，後續分數比較、算術與彙總都會失敗或得到無意義的結果。[^gepa-py][^gepa-utils][^gepa-flex]

## 程式碼層面的證據

### 1. Metric 協定是同步的

GEPA 的 metric 協定 `GEPAFeedbackMetric` 定義為同步的 `__call__`，回傳 `Union[float, ScoreWithFeedback]`，並非 `Awaitable`，也沒有非同步版本的協定。[^gepa-py]

### 2. 建構子只驗證參數個數，不檢查是否為 coroutine function

`GEPA.__init__` 使用 `inspect.signature(metric).bind(None, None, None, None, None)` 驗證 metric 能否接受五個參數（`gold, pred, trace, pred_name, pred_trace`）。這個檢查只驗證參數數量，`async def` 函數也能通過，但執行期仍會出問題；程式碼中沒有 `inspect.iscoroutinefunction` 檢查，也沒有 `asyncio` 或 `await`。[^gepa-py]

### 3. 評分路徑全為同步呼叫

`gepa_utils.py` 中的 `DspyAdapter` 有三條評分路徑，全部以同步方式呼叫 metric[^gepa-utils]：

- 一般路徑：包裝成 `def score(gold, pred, trace=None): return self.metric_fn(gold, pred, trace, None, None)`，再交給 `Evaluate` 或 `bootstrap_trace_data`。
- Flex 路徑：把 metric 直接交給 `gepa_flex_utils.py` 的 `evaluate_with_trace()`，該檔直接呼叫 `result = metric_fn(...)`，同樣沒有 `await`。[^gepa-flex]
- 反思回饋路徑：`gepa.py` 的 `feedback_fn_creator` 直接呼叫 `self.metric_fn(...)`，`compile()` 也只呼叫同步的 `gepa.optimize(...)`，未使用 `aoptimize` 或非同步入口。[^gepa-py]

### 4. 平行化是靠執行緒，不是事件迴圈

`DspyAdapter.batch_evaluate()` 以 `ThreadPoolExecutor` 搭配 `contextvars.copy_context()` 平行執行各候選的 `evaluate()`；檔案中沒有 `asyncio`、`await` 或 `asyncio.run`。[^gepa-utils]

## 為什麼直接寫 `async def` 不行

若把 `async def metric(...)` 直接交給 GEPA，每次呼叫會得到一個 coroutine 物件而未被啟動：`score()` 把它當成浮點數回傳、`Evaluate` 無法做分數彙總，而 reflection 流程拿到的 `fb` 會是 coroutine，對其取用 `score` 或 `feedback` 鍵甚至會拋出 `TypeError: 'coroutine' object is not subscriptable`。即使某些比較恰好不報錯，分數也會完全失真。[^gepa-utils]

## 官方與社群的狀態

- **DSPy GitHub Repo**：約 39.7k stars、MIT 授權，最新版本為 3.5.1（2026-12-18）。[^dspy-repo]
- **Issue #9001**（2025-10-30 開啟，仍為 open，標籤 `enhancement`）：標題為「[Feature] Add asynchronous methods to GEPA (cant use a metric callback that has async code in it)」，使用者明確詢問 async metric；協作者 LakshyAAAgrawal 回覆建議暫時在同步 `metric_fn` 內用 `asyncio.run()` 呼叫，並指出這「不理想，只是實作前的權宜作法」，同時連結上游 `gepa-ai/gepa#61`。[^issue-9001]
- **Issue #9075**（2025-11-19 開啟，仍為 open）：GEPA 搭配 async 模組時，因 GEPA 在 `ThreadPoolExecutor` 執行緒上執行，會出現 `got Future attached to a different loop` 錯誤。協作者建議 `dspy.context(allow_tool_async_sync_conversion=True)`，但回報者表示無效，最後自行以 `BackgroundEventLoop` 單例加上 `run_coroutine_threadsafe` 包裝 `aforward` 繞過。[^issue-9075]
- **Issue #892**（2024-04-23 開啟、已關閉）：DSPy 最早的 async metric 詢問，回應為「DSPy currently does not support async execution」，並建議 `loop.run_until_complete(...)` 權宜方法。[^issue-892]
- **Issue #1708**（2024-10-28 開啟，仍為 open）：在 metric 內使用 `loop.run_until_complete()` 會導致編譯隨機凍結，反映事件迴圈與同步執行緒池混用造成的問題。[^issue-1708]
- **上游 GEPA（gepa-ai/gepa）**：Issue #61（2025-09-06 開啟，仍在 open 討論）追蹤非同步設計。值得注意的是，上游曾在 2026-03-19 有提交 `feat: async evaluator support + aoptimize / aoptimize_anything entry points`，提供非同步評估器與 `aoptimize` 入口。[^gepa61] 不過截至本文查閱的 DSPy `main` 版本，`dspy/teleprompt/gepa/gepa.py` 仍只呼叫同步的 `optimize()`，尚未接上 `aoptimize`。[^gepa-py]

## 現行可行做法

1. **同步包裝（官方建議的權宜方案）**：保留同步 `def metric(...)`，在內部以 `asyncio.run(...)` 呼叫非同步評分邏輯。注意 GEPA 會在 `ThreadPoolExecutor` 執行緒上呼叫 metric，每次 `asyncio.run()` 會建立新的 event loop，若評分邏輯持有跨執行緒的連線（如 `aiohttp`/`httpx` 連線池）仍可能遇到 event loop 綁定錯誤。[^issue-9001][^issue-9075]
2. **專用背景事件迴圈**：若必須重用非同步客戶端，可建立一個單例的 `BackgroundEventLoop`（在獨立執行緒跑 `loop.run_forever()`），並以 `asyncio.run_coroutine_threadsafe(coro, loop).result()` 從同步 metric 安全地送 coroutine 到該迴圈。這是 Issue #9075 回報者實測可用的作法。[^issue-9075]
3. **自訂 Adapter / metric 外殼**：透過自訂 `DspyAdapter` 或於 metric 外包一層同步轉接層，把非同步評分結果以阻塞方式轉回分數，避免直接讓 GEPA 拿到未等待的 coroutine。[^gepa-utils]
4. **等待上游支援**：追蹤 DSPy Issue #9001 與上游 `gepa-ai/gepa#61`，等 DSPy 正式接入上游的 async evaluator / `aoptimize` 入口後再改用原生非同步 metric。[^issue-9001][^gepa61]

## 小結

| 項目 | 結論 |
|---|---|
| GEPA 原生支援 `async def` metric | 否 |
| 是否檢查 `iscoroutinefunction` | 否 |
| GEPA 評分程式碼是否使用 `asyncio`/`await` | 否 |
| 平行化機制 | `ThreadPoolExecutor` |
| 建議做法 | 同步 metric 內呼叫 `asyncio.run()`，或使用背景事件迴圈＋`run_coroutine_threadsafe` |
| 官方追蹤 | DSPy #9001、#9075；上游 gepa-ai/gepa#61 |

[^gepa-py]: Stanford NLP Group. (n.d.). *dspy/teleprompt/gepa/gepa.py (main branch)*. Retrieved 2026-12-25, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/gepa/gepa.py

[^gepa-utils]: Stanford NLP Group. (n.d.). *dspy/teleprompt/gepa/gepa_utils.py (main branch)*. Retrieved 2026-12-25, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/gepa/gepa_utils.py

[^gepa-flex]: Stanford NLP Group. (n.d.). *dspy/teleprompt/gepa/gepa_flex_utils.py (main branch)*. Retrieved 2026-12-25, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/gepa/gepa_flex_utils.py

[^dspy-repo]: Stanford NLP Group. (n.d.). *dspy: The framework for programming—not prompting—language models*. GitHub. Retrieved 2026-12-25, from https://github.com/stanfordnlp/dspy

[^issue-9001]: CM-P-Sood. (2025-10-30). *[Feature] Add asynchronous methods to GEPA (cant use a metric callback that has async code in it) (Issue #9001)*. GitHub. Retrieved 2026-12-25, from https://github.com/stanfordnlp/dspy/issues/9001

[^issue-9075]: hung-phan. (2025-11-19). *[Feature] How to support training with async tool? (Issue #9075)*. GitHub. Retrieved 2026-12-25, from https://github.com/stanfordnlp/dspy/issues/9075

[^issue-892]: BrianSemiglia. (2024-04-23). *Async Metric (Issue #892)*. GitHub. Retrieved 2026-12-25, from https://github.com/stanfordnlp/dspy/issues/892

[^issue-1708]: bdytx5. (2024-10-28). *Compile Freezes silently with Async metric (Issue #1708)*. GitHub. Retrieved 2026-12-25, from https://github.com/stanfordnlp/dspy/issues/1708

[^gepa61]: LakshyAAAgrawal. (2025-09-06). *Parallelization and Concurrency: Async vs Multithread GEPA (Issue #61)*. GitHub. Retrieved 2026-12-25, from https://github.com/gepa-ai/gepa/issues/61
