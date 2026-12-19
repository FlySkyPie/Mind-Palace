# 用於人臉紋理擷取的自由開源軟體（FOSS）調查

## 摘要

本報告調查可從人臉影像或 3D 掃描中擷取紋理（特別是 UV 貼圖、反照率貼圖與材質貼圖）的自由開源軟體（Free and Open Source Software，FOSS）方案。依輸入型態可分為四類：(1) 單張 2D 影像轉人臉 UV 貼圖；(2) 單張影像的 3D 人臉重建並投影紋理；(3) 多視角攝影測量（photogrammetry）產生帶 UV 貼圖的網格；(4) 紋理／材質分解（反照率、法線、高光等）與前置處理工具。需特別注意：學術界人臉重建專案常採用「非商業研究用」授權，嚴格來說並非 OSI 認可的自由開源授權，使用前務必確認授權條款。以下星數為 2026-12-18 檢索時所見之約略值。

## 範圍與名詞定義

- **人臉紋理擷取**：泛指把輸入影像或掃描中的人臉外觀資訊，轉換為可套用到 3D 人臉模型上的貼圖，例如 UV 空間的 diffuse／albedo（反照率）貼圖、位移貼圖或法線貼圖。[^scope]
- **FOSS**：本報告廣義收錄程式碼公開、可自由檢視與修改的專案；但對於「非商業研究用」等限制性授權會明確標示，避免與 OSI 認可授權混淆。[^license]

## 方案總覽

| 專案 | 類型 | 輸入 → 輸出 | 授權 | GitHub 星數（約） |
|---|---|---|---|---|
| FFHQ-UV | 單張照片 → UV 貼圖 | 1 張人臉照片 → 正規化 UV 紋理貼圖 | MIT | 541 |
| FreeUV | 單張照片 → 完整 UV 貼圖 | 1 張人臉照片 → 完整 UV 紋理（含遮擋區域補全） | CC BY-NC-SA 4.0 | 25 |
| OSTeC | 單張照片 → UV 貼圖補全 | 1 張人臉照片 → 完整 UV 貼圖（補全遮擋區域） | CC BY-NC-SA 4.0 | 約 201 |
| GANFit | GAN 式 UV 紋理重建 | 1 張人臉影像 → 高頻 UV 紋理 | GPL-3.0 | 約 652 |
| TRUST | 膚色／反照率估計 | 1 張人臉影像 → 去光照偏誤之反照率貼圖 | 非商業研究用（MPG 自訂） | 約 169 |
| StyleFaceUV | 3D 人臉 UV 貼圖產生器 | StyleGAN2 style code → diffuse + displacement UV 貼圖 | MIT | 5 |
| makeup-extract | 單張照片 → 材質貼圖堆疊 | 1 張人臉照片 → albedo／normal／specular／makeup UV 貼圖 | CC BY-NC-SA 4.0 | 21 |
| DECA | 單張影像 3D 人臉重建 + 紋理 | 1 張影像 → 含紋理的 3D 頭部網格 | 非商業研究用 | 約 2,500 |
| Deep3DFaceRecon（PyTorch） | 單張影像 3D 人臉重建 + 反照率 | 1 張（或一組）影像 → 網格與去除光照的 vertex texture | MIT | 約 1,900 |
| Deep3DFaceReconstruction（TensorFlow 原版） | 同上 | 1 張影像 → face_texture／face_color | MIT | 約 2,400 |
| 3DDFA_V2 | 快速 3D 稠密人臉對齊 + UV 紋理 | 1 張影像 → UV 紋理貼圖、網格 | MIT | 約 3,200 |
| PRNet | 3D 人臉重建 + 稠密對齊 | 1 張影像 → 含 UV 紋理 PNG 的 OBJ | MIT | 約 5,000 |
| RingNet | 3D 人臉形狀與表情回歸 | 1 張影像 → 投影紋理的 OBJ + MTL + PNG | MIT | 約 884 |
| TF_FLAME | FLAME 模型框架 | 1 張影像 → 投影到 FLAME UV 的貼圖 | CC Attribution（模型） | 約 495 |
| EMOCA | 表情驅動單目人臉捕捉 | 1 張影像 → 含紋理的 3D 人臉 | 非商業研究用 | 約 865 |
| INFERNO（EMICA） | 人臉重建框架 | 1 張影像 → 含紋理的 3D 人臉 | 非商業研究用 | 約 334 |
| MICA | 度量準確人臉重建 | 1 張影像 → 含紋理的 PLY／FLAME 參數 | 非商業研究用 | 約 668 |
| SMPLitex | 全身（含臉部）紋理估計 | 1 張影像 → 完整 SMPL UV 貼圖 | 未明確標示 | 121 |
| FreeUV 等以外的 Pixel3DMM | 人臉 UV 座標與法線預測 | 1 張影像 → 每像素 UV 座標與法線 | CC BY-NC 4.0 | 553 |
| Meshroom（AliceVision） | 多視角攝影測量 | 多張照片 → 含 UV 貼圖的 3D 網格 | MPL-2.0 | 約 13,200 |
| COLMAP | SfM + MVS | 多張照片 → 相機姿態與稠密幾何 | BSD | 約 13,500 |
| OpenMVS | MVS + 網格紋理化 | SfM 輸出 → 含 UV 貼圖的網格 | AGPL-3.0 | 約 4,400 |
| OpenMVG | 多視角幾何 SfM | 多張照片 → 稀疏重建 | MPL-2.0 | 約 6,600 |
| Textract | 通用照片紋理擷取 | 照片選取區域 → 透視校正後的貼圖 | MIT | 約 408 |
| face-parsing.PyTorch | 人臉語意分割（前置處理） | 人臉影像 → 像素級區域遮罩 | MIT | 約 2,600 |
| InsightFace | 人臉分析／重建（前置與比較） | 影像 → 框選、關鍵點、3D 重建 | MIT（模型非商業） | 約 30,500 |

[^overview]

## 一、單張照片直接產生人臉 UV 貼圖

### FFHQ-UV
FFHQ-UV 是一套自動化流程，可從 2D 人臉照片擷取正規化的臉部 UV 紋理貼圖；其方法結合 StyleGAN 反演、屬性偵測、StyleGAN 編輯與紋理展開，並提供 RGB fitting 以擬合 3D 人臉紋理。專案以 MIT 授權釋出，CVPR 2023 論文，支援 FLAME 與 HiFi3D++ 拓樸，並在 Hugging Face 提供 5 萬筆以上 UV 貼圖資料集。[^ffhquv]

### FreeUV
FreeUV（CVPR 2025）是無需 ground-truth 的單張影像 UV 紋理恢復框架，透過 Cross-Assembly 推論策略補全完整 UV 紋理，能處理臉部毛髮、皺紋、遮擋與彩妝；亦支援局部編輯與多視角紋理恢復。採 CC BY-NC-SA 4.0（非商業）。[^freeuv]

### StyleFaceUV
StyleFaceUV（BMVC 2022）可從 StyleGAN2 的 style code 產生 3D 人臉的 diffuse map 與 displacement map，作為 3D 人臉 UV 貼圖產生器；採 MIT 授權，專案附有 Gradio 網頁介面。[^stylefaceuv]

### makeup-extract
makeup-extract（Eurographics 2023）可從單張人臉影像擷取 3D 臉部材質貼圖，包括 diffuse albedo、normal、specular 與 makeup 貼圖；流程為粗略材質重建、UV 補全（DSD-GAN）到材質精修。採 CC BY-NC-SA 4.0（非商業）。[^makeupextract]

### OSTeC
OSTeC（CVPR 2021）可將單張未對齊人臉影像透過預訓練 StyleGAN2 產生器的生成器與判別器回饋迴圈，轉換為對齊、完整且可一致貼合任意人臉模型的 UV 貼圖，並補全被遮擋區域；採 CC BY-NC-SA 4.0（非商業）。[^ostec]

### GANFit
GANFit（CVPR 2019）以 GAN 先驗與 3D 形變模型「Person-Specific Avatar Modeling」從單張影像重建高保真 3D 人臉，包含高頻 UV 紋理重建與人格特異性建模；程式碼採 GPL-3.0 授權（作者註明完整重建程式碼已商業化，但評估與相關模型如 TBGAN 則公開）。[^ganfit]

## 二、單張影像 3D 人臉重建並投影／烘焙紋理

### DECA
DECA（SIGGRAPH 2021）可從單張輸入影像重建具細節幾何的 3D 頭部模型，並將輸入影像紋理擷取、投影並烘焙到重建網格，輸出含紋理的 OBJ，另提供位移貼圖與表情動畫。其授權限定非商業科學研究用途，嚴格而言並非 FOSS 授權。[^deca]

### Deep3DFaceReconstruction（PyTorch 版與 TensorFlow 原版）
此方法以弱監督學習從單張或一組影像進行精準 3D 人臉重建，程式碼為 MIT 授權；輸出 face_texture（去除光照的 vertex texture，可視為反照率）與 face_color（含光照），並輸出含紋理的 OBJ。PyTorch 版為目前維護版本，原 TensorFlow 版已列為舊版。[^deep3d]

### 3DDFA_V2
3DDFA_V2（ECCV 2020）提供快速 3D 稠密人臉對齊，具 `uv_tex` 選項可直接產生人臉 UV 紋理貼圖，並輸出深度、PNCC、姿態與序列化網格；MIT 授權，CPU 上具高速表現。[^3ddfa]

### PRNet
PRNet（ECCV 2018）以 Position Map Regression Network 從單張影像進行 3D 人臉重建與稠密對齊，可輸出帶 UV 紋理貼圖 PNG 的 OBJ，並附 `demo_texture.py` 支援紋理編輯；MIT 授權。[^prnet]

### RingNet
RingNet（CVPR 2019）以 FLAME 模型從單張影像回歸 3D 人臉形狀與表情，具 `--save_texture=True` 選項可將輸入影像投影到 FLAME 網格，輸出 OBJ、MTL 與 PNG 紋理貼圖；程式碼與權重為 MIT 授權。[^ringnet]

### TF_FLAME
TF_FLAME 為 FLAME 的 TensorFlow 實作，包含 `build_texture_from_image.py`，可將輸入影像投影到擬合後的 FLAME 網格以建立含紋理的網格，並支援 256 至 2048 解析度的 UV 貼圖；模型採 CC Attribution 授權。[^tfflame]

### EMOCA、INFERNO 與 MICA
EMOCA 延伸 DECA 以提升單張影像的表情捕捉，可產生含紋理的 3D 人臉，現已由 INFERNO 取代；INFERNO 的 EMICA 模組整合 DECA、EMOCA、SPECTRE 與 MICA。MICA 以 FLAME 提供度量準確的人臉重建。三者皆為非商業研究用授權。[^emoca][^inferno][^mica]

### SMPLitex 與 Pixel3DMM
SMPLitex（BMVC 2023）以 DensePose 取得像素到表面的對應，再以微調的 Stable Diffusion 補全 SMPL UV 貼圖，適用於包含臉部的全身紋理。Pixel3DMM 以 DINO 視覺轉換器從單張人臉影像預測每像素表面法線與 UV 座標並擬合 FLAME，採 CC BY-NC 4.0（非商業）。[^smplitex][^pixel3dmm]

## 三、多視角攝影測量與網格紋理化

### Meshroom（AliceVision）
Meshroom 為節點式攝影測量框架，從多張照片重建帶 UV 貼圖的 3D 網格；流程包含 BuildUV 與 BuildTexture 階段，可進行圖表式 UV 佈局與貼圖集打包，採 MPL-2.0 授權。此方案並非專為人臉設計，但可用於多視角人臉掃描的紋理擷取。[^meshroom]

### COLMAP、OpenMVS 與 OpenMVG
COLMAP 為通用 SfM 與 MVS 流程，可重建相機姿態與稠密幾何，授權 BSD；OpenMVS 接收 SfM 輸出並進行稠密重建與網格紋理化，具專門的 mesh texturing 模組可產生 UV 貼圖，授權 AGPL-3.0；OpenMVG 為多視角幾何 SfM 函式庫，授權 MPL-2.0，輸出可匯入 OpenMVS 或 COLMAP 以進行後續紋理化。[^colmap][^openmvs][^openmvg]

### 其他攝影測量引擎
另有 alphashape 等早期專案（GPL-3.0+），提供包含 BuildUV 與 BuildTexture 的端到端流程，但仍在早期開發階段。[^alphashape]

## 四、紋理擷取與前置處理輔助工具

- **Textract**：可從照片選取區域、進行透視校正並匯出個別貼圖或貼圖集的桌面工具（Tauri 製作），MIT 授權；非人臉專用，但適合作為擷取皮膚或頭髮區塊的通用工具。[^textract]
- **face-parsing.PyTorch**：以 BiSeNet 對人臉影像進行像素級語意分割（皮膚、頭髮、眼、鼻、口等），MIT 授權，可作為紋理擷取前的情境遮罩步驟。[^faceparsing]
- **InsightFace**：2D/3D 人臉分析工具箱，含重建模組，程式碼為 MIT 授權但模型多為非商業研究用。[^insightface]
- **FaceScape**：大規模 3D 人臉資料集，含 4K 位移貼圖與紋理貼圖，屬非商業研究用資料集，適合作為模型訓練或評估資源而非直接推論工具。[^facescape]
- **face-decal-3d**：以 Three.js DecalGeometry 將 2D 人臉照片投影到 3D 頭部掃描並輸出 GLB 的瀏覽器工具，MIT 授權；適合修補攝影測量掃描中模糊的人臉紋理。[^facedecal]
- **TRUST**：從單張人臉影像估計膚色／反照率並去除光照偏誤的研究程式碼（Max Planck Institute for Intelligent Systems），可輸出反照率貼圖；採 MPG 非商業科學研究授權（禁止再散布、商業、色情、軍事與監控用途）。[^trust]

## 流程示意

```mermaid
flowchart TD
    A[輸入：單張人臉照片] --> B{單張影像路線}
    B --> C[2D→UV 貼圖<br/>FFHQ-UV / FreeUV / makeup-extract]
    B --> D[3D 人臉重建＋投影<br/>DECA / Deep3DFaceRecon / 3DDFA_V2 / PRNet / RingNet / TF_FLAME]
    E[輸入：多視角照片] --> F[攝影測量<br/>Meshroom / COLMAP + OpenMVS / OpenMVG]
    F --> G[含 UV 貼圖的 3D 網格]
    C --> H[UV 紋理貼圖]
    D --> H
    H --> I[套用於 3D 人臉模型或動畫]
    G --> I
    A -. 前置處理 .-> J[face-parsing 遮罩<br/>Textract 透視校正]
    J -.-> C
```

## 選用建議

- **需要直接從單張照片取得 UV 貼圖**：優先評估 FFHQ-UV（MIT、流程完整、支援 FLAME/HiFi3D++ 拓樸）；FreeUV 屬較新但採 CC BY-NC-SA 4.0 非商業授權。
  [^ffhquv][^freeuv]
- **需要高品質且去除光照的反照率貼圖**：Deep3DFaceRecon 的 face_texture 輸出最具代表性，且為 MIT 授權。[^deep3d]
- **需要速度快、容易整合的單張影像人臉 UV 貼圖**：3DDFA_V2 具高速與 `uv_tex` 功能。[^3ddfa]
- **需要含紋理的 3D 人臉網格且可接受研究授權**：DECA、EMOCA、INFERNO、MICA 為主流選擇，但須遵守非商業限制。[^deca][^emoca][^inferno][^mica]
- **需要多視角真實掃描的紋理擷取**：以 Meshroom 或 COLMAP＋OpenMVS 建置攝影測量流程。[^meshroom][^colmap][^openmvs]

## 授權與使用限制提醒

本領域許多高知名度專案（DECA、EMOCA、INFERNO、MICA、Pixel3DMM、FaceScape、TRUST 等）並非採用 OSI 認可的開源授權，而是「非商業研究用」或其他限制性條款；FreeUV、OSTeC、makeup-extract 則採 CC BY-NC-SA 4.0（同樣禁止商業使用）；若用於商業用途，需另行取得授權或被授權的模型。相對地，Deep3DFaceRecon、3DDFA_V2、PRNet、RingNet、FFHQ-UV、StyleFaceUV、Meshroom、COLMAP、OpenMVS、OpenMVG、Textract、face-parsing 等專案則標示 MIT、BSD、MPL-2.0、AGPL-3.0 等較明確的開源授權。[^license][^deca][^deep3d][^3ddfa][^prnet][^ringnet][^ffhquv][^stylefaceuv][^meshroom][^colmap][^openmvs][^openmvg][^textract][^faceparsing]

## 來源批判與限制

- 多數星數與授權資訊來自各專案 GitHub 頁面與公開文件，屬二手彙整性質；星數隨時間變動，報告僅反映檢索當時所見。[^scope]
- 部分專案（如 SMPLitex）未在頁面明確標示授權，實際使用前應直接檢查其儲存庫中的 LICENSE 檔案。
- 學術論文之方法描述與程式碼實作可能不一致，重複性仍須以實際執行與其儲存庫 README 為準。

[^scope]: 本報告名詞範圍為作者依所檢索專案功能彙整之操作性定義。Retrieved 2026-12-18.
[^overview]: 表格內容彙整自下列各專案條目之註腳來源。Retrieved 2026-12-18.
[^license]: 各專案授權資訊彙整自其 GitHub 儲存庫與頁面（見後續各註腳）。Retrieved 2026-12-18.
[^ffhquv]: csbhr. (2023). FFHQ-UV: Normalized Facial UV-Texture Dataset in the Wild. GitHub. Retrieved 2026-12-18, from https://github.com/csbhr/FFHQ-UV
[^freeuv]: YangXingchao. (2025). FreeUV: Ground-Truth-Free UV Texture Recovery from a Single Image. GitHub. Retrieved 2026-12-18, from https://github.com/YangXingchao/FreeUV
[^stylefaceuv]: jack111331. (2022). StyleFaceUV: a 3D Face UV Map Generator for View-Consistent Face Image Synthesis. GitHub. Retrieved 2026-12-18, from https://github.com/jack111331/StyleFaceUV
[^makeupextract]: YangXingchao. (2023). makeup-extract: Makeup Extraction of 3D Representation via Illumination-Aware Image Decomposition. GitHub. Retrieved 2026-12-18, from https://github.com/YangXingchao/makeup-extract
[^deca]: Feng, Y., Feng, H., Black, M. J., & Bolkart, T. (2021). Learning an Animatable Detailed 3D Face Model from In-The-Wild Images. GitHub. Retrieved 2026-12-18, from https://github.com/yfeng95/DECA
[^deep3d]: Deng, Y., Yang, J., Xu, S., Chen, D., Jia, Y., & Tong, X. (2019). Accurate 3D Face Reconstruction with Weakly-Supervised Learning: From Single Image to Image Set. GitHub. Retrieved 2026-12-18, from https://github.com/sicxu/Deep3DFaceRecon_pytorch ; https://github.com/microsoft/Deep3DFaceReconstruction
[^3ddfa]: Guo, J., Zhu, X., & Lei, Z. (2020). Towards Fast, Accurate and Stable 3D Dense Face Alignment. GitHub. Retrieved 2026-12-18, from https://github.com/cleardusk/3DDFA_V2
[^prnet]: Feng, Y., Wu, F., Shao, X., Wang, Y., & Zhou, X. (2018). Joint 3D Face Reconstruction and Dense Alignment with Position Map Regression Network. GitHub. Retrieved 2026-12-18, from https://github.com/YadiraF/PRNet
[^ringnet]: Sanyal, S., Bolkart, T., Feng, H., & Black, M. J. (2019). Learning to Regress 3D Face Shape and Expression from an Image without 3D Supervision. GitHub. Retrieved 2026-12-18, from https://github.com/soubhiksanyal/RingNet
[^tfflame]: Bolkart, T., & Li, T. (2017). TF_FLAME: TensorFlow FLAME implementation. GitHub. Retrieved 2026-12-18, from https://github.com/TimoBolkart/TF_FLAME
[^emoca]: Daněček, R., Black, M. J., & Bolkart, T. (2022). EMOCA: Emotion Driven Monocular Face Capture and Animation. GitHub. Retrieved 2026-12-18, from https://github.com/radekd91/emoca
[^inferno]: Daněček, R., et al. (n.d.). INFERNO: A framework for face reconstruction, tracking and animation. GitHub. Retrieved 2026-12-18, from https://github.com/radekd91/inferno
[^mica]: Zielonka, W., Bolkart, T., & Thies, J. (2022). Towards Metrical Reconstruction of Human Faces. GitHub. Retrieved 2026-12-18, from https://github.com/Zielon/MICA
[^smplitex]: Casas, D., et al. (2023). SMPLitex: A Generative Model and Dataset for 3D Human Texture Estimation from Single Image. GitHub. Retrieved 2026-12-18, from https://github.com/dancasas/SMPLitex
[^pixel3dmm]: Giebenhain, S., et al. (2025). Pixel3DMM: Pixel-aligned 3D Face Reconstruction. GitHub. Retrieved 2026-12-18, from https://github.com/SimonGiebenhain/pixel3dmm
[^meshroom]: AliceVision. (2021). Meshroom: 3D reconstruction and photogrammetry software. GitHub. Retrieved 2026-12-18, from https://github.com/alicevision/Meshroom
[^colmap]: Schönberger, J. L., & Frahm, J.-M. (2016). COLMAP: Structure-from-Motion and Multi-View Stereo. GitHub. Retrieved 2026-12-18, from https://github.com/colmap/colmap
[^openmvs]: cdcseacave. (n.d.). OpenMVS: Open Multi-View Stereo reconstruction library. GitHub. Retrieved 2026-12-18, from https://github.com/cdcseacave/openMVS
[^openmvg]: Moulon, P., et al. (2013). OpenMVG: Open Multiple View Geometry. GitHub. Retrieved 2026-12-18, from https://github.com/openMVG/openMVG
[^alphashape]: pratapsingh, A. (n.d.). alphashape: Open-source photogrammetry engine. GitHub. Retrieved 2026-12-18, from https://github.com/aniketpratapsingh/alphashape
[^textract]: sanchezart, S. (n.d.). Textract: Texture extraction from photos. GitHub. Retrieved 2026-12-18, from https://github.com/simonsanchezart/textract
[^faceparsing]: zllrunning. (n.d.). face-parsing.PyTorch: Face parsing with BiSeNet. GitHub. Retrieved 2026-12-18, from https://github.com/zllrunning/face-parsing.PyTorch
[^insightface]: Deng, J., et al. (2019). InsightFace: 2D and 3D face analysis toolbox. GitHub. Retrieved 2026-12-18, from https://github.com/deepinsight/insightface
[^facescape]: Zhu, H., et al. (n.d.). FaceScape: 3D Face Dataset and Model. GitHub. Retrieved 2026-12-18, from https://github.com/zhuhao-nju/facescape
[^facedecal]: eneuberg. (n.d.). face-decal-3d: Project a 2D face photo onto a 3D head scan. GitHub. Retrieved 2026-12-18, from https://github.com/eneuberg/face-decal-3d
[^ostec]: Gecer, B., et al. (2021). OSTeC: One-Shot Texture Completion. GitHub. Retrieved 2026-12-18, from https://github.com/barisgecer/OSTeC
[^ganfit]: Gecer, B., et al. (2019). GANFit: GAN-Prior based Avatar Modeling. GitHub. Retrieved 2026-12-18, from https://github.com/barisgecer/GANFit
[^trust]: Feng, H., et al. (2022). TRUST: Towards Racially Unbiased Skin Tone Estimation via Scene Disambiguation. GitHub. Retrieved 2026-12-18, from https://github.com/HavenFeng/TRUST
