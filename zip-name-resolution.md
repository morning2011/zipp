# ZIP 名称解析与身份一致性分析

分析对象：上传接收 → `zipp.Path` 展示 → 规范化展示路径后保存授权 → 按路径打开成员，这条链路能否保证
**展示项、授权记录、实际打开的成员**始终指向同一份内容。

结论先行：

1. **不能保证。** 在无约束的外部上传（尤其是 Windows 客户端生成的 ZIP）面前，这条链路只具备“路径便利视图”级别的
   一致性，不具备“记录身份”级别的一致性。已有多种合法 ZIP 构造会让三个环节各自解析出不同的成员。
2. 当客户端路径习惯与归档成员命名冲突时，**应保留归档成员的字面身份**（中央目录中该条目的原始名字，以及条目定位），
   **不应**把客户端习惯（反斜杠拆分、大小写折叠、Unicode 规范化、`..` 解析）写进身份。客户端习惯只允许作为展示投影。
3. 字面名本身重复时，名字不足以承担身份，**必须再降一级到条目定位**（中央目录序号 / `header_offset`）。
4. 服务端兼容已有上传包的办法是：**只读、不重写、不改名、不注入目录项**，从中央目录为每个条目生成清单，
   授权与打开都引用清单中的条目；展示层允许规范化投影，但投影必须可回指到唯一条目，无法唯一回指就不合并、不猜。
5. 安全边界是 **(归档摘要, 条目定位)** 这个数据身份，**不是**任何显示字符串。`zipp.Path.filename`、`str(Path)`、
   `relative_to()` 和 `normpath()` 产出的都是宿主路径形状的展示串，既可能逃出归档目录，也可能把两个不同成员折叠成一个。

这是服务分层问题，不是 zipp 的缺陷。`zipp/` 与 CPython `zipfile.Path` 字节级同步（见 `(meta)/agents/stdlib.md`），
不应为了业务命名策略修改 `zipp`；修复应发生在服务端。上传/权限服务代码不在本仓库，下面所有关于
`zipfile`/`zipp` 的行为均直接来自本仓库代码（`zipp/__init__.py`）与当前 Python 3.12 标准库实现，并附实测输出。

---

## 1. 事实基础：ZIP 是“条目清单”，不是“路径树”

ZIP 中央目录是**扁平的条目记录序列**。每条记录带一个名字字节串、偏移、CRC、大小等；格式并不禁止：

- 多个条目使用完全相同的名字；
- 名字以 `/` 结尾但带内容；
- 名字中含 `\`、`..`、`./`、绝对路径形状、重复分隔符；
- 大小写或 Unicode 规范化后相同、但字节不同的名字。

`zipfile` 在其上又建了一个**有损索引**：`_RealGetContents` 执行 `self.NameToInfo[x.filename] = x`，
同名条目后者覆盖前者；`getinfo(name)` / `open(name)` 走这个索引。`zipp.Path` 再在其上建了一个**有损视图**：
路径身份是 `(root, at)`（`zipp/__init__.py:316-326`），`at` 就是条目名字串（或由其推导的目录名），
所有“路径语义”都只是字符串操作：

- `is_dir()` 只看结尾是否为 `/`（`zipp/__init__.py:386-387`）；
- `exists()` 只查缓存的 `namelist()` 集合（`zipp/__init__.py:392-393`、`:121-122`、`:185-190`）；
- `iterdir()` 用 `posixpath.dirname(at.rstrip('/'))` 做字符串父子判断（`zipp/__init__.py:380-381`、`:395-399`）；
- `joinpath()` 是 `posixpath.join(at, ...)` + `resolve_dir`（`:434-436`、`:124-132`），不清理 `..`；
- `relative_to()` 直接对 `str()` 做 `posixpath.relpath`（`:424-425`）；
- `__str__()` / `filename` 把归档文件名与 `at` 用 `posixpath.join` / `pathlib.Path.joinpath` 拼成宿主路径形状（`:427-429`、`:368-369`）。

因此“展示项 = 授权键 = 打开目标”不是天然成立的，需要额外假设。至少需要：

1. 选定的键函数下，所有条目唯一；
2. 键函数与**读取归档的操作系统无关**，且由归档内容决定；
3. 目录是真实条目，或“目录解析为 `name/`”在展示与打开两侧一致；
4. 名字中没有 `.`、`..`、绝对路径、空组件、重复分隔符、尾随 `/` 与同名文件并存；
5. 展示字符串从不被当作归档键，也从不被当作宿主文件系统路径；
6. 展示快照与打开发生在同一份归档字节上。

Windows 客户端包和不可信上传可以违反其中任何一条。下面逐类给出实测结果。

---

## 2. 三个环节各自的身份解析

| 环节 | 实际使用的标识 | 合并/丢失规则 |
| --- | --- | --- |
| 展示（`iterdir`/`glob`/`rglob`） | `Path(root, at)`，`at` 来自 `namelist()`（含推导目录） | 同名多条目都能列出，但 `Path.__eq__`/`hash` 只看 `(root, at)`，在集合/字典中折叠为 1 个 |
| 授权（“展示路径规范化后保存”） | 展示字符串经 `normpath` / `relative_to` / `PurePosixPath` | `..`、`./`、`//`、尾随 `/`、反斜杠（若按 Windows 规范化）全部折叠；可能逃出前缀；`relative_to` 的结果还取决于归档存储路径与进程 CWD |
| 打开（`zipp.Path.open`） | `ZipFile.open(at)` → `getinfo(at)` → `NameToInfo[at]` | **同名后者覆盖前者**（last-wins）；名字一旦被规范化，打开的是另一个条目 |

三者不是同一套规则：展示可以出现 N 行，授权键可能把它们折叠成 1 个，打开只能命中 1 个且通常是最后一个。
只要输入中出现任何“多对一”或“一对多”，不变量即被破坏。

### 2.1 对应到“接收 → 展示 → 授权 → 打开”这条业务链路

设展示层一次 `iterdir()` 得到行集合 `D`，权限模块把每行的“展示路径”经函数 `g`（`normpath`/`relative_to`/
`PurePosixPath` 等）保存为授权键，下载时按该键打开。要保证三方一致，需要 `g` 在 `D` 上单射，且
`open(g(d))` 与 `d` 自身读出的成员相同。实测已经出现如下失效：

- `g` 不单射：`foo/`（目录行）与 `foo`（文件行）都映射到 `foo`；`foo/../bar.txt` 与 `bar.txt` 都映射到
  `bar.txt`；`./a.txt` 与 `a.txt` 都映射到 `a.txt`；`a//b.txt` 与 `a/b.txt` 都映射到 `a/b.txt`。
- `open(g(d))` 与 `d` 不一致：`foo/` 行实际打开文件 `foo`；`foo/../bar.txt` 行打开 `bar.txt`；
  `/etc/passwd` 行的 `g(d)` 根本不存在。
- 行身份不可区分：重名条目的两行 `Path` 相等且都打开最后一个条目。
- 行集合本身不可移植：反斜杠名字在 Windows 上被读成另一个名字，跨平台展示不同。

因此该链路的一致性不是“实现细节问题”，而是**身份定义缺失**：三段分别以“显示名 / 规范化字符串 /
名字索引”当作身份，而 ZIP 的真实身份是中央目录条目。

---

## 3. 破坏一致性的具体类别（均已实测）

以下实测在 Python 3.12.3 / Linux（POSIX 读取）下完成；Windows 读取路径通过把 `zipfile.os.sep` 置为 `\`、
`zipfile.os.altsep` 置为 `/` 触发同一段 `_sanitize_filename` 代码模拟，结论与真实 Windows 读取一致。

### 3.1 中央目录重名（最基础的一类）

构造：`dup.txt` 写入两次，内容 `FIRST`、`SECOND`。

```
namelist(): ['dup.txt', 'dup.txt']
ZipFile.read('dup.txt')            -> b'SECOND'
ZipFile.open(infolist()[0])        -> b'FIRST'
ZipFile.open(infolist()[1])        -> b'SECOND'
iterdir(): 2 个 Path，at 都是 'dup.txt'，两个都读出 b'SECOND'
Path 相等？True；hash 相等？True；放进 dict 后 size == 1
```

- 展示层面“有两项”，但两个展示项**都打开第二个条目**，第一个条目只能通过 `ZipInfo` 读取。
- 若授权键是 `dup.txt`，授权无法区分两条记录：用户看到的第一行内容和实际打开内容不是同一份。
- 不同展示实现（按 `namelist` 序号 vs 按去重后的集合）会给出不同的“第几行对应哪份内容”。
- 显式目录条目 `d/` 写两次同理：`iterdir` 列出两行 `d/`，`zipfile.read('d/')` 命中最后一个。

### 3.2 同名文件与同名目录并存

构造：条目 `foo`（内容 `FILEBODY`）与 `foo/bar.txt`（隐含或显式目录 `foo/`）。

```
iterdir():  'foo'（文件） 与 'foo/'（目录）两行
(root/'foo').filename        -> 'uploads/upload.zip/foo'
Path(root,'foo/').filename   -> 'uploads/upload.zip/foo'      # 完全相同的显示路径
relative_to(root)            -> 'foo' 与 'foo'                 # 规范化后相同
类似 normpath 的键            -> 'foo' 与 'foo'                 # 相同
按该键打开                    -> 文件 'foo' 的内容 FILEBODY
(root/'foo').is_dir()        -> False
```

`foo/` 这一行的 `.name` 是 `foo`（`_base()` 用 `PurePosixPath` 去掉尾斜杠，`zipp/__init__.py:348-349`），
把展示名再 `joinpath` 回去会重新命中**文件**：

```
(p / row_dir.name) -> at 'foo'，is_dir False，读出 FILEBODY
```

即“展示为目录、授权键为 `foo`、实际打开为文件”。另外带内容的 `d/` 行（见 3.6）展示为目录且
`Path.open` 直接抛 `IsADirectoryError`，而 `zipfile.read('d/')` 能读出载荷。

### 3.3 反斜杠：**同一个归档，不同读取平台展示出不同条目**

Windows 客户端产生的归档可能把 `a\b.txt` 原样写入。ZIP 规范要求 `/` 为分隔符，`\` 只是名字里的普通字符；
`zipfile` 读取时 `_sanitize_filename` 按**读取方的** `os.sep`/`os.altsep` 把分隔符替换成 `/`：

```
POSIX 读取： namelist ['dir\\x.txt', 'dir/x.txt']     # 两个不同成员
Windows 读取： namelist ['dir/x.txt',  'dir/x.txt']    # 两个条目、同一个名字
             NameToInfo 只有 1 个键
             按名字读 -> 'POSIX'（后者，last-wins）
             open(ZipInfo[0]) -> 'WIN'，open(ZipInfo[1]) -> 'POSIX'
             orig_filename 仍分别为 'dir\\x.txt' 与 'dir/x.txt'
```

- 展示内容取决于服务端跑在哪个 OS；这是**读取方平台属性**，不是归档属性。
- 若授权层为了“兼容 Windows 习惯”把 `\` 当分隔符（`normpath(str.replace('\\','/'))` 之类），
  在 POSIX 读取下 `dir\x.txt` 与 `dir/x.txt` 会在授权键上合并，而 `zipp` 仍按字面 `at` 打开两个不同成员；
  在 Windows 读取下两者连 `at` 都相同，`Path` 层面已无法区分，只能靠 `infolist()`。
- 若服务端在 Windows 上运行，`namelist()` 本身已经把它们合并成一个可见名字，第一个成员在名称视图里不可见。
  只有 `infolist()` + `orig_filename` 保留真实身份。

### 3.4 `.`、`..`、绝对路径、重复分隔符

`zipp` 完全不做名字规范化（这是有意为之），于是这些名字成为**真实、可打开的条目**，同时它们也是路径字符串：

| 成员名 | 成员本身在根 `iterdir` 中的可见性 | `str(Path)` | `relative_to(root)` | 规范化后按键重开 | 实际按 `at` 打开 |
| --- | --- | --- | --- | --- | --- |
| `foo/../bar.txt` | 否（rglob `*` 才列出） | `uploads/u.zip/foo/../bar.txt` | `bar.txt` | 命中 `bar.txt`（`PLAIN`） | `DOTDOT` |
| `./a.txt` | 否（rglob 才列出） | `uploads/u.zip/./a.txt` | `a.txt` | 命中 `a.txt`（`PLAIN_A`） | `DOTSLASH` |
| `a//b.txt` | 在 `a/` 下列出（根只列 `a/`） | `uploads/u.zip/a//b.txt` | `a/b.txt`（`relpath` 已折叠 `//`） | 规范化为 `a/b.txt` → `SINGLE` | `DOUBLE` |
| `/etc/passwd` | 成员本身根 `iterdir` 不列；`rglob('*')` 列 | `/etc/passwd`（根被 `posixpath.join` 丢掉） | `../../../etc/passwd`（**随 CWD 与归档文件名变化**，见下） | 重开不存在 | `ABS` |
| `../up.txt` | 成员本身根 `iterdir` 不列，但根会出现**合成目录行** `../`（`_implied_dirs` 产物，无成员身份），成员只能从它下面看到；`rglob('*')` 直接列成员 | `uploads/u.zip/../up.txt` | `../up.txt` | 规范化为 `uploads/up.txt`（不是成员） | `UP` |

后果：

- **授权键与打开目标直接错位**：`foo/../bar.txt` 的展示行读出 `DOTDOT`，但它的规范化键 `bar.txt`
  打开展示为 `PLAIN` 的那一条。展示项、授权记录、打开成员三者分离。
- 绝对名条目的 `relative_to` 结果是一串 `..`。由于 `relative_to()` 是 `posixpath.relpath(str(self), str(other))`
  （`zipp/__init__.py:424-425`），当归档文件名是**相对路径**时，`relpath` 的 start 也相对，`posixpath.relpath`
  会把相对 start 按**进程当前工作目录**解释。实测同一个归档：

  ```
  CWD=/tmp            u.zip -> '../../etc/passwd'          (2 段)
                      uploads/u.zip -> '../../../etc/passwd' (3 段)
  CWD=<repo 根>       u.zip -> '../../../../../etc/passwd'  (5 段)
                      uploads/u.zip -> '../../../../../../etc/passwd' (6 段)
  ```

  即结果同时取决于“归档保存在哪（相对还是绝对）”和“服务进程的 CWD”。授权记录若由 `relative_to` 生成，
  移动归档、改文件名、换启动目录都会静默改变键；这是一个比“存储布局绑定”更隐蔽的依赖。
- `/etc/passwd` 这类名字不是“宿主路径”，但 `Path.filename` 恰好就是 `/etc/passwd`，在宿主上存在
  （实测 `os.path.exists('/etc/passwd') == True`）；`../up.txt` 的 `Path.filename`（`uploads/u.zip/../up.txt`）
  解析后落到 `uploads/up.txt`，即归档目录**外面**。把展示串当宿主路径使用，就制造出虚假的安全边界（见第 6 节）。

### 3.5 大小写、Unicode、空白：服务端规范化会制造“合并”

构造 `File.txt` / `file.txt`、NFC `café.txt` / NFD `café.txt`、前后空格变体。

```
zipfile/zipp 侧：全部作为不同条目列出、各自可打开
服务端若 casefold / NFC / strip：
  File.txt 与 file.txt      -> 同键
  café.txt(NFC) 与 NFD 变体  -> 同键
  ' spaced.txt' 与 'spaced.txt' -> 同键
```

归档本身有两条，授权键只剩一条。这正是“客户端路径习惯与归档成员命名冲突”的典型场景：Windows 客户端
习惯大小写不敏感、可能产生这些变体；把它们折叠进身份会丢掉真实条目。原则上服务端保留字面身份，
只为展示提供“不区分大小写搜索”之类的投影，且投影命中多个时必须全部返回，不能挑一个。

### 3.6 尾随 `/` 但带内容的条目，与推导目录

- 若归档只有 `only/x.txt`，`CompleteDirs` 会**合成** `only/`（`zipp/__init__.py:117-119`、`:134-143`）。
  这个 `only/` 没有中央目录记录、没有序号、没有 CRC；它可以“展示”和“授权”，但不存在可打开的成员。
- 若归档里有真实条目 `d/` 且带载荷：`Path` 视其为目录（`is_dir()` 看尾 `/`），`Path.open()` 抛
  `IsADirectoryError`（`:334-335`），但 `zipfile.read('d/')` 能读出载荷；`extractall` 只建空目录，载荷丢弃。
  展示层/Path 视图无法表达这种条目。
- Windows 读取时 `ZipInfo.is_dir()` 还把尾 `\` 当目录，因此 `dir\` 在 Windows 上是目录、在 POSIX 上是文件。

### 3.7 展示宿主路径不是归档访问身份（交叉验证汇总）

| 展示行 | 展示自己读出的内容 | 规范化键重开的内容 | 是否同一份 |
| --- | --- | --- | --- |
| `dup.txt` #1 | SECOND（被 last-wins 影响） | SECOND | 是（但 FIRST 永远不可达） |
| `foo/` | `<dir>` | 打开 `foo` = FILEBODY | **否** |
| `foo/../bar.txt` | DOTDOT | bar.txt = PLAIN | **否** |
| `./a.txt` | DOTSLASH | a.txt = PLAIN_A | **否** |
| `a//b.txt` | DOUBLE | a/b.txt = SINGLE | **否** |
| `/etc/passwd` | ABS | 不存在 | **否**（且显示串是宿主已存在路径） |

`str(Path)` 的两个方向都不可靠：`'../up.txt'` 的显示串 `startswith(归档根)` 为 True，但 `normpath` 后逃出；
`'/etc/passwd'` 的显示串 `startswith(归档根)` 为 False，但 `Path.filename` 是宿主真实文件。

### 3.8 `Path` 对象本身也不能充当身份

`Path.__eq__` / `__hash__` 使用 `(root, at)`（`zipp/__init__.py:316-326`），其中 `root` 是 `ZipFile` 对象的
**对象身份**。实测：

```
同一 ZipFile 的两行重名条目：rows[0] == rows[1] 为 True，dict/{set} 折叠为 1；
同一归档文件打开两次：
  p1 = Path('u.zip'); p2 = Path('u.zip')
  (p1/'a.txt') == (p2/'a.txt')   -> False
  str 相同、filename 相同，但 hash 不同
  pickle 往返后可以读出内容，== 仍为 False
```

即 `Path` 相等性**同时过粗和过细**：同一根下的两条不同成员相等（无法区分），同一归档的两次打开不相等
（无法关联）。所以既不能把 `Path` 作为集合键去重（会丢条目），也不能把两个会话/请求各自构造的
`Path` 拿去比较（永远不等）。身份必须是数据层面的 `(archive_digest, ordinal)`。

### 3.9 缓存与磁盘字节可能脱节

只读 `ZipFile` 会被 `CompleteDirs.make` 转成 `FastLookup`（`zipp/__init__.py:145-193`），
`_namelist` 与 `_name_set_prop` 是 `cached_property`。实测（同名同结构新包覆盖磁盘文件）：

```
1) 用 open(path,'wb') 原地截断重写，内容等长同布局：同一个已打开 ZipFile 再读 -> 新内容；
   文件描述符指向同一 inode，中央目录被重读的可能性取决于实现与缓冲，不能依赖。
2) 写临时文件再 os.replace（换 inode）：同一个 ZipFile 仍读旧内容；重新打开才读新内容。
3) 原地截断且改变条目名：缓存 namelist 仍列出旧名，按旧名打开会得到
   `BadZipFile: File name in directory 'old1.txt' and header b'new1.txt' differ`；
   新名对缓存视图不可见（exists() 为 False）。
```

- 展示侧 `namelist` 缓存本身是一种“快照”保护，但前提是**展示、授权、打开都使用同一个 `ZipFile` 实例**。
- 若展示用缓存实例、下载另起 `ZipFile`、或跨进程/跨节点，展示与打开就可能来自不同归档版本；
  `member_id` 中的摘要能发现这一点，但必须在打开前比对，不能只看序号。
- 覆盖方式（原地截断 vs `os.replace`）会改变“同一实例看到的是旧还是新”，
  因此“同一路径 + 同结构”不能作为未变更的判据。内容寻址 + 不可变存储可以消除该风险。

---

## 4. 冲突时应保留哪种身份

**判定：保留归档成员的字面身份；客户端路径习惯不进入身份。**

优先级从高到低：

1. **条目定位**：归档摘要 + 中央目录序号（或 `header_offset`）。这是唯一在“字面名重复”时仍然成立的标识。
2. **条目原始名字**：`ZipInfo.orig_filename`（未经 `_sanitize_filename` 的名字）及其原始字节/编码。
   注意不要用 `ZipInfo.filename`：它已经被读取方的 `os.sep` 规则改写过，平台相关（3.3 节）。
3. 展示投影（树形分组、大小写不敏感搜索、Windows 风格面包屑、转义显示等）是**派生信息**，
   必须能回指到 1/2，且允许一对多展示。

理由：

- **归档是唯一存续的工件。** 客户端习惯没有被写进归档；把它当身份等于用不可知意图覆盖实际字节。
- **平台相关。** 同一份字节在 POSIX 与 Windows 读取时，`zipfile` 给出不同的 `namelist`/`NameToInfo`；
  基于习惯的身份会随服务器部署平台变化。
- **不可逆且有损。** `\`→`/`、casefold、NFC、`..` 解析都不是一一映射。一旦写进授权键，两个真实成员被合并，
  原始字节再也无法由键恢复。
- **安全与打开一致。** 授权对象必须恰好是稍后 `open` 读到的那个条目；只有字面名 + 定位能保证这一点。
- **兼容性。** `dir\x.txt` 与 `dir/x.txt` 可以同时合法存在；保留两者是兼容旧包与恶意输入的正确做法，
  合并则同时破坏数据与审计。

对“字面名完全相同”的情况，不要试图用客户端习惯区分（例如“Windows 大小写不敏感，所以后一个覆盖前一个”）——
那正是 last-wins 漏洞。改用序号，并在展示上显式标注两条记录（例如 `dup.txt (1/2)`）。

---

## 5. 服务端方案：不合并、可兼容既有包

### 5.1 摄入时生成成员清单（manifest）

对每个上传包（只读打开，绝不改写）：

```python
with zipfile.ZipFile(path) as zf:
    infos = zf.infolist()                 # 不是 namelist()
    for ordinal, info in enumerate(infos):
        row = {
            'ordinal': ordinal,
            'raw_name': info.orig_filename,       # 保留读取方未清洗的名字
            'name_encoding': 'utf-8' if info.flag_bits & 0x800 else (zf.metadata_encoding or 'cp437'),
            'header_offset': info.header_offset,
            'crc32': info.CRC,
            'compress_size': info.compress_size,
            'file_size': info.file_size,
            'flag_bits': info.flag_bits,
            'external_attr': info.external_attr,
            'create_system': info.create_system,
        }
```

- 归档以内容寻址保存（`sha256` 计算后落不可变存储），**不重写名字、不重压缩、不调用 `CompleteDirs.inject`**。
- 清单与归档摘要绑定；清单生成只依赖中央目录字节，不依赖服务端 OS、不做 `normpath/casefold/NFC`。
- 可选：若需要逐字节核对，直接对中央目录原始字节（或整包）做哈希保存；从解码后的 `orig_filename`
  反推字节在自定义 `metadata_encoding` 下不一定可逆，不要把它当作唯一依据。
- 拒绝或隔离含 NUL、控制字符、解析后为空、超长名字的包；但对 `..`、绝对形状、反斜杠**只记录为字面名**，
  不据此改变身份，也不据此拼宿主路径。

### 5.2 授权模型

- 权限主体是 `member_id = "<archive_digest>:<ordinal>"`（可再做服务端 HMAC），不是路径字符串。
- “目录授权”是派生视图：目录节点持有其**成员序号集合**（由清单计算），授权时展开为该集合；
  归档不可变，因此集合稳定。合成目录（3.6 节）只是分组，不产生成员身份。
- URL 使用不透明引用：`/archives/<digest>/members/<ordinal>`，不要把展示串作为可解析的路径；
  若产品要求 URL 带名字，名字只作为**定位后校验**的附加字段，不作为授权依据。

### 5.3 展示：允许投影，禁止静默合并

- 行集合直接来自清单（`infolist` 顺序），每行都有唯一 `member_id`。
- 原始名字以转义形式显示（如 JSON 字符串转义 / 可视化控制字符），避免“看不见的名字”骗过审核；
  可另给 `zipfile` 名字作为次要展示。
- 树形分组、面包屑、Windows 风格路径都是**纯函数投影**：
  - 反斜杠可以在“Windows 视图”里拆成面包屑，但叶子仍显示字面名、携带序号；
    若拆分后的前缀与真实 `/` 目录冲突，两个节点都保留并标注。
  - 任何 `dict[str, row]` 必须是 `dict[str, list[row]]`；一旦投影键命中多条，展开为多行，由用户/策略显式选择。
- 重名行显示为 `name (1/2)`、`name (2/2)`；文件名与目录同名时分别显示为文件行、目录行，授权键也不再相同
  （必须对应不同 `member_id`）。
- 不提供“按名字只取一条”的界面操作；默认操作（下载/授权）针对显式选中的 `member_id`。

### 5.4 打开/下载

```python
def open_member(zf, manifest_row):
    info = zf.infolist()[manifest_row.ordinal]
    assert info.orig_filename == manifest_row.raw_name
    assert (info.header_offset, info.CRC, info.file_size) == (
        manifest_row.header_offset, manifest_row.crc32, manifest_row.file_size)
    return zf.open(info)          # 用 ZipInfo 定位，不走 NameToInfo
```

- `ZipFile.open(ZipInfo)` 按 `header_offset` 读取，不查名字索引，因此重名条目可分别打开；
  它还校验本地头名字与 `orig_filename` 一致，并检测重叠条目。
- `zipfile` 在完整读到 EOF 时校验 CRC；服务端应完整流式读完以触发校验。
- 展示/授权时使用的归档摘要与打开时加载的归档字节要核对（例如打开前校验 `stat` + 摘要缓存），
  避免列表与下载之间换包。

### 5.5 兼容已有上传包

- **不要在读取时“修正”旧包**。旧包若含 `dir\x.txt`、重名、`..` 等，仍按 5.1 生成清单；
  这样两个成员都保留，展示与授权都可见，不需要重新上传，也不发生合并。
- **旧授权记录的迁移**（此前按规范化展示路径存储）按“匹配集合”处理，而不是 `getinfo`/`find`：

  | 旧键匹配到的清单行数 | 处理 |
  | --- | --- |
  | 0 | 置为 orphan，拒绝访问并告警，不自动删除 |
  | 1 | 迁移到该行的 `member_id`，记录审计 |
  | ≥2 | 标记 ambiguous，**暂停该授权**，要求重新确认；绝不按 last-wins 选一个 |

  匹配时同时尝试：原样键、旧版本的规范化键（含 `normpath`、`relative_to` 投影、Windows 反斜杠投影），
  得到的是候选集合而非单个结果。
- 旧包若曾被其他流程解压/重写，视为新包；旧键仍走上述歧义迁移。
- 兼容旧展示：可保留旧路径字符串作为“别名”，但别名只在解析到唯一 `member_id` 时生效；
  别名表是查找索引，不是身份。

### 5.6 如果要继续提供“Windows 风格视图”

- 视图层可以把 `\` 解释为层级，但必须显示“该层级来自字面名字符”的提示；
- 视图中的每个叶子/节点点击后提交的是 `member_id`，服务端按 5.4 打开；
- 同一视图下若两个条目投影到同一人类可读路径，并列展示（例如 `dir\x.txt` 与 `dir/x.txt`），
  绝不二选一；下载文件名冲突在客户端侧加后缀，归档内身份不变。

### 5.7 边界校验清单

在权限判定与打开之间至少校验：

1. `member_id` 属于当前 `archive_digest` 的清单，序号在范围内；
2. 打开前归档摘要/大小与清单一致；条目 `raw_name`、`header_offset`、`CRC`、`file_size` 与清单一致；
3. 权限主体是 `member_id`，不是任何字符串；目录授权已展开为成员集合；
4. 若展示层产生别名/规范化键，只用于定位候选，不参与 allow/deny 的最终比较；
5. 若必须落地文件（例如离线预览），落地路径由服务端按序号生成到**每次新建的空目录**，
   用 `O_EXCL`/`openat` 防止预置符号链接；绝不由展示串直接拼接；同时检测两个序号是否落到同一路径，
   冲突则改名或拒绝（但仍以序号为身份）。

---

## 6. 安全边界：不要把显示出来的宿主路径当成归档访问边界

以下写法在本分析中都被验证会失效：

| 写法 | 反例 | 后果 |
| --- | --- | --- |
| `str(path).startswith(archive_root)` | 成员 `../up.txt`：显示串以根开头，`normpath` 后为 `uploads/up.txt` | 前缀检查通过，但逻辑路径出界 |
| `normpath(relative_to(root))` 作为授权键 | `foo/../bar.txt` 与 `bar.txt` 同为 `bar.txt`；`foo/` 与 `foo` 同为 `foo` | 两个成员/文件与目录被合并，授权对象与打开对象不一致 |
| `relative_to(root)` 持久化 | `/etc/passwd` 的 `..` 段数随归档名、相对/绝对存储与**进程 CWD** 变化（实测 2–6 段） | 授权记录依赖存储布局与运行环境，移动归档或换启动目录后静默失效或改变 |
| `path.filename` / `os.path.exists(str(path))` | 成员 `/etc/passwd` 的 `filename` 就是 `/etc/passwd`，宿主存在 | 把归档成员误认为宿主文件；若用 `open()`/`Path.open()` 语义处理显示串，访问到归档外 |
| `zipfile.getinfo(name)` 在非摄入阶段 | 重名条目只有最后一条可见 | 授权/迁移时静默选择 last-wins，可能把权限授予另一份内容 |
| `extractall` 后再按解压路径服务 | `foo/../bar.txt` 被 `_extract_member` 丢弃 `..` 后落到 `foo/bar.txt`：两种写入顺序实测分别得到 `CHILD` 和 `DOTDOT`（先写入的会被后者覆盖）；`foo`（文件）与 `foo/bar.txt` 并存时 `extractall` 直接抛 `NotADirectoryError` / `IsADirectoryError`；POSIX 上反斜杠名字不拆分，Windows 上拆分并去盘符 | 解压映射是多对一、顺序/平台相关，还会整体失败，无法承载授权身份 |

正确边界是**数据身份**：

```
(archive_digest, member_ordinal)  ->  manifest row  ->  zipfile.ZipInfo  ->  zf.open(info)
```

- `str(Path)`、`Path.filename`、`Path.parent`、`relative_to()` 只可用于人类展示或搜索候选；
- 归档成员名中的绝对形状、`..`、反斜杠不会让 `zipp` 逃逸（它只读内存中的归档字节），
  危险发生在展示串被下游当成宿主路径或授权键时；
- 因此“某个展示串看起来在归档目录内”不构成安全证明；“某个成员序号属于该归档摘要的清单”才是。

补充：`zipp` 不跟随符号链接，`is_symlink` 仅根据 `external_attr` 判断（`zipp/__init__.py:404-410`），
`read_text` 返回链接目标文本本身；若展示层把符号链接当普通文件并自行解析，也会产生“显示目标 vs 实际打开目标”的差异，
同样应以条目身份而不是链接目标字符串处理。

---

## 7. 结论对照

- **能否保证三方一致？** 不能，在允许任意上传的前提下没有可行假设。当前三段分别使用
  “名字视图 / 规范化字符串 / 名字索引”三种有损投影，重名、文件与目录同名、反斜杠、`..`、`.`、绝对名、
  重复分隔符、大小写/Unicode/空白变体任一出现即破坏；Windows 客户端包还使展示本身依赖读取 OS。
- **冲突时保留谁？** 保留归档成员的字面名 + 条目定位；客户端路径习惯只作展示。字面重名时名字不再是身份，
  降级为序号；绝不通过客户端习惯去选择“哪一个才是真的”。
- **如何兼容已有包而不合并？** 只读、不改名、不重写、不注入目录项；按 `infolist()` 生成清单；
  授权/打开按序号；展示按行展开；旧路径键迁移为候选集合，0/1/多分别处理，多条时暂停而非猜测。
- **如何不误把展示宿主路径当边界？** 权限与打开只认 `(archive_digest, ordinal)`；所有字符串路径
  （含 `filename`、`str()`、`relative_to()`、`normpath()`）都只作展示/搜索；打开用 `ZipInfo` 定位并校验清单字段；
  绝不 `extractall` 后按解压路径服务。

## 8. 验收测试建议（可不依赖真实 Windows）

1. 用重名条目、`foo` 与 `foo/`、`dir\x.txt` 与 `dir/x.txt`、`foo/../bar.txt` 与 `bar.txt`、`./a.txt` 与 `a.txt`、
   `a//b.txt` 与 `a/b.txt`、NFC/NFD、大小写变体各构造一个包；断言清单行数等于 `infolist()` 条数。
2. 对每个清单行，断言 `zf.open(infolist()[row.ordinal])` 的完整内容与展示行预期内容一致；
   断言任意规范化投影键对应的候选集合大小，若为 2 则界面/授权拒绝自动选择。
3. 模拟 Windows 读取（临时改变 `zipfile.os.sep/altsep` 再打开归档）断言清单仍基于 `orig_filename` 生成、
   行数不减少、每个序号仍可独立读出。
4. 改变归档存储路径/文件名**以及进程 CWD**，断言授权键（`member_id`）不变；断言任何基于 `relative_to` 的旧键都会被标记为需迁移。
5. 对 `'/etc/passwd'` 成员断言服务端拒绝把它当作宿主路径，且 `member_id` 可读出归档内载荷；
   断言 `Path.filename` 从未进入权限判定路径。
6. 旧键迁移用例：0/1/≥2 匹配分别得到 orphan/迁移/ambiguous，且 ambiguous 不会被 last-wins 解析。
7. 用“同名同结构新包覆盖磁盘”的用例断言：展示所在 `ZipFile` 与打开所在 `ZipFile` 的归档摘要一致，
   否则拒绝打开。

---

## 附：复现

以下脚本在当前仓库旁独立运行（不修改仓库）。`zipfile` 对重名条目会发 `UserWarning`，属预期输出。
`tests/` 与 CPython 同步，业务侧验收测试应放在服务仓库。

```python
import io, os, posixpath, sys, tempfile, zipfile

ENTRIES = [
    ('dup.txt', 'FIRST'), ('dup.txt', 'SECOND'),
    ('foo', 'FILEBODY'), ('foo/bar.txt', 'CHILD'),
    ('bar.txt', 'PLAIN'), ('foo/../bar.txt', 'DOTDOT'),
    ('dir\\x.txt', 'WIN'), ('dir/x.txt', 'POSIX'),
    ('./a.txt', 'DOTSLASH'), ('a.txt', 'PLAIN_A'),
    ('a//b.txt', 'DOUBLE'), ('a/b.txt', 'SINGLE'),
    ('d/', 'SLASHPAYLOAD'), ('only/x.txt', 'ONLY_CHILD'),
    ('/etc/passwd', 'ABS'), ('../up.txt', 'UP'),
]

def make_bytes(entries):
    buf = io.BytesIO()
    with zipfile.ZipFile(buf, 'w') as z:
        for name, data in entries:
            z.writestr(name, data)
    return buf.getvalue()

raw = make_bytes(ENTRIES)
zf = zipfile.ZipFile(io.BytesIO(raw))
zf.filename = 'uploads/upload.zip'

# 中央目录按序号是真实身份；同名条目仍可分别读出
for i in (0, 1, 5, 12):
    info = zf.infolist()[i]
    print(i, repr(info.orig_filename), info.header_offset, zf.open(info).read())
assert zf.read('dup.txt') == b'SECOND'                 # 名字索引 last-wins
assert zf.open(zf.infolist()[0]).read() == b'FIRST'    # 序号仍可分

# 读取平台决定名字：模拟 Windows 读取同一份字节
saved = zipfile.os.sep, zipfile.os.altsep
try:
    zipfile.os.sep, zipfile.os.altsep = '\\', '/'
    zfw = zipfile.ZipFile(io.BytesIO(raw))
    assert zfw.namelist()[6:8] == ['dir/x.txt', 'dir/x.txt']      # 两个条目一个名字
    assert zfw.infolist()[6].orig_filename == 'dir\\x.txt'        # 原始名保留
    assert zfw.open(zfw.infolist()[6]).read() == b'WIN'
    assert zfw.read('dir/x.txt') == b'POSIX'                       # last-wins
finally:
    zipfile.os.sep, zipfile.os.altsep = saved

# 解压入口是多对一，且可整体失败
for order in (
    [('foo/../bar.txt', 'DOTDOT'), ('foo/bar.txt', 'CHILD')],
    [('foo/bar.txt', 'CHILD'), ('foo/../bar.txt', 'DOTDOT')],
    [('foo', 'FILEBODY'), ('foo/bar.txt', 'CHILD')],
):
    tmp = tempfile.mkdtemp()
    try:
        zipfile.ZipFile(io.BytesIO(make_bytes(order))).extractall(tmp)
        found = {os.path.relpath(os.path.join(r, f), tmp):
                 open(os.path.join(r, f), 'rb').read()
                 for r, _, fs in os.walk(tmp) for f in fs}
        print(repr(order), '->', found)
    except OSError as ex:
        print(repr(order), '-> extractall FAILED:', type(ex).__name__)

sys.path.insert(0, '<repo>')
from zipp import Path
zf_for_path = zipfile.ZipFile(io.BytesIO(raw))
zf_for_path.filename = 'uploads/upload.zip'
root = Path(zf_for_path)
for e in root.rglob('*'):
    if not e.is_file():
        continue
    key = posixpath.normpath(e.relative_to(root))
    print(repr(e.at), '=>', repr(key))
```

实测输出要点：

```
0 'dup.txt' 0 b'FIRST'
1 'dup.txt' 42 b'SECOND'
5 'foo/../bar.txt' 214 b'DOTDOT'
12 'd/' 524 b'SLASHPAYLOAD'
[...]
[('foo/../bar.txt','DOTDOT'), ('foo/bar.txt','CHILD')] -> {'foo/bar.txt': b'CHILD'}
[('foo/bar.txt','CHILD'), ('foo/../bar.txt','DOTDOT')] -> {'foo/bar.txt': b'DOTDOT'}
[('foo','FILEBODY'), ('foo/bar.txt','CHILD')] -> extractall FAILED: NotADirectoryError
'foo/../bar.txt' => bar.txt
'./a.txt'        => a.txt
'a//b.txt'       => a/b.txt
'/etc/passwd'    => ../../../etc/passwd   # 段数取决于归档存储路径与进程 CWD
```

`Path` 的展示无法表达 `d/` 带载荷、`foo` 与 `foo/` 并存等区别（见 3.2 / 3.6），
因此这些情形必须回到 `infolist()` + 序号。
