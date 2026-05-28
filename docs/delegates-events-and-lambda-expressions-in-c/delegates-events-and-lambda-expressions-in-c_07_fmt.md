# 3. Lambda 表达式

Lambda 表达式（通常简称为 lambda）的引入增强了 C# 编程语言。它们是匿名方法的强大替代方案。C# 2.0 引入了匿名方法，C# 3.0 引入了 lambda 表达式。如今，lambda 表达式比匿名方法更受欢迎。为什么？因为它们通常非常适合内联声明，更具表现力，并且更易于阅读。在处理委托、事件和 LINQ 时，你经常会看到 lambda 表达式。由于这本口袋书侧重于委托和事件，本章将分析 lambda 表达式在这些场景中的用途。

注意要点
Lambda 表达式和匿名方法统称为`匿名函数`。

## 概念

“lambda”这个名字来源于 lambda 演算，它可以用来模拟图灵机。你用希腊字母 lambda (λ) 来拼写它，但你的键盘上没有这个字母。因此，为了表示 lambda 运算符，你使用符号 `=>`。运算符的左侧指定输入参数（如果有的话），右侧指定一个表达式或语句块。`=>` 是右结合的，其优先级与 `=` 相同。在阅读包含 lambda 运算符的代码时，你将 lambda 运算符替换为“`goes to`”或“`go to`”或“`arrow`”或“`become(s)`”。例如，你将 `x=> x+5` 读作 `x` goes to `x+5`。类似地，你将 `(x,y)=>x+y;` 读作 `x` 和 `y` go to `x+y`。

### 编写 Lambda 表达式

在定义委托签名后，你可以创建一个委托类型的变量，并使用箭头运算符（等号加右尖括号）编写 lambda 表达式。

#### 演示 1

以下是一个示例程序：

```
using static System.Console;
int a = 12, b = 3;
ProcessNumbersDelegate processNumbers = (x, y) => x + y;
int result=processNumbers(a,b);
WriteLine($"{a} + {b} is {result}");
delegate int ProcessNumbersDelegate(int num1, int num2);
```

#### 输出

运行此程序时，你将收到以下输出：

```
12 + 3 is 15
```

#### 分析

既然你熟悉内置委托，就能理解我可以编写如下等效程序：

```
using static System.Console;
int a = 12, b = 3;
Func sum = (x, y) => x + y;
int result2 = sum(12, 3);
WriteLine($"{a} + {b} is {result2}");
```

为什么在前面的代码段中我使用了 `Func` 委托？请注意目标方法具有返回类型。如果方法没有返回类型，你可以使用 `Action` 委托。让我们看看下面的程序：

```
using static System.Console;
int a = 12, b = 3;
Action result3 = (x, y) => { WriteLine($"{x} + {y} is {x + y}"); };
result3(a, b);
```

**作者注：** 下载 `Ch3_Demo1_IntroducingLambdas` 项目后，你将看到所有这些程序片段。毫无疑问，每个程序都会输出：`12 + 3 is 15.`

注意要点
当 lambda 表达式转换为委托类型时，结果取决于输入参数和返回类型。如果 lambda 表达式没有返回类型，它可以转换为某个 `Action` 委托类型。如果它有返回类型，则可以转换为某个 `Func` 委托类型。`Func` 和 `Action` 是泛型委托，你在第 2 章中已经学习过。

#### 问答环节

**问 3.1 我可以使用一个输入参数列表为空的 lambda 表达式吗？**

可以。请看下面的示例：

```
using static System.Console;
Action say = () => WriteLine("Hello, reader!");
say();
```

执行此程序后，你将看到输出：

`Hello, reader!`

**作者注**：在演示 1 中，你看到了接受两个参数的 lambda 表达式，在那里你看到我使用了如下括号：

```
(x, y) => x + y;
```

如果你使用只有一个参数的 lambda 表达式，可以省略括号。例如，下面这行代码也是有效的（参见不带括号的 lambda 表达式）：

```
Func square = x => x * x;
```

使用委托运算符可以灵活地省略参数列表。因此，如果你编写如下代码，也没有问题：

```
Action say = delegate { WriteLine("Hello, reader!"); };
```

然而，lambda 表达式没有这个功能。例如，虽然你可以使用下面这行代码编写等效代码：

```
Action say = () => WriteLine("Hello, reader!");
```

但你不能省略空的参数列表。**这是匿名方法唯一不被 lambda 表达式支持的功能**。

**问 3.2 什么是图灵机？**

图灵机是一种抽象机器，可以根据某些规则操作磁带上的符号。它为计算提供了数学基础，而计算是现代编程语言的基础。它由艾伦·麦席森·图灵于 1936 年发明。

**作者注：** ACM A. M. 图灵奖通常被认为是计算机科学领域的最高荣誉^(¹⁷)；它以艾伦·麦席森·图灵的名字命名。

**问 3.3 在我看来，我可以在 lambda 表达式中省略类型声明。这是正确的吗？**

如果你不提供参数，编译器会尝试推断类型。然而，有时编译器无法推断这些类型。在这种情况下，你需要提供参数。在此上下文中，请记住输入参数必须全部是隐式或全部是显式的。

**问 3.4 “输入参数必须全部是隐式或全部是显式的。”这是什么意思？**

让我们举个例子。考虑以下代码：

```
Action printInfo = (name, age) => WriteLine($"Hello {name}. You are
now {age}.");
printInfo("Kate", 25);
```

或者以下代码：

```
var printInfo = (string name, int age) => WriteLine($"Hello {name}. You are now {age}.");
printInfo("Kate", 25);
```

这些代码段中的每一个都可以输出：

```
Hello Kate. You are now 25.
```

**然而，如果你尝试执行以下代码：**

```
var printInfo = (name, age) => WriteLine($"Hello {name}. You are now {age}.");
printInfo("Kate", 25);
```

**你将看到编译时错误：**

```
CS8917 The delegate type could not be inferred.
```

所以，你明白了输入参数必须全部是隐式或全部是显式的。

**作者注：** 你可以下载 `Ch3_LambdaExp_Q&A` 项目来验证 问 3.1 和 问 3.4 中讨论的代码片段。

## Lambda 的类型

有两种类型的 lambda 表达式：

**表达式 lambda**：它具有以下形式：

```
(input-parameters) => expression
```

**语句 lambda：** 对于语句 lambda，你可能会注意到使用了花括号、分号和 return 语句。语句 lambda 可以包含任意数量的语句，但通常包含两到三个语句。语句 lambda 可能如下所示：

```
(input-parameters) =>
{
Statement-1;
Statement-2;
...
};
```

### 执行不同的 Lambda

让我们执行一个同时使用两种 lambda 的示例程序。

#### 演示 2

这是一个示例程序，展示了表达式 lambda 和语句 lambda 的用法。这两个 lambda 在功能上是等效的：

```
using static System.Console;
// 使用表达式 lambda
Func expr_processor = x => x + 5;
WriteLine(expr_processor(3));
// 使用语句 lambda
Func stmt_processor = x =>
{
int temp = x + 5;
return temp;
};
WriteLine(stmt_processor(3));
```

#### 输出

执行此程序后，你将看到两个 lambda 表达式都将 5 加到 3 上，产生最终结果 8，如下所示：

```
8
8
```

#### 问答环节

**问 3.5 什么是表达式？**

官方链接 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/expressions`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/expressions) 指出，表达式是运算符和操作数的序列。

通常，你可以将表达式计算为单个值、方法、对象或命名空间。表达式还可以包括方法调用、带有操作数的运算符、字面量值（字面量是没有名称的常量值），或者仅仅是变量、类型成员、方法参数、命名空间或类型的名称。考虑以下语句：

```csharp
int flag=1;
```

这里，`flag` 是一个简单名称，`1` 是字面量值。字面量和简单名称是两种最简单的表达式类型。

**问 3.6 在我看来，与普通方法类似，语句 lambda 可以包含任意数量的语句。这是正确的吗？**

正确。然而，典型的语句 lambda 通常不超过三行。这是因为在 lambda 表达式中使用太多行可能会使理解变得复杂，在这些情况下，你应该优先使用普通方法而不是 lambda 表达式。

### 要点记忆

在撰写本文时，你不能将语句 lambda 用于表达式主体方法，但在这些上下文中你可以使用表达式 lambda。除此之外，当你学习表达式树（一个与 LINQ 相关的功能）时，你会看到那里只能使用表达式 lambda，而不能使用语句 lambda。表达式树的讨论超出了本书的范围。

## Lambda 表达式的用途

你可以在各种场景中使用 lambda 表达式。让我们探讨其中一些。

### 事件订阅

Lambda 表达式可用于处理事件通知。为了说明这一点，让我在上一章的演示 3 中再添加一个处理程序。不过，这次我们不在 `Subscriber` 类中创建新方法（或创建新的订阅者类），而是使用 lambda 表达式来处理事件通知。

#### 演示 3

以下是完整的程序，关键更改以粗体显示：

```csharp
using static System.Console;
Publisher publisher = new();
// 附加一个事件处理程序
publisher.ValueChanged += Subscriber.HandleFlagValueChanged;
// 创建一个新变量并将其附加为事件处理程序
EventHandler FlagChanged = ( sender, e) =>
{
WriteLine($"第二个处理程序：标志值已更改为 { e.Flag} ");
};
publisher.ValueChanged += FlagChanged;
publisher.Flag = 1;
publisher.Flag = 2;
// 分离事件处理程序
publisher.ValueChanged -= Subscriber.HandleFlagValueChanged;
publisher.ValueChanged -= FlagChanged;
publisher.Flag = 3;
// FlagChangedEventArgs、Publisher 和 Subscriber 类没有变化。
// 为避免重复，此处未显示。
```

**作者注：** 你可以下载 `Ch3_Demo3_EventSubscriptionUsingLambda` 项目，在计算机上执行完整程序。

#### 输出

请注意以下输出中以粗体显示的变化：

```
The flag value is changed to 1
The second handler: The flag value is changed to 1
The flag value is changed to 2
The second handler: The flag value is changed to 2
```

#### 问答环节

**Q3.7 你为什么要使用 `FlagChanged` 变量？在我看来，你可以直接使用以下代码来处理事件通知：**

```csharp
publisher.ValueChanged += (sender, e) =>
{
WriteLine($"第二个处理程序：标志值已更改为 {e.Flag} ");
};
```

问得好，但这是必要的。在上一章（参见实用说明）中，你看到我将匿名方法存储在一个委托变量中，以便能够正确地取消订阅它。这里也存在同样的问题。如果你按照你提出的模式编写代码，如下所示：

```csharp
publisher.ValueChanged -= (sender,e) =>
{
WriteLine($"正在取消订阅事件");
};
```

则无法保证事件会被取消订阅。***因此，专家建议，在这种情况下，你应该将匿名方法/lambda 表达式存储在一个合适的变量中，然后用它来订阅事件。这样，你就可以跟踪它，并在必要时取消订阅。***

**作者注：** 你可以下载 `Ch3_DiscussionOnDemo3` 项目，在计算机上验证这些代码片段。

### 要点牢记

为避免实际应用中出现内存泄漏，一旦你订阅了某个事件，就应在预期任务完成后取消订阅该事件。

### 替换匿名方法

Lambda 表达式可以替换匿名方法。例如，以下程序

```csharp
using static System.Console;
int a = 12, b = 3;
Func process = delegate (int x, int y) { return x + y; };
int result = process(12, 3);
WriteLine($"{a} + {b} 是 {result}");
```

可以成功执行并打印：

```
12 + 3 是 15
```

如果你将匿名方法替换为如下 lambda 表达式：

```csharp
Func process = (x, y) => x + y;
```

你将得到相同的输出。

**作者注：** 你可以下载 `Ch3_UseOfLambdas` 项目，验证本节及接下来两节中介绍的代码片段，我将介绍 lambda 在并行编程和函数式编程中的使用。

### 并行编程

Lambda 表达式在并行编程中有所应用。以下是一个并行执行两个任务的示例程序：

```csharp
Task task1 = Task.Run(
() =>
{
WriteLine("任务-1 开始执行...");
for (int i = 0; i 
{
WriteLine("任务-2 开始执行...");
// 模拟一些延迟
Thread.Sleep(10);
WriteLine("任务-2 已完成。");
}
);
Task.WaitAll(task1, task2);
```

以下是我计算机上的示例输出（你的系统输出可能有所不同）：

```
任务-2 开始执行...
任务-1 开始执行...

任务-2 已完成。

任务-1 已完成。
```

### 函数式编程

Lambda 表达式在函数式编程中也有所应用。在线链接 [函数式转换的概念和术语 - LINQ to XML - .​NET | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/standard/linq/concepts-terminology-functional-transformation)^(¹⁸) 指出：

> *从历史上看，通用函数式编程语言，如 ML、Scheme、Haskell 和 F#，主要引起学术界的兴趣。虽然一直可以在 C# 和 Visual Basic 中编写纯函数式转换，但这样做的难度使其对大多数程序员来说不是一个有吸引力的选择。然而，在这些语言的最新版本中，新的语言构造（如 lambda 表达式和类型推断）使函数式编程变得更加容易和高效。*

前面的引用不言自明。让我补充几点，帮助你更好地理解它。

在函数式编程中，函数是一等公民。这意味着什么？这表明你可以像使用任何其他类型一样使用它们。例如，你可以将函数赋值给变量，将其作为参数传递给另一个函数，或将其用作返回类型。也可以将它们存储在数据结构中。

在 C# 中，委托类型可以表示函数。因此，**你可以使用 lambda 表达式将函数视为一等公民**。

**Lambda 常用于 LINQ 查询，而 LINQ 的声明式特性也促进了函数式编程。** 让我给你举个例子。考虑一个数字列表：

```csharp
List numbers= [10,25,102,62,97,505,233];
```

现在，你可以使用 LINQ 方法语法（也称为流畅语法）来检索大于 100 的数字，如下所示：

```csharp
numbers
.Where(x => x > 100)
.ToList()
.ForEach((WriteLine));
```

如果你检查前面代码段中的 `Where` 函数，你会看到以下内容：

```csharp
public static IEnumerable Where(this
IEnumerable source, Func predicate);
```

你可以看到 `Where` 函数接受一个 `Func<TSource, bool>` 作为参数。这意味着它是一个`高阶函数`。创建或识别高阶函数是函数式编程中的另一项常见活动。前面的代码段表明，`你可以将 lambda 传递到高阶函数内部`，以在 C# 中实践函数式编程。

#### 问答环节

**Q3.8 什么是高阶函数？**

高阶函数是具有以下任一特征的函数：

*   它接受一个或多个函数作为输入
*   它返回一个函数作为输出
*   它可以同时做到以上两点

## 实用说明

记住以下几点对你会有帮助。

### Token `=>` 的多种用途

你之前见过我将 `=>` 用作`lambda 运算符`。你也可以在具有以下语法的`表达式主体定义`中使用此标记：

```
member => expression;
```

为了说明，考虑一个示例局部函数：

```
string Average(double x,double y)
{
    double temp = (x + y) / 2;
    return temp.ToString();
}
```

使用表达式主体方法（C# 6.0 及更高版本）语法，你可以编写等效代码如下：

```
string Average1(double x, double y) => ((x + y) / 2).ToString();
```

你可能注意到，表达式主体方法仅包含单个表达式。因此，如果你编写如下内容：

```
// 你不能使用像下面这样的语句 lambda：
string Average2(double x, double y) =>
{
    double temp = (x + y) / 2;
    return temp.ToString();
};
```

你会看到编译时错误。

**作者注：** 下载 `Ch3_UsingExpressionBodiedMethod` 项目以验证这些代码片段。

**要点记忆**

用于定义非 lambda 方法的表达式语法不适用于*语句 lambda*。你只能将其用于表达式 *lambda*。

### C# 编译器如何转换 Lambda？

让我们分析本章中演示 1 的 IL 代码。以下是部分截图，你可以看到 C# 代码（我编写的）及其反编译版本（也是 C#）：

![C# 代码编辑器截图，显示一个使用委托处理数字的程序。左侧面板显示定义了两个整数 `a` 和 `b` 的代码，以及一个将两个数相加的委托 `ProcessNumbersDelegate`。结果使用 `WriteLine` 打印。右侧面板显示编译后的代码版本，包含内部方法和变量。箭头指向两个面板中代码的对应部分。顶部的 URL 是 "sharplab.io"。](img/670469_1_En_3_Fig1_HTML.jpg)

图 3-1

分析演示 1 的 IL 代码

图 3-1 显示（跟随箭头提示）lambda 表达式：`(x, y) => x + y;` 被反编译成一个方法，该方法接受两个 `int` 参数并返回总和（也是一个 `int`），如下所示：

```
internal int $>b__0_0(int x, int y)
{
    return x + y;
}
```

如果你使用类似的 lambda 表达式，你会看到 `C# 编译器大多数时候（但并非总是）会将这些 lambda 表达式转换成类似这样的方法`（不必担心方法名——因为你没有给它命名，C# 有完全的自由度为该匿名方法选择任何名称）。

然而，如果你将委托包装为类型参数，如下所示：

```
Expression> expr = (x, y) => x + y;
```

`C# 编译器将不会执行类似的转换。这次，编译器将构建一个表示该 lambda 表达式的表达式树`。

### 最新特性

我们都知道，在任何流行的编程语言中，功能增强可能会在最新版本中出现。这些增强简化了你的编码体验。lambda 表达式也是如此。

**作者注：** 你可以从 [C# 14 的新增功能 | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14%2523simple-lambda-parameters-with-modifiers) 了解 C# 14 的最新特性。^(¹⁹)

为了说明，让我重新引入我在第 1 章 Q1.9 中使用的代码：

```
using static System.Console;
TryParseInt tryParseInt = IsValidInteger;
bool result = tryParseInt("10", out int number);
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

现在你了解了 lambda 表达式。因此，你可以按如下方式重构此代码（注意粗体中的关键变化）：

```
using static System.Console;
int number;
TryParseInt tryParseInt = (string inputString, out int number) =>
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
};
bool result = tryParseInt("10", out int num);
WriteLine($"转换成功了吗？{result}");
WriteLine($"数字是 {num}");
delegate bool TryParseInt(string value1, out int value2);
```

C# 14 现在允许`带有修饰符的简单 lambda 参数`。这允许你编写以下内容（注意，我使用了 `out` 关键字作为参数修饰符，但我没有指定 `number` 的参数类型）：

```
using static System.Console;
TryParseInt tryParseInt = (inputString, out number) =>
{
    // 你在上一段中看到的其余代码没有变化
```

如果你仍在使用 C# 13，则上述代码将无法编译，并且你会看到以下错误：

```
CS8652 功能“简单 lambda 参数修饰符”当前处于预览状态且*不受支持*。要使用预览功能，请使用“preview”语言版本。
```

**作者注：** 下载 `Ch3_TestingC#14Features` 项目以验证程序片段。

酷炫的功能确实非常诱人。但是，在使用这些功能时，你不应牺牲代码的可读性和可理解性。

### 延伸阅读

我希望你已经对 C# 中的 lambda 表达式有了相当的了解。随着你更多地使用它们，你可能会发现一些语法限制/约束。如果需要，你随时可以从官方文档中阅读这些内容 [Lambda 表达式警告 - C# 参考 | Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/lambda-expression-errors)。^(²⁰)

## 总结

本章讨论了以下内容：

*   什么是 lambda 表达式？它有什么帮助？
*   C# 中有哪些不同类型的 lambda 表达式？
*   lambda 表达式的一些常见用途是什么？
*   `=>` 标记的不同用途是什么？
*   C# 编译器如何处理 lambda 表达式？

以及更多...

## 练习 3

让我们解决以下练习。

**提醒**

对于本书中的所有练习，你可以假设以下行：`using static System.Console;` 已添加到每个代码段的顶部。

**E3.1 你能预测以下代码的输出吗？**

```
var greet = x => WriteLine($"你好 {x}！你好吗？");
greet("Joe");
```

**E3.2 你能预测以下代码的输出吗？**

# 练习 3 的答案

以下是本章练习的参考解答集。

## E3.3 你能使用自定义委托和匿名方法编写一个与 E3.2 等效的程序吗？

以下是另一种程序实现：

```csharp
using static System.Console;
var a = "22";
var b = "28";
double c = 2.5;
CalculateDelegate calculate = delegate (string x, string y, double z)
{
    var temp1 = int.Parse(x) + int.Parse(y);
    var temp2 = temp1 * z;
    return temp2.ToString();
};
var result = calculate(a, b, c);
WriteLine($"The calculated value is: {result}");
delegate string CalculateDelegate(string x, string y, double z);
```

## E3.4 你能预测以下代码的输出吗？

```csharp
Func show = ((details) => $"{details.Item1} 现在
{details.Item2} 岁了。");
string result=show(("Kate", 25));
WriteLine(result);
```

以下是输出结果：

```
Kate is now 25 years old.
```

**作者注：** 此程序使用元组和字符串作为委托参数。如果你不熟悉元组，建议访问在线页面 [元组类型 - C# 参考 | Microsoft Learn](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/builtin-types/value-tuples)。

## E3.5 在上一章的 Ex2.5 中，你应该处理一个银行应用程序。如果客户至少有 500 美元，该应用程序会将其标记为精英客户。在实现解决方案时，你看到我注册和注销事件时没有使用 lambda 表达式。现在你了解了 lambda 表达式。你能使用 lambda 表达式重写该解决方案吗？

以下是一个示例实现，其中 `BalanceChangedEventArgs` 和 `Bank` 类没有变化。因此，为避免重复，这两个类未展示。此外，引入 lambda 后，`BalanceChecker` 类不再需要。我将之前的代码保留在注释中，以便你也能对比变化。让我们看看修改后的实现：

```csharp
using static System.Console;
Bank bank = new();
// bank.BalanceChanged += BalanceChecker.MarkElite;
EventHandler BalanceChanged= (sender, e) =>
{
    WriteLine($"Current balance is {e.CurrentBalance}");
    if (e.CurrentBalance >= 500.0m)
    {
        Write($"Currently, you are an elite customer for us.\n");
    }
};
bank.BalanceChanged +=BalanceChanged;
string input;
#region user input
try
{
    do
    {
        WriteLine("Enter amount (Type exit to quit application5):");
        input = ReadLine();
        if (input != "exit")
        {
            bank.UpdateBalance(decimal.Parse(input));
        }
    } while (input != "exit");
}
catch (Exception e)
{
    WriteLine($"Error: {e}");
}
finally
{
    // Detaching the event
    // bank.BalanceChanged -= BalanceChecker.MarkElite;
    bank.BalanceChanged -= BalanceChanged;
}
#endregion
// The BalanceChecker class is no longer needed
// class BalanceChecker
// {
//    public static void MarkElite(object? sender, BalanceChangedEventArgs e)
//    {
//        WriteLine($"Current balance is {e.CurrentBalance}");
//        if (e.CurrentBalance >= 500.0m)
//        {
//            Write($"Currently, you are an elite customer for us.\n");
//        }
//    }
// }
// There is no change in the BalanceChangedEventArgs and Bank classes.
// So, these are not shown to avoid repetitions
```

**作者注：** 你可以下载 **Ex3.5_BankingApp** 项目来执行完整的实现。

## E3.1

代码无法编译。你会看到以下错误：

```
CS8917 无法推断委托类型。
```

要修复此错误，可以将给定代码段中的**第一行**替换为以下代码行：

```csharp
var greet = (string x) => WriteLine($"Hello {x}! How are you?");
```

或者，你也可以使用下面这行代码：

```csharp
Action greet = x => WriteLine($"Hello {x}! How are you?");  // OK
```

修复代码后，如果执行程序，你将看到以下输出：

```
Hello Joe! How are you?
```

## E3.2

以下是输出结果：

```
The calculated value is 125
```

**提示：** (22 + 28) * 2.5 = 125

脚注 1   2   3   4