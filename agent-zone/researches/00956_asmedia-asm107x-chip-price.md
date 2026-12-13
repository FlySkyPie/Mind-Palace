# ASMedia ASM107x 系列 USB Hub 控制晶片價格與成本調查

## 摘要

本報告調查 ASMedia（祥碩科技）ASM107x 系列 USB Hub 控制晶片的市場價格與取得成本。經多方比對，**ASM107x 為 ASMedia 的 USB 3.x 5Gbps Hub 控制器系列，於 USB-IF 認證文件中以「ASM1074 / ASM1075 / ASM1076 / ASM1078」之家族形式並列**[^usbif]。然而，**公開市場上實際可查到現貨與報價者僅有 ASM1074（及其變體 ASM1074L）**；其餘型號未列於 ASMedia 現行公開產品頁，亦查無公開價格[^asmedia-list][^octopart][^findchips-family]。ASM1074 的實際單顆取得成本約落在 **US$1.50 至 US$3.70** 之間，視數量、通路與地區而定：中國內地批發市場（1688、Taobao）最低約 ¥5.5（約 US$0.82），國際授權外獨立通路（Utsource、Win Source、IC-Components）約 US$1.55 至 US$3.69，零售單顆（AliExpress）約 US$3.33 起[^utsource][^winsource][^iccomponents][^1688][^taobao][^aliexpress]。

本報告僅針對「晶片本身的市場價格」進行調查，並非 ASMedia 官方之建議售價（ASMedia 為 IC 設計公司，通常不對外公開零售定價，而是透過代理商與客戶議價）。

---

## 一、ASM107x 系列簡介

ASMedia（祥碩科技）為台灣的 IC 設計公司，其 USB Hub 控制晶片廣泛應用於外接硬碟盒、USB 集線器、擴充底座（dock）與主機板 USB 擴充方案。ASM107x 為 USB 3.x Hub 控制器系列[^asmedia-official]。

以本系列中最常見的 **ASM1074** 為例，其規格如下[^asmedia-official]：

- **功能**：4 下游埠（downstream）USB3.2 Gen1 Hub 控制器，內建 ASMedia 自研 SuperSpeed USB3.0 與 USB2.0 PHY，最高 5Gbps。
- **埠數**：1 個上游埠（Upstream，支援 SuperSpeed / High-Speed / Full-Speed）＋ 4 個下游埠（支援 SuperSpeed / High-Speed / Full-Speed / Low-Speed）。
- **封裝**：QFN 88L（10 × 10 mm²），Green Package、符合 RoHS。
- **USB 規格**：符合 USB 3.0 Revision 1.0、USB Attached SCSI Protocol（UASP）Revision 1.0、Multiple Transaction Translator（MTT）。
- **充電功能**：支援 Battery Charge Rev 1.2、Dedicated Charge Port（DCP）。
- **其他**：內建 8-bit RISC 微處理器、支援 SPI Flash / I²C EEPROM 客製韌體、內建 5V 轉 3.3V 線性穩壓器、自供電與匯流排供電。

**關於 ASM107x 系列範圍的釐清**：ASM107x 為 ASMedia 的 USB 3.0 Hub 控制器家族，於 USB-IF 認證文件中以「ASM1074 / ASM1075 / ASM1076 / ASM1078」四個料號並列，型號中的數字推測對應不同下游埠數配置（ASM1074 為 4 埠已確認，其餘型號之埠數未經官方證實）[^usbif]。惟 ASMedia 現行公開產品清單中，5Gbps 世代僅列出 **ASM1074**（4 埠），其後世代另有 10Gbps 的 **ASM2074**（4 埠）、20Gbps 的 **ASM3074 / ASM3074C**[^asmedia-list]。因此 **ASM1075、ASM1076、ASM1078 未列於 ASMedia 現行公開產品頁**，在 Findchips、Octopart、Oneyac 等聚合平台與授權通路（Digi-Key、Mouser、LCSC）亦查無現貨與公開價格；其官方規格文件可能僅透過 USB-IF 會員入口或私下銷售通路流通[^findchips-family][^octopart][^oneyac][^lcsc]。

此外，ASM1074 另有一變體 **ASM1074L**（封裝為 QFN-64），IC-Components 報價約 US$1.84（1+，現貨 18,732 顆）[^iccomponents-l]。

ASM1074 的實際應用可見於 SiFive HiFive Unmatched 開發板之 USB Hub 控制器，以及 LinksTek PCIE-U305A / PCIE-U304C 等 USB 3.0 PCIe 擴充卡[^uboot][^amazon-asm1074]。

---

## 二、價格彙整（以 ASM1074 / ASM1074L 為主）

### 2.1 國際獨立通路（美元計價）

| 通路 | 單價（USD） | 數量級距 | 現貨 | 來源 |
|---|---|---|---|---|
| **Utsource** | $2.03（1+）／$1.94（50+）／$1.70（100+） | 1 顆起 | 銷量 114,313 | [^utsource] |
| **Utsource（PLUS 會員價）** | $1.83（1+）／$1.75（50+）／$1.53（100+） | 1 顆起 | — | [^utsource] |
| **Win Source Electronics**（透過 Findchips） | $3.69（14+）／$3.03（33+）／$2.94（52+）／$2.84（71+）／$2.75（92+）／$2.46（122+） | 14 顆起 | 約 32,000 顆 | [^winsource] |
| **IC-Components** | $1.5547（1+） | 1 顆起 | 9,649 顆 | [^iccomponents] |
| **AliExpress（零售）** | 約 $3.33 起（單顆）；多顆包裝 $7.99–$15.98 | 1 顆起 | 現貨 | [^aliexpress] |

### 2.2 中國內地通路（人民幣計價，匯率約 1 USD ≈ 6.67 CNY）

| 通路 | 單價（CNY） | 約合 USD | 數量級距 | 來源 |
|---|---|---|---|---|
| **1688（深圳市友裕電子貿易行）** | ¥5.50 | 約 $0.82 | 5 顆起 | [^1688] |
| **Taobao（亞生數碼1號店）** | ¥10.00 | 約 $1.37 | 1 顆起 | [^taobao] |
| **Taobao（深圳市傑順芯電子）** | ¥7.00 | 約 $1.05 | 1 顆起 | [^taobao2] |
| **1688（深圳市華芝傑電子）** | ¥9.00 | 約 $1.35 | 1 顆起 | [^1688] |
| **1688（深圳市億泰芯科技）** | ¥10.00 | 約 $1.50 | 1 顆起 | [^1688] |
| **Baidu B2B（分級報價）** | ¥18.00 → ¥16.50 → ¥15.00 | $2.70 → $2.47 → $2.25 | 10 → 100 → 2,600 顆 | [^baidu-b2b] |
| **1688（高達微深圳科技）** | ¥13.80 | 約 $2.07 | 1,000 顆起 | [^1688] |

### 2.3 其他通路

| 通路 | 狀態 | 來源 |
|---|---|---|
| **Lisleapex（台灣）** | 現貨 4,817 顆，需詢價（RFQ） | [^lisleapex] |
| **Ariat-Tech（台灣）** | 現貨 9,849 顆，需詢價（RFQ） | [^ariat] |
| **ETEI.com** | 現貨 29,047 顆，需詢價（RFQ） | [^etei] |
| **LCSC / JLCPCB** | 查無此料號，無法作為基礎零件下單 | [^lcsc] |
| **Octopart** | 查無此料號（僅比對到無關電阻） | [^octopart] |
| **Oneyac（唯樣商城）** | 自營現貨查無此料號 | [^oneyac] |

```mermaid
xychart-beta
    title "ASM1074 各通路單顆價格比較（USD，數量 1+）"
    x-axis ["1688(友裕)", "Taobao(傑順芯)", "1688(華芝傑)", "Taobao(亞生)", "IC-Components", "Utsource(PLUS)", "AliExpress", "Win Source(14+)"]
    y-axis "單價 USD" 0 --> 4
    bar [0.82, 1.05, 1.35, 1.37, 1.55, 1.83, 3.33, 3.69]
```

上圖以數量 1+（或該通路最低起訂對應）之單顆價格繪製，僅呈現各通路相對量級；實際價格隨數量、匯率與時間變動。

---

## 三、成本級距歸納

綜合以上報價，ASM1074 的取得成本可歸納為三種情境：

1. **大批量 / 中國內地批發**：約 **US$0.82–US$1.50**／顆（¥5.5–¥10），適合生產製造，但通常需透過中國內地賣家、多為現貨拆盤貨（翻新或散裝風險需自行評估）。
2. **中小批量 / 國際獨立通路**：約 **US$1.55–US$3.69**／顆，起訂量低至 1 顆，適合打樣與小量維修。
3. **零售單顆 / 消費端**：約 **US$3.33** 起，含國際運費後更高。

> **重要提醒**：上述低價通路（尤其 1688、Taobao、AliExpress 上的散裝 IC）無法保證為原廠全新正品，可能為拆機、翻新或來路不明之料件；對量產或可靠性要求高的應用，應透過 ASMedia 授權代理商（如 Arrow、Avnet、Future Electronics 等）取得報價與正品保證[^findchips-family]。ASMedia 官方並未對外公布 ASM1074 的建議售價[^asmedia-official]。

**應用場景**：ASM1074 較常見於 PCIe 擴充卡與嵌入式方案（例如 LinksTek PCIE-U305A / PCIE-U304C 等 USB 3.0 擴充卡），而非 Anker、Sabrent、Plugable、Orico 等品牌的獨立消費級 USB Hub 產品；其逐埠電源切換與過電流保護特性適合擴充卡與嵌入式應用[^amazon-asm1074]。

---

## 四、來源與方法論反思

- **資料來源性質**：本報告價格主要來自電子零件聚合平台（Findchips）、獨立現貨通路（Utsource、Win Source、IC-Components）與中國內地 B2B/B2C 平台（1688、Taobao、Baidu）。這些通路的報價多為「現貨拆盤貨」而非原廠正式代理價，且隨庫存與時間波動，僅能反映特定時點之市場行情。
- **可信度落差**：中國內地平台之單價變異極大（同一型號自 ¥5.5 至 ¥21 皆有），難以判斷貨源與品質；國際獨立通路（Utsource、Win Source）報價較一致，但仍非授權通路。
- **查無型號的推論**：ASM107x 家族中的 ASM1074 / ASM1075 / ASM1076 / ASM1078 曾於 USB-IF 認證文件中並列，但 ASMedia 現行公開產品清單與主要聚合平台僅見 ASM1074。除 ASM1074 外之型號未取得可信之公開報價，故本報告不臆測其價格[^usbif][^asmedia-list][^findchips-family][^octopart]。
- **匯率假設**：人民幣換算採 2026-12-13 前後之參考匯率 1 USD ≈ 6.67 CNY，實際換算依交易時點而異[^fx]。

---

## 參考文獻

[^asmedia-official]: ASMedia Technology Inc. (n.d.). ASM1074 USB3.2 Gen1 4-Port Hub Controller. Retrieved 2026-12-13, from https://www.asmedia.com.tw/product/3EeyQa9SXazjBHPB/1C8Yq95SX9YT1zy8.html

[^asmedia-list]: ASMedia Technology Inc. (n.d.). USB Controller Products List (ASM1074 / ASM2074 / ASM3074 / ASM3074C). Retrieved 2026-12-13, from https://www.asmedia.com.tw/products-list/d8cyq6FXzaUH8XJa.html

[^usbif]: USB Implementers Forum. (n.d.). USB 3.0 Hub Controller Family (ASM1074, ASM1075, ASM1076, ASM1078) — certification listing. Retrieved 2026-12-13, from https://www.usb.org (USB-IF certified product database; family listing behind member portal)

[^uboot]: U-Boot (Xilinx u-boot-xlnx). (n.d.). SiFive HiFive Unmatched USB hub (ASM1074) initialization reference. Retrieved 2026-12-13, from https://github.com/Xilinx/u-boot-xlnx

[^iccomponents-l]: IC-Components. (n.d.). ASM1074L (US$1.8373, 1+ qty, stock 18,732). Retrieved 2026-12-13, from https://www.ic-components.com/products/Laird-Thermal-Systems/ASM1074L.jsp

[^amazon-asm1074]: Amazon. (n.d.). Search results for "ASM1074" (LinksTek PCIE-U305A / PCIE-U304C). Retrieved 2026-12-13, from https://www.amazon.com/s?k=ASM1074&i=electronics

[^findchips-family]: Findchips. (n.d.). ASM1074 / ASM1075 / ASM1076 / ASM1078 search results. Retrieved 2026-12-13, from https://www.findchips.com/search/asm1074

[^winsource]: Findchips. (n.d.). ASM1074 — Win Source Electronics pricing ($2.4622–$3.6932). Retrieved 2026-12-13, from https://www.findchips.com/search/asm1074

[^utsource]: Utsource. (n.d.). ASM1074 pricing (US$2.03465/1+, US$1.94216/50+, US$1.69554/100+). Retrieved 2026-12-13, from https://www.utsource.net/itm/p/9505506.html

[^iccomponents]: IC-Components. (n.d.). ASM1074 (US$1.5547, 1+ qty). Retrieved 2026-12-13, from https://www.ic-components.com/products/Laird-Thermal-Systems/ASM1074.jsp

[^aliexpress]: AliExpress. (n.d.). New Original ASM1074/ASM1074L ASMEDIA QFN88 (US$3.33). Retrieved 2026-12-13, from https://www.aliexpress.com/item/1005003104287554.html

[^1688]: 1688.com. (n.d.). ASM1074 批發報價彙整（¥5.5–¥18.52）. Retrieved 2026-12-13, from https://www.1688.com/chanpin/-61736D31303734.html

[^taobao]: 亞生數碼1號店. (n.d.). ASM1074/ASM1074L（¥10.00）. Retrieved 2026-12-13, from https://www.taobao.com/list/item/d1pOWG0vckhaQlVyQkQ2RldSa1ZjZz09.htm

[^taobao2]: 深圳市傑順芯電子. (n.d.). ASM1074 貼片 QFN-88（¥7.00）. Retrieved 2026-12-13, from https://world.taobao.com/item/N0NueDNGaXpyWmJDUGVKS2VtUHVQdz09.htm

[^baidu-b2b]: 百度愛採購. (n.d.). ASM1074 QFN88 分級報價（¥18/¥16.5/¥15）. Retrieved 2026-12-13, from https://b2b.baidu.com/land?id=b29a49727c69045d83468a1a8efc45a910

[^lisleapex]: Lisleapex. (n.d.). ASM1074 (stock 4,817, RFQ). Retrieved 2026-12-13, from https://www.lisleapex.com.tw/product-asm1074

[^ariat]: Ariat-Tech. (n.d.). ASM1074 (stock 9,849, RFQ). Retrieved 2026-12-13, from https://www.ariat-tech.com/parts/ASM1074

[^etei]: ETEI.com. (n.d.). ASM1074 (stock 29,047, RFQ). Retrieved 2026-12-13, from https://www.etei.com/product/asm1074

[^lcsc]: LCSC. (n.d.). ASM1074 search (no results). Retrieved 2026-12-13, from https://www.lcsc.com/search?q=ASM1074

[^octopart]: Octopart. (n.d.). ASM1074 search (no matching results). Retrieved 2026-12-13, from https://octopart.com/search?q=ASM1074

[^oneyac]: Oneyac. (n.d.). ASM1074 search (no results). Retrieved 2026-12-13, from https://www.oneyac.com/search?keyword=ASM1074

[^fx]: ExchangeRateTool. (n.d.). USD/CNY historical rate (1 USD = 6.6737 CNY, 2026-12-12). Retrieved 2026-12-13, from https://exchangeratetool.com/historical/usd-cny
