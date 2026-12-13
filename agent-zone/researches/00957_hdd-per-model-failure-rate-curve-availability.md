# 網路上是否找得到「特定廠商／型號硬碟」的時間－故障率機率密度曲線？

## 摘要

**結論是「部分可以，但幾乎沒有廠商官方版本」。**

若把「時間－故障率機率密度曲線」理解為下列任一種圖：故障率隨運轉時間變化的曲線（hazard rate / AFR vs. drive age）、浴缸曲線（bathtub curve）、存活曲線（survival curve）、或時間到故障的機率密度函數（PDF of time-to-failure），那麼在公開網路上：

1. **硬碟製造商（Seagate、Western Digital、Toshiba）幾乎完全不對外公布「型號層級」的曲線**，他們只給單一常數值：MTBF（平均故障間隔時間，小時）與／或 AFR（年化故障率，%）。[^seagate-mtbf][^afr-wiki]
2. **獨立第三方 Backblaze 是目前唯一穩定、長年、可下載且做到「型號層級」的時間－故障率資料來源**，並在自己的部落格上畫出浴缸曲線與型號層級的 AFR-vs-年齡圖。[^bb-data][^bb-bathtub]
3. **學術界有做曲線分析，但出於商業機密，Google 等超大規模資料中心營運商明確拒絕公布逐型號／逐廠商的分解資料**，只公布彙總後的趨勢。[^pinheiro]
4. **公開的大型逐磁碟資料集確實存在**（Backblaze 全量資料、阿里巴巴 PAKDD 2020 資料集等），使用者可藉由存活分析（Kaplan-Meier、Weibull 擬合）「自行」算出型號層級的曲線，但**沒人替你算好、也沒人保證樣本量充足**。[^bb-data][^pakdd]

換言之：**「特定型號的機率密度曲線」在網路上不是現成品，而是要靠公開原始資料自己推導**；且個人消費者硬碟（消費級、出貨量分散、型號壽命短）通常樣本嚴重不足，難以得到可信曲線。

---

## 一、先把名詞講清楚

要回答「這種資料存不存在」，必須先區分幾種常被混用的圖形，因為它們在公開性上天差地遠。

| 名稱 | 定義 | 公開程度 |
|---|---|---|
| **浴缸曲線（bathtub curve）** | 故障率隨時間呈 U 形：早期遞減、中期平坦、晚期遞增 | 教材與部落格常見；型號層級幾乎只有 Backblaze 有 |
| **hazard rate／AFR vs. drive age** | 各年齡區間的瞬時故障率，實務上以「年化故障率」表示 | Backblaze 有；廠商無 |
| **存活曲線（survival curve）** | 經過 t 時間後仍存活的機率 S(t) | Backblaze 有全機隊版本；學術界有彙總版本 |
| **時間到故障 PDF f(t)** | 故障發生時間的機率密度函數 | 幾乎沒有現成品；需自行由存活曲線微分或 Weibull 擬合 |

其中 AFR（Annualized Failure Rate）與 MTBF 的換算關係為：假設故障率恆定（指數分布）時，AFR ≈ 8766 / MTBF。[^afr-wiki] 這個「恆定故障率」假設，正是廠商不畫曲線的技術根源——因為一旦承認故障率隨時間變化，單一 MTBF 數字就失去意義。

---

## 二、硬碟製造商官方資料：只有常數，沒有曲線

### 2.1 他們實際公布的東西

Seagate、Western Digital（含旗下 HGST／Ultrastar）、Toshiba 三大廠的規格書（datasheet）中，可靠性欄位一律只有三類常數：[^seagate-mtbf][^afr-wiki]

- **MTBF**：例如企業級 Exos 系列常見 250 萬小時、部分型號 160 萬小時。
- **AFR**：例如 0.35%、0.55% 等，通常與 MTBF 成對出現。
- **工作負載額定值（workload rating）**：例如 WD 標示「550 TB/年」，這是一個使用量上限常數，不是磨耗曲線。

### 2.2 廠商自己的說明

Seagate 在 2010 年的一篇技術部落格中明確表示，他們已改用 AFR 作為主要可靠性指標，但**仍附上 MTBF 供歷史對照**；文中甚至直言 MTBF 的計算「內在地假設了統計上恆定的故障率，然而 Seagate 發現這種假設對硬碟一般而言並不成立」。[^seagate-mtbf]

Seagate 產品手冊也載明「AFR 與 MTBF 是母體統計量，對個別單元並不適用」，並規定其計算前提（每年 8,760 通電小時、每年 250 次開關機循環、特定機殼溫度等）。[^seagate-mtbf]

### 2.3 為什麼廠商不給曲線

1. **統計模型限制**：MTBF／AFR 是「單一數字」，其背後是指數分布（恆定 hazard rate）的簡化。若公布時間相依曲線，就等於承認此簡化不成立。[^seagate-mtbf]
2. **商業機密**：逐型號的失效時間分布會暴露產品設計弱點與良率資訊，對競爭對手極具價值。
3. **保固與法律風險**：時間相依的故障曲線遠比單一 AFR 更容易被解讀為「承諾」，提高保固責任風險。

**因此，任何聲稱「廠商官方型號級 PDF 曲線」的來源，都應高度存疑。**

---

## 三、學術研究：有曲線分析，但極少型號層級

### 3.1 Google：FAST 2007 兩篇經典論文

**（1）Pinheiro, Weber & Barroso（2007），《Failure Trends in a Large Disk Drive Population》**，USENIX FAST 2007。[^pinheiro]

- 樣本為 Google 資料中心 10 萬顆以上硬碟。
- 重要發現：**運轉第一年的 AFR 約 1.7%**，而 AFR 最高者出現在「3 年機齡」族群，超過 8.6%；但作者提醒，高齡族群的高 AFR「更受該批機齡中特定型號本身可靠度的影響，而非磁碟老化效應」。
- 關於浴缸曲線：3 個月、6 個月與 1 年的資料點**確實顯示出明顯的早期失效（infant mortality）現象**，1 年 AFR 明顯低於前 3 個月。
- 關於溫度：**「故障並未隨平均溫度上升而增加。事實上有一個清楚的趨勢顯示，較低溫度反而伴隨較高故障率」**，僅在極高溫時趨勢才輕微反轉。
- **最關鍵的一句（直接回答本題）**：作者寫道 **「然而，在本論文中，我們不展示逐廠商、逐型號或逐批次的分解，因為這些資料具專有（proprietary）性質」**。[^pinheiro]

也就是說，連 Google 這種規模，都在論文中明確拒絕公布型號層級曲線。

**（2）Schroeder & Gibson（2007），《Disk Failures in the Real World: What Does an MTTF of 1,000,000 Hours Mean to You?》**，USENIX FAST 2007，獲最佳論文。[^schroeder]

- 樣本約 10 萬顆硬碟。
- 核心貢獻正是「打破 MTBF 神話」：實測年化換置率遠高於廠商 MTBF 所隱含的數字，且不同型號間差異可達數倍。
- 同樣未公布逐型號的完整 PDF；結論以「不同型號可靠度差異顯著」呈現。

### 3.2 近代論文

近年學術界大量以機器學習預測磁碟故障，多數直接使用 Backblaze 公開資料集或阿里雲資料集，模型輸出的是「未來 N 天內是否故障」的分類機率，而非型號層級的時間－故障率機率密度曲線。[^pakdd] 方向上與本題所要的「曲線」不同，但其中部分研究確實以 Weibull 或 Kaplan-Meier 存活分析做型號層級擬合，屬於可參考的方法論。

---

## 四、Backblaze：型號層級曲線的唯一穩定公開來源

Backblaze 是一家雲端備份服務商，自 2013 年起公開其資料中心硬碟的每日統計，是目前最著名的獨立硬碟可靠度資料源。[^bb-data]

### 4.1 原始資料集

- **下載頁面**：Backblaze「Hard Drive Test Data」頁面提供自 2013 年 Q1 起的每日 CSV 壓縮檔；每筆紀錄包含日期、序號、型號、容量、是否故障，以及 70 多項 SMART 屬性（原始值與正規化值）。[^bb-data]
- 資料規模已成長到數十萬顆硬碟、數十億筆紀錄等級；官方亦透過 Hugging Face 與 Apache Iceberg 提供查詢方式。[^bb-data]
- **這是能自行計算型號層級曲線的最直接原始素材。**

### 4.2 型號層級 AFR-vs-年齡圖

Backblaze 在季度報告中，除了全機隊彙總表，**也會針對特定型號畫出「AFR 對磁碟年齡」的折線圖**。例如某季報告的「20TB 以上俱樂部」專節，就分別對下列三個型號，以「0–1 個月、1–2 個月⋯⋯」為橫軸，繪出 AFR 折線並疊加磁碟數量折線：[^bb-q2]

- **Toshiba MG10ACA20TE（20TB）**
- **WDC WUH722222ALE6L4（22TB）**
- **Seagate ST24000NM002H（24TB）**

並另外比較「20TB+ 全體池」與「14–16TB 池」。這是網路上少見的「特定型號 × 時間－故障率」現成圖表。

### 4.3 浴缸曲線與存活曲線

- **浴缸曲線專文**：Backblaze 曾以 2013、2021、2025 三個年份的資料疊圖比較。結果顯示曲線不是對稱浴缸，而更像「曲棍球棒」：前期長期平坦、晚期陡升。其尖峰 AFR 分別約為 2013 年 13.73%、2021 年 14.24%、2025 年 4.25%，且尖峰出現的磁碟年齡一路從約 3 年外移到約 10 年。[^bb-bathtub]
- **存活曲線專文**：全機隊版本顯示約 80% 硬碟存活 4 年、約 65% 存活 6 年，推估中位壽命約 6 年 9 個月；曲線在約 3.5 年內維持低於 2% 的水準後才加速上升。**注意這是全機隊彙總，非型號層級**；且超過 6 年後樣本會被少數型號主導，因此作者停止繪製。[^bb-longevity]

### 4.4 重要侷限

- Backblaze 資料是**其特定環境下的觀測值**（特定溫度、工作負載、去役政策），不是廠商保證值。[^bb-longevity]
- 型號層級曲線的**可信度取決於樣本量**：新上市或已停產的型號，資料點少，曲線雜訊大。
- 這正是「型號層級 PDF 曲線」難以取得的核心障礙之一（見第六節）。

---

## 五、其他公開的逐磁碟資料集（可自行推導曲線）

以下資料集可讓研究者自行以存活分析計算型號層級曲線；多數為 SSD 或混合用途，但仍具參考價值。

### 5.1 阿里巴巴 PAKDD 2020「Large-scale Disk Failure Prediction Dataset」

- **是否公開**：是，需由天池（Tianchi）平台登入下載。[^pakdd]
- **規模**：約 **22 萬顆硬碟**，橫跨 **18 個月**（2017-07-31 至 2018-12-31）。[^pakdd]
- **格式**：每日 SMART 日誌（含 manufacturer、model 欄位與各 255 項正規化／原始 SMART 屬性），另有故障標籤檔（fault_tag）。[^pakdd]
- **預測設定**：預測各磁碟「未來 30 天內是否故障」。[^pakdd]
- **對本題的意義**：因為含 manufacturer 與 model 欄位，研究者可自行依型號分組做存活分析；但資料集本身未提供現成的型號層級 PDF 圖。

### 5.2 阿里巴巴 NVMe SSD 公開資料集（2022）

- **來源**：配合 USENIX ATC 2022 論文《NVMe SSD Failures in the Field》發布，約 **70 萬顆 NVMe SSD**、涵蓋一年，含 SMART 日誌與故障工單，可公開下載。[^pakdd]
- 另有天池上的「Large-scale SSD Failure Prediction Dataset」，約 **100 萬顆 SSD、11 個型號、3 家廠商、2 年**。[^pakdd]

### 5.3 阿里巴巴 cluster-trace-v2018

- **是否公開**：是（填寫簡短問卷後下載）。[^pakdd]
- **但注意**：這是**工作負載／資源使用軌跡**，約 4,000 台機器、8 天，**不含故障標籤與 SMART 資料**，因此**不能**用來算故障率曲線。[^pakdd]

### 5.4 關於 Tencent 資料集

- 經查**未找到** Tencent 公開發布的磁碟故障預測資料集。相關研究（如 FAST 2026 的 FailureMiner）雖使用 Tencent 內部逾 35 萬顆 SSD 一年的營運資料，但**資料集未公開釋出**。[^pakdd]

---

## 六、為什麼「型號層級機率密度曲線」難以取得

綜合以上，可歸納出五項結構性障礙：

1. **廠商保密**：逐型號失效分布屬專有資訊，Google 已明文拒公布。[^pinheiro]
2. **廠商統計框架**：產業以恆定故障率的指數模型為基礎，只發布常數，不發布時間相依曲線。[^seagate-mtbf]
3. **樣本量與設限（censoring）**：要對單一型號畫出平滑的 PDF／hazard 曲線，需在每個年齡區間都有足夠「仍在運轉」與「已故障」的觀測。消費級型號出貨分散、生命週期短、多數仍在保固期內即被汰換，導致資料大量右設限（right-censored），曲線尾端幾乎無法估計。[^bb-longevity]
4. **環境混淆**：不同型號部署在不同溫度、負載、去役政策下，曲線間的可比性受環境差異污染。[^bb-longevity]
5. **型號混用**：同一型號可能跨批次、跨軔體版本，實際上並非同一母體。

---

## 七、若真的需要曲線，怎麼做？

在「沒有現成品」的前提下，實務路徑如下：

```mermaid
flowchart TD
    A[取得逐磁碟逐日原始資料<br/>如 Backblaze 全量 CSV] --> B[依 manufacturer + model 分組]
    B --> C[建立觀測表<br/>每顆碟：進入時間、離開時間、是否故障]
    C --> D[處理設限 censoring]
    D --> E[Kaplan-Meier 估存活曲線 S t]
    E --> F[Weibull / 對數常態擬合<br/>取得形狀與尺度參數]
    F --> G[微分得時間到故障 PDF f t]
    G --> H[或直接以年齡分箱<br/>計算各區間 AFR 作 hazard 曲線]
```

- **Kaplan-Meier**：不需假設分布，直接從設限資料估存活曲線，是畫型號層級曲線最穩健的起點。
- **Weibull 擬合**：形狀參數 k > 1 代表磨耗型（晚期上升），k < 1 代表早期失效型；可據此判斷該型號是否偏「浴缸左側」或「右側」。
- **分箱 AFR**：直接依磁碟年齡分箱（如 0–1 月、1–2 月⋯），各箱算「故障數 ÷ 磁碟日 × 365」，即為 Backblaze 部落格所用方法，最貼近實務、最不需統計背景。[^bb-q2]

**關鍵提醒**：務必回報每個年齡區間的**樣本數**與**信賴區間**，否則曲線尾端容易被少數觀測放大成假訊號。

---

## 八、結論一覽表

| 你想找的東西 | 網路上有嗎？ | 主要來源 |
|---|---|---|
| 廠商官方型號層級 PDF／存活曲線 | **幾乎沒有** | 無；廠商只給 MTBF／AFR 常數[^seagate-mtbf] |
| 廠商官方 MTBF／AFR 常數 | 有 | 各廠 datasheet[^afr-wiki] |
| 型號層級 AFR-vs-年齡圖（現成） | **有，但僅限 Backblaze 環境** | Backblaze 季度報告特定型號專節[^bb-q2] |
| 全機隊浴缸曲線／存活曲線（現成） | 有 | Backblaze 專文[^bb-bathtub][^bb-longevity] |
| 學術界型號層級曲線 | **幾乎沒有**（因專有性被拒） | Google FAST 2007 明文拒公布[^pinheiro] |
| 可自行推導曲線的原始資料集 | **有** | Backblaze、阿里 PAKDD 2020 等[^bb-data][^pakdd] |
| 消費級個別型號的可信曲線 | **通常沒有**（樣本不足） | 受限於設限與出貨分散[^bb-longevity] |

**一句話總結**：如果你想找的是「特定廠商或型號硬碟的時間－故障率機率密度曲線」，網路上**沒有廠商官方版本**，**第三方現成品只有 Backblaze（且限其環境）**，**學術界刻意不公布型號分解**；真正可行的做法是**下載公開原始資料、自行以存活分析推導**，並對消費級型號的樣本量限制保持警覺。

---

## 參考文獻

[^bb-data]: Backblaze. (n.d.). *Hard Drive Test Data*. Retrieved 2026-12-11, from https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data/

[^bb-bathtub]: Backblaze. (n.d.). *Are Hard Drives Getting Better? Let's Revisit the Bathtub Curve*. Retrieved 2026-12-11, from https://www.backblaze.com/blog/are-hard-drives-getting-better-lets-revisit-the-bathtub-curve/

[^bb-longevity]: Backblaze. (n.d.). *How Long Do Disk Drives Last?*. Retrieved 2026-12-11, from https://www.backblaze.com/blog/how-long-do-disk-drives-last/

[^bb-q2]: Backblaze. (n.d.). *Backblaze Drive Stats for Q2 2025*. Retrieved 2026-12-11, from https://www.backblaze.com/blog/backblaze-drive-stats-for-q2-2025/

[^pinheiro]: Pinheiro, E., Weber, W.-D., & Barroso, L. A. (2007). Failure trends in a large disk drive population. In *Proceedings of the 5th USENIX Conference on File and Storage Technologies (FAST '07)* (pp. 17-29). Retrieved 2026-12-11, from https://research.google/pubs/failure-trends-in-a-large-disk-drive-population/

[^schroeder]: Schroeder, B., & Gibson, G. A. (2007). Disk failures in the real world: What does an MTTF of 1,000,000 hours mean to you? In *Proceedings of the 5th USENIX Conference on File and Storage Technologies (FAST '07)*. Retrieved 2026-12-11, from https://www.pdl.cmu.edu/PDL-FTP/Failure/failure-fast07.pdf

[^seagate-mtbf]: Szabados, D. (2010-04-26). *Diving into 'MTBF' and 'AFR': Storage Reliability Specs Explained* [Blog post]. Seagate Inside IT Storage. Retrieved 2026-12-11, from https://web.archive.org/web/20100501151901/http://enterprise.media.seagate.com/2010/04/inside-it-storage/diving-into-mtbf-and-afr-storage-reliability-specs-explained/

[^afr-wiki]: Wikipedia. (n.d.). *Annualized failure rate*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Annualized_failure_rate

[^pakdd]: Zhu, B., et al. (2020). *Large-scale Disk Failure Prediction* [Dataset and competition]. PAKDD 2020 Alibaba AI Ops Competition. Retrieved 2026-12-11, from https://tianchi.aliyun.com/competition/entrance/231775/information
