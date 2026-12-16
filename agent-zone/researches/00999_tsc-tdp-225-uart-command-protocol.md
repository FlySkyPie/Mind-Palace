# TSC TDP-225 序列埠（UART/RS-232）指令協定調查

## 摘要

TSC TDP-225 的「UART 指令」並不是一組專屬的低階位元組協定，而是 TSC 自家的 **TSPL／TSPL2 標籤描述語言**，以純 ASCII 文字行（每行以 `\r\n` 結尾）透過 RS-232 傳送給印表機[^tspl-proto][^printzen]。換言之，只要能在 UART 上送出正確的文字命令串，就能完整控制這台機器；官方並沒有公開一份獨立的「UART command code」清單，實務上的權威來源是 TSPL/TSPL2 Programming Manual 與社群逆向實作。

本報告整理：(1) 機型與硬體事實；(2) 序列埠參數與接線；(3) 指令集與位元組層級細節；(4) 狀態查詢位元組；(5) 可用的逆向工程／開源實作專案；(6) 來源可信度評估。

---

## 1. 機型基本事實

TDP-225 屬於 **TDP-225 Series**（2 吋桌上型），同系列包含 TDP-225、TDP-225W、TDP-324、TDP-324W 四款[^tdp-family]。其中 TDP-225 為 203 dpi（8 dots/mm）機種，TDP-324 為 300 dpi。研究主題的 TDP-225 關鍵規格如下：

| 項目 | 規格 |
| --- | --- |
| 解析度 | 203 dpi（8 dots/mm） |
| 列印方式 | **僅直熱式（direct thermal only）**，無碳帶軸 |
| 最大列印寬度 | 54 mm（2.13"） |
| 列印速度 | 標稱最高 6 ips（152 mm/s）；部分區域／舊版資料列 5 ips |
| 標準介面 | **RS-232**、USB 2.0 |
| 選購介面 | 乙太網路 10/100、USB host、藍牙模組 |
| 媒體寬度 | 15–60 mm |
| 程式語言 | TSPL／TSPL2（部分資料標示 TSPL-EZD，含 EPL/ZPL 模擬） |

上述介面與解析度陳述出自 TSC 歐洲經銷頁面的規格表[^tdp-eol]與 TSC 系列頁面[^tdp-family]。

**重要含意**：因為 TDP-225 是純直熱機種，TSPL 的 `SET RIBBON OFF` 對它而言是「無作用但可送出」的指令；反過來說，若程式碼假設需要碳帶偵測，就會在這台機器上出現不必要的錯誤處理分支[^tspl-core-proto]。

**生命週期**：TDP-225 系列已於 2025-03-31 停產，服務支援至 2030-06-30，後繼機種為 DH220 系列[^tdp-family]。這解釋了為何官方網站上許多手冊連結已失效或改為前端渲染。

---

## 2. 序列埠（RS-232）參數

### 2.1 通訊參數

| 參數 | 常見設定 |
| --- | --- |
| 鮑率 | 9600（出廠常見預設），可選 1200–115200 |
| 資料位元 | 8 |
| 同位檢查 | None |
| 停止位元 | 1 |
| 流量控制 | XON/XOFF（軟體）或 RTS/CTS（硬體） |

必須明確標註：**這些數值並未從 TDP-225 官方手冊的原文逐字驗證成功**。研究過程中，TSC 官方檔案伺服器（`fs.tscprinters.com`）上的 TDP-225 使用手冊 PDF 與服務手冊 PDF 皆無法被文字擷取工具解析（回報非 UTF-8 內容），多個第三方鏡像站（manualslib 等）回傳 403[^tdp-manual][^manualslib]。因此「9600 8-N-1、XON/XOFF」屬於跨 TSC 機種的通用慣例，而非本機種的已驗證事實。實務上應以印表機自測頁（self-test／configuration dump）列印出的實際值為準。

### 2.2 是否有 DIP 開關可設定鮑率

有兩個互相矛盾的說法出現在次級來源中：一說 TDP-225 主機板有 SW1 DIP 開關可設定序列參數，另一說 TDP-225 完全沒有序列用 DIP 開關、只能透過 TSC Diagnostic Utility／TSC Console 設定。**兩者都未能以官方手冊原文佐證**。可確認的是：標準 TSPL/TSPL2 指令集中**沒有** `SET SERIAL`、`SET BAUD`、`SERIAL COMM` 這類指令；`SET` 指令的官方子命令清單只涵蓋 PEEL、TEAR、CUTTER、PARTIAL_CUTTER、HEAD、RIBBON、COUNTER、BACK、KEY1、KEY2、REWIND、PRINTKEY、STRIPER 等[^rfid-set][^tspl-core-proto]。因此序列參數**不是**用標籤指令設定的，這一點相對可信。

> 結論：若要用 UART 控制 TDP-225，先假設「序列參數需在機器端設定好」，程式端不要去改它。

### 2.3 接線（DB9）

TDP-225 使用 DB9 序列接頭。標準 DTE 腳位如下（腳位定義屬 RS-232 通用規範，**未從 TDP-225 手冊逐字驗證**）：

| Pin | 訊號 | 方向（DTE） |
| --- | --- | --- |
| 1 | DCD | 輸入 |
| 2 | TXD | 輸出 |
| 3 | RXD | 輸入 |
| 4 | DTR | 輸出 |
| 5 | GND | — |
| 6 | DSR | 輸入 |
| 7 | RTS | 輸出 |
| 8 | CTS | 輸入 |
| 9 | RI | 輸入 |

若以 PC（同為 DTE）連接，需 **null modem**（交叉 2↔3，必要時 7↔8）；若以 MCU／SBC 的 TTL UART 連接，需 **MAX3232 之類的電位轉換器**，不可直接接 GPIO。研究過程中不同來源對此腳位表有分歧（有來源把 pin 2 寫成 RX），這也是必須以實機量測確認的項目之一。

---

## 3. TSPL 指令集與位元組格式

### 3.1 框架（framing）

- 每條指令是一行 ASCII 文字，**以 `\r\n`（CRLF）結尾**，這是 TSPL 手冊規定的預設值[^tspl-core-proto][^printzen]。
- 少數第三方/貼牌韌體在 `PRINT` 行接受甚至要求反向的 `\n\r`；`tspl-core` 因此提供 `printLineEnding: '\n\r'` 選項[^tspl-core-proto]。
- 參數以逗號分隔，字串以雙引號包住，單位可用 `mm` 或英吋（裸數字視為英吋）[^rfid].

### 3.2 一個完整標籤工作的順序

```mermaid
flowchart TD
    A["SIZE w mm,h mm"] --> B["GAP pitch mm,offset mm<br/>或 BLINE 用於黑標紙"]
    B --> C["DIRECTION 0,0"]
    C --> D["REFERENCE x,y"]
    D --> E["CLS 清除緩衝"]
    E --> F["繪製指令<br/>TEXT / BARCODE / QRCODE / BOX / BAR / BITMAP"]
    F --> G["PRINT 1,copies"]
```

`CLS` 必須在繪製指令之前，`PRINT` 必須在最後[^tspl-core-proto]。`tspl-core` 的高階編碼器實際輸出的順序為：`REFERENCE` → `OFFSET` → `SIZE` → `GAP`/`BLINE` → `DIRECTION` → `CLS` → `BITMAP` → `PRINT`[^tspl-core-proto]。

### 3.3 核心指令語法

| 指令 | 語法 | 說明 |
| --- | --- | --- |
| SIZE | `SIZE w mm,h mm` | 標籤寬高 |
| GAP | `GAP gap mm,offset mm` | 刀模間隙；`GAP 0,0` 視為連續紙 |
| BLINE | `BLINE pitch mm,offset mm` | 黑標紙定位 |
| DIRECTION | `DIRECTION n[,m]` | 0 正向／1 反向，m=1 鏡像 |
| REFERENCE | `REFERENCE x,y` | 原點位移（單位 dot） |
| OFFSET | `OFFSET n mm` | 列印後饋紙偏移 |
| SHIFT | `SHIFT n` | 垂直位移 |
| DENSITY | `DENSITY n` | 濃度 0–15 |
| SPEED | `SPEED n` | 速度（ips） |
| CLS | `CLS` | 清除影像緩衝 |
| TEXT | `TEXT x,y,"font",rot,xm,ym,"data"` | 內建字型 "0"–"5"，rot 0/90/180/270，xm/ym 1–10 |
| BARCODE | `BARCODE x,y,"type",h,readable,rot,narrow,wide,"data"` | type 如 "128"、"39"、"EAN13"、"UPCA" |
| QRCODE | `QRCODE x,y,ecc,cell,mode,rot,"data"` | |
| BITMAP | `BITMAP x,y,width_bytes,height,mode,<binary>` | 見 3.4 |
| PRINT | `PRINT sets[,copies]` | |

語法整理自 rfid.me 的 TSPL 指令參考[^rfid]與 `tspl-core` 的協定文件[^tspl-core-proto]。`SET` 家族（PEEL/TEAR/CUTTER/PARTIAL_CUTTER/HEAD/RIBBON/COUNTER/BACK/KEY1/KEY2/REWIND/PRINTKEY/STRIPER）亦同[^rfid-set]。

輔助指令另有：`FEED`、`BACKFEED`、`FORMFEED`、`HOME`、`CUT`、`PARTIAL_CUTTER`、`KILL`、`NULL`、`EOJ`、`SELFTEST`、`INITIALPRINTER`、`LIMITFEED`、`SET RESPONSE`、`ECHO`、`OUT`[^tspl-core-proto]。

### 3.4 BITMAP：最容易踩坑的地方

```
BITMAP x,y,width_bytes,height,mode,<binary data>
```

- `width_bytes` ＝ **位元組數**（`ceil(點數/8)`），不是點數。TDP-225 的列印頭為 **416 pins**，換算每列 **52 bytes**[^pdbprint-db]。
- `height` ＝ 列數（dot）。
- `mode`：0 = 覆寫，1 = OR，2 = XOR；≥3 屬廠商延伸，不在規範內[^tspl-core-proto]。
- 每個位元組 **MSB first**。
- **位元極性反直覺**：TSPL 規範中 **bit `0` 代表列印（黑）**、bit `1` 代表不列印（白），與大多數記憶體點陣慣例相反[^tspl-core-proto]。`tspl-core` 因此在編碼時對每個位元組取 one's complement；`pdb-print` 則直接把整列初始化為 `0xFF`，再把黑點以 `&^= 0x80 >> (x%8)` 清為 0[^pdbprint-tspl]。兩者實作等價。
- 最後一個位元組中超出實際寬度的填充位元要留白（1）。

寫入範例（`pdb-print` 的實際輸出邏輯）：

```
SIZE 51 mm,25 mm\r\n
GAP 3 mm,0 mm\r\n
DIRECTION 0,0\r\n
REFERENCE 0,0\r\n
CLS\r\n
BITMAP 0,0,52,200,0,<52*200 bytes>\r\n
PRINT 1,1\r\n
```

---

## 4. 狀態查詢（ESC-prefixed 指令）

狀態查詢不是 TSPL 文字行，而是以 **ESC（0x1B）+ `!`** 開頭的控制序列。文獻中寫成 `~!` 是記號法，實際位元組是 `1B 21`[^tspl2driver-status]。

| 位元組序列 | 名稱 | 回應 |
| --- | --- | --- |
| `1B 21 3F` | 短狀態查詢 | 1 個位元組 |
| `1B 21 53` | 長狀態查詢 | 8 位元組：`STX` + 4 bytes + `ETX` + CRLF |
| `1B 21 50` | 暫停 | 無 |
| `1B 21 4F` | 取消暫停 | 無 |
| `1B 21 52` | 重置（會刪除已下載檔案；dump mode 下不可用） | 無 |
| `1B 21 46` | 饋一張標籤（等同按 FEED） | 無 |
| `1B 21 2E` | 取消所有列印工作 | 無 |

`tspl2-driver` 的實作在此序列之後還會附上 `\n`（即 `1B 21 3F 0A`）[^tspl2driver-status]，但 `tspl-core` 的文件並未要求行結尾，並指出部分韌體會自行附加 `\r\n`，呼叫端可先剝除[^tspl-core-status]。**送 `ESC ! ?` 後若沒收到位元組，可先嘗試補上 `\r\n`。**

### 4.1 短狀態位元組定義

| 值 | 意義 |
| --- | --- |
| 0x00 | 就緒 |
| 0x01 | 上蓋／列印頭開啟 |
| 0x02 | 卡紙 |
| 0x04 | 缺紙 |
| 0x08 | 缺碳帶 |
| 0x10 | 暫停 |
| 0x20 | 列印中 |
| 0x80 | 其他錯誤 |

組合值（例如 0x0C = 缺碳帶且缺紙）亦有效[^tspl2driver-status]。位元對應：bit0 上蓋、bit1 卡紙、bit2 缺紙、bit3 缺碳帶、bit4 暫停、bit5 列印中[^tspl-core-status]。

由於 TDP-225 是直熱機種，bit3（缺碳帶）在正常狀態下不應被觸發；若出現，優先懷疑韌體把該位元挪作他用。

### 4.2 長狀態（`1B 21 53`）

回應為 `STX` + 4 個狀態位元組 + `ETX` + `CRLF`：

- Byte 1（訊息）：`@` 正常、`` ` `` 暫停、`B` 回退中、`C` 裁切中、`E` 錯誤、`F` 送紙中、`K` 等待按鍵、`L` 等待取紙、`P` 批次列印中、`W` 成像中
- Byte 2（警告）：`@` 正常、`H` 接收緩衝滿
- Byte 3（錯誤）：`A` 列印頭過熱、`B` 步進馬達過熱、`D` 列印頭錯誤、`H` 切刀卡住、`P` 記憶體不足
- Byte 4（錯誤）：`A` 缺紙、`B` 卡紙、`D` 缺碳帶、`H` 碳帶卡住、`` ` `` 上蓋開啟

（以上為 `tspl2-driver` 依 TSPL 手冊整理的 Javadoc[^tspl2driver-status]。）

研究中另有來源提及 `~!@`、`~!I`、`~!T`、`~!A` 等更完整的系統指令（例如查詢韌體版本、介面資訊），但**未能取得任何一手或可靠二手佐證**，多個子代理僅以「依 TSC 指令集架構推測」回答。本報告不採信這些推測；若需要，唯一可靠途徑是取得 TSPL/TSPL2 Programming Manual 的「System Command」章節原文。

---

## 5. 逆向工程與開源實作專案

GitHub 上**沒有任何專案在其名稱或說明中明確標示 TDP-225**。但由於 TDP 系列使用標準 TSPL2，下列專案可直接套用。星數以調查時所見為準。

| 專案 | 星數 | 語言 | 涵蓋範圍 | 備註 |
| --- | --- | --- | --- | --- |
| [fintrace/tspl2-driver](https://github.com/fintrace/tspl2-driver) | 95 | Java | SIZE/GAP/DIRECTION/CLS/TEXT/BARCODE/QRCODE/DMATRIX/BITMAP/PRINT + 全部 ESC! 狀態指令 | 傳輸支援 USB、TCP:9100；藍牙為 TODO。星數最高、指令註解直接抄錄自官方手冊，是最佳的「手冊替代品」[^tspl2driver] |
| [RunTheWall/tspl-cups-driver](https://github.com/RunTheWall/tspl-cups-driver) | 22 | C/Shell | CUPS raster→TSPL | 維護活躍、有簽章 apt/dnf repo |
| [thorrak/rpi-tspl-cups-driver](https://github.com/thorrak/rpi-tspl-cups-driver) | 21 | C | CUPS raster→TSPL | Issue #2 有 **TDP-225 實機成功案例**，是最直接的「TDP-225 有被驗證」證據[^thorrak] |
| [mrgloba/gotspl](https://github.com/mrgloba/gotspl) | 16 | Go | 基礎繪製指令 | 仿 tspl2-driver 設計 |
| [aectaan/tspl2](https://github.com/aectaan/tspl2) | 10 | Rust | SIZE/GAP/CLS/TEXT/BARCODE/QRCODE/PRINT | 直接寫 `/dev/usb/lp0` |
| [cbiffle/raster-tspl-rs](https://github.com/cbiffle/raster-tspl-rs) | 7 | Rust | CUPS filter | 自稱從廠商驅動逆向而來 |
| [thermal-label/tspl-core](https://github.com/thermal-label/tspl-core) | 0 | TypeScript | 約 38 個指令建構器 + 狀態解析 | **文件品質最高**：protocol 文件明確列出位元極性、行結尾差異、韌體差異，是本報告位元組層級事實的主要來源[^tspl-core] |
| [francisrath/pdb-print](https://github.com/francisrath/pdb-print) | 0 | Go | 完整 TSPL driver（bitmap 路線） | device DB 中有 TDP-225 條目（416 pins、cutter quirk），但標記為 **untested**[^pdbprint-db] |
| [Mathsto19/tsc-label-printer-emulator](https://github.com/Mathsto19/tsc-label-printer-emulator) | 0 | Python | TSC DA300 模擬器 | 可當成無實機時的測試替身 |
| [devincii-io/tspllightlib](https://github.com/devincii-io/tspllightlib) | 0 | Python | 指令覆蓋面最廣（含 SET TEAR/CUTTER/COUNTER、CIRCLE/ELLIPSE/DIAGONAL） | 極新，尚待驗證 |
| [littlecxm/tspl-manual](https://github.com/littlecxm/tspl-manual) | — | PDF | **TSPL/TSPL2 官方手冊 4 個版本（1998／2009／2014／3.0）的鏡像** | 官方站已難以直接下載，此 repo 是最實際的手冊取得管道[^manual-mirror] |
| [wxynf4/TSPL_TSPL2](https://github.com/wxynf4/TSPL_TSPL2) | 5 | PDF | 官方手冊鏡像 | 同上 |

低星數專案（`tspl-core`、`pdb-print`、`tspllightlib`）在本主題中仍有引用價值：這是相當小眾的領域，且這些專案的文件品質反而高於多數高星專案；但它們的硬體驗證狀態必須被標註。

### 5.1 兩個實作路線

```mermaid
flowchart LR
    subgraph Native["原生指令路線"]
        N1["主機產生 TEXT / BARCODE / QRCODE"] --> N2["印表機內建字型與條碼引擎"]
    end
    subgraph Raster["點陣路線"]
        R1["主機渲染成 1-bit 點陣"] --> R2["BITMAP 傳整張圖"]
    end
    Native --> P["PRINT"]
    Raster --> P
```

- **原生指令路線**（`tspl2-driver`、`gotspl`）：傳輸量小，但受限於內建字型與條碼類型。
- **點陣路線**（`pdb-print`、`tspl-core`、各家 CUPS driver）：主機端渲染，字型與版面完全自由，代價是每次都要傳 `52 × height` 位元組（一張 200 dot 高的標籤約 10.4 KB）。

對 TDP-225 而言，因為列印寬度只有 416 dots，點陣路線的資料量完全在 UART 9600 bps 可接受範圍內（約 10 秒／張）；若講求速度可提高到 115200 bps 或改用 USB。

---

## 6. 實務建議

1. **先印自測頁**。TDP-225 的開機按鍵組合可列印 configuration dump，內含實際鮑率、同位檢查、流量控制與韌體版本。在沒有這張紙之前，所有序列參數都是猜測。
2. **先驗證極性**。若 BITMAP 印出來是負片（黑底白字），就是位元極性搞反；把每個位元組取 complement 即可。
3. **先驗證行結尾**。若指令完全被忽略，改用 `\n\r`；若只有最後一行沒送達，補上結尾的 `\r\n`。
4. **狀態輪詢加超時**。`ESC ! ?` 在多數韌體上會回 1 byte，但部分韌體會多送 `\r\n`；解析時取第一個位元組即可，尾端位元組丟棄。
5. **不要依賴碳帶相關狀態**。TDP-225 是直熱機種，`SET RIBBON` 與 bit3 的行為沒有保證。

---

## 7. 來源評析

- **官方一手來源的可得性很差**。TSC 官網已改為前端渲染的 SPA，所有 `fs.tscprinters.com` 的 PDF 連結在文字擷取工具下都回報非 UTF-8 內容或 404；manualslib 等第三方站回 403。本報告因此無法做到「逐字引用 TDP-225 手冊」，這是本報告最大的限制。
- **`fintrace/tspl2-driver` 是最接近一手來源的替代品**：其 Javadoc 大量直接抄錄 TSPL 手冊原文（含逐字狀態碼表），且被多個後續專案交叉引用，可信度高。
- **`thermal-label/tspl-core` 的協定文件**明確區分「手冊規定」與「廠商韌體差異」，這種自我標註不確定性的寫法提升了其可信度；但它只有 0 星、2 個 commit，屬未經驗證的新專案。
- **次級來源（經銷商、部落格、AI 摘要）在序列參數與 DIP 開關上互相矛盾**，且無法回溯到原始文件。本報告已將這些項目標為未驗證，而非當成事實陳述。
- **應避免的來源型態**：以「依 TSC 指令集架構推測」方式產生的 `~!A` 到 `~!Z` 指令對照表。研究中出現多份這類內容，彼此不一致且無佐證，屬於典型的臆測填空，已在本報告中排除。
- **時效性**：TDP-225 已於 2025 年停產，但 TSPL2 語言本身跨機種穩定，因此 2009／2014 版手冊對本主題仍然適用；反之，任何針對「現行 TSC 產品線」的描述都可能已過時。

---

[^tspl-proto]: TSPL II wire protocol reference. (n.d.). Retrieved 2026-12-17, from https://raw.githubusercontent.com/thermal-label/tspl-core/main/docs/protocol/tspl.md

[^tspl-core]: thermal-label. (n.d.). tspl-core: TSPL II byte-stream encoder [Computer software]. Retrieved 2026-12-17, from https://github.com/thermal-label/tspl-core

[^tspl-core-proto]: thermal-label. (n.d.). TSPL II protocol. In tspl-core documentation. Retrieved 2026-12-17, from https://raw.githubusercontent.com/thermal-label/tspl-core/main/docs/protocol/tspl.md

[^tspl-core-status]: thermal-label. (n.d.). StatusByte. In tspl-core API documentation. Retrieved 2026-12-17, from https://raw.githubusercontent.com/thermal-label/tspl-core/main/docs/api/interfaces/StatusByte.md

[^printzen]: Printzen. (n.d.). TSPL/TSPL2 desktop barcode programming guide. Retrieved 2026-12-17, from https://printzen.app/guides/tspl-tspl2-desktop-barcode-programming/

[^tdp-family]: TSC Auto ID Technology. (n.d.). TDP series 2-inch performance desktop printers. Retrieved 2026-12-17, from https://usca.tscprinters.com/en/products/tdp-series-2-inch-performance-desktop-printers

[^tdp-eol]: TSC Auto ID Technology. (n.d.). TSC TDP-225 label printer desktop 203dpi. Retrieved 2026-12-17, from https://www.tsc-drucker.com/en/EoL-Series/TDP-225-Series/TDP-225/TSC-TDP-225-Label-Printer-Desktop-203dpi.html

[^tdp-manual]: TSC Auto ID Technology. (n.d.). TDP-225 user manual (31-0390003-00). Retrieved 2026-12-17, from https://fs.tscprinters.com/system/files/31-0390003-00_tdp-225_user-maunal_en_a.pdf

[^manualslib]: ManualsLib. (n.d.). TSC TDP-225 manual. Retrieved 2026-12-17, from https://www.manualslib.com/manual/731892/Tsc-Tdp-225.html

[^rfid]: RFID.me. (n.d.). TSPL command reference. Retrieved 2026-12-17, from https://rfid.me/reference/tspl/

[^rfid-set]: RFID.me. (n.d.). SET command. Retrieved 2026-12-17, from https://rfid.me/reference/tspl/set/

[^tspl2driver]: fintrace. (n.d.). tspl2-driver: Java library for TSPL2 label printers [Computer software]. Retrieved 2026-12-17, from https://github.com/fintrace/tspl2-driver

[^tspl2driver-status]: fintrace. (n.d.). TSPLStatusPollCommands.java. Retrieved 2026-12-17, from https://raw.githubusercontent.com/fintrace/tspl2-driver/master/src/main/java/org/fintrace/core/drivers/tspl/commands/status/TSPLStatusPollCommands.java

[^pdbprint-db]: francisrath. (n.d.). tspl.yaml device database. In pdb-print. Retrieved 2026-12-17, from https://raw.githubusercontent.com/francisrath/pdb-print/main/internal/devicedb/data/tspl.yaml

[^pdbprint-tspl]: francisrath. (n.d.). tspl.go. In pdb-print. Retrieved 2026-12-17, from https://raw.githubusercontent.com/francisrath/pdb-print/main/internal/driver/tspl/tspl.go

[^thorrak]: thorrak. (n.d.). rpi-tspl-cups-driver [Computer software]. Retrieved 2026-12-17, from https://github.com/thorrak/rpi-tspl-cups-driver

[^manual-mirror]: littlecxm. (n.d.). tspl-manual: TSPL/TSPL2 programming manual mirror. Retrieved 2026-12-17, from https://github.com/littlecxm/tspl-manual