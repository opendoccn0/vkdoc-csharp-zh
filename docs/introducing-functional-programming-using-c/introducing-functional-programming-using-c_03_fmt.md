# 2. 理解函数

在上一章中，你快速了解了函数，并学习了纯函数与不纯函数的区别。由于函数是函数式编程的构建块，识别它们并理解其用法将使你的函数式编程之旅更加轻松。这就是为什么我们将用整章来讨论函数的不同方面。

## 函数的数学背景

数学和计算机科学是如何相互关联的？多年来，关于这一点一直存在长期的争论。牛津大学计算机科学系指出（参见 [`https://www.cs.ox.ac.uk/teaching/mcs/`](https://www.cs.ox.ac.uk/teaching/mcs/)）：

> *数学* *是计算领域的基本智力工具，但计算也日益成为数学问题解决中的一种工具。*

虽然扎实的数学基础对于计算机科学专业的学生来说并非必需，但我发现，如果你的数学基础扎实，编程中的许多计算逻辑就很容易理解。为了说明这一点，我将首先讨论函数的数学背景。稍后你将看到这如何适用于 C# 编程。

在数学中，*函数*是定义两个变量之间关系的规则或法则。简单来说，它将输入与输出关联起来。1837 年，德国数学家彼得·狄利克雷提出了现代函数概念 `y = f (x)`（读作“f of x”），并指出：

> *如果变量 y 与变量 x 的关系是：每当为 x 分配一个数值时，就存在一个规则，根据该规则可以确定 y 的唯一值，那么 y 被称为自变量 x 的函数。*

在此上下文中，你经常会看到三个术语：定义域、值域（或像集）和陪域。x 所有可能值的集合称为函数的`定义域`，`f(x)` 值的集合称为函数的`值域`。`陪域`是给定函数所有可能结果的集合。换句话说，可以输入到函数中的内容称为*定义域*，可以从函数中输出的内容称为*陪域*，而函数实际输出的内容称为函数的*值域*。有趣的是，尽管陪域可以等于函数的值域，但通常值域是陪域的子集。

**作者注** 什么是集合？它是事物的集合，例如数字。例如，偶数集合如下所示：{…,-6,-4,-2,0,2,4,6,8,..}。

想象一个函数（我们称之为 `f`）从正数映射到正数，如图 2-1 所示。

![](img/603789_1_En_2_Fig1_HTML.png)

一个图表展示了定义域、陪域和值域。定义域集合包含值 1、2、3 直至无穷大。陪域集合包含值 1、2、3、4、5、6、7、8 直至无穷大。值域集合包含值 2、4、6 直至无穷大。

图 2-1

函数映射的定义域、陪域和值域

从图 2-1 中，你可以看到以下内容：

*   *定义域集合*：{1,2, 3, 4,5,6,…}

*   *值域（或像集）集合*：{2,4,6, …}

*   *陪域集合*：{1,2,3,4,5,6, …}

请注意，函数 `f` 将 1 映射到 2，将 2 映射到 4，将 3 映射到 6，依此类推。在数学中，你可以写成 `f(1)=2`、`f(2)=4`、`f(3)=6`，等等。最重要的是，遵循此模式，你可以理解此示例表示函数 `f(x)=2x`，其中 x 是正数。

现在的问题是，你能将其与 C# 编程联系起来吗？是的，可以。例如，在此示例中，你可以对定义域和陪域都使用 `int` 类型。因此，一个函数可以将 `int` 映射到 `int`；简单来说，给定一个 `int`，它产生一个 `int`。

## 数学函数与 C# 函数

你现在应该对数学函数有了基本了解。C# 函数与它们相似吗？事实上，这些数学函数与你之前在第一章中看到的纯函数相似。在这两种情况下，给定输入，你都会得到一致的输出。

但 C# 函数通常执行关键任务并与外部世界交互。简而言之，它们可能会产生副作用。

## 在 C# 中表示函数

在 C# 中，你可以使用以下任意一种构造来表示函数：

*   方法

*   委托

*   Lambda 表达式

*   字典

在深入探讨之前，我们先快速回顾一下它们。如果你已经熟悉这些概念，可以直接跳到下一节；否则，请继续阅读以快速了解。

为了比较不同的表示方式，我将编写一些简单的程序来计算函数 `f(x)=2x`。为简单起见，我们考虑一个包含数字 1 到 5 的定义域集合。

### 使用静态方法

通常，方法是一个包含若干语句的代码块（这里不讨论空方法）。这些语句组合在一起完成特定任务。与 C/C++ 不同，它们不能独立存在。遵循面向对象编程风格，它们通常属于某个类，我们称之为**方法**。在第 1 章中，你已经看到它们本质上就是函数。

你注意到 `System.Math` 类了吗？它包含常见数学函数的方法。进一步研究你会发现，`Math` 是一个包含许多静态方法的 `static` 类。这为你如何以函数式风格组织纯函数提供了线索。在演示 1 中，我也会使用静态方法（也称为静态函数）。

#### 演示 1

如果你是一名面向对象程序员，下面程序中使用的方法会令你感到熟悉。这里我调用 `DisplayNumbers` 方法来打印一个整数列表，并调用 `MultiplyEachElementByTwo` 方法将列表中的每个元素乘以 2。我使用 `foreach` 循环来打印这些元素。以下是完整的程序：

```csharp
using static System.Console;
WriteLine("Evaluating the function: f(x)= 2x.");
List domainSet = new() { 1, 2, 3, 4, 5 };
Write("Domain: [");
Helper.DisplayNumbers(domainSet);
Write("]");
WriteLine();
List rangeSet = Helper.MultiplyEachElementByTwo(domainSet);
Write("Range: [");
Helper.DisplayNumbers(rangeSet);
WriteLine("]");
static class Helper
{
    public static void DisplayNumbers(List numberList)
    {
        foreach (int i in numberList)
        {
            Write(i + "\t");
        }
    }
    public static List MultiplyEachElementByTwo(List
        numberList)
    {
        List temp=new();
        foreach (int i in numberList)
        {
            temp.Add(i*2);
        }
        return temp;
    }
}
```

#### 输出

这段代码产生以下输出：

```
Evaluating f(x)= 2x.
Domain: [1      2       3       4       5       ]
Range: [2       4       6       8       10      ]
```

#### 简化代码

这个程序很容易理解。遵循函数式编程，你可以重构程序使其更简洁。以下是一个示例（请注意加粗的重要变化）：

```csharp
using static System.Console;
WriteLine("Evaluating the function: f(x)= 2x");
List domainSet = Enumerable.Range(1, 5).ToList();
Write("Domain:[ ");
domainSet.ForEach(x => Write(x + "\t"));
Write("]");
WriteLine();
Write("\nRange:[ ");
domainSet.ForEach(x => Write(x * 2 + "\t"));
Write("]\n");
```

你可以看到这个程序做了以下改动：

*   我使用了内置的 `Range` 函数来生成一个数字列表。

*   我使用 `ForEach` 函数替换了 `foreach` 循环。

为了使用 `Range` 函数，我需要传入起始数字和数字的个数（这里是 5）。由于 `Range` 函数在 C# 中返回一个 `IEnumerable<Int32>`，我使用了 `ToList()` 函数将结果转换为列表。这是因为我想使用 `List<T>` 类中可用的 `ForEach` 函数。然后我用 `ForEach` 函数替换了 `foreach` 循环。这是一个扩展方法，你会发现它很有用。稍后你将了解到，扩展方法可以帮助你使用方法链来组合函数，这能提高代码的可读性并且非常有用。在第 4 章讨论方法链和管道时，你会看到关于这个主题的详细讨论。

#### 问答环节

**2.1 我看到你用** `ForEach` **函数替换了** `foreach` **循环。你认为** `ForEach` **比** `foreach` **更好吗？**

不。实际上，`foreach` 可能比 `ForEach` 更具可读性。但我发现 `ForEach` 在某些场景下很有帮助。

首先，你可以减少代码长度。你在上一个程序中使用它时已经看到了一个例子。

其次，一旦你开始使用方法链来组合函数，你会发现它在长链的末尾更具可读性。事实上，在并行编程的情况下，你可能会注意到类似的编码风格。例如，请看以下代码片段：

# 使用委托和 Lambda 表达式

我们能否使用委托编写一个等效的程序？当然可以。事实上，委托和 lambda 表达式在函数式编程中对你的帮助最大。让我们来讨论它们。

## 快速回顾

你还记得内置委托 `Func` 和 `Action` 是如何工作的吗？`Func` 有零个或多个输入参数和一个输出参数。尖括号 `<>` 中的最后一个参数被视为返回类型，其余参数被视为输入参数类型。例如，`Func<int, int>` 表示这个委托封装了一个方法，该方法接受一个 `int` 类型的输入参数并返回一个 `int` 类型的值。因此，你可以将任何接受一个 `int` 类型输入参数并返回一个 `int` 类型值的函数赋值给这个委托实例。

> `Action` 与 `Func` 类似，区别在于它不返回值。换句话说，`Action` 委托可用于具有 `void` 返回类型的方法。

让我们再次使用委托来计算函数 `f(x)=2x`。这个函数接受一个输入并将其放大两倍。因此，在返回计算结果时，我可以编写以下代码：

```
Func multiplyByTwo = x =>
{
    return x * 2;
};
```

如果你熟悉 lambda 表达式，你会看到这里我使用了语句 lambda。**语句 lambda** 的主体是一个语句块。而**表达式 lambda** 的主体是一个表达式，它非常简洁。在 C# 函数式编程中，你会大量使用表达式 lambda。使用表达式 lambda，我们可以编写下面的一行代码：

```
Func multiplyByTwo = x => x * 2;
```

但如果你使用 `Action` 委托，你会编写类似下面的代码（因为在这种情况下，你处理的是一个接受输入但不返回任何内容的函数）：

```
public static Action multiplyByTwo = x =>
{
    x *= 2;
    Write(x + "\t");
};
```

或者，你可以编写类似下面的代码：

```
Action multiplyByTwo =  x => Write(x * 2 );
```

**注意**
通过在文件顶部使用 `using static System.Console;` 这一行，我可以在相应位置使用 `Write` 代替 `Console.Write`。

这两个代码片段都表明，`multiplyByTwo` 代表了一个功能：你传入一个 `int`，然后将这个输入乘以 2，得到另一个 `int`。

## 演示 2

你看到我使用了 `ForEach` 函数，但你是否注意到它的签名？如下所示：

```
public void ForEach(Action action);
```

你可以看到，`ForEach` 要求你传入一个泛型 `Action` 委托的实例。这就是为什么在下面的代码中，我使用了 `Action<int>` 委托，而不是 `Func<int>` 委托。以下是完整的程序：

```
using static System.Console;
WriteLine("使用委托计算 f(x)= 2x。");
List domainSet = new() { 1, 2, 3, 4, 5 };
Action displayNumbers = x => Write(x + "\t");
Write("定义域: [");
// 将委托作为函数参数传递
domainSet.ForEach(displayNumbers);
Write("]");
WriteLine();
Action multiplyByTwo = x => Write(x * 2 + "\t");
Write("值域: [");
// 将委托作为函数参数传递
domainSet.ForEach(multiplyByTwo);
WriteLine("]");
```

## 输出

这段代码产生以下输出。除了第一行说明你现在正在使用委托之外，其余内容相同。

```
Evaluating f(x)= 2x using delegates.
Domain: [1      2       3       4       5       ]
Range: [2       4       6       8       10      ]
```

**注意**
你刚刚开始学习函数式编程。这些简单的程序专注于我们讨论的主题的关键方面。稍后你会看到，为了编写更好的程序，我们将数据与执行实际计算的函数分离开来。

## 附加说明

请注意程序中的以下几行：

```
Action displayNumbers = x => Write(x + "\t");
// 将委托作为函数参数传递
domainSet.ForEach(displayNumbers);
```

在这个例子中，我仅使用 lambda 表达式也能产生相同的输出。我在这里没有展示，因为你在演示 1 中已经看到了这种用法，它使用了下面这行代码：

```
domainSet.ForEach(x => Write(x + "\t"));
```

# 使用字典

字典是一种常见的数据结构。微软官方文档（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-7.0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2%253Fview%253Dnet-7.0)）指出：

> `Dictionary<TKey,TValue>` 泛型类提供了一组键到一组值的映射。字典中的每个添加项都由一个值及其关联的键组成。

字典是键值对的集合。但我们可以用它们来表示函数。例如，将键视为定义域中的一个元素，将对应的值视为值域（或陪域）。这样，它的作用就像一个函数；事实上，它是这个函数的直接表示，其中不涉及任何计算。因此，使用字典，你可以表示任意函数。例如，考虑一个函数 **f**，其中 `f(1)=1`，`f(2)=50`，`f(3)=42`，`f(4)=25`，以此类推。

## 演示 3

我们一直在讨论函数 `f(x)=2x`。让我们继续为相同的定义域集合（数字 1 到 5）表示这个函数。请考虑以下代码：

```
using static System.Console;
WriteLine("使用任意函数进行实验。");
Dictionary multiplyByTwo = new()
{
    {1,2 },
    {2,4 },
    {3,6 },
    {4,8 },
    {5,10 }
};
for (int i = 1; i <= multiplyByTwo.Count; i++)
{
    WriteLine($"f({i})={multiplyByTwo[i]}");
}
```

## 输出

这段代码产生以下输出：

```
Experimenting with an arbitrary function.
f(1)=2
f(2)=4
f(3)=6
f(4)=8
f(5)=10
```

## 问答环节

**2.3 ForEach 函数仅在 `List<T>` 类中定义。你之前说过，我们可以定义一个扩展方法来为其他数据结构提供类似的支持。你能展示一个遍历字典元素的例子吗？**

是的，`List<T>` 类有 `ForEach` 函数，但其他数据结构没有类似的支持。使用扩展方法，你也可以为其他序列引入类似的支持。下面的演示将向你展示如何操作。

## 演示 4

以下程序产生与演示 3 相同的输出：

```
WriteLine("\nUsing Parallel.ForEach");
Parallel.ForEach(domainSet, x => Write(x + "\t"));
```

或者看下面的代码：

```
WriteLine("\nOdd numbers in the list are as follows:");
domainSet.Where(i => i % 2 != 0)
    .ToList()
    .AsParallel()
    .ForAll(x => Write(x + "\t"));
```

**2.2 ForEach 函数仅在 `List<T>` 类中定义。其他数据结构没有类似的支持。因此，它的使用似乎有限。这是正确的吗？**

你也可以定义扩展方法来为其他数据结构提供类似的支持。我将在演示 4 中展示一个示例，其中我以类似方式遍历字典元素。

```
using static System.Console;
using Extensions;
WriteLine("使用任意函数进行实验！");
Dictionary multiplyByTwo = new()
{
{1,2 },
{2,4 },
{3,6 },
{4,8 },
{5,10 }
};
multiplyByTwo.ForEach(x =>
WriteLine($"f({x.Key})={x.Value}"));
namespace Extensions
{
public static class Extensions
{
public static void ForEach(this IEnumerable
sequence, Action action)
{
if (action != null)
{
foreach (T item in sequence)
{
action(item);
}
}
}
}
}
```

## 内置委托的重要性

你已经看到，C# 函数可以有多种表示形式，但在函数式编程世界中，你会注意到大多数地方都使用委托和 lambda 表达式。一旦你理解了它们的用法，你的函数式编程之旅将会变得轻松。

*   你可以在程序中使用自定义委托。但微软建议你使用内置委托，例如 `Func` 或 `Action`，而不是自定义委托。这些是泛型委托，并且有许多重载版本。例如，在撰写本文时，`Func` 委托有 17 个重载版本。它们可以接受 0 到 16 个输入参数，但始终有一个返回类型。如下所示：

    ```
    Func
    Func
    Func
    Func
    ......
    Func
    ```

*   `Action` 委托可用于那些可以接受参数但返回类型为 `void` 的方法。这意味着什么？返回类型为 `void` 的方法通常会产生副作用。第 1 章告诉你，函数式程序员会尽可能避免副作用。因此，你通常会优先选择 `Func` 委托而不是 `Action` 委托。

*   这些内置委托足以满足你的大部分需求。这就是为什么理解它们能让你的函数式编程之旅变得轻松。在本书中，你还会看到我大量使用内置委托 `Func` 和 `Action`。

## 高阶函数

在上一章中，我根据纯度对函数进行了分类，你了解了纯函数和不纯函数。在函数式编程中，你还会看到诸如*一阶函数*和*高阶函数*之类的术语。

将函数视为一等公民带来了许多好处。高阶函数就是其中之一。高阶函数是具有以下任一特征的函数：

*   它接受一个或多个函数作为输入。

*   它返回一个函数作为输出。

*   它可以同时做到以上两点。

你可以使用不同的 C# 构造来创建高阶函数。让我们看一些例子。

注意

你知道，如果一种语言支持一等函数，你可以将函数作为参数传递给另一个函数，或者将其用作返回类型。因此，如果你使用一种将函数视为一等公民的编程语言，就可以构造高阶函数。

### 自定义高阶函数

让我们尝试一些自定义的高阶函数。以下代码展示了 `ShowSquare` 函数接受两个参数。你可以看到其中一个参数是 `Func<int, int>` 类型。因此，`ShowSquare` 是一个高阶函数。

```
static void ShowSquare(Func func, int a)
{
int result = func(a);
WriteLine($"Square of {a} is: {result}");
}
```

要调用这个函数，我可以在客户端代码中使用以下几行：

```
int a = 10; ;
Func squareFunction = x => x * x;
ShowSquare(squareFunction, a);
```

请注意，在调用 `ShowSquare` 函数时，我将委托实例 `squareFunction` 传递给了它。

在演示 5 中，我将使用另一个函数。如下所示：

```
static Func MakeSquare()
{
Func squareFunction = x => x * x;
return squareFunction;
}
```

你可以看到 `MakeSquare` 函数不接受任何参数，但返回一个 `Func<int, int>` 类型。因此，它是高阶函数的另一个例子。

#### 演示 5

你看到了两个高阶函数。以下是一个使用它们的完整程序：

```
using static System.Console;
WriteLine("Example of HOFs using Func delegate.");
int a = 10; ;
Func squareFunction = x => x * x;
ShowSquare(squareFunction, a);
int result = MakeSquare()(a+2);
WriteLine($"The square of {a+2} is: {result}");
static void ShowSquare(Func func, int a)
{
int result = func(a);
WriteLine($"The square of {a} is: {result}");
}
static Func MakeSquare()
{
Func squareFunction = x => x * x;
return squareFunction;
}
```

#### 输出

该程序将产生以下输出：

```
Example of HOFs using Func delegate.
The square of 10 is: 100
The square of 12 is: 144
```

#### 附加说明

再次提醒你，通过使用 lambda 表达式，你可以让代码更简洁。例如，在 `MakeSquare` 函数内部，你可以用 `return x => x * x;` 替换以下几行，以获得相同的输出：

```
Func squareFunction = x => x * x;
return squareFunction;
```

你可能还会注意到，`Func<int, int> squareFunction = x => x * x;` 这一行可以替换为以下行（使用**局部函数**）：

`static int squareFunction(int x) => x * x;`

### 内置高阶函数

现在让我们来看一个内置的高阶函数。LINQ 是 C# 的重要组成部分，并且本质上是函数式的。LINQ 用户可以轻松找到许多高阶函数。

#### 演示 6

考虑以下程序：

```
using static System.Console;
var numbers = Enumerable.Range(1, 10);
WriteLine("Even numbers in the list are as follows:");
numbers.Where(i => i % 2 == 0)
.ToList()
.ForEach(x => Write(x + "\t"));
```

#### 输出

很容易理解，这个程序从给定的列表中找出偶数。以下是输出：

```
Even numbers in the list are as follows:
2       4       6       8       10
```

#### 分析

请参见演示 6 中 `Where` 函数的存在。让我们研究一下这个函数签名，如下所示：

```
public static IEnumerable Where(
this IEnumerable source,
Func predicate
);
```

你可以看到这是一个扩展方法，它接受一个函数类型（`Func<TSource, bool>`）作为参数。因此，它是一个高阶函数。

## 一阶函数

不是高阶函数的函数被称为*一阶函数*。例如，一个接受内置数据类型（如 `int`）并返回 `int` 的函数就是一阶函数的一个例子。

## 重构不纯函数

你已经看到了函数的不同形式，并且知道函数式编程喜欢纯函数，避免不纯函数。因此，让我们讨论另一个重要方面：当你需要将不纯函数重构为纯函数时。在接下来的部分中，我将向你展示一个简单的重构机制。

### 包含不纯性的程序

以下程序使用了一个包含一个构造函数和一个函数的 `Transformer` 类。首先，我们将尝试分析这个函数是否不纯。如果你发现它是一个不纯函数，你的目标将是重构这个程序，并将不纯函数转换为纯函数。以下是该程序中的要点：

*   `Transformer` 类有一个名为 `MultiplyBy` 的实例方法（也称为函数）。你可以在调用此方法时传递一个数字来获取一个新数字。

*   这个新数字是基于一个乘法运算计算得出的，在该运算中，你将输入与一个乘数相乘。

*   当你创建这个类的实例时，你传递一个 `double` 类型，它将在此程序中充当乘数。

#### 演示 7

以下是完整的程序：

```
# 函数式编程入门

## 代码示例

```csharp
using static System.Console;
Transformer transformer = new(2);
var result = transformer.MultiplyBy(5.5);
WriteLine($"Result: {result}");
class Transformer
{
    double multiplier;
    public Transformer(double multiplier)
    {
        this.multiplier = multiplier;
    }
    public double MultiplyBy(double input)
    {
        return input * multiplier;
    }
}
```

## 输出

该程序产生以下输出，很容易理解：

```
Result: 11
```

现在你能告诉我，这个函数是纯函数吗？你可能觉得只要乘数相同，`transformer.MultiplyBy(5.5)` 就会产生相同的输出。但请注意，如果你用不同的乘数实例化一个 `Transformer` 对象，这个函数可能会产生不同的结果。函数式编程程序员可以立即发现这一点。他们会立刻告诉你，由于你正在操作状态（本例中的 `multiplier`），这个函数是不纯的。

现在的问题是，你能让这个函数变得纯吗？让我们来探究一下。

### 去除杂质

作为迈向函数式编程的第一步，我将把 `MultipleBy` 函数设为静态。这次我们还将删除实例状态，因为纯函数不会对其操作。

C# 内置的 `System.Math` 类包含许多纯函数。遵循这个类的模式，我们也可以将 `Transformer` 类设为 `static`。但你可能注意到，在我们的案例中，将类设为 `static` 是可选的。这是因为纯函数的判断标准如下：

*   纯函数不会改变函数外部的任何数据。
*   它没有副作用。

由于 `MultiplyBy` 函数是静态的，你可以在没有 `Transformer` 实例的情况下调用它。在调用此函数时，你需要同时传入输入值和乘数。

## 演示 8

以下程序为你展示了示例程序：

```csharp
using static System.Console;
var result = Transformer.MultiplyBy(5.5, 2);
WriteLine($"Result: {result}");
static class Transformer
{
    public static double MultiplyBy(
        double input, double multiplier)
    {
        return input * multiplier;
    }
}
```

## 输出

你可以看到，这个重构后的版本也产生了相同的输出。

```
Result: 11
```

## 附加说明

我演示了一个简单的例子；你可能还看不出重构代码的即时好处。随着你对函数式编程的深入学习，你会发现这种重构机制对其他复杂程序也很有用。

## 问答环节

**2.4 你在本章的所有演示中都使用了 `using static System.Console;` 这一行代码。这有什么原因吗？**

C# 6 引入了这个特性。该语句允许你导入一个类型的所有静态成员。因此，你可以编写更简洁的代码，而无需进一步限定。函数式编程喜欢纯函数，因为你可以独立地对它们进行推理和测试。这也是 C# 中的函数式库主要包含静态函数（即方法）的主要原因之一。因此，当你使用函数式库并编写更简洁的代码时，`using static` 语句非常有用。

**作者注** `using static` 语句在扩展方法上的运作方式略有不同。如果你感兴趣，可以在此处了解更多信息：[`https://learn.microsoft.com/en-us/xamarin/cross-platform/platform/csharp-six`](https://learn.microsoft.com/en-us/xamarin/cross-platform/platform/csharp-six)。

**2.5 使用这样的语句是否会污染命名空间？**

好问题。是的，过度使用此类语句肯定会导致命名空间污染，但在我看来，合理使用它们是有益的。整洁的代码不仅对你有帮助，对他人也有帮助。

我们在本章中介绍了函数的许多重要方面。你可以完成以下练习，然后进入下一章。

## 练习

**E2.1** 你能编写一个使用高阶函数（HOF）的程序，该函数具有以下类型的参数吗？

```
Action
```

**E2.2** 以下函数是 HOF 吗？如果是，你能编写一个使用它的示例程序吗？

```csharp
static Action GetTotalMaker()
{
    Action total =
        (x, y) => WriteLine($"{x}+{y}={x + y}");
    return total;
}
```

**E2.3** 你能预测以下代码的输出吗？

```csharp
using static System.Console;
var numbers = Enumerable.Range(10, 7).ToList();
Func isEven = x => x % 2 == 0;
numbers.Where(isEven)
    .ToList()
    .ForEach(x => WriteLine(x));
```

**E2.4** 在练习 2.3 中，给定一个数字列表，你检索出了偶数。换句话说，你挑选了一个能被 2 整除的数字列表。在此上下文中，你能展示如何使用 HOF 来查找能被你选择的任意数字（例如 2、3 或 5）整除的数字列表吗？

**E2.5** 识别以下程序中的一阶函数和高阶函数。你能预测输出吗？

```csharp
using static System.Console;
WriteLine("Exercise 2.5");
Func triple = x => x * 3;
Action, int> tripleMaker = ( Func f, int
x ) =>
{
    WriteLine($"Triple of {x} is: {f(x)} ");
};
tripleMaker(triple,10);
```

**E2.6** 识别以下程序中的一阶函数和高阶函数。你能预测输出吗？

```csharp
using static System.Console;
WriteLine("Exercise 2.6");
Action add =
    (x, y) => WriteLine($"{x} + {y} = {x + y}");
Func> makeTotal = () =>
{
    WriteLine("The makeTotal function is called.");
    return add;
};
makeTotal()(10, 15);
```

## 总结

函数是函数式编程的构建块。本章对它们进行了详细讨论。具体来说，涵盖了以下主题：

*   数学函数与 C# 函数有何关联？
*   如何在 C# 中表示函数？
*   什么是一阶函数？
*   什么是高阶函数？
*   如何在 C# 中表示 HOF？
*   如何在 C# 中使用局部函数？
*   如何将不纯函数重构为纯函数？

## 练习解答

以下是解答。

### E2.1

这是一个示例程序：

```csharp
using static System.Console;
WriteLine("Using a HOF that has an Action parameter.");
int a = 10, b = 5;
Action add= (x, y) => WriteLine($"{x}+{y}={x + y}");
DisplayTotal(add,a,b);
static void DisplayTotal(Action del, int a,int b)
{
    del(a,b);
}
```

它产生以下输出：

```
Using a HOF that has an Action parameter.
10+5=15
```

### E2.2

是的。这是一个示例程序：

```csharp
using static System.Console;
WriteLine("Using a HOF that returns an Action ");
int a = 20, b = 7;
Action result = GetTotalMaker();
result(a,b);
static Action GetTotalMaker()
{
    Action total =
        (x, y) => WriteLine($"{x}+{y}= {x + y}");
    return total;
}
```

它产生以下输出：

```
Using a HOF that returns an Action
20+7= 27
```

**作者注** 你可以将程序编写成更简短的形式，如下所示（注意关键变化以粗体显示）：
```

```
using static System.Console;
WriteLine("Example 2.2: Using a HOF that has the return type Action ");
int a = 20, b = 7;
GetTotalMaker()(a,b);
static Action GetTotalMaker()
{
    return (x, y) => WriteLine($"{x}+{y}= {x + y}");
}
```

### E2.3

该程序选取 10 到 17 之间的偶数：

```
```

### E2.4

这是一个使用 HOF 展示 2、3 和 5 的倍数（介于 10 和 17 之间）的示例程序：

```
using static System.Console;
var numbers = Enumerable.Range(10, 7).ToList();
Func isMod(int n) => x => x % n == 0;
WriteLine("Multipliers of 2(Even Numbers):");
numbers.Where(isMod(2))
    .ToList()
    .ForEach(WriteLine);
WriteLine("Multipliers of 3:");
numbers.Where(isMod(3))
    .ToList()
    .ForEach(WriteLine);
WriteLine("Multipliers of 5:");
numbers.Where(isMod(5))
    .ToList()
    .ForEach(WriteLine);
```

以下是程序的输出：

```
Multipliers of 2(Even Numbers):

Multipliers of 3:

Multipliers of 5:

```

### E2.5

在这个程序中，`triple` 是一个 `Func<int, int>` 类型的变量。它持有一个一阶函数，该函数由 lambda 表达式 `x => x * 3;` 表示。类似地，`tripleMaker` 变量持有 HOF，由另一个 lambda 表达式表示。这个 HOF 接受一阶函数 `triple`。以下是程序的输出：

```
Exercise 2.5
Triple of 10 is: 30
```

### E2.6

在这个程序中，`add` 变量充当一阶函数。类似地，`makeTotal` 是接受一阶函数 `add` 的 HOF。以下是程序的输出：

```
Exercise 2.6
The makeTotal function is called.
10 + 15 = 25
```

**附加说明**

你可能注意到，在这个程序中，以下代码行：

```
makeTotal()(10, 15);
```

是以下代码行的简化形式：

```
Action action = makeTotal();
action(10, 15);
```