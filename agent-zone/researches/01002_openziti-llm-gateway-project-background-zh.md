# openziti/llm-gateway 專案背景調查

**調查日期**：2026-12-25  
**調查對象**：GitHub 專案 [`openziti/llm-gateway`](https://github.com/openziti/llm-gateway) 及其所屬組織 OpenZiti、母公司 NetFoundry, Inc.

---

## 一、摘要

`openziti/llm-gateway` 是 OpenZiti 組織於 2026 年 2 月建立的開源專案，定位為「零信任 LLM 閘道」（zero trust LLM gateway）：一個 OpenAI 相容的 API 代理，支援在 OpenAI、Anthropic、Ollama、vLLM 等多個後端之間做語意路由與負載平衡，並透過 OpenZiti 疊加網路提供以身分為基礎的存取控制與端對端加密[^repo]。專案以 Go 撰寫、Apache-2.0 授權，目前有 111 顆星、11 個 fork，屬於相當早期但利基明確的專案[^repo-api]。

OpenZiti 是由美國公司 **NetFoundry, Inc.** 建立並贊助的開源零信任網路平台，NetFoundry 成立於 2016 至 2017 年間，總部位於美國北卡羅萊納州夏洛特，創辦人包括 Galeal Zino（執行長）、David Hart（技術長）等人[^nf-about][^nf-founded]。NetFoundry 於 2025 年 4 月完成 1,200 萬美元 A 輪募資（由 SYN Ventures 領投），並於 2025 年 11 月獲 Cisco Investments 策略投資，公開揭露的 A 輪總額超過 1,500 萬美元[^bw-12m][^pr-cisco]。llm-gateway 屬於 NetFoundry 於 2026 年 3 月推出的「AI Enclave」產品線之開源組成部分[^pr-enclave]。

---

## 二、專案基本資料

| 項目 | 內容 |
| --- | --- |
| 專案名稱 | `openziti/llm-gateway` |
| GitHub 網址 | https://github.com/openziti/llm-gateway |
| 建立日期 | 2026-02-05 |
| 首次提交 | 2026-02-05（`Initial commit`） |
| 主要語言 | Go |
| 授權條款 | Apache License 2.0 |
| 星數 / fork 數 | 111 stars / 11 forks |
| Open issues | 14 |
| 提交數 | 93（`main` 分支） |
| 貢獻者數 | 4 |
| 最新推送 | 2026-12-18 |
| 主題標籤 | agentic-ai, ai-gateway, llm-gateway, zero-trust, zero-trust-networking, zrok, vllm, ollama, e2e-encryption, non-human-identity 等 20 項 |

上述資料取自 GitHub 倉庫頁面與 GitHub REST API[^repo][^repo-api]。

**星數評估**：111 顆星低於一般開源專案「值得關注」的 100 星門檻邊緣，但本專案屬高度利基的企業零信任 AI 基礎設施類別，且成立僅約十個月，母組織 OpenZiti 主倉庫擁有約 4,600 顆星，因此仍具調查價值[^ziti-repo]。

---

## 三、專案定位與技術內容

### 3.1 官方描述

> "Zero trust LLM gateway. OpenAI-compatible proxy with semantic routing and load balancing across OpenAI, Anthropic, Ollama, vLLM, and any compatible backend. Identity-based access, virtual API keys, and end-to-end encryption via OpenZiti"[^repo]

### 3.2 主要功能

- **OpenAI 相容 API**：可作為 OpenAI 用戶端函式庫的替代品，提供 `/v1/chat/completions`、`/v1/models`、`/health`、`/metrics` 等端點[^repo]。
- **多供應商路由**：依模型名稱前綴路由（例如 `gpt-*` → OpenAI、`claude-*` → Anthropic、其餘 → 本機後端）[^repo]。
- **語意路由**：當請求未指定模型時，採三層級聯判斷：關鍵字啟發式、嵌入向量餘弦相似度、以及可選的 LLM 分類器[^repo][^discourse]。
- **Anthropic 格式轉換**：在 OpenAI 格式與 Anthropic Messages API 之間透明轉換[^repo]。
- **串流支援**：所有供應商皆支援 SSE 串流[^repo]。
- **多端點負載平衡**：加權輪詢、健康檢查、被動容錯、VM 休眠偵測[^repo]。
- **OpenTelemetry 指標**：輸出至 Prometheus，涵蓋請求數、延遲直方圖、token 計數、路由決策、端點健康狀態[^repo]。
- **虛擬 API 金鑰**：以身分為基礎的用戶端驗證，可依金鑰限制模型（glob 樣式），並可由 YAML/HTTP 來源重新載入[^repo]。
- **zrok 整合**：可透過 zrok 私有或公開分享暴露閘道，並以 zrok 分享連接後端，無需開放連接埠[^repo]。
- **零基礎設施**：單一 Go 二進位檔加一份 YAML 設定檔，不需資料庫、訊息佇列或 sidecar[^repo]。

### 3.3 與 OpenZiti 生態的關係

llm-gateway 位於 `github.com/openziti` 組織之下，其網路基礎建立在 OpenZiti 的零信任疊加網路技術上，並透過同屬 OpenZiti 的 [zrok](https://github.com/openziti/zrok) 進行閘道與後端之間的連線[^repo]。這使閘道可在 NAT、air-gapped 網路或雲端邊界之間運作，無需防火牆規則或連接埠轉送[^repo]。

專案被規劃為 NetFoundry 於 2026 年 3 月 24 日發表的 **AI Enclave** 概念之三大開源元件之一，另兩個元件為 MCP Gateway（`openziti/mcp-gateway`）與 Agora（`openziti/agora`）[^pr-enclave]。三者共用同一套 OpenZiti 身分模型[^pr-enclave]。

```mermaid
graph LR
    A[AI 代理 / 用戶端] -->|OpenZiti 身分 + 虛擬 API 金鑰| B[LLM Gateway]
    B -->|語意路由與負載平衡| C[OpenAI]
    B --> D[Anthropic]
    B -->|zrok / OpenZiti 疊加網路| E[本機 Ollama]
    B --> F[vLLM / 其他相容後端]
    G[MCP Gateway] -.->|同一 OpenZiti 身分模型| B
    H[Agora 代理間通訊] -.->|同一 OpenZiti 身分模型| B
```

*圖說：LLM Gateway 在 OpenZiti 生態中的位置示意。資料來源：專案 README 與 AI Enclave 新聞稿[^repo][^pr-enclave]。*

### 3.4 發布時間線

- **2026-02-05**：GitHub 倉庫建立，首筆提交為 `Initial commit`[^repo-api]。
- **2026-03-19**：首個公開發行版 v0.1.3，由 Michael Quigley 簽署[^releases]。
- **2026-03-24**：NetFoundry 發表新聞稿，宣布首個開源零信任 AI Enclave，內含 LLM 與 MCP 閘道[^pr-enclave]。
- **2026-03-25**：OpenZiti 論壇由 `smilindave26`（David Hart）發文宣布 MCP Gateway 與 LLM Gateway 開源釋出[^discourse]。
- **2026-03-26**：OpenZiti 部落格發布〈Comparing Open Source LLM Gateways〉比較文，將本專案與 LiteLLM、Portkey、Kong AI Gateway、Cloudflare AI Gateway 對比[^blog-compare]。
- **2026-05-08**：Ziti TV 節目〈Looking at llm-gateway〉進行線上示範[^zititv-may]。
- **2026-06-03**：NetFoundry 推出企業版 MCP 與 LLM 閘道商業產品，加入企業 UI、RBAC、集中式多使用者管理與預算控管[^pr-enterprise]。
- **2026-06-04 至 2026-06-23**：OpenZiti 部落格推出「Zero Trust for AI Infrastructure」六篇系列文章[^blog-series]。
- **2026-10-02**：Ziti TV 節目示範 LLM Gateway 與 OpenZiti Appetizer 的整合[^zititv-oct]。

---

## 四、組織背景：OpenZiti 與 NetFoundry

### 4.1 OpenZiti 專案

OpenZiti 是一個身分導向、可程式化的開源零信任網路平台，以 Apache 2.0 授權，主要語言為 Go，支援三種零信任模型：ZTAA（SDK 內嵌）、ZTHA（主機層隧道器）、ZTNA（網路層）[^openziti-site]。它以 libsodium 加密與 mTLS 驗證，使用 x509 憑證作為身分識別[^ziti-repo]。

- **GitHub 組織建立**：2020-05-20[^org-api]
- **主倉庫 `openziti/ziti` 建立**：2019-11-22[^ziti-repo]
- **主倉庫星數**：約 4,600 顆星、295 個 fork、9,329 次提交[^ziti-repo]
- **組織公開倉庫數**：89 個，含 Go、C、Java/Kotlin、Swift、Node.js、C#、Python 等 SDK[^org-api]
- **組織追蹤者**：1,092 人[^org-api]

### 4.2 NetFoundry, Inc.

NetFoundry 是 OpenZiti 的建立者與商業贊助者，提供以 OpenZiti 為基礎的託管雲端服務（CloudZiti）與企業支援[^nf-about]。

| 項目 | 內容 |
| --- | --- |
| 公司名稱 | NetFoundry, Inc. |
| 創立年份 | 2016 年或 2017 年（各來源略有差異）[^nf-about][^nf-founded] |
| 法人設立 | 2019-04-24[^nf-about] |
| 總部 | 美國北卡羅萊納州夏洛特（101 South Tryon Street, Suite 2700）[^nf-about] |
| 創辦人 | Galeal Zino（執行長）、David Hart（技術長）、Robert Caamano（雲端工程主管）、Michael Kochanik[^nf-about] |
| 員工數 | 約 83 至 86 人[^nf-founded] |
| 商業模式 | 開源核心（OpenZiti）+ 企業託管與支援服務[^openziti-site] |

```mermaid
graph TD
    A[NetFoundry, Inc.] -->|建立與贊助| B[OpenZiti 開源專案]
    B --> C[openziti/ziti 核心]
    B --> D[openziti/zrok]
    B --> E[openziti/llm-gateway]
    B --> F[openziti/mcp-gateway]
    B --> G[openziti/agora]
    A --> H[CloudZiti 託管服務]
    A --> I[NetFoundry AI Enclave 企業版]
    E -.->|開源基礎| I
    F -.->|開源基礎| I
```

*圖說：NetFoundry 與 OpenZiti 開源專案群之關係。資料來源：OpenZiti 官網、NetFoundry 官網與 AI Enclave 新聞稿[^openziti-site][^nf-about][^pr-enclave]。*

### 4.3 資金與投資人

NetFoundry 的公開募資紀錄主要集中在 2025 年：

| 輪次 | 日期 | 金額 | 領投 / 主要投資人 |
| --- | --- | --- | --- |
| A 輪 | 2025-04-28 | 1,200 萬美元 | SYN Ventures 領投[^bw-12m] |
| A 輪延伸 | 2025-11-24 | 約 300 萬美元 | SYN Ventures、Cisco Investments 策略投資[^pr-cisco] |
| 公開揭露合計 | — | 超過 1,500 萬美元 | —[^pr-cisco] |

- NetFoundry 表示在 A 輪之前已有「超過 5,000 萬美元的先前投資」[^nf-about][^bw-12m]；各資料庫對總募資金額的記載不一（1,500 萬至 3,000 萬美元以上），差異可能來自未公開的早期策略投資[^nf-founded]。
- **投資人清單**：SYN Ventures（領投）、Cisco Investments（策略投資）、Jay Leek（天使投資人）、Janey Hoe（天使投資人）、CircleRock Capital、LDV Partners 等[^pr-cisco][^nf-founded]。
- 董事會成員包括 Galeal Zino、David Hart、Dan Burns（SYN Ventures，投資委員會主席）、Darren Kimura（AI Squared 執行長）、Josh Schertzer（Beacon AI Centers 執行長）[^nf-about]。
- 目前查無 NetFoundry 的併購紀錄[^nf-founded]。

---

## 五、團隊與貢獻者

### 5.1 llm-gateway 貢獻者

依 GitHub API 統計，共 4 位貢獻者[^repo-api]：

| 貢獻者 | 提交數 | 備註 |
| --- | --- | --- |
| `michaelquigley`（Michael Quigley） | 81 | 主要開發者，曾任職 NetFoundry，專注於 zrok 與 OpenZiti[^quigley] |
| `smilindave26`（David Hart） | 7 | NetFoundry 技術長與共同創辦人[^nf-about] |
| `dovholuknf`（Clint Dovholuk） | 3 | NetFoundry 開發者體驗負責人[^dovholuk] |
| `qrkourier` | 2 | 其他貢獻者 |

### 5.2 母公司關鍵人物

- **Galeal Zino**：NetFoundry 創辦人兼執行長[^nf-about]。
- **David Hart**：技術長兼共同創辦人，曾任 ThingWorx 技術長，撰寫多篇 AI 與零信任相關文章[^nf-about]。
- **Robert Caamano**：雲端工程主管兼共同創辦人[^nf-about]。
- **Michael Pearl**：策略解決方案總經理；**Mike Gorman**：資訊安全長兼營運主管；**Priyanka Bajaj**：財務主管；**Siobhán Deery**：人力資源主管；**Paul Calatayud**：顧問委員會主席[^nf-about]。

---

## 六、社群與生態

### 6.1 OpenZiti 社群管道

- **Discourse 論壇**：openziti.discourse.group，活躍的技術討論社群[^discourse]
- **YouTube**：@OpenZiti，含教學、示範與 Ziti TV 節目[^zititv-may]
- **技術部落格**：blog.openziti.io[^blog-series]
- **X/Twitter**：@openziti
- **GitHub 組織**：89 個公開倉庫、1,092 位追蹤者[^org-api]

### 6.2 採用者

OpenZiti 官方 `ADOPTERS.md` 列出的採用者包括 DeltaSecure、Resulticks、Chirp Wireless、GIGO Dev、OSMIT，以及 zrok、BlueBubbles 等開源專案[^ziti-repo]。

### 6.3 社群活動與內容

- Ziti TV 於 2026-05-08 與 2026-10-02 兩度專題介紹 llm-gateway[^zititv-may][^zititv-oct]。
- OpenZiti 部落格於 2026 年 6 月推出「Zero Trust for AI Infrastructure」六篇系列文章，討論 AI SecOps、代理隔離、模型端點暗網化（dark model endpoints）等主題[^blog-series]。
- 官方比較文將 llm-gateway 與 LiteLLM、Portkey、Kong AI Gateway、Cloudflare AI Gateway 對比，強調其差異化在於零信任網路層：預設不開放連接埠、端對端加密、以密碼學身分取代共享 API 金鑰[^blog-compare]。

### 6.4 商業化路徑

NetFoundry 於 2026-06-03 宣布企業級 MCP 與 LLM 閘道商業版本，加入企業 UI、RBAC、集中式多使用者管理與預算控管，並宣稱可節省最高 50% 的 AI token 成本[^pr-enterprise]。開源版 llm-gateway 本身即為可獨立運作的完整產品，企業版屬加值層[^repo][^pr-enterprise]。

---

## 七、關鍵反思與限制

1. **專案極為年輕**：倉庫建立於 2026-02-05，至調查日僅約十個月，提交數 93 次，無法據此評估長期維護穩定性[^repo-api]。
2. **星數偏低**：111 顆星遠低於母專案 OpenZiti 的 4,600 顆星，顯示 llm-gateway 在社群中的知名度仍有限；部分原因可能是發布時間短、以及利基定位[^repo-api][^ziti-repo]。
3. **貢獻高度集中**：4 位貢獻者中，`michaelquigley` 一人佔 81 次提交，存在單點依賴風險[^repo-api]。
4. **公司資訊來源不一致**：NetFoundry 創立年份有 2016 與 2017 兩種說法，總募資金額亦有 1,500 萬至 3,000 萬美元以上的落差，本報告已並列呈現，未做單一裁斷[^nf-about][^nf-founded]。
5. **商業利益關聯**：OpenZiti 部落格與新聞稿均為 NetFoundry 官方發布，比較文由官方撰寫，對競品的描述可能帶有立場，讀者應留意[^blog-compare][^pr-enterprise]。

---

## 八、參考文獻

[^repo]: OpenZiti. (n.d.). *llm-gateway* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/llm-gateway

[^repo-api]: OpenZiti. (n.d.). *openziti/llm-gateway repository metadata* [Data set]. GitHub REST API. Retrieved 2026-12-25, from https://api.github.com/repos/openziti/llm-gateway

[^org-api]: OpenZiti. (n.d.). *openziti organization metadata* [Data set]. GitHub REST API. Retrieved 2026-12-25, from https://api.github.com/orgs/openziti

[^ziti-repo]: OpenZiti. (n.d.). *ziti: The parent project for OpenZiti* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/ziti

[^openziti-site]: OpenZiti. (n.d.). *OpenZiti: Zero trust networking*. Retrieved 2026-12-25, from https://openziti.io

[^nf-about]: NetFoundry. (n.d.). *About NetFoundry*. Retrieved 2026-12-25, from https://netfoundry.io/about/

[^nf-founded]: Tracxn. (n.d.). *NetFoundry company profile*. Retrieved 2026-12-25, from https://tracxn.com/d/companies/netfoundry/__RvL05ncaNh92KdnmOsjCfMmlT6H_-1dQ7GQD00cVlRc

[^bw-12m]: NetFoundry. (2025-04-28). *NetFoundry adds $12 million investment to reinvent secure networking*. Business Wire. https://www.businesswire.com/news/home/20250428790823/en/NetFoundry-Adds-12-Million-Investment-to-Reinvent-Secure-Networking/

[^pr-cisco]: NetFoundry. (2025-11-24). *NetFoundry secures Cisco Investments as strategic investor in Series A round*. PR Newswire. https://www.prnewswire.com/news-releases/netfoundry-secures-cisco-investments-as-strategic-investor-in-series-a-round-302624104.html

[^pr-enclave]: NetFoundry. (2026-03-24). *NetFoundry extends OpenZiti with release of first open source zero trust enclave for AI workloads*. PR Newswire. https://www.prnewswire.com/news-releases/netfoundry-extends-openziti-with-release-of-first-open-source-zero-trust-enclave-for-ai-workloads-302722641.html

[^pr-enterprise]: NetFoundry. (2026-06-03). *NetFoundry launches enterprise-class MCP and LLM gateways, bringing zero trust to AI deployments*. PR Newswire. https://www.prnewswire.com/news-releases/netfoundry-launches-enterprise-class-mcp-and-llm-gateways-bringing-zero-trust-to-ai-deployments-302789053.html

[^discourse]: Hart, D. [smilindave26]. (2026-03-25). *OpenZiti's new MCP Gateway & LLM Gateway* [Online forum post]. OpenZiti Discourse. https://openziti.discourse.group/t/openzitis-new-mcp-gateway-llm-gateway/5722

[^releases]: OpenZiti. (2026-03-19). *llm-gateway v0.1.3* [Software release]. GitHub. https://github.com/openziti/llm-gateway/releases

[^blog-compare]: OpenZiti. (2026-03-26). *Comparing open source LLM gateways*. OpenZiti Tech Blog. https://blog.openziti.io/comparing-open-source-llm-gateways

[^blog-series]: OpenZiti. (2026-06). *Zero trust for AI infrastructure* [Blog series]. OpenZiti Tech Blog. https://blog.openziti.io/series/zero-trust-ai-infrastructure

[^zititv-may]: OpenZiti. (2026-05-08). *Ziti TV May 08 2026 — Looking at llm-gateway* [Online forum post]. OpenZiti Discourse. https://openziti.discourse.group/t/ziti-tv-may-08-2026-looking-at-llm-gateway/5821

[^zititv-oct]: deVilla, J. (2026-10-02). *Ziti TV Oct 2 2026 — LLM Gateway meets the OpenZiti Appetizer*. Global Nerdy. https://www.globalnerdy.com/2026/10/02/ziti-tv-oct-2-2026-llm-gateway-meets-the-openziti-appetizer/

[^quigley]: Quigley, M. (n.d.). *michaelquigley*. GitHub. Retrieved 2026-12-25, from https://github.com/michaelquigley

[^dovholuk]: NetFoundry. (n.d.). *Clint Dovholuk author page*. Retrieved 2026-12-25, from https://netfoundry.io/author/clint-dovholuk/
