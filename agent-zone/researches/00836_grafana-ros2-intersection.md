# Grafana 與 ROS 2 體系的交集程度分析：少數案例還是通用案例？

## 摘要

「Grafana 與 ROS 2 的交集高不高」這個問題無法用單一答案回答，因為兩者在**不同分層**上的交集程度差異極大。本報告的結論是：

- 在**營運遙測層**（topic 頻率、延遲、抖動、CPU／記憶體、I/O、日誌、車隊 KPI），Grafana 已接近**通用案例**，是 ROS 2 生態圈工具作者預設的輸出端與事實標準儀表板[^pulse][^ebpf][^transitive][^drl]。
- 在**機器人本體資料視覺化層**（3D 場景、點雲、影像、TF、URDF、即時高頻訊號），Grafana 幾乎不出現，該領域由 Foxglove、PlotJuggler、RViz、rosboard 主導，屬**少數甚至不適用**的案例[^foxdocs][^pj][^rosboard]。
- 在**官方支援層**，ROS 2 官方文件完全不提 Grafana 或 Prometheus，也沒有官方的 ROS 2→Prometheus exporter；官方推薦的視覺化工具是 Foxglove[^foxdocs][^sysmetrics]。
- 在**社群自建規模層**，GitHub 上 `ros2 grafana` 關鍵字僅約 16 個儲存庫，星數最高者僅 32 顆，屬**小眾**；相對地 PlotJuggler 約 6.3k 星、rosboard 約 1.2k 星、ros-foxglove-bridge 約 295 星[^ghsearch][^pj][^rosboard][^foxbridge]。

因此精確的判準是：**Grafana 是 ROS 2 在「後端／營運監控」面向的通用解，而不是「機器人資料視覺化」面向的通用解。**

---

## 一、先釐清兩個體系是什麼

### 1.1 Grafana

Grafana 是一套通用的觀測性與分析平台，主要處理**時間序列指標（metrics）、日誌（logs）與告警（alerting）**。它的核心能力是「把任何資料來源的數值畫成時間序列面板」，本身並不理解機器人領域的資料語意（例如座標轉換、點雲、URDF）[^foxblog]。

### 1.2 ROS 2

ROS 2（Robot Operating System 2）是機器人中介軟體框架，其資料模型是**節點（node）與主題（topic）構成的圖（graph）**，訊息內容包含高頻感測資料、影像、點雲、座標轉換（TF）等。ROS 2 本身不提供內建的長時序監控堆疊[^foxdocs][^pulse]。

### 1.3 交集的技術本質

兩者交集必然發生在「把 ROS 2 的狀態轉譯成時間序列指標」這一步。這個轉譯層正是整個問題的關鍵，也是官方缺席、社群碎片化的地方[^pulse][^sysmetrics]。

```mermaid
flowchart LR
    subgraph ROS2["ROS 2 領域"]
        N["節點 / 主題 / QoS"]
        M["訊息內容<br/>影像 / 點雲 / TF"]
        D["/diagnostics"]
    end
    subgraph BRIDGE["轉譯層（交集關鍵）"]
        E1["指標 exporter<br/>Prometheus / OTLP"]
        E2["日誌轉送<br/>rsyslog / Fluent Bit / Vector"]
        E3["錄檔索引<br/>MCAP / rosbag2"]
    end
    subgraph GF["Grafana 領域"]
        P["Prometheus / InfluxDB<br/>PostgreSQL / Loki / ClickHouse"]
        G["Grafana 儀表板<br/>與告警"]
    end
    N --> E1 --> P --> G
    D --> E1
    D --> E2 --> P
    M --> E3 --> P
    M -.->|"語意不適合<br/>時間序列化"| G
```

---

## 二、技術路徑盤點：ROS 2 資料怎麼進到 Grafana

目前可查證的路徑可歸為四類，皆屬「指標化後再交給 Grafana」的模式。

### 2.1 低侵入探針 → Prometheus → Grafana

| 專案 | 說明 | 星數 |
|---|---|---|
| `ros2_pulse` | 以 `LD_PRELOAD` 掛載探針，量測所有主題的發布／回呼頻率、gap 與節點存活，內含 Prometheus、OTLP 與 Grafana 支援，並附 `examples/grafana/docker-compose.yml` 一鍵起儀表板[^pulse] | 約 59 |
| `ros2ebpf` | 以 eBPF 取得每個 ROS 2 程序的 topic／service 頻率與丟包指標，直接隨附 Grafana Alloy 設定、Prometheus 告警規則與 Grafana 儀表板[^ebpf] | 未查得 |
| `ros2-performance-monitoring` | 把 ROS 2 基準測試輸出轉成 Prometheus 指標並附 Grafana 儀表板[^perf] | 約 2 |
| `ros_blackbox_exporter` | 匯出基本主題統計給 Prometheus[^ghsearch] | 約 0 |
| `autoware-exporter` | Autoware 多車 ROS 2 遙測的唯讀 Prometheus exporter，搭配 Grafana[^ghsearch] | 約 1 |

### 2.2 ROS 2 節點直接寫入時序資料庫 → Grafana

| 專案 | 說明 | 星數 |
|---|---|---|
| `diagnostic_remote_logging` | **ROS 官方 `ros/diagnostics` 儲存庫**內的套件，其 `influxdb_connector` 節點訂閱 `/diagnostics_agg` 與 `/diagnostics_toplevel_state`，把統計與等級寫入 InfluxDB v2，文件明言「enabling use with tools like Grafana」，並有 "Grafana Integration" 變更紀錄[^drl] | 官方套件 |
| `ros2_monitor_grafana` | 訂閱主題量測 Hz 後寫入 InfluxDB，附現成 Grafana 儀表板（UID `iB7BZKcVx2`，每 5 秒刷新，含 gauge／histogram／time series 三種面板）[^monitor] | 約 32 |
| `ros2_data_collection`（DC） | 模組化資料收集框架，以 Vector 轉送到 PostgreSQL／InfluxDB 等，再由 Grafana 呈現[^dc] | 約 119 |
| `ros2_arduino_grafana` 等教學專案 | 教學性質的 InfluxDB + Grafana 範例[^ghsearch] | 0 |

### 2.3 錄檔索引平台 → Grafana 資料源外掛

| 專案 | 說明 |
|---|---|
| Foxglove Grafana 資料源外掛 | Foxglove 官方開發的 Grafana data source 外掛（`foxglovedev-foxglove-datasource`，v0.1.2，需 Grafana ≥ 11.5.0），以 FoxQL 查詢其平台索引，把機器人錄檔中的數值欄位（如 `/imu.linear_acceleration.x`、`/battery.percentage`）畫成 Grafana 時間序列。屬**付費 Enterprise 加購**功能[^foxplugin][^foxblog] |
| ReductStore Grafana 外掛 + ReductROS 擴充 | 以 MIT 授權的資料源外掛（v1.3.0，相容 Grafana 10+）搭配 ReductStore Pro 的 ReductROS 擴充，在 Grafana 查詢時即時把 ROS 2 的 CDR 二進位訊息解碼成 JSON，必要時把影像／點雲以 base64 或 JPEG 編碼[^reduct] |

### 2.4 廠商／官方工具鏈的既有整合

| 來源 | 說明 |
|---|---|
| Intel Robotics System Profiler（ROS2 KPI Toolkit） | Intel 官方 Open Edge Platform 文件，以 Prometheus + Grafana 呈現主題頻率、處理延遲、抖動、CPU／記憶體、I/O throughput，提供 `make grafana-start`、`make grafana-export-live` 等指令[^intel] |
| Vulcanexus（eProsima） | 官方教學示範 Fast DDS Statistics Backend → Prometheus exporter → Prometheus → Grafana，文中稱 Prometheus「offering seamless interoperability with other analytics and visualization applications such as Grafana」[^vulc] |
| Transitive 2.0 | 車隊管理平台加入 ClickHouse 時序儲存、**Grafana 視覺化**與 Alertmanager 告警，訴求「longitudinal as well as historic views of the fleet」[^transitive] |

---

## 三、量化證據：社群規模到底有多大

單看「有沒有人做」容易高估交集，必須看規模。

| 指標 | 數值 |
|---|---|
| GitHub 搜尋 `ros2 grafana` 的儲存庫總數 | 約 16 個[^ghsearch] |
| 該搜尋結果中星數最高者 | `ros2_monitor_grafana`，32 星[^ghsearch][^monitor] |
| GitHub 搜尋 `ros2 prometheus exporter` | 約 3 個[^ghsearch] |
| PlotJuggler（ROS 2 時序視覺化事實標準） | 約 6.3k 星、839 fork[^pj] |
| rosboard（ROS 主題網頁檢視） | 約 1.2k 星[^rosboard] |
| ros-foxglove-bridge | 約 295 星、133 fork，且為 ROS 2 官方 apt 套件 `ros-$ROS_DISTRO-foxglove-bridge`[^foxbridge] |
| Grafana 官方外掛市集中專屬 ROS／機器人外掛 | **0 個**（最接近者為 Yamcs 航太任務控制 App 與 Fraunhofer SensorThings 資料源）[^catalog] |
| Grafana.com 上的機器人相關社群儀表板 | 例如 Dashboard 2585 "robot"、Dashboard 11541 "Robot Framework" 等零星項目[^dash] |

`ros2 grafana` 只有 16 個儲存庫、最高 32 星，對照 PlotJuggler 的 6.3k 星，差距約兩個數量級。這說明**「自己從零接一條 ROS 2→Grafana 管線」在社群中屬於小眾行為**。

---

## 四、官方立場：ROS 2 專案本身怎麼看

這是判定的關鍵證據。

1. **官方文件不提 Grafana／Prometheus。** ROS 2 rolling 官方文件中的「Visualizing ROS 2 data with Foxglove」頁面，完整推薦 Foxglove 與 `foxglove_bridge`（含 3D、Diagnostics、Image、Log、Plot、URDF、Topic Graph 等面板），**全文完全沒有出現 Grafana 或 Prometheus 一詞**[^foxdocs]。
2. **官方沒有可用的指標收集套件。** ROS Tooling 工作小組的 `system_metrics_collector` 已於 2021 年 6 月封存（約 20 星），且無後繼者[^sysmetrics]。
3. **官方把內建統計功能移除。** `rclcpp` 在 rolling 分支移除了內建的 topic statistics publisher，使下一個發行版不再隨附該功能；`ros2_pulse` 的 `pulse_bridge` 正是為了補上這個空缺[^pulse]。
4. **PMC 會議曾對 Grafana 的維護成本提出保留。** 2026 年 6 月 2 日的 ROS PMC 會議紀錄顯示，針對 GSoC 的效能監控儀表板專案，「Grafana/Prometheus was suggested, but @cottsay raised concerns over infrastructure maintenance burden and suggested looking into static JSON with client-side rendering」[^pmc]。
5. **原始碼層級查證為零。** 對 `github.com/ros2/ros2_documentation` 全體 `.rst` 檔與 `github.com/ros2/design` 做全文檢索，「Grafana」與「Prometheus」皆為**零筆命中**；`ros2` 組織下的命中僅出現在無關的外部相依儲存庫中[^sourcegraph]。這排除了「文件有寫但入口不明顯」的可能。
6. **Open-RMF 自建儀表板，不用 Grafana。** 車隊管理框架 Open-RMF 的網頁儀表板 `rmf-web`（約 141 星）以 React 18 + Vite + MUI + Three.js 自行開發，儲存庫中完全沒有 Grafana 的痕跡，也沒有 `ros-$DISTRO-grafana` 這類套件存在[^rmfweb]。

換言之，**官方層面的交集接近於零，且官方明確偏好輕量方案。**

---

## 五、社群與業界的實際態度

社群話語的分歧比官方立場更豐富。彙整 ROS Discourse 上與 Grafana 直接相關的討論串，態度可分為三類。

### 5.1 把 Grafana 當成預設輸出端（主流）

- `ros2_pulse` 公告串（2026-08-24）與後續 Grafana 儀表板串（2026-10-14）都直接附上 Grafana 儀表板範例，並以「warn 燈號在相機主題掉到 25 Hz 以下時亮起」作為賣點[^pulse][^pulsethread2]。
- `ros2ebpf`（2026-11-13）由 Sony AI 的 Tomoya Fujita 發布，預設交付物就包含 Grafana Alloy 設定、Prometheus 告警規則與 Grafana 儀表板[^ebpf]。
- `ROSscope`（2026-06-07）自我定位為「Prometheus + Grafana but with native ROS 2 awareness」，首次開機即自動佈建 Grafana 儀表板[^rosscope]。
- `diagnostic_remote_logging` 公告（2025-05-12）明言此舉是為了「long-term trend analysis, visualisation in Grafana」，適合「larger deployments across multiple systems」，該串獲得 12 個讚[^drlthread]。
- ROS 2 日誌經 rsyslog → Fluentd → Loki → Grafana 的管線（2024-09-06）也被提出[^logs]。
- 更早的例子包括 2020-07-31 的資源監控討論（「We're using both InfluxDB and Logstash... which connect to Grafana and Kibana」）與 2021-08-25 的 DDS Prometheus exporter 公告[^mitigate][^dds]。

### 5.2 質疑 Grafana 的適用性與成本

- **維護負擔**：如上節 PMC 會議紀錄[^pmc]。
- **面板語意不匹配**：2026-05-09 的 `Altara` 專案（ROS 2 儀表板用 React 元件庫）作者指出「Everything either looked like a Grafana panel or required running a full desktop application」，因此自行開發替代方案[^altara]。
- **過重**：2026-07-04 的討論直言「Your options are to run Foxglove or Grafana as separate infrastructure and iframe them in, or hand-roll canvas components from scratch」，把 Grafana 視為對輕量嵌入式儀表板而言過重的外部基礎設施[^reactdash]。
- **替代技術棧興起**：ROS2 x OpenTelemetry（2025-10-22）採後端中立策略，以 SigNoz 為主、Grafana 列為「planned」[^otel]。

### 5.3 顯示領域仍未收斂

- 「How do you monitor your robot diagnostics (topic rates)?」（2024-12-19）是該類別最熱門的討論串（49 讚、約 2,947 次瀏覽），社群各自分享不同技術棧，並無共識[^topicsrates]。
- 「Is there a working group for maintaining ROS 2-based robots in industry?」（2026-03-03，52 讚）顯示業界仍在討論是否需要專責工作小組處理車隊維運與可觀測性，等於承認**目前沒有標準技術棧**[^wg]。
- 「What's your stack for debugging robots in the wild?」（2025-10-07）把 telegraf／prometheus／grafana 列為候選之一，而非預設答案[^stack]。

---

## 六、為什麼 Grafana 進不了機器人資料視覺化層

這不是採用率問題，而是資料模型的不匹配，屬結構性限制。

```mermaid
flowchart TB
    subgraph FIT["適合時間序列化"]
        A1["主題頻率 / 延遲 / 抖動"]
        A2["CPU / 記憶體 / I/O"]
        A3["/diagnostics 等級"]
        A4["電池 / 溫度等純量"]
        A5["日誌事件"]
    end
    subgraph UNFIT["不適合時間序列化"]
        B1["3D 場景與 TF 樹"]
        B2["點雲 / 深度影像"]
        B3["相機串流"]
        B4["URDF 模型"]
        B5["原始訊息內容檢視"]
    end
    FIT --> GF["Grafana 面板"]
    UNFIT --> FG["Foxglove / RViz / PlotJuggler / rosboard"]
```

Foxglove 官方說明明確劃分兩者定位：Grafana 負責**長時間的歷史監控與車隊級指標**，Foxglove 負責**即時與錄檔的機器人資料除錯**（3D、影像、圖表、診斷），並直言機器人行為資料原本缺席於商業儀表板之中，需要把兩者接起來才完整[^foxblog]。

值得注意的是，**Foxglove 選擇的是「外掛進 Grafana」而非「取代 Grafana」**[^foxblog][^foxplugin]。這反過來證明 Grafana 在營運儀表板層的地位難以撼動。

---

## 七、判定結論

| 分層 | Grafana 與 ROS 2 的交集 | 判定 |
|---|---|---|
| 官方文件與官方套件支援 | 官方文件 0 次提及，官方 exporter 從缺且相關套件已封存 | **少數案例（幾近於零）** |
| 社群自建管線（DIY） | `ros2 grafana` 約 16 個儲存庫、最高 32 星 | **少數案例** |
| ROS 2 生態工具作者的預設輸出端 | `ros2_pulse`、`ros2ebpf`、`ROSscope` 皆隨附 Grafana 儀表板 | **通用案例** |
| ROS 官方周邊套件 | `diagnostic_remote_logging` 內建 InfluxDB connector 並在文件提及 Grafana | **通用案例（官方周邊層級）** |
| 商業車隊管理產品 | Foxglove（Enterprise）、Transitive 2.0、ReductStore Pro、Intel ROS2 KPI Toolkit | **通用案例（商業層級）** |
| 機器人本體資料視覺化 | 3D／點雲／影像／TF／URDF 完全不適用 | **不適用（非少數，而是錯位）** |
| 單機實驗室除錯 | 社群傾向 `ros2 topic hz`、rqt、PlotJuggler 等輕量方案 | **少數案例** |

**一句話總結：** 若問的是「ROS 2 的營運遙測與車隊監控會不會用 Grafana」，答案是**通用案例，且已接近事實標準**；若問的是「ROS 2 的機器人資料視覺化會不會用 Grafana」，答案是**結構上不適用，實務上由 Foxglove 與 PlotJuggler 主導**；若問的是「官方支援與社群自建規模」，答案是**明確的少數案例**。

這個落差本身是最重要的發現：Grafana 在 ROS 2 生態中扮演的是**被動的資料終點（terminal）**，而不是被整合的框架元件。它之所以能通用，正是因為它對 ROS 2 一無所知，也因此無法取代任何機器人專用的視覺化工具。

---

## 註腳

[^pulse]: Kedia, T. (2026). ros2_pulse [Computer software]. Retrieved 2026-11-28, from https://github.com/TanayK07/ros2_pulse

[^ebpf]: Fujita, T. (2026, November 13). Ros2ebpf: topic/service rates and drop indicators for every ROS 2 process on a host, via eBPF [Msg]. Message posted to https://discourse.ros.org/t/ros2ebpf-topic-service-rates-and-drop-indicators-for-every-ros-2-process-on-a-host-via-ebpf-no-rebuild-or-restart/59744

[^transitive]: Fritz, C. (2026, April 13). What's new in Transitive 2.0: ClickHouse DB storage, Grafana visualizations, Alerting [Msg]. Message posted to https://discourse.ros.org/t/whats-new-in-transitive-2-0-clickhouse-db-storage-grafana-visualizations-alerting/53995

[^drl]: ROS Index. (n.d.). diagnostic_remote_logging. Retrieved 2026-11-28, from https://index.ros.org/p/diagnostic_remote_logging/

[^foxdocs]: Open Robotics. (n.d.). Visualizing ROS 2 data with Foxglove. Retrieved 2026-11-28, from https://docs.ros.org/en/rolling/Integrations-and-related/Related-Projects/Visualizing-ROS-2-Data-With-Foxglove.html

[^pj]: Faconti, D. (2026). PlotJuggler (Version 4.2.1) [Computer software]. Retrieved 2026-11-28, from https://github.com/facontidavide/PlotJuggler

[^rosboard]: Venkatraman, D. (n.d.). rosboard [Computer software]. Retrieved 2026-11-28, from https://github.com/dheera/rosboard

[^sysmetrics]: ROS Tooling Working Group. (n.d.). system_metrics_collector [Computer software]. Retrieved 2026-11-28, from https://github.com/ros-tooling/system_metrics_collector

[^ghsearch]: GitHub. (n.d.). Repository search results for "ros2 grafana". Retrieved 2026-11-28, from https://github.com/search?q=ros2+grafana&type=repositories

[^foxbridge]: Foxglove. (n.d.). ros-foxglove-bridge [Computer software]. Retrieved 2026-11-28, from https://github.com/foxglove/ros-foxglove-bridge

[^foxblog]: Foxglove. (2026, November 17). Foxglove now integrates with Grafana. Retrieved 2026-11-28, from https://foxglove.dev/blog/foxglove-now-integrates-with-grafana

[^foxplugin]: Grafana Labs. (n.d.). Foxglove [Plugin listing]. Retrieved 2026-11-28, from https://grafana.com/grafana/plugins/foxglovedev-foxglove-datasource/

[^monitor]: iwatake2222. (n.d.). ros2_monitor_grafana [Computer software]. Retrieved 2026-11-28, from https://github.com/iwatake2222/ros2_monitor_grafana

[^dc]: Minipada. (n.d.). ros2_data_collection [Computer software]. Retrieved 2026-11-28, from https://github.com/Minipada/ros2_data_collection

[^perf]: ammaarrahmed. (n.d.). ros2-performance-monitoring [Computer software]. Retrieved 2026-11-28, from https://github.com/ammaarrahmed/ros2-performance-monitoring

[^reduct]: ReductStore. (n.d.). Visualize robotics data in Grafana with ReductStore. Retrieved 2026-11-28, from https://www.reduct.store/blog/grafana-visualization-ros-data

[^intel]: Intel. (2026). Grafana dashboard. In Robotics System Profiler documentation (Open Edge Platform 2026.0). Retrieved 2026-11-28, from https://docs.openedgeplatform.intel.com/2026.0/edge-ai-suites/robotics-ai-suite/robotics/dev_guide/tutorials_amr/kpi_monitoring/grafana.html

[^vulc]: eProsima. (n.d.). ROS 2 network statistics inspection with Prometheus. Retrieved 2026-11-28, from https://docs.vulcanexus.org/en/latest/rst/tutorials/tools/prometheus/prometheus.html

[^catalog]: Grafana Labs. (n.d.). Grafana plugin catalog. Retrieved 2026-11-28, from https://grafana.com/grafana/plugins/

[^dash]: Grafana Labs. (n.d.). Robot [Grafana dashboard 2585]. Retrieved 2026-11-28, from https://grafana.com/grafana/dashboards/2585-robot/

[^pmc]: Open Robotics. (2026, June 3). ROS PMC minutes for June 2, 2026 [Msg]. Message posted to https://discourse.ros.org/t/ros-pmc-minutes-for-june-2-2026/55263

[^pulsethread2]: Kedia, T. (2026, October 14). Ros2_pulse: topic rates on a Grafana dashboard, now counting rclpy nodes and loaned messages [Msg]. Message posted to https://discourse.ros.org/t/ros2-pulse-topic-rates-on-a-grafana-dashboard-now-counting-rclpy-nodes-and-loaned-messages/58863

[^rosscope]: Jawad, M. (2026, June 7). ROSscope: Open source observability platform for ROS 2 fleets (v0.1.0) [Msg]. Message posted to https://discourse.ros.org/t/rosscope-open-source-observability-platform-for-ros-2-fleets-v0-1-0/55338

[^drlthread]: Henkel, C. (2025, May 12). Diagnostic remote logging announcement [Msg]. Message posted to https://discourse.ros.org/t/diagnostic-remote-logging-announcement/43696

[^logs]: Fujita, T. (2024, September 6). ROS 2 log system meets rsyslog and FluentBit [Msg]. Message posted to https://discourse.ros.org/t/ros-2-log-system-meets-rsyslog-and-fluentbit/39280

[^mitigate]: Lütkebohle, I. (2020, July 31). How do you mitigate robot bugs and issues related to system resources? [Msg]. Message posted to https://discourse.ros.org/t/how-do-you-mitigate-robot-bugs-and-issues-related-to-system-resources/15682

[^dds]: Sánchez-Mateos, R. (2021, August 25). DDS Prometheus exporter [Msg]. Message posted to https://discourse.ros.org/t/dds-prometheus-exporter/22006

[^altara]: Altara: open-source React component library for ROS2 dashboards [Msg]. (2026, May 9). Message posted to https://discourse.ros.org/t/altara-open-source-react-component-library-for-ros2-dashboards/54668

[^reactdash]: Real-time robot dashboards in React without a separate visualization server [Msg]. (2026, July 4). Message posted to https://discourse.ros.org/t/real-time-robot-dashboards-in-react-without-a-separate-visualization-server/56132

[^otel]: Zobov, S. (2025, October 22). ROS2 x OpenTelemetry: End-to-end telemetry for robotics [Msg]. Message posted to https://discourse.ros.org/t/ros2-x-opentelemetry-end-to-end-telemetry-for-robotics/50658

[^topicsrates]: How do you monitor your robot diagnostics (topic rates)? [Msg]. (2024, December 19). Message posted to https://discourse.ros.org/t/how-do-you-monitor-your-robot-diagnostics-topic-rates/41191

[^wg]: Is there a working group for maintaining ROS 2-based robots in industry? [Msg]. (2026, March 3). Message posted to https://discourse.ros.org/t/is-there-a-working-group-for-maintaining-ros-2-based-robots-in-industry/52899

[^stack]: What's your stack for debugging robots in the wild? [Msg]. (2025, October 7). Message posted to https://discourse.ros.org/t/whats-your-stack-for-debugging-robots-in-the-wild/50451

[^rmfweb]: Open-RMF. (n.d.). rmf-web [Computer software]. Retrieved 2026-11-28, from https://github.com/open-rmf/rmf-web

[^sourcegraph]: Sourcegraph. (n.d.). Search results for "Grafana" in repos matching repo:^github.com/ros2/ros2_documentation$. Retrieved 2026-11-28, from https://sourcegraph.com/search?q=context:global+repo:%5Egithub%5C.com/ros2/ros2_documentation%24+Grafana
