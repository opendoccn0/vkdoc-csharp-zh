# define MediumVersion    // 正确（#和 define 之间有空格）
```

```
#define PremiumVersion /* all bells & whistles */   // 错误：不允许使用分隔注释
```

```
#define BudgetVersion    // Stripped-down version   // 正确：行尾注释
```

预处理器指令列于表 22-1 中。

**表 22-1.** 预处理器指令

| 指令 | 含义概述 |
|-----------|---------------------|
| `#define` *标识符* | 定义一个编译符号。 |
| `#undef` *标识符* | 取消定义一个编译符号。 |
| `#if` *表达式* | 如果表达式为 true，则编译后续部分。 |
| `#elif` *表达式* | 如果表达式为 true，则编译后续部分。 |
| `#else` | 如果之前的`#if`或`#elif`表达式为 false，则编译后续部分。 |
| `#endif` | 标记`#if`结构的结束。 |
| `#region` *名称* | 标记代码区域的开始。对编译没有影响。 |
| `#endregion` *名称* | 标记代码区域的结束。对编译没有影响。 |
| `#warning` *消息* | 显示编译时警告消息。 |
| `#error` *消息* | 显示编译时错误消息。 |
| `#line` *指示符* | 更改编译器消息中显示的行号。 |
| `#pragma` *文本* | 指定有关程序上下文的信息。 |

## `#define`和`#undef`指令

*编译符号*是一个只有两种可能状态的标识符：要么是*已定义*，要么是*未定义*。编译符号具有以下特性：

- 可以是除`true`或`false`之外的任何标识符。这包括 C#关键字以及 C#代码中声明的标识符——这些都可以。
- 没有值。与 C 和 C++不同，它不代表字符串。

如表 22-1 所示：

- `#define`指令声明一个编译符号。
- `#undef`指令取消定义一个编译符号。

```
#define PremiumVersion
#define EconomyVersion
...
#undef PremiumVersion
```

`#define`和`#undef`指令只能在源文件的顶部使用，即在任何 C#代码之前。一旦 C#代码开始，就不能再使用`#define`和`#undef`指令。

```
using System;          // C#代码的第一行
#define PremiumVersion // 错误
namespace Eagle
{
    #define PremiumVersion // 错误
    ...
}
```

编译符号的作用域仅限于单个源文件。重新定义一个已经定义的符号是完全没问题的——当然，前提是在任何 C#代码之前。

```
#define AValue
#define BValue
#define AValue   // 重新定义是允许的
```

## 条件编译

条件编译允许您标记一段源代码，根据特定编译符号是否被定义来决定是编译还是跳过。

有四个指令用于指定条件编译：

- `#if`
- `#else`
- `#elif`
- `#endif`

*条件*是一个返回`true`或`false`的简单表达式。

- 条件可以由单个编译符号组成，也可以由符号和运算符组成的表达式构成，如表 22-2 所总结。子表达式可以用括号分组。
- 字面量`true`和`false`也可以用在条件表达式中。


# 预处理器指令

## 在 `#if` 和 `#elif` 指令中使用的条件

| 条件类型 | 真 | 假 |
|----------------|------|-------|
| 标识符（使用 `#define` 定义） | 如果该符号已被定义 | 否则 |
| 表达式（使用运算符 `!`、`==`、`!=`、`&&`、`\|\|`） | 如果表达式求值为真 | 否则 |

以下是条件编译条件的示例。

```
#if !DemoVersion
...
#endif
```

```
#if (LeftHanded && OemVersion) || FullVersion
...
#endif
```

```
#if true // The following code segment will always be compiled.
...
#endif
```

## 条件编译结构

`#if` 和 `#endif` 指令是条件编译结构的匹配边界。只要有 `#if` 指令，就必须有与之匹配的 `#endif`。

图 22-1 展示了 `#if` 和 `#if...#else` 结构。

- 如果 `#if` 结构中的条件求值为真，则编译其后的代码段，否则跳过。
- 在 `#if...#else` 结构中，如果条件求值为真，则编译 `CodeSection1`，否则编译 `CodeSection2`。

**图 22-1.** *`#if` 和 `#else` 结构*

例如，以下代码演示了一个简单的 `#if...#else` 结构。如果定义了符号 `RightHanded`，则会编译 `#if` 和 `#else` 之间的代码，否则编译 `#else` 和 `#endif` 之间的代码。

```
#if RightHanded
// Code implementing right-handed functionality
...
#else
// Code implementing left-handed functionality
...
#endif
```

图 22-2 展示了 `#if...#elif` 和 `#if...#elif...#else` 结构。

- 在 `#if...#elif` 结构中，如果 `Cond1` 求值为真，则编译 `CodeSection1`，然后编译过程继续从 `#endif` 之后开始。
  - 否则，如果 `Cond2` 求值为真，则编译 `CodeSection2`，然后编译过程继续从 `#endif` 之后开始。
  - 如此继续，直到某个条件求值为真，或者所有条件都返回假。如果所有条件都为假，则结构中的任何代码段都不被编译，编译过程继续从 `#endif` 之后开始。
- `#if...#elif...#else` 结构的工作方式相同，只是如果没有条件为真，则编译 `#else` 之后的代码段，然后编译过程继续从 `#endif` 之后开始。

**图 22-2.** *`#elif` 结构*

以下代码演示了 `#if...#elif...#else` 结构。包含程序版本描述的字符串根据定义了哪个编译符号而被设置为不同的值。

```
#define DemoVersionWithoutTimeLimit
...
const int intExpireLength = 30;
string strVersionDesc = null;
int intExpireCount = 0;

#if DemoVersionWithTimeLimit
    intExpireCount = intExpireLength;
    strVersionDesc = "This version of Supergame Plus will expire in 30 days";
#elif DemoVersionWithoutTimeLimit
    strVersionDesc = "Demo Version of Supergame Plus";
#elif OEMVersion
    strVersionDesc = "Supergame Plus, distributed under license";
#else
    strVersionDesc = "The original Supergame Plus!!";
#endif

Console.WriteLine(strVersionDesc);
...
```

## 诊断指令

诊断指令生成程序员定义的编译时警告和错误消息。



以下是诊断指令的语法。这些消息是字符串，但请注意，与普通 C# 字符串不同，它们不需要用引号括起来。

`#warning` *消息*

`#error` *错误消息*

当编译器遇到诊断指令时，它会输出关联的消息。

诊断指令的消息会与编译器生成的警告和错误消息一起被编译器列出。

例如，以下代码展示了一个 `#error` 指令和一个 `#warning` 指令。

- `#error` 指令位于 `#if` 结构中，因此仅当 `#if` 指令中的条件满足时才会生成。
- `#warning` 指令用于提醒程序员稍后回来清理某段代码。

```
#define RightHanded
#define LeftHanded
#if RightHanded && LeftHanded
#error Can't build for both RightHanded and LeftHanded
#endif
#warning Remember to come back and clean up this code!
```

## 行号指令

行号指令可以完成几项任务，包括：

- 修改编译器警告和错误消息中报告的行号。
- 修改正在编译的源文件的文件名。
- 对交互式调试器隐藏一系列代码行。

`#line` 指令的语法如下。

`#line` *整数*     // 将下一行的行号设置为该整数值

`#line` "*文件名*" // 设置显示的文件名

`#line` default    // 恢复真实行号和文件名

`#line` hidden     // 对单步调试器隐藏后续代码

`#line`            // 停止对调试器隐藏

带整数参数的 `#line` 指令会使编译器将该数值视为下一行代码的行号。后续行将基于该行号继续编号。

- 要更改显示的文件名，请使用双引号内的文件名作为参数。双引号是必需的。
- 要恢复真实行号和文件名，请使用 `default` 作为参数。
- 要向交互式调试器的单步执行功能隐藏一段代码，请使用 `hidden` 作为参数。要停止隐藏，请使用不带参数的该指令。此功能目前主要用于 ASP.NET，用于隐藏编译器生成的代码。

以下代码展示了行号指令的示例。

```
#line 226
x = y + z; // 编译器现在认为这是第 226 行。
...
#line 330 "SourceFile.cs" // 更改报告的行号和文件名。
var1 = var2 + var3;
...
#line default // 恢复真实行号和文件名
```

## 区域指令

区域指令允许您标记并可选地命名一段代码。`#region` 指令

- 放在要标记的代码段上方一行
- 可以在该行后面跟一个可选的文本字符串，作为其名称
- 必须在代码中稍后的位置以 `#endregion` 指令结束

虽然编译器会忽略区域指令，但源代码工具可以使用它们。例如，Visual Studio 允许您轻松隐藏或显示区域。

作为示例，以下代码中有一个名为 Constructors 的区域，它包含了类 `MyClass` 的两个构造函数。在 Visual Studio 中，当您不想在代码中看到该区域时，可以将其折叠为一行；当需要处理它或添加另一个构造函数时，再将其展开。

```
#region Constructors
MyClass()
{ ... }
MyClass(string s)
{ ... }
#endregion
```

区域可以嵌套，如图 22-3 所示。

**图 22-3.** *嵌套区域*


# 第 22 章 —— 预处理器指令

## `#pragma warning` 指令

`#pragma warning` 指令允许你关闭警告消息，并重新打开它们。

- 要关闭警告消息，使用 `disable` 形式，后跟一个逗号分隔的要关闭的警告编号列表。
- 要重新打开警告消息，使用 `restore` 形式，后跟一个要重新打开的警告编号列表。

例如，以下代码关闭了两个警告消息：618 和 414。在代码的后文中，它重新打开了 618 的警告，但保持 414 的警告关闭。

要关闭的警告消息  
↓

```
#pragma warning disable 618, 414
```

... 在此代码段中，所列警告的消息已关闭。

```
#pragma warning restore 618
```

如果你使用任何一种形式但不带警告编号列表，则该命令将应用于所有警告。

例如，以下代码先关闭，然后恢复所有警告消息。

```
#pragma warning disable
```

... 在此代码段中，所有警告消息均已关闭。

```
#pragma warning restore
```

... 在此代码段中，所有警告消息均已重新打开。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 515 Monday, November 20, 2006 3:29 PM

# 第 23 章 —— 其他主题

## 杂项主题

在本章中，你将学习许多在使用 C# 时很重要但无法归入其他章节的其他主题。这些主题包括字符串处理、可为空类型、`Main` 方法、文档注释和嵌套类型。

### 字符串

0 和 1 适合内部计算，但对于人类可读的输入和输出，我们需要字符串。BCL 提供了许多使字符串处理变得简单的类。

C# 预定义类型 `string` 表示 .NET 类 `System.String`。关于字符串，需要了解的最重要的几点如下：

- 字符串是 Unicode 字符数组。
- 字符串是不可变的——它们不能被更改。

`string` 类型有许多有用的字符串操作成员。它们允许你确定字符串的长度、连接字符串、更改字符串的大小写以及许多其他有用的任务。表 23-1 列出了其中一些最有用的成员。

**表 23-1.** *`string` 类型的有用成员*

| 成员 | 类型 | 含义 |
|------|------|------|
| `Length` | 属性 | 返回 `string` 的长度 |
| `Concat` | 静态方法 | 返回一个由参数字符串连接而成的 `string` |
| `Contains` | 方法 | 返回一个 `bool` 值，指示参数是否为对象 `string` 的子字符串 |
| `Format` | 静态方法 | 返回一个格式化的 `string` |
| `Insert` | 方法 | 在对象 `string` 的特定位置插入一个 `string` |
| `Remove` | 方法 | 从对象 `string` 中移除一组字符 |
| `Replace` | 方法 | 替换对象 `string` 中的字符或 `string` |
| `SubString` | 方法 | 从对象 `string` 中检索子字符串 |
| `ToUpper` | 方法 | 返回对象 `string` 的一个副本，其中字母字符全部大写 |
| `ToLower` | 方法 | 返回对象 `string` 的一个副本，其中字母字符全部小写 |

表 23-1 中许多方法的名称听起来像是会改变 `string` 对象。实际上，它们并不会改变字符串，而是返回新的副本。对于字符串，任何“更改”都会分配一个新的不可变字符串。

[www.it-ebooks.info](http://www.it-ebooks.info/)

7230.book Page 517 Monday, November 20, 2006 3:29 PM

例如，以下代码声明并初始化了一个名为 `s` 的字符串。第一个 `WriteLine` 语句调用了 `s` 的 `ToUpper` 方法，该方法返回一个全部大写的字符串副本。最后一行打印出 `s` 的值，显示它未被改变。

```
string s = "Hi there.";
```

```
Console.WriteLine("{0}", s.ToUpper()); // Print uppercase copy.
Console.WriteLine("{0}", s); // String is unchanged.
```

此代码生成以下输出：

HI THERE.

Hi there.

## 使用 StringBuilder 类

`StringBuilder` 类生成可更改的字符串。

- `StringBuilder` 类是 BCL 的成员，位于 `System.Text` 命名空间中。
- `StringBuilder` 对象是一个 *可变* 的 Unicode 字符数组。

例如，以下代码声明并初始化了一个 `StringBuilder` 类型的字符串，并打印其值。第四行通过替换字符串的一部分来更改实际对象。现在，当你打印该字符串的值时，可以看到与 `string` 类型的对象不同，`StringBuilder` 对象实际上已被更改。

```
using System.Text;

StringBuilder sb = new StringBuilder("Hi there."); Console.WriteLine("{0}", sb); // Print string.

sb.Replace("Hi", "Hello"); // Replace a substring.

Console.WriteLine("{0}", sb); // Print changed string.
```

此代码生成以下输出：

Hi there.

Hello there.

当创建 `StringBuilder` 对象时，该类会分配一个比当前实际字符串长度更长的缓冲区。只要对字符串所做的更改能够容纳在缓冲区中，就不会分配新内存。如果对字符串的更改需要比缓冲区可用空间更多的空间，则会分配一个更大的新缓冲区，并将字符串复制到其中。与原始缓冲区一样，这个新缓冲区也有额外空间。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 其他主题

## 格式化数字字符串

在本文中，我一直使用 `WriteLine` 方法来显示值。每次我使用的都是简单的替换标记，即由花括号包围一个整数。然而，很多时候，你会希望以比普通数字更合适的格式来呈现文本字符串的输出。例如，你可能希望将值显示为货币，或显示为具有特定小数位数的定点值。这可以通过使用格式字符串来实现。

例如，以下代码包含两条语句，均打印出值 500。

```
Console.WriteLine("The value: {0}.", 500); // Print out number.
Console.WriteLine("The value: {0:C}.", 500); // Format as currency.
```

此代码生成以下输出：

The value: 500.

The value: $500.00.

两条语句的区别在于格式项包含了格式说明符形式的附加信息。格式说明符的语法由花括号内的三个字段组成：索引、对齐说明符和格式说明符。

语法如图 23-1 所示。

**图 23-1.** *格式项的语法*

格式项中的第一个元素是索引。现在你应该很清楚了，索引指定了格式字符串后面的列表中的哪个项应该被格式化。索引是必需的，列表项的编号从 0 开始。

### 对齐说明符

对齐说明符表示字段的*最小宽度*（以字符数为单位）。对齐说明符具有以下特征：

- 它是可选的，并用逗号与索引分隔。
- 它由一个正整数或负整数组成。
  - 该整数表示该字段要使用的最小字符数。
  - 符号表示右对齐或左对齐。正数指定右对齐；负数指定左对齐。

```
Index -- use 0th item in the list.
↓
Console.WriteLine("{0, 10}", 500);
↑
Alignment specifier -- right-align in a field of 10 characters.
```


## 例如，以下代码展示了两个格式项，用于格式化整型变量 `MyInt` 的值。第一个示例中，`MyInt` 的值显示为右对齐的十字符字符串。第二个示例中，它是左对齐的。格式项位于两个竖线之间，只是为了在输出中显示其每侧的边界。

```csharp
int MyInt = 500;

Console.WriteLine("|{0, 10}|", MyInt); // 右对齐
Console.WriteLine("|{0,-10}|", MyInt); // 左对齐
```

此代码生成以下输出，竖线之间有十个字符：

```
| 500|
|500 |
```

值的实际表示可能占用比对齐说明符指定更多或更少的字符：

- 如果表示占用的字符数少于对齐说明符指定的值，则剩余字符用空格填充。
- 如果表示占用的字符数多于指定值，则忽略对齐说明符，表示将占用所需数量的字符。

## 格式组件

格式组件指定数值表示应采用的形式。例如，应表示为货币、十进制格式、十六进制格式还是定点表示法？

格式组件包含两个部分，如图 23-2 所示：

- *格式说明符*是一个字母字符，来自九个内置字符格式集。字符可以是大写或小写。大小写对某些说明符有影响，但对其他说明符无影响。
- *精度说明符*是可选的，包含一位或两位数字。其实际含义取决于格式说明符。

**图 23-2.** *标准格式说明符字符串* 以下代码展示了格式字符串组件的语法示例。

索引 —— 使用列表中的第 0 项。

↓

```csharp
Console.WriteLine("{0:F4}", 12.345678);
```

↑

格式组件 —— 定点，四位小数。

以下代码展示了不同格式字符串的一些示例。

```csharp
double MyDouble = 12.345678;

Console.WriteLine("{0,-10:G} -- 常规", MyDouble);
Console.WriteLine("{0,-10} -- 默认，与常规相同", MyDouble);
Console.WriteLine("{0,-10:F4} -- 定点，4 位小数", MyDouble);
Console.WriteLine("{0,-10:C} -- 货币", MyDouble);
Console.WriteLine("{0,-10:E3} -- 科学计数法，3 位小数", MyDouble);
Console.WriteLine("{0,-10:x} -- 十六进制整数", 1194719);
```

此代码生成以下输出：

```
12.345678 -- 常规
12.345678 -- 默认，与常规相同
12.3457 -- 定点，4 位小数
$12.35 -- 货币
1.235E+001 -- 科学计数法，3 位小数
123adf -- 十六进制整数
```

## 标准数值格式说明符

Windows 控制面板中的“区域和语言选项”小程序可能会影响某些说明符的最终格式。例如，货币格式说明符将使用指定国家或地区的货币符号。

表 23-2 总结了九个标准数值格式说明符。第一列列出说明符名称，后跟说明符字符。如果说明符字符的大小写产生不同输出，则标记为*区分大小写*。

**表 23-2.** *标准数值格式说明符*

| 名称和字符 | 含义 |
|-----------|------|
| 货币 (C, c) | 将值格式化为货币格式，使用货币符号。精度说明符：小数位数。示例：`Console.WriteLine("{0:C}", 12.5);` 输出：`$12.50` |
| 十进制 (D, d) | 十进制数字字符串，必要时包含负号。只能用于整型。精度说明符：输出字符串中使用的最小位数。如果数字位数更少，则左侧用零填充。示例：`Console.WriteLine("{0:D4}", 12);` 输出：`0012` |


# 其他主题

## 标准数字格式说明符

**科学计数法**  
带有尾数和指数的科学记数法。指数前有字母 `E`。`E` 的大小写与说明符相同。  
区分大小写  
精度说明符：小数位数。  

示例：  
```
Console.WriteLine("{0 :e4}", 12.3456789);
```  
输出：`1.2346e+001`

**定点表示法**  
带有小数点的十进制数字字符串。在适当情况下也可包含负号。  
精度说明符：小数位数。  

示例：  
```
Console.WriteLine("{0 :F4}", 12.3456789);
```  
输出：`12.3457`

**常规表示法**  
根据数值采用紧凑的定点表示法或科学记数法。如果未列出任何说明符，这是默认格式。  
精度说明符：取决于数值。  

示例：  
```
Console.WriteLine("{0 :G4}", 12.3456789);
```  
输出：`12.35`

**数字表示法**  
类似于定点表示法，但从小数点开始向左每三位数字一组，组之间插入分隔符。  
精度说明符：小数位数。  

示例：  
```
Console.WriteLine("{0 :N2}", 12345678.54321);
```  
输出：`12,345,678.54`

**百分比表示法**  
表示百分比的字符串。数值乘以 100。  
精度说明符：小数位数。  

示例：  
```
Console.WriteLine("{0 :P2}", 0.1221897);
```  
输出：`12.22 %`

**往返表示法**  
选择的输出字符串能够确保：当该字符串通过 `Parse` 方法转换回数值时，结果与原值相同。  
精度说明符：忽略。  

示例：  
```
Console.WriteLine("{0 :R}", 1234.21897);
```  
输出：`1234.21897`

**十六进制表示法**  
十六进制数字字符串。十六进制数字 A–F 的大小写与说明符相同。  
区分大小写  
精度说明符：输出字符串中使用的最小数字位数。如果数字位数不足，将在左侧用 `0` 填充。  

示例：  
```
Console.WriteLine("{0 :x}", 180026);
```  
输出：`2bf3a`

## 将字符串解析为数据值

字符串是 Unicode 字符的数组。例如，字符串 `"25.873"` 包含六个字符，并*不是*一个数字。虽然它看起来像数字，但你不能对它执行算术运算。对两个字符串进行“相加”操作会得到它们的拼接结果。

- *解析*允许你获取表示某个值的字符串，并将其转换为实际的数值。
- 所有预定义的简单类型都有一个名为 `Parse` 的静态方法，它接受一个表示该类型的字符串值，并将其转换为该类型的实际值。

下面的语句展示了使用 `Parse` 方法的语法示例。注意 `Parse` 是静态的，因此需要通过目标类型的名称来调用它。

```
double d1 = double.Parse("25.873");
```
↑ ↑  
目标类型 待转换的字符串

下面的代码演示了将两个字符串解析为 `double` 类型的值，然后相加的示例。

```
static void Main()
{
    string s1 = "25.873";
    string s2 = "36.240";
    double d1 = double.Parse(s1);
    double d2 = double.Parse(s2);
    double total = d1 + d2;
    Console.WriteLine("Total: {0}", total);
}
```

这段代码产生以下输出：

```
Total: 62.113
```

如果字符串无法解析，系统会引发异常。还有另一个静态方法 `TryParse`，它会在字符串成功解析时返回 `true`，否则返回 `false`。如果解析失败，它不会引发异常。

> **注意** 关于 `Parse` 的一个常见误解是：由于它操作的是字符串，所以常被认为是 `string` 类的成员。但实际上并非如此。`Parse` 根本不是一个单一的方法，而是由*目标*类型实现的多个方法。

## 可空类型

在某些情况下（尤其是处理数据库时），你希望指示某个变量当前不包含有效值。对于引用类型，这很容易做到，只需将变量设置为 `null` 即可。然而，当你定义值类型的变量时，无论其内容是否具有任何有效含义，其内存都会被分配。

在这种情况下，你希望为该变量关联一个布尔指示器：当值有效时，指示器为 `true`；当值无效时，指示器为 `false`。

*可空类型*（C# 2.0 中新增）允许你创建一个可被标记为有效或无效的值类型变量，从而确保在使用变量之前它有效。常规的值类型称为*非可空类型*。

### 创建可空类型

可空类型总是基于另一个已声明的类型，该类型称为*基础类型*。

- 你可以从任何值类型（包括预定义的简单类型）创建可空类型。
- 你不能从引用类型或其他可空类型创建可空类型。
- 你不需要在代码中显式声明可空类型，而是声明一个*可空类型的变量*。编译器会使用泛型（稍后将介绍）隐式地为你创建可空类型。

要创建可空类型的变量，只需在变量声明中的基础类型名称末尾添加一个问号。不幸的是，这种语法看起来好像你对代码有很多疑问。

例如，下面的代码声明了一个可空 `int` 类型的变量。注意，后缀附加在*类型*名称上，而不是变量名上。

后缀  
↓  
```
int? MyNInt = 28;
```
↑  
可空类型的名称包含后缀。

通过这条声明语句，编译器既负责生成可空类型，也负责生成该类型的变量。图 23-3 显示了这种可空类型的结构。它包含以下内容：

- 一个基础类型的实例
- 几个重要的只读属性：
  - 属性 `HasValue` 的类型为 `bool`，指示该值是否有效。
  - 属性 `Value` 的类型与基础类型相同，返回变量的值（如果变量有效）。

你可以像下面这样显式使用这两个只读属性：

```
int? MyInt1 = 15;

if ( MyInt1.HasValue )
    Console.WriteLine("{0}", MyInt1.Value);
```

然而，更好的方法是使用简写形式，如下代码所示：

- 要检查可空类型是否有值，可以将其与 `null` 进行比较。
- 像任何变量一样，要获取其值，只需使用变量名即可。

```
if (MyInt1 != null)
    Console.WriteLine("{0}", MyInt1);
```

两段代码都产生以下输出：

```
15
```

读取可空类型的变量会返回其值。但是，你必须确保该变量不为 `null`。尝试读取 `null` 变量的值会引发异常。

你可以轻松地在可空类型及其对应的非可空类型之间进行转换。

- 非可空类型与其可空版本之间存在*隐式*转换，即无需强制转换。
- 可空类型与其非可空版本之间存在*显式*转换。

[www.it-ebooks.info](http://www.it-ebooks.info/)

```markdown
例如，以下代码行展示了两个方向的转换。第一行中，`int` 类型的字面量被隐式转换为 `int?` 类型的值，并用于初始化可空类型的变量。第二行中，该变量被显式转换为其非可空版本。

```
int? MyInt1 = 15; // 将 int 隐式转换为 int?
int RegInt = (int) MyInt1; // 将 int? 显式转换为 int
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 赋值给可空类型

可以给可空类型的变量赋以下三种值：

- 基础类型的值
- 相同可空类型的值
- 值 `null`

以下代码展示了这三种赋值类型的示例。

```
int? MyI1, MyI2, MyI3;

MyI1 = 28;           // 基础类型的值
MyI2 = MyI1;         // 可空类型的值
MyI3 = null;         // null

Console.WriteLine("MyI1: {0}, MyI2: {1}", MyI1, MyI2);
Console.WriteLine("MyI3 {0} null", MyI3 == null ? "is" : "is not");
```

此代码产生以下输出：

```
MyI1: 28, MyI2: 28
MyI3 is null
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 使用运算符和空合并运算符

标准的算术运算符和比较运算符已更新以支持可空类型。此外还有一个名为**空合并运算符**的新运算符，它允许在可空类型变量为 `null` 时向表达式返回一个值。

空合并运算符由两个连续的问号组成，并带有两个操作数：

- 第一个操作数是可空类型的变量。
- 第二个是相同基础类型的非可空值。
- 如果在运行时第一个操作数计算为 `null`，则返回第二个操作数作为运算结果。

空合并运算符

```
int? MyI4 = null;
Console.WriteLine("MyI4: {0}", MyI4 ?? -1);

MyI4 = 10;
Console.WriteLine("MyI4: {0}", MyI4 ?? -1);
```

此代码产生以下输出：

```
MyI4: -1
MyI4: 10
```

相等比较运算符 `==` 和 `!=` 有一个你需要了解的有趣特性。如果比较同一可空类型的两个值，且两者都是 `null`，则相等比较运算符会将它们视为相等。例如，以下代码中两个可空 `int` 都被设置为 `null`。相等比较运算符将声明它们相等。

```
int? I1 = null, I2 = null; // 两者都为 null
if (I1 == I2) // 运算符返回 true
    Console.WriteLine("Equal");
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 使用可空用户定义类型

到目前为止，您已经看到了预定义简单类型的可空形式。您也可以创建用户定义值类型的可空形式。这会带来一些使用简单类型时不会遇到的额外问题。

主要问题是如何访问被封装的基础类型的成员。可空类型不会直接公开基础类型的任何成员。例如，请查看以下代码及其在图 23-4 中的表示。该代码声明了一个名为 `MyStruct` 的结构体，包含两个公共字段。

- 由于结构体的字段是公共的，因此可以轻松地在结构体的任何实例中访问它们，如图中左侧所示。
- 然而，结构体的可空版本仅通过 `Value` 属性公开基础类型，并*不直接*公开其任何成员。尽管这些成员对结构体是公共的，但对可空类型却不是公共的，如图中右侧所示。

```
struct MyStruct // 声明一个结构体
{
    public int x; // 字段
    public int y; // 字段
    public MyStruct(int xVal, int yVal) // 构造函数
    {
        x = xVal;
        y = yVal;
    }
}

class Program
{
    static void Main()
    {
        MyStruct? MSNull = new MyStruct(5, 10);
        ...
    }
}
```

## 创建临时实例以初始化变量。

**图 23-4.** *结构体成员的可访问性与可空类型不同。*

## 第 23 章 ■ 其他主题

例如，以下代码使用了先前声明的结构体，并创建了结构体变量及其对应的可空类型变量。在第三行和第四行代码中，结构体变量的值被直接读取。在第五行和第六行中，必须通过可空类型的 `Value` 属性返回的值来读取。

```
MyStruct MSStruct = new MyStruct(6, 11); // 结构体变量
MyStruct? MSNull = new MyStruct(5, 10);  // 可空类型变量
结构体访问
↓
Console.WriteLine("MSStruct.x: {0}", MSStruct.x);
Console.WriteLine("MSStruct.y: {0}", MSStruct.y);
Console.WriteLine("MSNull.x: {0}", MSNull.Value.x);
Console.WriteLine("MSNull.y: {0}", MSNull.Value.y);
↑
可空类型访问
```

### Nullable<T>

可空类型是通过一个名为 `System.Nullable<T>` 的 .NET 类型实现的，该类型使用了 C# 的泛型特性。

C# 可空类型的问号语法只是创建 `Nullable<T>` 类型变量的快捷语法，其中 `T` 是基础类型。`Nullable<T>` 接受基础类型并将其嵌入到结构中，同时为该结构提供可空类型的属性、方法和构造函数。

你可以使用 `Nullable<T>` 的泛型语法，也可以使用 C# 的快捷语法。快捷语法更易于编写和理解，且更不容易出错。

以下代码使用 `Nullable<T>` 语法，结合前例中声明的结构体 `MyStruct`，创建了一个类型为 `Nullable<MyStruct>` 的变量 `MSNull`。

`Nullable<MyStruct> MSNull = new Nullable<MyStruct>();`

以下代码使用了问号语法，但在语义上等同于 `Nullable<T>` 语法。

`MyStruct? MSNull = new MyStruct();`

### Main 方法

每个 C# 程序都必须有一个入口点——一个必须命名为 `Main` 的方法。

在本书的示例代码中，我使用了不接收参数也不返回值的 `Main` 版本。不过，有四种形式的 `Main` 可以作为程序的入口点，它们是：

```
static void Main() {…}
static void Main( string[] args) {…}
static int Main() {…}
static int Main( string[] args) {…}
```

前两种形式在程序终止时不会向执行环境返回值。后两种形式返回一个 `int` 值。如果使用返回值，通常用于报告程序执行成功或失败，其中 `0` 通常表示成功。

第二种和第四种形式允许你在程序启动时从命令行向程序传递实际参数（也称为*参数*）。命令行参数可以有零个或多个，用空格或制表符分隔。每个参数都被程序解释为字符串，但你在命令行上不需要用引号将它们括起来。

例如，下面名为 `CommandLineArgs` 的程序接受命令行参数并打印出每个提供的参数。

```
class Program
{
    static void Main(string[] args)
    {
        foreach (string s in args)
            Console.WriteLine(s);
    }
}
```

以下命令行使用五个参数执行程序 `CommandLineArgs`。

`CommandLineArgs Jon Peter Beth Julia Tammi`

该代码产生以下输出：

```
Jon
Peter
Beth
Julia
Tammi
```

关于 `Main` 的其他重要事项如下：

- `Main` 必须始终声明为 `static`。
- `Main` 可以声明在类或结构体中。

一个程序只能包含四种可接受入口点形式之一的 `Main` 声明。但是，你声明其他名为 `Main` 的方法是合法的，只要它们不属于前述四种形式——不过这样做容易引起混淆。

#### Main 的可访问性

`Main` 可以声明为 `public` 或 `private`：

- 如果 `Main` 声明为 `private`，其他程序集无法访问它，只有执行环境可以启动该程序。
- 如果 `Main` 声明为 `public`，其他程序集可以调用它，从而启动该程序。

然而，无论 `Main` 的声明访问级别如何，也无论它所在的类或结构体的声明访问级别如何，执行环境*总是*可以访问 `Main`。

默认情况下，当 Visual Studio 创建项目时，它会创建一个程序大纲，其中 `Main` 隐式为 `private`。如果需要，你可以随时添加 `public` 修饰符。

### 文档注释

文档注释功能允许你以 XML 元素的形式包含程序文档。Visual Studio 甚至会协助你插入这些元素，并从源文件中读取它们，为你复制到单独的 XML 文件中。本节不涉及 XML 主题，而是介绍使用文档注释的整体流程。

图 23-5 概述了使用 XML 注释的过程。包括以下步骤：

- 你可以使用 Visual Studio 生成带有嵌入式 XML 的源文件。Visual Studio 的 IntelliSense 功能可以自动插入大部分重要的 XML 元素。
- Visual Studio 从源代码文件中读取 XML，并将 XML 代码复制到一个新文件中。
- 另一个称为文档生成器的程序可以读取 XML 文件并从中生成各种类型的文档文件。

**图 23-5.** *XML 注释过程*

早期版本的 Visual Studio .NET 包含一个生成基本文档文件的文档生成器。该生成器在 Visual Studio 2005 中被移除，并且未知未来版本的 Visual Studio 是否会重新添加该功能。不过，有许多免费和第三方的文档生成器可以出色地完成这项工作。你可以在互联网上轻松找到它们。

#### 插入文档注释

文档注释以三个连续的正斜杠开头：

- 前两个斜杠向编译器指示这是一个行尾注释，在程序解析时应被忽略。
- 第三个斜杠表示这是一个文档注释。

例如，在以下代码中，前四行显示了关于类声明的文档注释。它们使用了 `<summary>` XML 标签。在字段声明的上方有三行用于记录该字段——同样使用 `<summary>` 标签。

```xml
/// <summary>
/// 这是 MyClass 类，它执行以下出色的操作，使用以下算法。
/// ...除此之外，它还执行这些额外的出色操作。
/// </summary>
class MyClass // 类声明
{
    /// <summary>
    /// Field1 用于保存 ... 的值。
    /// </summary>
    public int Field1 = 10; // 字段声明
    ...
```

当你在语言特性（如类或类成员）的声明上方键入三个斜杠时，每个 XML 元素都会由 Visual Studio IntelliSense 功能自动插入。

例如，以下代码在 `MyClass` 类声明上方显示了两个斜杠。

```
//
class MyClass
{ ...
```

