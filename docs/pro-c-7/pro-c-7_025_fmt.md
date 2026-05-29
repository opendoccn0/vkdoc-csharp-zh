# 10. 委托、事件和 Lambda 表达式

到目前为止，在本书中，你开发的大多数应用程序都是将各种代码片段添加到 `Main()` 中，这些代码以某种方式向给定对象发送请求。然而，许多应用程序要求对象能够使用回调机制与创建它的实体进行通信。虽然回调机制可以在任何应用程序中使用，但它们对于图形用户界面尤其关键，因为控件（例如按钮）需要在正确的环境下调用外部方法（当按钮被点击时，当鼠标进入按钮表面时，等等）。

在 .NET 平台下，委托类型是在应用程序中定义和响应回调的首选方式。本质上，.NET 委托类型是一种类型安全的对象，它“指向”一个方法或一个方法列表，这些方法可以在以后被调用。然而，与传统的 C++ 函数指针不同，.NET 委托是类，它们内置了对多播和异步方法调用的支持。

在本章中，你将学习如何创建和操作委托类型，然后你将研究 C# 的 `event` 关键字，它简化了使用委托类型的过程。在此过程中，你还会检查 C# 中几个以委托和事件为中心的语言特性，包括匿名方法和方法组转换。

我通过研究 Lambda 表达式来结束本章。使用 C# Lambda 运算符（`=>`），你可以在需要强类型委托的任何地方指定一个代码语句块（以及传递给这些代码语句的参数）。正如你将看到的，Lambda 表达式不过是一个伪装的匿名方法，并提供了一种使用委托的简化方法。此外，从 .NET 4.6 开始，同样的操作也可以用于使用简洁的语法实现单语句方法或属性。

### 理解 .NET 委托类型

在正式定义 .NET 委托之前，让我们先获得一些视角。历史上，Windows API 频繁使用 C 风格的函数指针来创建称为回调函数或简称为回调的实体。使用回调，程序员能够配置一个函数向应用程序中的另一个函数报告（回调）。通过这种方法，Windows 开发人员能够处理按钮点击、鼠标移动、菜单选择以及内存中两个实体之间的一般双向通信。

在 .NET Framework 中，回调是使用委托以类型安全和面向对象的方式完成的。本质上，委托是一个类型安全的对象，它指向应用程序中的另一个方法（或可能是一个方法列表），该方法可以在以后被调用。具体来说，委托维护三个重要的信息。

*   它要调用的方法的地址
*   此方法的参数（如果有）
*   此方法的返回类型（如果有）

注意
.NET 委托可以指向静态方法或实例方法。

在创建委托对象并赋予其必要信息后，它可以在运行时动态调用它所指向的方法。.NET Framework 中的每个委托（包括你的自定义委托）都自动具有同步或异步调用其方法的能力。这一事实极大地简化了编程任务，因为你可以无需手动创建和管理 `Thread` 对象，就能在辅助执行线程上调用方法。

注意
在本书第 19 章研究线程和异步调用时，你将检查委托类型的异步行为。在本章中，我们只关注委托类型的同步方面。

#### 在 C# 中定义委托类型

在 C# 中创建委托类型时，需要使用 `delegate` 关键字。委托类型的名称可以任意指定。但是，必须将委托定义为与其将要指向的方法签名相匹配。例如，以下委托类型（名为 `BinaryOp`）可以指向任何返回整数且接受两个整数作为输入参数的方法（本章稍后你将自行构建并使用此委托，请稍安勿躁）：

```
// 此委托可以指向任何
// 接受两个整数并返回整数的方法。
public delegate int BinaryOp(int x, int y);
```

当 C# 编译器处理委托类型时，会自动生成一个派生自 `System.MulticastDelegate` 的密封类。该类（连同其基类 `System.Delegate`）提供了必要的底层结构，使委托能够持有一个方法列表，以便在稍后调用。例如，如果使用 `ildasm.exe` 检查 `BinaryOp` 委托，你会发现如图 10-1 所示的类（如果你想亲自验证，稍后即可构建这个完整示例）。

![A340876_8_En_10_Fig1_HTML.jpg](img/A340876_8_En_10_Fig1_HTML.jpg)

图 10-1. C# `delegate` 关键字表示一个派生自 `System.MulticastDelegate` 的密封类

如你所见，编译器生成的 `BinaryOp` 类定义了三个公共方法。`Invoke()` 可能是关键方法，因为它用于以同步方式调用委托对象所维护的每个方法，这意味着调用方必须等待调用完成才能继续执行。奇怪的是，在 C# 代码中可能不需要显式调用同步的 `Invoke()` 方法。稍后你将看到，当你使用适当的 C# 语法时，`Invoke()` 会在幕后被调用。

`BeginInvoke()` 和 `EndInvoke()` 提供了在单独的线程上异步调用当前方法的能力。如果你有多线程背景，就会知道开发人员创建辅助线程最常见的原因之一就是调用需要较长时间才能完成的方法。虽然 .NET 基类库提供了多个专门用于多线程和并行编程的命名空间，但委托本身就提供了这一功能。

那么，编译器究竟是如何知道如何定义 `Invoke()`、`BeginInvoke()` 和 `EndInvoke()` 方法的呢？要理解这个过程，以下是编译器生成的 `BinaryOp` 类类型的核心内容（粗斜体标记了由已定义委托类型指定的项）：

```
sealed class BinaryOp : System.MulticastDelegate
{
    public int Invoke(int x, int y);
    public IAsyncResult BeginInvoke(int x, int y,
        AsyncCallback cb, object state);
    public int EndInvoke(IAsyncResult result);
}
```

首先，请注意为 `Invoke()` 方法定义的参数和返回类型与 `BinaryOp` 委托的定义完全匹配。`BeginInvoke()` 成员的初始参数（本例中为两个整数）也基于 `BinaryOp` 委托；然而，`BeginInvoke()` 总会提供两个最终参数（类型为 `AsyncCallback` 和 `object`），用于支持异步方法调用。最后，`EndInvoke()` 的返回类型与原始委托声明相同，并且始终接受一个实现 `IAsyncResult` 接口的对象作为唯一参数。

让我们再看一个例子。假设你定义了一个委托类型，它可以指向任何返回 `string` 并接收三个 `System.Boolean` 输入参数的方法。

```
public delegate string MyDelegate (bool a, bool b, bool c);
```

这一次，编译器生成的类分解如下：

```
sealed class MyDelegate : System.MulticastDelegate
{
    public string Invoke(bool a, bool b, bool c);
    public IAsyncResult BeginInvoke(bool a, bool b, bool c,
        AsyncCallback cb, object state);
    public string EndInvoke(IAsyncResult result);
}
```

委托也可以“指向”包含任意数量 `out` 或 `ref` 参数（以及使用 `params` 关键字标记的数组参数）的方法。例如，假设有以下委托类型：

```
public delegate string MyOtherDelegate(out bool a, ref bool b, int c);
```

`Invoke()` 和 `BeginInvoke()` 方法的签名与你预期的一致；但是，请查看下面的 `EndInvoke()` 方法，它现在包含了由委托类型定义的所有 `out`/`ref` 参数：

```
public sealed class MyOtherDelegate : System.MulticastDelegate
{
    public string Invoke(out bool a, ref bool b, int c);
    public IAsyncResult BeginInvoke(out bool a, ref bool b, int c,
        AsyncCallback cb, object state);
    public string EndInvoke(out bool a, ref bool b, IAsyncResult result);
}
```

总结一下，C# 委托类型定义会生成一个密封类，其中包含三个由编译器生成的方法，这些方法的参数和返回类型基于委托的声明。以下伪代码近似描述了基本模式：

## `System.MulticastDelegate` 和 `System.Delegate` 基类

因此，当你使用 C# 的 `delegate` 关键字构建类型时，实际上是在间接声明一个派生自 `System.MulticastDelegate` 的类类型。该类为其派生类提供了对委托对象所维护的方法地址列表的访问权限，以及若干额外方法（和几个重载运算符）来操作调用列表。以下是 `System.MulticastDelegate` 的部分成员：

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

`System.MulticastDelegate` 从其父类 `System.Delegate` 中获得了更多功能。以下是该类定义的部分快照：

```csharp
public abstract class Delegate : ICloneable, ISerializable
{
    // 用于操作函数列表的方法。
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

现在，请理解你永远无法在代码中直接派生自这些基类（这样做会导致编译器错误）。然而，当你使用 `delegate` 关键字时，你已间接创建了一个“属于”`MulticastDelegate` 的类。表 10-1 记录了所有委托类型共有的核心成员。

**表 10-1.** `System.MulticastDelegate`/`System.Delegate` 的部分成员

| 成员 | 含义 |
| --- | --- |
| `Method` | 该属性返回一个 `System.Reflection.MethodInfo` 对象，表示委托所维护的静态方法的详细信息。 |
| `Target` | 如果要调用的方法是在对象级别定义的（而非静态方法），`Target` 返回一个表示委托所维护方法的对象。如果 `Target` 返回的值等于 `null`，则要调用的方法是静态成员。 |
| `Combine()` | 此静态方法向委托维护的列表中添加一个方法。在 C# 中，你可以使用重载的 `+=` 运算符作为简写来触发此方法。 |
| `GetInvocationList()` | 此方法返回一个 `System.Delegate` 对象数组，每个对象代表一个可能被调用的特定方法。 |
| `Remove()` `RemoveAll()` | 这些静态方法从委托的调用列表中移除一个方法（或所有方法）。在 C# 中，可以使用重载的 `-=` 运算符间接调用 `Remove()` 方法。 |

## 最简单的委托示例

毫无疑问，委托在初次遇到时可能会引起一些困惑。因此，为了开个好头，让我们看一个简单的控制台应用程序（名为 `SimpleDelegate`），它使用了你之前见过的 `BinaryOp` 委托类型。以下是完整代码，随后进行分析：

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
            Console.WriteLine("***** Simple Delegate Example *****\n");

            // 创建一个 BinaryOp 委托对象，
            // 该对象“指向” SimpleMath.Add()。
            BinaryOp b = new BinaryOp(SimpleMath.Add);

            // 使用委托对象间接调用 Add() 方法。
            Console.WriteLine("10 + 10 is {0}", b(10, 10));

            Console.ReadLine();
        }
    }
}
```

再次注意 `BinaryOp` 委托类型声明的格式；它指定 `BinaryOp` 委托对象可以指向任何接受两个整数并返回一个整数的方法（实际指向的方法名称无关紧要）。在这里，你创建了一个名为 `SimpleMath` 的类，它定义了两个与 `BinaryOp` 委托所定义模式匹配的静态方法。

当你想要将目标方法分配给给定的委托对象时，只需将方法名称传递给委托的构造函数即可。

```csharp
// 创建一个 BinaryOp 委托对象，
// 该对象“指向” SimpleMath.Add()。
BinaryOp b = new BinaryOp(SimpleMath.Add);
```

此时，你可以使用看起来像直接函数调用的语法来调用所指向的成员。

```csharp
// 实际上这里调用了 Invoke()！
Console.WriteLine("10 + 10 is {0}", b(10, 10));
```

在底层，运行时实际上会调用你派生自 `MulticastDelegate` 的类上由编译器生成的 `Invoke()` 方法。如果你在 `ildasm.exe` 中打开程序集并检查 `Main()` 方法中的 CIL 代码，可以自行验证这一点。

```csharp
.method private hidebysig static void Main(string[] args) cil managed
{
    ...
    callvirt instance int32 SimpleDelegate.BinaryOp::Invoke(int32, int32)
}
```

C# 不要求你在代码库中显式调用 `Invoke()`。由于 `BinaryOp` 可以指向接受两个参数的方法，以下代码语句也是允许的：

```
Console.WriteLine("10 + 10 is {0}", b.Invoke(10, 10));
```

回想一下，.NET 委托是类型安全的。因此，如果你尝试创建一个指向与模式不匹配的方法的委托对象，将会收到编译时错误。为了说明这一点，假设 `SimpleMath` 类现在定义了一个名为 `SquareNumber()` 的额外方法，该方法接受一个整数作为输入。

```
public class SimpleMath
{
    public static int SquareNumber(int a) => a * a;
}
```

鉴于 `BinaryOp` 委托只能指向接受两个整数并返回一个整数的方法，以下代码是非法的，并且无法编译：

```
// 编译器错误！方法不匹配委托模式！
BinaryOp b2 = new BinaryOp(SimpleMath.SquareNumber);
```

#### 调查委托对象

让我们通过在当前示例的 `Program` 类中创建一个静态方法（名为 `DisplayDelegateInfo()`）来增加一些趣味性。该方法将打印出委托对象所维护的方法名称，以及定义该方法的类名。为此，你需要遍历由 `GetInvocationList()` 返回的 `System.Delegate` 数组，并调用每个对象的 `Target` 和 `Method` 属性。

```
static void DisplayDelegateInfo(Delegate delObj)
{
// 打印委托调用列表中每个成员的名称
foreach (Delegate d in delObj.GetInvocationList())
{
Console.WriteLine("方法名称: {0}", d.Method);
Console.WriteLine("类型名称: {0}", d.Target);
}
}
```

假设你已经更新了 `Main()` 方法，实际调用了这个新的辅助方法，如下所示：

```
BinaryOp b = new BinaryOp(SimpleMath.Add);
DisplayDelegateInfo(b);
```

你将看到如下输出：

```
***** 简单委托示例 *****
方法名称: Int32 Add(Int32, Int32)
类型名称:
10 + 10 等于 20
```

请注意，在调用 `Target` 属性时，目标类（`SimpleMath`）的名称当前并未显示。原因在于你的 `BinaryOp` 委托指向的是一个静态方法，因此没有要引用的对象！然而，如果你将 `Add()` 和 `Subtract()` 方法更新为非静态（只需删除 `static` 关键字），就可以创建 `SimpleMath` 类的实例，并使用对象引用来指定要调用的方法。

```
static void Main(string[] args)
{
Console.WriteLine("***** 简单委托示例 *****\n");
// .NET 委托也可以指向实例方法。
SimpleMath m = new SimpleMath();
BinaryOp b = new BinaryOp(m.Add);
// 显示此对象的信息。
DisplayDelegateInfo(b);
Console.WriteLine("10 + 10 等于 {0}", b(10, 10));
Console.ReadLine();
}
```

在这种情况下，你将看到如下输出：

```
***** 简单委托示例 *****
方法名称: Int32 Add(Int32, Int32)
类型名称: SimpleDelegate.SimpleMath
10 + 10 等于 20
```

源代码

你可以在第 `10` 章子目录中找到 `SimpleDelegate` 项目。

### 使用委托发送对象状态通知

显然，之前的 `SimpleDelegate` 示例本质上纯粹是为了说明问题，因为仅仅为了两个数相加而定义一个委托并没有令人信服的理由。为了提供委托类型更实际的应用场景，让我们使用委托来定义一个 `Car` 类，该类能够将当前引擎状态通知给外部实体。为此，你将采取以下步骤：

1. 定义一个新的委托类型，用于向调用者发送通知。

2. 在 `Car` 类中声明该委托的一个成员变量。

3. 在 `Car` 上创建一个辅助函数，允许调用者指定要回调的方法。

4. 实现 `Accelerate()` 方法，使其在适当的情况下调用委托的调用列表。

首先，创建一个名为 `CarDelegate` 的新控制台应用程序项目。现在，定义一个初始如下所示的 `Car` 类：

```
public class Car
{
// 内部状态数据。
public int CurrentSpeed { get; set; }
public int MaxSpeed { get; set; } = 100;
public string PetName { get; set; }
// 汽车是否报废？
private bool carIsDead;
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

现在，考虑以下更新，这些更新解决了前三点：

```
public class Car
{
...
// 1) 定义一个委托类型。
public delegate void CarEngineHandler(string msgForCaller);
// 2) 定义该委托的一个成员变量。
private CarEngineHandler listOfHandlers;
// 3) 为调用者添加注册函数。
public void RegisterWithCarEngine(CarEngineHandler methodToCall)
{
listOfHandlers = methodToCall;
}
}
```

请注意，在此示例中，你直接在 `Car` 类的作用域内定义了委托类型，这并非必要，但有助于强化该委托与此特定类自然协作的理念。委托类型 `CarEngineHandler` 可以指向任何接受单个 `string` 作为输入并返回 `void` 的方法。

接下来，请注意你声明了委托类型的一个私有成员变量（名为 `listOfHandlers`）和一个辅助函数（名为 `RegisterWithCarEngine()`），该函数允许调用者将一个方法分配给委托的调用列表。

注意

严格来说，你可以将委托成员变量定义为 public，从而避免创建额外的注册方法。然而，通过将委托成员变量定义为 private，你是在强制实施封装服务，并提供更类型安全的解决方案。在本章后面讨论 C# `event` 关键字时，你将重新审视公共委托成员变量的风险。

此时，你需要创建 `Accelerate()` 方法。回想一下，这里的目的是允许 `Car` 对象向任何订阅的监听器发送与引擎相关的消息。以下是更新内容：

```
// 4) 实现 Accelerate() 方法，使其在适当的情况下
//    调用委托的调用列表。
public void Accelerate(int delta)
{
// 如果这辆车已“报废”，发送报废消息。
if (carIsDead)
{
if (listOfHandlers != null)
listOfHandlers("抱歉，这辆车已经报废了...");
}
else
{
CurrentSpeed += delta;
// 这辆车是否“即将报废”？
if (10 == (MaxSpeed - CurrentSpeed) && listOfHandlers != null)
{
listOfHandlers("小心点，伙计！要爆了！");
}
if (CurrentSpeed >= MaxSpeed)
carIsDead = true;
else
Console.WriteLine("当前速度 = {0}", CurrentSpeed);
}
}
```

请注意，在调用由 `listOfHandlers` 成员变量维护的方法之前，你正在检查它是否为 `null` 值。原因在于，调用者需要通过调用 `RegisterWithCarEngine()` 辅助方法来分配这些对象。如果调用者没有调用此方法，而你尝试调用委托的调用列表，则会在运行时触发 `NullReferenceException`。现在你已经建立了委托基础设施，请观察对 `Program` 类的更新：

### 启用多播

回顾一下，.NET 委托具有内置的多播能力。换句话说，一个委托对象可以维护一个要调用的方法列表，而不仅仅是单个方法。当你想要向委托对象添加多个方法时，只需使用重载的 `+=` 运算符，而不是直接赋值。为了在 `Car` 类上启用多播，你可以像这样更新 `RegisterWithCarEngine()` 方法：

```csharp
public class Car
{
    // 现在支持多播！
    // 注意我们现在使用的是 += 运算符，而不是
    // 赋值运算符 (=)。
    public void RegisterWithCarEngine(CarEngineHandler methodToCall)
    {
        listOfHandlers += methodToCall;
    }
    ...
}
```

当你在委托对象上使用 `+=` 运算符时，编译器会将其解析为对静态 `Delegate.Combine()` 方法的调用。实际上，你也可以直接调用 `Delegate.Combine()`；然而，`+=` 运算符提供了一种更简单的替代方案。无需修改你当前的 `RegisterWithCarEngine()` 方法，但这里有一个使用 `Delegate.Combine()` 而非 `+=` 运算符的示例：

```csharp
public void RegisterWithCarEngine( CarEngineHandler methodToCall )
{
    if (listOfHandlers == null)
        listOfHandlers = methodToCall;
    else
        listOfHandlers = Delegate.Combine(listOfHandlers, methodToCall) as CarEngineHandler;
}
```

无论如何，调用者现在可以为同一个回调通知注册多个目标。这里，第二个处理程序将传入的消息转换为大写，仅用于显示目的：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 委托作为事件启用器 *****\n");
        // 首先，创建一个 Car 对象。
        Car c1 = new Car("SlugBug", 100, 10);
        // 为通知注册多个目标。
        c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));
        c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent2));
        // 加速（这将触发事件）。
        Console.WriteLine("***** 加速中 *****");
        for (int i = 0; i < 6; i++)
            c1.Accelerate(20);
        Console.ReadLine();
    }
    public static void OnCarEngineEvent(string msg)
    {
        Console.WriteLine("\n***** 来自汽车对象的消息 *****");
        Console.WriteLine("=> {0}", msg);
        Console.WriteLine("***********************************\n");
    }
    public static void OnCarEngineEvent2(string msg)
    {
        Console.WriteLine("=> {0}", msg.ToUpper());
    }
}
```

### 从委托的调用列表中移除目标

`Delegate` 类还定义了一个静态的 `Remove()` 方法，允许调用者动态地从委托对象的调用列表中移除一个方法。这使得调用者可以在运行时轻松地“取消订阅”某个给定的通知。虽然你可以直接在代码中调用 `Delegate.Remove()`，但 C# 开发者可以使用 `-=` 运算符作为方便的简写符号。让我们为 `Car` 类添加一个新方法，允许调用者从调用列表中移除一个方法。

```csharp
public class Car
{
    ...
    public void UnRegisterWithCarEngine(CarEngineHandler methodToCall)
    {
        listOfHandlers -= methodToCall;
    }
}
```

通过对 `Car` 类进行当前更新，你可以通过如下更新 `Main()` 方法来停止在第二个处理程序上接收引擎通知：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 委托作为事件启用器 *****\n");
    // 首先，创建一个 Car 对象。
    Car c1 = new Car("SlugBug", 100, 10);
    c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));
    // 这次，保留委托对象，
    // 以便稍后取消注册。
    Car.CarEngineHandler handler2 = new Car.CarEngineHandler(OnCarEngineEvent2);
    c1.RegisterWithCarEngine(handler2);
    // 加速（这将触发事件）。
    Console.WriteLine("***** 加速中 *****");
    for (int i = 0; i < 6; i++)
        c1.Accelerate(20);
    // 从第二个处理程序取消注册。
    c1.UnRegisterWithCarEngine(handler2);
    // 我们将不再看到“大写”消息！
    Console.WriteLine("***** 加速中 *****");
    for (int i = 0; i < 6; i++)
        c1.Accelerate(20);
    Console.ReadLine();
}
```

`Main()` 中的一个区别是，这次你创建了一个 `Car.CarEngineHandler` 对象并将其存储在一个局部变量中，以便稍后可以使用此对象取消注册通知。因此，当你第二次加速 `Car` 对象时，你将不再看到传入消息数据的大写版本，因为你已从委托的调用列表中移除了这个目标。

`源代码`

你可以在 `Chapter` `10` 子目录中找到 `CarDelegate` 项目。

### 方法组转换语法

在之前的 `CarDelegate` 示例中，你显式创建了 `Car.CarEngineHandler` 委托对象的实例来注册和取消注册引擎通知。

# 理解委托与事件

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

可以肯定的是，如果你需要调用 `MulticastDelegate` 或 `Delegate` 的任何继承成员，手动创建委托变量是最直接的方式。然而，在大多数情况下，你并不真正需要保留委托对象。相反，你通常只需要使用委托对象来将方法名作为构造函数参数传入。

作为一种简化，C# 提供了一种称为方法组转换的快捷方式。此功能允许你在调用接受委托作为参数的方法时，直接提供方法名，而不是委托对象。

**注意**

正如你将在本章后面看到的，你也可以使用方法组转换语法来简化如何注册 C# 事件。

为了说明，创建一个名为 `CarDelegateMethodGroupConversion` 的新控制台应用程序项目，并插入包含你在 `CarDelegate` 项目中定义的 `Car` 类的文件（并将 `Car.cs` 文件中的命名空间名称更新为与你新的命名空间名称匹配）。现在，考虑以下 `Program` 类，它使用方法组转换来注册和取消注册引擎通知：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 方法组转换 *****\n");
        Car c1 = new Car();
        // 注册简单的方法名。
        c1.RegisterWithCarEngine(CallMeHere);
        Console.WriteLine("***** 加速中 *****");
        for (int i = 0; i < 10; i++)
        {
            c1.Accelerate(10);
        }
        // 取消注册。
        c1.UnRegisterWithCarEngine(CallMeHere);
        // 加速时不会打印任何内容。
        for (int i = 0; i < 10; i++)
        {
            c1.Accelerate(10);
        }
        Console.ReadLine();
    }
    static void CallMeHere(string msg)
    {
        Console.WriteLine("=> 收到的 Car 消息: {0}", msg);
    }
}
```

请注意，你没有直接分配关联的委托对象，而只是指定了一个与委托预期签名匹配的方法（在本例中，是一个返回 `void` 并接受单个 `string` 的方法）。需要理解的是，C# 编译器仍然在确保类型安全。因此，如果 `CallMeHere()` 方法不接受 `string` 参数且不返回 `void`，你将收到一个编译器错误。

**源代码**

你可以在 `Chapter` `10` 子目录中找到 `CarDelegateMethodGroupConversion` 项目。

## 理解泛型委托

在上一章中，我提到 C# 允许你定义泛型委托类型。例如，假设你想定义一个委托类型，它可以调用任何返回 `void` 且接收单个参数的方法。如果涉及的参数类型可能不同，你可以使用类型参数来建模。为了说明这一点，请考虑在一个名为 `GenericDelegate` 的新控制台应用程序项目中的以下代码：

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

            MyGenericDelegate<int> intTarget =
                new MyGenericDelegate<int>(IntTarget);
            intTarget(9);
            Console.ReadLine();
        }

        static void StringTarget(string arg)
        {
            Console.WriteLine("大写形式的参数是: {0}", arg.ToUpper());
        }

        static void IntTarget(int arg)
        {
            Console.WriteLine("++arg 的值是: {0}", ++arg);
        }
    }
}
```

请注意，`MyGenericDelegate<T>` 定义了一个类型参数，该参数表示要传递给委托目标的参数。在创建此类型的实例时，你需要指定类型参数的值以及委托将要调用的方法名称。因此，如果你指定了字符串类型，则需要向目标方法发送一个字符串值。

```csharp
// 创建一个 MyGenericDelegate 的实例
// 并将 string 作为类型参数。
MyGenericDelegate<string> strTarget =
    new MyGenericDelegate<string>(StringTarget);
strTarget("一些字符串数据");
```

鉴于 `strTarget` 对象的格式，`StringTarget()` 方法现在必须接收一个字符串作为参数。

```csharp
static void StringTarget(string arg)
{
    Console.WriteLine("大写形式的参数是: {0}", arg.ToUpper());
}
```

**源代码**

你可以在第 10 章子目录中找到 `GenericDelegate` 项目。

### 泛型 `Action<>` 和 `Func<>` 委托

在本章中，你已经看到，当你想要使用委托在应用程序中启用回调时，通常遵循以下步骤：

1. 定义一个与所指向方法格式匹配的自定义委托。
2. 创建自定义委托的实例，将方法名称作为构造函数参数传入。
3. 通过对委托对象调用 `Invoke()` 来间接调用该方法。

当你采用这种方法时，通常会得到许多自定义委托，这些委托可能除了当前任务之外永远不会被使用（例如，`MyGenericDelegate<T>`、`CarEngineHandler` 等）。虽然你的项目确实可能需要一个自定义的、具有唯一名称的委托类型，但其他时候，委托类型的具体名称并不重要。在许多情况下，你只是想要“某个委托”，它接收一组参数，并且可能有一个非 `void` 的返回值。在这些情况下，你可以使用框架内置的 `Action<>` 和 `Func<>` 委托类型。为了说明它们的实用性，创建一个名为 `ActionAndFuncDelegates` 的新控制台应用程序项目。

泛型 `Action<>` 委托定义在 `mscorlib.dll` 和 `System.Core.dll` 程序集的 `System` 命名空间中。你可以使用这个泛型委托来“指向”一个最多接收 16 个参数（这应该足够了！）并返回 `void` 的方法。现在回想一下，因为 `Action<>` 是一个泛型委托，你还需要指定每个参数的基础类型。

更新你的 `Program` 类，定义一个接收三个（或更多）不同参数的新静态方法。示例如下：

```csharp
// 这是 Action 委托的目标。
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

现在，无需手动构建自定义委托来将程序流程传递给 `DisplayMessage()` 方法，你可以直接使用现成的 `Action<>` 委托，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Action 和 Func 的乐趣 *****");
    // 使用 Action 委托指向 DisplayMessage。
    Action<string, ConsoleColor, int> actionTarget =
        new Action<string, ConsoleColor, int>(DisplayMessage);
    actionTarget("Action 消息!", ConsoleColor.Yellow, 5);
    Console.ReadLine();
}
```

如你所见，使用 `Action<>` 委托省去了你定义自定义委托类型的麻烦。但是，请记住，`Action<>` 委托类型只能指向返回 `void` 的方法。如果你想指向一个有返回值的方法（并且不想自己编写自定义委托），你可以使用 `Func<>`。

泛型 `Func<>` 委托可以指向那些（像 `Action<>` 一样）最多接收 16 个参数并具有自定义返回值的方法。为了说明这一点，向 `Program` 类添加以下新方法：

```
// Func 委托的目标。
static int Add(int x, int y)
{
    return x + y;
}
```

在本章前面，我让你构建了一个自定义的 `BinaryOp` 委托来“指向”加法和减法方法。但是，你可以使用一个总共接收三个类型参数的 `Func<>` 版本来简化你的工作。请注意，`Func<>` 的最后一个类型参数始终是方法的返回值。为了巩固这一点，假设 `Program` 类还定义了以下方法：

```
static string SumToString(int x, int y)
{
    return (x + y).ToString();
}
```

现在，`Main()` 方法可以像这样调用这些方法：

```
Func funcTarget = new Func(Add);
int result = funcTarget.Invoke(40, 40);
Console.WriteLine("40 + 40 = {0}", result);
Func funcTarget2 = new Func(SumToString);
string sum = funcTarget2(90, 300);
Console.WriteLine(sum);
```

另外请记住，方法组转换语法允许你将前面的代码简化为以下形式：

```
Func funcTarget = Add;
int result = funcTarget.Invoke(40, 40);
Console.WriteLine("40 + 40 = {0}", result);
Func funcTarget2 = SumToString;
string sum = funcTarget2(90, 300);
Console.WriteLine(sum);
```

无论如何，鉴于 `Action<>` 和 `Func<>` 可以省去你手动定义自定义委托的步骤，你可能会想是否应该一直使用它们。答案，就像编程的许多方面一样，是“视情况而定”。在许多情况下，`Action<>` 和 `Func<>` 将是首选的操作方式（并非双关语）。但是，如果你需要一个你认为能更好地捕捉问题域的自定义名称的委托，那么构建一个自定义委托就像编写一条代码语句一样简单。在本书的剩余部分，你将看到这两种方法。

`注意`

许多重要的 .NET API 都大量使用了 `Action<>` 和 `Func<>` 委托，包括并行编程框架和 LINQ（以及其他）。

至此，我们对 .NET 委托类型的初步介绍就结束了。你将在本章结尾以及第 19 章（在探讨多线程和异步调用时）再次了解使用委托的一些其他细节。接下来，让我们继续讨论 C# `event` 关键字的相关主题。

`源代码`

你可以在第 10 章子目录中找到 `ActionAndFuncDelegates` 项目。

### 理解 C# 事件

委托是一种相当有趣的构造，它使得内存中的对象能够进行双向通信。然而，直接使用原始委托可能需要编写一些样板代码（定义委托、声明必要的成员变量、创建自定义的注册和注销方法来保持封装性等）。

此外，当你将原始委托用作应用程序的回调机制时，如果你没有将类的委托成员变量定义为私有，调用者将能够直接访问委托对象。在这种情况下，调用者可以将该变量重新赋值为一个新的委托对象（实际上会删除当前要调用的函数列表），更糟糕的是，调用者将能够直接调用委托的调用列表。为了说明这个问题，请考虑对之前 `CarDelegate` 示例中的 `Car` 类进行如下重写（和简化）：

```
public class Car
{
    public delegate void CarEngineHandler(string msgForCaller);
    // 现在是公共成员！
    public CarEngineHandler listOfHandlers;
    // 直接触发 Exploded 通知。
    public void Accelerate(int delta)
    {
        if (listOfHandlers != null)
            listOfHandlers("抱歉，这辆车已经报废了...");
    }
}
```

请注意，你不再拥有用自定义注册方法封装的私有委托成员变量。因为这些成员确实是公共的，调用者可以直接访问 `listOfHandlers` 成员变量，将此类型重新赋值为新的 `CarEngineHandler` 对象，并在其认为合适时随时调用该委托。

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 啊！没有封装！*****\n");
        // 创建一辆 Car。
        Car myCar = new Car();
        // 我们可以直接访问委托！
        myCar.listOfHandlers = new Car.CarEngineHandler(CallWhenExploded);
        myCar.Accelerate(10);
        // 我们现在可以将其赋值为一个全新的对象...
        // 这至少会造成混淆。
        myCar.listOfHandlers = new Car.CarEngineHandler(CallHereToo);
        myCar.Accelerate(10);
        // 调用者甚至可以直接调用委托！
        myCar.listOfHandlers.Invoke("嘻，嘻，嘻...");
        Console.ReadLine();
    }
    static void CallWhenExploded(string msg)
    { Console.WriteLine(msg); }
    static void CallHereToo(string msg)
    { Console.WriteLine(msg); }
}
```

公开公共委托成员破坏了封装性，这不仅会导致代码难以维护（和调试），还可能使你的应用程序面临安全风险！以下是当前示例的输出：

```
***** 啊！没有封装！*****
抱歉，这辆车已经报废了...
抱歉，这辆车已经报废了...
嘻，嘻，嘻...
```

显然，你不会希望赋予其他应用程序更改委托指向对象或在未经你许可的情况下调用其成员的能力。鉴于此，通常的做法是将委托成员变量声明为私有。

#### 源代码

你可以在 `Chapter` `10` 子目录中找到 `PublicDelegateProblem` 项目。

#### C# event 关键字

作为一种快捷方式，这样你就不必构建自定义方法来向委托的调用列表添加或移除方法，C# 提供了 `event` 关键字。当编译器处理 `event` 关键字时，会自动为你提供注册和注销方法，以及委托类型所需的任何成员变量。这些委托成员变量始终声明为私有，因此不会直接从触发事件的对象中暴露出来。可以肯定的是，`event` 关键字可用于简化自定义类向外部对象发送通知的方式。

定义事件是一个两步过程。首先，你需要定义一个委托类型（或重用现有类型），该类型将保存事件触发时要调用的方法列表。接下来，你根据相关的委托类型声明一个事件（使用 C# `event` 关键字）。

为了说明 `event` 关键字，创建一个名为 `CarEvents` 的新控制台应用程序。在此版本的 `Car` 类中，你将定义两个名为 `AboutToBlow` 和 `Exploded` 的事件。这些事件与一个名为 `CarEngineHandler` 的委托类型相关联。以下是对 `Car` 类的初步更新：

```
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

向调用者发送事件就像按名称指定事件以及关联委托定义的任何必需参数一样简单。为了确保调用者确实已注册该事件，你需要在调用委托的方法集之前，检查事件是否为 `null` 值。考虑到这些要点，以下是 `Car` 的 `Accelerate()` 方法的新版本：

### 事件的内幕

当编译器处理 C# `event` 关键字时，它会生成两个隐藏方法，一个带有 `add_` 前缀，另一个带有 `remove_` 前缀。每个前缀后面都跟着 C# 事件的名称。例如，`Exploded` 事件会生成两个名为 `add_Exploded()` 和 `remove_Exploded()` 的隐藏方法。如果你查看 `add_AboutToBlow()` 背后的 CIL 指令，你会发现对 `Delegate.Combine()` 方法的调用。请考虑部分 CIL 代码：

```
.method public hidebysig specialname instance void
add_AboutToBlow(class CarEvents.Car/CarEngineHandler 'value') cil managed
{
    ...
    call class [mscorlib]System.Delegate
    [mscorlib]System.Delegate::Combine(
        class [mscorlib]System.Delegate, class [mscorlib]System.Delegate)
    ...
}
```

正如你所料，`remove_AboutToBlow()` 会代表你调用 `Delegate.Remove()`。

```
.method public hidebysig specialname instance void
remove_AboutToBlow(class CarEvents.Car/CarEngineHandler 'value')
cil managed
{
    ...
    call class [mscorlib]System.Delegate
    [mscorlib]System.Delegate::Remove(
        class [mscorlib]System.Delegate, class [mscorlib]System.Delegate)
    ...
}
```

最后，表示事件本身的 CIL 代码使用 `.addon` 和 `.removeon` 指令来映射要调用的正确 `add_XXX()` 和 `remove_XXX()` 方法的名称。

```
.event CarEvents.Car/EngineHandler AboutToBlow
{
    .addon instance void CarEvents.Car::add_AboutToBlow
        (class CarEvents.Car/CarEngineHandler)
    .removeon instance void CarEvents.Car::remove_AboutToBlow
        (class CarEvents.Car/CarEngineHandler)
}
```

既然你已经了解了如何构建一个能够发送 C# 事件的类（并且意识到事件不过是一种节省打字时间的方式），那么下一个重要问题就是如何在调用者端监听传入的事件。

### 监听传入事件

C# 事件也简化了调用方注册事件处理程序的操作。调用方无需指定自定义辅助方法，只需直接使用 `+=` 和 `-=` 运算符（这会在后台触发正确的 `add_XXX()` 或 `remove_XXX()` 方法）。当您想要注册一个事件时，请遵循如下所示的模式：

```
// NameOfObject.NameOfEvent += new RelatedDelegate(functionToCall);
//
Car.CarEngineHandler d = new Car.CarEngineHandler(CarExplodedEventHandler);
myCar.Exploded += d;
```

当您想要从事件源分离时，请使用 `-=` 运算符，遵循如下模式：

```
// NameOfObject.NameOfEvent -= new RelatedDelegate(functionToCall);
//
myCar.Exploded -= d;
```

鉴于这些非常可预测的模式，以下是重构后的 `Main()` 方法，现在使用了 C# 事件注册语法：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with Events *****\n");
        Car c1 = new Car("SlugBug", 100, 10);
        // 注册事件处理程序。
        c1.AboutToBlow += new Car.CarEngineHandler(CarIsAlmostDoomed);
        c1.AboutToBlow += new Car.CarEngineHandler(CarAboutToBlow);
        Car.CarEngineHandler d = new Car.CarEngineHandler(CarExploded);
        c1.Exploded += d;
        Console.WriteLine("***** Speeding up *****");
        for (int i = 0; i < 6; i++)
            c1.Accelerate(20);
        c1.Exploded -= d;
        Console.WriteLine("\n***** Speeding up *****");
        for (int i = 0; i < 6; i++)
            c1.Accelerate(20);
        Console.ReadLine();
    }
    public static void CarIsAlmostDoomed(string msg)
    { Console.WriteLine("=> Critical Message from Car: {0}", msg); }
    public static void CarAboutToBlow(string msg)
    { Console.WriteLine("=> Critical Message from Car: {0}", msg); }
    public static void CarExploded(string msg)
    { Console.WriteLine(msg); }
}
```

为了进一步简化事件注册，您可以使用方法组转换。考虑以下 `Main()` 的迭代版本：

```
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Events *****\n");
    Car c1 = new Car("SlugBug", 100, 10);
    // 注册事件处理程序。
    c1.AboutToBlow += CarIsAlmostDoomed;
    c1.AboutToBlow += CarAboutToBlow;
    c1.Exploded += CarExploded;
    Console.WriteLine("***** Speeding up *****");
    for (int i = 0; i < 6; i++)
        c1.Accelerate(20);
    c1.Exploded -= CarExploded;
    Console.WriteLine("\n***** Speeding up *****");
    for (int i = 0; i < 6; i++)
        c1.Accelerate(20);
    Console.ReadLine();
}
```

### 使用 Visual Studio 简化事件注册

Visual Studio 为注册事件处理程序的过程提供了辅助。当您在事件注册期间应用 `+=` 语法时，您会看到一个 `IntelliSense` 窗口弹出，提示您按 `Tab` 键来自动完成关联的委托实例（见图 10-2），该实例是使用方法组转换语法捕获的。

![A340876_8_En_10_Fig2_HTML.jpg](img/A340876_8_En_10_Fig2_HTML.jpg)

图 10-2. 委托选择 `IntelliSense`

按下 `Tab` 键后，`IDE` 将自动生成新方法，如图 10-3 所示。

![A340876_8_En_10_Fig3_HTML.jpg](img/A340876_8_En_10_Fig3_HTML.jpg)

图 10-3. 委托目标格式 `IntelliSense`

至此，你已经配置了汽车以发送两个自定义事件，而无需定义自定义注册函数或声明委托成员变量。稍后你将看到如何使用这辆新汽车，但首先让我们更详细地了解一下事件架构。

```
public void Accelerate(int delta)
{
    // 如果汽车报废，触发 Exploded 事件。
    if (carIsDead)
    {
        if (Exploded != null)
            Exploded("抱歉，这辆车已经报废了...");
    }
    else
    {
        CurrentSpeed += delta;
        // 快要报废了？
        if (10 == MaxSpeed - CurrentSpeed
            && AboutToBlow != null)
        {
            AboutToBlow("小心点，伙计！要爆炸了！");
        }
        // 仍然正常！
        if (CurrentSpeed >= MaxSpeed)
            carIsDead = true;
        else
            Console.WriteLine("CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

请注意，存根代码采用了委托目标的正确格式（注意此方法已声明为 `static`，因为事件是在一个静态方法中注册的）。

```
static void NewCar_AboutToBlow(string msg)
{
// 删除下面这一行并添加您的代码！
throw new NotImplementedException();
}
```

IntelliSense 可用于基类库中的所有 .NET 事件。这个 IDE 功能可以节省大量时间，因为它免去了您搜索 .NET 帮助系统来确定特定事件应使用哪个正确委托以及委托目标方法格式的麻烦。

### 使用 C# 6.0 空条件运算符清理事件调用

在当前示例中，您很可能注意到，在向任何监听器触发事件之前，您都确保检查了 `null`。这一点很重要，因为如果没有人监听您的事件，但您仍然触发了它，您将在运行时收到一个空引用异常。虽然这很重要，但您可能同意，进行多次针对 `null` 的条件检查有点笨拙。

值得庆幸的是，自 C# 6 发布以来，您可以利用空条件运算符（`?`），它本质上会自动执行这种检查。请注意，在使用这种新的简化语法时，您必须手动调用底层委托的 `Invoke()` 方法。例如，与其这样写：

```
// 如果汽车报废，触发 Exploded 事件。
if (carIsDead)
{
if (Exploded != null)
Exploded("Sorry, this car is dead...");
}
```

您现在可以简单地这样写：

```
// 如果汽车报废，触发 Exploded 事件。
if (carIsDead)
{
Exploded?.Invoke("Sorry, this car is dead...");
}
```

您也可以以类似的方式更新触发 `AboutToBlow` 事件的代码（请注意，这里我将 `null` 检查移出了原始的 `if` 语句）：

```
// 快要报废了？
if (10 == MaxSpeed - CurrentSpeed)
{
AboutToBlow?.Invoke("Careful buddy!  Gonna blow!");
}
```

由于语法简化，您在触发事件时可能会更倾向于使用空条件运算符。不过，在必要时手动检查 `null` 仍然是完全可以接受的。

**源代码**

您可以在 `Chapter` `10` 子目录中找到 `CarEvents` 项目。

### 创建自定义事件参数

说实话，对于当前版本的 `Car` 类，你还可以做最后一项改进，使其与微软推荐的事件模式保持一致。当你开始探索基类库中特定类型发送的事件时，你会发现底层委托的第一个参数是 `System.Object`，第二个参数是 `System.EventArgs` 的子类。

`System.Object` 参数代表发送事件的对象引用（例如 `Car`），而第二个参数代表当前事件的相关信息。`System.EventArgs` 基类表示不发送任何自定义信息的事件。

```
public class EventArgs
{
public static readonly EventArgs Empty;
public EventArgs();
}
```

对于简单事件，你可以直接传递 `EventArgs` 的实例。但是，当你想传递自定义数据时，应该构建一个从 `EventArgs` 派生的合适类。在本例中，假设你有一个名为 `CarEventArgs` 的类，它维护一个表示发送给接收者的消息的字符串。

```
public class CarEventArgs : EventArgs
{
public readonly string msg;
public CarEventArgs(string message)
{
msg = message;
}
}
```

有了这个类，你现在可以按如下方式更新 `CarEngineHandler` 委托类型定义（事件保持不变）：

```
public class Car
{
public delegate void CarEngineHandler(object sender, CarEventArgs e);
...
}
```

现在，当从 `Accelerate()` 方法内部触发事件时，你需要提供当前 `Car` 的引用（通过 `this` 关键字）和一个 `CarEventArgs` 类型的实例。例如，考虑以下部分更新：

```
public void Accelerate(int delta)
{
// 如果汽车报废，触发 Exploded 事件。
if (carIsDead)
{
Exploded?.Invoke(this, new CarEventArgs("抱歉，这辆车已经报废了..."));
}
...
}
```

在调用方，你只需要更新事件处理程序以接收传入参数，并通过只读字段获取消息。示例如下：

```
public static void CarAboutToBlow(object sender, CarEventArgs e)
{
Console.WriteLine("{0} 说：{1}", sender, e.msg);
}
```

如果接收者想要与发送事件的对象交互，可以显式转换 `System.Object`。通过此引用，你可以使用发送事件通知的对象的任何公共成员。

```
public static void CarAboutToBlow(object sender, CarEventArgs e)
{
// 为了安全起见，在转换前进行运行时检查。
if (sender is Car c)
{
Console.WriteLine("来自 {0} 的关键消息：{1}", c.PetName, e.msg);
}
}
```

**源代码**

你可以在第 `10` 章的 `Chapter` 子目录中找到 `CarEventArgs` 项目。

### 泛型 `EventHandler<T>` 委托

鉴于许多自定义委托都将 `object` 作为第一个参数，将 `EventArgs` 子类作为第二个参数，你可以通过使用泛型 `EventHandler<T>` 类型进一步简化前面的示例，其中 `T` 是你的自定义 `EventArgs` 类型。考虑对 `Car` 类型的以下更新（注意你不再需要定义自定义委托类型）：

```
public class Car
{
public event EventHandler Exploded;
public event EventHandler AboutToBlow;
}
```

然后，`Main()` 方法可以在之前指定 `CarEventHandler` 的任何地方使用 `EventHandler<CarEventArgs>`（或者再次使用方法组转换）。

```
static void Main(string[] args)
{
Console.WriteLine("***** 规范且恰当的事件 *****\n");
// 像往常一样制造一辆汽车。
Car c1 = new Car("SlugBug", 100, 10);
// 注册事件处理程序。
c1.AboutToBlow += CarIsAlmostDoomed;
c1.AboutToBlow += CarAboutToBlow;
EventHandler d = new EventHandler(CarExploded);
c1.Exploded += d;
...
}
```

太棒了！至此，你已经了解了在 C# 语言中使用委托和事件的核心方面。虽然你可以将这些信息用于几乎所有回调需求，但本章将以一些最终的简化内容作为结尾，特别是匿名方法和 Lambda 表达式。

**源代码**

你可以在第 `10` 章的 `Chapter` 子目录中找到 `GenericCarEventArgs` 项目。

### 理解 C# 匿名方法

如你所见，当调用方想要监听传入事件时，它必须在类（或结构体）中定义一个与关联委托签名匹配的自定义方法。示例如下：

```
class Program
{
static void Main(string[] args)
{
SomeType t = new SomeType();
// 假设 "SomeDelegate" 可以指向不带参数且返回 void 的方法。
t.SomeEvent += new SomeDelegate(MyEventHandler);
}
// 通常仅由 SomeDelegate 对象调用。
public static void MyEventHandler()
{
// 事件触发时执行某些操作。
}
}
```

然而，仔细想想，像 `MyEventHandler()` 这样的方法除了被调用委托调用外，很少被程序的任何其他部分调用。就生产力而言，手动定义一个单独的方法供委托对象调用有点麻烦（尽管这绝不是致命问题）。

为了解决这个问题，可以在事件注册时直接将事件与一段代码语句关联起来。正式地，这种代码被称为**匿名方法**。为了说明语法，请查看以下 `Main()` 方法，它使用匿名方法（而不是特定命名的事件处理程序）处理从 `Car` 类发送的事件：

# 匿名方法与 Lambda 表达式

## 匿名方法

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
            Console.WriteLine("哎呀！开得太快了！");
        };
        c1.AboutToBlow += delegate(object sender, CarEventArgs e)
        {
            Console.WriteLine("来自汽车的消息：{0}", e.msg);
        };
        c1.Exploded += delegate(object sender, CarEventArgs e)
        {
            Console.WriteLine("来自汽车的致命消息：{0}", e.msg);
        };
        // 这将最终触发事件。
        for (int i = 0; i < 6; i++)
            c1.Accelerate(20);
        Console.ReadLine();
    }
}
```

**注意**：匿名方法的最后一个花括号必须以分号结尾。如果忘记这样做，将会出现编译错误。

再次注意，`Program` 类型不再定义特定的静态事件处理程序，如 `CarAboutToBlow()` 或 `CarExploded()`。相反，未命名（即匿名）方法在调用方使用 `+=` 语法处理事件时内联定义。匿名方法的基本语法与以下伪代码匹配：

```csharp
class Program
{
    static void Main(string[] args)
    {
        SomeType t = new SomeType();
        t.SomeEvent += delegate (可选指定委托参数)
        { /* 语句 */ };
    }
}
```

在前面的 `Main()` 方法中处理第一个 `AboutToBlow` 事件时，请注意你没有指定委托传递的参数。

```csharp
c1.AboutToBlow += delegate
{
    Console.WriteLine("哎呀！开得太快了！");
};
```

严格来说，你不需要接收特定事件发送的传入参数。但是，如果你想利用可能的传入参数，则需要指定委托类型原型中的参数（如第二个 `AboutToBlow` 和 `Exploded` 事件的处理所示）。示例如下：

```csharp
c1.AboutToBlow += delegate(object sender, CarEventArgs e)
{
    Console.WriteLine("来自汽车的关键消息：{0}", e.msg);
};
```

### 访问局部变量

匿名方法的一个有趣特性是能够访问定义它的方法中的局部变量。从形式上讲，这些变量被称为匿名方法的外部变量。关于匿名方法作用域与定义方法作用域之间的交互，有几个重要点需要提及。

- 匿名方法不能访问定义方法中的 `ref` 或 `out` 参数。
- 匿名方法不能拥有与外部方法中局部变量同名的局部变量。
- 匿名方法可以访问外部类作用域中的实例变量（或静态变量，视情况而定）。
- 匿名方法可以声明与外部类成员变量同名的局部变量（局部变量拥有独立的作用域，并会隐藏外部类成员变量）。

假设你的 `Main()` 方法定义了一个名为 `aboutToBlowCounter` 的局部整数。在处理 `AboutToBlow` 事件的匿名方法中，你将把这个计数器加一，并在 `Main()` 方法结束前打印出总数。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Anonymous Methods *****\n");
    int aboutToBlowCounter = 0;
    // 像往常一样制造一辆汽车。
    Car c1 = new Car("SlugBug", 100, 10);
    // 将事件处理程序注册为匿名方法。
    c1.AboutToBlow += delegate
    {
        aboutToBlowCounter++;
        Console.WriteLine("Eek! Going too fast!");
    };
    c1.AboutToBlow += delegate(object sender, CarEventArgs e)
    {
        aboutToBlowCounter++;
        Console.WriteLine("Critical Message from Car: {0}", e.msg);
    };
    // 这最终会触发事件。
    for (int i = 0; i < 6; i++)
        c1.Accelerate(20);
    Console.WriteLine("AboutToBlow event was fired {0} times.",
        aboutToBlowCounter);
    Console.ReadLine();
}
```

运行这个更新后的 `Main()` 方法后，你会发现最后的 `Console.WriteLine()` 报告 `AboutToBlow` 事件被触发了两次。

**源代码**：你可以在 `Chapter` `10` 子目录中找到 `AnonymousMethods` 项目。

## 理解 Lambda 表达式

为了结束对 .NET 事件架构的探讨，你将学习 C# lambda 表达式。正如刚才所解释的，C# 支持通过使用匿名方法将代码语句块直接分配给事件来“内联”处理事件，而不是构建一个独立的方法供底层委托调用。Lambda 表达式不过是一种编写匿名方法的简洁方式，并最终简化了你使用 .NET 委托类型的方式。

为了给学习 lambda 表达式做好准备，创建一个名为 `SimpleLambdaExpressions` 的新控制台应用程序项目。首先，考虑泛型 `List<T>` 类的 `FindAll()` 方法。当你需要从集合中提取一个子集时，可以调用此方法，其原型如下：

```csharp
// System.Collections.Generic.List 类的方法。
public List<T> FindAll(Predicate<T> match)
```

如你所见，此方法返回一个新的 `List<T>`，代表数据的子集。还要注意，`FindAll()` 的唯一参数是类型为 `System.Predicate<T>` 的泛型委托。这个委托类型可以指向任何返回 `bool` 且只接受一个类型参数作为唯一输入参数的方法。

```csharp
// 此委托被 FindAll() 方法用于提取子集。
public delegate bool Predicate<T>(T obj);
```

当你调用 `FindAll()` 时，`List<T>` 中的每个项都会被传递给 `Predicate<T>` 对象所指向的方法。该方法的实现会执行一些计算，以查看传入的数据是否符合必要的条件，并返回 `true` 或 `false`。如果此方法返回 `true`，该项将被添加到代表子集的新 `List<T>` 中（明白了吗？）。

在你看到 lambda 表达式如何简化 `FindAll()` 的使用之前，让我们先用长格式符号，直接使用委托对象来解决这个问题。在你的 `Program` 类型中添加一个方法（命名为 `TraditionalDelegateSyntax()`），该方法与 `System.Predicate<T>` 类型交互，以找出整数 `List<T>` 中的偶数。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with Lambdas *****\n");
        TraditionalDelegateSyntax();
        Console.ReadLine();
    }
    static void TraditionalDelegateSyntax()
    {
        // 创建一个整数列表。
        List<int> list = new List<int>();
        list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
        // 使用传统的委托语法调用 FindAll()。
        Predicate<int> callback = IsEvenNumber;
        List<int> evenNumbers = list.FindAll(callback);
        Console.WriteLine("Here are your even numbers:");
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

这里，你有一个方法（`IsEvenNumber()`），它负责通过 C# 取模运算符 `%` 测试传入的整数参数是否为偶数。如果你运行应用程序，你会发现数字 20、4、8 和 44 被打印到控制台。

虽然这种处理委托的传统方法按预期工作，但 `IsEvenNumber()` 方法仅在有限的情况下被调用——具体来说，就是当你调用 `FindAll()` 时，这让你背负了一个完整方法定义的包袱。如果你改用匿名方法，你的代码会简洁得多。考虑 `Program` 类的以下新方法：

```csharp
static void AnonymousMethodSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
    // 现在，使用匿名方法。
    List<int> evenNumbers = list.FindAll(delegate(int i)
    { return (i % 2) == 0; } );
    Console.WriteLine("Here are your even numbers:");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

在这种情况下，你无需直接创建 `Predicate<T>` 委托对象并编写独立方法，而是可以匿名地内联一个方法。虽然这朝着正确的方向迈进了一步，但你仍然需要使用 `delegate` 关键字（或强类型的 `Predicate<T>`），并且必须确保参数列表完全匹配。

```csharp
List<int> evenNumbers = list.FindAll(
    delegate(int i)
    {
        return (i % 2) == 0;
    }
);
```

Lambda 表达式可以进一步简化对 `FindAll()` 的调用。使用 lambda 语法时，底层委托对象的痕迹完全消失。请考虑 `Program` 类中的以下新方法：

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

在此例中，请注意传入 `FindAll()` 方法的相当奇怪的代码语句，它实际上是一个 lambda 表达式。在这个示例的迭代中，完全看不到 `Predicate<T>` 委托（或 `delegate` 关键字）的痕迹。你只需指定 lambda 表达式。

```csharp
i => (i % 2) == 0
```

在分解此语法之前，首先要理解 lambda 表达式可以用于任何你原本会使用匿名方法或强类型委托的地方（通常按键次数更少）。在底层，C# 编译器会将表达式转换为使用 `Predicate<T>` 委托类型的标准匿名方法（可通过 `ildasm.exe` 或 `reflector.exe` 验证）。具体来说，以下代码语句：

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

编写 lambda 表达式时，首先定义参数列表，后跟 `=>` 标记（C# 中表示 lambda 演算中 lambda 运算符的标记），再跟一组将处理这些参数的语句（或单个语句）。从高层次来看，lambda 表达式可以理解如下：

```
要处理的参数 => 处理它们的语句
```

在 `LambdaExpressionSyntax()` 方法中，分解如下：

```csharp
// "i" 是我们的参数列表。
// "(i % 2) == 0" 是处理 "i" 的语句集。
List<int> evenNumbers = list.FindAll(i => (i % 2) == 0);
```

lambda 表达式的参数可以是显式类型或隐式类型。目前，表示 `i` 参数（一个整数）的底层数据类型是隐式确定的。编译器能够根据整个 lambda 表达式和底层委托的上下文推断出 `i` 是整数。但是，也可以通过将数据类型和变量名包裹在一对圆括号中，显式定义表达式中每个参数的类型，如下所示：

```csharp
// 现在，显式声明参数类型。
List<int> evenNumbers = list.FindAll((int i) => (i % 2) == 0);
```

如你所见，如果 lambda 表达式只有一个隐式类型的参数，则可以省略参数列表的圆括号。如果你希望 lambda 参数的使用保持一致，可以始终将参数列表包裹在圆括号内，得到如下表达式：

```csharp
List<int> evenNumbers = list.FindAll((i) => (i % 2) == 0);
```

最后，请注意当前表达式并未包裹在圆括号中（当然，你包裹了取模语句以确保它在相等性测试之前执行）。Lambda 表达式允许将语句包裹如下：

```csharp
// 现在，也包裹表达式。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

既然你已经看到了构建 lambda 表达式的各种方式，那么如何用人类友好的语言来解读这个 lambda 语句呢？抛开原始的数学概念，以下解释恰到好处：

```csharp
// 我的参数列表（本例中是一个名为 i 的整数）
// 将由表达式 (i % 2) == 0 处理。
List<int> evenNumbers = list.FindAll((i) => ((i % 2) == 0));
```

#### 在多条语句中处理参数

第一个 lambda 表达式是一个最终求值为布尔值的单条语句。然而，如你所知，许多委托目标需要执行多条代码语句。因此，C# 允许你使用多语句块构建 lambda 表达式。当你的表达式必须使用多行代码处理参数时，你可以通过使用预期的花括号来为这些语句划定作用域。请考虑对 `LambdaExpressionSyntax()` 方法进行如下更新示例：

```csharp
static void LambdaExpressionSyntax()
{
    // 创建一个整数列表。
    List<int> list = new List<int>();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
    // 现在，在一组代码语句中处理每个参数。
    List<int> evenNumbers = list.FindAll((i) =>
    {
        Console.WriteLine("i 的当前值为：{0}", i);
        bool isEven = ((i % 2) == 0);
        return isEven;
    });
    Console.WriteLine("以下是偶数：");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

在此例中，参数列表（同样是一个名为 `i` 的整数）由一组代码语句处理。除了调用 `Console.WriteLine()` 之外，取模语句被拆分为两条代码语句以提高可读性。假设本节中你看到的每个方法都在 `Main()` 中被调用：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Lambda 的乐趣 *****\n");
    TraditionalDelegateSyntax();
    AnonymousMethodSyntax();
    Console.WriteLine();
    LambdaExpressionSyntax();
    Console.ReadLine();
}
```

你将看到以下输出：

```
***** Lambda 的乐趣 *****
以下是偶数：
20      4       8       44
以下是偶数：
20      4       8       44
i 的当前值为：20
i 的当前值为：1
i 的当前值为：4
i 的当前值为：8
i 的当前值为：9
i 的当前值为：44
以下是偶数：
20      4       8       44
```

源代码

你可以在第 `10` 章的 `SimpleLambdaExpressions` 项目中找到相关代码。

## 具有多个（或零个）参数的 Lambda 表达式

到目前为止，你在本章中看到的 lambda 表达式都只处理单个参数。然而，这并不是必须的，lambda 表达式可以处理多个参数（或零个参数）。为了说明第一种情况，创建一个名为 `LambdaExpressionsMultipleParams` 的控制台应用程序项目。接下来，假设 `SimpleMath` 类型具有以下形式：

```csharp
public class SimpleMath
{
    public delegate void MathMessage(string msg, int result);
    private MathMessage mmDelegate;
    public void SetMathHandler(MathMessage target)
    { mmDelegate = target; }
    public void Add(int x, int y)
    {
        mmDelegate?.Invoke("Adding has completed!", x + y);
    }
}
```

请注意，`MathMessage` 委托类型期望接收两个参数。为了将它们表示为 lambda 表达式，`Main()` 方法可以编写如下：

```csharp
static void Main(string[] args)
{
    // 使用 lambda 表达式注册委托。
    SimpleMath m = new SimpleMath();
    m.SetMathHandler((msg, result) =>
    { Console.WriteLine("Message: {0}, Result: {1}", msg, result); });
    // 这将执行 lambda 表达式。
    m.Add(10, 10);
    Console.ReadLine();
}
```

这里，你利用了类型推断，为了简单起见，这两个参数没有进行强类型定义。但是，你也可以像下面这样调用 `SetMathHandler()`：

```csharp
m.SetMathHandler((string msg, int result) =>
{ Console.WriteLine("Message: {0}, Result: {1}", msg, result); });
```

最后，如果你使用 lambda 表达式与一个不接受任何参数的委托进行交互，你可以通过提供一对空括号作为参数来实现。因此，假设你定义了以下委托类型：

```csharp
public delegate string VerySimpleDelegate();
```

你可以像下面这样处理调用的结果：

```csharp
// 向控制台输出 "Enjoy your string!"。
VerySimpleDelegate d = new VerySimpleDelegate( () => {return "Enjoy your string!";} );
Console.WriteLine(d());
```

**源代码**

你可以在第 `10` 章的 `Chapter` 子目录中找到 `LambdaExpressionsMultipleParams` 项目。

### 使用 Lambda 表达式改造 CarEvents 示例

鉴于 lambda 表达式的全部意义在于提供一种清晰、简洁的方式来定义匿名方法（从而间接地简化与委托的工作方式），让我们改造本章前面创建的 `CarEventArgs` 项目。以下是该项目 `Program` 类的简化版本，它使用 lambda 表达式语法（而不是原始委托）来挂钩从 `Car` 对象发送的每个事件：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** More Fun with Lambdas *****\n");
    // 像往常一样制造一辆汽车。
    Car c1 = new Car("SlugBug", 100, 10);
    // 使用 lambda 表达式挂钩事件！
    c1.AboutToBlow += (sender, e) => { Console.WriteLine(e.msg); };
    c1.Exploded += (sender, e) => { Console.WriteLine(e.msg); };
    // 加速（这将生成事件）。
    Console.WriteLine("\n***** Speeding up *****");
    for (int i = 0; i < 6; i++)
        c1.Accelerate(20);
    Console.ReadLine();
}
```

### Lambda 表达式与表达式体成员（更新）

既然你已经理解了 lambda 表达式及其工作原理，那么表达式体成员在底层是如何工作的就应该更清楚了。如第 4 章所述，从 C# 6 开始，允许使用 `=>` 运算符来简化某些（但不是全部）成员的实现。具体来说，如果你有一个方法或属性（以及自定义运算符或转换例程；参见第 11 章），其实现恰好由一行代码组成，则不需要通过花括号来定义作用域。你可以利用 lambda 运算符编写一个表达式体成员。在 C# 7 中，你还可以对类构造函数、终结器（在第 13 章中介绍）以及属性成员的 `get` 和 `set` 访问器使用此语法。

考虑前面的代码示例，你在其中编写了代码来处理 `AboutToBlow` 和 `Exploded` 事件。请注意你是如何定义一个花括号作用域来包含 `Console.WriteLine()` 方法调用的。如果你愿意，现在可以简单地编写如下代码：

```csharp
c1.AboutToBlow += (sender, e) => Console.WriteLine(e.msg);
c1.Exploded += (sender, e) => Console.WriteLine(e.msg);
```

但是请注意，这种新的简化语法可以在任何地方使用，即使你的代码与委托或事件完全无关。例如，如果你要构建一个简单的类来将两个数相加，你可能会编写如下代码：

```csharp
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

```csharp
class SimpleMath
{
    public int Add(int x, int y) => x + y;
    public void PrintSum(int x, int y) => Console.WriteLine(x + y);
}
```

理想情况下，至此你应该能够看到 lambda 表达式的整体作用，并理解它们如何提供一种“函数式方式”来处理匿名方法和委托类型。虽然 lambda 运算符（`=>`）可能需要一点时间来适应，但请始终记住，lambda 表达式可以分解为以下简单的等式：

```
要处理的参数 => 处理它们的语句
```

或者，如果使用 `=>` 运算符来实现单行类型成员，则如下所示：

```
类型成员 => 单行代码语句
```

值得指出的是，LINQ 编程模型也大量使用 lambda 表达式来帮助简化你的编码工作。你将从第 12 章开始学习 LINQ。

**源代码**

你可以使用第 `10` 章 `Chapter` 子目录中的 `CarEventsWithLambdas` 项目。

### 总结

在本章中，你研究了多个对象可以参与双向对话的多种方式。首先，你了解了 C# 的 `delegate` 关键字，它用于间接构造一个派生自 `System.MulticastDelegate` 的类。正如你所见，委托对象维护一个方法列表，当被告知时调用这些方法。这些调用可以同步进行（使用 `Invoke()` 方法），也可以异步进行（通过 `BeginInvoke()` 和 `EndInvoke()` 方法）。同样，.NET 委托类型的异步特性将在第 19 章中讨论。

然后，你学习了 C# 的 `event` 关键字，当它与委托类型结合使用时，可以简化将事件通知发送给等待的调用者的过程。正如通过生成的 CIL 所示，.NET 事件模型映射到 `System.Delegate`/`System.MulticastDelegate` 类型上的隐藏调用。从这个角度来看，C# 的 `event` 关键字完全是可选的，因为它只是为你节省了一些输入时间。此外，你还看到 C# 6.0 的空条件运算符简化了你如何安全地向任何感兴趣的方触发事件。

本章还探讨了一个称为匿名方法的 C# 语言特性。使用这种语法结构，你可以将一段代码语句直接关联到给定的事件。正如你所见，匿名方法可以自由地忽略事件发送的参数，并且可以访问定义方法的“外部变量”。你还学习了一种使用方法组转换来注册事件的简化方法。

最后，你通过研究 C# 的 lambda 运算符 `=>` 结束了本章。如所示，这种语法是编写匿名方法的一种极好的简写符号，其中可以将一组参数传递给一组语句进行处理。.NET 平台中任何接受委托对象作为参数的方法都可以替换为相关的 lambda 表达式，这通常会大大简化你的代码库。