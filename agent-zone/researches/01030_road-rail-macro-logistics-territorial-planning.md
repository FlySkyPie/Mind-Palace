# 公路與鐵路：從後勤物流與國土規劃的宏觀角度比較

## 摘要

從宏觀角度比較公路與鐵路，不能只看「哪個比較快」或「哪個比較便宜」，而必須理解兩者是兩套不同的**網絡拓撲、成本結構與空間作用機制**：

- **物流／後勤宏觀**：鐵路是**規模經濟**的產物——高固定成本、低邊際成本、大載量、軸輻式編組，適合長途、大宗、定期、可集貨的貨流；公路是**機動性與門到門**的產物——低進入門檻、高邊際成本、分散式網絡，負責短途、急件、高價值、零擔與最後一哩。鐵路單位成本與碳排可顯著低於公路，但兩端轉運成本與時間彈性是其結構性弱點，因而形成「鐵路幹線＋公路集散」的互補關係[^steelwheel][^worldbank2022][^rodrigue_network]。
- **國土規劃宏觀**：鐵路是**節點式、走廊式**可達性，傾向在車站周邊形成高密度節點、支撐多中心與緊湊發展，但也可能造成走廊內極化與「隧道效應」；公路是**面狀、連續**可達性，能均勻滲透國土、提升可及性公平，卻容易誘發需求與低密度蔓延，並帶來土地消耗與外部成本[^rodrigue_spatial][^hymel2019][^chen2024][^yoo2023]。

簡言之：**鐵路塑造國土的「骨架與節點」，公路構成國土的「毛細血管與面」**；物流上兩者互補，國土規劃上兩者的空間邏輯則有本質衝突，需要靠制度設計（車站選址、轉運節點、外部成本內部化、土地分區與增值回收）加以調和。

---

## 1. 兩套系統的結構性差異

### 1.1 技術特性決定網絡形態

| 面向 | 鐵路 | 公路 |
|---|---|---|
| 載具單位載重 | 一列貨運列車可載 1,000–5,000 噸 | 一輛聯結車約 19–27 噸 |
| 基礎設施 | 專用軌道、號誌、編組站、轉運站、場站；造價高 | 公共路網；承運業者進入成本低 |
| 成本結構 | 固定成本極高、邊際成本低（明顯規模經濟） | 固定成本低、變動成本高（司機、燃油、維修、道路使用） |
| 網絡可達性 | 節點式（只有車站／專用側線可上下貨） | 面狀連續（幾乎每一塊土地都可臨路） |
| 運具替換比 | 一列車約等於 72–100 輛以上貨車 | 1 輛車即為一個獨立運送單元 |
| 地理限制 | 坡度、曲率半徑限制大，路網密度低 | 可順應地形，路網密度高、覆蓋廣 |

資料來源：世界銀行對鐵路載重與貨車替換比的說明[^worldbank2022][^worldbank2025]；運輸地理學對網絡結構的分類[^rodrigue_network]。

```mermaid
flowchart LR
    subgraph RAIL["鐵路：骨幹／批次集運"]
        A1[港口或礦區] --> T1[編組站／轉運站]
        T1 --> T2[區域樞紐]
        T2 --> T3[終端站]
        T3 --> D1[專用側線或轉運廠]
    end
    subgraph ROAD["公路：微血管／門到門"]
        B1[發貨人] --> B2[高速公路與地方道路]
        B2 --> B3[收貨人]
    end
    D1 -.->|最後一哩拖運| B3
```

### 1.2 成本結構的宏觀含義

鐵路的經濟性來自「把大量貨物集中到一條固定軌道上一起移動」：基礎設施成本先沉沒，之後每增加一噸公里的邊際成本很低，但前提是**貨流密度夠高、運距夠長**。公路正好相反：路網由公共部門提供（對個別業者近似沉沒成本），業者只需購置車輛與雇用司機即可營運，但每趟的變動成本高，因此適合**小批量、短運距、高頻率、門到門**的運輸需求。

這種差異會外溢到產業選址與國土使用：需要大量、穩定、大宗原料的產業（鋼鐵、水泥、礦產、穀物、化工）傾向依賴鐵路或水運側線；而需要快速反應市場、產品多樣、小批次的產業（電子、零售配送、生鮮電商）則依賴公路與物流園區。

---

## 2. 後勤與物流的宏觀差異

### 2.1 單位成本：鐵路優勢明顯，但會被兩端成本侵蝕

美國實務資料顯示，鐵路一般貨運費率約為每噸英里 4–9 美分（大宗單元列車可低至 2–4 美分），公路約 8–20 美分，表面上鐵路便宜 2–5 倍[^steelwheel]。以休士頓到克利夫蘭的散裝貨為例，鐵路直運每淨噸約 70.27 美元，經轉運的多式聯運約 95.54 美元，公路則約 214.96 美元[^trinityrail]。

但鐵路的公布費率不等於總物流成本。鐵路必須加上：

- **拖運（drayage）**：貨櫃往來鐵路場站與收發貨點，每次約 300–800 美元；
- **轉裝（transloading）**：散裝或非貨櫃貨由鐵路轉公路，每噸約 3–8 美元；
- **場站相關費用**：如超過免費停留期的延滯費（demurrage）每車每日可達 75–200 美元以上[^steelwheel]。

因此，多式聯運與公路直運的損益平衡距離通常落在約 500 英里（約 800 公里）上下，實際取決於貨物密度、兩端是否具備側線或轉運設施、以及運量是否穩定[^steelwheel][^indray]。低於此距離，鐵路的長途成本優勢往往被裝卸與拖運成本抵銷。

### 2.2 網絡拓撲：軸輻式 vs. 分散式

鐵路貨運網絡本質上偏向**軸輻式（hub-and-spoke）**：貨車廂需先集中到編組站（classification yard／marshalling yard），依目的地重新解編、編組，再開往下一樞紐；駝峰式編組場、平面編組場與多式聯運場站都是為了「集貨—分貨」而生的節點[^rodrigue_network]。公路貨運則是**分散式（distributed／point-to-point）**：一輛車可直接從發貨地開到收貨地，不必經過強制性的中間轉運點[^rodrigue_network]。

```mermaid
flowchart TB
    subgraph HUB["鐵路：軸輻式網絡"]
        H((編組樞紐)) --- S1[端點 A]
        H --- S2[端點 B]
        H --- S3[端點 C]
        H --- S4[端點 D]
    end
    subgraph DIST["公路：分散式網絡"]
        P1((A)) --- P2((B))
        P2 --- P3((C))
        P1 --- P3
        P2 --- P4((D))
        P3 --- P4
    end
```

拓撲差異的宏觀後果是：鐵路透過**集貨**換取規模經濟，卻犧牲了直達性與彈性；公路沒有規模經濟，卻換得路網的普遍可達性。這也解釋了為何鐵路適合「點對點、大批量、長距離」的走廊型貨流（礦區到港口、港口到內陸乾港、工業區到工業區），而公路適合「多點對多點」的配送型貨流。

### 2.3 第一／最後一哩與轉運設施

鐵路最大的結構性弱點是**第一／最後一哩**：鐵路只能服務有專用側線或轉運設施的節點，其餘貨物都必須在場站轉由卡車完成末端運送。業界文獻常引用：最後一哩可占整體配送成本高達約 53%[^lastmile]。對鐵路貨運而言，這意味著：

- 收發貨點若無專用側線，就必須透過**轉運站**或**拖運**銜接；
- 每一次轉運都增加裝卸成本、時間與貨損風險；
- 要發揮鐵路優勢，必須在國土層級投資**多式聯運場站、內陸貨櫃場（乾港）、轉運與倉儲園區**，使貨流能有效率地「集」與「散」[^worldbank2025][^steelwheel]。

### 2.4 時間、可靠度與存貨策略

鐵路多式聯運通常比公路直運多出約 1–3 天；若走傳統編組列車（manifest service），800 英里運距可能需 5–7 天，而公路約 2–3 天[^indray]。對採用及時生產（just-in-time）或高周轉存貨策略的供應鏈而言，鐵路的班表與轉運不確定性會轉化為更高的安全存貨成本。因此實務判斷原則是：**當存貨可以提前佈署、補貨週期可配合鐵路變異時，鐵路合算；若延誤會中斷生產線或違反客戶承諾，公路仍占優勢**[^wsinc]。

### 2.5 商品適合度與市場結構

- **鐵路優勢商品**：煤炭、礦砂、穀物、水泥、砂石、鋼材、化學品、紙漿木材等大宗、重貨、低單價、長途貨流；以及以貨櫃／半拖車運送的多式聯運消費品[^steelwheel][^aar2024]。
- **公路優勢商品**：高價值、低密度、時效敏感、易腐、零擔（LTL）、需要特殊處理或小批量不規則出貨的貨物[^steelwheel]。
- **最小經濟批量**：鐵路一個車廂或單元列車的經濟批量遠高於一輛卡車（一列車可抵 72–100 輛以上卡車）[^worldbank2022][^worldbank2025]，因此貨量不足時難以使用鐵路。

### 2.6 能源、碳排放與外部成本

**能源強度**：美國鐵路 2018 年平均每加侖燃油可運送約 473 噸英里，較 1980 年的 235 噸英里大幅提升；客觀而言，鐵路每噸英里的燃油效率約為公路的 3–4 倍[^aar2018][^aar2024]。美國聯邦鐵路管理局資料亦顯示 Class I 鐵路平均約 270 Btu／噸英里（區間約 229–310）[^fra2014]。世界銀行指出，柴油貨運鐵路的溫室氣體排放約為公路卡車的四分之一至三分之一[^worldbank2022]。

**碳排放（每噸公里）**：依貨運業界通用的 GLEC Framework v3.2，歐盟電力鐵路約 10.8 公克 CO₂e、柴油鐵路約 30.7 公克，而重型聯結車（>49 噸）約 74 公克、18–27 噸貨車約 107 公克[^glec]。法國官方方法學則顯示，法國鐵路貨運約 1.99 公克、公路半拖車約 46.9 公克，差距主要來自電力結構[^france]。因此「鐵路比公路減碳多少」高度取決於**電網碳強度、列車載重率與公路車型**，但方向一致：鐵路排放顯著較低[^glec][^eea2021]。

**外部成本**：歐洲委員會委託 CE Delft 編製的《運輸外部成本手冊》將事故、空氣污染、氣候變遷、噪音、壅塞等貨幣化。依其方法論整理的概略量級（非原文單一表格數值，實際隨地區與時間而異），公路重型貨運的總外部成本約為鐵路貨運的數倍至一個數量級，尤其壅塞與事故成本在公路端遠高於鐵路[^ce2019]。其中兩項結構性因素特別重要：

1. **道路損壞的四次方定律**：AASHO 道路試驗（1956–1960）得出路面損壞約與**軸重四次方**成正比，故一輛 30 噸、3 軸的貨車對路面的破壞遠高於小客車（常被引用的量級可達上萬倍）[^aasho][^fhwa]。後續研究指出指數會隨路面強度與破壞型態在約 2 至 9 之間變動，但「重車破壞呈超線性放大」的結論穩固[^nzta][^kinder]。鐵路則是鋼輪行駛鋼軌，對「道路」幾乎不造成同類破壞，但需負擔自身軌道維護成本。
2. **事故與壅塞的外部性**：公路貨運與其他車流混流，事故與壅塞成本由社會共同承擔；鐵路有專用路權，與公路車流分離，單位運量的交通事故風險與道路壅塞外部性較低[^ce2019]。

### 2.7 走廊容量與減碳槓桿

一列貨運列車可取代 72–100 輛以上貨車，對走廊容量與減碳具有槓桿效果[^worldbank2022][^worldbank2025]。世界銀行報導印度東部專用貨運走廊（EDFC）：已建成約 1,200 公里，走廊貨運列車容量提升約 4 倍，2024 年帶來約 5,800 萬美元物流成本節省與約 55,000 噸 CO₂ 減量，並預估到 2042 年可減碳 57%[^worldbank2025]。

但宏觀現實是公路仍主導陸上貨運。歐盟 2024 年內陸貨運（僅計公路、鐵路、內河）以噸公里計的市占為：公路 78.2%、鐵路 16.6%、內河 5.2%；且近十年公路市占反而上升，「運量移轉至鐵路」的目標進展有限[^eurostat][^destatis]。台灣方面，鐵路長期以客運為主，貨運量在公路普及與產業轉型後大幅萎縮，公路承擔絕大多數陸上貨運[^motc]。這說明鐵路在物理與經濟上的優勢，並不會自動轉化為市占，還需要場站投資、費率與外部成本內部化等政策配套。

### 2.8 物流面向綜合比較

| 指標 | 鐵路貨運 | 公路貨運 | 備註 |
|---|---|---|---|
| 單位成本（每噸英里） | 約 4–9 美分（大宗可至 2–4） | 約 8–20 美分 | 實務費率，未含兩端轉運[^steelwheel] |
| 單位載重 | 1,000–5,000 噸／列 | 19–27 噸／車 | 一列約抵 72–100+ 輛車[^worldbank2022][^worldbank2025] |
| 網絡型態 | 軸輻式、需編組／轉運 | 分散式、點對點 | [^rodrigue_network] |
| 最適運距 | 約 500 英里（800 公里）以上具成本優勢 | 短中途、門到門 | 視貨物與兩端設施而定[^steelwheel][^indray] |
| 時效與彈性 | 較慢、班表化、轉運環節多 | 較快、可即時調度 | 多式聯運約慢 1–3 天[^indray] |
| 適合貨物 | 大宗、重貨、長途、貨櫃聯運 | 高價值、時效、零擔、最後一哩 | [^steelwheel][^aar2024] |
| 能源效率 | 約為公路的 3–4 倍（每噸英里） | 基準 | [^aar2018][^aar2024] |
| 碳排（每噸公里） | 約 11–31 克（依電網與動力） | 約 74–107 克以上 | GLEC v3.2[^glec] |
| 外部成本 | 較低（專用路權、少壅塞） | 較高（事故、壅塞、空污、路面破壞） | 四次方定律[^ce2019][^aasho] |
| 歐盟內陸貨運市占（2024） | 16.6% | 78.2% | 噸公里；內河 5.2%[^eurostat] |

---

## 3. 國土規劃的宏觀差異

### 3.1 可達性的空間形態：節點式 vs. 面狀

鐵路提供的可達性是**離散節點式**的：只有車站、場站或專用側線所在的點才具有鐵路可達性。因此鐵路建設會把可及性「注入」特定節點，在節點周圍形成地租與密度梯度，具備支撐高密度、混合使用、車站節點（node-place）與大眾運輸導向發展（TOD）的條件。道路則提供**連續面狀**可達性：路網沿線的每一塊土地幾乎都可直接臨路進出，因此發展容易沿路帶狀延伸或低密度擴散，形成蔓延（sprawl）。

```mermaid
flowchart LR
    subgraph RAIL["鐵路：節點式可達性"]
        R1[市中心與既有路網] --> R2[車站節點]
        R2 --> R3[高密度混合使用圈]
        R3 --> R4[密度向外遞減]
    end
    subgraph ROAD["公路：面狀可達性"]
        S1[交流道與幹道] --> S2[沿線土地細分]
        S2 --> S3[低密度蔓延與帶狀發展]
    end
```

這種差異也反映在**土地消耗效率**上。運輸地理學比較單一鐵路線與四線道公路的貨運空間績效：鐵路用地不到四線公路的一半，走廊容量約為 335,000 噸／公里／日（公路約 150,000 噸／公里／日），單位面積空間績效約為公路的 3 倍[^rodrigue_spatial]。換言之，承載相同貨運量時，鐵路走廊占用的國土面積顯著較少，這對地狹人稠或欲保護農地與生態的國家是關鍵的國土規劃參數。

### 3.2 誘發需求與蔓延：公路擴建的自我抵銷

道路交通容量擴建會誘發額外旅運需求。英國交通部委託的證據回顧確認誘發需求效果存在且不可忽視[^dft2018]；Hymel (2019) 以美國都市區資料測量誘發需求，亦發現道路供給增加會帶動車輛行駛量增加[^hymel2019]。宏觀含義是：**以擴建道路來「解決」壅塞，長期往往只是把新增容量轉化為更多車流與更分散的土地使用**，而非降低壅塞。相對地，鐵路容量受軌道、號誌與班表物理限制，且不會直接生成沿線的土地開發壓力，因此其誘發小汽車旅運的彈性遠低於公路；這使鐵路在國土規劃上成為較能「管理需求」而非「誘導需求」的工具。

### 3.3 都市體系、走廊效應與區域極化

鐵路（尤其高鐵）會重塑都市體系，但效果是雙面的：

- **正向集聚**：中國實證研究發現，高鐵班次密度提升可及性，促進消費、就業、投資、房地產開發、第三級產業與城市建設用地供給；且**高鐵車站是控制都市經濟活力結構最重要的因素**，車站若靠近市中心，更能提升吸引力、就業密度與中心城區活力[^chen2024]。
- **遠離市中心的站點風險**：Gong 與 Li 對中國城市的研究顯示，偏遠高鐵站對都市經濟活動與土地供給存在距離效果與方向效果，並可能帶來資源錯置風險[^gong2022]。
- **走廊極化**：Yoo 等人以日本新幹線 1983–2020 年資料估計，市場可及性每提升 1%，地價約上升 0.176%、所得約上升 0.425%；但效益主要集中在都會區與區域核心，非都會區的人均所得反而可能因人口外流而下降，形成「城鎮海綿化」的雙面刃效果[^yoo2023]。
- **台灣經驗**：Tsai、Guan 與 Chung 對台灣高鐵的短期實證顯示，高鐵沿線鄉鎮整體人口與就業成長，但高鐵所在縣市的第三級產業就業成長相對較低；設於都市或郊區的車站空間影響較顯著，設於偏遠鄉村者效果有限，政策上宜避免在鄉村地區新設高鐵站，並可利用車站帶動舊市區更新[^tsai2020]。

因此，鐵路的國土效果不是機械式的「有鐵路就會發展」，而是高度取決於**車站選址、與既有市中心的關係、網絡密度與互補政策**。網絡越密、站點越靠近既有都市核心並整合地方大眾運輸，越可能擴散效益、支撐多中心；反之，孤立線路與遠離市區的站點容易只服務少數走廊城市，甚至加劇區域極化[^chen2024][^yoo2023][^tsai2020]。

### 3.4 多中心發展與國土均衡

歐盟的空間規劃傳統把鐵路視為國土凝聚（territorial cohesion）與多中心發展的骨幹。歐盟執委會將國土凝聚定義為縮小區域間發展差距，並強調就業、服務、運輸與連結性的可及性[^ec_cohesion]。歐洲議會 2026 年通過的決議亦呼籲高鐵不僅連結各國首都，也應連結所有區域的重要都市節點與鄰國，以縮小區域差距並強化邊緣與低度發展區域的連結；歐盟自 2014 年以來已投入超過 1,000 億歐元於鐵路基礎設施[^ep2026]。

相對地，公路網絡在規劃上常被賦予「普遍服務、均衡可及」的功能，對地形與聚落分散的地區確實不可或缺；但其空間副作用是沿線蔓延、低密度開發與小汽車依賴，且道路建設與維護成本（尤其重車造成的路面損壞）往往由公共財政承擔，形成對公路使用的隱性補貼[^ce2019][^aasho]。公共運輸導向的鐵路投資則較能透過土地增值回收（value capture）與場站開發來部分回收成本，並把開發壓力集中在節點，減少對農地與生態敏感區的蠶食[^rodrigue_spatial][^chen2024]。

### 3.5 制度面：成本內部化與土地使用的互動

國土規劃不只是畫線，還包括**誰負擔成本、誰獲得利益**。道路貨運對路面的破壞與壅塞外部性多未充分內部化（燃油稅與規費通常不足以支應全部道路成本），使公路貨運在使用上顯得比實際社會成本便宜，連帶鼓勵分散式選址與公路依賴的物流型態。若透過重型車輛費率、里程費、排放區、軌道使用費與場站補助等工具調整相對價格，才能讓「鐵路用於幹線、公路用於集散」的分工在市場上真正成立[^ce2019][^destatis]。

### 3.6 國土規劃面向綜合比較

| 面向 | 鐵路 | 公路（高速公路） |
|---|---|---|
| 可達性形態 | 節點式、離散 | 面狀、連續 |
| 都市形態 | 走廊約束、節點集聚、較緊湊 | 沿線蔓延、低密度擴散 |
| 土地消耗（貨運走廊） | 用地不到四線公路一半；單位面積績效約 3 倍 | 基準 | [^rodrigue_spatial] |
| 誘發需求 | 較低（容量受軌道與班表限制） | 較高（容量擴充被新增車流吸收） | [^dft2018][^hymel2019] |
| 都市體系效果 | 可支撐多中心與次級城市，但可能走廊極化 | 滲透均勻，卻傾向中心—邊陲與蔓延 |
| 區域均勻性 | 高度選擇性（只有走廊與節點受惠） | 較均勻但伴隨蔓延與外部成本 |
| 成功關鍵 | 車站設於既有市中心／整合 TOD／網絡夠密 | 搭配擁擠定價、土地分區與大眾運輸 |
| 政策定位 | 國土骨架、區域均衡與減碳工具 | 普遍可及、最後一哩與彈性集散 |

---

## 4. 綜合政策含意

1. **不要把兩者當成互斥替代，而是層級分工**：鐵路承擔長途、大宗、定期、走廊型的「骨幹運輸」，公路承擔短途、時效、零擔與門到門的「集散運輸」。政策重點應是強化多式聯運場站、轉運園區、乾港與資訊整合，降低轉運成本，讓鐵路的長途優勢真正實現[^worldbank2025][^steelwheel]。
2. **鐵路投資必須與空間規劃綁定**：高鐵或城際鐵路車站應優先設於既有都市中心或可整合 TOD 的節點，避免在農地或偏遠鄉村設站；否則不僅效益有限，還可能造成土地炒作與資源錯置[^gong2022][^tsai2020][^chen2024]。
3. **公路擴建不應作為長期解方**：面對壅塞，應以需求管理（擁擠定價、大眾運輸、貨運時段管理）搭配土地分區，而非單靠增加車道，否則誘發需求會使投資效果被抵銷[^dft2018][^hymel2019]。
4. **以制度讓外部成本反映在運具選擇上**：重車路面破壞（四次方定律）、事故、壅塞與碳排若未內部化，公路貨運會被過度使用，物流與國土發展也會持續偏向公路依賴[^aasho][^ce2019]。
5. **區域均衡需要超越單一走廊**：單一高鐵或鐵路走廊可能強化核心—邊陲極化；若要支撐多中心國土，需搭配區域鐵路網密度、次級城市投資、地方接駁與數位基礎設施，而非只建一條主線[^yoo2023][^chen2024][^ec_cohesion]。

---

## 5. 批判性反思與研究限制

- **部分來源具有產業立場**：成本與效率比較引用了物流業者與產業公會的資料（如 AAR、物流公司部落格），其費率為美國市場概況，可能低估或高估特定情況，且未必可外推至台灣或歐洲；本研究以多個來源交叉檢核，並以世界銀行、CE Delft、Eurostat、學術期刊等為主要結構性證據[^steelwheel][^aar2018][^ce2019][^eurostat]。
- **平均值掩蓋異質性**：鐵路的成本與碳排優勢高度取決於運量密度、電氣化比例、列車載重率與場站距離；公路則因車型、載重率、路況與都市密度而差異極大，任何「鐵路一定比公路便宜／減碳」的說法都必須加上條件[^glec][^france]。
- **誘發需求證據多來自客運小汽車**：公路容量擴充誘發旅運的文獻主要以小汽車與都市道路為主，對貨運的適用性需謹慎推論[^dft2018][^hymel2019]。
- **高鐵的空間效果證據不等於貨運鐵路**：第 3 節引用的大量高鐵研究（Chen et al.、Yoo et al.、Tsai et al.、Gong & Li）是客運高鐵對都市體系與地價的影響；貨運鐵路的國土效果主要透過貨運場站、乾港與產業區位發生，機制不同，不能直接類比[^chen2024][^yoo2023][^tsai2020][^gong2022]。
- **台灣本土資料相對有限**：台灣的鐵路貨運占比、場站區位與公路貨運外部成本缺乏公開的細緻統計可供同樣層級的交叉驗證，本報告對台灣的描述以交通部統計與台灣高鐵研究為主，並以「長期偏低」的定性描述為限，未強行給出精確市占數字[^motc][^tsai2020]。
- **外部成本估算對假設敏感**：CE Delft 手冊的數值取決於國家、人口密度、時間價值與電力結構，本報告僅引用其方法論與量級關係，不宜當作精確點值使用[^ce2019]。

---

## 參考資料

[^steelwheel]: Steel Wheel Logistics. (2026). Is rail cheaper than truck? 2026 cost per ton-mile compared. Retrieved 2026-12-20, from https://steelwheellogistics.com/blog/rail-vs-truck-freight-cost-comparison
[^trinityrail]: RSI Logistics / TrinityRail. (2024). Cost comparison: Rail shipping vs. trucking. Retrieved 2026-12-20, from https://www.trinityrail.com/cost-comparison-rail-shipping-vs-trucking/
[^indray]: Indray Inc. (2026). Rail vs truck cost comparison. Retrieved 2026-12-20, from https://indray.com/blog/rail-vs-truck-cost-comparison
[^wsinc]: WSI. (2026). Rail vs truck shipping: When does rail make sense? Retrieved 2026-12-20, from https://www.wsinc.com/blog/rail-vs-truck-shipping-when-rail-makes-sense/
[^aar2018]: Association of American Railroads. (2018). Freight rail fuel efficiency. Retrieved 2026-12-20, from https://www.aar.org/wp-content/uploads/2018/07/AAR-Environmental-Benefits-Movig-Freight-by-Rail.pdf
[^aar2024]: Association of American Railroads. (2024). Freight rail facts & figures. Retrieved 2026-12-20, from https://www.aar.org/freight-rail-facts-figures/
[^fra2014]: Federal Railroad Administration. (2014). Railroad energy intensity and criteria air pollutant emissions. Retrieved 2026-12-20, from https://railroads.dot.gov/sites/fra.dot.gov/files/fra_net/18212/Railroad%20Energy%20Intensity%20and%20Criteria%20Air%20Pollutant%20Emissions.pdf
[^ce2019]: CE Delft & European Commission. (2019). Handbook on the external costs of transport: Version 2019. Retrieved 2026-12-20, from https://cedelft.eu/wp-content/uploads/sites/2/2021/03/CE_Delft_4K83_Handbook_on_the_external_costs_of_transport_Final.pdf
[^glec]: Smart Freight Centre. (2023). GLEC Framework v3.2 (emission factors per tonne-km). Retrieved 2026-12-20, from https://greencalculus.com/data/business-travel-freight-logistics-emission-factors/
[^eea2021]: European Environment Agency. (2021). Rail and waterborne: Best for low-carbon motorised transport. Retrieved 2026-12-20, from https://www.eea.europa.eu/en/analysis/publications/rail-and-waterborne-best-for-low-carbon-motorised-transport
[^france]: French Ministry of Ecology, Sustainable Development and Energy. (2018). Methodological guide: CO2 information for transport services. Retrieved 2026-12-20, from https://viia.com/viias-blog/co2-savings-in-numbers-rail-transport-vs-road-transport/
[^worldbank2022]: Lawrence, M. (2022). Decarbonizing transport: Shifting people and goods onto railways. World Bank Blogs. Retrieved 2026-12-20, from https://blogs.worldbank.org/transport/decarbonizing-transport-shifting-people-and-goods-railways
[^worldbank2025]: World Bank. (2025). Transforming logistics: The power of rail investment. Retrieved 2026-12-20, from https://www.worldbank.org/en/results/2025/08/28/transforming-logistics-the-power-of-rail-investment
[^aasho]: Highway Research Board. (1962). The AASHO road test: Report 7, summary report. National Academy of Sciences — National Research Council. Retrieved 2026-12-20, from https://onlinepubs.trb.org/Onlinepubs/sr/sr61g/61g.pdf
[^fhwa]: Federal Highway Administration. (n.d.). AASHO road test. Retrieved 2026-12-20, from https://www.fhwa.dot.gov/infrastructure/50aasho.cfm
[^nzta]: Arnold, G., et al. (2017). The relationship between vehicle axle loadings and pavement wear on local roads (Research Report 603). NZ Transport Agency. Retrieved 2026-12-20, from https://www.nzta.govt.nz/assets/resources/603/RR-603-The-relationship-between-vehicle-axle-loadings-and-pavement-wear2.pdf
[^kinder]: Kinder, D. F., & Lay, M. G. (1988). Review of the fourth power law (Internal Report AIR 000-248). Australian Road Research Board.
[^rodrigue_spatial]: Rodrigue, J.-P. (2020). The geography of transport systems: Spatial performance of rail vs. road. Routledge. Retrieved 2026-12-20, from https://transportgeography.org/contents/chapter5/rail-transportation-pipelines/rail-road-spatial-performance/
[^rodrigue_network]: Rodrigue, J.-P. (2020). The geography of transport systems: Network structure. Routledge. Retrieved 2026-12-20, from https://transportgeography.org/contents/chapter2/geography-of-transportation-networks/network-structure/
[^eurostat]: Eurostat. (2026). Modal split of inland freight transport (tran_hv_frmod, data year 2024). Retrieved 2026-12-20, from https://ec.europa.eu/eurostat/databrowser/view/tran_hv_frmod/default/table
[^destatis]: Statistisches Bundesamt (Destatis). (2025). Freight transport in the EU: Shift to rail not making progress. Retrieved 2026-12-20, from https://www.destatis.de/Europa/EN/Topic/Transport/gueterverkehr-eisenbahn.html
[^lastmile]: Wikipedia. (n.d.). Last mile (transportation). Retrieved 2026-12-20, from https://en.wikipedia.org/wiki/Last_mile_(transportation)
[^motc]: Taiwan Ministry of Transportation and Communications. (n.d.). Freight traffic statistics. Retrieved 2026-12-20, from https://statis.motc.gov.tw/motc/Statistics/Display?Seq=53
[^chen2024]: Chen, Z., He, D., Qin, Z., Zhou, J., & Yang, T. (2024). The influence of high-speed rail on the level and structure of urban economic vitality: An empirical study based on real GDP data. Applied Spatial Analysis and Policy, 17, 495–520. https://doi.org/10.1007/s12061-023-09554-7
[^gong2022]: Gong, W., & Li, V. J. (2022). The territorial impact of high-speed rail on urban land development. Cities, 125, 103581. https://doi.org/10.1016/j.cities.2022.103581
[^yoo2023]: Yoo, S., Kumagai, J., Kawasaki, K., Hong, S., Zhang, B., Shimamura, T., & Managi, S. (2023). Double-edged trains: Economic outcomes and regional disparity of high-speed railways. Transport Policy, 133, 120–133. Retrieved 2026-12-20, from https://www.rieti.go.jp/en/publications/rd/140.html
[^tsai2020]: Tsai, Y.-H., Guan, J., & Chung, Y. (2020). Multilevel spatial impact analysis of high-speed rail and station placement: A short-term empirical study of the Taiwan HSR. Journal of Transport and Land Use, 13(1), 317–341. https://doi.org/10.5198/jtlu.2020.1667
[^hymel2019]: Hymel, K. (2019). If you build it, they will drive: Measuring induced demand for vehicle travel in urban areas. Transport Policy, 76, 57–66. https://doi.org/10.1016/j.tranpol.2018.12.006
[^dft2018]: Dunkerley, F., Laird, J., Whittaker, B., & Daly, A. (2018). Latest evidence on induced travel demand: An evidence review. UK Department for Transport. Retrieved 2026-12-20, from https://assets.publishing.service.gov.uk/media/5c0e5848e5274a0bf3cbe124/latest-evidence-on-induced-travel-demand-an-evidence-review.pdf
[^ep2026]: European Parliament. (2026). Boosting high-speed rail to enhance EU cohesion and competitiveness. Retrieved 2026-12-20, from https://www.europarl.europa.eu/news/en/press-room/20261018IPR48251/boosting-high-speed-rail-to-enhance-eu-cohesion-and-competitiveness
[^ec_cohesion]: European Commission. (n.d.). Territorial cohesion. Retrieved 2026-12-20, from https://ec.europa.eu/regional_policy/policy/what/territorial-cohesion_en
