# Portkey AI Gateway（portkey-ai/gateway）專案與公司背景調查

> 調查日期：2026-12-25
> 調查對象：https://github.com/portkey-ai/gateway

## 摘要

Portkey AI Gateway 是一個以 TypeScript 撰寫、採用 MIT 授權的開源 AI 閘道器（AI Gateway），主打低延遲（<1ms）與小體積（約 122KB），可透過 OpenAI 相容 API 路由到 1,600 多個語言、視覺、語音與影像模型，並整合 50 多種護欄（guardrails）[^repo]。專案由 2023 年成立的新創公司 Portkey（Portkey, Inc.）建立，該公司於 2023 年獲 Lightspeed 領投的 300 萬美元種子輪，2026 年 2 月再獲 Elevation Capital 領投的 1,500 萬美元 A 輪；2026 年 4 月 30 日宣布由 Palo Alto Networks 收購，並於 2026 年 5 月 29 日完成交割，技術併入 Prisma AIRS 平台成為「Prisma AIRS AI Gateway」[^seed][^seriesa][^pa-announce][^pa-complete][^ga]。

截至 2026 年 12 月，開源倉庫約有 1.36 萬顆星、1,450 多個 fork、3,457 次提交，仍維持 MIT 授權與持續釋出[^repo][^releases][^license]。

## 專案基本資料

| 項目 | 內容 |
|---|---|
| 倉庫 | `portkey-ai/gateway`[^repo] |
| GitHub 星數 | 約 13,600（2026-12-25 查詢）[^repo] |
| Fork 數 | 約 1,450[^repo] |
| 授權 | MIT License[^license] |
| 主要語言 | TypeScript[^repo] |
| 首次提交 | 2023-08-23[^repo] |
| 提交數 | 3,457[^repo] |
| Open issues | 約 408[^repo] |
| 最新主要版本 | v1.15.x（2026 年底仍在釋出）；另有 Gateway 2.0 預覽分支 `2.0.0`[^repo][^releases] |
| 官方定位 | 「A blazing fast AI Gateway with integrated guardrails」，支援 1,600+ 模型、50+ 護欄、45+ 供應商[^repo] |
| 託管版產品 | Portkey Cloud／Enterprise，現已更名並整合為 Prisma AIRS AI Gateway[^home][^ga] |

## 發展歷史與時間線

```mermaid
timeline
    title Portkey 公司與 AI Gateway 時間線
    2023-01~03 : 公司成立（創辦人自述 2023 年 3 月建立）
    2023-08 : 開設 GitHub 倉庫（2023-08-23）；Lightspeed 領投 300 萬美元種子輪
    2023 : 推出 LLM 分析與可觀測性產品，並在 Hacker News 初次曝光
    2024-01 : Show HN 發布開源 AI Gateway（37 分、13 則留言），支援 100+ 模型
    2024-07 : LICENSE 著作權人更新為 Portkey, Inc.（維持 MIT）
    2024-08 : Show HN 發布整合護欄的開源 AI Gateway（21 分、4 則留言）
    2026-02-19 : Elevation Capital 領投 1,500 萬美元 A 輪
    2026-03-24 : 宣布生產版閘道器合併回開源（Gateway 2.0 預覽）；當時每日 1T+ tokens、1.2 億+ 請求
    2026-04-30 : Palo Alto Networks 宣布收購 Portkey
    2026-05-29 : 收購完成交割
    2026-07-16 : Prisma AIRS AI Gateway 正式 GA
```

- Portkey 由 Rohit Agarwal（執行長）與 Ayush Garg（共同創辦人）於 2023 年創立[^seed][^seriesa]。公司資料庫多記載成立於 2023 年 1 月，但創辦人於 2024 年 Hacker News 貼文自述「今年 3 月建立 Portkey」，因此確切月份在不同來源間略有出入[^hn-launch][^tracxn]。
- 2023 年 8 月首次在 Hacker News 曝光，當時產品是 LLM 分析套件[^hn-analytics]。同月宣布 300 萬美元種子輪，由 Lightspeed（Dev Khare、Manjot Pahwa）領投，天使投資人包含來自 AWS、OpenAI、Cloudflare、Postman、Asana 等公司的人士[^seed][^seed2]。
- 2024 年 1 月 8 日，創辦人 Rohit Agarwal 在 Hacker News 以「Show HN: A lightweight AI gateway to 100+ models, in TS」發布開源閘道器，當時已宣稱處理超過 100B tokens、數百萬次請求，貼文約 37 分、13 則留言[^hn-launch]；同月 11 日 Portkey 也在 DEV 社群發文宣布開源以 TypeScript 撰寫的 AI Gateway，稱其每日處理 100B tokens 與 1,000 萬次請求、支援 100 多個 LLM[^dev-oss]。
- 2024 年 8 月再以「Show HN: An open-source AI Gateway with integrated guardrails」發布整合護欄的版本，貼文約 21 分、5 則留言[^hn-guardrails]。
- 2026 年 2 月 19 日宣布 1,500 萬美元 A 輪，由 Elevation Capital 領投、Lightspeed 跟投[^seriesa][^seriesa2]。
- 2026 年 3 月 24 日，專案在 GitHub Discussion 宣布「Our Production Gateway Is Now Open Source」，將原先生產環境的企業版閘道器合併回開源，形成單一程式碼庫，並提供 Gateway 2.0 預覽分支；當時官方數據為每日處理 1 兆以上 tokens 與 1.2 億次以上 AI 請求、年化管理 1.8 億美元以上 LLM 支出、服務 24,000 多個組織[^disc1576][^hn-open]。
- 2026 年 4 月 30 日 Palo Alto Networks 宣布收購，2026 年 5 月 29 日完成交割；2026 年 7 月 16 日整合後的 Prisma AIRS AI Gateway 正式 GA[^pa-announce][^pa-complete][^ga]。

## 產品與技術特色

### 開源閘道器能力

- **可靠性路由**：自動重試（最多 5 次、指數退避）、備援切換（fallbacks）、以權重分配多把 API key 或供應商的負載平衡、請求逾時控制[^repo]。
- **多模態與協定**：以 OpenAI 相容介面支援語言、視覺、TTS/STT、影像生成，並提供 WebSocket 即時 API 與 MCP Gateway（管理 MCP 伺服器的控制平面）[^repo]。
- **安全與治理**：內建 50 多種護欄、自帶護欄（BYO）、虛擬金鑰、角色權限控管（RBAC）；託管與企業版提供 SOC2、HIPAA、GDPR、CCPA 合規[^repo]。
- **成本與快取**：簡單與語意快取、用量分析、供應商最佳化（託管／企業版）[^repo]。
- **代理框架整合**：Autogen、CrewAI、LangChain、LlamaIndex、Phidata 等[^repo]。

### 開源版、託管版與企業版差異

| 能力 | 開源版 | Portkey Cloud | Enterprise |
|---|---|---|---|
| LLM 路由、重試、備援、負載平衡 | 有 | 有 | 有 |
| 護欄與外掛 | 有 | 有 | 有 |
| 本機日誌主控台 | 有 | — | — |
| 可觀測性儀表板 | 無 | 有 | 有 |
| 提示詞管理 | 無 | 有 | 有 |
| 語意快取、供應商最佳化 | 無 | 有 | 有 |
| 虛擬金鑰、RBAC、稽核日誌 | 無 | 有 | 有 |
| PII 遮罩、合規認證 | 無 | 有 | 有 |
| 私有雲部署、專業支援 | 無 | 無 | 有 |

資料來源為官方文件的功能比較頁與倉庫說明[^docs][^repo]。

### 定價

官方網站列出：開源自架免費；雲端 Dev 免費（每月 10K 請求）；Pro 每月 49 美元起（含 100K 請求，超額每 100K 收 9 美元）；Enterprise 另洽[^home][^docs]。

## 公司、團隊與併購

### 公司概況

| 項目 | 內容 |
|---|---|
| 公司名稱 | Portkey, Inc.[^disc1576] |
| 總部 | 美國舊金山；印度設有 Portkey AI Software India 實體（班加羅爾）[^tracxn][^home] |
| 成立 | 2023 年（月份說法不一，見上文）[^tracxn][^hn-launch] |
| 創辦人 | Rohit Agarwal（CEO）、Ayush Garg（CTO／共同創辦人）[^seed][^seriesa] |
| 員工人數 | 約 20–30 人（Tracxn 2026-11 顯示 20 人；印度實體 2026-05 為 29 人；LinkedIn 範圍 11–50 人）[^tracxn][^home] |
| 狀態 | 2026-05-29 被 Palo Alto Networks 收購，產品併入 Prisma AIRS[^pa-complete][^ga] |

### 創辦人背景

- **Rohit Agarwal**：BITS Pilani 畢業；曾在 Freshworks 擔任產品管理約 5 年；第一間公司 Framebench 被收購；後任 Pepper Content 產品總監（一度打造 GPT-3 內容生成應用）[^founderland]。GitHub 帳號為 `roh26it`，也是開源專案的活躍貢獻者[^repo]。
- **Ayush Garg**：SRM Chennai 校友，曾任職 Pepper Content 等公司，與 Rohit 在 Pepper Content 共事[^founderland][^pulse2]。

### 資金輪次

| 輪次 | 公布日期 | 金額 | 領投 | 其他投資人 |
|---|---|---|---|---|
| 種子輪 | 2023-08-23 | 300 萬美元 | Lightspeed（Lightspeed Venture Partners／Lightspeed India）[^seed][^seed2] | 天使投資人（含 OpenAI、Cloudflare、AWS、Asana、Postman 等背景人士；另有 We Founder Circle）[^seed][^seed2] |
| A 輪 | 2026-02-19 | 1,500 萬美元 | Elevation Capital（Krishna Mehra）[^seriesa][^seriesa2] | Lightspeed 跟投[^seriesa] |
| 合計 | — | 約 1,800 萬美元 | — | — [^seriesa2][^et-acq] |

- A 輪時公布的營運數據：每日處理 5,000 億以上 LLM tokens、每日 1.25 億次以上請求、每日管理超過 50 萬美元 AI 支出、年化管理 1.8 億美元以上 LLM 支出、服務超過 24,000 個組織、支援 60 多家供應商與 1,600 多個模型[^seriesa][^seriesa2]。
- 估值未由公司正式揭露；《經濟時報》報導 A 輪時估值約 6,000 萬至 7,000 萬美元，收購時估值約 1.2 億至 1.4 億美元（現金加股票），但此數字來自匿名消息來源，並非官方公告[^et-acq]。

### 被 Palo Alto Networks 收購

- **宣布日**：2026-04-30；**完成日**：2026-05-29；**財務條件**：雙方未公開[^pa-announce][^pa-complete]。
- Palo Alto Networks 表示，Portkey 將作為 Prisma AIRS 的 AI Gateway，提供集中式控制平面，負責監控、路由與保護企業內每一次 AI 交易，並強調語意路由、自動備援以達成 99.99% 可用性，以及快取與配額控制成本[^pa-announce]。
- 官方新聞稿引用 Palo Alto Networks 產品與技術長 Lee Klarich 的說法，指出自主代理（autonomous agents）將成為企業中新的未受管理攻擊面，整合 Portkey 可讓企業掌握所有代理流量並防禦代理威脅[^pa-announce]。Portkey 執行長 Rohit Agarwal 則表示，加入 Palo Alto Networks 是為了將 AI Gateway 建立為安全企業的基礎層[^pa-announce][^pa-complete]。
- 2026-07-16 的 GA 公告稱 Prisma AIRS AI Gateway 於前一個月處理超過 68 兆 tokens，路由延遲低於 1 毫秒、可用性達 99.999%，並稱 MCP 活動占比由 2025 年底的 11% 升至 2026 年中的 41.4%[^ga]。
- 收購後，`portkey-ai/gateway` 開源倉庫仍以 MIT 授權持續更新，官方稱「同一個閘道器、同一套 API、同一支團隊」[^home][^releases][^license]。不過 Palo Alto Networks 的 GA 部落格僅提及「收購完成六週後將 Portkey 的 AI 創新帶入 Prisma AIRS」，未明確承諾獨立 Portkey 產品或開源版的長期維護政策，這是後續應追蹤的不確定性[^ga]。

```mermaid
flowchart LR
    A["Portkey 開源 AI Gateway<br/>MIT 授權、TypeScript"] --> B["Portkey 託管雲端<br/>可觀測性、提示詞管理、RBAC"]
    A --> C["Portkey 企業版<br/>私有雲、合規、支援"]
    B --> D["Palo Alto Networks 收購完成<br/>2026-05-29"]
    C --> D
    D --> E["Prisma AIRS AI Gateway<br/>2026-07-16 GA"]
```

## 社群與生態

- **GitHub 社群**：約 1.36 萬星、1,450 fork、408 個 open issues；主要維護者包括 `VisargD`（約 1,640 次貢獻）、`narengogi`、`b4s36t4`、`roh26it` 及多位外部貢獻者[^repo][^releases]。
- **社群管道**：官方倉庫提供 Discord（`portkey.wiki/community`）、X/Twitter（@PortkeyAI）、LinkedIn、YouTube、部落格與開發者社群連結；文件站另稱有 650 多個全球組織採用、累計處理 2.5 兆以上 tokens[^repo][^docs][^home]。
- **實體活動**：曾每週五舉辦「AI Engineering Hours」開發者交流，並參與 Hacktoberfest[^repo]。
- **生態工具**：另維護開源模型價格資料庫 Portkey Models（`Portkey-AI/models`），收錄 40 多家供應商、2,300 多個模型的價格資訊[^repo]。
- **早期社群反應**：2024 年 1 月 Show HN 文獲 37 分、13 則留言；2024 年 8 月護欄版 Show HN 獲 21 分、4 則留言；2026 年 4 月「Portkey open-sources its AI gateway after processing 2T tokens a day」的新聞投稿僅 2 分、0 留言[^hn-launch][^hn-guardrails][^hn-open]。相對於專案後來 1.3 萬多星的規模，Hacker News 熱度並不算高，顯示成長主要來自後續企業採用與整合，而非單次病毒式曝光。

## 客戶與競爭者

- 官方與媒體點名的客戶或使用者包含 **Postman**、**Snorkel AI**、Jio Haptik、Springworks、Qoala 等；A 輪報導則稱客戶涵蓋金融、製藥與科技業的 Fortune 500 企業，但多數名稱未公開[^seed][^seriesa][^seriesa2]。
- 相關競爭者包括 **OpenRouter**、**LiteLLM（BerriAI）**、**Cloudflare AI Gateway**、**Helicone** 等；Tracxn 將 Portkey 歸類於與 Arize AI、Braintrust、Galileo AI、Langfuse 等相近的 LLMOps／AI 可觀測性市場[^tracxn]。
- 專案本身曾比較的重點是：免費開源、TypeScript 實作、低延遲與小體積，與以 Python 為主的 LiteLLM 形成差異[^repo][^hn-launch]。

## 關鍵數據與可信度評估

不同來源的數據存在明顯差異，解讀時需注意：

1. **token 規模口徑不一**：GitHub README 宣稱「每日處理超過 100 億 tokens」，A 輪報導稱「每日 5,000 億」，Palo Alto Networks GA 部落格則稱「前一個月 68 兆」；量級從 1 億到兆級都有，可能是不同時間點、不同產品（開源版 vs 雲端 vs 整體合作網路）或行銷口徑差異所致，無法直接互相比較[^repo][^seriesa][^ga]。
2. **客戶數口徑不一**：官方文件稱 650 多個全球組織，A 輪報導稱 24,000 多個組織；前者可能是託管儀表板上的付費／活躍組織，後者可能包含免費與開源自架使用者[^docs][^seriesa]。
3. **成立時間**：公司資料庫稱 2023 年 1 月，創辦人自述 3 月，屬小差異但應保留[^tracxn][^hn-launch]。
4. **收購金額**：官方未公布，1.2 億至 1.4 億美元僅為媒體依消息人士的報導，非確定事實[^et-acq]。
5. **員工人數**：第三方估計在 20 至 30 人上下，規模遠小於其宣稱的流量與客戶數，這在新創 AI 基礎設施公司中常見（高槓桿、以軟體規模化），但也代表公司高度依賴少數核心維護者，收購後的人員留任與開源治理是後續觀察重點[^tracxn][^repo]。
6. **來源性質**：本報告主要依賴官方新聞稿、官方 GitHub 與部落格、主流財經媒體與第三方資料庫。官方與公關材料自然偏向正面；Tracxn、Founderland 等資料庫為推估性質；Hacker News 貼文可作為第一手創辦人陳述，但分數與討論量不代表產品品質[^pa-announce][^tracxn][^founderland][^hn-launch]。

## 結論

Portkey AI Gateway 是 2023 年由兩位產品與工程背景創辦人推出的開源 AI 閘道器，以 MIT 授權、TypeScript 實作、低延遲與多供應商路由作為差異化，三年內累積約 1.36 萬星並進入企業市場；公司在 2023 年與 2026 年分別完成 300 萬美元種子輪與 1,500 萬美元 A 輪，最終於 2026 年 5 月被 Palo Alto Networks 收購，成為 Prisma AIRS 的 AI Gateway 核心，開源倉庫則持續以 MIT 授權維護。對採用者而言，開源與商業版本的邊界、以及收購後產品路線是否持續開源，是值得持續追蹤的風險；對研究者而言，公開的規模數據口徑不一，引用時應標明來源與日期。

## 參考文獻

[^repo]: Portkey AI. (n.d.). *Portkey-AI/gateway: A blazing fast AI Gateway with integrated guardrails*. GitHub. Retrieved 2026-12-25, from https://github.com/portkey-ai/gateway

[^releases]: Portkey AI. (n.d.). *Releases · Portkey-AI/gateway*. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway/releases

[^license]: Portkey AI. (n.d.). *LICENSE*. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway/blob/main/LICENSE

[^disc1576]: Portkey AI. (2026-03-24). *Our production gateway is now open source* [Discussion #1576]. GitHub. https://github.com/Portkey-AI/gateway/discussions/1576

[^seed]: SiliconANGLE. (2023-08-23). *Portkey AI closes $3M seed round to speed AI application development*. https://siliconangle.com/2023/08/23/portkey-ai-closes-3m-seed-round-speed-ai-application-development/

[^seed2]: Venture Intelligence. (2023-08-23). *AI apps building platform Portkey raises $3M led by Lightspeed*. https://news.ventureintelligence.com/private-equity/ai-apps-building-platform-portkey-raises-$3m-led-by-lightspeed-

[^seriesa]: Economic Times. (2026-02-19). *LLMOps startup Portkey raises $15 million in round led by Elevation Capital*. https://economictimes.indiatimes.com/tech/funding/llmops-startup-portkey-raises-15-million-in-round-led-by-elevation-capital/articleshow/128566160.cms

[^seriesa2]: Founderland. (2026-02). *Portkey raises $15M Series A for AI control plane managing $180M in annualized AI spend*. https://www.founderland.ai/articles/portkey-raises-15m-series-a-for-ai-control-plane-managing-18-mmemjfih

[^pa-announce]: Palo Alto Networks. (2026-04-30). *Palo Alto Networks to acquire Portkey to secure the rise of AI agents*. https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-to-acquire-portkey-to-secure-the-rise-of-ai-agents

[^pa-complete]: Palo Alto Networks. (2026-05-29). *Palo Alto Networks completes acquisition of Portkey to secure AI agents*. https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-completes-acquisition-of-portkey-to-secure-ai-agents

[^et-acq]: Economic Times. (2026-05-01). *Palo Alto Networks to acquire Elevation Capital-backed AI app infra startup Portkey*. https://economictimes.indiatimes.com/tech/startups/palo-alto-networks-to-acquire-elevation-capital-backed-ai-app-infra-startup-portkey/articleshow/130668555.cms

[^ga]: Palo Alto Networks. (2026-07-16). *Announcing general availability of Prisma AIRS AI Gateway*. https://www.paloaltonetworks.com/blog/2026/07/announcing-general-availability-of-prisma-airs-ai-gateway/

[^home]: Portkey. (n.d.). *Portkey: Observe, govern, and secure every AI interaction across your enterprise*. Retrieved 2026-12-25, from https://portkey.ai/

[^docs]: Portkey. (n.d.). *Product feature comparison*. Portkey Docs. Retrieved 2026-12-25, from https://docs.portkey.ai/docs/product/product-feature-comparison

[^tracxn]: Tracxn. (n.d.). *Portkey company profile*. Retrieved 2026-12-25, from https://tracxn.com/d/companies/portkey/__ZBFkMQ22qjERQNfNQH39gbt9Y3bf72VJNqiydQkp6qU

[^founderland]: Founderland. (n.d.). *Rohit Agarwal*. Retrieved 2026-12-25, from https://www.founderland.ai/founder/rohit-agarwal

[^pulse2]: Pulse 2.0. (n.d.). *Portkey profile: Rohit Agarwal interview*. Retrieved 2026-12-25, from https://pulse2.com/portkey-profile-rohit-agarwal-interview/

[^hn-launch]: Agarwal, R. (2024-01-08). *Show HN: A lightweight AI gateway to 100+ models, in TS* [Online forum post]. Hacker News. https://news.ycombinator.com/item?id=38911677

[^hn-analytics]: Agarwal, R. (2023-08-07). *Portkey launches LLM analytics suite for AI builders* [Online forum post]. Hacker News. https://news.ycombinator.com/item?id=37033653 (7 分、1 則留言，作者自留言)

[^hn-guardrails]: Agarwal, R. (2024-08-14). *Show HN: An open-source AI gateway with integrated guardrails* [Online forum post]. Hacker News. https://news.ycombinator.com/item?id=41246643 (21 分、4 則留言)

[^dev-oss]: Portkey. (2024-01-11). *We open sourced our AI Gateway written in TS*. DEV Community. https://dev.to/portkey/we-open-sourced-our-ai-gateway-written-in-ts-43nk

[^hn-open]: Brajeshwar. (2026-04-01). *Portkey open-sources its AI gateway after processing 2T tokens a day* [Online forum post]. Hacker News. https://news.ycombinator.com/item?id=47601855 (2 分、0 則留言；連結 The New Stack 報導)
