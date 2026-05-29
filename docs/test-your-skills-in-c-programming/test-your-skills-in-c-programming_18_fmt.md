# 10. 委托

欢迎来到本书的第三部分。在这里，你将开始回顾委托的概念，这是 C# 高级编程的基础。在我们深入探讨之前，先回顾一些基础知识。

要创建一个对象，比如从类`A`创建`obA`，你可以编写如下代码：`A obA = new A();`。这里，`obA`是一个指向名为`A`的对象的引用（通常称为*变量*）。类似地，委托也是一种引用类型，但它指向的是方法。

让我们从另一个角度来理解它的重要性。你知道变量是什么以及它是如何运作的。你已经看到可以将不同的布尔值（`true/false`）、字符串（或单词）和数字（整数、双精度浮点数等）放入相应类型的变量中。但是，当你使用委托时，你可以将方法赋值给一个变量并进行传递。

简而言之，使用委托，你可以像对待对象一样对待你的方法。因此，你可以将委托存储在变量中，将其作为方法参数传递，并从方法中返回它。本章重点介绍委托，并涵盖以下主题：

*   委托及其用途

*   多播委托

*   一些常用的内置委托

*   使用委托实现协变和逆变

现在，让我们回顾并测试你对这些主题的理解。

## 理论概念

本节包含关于 C# 中委托的理论问答。

### C# 中的委托

**10.T1 举例说明 C# 中的委托。**

**答案：**

委托是一种派生自`System.Delegate`的引用类型，其实例用于调用具有匹配签名的方法。单词*delegate*的字典含义是“代表”。因此，可以说这些委托代表了具有匹配签名的方法。

**注意事项**

委托是 C# 编程中最重要的概念之一。我希望你能清楚地理解它们。因此，我以一个简单的演示开始本章，该演示指出了使用委托的核心目的。在继续之前，请牢记以下几点：

*   如果你分析 IL 代码，你会发现一旦创建了委托，C# 编译器就会将其转换为一个派生自`Delegate`的类。更具体地说，它派生自`MulticastDelegate`，而`MulticastDelegate`又派生自`Delegate`。但是委托类型是`sealed`的。因此，你的自定义类不能从`Delegate`派生。

*   在线文档[`https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions`](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)建议你使用`Func<>`和`Action<>`而不是定义委托类型。你很快就会尝试这些内置委托。

*   理想情况下，你应该将委托和类放在命名空间内。如果你不遵循此约定，你会看到来自 Visual Studio IDE 的消息：`CA1050 Declare types in namespaces`。这是什么意思？它建议你在命名空间内定义类型，以便更好地组织代码。此活动还有助于避免名称冲突。当你声明一个没有命名空间的类型时，它属于全局命名空间，无法在代码中引用。

*   起初，我将使用完整的语法来使用委托。稍后，你将看到它的简洁语法。

在下面的示例中，我们检查两种情况：

*   在情况 1 中，你调用一个方法而不使用委托。

*   在情况 2 中，你使用委托调用同一个方法。

现在让我们看看这个程序（我添加了一些额外的注释来向你展示使用委托的替代语法）：

```
int a = 25, b = 75;
static int Sum(int a, int b) {
return a + b;
}
// 情况-1
Console.WriteLine("Called the Sum method without using a
delegate.");
Console.WriteLine($" a+b={Sum(a, b)}");
// 情况-2
Program_10_T1.Calculate del = new
Program_10_T1.Calculate(Sum);
// Program_10_T1.Calculate del = new (Sum);// OK
// Also OK. I'll use the following next time onwards.
// Program_10_T1.Calculate del = Sum;
Console.WriteLine("Called the Sum method using a delegate.");
Console.WriteLine($"a+b={del(a, b)}");
//  del(a,b) is shorthand for del.Invoke(a,b)
Console.WriteLine("Called the Sum method using a delegate.
Used the Invoke method directly.");
Console.WriteLine($"a+b={del.Invoke(a, b)}");
namespace Program_10_T1
{
public delegate int Calculate(int x, int y);
}
```

编译并运行此程序后，你将看到以下输出：

```
Called the Sum method without using a delegate.
a+b=100
Called the Sum method using a delegate.
a+b=100
Called the Sum method using a delegate. Used the Invoke method directly.
a+b=100
```

你已经看到我使用了委托的完整语法。你也可以使用简化的`new`表达式语法编写等效的代码行。此外，你可以使用一种简洁的语法，我下次会展示给你看。让我们看看等效的代码行以及附带的注释，方便你参考（不包括命名空间名称）：

```
Calculate del = new Calculate(Sum); // 使用完整语法
Calculate del = new (Sum);// 使用简化的 new 表达式
Calculate del = Sum; // 简洁语法。我下次会使用这个。
```

**注意事项**

此程序表明`del(a,b)`是`del.Invoke(a,b)`的语法快捷方式。

**10.T2 举例说明多播委托的用途。**

**答案：**

当你使用委托封装多个具有匹配签名的方法时，这被称为*多播委托*。这些委托是`System.MulticastDelegate`的子类型，而`System.MulticastDelegate`又是`System.Delegate`的子类。以下程序使用多播委托从`Sample`类实例调用`DisplaySum`和`DisplayDifference`方法：

```
Program_10_T2.MultiDel del = Program_10_T2.Sample.DisplaySum;
del += Program_10_T2.Sample.DisplayDifference;
del += Program_10_T2.Sample.DisplayProduct;
del(90, 10);
namespace Program_10_T2
{
public delegate void MultiDel(int x, int y);
class Sample
{
public static void DisplaySum(int a, int b) =>
Console.WriteLine($"Sum={a + b}");
public static void DisplayDifference(int a, int b) =>
Console.WriteLine($"Difference={a - b}");
public static void DisplayProduct(int a, int b) =>
Console.WriteLine($"Product={a * b}");
}
}
```

编译并运行此程序后，你将看到以下输出：

```
Sum=100
Difference=80
Product=900
```

## 注意事项

你可以看到，我使用`+=`运算符将方法添加到了委托中。Visual Studio IDE 也建议使用这种复合赋值。但你可以猜到，除了使用复合赋值，你还可以编写如下代码：

`del = del + Program_10_T2.Sample.DisplayDifference;`

你可以使用`-=`运算符从该委托中移除方法，如下所示：

`del -= Program_10_T2.Sample.DisplayDifference;`

**附加说明：**

了解以下内容很有用：当你在类似情况下对委托使用`+`、`+=`、`-`或`-=`运算符时，实际上是在使用`Delegate`类中的内置静态方法`Combine`和`Remove`。要测试这一点，你可以尝试以下代码段：

```
Console.WriteLine("\nTesting Combine method.");
Program_10_T2.MultiDel delSum =
Program_10_T2.Sample.DisplaySum;
Program_10_T2.MultiDel delDiff =
Program_10_T2.Sample.DisplayDifference;
Program_10_T2.MultiDel delProd =
Program_10_T2.Sample.DisplayProduct;
Program_10_T2.MultiDel del2 = Delegate.Combine(delSum,
delDiff) as Program_10_T2.MultiDel;
Console.WriteLine("\nInvoking del2.");
del2(90, 10);
Program_10_T2.MultiDel del3= Delegate.Combine(del2, delProd)
as Program_10_T2.MultiDel;
Console.WriteLine("\nInvoking del3 now.");
del3(90, 10);
Console.WriteLine("\nRemoving one method from the
delegate(using Remove method).");
del3 = Delegate.Remove(del3, delProd) as Program_10_T2.MultiDel;
del3(90, 10);
```

此代码段将产生以下输出：

```
Testing Combine method.
Invoking del2.
Sum=100
Difference=80
Invoking del3 now.
Sum=100
Difference=80
Product=900
Removing one method from the delegate(using Remove method).
Sum=100
Difference=80
```

## 10.T3 在前面的示例中，多播委托的返回类型是`void`。这背后的意图是什么？

**答案：**

通常，你使用多播委托来一起调用多个方法。在 C# 编程中，如果你尝试使用具有非`void`返回类型的方法，你将只收到最后一个方法的返回值。所有其他结果都会被完全忽略。你将在“编程技能”部分看到这样一个程序（`10.P7`）。这就是为什么你很少想使用多播委托来调用具有非`void`返回类型的方法。

## 10.T4 这是否意味着，如果你对多播委托使用非`void`返回类型，你不会看到任何编译错误？这个理解正确吗？

**答案：**

是的。如前所述，在这种情况下，你将只收到最后一个方法的返回值。如果这对你来说有意义，你需要相应地编写代码。

## 10.T5 我们可以使用委托来定义回调方法吗？

**答案：**

是的。这是使用委托的关键目的之一。

## 10.T6 什么是委托的调用列表？

**答案：**

委托实例封装并维护一组方法。这被称为*调用列表*，它可能包含一个或多个元素。当你调用多播委托时，调用列表中的委托会按照它们出现的顺序同步调用。如果在执行过程中发生任何错误，则会抛出异常。

## 10.T7 这意味着如果由于多播委托调用而引发异常，处理起来将是一个具有挑战性的情况。对吗？

**答案：**

完全正确。这就是为什么你需要特别注意防范这些情况。

**作者注：** 在我的书《*Getting Started with Advanced C#*》中，我通过一个简单的程序演示了这种情况。这里我把这个练习留给你。

### 泛型委托

我们来回顾一些泛型委托。在本节中，我将介绍三个重要的内置泛型委托：`Func`、`Action` 和 `Predicate`，它们在泛型编程中非常常见。让我们开始吧。

## 10.T8 你能列举一些 C# 中的泛型委托吗？它们为什么有用？

**答案：**

在本章开头，我向你展示过，微软希望你使用 `Func<>` 和 `Action<>` 而不是自定义委托类型。这些是内置的泛型委托。这暗示你，虽然你可以创建自定义委托，但可以避免这样做，因为你有对泛型委托的内置支持，它们非常灵活且能覆盖大多数情况。

## 10.T9 `Func` 委托与 `Action` 委托有何不同？

**答案：**

`Action` 委托的返回类型是 `void`，而 `Func` 委托具有泛型返回类型。

在撰写本文时，`Func` 委托有 17 个重载版本。它们可以接受 0 到 16 个输入参数，但始终有一个返回类型。示例如下：

```
Func
Func
Func
Func
......
Func
```

为了理解其用法，让我们考虑示例类中的以下方法：

```
class Sample
{
    public static int ApproximateTotal(double a, double b)
    {
        // 其他代码（如果有）
        double temp = a + b;
        return (int)temp;
    }
}
```

在这种情况下，你可以像这样使用 `Func` 委托：

```
Func del = Sample.ApproximateTotal;
Console.WriteLine($"大约，{10.5} 和 {20.7} 的和是：{del(10.5, 20.7)}");
```

因此，在这个例子中，`Func` 委托会考虑所有输入参数（本例中都是 `double` 类型），并返回一个 `int`。现在你可能会感到困惑，并询问哪个参数表示返回类型。如果你在 Visual Studio IDE 中将光标悬停在此处，可以看到最后一个参数（`TResult`）被视为函数的返回类型，而其他参数被视为输入类型。例如，以下是 Visual Studio 中的定义：

```
//
// 摘要：
//     封装一个具有两个参数并返回 TResult 参数指定类型值的方法。
//
// 参数：
//   arg1：
//     此委托封装的方法的第一个参数。
//
//   arg2：
//     此委托封装的方法的第二个参数。
//
// 类型参数：
//   T1：
//     此委托封装的方法的第一个参数的类型。
//
//   T2：
//     此委托封装的方法的第二个参数的类型。
//
//   TResult：
//     此委托封装的方法的返回值的类型。
//
// 返回：
//     此委托封装的方法的返回值。
public delegate TResult Func(T1 arg1, T2 arg2);
```

`Action` 委托可以接受 1 到 16 个输入参数，但没有返回类型。其重载版本如下：

```
Action
Action
Action
....
Action
```

例如，如果你在 `Sample` 类中有一个名为 `DisplaySum` 的方法，该方法接受两个 `int` 作为输入参数，返回类型为 `void`，如下所示：

```
class Sample
{
    public static void DisplaySum(int a, int b)
    {
        Console.WriteLine($"{a} 和 {b} 的和是：{a+b}");
        // 其他代码（如果有）
    }
}
```

现在你可以使用 `Action` 委托来获取两个整数的和，如下所示：

```
Action actionDel = Sample.DisplaySum;
actionDel(10,20);
```

## 10.T10 你能使用 `Func` 委托指向一个返回类型为 `void` 的方法吗？

**答案：**

如果你有一个返回类型为 `void` 的方法，建议使用 `Action` 委托来指向它。让我们考虑之前的代码片段：

```
class Sample
{
    public static void DisplaySum(int a, int b)
    {
        Console.WriteLine($"{a} 和 {b} 的和是：{a+b}");
        // 其他代码（如果有）
    }
}
```

现在，如果你错误地使用了以下代码行：

```
Func funcDel2 = Sample.DisplaySum; // 错误
```

你将收到编译时错误，提示如下：

```
CS1547   关键字 'void' 不能在此上下文中使用
```

## 10.T11 我了解到，在方法重载的情况下，方法的返回类型无关紧要，但在委托的上下文中，它似乎很重要。这个理解正确吗？

**答案：**

是的。这是一个需要记住的重要点。微软（[`docs.microsoft.com/zh-cn/dotnet/csharp/programming-guide/delegates/`](https://docs.microsoft.com/zh-cn/dotnet/csharp/programming-guide/delegates/)）对此有如下说明：

> 在方法重载的上下文中，方法的签名不包括返回值。但在委托的上下文中，签名确实包括返回值。换句话说，方法必须具有与委托相同的返回类型。

## 10.T12 方法需要与委托类型完全匹配。这个说法正确吗？

**答案：**

不正确。一旦你了解了协变和逆变，你就会知道微软为你提供了匹配委托类型的灵活性。

## 10.T13 方法组变体是什么意思？

**答案：**

请阅读以下几点：

*   **协变**：这允许你在期望父类型的地方传递派生类型，并且在委托的情况下，你将此概念应用于返回类型。

*   **逆变**：这允许你使用比最初指定的更通用（派生程度更低）的类型。在委托的情况下，你可以将具有基类参数的方法分配给期望获取派生类参数的委托。

*   **不变**：这允许你仅使用最初指定的类型。它既不是协变也不是逆变。

在 C# 编程中，你通常将协变和逆变统称为变体。在委托的上下文中，[`docs.microsoft.com/zh-cn/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-delegates`](https://docs.microsoft.com/zh-cn/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-delegates) 上的文档简要说明如下：

> .NET Framework 3.5 引入了对 C# 中所有委托的方法签名与委托类型匹配的变体支持。这意味着，你不仅可以向委托分配具有匹配签名的方法，还可以分配返回更多派生类型（协变）或接受比委托类型指定的派生类型更少的参数（逆变）的方法。这包括泛型和非泛型委托。

你将在接下来的“编程技能”部分中实践这些概念。

## 10.T14 什么是 `Predicate` 委托？

**答案：**

`Predicate` 委托用于评估某些条件。例如，假设你有一个定义某些条件的方法，并且你需要检查某个对象是否满足这些条件。

假设在 `Sample` 类中，你有一个方法用于评估输入是否大于 50：

```csharp
class Sample
{
    public static bool TestGreaterThan50(int input)
    {
        return input > 50;
    }
}
```

你可以使用 `Predicate` 委托来执行测试，如下所示：

```csharp
Predicate<int> isGreater = Sample.TestGreaterThan50;
Console.WriteLine($"51 大于 50？{isGreater(51)}");
Console.WriteLine($"49 大于 50？{isGreater(49)}");
```

这段代码可以产生以下输出：

```
51 大于 50？True
49 大于 50？False
```

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 自定义委托

**10.P1** 预测以下代码段的输出：

```csharp
int a = 25, b = 35;
Sample sample = new();
CustomDelegates.MyDel1 del1 = Sample.AddFive;
Console.WriteLine($"{a}+5= {del1(a)}");
CustomDelegates.MyDel2 del2 = sample.AddFive;
Console.WriteLine($"{a}+{b}+5= {del2(a,b)}");
namespace CustomDelegates
{
    public delegate int MyDel1(int x);
    public delegate int MyDel2(int x, int y);
}
class Sample
{
    public static int AddFive(int a) { return a + 5; }
    public int AddFive(int a, int b) { return a + b + 5; }
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
25+5= 30
25+35+5= 65
```

**附加说明：**

我向你展示这个程序是为了说明以下两个重要要点：

- C# 编译器能够绑定正确的重载方法。

- 请注意，`AddFive(int a){...}` 是一个静态方法，而 `AddFive(int a, int b){...}` 是一个实例方法。因此，使用委托，你既可以指向静态方法，也可以指向非静态方法。

**10.P2** 你能编译以下代码吗？

```csharp
CustomDelegate.MyDel del = Sample.Sum;
Console.WriteLine($"The sum of {10} and {20} is: {del(10)}");
namespace CustomDelegate
{
    public delegate int MyDel(int x, int y);
}
class Sample
{
    public static int Sum(int a, int b)
    {
        Console.WriteLine("The Sum method of the Sample class is invoked.");
        return a + b;
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS7036   未提供与 'MyDel' 的必需形参 'y' 对应的实参
```

**解释：**

这个错误很容易理解：要调用 `Sum` 方法，你需要同时传递第二个参数。例如，以下代码可以正确调用预期的方法：

```csharp
Console.WriteLine($"The sum of {10} and {20} is: {del(10,20)}");
```

因此，你明白了，当你想要将任何方法传递给委托时，委托签名和方法签名必须匹配。出于这个原因，它们通常被称为*类型安全的函数指针*。

**10.P3** 预测以下代码段的输出：

```csharp
class Sample: System.Delegate
{
    // 一些代码
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0644   “Sample”无法从特殊类“Delegate”派生
```

**解释：**

微软在线文档在 [`https://docs.microsoft.com/en-us/dotnet/csharp/misc/cs0644?f1url=%3FappId%3Droslyn%26k%3Dk(CS0644)`](https://docs.microsoft.com/en-us/dotnet/csharp/misc/cs0644%253Ff1url%253D%253FappId%253Droslyn%2526k%253Dk%2528CS0644%2529) 中说明如下：

> 类不能显式继承以下任何基类：`System.Enum`、`System.ValueType`、`System.Delegate` 和 `System.Array`。这些类由编译器用作隐式基类。

### 多播委托

**10.P4** 你能编译以下代码吗？

```csharp
Program_10_P4.MultiDel multiDel = Program_10_P4.Sample.Show1;
multiDel += Program_10_P4.Sample.Show2;
multiDel += Program_10_P4.Sample.Show3;
multiDel();
namespace Program_10_P4
{
    public delegate void MultiDel();
    class Sample
    {
        public static void Show1()
        {
            Console.WriteLine("Show1() is called.");
        }
        public static void Show2()
        {
            Console.WriteLine("Show2() is called.");
        }
        public static void Show3()
        {
            Console.WriteLine("Show3() is called.");
        }
    }
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
Show1() is called.
Show2() is called.
Show3() is called.
```

**解释：**

你看到了一个多播委托的例子。当一个委托被用来封装多个签名匹配的方法时，就称之为*多播委托*。

**作者注：** 你可能还记得 `System.MulticastDelegate` 继承自 `System.Delegate`。

**10.P5** 预测以下代码段的输出：

```
Action multiDel = Program_10_P5.Sample.Show1;
multiDel += Program_10_P5.Sample.Show2;
multiDel += Program_10_P5.Sample.Show3;
multiDel();
namespace Program_10_P5
{
    public delegate void MultiDel();
    class Sample
    {
        public static void Show1()
        {
            Console.WriteLine("Show1() is called.");
        }
        public static void Show2()
        {
            Console.WriteLine("Show2() is called.");
        }
        public static void Show3()
        {
            Console.WriteLine("Show3() is called.");
        }
    }
}
```

**答案：**

`10.P4` 和 `10.P5` 的程序段是相同的（仅更改了命名空间名称以匹配题号）；唯一的区别是，你使用了内置的 `Action` 委托，而不是 `10.P4` 中使用的自定义委托。因此，你将看到与 `10.P4` 相同的输出。

```
Show1() is called.
Show2() is called.
Show3() is called.
```

### 泛型委托

**10.P6** 你能编译以下代码吗？

```
Func del = Sample.Sum;
Console.WriteLine($"Approximately, the sum of {10.5} and {20.7} is: {del(10.5, 20.7)}");
class Sample
{
    public static int Sum(double a, double b)
    {
        Console.WriteLine("The Sum method of the Sample class is invoked.");
        double temp = a + b;
        return (int)temp;
    }
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
The Sum method of the Sample class is invoked.
Approximately, the sum of 10.5 and 20.7 is: 31
```

**解释：**

这次你看到了一个内置 `Func` 委托的例子。请注意，`Sum` 方法接受两个 `double` 类型的参数，并返回一个 `int` 类型的结果。因此，我使用了 `Func<double, double, int>`（最后一个类型表示返回类型）。我知道你在想什么：是的，这不是很好的代码。我特意将 `double` 强制转换为 `int` 以匹配返回类型。这是因为我想使用不同的返回类型，以帮助你避免与 `Func` 委托中的其他参数混淆。

**10.P7** 你能编译以下代码吗？

```
Func del = Program_10_P7.Sample.Sum;
del += Program_10_P7.Sample.Difference;
int finalValue = del(10, 5);
Console.WriteLine($"The final value is {finalValue}");
namespace Program_10_P7
{
    class Sample
    {
        public static int Sum(int a, int b)
        {
            return a + b;
        }
        public static int Difference(int a, int b)
        {
            return a - b;
        }
    }
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
The final value is 5
```

**解释：**

你已经看到，要编译和运行使用多播委托的程序，并不需要只使用返回类型为 `void` 的方法。但问题是，如果你像这样编写代码，那么你得到的是调用链中最后一个被调用方法的返回值。所有其他返回值都会在中间被丢弃，但不会有任何警告。因此，建议你仅对返回类型为 `void` 的方法使用多播委托进行实验。

### 委托中的变体

**10.P8** 以下代码能否编译？

```
Prog_10_P8.Vehicle vehicleOb = new();
Prog_10_P8.Bus busOb = new ();
Func del = vehicleOb.CreateVehicle;
del();
del = busOb.CreateBus;
del();
namespace Prog_10_P8
{
    class Vehicle
    {
        Vehicle? vehicle;
        public Vehicle CreateVehicle()
        {
            vehicle = new Vehicle();
            Console.WriteLine("One vehicle is created.");
            return vehicle;
        }
    }
    class Bus : Vehicle
    {
        Bus? bus;
        public Bus CreateBus()
        {
            bus = new Bus();
            Console.WriteLine("One bus is created.");
            return bus;
        }
    }
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
One vehicle object is created.
One bus object is created.
```

**解释：**

输出的第一行很容易理解，没有什么特别之处。但第二行输出很有趣。所以，请再看一下这行代码：

```
del = busOb.CreateBus;
```

你可以看到编译器没有对这行代码报错，这是因为委托支持协变。

**10.P9** 以下代码能否编译？

```
Prog_10_P9.Vehicle myVehicle = new();
Prog_10_P9.Bus myBus = new();
// 常规情况
Action del = Prog_10_P9.Bus.ShowBus;
del(myBus);
// 测试逆变
del = Prog_10_P9.Vehicle.ShowVehicle;
del(myBus);
namespace Prog_10_P9
{
    class Vehicle
    {
        public static void ShowVehicle(Vehicle myVehicle)
        {
            Console.WriteLine("ShowVehicle is called.");
            Console.WriteLine("This is a generic vehicle.\n");
        }
    }
    class Bus : Vehicle
    {
        public static void ShowBus(Bus myBus)
        {
            Console.WriteLine("ShowBus is called.");
            Console.WriteLine("This is a bus.\n");
        }
    }
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
ShowBus is called.
This is a bus.
ShowVehicle is called.
This is a generic vehicle.
```

**解释：**

输出的前两行很容易理解，没有什么特别之处。但接下来的两行很有趣。所以，请再注意一下这行代码：

```
del = Prog_10_P9.Vehicle.ShowVehicle;
```

`ShowVehicle` 方法接受一个 `Vehicle` 对象作为参数，而不是 `Bus` 对象；但委托仍然可以指向它。编译器没有对这行代码报错，这是因为委托支持逆变。

### 委托兼容性

**10.P10** 以下代码能否编译？

```
Prog_10_P10.MyDel1 del1 = Prog_10_P10.Sample.Sum;
Prog_10_P10.MyDel2 del2 = del1;
namespace Prog_10_P10
{
    public delegate int MyDel1(int x, int y);
    public delegate int MyDel2(int x, int y);
    class Sample
    {
        public static int Sum(int a, int b)
        {
            Console.WriteLine("The Sum method is invoked.");
            return a + b;
        }
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0029   无法将类型 'Prog_10_P10.MyDel1' 隐式转换为 'Prog_10_P10.MyDel2'
```

**解释：**

委托类型之间彼此都不兼容，即使它们的签名相同。有趣的是，如果你编写以下代码：

```
// 以下代码是可行的
Prog_10_P10.MyDel2 del2 = new Prog_10_P10.MyDel2(del1);
```

这次 C# 编译器不会引发任何编译时错误。