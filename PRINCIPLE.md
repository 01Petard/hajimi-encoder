# Hajimi Encoder 加密解密原理说明

## 1. 概述

`hajimi-encoder` 是一个将普通文本转换为“哈、基、米”字符序列的文本编码工具。其核心思想是将原始文本编码为由“哈、基、米”表示的三进制字符序列。它并不是 AES、RSA、ChaCha20 等现代密码学意义上的加密算法，而是一套**基于 Unicode 数值转换、三进制编码、自定义字符映射、随机偏移和简单密钥偏移实现的可逆文本编码与混淆算法**。

### 原理概述

在编码过程中，程序首先将每个 UTF-16 字符转换为对应的 Unicode 数值，并在此基础上叠加固定偏移、随机偏移以及可选的私钥偏移；随后将偏移后的数值转换为三进制，根据随机偏移量对三进制数据进行循环移位，并将随机偏移量和数据长度等解码所需信息一并写入编码结果；最后通过自定义字符映射，将三进制中的 `0`、`1`、`2` 分别替换为“哈”、“基”、“米”，形成最终的“哈基米”文本。

解码过程则按照相反顺序执行：解析随机偏移和长度信息，将“哈、基、米”还原为三进制数据，逆向执行循环移位和数值偏移，最终恢复原始 Unicode 字符。从密码学角度来看，该方案的本质是**可逆文本编码与数据混淆**，而非具备密码学安全性的加密算法，因此不适合用于保护密码、密钥、Token 或其他敏感信息。

具体实现位于仓库的 `js/script.js` 中，其中 `encodeHajiami()` 负责编码过程，`decodeHajiami()` 负责对应的逆向解码过程。

### 整理设计

其核心思想可以概括为如下一套正反可逆的操作逻辑：

```text
原始字符
    ↓
Unicode 编码值
    ↓
数值偏移
    ↓
转换为三进制
    ↓
补齐长度
    ↓
三进制循环移位
    ↓
0 / 1 / 2 替换为 哈 / 基 / 米
    ↓
生成最终密文
```

具体而言，每一层做的事是这样的：

```text
第一层：字符数值化

字符 → Unicode
```

```text
第二层：数值扰动

Unicode + 固定偏移 + 随机偏移 + 私钥偏移
```

```text
第三层：三进制编码

十进制 → Base 3
```

```text
第四层：结构混淆

Padding + Circular Rotation + Length Metadata + Random Shift Metadata
```

```text
第五层：语言外观

0 → 哈
1 → 基
2 → 米
```

最终实现：

```text
普通文本

↓ Unicode

数字

↓ 偏移

扰动后的数字

↓ 三进制

012012...

↓ 循环移位和元数据包装

012210...

↓ 自定义字符表

哈基米米基哈...
```

---

## 2. 核心思想

整个算法的核心建立在**三进制编码**之上。

因为三进制只有三个数字：

```text
0
1
2
```

项目默认将它们映射成三个汉字：

```text
0 → 哈
1 → 基
2 → 米
```

正向映射：

```javascript
mapping = {
    '0': '哈',
    '1': '基',
    '2': '米'
};
```

反向映射：

```javascript
reverseMapping = {
    '哈': 0,
    '基': 1,
    '米': 2
};
```

例如三进制：

```text
01221001
```

经过字符替换之后：

```text
哈基米米基哈哈基
```

因此`哈基米`本身并不携带特殊信息，只是分别充当`012`三个三进制数字的表现形式。

### 自定义“语言”的本质

由于：

```text
哈 → 0
基 → 1
米 → 2
```

只是一个字符表映射，因此完全可以换成其他三个不同字符。

例如：

```text
0 → 喵
1 → 呜
2 → 汪
```

那么：

```text
01221001
```

就会变成：

```text
喵呜汪汪呜喵喵呜
```

同理，也可以设置：

```text
0 → A
1 → B
2 → C
```

那么同样的数据就是：

```text
ABCCBAAB
```

因此所谓“哈基米语言”实际上就是：

```text
Base-3 数据
+
自定义 Alphabet
```

可以把它类比为 Base64：

```text
Base64：

0~63
    ↓
A-Z a-z 0-9 + /
```

而 Hajimi Encoder：

```text
0~2
 ↓
哈 基 米
```

只是编码基数不同。

### 字符加密

为了理解算法，可以以字符`A`为例演示**获取字符 Unicode 值**。

JavaScript 中：

```javascript
'A'.charCodeAt(0)
```

结果：

```text
65
```

因此：

```text
A
↓
Unicode / UTF-16 Code Unit
↓
65
```

项目对字符串中的每个字符依次执行这个操作。

核心逻辑类似：

```javascript
let unicodeValue = char.charCodeAt(0);
```

### 随机偏移量

对于每一个字符，程序都会生成一个：

```text
0 ~ 8
```

之间的随机整数：

```javascript
Math.floor(Math.random() * 9)
```

即：

```text
randomShift ∈ [0, 8]
```

这个随机值承担两个作用：

1. 修改字符 Unicode 数值
2. 对三进制数据进行循环移位

这样做的效果是：相同明文多次加密时，可以保证不一定得到完全一样的密文，保证加密的随机性和独特性，提升安全性。

#### randomShift 的编码方式

randomShift 范围为：

```text
0 ~ 8
```

而两位三进制恰好可以表示：

```text
00 ~ 22
```

即：

```text
3² = 9
```

正好 9 种状态：

```text
十进制    三进制

0         00
1         01
2         02
3         10
4         11
5         12
6         20
7         21
8         22
```

所以 randomShift 固定使用：

```text
2 个三进制数字
```

保存。

#### 保存 randomShift 的必要性

问题随之产生：

如果：

```text
002121
```

被变成：

```text
210021
```

解密程序必须知道：

```text
刚才到底右移了几位？
```

否则无法还原。

因此：randomShift 本身也必须写入密文。

#### 为什么相同文本每次可能不同

算法对每一个字符都生成：

```text
randomShift ∈ [0,8]
```

因此同一个：

```text
A
```

第一次可能：

```text
randomShift = 2
```

第二次：

```text
randomShift = 7
```

于是：

```text
Unicode 偏移不同
循环移位不同
lengthIndicator 表现不同
randomShift 前缀不同
```

最终“哈基米”字符串自然不同。

所以：

```text
encrypt("hello")
```

连续执行两次，很可能：

```text
cipher1 ≠ cipher2
```

但：

```text
decrypt(cipher1) = hello
decrypt(cipher2) = hello
```

randomShift 并不是密码学意义上的随机盐，虽然它使密文具有随机性，但不能把它等同于：

```text
AES-GCM nonce
IV
salt
```

因为 `randomShift`：

```text
直接编码在每个字符块前两位
```

解密程序无需任何秘密信息就可以读出来。

例如：

```text
哈米
```

就是：

```text
02₃
```

直接得到：

```text
randomShift = 2
```

因此它主要承担的是：**随机混淆和改变密文外观**，而不是提供真正的密码学安全性。

### Unicode 数值偏移

程序内部还存在一个固定基础偏移：

```text
baseShift = 3
```

如果没有设置私钥，那么字符总偏移量为：

```text
totalShift = baseShift + randomShift
```

假设：

```text
baseShift   = 3
randomShift = 2
```

那么：

```text
totalShift = 5
```

原始字符：

```text
A = 65
```

偏移后：

```text
65 + 5 = 70
```

因此：

```text
A
↓
65
↓
+5
↓
70
```

数学表达：

```
U' = U + B + R
```

其中：

```text
U' = 偏移后的 Unicode 值
U  = 原始 Unicode 值
B  = baseShift，固定为 3
R  = randomShift，范围 0~8
```

代码中的所谓 Caesar Encrypt，实际上就是简单的整数加法：

```javascript
function caesarEncrypt(unicodeVal, shift) {
    return unicodeVal + shift;
}
```

因此这里的“凯撒加密”并不是传统意义上对字母表进行轮转，而只是：

```text
Unicode Code Unit + offset
```

### 私钥模式

项目还允许用户输入一个：

```text
privateKey
```

如果存在私钥，总偏移量则变为：

```text
totalShift = baseShift + randomShift + privateKeyShift    
```

数学表示：

```
U' = U + B + R + K_i
```

其中：

```text
U' = 偏移后的 Unicode 值
U  = 原始 Unicode 值
B  = baseShift，固定为 3
R  = randomShift，范围 0~8
K_i = 当前字符对应的私钥偏移值
```

假设私钥：

```text
A
```

首先得到：

```text
'A'.charCodeAt(0) = 65
```

然后转成字符串：

```text
"65"
```

再逐位拆开：

```text
6
5
```

于是得到：

```text
[6, 5]
```

作为私钥偏移数组。

再比如私钥：

```text
AB
```

Unicode：

```text
A → 65
B → 66
```

分别拆分：

```text
65 → [6, 5]
66 → [6, 6]
```

最终：

```text
[6, 5, 6, 6]
```

如果待加密文本长度超过私钥数组长度，则循环使用。

例如：

```text
privateKeyShift：[6, 5]
```

待加密文本：

```text
ABCDEFG
```

需要 7 个偏移值，那么扩展为：

```text
[6, 5, 6, 5, 6, 5, 6]
```

可以抽象为：

```javascript
shift[i] = keyShift[i % keyShift.length];
```

所以整个私钥机制，本质上类似：**循环重复使用的小整数加法密钥流**。

### 将偏移量转成“哈基米”

例如：

```text
randomShift = 2
```

三进制：

```text
02
```

对应：

```text
0 → 哈
2 → 米
```

所以：

```text
02
↓
哈米
```

也就是说：

> 每个字符密文最前面的两个“哈基米字符”，实际上携带了 randomShift。

## 3. Unicode编码三进制转换

得到偏移后的 Unicode 数值后，程序会把它转换成三进制。

继续使用前面的例子：

```text
A → 65
```

经过偏移：

```text
70
```

十进制 `70` 转换成三进制：

```text
70₁₀ = 2121₃
```

因此：

```text
70
↓
2121
```

这个步骤由类似下面的逻辑实现：

```text
不断：

value % 3
value = floor(value / 3)
```

直到数值变为 0。

### 三进制长度补齐

不同 Unicode 数值转换为三进制后长度不同。

例如可能出现：

```text
2121
100221
120012201
...
```

如果直接把所有字符拼接：

```text
2121100221120012201
```

解密程序无法判断：

```text
前几个数字属于第一个字符？
后几个数字属于第二个字符？
```

因此必须设计**字符边界**。

项目采用三档固定长度：

```text
6 位
9 位
12 位
```

### 三进制长度分级

转换出的三进制长度：

```text
≤ 6
```

则补齐为：

```text
6 位
```

长度：

```text
7 ~ 9
```

补齐：

```text
9 位
```

长度：

```text
10 ~ 12
```

补齐：

```text
12 位
```

对应长度标识：

```text
lengthIndicator = 0 → 6 位
lengthIndicator = 1 → 9 位
lengthIndicator = 2 → 12 位
```

**补零示例如下**

前面：

```text
70 → 2121
```

只有四位。

因此选择：

```text
6 位格式
```

左侧补零：

```text
2121
↓
002121
```

同时记录：

```text
lengthIndicator = 0
```

因为：

```text
0 → 6 位
```

### 三进制循环移位

得到固定长度三进制数据后，算法并不会直接进行“哈基米”转换。

还会执行一次：

> **循环右移**

右移位数就是前面生成的：

```text
randomShift
```

例如：

```text
randomShift = 2
```

当前数据：

```text
002121
```

右移两位：

```text
原始：

0 0 2 1 2 1

取最后两位：

2 1

移到最前面：

2 1 0 0 2 1
```

最终：

```text
210021
```

**这里不是普通位移运算**

需要特别注意：

它不是：

```text
>>
```

这种二进制位运算。

而是字符串意义上的：

```text
Circular Right Rotation
```

即：

```text
ABCDEF
```

循环右移两位：

```text
EFABCD
```

代码本质类似：

```javascript
str.slice(-n) + str.slice(0, -n)
```

## 4. 长度标识混淆

如果长度标志直接保存：

```text
0 → 6 位
1 → 9 位
2 → 12 位
```

结构过于明显。

所以项目又使用：

```text
randomShift
```

修改长度标识。

计算：

\[
L' = (L + R) \bmod 3
\]

其中：

```text
L  = 原始 lengthIndicator
R  = randomShift
L' = 实际写入密文的长度标识
```

### 长度标识示例

假设：

```text
原始长度 = 6
```

因此：

```text
L = 0
```

又有：

```text
R = 2
```

那么：

```text
L' = (0 + 2) % 3
   = 2
```

映射：

```text
2 → 米
```

于是密文中的长度字符就是：

```text
米
```

### 解密时恢复长度

解密时执行逆运算：

\[
L = (L' - R + 9) \bmod 3
\]

之所以加 `9`，主要是避免 JavaScript `%` 对负数产生负余数的问题。

例如：

```text
L' = 2
R  = 2
```

那么：

```text
(2 - 2 + 9) % 3
= 9 % 3
= 0
```

恢复：

```text
0
```

于是知道：

```text
payload 长度 = 6
```

---

## 5. 密文数据结构

因此一个字符最终实际上由三部分组成：

```text
┌────────────────┬────────────────┬──────────────────────────┐
│ randomShift    │ length         │ payload                  │
│ 2 位           │ 1 位           │ 6 / 9 / 12 位            │
└────────────────┴────────────────┴──────────────────────────┘
```

即：

```text
[randomShift][lengthIndicator][trinaryPayload]
```

其中：

```text
randomShift      固定 2 位
lengthIndicator  固定 1 位
payload          6 / 9 / 12 位
```

所以一个原始字符最终密文长度可能为：

```text
2 + 1 + 6  = 9
2 + 1 + 9  = 12
2 + 1 + 12 = 15
```

即：

```text
9
12
15
```

个“哈/基/米”字符。

---

## 6 字符映射

完成前面的所有步骤之后，现在的数据实际上仍然只是：

```text
0
1
2
```

组成的三进制字符串。

最后一步才是：

```text
0 → 哈
1 → 基
2 → 米
```

例如：

```text
02 2 210021
```

可以理解为：

```text
randomShift = 02
length      = 2
payload     = 210021
```

合并：

```text
02210021
```

映射：

```text
0 → 哈
2 → 米
2 → 米
1 → 基
0 → 哈
0 → 哈
2 → 米
1 → 基
```

于是：

```text
哈米米基哈哈米基
```

实际长度会根据 payload 长度变化。

---

## 7. 算法流程

### 加密

```text
输入字符串
    │
    ↓
逐个读取字符
    │
    ↓
charCodeAt()
    │
    ↓
得到 Unicode Code Unit U
    │
    ↓
生成 randomShift R
    │
    ↓
读取私钥偏移 Ki
    │
    ↓
U' = U + 3 + R + Ki
    │
    ↓
U' 转三进制
    │
    ↓
根据长度补齐为
6 / 9 / 12 位
    │
    ↓
生成 lengthIndicator
    │
    ↓
payload 根据 R 循环右移
    │
    ↓
randomShift 转为两位三进制
    │
    ↓
lengthIndicator 根据 R 混淆
    │
    ↓
拼接：

[R][L][payload]
    │
    ↓
0 → 哈
1 → 基
2 → 米
    │
    ↓
最终 Hajimi 密文
```

### 加密伪代码

```text
function encrypt(text, key):

    keyShift = parseKey(key)

    result = ""

    for each character c:

        U = unicode(c)

        R = random(0, 8)

        K = keyShift[currentIndex]

        shifted = U + 3 + R + K

        trinary = base3(shifted)

        if length <= 6:
            payloadLength = 6
            L = 0

        else if length <= 9:
            payloadLength = 9
            L = 1

        else:
            payloadLength = 12
            L = 2

        payload = leftPad(trinary, payloadLength, "0")

        payload = rotateRight(payload, R)

        encodedShift = base3(R).padLeft(2)

        encodedLength = (L + R) % 3

        block =
            encodedShift
            + encodedLength
            + payload

        block =
            replace:
                0 → 哈
                1 → 基
                2 → 米

        result += block

    return result
```

### 解密

```text
哈基米密文
    ↓
哈 / 基 / 米 → 0 / 1 / 2
    ↓
读取前 2 位 randomShift
    ↓
读取第 3 位 lengthIndicator
    ↓
恢复真正 payload 长度
    ↓
读取 payload
    ↓
循环左移 randomShift 位
    ↓
三进制 → 十进制
    ↓
恢复 Unicode
    ↓
减去 baseShift
    ↓
减去 randomShift
    ↓
减去 privateKeyShift
    ↓
String.fromCharCode()
    ↓
恢复原字符
```

### 解密伪代码

```text
function decrypt(cipher, key):

    result = ""

    while cipher not finished:

        R = readNext2Trits()

        encodedLength = readNextTrit()

        L =
            (encodedLength - R + 9) % 3

        if L == 0:
            payloadLength = 6

        if L == 1:
            payloadLength = 9

        if L == 2:
            payloadLength = 12

        payload =
            readNext(payloadLength)

        payload =
            哈 → 0
            基 → 1
            米 → 2

        payload =
            rotateLeft(payload, R)

        shifted =
            parseBase3(payload)

        K =
            keyShift[currentIndex]

        U =
            shifted
            - 3
            - R
            - K

        character =
            fromUnicode(U)

        result += character

    return result
```
