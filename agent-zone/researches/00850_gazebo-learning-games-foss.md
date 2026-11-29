# 用遊戲學習 Gazebo：自由開源軟體（FOSS）資源調查

## 摘要

本報告調查「以遊戲（game）或遊戲化（gamification）方式輔助學習 Gazebo（機器人模擬器）」的自由開源軟體（FOSS）現況。Gazebo 是機器人作業系統（ROS）生態中最廣泛使用的模擬器之一[^gzsim][^gzclassic]，但其學習門檻來自於大量需要手寫的 SDF／URDF 模型描述、世界檔、感測器與外掛設定，因此社群試圖以遊戲化降低摩擦。

核心結論是：**目前並不存在一款「專門以遊戲形式教 Gazebo 本身」的成熟 FOSS 專案**。經多輪網路檢索後可發現，最接近的替代方案可歸為四類：

1. **遊戲化練習平台**：以 Gazebo 為模擬後端，將練習包裝成關卡、任務或競賽（代表為 JdeRobot RoboticsAcademy，GPL-3.0，約 521 顆星）。
2. **競賽型模擬環境**：Gazebo 官方與政府機構釋出的競賽模擬器，具備任務、計分與排行榜性質（如 Virtual RobotX、DARPA SubT、NIST ARIAC）。
3. **強化學習 Gym 環境**：把 Gazebo 或 Ignition Gazebo 包成可反覆訓練的遊戲式環境（如 gym-gazebo2、gym-ignition）。
4. **周邊機器人程式遊戲**：不直接使用 Gazebo，但以「寫程式驅動機器人」的遊戲形式教學（如 Colobot、Robocode、DroidQuest）。

此外，仍有少數個人專案嘗試製作「Gazebo／ROS 2 遊戲」（例如 15 關卡制的 ROS2Quest、標籤追逐遊戲），但多數星數極低、授權不明或已停止維護。

## 背景：Gazebo 是什麼，為何需要遊戲化

Gazebo 是一套開源機器人模擬器，現行版本為 Gazebo Sim（前稱 Ignition Gazebo，套件名稱 `gz-sim`），採 Apache-2.0 授權，約 1,597 顆星，並持續活躍開發[^gzsim]。其前身 Gazebo Classic 約 1,300 顆星，已於 2025 年 1 月終止支援（EOL）並封存[^gzclassic]。Gazebo 常與 ROS 2 搭配使用，其 ROS 橋接套件 `gazebo_ros_pkgs`（約 865 顆星）亦已封存[^gzros]。

Gazebo 的學習障礙來自其「設定密集」的特性：使用者需撰寫 SDF 世界檔、URDF 機器人模型、感測器與外掛（plugin）設定，並理解物理引擎、座標框架（TF）與訊息中介（ROS topic／service／action）的互動。相較於可直接輸入真實指令的領域（例如 Kubernetes 可用 `kubectl` 遊戲化[^k8sgames]），Gazebo 的入門練習往往需要同時掌握多層設定檔，因此社群傾向以「任務導向」與「競賽導向」的方式包裝學習曲線。

值得一提的是，Gazebo 官方在 `gz-sim` 儲存庫內附有 65 篇以上的 Markdown 教學文件（涵蓋外掛、SDF、感測器、遷移指南等），但這些屬傳統文字加程式碼教學，並非遊戲化[^gzsim]。官方文件入口為 gazebosim.org[^gazebosim_site]。

## 資源分類

```mermaid
mindmap
  root((用遊戲學 Gazebo))
    遊戲化練習平台
      JdeRobot RoboticsAcademy
      Unibotics 線上平台
      Robotics CTF
    競賽型模擬環境
      Virtual RobotX
      DARPA SubT
      NIST ARIAC
      MBZIRC
      RoboCup 系列
    強化學習Gym環境
      gym-gazebo2
      gym-ignition
      F1TENTH Gym
    周邊機器人程式遊戲
      Colobot
      Robocode
      DroidQuest
    零星Gazebo遊戲專案
      ROS2Quest
      tag-game-bt-nav2
      feagi_game
      sphere_games
```

## 一、遊戲化練習平台

### JdeRobot RoboticsAcademy（本清單最接近「用遊戲學 Gazebo」的 FOSS）

由西班牙胡安卡洛斯國王大學（URJC）的 JdeRobot 社群開發，是一套以 ROS 2（Humble）與 **Gazebo 模擬器**為基礎的實作練習平台，提供約 35 個練習，涵蓋自主車、移動機器人、無人機、電腦視覺與工業機器人[^roboticsacademy][^racademy_site]。授權為 **GPL-3.0**，約 **521 顆星**、390 次 fork，且持續活躍提交（2026-11-26 仍有推送）[^roboticsacademy]。

其練習本身具高度遊戲化命名與目標，例如[^racademy_exercises]：

- **Labyrinth Escape（逃出迷宮）**：機器人需依視覺線索逃出迷宮。
- **Drone Cat and Mouse（無人機貓抓老鼠）**：兩台四旋翼的追逐遊戲。
- **Drone Gymkhana（無人機障礙賽）**：以障礙賽學習不同飛行控制。
- **Amazon Warehouse（亞馬遜倉庫）／Package Delivery（包裹遞送）**：倉儲揀貨與配送任務。
- **Rescue People（救援人員）**：辨識人臉並回報位置。
- **Follow Line（循線競速）**：在一級方程式賽道上循紅線完成一圈。
- **Autoparking（自動停車）／Car Junction（路口通行）**：情境式駕駛任務。

學生在瀏覽器的網頁編輯器中撰寫 Python 或 C++ 程式，透過 HAL（硬體抽象層）讀取感測器、命令致動器，再按「Start」把程式送進內含 Gazebo 的容器執行，並即時以 VNC 觀看模擬畫面[^racademy_site]。練習可透過 Docker 映像（RADI）在本機離線執行，或於線上平台 **Unibotics** 操作[^racademy_site]。

RoboticsAcademy 的競賽機制由論文描述為一套自動化競賽系統：以虛擬使用者 **CeremonyMaster** 載入並執行所有參賽者程式、自動評分，並將結果顯示於動態網頁、同時透過 Twitch 直播；首場試驗以「Follow Line」練習進行，超過 50 名大學生參與[^racademy_paper]。2025 年另有論文描述以 Django 後端、React 前端與 PostgreSQL 資料庫強化的遊戲化機制，並以 26 名工程學生進行試驗[^gamification_paper]。相關基礎設施（Gazebo 機器人、場景與啟動器）另存於 `JdeRobot/RoboticsInfrastructure`（GPL-3.0，約 69 顆星）[^roboticsinfra]。

### Robotics CTF（RCTF）

由 Alias Robotics 開發的機器人安全「奪旗（Capture The Flag）」遊戲，每個情境都是一個 Gazebo 模擬，玩家在瀏覽器中入侵模擬機器人、尋找 flag[^rctf]。授權為 **GPL-3.0**，約 **43 顆星**，但儲存庫已於 **2026-07-14 封存（archived）**，不再維護[^rctf]。其後繼產品 Alurity 是否開源並不明確[^rctf]。

## 二、競賽型模擬環境（具遊戲、計分、排行榜性質）

這一類並非「教學遊戲」，而是把 Gazebo 當作競賽場地，具有任務、計分與排名，學習效果來自「為比賽做準備」的動機。

| 專案 | 開發者 | 授權 | 星數 | Gazebo 版本 | 說明 |
|---|---|---|---|---|---|
| **Virtual RobotX（VRX）** | OSRF | Apache-2.0 | 770 | Gazebo Harmonic＋ROS 2 Jazzy | 自主水面載具競賽模擬，另有 Gazebo Classic 分支[^vrx] |
| **DARPA SubT（虛擬組）** | OSRF | 未明確標示 | 372 | Ignition Gazebo | 地下隧道搜救競賽，內含 Gazebo 資產與 ROS 介面[^subt] |
| **NIST ARIAC** | NIST | 未明確標示 | 150 | Gazebo Harmonic＋ROS 2 Jazzy | 工業自動化「組件組裝」競賽，於模擬倉庫進行[^ariac] |
| **MBZIRC 海事挑戰** | OSRF | Apache-2.0 | 94 | Ignition Fortress | 海事大挑戰模擬器[^mbzirc] |
| **RoboCup 中型組仿真** | nubot-nudt | Apache-2.0 | 108 | Gazebo（ROS） | 中國機器人大賽中型組仿真比賽程式[^simatch] |
| **RoboCup 3D 模擬（OSRF）** | OSRF | BSD-3-Clause | 20 | Gazebo 4.x | 以 Gazebo 與 ROS 進行的 3D 足球模擬，2015 年後停更[^robocup3d] |

## 三、強化學習 Gym 環境（把 Gazebo 包成遊戲式訓練場）

這類工具把 Gazebo／Ignition Gazebo 包裝成 OpenAI Gym 介面，讓研究者與學生以「反覆遊玩、累積分數」的方式訓練機器人行為。

| 專案 | 授權 | 星數 | 狀態 | 說明 |
|---|---|---|---|---|
| **gym-gazebo2** | Apache-2.0 | 483 | 已封存（2019） | 以 ROS 2 與 Gazebo 開發與比較強化學習演算法的工具組[^gymgazebo2] |
| **gym-ignition** | LGPL-3.0 | 252 | 2024 年後停更 | 以 Ignition Gazebo 模擬的 OpenAI Gym 機器人環境框架[^gymignition] |
| **F1TENTH Gym** | MIT | 255 | 活躍 | 1:10 比例自主賽車的 Gym 環境，串接 F1TENTH 競賽系列[^f1tenth] |

另需注意，社群中常被誤認為 Gazebo 生態的高星專案實為其他模擬器，例如 `gym-pybullet-drones`（MIT，約 2,221 顆星）使用 PyBullet[^gympybullet]、`microsoft/AirSim`（約 18,639 顆星）建構於 Unreal Engine／Unity 而非 Gazebo[^airsim]，兩者不應混為一談。

## 四、周邊機器人程式遊戲（不使用 Gazebo，但同屬「寫程式驅動機器人」）

若目標是「以遊戲建立程式設計與機器人邏輯的基礎」，以下專案成熟度遠高於 Gazebo 專用遊戲，可作為前置訓練。

| 專案 | 授權 | 星數 | 說明 |
|---|---|---|---|
| **Colobot: Gold Edition** | GPL-3.0 | 約 1,300 | 3D 即時戰略遊戲，玩家以類 C++／Java 的 CBOT 語言撰寫程式控制機器人殖民外星球；內含程式設計課程與挑戰，定位為教育型 RTS[^colobot] |
| **Robocode** | EPL-1.0 | 819 | Java／Kotlin 坦克對戰程式設計遊戲，教學程式邏輯與 AI 策略[^robocode] |
| **Robocode Tank Royale** | Apache-2.0 | 276 | Robocode 次世代版本，支援 Python、Java、C#、TypeScript 與 WebSocket 連線對戰[^tankroyale] |
| **DroidQuest** | MIT | 147 | 1984 年經典《Robot Odyssey》的 Java 重製版，以數位邏輯與機器人程式設計為主題[^droidquest] |

此外，中文圈 MOOC《機器人作業系統入門》的配套程式碼 `ROS-Academy-for-Beginners`（約 1,300 顆星）內含 Gazebo 機器人模擬範例，但屬教學課程而非遊戲，且未標示授權、2019 年後停更[^rosacademy]。ROBOTIS 的 `turtlebot3_simulations`（Apache-2.0，約 547 顆星）與 `turtlebot3_autorace`（Apache-2.0，約 115 顆星）為 TurtleBot3 的 Gazebo 模擬與自主駕駛教材[^tb3sim][^tb3race]。

## 五、零星「Gazebo／ROS 遊戲」個人專案

檢索 GitHub 可發現多個嘗試把 Gazebo 變成遊戲的個人或課堂專案，但普遍星數極低、授權不明或已停更：

| 專案 | 星數 | 授權 | 是否 FOSS | 說明 |
|---|---|---|---|---|
| **NVJRs/ros2quest** | 0 | 學術授權（保留所有權利） | **否** | 15 關卡制的 ROS 2 學習遊戲，含 Gazebo 迷你世界、XP 與連勝加分、最終魔王關，但授權為「Academic，All rights reserved」，不可自由再散布[^ros2quest] |
| **vtalpaert/tag-game-bt-nav2** | 0 | 未標示 | 不明 | 以行為樹（Behavior Trees）在 Gazebo 中玩兩機器人「鬼抓人」的 ROS 2 課程練習[^taggame] |
| **Kakcalu13/feagi_game** | 3 | Apache-2.0 | 是 | 結合 FEAGI、ROS 2、Gazebo 與 Godot 的小遊戲[^feagi] |
| **caasted/sphere_games** | 2 | MIT | 是 | 在 Gazebo 中以球形機器人進行「奪旗」的強化學習練習[^spheregames] |
| **fectec/puzzlebot-sim** | 2 | Apache-2.0 | 是 | ROS 2 差速驅動 AMR 的數位孿生，含倉儲任務情境[^puzzlebot] |

## 綜合比較

下表整理本報告涵蓋、且與 Gazebo 直接相關的主要 FOSS 資源（星數以 2026-11-27 前後查核的 GitHub API 為準，可能隨時變動）：

| 名稱 | 類型 | 開發者／組織 | 授權 | GitHub 星數 | 使用 Gazebo | 活躍度 |
|---|---|---|---|---|---|---|
| Gazebo Sim（gz-sim） | 模擬器本體 | GazeboSim | Apache-2.0 | 1,597 | 是（本體） | 活躍 |
| Gazebo Classic | 模擬器本體 | GazeboSim | Apache-2.0 | 約 1,300 | 是（本體） | 已封存 |
| gazebo_ros_pkgs | ROS 橋接 | ros-simulation | 未標示 | 865 | 是 | 已封存 |
| Virtual RobotX（VRX） | 競賽模擬 | OSRF | Apache-2.0 | 770 | 是 | 活躍 |
| JdeRobot RoboticsAcademy | 遊戲化練習平台 | JdeRobot | GPL-3.0 | 521 | 是 | 活躍 |
| gym-gazebo2 | RL Gym | AcutronicRobotics | Apache-2.0 | 483 | 是 | 已封存 |
| DARPA SubT（虛擬組） | 競賽模擬 | OSRF | 未明確標示 | 372 | 是 | 停更（2024） |
| F1TENTH Gym | RL Gym | f1tenth | MIT | 255 | 否（自有模擬） | 活躍 |
| gym-ignition | RL Gym | robotology-legacy | LGPL-3.0 | 252 | 是（Ignition） | 停更（2024） |
| NIST ARIAC | 競賽模擬 | NIST | 未明確標示 | 150 | 是 | 活躍 |
| RoboCup 中型組仿真 | 競賽模擬 | nubot-nudt | Apache-2.0 | 108 | 是 | 停更（2021） |
| MBZIRC 海事挑戰 | 競賽模擬 | OSRF | Apache-2.0 | 94 | 是（Ignition） | 停更（2022） |
| Robotics Infrastructure | 平台基礎設施 | JdeRobot | GPL-3.0 | 69 | 是 | 活躍 |
| Robotics CTF（RCTF） | 安全奪旗遊戲 | Alias Robotics | GPL-3.0 | 43 | 是 | 已封存（2026-07） |
| RoboCup 3D 模擬 | 競賽模擬 | OSRF | BSD-3-Clause | 20 | 是 | 停更（2015） |
| feagi_game | 迷你遊戲 | Kakcalu13 | Apache-2.0 | 3 | 是 | 停更（2025） |
| sphere_games | 奪旗 RL | caasted | MIT | 2 | 是 | 停更（2018） |
| puzzlebot-sim | 任務模擬 | fectec | Apache-2.0 | 2 | 是 | 低度活躍 |
| tag-game-bt-nav2 | 鬼抓人練習 | vtalpaert | 未標示 | 0 | 是 | 低度活躍 |
| ROS2Quest | 關卡制遊戲 | NVJRs | 學術授權（非 FOSS） | 0 | 是 | 低度活躍 |

（另有 Colobot、Robocode、DroidQuest 等機器人程式遊戲，因不使用 Gazebo 而另列於第四節。）

## 關鍵發現：FOSS 生態存在明顯缺口

1. **沒有「Gazebo 專用教學遊戲」**：多輪獨立檢索均未找到以遊戲形式直接教 Gazebo 本身（SDF／URDF／世界檔／外掛）的成熟 FOSS 專案。Gazebo 官方僅提供傳統文字教學[^gzsim]，學術與社群層面則以練習平台與競賽為主。
2. **最接近的 FOSS 答案是 RoboticsAcademy**：它以 Gazebo 為後端、以關卡與競賽包裝學習，是 GPL-3.0 授權、約 521 顆星且活躍維護的唯一大型選項[^roboticsacademy]。
3. **競賽取代遊戲**：OSRF、NIST 等機構釋出的 Gazebo 競賽模擬器（VRX、SubT、ARIAC、MBZIRC）雖具任務與計分性質，但其目標是訓練參賽隊伍，而非循序引導初學者學習 Gazebo 操作。
4. **少數「真遊戲」多不可用**：最像遊戲的 ROS2Quest 授權為「保留所有權利」，不屬 FOSS[^ros2quest]；Robotics CTF 已封存[^rctf]；其餘 Gazebo 小遊戲星數多為 0–3、缺乏維護。
5. **RL Gym 生態已轉向**：早期以 Gazebo 為基礎的 gym-gazebo2、gym-ignition 均已停止維護，新專案（如 gym-pybullet-drones、AirSim、F1TENTH）多改用 PyBullet、Unreal 或自製模擬器，顯示「以 Gazebo 作為遊戲式訓練場」的動能正在減弱[^gymgazebo2][^gymignition][^gympybullet][^airsim]。

## 觀察與建議

1. **若要在現有 FOSS 上起步**：以 JdeRobot RoboticsAcademy 為首選，它同時滿足「Gazebo」、「遊戲化」、「GPL-3.0 開源」、「活躍維護」四項條件[^roboticsacademy]。
2. **若想自建 Gazebo 學習遊戲**：此領域確實存在空白。可參考 Kubernetes 遊戲化的設計經驗（以真實指令、關卡、計分、成就為核心）[^k8sgames]，並以 Gazebo 的實際痛點（SDF／URDF 撰寫、外掛除錯）作為關卡主題。
3. **周邊遊戲可作前置訓練**：若學習者尚無程式設計或機器人邏輯基礎，Colobot、Robocode、DroidQuest 等成熟機器人程式遊戲是低摩擦的暖身選擇[^colobot][^robocode][^droidquest]。
4. **留意授權**：Gazebo 本體與多數官方競賽模擬器為 Apache-2.0，RoboticsAcademy 為 GPL-3.0，RL Gym 環境多為 MIT 或 Apache-2.0；但部分熱門「Gazebo 遊戲」專案（如 ROS2Quest）採保留所有權利的學術授權，不可視為 FOSS[^ros2quest][^vrx][^gymgazebo2][^f1tenth]。

## 參考文獻

[^gzsim]: GazeboSim. (2026). *gz-sim* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/gazebosim/gz-sim

[^gzclassic]: GazeboSim. (2025). *gazebo-classic* [Computer software]. Retrieved 2026-11-27, from https://github.com/gazebosim/gazebo-classic

[^gzros]: ros-simulation. (2025). *gazebo_ros_pkgs* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/ros-simulation/gazebo_ros_pkgs

[^gazebosim_site]: GazeboSim. (n.d.). *Gazebo documentation and tutorials*. Retrieved 2026-11-27, from https://gazebosim.org

[^k8sgames]: rohitg00. (2026). *k8sgames* [Computer software]. Retrieved 2026-11-27, from https://github.com/rohitg00/k8sgames

[^roboticsacademy]: JdeRobot. (2026). *RoboticsAcademy* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/JdeRobot/RoboticsAcademy

[^racademy_site]: JdeRobot. (n.d.). *RoboticsAcademy*. Retrieved 2026-11-27, from https://jderobot.github.io/RoboticsAcademy/

[^racademy_exercises]: JdeRobot. (n.d.). *RoboticsAcademy exercises*. Retrieved 2026-11-27, from https://jderobot.github.io/RoboticsAcademy/exercises/

[^racademy_paper]: JdeRobot. (2022). Automatic competitions in the Unibotics open online robot programming web. In *ROBOT 2022: Advances in Robotics*. Springer. Retrieved 2026-11-27, from https://link.springer.com/chapter/10.1007/978-3-031-21065-5_38

[^gamification_paper]: JdeRobot. (2025). Gamification in a web-based platform for teaching robotics engineering. In *ROBOT 2025* (pp. 1-8). Springer. Retrieved 2026-11-27, from https://link.springer.com/chapter/10.1007/978-3-031-98762-5_33

[^roboticsinfra]: JdeRobot. (2026). *RoboticsInfrastructure* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/JdeRobot/RoboticsInfrastructure

[^rctf]: Alias Robotics. (2026). *RCTF* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/aliasrobotics/RCTF

[^vrx]: OSRF. (2026). *vrx* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/osrf/vrx

[^subt]: OSRF. (2024). *subt* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/osrf/subt

[^ariac]: NIST. (2026). *ARIAC* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/usnistgov/ARIAC

[^mbzirc]: OSRF. (2022). *mbzirc* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/osrf/mbzirc

[^simatch]: nubot-nudt. (2021). *simatch* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/nubot-nudt/simatch

[^robocup3d]: OSRF. (2015). *robocup_3d_simulation* [Computer software]. Retrieved 2026-11-27, from https://github.com/osrf/robocup_3d_simulation

[^gymgazebo2]: AcutronicRobotics. (2019). *gym-gazebo2* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/AcutronicRobotics/gym-gazebo2

[^gymignition]: robotology-legacy. (2024). *gym-ignition* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/robotology/gym-ignition

[^f1tenth]: f1tenth. (2026). *f1tenth_gym* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/f1tenth/f1tenth_gym

[^gympybullet]: learnsyslab. (2026). *gym-pybullet-drones* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/utiasDSL/gym-pybullet-drones

[^airsim]: Microsoft. (2026). *AirSim* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/microsoft/AirSim

[^colobot]: TerranovaTeam. (2024). *Colobot: Gold Edition* [Computer software]. Retrieved 2026-11-27, from https://colobot.info/

[^robocode]: Robocode. (n.d.). *Robocode* [Computer software]. Retrieved 2026-11-27, from https://github.com/robo-code/robocode

[^tankroyale]: Robocode. (n.d.). *Robocode Tank Royale* [Computer software]. Retrieved 2026-11-27, from https://github.com/robocode-dev/tank-royale

[^droidquest]: Foote, T. (n.d.). *DroidQuest* [Computer software]. Retrieved 2026-11-27, from https://github.com/ThomasFooteDQ/DroidQuest

[^rosacademy]: sychaichangkun. (2019). *ROS-Academy-for-Beginners* [Computer software]. Retrieved 2026-11-27, from https://github.com/sychaichangkun/ROS-Academy-for-Beginners

[^tb3sim]: ROBOTIS. (2025). *turtlebot3_simulations* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/ROBOTIS-GIT/turtlebot3_simulations

[^tb3race]: ROBOTIS. (2025). *turtlebot3_autorace* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/ROBOTIS-GIT/turtlebot3_autorace

[^ros2quest]: NVJRs. (2026). *ros2quest* [Computer software]. Retrieved 2026-11-27, from https://github.com/NVJRs/ros2quest

[^taggame]: vtalpaert. (2025). *tag-game-bt-nav2* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/vtalpaert/tag-game-bt-nav2

[^feagi]: Kakcalu13. (2025). *feagi_game* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/Kakcalu13/feagi_game

[^spheregames]: caasted. (2018). *sphere_games* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/caasted/sphere_games

[^puzzlebot]: fectec. (2026). *puzzlebot-sim* [Computer software]. Retrieved 2026-11-27, from https://api.github.com/repos/fectec/puzzlebot-sim
