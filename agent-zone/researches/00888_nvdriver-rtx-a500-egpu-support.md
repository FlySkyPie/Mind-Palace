# nvdriver 是否支援 ADLINK Pocket AI（NVIDIA RTX A500 eGPU）？

## 摘要

**結論：架構上相容，但未經個別驗證，且 eGPU（Thunderbolt 外接）情境支援尚未完成。**

`nvdriver` 是一套以 Rust 撰寫的 Linux 核心驅動程式，目標為 NVIDIA 專有驅動的開放原始碼替代品，其 GPU 支援矩陣涵蓋 Ampere（`GA10x`）世代[^repo]。ADLINK Pocket AI（型號 `EGX-TBT-A500`）所使用的 NVIDIA RTX A500 屬於 **Ampere `GA107`** 晶片[^adlink]。此晶片家族在 nvdriver 中已有部分 SKU 經實機驗證（例如 RTX A400 `GA107GL`），因此 A500 在架構層面應可被涵蓋；然而 README 與支援矩陣中**從未提及 RTX A500**，也未收錄於已驗證清單[^readme]。此外，Pocket AI 是透過 Thunderbolt 3 外接的 eGPU[^adlink]，而 nvdriver 對此類外接／熱插拔情境的支援仍屬未實作或未經驗證的狀態[^issue546]。

| 問題 | 結論 |
|---|---|
| 專案定位 | NVIDIA GPU 的開放原始碼 Linux 核心驅動（`nvidia_rs.ko`），Rust `#![no_std]` 撰寫[^repo] |
| 專案人氣 | 約 7.2k 星[^repo] |
| A500 晶片架構 | NVIDIA Ampere `GA107`（4 GB GDDR6，Thunderbolt 3 eGPU）[^adlink] |
| Ampere `GA10x` 是否支援 | 是，屬支援目標架構[^readme] |
| `GA107` 是否經實機驗證 | 部分 SKU 是（`GA107M`、`GA107GL`）[^readme] |
| RTX A500 是否被個別提及／驗證 | 否[^readme] |
| eGPU／Thunderbolt 熱插拔 | 尚未實作或驗證（enhancement）[^issue546] |

## 研究對象簡介

### nvdriver 專案

`nvdriver`（`github.com/nvdriver/nvdriver`）是一套乾淨室（clean-room）實作、以 Rust 撰寫的 Linux 核心驅動程式，產出的核心模組為 `nvidia_rs.ko`，採用 MIT 授權[^repo]。其目標是成為 NVIDIA 專有核心驅動的替代品，涵蓋 Linux 硬體支援、CUDA 運算、3D 圖形（Vulkan／OpenGL）以及桌面影像輸出（Wayland／X11／KMS）[^repo]。

該驅動強調去除專有驅動的人工軟體限制，例如啟用 PCIe 與 BAR1 P2P、預設 Resizable BAR1、原生 Linux `dma-buf`、不受限的 NVENC 工作階段、在挖礦卡上完整運算，以及免 GRID 授權的 vGPU／SR-IOV 等[^repo]。其支援的 GPU 世代相當廣泛，從 Maxwell、Pascal、Volta、Turing、Ampere、Hopper、Ada Lovelace、Blackwell 一路到 Rubin，皆以同一套程式碼涵蓋[^repo]。

### ADLINK Pocket AI 與 NVIDIA RTX A500

ADLINK Pocket AI（型號 `EGX-TBT-A500`）是一款可攜式、隨插即用的外接 GPU（eGPU）加速器，透過 Thunderbolt 3.0（PCIe 3.0 x4，最高 40 Gb/s）連接，可相容於 Thunderbolt 4 的 USB-C 介面[^adlink]。其核心 GPU 為 NVIDIA RTX A500，架構為 **NVIDIA Ampere `GA107`**[^adlink]。

主要規格如下[^adlink]：

| 項目 | 規格 |
|---|---|
| GPU 架構 | NVIDIA Ampere `GA107` |
| CUDA 核心 | 2,048 |
| Tensor 核心 | 64 |
| RT 核心 | 16 |
| 基礎／加速時脈 | 435 MHz / 1,335 MHz |
| FP32 效能 | 6.54 TFLOPS |
| INT8 推論 | 100 TOPS（Dense） |
| 顯示記憶體 | 4 GB GDDR6 |
| 記憶體頻寬 | 96 GB/s |
| TGP | 25 W |
| 介面 | Thunderbolt 3.0（PCIe 3.0 x4） |
| 作業系統支援 | Windows 10 / 11、Linux（Linux 不支援熱插拔）[^adlink] |
| 電源 | 需 USB-C PD，15V / 45W 以上 |

需特別注意：ADLINK 於產品頁面明確標示 **Linux 環境不支援熱插拔（no hot-plug）**[^adlink]。

## nvdriver 對 Ampere `GA10x` 的支援

根據 nvdriver README 的 GPU 支援矩陣，Ampere 世代相關列如下（節錄）[^readme]：

| 支援矩陣分類 | 晶片 | 核心／CUDA／圖形／顯示 狀態 |
|---|---|---|
| Ampere Datacenter HBM（`A100`、`A800`、`A30`） | `GA100` | 75% / 75% / n/a / n/a（A100 已驗證） |
| Ampere Datacenter PCIe Headless（`A16`、`A10`、`A10G`、`A2`） | `GA102` / `GA107` | 25% / 25% / 25% / n/a |
| Ampere Workstation & Display Datacenter（`A40`、`RTX A6000`–`A400`） | `GA102`–`GA107` | 75% / 75% / 25% / 25%（RTX A4500、A400 已驗證） |
| GeForce RTX 30 系列（`3090 Ti`–`3050`） | `GA102`–`GA107` | 75% / 75% / 75% / 75% |
| Ampere Mining（`CMP 170HX` 等） | `GA100` / `GA102` / `GA104` | 75% / 75% / 25% / n/a |

其中與 A500 最相關的是 **Ampere Workstation & Display Datacenter** 一列：它涵蓋 `GA102`–`GA107` 晶片，且狀態註記為「已在 RTX A4500（`GA102GL`）與 RTX A400（`GA107GL`）上實機驗證」[^readme]。由於 `GA107GL` 與 A500 同屬 `GA107` 晶片家族，這代表 nvdriver 對 A500 的底層矽晶支援具備相當的基礎[^readme]。

在 `GA107M`（行動版）方面，RTX 3050／3050 Ti Laptop 已被列為「已實機驗證（`GA107M`）」，包含開機啟動與 CUDA 驗證[^readme]。nvdriver 亦提供 `ga10x_gsp=1` 模組參數（預設開啟），用於以 GSP-RM 方式啟動所有 Turing 至 Blackwell 世代（含 `GA100`／`GA10x`）的 GPU[^readme]。

社群回報的 `GA107` 實機案例也可佐證架構已可運作[^issue546][^issue629]：

- RTX 3050 Ti Laptop（`GA107M`，PCI ID `10de:25a0`）：首度於筆電 `GA10x` 上達成完整 `nvidia-smi` 與 CUDA 驅動 API 運作。
- RTX 3050 Mobile（`GA107M`，PCI ID `10de:25a2`）：完整實機 bring-up、GSP-RM 開機、CUDA smoke test 通過。
- RTX A400（`GA107GL`，PCI ID `10de:25b2`）：在 Proxmox VFIO 環境下通過 CUDA `vectorAdd` 與統一記憶體測試，效能與專有驅動差距在 ±1.2% 以內。

## 是否明確支援 RTX A500？

**沒有明確支援紀錄。** 在 nvdriver 的 README 全文與 GPU 支援矩陣中，**完全未出現**「RTX A500」、「A500」、「A1000」、「Thunderbolt」、「eGPU」或「external GPU」等字樣[^readme]。A500 也未收錄於任何「已驗證（verified）」清單中[^readme]。

換言之：

- **架構層面**：A500 使用 `GA107` 矽晶，與已驗證的 `GA107GL`／`GA107M` SKU 同源，理論上落在 nvdriver 的支援範圍內[^readme][^adlink]。
- **SKU 層面**：A500 從未被個別測試或驗證，無法保證一定能正常運作[^readme]。

## eGPU／Thunderbolt 情境的限制

Pocket AI 的使用情境是「Thunderbolt 外接 GPU」，而這正是 nvdriver 目前的弱點。社群 issue #546 記錄了以 Thunderbolt 3 外接 GPU 的使用案例[^issue546]：

- **開機後載入（late module load）**：在系統開機後、eGPU 已連接的情況下載入 `nvidia_rs.ko`，預期可運作（安裝腳本未強制開機時載入），但此情境**尚未經維護者驗證**[^issue546]。
- **意外熱移除（surprise hot-unplug）**：**目前尚未處理**。回報者指出專有 `nvidia.ko` 在意外移除時會陷入迴圈（需重新開機），並請求 nvdriver 能乾淨處理；該 issue 被標記為 `enhancement`，狀態為 Backlog，尚無維護者回應是否計劃支援[^issue546]。

此限制與 ADLINK 官方對 Linux「不支援熱插拔」的說明相互呼應[^adlink]。實務上，行動工作室等應用會以 Linux 筆電搭配 nvdriver 的 eGPU 情境為主，這方面的支援仍待補強[^issue546]。

其他已知限制包括[^readme][^issue546]：

1. **桌面影像輸出仍在開發中**：原生顯示輸出（`nvidia_rs_modeset.ko`、`nvidia_rs_drm.ko`）尚在建立，VBIOS DCB 連接器列舉、KMS CRTC/plane、DP/HDMI 連結訓練、EDID 等仍待完成。
2. **主顯示 GPU 問題**：當 `GA107` 為系統唯一顯示裝置（無內顯）時，引擎初始化可能回傳 `NV_ERR_NOT_SUPPORTED`（0x56），導致 CUDA 無法使用（如 RTX 3050 8GB 案例）。改用無頭（headless）設定或 VFIO 直通似乎可繞過此問題。
3. **GSP 韌體版本偵測**：`driver_version=auto` 有時無法在首次開啟時找到正確的 GSP 韌體，需明確指定 `driver_version=<版本>`。

## 結論

1. nvdriver 在架構上涵蓋 Ampere `GA10x`，而 RTX A500 即為 `GA107` 晶片，因此**具備被支援的技術基礎**[^readme][^adlink]。
2. 但 nvdriver **從未個別驗證 RTX A500**，也在文件中完全未提及該型號[^readme]。
3. Pocket AI 依賴的 **Thunderbolt eGPU 熱插拔情境尚未實作或驗證**，是實際部署時最主要的風險點[^issue546][^adlink]。

**建議**：若打算在 Linux 上以 nvdriver 驅動 Pocket AI，應預期需要自行驗證與除錯，尤其是在外接與熱插拔行為上；建議先以開機後載入、避免熱插拔的方式測試，並留意 `GA107GL` 同源的 RTX A400 案例作為參考[^issue629]。

## 參考資料

[^repo]: nvdriver. (n.d.). nvdriver: Open-source NVIDIA Linux kernel driver. GitHub. Retrieved 2026-12-06, from https://github.com/nvdriver/nvdriver

[^readme]: nvdriver. (n.d.). README — GPU Support Matrix. GitHub. Retrieved 2026-12-06, from https://github.com/nvdriver/nvdriver/blob/master/README.md

[^adlink]: ADLINK Technology. (n.d.). Pocket AI with NVIDIA RTX A500 eGPU. Retrieved 2026-12-06, from https://www.adlinktech.com/tw/pocket-ai-with-nvidia-rtx-a500-egpu

[^issue546]: nvdriver. (n.d.). eGPU over Thunderbolt 3 (Issue #546). GitHub. Retrieved 2026-12-06, from https://github.com/nvdriver/nvdriver/issues/546

[^issue629]: nvdriver. (n.d.). RTX A400 (GA107GL) field report (Issue #629). GitHub. Retrieved 2026-12-06, from https://github.com/nvdriver/nvdriver/issues/629
