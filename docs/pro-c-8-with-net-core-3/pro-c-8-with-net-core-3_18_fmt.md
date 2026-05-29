# 12. 委托、事件和 Lambda 表达式

到目前为止，在本书中，你开发的大多数应用程序都是在 `Main()` 中添加了各种代码片段，这些代码以某种方式向给定对象发送请求。然而，许多应用程序要求对象能够使用回调机制与创建它的实体进行反向通信。虽然回调机制可以在任何应用程序中使用，但它们对于图形用户界面尤其关键，因为控件（例如按钮）需要在正确的条件下（当按钮被点击时，当鼠标进入按钮表面时等）调用外部方法。

在 .NET Core 平台下，`委托`类型是在应用程序中定义和响应回调的首选方式。本质上，.NET Core `委托`类型是一种类型安全的对象，它“指向”一个方法或一个方法列表，这些方法可以在以后被调用。然而，与传统的 C++ 函数指针不同，委托是内置支持多播的类。

**注意**

在 .NET 的早期版本中，委托使用 `BeginInvoke`/`EndInvoke` 公开了异步方法调用。虽然编译器仍然会生成这些方法，但 .NET Core 不支持它们。这是因为委托使用的 `IAsyncResult`/`BeginInvoke` 模式已被基于任务的异步模式所取代。有关异步执行的更多信息，请参见第 15 章。

在本章中，你将学习如何创建和操作委托类型，然后你将研究 C# 的 `event` 关键字，它简化了使用委托类型的过程。在此过程中，你还将研究 C# 中几个以委托和事件为中心的语言特性，包括匿名方法和方法组转换。

我将通过研究 `lambda 表达式` 来结束本章。使用 C# `lambda` 运算符 (`=>`)，你可以在需要强类型委托的任何地方指定一个代码语句块（以及传递给这些代码语句的参数）。正如你将看到的，`lambda` 表达式不过是一个伪装起来的匿名方法，它提供了一种使用委托的简化方法。此外，从 .NET 4.6 及更高版本开始，同样的操作也可以用于使用简洁的语法来实现单语句方法或属性。

## 理解委托类型

在正式定义委托之前，让我们先获得一些视角。历史上，Windows API 频繁使用 C 风格的函数指针来创建称为`回调函数`（或简称为`回调`）的实体。通过使用回调，程序员能够配置一个函数向应用程序中的另一个函数报告（回调）。通过这种方法，Windows 开发人员能够处理按钮点击、鼠标移动、菜单选择以及内存中两个实体之间的一般双向通信。

在 .NET 和 .NET Core 框架中，回调是通过使用`委托`以类型安全和面向对象的方式完成的。本质上，委托是一种类型安全的对象，它指向应用程序中的另一个方法（或可能是一个方法列表），并且可以在以后被调用。具体来说，委托维护三个重要的信息：

- 它所调用的方法的`地址`

- 该方法的`参数`（如果有的话）

- 该方法的`返回类型`（如果有的话）

**注意**

.NET Core 委托可以指向静态方法或实例方法。

在创建委托对象并为其提供必要的信息后，它可以在运行时动态调用它所指向的方法。

### 在 C# 中定义委托类型

在 C# 中创建委托类型时，需要使用 `delegate` 关键字。委托类型的名称可以任意指定。但是，必须将委托定义为与其将要指向的方法签名相匹配。例如，以下委托类型（名为 `BinaryOp`）可以指向任何返回整数且接受两个整数作为输入参数的方法（本章稍后你将亲自构建并使用此委托，请耐心等待）：

```
// 此委托可以指向任何
// 接受两个整数并返回整数的方法。
public delegate int BinaryOp(int x, int y);
```

当 C# 编译器处理委托类型时，会自动生成一个派生自 `System.MulticastDelegate` 的密封类。该类（连同其基类 `System.Delegate`）提供了必要的底层结构，使委托能够持有一个方法列表，以便在稍后调用。例如，如果使用 `ildasm.exe` 检查 `BinaryOp` 委托，你将看到如下详细信息（如果你想亲自验证，稍后即可构建此完整示例）：

```
// -------------------------------------------------------
//     TypDefName: SimpleDelegate.BinaryOp
//     Extends   : System.MulticastDelegate
//     Method #1
//     -------------------------------------------------------
//             MethodName: .ctor
//             ReturnType: Void
//             2 Arguments
//                     Argument #1:  Object
//                     Argument #2:  I (native int)
//     Method #2 (06000002)
//     -------------------------------------------------------
//             MethodName: Invoke
//             ReturnType: I4 (int32)
//             2 Arguments
//                     Argument #1:  I4 (int32)
//                     Argument #2:  I4 (int32)
//
//     Method #3
//     -------------------------------------------------------
//             MethodName: BeginInvoke
//             ReturnType: Class System.IAsyncResult
//             4 Arguments
//                     Argument #1:  I4 (int32)
//                     Argument #2:  I4 (int32)
//                     Argument #3:  Class System.AsyncCallback
//                     Argument #4:  Object
//
//     Method #4
//     -------------------------------------------------------
//             MethodName: EndInvoke
//             ReturnType: I4 (int32)
//             1 Arguments
//                     Argument #1:  Class System.IAsyncResult
```

如你所见，编译器生成的 `BinaryOp` 类定义了三个公共方法。`Invoke()` 是 .NET Core 中的关键方法，因为它用于以同步方式调用委托对象所维护的每个方法，这意味着调用方必须等待调用完成才能继续执行。奇怪的是，同步的 `Invoke()` 方法可能不需要从 C# 代码中显式调用。稍后你将看到，当你使用适当的 C# 语法时，`Invoke()` 会在幕后被调用。

**注意**

虽然 `BeginInvoke()` 和 `EndInvoke()` 方法会被生成，但在 .NET Core 下运行代码时，它们并不受支持。这可能会令人沮丧，因为如果你使用它们，不会收到编译器错误，但会收到运行时错误。

那么，编译器究竟是如何知道如何定义 `Invoke()` 方法的呢？要理解这个过程，以下是编译器生成的 `BinaryOp` 类类型的核心部分（粗斜体标记了由定义的委托类型指定的项）：

```
sealed class BinaryOp : System.MulticastDelegate
{
public int Invoke(int x, int y);
}
```

首先，请注意为 `Invoke()` 方法定义的参数和返回类型与 `BinaryOp` 委托的定义完全匹配。

让我们再看一个例子。假设你定义了一个委托类型，它可以指向任何返回 `string` 并接收三个 `System.Boolean` 输入参数的方法。

```
public delegate string MyDelegate (bool a, bool b, bool c);
```

这次，编译器生成的类分解如下：

```
sealed class MyDelegate : System.MulticastDelegate
{
public string Invoke(bool a, bool b, bool c);
}
```

委托也可以“指向”包含任意数量 `out` 或 `ref` 参数（以及使用 `params` 关键字标记的数组参数）的方法。例如，假设有以下委托类型：

# C# 委托类型详解

```csharp
public delegate string MyOtherDelegate(
out bool a, ref bool b, int c);
```

`Invoke()` 方法的签名与你预期的一致。

总结一下，C# 委托类型定义会生成一个密封类，其中包含一个编译器生成的方法，该方法的参数和返回类型基于委托的声明。以下伪代码近似描述了基本模式：

```csharp
// 这只是伪代码！
public sealed class DelegateName : System.MulticastDelegate
{
    public delegateReturnValue Invoke(allDelegateInputRefAndOutParams);
}
```

### `System.MulticastDelegate` 和 `System.Delegate` 基类

因此，当你使用 C# 的 `delegate` 关键字构建类型时，实际上是在间接声明一个派生自 `System.MulticastDelegate` 的类类型。该类为其派生类提供了对一个列表的访问权限，该列表包含委托对象所维护的方法的地址，此外还提供了若干额外方法（以及一些重载运算符）用于与调用列表进行交互。以下是 `System.MulticastDelegate` 的部分成员：

```csharp
public abstract class MulticastDelegate : Delegate
{
    // 返回“指向”的方法列表。
    public sealed override Delegate[] GetInvocationList();
    // 重载运算符。
    public static bool operator ==
        (MulticastDelegate d1, MulticastDelegate d2);
    public static bool operator !=
        (MulticastDelegate d1, MulticastDelegate d2);
    // 内部用于管理委托所维护的方法列表。
    private IntPtr _invocationCount;
    private object _invocationList;
}
```

`System.MulticastDelegate` 从其父类 `System.Delegate` 中获得了额外的功能。以下是该类定义的部分概览：

```csharp
public abstract class Delegate : ICloneable, ISerializable
{
    // 用于与函数列表交互的方法。
    public static Delegate Combine(params Delegate[] delegates);
    public static Delegate Combine(Delegate a, Delegate b);
    public static Delegate Remove(
        Delegate source, Delegate value);
    public static Delegate RemoveAll(
        Delegate source, Delegate value);
    // 重载运算符。
    public static bool operator ==(Delegate d1, Delegate d2);
    public static bool operator !=(Delegate d1, Delegate d2);
    // 公开委托目标的属性。
    public MethodInfo Method { get; }
    public object Target { get; }
}
```

现在，请理解你永远无法在代码中直接派生自这些基类（这样做会导致编译器错误）。然而，当你使用 `delegate` 关键字时，你间接创建了一个“属于”`MulticastDelegate` 的类。表 12-1 记录了所有委托类型共有的核心成员。

**表 12-1.** `System.MulticastDelegate`/`System.Delegate` 的部分成员

| **成员** | **含义** |
| --- | --- |
| `Method` | 此属性返回一个 `System.Reflection.MethodInfo` 对象，该对象表示委托所维护的静态方法的详细信息。 |
| `Target` | 如果要调用的方法是在对象级别定义的（而非静态方法），则 `Target` 返回一个对象，该对象表示委托所维护的方法。如果 `Target` 返回的值等于 `null`，则要调用的方法是一个静态成员。 |
| `Combine()` | 此静态方法将一个方法添加到委托所维护的列表中。在 C# 中，你可以使用重载的 `+=` 运算符作为简写形式来触发此方法。 |
| `GetInvocationList()` | 此方法返回一个 `System.Delegate` 对象数组，每个对象代表一个可能被调用的特定方法。 |
| `Remove()` `RemoveAll()` | 这些静态方法从委托的调用列表中移除一个方法（或所有方法）。在 C# 中，可以使用重载的 `-=` 运算符间接调用 `Remove()` 方法。 |

### 最简单的委托示例

毫无疑问，委托在初次接触时可能会引起一些困惑。因此，为了开个好头，让我们来看一个简单的控制台应用程序（名为 `SimpleDelegate`），它使用了你之前见过的 `BinaryOp` 委托类型。以下是完整代码，随后进行分析：

```csharp
namespace SimpleDelegate
{
    // 此委托可以指向任何
    // 接受两个整数并返回一个整数的方法。
    public delegate int BinaryOp(int x, int y);

    // 此类包含 BinaryOp 将指向的方法。
    public class SimpleMath
    {
        public static int Add(int x, int y) => x + y;
        public static int Subtract(int x, int y) => x - y;
    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** 简单委托示例 *****\n");

            // 创建一个 BinaryOp 委托对象，
            // 该对象“指向” SimpleMath.Add()。
            BinaryOp b = new BinaryOp(SimpleMath.Add);

            // 使用委托对象间接调用 Add() 方法。
            Console.WriteLine("10 + 10 的结果是 {0}", b(10, 10));
            Console.ReadLine();
        }
    }
}
```

再次注意 `BinaryOp` 委托类型声明的格式；它指定 `BinaryOp` 委托对象可以指向任何接受两个整数并返回一个整数的方法（所指向方法的实际名称无关紧要）。在这里，你创建了一个名为 `SimpleMath` 的类，它定义了两个与 `BinaryOp` 委托所定义模式相匹配的静态方法。

当你想要将目标方法分配给一个给定的委托对象时，只需将方法名称传递给委托的构造函数即可。

```csharp
// 创建一个 BinaryOp 委托对象，
// 该对象“指向” SimpleMath.Add()。
BinaryOp b = new BinaryOp(SimpleMath.Add);
```

此时，你可以使用看起来像直接函数调用的语法来调用所指向的成员。

```csharp
// 这里实际上调用了 Invoke()！
Console.WriteLine("10 + 10 的结果是 {0}", b(10, 10));
```

在底层，运行时实际上会调用你派生自 `MulticastDelegate` 的类上由编译器生成的 `Invoke()` 方法。如果你在 `ildasm.exe` 中打开程序集并检查 `Main()` 方法中的 CIL 代码，就可以自行验证这一点。

```csharp
.method private hidebysig static void Main(string[] args) cil managed
{
    ...
    callvirt   instance int32 SimpleDelegate.BinaryOp::Invoke(int32, int32)
}
```

# C# 委托详解

C# 并不要求你在代码库中显式调用 `Invoke()`。由于 `BinaryOp` 可以指向接受两个参数的方法，因此以下代码语句也是允许的：

```csharp
Console.WriteLine("10 + 10 的结果是 {0}", b.Invoke(10, 10));
```

请记住，.NET Core 委托是类型安全的。因此，如果你尝试创建一个指向与模式不匹配的方法的委托对象，将会收到编译时错误。为了说明这一点，假设 `SimpleMath` 类现在定义了一个名为 `SquareNumber()` 的额外方法，该方法接受一个整数作为输入。

```csharp
public class SimpleMath
{
    public static int SquareNumber(int a) => a * a;
}
```

鉴于 `BinaryOp` 委托只能指向接受两个整数并返回一个整数的方法，以下代码是非法的，并且无法编译：

```csharp
// 编译器错误！方法不匹配委托模式！
BinaryOp b2 = new BinaryOp(SimpleMath.SquareNumber);
```

## 探究委托对象

让我们通过在当前示例的 `Program` 类中创建一个静态方法（名为 `DisplayDelegateInfo()`）来增加一些趣味性。该方法将打印出委托对象所维护的方法名称，以及定义该方法的类名。为此，你需要遍历由 `GetInvocationList()` 返回的 `System.Delegate` 数组，并调用每个对象的 `Target` 和 `Method` 属性。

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

假设你已经更新了 `Main()` 方法，使其实际调用这个新的辅助方法，如下所示：

```csharp
BinaryOp b = new BinaryOp(SimpleMath.Add);
DisplayDelegateInfo(b);
```

你会发现输出如下所示：

```
***** 简单委托示例 *****
方法名称: Int32 Add(Int32, Int32)
类型名称:
10 + 10 是 20
```

请注意，在调用 `Target` 属性时，目标类（`SimpleMath`）的名称当前并未显示。原因在于你的 `BinaryOp` 委托指向的是一个静态方法，因此没有可供引用的对象！然而，如果你将 `Add()` 和 `Subtract()` 方法改为非静态（只需删除 `static` 关键字），就可以创建 `SimpleMath` 类的实例，并使用对象引用来指定要调用的方法。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 简单委托示例 *****\n");
    // 委托也可以指向实例方法。
    SimpleMath m = new SimpleMath();
    BinaryOp b = new BinaryOp(m.Add);
    // 显示此对象的信息。
    DisplayDelegateInfo(b);
    Console.WriteLine("10 + 10 是 {0}", b(10, 10));
    Console.ReadLine();
}
```

在这种情况下，你会发现输出如下所示：

```
***** 简单委托示例 *****
方法名称: Int32 Add(Int32, Int32)
类型名称: SimpleDelegate.SimpleMath
10 + 10 是 20
```

## 使用委托发送对象状态通知

显然，之前的 `SimpleDelegate` 示例本质上只是纯粹用于说明，因为仅仅为了相加两个数字而定义一个委托并没有令人信服的理由。为了提供更实际的委托类型用法，让我们使用委托来定义一个 `Car` 类，该类能够将其当前的引擎状态通知给外部实体。为此，你将采取以下步骤：

1. 定义一个新的委托类型，用于向调用者发送通知。
2. 在 `Car` 类中声明一个该委托类型的成员变量。
3. 在 `Car` 上创建一个辅助函数，允许调用者指定要回调的方法。
4. 实现 `Accelerate()` 方法，使其在正确的条件下调用委托的调用列表。

首先，创建一个名为 `CarDelegate` 的新控制台应用程序项目。现在，定义一个初始状态如下的新 `Car` 类：

```csharp
public class Car
{
    // 内部状态数据。
    public int CurrentSpeed { get; set; }
    public int MaxSpeed { get; set; } = 100;
    public string PetName { get; set; }
    // 汽车是否报废？
    private bool _carIsDead;
    // 类构造函数。
    public Car() {}
    public Car(string name, int maxSp, int currSp)
    {
        CurrentSpeed = currSp;
        MaxSpeed = maxSp;
        PetName = name;
    }
}
```

现在，考虑以下更新，这些更新解决了前三个要点：

```csharp
public class Car
{
    ...
    // 1) 定义一个委托类型。
    public delegate void CarEngineHandler(string msgForCaller);
    // 2) 定义一个该委托类型的成员变量。
    private CarEngineHandler _listOfHandlers;
    // 3) 为调用者添加注册函数。
    public void RegisterWithCarEngine(CarEngineHandler methodToCall)
    {
        _listOfHandlers = methodToCall;
    }
}
```

请注意，在此示例中，你直接在 `Car` 类的作用域内定义了委托类型，这当然不是必需的，但有助于强化委托与此特定类自然协作的理念。委托类型 `CarEngineHandler` 可以指向任何接受单个 `string` 作为输入并返回 `void` 的方法。

接下来，请注意你声明了一个委托类型的私有成员变量（名为 `_listOfHandlers`）和一个辅助函数（名为 `RegisterWithCarEngine()`），该函数允许调用者将一个方法分配给委托的调用列表。

> **注意**
> 严格来说，你可以将委托成员变量定义为 public，从而避免创建额外的注册方法。然而，通过将委托成员变量定义为 private，你强制实施了封装服务，并提供了更类型安全的解决方案。在本章后面讨论 C# 的 `event` 关键字时，你将重新审视公共委托成员变量的风险。

此时，你需要创建 `Accelerate()` 方法。回想一下，这里的要点是允许 `Car` 对象向任何已订阅的监听器发送与引擎相关的消息。以下是更新内容：

```csharp
// 4) 实现 Accelerate() 方法，使其在正确的条件下
//    调用委托的调用列表。
public void Accelerate(int delta)
{
    // 如果这辆车“报废了”，发送报废消息。
    if (_carIsDead)
    {
        _listOfHandlers?.Invoke("抱歉，这辆车已经报废了...");
    }
    else
    {
        CurrentSpeed += delta;
        // 这辆车是否“快要报废了”？
        if (10 == (MaxSpeed - CurrentSpeed))
        {
            _listOfHandlers?.Invoke("小心点，伙计！要爆炸了！");
        }
        if (CurrentSpeed >= MaxSpeed)
        {
            _carIsDead = true;
        }
        else
        {
            Console.WriteLine("当前速度 = {0}", CurrentSpeed);
        }
    }
}
```

请注意，在尝试调用由`_listOfHandlers`成员变量维护的方法时，你使用了`null`传播语法。原因在于，调用者需要通过调用`RegisterWithCarEngine()`辅助方法来分配这些对象。如果调用者没有调用此方法，而你尝试调用委托的调用列表，则会在运行时触发`NullReferenceException`。现在你已经建立了委托基础设施，请观察对`Program`类的更新：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("** 委托作为事件启用器 **\n");
        // 首先，创建一个 Car 对象。
        Car c1 = new Car("SlugBug", 100, 10);
        // 现在，告诉汽车当它想要向我们发送消息时
        // 应该调用哪个方法。
        c1.RegisterWithCarEngine(
            new Car.CarEngineHandler(OnCarEngineEvent));
        // 加速（这将触发事件）。
        Console.WriteLine("***** 加速中 *****");
        for (int i = 0; i < 6; i++)
        {
            c1.Accelerate(20);
        }
        Console.ReadLine();
    }
    // 这是 Car 对象将回调的方法。
    public static void OnCarEngineEvent(string msg)
    {
        Console.WriteLine("\n***** 来自汽车对象的消息 *****");
        Console.WriteLine("=> {0}", msg);
        Console.WriteLine("********************\n");
    }
}
```

`Main()`方法首先简单地创建一个新的`Car`对象。由于你希望监听引擎事件，下一步是调用你的自定义注册函数`RegisterWithCarEngine()`。回想一下，此方法期望接收一个嵌套的`CarEngineHandler`委托的实例，并且与任何委托一样，你需要将“要指向的方法”指定为构造函数参数。此示例中的技巧在于，所涉及的方法位于`Program`类中！再次注意，`OnCarEngineEvent()`方法与相关委托完全匹配，因为它接受一个`string`作为输入并返回`void`。考虑当前示例的输出：

```
***** 委托作为事件启用器 *****
***** 加速中 *****
当前速度 = 30
当前速度 = 50
当前速度 = 70
***** 来自汽车对象的消息 *****
=> 小心点，伙计！要爆炸了！
***********************************
当前速度 = 90
***** 来自汽车对象的消息 *****
=> 抱歉，这辆车已经报废了...
***********************************
```

### 启用多播

回顾一下，.NET Core 委托具有内置的`多播`能力。换句话说，一个委托对象可以维护一个要调用的方法列表，而不仅仅是单个方法。当你想要向委托对象添加多个方法时，只需使用重载的`+=`运算符，而不是直接赋值。要在`Car`类上启用多播，你可以像这样更新`RegisterWithCarEngine()`方法：

```
public class Car
{
// 现在支持多播！
// 注意我们现在使用的是 += 运算符，而不是
// 赋值运算符 (=)。
public void RegisterWithCarEngine(
CarEngineHandler methodToCall)
{
_listOfHandlers += methodToCall;
}
...
}
```

当你在委托对象上使用`+=`运算符时，编译器会将其解析为对静态`Delegate.Combine()`方法的调用。实际上，你也可以直接调用`Delegate.Combine()`；然而，`+=`运算符提供了一种更简单的替代方案。无需修改你当前的`RegisterWithCarEngine()`方法，但这里有一个使用`Delegate.Combine()`而非`+=`运算符的示例：

```
public void RegisterWithCarEngine( CarEngineHandler methodToCall )
{
if (_listOfHandlers == null)
{
_listOfHandlers = methodToCall;
}
else
{
_listOfHandlers =
Delegate.Combine(_listOfHandlers, methodToCall)
as CarEngineHandler;
}
}
```

无论如何，调用者现在可以为同一个回调通知注册多个目标。这里，第二个处理程序将传入的消息转换为大写，仅用于显示目的：

```
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** 委托作为事件启用器 *****\n");
// 首先，创建一个 Car 对象。
Car c1 = new Car("SlugBug", 100, 10);
// 为通知注册多个目标。
c1.RegisterWithCarEngine(
new Car.CarEngineHandler(OnCarEngineEvent));
c1.RegisterWithCarEngine(
new Car.CarEngineHandler(OnCarEngineEvent2));
// 加速（这将触发事件）。
Console.WriteLine("***** 加速中 *****");
for (int i = 0; i < 6; i++)
{
c1.Accelerate(20);
}
Console.ReadLine();
}
public static void OnCarEngineEvent(string msg)
{
Console.WriteLine("=> {0}", msg);
Console.WriteLine("*********************************\n");
}
public static void OnCarEngineEvent2(string msg)
{
Console.WriteLine("=> {0}", msg.ToUpper());
}
}
```

### 从委托的调用列表中移除目标

`Delegate`类还定义了一个静态的`Remove()`方法，允许调用者动态地从委托对象的调用列表中移除一个方法。这使得调用者可以在运行时轻松地“取消订阅”某个通知。虽然你可以直接在代码中调用`Delegate.Remove()`，但C#开发者可以使用`-=`运算符作为便捷的简写符号。让我们为`Car`类添加一个新方法，允许调用者从调用列表中移除一个方法。

```
public class Car
{
...
public void UnRegisterWithCarEngine(CarEngineHandler methodToCall)
{
_listOfHandlers -= methodToCall;
}
}
```

通过对`Car`类进行当前更新，你可以通过如下更新`Main()`方法来停止接收第二个处理程序的引擎通知：

```
static void Main(string[] args)
{
Console.WriteLine("***** 委托作为事件启用器 *****\n");
// 首先，创建一个 Car 对象。
Car c1 = new Car("SlugBug", 100, 10);
c1.RegisterWithCarEngine(
new Car.CarEngineHandler(OnCarEngineEvent));
// 这次，保留委托对象，
// 以便稍后取消注册。
Car.CarEngineHandler handler2 =
new Car.CarEngineHandler(OnCarEngineEvent2);
c1.RegisterWithCarEngine(handler2);
// 加速（这将触发事件）。
Console.WriteLine("***** 加速中 *****");
for (int i = 0; i < 6; i++)
{
c1.Accelerate(20);
}
// 从第二个处理程序取消注册。
c1.UnRegisterWithCarEngine(handler2);
// 我们将不再看到“大写”消息！
Console.WriteLine("***** 加速中 *****");
for (int i = 0; i < 6; i++)
{
c1.Accelerate(20);
}
Console.ReadLine();
}
```

`Main()` 中的一个区别是，这次你创建了一个 `Car.CarEngineHandler` 对象并将其存储在一个局部变量中，以便稍后可以使用此对象取消注册通知。因此，当你第二次加速 `Car` 对象时，你将不再看到传入消息数据的大写版本，因为你已从委托的调用列表中移除了这个目标。

## 方法组转换语法

在之前的 `CarDelegate` 示例中，你显式创建了 `Car.CarEngineHandler` 委托对象的实例来注册和取消注册引擎通知。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 委托作为事件启用器 *****\n");
    Car c1 = new Car("SlugBug", 100, 10);
    c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));
    Car.CarEngineHandler handler2 =
        new Car.CarEngineHandler(OnCarEngineEvent2);
    c1.RegisterWithCarEngine(handler2);
    ...
}
```

可以肯定的是，如果你需要调用 `MulticastDelegate` 或 `Delegate` 的任何继承成员，手动创建委托变量是最直接的方式。然而，在大多数情况下，你实际上并不需要保留委托对象。相反，你通常只需要使用委托对象将方法名称作为构造函数参数传入。

作为一种简化，C# 提供了一种称为`方法组转换`的快捷方式。此功能允许你在调用接受委托作为参数的方法时，直接提供方法名称，而不是委托对象。

**注意**

正如你将在本章后面看到的，你也可以使用`方法组转换`语法来简化如何注册 C# 事件。

为了说明，请考虑对 `Program` 类进行以下更新，它使用`方法组转换`来注册和取消注册引擎通知：

```csharp
static void Main(string[] args)
{
    ...
    Console.WriteLine("***** 方法组转换 *****\n");
    Car c2 = new Car();
    // 注册简单的方法名称。
    c2.RegisterWithCarEngine(OnCarEngineEvent);
    Console.WriteLine("***** 加速中 *****");
    for (int i = 0; i < 6; i++)
    {
        c2.Accelerate(20);
    }
    // 取消注册简单的方法名称。
    c2.UnRegisterWithCarEngine(OnCarEngineEvent);
    // 不再有通知！
    for (int i = 0; i < 6; i++)
    {
        c2.Accelerate(20);
    }
    Console.ReadLine();
}
```

请注意，你没有直接分配关联的委托对象，而只是指定了一个与委托期望签名匹配的方法（在本例中，是一个返回 `void` 并接受单个 `string` 的方法）。要理解的是，C# 编译器仍然在确保类型安全。因此，如果 `OnCarEngineEvent()` 方法不接受 `string` 且不返回 `void`，你将会收到一个编译器错误。

## 理解泛型委托

在第 10 章中，我提到 C#允许你定义泛型委托类型。例如，假设你想定义一个委托类型，它可以调用任何返回`void`且接收单个参数的方法。如果涉及的参数可能不同，你可以使用类型参数来建模。为了说明这一点，请考虑在一个名为`GenericDelegate`的新控制台应用程序项目中的以下代码：

```csharp
namespace GenericDelegate
{
    // 这个泛型委托可以表示任何
    // 返回 void 且接收单个 T 类型参数的方法。
    public delegate void MyGenericDelegate<T>(T arg);

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** 泛型委托 *****\n");

            // 注册目标。
            MyGenericDelegate<string> strTarget =
                new MyGenericDelegate<string>(StringTarget);
            strTarget("一些字符串数据");

            // 使用方法组转换语法
            MyGenericDelegate<int> intTarget = IntTarget;
            intTarget(9);

            Console.ReadLine();
        }

        static void StringTarget(string arg)
        {
            Console.WriteLine("参数的大写形式是: {0}", arg.ToUpper());
        }

        static void IntTarget(int arg)
        {
            Console.WriteLine("++arg 的值是: {0}", ++arg);
        }
    }
}
```

请注意，`MyGenericDelegate<T>`定义了一个类型参数，该参数表示要传递给委托目标的参数。在创建此类型的实例时，你需要指定类型参数的值以及委托将调用的方法名称。因此，如果你指定了字符串类型，则需要向目标方法发送一个字符串值。

```csharp
// 创建 MyGenericDelegate<T> 的实例
// 类型参数为 string。
MyGenericDelegate<string> strTarget = StringTarget;
strTarget("一些字符串数据");
```

鉴于`strTarget`对象的格式，`StringTarget()`方法现在必须接收一个字符串作为参数。

```csharp
static void StringTarget(string arg)
{
    Console.WriteLine(
        "参数的大写形式是: {0}", arg.ToUpper());
}
```

### 泛型 `Action<>` 和 `Func<>` 委托

在本章中，你已经看到，当你想在应用程序中使用委托来实现回调时，通常遵循以下步骤：

1. 定义一个与所指向方法格式匹配的自定义委托。
2. 创建自定义委托的实例，将方法名称作为构造函数参数传入。
3. 通过对委托对象调用 `Invoke()` 来间接调用该方法。

采用这种方法时，你通常会得到许多自定义委托，这些委托可能除了当前任务之外永远不会被使用（例如，`MyGenericDelegate<T>`、`CarEngineHandler` 等）。虽然你的项目确实可能需要一个自定义的、具有唯一`名称`的委托类型，但其他时候，委托类型的实际`名称`并不重要。在许多情况下，你只是想要“某个委托”，它接收一组参数，并且可能有一个非 `void` 的返回值。在这些情况下，你可以使用框架内置的 `Action<>` 和 `Func<>` 委托类型。为了说明它们的实用性，创建一个名为 `ActionAndFuncDelegates` 的新控制台应用程序项目。

泛型 `Action<>` 委托定义在 `System` 命名空间中，你可以使用这个泛型委托来“指向”一个最多接收 *16 个参数*（这应该足够了！）并返回 `void` 的方法。现在回想一下，因为 `Action<>` 是一个泛型委托，你还需要指定每个参数的基础类型。

更新你的 `Program` 类，定义一个接收三个（或更多）独特参数的新静态方法。示例如下：

```csharp
// 这是 Action 委托的一个目标。
static void DisplayMessage(string msg, ConsoleColor txtColor, int printCount)
{
    // 设置控制台文本的颜色。
    ConsoleColor previous = Console.ForegroundColor;
    Console.ForegroundColor = txtColor;

    for (int i = 0; i < printCount; i++)
    {
        Console.WriteLine(msg);
    }

    // 恢复颜色。
    Console.ForegroundColor = previous;
}
```

现在，你无需手动构建自定义委托来将程序流程传递给 `DisplayMessage()` 方法，而是可以直接使用现成的 `Action<>` 委托，如下所示：

## 使用 Action 和 Func 的乐趣

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Action 和 Func 的乐趣 *****");

    // 使用 Action 委托指向 DisplayMessage。
    Action<string, ConsoleColor, int> actionTarget =
        DisplayMessage;
    actionTarget("Action 消息!", ConsoleColor.Yellow, 5);

    Console.ReadLine();
}
```

如你所见，使用 `Action<>` 委托省去了你定义自定义委托类型的麻烦。但是，请记住，`Action<>` 委托类型只能指向返回 `void` 的方法。如果你想指向一个有返回值的方法（并且不想自己编写自定义委托），你可以使用 `Func<>`。

泛型 `Func<>` 委托可以指向那些（像 `Action<>` 一样）最多接收 16 个参数并具有自定义返回值的方法。为了说明这一点，将以下新方法添加到 `Program` 类中：

```csharp
// Func 委托的目标。
static int Add(int x, int y)
{
    return x + y;
}
```

在本章前面，我让你构建了一个自定义的 `BinaryOp` 委托来“指向”加法和减法方法。但是，你可以使用一个接收总共三个类型参数的 `Func<>` 版本来简化你的工作。请注意，`Func<>` 的*最后一个*类型参数*始终*是方法的返回值。为了巩固这一点，假设 `Program` 类还定义了以下方法：

```csharp
static string SumToString(int x, int y)
{
    return (x + y).ToString();
}
```

现在，`Main()` 方法可以像这样调用这些方法：

```csharp
Func<int, int, int> funcTarget = Add;
int result = funcTarget.Invoke(40, 40);
Console.WriteLine("40 + 40 = {0}", result);

Func<int, int, string> funcTarget2 = SumToString;
string sum = funcTarget2(90, 300);
Console.WriteLine(sum);
```

无论如何，鉴于 `Action<>` 和 `Func<>` 可以省去你手动定义自定义委托的步骤，你可能会想是否应该一直使用它们。答案，就像编程的许多方面一样，是“视情况而定”。在许多情况下，`Action<>` 和 `Func<>` 将是首选方案（并非双关语）。但是，如果你需要一个具有自定义名称的委托，并且你认为该名称有助于更好地捕捉你的问题领域，那么构建一个自定义委托就像编写一行代码语句一样简单。在本书的剩余部分，你将看到这两种方法。

**注意**

许多重要的 .NET Core API 都大量使用了 `Action<>` 和 `Func<>` 委托，包括并行编程框架和 LINQ（以及其他）。

至此，我们对委托类型的初步介绍就结束了。接下来，让我们继续讨论 C# `event` 关键字的相关主题。

## 理解 C# 事件

`委托`是相当有趣的构造，因为它们使内存中的对象能够进行双向通信。然而，直接使用原始`委托`可能需要创建一些样板代码（定义`委托`、声明必要的成员变量、创建自定义注册和注销方法以保持封装性等）。

此外，当你在应用程序中直接使用原始`委托`作为回调机制时，如果你没有将类的`委托`成员变量定义为私有，调用者将可以直接访问`委托`对象。在这种情况下，调用者可以将变量重新赋值给一个新的`委托`对象（实际上会删除当前要调用的函数列表），更糟糕的是，调用者将能够直接调用`委托`的调用列表。为了说明这个问题，请考虑对之前 `CarDelegate` 示例中的 `Car` 类进行如下重写（和简化）：

```csharp
public class Car
{
    public delegate void CarEngineHandler(string msgForCaller);
    // 现在是公共成员！
    public CarEngineHandler ListOfHandlers;
    // 直接触发 Exploded 通知。
    public void Accelerate(int delta)
    {
        if (ListOfHandlers != null)
        {
            ListOfHandlers("抱歉，这辆车已经报废了...");
        }
    }
}
```

请注意，你不再拥有封装了自定义注册方法的私有`委托`成员变量。因为这些成员确实是公共的，调用者可以直接访问 `listOfHandlers` 成员变量，将此类型重新赋值给新的 `CarEngineHandler` 对象，并随时自行调用该`委托`。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 啊！没有封装！*****\n");
    // 创建一辆 Car。
    Car myCar = new Car();
    // 我们可以直接访问委托！
    myCar.ListOfHandlers = CallWhenExploded;
    myCar.Accelerate(10);
    // 我们现在可以将其赋值给一个全新的对象...
    // 充其量只会造成混乱。
    myCar.ListOfHandlers = CallHereToo;
    myCar.Accelerate(10);
    // 调用者还可以直接调用委托！
    myCar.ListOfHandlers.Invoke("嘻，嘻，嘻...");
    Console.ReadLine();
}
static void CallWhenExploded(string msg)
{
    Console.WriteLine(msg);
}
static void CallHereToo(string msg)
{
    Console.WriteLine(msg);
}
```

公开公共`委托`成员破坏了封装性，这不仅会导致代码难以维护（和调试），还可能使你的应用程序面临安全风险！以下是当前示例的输出：

```
***** 啊！没有封装！*****
抱歉，这辆车已经报废了...
抱歉，这辆车已经报废了...
嘻，嘻，嘻...
```

显然，你不会希望赋予其他应用程序更改`委托`指向内容或在未经你许可的情况下调用其成员的能力。鉴于此，通常的做法是声明私有的`委托`成员变量。

### C# event 关键字

作为一种快捷方式，这样你就不必构建自定义方法来向`委托`的调用列表添加或移除方法，C# 提供了 `event` 关键字。当编译器处理 `event` 关键字时，会自动为你提供注册和注销方法，以及你的`委托`类型所需的任何成员变量。这些`委托`成员变量*始终*被声明为私有，因此它们不会直接从触发事件的对象中暴露出来。可以肯定的是，`event` 关键字可用于简化自定义类向外部对象发送通知的方式。

定义事件是一个两步过程。首先，你需要定义一个`委托`类型（或重用现有类型），该类型将保存事件触发时要调用的方法列表。接下来，你根据相关的`委托`类型声明一个事件（使用 C# `event` 关键字）。

为了说明 `event` 关键字，创建一个名为 `CarEvents` 的新控制台应用程序。在此版本的 `Car` 类中，你将定义两个名为 `AboutToBlow` 和 `Exploded` 的事件。这些事件与一个名为 `CarEngineHandler` 的`委托`类型相关联。以下是对 `Car` 类的初步更新：

```csharp
public class Car
{
    // 此委托与 Car 的事件协同工作。
    public delegate void CarEngineHandler(string msg);
    // 这辆车可以发送这些事件。
    public event CarEngineHandler Exploded;
    public event CarEngineHandler AboutToBlow;
    ...
}
```

向调用者发送事件就像按名称指定事件以及相关`委托`定义的任何必需参数一样简单。为了确保调用者确实已注册了该事件，你需要在调用`委托`的方法集之前，将事件与 `null` 值进行比较。考虑到这些要点，以下是 `Car` 的 `Accelerate()` 方法的新版本：

# 事件的内幕

当编译器处理 C# `event` 关键字时，它会生成两个隐藏方法，一个带有 `add_` 前缀，另一个带有 `remove_` 前缀。每个前缀后面都跟着 C# 事件的名称。例如，`Exploded` 事件会生成两个名为 `add_Exploded()` 和 `remove_Exploded()` 的隐藏方法。如果你查看 `add_AboutToBlow()` 背后的 CIL 指令，你会发现对 `Delegate.Combine()` 方法的调用。请考虑部分 CIL 代码：

```
.method public hidebysig specialname instance void  add_AboutToBlow(class CarEvents.Car/CarEngineHandler 'value') cil managed
{
    ...
    IL_000b: call class [System.Runtime]System.Delegate [System.Runtime]System.Delegate::Combine(class [System.Runtime]System.Delegate, class [System.Runtime]System.Delegate)
    ...
} // end of method Car::add_AboutToBlow
```

正如你所料，`remove_AboutToBlow()` 会代表你调用 `Delegate.Remove()`。

```
.method public hidebysig specialname instance void  remove_AboutToBlow(class CarEvents.Car/CarEngineHandler 'value') cil managed
{
    IL_000b:  call class [System.Runtime]System.Delegate [System.Runtime]System.Delegate::Remove(class [System.Runtime]System.Delegate, class [System.Runtime]System.Delegate)
    ...
}
```

最后，表示事件本身的 CIL 代码使用 `.addon` 和 `.removeon` 指令来映射要调用的正确 `add_XXX()` 和 `remove_XXX()` 方法的名称。

```
.event CarEvents.Car/CarEngineHandler AboutToBlow
{
    .addon instance void CarEvents.Car::add_AboutToBlow
        (class CarEvents.Car/CarEngineHandler)
    .removeon instance void CarEvents.Car::remove_AboutToBlow
        (class CarEvents.Car/CarEngineHandler)
} // end of event Car::AboutToBlow
```

既然你已经理解了如何构建一个能够发送 C# 事件的类（并且意识到事件不过是一种节省打字时间的工具），那么下一个重要问题就是如何在调用者端监听传入的事件。

## 监听传入事件

C# 事件也简化了调用方注册事件处理程序的过程。调用方无需指定自定义辅助方法，只需直接使用 `+=` 和 `-=` 运算符（这会在后台触发正确的 `add_XXX()` 或 `remove_XXX()` 方法）。当您想要注册事件时，请遵循如下所示的模式：

```
// NameOfObject.NameOfEvent +=
//    new RelatedDelegate(functionToCall);
//
Car.CarEngineHandler d =
new Car.CarEngineHandler(CarExplodedEventHandler);
myCar.Exploded += d;
```

当您想要从事件源分离时，请使用 `-=` 运算符，遵循如下模式：

```
// NameOfObject.NameOfEvent -=
//  new RelatedDelegate(functionToCall);
//
myCar.Exploded -= d;
```

请注意，您也可以对事件使用方法组转换语法：

```
Car.CarEngineHandler d = CarExplodedEventHandler;
myCar.Exploded += d;
```

鉴于这些非常可预测的模式，以下是重构后的 `Main()` 方法，现在使用了 C# 事件注册语法：

```
static void Main(string[] args)
{
Console.WriteLine("***** Fun with Events *****\n");
Car c1 = new Car("SlugBug", 100, 10);
// Register event handlers.
c1.AboutToBlow += CarIsAlmostDoomed;
c1.AboutToBlow += CarAboutToBlow;
Car.CarEngineHandler d = CarExploded;
c1.Exploded += d;
Console.WriteLine("***** Speeding up *****");
for (int i = 0; i < 10; i++)
{
    c1.Accelerate(20);
}
Console.WriteLine("***** Speeding down *****");
for (int i = 0; i < 10; i++)
{
    c1.Accelerate(-20);
}
// Unhook the event.
c1.Exploded -= d;
Console.WriteLine("***** CarExploded is no longer hooked! *****\n");
}
public static void CarIsAlmostDoomed(string msg)
{ Console.WriteLine("=> Critical Message from Car: {0}", msg); }
public static void CarAboutToBlow(string msg)
{ Console.WriteLine("=> Critical Message from Car: {0}", msg); }
public static void CarExploded(string msg)
{ Console.WriteLine(msg); }
}
```

## 使用 Visual Studio 简化事件注册

Visual Studio 为注册事件处理程序的过程提供了帮助。当您在事件注册期间应用 `+=` 语法时，您会看到一个 IntelliSense 窗口弹出，提示您按 Tab 键来自动完成关联的委托实例（见图 12-1），该实例是使用*方法组转换语法*捕获的。

![../images/340876_9_En_12_Chapter/340876_9_En_12_Fig1_HTML.jpg](img/340876_9_En_12_Fig1_HTML.jpg)

图 12-1. 委托选择 IntelliSense

按下 Tab 键后，IDE 将自动生成新方法，如图 12-2 所示。

![../images/340876_9_En_12_Chapter/340876_9_En_12_Fig2_HTML.jpg](img/340876_9_En_12_Fig2_HTML.jpg)

图 12-2. 委托目标格式 IntelliSense

请注意，存根代码采用了委托目标的正确格式（注意此方法已声明为 `static`，因为事件是在静态方法内注册的）。

```
static void NewCar_AboutToBlow(string msg)
{
throw new NotImplementedException();
}
```

IntelliSense 可用于基类库中的所有 .NET Core 事件。此 IDE 功能极大地节省了时间，因为它免去了您搜索帮助系统来确定与特定事件一起使用的正确委托以及委托目标方法格式的麻烦。

## 创建自定义事件参数

至此，你已经配置了汽车以发送两个自定义事件，而无需定义自定义注册函数或声明`委托`成员变量。稍后你将看到如何使用这辆新车，但首先让我们更详细地了解一下事件架构。

```
public void Accelerate(int delta)
{
    // 如果汽车报废，触发 Exploded 事件。
    if (_carIsDead)
    {
        Exploded?.Invoke("抱歉，这辆车已经报废了...");
    }
    else
    {
        CurrentSpeed += delta;
        // 快要报废了？
        if (10 == MaxSpeed - CurrentSpeed)
        {
            AboutToBlow?.Invoke("小心点，伙计！要爆炸了！");
        }
        // 仍然正常！
        if (CurrentSpeed >= MaxSpeed)
        {
            _carIsDead = true;
        }
        else
        {
            Console.WriteLine("CurrentSpeed = {0}", CurrentSpeed);
        }
    }
}
```

说实话，您还可以对当前版本的 `Car` 类进行一项最终改进，以反映 Microsoft 推荐的事件模式。当您开始探索基类库中给定类型发送的事件时，您会发现底层委托的第一个参数是 `System.Object`，而第二个参数是 `System.EventArgs` 的子类。

`System.Object` 参数代表对发送事件的对象（例如 `Car`）的引用，而第二个参数代表与当前事件相关的信息。`System.EventArgs` 基类表示不发送任何自定义信息的事件。

```csharp
public class EventArgs
{
    public static readonly EventArgs Empty;
    public EventArgs();
}
```

对于简单事件，您可以直接传递 `EventArgs` 的实例。但是，当您想要传递自定义数据时，应该构建一个从 `EventArgs` 派生的合适类。在此示例中，假设您有一个名为 `CarEventArgs` 的类，它维护一个表示发送给接收者的消息的字符串。

```csharp
public class CarEventArgs : EventArgs
{
    public readonly string msg;
    public CarEventArgs(string message)
    {
        msg = message;
    }
}
```

有了这个，您现在可以按如下方式更新 `CarEngineHandler` 委托类型定义（事件将保持不变）：

```csharp
public class Car
{
    public delegate void CarEngineHandler(object sender, CarEventArgs e);
    ...
}
```

现在，当从 `Accelerate()` 方法内部触发事件时，您需要提供对当前 `Car` 的引用（通过 `this` 关键字）和一个 `CarEventArgs` 类型的实例。例如，请考虑以下部分更新：

```csharp
public void Accelerate(int delta)
{
    // If the car is dead, fire Exploded event.
    if (carIsDead)
    {
        Exploded?.Invoke(this, new CarEventArgs("Sorry, this car is dead..."));
    }
    ...
}
```

在调用方，您需要做的就是更新事件处理程序以接收传入参数，并通过只读字段获取消息。示例如下：

```csharp
public static void CarAboutToBlow(object sender, CarEventArgs e)
{
    Console.WriteLine($"{sender} says: {msg}");
}
```

如果接收者想要与发送事件的对象进行交互，您可以显式转换 `System.Object`。通过此引用，您可以使用发送事件通知的对象的任何公共成员。

```csharp
public static void CarAboutToBlow(object sender, CarEventArgs e)
{
    // Just to be safe, perform a
    // runtime check before casting.
    if (sender is Car c)
    {
        Console.WriteLine(
            $"Critical Message from {c.PetName}: {e.msg}");
    }
}
```

### 泛型 `EventHandler<T>` 委托

鉴于如此多的自定义委托将 `object` 作为第一个参数，将 `EventArgs` 子类作为第二个参数，您可以通过使用泛型 `EventHandler<T>` 类型（其中 `T` 是您的自定义 `EventArgs` 类型）来进一步简化前面的示例。请考虑对 `Car` 类型的以下更新（请注意，您完全不再需要定义自定义委托类型）：

```csharp
public class Car
{
    ...
    public event EventHandler Exploded;
    public event EventHandler AboutToBlow;
}
```

然后，`Main()` 方法可以在之前指定 `CarEventHandler` 的任何位置使用 `EventHandler<CarEventArgs>`（或者再次使用方法组转换）。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Prim and Proper Events *****\n");
    // Make a car as usual.
    Car c1 = new Car("SlugBug", 100, 10);
    // Register event handlers.
    c1.AboutToBlow += CarIsAlmostDoomed;
    c1.AboutToBlow += CarAboutToBlow;
    EventHandler d = CarExploded;
    c1.Exploded += d;
    ...
}
```

太棒了！至此，您已经了解了在 C# 语言中使用委托和事件的核心方面。虽然您可以将这些信息用于几乎所有回调需求，但本章将以介绍一些最终的简化内容作为结尾，具体来说是匿名方法和 Lambda 表达式。

## 理解 C# 匿名方法

如你所见，当调用方想要监听传入的事件时，它必须在类（或结构体）中定义一个与相关委托签名相匹配的自定义方法。示例如下：

```csharp
class Program
{
    static void Main(string[] args)
    {
        SomeType t = new SomeType();
        // 假设 "SomeDelegate" 可以指向无参数且返回 void 的方法。
        t.SomeEvent += new SomeDelegate(MyEventHandler);
    }
    // 通常仅由 SomeDelegate 对象调用。
    public static void MyEventHandler()
    {
        // 事件触发时执行某些操作。
    }
}
```

然而，仔细想想，像 `MyEventHandler()` 这样的方法很少会被程序中除调用委托之外的任何部分调用。就生产力而言，手动定义一个单独的方法供委托对象调用确实有些麻烦（尽管这绝非致命问题）。

为了解决这个问题，可以在事件注册时直接将事件与一段代码语句关联起来。这种代码在形式上被称为**匿名方法**。为了说明其语法，请看下面 `Main()` 方法的更新版本，它使用匿名方法（而非特定命名的事件处理程序）来处理 `Car` 类发送的事件：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 匿名方法 *****\n");
        Car c1 = new Car("SlugBug", 100, 10);
        // 将事件处理程序注册为匿名方法。
        c1.AboutToBlow += delegate
        {
            Console.WriteLine("哎呀！速度太快了！");
        };
        c1.AboutToBlow += delegate(object sender, CarEventArgs e)
        {
            Console.WriteLine("来自 Car 的消息：{0}", e.msg);
        };
        c1.Exploded += delegate(object sender, CarEventArgs e)
        {
            Console.WriteLine("来自 Car 的致命消息：{0}", e.msg);
        };
        // 这将最终触发事件。
        for (int i = 0; i < 6; i++)
        {
            c1.Accelerate(20);
        }
        Console.ReadLine();
    }
}
```

**注意**

匿名方法的最后一个花括号必须以分号结尾。如果忘记这样做，将会导致编译错误。

再次注意，`Program` 类型不再需要定义诸如 `CarAboutToBlow()` 或 `CarExploded()` 之类的特定静态事件处理程序。相反，未命名（即匿名）方法是在调用方使用 `+=` 语法处理事件时内联定义的。匿名方法的基本语法与以下伪代码匹配：

```csharp
class Program
{
    static void Main(string[] args)
    {
        SomeType t = new SomeType();
        t.SomeEvent += delegate (可选指定的委托参数)
        { /* 语句 */ };
    }
}
```

在处理前面 `Main()` 方法中的第一个 `AboutToBlow` 事件时，请注意你并未指定委托传递的参数。

```csharp
c1.AboutToBlow += delegate
{
    Console.WriteLine("哎呀！速度太快了！");
};
```

严格来说，你并不需要接收特定事件发送的传入参数。但是，如果你想利用可能的传入参数，则需要指定委托类型所声明的参数（如 `AboutToBlow` 和 `Exploded` 事件的第二个处理程序所示）。示例如下：

```
c1.AboutToBlow += delegate(object sender, CarEventArgs e)
{
Console.WriteLine("来自 Car 的关键消息：{0}", e.msg);
};
```

### 访问局部变量

匿名方法的一个有趣之处在于，它们能够访问定义它们的方法的局部变量。形式上，这些变量被称为匿名方法的`外部变量`。关于匿名方法作用域与定义方法作用域之间的交互，有几个要点需要提及：

-   匿名方法不能访问定义方法的`ref`或`out`参数。

-   匿名方法不能拥有与外部方法局部变量同名的局部变量。

-   匿名方法可以访问外部类作用域中的实例变量（或静态变量，视情况而定）。

-   匿名方法可以声明与外部类成员变量同名的局部变量（局部变量具有独立的作用域，并会隐藏外部类成员变量）。

假设你的`Main()`方法定义了一个名为`aboutToBlowCounter`的局部整数。在处理`AboutToBlow`事件的匿名方法中，你将此计数器加一，并在`Main()`方法结束前打印出总数。

```
static void Main(string[] args)
{
Console.WriteLine("***** 匿名方法 *****\n");
int aboutToBlowCounter = 0;
// 像往常一样创建一辆汽车。
Car c1 = new Car("SlugBug", 100, 10);
// 将事件处理程序注册为匿名方法。
c1.AboutToBlow += delegate
{
aboutToBlowCounter++;
Console.WriteLine("哎呀！速度太快了！");
};
c1.AboutToBlow += delegate(object sender, CarEventArgs e)
{
aboutToBlowCounter++;
Console.WriteLine("来自 Car 的关键消息：{0}", e.msg);
};
// 这将最终触发事件。
for (int i = 0; i < 6; i++)
{
c1.Accelerate(20);
}
Console.WriteLine("AboutToBlow 事件被触发了 {0} 次。",
aboutToBlowCounter);
Console.ReadLine();
}
```

运行这个更新后的`Main()`方法后，你会发现最后的`Console.WriteLine()`报告`AboutToBlow`事件被触发了两次。

## 理解 Lambda 表达式

为了结束对 .NET Core 事件架构的探讨，你将学习 C# lambda 表达式。正如刚才所解释的，C# 支持通过匿名方法将代码语句块直接赋值给事件来“内联”处理事件，而无需构建一个独立的方法供底层委托调用。Lambda 表达式不过是一种编写匿名方法的简洁方式，并最终简化了你使用 .NET Core 委托类型的方式。

为了给学习 lambda 表达式做好准备，请创建一个名为`LambdaExpressions`的新控制台应用程序项目。首先，考虑泛型`List<T>`类的`FindAll()`方法。当你需要从集合中提取一个子集时，可以调用此方法，其原型如下：

```
// System.Collections.Generic.List 类的方法
public List FindAll(Predicate match)
```

如你所见，此方法返回一个新的`List<T>`，代表数据的子集。还要注意，`FindAll()`的唯一参数是一个类型为`System.Predicate<T>`的泛型委托。此委托类型可以指向任何返回`bool`且接受单个类型参数作为唯一输入参数的方法。

```
// 此委托被 FindAll() 方法用于提取子集。
public delegate bool Predicate(T obj);
```

当你调用`FindAll()`时，`List<T>`中的每个项都会被传递给`Predicate<T>`对象所指向的方法。该方法的实现会执行一些计算，以查看传入的数据是否符合必要的条件，并返回`true`或`false`。如果此方法返回`true`，该项将被添加到代表子集的新`List<T>`中（明白了吗？）。

在你看到 lambda 表达式如何简化`FindAll()`的使用之前，让我们先用长格式符号，直接使用委托对象来解决这个问题。在你的`Program`类型中添加一个方法（命名为`TraditionalDelegateSyntax()`），该方法与`System.Predicate<T>`类型交互，以找出整数`List<T>`中的偶数。

```
using System;
using System.Collections.Generic;
class Program
{
static void Main(string[] args)
{
Console.WriteLine("***** 玩转 Lambda *****\n");
TraditionalDelegateSyntax();
Console.ReadLine();
}
static void TraditionalDelegateSyntax()
{
// 创建一个整数列表。
List list = new List();
list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
// 使用传统的委托语法调用 FindAll()。
Predicate callback = IsEvenNumber;
List evenNumbers = list.FindAll(callback);
Console.WriteLine("以下是偶数：");
foreach (int evenNumber in evenNumbers)
{
Console.Write("{0}\t", evenNumber);
}
Console.WriteLine();
}
// Predicate 委托的目标方法。
static bool IsEvenNumber(int i)
{
// 是偶数吗？
return (i % 2) == 0;
}
}
```

这里，你有一个方法（`IsEvenNumber()`），它负责通过 C# 取模运算符`%`测试传入的整数参数是否为偶数。如果你运行应用程序，你会发现数字 20、4、8 和 44 会打印到控制台。

虽然这种使用委托的传统方法按预期工作，但`IsEvenNumber()`方法仅在有限的情况下被调用——具体来说，就是当你调用`FindAll()`时，这让你背负了一个完整方法定义的包袱。虽然你可以将其设为局部函数，但如果你改用匿名方法，代码会简洁得多。请考虑`Program`类的以下新方法：

```
static void AnonymousMethodSyntax()
{
// 创建一个整数列表。
List list = new List();
list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
// 现在，使用匿名方法。
List evenNumbers =
list.FindAll(delegate(int i) { return (i % 2) == 0; } );
Console.WriteLine("以下是偶数：");
foreach (int evenNumber in evenNumbers)
{
Console.Write("{0}\t", evenNumber);
}
Console.WriteLine();
}
```

在这种情况下，你无需直接创建`Predicate<T>`委托对象，然后编写一个独立的方法，而是可以匿名地内联一个方法。虽然这是朝着正确方向迈出的一步，但你仍然需要使用`delegate`关键字（或强类型的`Predicate<T>`），并且必须确保参数列表完全匹配。

```
List evenNumbers = list.FindAll(
delegate(int i)
{
return (i % 2) == 0;
}
);
```

Lambda 表达式可以用来进一步简化对`FindAll()`的调用。当你使用 lambda 语法时，底层委托对象完全无迹可寻。请考虑`Program`类的以下新方法：
```

# C# Lambda 表达式详解

```csharp
static void LambdaExpressionSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
    // 现在，使用 C# lambda 表达式。
    List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
    Console.WriteLine("以下是偶数：");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

在这种情况下，请注意传入 `FindAll()` 方法的相当奇怪的代码语句，这实际上就是一个 lambda 表达式。在这个示例的迭代中，完全没有 `Predicate<T>` 委托（或 `delegate` 关键字）的踪迹。你所指定的只是 lambda 表达式。

```csharp
i => (i % 2) == 0
```

在我分解这个语法之前，首先要理解 lambda 表达式可以用于任何你原本会使用匿名方法或强类型委托的地方（通常按键次数要少得多）。在底层，C# 编译器会将表达式翻译成一个标准的匿名方法，该方法使用 `Predicate<T>` 委托类型（可以使用 `ildasm.exe` 或 `reflector.exe` 验证）。具体来说，以下代码语句：

```csharp
// 这个 lambda 表达式...
List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
```

会被编译成近似如下的 C# 代码：

```csharp
// ...变成了这个匿名方法。
List<int> evenNumbers = list.FindAll(delegate (int i)
{
    return (i % 2) == 0;
});
```

### 剖析 Lambda 表达式

编写 Lambda 表达式时，首先定义参数列表，后跟 `=>` 标记（C# 中源自 `Lambda 演算` 的 Lambda 运算符标记），再跟一组将处理这些参数的语句（或单个语句）。从高层来看，Lambda 表达式可以理解为：

```
ArgumentsToProcess => StatementsToProcessThem
```

在 `LambdaExpressionSyntax()` 方法中，具体分解如下：

```csharp
// "i" 是我们的参数列表。
// "(i % 2) == 0" 是处理 "i" 的语句集。
List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
```

Lambda 表达式的参数可以是显式类型或隐式类型。目前，表示 `i` 参数（一个整数）的底层数据类型是隐式确定的。编译器能够根据整个 Lambda 表达式和底层委托的上下文推断出 `i` 是整数。然而，也可以通过将数据类型和变量名包裹在一对括号中，显式定义表达式中每个参数的类型，如下所示：

```csharp
// 现在，显式声明参数类型。
List<int> evenNumbers = list.FindAll((int i) => (i % 2) == 0);
```

如你所见，如果 Lambda 表达式只有一个隐式类型的参数，参数列表中的括号可以省略。如果你想在 Lambda 参数的使用上保持一致，可以*始终*将参数列表包裹在括号中，得到如下表达式：

```csharp
List<int> evenNumbers = list.FindAll((i) => (i % 2) == 0);
```

最后，请注意当前表达式并未包裹在括号中（当然，你已经将取模语句包裹起来，以确保它在相等性测试之前执行）。Lambda 表达式也允许将语句包裹起来，如下所示：

```csharp
// 现在，也将表达式包裹起来。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

现在你已经看到了构建 Lambda 表达式的各种方式，如何用更人性化的语言来解读这个 Lambda 语句呢？抛开原始的数学概念，以下解释恰到好处：

```csharp
// 我的参数列表（本例中是一个名为 i 的整数）
// 将由表达式 (i % 2) == 0 处理。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

### 在多条语句中处理参数

第一个 Lambda 表达式是一个最终求值为布尔值的单条语句。然而，如你所知，许多委托目标需要执行多条代码语句。为此，C# 允许你使用多语句块构建 Lambda 表达式。当你的表达式必须用多行代码处理参数时，你可以通过使用花括号为这些语句定义作用域来实现。请考虑对 `LambdaExpressionSyntax()` 方法进行如下更新示例：

```csharp
static void LambdaExpressionSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
    // 现在在一组代码语句中处理每个参数。
    List<int> evenNumbers = list.FindAll((i) =>
    {
        Console.WriteLine("value of i is currently: {0}", i);
        bool isEven = ((i % 2) == 0);
        return isEven;
    });
    Console.WriteLine("Here are your even numbers:");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

在这个例子中，参数列表（同样是一个名为 `i` 的整数）由一组代码语句处理。除了对 `Console.WriteLine()` 的调用外，取模语句被拆分为两条代码语句以提高可读性。假设本节中你看到的每个方法都是从 `Main()` 中调用的：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Lambdas *****\n");
    TraditionalDelegateSyntax();
    AnonymousMethodSyntax();
    Console.WriteLine();
    LambdaExpressionSyntax();
    Console.ReadLine();
}
```

你将看到以下输出：

```
***** Fun with Lambdas *****
Here are your even numbers:
20      4       8       44
Here are your even numbers:
20      4       8       44
value of i is currently: 20
value of i is currently: 1
value of i is currently: 4
value of i is currently: 8
value of i is currently: 9
value of i is currently: 44
Here are your even numbers:
20      4       8       44
```

### 具有多个（或零个）参数的 Lambda 表达式

本章到目前为止看到的 Lambda 表达式都处理单个参数。但这并非强制要求，因为 Lambda 表达式可以处理多个参数（或零个参数）。为了说明多个参数的第一种情况，添加以下 `SimpleMath` 类型的实现：

```csharp
public class SimpleMath
{
    public delegate void MathMessage(string msg, int result);
    private MathMessage _mmDelegate;
    public void SetMathHandler(MathMessage target)
    {
        _mmDelegate = target;
    }
    public void Add(int x, int y)
    {
        _mmDelegate?.Invoke("Adding has completed!", x + y);
    }
}
```

注意 `MathMessage` 委托类型期望两个参数。要将它们表示为 Lambda 表达式，`Main()` 方法可以编写如下：

```
static void Main(string[] args)
{
    // 使用 Lambda 表达式注册委托。
    SimpleMath m = new SimpleMath();
    m.SetMathHandler((msg, result) =>
    {Console.WriteLine("Message: {0}, Result: {1}", msg, result);});
    // 这将执行 Lambda 表达式。
    m.Add(10, 10);
    Console.ReadLine();
}
```

这里，你利用了类型推断，为简单起见，这两个参数没有强类型化。然而，你也可以像下面这样调用 `SetMathHandler()`：

```
m.SetMathHandler((string msg, int result) =>
{Console.WriteLine("Message: {0}, Result: {1}", msg, result);});
```

最后，如果你使用 Lambda 表达式与一个不带任何参数的委托交互，可以通过提供一对空括号作为参数来实现。因此，假设你定义了以下委托类型：

```
public delegate string VerySimpleDelegate();
```

你可以像下面这样处理调用的结果：

```
// 向控制台输出 "Enjoy your string!"。
VerySimpleDelegate d = new VerySimpleDelegate( () => {return "Enjoy your string!";} );
Console.WriteLine(d());
```

使用新的表达式语法，上一行可以写成这样：

```
VerySimpleDelegate d2 =
new VerySimpleDelegate(() => "Enjoy your string!");
```

也可以简化为：

```
VerySimpleDelegate d3 = () => "Enjoy your string!";
```

### 使用 Lambda 表达式改造 CarEvents 示例

鉴于 Lambda 表达式的全部意义在于提供一种干净、简洁的方式来定义匿名方法（从而间接简化委托的使用），让我们改造本章前面创建的 `CarEventArgs` 项目。以下是该项目 `Program` 类的简化版本，它使用 Lambda 表达式语法（而不是原始委托）来挂钩从 `Car` 对象发送的每个事件：

```
static void Main(string[] args)
{
    Console.WriteLine("***** More Fun with Lambdas *****\n");
    // 像往常一样制造一辆汽车。
    Car c1 = new Car("SlugBug", 100, 10);
    // 使用 Lambda 挂钩事件！
    c1.AboutToBlow += (sender, e)
    => { Console.WriteLine(e.msg);};
    c1.Exploded += (sender, e) => { Console.WriteLine(e.msg); };
    // 加速（这将生成事件）。
    Console.WriteLine("\n***** Speeding up *****");
    for (int i = 0; i < 6; i++)
    {
        c1.Accelerate(20);
    }
    Console.ReadLine();
}
```

### Lambda 表达式与表达式体成员（7.0 更新）

既然你已经理解了 Lambda 表达式及其工作原理，那么表达式体成员在底层是如何工作的就应该更清晰了。如第 4 章所述，从 C# 6 开始，允许使用 `=>` 运算符来简化成员实现。具体来说，如果你有一个方法或属性（以及自定义运算符或转换例程；参见第 11 章），其实现恰好只有一行代码，那么你就不需要通过花括号来定义作用域。你可以转而利用 Lambda 运算符，编写一个表达式体成员。在 C# 7 中，你还可以将这种语法用于类构造函数、终结器（参见第 9 章）以及属性成员的 `get` 和 `set` 访问器。

但请注意，这种新的简化语法可以在任何地方使用，即使你的代码与委托或事件完全无关。例如，如果你要构建一个简单的类来执行两个数相加，你可能会编写如下代码：

```
class SimpleMath
{
    public int Add(int x, int y)
    {
        return x + y;
    }
    public void PrintSum(int x, int y)
    {
        Console.WriteLine(x + y);
    }
}
```

或者，你现在可以编写如下代码：

```
class SimpleMath
{
    public int Add(int x, int y) =>  x + y;
    public void PrintSum(int x, int y) => Console.WriteLine(x + y);
}
```

理想情况下，至此你应该已经理解了 Lambda 表达式的整体作用，并明白它们如何提供一种“函数式方式”来处理匿名方法和委托类型。虽然 Lambda 运算符（`=>`）可能需要一点时间来适应，但请始终记住，Lambda 表达式可以分解为以下简单的等式：

```
ArgumentsToProcess => StatementsToProcessThem
```

或者，如果使用 `=>` 运算符来实现单行类型成员，则如下所示：

```
TypeMember => SingleCodeStatement
```

值得指出的是，LINQ 编程模型也大量使用了 Lambda 表达式来帮助简化你的编码工作。你将从第 13 章开始学习 LINQ。

## 本章小结

在本章中，你研究了多个对象参与双向对话的多种方式。首先，你了解了 C# 的 `delegate` 关键字，它用于间接构造一个派生自 `System.MulticastDelegate` 的类。如你所见，委托对象维护了在收到指令时要调用的方法。

接着，你研究了 C# 的 `event` 关键字，当它与委托类型结合使用时，可以简化将事件通知发送给等待的调用者的过程。正如通过生成的 CIL 所示，.NET 事件模型映射到对 `System.Delegate`/`System.MulticastDelegate` 类型的隐藏调用。从这个角度来看，C# 的 `event` 关键字完全是可选的，因为它只是为你节省了一些打字时间。此外，你还看到 C# 6.0 的空条件运算符简化了如何安全地向任何感兴趣的对象触发事件。

本章还探讨了一个 C# 语言特性，称为`匿名方法`。使用这种语法结构，你可以直接将代码语句块关联到给定的事件。如你所见，匿名方法可以自由忽略事件发送的参数，并且可以访问定义方法中的“外部变量”。你还研究了一种使用`方法组转换`来注册事件的简化方法。

最后，通过研究 C# 的 `Lambda 运算符` `=>` 来结束本章。如所示，这种语法是编写匿名方法的一种极好的简写符号，其中可以将一组参数传递给一组语句进行处理。.NET Core 平台中任何接受委托对象作为参数的方法，都可以替换为相关的 Lambda 表达式，这通常可以大大简化你的代码库。
```