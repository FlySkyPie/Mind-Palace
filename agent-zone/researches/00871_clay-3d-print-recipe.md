# 黏土／陶土 3D 列印配方彙整

## 摘要

本報告彙整目前公開可查的「黏土／陶土 3D 列印」材料配方，涵蓋三個層面：(1) 直接墨水書寫（Direct Ink Writing, DIW／robocasting）的學術級配方與流變目標；(2) 市售黏土擠出機製造商（WASP、StoneFlower）的實務建議；(3) 自造者（maker）常用的簡易調配法。核心結論是：此類列印沒有單一「標準配方」，而是由**含水量**、**固含量**、**解凝劑（deflocculant）**、**黏結劑（binder）**與**塑化劑（plasticizer）** 五個變數共同決定，且必須落在特定的流變視窗（rheological window）內才可列印。

## 1. 背景：黏土 3D 列印是什麼

黏土／陶土 3D 列印屬於「材料擠出」家族，常見術語有：

- **DIW（Direct Ink Writing，直接墨水書寫）**：以氣壓或活塞將高固含量的膏狀墨水（ink）經由針頭擠出，逐層堆疊。學術文獻多以此稱之[^diw-review]。
- **LDM（Liquid Deposition Modeling）**：WASP 公司對此製程的商業名稱，以螺旋送料（auger／screw）擠出[^wasp-ldm]。
- **Robocasting（機器澆鑄）**：與 DIW 高度重疊，特指陶瓷膏體的擠出成形[^diw-review]。

其材料本質是「膏狀黏土（clay paste）」或「黏土糰（clay dough）」，介於可流動的泥漿（slip）與可捏塑的陶土之間。列印完成後的胚體需經乾燥與窯燒（sintering／firing）才能獲得最終強度[^wu2024]。

## 2. 基礎組成與含水量

### 2.1 兩種起點

| 起始材料 | 建議含水量 | 說明 |
|---|---|---|
| 乾黏土粉（dry clay powder） | 水：粉 ≈ **1 : 2.2 ~ 1 : 2.5**（約 29–31 wt% 水） | 半脂（semi-fat）黏土效果最佳[^reprap] |
| 已含水分之袋裝濕黏土 | 額外添加 **5–15 wt%** 的水 | 欲達「捏塑用黏土再軟一點」的稠度[^stoneflower] |

RepRap 社群文件指出，從粉末起始時，陶器土（earthenware）約為水 1：粉 2.2，瓷土（porcelain）約為水 1：粉 2.5，並建議以約 4–5 bar（60–70 psi）擠出[^reprap]。

### 2.2 含水量的物理意義

含水量是**首要控制變數**：水太少會在噴嘴阻塞，水太多則成品會塌陷（slumping）。不同黏土系統的可列印視窗寬窄不同。以純高嶺土（kaolinite）為例，Boyer 等人測得的最佳列印視窗為 **24.5–26 wt%** 水，低於 23 wt% 過於乾硬、高於 27 wt% 過於流動而無法維持形狀[^boyer2021]。Jonathan Keep 對多種黏土的量測則顯示，可用於擠出列印的總含水量多落在 **20–28 wt%** 區間[^keep-clay]。

## 3. 具體配方

### 3.1 瓷土膏 + 檸檬酸鈉（最完整的學術配方）

Wu 等人（2024）針對龍泉弟窯瓷土提出一套配料，並以檸檬酸鈉（sodium citrate, SC）作為解凝劑，逐段量測其對列印性的影響[^wu2024]。

**基礎配方（以總質量計）**

| 成分 | 比例 |
|---|---|
| 瓷土粉（龍泉弟窯） | **75 wt%**（固含量） |
| 逆滲透水（RO water） | **25 wt%** |
| 檸檬酸鈉（SC） | **0.05 wt%**（最佳值） |

**解凝劑用量對應之行為**

| SC (wt%) | 表觀黏度（plateau） | 行為 |
|---|---|---|
| 0 | 過高 | 即使最大壓力仍阻塞 |
| 0.025 | ~44.9 Pa·s | 僅能在 0.6 MPa 列印 |
| **0.05** | **~35.8 Pa·s** | **最佳，0.4–0.5 MPa 可列印** |
| 0.075 | ~25.8 Pa·s | 0.3 MPa 可列印但保形差 |
| 0.10 | < 10 Pa·s | 流動過度，模型塌陷 |

**列印參數：** 0.4–0.5 MPa 氣壓、1.6 mm 噴嘴、0.8 mm 層高、50 mm/s 速度[^wu2024]。

**燒結後性質（1280 °C）：** 抗彎強度 57.4 MPa、體密度 2.29 g/cm³、吸水率 0.11%、收縮率約 13–20%（視方向）[^wu2024]。

### 3.2 純高嶺土（最簡配方：只有黏土與水）

Revelo 與 Colorado 的配方顯示，最單純的高嶺土系統即可列印[^revelo2019]：

| 成分 | 比例 |
|---|---|
| 高嶺土（kaolinite） | **63.7 wt%** |
| 水 | **36.3 wt%**（水／土比 W/C ≈ 0.57） |

純高嶺土的可列印水含量約在 **36–40 wt%**；1100 °C 燒結後抗壓強度約 38 MPa。此為無任何添加劑的基準配方[^revelo2019]。

### 3.3 高嶺土 + 少量添加物（石灰／飛灰／滑石）

同一研究團隊進一步測試加入陶瓷粉末的效果[^revelo2019b]：

| 成分 | 比例 |
|---|---|
| 高嶺土 | 基材 |
| 水／土比（W/C） | **0.68–0.72**（約 40–42 wt% 水） |
| 添加物（石灰、飛灰或滑石） | **3 wt%**（優於 5%、7%） |

最佳組合為 **W/C = 0.70 + 3 wt% 飛灰（fly ash）**，在操作性、表面品質與機械性質上表現最好[^revelo2019b]。

### 3.4 傳統陶瓷膏體 + 矽酸鈉

Oliveira 等人（2019）針對傳統陶瓷業常用配方進行 DIW 測試，固含量為 **50–56 vol%**、水為 44–50 vol%，並以矽酸鈉（sodium silicate）作為解凝劑調整流變[^oliveira2019]。

### 3.5 通用型 DIW 墨水設計準則

Lamnini 等人（2022）的 robocasting 回顧整理出通用配方設計原則[^diw-review]：

| 成分 | 典型範圍 | 作用 |
|---|---|---|
| 陶瓷／黏土粉 | **> 40 vol%**（常見 45–53 vol%） | 提供保形能力與低收縮 |
| 有機添加物（合計） | **< 3.0 vol%** | 黏結劑、分散劑、塑化劑 |
| 分散劑（PEI、PAA、Darvan 等） | 0.5–2 wt%（對粉體） | 穩定顆粒懸浮 |
| 黏結劑（CMC、PVA、Pluronic F-127） | 依系統而定（見 §4） | 增稠、提升胚體強度 |
| 凝聚劑（coagulant） | 約 1–2 wt% | 強化黏彈性反應 |

## 4. 添加劑：解凝劑、黏結劑、塑化劑

### 4.1 解凝劑（Deflocculant／Dispersant）

解凝劑可**在不增加水量的前提下降低黏度**，使膏體易於擠出、同時仍能保形[^sodiumsilicate]。

| 解凝劑 | 建議用量 | 備註 |
|---|---|---|
| 檸檬酸鈉（sodium citrate） | **0.025–0.075 wt%**（對總膏體） | 瓷土 DIW 的最佳文獻值；可將界達電位由 ~16 mV 提升至 ~33 mV[^wu2024] |
| 矽酸鈉（sodium silicate，液態 N 級） | **0.3–0.6 wt%**（對乾土） | 常用；建議先與水 50:50 稀釋再加入[^sodiumsilicate] |
| 碳酸鈉（soda ash） | **0.1–0.3 wt%**（對乾土） | 常與矽酸鈉併用 |
| 併用（矽酸鈉 + 碳酸鈉） | 0.3% + 0.1% | 平衡做法[^casting-slip] |
| Darvan 系列（聚丙烯酸銨） | 0.2–0.5 wt% | 有機分散劑[^diw-review] |
| PEI（聚乙烯亞胺） | 約 1 wt% | 陽離子型分散／凝聚劑[^diw-review] |

**注意：** 過度解凝會產生黏絲狀、凝膠狀的泥漿；此時可加入少量醋（醋酸）或額外乾土修正。硬水會消耗解凝劑，需酌量增加[^sodiumsilicate]。

### 4.2 黏結劑（Binder）

黏結劑提供**生胚（green body）強度**，避免乾燥時開裂[^diw-review]。

| 黏結劑 | 典型用量 | 燒失溫度 |
|---|---|---|
| CMC（羧甲基纖維素，CMC-250 高分子量） | **1.0–1.5 wt%** | 兩階段約 225 °C、350 °C[^diw-review] |
| 甲基纖維素（methylcellulose） | 1–2 wt% | 約 300–400 °C[^diw-review] |
| PVA（聚乙烯醇） | 1–2 wt% | 約 300–500 °C[^diw-review] |
| Pluronic F-127 | **10–17 wt%**（對液相） | 熱可逆凝膠，約 17.5 °C 凝膠化[^diw-review] |
| Bermocoll（纖維素醚） | 約 0.4 wt% | 增稠劑，見 §3.6[^fzjulich] |

### 4.3 塑化劑（Plasticizer）

塑化劑可**減緩噴嘴端的水分蒸發（防止長時列印阻塞）**並提升擠出線材的柔軟度[^diw-review]。

| 塑化劑 | 典型用量 | 備註 |
|---|---|---|
| 甘油（glycerol／glycerin） | 1–5 wt%（對液相） | 減少乾燥開裂、吸濕減緩蒸發[^diw-review] |
| PEG（聚乙二醇） | 約 3.4 wt% | 見下方氧化鋁對照配方[^fzjulich] |
| Pluronic F-127 | 10–17 wt% | 兼具黏結、塑化、增稠功能[^diw-review] |

### 4.4 熟料（Grog／Chamotte）

「熟料」是預燒後粉碎的黏土顆粒，可**提升胚體強度、降低收縮與黏性**，對高聳作品的堆疊穩定度尤其有幫助[^stoneflower-grog]。

- **建議粒徑：** 0.25 mm 或 0.5 mm（細至中顆粒）[^stoneflower]。
- **通則：** 最大粒徑 ≤ **噴嘴直徑的 1/4**；例如 3 mm 噴嘴搭配 ≤ 0.75 mm 熟料[^stoneflower]。
- **添加量：** 一般約 **5–15 wt%**（對乾土）；結構型作品可提高至 **10–20 wt%**[^ceramicfix]。
- **避免：** 非等軸（細長）顆粒的添加物，如紙纖維、合成纖維、膨潤土（bentonite）[^stoneflower]。

### 4.5 對照配方：氧化鋁膏（可作為黏土配方的模板）

FZ-Jülich 陶瓷製程 wiki 提供一套已驗證的氧化鋁膏配方，其結構可直接對應黏土系統的「粉體—分散劑—溶劑—增稠劑—凝聚劑」架構[^fzjulich]：

| 成分 | wt% | 角色 |
|---|---|---|
| 氧化鋁（CT3000SG） | 78–79 | 陶瓷粉體 |
| Darvan C-N | 0.4 | 分散劑 |
| 水 | 19–20 | 溶劑 |
| Bermocoll E230/320 FQ（或 PEG） | 0.4 | 增稠劑 |
| 醋酸銨（ammonium acetate） | 1.5–2.6 | 凝聚劑（調整勁度） |

## 5. 流變目標（決定成敗的關鍵）

黏土膏體必須是**剪切稀化（shear-thinning）** 的黏彈性材料：受壓時黏度驟降以便擠出，離開噴嘴後迅速回復剛度以支撐自重。學術文獻整理出的目標值如下[^diw-review][^wu2024]：

| 參數 | 目標範圍 | 說明 |
|---|---|---|
| 儲存模數 G′ | **10⁵–10⁶ Pa** | 決定線材的自我支撐能力 |
| 降伏應力 σy | 約 **100–1000 Pa**（黏土）；廣義 100–14,000 Pa | 需高於自重造成的應力、低於最大擠出壓力 |
| 表觀黏度（20–85 s⁻¹ 平台） | 約 **10¹–10² Pa·s**（最佳範例 ~35.8 Pa·s） | 過高阻塞、過低塌陷 |
| 界達電位（絕對值） | 30–38 mV | 越高代表分散越佳 |
| 剪切稀化 | 黏度需隨剪切率下降數個數量級 | 確保可擠出 |

下圖說明「配方調整 → 流變 → 列印結果」的關係：

```mermaid
flowchart TD
    A[黏土 + 水] --> B{含水量是否落在視窗?}
    B -- 太少 --> C[阻塞 / 擠不出]
    B -- 太多 --> D[塌陷 / 保形差]
    B -- 恰當 --> E[加入解凝劑調整黏度]
    E --> F{流變目標}
    F -- G′ 10⁵–10⁶ Pa<br/>σy 100–1000 Pa --> G[可列印膏體]
    F -- 黏度過高 --> H[再補少量解凝劑]
    F -- 黏度過低 --> I[補乾土 / 少量醋酸]
    G --> J[加入黏結劑與塑化劑]
    J --> K[靜置 12–24 小時去氣泡]
    K --> L[擠出列印]
```

## 6. 製造商與自造者實務配方

### 6.1 WASP（LDM）

WASP **不公布單一精確配方**，採原則導向：強調「材料種類不重要，**正確的流動性（fluidity）才重要**」[^wasp-ldm]。

- 材料須能通過螺旋送料機構；噴嘴／針頭直徑應為**最大顆粒粒徑的 2–3 倍**[^wasp-ldm]。
- 使用氣壓活塞系統以**固定預設壓力**送料，經 12 mm 內徑鐵氟龍管送至擠出頭，最大約 8 bar（附安全閥）[^wasp-ldm]。
- 採商用 Luer Lock 螺紋針頭（防止高壓下脫落）[^wasp-ldm]。
- 實務上使用標準**濕潤陶瓷土**（石陶土、陶器土或瓷土皆可），調整水量至「可流動但能保形」，並建議去氣（de-aired）[^wasp-ldm]。

### 6.2 StoneFlower

StoneFlower 提供較具體的指引[^stoneflower]：

- **推薦土體：** 細熟料石陶土（fine-grogged stoneware）。
- **含水量：** 對袋裝濕土額外添加 **5–15 wt%** 水。
- **稠度目標：** 「類似雕塑用黏土，稍軟一點但仍能保形」；裝填時「不需過度施力即可裝入，但不加壓不會自行滑入管內」。
- **製備流程：** 將土切小塊放入密閉容器 → 加水 → 輕輕拌勻 → **密封靜置 12–24 小時**（吸水並使氣泡溶解）→ 再次加壓混合（避免帶入新氣泡）。
- **列印壓力：** 針筒內約 **2–4 atm**。
- **已知可用品牌（經其測試）：** White Porcelain PF700、Ceradel CG811、Sio-2 Artemis 164-ARTE、Grolleg China Clay、Goerg & Schneider Tonmasse 264、ANETO 3D White Porcelain、PRAI 3D White Stoneware[^stoneflower]。

### 6.3 Jonathan Keep（WASP 使用者與黏土列印先驅）

Keep 以 WASP 40100 列印機進行多種黏土的實測，提出[^keep-clay]：

- 可用總含水量約 **20–28 wt%**。
- 以「落錐測試（drop-spike test）」量測稠度：固定高度落下的金屬錐刺入深度對應理想列印稠度。
- 原則：「**夠硬以堆出高度、夠軟以不阻塞送料螺旋**」。

## 7. 列印參數

綜合文獻與製造商資料，典型參數如下[^reprap][^wu2024][^wasp-ldm]：

| 參數 | 典型值 |
|---|---|
| 噴嘴直徑 | 0.4–4 mm（學術常 0.4–1.6 mm；桌上型常 1.8–4 mm） |
| 層高 | 約 **0.33 × 噴嘴直徑** |
| 列印速度 | 1–50 mm/s（膏體越稠越慢） |
| 氣壓 | 0.3–0.6 MPa（活塞式約 2.5–3.5 bar） |
| 固含量 | 約 45–55 vol%（≈ 70–75 wt%） |
| 熱端 | `M302 S0`（允許冷擠出，使用 G-code 控制擠出機時） |

## 8. 調製步驟（通用流程）

以下為綜合各來源的可操作流程[^reprap][^stoneflower][^sodiumsilicate][^wasp-ldm]：

```mermaid
flowchart LR
    S1[秤量水] --> S2[先溶入解凝劑]
    S2 --> S3[逐量加入黏土粉並攪拌]
    S3 --> S4[拌至均勻無塊]
    S4 --> S5[過 80 目篩]
    S5 --> S6[加入黏結劑 / 塑化劑]
    S6 --> S7[密封靜置 12-24 小時]
    S7 --> S8[揉壓去氣泡]
    S8 --> S9[稠度測試後裝填]
```

1. **備料：** 選擇半脂或細熟料石陶土／瓷土作基底[^reprap]。
2. **調水：** 乾粉起始用 1:2.2–2.5；濕土則額外加 5–15 wt%[^reprap][^stoneflower]。
3. **加解凝劑：** 先溶於水再加粉，矽酸鈉建議先 50:50 稀釋[^sodiumsilicate]。
4. **加黏結劑／塑化劑：** 如 CMC 1–1.5 wt%、甘油 1–3 wt%[^diw-review]。
5. **去氣：** 密封靜置 12–24 小時，再揉壓排除氣泡[^stoneflower]。
6. **稠度測試：** 擠出一條連續、平滑且能保形的線材即合格；WASP 文件以「過軟崩落 vs. 正確黏度」對照圖判定[^wasp-ldm]。
7. **裝填：** 針筒式可用「裁去前端的轉移針筒」吸取黏土再轉入列印針筒；氣壓筒則將黏土揉成球壓入、逐層排除空氣[^reprap][^wasp-ldm]。

## 9. 常見問題與排除

| 症狀 | 可能原因 | 對策 |
|---|---|---|
| 噴嘴阻塞、擠不出 | 水太少或解凝劑不足 | 補少量水／解凝劑[^wu2024][^sodiumsilicate] |
| 模型塌陷、保形差 | 水太多或解凝劑過量 | 補乾土、加少量醋酸、降低解凝劑[^wu2024][^sodiumsilicate] |
| 乾燥後開裂 | 生胚強度不足、乾燥過快 | 加 CMC／甲基纖維素、加甘油、減緩乾燥[^diw-review] |
| 列印中斷、出現空隙 | 膏體內氣泡 | 靜置去氣、揉壓排氣[^stoneflower] |
| 高處堆疊不穩 | 降伏應力不足 | 提高固含量、加熟料[^stoneflower-grog][^ceramicfix] |
| 擠出呈黏絲／凝膠狀 | 過度解凝 | 加乾土或醋酸修正[^sodiumsilicate] |

## 10. 結論

黏土／陶土 3D 列印的「配方」可歸納為一條實用準則：

- **基底：** 半脂或細熟料石陶土／瓷土。
- **水：** 乾粉起始 1:2.2–2.5；濕土額外加 5–15 wt%，總水量目標 20–28 wt%（純高嶺土系統可達 36–40 wt%）。
- **解凝劑：** 檸檬酸鈉 0.05 wt%（瓷土），或矽酸鈉 0.3–0.6 wt%（傳統土）。
- **黏結劑：** CMC 1–1.5 wt% 或甲基纖維素 1–2 wt%。
- **塑化劑：** 甘油 1–3 wt%（對液相）。
- **熟料：** 5–15 wt%，粒徑 ≤ 噴嘴的 1/4。
- **流變目標：** G′ 10⁵–10⁶ Pa、降伏應力 100–1000 Pa、剪切稀化、固含量 45–55 vol%。

實際操作時，**含水量與解凝劑用量是最敏感的兩個旋鈕**，且須依所選黏土、噴嘴與送料機構逐步微調，無法一套配方通用所有機型。

## 參考文獻

[^diw-review]: Lamnini, S., et al. (2022). Robocasting of advanced ceramics: ink optimization and protocol to predict the printing parameters — A review. *Heliyon*, 8(9), e10651. Retrieved 2026-12-05, from https://pmc.ncbi.nlm.nih.gov/articles/PMC9508426/

[^wu2024]: Wu, Y., et al. (2024). Rheology and printability of a porcelain clay paste for DIW 3D printing of ceramics with complex geometric structures. *ACS Omega*, 9(24), 26450–26457. Retrieved 2026-12-05, from https://pmc.ncbi.nlm.nih.gov/articles/PMC11191105/

[^revelo2019]: Revelo, C. F., & Colorado, H. A. (2019). 3D printing of kaolinite clay ceramics using the direct ink writing (DIW) technique. *Ceramics International*. Retrieved 2026-12-05, from https://www.sciencedirect.com/science/article/pii/S0272884217329280

[^revelo2019b]: Revelo, C. F., & Colorado, H. A. (2019). 3D printing of kaolinite clay with small additions of lime, fly ash and talc ceramic powders. *Processing and Application of Ceramics*. Retrieved 2026-12-05, from https://doi.org/10.2298/PAC1903287R

[^oliveira2019]: Oliveira, et al. (2019). 3D printing via the direct ink writing technique of ceramic pastes from typical formulations used in traditional ceramics industry. *Applied Clay Science*. Retrieved 2026-12-05, from https://www.sciencedirect.com/science/article/pii/S0169131719303436

[^boyer2021]: Boyer, S. A. E., Jandet, L., & Burr, A. (2021). 3D-extrusion manufacturing of a kaolinite dough taken in its pristine state. *Frontiers in Materials*, 8, 582885. Retrieved 2026-12-05, from https://www.frontiersin.org/journals/materials/articles/10.3389/fmats.2021.582885/full

[^reprap]: RepRap Wiki. (n.d.). Ceramic extrusion (Unfold). Retrieved 2026-12-05, from https://reprap.org/wiki/Ceramic_Extrusion

[^stoneflower]: StoneFlower 3D. (n.d.). Materials for 3D printing. Retrieved 2026-12-05, from https://www.stoneflower3d.com/support/materials-for-3d-printing/

[^stoneflower-grog]: StoneFlower 3D. (n.d.). Clay extruder prototype. Retrieved 2026-12-05, from https://www.stoneflower3d.com/projects/clay-extruder-prototype/

[^ceramicfix]: CeramicFix. (n.d.). How to add grog to ceramic clay. Retrieved 2026-12-05, from https://ceramicfix.com/how-to-add-grog-to-ceramic-clay/

[^wasp-ldm]: WASP. (n.d.). LDM — Liquid Deposit Modelling, WASP extruder. Retrieved 2026-12-05, from https://web.archive.org/web/20171016060017/http://www.wasproject.it/w/stampa-3d/ldm-liquid-deposit-modelling-wasp-extruder/

[^keep-clay]: Keep, J. (n.d.). Clay 3D printing / Testing six clays for extrusion 3D printing. Retrieved 2026-12-05, from https://keep-art.co.uk/clay-3d-printing

[^sodiumsilicate]: China Sodium Silicate. (n.d.). Ceramic deflocculant dosage guide. Retrieved 2026-12-05, from https://www.chinasodiumsilicate.com/blog/ceramic-deflocculant-dosage-guide/

[^casting-slip]: Ceramic Arts Network. (n.d.). How to transform your clay body into a casting slip. Retrieved 2026-12-05, from https://ceramicartsnetwork.org/daily/article/How-to-Transform-Your-Clay-Body-into-a-Casting-Slip/

[^fzjulich]: FZ-Jülich, Processing of Ceramics Wiki. (n.d.). 3D-printing-paste. Retrieved 2026-12-05, from https://apps.fz-juelich.de/ceramics/index.php?title=3D-printing-paste
