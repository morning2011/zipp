# ZIP 同名成员身份分析（zipp）

分析对象是本仓库的 `zipp.Path` / `CompleteDirs` / `FastLookup`，以及它们委托的 `zipfile.ZipFile` 行为。结论均以本机 CPython 3.12.3 的 `zipfile` 与本仓库 `zipp/__init__.py` 实测为准；文末给出可复现实验。

## 0. 结论先行

1. **浏览列表中的一项是什么：名称的一次出现，不是一个可寻址的写入。** `Path.iterdir()` 为 `root.namelist()` 的每个元素生成一个 `Path`；真实成员每条记录产生一个元素（再追加合成目录），所以同名出现 N 次就有 N 个行。但行只携带名称：它们的 `__eq__`/`__hash__`/`repr` 只取决于 `(root, at)`，且 `Path.open()` 只把名称 `self.at` 交给 `ZipFile.open()`。因此行在产生时对应“当前句柄里的某个位置”，被使用时就退化为“这个名称”，既不能区分不同写入，也不能通过 `Path` 读取较早的那份载荷。它的语义是“这个名称在中央目录中出现过”，不是“这一份载荷”。

2. **名称选择与内容版本冲突时，下载依据中央目录中该名称的最后一条记录。** `ZipFile._RealGetContents()` 按中央目录顺序逐条执行 `NameToInfo[x.filename] = x`，后写覆盖先写；`Path.read_bytes()` → `Path.open()` → `ZipFile.open(name)` → `getinfo(name)` → `NameToInfo[name]`，拿到的就是最后一条同名记录。它与审核记录、修改时间、本地文件头位置、哪个版本“更新”都无关。如果归档被重排或重打包，这个“最后一条”会静默改变。

3. **仅以“名称”为键的审核记录不能唯一确定下载内容。** 历史包允许多次写入同一路径，所以名称不是版本身份；名称路由是 last-wins，审核时看到的字节可能不是下载时返回的字节，甚至可能被后来追加的未审核记录替换。要让“保留历史版本”和“审核后内容不被替换”同时成立，审核与下载必须绑定**归档修订 + 精确成员名 + 载荷摘要**（建议再加审核时的记录序号），而不是绑定名称或列表行。

4. **不能把“列表中出现过同名项”当作“每份载荷都已审核”。** 同名 N 行在 `zipp` 下全部读到最后一份载荷：N 次点击得到 N 份相同字节，较早的载荷在 `Path` 层根本不可达。若审核 UI 用 `Path` 对象或名称做键，N 行还会在字典/集合里坍缩成 1 个键。列表还包含无后端记录的合成目录项。按名称或按列表行的“已审核”记录都不构成逐载荷的审核证据。

## 1. 身份概念先分开

ZIP 的格式层没有一个“成员唯一 ID”。可用的区分维度只有：

| 概念 | 含义 | 在 `zipfile`/`zipp` 中的对应物 |
|---|---|---|
| 名称 | 中央目录记录里的 `ZipInfo.filename` 字符串 | `namelist()`、`Path.at`、`NameToInfo` 的键 |
| 名称出现 | 该名称在中央目录里出现的第 k 次 | `namelist()` 里的第 k 个同名元素；`iterdir()` 产生的第 k 个同名 `Path` |
| 写记录 / 成员记录 | 一个本地文件头 + 其数据 + 一条中央目录项 | `infolist()` 里的一个 `ZipInfo`（`header_offset` 等字段指向它） |
| 载荷 | 该成员记录解压后的字节 | `ZipFile.open(zinfo).read()` 的返回值 |
| 归档修订 | 某一次上传/追加后的完整归档文件 | 归档文件本身，或上传服务分配的不可变修订号/整包哈希 |
| 审核键 | 审核记录绑定到哪份内容 | 本报告建议：`(archive_revision, exact_name, ordinal, payload_sha256)` |

关键点：`zipp.Path` 只保存 `(root, at)`，不保存记录序号、`header_offset`、`CRC` 或载荷摘要（`zipp/__init__.py:301-326`）。所以 `Path` 层没有“写记录身份”；只有下探到 `root.infolist()` 并用 `root.open(ZipInfo)` 才有逐记录寻址能力。

## 2. zipp 的实际行为与证据

### 2.1 浏览行的产生：按记录位置产生，但身份只是名称

`CompleteDirs.namelist()` 返回原始名称（`[data.filename for data in self.filelist]` 再加上尾部追加的 implied dirs）：

```python
# zipp/__init__.py:117-119
def namelist(self):
    names = super().namelist()
    return names + list(self._implied_dirs(names))
```

`Path.iterdir()` 直接对 `root.namelist()` 的每个元素调用 `_next`：

```python
# zipp/__init__.py:395-399
def iterdir(self):
    if not self.is_dir():
        raise NotADirectoryError("Can't listdir a file")
    subs = map(self._next, self.root.namelist())
    return filter(self._is_child, subs)
```

因此同名记录会在 `iterdir()` 里产生多个行。精确地说，一个行来自 `namelist()` 的一个元素，而 `namelist()` 的元素对真实成员按 `filelist` 每记录一个（`[data.filename for data in self.filelist]`），再追加合成目录；所以行在**产生时**对应“当前句柄中某个具体位置”，但它携带并只携带名称。行的对象身份只有 `(root, at)`：

```python
# zipp/__init__.py:316-326
def __eq__(self, other):
    if self.__class__ is not other.__class__:
        return NotImplemented
    return (self.root, self.at) == (other.root, other.at)

def __hash__(self):
    return hash((self.root, self.at))
```

实测：对同一归档中的两个 `report.txt` 记录，`iterdir()` 返回两个 `Path(None, 'report.txt')`，`a == b` 为 `True`，`hash(a) == hash(b)` 为 `True`；把它们放进字典只得到一个键；跨不同 `ZipFile` 句柄重建的同名 `Path` 则因 `root` 不同而不相等。

`Path.open()` 只传名称：

```python
# zipp/__init__.py:328-346
def open(self, mode='r', *args, pwd=None, **kwargs):
    ...
    if self.is_dir():
        raise IsADirectoryError(self)
    zip_mode = mode[0]
    if zip_mode == 'r' and not self.exists():
        raise FileNotFoundError(self)
    stream = self.root.open(self.at, zip_mode, pwd=pwd)
    ...
```

这就是“列表行不是写记录身份”的直接原因：行上没有可供 `open` 选择的记录参数，`self.at` 始终只是名称。

### 2.2 名称怎么解析到字节：最后一条同名中央目录记录

`Path.exists()` 用名称集合，`is_dir()` 只看末尾 `/`，`is_file()` 是“存在且不是目录”：

```python
# zipp/__init__.py:386-393
def is_dir(self):
    return not self.at or self.at.endswith("/")

def is_file(self):
    return self.exists() and not self.is_dir()

def exists(self):
    return self.at in self.root._name_set()
```

`_name_set()` 是 `set(self.namelist())`（`zipp/__init__.py:121-122`），所以两个同名文件行都 `exists()`、都 `is_file()`；同名目录记录也各自成行。

真正取字节时，`CompleteDirs` 继承自 `zipfile.ZipFile`，`root.open(self.at)` 走 `ZipFile.open(name)`；`ZipFile._RealGetContents()` 在解析中央目录时逐条赋值：

```text
self.filelist.append(x)
self.NameToInfo[x.filename] = x
```

后一条覆盖前一条。于是：

```text
Path('material.pdf').read_bytes()
  -> ZipFile.open('material.pdf')
  -> ZipFile.getinfo('material.pdf')
  -> NameToInfo['material.pdf']      # 最后一次赋值的那条记录
```

实测（归档中依次写入 `material.pdf` 的 `APPROVED-v1`、`other.txt`、`material.pdf` 的 `UNREVIEWED-v2`）：

| 读取方式 | 返回 |
|---|---|
| 列表第 0 行 `Path('material.pdf').read_bytes()` | `b'UNREVIEWED-v2'` |
| 列表第 2 行 `Path('material.pdf').read_bytes()` | `b'UNREVIEWED-v2'` |
| `ZipFile.read('material.pdf')` | `b'UNREVIEWED-v2'` |
| `ZipFile.open(infolist()[0]).read()`（按记录） | `b'APPROVED-v1'` |
| `ZipFile.open(infolist()[2]).read()`（按记录） | `b'UNREVIEWED-v2'` |

所以**列表第 0 行并不是第 0 条记录的内容**。它只是名称 `material.pdf` 的一次出现，读取时仍由名称路由到第 2 条记录。

同样地，`getinfo(name)` 返回的元数据也是最后一条记录；`Path.is_symlink()` 通过 `getinfo(self.at)` 取 `external_attr`（`zipp/__init__.py:404-410`），所以如果第一条记录是符号链接、第二条是普通文件，浏览得到的是“不是符号链接”，而第一条记录的链接属性和载荷不会被名称路由暴露。

### 2.3 行数不等于记录数：合成目录与文件/目录同名

- `CompleteDirs._implied_dirs()`（`zipp/__init__.py:111-115`）会把由子项隐含的父目录追加到 `namelist()`。例如归档只有 `a/x.txt` 一条记录时，包上 `zipp.Path` 后（底层类型被改为 `FastLookup`/`CompleteDirs`）的 `namelist()` 是 `['a/x.txt', 'a/']`，而 `infolist()` 仍只有 `a/x.txt` 一条。根目录 `iterdir()` 显示的是合成的 `a/` 行；该行没有对应的物理成员记录（`getinfo('a/')` 是新建的 `ZipInfo`，本机 `ZipFile.open('a/')` 甚至因缺少 `header_offset` 抛 `AttributeError`）。
- 同名文件与目录同时存在时，`resolve_dir()` 的规则是“只有名称本身不在名称集合、而 `name + '/'` 在集合时才补斜杠”：

```python
# zipp/__init__.py:124-132
def resolve_dir(self, name):
    names = self._name_set()
    dirname = name + '/'
    dir_match = name not in names and dirname in names
    return dirname if dir_match else name
```

因此裸名称 `q` 在 `q` 与 `q/` 都存在时解析为文件，目录必须带 `/` 访问。两者是不同记录，不能用一个列表行代表。

- 名称不做路径规范化。实测 `r.txt`、`./r.txt`、`R.TXT` 是三个不同的名称；`./r.txt` 还会额外生成一个 `./` 合成目录行。若审核 UI 显示前做了 `normpath`/大小写折叠，就可能把不同记录展示成同一个“同一路径”，从而把不同载荷当成同一份。

### 2.4 时间戳、顺序与追加：last-wins 不是“最新版本”

中央目录顺序才是解析顺序。实测构造“时间戳更新的记录在前、时间戳更旧的记录在后”的归档：

```text
infolist: r.txt (2027-01-01), x.txt (2026-01-01), r.txt (2026-01-01)
```

名称路由返回的是**时间戳更旧、但在中央目录中最后**的 `OLDER-TIMESTAMP`。所以不能用 `date_time` 选版本，也不能假设后写记录一定更晚；唯一可靠的是归档结构中的实际顺序/记录本身。

`zipfile` 以 append 方式再写同名成员时，旧记录字节仍在，但新的中央目录项排在后面，fresh handle 的 `NameToInfo` 指向新记录：

```text
append 前：namelist = ['spec.pdf']，read('spec.pdf') = b'APPROVED'
append 后：namelist = ['spec.pdf', 'spec.pdf']，read('spec.pdf') = b'UNREVIEWED'
           open(infolist()[0]) = b'APPROVED'
```

如果把两个完整 ZIP 直接拼接，`zipfile` 通过最后一个 EOCD 定位中央目录，前一个归档的中央目录不会被读入 `filelist`：`namelist` 只剩后一个归档的记录，名称路由直接返回后一个归档的载荷。历史版本在浏览层完全不可见。

### 2.5 句柄与缓存：审核时的列表可能不是下载时的归档

`Path.__init__` 在只读 handle 上把类型变为 `FastLookup`：

```python
# zipp/__init__.py:154-159
if not isinstance(source, zipfile.ZipFile):
    return cls(source)
source.__class__ = cls if 'r' in source.mode else CompleteDirs
return source
```

`FastLookup.namelist()` 使用 `cached_property` 缓存（`zipp/__init__.py:178-190`）。实测：

1. 用只读 handle 打开归档，`iterdir()` 得到审核时的 `['material.pdf']`，读得 `APPROVED-v1`，缓存住。
2. 用另一个 handle 以 append 追加 `UNREVIEWED-v2` 到同一归档。
3. 旧 handle 的 `Path` 仍读 `APPROVED-v1`（它的 `filelist`/`NameToInfo`/缓存都是打开时快照）；新打开的 handle 的 `read('material.pdf')` 读 `UNREVIEWED-v2`。

`tests/test_path.py::test_mutability` 覆盖的是“通过同一个可写 handle 修改”的场景，不覆盖外部 handle 的追加；审核系统不能指望旧 `Path` 自动刷新。下载结果因此还取决于“用哪个 handle、在什么时刻打开”，这本身就是审核记录无法唯一固定的来源之一。

### 2.6 记录级读取能力与它的边界

`ZipFile.open(zinfo)` 确实能按 `ZipInfo` 精确读取某条记录，并会校验本地文件头中的名称是否一致、读取结束时校验 CRC。实测：

```text
z = ZipFile(归档)
z.open(z.infolist()[0]).read()   # 第一条记录的载荷
z.open(z.infolist()[2]).read()   # 第三条同名记录的载荷
```

但这不是持久身份：

- `ZipInfo.header_offset` 是位置，不是内容 ID。重新打包/重排后偏移会变化。用旧 `ZipInfo` 打开新归档可能因本地文件头名称不同而抛 `BadZipFile`，也可能因 CRC 不同而在读取末尾抛 `BadZipFile`；如果恰好构造出“同名、同偏移、同 CRC32、不同内容”的记录，CRC 校验并不能保证是原来那份载荷（CRC32 不是抗碰撞的内容身份）。
- `zipp.Path` 没有任何公开方法按 `ZipInfo` 或记录序号读取；`Path.open()` 只有名称入口。要用记录级读取，必须拿到 `Path.root`（它是 `FastLookup`/`CompleteDirs`，即 `ZipFile` 子类）后使用 `root.infolist()` 和 `root.open(zinfo)`，或者自己封装一个 record-aware 的视图。

## 3. 审核记录能否唯一确定下载内容？

### 3.1 不同审核键的能力对照

| 审核记录里保存的键 | 下载能否唯一确定 | 能否证明审核过哪份载荷 | 主要失效原因 |
|---|---|---|---|
| 仅 `name` | 否 | 否 | 别名路由 last-wins；后追加覆盖；CD 重排翻转；同名 N 条只可达最后一条 |
| `name` + 列表序号 k | 否（`Path` 也不支持按 k 读，序号来自 CD 位置） | 否 | CD 顺序可被重排/重打包；序号不是 ZIP 原生身份 |
| 审核时抓取的 `ZipInfo`（offset + CRC + size） | 仅当归档修订被冻结且不发生重打包/重排时，可精确读回该记录；跨修订/重打包失去意义 | 仅当审核读取也走 `open(ZipInfo)`；若审核读的是 `Path(name)`，则不能证明读的是该记录 | offset 是位置不是内容 ID；重打包/重排后偏移改变；CRC32 与 size 组合不是抗碰撞的内容身份 |
| `archive_revision + exact_name + ordinal + payload_sha256` | 是 | 是 | 需要应用层记录摘要并在下载时复核；不依赖名称最后一条 |

结论：**名称不是版本身份，列表行也不是记录身份。** 审核记录至少必须保存载荷摘要，最好同时保存归档修订与记录序号；仅凭名称或“列表里出现过同名项”无法唯一确定下载内容，也无法证明 N 份载荷都看过。

### 3.2 名称选择与内容版本冲突时，下载依据哪份记录

在 `zipp`/`zipfile` 的名称路由下，答案是：

> 下载依据**用于执行下载的那个 `ZipFile` 句柄中、该名称在中央目录里最后出现的那条记录**。

这个“最后一条”由 `_RealGetContents()` 的解析顺序决定，而不是由审核记录、修改时间、文件大小或版本号决定。具体分支：

1. **同一归档内同名多条、没有重排**：最后写入（最后出现在中央目录）的记录胜出；前面同名记录只有 `open(infolist()[k])` 能读到，`Path`/`read(name)` 读不到。
2. **审核后对同一归档 append 了新版本**：fresh 下载句柄读新版本；旧审核句柄仍读旧版本。二者结果不同，取决于句柄/时刻。
3. **归档被重排或重打包**：最后一条可能换成任何一条；名称路由翻转为该条，哪怕内容更旧。
4. **文件与目录同名**：裸名称给文件记录，带 `/` 给目录记录。
5. **完整归档被拼接**：只有最后一个归档的中央目录可见，名称路由给最后一个归档中的记录；前面的历史归档不参与名称解析。
6. **合成目录名**：列表里可能有该行，但没有物理载荷；按名称取内容会失败或得到目录语义，不能当成材料记录。

### 3.3 为什么“同名列表项都出现过”不等于“每份载荷都审核过”

设归档里 `r.txt` 有两条记录：`P0`（审核时想批准的旧版）和 `P1`（后来写入的新版）。`iterdir()` 会产生 2 个同名行。实际情况是：

- 行 0 和行 1 的 `Path` 相等且同哈希；`Path.read_bytes()` 两次都返回 `P1`。
- 审核员把两行都点开、都标记“已读”，实际看到的是两遍 `P1`；`P0` 从未在浏览层出现。
- 若审核系统用 `Path` 作为字典键，两行坍缩为一个键，只留下 1 条“已审核”；若用名称作为键，也只留下 1 条。
- 若审核系统按列表序号记录，序号来自中央目录位置；重排/重打包可以改变序号对应的载荷，而 `Path` 又无法按序号读取，事后无法复核。
- 列表里还可能有合成的 `d/` 行（没有后端载荷），以及 `./r.txt` 这类与 `r.txt` 不同的原始名称；把“出现在列表”当作审核覆盖会把这些也算进去。

因此，“审核覆盖 N 份载荷”必须有 N 个**可独立读取、可独立摘要**的记录键；名称出现次数或列表行数只能证明名称出现过，不能证明每份字节被审核。反过来说，如果每个名称只保留一个审核状态，那么在存在同名多记录时，该状态最多对应“名称路由当时解析到的那一份”，不覆盖其余记录。

## 4. 让“保留历史版本”与“审核后内容不被替换”同时成立的身份方案

两个目标并不矛盾，矛盾来自用名称同时充当“版本身份”和“审核身份”。方案是把二者拆开：

- **历史版本身份**：归档修订 + 物理成员记录（精确名称 + 记录序号 + 载荷摘要）。
- **审核/下载身份**：审核时对某条物理记录的不可变引用，核心是载荷摘要；下载按摘要解析，绝不按名称 last-wins 兜底。

### 4.1 建议的记录键

审核一条材料时，从 `Path.root.infolist()`（或 `ZipFile.infolist()`）枚举物理记录，而不是从 `iterdir()` 枚举行。对每条记录生成：

```text
RecordKey = {
  archive_revision: "<该次上传的不可变修订号，或整包 SHA-256>",
  exact_name:       "<ZipInfo.filename 原始字符串，不做 normpath/casefold>",
  ordinal:          <该修订中 infolist() 里的 0-based 序号>,
  payload_sha256:   "<解压后载荷的 SHA-256>",
  size:             <file_size>,
  crc32:            "<CRC 值，仅作快速筛选/辅助校验，不作身份>",
  header_offset:    <仅作调试提示，不作身份>
}
```

其中：
- `archive_revision` 固定归档快照，避免“审核后归档被追加/重写”改变记录集合。
- `exact_name` 用 ZIP 原始名称，避免 `./r.txt` 与 `r.txt`、大小写变体被 UI 合并。
- `ordinal` 用于回答“审核的是哪一次写入”，并在同一修订内区分发生完全相同字节的多个写入；它不是下载内容的最终保障。
- `payload_sha256` 是内容身份；即使归档被重打包、顺序改变、offset 改变，也能找到同一字节内容。

### 4.2 浏览/审核列表

1. **数据源必须是 `infolist()`，不是 `Path.iterdir()`。** `infolist()` 每个 `ZipInfo` 对应一条物理记录；`iterdir()` 的行是名称出现，且会混入 synthetic dirs。
2. 每一行显示 `(ordinal, exact_name, size, date_time, sha256)`；同名多条记录必须显示为多行且带不同的摘要/序号，不能合并。
3. 行上的“审核通过”操作写 `RecordKey`，不写名称布尔值。批量“同名全部审核”必须展开为逐 `RecordKey` 的显式操作，并在 UI 中显示实际记录数。
4. 合成目录行（不在 `infolist()` 中的名称）标记为“目录/无载荷”，不允许作为材料审核对象。
5. 审核时的读取必须走记录级读取：

```python
record = zf.infolist()[ordinal]
with zf.open(record) as stream:
    payload = stream.read()
digest = hashlib.sha256(payload).hexdigest()
assert digest == shown_digest
```

不要用 `Path(exact_name).read_bytes()` 做审核读取；那会回到名称 last-wins。

### 4.3 下载

下载端点接收 `RecordKey`（或至少接收“名称 + 摘要/版本选择”），不接收裸名称：

1. 若审核时已将载荷复制到不可变对象存储（推荐，键为 `payload_sha256`），直接按摘要取 blob，校验摘要后返回。归档后续如何追加/重打包都不影响已审核内容的可下载性。
2. 若必须从 ZIP 现场读取，则打开该 `archive_revision` 的归档，枚举 `infolist()`，筛选 `exact_name`，再用 `size`/`crc32` 做快速过滤，最后用 `payload_sha256` 确认。只有摘要完全匹配才返回；没有匹配或摘要不一致时 **fail closed**（404/409/410），不得回退到 `read(name)` 的最后一条记录。
3. 若同一名称同一摘要存在多条记录，字节内容相同，返回任一即可；若需要审计“具体哪次写入”，再要求 `archive_revision + ordinal` 也匹配，否则仅返回“内容等价”并记录实际序号。
4. 对“审核通过名称开放下载”的名称入口，如果该名称在当前修订里存在未审核记录，应返回“存在多个版本/需选择版本”的显式错误，而不是隐式选择最后一条。名称入口最多只能列出所有已审核的 `RecordKey` 供选择。

### 4.4 保留历史版本

- 上传/追加时保留所有物理记录，**不要按名称去重**。去重同名版本正是丢失历史、并让审核记录无法逐份对应的根源。若存储层需要去重，只能按 `payload_sha256` 去重完全相同字节，且保留每条写入的 `(revision, ordinal, name, metadata)`。
- 保留每次上传的完整归档修订（内容寻址或上传序号），不覆盖旧修订；历史版本索引可由 `infolist()` 重建：`exact_name -> [(revision, ordinal, sha256, size, ts, 审核状态)]`。
- 若必须重打包，不能删除或重排已审核记录；更好的做法是“已审核归档不再重写”，或重写后原子更新索引并重新计算每条记录的摘要，旧修订继续保留。
- 审核通过的载荷建议复制到 WORM/不可变 blob 存储，`payload_sha256` 为对象键；这是对“审核后内容不被替换”最强的一层保障。

### 4.5 不变式（落地时用于验收）

1. 每个可下载的已审核材料都有一个 `RecordKey` 含 `payload_sha256`；不存在只有名称的审核通过记录。
2. 下载时重新计算载荷摘要；不匹配、记录缺失、归档修订不匹配时 fail closed，禁止名称 last-wins 回退。
3. 审核列表以 `infolist()` 为准；`iterdir()`/`namelist()` 只用于导航，不用于证明载荷存在或审核覆盖。
4. 合成目录、`./name` 变体、文件/目录同名在 UI 中显式区分，不折叠成同一路径。
5. 审核时固定归档修订（快照或整包摘要）；后续上传是新修订，不改变已审核记录的可下载字节。
6. 审计记录保存审核时实际读取的 `(revision, ordinal, exact_name, sha256)`，可事后逐份复核。

### 4.6 与 zipp 的关系

该方案不需要修改 `zipp`：`Path.root` 本身是 `ZipFile` 子类，`root.infolist()` 与 `root.open(ZipInfo)` 已足够做记录级读取和摘要。`zipp` 的 `Path` 不适合承担身份键，这是 `zipfile` 名称路由语义的自然结果；而按 `(meta)/agents/stdlib.md`，`zipp` 与 CPython `zipfile.Path` 需保持同步，不应为了审核系统的需求单方面改变名称路由语义。正确做法是在审核/下载应用层增加 record-aware 包装，保持 `Path` 的现有行为。

## 5. 对照总结

| 问题 | 答案 |
|---|---|
| 浏览列表一项代表什么？ | 名称在列表中的一次出现：产生时对应当前句柄中某条中央目录项（或合成目录），被读取时只按名称路由；不是可寻址的写入身份。同名行的 `Path` 相等且同哈希。 |
| 名称与内容版本冲突时按哪份记录下载？ | 当前下载句柄中该名称在中央目录里的**最后一条记录**（`NameToInfo` 最后赋值），不是审核记录、不是时间戳最新。 |
| 审核记录能唯一确定内容吗？ | 仅名称键：不能。名称+序号：不能稳定复核。`ZipInfo`/offset+CRC：仅当冻结修订、不重打包/重排、且审核读取本身走记录级时可靠。`archive_revision + exact_name + ordinal + payload_sha256`：可以。 |
| 同名列表项是否等于逐份载荷审核？ | 不是。N 个同名行全部读到最后一份载荷，早先载荷在 `Path` 层不可达；字典/集合还会把行坍缩成一个键。必须按 `infolist()` 的物理记录逐份读取和摘要。 |
| 两个目标如何同时成立？ | 保留所有归档修订和所有物理记录（不按名称去重）；审核绑定 `RecordKey` 与载荷摘要；下载按摘要/记录解析并 fail closed；已审核载荷复制到不可变存储。 |

## 6. 可复现实验

以下脚本均只读/构造临时归档，不修改仓库文件。`zipp` 从本仓库导入。

### 6.1 同名多记录：列表行全部读到最后一条

```python
import io, zipfile, zipp

def build(entries):
    buf = io.BytesIO()
    with zipfile.ZipFile(buf, 'w') as zf:
        for name, payload in entries:
            zf.writestr(name, payload)
    return zipfile.ZipFile(io.BytesIO(buf.getvalue()))

zf = build([
    ('material.pdf', b'APPROVED-v1'),
    ('other.txt', b'x'),
    ('material.pdf', b'UNREVIEWED-v2'),
])
path = zipp.Path(zf)
rows = list(path.iterdir())
for i, row in enumerate(rows):
    print(i, row.at, row.read_bytes())

# 实测：
# 0 material.pdf b'UNREVIEWED-v2'
# 1 other.txt    b'x'
# 2 material.pdf b'UNREVIEWED-v2'
# 按记录读取：
print(zf.open(zf.infolist()[0]).read())  # b'APPROVED-v1'
print(zf.open(zf.infolist()[2]).read())  # b'UNREVIEWED-v2'
print(zf.read('material.pdf'))           # b'UNREVIEWED-v2'
```

### 6.2 Path 相等/哈希坍缩与跨句柄不相等

```python
import io, zipfile, zipp

buf = io.BytesIO()
with zipfile.ZipFile(buf, 'w') as z:
    z.writestr('material.pdf', b'APPROVED-v1')
    z.writestr('other.txt', b'x')
    z.writestr('material.pdf', b'UNREVIEWED-v2')
data = buf.getvalue()

zf1 = zipfile.ZipFile(io.BytesIO(data))
zf2 = zipfile.ZipFile(io.BytesIO(data))

rows = list(zipp.Path(zf1).iterdir())
a, b = rows[0], rows[2]
print(a == b, hash(a) == hash(b))             # True True
print(len({a: 'approved', b: 'approved'}))    # 1（两个同名行坍缩成一个键）
print(zipp.Path(zf1, 'material.pdf') == a)    # True（同句柄重建仍相等）
print(zipp.Path(zf1, 'material.pdf') == zipp.Path(zf2, 'material.pdf'))  # False（root 不同）
```

实测：同句柄内同名行 `a == b`、`hash` 相同，作为字典键只得到 1 个键；跨句柄重建的 `Path` 为 `False`，因为 `Path.__eq__` 比较 `(root, at)`，`root` 是不同 `ZipFile` 实例。

### 6.3 审核后 append：名称路由变化，旧句柄仍是快照

```python
import os, tempfile, zipfile, zipp

d = tempfile.mkdtemp()
f = os.path.join(d, 'upload.zip')
with zipfile.ZipFile(f, 'w') as z:
    z.writestr('material.pdf', b'APPROVED-v1')

zf = zipfile.ZipFile(f)
rows = list(zipp.Path(zf).iterdir())
print([(r.at, r.read_bytes()) for r in rows])       # [('material.pdf', b'APPROVED-v1')]
approved = zf.getinfo('material.pdf')               # 审核时记录

with zipfile.ZipFile(f, 'a') as z:
    z.writestr('material.pdf', b'UNREVIEWED-v2')

fresh = zipfile.ZipFile(f)
print(fresh.read('material.pdf'))                   # b'UNREVIEWED-v2'
print([(r.at, r.read_bytes()) for r in zipp.Path(fresh).iterdir()])
# [('material.pdf', b'UNREVIEWED-v2'), ('material.pdf', b'UNREVIEWED-v2')]
print(fresh.open(approved).read())                  # b'APPROVED-v1'（append 未移动旧记录）
```

注意：`fresh.open(approved)` 能读到旧记录，是因为 append 没有改变旧记录的 `header_offset`；重打包后不保证。

### 6.4 中央目录重排即可翻转名称路由

取 6.1 的归档，解析中央目录，把两条 `material.pdf` 记录的位置互换（本地头和载荷不动，只重写中央目录块）。重排后 `namelist` 仍是 `['material.pdf', 'other.txt', 'material.pdf']`，但：

```text
重排前 read('material.pdf') -> b'UNREVIEWED-v2'
重排后 read('material.pdf') -> b'APPROVED-v1'
```

旧 `ZipInfo`（header_offset 指向原记录）仍读 `APPROVED-v1`；各成员记录本身的载荷都没有变，变的是它们在中央目录里的先后顺序。可见名称路由由 CD 顺序决定，且顺序可以独立于内容修改。

### 6.5 合成目录行与显式目录

```python
zf = build([('d/x', b'1'), ('d/x', b'2')])
path = zipp.Path(zf)
print(zf.namelist())        # ['d/x', 'd/x', 'd/']
print(len(zf.infolist()))   # 2
print([r.at for r in path.iterdir()])  # ['d/']（根目录只显示合成目录）
```

`d/` 不在 `infolist()` 中；`root.getinfo('d/')` 返回新建的 `ZipInfo`，本机 `root.open('d/')` 抛 `AttributeError: 'ZipInfo' object has no attribute 'header_offset'`。名称 `d/x` 的两条记录都读第二份载荷。

### 6.6 名称原始性：`./r.txt` 与大小写

```python
zf = build([('r.txt', b'A'), ('./r.txt', b'B'), ('R.TXT', b'C')])
print(zf.namelist())  # ['r.txt', './r.txt', 'R.TXT', './']
```

`./r.txt` 是独立记录，且额外产生 `./` 合成目录；裸 `r.txt` 仍按精确名称路由到 `r.txt`。审核 UI 若规范化名称，会混淆这些记录。

## 7. 主要代码位置

- `zipp/__init__.py:111-119`：`CompleteDirs._implied_dirs()` / `namelist()`（追加合成目录，不去重原始同名记录）。
- `zipp/__init__.py:121-143`：`_name_set()`、`resolve_dir()`、`getinfo()`（名称集合、文件/目录解析、implied dir 的 `ZipInfo`）。
- `zipp/__init__.py:154-190`：`FastLookup.make` 与缓存式 `namelist`（只读句柄的列表快照）。
- `zipp/__init__.py:316-326`：`Path.__eq__` / `__hash__`（身份只有 `(root, at)`）。
- `zipp/__init__.py:328-346`：`Path.open()`（把 `self.at` 原样交给 `ZipFile.open`）。
- `zipp/__init__.py:386-399`：`is_dir()` / `is_file()` / `exists()` / `iterdir()`（名称集合与名称列表驱动）。
- `zipp/__init__.py:404-419`：`is_symlink()` / `glob()`（仍经名称/`getinfo`）。
- `zipfile.ZipFile._RealGetContents`：按中央目录顺序 `filelist.append(x)` 与 `NameToInfo[x.filename] = x`，最后赋值覆盖先赋值。
- `zipfile.ZipFile.namelist()` / `getinfo()` / `open(name)` / `open(ZipInfo)`：分别是名称列表、名称到 `NameToInfo`、名称路由、记录级 `header_offset` 读取。

最终结论：留下历史版本本质上要求“名称 → 多记录”存在且不可折叠；而审核后不被替换要求“审核记录 → 具体载荷”不可歧义。把审核键从名称升级为 `archive_revision + exact_name + ordinal + payload_sha256`，并在下载时按载荷摘要复核、失败即拒绝，两个目标即可同时成立；若继续用 `Path(name)` 或 `ZipFile.read(name)` 作为已审核材料的下载路径，则名称 last-wins 会让任何同名后写记录替换审核内容。
