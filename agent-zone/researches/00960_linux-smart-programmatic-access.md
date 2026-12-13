# Linux 上以程式化方式取得 S.M.A.R.T. 資訊的介面調查

## 摘要

本報告聚焦於**程式化存取**（programmatic access）：即由程式碼、函式庫、系統呼叫、檔案系統或行程間通訊介面取得 S.M.A.R.T.（Self-Monitoring, Analysis and Reporting Technology，自我監控、分析與報告技術）資料的方式，而非命令列工具或圖形介面的人工操作。內容涵蓋核心層的 ioctl／system call、檔案系統層（sysfs／procfs）、C 函式庫（libatasmart、libblockdev、libnvme）、D-Bus 中介層（udisks2），以及各語言的綁定與 `smartctl` JSON 輸出。

核心結論如下：

- **作業系統並未將 S.M.A.R.T. 資料暴露為 sysfs 或 procfs 屬性**。無論是 ATA、SCSI 或 NVMe，核心都未把 S.M.A.R.T. 屬性、溫度、自我測試結果做成檔案，程式必須透過裝置 ioctl 直接下命令[^sysfs][^diskstats]。
- 最底層的程式化介面是裝置 ioctl：ATA/SATA 用 **SG_IO + ATA PASS-THROUGH (16)** 或傳統 **HDIO_DRIVE_\***，NVMe 用 **NVME_IOCTL_ADMIN_CMD**[^hdio][^nvmeioctl]。
- 若要避免自行實作命令，可用函式庫：**libatasmart**（ATA，C）、**libblockdev**（ATA/SCSI，含 GObject Introspection）、**libnvme**（NVMe，C 與 Python 綁定）[^libatasmart][^libblockdev][^libnvme]。
- 高階程式化介面為 **udisks2 的 D-Bus API**（`org.freedesktop.UDisks2.Drive.Ata` 與 `NVMe.Controller`）[^udisksata][^udisksnvme]。
- 實務上大量工具（含 Python `pySMART`、Go/Rust 專案）是**以子行程呼叫 `smartctl --json` 並解析其 JSON**，這是最務實、跨介質（ATA/SCSI/NVMe/USB）的一致做法[^pysmart][^jsonoutput]。

---

## 一、層次總覽

S.M.A.R.T. 的程式化存取可依抽象層由低至高區分如下：

```mermaid
flowchart TB
    subgraph L4[應用程式層]
        A1[Python / Go / Rust 程式]
    end
    subgraph L3[高階 API 層]
        B1[udisks2 D-Bus]
        B2[libblockdev GI]
        B3[smartctl JSON 子行程]
    end
    subgraph L2[函式庫層]
        C1[libatasmart]
        C2[libnvme]
        C3[libblockdev SMART 插件]
    end
    subgraph L1[核心 / 系統呼叫層]
        D1[SG_IO + ATA PASS-THROUGH]
        D2[HDIO_DRIVE_CMD / TASK / TASKFILE]
        D3[NVME_IOCTL_ADMIN_CMD]
    end
    subgraph L0[裝置層]
        E1[ATA / SATA / SCSI 磁碟]
        E2[NVMe 磁碟]
    end
    A1 --> B1
    A1 --> B2
    A1 --> B3
    B1 --> C3
    B2 --> C3
    B3 --> D1
    C1 --> D1
    C1 --> D2
    C2 --> D3
    C3 --> C1
    C3 --> D1
    D1 --> E1
    D2 --> E1
    D3 --> E2
```

**層級越低、越直接、可靠性越高；層級越高、越方便、但鏈路越長。** 以下逐層說明。

---

## 二、核心層：ioctl 與系統呼叫

程式無法透過一般的 `read()`／`write()` 取得 S.M.A.R.T. 資料，必須使用 `ioctl()`（或經由 `libnvme` 等封裝）向裝置節點下命令。

### 1. ATA / SATA：SG_IO + ATA PASS-THROUGH (16)（建議做法）

現代 Linux 上，對任何 ATA 磁碟（原生 SATA，或位於 SAS/SATA HBA 之後的 SATA）下 ATA 命令的**建議方式**，是使用 SCSI generic 的 `SG_IO` ioctl，搭配 ATA PASS-THROUGH (16) 這道 SCSI 命令（opcode `0x85` = `ATA_16`）[^hdio]。

- **ioctl 編號**：`SG_IO = 0x2285`，標頭 `<scsi/sg.h>`[^hdio]。
- **核心結構 `sg_io_hdr_t`**：包含 `interface_id`（須為 `'S'`）、`dxfer_direction`、`cmd_len`、`dxfer_len`、`dxferp`、`cmdp`、`sbp`、`timeout`、`status`、`host_status`、`resid` 等欄位[^hdio]。
- **資料方向常數**：`SG_DXFER_NONE (-1)`、`SG_DXFER_TO_DEV (-2)`、`SG_DXFER_FROM_DEV (-3)` 等[^hdio]。
- **ATA PASS-THROUGH (16) CDB**（16 位元組）：offset 0 為 opcode `0x85`，offset 4 為 ATA 命令（S.M.A.R.T. 為 `0xB0`），offset 5 為 FEATURES（含協定欄位），其後為 NSECTOR、SECTOR、LCYL、HCYL、SELECT、Control[^hdio]。
- **S.M.A.R.T. 回傳**：核心在 `drivers/ata/libata-scsi.c` 中把 ATA 命令轉譯為實際 taskfile；完成後以 CHECK CONDITION 搭配 sense code `ATA_PASS_THROUGH_INFORMATION_AVAILABLE (0x001D)`，將 ATA 暫存器值（error、nsector、status）打包在 descriptor 格式的 sense 資料中回傳[^hdio]。

這條路徑正是 `smartctl -d sat` 所使用的方式[^hdio]。

### 2. ATA / PATA：傳統 HDIO_DRIVE_* ioctl

針對較舊的 IDE/PATA 磁碟，核心提供三個傳統 ioctl（標頭 `<linux/hdreg.h>`），需 `CAP_SYS_RAWIO`（TASKFILE 另需 `CAP_SYS_ADMIN`）[^hdio]：

| ioctl | 編號 | 用途 |
|---|---|---|
| `HDIO_DRIVE_CMD` | `0x031f` | 執行簡易磁碟命令，傳 4 位元組標頭 + 資料緩衝區[^hdio] |
| `HDIO_DRIVE_TASK` | `0x031e` | 執行 taskfile 命令，僅回狀態、無資料傳輸[^hdio] |
| `HDIO_DRIVE_TASKFILE` | `0x031d` | 傳入完整 `ide_task_request_t`（含 out/in 緩衝區），最靈活但風險最高[^hdio] |

`HDIO_DRIVE_CMD` 用於 S.M.A.R.T. 時，核心會自動帶入 `LCYL=0x4F`、`HCYL=0xC2` 這組已知的 S.M.A.R.T. 魔術密碼[^hdio]。核心文件明確警告 `HDIO_DRIVE_TASKFILE`「極度謹慎使用，一個錯誤就可能損毀資料或讓系統卡死」[^hdio]。

### 3. NVMe：NVME_IOCTL_ADMIN_CMD

NVMe 磁碟以字元裝置（`/dev/nvme0`）的 ioctl 傳送 NVMe Admin Command，標頭 `<linux/nvme_ioctl.h>`[^nvmeioctl]。

- **ioctl 編號**：`NVME_IOCTL_ADMIN_CMD = _IOWR('N', 0x41, struct nvme_admin_cmd)`；另有 `NVME_IOCTL_IO_CMD`（`0x43`）、`NVME_IOCTL_ADMIN64_CMD`（`0x47`）、`NVME_IOCTL_IO64_CMD`（`0x48`）[^nvmeioctl]。
- **核心結構 `nvme_passthru_cmd`**（別名 `nvme_admin_cmd`）：欄位含 `opcode`、`nsid`、`cdw2`、`cdw3`、`metadata`、`addr`、`data_len`、`cdw10`–`cdw15`、`timeout_ms`、`result`[^nvmeioctl]。
- **取得 S.M.A.R.T.**：送 Get Log Page 命令（opcode `0x02`），`cdw10` 打包 NUMDL 與 LID（S.M.A.R.T. 為 `0x02`），`nsid` 用 `0xFFFFFFFF`（控制器全體），資料緩衝區大小 512 位元組[^nvmeioctl]。
- **回傳結構 `struct nvme_smart_log`**（512 位元組）：`critical_warning`、`temperature[2]`（Kelvin）、`avail_spare`、`spare_thresh`、`percent_used`、`data_units_read/written[16]`、`host_reads/writes[16]`、`power_cycles[16]`、`power_on_hours[16]`、`unsafe_shutdowns[16]`、`media_errors[16]`、`num_err_log_entries[16]`、`warning_temp_time`、`critical_comp_time`、`temp_sensor[8]` 等[^nvmeioctl][^libnvme]。`critical_warning` 位元遮罩定義為 `NVME_SMART_CRIT_SPARE (1<<0)`、`TEMPERATURE (1<<1)`、`RELIABILITY (1<<2)`、`MEDIA (1<<3)`、`VOLATILE_MEMORY (1<<4)`[^nvmeioctl]。
- 完成後檢查 `cmd.result`：低 10 位元為狀態碼（SC），0 表示成功[^nvmeioctl]。

### 4. 權限需求

上述 ioctl 大多需要 **root 或 `CAP_SYS_RAWIO`**（部分需要 `CAP_SYS_ADMIN`）[^hdio]。這是 S.M.A.R.T. 程式化存取在容器化環境中常見的痛點：Docker 需 `--cap-add SYS_RAWIO`，NVMe 另需 `SYS_ADMIN`，並以 `--device` 傳入裝置節點[^scrutiny]。

---

## 三、檔案系統層：sysfs 與 procfs（重要限制）

一個常見的誤解是「可以從 `/sys` 或 `/proc` 讀取 S.M.A.R.T.」。**事實上核心未將 S.M.A.R.T. 資料暴露為 sysfs/procfs 屬性**[^sysfs]。各介面實際內容如下：

### 1. `/proc/diskstats` 與 `/sys/block/<dev>/stat`

僅含 **I/O 效能計數器**，與健康無關[^diskstats]。欄位為：讀取完成數、讀取合併數、讀取磁區數、讀取耗時、寫入完成數……；核心 4.18 起新增 4 個 discard 欄位，5.5 起新增 2 個 flush 欄位[^diskstats]。`/sys/block/<dev>/stat` 為相同欄位（去除 major/minor/name 前綴）[^sysfs]。

### 2. `/sys/class/scsi_device/<dev>/`

SCSI/SAS/SATA 磁碟暴露身分屬性（`vendor`、`model`、`rev`、`wwid`、`serial`）與 I/O 計數器（`iorequest_cnt`、`iodone_cnt`、`ioerr_cnt`、`iotmo_cnt`）[^sysfs]。其中 **`ioerr_cnt` 是最接近健康指標的屬性**，但仍非 S.M.A.R.T.。核心不會把 ATA 屬性、溫度或自我測試結果做成個別檔案[^sysfs]。

### 3. `/sys/class/nvme/`

NVMe 驅動（`drivers/nvme/host/sysfs.c`）在控制器層（`/sys/class/nvme/nvme0/`）暴露 `model`、`serial`、`firmware_rev`、`queue_count`、`state`、`transport`、`kato` 等，以及診斷用的 `diag/command_error_count`、`diag/reset_count`；命名空間層（`/sys/class/nvme/nvme0/nvme0n1/`）暴露 `wwid`、`uuid`、`nguid`、`eui`、`nuse` 等[^sysfs]。**但 S.M.A.R.T. 記錄頁（Log ID 0x02）的欄位並未以 sysfs 檔案呈現**[^sysfs]。

### 4. 唯一的例外：hwmon 溫度

NVMe 驅動會**內部**讀取 S.M.A.R.T. 記錄頁以驅動硬體監控（hwmon）感測器，因此溫度可透過 **hwmon API** 取得[^sysfs]。這是核心唯一間接暴露的健康相關資訊，但範圍僅限溫度，且屬感測器抽象而非 S.M.A.R.T. 本身。

**結論**：程式若需要完整 S.M.A.R.T. 資料，仍必須走第二節的 ioctl 路徑；sysfs/procfs 只能提供身分資訊、I/O 統計與（NVMe 的）溫度[^sysfs][^diskstats]。

---

## 四、函式庫層

### 1. libatasmart（C，僅 ATA）

libatasmart 是 Lennart Poettering 撰寫的精簡 ATA S.M.A.R.T. 讀取與解析函式庫，公開標頭為 **`<atasmart.h>`**，編譯時加 `-latasmart`[^libatasmart]。核心函式如下[^libatasmart]：

| 函式 | 說明 |
|---|---|
| `sk_disk_open(name, &d)` / `sk_disk_free(d)` | 開啟／關閉磁碟，回傳 0 成功、-1 失敗 |
| `sk_disk_identify_parse(d, &ipd)` | 解析 IDENTIFY，取得 model/firmware/serial |
| `sk_disk_smart_is_available(d, &b)` | 檢查是否支援 S.M.A.R.T. |
| `sk_disk_smart_read_data(d)` | 讀取原始 512 位元組 S.M.A.R.T. 資料 |
| `sk_disk_smart_parse(d, &spd)` | 解析為結構化資料 |
| `sk_disk_smart_parse_attributes(d, cb, ud)` | 以回呼逐一走訪屬性 |
| `sk_disk_smart_status(d, &good)` | 取得整體健康評估（單一呼叫即可完成最基本檢查） |
| `sk_disk_smart_get_temperature(d, &mkelvin)` | 溫度（毫開爾文） |
| `sk_disk_smart_get_power_on(d, &msec)` | 通電時間（毫秒） |
| `sk_disk_smart_get_power_cycle(d, &count)` | 電源循環次數 |
| `sk_disk_smart_get_bad(d, &sectors)` | 壞軌數（重新分配 + 待處理） |
| `sk_disk_smart_self_test(d, test)` | 啟動／中止自我測試 |

`SkDiskType` 列舉可指定存取方式：`SK_DISK_TYPE_ATA_PASSTHROUGH_12/16`、`SK_DISK_TYPE_LINUX_IDE`、`SK_DISK_TYPE_SUNPLUS`、`SK_DISK_TYPE_JMICRON`、`SK_DISK_TYPE_BLOB`[^libatasmart]。整體健康由 `SkSmartOverall` 列舉表達（`GOOD`、`BAD_ATTRIBUTE`、`BAD_SECTORS`、`BAD_STATUS`、`FAILING`）[^libatasmart]。典型流程為：`sk_disk_open` → `sk_disk_smart_is_available` → `sk_disk_check_sleep_mode` → `sk_disk_smart_read_data` → `sk_disk_smart_parse` → 取用便利函式 → `sk_disk_smart_parse_attributes` → `sk_disk_free`[^libatasmart]。缺點是僅支援 ATA、且近年維護較少[^archwiki]。

### 2. libblockdev SMART 插件（C 含 GObject Introspection）

libblockdev 是 storaged-project 的區塊裝置操作函式庫，採插件架構，以 `bd_init()`／`bd_reinit()` 載入插件[^libblockdev]。SMART 插件有兩種後端 `.so`：預設的 `libbd_smart.so.3`（`libatasmart` 後端，僅 ATA）與 `libbd_smartmontools.so.3`（`smartmontools` 後端，支援 ATA + SCSI）[^libblockdev]。

主要函式[^libblockdev]：

```c
BDSmartATA *bd_smart_ata_get_info(const gchar *device, const BDExtraArg **extra, GError **error);
BDSmartATA *bd_smart_ata_get_info_from_data(const guint8 *data, gsize data_len, GError **error);
BDSmartSCSI *bd_smart_scsi_get_info(const gchar *device, const BDExtraArg **extra, GError **error);
gboolean     bd_smart_set_enabled(const gchar *device, gboolean enabled, const BDExtraArg **extra, GError **error);
gboolean     bd_smart_device_self_test(const gchar *device, BDSmartSelfTestOp op, const BDExtraArg **extra, GError **error);
```

`BDSmartATA` 結構含 `smart_supported`、`smart_enabled`、`overall_status_passed`、`offline_data_collection_status`、`self_test_status`、`self_test_percent_remaining`、`attributes`（零終止的 `BDSmartATAAttribute` 陣列）、`power_on_time`、`power_cycle_count`、`temperature`（Kelvin）[^libblockdev]。每個屬性 `BDSmartATAAttribute` 含 `id`、`name`、`well_known_name`、`value`、`worst`、`threshold`、`failed_past`、`failing_now`、`value_raw`、`flags`、`pretty_value`、`pretty_value_unit`、`pretty_value_string`[^libblockdev]。

因為 libblockdev 提供 **GObject Introspection**（`BlockDev-3.0.typelib`），Python、JavaScript、Lua 等語言可直接透過標準 `gi.repository` 機制呼叫[^libblockdev]：

```python
import gi
gi.require_version('BlockDev', '3.0')
from gi.repository import BlockDev, GLib

ps = BlockDev.PluginSpec(name=BlockDev.Plugin.SMART)
if not BlockDev.is_initialized():
    BlockDev.init([ps], None)
data = BlockDev.smart_ata_get_info("/dev/sda", None)
print(data.overall_status_passed, data.temperature)
for attr in data.attributes:
    print(attr.id, attr.name, attr.value, attr.value_raw)
```

**注意**：libblockdev 是 udisks2 的底層函式庫，直接使用它等同繞過 udisksd；應用程式通常改走 D-Bus（見第五節）[^libblockdev]。

### 3. libnvme（C 與 Python 綁定，僅 NVMe）

libnvme 的單一進入標頭為 **`<libnvme.h>`**，是 `nvme-cli` 所建立的底層函式庫[^libnvme]。核心函式為 static inline 的 `nvme_get_log_smart()`[^libnvme]：

```c
int nvme_get_log_smart(int fd, __u32 nsid, bool rae, struct nvme_smart_log *smart_log);
```

其中 `nsid` 用 `NVME_NSID_ALL`（`0xFFFFFFFF`）取得控制器層記錄[^libnvme]。開啟裝置可用 `nvme_open("nvme0")`，或經拓樸掃描 `nvme_scan()` / `nvme_scan_topology()` 後以 `nvme_for_each_host` → `nvme_for_each_subsystem` → `nvme_subsystem_for_each_ctrl` → `nvme_ctrl_get_fd()` 走訪[^libnvme]。`struct nvme_smart_log` 的欄位（512 位元組）與第二節 NVMe ioctl 相同；`critical_warning` 對應 `enum nvme_smart_crit`[^libnvme]。編譯：`gcc smart.c $(pkg-config --cflags --libs libnvme)`[^libnvme]。

libnvme 另提供 **Python 綁定**（`pip install libnvme`，SWIG 產生），不需 `smartctl` 即可直接讀取 NVMe S.M.A.R.T. 記錄頁，但僅限 NVMe[^pysmart]。

---

## 五、D-Bus 中介層：udisks2

對希望以高階、語言中立方式存取程式而言，**udisks2** 是最完整的選項。它是以 system bus 上的 `org.freedesktop.UDisks2` 常駐服務，物件路徑為 `/org/freedesktop/UDisks2/drives/<drive_id>`[^udisksata]。

### 1. ATA：`org.freedesktop.UDisks2.Drive.Ata`

**方法**[^udisksata]：

| 方法 | 簽章 |
|---|---|
| `SmartUpdate` | `IN a{sv} options`（重新向磁碟讀取並更新屬性） |
| `SmartGetAttributes` | `IN a{sv} options` → `OUT a(ysqiiixia{sv})`（每個屬性：id、name、flags、value、worst、threshold、pretty、pretty_unit、expansion） |
| `SmartSelftestStart` | `IN s type`（`short`/`extended`/`conveyance`/`offline`）、`IN a{sv} options` |
| `SmartSelftestAbort` | `IN a{sv} options` |
| `SmartSetEnabled` | `IN b value`、`IN a{sv} options` |

**屬性（唯讀）**[^udisksata]：`SmartSupported`、`SmartEnabled`、`SmartUpdated`、`SmartFailing`、`SmartPowerOnSeconds`、`SmartTemperature`、`SmartNumAttributesFailing`、`SmartNumAttributesFailedInThePast`、`SmartNumBadSectors`、`SmartSelftestStatus`、`SmartSelftestPercentRemaining` 等。

### 2. NVMe：`org.freedesktop.UDisks2.NVMe.Controller`

NVMe 走獨立介面，關鍵方法為 `SmartLogGetHealthLog(IN a{sv} options, OUT a{sv} health_log)`，回傳包含溫度、可用備用區、耗損百分比、critical warning 等的字典[^udisksnvme]。Cockpit 即以此外觀取得 NVMe 健康資訊[^cockpit]。

### 3. 查詢方式

可直接以 `busctl`／`gdbus` 呼叫，或以各語言的 D-Bus 函式庫（Python 的 `dasbus`、`pydbus`）程式化查詢[^udisksata][^pysmart]：

```bash
busctl get-property org.freedesktop.UDisks2 \
  /org/freedesktop/UDisks2/drives/sda \
  org.freedesktop.UDisks2.Drive.Ata SmartTemperature
```

**重要限制**：D-Bus 上的 S.M.A.R.T. 資料為**快取**，代表最後一次 `SmartUpdate()` 的結果，非即時；且 udisksd 的週期輪詢可能讓待機逾時較長的磁碟無法進入待機[^udiskscache]。

---

## 六、以 `smartctl --json` 作為程式化介面

實務上，許多程式選擇**不**直接使用 ioctl 或函式庫，而是以子行程執行 `smartctl` 並解析其 **JSON 輸出**（自 smartmontools 7.0 起支援，`-j` / `--json`）[^jsonoutput]。原因：

- 一份程式即可同時支援 ATA、SCSI/SAS、NVMe、USB 橋接與 RAID 控制器，不必自行處理各種命令差異[^jsonoutput]。
- JSON schema 有版本號（`json_format_version`），便於穩定解析[^jsonoutput]。

JSON 主要區段（依協定而異）包含：裝置資訊（`model_name`、`serial_number`、`firmware_version`、`user_capacity`、`rotation_rate`）、健康（`smart_status.passed`）、屬性（ATA 為 `ata_smart_attributes.table[]`；NVMe 為 `nvme_smart_health_information_log`）、便利全域值（`power_on_time.hours`、`temperature.current`、`power_cycle_count`）、錯誤與自我測試記錄，以及 `smartctl.exit_status` 位元遮罩[^jsonoutput]。

### JSON schema 細節

`json_format_version` 是**兩元素整數陣列** `[major, minor]`（目前為 `[1, 0]`），位於每個輸出的最上層；解析前應先檢查此版本號以決定預期的結構[^jsonoutput]。頂層鍵（僅依查詢旗標與裝置型別出現）包含 `json_format_version`、`smartctl`（含 `version`、`argv`、`exit_status`、`messages` 等中繼資訊）、`device`（`name`、`info_name`、`type`、`protocol`）、`local_time`、ATA 專屬的 `ata_smart_data`／`ata_smart_attributes`／`ata_smart_error_log`／`ata_device_statistics`、共用的 `temperature`／`power_cycle_count`／`power_on_time`／`endurance_used` 等[^jsonoutput]。**注意**：smartmontools 並未發布正式的 JSON Schema 檔案，結構完全由 C++ 程式在執行期動態建構；程式應以標準 JSON 解析器讀取，並依 `json_format_version` 與裝置協定條件式取用鍵值[^jsonoutput]。輸出格式除標準 JSON（預設）外，另有 YAML（`--json=y`）與 gron／grep 風格（`--json=g`）[^jsonoutput]。

採此做法的專案包括：Python 的 `pySMART`、Prometheus 的 `smartctl_exporter`（Go，`--json --all`）、Scrutiny（`--xall --json`）、Netdata（`--json --all`）、以及 OpenEBS/Mayastor 等以 Rust 實作者[^pysmart][^smexport][^scrutiny][^netdata]。

```python
import json, subprocess
out = subprocess.run(["smartctl", "--all", "--json", "/dev/sda"],
                     capture_output=True, text=True).stdout
data = json.loads(out)
print(data["json_format_version"])          # 例如 [1, 0]
print(data["smart_status"]["passed"])
```

### libsmartmon（官方 C++ 函式庫）

smartmontools 本身也提供官方 C++ 函式庫 **`libsmartmon`**（原始碼位於 `lib/`，標頭於 `include/smartmon/`，例如 `include/smartmon/json.h`），`smartctl` 與 `smartd` 皆連結此函式庫[^libsmartmon]。它提供 `smartmon::json` 類別，可在程式內建構 JSON 節點樹並以回呼輸出，適合直接嵌入 C++ 專案而無需呼叫外部行程。安裝時須以 `--with-devel` 啟用開發檔案的安裝[^libsmartmon]。

---

## 七、各語言綁定整理

| 語言 | 套件／專案 | 存取方式 | 涵蓋範圍 |
|---|---|---|---|
| C | libatasmart（`-latasmart`） | ATA passthrough ioctl 直呼叫 | ATA[^libatasmart] |
| C | libnvme（`-lnvme`） | NVMe ioctl | NVMe[^libnvme] |
| C | libblockdev | 插件（libatasmart 或 smartctl） | ATA、SCSI[^libblockdev] |
| C++ | libsmartmon（官方，`--with-devel`） | 內建 JSON 樹與裝置存取 | ATA、SCSI、NVMe[^libsmartmon] |
| Python | libblockdev（GI） | `gi.repository.BlockDev` | ATA、SCSI[^libblockdev] |
| Python | libnvme（`pip install libnvme`） | NVMe ioctl（SWIG） | NVMe[^pysmart] |
| Python | pySMART（`pip install pySMART`） | 子行程呼叫 `smartctl` | ATA、SAS、NVMe[^pysmart] |
| Python | dasbus／pydbus | 查詢 udisks2 D-Bus | ATA、SCSI、NVMe[^pysmart] |
| Go | prometheus-community/smartctl_exporter | 子行程呼叫 `smartctl --json` | ATA、SAS、NVMe[^smexport] |
| Rust | 無官方 crate；實務上子行程呼叫 `smartctl --json`或 SPDK NVMe passthru | 子行程或 NVMe admin passthru | ATA、SAS、NVMe[^pysmart] |

**觀察**：除 C 函式庫與 NVMe 外，Go/Rust 生態鮮有專用的原生 S.M.A.R.T. 函式庫，主流做法是包裝 `smartctl` 的 JSON[^pysmart]。

---

## 八、綜合比較

| 介面 | 層級 | 涵蓋範圍 | 即時性 | 權限 | 適用情境 |
|---|---|---|---|---|---|
| SG_IO + ATA_16 | ioctl | ATA、SATA（含 HBA 後） | 即時 | root / `CAP_SYS_RAWIO` | 自製低階工具[^hdio] |
| HDIO_DRIVE_CMD / TASK / TASKFILE | ioctl | 傳統 ATA/PATA | 即時 | `CAP_SYS_RAWIO`（TASKFILE 需 `CAP_SYS_ADMIN`） | 舊式 IDE 裝置[^hdio] |
| NVME_IOCTL_ADMIN_CMD | ioctl | NVMe | 即時 | root / `CAP_SYS_RAWIO` | 自製 NVMe 工具[^nvmeioctl] |
| sysfs / procfs | 檔案系統 | 僅身分、I/O 統計、（NVMe）溫度 | 即時 | 一般讀取 | **無法**取得完整 S.M.A.R.T.[^sysfs] |
| libatasmart | C 函式庫 | ATA | 即時 | root | 嵌入式／自製 C 工具[^libatasmart] |
| libnvme | C/Python 函式庫 | NVMe | 即時 | root | NVMe 專用程式[^libnvme] |
| libblockdev | C/GI 函式庫 | ATA、SCSI | 即時 | root | 需跨語言且願繞過 udisksd[^libblockdev] |
| libsmartmon | C++ 函式庫 | ATA、SCSI、NVMe | 即時 | root | 直接嵌入 C++ 專案[^libsmartmon] |
| udisks2 D-Bus | 中介服務 | ATA、NVMe | **快取** | polkit 授權 | 高階、語言中立應用[^udisksata] |
| `smartctl --json` | 子行程 | ATA、SCSI、NVMe、USB、RAID | 即時 | root | 最務實的一致做法[^jsonoutput] |

```mermaid
flowchart LR
    A[低階 / 即時] --> B[SG_IO ATA_16]
    A --> C[NVME_IOCTL_ADMIN_CMD]
    A --> D[HDIO_DRIVE_*]
    E[函式庫] --> F[libatasmart / libnvme / libblockdev]
    G[高階 / 便利] --> H[udisks2 D-Bus 快取]
    G --> I[smartctl JSON 子行程]
```

---

## 九、建議

1. **自行實作底層命令**：ATA/SATA 用 `SG_IO` + ATA PASS-THROUGH (16)；NVMe 用 `NVME_IOCTL_ADMIN_CMD` 送 Get Log Page（LID 0x02）。這是即時、最直接的程式化介面，但需處理權限與各協定差異[^hdio][^nvmeioctl]。
2. **想避免處理命令細節**：
   - ATA：用 **libatasmart**（`sk_disk_smart_status` 一行即可取得健康）[^libatasmart]。
   - NVMe：用 **libnvme**（C 或 Python 綁定），`nvme_get_log_smart()` 直接取得結構化記錄頁[^libnvme]。
   - 跨 ATA/SCSI 且需要 GObject/多語言：用 **libblockdev** 的 SMART 插件[^libblockdev]。
3. **高階、語言中立**：查詢 **udisks2 的 D-Bus API**（ATA 用 `Drive.Ata`、NVMe 用 `NVMe.Controller`），但須注意資料為快取、非即時[^udisksata][^udisksnvme]。
4. **最務實的一致做法**：以子行程執行 **`smartctl --json`** 並解析 JSON，可一次涵蓋 ATA、SCSI、NVMe、USB 橋接與 RAID，且 schema 有版本號[^jsonoutput]。
5. **不要期待 sysfs/procfs**：核心未將 S.M.A.R.T. 資料暴露成檔案，`/proc/diskstats` 與 `/sys/block/*/stat` 只有效能計數器；NVMe 的溫度是唯一經 hwmon 間接暴露的健康資訊[^sysfs][^diskstats]。
6. **權限規劃**：程式化存取幾乎都需要 root 或 `CAP_SYS_RAWIO`（部分需 `CAP_SYS_ADMIN`）；容器化時須對應開放 capability 與裝置節點[^hdio][^scrutiny]。

---

## 註腳

[^smartwiki]: S.M.A.R.T. — Wikipedia. (n.d.). Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/S.M.A.R.T.
[^hdio]: Linux Kernel Documentation. (n.d.). HDIO_DRIVE_CMD, HDIO_DRIVE_TASK, HDIO_DRIVE_TASKFILE — Linux kernel userspace API. Retrieved 2026-12-11, from https://www.kernel.org/doc/html/latest/userspace-api/ioctl/hdio.html
[^ioctlnum]: Linux Kernel Documentation. (n.d.). ioctl number registry. Retrieved 2026-12-11, from https://www.kernel.org/doc/html/latest/userspace-api/ioctl/ioctl-number.html
[^hdreg]: Linux Kernel. (n.d.). include/uapi/linux/hdreg.h. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/include/uapi/linux/hdreg.h
[^atakernel]: Linux Kernel. (n.d.). include/linux/ata.h. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/include/linux/ata.h
[^sgh]: Linux Kernel. (n.d.). include/scsi/sg.h. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/v6.7/include/scsi/sg.h
[^libatapassthru]: Linux Kernel. (n.d.). drivers/ata/libata-scsi.c. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/drivers/ata/libata-scsi.c
[^nvmeioctl]: Linux Kernel. (n.d.). include/uapi/linux/nvme_ioctl.h. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/include/uapi/linux/nvme_ioctl.h
[^nvmeh]: Linux Kernel. (n.d.). include/linux/nvme.h. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/include/linux/nvme.h
[^sysfs]: Linux Kernel. (n.d.). drivers/nvme/host/sysfs.c, drivers/scsi/scsi_sysfs.c, drivers/nvme/host/hwmon.c. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/drivers/nvme/host/sysfs.c
[^diskstats]: Linux Kernel. (n.d.). procfs-diskstats — Linux kernel ABI documentation. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/Documentation/ABI/testing/procfs-diskstats
[^iostats]: Linux Kernel. (n.d.). iostats.rst — Linux kernel admin guide. Retrieved 2026-12-11, from https://raw.githubusercontent.com/torvalds/linux/master/Documentation/admin-guide/iostats.rst
[^libatasmart]: Poettering, L. (n.d.). Being smart — libatasmart. Retrieved 2026-12-11, from https://0pointer.de/blog/projects/being-smart.html
[^libblockdev]: storaged-project. (n.d.). libblockdev SMART plugin API (src/lib/plugin_apis/smart.api). GitHub. Retrieved 2026-12-11, from https://github.com/storaged-project/libblockdev
[^libnvme]: linux-nvme. (n.d.). libnvme — NVMe library. GitHub. Retrieved 2026-12-11, from https://github.com/linux-nvme/libnvme
[^udisksata]: storaged-project. (n.d.). gdbus-org.freedesktop.UDisks2.Drive.Ata — UDisks2 API reference. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/gdbus-org.freedesktop.UDisks2.Drive.Ata.html
[^udisksnvme]: storaged-project. (n.d.). gdbus-org.freedesktop.UDisks2.NVMe.Controller — UDisks2 API reference. Retrieved 2026-12-11, from https://storaged.org/doc/udisks2-api/latest/
[^udiskscache]: ArchWiki. (n.d.). S.M.A.R.T. — ArchWiki. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/S.M.A.R.T.
[^jsonoutput]: smartmontools. (n.d.). JSON output. Retrieved 2026-12-11, from https://www.smartmontools.org/wiki/JsonOutput
[^libsmartmon]: smartmontools. (n.d.). libsmartmon — official C++ library (src/smartctl.cpp, include/smartmon/json.h, lib/Makefile.am). GitHub. Retrieved 2026-12-11, from https://github.com/smartmontools/smartmontools
[^pysmart]: truenas. (n.d.). py-SMART — Python SMART library. GitHub. Retrieved 2026-12-11, from https://github.com/truenas/py-SMART
[^smexport]: prometheus-community. (n.d.). smartctl_exporter. GitHub. Retrieved 2026-12-11, from https://github.com/prometheus-community/smartctl_exporter
[^scrutiny]: AnalogJ. (n.d.). Scrutiny. GitHub. Retrieved 2026-12-11, from https://github.com/AnalogJ/scrutiny
[^netdata]: Netdata. (n.d.). Netdata — smartctl collector. GitHub. Retrieved 2026-12-11, from https://github.com/netdata/netdata
[^cockpit]: Cockpit Project. (n.d.). storage module. GitHub. Retrieved 2026-12-11, from https://github.com/cockpit-project/cockpit
[^archwiki]: ArchWiki. (n.d.). S.M.A.R.T. — ArchWiki. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/S.M.A.R.T.
