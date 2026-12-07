# 嵌套归档读取链路的资源归属分析：预览关闭一份材料后，外层导入为何仍能继续

> 报告文件：`nested-archive-ownership.md`
> 分析对象：本仓库 **zipp** 工作区（分支 `task/263`，提交 `dc7de0b7207f8bd4321317c8900d22f36289f86b`；`NEWS.rst:1` 顶部版本为 **v4.1.2**）。题目中的"批量导入接口 / 预览组件"是建立在 zipp 之上的应用层角色；本报告把题设链路映射到 zipp 与标准库 `zipfile` 的**实际资源模型**上作答。
> 运行与验证环境：Python **3.12.3**，标准库 `/usr/lib/python3.12/zipfile/__init__.py`（zipp 实际调用的就是它）；用独立夹具构造"外层上传包 + 两个子归档"，运行确定性复现脚本（7 组实验、66 项断言全部通过、0 失败，关键转录见第 7 节）；另跑通仓库既有测试 `pytest tests/ -q` → **56 passed, 2 skipped**，其中锁定本问题契约的 `tests/test_path.py::TestPath::test_read_does_not_close` 通过。
> 结论先行：**关闭一份预览所关闭的只是"这一次成员读取流"这一层租约，它不会关闭归档根，也不会中断外层导入对其余成员的处理；真正负责释放归档的是"创建该入口的那一层"——按归档名称创建入口时是接入/导入层（在导入结束的 `finally` 中关 `path.root`），借用调用方文件对象时底层文件仍归调用方/上传框架，借用调用方 `ZipFile` 时整个 `ZipFile` 都归调用方。`read()` / `read_bytes()` 方法返回从来不是"全部资源已关闭"的证据。**

---

## 场景界定

题设的业务形态是一条**两级嵌套的同步读取链**（导入处理本身是顺序的，预览是其中一次带关闭动作的读取）：

```
批量导入接口（接入层）
  │  入口有两种构造方式：
  │   ① 直接按归档名称创建：zipp.Path("/uploads/batch.zip")
  │   ② 借用调用方传来的文件对象：zipp.Path(uploaded_file)
  ▼
外层上传包 batch.zip（L1 外层归档）
  ├── README.txt / materials/intro.txt / other/keep.txt   普通材料成员（L2 读取流）
  └── packs/alpha.zip、packs/beta.zip                      子归档成员（其内容是被外层压缩的字节）
          │  外层导入枚举到 *.zip 成员 → 用 zipp 读出子归档字节
          ▼
      内层子归档 alpha.zip（L3 独立的第二个 ZipFile 实例）
          ├── doc1.txt / doc2.txt / sub/deep.txt           子归档材料（L4 读取流）
          └── 预览组件读取其中一份（如 doc1.txt）后"关闭自己的读取结果"
  │
  ▼
外层导入继续枚举/处理其余成员（other/keep.txt、packs/beta.zip …）
```

三个角色的资源边界必须分开：

| 角色 | 在链路中的动作 | 它可能持有什么 |
|---|---|---|
| **调用方 / 宿主框架**（Web 上传处理器等） | 把上传包以"文件名"或"文件对象"（`open()` 的文件、`tempfile.SpooledTemporaryFile`、`io.BytesIO`、请求体流）交给接入层 | 借用形态下的 L0 传输文件对象；若它自己先建了 `zipfile.ZipFile`，还持有 L1 归档对象 |
| **接入层 / 批量导入编排** | 调用 `zipp.Path(...)` 建入口、枚举成员、为子归档建内层入口、驱动全部材料导入 | 名称形态下由 zipp 创建的外层 `ZipFile`（`path.root`）；它为每个子归档创建的内层 `ZipFile` |
| **预览组件** | 拿到某一份材料的 `zipp.Path`，`open()`/`read_*()` 读取并关闭自己的读取结果 | 至多持有**本次** `Path.open()` 返回的成员流；不应持有/关闭共享归档根 |

需要先明确一个库层面的事实：**zipp 的 `Path` 不是归档本身，而是"`root`（一个 `zipfile.ZipFile` 子类）+ `at`（归档内路径）"的只读视图**（`zipp/__init__.py:303-314`）。所有子路径由 `_next()` 用**同一个 `self.root`** 构造（`zipp/__init__.py:383-384`）：

```python
def _next(self, at):
    return self.__class__(self.root, at)
```

`iterdir()` 就是把 `self._next` 映射到 `self.root.namelist()`（`zipp/__init__.py:395-399`）。因此"预览拿到的材料路径"和"外层导入正在遍历的路径"在默认写法下**共享同一个归档根对象**——资源归属分析的核心就是厘清这条共享根上每一层句柄的关闭传播。

另外，zipp **不会自动穿透子归档**：`Path` 的 `at` 只在一个 zip 的成员名空间内定位（`glob`/`iterdir` 看到的都是外层 `namelist()`）。要读 `packs/alpha.zip` 内部，必须由应用显式地把该成员的字节/文件再交给一个新的 `zipp.Path` / `zipfile.ZipFile`——这形成 L3 这个**独立的第二层归档实例**，它与 L1 之间只通过"外层成员读出的字节"或（不推荐的）"外层成员流"相连。

---

## 1. 结论（直接回答题设三问）

### 1.1 各层资源应由谁持有和关闭

完整的分层属主表见第 3 节；一句话不变量是：

> **谁创建（或被明确移交所有权）了一个句柄，谁负责在自己的作用域结束时关闭它；一次成员流的关闭只会释放该次读取在 `ZipFile` 上的引用租约，不会向上关闭归档根，更不会关闭调用方的传输文件。**

| 层 | 资源 | 创建者 | 关闭者与时机 | 关闭的传播范围 |
|---|---|---|---|---|
| L0 | 调用方传入的传输文件对象 `f`（仅借用文件对象形态） | 调用方/上传框架 | **调用方**在请求/上传生命周期结束时 `f.close()`（或框架自动清理） | zipp/zipfile 因 `_filePassed=1` **永远不会关闭它**（实测见 E2） |
| L1 | 外层归档 `outer.root`（`FastLookup`，是 `ZipFile` 子类）及其原始 `fp` | 名称/裸 file 形态：zipp 在 `Path.__init__` 中创建；借用 `ZipFile` 形态：**调用方创建**，zipp 就地改类、同一对象 | 名称/裸 file 形态：**接入/导入层**在整个导入结束的 `finally` 中 `outer.root.close()`；借用 `ZipFile` 形态：**调用方**用 `with zipfile.ZipFile(...)` 关闭 | `ZipFile.close()` 置 `fp=None`、释放自身租约；名称模式（`_filePassed=0`）且无未决成员流时才真正关闭 OS fd |
| L2 | 外层成员读取流（`ZipExtFile`，文本模式再包一层 `TextIOWrapper`） | 每次 `Path.open()` 由 `outer.root.open()` 创建 | **发起该次读取的代码**：`with` 块或显式 `stream.close()`；`read_bytes()/read_text()` 已用 `with` 代关 | 关闭经 `ZipExtFile.close → _SharedFile.close → ZipFile._fpclose` 把 `_fileRefCnt` 减 1；**不关闭 L1** |
| L3 | 内层子归档 `inner.root`（第二个独立 `ZipFile`）及其 `fp`（`BytesIO` / 临时文件 / 罕见地是外层成员流） | **为该子归档建入口的组件**（导入编排器，或自包含预览） | **创建者**在该子归档全部材料处理完（或预览调用结束）的 `finally` 中 `inner.root.close()` | 规则同 L1；若底层是 `BytesIO`（`_filePassed=1`），`close()` 不关闭/释放该 BytesIO 对象本身，但它随引用消失而回收；若子归档按落盘名称打开（`_filePassed=0`），关闭即释放 fd |
| L4 | 内层成员读取流 | 每次内层 `Path.open()` | 预览/导入的单次读取代码（同 L2） | 只释放 L3 上的成员租约，**不关闭 L3** |

### 1.2 关闭一份预览会不会中断其余材料？

**在正确的关闭作用域下——不会。** 预览"关闭自己的读取结果"如果指的是关闭它从 `material.open()` 得到的成员流（或使用 `read_bytes()/read_text()`，二者内部 `with` 关闭该流），那么关闭动作的传播在 L4/L2 就终止：它通过 `_SharedFile` 释放一次 `_fileRefCnt` 租约，归档根 `root.fp` 仍然有效，外层循环与同一子归档的其他材料都能继续读。实测时间线（第 7 节 E1）中，预览关闭内层 `doc2.txt` 的文本流后：

- 内层引用计数回到基线 `_fileRefCnt=1`，随后同子归档的 `doc1.txt / doc2.txt / sub/deep.txt` 全部读出；
- 外层 `other/keep.txt`、第二个子归档 `packs/beta.zip` 均读取成功；
- 完整参考链路（E7）一次性导入全部 8 个外层/嵌套材料键，事件顺序显示 4 次预览成员流关闭与两个内层 root、一个外层 root 的关闭各自归位，导入结束后 `upload.zip` 的 `/proc/self/fd` 占用归零。

这不是偶然的调度巧合，而是库的**契约级行为**：仓库自带测试 `test_read_does_not_close`（`tests/test_path.py:333-338`）专门在一个外层 `with zipfile.ZipFile(alpharep) as file:` 内、对同一个借用 `ZipFile` 反复执行 `zipfile.Path(file, 'a.txt').read_text()`，断言读取不关闭归档——该测试在本环境通过。

**会中断的情形只有一类：预览（或任何被调用组件）关闭了它并不拥有的共享根/共享传输句柄。** 例如预览代码写成 `material.root.close()`，而 `material` 是导入编排器共享 root 上的子路径（`Path` 子路径与编排器的 `outer` 是同一个 `root` 对象）。实测（E3）：

```text
outer read before preview misuse
outer import's next member read -> ValueError: Attempt to use ZIP archive that was already closed
```

同理，若接入层把调用方仍在使用的文件对象提前 `close()`，或让两个 `ZipFile` 共享同一个底层文件对象且一方关闭了它，后续所有成员读取都会失败。**"关闭自己的读取结果"必须严格限定为关闭自己 `open()` 出来的流；`root` 级句柄的关闭权归入口创建者。**

还有一种中间形态：预览组件**自建**内层入口（只拿到子归档字节或名称）。此时预览在自己的 `finally` 里关闭 `inner.root` 是正确的，只影响它自己的内层实例；外层导入若另有独立入口（从同一份字节另建，或由编排器持有同一内层 root 供双方复用），互不干扰。但若预览与编排器**共享同一个内层 root**，预览就不能关它——否则该子归档后续材料同样会断。

### 1.3 整个导入结束时，谁仍负责释放归档？

按入口的**构造方式**归属，接入层必须在入口处就识别自己处于哪一种：

1. **按归档名称创建入口**（`zipp.Path("/path/upload.zip")`、传 `pathlib.Path`）：`CompleteDirs.make` 走 `cls(source)` 分支（`zipp/__init__.py:154-155`），由 zipp 新建 `FastLookup` 并由标准库 `ZipFile` 用 `io.open` 打开 OS 文件，`_filePassed=0`（`zipfile/__init__.py:1338-1347`）。**归档根与 OS fd 归接入/导入层所有**，必须在批量导入的最外层 `finally` 中 `outer.root.close()`（`zipp.Path` 自身没有 `close()`/上下文管理器，实测 `hasattr(zipp.Path, 'close') is False`；仓库测试也是显式 `root.root.close()`，见 `tests/test_path.py:272,386,612`）。实测关闭后该路径在 `/proc/self/fd` 中的 fd 从 1 个变为 0。
2. **借用调用方传来的裸文件对象**（`zipp.Path(f)`，`f` 是 `open()` 文件、`SpooledTemporaryFile`、`BytesIO` 等）：`f` 不是 `ZipFile`，zipp 仍新建一个 `FastLookup` 包装它，但标准库把它记为 `_filePassed=1`（`zipfile/__init__.py:1353-1356`）。此时存在**两个所有者、两层资源**：
   - zipp 创建的 `ZipFile` 包装（含成员租约/解压缓冲）归接入层，导入结束时应 `path.root.close()`；
   - **底层 `f` 归调用方/上传框架**，`ZipFile.close()` 的 `_fpclose` 在 `_filePassed=1` 时不会调用 `f.close()`（`zipfile/__init__.py:2071-2074`）。实测 `p2.root.close()` 后 `caller_f.closed is False`，`SpooledTemporaryFile`、`BytesIO` 同理；随后由调用方 `f.close()`。
3. **借用调用方已创建的 `zipfile.ZipFile`**（`zipp.Path(zf)`，这是 zipp 文档示例与仓库测试的惯用法）：`make` 直接把该对象的 `__class__` 就地改成 `FastLookup` 并原样返回（`zipp/__init__.py:157-159`），于是 `path.root is zf`——**没有独立包装层，关闭 `path.root` 就是关闭调用方的 `ZipFile`**。此形态下归档的释放责任完全在调用方（通常 `with zipfile.ZipFile(...)`）；接入层与预览**不得**调用 `path.root.close()`。zipp 的 `Path.__init__` 文档明确提示了这一类改类副作用（`zipp/__init__.py:307-312`）。

对子归档（L3）同样适用"创建者关闭"：导入编排器在枚举到 `packs/x.zip` 时创建的内层入口，应在**该子归档的全部材料（含其中的预览）处理完**后关闭，而不是等整个外层导入结束——这样多个子归档不会同时持有多份解压缓冲/临时 fd；预览自建的内层入口则由预览在调用结束时关闭。外层 L1 始终活到整个批量导入（含所有预览）结束。

### 1.4 为什么不能用"读取方法已经返回"作为资源已关闭的依据

题设特别强调这一点，代码层面有三个层次的事实支撑（第 5 节展开）：

- **`stream.read()` 返回不关闭流**：实测 `s = path.open('rb'); s.read()` 后 `s.closed is False`，且 `root._fileRefCnt == 2`（基线 1 + 未释放的成员租约）。
- **`path.read_bytes()/read_text()` 返回只保证关闭"这一次的成员流"**：这是它们内部 `with self.open(...)` 的实现效果（`zipp/__init__.py:371-378`）；返回的是独立的字节/字符串副本。它**不**关闭 `path.root`、不关闭底层 fp、不关闭调用方文件对象、不关闭任何内层归档。
- **即使 `ZipFile.close()` 被调用，若仍有未关闭的成员流租约，原始 fp 也可能延迟到最后一个成员流关闭时才真正 `close()`**（引用计数规则）；而 GC 兜底（`ZipFile.__del__`，`zipfile/__init__.py:1951-1953`）的时机在 CPython 之外（如 PyPy）不确定，不能作为释放契约。

因此资源是否释放，只能按"句柄归属 + 显式 `with/close` 作用域"判定，不能按某次读取调用是否返回来推断。

---

## 2. 嵌套读取链路的代码走查

### 2.1 `Path` 是共享 root 上的路径视图

`zipp/__init__.py:198-314` 的 `Path` 类只有两个实例状态：`self.root`（一个 `CompleteDirs`/`FastLookup`，本身就是 `zipfile.ZipFile` 子类）和 `self.at`（归档内 POSIX 路径）。构造函数：

```python
# zipp/__init__.py:303-314
def __init__(self, root, at=""):
    """
    Construct a Path from a ZipFile or filename.

    Note: When the source is an existing ZipFile object,
    its type (__class__) will be mutated to a specialized type.
    If the caller wishes to retain the original type, the caller
    should either create a separate ZipFile object or pass a filename.
    """
    self.root = FastLookup.make(root)
    self.at = at
```

注意文档注释把两种资源语义讲得很清楚：传 `ZipFile` 会**就地变异该对象**（共享同一实例），想保留原类型/独立所有权就传文件名或另建 `ZipFile`。

所有派生路径都回到同一个 root：`joinpath`/`__truediv__` 调 `self._next(...)`（`zipp/__init__.py:434-438`），`parent` 也调 `self._next(...)`（`:440-447`）。所以 `outer / 'packs/alpha.zip'`、`inner / 'doc1.txt'` 这类对象之间的关系是：**同一归档根上的多个 `at` 视图**，视图本身不持有需要关闭的资源。

### 2.2 入口构造的三个分支——所有权在 `make` 中被决定

`CompleteDirs.make`（`zipp/__init__.py:145-159`）：

```python
@classmethod
def make(cls, source):
    """
    Given a source (filename or zipfile), return an
    appropriate CompleteDirs subclass.
    """
    if isinstance(source, CompleteDirs):
        return source                       # 已是 zipp 专用 ZipFile：原样共享

    if not isinstance(source, zipfile.ZipFile):
        return cls(source)                  # 文件名/路径/裸 file-like：zipp 新建 ZipFile

    # Only allow for FastLookup when supplied zipfile is read-only
    source.__class__ = cls if 'r' in source.mode else CompleteDirs
    return source                           # 调用方 ZipFile：就地改类后原样返回
```

三个分支恰好对应第 1.3 节的三种归属：

| 传入 `Path(root, ...)` 的 `root` | 命中分支 | `Path.root` 与传入对象 | 谁拥有 ZipFile |
|---|---|---|---|
| `str` / `pathlib.Path`（归档名称） | `cls(source)` | 新 `FastLookup`，内部 `io.open` 出 OS 文件 | 接入层（经 Path） |
| 裸 file-like（`BufferedReader`、`BytesIO`、`SpooledTemporaryFile`…） | `cls(source)` | 新 `FastLookup`，`zf.fp is f`，`_filePassed=1` | ZipFile 包装归接入层；**`f` 归调用方** |
| `zipfile.ZipFile`（含 zipp 自己的 `CompleteDirs`） | 就地改类 / 原样返回 | **同一对象** | **调用方** |

`FastLookup`（`zipp/__init__.py:172-190`）只缓存 `namelist()`/名称集合以加速解析，不改变任何关闭语义；`CompleteDirs`（`:100-169`）只是补出隐含目录条目。

### 2.3 `Path.open()` 与 `read_*()` 的关闭边界

`Path.open`（`zipp/__init__.py:328-346`）：

```python
def open(self, mode='r', *args, pwd=None, **kwargs):
    if self.is_dir():
        raise IsADirectoryError(self)
    zip_mode = mode[0]
    if zip_mode == 'r' and not self.exists():
        raise FileNotFoundError(self)
    stream = self.root.open(self.at, zip_mode, pwd=pwd)   # 标准库 ZipFile.open
    if 'b' in mode:
        ...
        return stream                                        # rb：直接返回 ZipExtFile
    # Text mode:
    encoding, args, kwargs = _extract_text_encoding(*args, **kwargs)
    return io.TextIOWrapper(stream, encoding, *args, **kwargs)  # r：再包一层
```

- 二进制模式返回的 `stream` 就是标准库的 `ZipExtFile`（`zipfile/__init__.py:1680` 以 `close_fileobj=True` 构造）；
- 文本模式返回 `TextIOWrapper`，其 `.buffer` 是该 `ZipExtFile`；关闭 `TextIOWrapper` 会连带关闭底层成员流（实测 `wrapper.close()` 后 `wrapper.buffer.closed is True`）。

两个便捷读取方法把流的关闭封装在 `with` 里（`zipp/__init__.py:371-378`）：

```python
def read_text(self, *args, **kwargs):
    encoding, args, kwargs = _extract_text_encoding(*args, **kwargs)
    with self.open('r', encoding, *args, **kwargs) as strm:
        return strm.read()

def read_bytes(self):
    with self.open('rb') as strm:
        return strm.read()
```

所以"用 `read_bytes()` 读子归档成员 → 拿到内层 zip 的完整字节 → 外层成员流已被关闭"是有代码保证的；但注意这个保证**只到成员流为止**。

### 2.4 `zipp.Path` 没有 `close()`——释放句柄是 `path.root`

通读 `Path` 类全部方法（`zipp/__init__.py:198-447`）：有 `open/read_text/read_bytes/iterdir/glob/rglob/joinpath/...`，**没有 `close`、没有 `__enter__/__exit__`**。本环境实测：

```text
zipp.Path exposes close(): False | __enter__: False
```

这与 CPython 标准库 `zipfile.Path` 的设计一致（Python 3.12.3 自带的 `zipfile._path.Path` 同样无 `close`，位于 `/usr/lib/python3.12/zipfile/_path/__init__.py`）：`Path` 是共享归档的视图，关闭动作必须落在它背后的 `ZipFile` 上，即 `path.root.close()`（或 `with contextlib.closing(path.root):` / `with path.root:`，因为 `ZipFile` 实现了上下文管理，`zipfile/__init__.py` 中 `__enter__` 返回 self、`__exit__` 调 `close()`）。仓库自身在需要确定性关闭时正是这么写的：`tests/test_path.py:272`（`test_pathlike_construction` 末尾 `root.root.close()`）、`:386`（`test_root_on_disk`）、`:612`。

### 2.5 标准库的关闭传播：`_filePassed` 与 `_fileRefCnt` 两级机制

zipp 不自己管理文件句柄，全部委托给标准库 `zipfile`。与本链路直接相关的四段代码：

**(a) 构造时区分"文件来自名称还是调用方"**（`zipfile/__init__.py:1338-1356`）：

```python
if isinstance(file, str):
    self._filePassed = 0
    ...
    self.fp = io.open(file, filemode)      # ZipFile 自己打开，拥有该 fd
else:
    self._filePassed = 1
    self.fp = file                          # 调用方 file-like，ZipFile 不拥有它
...
self._fileRefCnt = 1                        # ZipFile 自身持有一个租约（:1358）
```

**(b) 每次打开成员流，增加一个引用租约，并用 `_SharedFile` 包装共享 fp**（`zipfile/__init__.py:1628-1631, 1680`）：

```python
self._fileRefCnt += 1
zef_file = _SharedFile(self.fp, zinfo.header_offset,
                       self._fpclose, self._lock, lambda: self._writing)
...
return ZipExtFile(zef_file, mode, zinfo, pwd, True)   # close_fileobj=True
```

`_SharedFile`（`zipfile/__init__.py:795-833`）为每个成员流维护独立的读取位置（在共享 `fp` 上按需 `seek(self._pos)` 再读，且用同一个 `RLock` 串行化定位/读取）；它的 `close()` 把关闭回调 `ZipFile._fpclose` 调回去：

```python
# zipfile/__init__.py:828-833
def close(self):
    if self._file is not None:
        fileobj = self._file
        self._file = None
        self._close(fileobj)
```

**(c) 成员流关闭时闭合到 `ZipExtFile.close`**（`zipfile/__init__.py:1114-1119`）：

```python
def close(self):
    try:
        if self._close_fileobj:
            self._fileobj.close()     # -> _SharedFile.close -> ZipFile._fpclose
    finally:
        super().close()
```

**(d) 真正决定底层 fp 是否关闭的 `_fpclose`**（`zipfile/__init__.py:2071-2074`）与 `ZipFile.close`（`:1955-1980`）：

```python
def _fpclose(self, fp):
    assert self._fileRefCnt > 0
    self._fileRefCnt -= 1
    if not self._fileRefCnt and not self._filePassed:
        fp.close()                    # 仅当最后一个租约释放 且 文件是 ZipFile 按名称打开的
```

```python
def close(self):
    if self.fp is None:
        return
    ...
    finally:
        fp = self.fp
        self.fp = None
        self._fpclose(fp)             # 释放 ZipFile 自身的基线租约
```

把四段连起来，一次"预览读取并关闭一份材料"的关闭链是：

```
TextIOWrapper.close()（文本模式）
  └─ ZipExtFile.close()                zipfile:1114
       └─ _SharedFile.close()          zipfile:828
            └─ ZipFile._fpclose(raw_fp)   zipfile:2071  _fileRefCnt 2→1
                 └─ 条件不满足（refcnt=1，且即使归零，_filePassed=1 也不关）
                    → 原始归档 fp 保持打开；ZipFile.root.fp 仍非 None
```

而关闭归档根本身 `outer.root.close()` 才走 `ZipFile.close`：置 `fp=None`、基线租约 1→0；名称模式（`_filePassed=0`）下 `fp.close()`，OS fd 释放。这就是"关预览不中断其余材料、导入结束才释放归档"的完整机理。

### 2.6 库自身的契约测试

`tests/test_path.py:333-338`：

```python
@pass_alpharep
def test_read_does_not_close(self, alpharep):
    alpharep = self.zipfile_ondisk(alpharep)
    with zipfile.ZipFile(alpharep) as file:
        for rep in range(2):
            zipfile.Path(file, 'a.txt').read_text(encoding="utf-8")
```

测试名即契约：**通过 zipp 对一个外部持有的 `ZipFile` 做任意次成员读取，不会关闭该归档**；归档的关闭由 `with zipfile.ZipFile(...)` 的属主完成。本环境运行该用例与全量测试均通过（`56 passed, 2 skipped`；两个 skip 为依赖 `sys.flags.warn_default_encoding` 的编码警告用例等环境条件）。

---

## 3. 嵌套链路的资源分层与属主表（汇总）

以"名称创建外层 + 字节物化创建内层 + 预览只关成员流"的**推荐链路**为基准，各层句柄与关闭责任如下（实测列对应第 7 节实验编号）：

```
调用方/框架
  │  （借用形态才存在 L0；名称形态无 L0——ZipFile 自己 open 了文件）
  │  L0  f：调用方文件对象（open 文件 / SpooledTemporaryFile / BytesIO）
  │       属主：调用方；关闭：调用方；zipp 永不关闭（E2）
  ▼
接入层 archive_entry(source)
  │  L1  outer.root = FastLookup（ZipFile）
  │       名称/裸 file：zipp 创建，属主=接入层，finally 中 outer.root.close()（E1/E4/E7）
  │       借用 ZipFile：调用方创建且 Path.root is zf，属主=调用方，接入层不得关（E2b）
  │  L1a outer 原始 fp：名称=BufferedReader（_filePassed=0，close root 时关 fd）；
  │                     借用 f=调用方对象（_filePassed=1，close root 不关 f）
  │  L2  外层成员流（每次 open 一个 ZipExtFile[/TextIOWrapper] + 一个 _SharedFile 租约）
  │       属主：发起读取的导入/预览代码；with/close 即释放租约（E1：refcnt 2→1）
  │
  │  member.read_bytes() 取出 packs/x.zip 的解压字节（L2 随即关闭）
  ▼
导入编排器（每个子归档一个作用域）
  │  L3  inner.root = zipp.Path(io.BytesIO(nested_bytes)).root
  │       属主：编排器；该子归档处理完的 finally 中 inner.root.close()（E1/E7）
  │       变体：子归档落盘 → zipp.Path(tmp_path)（_filePassed=0，close 释放 fd，E4）
  │       变体（不推荐）：ZipFile(outer_member_stream) 直接共享 L2（E5，生命周期纠缠）
  │  L4  内层成员流：预览/导入每次 open 的流
  │       属主：预览/导入；预览关闭"自己的读取结果"就停在这一层（E1/E7）
  ▼
材料字节/文本副本（read_* 的返回值，与归档句柄无共享资源）
```

**关闭传播矩阵**（✓=该操作会关闭/释放，—=不会）：

| 操作 | 关闭 L4/L2 成员流 | 释放 ZipFile 租约 | 关闭 L3/L1 root 对象 | 关闭 L0 调用方 f | 关闭名称模式 OS fd |
|---|---|---|---|---|---|
| `stream.read()` 后不 close | — | — | — | — | — |
| `with path.open(...) as s: s.read()` / `path.read_bytes()` | ✓（本次流） | ✓（对应租约） | — | — | — |
| 预览显式 `preview_stream.close()` | ✓ | ✓ | — | — | — |
| `inner.root.close()`（创建者） | 未决流除外 | ✓（基线租约） | ✓ | 若 L3 底层是传入 f 则 — | L3 名称模式 ✓ |
| `outer.root.close()`（接入层，名称/包装形态） | 不直接关已开流 | ✓ | ✓ | 裸 file 形态 —（`_filePassed=1`） | L1 名称模式 ✓（无未决租约时） |
| 调用方 `f.close()` / 调用方 `zf.close()` | — | — | 调用方 ZipFile 形态下 ✓ | ✓ | 随调用方 ZipFile 规则 |
| 组件越权 `material.root.close()`（root 为共享 L1/L3） | — | ✓ | ✓ **共享根被关 → 其余成员全部不可读** | 视形态 | ✓/延迟 |

---

## 4. 针对题设时序的判定

### 4.1 安全链路的引用计数时间线（实测 E1 摘录）

夹具：`upload.zip` 含 `README.txt`、`materials/intro.txt`、`packs/alpha.zip`（内含 `doc1.txt/doc2.txt/sub/deep.txt`）、`packs/beta.zip`、`other/keep.txt`；外层与子归档均用 DEFLATE 写入。以下输出直接来自对工作区 zipp 的实测：

```text
outer.root = FastLookup; _filePassed=0; fp=BufferedReader; _fileRefCnt=1
fds on upload.zip after Path(...name): [3]

after read_text(): outer _fileRefCnt=1, fp is not None=True
bare open('rb').read() returned 14 bytes; stream.closed=False; outer _fileRefCnt=2
after stream.close(): stream.closed=True; outer _fileRefCnt=1

after (outer/'packs/alpha.zip').read_bytes(): outer _fileRefCnt=1

inner.root = FastLookup; _filePassed=1; fp=BytesIO
preview text stream after read(): closed=False; wrapper.buffer.closed=False; inner _fileRefCnt=2
after preview close(): wrapper.closed=True; buffer.closed=True; inner _fileRefCnt=1
preview close releases only the inner member lease; inner root stays open
outer still healthy after preview: _fileRefCnt=1
nested alpha materials imported: ['doc1.txt', 'doc2.txt', 'sub/deep.txt']
inner.root.close() -> inner.root.fp=None
second nested archive readable after first preview/close
outer.root.close() -> outer.root.fp=None
fds on upload.zip after outer close: []
post-close read raises ValueError: Attempt to use ZIP archive that was already closed
```

把题设时序套上去：

1. 接入层按名称建 `outer = zipp.Path("upload.zip")`：L1 建立，持有 1 个 fd、基线租约 1；
2. 导入循环读普通成员与 `packs/alpha.zip`：每次 `read_*` 的 `with` 把 L2 租约还回 1；
3. 编排器用子归档字节建 `inner`（L3）；
4. **预览读 `doc2.txt`：`open('r')` 使 inner 租约 1→2，`read()` 返回但流未关；预览调用自己的 `close()`（或 `with` 退出）→ L4/L`_SharedFile` 关闭，租约 2→1，`inner.root.fp` 仍在；**
5. 预览结束。同一子归档继续导入 `doc1.txt`、`sub/deep.txt`（实测全部成功）；
6. 编排器关闭 `inner.root`（L3 释放），再处理 `packs/beta.zip`；
7. 外层循环继续 `other/keep.txt` 等剩余成员（实测成功）；
8. 整个导入结束，接入层 `outer.root.close()`，fd 归零。

### 4.2 为什么预览关闭不会"连坐"外层

原因有三层，缺一不可：

1. **对象不同**：预览关闭的是 L4 `ZipExtFile`/`TextIOWrapper`，不是 L3 `ZipFile`，更不是 L1；
2. **关闭链有租约边界**：成员流关闭只回调 `_fpclose` 把 `_fileRefCnt` 减 1；只有计数归零且 `_filePassed=0` 才关底层 fp（`zipfile/__init__.py:2071-2074`）。归档根自身的基线租约（构造时置 1）始终在；
3. **共享 fp 的定位被 `_SharedFile` 隔离**：每个成员流有自己的 `_pos`，读取前在共享锁内 `seek(self._pos)`（`zipfile/__init__.py:810-822`），所以一个成员流的关闭/定位不会破坏其他成员流与归档根后续读取的位置状态。

库契约测试 `test_read_does_not_close` 从行为侧锁定了第 1、2 点：zipp 的读取路径从不替属主关闭 `ZipFile`。

### 4.3 什么情况下关闭预览会中断其余材料（实测 E3）

唯一的中断路径是**关闭动作越过了预览的作用域、命中了共享根或共享传输句柄**：

```text
p6 = zipp.Path(str(outer_path))
(p6 / "README.txt").read_text()          # 预览前的正常读取
p6.root.close()                          # 错误：预览/组件关闭了它不拥有的共享外层 root
(p6 / "other/keep.txt").read_text()
# -> ValueError: Attempt to use ZIP archive that was already closed
```

`ZipFile.open` 开头检查 `if not self.fp: raise ValueError("Attempt to use ZIP archive that was already closed")`（`zipfile/__init__.py:1603-1605`），而 `close()` 会把 `self.fp` 置 `None`。由于所有子 Path 共享同一 root，一次 `root.close()` 会让该归档上**所有**后续成员读取（外层循环、其他子归档复用的入口）全部失败。对照实验（E3 后半）证明只关成员流时 `p6b.root.fp is not None`，`other/keep.txt` 照常读出。

其他会导致中断的越权/误配：

- 借用形态下接入层或预览关闭了调用方的 `f`（调用方可能还要重试、写日志、或由框架继续使用该临时文件）；
- 两个入口共享同一个 `ZipFile`/file-like，一方在作用域结束时关闭了它，另一方仍在用；
- 把内层 `ZipFile` 直接建在外层成员流上（E5），虽然在本环境的可寻址 DEFLATE 夹具中恰好能工作且 `inner.close()` 不会关掉外层成员流（`_filePassed=1`），但两层的解压状态、缓冲与位置被耦合成一条链，遇到不可 seek 的流、加密、数据描述符或并发交错时行为脆弱——**不能作为所有权边界**（详见第 8 节）。

### 4.4 两种接入形态的归属对照（实测 E2 / E2b / E4）

**形态 A：按归档名称创建入口（题设"直接按归档名称创建入口"）**

```text
outer.root = FastLookup; _filePassed=0; fp=BufferedReader
fds on upload.zip after Path(...name): [3]
...
outer.root.close() -> outer.root.fp=None
fds on upload.zip after outer close: []
```

→ 接入层是归档（含 OS fd）的唯一所有者，必须在导入结束时关闭；这是最容易写出确定性清理的形态。子归档若先落盘再按名称建入口（E4），规则相同：`ip.root._filePassed==0`，预览读一份并关流后其余材料可读，`ip.root.close()` 后 `fds == []`。

**形态 B：借用调用方传来的文件对象（题设"借用调用方传来的文件对象"）**

```text
p2.root is new wrapper=True; z2.fp is caller_f=True; _filePassed=1
...
after p2.root.close(): caller_f.closed=False; z2.fp=None
SpooledTemporaryFile ... after p3.root.close(): spool.closed=False
BytesIO.closed after ZipFile.close(): False
```

→ 接入层可以（且应当）关闭 zipp 为这次包装新建的 `path.root`，但**底层 `f` 的关闭权在调用方/上传框架**。典型 Web 栈里上传句柄常是 `SpooledTemporaryFile`（超过阈值落盘）或框架管理的临时文件，其生命周期绑定请求，由框架在响应后清理；接入层若贸然 `f.close()`，可能干扰框架的清理/重试，也违背"借用"语义。

**形态 B'：借用调用方已建好的 `ZipFile`（同一套 API 的第三种常见接法）**

```text
Path(zf).root is zf: True; mutated class -> FastLookup
for _ in range(2): zipp.Path(zf_caller, "README.txt").read_text()  # 成功
after reads: zf_caller.fp is not None=True; refcnt=1
```

→ `path.root` 与调用方对象同一，接入层连 `path.root.close()` 都不应调用；清理由调用方的 `with` 负责。判断口诀：**"传入的是名称/裸文件对象 → zipp 给你一个新 root，你关 root；传入的是 `ZipFile` → root 就是对方的，别关。"**

---

## 5. "读取方法已经返回"为什么不能作为资源关闭的依据

### 5.1 三种"返回"各自到底关闭了什么

| 写法 | 调用返回后流是否关闭 | 谁被关闭 | 实测 |
|---|---|---|---|
| `data = stream.read()`（`stream = path.open('rb')`） | **否** | 无 | `stream.closed=False`，`root._fileRefCnt=2`（E1/E4/E6） |
| `with path.open('rb') as s: data = s.read()` | 是（with 退出） | 本次 `ZipExtFile` → `_SharedFile` 租约 | refcnt 回到基线 |
| `data = path.read_bytes()` | 是（helper 内部 with） | 本次二进制成员流 | E1：读子归档成员后 outer refcnt=1 |
| `text = path.read_text(...)` | 是（helper 内部 with，含 TextIOWrapper） | 本次文本流及其 buffer | E1：preview `read()` 后 `closed=False`，`close()` 后双关 |
| `list(path.iterdir())` / `root.namelist()` | 不涉及成员流 | 无（目录信息在 `ZipFile.__init__` 的 `_RealGetContents` 中已读入） | — |

关键区分：**`read()` 是"读数据"的方法，不是"关闭"的方法；`read_bytes()/read_text()` 是"读并关闭本次流"的便捷封装，但它们的关闭范围被 `with` 严格限定在这一次打开的成员流上。** 任何一种读取返回，都不意味着 `root`（L1/L3）、`root.fp`、调用方 `f`（L0）、其他成员流或兄弟/子归档入口已关闭。

### 5.2 引用计数与 GC 的兜底性质

标准库用 `_fileRefCnt` 把"ZipFile 自身"和"每个在途成员流"的租约分开（`zipfile/__init__.py:1358, 1628, 2071-2074`）。E6 观测到：持有未关闭流时计数为 2；`del s8; gc.collect()` 后计数回到 1——这是成员流对象被回收时其终结/关闭链释放了租约。但这不能替代显式关闭：

- `ZipExtFile` 自身没有 `__del__`（本环境核实 `'__del__' in ZipExtFile.__dict__` 为 False），回收依赖底层 IO 基类的终结行为，时机不确定；
- `ZipFile.__del__` 会调 `close()`（`zipfile/__init__.py:1951-1953`，注释原文 "Call the close() method in case the user forgot."），但 `_SharedFile` 的关闭回调是绑定方法、反向持有 `ZipFile`，在途成员流会延长根对象生命周期；在 PyPy 等实现上 GC 时机更不可控；
- 未关闭的成员流会持有解压缓冲、`_SharedFile` 与锁，名称模式下还可能让底层 fp 的最终关闭被延迟到最后一个租约释放；
- 仓库 `pytest.ini` 的 `filterwarnings` 特意保留 `default::ResourceWarning`，说明泄漏的文件句柄在本项目视角下是应当被暴露的问题，而不是靠 GC 吞掉。

### 5.3 可操作的"已关闭"判据

不要用"方法返回了"判断，改用对象状态/句柄观测：

- 成员流：`stream.closed`（文本流还要看 `stream.buffer.closed`）；
- 归档根：`path.root.fp is None` 表示已 `close()`（注意 `close()` 后 `fp` 被置 None）；
- 租约：`path.root._fileRefCnt` 在所有成员流关闭后应回到 1（私有实现细节，仅用于测试/诊断）；
- OS fd：Linux 下比对 `/proc/self/fd` 中指向归档路径的 fd 数（本报告 E1/E4/E7 即用此法验证归零）；
- 行为探针：关闭后的 root 再 `open()` 会抛 `ValueError: Attempt to use ZIP archive that was already closed`；
- 测试/CI 中把 `ResourceWarning` 当作泄漏信号。

---

## 6. 推荐的持有与关闭约定

约定的目标是让"每个资源都有唯一的、在词法作用域内可见的属主"，并且让关闭动作与构造方式一一对应。第 7 节 E7 已用下述结构的等价实现跑通全链路。

### 6.1 接入层：用一个编码所有权的入口上下文统一两种接法

```python
import contextlib
import zipfile
import zipp


@contextlib.contextmanager
def archive_entry(source):
    """
    批量导入的唯一归档入口。

    source 支持三种形态，所有权规则不同：
      1. str / os.PathLike：按名称创建入口。zipp 新建 ZipFile 并打开 OS 文件
         （_filePassed=0）；退出时关闭 path.root，释放 fd。
      2. 裸 file-like（open() 文件、SpooledTemporaryFile、BytesIO 等）：
         zipp 新建 ZipFile 包装（_filePassed=1）；退出时关闭包装 root，
         但绝不关闭 source —— 底层文件对象归调用方/上传框架。
      3. zipfile.ZipFile：path.root is source（zipp 就地改类）；
         本上下文不关闭它，归调用方的 with 管理。
    """
    path = zipp.Path(source)
    root_owned_here = not isinstance(source, zipfile.ZipFile)
    try:
        yield path
    finally:
        if root_owned_here:
            path.root.close()
```

调用侧对应两种题设形态：

```python
# ① 按归档名称：接入层全权负责
with archive_entry("/uploads/batch.zip") as outer:
    import_members(outer, preview)
# 退出 with 时 outer.root 已关闭、fd 已释放

# ② 借用调用方文件对象：接入层关包装 root，调用方关 f
f = request.upload_file          # 框架给的文件对象（可能是 SpooledTemporaryFile）
try:
    with archive_entry(f) as outer:
        import_members(outer, preview)
finally:
    f.close()                    # 或交由上传框架在请求结束时清理
```

若调用方传入的是 `ZipFile`，则在调用方边界用 `with`：

```python
with zipfile.ZipFile(caller_file_or_path) as zf:
    with archive_entry(zf) as outer:   # archive_entry 识别为借用，不会 close(zf)
        import_members(outer, preview)
```

### 6.2 导入编排：外层 root 贯穿全程，每个子归档一个内层作用域

```python
def import_members(outer: zipp.Path, preview) -> list[tuple[str, bytes]]:
    records = []
    for name in outer.root.namelist():          # 权威成员清单（含 zipp 补的隐含目录）
        if name.endswith("/"):
            continue
        member = zipp.Path(outer.root, name)   # 与 outer 共享同一个 root，不产生新资源

        if not name.lower().endswith(".zip"):
            records.append((name, member.read_bytes()))   # L2 成员流由 with 关闭
            continue

        nested_bytes = member.read_bytes()     # 先物化子归档字节；外层 L2 在此关闭
        inner = zipp.Path(io.BytesIO(nested_bytes))       # L3：独立内层归档
        try:
            for inner_name in inner.root.namelist():
                if inner_name.endswith("/"):
                    continue
                material = zipp.Path(inner.root, inner_name)
                preview(material)              # 预览只关闭它自己的 L4 流
                records.append((f"{name}!{inner_name}", material.read_bytes()))
        finally:
            inner.root.close()                  # 创建者关闭 L3：该子归档作用域结束即释放
    return records
    # 外层 L1 不在此关闭——由 6.1 的 archive_entry 最外层 finally 关闭
```

要点：

- **外层入口的生命周期 = 整个批量导入**，包括所有预览；不要在第一个预览返回后关闭外层；
- **内层入口按子归档开、按子归档关**（`try/finally`），避免 N 个子归档的缓冲/句柄累积；
- 物化用 `member.read_bytes()`（返回解压后的完整子归档字节），不要把 `member.open()` 的流直接传给 `zipp.Path`/`ZipFile`；
- 若子归档很大、不宜整包进内存，改为把成员流复制到独立临时文件后按名称建入口，并在 `finally` 中 `inner.root.close()` + 删除临时文件（见 6.4）。

### 6.3 预览组件的契约：只关自己打开的流

```python
def preview(material: zipp.Path) -> bytes:
    # 正确：with 管理本次成员流；关闭动作止于 L4
    with material.open("rb") as stream:
        return render_preview(stream.read())

# 预览若需要文本：with material.open("r", encoding="utf-8") as stream: ...
# 严禁：material.root.close() / material.root 的任何关闭 —— root 归导入编排器
```

如果预览在架构上只拿到子归档字节、需要自建入口，则入口与关闭都封装在预览内部：

```python
def preview_nested_archive(nested_bytes: bytes) -> bytes:
    inner = zipp.Path(io.BytesIO(nested_bytes))
    try:
        first = next(n for n in inner.root.namelist() if not n.endswith("/"))
        with zipp.Path(inner.root, first).open("rb") as stream:
            return render_preview(stream.read())
    finally:
        inner.root.close()        # 预览自建的 L3，预览自己释放
```

### 6.4 大子归档的落盘变体

```python
import tempfile, pathlib, shutil

def open_nested_on_disk(member: zipp.Path):
    tmp = tempfile.NamedTemporaryFile(suffix=".zip", delete=False)
    try:
        with member.open("rb") as src, tmp as dst:
            shutil.copyfileobj(src, dst)
        tmp.close()
        inner = zipp.Path(tmp.name)          # 名称入口：_filePassed=0，拥有 fd
        return inner, pathlib.Path(tmp.name)
    except BaseException:
        tmp.close(); pathlib.Path(tmp.name).unlink(missing_ok=True); raise

# 调用方：
inner, tmp_path = open_nested_on_disk(member)
try:
    ...  # 预览/导入；预览仍只关成员流
finally:
    inner.root.close()
    tmp_path.unlink(missing_ok=True)         # fd 随 root.close 释放后删文件
```

### 6.5 落地检查清单（可直接用于评审/CI）

1. 接入层入口只有一个构造点，且显式区分"名称 / 裸 file-like / `ZipFile`"三种来源并选择对应关闭策略（6.1）；
2. 全链路所有 `Path.open(...)` 的结果都在 `with` 中使用或被显式 `close()`；grep 审查 `= .*\.open(` 后无 close/with 的写法；
3. 预览组件及任何下游组件不得出现对传入 `Path` 的 `.root.close()`、`.root` 上下文退出；root 关闭只出现在入口/编排器的 `finally`；
4. 每个子归档内层入口都有配对的 `inner.root.close()`（或 `contextlib.closing`），作用域不跨越该子归档处理；
5. 外层归档在"全部成员 + 全部预览"完成后的最外层 `finally` 关闭；借用调用方 `ZipFile` 时接入层不关闭；
6. 不在外层成员流上直接构造内层 `ZipFile`；嵌套归档一律经字节物化或独立临时文件；
7. 增加嵌套回归测试（夹具可直接采用第 7 节结构）：预览关闭后断言同子归档其余成员与外层其余成员可读；断言名称形态 `root.close()` 后 `/proc/self/fd` 无残留、借用 file 形态 `f.closed is False`；
8. CI 中开启 `ResourceWarning` 为错误或至少收集告警；监控日志中的 `Attempt to use ZIP archive that was already closed`。

---

## 7. 实测复现（对本仓库源码）

### 7.1 方法

在工作区之外的独立目录 `/tmp/zipp-ownership/` 建立脚本与夹具（脚本 `script/repro.py`，完整转录 `transcript.txt`），以 `python3 -I` 运行并在脚本内 `sys.path.insert(0, 工作区)` 导入**未修改的**工作区 zipp；夹具由脚本自行生成（外层 `upload.zip` 含普通成员与两个 DEFLATE 子归档，子归档内含多级目录材料）。脚本对每条语义同时打印状态并断言，最终 `All ownership semantics experiments passed.`（转录中 66 条 `ASSERT ok`、0 条 `ASSERT FAIL`）。仓库基线测试用临时 venv（`--system-site-packages` 加装 `jaraco.itertools`、`jaraco.functools` 等测试依赖）运行：`/tmp/zipp-venv/bin/python -m pytest tests/ -q` → **56 passed, 2 skipped**；`-k read_does_not_close` → **1 passed**。

### 7.2 关键转录（按论题挑选）

**E1 名称入口 + 完整安全嵌套链 + 引用计数：**

```text
outer.root = FastLookup; _filePassed=0; fp=BufferedReader; _fileRefCnt=1
fds on upload.zip after Path(...name): [3]
after read_text(): outer _fileRefCnt=1, fp is not None=True
bare open('rb').read() returned 14 bytes; stream.closed=False; outer _fileRefCnt=2
after stream.close(): stream.closed=True; outer _fileRefCnt=1
after (outer/'packs/alpha.zip').read_bytes(): outer _fileRefCnt=1
inner.root = FastLookup; _filePassed=1; fp=BytesIO
preview text stream after read(): closed=False; wrapper.buffer.closed=False; inner _fileRefCnt=2
after preview close(): wrapper.closed=True; buffer.closed=True; inner _fileRefCnt=1
outer still healthy after preview: _fileRefCnt=1
nested alpha materials imported: ['doc1.txt', 'doc2.txt', 'sub/deep.txt']
inner.root.close() -> inner.root.fp=None
outer.root.close() -> outer.root.fp=None
fds on upload.zip after outer close: []
post-close read raises ValueError: Attempt to use ZIP archive that was already closed
```

**E2 借用调用方文件对象（两层责任分离）：**

```text
p2.root is new wrapper=True; z2.fp is caller_f=True; _filePassed=1
after p2.root.close(): caller_f.closed=False; z2.fp=None
after p3.root.close(): spool.closed=False
BytesIO.closed after ZipFile.close(): False
```

**E2b 借用调用方 ZipFile（同一对象、zipp 不关闭）：**

```text
Path(zf).root is zf: True; mutated class -> FastLookup
after reads: zf_caller.fp is not None=True; refcnt=1
zipp.Path exposes close(): False | __enter__: False
```

**E3 越权关闭共享根的故障：**

```text
outer import's next member read -> ValueError: Attempt to use ZIP archive that was already closed
对照：member stream closed; p6b.root.fp is not None=True
      remaining materials unaffected by member-close
```

**E4 子归档按名称落盘入口：** 打开时 `fds=[3]`；预览 `read(7)` 后流 `closed? False`，显式关闭后 `ip.root._fileRefCnt==1`；`ip.root.close()` 后 `fds=[]`。

**E5 共享外层成员流的纠缠反模式（观测，非推荐）：** 内层 `ZipFile(outer_member_stream)` 在本夹具下能列出并读出全部内层成员；`bad_inner.close()` 后外层成员流 `closed? False`（`_filePassed=1`），外层仍可读 `other/keep.txt`。这说明该写法**在特定可寻址条件下不会立即崩**，但它把两层生命周期绑在一起，第 8 节列出其风险。

**E7 参考链路端到端（编排器 + 预览，含自包含预览变体）：**

```text
imported keys: ['README.txt', 'materials/intro.txt', 'other/keep.txt',
  'packs/alpha.zip!doc1.txt', 'packs/alpha.zip!doc2.txt',
  'packs/alpha.zip!sub/deep.txt', 'packs/beta.zip!b1.txt',
  'packs/beta.zip!b2/inside.txt']
event order:
    preview:closed-member-stream:doc1.txt
    import:closed-inner-root:packs/alpha.zip
    preview:closed-member-stream:doc1.txt
    preview:self-contained-read:packs/alpha.zip
    preview:closed-own-inner-root:packs/alpha.zip
    preview:closed-member-stream:b1.txt
    import:closed-inner-root:packs/beta.zip
    ... (beta 同构)
    access:closed-outer-root
fds on upload.zip after full import: []
reference chain works over borrowed caller file object
borrowed caller file object still open after import (caller releases)
```

### 7.3 最小可复现片段（不依赖本报告的脚本）

```python
import io, os, tempfile, zipfile
import zipp

d = tempfile.mkdtemp()
outer_path = os.path.join(d, "upload.zip")
inner_buf = io.BytesIO()
with zipfile.ZipFile(inner_buf, "w") as z:
    z.writestr("doc1.txt", b"one")
    z.writestr("doc2.txt", b"two")
with zipfile.ZipFile(outer_path, "w") as z:
    z.writestr("packs/a.zip", inner_buf.getvalue())
    z.writestr("other.txt", b"outer-other")

# 名称入口：接入层拥有 outer.root
outer = zipp.Path(outer_path)
nested = zipp.Path(io.BytesIO((outer / "packs/a.zip").read_bytes()))

# 预览：读一份材料并关闭自己的读取流
with (nested / "doc1.txt").open("rb") as s:
    assert s.read() == b"one"
assert s.closed and nested.root.fp is not None

# 关闭一份预览后，同一子归档其余材料与外层其余成员都不受影响
assert (nested / "doc2.txt").read_bytes() == b"two"
assert (outer / "other.txt").read_bytes() == b"outer-other"

nested.root.close()     # 子归档入口由创建者关闭
outer.root.close()      # 导入结束：外层归档由名称入口创建者释放
print("nested chain OK; outer fp:", outer.root.fp)   # None
```

借用文件对象形态只需把 `outer = zipp.Path(outer_path)` 换成：

```python
f = open(outer_path, "rb")
outer = zipp.Path(f)
# ... 同样的读取与预览 ...
outer.root.close()
assert f.closed is False     # 调用方仍持有并负责关闭 f
f.close()
```

---

## 8. 反模式与故障形态汇总

| # | 反模式 | 后果 | 实测/依据 | 正确做法 |
|---|---|---|---|---|
| 1 | 预览/组件对共享材料路径调 `material.root.close()` | 共享外层或内层 root 被关，后续全部成员读取抛 `ValueError: already closed`，批量导入中断 | E3；`zipfile/__init__.py:1603-1605` | 预览只 `with material.open(...)`；root 归入口创建者 |
| 2 | `s = path.open('rb'); s.read()` 后不关闭 | 成员流与 `_SharedFile` 租约泄漏（refcnt 偏高）、缓冲/锁滞留、`ResourceWarning`；名称形态下 fp 关闭被延后 | E1（refcnt=2、`closed=False`）、E6；`pytest.ini` 保留 ResourceWarning | 一律 `with` 或显式 `close()` |
| 3 | 名称入口建了 `zipp.Path(name)` 但导入结束不关 `root` | OS fd 与 central directory 相关资源依赖 GC/`__del__` 不确定释放；长进程批量导入累积 fd | E1/E4 证明显式关闭后 fd 归零；`ZipFile.__del__` 仅兜底 | 最外层 `try/finally: outer.root.close()` |
| 4 | 借用调用方裸文件对象时，接入层关闭底层 `f` | 破坏调用方/框架对上传句柄的后续使用与清理；可能引发 "file already closed" | E2：`ZipFile._fpclose` 对 `_filePassed=1` 不关 f | 只关 `path.root` 包装；`f` 由调用方关 |
| 5 | 借用调用方 `ZipFile` 时接入层调 `path.root.close()` | 提前关掉调用方的归档（`path.root is zf`），调用方 `with` 退出时二次关闭（`close()` 对 `fp is None` 幂等返回，但期间其他使用者已失败） | E2b；`zipp/__init__.py:157-159` | 识别 `isinstance(source, zipfile.ZipFile)`，不关闭 |
| 6 | 内层 `ZipFile` 直接包外层成员流 `ZipExtFile` | 两层解压状态/位置/缓冲耦合；不可 seek、加密、数据描述符或交错时序下可能读错/抛错；关闭责任含糊 | E5：可寻址夹具下碰巧可用但生命周期纠缠 | `member.read_bytes()` 物化后包 `BytesIO`，或复制到独立临时文件按名称开 |
| 7 | 每个子归档建内层入口但不在作用域结束关闭 | 多个内层 `BytesIO`/临时 fd 与解压缓冲同时存活；大批量导入内存/fd 压力 | 第 3 节表；E7 事件顺序验证配对关闭 | 子归档级 `try/finally inner.root.close()` |
| 8 | 把"读取方法已返回"当作归档已关闭，据此提前释放/复用 | 在仍需处理其他成员时关闭或误判资源状态，导致中断或泄漏 | 第 5 节；题设明令禁止 | 按属主与 `closed/fp/refcnt/fd` 判据管理 |
| 9 | 两个 `zipp.Path`/`ZipFile` 共享同一个调用方 file-like 且各自关闭策略不一 | 共享 fp 位置与锁跨实例（每 ZipFile 一把锁），交错读取可能串位；一方关闭后另一方失败 | `_SharedFile` 锁属于各 ZipFile（`zipfile/__init__.py:1629`） | 同一底层文件只建一个归档入口，子路径共享该 root；需要独立入口就给独立字节/文件 |
| 10 | 依赖 `ZipFile.__del__`/GC 释放归档 | PyPy 等实现回收时机不确定；在途流经绑定回调保活 root | `zipfile/__init__.py:1951-1953`；E6 | 显式 `with`/`close`，GC 仅作兜底 |

---

## 9. 对本仓库（zipp 与 CPython 同步）的含义

- 本报告是**分析与约定**，未修改 `zipp/` 或 `tests/` 下任何文件（符合 `(meta)/agents/stdlib.md` 关于两树同步的约束；验证仅使用 `/tmp` 下的独立脚本与未修改的工作区代码）。题设问题在当前库 API 下不需要改库即可形成正确的所有权方案：**`Path` 是共享视图，资源句柄是 `path.root`，关闭责任按 `make` 的三种入口分支分配给创建者。**
- `zipp.Path` 不提供 `close()`/上下文管理器是与 CPython `zipfile.Path` 一致的形态（Python 3.12.3 标准库 `zipfile._path.Path` 同样无 `close`）。这一设计本身是合理的：一个 `Path` 可能是共享 root 上的任意 `at` 视图，给单个子路径加 `close()` 语义上无法决定该关 root 还是只关某次流；而 `make` 还可能就地变异并共享调用方的 `ZipFile`，库无法假定 root 归 Path 所有。
- 若未来上游考虑给 `Path` 增加 `close()`/`__enter__/__exit__`（或在文档中补充资源生命周期章节），必须同时处理两个所有权前提：(a) 多个子 Path 共享同一 root，重复关闭需幂等（`ZipFile.close` 对 `fp is None` 已幂等）；(b) 借用 `ZipFile` 分支下 root 归调用方，Path 的关闭不能越权——更稳妥的方向或许是文档/类型层面引导用户使用 `with path.root:` 或接入层封装，而非让 `Path` 直接拥有关闭语义。任何此类改动都需按开发方法论同步 CPython 树并补 `test_read_does_not_close` 同类的所有权回归测试。
- 对应用团队（批量导入服务）而言，真正需要落地的是第 6 节的**接入层入口封装 + 编排器作用域 + 预览组件契约 + 嵌套回归测试**；库的行为（读取不关闭共享归档、成员流关闭只还租约、`_filePassed` 决定底层文件归属）为这套约定提供了可验证的保证。

---

## 10. 依据索引

**工作区 zipp（`/srv/fb2/morning2011/0263-zipp-5-b27785e2/`，提交 `dc7de0b`，v4.1.2）：**

- `zipp/__init__.py:100-169` — `CompleteDirs`（`ZipFile` 子类）；`:145-159` `CompleteDirs.make` 三分支所有权决策（`CompleteDirs` 原样返回 / 非 ZipFile 新建 `cls(source)` / 借用 ZipFile 就地改类）；`:162-169` `inject`。
- `zipp/__init__.py:172-190` — `FastLookup`（缓存 namelist/名称集，不改关闭语义）。
- `zipp/__init__.py:198-314` — `Path` 类与 `__init__`（`:303-314`，含"existing ZipFile will be mutated"所有权提示文档）。
- `zipp/__init__.py:328-346` — `Path.open`（二进制返回 `root.open` 的 `ZipExtFile`；文本包 `TextIOWrapper`）。
- `zipp/__init__.py:371-378` — `read_text`/`read_bytes` 内部 `with self.open(...)`（成员流确定性关闭的边界）。
- `zipp/__init__.py:383-399` — `_next`/`iterdir`：子 Path 共享 `self.root`。
- `zipp/__init__.py:412-422` — `glob`/`rglob`（仅在单一归档名空间内匹配，不穿透子归档）。
- `tests/test_path.py:333-338` — `test_read_does_not_close`（读取不关闭借用 ZipFile 的契约测试，本环境通过）。
- `tests/test_path.py:265-272, 377-386, 600-620` — 测试中显式 `root.root.close()` 的释放惯例；`:80-88` `zipfile_ondisk` 夹具。
- `pytest.ini` — `--doctest-modules` 与 `filterwarnings` 中 `default::ResourceWarning`。
- `NEWS.rst:1` — 当前版本 v4.1.2。

**Python 3.12.3 标准库 `zipfile`（`/usr/lib/python3.12/zipfile/__init__.py`，zipp 运行时委托对象）：**

- `:1308-1361` — `ZipFile.__init__`：名称分支 `_filePassed=0` + `io.open`（`:1340-1347`）；file-like 分支 `_filePassed=1; self.fp=file`（`:1354-1357`）；`_fileRefCnt=1`（`:1358`）。
- `:1583-1680` — `ZipFile.open`：已关闭检查（`:1603-1605`）；读分支 `_fileRefCnt += 1`（`:1628`）；构造 `_SharedFile`（`:1629-1631`）；返回 `ZipExtFile(..., True)`（`:1680`）。
- `:795-833` — `_SharedFile`：每流独立位置、共享锁定位读取；`close()` 回调 `_fpclose`（`:828-833`）。
- `:855-…` / `:1114-1119` — `ZipExtFile` 与 `close()`（`_close_fileobj=True` 时关闭 `_SharedFile`）。
- `:1951-1953` — `ZipFile.__del__` 兜底调 `close()`。
- `:1955-1980` — `ZipFile.close`：幂等（`fp is None` 返回）、置 `self.fp=None`、`_fpclose(fp)`。
- `:2071-2074` — `_fpclose`：引用计数递减，仅归零且 `not _filePassed` 时 `fp.close()`（底层文件归属的最终判据）。
- `/usr/lib/python3.12/zipfile/_path/__init__.py` — 标准库自带 `zipfile.Path`（同样无 `close`，与 zipp 同形态的上游对应物）。

**实测产物（工作区外）：** `/tmp/zipp-ownership/script/repro.py`（7 组实验、66 项断言）与 `/tmp/zipp-ownership/transcript.txt`（完整转录）；仓库测试基线 `pytest tests/ -q` → 56 passed, 2 skipped。
