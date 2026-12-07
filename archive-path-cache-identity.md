# 归档路径（zipp Path）作为读取缓存键的身份边界与缓存建议

> 面向“材料接口”的缓存设计评审。结论先行：**`zipp.Path` 的显示路径只能代表“某个归档文件内某个成员的位置坐标”，不能代表材料的业务版本；直接以路径（无论 `str(Path)` 还是 `Path` 对象本身）作为读取缓存的唯一键，无法同时满足“多请求共享可复用内容”和“同名包替换后不交付旧材料”。缓存键必须在路径坐标之外加入归档代际（内容指纹 / 打开代际 / 导入发布版本），并由导入发布事件驱动缓存生命周期。**

- 评审对象：`zipp.Path`（本仓库 `zipp/__init__.py`，与 CPython `zipfile.Path` 同源）被材料接口用作读取缓存键的设想
- 场景约束：同一个归档会被多个请求打开；归档内容会在导入期间更新（同名包替换）
- 验证方式：在本工作区直接导入 `zipp`（Python 3.12.3），用自建 zip 归档复现全部关键语义，证据见[第 7 节](#7-实测证据)

---

## 1. 先区分三种“zipp 路径键”

“以 zipp 路径为键”在实现上可能指三种完全不同的东西，它们的身份范围差别很大。

### 1.1 显示字符串：`str(path)` —— 位置坐标

`zipp.Path.__str__`（[`zipp/__init__.py:427`](zipp/__init__.py#L427-L429)）：

```python
def __str__(self):
    root = none_as(self.root.filename, ':zipfile:')
    return posixpath.join(root, self.at) if self.at else root
```

输出形如：

```
/srv/.../materials/pkg.zip/materials/data.json
```

它由两部分拼成：**归档文件被传给 `ZipFile` 时的文件名字符串**（`root.filename`）+ **归档内成员名 `at`**。注意：

- `root.filename` 就是调用方传入的路径原样（标准库 `zipfile` 仅在 `ZipFile.__init__` 里做 `os.fspath`，不做 `resolve`/规范化，见 Python 3.12 `zipfile/__init__.py:1336-1341`）。传相对路径就保留相对形式，传绝对路径就是绝对形式。实测同一文件：
  - `zipp.Path("materials/pkg.zip") / "materials/data.json"` → `materials/pkg.zip/materials/data.json`
  - `zipp.Path("/tmp/.../materials/pkg.zip") / ...` → `/tmp/.../materials/pkg.zip/materials/data.json`

  两者字符串不相等，但 `os.path.realpath` 后指向同一文件。
- 内存归档（`io.BytesIO` 且未设 `filename`）的根名被替换为字面量 `:zipfile:`。实测两个内容不同的匿名内存归档，成员 `x` 的显示键**都是** `:zipfile:/x`，直接碰撞（内容分别是 `one` / `two`）。
- 给内存归档手工赋的 `zf.filename = "mem/pkg.zip"` 只是一个标签（文档 doctest 就这么做），不携带任何文件系统身份；两个不同字节的归档可以共用同一标签，显示键同样碰撞（实测内容 `three` / `four` 共用 `mem/pkg.zip/x`）。

因此，显示路径相等只说明“**坐标字符串相同**”，不说明归档字节相同、不说明是同一次导入的产物、更不说明业务版本相同。

### 1.2 `Path` 对象本身：`(root 句柄身份, at)`

`Path` 定义了相等性与哈希（[`zipp/__init__.py:316`](zipp/__init__.py#L316-L326)）：

```python
def __eq__(self, other):
    if self.__class__ is not other.__class__:
        return NotImplemented
    return (self.root, self.at) == (other.root, other.at)

def __hash__(self):
    return hash((self.root, self.at))
```

其中 `self.root` 是 `FastLookup`（`zipfile.ZipFile` 子类），由 `FastLookup.make`（[`zipp/__init__.py:145`](zipp/__init__.py#L145-L159)）产生：

- 传入**已有的 `ZipFile`/`CompleteDirs` 对象**时，直接复用并把它的 `__class__` 改成 `FastLookup`——多个 `Path` 共享同一个根句柄；
- 传入**文件名字符串/路径**时，每次都 `cls(source)` 新开一个 `ZipFile`。

而 `ZipFile` 没有定义 `__eq__`/`__hash__`，所以 `(self.root, self.at)` 里的根比较是**对象身份比较**（即“是不是同一个打开的归档句柄”）。实测：

| 构造方式 | `Path` 相等 | 哈希 |
|---|---|---|
| 两次独立 `zipp.Path(同一文件)`，各取成员 `m.json` | `False` | 不同（`0xb48071ff` vs `0xb00392bb`） |
| 同一根上 `root / "m.json"` 构造两次 | `True` | 相同 |
| `zipp.Path(pA.root, "m.json")`（复用根） | `True` | 相同 |

上游测试 `test_eq_hash`（[`tests/test_path.py:569`](tests/test_path.py#L569-L575)）断言 `zipfile.Path(alpharep) == zipfile.Path(alpharep)`，但它的 `alpharep` 是**同一个共享的 `ZipFile` fixture 对象**；该测试**没有**覆盖“两次独立打开同一路径”的相等性——而后者按上述语义并不相等。

另外，`__eq__` 要求 `self.__class__ is other.__class__`：`zipp.Path` 与标准库 `zipfile.Path`（或其子类）跨类比较返回 `NotImplemented`，不会按路径内容相等。本仓库的 overlay（[`zipp/compat/overlay.py:34`](zipp/compat/overlay.py#L34)）把 `zipfile.Path` 别名成 `zipp.Path`，但混用两套 `Path` 类的代码仍要小心。

所以 `Path` 对象键的身份范围是：**某一个打开的归档快照（一个 `ZipFile` 实例，其中央目录在打开时读入）＋ 一个成员名 `at`**。它比显示字符串多了“打开代际”的区分力，但这是**进程内句柄身份**，不是可跨请求、跨进程共享的业务身份。

### 1.3 `Path.filename`：拼出来的“伪文件系统路径”

[`Path.filename`](zipp/__init__.py#L368-L369) 返回 `pathlib.Path(self.root.filename).joinpath(self.at)`，把归档内成员名当成磁盘上的下级路径拼接。成员并不是真实文件系统条目，这个属性只是方便与 `pathlib` 生态对接；它继承了第 1.1 节全部的拼写/规范化问题，不能当缓存身份。

> 结论：材料接口若“直接以 zipp 路径为键”，无论取哪种形态，**键里都没有显式的内容/版本维度**。字符串形态覆盖“坐标”，对象形态额外绑定“本次打开句柄”，两者都不等价于“同一业务版本的材料”。

---

## 2. 显示路径相同与缓存命中是什么关系

缓存命中是“键查找相等”的直接结果，关键在于缓存实际用哪一层做键。

### 2.1 以 `str(path)`（或任何只由显示路径派生的键）为键

显示路径相同 ⇒ 键完全相同 ⇒ **必然命中**（前提是键的规范化一致）。这正是不同请求能够共享缓存的机制：请求 A 打开归档读到材料并写入 `cache[".../pkg.zip/materials/data.json"]`；请求 B 即使**重新打开了同一个归档**、拿到的是另一个 `Path` 根对象，只要 `str(path)` 相同，查找就落在同一个槽位。实测两个独立打开的 `Path` 的 `str` 相等，字符串键缓存对请求 B 直接命中并取回 A 的值。

但这条推理的边界必须讲清楚：

- 命中只证明“**以前有人用同一个坐标字符串读过**”，不证明“现在这个坐标里的字节与缓存值一致”。键的语义覆盖面只有位置坐标，没有版本。
- 反过来，显示路径不同也不代表材料不可复用：相对/绝对拼写不同（第 1.1 节）、符号链接别名与真实路径不同、硬链接路径不同（实测硬链接两路径 `(st_dev, st_ino)` 相同但显示字符串不同）、同一字节归档复制到另一目录（内容指纹相同），都会让字符串键白白miss，损失本可共享的内容。

### 2.2 以 `Path` 对象（或 `(root, at)`）为键

显示路径相同与命中之间没有充要关系：

- 多个请求**共享同一个根**（例如接口启动时打开一次归档、把 `zipp.Path` 根注入各请求，或所有子路径都由 `root / member`、`iterdir()`、`glob()` 派生——它们都走 [`Path._next`](zipp/__init__.py#L383-L384) 复用 `self.root`）时，相同 `at` 的 `Path` 相等、哈希相同，**可以命中**；
- 每个请求各自 `zipp.Path(archive_path)` 新开归档时，即使显示路径一字不差，根对象身份不同，**必然 miss**——缓存退化为“每个打开句柄一份”，无法在请求间复用；
- 若缓存还把 `Path` 放进 `lru_cache`/字典并长期持有，键会强引用 `Path → root → 打开的文件对象`，使旧归档代际和文件描述符随缓存条目一起存活。

### 2.3 关系小结

| 缓存键 | “显示路径相同”对命中的作用 | 跨请求共享的前提 |
|---|---|---|
| `str(Path)` | 显示相同即键相同，直接命中 | 无前提（但无版本防护，见第 3 节） |
| `Path` 对象 | 显示相同**不保证**命中；还要根身份相同 | 所有请求共享同一个 `ZipFile`/`Path` 根 |
| `Path.filename` | 同字符串键，且含 pathlib 规范化副作用 | 同 `str(Path)` |
| **坐标＋代际复合键（建议）** | 坐标相同且代际相同才命中 | 代际由内容/发布版本判定，与“谁打开的句柄”解耦 |

---

## 3. 归档内容变化后，原有键还指向同一业务版本吗

**不复用同一业务版本——只要键不含版本维度，路径键在归档被替换后保持不变，缓存会把旧版本材料继续交付给新请求。** 以下行为均在本仓库代码上实测。

### 3.1 标准更新方式：临时文件 + 原子 `os.replace`（同名包替换）

复现场景：`materials/pkg.zip` 内 `materials/data.json` 为业务版本 1；导入完成后把版本 2 的归档经同目录临时文件原子替换到同一路径。

1. 替换前，请求 A 独立打开归档并以字符串键缓存了 `{"version": 1}`。
2. 原子替换后：
   - 显示键不变：`str(p_old) == str(p_new)` 为 `True`；
   - 文件系统身份变化：`st_ino` 从 `7273310` 变为 `7273311`（`st_dev` 不变）；
   - 归档内容指纹变化：清单指纹 `fec09128e886022f`（v1）→ `70185e8b8563baaa`（v2）；
   - 替换前打开的旧 `Path`/`ZipFile` 仍读到 v1（Linux 下已打开的 fd 钉住旧 inode，且 `ZipFile` 在构造时 `_RealGetContents` 读入中央目录）；
   - 替换后新打开的 `zipp.Path` 读到 v2。
3. 此时新请求用同一个字符串键查缓存，取回的是 **`{"version": 1}`**——即“同名包替换后继续交付旧材料”，问题按设想完整复现。

这正是提示中两个目标相互拉扯的根源：**路径键的稳定性（便于共享）与内容版本的变化性（需要失效）作用在同一个不变的字符串上**。路径在替换前后打印出来完全一样，所以“按路径名称决定缓存生命周期”在原理上就无法区分两代材料。

以 `Path` 对象为键时，替换会产生新的根对象，新请求天然 miss 并读到 v2，看似避免了旧材料；但如第 2.2 节所述，它无法让独立打开的请求共享，且旧键会把旧代际根句柄钉在缓存里。更重要的是，一旦键在任何环节被序列化成字符串（跨进程缓存、日志归因、把 `str(path)` 传入 `lru_cache`），根身份这层保护就消失，回到第 3.1 节的陈旧交付。

### 3.2 危险更新方式：同路径原地截断重写

若导入直接以 `"w"`/截断方式重写同一文件（inode 不变），后果更差。实测把同一归档原地重写为更大内容后：

- inode 不变（`7273310`），`st_mtime_ns` 与大小变化（`112 → 8302` 字节）；
- 替换前打开的长生命周期 `ZipFile` 再读成员时抛出 `BadZipFile: Bad CRC-32 for file 'm.json'`——它持有的 v1 中央目录/偏移与重写后的布局不再匹配；
- 重新打开的 `ZipFile` 能正确读到新内容。

也就是说，原地更新会让并发或长生命周期读者看到撕裂/错位的归档（报错甚至错误数据）。导入流程必须使用**同目录临时文件 + `os.replace` 原子发布**，让读者要么看到完整旧版、要么看到完整新版；缓存的代际边界也应绑定这次发布。

### 3.3 部署别名切换：符号链接发布

常见的“版本目录 + `current.zip` 软链”部署：`current.zip -> releases/pkg-v1.zip` 时读到 v1（目标 inode `7273319`）；把软链重指向 `releases/pkg-v2.zip` 后，`str(zipp.Path("current.zip")/...)` **完全不变**，但 `os.stat`（跟随软链）得到的 `(dev, ino)` 变为 `7273320`，新打开读到 v2。路径键同样会把两代混为一谈；而 `(dev, ino)` / 内容指纹 / 发布版本可以区分。

### 3.4 业务版本到底由什么代表

路径文件名（`pkg.zip`、`current.zip`、打印出来的成员名）是**位置/命名**，不是版本。真正的业务版本应取自：

- 导入事务的发布版本号 / 归档内清单声明的版本（最贴近“业务版本”语义）；或
- 归档内容指纹（对“实际读到的字节”的版本代理，不依赖生产者守约）；或
- 打开句柄对应的文件代际（`fstat` 的 `(st_dev, st_ino, …)` 或注册表单调代际号）。

缓存键必须显式携带其中至少一个版本维度，并在发布时切换。

---

## 4. 这种键能代表多大范围的材料身份——判定

综合以上语义，对“直接以 zipp 路径为读取缓存键”的身份覆盖范围判定如下：

1. **`str(Path)` 能代表的最大身份范围 = 一个规范化程度未知的“归档文件路径 × 归档内成员名”坐标。** 它对“同一坐标的重复读取”稳定，因此适合做共享查找键；但它：
   - 不区分同路径下的不同归档代际（替换/导入更新后键不变）；
   - 不区分内存/匿名归档与手工标签（`:zipfile:`、伪造 `filename` 碰撞）；
   - 不合并同一物理文件的不同拼写/别名（相对/绝对、软链、硬链、bind mount）；
   - 不包含读取变体（二进制/文本编码、密码、格式转换版本）。
2. **`Path` 对象键把范围收窄到“单个打开的归档快照 × 成员名”**，能区分一次重新打开带来的新代际，但这是进程内句柄身份：跨请求各自打开时不共享，缓存会钉住句柄，且不能跨进程/序列化场景使用。
3. **两者都不能回答“缓存里的材料是不是当前业务版本”。** 这个问题只有在键中加入代际/内容身份、并让缓存生命周期跟随发布事件时才能成立。

换言之：路径适合做缓存键里的**定位轴（locator）**，不适合独自承担**生命周期轴（generation/version）**。

---

## 5. 缓存建议：定位轴 × 代际轴 × 读取变体的复合键，配共享代际注册表

目标是同时满足：

- **R1 共享**：多个请求打开同一当前归档时，复用同一份已读材料（高命中、去重）；
- **R2 正确失效**：同名包替换/导入发布后，任何请求都不会再拿到旧材料；
- **R3 生命周期不由打印名称决定**：路径只负责定位，缓存寿命由代际发布/内容校验驱动；
- **R4 安全与资源可控**：并发读安全、不泄漏 fd/句柄、缓存有界。

### 5.1 键结构

```python
CacheKey = (
    archive_locator,   # 规范化后的归档定位：str(Path(raw).resolve())；
                       # 若材料有稳定业务包 ID，也可用 (package_id, canonical_path)
    generation,        # 归档代际标识：发布版本号 / 清单内容指纹 / (dev, ino, mtime_ns, size)
    member_at,         # zipp Path.at，归档内成员名，如 "materials/data.json"
    read_variant,      # 影响缓存值的一切：("bytes",) 或 ("text", encoding, errors)
                       # 加密归档还要含 pwd 引用/标识；含材料格式转换时加 transform 版本
)
```

- 缓存值若存 `bytes`，`read_variant` 可省；若存解码后的 `str`，编码/错误处理必须入键，否则同一字节会被错误表示命中。
- 不要把 `Path` 对象本身放进跨边界缓存键；在进程内部可以用 `(generation_id, at)` 替代它，语义等价于“同一共享根上的 `Path` 相等性”，但可序列化、可统计、可按代际批量失效。

### 5.2 `generation` 的三种来源（按可信度/成本取舍，建议组合）

| 代际来源 | 如何计算 | 优点 | 弱点 |
|---|---|---|---|
| **导入发布版本（首选，若接口掌控导入）** | 导入事务在原子替换后调用 `registry.publish(path)`，分配单调代际 id | 失效精确、零哈希成本、与事务边界一致；可顺带做旧代际排空 | 要求所有写入方都走同一发布流程；多进程需共享发布通知或各自校验 |
| **ZIP 清单指纹（推荐的内容代理）** | 遍历 `zf.infolist()`，对 `(filename, CRC, file_size, compress_size)` 做 SHA-256 | 只依赖中央目录、不解压成员；任何成员内容/名称变化都会变；字节相同的副本/别名得到同一指纹（实测 v1/v2/v3 与同字节副本均符合） | CRC32 非抗碰撞（作版本判别足够，强保证可对整个归档文件算 SHA-256）；每次代际检查需读中央目录（打开 `ZipFile` 本就会读） |
| **文件系统 token（廉价轮询哨兵）** | `os.stat(canon)` 取 `(st_dev, st_ino, st_mtime_ns, st_size)`；更稳的是对打开句柄 `os.fstat(zf.fp.fileno())` | 成本极低；原子替换/软链切换必改 `(dev,ino)`（实测）；`fstat` 把 token 绑定到实际读取的 inode，消除 stat→open 的 TOCTOU | mtime 可能被保留或粒度粗（实测两代 mtime_ns 曾相同）；同尺寸同 mtime 的原地改写不可见；inode 复用；只能作快路径检测，命中变化后应再用指纹确认 |

推荐落地组合：**发布版本为权威生命周期信号，`(dev, ino)`/清单指纹作为不依赖写入方守约的校验兜底**。若材料接口不控制归档写入方，直接用“打开后计算清单指纹”作为 `generation`，或“stat token 变化 → 重开并比对指纹”。

### 5.3 共享归档根注册表（让跨请求共享成为可能）

`zipp.Path` 的对象相等性依赖同一根句柄；与其让每个请求各自开归档导致 `Path` 键碎片化，不如在进程内维护一个“**规范化路径 → 当前代际共享根**”的注册表。所有请求从注册表取同一个 `zipp.Path` 根，成员路径全部由 `root / at` 派生：

```python
import hashlib, pathlib, threading, zipfile
import zipp


class ArchiveGeneration:
    """一个归档代际 = 一份不可变快照 + 一个共享 zipp 根。"""

    def __init__(self, canonical: pathlib.Path, gid: str):
        self.path = canonical
        self.id = gid                 # 发布版本号或清单指纹
        self.root = zipp.Path(canonical)   # 所有请求共享这一个 FastLookup 根
        self.refs = 0
        self.retired = False
        self.closed = False

    def member(self, at: str) -> zipp.Path:
        return self.root / at

    def close(self):
        if not self.closed:
            self.root.root.close()      # 关闭底层 ZipFile / fd
            self.closed = True


class ArchiveRegistry:
    def __init__(self):
        self._lock = threading.RLock()
        self._current: dict[str, ArchiveGeneration] = {}

    @staticmethod
    def _canonical(raw) -> str:
        # 统一相对/绝对拼写；是否解析软链取决于部署身份策略
        return str(pathlib.Path(raw).resolve())

    @staticmethod
    def _manifest_fingerprint(path: pathlib.Path) -> str:
        h = hashlib.sha256()
        with zipfile.ZipFile(path) as zf:
            for info in sorted(zf.infolist(), key=lambda i: i.filename):
                h.update(repr((info.filename, info.CRC,
                               info.file_size, info.compress_size)).encode())
        return h.hexdigest()

    def acquire(self, raw_path) -> ArchiveGeneration:
        canon = self._canonical(raw_path)
        with self._lock:
            gen = self._current.get(canon)
            if gen is None:
                # 非发布驱动模式下，也可在此比较 stat/指纹以发现外部替换
                gen = ArchiveGeneration(pathlib.Path(canon),
                                         self._manifest_fingerprint(canon))
                self._current[canon] = gen
            gen.refs += 1
            return gen

    def release(self, gen: ArchiveGeneration) -> None:
        with self._lock:
            gen.refs -= 1
            if gen.retired and gen.refs == 0:
                gen.close()              # 排空在途请求后再关 fd

    def publish(self, raw_path) -> tuple[ArchiveGeneration | None, ArchiveGeneration]:
        """导入方在“临时文件 + os.replace”完成之后调用。"""
        canon = self._canonical(raw_path)
        with self._lock:
            old = self._current.pop(canon, None)
            new = ArchiveGeneration(pathlib.Path(canon),
                                    self._manifest_fingerprint(canon))
            self._current[canon] = new
            # 通知读缓存按旧代际前缀批量失效，例如：
            # material_cache.invalidate_generation(canon, old.id if old else None)
            if old is not None:
                old.retired = True
                if old.refs == 0:
                    old.close()
            return old, new
```

配套读取缓存（示意；生产中换成有界 LRU 并加锁）：

```python
cache: dict[tuple, bytes] = {}
cache_lock = threading.Lock()

def read_material(raw_archive, member_at: str, *, encoding: str | None = None) -> bytes | str:
    gen = registry.acquire(raw_archive)
    try:
        variant = ("text", encoding) if encoding else ("bytes",)
        key = (str(gen.path), gen.id, member_at, variant)
        with cache_lock:
            cached = cache.get(key)
        if cached is not None:
            return cached if encoding is None else cached.decode(encoding)
        p = gen.member(member_at)
        value = p.read_bytes() if encoding is None else p.read_text(encoding)
        with cache_lock:
            cache[key] = value if encoding is None else value.encode(encoding or "utf-8")
        return value
    finally:
        registry.release(gen)
```

该草图已用本仓库 `zipp` 实测跑通：同一代际下用 `Path` 对象与规范化字符串两种入参请求得到同一代际 id（`043148d6…`）并共享缓存；`publish` 后新代际 id（`225c0133…`）读出 v2，旧代际在在途引用排空后关闭。

线程安全说明：`zipfile.ZipFile` 内部持有 `threading.RLock`（Python 3.12 `zipfile/__init__.py:1359`，`open`/`read` 路径在 `1912/1935/1968` 行加锁），共享只读根可安全服务并发请求；但**写归档的一侧绝不能复用只读根**，更新只通过“写临时文件 → 原子替换 → publish 换根”进行。

### 5.4 导入期间的正确更新与失效顺序

1. 导入器把新归档写到**同一文件系统**的临时文件（如 `pkg.zip.tmp-<pid>`），写完 `flush` + `os.fsync`；
2. `os.replace(tmp, canonical)` 原子发布（不要直接截断重写目标路径——见 3.2）；
3. 调用 `registry.publish(canonical)`：注册表原子切换到新代际根，并让读缓存**按 `(canonical, old_generation)` 命名空间失效**（直接删除旧键，或把缓存做成“代际前缀 + 有界 LRU”随代际淘汰）；
4. 旧代际根标记 `retired`，等在途请求 `release` 后关闭；可再加一个最大保留宽限/定时回收，防止异常请求泄漏；
5. 若材料接口是多进程/多 worker 或使用 Redis 等共享缓存：每个进程各自的注册表需要通过**发布事件**或**每次获取时的 stat/指纹校验**发现新代际；共享缓存本身也必须使用含 `generation` 的复合键——路径-only 键在跨进程缓存里有同样的陈旧问题，本地注册表无法补救。

这样，导入进行中：替换前开始的请求继续在旧快照上一致地读完；替换后的新请求拿到新代际键、读到新内容；缓存中不存在“路径相同但代际混用”的槽位。

### 5.5 如果暂时不引入注册表

最小改造也应把缓存键从 `str(path)` 升级为：

```python
key = (os.path.realpath(str(archive_path)),
       manifest_fingerprint(archive_path),   # 或 fstat token + 变更后指纹复核
       path.at, read_variant)
```

并在导入完成后主动清空/前缀失效该归档的缓存。这能立刻消除陈旧交付；代价是每个请求都要做一次代际判定（打开归档读中央目录的成本通常可接受，因为 `zipp.Path` 本来就要打开），且不共享 `ZipFile` 句柄（但值缓存仍跨请求共享）。注册表方案是在此基础上再加句柄复用与更严格的生命周期管理。

---

## 6. 必须避免的反模式与边界清单

1. **`@lru_cache` 直接装饰接收 `zipp.Path` 的读取函数**：跨请求独立打开时根身份不同 → 几乎不命中；缓存还强引用根句柄。若装饰的是 `str(path)` 参数，则替换后陈旧。
2. **把 `path.name`（`pkg.zip` 之类打印名）或归档 basename 当身份**：不同目录下同名包、`current.zip` 软链都会碰撞。提示中“不能仅按路径打印出来的名称决定缓存生命周期”即指此。
3. **键里只有路径、失效靠“顺便看 mtime”**：mtime 不进键就不会改变查找结果；必须把代际放进键，或在发布时显式失效。
4. **内存/匿名归档走路径键**：`filename=None` 时所有归档显示为 `:zipfile:`；内存材料必须用显式业务 id 或内容指纹入键，且不要进入跨请求共享的路径缓存。
5. **不规范化路径拼写与别名**：相对/绝对、`..`、尾部分隔符、软链、硬链、bind mount 都会造成“同物异键”（漏共享）或“异物同键”（误命中）。定位轴用 `resolve()`/`realpath` 规范化；是否把软链别名视为同一身份要显式决策（部署软链切换场景建议跟随到目标，使发布换链体现为代际变化）。
6. **忽略读取变体**：文本编码/errors、加密口令、材料格式版本不同都会改变缓存值；这些要进 `read_variant`。
7. **原地更新归档**：会引发 CRC/布局错位与并发读取失败（实测 `BadZipFile`）；坚持临时文件 + 原子 `os.replace` + 发布通知。
8. **缓存无界 / 根句柄常驻**：`Path` 键会钉住 `ZipFile` 与 fd，反复同名替换可能累积；使用有界 LRU、按代际失效、旧根排空关闭。`zipp.FastLookup` 自身只按根缓存 `_namelist`/`_name_set`（[`zipp/__init__.py:172`](zipp/__init__.py#L172-L190)），**zipp 不做内容读取缓存、也不监视文件变化**——读缓存策略是材料接口层的责任。
9. **混用 `zipp.Path` 与标准库 `zipfile.Path`/子类做键**：跨类 `__eq__` 返回 `NotImplemented`，相等性退化为身份；统一使用 `zipp.Path` 或直接用复合元组键。
10. **把业务版本号只放在路径文件名里**（如 `pkg-1.2.3.zip` 但同路径被替换成 `pkg-1.2.4` 却仍叫 `pkg.zip`，或反之）：文件名可被生产者任意命名，不能作为缓存生命周期依据；版本要么来自导入事务/归档清单，要么用内容指纹兜底。

---

## 7. 实测证据

以下结果来自在本工作区直接 `import zipp`（源码即本仓库 `zipp/`，Python 3.12.3）运行的自建归档实验，可按第 5 节思路复现：

```text
=== 独立打开同一归档 ===
str(pA) == str(pB): True  -> /tmp/zipp-cache-exp/materials/pkg.zip/materials/data.json
pA == pB (Path eq): False
hash(pA) == hash(pB): False  0xb48071ff vs 0xb00392bb
同一根派生的兄弟 Path: equal=True, hash equal=True

=== 原子替换 v1 -> v2（同路径）===
inode: 7273310 -> 7273311（rename 后变化）
清单指纹: fec09128e886022f -> 70185e8b8563baaa
替换前打开的旧句柄读取: {"version": 1}
替换后新打开读取:       {"version": 2}
str(p_old) == str(p_new): True
字符串键缓存对新请求返回: {"version": 1}  <- 陈旧交付复现

=== 原地截断重写（同 inode 7273310，112 -> 8302 字节）===
旧长生命周期句柄读取: BadZipFile: Bad CRC-32 for file 'm.json'
全新打开读取:        正常返回新内容

=== 别名与匿名归档 ===
两个匿名内存归档成员 x 的显示键均为 ':zipfile:/x'（内容 one/two 碰撞）
两个共用伪造文件名 'mem/pkg.zip' 的归档显示键相同（内容 three/four 碰撞）
相对路径键 'materials/pkg.zip/...' != 绝对路径键，但 realpath 相同
软链 current.zip 由 pkg-v1 切到 pkg-v2：显示路径不变，stat (dev,ino) 7273319->7273320，读取 v1->v2
硬链接两路径显示串不同，但 (st_dev, st_ino) 相同
字节相同的归档放在不同路径：清单指纹相同（88c8d6c53f59488e）

=== 复合键 + 代际注册表草图 ===
同代际两种入参请求: MISS -> HIT，代际 id 043148d6
publish 并替换为 v2 后请求: 新代际 id 225c0133，读到 {"v":2}，缓存保留两代命名空间
```

最小陈旧缓存复现（核心 20 行）：

```python
import io, os, pathlib, zipfile, sys
sys.path.insert(0, "/srv/fb2/morning2011/0279-zipp-9-11954ffa")  # 指向本仓库
import zipp

arch = pathlib.Path("/tmp/demo/pkg.zip"); arch.parent.mkdir(exist_ok=True)
def write(v):
    buf = io.BytesIO()
    with zipfile.ZipFile(buf, "w") as zf:
        zf.writestr("m.json", f'{{"v":{v}}}')
    arch.write_bytes(buf.getvalue())

write(1)
cache = {}
p1 = zipp.Path(arch) / "m.json"
cache[str(p1)] = p1.read_text()          # 材料接口现状：以显示路径为键

write(2)                                  # 导入期间同名包更新（生产中应走原子 replace）
p2 = zipp.Path(arch) / "m.json"
assert str(p1) == str(p2)                 # 打印路径完全相同
print("新请求拿到缓存:", cache[str(p2)])   # -> {"v": 1}  旧材料被继续交付
print("重新打开实际内容:", p2.read_text()) # -> {"v": 2}
```

---

## 8. 最终建议（给实现的一句话）

> **把 zipp 路径降级为缓存键中的“归档定位轴”，补上“归档代际轴”（导入发布版本优先，ZIP 清单指纹/`(dev,inode)` 兜底）和“读取变体轴”；进程内用规范化路径 + 代际注册表让多个请求共享同一个当前 `zipp.Path` 根，导入时以临时文件原子替换并 `publish` 切换代际、按代际失效缓存。** 这样同代际的多请求必然共享可复用内容，而同名包替换后键空间整体切换，旧材料在结构上不可能被新请求命中——缓存生命周期由内容/发布身份决定，而不是由路径打印出来的名字决定。

## 参考依据

- 本仓库：[`zipp/__init__.py`](zipp/__init__.py)（`Path.__eq__/__hash__`、`__str__`、`FastLookup.make`、`FastLookup` 名称缓存）、[`zipp/compat/overlay.py`](zipp/compat/overlay.py)、[`tests/test_path.py`](tests/test_path.py)（`test_eq_hash` 共享 fixture 语义）
- 项目约定（`(meta)/agents/skeleton.md` 指向的 skeleton 文档）：https://blog.jaraco.com/skeleton/
- zipp 官方文档：https://zipp.readthedocs.io/en/stable/
- CPython `zipfile`（`ZipFile` 打开即读中央目录、读路径 `RLock`、`Path` 同源实现）：https://docs.python.org/3/library/zipfile.html
- 同步方法论（`(meta)/agents/stdlib.md` 指向）：https://github.com/python/importlib_metadata/wiki/Development-Methodology
