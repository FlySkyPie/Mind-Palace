# Wi-Fi 的「5G」與電信業者的「5G」有什麼差異？

## 摘要

日常生活中常看到的兩個「5G」其實指涉完全不同的概念：

- **Wi-Fi 的「5G」**：正確寫法是 **5 GHz**，指的是無線電波的**頻率**（5 吉赫），屬地區域網路（WLAN）使用的頻段。
- **電信業者的「5G」**：全名是**第五代行動通訊技術**（5th Generation），指的是行動通訊技術的**世代標準**，由 3GPP 的 5G NR（New Radio）規範定義。

兩者名稱相似純屬巧合，無論制定組織、頻譜性質、涵蓋範圍、技術目標與使用場景都不同，且本質上是互補關係：Wi-Fi 負責室內近距離、5G 行動網路負責戶外廣域移動連線[^tp-link][^howtogeek]。

## 「G」的含義不同

| 項目 | Wi-Fi 的「5G」（5 GHz） | 電信業者的「5G」 |
|---|---|---|
| 「G」代表 | Gigahertz（吉赫，頻率單位） | Generation（第五代行動通訊） |
| 正式名稱 | 5 GHz 頻段 | 5G NR（第五代行動通訊技術） |
| 制定/管理組織 | IEEE（802.11 工作組）、Wi-Fi Alliance 認證 | 3GPP 標準、ITU IMT-2020 框架 |
| 頻譜性質 | 免授權頻譜（unlicensed，如 U-NII 頻段） | 需授權頻譜（licensed，由政府核配/拍賣） |
| 定位 | 室內/短距區域網路（WLAN） | 戶外/廣域蜂巢式行動網路（WAN） |

Wi-Fi 是基於 IEEE 802.11 系列標準的無線網路協定家族，最常使用 2.4 GHz 與 5 GHz 頻段，較新世代則加入 6 GHz；「5G」在路由器上其實只是「5 GHz」的簡寫，不是官方命名[^wikipedia-wifi][^howtogeek]。Wi-Fi Alliance 另有一套世代命名（Wi-Fi 4/5/6/6E/7），分別對應 IEEE 802.11n/ac/ax/be，這套命名也與行動網路的「5G」無關，只是名稱容易讓人混淆[^wi-fi-alliance][^tp-link]。

## 頻率與頻譜的差異

**Wi-Fi 的 5 GHz**：約 5.15–5.925 GHz 的免授權 U-NII 頻段，各國法規可用的通道與功率上限不一，部分通道還需動態頻率選擇（DFS）以避免干擾雷達[^wikipedia-wifi]。IEEE 802.11a 於 1999 年首次採用 5 GHz 頻段，後續 802.11n 才支援 2.4/5 GHz 雙頻，802.11ac（Wi-Fi 5）則只運作於 5 GHz[^ieee-wifi]。

**電信業者的 5G NR**：3GPP 定義了兩個主要頻率範圍[^wikipedia-5g-nr-bands]：
- **FR1**：410 MHz–7,125 MHz（低頻與中頻，例如常見的 n78 為 3.3–3.8 GHz、n41 為 2.5 GHz 附近）。
- **FR2**：24.25 GHz–71 GHz（毫米波 mmWave，例如 n258 約 26 GHz、n260 約 39 GHz）。

值得注意的是，5G 行動網路多數部署在**低於 5 GHz** 的頻段（如台灣常見的 3.5 GHz 中頻），並不在 Wi-Fi 的 5 GHz 頻段上；即使頻率範圍在數字上相近，兩者的頻譜分配與授權方式也完全不同[^wikipedia-5g-nr-bands][^wikipedia-5g]。

```mermaid
flowchart LR
  subgraph WiFi["Wi-Fi（IEEE 802.11，免授權頻譜）"]
    W24["2.4 GHz 頻段"]
    W5["5 GHz 頻段（俗稱 5G Wi-Fi）"]
    W6["6 GHz 頻段（Wi-Fi 6E/7）"]
  end
  subgraph Cell["電信 5G NR（3GPP，需授權頻譜）"]
    FR1["FR1：410 MHz–7.125 GHz（含 n78 3.5 GHz 等）"]
    FR2["FR2：24.25–71 GHz（毫米波）"]
  end
  WiFi -->|"室內短距、自建路由器"| LAN["區域網路 WLAN"]
  Cell -->|"戶外廣域、電信基地台"| WAN["行動廣域網路 WAN"]
```

## 技術與效能差異

- **標準來源**：Wi-Fi 來自 IEEE 802.11 系列；5G NR 由 3GPP Release 15（2017–2018 年）首次完整提出，為第一套完整的 5G 標準[^3gpp-rel15][^wikipedia-5g]。
- **目標效能**：ITU 的 IMT-2020 框架定義 5G 的理想峰值速率為下行 20 Gbit/s、上行 10 Gbit/s，並規劃 eMBB（增強行動寬頻）、URLLC（超可靠低延遲）、mMTC（巨量機器通訊）三大應用情境[^wikipedia-5g][^itu-imt2020]。
- **涵蓋範圍**：Wi-Fi 5 GHz 屬短距，室內穿透力較差、易受牆壁衰減；5G 則以基地台提供廣域涵蓋，低頻覆蓋可達數公里，毫米波則涵蓋較短、需密集部署小型基地台[^tp-link][^wikipedia-5g]。
- **實際速度與延遲**：Wi-Fi 通常在受控的室內環境能提供較穩定且高吞吐量的連線；5G 的實際速度則受地點、業者與網路負載影響較大，典型的空中介面延遲約 8–12 ms[^tp-link][^wikipedia-5g]。
- **使用場景**：Wi-Fi 多用於家庭、辦公室、場館等室內區域網路；5G 用於手機行動上網、車聯網、遠距控制、工業自動化等需要廣域涵蓋與移動性的場景[^tp-link][^wikipedia-5g]。

## 兩者的關係

5G 與 Wi-Fi 並非互相取代，而是分工互補：手機在戶外使用 5G 行動網路，回到室內或連上家用路由器時自動切換至 Wi-Fi；「5G 管戶外、Wi-Fi 管室內」是常見的設計分工[^tp-link]。因此，路由器標示的「5G」與電信方案標示的「5G」不能互相比較，若要比較速度或涵蓋，應確認比較對象是「5 GHz 頻段的 Wi-Fi 世代」還是「5G NR 行動網路」。

## 來源反思

本報告主要引用 IEEE、Wi-Fi Alliance、3GPP 與 ITU 等標準組織與官方頁面，以及 Wikipedia 彙整的技術規格；廠商（如 TP-Link）與科技媒體（如 How-To Geek）的說明用於釐清消費者常見的命名混淆。需注意 Wikipedia 與廠商文章可能隨時間更新，實際速率與延遲數字會因頻段、裝置、環境與法規而異，引用時應以標準組織規範與當地法規為準。

[^tp-link]: TP-Link Editorial Group. (2026, September 7). 5G vs. Wi-Fi: What's the difference and do you need both? Retrieved 2026-12-20, from https://www.tp-link.com/us/blog/2754/5g-vs-wi-fi-what-s-the-difference-and-do-you-need-both-/

[^howtogeek]: How-To Geek. (2020, January 3). What's the difference between 5G and 5GHz Wi-Fi? Retrieved 2026-12-20, from https://www.howtogeek.com/398620/whats-the-difference-between-5g-and-5ghz-wi-fi/

[^wikipedia-wifi]: Wikipedia. (n.d.). Wi-Fi. Retrieved 2026-12-20, from https://en.wikipedia.org/wiki/Wi-Fi

[^wikipedia-5g]: Wikipedia. (n.d.). 5G. Retrieved 2026-12-20, from https://en.wikipedia.org/wiki/5G

[^wikipedia-5g-nr-bands]: Wikipedia. (n.d.). 5G NR frequency bands. Retrieved 2026-12-20, from https://en.wikipedia.org/wiki/5G_NR_frequency_bands

[^wi-fi-alliance]: Wi-Fi Alliance. (n.d.). Discover Wi-Fi. Retrieved 2026-12-20, from https://www.wi-fi.org/discover-wi-fi

[^ieee-wifi]: IEEE Standards Association. (2023, May 16). The evolution of Wi-Fi technology and standards. Retrieved 2026-12-20, from https://standards.ieee.org/beyond-standards/the-evolution-of-wi-fi-technology-and-standards/

[^3gpp-rel15]: 3GPP. (2019, April 26). Release 15. Retrieved 2026-12-20, from https://www.3gpp.org/specifications-technologies/releases/release-15

[^itu-imt2020]: International Telecommunication Union. (n.d.). IMT-2020 (a.k.a. "5G"). Retrieved 2026-12-20, from https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2020/Pages/default.aspx
