# microsandbox 與 Super Rad Company 背景調查

## 摘要

`microsandbox` 是一個開源（Apache 2.0）的本地優先（local-first）microVM 執行環境，以 Rust 撰寫，主要用於執行 AI agent、使用者程式碼等不受信任的工作負載。每個沙箱擁有自己的核心（kernel），並透過 KVM（Linux）、Apple Virtualization（macOS）與 Windows Hypervisor Platform（Windows）提供硬體隔離[^repo][^site]。專案由 Super Rad Company 維護，該公司成立於 2026 年，為 Y Combinator 支持的團隊，YC 頁面標示批次為 P27（Spring 2027），團隊規模 3 人[^yc][^li]。截至 2026 年 12 月，專案約有 9,500 顆 GitHub Star、579 個 fork，npm 套件每週下載量約 28.6 萬次[^repo][^npm]。公開資訊中未揭露具體募資金額或外部投資機構，僅見 Y Combinator 的加速器支持[^yc][^site]。

## 專案基本資料

| 項目 | 內容 |
|---|---|
| 專案名稱 | microsandbox |
| 維護組織 | Super Rad Company（GitHub：`superradcompany`） |
| 授權 | Apache License 2.0 |
| 主要語言 | Rust（另有 TypeScript、Python、Go、Ruby SDK） |
| 儲存庫建立時間 | 2024-10-03 |
| 最新正式版本 | v0.8.7（2026-12-19）；另有 v0.9.0-rc.1 / rc.2 預覽版 |
| GitHub Star / Fork | 約 9,500 / 579 |
| 主要貢獻者 | `appcypher`（608 commits）、`toksdotdev`（551 commits）、`TheRealSibasishBehera`（38 commits） |
| 官網 | https://microsandbox.dev |
| 文件 | https://docs.microsandbox.dev |

[^repo]: GitHub. (n.d.). microsandbox [Repository]. Retrieved 2026-12-20, from https://github.com/superradcompany/microsandbox
[^npm]: npm, Inc. (n.d.). microsandbox — npm package downloads. Retrieved 2026-12-20, from https://api.npmjs.org/downloads/point/last-week/microsandbox

## 產品與技術概要

microsandbox 的訴求是「easy, fast, programmable microVMs for untrusted workloads」，讓開發者以類似 Docker 的使用體驗啟動硬體隔離的 microVM[^repo][^site]。主要特性包括：

- **硬體隔離**：每個沙箱獨立 kernel，透過微架構邊界隔離[^site]
- **跨平台**：Linux（KVM）、macOS（Apple Virtualization）、Windows（WHP），底層使用 libkrun[^site][^hn]
- **OCI 相容**：可執行標準容器映像[^repo]
- **Fork 與快照**：可分支執行中的沙箱並保存、還原狀態[^site]
- **嵌入式 SDK**：提供 Rust、TypeScript/Node、Python、Go、Ruby SDK 與 CLI（`msb`）[^repo][^site]
- **密鑰保護**：真實憑證留在 host 端，沙箱內只取得佔位符，僅在許可的對外請求中替換[^blogcloud][^blogsec]
- **網路策略**：可為每個沙箱設定允許清單與 egress 控制[^site]
- **速度**：官方宣稱平均開機時間低於 100ms；v0.4 以 EROFS 加上 virtio-blk 取代 FUSE 檔案系統，官方稱幾何平均加速 47 倍[^site][^blogfs]

[^site]: Super Rad Company. (n.d.). microsandbox — open-source microVM sandboxes for AI agents and untrusted code. Retrieved 2026-12-20, from https://microsandbox.dev
[^hn]: Hacker News. (2025, May 30). Microsandbox: Virtual Machines that feel and perform like containers [Online discussion]. Retrieved 2026-12-20, from https://news.ycombinator.com/item?id=44135977
[^blogcloud]: Super Rad Company. (2026, November 24). Introducing microsandbox cloud. Retrieved 2026-12-20, from https://microsandbox.dev/blog/introducing-microsandbox-cloud
[^blogsec]: Super Rad Company. (2026, June 1). Protect API keys in AI agent sandboxes. Retrieved 2026-12-20, from https://microsandbox.dev/blog/sandboxes-that-lie-about-their-secrets
[^blogfs]: Super Rad Company. (2026, May 19). We made our filesystem 47× faster by deleting it. Retrieved 2026-12-20, from https://microsandbox.dev/blog/oci-filesystem-47x-faster

## 歷史沿革

專案最初並非以 microsandbox 為名。儲存庫最早可追溯至 2024-10-03 的首次提交，當時以「monocore」命名，內含 Monocore、Monovue、Monobase、Monofs 等子專案[^repo][^issues1]。前身 monocore v0.1.0 於 2024-12-03 發布，由 Stephen Akinyemi（`appcypher`）建立[^monocore]。後續將沙箱根檔案系統改寫為 monofs，再到 OCI 與 overlay 方案，最終在 v0.4 改採 block-backed VMDK+EROFS 架構[^blogfs]。

microsandbox v0.1.0 於 2025-05-20 發布，定位為「secure self-hosted sandboxes for AI agents」[^repo][^releases]。npm 套件 `microsandbox` 首次發佈日期為 2025-04-02[^npm]。專案曾在 `microsandbox/microsandbox` 組織下開發，後統一移至 `superradcompany/microsandbox`；`microsandbox` 組織描述現註明「Projects have moved to https://github.com/superradcompany」[^orgold]。

| 時間 | 事件 |
|---|---|
| 2024-10-03 | 儲存庫建立（初名 monocore） |
| 2024-12-03 | 前身 monocore v0.1.0 發布 |
| 2025-04-02 | npm 套件 `microsandbox` 首次發佈 |
| 2025-05-20 | microsandbox v0.1.0 首個公開發布 |
| 2025-05-30 | Hacker News 主討論串「Microsandbox: Virtual Machines that feel and perform like containers」402 分、186 則留言 |
| 2026-03-20 | v0.3.0 大幅重構（Go SDK、guest agent、OCI 拉取、網路堆疊等） |
| 2026-04-28 | v0.4.0：VMDK+EROFS 根檔案系統、密鑰注入、網路策略重設計 |
| 2026-06-27 | v0.6.0：新增 Windows（WHP）支援 |
| 2026-11-24 | microsandbox cloud 正式推出 |
| 2026-12-19 | 最新正式版 v0.8.7 |

[^issues1]: GitHub. (n.d.). Issue #1: feat: add subprojects. Retrieved 2026-12-20, from https://github.com/superradcompany/microsandbox/issues/1
[^monocore]: Akinyemi, S. (2024, December 3). monocore. Retrieved 2026-12-20, from https://github.com/appcypher/monocore
[^releases]: GitHub. (n.d.). Releases — superradcompany/microsandbox. Retrieved 2026-12-20, from https://github.com/superradcompany/microsandbox/releases
[^orgold]: GitHub. (n.d.). microsandbox organization profile. Retrieved 2026-12-20, from https://github.com/microsandbox

## 公司：Super Rad Company

Super Rad Company 為 microsandbox 的營運公司，GitHub 組織成立於 2023-09-23，公開描述為「Building secure primitives and infrastructure for the agentic era」[^org]。公司網站列出其使命為「as a small team, our purpose is to build tools for the agentic future focused on federation, isolation, and trust」，並將自身定位為建構「infrastructure for secured agentic computing」[^company]。產品線除了 microsandbox 之外，還包括 MCP 工具套件管理服務 `tool.store`（調查時網站無法連線）以及尚未公開的其他產品[^company]。

| 項目 | 內容 |
|---|---|
| 公司名稱 | Super Rad Company |
| 成立時間 | 2026 年（Y Combinator 頁面標示 Founded: 2026；LinkedIn 亦標示 2026） |
| 所在地 | 美國加州舊金山（LinkedIn 標示 San Francisco, CA） |
| 團隊規模 | 3 人（YC 頁面與 LinkedIn 同步顯示） |
| 產業分類 | Developer Tools、Open Source、Infrastructure |
| 加速器 | Y Combinator，批次 P27（Spring 2027） |
| YC 合作夥伴 | Grey Baker |
| 公司網站 | https://superrad.company |
| GitHub 組織 | https://github.com/superradcompany（42 個公開儲存庫、2 名公開成員） |

[^org]: GitHub. (n.d.). Super Rad Company [GitHub organization profile]. Retrieved 2026-12-20, from https://github.com/superradcompany
[^company]: Super Rad Company. (n.d.). Super Rad Company — building infrastructure for secured agentic computing. Retrieved 2026-12-20, from https://superrad.company/

### Y Combinator 與資金

- microsandbox.dev 頁尾顯示「Ybacked by y combinator(p27)」標誌[^site]。
- Y Combinator 公司頁面將 microsandbox（Super Rad Company）列為 P27，批次季節標示為 **Spring 2027**，狀態 Active，團隊 3 人，YC Partner 為 Grey Baker[^yc]。
- 依 Y Combinator 的批次命名慣例（W=Winter、X/P=Spring、S=Summer、F=Fall，後接年份後兩碼），P27 對應 Spring 2027，表定 2027 年 3 月至 6 月於舊金山進行[^ycapply]。報告撰寫當下（2026-12-20），該批次尚屬即將開始的階段。
- 截至目前，**找不到任何公開揭露的募資金額、估值或 Y Combinator 以外的投資機構**。Crunchbase 等資料庫無法取得；YC 公司頁面亦未列示 Funding 資訊[^yc]。可觀察到的營收模式為 2026-11-24 推出的雲端服務[^blogcloud]。

[^yc]: Y Combinator. (n.d.). microsandbox — Y Combinator company profile. Retrieved 2026-12-20, from https://www.ycombinator.com/companies/microsandbox
[^ycapply]: Y Combinator. (n.d.). Apply to Y Combinator — Spring 2027 Batch. Retrieved 2026-12-20, from https://www.ycombinator.com/apply

## 團隊

### Stephen Akinyemi（GitHub：`appcypher`）

- 共同創辦人與 microsandbox 主要作者，貢獻 608 次提交[^org][^contrib]。
- 位於奈及利亞拉哥斯（Lagos）[^appcypher]。
- 最早的動機來自在 2024 年建構一個 AI orchestrator 時，發現現有沙箱方案隔離不足且設定摩擦大；他在 Hacker News AMA 中表示「I didn't find any」符合需求的方案，「Too much friction setting up existing solutions」[^li][^hn]。
- 先前作品包括 `monocore`、`monofs`、`awesome-wasm-langs`（約 4.5k Star）、`awesome-mcp-servers`（約 5.9k Star）、`awesome-wasm-runtimes`（約 1.6k Star）等[^appcypher]。

### Tochukwu Nkemdilim（GitHub：`toksdotdev`，暱稱 toks）

- 共同創辦人，YC 頁面列為 Founder/CTO，貢獻 551 次提交[^yc][^contrib]。
- 位於加拿大多倫多[^toks]。
- YC 页面描述其經歷為「Previously built WARP at Cloudflare across millions of devices, where he led post-quantum encryption adoption」，專長低階系統與網路基礎設施[^yc][^li]。
- 開源作品包括 `wifi-rs`、`fproxy`、`bloom`、`ipceed`，並曾貢獻 `tokio-rs/mio`[^toks]。

### Sibasish Behera（GitHub：`TheRealSibasishBehera`）

- 第三位團隊成員，出現在官方部落格作者群，GitHub 顯示 38 次提交[^contrib][^company]。

[^contrib]: GitHub. (n.d.). Contributors — superradcompany/microsandbox. Retrieved 2026-12-20, from https://github.com/superradcompany/microsandbox/graphs/contributors
[^appcypher]: Akinyemi, S. (n.d.). Cypher Rants — personal website. Retrieved 2026-12-20, from https://appcypher.dev
[^li]: LinkedIn. (n.d.). microsandbox company profile. Retrieved 2026-12-20, from https://www.linkedin.com/company/microsandbox
[^toks]: GitHub. (n.d.). toksdotdev — GitHub profile. Retrieved 2026-12-20, from https://github.com/toksdotdev

## 商業模式與雲端服務

2026-11-24 推出 microsandbox cloud，讓本地使用的 SDK/CLI 透過設定兩個環境變數（`MSB_BACKEND=remote`、`MSB_API_KEY`）即可改用託管雲端，無需修改程式碼[^blogcloud][^pricing]。官方公布的方案如下[^pricing]：

| 方案 | 月費 | 說明 |
|---|---|---|
| Free Trial | $0 | 含 $10 一次性額度，最多 3 個運行中沙箱、2 vCPU / 1 GiB RAM、單次 1 小時 |
| Builder | $20/月 | 含 $20 使用額度，最多 1,000 個沙箱 |
| Teams | $200/月 | 含 $200 使用額度，最多 10,000 個沙箱 |
| Enterprise | 自訂 | BYOC 與客製化條款 |

用量計費：共享運算 4 vCPU / 8 GiB / 64 GB 沙箱約 $0.035/小時，專用效能層約 $0.22/小時；區塊儲存 $0.15/GiB-月[^pricing][^blogcloud]。官方表示，在同一規格比較下，其價格低於 E2B（$0.33/小時）與 Daytona（$0.33/小時）[^blogcloud]。

[^pricing]: Super Rad Company. (n.d.). Pricing — microsandbox cloud. Retrieved 2026-12-20, from https://microsandbox.dev/pricing

## 社群與採用情況

- **GitHub**：約 9,500 Star、579 fork、203 個 open issues（其中 1 個 help wanted）、88 個 open PR、1,759 commits[^repo]。主要提交集中在 `appcypher` 與 `toksdotdev` 兩人[^contrib]。
- **下載量**：官方於 2026-11-24 稱每週約 25 萬次下載；npm 統計 2026-12-12 至 2026-12-18 單週為 286,492 次，近一月 922,501 次[^blogcloud][^npm]。
- **Hacker News**：2025-05-30 主討論串獲 402 分、約 186 則留言，創作者在留言中回答架構問題；2026-05-19 的檔案系統技術文獲 63 分、38 則留言[^hn][^hnfs]。早期兩篇 Show HN（2025-05-22、2025-05-26）僅 3 至 4 分[^hn]。
- **討論意見**：Hacker News 上受肯定的點包括跨平台（相對 Firecracker 僅支援 Linux）、啟動快速、Docker 風格 UX 與 OCI 相容；主要疑慮包括專案尚新且未經安全稽核、VM escape 風險、Windows 早期支援未完成、網路功能待改善、安裝方式為 curl 管線到 shell 等[^hn]。創作者當時亦承認檔案系統 I/O 效能落後、網路尚非理想狀態、尚未經過稽核[^hn]。
- **使用與整合**：官方頁面列出 MiniMax（OpenAgentCore 後端）、Athena Intelligence（AWS 裸機上執行）、OpenWork、Wiren Board、AgentConnect、StarSling 等，並稱其為 Vercel 的 eve 框架的沙箱後端之一[^site][^blogcloud]。另有第三方專案如 Vitalik Buterin 的 `monkeybox` 建立於 microsandbox 之上[^hn][^toks]。
- **社群管道**：Discord（discord.gg/T95Y3XnEAK）、X（@superradcompany、@microsandbox）、Reddit（r/microsandbox）與 GitHub Issues[^site][^company]。調查期間 Reddit 與 Crunchbase 內容受存取限制（403 或無法擷取），未能取得進一步資料。

[^hnfs]: Hacker News. (2026, May 19). We made our filesystem 47× faster by deleting it [Online discussion]. Retrieved 2026-12-20, from https://news.ycombinator.com/item?id=48196831

## 時間線

```mermaid
timeline
    title microsandbox 與 Super Rad Company 時間線
    2023-09-23 : GitHub 組織 Super Rad Company 建立
    2024-10-03 : microsandbox 儲存庫建立（初名 monocore）
    2024-12-03 : 前身 monocore v0.1.0 發布
    2025-04-02 : npm 套件 microsandbox 首次發佈
    2025-05-20 : microsandbox v0.1.0 公開發布
    2025-05-30 : Hacker News 主討論串 402 分
    2026 : 公司成立（YC 標示 Founded 2026）
    2026-03-20 : v0.3.0 大幅重構
    2026-04-28 : v0.4.0 EROFS+VMDK 根檔案系統
    2026-06-27 : v0.6.0 新增 Windows 支援
    2026-11-24 : microsandbox cloud 推出
    2026-12-19 : v0.8.7 最新正式版
    2027 : YC P27（Spring 2027）批次
```

## 觀察與限制

1. **資料來源偏向官方**：團隊規模、YC 批次與產品功能多來自官網、GitHub 與 YC 頁面；獨立媒體報導極少，未能取得 Crunchbase 等融資資料庫的融資紀錄，因此「無公開募資資訊」應理解為「公開可查資料中未揭露」[^yc][^li]。
2. **日期與數字變動快**：Star 數、下載量、版本號與 open issues 皆為 2026-12-20 擷取之快照；Reddit 與部分新聞搜尋受存取限制[^repo][^npm]。
3. **YC 批次解讀**：YC 官方公司頁面標示 P27 為 Spring 2027；第三方彙整對 P27 季節說法不一，本報告以 YC 頁面為準[^yc]。
4. **安全成熟度**：Hacker News 討論中對「尚未稽核」與「VM escape 風險」的批評，反映的是 2025-05 當時狀態；後續版本是否有安全稽核，本次調查未找到公開文件說明[^hn]。
