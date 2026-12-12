# LiteLLM：從呼叫端對 request 打標籤以利日誌過濾與分類

## 摘要

LiteLLM（一個以 Python 撰寫的 LLM Gateway／Proxy，同時具備 Rust 核心，截至 2026-12 於 GitHub 約有 65.0k stars[^stars]）支援多種「在呼叫端為單一 request 打標籤」的機制。這些標籤最終會匯流到日誌／支出記錄（spend logs）的 `request_tags` 欄位，可用於過濾與分類。主要方式包含：request body 的 `tags` 欄位、body 內 `metadata.tags`、HTTP header `x-litellm-tags`，以及用於攜帶任意鍵值資料的 `x-litellm-spend-logs-metadata` header。此外 LiteLLM 另提供請求關聯 ID（`trace_id` / `session_id`）作為跨日誌行追蹤的輔助機制。

**結論：可以。** 呼叫端能夠在 request 上附加標籤與中介資料，且這些資訊會被寫入記錄中，方便日後過濾、分類與成本歸屬分析。

---

## 1. 核心概念：標籤（tags）與中介資料（metadata）

LiteLLM 的 observability 設計中，與「打標籤」最相關的是兩個概念：

- **tags（標籤）**：一個字串陣列，主要用於支出追蹤（spend tracking）與日誌分類。所有來源的標籤會被合併（flatten）進標準日誌負載（Standard Logging Payload）的 `request_tags` 欄位[^logging_spec][^request_tags]。
- **metadata（中介資料）**：一個物件，可攜帶自訂鍵值、trace 資訊、session 資訊等。其中亦包含 `tags` 子欄位，以及 `spend_logs_metadata` 這類自訂鍵值欄位[^logging][^logging_spec]。

---

## 2. 從呼叫端打標籤的四種方式

LiteLLM 官方文件指出標籤（tags）可從四個位置指定：model config、HTTP header、request body 的直接 `tags` 欄位、以及 body 內巢狀的 `metadata.tags`[^request_tags]。

### 2.1 Request body 直接 `tags` 欄位

在請求 JSON body 中直接放入 `tags`，值必須是字串陣列[^request_tags]：

```bash
curl -X POST 'http://0.0.0.0:4000/chat/completions' \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello"}],
    "tags": ["team-api", "production", "us-east-1"]
  }'
```

使用官方 OpenAI Python SDK 時，因該 SDK 的 chat completions 方法本身不接受 `tags` 參數，需透過 `extra_body` 傳遞：

```python
from openai import OpenAI

client = OpenAI(api_key="sk-<your-litellm-api-key>", base_url="http://0.0.0.0:4000/v1/")

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello"}],
    extra_body={"tags": ["team-api", "production"]}
)
```

### 2.2 Request body 巢狀 `metadata.tags`

也可將標籤放在 `metadata` 物件之下。此形式常被用於傳遞給日誌整合（如 Langfuse）作為 trace／generation 的標籤[^logging][^request_tags]：

```bash
curl -X POST 'http://0.0.0.0:4000/chat/completions' \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "write a short poem"}],
    "user": "palantir",
    "metadata": {
      "tags": ["jobID:214590dsff09fds", "taskName:run_page_classification"]
    }
  }'
```

### 2.3 HTTP header `x-litellm-tags`

對於不想改動 body 的 OpenAI 相容客戶端，可改用 header。值為以逗號分隔的字串，前後空白會自動去除[^request_tags]：

```bash
curl -X POST 'http://0.0.0.0:4000/chat/completions' \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'x-litellm-tags: team-api,production,us-east-1' \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

OpenAI Python SDK 可透過 `extra_headers` 送出：

```python
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello"}],
    extra_headers={"x-litellm-tags": "team-api,production,us-east-1"}
)
```

### 2.4 HTTP header `x-litellm-spend-logs-metadata`（任意鍵值）

若需要的不只是標籤，而是任意鍵值對（key-value），可用 `x-litellm-spend-logs-metadata` header。其值必須是 JSON 編碼後的字串，內容會進入 spend log 的 `metadata.spend_logs_metadata` 欄位[^spend_metadata]：

```bash
curl -X POST 'http://0.0.0.0:4000/chat/completions' \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'x-litellm-spend-logs-metadata: {"user_id": "12345", "project_id": "proj_abc", "request_type": "chat_completion"}' \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

LiteLLM 自身的工具鏈（如 harness／codex 整合）即採用此模式：gateway 會在請求中加入 `x-litellm-tags` 與 `x-litellm-spend-logs-metadata`，使 spend log 同時攜帶標籤與中介資料[^spend_metadata]。

---

## 3. 覆寫優先序（Precedence）

當多個來源同時提供標籤時，LiteLLM 定義了明確的優先序。官方文件原文為[^request_tags]：

> When tags are provided via header or request body, they override any tags configured in the model deployment. If both header and body tags are provided, body tags take precedence.

依此可整理出由高到低的優先序：

| 優先序 | 來源 | 位置／名稱 | 格式 |
|---|---|---|---|
| 1（最高） | Request body | `tags` 或 `metadata.tags` | 字串陣列 |
| 2 | HTTP header | `x-litellm-tags` | 逗號分隔字串 |
| 3（基線） | Model config | `model_list[].litellm_params.tags` | 字串陣列（YAML） |

也就是說：**body 標籤 > header 標籤 > model 部署層級標籤**[^request_tags]。

此外，金鑰（virtual key）與團隊（team）層級也能設定預設標籤，於建立時以 `metadata.tags` 指定，之後該金鑰／團隊的每個請求都會自動帶上這些標籤[^request_tags]。

```bash
# 於產生 virtual key 時指定預設標籤
curl -L -X POST 'http://0.0.0.0:4000/key/generate' \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"metadata": {"tags": ["customer-acme", "tier-premium"]}}'
```

---

## 4. 標籤在日誌中如何呈現

### 4.1 Spend logs：`request_tags` 欄位

所有來源的標籤會被合併寫入 `LiteLLM_SpendLogs` 資料表的 `request_tags` 欄位[^request_tags]：

```json
{
  "request_id": "chatcmpl-abc123",
  "request_tags": ["AWS_IAM_PROD", "team-api", "production"],
  "spend": 0.002,
  "model": "gpt-4o"
}
```

### 4.2 Standard Logging Payload

傳遞給日誌回呼（callbacks）的 `StandardLoggingPayload` 物件中，`request_tags` 為頂層欄位（型別為 list）；其 `metadata` 物件則包含 `spend_logs_metadata`（自訂鍵值）與 `requester_custom_headers`（客戶端自帶的 `x-*` header）等欄位[^logging_spec]。部分關鍵欄位如下：

| 欄位 | 型別 | 說明 |
|---|---|---|
| `request_tags` | `list` | 合併後的所有請求標籤 |
| `trace_id` | `str` | 用於關聯同一整體請求下的多次 LLM 呼叫 |
| `session_id` | `str` | 終端使用者／對話 session id |
| `metadata.spend_logs_metadata` | `Optional[dict]` | 自訂鍵值對 |
| `metadata.requester_custom_headers` | `dict` | 客戶端自帶的 `x-*` header |
| `end_user` | `Optional[str]` | OpenAI `user` 參數對應之終端使用者識別 |

### 4.3 傳遞至外部日誌整合

- **Langfuse**：`metadata.tags` 會作為 trace／generation 的標籤傳入[^logging]。可透過 `langfuse_default_tags` 設定哪些 LiteLLM 內部欄位（如 `user_api_key_alias`、`user_api_key_user_email`、`cache_hit` 等）自動成為標籤；預設情況下 LiteLLM 不會記錄這些內部欄位[^logging]。
- **OpenTelemetry**：標籤以 `request_tags` 出現於 `standard_logging_payload`，並可在 OTEL span 上以 `metadata.request_tags` 取得[^otel]。

```yaml
litellm_settings:
  success_callback: ["langfuse"]
  langfuse_default_tags: ["cache_hit", "user_api_key_alias", "user_api_key_user_email", "user_api_key_team_alias"]
```

---

## 5. 如何依標籤過濾／查詢日誌

### 5.1 `/spend/logs/v2`（分頁查詢，建議使用）

主要查詢端點為 `/spend/logs/v2`，支援的過濾參數包含 `start_date`、`end_date`、`page`、`page_size`（上限 1000），以及 `api_key`、`user_id`、`team_id`、`model`、`status_filter`、`min_spend`、`max_spend`、`model_id`、`end_user`、`key_alias`、`error_code`、`error_message` 等[^debugging]：

```bash
curl -X GET "http://localhost:4000/spend/logs/v2?start_date=2026-01-01%2000:00:00&end_date=2026-01-02%2023:59:59&page=1&page_size=100" \
  -H "Authorization: Bearer $LITELLM_API_KEY"
```

### 5.2 依 `request_id` 查詢單筆

舊版 `/spend/logs` 端點支援以 `?request_id=<id>` 查詢特定請求的日誌[^debugging]。

### 5.3 依標籤過濾的限制

需特別注意：**截至文件撰寫時（2026-12），`/spend/logs/v2` 並未提供專門以 `request_tags` 過濾的查詢參數**。官方文件中尚未列出 tag 過濾參數，且社群仍有一項功能請求（issue #23559）要求於 UI logs 頁面加入以標籤過濾的功能[^tag_filter_issue]。因此若要依標籤過濾，實務上可：

1. 以時間區間分批抓取日誌，再於客戶端依 `request_tags` 自行過濾；
2. 或將日誌同步至外部系統（如 Langfuse、OTEL 後端、自建資料庫）後，利用該系統的標籤過濾能力。

### 5.4 標籤預算（Tag Budget）

LiteLLM 另支援以標籤為單位的預算控管，可對特定標籤值設定支出上限[^tag_management]：

```bash
curl -X POST 'http://0.0.0.0:4000/tag_budget' \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"tag": "AWS_IAM_PROD", "max_budget": 100.0}'
```

---

## 6. 輔助機制：請求關聯 ID（trace_id / session_id）

除標籤外，LiteLLM 提供請求關聯 ID 功能，可將同一請求或同一 session 的所有日誌行串接起來，便於追蹤。於 `config.yaml` 啟用[^debugging]：

```yaml
litellm_settings:
    request_correlation_in_logs: true
```

啟用後，日誌行會帶上 `trace_id` 與 `session_id`。其來源如下：

- **`trace_id`**：優先取自請求 header `x-litellm-trace-id`；若未設定，則回退至 W3C Trace Context 的 `traceparent` header；若皆無，則每個請求自動產生[^debugging]。
- **`session_id`**：優先取自 request body 的 `litellm_session_id`，其次為 header `x-litellm-session-id`；若皆無，則回退至 W3C Baggage 的 `baggage` header 中的 `session.id` 條目。此外還會自動偵測符合 `x-<vendor>-session-id` 形式的 header（例如 `x-claude-code-session-id`）[^debugging]。

輸出範例（JSON 日誌）：

```json
{"message": "...", "level": "INFO", "timestamp": "...", "trace_id": "2a5cbcfa-ccdf-493c-858b-eb8e9b07f32c", "session_id": "user-123-session-1"}
```

需注意 `trace_id` 與 `session_id` 在儲存前會先經過淨化（去除控制字元並限制長度），且此功能目前僅套用於 proxy 請求與非同步 `litellm.acompletion()` SDK 呼叫，同步 `litellm.completion()` 尚未支援[^debugging]。

---

## 7. 其他相關設定

- **自訂 header 作為標籤**：可於 `config.yaml` 設定 `litellm_settings.extra_spend_tag_headers`，將任意 `x-*` header 納入 spend 標籤追蹤[^request_tags]。
- **停用 User-Agent 追蹤**：設定 `litellm_settings.disable_add_user_agent_to_request_tags: true`[^request_tags]。
- **關閉記錄**：單一請求可於 body 傳 `"no-log": true`，或使用 header `x-litellm-disable-callbacks: langfuse` 停用特定回呼[^logging]。

---

## 8. 機制總覽

```mermaid
flowchart TD
    Client[呼叫端] -->|body tags / metadata.tags| Body[Request Body]
    Client -->|x-litellm-tags| Hdr[HTTP Header]
    Client -->|x-litellm-spend-logs-metadata| Hdr
    Config[config.yaml 部署標籤] --> Merge
    KeyTeam[金鑰／團隊預設標籤] --> Merge
    Body --> Merge[合併]
    Hdr --> Merge
    Merge --> Payload[StandardLoggingPayload.request_tags]
    Payload --> SpendLogs[LiteLLM_SpendLogs.request_tags]
    Payload --> Langfuse[Langfuse]
    Payload --> OTEL[OpenTelemetry]
```

優先序（高到低）：**body tags > header tags > 部署／金鑰／團隊標籤**[^request_tags]。

---

## 9. 實務建議

1. **優先使用 `x-litellm-tags` header**：對既有 OpenAI 相容客戶端改動最小，且不需動 body 結構。
2. **需要結構化鍵值時改用 `x-litellm-spend-logs-metadata`**：適合攜帶 project_id、user_id 等可過濾維度。
3. **善用金鑰／團隊層級預設標籤**：可在不修改呼叫端程式碼的前提下，為整批流量自動分類。
4. **注意 tag 過濾的現況限制**：由於 `/spend/logs/v2` 尚未支援以 `request_tags` 直接過濾，若要大量依標籤檢索，建議將日誌匯出至外部可過濾的後端。
5. **搭配關聯 ID**：啟用 `request_correlation_in_logs` 以 `trace_id`／`session_id` 補足標籤之外的細粒度追蹤需求。

---

## 參考文獻

[^stars]: BerriAI. (n.d.). *litellm — Python SDK, Proxy Server (LLM Gateway)* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/BerriAI/litellm

[^request_tags]: BerriAI. (n.d.). *Request Tags for Spend Tracking*. LiteLLM Documentation. Retrieved 2026-12-12, from https://docs.litellm.ai/docs/proxy/request_tags

[^logging]: BerriAI. (n.d.). *Logging & Observability*. LiteLLM Documentation. Retrieved 2026-12-12, from https://docs.litellm.ai/docs/proxy/logging

[^logging_spec]: BerriAI. (n.d.). *Standard Logging Payload Specification*. LiteLLM Documentation. Retrieved 2026-12-12, from https://docs.litellm.ai/docs/proxy/logging_spec

[^debugging]: BerriAI. (n.d.). *Debugging — Request Correlation IDs*. LiteLLM Documentation. Retrieved 2026-12-12, from https://docs.litellm.ai/docs/proxy/debugging

[^otel]: BerriAI. (n.d.). *OpenTelemetry Integration*. LiteLLM Documentation. Retrieved 2026-12-12, from https://docs.litellm.ai/docs/observability/opentelemetry_integration

[^spend_metadata]: BerriAI. (n.d.). *Models & Harness — Codex Integration*. LiteLLM Documentation. Retrieved 2026-12-12, from https://docs.litellm.ai/docs/harness/codex

[^tag_management]: BerriAI. (n.d.). *Tag Management*. LiteLLM Documentation. Retrieved 2026-12-12, from https://docs.litellm.ai/docs/tutorials/tag_management

[^tag_filter_issue]: BerriAI. (n.d.). *Feature request: filter logs by request tags* [Issue #23559]. GitHub. Retrieved 2026-12-12, from https://github.com/BerriAI/litellm/issues/23559

---

## 資料來源批判性反思

- **來源權威性**：本報告主要依據 LiteLLM 官方文件（docs.litellm.ai）與其 GitHub 專案，屬第一手權威來源，可信度高。LiteLLM 為活躍開發之開源專案（約 65.0k stars），文件更新頻繁。
- **時效性**：LiteLLM 迭代速度快（PyPI 上最新版本為 1.113.2，發佈於 2026-12-11），部分行為（如標籤過濾參數、關聯 ID 支援範圍）可能隨版本變動。報告內容以擷取當日（2026-12-12）之文件為準，實作前建議再次核對所在版本的官方文件與 proxy 的 Swagger 頁面（`/docs`）。
- **不確定處**：`x-litellm-spend-logs-metadata` 未列於 `request_tags` 主頁，而是見於 harness／codex 等頁面與社群案例，其完整支援度可能依版本而異；`/spend/logs/v2` 的標籤過濾能力目前仍為社群功能請求（issue #23559），尚未納入官方查詢參數。上述限制已於報告中明確標示，讀者不應將其視為已完全支援的功能。
