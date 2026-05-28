# 8. 异常处理

当你为应用程序编写代码时，你期望它能按计划执行，但有时你会遇到突如其来的意外。这些意外可能源于一些粗心的错误，比如你实现了错误的逻辑，忽略了程序代码路径中的某些漏洞等。然而，许多软件故障是程序员无法控制的。开发人员通常将这些不期望的情况称为`异常`，在创建应用程序时处理它们至关重要。

## 回顾面向对象编程中的异常处理

在第 1 章中，你了解到包括 C#在内的大多数主流语言主要支持使用`try`、`catch`和`throw`语句进行命令式编程。`try`、`catch`和`finally`这些关键字在函数式编码风格中通常不存在。这是因为它们会中断执行流程，这是一种副作用。事实上，你可能甚至听过这样的建议：不应该使用异常来控制执行流程。这就是函数式编程（FP）倾向于尽可能少地处理错误的原因。

我在其他专门讨论面向对象编程（OOP）的书中写过关于异常处理的章节，但本章不会深入探讨。相反，在快速概述 OOP 中的异常处理之后，本章将向你展示一些基于 FP 的替代方法来处理异常。

老实说，在 FP 中，你可以通过几种不同的方式来处理错误。在本章中，我将主要使用`Either`类型来处理它们，该类型遵循 FP 模式，并且可以在 language-ext 库中找到。但在你看到这些示例之前，让我们快速回顾一下传统 OOP 风格中的异常处理。我们将比较命令式错误处理风格和函数式错误处理风格。

在 OOP 中，你通常使用以下关键字来处理 C#异常：`try`、`catch`、`throw`和`finally`。此外，从 C# 6.0 开始，你可以在`catch`语句中使用上下文关键字`when`来过滤异常。这里我总结了它们的用法：

*   你可以使用`try-catch`块来保护异常。可能抛出异常的代码放在`try`块内，而异常情况则在`catch`块内处理。
*   `finally`块中的代码必须执行。通常，这个块放在`try`块或`try-catch`块之后。
*   当`try`块内引发异常时，控制权会跳转到相应的`catch`或`finally`块。`try`块的剩余部分将不会被执行。
*   你可以将多个`catch`块与一个`try`块关联。在这种情况下，你必须按照从最具体到最不具体的类型顺序放置它们。
*   此外，任何人都可以使用`throw`关键字引发异常。这里有一些示例代码供你参考：

    ```
    try
    {
    // 之前的代码
    throw new IndexOutOfRangeException("一些消息。");
    // 其他代码（如果有）
    }
    // 剩余代码（如果有）
    ```

*   最后，如前所述，你可以使用异常过滤器，当满足特定条件时允许你捕获异常。现在，让我展示一个示例代码片段来演示这一点：

    ```
    catch (Exception ex) when (ex.Message.Contains("Timeout"))
    {
    Console.WriteLine($"捕获到: " + ex.Message);
    }
    ```

**作者注** 所有 C#异常都是运行时异常。因此，不存在编译时检查异常的概念。这是一个设计决策。

### 命令式编程风格

回顾得够多了！让我们开始分析一个简单的程序，它使用一个函数（`GetQuotient`）来执行除法运算。然后，我显示结果。调用此函数可能会导致运行时异常，因此你使用`try-catch`语句块来保护调用。

注意

之前你看到我为扩展方法和自定义库使用了单独的命名空间。当你将类设为公共时，Visual Studio IDE 也会建议你将类型放在单独的命名空间中。通常，这看起来更清晰，但你需要维护额外的缩进。随着本章内容的深入，程序会变得更大，额外的缩进可能会给读者带来困难，尤其是在书中阅读代码时。我已经在使用顶级语句。为了消除额外的缩进，在本章的程序中我将不使用单独的命名空间。同样的说明也适用于本书的其余内容。

#### 演示 1

以下是完整的程序：

```
using OopCsharp;
using static System.Console;
WriteLine("***关于 OOP 中异常处理的案例研究。***");
int dividend = new Random().Next(10, 12);
int divisor = new Random().Next(3);
WriteLine($"被除数: {dividend}, 除数: {divisor}");
int quotient = 0;
try
{
quotient = Calculator.GetQuotient(dividend, divisor);
}
catch (Exception e)
{
WriteLine($"错误: {e}");
}
WriteLine($"商: {quotient}");
class Calculator
{
public static int GetQuotient(int a, int b) => a / b;
}
```

#### 输出

这是一个示例输出（没有异常）：

```
***关于 OOP 中异常处理的案例研究。***
被除数: 10, 除数: 1
商: 10
```

这是另一个示例输出（有异常）：

```
***关于 OOP 中异常处理的案例研究。***
被除数: 11, 除数: 0
错误: System.DivideByZeroException: 试图除以零。
   在 OopCsharp.Calculator.GetQuotient(Int32 a, Int32 b) 位置 E:\MyPrograms\FunctionalC#\ErrorHandlingSolution\Demo1_OOPExceptionHandling\Program.cs:行号 25
   在 Program.$(String[] args) 位置 E:\MyPrograms\FunctionalC#\ErrorHandlingSolution\Demo1_OOPExceptionHandling\Program.cs:行号 12
商: 0
```

## FP 中的异常处理

你已经了解到 FP 喜欢使用诚实函数。你是否注意到在演示 1 中，`GetQuotient`函数是不诚实的？为什么？它本应使用两个整数执行除法运算并返回正确结果（即`int`类型）。但是，当除数为零时，它会引发异常，最终你得到的是错误结果。

### 使用 language-ext

现在的问题是，当有两种可能的结果时，你如何让`GetQuotient`函数变得诚实？这就是`Either`类型可以帮助你的地方。在我们的例子中，`GetQuotient`函数要么返回正确结果（即`int`），要么引发异常。因此，你可以使用`Either<Exception,int>`作为此函数的返回类型。为了获得这种类型，我将使用 language-ext 库。

注意

标准做法是将错误放在左侧，将正确值放在右侧。因此，你会看到`Either<Exception,int>`，而不是`Either<int,Exception>`。

### 介绍 Either 类型

你可以通过一些示例来理解 `Either` 类型。在查看示例之前，我先展示一些关于此类型的定义。

让我们先用 Haskell 这样的纯函数式语言来验证这个概念。在线文档（[`https://hackage.haskell.org/package/category-extras-0.52.1/docs/Control-Monad-Either.html`](https://hackage.haskell.org/package/category-extras-0.52.1/docs/Control-Monad-Either.html)）中写道：

> *Either* 类型表示具有两种可能性的值：类型为 *Either a b* 的值要么是 *Left a*，要么是 *Right b*。*Either* 类型有时用于表示一个要么正确要么错误的值；按照惯例，*Left* 构造器用于保存错误值，*Right* 构造器用于保存正确值（助记：“right”也有“正确”的意思）。

本章我将使用 language-ext 库。它对该类型的描述如下：

> *Either* 单子支持 *L*（左）或 *R*（右）值。*L* 传统上用作错误载体，任何携带 *L* 的 *Either* 单子都会短路任何绑定操作并返回 *L*（类似于 *Exception*）。然而，它们不仅限于此，还可以用于携带替代值，这些值可以通过 *BiMap* 或 *MapLeft* 进行映射。

注意

你可以使用 `Either` 处理任何类型的错误，例如数据收集（例如，缺少文件或注册表项）、数据验证（例如，无效密码或无效电子邮件地址）或严重故障（例如，网络不可用）。在撰写本文时，language-ext 库中有三种不同形式的 `Either`。在本章中，我将使用默认形式 `Either<L, R>`，它不允许其 L 或 R 情况为 null。

这些定义主要强调了以下几点：

*   `Either` 类型帮助你描述两种可能的结果。

本质上只有两个值：左值和右值。左值表示你遇到了错误，右值表示“一切正常”。

## 它是如何工作的？

让我们看一些示例来理解 `language-ext` 库中的 `Either` 类型是如何工作的。在所有这些示例中，你会看到我调用以下接受 `Either` 实例的函数：

```csharp
void PrintResult(Either either)
{
    either.Match
    (
        Left: WriteLine,
        Right: WriteLine
    );
}
```

> **注意**
> 示例 5 展示了标准做法，其中 `Left` 用于指示失败细节，`Right` 用于指示正常路径中的输出。

请注意以下几点：

*   在示例 1 到 4 中，我将使用一个名为 `Test1` 的函数，该函数返回 `Either` 类型。
*   在示例 5 中，我将使用一个名为 `Test2` 的函数，该函数接受 `Either` 作为输入参数。
*   在最后的示例中，我将显式创建两个 `Either` 类型的实例，分别具有左状态和右状态。

这些示例将展示如何在应用程序中创建和使用 `Either` 类型的实例。在测试示例之前，不要忘记在 `.cs` 文件顶部添加以下代码行：

```csharp
using LanguageExt;
using static System.Console;
```

`示例 1：`

以下代码使用一个接受两个整数的函数。我们假设该函数会因以下原因显示三条不同的错误消息：

*   第一个参数为负数。
*   第二个参数为零。
*   第二个参数超过 100。

如果没有错误，该函数将返回整数的和。让我们研究以下代码并分析输出：

```csharp
WriteLine("\nTesting Test1(-2, 7)");
Either temp = Test1(-2, 7);
PrintResult();
WriteLine(temp.IsLeft);
WriteLine(temp.IsRight);

static Either Test1(int a, int b)
{
    if (a < 0) return "Error: the first argument is negative";
    if (b == 0) return "Error: The second argument is 0";
    if (b > 100) return $"Error: {b} exceeds 100";
    // 一切正常；返回和
    return a+b;
}
```

以下是输出。请注意，这次 `temp` 变量处于左状态（即 `temp.IsLeft` 为 `True`）。

```
Testing Test1(-2, 7)
Error: the first argument -2 is negative
True
False
```

你还可以看到返回值被提升为 `Either` 类型。

`示例 2：`

如果在示例 1 中将 `Test1(-2,7)` 替换为 `Test1(1,0)`，你将看到以下输出。请注意，这次 `temp` 变量处于左状态（即 `temp.IsLeft` 为 `True`）。

```
Testing Test1(1,0)
Error: The second argument is 0
True
False
```

`示例 3：`

如果在示例 1 中将 `Test1(-2,7)` 替换为 `Test1(7, 101)`，你将看到以下输出。请注意，这次 `temp` 变量再次处于左状态（即 `temp.IsLeft` 为 `True`）。

```
Testing Test1(7, 101)
Error: 101 exceeds 100
True
False
```

`示例 4：`

如果在示例 1 中将 `Test1(-2,7)` 替换为 `Test1(6,9)`，你将看到以下输出。在这种情况下，函数没有遇到任何错误。请注意，这次 `temp` 变量处于右状态；即 `temp.IsRight` 为 `True`。

```
Testing Test1(6, 9)

False
True
```

> **注意**
> 你可以将 `Either` 视为一个分叉。请注意，这些示例显示，每当“if 条件”满足时，你就会遇到死胡同，并且 `isLeft` 变为 true。你还可以注意到，这里发生了 C# 隐式转换，将值（可以是 `int` 或 `string`）转换为 `Either<string, int>`。

`示例 5：`

给定以下代码：

```csharp
using static System.Console;

static void Test2(Either val)
{
    val.Match
    (
        Right: x => WriteLine($"Correct value: {x}"),
        Left: x => WriteLine($"Incorrect value: '{x}'")
    );
}
```

`Test2("Hello")` 将打印 `Incorrect value: 'Hello'`。

`Test2(5)` 将打印 `Correct value: 5`。

`示例 6：`

现在让我们测试以下代码，其中我重用 `temp` 变量来创建一个具有左状态的 `Either`：

```csharp
// 创建一个处于左状态的 Either
temp = Either.Left("This is an error");
WriteLine(temp);
PrintResult();
```

此代码生成以下输出：

```
Left(this is an error)
This is an error
```

`示例 7：`

现在让我们测试以下代码，其中我重用 `temp` 变量来创建一个具有右状态的 `Either`。

```csharp
// 创建一个处于右状态的 Either
temp = Either.Right(123);
WriteLine(temp);
PrintResult();
```

此代码生成以下输出：

```
Right(123)
```

### 处理单一异常

现在你已经了解了如何使用 `Either` 类型。在演示 1 中，你看到了如何处理异常。让我们使用 `Either` 类型重构代码。在演示 1 中，`Calculator` 函数的返回类型是 `int`。但这次你将看到 `Either<Exception,int>` 返回类型。任何看到此返回类型的人都能预测到，该函数要么引发异常，要么产生预期的 `double` 类型结果。你已经看到，无论哪种情况，返回值都会被提升到 `Either` 中。

#### 演示 2

以下是完整程序：

```csharp
using LanguageExt;
using static System.Console;

WriteLine("***演示 2：函数式编程中的异常处理。***");
int dividend = new Random().Next(10, 12);
int divisor = new Random().Next(3);
WriteLine($"被除数: {dividend}, 除数: {divisor}");
var result = Calculator.GetQuotient(dividend, divisor);
result.Match(
    Right: success => WriteLine($"商={success}"),
    Left: error => WriteLine($"错误: {error}")
);

class Calculator
{
    public static Either<Exception, int> GetQuotient(int a, int b)
    {
        return b == 0
            ? new DivideByZeroException("除数变为零。")
            : (a / b);
    }
}
```

#### 输出

以下是示例输出（无异常）：

```
***演示 2：函数式编程中的异常处理。***
被除数: 10, 除数: 1
商=10
```

以下是另一个输出（有异常）：

```
***演示 2：函数式编程中的异常处理。***
被除数: 11, 除数: 0
错误: System.DivideByZeroException: 除数变为零。
```

#### 问答环节

`8.1 在之前的演示中，你处理了一个仅因一种原因（除数为零）而失败的函数。但函数可能因多种原因失败。在这些情况下我该如何使用它？`

如果你理解了 `Either` 类型的工作机制，这应该不成问题。事实上，在描述示例时，我使用了 `Test1` 函数，它可能因三种不同原因失败。你可以在代码中使用 `Exception` 类时复制这个思路。你知道 `Exception` 类有许多子类，你可以根据需要来使用这些子类。但同时，你应该注意，我并不鼓励你创建大量的 `Exception` 子类。通常，字符串消息和枚举是显示错误的好方法。从演示 3 中你将了解这一点。

### 处理多个异常

假设你想计算表达式 `(a/b)+c` 的值，其中 `a`、`b` 和 `c` 是整数。让我们随机生成数字 `a` 和 `b`，但允许用户提供 `c` 的值。在这种情况下，如果满足以下任一条件，则无法计算表达式的值：

*   `b` 的随机值为 0。
*   用户提供了无效输入。

原因显而易见：违反这些条件将产生异常。你能做一个示例实现吗？

你可以用不同的方式解决这个问题。例如，在面向对象编程风格中，你将可疑代码放在 `try` 块中，并在其后放置多个 `catch` 块。此外，在这种情况下，你必须按照从最具体异常到最不具体异常的顺序放置 `catch` 块。你也可以选择使用 `finally` 块。但如何用函数式风格解决这个问题呢？请继续阅读。

### 演示 3

如果你理解 `Either` 的工作原理，就可以轻松实现这一点。这里有一个示例程序供你参考：

```csharp
using LanguageExt;
using FunctionalCsharp;
using static System.Console;
int a = new Random().Next(10,15);
int b = new Random().Next(3);
string? input = IO.GetUserInput();
WriteLine($"a={a},b={b},c={input}");
WriteLine($"尝试计算:(a / b) + c");
Calculator
.Calculate(a, b, input)
.Match(
Right: x => WriteLine($"结果={x}"),
Left: e => WriteLine($"{e.Message}")
);
static class Calculator
{
/// 
/// 计算 (a/b)+c 并处理多个异常
/// 
public static Either Calculate(
int a, int b, string? input)
{
bool flag = int.TryParse(input, out int c);
return !flag
? new FormatException("无效输入：请输入一个整数。")
: b == 0
? new DivideByZeroException("除数变为零。")
: (a / b) + c;
}
}
static class IO
{
public static string? GetUserInput()
{
WriteLine("请输入一个整数：");
string? input = ReadLine();
return input;
}
}
```

### 输出

以下是示例输出（无错误；我们得到了理想路径）：

```
请输入一个整数：

a=14,b=1,c=3
尝试计算:(a / b) + c
结果=17
```

以下是更多输出（由 `DivideByZeroException` 处理）：

```
请输入一个整数：

a=11,b=0,c=3
尝试计算:(a / b) + c
除数变为零。
```

以下是更多输出（由 `FormatException` 处理）：

```
请输入一个整数：
abc
a=11,b=2,c=abc
尝试计算:(a / b) + c
无效输入：请输入一个整数。
```

### 分析

请注意，我本可以使用 `string` 消息来产生相同的输出，而不是使用 `Exception` 子类。以下是示例实现：

```csharp
public static Either Calculate2(int a, int b,
string? input)
{
bool flag = int.TryParse(input, out int c);
return !flag
? $"无效输入：请输入一个整数。"
: b == 0
? $"除数变为零。"
: (a / b) + c;
}
```

你可以按如下方式使用它：

```csharp
Calculator
.Calculate2(a, b, input)
.Match(
Right: x => WriteLine($"结果={x}"),
Left: WriteLine
);
```

### 问答环节

**8.2 我看到你使用了 `IO` 类。这是必要的吗？**

不，但我想明确表示我正在接受用户输入。这只是一个便捷的方法。当你以函数式编程风格工作时，你会尝试以最佳方式分离输入/输出。总的来说，这是一个好习惯。这就是为什么我将命令式代码放在 `Main` 函数内部。我没有分离其他输入/输出组件，因为我在本书的其他一些程序中也使用了 `Main()` 内部的类似语句来向你展示输出。这些是简单的语句，不会引起任何大问题。不过，如果你担心它们，你可以使用一个函数，比如 `Display`，如下代码所示：

```csharp
using static System.Console;
public static class IO
{
public static void Display(object? msg)
{
WriteLine(msg);
}
}
```

然后将 `WriteLine` 语句替换为 `IO.Display`。我将在接下来的演示中向你展示一个示例。

## 链式异常处理

考虑一家公司，其员工薪资水平各不相同。假设在某个时间点，管理层希望为部分员工提供晋升机会。管理层还确保当员工获得晋升时，该员工将获得至少 10% 的加薪。在这种情况下，可能涉及两个函数。

*   一个函数检查晋升条件。

*   另一个函数决定加薪幅度。

在对此模型进行编程时，你会看到，如果一切顺利，员工会获得晋升和加薪，但这并非必然。原因显而易见：这些函数中的任何一个都可能失败。

### 演示 4

让我们编写一个能基本反映这一点的示例程序。假设公司决定提拔那些薪资不超过 15,000 美元的员工。这就是为什么你会在接下来的程序中看到以下函数：

```csharp
public static Either CheckSalary(Employee
emp)
{
// 检查晋升标准。
// 如果当前薪资超过 15000 美元，则失败
return emp.Salary > 15000
? new Exception($"当前薪资超过 15000 美元。")
: emp with { PromotionStatus = "符合条件" };
}
```

此外，当你提拔一名员工时，最低加薪幅度应为 10%。这就是为什么你会看到以下函数：

```csharp
public static Either ProposeHike(Employee
emp)
{
// 验证为员工提议的加薪幅度。
// 如果提议的加薪幅度低于 10%，则失败
return emp.Hike < 10
? new Exception($"提议的加薪幅度为 {emp.Hike}%，低于 10%。")
: emp with { PromotionStatus = "符合条件" };
}
```

**注意**

我故意在接下来的程序中注入了一个可能的错误，你会看到，为了决定加薪百分比，我生成了一个介于 8 和 14（含）之间的随机数，并将其传递给 `ProposeHike` 函数。因此，当随机数小于 10 时，此函数可能会返回一个异常。

在我们的示例中，只有当员工符合晋升条件时，才能获得加薪。因此，图 8-1 中所示的函数 (`Verify`) 将条件串联起来，并相应地处理错误（为了可读性，已高亮显示并添加注释）。

![](img/603789_1_En_8_Fig1_HTML.png)

一个包含 verify 函数的程序代码。它包含以下语句：显示检查薪资函数的执行、下一个函数的评估、员工是否符合晋升条件、提议的加薪幅度、对加薪提议的重新检查，以及一条显示“无法提拔该员工”的消息。

图 8-1

`Verify` 函数串联了异常。

现在让我们看看完整的程序：

# 串联可能引发错误的函数

```csharp
using LanguageExt;
using static System.Console;
IO.Display("***串联可能引发错误的函数。***");
// 创建两名员工
Employee emp1 = new(id: "E1", salary: 12000);
Employee emp2 = new(id: "E2", salary: 16000.75);
// 提议加薪百分比
int proposedHike = new Random().Next(8, 15);
// 验证晋升资格和提议的加薪
IO.Verify(emp1 with { Hike = proposedHike });
IO.Verify(emp2 with { Hike = proposedHike });
record class Employee
{
    public string Id { get; }
    public double Salary { get; }
    public string PromotionStatus { get; init; }
    public int Hike { get; init; }
    public Employee(
        string id,
        double salary,
        int hike = 0,
        string promotionStatus = "待验证"
    )
    {
        Id = id;
        Salary = salary;
        Hike = hike;
        PromotionStatus = promotionStatus;
    }
    public override string ToString()
    {
        return $"{Id} 的当前薪资为 ${Salary}。";
    }
}
static class HrManager
{
    public static Either CheckSalary(
        Employee emp)
    {
        // 检查晋升标准。
        // 如果当前薪资超过 15000 美元，则失败
        return emp.Salary > 15000
            ? new Exception($"当前薪资超过 15000 美元。")
            : emp with { PromotionStatus = "符合条件" };
    }
    public static Either ProposeHike(
        Employee emp)
    {
        // 验证为员工提议的加薪幅度。
        // 如果提议的加薪幅度低于 10%，则失败
        return emp.Hike < 10
            ? new Exception($"提议的加薪幅度为 {emp.Hike}%，低于 10%。")
            : emp with { Hike = emp.Hike };
    }
}
static class IO
{
    public static void Display(string message) => Console.WriteLine(message);
    public static void Verify(Employee emp)
    {
        HrManager.CheckSalary(emp).Match(
            Right: (Employee emp) =>
            {
                Display(emp);
                // CheckSalary 函数成功执行；因此，评估下一个函数。
                HrManager.ProposeHike(emp).Match(
                    Right: (Employee emp) =>
                    {
                        Display($"他/她符合晋升条件。提议的加薪幅度：{emp.Hike}%");
                    },
                    Left: (Exception e) =>
                    {
                        Display($"请重新检查加薪提议：{e.Message}");
                    }
                );
            },
            Left: (Exception e) =>
            {
                Display($"{emp}无法提拔该员工：{e.Message}");
            }
        );
    }
}
```

## 输出

在本节中，我将展示一些示例输出。你可以看到 `emp2` 永远不会获得晋升，因为其薪资超过 15,000 美元。但 `emp1` 可以获得加薪晋升。重要的输出部分已加粗，供你参考。

**情况 1：** `Employee` 实例 `emp1` 获得晋升和加薪。

```
***串联可能引发错误的函数。***
E1 的当前薪资为 $12000
他/她符合晋升条件。提议的加薪幅度：12%
E2 的当前薪资为 $16000.75。无法提拔该员工：
当前薪资超过 15000 美元。
```

**情况 2：** 验证过程失败。尽管 `Employee` 实例 `emp1` 满足晋升条件，但提议的加薪幅度低于 10%。

```
***串联可能引发错误的函数。***
E1 的当前薪资为 $12000
请重新检查加薪提议：提议的加薪幅度为 8%，低于 10%。
E2 的当前薪资为 16000.75。无法提拔该员工：
当前薪资超过 15000 美元。
```

## 演示 5

上一个演示中的 `Verify` 函数用于串联不同的情况。在本演示中，我们将该函数替换为以下函数：

```csharp
public static void Verify(Employee emp)
{
    HrManager
        .CheckSalary(emp)
        .Bind(HrManager.ProposeHike)
        .Match
        (
            Right: emp => Display($"{emp} 他/她符合晋升条件。提议的加薪幅度：{emp.Hike}%"),
            Left: e => Display($"{emp} 请求失败。错误详情：{e.Message}")
        );
}
```

哪种形式的 `Verify` 函数更好？你喜欢演示 4 中使用的形式还是演示 5 中的形式？我想你会同意，与演示 4 相比，这个重构后的版本可读性更强。

### 要点说明

演示 4 的缩进问题有一个名称。在编程界，我们称之为**厄运金字塔**。你可能见过这种多层嵌套缩进来控制对函数访问的方式。在面向对象编程中，`if` 语句的嵌套相当常见。演示 5 避免了这个问题。

**为了避免重复，我没有展示完整的程序。这是因为，如前所述，你只需要将演示 4 中的 `Verify` 函数替换为这个新函数即可。其余部分没有变化。**

## 输出

该程序的输出与你之前看到的输出几乎相似。我说“几乎”是因为在这个程序中，你在一个公共的 `Match` 块内处理了所有错误（或异常）。为了验证这一点，让我们看一些示例输出，其中我将重要部分加粗，方便你参考。

再次强调，你可以看到 `emp2` 永远不会获得晋升，因为其薪资超过 15,000 美元。但 `emp1` 可以获得加薪晋升。

**情况 1：** `Employee` 实例 `emp1` 获得晋升和加薪。

```
***串联可能引发错误的函数。***
E1 的当前薪资为 $12000。他/她符合晋升条件。提议的加薪幅度：13%
E2 的当前薪资为 $16000.75。请求失败。错误详情：当前薪资超过 15000 美元。
```

**情况 2：** 验证过程失败。尽管 `Employee` 实例 `emp1` 满足晋升条件，但提议的加薪幅度低于 10%。

```
***串联可能引发错误的函数。***
E1 的当前薪资为 $12000。请求失败。错误详情：提议的加薪幅度为 9%，低于 10%。
E2 的当前薪资为 $16000.75。请求失败。错误详情：当前薪资超过 15000 美元。
```

在实际编程中，串联异常（或可能失败的函数）是一项常见活动。你已经看到了关于这个主题的两个演示。

## 问答环节

**8.3 演示 4 和演示 5 展示了两种不同的方法来链式处理可能失败的操作。你更倾向于哪一种方法？**

只要可能，我更喜欢使用演示 5 中展示的方法，因为通过避免“厄运金字塔”，你可以让代码更具可读性。为了说明这一点，假设管理层希望向一位符合晋升条件且加薪幅度至少为 12%的员工赠送一张晚餐券。因此，你引入了以下函数：

```csharp
// 以下函数是为问答 8.3 添加的
public static Either IssueDinnerCoupon(
    Employee emp)
{
    // 判断晚餐券的资格。
    // 如果提议的加薪幅度低于 12%，则失败
    return emp.Hike < 12
        ? new Exception($"要获得晚餐券，最低加薪幅度应为 12%。")
        : emp;
}
```

然后在 `Verify` 函数中按如下方式链式调用它（更改部分以粗体显示）：

```csharp
public static void Verify(Employee emp)
{
    CheckSalary(emp)
        .Bind(GiveHike)
        .Bind(IssueDinnerCoupon)
        .Match
        (
            Right: emp => Display($"{emp}。他/她有资格获得{emp.Hike}%的加薪和一张晚餐券。"),
            Left: e => Display($"请求失败。错误详情：{e.Message}")
        );
}
```

你可以看到，与演示 4 相比，这种方法更具可读性。我们可以将演示 5 的优点总结如下：

*   它避免了“厄运金字塔”；你避免了嵌套缩进。

*   你可以使用函数注入（或接收）行为（而不是像演示 4 那样硬编码行为）。

*   代码易于维护。

## 处理空值

处理空值是一项具有挑战性的任务，而且它们通常难以发现。从未见过 `NullReferenceException` 的开发者几乎是不存在的。关于如何在应用程序中处理空值，已经有很多讨论，并由此衍生出了一些众所周知的技术。例如，熟悉设计模式的开发者都知道空对象模式，在这种模式中，你创建一个特殊对象来避免对空对象实例的检查。具体来说，你通过提供一个什么都不做的默认行为来封装对象的缺失。图 8-2 展示了这种模式的基本结构。

![](img/603789_1_En_8_Fig2_HTML.png)

一个框图展示了空对象模式的基本结构，包含客户端、抽象类或接口、具体类、空类以及“什么都不做”的操作。

图 8-2

空对象模式的基本结构

在 C#中，你可以通过使用`null 条件运算符`：`?.`（用于成员访问）和`?[]`（用于元素访问）来避免空值检查。尽管如此，学习空对象模式对你仍然有益，因为如果需要，你可以为空对象提供一个默认行为（最适合你的应用程序），而不是什么都不做。因此，在调用成员函数之前，检查空值很重要，而 `null` 条件运算符在这种情况下可以帮到你。

但是，你并不总是必须调用成员函数。相反，你可能希望处理函数的返回值。如果你不够小心，函数可能会返回一个`null`值，这会在后续导致典型的问题。因此，我们不能忽视处理空值是一项具有挑战性任务这一事实。维基百科（[`https://en.wikipedia.org/wiki/Tony_Hoare#:~:text=Speaking%20at%20a%20software%20conference,oriented%20language%20(ALGOL%20W)`](https://en.wikipedia.org/wiki/Tony_Hoare%2523:%257E:text%253DSpeaking%20at%20a%20software%20conference,oriented%20language%20%2528ALGOL%20W%2529)）也认同这一点。

在 2009 年的一次软件会议上发言时，托尼·霍尔为发明空引用而道歉。

> *我称它为我的十亿美元错误。那是在 1965 年发明空引用的时候。当时，我正在为面向对象语言（ALGOL W）中的引用设计第一个全面的类型系统。我的目标是确保所有引用的使用都绝对安全，并由编译器自动执行检查。但我无法抗拒引入空引用的诱惑，仅仅因为它实现起来太容易了。这导致了无数的错误、漏洞和系统崩溃，在过去的四十年里可能造成了数十亿美元的损失和损害。*

既然 C#允许它们存在，让我们研究一下如何以函数式的方式处理它们。

### 引入 Option 类型

许多函数式语言根本不允许空值。例如，阅读以下内容（[`https://wiki.haskell.org/Introduction`](https://wiki.haskell.org/Introduction)）：

> *大多数函数式语言，尤其是 Haskell，都是强类型的，在编译时消除了大量容易犯的错误。特别是，强类型意味着没有核心转储！根本不可能将整数视为指针，或者跟随空指针。*

那么替代方案是什么？嗯，函数式编程喜欢使用一种不同的类型，称为`Option`。你可以将其视为一个可能包含值也可能不包含值（即容器为空）的容器。和往常一样，开发者可能会使用不同的名称来称呼它，而不是`Option`类型。例如，JavaScript 和 Haskell 开发者使用名称`Maybe`而不是`Option`。在接下来的讨论中，我将坚持使用`Option`或`optional`这个名称。

无论你使用什么名称，关系都不大，因为其思想很简单：除了使用可选对象的代码段之外，你在任何地方都禁止出现空值的可能性。这迫使你去思考那些可能返回`null`的代码部分。*这可能需要你改变编码习惯或转变思维方式来接受这个想法。关键要点是，通过使用可选对象，你可以确保不会忘记特定代码段中的空值。*现在的问题是，如何创建一个可选对象？总的来说，你有两种选择。

*   你可以创建自己的可选对象。

*   你可以使用外部库来获取该类型。

由于我已经使用`language-ext`来获取`Either`类型，我将使用同一个库来获取`Option`类型。显然，你也可以选择不同的库。

#### 工作原理是什么？

由于我们使用了 `LanguageExt` 命名空间，让我们查阅文档来了解可选类型（[`https://github.com/louthy/language-ext#optional-and-alternative-value-monads`](https://github.com/louthy/language-ext%2523optional-and-alternative-value-monads)）。

> *Option<T>* *的工作方式与* *Nullable<T>* *非常相似，区别在于它适用于所有类型，而不仅仅是值类型。它是一个* *struct* *，因此不能为* *null*。可以通过调用 *Some(value)*（表示“我有值”的肯定响应）或 *None*（相当于返回 *null*）来创建实例。

此链接介绍了以下类型：

*   `Option<A>`：不能与 `null` 值一起使用。

*   `OptionAsync<A>`：不能与 `null` 值一起使用，所有值的实现都是异步的。

*   `OptionUnsafe<T>`：可以与 `null` 值一起使用。

注意

对于本章的讨论，理解 `Option<A>` 类型就足够了。

如果你理解如何使用 `Either` 类型，那么理解 `Option` 类型就很容易。例如，你已经见过以下代码，其中你将 `Either` 与 `Right` 和 `Left` 进行匹配：

```
static void Test2(Either val)
{
val.Match
(
Right: x => WriteLine($"正确值: {x}"),
Left: x => WriteLine($"错误值: '{x}'")
);
}
```

对于 `Option` 类型，其可能性是 `Some` 和 `None`。`Some` 状态表示存在有效值，而 `None` 表示相反的情况（相当于返回 `null`）。为了说明这一点，这里有一个使用 `Option<int>` 类型的示例函数：

```
static void Test(Option val)
{
val.Match
(
Some: x => WriteLine($"接收到: {x}"),
None: () => WriteLine($"未接收到任何值。")
);
}
```

如果你研究这段代码，你会发现 `Option<T>` 是一个包含许多属性和有用方法的 `struct`。现在让我们看一些示例。这些示例将让你了解如何在应用程序中创建和使用 `Option` 类型。在测试这些示例之前，请不要忘记在你的 `.cs` 文件顶部添加以下代码行：

```
using LanguageExt;
using static System.Console;
```

**示例 1：**

以下代码创建了三个不同的可选对象，并且 `Test3` 函数消费了它们。（我之前用函数 `Test1` 和 `Test2` 解释了 `Either` 类型的示例。因此，为了演示 `Option` 类型的示例，我从函数名 `Test3` 开始。）为了增加一些灵活性，我在这里将 `Test3` 函数设为泛型。

```
Option seven = Option.Some(7);
Option hello = Option.Some("读者你好！");
Option empty = Option.None;
Test3(seven);
Test3(hello);
Test3(empty);
static void Test3(Option val)
{
val.Match
(
Some: x => WriteLine($"接收到: {x}"),
None: () => WriteLine($"未接收到任何值。")
);
}
```

如果你运行这个程序，它将打印以下输出：

```
接收到: 7
接收到: 读者你好！
未接收到任何值。
```

**示例 2：**

你也可以使用类型推断。例如，通过使用 `var` 关键字，你可以告诉编译器确定变量的类型。这就是为什么你可以将上一个示例中的以下代码行：

```
Option seven = Option.Some(7);
Option hello = Option.Some("读者你好！");
Option empty = Option.None;
```

替换为以下代码行，以看到相同的输出：

```
var seven = Option.Some(7);
var hello = Option.Some("读者你好！");
var empty = Option.None;
```

**示例 3：**

你可以进一步简化代码。例如，你可以将以下代码行：

```
Option seven = Option.Some(7);
Option hello = Option.Some("读者你好！");
```

替换为以下代码行，以看到相同的输出：

```
Option seven = 7;
Option hello = "读者你好！";
```

**示例 4：**

给定以下函数：

```
static Option Test4()
{
int random = new Random().Next(2);
return random > 0 ? random : Option.None;
}
```

你可以编写如下代码：

```
Test4().Match
(
Some: x => WriteLine($"接收到一个正数: {x}"),
None: () => WriteLine($"未接收到任何值。")
);
```

以下是一些示例输出：

```
接收到一个正数: 1
```

你可以看到生成的随机数 1（它是一个 `int`）被隐式转换为 `Option<int>`。类似地，当随机数为 0 时，此函数返回 `Option<int>.None`。换句话说，在这种情况下，函数隐式转换为 `int` 类型的 `None`。在这种情况下，你将看到以下输出：

```
未接收到任何值。
```

### 注意要点

需要注意的是，`language-ext` 也允许其他语法。例如，你可以编写以下代码（它遵循“流畅”语法）：

```csharp
// 流畅语法
Test4()
.Some(x => WriteLine($"接收到正数: {x}"))
.None(() => WriteLine($"未接收到任何值。"));
```

请记住，我们的主要目标是理解 `Option` 类型的用法。你必须遵循对你来说更方便的语法。你可以在 [`https://github.com/louthy/language-ext#option`](https://github.com/louthy/language-ext%2523option) 了解匹配 `Option` 类型所支持的格式。

### 示例 5

给定函数：

```csharp
static Option Test5(string? input)
{
return input is not null? input: null;
}
```

以下代码：

```csharp
Test5(null)
.Some(x => WriteLine($"接收到: {x}"))
.None(() => WriteLine($"得到了一个 null 值。"));
```

将打印：

`得到了一个 null 值。`

但是，如果你将返回类型从 `Option<string>` 更改为 `OptionUnsafe<string>`，它将打印以下内容：

```
接收到:
```

为什么？根据文档，`OptionUnsafe<T>` 可以与 null 值一起使用，但 `LanguageExt` 命名空间中的 `Option<T>` 则不能。

### 示例 6

如果你研究 `LanguageExt` 中的 `Option<A>`，你会发现 `Option<A>` 有一个名为 `Case` 的属性。让我们在以下代码段中使用它：

```csharp
Option six = 6;
WriteLine(six.Case);
```

这段代码将打印 6。

**作者注** `Either` 类型有一个类似的属性。在函数式编程中，我鼓励你遵循前面示例中展示的模式，而不是使用这个属性。

## 问答环节

### 8.4 `Option` 类型与 `Either` 类型有何不同？

使用 `Either` 类型时，你可以返回两种类型中的任意一种。例如，`Either<Exception, int>` 表示你可以返回 `Exception` 类型或 `int` 类型。由于 `Exception` 类有许多子类，使用此类型，我也可以返回 `FormatException` 和 `DivideByZeroException`。类似地，如果你使用 `Either<string, int>` 类型，你可以传递一条错误消息（`string` 类型）或一个 `int`。

另一方面，当你准备好处理某种特定错误（例如所需/期望的数据缺失）时，你会使用 `Option` 类型。开发者通常将这些错误视为真正的缺陷，而非领域错误。例如，你可以在数据库中搜索一名员工，但数据库中可能没有该员工。因此，如果你使用 `Option` 类型，你不仅指明了这种异常情况（当所需数据缺失时），还定义了一种特殊行为。

如果你考虑一些需要额外信息的典型情况，它们之间的区别会更加明显。例如，假设一些学生参加了一场竞争性考试。你明白并非所有学生都能通过这场考试。因此，在成绩板上，如果不仅仅是标记及格/不及格，而是包含他们的分数和分数线等详细信息，学生就能更清晰地了解自己的表现。我想我不需要告诉你，在这个例子中，`Either` 是比 `Option` 更好的选择。

### 8.5 `Option<T>` 与 `Nullable<T>` 有何不同？

在 [`https://github.com/louthy/language-ext#optional-and-alternative-value-monads`](https://github.com/louthy/language-ext%2523optional-and-alternative-value-monads) 的文档中，强调了以下几点：

*   `Option<T>` 的工作方式与 `Nullable<T>` 类似，不同之处在于它适用于所有类型，而不仅仅是值类型。

*   使用 `Option<T>`，你可以显式处理两种场景：数据存在或数据缺失。这使你的代码坚如磐石。

*   你明确告知他人某个方法可能不返回值。这种显式声明使代码易于理解。

尽管如此，你可能会说微软（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1?view=net-7.0`](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1%253Fview%253Dnet-7.0)）明确声明：

> *`Nullable<T>` 结构仅支持将值类型用作可为 null 的类型，因为引用类型在设计上就是可为 null 的。*

如果是这样，那么让我告诉你，`Option<T>` 有许多便捷方法。这使你的编程生活变得轻松。如果你愿意，你可以编写自己的便捷方法，这些方法可以建立在 `Nullable` 类型之上，但如前所述，使用一个知名的内置库会使你的代码更可靠，并能让你的编程体验更愉快。

## 偏函数与 Option

维基百科（[`https://en.wikipedia.org/wiki/Partial_function`](https://en.wikipedia.org/wiki/Partial_function)）指出：

> *在数学中，从集合 X 到集合 Y 的偏函数 f 是从 X 的子集 S（可能包含整个 X 本身）到 Y 的函数。子集 S，即作为函数看待的 f 的定义域，被称为 f 的定义域或自然定义域。如果 S 等于 X，即 f 定义在 X 的每个元素上，那么 f 被称为全函数。*

简单来说，对于全函数，映射针对定义域中的每个元素都有定义。因此，遵循函数的经典定义，你可以说*全函数*就是一个函数。由于映射针对每个元素都有定义，给定输入，输出计算的过程是清晰的。这就是为什么使用全函数很容易。

相反，对于偏函数，映射仅针对部分元素有定义，而非定义域中的每个元素。遵循函数的经典定义，你可以说，从本质上讲，*偏函数*甚至不是一个函数。因此，使用偏函数可能不那么直接。但在计算机科学中，很多地方我们将偏函数称为简单函数。在许多情况下，你也需要处理偏函数。

为了说明这一点，考虑你接受用户输入（`string`）并尝试将其转换为 `int` 的情况。假设有人编写了以下函数来完成此任务：

```csharp
public int ParseInput(string input)
{
// 一些代码
}
```

我不需要告诉你，无效的用户输入无法映射到有效的 `int`；因此，在这个例子中，`ParseInt` 是一个偏函数。这里你映射了 `string -> int`，但从这个方法表示中，不清楚如何处理无效输入。你可能会说，对于无效输入，你将返回某个预定义（或默认）值。是的，该策略可行，但请注意，如果你将返回类型 `int` 改为 `Option<int>`，你的代码会变得更清晰、更明确。事实上，当你映射 `string -> Option<int>` 时，`ParseInt` 就变成了一个全函数。因此，当你需要处理这样的偏函数时，你可以考虑使用 `Option<T>` 重构代码。

**注意要点**

微软（[`https://learn.microsoft.com/en-us/dotnet/standard/linq/refactor-pure-functions`](https://learn.microsoft.com/en-us/dotnet/standard/linq/refactor-pure-functions)）指出，在 C# 中，函数被称为*方法*。在本书中，我交替使用了*方法*和*函数*。尽管如此，我认为在某些领域，我们需要特别注意术语。例如，在本章中，你看到了关于`偏函数`的讨论。在 C# 中，你会看到`分部方法`的存在。分部方法允许你在文件的一个部分定义方法签名，在另一个部分实现它。如果有兴趣，你可以在 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-method`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-method) 了解更多关于它们的信息。最后，在第 5 章中，你看到了一个`部分应用`（Q5.3）的例子。因此，你不应混淆这些术语。

## 问答环节

**8.6 你能总结一下使用 `Option` 类型的主要好处吗？**

通过使用 `Option<T>` 类型，你可以警告他人数据可能缺失，并显式处理该场景。这使你的代码更清晰、更可靠。忽略此约定可能会导致编译时错误，但用编译时错误的可能性来换取运行时错误（例如 `NullReferenceException` 或 `KeyNotFoundException`（当你使用 `Dictionary` 类时））是更划算的交易。

此外，当你处理偏函数时，使用 `Option<T>` 类型可以使你的代码更清晰。

## 练习

**E8.1** 你能预测以下程序的输出吗？

```csharp
using LanguageExt;
using static System.Console;
int input = 250;
GetResult(input).Match(
Left: e => WriteLine($"{e.Message}"),
Right: WriteLine
);
input = 7250;
GetResult(input).Match(
Left: e => WriteLine($"{e.Message}"),
Right: WriteLine
);
static Either GetResult(int a)
{
return a > 5000
? new Exception("请输入一个小于 5000 的数字。")
: $"您输入了 {a}。";
}
```

**E8.2** 你能预测以下程序的输出吗？如果将以下程序中的 `temp` 变量设置为 **25.5** 或 **0**，程序的输出会是什么？

```csharp
using LanguageExt;
using static System.Console;
double temp = 250.52;
MakeDouble(temp)
.Bind(IncrementByFive)
.Match
(
Right: x => WriteLine($"转换后的值为 {x}"),
Left: e => WriteLine($"错误: {e.Message}")
);
static Either MakeDouble(double input)
{
return input  IncrementByFive(double input)
{
return input >= 500
? new Exception($"数字 {input} 应小于 500")
: input + 5;
}
```

**E8.3** 你能预测以下程序的输出吗？

```csharp
using LanguageExt;
using static System.Console;
Welcome("Kate").Match(
Some: WriteLine,
None: () => WriteLine($"您好，访客！您是谁？")
);
Welcome(null).Match(
Some: WriteLine,
None: () => WriteLine($"您好，访客！您是谁？")
);
static Option Welcome(string? input)
{
return input == null
? Option.None
: $"你好，{input}！你最近好吗？";
}
```

**E8.4** 演示 2 展示了如何使用 `Either` 类型。你能编写一个使用 `Option` 类型的等效程序吗？

**E8.5** 编写一个程序，用户需要通过控制台窗口提供一个非负整数。假设该程序可能以下列方式之一失败：

1.  用户提供的字符串无法转换为 `int`。

2.  用户提供了一个负整数。

因此我编写了以下函数：

```csharp
/// 
/// 解析用户输入
/// 
public static Either ParseInput(string input)
{
bool flag = int.TryParse(input, out int initialNumber);
return !flag
? new FormatException("无效输入：请输入一个整数。")
: initialNumber;
}
/// 
/// 检查整数是否为正数
/// 
public static Either CheckNonNegativity (int input)
{
return input < 0
? new Exception("无效输入：请输入一个非负整数。")
: input;
}
```

你能编写一个程序，将这些异常情况串联起来，并显示有效输入吗？

## 本章小结

本章首先快速回顾了面向对象风格中的异常处理。然后描述了一些基于函数式编程的替代方法来处理异常情况或错误条件。在函数式编程中，你可以用不同的方式处理错误。本章讨论了如何使用语言扩展库中提供的两种不同类型，即 `Either` 和 `Option`。简而言之，它回答了以下问题：

*   如何处理单个异常？

*   如何处理多个异常？

*   如何以不同方式串联异常？

*   与空值相关，你可能会面临哪些挑战？

*   如何处理数据缺失（或 `null`）？

## 练习答案

以下是本章练习的答案。

### E8.1

该程序产生以下输出：

```
您输入了 250。
请输入一个小于 5000 的数字。
```

**作者注：** `Right: x => WriteLine(x)` 和 `Right: WriteLine` 这两行是等价的。

### E8.2

该程序产生以下输出：

```
错误: 数字 501.04 应小于 500
```

[提示：`250.52*2= 501.04`]

如果 `temp=25.5`，你将看到以下输出：

```
转换后的值为 56
```

如果 `temp=0`，你将看到以下输出：

```
错误: 数字 0 不是正数。
```

### E8.3

该程序产生以下输出：

```
你好，Kate！你最近好吗？
您好，访客！您是谁？
```

### E8.4

以下是一个示例程序：

```csharp
using LanguageExt;
using static System.Console;
int dividend = new Random().Next(10, 12);
int divisor = new Random().Next(3);
WriteLine($"被除数: {dividend}, 除数: {divisor}");
var value4 =
GetQuotient(dividend, divisor)
.Match
(
Some: x => WriteLine($"{dividend}/{divisor}= {x}"),
None: () => WriteLine("错误：除数变为零。")
);
static Option GetQuotient(int a, int b)
{
return b != 0
? a / b
: Option.None;
}
```

#### 输出

以下是一些示例输出（除数不为 0）：

```
被除数: 11, 除数: 2
11/2= 5
```

以下是更多输出（除数为 0）：

```
被除数: 11, 除数: 0
错误：除数变为零。
```

### E8.5

## 代码示例

```csharp
using LanguageExt;
using static System.Console;
using static Calculator;
using static IO;
var input = GetUserInput();
Validate(input);
static class Calculator
{
/// 
/// 解析用户输入
/// 
public static Either ParseInput(string input)
{
bool flag = int.TryParse(input, out int number);
return !flag
? new FormatException("无效输入：请输入一个整数。")
: number;
}
/// 
/// 检查整数是否为正数
/// 
public static Either CheckNonNegativity(int input)
{
return input  WriteLine($"太好了。输入了一个有效数字：{x}"),
Left: (e) => WriteLine($"错误: {e.Message}")
);
}
}
```

## 输出示例

以下是一些示例输出。

`情况 1：` `ParseInput` `函数失败。`

```
请输入一个非负整数：
hi
错误: 无效输入：请输入一个整数。
```

`情况 2：` `CheckNonNegativity` `函数失败。`

```
请输入一个非负整数：

错误: 无效输入：请输入一个非负整数。
```

`情况 3：`控制流通过正常路径。

```
请输入一个非负整数：

太好了。输入了一个有效数字：37
```