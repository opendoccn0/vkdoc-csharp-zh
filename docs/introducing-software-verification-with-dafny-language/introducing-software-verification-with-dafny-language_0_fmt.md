![](img/cover_image.jpg)

![](img/index-1_1.jpg)

# 软件验证入门：使用 Dafny 语言证明程序正确性

## 博罗·西特尼科夫斯基

*使用 Dafny 语言进行软件验证入门：证明程序正确性*

博罗·西特尼科夫斯基

北马其顿，斯科普里

ISBN-13（平装）：978-1-4842-7977-9

ISBN-13（电子版）：978-1-4842-7978-6

[`doi.org/10.1007/978-1-4842-7978-6`](https://doi.org/10.1007/978-1-4842-7978-6)

版权所有 © 2022 博罗·西特尼科夫斯基

本作品受版权保护。出版商保留所有权利，无论是涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理方式的复制权，以及信息存储与检索、电子改编、计算机软件，或现在已知或以后开发的类似或不同方法的传输权。

本书中可能出现商标名称、标识和图像。我们并未在每次出现商标名称、标识或图像时使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以利于商标所有者，且无意侵犯商标权。

本出版物中使用的商品名称、商标、服务标志和类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的表达意见。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

Apress Media LLC 董事总经理：Welmoed Spahr

采购编辑：Steve Anglin

开发编辑：James Markham

协调编辑：Mark Powers

封面设计：eStudioCalamar

封面图片：Eugene Golovesov 拍摄于 Unsplash (www.unsplash.com)

全球图书贸易发行：Apress Media, LLC, 1 New York Plaza, New York, NY 10004, U.S.A. 电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家`特拉华州`公司。

有关翻译信息，请发送电子邮件至 booktranslations@springernature.com；有关重印、平装本或音频版权，请发送电子邮件至 bookpermissions@springernature.com。

Apress 图书可批量购买用于学术、企业或促销用途。大多数图书也提供电子版和许可证。更多信息，请参考我们的印刷版和电子版批量销售网页：`http://www.apress.com/bulk-sales`。

作者在本书中引用的任何源代码或其他补充材料，读者可在 GitHub (`github.com/apress`) 上获取。更多详细信息，请访问 `http://www.apress.com/source-code`。

印刷于无酸纸上

*谨以此书献给我的家人，尤其是我的挚爱，我的妻子迪亚娜，以及我的女儿扎克利娜和我的儿子赫里斯蒂扬。*

## 目录

关于作者 ���������������������������������������������������������������������������������ix

关于技术审校 �����������������������������������������������������������������������������xi

前言 ����������������������������������������������������������������������������������������������xiii

语言与系统 �����������������������������������������������������������������������������������xv

### 第 1 章：我们的第一个程序 ���������������������������������������������������������������1

### 第 2 章：逻辑 ������������������������������������������������������������������������������������7

#### 2.1. 命题逻辑 .........................................................................................7

#### 2.2. 谓词逻辑与量词 ...........................................................................14

### 第 3 章：计算 ��������������������������������������������������������������������������������������19

#### 3.1. 变量与断言 ..................................................................................20

#### 3.2. 方法与函数 ....................................................................................22

#### 3.3. 谓词（触发器）与引理 ..............................................................25

#### 3.4. 循环 ...........................................................................................................26

#### 3.5. 类型与模式匹配 .........................................................................30

### 第 4 章：数学基础 ��������������������������������������������������������������������������������37

#### 4.1. 集合论 ....................................................................................................37

#### 4.2. 类型论 ..................................................................................................43

v

目录

# 第 5 章：证明 ��������������������������������������������������������������������������������47

[5.1. 真值表证明](https://doi.org/10.1007/978-1-4842-7978-6_5#Sec1) 49

[5.2. 三列证明](https://doi.org/10.1007/978-1-4842-7978-6_5#Sec2) 51

[5.3. 形式证明](https://doi.org/10.1007/978-1-4842-7978-6_5#Sec3) 53

[5.4. 相继式演算符号](https://doi.org/10.1007/978-1-4842-7978-6_5#Sec4) 56

[5.5. 示例：证明一个数学性质](https://doi.org/10.1007/978-1-4842-7978-6_5#Sec5) 58

# 第 6 章：规约 �����������������������������������������������������������������������������������61

[6.1. 霍尔逻辑](https://doi.org/10.1007/978-1-4842-7978-6_6#Sec1) 61

[6.2. Z3 与 Dafny](https://doi.org/10.1007/978-1-4842-7978-6_6#Sec2) 65

[6.3. 前置条件与后置条件](https://doi.org/10.1007/978-1-4842-7978-6_6#Sec3) 67

[6.4. 不变量](https://doi.org/10.1007/978-1-4842-7978-6_6#Sec4) 68

[6.5. 数组](https://doi.org/10.1007/978-1-4842-7978-6_6#Sec5) 70

[6.6 终止性](https://doi.org/10.1007/978-1-4842-7978-6_6#Sec6) 72

[6.7 示例：在数组中查找最大值](https://doi.org/10.1007/978-1-4842-7978-6_6#Sec7) 74

# 第 7 章：数学归纳法 ����������������������������������������������������77

[7.1 Dafny 中的归纳法](https://doi.org/10.1007/978-1-4842-7978-6_7#Sec1) 79

[7.2 在 Dafny 中手动证明归纳法](https://doi.org/10.1007/978-1-4842-7978-6_7#Sec2) 81

# 第 8 章：验证练习��������������������������������������������������������85

[8.1 一个奇特的实现](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec1) 85

[8.2 星期日](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec2) 87

[8.3 数学性质](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec3) 88

[8.4 代数](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec4) 89

[8.5 杂项算法](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec5) 90

[8.6 素数](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec6) 97

[8.7 形式化证明](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec7) 98

[8.8 解答](https://doi.org/10.1007/978-1-4842-7978-6_8#Sec8) 100

vi

目录

# 第 9 章：实现一个形式化系统 ��������������������������������������113

# 附录 A：哥德尔定理

# 结论

# 参考文献

# 索引

vii

## 关于作者

**Boro Sitnikovski** 拥有超过 10 年的专业软件工程师经验。他 10 岁时就开始在 Intel x86 架构上使用汇编语言进行编程。高中期间，他在编程竞赛中多次获奖，名次从第四名到第三名和第一名不等。

他毕业于信息学专业；他的学士论文题目是“使用代数数据结构进行 Haskell 编程”，硕士论文题目是“虚拟机指令集的形式化验证”。他还发表过关于软件验证的论文。他的其他研究兴趣包括编程语言、数学、逻辑、算法以及编写正确的软件。

他坚信开源理念，并为多个开源项目做出贡献。

业余时间，他喜欢与家人共度时光。

ix

## 关于技术审校

**Aleksandar Stankov** 拥有超过 10 年的专业软件工程师、软件架构师和首席技术官经验。他曾在美国、挪威、德国和北马其顿参与过不同的项目。他是一名计算机工程师，拥有脑机接口方向的学士学位和项目管理方向的硕士学位，其硕士论文题目是“软件项目中的质量管理”。

去年，他专注于创办一家名为“Relaxifyapp”的心理健康初创公司，旨在通过移动应用程序改善人们的健康状况。

他的兴趣包括区块链、微服务、Web 3.0 和移动应用程序。

xi

## 前言

我一直对从第一性原理理解事物感兴趣。我相信这种兴趣自然而然地引导我学习了数学。写作是我理清思路的一种方式，1 这便促成了您现在正在阅读的这本书。

每个程序员在其职业生涯中都会遇到由自身、自身逻辑和推理引起的错误。在修复了几个错误之后，这变成了一种相当令人恼火的经历。程序员会尽最大努力避免在软件中引入错误。然而，这不仅仅是关乎自尊或避免烦恼的问题。根据关键程度，某些软件系统必须以不容许失败的方式进行设计。

为了解决这个问题，存在各种工具，包括软件应用和理论概念。在本书中，我们将介绍其中一些，包括算法（计算）、英语（及其模糊性）和数学语言（与英语相比，其精确性）。

英语也很重要——我们将用它来描述本书中的概念。不过，这种语言可能有点模糊；因此，我们将回到第一性原理（数学），看看如何做到尽可能精确。

我们需要一个框架来表达数学概念。2 `Dafny` 是一种工具（编程语言），它将允许我们研究这些概念，并且我们将在整本书中使用它。然而，它并不是*唯一*的工具，我们在本书中介绍的概念将很容易应用于其他允许软件验证的语言。

有几种软件验证平台。形式化验证基于数学证明，软件平台分为手动证明器和自动证明器。在手动证明器中，最流行的一些包括编程语言 `Coq` [12]（基于类型论）、`Idris` [14] 等。自动定理证明器使用算法来自动推导给定的定理，`Dafny` 就属于这一类。

关于 `Dafny` 已有一些优秀的著作，但本书的目的是自成一体，除了基本的编程技能外，不假设读者具备很多背景知识。知道如何编程并非严格必要，尽管它可能有助于理解某些概念。本书还假设读者具备一些基本的数学经验，例如函数和初等代数。

为了充分利用本书，推荐的方法是跟随讲解并编写代码，而不是被动阅读。

感谢我的家人、同事和朋友们的支持，也感谢您购买本书！我尽力清晰地介绍概念，并添加了示例和练习，我相信这些对理解至关重要。希望您能从本书中学到新的技巧。

祝您阅读愉快！

xiv

## 语言与系统

在本章中，我们将介绍最基础的理论概念（从第一性原理开始），这些概念对于我们证明软件正确性的旅程是必要的。

我的许多程序员朋友一听到“数学”这个词就望而却步。不幸的是，这是绕不开的，在本章中，我们将探讨其原因。不过，我们会尽量描述得清晰易懂，并借助英语这一工具，所以请稍作停留，继续阅读！

**语言**为我们提供了一种向他人传递信息或消息的方式，甚至可以通过书写为未来的自己保存信息；人类往往容易遗忘。世界上存在许多不同的语言，但它们的本质都是一样的——传递信息。

现在，来谈谈它的结构：一种语言由一组有限的符号（A、B、C……）以及将这些符号组合成字符串（符号列表）的方式构成：例如 ABBA、CAB 等。此外，它还包含一套语法，告诉我们如何构成有效的字符串。例如，在英语中，“Hi, how are you?”是一个有效的语句，而“hi, how”则不是.1。

语言会影响一个人的思维方式，因为不同的语言包含不同的语法。例如，要读出数字 23，英语中我们说“twenty-three”。然而，在斯洛文尼亚语中，我们却说“three twenty”。这是因为这两种语言中构造数字的规则不同。因此，了解不同的语言不仅能丰富我们的词汇量，还能让我们掌握构造语句的不同可能规则。

1 有效性的定义在不同语境中有所不同。在此语境中，我们说一个语句是有效的，如果它有意义并能促进双方之间的交流。例如，如果有人对你说“hi, how”，那么进行有效对话的可能性非常小。

xv

语言与系统

但为什么要在意不同的规则呢？嗯，有些语言在某些方面擅长，而在其他方面则不那么擅长；没有所谓的“最佳”语言。

类似地，在编程中，某些问题用 C 语言（一种编程语言）解决可能比用 Haskell（另一种编程语言）更容易。

本书是用英语写成的；然而，这种语言（如同其他所有语言一样）有其局限性。要看到其中一个局限性，请注意在计算领域，我们通常讨论算法和数字，它们本质上就是逻辑表达式。现在，考虑一下这个陈述：“存在一个数，它大于二，并且存在一个数，它大于三。”这里存在一些模糊性。首先，第一个数和第二个数是同一个数，还是必须不同？其次，我们只讨论正数，还是负数也允许？

诸如此类。

如果我们有一个框架（语言）能够尽可能精确地表达我们的想法，同时保留其本质并去除所有其他冗余的干扰，例如“存在一个数 n，使得它是正数”中不必要的词语“使得”，那就好了。

非正式的表达是可以的（这就是我们使用英语的原因），但有时，形式化是必要的，特别是当我们想要将想法表示为计算机程序时，因为计算机会*完全*按照我们告诉它们的去做。

如果说语言允许我们传递信息，那么**形式系统**（使用某种语言）则允许我们传递抽象的思想。形式系统是数学的核心，通过它们，基础得以明确。

在我们能够构建软件正确性的证明之前，我们需要理解什么是证明，以及一段证明有效意味着什么。

形式系统的目的是根据逻辑证明的*形式*而非*内容*来进行推理。这种抽象层次使形式系统成为强大的工具。

xvi

![](img/index-14_1.png)

语言与系统

### 定义 1

一个**形式系统**是一种抽象推理的模型，它由以下部分组成：

• 一个*形式语言*，包含

  – 一组有限的*符号*，这些符号可以组合成称为*公式*的有限字符串

  – *语法*，这是一组规则，用于表示合式公式

• 一组*公理*——无需证明即被接受为有效的公式

• 一组*推理规则*，允许基于现有公式构造新的有效公式，这些新公式称为定理

在给定的形式系统中，语法决定了哪些公式在*句法上*是有效的，而推理规则决定了哪些公式在*语义上*是有效的。符号本身没有特殊含义，而推理规则定义了其含义。这两者之间的区别非常重要。例如，将英语作为一个（非常复杂的）形式系统，句子“Colorless green ideas sleep furiously”在句法上是有效的，因为不同类型的词被用在了恰当的位置，但它在语义上是无意义的。

一旦一个形式系统被定义，其他形式系统可以对其进行扩展。

例如，集合论基于一阶逻辑，而一阶逻辑本身又基于命题逻辑，命题逻辑就是一个形式系统。这些理论将在后面讨论。

xvii

语言与系统

在下面的例子中，我们将把“MU”问题视为一个形式系统，表示如下：

1. 形式语言

   1. 符号集为 {M, I, U}。

   2. 一个给定的字符串是合式的，如果它的第一个字母是 M 并且没有其他 M 字母。例如：M, MIUIU, MUUUIII。

2. MI 是初始字符串，即公理。

3. 推理规则定义如表 1 所示。

**表 1.** 示例推理规则

| 编号 | 规则 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| 1 | `xI → xIU` | 对以 I 结尾的字符串应用 U | MI 变为 MIU |
| 2 | `Mx → Mxx` | 将 M 之后的字符串加倍 | MIU 变为 MIUIU |
| 3 | `xIIIy → xUy` | 将字符串中的 III 替换为 U | MUIIIU 变为 MUUU |
| 4 | `xUUy → xy` | 从字符串中移除 UU | MUUU 变为 MU |

在推理规则中，符号 M、I 和 U 是系统的一部分，而 `x` 和 `y` 是代表任意符号列表（字符串）的变量。

# 第 9 章 实现一个形式系统

例如，规则 2 可以应用于 `MI`，其中 `x = I`，但规则 1（其中 `x = M`）也可以应用。因此，从 `MI` 出发，可以推导出 `MII`，也可以分别推导出 `MIU`。另一个例子是 `MII`，可以对其应用规则 2（`x = II`）和规则 1（`x = MI`）。

以下示例展示了如何从 `MI` 得到 `MIIU`：

1. `MI`（公理）
2. `MII`（规则 2，`x = I`）
3. `MIIII`（规则 2，`x = II`）
4. `MIIIIIIII`（规则 2，`x = IIII`）
5. `MUIIIII`（规则 3，`x = M`，`y = IIIII`）
6. `MUUII`（规则 3，`x = MU`，`y = II`）
7. `MII`（规则 4，`x = M`，`y = II`）
8. `MIIU`（规则 1，`x = MI`）

现在，考虑以下谜题：在这个系统中，从 `MI` 出发，我们能推导出 `MU` 吗？为了证明这是否可能，我们将使用一个不变量以及数学归纳法（这两个术语将在后面更详细地讨论）。得到 `MU` 的一种方法是使用规则 3，而要应用它，字符串中连续 `I` 的数量必须能被 3 整除。该不变量表示如下：在给定的字符串中，不存在长度能被 3 整除的连续 `I`。证明（按情况讨论）如下：

1. 初始公理中有一个 `I`。不变量成立（1 不能被 3 整除）。
2. 应用规则 2 会使 `I` 的数量加倍，因此可以是 `I`、`II`、`IIII`、`IIIIIII`（通常是 `2ⁿ` 个 `I`）。不变量成立（对于任何 `n`，`2ⁿ` 都不能被 3 整除）。
3. 应用规则 3 会使 `I` 的数量减少 3，但 `2ⁿ − 3` 不能被 3 整除。不变量成立。

我们已经证明，从起始公理 `MI` 出发，不可能得到 `MU`。但如果我们仔细观察，我们使用了另一个不同的形式系统来推理 `MU`（即被 3 整除性，这并非 `MU` 系统本身的一部分）。

这是因为这个谜题无法在其自身系统内解决。否则，如果我们想用某种算法在其自身系统内解决它，该算法会无限期地尝试 `MU` 的不同推理规则（不知道 `MU` 是不可能的）。

在任何形式系统中，都存在无限多个表达层次：对象层、元层、元元层，以此类推。元层包含系统之外对系统的表达，不受系统规则约束。对象层则更为受限，其包含的表达仅使用系统自身的规则。例如，对于 `MU` 系统，我们不得不跳出系统（元层）来解决系统内（对象层）的某个给定问题。

这种层次（对象层和元层）区分的原因可以解释如下。假设在某个给定系统中，值 `A` 可以被替换为 `B`，那么规则“`A` 可以被替换为 `B`”就处于元层（即，用英语表述，而非形式系统的语言）。这条元语句可以在系统自身中被形式化，但形式化存在无限多个元层次，因此并非所有元语句都能被形式化。

因此，有时在系统之外（在不同的元层）对形式系统进行推理会更好，因为系统的对象层可能具有局限性；正如那句名言所说：“跳出框框思考。” 拥有不同形式系统的经验，并能根据需要将它们结合起来，是很有用的。

借助英语语言，我们正慢慢进入数学的领域。数学就是关于使用不同的形式系统；就像按照特定规则玩游戏一样。

形式系统中最受欢迎的类别之一是逻辑，它试图用符号来捕捉人类的推理。在接下来的章节中，我们将研究不同的逻辑系统。

## 实现一个形式系统

到目前为止，我们主要使用一组形式系统来证明软件的正确性。在本最后一章中，我们将展示如何同时创建和使用一个形式系统，以便能够证明事实。为此，我们将提供命题逻辑的一个最小化实现，如[第 2 章](https://doi.org/10.1007/978-1-4842-7978-6_2)所述。

关于形式系统的更高级实现，请参见 [7]。

用 BNF（巴科斯-诺尔范式）表达的形式系统语法如下：

```
prop ::= P | Q | R | unop prop | prop brelop prop
unop ::= "!"
brelop ::= "&&" | "||" | "->"
```

遵循相同语法的 Dafny 代码：

```dafny
datatype Prop =
    P | Q | R
    | Not (Prop)
    | And (Prop, Prop)
    | Or (Prop, Prop)
    | Imp (Prop, Prop)
```

递归足以表示一个复杂的形式系统。然而，我们将要构建的系统是基础的；它完全不依赖递归。

我们现在有了一种表示某些逻辑公式的方法，例如，将 `𝑃 ∧ 𝑄` 表示为 `And(P, Q)`。在 Dafny 中，由于代数数据结构，我们可以免费获得良构公式的构造。在一些无类型编程语言中，例如 Python，我们可以使用哈希映射来模拟类型。

```python
# Python
def And(x, y):
    return {'x': x, 'y': y, 'type': 'and'}

def Imp(x, y):
    return {'x': x, 'y': y, 'type': 'imp'}
```

此外，在我们的实现中，我们还需要一种方法来区分良构公式和定理，因为并非所有良构公式都是定理。为此，我们提供了 `Proof` 数据类型和一种提取证明的方法：

```dafny
//datatype Prop = ...
datatype Proof<T> = Proof(T)
function method FromProof(x : Proof<Prop>) : Prop {
    match x {
        case Proof(a) => a
    }
}
```

注意，`Proof(And(P, Q))` (⊢ `𝑃 ∧ 𝑄`) 与 `And(P, Q)` (`𝑃 ∧ 𝑄`) 是不同的。以下是在 Python 中构造和解构（提取）证明的方法：

```python
# Python
def Proof(x):
    return {'v': x, 'type': 'proof'}
def FromProof(x):
    if not isinstance(x, dict) or not 'v' in x: return None
    return x['v']
```

请注意，在 Python 代码中，我们进行条件检查时必须格外小心，而在 Dafny 中，由于模式匹配的存在，这一过程要简单得多。

`Proof` 构造函数不能直接使用；证明只能通过我们接下来提供的规则来构造。

```dafny
function method RuleJoin(x : Proof<Prop>, y : Proof<Prop>) : Proof<Prop>
{
    Proof(And(FromProof(x), FromProof(y)))
}

function method RuleSepL(x : Proof<Prop>) : Proof<Prop>
{
    match FromProof(x) {
        case And(a, b) => Proof(a)
        case x => Proof(x)
    }
}
```

上述实现对应以下规则：

```
A B
-----
A ∧ B

A ∧ B
-----
A
```

这些规则源自 GEB [1]，为了完整性，我们在此列出所有规则：

- 合取规则（与引入）：如果 `𝑥` 和 `𝑦` 是定理，那么 `𝑥 ∧ 𝑦` 也是一个定理。
- 分离规则（与消除）：如果 `𝑥 ∧ 𝑦` 是一个定理，那么 `𝑥` 和 `𝑦` 都是定理。
- 假设规则（蕴含引入）：如果 `𝑥` 是一个定理，那么 `𝑦` 也是一个定理（`𝑥 → 𝑦`）。
- 逆否规则：`𝑥 → 𝑦` 和 `¬𝑦 → ¬𝑥` 可以互换。
- 德摩根规则：`¬𝑥 ∧ ¬𝑦` 和 `¬(𝑥 ∨ 𝑦)` 可以互换。
- 双否定规则（双重否定）：字符串 `¬¬` 可以从任何定理中删除，也可以插入到任何定理中。
- 分离规则（蕴含消除）：如果 `𝑥` 和 `𝑥 → 𝑦` 都是定理，那么 `𝑦` 也是一个定理。
- 置换规则：`𝑥 ∨ 𝑦` 和 `¬𝑥 → 𝑦` 可以互换。

最强大的规则是**假设规则**，其实现如下：

```dafny
function method RuleFantasy(x : Prop, y : (Proof<Prop> -> Proof<Prop>)) : Proof<Prop>
{
    Proof(Imp(x, FromProof(y(Proof(x)))))
}
```

# 第九章 实现一个形式化系统

`RuleFantasy` 接受一个未经证明的项 `x : Prop`，而其他规则接受已证明的项；假设不必为真，它仅表明“如果这个假设是一个定理，那么那个也是一个定理”。第二个参数是一个函数 `y : (Proof<Prop> -> Proof<Prop>)`，它接受一个 `Proof` 并返回一个 `Proof`，本质上是用作转换假设 `x` 的另一条规则。最终，它产生定理 `𝑥 → y(𝑥)`。

以下是先前规则在 Python 中的相同实现：

```python
# Python
def RuleJoin(x, y):
    if not isinstance(x, dict) or not isinstance(y, dict) or not 'type' in x or not 'type' in y or x['type'] != 'proof' or y['type'] != 'proof':
        return None
    return Proof(And(FromProof(x), FromProof(y)))

def RuleSepL(x):
    if not isinstance(x, dict) or not 'type' in x or x['type'] != 'proof':
        return None
    wff = FromProof(x)
    if wff['type'] == 'and':
        return Proof(wff['x'])
    return Proof(wff)

def RuleFantasy(x, y):
    if not isinstance(x, dict) or not 'type' in x or not callable(y):
        return None
    return Proof(Imp(x, FromProof(y(Proof(x)))))
```

对于大多数规则，我们可以编写 `intro`（`RuleJoin`）和 `elim`（`RuleSepL`）函数。以下是另一个执行公式互换的规则示例：

```dafny
function method RuleDeMorgan(x : Proof<Prop>) : Proof<Prop>
{
    match FromProof(x)
    {
        case And(Not(a), Not(b)) => Proof(Not(Or(a, b)))
        case Not(Or(a, b)) => Proof(And(Not(a), Not(b)))
        case x => Proof(x)
    }
}
```

由于我们在 Dafny 中将规则定义为 `function method`，我们可以通过打印结果来迭代地构建证明。例如，我们可以证明 `⊢ 𝑃 ∧ 𝑄 → 𝑃 ∧ 𝑃` 如下：

```dafny
method Main()
{
    var p_and_q := And(P, Q);
    var join := (x) => RuleJoin(RuleSepL(x), RuleSepL(x));
    var x := RuleFantasy(p_and_q, join);
    print(x);
    assert x == Proof(Imp(p_and_q, And(P, P)));
}

// 或者简写为
method Example()
    ensures RuleFantasy(And(P, Q), (x) => RuleJoin(RuleSepL(x), RuleSepL(x))) == Proof(Imp(And(P, Q), And(P, P)))
{}
```

请注意我们是如何将一个形式系统（命题逻辑）嵌入到另一个形式系统（Dafny/Python）中的，并且能够通过符号操作来推理它；在 Dafny 中，这对应于模式匹配和数据类型，而在 Python 中，则对应于条件语句和哈希映射。

**练习 1** 在 Dafny 或你喜欢的编程语言中实现其余规则。

**练习 2** 使用你在上一个练习中实现的规则，在系统中证明以下事实：`¬¬(¬𝑃 → 𝑄) → 𝑃 ∨ 𝑄`。

# 第 8 章 验证练习

在本章中，我们将提供一些练习，这些练习既可以用来测试你的技能，也可以进一步展示在更实际的方面可以用 Dafny 证明什么。对于每个练习，我们都会提供相应的解决方案。

## 8.1. 一个奇数的实现

**练习 1** 编写一个谓词 `OddPred`，它接受一个 `nat`，如果数字是奇数则返回 `true`，否则返回 `false`。通过创建一个引理 `TestOddPred`，用几个案例测试你的谓词。

限制：不要使用递归或循环。

**练习 2** 编写一个函数 `Odd`，它接受一个 `nat`，如果数字是奇数则返回 `true`，否则返回 `false`。使用递归来计算结果。通过创建一个引理 `TestOdd`，用几个案例测试你的函数。

**练习 3** 编写一个函数 `OddTail`，它接受一个 `nat`，如果数字是奇数则返回 `true`，否则返回 `false`。使用尾递归来计算结果。通过创建一个引理 `TestOddTail`，用几个案例测试你的函数。

**练习 4** 用你的代码测试以下引理。

```dafny
lemma {:induction n} OddLemma1(n : nat)
    requires n % 2 == 1
    ensures OddTail(n, true)
    ensures Odd(n)
{}

lemma {:induction n} OddLemma2(n : nat)
    ensures OddPred(n) == Odd(n)
{}
```

**练习 5** 编写一个谓词 `OddNat`，它接受一个 `Nat`（我们之前定义的数据类型），如果数字是奇数则返回 `true`，否则返回 `false`。使用递归来计算结果。通过创建一个引理 `TestOddNat`，用几个案例测试你的谓词。

**练习 6** 编写一个方法 `OddMethod`，它接受一个 `nat`，如果数字是奇数则返回 `true`，否则返回 `false`。使用 `while` 循环来计算结果。通过在 `Main` 方法中打印几个数字的值来测试你的函数。

## 8.2. 星期日

**练习 7** 通过形式化证明，证明每 7 天就有一个星期日。

**练习 8** 在 Dafny 中证明每 7 天就有一个星期日。使用以下定义将天数映射为数字，以帮助你使用归纳法进行证明。

```dafny
datatype Day = Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday
datatype Nat = S(Nat) | Z

function NatToDay(n : Nat) : Day
    decreases n
{
    match n
    {
        case Z => Monday
        case S(Z) => Tuesday
        case S(S(Z)) => Wednesday
        case S(S(S(Z))) => Thursday
        case S(S(S(S(Z)))) => Friday
        case S(S(S(S(S(Z))))) => Saturday
    }
}
```

# 第 8 章 验证练习

## 8.3. 数学性质

### 练习 9
找到一个函数 `f`，使其满足以下引理：
```
lemma Idempotence()
ensures forall x :: f(f(x)) == f(x)
{}
```

### 练习 10
找到一个函数 `f`，使其满足以下引理：
```
lemma Injection()
ensures forall x, y :: f(x) == f(y) ==> x == y
{}
```

### 练习 11
找到函数 `f` 和 `g`，使其满足以下引理：
```
lemma CommutativeComposition()
ensures forall x :: f(g(x)) == g(f(x))
{}
```

![](img/index-28_1.png)
![](img/index-28_2.png)
![](img/index-28_3.png)

## 8.4. 代数

### 练习 12
针对以下数据类型，提供一个接受 `Expr` 并返回自然数的递归函数，计算表达式，其中 `Add` 表示加法，`Sub` 表示减法：
```
datatype Expr = Add(Expr, Expr) | Sub(Expr, Expr) | N(nat)
```

**定义 1** 集合 𝑆 上的二元关系 𝑅 若满足以下性质，则称为偏序关系：
• ∀𝑎 ∈ 𝑆, 𝑎𝑅𝑎 – 自反性
• ∀𝑎, 𝑏, 𝑐 ∈ 𝑆, 𝑎𝑅𝑏 ∧ 𝑏𝑅𝑐 → 𝑎𝑅𝑐 – 传递性
• ∀𝑎, 𝑏 ∈ 𝑆, 𝑎𝑅𝑏 ∧ 𝑏𝑅𝑎 → 𝑎 = 𝑏 – 反对称性

### 练习 13
证明自然数集上的 ≤ 关系构成一个偏序结构。

![](img/index-29_1.png)
![](img/index-29_2.png)
![](img/index-29_3.png)

**定义 2** 集合 𝑆 上的二元关系 𝑅 若满足以下性质，则称为幺半群：
• ∀𝑎, 𝑏, 𝑐 ∈ 𝑆, (𝑎𝑅𝑏)𝑅𝑐 = 𝑎𝑅(𝑏𝑅𝑐) – 结合律
• ∃𝑒∀𝑎, 𝑎𝑅𝑒 = 𝑒𝑅𝑎 = 𝑎 – 单位元

### 练习 14
证明自然数集上的 + 运算构成一个幺半群结构。

## 8.5. 杂项算法

### 练习 15
完成 `CalculateProduct` 的定义，使其满足规约：
```
function ProductTo(a : array<nat>, n : nat) : nat
requires 0 <= n && n <= a.Length
reads a // 我们需要告诉 Dafny 我们在“读取”数组中的内容
{
  if n == 0 then 1 else a[n-1] * ProductTo(a, n-1)
}

method CalculateProduct(a : array<nat>) returns (product : nat)
ensures product == ProductTo(a, a.Length)
{
  var i := 0;
  product := 1;
  while i < a.Length
  invariant 0 <= i && i <= a.Length
  {
  }
}
```

![](img/index-30_1.png)
![](img/index-30_2.png)

### 练习 16
实现一个函数 `ProductToSeq`，其功能与 `ProductTo` 类似，但针对的是 `seq<nat>` 而非 `array<nat>`。此外，实现一个函数 `Product`，它接受一个 `seq<nat>` 并返回一个 `nat`，计算序列中所有数字的乘积。你能为数组而不是序列实现 `Product` 吗？为什么能或为什么不能？

### 练习 17
完成以下使用递归计算数字乘法的方法。
```
method Multiply(x : int, y : int) returns (r : int)
requires 0 <= x && 0 <= y
ensures r == x*y
decreases x
{
}
```

![](img/index-31_1.png)
![](img/index-31_2.png)
![](img/index-31_3.png)

### 练习 18
在以下代码中，创建了一个用于表示列表的数据类型；例如，`Cons(1, Cons(2, Nil))` 表示列表 (1, 2)。完成函数 `ListMap` 的实现。它应接受一个函数和一个列表，并将该函数应用于列表中的每个元素。
```
datatype List<T> = Cons(T, List<T>) | Nil

function method ListMap<T,X>(f : (T -> X), l : List<T>) : List<X>
ensures ListMap(x => x + 1, Cons(1, Cons(2, Nil))) ==
        Cons(2, Cons(3, Nil))
{
  match l {
  }
}
```

**定义 3** 阶乘定义为
```
x! = x * (x-1)! 否则
```

### 练习 19
找到表达阶乘给定不变量的霍尔三元组，然后完成实现。
```
function Fact(n : nat) : nat
decreases n
{
  if n == 0 then 1 else n * Fact(n - 1)
}

method FactMethod(n : nat) returns (f : nat)
ensures f == Fact(n)
{
  var i := 0;
  f := 1;
  while i < n
  // 我们需要告诉 Dafny，在每次迭代中，
  // i <= n 为真，这样我们才能得出 i == n 的结论。
  invariant i <= n
  invariant f == Fact(i)
  decreases n - i
  {
    i := i + 1;
    // ?
  }
  assert i == n;
  // 根据不变量，Dafny 现在可以推导出
  // f == Fact(i)。但由于 i == n，所以 f == Fact(n)。
}
```

![](img/index-33_1.png)

### 练习 20
给定以下代表用于自动配送披萨的机器人的代码，请执行以下操作：
• 打印机器人需要执行的命令（即 `GetCommands` 的返回值），以便从 (0, 0) 出发将披萨送达 (3, 3)。
• 证明当机器人从 (0, 0) 出发时，对于任意坐标，它总能成功投递披萨。
```
datatype Command = Up | Down | Left | Right | Deliver
datatype Point<T> = Point(x : T, y : T)

function method GetCommands(a : Point<nat>, b : Point<nat>) :
  seq<Command>
decreases a.x, a.y, b.x, b.y
{
  if a.x > b.x then [Left] + GetCommands(Point(a.x - 1, a.y),
                                           Point(b.x, b.y))
  else if a.y < b.y then [Down] + GetCommands(Point(a.x, a.y),
                                               Point(b.x, b.y - 1))
  else if a.y > b.y then [Up] + GetCommands(Point(a.x, a.y - 1),
                                             Point(b.x, b.y))
  else if a.x < b.x then [Right] + GetCommands(Point(a.x + 1, a.y),
                                                Point(b.x, b.y))
  else [Deliver]
}
```

# 第 8 章 验证练习

## 练习 21
完成计算第 𝑛 个斐波那契数的方法：

```dafny
1 function Fibonacci(n : nat) : nat
2   decreases n
3 {
4   if n <= 1 then n else Fibonacci(n-2) + Fibonacci(n-1)
5 }
```

```dafny
7 method Fib(n: nat) returns (f1 : nat)
8   ensures f1 == Fibonacci(n)
9 {
10   var i := 0;
11   f1 := 0;
12   var f2 := 1;
13   var tmp : nat;
14   while i < n
15     decreases n - i
16     invariant 0 <= i <= n
17     invariant i == 0 ==> f2 == 1
18     invariant i > 0 ==> f2 == Fibonacci(i - 1)
19     invariant f1 == Fibonacci(i)
20   {
21   }
22 }
```

![](img/index-35_1.png)

## 练习 22
以下代码使用了第 [3.5](https://doi.org/10.1007/978-1-4842-7978-6_3#Sec5) 节中的树数据类型。它还提供了一个函数，用于计算给定树的所有可能路径。研究该实现，然后构造几棵树并打印它们的路径。

```dafny
1 datatype Tree<T> = Leaf | Node(T, Tree, Tree)
2
3 func tion method GetTreePaths(tree : Tree<nat>, acc : seq<nat>) : set<seq<nat>>
4   decreases tree, acc
5 {
6   match tree {
7     case Leaf => if |acc| > 0 then {acc} else {}
8     case Node(x, Leaf, r) => GetTreePaths(r, acc + [x])
9     case Node(x, l, Leaf) => GetTreePaths(l, acc + [x])
10     case Node(x, l, r) => GetTreePaths(l, acc + [x]) +
11                           GetTreePaths(r, acc + [x])
12   }
13 }
```

```dafny
14 method Main()
15 {
16 }
```

![](img/index-36_1.png)
![](img/index-36_2.png)
![](img/index-36_3.png)

## 8.6. 质数

### 练习 23
通过为函数引入一个边界参数来修复以下代码：

```dafny
1 predicate IsPrime(n : nat)
2 {
3   2 <= n && forall m :: 2 <= m < n ==> n % m != 0
4 }
```

```dafny
6 function GetPrimeAfter(n : nat) : nat
7 {
8   if IsPrime(n + 1) then n + 1
9   else GetPrimeAfter(n + 1)
10 }
```

### 练习 24
在练习 20 中，你选择在达到边界时返回某个默认值。请使用以下数据类型，并在达到边界时返回 `Nothing`，否则返回 `Just` 包裹的值。

```dafny
1 datatype Maybe<T> = Just(T) | Nothing
```

### 练习 25
实现一个新的谓词 `IsPrime2`，它与谓词 `IsPrime` 类似，并使用辅助函数 `Factors`。确保它通过 `TestPrimes` 引理。

![](img/index-37_1.png)

```dafny
1 function FactorsTail(n : nat, m : nat) : seq<nat>
2   decreases m
3 {
4   if m == 0 then []
5   else if n % m == 0 then [m] + FactorsTail(n, m - 1)
6   else FactorsTail(n, m - 1)
7 }
```

```dafny
9 function Factors(n : nat) : seq<nat>
10 {
11   FactorsTail(n, n)
12 }
```

```dafny
14 lemma TestPrimes()
15   ensures IsPrime2(0) <==> IsPrime(0)
16   ensures IsPrime2(1) <==> IsPrime(1)
17   ensures IsPrime2(2) <==> IsPrime(2)
18   ensures IsPrime2(3) <==> IsPrime(3)
19   ensures IsPrime2(4) <==> IsPrime(4)
20 {}
```

## 8.7. 形式化证明

### 练习 26
完成以下证明，该证明指出存在唯一的元素 1：

```dafny
1 predicate P(x : nat) {
2   x == 1
3 }
```

![](img/index-38_1.png)

```dafny
5 method EgUniqueness()
6   ensures exists x :: P(x) && forall x, y :: P(x) && P(y) ==> x == y
7 {
8 }
```

### 练习 27
完成以下证明：

```dafny
1 method EgCases()
2   ensures 1 + 1 == 2 || 2 + 2 == 5
3 {
4   // 假设 2 + 2 == 5
5   if ... {
6     // 在这种情况下，1 + 1 != 2
7     assert ...;
8     // 这显然是错误的
9     assert false;
10   }
11   // 假设 1 + 1 == 2
12   if ... {
13     // 这显然是真的
14     assert true;
15   }
16   // 由于至少有一个情况为真：
17   assert 1 + 1 == 2 || 2 + 2 == 5;
18 }
```

![](img/index-39_1.png)
![](img/index-39_2.png)

### 练习 28
修复以下有缺陷的证明：

```dafny
1 method EgImpl(p : bool, q : bool)
2   ensures (p && (p ==> q)) ==> q
3 {
4   if p {
5     if q ==> p {
6       assert q;
7     }
8   }
9 }
```

### 练习 29
编写一个证明，陈述假言推理规则（练习 25），但是在元层面而非对象层面（使用 `requires` 和 `ensures`）。

## 8.8. 解答

### 练习 1

```dafny
1 predicate OddPred(n : nat)
2 {
3   n % 2 == 1
4 }
```

```dafny
5 lemma TestOddPred()
6   ensures !OddPred(0)
7   ensures OddPred(1)
8   ensures !OddPred(2)
9   ensures OddPred(3)
10 {}
```

### 练习 2

```dafny
1 function Odd(n : nat) : bool
2   decreases n
3 {
4   if n == 1 then true
5   else if n == 0 then false
6   else !Odd(n - 1)
7 }
```

```dafny
8 lemma TestOdd()
9   ensures !Odd(0)
10   ensures Odd(1)
11   ensures !Odd(2)
12   ensures Odd(3)
13 {}
```

### 练习 3

# 第 8 章 验证练习

## 练习 5

```
1 function OddTail(n: nat, o: bool): bool
2 decreases n
3 {
4   if n == 1 then o
5   else if n == 0 then !o
6   else OddTail(n - 1, !o)
7 }
```

```
9 lemma TestOddTail()
10 ensures !OddTail(0, true)
11 ensures OddTail(1, true)
12 ensures !OddTail(2, true)
13 ensures OddTail(3, true)
14 ensures !OddTail(4, true)
15 {}
```

## 练习 6

```
1 datatype Nat = Z | S(Nat)
```

```
3 predicate OddNat(n: Nat)
4 decreases n
5 {
6   match n {
7     case Z => false
8     case S(Z) => true
9     case S(x) => !OddNat(x)
10   }
11 }
```

```
13 lemma TestOddNat()
14 ensures !OddNat(Z)
15 ensures OddNat(S(Z))
16 ensures !OddNat(S(S(Z)))
17 ensures OddNat(S(S(S(Z))))
18 ensures !OddNat(S(S(S(S(Z)))))
19 {}
```

## 练习 7

```
1 method OddMethod(n: nat) returns (odd: bool)
2 {
3   var x := n;
4   while x > 2
5   decreases x - 2
6   {
7     x := x - 2;
8   }
9   odd := x != 1;
10 }
```

```
12 method Main()
13 {
14   var x := OddMethod(0);
15   print(x);
16   x := OddMethod(1);
17   print(x);
18   x := OddMethod(2);
19   print(x);
20   x := OddMethod(3);
21   print(x);
22 }
```

我们将证明在区间 `(N, N + 6)` 内恰好有一个星期日。为此，我们可以使用按情况证明，其中每种情况对应一周中的一天。因此，第 `N` 天是以下之一：

- 星期日：因此，`N` 是星期日。
- 星期六：因此，`N + 1` 是星期日。
- 星期五：因此，`N + 2` 是星期日。
- 星期四：因此，`N + 3` 是星期日。
- 星期三：因此，`N + 4` 是星期日。
- 星期二：因此，`N + 5` 是星期日。
- 星期一：因此，`N + 6` 是星期日。

在任何情况下，对于任意 `N`，在区间 `(N, N + 6)` 内恰好有一个星期日。

也就是说，每 `N + 6 - N + 1 = 7` 天恰好有一个星期日。

## 练习 8

```
1 lemma {:induction n} proof(n: Nat)
2 ensures NatToDay(n) == Sunday ==> NatToDay(n) == Sunday
3 ensures NatToDay(n) == Saturday ==> NatToDay(S(n)) == Sunday
4 ensures NatToDay(n) == Friday ==> NatToDay(S(S(n))) == Sunday
5 ensures NatToDay(n) == Thursday ==> NatToDay(S(S(S(n)))) == Sunday
6 ensures NatToDay(n) == Wednesday ==> NatToDay(S(S(S(S(n))))) == Sunday
7 ensures NatToDay(n) == Tuesday ==> NatToDay(S(S(S(S(S(n)))))) == Sunday
8 ensures NatToDay(n) == Monday ==> NatToDay(S(S(S(S(S(S(n))))))) == Sunday
9 {}
```

## 练习 9

```
1 function f(x: nat): nat
2 {
3   x
4 }
```

函数 `f(x) = x * 0`，`f(x) = x * 1`，`f(x) = x + 0` 也同样适用。基本上，任何使用相同参数多次调用时没有额外副作用的函数都符合条件。

## 练习 10

同样地，

```
1 function f(x: nat): nat
2 {
3   x
4 }
```

另外，还有一些其他函数，如 `f(x) = x + 2`，`f(x) = x * 5`。但下面这个不是：`f(x) = 0`。你能想到为什么吗？

## 练习 11

与之前类似，我们可以使用 `f(x) = x` 和 `g(x) = x`。

## 练习 12

```
1 function ComputeExpr(e: Expr): nat
2 {
3   match e {
4     case N(x) => x
5     case Add(x, y) => ComputeExpr(x) + ComputeExpr(y)
6     case Sub(x, y) => ComputeExpr(x) - ComputeExpr(y)
7   }
8 }
```

## 练习 13

```
1 predicate Order(a: nat, b: nat)
2 {
3   a <= b
4 }
```

```
5 lemma Reflexive()
6 ensures forall a :: Order(a, a)
7 {}
```

```
8 lemma Transitive()
9 ensures forall a, b, c :: Order(a, b) && Order(b, c) ==> Order(a, c)
10 {}
```

```
11 lemma Total()
12 ensures forall a, b :: Order(a, b) && Order(b, a) ==> a == b
13 {}
```

## 练习 14

```
1 function Plus(a: nat, b: nat): nat
2 {
3   a + b
4 }
```

```
5 lemma Associativity()
6 ensures forall a, b, c :: Plus(Plus(a, b), c) == Plus(a, Plus(b, c))
7 {}
```

```
8 lemma Identity(a: nat)
9 ensures exists e :: Plus(a, e) == Plus(e, a) && Plus(e, a) == a
10 {
11   match a {
12     case 0 =>
13       assert Plus(0, 0) == 0;
14     case n =>
15       assert Plus(n, 0) == n;
16   }
17 }
```

```
18 lemma Monoid()
19 {
20   Associativity();
21   Identity(0);
22 }
```

## 练习 15

```
1 decreases a.Length - i
2 invariant product == ProductTo(a, i)
3 {
4   product := product * a[i];
5   i := i + 1;
6 }
```

## 练习 16

```
1 function ProductToSeq(a: seq<nat>, n: nat): nat
2 requires 0 <= n && n <= |a|
3 decreases a, n
4 {
5   if n == 0 then 1 else a[n-1] * ProductToSeq(a, n-1)
6 }
```

```
8 function Product(a: seq<nat>): nat
9 decreases a
10 {
11   if |a| == 0 then 1 else a[0] * Product(a[1..])
12 }
```

我们无法使用数组实现相同功能的原因在于，数组没有内置支持来计算子数组。

# 第 8 章 验证练习

## 练习 17

```
1 {
2   if x == 0 {
3     r := 0;
4   } else {
5     var m := multiply(x-1, y);
6     r := m + x;
7   }
8 }
```

## 练习 18

```
1 function method ListMap<T,X>(f : (T -> X), l : List<T>) : List<X>
2   ensures ListMap(x => x + 1, Cons(1, Cons(2, Nil))) ==
3          Cons(2, Cons(3, Nil))
4 {
5   match l {
6     case Nil => Nil
7     case Cons(n, l') => Cons(f(n), ListMap(f, l'))
8   }
9 }
```

## 练习 19

我们正在寻找如下的霍尔三元组：

`{𝑓 = 𝑖!}𝑖 ∶= 𝑖 + 1; ?; {𝑓 = (𝑖 + 1)!}`

要从 `𝑓 = 𝑖!` 得到 `𝑓 = (𝑖 + 1)!`，唯一的方法是将 `𝑓` 乘以 `𝑖 + 1`；根据阶乘的定义，这将使得 `𝑓 · (𝑖 + 1) = 𝑖! · (𝑖 + 1) = (𝑖 + 1)!`。但由于在命令 `?` 之前，`𝑖` 已经自增了，我们只需要将 `𝑓` 乘以 `𝑖` 即可。

`{𝑓 = 𝑖!}𝑖 ∶= 𝑖 + 1; 𝑓 ∶= 𝑓 · 𝑖; {𝑓 = (𝑖 + 1)!}`

该命令是 `f := f * i`。

## 练习 20

```
1 method Main()
2 {
3   var delivery_path := GetCommands(Point(0, 0), Point(3, 3));
4   print(delivery_path);
5 }
6 lemma {:induction x, y} Proof(x : nat, y : nat)
7   ensures Deliver in GetCommands(Point(0, 0), Point(x, y))
8 {}
```

## 练习 21

```
1 tmp := f1 + f2;
2 f2 := f1;
3 f1 := tmp;
4 i := i + 1;
```

## 练习 22

```
1 method Main()
2 {
3   var t1 := GetTreePaths(Node(1, Leaf, Leaf), []);
4   print(t1);
5   var t2 := GetTreePaths(Node(1, Node(2, Leaf, Leaf), Node(2, Leaf, Leaf)), []);
6   print(t2);
7   var t3 := GetTreePaths(Node(1, Node(2, Node(3, Node(4, Leaf, Leaf), Leaf), Leaf), Node(3, Leaf, Node(5, Leaf, Leaf))), []);
8   print(t3);
9 }
```

## 练习 23

```
1 function GetPrimeAfter(n : nat, bound : nat) : nat
2   decreases bound - n
3 {
4   if n >= bound then 2
5   else if IsPrime(n + 1) then n + 1
6   else GetPrimeAfter(n + 1, bound)
7 }
```

## 练习 24

```
1 function GetPrimeAfter(n : nat, bound : nat) : Maybe<nat>
2   decreases bound - n
3 {
4   if n >= bound then Nothing
5   else if IsPrime(n + 1) then Just(n + 1)
6   else GetPrimeAfter(n + 1, bound)
7 }
```

## 练习 25

```
1 predicate IsPrime2(n : nat)
2 {
3   |Factors(n)| == 2
4 }
```

## 练习 26

```
1 method EgUniqueness ()
2   ensures exists x :: P(x) && forall x, y :: P(x) && P(y) ==> x == y
3 {
4   assert P(1);
5 }
```

## 练习 27

```
1 method EgCases()
2   ensures 1 + 1 == 2 || 2 + 2 == 5
3 {
4   // 假设 2 + 2 == 5
5   if 2 + 2 == 5 {
6     // 在这种情况下，1 + 1 != 2
7     assert 1 + 1 != 2;
8     // 这显然是错误的
9     assert false;
10   }
11   // 假设 1 + 1 == 2
12   if 1 + 1 == 2 {
13     // 这显然是真的
14     assert true;
15   }
16   // 因为至少有一种情况成立：
17   assert 1 + 1 == 2 || 2 + 2 == 5;
18 }
```

## 练习 28

```
1 method EgImpl(p : bool, q : bool)
2   ensures (p && (p ==> q)) ==> q
3 {
4   if p {
5     if p ==> q {
6       assert q;
7     }
8   }
9 }
```

## 练习 29

```
1 method EgImpl2(p : bool, q : bool)
2   requires p
3   requires p ==> q
4   ensures q
5 {
6   assert p;
7   assert p ==> q;
8   assert q;
9 }
```

# 第 7 章 数学归纳法

数学归纳法在我们之前讨论皮亚诺公理时曾简要提及。在本章中，我们将给出它的精确定义。

**定义 1** **数学归纳法**是一种证明方法，用于证明谓词 `𝑃 (𝑛)` 对所有自然数 `𝑛` 成立。

它包含两个部分的证明：基础情况和归纳步骤。

• 对于**基础**情况，我们需要证明我们想要证明的 `𝑃 (𝑛)` 对于某个起始值 `𝑘` 成立，该值通常为零 – `𝑃 (0)`。

• 对于**归纳**步骤，我们需要证明 `𝑃 (𝑛) → 𝑃 (𝑛 + 1)`，也就是说，如果我们假设 `𝑃 (𝑛)` 成立，那么 `𝑃 (𝑛 + 1)` 必然随之成立。

在证明这两个部分之后，我们可以得出结论：`𝑃 (𝑛)` 对所有自然数成立。基本上，我们需要证明的公式是 `𝑃 (0) ∧ (𝑃 (𝑛) → 𝑃(𝑛 + 1))`。

数学归纳法通常被定义为形式系统中的一个公理。为了理解它为什么有效，最好以排列成一排的多米诺骨牌为例进行可视化。如果我们推倒第一张骨牌，它会推倒第二张，第二张会推倒第三张，如此无限继续下去。

也就是说，如果我们摆放骨牌，使得如果一张倒下，它会推倒下一张（即 `𝑃 (𝑛)` 蕴含 `𝑃 (𝑛 + 1)`），并且我们推倒第一张 `𝑃 (0)`，那么所有骨牌都会倒下（即 `𝑃 (𝑛)` 普遍成立）。

为了展示数学归纳法的一个使用示例，我们考虑以下定义。

**定义 2** 考虑以下用于数字加法的递归定义：

• 零是加法的左单位元，即 `𝑛 = 0 + 𝑛`。

• `𝑆(𝑚) + 𝑛 = 𝑆(𝑚 + 𝑛)`，其中 `𝑆` 是后继函数，即 `𝑆(0) = 1, 𝑆(1) = 2`, 等等。

接下来，为了在皮亚诺公理系统中证明 `∀𝑛, 𝑛 + 0 = 𝑛`，我们可以通过归纳法（在该系统中是一个公理）进行。

对于基础情况，我们有 `0 + 0 = 0`，这是成立的（根据数字加法的定义，对于 `𝑛 = 0`）。对于归纳步骤，我们首先假设 `𝑛 + 0 = 𝑛`。

# 第七章 数学归纳法

0 = 𝑛 成立（否则该表达式为空真），并证明 `S(n) + 0 = S(n)`。

根据加法的定义，我们有 `S(n)+ 0 = S(n+ 0)`。如果我们使用归纳假设，我们得到 `S(n) + 0 = S(n)`，这正是我们需要证明的。

为了在 Dafny 中证明同样的结论，我们可以使用以下代码：

```dafny
predicate P1(n : nat)
{
  n + 0 == n
}

method Example1()
ensures forall n :: P1(n)
{}
```

然而，我们在此处并不需要显式地使用归纳法。这是因为 Dafny 足够智能，可以自动证明这一点。

## 7.1. Dafny 中的归纳法

本节将展示一个示例，说明在何种情况下需要在证明中显式指定我们正在使用归纳法。

归纳法和递归法彼此密切相关。我们将在下一个示例中展示这一点，其中我们将提供两个递归函数，`Sum(n)` 和 `Sum2(n)`。

第一个函数计算 `Sum(n) = Σ_{i=0}^{n} i`，第二个函数计算 `Sum2(n) = n * (n+1)/2`。

```dafny
function Sum(n : nat) : nat
decreases n
{
  if n == 0 then 0 else n + Sum(n-1)
}

function Sum2(n : nat) : nat
{
  n * (n+1)/2
}
```

我们可以尝试证明，对于某个 n 值，这两个计算是等价的（它们产生相同的结果），如下所示：

```dafny
method Main()
{
  assert forall n :: 0 <= n ==> Sum(n) == Sum2(n);
}
```

在这种情况下，Dafny 会返回一个错误，因此我们无法使用这种方法来证明该断言，需要采用不同的方式进行证明。

解决此错误的一种方法是使用引理和特殊语法 `{:induction n}`，如下所示：

```dafny
lemma {:induction n} SumLemma(n : nat)
ensures Sum(n) == Sum2(n)
{}
```

我们只需要告诉 Dafny 我们希望对 n 使用归纳法，Dafny 就能自动为我们证明该断言，省去了手动操作。函数体为空，因为 Dafny 成功地自动证明了该断言。

递归本身代表计算，而归纳法允许我们证明关于该计算的某些性质。正如我们在[第 3.4 节](https://doi.org/10.1007/978-1-4842-7978-6_3#Sec4)中所见，与递归方法相比，循环也可以用非递归方法（命令式风格）来表示。对于非递归方法，`while` 对应于递归（计算），而 `invariant` 对应于归纳法。

## 7.2. 在 Dafny 中手动证明归纳法

虽然不变量很强大，但使用它们可能有点棘手。例如，在使用它们时，我们应该添加哪个不变量属性来满足 Dafny 的要求？这并不总是显而易见的。如果知道如何进行手动证明，这可能会让我们更深入地了解 Dafny 的期望。

Dafny 是一个自动定理证明器，一些数学证明可以自动完成。但它们也可以手动证明，如下所示。

为了举例说明，我们将从自然数的定义开始；我们使用 `Nat` 而不是 `nat` 的原因是，它将允许更简单的模式匹配。回顾它们的定义，该定义在第 [3.5 节](https://doi.org/10.1007/978-1-4842-7978-6_3#Sec5)中与对应于本章定义 2 的加法函数一起简要提及：

```dafny
datatype Nat = Z | S(Nat)

function Plus(x : Nat, y : Nat) : Nat
decreases x;
{
  match x {
    case Z => y
    case S(z) => S(Plus(z, y))
  }
}
```

现在，类似于前面的例子，我们可以证明 𝑛 + 0 = 𝑛：

```dafny
lemma {:induction n} Example(n : Nat)
decreases n;
ensures Plus(n, Z) == n
{}
```

然而，我们也可以对证明进行额外的显式说明，而不是让 Dafny 自动解决，而是向它展示证明过程。

```dafny
lemma {:induction false} ExampleManual(n : Nat)
decreases n;
ensures Plus(n, Z) == n
{
  match n {
    case Z => {
      // Dafny 知道 Plus(Z, Z) == Z
      // 根据 Plus 的定义
      assert Plus(Z, Z) == Z;
    }
    case S(k) => {
      assert Plus(n, Z) == S(Plus(k, Z));
      // 提示 Dafny Plus(k, Z) == k
      ExampleManual(k);
      assert S(Plus(k, Z)) == S(k);
      assert S(k) == n;
    }
  }
}
```

我们使用了模式匹配进行分情况证明；回想一下，引理类似于方法，因此模式匹配（if-then-else）对应于分情况证明。对于归纳法的每种情况，我们添加了以等式左侧表达式开头的断言，并且在每个后续步骤中，等式右侧的最终结果会逐步得出。此外，通过使用 `{:induction false}` 我们禁用了归纳法，否则 Dafny 会自动证明它。

在此证明系统中完成的证明与三栏证明非常相似，如[第 5.2 节](https://doi.org/10.1007/978-1-4842-7978-6_5#Sec2)所示。

像这样的手动证明基于所谓的结构化计算 [11]；更具体地说，Dafny 使用以下推理规则：

```
A = B, B = C
-----------
   A = C
```

也就是说，如果在某些环境（语句列表）中，有 𝐴 = 𝐵 且 𝐵 = 𝐶，那么从这些环境共同可以得出结论 𝐴 = 𝐶。为了证明一个性质，即 𝐴 = 𝐵 = ... = 𝑍，我们重复应用该规则。如果任何公式与前一个或后一个不匹配，Dafny 将返回错误。

例如，为了让 Dafny 能够完成证明，我们需要通过调用 `ExampleManual(k)` 来丰富其中一个环境。

![](img/index-59_1.png)

# 第六章 规约

规约作为一种特殊的计算形式，允许我们通过验证某些现有计算是否产生期望结果来确保精确性。

在本章中，我们将介绍规约背后的细节。

## 6.1. Hoare 逻辑

**定义 1** **Hoare 逻辑** 是一个形式系统，用于推理计算机程序的正确性。Hoare 逻辑的关键特征是 **Hoare 三元组** `{P}C{Q}`，其中：

• `C` 是编程语言中的一条命令

• `P` 是前置条件（在 `C` 执行之前为真的谓词）

• `Q` 是后置条件（在 `C` 执行之后为真的谓词）

© Boro Sitnikovski 2022

B. Sitnikovski, *使用 Dafny 语言进行软件验证入门*，

[`doi.org/10.1007/978-1-4842-7978-6_6`](https://doi.org/10.1007/978-1-4842-7978-6_6#DOI)

以下是此类三元组的一些示例：

• `{𝑥 + 1 = 43}𝑦 ∶= 𝑥 + 1{𝑦 = 43}`，也就是说，如果在执行 `𝑦 ∶= 𝑥 + 1` 之前 `𝑥 + 1 = 43` 为真，那么在执行此命令后，`𝑦 = 43` 将为真。

• `{𝑥 + 1 ≤ 𝑁}𝑥 ∶= 𝑥 + 1{𝑥 ≤ 𝑁}`，也就是说，如果在将 `𝑥` 增加 1 之前 `𝑥 + 1 ≤ 𝑁` 为真，那么增加后 `𝑥 ≤ 𝑁` 将为真。

在给出一些示例之前，我们先展示该系统的推理规则。

**表 6-1.** Hoare 逻辑的推理规则

| 规则 | 公式 |
| :--- | :--- |
| 空 | `P` **skip** `P` |
| 赋值 | `P[E/x]` `x := E` `P` |
| 组合 | `P S Q`, `Q T R` <br> `P S; T R` |
| 条件 | `B ∧ P S Q` <br> `¬B ∧ P T Q` <br> `P if B then S else T endif Q` |
| 推论 | `P → P'`, `P' S Q'`, `Q' → Q` <br> `P S Q` |
| “While”¹ | `P ∧ B S P` |

# 第六章 规约

*P* **while** *B* **do** *S* **done** ¬*B* ∧ *P*

例如，给定以下内容（来自赋值规则）：

¹ 此规则表示一个不变量。

{𝑥 + 1 = 43}𝑦 ∶= 𝑥 + 1{𝑦 = 43}

{𝑦 = 43}𝑧 ∶= 𝑦{𝑧 = 43}

那么，根据组合规则，我们可以得出结论：

{𝑥 + 1 = 43}𝑦 ∶= 𝑥 + 1; 𝑧 ∶= 𝑦{𝑧 = 43}

再举一个例子，为了证明

{𝑥 ≤ 10} **while** 𝑥 < 10 **do** 𝑥 ∶= 𝑥 + 1 **done** {¬(𝑥 < 10) ∧ 𝑥 ≤ 10}

我们可以使用“While”规则，首先证明假设部分：

{𝑥 < 10}𝑥 ∶= 𝑥 + 1{𝑥 ≤ 10}

这遵循赋值规则。最后，后置条件

{¬(𝑥 < 10) ∧ 𝑥 ≤ 10} 可以简化为 {𝑥 = 10}。

对于一个更详细的例子，考虑语句 𝑐 ∶= 𝑎; 𝑎 ∶= 𝑏; 𝑏 ∶= 𝑐。

我们可以在所有三种情况下调用赋值规则：

1. 将 𝑥 替换为 𝑐，𝐸 替换为 𝑎，𝑃 替换为 𝑐 = 𝑑 ∧ 𝑏 = 𝑒

得到 {𝑎 = 𝑑 ∧ 𝑏 = 𝑒}𝑐 ∶= 𝑎; {𝑎 = 𝑑 ∧ 𝑏 = 𝑒}。

2. 将 𝑥 替换为 𝑎，𝐸 替换为 𝑏，𝑃 替换为 𝑐 = 𝑑 ∧ 𝑎 = 𝑒

得到 {𝑐 = 𝑑 ∧ 𝑏 = 𝑒}𝑎 ∶= 𝑏; {𝑐 = 𝑑 ∧ 𝑎 = 𝑒}。

3. 将 𝑥 替换为 𝑏，𝐸 替换为 𝑐，𝑃 替换为 𝑏 = 𝑑 ∧ 𝑎 = 𝑒

得到 {𝑐 = 𝑑 ∧ 𝑎 = 𝑒}𝑏 ∶= 𝑐; {𝑏 = 𝑑 ∧ 𝑎 = 𝑒}。

4. 最后，使用组合规则得到 {𝑎 = 𝑑 ∧ 𝑏 = 𝑒}𝑐 ∶= 𝑎; 𝑎 ∶= 𝑏; 𝑏 ∶= 𝑐; {𝑏 = 𝑑 ∧ 𝑎 = 𝑒}。

现在，如果我们忽略最后一个 Hoare 三元组的“程序”部分，只关注规约部分，我们得到 𝑎 = 𝑑 ∧ 𝑏 = 𝑒 → 𝑏 = 𝑑 ∧ 𝑎 = 𝑒。

也就是说，该命令交换了 𝑎 和 𝑏 的值。

![](img/index-62_1.png)

![](img/index-62_2.png)

简而言之，霍尔逻辑允许我们将一段代码“翻译”成数学逻辑的语言；也就是说，霍尔逻辑将一系列程序语句映射为一阶逻辑的表达式。正如我们所看到的，这使我们能够忽略*程序*部分，只专注于*规约*，因为在大多数情况下，仅通过查看规约就能立即明白程序在计算什么。这与我们在[第 3 章](https://doi.org/10.1007/978-1-4842-7978-6_3)中讨论的 PowerMethod 方法与 Power 函数的明确性非常相似。

一个很好的学习练习是自行实现霍尔逻辑或任何其他形式系统.2。在 [7] 中可以找到一个这样的教程，其中使用 Haskell 编程语言实现了霍尔逻辑。

**练习 1** 在纸上，使用霍尔逻辑，证明空语句不会改变 𝑎 的值，即命令执行前后 𝑎 = 𝑑。

**练习 2** 在纸上，使用霍尔逻辑，证明语句 𝑥 ∶= 0 产生的后置条件是 𝑥 在 0 到 15 之间，即 0 ≤ 𝑥 ≤ 15。

提示：将 𝑃 设为 0 ≤ 𝑥 ≤ 15，并确保前置条件为真。

2 我们将在[第 9 章](https://doi.org/10.1007/978-1-4842-7978-6_9)中展示一个玩具形式系统的示例实现。

![](img/index-63_1.png)

## 6.2. Z3 与 Dafny

从理论上理解这些证明的工作原理，有助于我们深入了解 Dafny 在幕后证明事物时所做的事情。但想象一下，如果我们必须像上一节那样手动完成所有证明——即使是最基本的计算机程序属性，也需要花费很长时间。

为此，计算机可以为我们提供帮助，更具体地说是 Z3——一个自动定理证明器，它使用一些智能技术来自动证明公式。

***图 6-1.** 约束编程*

Z3 使用了一种称为**约束编程**,3 的编程范式中的概念，其高级通用算法在图 6-1 中简要描述。它由微软开发，并于 2012 年首次发布。它仍在积极开发中，并在工业界被广泛使用。

```
1 (**declare-datatypes** () ((Nat
2 zero (succ (pred Nat)))))
3 (define-fun-rec IntToNat ((n Int)) Nat
4 (ite (= n 0) zero (succ (IntToNat (- n 1)))))
5 (define-fun-rec NatToInt ((n Nat)) Int
6 (ite (= n zero) 0 (+ 1 (NatToInt (pred n)))))
7 (**assert** (= (IntToNat 4) (succ (succ (succ (succ zero))))))
8 (**assert** (= (NatToInt (succ (succ (succ (succ zero))))) 4))
9 (**check-sat**)
```

通过上述代码，我们要求 Z3 证明

`NatToInt(S(S(S(S(Z))))) == 4`，类似于[第 3 章](https://doi.org/10.1007/978-1-4842-7978-6_3)的练习 11。执行该代码后,4，Z3 将返回 `sat`，这意味着该公式是可满足的。这个例子有趣之处在于，我们只是给出了公式，Z3 就自动证明了它，而无需我们提供任何证明步骤。从这个例子可以看出，Z3 使用了类似于 Lisp.5 的语法。但除了其 Lisp 语法外，它还有 Python、C++ 和其他编程语言的绑定。

Dafny 编程语言使用了 Z3，并借鉴了霍尔逻辑的思想，这使得通过使用前置条件、后置条件和不变量来自动证明程序正确性成为可能。本质上，Dafny 将程序翻译成 Z3 的等价形式，并检查其可满足性。

3 该范式的关键特性是使用回溯算法，本质上是递归遍历一棵树，并根据某些条件过滤分支。

可以想象成在迷宫中搜索，试图找到出口。

4 在 Dafny 内部无法运行 Z3 程序，不过感兴趣的读者可以自行安装 Z3 并进行实验。

5 Lisp 是一种使用完全括号化前缀表示法的编程语言，其中列表是主要概念 [13]。

## 6.3. 前置条件与后置条件

前置条件使用关键字 `requires` 在声明和方法体之间定义。以[第 3 章](https://doi.org/10.1007/978-1-4842-7978-6_3)中的 MultipleReturns 为例：

```
1 **method** MultipleReturns(x : **int**, y : **int**) **returns** (more : **int**, less : **int**)
2 **requires** 0 < y
3 {
4 more := x + y;
5 less := x - y;
6 }
```

该方法对应以下霍尔三元组：

{0 < 𝑦}𝑚𝑜𝑟𝑒 ∶= 𝑥 + 𝑦; 𝑙𝑒𝑠𝑠 ∶= 𝑥 − {**true**}

正如我们所见，后置条件使用关键字 `ensures` 定义。

回顾[第 3 章](https://doi.org/10.1007/978-1-4842-7978-6_3)中的 Abs 方法，这里有一个有效的后置条件：

```
1 **method** Abs(x : **int**) **returns** (y : **int**)
2 **ensures** 0 <= y
3 {
4 **if** x < 0
5 {
6 **return** -x;
7 }
8 **else**
9 {
10 **return** x;
11 }
12 }
```

该方法对应以下霍尔三元组：

{0 ≤ 0}𝑥 ∶= 𝐴𝑏s(𝑥){0 ≤ 𝑥}，或 {**true**}𝑥 ∶= 𝐴𝑏𝑠(𝑥){0 ≤ 𝑥}

前置条件和后置条件可以组合使用，如下所示：

```
1 **method** MultipleReturns(x : **int**, y : **int**) **returns** (more : **int**, less : **int**)
2 **requires** 0 < y
3 **ensures** less < x < more
4 {
5 more := x + y;
6 less := x - y;
7 }
```

这使得霍尔三元组变为：

{0 < 𝑦}𝑚𝑜𝑟𝑒 ∶= 𝑥 + 𝑦; 𝑙𝑒𝑠𝑠 ∶= 𝑥 − 𝑦{𝑙𝑒𝑠𝑠 < 𝑥 < 𝑚𝑜𝑟𝑒}

Dafny 能够自动证明这些三元组，但如果你想用纸笔手动证明，可以使用霍尔逻辑的规则，就像我们在第 6.1 节中所做的那样。

## 6.4. 不变量

**不变量**是在形式系统内应用某些变换规则时保持不变的性质。它对于证明循环的某些性质特别有用。

如果前置条件和后置条件展示了循环执行前和执行后的状态，那么不变量则展示了循环**在执行期间**的状态。

举一个小例子，让我们回到之前的 `PowerMethod` 示例，并尝试断言在计算的任何时刻（对于自然数 𝑥 和 𝑛），乘积 𝑥𝑛 都是一个正数。考虑以下代码：

# 第 6 章 规约

```
method PowerMethod(x : nat, n : nat) returns (p : nat)
{
  p := 1;
  var i := n;
  while i != 0
    invariant p >= 1
  {
    p := p * x;
    i := i - 1;
  }
}
```

我们使用关键字 `invariant` 来声明在循环的每次迭代中 `p >= 1`。然而，如果我们尝试运行这个程序，Dafny 会报错说循环没有维持这个不变量。虽然在运行时这是显而易见的，但 Dafny 在编译时没有足够的信息来推断出这个事实。添加前置条件 `x >= 1` 可以解决这个问题。

再举一个例子，我们可以通过在第 6 行之后添加不变量 `p == Power(x, n-i)` 来证明 `PowerMethod` 和 `Power` 是彼此等价的。这个不变量表明，在循环的每次迭代中，`p == Power(x, n-i)` 都成立。也就是说，对于 `x = 2` 和 `n = 3`，以下等式成立：
1. `1 == Power(2, 0)`
2. `2 == Power(2, 1)`
3. `4 == Power(2, 2)`
4. `8 == Power(2, 3)`

有了这个不变量，后置条件 `ensures p == Power(x, n)` 就可以被添加到 `PowerMethod` 的验证部分。但请注意，如果我们尝试在没有这个不变量的情况下添加该代码，Dafny 将无法自动证明该断言。

不变量在某种程度上通过“填补”某些缺失的部分来帮助 Dafny 证明一个断言，从而使得特定的证明能够完成。最棘手的部分是找到一个循环不变量，它既要能被循环维持，又要能让我们在循环结束后证明我们需要的东西。在这种情况下，从霍尔逻辑的角度思考可能会有所帮助。

例如，考虑之前的 `PowerMethod`，但这次我们不猜测循环不变式，而是根据给定的不变式来猜测实际的代码。这给出了如下的霍尔三元组：
`{𝑝 = 𝑃𝑜𝑤𝑒r(𝑥, 𝑛 − 𝑖)}?; 𝑖 ∶= 𝑖 − 1{𝑝 = 𝑃𝑜𝑤𝑒𝑟(𝑥, 𝑛 − (𝑖 − 1))}`
即，`{𝑝 = 𝑥𝑛−𝑖}?; 𝑖 ∶= 𝑖 − 1{𝑝 = 𝑥𝑛−𝑖+1}`；前置条件是在 `i` 递减之前，后置条件是在它递减之后。乘积从 𝑥𝑛−𝑖 变为 (𝑛−𝑖)+1 的唯一方法是将其乘以另一个 𝑥。因此，该语句是 `𝑝 ∶= 𝑝 · 𝑥`。

## 6.5. 数组

数组与序列（来自[第 4.1 节](https://doi.org/10.1007/978-1-4842-7978-6_4#Sec1)的 `seq`）非常相似，区别在于数组是可变的，并且数组中元素的值可以改变。

```
method Example()
{
  var a : array<string> := new string[] ["apple", "banana"];
  assert a[0] == "apple"; // 访问元素
  assert a[0..1] == ["apple"]; // 子序列
  assert a.Length == 2; // 长度
  a[0] := "orange"; // 赋值
  assert a[0] == "orange";
}
```

例如，以下代码表达了给定数组中的每个元素都是正数的思想：
```
forall k : int :: 0 <= k < a.Length ==> 0 < a[k]
```
从数学上讲，它是表达式 ∀𝑘 ∈ 𝑎, 0 < 𝑘。

再举一个例子，我们提供一个计算数组中所有元素之和的方法：
```
method SumArray(a : array<nat>) returns (sum : nat)
  requires 0 < a.Length
{
  var i := 0;
  sum := 0;
  while i < a.Length
  {
    sum := sum + a[i];
    i := i + 1;
  }
}
```
我们必须使用前置条件 `0 < a.Length`，否则我们会得到错误：`Error: index out of range`。我们需要告诉 Dafny 我们确保处理的是非空列表。

现在我们按如下方式测试这个方法：
```
method Main()
{
  var example := new nat[] [1, 2];
  var sum := SumArray(example);
  print(sum);
}
```
Dafny 将打印 `3`，即 `1` 和 `2` 的和。

## 6.6. 终止性

为了讨论终止性，作为一个例子，我们考虑以下代码，它表示一个从 `i` 从 0 到 `n` 的循环：
```
method Loop()
{
  var i := 0;
  var n := 20;
  while i != n
  {
    i := i + 1;
  }
}
```
在这种情况下，Dafny 将返回以下错误：
```
te st.dfy(5,4): Error: cannot prove termination; try supplying a decreases clause for the loop
```
循环通常会给 Dafny 带来问题。Dafny 无法自动知道一个给定的循环是否会终止。使用关键字 `decreases` 将告诉 Dafny 某个表达式正在收敛到一个基础值。也就是说，如果 `n - i` 递减，那么这个循环最终会停止；只要 `i != n`，它就会执行。
```
while i != n
  invariant 0 <= i <= n
  decreases n - i
{
  i := i + 1;
}
```
我们还需要声明 `i` 被限制在 0 和 `n` 之间；否则，Dafny 将返回以下错误：
```
te st.dfy(6,20): Error: decreases expression must be bounded below by 0 at end of loop iteration
```
再举一个例子，考虑以下获取前一个最近偶数的函数：
```
function GetPreviousEven(n : nat) : nat
  decreases n
{
  if n == 0 then 1
  else if (n - 1) % 2 == 0 then n - 1
  else GetPreviousEven(n - 1)
}
```
这个定义工作正常。现在，让我们尝试反过来做——获取下一个偶数而不是前一个：
```
function GetNextEven(n : nat) : nat
  decreases n
{
  if (n + 1) % 2 == 0 then n + 1
  else GetNextEven(n + 1)
}
```
在这种情况下，Dafny 无法证明 `decreases` 子句，因为 `n` 实际上并没有递减。相反，我们需要将函数重写为：
```
function GetNextEven(n : nat, bound : nat) : nat
  decreases bound - n
{
  if n >= bound then 0
  else if (n + 1) % 2 == 0 then n + 1
  else GetNextEven(n + 1, bound)
}
```
我们为计算过程添加了一个上界。

通常，递归定义必须以让 Dafny 能明显看出它们会收敛到基本情况的方式编写。

## 6.7. 示例：在数组中查找最大值

以下代码定义了一个方法，用于在数组中查找最大值：
```
method FindMax(a : array<int>) returns (max : int)
  requires 0 < a.Length
{
  var i := 0;
  max := a[0]; // 假设第一个元素是最大的
  while i < a.Length
    decreases a.Length - i
  {
```

# 第 5 章 证明

在本章中，我们将更深入地研究数学证明，为在 Dafny 中应用它们来证明软件正确性做好准备。

我们将从最基本的概念开始：**替换**。它位于数学的核心，因此，在数学证明中扮演着重要角色。替换包括系统地将符号的出现替换为某个值，并且可以应用于涉及形式系统的各种上下文中。

**定义 1** 在表达式 `P` 中，如果变量 `𝑥` 没有出现在 `P` 的任何地方，则称其为**自由**变量。否则，如果它出现了，则称其为**约束**变量。

例如，`𝑥 > 2` 是表达式 `∀𝑥, 𝑥 > 2` 的一个子公式。变量 `𝑥` 被约束到 `𝑥 > 2`（来自 `∀`）。然而，在表达式 `𝑓(𝑥) = 𝑥 + 𝑦` 中，`𝑥` 再次被 `𝑓(𝑥)` 约束，但 `𝑦` 是一个自由变量，因为它没有出现在 `𝑓(𝑥)` 中。

**定义 2** **替换**用 `P[𝐸/𝑥]` 表示，其定义是：在表达式 `P` 中，`𝑥` 的每一次自由出现都被替换为 `𝐸`。

例如，如果给出以下内容：

1. 推理规则：如果 `𝑎 = 𝑏` 且 `𝑏 = 𝑐`，则 `𝑎 = 𝑐`
2. 两条公理：`1 = 2` 且 `2 = 3`

那么可以“证明”以下内容：

1. `1 = 2` (公理)
2. `2 = 3` (公理)
3. `1 = 2` 且 `2 = 3` (由 1 和 2 组合得出)
4. `1 = 3` (由 3 和推理规则得出)

众所周知，`1 = 3` 并不成立，但在前述语境下，这一证明是有效的。

本质上，我们根据某个推理规则进行了代入，将规则中的值具体化。更具体地说，我们在表达式“如果 `𝑎 = 𝑏` 且 `𝑏 = 𝑐`，那么 `𝑎 = 𝑐`”中，将 `𝑎` 替换为 `1`，将 `𝑏` 替换为 `2`，将 `𝑐` 替换为 `3`。

**定义 3** **一个数学论证**由一组陈述组成。数学论证用于证明给定陈述的真假。

**定义 4** **证明**是针对一组给定数学命题的推理论证。要证明一个数学事实，必须表明结论（待证明的目标）在逻辑上是从假设（给定的命题集）推导出来的。

例如，要证明 `𝐺` 是从一组陈述（数学论证）`{𝑔1, 𝑔2, … , 𝑔𝑛}` 推导出来的，必须表明 `(𝑔1 ∧ 𝑔2 ∧ … ∧ 𝑔𝑛) → 𝐺1`。

定义 4 的一个直接推论是以下定义。

**定义 5** 一个数学论证是**有效的**，当且仅当在所有命题都为真的情况下，结论也为真。

在最底层（形式系统），证明仅仅是从一个表达式到另一个表达式的变换（替换）。然而，在更高层次上，如何进行证明取决于所使用的符号及其运算。例如，由于逻辑中存在 `∧`，因此可以使用某些规则来引入/消除它。

## 5.1. 真值表证明

我们以下述陈述为例：从 `𝐴 ∧ 𝐵` 出发，对于 `𝐴` 和 `𝐵` 的**任意值**，我们都可以得出结论 `𝐵` 为真。为了证明这一点，一种可用的证明技术是构建一个**真值表**。真值表的表示方法是将给定陈述分解为子公式，直到无法再分解（原子公式），每个子公式占据一列。

> 注意，蕴含符号是在数学证明的语境中使用的。还有一个与蕴含符号相似的符号 `⊢`，它具有相似的含义，但该符号位于元层次而非蕴含符号所在的对象层次，我们将在第 5.4 节中介绍它。

***表 5-1.** 使用真值表的证明示例*

| **A** | **B** | `𝐴 ∧ 𝐵` | **结论** |
| :---: | :---: | :---: | :---: |
| `⊤` | `⊤` | `⊤` | `⊤` |
| `⊤` | `⊥` | `⊥` | `⊥` |
| `⊥` | `⊤` | `⊥` | `⊤` |
| `⊥` | `⊥` | `⊥` | `⊥` |

注意，无论何处 `𝐴 ∧ 𝐵` 为真（给定的命题集，或前提，或假设），那么 `𝐵`（结论）也为真，这意味着根据定义 5，这是一个有效的逻辑论证。

在 Dafny 中，我们可以使用以下代码表示相同的证明：

```dafny
predicate Statement1(a : bool, b : bool)
{
  a && b ==> b
}

method Example1()
ensures forall a, b :: Statement(a, b)
{}
```

**练习 1** 为陈述“从 `𝐴` 我们可以得出结论 `𝐴 ∨ 𝐵`”构建一个真值表。该证明有效吗？

**练习 2** 为陈述“从 `𝐴` 我们可以得出结论 `𝐵`”构建一个真值表。该证明有效吗？

**练习 3** 为陈述“从 `𝐴` 和 `𝐵` 我们可以得出结论 `𝐵`”构建一个真值表。该证明有效吗？

**练习 4** 为前面的练习写出 Dafny 代码。

## 5.2. 三栏证明

进行数学证明的方法有多种。另一种方法是使用所谓的三栏证明。对于这种技术，我们构建一个包含三列的表格：当前步骤编号、步骤（或推导出的表达式）以及推理（解释我们如何得到该特定步骤）。

**定义 6** **肯定前件**（肯定法）和**否定后件**（否定法）是逻辑中的两条推理规则。

它们的定义如下：

• 肯定前件指出：如果给定 `𝑝 → 𝑞` 和 `𝑝`，那么我们可以得出结论 `𝑞`。
• 否定后件指出：如果给定 `𝑝 → 𝑞` 和 `¬𝑞`，那么我们可以得出结论 `¬𝑝`。

例如，给定 `𝐴 ∨ 𝐵, 𝐵 → 𝐶, ¬𝐶`，证明 `𝐴`。我们按如下步骤进行证明。

***表 5-2.** 使用三栏证明法的一个示例证明*

| **序号** | **步骤** | **推理依据** |
| :---: | :--- | :--- |
| 1 | `𝐴 ∨ 𝐵` | 已知 |
| 2 | `𝐵 → 𝐶` | 已知 |
| 3 | `¬𝐶` | 已知 |
| 4 | `(𝐵 → 𝐶) ∧ ¬𝐶` | 由 2 和 3 得出 |
| 5 | `¬𝐵` | 对 4 应用拒取式规则，即 `(𝑝 → 𝑞 ∧ ¬𝑞) → ¬𝑝` |
| 6 | `(𝐴 ∨ 𝐵) ∧ ¬𝐵` | 由 1 和 5 得出 |
| 7 | `(𝐴∧¬𝐵)∨(𝐵∧¬𝐵)` | 由 6 和分配律得出 |
| 8 | `𝐴 ∧ ¬𝐵` | 由 7 得出，其中 `𝑝 ∧ ¬𝑝` 是矛盾式 |
| 9 | `𝐴` | 由 8 得出 |

使用真值表进行证明看起来比三栏证明法简单得多。

真值表只需将变量替换为值（`⊤` 或 `⊥`）并化简，而三栏证明法有时需要规划。然而，使用真值表进行证明仅适用于命题（零阶）逻辑——表格法本质上是零阶逻辑的可判定性算法。这就是为什么它们很简单（尽管可能冗长）且总是有效，以及为什么一旦我们开始使用量词，三栏证明法就变得必要。

以下是在 Dafny 中的相同证明——它会自动为我们处理所有推理过程。

---

# 第 6 章 规约

此外，我们将添加更多规约来演示如何使用量词。我们声称任何数组都包含一个最大元素，即：

`∃𝑚∀𝑘 ∈ 𝑎, 𝑘 ≤ 𝑚`

该方法的规约修改如下：

```dafny
method FindMax(a : array<int>) returns (max : int)
  requires 0 < a.Length
  ensures exists k :: (0 < k < a.Length ==> max == a[k])
  ensures forall k :: (0 < k < a.Length ==> max >= a[k])
```

这两个量词被分成了两个不同的表达式；第一个表达式表明存在这样一个最大元素，第二个表达式表明序列中的所有元素都小于或等于该最大元素。然而，如果执行给定的代码，Dafny 将返回一个错误，因为由于 while 循环中缺少规约，无法证明 `forall` 后置条件。

和之前一样，如果我们通过向循环中输入正确的不变量来帮助 Dafny，Dafny 将能够成功证明该断言。添加以下不变量即可完成证明：

```dafny
while i < a.Length
  decreases a.Length - i
  invariant 0 <= i <= a.Length
  invariant forall k :: 0 <= k < i ==> max >= a[k]
{
```

方法 `FindMax` 代表了一种在数组中查找最大元素的算法。我们认同其规约相应地捕捉了该算法的含义——正是这种认同使我们能够证明其正确性。关于规约，我们可以添加任意多的逻辑公式，但本质上这是一个优化问题——我们需要选择最少数量的规约来恰当地捕捉我们心目中的算法。在这个特定案例中，主要的规约是 `∀𝑘, 0 < 𝑘 < |𝑎| → 𝑚𝑎𝑥 ≥ [𝑘]`。

![](img/index-74_1.png)

![](img/index-74_2.png)

---

© Boro Sitnikovski 2022

B. Sitnikovski, *使用 Dafny 语言介绍软件验证*，

[`doi.org/10.1007/978-1-4842-7978-6_5`](https://doi.org/10.1007/978-1-4842-7978-6_5#DOI)

![](img/index-75_1.png)

![](img/index-75_2.png)

![](img/index-76_1.png)

![](img/index-77_1.png)

![](img/index-77_2.png)

![](img/index-78_1.png)

![](img/index-78_2.png)

![](img/index-78_3.png)

# 第 5 章 证明

`predicate` `Statement2(a : bool, b : bool, c : bool`) {
    `(a || b) && (b ==> c) && (! c) ==> a`
}

![](img/index-80_1.png)

![](img/index-80_2.png)

`method` `Example2()` {
    `ensures forall a, b, c :: Statement2(a, b, c)`
}

**练习 5** 使用三栏证明法证明以下陈述：“从 `𝐴 → 𝐵` 和 `𝐴 ∧ 𝐶`，我们可以推出 `𝐵`”。

**练习 6** 使用三栏证明法证明以下陈述：“从 `𝐴 → 𝐵` 和 `¬𝐵 ∧ ¬𝐶`，我们可以推出 `¬𝐴`”。

## 5.3. 形式化证明

我们已经了解了如何使用真值表构建证明。然而，如果我们的陈述涉及量词的使用，那么使用真值表进行证明是不可能的。相比之下，三栏证明法包含了许多细节。理想情况下，证明应该简短、清晰且简洁地说明我们要证明的内容。因此，我们将尝试使用形式化证明来证明一个陈述。

为了证明 `𝐴 ∧ 𝐵 → 𝐵`，我们首先假设 `𝐴 ∧ 𝐵` 为真，因为否则，根据蕴含的定义（请查看第[2 章](https://doi.org/10.1007/978-1-4842-7978-6_2)中蕴含的真值表），该陈述是空真（默认为真）。如果 `𝐴 ∧ 𝐵` 为真，那么根据 `∧` 的定义，`𝐴` 和 `𝐵` 都为真，也就是说，我们可以推出 `𝐵`。

如果上一段听起来太神奇，请不要担心，其中并没有太多魔法。通常，这归结为使用一些关于如何利用给定信息并实现目标的规则。接下来我们总结这些规则。

### 表 5-3. 证明形式为以下目标的方法

| 目标形式 | 技巧 |
| :--- | :--- |
| `P → Q` | 假设 `P` 为真，并证明 `Q` |
| `¬ P` | 假设 `P` 为真，并得出矛盾 |
| `P₁ ∧ P₂ ∧ … ∧ Pₙ` | 分别证明 `P₁`, `P₂`, … , `Pₙ` 中的每一个 |
| `P₁ ∨ P₂ ∨ … ∨ Pₙ` | 证明 `P₁`, `P₂`, … , `Pₙ` 中至少有一个为真 |
| `P ↔︎ Q` | 同时证明 `P → Q` 和 `Q → P` |
| `∀𝑥, P(𝑥)` | 假设 `𝑥` 是任意对象，并证明 `P(𝑥)` |
| `∃𝑥, P(𝑥)` | 找到一个 `𝑥` 使得 `P(𝑥)` 为真 |
| `∃!𝑥, P(𝑥)` | 分别证明 `∃𝑥, P(𝑥)`（存在性）和 `∀𝑥∀𝑦, (P(𝑥) ∧ P(𝑦) → 𝑥 = 𝑦)`（唯一性） |

### 表 5-4. 使用形式为以下条件的已知条件

| 已知条件形式 | 技巧 |
| :--- | :--- |
| `P → Q` | 如果 `P` 也被给出，则推出 `Q`（通过肯定前件） |
| `¬ P` | 如果 `P` 能被证明为真，则得出矛盾 |
| `P₁ ∧ P₂ ∧ … ∧ Pₙ` | 将 `P₁`, `P₂`, … , `Pₙ` 中的每一个都视为已知条件 |
| `P₁ ∨ P₂ ∨ … ∨ Pₙ` | 使用分情况证明，在每种情况下假设 `P₁`, `P₂`, … , `Pₙ` 中的一个为真 |
| `P ↔︎ Q` | 推出 `P → Q` 和 `Q → P` |
| `∀𝑥, P(𝑥)` | 对于任意 `𝑥`，推出 `P(𝑥)` |
| `∃𝑥, P(𝑥)` | 引入一个新变量，例如 `𝑥₀`，使得 `P(𝑥₀)` 为真 |
| `∃!𝑥, P(𝑥)` | 引入一个新变量，例如 `𝑥₁`，使得 `P(𝑥₁)` 为真。也可以使用 `∀𝑥∀𝑦, (P(𝑥) ∧ P(𝑦) → 𝑥 = 𝑦)` |

符号 `∃!` 表示**恰好有一个**对象满足该谓词。

![](img/index-82_1.png)

例如，我们可以使用这些技巧进行以下证明：

1.  `𝐴 ∧ 𝐵 → 𝐴 ∨ 𝐵`：为了证明这个目标，我们将假设 `𝐴 ∧ 𝐵` 并使用分情况证明：
    1.  证明 `𝐴`：由于已知 `𝐴 ∧ 𝐵`，因此我们也已知 `𝐴`。所以，`𝐴`。
    2.  证明 `𝐵`：由于已知 `𝐴 ∧ 𝐵`，因此我们也已知 `𝐵`。所以，`𝐵`。
    3.  因此，`𝐴 ∨ 𝐵`。

2.  `𝐴 ∧ 𝐵 ↔︎ 𝐵 ∧ 𝐴`：为了证明这个目标，我们将证明两个方向的蕴含关系：
    1.  证明 `𝐴 ∧ 𝐵 → 𝐵 ∧ 𝐴`：我们可以假设 `𝐴 ∧ 𝐵`；因此，我们同时得到 `𝐴` 和 `𝐵`。为了证明目标 `𝐵 ∧ 𝐴`，我们需要分别证明 `𝐵` 和 `𝐴`，而这两点我们已经从假设中得到了。
    2.  证明 `𝐵 ∧ 𝐴 → 𝐴 ∧ 𝐵`：我们可以假设 `𝐵 ∧ 𝐴`；因此，我们同时得到 `𝐵` 和 `𝐴`。为了证明目标 `𝐴 ∧ 𝐵`，我们需要分别证明 `𝐴` 和 `𝐵`，而这两点我们已经从假设中得到了。
    3.  因此，`𝐴 ∧ 𝐵 ↔︎ 𝐵 ∧ 𝐴`。

3.  `∀𝑥, 𝑥 = 𝑥`：我们知道对于任何数 `𝑥`，该数等于它自身。因此，`∀𝑥, 𝑥 = 𝑥`。

4.  `∃𝑥, 𝑥 > 0`：为了证明这一点，我们只需要找到一个 `𝑥` 使得它大于 0。一个有效的例子是 1。因此，`∃𝑥, 𝑥 > 0`。

**练习 7** 通过形式化证明（类似于本节中给出的证明）来证明前面练习中的证明。

## 5.4. 相继式演算符号

相继式演算是数理逻辑中的一种符号表示法，特别用于某些理论中，例如霍尔逻辑（我们稍后会讨论）。每个表达式都是从先前的表达式通过推理规则推导出来的。

在下面的表达式中，前提是 `𝐴`，结论是 `𝐵`。这个分式表示一个蕴含关系，即在元层面上，从 `𝐴` 可以推出 `𝐵`。

```
𝐴
───
𝐵
```

在下一个表达式中，前提是 `𝐴` 和 `𝐵`，结论是 `𝐶`。也就是说，从 `𝐴` 和 `𝐵` 可以推出 `𝐶`。用之前讨论过的符号表示，这可以看作是 `𝐴 ∧ 𝐵 → 𝐶`（对象层面），而相继式符号则在元层面上表示它。

```
𝐴  𝐵
─────
  𝐶
```

一个环境 `Γ` 被定义为一个语句列表。下面的表达式表明语句 `𝑥 = 3` 属于某个环境 `Γ`：

`𝑥 = 3 ∈ Γ`

下一个表达式表明，给定环境 `Γ` 可以证明 `𝑥 = 3`：

`Γ ⊢ 𝑥 = 3`

下一个表达式表明，当 `𝑥 = 3` 在某个环境 `Γ` 中时，那么 `Γ` 可以证明 `𝑥 = 3`。

```
Γ, 𝑥 = 3
─────────
    Γ ⊢ 𝑥 = 3
```

![](img/index-84_1.png)

例如，以下是使用这种符号表示的析取逻辑规则：

```
  𝐴           𝐴
─────     ─────
𝐴 ∨ 𝐵     𝐵 ∨ 𝐴
```

以及蕴含的逻辑规则（伪装下的肯定前件）：

```
𝐴  𝐴 → 𝐵
─────────
    𝐵
```

最后，以下是我们如何表示合取的逻辑规则：分别是左消除、右消除和引入：

```
𝐴 ∧ 𝐵       𝐴 ∧ 𝐵       𝐴  𝐵
─────       ─────       ─────
  𝐴           𝐵         𝐴 ∧ 𝐵
```

以及一个从 `𝐴 ∧ 𝐵` 可以推出 `𝐵 ∧ 𝐴` 的示例证明：

```
  𝐴 ∧ 𝐵 (given)
  ─────────
  𝐴  𝐵 (given)
  ────────
    𝐵
    ────────
    𝐵 ∧ 𝐴
```

请注意，这是一个证明树，对应于第[3.5 节](https://doi.org/10.1007/978-1-4842-7978-6_3#Sec5)中的树定义。

**练习 8** 使用相继式演算符号来证明前面练习中的证明。

## 5.5. 示例：证明一个数学性质

在下面的例子中，我们将证明数学性质：`min(𝑎 − 𝑐, 𝑏 − 𝑐) = min(𝑎, 𝑏) − 𝑐`

函数 `min` 定义如下：

```
min(𝑎, 𝑏) = {
    𝑎, 如果 𝑎 < 𝑏,
    𝑏, 否则
}
```

在 Dafny 中，它可以定义为

```dafny
function Min(a : int, b : int) : int {
    if a < b then a else b
}
```

定义函数后，证明随之而来。它很简单：

```dafny
method Example() {
    assert forall a, b, c :: Min(a - c, b - c) == Min(a, b) - c;
}
```

Dafny 返回以下消息：

```
Dafny program verifier finished with 3 verified, 0 errors
Program compiled successfully
```

至此，证明完成。为了从数学上证明这一点，我们使用分情况证明：

1.  情况

# 第 4 章 数学基础

在本章中，我们将简要介绍两个最重要的数学理论：集合论和类型论。

## 4.1 集合论

根据所解决问题的性质，集合论通常被视为数学的基础。

**定义 1** 集合论是一个基于**集合**的形式系统，而集合实际上就是对象的汇集。

与编程一样，在数学中构建抽象同样重要。理解某事物的最佳方式是逐一理解构成它的基本单元。我们将从最低层到最高层来解释该理论——从最基本的对象（无序集合）开始，一直到函数的定义。

集合是对象（元素）的**无序**集合。这些对象可以代表任何事物。集合可以是有限的，也可以是无限的。

有限集合可以用*枚举法*表示；我们写出集合中包含的对象列表，用逗号分隔，并用花括号括起来。例如，一个水果集合是 `{apple, banana}`。由于它是无序集合，因此 `{apple, banana} = {banana, apple}`。

Dafny 有一个内置的数据类型 `set`。我们按如下方式构造集合：

```dafny
method Example()
{
    var s1 : set<nat> := {}; // 空集
    var s2 : set<string> := {"apple", "banana"};
}
```

**定义 2** 集合的**成员关系**表示给定对象是否属于某个集合。它使用符号 ∈ 表示。

例如，`apple ∈ {apple, banana}` 表示 `apple` 属于该集合。在 Dafny 中：

```dafny
method Example()
{
    var s1 : set<string> := {"apple", "banana"};
    assert "apple" in s1; // 成员关系
    assert |s1| == 2; // 长度
}
```

**定义 3** 一个 𝑛 元组是 𝑛 个对象的**有序集合**。与集合一样，对象可以是任何事物。元组通常用逗号分隔对象列表，并用圆括号括起来表示。

例如，`(𝑎1, 𝑎2, ..., 𝑎𝑛)` 是一个有序集合，我们可以使用集合 `{{1, {𝑎1}}, {2, {𝑎2}}, … , {𝑛, {𝑎𝑛}}}` 来表示它。

这将允许我们通过选取满足 `{𝑘, {𝑥}} ∈ 𝐴` 的 𝑥 来提取元组的第 𝑘 个元素。完成此操作后，我们得到 `(𝑎, 𝑏) = (𝑐, 𝑑) ≡ 𝑎 = 𝑐 ∧ 𝑏 = 𝑑`，即，两个元组相等当且仅当它们的第一和第二个元素分别相等，这正是它们有序的原因。

元组的一个例子是 `(1 pm, 2 pm, 3 pm)`，它表示一天中连续的 3 个小时。

在 Dafny 中，这些有序集合用 `seq` 类型表示。

```dafny
method Example()
{
    var s1 : seq<string> := ["apple", "banana"];
    assert "apple" in s1; // 成员关系
    assert s1 == ["apple"] + ["banana"]; // 顺序
    assert s1[0] == "apple"; // 访问元素
    assert s1[0..1] == ["apple"]; // 子序列
    assert |s1| == 2; // 长度
}
```

对于大型集合，枚举法很不方便，而对于无限集合则根本无法使用。构造集合的另一种方法是使用所谓的*集合构造式*。这种表示法通过指定一个满足所有元素的谓词来定义一个集合。其典型形式为 `{𝑥 ∣ 𝑃(𝑥)}`，其中 𝑃 是一个谓词。如果 𝑎 是一个特定对象，那么当 `𝑃(𝑎)` 为真时，`𝑎 ∈ {𝑥 ∣ 𝑃(𝑥)}` 为真。

Dafny 中的语法类似：

```dafny
method Example()
{
    assert (set x | x in {1, 2, 3} && x < 3) == {1, 2};
}
```

**定义 4** **笛卡尔积**定义为集合 `{(𝑎, 𝑏) ∣ 𝑎 ∈ 𝐴 ∧ 𝑏 ∈ 𝐵}`。记作 `𝐴 × 𝐵`。

例如，若 `𝐴 = {𝑎, 𝑏}` 且 `𝐵 = {1, 2, 3}`，则笛卡尔积表示以下集合：`𝐴 × 𝐵 = {(𝑎, 1), (𝑎, 2), (𝑎, 3), (𝑏, 1), (𝑏, 2), (𝑏, 3)}`。

**定义 5** 若 `𝐴` 的所有元素都在 `𝐵` 中，则称 `𝐴` 是 `𝐵` 的**子集**（反之则不一定成立）。记作 `𝐴 ⊆ 𝐵`，其中 `𝐴 ⊆ 𝐵 ↔︎ 𝑥 ∈ 𝐴 → 𝑥 ∈ 𝐵`。

例如，表达式 `{1, 2} ⊆ {1, 2, 3}` 和 `{1, 2, 3} ⊆ {1, 2, 3}` 为真。但以下表达式不成立：`{1, 2, 3} ⊆ {1, 2}`。

```dafny
method Example()
{
    assert {1, 2, 3} <= {1, 2, 3};
    assert !({1, 2, 3} <= {1, 2});
}
```

其他几种集合运算可通过逻辑运算定义：
1. 并集：`𝐴 ∪ 𝐵 = {𝑥 ∣ 𝑥 ∈ 𝐴 ∨ 𝑥 ∈ 𝐵}`
2. 交集：`𝐴 ∩ 𝐵 = {𝑥 ∣ 𝑥 ∈ 𝐴 ∧ 𝑥 ∈ 𝐵}`
3. 差集：`𝐴 ⧵ 𝐵 = {𝑥 ∣ 𝑥 ∈ 𝐴 ∧ 𝑥 ∉ 𝐵}`

在 Dafny 中，我们可以这样表示：

```dafny
predicate Union<T>(a : set<T>, b : set<T>, el : T)
{
    el in a || el in b <==> el in a + b
}

predicate Intersection<T>(a : set<T>, b : set<T>, el : T)
{
    el in a && el in b <==> el in a * b
}

predicate Difference<T>(a : set<T>, b : set<T>, el : T)
{
    el in a && !(el in b) <==> el in a - b
}
```

示例如下：
1. `{1, 2, 3} ∪ {1, 2} = {1, 2, 3}`
2. `{1, 2, 3} ∩ {1, 2} = {1, 2}`
3. `{1, 2, 3} ⧵ {1, 2} = {3}`

```dafny
method Example()
{
    assert {1, 2, 3} + {1, 2} == {1, 2, 3};
    assert {1, 2, 3} * {1, 2} == {1, 2};
    assert {1, 2, 3} - {1, 2} == {3};
}
```

**定义 6** **关系** 𝑅 定义为两个集合笛卡尔积的子集，即 `𝑅 ⊆ 𝐴 × 𝐵`。

例如，“大于”关系对应以下集合：`{(猫, 老鼠), (老鼠, 奶酪), (猫, 奶酪)}`。若 `(𝑎, 𝑏) ∈ 𝑅`，则记作 `𝑎𝑅𝑏`，即 `𝑎𝑅𝑏 ↔︎ (𝑎, 𝑏) ∈ 𝑅`。因此，我们有猫 𝑅 老鼠，因为猫大于老鼠。

---

**数学推导部分**

`𝑎 − 𝑐 > 𝑏 − 𝑐`：显然 `min(𝑎 − 𝑐, 𝑏 − 𝑐) = 𝑏 − 𝑐`，并且由 `𝑎 − 𝑐 > 𝑏 − 𝑐` 可推出 `𝑎 > 𝑏`，即 `min(𝑎, 𝑏) = 𝑏`。因此，`𝑏 − 𝑐 = 𝑏 − 𝑐`。

2. 情况 `𝑎 − 𝑐 ≤ 𝑏 − 𝑐`：显然 `min(𝑎 − 𝑐, 𝑏 − 𝑐) = 𝑎 − 𝑐`，并且由 `𝑎 − 𝑐 < 𝑏 − 𝑐` 可推出 `𝑎 < 𝑏`，即 `min(𝑎, 𝑏) = 𝑎`。因此，`𝑎 − 𝑐 = 𝑎 − 𝑐`。

通过这两个案例可以得出结论：`min(𝑎−𝑐, 𝑏−𝑐) = min(𝑎, 𝑏) − 𝑐`。

![](img/index-87_1.png)

© Boro Sitnikovski 2022

B. Sitnikovski, *Introducing Software Verification with Dafny Language*,
[`doi.org/10.1007/978-1-4842-7978-6_4`](https://doi.org/10.1007/978-1-4842-7978-6_4#DOI)

![](img/index-88_1.png)

![](img/index-88_2.png)

![](img/index-90_1.png)

![](img/index-90_2.png)

![](img/index-91_1.png)

![](img/index-92_1.png)

# 第 4 章 数学基础

**定义 7** 若第一个集合中的每个元素都对应第二个集合中的唯一一个元素，则称**函数** `f` 为 `A` 与 `B` 之间的关系。对于这种映射，满足 `f ⊆ A × B` 且 `f ∶ A → B`。

换言之，函数是所有有序对组合的子集，其中第一个元素来自 `A`，第二个元素来自 `B`。前面定义的关系 `R` 不是函数，因为“猫”映射到了两个不同的值。

例如，`f(x) = x + 1` 是一个函数，对于给定的数值，它返回该数值加一的结果。因此有 `f(1) = 2`，`f(2) = 3`，依此类推。另一种表示该函数的方式是使用集合：`f = {(1, 2), (2, 3), (3, 4), …}`。第三种表示函数的方式是表格形式。接收参数 `x` 的函数 `f(x)` 可以用两列表格表示，第一列为输入，第二列为输出。接收两个参数 `x` 和 `y` 的函数 `f(x, y)` 则用三列表格表示，第一列和第二列为输入，第三列为输出，以此类推。因此，函数 `f(x) = x+1` 的表格形式如表 4-1 所示。

**表 4-1.** 函数示例

| x | f(x) |
|---|---|
| … | … |
| 1 | 2 |

1 在集合论中，谓词 `P` 是一个函数（关系子集），`P ⊆ A × {⊤, ⊥}`，其中 `A` 是输入集合，输出为真或假。在其他系统中可能并非如此，例如一阶逻辑中，`P(A)`、`P(B)` 等是原子表达式而非数学函数。这正是使一阶逻辑独立于集合论的原因。

## 4.2 类型论

作为类型论必要性的动机，我们将介绍数学家伯特兰·罗素提出的**罗素悖论**：在一个只有一位理发师的村庄里，有一条规则：理发师为所有不自己刮胡子的人刮胡子……

不给自己刮胡子，也不给别人刮胡子。那么，谁给理发师刮胡子？

- 假设理发师给自己刮胡子。那么，他就属于给自己刮胡子的那群人，但理发师只给不给自己刮胡子的人刮胡子，这就产生了矛盾。
- 或者，如果我们假设理发师不给自己刮胡子，那么他就属于理发师给刮胡子的那群人，这同样产生了矛盾。
- 因此，理发师不给自己刮胡子，但他也不*不*给自己刮胡子——这是一个悖论。

一些集合论受到了罗素悖论的影响。作为对此的回应，在 1902 年至 1908 年间，伯特兰·罗素本人提出了不同的类型论，试图解决这个问题。通过将类型与值结合，我们避免了悖论，因为在这种理论中，每个集合都被定义为包含来自不同类型的元素，例如，类型 1。来自类型 1 的元素可以被包含在另一个不同的集合中，例如，类型 2 的元素，以此类推。

因此，悖论不再是一个问题，因为类型 1 的元素集合不能包含在它们自己的集合中，因为类型不匹配。在某种程度上，我们为集合增加了层次结构，以解决“自指”集合的问题。

![](img/index-94_1.png)

![](img/index-94_2.png)

**定义 1** 类型论被定义为一类形式系统。在这些理论中，每个对象都与一个类型相关联，并且对这些对象的操作受到所关联类型的约束。为了表示 `x` 属于类型 `X`，我们记作 `x ∶ X`。通常，函数是类型论中的一个原始概念，这与集合论不同，在集合论中函数是通过关系来定义的。

例如，对于 `1 ∶ nat`，`2 ∶ nat`，我们说 1 和 2 属于 `nat` 类型，即自然数。函数 `+ ∶ nat → nat → nat` 接受两个 `nat` 类型的对象，并返回一个 `nat` 类型的对象。

正如我们在[第 3.5 节](https://doi.org/10.1007/978-1-4842-7978-6_3#Sec5)中看到的，我们可以在 Dafny 中这样定义它们：

```
method Main()
{
    var one : nat := 1;
}

function Plus(a : nat, b : nat) : nat
{
    // ...
}
```

**定义 2** 在类型论中，**类型构造器**是一个从现有类型构造新类型的函数；也就是说，它接受类型作为输入，并返回类型作为输出。**值构造器**是一个为给定类型构造值的函数。

回顾第 3.5 节中 `Tree` 的定义。正如我们讨论过的，`Leaf` 和 `Node` 是值构造器，而 `Tree` 是一个类型构造器。

![](img/index-95_1.png)

```
datatype Tree<T> = Leaf | Node(T, Tree, Tree)
```

代数数据类型是复杂类型，即通过组合其他类型构造而成的类型。两类代数类型是**和类型**与**积类型**。

**定义 3** **代数数据类型**是指我们可以额外指定每个元素形式的类型。它们之所以被称为“代数”，是因为这些类型是使用代数运算构造的。这里的代数是和与积：

- 和（并集）是一种交替。它记作 `A | B`，意味着构造的值要么是类型 `A`，要么是类型 `B`。
- 积是一种组合。它记作 `A B`，意味着构造的值是一个对，其中第一个元素是类型 `A`，第二个元素是类型 `B`。

为了理解它们所描述的代数，我们用 `|A|` 表示类型 `A` 的可能值的数量。当我们创建一个代数和时，有 `|A | B| = |A| + |B|`。类似地，对于代数积，我们有 `|A B| = |A| · |B|`。

举个例子，假设我们有两种类型：`nat` 表示自然数，`real` 表示实数。

- 使用和（并集），我们可以构造一个新类型 `nat | real`。该类型的有效值有 `1 ∶ nat | real`，`3.14 ∶ nat | real` 等。
- 使用积，我们可以构造一个新类型 `nat real`。该类型的有效值有 `1 1.5 ∶ nat real`，`2 3.14 ∶ nat real` 等。

再举一个例子，考虑 `bool` 类型，它有两个可能的值：`true` 和 `false`。因此，`|bool| = 2`。`Unit` 类型有一个可能的值：`Unit`。

```
datatype Unit = Unit
```

现在我们可以构造一个和类型 `bool | Unit`，其长度为 3，包含以下值：`true`、`false`、`Unit`。

```
datatype MyTypeSum = MyTypen(bool) | MyTyper(Unit)

method Main()
{
    var first : MyTypeSum := MyTypen(true);
    var second : MyTypeSum := MyTypen(false);
    var third : MyTypeSum := MyTyper(Unit);
}
```

此外，积类型 `bool Unit` 的长度为 2，包含以下值：`true Unit`、`false Unit`。

```
datatype MyTypeProduct = MyTypeProduct(bool, Unit)

method Main()
{
    var first : MyTypeProduct := MyTypeProduct(true, Unit);
    var second : MyTypeProduct := MyTypeProduct(false, Unit);
}
```

正如我们所展示的，和类型与积类型可以组合起来形成更复杂的数据结构。

![](img/index-97_1.png)

# 第 3 章 计算

到目前为止，我们介绍了 Dafny 中处理数学逻辑的基本功能。在本章中，我们将介绍 Dafny 中更多有用的概念。

**定义 1** 一个**算法（过程）** 表示某个过程中的一系列步骤。在最底层，过程表示对形式系统中符号的操作，例如替换、比较、复制。在更高层次上，过程可能表示一系列算术运算，例如在皮亚诺公理体系内。

这个定义听起来可能有点抽象，那么让我们来看一个煎鸡蛋的算法示例。它大致包含以下步骤：

1. 打开冰箱
2. 取出一个鸡蛋
3. 关上冰箱
4. 打碎鸡蛋
5. 将蛋液倒入煎锅
6. 开始煎蛋

现在，所有这些步骤共同描述了煎鸡蛋的过程。

然而，我们可以注意到“开始煎蛋”这一步相当抽象。“煎”是什么意思？或者换个角度，“打开冰箱”是什么意思？我们是用手打开的吗？冰箱有把手吗？根据我们所处的抽象层次，这些问题的答案各不相同。在日常交流中，表述模糊一点是可以接受的，但在使用编程语言时，所有这些细节都必须明确。

计算是一种形式系统；符号是 0 和 1，推理规则代表过程。它有多种形式：对于证明而言，例如在 `Prolog` 中，演绎是一种计算形式；对于代数而言，它是表达式的化简；在 `Lisp` 中，它是对符号的操作；在 `Haskell` 中，类型层面的计算对应证明，而值层面的计算对应递归函数。

## 3.1. 变量与断言

`变量`可以使用关键字`var`声明，它们可用于存储任意值。我们还可以对它们进行`断言`测试：

```
1 method Main()
2 {
3   var v := 3;
4   assert 0 <= v;
5 }
```

在这个例子中，断言声称`v`的值将是正数，`Dafny`确认了这一点。通常，断言允许我们检查代码行为的一些逻辑事实。

![](img/index-99_1.png)

然而，如果我们试图证明某个错误命题，例如：

```
1 method Main()
2 {
3   var v := 3;
4   assert 0 > v;
5 }
```

在这种情况下，`Dafny`将返回一个错误：

```
1 test.dfy(4,12): Error: assertion violation
2 Execution trace:
3   (0,0): anon0
5 Dafny program verifier finished with 1 verified, 1 error
```

此外，我们还可以指定变量的类型。不过，在大多数情况下这是可选的，因为`Dafny`可以自动推断类型。

```
1 method Main()
2 {
3   var v2 : nat := 3;
4   var v1 : int := -3;
5 }
```

**练习 1** 将`1 + 2`的结果存储到一个变量中，然后编写一个断言，证明该结果大于零。

## 3.2. 方法与函数

我们已经使用了`方法`。它们类似于你最喜欢的编程语言中的过程，可以定义如下：

```
1 method Abs(x : int) returns (y : int)
2 {
3   ...
4 }
```

上述代码表明，`Abs`是一个方法，它接收一个`int`类型（即整数）的参数`x`，并返回一个`y`（也是整数）。因此，如果我们尝试用`int`以外的类型调用此方法，`Dafny`会返回一个错误——类型允许我们为代码添加约束（更多结构）。

除了方法，我们还可以定义`函数`。一个名为`AbsFun`的函数，它接收一个数字并返回一个数字，可以定义如下：

```
1 function AbsFun(x : int) : int
2 {
3   if x < 0 then -x else x
4 }
```

函数和方法之间的区别可能有点令人困惑。我们在表 3-1. 中列出了它们的区别。

***表 3-1.** 函数与方法的区别*

| 函数 | 方法 |
| :--- | :--- |
| 包含单个表达式 | 可以包含多个表达式 |
| 可以在规约部分使用 | 不能在规约部分使用 |
| 不能在方法体内部使用 | 可以在方法体内部使用 |
| 不属于最终程序的一部分（在编译层面充当替换） | 属于最终程序的一部分（在运行时层面充当计算） |

通过`AbsFun`，我们看到了 if-then-else 的语法：`if <条件> then <命令 1> else <命令 2>`。与只能包含单个表达式的函数不同，我们还可以在方法内部以可以包含多个表达式的形式使用条件语句。

现在我们展示方法`Abs`的完整定义：

```
1 method Abs(x : int) returns (y : int)
2 {
3   if x < 0
4   {
5     // 一些表达式...
6     return -x;
7   }
8   else
9   {
10    // 另一些表达式...
11    return x;
12  }
13 }
```

尽管`Abs`和`AbsFun`在不同的执行层面代表不同的计算，但它们都对应相同的数学定义：

*Abs*(*x*) = { *x* 若 *x* ≥ 0, -*x* 否则 }

还有一种方法可以告诉`Dafny`编译函数，而不仅仅是在编译时进行替换。这样做允许我们在方法内部使用函数调用。我们可以使用`function method`声明来定义它们：

```
1 function method AbsFun2(x : int) : int
2 {
3   if x < 0 then -x else x
4 }
```

以这种方式定义后，我们可以打印其计算值：

```
1 method Main()
2 {
3   var x := AbsFun2(123); // 这可以正常工作 (function method)
4   print(x);
5   //x := AbsFun(123); // 这会产生一个错误 (function)
6   x := Abs(123); // 这可以正常工作 (method)
7   print(x);
8 }
```

使用语法`[: (T1,T2...) -> T] := (x1,x2...) => expr`，函数方法也可以内联定义，其中类型是可选的：

```
1 method Main()
2 {
3   var CoolAbs : int -> int := (x) => if x < 0 then -x else x;
4   var x := CoolAbs(123);
5   print(x);
6 }
```

最后，方法可以接收并返回多个参数：

```
1 method MultipleReturns(x : int, y : int) returns (more : int, less : int)
2 {
3   more := x + y;
4   less := x - y;
5 }
```

方法`MultipleReturns`将接受两个参数`x`和`y`，并返回两个参数：第一个返回参数将是`x`和`y`的和，第二个返回参数将是`x`和`y`的差。

![](img/index-103_1.png)

![](img/index-103_2.png)

**练习 2** 实现一个方法，计算并返回两个数的乘积。

**练习 3** 实现一个函数，计算并返回两个数的乘积。该实现与上一个练习有何不同？

## 3.3. 谓词（触发器）与引理

除了过程和函数，我们还可以定义`谓词`。

谓词就是一个返回`bool`（真或假）的函数：

```
1 predicate Reflexivity(n: nat)
2 {
3   n == n
4 }
```

`Reflexivity`将返回`true`或`false`。我们现在可以在方法中这样使用它：

```
1 method NatReflexivity(n : nat)
2   ensures forall n : nat :: Reflexivity(n)
3 {}
```

该方法对应于[第 2 章](https://doi.org/10.1007/978-1-4842-7978-6_2)中的`NatReflexivity`，但在本例中，它不会产生关于触发器的警告。触发器告诉`Dafny`何时实例化一个量化公式——它们是一种内部机制，在我们使用量词时执行，而将逻辑表达式分离到谓词中可以满足触发器机制。

![](img/index-104_1.png)

在示例中，`Dafny`会通知我们消息“Selected triggers: {Reflexivity(n)}”；这不是警告或错误，而是一条提供有关触发器更多细节的诊断消息。可以安全地忽略它。

`Dafny`还支持定义所谓的`引理`。在数学语境中，引理与更小的定理（如 1 + 1 = 2 这样的数学事实）相同，引理更常见于在定理内部应用，尽管在定理内部应用其他定理也是可能的。在`Dafny`语境中，引理与方法非常相似，但额外约束是它是一个幽灵——意味着该方法在运行时不可用；我们只想在编译时检查其属性。

以下是定义引理的一种方式：

```
1 lemma NatReflexivityLemma(n : nat)
2   ensures forall n : nat :: Reflexivity(n)
3 {}
```

**练习 4** 实现一个谓词，当传入大于零的数字时该谓词成立，然后在方法中使用该谓词。

## 3.4. 循环

`循环`代表了计算最基本的特征之一；它重复执行一段代码，直到满足特定条件。

循环的一种表示方式是通过递归函数。

递归函数可以表示任何类型的计算。

![](img/index-105_1.png)

**定义 2** `递归函数`是引用自身的函数。这些函数包含：

# 递归

递归函数由两部分定义：
• 一个简单的基例（或多个基例）——一个终止案例，返回一个值
• 一组将其他案例归约到基例的规则

## 幂函数示例

递归的一个例子是幂函数，定义如下：

1, 如果 `n` = 0,
`Power(x, n)` = `x` · `Power(x, n - 1)`, 否则

例如，`Power(3, 2)` = 3 · `Power(3, 1)`，然后 `Power(3, 1)` = 3 · `Power(3, 0)`，而 `Power(3, 0)` = 1。因此 `Power(3, 2)` = 9。尽管这个函数引用了自身，但这些案例将表达式归约到基例，所以它最终会终止。

也就是说，`Power` 实际上就表示 𝑥ⁿ，或 `xⁿ`。我们可以在 Dafny 中这样表示这个函数：

```
function Power(x : nat, n : nat) : nat
{
  if n == 0 then 1 else x * Power(x, n-1)
}
```

Dafny 会为该定义产生一个警告，因为它不知道 `Power` 确实会终止。我们可以通过在函数定义和函数体之间添加 `decreases n` 来解决这个问题：

```
function Power(x : nat, n : nat) : nat
  decreases n
{
  if n == 0 then 1 else x * Power(x, n-1)
}
```

我们稍后会更多地讨论终止问题。

### 尾递归表示

我们可以用尾递归的方式表示同一个方法¹：

```
function PowerTail(x : nat, n : nat, p : nat) : nat
  decreases n
{
  if n == 0 then p else PowerTail(x, n-1, x*p)
}
```

`Power` 和 `PowerTail` 以不同的方式表达了相同的计算。

考虑 2⁵ 的计算：

1. `Power(2, 5)` = 2 * `Power(2, 4)` = 2 * 2 * `Power(2, 3)` = 2 * 2 * 2 * `Power(2, 2)` = 2 * 2 * 2 * 2 * `Power(2, 1)` = 2 * 2 * 2 * 2 * 2 * `Power(2, 0)` = 2 * 2 * 2 * 2 * 2 * 1 = 32
2. `PowerTail(2, 5, 1)` = `PowerTail(2, 4, 2)` = `PowerTail(2, 3, 4)` = `PowerTail(2, 2, 8)` = `PowerTail(2, 1, 16)` = `PowerTail(2, 0, 32)` = 32

我们可以如下测试这两个函数：

```
method Example()
  ensures PowerTail(2, 5) == 32
  ensures PowerTail(2, 5, 1) == 32
{}
```

¹ 尾递归表示一个过程，其中在任何计算点要返回的值完全由其参数捕获。

### 循环表示

此外，我们可以使用众所周知的关键字 `while` 将同一算法表示为方法：

```
method PowerMethod(x : nat, n : nat) returns (p : nat)
{
  p := 1;
  var i := n;
  while i != 0
  {
    p := p * x;
    i := i - 1;
  }
}
```

在这个方法中，创建了一个变量 `i`，初始值为 `n`。只要 `i` 不为 0，我们就不断乘以 `x`，即 `x*x*...*x`，共 `n` 次。

以这种方式定义算法更显式，因此也更复杂——仅通过查看代码并不能立即看出定义了哪个算法。

和之前一样，我们需要在第 6 行和第 7 行之间添加 `decreases`。

Dafny 可以表示*原始递归*（有界循环）和*（一般）递归*函数（无界循环），只要我们证明它们会终止。

正如我们所见，有两种表示循环的方式：作为函数和作为方法。我们稍后将证明 `Power` 和 `PowerMethod` 在逻辑上是等价的。

![](img/index-108_1.png)

![](img/index-108_2.png)

![](img/index-108_3.png)

![](img/index-108_4.png)

## 练习

**练习 5** 用笔和纸计算 `Power(5, 3)`。

**练习 6** 编写一个函数 `Summation`，它接受一个自然数 `n`，并返回从 0 到 `n` 的和，即 0 + 1 + … + `𝑛`。

**练习 7** 编写一个函数 `Summation2`，它接受自然数 `n` 和另一个表示当前计算和的值 `s`，并返回从 0 到 `n` 的和，即 0 + 1 + … + `𝑛`（尾递归）。

**练习 8** 编写一个方法 `Sum`，计算与练习 6 类似的结果。

## 3.5 类型与模式匹配

尽管 Dafny 基于 Hoare 逻辑（我们稍后会看到），但它也包含类型理论的一些特性²，例如定义新的数据类型。

² 我们将在[第 4.2 节](https://doi.org/10.1007/978-1-4842-7978-6_4#Sec2)中更多地讨论类型理论。

![](img/index-109_1.png)

### 定义 3：二叉树

**定义 3** **二叉树**是一种分层表示数据的方式。

它由两个构造器定义：
• `Leaf`，没有值
• `Node`，持有一个值并指向另外两棵树（可以是 `Node` 或 `Leaf`）

用 BNF（巴科斯-瑙尔范式）³表示的数据结构是：

```
tree ::= leaf | node nat tree tree
```

树通常是一种非常强大的结构——它们可以用来表示数学证明甚至计算。

例如，表达式 `node 2 (node 1 leaf leaf) (node 3 leaf leaf)` 表示树：

```
    2
   / \
  1   3
```

另一个例子，这是一个证明树，描述了给定 `A` 和 `B`，我们可以得出 `A` ∧ `B` 的证明：

```
    A&B
   / \ (and)
  A   B
```

³ 巴科斯-瑙尔是一种用于指定语法的表示法。它允许使用和（|）与积（）来指定语法。例如，`foo ::= 1 | 2` 指定 `foo` 可以是 1 或 2，而 `baz = <foo>2` 指定 `baz` 可以是 12 或 22。

这是另一个表示计算 1 + 2 的树：

```
    +
   / \
  1   2
```

### 在 Dafny 中定义类型

要在 Dafny 中定义这样的类型，我们使用关键字 `datatype` 如下：

```
datatype Tree<T> = Leaf | Node(T, Tree, Tree)
```

这段代码创建了一个新的类型构造器 `Tree<T>`（可以是 `Tree<int>`、`Tree<nat>` 等），带有值构造器 `Leaf` 和 `Node`。`Leaf` 是一个不接受参数的构造器（函数），而 `Node` 是一个接受三个参数的构造器：`T` 类型的值（`int`、`nat` 等）、一棵树（左）和另一棵树（右）。这对应于定义 3。

可选地，值构造器中的参数也可以命名；这样做可以方便地解构（检索）它们。

```
datatype Tree<T> = Leaf | Node(value : T, left : Tree, right : Tree)
```

一个更简单（尽管有限制）的定义是仅为自然数定义一个 `Tree`：

```
datatype TreeNat = Leaf | Node(nat, TreeNat, TreeNat)
```

### 模式匹配

**模式匹配**是另一个关键概念，尤其在通过遍历（walking through）递归数据类型（如 `Tree`）进行计算时尤为重要。

```
match(t)
{
  case Leaf => ...
  case Node(x, left, right) => ...
  ...
}
```

这本质上就是 if-then-else 的另一种形式，其中将特定表达式与某些值进行匹配（比较）。当某个值匹配时，则返回对应的 `case` 分支。

例如，我们可以构造以下函数，用于检查给定元素是否包含在 `Tree` 中：

```
datatype Tree<T> = Leaf | Node(T, Tree, Tree)

function Contains<T>(t : Tree, v : T) : bool
  decreases t
{
  match t {
    case Leaf => false
    case Node(x, left, right) =>
      if x == v then true else
      if Contains(left, v) then true else
      if Contains(right, v) then true else false
  }
}
```

# 第 3 章 计算

该函数会递归地“遍历”给定的 `Tree`，并且我们说，只有当该 `Tree` 中的任意 `x` 满足 `x == v` 时，元素 `v` 才包含在此树中。

例如，对于值 `Node(1, Node(2, Leaf, Leaf), Node(3, Leaf, Leaf))`，它将进行如下求值：

1.  `Contains(Node(1, Node(2, Leaf, Leaf), Node(3, Leaf, Leaf)), 3) ->`
2.  `if 1 == 3 then true else`
3.  `if Contains(Node(2, Leaf, Leaf), 3) then true else`
4.  `if Contains(Node(3, Leaf, Leaf), 3) then true else false`

其中

1.  // 此表达式求值为 `false`
2.  `Contains(Node(2, Leaf, Leaf), 3) ->`
3.  `if 2 == 3 then true else`
4.  `if Contains(Leaf, 3) then true else`
5.  `if Contains(Leaf, 3) then true else false`

7.  // 此表达式求值为 `true`
8.  `Contains(Node(3, Leaf, Leaf), 3) ->`
9.  `if 3 == 3 then true else` // 具体来说，这一行
10. `if Contains(Leaf, 3) then true else`
11. `if Contains(Leaf, 3) then true else false`

因此，由于表达式 `Contains(Node(3, Leaf, Leaf), 3)` 的结果，最终结果将为 `true`。

再举一个更简单的例子，以下是表示自然数的一种方式：

```dafny
datatype Nat = Z | S(Nat)
```

这定义了两个值构造器：`Z`（不接受任何参数）和 `S`（后继，接受一个 `Nat` 参数）。数字 0 对应 `Z`，数字 1 对应 `S(Z)`，数字 2 对应 `S(S(Z))`，以此类推。

除了定义我们自己的类型，正如我们所见，Dafny 还有一些内置数据类型：`nat`（自然数）、`int`（整数）、`bool`（布尔值）、`string`（字符列表）等。

我们通过观察如何结合递归、数据类型和模式匹配来表示强大的计算来结束本节。

![](img/index-113_1.png)

![](img/index-113_2.png)

![](img/index-113_3.png)

## 练习 9

实现一个函数 `NatTonat`，它接受一个 `Nat` 并返回一个 `nat`。

提示：需要考虑两种情况：`Z`，对应 0；以及 `S(n)`，对应 `1 + NatTonat(n)`。

## 练习 10

实现一个函数 `natToNat`，它接受一个 `nat` 并返回一个 `Nat`。

提示：需要考虑两种情况：0，对应 `Z`；以及 `n`，对应 `S(natToNat(n-1))`。

## 练习 11

通过添加以下方法并确保 Dafny 编译无错误，确认你的函数按预期工作：

```dafny
method ExampleProof()
ensures natToNat(4) == S(S(S(S(Z))))
ensures NatTonat(S(S(S(S(Z))))) == 4
{}
```

# 第 2 章 逻辑

在本章中，我们将涵盖数理逻辑中两个最重要的分支。

## 2.1 命题逻辑

我们已经看到了一个非常简短的例子，说明 Dafny 如何在其中融入某种逻辑。在本节中，我们将更详细地介绍逻辑。

逻辑最基本的层次是命题逻辑，它研究**陈述**，即要么为真（⊤）要么为假（⊥）的句子。更具体地说，以下是这些陈述（公式）的描述：

1.  逻辑常量 ⊤ 和 ⊥ 以及表达式字母（变量）𝑎, 𝑏, … 是公式。
2.  如果 𝑎 和 𝑏 是公式，那么 𝑎 ∧ 𝑏（与）、𝑎 ∨ 𝑏（或）、¬𝑎（非）、𝑎 → 𝑏（蕴含）以及 𝑎 ↔︎ 𝑏（等价）也是公式。

例如，我们可以说 𝑎：“沙拉是有机食品”，因此 𝑎 是一个真命题。另一个例子是 𝑎：“石头是有机食品”，因此 𝑎 是一个假命题。句子“你好！”既不真也不假，因此它不是一个命题。

© Boro Sitnikovski 2022

B. Sitnikovski，*《使用 Dafny 语言进行软件验证入门》*，[`doi.org/10.1007/978-1-4842-7978-6_2`](https://doi.org/10.1007/978-1-4842-7978-6_2#DOI)

![](img/index-115_1.png)

![](img/index-115_2.png)

### 定义 1

命题 𝑎 ∧ 𝑏（*合取*）当 *两者* 𝑎 和 𝑏 都为真时为真。

例如，命题“我喜欢牛奶和糖”只有当“我喜欢牛奶”和“我喜欢糖”都为真时才为真。

**表 2-1.** 逻辑“与”

| a | b | a ∧ b |
| :---: | :---: | :---: |
| ⊤ | ⊤ | ⊤ |
| ⊤ | ⊥ | ⊥ |
| ⊥ | ⊤ | ⊥ |
| ⊥ | ⊥ | ⊥ |

在 Dafny 中，我们可以用以下代码表示：

```dafny
method Conjunction ()
ensures 1 + 2 == 3 && 1 * 2 == 2
{}
```

注意方法体是空的，这意味着 Dafny 在运行时不会执行任何操作；我们只是要求它在编译时评估逻辑表达式。

### 定义 2

命题 𝑎 ∨ 𝑏（析取）当 𝑎 或 𝑏 *至少有一个* 为真时为真。

![](img/index-116_1.png)

例如，命题“我想要牛奶或糖”只有当“我想要牛奶”和“我想要糖”这两个命题中至少有一个为真时才为真。这也被称为包含性“或”。

这种“或”的定义可能与我们日常使用的方式有些反直觉。当我们说“我喜欢牛奶或糖”时，通常意味着两者之一，而不是两者都选。这被称为排他性“或”。

**表 2-2.** 逻辑“或”

| a | b | a ∨ b |
| :---: | :---: | :---: |
| ⊤ | ⊤ | ⊤ |
| ⊤ | ⊥ | ⊤ |
| ⊥ | ⊤ | ⊤ |
| ⊥ | ⊥ | ⊥ |

在 Dafny 中，我们可以用以下代码表示：

```dafny
method Disjunction()
ensures 1 + 2 == 3 || 1 * 2 == 3
{}
```

注意 Dafny 不会返回错误，因为 `true || false` 为真。

### 定义 3

命题 𝑎 的**否定**是命题 ¬𝑎，它与 𝑎 的真值相反。

否定连接词只是交换了命题的真假性。

否定任何命题最简单的方法是在其前面加上“并非……”。例如，“我喜欢牛奶”的否定是“并非我喜欢牛奶”，或者简单地说“我不喜欢牛奶”。

![](img/index-117_1.png)

**表 2-3.** 逻辑否定

| a | ¬ a |
| :---: | :---: |
| ⊤ | ⊥ |
| ⊥ | ⊤ |

在 Dafny 中，我们可以用以下代码表示：

```dafny
method Negation()
ensures ! (1 * 2 == 3)
{}
```

### 定义 4

命题 𝑎 和 𝑏 的**蕴含**定义为命题“如果 𝑎 则 𝑏”，或用符号表示为 𝑎 → 𝑏。

它表示当 𝑎 为真时，𝑏 也为真的真值情况。

**表 2-4.** 逻辑蕴含

| a | b | a → b |
| :---: | :---: | :---: |
| ⊤ | ⊤ | ⊤ |
| ⊤ | ⊥ | ⊥ |
| ⊥ | ⊤ | ⊤ |
| ⊥ | ⊥ | ⊤ |

理解蕴含的另一种方式是将其视为一种 *义务*；𝑎 → 𝑏 是一个承诺：如果 𝑎 发生，那么 𝑏 也会发生。例如，对于 𝑎：“今天是你的生日”和 𝑏：“我带来了蛋糕”，那么 𝑎 → 𝑏 表示承诺“如果今天是你的生日，那么我带来了蛋糕”。

此外，对于这个蕴含的真值，有四种不同的情况需要考虑：

1.  “今天是你的生日，我带来了蛋糕。” 承诺被遵守，因此蕴含为真。
2.  “今天是你的生日，但我没有带来蛋糕。” 承诺未被遵守，因此蕴含为假。
3.  “今天不是你的生日，我带来了蛋糕。” 承诺被遵守了吗？更好的问题是：承诺被违背了吗？承诺所基于的条件，即命题“今天是你的生日”，并未满足，因此我们说承诺未被违背。蕴含为真。
4.  “今天不是你的生日，我没有带来蛋糕。” 同样，义务条件未满足，因此义务未被违反。蕴含为真。

这种蕴含的定义可能与我们日常使用的方式有些反直觉。当我们说“如果下雨，那么地面是湿的”时，我们通常既指“如果地面是湿的，那么下雨了”，也指“如果下雨，那么地面是湿的。”这被称为逻辑等价，记作 𝑎 ↔︎ 𝑏，或简写为 𝑎 iff 𝑏。

在 Dafny 中，蕴含关系可以表示如下：

```dafny
method Imp1()
ensures 1 + 2 == 3 ==> 2 + 2 == 4
{}
```

# 第 2 章 逻辑

```
method Imp2() // 不出所料，Dafny 无法证明这一点
ensures 1 + 2 == 3 ==> 2 + 2 == 5
```

![](img/index-119_1.png)

```
method Imp3()
ensures 1 + 2 == 4 ==> 2 + 2 == 4
```

```
method Imp4()
ensures 1 + 2 == 4 ==> 2 + 2 == 5
```

**定义 5** 语句 `a` 和 `b` 的 **等价** 是语句“a 当且仅当 b”。当 `a` 和 `b` 具有相同真值时，语句 `a ↔︎ b` 为真。

**表 2-5. 逻辑等价**

| `a` | `b` | `a ↔︎ b` |
| :---: | :---: | :---: |
| ⊤ | ⊤ | ⊤ |
| ⊤ | ⊥ | ⊥ |
| ⊥ | ⊤ | ⊥ |
| ⊥ | ⊥ | ⊤ |

在 Dafny 中，等价关系可以表示如下：

```
method Equiv1()
ensures 1 + 1 == 2 <==> 2 + 2 == 4
```

```
method Equiv2() // 不出所料，Dafny 无法证明这一点
ensures 1 + 1 == 2 <==> 2 + 2 == 5
```

![](img/index-120_1.png)

![](img/index-120_2.png)

![](img/index-120_3.png)

```
method Equiv3() // 不出所料，Dafny 无法证明这一点
ensures 1 + 1 == 3 <==> 2 + 2 == 4
```

```
method Equiv4()
ensures 1 + 1 == 3 <==> 2 + 2 == 5
```

**练习 1** 对于以下程序，Dafny 会返回什么？如果我们将 5 改为 3 呢？

```
method Conj()
ensures 1 + 2 == 5 && 2 + 2 == 4
```

**练习 2** 对于以下程序，Dafny 会返回什么？将 5 改为 3 会对结果产生影响吗？

```
method Disj()
ensures 1 + 2 == 5 || 2 + 2 == 4
```

**练习 3** 对于以下程序，Dafny 会返回什么？如果我们将 2 改为 3 呢？

![](img/index-121_1.png)

![](img/index-121_2.png)

```
method NotEqual()
ensures !(1 + 1 == 2)
```

**练习 4** 对于以下程序，Dafny 会返回什么？如果我们将 4 改为 3 呢？随后，如果我们将 5 改为 6 呢？

```
method Impl()
ensures 1 + 2 == 4 ==> 2 + 5 == 7
```

## 2.2. 谓词逻辑与量词

在本节中，我们将通过引入一些概念来扩展命题逻辑，使其更加强大。

**定义 6** 一个 **谓词** 是一个包含一个或多个变量的句子，通过从一个值集合中为每个变量具体化（赋值）一个值，该句子成为一个表达式。

我们用大写字母表示谓词，并在括号内注明它们所依赖的变量（参数）。例如，`P(x)`, `Q(x, y, z)`。

谓词逻辑（一阶逻辑）通过引入 **谓词** 和 **量词** 来扩展命题逻辑：

1. 谓词 `P(x)` 接收输入 `x` 并输出真 (⊤) 或假 (⊥)。
2. 两个量词：∀（全称量词）和 ∃（存在量词）。

谓词的一个例子是 `P(x)`: “x 是有机食品”，其中 `P(salad) = ⊤`，但 `P(stone) = ⊥`，因为石头不是有机食品。

全称量词表示该谓词对于 `x` 的 **所有** 可能输入都为真：`∀x, P(x)`。或者，存在量词表示该谓词对于 `x` 的 **至少一个** 输入为真：`∃x, P(x)`。

将谓词与全称量词结合的一个例子是 `P(x)`: “x 是哺乳动物”。那么 `∀x, P(x)` 对于所有人集合中的所有 `x` 都为真。

再举一个例子，我们可以设置 `P(x)`: “x 懂数学” 和 `∃x, P(x)` 来表达至少存在一个懂数学的人。

这些量词的否定定义如下：

1. `¬ (∀x, P(x)) ↔︎ ∃x, ¬ P(x)`
2. `¬(∃x, P(x)) ↔︎ ∀x, ¬ P(x)`

在一阶逻辑中，谓词充当函数，接收输入并产生输出。在应用特定值之前，谓词不能为真或假。然而，量词 `∀` 和 `∃` 通过确定真值来“封闭”一个谓词，无需应用具体值。

可以定义一个 **元谓词**，它充当作用于谓词的函数。

例如，我们可以让 `Γ(P)` 定义语句“存在一个人 x 使得 `P(x)` 为真”。`Γ(P)` 的真值在输入具体谓词 `P` 之前无法确定。但可以通过构造一个句子（例如 `∀P, Γ(P)`）来通过 `P` 对其进行量化。在英语中，这个句子翻译为“对于任何谓词（性质）`P`，都存在一个满足该谓词的人。”这些元谓词属于二阶逻辑，因为它们对一阶谓词进行量化。类似地，可以定义三阶、四阶乃至 n 阶谓词。

因此，**高阶逻辑**将量词扩展到谓词。例如，二阶逻辑对集合进行量化。三阶逻辑对集合的集合（族）进行量化，依此类推。这种在逻辑系统层级中的“垂直”攀升带来了能力，但也付出了代价。

命题逻辑（零阶）是完全可判定的。2 谓词逻辑（一阶）是不可判定的，并且根据哥德尔的不完备性定理，3 人们必须在完备性和一致性之间做出选择。但至少仍然存在一种算法可以确定给定的证明是否有效。对于二阶（或更高阶）逻辑，这一特性也丧失了——人们必须在完备性、一致性以及用于检测证明的算法之间做出选择。

在实践中，二阶谓词并不常用，而高阶谓词几乎是不必要的。为了展示一个二阶谓词的例子，我们考虑数学家朱塞佩·皮亚诺（1858–1932）关于自然数的公理。

1 由于无限制的量化会导致不一致性，类型论试图避免这种情况。
2 这意味着存在一种判定算法，对于任何表达式，它总能返回正确的值（真或假），而不是无限运行或产生错误的值。
3 更多细节请参考附录 A。

![](img/index-124_1.png)

**定义 7** **皮亚诺公理**是对自然数的一种形式化。

总共有九条公理，但我们只列出其中几条：

• `0 ∈ ℕ`，即 0 是一个自然数。
• `∀x ∈ ℕ, S(x) ∈ ℕ`，即对于每个自然数 `x`，`S(x)` 是一个自然数（后继函数）。
• `∀x ∈ ℕ, x = x`，即对于每个自然数 `x`，`x = x`（相等是自反的）。

第九条公理是归纳公理，我们将在[第 7 章](https://doi.org/10.1007/978-1-4842-7978-6_7)中详细讨论。

所有这些公理都是一阶逻辑的表达式。但归纳公理是个例外，它用二阶逻辑表示，因为它对谓词进行量化。这些基本公理可以进一步扩展，加入算术运算，如加法和乘法。

以下是自然数自反性的一个证明示例：

```
method NatReflexivity()
ensures forall n : nat :: n == n
```

`forall` 关键字引入了量化，而 `n : nat` 部分表明 `n` 是一个自然数（类型为 `nat`）。

如果你尝试运行这个示例，可能会注意到它产生了一个关于“触发器”的警告。请忽略这些警告，我们稍后在讨论谓词时会详细介绍它们。

![](img/index-125_1.png)

![](img/index-125_2.png)

![](img/index-125_3.png)

![](img/index-125_4.png)

**练习 5** 对于以下程序，Dafny 会返回什么？

```
method WeirdNatReflexivity()
ensures forall n : nat :: n == n + 1
```

**练习 6** 对于以下程序，Dafny 会返回什么？

```
method NotThatWeirdNatReflexivity()
ensures forall n : nat :: !(n == n + 1)
```

**练习 7** 对于以下程序，Dafny 会返回什么？

```
method NatEleven()
ensures exists n : nat :: n == 11
```

# 练习 8

以下程序证明了什么？

```dafny
method InterestingFact(n : nat)
ensures forall x :: x + 1 == 2 <==> x == 1
{}
```

# 第 1 章 我们的第一个程序

Dafny 是一种命令式编程语言，能够通过前置条件、后置条件和不变式对软件进行验证。该语言由 Rustan Leino 设计，自 2009 年起由微软开发，广泛应用于学术界和工业界，并经常出现在软件验证竞赛中。

作为一种编程语言，Dafny 与 C、C++ 和 Java 等“命令式”家族或范式的语言共享许多特性，例如函数和过程（方法）、变量、类型、循环、条件表达式、数组、数字等。同时，它也借鉴了“函数式”家族语言的概念，如代数数据结构、模式匹配和递归。

除了这些概念，Dafny 还可以作为自动定理证明器使用。然而，这种自动化并非完美无缺——有时需要辅助它才能证明某个特定定理。例如，Dafny 并不总能判断某个循环会终止，因此我们需要提示它该循环确实会终止。我们将在后续章节中详细讨论这一点。

本章将介绍如何在你的机器上配置和安装 Dafny 编程语言。为此，我们将使用 VS Code（Visual Studio Code）——一个允许我们编写代码和运行程序的编辑器。它并非唯一支持 Dafny 的编辑器，但我们发现它特别易于安装和使用。

© Boro Sitnikovski 2022

B. Sitnikovski，《使用 Dafny 语言介绍软件验证》，
[`doi.org/10.1007/978-1-4842-7978-6_1`](https://doi.org/10.1007/978-1-4842-7978-6_1#DOI)

![](img/index-127_1.jpg)

你可以通过官方网站下载并安装 VS Code：
[`code.visualstudio.com`](https://code.visualstudio.com)，根据你的计算机选择正确的平台。如果一切顺利，你应该会看到如图 1-1 所示的界面。

***图 1-1.** VS Code 初始界面*

接下来，要安装 Dafny，请导航至菜单“查看 ➤ 命令面板”，然后选择“安装扩展”。搜索“Dafny”并选择安装。

安装完成后，请务必重启 VS Code 应用程序。

当你再次启动时，安装将继续进行。

![](img/index-128_1.jpg)

***图 1-2.** Dafny 扩展*

请注意，Dafny 需要 .NET Core 运行时；如果你的系统尚未安装，它会提示你先安装它。

一旦 Dafny 安装完成，我们就可以开始编写第一个程序了。为此，请创建一个名为“test.dfy”的文件，将其保存在任意位置，并输入以下内容：

```dafny
method Main() {
  print "Hello, World!\n";
}
```

如果当你用 VS Code 打开该文件并按 F5 键后，得到的结果与图 1-3 相同，那么恭喜你！我们刚刚运行了第一个程序。

![](img/index-129_1.png)

***图 1-3.** 第一个程序*

示例代码定义了一个名为 `Main` 的方法，然后使用 `print` 语句向屏幕输出内容。与其他编程语言类似，Dafny 会自动执行（在运行时）`Main` 方法中的所有代码。

但“Hello World”程序很无聊，对吧？让我们稍微修改一下示例，以展示 Dafny 的全部威力：

```dafny
method Main()
ensures 3 * 2 == 6
{
  print "Hello, World!\n";
}
```

我们在 `Main` 的声明与其主体之间添加了语句 `ensures 3 * 2 == 6`；这部分被称为**规范**区域。如果我们再次按 F5 键，Dafny 会愉快地运行该程序；也就是说，Dafny 证明了 3 · 2 = 6。

然而，现在让我们尝试以下代码：

```dafny
method Main()
ensures 3 * 2 == 7
{
  print "Hello, World!\n";
}
```

如果我们尝试运行这个程序，Dafny 会（在编译时）报错，错误信息如下：

```
/Users/boro/Desktop/test.dfy(3,0): Error: A postcondition might not hold on this return path.
```

就好像 Dafny 内置了某种数学知识一样！

这里需要区分编译时和运行时。如果一个程序编译成功，即 Dafny 成功证明了我们所要求的一切，那么它将继续在运行时执行代码。`print` 语句发生在运行时，而 `ensures` 语句发生在编译时。

我们已经介绍过形式系统。通过这个例子，我们可以看到 Dafny 至少整合了*两个*形式系统：1. 数学逻辑（在编译时层面）

2\. 程序求值（在运行时层面）

我们将在接下来的章节中深入探讨这些内容。

![](img/index-131_1.png)

## 练习 1

对于以下程序，Dafny 会返回什么结果？

如果我们将 4 改为 3，结果会怎样？随后，如果我们将 `Example` 改为 `Main`，结果又会怎样？

```dafny
method Example()
ensures 1 + 2 == 4
{
  print "Hello, World!\n";
}
```

![](img/index-132_1.png)

# 附录 A 哥德尔定理

希尔伯特纲领是由数学家大卫·希尔伯特在二十世纪初提出的。该纲领的主要目标是为所有数学建立基础，即在一个单一的形式系统中定义所有数学。换句话说，该纲领试图寻找一个形式系统，从中可以推导出关于数学的***所有***可能的真理。在本附录中，我们将展示为解决这一纲领而发现的数学答案。

### 定义 1

***哥德尔编号*** 是一个函数，它为形式系统中的每个符号或合式公式分配一个自然数。

***表 A-1.** 哥德尔编号示例*

| ***符号*** | ***编号*** |
| :--- | :--- |
| *0* | *1* |
| *1* | *2* |
| *S* | *3* |
| *=* | *4* |
| *+* | *…* |
| *…* | *…* |

© Boro Sitnikovski 2022

B. Sitnikovski, *Introducing Software Verification with Dafny Language*,
[`doi.org/10.1007/978-1-4842-7978-6`](https://doi.org/10.1007/978-1-4842-7978-6#DOI)

![](img/index-133_1.png)

例如，在皮亚诺公理中，使用定义 1，我们可以在对象层面表达自指表达式。这样，系统获得了额外的表达能力；也就是说，在某种程度上，形式系统通过能够引用自身的符号和公式而变得“意识到”自身。

考虑表 A-1（其中 𝑆 是后继函数），以下成立，这是系统内部关于系统本身的一个公式：1

1 = 𝑆(0) ≡ (2, 4, 3, 1) ≡ (𝑆(𝑆(0)), 𝑆(𝑆(𝑆(𝑆(0)))), 𝑆(𝑆(𝑆(0))), 𝑆(0)) 如前所述，系统获得了更强的表达能力，但正是这种能力导致了不完备性定理。现在让我们考虑以下两个陈述：

1\. 雪是白色的。

2\. 雪有四个字母。

第一个陈述是正确的，而第二个是错误的。雪本身并没有四个字母（事实上，它连一个字母都没有），但“雪”这个词有四个字母。这种关于引用的区别在哥德尔不完备性定理的证明中至关重要。

### 定义 2

对于变量 *𝑥* 出现的表达式 ***P***，其***对角化*** ***D***( *𝑃*( *𝑥*)*)* 是将变量 *𝑥* 替换为带引号的整个表达式。*

*1 这里使用了元组，虽然在皮亚诺算术中未定义，但它们可以通过其他方式编码。例如，(2, 4, 3, 1) 可以用数字 22 ·34 ·53 ·71 = 283500 来表示。存在一种算法可以从给定数字中提取质因数，从而从 283500 得到 (2, 4, 3, 1)。

![](img/index-134_1.png)

例如，对于表达式 𝑃 (𝑥) *=* Boro 正在阅读 x，其对角化将是 𝐷(𝑃 (𝑥)) = Boro 正在阅读 *“* Boro 正在阅读 𝑥”。

这使得表达自指陈述成为可能；考虑以下陈述：

1\. 𝑃 (𝑥) *–* Boro 正在阅读 x 的对角化

2\. 𝑄(𝑥) *–* Boro 正在阅读“Boro 正在阅读 x 的对角化”的对角化

第二个陈述表达了 Boro 正在阅读第一个陈述的对角化，即 ***Q***(𝑥) *=* 𝐷(𝑃 (𝑥))。但第一个陈述的对角化就是第二个陈述，即 ***D***(𝑃 (𝑥)) *=* 𝑄(𝑥)。事实上，第二个陈述指向了自身。

### 定义 3

一个形式系统 ***F*** 是

# 附录 A 哥德尔定理

• **不完备的**，如果存在为真但无法在 `F` 中被证明为真的陈述

• **完备的**，如果所有在 `F` 中为真的陈述都能被证明

• **不一致的**，如果在 `F` 中存在一个矛盾的定理

• **一致的**，如果在 `F` 中没有矛盾的定理

借助哥德尔编号，陈述“此陈述在 `F` 中不可证明”可以在系统 `F` 自身中表示，其中“此”这个词可以通过指向同一陈述的对角化概念来表示。因此，给定的陈述要么为真，要么为假。如果它为真，那么它在 `F` 中不可证明，所以这个真理无法在 `F` 中被证明。或者，如果它为假，那么它在 `F` 中可证明，但假的东西是无法被证明的。因此，**该系统是不完备的**，因为其中有些真理无法被证明。

![](img/index-135_1.png)

![](img/index-135_2.png)

**定义 4** 一个形式系统 `F` 包含一些无法在 `F` 中被证明的陈述。

同样，哥德尔编号可以表示陈述“此陈述在 `F` 中为假”，其中对角化可以通过指向同一陈述来表示“此”这个词。如果该陈述为假，则它为真，因此它既不为真也不为假。**该系统是不一致的**。

**定义 5** 一个形式系统 `F` 无法在 `F` 中证明自身是一致的。

由此可知，不存在既完备又一致的形式系统 2。也就是说，没有系统能包含所有可能的真理，因为一个给定的系统无法证明关于其自身结构的某些真理。库尔特·哥德尔用哥德尔不完备性定理证明了这一点，从而回答了希尔伯特纲领。

总的来说，重点通常在于数学的哪些部分可以被形式化为特定的形式系统，而不是寻找一个可以形式化所有数学的理论。关于数学形式化和真实性的历史概述见 [1, 6]，其中指出“推理模式无法永远被捍卫，在某个时刻，信仰会接管一切。”然而，尽管不完美，数学系统仍然是实用的工具。

2 哥德尔定理只影响那些允许表达自然数算术的系统；这个前提条件的原因是定理本身依赖于哥德尔编号，而哥德尔编号又依赖于自然数算术。更具体地说，哥德尔定理影响那些所有原始递归函数都可表示的系统。

## 结论

在本书中，我们介绍了能够证明软件正确性的数学工具和模型。我们还介绍了 `Dafny` 作为实现软件验证的一个示例工具。我们学习了数学逻辑、如何表示计算、证明、规约（前置条件、后置条件、不变式），以及如何构建一个形式系统。

我们完成了一系列练习，并成功证明了某些特定算法的一些性质。了解这些概念以及如何使用它们是非常有用的。即使你可能不会每天都用到它们，学习它们所获得的技能本身也会提升你的批判性思维能力。不变式、前置条件和后置条件都是有用的工具，例如，在使用调试器解决程序中的错误时。以不变式进行推理并反复检查假设，是程序员最重要的特征之一。

除了验证基本算法外，还有一种方法可以通过将已验证的方法导出到标准编程语言（如 `C#`）来在其基础上添加 I/O 功能——这会使应用程序更加实用。`Dafny` 已经支持代码导出，我们鼓励读者进一步研究这一功能。

© Boro Sitnikovski 2022

B. Sitnikovski, *使用 Dafny 语言进行软件验证入门*,

[`doi.org/10.1007/978-1-4842-7978-6`](https://doi.org/10.1007/978-1-4842-7978-6#DOI)

验证带来的一个挑战是准确定义形式化的软件规范。我们应该选择什么样的规范，才能有信心地说我们的软件是正确的？首先，软件正确又意味着什么？此外，由于当今大多数软件开发都是迭代且快速的，这并不总是容易做到的，因为提供规范是一项耗时的任务。

最后要指出的一点是与数学的联系，几乎所有内容都涉及通过使用形式系统来简化数学表达式。

## 参考文献

[1] 侯世达（Douglas R. Hofstadter）。《哥德尔、埃舍尔、巴赫：集异璧之大成》。第 13 卷。纽约：Basic Books 出版社，1979 年。

[2] 韦勒曼（Daniel J. Velleman）。《如何证明它：结构化方法》。剑桥大学出版社，2019 年。

[3] 霍尔（Charles Antony Richard Hoare）。“计算机编程的公理化基础”。《ACM 通讯》第 12 卷，第 10 期，1969 年。

[4] 莱诺（K. Rustan M. Leino）。“`Dafny`：一种用于功能正确性的自动程序验证器”。载于《逻辑编程人工智能与推理国际会议》，第 348–370 页。Springer 出版社，柏林，海德堡，2010 年。

[5] 德莫拉（Leonardo De Moura）与尼古拉·比约内尔（Nikolaj Bjørner）。“`Z3` 教程”。微软公司，美国新墨西哥州阿尔伯克基，技术报告，2012 年。

[6] 纳尔逊（Edward Nelson）。“数学与信仰”。网址：[`math.princeton.edu/~nelson/papers.html`](http://math.princeton.edu/~nelson/papers.html)，2002 年。

[7] 西特尼科夫斯基（Boro Sitnikovski）。“用 Haskell 实现霍尔逻辑的教程”。arXiv 预印本 arXiv:2101.11320，2021 年。

© Boro Sitnikovski 2022

B. Sitnikovski, *使用 Dafny 语言进行软件验证入门*,

[`doi.org/10.1007/978-1-4842-7978-6`](https://doi.org/10.1007/978-1-4842-7978-6#DOI)

[8] 赫伯特（Luke Herbert）、K. Rustan M. Leino 与何塞·夸雷斯马（Jose Quaresma）。“使用 `Dafny`，一种自动程序验证器”。载于《LASER 软件工程暑期学校》，第 156–181 页。Springer 出版社，柏林，海德堡，2011 年。

[9] 哈尔莫斯（Paul Halmos）。《朴素集合论》。Courier Dover Publications 出版社，1960 年。

[10] 斯穆里安（Raymond M. Smullyan）。《哥德尔谜题集：谜题、悖论与证明》。Courier Corporation 出版社，2013 年。

[11] 巴克（Ralph Back）、吉姆·格伦迪（Jim Grundy）与约阿基姆·冯·赖特（Joakim Von Wright）。“结构化演算证明”。《计算的形式化方面》第 9 卷，第 5–6 期，1997 年。

[12] 皮尔斯（Benjamin C. Pierce）、阿瑟·阿泽维多·德·阿莫林（Arthur Azevedo de Amorim）、克里斯·卡辛吉诺（Chris Casinghino）、马可·加博尔迪（Marco Gaboardi）、迈克尔·格林伯格（Michael Greenberg）、卡塔林·赫里楚（Catalin Hriţcu）、维尔赫姆·舍贝里（Vilhelm Sjöberg）与布伦特·约尔吉（Brent Yorgey）。“逻辑基础”。电子教科书，2018 年。

[13] 麦卡锡（John McCarthy）。“符号表达式的递归函数及其机器计算，第一部分”。《ACM 通讯》第 3 卷，第 4 期，1960 年。

[14] 西特尼科夫斯基（Boro Sitnikovski）。《使用 Idris 的依赖类型温和入门》。Leanpub/Amazon KDP 出版社，2018 年。

## 索引

```
A
方法，21
条件语句，22
代数，89，90
数学定义，23
代数数据类型，45，46
多重返回，24
算法，19
与函数对比，22
数组，70，71
谓词与引理，25，26
断言，20
变量与断言，20，21
赋值规则，
约束编程，65
霍尔逻辑，63
逆否规则，116

B

D
巴科斯-诺尔范式，31
二叉树，31
Dafny，1
作为自动定理
有界循环，29
证明器，1
约束变量，47
编译时错误，5
扩展，2

C
第一个程序，4
CalculateProduct，90，91，107
形式系统，5
笛卡尔积，40
安装，2
计算
Main 方法，4
算法，19
共享特性与概念
函数，22
与语言，1
循环，26
规范（另见
有界与
规范）
无界，29
VS Code，1
幂与幂
德摩根律，116
尾，27–29
双波浪线规则，116

E
推理论证，48
不变量，68–70
环境，56

F, G

J, K
```

# L

## 形式化证明
53–55，98–100，110

## 形式化系统
### 引理
26
### `Dafny` 中的代码
113
### `ListMap` 函数
92，108

## 幻想规则
116

## 逻辑等价
12–14

## 证明数据类型
114

## 逻辑蕴含
10–12

## 实现规则
115，116

## 逻辑否定
10

## 逻辑规则
### BNF 语法
113
### 合取规则
57
### 自由变量
47
### 函数方法声明
23

# M

## 函数
42，88，104，105

## 手动证明
### 归纳
81–83

# H

## 数学论证
48

## 高阶逻辑
16

## 数学归纳
### 在 `Dafny` 中
79–81
### 定义
61

## 霍尔逻辑
### 定义
77
### 三元组示例
62
### 推理规则
62，63
### 加法递归定义
78
### 霍尔逻辑
56
### 数学性质
58，59，88
### 霍尔三元组
92，108

## 数学理论
### 集合论
#### 笛卡尔积
40
#### 归纳假设
79
#### 定义
37
#### 推理规则
48，62，63
#### 有限集合
38
#### 索引
#### 函数
42
#### 皮亚诺公理
17
#### 集合成员关系
38
#### 与全称量词
15
#### 有序集合
39
#### 谓词
25，26
#### 关系
41
#### 素数
97，98，110，111
#### 子集
40，41
#### 原始递归
29
#### 类型论
43–46
### `ProductToSeq`
#### 集合成员关系
38
#### 函数
91，107
### 元谓词
15

## 证明
### 肯定前件规则
51，100，112
### 通过真值表
49–51
### 否定后件
51
### 形式化
53–55
### `MultipleReturns`
24
### 推理论证
48
### 代入
47，48

# N

### 技巧
55
### 三列式
51

## 自然数
89

## 命题逻辑
### 等价
12–14

# O

### 蕴含
10–12
### 逻辑“与”
8
### `OddMethod`
86，102
### 逻辑“或”
9
### `OddNat`
86，102
### 否定
9，10
### 谓词与

# P

### 量词
14–16
### 语句研究
7
### 模式匹配
32，82
### `Python`
114
### 皮亚诺公理
17
### 在 `Python` 中构造与析构
### 后置条件
67
### 证明
114
### 幂函数
27
### `PowerMethod`
#### `RuleFantasy` 的实现
116
#### 方法
64，68–70
#### 前置条件
67
#### 谓词
15

# Q

### 量词
15，74
### 高阶
16
### 否定
15
### 元谓词
15
### 二阶逻辑
16
### 索引

# R

### 规范
#### 数组
70，71
#### 递归
81
#### 霍尔逻辑
##### 乘法
91，108
##### 定义
61
##### `TestOdd`
85，101
##### 三元组示例
62
##### `TestOddNat`
86
##### 特性
61
##### 递归函数
26–29，89，105
##### 不变量
68–70
##### 数组中的最大数
74，75
##### 前置条件与后置条件
67，68
##### 终止性
72–74
##### `Z3` 与 `Dafny`
65，66
##### 分离规则
116
##### 代入
47，48
##### 推理规则
83
##### `Sunday`
###### 在 `Dafny` 中，归纳
104
##### 罗素悖论
43
##### 形式化证明
87，103
##### `Switcheroo` 规则
116

# S

### `Sep` 规则
115

# T

### 演算
56，57
### 终止性
72–74
### 集合构造法
39
### 集合论
#### 笛卡尔积
40
#### 三列式证明
51
#### 定义
37
#### 树数据类型
96，109
#### 有限集合
38
#### 真值表
50–52
#### 函数
42
#### 元组
39
#### 集合成员关系
38
#### 类型构造子
44
#### 有序集合
39
#### 类型论
##### 代数数据类型
45，46
##### 定义
44
##### 类型构造子
44
##### 值构造子
44
#### 值构造子
44
#### 变量
20

# U

### 无界循环
29

# V, W, X, Y, Z

### `Visual Studio (VS) Code`
1