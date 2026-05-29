# 8. 处理异常

当你为应用程序编写代码时，你期望它能按计划执行，但你经常会遇到突如其来的意外。这些意外可能是由一些粗心的错误引起的。例如，你实现了错误的逻辑，或者忽略了程序代码路径中的一些漏洞。然而，许多故障是程序员无法控制的。开发人员将这些不期望的情况称为*异常*。在编写应用程序时，处理这些异常至关重要。本章重点介绍异常处理，并涵盖以下主题：

-   异常及其在 C# 编程中的使用

-   `try`、`catch` 和 `finally` 块的使用

-   程序中多个 `catch` 块的使用

-   通用 `catch` 块的使用

-   抛出和重新抛出异常

-   异常过滤器的使用

-   自定义异常类及其用法

现在让我们回顾并测试你对这些主题的理解。

## 理论概念

**本节包含关于 C# 编程中异常处理机制的理论问题与答案。**

### 基本概念

**8.T1 在 C# 中，什么是异常？**

**答案：**

异常是 C# 内置的错误处理机制。它帮助你处理程序运行时出现的任何意外或异常情况。简单来说，你可以将异常视为一个中断程序正常执行流程的事件。

当异常情况发生时，会创建一个异常对象，并将其抛出到创建该异常的方法中。该方法可能会处理异常，也可能不会。如果它无法处理该异常，就会将责任传递给另一个方法。（类似于我们的日常生活，当情况超出我们的控制时，我们会向他人寻求建议。）如果没有方法负责处理某个特定异常，就会出现一个错误对话框（表示未处理的异常），并且程序的执行会停止。

**8.T2 为什么异常处理很重要？**

**答案：**

当你编写程序时，可以将可能出现的错误大致分为以下几类：

- 编译时错误

- 运行时错误

编译时错误相对容易修复，因为你更早地知道它们（即在编译时）。这些错误主要可能由语法错误或输入错误引起。编译器可以很容易地指出它们，以便你立即采取纠正措施。

相反，运行时错误很危险，因为你只有在程序执行时才会遇到它们。由于程序早已编译完成，你期望它能成功运行，但问题可能由于一些典型情况而出现，例如你试图将一个数除以 0、打开一个文件、使用错误的密码连接到数据库，或者逻辑实现不正确。因此，这类错误很难修复，且代价高昂。C# 的异常处理机制之所以重要，是因为它帮助你提前处理这些典型的运行时错误。

**8.T3 C# 异常处理机制中的常用关键字有哪些？它们是如何使用的？**

**答案：**

你可以使用以下关键字来处理 C# 异常：`try`、`catch`、`throw` 和 `finally`。此外，从 C# 6.0 开始，你可以在 `catch` 语句中使用上下文关键字 `when` 来筛选异常。这里我总结一下它们的用法：

- 你可以使用 `try-catch` 块来保护代码免受异常影响。可能抛出异常的代码放在 `try` 块内，而异常情况则在 `catch` 块内处理。

- `finally` 块中的代码必须执行。通常，此块放在 `try` 块或 `try-catch` 块之后。

- 当 `try` 块内引发异常时，控制权会跳转到相应的 `catch` 或 `finally` 块。`try` 块的其余部分将不会执行。

- 你可以将多个 `catch` 块与一个 `try` 块关联。在这种情况下，你必须按照从最具体到最不具体的类型顺序放置它们。

为了说明上一点，我向你展示一个使用三个 `catch` 块的示例代码片段。这些块用于处理不同类型的异常。在这里你会注意到以下几点：

- `catch(ArithmeticException ex)` 块放在 `catch(DivideByZeroException ex){...}` 之后。

- 此外，`catch(Exception ex){...}` 放在所有其他 `catch` 块之后。

- `DivideByZeroException` 类继承自 `ArithmeticException` 类，后者继承自 `SystemException` 类，而 `SystemException` 类又继承自 `Exception` 类。

现在，请阅读以下代码片段来检验你的理解：

```
Console.WriteLine("***使用多个 catch 块的案例研究。***");
try
{
    // 一些代码
}
catch (DivideByZeroException ex)
{
    // 一些代码
}
catch (ArithmeticException ex)
{
    // 一些代码
}
catch (Exception ex)
{
    // 一些代码
}
finally
{
    // 一些代码
}
```

此外，任何人都可以使用 `throw` 关键字引发异常。这里有一些示例代码供你参考：

```
try
{
    // 之前的代码
    throw new IndexOutOfRangeException("索引超出范围。");
}
// 剩余代码被跳过
```

最后，如前所述，你可以使用异常筛选器，当满足特定条件时捕获异常。本章中的 8.P10 为你展示了一个完整的示例。现在，让我挑选一个特定的代码片段来演示这一点：

```
catch (Exception ex) when (ex.Message.Contains("Timeout"))
{
    Console.WriteLine($"捕获到: " + ex.Message);
}
```

**作者注：** 所有 C# 异常都是运行时异常。因此，不存在编译时检查异常的概念。这就是为什么 C# 中没有 `throws` 关键字，而 Java 中有。

**8.T4 C# 中所有异常的基类是什么？**

**答案：**

`System.Exception` 是 C# 中所有异常的基类。

**8.T5 为什么在异常处理中分析堆栈跟踪很重要？**

**答案：**

在许多情况下，当你调用一个方法时，该方法可能会调用另一个方法，而后者可能引发异常。在这种情况下，CLR 会寻找一个能够处理该异常的 `catch` 块，并执行它找到的第一个这样的 `catch` 块。因此，分析异常的堆栈跟踪对于理解问题的真正原因很重要，在这种情况下，你通常会使用 `System.Exception` 的 `StackTrace` 属性。

**8.T6 `finally` 块是如何使用的？**

**答案：**

`finally` 块将始终执行。无论是否抛出异常，它都会执行。这些块通常用于编写清理代码，例如关闭文件或释放资源。`finally` 块可以在以下任何一种情况下执行：

- 在 `try` 块结束后

- 在 `catch` 块结束后

- 在控制权离开 `try` 块后（由于典型原因，例如该块中有 `return` 语句或引发了异常）

少数情况仍然可能破坏 `finally` 块的目的，例如程序遇到无限循环，或者你编写了类似以下的糟糕代码段：

```
// 之前的代码被跳过
finally
{
    Console.WriteLine("你不能跳过我！");
    //return; // 这将引发错误 CS0157
    throw new Exception("finally 中的异常");
    // 不可达代码
    Console.WriteLine("finally 块结束。");
}
```

**8.T7 你能说出 C# 中一些内置的异常类吗？**

**答案：**

有很多这样的异常。在本章中，我在许多地方使用了基类 `System.Exception`。此外，我在本章中还使用了以下异常：

```
System.DivideByZeroException
System.FormatException
System.ArithmeticException
```

此外，你可能会发现以下异常被广泛使用：

```
System.InvalidCastException
System.NullReferenceException
System.OutOfMemoryException
System.IndexOutOfRangeException
System.NotImplementedException
```

**8.T8 我知道我可以使用异常处理机制来抑制错误。另外，如果我遇到一个异常，我可以重新抛出一个不同的异常。这样对吗？**

**答案：**

是的，但绝不推荐这样做。然而，当你学习创建自定义异常时，你可以将原始异常与自定义异常消息结合起来，然后重新抛出它，以提高可读性。

### 异常筛选器

**8.T9 为什么要使用异常筛选器？**

**答案：**

异常类型可能不够精细。例如，考虑遇到 `WebException` 的情况。你明白这个错误可能由多种原因引起，比如协议错误、超时错误或其他错误。基于这些可能的原因，你可以采取不同的操作来处理情况。异常筛选器在这种情况下就能派上用场。例如，在此场景中，你可以引入带有不同筛选器的多个 `catch` 块，以提供最佳操作，如下所示：

```
try
{
//  可能引发 WebException 的代码
}
catch (WebException ex) when (ex.Status ==
WebExceptionStatus.Timeout)
{
// 一些代码
}
catch (WebException ex) when (ex.Status ==
WebExceptionStatus.ProtocolError)
{
// 一些代码
}
// 其余代码已省略
```

**作者注：** 在 8.P10 中，你可以看到一个使用异常筛选器概念的完整演示。

### 自定义异常

**8.T10 编写一个程序来创建自定义异常并展示其用法。**

**答案：**

以下程序演示了自定义异常的用法。在我展示完整示例之前，我想请你注意微软的以下指南（参考 [`https://docs.microsoft.com/en-us/dotnet/standard/exceptions/how-to-create-user-defined-exceptions`](https://docs.microsoft.com/en-us/dotnet/standard/exceptions/how-to-create-user-defined-exceptions)）：

-   你可以通过从 `Exception` 类派生来创建自定义异常类。

-   当我们创建自定义异常时，类名应以单词 `Exception` 结尾。

-   提供三个重载版本的构造函数（如下面的示例所述）。

在此上下文中还有一个额外的指南（参见 [`https://docs.microsoft.com/en-us/dotnet/api/system.applicationexception?redirectedfrom=MSDN&view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.applicationexception%253Fredirectedfrom%253DMSDN%2526view%253Dnet-6.0)）：

> *“你应该从 `Exception` 类派生自定义异常，而不是从 `ApplicationException` 类派生。你不应在代码中抛出 `ApplicationException` 异常，也不应捕获 `ApplicationException` 异常，除非你打算重新抛出原始异常。”*

让我们回到示例。在这个程序中，我假设如果除数等于 1 或更小，我们将抛出一个异常。以下是完整的程序，其中 `SmallDivisorException` 是一个自定义异常类，它有三个常见的构造函数：

```
Console.WriteLine("***自定义异常示例***");
int a = 10, b = 2, result;
try
{
b--;
if (b == 1)
{
throw new SmallDivisorException($”除数变为 {b}”);
// throw new SmallDivisorException();
}
result = a / b;
}
catch (SmallDivisorException ex)
{
Console.WriteLine($”捕获到自定义异常: {ex.Message}”);
}
finally
{
Console.WriteLine(“\n 谢谢！”);
}
class SmallDivisorException : Exception
{
public SmallDivisorException() {}
public SmallDivisorException(string msg) : base(msg) { }
public SmallDivisorException(string msg, Exception inner)
: base(msg, inner)
{ }
}
```

**输出：**

当你编译并运行此程序时，你将看到以下输出：

```
***自定义异常示例***
捕获到自定义异常: 除数变为 1
谢谢！
```

**解释：**

你可以看到我使用了构造函数的第二个重载版本。如果你想使用默认构造函数（之前被注释掉了），则会显示不同的消息（我已用粗体显示）：

```
***自定义异常示例***
捕获到自定义异常: 引发了类型为 'SmallDivisorException' 的异常。
谢谢！
```

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 基础

**8.P1 预测以下代码段的输出：**

```
Console.WriteLine("***异常处理案例研究。***");
int a = 10, b = 0;
try
{
int c = a / b;
Console.WriteLine($"a=10,b=0。所以，a/b 是 :{c}");
}
catch (Exception ex)
{
Console.WriteLine($"遇到: {ex.Message}");
}
finally
{
Console.WriteLine("在 finally 块内部：你不能跳过
我！");
}
```

**答案：**

你将得到以下输出：

```
***异常处理案例研究。***
遇到: 尝试除以零。
在 finally 块内部：你不能跳过我！
```

**解释：**

你可以从该程序中验证以下几点：

-   当 `try` 块内部引发异常时，控制权会跳转到相应的 `catch` 块。`try` 块的其余部分不会执行。

-   即使我们遇到异常，`finally` 块中的代码也始终会执行。

### 使用多个 Catch 块

**8.P2** 当用户提供以下输入时，预测下列代码段的输出：

- `234`

- `23.456`

- `9876543219`

- `abc`

```
Console.WriteLine("***Case study with multiple catch blocks.***");
try
{
Console.WriteLine("Enter an integer:");
string input = Console.ReadLine();
int number = Convert.ToInt32(input);
Console.WriteLine($"You have entered the number:
{number}");
}
catch (FormatException ex)
{
Console.WriteLine("You need to enter an integer.");
Console.WriteLine($"The exception detail:
{ex.StackTrace}");
}
catch (OverflowException ex)
{
Console.WriteLine(" You need to provide smaller number.");
Console.WriteLine($"The exception detail:
{ex.StackTrace}");
}
catch (Exception ex)
{
Console.WriteLine($"Encountered an unknown error.");
Console.WriteLine($"The exception detail:
{ex.StackTrace}");
}
finally
{
Console.WriteLine("Thank you for testing this scenario.");
}
```

**答案：**

以下是针对不同用户输入的输出结果。我已将某些行加粗，以突出输出消息中的差异。

**案例研究 1：用户输入 234**

```
***Case study with multiple catch blocks.***
Enter an integer:

You have entered the number: 234
Thank you for testing this scenario.
```

**案例研究 2：用户输入 23.456**

```
***Case study with multiple catch blocks.***
Enter an integer:
23.456
You need to enter an integer.
The exception detail:    at System.Number.ThrowOverflowOrFormatException(ParsingStatus status, TypeCode type)
at System.Convert.ToInt32(String value)
at Program.$(String[] args) in E:\MyPrograms\TestC#Skills\Exceptions\Program2\Program.cs:line 6
Thank you for testing this scenario.
```

**案例研究 3：用户输入 9876543219**

```
***Case study with multiple catch blocks.***
Enter an integer:

You need to provide smaller number.
The exception detail:    at System.Number.ThrowOverflowOrFormatException(ParsingStatus status, TypeCode type)
at System.Convert.ToInt32(String value)
at Program.$(String[] args) in E:\MyPrograms\TestC#Skills\Exceptions\Program2\Program.cs:line 6
Thank you for testing this scenario.
```

**案例研究 4：用户输入 abc**

```
***Case study with multiple catch blocks.***
Enter an integer:
abc
You need to enter an integer.
The exception detail:    at System.Number.ThrowOverflowOrFormatException(ParsingStatus status, TypeCode type)
at System.Convert.ToInt32(String value)
at Program.$(String[] args) in E:\MyPrograms\TestC#Skills\Exceptions\Program2\Program.cs:line 6
Thank you for testing this scenario.
```

**解释：**

输出消息不言自明。通过此输出，你再次验证了本程序的以下几点：

- 当 `try` 块内引发异常时，控制权会跳转到相应的 `catch` 块。`try` 块的剩余部分不会执行。

- 仅使用一个 `catch` 块来处理异常。

- `finally` 块中的代码在任何情况下都会执行。

**8.P3** 预测以下代码段的输出：

```
Console.WriteLine("***Case study with multiple catch blocks.***");
int a = 100, b = 0;
try
{
Console.WriteLine($"The result of a/b is :{a/b}");
}
catch (ArithmeticException ex)
{
Console.WriteLine("Encountered the ArithmeticException");
}
catch (DivideByZeroException ex)
{
Console.WriteLine("Encountered the DivideByZeoException");
}
```

**答案：**

你将收到以下编译时错误：

```
CS0160   A previous catch clause already catches all exceptions of this or of a super type ('ArithmeticException')
```

**解释：**

异常遵循继承层次结构，你需要相应地放置 `catch` 块。让我们查阅微软文档 [`https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-6.0#TryCatch`](https://docs.microsoft.com/en-us/dotnet/api/system.exception%253Fview%253Dnet-6.0%2523TryCatch)。你会在其中找到以下内容：

> *一个* *catch* *块处理类型为* *T* *的异常，如果该 catch 块的类型筛选器指定了* *T* *或* *T* *派生的任何类型。系统在找到第一个处理该异常的* *catch* *块后停止搜索。因此，在应用程序代码中，处理某个类型的 catch 块必须在其基类型的 catch 块之前指定……*

它继续说道：

> *处理* ***System.Exception*** *的 catch 块应放在最后。*

现在检查程序。请注意，`DivideByZeroException` 是 `ArithmeticException` 的子类。因此，你需要将 `catch (DivideByZeroException ex){}` 放在 `catch (ArithmeticException ex){}` 之前。如有疑问，你可以从 Visual Studio 中检查继承层次结构。图 8-1、图 8-2 和图 8-3 展示了三个供你参考的截图：

![](img/527480_1_En_8_Fig3_HTML.jpg)

一个 10 行代码说明系统异常类是公共类 Exception 的子类。

图 8-3

`SystemException` 类继承自 `Exception` 类。

![](img/527480_1_En_8_Fig2_HTML.jpg)

一个 10 行代码说明算术异常类是公共类 SystemException 的子类。

图 8-2

`ArithmeticException` 类继承自 `SystemException` 类。

![](img/527480_1_En_8_Fig1_HTML.jpg)

一个 10 行代码说明除零异常类是公共类 ArithmeticException 的子类。

图 8-1

`DivideByZeroException` 类继承自 `ArithmeticException` 类。

现在你明白了，要避免此编译时错误，你需要按如下方式放置这些 `catch` 块：

```
// 前面的代码已省略
try
{
Console.WriteLine($"The result of a/b is :{a/b}");
}
catch (DivideByZeroException ex)
{
Console.WriteLine("Encountered the DivideByZeoException");
}
catch (ArithmeticException ex)
{
Console.WriteLine("Encountered the ArithmeticException");
}
```

**附加说明：**

在此示例中，我没有使用在 `catch` 块内声明的变量 `ex`。因此，C# 编译器会向你显示两条警告消息（内容相同）。

```
CS0168   The variable 'ex' is declared but never used
```

通常，你会使用这些变量来获取一些有用的信息，例如打印异常消息或跟踪堆栈跟踪。当你不需要使用它们时，可以避免在 `catch` 块内声明它们。*但是，我不推荐*这种做法，因为异常消息或堆栈跟踪对于理解异常非常有用。但我展示此演示是为了提醒你，以下块（或类似的不提及异常变量的块）不会引发任何编译时错误：

```
// 同样可行
catch (DivideByZeroException)
{
// 一些代码
}
```

### 使用通用 Catch 块

**8.P4 你能编译以下代码吗？**

```csharp
int a = 100, b = 0;
try
{
Console.WriteLine($"The result of a/b is :{a / b}");
}
catch (Exception ex)
{
Console.WriteLine($"The exception caught: {ex.Message}");
}
catch
{
Console.WriteLine("Caught a non-CLS exceptions.");
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
The exception caught: Attempted to divide by zero.
```

**解释：**

上述程序的输出很直接。但我用这个例子来演示多种 `catch` 块。请注意最后的 `catch` 块。它通常被称为通用 `catch` 块。

为什么这很重要？根据语言规范，一个未指定异常类的 `catch` 子句可以处理任何异常。此外，有些异常并非派生自 `System.Exception`。这些被称为非 CLS 异常。一些 .NET 语言（包括 C++/CLI）支持这些异常。在 C# 中，你不能抛出非 CLS 异常，但可以通过以下方式捕获它们：

*   选项 1：使用 `catch` (`RuntimeWrappedException e`) 块。

*   选项 2：使用 `catch{}` 块，并将其放在所有其他 `catch` 块之后。

当你需要访问原始异常时，选项 1 很有用；而当你不需要访问异常详细信息时（例如，你只想记录详细信息而不关心其他任何事情），选项 2 则很有用。

默认情况下，Visual C# 程序集将非 CLS 异常作为包装异常捕获。你可以使用 `RuntimeWrappedException.WrappedException` 属性来处理该异常。这就是为什么即使此程序编译并执行，你也会看到以下警告消息：

```
CS1058   A previous catch clause already catches all exceptions. All non-exceptions thrown will be wrapped in a System.Runtime.CompilerServices.RuntimeWrappedException.
```

**作者注：** 有关此主题的更多信息，请参阅 [`https://docs.microsoft.com/en-us/dotnet/csharp/how-to/how-to-catch-a-non-cls-exception`](https://docs.microsoft.com/en-us/dotnet/csharp/how-to/how-to-catch-a-non-cls-exception)。

**8.P5 以下代码段能编译吗？**

```csharp
int a = 100, b = 0;
try
{
Console.WriteLine($"The result of a/b is :{a / b}");
}
catch
{
Console.WriteLine("Caught a non-CLS exceptions.");
}
catch (Exception ex)
{
Console.WriteLine($"The exception caught: {ex.Message}");
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS1017   Catch clauses cannot follow the general catch clause of a try statement.
```

**解释：**

在 8.P4 中，我提到了微软文档，其中指出你需要将通用 `catch` 块放在所有其他 `catch` 块之后。

### 抛出和重新抛出异常

**8.P6 预测以下代码段的输出：**

```csharp
Console.WriteLine("***The case study on the throw statement.***");
try
{
// Some code before
throw new IndexOutOfRangeException("Index is out of range.");
}
catch (Exception ex)
{
Console.WriteLine($"The exception caught: {ex.Message}");
}
```

**答案：**

你将得到以下输出：

```
***The case study on the throw statement.***
The exception caught: Index is out of range.
```

**解释：**

此程序表明，你可以使用 C# 的 `throw` 语句显式抛出异常。

**8.P7 预测以下代码段的输出：**

```csharp
Console.WriteLine("***The case study on the throw statement.***");
NumberMaker numberMaker = new();
try
{
Console.WriteLine($"numbers[0]={numberMaker.GetNumber(0)}");
Console.WriteLine($"numbers[3]={numberMaker.GetNumber(3)}");
}
catch (Exception ex)
{
Console.WriteLine($"\nThe Main() caught: {ex.Message}");
Console.WriteLine($"\tStacktrace:{ex.StackTrace}");
}
class NumberMaker
{
int[] _numbers = { 1, 2, 3 };
internal int GetNumber(int index)
{
try
{
if (index = _numbers.Length)
{
throw new IndexOutOfRangeException("Index is
out of range.");
}
}
catch (Exception ex)
{
Console.WriteLine($"\nThe GetNumber(...) caught:{ex.Message}");
Console.WriteLine($"\tStacktrace: {ex.StackTrace}");
throw;
// throw ex; // Not used in this program
}
return _numbers[index];
}
}
```

**答案：**

你将得到以下输出：

```
***The case study on the throw keyword.***
numbers[0]=1
The GetNumber(...) caught: Index is out of range.
Stacktrace:   at NumberMaker.GetNumber(Int32 index) in E:\MyPrograms\TestC#Skills\Exceptions\Program7\Program.cs:line 26
The Main() caught: Index is out of range.
Stacktrace:   at NumberMaker.GetNumber(Int32 index) in E:\MyPrograms\TestC#Skills\Exceptions\Program7\Program.cs:line 26
at Program.$(String[] args) in E:\MyPrograms\TestC#Skills\Exceptions\Program7\Program.cs:line 7
```

**解释：**

请注意 `GetNumber(…)` 方法内部的 `throw` 语句。此程序在 `catch` 块内使用此语句来重新抛出异常。你可以看到，在抛出异常之前，它没有使用任何异常变量（例如 `throw ex;`）。当一个方法将参数从调用者传递给某个“其他”方法，并且这个“其他”方法抛出了一个需要传递给调用者的异常时，这种方法最为有用。

请注意，在此程序中，我还从 `Main()` 调用了 `GetNumber(…)` 方法（由于我使用了顶级语句，你不会看到 `Main()` 方法）。

**8.P8 现在，在前面的程序中使用 `throw ex;` 代替 `throw`。我用粗体标出了更改，供你参考：**

```csharp
//The previous code skipped
catch (Exception ex)
{
Console.WriteLine($"\nThe GetNumber(...) caught: {ex.Message}");
Console.WriteLine($"\tStacktrace:{ex.StackTrace}");
// throw; // Not used in this program
throw ex;
}
//The remaining code skipped
```

**你能预测输出吗？**

**答案：**

这段代码可以成功编译并运行。但你会看到以下警告消息：

```
CA2200   Re-throwing caught exception changes stack information
```

感到困惑吗？让我们运行程序并查看输出。我已将重要的更改用粗体标出。

# The case study on the throw keyword.

```
numbers[0]=1
The GetNumber(...) caught: Index is out of range.
Stacktrace:   at NumberMaker.GetNumber(Int32 index) in E:\MyPrograms\TestC#Skills\Exceptions\Program7\Program.cs:line 26
The Main() caught: Index is out of range.
Stacktrace:   at NumberMaker.GetNumber(Int32 index) in E:\MyPrograms\TestC#Skills\Exceptions\Program7\Program.cs:line 33
at Program.$(String[] args) in E:\MyPrograms\TestC#Skills\Exceptions\Program7\Program.cs:line 7
```

请注意，当异常在 `GetNumber` 方法内部被捕获时，它指向第 26 行；而当异常在 `Main` 方法内部被捕获时，它指向了不同的行，具体来说是第 33 行。但在 8.P7 中，两行都指向了同一行：第 26 行。

为了更好地理解这个输出，图 8-4 展示了程序的快照，以便你看到调用堆栈指向的行号。

![](img/527480_1_En_8_Fig4_HTML.jpg)

一个包含 34 行代码的程序。箭头标记了第 7、26 和 33 行。第 7 行展示了在控制台上使用 `dot-write line` 方法以及在 `number maker` 上使用 `get number` 方法。第 26 行和第 33 行展示了 `throw` 关键字的使用。

**图 8-4** 8.P8 中程序的部分快照

**解释：**

微软文档（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/throw`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/throw)）确认了 `throw;` 和 `throw ex;` 这两个语句之间的区别。文档说明如下：

> *你可以在 catch 块中使用* *throw e* *语法来实例化一个新的异常，并将其传递给调用者。在这种情况下，原始异常的堆栈跟踪（可通过 StackTrace 属性获取）将不会被保留。*

## 8.P9 你能编译以下代码吗？

```
Console.WriteLine("***关于 throw 表达式的案例研究。***");
try
{
int a = 10;
// 返回一个介于 0（包含）和 2（不包含）之间的随机数
int b = new Random().Next(0, 2);
Console.WriteLine($"b={b}");
int c = b > 0 ? (a / b) :
throw new DivideByZeroException("b 变为 0");
Console.WriteLine("谢谢。");
}
catch (Exception ex)
{
Console.WriteLine($"捕获到: "+ex.Message);
}
```

**答案：**

可以。以下是当 `b` 为 0 时的一种可能输出：

```
***关于 throw 表达式的案例研究。***
b=0
捕获到: b 变为 0
```

以下是当 `b` 为 1 时的另一种可能输出：

```
***关于 throw 表达式的案例研究。***
b=1
谢谢。
```

**解释：**

微软文档指出，从 C# 7.0 开始，这段代码可以成功编译并运行。这就是为什么我可以使用以下语句而不会出现编译时错误：

```
int c = b > 0 ? (a / b) :
throw new DivideByZeroException("b 变为 0");
```

**作者注：** 你在 8.P9 中看到了 `throw` 表达式与条件运算符的使用。你也可以将其与其他 C# 构造一起使用，例如表达式主体方法或空合并运算符。

## 筛选异常

### 8.P10 以下代码段能编译吗？

```
using System.Net;
Console.WriteLine("***关于异常筛选器的案例研究。***");
try
{
int a = 10;
// 返回一个介于 0（包含）和 2（不包含）之间的随机数
int b = new Random().Next(0, 2);
Console.WriteLine($"b={b}");
int c = b > 0 ? throw new WebException("超时错误") :
throw new WebException("协议错误");
Console.WriteLine("谢谢。");
}
catch (Exception ex) when (ex.Message.Contains("超时"))
{
Console.WriteLine($"捕获到: " + ex.Message);
}
catch (Exception ex) when (ex.Message.Contains("协议"))
{
Console.WriteLine($"捕获到: " + ex.Message);
}
```

**答案：**

可以，这段代码可以成功编译并运行。以下是当 `b` 为 0 时的一种可能输出：

```
***关于异常筛选器的案例研究。***
b=0
捕获到: 协议错误
```

以下是当 `b` 为 1 时的另一种可能输出：

```
***关于异常筛选器的案例研究。***
b=1
捕获到: 超时错误
```

**解释：**

在这个场景中，`when` 子句充当筛选器：如果抛出了 `WebException` 并且布尔条件（跟在 `when` 后面）为真，那么只有相应的 `catch` 块会处理该异常。使用这种筛选器，我们可以捕获相同的异常，但在不同的 `catch` 块中处理它。

**作者注：** 当某个特定的异常对象可能指向多个错误时，你会想要使用这种技术。在实际应用程序中，每个错误都可以关联一个错误代码。按照这个演示，你可以使用这个错误代码在 `catch` 子句内部处理特定的错误。