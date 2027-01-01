# Facebook Research（facebookresearch）三維重建相關專案調查

本報告整理 GitHub 組織 [`facebookresearch`](https://github.com/facebookresearch)（Meta／FAIR 旗下組織帳號）中，與三維重建（3D reconstruction）、幾何推論、深度估計、SfM（Structure from Motion）及 3D 生成相關的開源專案。資料來源為 2027-01-01 透過 GitHub 組織頁面與各專案首頁檢視所得；星號數（star count）為擷取當下的快照，會隨時間變動。

## 調查方法與範圍

- 檢視 `facebookresearch` 組織的儲存庫篩選結果（關鍵字 `3d`）與各專案首頁，確認專案存在與描述內容[^org3d][^org]。
- 僅收錄「與三維幾何重建直接相關」的專案：包含由 2D 影像推論相機姿態／深度／點雲／網格、3D 生成、3D 資料集與評測基準、以及重建流程常用的基礎工具庫。
- 排除純 3D 渲染／模擬器、語言模型 3D 推理、僅為追蹤器或音訊等邊界案例（於文末另註）。
- 部分星號數與描述取自各專案頁面，若為搜尋摘要來源則於文中標註「未逐一驗證」。

## 專案分類總覽

```mermaid
mindmap
  root((facebookresearch 三維重建))
    Feed-forward 幾何與 SfM
      vggt
      vggt-omega
      vggsfm
      map-anything
      fast3r
      loopmap
    單張影像與物件級 3D
      sam-3d-objects
      sam-3d-body
      GenIA
      ShapeR
      grog3d
      actionmesh / actionmeshv2
    深度與幾何基礎模型
      DepthLM_Official
      metadepth
      DistDepth
      VLM3
      projectaria_gen2_depth_from_stereo
    Gaussian Splatting 與 NeRF
      egocentric_splats
      volumetric_primitives
      Online-3DGS-Monocular
      nonrigid_nerf
      NeRF-Det
      Free-Range-Gaussians
    資料集與評測
      co3d
      uco3d
      omni3d
      efm3d
      hot3d
      embody-3d
    工具庫與基礎建設
      pytorch3d
      co-tracker
      projectaria_tools
      habitat-sim
```

## 一、Feed-forward 三維重建與 SfM（核心主線）

這組專案是 FAIR 近年的主力方向：以單一 Transformer 前向推論，直接從一張或多張影像輸出相機參數、深度、點雲與場景幾何。

| 專案 | 星號 | 說明 | 狀態 |
|---|---|---|---|
| [vggt](https://github.com/facebookresearch/vggt) | ~14,900 | CVPR 2025 最佳論文獎；VGGT: Visual Geometry Grounded Transformer，可從 1 張至數百張影像直接推論相機內外參、深度圖、點雲與 3D 點追蹤[^vggt] | 活躍 |
| [vggt-omega](https://github.com/facebookresearch/vggt-omega) | ~4,900 | CVPR 2026 Oral；VGGT 的後續版本（VGGT-Ω），提升解析度至 512px、加入文字對齊嵌入與訓練程式碼[^vggt-omega] | 活躍 |
| [map-anything](https://github.com/facebookresearch/map-anything) | ~4,400 | MapAnything：通用 feed-forward 公制三維重建，單一模型支援 SfM、相機校正、多視角立體、深度估計、深度補全、影像轉 3D 等 12 項以上任務[^map-anything] | 活躍 |
| [fast3r](https://github.com/facebookresearch/fast3r) | ~1,600 | CVPR 2025；Fast3R：單次前向即可重建 1000 張以上影像[^fast3r] | 已封存（2026-07） |
| [vggsfm](https://github.com/facebookresearch/vggsfm) | ~1,400 | CVPR 2024；VGGSfM：以深度學習為基礎的 SfM，從影像序列還原相機姿態與三維結構[^vggsfm] | 活躍 |
| [loopmap](https://github.com/facebookresearch/loopmap) | ~918 | LoopMap：把預訓練前向 Transformer（VGGT-Ω）反覆迴圈執行，以迭代方式精修相機姿態與深度[^loopmap] | 活躍 |

重點觀察：

- **VGGT 與 VGGT-Ω 是兩個獨立儲存庫**。VGGT 的 README 明確指出 VGGT-Ω 是其「下一步」，且 LoopMap 建構在 VGGT-Ω 之上，而非原始 VGGT[^vggt][^loopmap]。
- `fast3r` 已於 2026 年 7 月封存，顯示前向式重建的世代更迭速度極快（Fast3R → VGGT → VGGT-Ω）[^fast3r]。

## 二、單張影像與物件級 3D 重建／生成

| 專案 | 星號 | 說明 | 狀態 |
|---|---|---|---|
| [sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects) | ~8,000 | SAM 3D Objects：從單張影像還原完整 3D 形狀、貼圖與佈局的基礎模型，輸出 Gaussian splat 與網格[^sam-3d-objects] | 活躍 |
| [sam-3d-body](https://github.com/facebookresearch/sam-3d-body) | ~4,400 | SAM 3D Body（3DB）：可提示的單張影像全身 3D 人體網格還原（HMR）基礎模型[^sam-3d-body] | 活躍 |
| [ShapeR](https://github.com/facebookresearch/ShapeR) | ~901 | ShapeR：從隨手拍攝的影像序列做穩健條件式 3D 形狀生成，使用 SLAM 與 rectified flow transformer 輸出公制形狀[^shaper] | 活躍 |
| [actionmeshv2](https://github.com/facebookresearch/actionmeshv2) | ~550 | ActionMeshV2：由影片生成動畫網格或動畫 3D Gaussians（Video → 4D）[^actionmeshv2] | 活躍 |
| [actionmesh](https://github.com/facebookresearch/actionmesh) | ~520 | ActionMesh 前一代版本，影片轉動畫網格[^actionmesh] | 活躍 |
| [GenIA](https://github.com/facebookresearch/GenIA) | ~162 | GenIA：於推論時以測試時間輸入對齊 SAM 3D Objects 先驗，無需重新訓練即可從單張影像／少視角／單眼影片重建完整且對齊輸入的 3D 物件[^genia] | 活躍 |
| [grog3d](https://github.com/facebookresearch/grog3d) | ~135 | Grog3D：從稀疏視角（一張或多張未定位影像）生成完整場景網格，將 3D 生成器錨定於前向重建器的點上[^grog3d] | 活躍 |

## 三、深度、相機與幾何基礎模型

| 專案 | 星號 | 說明 | 狀態 |
|---|---|---|---|
| [DepthLM_Official](https://github.com/facebookresearch/DepthLM_Official) | ~376 | ICLR 2026 Oral；視覺語言模型用於深度估計與 3D 場景理解[^depthlm] | 活躍 |
| [VLM3](https://github.com/facebookresearch/VLM3) | ~458 | NeurIPS 2026；VLM³：視覺語言模型作為原生 3D 學習者，涵蓋影像匹配、深度估計、相機姿態估計[^vlm3] | 活躍 |
| [DistDepth](https://github.com/facebookresearch/DistDepth) | ~236 | CVPR 2022；從立體序列做自監督單眼室內深度估計[^distdepth] | 活躍（舊） |
| [projectaria_gen2_depth_from_stereo](https://github.com/facebookresearch/projectaria_gen2_depth_from_stereo) | ~118 | Project Aria Gen2 裝置的立體深度教學與工具（rectification + Foundation Stereo）[^aria-depth] | 活躍 |
| [metadepth](https://github.com/facebookresearch/metadepth) | ~93 | Meta Reality Labs 的輕量影像轉 3D 幾何基礎模型，涵蓋單眼深度、點圖與表面法向量，包含 HyDen（ICLR 2026）[^metadepth] | 活躍 |

## 四、Gaussian Splatting、NeRF 與體積表徵

| 專案 | 星號 | 說明 | 狀態 |
|---|---|---|---|
| [nonrigid_nerf](https://github.com/facebookresearch/nonrigid_nerf) | ~361 | NR-NeRF：從單眼影片重建與新視角合成動態場景的非剛性 NeRF[^nonrigid-nerf] | 已封存（2023-10） |
| [NeRF-Det](https://github.com/facebookresearch/NeRF-Det) | ~298 | ICCV 2023；以 NeRF 作為幾何感知體積表徵，端到端進行多視角 3D 物件偵測[^nerf-det] | 已封存（2025-05） |
| [volumetric_primitives](https://github.com/facebookresearch/volumetric_primitives) | ~164 | 「Don't Splat Your Gaussians」：以體積射線追蹤基本元建立散射／自發光介質，搭配 Mitsuba 渲染器[^volumetric-primitives] | 活躍 |
| [egocentric_splats](https://github.com/facebookresearch/egocentric_splats) | ~151 | SIGGRAPH 2025；以第一人稱（egocentric）相機錄影做擬真場景重建，Gaussian Splatting 結合視覺慣性 bundle adjustment（含 VIBA）[^egocentric-splats] | 活躍 |
| [Online-3DGS-Monocular](https://github.com/facebookresearch/Online-3DGS-Monocular) | ~147 | SIGGRAPH 論文；單眼線上 3D 重建與細節保留，使用 3D Gaussian Splatting[^online-3dgs] | 活躍 |
| [Free-Range-Gaussians](https://github.com/facebookresearch/Free-Range-Gaussians) | ~3 | ECCV 2026；非網格對齊的生成式 3D Gaussian 重建[^free-range] | 新專案（星號極低） |

## 五、3D 資料集與評測基準

| 專案 | 星號 | 說明 |
|---|---|---|
| [uco3d](https://github.com/facebookresearch/uco3d) | ~1,400 | Uncommon Objects in 3D 資料集，補充 CO3D 所缺的罕見物件，授權 CC BY 4.0[^uco3d] |
| [co3d](https://github.com/facebookresearch/co3d) | ~1,200 | Common Objects in 3D（CO3Dv2）工具，約 50 類真實物件的多視角影像、深度、遮罩與點雲，是三維重建常用基準[^co3d] |
| [omni3d](https://github.com/facebookresearch/omni3d) | ~853 | Omni3D 大幅 3D 物件偵測基準與 Cube R-CNN 模型[^omni3d]（已封存，2025-08） |
| [hot3d](https://github.com/facebookresearch/hot3d) | ~302 | CVPR 2025；HOT3D：第一人稱多視角影片中的手部與物件 3D 追蹤資料集與程式碼[^hot3d] |
| [embody-3d](https://github.com/facebookresearch/embody-3d) | ~280 | Embody 3D 資料集工具（3D 人體掃描）[^embody-3d] |
| [efm3d](https://github.com/facebookresearch/efm3d) | ~189 | EFM3D：評量第一人稱 3D 基礎模型進展的基準與資料集[^efm3d] |

## 六、工具庫與基礎建設

| 專案 | 星號 | 說明 |
|---|---|---|
| [pytorch3d](https://github.com/facebookresearch/pytorch3d) | ~10,000 | FAIR 的 3D 深度學習元件庫，提供可微分渲染、3D 運算子、IO 與 Implicitron 神經渲染框架，是上述多數專案的共用基礎[^pytorch3d] |
| [co-tracker](https://github.com/facebookresearch/co-tracker) | ~5,300 | CoTracker：影片中任意像素點追蹤模型（CoTracker3），常用於重建流程的對應點與軌跡提取[^co-tracker] |
| [projectaria_tools](https://github.com/facebookresearch/projectaria_tools) | ~881 | 操作 Project Aria 資料的 C++／Python 開源工具包（Apache 2.0），含 SLAM／VIO、點雲與手部追蹤相關資料介面[^aria-tools] |
| [habitat-sim](https://github.com/facebookresearch/habitat-sim) | ~3,800 | 高效能 3D 模擬器，用於具身 AI；非重建演算法，但常作為 3D 場景資料的載體[^habitat-sim]（已封存） |

## 七、邊界與早期專案備註

- **PoseDiffusion**（~767 星，已封存）：以擴散模型做相機姿態估計與 bundle adjustment，屬 VGGT 系譜的前身，已封存[^posediffusion]。
- **MCC**（~653 星，2023-10 封存）：Multiview Compressive Coding，Transformer 式的多視角 3D 重建[^mcc]。
- **Large-Sparse-Reconstruction-Model（LSRM）**（~137 星）：從稀疏 2D 視角生成高保真、可重光照的 3D 數位孿生[^lsrm]。
- **ViewDiff**（~381 星，已封存）：CVPR 2024，由生成模型產生多視角一致的 3D 物件影像[^viewdiff]。
- **surround**（~153 星）：由稀疏視角產生可控制相機的 360° 影片（3D-aware 新視角合成）[^surround]。
- 低星號（<100）但相關者：`metadepth`（93）、`AnimalAvatar`（89）、`AutoPartGen`（73）、`easy3d`（31）、`r3d`（19）、`shoot-bounce-3d`（7）[^org3d]。星號過低者多為新發表論文之程式碼釋出，評估時應以論文與維護狀況為準。

## 綜合觀察

```mermaid
flowchart LR
    A[多視角影像] --> B[feed-forward 重建<br/>VGGT / VGGT-Ω / MapAnything / VGGSfM / Fast3R]
    A --> C[前向重建 + 迭代精修<br/>LoopMap]
    A --> D[純幾何最佳化<br/>COLMAP 類方法]
    B --> E[相機姿態 / 深度 / 點雲]
    E --> F[物件級重建<br/>SAM 3D Objects / ShapeR / GenIA]
    E --> G[場景級生成<br/>Grog3D / LSRM]
    E --> H[Gaussian Splatting 表徵<br/>egocentric_splats / Online-3DGS-Monocular]
    F --> I[資料集與評測<br/>CO3D / UCO3D / Omni3D / EFM3D]
    H --> I
```

1. **前向式模型已成主流**：從 VGGSfM（2024）到 VGGT（2025 最佳論文）再到 VGGT-Ω（2026 Oral），FAIR 的路線是以端到端 Transformer 取代傳統 SfM/MVS 管線；`fast3r` 的封存與 `loopmap` 的出現，顯示單次前向已被「前向 + 迭代精修」接續[^fast3r][^loopmap]。
2. **物件級 3D 與場景級重建分工明確**：`sam-3d-objects` 處理單張影像的物件本體，`grog3d`、`GenIA` 負責把先驗對齊到多視角觀測上，補齊場景或遮擋區域。
3. **Gaussian Splatting 多用於「表徵與渲染」而非純重建**：`egocentric_splats`、`Online-3DGS-Monocular` 的目的是擬真新視角與線上重建，而非公制幾何精度。
4. **資料集仍以 CO3D／UCO3D 為核心**：兩者合計約 2,600 星，是物件級重建與相機姿態評測的主要公開資料來源[^co3d][^uco3d]。
5. **維護狀態差異大**：NeRF 時期專案（`nonrigid_nerf`、`NeRF-Det`、`MCC`、`PoseDiffusion`）多已封存；2025–2026 年的專案仍在活躍更新。

## 來源查證說明

- 星號數為 2027-01-01 檢視之快照，僅供相對比較，不宜作為精確數值引用。
- VGGT-Ω、LoopMap、Grog3D、GenIA、ShapeR、DepthLM、VLM3、API 相關專案之描述來自專案首頁；`metadepth`、`free-range`、`r3d` 等低星號專案未逐一深度查證其實際功能，僅依首頁描述摘錄[^org3d]。
- 部分專案（例如 `NeuralRecon`）曾被誤認為屬於本組織，實際上位於其他帳號（`zju3dv`），已排除[^org3d]。

[^org]: Meta Platforms, Inc. (n.d.). *facebookresearch* [GitHub organization]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch
[^org3d]: Meta Platforms, Inc. (n.d.). *Repositories search results for "3d"* [GitHub search results]. GitHub. Retrieved 2027-01-01, from https://github.com/orgs/facebookresearch/repositories?q=3d
[^vggt]: Meta Platforms, Inc. (n.d.). *VGGT: Visual Geometry Grounded Transformer* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/vggt
[^vggt-omega]: Meta Platforms, Inc. (n.d.). *VGGT Omega* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/vggt-omega
[^map-anything]: Meta Platforms, Inc. (n.d.). *MapAnything: Universal Feed-Forward Metric 3D Reconstruction* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/map-anything
[^fast3r]: Meta Platforms, Inc. (n.d.). *Fast3R: Towards 3D Reconstruction of 1000+ Images in One Forward Pass* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/fast3r
[^vggsfm]: Meta Platforms, Inc. (n.d.). *VGGSfM: Visual Geometry Grounded Deep Structure From Motion* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/vggsfm
[^loopmap]: Meta Platforms, Inc. (n.d.). *LoopMap: Structure-from-Motion by Looping a Feedforward Transformer* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/loopmap
[^sam-3d-objects]: Meta Platforms, Inc. (n.d.). *SAM 3D Objects* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/sam-3d-objects
[^sam-3d-body]: Meta Platforms, Inc. (n.d.). *SAM 3D Body* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/sam-3d-body
[^shaper]: Meta Platforms, Inc. (n.d.). *ShapeR: Robust Conditional 3D Shape Generation from Casual Captures* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/ShapeR
[^actionmeshv2]: Meta Platforms, Inc. (n.d.). *ActionMeshV2* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/actionmeshv2
[^actionmesh]: Meta Platforms, Inc. (n.d.). *ActionMesh* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/actionmesh
[^genia]: Meta Platforms, Inc. (n.d.). *GenIA: Generative Reconstruction with Test-Time Input Alignment* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/GenIA
[^grog3d]: Meta Platforms, Inc. (n.d.). *Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/grog3d
[^depthlm]: Meta Platforms, Inc. (n.d.). *DepthLM_Official* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/DepthLM_Official
[^vlm3]: Meta Platforms, Inc. (n.d.). *VLM3: Vision Language Models Are Native 3D Learners* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/VLM3
[^distdepth]: Meta Platforms, Inc. (n.d.). *DistDepth: Toward Practical Monocular Indoor Depth Estimation* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/DistDepth
[^aria-depth]: Meta Platforms, Inc. (n.d.). *projectaria_gen2_depth_from_stereo* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/projectaria_gen2_depth_from_stereo
[^metadepth]: Meta Platforms, Inc. (n.d.). *MetaDepth* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/metadepth
[^nonrigid-nerf]: Meta Platforms, Inc. (n.d.). *Non-Rigid Neural Radiance Fields* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/nonrigid_nerf
[^nerf-det]: Meta Platforms, Inc. (n.d.). *NeRF-Det* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/NeRF-Det
[^volumetric-primitives]: Meta Platforms, Inc. (n.d.). *Don't Splat Your Gaussians: Volumetric Primitives* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/volumetric_primitives
[^egocentric-splats]: Meta Platforms, Inc. (n.d.). *egocentric_splats: Photoreal Scene Reconstruction from an Egocentric Camera* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/egocentric_splats
[^online-3dgs]: Meta Platforms, Inc. (n.d.). *Online-3DGS-Monocular: Monocular Online Reconstruction with Enhanced Detail Preservation* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/Online-3DGS-Monocular
[^free-range]: Meta Platforms, Inc. (n.d.). *Free-Range Gaussians* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/Free-Range-Gaussians
[^uco3d]: Meta Platforms, Inc. (n.d.). *Uncommon Objects in 3D* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/uco3d
[^co3d]: Meta Platforms, Inc. (n.d.). *Tooling for the Common Objects In 3D dataset* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/co3d
[^omni3d]: Meta Platforms, Inc. (n.d.). *Omni3D: A Large Benchmark and Model for 3D Object Detection in the Wild* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/omni3d
[^hot3d]: Meta Platforms, Inc. (n.d.). *HOT3D: Hand and Object Tracking in 3D from Egocentric Multi-View Videos* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/hot3d
[^embody-3d]: Meta Platforms, Inc. (n.d.). *Embody 3D Dataset* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/embody-3d
[^efm3d]: Meta Platforms, Inc. (n.d.). *EFM3D: A Benchmark for Measuring Progress Towards 3D Egocentric Foundation Models* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/efm3d
[^pytorch3d]: Meta Platforms, Inc. (n.d.). *PyTorch3D: FAIR's library of reusable components for deep learning with 3D data* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/pytorch3d
[^co-tracker]: Meta Platforms, Inc. (n.d.). *CoTracker: A model for tracking any point on a video* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/co-tracker
[^aria-tools]: Meta Platforms, Inc. (n.d.). *projectaria_tools* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/projectaria_tools
[^habitat-sim]: Meta Platforms, Inc. (n.d.). *habitat-sim* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/habitat-sim
[^posediffusion]: Meta Platforms, Inc. (n.d.). *PoseDiffusion* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/PoseDiffusion
[^mcc]: Meta Platforms, Inc. (n.d.). *MCC: Multiview Compressive Coding for 3D Reconstruction* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/MCC
[^lsrm]: Meta Platforms, Inc. (n.d.). *Large-Sparse-Reconstruction-Model* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/Large-Sparse-Reconstruction-Model
[^viewdiff]: Meta Platforms, Inc. (n.d.). *ViewDiff* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/ViewDiff
[^surround]: Meta Platforms, Inc. (n.d.). *surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/surround
