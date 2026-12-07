# 归档文本解码的失败责任分析（zipp / `zipfile.Path`）

> 场景：附件服务用 zipp 预览归档内文本，下载接口必须继续交付原始字节。
> 上传材料编码不统一，需要把**「文本不可解码」**与**「归档本身损坏」**分开处理，
> 且容错预览不得改变下载内容。
>
> 本文结论基于 `zipp/__init__.py`（与 CPython `zipfile/_path.py` 字节级同源，
> 见 `(meta)/agents/stdlib.md` 所述开发方法论），并在 Python 3.12 + 本仓库 zipp 上实测验证。

---

## 1. 结论速览

一次 `Path(...).read_text(...)` 实际穿过三个互相独立的层，每层有各自的失败方式和异常类型，**故障可以被精确定位到具体的一层**：

| 层 | 做的事 | 关键调用 | 典型失败与异常 | 责任归属 |
|---|---|---|---|---|
| **L1 成员定位** | 在中央目录里确认条目是否存在、是文件还是目录 | `exists()`、`is_dir()`、`root.open(name)` 前的检查 | `FileNotFoundError`、`IsADirectoryError`、`NotADirectoryError` | 调用方路径错误，或归档目录结构问题 |
| **L2 打开并抽取字节** | 定位本地文件头、解密、解压、校验 CRC，产出**原始字节流** | `ZipFile.open` → `ZipExtFile`、`read_bytes()` | `RuntimeError`（加密/密码）、`zipfile.BadZipFile`（CRC 不符、结构损坏） | 归档容器层：损坏、截断、缺密码，**与文本编码无关** |
| **L3 字节生成文本** | 用指定 codec 把字节解码成 `str` | `TextIOWrapper`、`read_text()` | `UnicodeDecodeError`（strict）；或静默产出 `�`/乱码（容错模式） | 编码选择层：字节本身完好，只是按当前编码解释不了 |

**最核心的一条分界线：**

- `read_bytes()` 成功、仅 `read_text()` 抛 `UnicodeDecodeError` → **文本编码问题**，归档完好，应在预览层容错，原材料无损。
- `read_bytes()` 本身抛 `BadZipFile`/`RuntimeError` → **归档/抽取问题**，任何 `errors=` 选项都救不回来，重试同样的字节没有意义。

---

## 2. 三层失败责任详解

### L1：成员定位（中央目录层）

`Path` 的存在性判断只查询中央目录派生出的名字集合，不触碰条目数据：

- `exists()` → `self.at in self.root._name_set()`（`zipp/__init__.py:392-393`），`CompleteDirs` 还会补全隐式目录（`zipp/__init__.py:100-143`）。
- `open()` 先做两道前置检查（`zipp/__init__.py:334-338`）：
  - 目录 → `IsADirectoryError`；
  - 读模式下不存在 → `FileNotFoundError`。
- 对目录 `iterdir()` → `NotADirectoryError`。

要点：**L1 成功只代表中央目录里有这个名字，不代表它的本地数据可读。** 实测 CRC 损坏的归档中 `exists()` 仍为 `True`——中央目录与本地文件头是两份独立数据，条目“在册”但内容已坏完全可能发生。

### L2：打开内容（字节抽取层）

`Path.open` 把工作交给 `self.root.open(self.at, zip_mode, pwd=pwd)`（`zipp/__init__.py:339`），拿到 stdlib 的 `ZipExtFile`；二进制模式直接返回它（`:340-343`），文本模式再包一层 `TextIOWrapper`（`:345-346`）。

这一层的失败全部是**容器/传输问题**，与字符编码没有任何关系：

1. **加密成员**：真正加密的条目在**打开时**即失败，不需要等到读取：
   - 未提供密码 → `RuntimeError: File '...' is encrypted, password required for extraction`；
   - 密码错误 → `RuntimeError: Bad password for file '...'`。
2. **CRC 校验失败（内容损坏）**：`open()` 本身**成功返回**流对象，错误延迟到 `read()` 读到数据末尾、CRC 比对时才抛出 `zipfile.BadZipFile: Bad CRC-32 for file '...'`。
3. **结构性损坏/截断**：打开或读取时抛 `zipfile.BadZipFile: File is not a zip file`。
4. **压缩数据流错误**：损坏的 deflate 数据在读取中抛 `zlib.error`（被 zipfile 包装传播）。

`read_bytes()`（`:376-378`）只是把整段流读完，因此上述 2–4 在 `read_bytes()` 上同样会发生。**L2 的异常是字节完整性的权威信号：只要它抛错，就没有“无损原文”可言。**

### L3：生成文本（解码层）

文本模式下，`_extract_text_encoding`（`:193-195`）经 `io.text_encoding` 归一化编码参数，然后由 `TextIOWrapper` 负责解码。这一层**只解释字节，不修改字节**：

- strict（默认）遇到非法字节序列 → `UnicodeDecodeError`，且给出出错位置；
- 解码错误只说明“这套编码解释不了这些字节”，**不代表字节损坏**——同一个文件换正确编码即可正常读出（实测 latin-1 字节按 utf-8 strict 报错，按 `latin-1` 正常）。

实测佐证（健康归档中的 `b'invalid utf-8: \xff\xff.'`）：

```text
read_bytes()                              → 成功，原样返回全部字节
read_text(encoding='utf-8')               → UnicodeDecodeError
read_text(encoding='utf-8', errors='replace') → 'invalid utf-8: ��.' （不抛错）
```

---

## 3. 编码与容错选项各自能保证什么

`errors=` 只作用于 L3，改变的是**解码失败时的展示策略**；它不接触归档结构，也无法掩盖 L2 的任何异常。

| 选项 | 展示结果保证 | 可逆性 / 风险 |
|---|---|---|
| `errors='strict'`（默认） | 保证二选一：**准确解码出 `str`，或抛 `UnicodeDecodeError`**。绝不会静默替换任何字节 | 无损；适合作为“材料是否可按该编码无损解析”的判定手段 |
| `errors='replace'` | 保证对**完好字节**总能返回 `str`、不因解码失败抛错；非法字节替换为 `�`（U+FFFD） | **不可逆**：多个不同非法字节都变成同一个 `�`，替换后的文本重新编码也无法还原原字节。只适合人看的预览 |
| `errors='ignore'` | 同样不抛错，但直接丢弃非法字节（实测 `...\xff\xff.` → `....`） | 最危险：连“这里曾有内容”的标记都没有，文本长度都改变了；不建议用于预览 |
| `errors='surrogateescape'` | 非法字节映射到 U+DC80–U+DCFF 代理区，实测可 `encode(..., errors='surrogateescape')` **无损还原原字节** | 适合机器中转，不适合直接展示/落 JSON/跨服务传输（孤代理字符在多数协议里非法） |
| `errors='backslashreplace'` | 非法字节渲染为 `\xff` 形式的文本 | 适合排查编码问题的展示；同样是派生文本，不能当作原文 |

两条必须写进服务设计的保证与边界：

1. **容错只保证“有字符串可展示”，不保证“展示的是原文”。** `replace` 消掉的是异常，不是数据缺陷；`�` 是信息丢失标记。
2. **容错无法跨越 L2。** 对 CRC 损坏的成员，即便 `errors='replace'`，读取途中仍会抛 `BadZipFile`（实测文本包装器能正常构造，但 `read()` 时底层流的错误照常传播）。编码参数不是损坏归档的兜底。

### 乱码是另一种静默失败：不抛错 ≠ 解析正确

如果字节对“错误的编码”恰好全部合法，解码**不会有任何异常**，只会得到系统性乱码。实测 UTF-8 字节按 latin-1 读出 `'cafÃ© ä½\xa0å¥½'`，全程无异常。因此：

- “没抛 `UnicodeDecodeError`”只能证明字节在该编码下**语法合法**，不能证明语义正确；
- 服务无法自动判别乱码，材料编码应以业务元数据/声明（BOM、charset 标注、上传方约定）为准，预览层只负责按声明编码展示并在失败时降级。

### 不传 `encoding` 时的行为

`io.text_encoding(None)` 在 Python 3.11–3.14 返回 `'locale'`（即用 `locale.getencoding()` 的区域编码），并在 `-X warn_default_encoding` 下触发 `EncodingWarning`（测试见 `tests/test_path.py:179-193`，警告责任被定位到 `read_text`/`open` 调用处）；PEP 686 起 Python 3.15 默认转为 UTF-8。**预览服务必须显式传 `encoding`，否则同一份材料在不同区域配置的机器上展示结果不同。**

---

## 4. “成功打开”不意味着文本可完整读取

`open()` 是惰性的，三个层的错误都可能推迟到打开之后：

| 操作 | 打开时 | 读取时 |
|---|---|---|
| 加密成员无密码 | **即抛** `RuntimeError` | — |
| CRC 损坏 | 正常返回 `ZipExtFile`/`TextIOWrapper` | 读至校验点抛 `BadZipFile` |
| 非法编码（strict） | 正常返回 `TextIOWrapper` | `read()` 抛 `UnicodeDecodeError` |

实测一个 32KB、尾部字节被翻转的存储型成员：流和文本包装器都成功构造，但分块读取到约 24KB 处抛出 `BadZipFile`，**此前已经吐出了 24576 个字符的部分内容**。这带来两条工程约束：

1. **判定“可完整读取”的唯一标准是整个读取正常结束**（底层 `ZipExtFile` 在数据读完时完成 CRC 比对）。只调用了 `open()`、或只读了一部分，都不能下结论。
2. **中途异常前拿到的部分文本/字节是未通过完整性校验的残片，必须连同异常一起标记为失败**，不能缓存为“预览成功”的结果，更不能分页透出后把异常吞掉。注意文本层因 `TextIOWrapper` 自带缓冲，报错位置与裸字节流不完全一致（同例字节残片 28672、字符残片 24576），残片边界本身也不可依赖。

---

## 5. 重试时保留哪一层：留存与隔离策略

### 5.1 唯一可信的留存物是 L2 原始字节

- **下载接口**：始终走 `read_bytes()` 或二进制 `open('rb')` 流式透传，路径上不存在 codec、不存在 `errors`、不存在 `�`。预览与下载是同一份归档字节上的两条独立读取路径，预览的任何容错选项在结构上都无法改动下载内容（实测容错预览前后 `read_bytes()` 逐字节相同，归档中也不存在替换字符的 UTF-8 编码）。
- **预览结果是派生、易失、可能有损的**：`replace`/`ignore` 产出的 `str` 绝不能回写归档、不能落库为“材料文本”、不能作为再次预览的输入。若要缓存预览，必须与原字节分开存储并打上编码、`errors` 模式、是否含 `�` 的标记。
- **无损中转若需要字符串形态**，只用 `surrogateescape` 并在同一边界内编回字节；面向人的展示仍应另用 `replace`/`backslashreplace`。

### 5.2 按层决定重试是否有意义

| 失败现象 | 定位 | 重试策略 |
|---|---|---|
| `FileNotFoundError` / `IsADirectoryError` | L1 | 修正请求路径后重试；与字节无关 |
| `RuntimeError`（encrypted / bad password） | L2 | 补/换密码后**重新 `open`** 再读；原字节未变 |
| `BadZipFile`（CRC、结构、截断） | L2 | 同一份字节重试结果确定不变，应切换副本/要求重新上传；期间任何残片作废 |
| `UnicodeDecodeError`（strict） | L3 | 归档完好，**保留原字节**，换编码或换 `errors` 模式重新解码即可，无需重新下载归档 |
| 无异常但乱码 | L3（编码选错） | 同上，按材料声明换编码重解码 |

### 5.3 流是一次性的，重试必须重新打开

`ZipExtFile` 与 `TextIOWrapper` 都是单次消费流：读完后再次 `read()` 直接得到空串，无法“倒回去重读”。任何重试（换编码、换密码、重分页）都要从 `Path.open()` 重新开始；`read_text()` 自身的 `with` 块（`:371-374`）已保证包装器和底层流一并关闭。

### 5.4 建议的服务端判定流程

```text
member = archive / name
if not member.exists():                      # L1
    -> 404/路径错误，与材料内容无关
raw = member.read_bytes()                    # L2；失败即归档责任
    # RuntimeError  -> 加密问题（401/需密码），不要尝试解码
    # BadZipFile    -> 归档损坏，隔离原文件并要求重传；容错选项无效
text = raw.decode(declared_encoding)         # L3；只在内存中处理，raw 原样留存
    # UnicodeDecodeError
    #   -> 保留 raw，预览降级：replace/backslashreplace 并显式标注“含解码失败”
    #   -> 上报“编码不可读”指标，与“归档损坏”指标分开
下载请求：永远重新从归档走 read_bytes()/open('rb')，不读取任何预览缓存
```

---

## 6. 附：实测记录与复现要点

验证环境：Python 3.12.3，`sys.path` 前置本仓库后导入本地 `zipp`，全部脚本以 `python3 -I` 运行；
脚本与测试归档分目录存放，路径经 argv 传入（遵循不可信数据隔离要求）。

实测覆盖并确认：

1. 缺失成员 `exists()=False`、`open()` 抛 `FileNotFoundError`；目录 `open()` 抛 `IsADirectoryError`；
2. 健康归档中含非法 UTF-8 字节的成员 `read_bytes()` 完全成功，仅 strict 文本解码抛 `UnicodeDecodeError`；
3. 翻转本地数据字节制造 CRC 损坏：`exists()=True`、`open()` 成功、`read()`/`read_bytes()` 抛 `Bad CRC-32`；截断归档抛 `File is not a zip file`；
4. `zip -P` 生成的真实加密成员：无密码/错密码在 `open()` 即抛两类 `RuntimeError`，正确密码读出原字节；
5. `replace` 产出 `�` 且重编码不可还原；`surrogateescape` 可逐字节往返；`ignore` 静默丢字节；
6. 错误但合法的编码产生无异常乱码；
7. 32KB 损坏成员在分块读取中先交付约 24KB 残片、后抛 `BadZipFile`；
8. 容错预览后再次 `read_bytes()` 与预览前逐字节相等；
9. 流耗尽后二次 `read()` 为空，重新 `open()` 可再次完整读取。

相关代码位置：成员检查 `zipp/__init__.py:334-338`；二进制/文本分流 `:339-346`；
编码归一化 `:193-195`；`read_text` `:371-374`；`read_bytes` `:376-378`；
存在性 `:392-393`。编码容错行为的固定测试见 `tests/test_path.py:152-177`。
