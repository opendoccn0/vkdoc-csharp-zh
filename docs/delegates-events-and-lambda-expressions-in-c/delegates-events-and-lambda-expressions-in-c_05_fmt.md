# 1. 委托

理解委托将帮助你成为一名出色的 C# 开发者。本章旨在简化这一主题。

## 概念

委托帮助你像对待对象一样对待方法。让我们回顾一下类和对象的基础知识。要从 `Calculator` 类（注意 C 是大写）创建一个对象，比如 `calculator`，你可以编写如下代码：

```
Calculator calculator = new();
```

这里，对象引用 `calculator` 指向一个 `Calculator` 类型的对象。**类似地，委托是引用类型，但它们不是指向对象，而是指向方法。** 官方文档 [使用委托 - C# | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/delegates/using-delegates)^(⁶) 对委托的描述如下：

> *委托*是一种安全封装方法的类型，类似于 C 和 C++ 中的函数指针。与 C 函数指针不同，委托是面向对象的、类型安全的并且是安全的。

我假设你知道如何使用点 (.) 运算符执行方法。例如，当你使用 `Console.WriteLine` 这行代码时，你指示 `Console` 类型调用 `WriteLine` 方法。**委托提供了执行方法的另一种方式。**

注意要点

“delegate”的字典定义是“代表或代理人”。C# 编程中的委托也代表具有兼容签名的方法。

## 自定义委托

在 C# 编程中，你会看到自定义委托和内置委托。一旦你熟悉了内置委托，你会希望尽可能使用它们。然而，熟悉自定义委托将巩固你的理解。因此，让我们从自定义委托开始讨论。

### 定义委托

以下代码声明了一个名为 `ProcessNumbersDelegate` 的委托，它可以封装一个接受两个 `int` 参数并返回 `void` 的方法。

```
delegate void ProcessNumbersDelegate(int num1, int num2);
```

注意要点

声明委托的一般形式如下：

**<修饰符> delegate <返回类型> <委托名>(参数列表);**

你可以看到，这类似于定义一个没有方法体的方法。

创建委托相当于声明：“这种类型的委托可以定位/使用任何具有这些参数类型和此返回类型的方法。”

### 分配委托变量

为了说明，假设有一个名为 `Calculator` 的类。假设该类包含以下方法：

```
public void DisplaySum(int num1, int num2)
{
    Console.WriteLine($"The sum of {num1} and {num2} is {num1 + num2}");
}
```

由于 `DisplaySum` 方法的签名（返回类型和参数类型）与委托 `ProcessNumbersDelegate` 的签名匹配，你可以通过将方法分配给委托变量来创建委托实例，如下所示：

```
ProcessNumbersDelegate processNumbers = calculator.DisplaySum;
```

**作者注：** 在这行代码中，`calculator` 是一个 `Calculator` 对象。

请注意，我创建了一个委托类型（`ProcessNumbersDelegate`）的变量（`processNumbers`），并为其分配了一个值，该值正是与委托匹配的方法的名称。这种灵活性提供了有用的好处，例如在运行时更改方法调用，或将新代码插入到现有类中。

你可能还会注意到，在此代码段中，我将一个实例方法分配给了委托变量（`numberProcessorDelegate`）。但是，如果需要，你也可以分配一个静态方法（前提是该方法是可访问的）。

**作者注：**

以下几行是等效的：

```
ProcessNumbersDelegate processNumbers = calculator.DisplaySum;
ProcessNumbersDelegate processNumbers = new(calculator.DisplaySum);
ProcessNumbersDelegate processNumbers = newProcessNumbersDelegate(calculator.DisplaySum);
```

### 调用委托

你可以像调用方法一样调用委托实例。以下是一个示例：

```
processNumbers(12, 3);
```

执行此代码后，你将看到以下输出：

```
The sum of 12 and 3 is 15
```

让我们看一个完整的程序，它涵盖了到目前为止讨论的所有关键点。

#### 演示 1

以下程序向你展示了一个静态方法（`DisplayTwoTimesTotal`）和两个实例方法（`DisplaySum` 和 `DisplayDifference`）。让我们使用一个自定义委托类型（`ProcessNumbersDelegate`）实例来调用这些方法。

**注意要点**

本书大量使用了顶级语句。使用此语法，你可以将可执行代码放在文件顶部，即从第 1 行开始。因此，这些是“顶级”语句。因此，你可以通过移除 Main 方法及其关联的类来减少代码量。如果你对此不熟悉，我建议你通过以下在线链接了解更多信息：[顶级语句教程 - C# | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/tutorials/top-level-statements)^(⁷)。

```
using static System.Console;
int a = 12, b = 3;
Calculator calculator = new();
// 将委托变量分配给实例方法
ProcessNumbersDelegate processNumbers = calculator.DisplaySum;
processNumbers(a, b); // 调用委托
// 将委托变量分配给实例方法
processNumbers = calculator.DisplayDifference;
processNumbers(a, b); // 调用委托
// 将委托变量分配给静态方法
processNumbers= DisplayTwoTimesTotal;
processNumbers(a, b); // 调用委托
static void DisplayTwoTimesTotal(int num1, int num2)
{
    WriteLine($"The result of ({num1} + {num2}) * 2 is {(num1 + num2) * 2}");
}
delegate void ProcessNumbersDelegate(int num1, int num2);
class Calculator
{
    public void DisplaySum(int num1, int num2)
    {
        WriteLine($"The sum of {num1} and {num2} is {num1 + num2}");
    }
    public void DisplayDifference(int num1, int num2)
    {
        WriteLine($"The difference of {num1} and {num2} is {num1 - num2}");
    }
}
```

注意

顶级语句必须位于命名空间和类型声明之前。因此，你会看到委托声明和 `Calculator` 类位于此程序的底部。

#### 输出

执行此程序后，你将获得以下输出：

```
The sum of 12 and 3 is 15
The difference of 12 and 3 is 9
The result of (12 + 3) * 2 is 30
```

#### 分析

此程序演示了以下几点：

*   在程序运行时，我可以在三个不同的方法之间切换。有趣的是，其中两个是实例方法，一个是静态方法。你看到委托实例成功调用了这两种类型的方法。
*   尽管我每次都用相同的参数调用 `processNumbers`，但输出却不同。这是如何实现的？我动态地更改了目标方法。

#### 问答环节

**问题 1.1 在匹配委托和方法的签名时，是否需要考虑返回类型？**

是的。官方文档 [在 C# 中使用委托类型 - C# | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/delegates/)^(⁸) 对此进行了确认：

> *在方法重载的上下文中，方法的签名不包含返回值。然而，在委托的上下文中，签名确实包含返回值。换句话说，方法必须具有与委托声明的返回类型兼容的返回类型。*

**问题 1.2 在上一条微软引用中，我看到的是“兼容的返回类型”而非“匹配的返回类型”。这有什么特殊原因吗？**

是的。当你了解了变体（variance）后，就会明白“兼容”一词在此上下文中比“匹配”更合适。许多读者在学习初期会觉得这个概念难以理解。因此，我将相关讨论放在了第 4 章。现阶段，你只需记住官方文档中的以下信息即可（参见 [委托中的变体 - C# | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-delegates)^(⁹)）：

> *.NET Framework 3.5 引入了对变体的支持，用于在 C# 的所有委托中将方法签名与委托类型进行匹配。这意味着，你不仅可以向委托分配具有匹配签名的方法，还可以分配那些返回更多派生类型（`协变`）或接受比委托类型指定的更少派生类型参数（`逆变`）的方法。*

因此，你可以看到：

*   协变涉及的是`返回类型的兼容性`。

*   逆变处理的是`参数的兼容性`。

现在你明白了，在此上下文中，“兼容”一词比“匹配”更合适。

**问题 1.3 委托如何提升类型安全性？**

假设 `Calculator` 类（如演示 1 所示）还有另一个方法，如下所示：

```
public void int DummyMethod()
{
return 5;
}
```

然而，委托变量 `processNumbers` 无法指向此方法。为什么？请注意，方法签名和委托签名是不同的。因此，下面这行代码：

```
processNumbers = calculator.DummyMethod; // 错误 CS0123
```

将导致以下错误：

```
CS0123 “DummyMethod”没有与委托“ProcessNumbersDelegate”匹配的重载
```

这表明委托也能帮助你提升类型安全性。

**作者注：** 这就是为什么委托常被称为`类型安全的函数指针`。你可以下载项目 `Ch1_Q&A_On_Demo1` 来验证 问题 1.3 和 问题 1.4（下一个问题）的答案。

**问题 1.4 在演示** 1 **中，你使用了以下代码行：**

```
ProcessNumbersDelegate processNumbers = calculator.DisplaySum;
```

**现在我有点担心。如果我在 Calculator 类中重载 DisplaySum 方法会发生什么？**

这没关系。委托就像类型安全的函数指针，因为它们能精确地跟踪完整的方法签名（例如，参数数量、参数类型和方法的返回类型）。因此，在使用委托时，如果你有重载的方法，编译器可以为你绑定正确的方法。要探究这一点，你可以在 `Calculator` 类中包含一个重载版本的 `DisplaySum` 方法，如下所示：

```
public void DisplaySum(int num1, int num2,int num3)
{
WriteLine($"{num1}、{num2} 和 {num2} 的和是 {num1 + num2 + num3}");
}
```

现在，如果你再次执行程序，你会发现输出没有变化。

因此，同样明显的是，如果你没有正确的重载版本，将会收到编译时错误。例如，如果 `Calculator` 类如下所示（注意正确的重载方法现在已被注释掉）：

```
class Calculator
{
// public void DisplaySum(int num1, int num2)
// {
//    WriteLine($"{num1} 和 {num2} 的和是 {num1 + num2}");
// }
// 用于问答环节
public void DisplaySum(int num1, int num2, int num3)
{
WriteLine($"{num1}、{num2} 和 {num2} 的和是 {num1 + num2 + num3}");
}
public void DisplayDifference(int num1, int num2)
{
WriteLine($"{num1} 和 {num2} 的差是 {num1 – num2}");
}
}
```

你将收到以下编译错误：

```
CS0123 “DisplaySum”没有与委托“ProcessNumbersDelegate”匹配的重载
```

## 多播

每个委托实例都具有多播能力。这意味着你可以使用一个委托实例来调用多个方法。让我们在本节中练习这个特性。

### 处理调用列表

为了调用多个方法，运行时维护了一个列表。**当调用多播委托时，列表中的委托会按顺序执行。**

如何向委托的调用列表中添加方法？你需要使用 `+`（或 `+=`）运算符。在这种情况下，委托将按照你添加到链中的顺序被调用。如何减少链？你可以使用 `-`（或 `-=`）运算符来移除委托方法调用。

#### 演示 2

多播委托实例通常针对具有 `void` 返回类型的方法。为了演示多播委托的使用，让我们修改演示 1 如下：

```
using static System.Console;
int a = 12, b = 3;
Calculator calculator = new();
// 用三个委托方法调用形成链
ProcessNumbersDelegate processNumbers = calculator.DisplaySum;
processNumbers += calculator.DisplayDifference;
processNumbers += DisplayTwoTimesTotal;
processNumbers(a, b);
// 其余代码没有变化
```

**作者注：** 由于你已经在之前的演示中看到了 `Calculator` 类和 `ProcessNumbersDelegate`，我在此不再重复。你可以从 Apress 网站下载 *Ch1_Demo2_MulticastDelegate* 项目来查看完整程序。

#### 输出

执行此程序后，你将看到以下输出：

```
12 和 3 的和是 15
12 和 3 的差是 9
(12 + 3) * 2 的结果是 30
```

你可以看到，这与执行演示 1 时看到的输出相同。

如前所述，你可以通过移除一个委托来减少链，如下所示：

```
processNumbers -= calculator.DisplayDifference;
```

为了验证这一点，将以下代码段添加到此演示中：

```
// 之前的代码没有变化
WriteLine("现在减少链。");
processNumbers -= calculator.DisplayDifference;
processNumbers(a, b);
// 其余代码没有变化
```

如果你现在执行程序，你将看到以下输出（新行以粗体显示）：

```
12 和 3 的和是 15
12 和 3 的差是 9
(12 + 3) * 2 的结果是 30
现在减少链。
12 和 3 的和是 15
(12 + 3) * 2 的结果是 30
```

注意

在使用多播委托定位多个方法时，你需要小心。如果你的调用列表中的某个方法抛出异常，其他方法将没有机会处理该异常。

### 替代代码

在演示 2 中，我将多个**方法**链接到了一个委托的调用列表中。以下是一段替代代码，其中我也组合了多个**委托实例**。例如，在这个程序（演示 2）中，我可以将以下代码（注意，我使用了一个委托变量来指向三个不同的方法）：

```
ProcessNumbersDelegate processNumbers = calculator.DisplaySum;
processNumbers += calculator.DisplayDifference;
processNumbers += DisplayTwoTimesTotal;
processNumbers(a, b);
```

替换为以下代码（可以看到，现在我使用了三个委托变量来指向三个不同的方法，然后使用另一个变量将它们链接起来）：

```
ProcessNumbersDelegate sum, diff, customCalculate, multidel;
sum = calculator.DisplaySum;
diff = calculator.DisplayDifference;
customCalculate = DisplayTwoTimesTotal;
multidel = sum + diff + customCalculate;
multidel(a, b);
```

**要点提醒**

只有当委托类型相同时，才能进行组合。

再次强调，执行这段代码后，你将看到相同的输出。你可以看到，每个方法都是按照委托实例添加到链中的顺序被调用的。

**作者注：** 你可以从 Apress 网站下载 *Ch1_Demo2_MulticastDelegate_Alternative* 项目来练习这段新代码。

## 内置委托

有趣的是，C# 有许多内置委托，其中一些非常常见。现在让我来谈谈 `Func` 和 `Action` 委托。

要定位那些接受零个或多个输入参数（实际上参数数量是合理的）并且有返回值的方法，你可以使用 `Func` 委托。如果你要定位返回类型为 `void` 的方法，则使用 `Action` 委托。

## Func 委托

在撰写本文时，`Func` 委托有十七个重载版本。它们可以接受 0 到 16 个输入参数，但始终只有一个返回类型。请参见以下内容：

```
Func
Func
Func
……
Func
```

**注意点**

`out` 参数代表**协变返回类型**，而 `in` 参数代表**逆变参数类型**。

### 演示 3

为了理解其用法，让我们考虑以下委托：

```
delegate string PerformCalculationDelegate(int num1, int num2);
```

你明白这个委托可以指向一个接受两个 `int` 参数并返回 `string` 的方法。因此，无需声明这个自定义委托，你就可以在程序中使用内置的 `Func<int, int, string>` 委托。

为了更清楚说明，以下程序演示了自定义委托及其等效的 `Func` 委托的用法：

```
using static System.Console;
int a = 12, b = 3;
// 使用自定义委托
PerformCalculationDelegate calculate = GetTotal;
string result = calculate(a, b);
WriteLine(result);
// 使用内置的 Func 委托
Func<int, int, string> funcCalculate = GetTotal;
result = funcCalculate(a, b);
WriteLine(result);
string GetTotal(int x, int y)
{
return $"{x} + {y} is {x + y}";
}
delegate string PerformCalculationDelegate(int num1, int num2);
```

### 输出

执行此程序后，你将看到以下输出：

```
12 + 3 is 15
12 + 3 is 15
```

## Action 委托

在撰写本文时，`Action` 委托有十六个重载版本。它们可以接受 1 到 16 个输入参数，但没有返回类型。重载版本如下：

```
Action
Action
Action
….
Action
```

为了说明用法，你可以重构演示 1 中的代码。例如，在该演示中，你看到了以下委托：

```
delegate void ProcessNumbersDelegate(int num1, int num2);
```

由于该委托的返回类型是 `void`，因此在演示 1 中，你可以不使用以下代码行：

```
// 将委托变量分配给一个实例方法
ProcessNumbersDelegate numberProcessorDelegate = new Calculator().DisplaySum;
```

而是像下面这样使用内置的 `Action<int, int>` 委托：

```
Action<int, int> numberProcessorDelegate = calculator.DisplaySum;
```

**注意点**

现在你知道了内置委托如何帮助你。请注意，`Func` 和 `Action` 委托本质上就是泛型委托。由于 C# 最初引入时没有泛型，因此在早期版本中并不存在这些内置的泛型委托。

虽然理解自定义委托非常有价值，但在完成本书后，你可能会倾向于尽可能使用内置委托（以及 lambda 表达式）。官方文档 [.​NET 编码约定 - C# | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)^(¹⁰) 也建议使用内置的 `Func` 和 `Action` 委托，而不是定义委托类型。

然而，在某些情况下，你确实可以使用自定义委托，但无法使用等效的 `Func` 或 `Action` 委托。

### 问答环节

**问题 1.5 “多播委托实例通常针对返回类型为 void 的方法”——这背后的原因是什么？**

多播委托确实可以在其调用列表中包含多个方法。然而，如果这些方法具有非 void 的返回类型，委托将只返回列表中**最后一个方法**的值。其他方法仍会被调用，但它们的返回值会被丢弃。

**问题 1.6 我理解多播委托对于非 void 返回类型的方法可能用处不大，因为中间返回值会被丢弃。但我认为没有人阻止我存储这些值并以不同方式使用它们。这种理解正确吗？**

是的。尽管你可以收集这些值并按需使用，但很少需要这样做。此外，在撰写本文时，C# 中还没有直接的语法快捷方式来实现这一点。如果你对非 void 返回类型的方法使用多播委托，中间返回值将会丢失（即，部分功能不会自动保留）。

例如，执行以下代码：

```
using static System.Console;
Func del = GetOne;
del += GetTwo;
int result=del();
WriteLine($"最终值为 { result}。");
static int GetOne()
{
WriteLine("GetOne 已执行。");
return 1;
}
static int GetTwo()
{
WriteLine("GetTwo 已执行。");
return 2;
}
```

你将看到以下输出：

```
GetOne 已执行。
GetTwo 已执行。
最终值为 2。
```

可以看到，调用列表中的两个方法都被调用了，但最终返回的值是 2，来自 `GetTwo` 方法。

**作者注：** 下载 **Ch1_Q1.6_Explanations** 项目来练习此程序。

**问题 1.7 我看到委托类型可以包含泛型类型参数。然而，您没有讨论任何自定义泛型委托。这是有意为之吗？**

泛型通常被视为高级主题。因此，我从非泛型自定义委托开始讨论。随后，我讨论了 `Func` 和 `Action` 委托，它们是最常见的内置泛型委托，使编程变得简单。然而，没有人限制你使用自定义泛型委托。遵循内置泛型委托的结构，你可以轻松创建自定义泛型委托。

例如，在演示 3 中，我使用了 `Func` 委托，如下所示：

```
Func funcCalculate= GetTotal;
```

如果将鼠标悬停在 `Func` 上，你将看到以下内容（见图 1-1）：

![一个 C# 中定义委托的代码片段截图。该委托为 `TResult System.Func<in T1, in T2, out TResult>(T1 arg1, T2 arg2)`，约束条件为 `where T1`、`T2` 和 `TResult` 允许 `ref struct`。它描述了一个带有两个参数的方法，返回由 `string` 参数指定的值。返回值是该方法的封装结果。下方指定了 `T1` 和 `T2` 为 `int`，`TResult` 为 `string`。](img/670469_1_En_1_Fig1_HTML.jpg)

图 1-1

从 Visual Studio 中检索 `Func<int,int,string>` 的详细信息

根据此定义，你可以按如下方式定义自定义泛型委托：

```
delegate string CustomFuncDelegate (T1 num1, T2 num2);
```

现在你可以这样使用它：

```
// 使用自定义泛型委托
CustomFuncDelegate customFuncCalculate = GetTotal;
result = customFuncCalculate(a, b);
WriteLine(result);
```

**问题 1.8 在我看来，您本可以直接使用内置的 `Func` 和 `Action` 委托来开始讨论委托。这种理解正确吗？**

首先，你会在很多地方看到自定义委托的使用。如前所述，C# 在引入时并没有泛型。因此，在遗留代码中不存在内置的泛型委托（如 `Func` 和 `Action`）。此外，在某些情况下，你可以使用自定义委托，但不能使用内置委托。

**问题 1.9 “在某些情况下，你可以使用自定义委托，但不能使用内置委托。”能举个例子吗？**

这些典型场景包括使用 `ref`、`out` 和指针参数。例如，考虑以下代码，它可以正常工作：

# 自定义委托与内置委托

```
using static System.Console;
TryParseInt tryParseInt = IsValidInteger;
bool result = tryParseInt("10", out int num);
WriteLine($"转换成功了吗？{result}");
WriteLine($"数字是 {num}");
bool IsValidInteger(string inputString, out int number)
{
    bool flag = int.TryParse(inputString, out number);
    if (flag)
    {
        WriteLine($"已将 '{inputString}' 转换为 {number}。");
    }
    else
    {
        WriteLine($"不是有效的数字。");
    }
    return flag;
}
delegate bool TryParseInt(string value1, out int value2);
```

并输出结果：

```
已将 '10' 转换为 10。
转换成功了吗？True
数字是 10
```

然而，如果你尝试使用内置委托而不是自定义委托，如下所示：

```
// 以下代码行将引发编译时错误
Func  parseFunction=IsValidInteger;
```

**这段代码将无法编译。** 这个例子展示了一种情况：你可以使用自定义委托，但无法用相应的内置 `Func` 委托替代。

**作者注：** 你可以下载名为 `Ch1_Q1.9_CustomVsBuiltInDelegates` 的项目来查看此程序。

## 匿名方法

无需显式声明和命名委托方法，你可以创建一个匿名方法。通常，匿名方法是一个小型的内联函数。你可以使用它们来提高代码的可读性。

### 处理匿名方法

让我们看一个示例。首先，像之前一样声明委托。接着，无需编写命名函数并将其赋值给委托变量，而是直接内联声明一个没有名称的函数。

#### 演示 4

以下是关键部分以粗体显示的示例演示：

```
using static System.Console;
int a = 12, b = 3;
// 内联定义函数
CalculateSumDelegate calculateSumDelegate = delegate (int x, int y)
{
    return $"The sum of {x} and {y} is {x + y}";
};
string result = calculateSumDelegate(a, b);
WriteLine(result);
delegate string CalculateSumDelegate(int num1, int num2);
```

#### 输出

执行此程序后，你将得到以下输出：

```
The sum of 12 and 3 is 15
```

使用内置的 `Func` 委托，你可以将程序简化如下：

```
using static System.Console;
int a = 12, b = 3;
// 内联定义函数
Func calculateSumDelegate = delegate (int x, int y)
{
    return $"The sum of {x} and {y} is {x + y}";
};
string result = calculateSumDelegate(a, b);
WriteLine(result);
```

**要点说明**

有趣的是，Lambda 表达式提供了一种更简洁、更具表现力的方式来创建匿名函数。完成第 3 章后，你可能会希望将之前的代码简化为如下形式：

```
using static System.Console;
int a = 12, b = 3;
// 内联定义函数
Func calculateSumDelegate = (x, y) => $"The sum of {x} and {y} is {x + y}";
string result = calculateSumDelegate(a, b);
WriteLine(result);
```

#### 问答环节

**问 1.10 匿名方法对我有何帮助？**

考虑这样一种情况：你的目标方法位于源文件的不同位置（或者极端情况下，位于不同的源文件中）。这种分离的代码难以理解、调试和维护。在这种情况下，匿名方法就很有用，因为你可以在需要的地方直接定义一个“内联”的、没有名称的方法来达到目的。

**问 1.11 “本章开头提到：‘理解委托将帮助你成长为一名 C# 开发者。’我想了解更多相关信息。”**

是的，理解委托有助于你掌握和使用 C# 中许多其他强大的功能。例如，委托常用于回调方法（特别是在异步编程中）。在下一章（第 2 章）中，你将学习事件处理，并且会了解到事件是建立在委托之上的。你还看到了一个示例，其中我将委托变量与 Lambda 表达式一起使用（关于此主题的详细讨论包含在第 3 章中），以使代码更简短。在处理 LINQ 查询（本书不讨论）时，你也会发现这些知识很有用。

## 实用笔记

在结束本章之前，让我们分析以下信息。

### 你使用了密封类

官方文档 [使用委托 - C# | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/delegates/using-delegates)^(¹¹) 指出：

> *委托类型派生自 .NET 中的* [*Delegate*](https://learn.microsoft.com/zh-cn/dotnet/api/system.delegate) *类。委托类型是* [*sealed*](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/sealed)*（密封）的，它们不能被继承，并且无法从* [*Delegate*](https://learn.microsoft.com/zh-cn/dotnet/api/system.delegate) *派生自定义类。*

现在让我们研究一下演示 1 的中间语言（IL）代码（也称为公共语言运行时或 CIL）。以下是部分截图（见图 1-2）：

![代码编辑器截图，左侧显示 C# 代码，右侧显示对应的 IL（中间语言）代码。C# 代码定义了一个委托 `ProcessNumbersDelegate` 和一个包含 `DisplaySum` 和 `DisplayDifference` 方法的 `Calculator` 类。IL 代码将 `ProcessNumbersDelegate` 的结构显示为 `MulticastDelegate`，并包含构造函数和调用操作的方法定义。关键字包括 `delegate`、`class`、`public`、`void`、`int` 和 `WriteLine`。该图突出了高级 C# 代码与其编译后的 IL 表示之间的关系。](img/670469_1_En_1_Fig2_HTML.jpg)

图 1-2

演示 1 的 IL 代码

**作者注：** 你可以通过不同方式查看 IL 代码。我经常使用 [`https://sharplab.io/`](https://sharplab.io/) 来研究 IL 代码。

按照箭头指示，你可以看到 C# 编译器将委托转换成了一个名为 `MulticastDelegate` 的 `sealed` 类。因此，如果你编写如下代码：

```
class Sample : MulticastDelegate // 错误
{
    // 一些代码
}
```

你会看到编译时错误：

```
'Sample' cannot derive from special class 'MulticastDelegate'
```

**这意味着自定义类同样不能从 `MulticastDelegate` 类派生。**

让我们继续研究 `MulticastDelegate` 类。通过在 Visual Studio 中查看该类的定义，你可以看到以下内容：

```
public abstract class MulticastDelegate : Delegate
{
    // 其余代码未显示
```

你可以看到 `MulticastDelegate` 类派生自 `Delegate` 类。这意味着虽然**你不能创建直接派生自** `Delegate` **类（或 `MulticastDelegate` 类）的自定义类，但编译器可以这样做。**

### 你使用了简写代码

你可以在图 1-2 中看到 `Invoke` 方法的存在。此方法与委托的签名匹配。有趣的是，以下两行代码是等价的：

```
processNumbers(a, b); // 调用委托
processNumbers.Invoke(a,b); // 调用委托的另一种方式
```

现在你明白了，`processNumbers(a, b);` 只不过是 `processNumbers.Invoke(a, b);` 的简写形式。

同样地，如果你研究演示 2 的 IL 代码，你会看到 C# 将对委托执行的 `+=` 和 `-=` 操作编译为 `System.Delegate` 类的静态 `Combine` 和 `Remove` 方法。这暗示了以下程序也能编译通过：

```csharp
using static System.Console;
int a = 12, b = 3;
Calculator calculator = new();
// 使用三个委托方法调用形成链
ProcessNumbersDelegate sum, diff, customCalculate, multidel;
sum = calculator.DisplaySum;
diff = calculator.DisplayDifference;
customCalculate = DisplayTwoTimesTotal;
// multidel = sum + diff + customCalculate;
multidel= (ProcessNumbersDelegate)Delegate.Combine(sum,diff,customCalculate);
multidel(a, b);
WriteLine("现在减少链。");
// multidel -= diff; // 可以
multidel = (ProcessNumbersDelegate)Delegate.Remove(multidel, diff); // 也可以
multidel(a, b);
static void DisplayTwoTimesTotal(int num1, int num2)
{
    WriteLine($"The result of ({num1} + {num2}) * 2 is {(num1 + num2) * 2}");
}
// Calculator 类、DisplayTwoTimesTotal 方法
// 以及你在演示 1 和演示 2 中看到的 ProcessNumberDelegate 声明没有变化
```

并输出以下内容：

```
The sum of 12 and 3 is 15
The difference of 12 and 3 is 9
The result of (12 + 3) * 2 is 30
Reducing the chain now.
The sum of 12 and 3 is 15
The result of (12 + 3) * 2 is 30
```

**作者注：** 你可以从 Apress 网站下载 `Ch1_Demo2_UsefulNotes` 项目来查看完整程序。

## 注意

你将在第 4 章中找到关于委托的更多讨论。

## 摘要

实例化的委托是一个对象。你可以将其存储在变量中、作为方法参数传递、分配给属性，或从方法中返回。当你使用委托调用方法时，从高层次来看，整个过程可以分为两部分。第一部分，你（调用者）调用委托；第二部分，委托调用你的目标方法。这种机制将调用者与目标方法解耦。简而言之，完成本章学习后，你将能够轻松回答以下问题：

*   什么是委托？如何在程序中使用它？
*   如何链接委托？
*   如何使用自定义委托？
*   如何使用内置的 `Func` 和 `Action` 委托？
*   何时应使用自定义委托而非内置委托？
*   匿名方法有何帮助？
*   委托如何帮助你未来的学习？

## 练习 1

让我们完成以下练习。

### 注意

对于本书中的所有练习，你可以假设以下代码行：`using static System.Console;` 已添加至每个代码段的顶部。

### E1.1 以下代码段中缺少一行代码，该代码段输出：The square of 5 is 25。

```csharp
ProcessNumberDelegate squareMaker = MakeSquare;
WriteLine($"The square of 5 is {squareMaker(5)}");
int MakeSquare(int x)
{
    return x * x;
}
// 缺少的代码行在此处
```

**你能通过添加缺失的代码行来填补空白吗？**

### E1.2 你能编译以下代码吗？

```csharp
Func calculate = delegate (int x, int y)
{
    Write( $"{x} + {y} is {x + y}");
};
calculate(10, 2);
```

### E1.3 预测输出：

```csharp
int a = 2, b = 3;
Calculate calculate = Add;
calculate += Multiply;
calculate(a, ref b);
void Add(int x, ref int y)
{
    x++;
    y++;
    Write($"{x} + {y} is {x + y}");
}
void Multiply(int x, ref int y)
{
    Write($"{x} * {y} is {x * y}");
}
delegate void Calculate(int a, ref int b);
```

### E1.4 你能预测输出吗？

```csharp
CongratulateDelegate congratulate = PraiseSomeone;
PrintMessage("Kate", congratulate);
void PrintMessage( string name, CongratulateDelegate cdel)
{
    cdel(name);
}
void PraiseSomeone(string name)
{
    Write($"Hello, {name}! Congratulations.");
}
delegate void CongratulateDelegate(string name);
```

### E1.5 你能预测输出吗？

```csharp
var converter = GetConverter();
WriteLine(converter(23));
int MakeDouble(int number)
{
    return number * 2;
}
int MakeTriple(int number)
{
    return number * 3;
}
Func GetConverter()
{
    int random = new Random().Next(1, 10);
    Func makeFold= MakeDouble;
    if (random % 2 != 0)
    {
        makeFold = MakeTriple;
    }
    return makeFold;
}
```

### E1.6 你能编译以下代码吗？

```csharp
Func initialize = delegate ()
{
    return new Sample();
};
_ = initialize();
class Sample
{
    public Sample()
    {
        Write("Initializing the Sample class.");
    }
}
```

### E1.7 你能编译以下代码吗？

```csharp
Action combineStrings = delegate ( string s1, string s2 )
{
    Write(s1+s2);
};
Action addNumbers = delegate (int i1,int i2)
{
    Write(i1+i2);
};
combineStrings += addNumbers;
```

### E1.8 你知道，在一家典型的公司里，有不同的员工，他们的收入档次也不同。税率也根据他们的年收入而变化。假设这样一家公司获得了巨额利润，管理层决定将利润作为奖金分配给员工。由于奖金也是年收入的一部分，每位员工也需要为这笔额外收入纳税。让我们创建一个应用程序，员工可以查看因这笔奖金收入而产生的纳税义务。

创建这样的应用程序有多种方法。既然你在本章中学习了如何使用委托，我希望你在应用程序中使用委托。为简化问题，我们假设公司只包含三种类型的员工：初级、中级和高级，他们分别按其净收入的 10%、20% 和 30% 纳税。

为了使问题陈述更清晰，以下是我的实现中的一些示例输出：

**示例输出 1：**

```
Enter employee category (junior, intermediate, or senior):
intermediate
Enter the bonus amount (in USD):

The employee needs to pay $300.0 in tax on the bonus income.
```

**示例输出 2：**

```
Enter employee category (junior, intermediate, or senior):
junior
Enter the bonus amount (in USD):

The employee needs to pay $150.0 in tax on the bonus income.
```

如果你愿意，也可以处理无效或负数的输入。让我们再看看我的实现中的另外两个示例输出：

**示例输出 3：**

```
Enter employee category (junior, intermediate, or senior):
abc
Enter the bonus amount (in USD):

Invalid employee type.
```

**示例输出 4：**

```
Enter employee category (junior, intermediate, or senior):
junior
Enter the bonus amount (in USD):
xchh
The input string 'xchh' was not in a correct format.
```

**你能创建这个应用程序吗？**

### 练习 1 答案

以下是本章练习的参考答案集。

#### E1.1

代码段中缺少了委托声明。声明如下：

```
delegate int ProcessNumberDelegate(int n);
```

#### E1.2

不能。你会看到以下错误：

```
CS1547 Keyword 'void' cannot be used in this context
```

注意该方法具有 `void` 返回类型。因此，你可以使用 `Action` 委托，如下所示（注意粗体部分的更改）：

```
using static System.Console;
Action calculate = delegate (int x, int y) // 正确
{
WriteLine( $"{x} + {y} is {x + y}");
};
calculate(10, 2);
```

#### E1.3

输出如下：

```
3 + 4 is 7
2 * 4 is 8
```

**附加说明**：注意委托接受一个 `ref` 参数，并且 `b` 是作为引用变量传递的。因此，`b` 的更改值在乘法操作之前得以保留。

#### E1.4

输出如下：

```
Hello, Kate! Congratulations.
```

注意，你将委托变量作为方法参数传递了。

#### E1.5

输出取决于生成的随机数。如果是偶数，你将得到 46（即 23*2）。否则，你将得到 69（即 23*3）。

注意，在此示例中，`GetConverter` 方法返回了一个委托实例。

#### E1.6

可以。此代码将产生以下输出：

```
Initializing the Sample class.
```

#### E1.7

不能。你只能组合相同类型的委托。在这种情况下，你会看到以下错误：

```
CS0029    Cannot implicitly convert type 'System.Action' to 'System.Action'
```

#### E1.8

以下是示例实现：

```
using static System.Console;
try
{
WriteLine("Enter employee category (junior, intermediate, or senior):");
string type = ReadLine();
WriteLine("Enter the bonus amount (in USD):");
decimal bonusAmount = decimal.Parse(ReadLine());
GetTaxInfo(type, bonusAmount);
}
catch(Exception e)
{
WriteLine(e.Message);
}
void GetTaxInfo(string empType, decimal income)
{
bool flag = true;
Func getTaxInfo = null;
if (empType == "junior")
{
getTaxInfo = CalculateJuniorEmployeeTax;
}
else if (empType == "intermediate")
{
getTaxInfo = CalculateIntermediateEmployeeTax;
}
else if (empType == "senior")
{
getTaxInfo = CalculateSeniorEmployeeTax;
}
else
{
WriteLine("Invalid employee type.");
flag = false;
}
if (flag)
{
WriteLine($"The employee needs to pay ${getTaxInfo(income)}
in tax on the bonus income.");
}
}
#region Calculate tax for different employees
decimal CalculateJuniorEmployeeTax(decimal income)
{
return income * 0.1m;
}
decimal CalculateIntermediateEmployeeTax(decimal income)
{
return income * 0.2m;
}
decimal CalculateSeniorEmployeeTax(decimal income)
{
return income * 0.3m;
}
#endregion
```

脚注 1   2   3   4   5   6