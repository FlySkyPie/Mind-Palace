# pyfakefs 與 pytest 整合：fake filesystem 實例的注入機制

## 摘要

pyfakefs 是一個 Python 假檔案系統函式庫，可在測試期間將 `os`、`os.path`、`pathlib`、`open()`、`shutil`、`tempfile`、`glob` 等檔案系統操作替換為記憶體中的虛擬檔案系統。與 pytest 整合時，使用者不需要在 `conftest.py` 手動載入外掛，只要安裝 `pyfakefs` 並在測試函式簽名加入 `fs` 參數（fixture 名稱），pytest 便會透過外掛機制自動注入一個 `FakeFilesystem` 實例[^repo][^docs-usage]。

本報告說明 pyfakefs 的 pytest 外掛如何被發現、`fs` fixture 如何建立與注入實例、各種 scope 的 fixture 差異、底層 `Patcher` 的替換原理，以及與 unittest 的整合方式。

## 專案基本資訊

| 項目 | 內容 |
|---|---|
| 專案 | `pytest-dev/pyfakefs` |
| GitHub Stars | 約 760[^repo] |
| 最新版本 | v6.3.2（2026-11-03 發布）[^repo] |
| 安裝方式 | `pip install pyfakefs`[^repo] |
| 授權 | Apache 2.0[^repo] |
| 支援 Python | 3.10–3.15（含 PyPy）[^repo] |

## 外掛發現機制：pytest11 entry point

pyfakefs 在 `pyproject.toml` 宣告 pytest 外掛進入點：

```toml
[project.entry-points.pytest11]
fakefs = "pyfakefs.pytest_plugin"
```

pytest 啟動時會掃描所有已安裝套件中宣告 `pytest11` entry point 的模組，並載入 `pyfakefs.pytest_plugin`[^pyproject][^pytest-plugin]。因此只要套件已安裝，`fs` 等 fixture 就會自動出現在任何測試檔案中，無須額外的 `conftest.py` 設定[^docs-usage][^pytest-plugin]。

值得注意的是：官方文件部分頁面曾以 `pyfakefs.plugin` 作為模組名稱示意，但從上游原始碼與 `pyproject.toml` 實際內容確認，正式 entry point 指向的是 `pyfakefs.pytest_plugin`[^pyproject][^pytest-plugin]。此處以原始碼為準。

## fs fixture 如何注入假檔案系統

`pyfakefs/pytest_plugin.py` 定義了四個 fixture：`fs`、`fs_class`、`fs_module`、`fs_session`。以 function scope 的 `fs` 為例，其核心實作如下[^pytest-plugin]：

```python
@pytest.fixture
def fs(request):
    """Fake filesystem."""
    if hasattr(request, "param"):
        # pass optional parameters via @pytest.mark.parametrize
        patcher = Patcher(*request.param)
    else:
        patcher = Patcher()
    patcher.setUp()
    yield patcher.fs
    patcher.tearDown()
```

注入流程可拆解為四個階段：

1. **fixture 解析**：測試函式宣告參數 `fs` 時，pytest 依 fixture 名稱找到外掛註冊的 `fs` fixture。
2. **建立 Patcher**：fixture 被呼叫後實例化 `Patcher`。若測試以 `@pytest.mark.parametrize` 提供參數，`request.param` 會傳入 `Patcher(*request.param)`。
3. **setUp 與替換**：`patcher.setUp()` 掃描已載入模組中的檔案系統呼叫，將其替換為假檔案系統實作，並建立 `FakeFilesystem` 實例存放於 `patcher.fs`。
4. **yield 注入與 teardown**：fixture 以 generator 形式 `yield patcher.fs`，pytest 將此物件作為參數傳入測試函式；測試結束後執行 `patcher.tearDown()`，還原所有真實模組[^pytest-plugin][^docs-usage]。

```mermaid
sequenceDiagram
    participant T as 測試函式 test_foo(fs)
    participant P as pytest fixture 引擎
    participant F as pytest_plugin.fs fixture
    participant PT as Patcher
    participant FS as FakeFilesystem

    T->>P: 請求名為 fs 的 fixture
    P->>F: 執行 fs(request)
    F->>PT: Patcher(*request.param 或無參數)
    F->>PT: patcher.setUp()
    PT->>FS: 建立假檔案系統並替換 os/pathlib/open 等
    PT-->>F: patcher.fs
    F-->>P: yield patcher.fs
    P-->>T: 注入 fs 參數
    T->>T: 執行測試（讀寫假檔案系統）
    F->>PT: patcher.tearDown()
    PT->>PT: 還原真實檔案系統模組
```

## 四種 scope 的 fixture

四個 fixture 實作邏輯相同，差別僅在 `scope`[^pytest-plugin][^docs-usage]：

| Fixture | Scope | 生命週期 |
|---|---|---|
| `fs` | function（預設） | 每個測試函式各自建立、各自還原 |
| `fs_class` | class | 同一測試類別共用同一假檔案系統 |
| `fs_module` | module | 同一測試模組共用 |
| `fs_session` | session | 整個測試工作階段共用 |

較大 scope 的 fixture 會讓前一個測試的變更保留給後續測試，可能造成測試順序相依；此外，若同時使用廣 scope 與 `fs`，`fs` 不會另行建立新的假檔案系統，而是指向已啟用的那一個[^docs-usage]。

為了避免 pytest 自身的輸出與報告寫入受到假檔案系統干擾，外掛另外註冊了三個 hook[^pytest-plugin]：

- `pytest_runtest_logreport`：在報告階段暫停（pause）patching，並在 teardown 後視情況保持暫停。
- `pytest_runtest_setup`：在非 function scope 的情况下，於下一個測試開始前呼叫 `Patcher.PATCHER.resume()` 恢復 patching。
- `pytest_sessionfinish`：工作階段結束時呼叫 `Patcher.clear_fs_cache()` 清除快取。

## 使用範例

### 基本 pytest 用法

```python
import os
import pathlib

def test_fake_filesystem(fs):
    fs.create_file("/var/data/xx1.txt", contents="hello")

    assert os.path.exists("/var/data/xx1.txt")
    assert pathlib.Path("/var/data/xx1.txt").read_text() == "hello"

    with open("/var/data/xx1.txt") as f:
        assert f.read() == "hello"
```

### 模組層級共用

```python
def test_first(fs_module):
    fs_module.create_file("/shared/data.txt", contents="shared data")
    assert os.path.exists("/shared/data.txt")

def test_second(fs_module):
    assert os.path.exists("/shared/data.txt")
```

### 測試對象模組的自動替換

```python
# myapp.py
import os
def read_config(path):
    with open(path) as f:
        return f.read()

# test_myapp.py
def test_read_config(fs):
    import myapp
    fs.create_file("/etc/config.json", contents='{"key": "value"}')
    assert myapp.read_config("/etc/config.json") == '{"key": "value"}'
```

pyfakefs 會在模組層級替換 `os`、`os.path`、`shutil`、`pathlib`、`io`、`builtins.open` 等符號，因此被測程式碼中的 `open()` 與 `os.path` 呼叫會直接落在假檔案系統上，不需要手動 `mock.patch`[^pytest-plugin][^docs-usage]。

### 重新命名 fixture

若想避免短名稱 `fs`，可在 `conftest.py` 包裝：

```python
import pytest

@pytest.fixture
def fake_filesystem(fs):
    yield fs
```

### Patcher 與 unittest 整合

不使用 pytest 時，可直接使用 `Patcher` 作為 context manager，或繼承 `pyfakefs.fake_filesystem_unittest.TestCase` 並在 `setUp()` 呼叫 `self.setUpPyfakefs()`[^docs-usage]：

```python
from pyfakefs.fake_filesystem_unittest import Patcher

with Patcher() as patcher:
    patcher.fs.create_file("/foo/bar", contents="test")
    with open("/foo/bar") as f:
        assert f.read() == "test"
```

```python
import os
from pyfakefs.fake_filesystem_unittest import TestCase

class TestWithUnittest(TestCase):
    def setUp(self):
        self.setUpPyfakefs()

    def test_create_file(self):
        self.fs.create_file("/test/file.txt", contents="test content")
        assert os.path.exists("/test/file.txt")
```

另有 `@patchfs` 裝飾器可對單一函式注入假檔案系統參數[^docs-usage]。

## 關鍵限制

- `fs` fixture 的 `Patcher` 在 `yield` 前後完成 setUp 與 tearDown；若測試本身再建立巢狀 `Patcher`，需留意相互覆蓋。
- 廣 scope fixture 之間存在狀態累積，測試應自行清理或避免依賴執行順序[^docs-usage]。
- pytest 的報告階段會暫停 patching，故測試報告寫入的是真實檔案系統[^pytest-plugin]。
- 使用 `@pytest.mark.parametrize` 搭配 `fs` fixture 時，參數會轉交 `Patcher(*request.param)`，使用前應確認 `Patcher` 對應版本的建構子參數[^pytest-plugin]。

## 來源評析

本報告主要依據官方 GitHub 儲存庫、`pyproject.toml`、`pytest_plugin.py` 原始碼與官方文件。其中外掛註冊與 fixture 實作細節直接取自上游原始碼，權威性最高；官方文件在模組名稱上曾出現 `pyfakefs.plugin` 的示意寫法，與實際 `pyfakefs.pytest_plugin` 不一致，已以原始碼為準並於文中標註。星數與版本資訊會隨時間變動，報告中數值以取得當日儲存庫頁面為準。

[^repo]: pytest-dev. (2026-11-03). *pytest-dev/pyfakefs*. GitHub. Retrieved 2027-01-01, from https://github.com/pytest-dev/pyfakefs
[^pyproject]: pytest-dev. (n.d.). *pyfakefs/pyproject.toml*. GitHub. Retrieved 2027-01-01, from https://raw.githubusercontent.com/pytest-dev/pyfakefs/main/pyproject.toml
[^pytest-plugin]: pytest-dev. (n.d.). *pyfakefs/pytest_plugin.py*. GitHub. Retrieved 2027-01-01, from https://raw.githubusercontent.com/pytest-dev/pyfakefs/main/pyfakefs/pytest_plugin.py
[^docs-usage]: pytest-dev. (n.d.). *Usage — pyfakefs documentation*. Retrieved 2027-01-01, from https://pytest-pyfakefs.readthedocs.io/en/latest/usage.html
