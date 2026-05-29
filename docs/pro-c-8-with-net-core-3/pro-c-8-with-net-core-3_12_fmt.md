# 7. 理解结构化异常处理

在本章中，你将学习如何通过使用*结构化异常处理*来处理 C# 代码中的运行时异常。你不仅会研究允许你处理此类问题的 C# 关键字（`try`、`catch`、`throw`、`finally`、`when`），还会理解应用程序级异常和系统级异常之间的区别，以及 `System.Exception` 基类的作用。本讨论将引出构建自定义异常的主题，最后，快速了解一下 Visual Studio 中一些以异常为中心的调试工具。

## 致错误、Bug 和异常

尽管我们（有时膨胀的）自我可能会告诉我们，但没有程序员是完美的。编写软件是一项复杂的任务，鉴于这种复杂性，即使是最好的软件也常常会带有各种*问题*。有时问题是由糟糕的代码引起的（例如数组越界）。其他时候，问题是由应用程序代码库中未考虑到的虚假用户输入引起的（例如，电话号码输入字段被赋值为 `Chucky`）。现在，无论问题的原因是什么，最终结果都是应用程序无法按预期工作。为了帮助构建接下来关于结构化异常处理的讨论，请允许我提供三个常用的以异常为中心的术语的定义：

*   *Bug*：简单来说，就是程序员犯的错误。例如，假设你正在使用非托管 C++ 进行编程。如果你未能删除动态分配的内存，导致内存泄漏，那么你就遇到了一个 bug。

*   *用户错误*：另一方面，用户错误通常是由运行你应用程序的个人引起的，而不是由创建它的人引起的。例如，最终用户向文本框中输入了格式错误的字符串，*如果*你未能在代码库中处理此错误输入，则很可能会产生错误。

*   *异常*：异常通常被视为运行时异常，在编写应用程序时很难（甚至不可能）考虑到。可能的异常包括尝试连接到不再存在的数据库、打开损坏的 XML 文件，或尝试联系当前离线的机器。在每种情况下，程序员（或最终用户）对这些“异常”情况几乎无法控制。

鉴于这些定义，应该清楚的是，.NET 结构化*异常*处理是一种处理运行时*异常*的技术。然而，即使对于你未曾发现的 bug 和用户错误，CoreCLR 也常常会生成相应的异常来标识当前的问题。举几个例子，.NET Core 基类库定义了大量的异常，例如 `FormatException`、`IndexOutOfRangeException`、`FileNotFoundException`、`ArgumentOutOfRangeException` 等等。

在 .NET 术语中，*异常*涵盖了 bug、虚假用户输入和运行时错误，尽管程序员可能将每一种都视为不同的问题。但是，在我过于深入之前，让我们先正式确定结构化异常处理的作用，并看看它与传统错误处理技术的不同之处。

> **注意**
> 为了使本书中使用的代码示例尽可能简洁，我不会捕获基类库中给定方法可能抛出的每一个异常。在你的生产级项目中，当然应该大量使用本章介绍的技术。

## .NET 异常处理的作用

在 .NET 出现之前，Windows 操作系统下的错误处理是一套混乱混杂的技术。许多程序员在特定应用程序的上下文中自行编写错误处理逻辑。例如，一个开发团队可以定义一组代表已知错误条件的数值常量，并将它们用作方法返回值。举例来说，请考虑以下部分 C 代码：

```c
/* 一种非常 C 风格的错误捕获机制。 */
#define E_FILENOTFOUND 1000
int UseFileSystem()
{
    // 假设此函数中发生了某些情况，
    // 导致返回以下值。
    return E_FILENOTFOUND;
}
void main()
{
    int retVal = UseFileSystem();
    if(retVal == E_FILENOTFOUND)
        printf("找不到文件...");
}
```

这种方法并不理想，因为常量 `E_FILENOTFOUND` 仅仅是一个数值，远非一个有助于解决问题的有用工具。理想情况下，你希望将错误名称、描述性消息以及关于此错误条件的其他有用信息，封装到一个定义良好的单一包中（这正是结构化异常处理所做的事情）。除了开发人员的临时方案外，Windows API 还通过 `#define`、`HRESULT` 以及简单布尔值（`bool`、`BOOL`、`VARIANT_BOOL` 等）的无数变体定义了数百个错误代码。

这些较旧技术的明显问题是极度缺乏一致性。每种方法或多或少都是针对特定技术、特定语言，甚至可能是特定项目量身定制的。为了终结这种混乱局面，.NET 平台提供了一种发送和捕获运行时错误的标准技术：结构化异常处理。这种方法的美妙之处在于，开发人员现在拥有了一种统一的错误处理方法，该方法对于所有面向 .NET 平台的语言都是通用的。因此，C# 程序员处理错误的方式在语法上与 VB 程序员或使用 C++/CLI 的 C++ 程序员相似。

额外的好处是，用于跨程序集和计算机边界抛出和捕获异常的语法是相同的。例如，如果你使用 C# 构建一个 Windows Communication Foundation (WCF) 服务，你可以使用与在同一应用程序中方法之间抛出异常相同的关键字，向远程调用者抛出一个 SOAP 错误。

.NET 异常的另一个好处是，异常不再是神秘的数值，而是包含人类可读的问题描述以及首次触发异常的调用堆栈的详细快照的对象。此外，你还可以为最终用户提供帮助链接信息，指向一个提供错误详细信息的 URL，以及自定义的程序员定义数据。

### .NET 异常处理的构建块

使用结构化异常处理进行编程涉及四个相互关联的实体：

*   一个表示异常细节的类类型

*   一个在正确情况下向调用者*抛出*异常类实例的成员

*   调用者端调用可能引发异常的成员的一段代码块

*   调用者端处理（或*捕获*）异常（如果发生）的一段代码块

C# 编程语言提供了五个关键字（`try`、`catch`、`throw`、`finally` 和 `when`），允许你抛出和处理异常。表示当前问题的对象是一个扩展了 `System.Exception`（或其派生类）的类。鉴于此，让我们来看看这个以异常为中心的基类的作用。

### System.Exception 基类

所有异常最终都派生自 `System.Exception` 基类，而该类又派生自 `System.Object`。以下是此类的核心内容（请注意，其中一些成员是虚拟的，因此可能被派生类重写）：

```csharp
public class Exception : ISerializable, _Exception
{
    // 公共构造函数
    public Exception(string message, Exception innerException);
    public Exception(string message);
    public Exception();
    ...
    // 方法
    public virtual Exception GetBaseException();
    public virtual void GetObjectData(SerializationInfo info,
        StreamingContext context);
    // 属性
    public virtual IDictionary Data { get; }
    public virtual string HelpLink { get; set; }
    public Exception InnerException { get; }
    public virtual string Message { get; }
    public virtual string Source { get; set; }
    public virtual string StackTrace { get; }
    public MethodBase TargetSite { get; }
    ...
}
```

如你所见，`System.Exception` 定义的许多属性本质上是只读的。这是因为派生类型通常会为每个属性提供默认值。例如，`IndexOutOfRangeException` 类型的默认消息是“索引超出了数组界限”。

> **注意**
> `Exception` 类实现了两个 .NET 接口。虽然你尚未学习接口（请参见第 8 章），但需要理解的是，`_Exception` 接口允许非托管代码库（例如 COM 应用程序）处理 .NET 异常，而 `ISerializable` 接口允许异常对象跨边界（例如计算机边界）持久化。

表 7-1 描述了 `System.Exception` 最重要的成员。

**表 7-1.** `System.Exception` 类型的核心成员

| System.Exception 属性 | 含义 |
| --- | --- |
| `Data` | 此只读属性检索一个键值对集合（由实现 `IDictionary` 的对象表示），该集合提供关于异常的附加的、程序员定义的信息。默认情况下，此集合为空。 |
| `HelpLink` | 此属性获取或设置一个指向帮助文件或网站的 URL，该 URL 详细描述了错误。 |

| `InnerException` | 此只读属性可用于获取有关导致当前异常发生的先前异常的信息。通过将先前异常传递给当前异常的构造函数来记录它们。 |
| --- | --- |
| `Message` | 此只读属性返回给定错误的文本描述。错误消息本身作为构造函数参数设置。 |
| `Source` | 此属性获取或设置引发当前异常的程序集或对象的名称。 |
| `StackTrace` | 此只读属性包含一个字符串，该字符串标识了触发异常的调用序列。正如你所料，此属性在调试期间或当你希望将错误转储到外部错误日志时非常有用。 |
| `TargetSite` | 此只读属性返回一个 `MethodBase` 对象，该对象描述了引发异常的方法的众多细节（调用 `ToString()` 将按名称标识该方法）。 |

## 最简单的示例

为了说明结构化异常处理的实用性，你需要创建一个类，在适当（或者可以说是*异常*）情况下抛出异常。假设你创建了一个新的 C# 控制台应用程序项目（名为 `SimpleException`），其中定义了两个通过“has-a”关系关联的类类型（`Car` 和 `Radio`）。`Radio` 类型定义了一个用于打开或关闭收音机电源的单一方法。

```
class Radio
{
    public void TurnOn(bool on)
    {
        Console.WriteLine(on ? "Jamming..." : "Quiet time...");
    }
}
```

除了通过包含/委托来利用 `Radio` 类之外，`Car` 类（如下所示）的定义方式使得：如果用户将 `Car` 对象加速到超过预定义的最大速度（使用名为 `MaxSpeed` 的常量成员变量指定），其引擎就会爆炸，导致 `Car` 无法使用（由名为 `_carIsDead` 的私有 `bool` 成员变量捕获）。

除此之外，`Car` 类型还有一些属性来表示当前速度和用户提供的“昵称”，以及用于设置新 `Car` 对象状态的各种构造函数。以下是完整定义（包含代码注释）：

```
class Car
{
    // 最大速度常量。
    public const int MaxSpeed = 100;

    // 汽车属性。
    public int CurrentSpeed {get; set;} = 0;
    public string PetName {get; set;} = "";

    // 汽车还能运行吗？
    private bool _carIsDead;

    // 汽车有一个收音机。
    private readonly Radio _theMusicBox = new Radio();

    // 构造函数。
    public Car() {}
    public Car(string name, int speed)
    {
        CurrentSpeed = speed;
        PetName = name;
    }

    public void CrankTunes(bool state)
    {
        // 将请求委托给内部对象。
        _theMusicBox.TurnOn(state);
    }

    // 检查汽车是否过热。
    public void Accelerate(int delta)
    {
        if (_carIsDead)
        {
            Console.WriteLine("{0} is out of order...", PetName);
        }
        else
        {
            CurrentSpeed += delta;
            if (CurrentSpeed > MaxSpeed)
            {
                Console.WriteLine("{0} has overheated!", PetName);
                CurrentSpeed = 0;
                _carIsDead = true;
            }
            else
            {
                Console.WriteLine("=> CurrentSpeed = {0}",
                    CurrentSpeed);
            }
        }
    }
}
```

现在，如果你实现一个 `Main()` 方法，强制 `Car` 对象超过预定义的最大速度（在 `Car` 类中设置为 100），如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine("***** Simple Exception Example *****");
    Console.WriteLine("=> Creating a car and stepping on it!");
    Car myCar = new Car("Zippy", 20);
    myCar.CrankTunes(true);
    for (int i = 0; i < 10; i++)
    {
        myCar.Accelerate(10);
    }
    Console.ReadLine();
}
```

你将看到以下输出：

```
***** Simple Exception Example *****
=> Creating a car and stepping on it!
Jamming...
=> CurrentSpeed = 30
=> CurrentSpeed = 40
=> CurrentSpeed = 50
=> CurrentSpeed = 60
=> CurrentSpeed = 70
=> CurrentSpeed = 80
=> CurrentSpeed = 90
=> CurrentSpeed = 100
Zippy has overheated!
Zippy is out of order...
```

### 抛出一个通用异常

现在你已经有了一个可用的 `Car` 类，我将演示抛出异常的最简单方法。`Accelerate()` 的当前实现仅在调用者试图将 `Car` 加速到超过其上限时显示一条错误消息。

为了改造此方法，使其在用户试图在汽车报废后加速时抛出异常，你需要创建并配置 `System.Exception` 类的一个新实例，通过类构造函数设置只读属性 `Message` 的值。当你想要将异常对象发送回调用者时，请使用 C# 的 `throw` 关键字。以下是 `Accelerate()` 方法的相关代码更新：

```
// 这次，如果用户加速超过 MaxSpeed，则抛出异常。
public void Accelerate(int delta)
{
    if (_carIsDead)
    {
        Console.WriteLine("{0} is out of order...", PetName);
    }
    else
    {
        CurrentSpeed += delta;
        if (CurrentSpeed >= MaxSpeed)
        {
            CurrentSpeed = 0;
            _carIsDead = true;
            // 使用 "throw" 关键字引发异常。
            throw new Exception($"{PetName} has overheated!");
        }
        Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

在检查调用者如何捕获此异常之前，让我们先看几个要点。首先，当你抛出异常时，始终由你决定什么构成所讨论的错误以及何时应该抛出异常。在这里，你假设如果程序试图将 `Car` 对象的速度增加到超过最大值，则应抛出一个 `System.Exception` 对象，以指示 `Accelerate()` 方法无法继续（这可能是也可能不是一个有效的假设；这将是你根据正在创建的应用程序做出的判断）。

或者，你可以实现 `Accelerate()` 以自动恢复，而无需首先抛出异常。总的来说，异常只应在满足更严重条件时抛出（例如，找不到必需的文件、无法连接到数据库等），而不应作为逻辑流机制使用。确切地决定什么构成抛出异常是一个你必须始终面对的设计问题。就当前目的而言，假设要求一辆报废的汽车加速是抛出异常的理由。

其次，请注意方法中最后的 `else` 已被移除。当抛出异常时（无论是框架抛出还是使用 `throw` 语句手动抛出），控制权将返回给调用方法（或返回给 `try`/`catch` 中的 `catch` 块）。这消除了对最后 `else` 的需要。是否为了可读性而保留它取决于你和你的编码标准。

无论如何，如果你此时使用 `Main()` 中的先前逻辑重新运行应用程序，最终将抛出异常。如下面的输出所示，不处理此错误的结果并不理想，因为你会收到一个冗长的错误转储，随后程序终止（包含你的特定文件路径和行号）：

```
***** Simple Exception Example *****
=> Creating a car and stepping on it!
Jamming...
=> CurrentSpeed = 30
=> CurrentSpeed = 40
=> CurrentSpeed = 50
=> CurrentSpeed = 60
=> CurrentSpeed = 70
=> CurrentSpeed = 80
=> CurrentSpeed = 90
=> CurrentSpeed = 100
Unhandled exception. System.Exception: Zippy has overheated!
   at SimpleException.Car.Accelerate(Int32 delta) in [path to file]\Car.cs:line 52
   at SimpleException.Program.Main(String[] args) in [path to file]\Program.cs:line 16
```

### 捕获异常

`注意`

对于从 Java 背景转向 .NET 的开发者，需要理解的是，类型成员不会用它们可能抛出的异常集来定义原型（换句话说，.NET 不支持受检异常）。无论好坏，你都不必处理给定成员抛出的每一个异常。

由于 `Accelerate()` 方法现在会抛出异常，调用方需要准备好处理可能发生的异常。当调用一个可能抛出异常的方法时，你会使用 `try`/`catch` 块。捕获异常对象后，你可以调用异常对象的成员来提取问题的详细信息。

如何处理这些数据很大程度上取决于你。你可能希望将这些信息记录到报告文件中、写入事件日志、发送邮件给系统管理员，或者将问题显示给最终用户。在这里，我们只是简单地将内容输出到控制台窗口：

```
// 处理抛出的异常。
static void Main(string[] args)
{
Console.WriteLine("***** 简单异常示例 *****");
Console.WriteLine("=> 创建一辆车并猛踩油门！");
Car myCar = new Car("Zippy", 20);
myCar.CrankTunes(true);
// 加速超过汽车最大速度以触发异常。
try
{
for(int i = 0; i < 10; i++)
{
myCar. Accelerate(10);
}
}
catch(Exception e)
{
Console.WriteLine("\n*** 错误！ ***");
Console.WriteLine("方法: {0}", e.TargetSite);
Console.WriteLine("消息: {0}", e.Message);
Console.WriteLine("来源: {0}", e.Source);
}
// 错误已处理，程序继续执行下一条语句。
Console.WriteLine("\n***** 异常逻辑之外 *****");
Console.ReadLine();
}
```

本质上，`try` 块是一组在执行过程中可能抛出异常的语句。如果检测到异常，程序执行流程会跳转到相应的 `catch` 块。另一方面，如果 `try` 块中的代码没有触发异常，则 `catch` 块会被完全跳过，一切正常。以下输出展示了该程序的测试运行结果：

```
***** 简单异常示例 *****
=> 创建一辆车并猛踩油门！
播放音乐...
=> CurrentSpeed = 30
=> CurrentSpeed = 40
=> CurrentSpeed = 50
=> CurrentSpeed = 60
=> CurrentSpeed = 70
=> CurrentSpeed = 80
=> CurrentSpeed = 90
=> CurrentSpeed = 100
*** 错误！ ***
方法: Void Accelerate(Int32)
消息: Zippy 过热了！
来源: SimpleException
***** 异常逻辑之外 *****
```

如你所见，异常被处理后，应用程序可以从 `catch` 块之后的点继续执行。在某些情况下，某个异常可能严重到足以终止应用程序。然而，在大多数情况下，异常处理程序中的逻辑会确保应用程序能够继续正常运行（尽管功能可能会略有降低，例如无法连接到远程数据源）。

### 作为表达式的 Throw（C# 7.0 新特性）

在 C# 7 之前，`throw` 是一个语句，这意味着你只能在允许使用语句的地方抛出异常。从 C# 7.0 开始，`throw` 也可以作为表达式使用，并且可以在任何允许使用表达式的地方调用。

## 配置异常的状态

目前，在 `Accelerate()` 方法中配置的 `System.Exception` 对象仅通过构造函数参数设置了 `Message` 属性的值。然而，如前文表 7-1 所示，`Exception` 类还提供了许多其他成员（`TargetSite`、`StackTrace`、`HelpLink` 和 `Data`），这些成员有助于进一步描述问题的性质。为了丰富当前示例，让我们逐一详细探讨这些成员。

### TargetSite 属性

`System.Exception.TargetSite` 属性允许你确定抛出给定异常的方法的各种详细信息。如之前的 `Main()` 方法所示，打印 `TargetSite` 的值会显示抛出异常的方法的返回类型、名称和参数类型。然而，`TargetSite` 返回的不仅仅是一个普通字符串，而是一个强类型的 `System.Reflection.MethodBase` 对象。该类型可用于收集有关引发问题的方法以及定义该方法的类的详细信息。为了说明这一点，假设之前的 `catch` 逻辑已更新如下：

```
static void Main(string[] args)
{
...
// TargetSite 实际上返回一个 MethodBase 对象。
catch(Exception e)
{
Console.WriteLine("\n*** 错误！ ***");
Console.WriteLine("成员名称: {0}", e.TargetSite);
Console.WriteLine("定义成员的类: {0}",
e.TargetSite.DeclaringType);
Console.WriteLine("成员类型: {0}",
e.TargetSite.MemberType);
Console.WriteLine("消息: {0}", e.Message);
Console.WriteLine("来源: {0}", e.Source);
}
Console.WriteLine("\n***** 异常逻辑之外 *****");
Console.ReadLine();
}
```

这次，我们使用 `MethodBase.DeclaringType` 属性来确定抛出错误的类的完全限定名称（本例中为 `SimpleException.Car`），并使用 `MethodBase` 对象的 `MemberType` 属性来识别异常起源的成员类型（例如属性 vs 方法）。在这种情况下，`catch` 逻辑将显示以下内容：

```
*** 错误！ ***
成员名称: Void Accelerate(Int32)
定义成员的类: SimpleException.Car
成员类型: Method
消息: Zippy 过热了！
来源: SimpleException
```

### StackTrace 属性

`System.Exception.StackTrace` 属性允许你识别导致异常的调用序列。请注意，你永远不需要设置 `StackTrace` 的值，因为它会在异常创建时自动建立。为了说明这一点，假设你再次更新了 `catch` 逻辑。

```
catch(Exception e)
{
...
Console.WriteLine("堆栈: {0}", e.StackTrace);
}
```

如果你运行该程序，会发现以下堆栈跟踪信息被打印到控制台（当然，你的行号和文件路径可能不同）：

```
堆栈: 在 SimpleException.Car.Accelerate(Int32 delta)
位置 [文件路径]\car.cs:第 57 行
在 SimpleException.Program.Main()
位置 [文件路径]\Program.cs:第 20 行
```

从 `StackTrace` 返回的 `string` 记录了导致抛出此异常的调用序列。注意，该字符串最底部的行号标识了序列中的第一个调用，而最顶部的行号则标识了引发问题的成员的确切位置。显然，这些信息在调试或记录特定应用程序时非常有用，因为你能够“追踪”错误起源的流程。

### `HelpLink` 属性

虽然 `TargetSite` 和 `StackTrace` 属性能让程序员深入了解某个异常，但这些信息对最终用户来说用处不大。正如你已经看到的，`System.Exception.Message` 属性可用于获取可读性强的信息并展示给当前用户。此外，`HelpLink` 属性可以设置为指向一个包含更详细信息的特定 URL 或标准帮助文件。

默认情况下，`HelpLink` 属性管理的值为空字符串。使用对象初始化器更新异常，以提供一个更有意义的值。以下是对 `Car.Accelerate()` 方法的相关更新：

```csharp
public void Accelerate(int delta)
{
    if (_carIsDead)
    {
        Console.WriteLine("{0} is out of order...", PetName);
    }
    else
    {
        CurrentSpeed += delta;
        if (CurrentSpeed >= MaxSpeed)
        {
            CurrentSpeed = 0;
            _carIsDead = true;
            // 使用 "throw" 关键字引发异常并
            // 返回给调用者。
            throw new Exception($"{PetName} has overheated!")
            {
                HelpLink = "http://www.CarsRUs.com"
            };
        }
        Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

现在可以更新 `catch` 逻辑来打印此帮助链接信息，如下所示：

```csharp
catch(Exception e)
{
    ...
    Console.WriteLine("Help Link: {0}", e.HelpLink);
}
```

### `Data` 属性

`System.Exception` 的 `Data` 属性允许你用相关的辅助信息（例如时间戳）填充异常对象。`Data` 属性返回一个实现了名为 `IDictionary` 接口的对象，该接口定义在 `System.Collections` 命名空间中。第 8 章将探讨基于接口编程的角色，以及 `System.Collections` 命名空间。目前，你只需理解字典集合允许你创建一组可通过特定键检索的值。观察对 `Car.Accelerate()` 方法的下一次更新：

```csharp
public void Accelerate(int delta)
{
    if (_carIsDead)
    {
        Console.WriteLine("{0} is out of order...", PetName);
    }
    else
    {
        CurrentSpeed += delta;
        if (CurrentSpeed >= MaxSpeed)
        {
            Console.WriteLine("{0} has overheated!", PetName);
            CurrentSpeed = 0;
            _carIsDead = true;
            // 使用 "throw" 关键字引发异常
            // 并返回给调用者。
            throw new Exception($"{PetName} has overheated!")
            {
                HelpLink = "http://www.CarsRUs.com",
                Data = {
                    {"TimeStamp",$"The car exploded at {DateTime.Now}"},
                    {"Cause","You have a lead foot."}
                }
            };
        }
        Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

要成功枚举键值对，你必须首先确保为 `System.Collections` 命名空间指定一个 `using` 指令，因为你将在包含实现 `Main()` 方法的类的文件中使用 `DictionaryEntry` 类型。

```csharp
using System.Collections;
```

接下来，你需要更新 `catch` 逻辑，以测试 `Data` 属性返回的值是否为 `null`（默认值）。之后，使用 `DictionaryEntry` 类型的 `Key` 和 `Value` 属性将自定义数据打印到控制台。

```csharp
catch (Exception e)
{
    ...
    Console.WriteLine("\n-> Custom Data:");
    foreach (DictionaryEntry de in e.Data)
    {
        Console.WriteLine("-> {0}: {1}", de.Key, de.Value);
    }
}
```

至此，你将看到如下最终输出：

```
***** Simple Exception Example *****
=> Creating a car and stepping on it!
Jamming...
=> CurrentSpeed = 30
=> CurrentSpeed = 40
=> CurrentSpeed = 50
=> CurrentSpeed = 60
=> CurrentSpeed = 70
=> CurrentSpeed = 80
=> CurrentSpeed = 90
*** Error! ***
Member name: Void Accelerate(Int32)
Class defining member: SimpleException.Car
Member type: Method
Message: Zippy has overheated!
Source: SimpleException
Stack: at SimpleException.Car.Accelerate(Int32 delta) ...
      at SimpleException.Program.Main(String[] args) ...
Help Link: http://www.CarsRUs.com
-> Custom Data:
-> TimeStamp: The car exploded at 3/15/2020 16:22:59
-> Cause: You have a lead foot.
***** Out of exception logic *****
```

`Data` 属性非常有用，因为它允许你打包关于当前错误的自定义信息，而无需构建新的类类型来扩展 `Exception` 基类。然而，尽管 `Data` 属性很有帮助，但开发者仍然普遍会构建强类型异常类，这些类使用强类型属性来处理自定义数据。

这种方法允许调用者捕获特定的 `exception` 派生类型，而不必深入数据集合来获取额外细节。要理解如何做到这一点，你需要研究系统级异常和应用程序级异常之间的区别。

## 系统级异常 (`System.SystemException`)

.NET Core 基类库定义了许多最终派生自 `System.Exception` 的类。例如，`System` 命名空间定义了核心异常对象，如 `ArgumentOutOfRangeException`、`IndexOutOfRangeException`、`StackOverflowException` 等。其他命名空间定义了反映该命名空间行为的异常。例如，`System.Drawing.Printing` 定义了打印异常，`System.IO` 定义了基于输入/输出的异常，`System.Data` 定义了以数据库为中心的异常，等等。

由 .NET Core 平台抛出的异常（恰当地）被称为*系统异常*。这些异常通常被视为不可恢复的致命错误。系统异常直接派生自名为 `System.SystemException` 的基类，而 `System.SystemException` 又派生自 `System.Exception`（后者派生自 `System.Object`）。

```csharp
public class SystemException : Exception
{
    // 各种构造函数。
}
```

鉴于 `System.SystemException` 类型除了提供一组自定义构造函数外，并未添加任何额外功能，你可能会疑惑为什么 `SystemException` 会存在。简而言之，当一个异常类型派生自 `System.SystemException` 时，你就能确定抛出该异常的实体是 .NET Core 运行时，而不是正在执行的应用程序的代码库。你可以使用 `is` 关键字非常简单地验证这一点。

```
// 正确！NullReferenceException 是 SystemException 的一种。
NullReferenceException nullRefEx = new NullReferenceException();
Console.WriteLine(
"NullReferenceException is-a SystemException? : {0}",
nullRefEx is SystemException);
```

## 应用程序级异常 (`System.ApplicationException`)

鉴于所有 .NET Core 异常都是类类型，你可以自由创建自己的应用程序特定异常。然而，由于 `System.SystemException` 基类代表从 CoreCLR 抛出的异常，你自然会认为应该从 `System.Exception` 类型派生自定义异常。你可以这样做，但也可以选择从 `System.ApplicationException` 类派生。

```
public class ApplicationException : Exception
{
// 各种构造函数。
}
```

与 `SystemException` 类似，`ApplicationException` 除了定义一组构造函数外，没有定义任何其他成员。从功能上讲，`System.ApplicationException` 的唯一目的是标识错误的来源。当你处理派生自 `System.ApplicationException` 的异常时，可以假设该异常是由正在执行的应用程序的代码库引发的，而不是由 .NET Core 基类库或 .NET Core 运行时引擎引发的。

### 构建自定义异常，第一步

虽然你总是可以抛出 `System.Exception` 的实例来指示运行时错误（如第一个示例所示），但有时构建一个*强类型异常*来表示当前问题的独特细节会更有优势。例如，假设你想构建一个自定义异常（命名为 `CarIsDeadException`）来表示加速一辆注定报废的汽车时发生的错误。第一步是从 `System.Exception`/`System.ApplicationException` 派生一个新类（按照惯例，所有异常类都以 `Exception` 后缀结尾；事实上，这是 .NET Core 的最佳实践）。

**注意：** 作为规则，所有自定义异常类都应定义为公共类（回想一下，非嵌套类型的默认访问修饰符是 internal）。原因是异常通常会在程序集边界之外传递，因此应可供调用代码库访问。

创建一个名为 `CustomException` 的新控制台应用程序项目，并使用 **项目添加现有项** 菜单选项将之前的 `Car.cs` 和 `Radio.cs` 文件复制到你的新项目中（为清晰起见，请确保将定义 `Car` 和 `Radio` 类型的命名空间从 `SimpleException` 更改为 `CustomException`）。接下来，添加以下类定义：

```
// 此自定义异常描述了汽车报废情况的详细信息。
// （记住，你也可以直接扩展 Exception。）
public class CarIsDeadException : ApplicationException
{}
```

与任何类一样，你可以自由包含任意数量的自定义成员，这些成员可以在调用逻辑的 `catch` 块中被调用。你也可以自由重写父类定义的任何虚成员。例如，你可以通过重写虚属性 `Message` 来实现 `CarIsDeadException`。

此外，与其在抛出异常时填充数据字典（通过 `Data` 属性），构造函数允许发送者传入时间戳和错误原因。最后，可以使用强类型属性获取时间戳数据和错误原因。

```
public class CarIsDeadException : ApplicationException
{
    private string _messageDetails = String.Empty;
    public DateTime ErrorTimeStamp { get; set; }
    public string CauseOfError { get; set; }
    public CarIsDeadException() { }
    public CarIsDeadException(string message, string cause, DateTime time)
    {
        _messageDetails = message;
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
    // 重写 Exception.Message 属性。
    public override string Message
        => $"汽车错误消息：{_messageDetails}";
}
```

这里，`CarIsDeadException` 类维护了一个私有字段（`_messageDetails`），表示当前异常的数据，可以通过自定义构造函数设置。从 `Accelerate()` 方法中抛出此异常很简单。只需分配、配置并抛出一个 `CarIsDeadException` 类型，而不是 `System.Exception`。

```
// 抛出自定义的 CarIsDeadException。
public void Accelerate(int delta)
{
    ...
    throw new CarIsDeadException(
        $"{PetName} 已过热！",
        "你的脚太重了", DateTime.Now)
    {
        HelpLink = "http://www.CarsRUs.com",
    };
    ...
}
```

为了捕获这个传入的异常，你的 `catch` 作用域现在可以更新为捕获特定的 `CarIsDeadException` 类型（然而，鉴于 `CarIsDeadException` “是一个” `System.Exception`，仍然允许捕获 `System.Exception`）。

```
static void Main(string[] args)
{
    Console.WriteLine("***** 自定义异常乐趣无穷 *****\n");
    Car myCar = new Car("Rusty", 90);
    try
    {
        // 触发异常。
        myCar.Accelerate(50);
    }
    catch (CarIsDeadException e)
    {
        Console.WriteLine(e.Message);
        Console.WriteLine(e.ErrorTimeStamp);
        Console.WriteLine(e.CauseOfError);
    }
    Console.ReadLine();
}
```

现在你已经了解了构建自定义异常的基本过程，是时候在此基础上进一步学习了。

### 构建自定义异常，第二步

当前的 `CarIsDeadException` 类型重写了虚属性 `System.Exception.Message` 以配置自定义错误消息，并提供了两个自定义属性来容纳额外的数据位。然而，实际上你并不需要重写虚属性 `Message`，因为你可以简单地将传入的消息传递给父类的构造函数，如下所示：

```
public class CarIsDeadException : ApplicationException
{
    public DateTime ErrorTimeStamp { get; set; }
    public string CauseOfError { get; set; }
    public CarIsDeadException() { }
    // 将消息传递给父类构造函数。
    public CarIsDeadException(string message, string cause, DateTime time)
        : base(message)
    {
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
}
```

请注意，这次你*没有*定义字符串变量来表示消息，也*没有*重写 `Message` 属性。相反，你只是将参数传递给了基类构造函数。通过这种设计，自定义异常类只不过是一个从 `System.ApplicationException` 派生的、名称独特的类（如果合适的话，可以添加额外的属性），没有任何基类重写。
```

如果你的大多数（如果不是全部）自定义异常类都遵循这种简单模式，请不要感到惊讶。很多时候，自定义异常的作用不一定是在基类继承的功能之外提供额外的功能，而是提供一个`强命名类型`，清晰地标识错误的性质，以便客户端可以为不同类型的异常提供不同的处理逻辑。

### 构建自定义异常，第三版

如果你想构建一个真正严谨规范的自定义异常类，你需要确保你的类型遵循 .NET 最佳实践。具体来说，这要求你的自定义异常满足以下条件：

-   派生自 `Exception`/`ApplicationException`
-   使用 `[System.Serializable]` 特性进行标记
-   定义一个默认构造函数
-   定义一个设置继承的 `Message` 属性的构造函数
-   定义一个用于处理“内部异常”的构造函数
-   定义一个用于处理类型序列化的构造函数

现在，基于你目前的 .NET 背景，你可能对特性或对象序列化的作用毫无经验，这完全没问题。我将在后面讨论这些主题（关于特性的信息请参见第 17 章，关于序列化服务的详细信息请参见第 20 章）。然而，为了完成你对构建自定义异常的研究，这里是 `CarIsDeadException` 的最终版本，它包含了所有这些特殊构造函数（属性与之前的示例相同）：

```csharp
using System.Runtime.Serialization;
[Serializable]
public class CarIsDeadException : ApplicationException
{
    public CarIsDeadException(string cause, DateTime time)
        : this(cause,time,string.Empty) { }
    public CarIsDeadException(
        string cause, DateTime time, string message)
        : this(cause,time,string.Empty, null) { }
    public CarIsDeadException(string cause, DateTime time,
        string message, System.Exception inner)
        : base(message, inner)
    {
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
    protected CarIsDeadException(string cause, DateTime time,
        SerializationInfo info, StreamingContext context)
        : base(info, context)
    {
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
    // 任何其他自定义属性和数据成员...
}
```

通过这次对自定义异常的更新，将 `Accelerate` 方法更新如下：

```csharp
throw new CarIsDeadException("You have a lead foot",
    DateTime.Now,$"{PetName} has overheated!")
{
    HelpLink = "http://www.CarsRUs.com",
};
```

鉴于构建遵循 .NET Core 最佳实践的自定义异常实际上仅名称不同，你会很高兴地知道 Visual Studio 提供了一个名为 `Exception` 的代码片段模板，它可以自动生成一个遵循 .NET 最佳实践的新异常类。要激活它，请在编辑器中键入 `exc` 并按 Tab 键。

## 处理多个异常

在最简单的形式中，一个 `try` 块只有一个 `catch` 块。但实际上，你经常会遇到 `try` 块中的语句可能触发`多种`异常的情况。创建一个名为 `ProcessMultipleExceptions` 的新 C# 控制台应用程序项目；将之前 `CustomException` 示例中的 `Car.cs`、`Radio.cs` 和 `CarIsDeadException.cs` 文件添加到新项目中（通过 项目 ➤ 添加现有项）；并相应地更新你的命名空间名称。

现在，更新 `Car` 的 `Accelerate()` 方法，使其在传入无效参数（你可以假定任何小于零的值都是无效的）时，也抛出一个预定义的基类库 `ArgumentOutOfRangeException`。请注意，此异常类的构造函数将违规参数的名称作为第一个 `string` 参数，后跟一条描述错误的消息。

```csharp
// 在继续之前测试无效参数。
public void Accelerate(int delta)
{
    if (delta < 0)
    {
        throw new ArgumentOutOfRangeException(nameof(delta),
            "Speed must be greater than zero");
    }
    ...
}
```

**注意**

`nameof` 运算符返回一个表示对象名称的字符串，在此示例中为变量 `delta`。当需要字符串版本时，这是一种引用 C# 对象、方法和变量的更安全方式。

`catch` 逻辑现在可以专门响应每种类型的异常。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Handling Multiple Exceptions *****\n");
    Car myCar = new Car("Rusty", 90);
    try
    {
        // 触发参数超出范围异常。
        myCar.Accelerate(-10);
    }
    catch (CarIsDeadException e)
    {
        Console.WriteLine(e.Message);
    }
    catch (ArgumentOutOfRangeException e)
    {
        Console.WriteLine(e.Message);
    }
    Console.ReadLine();
}
```

当你编写多个 `catch` 块时，必须注意，当抛出异常时，它将由第一个合适的 catch 处理。为了说明“第一个合适的”catch 具体含义，假设你通过捕获一个通用的 `System.Exception`，为之前的逻辑增加了一个额外的 `catch` 作用域，试图处理除 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 之外的所有异常，如下所示：

```csharp
// 此代码将无法编译！
static void Main(string[] args)
{
    Console.WriteLine("***** Handling Multiple Exceptions *****\n");
    Car myCar = new Car("Rusty", 90);
    try
    {
        // 触发一个参数超出范围异常。
        myCar.Accelerate(-10);
    }
    catch(Exception e)
    {
        // 处理所有其他异常？
        Console.WriteLine(e.Message);
    }
    catch (CarIsDeadException e)
    {
        Console.WriteLine(e.Message);
    }
    catch (ArgumentOutOfRangeException e)
    {
        Console.WriteLine(e.Message);
    }
    Console.ReadLine();
}
```

这种异常处理逻辑会产生编译时错误。问题在于第一个 `catch` 块可以处理*任何*派生自 `System.Exception` 的内容（鉴于“is-a”关系），包括 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 类型。因此，最后两个 `catch` 块是不可达的！

要记住的经验法则是确保你的 `catch` 块结构合理，使得第一个 catch 是最具体的异常（即异常类型继承链中最派生的类型），而最后一个 `catch` 留给最通用的异常（即给定异常继承链的基类，在此例中为 `System.Exception`）。

因此，如果你想定义一个 `catch` 块来处理除 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 之外的任何错误，你可以编写如下代码：

## 注意

在任何可能的情况下，始终优先捕获特定的异常类，而不是通用的 `System.Exception`。虽然短期内它可能让事情变得简单（你可能会想：“啊！这捕获了所有我不关心的其他东西。”），但从长远来看，你可能会遇到奇怪的运行时崩溃，因为代码中没有直接处理更严重的错误。请记住，处理 `System.Exception` 的最终 `catch` 块确实往往非常通用。

## 通用 catch 语句

C# 还支持一种“通用”的 `catch` 作用域，它不显式接收给定成员抛出的异常对象。

```csharp
// 一个通用的 catch。
static void Main(string[] args)
{
    Console.WriteLine("***** Handling Multiple Exceptions *****\n");
    Car myCar = new Car("Rusty", 90);
    try
    {
        myCar.Accelerate(90);
    }
    catch
    {
        Console.WriteLine("Something bad happened...");
    }
    Console.ReadLine();
}
```

显然，这不是处理异常最有效的方式，因为你无法获取有关所发生错误的有意义数据（例如方法名称、调用堆栈或自定义消息）。尽管如此，C# 确实允许这种构造，当你希望以通用方式处理所有错误时，这会很有帮助。

## 重新抛出异常

当你捕获一个异常时，`try` 块中的逻辑可以`重新抛出`该异常，使其沿调用堆栈向上传递至上一级调用方。为此，只需在 `catch` 块中使用 `throw` 关键字即可。这会将异常沿调用逻辑链向上传递，如果你的 `catch` 块只能部分处理当前错误，这一做法会很有帮助。

```csharp
// 甩锅。
static void Main(string[] args)
{
    ...
    try
    {
        // 加速汽车逻辑...
    }
    catch(CarIsDeadException e)
    {
        // 对此错误进行部分处理，然后甩锅。
        throw;
    }
    ...
}
```

请注意，在此示例代码中，`CarIsDeadException` 的最终接收者是 CoreCLR，因为重新抛出异常的是 `Main()` 方法。因此，最终用户会看到一个系统提供的错误对话框。通常，你只应将部分处理的异常重新抛给有能力更优雅地处理传入异常的调用方。

另请注意，你并未显式重新抛出 `CarIsDeadException` 对象，而是使用了不带参数的 `throw` 关键字。你并没有创建新的异常对象，只是重新抛出了原始异常对象（及其所有原始信息）。这样做可以保留原始目标的上下文。

## 内部异常

你可能已经猜到，在处理一个异常的同时，完全有可能触发另一个异常。例如，假设你在某个特定的 `catch` 作用域内处理 `CarIsDeadException`，在此过程中，你尝试将堆栈跟踪记录到 `C:` 驱动器上一个名为 `carErrors.txt` 的文件中（你必须指定使用 `System.IO` 命名空间才能访问这些面向 I/O 的类型）。

```csharp
catch(CarIsDeadException e)
{
    // 尝试在 C 盘打开一个名为 carErrors.txt 的文件。
    FileStream fs = File.Open(@"C:\carErrors.txt", FileMode.Open);
    ...
}
```

现在，如果指定的文件不在你的 `C:` 驱动器上，对 `File.Open()` 的调用将导致 `FileNotFoundException`！在本书后面，你将全面了解 `System.IO` 命名空间，届时你将学会如何在尝试打开文件之前，以编程方式判断硬盘上是否存在该文件（从而完全避免此异常）。不过，为了专注于异常这一主题，我们假设该异常已经发生。

当你在处理一个异常时遇到另一个异常，最佳实践建议是将新的异常对象记录为初始异常类型的新对象中的“内部异常”。（这说起来有点拗口！）你需要分配一个正在处理的异常的新对象，原因是记录内部异常的唯一途径是通过构造函数参数。请参考以下代码：

```csharp
// 将此代码放在 program.cs 文件顶部
@using using System.IO;
// 更新异常处理程序
catch (CarIsDeadException e)
{
    try
    {
        FileStream fs =
            File.Open(@"C:\carErrors.txt", FileMode.Open);
        ...
    }
    catch (Exception e2)
    {
        // 这会导致编译错误 - InnerException 是只读的
        //e.InnerException = e2;
        // 抛出一个记录新异常以及第一个异常消息的异常。
        throw new CarIsDeadException(
            e.CauseOfError, e.ErrorTimeStamp, e.Message, e2);
    }
}
```

请注意，在此例中，我将 `FileNotFoundException` 对象作为第二个参数传递给了 `CarIsDeadException` 构造函数。配置好这个新对象后，你将其沿调用堆栈向上抛出给下一个调用方，在此例中即 `Main()` 方法。

由于 `Main()` 之后没有“下一个调用方”来捕获该异常，你将再次看到一个错误对话框。与重新抛出异常的行为类似，记录内部异常通常仅在调用方首先有能力优雅地捕获异常时才有用。如果是这种情况，调用方的 `catch` 逻辑可以使用 `InnerException` 属性来提取内部异常对象的详细信息。

## finally 块

`try`/`catch` 作用域还可以定义一个可选的 `finally` 块。`finally` 块的目的是确保一组代码语句*始终*执行，无论是否发生异常（任何类型）。为了说明这一点，假设你希望在退出 `Main()` 之前始终关闭汽车的收音机，无论是否处理了任何异常。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 处理多个异常 *****\n");
    Car myCar = new Car("Rusty", 90);
    myCar.CrankTunes(true);
    try
    {
        // 加速汽车逻辑。
    }
    catch(CarIsDeadException e)
    {
        // 处理 CarIsDeadException。
    }
    catch(ArgumentOutOfRangeException e)
    {
        // 处理 ArgumentOutOfRangeException。
    }
    catch(Exception e)
    {
        // 处理任何其他异常。
    }
    finally
    {
        // 无论是否发生异常，这始终会执行。
        myCar.CrankTunes(false);
    }
    Console.ReadLine();
}
```

如果你没有包含 `finally` 块，那么在遇到异常时收音机将不会关闭（这可能会或可能不会造成问题）。在更实际的场景中，当你需要释放对象、关闭文件或断开与数据库的连接（或其他操作）时，`finally` 块确保了进行适当清理的位置。

## 异常筛选器

C# 6 引入了一个新的子句，可以通过 `when` 关键字将其放置在 `catch` 作用域上。添加此子句后，你能够确保仅当代码中的某个条件成立时，才执行 `catch` 块内的语句。此表达式必须求值为布尔值（true 或 false），并且可以通过在 `when` 定义本身中使用简单的代码语句，或通过调用代码中的其他方法来获得。简而言之，这种方法允许你向异常逻辑添加“筛选器”。

请考虑以下修改后的异常逻辑。我为 `CarIsDeadException` 处理程序添加了一个 `when` 子句，以确保 `catch` 块永远不会在星期五执行（这是一个虚构的例子，但谁想让自己的车在周末前抛锚呢？）。请注意，`when` 子句中的单个布尔语句必须用括号括起来。

```
catch (CarIsDeadException e) when (e.ErrorTimeStamp.DayOfWeek != DayOfWeek.Friday)
{
// 仅当 when 子句求值为 true 时，才会打印这一新行。
Console.WriteLine("捕获到汽车熄火！");
Console.WriteLine(e.Message);
}
```

虽然这个例子非常牵强，但异常筛选器更常见的用途是捕获 `SystemException` 以处理特定情况。例如，假设你的代码正在将数据保存到数据库，抛出了一个常规异常。通过检查消息和异常数据，你可以根据导致异常的原因创建特定的处理程序。

## 使用 Visual Studio 调试未处理的异常

Visual Studio 提供了多种工具来帮助你调试未处理的异常。假设你将 `Car` 对象的速度提升到了最大值以上，但这次没有费心将调用包装在 `try` 块中。

```
Car myCar = new Car("Rusty", 90);
myCar.Accelerate(100);
```

如果你在 Visual Studio 中启动调试会话（使用“调试”➤“开始调试”菜单选项），Visual Studio 会在抛出未捕获的异常时自动中断。更棒的是，你会看到一个窗口（见图 7-1），其中显示了 `Message` 属性的值。

![`../images/340876_9_En_7_Chapter/340876_9_En_7_Fig1_HTML.jpg`](img/340876_9_En_7_Fig1_HTML.jpg)

图 7-1. 使用 Visual Studio 调试未处理的自定义异常

> **注意**
> 如果你未能处理 .NET 基类库中方法抛出的异常，Visual Studio 调试器会在调用该问题方法的语句处中断。

如果单击“查看详细信息”链接，你将找到有关对象状态的详细信息（见图 7-2）。

![`../images/340876_9_En_7_Chapter/340876_9_En_7_Fig2_HTML.jpg`](img/340876_9_En_7_Fig2_HTML.jpg)

图 7-2. 查看异常详细信息

## 本章小结

在本章中，你学习了结构化异常处理的作用。当一个方法需要向调用者发送错误对象时，它会通过 C# 的 `throw` 关键字分配、配置并抛出一个特定的 `System.Exception` 派生类型。调用者可以使用 C# 的 `catch` 关键字和可选的 `finally` 作用域来处理任何可能的传入异常。自 C# 6.0 起，增加了使用可选 `when` 关键字创建异常筛选器的功能，而 C# 7 则扩展了可以抛出异常的位置。

当你创建自己的自定义异常时，你最终会创建一个派生自 `System.ApplicationException` 的类类型，它表示从当前正在执行的应用程序抛出的异常。相比之下，派生自 `System.SystemException` 的错误对象表示由 CoreCLR 抛出的严重（且致命）错误。最后但同样重要的是，本章展示了 Visual Studio 中可用于创建自定义异常（遵循 .NET 最佳实践）以及调试异常的各种工具。