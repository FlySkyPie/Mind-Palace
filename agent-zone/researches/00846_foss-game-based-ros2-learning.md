# 以遊戲學習 ROS 2：自由開源軟體（FOSS）資源總覽

## 摘要

本報告調查「以遊戲（game）輔助學習 ROS 2（Robot Operating System 2，機器人作業系統第二版）」的自由開源軟體（FOSS，Free and Open Source Software）現況。ROS 2 是現代機器人開發的主流中介軟體（middleware），但概念抽象、環境設定繁瑣，學習門檻高。本報告將目前可查得的 FOSS 資源分為六類：（1）純瀏覽器遊戲、（2）遊戲引擎橋接、（3）自駕競賽類平台、（4）CTF 與安全靶場、（5）`turtlesim` 小遊戲範例，以及（6）模擬器與教學平台基礎設施；另收錄尚未開源或僅存在於學術文獻的專案。整體而言，ROS 2 的遊戲化生態遠較其他基礎設施領域（例如容器編排）零散且年輕：**目前沒有單一成熟、高知名度、以遊戲教 ROS 2 的 FOSS 專案**，最貼近的純遊戲專案星數多在 0–20 顆之間，顯示此為極度小眾且新興的領域。

## 背景：為什麼 ROS 2 需要遊戲化學習

ROS 2 承襲 ROS 1 的概念體系（節點 node、主題 topic、服務 service、動作 action、參數 parameter、TF 座標轉換、QoS 服務品質等），並在其上疊加了 DDS（Data Distribution Service）中介層與生命週期（lifecycle）節點等機制，使初學者的認知負擔更重[^rclgd_api]。一份 2026 年發表於 CHI 會議、對機器人教育進行的 PRISMA 系統性文獻回顧（分析 12,485 筆紀錄中的 95 篇研究，2014–2025 年）指出：機器人教育雖能培養運算思維、創造力與問題解決能力，但「技術複雜度」仍是主要挑戰；該回顧發現，遊戲式學習（GBL）較常見於非正式情境，而遊戲化（gamification）則主導正式課堂（p < .001），且現有研究偏重入門程式設計與模組化套件，對進階軟體（約 17%）、進階硬體（約 5%）與沉浸式技術（約 22%）的採用有限[^review]。這意味著「以遊戲學 ROS 2」正處於該回顧所點出的缺口之中：需求明確，但成熟供給稀少。

一般教育領域的遊戲化證據則相對樂觀。前述回顧本身即主張，遊戲化與遊戲式學習能帶來參與度上的好處，但兩者的比較效果仍有待釐清，因此該文提出了八個研究方向與一套設計空間[^review]。

## 資源分類

```mermaid
mindmap
  root((以遊戲學 ROS 2))
    純瀏覽器遊戲
      Robot System Quest
      Nodi
      ROS2Quest
      相關工具_ROS2WASM
    遊戲引擎橋接
      godot_ros
      Godot-4-ROS2-integration
      rclgd
      Unity Robotics Hub
    自駕競賽類
      F1TENTH
      Duckietown_AIDO
      AWS DeepRacer
      ACDC
      Arena-Rosnav
    CTF與安全靶場
      RCTF_scenario2
      robot-security-workshop
      GRAVIX_OS
    turtlesim小遊戲
      tom-and-jerry
      turtlesim-fundamentals
      rosnake
      其他範例
    模擬器與平台
      Webots
      Gazebo_gz-sim
      Unibotics
      Donkey Car
```

## 一、純瀏覽器遊戲（免安裝、免真實叢集）

### Robot System Quest: Games and Lessons

由 Masato Kobayashi（GitHub：`mertcookimg`）開發，是本清單中**最貼近「以遊戲學 ROS 2」定義的 FOSS 專案**[^rsq_api]。它以瀏覽器為執行環境，完全在使用者端（client-side）運作，無需後端、無需安裝 ROS 2，也不與真實 ROS 2 節點或感測器通訊[^rsq_readme]。其設計分為 **14 個 GAME 關卡與 24 個 LESSON 關卡，共 38 關**[^rsq_readme]：

- **GAME 關卡**以操作為核心，例如透過發布 `/cmd_vel` 主題驅動機器人（Publisher）、訂閱其他節點資料（Subscriber）、LiDAR 感測訂閱、以服務與生命週期關閉失控節點、以動作用於自主路徑跟隨、多機器人遙控（機器人足球）、SLAM 建圖、里程計（`/robot/odom`）、電池狀態（`BatteryState`）、機械臂操作序列、群體協作、視覺追蹤與 3D 球體追蹤[^rsq_readme]。
- **LESSON 關卡**以結構化實驗為主，涵蓋 Pub/Sub 節點接線、Service 請求／回應、Action 長時任務、以 `ros2 param set` 即時調參、前饋與回饋控制、以 LiDAR 做反應式避障、TF 感測器安裝描述、遙控 SLAM、AMCL 定位、Nav2 點選目標與 A* 路徑規劃、影像處理與邊緣偵測、行為樹（Behavior Tree）、`JointState` 正運動學、逆運動學、夾取與放置（Pick & Place），以及模仿學習、強化學習、VLA（Vision-Language-Action）與世界模型（World Model）四個迷你實驗室[^rsq_readme]。

遊戲機制包含關卡完成條件、星星與最佳時間記錄（儲存於瀏覽器 `localStorage`）、失敗後自動重試、區塊式程式編輯器（block programming），以及內建的**模擬 ROS 2 終端機**（可執行 `ros2 topic list -t`、`ros2 node list`、`ros2 topic echo` 等指令，僅供觀察）[^rsq_readme]。五款遊戲（賽車、機器人足球、鬼抓人、相撲、網球）支援**單機雙人對戰**[^rsq_readme]。技術堆疊為 Vite、TypeScript 與 Canvas 2D，音效以 Web Audio API 即時生成[^rsq_readme]。作者 Masato Kobayashi 亦維護 ROS 2 教學與實作教材[^rsq_readme]。授權為 Apache-2.0，約 18 顆星，2026-11-27 仍有提交[^rsq_api]。此專案明確定位為「簡化模擬」，不連線真實 ROS 2[^rsq_readme]。

### Nodi: Learn ROS 2 by Playing

由 GitHub 使用者 `pathinvyas` 開發，自我描述為「**一款完全在瀏覽器單一網頁中執行的遊戲式 ROS 2 課程**」[^nodi_readme]。內容包含 **12 個單元、26 堂動畫課程與 153 道練習**，題型涵蓋選擇題、填空、找錯（spot the bug）、步驟排序與操控烏龜（drive the turtle）[^nodi_readme]。其獨特之處是「SnoBots Robots」——**四款真實機器人的 3D 物理模擬器**（Hiwonder AiNex 人形、Unitree R1 人形、AgileX LIMO 四輪平台、LIMO Cobot 含機械臂），使用自製的剛體物理引擎[^nodi_readme]。另有 2D Robot Lab（內含可用的 `ros2` 終端機與以 Pyodide 執行的 Python 節點）、Vision Lab（模擬相機與 OpenCV，含 HSV 色彩追蹤、ArUco 標記偵測、`solvePnP`）[^nodi_readme]。

遊戲機制包含 **XP、連續達標（streaks）與徽章**，進度儲存於瀏覽器；另有 **28 個「Fix It」故障排除任務**（每款機器人 7 個），每個任務讓機器人以真實的 ROS 圖（graph）故障啟動（QoS 設定錯誤、缺少 TF 框架、節點崩潰、參數錯誤等），玩家須在終端機中診斷並修復，提示會消耗 XP[^nodi_readme]。教學範圍涵蓋 ROS 2 Jazzy 的命令列工具、發布／訂閱（Python 與 C++）、服務與自訂介面、參數、launch 檔、TF2、重新映射（remapping）、QoS、`use_sim_time`、robot state publisher，以及 OpenCV 整合[^nodi_readme]。技術上為純前端靜態應用，透過 CDN 載入 three.js、Pyodide（WebAssembly 版 CPython）與 PDF.js，因此需要網路連線；**不需要安裝 ROS 2**[^nodi_readme]。授權為 MIT，約 1 顆星，2026-11-20 仍有提交[^nodi_api]。專案極新（2026-11-06 建立），功能卻相當完整[^nodi_api]。

### ROS2Quest

由 GitHub 組織 `NVJRs` 開發，自我描述為「**透過遊戲學習 ROS 2——涵蓋節點、主題、服務、動作等的互動式關卡挑戰**」[^ros2quest_api]。它是一款關卡制的終端機遊戲，共 **15 關**，玩家在真實終端機中輸入 ROS 2 指令（生成節點、發布主題、呼叫服務等）以解題，並具備 3D 節點圖視覺化、XP／分數／連續達標系統，以及一個「最終魔王關」（組裝一台迷你自主機器人）[^ros2quest_api]。可線上遊玩或在本機以 ROS 2 Humble 執行[^ros2quest_api]。需注意此專案**未標示開源授權**（GitHub 偵測不到授權檔），星數為 0，最後提交為 2026-03-23[^ros2quest_api]。嚴格而言它是否屬於「FOSS」存疑，但其程式碼公開可讀，故一併收錄。

### 相關工具：ROS2WASM

ROS 2 in WebAssembly（ROS2WASM）並非遊戲，而是讓 ROS 2 節點可在瀏覽器中執行的技術示範，並於 ICRA 2025 發表論文[^ros2wasm_api]。它為「純瀏覽器 ROS 2 遊戲」提供了底層可行性，其網站儲存庫授權為 BSD-3-Clause，約 7 顆星[^ros2wasm_api]。

## 二、遊戲引擎橋接（Godot / Unity）

以遊戲引擎（game engine）作為 ROS 2 的模擬與互動前端，是「遊戲化」最自然的技術路徑。此類專案本身是橋接層而非教學遊戲，但常內含教學示範（如以 Godot 驅動 `turtlesim`）。

### Godot 生態

| 專案 | 說明 | 授權 | 星數 |
|---|---|---|---|
| `flynneva/godot_ros` | 以 GDExtension 將 ROS 2 帶入 Godot 的元老專案，掛載 Godot SceneTree 以初始化 `rclcpp`，並轉換 Godot 型別與 ROS 2 訊息[^godotros_api] | MIT | 117 |
| `nordstream3/Godot-4-ROS2-integration` | Godot 4.4 的 C++ 模組，內含 4WS4WD（swerve drive）機器人模擬、鍵盤控制、模擬深度相機與 Jolt 物理引擎，將 Godot 定位為 Gazebo 的替代品[^godot4ros_api] | GPL-3.0 | 59 |
| `Ozuba/rclgd` | 最完整的 Godot ROS 2 客戶端函式庫，透過 ROS Babel Fish 在 Godot 內執行 `rclcpp`（無需 rosbridge 或 WebSocket），支援節點、主題、服務、動作、參數、TF2、QoS、模擬時間；附 `ros2 rclgd create/editor` 命令列工具與驅動 `turtlesim` 的示範[^rclgd_api] | MIT | 12 |

### Unity Robotics Hub

Unity Technologies 官方維護的機器人模擬資源庫，涵蓋 URDF 匯入、LiDAR／RGB-D／IMU 感測器模擬、ROS 2 通訊與無頭 Linux 建置，並提供約五小時的官方訓練課程（含 5 個模組）[^unity_api]。需注意 **Unity 引擎本身為專有軟體**，僅此資源庫與教學以 Apache-2.0 釋出，因此它**不完全屬於 FOSS**[^unity_api]。約 2,619 顆星，是本清單中星數最高的機器人相關專案之一[^unity_api]。

## 三、自駕競賽類平台（學習即競賽）

此類平台以「競賽即遊戲」的形式運作，具備排行榜、賽道、計時與錦標賽機制，是 ROS 2 教育中最成熟的一類。

### F1TENTH（現更名 RoboRacer）

以 1:10 比例遙控車進行**自主競速**的開源教育平台，提供硬體平台與模擬環境[^f1tenth_gym_api]。其 `f1tenth_gym_ros` 是**容器化的 ROS 通訊橋接**，目標為 ROS 2 Foxy，支援單一與雙車競速；`f1tenth_system` 的 `jazzy-devel` 分支正進行 ROS 2 遷移[^f1tenth_gym_api]。模擬器內含取自 20 多條真實 F1／DTM 賽道縮放而成的地圖，並有橫跨 ROS 基礎、AEB、牆壁跟隨、Follow the Gap、Pure Pursuit、RRT、MPC、MPPI、強化學習與視覺共 10 個實驗的完整課程[^f1tenth_gym_api]。主要儲存庫 `f1tenth_gym_ros` 約 294 顆星、`f1tenth_gym` 約 255 顆星，皆為 MIT 授權[^f1tenth_gym_api]。競賽於 ICRA／IROS 等會議舉辦[^f1tenth_gym_api]。

### Duckietown 與 AI Driving Olympics（AIDO）

Duckietown 源自 MIT 課程，是一個全球性的機器人與 AI 教育生態系，包含 Duckiebot 自駕小車、Duckiedrone 無人機與 `gym-duckietown` 自駕模擬器[^gymduck_api]。其遊戲／競賽機制為 **AI Driving Olympics（AIDO）**：學生透過 `dts code submit` 提交程式，由挑戰伺服器評估並回傳影片、軌跡與統計數據，形成排行榜式的競賽體驗[^gymduck_api]。需注意 **Duckietown 的 ROS 2 支援仍在開發中**：`dt-ros2-core` 是 dt-core 的 ROS 2 分支，而 `dt-ros2-interface` 明確標示「ROS 2 支援仍在開發，此儲存庫尚未可供使用」[^dtros2_api]。`gym-duckietown` 約 91 顆星，但 GitHub 未偵測到標準開源授權（NOASSERTION）[^gymduck_api]；`duckietown-lx`（Learning Experiences）約 47 顆星[^duckietownlx_api]。

### AWS DeepRacer

以 ROS 2 Foxy 為基礎的 1:18 比例自駕車平台，透過 3D 模擬器訓練強化學習模型，並參與全球虛擬賽事與排行榜[^deepracer_api]。其裝置軟體（`aws-deepracer-launcher`）以 Apache-2.0 開源，約 108 顆星[^deepracer_api]，但雲端訓練與實體車輛需付費，因此**僅部分屬於 FOSS**。

### ACDC（Automated and Connected Driving Challenges）

RWTH Aachen 大學的 edX MOOC 課程程式碼庫，以每週「挑戰」的形式要求學員在 Docker 環境中完成自駕相關程式任務，支援 ROS 1 與 ROS 2[^acdc_api]。授權為 MIT，約 343 顆星，最後提交為 2024-10-15[^acdc_api]。屬挑戰式（challenge-based）而非嚴格遊戲。

### Arena-Rosnav

以 ROS 2（Humble／Jazzy／Rolling）為基礎的**社交導航基準測試平台**，玩家可在 Gazebo、Isaac Sim、Unity 或 Flatland 中生成機器人與行人，產生任務情境並評估導航規劃器表現，並提供網頁執行器（web runner）[^arena_api]。授權為 MIT，約 132 顆星，2025-10-24 仍有提交[^arena_api]。屬「遊戲式基準測試」而非敘事型遊戲。

## 四、CTF 與安全靶場（Vulnerable-by-Design）

### Robotics CTF（RCTF）Scenario 2

Alias Robotics 的機器人 CTF 平台共有 6 個情境，其中 **Scenario 2 明確以 ROS 2 為目標**，示範「即使 ROS 2 提供安全機制，未設定安全組態時其風險與 ROS 1 相同」[^rctf_api][^rctf2_api]。玩家透過 `ros2 topic` 等工具挖掘未受保護的主題以取得 flag[^rctf2_api]。主儲存庫約 43 顆星，授權 GPL-3.0，但**已於 2026 年 7 月封存（archived）**[^rctf_api]；Scenario 2 本身為 GPL-3.0、0 顆星、最後提交為 2019 年[^rctf2_api]。

### AI Robot Security Workshop

針對 ROS 2 Humble 的 **7 關 CTF 工作坊**，以 LeKiwi 機器人為靶機，涵蓋網路（透過未保護的 DDS 改寫 `/cmd_vel`、從 DDS 流量竊取 flag、未授權呼叫服務）、硬體（UART／JTAG）與 AI 安全（對抗性貼布、LLM 策略劫持）三大類，並附 Flask 計分板[^rsctf_api]。授權未標示，0 顆星，2026-04-11 建立[^rsctf_api]。

### GRAVIX OS

以 Ubuntu 22.04 為基礎、專為機器人安全訓練打造的可開機 Linux 發行版，內含 PREEMPT_RT 核心、13 個 `gravix-*` 安全工具與 **5 個「VulnBot」CTF 靶場**（自稱「機器人界的 Metasploitable」）[^gravix_api]。授權為 Apache-2.0，0 顆星，2026-07 建立[^gravix_api]。此類靶場的教育模式與前述 CTF 相同：以「闖關取 flag」為遊戲機制。

> 補充：Alias Robotics 生態另有機器人漏洞資料庫 RVD、機器人漏洞評分系統 RVSS 與足跡探測工具 aztarna[^rctf_api]。這些為 CTF 情境的設計素材，本身並非遊戲。

## 五、`turtlesim` 小遊戲範例

`turtlesim` 是 ROS 2 內建的教學用 2D 烏龜模擬器，社群以其為基礎開發了許多小型遊戲，適合理解發布／訂閱、服務與參數機制。這些多為個人練習專案，星數極低（0–1 顆），維護狀態不一，收錄時應視為「範例」而非「產品」。

| 專案 | 遊戲機制 | 授權 | 星數 | 最後提交 |
|---|---|---|---|---|
| `Ishfaz/ros2-turtlesim-fundamentals` | 烏龜自主獵捕隨機生成的烏龜，涵蓋主題、服務、自訂訊息、參數、launch 檔與狀態機[^ts1_api] | MIT | 0 | 2026-03-30 |
| `ShahazadAbdulla/ros2-tom-and-jerry` | Tom 追逐 Jerry 的追逐遊戲，使用 P 控制器[^ts2_api] | 未標示 | 1 | 2025-04-19 |
| `palayachoru/rosnake` | 結合 ROS 2 與貪食蛇遊戲[^ts3_api] | 未標示 | 0 | 2026-10-25 |
| `HuzaifaIrfan-Robotics/ros2-turtlesim-games` | 多烏龜控制「一網打盡」遊戲，支援鍵盤與搖桿[^ts4_api] | GPL-3.0 | 0 | 2025-10-18 |
| `Kimjianz/autonomous-escape-room-robot` | 三關卡逃脫室：機器人以 SLAM、Nav2 與邊疆探索（frontier exploration）找鑰匙、開門並逃出[^ts5_api] | 未標示 | 0 | 2026-11-26 |

其中 `Kimjianz/autonomous-escape-room-robot` 是**難得以「逃脫室」為遊戲機制的 ROS 2 專案**，使用 ROS 2 Jazzy、SLAM Toolbox、Nav2 與 Explore Lite[^ts5_api]。另有 `rsasaki0109/RobotEscapeRoom`，是結合語意圖導航（semantic graph navigation）的機器人逃脫遊戲，Apache-2.0 授權、約 2 顆星、具 Nav2 整合[^rescape_api]。

## 六、模擬器與教學平台基礎設施

以下專案本身不是遊戲，但為 ROS 2 遊戲化學習的底層基礎，且部分內建遊戲化元素（排行榜、競賽、評分）。

### Unibotics（JdeRobot Robotics Academy）

JdeRobot 的開源網頁平台，以 Gazebo 模擬器搭配 Python 提供約 20 多個機器人程式設計挑戰（自駕、移動機器人、服務機器人、無人機、電腦視覺），學生在瀏覽器中撰寫程式並自動評分[^robacad_api]。其 `humble-devel` 分支目標為 ROS 2 Humble[^robacad_api]。相關研究已加入**競賽系統、排行榜與自動評分**等遊戲化元素，並有同儕審查論文記錄[^unibotics_gamif]。授權為 GPL-3.0，約 521 顆星，2026-11-26 仍有提交[^robacad_api]。這是本清單中**最成熟且星數最高的 ROS 教育平台**。

### Webots

開源機器人模擬器（Apache-2.0，約 4,783 顆星），原生支援 ROS 1 與 ROS 2，其 `webots_ros2` 套件（Apache-2.0，約 553 顆星）提供 TurtleBot、Tiago、Universal Robots、Crazyflie 等預建模型[^webots_api][^webotsros2_api]。Webots 曾是已下線的 RobotBenchmark 平台（以 1–5 星難度分級、附排行榜的 12 項挑戰）的模擬引擎；該平台網域現已被垃圾內容接管，專案實質死亡，不建議使用[^webots_api]。

### Gazebo（gz-sim）

ROS 2 生態的標準開源模擬器（Apache-2.0，約 1,597 顆星），透過 `ros_gz` 與 ROS 2 緊密整合[^gzsim_api]。它提供 3D 圖形介面與物理模擬，是許多 ROS 2 學習者在「遊玩式」環境中練習的場所，但本身並非遊戲[^gzsim_api]。

### Donkey Car

以 MIT 授權（約 3,553 顆星）的開源小型自駕車軟硬體平台，內建模擬器與 WebUI，並明確鼓勵參與 DIY Robocars 實體與虛擬競賽[^donkey_api]。需注意它**並非以 ROS 為基礎**（使用自有 Python 框架），故僅屬廣義的「以競賽學自駕」資源[^donkey_api]。

## 七、學術研究與尚未開源的專案

以下專案在學術文獻或社群中明確以「遊戲教 ROS 2」為目標，但目前**未公開原始碼**，僅能列為觀察對象。

### RosGame（Universidad de Málaga）

論文《Game-Based Learning in Mobile Robotics: Teaching ROS2 Through a Playful Approach》發表於 *Computer Applications in Engineering Education*，描述在西班牙馬拉加大學的移動機器人課程中，以「遊玩中學習」典範教授 ROS 2 與 C++，學生在模擬環境中以遊戲化挑戰程式設計機器人[^rosgame]。論文未明確說明工具是否開源。

### A ROS2 Odyssey（University of Luxembourg / Ludobotics）

盧森堡大學研究團隊於 2025 年 5 月在 Open Robotics 論壇發表預告，展示一款名為 **A ROS2 Odyssey** 的原型遊戲，以「動手程式任務與遊戲驅動情境」教授 ROS 2，並強調「這不只是模擬 ROS 2 行為——其底層由真實 ROS 2 程式碼驅動，因此遊戲中的操作與真實 ROS 行為一致」[^odyssey]。該團隊商業化品牌為 Ludobotics，定位為「遊戲式 ROS 2 學習」[^odyssey][^ludobotics]。截至查核時，**專案仍處原型階段，GitHub 組織無任何公開儲存庫**[^odyssey][^ludobotics]。

### 機器人教育逃脫室（非 ROS 專屬）

- **La Trobe 大學的田野機器人逃脫室**：一篇 2025 年發表於 *Multimodal Technologies and Interaction* 的設計研究，描述兩個用於教授田野機器人概念的桌上型教育逃脫室，據稱是逃脫室首次用於機器人教育，學生回報極高的內在動機與滿意度[^latrobe]。
- **NAO 機器人逃脫室**：一篇 2025 年 RiE 會議論文，以 NAO 社交機器人主持教育逃脫室，並比較合作與競爭模式的學習成效（52 名大學生隨機試驗），結果顯示兩種模式皆顯著增進 AI 知識[^nao]。

### 其他相關研究工具

- **gym-gazebo2**：將 OpenAI Gym 風格強化學習環境帶入 ROS 2 與 Gazebo 的先驅工具（Apache-2.0，約 483 顆星），目標為 ROS 2 Dashing，但**已於 2019 年封存**，無法搭配現代 ROS 2 發行版[^gymgazebo2_api]。其前身 `gym-gazebo`（ROS 1，GPL-3.0，約 842 顆星）亦已封存[^gymgazebo_api]。
- **RoboMaster／RoboRTS**：DJI RoboMaster 競賽的 ROS 基礎開源軟體堆疊（約 901 顆星），競賽本身即透過實作學習機器人程式設計，但最後提交為 2022-04[^roborts_api]。
- **PX4-ROS2 Odyssey**：以「奧德賽」為主題、涵蓋 PX4 與 ROS 2 Humble 整合的十模組教學系列（約 1 顆星），屬教學課程而非遊戲[^px4odyssey_api]。

## 綜合比較

下表整理本報告涵蓋的主要資源（星數以 2026-11-27 前後查核的 GitHub API 為準，可能隨時變動）：

| 名稱 | 類型 | 開發者／組織 | 授權 | GitHub 星數 | 是否需安裝 ROS 2 | ROS 2 支援 |
|---|---|---|---|---|---|---|
| Unity Robotics Hub | 遊戲引擎橋接 | Unity Technologies | Apache-2.0（引擎為專有） | 2,619 | 是（連線時） | 是 |
| Webots | 模擬器 | Cyberbotics | Apache-2.0 | 4,783 | 是 | 是 |
| Donkey Car | 競賽平台（非 ROS） | autorope | MIT | 3,553 | 否（非 ROS） | 不適用 |
| Gazebo（gz-sim） | 模擬器 | Open Robotics／OSRF | Apache-2.0 | 1,597 | 是 | 是 |
| RoboMaster／RoboRTS | 競賽軟體堆疊 | DJI | 未標示 | 901 | 是 | ROS 1 為主 |
| Webots ROS 2 | 模擬器橋接 | Cyberbotics | Apache-2.0 | 553 | 是 | 是 |
| Unibotics（RoboticsAcademy） | 挑戰平台 | JdeRobot | GPL-3.0 | 521 | 是（容器） | 是（Humble 分支） |
| gym-gazebo2（已封存） | 強化學習環境 | Acutronic Robotics | Apache-2.0 | 483 | 是 | ROS 2 Dashing（已過時） |
| ACDC | 挑戰式 MOOC | RWTH Aachen | MIT | 343 | 是（Docker） | 是 |
| F1TENTH gym_ros | 競速模擬 | F1TENTH／RoboRacer | MIT | 294 | 是 | ROS 2 Foxy |
| F1TENTH gym | 競速模擬 | F1TENTH／RoboRacer | MIT | 255 | 否 | 透過 gym_ros 橋接 |
| ros2_i_training | 教學工作坊 | ROS-Industrial | 未標示（CC-BY-4.0 素材） | 190 | 是 | 是（Jazzy） |
| Arena-Rosnav | 基準測試平台 | Arena-Rosnav | MIT | 132 | 是 | 是 |
| godot_ros | 遊戲引擎橋接 | flynneva | MIT | 117 | 是 | 是 |
| AWS DeepRacer Launcher | 競速平台 | AWS | Apache-2.0 | 108 | 是 | ROS 2 Foxy |
| gym-duckietown | 自駕模擬 | Duckietown | 未偵測到標準授權 | 91 | 否 | 透過 dt-ros2-core（開發中） |
| Godot-4-ROS2-integration | 遊戲引擎橋接 | nordstream3 | GPL-3.0 | 59 | 是 | ROS 2 Humble |
| duckietown-lx | 學習教材 | Duckietown | 未標示 | 47 | 是 | 開發中 |
| RCTF（已封存） | 安全 CTF | Alias Robotics | GPL-3.0 | 43 | 是（Docker） | 6 情境中 1 個為 ROS 2 |
| Robot System Quest | 純瀏覽器遊戲 | Masato Kobayashi | Apache-2.0 | 18 | 否 | 模擬 |
| rclgd | 遊戲引擎橋接 | Ozuba | MIT | 12 | 是 | Jazzy／Kilted／Rolling |
| ROS2WASM（網站） | WebAssembly 技術示範 | ROS2WASM | BSD-3-Clause | 7 | 否 | 是 |
| RobotEscapeRoom | 逃脫室導航 | rsasaki0109 | Apache-2.0 | 2 | 是 | 是（Nav2） |
| Nodi | 純瀏覽器遊戲 | pathinvyas | MIT | 1 | 否 | 模擬（Jazzy） |
| PX4-ROS2 Odyssey | 教學課程 | Tinny-Robot | 未標示 | 1 | 是 | 是（Humble） |
| ROS2Quest | 終端機關卡遊戲 | NVJRs | 未標示 | 0 | 是（或線上） | 是（Humble） |
| GRAVIX OS | 安全靶場 | hemachandra16 | Apache-2.0 | 0 | 是 | 是（Humble） |
| robot-security-workshop | 安全 CTF | happybirthdayxd777 | 未標示 | 0 | 是 | 是（Humble） |
| A ROS2 Odyssey／Ludobotics | 原型遊戲 | University of Luxembourg | 未開源 | 無公開儲存庫 | 否（遊戲內含） | 是 |
| RosGame | 學術遊戲式學習 | Universidad de Málaga | 未公開 | 無公開儲存庫 | 是 | 是 |

> 註：GitHub 星數為近似值，會隨時間變動。本表含大量 0–20 顆星的專案，這是因為「以遊戲教 ROS 2」本身即為極小眾的新興領域，可查得的專案數量有限，故低星專案仍具參考價值，評估時應兼看提交活躍度與功能完整度。

## 觀察與建議

1. **沒有「ROS 2 版的 Kubernetes Goat」層級的旗艦專案**：與安全靶場或容器編排領域不同，ROS 2 遊戲化生態中星數最高者多為通用模擬器（Webots、Gazebo）與競賽平台（F1TENTH、Donkey Car），而非專為「遊戲教學」而生的專案。純教學遊戲的最高星者僅 Robot System Quest（約 18 顆）[^rsq_api]。
2. **兩條技術路線涇渭分明**：
   - **純瀏覽器模擬路線**（Robot System Quest、Nodi、ROS2Quest）門檻最低，完全免安裝，但只能訓練概念理解，無法產生可直接移轉到真實機器人的指令操作經驗[^rsq_readme][^nodi_readme]。
   - **真實 ROS 2 路線**（F1TENTH、Unibotics、Webots、ACDC、CTF 靶場）需安裝或使用容器，但訓練的是真實可移轉的技能[^f1tenth_gym_api][^robacad_api][^webots_api][^acdc_api][^rctf2_api]。
3. **「免安裝的 3D 遊戲」正在興起**：2025–2026 年出現多個以瀏覽器執行、含 XP／徽章／關卡機制的專案（Robot System Quest、Nodi、ROS2Quest），明顯降低了初學者的起步摩擦[^rsq_readme][^nodi_readme][^ros2quest_api]。其中 Nodi 以 Pyodide 在瀏覽器內執行 Python 與 OpenCV，技術上最為進取[^nodi_readme]。
4. **遊戲引擎橋接是尚未被充分發揮的潛力區**：Godot 與 Unity 的 ROS 2 橋接已相當成熟（`rclgd` 支援四個 ROS 2 發行版；Unity 官方提供五小時課程），但**尚未出現以這些橋接打造的完整「ROS 2 教學遊戲」**[^rclgd_api][^unity_api]。這與文獻回顧指出的「沉浸式技術採用率僅約 22%」相互呼應[^review]。
5. **競賽與 CTF 是 ROS 2 遊戲化最成熟的形式**：F1TENTH、Duckietown AIDO、AWS DeepRacer 與各類 CTF 靶場皆有明確的排行榜、計分與錦標賽機制[^f1tenth_gym_api][^gymduck_api][^deepracer_api][^rctf2_api]。若目標是「以遊戲維持長期學習動機」，此類平台優於單機關卡遊戲。
6. **維護狀態落差大**：本清單中 `gym-gazebo`／`gym-gazebo2`、RCTF、`turtlesim-pingpong` 皆已封存[^gymgazebo_api][^gymgazebo2_api][^rctf_api]；Duckietown 的 ROS 2 支援仍在開發[^dtros2_api]；RobotBenchmark 平台已死亡[^webots_api]。採用前務必確認最後提交日期與 ROS 2 發行版相容性。
7. **授權須逐一確認**：多數專案採 Apache-2.0 或 MIT，但為數不少的 ROS 2 遊戲範例**未標示任何授權**（GitHub 偵測不到授權檔），嚴格而言不可直接視為 FOSS；Unity 引擎與 AWS DeepRacer 的雲端部分為專有或需付費[^unity_api][^deepracer_api][^ros2quest_api]。

## 參考文獻

[^review]: Mubarrat, S. T., Min, B.-C., Shao, T., Smith, E. C., Benes, B., Magana, A. J., Mousas, C., & Kao, D. (2026). Game-based and gamified robotics education: A comparative systematic review and design guidelines. *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*. https://doi.org/10.1145/3772318.3791338

[^rsq_api]: mertcookimg. (2026). *robot-system-quest* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/mertcookimg/robot-system-quest

[^rsq_readme]: Kobayashi, M. (2026). *Robot System Quest: Games and Lessons* [Computer software]. Retrieved 2026-11-27, from https://github.com/mertcookimg/robot-system-quest

[^nodi_api]: pathinvyas. (2026). *nodi-ros2* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/pathinvyas/nodi-ros2

[^nodi_readme]: pathinvyas. (2026). *Nodi: Learn ROS 2 by playing* [Computer software]. Retrieved 2026-11-27, from https://github.com/pathinvyas/nodi-ros2

[^ros2quest_api]: NVJRs. (2026). *ros2quest* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/NVJRs/ros2quest

[^ros2wasm_api]: ROS2WASM. (2026). *ros2wasm-website* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/ros2wasm/ros2wasm-website

[^godotros_api]: flynneva. (2026). *godot_ros* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/flynneva/godot_ros

[^godot4ros_api]: nordstream3. (2024). *Godot-4-ROS2-integration* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/nordstream3/Godot-4-ROS2-integration

[^rclgd_api]: Ozuba. (2026). *rclgd* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/Ozuba/rclgd

[^unity_api]: Unity Technologies. (2026). *Unity-Robotics-Hub* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/Unity-Technologies/Unity-Robotics-Hub

[^f1tenth_gym_api]: F1TENTH. (2026). *f1tenth_gym_ros* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/f1tenth/f1tenth_gym_ros

[^gymduck_api]: Duckietown. (2026). *gym-duckietown* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/duckietown/gym-duckietown

[^dtros2_api]: Duckietown. (2026). *dt-ros2-core* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/duckietown/dt-ros2-core

[^duckietownlx_api]: Duckietown. (2026). *duckietown-lx* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/duckietown/duckietown-lx

[^deepracer_api]: Amazon Web Services. (2024). *aws-deepracer-launcher* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/aws-deepracer/aws-deepracer-launcher

[^acdc_api]: Institute for Automotive Engineering (ika), RWTH Aachen University. (2024). *acdc* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/ika-rwth-aachen/acdc

[^arena_api]: Arena-Rosnav. (2025). *arena-rosnav* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/Arena-Rosnav/arena-rosnav

[^rctf_api]: Alias Robotics. (2026). *RCTF* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/aliasrobotics/RCTF

[^rctf2_api]: Alias Robotics. (2019). *rctf-scenario2* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/aliasrobotics/rctf-scenario2

[^rsctf_api]: happybirthdayxd777. (2026). *robot-security-workshop* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/happybirthdayxd777/robot-security-workshop

[^gravix_api]: hemachandra16. (2026). *gravix-os* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/hemachandra16/gravix-os

[^ts1_api]: Ishfaz. (2026). *ros2-turtlesim-fundamentals* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/Ishfaz/ros2-turtlesim-fundamentals

[^ts2_api]: ShahazadAbdulla. (2025). *ros2-tom-and-jerry* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/ShahazadAbdulla/ros2-tom-and-jerry

[^ts3_api]: palayachoru. (2026). *rosnake* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/palayachoru/rosnake

[^ts4_api]: HuzaifaIrfan-Robotics. (2025). *ros2-turtlesim-games* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/HuzaifaIrfan-Robotics/ros2-turtlesim-games

[^ts5_api]: Kimjianz. (2026). *autonomous-escape-room-robot* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/Kimjianz/autonomous-escape-room-robot

[^rescape_api]: rsasaki0109. (2026). *RobotEscapeRoom* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/rsasaki0109/RobotEscapeRoom

[^robacad_api]: JdeRobot. (2026). *RoboticsAcademy* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/JdeRobot/RoboticsAcademy

[^unibotics_gamif]: Rodríguez-Rives, A., et al. (2025). Gamification in a web-based platform for teaching robotics engineering. *Robotics in Education (RiE 2025)*. https://doi.org/10.1007/978-3-031-98762-5_33

[^webots_api]: Cyberbotics. (2026). *Webots* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/cyberbotics/webots

[^webotsros2_api]: Cyberbotics. (2026). *webots_ros2* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/cyberbotics/webots_ros2

[^gzsim_api]: Open Robotics. (2026). *gz-sim* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/gazebosim/gz-sim

[^donkey_api]: autorope. (2026). *donkeycar* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/autorope/donkeycar

[^rosgame]: Universidad de Málaga. (2026). Game-based learning in mobile robotics: Teaching ROS2 through a playful approach. *Computer Applications in Engineering Education*. https://doi.org/10.1002/cae.70071

[^odyssey]: A Ros 2 odyssey Dev Team. (2025, May 27). Trailer - A ROS2 Odyssey: A playable way to learn ROS 2 (Built at the University of Luxembourg). *Open Robotics Discourse*. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/trailer-a-ros2-odyssey-a-playable-way-to-learn-ros-2-built-at-the-university-of-luxembourg/43952

[^ludobotics]: Ludobotics. (n.d.). *Game-based ROS 2 learning*. Retrieved 2026-11-27, from https://ludobotics.com

[^latrobe]: Ross, R. (2025). Field robotics education through educational escape rooms: A design study. *Multimodal Technologies and Interaction, 9*(9), 233. https://doi.org/10.3390/mti9090233

[^nao]: Buchem, I., Bäcker, N., & Bruch, H. (2025). Escape room with the NAO robot for AI education: Comparing cooperative and competitive play. *Robotics in Education (RiE 2025)*. https://doi.org/10.1007/978-3-031-98762-5_31

[^gymgazebo2_api]: Acutronic Robotics. (2019). *gym-gazebo2* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/AcutronicRobotics/gym-gazebo2

[^gymgazebo_api]: erlerobot. (2019). *gym-gazebo* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/erlerobot/gym-gazebo

[^roborts_api]: RoboMaster. (2022). *RoboRTS* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/RoboMaster/RoboRTS

[^px4odyssey_api]: Tinny-Robot. (2025). *px4-ros2-odyssey* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/Tinny-Robot/px4-ros2-odyssey
