# 2. 字符串与数组

在 C# 编程中，你有多种数据类型。例如，要存储不同范围的整数，你可以使用整型（`int`、`short`、`long`、`byte`、`sbyte`、`uint`、`ushort`、`ulong` 和 `char`）。类似地，你有浮点型（`float`、`double` 和 `decimal`）来存储浮点数。这些类型支持不同的精度和范围。你还有 `bool` 类型来存储 `true` 或 `false` 值，以及 `string` 数据类型来存储文本。还有自定义数据类型，你将在本书的第二部分学习。

本章的目标不是检查你是否记住了所有这些类型及其支持的范围。我知道它们无法通过一次阅读就记住，并且关于它们支持范围的信息可以轻松地从参考书或在线资料中获得。在第一章中，我介绍了一些有用的数据类型。在本章中，我将介绍另外两个重要的数据类型：字符串和数组。你可以猜到原因：它们也属于 C# 编程中最常见的构建块。完成本章后，你将能够回答以下问题：

*   如何在程序中使用 `string` 数据类型？
*   如何使用 `String` 类中常见的内置方法？
*   `String` 变量与 `StringBuilder` 有何不同？
*   如何将字符串转换为 `int`？
*   如何在程序中使用可为空引用类型？
*   如何在 C# 中创建数组？
*   C# 数组有哪些不同类型，如何使用它们？
*   如何使用 `System.Array` 类中常见的内置方法？
*   如何遍历字符串或数组？

现在让我们回顾并测试你对这些主题的理解。

## 理论概念

本节包含关于 C# 中字符串和数组的理论问题与答案。

### C# 中的字符串

**2.T1 什么是 C# 中的字符串数据类型？**

**答案：**

你可以使用 `string` 类型来存储任意长度的文本。在 C# 中，你可以使用 `string` 关键字来表示字符串。要创建字符串数据类型或为其赋值，请使用双引号，如下所示（此代码使用常规字符串字面量初始化字符串变量）：

```csharp
string title = "Welcome to C# Programming.";
```

你需要记住，这些字符串是 Unicode 字符的*不可变*序列。

**作者注：** 字符串对象是 `System.Char` 对象的顺序集合。一个 `System.Char` 对象对应一个 UTF-16 代码单元。因此，你可以说字符串表示的是由 UTF-16 代码单元序列组成的文本。在 C# 中，`string` 关键字是 `System.String` 的别名。类似地，你可以分别使用 `int` 和 `char` 关键字来表示 .NET 类型 `System.Int32` 和 `System.Char`。

**2.T2 我们可以使用不同的方法在控制台中打印字符串变量。你能演示其中一些方法吗？**

**答案：**

以下是带有注释的示例代码，供你参考：

```csharp
string name= "John";
double balance = 250.56;
// 使用格式化
Console.WriteLine("Hi {0}, you have ${1} left.",
name,balance);
// 使用 String.Format
string str = String.Format("Hi {0}, you have ${1} left.",
name, balance);
Console.WriteLine(str);
// 使用字符串拼接
Console.WriteLine("Hi " + name + ", you have $" + balance + "
left.");
// 使用字符串插值（C# 6 及更高版本）
Console.WriteLine($"Hi {name}, you have ${balance} left.");
```

当你运行此代码时，你会看到每一行都产生相同的输出，如下所示：

```
Hi John, you have $250.56 left.
Hi John, you have $250.56 left.
Hi John, you have $250.56 left.
Hi John, you have $250.56 left.
```

**2.T3 字符串是值类型还是引用类型？**

**答案：**

C# 中的字符串数据类型是引用类型。

**作者注：** `object`、`string` 和 `dynamic` 类型是引用类型的例子。`int`、`float`、`double`、`decimal` 等是值类型的例子。第 3 章详细讨论了 C# 中的值类型。在第 9 章中，你将了解更多关于 C# 中值类型和引用类型的知识。

**2.T4 `String` 和 `StringBuilder` 有什么区别？**

**答案：**

*字符串是不可变的*（不可编辑）。这意味着，如果你对给定的字符串实例执行某些操作，并且这些操作导致原始字符串发生更改，那么将创建一个包含更新值的新字符串实例（在内存中的不同位置）。

另一方面，`StringBuilder` *对于此类操作不会创建新实例，因此它是可变的。* 它会在现有实例中更新更改。

**作者注：** 你还应该记住，`String` 类位于 `System` 命名空间中，但 `StringBuilder` 位于 `System.Text` 命名空间中。2.P10 演示了一个程序来展示 `String` 和 `StringBuilder` 之间的区别。

**2.T5 你如何区分 `String.Join()` 和 `String.Concat()` 方法？**

**答案：**

当你认为字符串应该由分隔符分隔时，使用 `String.Join()` 更好。考虑以下程序并查看输出以更好地理解：

```csharp
string[] animalStore = { "Tigers","Lions","Elephants" };
string animals = string.Concat(animalStore);
Console.WriteLine($"The circus has {animals}");
animals = string.Join(",", animalStore);
Console.WriteLine($"The circus has {animals}");
```

当你运行此代码时，你会看到以下输出：

```
The circus has TigersLionsElephants
The circus has Tigers,Lions,Elephants
```

在这种情况下，你可以看到调用 `String.Join` 方法使输出更具可读性。

**作者注：** 2.T6 中的问答属于 C# 的高级主题。你可能需要理解对象、引用和字符串驻留的概念。字符串驻留的必要性可以通过享元设计模式来理解。但我已经通过一小段代码让你更容易理解这个概念。不过，如果这对你来说很难，你可以暂时跳过！

**2.T6 假设你看到以下代码段：**

```csharp
string str1 = "Hello reader!";
string str2 = "Hello reader!";
```

**这段代码会创建两个字符串对象吗？**

**答案：**

不会，两个引用 `str1` 和 `str2` 都将指向同一个对象。为了确认这个答案，你可以使用 `ReferenceEquals` 方法，它可以帮助你确定指定的 `System.Object` 实例是否为同一个实例。因此，考虑以下代码：

```csharp
string str1 = "Hello reader!";
string str2 = "Hello reader!";
Console.WriteLine(object.ReferenceEquals(str1,str2)); // True
```

当你运行此代码时，你会看到以下输出：

```
True
```

这背后的原因是什么？微软文档在 [`https://docs.microsoft.com/en-us/dotnet/api/system.string.intern?view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.string.intern%253Fview%253Dnet-6.0) 中说明如下：

> *公共语言运行时通过维护一个称为“驻留池”的表来节省字符串存储空间，该表包含对程序中声明或以编程方式创建的每个唯一字符串字面量的单个引用。因此，具有特定值的字符串字面量实例在系统中只存在一次。*

但有趣的是，如果你有以下代码段（注意粗体中的更改）：

```
string str1 = "Hello reader!";
string str2 = "Hello reader!";
string str3 = "reader!";
string str4 = "Hello " + str3;
Console.WriteLine(object.ReferenceEquals(str1,str2)); // True
Console.WriteLine(object.ReferenceEquals(str1, str4));// False
```

那么当你运行此代码时，你会看到以下输出（注意最后一行的粗体）：

```
True
False
```

对输出的最后一行感到困惑吗？让我解释一下：虽然 `str3` 是一个常量，但 `str4` 不是。这是因为常量和变量的组合不能是常量。因此，编译器无法预先知道此表达式的值。所以，在这种情况下，`str1` 和 `str2` 并不指向同一个对象；相反，它们指向不同的对象。

### C# 中数组的使用

#### 2.T7 C# 中的数组是什么意思？

**答案：**

数组包含同类型的数据。它们的长度是固定的（不过 `System.Collection` 可以提供动态大小的数组），并且其中的元素存储在连续的内存位置。数组可以是单维的、多维的（通常称为矩形数组）或交错数组。

**作者注：** 数组可以包含任何类型的元素，包括数组类型。

#### 2.T8 如何在 C# 中创建数组？

**答案：**

数组通过在元素类型后加方括号来表示。以下代码行可用于声明一个包含三个 `int` 类型元素的单维数组：

```
int[] numbers = new int[3];
```

以下是向此数组中插入元素的示例代码：

```
numbers[0] = 5;
numbers[1] = 12;
numbers[2] = 7;
```

你可以使用 `for` 循环（尽管这不是必须的）来显示这些元素，如下所示：

```
for (int i = 0; i < 3; i++)
{
Console.WriteLine(numbers[i]);
}
```

这是一个简单的演示，我们知道这个数组中只有三个元素。但最好使用数组的 `Length` 属性来遍历数组。示例如下：

```
for (int i = 0; i < numbers.Length; i++)
{
Console.WriteLine(numbers[i]);
}
```

你也可以使用以下任一替代方法来创建数组。

```
// 替代方法-2。
int[] numbers = new int[] { 5, 12,7 };
// 替代方法-3。
int[] numbers = { 5, 12, 7 };
// 替代方法-4。
// 对于显式实例化，也允许使用 var
var numbers = new int[] { 5, 12, 7 };
```

这里你使用了整数数组。如果需要，你也可以创建其他类型的数组。

#### 2.T9 C# 中的多维数组是什么？

**答案：**

多维数组有两种类型：矩形数组和交错数组。

*   在矩形数组中，每一行都有相同数量的列。

*   交错数组是数组的数组，其大小可能不同。换句话说，在交错数组中，每一行可以有不同数量的列。交错数组也称为不规则数组。

**要点记忆**

请记住，要声明一个矩形数组，你需要使用逗号分隔每个维度，例如 `int[,] elements = new int[row, column];`。

对于交错数组，你需要使用连续的方括号来表示每个维度，例如 `int[][] matrix = new int[outmost_dimension][];`。

#### 2.T10 如何在 C# 中创建矩形数组？

**答案：**

你可以使用显式值创建一个矩形数组，如下所示：

```
    int[,] rectArray = {
    {10, 20,30},
    {40, 50,60},
    };
```

或者，你也可以采用以下风格：

```
    int row = 2, column = 3;
    int[,] elements = new int[row, column];
    elements[0, 0] = 10;
    elements[0, 1] = 20;
    elements[0, 2] = 30;
    elements[1, 0] = 40;
    elements[1, 1] = 50;
    elements[1, 2] = 60;
```

由于这是一个维度为 2x3 的矩形数组，你可以使用以下代码来打印数组元素：

```
    Console.WriteLine("矩形数组如下：");
    for (int i = 0; i < 2; i++)
    {
    for (int j = 0; j < 3; j++)
    {
    Console.Write(rectArray[i, j] + "\t");
    }
    Console.WriteLine();
    }
```

以下是供你参考的示例输出：

```
    矩形数组如下：
    10      20      30
    40      50      60
```

**作者注：** 所有数组都实现了 `IEnumerable`。因此，你也可以使用 `foreach` 语句来遍历数组。但微软文档（[`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/using-foreach-with-arrays`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/using-foreach-with-arrays)）告诉我们，对于多维数组，使用嵌套的 `for` 循环更有利于控制数组元素的处理顺序。

#### 2.T11 如何在 C# 中创建交错数组？

**答案：**

假设你想创建一个交错数组，其中第一行包含三个元素，第二行包含四个元素，如图 2-1 所示。

![](img/527480_1_En_2_Fig1_HTML.jpg)

交错数组表示示意图。左侧的一个黑色方框指向两个垂直堆叠的矩形，分别标记为 0 和 1。矩形 0 指向 3 个水平排列的矩形，分别标记为 0 0、0 1 和 0 2。矩形 1 指向 4 个水平排列的矩形，分别标记为 1 0、1 1、1 2 和 1 3。所有数字都在方括号内。

**图 2-1** 交错数组表示，其中第一行包含三个元素，第二行包含四个元素

以下是使用显式值初始化此类交错数组的示例代码：

```
    int[][] jaggedArray = new int[][]
    {
    new int[] {0,1},
    new int[] {2,3,4},
    };
```

有不同的编码风格。以下是其中一种风格：

```
    int[][] jaggedArray = new int[2][];// 包含两个一维数组
    jaggedArray[0] = new int[2];// 第一行有 2 个元素
    jaggedArray[1] = new int[3];// 第二行有 3 个元素
    // 初始化第一行
    jaggedArray[0][1] = 0;
    jaggedArray[0][1] = 1;
    // 初始化第二行
    jaggedArray[1][0] = 2;
    jaggedArray[1][1] = 3;
    jaggedArray[1][2] = 4;
```

你可以使用以下代码来打印数组元素：

```
    Console.WriteLine("交错数组如下：");
    for (int i = 0; i < jaggedArray.Length; i++)
    {
    for (int j = 0; j < jaggedArray[i].Length; j++)
    {
    Console.Write(jaggedArray[i][j] + "\t");
    }
    Console.WriteLine();
    }
```

以下是供你参考的示例输出：

```
    交错数组如下：
    0       1
    2       3       4
```

**注意**

Eric Lippert 写过一篇很棒的文章（[`https://ericlippert.com/2009/08/17/arrays-of-arrays/`](https://ericlippert.com/2009/08/17/arrays-of-arrays/)），其结论是：“多维不规则数组几乎肯定是一种糟糕的代码味道。但如果能改用泛型集合，情况会好得多。”

#### 2.T12 如何使用 `foreach` 循环打印 2.T11 中的交错数组元素？

**答案：**

以下是使用 `foreach` 循环打印该数组中元素的示例代码：

```
foreach (int[] rows in jaggedArray)
{
    foreach (int i in rows)
    {
        Console.Write(i + "\t");
    }
    Console.WriteLine();
}
```

### 2.T13 C# 中数组的基类是什么？它们是值类型还是引用类型？

**答案：**

C# 中的所有数组都派生自抽象基类型 `System.Array`。C# 中的数组是引用类型。

### 2.T14 什么时候你会优先选择交错数组而不是矩形数组？

**答案：**

交错数组是数组的数组。在某些情况下，它们更好，因为它们支持一行中有不等数量的元素。因此，你不需要为不必要的分配浪费任何内存存储。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，则假定程序的所有部分都属于同一个命名空间。

### 字符串基础

**2.P1 预测以下代码段的输出：**

```
string text1= string.Concat("Hello", "World!");
Console.WriteLine("The text is: "+ text1);
Console.WriteLine($"The text is: {text1}");
```

**答案：**

你将得到以下输出：

```
The text is: HelloWorld!
The text is: HelloWorld!
```

**解释：**

这段代码展示了你可以采用不同的方法来拼接两个字符串。

**2.P2 预测以下代码段的输出：**

```
string text2 = "test";
Console.Write($"The length of 'text2' is: {text2.Length}");
for (int i = 0; i < text2.Length; i++)
{
    Console.Write($"\nThe text2[{i}] contains: {text2[i]}");
}
```

**答案：**

你将得到以下输出：

```
The length of 'text2' is: 4
The text2[0] contains: t
The text2[1] contains: e
The text2[2] contains: s
The text2[3] contains: t
```

**解释：**

这个程序展示了以下几点：

*   你可以使用内置的 `Length` 方法来计算字符串中的字符数。

*   这个程序向你展示了一种读取字符串中单个字符的方法。你可能会注意到，有效的索引值从 0 开始，并且必须小于字符串的长度。

*   这个程序还展示了如何在控制台中打印单引号。

**附加说明：**

在第 1 章中，我告诉过你字符串是可枚举的。因此，你可以使用 `foreach` 循环来打印字符串中的单个字符。示例如下：

```
string text2 = "test";
foreach (char c in text2)
{
    Console.WriteLine(c);
}
```

**2.P3 预测以下代码段的输出：**

```
string text3 = @"Welcome to the ""Dream World"" ";
Console.WriteLine(text3);
Console.WriteLine(text3.ToUpper());
Console.WriteLine(text3.ToLower());
```

**答案：**

你将得到以下输出：

```
Welcome to the "Dream World"
WELCOME TO THE "DREAM WORLD"
welcome to the "dream world"
```

**解释：**

这个程序向你展示了以下几点：

*   你也可以在不使用转义序列的情况下打印双引号。

*   你可以分别使用内置的 `ToUpper()` 和 `ToLower()` 方法将字符串转换为大写或小写。

**2.P4 如何打印像 [https://google.com](https://google.com) 这样的 URL？**

**答案：**

示例代码如下：

```
string url = @"https:\\google.com";
Console.WriteLine(url);
```

**要点记忆**

这里你已经看到了逐字标识符（`@`）的用法。你可以将这个特殊字符用于多种目的。其中一种用法是，你可以使用这个字符使 C# 关键字能够用作标识符。以下带注释的代码描述了这一点：

```
// string for=“abc”; // 编译时错误
string @for= “abc”;// 正确
```

**2.P5 预测以下代码段的输出：**

```
string text5 = "    This is a sample text. ";
Console.WriteLine($"Original line:'{text5}'");
Console.WriteLine($"Trimmed line:'{text5.Trim()}'");
```

**答案：**

你将得到以下输出：

```
Original line:'    This is a sample text. '
Trimmed line:'This is a sample text.'
```

**解释：**

`Trim()` 方法可用于移除字符串中所有前导和尾随的空白字符。

**2.P6 预测以下代码段的输出：**

```
char[] trimChars = { ' ', 't','.','*' };
string text6 = " ***This is a sample text.*** ";
Console.WriteLine($"Original line:'{text6}'");
Console.WriteLine($"Trimmed line:'{text6.Trim(trimChars)}'");
Console.WriteLine($"New trimmed line:
'{text6.TrimEnd(trimChars)}'");
```

**答案：**

你将得到以下输出：

```
Original line:' ***This is a sample text.*** '
Trimmed line:'This is a sample tex'
New trimmed line:' ***This is a sample tex'
```

**解释：**

这个程序展示了如何使用 `Trim()` 方法从字符串中移除一组字符（空白、`t`、点号`.`和 `*`）的所有前导和尾随出现。`TrimEnd()` 方法也可以做到这一点，但它从当前字符串的末尾开始操作。

**2.P7 预测以下代码段的输出：**

```
string emptyString = String.Empty;
string? nullString = null;
Console.WriteLine("Length of the emptyString is {0}",
    emptyString.Length);
Console.WriteLine("Length of the nullString is {0}",
    nullString.Length);
string? emptyString = String.Empty;
string? nullString = null;
Console.WriteLine($"The emptyString's length is:
    {emptyString.Length}");
Console.WriteLine($"The nullString's length is:
    {nullString.Length}");
```

**答案：**

这段代码的最后一行将引发异常。这段代码展示了空字符串和 null 字符串之间的区别。

```
The emptyString's length is: 0
Unhandled exception. System.NullReferenceException: Object reference not set to an instance of an object.
```

**附加说明：**

你可以使用 `IsNullOrEmpty(...)` 方法来测试字符串是 null 还是空。示例如下：

```
Console.WriteLine(string.IsNullOrEmpty(emptyString));//True
Console.WriteLine(string.IsNullOrEmpty(nullString));//True
```

**注意**

我已经向你展示了可空字符串（参见 `string?`）的用法。自 C# 8.0 起，允许使用可为空的引用类型。如果你使用 `string` 而不是 `string?`，你将看到以下警告消息：`CS8600 Converting null literal or possible null value to non-nullable type`。

## 2.P8 预测以下代码段的输出：

```csharp
string text8 = "Reviewing the concepts of C#.";
string welcome1 = text8.PadLeft(text8.Length + 2, '*');
string welcome2 = welcome1.PadRight(welcome1.Length + 3, '#');
Console.WriteLine($"Original line:'{text8}'");
Console.WriteLine($"Updated line:'{welcome2}'");
```

### 答案

你将得到以下输出：

```
Original line:'Reviewing the concepts of C#.'
Updated line:'**Reviewing the concepts of C#.###'
```

### 解释

字符串中的填充用于在字符串的开头或结尾添加一个空格或其他字符。这段代码向你展示了如何使用内置的 `String` 类方法：`PadLeft()` 和 `PadRight()` 在字符串的开头（或结尾）填充特定字符。你可能会注意到这些方法也有重载版本。

### 注意

请记住，在 C# 中，`String` 对象是不可变的。因此，一旦创建，其值就不能再修改。那些看似修改了 `String` 对象的方法，实际上会返回一个包含这些修改的新 `String` 对象。

## 2.P9 如果一个字符串反转后与原字符串相同，则该字符串是回文字符串。你能编写一个程序来检查一个字符串是否是回文吗？

### 答案

你可以反转字符串，然后检查原字符串和反转后的字符串是否相同。这是一个简单的程序：

```csharp
// Console.WriteLine("\n---2.P9---");
Console.WriteLine("Enter the string:");
string? inputStr = Console.ReadLine();
string? reverseStr = ReverseString(inputStr);
Validate(inputStr, reverseStr);
// Reversing a string
static string ReverseString(string str)
{
    char[] tempArray = str.ToCharArray();
    // Reverses the sequence of the elements
    Array.Reverse(tempArray);
    // Change the reversed array to a string
    string reverseStr = new(tempArray);
    // Return this string
    return reverseStr;
}
// Check for the palindrome string
static void Validate(string str1, string str2)
{
    if (str1.Equals(str2))
    {
        Console.WriteLine($"The string: '{str1}' is a palindrome string.");
    }
    else
    {
        Console.WriteLine($"The string '{str1}' is a not palindrome string.");
    }
}
```

### 输出

以下是示例输出（肯定情况）：

```
Enter the string:
abba
The string: 'abba' is a palindrome string.
```

以下是另一个示例输出（否定情况）：

```
Enter the string:
abcd
The string 'abcd' is a not palindrome string.
```

### 作者注

我知道你在想什么。是的，你可以利用将在第 8 章学习/测试的异常处理机制来美化这个程序。不过现在，我们只关注核心部分。我还想让你注意，`Equals` 方法可以判断两个 `System.String` 对象的实例是否具有相同的值。

## 2.P10 你能编写一个程序来演示 `String` 变量和 `StringBuilder` 变量之间的区别吗？

### 答案

让我们看看下面的程序和输出。你会看到 `StringBuilder` 没有创建新的实例。

```csharp
using System.Runtime.Serialization; // For ObjectIDGenerator
using System.Text; // For the StringBuilder uses
Console.WriteLine("***String vs StringBuilder.***");
ObjectIDGenerator idGenerator = new();
bool firstTime = false;
Console.WriteLine("\nWorking with a String instance.");
string text = "Hello";
Console.WriteLine($"The instance id of {text} is {idGenerator.GetId(text, out firstTime)}");
// Creates a new instance ID
text += ",John!";
Console.WriteLine($"The instance id of {text} is {idGenerator.GetId(text, out firstTime)}");
Console.WriteLine("\nWorking with a StringBuilder instance.");
StringBuilder text2 = new("Hello, John!");
Console.WriteLine($"The instance id of {text2} is {idGenerator.GetId(text2, out firstTime)}");
// The following does not create a new instance ID
text2 = text2.Replace("Hello", "Welcome");
Console.WriteLine($"The instance id of {text2} is {idGenerator.GetId(text2, out firstTime)}");
```

编译并运行这段代码。你将得到以下输出：

```
***String vs StringBuilder.***
Working with a String instance.
The instance id of Hello is 1
The instance id of Hello, John! is 2
Working with a StringBuilder instance.
The instance id of Hello, John! is 3
The instance id of Welcome, John! is 3
```

## 2.P11 你能编译以下代码吗？

```csharp
string strInput = "12";
Console.WriteLine(strInput + 5);
int intInput = int.Parse(strInput);
Console.WriteLine(intInput + 5);
```

### 答案

这段代码可以成功编译并运行。你将得到以下输出：

```
125
17
```

### 解释

微软在线文档（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/types/how-to-convert-a-string-to-a-number`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/types/how-to-convert-a-string-to-a-number)）指出：

> 你可以在期望字符串包含的数值类型上使用 `Parse` 或 `TryParse` 方法，例如 `System.Int32` 类型。`Convert.ToInt32` 方法在内部使用了 `Parse`。

在这段代码的第一个例子中，`+`运算符执行的是字符串拼接。因此，`12+5`变成了`125`（即`"12"+"5"="125"`）。在这种情况下，会对非字符串值调用`ToString`方法。在第二个例子中，你使用`Parse`方法将`string`转换成了`int`。所以，这次你看到的是加法运算的结果（`12+5=17`）。

这个在线链接还提出了以下重要观点：

> 在调用`Parse`方法时，你应该始终使用异常处理来捕获解析操作失败时抛出的`FormatException`。

由于我还没有讨论异常处理，所以在这段代码（2.P11）中忽略了这条建议。

## 2.P12 预测以下代码段的输出：

```csharp
if (int.TryParse("123", out int input2))
{
    Console.WriteLine("Successfully parsed the string.");
    Console.WriteLine($"The result is: {input2 + 5}");
}
else
{
    Console.WriteLine("Couldn't parse the given string.");
}
```

### 答案

`TryParse`方法调用成功。因此，你将得到以下输出：

```
Successfully parsed the given string.
The result is: 128
```

### 补充说明

`TryParse`和`Parse`在C#编程中经常使用。为了理解这两个方法的区别，我建议你阅读微软文档（链接见2.P11）。文档指出：

> `Parse`方法返回转换后的数字；`TryParse`方法返回一个布尔值，指示转换是否成功，并通过`out`参数返回转换后的数字。如果字符串格式无效，`Parse`会抛出异常，而`TryParse`会返回`false`。

## 2.P13 以下字符串变量中出现了四次字母“e”：

```csharp
string hello = "Welcome reader!";
```

### 如何找到前三个“e”的索引位置？

### 答案

以下是一个示例代码段：

```csharp
string hello = "Welcome reader!";
int firstIndex = hello.IndexOf('e');
int secondIndex = hello.IndexOf('e', firstIndex + 1);
int thirdIndex = hello.IndexOf('e', secondIndex + 1);
Console.WriteLine($"The given string: {hello}");
Console.WriteLine($"The 1st index of 'e' is at location: {firstIndex}");
Console.WriteLine($"The 2nd index of 'e' is at location: {secondIndex}");
Console.WriteLine($"The 3rd index of 'e' is at location: {thirdIndex}");
```

运行这段代码后，你将看到以下输出：

```
The given string: Welcome reader!
The 1st index of 'e' is at location: 1
The 2nd index of 'e' is at location: 6
The 3rd index of 'e' is at location: 9
```

### 作者注

或者，你可以使用`for`循环来查找‘e’的出现位置，并维护一个计数器来跟踪找到了多少个‘e’。如果计数器为3，则返回该索引值。我把这个练习留给你。你可能注意到，如果找不到特定字符，`IndexOf`方法会返回-1。

### 数组基础

## 2.P14 预测以下代码段的输出：

```csharp
int row = 2, column = 3;
int[,] elements = new int[row, column];
elements[0, 0] = 2;
elements[0, 1] = 5;
elements[0, 2] = -16;
elements[1, 0] = 6;
elements[1, 2] = 19;
Console.WriteLine("矩形数组如下：");
for (int i = 0; i < row; i++)
{
    for (int j = 0; j < column; j++)
    {
        Console.Write(elements[i, j] + "\t");
    }
    Console.WriteLine();
}
```

### 答案

你将得到以下输出：

```
矩形数组如下：
2       5       -16
6       0       19
```

### 解释

你看到了一个维度为2x3的矩形数组示例。请注意，我没有为`elements[1,1]`提供值，因此它被初始化为`int`的默认值（因为这是一个`int`数组）。在此示例中，每一行的列数相等（均为三列），因此它是一个矩形二维数组。

### 注意

数值数组元素的默认值为零，但对于引用类型元素，其默认值为`null`。因此，如果你使用一个可以容纳字符串元素的数组，但没有提供所需的值，你会看到默认值被设置为`null`，而不是零。

## 2.P15 预测以下代码段的输出：

```csharp
int[][] jaggedArray = new int[3][];
jaggedArray[0] = new int[4] { 1, 2, 3, 4 };
jaggedArray[1] = new int[6] { 5, 6, 7, 8, 9, 10 };
jaggedArray[2] = new int[2] { 11, 12 };
Console.WriteLine($"位于 [0][1] 的元素={jaggedArray[0][1]}");
Console.WriteLine($"位于 [1][3] 的元素={jaggedArray[1][3]}");
Console.WriteLine($"位于 [2][1] 的元素={jaggedArray[2][1]}");
Console.WriteLine($"jaggedArray[1] 的最后一个元素的索引为 {jaggedArray[1].GetUpperBound(0)}");
Console.WriteLine($"jaggedArray[2] 的第一个元素的索引为 {jaggedArray[2].GetLowerBound(0)}");
```

### 答案

你将得到以下输出：

```
位于 [0][1] 的元素=2
位于 [1][3] 的元素=8
位于 [2][1] 的元素=12
jaggedArray[1] 的最后一个元素的索引为 5
jaggedArray[2] 的第一个元素的索引为 0
```

### 解释

前三行输出很直观。`GetUpperBound`和`GetLowerBound`方法用于检索数组中指定维度的最后一个元素和第一个元素的索引。

## 2.P16 假设交错数组与P2.15中的相同。你能预测以下代码行的输出吗？

```csharp
Console.WriteLine($"jaggedArray[2].GetUpperBound(1) 的值为 {jaggedArray[2].GetUpperBound(1)}");
```

### 答案

你将收到以下运行时错误：

```
Unhandled exception. System.IndexOutOfRangeException: Array does not have that many dimensions.
   at System.Array.GetUpperBound(Int32 dimension)
// 其余输出已省略。
```

## 2.P17 预测以下代码段的输出：

```csharp
int[,] rectArray = new int[3, 4];
Console.WriteLine($"rectArray.Length= {rectArray.Length}");
```

### 答案

你将得到以下输出：

```
rectArray.Length= 12
```

### 解释

`Length`属性返回数组所有维度中元素的总数。此处元素数量为3*4=12。

## 2.P18 预测以下代码段的输出：

```
int[][] jaggedArray3 = new int[3][];
jaggedArray3[0] = new int[4] { 1, 2, 3, 4 };
jaggedArray3[1] = new int[5] { 5, 6, 7, 8, 9};
jaggedArray3[2] = new int[2] { -2,7 };
Console.WriteLine($"jaggedArray3.Length= {jaggedArray3.Length}");
Console.WriteLine($"jaggedArray3[1].Length= {jaggedArray3[1].Length}");
```

**答案：**

你将得到以下输出：

```
jaggedArray3.Length= 3
jaggedArray3[1].Length= 5
```

## 2.P19 预测以下代码段的输出：

```
double[] rates = new double[4] { 2.2, 3.3, 1.1, 5.5 };
Console.Write("原始数组：");
Display(rates);
Array.Sort(rates);
Console.Write("\n 排序后的数组：");
Display(rates);
Console.Write("\n 反转后的数组：");
Array.Reverse(rates);
Display(rates);
static void Display(Array rates)
{
    foreach (double rate in rates)
    {
        Console.Write(rate + "\t");
    }
}
```

**答案：**

你将得到以下输出：

```
原始数组：2.2  3.3     1.1     5.5
排序后的数组：1.1    2.2     3.3     5.5
反转后的数组：5.5  3.3     2.2     1.1
```

**解释：**

`Sort()` 方法按升序对数组元素进行排序。`Reverse()` 方法反转这些元素的顺序。

## 2.P20 预测以下代码段的输出：

```
int[] scores = new int[] { 1, 2, 3, 4, 5 };
scores.SetValue(50, 4);
Console.WriteLine($"scores[3]={scores[3]}");
Console.WriteLine($"scores[4]={scores[4]}");
```

**答案：**

索引位置 4 处的值被更改为 50，但数组的其他元素保持不变。因此，你将得到以下输出：

```
scores[3]=4
scores[4]=50
```