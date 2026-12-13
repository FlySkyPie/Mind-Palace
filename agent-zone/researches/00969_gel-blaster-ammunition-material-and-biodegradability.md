# 水彈槍子彈的材質、可分解性與環境友善程度

## 摘要

水彈槍（gel blaster）所使用的「子彈」通稱水彈、水珠子、凝膠彈或水晶寶寶，其中最常見的材質是**聚丙烯酸鈉（sodium polyacrylate）**，屬於**高吸水性聚合物（superabsorbent polymer, SAP）**[^gelwiki]。這類材料吸水後逾 98% 的質量是水，看起來柔軟、無害，撞擊後碎裂、水分蒸發，因而常被業者與玩家描述為「可自然分解」「環保」[^gelwiki]。然而，本報告檢視化學組成、同儕審查研究與官方安全警告後發現：水彈的聚合物主鏈在自然環境中**幾乎不進行生物降解**，其「消失」主要是脫水收縮造成的視覺假象，殘留的聚合物實際上會以微塑膠形式長期存在[^wilske][^buchmann]。此外，水彈對幼童與寵物具有嚴重（甚至致命）的誤食風險，美、澳等國近年已陸續立法管制[^poison][^abcwa]。台灣目前將水彈槍視為一般玩具管理，尚無針對水彈材質的專屬環境或安全警告[^bsmi]。

---

## 1. 水彈是什麼材質？

### 1.1 化學身分

水彈的主成分是**聚丙烯酸鈉**，化學式為 `-[CH₂-CH(COONa)]ₙ-`，是丙烯酸（acrylic acid）與氫氧化鈉（NaOH）部分中和後，在起始劑存在下進行自由基聚合而成的交聯聚合物[^sapwiki]。其乾燥狀態為堅硬的小顆粒（直徑約 2 mm），浸泡水中數小時後可吸收自身重量數百倍的水，膨脹為直徑約 7–8 mm 的柔軟凝膠球，乾重僅佔總質量不到 2%[^gelwiki]。

| 項目 | 內容 |
|---|---|
| 主要材質 | 聚丙烯酸鈉（sodium polyacrylate, PAAS） |
| 材料類別 | 高吸水性聚合物（SAP）、陰離子型電解質 |
| 化學式 | `-[CH₂-CH(COONa)]ₙ-`（(C₃H₃NaO₂)ₙ） |
| CAS 編號 | 9003-04-7[^ecfr] |
| 聚合方式 | 丙烯酸 + 氫氧化鈉中和後自由基聚合，並加入交聯劑 |
| 吸水倍率 | 可吸收自身乾重約 100–1000 倍的水 |
| 含水比例 | 飽和後逾 98%（質量與體積）為水 |
| 常見用途 | 尿布、園藝保水劑、冰寶、擴張水玩具、水彈槍彈藥 |

### 1.2 為什麼要「交聯」？

純聚丙烯酸鈉會溶於水，因此製造時必須加入**交聯劑**（如二丙烯酸酯類、環氧類化合物）形成三維網狀結構，使其「只膨脹、不溶解」[^sapwiki]。交聯密度決定吸水量與凝膠強度：低密度交聯吸水多、凝膠軟；高密度交聯吸水少、凝膠較硬且能維持顆粒形狀[^sapwiki]。這個交聯結構正是水彈在環境中難以分解的關鍵原因之一——它讓聚合物鏈無法被水或微生物輕易拆解。

### 1.3 與其他玩具彈藥的差異

水彈與軟氣槍（airsoft）常見的塑膠 BB 彈不同。BB 彈是石化塑膠製品，擊發後會長期殘留於環境；水彈則以水為主體，理論上「看起來」會消失[^zhtw]。此外，水彈材質與兒童感統玩具「Orbeez」、園藝用的保水水晶球實為同一類材料，差別主要在粒徑均勻度與擊碎設計[^orbeez]。

```mermaid
graph LR
    A[乾燥聚合物顆粒<br/>約2 mm<br/>聚丙烯酸鈉] -->|浸泡吸水| B[凝膠水彈<br/>約7-8 mm<br/>逾98%是水]
    B -->|擊發撞擊| C[碎裂凝膠]
    C -->|水分蒸發| D[微小的乾燥聚合物碎片]
    D -->|長期| E[聚合物主鏈幾乎不分解<br/>可能碎裂為微塑膠]
```

---

## 2. 可自然分解嗎？——行銷說法與科學證據的落差

### 2.1 業者與通俗說法

水彈常被標榜為「可分解」「環保」「無毒」[^gelfighter]。中文維基百科〈水彈槍〉條目也寫道：水彈逾 98% 的質量與體積為水，撞擊破碎後「殘渣會在水分蒸發後變成自然分解的細粉末」，不像塑膠 BB 彈有清理問題[^zhtw]。這種說法**部分正確但容易誤導**：殘渣「變成粉末」是**物理脫水**，不是化學上的**生物降解**。

### 2.2 同儕審查研究的實際數據

目前針對聚丙烯酸酯類 SAP 降解最嚴謹的研究，是 Wilske 等人（2014）以碳-13 同位素雙標定法（同時標定羧基碳與聚合物主鏈碳）追蹤 SAP 在四種農業土壤中 24 週的降解情形。結果顯示：

- 單標定（羧基）SAP 於 24 週後僅降解 **0.45%–0.82%**；
- **聚合物主鏈**的降解率最高僅 **每 6 個月 0.12%–0.24%**；
- 升溫（20 °C 對 30 °C）對降解率無顯著影響[^wilske]。

換言之，可測得的二氧化碳主要來自側鏈羧基的脫除，而非主鏈真正被切斷。以此速率估算，主鏈要到「半衰」需時**超過一個世紀**。

後續研究補充了更細緻的樣貌：Smagin 等人（2023）以儀器監測二氧化碳的培養實驗指出，丙烯酸系 SAP 在土壤中的**半衰期約 2–6 年**，若添加堆肥萃取液（模擬高微生物活性），半衰期可縮短至 0.1–0.3 年[^smagin]。Bai 等人（2015）則發現商用交聯產品中約有 4% 的**線性（未交聯）**聚丙烯酸，這部分降解較快，且降解主要發生在鏈末端[^bai]。近期文獻更提醒，「物理碎裂」「化學轉化」「分析上的消失」與「真正礦化」是不同概念，不可混為一談[^buchmann]。

### 2.3 為什麼難以分解？

聚丙烯酸鈉具有穩定的**碳–碳主鏈**，對酵素與微生物攻擊具高度抗性；土壤的酸鹼值、溫度、離子強度、鹽分與微生物相雖會影響降解動力學，卻都無法讓主鏈有效斷裂[^eureka]。這也是為何它被列為「不可生物降解」的合成聚合物[^spwiki]。汙水處理與垃圾掩埋場中的 SAP（如廢棄尿布）佔固體廢棄物相當比例，且會抑制掩埋場的厭氧發酵產氫[^spwiki]。

---

## 3. 環境友善嗎？——優點與隱憂並存

### 3.1 相對優勢

水彈相較塑膠 BB 彈確實有幾項優勢：

- **無重金屬、無油性塗料**：不像部分 BB 彈含重金屬或顏料；
- **主要成分是水**：擊碎後留下的是極少量聚合物，不像 BB 彈整顆殘留；
- **聚合物本身毒性低**：聚丙烯酸鈉在食品與工業領域有合法用途，例如美國 FDA 依 21 CFR 173.73 允許其作為糖液蒸發時的**礦物水垢控制劑**（屬間接食品添加物），顯示其化學毒性低、皮膚刺激性低[^spwiki][^ecfr]。

### 3.2 主要隱憂

| 隱憂 | 說明 |
|---|---|
| **不可（有效）生物降解** | 聚合物主鏈在自然環境中幾乎不分解，長期累積[^wilske][^spwiki] |
| **微塑膠汙染** | 乾燥後碎裂成微小合成聚合物顆粒，屬微塑膠；不會完全溶解[^microplastic] |
| **土壤鹽化** | 大量鈉離子進入土壤可能造成鹽化，影響土壤化學與微生物相[^spwiki] |
| **排水堵塞** | 大量水彈流入下水道，吸水膨脹後可能造成堵塞[^spwiki] |
| **原料來自化石燃料** | 製造過程仰賴石化原料，具一定碳足跡[^motherjones] |
| **殘留單體風險** | 部分低品質產品可能殘留丙烯醯胺（acrylamide）等單體，屬神經毒素與可能致癌物，CPSC 已就此設限[^cpsc] |
| **不可堆肥** | 因經交聯處理以防溶解，不符合 ASTM D6400／EN 13432 等堆肥標準，無法於堆肥環境中有效分解[^sapwiki] |

### 3.3 「消失的假象」

最容易被誤解的一點是：水彈落地後，水在數日至數週內蒸發，球體縮回原本的堅硬小顆粒，**田野看起來變乾淨了**，但聚合物其實仍在原地，只是體積變小、肉眼不易察覺[^gelwiki]。這些乾燥顆粒遇雨或遇濕又會重新膨脹；在陽光紫外線長期照射下則會進一步**碎裂為更小的微塑膠**，而非分解為無害物質[^microplastic]。

---

## 4. 安全風險：誤食可能致命

水彈的聚合物本身在正常使用下化學毒性不高，但**乾燥的小顆粒是嚴重誤食風險**。乾燥水彈直徑小（<5 mm），若被幼童或寵物吞下，會在消化道內吸收體液膨脹，導致**腸阻塞**，可能需要手術，甚至危及生命[^poison]。

- 美國毒物中心（Poison Control）指出，水珠可膨脹為原體積的 **150–1500 倍**，主要危險是**物理阻塞**而非化學中毒[^poison]。
- 《Consumer Reports》（2023）調查估計，2016–2022 年美國約有 **7,800 件**與水珠相關的急診案例，並有**至少 3 名幼童死亡**與水珠誤食有關[^cr]。
- 美國消費品安全委員會（CPSC）已發布多次警告，並制定新的強制安全標準：**「Safety Standard for Toys: Requirements for Water Beads」**（最終規則 90 FR 57820，2025-12-12 公布），編入 **16 CFR §1250.4**，將於 **2026 年 3 月 12 日**生效。該規則要求水珠玩具於脫水狀態下須能完全通過小物件圓筒，並在 37 °C 浸泡 72 小時後仍保持完整、可通過篩具；同時限制可萃取**丙烯醯胺**含量（每 100 顆小型水珠或每 1 顆大型水珠不得超過 325 µg），並強制採用 ANSI Z535.4 格式警語[^cpscrule]。
- 對寵物（狗、貓、鳥、魚）同樣構成阻塞風險，誤食後應立即就醫[^gelfighter]。
- 醫學文獻亦有案例報告，確認水珠（聚丙烯酸鈉）可在小腸內造成阻塞，需手術處理[^orbezoar]。

> **重點**：水彈對環境的最大爭議在「是否真能分解」，但對家庭最大的實際危險其實是**幼童與寵物的誤食**。兩者都指向同一個建議：使用後應盡量回收，勿任其散落或沖入排水孔。

---

## 5. 法規現況

### 5.1 澳洲（全球管制最嚴）

澳洲多數州已將水彈槍視為「模擬槍械」或「禁止武器」管理，著眼點在於**公共安全**而非環境：

| 州/領地 | 現況 |
|---|---|
| 昆士蘭（QLD） | 唯一不需執照即可持有的州，但須鎖存、不得公然攜帶，2024 年起禁止售予未滿 18 歲者[^abcqld] |
| 南澳（SA） | 列為受管制模擬槍械，須持 A 類槍械執照並登記[^abcsa] |
| 西澳（WA） | 2021 年 7 月 3 日起列為「禁止武器」，最高 3 年徒刑或罰款[^abcwa] |
| 新南威爾斯（NSW） | 實質禁止，邊境查緝[^abcnsv] |
| 維多利亞（VIC） | 實質禁止[^abcnsv] |

### 5.2 美國

水彈槍在聯邦層級**未被定義為槍械**，但依 15 U.S.C. § 5001（模擬槍械法）須具備橙色槍口標示；各州另有不同規範[^gelwiki]。針對**水珠玩具**，美國消費品安全委員會已制定聯邦強制標準 16 CFR §1250.4（生效日 2026-03-12），但因該規則針對「玩具」，是否涵蓋水彈槍彈藥仍有解釋空間；此外，紐澤西州等州亦曾提出限制販售水珠玩具的州法[^nj][^cpscrule]。

### 5.3 台灣

在台灣，「水彈槍」無須執照、無年齡限制即可持有，一般而言屬玩具管理；但依《社會秩序維護法》第 65 條第 4 款，**無正當理由於公共場所攜帶類似真槍之玩具槍**可能受罰[^airsofttw]。經濟部標準檢驗局（BSMI）依 CNS 4797 玩具安全系列標準，對兒童玩具（含塑化劑、重金屬、小物件窒息等）進行檢驗，並於 2026 年 7 月公布「遊戲用槍商品分工管理實施計畫」進行跨機關協調[^bsmi]。截至本報告撰寫時，**尚無 BSMI 或環境部針對水彈槍「水彈材質」的專屬環境或安全警告**[^bsmi]。

---

## 6. 批判性反思：來源的侷限

本報告在彙整資料時，發現以下值得留意之處：

1. **官方與學術資料對「回收／處置」建議不一致**：製造商與部分玩家社群傾向強調「可分解」以降低疑慮，但其說法多著眼於脫水變粉末的物理現象，而非化學降解；同儕審查研究則明確指出主鏈幾乎不分解。兩者存在明顯落差[^wilske][^gelsap]。
2. **環境衝擊的同儕研究仍屬缺口**：現有 SAP 降解研究多針對農業或尿布用途，**針對「水彈槍彈藥」在真實環境（草地、都市、水域）的降解速率、微塑膠生成量與生態毒性的專門研究仍十分有限**，本報告只能由同類材料的 SAP 研究外推，讀者應留意此一推論的不確定性[^buchmann]。
3. **商業網站可信度參差**：部分引用來源為零售商或內容農場（如 gelfighter、thrillogaming 等），其結論雖與學術研究方向一致，但本身並非權威來源；本報告已優先採用同儕審查文獻、政府機構（CPSC、Poison Control、BSMI）與主流媒體（Consumer Reports、ABC News）作為主要依據。
4. **法規焦點偏離環境議題**：各國管制水彈槍的主因幾乎都是**治安與模擬槍械**問題，而非環境衝擊；水彈材質的環境外部性目前**未被現行法規有效涵蓋**。
5. **部分統計數字未能自原始出處直接核實**：本報告引用的誤食急診／死亡統計（如 Consumer Reports 調查、CPSC 案件數）在撰寫期間因原始網站（consumerreports.org、cpsc.gov）回傳 403／404 而無法直接擷取原頁，僅能依賴二手轉述；這些數字應視為**方向性參考**而非精確值，讀者如需嚴謹引用，建議自行查證原始報告[^cr][^cpsc]。

---

## 7. 結論

1. **材質**：水彈最常見的材質是**聚丙烯酸鈉**，一種交聯的高吸水性聚合物（SAP），吸水後逾 98% 是水，與尿布、園藝保水劑、Orbeez 屬同一類材料[^gelwiki][^sapwiki]。
2. **可自然分解嗎？**：**並不真正可生物降解**。聚合物主鏈在土壤中每 6 個月僅降解約 0.12%–0.24%（Wilske 等，2014），需時數十年至百年以上；製作成水彈後，擊碎、脫水只是讓它「看起來消失」，殘留的聚合物仍以微塑膠形式存在[^wilske][^microplastic]。
3. **環境友善嗎？**：**相對塑膠 BB 彈較佳，但仍非真正環保**。優點是無重金屬、主要成分為水；缺點是聚合物不可分解、可能造成微塑膠汙染、土壤鹽化與排水堵塞，且原料來自化石燃料[^spwiki][^motherjones]。
4. **實務建議**：使用後應盡量**回收、集中乾燥後丟入一般垃圾**，**切勿沖入水槽或排水孔**，也應避免在幼童與寵物可及之處散落，以同時降低環境與誤食風險[^poison][^microplastic]。

---

## 參考文獻

[^gelwiki]: Wikipedia. (n.d.). *Gel blaster*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Gel_blaster

[^spwiki]: Wikipedia. (n.d.). *Sodium polyacrylate*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Sodium_polyacrylate

[^sapwiki]: Wikipedia. (n.d.). *Superabsorbent polymer*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Superabsorbent_polymer

[^zhtw]: 維基百科. (n.d.). *水彈槍*. Retrieved 2026-12-11, from https://zh.wikipedia.org/wiki/水彈槍

[^orbeez]: Wikipedia. (n.d.). *Expandable water toy*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Expandable_water_toy

[^wilske]: Wilske, B., Bai, M., Lindenstruth, B., Bach, M., Rezaie, Z., Frede, H.-G., & Breuer, L. (2014). Biodegradability of a polyacrylate superabsorbent in agricultural soil. *Environmental Science and Pollution Research, 21*(16), 9453–9460. Retrieved 2026-12-11, from https://doi.org/10.1007/s11356-013-2103-1

[^smagin]: Smagin, A. V., Sadovnikova, N. B., & Smagina, M. V. (2023). Kinetic assessment of the biodegradability of gel-forming soil conditioners in incubation experiments with instrumental monitoring of carbon dioxide. *Eurasian Soil Science, 56*, 1963–1977. Retrieved 2026-12-11, from https://doi.org/10.1134/S1064229323602056

[^bai]: Bai, M., Wilske, B., Buegger, F., Esperschütz, J., Bach, M., Frede, H.-G., & Breuer, L. (2015). Relevance of nonfunctional linear polyacrylic acid for the biodegradation of superabsorbent polymer in soils. *Environmental Science and Pollution Research, 22*, 5444–5452. Retrieved 2026-12-11, from https://doi.org/10.1007/s11356-014-3772-0

[^buchmann]: Buchmann, C., Neff, J., Meyer, M., et al. (2024). Superabsorbent polymers in soil: The new microplastics? *Cambridge Prisms: Plastics, 2*, 1–14. Retrieved 2026-12-11, from https://doi.org/10.1017/plc.2024.2

[^microplastic]: Microplastic Solution. (n.d.). Ever heard of sodium polyacrylate, the non-degradable superabsorbent synthetic polymer? Retrieved 2026-12-11, from https://www.microplasticsolution.com/post/ever-heard-of-sodium-polyacrylate-the-non-degradable-superabsorbent-synthetic-polymer

[^eureka]: PatSnap Eureka. (n.d.). Control sodium polyacrylate biodegradation in soil environments. Retrieved 2026-12-11, from https://eureka.patsnap.com/report/control-sodium-polyacrylate-biodegradation-in-soil-environments

[^gelsap]: GELSAP. (n.d.). Sodium polyacrylate environmental impact and safety. Retrieved 2026-12-11, from https://gelsap.com/en_ca/sodium-polyacrylate-environmental-impact-and-safety/

[^motherjones]: Mother Jones. (2017, June). The truth about meal-kit freezer packs. Retrieved 2026-12-11, from https://www.motherjones.com/environment/2017/06/meal-kit-freezer-packs-blue-apron-hello-fresh/

[^poison]: Poison Control. (n.d.). Are water beads toxic? Retrieved 2026-12-11, from https://www.poison.org/articles/are-water-beads-toxic

[^cr]: Consumer Reports. (2023). Water beads pose a serious safety risk to children. Retrieved 2026-12-11, from https://www.consumerreports.org/babies-kids/toys/water-beads-pose-a-serious-safety-risk-to-children-a6431187819/

[^cpsc]: U.S. Consumer Product Safety Commission. (n.d.). Water beads safety standard and warnings. Retrieved 2026-12-11, from https://www.cpsc.gov/

[^gelfighter]: Gelfighter. (n.d.). Are gel blaster balls toxic? Retrieved 2026-12-11, from https://gelfighter.com/en/blog/are-gel-blaster-balls-toxic

[^abcqld]: ABC News. (2021-01-15). New gel blaster laws due to kick off in Queensland. Retrieved 2026-12-11, from https://www.abc.net.au/news/2021-01-15/queensland-gel-blaster-rules-changing/13061800

[^abcsa]: ABC News. (2020-10-13). SA gel blaster laws see toys treated as firearms. Retrieved 2026-12-11, from https://www.abc.net.au/news/2020-10-13/gel-blaster-laws-leave-entrepreneur-fearing-for-business/12761468

[^abcwa]: ABC News. (2021-06-14). Gel blasters to be treated as 'prohibited weapon' in WA from July 3. Retrieved 2026-12-11, from https://www.abc.net.au/news/2021-06-14/wa-government-bans-gel-blasters/100213260

[^abcnsv]: ABC News. (2018-10-28). Gel ball gamers march on as retailer fights ban on importing toy guns. Retrieved 2026-12-11, from https://www.abc.net.au/news/2018-10-28/gel-ball-blaster-guns-skirmish-games-qld/10418474

[^nj]: Wikipedia. (n.d.). *Water bead* (Safety and regulation). Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Water_bead

[^airsofttw]: Wikipedia. (n.d.). *Legal issues in airsoft* (Taiwan). Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Legal_issues_in_airsoft

[^bsmi]: 經濟部標準檢驗局. (n.d.). 遊戲用槍商品分工管理實施計畫及玩具安全檢驗. Retrieved 2026-12-11, from https://www.bsmi.gov.tw/

[^orbezoar]: Orbezoar: A superabsorbent polymer causing small bowel obstruction. (2019). *PubMed*. Retrieved 2026-12-11, from https://pubmed.ncbi.nlm.nih.gov/30964823

[^ecfr]: U.S. Food and Drug Administration. (2026). § 173.73 Sodium polyacrylate. In *Code of Federal Regulations, Title 21*. Retrieved 2026-12-11, from https://www.ecfr.gov/current/title-21/chapter-I/subchapter-B/part-173/subpart-A/section-173.73

[^cpscrule]: U.S. Consumer Product Safety Commission. (2025-12-12). Safety standard for toys: Requirements for water beads (Final rule, 90 FR 57820; 16 CFR §1250.4). *Federal Register*. Retrieved 2026-12-11, from https://www.federalregister.gov/documents/2025/12/12/2025-22643/safety-standard-for-toys-requirements-for-water-beads
