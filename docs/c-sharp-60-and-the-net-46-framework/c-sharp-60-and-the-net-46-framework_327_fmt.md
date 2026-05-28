# 排版后的文本

在本章的最后，我将探讨`Lambda 表达式`。通过使用 C# 的 Lambda 运算符（`=>`），你可以在任何需要强类型委托的地方指定一个代码语句块（以及传递给这些代码语句的参数）。你将看到，Lambda 表达式本质上不过是匿名方法的变体，并为使用委托提供了一种简化的方式。此外，从 .NET 4.6 开始，同样的操作还可以使用简洁的语法来实现单语句方法或属性。

## 理解 .NET 委托类型

在正式定义 .NET 委托之前，我们先来了解一下背景。历史上，Windows API 频繁使用 C 风格的函数指针来创建所谓的`回调函数`，或简称为`回调`。通过使用回调，程序员能够配置一个函数，使其向应用程序中的另一个函数报告（回调）。通过这种方式，Windows 开发者能够处理按钮点击、鼠标移动、菜单选择以及内存中两个实体之间的一般双向通信。

在 .NET Framework 中，回调是通过`委托`以类型安全且面向对象的方式实现的。本质上，委托是一个类型安全的对象，它指向应用程序中的另一个方法（或可能是一个方法列表），并可以在稍后调用。具体来说，委托维护着三个重要的信息。

*   它所调用方法的`地址`

*   该方法的`参数`（如果有）

*   该方法的`返回类型`（如果有）

![Image](img/image01664.jpeg) `注意` .NET 委托可以指向静态方法或实例方法。

在创建委托对象并为其提供必要信息后，它可以在运行时动态调用其所指向的方法。.NET Framework 中的每个委托（包括你自定义的委托）都自动具备`同步`或`异步`调用其方法的能力。这一事实极大地简化了编程任务，因为你可以在辅助执行线程上调用方法，而无需手动创建和管理`Thread`对象。

![Image](img/image01664.jpeg) `注意` 在第 19 章研究线程和异步调用时，你将了解委托类型的异步行为。在本章中，你只关注委托类型的同步方面。

## 在 C# 中定义委托类型

当你想在 C# 中创建委托类型时，需要使用`delegate`关键字。委托类型的名称可以任意指定。但是，你必须定义委托以匹配它将指向的方法的签名。例如，以下委托类型（名为`BinaryOp`）可以指向任何返回整数并将两个整数作为输入参数的方法（稍后你将自己构建并使用这个委托，所以请稍安勿躁）：

```
// 这个委托可以指向任何
// 接受两个整数并返回一个整数的方法。
public delegate int BinaryOp(int x, int y);
```

当 C# 编译器处理委托类型时，它会自动生成一个派生自`System.MulticastDelegate`的密封类。这个类（连同其基类`System.Delegate`）提供了必要的底层结构，使委托能够持有一个稍后将被调用的方法列表。例如，如果你使用`ildasm.exe`检查`BinaryOp`委托，你会发现如图 10-1 所示的类（如果你想亲自验证，稍后就会构建这个完整的示例）。

![9781484213339_Fig10-01.jpg](img/image01723.jpeg)

图 10-1. C# 的 delegate 关键字表示一个派生自`System.MulticastDelegate`的密封类

如你所见，编译器生成的`BinaryOp`类定义了三个公共方法。`Invoke()`可能是关键方法，因为它用于以`同步`方式调用委托对象维护的每个方法，这意味着调用者必须等待调用完成才能继续执行。奇怪的是，你通常不需要在 C# 代码中显式调用同步的`Invoke()`方法。稍后你将看到，当你使用适当的 C# 语法时，`Invoke()`会在幕后被调用。

`BeginInvoke()`和`EndInvoke()`提供了在单独的线程上`异步`调用当前方法的能力。如果你有多线程背景，就会知道开发者创建辅助执行线程的最常见原因之一是调用需要时间才能完成的方法。尽管 .NET 基类库提供了多个专门用于多线程和并行编程的命名空间，但委托开箱即用地提供了此功能。

那么，编译器究竟是如何知道如何定义`Invoke()`、`BeginInvoke()`和`EndInvoke()`方法的呢？为了理解这个过程，以下是编译器生成的`BinaryOp`类类型的核心内容（**粗斜体**标记了由定义的委托类型指定的项）：

```
sealed class BinaryOp : System.MulticastDelegate
{
  public int Invoke(int x, int y);
  public IAsyncResult BeginInvoke(int x, int y,
    AsyncCallback cb, object state);
  public int EndInvoke(IAsyncResult result);
}
```

首先，注意为`Invoke()`方法定义的参数和返回类型与`BinaryOp`委托的定义完全匹配。`BeginInvoke()`成员的初始参数（本例中为两个整数）也基于`BinaryOp`委托；然而，`BeginInvoke()`总是会提供两个最终参数（类型为`AsyncCallback`和`object`），用于促进异步方法调用。最后，`EndInvoke()`的返回类型与原始委托声明相同，并且总是接受一个实现`IAsyncResult`接口的对象作为唯一参数。

让我们再看一个例子。假设你定义了一个委托类型，它可以指向任何返回`string`并接收三个`System.Boolean`输入参数的方法。

```
public delegate string MyDelegate(bool a, bool b, bool c);
```

这次，编译器生成的类分解如下：

```
sealed class MyDelegate : System.MulticastDelegate
{
  public string Invoke(bool a, bool b, bool c);
  public IAsyncResult BeginInvoke(bool a, bool b, bool c,
    AsyncCallback cb, object state);
  public string EndInvoke(IAsyncResult result);
}
```

委托也可以“指向”包含任意数量`out`或`ref`参数（以及用`params`关键字标记的数组参数）的方法。例如，假设有以下委托类型：

```
public delegate string MyOtherDelegate(out bool a, ref bool b, int c);
```

`Invoke()`和`BeginInvoke()`方法的签名与你预期的一致；然而，请注意下面的`EndInvoke()`方法，它现在包含了由委托类型定义的所有`out`/`ref`参数：

```
public sealed class MyOtherDelegate : System.MulticastDelegate
{
  public string Invoke(out bool a, ref bool b, int c);
  public IAsyncResult BeginInvoke(out bool a, ref bool b, int c,
    AsyncCallback cb, object state);
  public string EndInvoke(out bool a, ref bool b, IAsyncResult result);
}
```

总结一下，C# 委托类型定义会生成一个密封类，其中包含三个编译器生成的方法，这些方法的参数和返回类型基于委托的声明。以下伪代码近似于基本模式：

```
// 这只是伪代码！
public sealed class DelegateName : System.MulticastDelegate
{
  public delegateReturnValue Invoke(allDelegateInputRefAndOutParams);

  public IAsyncResult BeginInvoke(allDelegateInputRefAndOutParams,
    AsyncCallback cb, object state);

  public delegateReturnValue EndInvoke(allDelegateRefAndOutParams,
    IAsyncResult result);
}
```

## `System.MulticastDelegate` 和 `System.Delegate` 基类

因此，当你使用 C# 的 `delegate` 关键字构建一个类型时，你实际上是在间接声明一个派生自 `System.MulticastDelegate` 的类类型。该类为其派生类提供了对委托对象所维护的方法地址列表的访问，以及若干额外的方法（和一些重载运算符）来与调用列表进行交互。以下是 `System.MulticastDelegate` 的部分成员：

# C# 委托（Delegate）详解

## MulticastDelegate 与 Delegate 类

```csharp
public abstract class MulticastDelegate : Delegate
{
  // 返回“指向”的方法列表。
  public sealed override Delegate[] GetInvocationList();

  // 重载运算符。
  public static bool operator ==(MulticastDelegate d1, MulticastDelegate d2);
  public static bool operator !=(MulticastDelegate d1, MulticastDelegate d2);

  // 内部用于管理委托所维护的方法列表。
  private IntPtr _invocationCount;
  private object _invocationList;
}
```

`System.MulticastDelegate` 从其父类 `System.Delegate` 中获得了额外的功能。以下是该类定义的部分快照：

```csharp
public abstract class Delegate : ICloneable, ISerializable
{
  // 与函数列表交互的方法。
  public static Delegate Combine(params Delegate[] delegates);
  public static Delegate Combine(Delegate a, Delegate b);
  public static Delegate Remove(Delegate source, Delegate value);
  public static Delegate RemoveAll(Delegate source, Delegate value);

  // 重载运算符。
  public static bool operator ==(Delegate d1, Delegate d2);
  public static bool operator !=(Delegate d1, Delegate d2);

  // 公开委托目标的属性。
  public MethodInfo Method { get; }
  public object Target { get; }
}
```

现在，请理解你永远无法在代码中直接派生自这些基类（这样做会导致编译器错误）。然而，当你使用 `delegate` 关键字时，你间接创建了一个“是一个”`MulticastDelegate` 的类。表 10-1 记录了所有委托类型共有的核心成员。

**表 10-1. `System.MulticastDelegate`/`System.Delegate` 的部分成员**

| 成员 | 含义 |
| --- | --- |
| `Method` | 该属性返回一个 `System.Reflection.MethodInfo` 对象，该对象表示委托所维护的静态方法的详细信息。 |
| `Target` | 如果要调用的方法是在对象级别定义的（而非静态方法），则 `Target` 返回一个表示委托所维护方法的对象。如果 `Target` 返回的值等于 `null`，则要调用的方法是一个静态成员。 |
| `Combine()` | 此静态方法将一个方法添加到委托维护的列表中。在 C# 中，你可以使用重载的 `+=` 运算符作为简写符号来触发此方法。 |
| `GetInvocationList()` | 此方法返回一个 `System.Delegate` 对象数组，每个对象代表一个可能被调用的特定方法。 |
| `Remove()` / `RemoveAll()` | 这些静态方法从委托的调用列表中移除一个方法（或所有方法）。在 C# 中，可以使用重载的 `-=` 运算符间接调用 `Remove()` 方法。 |

## 最简单的委托示例

可以肯定的是，委托在第一次遇到时可能会引起一些困惑。因此，为了开个好头，让我们看一个简单的控制台应用程序示例（名为 `SimpleDelegate`），它使用了你之前见过的 `BinaryOp` 委托类型。以下是完整代码，随后进行分析：

```csharp
namespace SimpleDelegate
{
  // 此委托可以指向任何
  // 接受两个整数并返回一个整数的方法。
  public delegate int BinaryOp(int x, int y);

  // 此类包含 BinaryOp 将指向的方法。
  public class SimpleMath
  {
    public static int Add(int x, int y)
    { return x + y; }
    public static int Subtract(int x, int y)
    { return x - y; }
  }

  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("***** 简单委托示例 *****\n");

      // 创建一个“指向” SimpleMath.Add() 的 BinaryOp 委托对象。
      BinaryOp b = new BinaryOp(SimpleMath.Add);

      // 使用委托对象间接调用 Add() 方法。
      Console.WriteLine("10 + 10 的结果是 {0}", b(10, 10));
      Console.ReadLine();
    }
  }
}
```

再次注意 `BinaryOp` 委托类型声明的格式；它指定 `BinaryOp` 委托对象可以指向任何接受两个整数并返回一个整数的方法（所指向方法的实际名称无关紧要）。在这里，你创建了一个名为 `SimpleMath` 的类，它定义了两个与 `BinaryOp` 委托所定义模式匹配的静态方法。

当你想要将目标方法分配给给定的委托对象时，只需将方法名称传递给委托的构造函数即可。

```csharp
// 创建一个“指向” SimpleMath.Add() 的 BinaryOp 委托对象。
BinaryOp b = new BinaryOp(SimpleMath.Add);
```

此时，你可以使用看起来像直接函数调用的语法来调用所指向的成员。

```csharp
// 这里实际上调用了 Invoke()！
Console.WriteLine("10 + 10 的结果是 {0}", b(10, 10));
```

在底层，运行时实际上调用了编译器在你派生的 `MulticastDelegate` 类上生成的 `Invoke()` 方法。如果你在 `ildasm.exe` 中打开你的程序集并检查 `Main()` 方法中的 CIL 代码，你可以自己验证这一点。

```cil
.method private hidebysig static void Main(string[] args) cil managed
{
...
  callvirt instance int32 SimpleDelegate.BinaryOp::Invoke(int32, int32)
}
```

C# 不要求你在代码库中显式调用 `Invoke()`。因为 `BinaryOp` 可以指向接受两个参数的方法，所以以下代码语句也是允许的：

```csharp
Console.WriteLine("10 + 10 的结果是 {0}", b.Invoke(10, 10));
```

回想一下，.NET 委托是*类型安全*的。因此，如果你尝试创建一个指向不匹配模式的方法的委托对象，你会收到一个编译时错误。为了说明这一点，假设 `SimpleMath` 类现在定义了一个名为 `SquareNumber()` 的额外方法，该方法接受一个整数作为输入。

```csharp
public class SimpleMath
{
...
  public static int SquareNumber(int a)
  { return a * a; }
}
```

鉴于 `BinaryOp` 委托*只能*指向接受两个整数并返回一个整数的方法，以下代码是非法的，并且无法编译：

```csharp
// 编译器错误！方法不匹配委托模式！
BinaryOp b2 = new BinaryOp(SimpleMath.SquareNumber);
```

## 调查委托对象

让我们通过在 `Program` 类中创建一个静态方法（名为 `DisplayDelegateInfo()`）来为当前示例增添趣味。此方法将打印出委托对象所维护的方法的名称，以及定义该方法的类的名称。为此，你将遍历由 `GetInvocationList()` 返回的 `System.Delegate` 数组，并调用每个对象的 `Target` 和 `Method` 属性。

```csharp
static void DisplayDelegateInfo(Delegate delObj)
{
  // 打印委托调用列表中每个成员的名称。
  foreach (Delegate d in delObj.GetInvocationList())
  {
    Console.WriteLine("方法名称: {0}", d.Method);
    Console.WriteLine("类型名称: {0}", d.Target);
  }
}
```

假设你已经更新了 `Main()` 方法以实际调用这个新的辅助方法，如下所示：

```csharp
BinaryOp b = new BinaryOp(SimpleMath.Add);
DisplayDelegateInfo(b);
```

你将看到如下输出：

```
***** 简单委托示例 *****

方法名称: Int32 Add(Int32, Int32)
类型名称:
10 + 10 的结果是 20
```