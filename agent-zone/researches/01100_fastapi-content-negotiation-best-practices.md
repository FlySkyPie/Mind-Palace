# FastAPI 內容協商（Content Negotiation）最佳實踐研究

- **日期**：2026-12-25
- **主題**：在 FastAPI 中實作 HTTP 內容協商（以 `Accept`、`Accept-Language` 為核心）的實務模式、標準依據、套件選擇與注意事項

## 摘要

FastAPI 與其底層 Starlette **沒有內建以 `Accept` 標頭為基礎的內容協商機制**；`response_class` 是在路由定義時靜態指定的，不會依每次請求的 `Accept` 動態改變[^fastapi-custom]。因此，實務上的最佳做法是把「表示格式（representation）的選擇」放在端點或依賴（dependency）層，使用符合 RFC 9110 的解析邏輯選出媒體類型，直接回傳對應的 `Response` 子類，並在回應加上 `Vary: Accept`。若 API 只提供 JSON，則不需要實作內容協商，維持單一 JSON 表示反而更簡單、更不容易出錯。

本報告整理：

1. HTTP 標準對內容協商的要求（RFC 9110、RFC 4647）。
2. FastAPI 的現況與可用機制。
3. 跨框架通用的最佳實踐，以及對應的 FastAPI 實作模式與程式碼。
4. FastAPI／Starlette 特有陷阱（`response_class`、`Response` 直回、OpenAPI、Swagger UI、串流）。
5. 現有 Python 套件比較與採用建議。
6. 決策流程、檢查清單與結論。

---

## 1. 什麼是內容協商

HTTP 內容協商（content negotiation）是指：伺服器依據請求中的偏好標頭，為同一個資源（URI）選擇最合適的表示形式（representation）。RFC 9110 將「由伺服器端主動選擇」稱為 **proactive negotiation**，主要使用的請求標頭包括 `Accept`、`Accept-Language`、`Accept-Encoding` 與已淘汰的 `Accept-Charset`[^rfc9110]。RFC 9110 也坦言主動協商有缺點：伺服器不一定完全了解用戶端能力、可能帶來隱私風險、實作較複雜，且會降低共享快取的重用率（需靠 `Vary` 緩解）[^rfc9110]。

```mermaid
flowchart LR
    C[Client] -- "GET /items<br/>Accept: application/json;q=0.9, text/html;q=0.8" --> S[Server]
    S --> N[解析 Accept 與 q 值]
    N --> R[選擇表示]
    R --> P[200 application/json<br/>Vary: Accept]
    P --> C
```

### 1.1 關鍵標準規則

| 主題 | RFC 9110 規則 | 實務含義 |
| :--- | :--- | :--- |
| `Accept` | 語法為媒體範圍（media-range）加上可選的 `q` 權重；`*/*` 與 `type/*` 可作為萬用字元[^rfc9110] | 必須正確處理萬用字元，不能只用字串包含判斷 |
| 優先序 | **更具體的媒體範圍優先於較不具體者，即使後者 q 值較高**；優先序為 `text/plain;format=flowed` > `text/plain` > `text/*` > `*/*`[^rfc9110] | 解析器需先比對具體度，再比 q 值 |
| q 值 | 範圍 0 到 1，預設為 1，`q=0` 表示「不可接受」，最多三位小數[^rfc9110] | `q=0` 要視為拒絕，不可當成最低偏好 |
| 未列出的類型 | 若標頭中沒有 `*` 萬用字元，未明確列出的值視為不可接受[^rfc9110] | 嚴格模式下可能回 406 |
| `Accept-Language` | 使用 RFC 4647 的語言範圍；順序在 q 值相同時不是可靠依據[^rfc9110] | 建議使用 RFC 4647 的 Lookup 逐步截斷比對[^rfc4647] |
| `Vary` | 列出影響回應內容的請求標頭欄位[^rfc9110] | 內容協商回應**必須**設定 `Vary: Accept`（語言協商再加 `Accept-Language`） |
| 406 Not Acceptable | 資源存在，但沒有用戶端可接受的表示，且伺服器不願提供預設表示[^rfc9110] | 嚴格協商失敗時使用；回應應列出可用表示 |
| 415 Unsupported Media Type | 伺服器拒絕處理請求，因為**請求主體**的格式不支援（`Content-Type` 等）[^rfc9110] | 與 406 不同，415 是針對請求主體，不是回應格式 |
| 404 Not Found | 資源不存在 | 與 406 的差別在於「資源是否存在」 |

補充：RFC 9110 允許伺服器在無法滿足用戶端偏好時，回傳不吻合偏好的預設表示，而不是一定要回 406；原文指出用戶端不能仰賴主動協商偏好一定被遵守[^rfc9110]。因此「回預設格式」與「嚴格回 406」都是標準允許的，但需要在 API 契約中明確說明。

### 1.2 `q` 值範例

`Accept: text/plain; q=0.5, text/html, text/x-dvi; q=0.8, text/x-c` 表示 `text/html` 與 `text/x-c` 同等偏好；若無法提供，依序嘗試 `text/x-dvi`、`text/plain`[^rfc9110]。

`Accept: application/json, application/xml;q=0.9, */*;q=0.8` 則表示偏好 JSON，其次 XML，最後才接受其他類型（但在 `*/*` 之下）。

### 1.3 `Accept-Language` 與 RFC 4647

RFC 4647 定義語言標籤比對方式，其中 **Lookup** 會從語言範圍尾端逐步截斷，直到找到符合的標籤為止，適合「只需要回傳單一最佳語言」的內容協商情境；**Filtering**（Basic 或 Extended）則適合回傳多個符合項目[^rfc4647]。例如用戶端送 `Accept-Language: zh-Hant-TW`，伺服器只支援 `zh-TW` 與 `en` 時，Lookup 會依序嘗試 `zh-Hant-TW`、`zh-Hant`、`zh`，最後退回預設語言。

---

## 2. FastAPI 的現況

### 2.1 沒有內建 `Accept` 協商

FastAPI 與 Starlette 不會根據 `Accept` 自動切換回應類別、序列化格式或表示。`response_class` 參數是靜態的，在路徑操作（path operation）定義時就固定，無法依每次請求的 `Accept` 動態決定[^fastapi-custom]。FastAPI 唯一「自動」處理的相關行為，是預設以 `JSONResponse` 回傳 JSON；其餘皆需自行實作。FastAPI 官方文件與 README 都未描述以 `Accept` 為基礎的內容協商功能[^fastapi-custom][^fastapi-repo]。

Starlette 的 `Response` 與各回應類別（`JSONResponse`、`HTMLResponse`、`PlainTextResponse`、`StreamingResponse`、`FileResponse` 等）提供的是序列化與標頭設定的基礎設施；`Response` 的 `media_type` 是類別屬性，`init_headers()` 會自動加上 `Content-Length` 與 `Content-Type`（對 `text/*` 加上 charset），但它們本身不做協商[^starlette-resp]。

### 2.2 可用的官方機制

| 機制 | 作用 | 是否適合動態內容協商 |
| :--- | :--- | :--- |
| `response_class=...` | 指定端點預設回應類別；同時影響 `Content-Type` 與 OpenAPI 文件[^fastapi-custom] | 不適合獨自承擔，因它是靜態的 |
| `default_response_class=...` | 在 `FastAPI()` 或 `APIRouter` 層級設定預設回應類別[^fastapi-custom] | 不適合，僅作為全域預設 |
| 直接回傳 `Response` 或其子類 | 完全控制狀態碼、標頭、內容與序列化[^fastapi-custom] | **適合**，這是動態協商的主要手段 |
| 注入 `response: Response` 參數 | 可在回傳 dict 等資料時設定標頭，例如 `response.headers["Vary"] = "Accept"`[^fastapi-headers] | 適合搭配 dict 回傳 |
| `responses={200: {"content": {...}}}` | 在 OpenAPI 文件描述多種媒體類型[^fastapi-additional] | 必備，用於文件化 |
| `StreamingResponse` | 串流二進位或字串資料；FastAPI 不會嘗試轉成 JSON[^fastapi-stream] | 需在串流開始前就決定格式 |
| `response_model` / 回傳型別註解 | 讓 Pydantic 直接序列化；官方指出追求效能時，回應模型通常比自訂 orjson 回應更好，因為 Pydantic 底層同樣使用 Rust 機制[^fastapi-custom] | 適合 JSON 表示；但直接回傳 `Response` 時不會套用 |

> **重要陷阱**：若在端點宣告 `response_class` 又直接回傳 `Response` 物件，`response_class` **只會被用於 OpenAPI 文件**，實際送往用戶端的是你回傳的 `Response`[^fastapi-custom]。同理，當你直接回傳 `Response` 時，透過注入的 `response: Response` 所設定的標頭不會自動合併到回傳的 `Response`，必須把標頭直接設在回傳物件上。

### 2.3 官方文件對效能與回應類別的立場

FastAPI 官方文件指出，若追求最大效能，應使用回應模型（return type / `response_model`），並且不要在裝飾器宣告 `response_class`；文件也說明若只是想用 `orjson` 而自訂 `Response` 子類，回應模型通常已能提供同級效能，因為 Pydantic 底層使用與 orjson 相同的 Rust 機制[^fastapi-custom]。實務建議是：JSON 路徑優先使用回應模型，非 JSON 表示才直接回傳對應的 `Response`。

---

## 3. 最佳實踐（框架通用）

### 3.1 先判斷是否需要內容協商

若 API 契約只提供 JSON（絕大多數後端 API），**不要實作內容協商**。固定回傳 `application/json`，忽略 `Accept`（或在收到明顯不相容的 `Accept` 時仍回 JSON）可避免：

- 額外的解析與測試成本。
- 快取分裂與 `Vary` 帶來的 CDN 效率下降。
- 406 與用戶端相容性問題。

只有在以下情境才值得實作：

- 同一資源需要同時提供 JSON、HTML、CSV、XML、PDF 等表示。
- 需要以 `Accept-Language` 提供多語系內容。
- 需要以媒體類型進行 API 版本控制（vendor media type）。

### 3.2 以 `Accept` 為主要協商機制

使用 `Accept` 標頭是標準且最符合 REST 的做法[^restfulapi-cn]。URL 路徑或副檔名（例如 `/items.json`、`/items.csv`）較簡單、對快取友善，但讓 URI 同時識別「資源」與「表示」，較不純粹；若採用，應在文件中清楚說明。微軟 Azure API 設計指南也建議使用標準 HTTP 標頭進行協商[^ms-api]。

### 3.3 定義封閉且明確的支援清單

在程式碼中建立明確的支援清單（allowlist），不要從使用者輸入動態組合媒體類型。例如：

- 支援：`application/json`、`text/html`、`text/csv`。
- 預設：`application/json`。

這能避免標頭注入、內容類型混淆與不可預期的序列化行為。

### 3.4 正確解析 `Accept`

不要用 `if "application/json" in accept` 或 `accept.startswith(...)` 這種字串判斷，因為它會忽略：

- `q` 值與 `q=0`。
- 萬用字元 `*/*`、`text/*`。
- 具體度優先於 q 值的規則。
- 參數（如 `charset`）與空白差異。
- 未列出類型在無萬用字元時視為不可接受。

若只需要支援一兩種格式且可接受簡單邏輯，至少要用正規化後的媒體類型比對；若需要完整 RFC 合規，應使用經過測試的解析器或套件。RFC 9110 的規則本身不複雜，但邊界案例多，自製解析器應有完整單元測試覆蓋（包含 `q=0`、多個萬用字元、格式錯誤標頭）[^rfc9110]。

### 3.5 設定 `Vary`

只要回應會因請求標頭而異，就必須設定 `Vary`，否則 CDN 或瀏覽器快取可能把 JSON 回應送給要求 HTML 的用戶端[^rfc9110]。常見組合：

- 媒體類型協商：`Vary: Accept`
- 語言協商：`Vary: Accept, Accept-Language`
- 若使用壓縮中介層，確認其對 `Accept-Encoding` 正確設定 `Vary`

注意 `Vary` 會增加快取鍵的多樣性，可能降低快取命中率；對高流量 API，可考慮以不同 URL 提供不同格式來避免快取分裂。

### 3.6 406 的嚴格與寬鬆策略

| 策略 | 行為 | 適用情境 |
| :--- | :--- | :--- |
| 寬鬆（fallback） | 無法滿足 `Accept` 時回傳預設表示（通常 JSON） | 公開 API、以相容性優先；RFC 允許[^rfc9110] |
| 嚴格（strict） | 無法滿足時回傳 `406 Not Acceptable`，並在回應主體列出可用媒體類型 | 契約明確、需要避免用戶端誤解格式時 |

若採嚴格策略，回應主體建議包含可用的表示清單與（可選的）替代 URI，讓用戶端能重新請求；RFC 9110 建議 406 回應應提供可用表示的特徵與對應資源識別碼[^rfc9110]。錯誤回應本身也應遵守協商結果（例如用戶端要求 JSON 時，406 主體為 JSON）。

### 3.7 正確區分 406、415、404

- **404**：URI 所指的資源不存在。
- **406**：資源存在，但沒有符合 `Accept` 的表示，且伺服器不願提供預設。
- **415**：請求主體（request body）的 `Content-Type`（或 `Content-Encoding`）不受支援。若是媒體類型問題，伺服器可在回應中加入 `Accept` 標頭列出可接受的請求媒體類型[^rfc9110]。

把 415 用在「回應格式不支援」是常見錯誤；反之把 406 用在請求主體格式錯誤也不正確。

### 3.8 語言協商

- 以 `Accept-Language` 為主，使用 RFC 4647 的 **Lookup** 逐步截斷（`zh-Hant-TW` → `zh-Hant` → `zh`）尋找最接近的支援語言，最後退回伺服器預設語言[^rfc4647]。
- 在回應設定 `Content-Language` 告知實際語言。
- 設定 `Vary: Accept-Language`（與 `Accept` 合併為 `Vary: Accept, Accept-Language`）。
- 注意隱私：RFC 9110 指出主動送出完整語言偏好可能造成指紋識別風險，未提供使用者控制權的用戶端不應送出 `Accept-Language`[^rfc9110]。
- 若語言選擇是業務邏輯的一部分（例如依市場決定內容），可考慮以 URL 前綴或查詢參數明確指定，而不是只靠標頭，以便快取與分享連結。

### 3.9 API 版本控制不應輕易綁定 `Accept`

以 vendor media type（例如 `Accept: application/vnd.example.v2+json`）做版本控制是標準容許的做法，但對 FastAPI 而言成本較高：

- FastAPI 沒有內建依 `Accept` 路由的功能；討論區的作法是自訂中介層解析 `Accept` 注入版本，再自訂 `APIRoute.matches()` 與 `APIRouter` 進行比對[^fastapi-8828]。
- 同一路徑與方法的多個路由在 OpenAPI 文件中會互相覆蓋或需要額外合併處理；討論參與者也指出 OpenAPI 對以標頭區分版本的支援仍有未解問題，Swagger UI 的相容性也未經完整驗證[^fastapi-8828]。
- Swagger UI 預設會送 `Accept: application/json`，可能覆蓋使用者輸入[^fastapi-8556]。

因此，除非有明確的相容性需求（例如無法更改 URL 的既有用戶端），**優先使用 URL 路徑版本控制（`/v1/...`、`/v2/...`）**；若必須使用媒體類型版本控制，應預期需要自訂路由層並自行處理 OpenAPI 文件。

### 3.10 串流回應的限制

`StreamingResponse` 的 `Content-Type` 必須在串流開始前決定；一旦開始傳送標頭，就無法再協商。FastAPI 對 `yield` 的處理近年有變化：現在以 `AsyncIterable[Model]` 搭配 `yield` 會產生 JSON Lines（`application/jsonl`）串流，且官方文件提醒非同步生成器至少需要一個 `await` 點才能正確取消[^fastapi-jsonl]。若同一端點需要支援串流與非串流格式，應在串流前先完成協商，或拆分為不同端點。

此外，串流情境下 `Accept` 可能被忽略或行為與非串流不同，FastAPI 討論區已有相關回報[^fastapi-15046]；實作時應以測試確認實際 `Content-Type` 與串流格式。

---

## 4. FastAPI 實作模式

### 4.1 模式 A：端點內直接判斷（最簡單）

適合只支援少數固定格式的端點。重點是**直接回傳對應的 `Response`**，並在每個回應設定 `Vary`。

```python
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse, JSONResponse, Response

app = FastAPI()

@app.get("/items")
async def get_items(request: Request):
    accept = request.headers.get("accept", "*/*")

    if "text/html" in accept:
        return HTMLResponse(
            "<h1>Items</h1>",
            headers={"Vary": "Accept"},
        )
    if "text/csv" in accept:
        return Response(
            "id,name\n1,apple\n",
            media_type="text/csv",
            headers={"Vary": "Accept"},
        )
    return JSONResponse(
        {"items": [{"id": 1, "name": "apple"}]},
        headers={"Vary": "Accept"},
    )
```

這個範例僅適合「格式很少、不需要處理 q 值與萬用字元」的情況；正式環境建議改用模式 B 的解析輔助函式。

### 4.2 模式 B：協商依賴 + 表示登錄表（推薦）

把協商邏輯抽成依賴或純函式，端點只負責依選出的媒體類型產生回應。以下範例以 `content-negotiation` 套件的 `decide_content_type` 作為 RFC 導向的解析器；實際使用前應確認套件 API 與版本[^pypi-cn]。

```python
from content_negotiation import (
    NoAgreeableContentTypeError,
    decide_content_type,
)
from fastapi import Depends, FastAPI, Request, Response
from fastapi.responses import HTMLResponse, JSONResponse

SUPPORTED_MEDIA_TYPES = [
    "application/json",
    "text/html",
    "text/csv",
]
DEFAULT_MEDIA_TYPE = "application/json"

app = FastAPI()


def negotiate_media_type(request: Request) -> str | None:
    accept = request.headers.get("accept")
    if not accept:
        return DEFAULT_MEDIA_TYPE
    try:
        return decide_content_type([accept], SUPPORTED_MEDIA_TYPES)
    except NoAgreeableContentTypeError:
        return None


def render_items(media_type: str) -> Response:
    headers = {"Vary": "Accept"}
    if media_type == "text/html":
        return HTMLResponse("<h1>Items</h1>", headers=headers)
    if media_type == "text/csv":
        return Response(
            "id,name\n1,apple\n",
            media_type="text/csv",
            headers=headers,
        )
    return JSONResponse(
        {"items": [{"id": 1, "name": "apple"}]},
        headers=headers,
    )


@app.get(
    "/items",
    responses={
        200: {
            "content": {
                "application/json": {},
                "text/html": {},
                "text/csv": {},
            },
            "description": "依 Accept 標頭回傳 JSON、HTML 或 CSV",
        },
        406: {
            "description": "無法提供用戶端可接受的表示",
        },
    },
)
async def get_items(media_type: str | None = Depends(negotiate_media_type)):
    if media_type is None:
        return JSONResponse(
            status_code=406,
            content={
                "detail": "Not Acceptable",
                "available": SUPPORTED_MEDIA_TYPES,
            },
            headers={"Vary": "Accept"},
        )
    return render_items(media_type)
```

設計要點：

- `responses` 只用於文件化多媒體類型，不會自動執行協商[^fastapi-additional]。
- `Vary` 直接放在回傳的 `Response` 上，避免依賴注入的 `response` 標頭在直接回傳 `Response` 時遺失。
- 406 回應也遵守協商後的可用清單，讓用戶端可重試。
- 若 JSON 回應很大且追求效能，可把 JSON 分支改為回傳 Pydantic 模型並在端點宣告 `response_model`，但這會與「直接回傳 `Response`」的模式混用；需權衡一致性與序列化效能[^fastapi-custom]。

### 4.3 模式 C：渲染器登錄表（多格式擴充）

當格式變多時，可將「媒體類型 → 渲染函式」集中管理：

```python
from typing import Any, Callable
from fastapi import FastAPI, Request, Response
from fastapi.responses import JSONResponse

Renderer = Callable[[Any], Response]

def render_json(data: Any) -> Response:
    return JSONResponse(data, headers={"Vary": "Accept"})

RENDERERS: dict[str, Renderer] = {
    "application/json": render_json,
}

@app.get("/resource")
async def get_resource(request: Request):
    # 1. 以 RFC 導向解析器選出 media_type
    # 2. 再呼叫 RENDERERS[media_type](data)
    ...
```

這種模式與 FastAPI 社群的 renderer 範例概念相近[^erny]；重點是把「協商（選格式）」與「渲染（產生位元組）」分離，方便測試與擴充。

### 4.4 模式 D：自訂 `APIRoute` / 中介層進行 `Accept` 路由

若必須依 `Accept`（例如 vendor media type 版本）把請求分派到**不同的處理函式**，FastAPI 官方沒有直接支援，需自訂：

1. ASGI 中介層解析 `Accept`，把版本或格式寫入 scope/request state。
2. 自訂 `APIRoute.matches()` 比對 scope 中的版本與路由宣告的版本。
3. 自訂 `APIRouter` 提供裝飾器標記版本[^fastapi-8828]。

缺點包括 OpenAPI 文件重疊、Swagger UI 行為、測試複雜度與快取考量。除非必要，不建議作為預設方案。

### 4.5 模式 E：語言協商依賴（示意）

以下為 RFC 4647 Lookup 的簡化示意，正式環境建議使用經過測試的 RFC 4647 實作或補齊完整測試：

```python
from fastapi import Depends, Request

SUPPORTED_LANGUAGES = ("zh-TW", "en")
DEFAULT_LANGUAGE = "zh-TW"


def negotiate_language(request: Request) -> str:
    header = request.headers.get("accept-language")
    if not header:
        return DEFAULT_LANGUAGE

    supported = {tag.lower(): tag for tag in SUPPORTED_LANGUAGES}
    candidates: list[tuple[float, str]] = []

    for part in header.split(","):
        segments = [segment.strip() for segment in part.split(";")]
        tag = segments[0].lower()
        quality = 1.0
        for segment in segments[1:]:
            if segment.startswith("q="):
                try:
                    quality = float(segment[2:])
                except ValueError:
                    quality = 0.0
        if tag and quality > 0:
            candidates.append((quality, tag))

    for _, tag in sorted(candidates, key=lambda item: item[0], reverse=True):
        current = tag
        while current:
            if current in supported:
                return supported[current]
            if "-" not in current:
                break
            current = current.rsplit("-", 1)[0]

    return DEFAULT_LANGUAGE
```

回應時應設定：

```python
return JSONResponse(
    payload,
    headers={
        "Vary": "Accept, Accept-Language",
        "Content-Language": language,
    },
)
```

---

## 5. FastAPI／Starlette 特有陷阱

1. **`response_class` 靜態不變**：它不會依 `Accept` 動態切換；若同時直接回傳 `Response`，`response_class` 只影響 OpenAPI 文件[^fastapi-custom]。
2. **直接回傳 `Response` 會跳過自動轉換與 `response_model`**：資料不會經過 Pydantic 驗證／過濾，OpenAPI 也不會自動描述 `Content-Type`，需自行用 `responses` 補文件[^fastapi-custom]。
3. **注入的 `response` 標頭只在回傳一般資料時生效**：若直接回傳 `Response`，需把 `Vary` 等標頭放在該 `Response` 物件上[^fastapi-headers]。
4. **Swagger UI 固定送 `Accept: application/json`**：會讓互動式文件難以測試其他表示；測試內容協商應使用 `curl`、`httpie` 等工具，或調整 OpenAPI 文件與文件 UI 設定[^fastapi-8556]。
5. **JSON Lines 串流**：以 `AsyncIterable[Model]` 搭配 `yield` 會串流 `application/jsonl`，與一般 JSON 回應不同；串流前必須決定格式，且非同步生成器需要 `await` 點才能正確取消[^fastapi-jsonl]。
6. **壓縮與 `Vary`**：若使用中介層處理 `Accept-Encoding`，請確認回應有正確的 `Vary`，避免快取把壓縮或未壓縮內容錯配。
7. **安全性**：媒體類型應來自固定 allowlist，不要直接回傳使用者提供的媒體類型；可搭配 `X-Content-Type-Options: nosniff` 減少內容類型嗅探風險。

---

## 6. 現有 Python 套件比較

內容協商屬於相對小眾的需求，現有套件多為低星數或已停止維護者；依本專案的研究規則，小眾領域仍可列入報告，但需明確標示維護狀態與風險[^skill-note]。

| 套件 | 授權／維護狀態 | GitHub 星數 | 支援 | FastAPI／Starlette 整合 | 評估 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `httpcneg` | MIT；2026 年新套件，持續開發中 | 約 0 | `Accept`、`Accept-Language`、`Accept-Encoding`、`Accept-Charset`；零依賴、純 Python、附 CLI | 需自行在端點或依賴中呼叫 | RFC 9110 導向、型別標註完整，但非常新、採用前應自行測試[^pypi-httpcneg] |
| `content-negotiation` | Apache-2.0；持續維護（2026 年仍有釋出） | 約 2 | `Accept`、`Accept-Language` | 需自行呼叫 | 由挪威政府機構維護，API 簡單，適合基本媒體類型與語言協商；社群極小[^pypi-cn] |
| `accept-types` | MIT；自 2019 年後未更新 | 不明（原專案位於 Bitbucket） | `Accept`、`Accept-Language` | 需自行呼叫 | 有 C 擴充、速度較快，但長期未維護且需編譯車輪檔[^pypi-accepttypes] |
| `mimerender` | 不活躍、未封存（無近期版本） | 約 172 | `Accept`（以 `mimeparse` 為基礎） | 無原生 FastAPI／Starlette 支援 | 星數最高但已不活躍，不建議新專案使用[^mimerender] |
| `negotiator` | CC0；2012 年後未維護 | 約 9 | `Accept`、`Accept-Language` | 無框架整合 | 僅適合遺留專案[^negotiator] |
| `WebOb` | MIT；持續維護 | 約 443 | 完整的 `Accept*` 解析（WSGI） | 不直接用於 ASGI/FastAPI | 若已使用 WSGI 生態可參考其解析邏輯[^webob] |

### 6.1 套件選擇建議

- **最簡單情境（僅 1–2 種格式、無 q 值需求）**：不需要套件，使用明確的 allowlist 與簡單比對即可；但仍要設定 `Vary`。
- **需要 RFC 合規的媒體類型協商**：可評估 `httpcneg` 或 `content-negotiation`，但兩者社群都很小，採用前應：
  - 針對 `q=0`、`*/*`、具體度優先、格式錯誤標頭撰寫測試。
  - 檢查套件是否仍維護、是否支援你使用的 Python 版本。
- **需要同時做媒體類型與語言協商**：可分開處理，`Accept` 交給媒體類型解析器，`Accept-Language` 用 RFC 4647 Lookup 邏輯；不必勉強使用單一老舊套件。
- **不建議**引入已停止維護的 `mimerender`、`negotiator` 或 `httpheader` 到新專案。

---

## 7. 決策流程

```mermaid
flowchart TD
    A[API 是否需要多種表示或語言?] -->|否| B[固定回傳 JSON<br/>不實作內容協商]
    A -->|是| C[定義支援的媒體類型與預設值]
    C --> D[選擇協商策略:<br/>寬鬆 fallback 或嚴格 406]
    D --> E[在端點或依賴層解析 Accept]
    E --> F{是否找到可接受表示?}
    F -->|是| G[回傳對應 Response<br/>設定 Content-Type 與 Vary]
    F -->|否| H{嚴格模式?}
    H -->|是| I[回傳 406<br/>列出可用表示<br/>Vary: Accept]
    H -->|否| J[回傳預設表示<br/>Vary: Accept]
    G --> K[以 OpenAPI responses 文件化<br/>撰寫協商矩陣測試]
    I --> K
    J --> K
```

---

## 8. 實作檢查清單

- [ ] 是否真的需要內容協商？若 API 只回 JSON，是否保持單一格式？
- [ ] 是否有明確的支援媒體類型 allowlist 與預設媒體類型？
- [ ] 是否正確處理 `Accept` 的 q 值、具體度優先、萬用字元與 `q=0`？
- [ ] 回應是否設定 `Vary: Accept`（語言協商加 `Accept-Language`）？
- [ ] 寬鬆 fallback 與嚴格 406 的策略是否已選定並文件化？
- [ ] 406、415、404 的使用是否正確區分？
- [ ] 是否在 OpenAPI 的 `responses` 中描述所有可能的媒體類型？
- [ ] 直接回傳 `Response` 時，標頭（含 `Vary`）是否設定在回傳物件上？
- [ ] 語言協商是否使用 RFC 4647 Lookup 並設定 `Content-Language`？
- [ ] 串流端點是否在串流開始前完成格式協商？
- [ ] 是否有涵蓋各種 `Accept` 標頭的測試矩陣（含格式錯誤標頭）？
- [ ] 是否知道 Swagger UI 會固定送 `Accept: application/json`，並以其他工具測試？
- [ ] 是否避免將 API 版本控制綁定 `Accept`，除非有明確必要？

---

## 9. 結論

1. **FastAPI 沒有內建內容協商**；`response_class` 是靜態設定，動態協商需在端點或依賴層自行實作，方法是解析 `Accept` 後直接回傳對應的 `Response` 子類[^fastapi-custom]。
2. **最佳實踐的核心是「正確解析 + 明確 allowlist + 直接回傳 Response + `Vary` + OpenAPI 文件化」**；若只有 JSON，則不需要內容協商。
3. **標準依據是 RFC 9110**：必須處理 q 值、具體度優先、萬用字元與 `q=0`，並正確區分 406 與 415[^rfc9110]；語言協商依 RFC 4647 的 Lookup 邏輯[^rfc4647]。
4. **FastAPI 特有陷阱**包括 `response_class` 與直接回傳 `Response` 的互動、注入 `response` 標頭不適用於直接回傳的 `Response`、Swagger UI 固定送 `Accept: application/json`，以及 JSON Lines 串流格式[^fastapi-custom][^fastapi-headers][^fastapi-8556][^fastapi-jsonl]。
5. **套件選擇要保守**：內容協商套件多為低星數或停止維護；若需求簡單可自寫小型且經測試的輔助函式，若需 RFC 合規可評估 `httpcneg` 或 `content-negotiation`，但應自行補測試與風險評估[^pypi-httpcneg][^pypi-cn]。
6. **API 版本控制優先使用 URL 路徑**；以 `Accept` 的 vendor media type 做版本控制雖然標準容許，但在 FastAPI 需要自訂路由層，且 OpenAPI 與 Swagger UI 支援不完整[^fastapi-8828]。

---

## 研究限制與批判性反思

- 本報告主要依據 RFC 9110、RFC 4647 與 FastAPI／Starlette 官方文件；RFC 屬穩定標準，可信度高。
- FastAPI 官方文件頁面未標示更新日期，因此以擷取日期標註；文件內容可能隨版本變動（截至擷取日觀察到 FastAPI 版本約為 0.168.5，GitHub 星數約 10.57 萬）[^fastapi-repo]。
- 所列內容協商套件多為低星數或個人維護專案；`content-negotiation` 與 `httpcneg` 雖在 2026 年仍有更新，但社群規模小，長期維護性與邊界案例覆蓋率需自行驗證。本報告不將其視為「官方推薦」，而是列為可評估選項。
- 部分 GitHub 討論（如 #8828）為社群提案，並非 FastAPI 官方保證的功能；引用時已標明其自訂實作性質。
- 套件 API 範例依公開文件與套件說明整理，實際整合前應以當時版本的文件與測試為準。

---

[^rfc9110]: Fielding, R., Nottingham, M., & Reschke, J. (Eds.). (2022-06). *HTTP semantics* (RFC 9110). RFC Editor. https://doi.org/10.17487/RFC9110

[^rfc4647]: Phillips, A., & Davis, M. (2006-09). *Matching of language tags* (RFC 4647). RFC Editor. https://www.rfc-editor.org/rfc/rfc4647.html

[^fastapi-custom]: FastAPI. (n.d.). *Custom response classes - File, HTML, Redirect, Streaming, etc.* Retrieved 2026-12-25, from https://fastapi.tiangolo.com/advanced/custom-response/

[^fastapi-headers]: FastAPI. (n.d.). *Response headers*. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/advanced/response-headers/

[^fastapi-additional]: FastAPI. (n.d.). *Additional responses in OpenAPI*. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/advanced/additional-responses/

[^fastapi-stream]: FastAPI. (n.d.). *Stream data*. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/advanced/stream-data/

[^fastapi-jsonl]: FastAPI. (n.d.). *Stream JSON Lines*. Retrieved 2026-12-25, from https://fastapi.tiangolo.com/tutorial/stream-json-lines/

[^fastapi-repo]: FastAPI. (n.d.). *fastapi/fastapi* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/fastapi/fastapi

[^fastapi-8828]: mcosta74. (n.d.). *Would be nice to be able to route request using header's Accept field* [Online forum post]. GitHub Discussions. Retrieved 2026-12-25, from https://github.com/fastapi/fastapi/discussions/8828

[^fastapi-8556]: *Not getting user given value for Accept header from Swagger UI* [Online forum post]. (n.d.). GitHub Discussions. Retrieved 2026-12-25, from https://github.com/fastapi/fastapi/discussions/8556

[^fastapi-15046]: *Stream JSON lines breaking change/accept header ignored* [Online forum post]. (n.d.). GitHub Discussions. Retrieved 2026-12-25, from https://github.com/fastapi/fastapi/discussions/15046

[^starlette-resp]: Encode. (n.d.). *starlette/responses.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/encode/starlette/blob/master/starlette/responses.py

[^restfulapi-cn]: RESTful API. (n.d.). *Content negotiation in REST API*. Retrieved 2026-12-25, from https://restfulapi.net/content-negotiation/

[^ms-api]: Microsoft. (n.d.). *Web API design best practices*. Microsoft Learn. Retrieved 2026-12-25, from https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design

[^pypi-httpcneg]: prasad-a-abhishek. (2026). *httpcneg* (Version 0.1.0) [Computer software]. PyPI. https://pypi.org/project/httpcneg/

[^pypi-cn]: Informasjonsforvaltning. (2026). *content-negotiation* (Version 2.1.4) [Computer software]. PyPI. https://pypi.org/project/content-negotiation/

[^pypi-accepttypes]: *accept-types* (Version 0.4.1) [Computer software]. (2019). PyPI. https://pypi.org/project/accept-types/

[^mimerender]: Blech, M. (n.d.). *mimerender* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/martinblech/mimerender

[^negotiator]: CottageLabs. (n.d.). *negotiator* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/CottageLabs/negotiator

[^webob]: Pylons Project. (2026). *WebOb* [Computer software]. GitHub. https://github.com/Pylons/webob

[^erny]: erny. (n.d.). *FastAPI simple content negotiation* [Source code]. GitHub Gist. Retrieved 2026-12-25, from https://gist.github.com/erny/2569d6555bd9349e2afc110a63ffca1a

[^skill-note]: 本報告依專案內 `agent-zone-research` 技能規則，對 GitHub 低星數專案仍予以揭露並標註維護風險。
