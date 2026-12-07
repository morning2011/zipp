# 归档目录存在判断评估：zipp 浏览视图与原始 ZIP 记录

## 0. 结论摘要

1. **两条链路可以共享一份“目录索引”，但不能共享 `zipp.Path.exists()` / `Path.is_dir()` 这个布尔判断。**
   - 可共享的是：从物理 ZIP 记录（`ZipFile.infolist()`）出发，按同一补全规则生成的“名称 + 来源”索引。
   - 不可共享的是：浏览视图里的存在性判断。它把“上传者提交的记录”和“浏览时补出的层级”合并成一个名字集合，无法区分来源；同一逻辑路径还会因调用方式不同得到不同结果。

2. **上传包实际携带的内容只能以 `infolist()`（中央目录记录）为准。**
   - `zipp.Path` 构造后，`namelist()` 会附带补出的目录；`infolist()` 仍保持原始记录。
   - 清单必须把“submitted 记录”与“browse-derived 目录”分成两个字段/两个计数，不能合并成一份文件列表。

3. **浏览本身不改归档字节；真正改变可交付内容的是 `CompleteDirs.inject()` 或对可写归档的 `writestr()` / `write()`。**
   - `inject` 会把派生目录写成真实的中央目录条目，并丢失“这是补出来的”这一来源信息，除非在注入前先快照。
   - `inject` 还依赖调用顺序：先浏览同一个 `ZipFile` 再 `inject`，补全集合已经存在，循环为空，**不会写入任何内容**（只读对象上则是静默 no-op，可写对象上字节不变）。

4. **同一个归档对象交给其他组件时，浏览会改变该对象对外的行为。**
   - `Path(zf)` 会原地修改 `zf.__class__`；之后所有使用该对象的组件看到的 `namelist()` 都被补全。
   - 对派生目录调用 `zf.read()` / `zf.open()` 抛 `AttributeError`（合成 `ZipInfo` 没有 `header_offset`），不是干净的“目录”错误。
   - 先浏览再 `pickle`/`copy` 该对象会失败；`extract()` 类 API 可能继续工作，但成员集合与错误语义已经改变。
   - 另一条“按原始 ZIP 内容处理”的链路必须用 `infolist()` 或重新打开归档，不能使用被浏览过的同一个对象的 `namelist()`。

---

## 1. 证据基础

- 仓库：`zipp` 4.1.2，当前提交 `dc7de0b`。
- 运行时：CPython 3.12.3 的标准库 `zipfile`（用于对照）。
- 主要源码位置：
  - `zipp/__init__.py:100` `CompleteDirs`
  - `zipp/__init__.py:112` `_implied_dirs`
  - `zipp/__init__.py:117` `namelist`
  - `zipp/__init__.py:124` `resolve_dir`
  - `zipp/__init__.py:134` `getinfo`（为派生目录合成 `ZipInfo`）
  - `zipp/__init__.py:146` `make`（原地修改 `ZipFile.__class__`）
  - `zipp/__init__.py:162` `inject`
  - `zipp/__init__.py:172` `FastLookup`（缓存 `namelist` / 名称集合）
  - `zipp/__init__.py:303` `Path.__init__`
  - `zipp/__init__.py:386` `is_dir`
  - `zipp/__init__.py:389` `is_file`
  - `zipp/__init__.py:392` `exists`
  - `zipp/__init__.py:395` `iterdir`
  - `zipp/__init__.py:404` `is_symlink`
  - `zipp/__init__.py:434` `joinpath`
- 现有测试对这些语义有直接覆盖：`tests/test_path.py:119`（子目录 `is_dir`）、`tests/test_path.py:619`（派生目录下的 `extractall`）、`tests/test_path.py:631`（派生目录的 `getinfo`）、`tests/test_path.py:639`（绝对路径/`..` 名称）、`tests/test_path.py:676`（反斜杠不是分隔符）。
- 本报告的运行结果来自独立探针（不依赖项目测试依赖）。项目 `tox` 全量测试未运行，因为当前环境缺少 `jaraco.itertools` 等测试依赖；结论均由对 4.1.2 源码的直接调用复现。

---

## 2. 两层模型：物理记录 vs 浏览视图

### 2.1 物理层

`zipfile.ZipFile` 打开后：

| 数据源 | 内容 | 是否含派生目录 |
|---|---|---|
| `zf.infolist()` | 中央目录中的每一条记录，含重复名称 | 否 |
| `zf.filelist` | 同上，记录对象列表 | 否 |
| `zf.NameToInfo` | 名称 → 最后一条记录 | 否 |
| `zf.getinfo(name)`（未包装） | 按名称取记录，重名时取最后一条 | 否 |

这些是“上传包实际携带的内容”。注意 `infolist()` 里的目录条目是上传者显式提交的中央目录记录，不是 zipp 补出来的。

### 2.2 浏览层

`zipp.Path(zf)` 会做两件事：

1. **原地改变对象类型**（`CompleteDirs.make`，`zipp/__init__.py:146`）：
   - 只读对象 → `FastLookup`
   - 可写对象 → `CompleteDirs`
   - `isinstance(zf, zipfile.ZipFile)` 仍为真，但 `type(zf) is zipfile.ZipFile` 变为假。
2. **让 `namelist()` 附带派生目录**（`zipp/__init__.py:112-119`）：
   - 对每个已有名称求父链；
   - 父链补上 `/` 后，去掉已经存在的名称；
   - 结果追加到原始 `namelist()` 后面。

`FastLookup` 还会缓存这两个结果（`zipp/__init__.py:172-190`）：

- `_namelist` 是 `functools.cached_property`；
- `_name_set_prop` 也是缓存；
- 因此浏览视图一旦建立，后续修改（包括外部代码修改返回的列表）可能被所有使用者共享，或对后续写入不可见。

`Path.getinfo`（`zipp/__init__.py:134`）在原始记录找不到时，如果名称以 `/` 结尾且出现在补全后的名称集合里，就返回：

```python
zipfile.ZipInfo(filename=name)
```

这个对象的实测默认值：

| 属性 | 派生目录的合成值 |
|---|---|
| `date_time` | `(1980, 1, 1, 0, 0, 0)` |
| `external_attr` | `0x0` |
| `create_system` | `3` |
| `file_size` | `0` |
| `header_offset` | **不存在** |
| `CRC` | **不存在** |

它**不会**被加入 `filelist` 或 `NameToInfo`；每次调用都是新的合成对象。

---

## 3. “目录存在”在 zipp 里到底是什么意思

### 3.1 `is_dir()` 是语法判断，不是存在判断

`zipp/__init__.py:386`：

```python
def is_dir(self):
    return not self.at or self.at.endswith("/")
```

因此：

| 视图 | `is_dir()` | `exists()` | 说明 |
|---|---|---|---|
| 归档根 `Path(zf, "")` | `True` | `False` | 根永远“是目录”，但空字符串不在名称集合里 |
| `Path(zf, "missing/")` | `True` | `False` | 不存在的名称，只要以 `/` 结尾就“是目录”；`iterdir()` 返回空 |
| `Path(zf, "missing")` | `False` | `False` | 无斜杠、无记录 |
| `Path(zf, "b")`（仅有 `b/` 派生目录） | `False` | `False` | 构造时不规范化 |
| `Path(zf, "b/")`（仅有派生 `b/`） | `True` | `True` | 与上一行同一逻辑目录，结果相反 |
| `p / "b"`（无真实 `b` 记录时） | `True` | `True` | `joinpath` 会调用 `resolve_dir`，把 `b` 改成 `b/`；若存在真实文件 `b`，则保持 `b` |

`Path.__init__` 只保存 `at`，不做规范化；`joinpath` 才调用 `resolve_dir`（`zipp/__init__.py:124-132`、`434-436`）。所以“同一逻辑目录是否存在”取决于入口：

- 通过 `p / "b"` 进入 → 命中 `b/`；
- 通过 `Path(zf, "b")` 进入 → 认为 `b` 不存在；
- 通过 `p.joinpath("b", "c")` 进入 → 只有 `b/c/` 存在时才会被改成目录。

这一点直接摧毁“把 `Path.exists()` 当作共享存在判断”的方案：**判断结果依赖调用路径，而不只是归档内容。**

### 3.2 `exists()` 用的是补全后的名称集合

`zipp/__init__.py:392`：

```python
def exists(self):
    return self.at in self.root._name_set()
```

`CompleteDirs._name_set()`（`zipp/__init__.py:121`）来自 `self.namelist()`；浏览后 `namelist()` 已包含派生目录。因此 `exists()` 的语义实际是：

> “这个精确字符串（含或不含结尾 `/`）出现在浏览视图的名称集合里。”

它既不是“ZIP 中央目录有这条记录”，也不是“文件系统上有这个路径”。

实测：

| 名称 | 在 `infolist()` | 在补全 `namelist()` | `Path.exists()` | `Path.is_dir()` |
|---|---|---|---|---|
| `b/c.txt`（真实文件） | 是 | 是 | 是 | 否 |
| `b/`（由 `b/c.txt` 补出） | 否 | 是 | 是 | 是 |
| `b`（无对应记录/目录） | 否 | 否 | 否 | 否 |
| `b/d/`（由 `b/d/e.txt` 补出） | 否 | 是 | 是 | 是 |
| `empty/`（显式提交的空目录） | 是 | 是 | 是 | 是 |
| `/one-slash.txt`（绝对名称） | 是 | 是（原样保留） | 是（直接构造） | 否 |
| `../parent.txt` | 是 | 是 | 是（直接构造） | 否 |
| `../`（由 `../parent.txt` 补出） | 否 | 是 | 是 | 是 |

### 3.3 真实记录与派生目录的可靠区分方式

不要用 `Path.exists()`。可靠做法是回到物理层：

| 判据 | 真实记录 | 派生目录 |
|---|---|---|
| 按名称在 `zf.infolist()` 中能找到记录 | 是 | 否 |
| `zf.getinfo(name)` 返回对象是否有 `header_offset` / `CRC` | 是 | 否 |
| `NameToInfo` 包含该名称（至少一条真实记录） | 是 | 否 |
| 名称出现在 `infolist()` 的文件名集合 | 是 | 否 |

注意：`infolist()` 里可能有多条同名记录，`NameToInfo` 只保留最后一条。因此判“这是不是真实记录”用名称集合即可；判“重名时是哪一条”必须回到 `infolist()` 的记录对象/索引。

注意：`zf.getinfo()` 在浏览后仍可用来做这个判别，但调用它会触发合成逻辑；更好的做法是在任何浏览之前先快照 `infolist()`。另外，`getinfo()` 对派生目录返回合成对象后，不要把它序列化进清单当作真实记录。

### 3.4 浏览 API 之间也不一致

- `iterdir()` 只返回 `_is_child` 的直接子项；根目录下，绝对名称 `/one-slash.txt` 不会被列出（它不是根的子项）。
- `glob()` / `rglob()` 直接在补全后的 `namelist()` 上做正则匹配，因此 `rglob("*")` 会包含 `/one-slash.txt`、`//two-slash.txt`、`../parent.txt` 这类根目录不展示的名称。
- `Path(zf, "/one-slash.txt").exists()` 为真，但它不在 `root.iterdir()` 结果里。

实测（同一归档，含 `a.txt`、`b/c.txt`、`/one-slash.txt`、`//two-slash.txt`、`../parent.txt`）：

```
root iterdir : ['a.txt', '../', 'b/']
rglob('*')   : ['/one-slash.txt', '//two-slash.txt', '../parent.txt', 'b/c.txt']
infolist     : ['/one-slash.txt', '//two-slash.txt', '../parent.txt', 'a.txt', 'b/c.txt']
namelist     : ['/one-slash.txt', '//two-slash.txt', '../parent.txt', 'a.txt', 'b/c.txt', '../', 'b/']
```

因此清单不能用“某一次遍历”的结果代表归档内容；不同遍历 API 会给出不同的可见集合。

---

## 4. 两条链路能否共享同一份目录存在判断

### 4.1 可以共享的：带来源的目录索引

建议在归档进入系统时，先于任何 `Path()` 构造做一次快照：

```python
records = [
    {
        "index": i,
        "name": info.filename,
        "kind": "directory" if info.is_dir() else "file",  # 通常依据结尾 '/'
        "size": info.file_size,
        "crc": info.CRC,
        "date_time": info.date_time,
        "external_attr": info.external_attr,
        "header_offset": getattr(info, "header_offset", None),
    }
    for i, info in enumerate(zf.infolist())
]

submitted = {r["name"] for r in records}
derived = [
    name
    for name in <与 _implied_dirs 相同的父链补全>(submitted)
    if name not in submitted
]
```

注意：

- `<父链补全>` 必须与 zipp 的 `_implied_dirs` 语义一致，否则两条链路会看到不同的“目录层级”。
- `_implied_dirs` 是私有实现（`zipp/__init__.py:112`），建议复制规则或固定版本，不要直接依赖私有 API。
- 补全规则有两个容易忽略的结果：
  - 绝对名称 `/abs.txt` 不产生任何派生父目录；
  - `../up.txt` 会产生派生目录 `../`。

因此“浏览补出的层级”可能包含看起来像路径穿越的 `../`。它只是名字集合里的条目，不是归档结构中的真实父级。

共享索引中每个名称应带状态：

| 状态 | 定义 | 清单 | 下载授权 |
|---|---|---|---|
| `submitted_file` | `infolist()` 中存在，名称不以 `/` 结尾 | 作为实际文件记录 | 允许，按记录索引/`ZipInfo` 取字节 |
| `submitted_dir` | `infolist()` 中存在，名称以 `/` 结尾 | 作为实际目录记录 | 允许目录语义；是否允许取内容需单独策略 |
| `derived_dir` | 不在 `infolist()`，是某提交名称的父链补全 | 列入但标记 `origin="implied"` | 默认不授权；如产品确实需要“虚拟目录”，显式配置 |
| `absent` | 两边都没有 | 不列入 | 拒绝 |
| `conflict` | 同一规范名称同时对应文件与目录，或存在重复记录 | 列入并标记冲突 | 拒绝或隔离，由策略决定 |

### 4.2 不能共享的：`Path.exists()` / `Path.is_dir()`

原因不是实现 bug，而是这些 API 的设计目标：

- `is_dir()` 是路径字符串语法；
- `exists()` 是“精确字符串在补全名称集合里”；
- `joinpath()` 才会做目录斜杠归一化；
- 浏览后对象的 `namelist()` 已被原地修改；
- `inject` 后派生目录会变成真实记录，来源信息丢失。

所以如果两条链路直接共享一个布尔值，会出现：

- 上传服务认为 `b` 存在（因为它用 `p / "b"`），交付链路认为 `b` 不存在（因为它用 `Path(zf, "b")`）；
- 授权链路允许 `/one-slash.txt`，但交付/解压链路把它映射成 `one-slash.txt`；
- 清单在浏览后遍历 `namelist()`，把 `b/`、`b/d/` 当成上传者提交的目录；
- 另一条链路对 `b/` 调 `zf.read()`，抛出 `AttributeError`，而不是把它当作目录跳过。

**结论：共享“索引 + 来源”可以；共享“存在布尔值”不可以。**

### 4.3 两条链路各自应该使用的接口

| 链路 | 应使用 | 不应使用 |
|---|---|---|
| 归档清单/授权 | 先快照 `infolist()`，再构建规范名称索引 | `Path.exists()`、`Path.is_dir()`、浏览后的 `namelist()` |
| 原始 ZIP 内容交付 | `infolist()`，按键取每条记录；重名时按记录/`ZipInfo` | 浏览后的 `namelist()`、把同一个 `ZipFile` 对象直接传下去 |
| 目录遍历 UI | `Path.iterdir()` / `glob()`，但仅用于展示 | 把遍历结果当清单或授权数据源 |

---

## 5. 清单如何区分“实际携带”与“浏览补出”

### 5.1 三类名称必须分开

| 类别 | 例子 | 来源 | 是否可携带元数据 | 是否属于“上传者提交” |
|---|---|---|---|---|
| 提交的文件记录 | `a.txt`、`b/c.txt` | `infolist()` | 是（大小、CRC、时间、权限位） | 是 |
| 提交的目录记录 | `empty/` | `infolist()` | 是（真实记录，可为空目录） | 是 |
| 浏览补出的目录 | `b/`、`b/d/`、`../` | `Path` 的 `_implied_dirs` | 否（合成默认值） | 否 |
| 注入后的目录 | `b/`（由 `inject` 写入） | `inject` 新写入的中央目录记录 | 是，但是注入时间/固定权限 | 否（但已变成真实记录） |

### 5.2 清单建议结构

```json
{
  "archive": {
    "digest": "sha256:...",
    "submitted_record_count": 3,
    "derived_directory_count": 2
  },
  "submitted": [
    {
      "index": 0,
      "name": "a.txt",
      "origin": "submitted",
      "kind": "file",
      "size": 1,
      "crc": 3554254475,
      "date_time": [2026, 12, 7, 16, 18, 40],
      "external_attr": 25165824,
      "header_offset": 0
    },
    {
      "index": 1,
      "name": "b/c.txt",
      "origin": "submitted",
      "kind": "file",
      "...": "..."
    }
  ],
  "derived": [
    {
      "name": "b/",
      "origin": "browse_implied",
      "derived_from": ["b/c.txt", "b/d/e.txt"]
    }
  ],
  "conflicts": []
}
```

关键点：

1. **`submitted_record_count` 与 `derived_directory_count` 分开计数**，不要给出一个合并后的“文件数”。
2. `derived` 条目没有 `size`/`crc`/`header_offset`，不要用合成 `ZipInfo` 的 `0` 或 `(1980,1,1)` 填充成“真实值”。
3. 重名记录必须按 `index` 保留，不能按名称去重。实测同一归档含两条 `a.txt`：
   - `infolist()` 有两条；
   - `getinfo("a.txt")` / `read("a.txt")` 返回**最后一条**；
   - `read(第一条 ZipInfo)` 可以取到第一条。
4. 名称以 `/` 结尾但带内容的记录要单独标记。实测 `weird/` 记录 `file_size=7`：
   - 原生 `zf.read("weird/")` 返回 `b"content"`；
   - zipp 把它当目录，`read_bytes()` / `open()` 抛 `IsADirectoryError`；
   - `extractall()` 把它建成空目录，**内容丢失**。
   因此“目录 = 没有内容”并不成立，清单应保留其 `size`/`CRC` 并标记 `kind="directory"`，同时标记 `has_payload=true`。
5. 显式目录与派生目录要区分：显式 `empty/` 的 `getinfo` 有 `header_offset`、真实时间和权限；派生 `b/` 没有。

### 5.3 冲突与特殊名称

实测以下情况需要清单显式标出，而不是让两条链路各自解释：

| 情况 | zipp 视图 | 原生/提取行为 |
|---|---|---|
| 文件 `b` 与子项 `b/c.txt` 同时存在 | 补出 `b/`；`p/"b"` 仍是文件，`p/"b/"` 是目录 | `extractall` 在创建 `b/c.txt` 时抛 `NotADirectoryError` |
| 文件 `b`、显式 `b/`、子项同时存在 | 同时可见 `b` 和 `b/` | 同名文件/目录冲突；提取顺序决定错误类型（`NotADirectoryError` 或 `IsADirectoryError`） |
| 同一文件名称重复（两条 `a.txt`） | `iterdir` 列出两次；`read` 取最后一条 | 提取后者覆盖前者 |
| `/one-slash.txt` | 直接构造 `exists=True`；根 `iterdir` 不列出 | 提取为 `one-slash.txt`，可能与相对名称同名覆盖 |
| `../parent.txt` | 补出 `../`；可直接读取 | 提取为 `parent.txt`；`../` 不被作为真实父目录 |
| `weird/` 且带 7 字节内容 | 当目录，拒绝读 | 原生长度可读；提取建目录，内容丢失 |

**清单和授权都应该保留原始名称字符串，并对绝对路径、`..`、重名、文件/目录同名做冲突标记。** 不要用 zipp 的 `at` 或遍历结果的相对路径去反推提取路径。

---

## 6. 目录元数据能支持哪些承诺

### 6.1 可用字段

真实目录记录（`infolist()` 中存在、名称以 `/` 结尾）携带：

| 字段 | 可承诺 | 说明 |
|---|---|---|
| `name` | 是 | 中央目录中的原始字符串；大小写/斜杠原样保留 |
| `date_time` | 是 | ZIP 本地时间，2 秒粒度；不是上传完成时间 |
| `external_attr` | 有保留地 | 高 16 位可能含 Unix 模式；低 16 位可能含 DOS 目录标志；Windows 创建时可能为 0 |
| `create_system` | 是 | 创建平台标识 |
| `comment` / `extra` | 是 | 中央目录字段；`extra` 中可能含 Unix 时间戳，但 `zipfile` 默认不解析 |
| `file_size` / `CRC` | 是 | 正常空目录为 0/0；但见 5.2 第 4 条，名称以 `/` 结尾的记录也可能有内容 |
| `header_offset` | 是 | 记录在本次归档中的位置；`inject`/拼接后会变化，不能当永久 ID |
| `flag_bits` | 是 | 加密/UTF-8 名称等标志 |
| `is_symlink`（zipp） | 有保留地 | zipp 通过 `external_attr` 高 16 位判断；stdlib 3.12 的 `zipfile.Path.is_symlink()` 恒为 `False` |

### 6.2 派生目录和注入目录不能承诺什么

| 承诺 | 显式提交目录 | 浏览派生目录 | `inject` 生成的目录 |
|---|---|---|---|
| “上传者提交了这条记录” | 可以 | **不可以** | **不可以**（记录是后来写入的） |
| 原始时间戳 | 可以 | 不可以（合成 `1980-01-01`） | 不可以（注入时墙钟时间） |
| 原始权限位 | 可以（若归档带） | 不可以（`0x0`） | 固定 `0o40775` + DOS 目录位 |
| 空目录 | 可以 | 不适用 | 可以，但无法与提交空目录区分 |
| 目录内没有内容 | 不可以（见 `weird/`） | 不适用 | 可以（写入的是空 `b""`） |
| “这是目录” | 可以（结尾 `/`） | 可以（视图定义） | 可以（结尾 `/`） |
| 稳定字节/可复现 | 可以 | 不适用 | **不可以**：时间戳取注入时刻；跨时刻字节不同 |

### 6.3 特别提醒：目录标志位不是判断依据

- zipp 的 `is_dir()` 只看结尾 `/`，不看 `external_attr` 的 DOS 目录位。
- 实测：名称 `d`、`external_attr=(0o40755<<16)|0x10` 的记录，`zipp.Path(zf, "d").is_dir()` 为 `False`，`ZipInfo.is_dir()` 也为 `False`。
- 反过来，名称 `weird/` 即使带 7 字节内容，`is_dir()` 仍为 `True`。
- 因此不能承诺“`external_attr` 的目录位可以代表目录性”。清单的 `kind` 必须以名称结尾 `/` 为准；`external_attr` 只作为权限/平台提示。

### 6.4 可支持的承诺（建议写进 SLA/文档）

可以承诺：

- 对 `origin="submitted"` 的目录，清单中的名称、时间、权限位、`create_system`、`comment`/`extra` 来自上传归档的中央目录；
- 对 `origin="submitted"` 的文件，`size`/`CRC` 来自中央目录，下载按记录索引/`ZipInfo` 取字节；
- 清单能区分“上传者提交的目录记录”与“浏览时补出的目录层级”；
- 同一 `archive.digest` 下，提交记录集合和派生目录集合可复现（注入场景除外）。

不能承诺：

- “`Path.exists()` 为真就代表上传者提交了该名称”；
- 派生目录的时间/权限/空目录状态；
- 注入目录与上传者提交目录在事后可区分（除非保留原始快照/注入日志）；
- 目录时间戳等于上传时间；
- 名称以 `/` 结尾的记录一定没有内容；
- 用 zipp 遍历路径可以直接作为解压落盘路径。

---

## 7. 同一归档对象交接时的影响

上传服务浏览归档后，把同一个 `ZipFile` 对象交给其他组件，会发生以下变化。这些变化发生在内存中的对象上，不改磁盘字节，但会改变后续组件看到的内容。

| 影响 | 证据/行为 | 对交接的含义 |
|---|---|---|
| 类型被原地替换 | `type(zf)` 从 `ZipFile` 变为 `FastLookup` / `CompleteDirs`；`isinstance` 仍真 | 做精确类型判断、序列化、依赖原始类的代码会偏离 |
| `namelist()` 被补全 | 原始 `['a.txt', 'b/c.txt']` → `['a.txt', 'b/c.txt', 'b/']` | 遍历 `namelist()` 的组件会看到上传者没提交的目录 |
| 对派生目录 `read`/`open` 失败 | `zf.read("b/")`、`zf.open("b/")` 抛 `AttributeError: 'ZipInfo' object has no attribute 'header_offset'` | 按名称复制/读取的循环在第一个派生目录处中断，错误不直观 |
| `getinfo` 返回合成对象 | `getinfo("b/")` 的 `date_time=(1980,1,1,...)`、`external_attr=0`、无 `header_offset`/`CRC` | 下游若把 `getinfo` 结果当真实记录序列化，会写入伪造的默认元数据 |
| 缓存/别名 | `FastLookup.namelist()` 返回同一缓存列表；外部 `append` 会污染后续视图 | 交接方若修改返回列表，会反向影响上传服务的视图 |
| 缓存冻结 | `FastLookup` 首次调用后缓存 `_namelist` / `_name_set_prop`；之后外部对底层 `filelist` 的改动不会反映到该视图 | 交接方若在背后修改归档记录，上传服务已有的浏览视图会与真实 `infolist()` 脱节 |
| `pickle` / `copy` 失败 | 浏览后 `pickle.dumps(zf)`、`copy.copy(zf)` 抛 `AttributeError: 'FastLookup' object has no attribute '_saved___init__'` | 需要跨进程/队列传递归档对象时，不能传被浏览过的对象 |
| `Path` 相等性不可跨实例 | 同一字节流重新打开的两个 `Path` 比较为 `False`，`hash` 也不同 | 不能用 `Path` 相等性做清单去重/身份判断 |
| `iterdir` 错误类型变化 | zipp 4.1.0 起为 `NotADirectoryError`；stdlib 3.12 为 `ValueError` | 两条链路若混用 zipp 与 stdlib，异常处理不一致 |
| `is_symlink` 能力差异 | zipp 能读 `external_attr`；stdlib 3.12 恒为 `False` | 同一符号链接目录，两条链路可能给出相反结论 |
| `inject` 仅 zipp 有 | stdlib `zipfile._path.CompleteDirs` 无 `inject` | 下游若用 stdlib，不能复现 zipp 的注入行为 |

### 7.1 交接建议

1. **不要把浏览过的同一个 `ZipFile` 对象交给按 `namelist()` 工作的组件。**
   - 交接前重新打开归档（按文件名/字节），或只传 `infolist()` 快照。
2. **如果必须共享对象，显式标记“已浏览”**，并要求下游：
   - 用 `infolist()`，不用 `namelist()`；
   - 对每个名称先用物理层判别真实记录，不要用 `Path.exists()`；
   - 不 `pickle`/`copy` 该对象；
   - 不修改 `namelist()` 返回的列表。
3. **跨进程/队列传递时传路径或字节，不传 `ZipFile` 对象。**
4. **不要先浏览再注入。** 如果要生成“带显式目录”的副本，应在任何 `Path()` 之前对原始归档执行 `inject`，并保存原始快照；更安全的做法是在副本上注入，原始归档不动。

---

## 8. 何时才算真正改变可交付的归档内容

### 8.1 操作分类

| 操作 | 是否改变归档字节 | 是否改变共享对象可见集合 | 是否改变“来源”信息 |
|---|---|---|---|
| `zipp.Path(zf)` 构造 | 否（实测 SHA-256 不变） | 是，`namelist()` 增加派生目录；类型变化 | 否（派生目录仍无真实记录） |
| `iterdir()` / `glob()` / `exists()` / `is_dir()` | 否 | 否 | 否 |
| `getinfo(派生名称)` | 否 | 否（不写 filelist/NameToInfo） | 否（合成对象） |
| `is_symlink()` | 否 | 否 | 否 |
| `Path` 从文件名构造 | 否（文件哈希不变） | 新对象内部视图含派生目录 | 否 |
| `CompleteDirs.inject(zf)` | **是**（可写且未先浏览） | 是，新增真实记录 | **是**：派生目录变成真实记录，原始来源需另存 |
| `inject` 在已浏览的同一对象上 | **否**（实测字节与 `infolist()` 不变） | 否（补全集合已存在，循环为空） | 否（但调用方可能误以为成功了） |
| `inject` 在只读对象上（未浏览） | 否，抛 `ValueError: write() requires mode 'w', 'x', or 'a'` | 否 | 否 |
| `inject` 在只读对象上（已浏览） | 否，静默返回 | 否 | 否（危险：无错误、无效果） |
| `writestr()` / `write()` 到可写归档 | **是** | 是（可写对象 `CompleteDirs` 不缓存，后续 `namelist()` 可见） | 是，新增内容 |
| `extract()` / `extractall()` | 否（写外部文件） | 否 | 否 |
| `pickle` / `copy` 浏览后的对象 | 否 | 失败 | 否 |

### 8.2 `inject` 的实测细节

原始归档：仅 `b/c.txt`，113 字节。
`inject` 后：`['b/c.txt', 'b/']`，193 字节，`b/` 是真实中央目录记录：

```
date_time    = 注入时的墙钟时间（如 (2026, 12, 7, 16, 31, 42)）
external_attr= 0x41fd0010  (0o40775 << 16 | 0x10)
create_system= 3
file_size    = 0
CRC          = 0
header_offset= 真实存在
```

因此：

- `inject` **确实改变了可交付归档内容**；
- 新增的 `b/` 与上传者显式提交的空目录在记录层面不可区分；
- 时间戳取注入时刻，跨时刻运行字节不同，不能承诺可复现；
- 若清单在注入之后才生成，`b/` 会被误记为 `submitted`，除非保留注入前快照或注入日志。

### 8.3 判定流程

建议上传服务每次交接前执行：

1. 对原始字节/文件计算摘要；
2. 在构造任何 `Path` 之前快照 `infolist()` 与名称集合；
3. 记录 `derived` 集合（与 `_implied_dirs` 同规则）；
4. 若需要阅读/遍历，用 `Path`，但不对清单/授权暴露其 `exists()`；
5. 若需要注入目录，只在副本上执行，并记录“注入前/注入后摘要 + 新增名称 + 注入时间”；
6. 交接时传摘要 + `infolist` 快照，不传被浏览的 `ZipFile` 对象；
7. 收到对象后再次核对摘要与 `infolist()`，确认没有新增记录。

---

## 9. 对接入方的具体建议

### 9.1 上传服务：清单与授权

- **清单**：
  - `submitted` 来自 `infolist()`，逐记录保留 `index`；
  - `derived` 单独列出，`origin="browse_implied"`，不填 `size`/`CRC`/`date_time`；
  - 冲突（同名文件/目录、重复记录、绝对路径、`..`、带内容的 `name/`）单独列入 `conflicts`；
  - 统计值分别给出 `submitted_record_count` 与 `derived_directory_count`。
- **下载授权**：
  - 只对 `submitted_file` 授权按记录取字节；
  - `submitted_dir` 是否允许下载内容需单独策略（名称以 `/` 结尾不代表无内容）；
  - `derived_dir` 默认不授权；若产品需要“浏览到的虚拟目录”，显式开启并标注“非上传记录”；
  - `abs/..`、冲突、重复名称默认拒绝或隔离；
  - 不要用 `Path.exists()` 或 `Path.is_dir()` 做授权判断。

### 9.2 另一条“按原始 ZIP 内容处理”的链路

- 使用 `infolist()`，不要使用浏览后的 `namelist()`；
- 按记录/`ZipInfo` 读取，避免同名记录“按名称取最后一条”的歧义；
- 若需要目录，自行判断名称结尾 `/`，或使用共享索引的 `kind`；
- 不接收被浏览过的 `ZipFile` 对象；如果收到，先重新打开/重取 `infolist()`；
- 若必须共享，要求上游提供“浏览前快照”与“浏览后摘要”，并核对差异。

### 9.3 产品语义上要明确的几件事

1. “目录存在”是指“上传者提交了该目录记录”，还是“浏览视图里可以进入该层级”？两者必须分开命名，建议用 `submitted_dir` / `browse_dir`。
2. “空目录”是否必须由上传者显式提交？如果允许系统补出，清单必须标 `origin`，不能计入上传者记录。
3. “目录元数据”是否只对提交记录承诺？建议只对 `submitted` 承诺时间和权限；派生目录只承诺“层级可见”。
4. 重名记录如何取舍？建议清单保留所有记录，下载按 `index`/`ZipInfo`；若业务只能按名称下载，明确“最后一条生效”并标记歧义。
5. 名称以 `/` 结尾但带内容的记录如何展示/下载？建议标记 `has_payload`，不要无条件当作空目录。

---

## 10. 最小复现片段

以下片段可在项目源码目录直接运行（Python 3.12，本地 `zipp`），用于复核本报告的关键结论。

```python
import io
import zipfile
import zipp

def build(entries):
    data = io.BytesIO()
    with zipfile.ZipFile(data, "w") as zf:
        for name, content in entries:
            zf.writestr(name, content)
    return data.getvalue()

raw = build([("a.txt", b"A"), ("b/c.txt", b"C"), ("b/d/e.txt", b"E")])
zf = zipfile.ZipFile(io.BytesIO(raw), "r")
zf.filename = "mem.zip"

print("raw infolist:", [i.filename for i in zf.infolist()])
print("raw namelist:", zf.namelist())

p = zipp.Path(zf)                       # 原地改变类型并补全 namelist
print("wrapped namelist:", zf.namelist())
print("wrapped infolist:", [i.filename for i in zf.infolist()])
print("root is_dir/exists:", p.is_dir(), p.exists())
print("direct b:", zipp.Path(zf, "b").exists(), zipp.Path(zf, "b").is_dir())
print("join b:", (p / "b").exists(), (p / "b").is_dir())
print("missing/:", zipp.Path(zf, "missing/").is_dir(), zipp.Path(zf, "missing/").exists())
print("implied info lacks header_offset:", not hasattr(zf.getinfo("b/"), "header_offset"))

try:
    zf.read("b/")
except Exception as exc:
    print("read implied:", type(exc).__name__, exc)
```

预期输出（节选）：

```
raw infolist: ['a.txt', 'b/c.txt', 'b/d/e.txt']
raw namelist: ['a.txt', 'b/c.txt', 'b/d/e.txt']
wrapped namelist: ['a.txt', 'b/c.txt', 'b/d/e.txt', 'b/', 'b/d/']
wrapped infolist: ['a.txt', 'b/c.txt', 'b/d/e.txt']
root is_dir/exists: True False
direct b: False False
join b: True True
missing/: True False
implied info lacks header_offset: True
read implied: AttributeError 'ZipInfo' object has no attribute 'header_offset'
```

`inject` 顺序陷阱：

```python
raw = build([("b/c.txt", b"C")])

# A：先注入（可写对象），会写入真实目录记录
buf = io.BytesIO(raw)
z = zipfile.ZipFile(buf, "a")
zipp.CompleteDirs.inject(z)
z.close()
print([i.filename for i in zipfile.ZipFile(io.BytesIO(buf.getvalue())).infolist()])
# ['b/c.txt', 'b/']，字节数 113 -> 193

# B：先浏览同一个可写对象，再注入，什么也不会写
buf = io.BytesIO(raw)
z = zipfile.ZipFile(buf, "a")
zipp.Path(z)              # namelist 已含 b/
zipp.CompleteDirs.inject(z)
z.close()
print([i.filename for i in zipfile.ZipFile(io.BytesIO(buf.getvalue())).infolist()])
# ['b/c.txt']，字节不变
```

只读对象上先浏览再 `inject` 也不报错，但静默无效果；未浏览时则抛 `ValueError`。这是交接/自动化流程最容易误判的地方。

---

## 11. 局限与版本差异

- 本报告基于 `zipp` 4.1.2 与 CPython 3.12.3；不同 zipp 版本或 stdlib 3.13/3.14/3.15 的实现细节可能不同：
  - stdlib 3.12 的 `zipfile.Path` 没有 `inject`；
  - stdlib 3.12 的 `is_symlink()` 恒为 `False`；
  - stdlib 3.12 的 `iterdir()` 对非目录抛 `ValueError`，zipp 4.1.0 起抛 `NotADirectoryError`；
  - 各版本的 `FastLookup` 缓存实现不同，但“浏览后 `namelist()` 被补全”这一核心行为一致。
- 未覆盖：加密归档、ZIP64、多卷、Windows `altsep` 路径、并发修改同一归档、超大归档性能、符号链接目标语义。
- `_implied_dirs` 是私有实现；如果共享索引要复刻该规则，建议固定 zipp 版本或直接写入本仓库测试，避免上游改动导致两条链路的“目录层级”漂移。
- 本报告没有修改 `zipp/` 或 `tests/`，只新增本分析文件；实验脚本未放入项目目录。项目全量 `tox` 未运行，原因是当前环境缺少测试依赖。

---

## 12. 一页式检查表

- [ ] 清单生成前是否已快照 `infolist()` 与原始摘要？
- [ ] 是否把 `submitted` 与 `derived` 分成两组，并分别计数？
- [ ] 派生目录是否没有填充伪造的时间/权限/CRC？
- [ ] 下载授权是否只依赖 `submitted` 状态，而不是 `Path.exists()`？
- [ ] 是否处理了重名记录、文件/目录同名、绝对路径、`..`、带内容的 `name/`？
- [ ] 另一条链路是否使用 `infolist()`，而不是浏览后的 `namelist()`？
- [ ] 是否避免把浏览过的同一个 `ZipFile` 对象跨组件/跨进程传递？
- [ ] 如执行 `inject`，是否在浏览之前、在副本上执行，并记录了注入前快照与注入时间？
- [ ] 交接前后是否核对归档摘要与 `infolist()` 集合没有意外新增？
- [ ] 是否明确声明目录元数据只对 `submitted` 记录承诺？
