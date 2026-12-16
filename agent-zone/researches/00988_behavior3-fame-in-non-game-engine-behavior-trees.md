# Behavior3 是不是「非遊戲引擎行為樹」中較為有名的實作？

## 摘要

**是的，但需要精確界定範圍。** 在「不綁定特定遊戲引擎、可獨立使用的行為樹（Behavior Tree, BT）實作」中，Behavior3 確實是知名度名列前茅的專案之一，尤其是它的線上視覺化編輯器 **Behavior3Editor**（705 星）與 JavaScript 執行函式庫 **Behavior3JS**（430 星）。然而若以「整體知名度和採用度」排名，**BehaviorTree.CPP**（約 4,337 星）才是這個領域的第一名，只是它的定位以機器人（ROS 2）為主、遊戲為輔。因此更精確的結論是：

- 若限定「**以遊戲 AI 為首要目標、且不綁定引擎**」→ **Behavior3 是這一細分領域最知名的實作**。
- 若泛指「所有非引擎綁定的行為樹實作」→ **BehaviorTree.CPP 更知名**，Behavior3 緊跟在後。

## 一、Behavior3 是什麼

Behavior3 是一套開源的**行為樹框架**，提供一組工具與開放規格，用來為遊戲、模擬、機器人以及其他「以代理（agent）為基礎」的應用建立、設計與使用行為樹[^home]。它由巴西軟體工程師 **Renato de Pontes Pereira**（GitHub 帳號 `@renatopp`）於 **2014 年 10 月**發起，最早的儲存庫 `renatopp/behavior3js` 建立於 2014-10-25[^orig]。官方組織 `github.com/behavior3` 底下的儲存庫則於 **2015 年 6 月**建立[^api-js]。

此框架的設計基礎引用自學術文獻中對行為樹的形式化定義（Marzinotto et al., 2014）[^jsreadme]，並全部以 **MIT 授權**釋出[^org]。

Behavior3 生態系主要包含[^org]：

| 元件 | 角色 | 語言 |
|---|---|---|
| **behavior3js** | 執行函式庫（runtime） | JavaScript |
| **behavior3py** | 執行函式庫 | Python |
| **behavior3editor** | 線上視覺化編輯器 | JavaScript / 網頁 |
| **behavior3.com** | 官方網站原始碼 | Python (Jinja) |

此外，社群也衍生出多個移植版本，最知名的是由中國開發者維護的 **behavior3go**（Go，299 星）[^b3go]，以及 **behavior3erl**（Erlang）等。

## 二、星數與活躍度比較

以下數據擷取自 GitHub API 與專案頁面（擷取日 2026-12-11）[^api-js][^api-editor][^api-py][^api-go][^api-bt][^api-py2]：

| 專案 | 語言 | 星數 | 分支數 | 最後推送 | 定位 |
|---|---|---|---|---|---|
| BehaviorTree.CPP | C++ | 約 4,337 | 884 | 2026-12-14 | 機器人為主、遊戲為輔 |
| py_trees | Python | 656 | 192 | 2026-12-14 | 機器人（ROS 2） |
| **behavior3editor** | JS | **705** | 279 | 2022-12-06（停滯） | 遊戲 AI 編輯器 |
| **behavior3js** | JS | **430** | 114 | 2021-12-23（停滯） | 遊戲 AI 執行函式庫 |
| behavior3go（第三方） | Go | 299 | 122 | 2024-11-15 | 遊戲伺服器 AI |
| behavior3py | Python | 104 | 33 | 2018-10-21（停滯） | 遊戲 AI 執行函式庫 |

值得注意的是，Behavior3 系列專案自 2018 至 2022 年之後基本上**已停止維護**，而 BehaviorTree.CPP 與 py_trees 至今仍持續更新[^api-bt][^api-py2]。

## 三、「有名」的判定：不同範圍有不同答案

### 3.1 以機器人領域而言

BehaviorTree.CPP 是毫無爭議的領導者，它是 ROS 2 中 Nav2 導航堆疊的核心，自我定位為「機器人行為的業界標準」，並搭配圖形化編輯器 **Groot/Groot2**[^btcpp]。其星數約為 Behavior3JS 的 **10 倍**[^api-bt][^api-js]。

### 3.2 以遊戲 AI 領域而言

在遊戲開發社群中，討論行為樹時壓倒性地聚焦於**引擎內建**工具（Unreal 內建 BT、Unity 的 Behavior Designer、Godot 的 LimboAI/Beehave 等），而非獨立函式庫[^reddit]。在少數提及「獨立、可跨引擎」函式庫的情境中：

- **BehaviorTree.CPP** 是綜合採用度最高的獨立函式庫，但其 README 明言「主要使用情境為機器人，也可用來建構遊戲 AI」，設計上偏向非同步／ROS2，並非遊戲優先[^btcpp]。
- **py_trees** 明確以機器人（ROS 2）為目標，幾乎不見於遊戲開發討論[^pytrees]。
- **Behavior3**（behavior3js + behavior3editor）是**唯一以遊戲為第一目標、且不綁定引擎的獨立實作**，其編輯器為瀏覽器式拖放工具、匯出開放 JSON 格式，runtime 輕量、聲稱可同時驅動數百個代理[^jsreadme]。

因此在「**非遊戲引擎、且遊戲優先**」這個精確範圍內，Behavior3 是較為有名的實作。

### 3.3 編輯器比較

| 特性 | Groot / Groot2 | Behavior3Editor |
|---|---|---|
| 平台 | 桌面（C++/Qt） | 線上網頁（亦可下載） |
| 綁定 | 緊綁 BehaviorTree.CPP | 格式無關，匯出 JSON |
| 即時除錯 | 有（免費版限 20 節點，PRO 約 €590/年） | 無，僅為設計編輯器 |
| 授權 | 免費受限 + PRO | MIT，完全免費 |
| 狀態 | 持續維護 | 2022-12 起停滯 |
| 星數 | 約 1,200（Groot） | 705 |

Behavior3Editor 對遊戲 AI 原型設計而言更易上手（瀏覽器式、輸出標準 JSON、不鎖定 runtime），Groot2 功能更強但綁定 BehaviorTree.CPP 且 PRO 功能需付費[^bttools]。

## 四、在中文遊戲開發圈的知名度

Behavior3 在**中文遊戲開發圈明顯更為流行**，這點有多項證據[^zhihu][^csdn1][^csdn2][^tencent][^aliyun][^b3go]：

- **知乎**：關於「有什麼關於行為樹的書值得推薦？」的高票回答中，明確表示「在示例代碼，我使用了 **behavior3** 來編輯行為樹」。
- **CSDN**：多篇專門教學文章，例如「如何快速掌握 Behavior3Editor」、「探索 Behavior3.js」（破千瀏覽）。
- **騰訊雲開發者社群 / 阿里雲**：有專文介紹「行為樹 behavior3go」。
- **behavior3go**：由中國開發者 magicsea 維護，曾用於已發行的手機遊戲《叢林大作戰》，作者並維護 QQ 群（285728047）。
- 另有 **behavior3erl**（Erlang）移植版，服務於中國遊戲常見的伺服器架構（Go、Erlang）。

這種多語言移植生態（Go、Erlang 供伺服器端 AI，JS 供客戶端 AI）特別契合中國遊戲的伺服器架構需求。

## 五、結論

回到原始問題「**behavior3 是不是非遊戲引擎行為樹中較為有名的行為樹實作？**」：

- **是。** Behavior3 是「非引擎綁定、以遊戲為導向」的行為樹實作中最知名的代表，其編輯器與 JS runtime 在遊戲 AI 圈與中文社群都有相當辨識度。
- **但「最有名」的頭銜取決於範圍**：若涵蓋所有非引擎綁定的行為樹函式庫，**BehaviorTree.CPP（約 4,337 星）更知名**，只是它偏機器人領域；Behavior3 系列則長期缺乏維護（多數停在 2018–2022 年）。

> 換言之：**Behavior3 是「遊戲優先的獨立行為樹」領域的知名實作；BehaviorTree.CPP 是「全體獨立行為樹」領域的知名實作。** 兩者分屬不同細分市場的頂端。

## 註腳

[^home]: Behavior3. (n.d.). *Behavior Trees for Everyone*. In behavior3.com source repository. Retrieved 2026-12-11, from https://github.com/behavior3/behavior3.com
[^orig]: renatopp. (2014, October 25). *behavior3js* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/renatopp/behavior3js
[^org]: Behavior3. (n.d.). *GitHub organization repositories*. GitHub. Retrieved 2026-12-11, from https://github.com/behavior3
[^api-js]: GitHub API. (n.d.). *Repository: behavior3/behavior3js*. Retrieved 2026-12-11, from https://api.github.com/repos/behavior3/behavior3js
[^api-editor]: GitHub API. (n.d.). *Repository: behavior3/behavior3editor*. Retrieved 2026-12-11, from https://api.github.com/repos/behavior3/behavior3editor
[^api-py]: GitHub API. (n.d.). *Repository: behavior3/behavior3py*. Retrieved 2026-12-11, from https://api.github.com/repos/behavior3/behavior3py
[^api-go]: GitHub API. (n.d.). *Repository: magicsea/behavior3go*. Retrieved 2026-12-11, from https://api.github.com/repos/magicsea/behavior3go
[^api-bt]: GitHub API. (n.d.). *Repository: BehaviorTree/BehaviorTree.CPP*. Retrieved 2026-12-11, from https://api.github.com/repos/BehaviorTree/BehaviorTree.CPP
[^api-py2]: GitHub API. (n.d.). *Repository: splintered-reality/py_trees*. Retrieved 2026-12-11, from https://api.github.com/repos/splintered-reality/py_trees
[^jsreadme]: Behavior3. (n.d.). *behavior3js README*. GitHub. Retrieved 2026-12-11, from https://github.com/behavior3/behavior3js
[^b3go]: magicsea. (n.d.). *behavior3go: golang behavior tree*. GitHub. Retrieved 2026-12-11, from https://github.com/magicsea/behavior3go
[^btcpp]: BehaviorTree. (n.d.). *BehaviorTree.CPP README*. GitHub. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP
[^pytrees]: Stonier, D., & Castro, S. (n.d.). *py_trees documentation*. Read the Docs. Retrieved 2026-12-11, from https://py-trees.readthedocs.io/
[^reddit]: Reddit. (2023, October). *Which behavior tree library is recommended?* r/gameai. Retrieved 2026-12-11, from https://www.reddit.com/r/gameai/comments/17csq5g/which_behavior_tree_library_is_recommended/
[^bttools]: behaviortrees.com. (2026). *Best behavior tree tools*. Retrieved 2026-12-11, from https://www.behaviortrees.com/learn/best-behavior-tree-tools/
[^zhihu]: 知乎. (n.d.). *有什麼關於行為樹的書值得推薦？* Retrieved 2026-12-11, from https://www.zhihu.com/question/36711679
[^csdn1]: CSDN. (n.d.). *探索 Behavior3.js：强大的行为树库*. Retrieved 2026-12-11, from https://blog.csdn.net/gitblog_00010/article/details/138239752
[^csdn2]: CSDN. (n.d.). *如何快速掌握 Behavior3Editor*. Retrieved 2026-12-11, from https://blog.csdn.net/gitblog_00240/article/details/154782585
[^tencent]: 腾讯云开发者社区. (n.d.). *行为树 behavior3go 介绍*. Retrieved 2026-12-11, from https://cloud.tencent.com/developer/article/1165908
[^aliyun]: 阿里云开发者社区. (n.d.). *行为树 behavior3go 介绍*. Retrieved 2026-12-11, from https://developer.aliyun.com/article/603583
[^groot]: BehaviorTree. (n.d.). *Groot: Graphical editor for BehaviorTree.CPP*. GitHub. Retrieved 2026-12-11, from https://github.com/BehaviorTree/Groot
