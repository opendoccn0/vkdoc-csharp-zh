# 1. C# 基础

为了准备微软认证考试 70-483，学习 C# 编程的基础知识至关重要。本章将教你如何：

1.  编写你的第一个 C# 程序。
2.  使用变量、基本数据类型和运算符。
3.  使用隐式和显式类型转换。
4.  使用 `var` 关键字。
5.  使用数组。
6.  定义判断结构。
7.  定义判断运算符。
8.  使用循环。
9.  使用跳转语句。
10. 使用和定义方法。

为了从本章中获得更多收获，请拿起笔和纸，记下每个要点，并在 Microsoft Visual Studio 2012 或更高版本中编写代码片段。在本章结束时，你可以通过以下方式练习所有概念：回顾总结、完成代码挑战以及解决多项选择题。祝你好运！

## 程序结构与语言基础

本节通过介绍 C# 编程的基本构建块，帮助我们入门程序结构。这些构建块包括：

-   在 C# 中编写第一个程序
-   使用变量、基本数据类型和运算符
-   理解 C# 中的表达式
-   理解 C# 中的类型转换
-   使用 `var` 关键字
-   C# 中的数组

### 第一个 C# 程序

编写你的第一个 C# 程序就像用 C++/Java 或任何高级编程语言编写程序一样简单。我们倾向于在控制台应用程序中编写代码，以练习考试 70-483 的所有主题。我们必须知道如何在 Visual Studio 中创建一个空的 C# 控制台项目来编写程序。

要在 Visual Studio 2012 或更高版本中创建一个空的 C# 控制台项目，请按照以下步骤操作，从（图 1-1）开始：

![A430224_1_En_1_Fig1_HTML.jpg](img/A430224_1_En_1_Fig1_HTML.jpg)

图 1-1. 在 Microsoft Visual Studio 中打开新项目

打开 Visual Studio，点击 文件 ➤ 新建项目。

将弹出一个窗口（图 1-2）来创建一个 .NET 项目。按照以下步骤在 Visual Studio 中创建一个空的 C# 控制台项目。

1.  从左窗格中选择模板“Visual C#”。
2.  选择“控制台应用程序”作为项目类型。
3.  为你的项目写一个唯一的名称。
4.  选择“确定”来创建项目。

![A430224_1_En_1_Fig2_HTML.jpg](img/A430224_1_En_1_Fig2_HTML.jpg)

图 1-2. 选择项目模板

将出现 `Program.cs` 类，其中包含一些默认代码。这些代码被分成不同的部分（`using`、`namespace`、`class`、`main`）。

1.  `using`：语句有助于在程序中导入命名空间。这些命名空间包含我们可以用来开发应用程序的类型。
2.  `namespace FirstProject`：C# 严格遵循面向对象设计。因此，当我们创建一个空的控制台项目时，它会创建一个以项目名称命名的命名空间。在命名空间内部，我们为项目编写类型。
3.  `class Program`：C# 在命名空间内部创建一个名为“Program”的默认类。在类内部，我们编写可以在项目中重用的方法、字段、属性和事件。
4.  `Main`：C# 程序必须包含一个 main 方法。它是程序开始执行的地方。

![A430224_1_En_1_Fig3_HTML.jpg](img/A430224_1_En_1_Fig3_HTML.jpg)

图 1-3. Program.cs

在 `main` 方法内部，编写以下代码行，以便在输出屏幕上打印一条友好的消息，如清单 1-1 所示。

```csharp
static void Main (string [] args)
{
    Console.WriteLine("Welcome devs!");
}
```

清单 1-1. 第一个 C# 程序

要运行上述代码，请按 `f5` 或单击 Visual Studio 工具栏中的“启动”按钮。它将在输出屏幕上打印“Welcome devs!”。

**注意：** `Console.WriteLine` 是一个方法，它接收消息并将其打印在输出屏幕上。

恭喜，你已经成功使用 C# 在 Visual Studio 中编写了你的第一个应用程序。现在你已经准备好开始你的旅程，成为一名 Microsoft 认证专家和专家：C# 编程。

### 变量与数据类型

数据无处不在。作为开发人员，我们的工作是操作数据并产生所需的结果。数据类型繁多（例如，文本、音频和视频等）。每种类型的数据在内存中可以占用不同的大小。在 C# 中编写应用程序时也适用相同的概念。我们有变量来存储数据，以及数据类型来描述变量中可以存储什么类型/大小的数据。

**语法**

```
数据类型  变量名  =  值;
```

**代码片段**

```csharp
int age = 10;
```

清单 1-2. 初始化一个整数变量 "age"

#### C# 中的数据类型

C# 中有一些常见且经常使用的数据类型，它们在内存中具有不同的大小。在表 1-1 中，我们列出了其中一些。

**表 1-1.** C# 中的常见数据类型

| 数据类型 | 示例 | 默认值 | 内存大小 | 分类 |
| --- | --- | --- | --- | --- |
| `int` | `456` | `0` | `4 字节` | `值类型` |
| `float` | `10.05f` | `0.0f` | `4 字节` | `值类型` |
| `Double` | `19.5D` | `0.0D` | `8 字节` | `值类型` |
| `Char` | `'A'` | `'\0'` | `2 字节` | `值类型` |
| `byte` | `5` | `0` | `8 位` | `值类型` |
| `string` | `"Dev"` | `Null` | `(2 字节) * (字符串长度)` | `引用类型` |
| `bool` | `true` | `False` | `1 字节` | `值类型` |

#### C# 中的变量

变量是占位符，用于在内存中临时存储数据。在编程中，变量经常用于检索和编辑内存中的数据以产生所需的结果。定义变量时，我们必须遵循一些规则。

-   变量名必须以字母或下划线 (`_`) 开头。变量也可以是字母数字组合。
-   名称必须是唯一的，并且不能是关键字（例如，`using`）。
-   定义名称时不要插入空格，请使用驼峰命名法（`studentName`）或帕斯卡命名法（`StudentName`）。

### C# 中的运算符

运算符是特殊的符号，与变量（操作数）一起使用，用于操作数据以产生所需的结果。运算符分为不同的类别。下面列出了其中一些：

-   算术运算符
-   关系运算符
-   布尔逻辑运算符

#### 算术运算符

我们在数值上使用算术运算符来执行数学运算。例如，在下表（表 1-2）中，每个算术运算符都用于执行不同的数学运算。

**表 1-2.** C# 中的算术运算符

| 运算符 | 描述 | 示例 |
| --- | --- | --- |
| `+` | 加法运算符，用于将两个数值相加 | `int add = 10 + 5;    //add = 15` |
| `-` | 减法运算符，用于将两个数值相减 | `int min = 10 - 5;    //min = 5` |
| `*` | 乘法运算符，用于将两个数值相乘 | `int mul = 10 * 5;    //mul = 50` |
| `/` | 除法运算符，用于将两个数值相除 | `int div = 10 / 5;    //div = 2` |
| `%` | 取模运算符，用于返回两个数值相除的余数 | `int mod = 10 % 5;    //mod = 0` |

#### 关系运算符

关系运算符用于比较两个值（操作数）并返回布尔值作为结果。

**表 1-3.** C# 中的关系运算符

| 运算符 | 描述 | 示例 |
| --- | --- | --- |
| `>` | 大于运算符，如果第一个值大于第二个值，则返回“True”。否则返回“False”。 | `bool check = 4 > 3;   //True` `bool check = 3 > 4;   // False` |
| `<` | 小于运算符，如果第一个值小于第二个值，则返回“True”。否则返回“False”。 | `bool check = 2 < 4;    //True` `bool check = 4 < 2;    //False` |
| `==` | 等于运算符，如果第一个值与第二个值匹配，则返回“True”。否则返回“False”。 | `bool check = 2 == 2;   //True` `bool check = 2 == 3;   //False` |

| `!=` | 不等于运算符，如果第一个值与第二个值不匹配，则返回“True”。当两个值相等时返回“False”。 | `bool check = 2 != 3;   //True` `Bool check = 2 != 2;   //False` |

| `>=` | 大于等于运算符，如果第一个值大于或等于第二个值，则返回“True”。否则返回“False”。 | `bool check = 2 >= 1;   //True` `bool check = 2 >= 2;   //True` `bool check = 1 >= 2;   //False` |

| `<=` | 小于等于运算符，如果第一个值小于或等于第二个值，则返回“True”。否则返回“False”。 | `bool check = 2 <= 3;   //True` `bool check = 2 <= 2;   //True` `bool check = 2 <= 1;   //False` |

#### 布尔逻辑运算符

逻辑运算符用于两个布尔值之间。下表描述了一些逻辑运算符。

**表 1-4.** C# 中的布尔逻辑运算符

| 运算符 | 描述 | 示例 |

| --- | --- | --- |

| `&&` | 与运算符，如果两个布尔值都为真，则返回“True”。否则返回“False”。 | `Bool check = True && True;      //True` `Bool check = True && False;     //False` |

| `&#124;&#124;` | 或运算符，如果两个值中任何一个为“True”，则返回“True”。如果所有值都为“False”，则返回“False”。 | `Bool check = True &#124;&#124; False;     //True` `Bool check = False &#124;&#124; False;    //False` |

| `!` | 非运算符，如果值为“False”，则返回“True”；如果值为“True”，则返回“False”。 | `Bool check = ! (false);         //True` `Bool check = ! (true);          //False` |

### C# 中的表达式

表达式帮助我们评估简单或复杂语句的结果。它实际上是一个或多个操作数、字面值和方法调用（带有零个或多个运算符）的序列，有助于评估结果。

代码片段

```
int i = 4;
int j = (i * 4) + 3;
//输出 j = 19
列表 1-3.
在 C# 中编写一个简单的表达式
```

## 类型转换

C# 是一种强类型语言，这意味着变量的类型必须在编译时和运行时都与其值匹配。在大多数情况下，我们需要转换数据的类型以将其存储到其他类型中。例如，我们获取字符串数据（“10”），并希望将其转换为 `int32` 以执行算术运算。

C# 提供了两种方法来帮助您转换对象或变量的类型，通过使用：

- 隐式转换

- 显式转换

#### 隐式转换

隐式转换由编译器自动进行。不需要特殊的强制转换语法，并且在隐式转换期间不会丢失数据。

示例

```
int i = 10;
double d = i;
列表 1-4.
将较小的整数数据隐式转换为较大的整数数据
```

```
object o = new Program();
列表 1-5.
将派生类型隐式转换为基类型
```

#### 显式转换

当数据无法自动转换为其他类型时，需要特殊的强制转换/语法。在显式转换中可能会丢失数据。

示例

```
double d = 3.1417;
int i = (int)d;
// 使用 (type) 显式转换类型
列表 1-6.
将较大的数据显式转换为较小的数据类型
```

```
string s = "22";
int age = int.Parse(s);
列表 1-7.
使用“Parse”方法将字符串显式转换为原始数据类型
```

注意

每种原始类型都有一个 `Parse` 方法。它有助于将字符串数据转换为关联的原始类型。

### var 关键字

`var` 是一种隐式类型，用于存储表达式的任何值。`var` 变量的类型取决于编译时分配的值。如果表达式、对象或变量的值是字符串，则 `var` 变量的类型是字符串。如果值是 `int32`，则 `var` 变量的类型将变为 `int32`。

强烈建议在以下情况下使用 `var` 关键字：

- 您更倾向于使用好的变量名而不是类型；

- 类型名称很长；

- 表达式很复杂，您不知道它返回的值的类型。

语法

```
var variable_name = data;
```

代码片段

```
var age = 22;                       //age 的类型是 int32
var name = "Ali Asad";              //name 的类型是 string
var math = 10 / int.Parse("10");    //math 的类型是 int32
列表 1-8.
在 var 变量中分配任意值
```

注意

始终使用值初始化 `var` 变量。否则编译器将生成错误。

### C# 中的数组

数组是相同类型元素的集合或序列。每个元素存储数据，可以通过使用数组名称及其索引号来访问。数组可以有以下三种类型：

- 一维数组

- 多维数组

- 交错数组

#### 一维数组

在一维数组中，元素以线性方式存储。在大多数开发场景中，我们使用一维数组。

#### 语法

-   `type` 指定数组可以存储的数据类型

-   `[]` 表示这是一个数组

-   `nameOfArray` 指定数组的名称

```
type[] nameOfArray;
```

##### 代码片段

```
string[] friends;
```

*列表 1-9. 声明一个字符串数组*

##### 初始化数组

-   `new type[size]` 用于在内存中初始化数组的一系列元素。`size` 表示数组的总长度。

```
type[] nameOfArray = new type[size];
```

##### 代码片段

```
string[] friends = new string[4];
```

*列表 1-10. 声明一个大小为 4 的字符串数组*

##### 使用值初始化数组 (a)

-   `nameOfArray[index] = value;` 表示将值存储到数组的特定索引位置。

-   数组的索引不能越界。

```
type[] nameOfArray = new type[size];
nameOfArray[index] = value;
```

##### 代码片段

```
string[] friends = new string[4];
friends[0] = "Ali";
friends[1] = "Mubashar";
```

*列表 1-11. 声明并初始化一个大小为 4 的字符串数组*

##### 使用值初始化数组 (b)

-   `type[] nameofArray = {values};` 表示直接存储值，无需指定数组长度。数组的长度取决于写在 `{}` 大括号内的值的数量。

```
type[] nameofArray = {values};
```

##### 代码片段

```
string[] friends = { "Ali", "Mubashar" };
```

*列表 1-12. 声明并初始化一个字符串数组*

##### 使用值初始化数组 (c)

-   `type[] nameofArray = new int[size]{values};` 表示存储指定大小的值。

```
type[] nameOfArray = new int[size]{values};
```

##### 代码片段

```
string[] friends = new string[4] {"Ali", "Mubashar", "Lakhtey", "Hamza"};
```

*列表 1-13. 声明并初始化一个大小为 4 的字符串数组*

##### 使用值初始化数组 (d)

-   `type[] nameofArray = new int[]{values};` 表示初始化一个没有固定大小的数组。其大小取决于写在 `{}` 大括号内的值的数量。

```
type[] nameOfArray = new int[]{values};
```

##### 代码片段

```
string[] friends = new string[] {"Ali", "Mubashar", "Lakhtey", "Hamza"};
```

*列表 1-14. 声明并初始化一个数组*

#### C# 中的多维数组

二维数组是我们在 C# 中使用的最常见的多维数组类型。在现实世界中，二维数组用于在系统中存储更复杂的数据（例如：数字图像和棋盘游戏）。二维数组可以看作是一个表格，它有行和列。

#### 语法

-   `type[,]` 表示数组是二维的。

-   `int[rowSize, colSize]` 表示行的大小和列的大小。

```
type[,] my2dArray = new int[rowSize, colSize];
```

##### 代码片段

```
int[,] numbers = new int[2,5];
```

*列表 1-15. 声明一个包含 2 行 5 列的整型二维数组*

上述代码声明了一个包含 2 行 5 列的 `numbers` 数组。

##### 使用值初始化二维数组 (a)

```
type[,] my2dArray = new int[rowSize,colSize]
{
{values},
{values}
};
```

##### 代码片段

```
int[,] numbers = new int[2, 5]
{
{2,4,6,8,10},
{1,3,5,7,9}
};
```

*列表 1-16. 使用子数组中的值初始化二维数组*

上述代码片段表明 `numbers` 是一个二维数组，其行大小为 2，列大小为 5，这意味着它存储了两个大小为 5 的一维数组。

##### 访问二维数组

我们使用循环来访问二维数组的值。循环将在本章后面详细讨论。以下是一个代码片段，说明了如何访问二维数组的值。

##### 代码片段

```
int[,] numbers = new int[2, 5]
{
{2,4,6,8,10},
{1,3,5,7,9}
};
for (int row = 0; row < numbers.GetLength(0); row++)
{
for (int col = 0; col < numbers.GetLength(1); col++)
{
Console.Write(numbers[row, col]);
}
Console.WriteLine();
}
//Output
```

*列表 1-17. 显示二维数组数据*

**注意：** `GetLength(int32)` 返回数组特定维度中元素的总数。

#### C# 中的交错数组

它是一个数组的数组，这意味着它是一种元素也是数组的数组。交错数组的每个元素可能具有不同的大小。

#### 语法

-   `type[][]` 表示它是一个交错数组。

-   `type[rowSize][]` 表示行的大小是固定的，但列的大小不固定，因为每个元素都有不同大小的数组。

```
type[][] jaggedArray = new type[rowSize][];
```

##### 代码片段

```
int[][] jagged = new int[4][];
```

##### 声明一个交错数组

交错数组的每个索引都用一个新的数组大小进行初始化。

##### 代码片段

```
int[][] jagged = new int[4][];
```

*列表 1-18. 声明一个包含 4 行的交错数组*

-   `int[4][]` 表示交错数组有 4 行，但未指定列数。

-   `jagged[0] = new int[2];` 表示第 0 行有 2 列。

-   `jagged[3] = new int[5];` 表示第 3 行有 5 列。

```
jagged[0] = new int[2];
jagged[1] = new int[3];
jagged[2] = new int[4];
jagged[3] = new int[5];
```

*列表 1-19. 使用新的数组大小声明每一行*

##### 使用值初始化交错数组 (a)

-   `jagged[0][0] = 4;` 将值存储在第 0 行第 0 列的交错数组中。

-   `jagged[0][1] = 5;` 将值存储在第 0 行第 1 列的交错数组中。

```
jagged[0][0] = 4;
jagged[0][1] = 5;
```

*列表 1-20. 在交错数组索引处初始化值*

##### 使用值初始化交错数组 (b)

-   `jagged[0] = new int[] {4,5};` 在第 0 行初始化一个值为 `{4,5}` 的数组。

-   `jagged[1] = new int[]{6,7,8};` 在第 1 行初始化一个值为 `{6,7,8}` 的数组。

```
jagged[0] = new int[] { 4, 5 };
jagged[1] = new int[] { 6, 7, 8 };
```

*列表 1-21. 使用值初始化整型交错数组*

##### 使用值初始化交错数组 (c)

-   使用多个数组初始化一个交错数组。交错数组的行数取决于数组的数量。在这种情况下，行数为 4。

```
int[][] jagged =
{
new int[]{4,5},
new int[]{6,7,8},
new int[]{9,10,11},
new int[]{12,13,14,15}
};
```

*列表 1-22. 在子数组内部使用值初始化整型交错数组*

##### 访问交错数组

通过指定行和列的索引来访问交错数组中的值。

##### 代码片段

```
Console.WriteLine(jagged[0][0]);
Console.WriteLine(jagged[0][1]);
```

*列表 1-23. 显示交错数组索引的值*

##### 遍历交错数组

-   `jagged.Length`：获取交错数组中的总行数。

-   `jagged[int].Length`：获取特定行的总列数。

```
//Initialize Jagged Array with Values
int[][] jagged =
{
new int[]{4,5},
new int[]{6,7,8},
new int[]{9,10,11},
new int[]{12,13,14,15}
};
//Loop over each index of jagged array
for (int i = 0; i < jagged.Length; i++)
{
for (int j = 0; j < jagged[i].Length; j++)
{
Console.Write(jagged[i][j]);
}
Console.WriteLine();
}
```

*列表 1-24. 使用 for 循环显示交错数组索引中的每个值*

## 实现程序流程

通常，程序的所有语句都是从上到下执行的。但在实际应用中，我们通过引入以下内容来控制执行流程：

-   决策结构

-   决策运算符

-   循环

-   跳转语句

控制流帮助我们的程序执行或跳过代码块，帮助我们重复执行代码直到满足条件，并帮助我们的控制跳转到代码中的任何位置。

### 决策结构

决策结构允许程序仅在特定条件下运行。通常，我们的程序以简单的流程运行，从上到下执行所有代码，不会跳过任何代码。但在现实世界中，我们的应用程序帮助我们决定在特定条件下执行哪些代码。例如，您正在制作一个检查某人年龄并判断该人是否已达到退休年龄的程序。在这种情况下，我们引入决策结构，让应用程序决定一个人是否已达到退休年龄。

C# 有一些我们可以使用的决策结构，如下所列。

-   `if {}`

-   `if-else{}`

-   `if-else if{}`

-   `switch {}`

#### C# 中的 `If {}` 结构

`If` 语句帮助我们控制程序的流程。它仅在特定条件返回 `true` 时执行程序。

#### 语法

- 如果 `(condition)` 返回 `true`，它将执行写在 `{}` 花括号内的语句。如果条件返回 `false`，它将跳过写在 `{}` 花括号内的代码。

```
if(condition)
{
//TODO: 当条件返回 True 时执行程序
}
```

##### 示例

让我们编写一段代码，仅当数字为偶数时打印消息“Even Number”。

```
int number = 16;
if(number % 2 == 0)
{
Console.WriteLine("Even Number");
}
//输出
Even Number
清单 1-25.
编写 C# 代码检查数字是否为偶数
```

#### C# 中的 `If Else {}` 结构

在实际应用中，我们经常会遇到对或错的情况。例如，如果我们输入正确的用户名，系统将登录。但如果我们输入无效的用户名，系统将弹出一个错误。在这种情况下，我们在 `if-else` 语句中编写代码。

写在 `if{}` 块内的代码将在条件满足时执行。然而，如果条件不满足，将执行写在 `else{}` 块内的代码。

#### 语法

- 如果 `(condition)` 返回 `true`，它将执行写在 `{}` 花括号内的语句。

- 当 `if(condition)` 返回 `false` 时，将执行 `Else {}` 块。

```
if(condition)
{
//TODO: 当条件满足时执行代码
}
else
{
//TODO: 当条件不满足时执行代码
}
```

##### 示例

为了理解 `if-else`，让我们编写一个基本的登录代码。以下代码将检查用户名是否正确，如果正确，它将打印消息“Login Successful”。但如果用户名不正确，它将在输出屏幕上打印“Invalid user name”消息。

```
string username = "dev";
if(username == "dev")
{
Console.WriteLine("Login Successful");
}
else
{
Console.WriteLine("Inavlid username, please try again");
}
//输出
Login Successful
清单 1-26.
检查用户名是否正确
```

**注意**

如果用户名不是 `"dev"`，在这种情况下，屏幕上将打印“Invalid username, please try again”消息。

#### `If Else If {}` 结构

多个 `if` 和 `else` 的链式组合构成了 `if else-if`。它帮助程序检查多个条件（选项）以执行特定的代码块。

#### 语法

- 如果 `(condition)` 返回 `true`，它将执行写在 `{}` 花括号内的语句。

- 仅当 `if` 条件返回 `false` 时，`Else If(condition)` 控制才会检查 `else if` 的条件。当 `else if` 条件返回 `true` 时，它将执行其主体内编写的代码。

- 当 `else-if(condition)` 返回 `false` 时，控制将移动到下一个 `else-if(condition)`。当下一个 `else-if(condition)` 返回 `false` 时，它将移动到更下一个 `else-if(condition)`，并继续此过程，直到找到最终 `else-if` 结构的 `else` 块。

- 当任何条件满足时，控制将执行其块内编写的代码语句，并跳过其链中剩余的 `else-if` 和 `else` 结构。

- 仅当链中没有条件满足时，才会执行 `Else {}`。

```
if(condition)
{
//TODO: 如果条件满足则运行
}
else if(condition)
{
//TODO: 如果条件满足则运行
}
else if(condition)
{
//TODO: 如果条件满足则运行
}
.
.
.
else
{
//TODO: 如果没有条件满足则运行
}
```

##### 示例

让我们创建一个程序，检查您的年龄并在输出屏幕上打印您是儿童、青少年、成年人还是老年人。

```
int age = 20;
if (age < 11)
{
Console.WriteLine("You're a child!");
}
else if (age < 18)
{
Console.WriteLine("You're a teenager!");
}
else if (age < 50)
{
Console.WriteLine("You're an adult!");
}
else
{
Console.WriteLine("You're an old person");
}
清单 1-27.
检查用户年龄并显示一条友好的消息
```

在上面的示例中，第一个和第二个条件不满足，但第三个条件 `else if (age < 50)` 满足，应用程序将在屏幕上打印“You’re an adult”。执行代码块后，控制将跳过剩余的 `else if` 并退出 `if-else` 结构。

#### C# 中的 `Switch {}` 结构

`Switch` 是另一种决策结构，当我们有给定的常量需要与表达式进行比较时，强烈推荐使用它。如果没有常量与表达式匹配，则将执行 `default` 块。

#### 语法

```
switch(expression)
{
case constant:
//case 块
break;
case constant:
//case 块
break;
.
.
.
default:
//默认 case 块
break;
}
```

##### 示例

假设我们正在创建一个帮助我们判断数字是偶数还是奇数的应用程序。

```
int i = 3;
switch(i%2)
{
case 0:
Console.WriteLine("{0} is an even number", i);
break;
case 1:
Console.WriteLine("{0} is an odd number", i);
break;
}
清单 1-28.
检查数字是偶数还是奇数
```

**注意**

仅当我们有一个已定义的常量列表，并且可以将这些常量与表达式的结果进行比较时，才使用 `switch-case`。否则，请使用 `if-else` 结构。

### 决策运算符

C# 中有一些运算符可以帮助我们仅在特定条件满足时返回数据。这些运算符是：

- 条件运算符（`? :`）

- 空合并运算符（`??`）

#### 条件运算符（`? :`）

条件运算符检查一个条件并返回一个值。如果条件满足，它返回位于“True”块中的值。但如果条件不满足，它返回位于“False”块中的值。

#### 语法

```
(Condition) ? True_Statement : False_Statement;
```

##### 示例

假设我们正在创建一个告诉我们数字是偶数还是奇数的应用程序。

```
int num = 2;
string result = (num % 2 == 0) ? "Even" : "Odd";
Console.WriteLine("{0} is { 1}", num, result);
清单 1-29.
检查数字是偶数还是奇数
```

**注意**

仅当您想要返回一个值时，才使用条件语句。否则，请使用 `if-else` 语句。

##### 解释

让我们理解条件运算符在上面的示例中是如何工作的。

- `((num % 2) == 0)` 这是一个布尔表达式或需要满足的条件。

- `?` 这是一个条件运算符。它有助于决定返回哪个语句。如果条件满足，它返回 True 语句；如果条件不满足，它返回 False 语句。

- `"Even":"Odd"` 这是两个语句，用冒号（`:`）分隔。True 语句在冒号（`:`）之前，False 语句在冒号（`:`）之后。

#### 空合并运算符（`??`）

在很多情况下，我们需要确保不在变量中存储 `Null` 值。我们可以通过使用空合并运算符来实现这一点。如果左操作数不为 null，则返回该左操作数；否则，返回存储在右操作数中的默认值。

#### 语法

```
leftOperand ?? rightOperand;
```

##### 代码片段

```
string name = null;
//如果 name 不为 null，则将 username 设置为 name。
//如果 name 为 null，则将 username 设置为 “user”。
string username = name ?? "user";
清单 1-30.
如果 “name” 为 null，则在 username 中设置值 “user”
```

### C# 中的循环

在实际应用中，我们有时会多次执行同一个代码块。在这种情况下，我们使用循环来对相同的代码语句迭代 x 次。

在 C# 中，我们有四种循环可以用来多次迭代代码语句。

- `while` 循环

- `do-while` 循环

- `for` 循环

- `foreach` 循环

#### While 循环

`While` 循环有助于迭代代码语句，直到写在 `while()` 内的条件返回 `true`。

#### 语法

```
while(condition)
{
//执行代码：只要条件返回 true。
}
```

##### 代码片段

```
bool isFound = false;
int value = 0;
while (isFound != true)   //检查是否运行其块内的代码
{
If(value == 99)
{
isFound = true;
}
value = value + 3;
}
清单 1-31.
使用 while 循环打印 hello world 20 次
```

**注意**

当您知道一个条件为真，但不知道它将迭代代码块多少次时，请使用 `while` 循环。

#### Do-while 循环

`Do-while` 循环有助于迭代执行代码语句。它的工作方式与 `while` 循环相同；唯一的区别在于条件总是在循环末尾进行检查。

**语法**

```
do
{
//运行代码：直到条件为真
}while(条件);
```

**代码片段**

```
int count = 1;
do                    //首次迭代时不检查条件
{
Console.WriteLine("Hello World");
count++;
} while (count <= 5); //检查条件：如果为真，则执行 do 代码块
```

清单 1-32. 使用 `do-while` 循环打印 `Hello World` 5 次

**解释**

当 `do-while` 首次运行时，它不会检查条件；而是直接运行其内部的代码。当第一次迭代完成后，它才会检查条件以决定是否进行第二次迭代。只要条件为真，它就会持续重复此过程。

### For 循环

`For` 循环用于需要固定次数地重复执行某段代码块的情况。

**语法**

```
for(变量初始化; 条件; 递增/递减)
{
//运行代码：直到条件为真
}
```

**解释**

让我们来理解 `for` 循环的语法。

*   `变量初始化`：在此部分，变量被声明并初始化（或仅初始化），当控制进入循环时，此语句（循环的第一部分）仅执行一次。

*   `条件`：条件仅在返回 `true` 时，才允许循环迭代执行代码块。

*   `递增/递减`：递增/递减有助于控制循环的迭代次数。

**代码片段**

```
for(int count = 1; count <= 5; count++)
{
Console.WriteLine("Hello World");
}
```

清单 1-33. 使用 `for` 循环打印 “Hello World” 5 次

**解释**

`int count = 1;` 这里 `count` 值被初始化为 `1`；随后，会检查条件是否满足，如果满足，控制权进入循环体，执行其中所有语句。执行完一次循环迭代后，控制权会移回 `for` 循环签名处，执行 `count++;`，这使得 `count` 变量能够记住已执行的次数。之后，再次检查条件，如果条件再次满足，则再次进入循环体执行所有语句。只要条件为 `true`，它就会重复相同的循环（检查条件 ➤ 执行循环体 ➤ 递增 `count` 的值）。

**注意**

当迭代次数和终止条件都已确定时，可以使用 `For` 循环。

### Foreach 循环

`Foreach` 循环始终作用于集合；迭代次数取决于其集合的长度。在每次迭代中，`foreach` 循环会获取集合中下一个索引的值。

**语法**

```
foreach(var item in 集合)
{
//运行代码
}
```

**代码片段**

```
int[] array = { 1, 2, 3, 4, 5 };    //整数集合
foreach (int item in array)         //遍历集合的每个索引
{
Console.WriteLine(item);         //打印该索引中存储的值
}
```

清单 1-34. 使用 `foreach` 循环遍历数组

**解释**

让我们分解 `foreach` 的代码片段，并逐步理解其工作原理。

*   `int item`：是一个占位符变量，用于存储数组特定索引处的值。

*   `in` 是一个关键字，用于获取 `array[index]` 的值，直到在数组的连续迭代中获取所有索引值。

*   `array` 是在 `foreach` 循环上方定义的 `int[]` 集合的名称。

**注意**

在 `foreach` 循环中遍历集合时，我们不能修改集合的值。

### C# 中的跳转语句

跳转语句允许程序控制权在程序执行期间的任何特定位置，从一个点移动到另一个点。

以下是我们在 C# 中可以使用的跳转语句：

*   `Goto`

*   `Break`

*   `Continue`

*   `Return`

*   `Throw`

#### Goto

`goto` 语句是一种跳转语句，它将控制权转移到一个带标签的语句。`goto` 语句需要一个标签来标识控制权将要去的位置。标签是任何有效的标识符，并且必须后跟一个冒号。标签放置在控制权要转移到的语句之前。

`goto` 语句的一个常见用途是在 `switch-case` 或嵌套循环中转移控制权，以便在工作完成或根据场景需要时改变控制流。

**语法**

```
标签:
//一些代码
goto 标签;
或者
goto 标签;
标签:
//一些代码
```

**Switch Case 中的 Goto 语句**

```
char character = 'e';
switch (character)
{
case 'a':
{
Console.WriteLine("Character is a vowel.");
break;
}
case 'e':
{
goto case 'a';
}
case 'i':
{
goto case 'a';
}
case 'o':
{
goto case 'a';
}
case 'u':
{
goto case 'a';
}
case 'y':
{
Console.WriteLine("Character is sometimes a vowel.");
break;
}
default:
{
Console.WriteLine("Character is a consonant");
break;
}
}
//输出:
Character is vowel.
```

清单 1-35. 在 `switch-case` 中使用 `goto`

**解释**

在上面的代码示例中，控制权跳转到 case `'e'`。在 case `'e'` 内部，执行 `goto case 'a'` 语句，然后控制权跳转到 case `'a'` 代码块，并在输出屏幕上打印 “Character is vowel.”。

**循环中的 Goto 语句**

让我们再举一个简单的例子来更清晰地理解 `goto`：

```
int[] numbers = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
for (int i = 0; i < 10; i++)
{
if (numbers[i] == 8)
{
goto Control;
}
}
Console.WriteLine("End of Loop");
Control:
Console.WriteLine("The number is 8");
//输出
//The number is 8
```

清单 1-36. 在 `for` 循环中使用 `goto`

**解释**

在上面的例子中，每当编译器检测到 `numbers[i]` 的值为 `8` 时，编译器就会跳转到标签 `Control`，并开始执行标签 `Control` 之后的代码。因此输出将只是 “The number is 8”。

**注意**

`goto` 语句有两种形式：向前跳转和向后跳转。图 1-4 展示了 `goto` 语句向前和向后的流程。

![A430224_1_En_1_Fig4_HTML.jpg](img/A430224_1_En_1_Fig4_HTML.jpg)

图 1-4. `Goto` 语句的流程

*   带有循环示例的 `Goto` 语句展示了向前跳转

*   带有 Switch 的 `Goto` 语句展示了 `goto` 语句的向后跳转。

**注意**

避免在会导致代码不可达的场景中使用 `goto` 语句。

#### Break

`Break` 是一个关键字，也是一个跳转语句，它终止循环或 `switch` 语句中的程序流程（即，跳过当前块并移动到外部块或后续代码）。

##### 在循环中使用 break 语句

```
int[] numbers = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
for (int i = 0; i < 10; i++)
{
if (numbers[i] == 3)
{
break;
}
Console.Write(numbers[i]);
}
Console.WriteLine("End of Loop");
```

清单 1-37. 在 `for` 循环中使用 `break`

**解释**

当上述代码片段执行时，输出将是 “End of Loop”。让我们理解这是如何发生的。

当 `for` 循环内部的 `if` 条件满足时，`break` 关键字将被执行。它终止循环的剩余迭代，并将控制权跳出循环，开始执行循环外部的代码，即 `Console.WriteLine("End of Loop");`。

#### Continue

`Continue` 语句也是一个跳转语句，它跳过当前迭代，并将控制权转移到循环的下一次迭代。

`Continue` 是一个关键字，与 `break` 类似，但具有上述行为。

##### 在循环中使用 continue 语句

```
int[] numbers = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
for (int i = 0; i < 10; i++)
{
if (numbers[i] == 5)
{
continue;
}
Console.Write(numbers[i]);
}
Console.WriteLine("End of Loop");
```

清单 1-38. 在 `for` 循环中使用 `continue`

**解释**

在这个例子中，`for` 循环将正常工作，但当 `numbers[i]` 的值变为 `5` 时，它会跳过该次迭代，这意味着它将停止执行当前迭代的剩余部分，并进入下一次迭代。

```
//输出
1234678910 End of Loop
```

#### Return

`Return` 也是一种跳转语句，它能将程序控制权返回给调用方法。根据方法的性质（即方法的返回类型），它可以返回一个值或不返回任何值。

`Return` 也是一个具有上述行为的关键字。

##### 在方法中使用 return (a)

```
static int getAge()
{
return 20;
}
static void Main(string[] args)
{
Console.WriteLine("Welcome to Exam 70-483 Certification");
int age = getAge();
Console.WriteLine("Age is: " + age);
}
清单 1-39.
在方法中使用“return”
```

**解释**

在此示例中，方法 `getAge()` 的类型是 `int`，因此该方法返回 `int` 类型的值，并且控制权会自动返回到调用它的位置，即 `main` 方法中的 `int age=getAge()`。因此，方法 `getAge` 返回的值存储在 `age` 变量中。

##### 在 Main 方法中使用 return 语句 (b)

```
static void Main(string[] args)
{
Console.WriteLine("Welcome to Exam 70-483 Certification");
return;
Console.WriteLine("This Statement will never executed!");
}
清单 1-40.
Main 方法中的 return 语句
```

**解释**

在上面的第二个示例中，方法的返回类型是 `void`，意味着不返回任何内容，因此无需返回值。在这种情况下，我们使用不带值的 `return` 语句，它有助于跳过方法中剩余的语句，并将控制权跳转回调用该方法的位置。注意：

*   如果在 `try/catch` 块中使用了 `return` 语句，并且该 `try/catch` 块包含 `finally` 块，那么在这种情况下 `finally` 块也会执行，之后控制权才会返回给调用方法。

*   提示：`return` 语句之后的代码是不可达的。因此，如果我们只想在满足特定条件时跳过方法中剩余的语句，否则执行完整的方法，那么明智的做法是在 `if-else` 块内部使用 `return` 语句。

## C# 中的方法

方法包含一系列执行特定功能的代码语句。它有助于更好地组织代码，消除代码重复，并帮助反复重用代码。

**语法**

*   `Method_Name`：方法具有唯一的名称，这有助于在调用时重用代码的功能。

*   `Return_Type`：方法包含一系列操作数据并生成结果的代码语句。如果该结果需要在代码的其他地方使用，则必须将数据返回到调用它的位置。`Return_Type` 帮助我们描述方法将返回什么类型的数据。如果方法不返回任何值，则使用 `void` 作为其返回类型。

*   `Parameter_List`：我们可以通过 `parameter_list` 向方法传递值。值的类型必须与方法的参数类型匹配。

*   `Method Body`：在这里我们编写方法必须包含的代码语句。只有当方法在代码中通过其名称被调用时，它才会执行。

```
Return_Type      Method_Name    (Parameter_List)
{
//TODO: 方法体
}
```

**代码片段**

假设我们要创建一个方法，该方法接收两个 `int` 值，将它们相加并返回结果。

```
int Sum (int a, int b)
{
int add = a + b;
return add;
}
清单 1-41.
返回结果
```

现在，方法有一个参数列表。这些参数在 `add` 变量中相加；在下一个语句中，返回存储在变量 `add` 中的值。注意，返回变量的类型必须与方法的 `return_type`（`int`）匹配。

**注意**

在方法体内部定义的所有变量都是局部变量。

### 命名参数

方法中的命名参数帮助我们以任意顺序传递值。我们只需要使用参数名称加上冒号（`:`）并在那里传递值即可。例如，在前面的方法示例中，我们创建了 `Sum` 方法，它接收两个参数 `(int a, int b)`。现在，使用命名参数，我们可以先传递 `b` 的值，最后传递 `a` 的值。

```
Sum (b: 5, a: 10);
清单 1-42.
在方法调用期间使用命名参数传递值
```

### 可选参数

当我们在方法签名中定义参数列表时，为所有参数传递值就变成了强制性的要求。可选参数使我们能够将某个参数标记为可选的，这样我们就可以在不传递可选参数值的情况下调用方法。

我们只需要为那些应标记为可选的参数赋予一些默认值即可。这样做允许用户在调用方法时不必向可选参数传递值。

```
int Sum(int a, int b = 1)
{
int add = a + b;
return add;
}
清单 1-43.
定义可选参数
```

现在，看一下参数 `int b`；它有一个默认值 = 1，这有助于用户在不传递 `int b` 值的情况下调用 `Sum` 方法。在这种情况下，`int b` 将具有默认值 = 1。如果用户传递了 `int b` 的值，那么默认值将被用户提供的最新值覆盖。例如，

```
Sum (10);      //a = 10, b = 1
Sum (10, 5);   // a = 10, b = 5
清单 1-44.
在方法调用期间使用可选参数的特性
```

### 使用 ref 关键字按引用传递

`ref` 关键字帮助我们按引用传递参数。对方法中参数值的任何更改都会反映到原始变量值的相同更改上，即方法参数被调用的地方。

**语法**

使用 `ref` 关键字按引用传递参数的语法非常简单。只需在方法签名中定义参数之前以及调用方法时传递参数之前写入 `ref` 关键字即可。

```
myMethod(ref data);
//调用方法时，在参数值前使用“ref”
void myMethod(ref int d)
{
//TODO:
}
//在方法定义中，在参数定义前使用“ref”
```

**示例**

在下面的代码中，我们将 `ref` 参数的值增加 1。相同的更改将反映到调用方法的原始变量中。

```
class Program
{
static void PassByRef(ref int i)
{
i = i + 1;
}
static void Main(string[] args)
{
int j = 0;
PassByRef(ref j);
Console.WriteLine(j);   //j = 1
}
}
清单 1-45.
通过按引用传递方法参数来更改变量的原始值
```

在上面的代码中，查看 `PassByRef()` 方法的定义，`ref` 关键字写在 `int i` 之前，这告诉我们此参数将接收引用，而不是其值。现在再看 `Main()` 方法内部，其中调用了 `PassByRef()`。这里我们也在作为参数传递的变量 `j` 之前写了 `ref`。它告诉编译器传递 `j` 的引用（而不是 `j` 的值），这本质上是一个内存地址。在下一个语句中，我们打印 `j` 的值。那么，在 `PassByRef()` 中发生的每一次更改都会对 `j` 产生相同的更改，这意味着 `j` 的值现在是 1。

### 使用 `out` 关键字进行引用传递

`out` 关键字的作用与 `ref` 关键字相同。区别在于，我们可以使用 `out` 关键字将未初始化的变量传递给方法的参数。此外，它还用于从方法中获取多个返回值。`out` 表示一个引用参数，这意味着 `out` 关键字通过引用传递参数。

**注意**

`out` 变量的值必须在方法体内进行初始化。

**语法**

`out` 关键字的语法与 `ref` 关键字相同。我们在方法签名中定义参数之前，以及在调用方法时传递参数之前，将 `out` 关键字写在参数前面。

```
MethodName(out variableName);
// 调用方法时，在参数前使用 out 关键字
void MethodName(out v)
{
//TODO:
}
// 定义方法时，在参数前使用 out 关键字
```

**示例**

在下面的代码中，我们在方法内初始化了一个参数值。同样的更改会影响作为方法参数传递的变量。

```
class Program
{
    static void outMethod(out int i)
    {
        i = 1;
    }
    static void Main(string[] args)
    {
        int j;
        outMethod(out j);
        Console.WriteLine(j);   // j = 1
    }
}
```
清单 1-46.
通过 `out` 关键字将空变量传递给方法参数，并在方法体内对其进行初始化

在 `Main` 方法中，可以看到变量 `j` 未被初始化，并传递给了 `outMethod`。在将其传递给 `outMethod` 时，我们必须编写 `out` 关键字。在 `outMethod` 方法体内，`i` 的值被初始化为 1。同样的更改会影响 `Main` 方法中的原始变量 `j`，因为 `j` 的值现在是 1。

### 使用 `params` 数组传递不限数量的方法参数

方法的参数数量取决于方法签名中参数列表的长度。例如，在我们之前的 `Sum` 方法示例中，我们无法向其参数传递超过两个值。但是，使用 `params` 数组，我们可以传递不限数量的参数。

**语法**

使用 `params` 数组的语法很简单：只需在方法参数列表中的数组类型前写上 `params` 即可。

```
void myMethod ( params int[] args )
{
    //TODO:
}
```

**示例**

假设我们需要创建一个方法，该方法接受不限数量的参数，并返回所有参数值的总和。

```
int Sum(params int[] args)
{
    int add = 0;
    foreach (int item in args)
    {
        add = add + item;
    }
    return add;
}
```
清单 1-47.
添加不限数量的参数并返回其结果

在上面的代码片段中，可以看到 `params` 关键字用在 `int` 数组之前。方法体中的代码简单明了。它遍历所有参数，并将每个参数与下一个值相加。最后，它返回所有参数的总和。

```
Sum (1, 2, 3, 4, 5);    // 返回 15
```

在上面的代码行中，调用了 `Sum` 方法，传递了 5 个参数，它返回这 5 个参数的总和（即 15）。

**注意**

1.  一个方法不应有多个 `params` 数组。
2.  如果有多个参数，`params` 数组应该是最后一个参数。

## 总结

*   `var` 是一种隐式类型；它可以在编译时存储任何类型的数据。
*   运算符是操作数据以产生所需结果的特殊符号。
*   C# 是一种强类型语言。
*   隐式类型转换中不会丢失数据。隐式类型转换不需要特殊语法。
*   显式类型转换中可能会丢失数据。显式类型转换需要特殊语法。
*   交错数组是数组的数组，这意味着交错数组的行数是固定的，但列数不固定。
*   在方法参数中使用 `ref` 关键字可以通过引用传递数据。
*   使用 `params` 数组可以在方法中传递不限数量的参数。
*   当需要比较给定的常量时，使用 `switch`。
*   要重复执行语句，请使用循环。
*   要遍历集合，请使用 `foreach` 循环。
*   使用跳转语句（例如 `goto`、`break`、`continue` 和 `return`）来改变程序的正常流程。

## 代码挑战

### 挑战 1：开发一个算术计算器应用程序

开发一个计算器应用程序，帮助用户对两个值进行加、减、乘、除运算。

输出应如下所示：

```
按以下任意键执行算术运算：
1 - 加法
2 - 减法
3 - 乘法
4 - 除法

输入值 1：10
输入值 2：20
10 + 20 = 30
是否要继续（Y/N）？
```

提示：

*   为 `+`、`–`、`*`、`/` 使用单独的方法。
*   使用 `switch-case` 结构来选择用户的选择。
*   使用 `while` 循环重复程序，直到用户按下 `N`。

### 挑战 2：开发一个学生成绩单应用程序

开发一个成绩单应用程序，保存学生的分数信息；按降序显示每个学生的排名和成绩单。

要求

*   每个学生有三门科目（英语、数学和计算机）。
*   应用程序将保存每个学生的分数以及学生姓名。
*   应用程序将计算总分。
*   应用程序将按降序显示排名和成绩单。

输出应如下所示：

```
输入学生总数：2
输入学生姓名：Lakhtey
输入英语成绩（满分 100）：50
输入数学成绩（满分 100）：60
输入计算机成绩（满分 100）：30
*********************************************
输入学生姓名：Ali Asad
输入英语成绩（满分 100）：60
输入数学成绩（满分 100）：70
输入计算机成绩（满分 100）：30
****************成绩单*******************
****************************************
学生姓名：Ali Asad，排名：1，总分：160/300
****************************************
学生姓名：Lakhtey，排名：2，总分：140/300
****************************************
```

提示：

*   使用多维数组存储学生信息。
*   使用循环遍历每个学生的信息以生成报告。

## 实践考试题

### 问题 1

以下哪些方法可以帮助我们将字符串类型数据转换为整数？选择两项。

1.  `Convert.toInt32();`
2.  `Convert.Int32();`
3.  `int.parse();`
4.  `parse.int();`

### 问题 2

假设你正在实现一个名为 `Show` 的方法，该方法能够接受不限数量的 `int` 参数。你将如何定义其方法签名？

1.  `void Show(int[] arg)`
2.  `void Show(params int[] arg)`
3.  `void Show(int a)`
4.  `void Show(ref int a)`

### 问题 3

你正在开发一个保存用户信息的应用程序。该应用程序包含以下代码段（包含行号以供参考）。

```
01       public bool IsNull(string name)
02      {
03          return true;
04      }
```

你需要评估一个名称是否为空。

你应该在第 03 行插入哪个代码段？

```
A)
if (name = null)
{
    return true;
}
B)
if (name == null)
{
    return true;
}
C)
if (null)
{
    return true;
}
D)
if (!name)
{
    return true;
}
```

### 问题 4

你需要使用 null 合并运算符来确保 `name` 变量必须有一个非空的值。选择在 C# 中使用 null 合并运算符的正确方式。

1.  `string name = n ?? "No Name";`
2.  `string name = "No Name" ?? null;`
3.  `string name = "No Name" ? null;`
4.  `string name = null ? "No Name";`

### 问题 5

你会使用哪个跳转语句来跳过当前循环迭代并开始下一次迭代？

1.  `Break`
2.  `Continue`
3.  `Goto`
4.  `Return`

### 答案

1.  A, C
2.  B
3.  B
4.  A
5.  B