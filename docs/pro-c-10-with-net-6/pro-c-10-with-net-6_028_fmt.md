# 编译器如何定义 `Invoke()` 方法

现在，编译器究竟如何知道如何定义 `Invoke()` 方法？要理解这个过程，以下是编译器生成的 `BinaryOp` 类类型的核心部分（粗斜体标记了由定义的委托类型指定的项）：

```csharp
sealed class BinaryOp : System.MulticastDelegate
{
    public int Invoke(int x, int y);
    ...
}
```

首先，注意为 `Invoke()` 方法定义的参数和返回类型与 `BinaryOp` 委托的定义完全匹配。

让我们看另一个例子。假设你定义了一个委托类型，它可以指向任何返回 `string` 并接收三个 `System.Boolean` 输入参数的方法：

```csharp
public delegate string MyDelegate(bool a, bool b, bool c);
```

这次，编译器生成的类分解如下：

```csharp
sealed class MyDelegate : System.MulticastDelegate
{
    public string Invoke(bool a, bool b, bool c);
    ...
}
```

委托也可以“指向”包含任意数量的 `out` 或 `ref` 参数（以及用 `params` 关键字标记的数组参数）的方法。例如，假设有以下委托类型：

```csharp
public delegate string MyOtherDelegate(
    out bool a, ref bool b, int c);
```

`Invoke()` 方法的签名正如你所期望的那样。

总结一下，C# 委托类型定义会导致一个密封类，其中包含一个编译器生成的方法，其参数和返回类型基于委托的声明。以下伪代码近似于基本模式：

```csharp
// This is only pseudo-code!
public sealed class DelegateName : System.MulticastDelegate
{
    public delegateReturnValue Invoke(*allDelegateInputRefAndOutParams*);
}
```

## `System.MulticastDelegate` 和 `System.Delegate` 基类

因此，当你使用 C# 的 `delegate` 关键字构建类型时，你间接声明了一个派生自 `System.MulticastDelegate` 的类类型。这个类为其后代提供了一个列表，该列表包含由委托对象维护的方法的地址，以及几个额外的方法（和一些重载运算符）来与调用列表交互。以下是 `System.MulticastDelegate` 的一些精选成员：

```csharp
public abstract class MulticastDelegate : Delegate
{
    // Returns the list of methods "pointed to."
    public sealed override Delegate[] GetInvocationList();

    // Overloaded operators.
    public static bool operator ==
        (MulticastDelegate d1, MulticastDelegate d2);
    public static bool operator !=
        (MulticastDelegate d1, MulticastDelegate d2);

    // Used internally to manage the list of methods maintained by the delegate.
    private IntPtr _invocationCount;
    private object _invocationList;
}
```

`System.MulticastDelegate` 从其父类 `System.Delegate` 获得额外的功能。以下是该类定义的部分快照：

```csharp
public abstract class Delegate : ICloneable, ISerializable
{
    // Methods to interact with the list of functions.
    public static Delegate Combine(params Delegate[] delegates);
    public static Delegate Combine(Delegate a, Delegate b);
    public static Delegate Remove(
        Delegate source, Delegate value);
    public static Delegate RemoveAll(
        Delegate source, Delegate value);

    // Overloaded operators.
    public static bool operator ==(Delegate d1, Delegate d2);
    public static bool operator !=(Delegate d1, Delegate d2);

    // Properties that expose the delegate target.
    public MethodInfo Method { get; }
    public object Target { get; }
}
```

现在，请理解你永远不能在代码中直接派生自这些基类（这样做会导致编译器错误）。然而，当你使用 `delegate` 关键字时，你间接创建了一个“是一个” `MulticastDelegate` 的类。表 12-1 记录了所有委托类型共有的核心成员。

**表 12-1.** `System.MulticastDelegate`/`System.Delegate` 的精选成员

| 成员 | 含义 |
|------|------|
| `Method` | 此属性返回一个 `System.Reflection.MethodInfo` 对象，该对象... |
| `Target` | 如果被调用的方法是在对象级别定义的（而不是静态方法），`Target`返回一个对象，该对象表示由委托维护的方法。如果`Target`返回的值等于`null`，则被调用的方法是静态成员。 |
| `Combine()` | 此静态方法将一个方法添加到委托维护的列表中。在 C# 中，你可以使用重载的`+=`运算符作为简写符号来触发此方法。 |
| `GetInvocationList()` | 此方法返回一个`System.Delegate`对象数组，每个对象表示一个可能被调用的方法。 |
| `Remove()` / `RemoveAll()` | 这些静态方法从委托的调用列表中移除一个方法（或所有方法）。在 C# 中，`Remove()`方法可以通过使用重载的`-=`运算符间接调用。 |

## 最简单的委托示例

可以肯定的是，委托在第一次遇到时可能会引起一些混淆。因此，为了开始讨论，让我们看一个简单的控制台应用程序（名为`SimpleDelegate`），它使用了你之前见过的`BinaryOp`委托类型。以下是完整代码，随后进行分析：

```csharp
//SimpleMath.cs

namespace SimpleDelegate;

// This class contains methods BinaryOp will
// point to.

public class SimpleMath
{
    public static int Add(int x, int y) => x + y;
    public static int Subtract(int x, int y) => x - y;
}

//Program.cs

using SimpleDelegate;

Console.WriteLine("***** Simple Delegate Example *****\n");

// Create a BinaryOp delegate object that
// "points to" SimpleMath.Add().
BinaryOp b = new BinaryOp(SimpleMath.Add);

// Invoke Add() method indirectly using delegate object.
Console.WriteLine("10 + 10 is {0}", b(10, 10));

Console.ReadLine();
```

第 12 章 ■ 委托、事件和 Lambda 表达式

// 附加类型定义必须放在顶层语句的末尾

// 此委托可以指向任何方法，

// 该方法接受两个整数并返回一个整数。

public delegate int BinaryOp(int x, int y);

■ **注意** 回顾第[3](https://doi.org/10.1007/978-1-4842-7869-7_3)章，附加类型声明（在此示例中为`BinaryOp`委托）必须放在所有顶层语句之后。

再次注意`BinaryOp`委托类型声明的格式；它指定`BinaryOp`委托对象可以指向任何接受两个整数并返回一个整数的方法（被指向的方法的实际名称无关紧要）。在这里，你创建了一个名为`SimpleMath`的类，它定义了两个与`BinaryOp`委托所定义模式匹配的静态方法。

当你想要将目标方法分配给给定的委托对象时，只需将方法名称传递给委托的构造函数。

```csharp
// Create a BinaryOp delegate object that
// "points to" SimpleMath.Add().
BinaryOp b = new BinaryOp(SimpleMath.Add);
```

此时，你可以使用看起来像直接函数调用的语法来调用被指向的成员。

```csharp
// Invoke() is really called here!
Console.WriteLine("10 + 10 is {0}", b(10, 10));
```

在底层，运行时会在你的`MulticastDelegate`派生类上调用编译器生成的`Invoke()`方法。如果你在`ildasm.exe`中打开程序集并检查`Main()`方法中的 CIL 代码，可以自行验证这一点。

```cil
.method private hidebysig static void '<Main>$'(string[] args) cil managed
{
    ...
    callvirt instance int32 BinaryOp::Invoke(int32, int32)
}
```

C# 不要求你在代码库中显式调用`Invoke()`。因为`BinaryOp`可以指向接受两个参数的方法，所以以下代码语句也是允许的：

```csharp
Console.WriteLine("10 + 10 is {0}", b.Invoke(10, 10));
```

回想一下，.NET 委托是类型安全的。因此，如果你尝试创建一个指向不匹配模式的方法的委托对象，将会收到编译时错误。为了说明这一点，假设`SimpleMath`类现在定义了一个名为`SquareNumber()`的额外方法，该方法接受一个整数作为输入。

```csharp
public class SimpleMath
{
    public static int SquareNumber(int a) => a * a;
}
```