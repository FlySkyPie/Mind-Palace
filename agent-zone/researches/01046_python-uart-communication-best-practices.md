# Python 處理 UART 通訊的最佳實踐

## 摘要

在 Python 中處理 UART（通用非同步收發傳輸器）通訊，最主流且成熟的基礎函式庫是 **pySerial**（GitHub 約 3,600 顆星，最新正式版為 3.5）[^pyserial-repo][^pyserial-pypi]。最佳實踐的核心原則是：**永遠設定明確的逾時（timeout）、不要假設一次 `read()` 就會拿到完整封包、替 UART 位元組流設計明確的封包框架（framing）、以及依應用情境選擇同步執行緒模型或 asyncio 模型**。同步、請求—回應式的裝置控制建議使用 pySerial 內建的 `serial.threaded.ReaderThread` 或自建背景讀取執行緒；若需同時協調多個 I/O 來源（例如網路＋序列埠＋計時器），則建議使用非同步的 `pyserial-asyncio`，或由 Home Assistant 維護、效能更佳的替代品 `pyserial-asyncio-fast`[^asyncio-fast][^ha-blog]。

---

## 1. 為何 UART 通訊需要特別設計

UART 本質上是**位元組流（byte stream）**，不像 TCP 具有連線關閉（EOF）訊號，也沒有內建的訊息邊界。因此：

- 序列埠不會回報 EOF：asyncio 的 `StreamReader.read()` 若未指定長度可能永遠不會返回，`at_eof()` 在埠開啟期間永遠是 false[^asyncio-guide]。
- `read(size)` 在設定逾時後可能回傳**少於**要求的位元組數[^pyserial-api]。
- `write()` 預設為阻塞，且傳入的資料必須是 `bytes`、`bytearray` 或 `memoryview`，不可直接傳入 `str`[^pyserial-api]。

```mermaid
flowchart LR
    A["UART 位元組流"] --> B["框架層 Framing"]
    B --> C["訊息/Messages"]
    C --> D["應用邏輯"]
    B -.->|"需要"| E["逾時與錯誤處理"]
    B -.->|"需要"| F["緩衝區管理"]
```

---

## 2. 核心逾時（Timeout）規則

pySerial 提供多種逾時設定，選錯會造成程式卡死或高 CPU 佔用[^pyserial-api][^pyserial-shortintro]：

| 參數 | 行為 | 建議 |
| :--- | :--- | :--- |
| `timeout=None` | 永遠等待直到收到要求位元組數 | 除非有保證結束條件，否則避免 |
| `timeout=0` | 非阻塞，立刻返回 | 僅適合自行輪詢且搭配讓出 CPU |
| `timeout=x`（秒） | 收到足量或逾時即返回已收資料 | **預設應採用**，例如 0.1–1 秒 |
| `write_timeout` | 限制寫入阻塞時間 | 建議設定，避免埠異常時卡死 |
| `inter_byte_timeout` | 位元組間隔逾時 | 適合不定長度、成串到達的訊息 |

官方文件明確警告：使用 `readline()` 時**務必**設定逾時，否則若一直沒有換行字元，程式可能永久阻塞[^pyserial-shortintro]。

```python
import serial

# 建議：明確逾時 + 位元組間隔逾時
with serial.Serial(
    port="/dev/ttyUSB0",
    baudrate=115200,
    timeout=1.0,
    write_timeout=1.0,
    inter_byte_timeout=0.05,
) as ser:
    ser.write(b"PING\r\n")
    ser.flush()
    line = ser.readline()  # 逾時時會回傳部分資料或空 bytes
```

---

## 3. 封包框架（Framing）設計

因為 UART 沒有訊息邊界，必須依協定選擇合適的框架方式：

| 方法 | 適用情境 | 優點 | 注意事項 |
| :--- | :--- | :--- | :--- |
| 換行分隔（`\n`／`\r\n`） | ASCII、AT 指令、文字協定 | 簡單、易除錯 | 需處理逾時與部分行 |
| 長度前綴（length-prefix） | 二進位固定結構 | 可精確讀取 N bytes | 需 `readexactly` 或迴圈補齊 |
| 分隔位元組（如 `0x00`） | 二進位封包 | 易掃描邊界 | 資料內不可出現分隔字元 |
| COBS（Consistent Overhead Byte Stuffing） | 任意二進位資料 | 最大額外開銷僅約 0.4%，以 `0x00` 作分隔，錯誤復原佳[^cobs] | 需自行加入框架分隔位元組 |
| SLIP | 舊式序列協定 | 實作簡單 | 最壞情況開銷可達 100%[^cobs] |

COBS 是二進位 UART 協定中相當受推薦的框架方式：它將任意位元組編碼為 `0x01–0xFF`，並以 `0x00` 作為封包分隔，開銷可預測[^cobs]。Python 可使用 `cobs` 套件（MIT 授權，提供純 Python 與 C 擴充）[^cobs]。

```mermaid
flowchart TD
    S["串流位元組"] --> M{"選擇框架"}
    M -->|"文字/AT"| L["換行分隔 readline"]
    M -->|"二進位"| N{"需要高效能與抗雜訊?"}
    N -->|"是"| C["COBS + 分隔位元組 0x00"]
    N -->|"否"| P["長度前綴或固定長度"]
```

固定長度或長度前綴的同步讀取，需自行補齊位元組：

```python
def read_exactly(ser: serial.Serial, size: int) -> bytes:
    data = bytearray()
    while len(data) < size:
        chunk = ser.read(size - len(data))
        if not chunk:
            break  # 逾時或連線中斷
        data.extend(chunk)
    return bytes(data)
```

---

## 4. 同步模型：何時使用執行緒

若應用程式主要是**請求—回應**模式（例如 AT 指令、儀器控制、Modbus ASCII），同步 API 搭配執行緒最直觀[^pyserial-threaded][^pyserial-api]。

### 4.1 使用 pySerial 內建模組 `serial.threaded`

`serial.threaded` 提供 `ReaderThread`、`Protocol`、`Packetizer`、`LineReader`，並支援 context manager。注意官方仍將此模組標示為**實驗性（experimental）**，使用時需自行評估[^pyserial-threaded]：

- `ReaderThread` 會實作序列埠讀取迴圈，將資料派發給 `Protocol`。
- `ReaderThread.write()` 以鎖（lock）保護，提供執行緒安全寫入[^pyserial-threaded]。
- `ReaderThread` 會把序列埠的 `timeout` 設為 1 秒，其他設定不變[^pyserial-threaded]。

```python
import serial
from serial.threaded import LineReader, ReaderThread

class Handler(LineReader):
    TERMINATOR = b"\r\n"

    def connection_made(self, transport):
        super().connection_made(transport)
        self.write_line("PING")

    def handle_line(self, line: str) -> None:
        print("收到:", line)

    def connection_lost(self, exc) -> None:
        print("埠關閉", exc)

ser = serial.Serial("/dev/ttyUSB0", 115200, timeout=1)
with ReaderThread(ser, Handler) as protocol:
    # 可安全地從主執行緒寫入
    protocol.write_line("STATUS")
```

### 4.2 自建執行緒與佇列

若需要把讀取速度與處理速度解耦，可用「背景讀取執行緒 + `queue.Queue`」：

- 讀取執行緒使用短逾時（例如 0.1 秒），以便檢查停止旗標。
- 避免 `while ser.in_waiting == 0: pass` 這類緊密輪詢，會造成 100% CPU 佔用[^pyserial-issues]。
- 輪詢時加入短暫 `time.sleep()`，且週期需依 baud rate 與作業系統緩衝區大小調整[^pyserial-api]。

### 4.3 執行緒安全

序列埠實例本身**不是**執行緒安全的；多執行緒同時寫入可能交錯位元組。最佳实践是：

- 使用 `threading.Lock`（或 `RLock`）保護共享的寫入與「寫入後讀取」交易。
- 所有請求—回應交易前可呼叫 `reset_input_buffer()` 清掉殘留資料，避免框架失步[^pyserial-api]。
- `flush()` 只等待輸出資料被送往 UART，不會丟棄資料；要丟棄未送出的資料需用 `reset_output_buffer()`[^pyserial-api]。

---

## 5. 非同步模型：asyncio

若系統需同時處理序列埠、網路連線、計時器等多個 I/O，`asyncio` 可避免執行緒管理與 GIL 議題[^asyncio-guide]。

### 5.1 方案比較

| 套件 | 維護狀況 | 星數 | 最新版本 | 特點 |
| :--- | :--- | :--- | :--- | :--- |
| `pyserial-asyncio` | GitHub 主分支有 1.0.0 開發中（需 Python 3.11+），但 PyPI 正式版仍為 0.6（2021）[^asyncio-repo][^asyncio-pypi] | 約 281[^asyncio-repo] | 0.6（PyPI） | 官方擴充，提供 `StreamReader/Writer` 與 `Protocol` 介面 |
| `pyserial-asyncio-fast` | 由 Home Assistant 維護；Home Assistant 指出原版 `pyserial-asyncio` 因阻塞式 `sleep()` 會卡住事件迴圈且未釋出修正，因此提供 drop-in 替代[^ha-blog] | 約 25[^asyncio-fast] | 0.16（2025-03-27）[^asyncio-fast] | Eager writes 降低寫入開銷，API 相同（改 import 名稱） |

> 批判性提醒：Home Assistant 於 2026-01-05 的部落格稱 `pyserial-asyncio` 已無人維護，但其 GitHub 主分支在 2026 年仍有 1.0.0 重寫與型別標註的活動；然而阻塞式 `sleep()` 問題似乎未在該重寫中解決，这也是 Home Assistant 另行維護 fork 的原因[^ha-blog][^asyncio-repo]。選擇時應以實際依赖链與維護需求判断。

### 5.2 Streams 範例

`open_serial_connection()` 會回傳 `StreamReader` 與 `StreamWriter`，就像 TCP 串流[^asyncio-guide]：

```python
import asyncio
import serial_asyncio

async def main():
    reader, writer = await serial_asyncio.open_serial_connection(
        url="/dev/ttyUSB0", baudrate=115200
    )
    writer.write(b"HELLO\r\n")
    await writer.drain()

    try:
        line = await asyncio.wait_for(reader.readline(), timeout=2.0)
        print("回應:", line)
    except asyncio.TimeoutError:
        print("逾時")
    finally:
        writer.close()
        await writer.wait_closed()

asyncio.run(main())
```

- 序列埠沒有 EOF，所以所有讀取都應以 `asyncio.wait_for()` 或 `asyncio.timeout()` 加上逾時界線[^asyncio-guide]。
- 可使用 `serial_asyncio.read_with_timeout(reader, n, timeout)` 在時限內讀取最多 n 個位元組[^asyncio-api]。
- 寫入大量資料時以 `await writer.drain()` 處理背壓[^asyncio-guide]。

### 5.3 Protocol 範例（自行累積緩衝區）

需要精細控制時，可繼承 `asyncio.Protocol` 並在 `data_received()` 中累積資料，直到湊出完整封包再處理[^asyncio-guide]：

```python
class PacketProtocol(asyncio.Protocol):
    def __init__(self):
        self.buf = bytearray()

    def connection_made(self, transport):
        self.transport = transport

    def data_received(self, data: bytes):
        self.buf.extend(data)
        while b"\x00" in self.buf:
            packet, _, rest = self.buf.partition(b"\x00")
            self.buf = bytearray(rest)
            self.handle_packet(bytes(packet))

    def handle_packet(self, packet: bytes):
        ...

    def connection_lost(self, exc):
        # 於此處實作重連邏輯
        ...
```

---

## 6. 同步或非同步的選擇建議

```mermaid
flowchart TD
    Q["需要 UART 通訊"] --> A{"是否同時管理多個 I/O 或計時事件?"}
    A -->|"否"| B{"是否為簡單請求—回應?"}
    B -->|"是"| C["pySerial 同步 + 逾時"]
    B -->|"否，需持續收資料"| D["ReaderThread 或背景執行緒 + Queue"]
    A -->|"是"| E{"是否在意事件迴圈阻塞與寫入延遲?"}
    E -->|"是"| F["pyserial-asyncio-fast"]
    E -->|"否"| G["pyserial-asyncio"]
```

---

## 7. 常見陷阱與最佳實踐速查

| 主題 | 最佳實踐 |
| :--- | :--- |
| 逾時 | 永遠設定 `timeout`；`readline()` 尤其必須[^pyserial-shortintro] |
| 部分讀取 | `read(size)` 可能回傳較少位元組，需迴圈補齊[^pyserial-api] |
| 框架 | 為位元組流設計明確邊界（換行、長度前綴、COBS 等）[^cobs] |
| 忙碌輪詢 | 勿用緊密 `in_waiting` 迴圈；加入 sleep 或使用阻塞讀取[^pyserial-issues] |
| 緩衝區 | 請求—回應前可 `reset_input_buffer()`；勿混淆 `flush()` 與緩衝區重置[^pyserial-api] |
| 執行緒安全 | 以 `Lock` 保護共享序列埠存取；`ReaderThread.write()` 已內建鎖[^pyserial-threaded] |
| 編碼 | 寫入前 `.encode()`，讀取後 `.decode(errors="replace")` 或使用 `struct` 處理二進位[^pyserial-api] |
| 測試 | 可用 `socat` 建立虛擬序列埠，或 pySerial 的 `loop://` URL 進行迴圈測試[^pyserial-shortintro] |
| 錯誤復原 | 裝置拔除時會拋出 `SerialException` 或觸發 `connection_lost()`，應實作重連與緩衝區清理[^asyncio-guide] |

---

## 8. 結論

- **一般用途首選**：`pySerial` 同步 API，明確設定 `timeout`、`write_timeout`，搭配適合的框架層。
- **持續接收與請求—回應並行**：使用 `serial.threaded.ReaderThread`（注意其為實驗性）或自建背景執行緒＋`queue.Queue`。
- **多 I/O 協調**：使用 `pyserial-asyncio`，若在意事件迴圈阻塞與寫入效率，評估 `pyserial-asyncio-fast`。
- **二進位封包**：考慮 COBS 等具可預測開銷的框架方式，並設計 CRC 或檢查碼以提升可靠性。

---

## 參考文獻

[^pyserial-repo]: pySerial team. (2020). *pyserial* (Version 3.5) [Computer software]. GitHub. https://github.com/pyserial/pyserial

[^pyserial-pypi]: pySerial team. (n.d.). *pyserial*. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/pyserial/

[^pyserial-shortintro]: pySerial team. (n.d.). *Short introduction*. pySerial documentation. Retrieved 2026-12-18, from https://pyserial.readthedocs.io/en/latest/shortintro.html

[^pyserial-api]: pySerial team. (n.d.). *pySerial API*. pySerial documentation. Retrieved 2026-12-18, from https://pyserial.readthedocs.io/en/latest/pyserial_api.html

[^pyserial-threaded]: pySerial team. (n.d.). *serial.threaded — Threading support*. pySerial API documentation. Retrieved 2026-12-18, from https://pyserial.readthedocs.io/en/latest/pyserial_api.html#module-serial.threaded

[^pyserial-issues]: pySerial team. (n.d.). *Issues*. GitHub. Retrieved 2026-12-18, from https://github.com/pyserial/pyserial/issues

[^asyncio-guide]: pySerial team. (n.d.). *Guide — pyserial-asyncio documentation*. Retrieved 2026-12-18, from https://pyserial-asyncio.readthedocs.io/en/latest/guide.html

[^asyncio-api]: pySerial team. (n.d.). *API — pyserial-asyncio documentation*. Retrieved 2026-12-18, from https://pyserial-asyncio.readthedocs.io/en/latest/api.html

[^asyncio-repo]: pySerial team. (n.d.). *pyserial-asyncio* [Computer software]. GitHub. Retrieved 2026-12-18, from https://github.com/pyserial/pyserial-asyncio

[^asyncio-pypi]: pySerial team. (2021-09-30). *pyserial-asyncio* (Version 0.6). PyPI. https://pypi.org/project/pyserial-asyncio/

[^asyncio-fast]: Home Assistant Libraries. (2025). *pyserial-asyncio-fast* (Version 0.16) [Computer software]. GitHub. https://github.com/home-assistant-libs/pyserial-asyncio-fast

[^ha-blog]: Home Assistant Contributors. (2026-01-05). *pyserial-asyncio-fast*. Home Assistant Contributors Blog. https://contributors.home-assistant.io/blog/2026/01/05/pyserial-asyncio-fast/

[^cobs]: McQueen, C. (n.d.). *cobs* [Computer software]. GitHub. Retrieved 2026-12-18, from https://github.com/cmcqueen/cobs-python
