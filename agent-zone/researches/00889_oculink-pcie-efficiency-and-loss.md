# OCuLink 的 PCIe 效率與耗損分析

## 摘要

OCuLink（Optical-Copper Link）是 PCI-SIG 標準化的 PCI Express 外部／內部纜線互連規範，最大特點是**直接傳輸原生 PCIe 訊號**，不像 Thunderbolt 或 USB4 需要把 PCIe 封包再封裝（tunnel）進另一種協定[^oculink-wiki][^osmeta]。

因此 OCuLink 的效率損耗主要來自 PCIe 協定本身的編碼與傳輸層開銷，而非介面轉換；實測可達理論頻寬的約 **73%–83%**，遠優於同世代的 Thunderbolt 3/4。本文整理其效率、耗損來源與訊號完整性（插入損失）概況。

---

## OCuLink 基本規格

| 世代 | 規範 | PCIe 世代 | 每通道速率 | 通道組態 | 單向原始頻寬 |
|---|---|---|---|---|---|
| OCuLink-1 | PCI-SIG OCuLink 1.0（2015-10 發布） | PCIe 3.0 | 8 GT/s | x1 / x2 / x4 | ~3.9 GB/s（x4） |
| OCuLink-2 | 第二代 | PCIe 4.0 | 16 GT/s | x4 / x8 | ~7.9 GB/s（x4）、~15.8 GB/s（x8） |

- OCuLink 最早於 2013 年由 PCI-SIG 對外宣布，作為 M-PCIe 之外的外接 PCIe 纜線方案，並與 PCIe 3.1／4.0 規範一同揭露[^tomshardware]；正式規範 OCuLink 1.0 於 **2015 年 10 月**發布，支援最多 4 條 PCIe 3.0 通道（約 3.9 GB/s）[^oculink-wiki]。
- OCuLink 分為兩代：**OCuLink-1** 支援 **PCIe 3.0**（每通道 8 Gbps），多為機箱內應用；**OCuLink-2** 支援 **PCIe 4.0**（每通道 16 Gbps），可組態為 x4 或 x8[^connectortips][^oculink-wiki]。
- 連接器分為**內部**與**外部**兩種：內部為 42-pin 扁平雙軸纜線連接器，外部則為帶屏蔽的 overmolded 插頭與埠座連接器[^connectortips]。
- 官方規範以連接器與纜線的「外型（form factor）」定義為主，電氣要求須符合對應的 PCIe Base Spec；因此精確的插入損失等電氣參數屬會員限定文件，未公開[^connectortips]。

---

## PCIe 效率：理論 vs 實測

「效率」在此定義為**實測資料吞吐量 ÷ 介面理論原始位元率**。以下數據取自 eGPU 社群（egpu.io）彙整的實測表，工具為 CUDA-Z（Host-to-Device 寫入）與 AIDA64 GPGPU 記憶體寫入[^egpu-perf]。

### OCuLink／M.2（原生 PCIe，無纜線協定封裝）

| 介面 | PCIe 世代 | 理論原始頻寬 | 實測峰值（AIDA64） | 效率 |
|---|---|---|---|---|
| M.2 x4（原生直連） | PCIe 5.0 x4 | 16.0 GB/s（128 Gbps） | ~11.64 GB/s | ~73% |
| OCuLink／M.2 x4 | PCIe 4.0 x4 | 8.0 GB/s（64 Gbps） | ~6.64 GB/s | ~83% |
| OCuLink／M.2 x4 | PCIe 3.0 x4 | 4.0 GB/s（32 Gbps） | ~3.03 GB/s | ~77% |

> **註**：OCuLink 官方規範至 OCuLink-2 為 PCIe 4.0；PCIe 5.0（128 Gbps）於此表對應到 M.2 NVMe 直連，兩者同屬「原生 PCIe、無纜線協定封裝」類別，故一並列出以作世代對照[^oculink-wiki][^egpu-perf]。

### 對照組：Thunderbolt / USB4（含纜線協定封裝）

| 介面 | PCIe 世代 | 實測峰值（AIDA64） | 對比 OCuLink PCIe 4.0 x4（6.64 GB/s） |
|---|---|---|---|
| USB4 v2（80 Gbps 纜線） | PCIe 4.0 x4 | ~7.11 GB/s | 略高 |
| Thunderbolt 5 | PCIe 4.0 x4 | ~5.57 GB/s | 約低 16% |
| USB4 v1（ASM2464PD） | PCIe 4.0 x4 | ~3.85 GB/s | 約低 42% |
| Thunderbolt 4（JHL8440） | PCIe 3.0 x4 | ~2.57 GB/s | 約低 61% |
| Thunderbolt 3（Nvidia） | PCIe 3.0 x4 | ~2.36 GB/s | 約低 64% |

**關鍵觀察**：OCuLink PCIe 4.0 x4 實測約 6.64 GB/s，明顯領先同為 PCIe 4.0 x4、但需纜線協定封裝的 USB4 v1（3.85 GB/s，約 1.7 倍）與 Thunderbolt 5（5.57 GB/s）；對 PCIe 3.0 x4 的 Thunderbolt 4／3 更有 2 倍以上差距。僅 USB4 v2（80 Gbps 纜線，7.11 GB/s）能略為超越[^egpu-perf]。

---

## 耗損來源拆解

OCuLink 的耗損可分解為以下幾層：

```mermaid
graph LR
    A[PCIe 原始位元率] --> B["128b/130b 編碼<br/>約 -1.54%"]
    B --> C["TLP 標頭／CRC 等<br/>（依酬載而異）"]
    C --> D[可用吞吐量]
    C --> E["纜線／連接器插入損失<br/>（影響訊號完整性，非頻寬%）"]
    D --> F["系統／DRAM／CPU 開銷<br/>（量測工具差異）"]
```

### 1. 編碼開銷：約 1.5%

PCIe 3.0 / 4.0 使用 **128b/130b** 編碼，每 130 位元中有 2 位元為同步用，開銷約 **1.54%（＝2/130）**，較 PCIe 2.0 的 8b/10b（20% 開銷）大幅降低。因此可用吞吐量約為原始位元率的 **98.5%**[^wikipedia-pcie]。

換算每通道可用頻寬：PCIe 3.0 約 **0.985 GB/s**、PCIe 4.0 約 **1.969 GB/s**[^wikipedia-pcie]。

### 2. 傳輸層開銷

實際資料吞吐量還需扣除 PCIe 交易層封包（TLP）的標頭、CRC 與流量控制等額外負擔；這部分依酬載大小而異（較小的封包開銷比例較高），一般不超過數個百分點。這也是上表實測效率（約 73%–83%）未能達到理論 98.5% 的原因之一[^wikipedia-pcie][^egpu-perf]。

### 3. 量測工具與系統開銷

上表 OCuLink PCIe 4.0 x4 的 83% 效率，除了上述協定開銷外，還包含 CUDA-Z／AIDA64 量測方式差異，以及主機 DRAM、CPU 與驅動層的瓶頸，並非全部歸因於 OCuLink 本身[^egpu-perf]。

---

## 訊號完整性與插入損失（耗損的物理面）

頻寬效率之外，「耗損」亦可指**訊號在纜線與連接器上的衰減（insertion loss）**。PCI-SIG 的 OCuLink 規範屬連接器／纜線外型規範，其電氣要求須符合對應 PCIe 世代的通道預算；精確 dB 值屬會員限定文件，未公開[^connectortips]。

PCIe 各世代的端對端（bump-to-bump）通道插入損失預算如下（源自 PCI-SIG 會員 Astera Labs 針對 PCIe 架構的公開說明）[^asteralabs]：

| PCIe 世代 | 資料率 | 奈奎斯特頻率 | 總通道插入損失預算 |
|---|---|---|---|
| PCIe 3.0 | 8 GT/s | 4 GHz | **22 dB** |
| PCIe 4.0 | 16 GT/s | 8 GHz | **28 dB** |

其預算再分配給 root package、CEM 連接器、add-in card 與系統主機板等區段；OCuLink 通道即是在此預算內以纜線與連接器的插入損失取代部分板級走線[^asteralabs]。

> **註**：上述 22 dB／28 dB 為 PCIe Base Spec 的總通道預算，OCuLink 屬連接器／纜線外型規範，本身未公開精確 dB 值；實際 OCuLink 通道須自行分配走線、連接器與纜線的損失，確保合計不超過該世代預算。

### 被動纜線可達距離

依據上述損失預算，被動銅纜的可用長度會有以下大致關係（屬由預算推導的工程估計，非官方規範值）：

| 纜線型態 | 大致可達距離 |
|---|---|
| 被動銅纜（PCIe 3.0，22 dB 預算） | 約 1–2 m |
| 被動銅纜（PCIe 4.0，28 dB 預算） | 約 0.5–1 m |
| 主動纜線（含重定時器／重驅動器） | 可延伸至數公尺（機櫃內距離） |

速率越高、奈奎斯特頻率越高，單位長度衰減越大，被動可達距離越短。OCuLink-2 的外部應用被定位在「機櫃內與短機櫃排」等中短距離場景[^connectortips]。

### 重定時器／重驅動器方案

OCuLink 本質是 PCIe 電氣延伸，因此沿用與內部 PCIe 相同的訊號調理（signal conditioning）晶片。PCIe 3.0 的 OCuLink 以被動纜線即可達成，但 **PCIe 4.0／5.0** 因速率提高、通道預算更緊，長距離須改用重驅動器（redriver，只做線性等化、延遲極低）或重定時器（retimer，會重建時脈與資料、抖動更正但成本與延遲較高）[^connectortips]。

---

## 遊戲與實際應用的效率表現

依 TechPowerUp 的 PCIe 擴充性分析（以 RTX 4090 為測試平台），在**遊戲 FPS** 層面：

- **OCuLink PCIe 4.0 x4** 可達桌上型 PCIe 4.0 x16 的約 **90%** FPS
- **OCuLink PCIe 3.0 x4** 約為桌上型 PCIe 4.0 x16 的 **80%**

相對地，Thunderbolt 3/4 因纜線協定封裝，在不同傳輸區塊大小下會再損失約 **25%–64%**，直接影響 FPS、1% low 與整體順暢度[^egpu-perf][^techpowerup]。

實際建置案例（egpu.io 社群）：

- Lenovo Yoga Pro 7 + RTX 3070（64 Gbps OCuLink）：CUDA-Z H2D 約 5,800 MiB/s（50 cm 纜線），換 20 cm 纜線可望超過 6,300 MiB/s[^egpu-yoga]。
- ASUS ROG Flow X16 + RTX 4090（Minisforum DEG1 OCuLink）：AIDA64 寫入 6,641 MB/s，分別比 USB4 v1（3,846 MB/s）高約 73%、比 TB3（2,566 MB/s）高約 159%[^egpu-flow]。

---

## 結論

- **效率**：OCuLink 傳輸原生 PCIe，無纜線協定封裝，實測可達理論頻寬的 **約 73%–83%**；其中 PCIe 4.0 x4 約 83% 最佳。遊戲 FPS 可達桌機 PCIe 4.0 x16 的約 **90%**（PCIe 4.0 x4）／**80%**（PCIe 3.0 x4）。
- **耗損來源**：主要為 PCIe 協定的 **128b/130b 編碼（約 1.54%）** 與 **TLP 傳輸層開銷**，加上量測工具與系統瓶頸；**沒有**額外的協定轉換損失。
- **物理耗損（訊號）**：PCIe 3.0 的總通道插入損失預算為 **22 dB**、PCIe 4.0 為 **28 dB**；被動銅纜 PCIe 3.0 約可達 1–2 m、PCIe 4.0 縮短至約 0.5–1 m，更長距離需靠重驅動器／重定時器補償。
- **相對優勢**：同世代下 OCuLink 大幅優於 Thunderbolt 3/4，略勝 USB4 v1，僅在 Thunderbolt 5／USB4 v2 等 80 Gbps 新硬體上才被追近。

---

## 參考資料

[^oculink-wiki]: Wikipedia. (n.d.). PCI Express — PCI Express OCuLink. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/PCI_Express#PCI_Express_OCuLink

[^wikipedia-pcie]: Wikipedia. (n.d.). PCI Express. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/PCI_Express

[^asteralabs]: Astera Labs. (n.d.). PCI Express 5.0 architecture channel insertion loss budget (22 dB for Gen3, 28 dB for Gen4). Retrieved 2026-12-05, from https://www.asteralabs.com/resources/blog/pci-express-5-0-architecture-channel-insertion-loss-budget/

[^connectortips]: Cady, E. (2016). OCuLink connectors and cables support new PCIe standard. ConnectorTips. Retrieved 2026-12-05, from https://web.archive.org/web/20170313215047/http://www.connectortips.com/oculink-connectors-cables-support-new-pcie-standard/

[^tomshardware]: Parrish, K. (2013, June 28). PCIe for mobile launched; PCIe 3.1, 4.0 specs revealed. Tom's Hardware. Retrieved 2026-12-05, from https://www.tomshardware.com/news/M-PCIe-M.2-PCIe-3.1-PCIe-4.0-OCuLink,23259.html

[^egpu-perf]: eGPU.io. (n.d.). Bandwidth reference table (Builds — Performance). Retrieved 2026-12-05, from https://egpu.io/builds#perf

[^osmeta]: eGPU.io. (n.d.). OSMETA GK01 OCuLink eGPU review and installation guide. Retrieved 2026-12-05, from https://egpu.io/osmeta-oculink-egpu-review-and-installation-guide/

[^techpowerup]: TechPowerUp. (2022). NVIDIA GeForce RTX 4090 PCI-Express scaling. Retrieved 2026-12-05, from https://www.techpowerup.com/review/nvidia-geforce-rtx-4090-pci-express-scaling/28.html

[^egpu-flow]: eGPU.io. (2024). 2022 16" ASUS ROG Flow X16 (RTX3070Ti) + RTX 4090 @ 64Gbps-M.2x4 (Minisforum DEG1 OCuLink), Win11 24H2 — with OCuLink vs USB4 vs TB3 comparison. Retrieved 2026-12-05, from https://egpu.io/forums/builds/2022-16-asus-rog-flow-x16-rtx3070ti-r6k8ch-rtx-4090-64gbps-m-2x4-minisforum-deg1-oculink-win11-24h2-with-oculink-usb4-tb3-comparison/

[^egpu-yoga]: eGPU.io. (2025). 2025 14" Lenovo Yoga Pro 7 14IAH10 + RTX 3070 @ 64Gbps-M.2x4 (One Dock V2 OCuLink). Retrieved 2026-12-05, from https://egpu.io/forums/builds/2025-14-lenovo-yoga-pro-7-14iah10-cu216ch-rtx-3070-64gbps-m-2x4-one-dock-v2-win11-26h2/
