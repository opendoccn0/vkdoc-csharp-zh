# 5. 使用柯里化组合函数

在上一章中，你学习了如何使用管道进行函数组合。你也回顾了如何使用高阶函数进行函数组合。现在，我将向你展示另一种技术，称为*柯里化*，这在面向对象开发中并不常见。不过，它在函数式编程中很常见。如果你是第一次学习柯里化，可能会觉得难以理解。但一旦你掌握了基本概念，你就会觉得这些努力是值得的。与之前的章节一样，本章的目标是通过易于理解的示例来简化这个概念。

## 柯里化概述

假设你有一个包含`n`（其中`n`>1）个参数的函数。要以传统方式调用此函数，你必须提供相应的`n`个参数。没有这`n`个参数，你就无法调用该函数。但柯里化为你提供了一些灵活性。它允许你用一个参数调用此函数，并返回一个等待剩余参数的函数。然后你继续这个过程，直到传递完所有参数。

注意

维基百科（参见[`https://en.wikipedia.org/wiki/Currying`](https://en.wikipedia.org/wiki/Currying)）对此进行了很好的描述：“在数学和计算机科学中，柯里化是一种将接受多个参数的函数求值转换为一系列每个函数只接受一个参数的函数求值的技术。”

在上一章中，为了向你展示函数链式调用的重要性，我从一个没有使用链式调用的程序开始。本章我将采用相同的方法。在我进一步介绍柯里化之前，我将向你展示一个未使用柯里化的示例程序。然后我们将分析该程序，并向你展示另一个使用了柯里化概念的版本。

### 未使用柯里化的程序

在接下来的程序中，有一个接受两个参数的函数。当你调用该函数时，你需要传递所有必需的参数。否则，你无法继续。面向对象开发者已经熟悉这种编码方式。如前所述，该程序未使用柯里化概念。

#### 演示 1

以下是未使用柯里化的完整程序：

```
using static System.Console;
WriteLine("分析一个非柯里化函数。");
int a = 10, b = 2;
int result = new Sample().AddTwoNumbers(a,b);
WriteLine($"{a}+{b} 等于 {result}");
class Sample
{
    public Func<int, int, int> AddTwoNumbers =
        (int first, int second) => first + second;
}
```

#### 输出

这个程序很简单，它产生以下输出：

```
分析一个非柯里化函数。
10+2 等于 12
```

#### 分析

如前所述，在此程序中，调用`AddTwoNumbers`函数时必须传递所需数量的参数。例如，如果你不提供两个整数参数，而是使用以下代码：

```
int result = new Sample().AddTwoNumbers(a);
```

你将收到以下编译时错误：

```
错误 CS7036 未提供与'Func'的必需形参'arg2'对应的实参
```

现在的问题是，这种方法有什么问题？答案很明显：在调用函数之前，两个参数都必须准备好（或可用）。这就是柯里化可以帮助你的地方。让我们看看下一个程序。

### 使用柯里化概念

以下程序是前一个程序的另一个版本。这次我使用了柯里化的概念。在这个程序中，我使用了一个名为 `Curry` 的扩展方法，该方法在以下命名空间中定义如下：

```
namespace CustomLibrary
{
    public static class CurryExtensions
    {
        public static Func<Func<int, int>, int> Curry(this
            Func<int, int, int> f)
        {
            return x => y => f(x, y);
        }
    }
}
```

`注意点`

我可能不需要提醒你，你也可以使用表达式主体语法。例如，`Curry` 函数可以定义如下：

```
public static Func<Func<int, int>, int> Curry (this Func<int, int, int> f) =>
    x => y => f(x, y);
```

因此，如果你愿意，可以遵循类似的编码风格。在本书中，我向你展示了这两种方法。

引入这个扩展方法后，我可以使用另外两种方式来调用 `AddTwoNumbers` 函数。

`新方法 1：`

```
int total = new Sample().AddTwoNumbers.Curry()(a)(b);
WriteLine($"{a}+{b} is {total}");
```

`新方法 2：`

```
var afterFirstNumber = new Sample().AddTwoNumbers.Curry()(a);
int afterSecondNumber = afterFirstNumber(b);
WriteLine($"{a}+{b} is {afterSecondNumber}");
```

在每种方法中，我都分别传递了函数参数 `a` 和 `b`。请注意，在第一种方法中，你在括号 `()` 内分别传递参数。但在第二种方法中，你用一个参数调用函数。然后函数等待你接下来传递的第二个参数。在我们讨论这种方法的优势之前，先来看一下完整的程序及其对应的输出。

`注意`

你不需要重复调用 `Curry()` 函数。一旦执行完毕，你可以继续进行柯里化。

#### 演示 2

以下是完整的程序。我保留了注释以帮助你理解。请注意以粗体显示的重要更改。

```
using CustomLibrary;
using static System.Console;
WriteLine("应用柯里化概念。");
int a = 10, b = 2;
// 常规方法
int result = new Sample().AddTwoNumbers(a, b);
// var result1 = new Sample().AddTwoNumbers(a); // 错误 CS7036
WriteLine($"{a}+{b} 等于 {result}");
// 新方法-1
int total = new Sample().AddTwoNumbers.Curry()(a)(b);
WriteLine($"{a}+{b} 等于 {total}");
// 新方法-2
var afterFirstNumber = new Sample().AddTwoNumbers.Curry()(a);
int afterSecondNumber = afterFirstNumber(b);
WriteLine($"{a}+{b} 等于 {afterSecondNumber}");
class Sample
{
    public Func<int, int, int> AddTwoNumbers =
        (int first, int second) => first + second;
}
namespace CustomLibrary
{
    public static class CurryExtensions
    {
        public static Func<Func<int, int>, int> Curry(this
            Func<int, int, int> f)
        {
            return x => y => f(x, y);
        }
    }
}
```

#### 输出

每种调用 `AddTwoNumbers` 函数的方法都会产生相同的输出。

```
分析柯里化函数。
10+2 等于 12
10+2 等于 12
10+2 等于 12
```

#### 分析

请注意关于上述程序的以下几点：

*   **当考虑更多参数时，你可以扩展此概念**。例如，如果 `Sample` 类中有以下函数：

    ```
    public Func<int, int, int, int> AddThreeNumbers =
        (int x, int y, int z) => x + y + z;
    ```

    你可以创建一个新的扩展方法，如下所示：

    ```
    public static Func<Func<int, int, int>, int>>
        Curry(this Func<int, int, int, int> f)
    {
        return x => y => z => f(x, y, z);
    }
    ```

    然后你可以按如下方式对三个整数求和：

    ```
    var after1stNumber = new Sample().AddThreeNumbers.Curry()(10);
    var after2ndNumber = after1stNumber(20);
    var after3rdNumber = after2ndNumber(30);
    WriteLine($"10+20+30 等于 {after3rdNumber}");
    ```

*   **你可以看到，当调用柯里化函数时，你不需要同时传递所有参数**。相反，你可以等待，执行一些有意义的操作，然后继续执行函数。

*   我在以下语句中使用了隐式类型 `var`：

```
var afterFirstNumber = new Sample().AddTwoNumbers(a);
```

你知道，你可以使用显式类型 `Func<int, int>` 来代替 `var` 关键字，并将上一行代码替换为以下行：

*   你可能注意到，你也可以用括号分隔参数来传递它们。以下代码片段展示了其工作原理：

    ```
    var finalResult = new Sample().AddThreeNumbers.Curry()(10)(20)(30);
    WriteLine($"10+20+30 等于 {finalResult}");
    ```

```
Func<int, int> afterFirstNumber = new Sample().AddTwoNumbers(a);
```

## 问答环节

**5.1 我理解使用柯里化时不需要提供所有参数来调用函数。但是，当你不提供所有参数时，你会延迟整个函数的执行时间。为什么我要接受这种延迟？**

在某些应用程序中，你可能会遇到一个函数需要一些特殊的参数，这些参数将基于其他因素构建。因此，在这些特殊参数准备好之前，你无法调用该函数。也有可能你在等待第三方调用来获取一些参数。如果遵循传统方法，你必须等待。但如前所述，柯里化在这种情况下对你有所帮助。应用柯里化技术，你可以不必等待所有这些参数，而是用可用的参数调用函数，然后等待剩余参数来完成函数调用。

你可能还会注意到，如果一个函数需要多个参数，你可以隐藏这个函数的复杂性。例如，通过应用柯里化机制，你会得到一个简化的函数，在其中你可以传递更少的参数。

**5.2 我相信在演示 2（或演示 3）中使用泛型方法可以提供更大的灵活性。这是正确的吗？**

是的，你进步很快。泛型是高级概念。在我的示例中，我的扩展方法（`Curry`）很简单，所以我没有让代码复杂化。但正如我所说，使用泛型可以提供更大的灵活性，因为要相加两个非整数（例如 10.5 和 4.5），你不能使用以下 `Curry` 函数：

```
public static Func<Func<int, int>, int> Curry(this
Func<int, int, int> f)
{
return x => y => f(x, y);
}
```

你不能这样做，因为它们是浮点数。

为了克服这个问题，你可以使用以下方法，该方法对整数和非整数都适用。

```
public static Func<Func<T, T>, T> GenericCurry<T>(this
Func<T, T, T> f)
{
return x => y => f(x, y);
}
```

事实上，我稍后会向你展示第三方库 Curryfy 的使用。这个库包含许多泛型扩展方法，可以帮助你应用柯里化的概念。

**5.3 你已经展示了，如果一个函数有三个参数，我可以通过应用柯里化的概念一次传递一个参数。但是有没有办法改变参数的数量？换句话说，我可以不在第一阶段一次传递一个参数，而是在第一阶段传递两个参数（用逗号分隔），然后在下一阶段传递剩余的参数吗？**

你实际上是在问部分应用的概念，我没有讨论过。本章的目标是使用柯里化分析函数组合。但是，如果你理解了演示 2 和相应的分析部分，你可以很容易地使用扩展方法编写这样的程序。为了详细说明这一点，我提供了以下程序，其中向你展示了三种可能的案例研究：

*   **案例 1：** 在三个不同阶段逐个传递参数

*   **案例 2：** 在第一阶段传递两个参数，然后在下一阶段传递一个参数

*   **案例 3：** 在第一阶段传递一个参数，然后在下一阶段传递两个参数

请参考以下程序的注释以便于理解。

## 演示 3

以下是完整程序：

```
using CustomLibrary;
using static System.Console;
WriteLine("应用柯里化和部分应用的概念");
int a = 10, b = 20, c = 30;
// 情况 1：逐个添加参数
var after1stNumber = new Sample().AddThreeNumbers.Curry()(a);
var after2ndNumber = after1stNumber(b);
var after3rdNumber = after2ndNumber(c);
WriteLine($"a+b+c 的结果是 {after3rdNumber}");
// 情况 2：先传递一个参数，再传递两个参数（用逗号分隔）
var afterA = new Sample().AddThreeNumbers.UsePartial()(a);
var afterBandC = afterA(b, c);
WriteLine($"a+b+c 的结果是 {afterBandC}");
// 情况 3：先传递两个参数，再传递一个参数（用逗号分隔）
var afterAandB = new Sample().AddThreeNumbers.UsePartial2()(a, b);
var afterC = afterAandB(c);
WriteLine($"a+b+c 的结果是 {afterC}");
class Sample
{
public Func AddThreeNumbers =
(int x, int y, int z) => x + y + z;
}
namespace CustomLibrary
{
public static class CurryExtensions
{
public static Func>>
Curry(this Func f)
{
return x => y => z => f(x, y, z);
}
public static Func>
UsePartial(this Func f)
{
return x => (y, z) => x + y + z;
}
public static Func>
UsePartial2(this Func f)
{
return (x, y) => z => x + y + z;
}
}
}
```

## 输出

以下是程序的输出结果。该程序的输出完全相同，这证实了你可以选择最适合自己需求的方法。

```
应用柯里化和部分应用的概念
a+b+c 的结果是 60
a+b+c 的结果是 60
a+b+c 的结果是 60
```

注意

稍后我还会使用 Curryfy 库来演示柯里化。这是一个外部库，包含内置函数，可用于构建支持柯里化和部分应用概念的应用程序。该库的当前维护者是 Leandro Vieira。在此我要感谢他，他审阅了本书的多个章节。同时，我也感谢他允许我在本书中使用他的库。你可以通过 [`https://github.com/leandromoh/Curryfy`](https://github.com/leandromoh/Curryfy) 了解更多关于该库的信息。

柯里化是一种函数式编程技术。演示 2 和演示 3 针对简单场景讨论了这项技术。接下来，让我们讨论一个复杂问题，它能帮助你更好地理解柯里化的重要性。在此之前，我想先谈谈外部库的使用。

## 使用外部 NuGet 包

在本书中，你已经看到我使用了 `System.Linq` 和 `System.Collections.Immutable`。它们提供了编写函数式风格代码的内置支持。但你知道，C# 主要是一种面向对象的编程语言。因此，从函数式程序员的角度来看，在提供特定功能支持方面仍有很大差距需要填补。这就是许多独立开发者编写库的原因。

例如，考虑演示 3，你看到我在 `CustomLibrary` 命名空间内使用了三个扩展方法。你明白我需要这些扩展方法来实现柯里化机制。以相同方式在 `CustomLibrary` 中添加函数，并在一个并非所有函数都需要的程序中展示它们，可能不是一个好主意。相反，我可以将这些函数保存在一个单独的库中，并在需要时调用该库的函数。这种方法能使代码更简洁。由于程序很简单，我倾向于只编写必要的函数，而不是使用一个庞大的库。如果你没有针对特定功能的内置支持，有以下几种选择：

*   你可以编写必要的函数并使用它们。如果函数很多，最好创建一个包含这些函数的库。

*   或者，你可以使用易于获取的第三方库。因此，你可以在项目中安装所需的 NuGet 包。

### 使用 Curryfy

在接下来的讨论中，我将使用一个名为 Curryfy 的外部库。我发现它在应用柯里化时非常有用。这个库还包含许多其他功能（例如对部分应用的支持）。为了演示柯里化，我可以使用该库中的 `Curry()` 函数。同时，你也会逐渐习惯使用外部库的想法。

要点说明
```

NuGet 包包含其他开发者已经开发好的可重用代码（即库）。他们共享这些库，以便你可以在自己的项目中使用它们。微软提供了 ([`https://learn.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio`](https://learn.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio)) 关于在 Windows 版 Visual Studio 中安装和使用 NuGet 包的分步说明。我使用了 NuGet 包管理器在我的系统中安装 `Curryfy` 库。还有其他替代方案。你可以使用 NuGet 包管理器、包管理器控制台或 .NET CLI 来安装所需的包。

如果你想了解 NuGet 文档，可以参考 [`https://learn.microsoft.com/en-us/nuget/`](https://learn.microsoft.com/en-us/nuget/)。该页面明确指出，NuGet 客户端工具提供了生成和使用包形式库的能力。

### 问答环节

**5.4 我的理解是，使用第三方库可能会给我的项目带来不必要的依赖。这是正确的吗？**

是的。没有人会限制你使用自己构建的库。但使用第三方库可以为你带来以下好处：

*   节省开发时间。无需从头开始构建所有内容，你可以尝试第三方代码来快速验证一个概念。

*   如果该库知名度高且被广泛使用，开发者社区会持续使用它并分享反馈。因此，你可以获得定期的错误修复和自动更新。

*   通过使用知名的第三方库，你最终可能会得到一个设计更完善、更健壮的解决方案，因为其设计会不断被社区重新审视。

### 案例分析

在演示下一个程序之前，我们先通过一个案例来理解柯里化的本质：有一位店主销售不同的商品。为了吸引顾客，他在计算商品最终价格之前会提供不同的折扣。顾客也知道自己会获得一些折扣，但不知道具体的折扣是多少。为了清晰说明，我们假设以下几点：

*   顾客可以购买各种商品。每件商品都有一个最高零售价（MRP）标签。（在某些国家，这被称为制造商建议零售价。）为此，我使用了 `Product` 类，其中每个商品都用 MRP 进行初始化。

*   为了吸引顾客，店主会在 MRP 的基础上发放季节性折扣。此折扣在 1% 到 14% 之间浮动。这就是你会在 `Product` 类中看到以下代码的原因：

    ```
    // 获取季节性折扣
    int seasonalDiscount = new Random().Next(1,15);
    ```

*   为了吸引更多顾客，店主会发放一些优惠券以提供更多折扣。但有一个顾客不知道的窍门：如果季节性折扣低于 10%，店主会额外提供 5% 的折扣。否则，店主会在 MRP 的基础上再给顾客最多 2% 的折扣。这就是你会在 `Product` 类中看到以下代码的原因：

    ```
    // 获取优惠券折扣
    int couponDiscount =
    seasonalDiscount < 10 ? 5 : new Random().Next(1, 3);
    ```

*   在应用了这两种折扣之后，商品的最终价格按如下方式计算：

*   在接下来的程序中，你会看到一个用于执行此计算的 lambda 函数。如下所示：

    ```
    public Func GetFinalCost =
    (mrp, seasonal, coupon) =>
    mrp - (mrp * seasonal / 100) - (mrp * coupon / 100);
    ```

*   最重要的一点是，要计算最终价格，你需要知道季节性折扣和优惠券折扣。此外，在这个例子中，在你知道季节性折扣之前，你无法知道优惠券折扣。如果你遵循命令式编程风格，你必须等待获取这些值之后，才能执行最终计算来确定商品价格。

*   你可能会认为整个计算很简单。但请记住，这是一个为了演示柯里化用法而人为构造的例子。如果你依赖某些外部服务来计算这些折扣，并且由于各种因素，这些外部服务的响应时间并非即时，那么整个计算可能会非常耗时。因此，整个计算可能会很耗时，因为在知道折扣之前你无法继续。

*   最后，我将 `GetPriceAfterDiscount` 函数放在了一个名为 `IO` 的独立类中。虽然这不是必需的，但我有意这样做。你能猜到原因吗？是的，随着你对函数式编程的深入学习，你会了解到将不纯的部分与纯函数分离是一种更好的实践。你将在第 6 章中了解更多关于这个主题的内容。

```
mrp - (mrp * seasonal / 100) - (mrp * coupon / 100);
```

现在让我们讨论实现。

### 演示 4

在这种情况下，柯里化可以帮到你。你可以将 `GetFinalCost` 函数拆分成一个接受一个输入并产生一个输出的函数。使用 `Curryfy` 库中的 `Curry` 函数，我可以按如下方式计算商品的最终价格（注意粗体显示的重要步骤）：

```
var mrp = GetFinalCost.Curry()(product.MRP);
// 获取季节性折扣（计算过程未显示）
// 计算季节性折扣后的成本
var afterSeasonalDiscount = mrp(seasonalDiscount);
// 获取优惠券折扣（计算过程未显示）
// 计算优惠券折扣后的成本
var afterCouponDiscount = afterSeasonalDiscount(couponDiscount);
```

你应该能够理解以下程序的其余部分：

```
using Curryfy;
using static System.Console;
WriteLine("*** 使用柯里化概念。***\n");
Product product1 = new(100);
double product1Price = IO.GetPriceAfterDiscount(product1);
WriteLine($"MRP: ${product1.MRP}, 最终价格:
${product1Price}\n");
Product product2 = new(200);
double product2Price = IO.GetPriceAfterDiscount(product2);
WriteLine($"MRP: ${product2.MRP}, 最终价格:
${product2Price}\n");
class Product
{
public double MRP { get; }
public Product(double mrp)
{
MRP = mrp;
}
// 折扣后的价格计算器
public Func GetFinalCost =
(mrp, seasonal,coupon) =>
mrp - (mrp * seasonal / 100)- (mrp * coupon / 100);
}
class IO
{
public static double GetPriceAfterDiscount(Product product)
{
var mrp = product.GetFinalCost.Curry()(product.MRP);
// 获取季节性折扣
int seasonalDiscount = new Random().Next(1, 15);
// 计算季节性折扣后的成本
WriteLine($"季节性折扣={seasonalDiscount}%");
var afterSeasonalDiscount = mrp(seasonalDiscount);
// 获取优惠券折扣
int couponDiscount =
seasonalDiscount < 10 ? 5 : new Random().Next(1, 3);
// 计算优惠券折扣后的成本
WriteLine($"优惠券折扣={couponDiscount}%");
var afterCouponDiscount = afterSeasonalDiscount(couponDiscount);
return afterCouponDiscount;
}
}
```

### 输出

以下是该程序的示例输出：

```
*** 使用柯里化概念。***
季节性折扣=11%
优惠券折扣=1%
MRP: $100, 最终价格: $88
季节性折扣=4%
优惠券折扣=5%
MRP: $200, 最终价格: $182
```

你知道，在你的系统中随机值可能会不同。因此，这里还有一些示例输出，显示了相同购买行为的不同折扣金额：

```
*** 使用柯里化概念。***
季节性折扣=1%
优惠券折扣=5%
MRP: $100, 最终价格: $94
季节性折扣=10%
优惠券折扣=2%
MRP: $200, 最终价格: $176
```

### 分析

当你在某些商店看到假日促销时，你会联想到这个场景。这个程序也让你有了一种抽奖系统的感觉。

### 问答环节

## 5.5 你能总结一下柯里化的好处吗？

问答 5.1 已经描述过，通过应用柯里化，你无需等待所有函数参数，而是可以使用已经可用的参数来处理函数的部分调用。然后你再等待其他参数来完成函数调用。由于部分函数处理可以提前完成，因此你可以提高应用程序的整体性能。

你还会注意到，如果你持续应用柯里化，每一步的函数签名都会变得更简单（你也可以在此上下文中参考 E5.1 的解决方案）。因此，如果你需要处理一个复杂函数，你可以通过应用柯里化来简化计算。

此外，使用柯里化概念，你可以即时创建和使用偏函数应用。

最后，当你处理部分调用时，你会得到一个委托。在第 1 章中，你已经看到 C# 中的委托代表函数，并且函数是 C# 中的一等公民，因此你可以获得相应的好处。例如，你可以将它们传递给另一个高阶函数。

## 练习题

**E5.1** 考虑三个简单的整数 2、5 和 7。你能编写一个简单的程序，使用柯里化来计算这些数的和吗？

**E5.2** 预测以下程序的输出：

```
using static System.Console;
WriteLine("Exercise 5.2");
Func<int, Func<int, string>> compare =
x => y => (x > y ? $"{x} is greater"
: $"{y} is greater");
string result=compare(23)(12);
WriteLine(result);
result = compare(23)(37);
WriteLine(result);
```

**E5.3** 演示 4 使用了 `Curryfy` 库。你能在不使用这个库的情况下重写该函数吗？

**E5.4** 以下程序中缺少了一些代码。

```
using CustomLibrary;
using static System.Console;
var add10 = new Sample().AddNumbers(10);
var add20 = add10(20);
WriteLine($"10+20 is:{add20}");
// 反柯里化
var uncurried = new Sample().AddNumbers.UnCurry();
var result = uncurried(25, 35);
WriteLine($"25+35 is:{result}");
class Sample
{
public Func<int, Func<int, int>> AddNumbers = x => y => x + y;
}
// 此处缺少一些代码
```

当你运行这个程序时，它会显示以下输出：

```
10+20 is:30
25+35 is:60
```

你能写出缺失的部分吗？

**E5.5** 你能编译以下代码吗？如果能，你能预测输出吗？

```
using CustomLibrary;
using static System.Console;
WriteLine("Exercise 5.5");
int a = 10, b = 20, c = 30;
var afterA = new Sample().Calculate.UsePartial()(a);
var afterBandC = afterA(b, c);
WriteLine($"{b} * {c} + {a} is {afterBandC}");
class Sample
{
public Func<int, int, int, int> Calculate =
(int x, int y, int z) => y * z + x;
}
namespace CustomLibrary
{
public static class Extensions
{
public static Func<int, Func<int, int, int>>
UsePartial(this Func<int, int, int, int> f)
{
return x => (y, z) => f(x,y,z);
}
}
}
```

**E5.6** 你能编译以下代码吗？如果能，你能预测输出吗？

```
using CustomLibrary;
using static System.Console;
WriteLine("Exercise 5.6");
var afterTwoInputs = new Sample().Display.UsePartial()("red", "green");
var afterLastInput = afterTwoInputs("yellow");
WriteLine($"{afterLastInput}");
class Sample
{
public Func<string, string, string, string> Display =
(string x, string y, string z) => $"{x},{y},{z}";
}
namespace CustomLibrary
{
public static class Extensions
{
public static Func<string, string, Func<string, string>>
UsePartial(this Func<string, string, string, string> f)
{
return (x, y) => z => $"Mixing {z} with {y} and {x}.";
}
}
}
```

## 总结

本章概述了使用柯里化的函数组合。它回答了以下问题：

*   什么是柯里化？
*   你能从柯里化技术中获得什么好处？
*   如何从非柯里化函数创建柯里化函数（反之亦然）？
*   NuGet 包如何帮助你？
*   如何在你的项目中使用 `Curryfy` 库中的 `curry` 函数？

## 练习题解答

以下是解答。

### E5.1

```
using static System.Console;
WriteLine("Exercise 5.1");
Func<int, Func<int, Func<int, int>>> sum =
x => y => z => x + y + z;
Func<int, Func<int, int>> temp1 = sum(2);
Func<int, int> temp2 = temp1(5);
int result = temp2(7);
WriteLine($"2+5+7={result}");
```

该程序产生以下输出：

```
Exercise 5.1
2+5+7=14
```

**作者注** 我特意在相应行中使用了显式声明，而不是使用 `var` 关键字，以演示在应用柯里化的每一步中，函数的签名是如何变得更简单的。

### E5.2

该程序产生以下输出：

```
Exercise 5.2
23 is greater
37 is greater
```

### E5.3

请注意，演示 4 中的 `GetPriceAfterDiscount()` 函数使用了 `Curryfy` 库中的 `Curry()` 函数。这是你唯一使用 `Curryfy` 库的地方。如果你不想使用外部库，你可以编写自定义扩展方法来完成相同的任务。我包含了柯里化的泛型和非泛型版本。你可以使用其中任何一个。以下程序使用了柯里化的泛型版本（注释供你参考）：

# 柯里化与反柯里化示例

```csharp
using CustomLibrary;
using static System.Console;
WriteLine("*** 使用柯里化概念。***");
Product product1 = new(100);
double product1Price = IO.GetPriceAfterDiscount(product1);
WriteLine($"建议零售价: ${product1.MRP}, 最终价格: ${product1Price}\n");
Product product2 = new(200);
double product2Price = IO.GetPriceAfterDiscount(product2);
WriteLine($"建议零售价: ${product2.MRP}, 最终价格: ${product2Price}\n");
class Product
{
    public double MRP { get; }
    public Product(double mrp)
    {
        MRP = mrp;
    }
    // 折扣后的价格计算器
    public Func<double, double, double, double> GetFinalCost =
        (mrp, seasonal, coupon) =>
            mrp - (mrp * seasonal / 100) - (mrp * coupon / 100);
}
class IO
{
    // 以下函数不使用 Curryfy 库
    public static double GetPriceAfterDiscount(Product product)
    {
        // 使用非泛型版本
        // var mrp = product
        //           .GetFinalCost
        //           .NonGenericCurry()(product.MRP);
        // 使用泛型版本
        var mrp = product
            .GetFinalCost
            .GenericCurry()(product.MRP);
        // 获取季节性折扣
        int seasonalDiscount = new Random().Next(1, 15);
        // 计算季节性折扣后的成本
        WriteLine($"季节性折扣={seasonalDiscount}%");
        var afterSeasonalDiscount = mrp(seasonalDiscount);
        // 获取优惠券折扣
        int couponDiscount = seasonalDiscount < 10 ? 5 : 10;
        WriteLine($"优惠券折扣={couponDiscount}%");
        // 计算最终价格
        return afterSeasonalDiscount(couponDiscount);
    }
}
namespace CustomLibrary
{
    public static class CurryExtensions
    {
        public static Func<double, Func<double, Func<double, double>>>
            NonGenericCurry(
                this Func<double, double, double, double> f)
        {
            return x => y => z => f(x, y, z);
        }
        public static Func<T1, Func<T2, Func<T3, TResult>>>
            GenericCurry<T1, T2, T3, TResult>(
                this Func<T1, T2, T3, TResult> f)
        {
            return (T1 x) => (T2 y) => (T3 z) => f(x, y, z);
        }
    }
}
```

### E5.4

该程序使用了反柯里化的概念。以下是完整的程序：

```csharp
using CustomLibrary;
using static System.Console;
var add10 = new Sample().AddNumbers(10);
var add20 = add10(20);
WriteLine($"10+20 is:{add20}");
// 使用扩展方法
var uncurried = new Sample().AddNumbers.UnCurry();
var result = uncurried(25, 35);
WriteLine($"25+35 is:{result}");
class Sample
{
    public Func<int, Func<int, int>> AddNumbers =
        x => y => x + y;
}
namespace CustomLibrary
{
    public static class CurryExtensions
    {
        public static Func<int, int, int> UnCurry(this
            Func<int, Func<int, int>> f)
        {
            return (int x, int y) => f(x)(y);
        }
    }
}
```

当你从 Apress 网站下载源代码时，你也会看到 `UnCurry` 的泛型版本。

### E5.5

可以。该程序产生以下输出：

```
Exercise 5.5
20 * 30 + 10 is 610
```

### E5.6

可以。该程序产生以下输出：

```
Exercise 5.6
Mixing yellow with green and red.
```