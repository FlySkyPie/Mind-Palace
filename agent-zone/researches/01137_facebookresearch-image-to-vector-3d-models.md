# Facebook Research（facebookresearch）「影像轉向量式 3D 模型」相關專案調查

本報告聚焦於 GitHub 組織 [`facebookresearch`](https://github.com/facebookresearch)（Meta／FAIR 旗下組織帳號）中，與「由影像生成或重建結構化、可編輯、向量式／零件式 3D 模型」相關的開源專案。此處的「向量式 3D 模型」指具有明確結構、可分別編輯的 3D 表示（如零件、參數化人形骨架、SVG 式圖層、物件關係圖等），而非無結構的高密度三角網格或雜亂點雲。

本報告討論的對象為「影像轉 3D」相關專案中，輸出屬於結構化、可編輯表示者。為界定範圍，亦檢視本組織中輸出稠密表徵（點雲、深度、高斯濺射、無結構網格）的專案，如 VGGT、VGGT-Ω、MapAnything、Fast3R、VGGSfM、LoopMap、SAM 3D Objects、SAM 3D Body、ShapeR、ActionMesh、ActionMeshV2、GenIA、Grog3D、DepthLM、VLM3、DistDepth、MetaDepth、nonrigid_nerf、NeRF-Det、volumetric_primitives、egocentric_splats、Online-3DGS-Monocular、Free-Range-Gaussians、CO3D、UCO3D、Omni3D、HOT3D、EFM3D、Embody 3D、PyTorch3D、CoTracker、projectaria_tools、Habitat-Sim、PoseDiffusion、MCC、LSRM、ViewDiff、surround 等；這些專案因輸出非向量式／非零件式表示，僅作為範圍界定的背景，不列入本報告的推薦清單。本報告主體聚焦於結構化表徵專案。資料擷取日期為 2027-01-01；星號數為當日快照[^org]。

## 調查方法

- 以 GitHub 組織頁面搜尋關鍵字：`cad`、`vector`、`svg`、`sketch`、`parametric`、`primitive`、`part`、`mesh`、`shape`、`generation`、`image-to-3d`、`editable`、`programmatic` 等組合，逐一檢視結果[^search-cad][^search-vector][^search-mesh][^search-shape][^search-part][^search-gen]。
- 針對候選專案開啟首頁核對星號、描述、授權與封存狀態[^meshflow][^autopartgen][^pix2vec][^doodlergan][^analytic][^pifuhd][^mhr][^meshrcnn][^deepsdf][^deephandmesh]。
- 同步查證「台灣或學界常被誤認為屬於本組織」的專案是否存在，並明確標示排除原因。

## 核心結論（先講重點）

1. **`facebookresearch` 目前沒有任何以「parametric CAD 重建」或「SVG 向量轉 3D」為明確主題的公開儲存庫**。相關研究（如 VGGT-CAD、CAD2Program）出自其他團隊（ManyCore Research），並非本組織所釋出[^vggt-cad][^cad2program]。
2. **與需求最接近的公開專案是 `AutoPartGen`**（NeurIPS 2025）：可由單張物件影像自迴歸生成「一組可分離的零件網格」，輸出每個零件各自的 GLB，屬於結構化、可編輯的 3D 表示[^autopartgen]。
3. **`meshflow`**（CVPR 2026 Highlight）主打「藝術化乾淨網格」生成，具結構化 MeshVAE 潛空間，但其輸入為幾何（網格／點雲）加可選參考影像，並非單純影像轉 3D[^meshflow]。
4. **Meta 3D AssetGen／Meta 3D Gen 均未釋出程式碼**，僅有論文與專案頁面[^assetgen][^meta3dgen]。
5. 其餘與「結構化 3D 表徵」（零件、參數化人形、物件圖）相關者多為較早期或封存專案，如 `Mesh R-CNN`、`DeepSDF`、`DeepHandMesh`、`MHR`。

```mermaid
flowchart TB
    subgraph 結構化程度高
      A[AutoPartGen<br/>影像 → 可分離零件網格]
      B[Mesh R-CNN<br/>影像 → 物件關係圖 + 網格]
      C[MHR<br/>參數化人形骨架模型]
    end
    subgraph 結構化程度中
      D[meshflow<br/>幾何+參考影像 → 藝術化網格]
      E[DeepSDF<br/>隱式場形狀表示]
      F[DeepHandMesh<br/>手部網格模型]
    end
    subgraph 僅 2D 向量或渲染
      G[pix2vec<br/>影像 → 向量圖層]
      H[DoodlerGAN<br/>零件式草圖生成]
      I[AnalyticTextXR<br/>向量圖形 AR/VR 渲染]
    end
```

## 一、最相關：零件式／結構化 3D 生成

| 專案 | 星號 | 說明 | 出版／狀態 |
|---|---|---|---|
| [AutoPartGen](https://github.com/facebookresearch/AutoPartGen) | ~73 | AutoPartGen：自迴歸式的 3D 零件生成與探索。可由**單張物件影像**、索引零件遮罩、物件網格或其組合，自迴歸生成一組可分離的零件網格（每個零件各自輸出 GLB），屬於結構化、可逐件編輯的 3D 表示；為 NeurIPS 2025 論文的重新實作[^autopartgen] | NeurIPS 2025；活躍 |
| [meshflow](https://github.com/facebookresearch/meshflow) | ~596 | MeshFlow：以 MeshVAE 與 flow-based diffusion transformer 產生「具藝術家風格」的乾淨網格，約 1 秒即可完成；輸入為幾何（網格／點雲）與**可選參考影像**，重點在網格風格化與重建品質，而非從影像完整重建[^meshflow] | CVPR 2026 Highlight；活躍 |
| [meshrcnn](https://github.com/facebookresearch/meshrcnn) | ~1.2k | Mesh R-CNN（ICCV 2019）：從單張影像先預測物件關係／邊界框，再生成各物件的網格，是「結構化圖 → 網格」路線的早期代表，輸出包含物件層級結構[^meshrcnn] | ICCV 2019；**已封存**（2026-12-14） |

> **星號提醒**：`AutoPartGen` 星號僅 73，但其為 fb 組織內唯一直接針對「影像 → 零件化 3D」的公開釋出，屬小眾但精準的專案，仍值得納入[^autopartgen]。

## 二、參數化／隱式結構化 3D 表示

| 專案 | 星號 | 說明 | 出版／狀態 |
|---|---|---|---|
| [DeepSDF](https://github.com/facebookresearch/DeepSDF) | ~1.6k | DeepSDF：以連續有號距離函數（SDF）學習形狀表示。雖為隱式表示而非顯式向量，但屬「參數化／可編輯形狀表徵」的經典基礎[^deepsdf] | CVPR 2019；已封存（2023-10-31） |
| [MHR](https://github.com/facebookresearch/MHR) | ~980 | Momentum Human Rig：Meta 開發的解剖學參數化全身數位人模型，含參數化骨架、蒙皮網格、身體與臉部 blendshape 等，為高度特化的參數化 3D 資產[^mhr] | arXiv 2025；活躍 |
| [DeepHandMesh](https://github.com/facebookresearch/DeepHandMesh) | ~100 | DeepHandMesh（ECCV 2020 Oral）：弱監督的手部網格建模框架[^deephandmesh] | ECCV 2020；活躍 |
| [pifuhd](https://github.com/facebookresearch/pifuhd) | ~9.7k | PIFuHD：由單張影像做高解析度人體數位化（隱式函數重建人體表面）[^pifuhd] | CVPR 2020；已封存（2025-08-06） |
| [D3GA](https://github.com/facebookresearch/D3GA) | ~86 | Drivable 3D Gaussian Avatars：以四面體籠內的高斯基本元表示可驅動人體[^org] | 3DV 2025；活躍 |

## 三、僅部分相關：2D 向量圖層與向量渲染

| 專案 | 星號 | 說明 | 狀態 |
|---|---|---|---|
| [pix2vec](https://github.com/facebookresearch/pix2vec) | ~13 | 以向量圖形系統為靈感的深度影像生成，輸出由「顏色 + 向量透明遮罩」的簡單圖層組成（ICIP 2020）；方向是 2D 向量圖層分解，**非 3D**[^pix2vec] | 已封存（2021-08-25） |
| [DoodlerGAN](https://github.com/facebookresearch/DoodlerGAN) | ~114 | 零件式 GAN，生成具新穎零件組合的草圖（sketch），概念上接近「零件化」，但為 2D 草圖[^doodlergan] | 已封存（2023-10-31） |
| [AnalyticTextXR](https://github.com/facebookresearch/AnalyticTextXR) | ~5 | 即時向量圖形於 AR/VR 的內容管線與參考渲染器（基於 Chromium/Skia 的解析抗鋸齒）；屬**向量渲染技術**而非 3D 生成[^analytic] | 活躍（2025） |

## 四、經查證不存在的專案（避免誤引）

| 名稱 | 實際狀況 |
|---|---|
| VGGT-CAD（參數化 CAD 重建） | 論文存在（arXiv 2609.21225），但屬 ManyCore Research 團隊，`facebookresearch` 無此儲存庫[^vggt-cad] |
| CAD2Program（2D CAD 圖 → 3D 參數模型） | 同上，位於 `manycore-research/CAD2Program`[^cad2program] |
| Part123（零件感知 3D 重建） | 位於其他帳號（`liuar0512/part123`），非本組織[^part123] |
| Meta 3D Gen／Meta 3D AssetGen | 僅有論文與專案頁（`assetgen.github.io`），**未釋出程式碼**，`facebookresearch` 無對應 repo[^assetgen][^meta3dgen] |
| PartGen | 同一研究團隊的 PartGen 僅有專案頁面，無公開 GitHub；本組織釋出者為 AutoPartGen[^autopartgen] |

## 綜合觀察

1. **「向量式 3D」在 facebookresearch 並不是一個獨立研究主題**：本組織的主流路線（VGGT 系列、SAM 3D Objects）輸出的是點雲、深度或高斯濺射等稠密表徵；唯一明確走向「零件化、可編輯」的是 `AutoPartGen`（以及 2019 年的 `Mesh R-CNN`）[^autopartgen][^meshrcnn]。
2. **若需求是 CAD 參數化重建，facebookresearch 目前沒有對應釋出**；研究上需要轉向 ManyCore 等團隊的 VGGT-CAD／CAD2Program[^vggt-cad][^cad2program]。
3. **參數化人形是唯一成熟的「參數化 3D 資產」路線**：`MHR` 提供骨架與 blendshape 的完整參數模型，`DeepHandMesh`、`PIFuHD`、`D3GA` 分別處理手部與全身[^mhr][^deephandmesh][^pifuhd]。
4. **`meshflow` 的價值在於「結構化網格潛空間」**：MeshVAE 提供可被 flow 模型操作的結構化表徵，未來若要接上「影像 → 參數化／零件化」路線，其潛空間設計具參考價值[^meshflow]。
5. **維護狀態**：本主題多數專案已封存（`Mesh R-CNN`、`DeepSDF`、`PIFuHD`、`pix2vec`、`DoodlerGAN`）；仍活躍者僅 `AutoPartGen`、`meshflow`、`MHR`、`DeepHandMesh`、`D3GA`、`AnalyticTextXR`。

## 來源查證說明

- 星號數為 2027-01-01 檢視之快照，會隨時間變動。
- 部分關鍵字搜尋受到 GitHub 速率限制而未完整取得結果（例如 `bounding box 3d`、`vector 3d`、`structured 3d`、`shape abstraction`），已改以逐頁檢視與首頁查證補足；若需窮盡列舉，建議以 GitHub API 重跑[^org]。
- `AutoPartGen`、`D3GA` 等低星號專案依首頁描述摘錄，其論文細節以原始論文為準[^autopartgen]。

[^org]: Meta Platforms, Inc. (n.d.). *facebookresearch* [GitHub organization]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch
[^search-cad]: Meta Platforms, Inc. (n.d.). *Repositories search results for "cad"* [GitHub search results]. GitHub. Retrieved 2027-01-01, from https://github.com/orgs/facebookresearch/repositories?q=cad&type=all
[^search-vector]: Meta Platforms, Inc. (n.d.). *Repositories search results for "vector"* [GitHub search results]. GitHub. Retrieved 2027-01-01, from https://github.com/orgs/facebookresearch/repositories?q=vector&type=all
[^search-mesh]: Meta Platforms, Inc. (n.d.). *Repositories search results for "mesh"* [GitHub search results]. GitHub. Retrieved 2027-01-01, from https://github.com/orgs/facebookresearch/repositories?q=mesh&type=all
[^search-shape]: Meta Platforms, Inc. (n.d.). *Repositories search results for "shape"* [GitHub search results]. GitHub. Retrieved 2027-01-01, from https://github.com/orgs/facebookresearch/repositories?q=shape&type=all
[^search-part]: Meta Platforms, Inc. (n.d.). *Repositories search results for "part"* [GitHub search results]. GitHub. Retrieved 2027-01-01, from https://github.com/orgs/facebookresearch/repositories?q=part&type=all
[^search-gen]: Meta Platforms, Inc. (n.d.). *Repositories search results for "generation"* [GitHub search results]. GitHub. Retrieved 2027-01-01, from https://github.com/orgs/facebookresearch/repositories?q=generation&type=all
[^autopartgen]: Meta Platforms, Inc. (n.d.). *AutoPartGen: Autoregressive 3D Part Generation and Discovery* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/AutoPartGen
[^meshflow]: Meta Platforms, Inc. (n.d.). *MeshFlow: Efficient Artistic Mesh Generation via MeshVAE and Flow-based Diffusion Transformer* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/meshflow
[^meshrcnn]: Meta Platforms, Inc. (n.d.). *Mesh R-CNN* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/meshrcnn
[^deepsdf]: Meta Platforms, Inc. (n.d.). *DeepSDF: Learning Continuous Signed Distance Functions for Shape Representation* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/DeepSDF
[^mhr]: Meta Platforms, Inc. (n.d.). *Momentum Human Rig (MHR)* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/MHR
[^deephandmesh]: Meta Platforms, Inc. (n.d.). *DeepHandMesh* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/DeepHandMesh
[^pifuhd]: Meta Platforms, Inc. (n.d.). *PIFuHD: High-Resolution 3D Human Digitization from a Single Image* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/pifuhd
[^pix2vec]: Meta Platforms, Inc. (n.d.). *pix2vec: Unsupervised Image Decomposition in Vector Layers* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/pix2vec
[^doodlergan]: Meta Platforms, Inc. (n.d.). *DoodlerGAN* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/DoodlerGAN
[^analytic]: Meta Platforms, Inc. (n.d.). *AnalyticTextXR* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/facebookresearch/AnalyticTextXR
[^vggt-cad]: ManyCore Research. (2026). *VGGT-CAD: Reconstructing Parametric CAD 3D Models* [Preprint]. arXiv. https://arxiv.org/abs/2609.21225
[^cad2program]: ManyCore Research. (n.d.). *CAD2Program* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/manycore-research/CAD2Program
[^part123]: Liu, A. (n.d.). *Part123: Part-aware 3D Reconstruction from a Single-view Image* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/liuar0512/part123
[^assetgen]: Meta Platforms, Inc. (2024). *Meta 3D AssetGen* [Project page]. https://assetgen.github.io/
[^meta3dgen]: Meta Platforms, Inc. (2024). *Meta 3D Gen* [Preprint]. arXiv. https://arxiv.org/abs/2407.02599
