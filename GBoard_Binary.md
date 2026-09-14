# Gboard 二进制词典（gboardbin）

`gboardbin` 是深蓝词库转换新增的格式，用于生成 **Gboard 的二进制用户词典
`user_dict_3_3`**（Android / iOS 通用格式）。

与项目已有的 `gboard`（制表符文本格式）不同：

| 格式代码 | 说明 | 用途 |
|---|---|---|
| `gboard` | 制表符文本 | Gboard 设置里「个人字典」的文本导入 |
| **`gboardbin`** | **二进制 `user_dict_3_3`** | **直接替换 Gboard 的用户词典文件** |

支持**导入**与**导出**双向转换。

---

## 一、使用方法

### 命令行

```bash
# 构建
dotnet build src/ImeWlConverterCmd

# 无拼音的纯汉字词表 → Gboard 二进制词典
dotnet src/ImeWlConverterCmd/bin/Debug/net10.0/ImeWlConverterCmd.dll \
  -i word -o gboardbin -O out.dict 词表.txt

# 带拼音的词表（ggpy / rime / 搜狗拼音等）
dotnet src/ImeWlConverterCmd/bin/Debug/net10.0/ImeWlConverterCmd.dll \
  -i ggpy -o gboardbin -O out.dict 词表.ggpy

# 反向：读 Gboard 词典
dotnet src/ImeWlConverterCmd/bin/Debug/net10.0/ImeWlConverterCmd.dll \
  -i gboardbin -o sgpy -O out.txt user_dict_3_3

# 查看格式列表
dotnet src/ImeWlConverterCmd/bin/Debug/net10.0/ImeWlConverterCmd.dll --list-formats
```

### 图形界面

在输出格式中选择 **「Gboard 二进制词典」**（不是「Gboard」）。

### 关于注音

绝大多数输入格式都带注音（搜狗拼音、QQ 拼音、百度拼音、微软拼音、Rime、谷歌拼音等）。
**源词库给出的注音会被直接采用**，不再额外派生其它读音 —— 与其他导出器一致，
每个词只生成一个拼音路径。

```
源注音 yin xing   →  yinxing
源注音 fang pian  →  fangpian
```

纯词表（无注音）输入时，沿用上游的编码生成结果：优先查项目 `WordPinyin.txt`
的词组注音，否则取 `ChineseCode.txt` 中该字的默认读音。

```
银行 → yinhang    方便 → fangbian    曾经 → cengjing
```

> 多音字（如 行 xing/hang、便 bian/pian、曾 ceng/zeng）的实际读音
> 完全由输入词库决定。带注音的词库能给出准确读音；纯词表只能取默认读音。
> 如需指定读音，请使用带注音的输入格式。

---

## 二、编码规则

### PUA 拼音码

Gboard 用私用区（PUA）字节序列表示拼音：

```
c0 码 = { 0xEE, 声母索引, 0x80 }          缩写（只标声母）
c1 码 = { 0xEE, 声母索引, 韵母索引 }       完整
```

声调**完全忽略**（妈/麻/马/骂 同码）。

**声母 24 个**

| 索引 | 声母 | 索引 | 声母 | 索引 | 声母 | 索引 | 声母 |
|---|---|---|---|---|---|---|---|
| `0x81` | 零声母 | `0x87` | g | `0x8d` | n | `0x93` | t |
| `0x82` | b | `0x88` | h | `0x8e` | p | `0x94` | w |
| `0x83` | c | `0x89` | j | `0x8f` | q | `0x95` | x |
| `0x84` | ch | `0x8a` | k | `0x90` | r | `0x96` | y |
| `0x85` | d | `0x8b` | l | `0x91` | s | `0x97` | z |
| `0x86` | f | `0x8c` | m | `0x92` | sh | `0x98` | zh |

**韵母 33 个**

| 索引 | 韵母 | 索引 | 韵母 | 索引 | 韵母 | 索引 | 韵母 |
|---|---|---|---|---|---|---|---|
| `0x82` | ang | `0x8b` | uai | `0x93` | iao | `0x9d` | i |
| `0x83` | ei | `0x8c` | en | `0x94` | ian | `0x9e` | o |
| `0x85` | ai | `0x8d` | iong | `0x96` | eng | `0x9f` | uo |
| `0x86` | in | `0x8e` | uan | `0x97` | iang | `0xa0` | un |
| `0x87` | iu | `0x8f` | ia | `0x98` | ui | `0xa1` | u |
| `0x88` | ong | `0x90` | ing | `0x9a` | uang | `0xa2` | v(ü) |
| `0x89` | ao | `0x91` | ie | `0x9b` | a | `0xa3` | ve |
| `0x8a` | an | `0x92` | er | `0x9c` | e | `0xa4` | ou |
| | | | | | | `0xa5` | ua |

> 注意：`ue` 要归一化为 `ve` —— 项目 `ChineseCode.txt` 用 `jue/que/xue/yue/lue/nue`，
> Gboard 用 `jve/qve/xve/yve/lve/nve`，不转换会导致含这些字的词条整条无法导出。

### 路径构造

| 字符 | 编码 |
|---|---|
| 汉字 | 3 字节 PUA |
| ASCII **字母/数字** | 1 字节**小写** ASCII |
| ASCII 其它（空格 / 撇号 / 标点） | **剥离** |

```
m A上平安   →  ma  + 上平安
you'd就     →  youd + 就
T恤         →  t   + 恤
```

### 多音字

多音字的读音由**输入词库的注音**决定，导出时不再额外派生其它读音：

```
输入 ggpy：银行  →  yin xing    →  KEY: yinxing
输入 word：银行  →  (无注音)     →  KEY: yinhang   (字表默认读音)
```

这与项目其他导出器的行为一致 —— 都使用 `entry.Code` 的主编码，
每个词对应一个拼音路径。

> 格式本身**支持**一个词带多个 KEY 条目（指向同一个 VAL），官方词典中就有
> 这样的词（如 `了` = le/liao）。导入时若遇到这种词典，会正常解析；
> 导出时每个词仍只写一个 KEY。

### Emoji

按**中文名**编码，音节数可能多于码点数：

```
🐊   = 鳄鱼  →  ee819c ee96a1      （2 音节 / 1 码点）
🐴   = 马    →  ee8c9b             （1 音节 / 1 码点）
🐱哥        →  ee8c89 ee879c       （2 音节 / 2 码点）
```

---

## 三、文件结构

```
[16B 头]   magic 96 A4 CB A7 | 0 | version=3 | 1
[proto0]   field1 = Σ(所有 KEY 条目的 F1)
[proto1]   field5 = FPT2 条目总数
"VariableValueLengthTrie"
"DATrie"
"DA-TRIE\0" + crc64 + 536B 结构 + 8×N 节点
FPT1（6 字节/行）
P-TABLE（4 字节/槽）
FPT2（14 字节/条）
```

### 查找链

```
拼音路径 → DA-trie 走到终端节点
        → 终端节点 base ÷ 6 = F1 行号
        → F1 行 → P-TABLE 槽
        → P-TABLE 槽 → FPT2 字节偏移
        → FPT2 条目 → 键/值
```

### 关键不变式

1. **P-TABLE 双索引** —— 每个 FPT2 条目同时出现在 `key_node` 的链和 `val_node` 的块中，
   因此 `F1.kind` = 引用该节点的条目总数
2. **F1 行 6 字节** = `[kind:u8][val:u16][slot_hi:u8][hash:u16]`，
   槽号 `slot = (val >> 1) | (slot_hi << 15)`（23 位）
3. **DA-trie 终端节点 `base` = 6 × F1 行号**
4. **词表按 KEY 路径字节序排序**
5. **KEY 的 F1 值全局唯一** —— 同音组平局会导致点选候选时死循环

---

## 四、三个必须满足的硬约束

| 约束 | 违反后果 |
|---|---|
| 文件总长度 **8 字节对齐**（末尾补 `0x00`） | Gboard 拒绝并**清空**词典 |
| **CRC64 初值 = 多项式**（`0xAB0547580DAAC74E`，不是 0） | 校验和不匹配 → 同样被拒绝 |
| 魔数写成**字节序列** `96 A4 CB A7` | 按 u32 小端写会变成 `A7 CB A4 96` → 拒绝 |

这三条的共同症状都是：**词打不出来**，且设备上的词典被 Gboard 重置成空词典。

> ⚠️ 它们**不影响任何结构校验** —— 魔数、CRC、双索引、空闲链表全对，
> 只有 2~6 个字节或一个初值不对。排查时需要逐字节比对已知可用的文件。

---

## 五、规模上限

| 字段 | 上限 |
|---|---|
| P-TABLE 槽号（23 位） | **8,388,607** ← 实际瓶颈 |
| F1 行数 / FPT2 条目（`u32`） | 42.9 亿 |
| DA-trie 节点（`i32`） | 21.4 亿 |
| 单条 `F1.kind`（`u8`） | 255 |

每词约 11 个槽 → **约 76 万词 / 约 250 MB**。

实测：13,955 词 → 3.89 MB，构建约 1.1 秒。

---

## 六、部署到设备

### iOS

```bash
UD=/var/mobile/Containers/Shared/AppGroup/<UUID>/UserDict

scp out.dict root@<设备IP>:/tmp/new.dict
ssh root@<设备IP> "
  killall -9 Gboard; killall -9 GboardKeyboard; sleep 2
  cp /tmp/new.dict $UD/user_dict_3_3
  chown mobile:mobile $UD/user_dict_3_3
  chmod 644 $UD/user_dict_3_3
  rm -f $UD/user_dict_3_3.tmp
  killall -9 Gboard 2>/dev/null; killall -9 GboardKeyboard 2>/dev/null
"
```

> **顺序很重要**：杀进程 → 放文件 → 再杀一次。
> 否则残留的键盘扩展进程会用内存里的旧副本覆盖文件。

### Android

```bash
adb push out.dict /data/local/tmp/new.dict
adb shell "su -c '
  UD=/data/data/com.google.android.inputmethod.latin/files
  killall -9 com.google.android.inputmethod.latin; sleep 2
  cp /data/local/tmp/new.dict \$UD/user_dict_3_3
  chown 10174:10174 \$UD/user_dict_3_3
  chmod 600 \$UD/user_dict_3_3
  rm -f \$UD/user_dict_3_3.tmp
'"
```

### 验证要点

1. 打开键盘输入拼音 → 部署的词应出现在候选里
2. **逐个点选同音候选** → 确认不卡死
3. 输入一个新词并记住 → 确认增量学习正常
4. 拉回文件解析 → 部署的词应 100% 存在

---

## 七、验证方法

建议自测覆盖以下场景：

| 场景 | 示例词 |
|---|---|
| 单字 | 我 |
| 2 字词 | 你好 |
| 3 字以上 | 图书馆 |
| 同音组（多词共享 KEY 路径） | 期中 期终 |
| 多音字（读音随词库） | 银行 方便 曾经 音乐 |
| 混合字长 | 银行 方便 天气预报 |
| 含 ASCII | A股 T恤 |
| 无变体词 | 晚安 |

**结构等价性验证（推荐）** —— 走一遍查找链
`key → DA-trie → F1 行 → P-TABLE 槽 → FPT2 条目`，
确认每个词的 KEY/VAL 路径都能命中正确的条目。
这只要求文件能被 Gboard 正确读取。

**字节一致性验证** —— 与已知输出逐字节比对。这要求完全相同的布局选择
（槽位分配顺序、行号分配），一般不需要。

---

## 八、实现注意事项

以下问题在实现过程中实际遇到过，记录供参考：

| 问题 | 现象 | 原因 |
|---|---|---|
| 文件长度未对齐 | 词典被清空 | 末尾缺少 `0x00` 填充 |
| CRC64 初值为 0 | 词典被清空 | 初值必须是多项式本身 |
| 魔数按 u32 写 | 词打不出但能学习 | 小端序把字节倒过来 |
| `ue` 未归一化 | 含 `jue/que/xue/yue` 的词整条丢失 | 与 Gboard 的 `ve` 写法不一致 |
| `F1.kind` 溢出处 | 超长同音链查找失败 | `kind` 是 `u8`，单链上限 255 |
| 数组引用被提前捕获 | trie 无限增长直至内存耗尽 | `Array.Resize` 后向旧数组赋值（见下） |
| 边插入边记录终端节点 | 查找全部错位 | `relocate` 会搬移节点 |

### 数组别名陷阱

```csharp
// ❌ Base 的数组引用在求值右侧之前就被捕获；
//    FindBase 内部触发 Array.Resize 换掉数组对象后，赋值写进了旧数组 → 丢失
Base[(int)v10] = (uint)U(FindBase(...));
```

修法是把 `base`/`check` 包成带索引器的容器，赋值变成方法调用，内部数组可安全替换。

### 插入与解析要分两步

```csharp
foreach (var t in insertOrder)
    if (trie.Lookup(t.Path) is null) trie.Insert(t.Path, 0);   // ① 全部插入

foreach (var t in insertOrder)                                  // ② 再统一解析
    term[(t.Item, t.Name)] = trie.Lookup(t.Path)!;
```
