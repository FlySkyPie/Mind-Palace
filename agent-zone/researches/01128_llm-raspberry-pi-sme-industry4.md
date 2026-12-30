# AI（LLM）時代的中小製造業低成本工業 4.0：樹莓派等開放生態系是否已有先例？

- 報告編號：01128
- 撰寫日期：2026-12-29
- 語言：繁體中文（zh_TW）

## 一、先講結論

**嚴格意義上的「單一具名先例」目前不存在；但由三條證據線拼起來的「臨近先例」已相當清楚。**

若把條件定義為「具名中小製造業 × 樹莓派（或同級開放硬體）× 在產線上實際使用 LLM × 完整工業 4.0（IIoT、MES、SCADA 串接）」，截至 2026 年底，公開可查的資料裡**找不到**一個已投產、可獨立驗證的完整案例。最接近的日本 eftax 客戶（新城製作所、ノチダ、カネエム工業）已在產線大量部署樹莓派，但把「邊緣 LLM」列為**計畫中**而非已上線[^eftax-fabscene]；已出貨的邊緣 LLM 工業產品（BLIIoT BL460 + OpenClaw、Arduino VENTUNO Q）則**沒有具名的最終導入企業**[^bliiot-bl460][^ventuno-intro]。

但以下三件事確實已經發生，而且足以回答「有沒有先例」這個問題：

1. **「用樹莓派低價做工業 4.0」本身早已是先例，而且不需要 LLM。** 英國劍橋大學 IfM 的 *Digital Manufacturing on a Shoestring* 計畫，用樹莓派＋開源軟體（Python、MQTT、Grafana、LibreOffice Base）幫數百家中小製造業部署了溫度、電力、工單追蹤等方案，單案硬體成本低於 £250–£700[^shoestring-kemdent][^shoestring-buchanan][^shoestring-about]。日本 eftax 則用樹莓派改造大阪町工場的沖床，把原本估價 1,000 萬日圓以上的自動化壓到「每台數萬日圓」[^eftax-nochida][^eftax-fabscene]。
2. **「LLM 讓非工程師自己做出車間系統」已有具名或半具名的真實案例。** 日本一位「程式設計零經驗」的町工場員工用 ChatGPT 整理規格、Claude 實作，做出了自家工廠的製程管理系統[^note-machiko]；另一位沒有程式經驗的維護工程師用生成式 AI 寫 Python，把樹莓派 4 變成 QR 讀碼器替代品，花費約 5 萬日圓取代 50 萬日圓的停產設備[^itwin-rpi]。這是「LLM 省下的不是硬體錢，而是軟體與人力錢」的最直接證據。
3. **「LLM 接上工業資料」的技術工具鏈在 2025–2026 已成熟且部分是開源的**：Node-RED 透過 MCP 把 OPC UA／Modbus／MQTT 包成工具給 LLM 呼叫[^flowfuse-mcp]、開源的 `opcua-mcp` 伺服器[^opcua-mcp]、Litmus 的開源 MCP Server[^litmus-mcp]、HighByte 的工業 MCP 服務[^highbyte-mcp]，以及學術上在消費級硬體以 Ollama 跑 7B 等級模型查詢 MES 資料的原型[^pharmabatch]。**但這些多半還在示範、PoC 或大企業場景，不是中小工廠的投產紀錄。**

換句話說：**「便宜」發生在 OT 資料層（樹莓派＋開源 IIoT），「LLM」目前發生在工具層（寫程式、查資料、產報表）；兩者相加的低成本完整工業 4.0，還在從「示範」走向「投產」的路上。** 對台灣中小製造業的實務意義是：這條路可行、風險低、已有大量可複製零件；但若期待「買一台樹莓派加 LLM 就等於工業 4.0」，會嚴重低估 OT 現場的接線、感測、權限與安全成本。

---

## 二、背景：為什麼工業 4.0 對中小製造業特別難

工業 4.0 在大型企業是「整合專案」，在中小企業卻是「生存門檻」。文獻一致指出，中小製造業導入工業 4.0 的首要障礙是**高額初始投資**、**缺乏專業知識與人力**、以及**整合複雜度**[^masood-2020]。這也是為什麼「低成本、可階段性、低風險」的替代路徑——先用便宜硬體取得可見成效，再逐步往上疊——在過去十年成為一條獨立的研究與實務路線。

```mermaid
flowchart TB
    subgraph L1["傳統工業 4.0 堆疊（大企業）"]
        A1["商用 PLC / SCADA / MES 授權"]
        A2["系統整合商專案"]
        A3["工業電腦與閘道器"]
        A1 --> A2 --> A3
    end
    subgraph L2["低成本開放堆疊（中小企業）"]
        B1["樹莓派 / RevPi / reTerminal / Arduino"]
        B2["開源：Python、Node-RED、MQTT、Grafana、OPC UA"]
        B3["既有機台（沖床、射出機、老舊設備）"]
        B3 --> B1 --> B2
    end
    subgraph L3["LLM 層（2024 之後新增）"]
        C1["用 LLM 寫程式 / 規格化需求"]
        C2["邊緣 LLM 或雲端 LLM 助手"]
        C3["MCP 把 OPC UA / MQTT / MES 變成 LLM 工具"]
        C2 --> C3
        C1 --> B2
    end
    L2 --> L3
```

上圖是整份報告的分析框架：**第一層昂貴且重；第二層已經被證明可行且便宜；第三層才剛出現，而且不是取代第二層，而是疊在第二層上減少「寫程式、接資料、查資料」的人力。**

---

## 三、先例線一：不需要 LLM 的「樹莓派 + 開源 = 低成本工業 4.0」（已成熟）

### 3.1 英國劍橋大學 IfM：Digital Manufacturing on a Shoestring

這是目前規模最大、文件最完整的公開計畫。起於 2016 年 Duncan McFarlane 教授的構想、2018 年獲 EPSRC 補助啟動，核心主張是讓缺乏預算與人力的中小企業用**現成低價零件**分階段數位化；官方統計累積接觸 800 家企業、完成 450 次工業部署、整理出 59 個數位方案領域，並提供六個「入門方案」（工單位置追蹤、電力監控、報廢監控、停機監控、空氣品質、溫度監控）[^shoestring-about]。

具體案例：

- **Kemdent（英國 Swindon，牙材製造）**：在蠟製程產線上部署溫度監控，硬體為 1 台樹莓派 4、3 台樹莓派 Zero、紅外線感測器，加上開源 Grafana 儀表板與 Python／MQTT，**總成本低於 £250**，找出最佳冷卻溫度後降低不良率，並推廣到 4 條產線，後續再加做 OEE[^shoestring-kemdent]。
- **Buchanan Orthotics（英國 Glasgow，客製足部矯具）**：跨單一場地部署工單追蹤，**3 台樹莓派＋12 台條碼掃描器，低於 £700**，減少主管找工單的時間，並為每年 3,000 多張訂單建立資料基礎[^shoestring-buchanan]。
- 其他：Denchi Group（電池）、Snug Homes（模組化住宅，用 LibreOffice Base 做品質問題追蹤）、Element Engineering、PIL Membranes、Howard Park Wines、Shelter Brewing 等，多為「電力監控」與「工單追蹤」兩個入門方案[^shoestring-about]。

這個計畫在 2023 年 12 月起由 IfM Engage 商業化，成為 Shoestring Digital Manufacturing，並衍生年度學術工作坊 **LoDiSA**（Low-Cost Digital Solutions for Industrial Automation，2025 年有 21 國、131 位作者）[^shoestring-about][^shoestring-lodisa]。**值得注意的是：LoDiSA 2025 設有「AI for affordable solutions」主題，Shoestring 也在 2026 年 1–2 月與 Made Smarter、Cambridge Kinetics 合辦「AI Integration and You」工作坊；但官方核心工具箱裡目前仍未見自帶的 LLM 元件**[^shoestring-lodisa][^shoestring-about]。這正好說明：連最成熟的低成本工業 4.0 計畫，都還把 LLM 當成「下一步」而不是「現有組件」。

### 3.2 日本：eftax 與大阪町工場群

大阪的 IoT 系統整合商 eftax 與八尾市的金屬加工聚落合作，做出了一系列「樹莓派改造老機台」的案例：

- **株式会社ノチダ（大阪府八尾市／滋賀縣野洲市，沖床與焊接金屬零件）**：在約 25 台沖床上安裝樹莓派＋自製 I/O 板，即時量測循環時間、條碼掃描、油潤提醒、箱數管理，取代紙本與人工登錄。原本用既有手法做沖床自動化「估價超過 1,000 萬日圓」，改用樹莓派後「每台數萬日圓」可實現。專案期間約 1.5 年[^eftax-nochida][^eftax-fabscene]。
- **カネエム工業（大阪府八尾市，牛仔釦、鉚釘、雞眼）**：用 Seeed Studio reTerminal（樹莓派運算模組工業終端）＋ PyTorch 影像辨識＋自製「金字塔攝影箱」，把電鍍顏色變成 CIELAB 量化數據，解決與供應商之間「這個顏色對不對」的爭議，並讓新員工不必依賴老師傅的目視經驗[^eftax-kanem][^eftax-fabscene]。
- **新城製作所（螺栓與螺帽）**：部署 **61 台 reTerminal DM**（工業級樹莓派終端），以 5G USB 將設備運轉狀態、沖程數、產量送到雲端並用 Grafana 視覺化；這是日本公開記錄中規模最大的樹莓派工業部署之一[^eftax-fabscene]。

eftax 工程師小林正夫（在 FabScene 2026-04-08 的訪談中）明確表示：**目前正計畫在邊緣部署本地 LLM，用來跨越外籍勞工的語言障礙，並朝「ERP 至 MES、SCADA、PLC 一氣呵成串接」邁進**[^eftax-fabscene]。這句話是整份報告最重要的定錨點之一：**在亞洲最領先的樹莓派中小工廠案例裡，LLM 是 2026 年的「計畫」，不是已完成的「先例」。**

### 3.3 德國／歐洲：工業樹莓派的商業化與一個具體「省錢」案例

- **KUNBUS GmbH（德國 Ostfildern）的 Revolution Pi（RevPi）**：以樹莓派 Compute Module（CM4／CM4S／CM5）為基礎的 DIN 導軌工業電腦與軟 PLC，硬體與軟體皆開源，支援 IEC 61131-2、Node-RED、Python、CODESYS、Modbus、MQTT、OPC UA；已有超過 1,000 台部署在汽車產線與工具機上，基本型號約 €200–300[^kunbus-revpi][^automationworld-revpi]。
- **reichelt 雜誌 2025 年 9 月報導的德國汽車廠「合婚線」（Hochzeitsanlage）案例**：原本每年要付 €261,847 的專有扭力起子閘道器授權與維護費（內含軟體授權 €163,215 與外派人力 €98,632），改用 **4 台工業樹莓派**（2 台線上、2 台熱備援）接收 40 支不同廠牌無線扭力起子資料，一次性投入 €11,067（硬體 €4,978＋內部程式 €6,089），之後每年僅 €3,653 維運費，並在三班制下**連續 3.5 年無故障運轉**[^reichelt-smartfactory]。這是「樹莓派在嚴苛工業環境取代商用系統」最硬的公開經濟性證據——但它靠的是**程式由自家 IT 撰寫**，沒有使用 LLM，且該公司並非中小企業。
- **reichelt 2022 年對 500 家德國工業企業的調查**：74% 已在運作中使用開發板（樹莓派、ODROID、BeagleBone 等）；**9 人以下小企業的使用率甚至最高（83%）**；32% 用於 AI 應用或邊緣資料處理、32% 用於機器人[^reichelt-survey]。這說明「樹莓派進工業」在德國已是常態，不是奇聞。
- **HCP Sense GmbH（德國 Darmstadt）**：以樹莓派為核心的軸承阻抗感測電子單元，把標準軸承變成可監測的「感測軸承」，用演算法判斷潤滑、負載與損傷狀態，屬於邊緣 ML 的預測維護應用[^hcpsense]；客戶包含 Sumitomo Drive Technologies、EWD、MIBA 等[^hcpsense-practice]。

### 3.4 學術界：低成本視覺檢測的「鞋帶方法」已發表在同行評審期刊

- 奧克蘭大學（紐西蘭）2024 年發表於 *Machines*：用樹莓派相機、3D 列印件與電腦視覺，對大型鈑金機殼做 360 度品質檢測，作者明確以「成本、風險、複雜度」三大中小企業障礙為設計出發點[^sun-machines]。
- 巴西 Paulista University 2025 年發表於 *Algorithms*：在 **Raspberry Pi 500** 上跑 YOLOv8 Nano，檢測汽車用擠出尼龍管或符合性，精度 0.932、mAP@0.5 達 0.938、平均推論約 470 ms[^okano-algorithms]。
- 義大利 2022 年 *Applied Sciences*：以約 600 美元的 Zerynth 4ZeroBox（工業邊緣裝置）替一家 40 人、年營業額 500 萬歐元的義大利中小企業（TSI）改造液壓拉床，6 天完成開發安裝、僅停機 1 天，實現即時監控與預測維護[^vukovic-applsc]。

```mermaid
flowchart LR
    M["既有老舊機台<br/>沖床 / 射出機 / 拉床"] --> S["感測：<br/>電流勾錶、紅外線<br/>條碼掃描、相機、阻抗"]
    S --> P["樹莓派 / reTerminal DM<br/>Orin 級或 MCU 邊緣"]
    P --> SW["開源堆疊：<br/>Python · MQTT · Grafana<br/>Node-RED · OPC UA · SQLite"]
    SW --> D["現場儀表板 / 雲端<br/>（Grafana Cloud 等）"]
    SW -.-> X["2026 以後：<br/>LLM / MCP 查詢層"]
```

---

## 四、先例線二：LLM 時代真正新增的東西——「用 LLM 蓋系統」

這一條線的價值最容易被低估：**LLM 對中小製造業最大的降本，不是替機器做預測，而是把「寫程式與規格化」這件原本要外包或請工程師的事，交回給懂現場的人。** 工業 4.0 成本數位化的關鍵往往不是感測器（幾百元），而是「為了那顆感測器寫的程式與系統」。LLM 直接壓縮了這一塊。

### 4.1 日本：零程式經驗的町工場員工自己做出製程管理系統

2026 年 11 月 23 日，一位署名「hyakkin」的町工場員工在 note 發文，標題翻譯是「程式設計零經驗的町工場員工，把 ChatGPT 用進工作以後學到的事」。文中描述他**沒有任何程式背景**，用 ChatGPT 諮詢並整理需求規格、用 Claude 做實作、用 Gemini 學習，做出了自家工場的**製程管理系統**[^note-machiko]。這不是大型企業的 Copilot，也不是學術原型，而是**現場的人自己迭代出來的內部系統**——在「有沒有中小製造業用低成本工具做工業 4.0」這個問題上，這是最貼近「先例」的一類證據。

### 4.2 日本：不寫程式的維護工程師用 AI 做出 QR 讀碼器替代品

i-twin 公司的專欄在 2026 年 11 月 12 日分享：一台已停產的 QR 讀碼器系統更換報價超過 50 萬日圓，維護工程師改用 **樹莓派 4＋USB 相機＋PLC（LAN 通訊）**，花費約 **5 萬日圓**（約 1/10）達成同樣功能；重點是他「沒有程式經驗」，靠 ChatGPT／Copilot 寫出 Python，並先用一個月與人工並行驗證再全面切換。文章中特別強調「從寫程式開始準備，容易有抵抗感，所以先從免費 AI 開始諮詢」這樣的心態門檻降低[^itwin-rpi]。

### 4.3 歐美：機械工程師用 ChatGPT 產出內部工具

IEEE Spectrum 2025 年 4 月報導各種「vibe coding」案例，其中 Gripple（工業線材連接／張力系統製造商）的機械工程師 Prasad Naik 在完全沒有軟體工程背景下，用 ChatGPT 建出內部網頁應用程式[^ieee-vibecoding]。這代表：**「懂製程的人 + LLM」正在取代「懂製程的人 + 外包資訊公司」**。在中小企業資源稀缺的脈絡下，這個趨勢的實質意義，比模型跑分大得多。

### 4.4 觀察：LLM4PLC 等學術研究仍是「研究」，不是中小企業實務

學術界最早把 LLM 用在工業控制的是 ABB 的 PLC/DCS 控制邏輯生成研究（2023）與 UC Irvine 的 LLM4PLC（2024，76 星）等[^llm4plc]。但 2026 年的實測文章（如 ACC Automation 用真實 CLICK PLC 測試）指出：LLM 生成的 PLC 程式「看起來合理、但會踩到接線陷阱」，需要人工編譯、審查、單元測試三道閘門[^llm4plc-caveat]。**這對中小企業的警訊是：LLM 可以幫你寫，但不能幫你保證安全。**

---

## 五、先例線三：LLM 接上工業資料的工具鏈（2025–2026 爆發，但多為示範或大企業）

### 5.1 開源／低價堆疊

| 方案 | 性質 | 與樹莓派／低價硬體關係 | 公開狀態 |
|---|---|---|---|
| **Node-RED + MCP 節點**（`node-red-contrib-mcp`，約 16 星） | 開源 | Node-RED 本來就常跑在樹莓派／工業閘道器上；可把 OPC UA、Modbus、MQTT 流程包成 MCP 工具給 LLM 呼叫[^flowfuse-mcp][^nodered-mcp] | 工具成熟，實務案例多為示範 |
| **`opcua-mcp`**（Rust，Apache 2.0，2026-07 發布 crates.io） | 開源 | 任何跑得動 OPC UA 的邊緣裝置皆可用；讓 Claude／Cline 等 MCP 用戶端即時讀寫 OPC UA 標籤[^opcua-mcp] | 新專案，尚無大規模實證 |
| **Litmus MCP Server** | 廠商開源 | 暴露 Litmus Edge 的裝置、標籤、歷史、模型操作；Litmus 另發文教如何在工業邊緣跑 LLM／SLM（3B 約 3GB、7B 8-bit 約 8GB）[^litmus-mcp][^litmus-llm-edge] | 商業平台附屬；客戶為大型製造商 |
| **FlowFuse（Node-RED 商業版）＋ MCP／ONNX 節點** | 商業開源混合 | 從約 30 美元/月起，讓 Node-RED 流程接 LLM、部署自訓模型[^flowfuse-mcp] | 2025–2026 連番發佈，示範為主 |
| **劍橋 Shoestring + AI 工作坊** | 研究／社群 | 底層全是樹莓派＋開源 | 計畫階段，無 LLM 元件[^shoestring-lodisa] |

### 5.2 商業「工業 Copilot」：價格與定位幾乎都不對中小企業胃口

- **Siemens Industrial Copilot → Eigen Engineering Agent**（2026-04 漢諾威展）：可規劃、寫 PLC 程式、配置 HMI，已在 19 國 100 多家企業試點（ANDRITZ Metals、CASMT、Prism Systems 等具名）[^siemens-eigen]。屬於 Xcelerator 企業方案，未公開定價，對象是使用 TIA Portal 的既有客戶。
- **Beckhoff TwinCAT Chat**、**Phoenix Contact Industrial Copilot**、**Inductive Automation Ignition 2027 Catalyst**（含 MCP server/client、AI chat 元件、human-in-the-loop 核准；2026-11 Beta）[^ignition-catalyst]、**Tulip AI Copilot**、**Augury**、**Senseye** 等，皆為訂閱或授權制，公開定價多為「洽詢」或按介面數計價[^tulip][^augury]。
- 換言之，**商業 LLM 工業助手目前的設計對象是「已有 PLC／MES 基礎設施」的企業**；對於連資料都還沒開始收集的中小工廠，門檻仍然偏高。這正是開源堆疊（Node-RED＋MCP＋Ollama）被中小企業注意的原因。

### 5.3 邊緣 LLM 硬體：產品已出貨，但「誰在用」沒有具名

- **BLIIoT BL460**（Raspberry Pi CM5 工業閘道器，最高 16GB RAM／64GB ROM，-20 至 85°C，DIN 導軌）整合 **OpenClaw** 開源 AI 代理，宣稱可自然語言驅動程式生成、即時故障診斷、預測維護、能源最佳化，並支援 Modbus／OPC UA／MQTT[^bliiot-bl460]。這是目前找到最接近「樹莓派＋LLM 工業助手」的**出貨產品＋官方案例**，但案例是廠商自述、未具名終端客戶，且無獨立第三方驗證。
- **Arduino VENTUNO Q**（Qualcomm Dragonwing IQ8＋STM32H5，40 TOPS NPU，可離線跑 Qwen 3 4B／Gemma 4 等本地 LLM，含 ROS 2、CAN-FD），2026-03 發表、9 月出貨、10 月公布官方價 **299 美元**，官方示範包含「產線視覺檢測」與「代理式 AI 推理助手」[^ventuno-intro][^ventuno-price][^ventuno-docs]。同樣是**平台**，沒有具名中小工廠導入案例。
- **Edge Impulse × Arduino VENTUNO Q 的輸送帶振動異常＋代理式維修協調示範**（2026-08-28）：用單板跑 Edge Impulse 振動異常模型＋MQTT Unified Namespace（ISA-95 階層）＋**3 個本地 LLM 代理（Qwen3 4B）** 分別做故障分級、開維護窗、重排生產，全程不需雲端[^edgeimpulse-conveyor]。這是 2026 年「邊緣 LLM 進入工廠」最完整的公開參考架構，但它是**示範設計（reference design）**，不是投產紀錄。
- **Raspberry Pi AI HAT+ 2**（Hailo-10H，8GB 記憶體，2026-01 上市，約 130 美元）看似為邊緣 LLM 而生，但 Jeff Geerling 的獨立測試指出**在 LLM 推論上比 Pi 5 的 CPU 還慢**（例如 Llama 3.2 1B 約 10–15 tok/s vs CPU 約 20 tok/s），且只支援 Hailo 模型庫的少數模型；若目標是 LLM，**Pi 5 16GB 加散熱與 NVMe 反而更便宜、更快、更彈性**[^geerling-aihat2]。Pi 5 8GB 跑 Ollama 的實測：1B–4B 模型約 2–22 tok/s，整機含散熱與 SSD 約 130–210 美元，耗電 5–12W[^pi-llm-edge]。
- **PharmaBatchDB AI**（2026 預印本）：在消費級硬體用 Ollama 跑 Qwen 2.5 Coder 7B、Llama 3.1 8B、Mistral 7B、Meditron 7B，對製藥 MES／Batch／CIP 資料庫做自然語言轉 SQL 查詢，結論是「全本地、符合 GxP 的 NLQ 在消費級硬體上可行，但仍需人工監督」[^pharmabatch]。**這是「低成本硬體＋本地 LLM 查 MES」在學術上最直接的可行性證據**，也點出了中小企業真正需要的不是聊天機器人，而是「用講話的就查得到生產資料」。

---

## 六、直接回答：先例到底有沒有？

```mermaid
flowchart TB
    Q["問題：具名中小製造業<br/>投產中的 樹莓派 + LLM + 工業4.0？"] --> A{"四個條件同時成立？"}
    A -->|"否"| N["公開資料中 0 個可獨立驗證案例"]
    N --> C1["臨近1：樹莓派+開源 IIoT 已投產<br/>（劍橋 Shoestring、eftax 新城/ノチダ、RevPi 案例）"]
    N --> C2["臨近2：LLM 用於建系統已發生<br/>（町工場社員、i-twin、Gripple 工程師）"]
    N --> C3["臨近3：邊緣 LLM 工業產品已出貨<br/>但無具名中小客戶（BLIIoT、VENTUNO Q、參考設計）"]
```

把條件拆開檢驗：

| 條件 | 是否已有先例 | 代表證據 |
|---|---|---|
| 中小製造業 × 低成本樹莓派工業 4.0 | **有，且已規模化** | 劍橋 Shoestring（450 次部署；Kemdent <£250、Buchanan <£700）[^shoestring-about][^shoestring-kemdent][^shoestring-buchanan]；eftax ノチダ（每台數萬日圓取代 1,000 萬日圓方案）[^eftax-nochida] |
| 樹莓派 × AI（非生成式）在產線 | **有，且同行評審** | カネエム工業 reTerminal＋PyTorch 色彩辨識[^eftax-kanem]；*Machines* 2024 樹莓派品質檢測[^sun-machines]；*Algorithms* 2025 Pi 500 YOLOv8[^okano-algorithms] |
| 小型工廠用 LLM 解決自家資訊需求 | **有，但為個人經驗分享** | 町工場員工用 ChatGPT／Claude 做出製程管理系統[^note-machiko]；維護工程師用 AI 寫樹莓派 QR 讀碼器[^itwin-rpi] |
| 產線上的「邊緣 LLM 助手」 | **只有產品與示範，無具名投產** | BLIIoT BL460 + OpenClaw[^bliiot-bl460]；Arduino VENTUNO Q[^ventuno-intro]；Edge Impulse 三代理輸送帶示範[^edgeimpulse-conveyor] |
| LLM 直接接 OPC UA／MES 查生產資料 | **技術已存在、學術可行、大企業商用品上市；中小企業投產未見** | `opcua-mcp`[^opcua-mcp]、Litmus MCP[^litmus-mcp]、HighByte MCP[^highbyte-mcp]、Ignition Catalyst[^ignition-catalyst]、PharmaBatchDB[^pharmabatch] |
| 「完整工業 4.0」＋ LLM 成本已算得出來 | **尚未，但經濟性可外推** | 樹莓派方案 €11,067 一次性取代 €261,847/年[^reichelt-smartfactory]；Pi 5 整機約 US$130–210[^pi-llm-edge] |

**所以最誠實的答案是：**

> 有「樹莓派低價做工業 4.0」的成功先例（而且早於 LLM 時代）；有「LLM 幫小型工廠自己蓋系統」的真實案例；有「樹莓派＋LLM 的工業產品與參考架構」；但截至 2026 年底，**尚未出現一個公開、具名、已投產、四條件齊備的「中小製造業樹莓派＋LLM 工業 4.0 標竿案例」**。這個空白本身很可能是「時間問題」而非「技術不可能」——因為三條線上的所有零件都已經具備，且日本 eftax 已公開表示 2026 年要把邊緣 LLM 帶進他們那批樹莓派工廠[^eftax-fabscene]。

---

## 七、成本對照：到底「便宜」到什麼程度？

以下數字皆來自公開來源，僅供量級參考（不同國家、年份、匯率與計價範圍不一）：

| 項目 | 傳統商用路線 | 低成本開放路線 | 倍數 | 來源 |
|---|---|---|---|---|
| 德國汽車廠扭力起子閘道器（40 支起子） | €261,847/年（授權＋外派人力） | €11,067 一次性＋€3,653/年（4 台 RevPi） | 約 23 倍/年 | [^reichelt-smartfactory] |
| 日本沖床自動化（單台） | 1,000 萬日圓以上 | 數萬日圓/台（樹莓派＋自製 I/O） | 約 50–100 倍 | [^eftax-fabscene] |
| 日本 QR 讀碼器系統 | 50 萬日圓（停產設備） | 約 5 萬日圓（Pi 4＋相機＋AI 寫的 Python） | 約 10 倍 | [^itwin-rpi] |
| 英國牙材產線溫度監控 | 商用系統通常數千英鎊起 | 低於 £250（1×Pi 4＋3×Pi Zero＋紅外線＋Grafana） | 數十至百倍 | [^shoestring-kemdent] |
| 英國矯具廠工單追蹤 | 商用 MES 授權高 | 低於 £700（3×Pi＋12 掃描器） | 數十至百倍 | [^shoestring-buchanan] |
| 印度電子廠視覺檢測 | > US$200,000 | US$45,000（Pi 4 8GB＋工業相機，產能 2,400→8,000 板/日，不良回報 -84%，8 個月回本） | 約 4–5 倍 | [^thinkrobotics] |
| 邊緣 LLM 硬體（不含感測與現場服務） | 工業 AI 閘道器數千美元 | Pi 5 8GB 整機約 US$130–210；16GB 約 US$172–212；VENTUNO Q 299 美元 | 10 倍級 | [^pi-llm-edge][^ventuno-price] |

**重要提醒（批判性反思）：**

1. **上表只算硬體與授權，沒算「人」。** 劍橋 Shoestring 的部署背後有大學團隊、工作坊與 450 次實作經驗；eftax 買的是整合商服務；i-twin 案例的 ¥50,000 是「工程師自己下班時間用 AI 寫程式」的結果。**開放堆疊真正的成本在「整合工」與「正確的感測設計」，樹莓派本身只是零頭。**
2. **投產可靠性不是只有價格。** 德國汽車廠的 3.5 年三班制無故障運轉之所以可貴，是因為「由自家 IT 寫程式、有熱備援、有 DMZ 與 SQL 叢集」[^reichelt-smartfactory]；一般中小企業若把樹莓派插在機台上就當成 SCADA，斷線、SD 卡損壞、電源干擾都是明知的坑（工業級 RevPi／reTerminal DM 之所以存在，正是為了補這些坑）[^kunbus-revpi][^eftax-fabscene]。
3. **廠商案例要打折看。** Edge Impulse、BLIIoT、Arduino、FlowFuse、Litmus 的「案例研究」本質是行銷素材；其中很多是「參考設計」或「匿名客戶」。本報告已盡量區分「投產（production）」「示範（demo/reference design）」「產品規格（spec）」三種等級，讀者引用時務必保留這個區別[^edgeimpulse-conveyor][^bliiot-bl460][^ventuno-intro]。
4. **匿名案例無法獨立驗證。** 日本 SMRJ J-Net21 有兩則匿名金屬加工廠用樹莓派做生產監控與老機台電流改裝的案例[^smrj-jnet21]，日本 Panasonic 的「10 萬日圓 IoT 套件」也提到某工廠設備稼動率由 60% 升到 80%[^panasonic-10man]，但這些都是廠商或機構自述、未具名，證據力介於「有用」與「無法重現」之間。

---

## 八、如果要自己走這條路：一份務實的分階段架構

```mermaid
flowchart LR
    subgraph P0["第 0 階：先取得資料（不需 LLM）"]
        S1["老機台加電流勾錶 / 計數器 / 紅外線"] --> G1["樹莓派或 RevPi<br/>程式讀感測"]
        G1 --> Q1["MQTT / SQLite<br/>Grafana 儀表板"]
    end
    subgraph P1["第 1 階：用 LLM 幫你做第 0 階"]
        L1["把需求丟給 ChatGPT / Claude<br/>產生 Python、Node-RED 流程"]
        L1 --> R1["人工審查與並行驗證<br/>（先跑 1 個月再切）"]
    end
    subgraph P2["第 2 階：接上既有系統"]
        O1["OPC UA / Modbus / MES API"] --> M1["MCP 工具化<br/>（node-red-contrib-mcp 或 opcua-mcp）"]
    end
    subgraph P3["第 3 階：LLM 助手"]
        E1["本地 Ollama（Qwen 3B/4B）或雲端 LLM"] --> E2["自然語言查生產資料<br/>產報表 / 故障診斷建議"]
        E2 --> H1["強制 human-in-the-loop<br/>只讀預設、寫入需核准"]
    end
    P0 --> P1 --> P2 --> P3
```

具體建議：

1. **先買一棵樹莓派 5（8GB 或 16GB）＋散熱＋NVMe，不要先買 AI HAT+ 2 來跑 LLM**，依 Jeff Geerling 的實測，CPU 跑本地 LLM 反而更快更便宜[^geerling-aihat2][^pi-llm-edge]。若要做視覺檢測且不想自己搞，AI HAT+（13／26 TOPS）在視覺上仍划算。
2. **先從「一個痛點、一顆感測器、一個儀表板」開始**，複用劍橋 Shoestring 的六個入門方案（工單追蹤、電力監控、報廢、停機、空氣品質、溫度），這些都有公開文件可抄[^shoestring-about]。
3. **LLM 第一個用途選「寫程式與規格」，不是「接管機器」**：i-twin 的 QR 讀碼器案例（AI 寫 Python、人工並行一個月、小額硬體）是最低風險、最高投報率的起手式[^itwin-rpi]。
4. **若不要碰 PLC**：只讀取（電流、振動、鏡頭、計數脈衝）就不需要改控制邏輯，這是絕大多數低成本案例的安全做法；連「由電流勾錶判斷稼動狀態」都能用在 30 年老機台[^smrj-jnet21]。
5. **要接 PLC／SCADA 時，先做 MCP 的唯讀層**：`opcua-mcp` 或 Litmus MCP Server 都預設或設計成唯讀優先、權限分層與稽核紀錄[^opcua-mcp][^litmus-mcp]；不要把寫入權限給 LLM，也不要讓 LLM 直接連到生產網路，務必經過 DMZ 與防火牆（德國案例就是走 DMZ＋SQL 叢集）[^reichelt-smartfactory]。
6. **驗證 LLM 相關資料時預留人工審查**：學術實測顯示 LLM 產出的 PLC 程式會有「看起來合理但接線錯誤」的情形[^llm4plc-caveat]，PharmaBatchDB 也強調本地 NLQ 仍需人為監督[^pharmabatch]。
7. **資安與網路隔離是底限**：把樹莓派接上網際網路前，至少要改預設密碼、關掉不必要服務、用 VPN 或內部網路、定期備份 SD 卡映像；若對外開放，參考 MCP 伺服器的 RBAC 設計[^flowfuse-mcp]。

---

## 九、台灣（及華語圈）脈絡：補助多、案例少

在台灣，政府對中小企業數位轉型的補助管道非常多：經濟部中小及新創企業署的「中小微企業多元振興發展計畫」、產發署「雲市集工業館」提供每家 5 萬至 15 萬元雲端／AI 方案補助、SBIR 最高可達 1,600 萬元、「產創條例 10-1」對智慧機械與 AI 投資提供 5%／3% 投資抵減；官方並公布 2026 年製造業 AI 採用率由 2024 年的 12.3% 升到 38.5%，累計輔導超過 1.5 萬家企業[^taiwan-moea-ai][^taiwan-sme-white]。**但本研究在公開資料中，沒有找到台灣具名中小製造業以「樹莓派＋LLM＋開源」做工業 4.0 的具體案例**；台灣的公開案例集中在「AI 視覺檢測」（如巴甌科技服務面板與車廠）、「AI 節能」（如詠鋐智能協助太古可口可樂）等方案商模式，而非自建開放堆疊[^taiwan-moea-ai][^taiwan-sme-white]。相對地，日本的町工場社群與 eftax 模式（地方聚落＋整合商＋樹莓派）以及劍橋 Shoestring 模式（大學＋工作坊＋可複製組塊），是目前華語圈最值得抄的兩個組織形式。

---

## 十、資料來源批判與限制

- **時間範圍**：本報告資料以 2023–2026 年為主；由於 2025–2026 年 LLM 工業應用每月都在變動，結論有明顯的「截至 2026 年底」時效性。
- **來源等級**：一級來源為同行評審期刊（*Applied Sciences*、*Machines*、*Algorithms*、*Computers*）、arXiv 預印本與官方統計；二級來源為劍橋大學 Shoestring 官網與 SMRJ J-Net21；三級來源為廠商部落格／案例研究（Edge Impulse、BLIIoT、Arduino、FlowFuse、Litmus、HighByte）與個人經驗部落格（note、Qiita）。**本報告對三級來源僅採用其可交叉驗證的部分，並在文中標明其為廠商自述或示範。**
- **語言與地區偏誤**：日文與德文來源揭示了許多英文媒體未報導的細節（eftax 案例、reichelt 汽車廠案例）；反之，中國、韓國、台灣的具體家名案例在公開網路上稀少，可能與企業不願公開資訊有關，不能據此推論「當地沒有發生」。
- **未能查證者**：部分搜尋結果未能取得原始頁面（如部分德國／日本關鍵字遭搜尋引擎限流），本報告未把任何未取得原始來源的說法當作成立事實；「BLIIoT BL460 + OpenClaw 為唯一已投產案例」這項判斷也僅限於本次搜尋範圍，不應視為窮盡性的否定。
- **否定性結論的強度**：本報告所說的「找不到具名投產案例」，是「在公開網路可檢索範圍內未找到」，不是「確定不存在」。企業內部的 LLM 助手試點大多不會公開，這種沉默偏差（publication bias）本身就要列入考量。

---

## 十一、總結

1. **低成本開放硬體做工業 4.0 的先例，多到可以出論文集與年度工作坊**[^shoestring-about][^shoestring-lodisa]；核心公式是「樹莓派／工業樹莓派＋開源軟體＋既有機台改造＋先做單一痛點」。
2. **LLM 時代真正新增的，是壓低「把想法變成程式」的成本**：零程式經驗的町工場員工能自建製程管理系統、維護工程師能用 AI 寫出 5 萬日圓的 QR 讀碼器替代品[^note-machiko][^itwin-rpi]。
3. **但四條件齊備（具名中小製造業 × 樹莓派 × 在產線用 LLM × 工業 4.0）的公開投產先例，截至 2026 年底仍屬空白**；最接近的是日本 eftax 客戶群（樹莓派已大量投產、邊緣 LLM 計畫中）[^eftax-fabscene] 與 BLIIoT／Arduino 的「產品＋示範」[^bliiot-bl460][^ventuno-intro]。
4. **技術零件已齊**：本地 LLM 可在 Pi 5 以 2–22 tok/s 執行[^pi-llm-edge]、MCP 已能把 OPC UA／MQTT／MES 變成 LLM 工具[^opcua-mcp][^flowfuse-mcp]、學術上已在消費級硬體驗證 NL→SQL 查 MES 可行[^pharmabatch]。
5. **接下來最可能先出現的標竿案例**：不是「LLM 控制工廠」，而是「LLM 幫現場人員寫出第一個資料儀表板／查詢介面」，然後再接上 MCP 唯讀層——這也正是成本最低、失敗風險最小、最適合台灣中小製造業複製的路徑[^itwin-rpi][^opcua-mcp]。

---

[^masood-2020]: Masood, T., & Sonntag, P. (2020). Industry 4.0: Adoption challenges and benefits for SMEs. *Computers in Industry*, *121*, 103286. https://doi.org/10.1016/j.compind.2020.103286

[^shoestring-about]: Digital Manufacturing on a Shoestring. (n.d.). *About us*. Retrieved 2026-12-29, from https://digitalshoestring.net/about-us-2/

[^shoestring-kemdent]: Digital Manufacturing on a Shoestring. (n.d.). *Case study: Kemdent*. Retrieved 2026-12-29, from https://digitalshoestring.net/case-studies/case-study-kemdent/

[^shoestring-buchanan]: Digital Manufacturing on a Shoestring. (n.d.). *Case study: Buchanan Orthotics*. Retrieved 2026-12-29, from https://digitalshoestring.net/case-studies/case-study-buchanan-orthotics/

[^shoestring-lodisa]: Digital Manufacturing on a Shoestring. (2025-09). *LoDiSA 2025*. Retrieved 2026-12-29, from https://digitalshoestring.net/lodisa-2025/

[^eftax-nochida]: eftax. (2023-01-20). *株式会社ノチダ IoT生産管理システム導入事例*. https://eftax.co.jp/case-studies/iot-nochida/

[^eftax-kanem]: eftax. (n.d.). *カネエム工業株式会社 AI画像認識・IoT導入事例*. Retrieved 2026-12-29, from https://eftax.co.jp/case-studies/ai-iot-kanem/

[^eftax-fabscene]: FabScene. (2026-04-08). *ラズパイで工場IoT、eftaxの挑戦 — 新城製作所61台のreTerminal DMから見えるもの*. https://fabscene.com/new/pr/raspberry-pi-factory-iot-eftax/

[^reichelt-smartfactory]: *Smart Factory mit Entwicklerboards*. (2025-09). reichelt magazin. https://www.reichelt.de/magazin/fachbeitraege/smart-factory-mit-entwicklerboards/

[^reichelt-survey]: *Entwicklerboards laufen Industriecomputern den Rang ab*. (2022). reichelt magazin. https://www.reichelt.de/magazin/studien/entwicklerboards-laufen-industriecomputern-den-rang-ab/

[^kunbus-revpi]: KUNBUS GmbH. (n.d.). *Revolution Pi — offener Industrie-PC auf Raspberry-Pi-Basis*. Retrieved 2026-12-29, from https://www.pi4industry.com/en/products/revpi/

[^automationworld-revpi]: *Open-source industrial PC*. (2023-12-20). Automation World. https://www.automationworld.com/control/article/33016568/open-source-industrial-pc

[^hcpsense]: HCP Sense GmbH. (n.d.). *Technik — Sensorlager auf Raspberry-Pi-Basis*. Retrieved 2026-12-29, from https://www.hcp-sense.com/technik/

[^hcpsense-practice]: HCP Sense GmbH. (n.d.). *Praxisberichte*. Retrieved 2026-12-29, from https://www.hcp-sense.com/produkte/praxisberichte/

[^sun-machines]: Sun, H., Teo, W.-T., Wong, K., Dong, B., Polzer, J., & Xu, X. (2024). Automating quality control on a shoestring: A portable, low-cost inspection system for SMEs. *Machines*, *12*(12), 904. https://doi.org/10.3390/machines12120904

[^okano-algorithms]: Okano, M. T., Lopes, W. A. C., Ruggero, S. M., Vendrametto, O., & Fernandes, J. C. L. (2025). YOLOv8-based visual conformity detection on Raspberry Pi 500 for automotive extruded polyamide tubes. *Algorithms*, *18*(8), 510. https://doi.org/10.3390/a18080510

[^vukovic-applsc]: Vuković, M., Jorg, O., Hosseinifard, M., & Fantoni, G. (2022). Low-cost digitalization through scalable IIoT prototypes. *Applied Sciences*, *12*(17), 8571. https://doi.org/10.3390/app12178571

[^note-machiko]: プログラミング未経験の町工場社員が、ChatGPTを仕事に取り入れて分かったこと. (2026-11-23). note. https://note.com/great_sloth8392/n/nf6b0d5757dba

[^itwin-rpi]: *ラズパイで製造業の現場課題を解決！QRリーダー代替から始める低コストIoT*. (2026-11-12). i-twin. https://i-twin.co.jp/column/articles/raspberry-pi-manufacturing

[^ieee-vibecoding]: Engineers are using AI to code based on vibes. (2025-04-08). *IEEE Spectrum*. https://spectrum.ieee.org/vibe-coding

[^llm4plc]: Fakih, M., Dharmaji, D., Moghaddas, N., Quiros Araya, M., Ogundare, O., & Al Faruque, M. A. (2024). *LLM4PLC: Harnessing large language models for verifiable programming of PLCs in industrial control systems* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2401.05443

[^llm4plc-caveat]: *Can AI actually write PLC code? I put it to the test*. (n.d.). ACC Automation. Retrieved 2026-12-29, from https://accautomation.ca/can-ai-actually-write-plc-code-i-put-it-to-the-test/

[^flowfuse-mcp]: FlowFuse. (2025-11-12). *FlowFuse + LLM + MCP = text driven operations*. https://flowfuse.com/blog/2025/11/flowfuse+llm+mcp-equals-text-driven-operations/

[^nodered-mcp]: TobiasLante. (n.d.). *node-red-contrib-mcp*. GitHub. Retrieved 2026-12-29, from https://github.com/TobiasLante/node-red-contrib-mcp

[^opcua-mcp]: fieldworks-build. (2026-07-21). *opcua-mcp* (Version 1.2.0) [Computer software]. crates.io. https://crates.io/crates/opcua-mcp

[^litmus-mcp]: Litmus. (n.d.). *Litmus MCP Server*. Retrieved 2026-12-29, from https://litmus.io/litmus-mcp-server

[^litmus-llm-edge]: Litmus. (2026-11-05). *How to run LLMs and SLMs at the industrial edge*. https://litmus.io/blog/llm-and-slm-at-the-industrial-edge

[^highbyte-mcp]: HighByte. (2026-03-12). *The 100x problem: Why agents redefine your factory data infrastructure*. https://www.highbyte.com/blog/the-100x-problem-why-agents-redefine-your-factory-data-infrastructure

[^siemens-eigen]: Siemens. (2026-04-20). *Siemens brings AI to the physical world with Eigen Engineering Agent* [Press release]. https://press.siemens.com/global/en/pressrelease/siemens-brings-ai-physical-world-eigen-engineering-agent

[^ignition-catalyst]: Inductive Automation. (2026-11). *Ignition Catalyst: Our safety-first approach to AI in Ignition 2027*. https://inductiveautomation.com/blog/ignition-catalyst-our-safetyfirst-approach-to-ai-in-ignition-2027

[^tulip]: Tulip. (n.d.). *Tulip AI*. Retrieved 2026-12-29, from https://www.tulip.co/ai/

[^augury]: Augury. (n.d.). *Augury Industrial AI Workforce*. Retrieved 2026-12-29, from https://www.augury.com/

[^bliiot-bl460]: BLIIoT. (2026-02-06). *BL460 Raspberry Pi edge AI gateway, integrated with OpenClaw, brings an industrial intelligent assistant*. https://bliiot.com/cases-detail/bl460-raspberry-pi-edge-ai-gateway,-integrated-with-openclaw,-brings-an-industrial-intelligent-assistant

[^ventuno-intro]: Arduino. (2026-03-16). *Introducing Arduino VENTUNO Q: Your new AI, robotics and actuation platform*. https://blog.arduino.cc/2026/03/16/introducing-arduino-ventuno-q-your-new-ai-robotics-and-actuation-platform/

[^ventuno-price]: Arduino. (2026-10-19). *A letter to our community: VENTUNO Q reaches its official price*. https://blog.arduino.cc/2026/10/19/a-letter-to-our-community-ventuno-q-reaches-its-official-price/

[^ventuno-docs]: Arduino. (n.d.). *VENTUNO Q local AI assistant*. Retrieved 2026-12-29, from https://docs.arduino.cc/tutorials/ventuno-q/local-ai-assistant

[^edgeimpulse-conveyor]: Edge Impulse. (2026-08-28). *From vibration to repair: An edge agentic AI conveyor with Edge Impulse UNS and Arduino VENTUNO Q*. https://www.edgeimpulse.com/blog/from-vibration-to-repair-an-edge-agentic-ai-conveyor-with-edge-impulse-uns-and-arduino-ventuno-q

[^geerling-aihat2]: Geerling, J. (2026-01). *Raspberry Pi's new AI HAT adds 8GB of RAM for local LLMs*. https://www.jeffgeerling.com/blog/2026/raspberry-pi-ai-hat-2/

[^pi-llm-edge]: *LLM on Raspberry Pi 5: Embedded local AI guide*. (2026-08). bestllmfor. https://bestllmfor.com/guide/llm-local-raspberry-pi-edge/

[^pharmabatch]: Bhetwal, A., Bastakoti, S., Acharya, S., Gupta, A., & Bhandari, S. (2026). *PharmaBatchDB AI: Local LLM natural language querying over manufacturing execution data* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2606.01338

[^thinkrobotics]: Sarraf, G. (2025-10-24). *Automating quality control with Raspberry Pi: A complete factory transformation*. ThinkRobotics. https://thinkrobotics.com/blogs/case-studies/automating-quality-control-with-raspberry-pi-a-complete-factory-transformation

[^smrj-jnet21]: 中小企業基盤整備機構. (n.d.). *J-Net21 — ラズパイによる生産管理・設備IoTの事例*. Retrieved 2026-12-29, from https://j-net21.smrj.go.jp/solution/qa/systems/Q1329.html

[^panasonic-10man]: Panasonic. (n.d.). *10万円IoTキットで設備稼働率を改善した中小製造業の事例*. Retrieved 2026-12-29, from https://connect.panasonic.com/jp-ja/gemba/article/00178971

[^taiwan-moea-ai]: 經濟部. (2026-11-24). *單一窗口輔導中小企業 AI 應用，製造業 AI 採用率由 12.3% 提升至 38.5%* [新聞稿]. https://www.moea.gov.tw/Mns/populace/news/News.aspx?kind=1&menu_id=40&news_id=124671

[^taiwan-sme-white]: 經濟部. (2026-12-29). *《2026 中小企業白皮書》發布* [新聞稿]. https://www.moea.gov.tw/Mns/populace/news/News.aspx?kind=1&menu_id=40&news_id=124969
