# DSPy 如何處理「不可用的參數組合」(unavailable arms)：以 Anthropic 模型開啟 thinking 時 temperature 必須為 1 為例

## 摘要

本報告探討 DSPy（Stanford NLP 開發的宣告式 LLM 程式設計框架）在面對「某些模型不支援特定參數組合」時採取的策略。核心案例為 Anthropic Claude 模型在啟用 extended thinking 時，`temperature` 只能設為 `1`（或省略）、`top_k` 不相容、`top_p` 僅允許 0.95 至 1 之間的約束。

結論是：DSPy 並非以單一機制處理此問題，而是分層處理：

- **LM 建構期 (eager validation)**：對 OpenAI 推理模型硬性檢查 `temperature=1.0` 與 `max_tokens>=16000`，違反即拋出 `LMConfigurationError`。
- **能力目錄期 (capabilities)**：以 provider dialect 為單位維護「支援參數集合」，Anthropic 方言可透過 `sampling_params="reject"` 移除 `temperature`/`top_p`/`top_k`。
- **請求期 (request)**：不支援的參數會拋出 `LMUnsupportedFeatureError`，且**不會**自動重試或自動丟棄參數。
- **優化器期 (optimizer)**：候選（candidate / trial，即廣義的「arm」）在評估階段發生例外時，會被 `try/except` 轉為分數 `0.0`，使該組合自然被排除，而非讓整個優化流程崩潰。

值得注意的是，針對 **Anthropic 的 thinking 情境**，DSPy 目前**沒有**等價於 OpenAI 推理模型的建構期驗證；開發者若在開啟 thinking 時給定非 1 的 temperature，錯誤會由 Anthropic 伺服器以 HTTP 400 回傳，而非由 DSPy 主動攔截。

---

## 1. 問題背景：Anthropic 的參數約束

Anthropic 的 extended thinking（延伸思考）與新一代模型對取樣參數有嚴格限制。依官方文件，限制分為數個層級[^anthropic-thinking]：

| 情境 | `temperature` | `top_p` | `top_k` |
|---|---|---|---|
| 舊模型 + extended thinking（API 版本早於 2026-10-21） | 必須為 `1` 或省略 | 僅允許 0.95–1 | 不相容（400 錯誤） |
| 新一代模型（Claude 4.7 系列以上） | 非預設值即 400 錯誤 | 非預設值即 400（預設為 0.99） | 非預設值即 400 |
| API 版本 2026-10-21 起（所有模型） | 任何值皆 400 | 任何值皆 400 | 任何值皆 400 |

文件原文如下[^anthropic-thinking]：

> On Claude Fable 5.2, Claude Mythos 5.2, ... Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, and Claude Haiku 5.5, non-default `temperature`, `top_p`, or `top_k` values return a 400 error on every request, regardless of whether thinking is used. ... Starting with API version `2026-10-21`, a request that includes `temperature`, `top_p`, or `top_k` at any value returns a 400 error on every model. On older models in API versions before `2026-10-21`, the restriction applies only while thinking is on: `temperature` and `top_k` are incompatible with thinking, and `top_p` is allowed at values between 0.95 and 1.

社群回報的實際錯誤訊息為[^onehub]：

> `temperature may only be set to 1 when thinking is enabled.`

也就是說，「arm 不可用」在此情境下是真實存在的：同一個模型在 thinking 開啟與關閉時，可接受的參數集合並不相同。

---

## 2. DSPy 的分層處理策略

下圖為 DSPy 請求生命週期中的參數驗證與錯誤處理層級：

```mermaid
flowchart TD
    A["dspy.LM(model, temperature, max_tokens, thinking=...)"] --> B{"建構期檢查"}
    B -->|"OpenAI 推理模型<br/>temperature!=1 或 max_tokens<16000"| C["拋出 LMConfigurationError"]
    B -->|"其他模型 (含 Anthropic)"| D["存入 self.kwargs"]
    D --> E["build_request 合併 kwargs 與呼叫期選項"]
    E --> F{"capabilities 支援參數集合"}
    F -->|"sampling_params=reject"| G["移除 temperature/top_p/top_k"]
    F -->|"native engine 遇到未對應參數"| H["拋出 LMUnsupportedFeatureError"]
    G --> I["送往 provider"]
    H --> J["錯誤對應: UnsupportedParamsError<br/>→ LMUnsupportedFeatureError (不重試)"]
    I --> K{"provider 回應"}
    K -->|"400 (如 Anthropic thinking 溫度限制)"| J
    K -->|"成功"| L["回傳結果"]
```

### 2.1 建構期：OpenAI 推理模型的 eager validation

DSPy 在 `dspy/clients/lm.py` 中對 **OpenAI 推理模型** 進行硬性驗證。首先以正規表達式判斷模型家族[^dspy-lm]：

```python
def _is_openai_reasoning_model(model: str) -> bool:
    model_family = model.split("/")[-1].lower() if "/" in model else model.lower()
    # Every gpt-5 generation, including dotted versions (gpt-5.6-luna), is a
    # reasoning family. The "-chat" variants are the documented exception.
    return re.match(
        r"^(?:o[1345](?:-(?:mini|nano|pro))?(?:-\d{4}-\d{2}-\d{2})?|gpt-5(?:\.\d+)*(?!-chat)(?:-.*)?)$",
        model_family,
    ) is not None
```

若符合，則在建構期即檢查參數，違反即拋出錯誤[^dspy-lm]：

```python
if _is_openai_reasoning_model(self.model):
    if (temperature and temperature != 1.0) or (max_tokens and max_tokens < 16000):
        raise LMConfigurationError(
            "OpenAI's reasoning models require passing temperature=1.0 or None and max_tokens >= 16000 or None to "
            "`dspy.LM(...)`, e.g., dspy.LM('openai/gpt-5', temperature=1.0, max_tokens=16000)",
            model=self.model,
            provider=self._provider_name,
        )
    self.kwargs = dict(temperature=temperature, max_completion_tokens=max_tokens, **kwargs)
```

此為「fail fast」策略：在優化器執行之前，就以清楚訊息拒絕不合法的組合，且**不會**默默覆寫使用者設定。

### 2.2 能力目錄期：provider dialect 的支援參數集合

DSPy 在 `dspy/clients/capabilities.py` 的 `_capabilities()` 中，依 provider dialect 建立「支援參數集合」。對 Anthropic 方言的關鍵邏輯為[^dspy-capabilities]：

```python
params = {"temperature", "max_tokens", "top_p", "stream"}
...
elif definition.dialect == "anthropic":
    if isinstance(definition.compat, AnthropicCompat):
        compat = resolve_anthropic_compat(definition.compat)
    else:
        compat = resolve_anthropic_compat(AnthropicCompat.preset(definition.compat or "anthropic"))
    media_policy = compat.tool_result_media
    params.update({"stop", "top_k"})
    if schema and compat.structured_output != "reject":
        params.add("response_format")
    else:
        schema = False
    if compat.sampling_params == "reject":
        params.difference_update({"temperature", "top_p", "top_k"})
```

其中 `sampling_params` 欄位的完整定義如下[^dspy-compat]：

```python
# Whether temperature / top_p / top_k reach the wire.  "reject" raises
# before the wire on a server that documents none of them and swallows
# them silently (Moonshot: `temperature: 0.5` is HTTP 200 here while the
# same server's chat wire answers "only 1 is allowed for this model" —
# live 2026-09-03; MAP-8 §2).
AnthropicSamplingParams = Literal["auto", "send", "reject"]
```

當 `sampling_params == "reject"`，`temperature`、`top_p`、`top_k` 會從支援參數集合中被移除。

**關鍵限制**：此機制是「以 provider 為單位」的靜態設定，而非「動態依 thinking 是否啟用」調整。目前 `ANTHROPIC_PRESETS` 中，僅 Moonshot AI 這個 Anthropic-wire 相容供應商設定為 `sampling_params="reject"`[^dspy-compat]：

```python
ANTHROPIC_PRESETS: dict[str, AnthropicCompat] = {
    "anthropic": AnthropicCompat(),
    "deepseek": AnthropicCompat(thinking_format="deepseek", ...),
    "meta": AnthropicCompat(thinking_format="adaptive", ...),
    "moonshotai": AnthropicCompat(
        thinking_format="effort",
        thinking_replay="unsigned",
        ...
        sampling_params="reject",
        ...
    ),
}
```

換言之，**標準 Anthropic Claude 預設不啟用 `reject`**，因此當使用者開啟 thinking 卻給定非 1 的 temperature 時，DSPy 的能力層**不會**主動移除該參數。

### 2.3 請求期：thinking 參數以擴充 (extension) 形式通過

Anthropic 的 `thinking` 參數（含 `type`、`budget_tokens`）並非 DSPy LM 的宣告參數，而是透過 `**kwargs` 存入 `self.kwargs` 並傳遞[^dspy-lm]。在 `dspy/clients/requests.py` 中，對 Anthropic adapter 有特殊處理[^dspy-requests]：

```python
native_thinking = None
if provider_controls and selection is not None:
    if not selection.native:
        passthrough.update({key: body.pop(key) for key in provider_controls})
    elif selection.resolution.adapter == "AnthropicLM" and "thinking" in body:
        # The Messages writer already accepts this object via extensions.
        # Keep its budget/disable semantics out of the Chat-only reader.
        native_thinking = passthrough["thinking"] = body.pop("thinking")
```

在 `dspy/clients/backend_selection.py` 中亦有對應的排除邏輯，避免 `thinking` 被誤判為不支援的 provider 選項[^dspy-backend]：

```python
if resolution.adapter == "AnthropicLM":
    # Messages owns the provider-shaped thinking object, including
    # budget and disable controls carried unchanged by the builder.
    extra -= {"thinking"}
```

### 2.4 錯誤對應：不支援參數不重試

DSPy 不使用 tenacity。重試是 `dspy/clients/execution.py` 中的手動 `for` 迴圈，預設 `num_retries=3`，採指數退避（`2^(min(attempt,6))`，上限 60 秒）[^dspy-execution]。

哪些錯誤可重試由 `dspy/utils/exceptions.py` 定義[^dspy-exceptions]：

```python
_RETRYABLE_LM_ERRORS = (LMRateLimitError, LMTimeoutError, LMServerError, LMTransportError, LMLockTimeoutError)
```

LiteLLM 例外透過 `dspy/clients/engines/litellm_errors.py` 對應[^dspy-litellm-errors]：

| LiteLLM 例外 | lm15 型別 | DSPy 公開型別 | 是否重試 |
|---|---|---|---|
| `UnsupportedParamsError` | `UnsupportedFeatureError` | `LMUnsupportedFeatureError` | 否 |
| `BadRequestError` | `InvalidRequestError` | `LMInvalidRequestError` | 否 |

由於兩者皆不在 `_RETRYABLE_LM_ERRORS` 中，DSPy 的迴圈會直接 `raise`，**不會**嘗試移除出錯參數後重送。此外，DSPy 程式碼中**沒有任何** `litellm.drop_params` 設定或 on-error 參數改寫邏輯；LiteLLM 引擎甚至明確關閉自身的重試與快取[^dspy-litellm-engine]：

```python
data.update(num_retries=0, cache={"no-cache": True, "no-store": True})
```

`supported_params` 僅作為屬性存在，未被用於請求路徑中的過濾[^dspy-lm]：

```python
@property
def supported_params(self) -> set[str]:
    from dspy.clients.capabilities import capabilities
    return set(capabilities(self).params)
```

### 2.5 優化器期：候選組合的軟性拒絕

DSPy 的優化器（MIPROv2、GEPA、BootstrapFinetune、BetterTogether）並非教科書式的多臂吃角子老虎（multi-armed bandit），但可將「候選 (candidate) / 試驗 (trial)」視為廣義的 arm。當某個 arm 因模型設定不合法而在評估時失敗時，行為如下：

- **MIPROv2**：以 Optuna 的 `suggest_categorical` 對每個 predictor 的 instruction 索引與 demo 集合索引進行搜尋；所有組合在定義域內皆合法，故無參數層級的無效組合。評估失敗由 `eval_candidate_program` 處理[^dspy-utils]：

```python
def eval_candidate_program(batch_size, trainset, candidate_program, evaluate, rng=None):
    """Evaluate a candidate program on the trainset, using the specified batch size."""

    try:
        # Evaluate on the full trainset
        if batch_size >= len(trainset):
            return evaluate(candidate_program, devset=trainset, callback_metadata={"metric_key": "eval_full"})
        # Or evaluate on a minibatch
        else:
            return evaluate(
                candidate_program,
                devset=create_minibatch(trainset, batch_size, rng),
                callback_metadata={"metric_key": "eval_minibatch"}
            )
    except Exception:
        logger.error("An exception occurred during evaluation", exc_info=True)
        # TODO: Handle this better, as -ve scores are possible
        return dspy.Prediction(score=0.0, results=[])
```

任何例外都會被轉為分數 `0.0`，使該組合被自然淘汰，而不會中斷整個優化流程。

- **`max_errors`**：MIPROv2 的 `max_errors` 預設沿用 `dspy.settings.max_errors`（預設 `10`），傳入 `Evaluate` 與 `ParallelExecutor`，控制「每個範例失敗多少次後中止整體評估」。超過上限時 `ParallelExecutor` 會拋出例外，再由上方的 `try/except` 轉為 `0.0`[^dspy-utils]。

- **GEPA**：arm 表示為 `dict[str, str]`（元件名稱 → 指令文字）。若候選程式建構失敗（`SyntaxError` 或 `CodeInterpreterError`），整批會被標記為失敗分數（`failure_score`，預設 0.0）；`skip_perfect_score=True` 使反思資料集僅包含失敗案例；格式解析失敗預設會被跳過[^dspy-gepa]。

- **BetterTogether**：以策略字串（如 `"p -> w -> p"`）串接子優化器。無效策略鍵拋出 `ValueError`；若某步驟發生例外，會設定 `flag_compilation_error_occurred = True` 並提早中止，回傳目前為止最佳程式[^dspy-bettertogether]。

---

## 3. 歷史脈絡：DSPy 對推理模型參數的演進

DSPy 對「模型特定參數約束」的處理歷經多次演進：

| 日期 (ISO 8601) | 事件 | 內容 |
|---|---|---|
| 2025-04-17 | Issue #8078 | o4 模型未被 `dspy/clients/lm.py` 的正規表達式涵蓋，導致收到 `max_tokens` 而非 `max_completion_tokens`；後修復[^issue8078] |
| 2025-08-08 | Issue #8612 | DSPy 對 GPT-5 誤傳 `max_tokens` 而非 `max_completion_tokens`，且 temperature 亦不支援；DSPy 3.0.0b4 修復[^issue8612] |
| 2025-08-13 | Issue #8642 | MIPROv2 的 `init_temperature=1.0` 在 GPT-5 系列失敗；`init_temperature=None` 則觸發 `TypeError`；後修復[^issue8642] |
| 2025-09-11 | Issue #8796 | 要求為推理模型新增 `reasoning` 參數。社群回報 Anthropic 對 `reasoning_effort` 與 `thinking` 皆拋出 `UnsupportedParamsError`；以 `**kwargs` 為既有 workaround[^issue8796] |
| 2025-09-25 | Issue #8854 | 要求可設定 `thinking_budget`；維護者確認已可透過 kwargs 傳遞至 LiteLLM[^issue8854] |
| 2025-11-07 | Issue #9032 / PR #9033 | Azure `gpt-5-chat` 被誤判為推理模型，強制 `temperature=1.0` 並傳送不支援參數導致 400；以負向預查 `(?!-chat)` 修復[^issue9032] |
| 2026-09-11 | PR #10366 | 將 LM 層改為 lm15 引擎，引入 vendored 的 `AnthropicCompat` 與 `sampling_params` 機制[^pr10366] |
| 2026-10-28 | PR #10713 | Adapter 遷移至 canonical request/response，支援「尊重明確停用 thinking」[^pr10713] |
| 2026-11-08 | PR #10816 | 更新 vendored lm15 至 2.2.0，新增 Claude reasoning summary 的 `thinking.display="summarized"`[^pr10816] |
| 2026-11-10 | Release 3.5.0 | 「A Lighter, Faster Foundation」，lm15 引擎、RLM/Flex/GEPA 畢業、預設改用 XMLAdapter[^dspy-release] |

DSPy 專案目前約有 **39,479** 顆星（擷取於 2026-12-10）[^dspy-repo]。

---

## 4. 綜合分析：為何 Anthropic thinking 情境仍有落差

將上述機制對照 Anthropic 的約束，可歸納出以下觀察：

1. **驗證不對稱**。DSPy 對 OpenAI 推理模型有硬性的建構期驗證（`temperature=1.0`、`max_tokens>=16000`），但對 Anthropic 的 thinking+temperature 組合**沒有**等價檢查。使用者若寫 `dspy.LM("anthropic/claude-sonnet-4-7", thinking={"type": "enabled", "budget_tokens": 10000})` 而未設定 `temperature=1`，錯誤會來自 Anthropic 伺服器的 HTTP 400，而非 DSPy 的友善訊息。

2. **能力目錄為靜態且以 provider 為單位**。`sampling_params="reject"` 是 provider presets 的固定欄位，並非依「thinking 是否啟用」動態切換。標準 Anthropic preset 未設為 `reject`，因此無法表達「同一模型在思考開／關時參數集合不同」這種情境相依的 arm 可用性。

3. **無自動丟棄參數機制**。DSPy 不設定 `litellm.drop_params`，也不在收到 `UnsupportedParamsError` 後改寫並重送請求；`LMUnsupportedFeatureError` 屬不可重試錯誤，會直接拋出。

4. **優化器的容錯落在分數層**。由於 `eval_candidate_program` 會將任何例外轉為 `0.0`，一個因參數不相容而失敗的候選組合，在優化過程中會被「軟性淘汰」，但代價是使用者可能只看到分數低落，而需自行從日誌 (`exc_info=True`) 追查根因。

5. **錯誤訊息品質不一**。OpenAI 路徑提供明確的修正指引（`LMConfigurationError` 訊息含範例），Anthropic 路徑則仰賴伺服器原始錯誤。

---

## 5. 對開發者的實務建議

- 使用 Anthropic 模型並啟用 thinking 時，**完全省略** `temperature`、`top_p`、`top_k`，讓其採用預設值；舊模型上 temperature 預設為 1，符合要求[^anthropic-thinking]。
- 若需要同時支援 thinking 開／關的多組設定，應在應用層自行維護「依 thinking 狀態切換參數」的邏輯，因為 DSPy 的能力層不會自動處理。
- 在優化器中若觀察到大量 `0.0` 分數，可檢查日誌中的 `An exception occurred during evaluation`（`exc_info=True`）以確認是否為參數不相容所致[^dspy-utils]。
- 對於非 OpenAI 且非 Anthropic-wire 的供應商，可透過 `sampling_params="reject"` 之類的 compat 設定，或在 LiteLLM 層以自訂 client 處理，來表達參數支援差異。

---

## 6. 結論

DSPy 對「不可用 arm」的處理採取**分層、以靜態能力目錄為主、優化器層軟性容錯**的策略。它對 OpenAI 推理模型提供了積極的建構期驗證，但對 Anthropic extended/adaptive thinking 的參數約束，則依賴 provider 端回傳錯誤，並未在 DSPy 內部進行情境相依的動態參數裁剪。這種設計在追求供應商中立與低維護成本的同時，也造成了跨供應商錯誤體驗的不一致。

---

## 註腳

[^anthropic-thinking]: Anthropic. (n.d.). Thinking. Retrieved 2026-12-11, from https://docs.anthropic.com/en/docs/build-with-claude/thinking

[^dspy-lm]: DSPy (Stanford NLP). (2026). dspy/clients/lm.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/clients/lm.py

[^dspy-capabilities]: DSPy (Stanford NLP). (2026). dspy/clients/capabilities.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/clients/capabilities.py

[^dspy-compat]: DSPy (Stanford NLP). (2026). dspy/_vendor/lm15/compat.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/_vendor/lm15/compat.py

[^dspy-requests]: DSPy (Stanford NLP). (2026). dspy/clients/requests.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/clients/requests.py

[^dspy-backend]: DSPy (Stanford NLP). (2026). dspy/clients/backend_selection.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/clients/backend_selection.py

[^dspy-execution]: DSPy (Stanford NLP). (2026). dspy/clients/execution.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/clients/execution.py

[^dspy-exceptions]: DSPy (Stanford NLP). (2026). dspy/utils/exceptions.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/utils/exceptions.py

[^dspy-litellm-errors]: DSPy (Stanford NLP). (2026). dspy/clients/engines/litellm_errors.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/clients/engines/litellm_errors.py

[^dspy-litellm-engine]: DSPy (Stanford NLP). (2026). dspy/clients/engines/litellm_engine.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/clients/engines/litellm_engine.py

[^dspy-utils]: DSPy (Stanford NLP). (2026). dspy/teleprompt/utils.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/utils.py

[^dspy-gepa]: DSPy (Stanford NLP). (2026). dspy/teleprompt/gepa/gepa_utils.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/gepa/gepa_utils.py

[^dspy-bettertogether]: DSPy (Stanford NLP). (2026). dspy/teleprompt/bettertogether.py [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/stanfordnlp/dspy/main/dspy/teleprompt/bettertogether.py

[^issue8078]: DSPy (Stanford NLP). (2025, April 17). [Bug] dspy doesn't handle o4 models properly (Issue #8078). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/issues/8078

[^issue8612]: DSPy (Stanford NLP). (2025, August 8). [Bug] DSPy incorrectly passes max_tokens to OpenAI GPT-5 models instead of max_completion_tokens (Issue #8612). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/issues/8612

[^issue8642]: DSPy (Stanford NLP). (2025, August 13). [Bug] MIPROv2 Temperature argument not supported by GPT-5 series (Issue #8642). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/issues/8642

[^issue8796]: DSPy (Stanford NLP). (2025, September 11). [Feature] Add reasoning parameter to reasoning models (Issue #8796). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/issues/8796

[^issue8854]: DSPy (Stanford NLP). (2025, September 25). [Feature] contextual caching and thinking_budget configuration (Issue #8854). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/issues/8854

[^issue9032]: DSPy (Stanford NLP). (2025, November 7). [Bug] Azure gpt-5-chat incorrectly classified as reasoning model (Issue #9032). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/issues/9032

[^pr10366]: DSPy (Stanford NLP). (2026, September 11). Run the LM layer through lm15 engines and retire the 3.3 experimental types (Pull Request #10366). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/pull/10366

[^pr10713]: DSPy (Stanford NLP). (2026, October 28). Migrate adapters and candidates to canonical requests and responses (Pull Request #10713). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/pull/10713

[^pr10816]: DSPy (Stanford NLP). (2026, November 8). Update vendored lm15 to 2.2.0 with streaming and reasoning coverage (Pull Request #10816). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/pull/10816

[^dspy-release]: DSPy (Stanford NLP). (2026, November 10). DSPy 3.5: A Lighter, Faster Foundation (Release 3.5.0). GitHub. Retrieved 2026-12-11, from https://github.com/stanfordnlp/dspy/releases

[^dspy-repo]: DSPy (Stanford NLP). (2026). stanfordnlp/dspy [Repository metadata]. GitHub API. Retrieved 2026-12-10, from https://api.github.com/repos/stanfordnlp/dspy

[^onehub]: one-hub (2025). temperature may only be set to 1 when thinking is enabled (Issue #529). GitHub. Retrieved 2026-12-11, from https://github.com/MartialBE/one-hub/issues/529
