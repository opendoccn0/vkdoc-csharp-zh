# SimpleProgram 程序逐行解析

**表 2-1.** *SimpleProgram 程序逐行解析*

| 行号 | 描述 |
|-------------|-------------|
| 第 1 行 | 告诉编译器该程序使用了 `System` 命名空间中的类型。 |
| 第 3 行 | 声明一个名为 `Simple` 的新命名空间。<br>• 新命名空间从第 4 行的左花括号开始，到第 12 行的匹配右花括号结束。<br>• 在此区域内声明的任何类型都是该命名空间的成员。 |
| 第 5 行 | 声明一个名为 `App` 的新类类型。<br>• 在第 6 行和第 11 行的匹配花括号之间声明的任何成员都是构成该类的成员。 |
| 第 7 行 | 声明一个名为 `Main` 的方法作为 `App` 类的成员。<br>• 在此程序中，`Main` 是 `App` 类的唯一成员。<br>• `Main` 是一个特殊函数，编译器将其作为程序的入口点。 |
| 第 9 行 | 仅包含一条简单语句；此行构成了 `Main` 的方法体。<br>• 简单语句以分号结尾。<br>• 该语句使用了 `System` 命名空间中的 `Console` 类，将消息输出到屏幕窗口。<br>• 如果没有第 1 行的 `using` 语句，编译器将不知道去哪里查找 `Console` 类。 |

## 关于 SimpleProgram 的更多内容

C# 程序由一个或多个类型声明组成。本书大部分篇幅都在解释你可以在程序中创建和使用的不同类型。程序中的类型可以按任意顺序声明。在 `SimpleProgram` 示例中，只声明了类类型。

*命名空间*是一组与名称关联的类型声明。`SimpleProgram` 创建了一个名为 `Simple` 的新命名空间，并使用了一个名为 `System` 的预定义命名空间。

要编译该程序，可以使用 Visual Studio 或命令行编译器。要使用命令行编译器，请执行以下命令：

```
csc SimpleProgram.cs
```

在此命令中，`csc` 是命令行编译器的名称，`SimpleProgram.cs` 是源文件的名称。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 标识符和关键字

*标识符*是用于命名变量、方法、参数以及后续将介绍的其他许多编程构造的字符串。

你可以将有意义的单词连接成一个描述性名称，并使用大小写字母来创建自解释的标识符（例如 `CardDeck`、`PlayersHand`、`FirstName`、`SocSecurityNum`）。标识符中不同位置允许或禁止某些字符。这些规则如图 2-2 所示。

• 字母和下划线字符（`a` 到 `z`、`A` 到 `Z` 以及 `_`）可以在任何位置。
• 数字不允许出现在第一个位置，但可以在其他任何位置。
• `@` 字符允许出现在标识符的第一个位置，但不能出现在其他任何位置。尽管允许使用 `@` 字符，但一般不鼓励使用。

**图 2-2.** *标识符中允许的字符*

标识符区分大小写。例如，变量名 `myVar` 和 `MyVar` 是不同的标识符。然而，通常不建议使用仅在某些字母的大小写上不同的标识符。

例如，在以下代码片段中，变量声明都是有效的，并且声明了不同的整数变量。但使用如此相似的名称会使编码更容易出错，调试更加困难。日后调试你代码的人会很不高兴。

```
// Valid syntactically, but don't do this!
int totalCycleCount;
int TotalCycleCount;
int TotalcycleCount;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 命名约定

*C# 语言规范*建议在创建标识符时使用某些大小写约定。表 2-2 描述并总结了建议的大小写准则。


对于大多数标识符，应使用帕斯卡命名风格。在这种风格中，组成标识符的每个单词首字母大写——例如，`FirstName`和`LastName`。

**表 2-2.** *推荐的标识符命名风格*

| 风格名称 | 描述 | 推荐用途 | 示例 |
|------------|-------------|-----------------|----------|
| 帕斯卡命名风格 | 标识符中的每个单词首字母大写。 | 用于大多数标识符。 | `CardDeck`， `DealersHand` |
| 驼峰命名风格 | 标识符中除第一个单词外的每个单词首字母大写。 | 用于参数和局部变量。 | `totalCycleCount`， `randomSeedParam` |
| 大写风格 | 标识符全部由大写字母组成。 | 仅用于缩写。 | `IO`， `DMA`， `XML` |

## 关键字

*关键字*是用于定义 C#语言的字符串标记。表 2-3 给出了 C#关键字的完整列表。

关于关键字需要了解的一些重要事项如下：

- 关键字不能用作变量名或任何其他形式的标识符，除非以`@`字符作为前缀。
- 所有 C#关键字完全由小写字母组成。不过，.NET 类型名称使用帕斯卡命名风格。

**表 2-3.** *C#关键字*

`abstract` `const` `extern` `int` `out` `short` `typeof` `as` `continue` `false` `interface` `override` `sizeof` `uint` `base` `decimal` `finally` `internal` `params` `stackalloc` `ulong` `bool` `default` `fixed` `is` `private` `static` `unchecked` `break` `delegate` `float` `lock` `protected` `string` `unsafe` `byte` `do` `for` `long` `public` `struct` `ushort` `case` `double` `foreach` `namespace` `readonly` `switch` `using` `catch` `else` `goto` `new` `ref` `this` `virtual` `char` `enum` `if` `null` `return` `throw` `void` `checked` `event` `implicit` `object` `sbyte` `true` `volatile` `class` `explicit` `in` `operator` `sealed` `try` `while`

## `Main`：程序的入口点

每个 C#程序必须有一个包含名为`Main`的方法（函数）的类。在前面展示的`SimpleProgram`程序中，它是在名为`App`的类中声明的。

- 每个 C#程序执行的起点是`Main`中的第一条指令。
- 名称`Main` *必须大写*。
- `Main`的最简单形式如下：

```csharp
static void Main()
{
    Statements
}
```

## 空白

*空白*在程序中指的是没有可见输出字符的字符。
源代码中的空白会被编译器忽略，但程序员用它来使代码更清晰、更易于阅读。一些空白字符包括：

- 空格
- 制表符
- 换行
- 回车

例如，尽管下面两个代码片段外观不同，但编译器对它们的处理完全相同：

```csharp
// Nicely formatted
Main()
{
    Console.WriteLine("Hi, there!");
}

// Just concatenated
Main(){Console.WriteLine("Hi, there!");}
```

## 语句

C#中的语句与 C 和 C++中的语句非常相似。本节将介绍语句的一般形式；具体的语句形式将在第 9 章中介绍。

### 简单语句

*语句*是描述类型或指示程序执行操作的源代码指令。

- *简单语句*以分号终止。

例如，下面的代码是两个简单语句的序列。第一个语句定义了一个名为`var1`的变量并将其初始化为 5。第二个语句将变量`var1`的值打印到屏幕上。

```csharp
int var1 = 5;
System.Console.WriteLine("The value of var1 is {0}", var1);
```

### 代码块

*代码块*是由一对匹配的大括号括起来的零个或多个语句的序列；它作为一个单一的语法语句。

你可以通过将前面示例中的两个语句用匹配的大括号括起来来创建一个代码块，如下所示：

```csharp
{
    int var1 = 5;
    System.Console.WriteLine("The value of var1 is {0}", var1);
}
```

关于代码块需要了解的一些重要事项如下：

根据注意事项和示例，以下是给定英文文本的中文翻译：


-   只要语法要求使用语句，而你需要执行的操作不止一条简单语句时，就可以使用块。
-   某些程序结构**必须**使用块。在这些结构中，不能使用简单语句代替块。
-   虽然简单语句以分号结尾，但块*后面不跟*分号。（实际上，编译器*允许*加——但这并不是好的编码风格。）

```
{
↓ 终止分号          终止分号 int var2 = 5; ↓
System.Console.WriteLine("The value of var1 is {0}", var1);
}
↑ 无终止分号
```

