# OpenZiti LLM Gateway 安裝與設定指南

## 摘要

OpenZiti LLM Gateway（下稱 `llm-gateway`）是一套以 Go 撰寫、採單一執行檔設計的 OpenAI 相容 API 代理服務，能把用戶端請求依模型名稱前綴導向 OpenAI、Anthropic 或本機自架推論後端（Ollama、vLLM、llama-server、SGLang 等），並可選用 zrok（基於 OpenZiti）提供的零信任覆疊網路，在不通訊埠、不開防火牆的情況下對外提供服務或連線到遠端 GPU 機器[^readme][^gs]。專案採 Apache 2.0 授權，截至查證時約有 111 顆星、11 個 fork[^repo]。本文整理其完整安裝、設定與驗證流程。

## 專案定位與架構

官方 README 強調，多數 LLM 代理只解決 API 轉換，而本專案同時處理「網路連線」問題：如何讓閘道連上位於 NAT 後方的 GPU 主機、在不開埠的情況下暴露給用戶端，並把請求導向正確模型，而無需額外架設 VPN、服務網格或路由資料庫[^readme]。

```mermaid
flowchart LR
    C[用戶端 OpenAI SDK / curl / Open WebUI] -->|POST /v1/chat/completions| G[llm-gateway :8080]
    G -->|gpt-* o1-* o3-*| O[OpenAI API]
    G -->|claude-*| A[Anthropic Messages API]
    G -->|其他模型| L[本機或自架後端<br/>Ollama / vLLM / llama-server]
    G -->|zrok share| Z[zrok / OpenZiti 覆疊網路]
    L -.->|可選 zrok_share_token| Z
```

主要特點包括[^readme][^gs]：

- **OpenAI 相容介面**：提供 `POST /v1/chat/completions`、`GET /v1/models`、`GET /health`、`GET /metrics`。
- **依模型前綴路由**：`gpt-*`、`o1-*`、`o3-*` 送往 OpenAI；`claude-*` 送往 Anthropic（由閘道透明轉換 OpenAI 與 Anthropic 格式）；其餘送往 `local` 後端。
- **串流（SSE）**：所有供應商皆支援。
- **虛擬 API 金鑰**：閘道自行簽發的 Bearer Token，可限制可用模型與路由。
- **語意路由**：三層級聯（關鍵字啟發式 → 向量相似度 → LLM 分類器），當用戶端未指定 `model` 或指定 `auto` 時自動選模型。
- **多端點負載平衡**：加權輪詢、健康檢查與被動容錯。
- **可觀測性**：OpenTelemetry／Prometheus 指標與結構化請求追蹤。
- **零信任網路**：透過 zrok（OpenZiti）或 Agora 提供與連線後端。

## 前置需求

- 至少一個後端：本機推論伺服器（Ollama、vLLM、llama-server 等），或 OpenAI／Anthropic API 金鑰[^gs]。
- 若採用 Go 安裝方式，需 Go 1.25 以上[^gs]。
- 若不使用 zrok 分享，無需安裝 zrok；若使用，主機須先執行過 `zrok enable`，否則啟動時會失敗並顯示 `zrok environment is not enabled; run 'zrok enable' first`[^zrok]。

## 安裝

官方提供三種安裝方式[^gs]：

1. **下載預先編譯的執行檔**：在 Releases 頁面選擇 Linux、macOS 或 Windows 版本。最新版本為 v0.1.8（2026-10-14 發布），提供 linux_amd64、linux_arm64、darwin_amd64、darwin_arm64、windows_amd64 等壓縮檔[^rel]。
2. **使用 Go 安裝**：

   ```bash
   go install github.com/openziti/llm-gateway/cmd/llm-gateway@latest
   ```

3. **從原始碼編譯**：

   ```bash
   git clone https://github.com/openziti/llm-gateway.git
   cd llm-gateway
   go install ./...
   ```

## 設定步驟

### 步驟一：最小設定（僅本機後端）

建立 `config.yaml`，以下範例以 Ollama 為後端（預設埠 11434）[^gs]：

```yaml
listen: ":8080"

providers:
  local:
    base_url: "http://localhost:11434"
```

若使用 vLLM（預設埠 8000），只需把 `base_url` 改為 `http://localhost:8000`[^gs]。

啟動並驗證：

```bash
llm-gateway run config.yaml
curl http://localhost:8080/health      # {"status":"ok"}
curl http://localhost:8080/v1/models
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "llama3", "messages": [{"role": "user", "content": "Hello!"}]}'
```

### 步驟二：加入雲端供應商

API 金鑰以 `${環境變數}` 語法在設定載入時展開[^readme][^gs]：

```yaml
listen: ":8080"

providers:
  open_ai:
    api_key: "${OPENAI_API_KEY}"
  anthropic:
    api_key: "${ANTHROPIC_API_KEY}"
  local:
    base_url: "http://localhost:11434"
```

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
llm-gateway run config.yaml
```

未被設定的供應商不會提供服務；若只需本機模型，可整段略去雲端區塊[^gs]。`base_url` 也可覆寫，以支援 Azure 或其他相容端點[^readme]。

### 步驟三：以虛擬 API 金鑰保護閘道

預設閘道是開放的。產生金鑰並寫入設定[^gs]：

```bash
llm-gateway genkey
# sk-gw-a1b2c3d4e5f6...
```

```yaml
api_keys:
  enabled: true
  keys:
    - name: alice
      key: "sk-gw-a1b2c3d4e5f6..."
      allowed_models: ["claude-*", "gpt-*"]   # 選填，支援 glob
```

用戶端改以 `Authorization: Bearer sk-gw-...` 呼叫；`/health` 與 `/metrics` 仍不需驗證[^gs]。金鑰若需免重啟更新，可改用可重載的 YAML 或 HTTP 金鑰來源（key sources）[^gs][^keys]。

### 步驟四：語意路由（選用）

當請求省略 `model` 或設為 `auto` 時，依序執行「啟發式規則 → 向量相似度 → LLM 分類器 → 預設路由」[^gs][^readme]：

```yaml
routing:
  default_route: general

  heuristics:
    enabled: true
    rules:
      - match:
          keywords: ["code", "debug", "refactor"]
          exclude: ["code fences", "code block"]
        route: coding
      - match:
          has_tools: true
        route: coding

  semantic:
    enabled: true
    provider: local
    model: nomic-embed-text     # 需先執行 ollama pull nomic-embed-text
    threshold: 0.75
    ambiguous_threshold: 0.5

  classifier:
    enabled: true
    provider: local
    model: llama3
    timeout_ms: 5000
    confidence_threshold: 0.7

  routes:
    - name: coding
      model: claude-sonnet-4-20250514
      description: "code generation, debugging, and technical tasks"
      examples:
        - "write a python function to sort a list"
        - "debug this segfault in my C code"
    - name: general
      model: llama3
      description: "general knowledge and conversation"
      examples:
        - "what is the capital of France"
        - "explain how photosynthesis works"
```

規則依序評估，首個符合者勝出[^gs]。每一層僅在前一層未產生足夠信心結果時才執行[^gs]。

### 步驟五：多端點負載平衡（選用）

以 `endpoints` 清單取代 `base_url`，可設定權重與健康檢查[^gs]：

```yaml
providers:
  local:
    endpoints:
      - name: local-gpu
        base_url: "http://localhost:11434"
      - name: remote-gpu
        base_url: "http://10.0.0.2:11434"
        weight: 2
    health_check:
      interval_seconds: 30
      timeout_seconds: 5
```

端點失效時流量會自動轉移到其餘健康端點[^gs]。

### 步驟六：透過 zrok 分享（選用）

主機須先完成 `zrok enable`[^zrok]。在設定中開啟分享[^zrok]：

```yaml
zrok:
  share:
    enabled: true
    mode: private        # private 或 public
```

或以命令列覆寫：

```bash
llm-gateway run config.yaml --zrok --zrok-mode private
```

重點行為[^zrok]：

- **臨時分享**：啟動時建立、關閉時刪除，Token 每次重啟都會變動，並會輸出於啟動日誌。
- **持久分享**：先用 `zrok reserve` 於外部建立，再把 Token 填入 `zrok.share.token`；持久分享一律為 private，且 Token 不會寫入生命週期日誌。
- **私有模式**（預設）：用戶端也需有 zrok 環境；**公開模式**：任何持有 Token 者皆可存取。
- **反向連線後端**：任何供應商或端點都可改用 `zrok_share_token` 連線，無需直接網路可達性。
- 若同時啟用覆疊分享，可省略 `listen` 以避免開出本機明文埠[^readme]。

### 步驟七：指標與追蹤（選用）

```yaml
metrics:
  enabled: true

tracing:
  enabled: true
  max_content_length: 200
```

開啟後可由 Prometheus 抓取 `GET /metrics`[^gs]。請求追蹤會記錄訊息角色與截斷內容，官方建議僅在除錯時開啟[^gs]。

## 完整設定範例

```yaml
listen: ":8080"

providers:
  open_ai:
    api_key: "${OPENAI_API_KEY}"
  anthropic:
    api_key: "${ANTHROPIC_API_KEY}"
  local:
    endpoints:
      - name: local
        base_url: "http://localhost:11434"
      - name: remote
        zrok_share_token: "gpu-box-token"
        weight: 2
    health_check:
      interval_seconds: 30
      timeout_seconds: 5

api_keys:
  enabled: true
  keys:
    - name: alice
      key: "${ALICE_GATEWAY_KEY}"

routing:
  default_route: general
  heuristics:
    enabled: true
    rules:
      - match:
          keywords: ["code", "debug", "refactor"]
        route: coding
  semantic:
    enabled: true
    provider: local
    model: nomic-embed-text
    threshold: 0.75
    ambiguous_threshold: 0.5
  classifier:
    enabled: true
    provider: local
    model: llama3
    timeout_ms: 5000
    confidence_threshold: 0.7
  routes:
    - name: coding
      model: claude-sonnet-4-20250514
      description: "code generation, debugging, and technical tasks"
      examples: ["write a python function to sort a list"]
    - name: general
      model: llama3
      description: "general knowledge and conversation"
      examples: ["what is the capital of France"]

metrics:
  enabled: true

tracing:
  enabled: true
  max_content_length: 200
```

## Docker 部署現況

查證時，專案原始碼樹中未包含官方 Dockerfile 或 docker-compose.yml，Docker Hub 的 openziti 組織下亦未見 `openziti/llm-gateway` 映像[^repo]。由於它是不具執行期相依性的單一 Go 執行檔，可自行以多階段建置封裝：

```dockerfile
FROM golang:1.25-alpine AS builder
WORKDIR /app
COPY . .
RUN go build -o llm-gateway ./cmd/llm-gateway

FROM alpine:latest
COPY --from=builder /app/llm-gateway /usr/local/bin/
COPY config.yaml /etc/llm-gateway/config.yaml
EXPOSE 8080
ENTRYPOINT ["llm-gateway", "run", "/etc/llm-gateway/config.yaml"]
```

## 原始碼批判與時效說明

- 本報告所有操作細節均取自專案官方 README 與 `docs/current/` 目錄下的文件，屬專案一手來源，權威性高；但這些文件指向會持續變動的 `main` 分支，因此依 APA 第 7 版規範以擷取日期標註[^readme][^gs]。
- 專案仍處於 0.x 系列（v0.1.8），版本號顯示 API 與設定欄位仍可能變動，部署前應以當時的 Releases 版本與文件為準[^rel]。
- 專案星數約 111，屬新興且相對小眾的專案；社群規模有限，遇到問題時可仰賴的文件與第三方範例不多，但因其解決的問題（零信任網路搭配 LLM 閘道）較為特殊，仍具評估價值[^repo]。
- 曾參考的第三方頁面（如產品導覽站點）存在資訊不一致或未經官方驗證的內容，本報告未予採信；Docker 映像存在與否已直接確認官方儲存庫與 Docker Hub 現況[^repo]。

## 參考文獻

[^readme]: OpenZiti. (n.d.). *llm-gateway* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/llm-gateway
[^repo]: OpenZiti. (n.d.). *openziti/llm-gateway repository* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/llm-gateway
[^gs]: OpenZiti. (n.d.). *Getting started*. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/llm-gateway/blob/main/docs/current/getting-started.md
[^zrok]: OpenZiti. (n.d.). *zrok*. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/llm-gateway/blob/main/docs/current/zrok.md
[^keys]: OpenZiti. (n.d.). *Key sources*. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/llm-gateway/blob/main/docs/current/key-sources.md
[^rel]: OpenZiti. (2026-10-14). *Release v0.1.8*. GitHub. https://github.com/openziti/llm-gateway/releases/tag/v0.1.8
