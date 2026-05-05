# 关于技术审稿人

![images](img/9781430248606_unFigFM-02.jpg) ![Images](img/square.jpg) **托德·迈斯特**在 IT 行业从业超过 15 年。他曾担任超过 75 种图书的技术编辑，范围涵盖从 SQL Server 到 .NET Framework 的诸多领域。除了担任图书技术编辑外，他还是印第安纳州曼西市鲍尔州立大学的高级 IT 架构师。他与妻子金伯利及五个活泼的孩子居住在印第安纳州中部。

## 第 1 章

![images](img/3squ.jpg)


## 重新介绍 C#：深入审视我们熟知的这门语言

本章将讨论 C# 语言的基础知识。首先通过一个平方数生成器程序示例，解释 C# 程序的基本结构、C# 如何编译程序，然后讲解即时编译。你将学习 C# 语言的词法元素、不同类型（如值类型和引用类型）、变量、参数、语句，以及 `interface`、`enum` 和 `delegate` 类。

## 使用 C# 计算平方数

代码清单 1-1 展示了一个简单的程序，它计算给定数字的平方，并将平方数作为输出显示。

***代码清单 1-1.** 平方数程序*

```
using System;                                   /* 导入命名空间 */
namespace Ch01                                  /* 命名空间声明 */
{
    class Program                               /* 类声明 */
    {
        static void Main(string[] args)         /* 方法声明 */
        {
            PowerGenerator pg = new PowerGenerator();
            pg.ProcessPower();
        }                                       /* 方法声明结束 */
    }                                           /* 类声明结束 */

    public class PowerGenerator
    {
        const int limit = 3;                    /* 常量声明 */
        const string
                  original = "Original number",
                  square   = "Square number";
        public void ProcessPower()
        {
            Console.WriteLine("{0,16}{1,20}",
                    original, square);          /* 语句 */
            for (int i = 0; i <= limit; ++i)    /* 迭代语句 */
            {
                Console.Write("{0,10}{1,20}\n", i, Math.Pow(i, 2));
            }
        }
    }
}                                           /* 命名空间声明结束 */
```

C# 程序由语句组成，每条语句按顺序执行。在代码清单 1-1 中，`Math` 类的 `Pow` 方法处理数字的平方，`Console` 类的 `Write` 方法将处理后的平方数输出到控制台。当使用 C# 编译器 `csc.exe` 编译代码清单 1-1 并执行生成的可执行文件时，将产生以下输出：

```
Original number       Square number
       0                    0
       1                    1
       2                    4
       3                    9
```

代码清单 1-1 在命名空间 `Ch01` 内包含一个名为 *program* 的类。*命名空间* 用于组织类，而 *类* 用于组织一组函数成员，这些成员称为方法。*方法* 是在花括号 `{}` 内定义的语句块，例如类中的 `{语句列表}`，如下所示：

`static void Main( string[] args ){……}`

程序中使用了一个 `int` 字面量 `3` 和两个 `string` 字面量 `"Original number"` 和 `"Square number"` 来定义三个变量。在代码清单 1-1 中，使用迭代语句 `for` 来循环处理。在 `for` 循环中声明了一个局部变量 `i` 作为循环变量。下一节将探讨 C# 程序的编译过程。

## C# 程序的编译

C# 编译器将 C# 源代码编译成模块，最终转换为程序集。*程序集* 包含中间语言代码以及关于程序集的元数据信息。所有这些都发生在程序的编译时。图 1-1 展示了 C# 程序的编译过程。

![images](img/9781430248606_Fig01-01.jpg)

***图 1-1.** C# 程序的编译过程*

公共语言运行时 (CLR) 处理程序集。它加载程序集并将其转换为本机代码以执行程序集，如图 1-1 所示。

当 CLR 执行程序时，它会逐个方法地执行，并且在执行任何方法之前（除非该方法已经被 JIT 编译），JIT 编译器需要将其转换为本机代码。这里所说的编译器指的是 CLR 的即时编译器，它负责将中间语言代码编译为本机指令以供执行。CLR 从程序集中检索方法的相应元数据信息，提取该方法的中间语言代码，并在堆上分配一块内存，JIT 编译器会将即时编译后的本机代码存储在该内存中。下一节将探讨将中间语言代码转换为本机代码的即时编译过程。

### C# 程序的即时编译

图 1-1 显示，在运行时，作为 CLR 一部分的 JIT 编译器将中间语言代码编译为本机代码。让我们分析代码清单 1-1，看看方法的中间语言代码是如何转换为本机代码的。

1.    *第 1 步*：当 CLR 加载由代码清单 1-1 生成的程序集时，`Program` 类和 `PowerGenerator` 类的方法尚未被 JIT 编译器编译。在图 1-2 中，可以看到 `Program` 类的 `Main` 方法和 `PowerGenerator` 类的 `ProcessPower` 方法尚未被 JIT 编译，其状态显示为 `尚未 JIT 编译`。稍后，JIT 编译器将 `Main` 方法的中间语言代码转换为本机代码，方法描述表中 `Main` 方法的状态将显示存储在堆中的即时编译后地址。该地址的内容将包含 `Main` 方法的即时编译后本机代码。

2.    *第 2 步*：JIT 编译器尚未生成 `ProcessPower` 方法的本机代码，因为 `ProcessPower` 方法的状态仍显示为 `尚未 JIT 编译`，其 JIT 状态为 `无`，如图 1-2 所示。

![images](img/9781430248606_Fig01-02.jpg)

***图 1-2.** 代码清单 1-1 中程序集的即时编译过程*

3.    *第 3 步*：稍后，JIT 编译器将 `ProcessPower` 方法的中间语言代码转换为本机代码，本机代码存储在堆中。图 1-2 中 `ProcessPower` 方法的方法描述表显示了 `ProcessPower` 方法本机代码的地址。存储在堆中的本机代码内容（如图 1-2 所示）是通过以下命令提取的：

`!u -n 004c0050`
`!u -n 004c00e8`

![images](img/square.jpg) **注意：** 图 1-1 中显示的中间语言代码是使用 `ildasm.exe` 反编译得到的。在执行代码清单 1-1 生成的可执行文件时，使用 `windbg.exe` 探索了不同的运行时信息。关于 `ildasm.exe` 和 `windbg.exe` 工具的更多详细信息，请参阅第 15 章。图 1-2 中还使用了另一个调试命令，该命令同样在第 15 章中讨论。除了 `ildasm.exe` 和 `windbg.exe` 工具外，还使用了 .NET Reflector 工具来探索程序集的中间语言/C# 代码。



## 理解 C# 语言

本节探讨 C# 语言。你将学习标识符、关键字和字面量的语法和用法。你将了解 C# 中使用的不同类型，例如值类型和引用类型，如何声明变量，以及程序中可以使用多少种不同类型的变量。你还将学习 C# 中可以声明的不同类型的语句，最后，你将学习类、类的类型、构造函数、字段和方法。

### 标识符

*标识符*是应用程序中用于标识命名空间、类、方法、变量、委托、接口等的名称。图 1-3 演示了标识符的可能形式。

![images](img/9781430248606_Fig01-03.jpg)

***图 1-3.** 标识符声明的可能形式*

图 1-3 演示了用于定义标识符的字符和数字的可能组合。

> *   标识符由 Unicode 字符组成，或者可以以下划线字符 `(_)` 开头，后跟其他字符，例如 `_identifier` 或 `_iden77tifier`，或者 `\u005F\u005FIdentifier`（编译为 `__Identifier`）。
> *   标识符可以以 `@` 符号作为前缀，例如 `@int`（如清单 1-2 所示），这称为原义标识符。要将关键字用作标识符，需要在关键字前加上 `@` 前缀。
> *   Unicode 转义序列用于定义标识符，例如 “`cl\u0061ss`”，C# 编译器将 “`cl\u0061ss`” 编译为 class。

清单 1-2 展示了程序中标识符的使用。

***清单 1-2.** 标识符示例*

```
using System;

/* Ch01 is the identifier to name the namespace */
namespace Ch01
{
    /* Program is the identifier to name the class */
    class Program
    {
        /* Main is the identifier to name the method */
        static void Main(string[] args)
        {
            /* a and _a is the identifier to name the variable */
            int a = 10, _a = 20;
            /* Verbatim identifier - start with an @ prefix */
            int @int = 10;

            Console.WriteLine("{0}\t{1}\t{2}", a, _a, @int);
        }
    }
}
```

该程序将产生如下输出：

```
10      20      10
```

对清单 1-2 进行反编译得到的 IL 代码（使用 `ildasm.exe` 反编译）展示了变量名（如 `a`、`_a` 和 `@int`）是如何被 C# 编译器编译的：

```
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 4
    .locals init (
        [0] int32     a,         /* a compiled as a */
        [1] int32     _a,        /* _a compiled as _a */
        [2] int32    int)        /* @int compiled as int */
    /* Code removed */
}
```

IL 代码显示，变量 `a` 和 `_a` 按照 C# 源代码中的定义编译，而 `@int` 被编译为 `int`，C# 编译器从原义标识符中删除了 `@` 字符。

### 关键字

*关键字*是一系列字符，类似于标识符，但被 C# 编译器保留使用，除非以 `@` 字符作为前缀才能用作标识符。C# 语言支持使用 `@` 字符作为变量名的前缀，但这并不常见。清单 1-3 展示了方法中关键字的使用。

***清单 1-3.** 关键字示例*

```
static void Main(string[] args)
{
    int a = 100, @int = 100;            /* int is keyword and @int used as identifier */
    try {                               /* try is keyword */
        Console.Write(a / @int);
    }
    catch {
        throw;
    }                                   /* catch and throw is keyword */
}
```

在清单 1-3 中，`int` 关键字以 `@` 作为前缀，使得 `int` 成为标识符。对清单 1-3 进行反编译得到的 IL 代码（使用 `ildasm.exe` 反编译）展示了 C# 编译器如何编译关键字：

```
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 2
    .locals init (
        [0] int32    a,       /* Code removed */
        [1] int32    int)     /* @int translates as int */
    /* Code removed */
}
```

IL 代码显示，变量 `a` 按照 C# 源代码中的定义编译，而 `@int` 被编译为 `int`，C# 编译器从变量名中删除了 `@` 字符。表 1-1 列出了 C# 中可用的关键字。

![images](img/tab_1_1.jpg)

![images](img/tab_1_1a.jpg)

C# 除了表 1-1 中显示的关键字外，还有几个上下文关键字。下一节将讨论 C# 中的上下文关键字。

#### 上下文关键字

*上下文关键字*不是 C# 中的保留字，但用于在代码中提供特定含义。表 1-2 显示了 C# 中可用的上下文关键字列表。

![images](img/tab_1_2.jpg)

### 字面量

在 C# 中，*字面量*用于表示源代码中的值，或者字面量可以是嵌入源代码中的数据片段，例如：

```
string book    = "Expert C# 5.0";       /* "Expert C# 5.0" represents a string literal in source code */
int chapters   = 14;                    /* 14 is the int literal used for the chapters variable */
```

表 1-3 列出了 C# 语言中使用的六种字面量。

![images](img/tab_1_3.jpg)

#### 布尔字面量

C# 中可以使用两种布尔字面量值：

```
bool myBoolAsTrue    = true;
bool myBoolAsFalse   = false;
```

#### 整数字面量

整数字面量用于表示 `int`、`uint`、`long` 和 `ulong` 类型的值：

```
long one           = 30l;                /* long literal 30l with suffix l */
uint two           = 0x2u;               /* uint literal 0x2u in Hexadecimal format (starts with 0x) */
int three          = 3;                  /* int literal 3 */
ulong hundred      = 100;                /* ulong literal 100 which has more than one decimal digit */
```

图 1-4 演示了整数字面量的可能形式。

![images](img/9781430248606_Fig01-04.jpg)

***图 1-4.** 整数字面量声明的可能形式*

从图 1-4 可以看出，整数字面量可以是十进制整数字面量或十六进制整数字面量。下一节将讨论这些内容。

##### 十进制整数字面量

十进制整数字面量以一个或多个十进制数字（取决于将要存储的类型大小）开头，后跟一个整数类型后缀，例如 `7`、`77`、`77u`、`77l`。如图 1-4 所示，整数类型后缀在定义十进制整数字面量时是可选的。

##### 十六进制整数字面量

十六进制整数字面量以 `0x` 开头表示十六进制格式，后跟一个或多个（取决于将要使用的类型大小）十六进制数字，再后跟一个整数类型后缀，例如 `0x7`、`0x77`、`0x77l`。如图 1-4 所示，整数类型后缀在定义十六进制整数字面量时是可选的。


### 实数文本

*实数文本*用于表示 `float`、`double` 和 `decimal` 类型的值：

```csharp
double one          = 30.1;         /* double 文本 30.1 */
float two           = 30;           /* float 文本 30 */
double three        = 30.1e+1;      /* 带指数部分 e+1 的 double 文本，30.1e+1 */
double hundred      = 100.12E-1;    /* 带指数部分 E-1 的 double 文本，100.12E-1 */
```

实数文本的可能形式如图 图 1-5 所示。

![images](img/9781430248606_Fig01-05.jpg)

***图 1-5.** 实数文本声明的可能形式*

#### 字符文本

*字符文本*表示单个字符，由单引号内的一个字符组成：

`'一个字符'`

例如：

`'M'`
`'R'`

在声明包含反斜杠字符（`\`）的字符文本时，其后必须紧跟一个转义序列字符，如表 表 1-4 所示。

![images](img/tab_1_4.jpg)

例如：

```csharp
/* 声明一个 char 变量 */
char charLiteral;

/* 在多行中分配各种转义字符。
 * 每个转义字符将产生如上表所述的相应输出。 */

charLiteral = '\'';   /* \ 字符后跟 '     */
charLiteral = '\"';   /* \ 字符后跟 "     */
charLiteral = '\\';   /* \ 字符后跟 \     */
charLiteral = '\0';   /* \ 字符后跟 0     */
charLiteral = '\a';   /* \ 字符后跟 a     */
charLiteral = '\b';   /* \ 字符后跟 b     */
charLiteral = '\f';   /* \ 字符后跟 f     */
charLiteral = '\n';   /* \ 字符后跟 n     */
charLiteral = '\r';   /* \ 字符后跟 r     */
charLiteral = '\t';   /* \ 字符后跟 t     */
charLiteral = '\x4';  /* \ 字符后跟 x     */
charLiteral = '\v';   /* \ 字符后跟 v     */

/* 如果像下面这样声明字符文本，C# 编译器会报告编译时错误，因为 \ 后没有紧跟任何转义字符。 */

//char charLiteral = '\';
```

#### null 文本

在 C# 中，`null` 文本用于引用类型，不能用于值类型，除非该值类型用作 `nullable` 类型。代码清单 1-4 展示了 `null` 文本在程序中的使用。

***代码清单 1-4.** null 文本示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Book aBook            = null; /* 引用类型可以设置为 null 文本 */
            int chapters          = null; /* 值类型设置为 null 文本时将导致编译器错误 */
            Nullable<int> pages   = null; /* 当值类型为 Nullable 时，可以设置为 null */
        }
    }
    class Book { }
}
```

#### 字符串文本

`string` 文本用于表示源代码中的一系列字符。C# 编译器支持两种形式的 `string` 文本：常规字符串文本 和 逐字字符串文本。

`string` 文本在源代码中的使用方式如下：

```csharp
string address  = "零点，普罗米修斯";                    /* 常规字符串文本 */
string source   = @"J:\Book\ExpertC#2012\Ch01";    /* 带 @ 的逐字字符串文本 */
string bookName = @"C# 专家教程 5.0
：基于 .NET 4.5 框架"; /* 多行逐字字符串文本 */
string regularString    = "One\tTwo";              /* One       Two */
string verbatimString   = @"One\tTwo";             /* One\tTwo */
```

图 1-6 展示了 `string` 文本的可能形式。

![images](img/9781430248606_Fig01-06.jpg)

***图 1-6.** 字符串文本声明的可能形式*

图 1-6 说明，常规字符串文本的字符必须声明在双引号（`""`）内，并且在双引号括起的字符串文本内部，不能使用诸如 `"`（`U+0022` — `"` 的 Unicode 表示）、`\`（`U+005c` — `\` 的 Unicode 表示）或换行符（如回车 `CR` 或换行 `LF`）等字符。

在常规字符串文本中声明包含反斜杠字符的字符串文本时，反斜杠后必须紧跟 `'`、`"`、`\`、`0`、`a`、`b`、`f`、`n`、`r`、`t`、`x`、`v` 中的某一个字符，如表 表 1-4 所示。例如：

```csharp
/* 声明一个 string 变量 */
string stringLiteral;

/* 在多行中分配各种转义字符。
 * 每个转义字符将产生如表 1-4 所述的相应输出。 */

stringLiteral = "A String Literal with  \' "; /* \ 字符后跟 '        */
stringLiteral = "A String Literal with  \" "; /* \ 字符后跟 "        */
stringLiteral = "A String Literal with  \\ "; /* \ 字符后跟 \        */
stringLiteral = "A String Literal with  \0 "; /* \ 字符后跟 0        */
stringLiteral = "A String Literal with  \a "; /* \ 字符后跟 a        */
stringLiteral = "A String Literal with  \b "; /* \ 字符后跟 b        */
stringLiteral = "A String Literal with  \f "; /* \ 字符后跟 f        */
stringLiteral = "A String Literal with  \n "; /* \ 字符后跟 n        */
stringLiteral = "A String Literal with  \r "; /* \ 字符后跟 r        */
stringLiteral = "A String Literal with  \t "; /* \ 字符后跟 t        */
stringLiteral = "A String Literal with  \x4 ";/* \ 字符后跟 x        */
stringLiteral = "A String Literal with  \v "; /* \ 字符后跟 v        */

/* 如果像下面这样声明字符串文本，C# 编译器会报告编译时错误，因为 \ 后没有紧跟任何转义字符。 */

//stringLiteral = "A String Literal with \ ";   /* 编译器错误 */
```

### 注释

C#语言支持源代码中的注释，形式如下：

- *单行*：单行注释以`//`开头，后跟除换行符之外的字符。
- *多行*：多行注释以`/*`开头，以`*/`结尾。在`/*`和`*/`之间，包含的字符会被 C#编译器视为注释。

例如：

```csharp
int daysInStandardYear = 365;      // When the year is not a leap year.
int daysInLeapYear = 366;          /* When the year is
                                      * a leap year. */
```

C#编译器在将源代码编译为 IL 代码时会忽略源代码中的所有注释。例如，当 C#编译器编译以下程序时，它会消除程序中使用的注释，然后编译为 IL 代码：

```csharp
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int daysInStandardYear = 365;  // When the year is not a leap year.
            int daysInLeapYear = 366;      /* When the year is
                                              * a leap year. */
        }
    }
}
```

该程序的反编译（使用.NET Reflector 工具反编译）IL 代码如下：

```
.class private auto ansi beforefieldinit Program extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance
            void .ctor() cil managed
    {
        .maxstack 8
        L_0000: ldarg.0
        L_0001: call instance void [mscorlib]System.Object::.ctor()
        L_0006: ret
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 1
        .locals init (
            [0] int32 daysInStandardYear,
            [1] int32 daysInLeapYear)
        L_0000: nop
        L_0001: ldc.i4 0x16d
        L_0006: stloc.0
        L_0007: ldc.i4 0x16e
        L_000c: stloc.1
        L_000d: ret
    }
}
```

反编译的 IL 代码表明，C#在将源代码编译为 IL 代码时会消除其中使用的注释。

### 类型

在 C#中，类型分为两大类：值类型和引用类型。下文将依次讨论。

## 值类型

值类型的变量直接包含其值。清单 1-5 展示了值类型`int`(10)、`struct`(`Book`)和`enum`(`Planets`)的示例。清单 1-5 演示了如何在程序中确定值类型的使用。

***清单 1-5.** 值类型示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 10;                   /* int type */
            Book book = new Book();       /* struct type */
            Planets planets = Planets.Earth; /* enum type */
        }
    }

    struct Book { }             /* struct type declaration */
    enum Planets { Earth = 0 }  /* enum type declaration */
}
```

图 1-7 展示了可能的不同值类型。

![images](img/9781430248606_Fig01-07.jpg)

***图 1-7.** 值类型声明的可能形式*

图 1-7 表明，在 C#中值类型分为两大类，即`struct`和`enum`。`struct`类型进一步分为`simple`和`nullable`类型等。

##### 简单类型

表 1-5 至表 1-9 列出了不同的整型类型、范围及精度信息。

![images](img/tab_1_5.jpg)

![images](img/tab_1_6.jpg)

![images](img/tab_1_7.jpg)

![images](img/tab_1_8.jpg)

![images](img/tab_1_9.jpg)

##### 值类型的默认构造函数

*默认构造函数*是由公共无参实例构造函数隐式声明的值类型，用于设置该值类型的默认值。表 1-10 显示了不同值类型的默认值。

![images](img/tab_1_10.jpg)

## 引用类型

在 C#中，引用类型可以是`class`类型、`interface`类型、`array`类型或`delegate`类型。清单 1-6 展示了这些引用类型的使用。

***清单 1-6.** 引用类型示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            IBook book = new Book();    /* book is an instance of the Book */
        }
    }

    interface IBook { }

    class Book : IBook { }
}
```

图 1-8 展示了可能的不同引用类型。

![images](img/9781430248606_Fig01-08.jpg)

***图 1-8.** 引用类型声明的可能形式*

引用类型的值是该类型的实例，称为其*对象*。表 1-11 列出了图 1-8 中展示的不同引用类型。

![images](img/tab_1_11.jpg)


## this 关键字与引用类型

`this` 关键字是类中使用的一个特殊关键字，它是对类型当前实例的引用。由于静态成员不属于实例，因此 `this` 关键字不能用于类型的任何静态函数成员中。`this` 关键字可用于以下类成员：

> *   `实例构造函数`
> *   `实例方法`
> *   `属性和索引器的实例访问器`

清单 1-7 演示了 `this` 关键字的用法。

***清单 1-7. this 关键字使用示例***

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            AClass aClass = new AClass();
            Console.WriteLine(aClass.MethodA(10));
            Console.ReadLine();
        }
    }

    public class AClass
    {
        public int MethodA(int a) { return a * MethodB(); }
        public int MethodB() { return 10; }
    }
}
```

清单 1-7 产生的输出：

```
100
```

`AClass` 中 `MethodA` 的方法体可以改写为：

```
public int MethodA(int a)
{
    return a * this.MethodB();  /* this 引用运行时 AClass 的实例 */
}
```

在这个 `MethodA` 版本中，`this` 关键字用于访问 `MethodB`。`MethodB` 也是如此，但 `Program` 类的 `Main` 方法不能使用 `this` 关键字，因为它是 `Program` 类的静态成员。

在清单 1-7 中，并没有直接使用 `this` 关键字，因为 C# 编译器无需在源代码中显式写出它也能处理。我们来分析清单 1-7 反编译得到的 IL 代码：

```
.method public hidebysig instance int32 MethodA(int32 a) cil managed
{
    .maxstack 2
    .locals init (
        [0] int32 CS$1$0000)
    L_0000: nop
    L_0001: ldarg.1

    /* 指向 this 参数，其值由 CLR 传递，将在图 1-9 中详述。*/
    L_0002: ldarg.0

    L_0003: call instance int32 Ch01.AClass::MethodB()

    L_0008: mul
    L_0009: stloc.0
    L_000a: br.s L_000c
    L_000c: ldloc.0
    L_000d: ret
}
```

反编译的 IL 代码展示了 CLR 如何将 `this` 关键字的值作为方法调用的一部分传递。在 `L_0002` 处，`ldarg.0` IL 指令加载调用 `MethodA` 时传递的第一个参数的值。图 1-9 详细说明了 `this` 关键字的用法。

当 CLR 从 `Program` 类的 `Main` 方法调用 `MethodA`，以及从 `AClass` 的 `MethodA` 调用 `MethodB` 时（如清单 1-7 所示），CLR 会向该方法（属于该类型的实例）传递一个额外的参数，作为 `this` 参数的输入。在这种情况下，关键字 `this` 将引用该对象（在 `Main` 方法中实例化的 `AClass` 实例）。图 1-9 演示了 CLR 在调用 `MethodA` 和 `MethodB` 时如何为 `this` 参数传递值。

![images](img/9781430248606_Fig01-09.jpg)

***图 1-9. 运行时 this 关键字的用法***

图 1-9 显示，在 `MethodA` 和 `MethodB` 的方法状态描述表的 `PARAMETERS` 部分，存在一个额外的参数 `this`。当 CLR 从 `Main` 方法调用 `MethodA` 以及从 `MethodA` 调用 `MethodB` 时，这个额外参数会用 `AClass` 的实例填充。`this` 关键字仅在实例方法中可见。

最后，`this` 关键字还可用于：

> *   区分类成员与类中的局部变量或参数
> *   作为实际参数调用方法，如图 1-9 所示

![images](img/square.jpg) `dumpobj`：用于 `windbg.exe` 程序中的命令，用于探查存储在堆上的对象状态。

## 数组

*数组* 是存储数据集合的数据结构，允许通过简单的索引操作访问元素。C# 数组的一些特性如下：

> *   C# 数组是零索引的，即数组索引从零开始。
> *   所有数组元素必须是同一类型。
> *   数组元素可以是任何类型，包括数组类型。
> *   数组可以是单维数组或多维数组。
> *   数组类型是从抽象基类型 `System.Array` 派生的引用类型。

在 C# 中，数组可以是一维、多维、矩形、变长或关联数组。下一节将探讨这些数组类型。

### 一维数组

一维数组通过声明其元素类型后跟空方括号来定义，如下代码所示：

```
int[] arr1;
char[] characters             = { 'a', 'b', 'c' };
double[] arr3         = new double[5];

string[] arr4 = new string[]
{
    "Galactic Centre", "Great Rift", "Interstellar Dust"
};

Console.WriteLine(arr1.Length);         /* 编译时错误：未赋值的变量 */
Console.WriteLine(characters.Length);   /* 3 */
Console.WriteLine(arr3.GetLength(0));   /* 5 */
```

### 多维数组

多维数组可以是交错数组或矩形数组。交错数组持有对其他数组的引用：

```
double [][]      arr = new double [2][];
              arr[0] = new double [] {1.3, 2.4, 4.5, 6.6};
              arr[1] = new double [] {6.7, 1.1, 3.5};

Console.WriteLine(arr[0].Length);       /* 4 */
Console.WriteLine(arr[1].Length);       /* 3 */
Console.WriteLine(arr.Rank);            /* 1 (1 维) */
Console.WriteLine(arr.GetLength(0));    /* 2 */
Console.WriteLine(arr.GetLength(1));    /* 运行时错误：索引超出了数组的界限 */
```

矩形数组更紧凑，索引效率更高：

```
double [,] a         = new double[2, 3];
string[, ,] b        = new string[3, 2, 4];
double[,] arr        =
{
           { 1.3, 2.4, 4.5 },
           { 6.6, 1.2, 3.2 }
};
Console.WriteLine(arr.Length);         /* 6 */
Console.WriteLine(arr.Rank);           /* 2 (2 维) */
Console.WriteLine(arr.GetLength(0));   /* 2 */
Console.WriteLine(arr.GetLength(1));   /* 3 */
```

### 变长数组

交错数组或矩形数组在声明后长度固定。`System.Collections` 命名空间中的 `ArrayList` 类（详见第 11 章）提供了变长数组，如清单 1-8 所示。

***清单 1-8. 变长数组示例***

```
using System;
using System.Collections;

namespace Ch01
{
    class MainClass
    {
        static void Main(string[] args)
        {
            ArrayList al = new ArrayList();
            al.Add("C#");
            Console.WriteLine(al.Count);       /* 1 */
            Console.WriteLine(al[0]);          /* C# */
        }
    }
}
```

该程序将产生以下输出：

```
1
C#
```


##### 关联数组

如果数组是由 `System.Collections` 命名空间中的 `Hashtable` 类（详见第 11 章）创建的，则可以用字符串作为索引，如代码清单 1-9 所示。

**代码清单 1-9.** 关联数组示例

```csharp
using System;
using System.Collections;

namespace Ch01
{
    class MainClass
    {
        static void Main(string[] args)
        {
            Hashtable htArray   = new Hashtable();
            htArray["1"]        = "Milky way";
            htArray["2"]        = "Galaxy";
            Console.WriteLine(htArray.Count);        /* 2 */
            Console.WriteLine(htArray["1"]);         /* Milky way */
            Console.WriteLine(htArray["2"]);         /* Galaxy */
        }
    }
}
```

该程序将产生以下输出：

```text
2
Milky way
Galaxy
```

## 变量

在 C# 中，*变量*表示包含值的存储位置。变量类型决定了可以存储在变量中的值的类型。例如：

```csharp
/* 字符串类型变量 */
string bookName         = " Expert C# 5.0: with the .NET 4.5 Framework";
/* 整型变量 */
int publishedYear       = 2012;
```

C# 编译器保证存储在变量中的值始终是其定义的类型。

### 变量的默认值

所有类型实例都有一个默认值。表 1-12 展示了不同类型的默认值。

![images](img/tab_1_12.jpg)

代码清单 1-10 展示了 `default` 关键字的用法，该关键字用于返回类型的默认值。

**代码清单 1-10.** 不同类型默认值示例

```csharp
using System;

namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Book book   = default(Book);        /* null */
            int i       = default(int);         /* 0 */
            float f     = default(float);       /* 0.0 */
            char c      = default(char);        /* '\0' */
            bool b      = default(bool);        /* false */
            Planets p   = default(Planets);     /* Earth */
        }
    }

    class Book      { }           /* 引用类型 Book 声明 */
    enum Planets    { Earth=0 }   /* 枚举声明 */
}
```

代码清单 1-10 展示了如何使用 `default` 关键字为类型初始化默认值；你也可以在初始化时显式设置类型的默认值。

## 变量存储

C# 中使用两种变量存储：栈和堆。以下各节将分别讨论它们。

### 栈

栈用于存储局部变量、参数和其他信息。让我们看看 CLR 在执行 `Main` 方法时如何维护栈，如代码清单 1-11 所示。

**代码清单 1-11.** 栈和堆示例

```csharp
using System;

namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Converter converter = new Converter();
            converter.ConvertAndIncrease(10);
        }
    }

    public class Converter
    {
        public int ConvertAndIncrease(int baseValue)
        {
            int increaseFactor = 10;
            return baseValue + increaseFactor;
        }
    }
}
```

当 CLR 调用 `converter` 对象的 `ConvertAndIncrease` 方法时，它会分配一块内存来存储参数、局部变量等，这块内存称为该方法的栈。图 1-10 展示了 CLR 执行 `ConvertAndIncrease` 方法时 `Main` 方法的栈信息。

![images](img/9781430248606_Fig01-10.jpg)

**图 1-10.** Main 方法的栈状态

## 堆

C# 将引用类型的对象存储在堆中（即当你实例化一个引用类型的实例时，CLR 在堆中分配该实例，并返回该对象的引用）。当 CLR 执行代码清单 1-11 中的程序时，它会在堆上实例化一个 `Converter` 类的实例，并将该实例的引用传回 `Main` 方法的栈，如图 1-11 所示。

![images](img/9781430248606_Fig01-11.jpg)

**图 1-11.** 实例化引用类型时的堆状态

栈和堆的更多细节将在第 2 章中讨论。

## 变量类型

C# 定义了七类变量：`static` 变量、实例变量、数组元素、值参数、引用参数、输出参数以及局部或全局变量。以下各节将详细探讨这些变量。

### 静态变量

`static` 变量使用 `static` 关键字声明。它在包含该变量的类型的静态构造函数执行之前开始存在。`static` 变量的生命周期在关联的应用程序域消亡时结束。`static` 变量的初始值是其类型的默认值。代码清单 1-12 展示了程序中 `static` 变量的用法。

**代码清单 1-12.** 静态变量示例

```csharp
using System;

namespace Ch01
{
    class Program
    {
        public static int X = 100;             /* 静态变量 */

        static void Main(string[] args)
        {
            Console.Write("{0}\t", X);          /* 100 */
            Program.X = 200;                    /* 此更改全局生效 */
            Console.Write("{0}\t", X);          /* 200 */
            Show();
        }

        static void Show()
        {
            Console.Write("{0}\t", Program.X);  /* 200 */
        }
    }
}
```

该程序将产生以下输出：

```text
100     200     200
```

如果使用 `windbg.exe` 工具调试代码清单 1-12，你将看到 `static` 变量的作用域是类范围的。编译器不需要实例化包含类，例如，无需实例化 `Program` 类即可访问该类的 `X` 变量：

```text
0:000> !name2ee Ch01.exe Ch01.Program
Module:         00232e94
Assembly:       Ch01.exe
Token:          02000002
MethodTable:    00233760
EEClass:        00231264     /* 该地址用于探查静态类（如 Program）的细节 */
Name:           Ch01.Program
```

让我们使用程序的 `EEClass` 地址查看 `Program` 类的 `static` 变量的详细信息：

```text
0:000> !dumpclass 00231264
Class Name:                     Ch01.Program
mdToken:                        02000002
File:                           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch01\bin\Debug\Ch01.exe
Parent Class:                   55094f7c
Module:                         00232e94
Method Table:                   00233760
Vtable Slots:                   4
Total Method Slots:     6
Class Attributes:       100000  
Transparency:           Critical
NumInstanceFields:      0
NumStaticFields:        1
MT         Field    Offset Type          VT Attr    Value Name
5548cfc8   4000001  20     System.Int32  1  static  100   X
```

输出表明，访问类的 `static` 变量并不需要实例化该类。


### 实例变量

不使用 `static` 修饰符声明的字段称为*实例变量*。代码清单 1-13 展示了实例变量的示例。

**代码清单 1-13.** 实例变量示例

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            AClass anObject = new AClass();
            Console.ReadLine();
        }
    }
    public class AClass
    {
        public int X;
        public AClass()
        {
            Console.WriteLine("Initial value of the X :{0}", X);
            X = 100;
            Console.WriteLine("Updated value of the X :{0}", X);
            MethodA();
        }
        public void MethodA() { }
    }
}
```

该程序将生成以下输出：

```text
Initial value of the X :0
Updated value of the X :100
```

#### 类中的实例变量

类的实例变量在类的新实例被实例化时产生。此外，当没有任何对该实例的引用且该实例的析构函数（如果有）执行完毕后，它也将不再存在。

#### 结构中的实例变量

结构的实例变量与其所属的 `struct` 类型变量具有完全相同的生命周期。

### 数组元素

数组元素在数组实例创建时产生，并在没有任何对该数组实例的引用时消失：

```csharp
int[] myArray = new int[]{1,2,3,4,5};        /* An array of int  */
```

### 值参数

不使用 `ref` 或 `out` 修饰符声明的参数是*值参数*：

```csharp
MethodA(10,10);                          /* MethodA calls with 10,10 */
...
void MethodA( int a, int b){}            /* MethodA has two parameters a, b */
```

### 引用参数

使用 `ref` 修饰符声明的参数是*引用参数*：

```csharp
object myObject = new object();
ProcessObject(ref  myObject);
...
static void ProcessObject(ref object aObject)         {}
```

### 输出参数

使用 `out` 修饰符声明的参数是*输出参数*。代码清单 1-14 展示了输出参数的使用。

**代码清单 1-14.** 输出参数示例

```csharp
using System;

namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int x;
            WithOutInParameter(out x);
            Console.WriteLine(x);           /* 100 */
        }

        static void WithOutInParameter(out int a)
        { a = 100; }
    }
}
```

该程序将生成以下输出：

```text
100
```

### 局部变量

局部变量的声明方式如下：

```text
typeName variableName  = variable initializer or
var variableName       = variable initializer
```

它可以出现在代码块、`for` 语句、`switch` 语句、`using` 语句中。也可以出现在 `foreach` 语句或 `try` 语句的特定 `catch` 子句中：

```csharp
void MethodA()
{
        int a=10;              /* Example of the local variable */
}
```

代码清单 1-15 演示了局部变量的使用。

**代码清单 1-15.** 局部变量使用示例

```csharp
using System;
using System.IO;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            AClass aClass = new AClass();
            aClass.MethodA();
            Console.ReadLine();
        }
    }

    public class AClass
    {
        public void MethodA()
        {
            int a = 10;
            switch (a)
            {
                case 7:
                      Console.WriteLine("...");
                      break;
                case 10:
                       int b = 10;
                      Console.WriteLine(b);
                       break;
                default: Console.WriteLine("Default"); break;
            }
            for (int i = 0; i < 5; ++i) ;
            using (MemoryStream ms = new MemoryStream())
            {
                  ;       /*Doing nothing*/
            }
        }
    }
}
```

该程序将生成以下输出：

```text
10
```

#### 编译时的局部变量

当 C# 编译器将代码清单 1-15 所示的程序编译为 IL 时，它会为 `Program` 类的 `Main` 方法添加一个局部变量段，同样也会为 `AClass` 的 `MethodA` 方法添加局部变量段，如代码清单 1-16 和 代码清单 1-17 所示。

**代码清单 1-16.** 代码清单 1-15 中 Main 方法的反编译 IL 代码

```cil
.method private hidebysig static void Main(string[] args) cil managed
{
    .entrypoint
    .maxstack 1

    /* Local section of the MethodA which will hold all the local
     * variable used in the MethodA*/
    .locals init (
        [0] class         Ch01.AClass aClass)
    /* code removed */
}
```

**代码清单 1-17.** 代码清单 1-15 中 AClass 的 MethodA 方法的 IL 代码

```cil
.method public hidebysig instance void MethodA() cil managed
{
    .maxstack 2

    /* Local section of the MethodA which will hold all the local variable
     * used in the MethodA*/
    .locals init (
        [0] int32       a,
        [1] int32       b,
        [2] int32       i,
        [3] class       [mscorlib]System.IO.MemoryStream ms,
        [4] int32       CS$4$0000,
        [5] bool        CS$4$0001)
    /* Code removed */
}
```

代码清单 1-16 和 代码清单 1-17 表明，对于 `Program` 类的 `Main` 方法的 `.locals` 段，存在一个用于 `AClass` 实例的变量，而 `AClass` 的 `MethodA` 方法则有六个局部变量：

> *   变量 `a` 和 `b` 用于保存值 `10`。
> *   变量 `i` 在 `for` 语句中用作循环变量。该变量在 `for` 语句中声明，但 C# 编译器会将其存储在 `MethodA` 的局部变量段中。`ms` 变量也是如此，它在 `using` 语句中使用。
> *   在 `.locals` 段中，还有两个额外变量位于位置 `4` 和 `5`，即 `CS$4$0000` 和 `CS$4$0001`。`CS$4$0000` 变量用于存储 `switch` 块中 case 标签的值。例如，对于 case 标签值 7 或 10，C# 编译器会生成诸如 `ldc.i4.7` 的 IL 代码将 7 加载到 `CS$4$0000` 变量中，或者对于 case 标签值 10，IL 指令将为 `ldc.i4.s 10` 将值加载到 `CS$4$0000` 中。变量 `CS$4$0001` 用于存储条件 `i<5` 的结果（用于代码清单 1-15 中的语句）。

#### 运行时的局部变量

如果使用 `windbg.exe` 工具调试代码清单 1-15 的可执行文件，CLR 会将局部变量的值保存在 `MethodA` 栈的 `LOCALS` 段中，如图 1-12 所示。

![images](img/9781430248606_Fig01-12.jpg)

**图 1-12.** 方法中的局部变量

图 1-12 展示了在 `MethodA` 的栈中，CLR 将 `0x0000000a (10)` 存储在地址 `0x001af1d0`，将 `b` 存储在地址 `0x001af1cc`。地址 `0x001af1c8` 用于 `for` 语句中的 `i` 变量，`0x001af1b8` 用于 `MemoryStream` 类。地址 `0x001af1c4` 用于 `case` 变量，地址 `0x001af1c0` 用于存储 `for` 语句中条件 (`i<5`) 结果的 `bool` 值。


## 参数

在 `.NET` 中，*参数*用于将数据作为值或变量引用传递给方法。方法的参数从方法调用时指定的实参中获取实际值：

```
public class AClass
{
     public int MethodA(int a)  /* a 是 MethodA 的参数 */
    { return a * 10; }
}
```

如代码所示，`AClass` 的 `MethodA` 方法有一个参数 `a`，它从中获取值：

```
static void Main(string[] args)
{
    AClass aClass = new AClass();
    aClass.MethodA(10);         /* 10 是 MethodA 的实参 */
}
```

在方法的运行时中，CLR 会将该方法所用参数的所有值，以及 `this` 关键字的额外值，存储到方法栈的 `PARAMETERS` 区段中，如图 1-12 所示。

### 参数传递的类型

以下小节解释不同的参数传递类型：

> *   按值传递实参
> *   `ref` 修饰符
> *   `out` 修饰符
> *   按引用传递的含义
> *   `params` 修饰符
> *   可选参数
> *   命名实参

#### 按值传递实参

值参数用于输入参数传递。值参数对应于一个局部变量，该变量从传递给参数的实参中获取初始值。对值参数的修改不会影响传递给该参数的实参。清单 1-18 提供了一个参数传递的示例。

**清单 1-18. 按值传递实参**

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
/* 初始化为 100 */
            int x = 100;               
            Console.WriteLine("调用方法前 :\t{0}", x);

/* 作为值传递给 Increment 方法 */
            Increment(x);                  
            Console.WriteLine("调用方法后 :\t{0}", x);             
        }

/* a 是 MethodA 的参数 */
        static void Increment(int a)          
        {
            ++a;
            Console.WriteLine("递增后的值 :\t{0}",a);
        }
    }
}
```

该程序产生以下输出：

```
调用方法前  :    100
递增后的值  :    101
调用方法后  :    100
```

调用 `Increment` 方法时传递的是值类型；因此，在 `Increment` 方法中对参数 `a` 值的递增并不会更新 `Main` 方法中 `x` 的原始值。

#### Ref 修饰符

引用参数用于输入和输出参数传递，在方法执行期间，引用参数与实参变量表示相同的存储位置。引用参数使用 `ref` 修饰符声明。清单 1-19 中的示例展示了 `ref` 参数的使用。

**清单 1-19. Ref 参数示例**

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int x = 100;          /* 需要初始化 x */
            Console.WriteLine(x); /* 100 */
            Increment(ref x);     /* 传递 x 的位置 (0x052de8b4) */
            Console.WriteLine(x); /* 101 */
        }
        static void Increment(ref int a) /* a 指向与 Main 方法中的 x 相同的内存位置 (0x052de8b4) */
        { ++a; }
    }
}
```

该程序将产生以下输出：

```
100
101
```

#### Out 修饰符

输出参数用于输出参数传递。输出参数与引用参数类似，但不需要调用方提供的实参具有初始值。输出参数使用 `out` 修饰符声明。清单 1-20 提供了一个使用 `out` 修饰符的示例。

**清单 1-20. Out 修饰符示例**

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int x;                      /* 不需要初始化 x */
            SetInitialValue(out x);    
            Console.WriteLine(x);       /* 1 */
        }

        static void SetInitialValue(out int a)
        { a = 1; }
    }
}
```

该程序将产生以下输出：

```
1
```

#### 按引用传递的含义

当实参按引用传递给方法时，使用相同的存储位置来访问该变量。在清单 1-20 中，`x` 和 `a` 指向同一位置。

#### Params 修饰符

参数数组允许向方法传递可变数量的实参。参数数组使用 `params` 修饰符声明。方法的最后一个参数才能是参数数组，并且参数数组的类型必须是一维数组类型。清单 1-21 提供了一个使用 `params` 修饰符的示例。

**清单 1-21. Params 修饰符示例**

```
using System;
namespace Ch01
{
    class Program
    {
         static void Main(string[] args)
        {
            string[] planets = { "Jupiter", "\n", "Pallas" };
            Console.WriteLine("{0}", ConcatStrings(planets));
        }

         static string ConcatStrings(params string[] items)
        {
            string result = default(string);
            foreach (string item in items)
            {  result = string.Concat(result, item);  }
            return result;
        }
    }
}
```

该程序将产生以下输出：

```
Jupiter
Pallas
```

#### 可选参数

如果在参数的声明中指定了其默认值，则该参数可以成为可选参数，如清单 1-22 所示。

**清单 1-22. 可选参数示例**

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Show();                 /* 请指定消息 */
            Show("Message set");    /* 消息已设置 */
        }
        static void Show( string message="Please specify message")
        {
            Console.WriteLine(message);
        }
    }
}
```

该程序将产生以下输出：

```
请指定消息
Message set
```

#### 命名实参

命名实参用于通过名称而非位置来标识实参。清单 1-23 提供了一个命名实参的示例。

**清单 1-23. 命名实参示例**

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Add(a: 10, b: 10);         /* 20 */
            Add(10, b: 10);            /* 20 */
            //Add(a: 10, 10);          /* 编译时错误，位置参数 */
        }

        static void Add(int a, int b)
        {
            Console.WriteLine(a + b);
        }
    }
}
```

该程序将产生以下输出：

```
20
20
```

## 运算符的种类

运算符共有三种：

> *   **一元运算符**：一元运算符接受一个操作数，使用前缀表示法（如 `–x`）或后缀表示法（如 `x++`）。
> *   **二元运算符**：二元运算符接受两个操作数，且全部使用中缀表示法（如 `x - y`）。
> *   **三元运算符**：C# 中只有一个三元运算符 `?:`；它接受三个操作数，并使用中缀表示法（`condition? whenTrue: whenFalse`）。

表达式由操作数和运算符构成。表 1-13 总结了 C# 中使用的运算符，按优先级从高到低列出运算符类别。同一类别中的运算符具有相同的优先级。

![images](img/tab_1_13.jpg)

![images](img/tab_1_13a.jpg)

## 语句

程序的操作通过语句来表达。C# 支持多种语句，其中若干语句是用嵌入语句来定义的。**块**（block）允许在原本只能使用一条语句的上下文中编写多条语句。

一个块由用分隔符 (`;`) 分隔的一系列语句组成：

`{ 语句列表 }`

或者，

```
{
语句 ;
语句 ;
语句 ;
语句 ;
}
```

图 1-13 展示了 C# 中可能使用的各种语句。

![images](img/9781430248606_Fig01-13.jpg)

***图 1-13.** C# 中语句的可能形式*

以下各节将更详细地探讨标记语句、嵌入语句和声明语句。

### 标记语句

带有标记前缀的语句称为 `Label` 语句（标记语句）。标记语句可按如下方式声明：

`一个标识符后跟冒号，再跟一条或多条语句。`

它用在块中，而不是作为嵌入语句使用。`goto` 语句可以在块内部或跳出块来转移控制权，但绝不能跳入块内部。请看下面的示例：

```csharp
public void MethodA()
{
    int i = 0;
    while (++i < int.MaxValue)
    {
        if (i == int.MaxValue / 2)
            goto Display;        /* 当条件满足时，程序控制权将转移到标签 Display */
    }
    Display: Console.WriteLine(i);
}
```

`Display` 标签也可以写成：

```csharp
Display:
{
    Console.WriteLine("Labeled statement");
    Console.WriteLine(i);
    Console.WriteLine("End Labeled statement");
}
```

在 C# 代码中，`Label` 语句用于将程序控制权从一个地方转移到另一个地方。在 `MethodA` 的 IL 代码中，`Label` 语句被翻译为指令 `br`，如清单 1-24 所示。

***清单 1-24.** MethodA 反编译的 IL 代码*

```
.method public hidebysig instance void MethodA() cil managed
{
    .maxstack 2
    .locals init (
        [0] int32 i,
        [1] bool CS$4$0000)
    L_0000: nop
    L_0001: ldc.i4.0
    L_0002: stloc.0
    L_0003: br.s L_0018
    L_0005: nop
    L_0006: ldloc.0
    L_0007: ldc.i4 0x3fffffff
    L_000c: ceq
    L_000e: ldc.i4.0
    L_000f: ceq
    L_0011: stloc.1
    L_0012: ldloc.1
    L_0013: brtrue.s L_0017

    /* 程序控制权将转移到 L_0028 以执行 C# 中为 Display 标签定义的语句。
     * 它将跳过从 L_0017 到 L_0026 的语句执行，CLR 将执行从 L_0028 到 L_0052 的语句。*/
    L_0015: br.s L_0028

    L_0017: nop
    L_0018: ldloc.0
    L_0019: ldc.i4.1
    L_001a: add
    L_001b: dup
    L_001c: stloc.0
    L_001d: ldc.i4 0x7fffffff
    L_0022: clt
    L_0024: stloc.1
    L_0025: ldloc.1
    L_0026: brtrue.s L_0005

    /* Display 标签从此处开始，结束于 L_0045 */
    L_0028: nop
    L_0029: ldstr "Labeled statement"
    L_002e: call void [mscorlib]System.Console::WriteLine(string)
    L_0033: nop
    L_0034: ldloc.0
    L_0035: call void [mscorlib]System.Console::WriteLine(int32)
    L_003a: nop
    L_003b: ldstr "End Labeled statement"
    L_0040: call void [mscorlib]System.Console::WriteLine(string)
    L_0045: nop
    L_0046: nop
    L_0047: ldstr "Continue with the rest of the statements in the method"
    L_004c: call void [mscorlib]System.Console::WriteLine(string)
    L_0051: nop
    L_0052: ret
}
```

### 声明语句

**声明语句**用于声明局部变量（前面已讨论过）或常量。以下小节进一步解释常量声明。

#### 常量声明

在常量声明中，可以声明一个或多个常量。下面这行代码演示了一个常量变量 `book` 的声明：

```csharp
public const string book = "Expert C# 5.0";
```

### 嵌入语句

以下各节将探讨不同的嵌入语句，例如：空语句、表达式语句、选择语句、迭代语句、跳转语句、`try` 语句、`lock` 语句、`using` 语句和 `yield` 语句。

#### 空语句

空语句不执行任何操作，用于没有操作需要执行的时候。空语句可以声明为：

```
;
用 ; 定义的空语句
```

下面提供一个示例来解释空语句：

```csharp
public void MethodA()
{
    int i = 0;
    while (++i < int.MaxValue)
        ;                         /* ; 此处不执行任何操作，仅消耗循环执行的时间，直到达到 int.MaxValue */
    Console.WriteLine(i);
}
```

#### 表达式语句

表达式语句计算一个表达式。表达式语句可以是以下之一：

> *   调用表达式
> *   对象创建表达式
> *   赋值表达式
> *   后缀或前缀递增表达式，或后缀或前缀递减表达式

清单 1-25 中的示例展示了不同表达式的用法。

***清单 1-25.** 表达式语句示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int x, y;                     /* 声明语句 */
            x = 10;                       /* 赋值表达式 */
            y = 12;                       /* 赋值表达式 */
            ++x;                          /* 递增表达式 */
            --y;                          /* 递减表达式 */
            Show(x, y);                   /* 方法调用表达式，将输出 22 */
            string message =
                   new string('.', 10);   /* 对象实例化表达式 */
            Console.WriteLine(message);   /* 方法调用表达式 */
        }

        static void Show(int a, int b)
        {
            Console.WriteLine(a + b);
        }
    }
}
```

该程序将产生以下输出：

```
22
..........
```


## 选择语句

在 C# 中，选择语句用于根据给定条件选择可能执行的语句。C# 有两种选择语句：`if` 和 `switch`。`if` 语句的声明形式为：

`if ( 布尔表达式 ) 嵌入语句`

或

`if ( 布尔表达式 ) 嵌入语句 else 嵌入语句`

`switch` 语句的声明形式为：

`switch ( 表达式 )`
`{`
`一个或多个 switch 块，每个块由 switch 标签及其后的一个或多个语句组成。`
`}`

`switch` 标签的形式为：

`case 常量表达式 : 语句`
`default : 语句`

下面的示例演示了 `if` 和 `switch` 语句的用法：

```
public static void MethodA(int a)
{
    if (a < 10)
    {
        switch (a)
        {
            case 1:
            case 2:
            case 3:
            case 4:
                /* 当 a 属于 {1,2,3,4} 范围时执行以下语句 */
                Console.WriteLine(a);
                break;

            case 5:
                /* 当 a 等于 5 时执行以下语句 */
                Console.WriteLine(a);
                break;

            default:
                /* 其他情况 */
                Console.WriteLine("Input < 10");
                break;
        }
    }
    else
    {
        Console.WriteLine("Input > 10");
    }
}
```

在程序中使用 `MethodA` 并传入集合 {1, 4, 5, 7} 中的值时，将产生以下输出：

```
1
4
5
Input < 10
```

## 迭代语句

在 C# 中，要执行重复的语句，可使用 `while`、`do`、`for` 和 `foreach` 语句。`while` 语句的声明形式为：

`while ( 布尔表达式 ) 嵌入语句`

`do` 语句的声明形式为：

`do 嵌入语句 while ( 布尔表达式 ) ;`

`for` 语句的声明形式为：

`for (`
`局部变量声明或语句表达式;`
`布尔表达式;`
`      语句表达式或由逗号 (,) 分隔的语句表达式列表`
`)`
`        嵌入语句`

`foreach` 语句的声明形式为：

`foreach (`
`局部变量类型后跟标识符，接着是 in`
`        再跟一个表达式`
`)`
`嵌入语句`

以下是一个使用这些语句的示例：

```
public static void MethodA(int a) {
    do
    {
        /* 遍历枚举器，从数据源中提取每一项 */
        foreach (char ch in "Expert C# 5.0" + Environment.NewLine)
            Console.Write(ch);

        /* 循环直到条件不满足为止 */
        for (int i = 0; i <= 2; ++i)
            ++a;
    } while (a <= 10);    /* 循环直到条件不满足为止 */
}
```

在程序中使用 `MethodA` 并传入值 1 时，将产生以下输出：

```
Expert C# 5.0 Expert C# 5.0
Expert C# 5.0
Expert C# 5.0
```

## 跳转语句

要在 C# 中转移程序执行的控制流，可以使用跳转语句之一，例如 `break`、`continue`、`goto`、`return` 和 `throw`。`break` 语句的声明形式为：

`break ;`

`continue` 语句的声明形式为：

`continue ;`

`goto` 语句的声明形式为：

`goto 标识符 ;`

`return` 语句的声明形式为：

`return 表达式 ;`

`throw` 语句的声明形式为：

`throw 表达式 ;`

下面的示例说明了这些语句的用法：

```
public static void MethodA(int a) {
    do
    {
        foreach (char ch in "Expert C# 5.0\t" + Environment.NewLine)
        {
            if (Environment.NewLine.Contains(ch.ToString()))
                break;
            Console.Write(ch);
        }
    } while ((a = MethodB(a)) <= 10);
}

public static int MethodB(int a)
{
    if (a == 100)
        throw new Exception("Error: a>10");
    return ++a;
}
```

在程序中使用 `MethodA` 和 `MethodB` 并传入值 1 时，将产生以下输出：

```
Expert C# 5.0   Expert C# 5.0   Expert C# 5.0   Expert C# 5.0   Expert C# 5.0
Expert C# 5.0   Expert C# 5.0   Expert C# 5.0   Expert C# 5.0   Expert C# 5.0
```

## try 语句

`try` 语句提供了一种机制，用于捕获在代码块执行期间发生的异常。此外，`try` 语句还可以指定一个代码块，该代码块在控制离开 `try` 语句时总是会被执行：

```
public static int MethodB(int a)
{
    try
    {
        return Int16.MaxValue / a;
    }
    catch (DivideByZeroException dbze)
    {
        Console.WriteLine(dbze.Message);
    }
    finally
    {
        Console.WriteLine("Execute always");
    }
    return -1;
}
```

在程序中使用 `MethodB` 并传入值 0 时，将产生以下输出：

```
Attempted to divide by zero. Execute always
-1
```


### Lock 语句

`lock` 语句获取给定对象的互斥锁，执行一条语句，然后释放该锁。`lock` 语句的声明示例如下：

`  lock   (   expression   )   embedded-statement`

形式为

`lock(x) {/* 一些代码 */ }`

的 `lock` 语句，会被 C# 编译器编译为如下伪代码：

```
System.Threading.Monitor.Enter(x);
try      { /* 一些代码 */ }
finally { System.Threading.Monitor.Exit(x); }
```

清单 1-26 展示了 `lock` 语句的一个示例。

清单 1-26. 使用值类型的 Lock 语句示例

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 0;
            lock (a)
            {
                Console.WriteLine(a);
            }
        }
    }
}
```

编译清单 1-26 时，C# 编译器将生成以下编译时错误：

`'int' is not a reference type as required by the lock statement`

产生该编译时错误的原因是：`lock` 语句只能用于引用类型，而不能用于值类型，如清单 1-27 所示。

清单 1-27. 使用引用类型的 Lock 语句示例

```
using System;
namespace Ch01
{
    class Program
    {

        static void Main(string[] args)
        {
            AClass anObject = new AClass();
            lock (anObject)
            {
                Console.WriteLine(anObject.ToString());
            }
        }
        class AClass { }
    }
}
```

该程序将产生以下输出：

`Ch01.Program+AClass`

我们来看一下清单 1-27 的 IL 代码，了解 C# 编译器如何编译 `lock` 语句。清单 1-28 展示了 C# 编译器在后台处理 `lock` 语句的方式。

清单 1-28. 清单 1-27 的等效 IL 代码

```
.method private hidebysig static void  Main(string[] args) cil managed
{
  .entrypoint
  // Code size       54 (0x36)
  .maxstack  2
  .locals init ([0] class Ch01.Program/AClass anObject,
           [1] bool '<>s__LockTaken0',
           [2] class Ch01.Program/AClass CS$2$0000,
           [3] bool CS$4$0001)
  IL_0000:  nop
  IL_0001:  newobj     instance void Ch01.Program/AClass::.ctor()
  IL_0006:  stloc.0
  IL_0007:  ldc.i4.0
  IL_0008:  stloc.1

  /* 向代码中添加 try..finally 块 */
  .try
  {
    IL_0009:  ldloc.0
    IL_000a:  dup
    IL_000b:  stloc.2
    IL_000c:  ldloca.s   '<>s__LockTaken0'

    /* AClass 的实例现在进入线程 Monitor，从 IL_0013 到 IL_0021，CLR 将按需处理它。*/
    IL_000e:  call       void [mscorlib]System.Threading.Monitor::Enter(object,
                                                                        bool&)
    IL_0013:  nop
    IL_0014:  nop
    IL_0015:  ldloc.0
    IL_0016:  callvirt   instance string [mscorlib]System.Object::ToString()
    IL_001b:  call       void [mscorlib]System.Console::WriteLine(string)
    IL_0020:  nop
    IL_0021:  nop

    /* leave.s 指令将执行最近的 finally 块，该块将释放 AClass 的实例，并且 '<>s__LockTaken0' 也将被释放。*/
    IL_0022:  leave.s    IL_0034
  }  // end .try
  finally
  {
    IL_0024:  ldloc.1
    IL_0025:  ldc.i4.0
    IL_0026:  ceq
    IL_0028:  stloc.3
    IL_0029:  ldloc.3
    IL_002a:  brtrue.s   IL_0033
    IL_002c:  ldloc.2

    /* 释放 anObject 实例的锁。*/
    IL_002d:  call       void [mscorlib]System.Threading.Monitor::Exit(object)
    IL_0032:  nop
    IL_0033:  endfinally
  }  // end handler
  IL_0034:  nop
  IL_0035:  ret
}
```

## Using 语句

`using` 语句获取一个或多个资源，执行一条语句，然后释放该资源。`using` 语句的声明形式为：

`using   (    resource-acquisition    )    embedded-statement`
`resource-acquisition:`
`local-variable-declaration`
`expression`

清单 1-29 展示了 `using` 语句的用法。

清单 1-29. Using 语句示例

```
using System;
using System.IO;
using System.Text;

namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            MethodB();
        }

        public static void MethodB()
        {
            using (MemoryStream ms =
                   new MemoryStream(Encoding.ASCII.GetBytes("Expert C# 5.0")))
            {
                int i = 0;
                do
                {
                    int current = ms.ReadByte();
                    Console.Write("{0}\t{1}\n", current, (char)current);
                } while (++i < ms.Length);
            }
        }
    }
}
```

该程序将产生以下输出：

```
69      E
120     x
112     p
101     e
114     r
116     t
32
67      C
35      #
32
53      5
46      .
48      0
```

`using` 语句将在第 13 章 中详细讨论。

### Yield 语句

`yield` 语句在迭代器块中使用，用于向枚举器对象或可枚举对象提供一个值。`yield` 语句可以有以下两种形式：

`yield return <expression>;`
`yield break;`

使用 `yield` 语句有一些限制：

> *   不能在方法体外部使用。
> *   不能在匿名函数中使用。
> *   不能在 `try` 块的 `finally` 块中使用。
> *   不能在包含任何 `catch` 语句的 `try` 语句中使用。

如果你违反上述任何一条，C# 编译器将会报错。清单 1-30 展示了 `yield` 语句的用法。

清单 1-30. Yield 语句示例

```
using System;
using System.Collections;

namespace Ch01
{
    class Program
    {
        static void Main()
        {
            foreach (int i in GeneratePower(2, 4))
            {
                Console.Write("{0} ", i);
            }
        }

        public static IEnumerable GeneratePower(int initialValue, int range)
        {
            int result = 1;
            for (int counter = 0; counter < range; ++counter)
            {
                result = result * initialValue;
                yield return result;
            }
        }
    }
}
```

该程序将产生以下输出：

`2 4 8 16`

`yield` 语句及其迭代器将在第 9 章 中讨论。

## 命名空间

在 C# 中，命名空间用于组织程序。命名空间声明以关键字 `namespace` 开头，后跟命名空间的名称和主体。可选的 `;`（分号）可用于声明命名空间。清单 1-31 给出了命名空间使用的示例。

***清单 1-31.** 命名空间示例*

```
namespace Ch01
{
    class A { }
    class B { }
}
```

命名空间的声明以限定标识符开头，该标识符可以是单个标识符，也可以是用点 (`.`) 分隔的多个标识符。因此，清单 1-32 和 清单 1-33 中声明的以下两个命名空间，C# 编译器会以相同方式处理。

***清单 1-32.** 使用多个标识符分隔符 (.) 的命名空间声明*

```
namespace Ch01Level3.Ch01Level2.Ch01Level1
{
    class ClassA { }
}
```

***清单 1-33.** 使用多个标识符分隔符 (.) 的命名空间声明*

```
namespace Ch01Level3
{
    namespace Ch01Level2
    {
        namespace Ch01Level1
        {
            class ClassA { }
        }
    }
}
```

清单 1-32 和 清单 1-33 中声明的命名空间编译后如 清单 1-34 所示。

***清单 1-34.** 多标识符命名空间*

```
namespace Ch01Level3.Ch01Level2.Ch01Level1
{
    internal class ClassA
    {
        /* Methods */
        public ClassA();
    }
}
```

当两个命名空间使用相同的完全限定名声明时，C# 编译器会将这些命名空间的声明合并到同一个限定名下，如 清单 1-35 所示。

***清单 1-35.** 具有相同完全限定名的多个命名空间*

```
namespace Ch01
{
    class ClassA { }
}

namespace Ch01
{
    class ClassB { }
}
```

清单 1-35 编译后会合并相同的命名空间声明，如 清单 1-36 所示。

***清单 1-36.** 合并后的命名空间*

```
namespace Ch01
{
    internal class ClassA               {}
    internal class ClassB               {}
    public class Person                 {}
    internal class Program              {}
}
```

`using` 指令用于导入命名空间，如 清单 1-37 所示。

***清单 1-37.** Using 指令的使用*

```
namespace Ch01.Using
{
    using Ch01;                  /* using 语句导入命名空间
                                  * 定义于清单 1-36 */
    using One=Ch01;              /* using 别名指令 One 引用
                                  * 命名空间 Ch01 */
    class ClassC
    {
        private ClassB classB;
        private One.ClassA classA;
    }
}
```

## 类

类是 C# 所有类型中最基础的。*类*是一种将状态（属性）和行为（方法）组合在单个块中的数据结构。类为类的动态创建实例（也称为*对象*）提供定义。一个类将支持：

> *   继承
> *   多态
> *   一种派生类可以扩展和特化基类的机制

图 1-14 展示了声明类的可能方式。

![images](img/9781430248606_Fig01-14.jpg)

***图 1-14.** 类声明的可能形式*

类声明的示例如 清单 1-38 所示。

***清单 1-38.** 类声明示例*

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Person person = new Person()
            {
                Name            = "Person A",
                Address         = "Address of Person A"
            };
            Console.WriteLine(person.ToString());
        }
    }

    public class Person
    {
        public override string ToString()
        {
            return string.Format("Name: {0}\nAddress:{1}", Name, Address);
        }

        public string Name { get; set; }
        public string Address { get; set; }
    }
    public class Address {};            /* ; 是可选的，此处用于
                                         * 展示其用法 */
}
```

该程序将产生以下输出：

```
Name: Person A Address: Address of Person A
```

在 清单 1-38 中，使用可访问性修饰符 `public` 将类 `Person` 声明为 `public` 可访问性。它有两个属性——`Name`、`Address`（使用自动属性声明），并且该类重写了基类（对于 C# 中的所有类而言）或 `object` 类的 `ToString` 方法。

### 对象

`object` 类型是整个 C# 类型层次结构的根，因此所有类型都与它兼容，例如：

`object person = new Person();`
`Person anotherPerson = (Person)person;`

`System.Object` 类包含以下方法，所有类和结构都继承它们：

> *   `Equals`
> *   `ToString`
> *   `GetHashCode`

类的实例使用 `new` 运算符创建，该运算符：

> *   为新实例分配内存
> *   调用构造函数初始化实例
> *   返回对实例的引用

以下语句创建两个 `Point` 对象，并将对这些对象的引用存储在两个变量 `p1` 和 `p2` 中：

`Point p1 = new Point(0,0);`
`Point p2 = new Point(20,30);`

当对象不再使用时，其占用的内存会被自动回收。在 C# 中，既不需要也不可能显式地重新分配对象。

### 类成员

类的成员要么是静态成员，要么是实例成员。静态成员属于类，实例成员属于对象（类的实例）。表 1-14 概述了类可以包含的不同种类的成员。

![images](img/tab_1_14.jpg)

```markdown
### 可访问性

一个类可以具有以下五种形式的可访问性：

> *   `Public`：访问不受限制。
> *   `Protected`：可在包含该类的类型内部访问。
> *   `Protected internal`：访问仅限于包含类或从包含类派生的类型。
> *   `Internal`：访问仅限于当前程序。
> *   `Private`：访问仅限于当前程序或从继续类派生的类型。

这些修饰符各有利弊，例如，当在命名空间中定义类时，不能使用 `private`、`protected` 或 `protected internal` 修饰符。C# 编译器使用这些修饰符会产生编译时错误：

```csharp
namespace Ch01
{
    private class ClassA                 {}
    protected class ClassB               {}
    protected internal class ClassC      {}
}
```

C# 编译器在编译此代码时会报错，并显示以下错误消息：

`在命名空间中定义的元素不能显式声明为 private、protected 或 protected internal`

另一方面，在嵌套类中使用 `private`、`protected` 或 `protected internal` 是有效的，如下代码所示：

```csharp
namespace Ch01
{
    class Program
    {
        static void Main(string[] args) {}
    }
    public class ClassA         {}
    internal class ClassB       {}

    /* 嵌套类允许在类声明中使用 protected、private 或 protected internal
     * 修饰符 */
    public class ClassC
    {
        protected class ClassD          {}
        private class ClassE            {}
        protected internal class ClassF {}
    }
}
```

当未显式指定可访问性时，`modifier internal` 是任何类的默认可访问性：

```csharp
class Planets { };                         /* 未指定可访问性的类声明 */
```

这将编译为：

```csharp
internal class Planets                 /* C# 编译器将 internal 设置为
                                        * 可访问性 */
{
    public Planets(){}                 /* C# 编译器提供的默认构造函数 */
}
```

派生类的可访问性不能高于基类，如下代码所示：

```csharp
namespace Ch01
{
    internal class ClassA                 {}
    public class ClassB:ClassA            {}
}
```

C# 编译器在编译此代码时会产生以下编译时错误：

`可访问性不一致：基类“Ch01.ClassA”的可访问性低于类“Ch01.ClassB”`

在访问修饰符的使用中，除了 `protected internal` 之外，不允许组合多个修饰符。清单 1-39 给出了一个示例。

***清单 1-39.** 访问修饰符使用示例*

```csharp
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)      {}
        protected   internal void MethodA()  {}   /*  访问修饰符组合的有效使用 */
        public      internal void MethodA()  {}   /*  访问修饰符组合的无效使用 */
        private     internal void MethodA()  {}   /*  访问修饰符组合的无效使用 */
    }
}
```

清单 1-39 由于多个保护修饰符而产生以下异常：

```
Error   11      More than one protection modifier        J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch01\Program.cs    7    16       Ch01
Error   12      More than one protection modifier        J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch01\Program.cs    8    17       Ch01
```

## 类的类型

类有三种类型：抽象类、密封类和静态类。以下各节将详细讨论每一种类型。

### 抽象类

`abstract` 类旨在仅用作基类，并且只能用作另一个类的基类。您不能创建 `abstract` 类的实例，使用 `abstract` 修饰符声明抽象类。抽象类可以包含 `abstract` 成员或常规的非抽象成员。抽象类的成员可以是抽象成员和带实现的普通成员的任意组合。抽象类本身可以从另一个抽象类派生。例如，清单 1-40 中的代码展示了一个从抽象类派生的 `class`。任何从抽象类派生的类都必须使用 `override` 关键字实现该类的所有 `abstract` 成员，除非派生类本身也是抽象的。

***清单 1-40.** 抽象类示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            StandardCalculator sc = new StandardCalculator();
            Console.WriteLine(sc.Add(10, 10));     /* 20 */
            Console.WriteLine(sc.Sub(10, 10));     /*  0 */
        }
    }

    public abstract class Calculator
    {
        public abstract int Add(int a, int b);
        public int Sub(int a, int b) { return b - a; }
    }

    public class StandardCalculator : Calculator
    {
        public override int Add(int a, int b) { return a + b; }
    }
}
```

该程序将产生以下输出：

```
20
0
```

### 密封类

`sealed` 修饰符用于防止从类派生。清单 1-41 给出了 `sealed` 类的示例。

***清单 1-41.** 密封类示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Person person = new Person
            {
                Age = 30
            };
        }
    }

    public sealed class Person
    {
        public int Age { get; set; }
    }
}
```

`sealed` 类不能用作另一个类的基类，否则会产生编译时错误，例如，如果将 `Person` 类用作基类，如下代码所示：

```csharp
public sealed class Person
{
    public int Age { get; set; }
}

public class Alien : Person { }
```

C# 编译器将抛出以下编译时错误：

`“Ch01.Alien”: 无法从密封类型“Ch01.Person”派生`

`sealed` 类也不能是 `abstract` 类。密封类可以提供某些运行时优化，例如，C# 编译器可能会将对密封类实例的 `virtual` 函数成员调用转换为非虚调用。通常，当您设计实用工具类时，密封类最有意义。例如，`System` 命名空间定义了众多 `sealed` 类。
```

### 静态类

`static` 修饰符用于将类标记为静态类。`static` 类具有以下特征：

*   不能用于实例化。
*   只能包含静态成员，否则会产生编译时错误，例如：“`cannot declare instance members in a static class`”。
*   扩展方法只能在 `static` 类中声明。
*   `static` 类不能包含 `sealed` 或 `abstract` 修饰符。
*   不能在 `static` 类中使用访问修饰符 `protected` 或 `protected internal` 定义成员，否则会产生编译时错误，例如对于 `protected`：“`static classes cannot contain protected members`”。
*   不能在 `static` 类中声明实例构造函数，否则会产生编译时错误，例如：“`Static classes cannot have instance constructors`”。

清单 1-42 展示了一个 `static` 类的示例。

***清单 1-42.** 静态类示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("{0}", Calculator.Add(10, 10));
        }
    }

    public static class Calculator     /* 静态类声明 */
    {
        /* 静态方法声明 */
        public static int Add(int a, int b) { return a + b; }              
    }
}
```

该程序将产生以下输出：

`20`

`static` 类不包含任何默认构造函数，例如 `Calculator` 类的 IL 版本，如下代码所示：

```cil
.class public abstract auto ansi sealed beforefieldinit Calculator
    extends [mscorlib]System.Object
{
    .method public hidebysig static int32 Add(int32 a, int32 b) cil managed{}
}
```

IL 代码表明，除非你定义了 `static` 构造函数，否则 `static` 类不包含任何默认构造函数。

#### 构造函数

C# 支持实例构造函数和静态构造函数。*实例构造函数* 是实现初始化类实例所需操作的成员。*静态构造函数* 是实现类在首次加载时初始化自身所需操作的成员。以下代码展示了一个类实例构造函数的示例：

```csharp
public class Person
{
    private string name;
    public Person()                         /* Person 类的构造函数 */
    {
        name = string.Empty;
    }
}
```

### 默认构造函数

如果类不包含任何实例构造函数声明，C# 编译器会自动提供一个默认实例构造函数。该默认构造函数仅调用直接基类的无参数构造函数。如果直接基类没有可访问的无参数实例构造函数，则会产生编译时错误。如果类是 `abstract`，则默认构造函数的声明可访问性为 `protected`。

***清单 1-43.** 默认构造函数示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Person person = new Person();
        }
    }

    public class Person
    {
        /* 空类，未声明任何显式构造函数、
         * 属性或方法。编译后 C# 编译器会添加
         * 一个默认构造函数*/
    }
}
```

编译清单 1-43 中的程序时，C# 编译器会向 `Person` 类添加默认构造函数，如下代码所示：

```cil
.class public auto ansi beforefieldinit Person  extends [mscorlib]System.Object
{
    /* 由 C# 编译器为 Person 类生成的默认构造函数 .ctor */
    .method public hidebysig specialname rtspecialname instance
     void .ctor() cil managed {}
}
```

![images](img/square.jpg) **注意：** 第 15 章 讨论了 `.ctor` 和 `.cctor` 构造函数。

### 私有构造函数

当类 `C` 仅声明 `private` 实例构造函数时，`C` 外部的类无法从 `C` 派生，也无法直接创建 `C` 的实例，如下代码所示：

```csharp
public class Person
{
    private string name;
    private Person()        /* 私有构造函数 */
    {
        name = string.Empty;
    }
}
```

尝试实例化 `Person` 类的实例时，`Person` 类将不可访问，并且 C# 编译器会显示以下消息：

`“Ch01.Person.Person()”不可访问，因为它受保护级别限制`

如果类仅包含 `static` 成员，并且你不希望它被实例化，可以通过添加 `private` 构造函数来防止该类被实例化。此外，如果你有一个不包含实例字段或实例方法的类，可以使用 `private` 构造函数来防止该类被实例化。如果你有一个只包含常量的类，可以使用 `private` 构造函数防止实例化，因为从该类访问常量不需要拥有该类的对象。

### 可选实例构造函数参数

`this(...)` 形式的构造函数初始化器通常与重载结合使用，以实现可选的实例构造函数参数。

#### 静态构造函数

`static` 构造函数是实现初始化封闭类类型所需操作的成员。清单 1-44 展示了一个 `static` 构造函数的示例。

***清单 1-44.** 静态构造函数的可能形式*

```csharp
using System;

namespace Ch01
{
    class Program
    {
        public static int Y = StaticClass.X + 1;     /* StaticClass.X = 1 */
        static Program() { }
        static void Main()
        {
            Console.WriteLine("X = {0}, Y = {1}", StaticClass.X, Program.Y);
        }
    }

    class StaticClass
    {
        public static int X;                         /*0*/
        static StaticClass()
        {
            X = Program.Y + 1;                       /* Program.Y = 0 */
        }
    }
}
```

该程序将产生以下输出：

`X = 1, Y = 2`

#### 字段

*字段* 是与类或类实例相关联的变量。字段（无论是 `static` 字段还是实例字段）的初始值，就是其所属类型的默认值。图 1-15 演示了字段的声明。

![images](img/9781430248606_Fig01-15.jpg)

***图 1-15.** 字段声明的可能形式*

以下代码声明了两个字段：`Name` 和 `FirstTwoDigitOfDob`：

```
public class Person
{
    public string Name      = "Mohammad Rahman";  /* string 类型的字段 */
    public int FirstTwoDigitOfDob = 19;           /* int 类型的字段    */
    public int a = 0, b = 1, c = 2;         /* 多个变量声明符 */
}
```

图 1-15 表明，在声明字段时，可以使用 `new` 修饰符来消除当派生类中使用了相同成员名时的警告，如下代码所示：

```
public class AClass
{
    public string Name;
}

public class BClass : AClass
{
    public string Name;         /* 派生类中使用了相同的字段名 */
}
```

上述代码会产生以下编译时警告：

`Warning 150     'Ch01.BClass.Name' hides inherited member 'Ch01.AClass.Name'. Use the new keyword if hiding was intended.`

在 `BClass` 的 `Name` 字段声明中使用 `new` 修饰符可以消除此警告。作为修饰符，还可以使用 `volatile` 关键字，它表示用 `volatile` 声明的字段可能会被并发执行的线程修改。

C# 中有四种字段：静态字段、实例字段、只读字段和易变字段。后续小节将分别讨论它们。

### 静态字段

使用 `static` 修饰符声明的字段定义了一个静态字段。*静态字段* 标识唯一的一个存储位置。无论实例化多少个类实例，静态字段都只有一份副本，如下代码所示：

```
public static int FirstTwoDigitOfDob = 19; /* int 类型的静态字段 */
```

### 实例字段

不使用 `static` 修饰符声明的字段定义了*实例字段*，如下代码所示：

```
public int FirstTwoDigitOfDob = 19;        /* int 类型的实例字段 */
```

当实例化该类的某个实例时，实例变量便随之产生，并且 `class` 的每个实例都包含该类所有实例字段的独立副本。实例字段的初始值是变量类型的默认值。

在初始化实例字段时，不能引用正在创建的实例字段本身，如下代码所示：

```
public class AClass
{
    public int a = 0;
    public int b = a + 1;  /* C# 编译器会抱怨这一行语句 */
}
```

在 `AClass` 中，实例字段 `b` 试图访问刚刚创建的 `a` 的值，但 C# 编译器会引发以下编译时错误：

`A field initializer cannot reference the non-static field, method, or property 'Ch01.AClass.a'`

### 只读字段

当字段声明包含 `readonly` 修饰符时，该声明引入的字段是只读的，如下代码所示：

```
/* int 类型的只读字段 */
public readonly int FirstTwoDigitOfDob = 19;
```

### 易变字段

当字段声明包含 `volatile` 修饰符时，该声明引入的字段是易变字段，如下代码所示：

```
/* int 类型的易变字段 */
public static volatile int FirstTwoDigitOfDob = 19;
```

#### 方法

*方法* 是实现对象或类可执行操作的成员。方法有一个（可能为空的）参数列表，用于表示传递给方法的值或变量引用，以及一个返回类型，用于指定方法计算并返回的值的类型。图 1-16 演示了方法声明的可能形式。

![images](img/9781430248606_Fig01-16.jpg)

***图 1-16.** 方法声明的可能形式*

清单 1-45 给出了 C# 中方法声明的示例。

***清单 1-45.** 方法声明示例*

```
using System;
namespace Ch01
{
    class Program
    {
        /* 静态方法 */
        static void Main(string[] args)
        {
            AClass anInstanceOfAClass = new AClass();
            anInstanceOfAClass.Display();
        }
    }

    public class AClass
    {
        /* 实例方法 */
        public void Display()
        {
            Console.WriteLine("Hello world! from the Main method");         
            /* Hello world! from the Main method */
        }
    }
}
```

该程序将产生以下输出：

`Hello world! from the Main method`

当从 `AClass` 派生一个名为 `BClass` 的类，并实现一个同样名为 `Display` 的方法时，如下代码所示：

```
public class BClass:AClass
{
    /* 实例方法 */
    public  void Display()
    {
        Console.WriteLine("Hello world! from the Main method");         
        /* Hello world! from the Main method */
    }
}
```

C# 编译器会引发如下警告：

`Warning        150        'Ch01.BClass.Display()' hides inherited member 'Ch01.AClass.Display()'. Use the new keyword if hiding was intended.`

为消除此警告，需要在方法头中添加 `new` 修饰符，如图 1-16 所示。`BClass` 的 `Display` 方法需要 `new` 修饰符，如下代码所示：

```
public new void Display()
{
    Console.WriteLine("Hello world! from the Main method");         
    /* Hello world! from the Main method */
}
```

### 方法的类型

方法有几种类型：静态方法、实例方法、虚方法、重写方法、密封方法、抽象方法、外部方法、分部方法和扩展方法。后续小节将分别讨论它们。

#### 静态方法

`static` 方法不能用于特定实例，并且只能直接访问静态成员。清单 1-46 给出了 `static` 方法的示例。

***清单 1-46.** 静态方法示例*

```
using System;

namespace Ch01
{
    class Program
    {
        static void Main()
        {
            AClass.Method1();        /* 调用 Method1，但 Method2 在 AClass 外部不可访问 */
            Console.ReadLine();

        }
    }
    public static class AClass
    {
        public static void Method1()
        {
            Console.WriteLine("Method 1");
            Method2();
        }
        private static void Method2()
        {
            Console.WriteLine("Method 2");
        }
    }
}
```

该程序将产生以下输出：

`Method 1`
`Method 2`

在 `static` 类中，在 `static` 方法内引用 `this` 关键字是错误的，编译器会生成编译时错误：

`"Keyword 'this' is not valid in a static property, static method, or static field initializer"`

#### 实例方法

实例方法作用于特定实例，可以访问静态成员和实例成员。`this` 关键字可用于调用该实例方法的实例上。示例 1-47 给出了实例方法的示例。

***示例 1-47.** 实例方法示例*

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main()
        {
            AClass anObjectOfAClass = new AClass();
            anObjectOfAClass.Method1();
            Console.ReadLine();
        }
    }
    public class AClass
    {
        public void Method1()
        {
            Console.WriteLine("Method 1");
            this.Method2();        /* this keyword used to invoke Method2 */
        }
        private void Method2()
        {
            Console.WriteLine("Method 2");
            Method3();             /* this keyword can not be used to static Method3 */
        }
        public static void Method3()
        {
            Console.WriteLine("Method 2");
        }
    }
}
```

该程序将产生以下输出：

```
Method 1
Method 2
Method 2
```

#### 虚方法

实际的 `virtual` 方法实现取决于执行调用时实例的运行时类型，而对于非虚方法则使用编译时类型。派生类 `D` 可以重写基类 `B (D:B)` 中定义的虚方法。`override` 修饰符用于重写继承的 `virtual` 方法。可以为基类中定义的 `virtual` 方法提供新的实现。示例 1-48 给出了 `virtual` 方法的示例。

***示例 1-48.** 虚方法示例*

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main()
        {
            D anObjectOfDClass = new D();
            anObjectOfDClass.Method1();
            Console.ReadLine();
        }
    }

    public class B
    {
        public virtual void Method1()
        {
            Console.WriteLine(ToString());
        }
    }

    public class D : B
    {
        public override void Method1() /* virtual method overriden */
        {
            Console.WriteLine(ToString());
        }
    }
}
```

该程序将产生以下输出：

```
Ch01.D
```

#### 抽象方法

`abstract` 方法使用 `abstract` 修饰符声明，并且只允许在同样声明为抽象的类中使用。`abstract` 方法是没有实现的虚方法。例如，如果在非抽象类 `AClass` 中将 `Method2` 定义为 `abstract`，如下代码所示：

```
public abstract class BaseClass
{
    public abstract void Method1();
}

public class AClass : BaseClass
{
    public override void Method1()
    {
        Console.WriteLine(ToString());
    }

    public abstract void Method2();         /* The C# compiler complain about
                                              the Method2 */
}
```

C# 编译器将引发编译时错误：

```
'Ch01.AClass.Method2()' is abstract but it is contained in non-abstract class 'Ch01.AClass'
```

每个非抽象派生类都必须重写抽象方法。示例 1-49 展示了 `abstract` 方法的示例。

***示例 1-49.** 抽象方法示例*

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main()
        {
            AClass anObjectOfAClass = new AClass();
            anObjectOfAClass.Method1();
            Console.ReadLine();

        }
    }
    public class AClass : BaseClass
    {
        public override void Method1()
        {
            Console.WriteLine(ToString());
        }
    }

    public abstract class BaseClass
    {
        public abstract void Method1();
    }
}
```

该程序将产生以下输出：

```
Ch01.AClass
```

#### 密封方法

当实例方法声明包含 `sealed` 修饰符时，该方法被称为 `sealed` 方法。如果实例方法声明包含 `sealed` 修饰符，则还必须包含 `override` 修饰符（如 `AClass` 中的 `Method2` 方法），如示例 1-50 所示。

***示例 1-50.** 密封方法示例*

```
using System;
namespace Ch01
{
    class Program
    {
        static void Main()
        {
            AClass anObjectOfAClass = new AClass();
            anObjectOfAClass.Method1();
            anObjectOfAClass.Method2();

            BClass anObjectOfBClass = new BClass();
            anObjectOfBClass.Method1();
            Console.ReadLine();
        }
    }

    public class BaseClass
    {
        public virtual void Method1() { Console.WriteLine(ToString()); }
        public virtual void Method2() { Console.WriteLine(ToString()); }
    }

    public class AClass : BaseClass
    {
        public override void Method1() { Console.WriteLine(ToString()); }
        public sealed override void Method2()
        { Console.WriteLine(ToString()); }
    }

    public class BClass : AClass
    {
        public override void Method1() { Console.WriteLine("Overriden"); }
    }
}
```

该程序将产生以下输出：

```
Ch01.AClass
Ch01.AClass
Overriden
```

基类中定义的 `sealed` 方法不能在派生类中重写；例如，试图在 `BClass` 中进一步重写 `AClass` 的 `Method2`，如下代码所示，将引发编译时错误：

```
public class BClass : AClass
{
    public override void Method1()
    {
        Console.WriteLine("Overriden");
    }
    public override void Method2()
    {
        Console.WriteLine("Overriden");
    }
}
```

编译时错误为：

```
'Ch01.BClass.Method2()': cannot override inherited member 'Ch01.AClass.Method2()' because it is sealed
```

#### 外部方法

当方法声明包含 `extern` 修饰符时，该方法被称为 `external` 方法。`extern` 修饰符用于使用 C# 以外其他语言定义的方法。例如，如果要在 C# 应用程序中使用 Win32 方法 `Beep`，就需要使用 `extern` 修饰符。`extern` 修饰符在 `DllImport` 中作为属性使用。`DllImport` 需要指明相关方法在哪个动态链接库（DLL）中实现，例如定义在 `User32.dll` 中的 `Beep` 方法。此外，通过 `extern` 访问 `external` 方法时必须包含 `static` 修饰符。示例 1-51 展示了外部方法的示例。

***示例 1-51.** 外部方法示例*

```
using System;
using System.Runtime.InteropServices;
namespace Ch01
{
    class Program
    {
        [DllImport("User32.dll")]
        static extern Boolean MessageBeep(UInt32 beepType);

        static void Main()
        {
            MessageBeep((UInt32)BeepTypes.MB_ICONEXCLAMATION);
        }
        enum BeepTypes
        {
            MB_ICONASTERISK = 0x00000040,
            MB_ICONEXCLAMATION = 0x00000030
        }
    }
}
```

### 重写方法

当实例方法声明包含 `override` 修饰符时，该方法被称为 `override` 方法。`override` 方法会重写具有相同签名的继承而来的 `virtual` 方法。被重写的基类方法可以是 `virtual`、`abstract` 或 `override` 方法。`sealed` 基方法不能被声明为重写。代码清单 1-52 展示了一个 `override` 方法的示例。

***代码清单 1-52.** 重写方法示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main()
        {
            AClass anObjectOfAClass = new AClass();
            anObjectOfAClass.Method1();
            anObjectOfAClass.Method2();
            Console.ReadLine();
        }
    }

    public abstract class BaseClass { public abstract void Method1(); }

    public class BaseClass2 : BaseClass
    {
        public override void Method1()
        {
            Console.WriteLine(
                  "Method1 of the BaseClass overridden in the BaseClass2");
        }

        public virtual void Method2()
        { Console.WriteLine("Method2 define as virtual in the BaseClass2"); }

    }
    public class AClass : BaseClass2
    {
        public override void Method1()
        { Console.WriteLine("Method1 of the AClass overridden"); }
        public override void Method2()
        { Console.WriteLine("Method2 of the AClass overridden"); }
    }
}
```

该程序将产生以下输出：

```
Method1 of the AClass overridden
Method2 of the AClass overridden
```

如果你不在 `AClass` 中使用重写的 `Method2`，如下代码所示：

```csharp
public class AClass : BaseClass2
{
    public override void Method1()
    {
        Console.WriteLine("Method1 of the AClass overridden");
    }
    /* Method2 removed from the AClass */
}
```

而改用以下代码：

```csharp
AClass anObjectOfAClass = new AClass();
anObjectOfAClass.Method1();
anObjectOfAClass.Method2();
Console.ReadLine();
```

将产生以下输出：

```
Method1 of the AClass overridden
Method2 define as virtual in the BaseClass2
```

### 分部方法

`partial` 方法在一个分部类型的某个部分中定义其签名，而在该类型的另一个部分中定义其实现。`partial` 方法使类设计者能够提供方法钩子（类似于事件处理程序），开发人员可以决定是否实现这些钩子。如果开发人员未提供实现，编译器将在编译时移除签名。分部方法需满足以下条件：

> * 分部类型两个部分中的签名必须匹配。
> * 方法必须返回 `void`。
> * 不允许使用访问修饰符或特性。分部方法隐式为私有。

代码清单 1-53 提供了一个示例，展示了分部方法在分部类的两个部分中定义。

***代码清单 1-53.** 分部方法示例*

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main()
        {
            A anObject = new A();
        }
    }

    public partial class A
    {
        public A() { MethodOfA("Partial method"); }
        partial void MethodOfA(string s);
    }

    /* This part can be in a separate file. */
    public partial class A
    {
        partial void MethodOfA(String s) { Console.WriteLine("{0}", s); }
    }
}
```

该程序将产生以下输出：

```
Partial method
```

### 扩展方法和匿名方法

扩展方法和匿名方法将在第 4 章中详细讨论。

#### 属性

属性是字段的自然扩展。两者都是具有关联类型的命名成员，并且访问字段和属性的语法相同。然而，与字段不同的是，属性不表示存储位置。相反，属性具有访问器，用于指定读取或写入其属性值时要执行的语句。图 1-17 演示了属性声明的可能形式。

![images](img/9781430248606_Fig01-17.jpg)

***图 1-17.** 属性声明的可能形式*

以下代码作为示例：

```csharp
public class Person
{
    private string address;
    public string Name              /* Implicit property declaration */
    {
        get;
        set;
    }
    public string Address
    {
        get { return address; }       /* get accessor*/
        set { address = value; }      /* set accessor*/
    }
}
```

### 索引器

*索引器*是一种成员，它使对象能够像数组一样被索引。索引器的声明类似于属性，只是成员名称是 `this`，后跟写在分隔符 `[` 和 `]` 之间的参数列表。图 1-18 演示了索引声明的可能形式。

![images](img/9781430248606_Fig01-18.jpg)

***图 1-18.** 索引器声明的可能形式*

代码清单 1-54 给出了一个使用索引器的示例。

***代码清单 1-54.** 索引器示例*

```csharp
using System;
namespace Ch01
{
    public delegate void EventHandler(string name);

    class Program
    {
        static void Main(string[] args)
        {
            Planets planets = new Planets();
            for (int i = 0; i <= 8; ++i)
                Console.Write("{0}\t",planets[i]);
            Console.ReadLine();
        }
    }

    public class Planets
    {
        private string[] nameOfThePlanets =
            { "Sun", "Mercury", "Venus", "Earth", "Mars", "Jupiter",
              "Saturn", "Uranus", "Neptune" };

        public string this[int index]
        {
            get
            {
                return nameOfThePlanets[index];
            }
            set
            {
                nameOfThePlanets[index] = value;
            }
        }
    }
}
```

该程序将产生以下输出：

```
Sun     Mercury Venus   Earth   Mars    Jupiter Saturn  Uranus  Neptune
```

### 自动实现的属性

当属性被指定为自动实现的属性时，C# 编译器会为该属性插入一个隐藏的后备字段，并实现访问器以读取和写入该后备字段。代码清单 1-55 提供了一个展示自动实现属性的示例。

***代码清单 1-55.** 自动实现属性示例*

```csharp
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Book aBook = new Book
            {
                Name = "Expert C# 5.0: with the .NET 4.5 Framework"
            };
        }
    }
    public class Book
    {
        public Book()
        { Name = default(string); }

        public string Name
        { get; set; }
    }
}
```

当 C# 编译器编译代码清单 1-55 中的代码时，它会为 `Name` 属性添加额外的字段 `<Name>k_BackingField`。这将在第 5 章中深入探讨。

## 结构体

`Struct`（结构体）是既可包含数据成员又可包含函数成员的数据结构，但与类不同的是，它们是值类型，不需要堆分配。`struct` 类型的变量直接存储结构体的数据。图 1-19 演示了 C# 中可能的 `struct` 声明。

![images](img/9781430248606_Fig01-19.jpg)

***图 1-19.** 结构体声明的可能形式*

清单 1-56 给出了一个 `struct` 的示例。

```csharp
public struct Point
{
    public const int ZeroPoint = 0;    /* 常量声明 */
    public int X;                      /* 字段声明 */
    public int Y;                      /* 字段声明 */
    private int length;
    public Point(int x, int y)         /* 非无参构造函数 */
    {
        X = x; Y = y;
        length = X + Y;
    }
    public string ToString()           /* 方法声明 */
    {
        return "X" + X + "\n Y:" + Y;
    }
    public int PointLength             /* 只读属性声明 */
    {
        get { return length; }
    }
}
```

## 事件

*事件* 用作成员，用于向对象或类提供通知。图 1-20 演示了事件的可能声明。

![images](img/9781430248606_Fig01-20.jpg)

***图 1-20.** 接口声明的可能形式*

清单 1-57 给出了 C# 中事件的示例。

```csharp
using System;

namespace Ch01
{
    public delegate void EventHandler(string name);
    class Program
    {
        static void Main(string[] args)
        {
            Book book = new Book();
            book.ShowBookName += new EventHandler(book_ShowBookName);
            book.Name = "Expert C# 5.0 with .NET Framework 4.5";
            Console.WriteLine(book.Name);
        }

        static void book_ShowBookName(string name)
        {
            Console.WriteLine(name);
        }
    }

    public class Book
    {
        public event EventHandler ShowBookName;
        private string name;

        public string Name
        {
            set
            {
                BookEventArgs eventArgs = new BookEventArgs()
                {
                    BookName = "Book name updated...."
                };
                name = value;
                OnNameChanged(eventArgs);
            }
            get
            {
                return name;
            }

        }

        protected virtual void OnNameChanged(BookEventArgs args)
        {
            EventHandler handler = ShowBookName;
            if (handler != null)
            {
                handler(args.BookName);
            }
        }
    }
    public class BookEventArgs : EventArgs
    {
        public string BookName { get; set; }
    }

}
```

在清单 1-57 中，使用了 `event` 关键字来定义事件，并产生以下输出：

```
Book name updated....
Expert C# 5.0 with .NET Framework 4.5
```

第 8 章将详细探讨 `event`。

## 接口

*接口* 定义的是约定或规范，而非其成员的实现。当类或结构体实现接口时，它必须实现接口的所有成员。图 1-21 演示了接口的可能声明。

![images](img/9781430248606_Fig01-21.jpg)

***图 1-21.** 接口声明的可能形式*

清单 1-58 展示了接口的示例。

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Calculator calculator = new Calculator();
            Console.WriteLine(calculator.Add(10, 10));      /* 20 */
            Console.WriteLine(calculator.Sub(10, 10));      /* 0 */
            Console.WriteLine(calculator.Mul(9, 7));        /* 63 */
        }
    }

    /* 接口定义 */
    interface IAddition  { int Add(int a, int b);} /* 接口声明 */
    interface IExAddition{ int Add(int a, int b);} /* 接口声明 */
    interface ISubtraction{ int Sub(int a, int b);}/* 接口声明 */
    interface IMultiplication :IAddition                 { int Mul(int a, int b);  }
    /* 扩展接口声明 */

    /* 接口实现 */
    public class Calculator :
        IAddition,
        ISubtraction,
        IMultiplication,
        IExAddition
    /* 多接口实现 */
    {
        public int Add(int a, int b) { return a + b; }

        int IExAddition.Add(int a, int b)
        /* 显式接口实现 */
        { return 100 + a + b; }

        public int Sub(int a, int b) { return a > b ? a - b : b - a; }

        public int Mul(int a, int b)
        {
            var result = 0;
            for (int i = 0; i < a; ++i)
                result += Add(0, b);
            return result;
        }
    }
}
```

该程序将产生以下输出：

```
20
0
63
```

在清单 1-58 中，定义了 `IAddition`、`IExAddition`、`ISubtraction` 和 `IMultiplication` 接口。`IMultiplication` 接口派生自 `IAddition` 接口，这个概念称为“C# 中的接口扩展”。`Calculator` 类实现了 `IAddition`、`IExAddition`、`ISubtraction` 和 `IMultiplication` 接口。由于 `IAddition` 和 `IExAddition` 接口在 `Add` 方法上存在冲突，`Calculator` 类显式实现了 `IExAddition` 方法。当类默认实现接口时，接口成员是密封的。若要重写任何成员，需要将该成员标记为 `virtual` 或 `abstract`。清单 1-59 给出了这方面的示例。

```csharp
using System;
namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            Calculator calculator = new ScientificCalculator();
            Console.WriteLine(calculator.Add(10, 10));     /* 120 */
        }
    }

    /* 接口声明 */
    interface IAddition { int Add(int a, int b); }                

    /* 接口实现 */
    public class Calculator : IAddition                            
    {
        public virtual int Add(int a, int b) { return a + b; }
    }

    public class ScientificCalculator : Calculator
    {
        public override int Add(int a, int b) { return 100 + a + b; }
    }
}
```

该程序将产生以下输出：

```
120
```

## 枚举

`enum` 类型包含一组命名常量。图 1-22 展示了枚举可能的声明形式。

![images](img/9781430248606_Fig01-22.jpg)

***图 1-22.** 枚举声明的可能形式*

清单 1-60 中的示例声明了一个名为 `Planets` 的 `enum` 类型，包含九个常量值，例如 `Sun`、`Mercury`、`Venus`、`Earth`、`Mars`、`Jupiter`、`Saturn`、`Uranus` 和 `Neptune`。

***清单 1-60.** 枚举使用示例*

```
using System;
namespace Ch01
{
    class Program
    {
        public enum Planets
        {
            Sun,
            Mercury,
            Venus,
            Earth,
            Mars,
            Jupiter,
            Saturn,
            Uranus,
            Neptune
        }
        static void Main()
        {
            DisplayInformation(Planets.Earth);
            DisplayInformation(Planets.Mars);
            DisplayInformation(Planets.Jupiter);
        }
        static void DisplayInformation(Planets planets)
        {
            switch (planets)
            {
                case Planets.Earth:
                    Console.WriteLine("Third planet from the Sun");
                    break;
                case Planets.Mars:
                    Console.WriteLine("The fourth planet from the Sun");
                    break;
                default:
                    Console.WriteLine("Please provide valid Planet name");
                    break;
            }
        }
    }
}
```

该程序将产生以下输出：

```
Third planet from the Sun
The fourth planet from the Sun
Please provide valid Planet name
```

第 6 章 将详细探讨 `enum`。

## 委托

`delegate` 类型表示对具有特定参数列表和返回类型的方法的引用。委托使得可以将方法视为可赋值给变量并作为参数传递的实体。图 1-23 展示了委托可能的声明形式。

![images](img/9781430248606_Fig01-23.jpg)

***图 1-23.** 委托声明的可能形式*

委托类似于其他一些语言（例如 C、C++）中的函数指针概念，但与函数指针不同的是，委托是面向对象且类型安全的。清单 1-61 声明并使用了一个名为 `function` 的 `delegate` 类型。

***清单 1-61.** 委托示例*

```
using System;
namespace Ch01
{
    /* 一个委托，它将封装一个接受两个参数并返回 int 的方法 */
    delegate int BinaryOperation(int x, int y);

    class Program
    {
        static void Main(string[] args)
        {
            Calculate(Add, new Tuple<int, int>(10, 10));       /* 20  */
            Calculate(Sub, new Tuple<int, int>(10, 10));       /*  0  */
            Calculate(Sub, new Tuple<int, int>(1, 10));        /*  9  */
        }

         static void Calculate(
                     BinaryOperation binaryOperation, Tuple<int, int> data)
        {
            Console.WriteLine(binaryOperation(data.Item1, data.Item2));
        }

        static int Add(int x, int y)
        {
            return x + y;
        }

        static int Sub(int x, int y)
        {
            return x > y ? x - y : y - x;
        }
    }
}
```

该程序将产生以下输出：

```
20
0
9
```

第 7 章 将详细探讨委托。在 清单 1-61 中，使用了 `Tuple` 类来表示一组值。`tuple`（元组）是在 C# 4.0 中引入的，是一种具有特定数量和元素序列的数据结构。它用于表示一组值或从方法中返回多个值。

## 异常

程序由一系列指令组成，这些指令根据给定的数据（如果有）执行特定操作以产生预期的操作结果。在执行时，如果指令无法基于提供的数据执行其操作，它将针对该操作引发异常，以让用户知道这种意外行为。清单 1-62 展示了一个示例，当系统无法执行除法运算时抛出异常。

***清单 1-62.** `Division` 操作示例*

```
using System;

namespace Ch01
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 10, b = 0;
            Division div = new Division();
            Console.WriteLine("{0}/{1}={2}", a, b, div.Divide(a, b));
        }

        public class Division
        {
            public int Divide(int a, int b)
            {
                return a / b;
            }
        }
    }
}
```

清单 1-45 中的程序旨在根据通过参数 `a`、`b` 传递的数据执行除法运算。对于 `a = 10,` `b = 0;` 的除法运算将产生异常：

```
Unhandled Exception: System.DivideByZeroException: Attempted to divide by zero. at Ch01.Program.Division.Divide(Int32 a, Int32 b) in J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch01\Program.cs:line 18 at Ch01.Program.Main(String[] args) in J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch01\Program.cs:line 11
```

在程序中使用 `try`、`catch` 和 `finally` 语句处理异常。第 13 章 将详细探讨异常。

## 总结

在本章中，我们学习了 C# 编译过程以及 JITTER 如何将 IL 代码实时编译为本机代码，从而使操作系统能够理解程序。你已经探索了 C# 语言的词法元素，如标识符、关键字和注释。你学习了值类型和引用类型以及如何使用这些类型，并且了解了参数以及如何在方法调用之间以多种不同方式使用它们传递数据。我们详细分析了 `this` 关键字，以理解 CLR 如何将 `this` 关键字的值作为参数传递的一部分。

你已经学习了 C# 程序中使用的不同类型的语句，例如空语句、表达式语句、选择语句（如 `if`、`switch`）、迭代语句（如 `while`、`do`、`for` 和 `foreach`）、跳转语句（如 `break`、`continue`）、`goto` 语句，以及 `try`、`using`、`lock` 和 `yield` 语句。

本章还探讨了类、类的类型、类中的字段、方法、属性、索引、结构、事件、接口、委托和异常。有了这些基础，我们将进入下一章，详细研究 C# 对象在内存中的情况。

## 第 2 章

![images](img/3squ.jpg)

## C# 对象在内存中

本章探讨 C# 对象及其与内存中堆栈和堆的关系。值类型的生命周期存在于堆栈中，而引用类型存在于堆中。我将使用 `windbg.exe` 程序对此进行解释，并讨论 CLR 执行任何 .NET 应用程序时内存的不同部分。

最后，本章将在执行程序时通过检查堆栈和堆内存来讨论装箱和拆箱。

## .NET 应用程序中的内存

在 .NET 中，当应用程序运行时，CLR 会使用两种内存——堆栈和堆——来存储值类型和引用类型。CLR 使用堆栈内存存储与方法相关的信息，这称为执行方法时的*方法状态*，并使用堆内存存储应用程序范围内的信息。在方法状态部分，CLR 存储局部变量、参数以及方法执行完毕后的返回地址。在堆内存中，CLR 存储应用程序使用的所有对象（大小对象）以及 JIT 编译后的代码（由即时编译器 [JIT] 编译的代码）。CLR 在 .NET 中执行托管应用程序时，会分配四个堆内存区域用于存储：

> *   *代码堆*：代码堆存储经过 JIT 编译后的实际本机代码指令。
> *   *小对象堆*（SOH）：CLR 将在 SOH 中存储大小小于 85kB 的已分配对象。
> *   *大对象堆*（LOH）：LOH 存储大于 85kB 的已分配对象。
> *   *进程堆*：进程堆存储与进程相关的信息。

当 CLR 开始执行程序时，它会为进程堆、JIT 代码堆、垃圾回收器 (GC) 堆和 LOH 分配内存，这些内存被组织到系统、共享和默认应用程序域中。图 2-1 展示了 CLR 在执行 .NET 应用程序时分配的内存，如清单 2-1 所示。

***清单 2-1.** 一个 C# 程序示例*

```csharp
using System;

namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            Person aPerson = new Person()
            {
                Name = "A"
            };
        }
    }
    public class Person
    {
        public string Name { get; set; }
    }
}
```

当 CLR 执行如清单 2-1 所示的程序时，它需要为 `Program` 类的方法维护一个堆栈，为引用对象维护一个堆，等等。因此 CLR 会在运行时为清单 2-1 中的程序分配内存，如图 2-1 所示。

![图片](img/9781430248606_Fig02-01.jpg)

***图 2-1.** .NET 应用程序中的内存区域*

在 .NET 堆中，CLR 通过存储应用程序所需的引用类型实例和应用程序状态来管理一系列地址，以跟踪程序的执行。在 C# 类中，当定义方法来执行这些方法时，CLR 会存储局部变量以处理其任务、参数（如果有）以从调用方获取数据，以及返回给调用方的方法输出数据。它还需要保存信息以返回到执行点（通过地址）。.NET 使用一种名为 `Stack` 的数据结构来跟踪所有这些信息。

![图片](img/square.jpg) 通过 `windbg.exe` 提取的内存信息在本地运行时可能有所不同。

## 堆栈

`Stack` 是 CLR 执行某个方法时该方法的本地或本机存储表。`Stack` 的生命周期始于 CLR 指示执行特定方法之时。CLR 将作为参数传入的数据填充到 `Stack` 表的 `Parameters` 部分，并将对象引用的地址（调用方法所属的位置）存储在此变量中（由 CLR 作为方法调用的一部分提供），静态类除外。它将方法的局部变量存储在方法堆栈的 `LOCALS` 部分。除此之外，CLR 还在方法执行完毕时存储返回地址。

下面是一个有助于解释堆栈概念的示例。在清单 2-2 中，`Program` 类实例化了一个 `TestClass` 的实例，并通过该实例调用 `TestMethod`。因此，CLR 执行以下代码时会发生两个方法调用：我们将调用 `Main` 方法和从 `Main` 方法派生的 `TestMethod`。

***清单 2-2.** 程序中使用堆栈容器的示例*

```csharp
namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            TestClass testClass = new TestClass();
            testClass.TestMethod(10);
        }
    }

    public class TestClass
    {
        public int TestMethod(int a)
        {
            return a + a;
        }
    }
}
```

CLR 必须跟踪 `Main` 方法和 `TestClass` 的 `TestMethod` 的信息，因此它会在开始执行 `Main` 方法时创建一个堆栈。当执行继续并看到

`testClass.TestMethod(10);`

这行代码时，CLR 将在 `Main` 方法的堆栈之上创建另一个堆栈，以保存 `TestMethod` 方法的相关信息。`Main` 和 `TestMethod` 的堆栈将堆叠在一起，`Main` 方法的堆栈位于底部，因为它最先被调用，以此类推。

如果使用 `windbg.exe` 工具调试清单 2-2 并执行 `clrstack` 命令，可以看到 `Main` 和 `TestMethod` 的堆栈信息。图 2.2 解释了 `Program` 类的 `Stack` 容器在执行模式下的使用情况。

![图片](img/square.jpg) `clrstack`：在 `windbg.exe` 工具中用于确定托管应用程序中的堆栈跟踪方法。

![图片](img/9781430248606_Fig02-02.jpg)

***图 2-2.** 执行模式下 Program 类的堆栈容器*

从图 2-2 可以清楚地看到 CLR 开始执行程序时 `Main` 方法的堆栈状态。在 `Main` 方法的 `Stack` 中，CLR 在 `Parameters` 部分维护传递给 `Main` 方法的参数，并在 `LOCALS` 部分维护存放 `TestClass` 的 `testClass`（`0x01fdb64c`）实例的地址（`0x0024ec8c`）。

`TestMethod` 的生命周期尚未开始，因为 CLR 尚未调用它来执行。CLR 尚未为 `TestMethod` 创建堆栈。一旦 CLR 开始执行 `TestMethod`，它将创建一个堆栈并将其放在 `Main` 方法堆栈的顶部，如图 2-2 所示。在 `TestMethod` 方法的堆栈中，CLR 将 `a` 和 `this` 参数的值存储在 `Parameters` 部分，并将操作 `a+a=20`（十六进制 `0x14`）的结果存储在方法堆栈的 `LOCALS` 部分。当 CLR 完成 `TestMethod` 的执行时，`TestMethod` 的堆栈将结束，CLR 将程序指针传回 `Main` 方法。如果应用程序有多个线程，则每个线程都有自己的堆栈。


方法的栈生命周期在方法执行结束时结束，但如果该方法调用了另一个方法，CLR 会保持该方法的栈存活。在被调用的方法执行完毕之前，CLR 会为调用方方法保持栈的存活。例如，CLR 执行方法 `A`，而 `A` 又调用了方法 `B`，则在 `B` 执行完成之前，CLR 会保持方法 `A` 的栈生命周期。递归就是这种情况的一个实际示例。使用递归算法计算阶乘的示例如列表 2-3 所示。

***列表 2-3. 阶乘递归算法示例***

```csharp
namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            Math fc = new Math();
            var result = fc.Factorial(3);
        }
    }

    public class Math
    {
        public int Factorial(int a)
        {
            if (a <= 1)
                return a;
            else
                return a * Factorial(a - 1);
        }
    }
}
```

图 2.3 演示了执行模型以及栈的创建与生命周期。

![images](img/9781430248606_Fig02-03.jpg)

***图 2-3. 方法调用中的栈生命周期***

从图 2-3 可以看出，CLR 为 `Main` 方法以及每次调用 `Factorial` 方法时都会分配 `Stack`。这些栈会相互叠放。CLR 会保持这些 `Stack` 存活，直至对应的方法执行完成。图 2-3 还展示了 CLR 一旦完成某个方法的执行，就会从栈容器的顶部移除该方法的 `Stack`。

## 堆

.NET 中的堆用于存储所有引用类型，例如：

> *   类（Class）
> *   接口（Interface）
> *   委托（Delegate）
> *   字符串（String）
> *   对象实例

CLR 将引用类型的实例存储在大对象堆（LOH）或小对象堆（SOH）中，具体取决于对象的大小。当 CLR 实例化任何引用类型时，会在堆上进行实例化，并为其分配一个地址，该地址指向栈或引用此引用类型实例的位置。列表 2-4 是一个引用类型实例化以及程序执行期间相关堆的示例。

***列表 2-4. 一个将 TestClass 对象放入堆的示例***

```csharp
namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            TestClass testClass = new TestClass();
        }
    }

    public class TestClass
    {
    }
}
```

尽管 CLR 在 `Main` 方法中执行上述程序，但它会创建 `TestClass` 的实例（`testClass`）并将其存储在堆中，并为其分配一个地址（例如 `0x0184b64c`，通过 `windbg.exe` 调试时，你的机器上地址可能不同），如图 2-4 所示。

![images](img/9781430248606_Fig02-04.jpg)

***图 2-4. 栈和堆的组合，展示 CLR 如何在堆中存储对象***

该地址（`0x0184b64c`）稍后将用于从应用程序（例如从 `Main` 方法）访问该对象。图 2-4 演示了 CLR 执行如下语句时：

`TestClass testClass = new TestClass();`

它在堆上创建 `TestClass` 的实例，并在堆中为该实例分配一个地址（`0x0184b64c`），同时将该地址放入 `Main` 方法的栈中以供访问。要进一步探索这一点，你可以使用 `windbg.exe` 调试上述代码生成的可执行文件，并运行 `clrstack` 命令，该命令将输出关于 `Main` 方法栈的局部变量中存储的栈和内存地址的以下信息（本地调试时地址可能不同）：

```text
0:000> !clrstack -a
OS Thread Id: 0x158c (0)
Child SP IP       Call Site
0015f238 003d00a9 Ch02.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\Program.cs @ 8]
    PARAMETERS:
        args (0x0015f240) = 0x0184b63c
    LOCALS:
0x0015f23c = 0x0184b64c /* TestClass 的地址 */

0015f474 540121db [GCFrame: 0015f474]
```

从这段代码可以看到，栈中 `LOCALS` 部分的地址 `0x0015f23c` 存储了一个引用类型实例（本例中是 `TestClass`）的地址（`0x0184b64c`）。要了解 `windbg.exe` 中该对象的更多信息，可以使用 `dumpobj` 命令并附上地址 `0x0184b64c`，该命令将输出关于 `TestClass` 的以下信息（本地调试时地址同样可能不同）：

```text
0:000> !dumpobj 0x0184b64c
Name: Ch02.TestClass
MethodTable:    00343884
EEClass:        00341494
Size:           12(0xc) bytes
File:           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\bin\Debug\Ch02.exe
Fields:
None
```

这展示了 CLR 在堆上实例化引用类型，并使用栈中该对象的地址来访问它。



## 值类型和引用类型

在.NET 中，CLR 会将值类型存储在栈上，除非对值类型执行装箱操作，此时装箱后的类型将被存储在堆上。引用类型则始终存储在堆上。

让我们深入探究，如清单 2-5 所示，其中使用`byte`、`int`、`float`、`long`、`bool`、`char`、`IntPtr`和`string`声明值类型变量。`ReferenceType`类用于声明引用类型变量，以展示 CLR 在运行时将此类型存储于何处。

清单 2-5. 值类型和引用类型示例

```csharp
using System;

namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            byte        aByte      = 1;
            int         aInt       = 10;
            float       aFloat     = 10.5f;
            long        aLong      = 10;
            bool        aBool      = true;
            char        aChar      = 'C';
            IntPtr      aIntPtr    = IntPtr.Zero;
            string      aString     = "string literal";

            ReferenceType referenceType = new ReferenceType();

            Console.WriteLine("Finish the execution");
        }
    }

    public class ReferenceType { }
}
```

根据清单 2-5，CLR 将`Main`方法中的所有值类型分配到栈上，而`ReferenceType`类的实例（在堆上实例化）则将其地址存储在`Main`方法的栈中，以便在需要时通过`Main`方法使用。

接下来，我们使用`windbg.exe`执行上述程序，探索栈和堆的状态。在此测试中，可以在`windbg.exe`工具中使用`clrstack -a`命令，该命令将产生以下输出（本地调试时地址可能不同）：

```
0:000> !clrstack -a
OS Thread Id: 0x1148 (0)
Child SP IP       Call Site
001af084 002e0123 Ch02.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\Program.cs @ 20]
    PARAMETERS:
        args (0x001af0b0) = 0x01f9b63c
    LOCALS:
0x001af0ac = 0x00000001 // 1
0x001af0a8 = 0x0000000a // 10
0x001af0a4 = 0x41280000 // 10.5f
0x001af09c = 0x0000000a // 10
0x001af098 = 0x00000001 // true
0x001af094 = 0x00000043 // 'C'
0x001af090 = 0x00000000 // IntPtr.Zero
0x001af08c = 0x01f9b64c // instance of the String
0x001af088 = 0x01f9b6b0 // instance of the ReferenceType

001af2e4 52b721db [GCFrame: 001af2e4]
```

从这个输出可以看出，所有值类型都以各自类型的字面值存储在`Main`方法的栈中，例如`0x00000001`表示 1，`0x0000000a`表示 10，`0x41280000`表示 10.5f，`0x0000000a`表示 10，`0x00000001`表示 true，`0x00000043`表示 C，`0x00000000`表示作为相关类型字面值存储的`IntPtr.Zero`。引用类型实例，例如字符串和`ReferenceType`对象，则存储在栈中：`aString`变量的地址为`0x01f9b64c`，`ReferenceType`的地址为`0x01f9b6b0`。

下一步，我们将查找存储在堆上`0x01f9b64c`和`0x01f9b6b0`地址处的对象详细信息。如果从堆中查看`0x01f9b64c`地址，可以看到堆以如下信息维护对象信息（本地调试时地址可能不同）：

```
0:000> !dumpobj 0x01f9b64c
Name: System.String
MethodTable:    520bf9ac
EEClass:        51df8bb0
Size:           42(0x2a) bytes
File:           C:\Windows\Microsoft.NET\assembly\GAC_32\mscorlib\v4.0_4.0.0.0__b77a5c561934e089\mscorlib.dll
String:      string literal
Fields:
MT           Field     Offset      Type             VT       Attr       Value    Name
520c2978     40000ed   4           System.Int32     1        instance   14       m_stringLength
520c1dc8     40000ee   8           System.Char      1        instance   73       m_firstChar
520bf9ac     40000ef   8           System.String    0        shared     static   Empty
    >> Domain:Value  00380c58:01f91228 <<
```

```
0:000> !dumpobj 0x01f9b6b0
Name:           Ch02.ReferenceType
MethodTable:    00233884
EEClass:        002314a4
Size:           12(0xc) bytes
File:           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\bin\Debug\Ch02.exe
Fields:
None
```

因此，地址`0x01f9b64c`指向字符串对象的实例，而`0x01f9b6b0`指向堆中`ReferenceType`的实例。


## 实例化对象

在 .NET 中实例化一个类型时，它会成为该类型在内存中表示形式的一个对象。你可以使用 .NET 中的 `new` 关键字来实例化引用类型的一个实例。通过下面的程序，你可以了解 CLR 是如何实例化 `class`、`interface` 或 `struct` 类型的，如清单 2-6 所示。

***清单 2-6.** 实例化示例*

```
namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            int aInt = 2012;
            TestClass aTestClass = new TestClass();
            AInterface aInterfaceImplementation = new InterfaceImplementation();
            AStruct aAStruct = new AStruct();
        }
    }

    public class TestClass
    {
        public void TestMethod() {/* 代码已省略 */}
    }

    public interface AInterface
    {
        void AMethod();
    }

    public class InterfaceImplementation : AInterface
    {
        public void AMethod() {/* 代码已省略 */}
    }

    public struct AStruct
    {
        public int ANumber { get; set; }
    }
}
```

我们可以使用 `ildasm.exe` 将该代码反编译为 IL 代码，如清单 2-7 所示。

***清单 2-7.** 程序的 IL 代码*

```
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
    /* 代码已省略 */
    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 1
        .locals init (
            [0] int32 aInt,
            [1] class Ch02.TestClass aTestClass,
            [2] class Ch02.AInterface aInterfaceImplementation,
            [3] valuetype Ch02.AStruct aAStruct)

        L_0000: nop
        L_0001: ldc.i4 0x7dc
        L_0006: stloc.0

        /* CLR 在堆上创建 TestClass 的实例，
         * 并将该实例的地址存储到此 Main 方法的局部栈位置 1 中 */

        L_0007: newobj instance void Ch02.TestClass::.ctor()
        L_000c: stloc.1

        /* CLR 在堆上创建 InterfaceImplementation 的实例，
         * 并将该实例的地址存储到此 Main 方法的局部栈位置 2 中 */

        L_000d: newobj instance void Ch02.InterfaceImplementation::.ctor()
        L_0012: stloc.2

        /* CLR 将使用 ldloca 指令加载 aAStruct 的本地地址，
         * 并使用 initobj 指令为该地址初始化默认值 */

        L_0013: ldloca.s aAStruct
        L_0015: initobj Ch02.AStruct
        L_001b: ret
    }
}
```

从清单 2-7 中的代码（`L_0007`）可以看出，CLR 使用了 `newobj` IL 指令：

> * 它分配与 `.ctor` 关联的类的一个新实例，并将新实例中的所有字段初始化为 0（对于值类型）或 `null`（对于引用类型）。
> * CLR 使用给定的参数以及新创建的实例调用构造函数，并将初始化后的对象引用压入栈中。

![images](img/square.jpg)`.ctor`：这指的是 IL 中的构造函数。在第 15 章的“使用 `ildasm.exe` 探索 `.ctor` 和 `.cctor`”一节中，有关于 `.ctor` 和 `.cctor` 的讨论。

因此，当上述代码通过 CLR 执行时，它会在堆上实例化引用类型并为其分配一个地址。然后，CLR 将该地址分配回栈中，以便后续访问。让我们查看 `TestClass` 和 `InterfaceImplementation` 的堆，如下代码所示：

```
0:000> !dumpheap -type TestClass
  Address        MT              Size
01d2b91c        00133938        12
total 0 objects
Statistics:
MT              Count    TotalSize     Class Name
00133938        1        12            Ch02.TestClass
Total 1 objects
```

```
0:000> !dumpheap -type InterfaceImplementation
  Address        MT     Size
01d2b928 00133a10     12
total 0 objects
Statistics:
MT             Count       TotalSize     Class Name
00133a10        1          12            Ch02.InterfaceImplementation
Total 1 objects
```

`TestClass` 和 `InterfaceImplementation` 位于堆上，CLR 为 `TestClass` 的实例分配地址 `01d2b91c`，为 `InterfaceImplementation` 类分配地址 `01d2b928`。图 2-5 展示了 CLR 将 `TestClass` 和 `InterfaceImplementation` 的实例分别存储在堆上的 `01d2b91c` 和 `01d2b928` 地址，并将这些地址存储到 `Main` 方法的栈中。

![images](img/9781430248606_Fig02-05.jpg)

***图 2-5.** 引用类型的实例与堆和栈*

当我们检查 `Main` 方法的栈时，可以看到 `0x01d2b91c` 和 `0x01d2b928` 已被存储为局部变量。

```
0:000> !clrstack -a
OS Thread Id: 0x7b8 (0)
Child SP IP       Call Site
002af098 003800e1 Ch02.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch02\Program.cs @ 13]
    PARAMETERS:
        args (0x002af0b0) = 0x01d2b90c
    LOCALS:
        0x002af0ac = 0x000007dc  /* int 2012 的字面量 */
        0x002af0a4 = 0x01d2b91c  /* TestClass 的地址 */
        0x002af0a0 = 0x01d2b928  /* InterfaceImplementation 的地址 */
        0x002af0a8 = 0x00000000
002af2e4 673621db [GCFrame: 002af2e4]
```

以及对象信息：

```
0:000> !dumpobj 0x01d2b91c
Name:           Ch02.TestClass
MethodTable:    00133938
EEClass:        0013159c
Size:           12(0xc) bytes
File:           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\bin\Debug\Ch02.exe
Fields:
None
```

```
0:000> !dumpobj 0x01d2b928
Name:           Ch02.InterfaceImplementation
MethodTable:    00133a10
EEClass:        00131608
Size:           12(0xc) bytes
File:           J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\bin\Debug\Ch02.exe
Fields:
None
```

从这个实验中可以看出，`struct` 不会在堆上实例化（除非你将 `struct` 装箱），因此它没有引用。你可以从 IL 中看到，它是使用 `initobj` 指令创建的，该指令使用默认值初始化 `struct` 局部变量的地址。

## 装箱和拆箱

*装箱*是指 CLR 将值类型（例如 `int`、`float`、`long` 等）包装成 `System.Object` 类型实例，或者更具体地说，包装成相关类型实例的过程。例如，将 `int` 类型的值转换成 `System.Int32` 类型，而反向操作则得到值类型，这个过程称为*拆箱*。清单 2-8 给出了一个示例，其中声明了一个 `int` 类型的变量 `aInt`。

***清单 2-8.** 装箱和拆箱示例*

```csharp
using System;

namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            int aInt = 2012;
            string aStringLiteral = "Expert C# 5.0: with the .NET 4.5 Framework";
            TestClass testClass = new TestClass();

            Console.WriteLine("{0} {1}.",
                testClass.CastingString(aStringLiteral),
                testClass.BoxInt(aInt));
        }
    }

    public class TestClass
    {
        public int BoxInt(object aInt)
        {
            int unboxedInt = 0;
            unboxedInt = (int)aInt;
            return unboxedInt;
        }

        public string CastingString(object aStringLieteral)
        {
            string unboxedString = string.Empty;
            unboxedString = (string)aStringLieteral;
            return unboxedString;
        }
    }
}
```

该程序将产生以下输出。

```
Expert C# 5.0: with the .NET 4.5 Framework.
```

在 `TestClass` 中，`BoxInt` 方法接受一个 `object` 类型的输入。当执行

`testClass.BoxInt(aInt);`

语句时，CLR 会将 `aInt` 变量转换为 `System.Int32` 类型的实例，该实例将保存值 `2012`，并将这个对象传递给 `BoxInt` 方法。清单 2-9 展示了通过 `ildasm.exe` 提取的 清单 2-8 所生成的 IL 代码。

***清单 2-9.** Program 类的 IL 代码*

```asm
.class private auto ansi beforefieldinit Program
    extends [mscorlib]System.Object
{
**        /* 代码已省略 */**

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 4
        .locals init (
            [0] int32 aInt,
            [1] string aStringLiteral,
            [2] class Ch02.TestClass testClass)

**        /* 代码已省略 */**
        L_001f: ldloc.2
**        /* 将局部变量位置 0 的值加载到计算栈上 */
        L_0020: ldloc.0

**        /* CLR 将实例化 System.Int32 类型，
        * 并根据装箱指令将计算栈顶的值存储到该实例中。 */
        L_0021: box int32

        L_0026: callvirt instance int32 Ch02.TestClass::BoxInt(object)
        L_002b: box int32
        L_0030: call void [mscorlib]System.Console::WriteLine(string, object, object)
        L_0035: nop
        L_0036: ret
    }
}
```

从 清单 2-9 的 IL 代码可以看出，在运行时，CLR 会将 `Main` 方法栈中局部变量区域的值加载到 `L_0020` 标签处的计算栈上。在执行 `L_0021` 的 IL 指令时，CLR 会使用计算栈的栈顶值实例化一个 `System.Int32` 的实例。图 2-6 演示了装箱过程。

![images](img/9781430248606_Fig02-06.jpg)

***图 2-6.** 执行装箱操作时的栈和堆状态*

从 图 2-6 可以看出，在 `BoxInt` 方法的栈中，`aInt` 变量保存着堆中对象的地址（`0x01f9b968`），该对象由 IL 装箱指令创建，并保存着值 `2012`。如果在 `windbg.exe` 中查看地址 `0x01f9b968`，你会看到该对象的内存信息，例如：

```
0:000> !dumpobj 0x01f9b968
Name:           System.Int32
MethodTable:    79332978
EEClass:        79069cf4
Size:           12(0xc) bytes
File:           C:\Windows\Microsoft.NET\assembly\GAC_32\
                mscorlib\v4.0_4.0.0.0__b77a5c561934e089\mscorlib.dll
Fields:
MT      Field           Offset  Type            VT      Attr         Value     Name
79332978  400046b       4       System.Int32    1       instance     2012      m_value
```

`Main` 方法的栈信息显示，`LOCALS` 部分的 `aInt` 变量保存着地址 `0x01f9b968`。

```
0:000> !clrstack -a
OS Thread Id: 0x1618 (0)
Child SP IP       Call Site
0016eea4 003e0244 Ch02.TestClass.BoxInt(System.Object) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch02\Program.cs @ 22]
    PARAMETERS:
        this (0x0016eeb0) = 0x01f9b95c
aInt (0x0016eea4) = 0x01f9b968 /* 存储在堆上的对象 */
    LOCALS:
        0x0016eeac = 0x00000000
        0x0016eea8 = 0x00000000

0016eebc 003e010d Ch02.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\
BookExamples\Ch02\Program.cs @ 12]
    PARAMETERS:
        args (0x0016eef0) = 0x01f9b90c
    LOCALS:
0x0016eeec = 0x000007dc /* 2012 */
        0x0016eee4 = 0x01f9b91c
        0x0016eee0 = 0x01f9b95c

0016f120 673621db [GCFrame: 0016f120]
```

在拆箱时，CLR 会从已装箱的对象中获取值，并为同一个装箱类型初始化一个字面值。例如，如 清单 2-8 所示，`aInt` 的拆箱类型是 int32。TestClass 的反编译 IL 代码如 清单 2-10 所示。

***清单 2-10.** TestClass 的 IL 代码*

```asm
.class public auto ansi beforefieldinit TestClass
    extends [mscorlib]System.Object
{
**    /* 代码已省略 */**
    .method public hidebysig instance int32 BoxInt(object aInt) cil managed
    {
        .maxstack 1
        .locals init (
            [0] int32 unboxedInt,
            [1] int32 CS$1$0000)

**        /* CLR 将加载参数 1，即从 Main 方法传递过来的 aInt 变量的装箱值。 */
        L_0003: ldarg.1

**        /* CLR 会将 aInt 对象的值转换为 int32 类型的值，
         * 并存储到局部变量位置 0（即 unboxedInt 变量）中。 */
        L_0004: unbox.any int32
        L_0009: stloc.0

        L_000a: ldloc.0
        L_000b: stloc.1
        L_000c: br.s L_000e
        L_000e: ldloc.1
        L_000f: ret
    }

    .method public hidebysig instance string CastingString(
        object aStringLieteral) cil managed
    {
        .maxstack 1
        .locals init (
            [0] string unboxedString,
            [1] string CS$1$0000)
        L_0000: nop
        L_0001: ldsfld string [mscorlib]System.String::Empty
        L_0006: stloc.0
        L_0007: ldarg.1
        L_0008: castclass string
        L_000d: stloc.0
        L_000e: ldloc.0
        L_000f: stloc.1
        L_0010: br.s L_0012
        L_0012: ldloc.1
        L_0013: ret
    }
}
```

因此，在拆箱过程中，CLR 会从地址 `0x01f9b968` 所引用的对象中拆箱出值，并将其存入局部变量 `0x0016eeac` 中，如 图 2-7 所示。

![images](img/9781430248606_Fig02-07.jpg)

***图 2-7.** 执行拆箱操作时的栈和堆状态*


让我们使用 `windbg.exe` 程序在运行时探索这一点，查看 CLR 执行 清单 2-8 中 `TestClass` 的 `BoxInt` 方法时的堆栈信息。在 `windbg.exe` 命令提示符下，运行 `clrstack -a` 将得到以下内存信息（本地调试时地址可能不同）：

```
0:000> !clrstack -a
OS Thread Id: 0x1618 (0)
Child SP IP          Call Site
0016eea4 003e0271 Ch02.TestClass.BoxInt(System.Object) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\Program.cs @ 25]
    PARAMETERS:
        this (0x0016eeb0)      = 0x01f9b95c
        aInt (0x0016eea4)      = 0x01f9b968 /* a object stored onto the Heap */
    LOCALS:
        0x0016eeac      = 0x000007dc /* 2012 */
        0x0016eea8      = 0x000007dc

0016eebc 003e010d Ch02.Program.Main(System.String[]) [J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch02\Program.cs @ 12]
    PARAMETERS:
        args (0x0016eef0) = 0x01f9b90c
    LOCALS:
        0x0016eeec = 0x000007dc
        0x0016eee4 = 0x01f9b91c
        0x0016eee0 = 0x01f9b95c

0016f120 673621db [GCFrame: 0016f120]
```

在 `BoxInt` 方法中，CLR 存储未装箱的值（`0x000007dc` 对应的十进制是 `2012`），该值从位于堆上 `0x01f9b968` 的装箱类型实例获取，并存入 `BoxInt` 方法堆栈中 `LOCALS` 部分的地址 `0x0016eeac`。在日常编程中，你会不知不觉地使用装箱和拆箱，例如下面的代码底层就使用了装箱和拆箱：

```
ArrayList aListOfNumbers = new ArrayList();
aListOfNumbers.Add(1);
aListOfNumbers.Add(2);
int result = (int)aListOfNumbers[1];
```

这段代码反编译后的 IL 代码展示了 CLR 如何对进入和离开 `ArrayList` 的元素执行装箱和拆箱操作：

```
.method private hidebysig static void Main(string[] args) cil managed
{
    /* 代码已省略 */

    /* CLR 在执行 ArrayList 的 Add 方法时，
     * 会在插入 ArrayList 的过程中进行装箱。
     */
    L_0009: box int32
    L_000e: callvirt instance int32
            [mscorlib]System.Collections.ArrayList::Add(object)
    /* 代码已省略 */

    /* CLR 在执行 ArrayList 的 Add 方法时，
     * 会在插入 ArrayList 的过程中进行装箱。
     */
    L_0016: box int32
    L_001b: callvirt instance int32
            [mscorlib]System.Collections.ArrayList::Add(object)
    /* 代码已省略 */

    L_0023: callvirt instance object
            [mscorlib]System.Collections.ArrayList::get_Item(int32)
    /* CLR 在执行 (int)aListOfNumbers[1] 这行代码时，
     * 会对 get_Item 的返回值进行拆箱。
     */
    L_0028: unbox.any int32
    L_002d: stloc.1
    L_002e: ret
}
```

### 装箱与拆箱操作的性能

装箱和拆箱是耗时的过程，可能会影响应用程序的性能。装箱操作可能比赋值操作多花费 20 倍的时间。当性能是应用程序的关键因素时，正确使用装箱操作非常重要。让我们看看装箱和拆箱操作如何影响应用程序的性能。在 清单 2-11 中，一个 `int` 列表存储在 `List<int>` 类型的实例中。而 清单 2-12 使用 `ArrayList` 进行存储。

***清单 2-11. 创建 List***

```
using System;
using System.Collections.Generic;
namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            IList<int> ll = new List<int>();
            for (int i = 0; i <= Int16.MaxValue * 2; ++i)
                ll.Add(i);
            foreach (int st in ll) ;
        }
    }
}
```

***清单 2-12. 创建 ArrayList***

```
using System;
using System.Collections;

namespace Ch02
{
    class Program
    {
        static void Main(string[] args)
        {
            ArrayList ll = new ArrayList();
            for (int i = 0; i <= Int16.MaxValue * 2; ++i)
                ll.Add(i);
            foreach (int st in ll) ;
        }
    }
}
```

图 2-8 使用 `ClrProfiler.exe` 工具对清单 2-11 和 2-12 进行了性能分析，以了解 `ArrayList` 在添加元素时相比 `List<int>` 消耗了多少内存。

![images](img/9781430248606_Fig02-08.jpg)

***图 2-8.** 装箱与拆箱操作的性能测量*

图 2-8 表明，对于相同数量的元素，`ArrayList` 消耗了约 1,365,145 字节，而 `List` 类仅消耗 58,674 字节。如前所述，`ArrayList` 使用装箱和拆箱操作来移入和移出元素，这需要大量内存。`List` 类不使用装箱和拆箱操作，因此与 `ArrayList` 相比，其性能更高效。

## 垃圾回收

当你在 .NET 中创建某个类型的实例（例如引用类型）并使用 `new` 关键字时，剩下的工作由 CLR 负责。例如，它会将该实例分配到堆上，必要时分配额外内存，并在你使用完该对象后释放内存。CLR 通过 GC 来负责这个内存回收过程。GC 维护着关于对象使用情况的信息，并利用这些信息做出内存管理决策，例如在内存中的何处放置新创建的对象、何时重定位某个 `object`，以及何时某个对象不再被使用或无法访问。

在 .NET 中，自动内存清理是通过 GC 算法实现的。GC 算法会检查堆上已分配的对象，并尝试判断该对象是否被任何东西引用；如果没有，它将被放入回收队列或清理周期。这些引用可能来自以下几个来源：

> *   全局或静态对象引用
> *   中央处理器（CPU）寄存器
> *   对象终结引用（后文详述）
> *   互操作引用（传递给组件对象模型（COM）/应用程序编程接口（API）调用的 .NET 对象）
> *   堆栈引用

为了清理对象，GC 需要遍历大量对象以确定它们是否可以被回收清理。CLR 使用了内存中对象“寿命”的概念。例如，当一个对象长时间使用时，它不太可能失去引用，而一个新创建的对象则更可能被清理。

在 GC 中，使用了三代对象分组：

> *   第 0 代
> *   第 1 代
> *   第 2 代

### 第 0 代

第 0 代（Gen 0）是最年轻的分组，它包含短命对象。短命对象的一个例子是临时变量。GC 在此代中发生得最频繁。新分配的对象形成新一代对象，并且隐式地属于第 0 代集合，除非它们是大型对象，在这种情况下它们会进入大型对象堆（LOH）的第 2 代集合。大多数对象会在第 0 代中被 GC 回收，而不会存活到下一代。

### 第 1 代

第 1 代包含短命对象，并充当短命对象和长命对象之间的缓冲区。


### 第 2 代

第 2 代包含长生命周期对象。长生命周期对象的一个例子是服务器应用程序，其中包含在进程持续期间一直存活的静态数据。

对象的生命周期从第 0 代开始。如果第 0 代中的对象存活下来，GC 会将它们提升到第 1 代，类似地，第 1 代对象会被提升到第 2 代。第 2 代中的对象则停留在第 2 代。第 0 代对象会被频繁回收，因此短生命周期对象会被快速移除。第 1 代对象的回收频率较低，第 2 代对象的回收频率更低。所以，对象存活的时间越长，一旦它失去所有引用，从内存中移除所需的时间就越长。回收第 1 代对象时，GC 也会一并回收第 0 代对象。此外，回收第 2 代对象时，第 1 代和第 0 代中的对象也会被回收。因此，对更高代的回收开销更大。

GC 通过以下阶段来清理对象：

> * 标记阶段：找出所有存活对象并创建其列表。
> * 重定位阶段：更新将被压缩的对象的引用。
> * 压缩阶段：回收死亡对象占用的空间，并压缩幸存对象。压缩阶段会将 GC 后幸存的对象移动到段的较老端。

第 2 代回收可能占用多个段；被提升到第 2 代的对象可能会被移到一个更老的段中。第 1 代和第 2 代的幸存者都可能被移动到不同的段，因为它们会被提升到第 2 代。

LOH（大型对象堆）不会被压缩，因为这会导致内存使用时间过长而无法接受。

## 小结

在本章中，我们学习了 CLR 在执行托管应用程序时的内存使用方式。我们考察了栈和堆，CLR 如何利用它们为应用程序中的值类型和引用类型存储数据，以及装箱和取消装箱操作的步骤。我们还了解了装箱和取消装箱操作如何影响应用程序的性能。在下一章中，我们将学习 .NET 中的参数如何设置值类型和引用类型参数，使用 `out` 和 `ref` 关键字传递参数时会发生什么，以及 CLR 如何处理命名参数。

## 第 3 章

![images](img/3squ.jpg)

## 参数

本章将讨论 C# 中的参数。重点展示向方法传递参数的不同方式，例如按值传递、按引用传递以及传递参数的默认值。你将找到对这些方式的详细解释，并了解 CLR 在幕后如何处理它们。

## 参数

参数是一种机制，用于从方法的调用者处接受输入。在方法签名中，你可以定义一个或多个参数来接受输入。这些参数可以是任何类型，例如值类型（如 `Int32`、`string`），或者引用类型的实例对象（例如 `Person` 类型的 person 对象）等等。

图 3-1 展示了方法签名定义中使用的参数。

![images](img/9781430248606_Fig03-01.jpg)

***图 3-1.** C# 中的参数和实参*

当从方法调用者处接受值时，调用者可以仅向参数传递值，也可以传递变量的引用等。表 3-1 展示了在方法声明中可以使用的不同参数接受策略。

![images](img/tab_3_1.jpg)

## 方法状态描述表

方法状态描述方法执行所处的环境，方法状态描述表是 CLR 在执行某个方法时保存该相关信息所用的临时存储区域。图 3-2 展示了方法状态表的不同组成部分。

![images](img/9781430248606_Fig03-02.jpg)

***图 3-2.** 方法状态描述表*

让我们详细考察方法状态描述表的各个组成部分。

### 指令指针

指令指针（IP）用于指向当前方法中公共语言基础结构（CLI）下一个将要执行的公共中间语言（CIL）指令。

### 计算栈

在 .NET 中，运行时的方法包含一个计算栈。进入方法时栈为空。栈的内容是方法局部的，并且在调用指令之间保持不变。计算栈中的地址是不可寻址的。

### 局部变量数组

局部变量数组从索引 0 开始。局部变量的值在调用之间保持不变（与计算栈同理）。局部变量可以保存任何数据类型。可以使用 `ldloca` 指令获取单个局部变量的地址。

### 参数数组

参数数组保存当前方法传入参数的值，并从索引 0 开始。可以通过逻辑索引对该参数数组进行读写。可以使用 `ldarga` IL 指令获取参数的地址。

### 方法信息句柄

方法信息句柄保存方法的签名、局部变量的类型以及异常处理程序的相关数据。它包含关于方法的只读信息。

### 本地内存池

CLI 包含了用于从本地内存池动态分配对象的指令（`localloc`）。在本地内存池中分配的内存是可寻址的，并在方法上下文终止时被回收。

### 返回状态句柄

返回状态句柄用于从当前方法返回时恢复方法状态。通常，这指的是当前方法调用者的状态。

### 安全描述符

安全描述符对托管代码不可直接访问，但被 CLI 安全系统用来记录安全重写。

## 值类型

本节将描述方法调用期间 CLR 如何处理值类型参数。

### 按值传递参数

按值传递是传递值类型的常见方式之一。CLR 会将值的副本作为参数传递给方法。在清单 3-1 中，可以看到在 `BuiltInValuePassingAsValue` 类中，`MethodB` 接受两个内置值类型（如 `int`）的参数 `a` 和 `b`。`MethodA` 以整数值 `10` 和 `10` 作为参数调用 `MethodB` 方法，如图 3-3 所示。

![images](img/9781430248606_Fig03-03.jpg)

**图 3-3.** 值类型的按值传递参数

当执行清单 3-1 中的程序时，CLR 会从 `MethodA` 调用 `MethodB(a,b)`。它会将 `a` 和 `b` 的值复制到 `MethodB` 中，因此 `MethodB` 将拥有值 `a` 和 `b` 的副本，如图 3-3 所示。清单 3-1 展示了使用内置值类型传递参数的示例。

**清单 3-1.** 内置值类型作为值的参数示例

```
using System;

namespace Ch03
{
    class Program
    {
        static void Main(string[] args)
        {
            BuiltInValuePassingAsValue temp = new BuiltInValuePassingAsValue();
            temp.MethodA();
        }
    }

    public class BuiltInValuePassingAsValue
    {
        public BuiltInValuePassingAsValue()
        { Console.WriteLine("Built in value type passing as value"); }

        public void MethodA()
        {
          int a = 10, b = 10;
          `MethodB(a, b);`
          Console.WriteLine("Method A: {0},{1}", a, b);
        }

        public void MethodB(int a, int b)
        { Console.WriteLine("Method B: {0},{1}", a, b);  }
    }
}
```

清单 3-1 中的程序将产生以下输出：

```
Built in value type passing as value
Method B: 10,10
Method A: 10,10
```

让我们在执行清单 3-1 中的程序时，通过检查栈和堆来进一步探究该程序。

![images](img/9781430248606_Fig03-04.jpg)

**图 3-4.** 使用值类型参数按值调用方法时的栈信息

在图 3-4 中，可以看到当 CLR 从 `MethodA` 方法调用 `MethodB` 时，它会传递 `a`（`10=0xa`）和 `b`（`10=0xa`）的值，这些值被存储在 `MethodB` 方法的 `LOCALS` 节中。因此，对这些值的任何更改都不会影响 `MethodA` 中 `a` 和 `b` 的值。

让我们通过 .NET Reflector 工具查看清单 3-1 中 `MethodA` 生成的 IL 代码，如清单 3-2 所示，以进一步探究值类型的按值传递参数。

**清单 3-2.** `BuiltInValuePassingAsValue` 中 `MethodA()` 的 IL 代码

```
.method public hidebysig instance void MethodA() cil managed
{
    .maxstack 3
    .locals init (
        [0] int32 a,
        [1] int32 b)

L_0000: ldc.i4.s 10     /* CLR 将数值常量 10 推送到堆栈上 */
    L_0002: stloc.0         /* 将值 10 从堆栈弹出到位置 0 的局部变量中 */
    L_0003: ldc.i4.s 10     /* CLR 将数值常量 10 推送到堆栈上 */
    L_0005: stloc.1         /* 将值 10 从堆栈弹出到位置 1 的局部变量中 */
    L_0006: ldarg.0
    L_0007: ldloc.0         /* 将局部变量位置 0 的值从 MethodA 的 Local 节加载到堆栈 */
    L_0008: ldloc.1         /* 将局部变量位置 1 的值从 MethodA 的 Local 节加载到堆栈 */

    L_0009: call instance void Ch03.BuiltInValuePassingAsValue::MethodB(int32, int32)
    // 代码已省略
    L_0024: ret
}
```

从清单 3-2 中可以看到，在 `L_0007` 和 `L_0008` 处，使用了 `ldloc.0` 和 `ldloc.1` IL 指令，它们会将 `MethodA` 方法状态描述表的 Local variable 节中位置 0 和 1 处的局部变量值（即 10 和 10）加载到计算堆栈上。`L_0009` 处的 `call` 指令将这些值从计算堆栈传递给 `MethodB` 方法。CLR 将这些值复制到 `MethodB` 方法状态描述表的参数数组中（因为 CLR 已从调用者处将相关值设置了传入参数数组），随后在 `MethodB` 中，CLR 会将这些值提取出来用于参数 `a` 和 `b`。

- `ldc.<type>`：加载数值常量
- `stloc`：从堆栈弹出值到局部变量
- `ldloc`：将局部变量加载到堆栈
- `maxstack`：不表示运行时的堆栈大小，而是与程序分析相关，专门用于 IL 验证。
- `.locals init`：用于定义当前方法中的变量。`init` 关键字表示局部变量在方法执行前会在运行时被初始化。

为了进一步探究，请查看清单 3-1 中 `MethodB` 生成的 IL 代码，如清单 3-3 所示。

**清单 3-3.** `BuiltInValuePassingAsValue` 中 `MethodB()` 的 IL 代码

```
.method public hidebysig instance void MethodB(int32 a, int32 b) cil managed
{
    .maxstack 8
    L_0000: ldstr "Method B: {0},{1}"

    L_0005: ldarg.1     /* ldarg.1 将位置 1 处的参数加载到计算堆栈上 */
    L_0006: box int32

    L_000b: ldarg.2     /* ldarg.2 将位置 2 处的参数加载到计算堆栈上 */
    L_000c: box int32

    /* 从计算堆栈获取值，并作为 WriteLine 方法的参数传递 */
    L_0011: call void [mscorlib]System.Console::WriteLine(string, object, object)
    L_0016: ret
}
```

从清单 3-3 中可以看到，在 `L_0005` 和 `L_000b` 处，CLR 将参数数组中位置 1 和 2 的值（即 10 和 10）加载到计算堆栈上。这些值将在 `L_0011` 处作为参数传递，以调用 `Console` 类的 `WriteLine` 方法。

### 按引用传递参数

我们来看看内置值类型在使用 `ref` 关键字按引用传递时是如何工作的。如代码清单 3-4 所示，程序将内置值类型作为引用传递给一个方法，该方法接受内置值类型作为引用参数。当 CLR 从 `MethodA` 调用 `MethodB(ref a, ref b)` 时，它会将 `a` 和 `b` 的地址复制到 `MethodB` 中。因此，`MethodB` 会获得变量 `a` 和 `b` 的地址，如图 3-5 所示。

![images](img/9781430248606_Fig03-05.jpg)

***图 3-5.** 按 ref 传递参数*

在代码清单 3-4 的程序中，`MethodB` 使用 `ref` 关键字接受两个 `int` 类型的引用参数。

***代码清单 3-4.** 值类型按 ref 传递参数*

```csharp
using System;

namespace Ch03
{
    class Program
    {
        static void Main(string[] args)
        {
            BuiltInValuePassingAsRef temp = new BuiltInValuePassingAsRef();
            temp.MethodA();
        }
    }

    public class BuiltInValuePassingAsRef
    {
        public BuiltInValuePassingAsRef()
        {
            Console.WriteLine("Built in value type passing as ref");
        }

        public void MethodA()
        {
            int a = 10, b = 10;
            MethodB(ref a, ref b);
            Console.WriteLine("Method A: {0},{1}", a, b);
        }

        public void MethodB(ref int a, ref int b)
        {
            Console.WriteLine("Method B: {0},{1}", a, b);
            a *= 2; b *= 2;
        }
    }
}
```

代码清单 3-4 中的程序产生以下输出：

```
Built in value type passing as ref
Method B: 10,10
Method A: 20,20
```

为了进一步探究，我们来看代码清单 3-4 中 `MethodA` 生成的 IL 代码，如代码清单 3-5 所示。

***代码清单 3-5.** BuiltInValuePassingAsRef 中 MethodA 的 IL 代码*

```
.method public hidebysig instance void MethodA() cil managed
{
    .maxstack 3
    .locals init (
        [0] int32 a,
        [1] int32 b)

    L_0000: ldc.i4.s 10     /* CLR 将数值常量 10 压入堆栈 */
    L_0002: stloc.0         /* 将堆栈中的值 10 弹出并存入局部变量位置 0 */
    L_0003: ldc.i4.s 10     /* CLR 将数值常量 10 压入堆栈 */
    L_0005: stloc.1         /* 将堆栈中的值 10 弹出并存入局部变量位置 1 */
    L_0006: ldarg.0

    L_0007: ldloca.s a      /* 从方法堆栈的局部变量区加载变量 a 的地址 */

    L_0009: ldloca.s b      /* 从方法堆栈的局部变量区加载变量 b 的地址 */

    /* 将 a 和 b 的地址作为参数传递给 MethodB 调用 */
    L_000b: call instance void Ch03.BuiltInValuePassingAsRef::MethodB(int32&, int32&)

    // 代码已省略
    L_0026: ret
}
```

`ldloca.<length>`：加载局部变量地址。`ldloca` 指令将局部变量（从 0 开始编号）的地址压入堆栈。

在代码清单 3-5 中，可以看到 `L_0007` 和 `L_0009` 处使用了 `ldloca.s` 指令，它将局部变量 `a` 和 `b` 的地址加载到计算堆栈上，随后在 `L_000b` 处用于调用 `MethodB` 方法。CLR 将 `a` 和 `b` 的地址复制到 `MethodB` 方法状态描述表的参数数组中，后续将使用这些地址来获取变量 `a` 和 `b` 的值。

为了进一步探究，我们来看代码清单 3-4 中 `MethodB` 生成的 IL 代码，如代码清单 3-6 所示。

***代码清单 3-6.** MethodB 处理内置值类型 ref 参数的 IL 代码*

```
.method public hidebysig instance void MethodB(int32& a, int32& b) cil managed
{
    .maxstack 8
    L_0000: ldstr "Method B: {0},{1}"

    /* ldarg.1 将位置 1 的参数加载到计算堆栈上 */
    L_0005: ldarg.1

    /* 从堆栈顶部获取地址（在 L_0005 中加载），然后 CLR 使用该地址加载该地址处变量的值 */
    L_0006: ldind.i4
    L_0007: box int32
    /* ldarg.2 将位置 2 的参数加载到计算堆栈上 */
    L_000c: ldarg.2

    /* 从堆栈顶部获取地址（在 L_000c 中加载），然后 CLR 使用该地址加载该地址处变量的值 */
    L_000d: ldind.i4
    L_000e: box int32

    L_0013: call void [mscorlib]System.Console::WriteLine(string, object, object)

    L_0018: ldarg.1
    L_0019: dup
    L_001a: ldind.i4
    L_001b: ldc.i4.2
    L_001c: mul

    /* 将计算堆栈上的值存储到指定的地址 */
    L_001d: stind.i4

    L_001e: ldarg.2
    L_001f: dup
    L_0020: ldind.i4
    L_0021: ldc.i4.2
    L_0022: mul
    L_0023: stind.i4
    L_0024: ret
}
```

`ldind.<type>`：将值间接加载到堆栈上。它从地址 `addr` 间接加载一个值到堆栈。

`stind.<type>`：从堆栈间接存储值。`stind` 指令将值 `val` 存储到地址 `addr`。

在代码清单 3-6 中，IL 指令 `ldarg.1` 在 `L_0005` 处被使用，它将第一个参数值（即 `MethodA` 中变量 `a` 的地址）从 `MethodB` 方法状态描述表的参数数组中加载到计算堆栈上。下一条指令 `L_0006` 处的 `ldind.i4` 会从地址（刚由 `L_0005` 处的 IL 指令压入堆栈）加载一个值。同样的技术用在 `L_000c` 到 `L_000e` 之间，以加载 `MethodA` 中的变量 `b`。这些值随后在 `L_0013` 处用于输出。

如您所知，如果在此方法中修改变量 `a` 或 `b` 的内容，那么 `MethodA` 中变量 `a` 和 `b` 的内容也会随之更新。在 `L_0018` 到 `L_001c` 中，`MethodA` 的变量 `a` 的内容被修改，随后在 `L_001d` 处使用 `stind.i4` 将更新后的新值存储到相应地址。同样的技术用于 `L_001e` 到 `L_0024` 之间更新 `MethodA` 中变量 `b` 的值。

让我们在执行代码清单 3-4 程序时，通过检查堆栈和堆来进一步探究。

![images](img/9781430248606_Fig03-06.jpg)

***图 3-6.** 值类型作为引用传递*

在图 3-6 中，可以看到当 CLR 从 `MethodA` 方法调用 `MethodB` 时，它会传递变量 `a`（地址 `0x0027ecfc`）和 `b`（地址 `0x0027ecf8`）的地址，这些地址被存储在 `MethodB` 方法的 `PARAMETERS` 区段中。因此，对这些值的任何更改都会影响 `MethodA` 中 `a` 和 `b` 的原始值。

## 引用类型

本节将解释 CLR 在方法调用期间如何处理引用类型参数。

### 按值传递参数

本节介绍 CLR 在按值传递时如何处理引用类型。在代码清单 3-7 的 `ObjectAsValue` 类中，`MethodB` 接受一个来自 `MethodA` 的 `Person` 类型参数，`MethodB` 被调用时传入一个 `Person` 类型的实例作为参数，如图 3-7 所示。

![images](img/9781430248606_Fig03-07.jpg)

***图 3-7.** 以对象作为值类型进行参数传递*

当 CLR 从 `MethodA` 调用 `MethodB(Person aPerson)` 时，它会将 `aPerson` 对象复制到 `MethodB` 方法状态描述表的参数数组中，这样 `MethodB` 就拥有了 `aPerson` 对象，如代码清单 3-7 所示。

***代码清单 3-7.** 参数传递中的对象按值传递*

```csharp
using System;

namespace Ch03
{
    class Program
    {
        static void Main(string[] args)
        {
            ObjectAsValue temp = new ObjectAsValue();
            temp.MethodA();
        }
    }

    public class ObjectAsValue
    {
        public ObjectAsValue()
        {
            Console.WriteLine("Object as value");
        }
        public void MethodA()
        {
            Person aPerson = new Person()
            {
                Name = "APerson"
            };
            MethodB(aPerson);
            Console.WriteLine("Method A: {0}", aPerson.Name);
        }
        public void MethodB(Person aPerson)
        {
            Console.WriteLine("Method B: {0}", aPerson.Name);
            aPerson.Name = "Updated" + aPerson.Name;
        }
    }

    public class Person
    {
        public string Name
        {  get; set;  }
    }
}
```

代码清单 3-7 中的程序产生以下输出：

```text
Object as value
Method B: APerson
Method A: UpdatedAPerson
```

为了更深入地探讨这一点，我们来看一下代码清单 3-7 中 `MethodA` 生成的 IL 代码，如代码清单 3-8 所示。

***代码清单 3-8.** 代码清单 3-7 程序的 IL 代码*

```il
.method public hidebysig instance void MethodA() cil managed
{
    .maxstack 2
    .locals init (
        [0] class Ch03.Person aPerson,
        [1] class Ch03.Person <>g__initLocal0)

    L_0000: newobj instance void Ch03.Person::.ctor()
    L_0005: stloc.1
    L_0006: ldloc.1
    L_0007: ldstr "APerson"
    L_000c: callvirt instance void Ch03.Person::set_Name(string)
    L_0011: ldloc.1
    L_0012: stloc.0

    L_0013: ldarg.0
    L_0014: ldloc.0
    L_0015: call instance void Ch03.ObjectAsValue::MethodB(class Ch03.Person)

    L_001a: ldstr "Method A: {0}"
    L_001f: ldloc.0
    L_0020: callvirt instance string Ch03.Person::get_Name()
    L_0025: call void [mscorlib]System.Console::WriteLine(string, object)
    L_002a: ret
}
```

在这段 IL 代码中，位置 0 和 1 存储了两个局部变量，分别是 `aPerson` 和 `<>g__initLocal0`（一个 `Person` 类型的实例）。在 `L_0000` 到 `L_0011` 中，将创建一个 `Person` 类型的实例，CLR 会将该实例加载到位置 `1` 的局部变量中，随后会将其存储到位置 `0`，即 `aPerson` 对象。

在 `L_0013` 中，IL 指令 `ldarg.0` 会从位置 0 加载参数值；在 `L_0014` 中，IL 指令 `ldloc.0` 会加载当前位于位置 `0` 的局部变量，该变量将作为 `L_0015` 中 `MethodB` 方法调用的参数。因此，你可以看到这是作为值传递给方法调用 `MethodB` 的。图 3-8 展示了执行代码清单 3-7 代码时的内存堆栈-堆关系。

![images](img/9781430248606_Fig03-08.jpg)

***图 3-8.** 以值传递对象参数时的堆栈和堆信息*

你可以查看代码清单 3-9 中 `MethodB` 的 IL 代码，可以看到在 `L_0005` 处，`ldarg.1` 用于加载 `aPerson` 的参数值，随后调用从 `MethodA` 传递过来的 `aPerson` 对象的 `get_Name()` 方法。

***代码清单 3-9.** MethodB 的 IL 代码*

```il
.method public hidebysig instance void MethodB(class Ch03.Person aPerson) cil managed
{
    .maxstack 8
    L_0000: ldstr "Method B: {0}"

    L_0005: ldarg.1
    L_0006: callvirt instance string Ch03.Person::get_Name()

    L_000b: call void [mscorlib]System.Console::WriteLine(string, object)

    L_0010: ldarg.1
    L_0011: ldstr "Updated"
    L_0016: ldarg.1
    L_0017: callvirt instance string Ch03.Person::get_Name()
    L_001c: call string [mscorlib]System.String::Concat(string, string)

    L_0021: callvirt instance void Ch03.Person::set_Name(string)

    L_0026: ret
}
```

在 `L_0021` 处，调用了 `Person` 类的 `set_Name(string)` 方法来更新 `Name` 属性的值，`get_Name()` 和 `set_Name(string)` 是 `aPerson` 对象的 `Name` 属性的内部方法。当你将一个引用类型的对象作为参数传递给方法调用（该方法接受相关类型的对象）时，你可以修改该对象的公共属性值。但是，如果你试图更新对象本身（即用新的 `Person` 对象实例替换 `aPerson` 对象的现有内容），如代码清单 3-10 所示，这种更改在 `MethodA` 中将不可见。

***代码清单 3-10.** MethodB 中更新后的代码*

```csharp
public void MethodB(Person aPerson)
{
    Console.WriteLine("Method B: {0}", aPerson.Name);
    aPerson = new Person()
    {
        Name = "New name"
    };
}
```

为了更深入地探讨这一点，我们来看一下代码清单 3-10 中生成的 `MethodB` 的 IL 代码，如代码清单 3-11 所示。

***代码清单 3-11.** 代码清单 3-10 的 IL 代码*

```il
.method public hidebysig instance void MethodB(class Ch03.Person aPerson) cil managed
{
    .maxstack 2
    .locals init (
        [0] class Ch03.Person <>g__initLocal1)
    L_0000: ldstr "Method B: {0}"
    L_0005: ldarg.1
    L_0006: callvirt instance string Ch03.Person::get_Name()
    L_000b: call void [mscorlib]System.Console::WriteLine(string, object)
    L_0010: newobj instance void Ch03.Person::.ctor()

    L_0015: stloc.0
    L_0016: ldloc.0
    L_0017: ldstr "New name"
    L_001c: callvirt instance void Ch03.Person::set_Name(string)

    L_0021: ldloc.0

    L_0022: starg.s aPerson

    L_0024: ret
}
```

在 `L_0021` 中的 IL 指令 `ldloc.0` 会将位置 `0` 处的局部变量（即 `<>g__initLocal0`）加载到计算堆栈上，然后 CLR 使用 `starg.s aPerson` 指令将该新的 `<>g_initLocal0` 对象加载到参数中，该参数持有 `aPerson` 对象。然而，这个新值永远不会传回给 `MethodA`。因此，原始对象的内容永远不会被替换，要实现这一点，你需要将对象的引用传递给方法调用，下一节将讨论这一点。

`starg.s`：`starg` 指令从堆栈弹出一个值，并将其放入指定位置的参数槽中。

### 按引用传递参数

类型的引用作为引用传递给方法调用。在`ObjectAsValue`类中，`MethodB`接受一个`Person`类型的参数作为引用，而`MethodB`是从`MethodA`中通过将`Person`实例的地址作为参数传递来调用的，如图 3-9 所示。

![图](img/9781430248606_Fig03-09.jpg)

***图 3-9.** 用作 ref 的引用类型*

当 CLR 从`MethodA`执行`MethodB(ref Person aPerson)`时，它会将`aPerson`对象的地址复制到`MethodB`的方法状态描述表的参数数组中，这样`MethodB`就会拥有`aPerson`对象的地址，如清单 3-12 所示。

***清单 3-12.** 将对象类型作为 ref 传递*

```csharp
using System;

namespace Ch03
{
    class Program
    {
        static void Main(string[] args)
        {
            ObjectAsValue temp = new ObjectAsValue();
            temp.MethodA();
        }
    }

    public class ObjectAsValue
    {
        public ObjectAsValue()
        {
            Console.WriteLine("Object as value");
        }

        public void MethodA()
        {
            Person aPerson = new Person()
            {
                Name = "APerson"
            };
            MethodB(ref aPerson);
            Console.WriteLine("Method A: {0}", aPerson.Name);
        }

        public void MethodB(ref Person aPerson)
        {
            Console.WriteLine("Method B: {0}", aPerson.Name);
            aPerson = new Person()
            {
                Name = "New name"
            };
        }
    }

    public class Person
    {
        public string Name
        { get; set; }
    }
}
```

清单 3-12 中的程序产生以下输出：

```
Object as value
Method B: APerson
Method A: New name
```

要进一步探索，请查看清单 3-12 中`MethodA`生成的 IL 代码，如清单 3-13 所示。

***清单 3-13.** MethodA 方法的 IL 代码*

```il
.method public hidebysig instance void MethodA() cil managed
{
    .maxstack 2
    .locals init (
        [0] class Ch03.Person aPerson,
        [1] class Ch03.Person <>g__initLocal0)

    L_0000: newobj instance void Ch03.Person::.ctor()
    L_0005: stloc.1
    L_0006: ldloc.1
    L_0007: ldstr "APerson"
    L_000c: callvirt instance void Ch03.Person::set_Name(string)
    L_0011: ldloc.1
    L_0012: stloc.0

    L_0013: ldarg.0

    /* Load the address of the local variable aPerson onto the Stack. */
    L_0014: ldloca.s aPerson

    /* The CLR will use the address of the aPerson object from the Stack and
     * pass as argument of the MethodB call.*/
    L_0016: call instance void Ch03.ObjectAsValue::MethodB(class Ch03.Person&)

    L_001b: ldstr "Method A: {0}"
    L_0020: ldloc.0
    L_0021: callvirt instance string Ch03.Person::get_Name()
    L_0026: call void [mscorlib]System.Console::WriteLine(string, object)
    L_002b: ret
}
```

CLR 使用`L_0000`中的`newobj`指令实例化一个`Person`实例。`L_0014`标签处的`ldloca.s aPerson`指令会将局部变量`aPerson`的地址压入堆栈。在初始化`MethodB`调用时（即`L_0016`处的`MethodB(class Ch03.Person&)`），该地址会被复制到`MethodB`的方法状态描述表的参数数组中。而`MethodB`接受的是`Person`类型对象的地址。当你用新的`Person`实例更新`aPerson`对象时，这一变化在`MethodA`方法中将是可见的，如清单 3-14 所示。

***清单 3-14.** MethodB 方法的 IL 代码*

```il
.method public hidebysig instance void MethodB(class Ch03.Person& aPerson) cil managed
{
    .maxstack 3
    .locals init (
        [0] class Ch03.Person <>g__initLocal1)
    L_0000: ldstr "Method B: {0}"

    /* Load the address passed via the aPerson parameter onto the stack */
    L_0005: ldarg.1

    /* Load the contents of the aPerson object indirectly */
    L_0006: ldind.ref

    L_0007: callvirt instance string Ch03.Person::get_Name()
    L_000c: call void [mscorlib]System.Console::WriteLine(string, object)

    L_0011: ldarg.1
    L_0012: newobj instance void Ch03.Person::.ctor()
    L_0017: stloc.0

    L_0018: ldloc.0

    L_0019: ldstr "New name"
    L_001e: callvirt instance void Ch03.Person::set_Name(string)

    /* Load the value of the local variable at position at 0 on the stack */
    L_0023: ldloc.0

    /* It will store the object from the stack on to the memory object which actually
     * replace the original aPerson passed as argument. */
    L_0024: stind.ref

    L_0025: ret
}
```

`L_0006`中的 IL 指令`ldind.ref`会将对象加载到堆栈上。`L_0018`中的 IL 指令`ldloc.0`会加载存储在位置 0 处的局部对象`aPerson`，并为`aPerson`对象的`Name`字段设置新值。更新后的`aPerson`将通过`L_0024`处的`stind.ref`存储到`MethodA`的`aPerson`对象的地址中。这条`stind.ref`指令会将新的对象实例存储到调用者传递的给定地址。从`MethodA`传递给`MethodB`的地址，`stind.ref`会将该`Person`对象的新实例从计算堆栈存储到该位置。因此，更新后的`Person`对象在`MethodA`中将是可见的。


## 默认参数值

默认参数值是一种在方法声明中声明可选参数的方式。换句话说，当定义带有参数的方法时，你也可以为该参数设置默认值。这样，方法的调用者在调用方法时就不必为该参数传递值。

当 CLR 处理任何带有默认参数值的方法时，它会以两种方式对待这些方法：

> * 如果你在调用方法时未为参数设置任何值，CLR 会从该方法签名中获取默认值，并将这些值作为参数传递给该方法的调用。
> * 另一方面，如果你在调用方法时为参数设置了值，CLR 会将这些值作为调用该方法的参数。

示例 3-15 演示了这种情况：为方法参数设置了默认值，并且该方法被调用了两次，一次传递参数值，一次不传递。

***示例 3-15.** 为值类型参数设置默认值的示例*

```
using System;
namespace Ch03
{
    class Program
    {
        static void Main(string[] args)
        {
            int result = GetTotalPrice();        /* 测试场景 1 - 不传值 */
            result = GetTotalPrice(55);          /* 测试场景 2 - 传值 */
        }
        public static int GetTotalPrice(int basePrice = 40)
        {
            return basePrice - (basePrice * 10) / 100;
        }
    }
}
```

执行时，示例 3-15 中的程序将产生大致如下的堆栈信息，如图 3-10 所示。

![images](img/9781430248606_Fig03-10.jpg)

***图 3-10.** 调用 GetTotalPrice 方法时不传递参数值*

可以看到，`GetTotalPrice` 方法堆栈的 `PARAMETERS`（参数）区域中，`basePrice` 已被初始化为默认值 `0x00000028(40)`。当 CLR 将程序控制权转移到 `GetTotalPrice` 方法内部时，它会使用存储在堆栈 `PARAMETERS` 区域中的 `basePrice` 变量值，完成处理后，将返回表达式 `basePrice - (basePrice * 10) / 100` 的计算结果 `0x00000024(36)`。

为了更深入地理解默认参数值，让我们来看 示例 3-15 反编译后的 IL 代码，如 示例 3-16 所示。

***示例 3-16.** 示例 3-15 的 IL 代码*

```
.class private auto ansi beforefieldinit Program  extends [mscorlib]System.Object
{
    .method public hidebysig specialname rtspecialname instance void .ctor() cil managed
    {
/* 代码已省略 */
    }

    .method public hidebysig static int32 GetTotalPrice([opt] int32 basePrice) cil managed
    {
        .param [1] = int32(40)
        .maxstack 3
        .locals init (
            [0] int32 CS$1$0000)
        L_0000: nop

        /* ldarg 将从该方法的方法状态描述表的参数数组中加载位置 0 的参数。
         * 这些参数已由调用方（即 Main 方法）传递过来，位置 0 的参数值是 40。 */
        L_0001: ldarg.0
        L_0002: ldarg.0
        L_0003: ldc.i4.s 10
        L_0005: mul
        L_0006: ldc.i4.s 100
        L_0008: div
        L_0009: sub
        L_000a: stloc.0
        L_000b: br.s L_000d
        L_000d: ldloc.0
        L_000e: ret
    }

    .method private hidebysig static void Main(string[] args) cil managed
    {
        .entrypoint
        .maxstack 1
        .locals init (
            [0] int32 result)
        L_0000: nop

        /* 将数值常量 40 压入计算栈。C# 编译器会从 GetTotalPrice 方法的签名中获取常量值 40 */
        L_0001: ldc.i4.s 40

        /* 获取计算栈顶的值，将其作为参数值，并调用 GetTotalPrice 方法 */
        L_0003: call int32 Ch03.Program::GetTotalPrice(int32)

        /* 存储从 IL 代码 L_0003 返回的结果 */
        L_0008: stloc.0

        /* 将数值常量 0x37(55) 压入计算栈 */
        L_0009: ldc.i4.s 0x37

        /* 获取计算栈顶的值，将其作为参数值，并调用 GetTotalPrice 方法 */
        L_000b: call int32 Ch03.Program::GetTotalPrice(int32)

        /* 存储从 IL 代码 L_0003 返回的结果 */
        L_0010: stloc.0
        L_0011: ret
    }
}
```

示例 3-16 中的 IL 代码表明：

> * 当 CLR 实时编译 `Main` 方法时，它会获取 `GetTotalPrice` 方法设置的默认值，并将该数值常量嵌入到 `Main` 方法的 IL 指令 `L_0001` 中，如 示例 3-16 所示。
> * CLR 会在 `Main` 方法中使用这个数值常量 `40` 来调用 `GetTotalPrice`。
> * 从 `GetTotalPrice` 方法内部，CLR 会访问 `GetTotalPrice` 方法状态描述表中的参数，并获取参数 `basePrice` 的值。由于调用 `GetTotalPrice` 时没有为 `basePrice` 传递任何参数值，因此该值由 CLR 在运行时传递给 `GetTotalPrice` 方法。

`ldc.<type>`：将数值常量加载到堆栈上。

`ldc.i4.s N`：将 `N` 作为 `int32` 压入堆栈。

图 3-11 显示了 `GetTotalPrice` 使用参数值 `55`（`0x37`）执行的情况。当 CLR 执行 示例 3-15 中的代码时，它会使用传递给 `basePrice` 的参数值 `55 (0x37)`，而不是默认值 `40`。

![images](img/9781430248606_Fig03-11.jpg)

***图 3-11.** CLR 执行 GetTotalPrice(55)*

在 C# 中，可以使用 `default` 关键字或将 `null` 设置为默认值，来将引用类型作为参数的默认值。你可以尝试为引用类型设置默认值，如 示例 3-17 所示。

***示例 3-17.** 将引用类型作为参数的默认值*

```
using System;

namespace Ch03
{
    class Program
    {
        static void Main(string[] args) { }

        /* C# 编译器在此处报错，因为使用了引用类型 Person 作为默认值 */
        public static string GetPersonDetails(Person aPerson = new Person())
        { return aPerson.ToString(); }
    }

    public class Person { }
}
```

在编译时，C# 编译器将引发如下所示的异常：

`Error    11    “aPerspon”的默认参数值必须是编译时常量`
`          J:\Book\ExpertC#2012\SourceCode\BookExamples\Ch03\Program.cs    10      65     Ch03`

但是，如果你按如下方式定义 `GetPersonDetails` 方法，就可以为引用类型设置默认值：

```
public static string GetPersonDetails(Person aPerspon = null)
{ return aPerspon.ToString(); }
```

或者定义为：

```
public static string GetPersonDetails(Person aPerspon = default(Person))
{ return aPerspon.ToString(); }
```

还可以使用 `string` 作为参数的默认值，如 示例 3-18 所示。

***示例 3-18.** C# 中命名参数的示例*

```
using System;

namespace Ch03
{
    class Program
    {
        static void Main(string[] args)
        {
            GetNameWithDefaultValue();
            GetNameWithDefaultValue("Expert C# 5.0 by Mohammad Rahman", "C#");
        }
```


