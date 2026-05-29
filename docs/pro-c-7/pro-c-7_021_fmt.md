# 7. 理解结构化异常处理

在本章中，你将学习如何通过使用结构化异常处理来处理 C# 代码中的运行时异常。你不仅将研究允许你处理此类问题的 C# 关键字（`try`、`catch`、`throw`、`finally`、`when`），还将理解应用程序级异常与系统级异常之间的区别，以及 `System.Exception` 基类的作用。这一讨论将引出构建自定义异常的主题，最后，快速了解 Visual Studio 中一些以异常为中心的调试工具。

## 致错误、缺陷和异常

尽管我们（有时膨胀的）自我可能会告诉我们，但没有程序员是完美的。编写软件是一项复杂的任务，鉴于这种复杂性，即使是最好的软件也常常会带着各种问题发布。有时问题是由糟糕的代码引起的（例如，数组越界）。其他时候，问题是由应用程序代码库中未考虑到的虚假用户输入引起的（例如，电话号码输入字段被赋值为 `Chucky`）。现在，无论问题的原因是什么，最终结果都是应用程序无法按预期工作。为了帮助构建接下来关于结构化异常处理的讨论，请允许我提供三个常用的以异常为中心的术语的定义。

*   **缺陷**：简而言之，这些是程序员犯的错误。例如，假设你正在使用非托管 C++ 进行编程。如果你未能删除动态分配的内存，导致内存泄漏，那么你就遇到了一个缺陷。
*   **用户错误**：另一方面，用户错误通常是由运行你应用程序的个人引起的，而不是由创建它的人引起的。例如，如果最终用户向文本框输入了格式错误的字符串，而你在代码库中未能处理此错误输入，则很可能会产生错误。
*   **异常**：异常通常被视为运行时异常，在编写应用程序时很难（甚至不可能）考虑到。可能的异常包括尝试连接一个不再存在的数据库、打开一个损坏的 XML 文件，或尝试联系一台当前离线的机器。在这些情况下，程序员（或最终用户）对这些“异常”情况几乎无法控制。

根据这些定义，应该清楚 .NET 结构化异常处理是一种处理运行时异常的技术。然而，即使对于逃过你视线的缺陷和用户错误，CLR 也常常会生成一个相应的异常来标识当前的问题。举几个例子，.NET 基类库定义了众多异常，例如 `FormatException`、`IndexOutOfRangeException`、`FileNotFoundException`、`ArgumentOutOfRangeException` 等等。

在 .NET 术语中，异常涵盖了缺陷、虚假用户输入和运行时错误，尽管程序员可能将每一种都视为不同的问题。但是，在我过于超前之前，让我们先正式确定结构化异常处理的作用，并了解它与传统错误处理技术的不同之处。

> **注意**
> 为了使本书中使用的代码示例尽可能简洁，我不会捕获基类库中给定方法可能抛出的每一个异常。在你的生产级项目中，当然应该大量使用本章介绍的技术。

## .NET 异常处理的作用

在 .NET 之前，Windows 操作系统下的错误处理是一套混乱混杂的技术。许多程序员在特定应用程序的上下文中自行编写错误处理逻辑。例如，一个开发团队可以定义一组代表已知错误条件的数值常量，并将它们用作方法返回值。举例来说，请考虑以下部分 C 代码：

```c
/* 一种非常 C 风格的错误捕获机制。 */
#define E_FILENOTFOUND 1000
int UseFileSystem()
{
    // 假设此函数中发生了某些事情，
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

这种方法并不理想，因为常量 `E_FILENOTFOUND` 仅仅是一个数值，远非一个有助于处理问题的有用工具。理想情况下，你希望将错误名称、描述性消息以及关于此错误条件的其他有用信息，封装到一个定义良好的单一包中（这正是结构化异常处理所做的事情）。除了开发人员的临时技术外，Windows API 还通过 `#defines`、`HRESULT` 以及简单布尔值（`bool`、`BOOL`、`VARIANT_BOOL` 等）的无数变体定义了数百个错误代码。

这些较旧技术的明显问题是极度缺乏对称性。每种方法或多或少都是针对特定技术、特定语言，甚至可能是特定项目量身定制的。为了终结这种混乱，.NET 平台提供了一种发送和捕获运行时错误的标准技术：结构化异常处理。这种方法的美妙之处在于，开发人员现在拥有了一种统一的错误处理方法，该方法对所有面向 .NET 平台的语言都是通用的。因此，C# 程序员处理错误的方式在语法上与 VB 程序员或使用 C++/CLI 的 C++ 程序员相似。

额外的好处是，用于跨程序集和计算机边界抛出和捕获异常的语法是相同的。例如，如果你使用 C# 构建 Windows Communication Foundation (WCF) 服务，你可以使用与在同一应用程序的方法之间抛出异常相同的关键字，向远程调用者抛出 SOAP 错误。

.NET 异常的另一个好处是，异常不再是晦涩难懂的数值，而是包含人类可读的问题描述以及首次触发异常的调用堆栈详细快照的对象。此外，你还可以向最终用户提供帮助链接信息，该信息指向一个提供错误详细信息的 URL，以及自定义的程序员定义数据。

### .NET 异常处理的构建块

使用结构化异常处理进行编程涉及四个相互关联的实体。

*   一个表示异常详细信息的类类型
*   一个在正确条件下向调用者抛出异常类实例的成员
*   调用者端调用可能引发异常的成员的一段代码块
*   调用者端处理（或捕获）异常（如果发生）的一段代码块

C# 编程语言提供了五个关键字（`try`、`catch`、`throw`、`finally` 和 `when`），允许你抛出和处理异常。表示当前问题的对象是一个继承自 `System.Exception`（或其派生类）的类。鉴于此，让我们来看看这个以异常为中心的基类的作用。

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
> `Exception` 类实现了两个 .NET 接口。虽然你尚未学习接口（请参阅第 8 章），但需要理解的是，`_Exception` 接口允许非托管代码库（例如 COM 应用程序）处理 .NET 异常，而 `ISerializable` 接口允许异常对象跨边界（例如计算机边界）持久化。

表 7-1 描述了 `System.Exception` 最重要的成员。

**表 7-1.** `System.Exception` 类型的核心成员

| System.Exception 属性 | 含义 |
| --- | --- |
| `Data` | 此只读属性检索一个键值对集合（由实现 `IDictionary` 的对象表示），该集合提供关于异常的附加的、程序员定义的信息。默认情况下，此集合为空。 |
| `HelpLink` | 此属性获取或设置一个指向帮助文件或网站的 URL，该 URL 详细描述了错误。 |
| `InnerException` | 此只读属性可用于获取有关导致当前异常发生的先前异常的信息。通过将先前异常传递给当前异常的构造函数来记录它们。 |
| `Message` | 此只读属性返回给定错误的文本描述。错误消息本身作为构造函数参数设置。 |

| `Source` | 此属性获取或设置引发当前异常的程序集或对象的名称。 |
| `StackTrace` | 此只读属性包含一个字符串，该字符串标识触发异常的调用序列。正如你所料，此属性在调试期间或当你希望将错误转储到外部错误日志时非常有用。 |
| `TargetSite` | 此只读属性返回一个 `MethodBase` 对象，该对象描述了抛出异常的方法的许多详细信息（调用 `ToString()` 将按名称标识该方法）。 |

### 最简单的示例

为了说明结构化异常处理的实用性，你需要创建一个类，使其在正确（或者说异常）的情况下抛出异常。假设你创建了一个新的 C# 控制台应用程序项目（命名为 `SimpleException`），其中定义了两个通过“包含”关系关联的类类型（`Car` 和 `Radio`）。`Radio` 类型定义了一个用于打开或关闭收音机电源的单一方法。

```csharp
class Radio
{
    public void TurnOn(bool on)
    {
        Console.WriteLine(on ? "Jamming..." : "Quiet time...");
    }
}
```

除了通过包含/委托机制使用 `Radio` 类之外，`Car` 类（如下所示）的定义方式使得：如果用户将 `Car` 对象加速到超过预定义的最大速度（通过名为 `MaxSpeed` 的常量成员变量指定），其引擎就会爆炸，导致 `Car` 无法使用（通过名为 `carIsDead` 的私有 `bool` 成员变量捕获）。

除此之外，`Car` 类型还拥有一些属性来表示当前速度以及用户提供的“昵称”，以及用于设置新 `Car` 对象状态的多个构造函数。以下是完整的定义（包含代码注释）：

```csharp
class Car
{
    // 最大速度常量。
    public const int MaxSpeed = 100;
    // 汽车属性。
    public int CurrentSpeed {get; set;} = 0;
    public string PetName {get; set;} = "";
    // 汽车是否还能运行？
    private bool carIsDead;
    // 汽车包含一个收音机。
    private Radio theMusicBox = new Radio();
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
        theMusicBox.TurnOn(state);
    }
    // 检查汽车是否过热。
    public void Accelerate(int delta)
    {
        if (carIsDead)
            Console.WriteLine("{0} is out of order...", PetName);
        else
        {
            CurrentSpeed += delta;
            if (CurrentSpeed > MaxSpeed)
            {
                Console.WriteLine("{0} has overheated!", PetName);
                CurrentSpeed = 0;
                carIsDead = true;
            }
            else
                Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
        }
    }
}
```

现在，如果你实现一个 `Main()` 方法，强制 `Car` 对象超过预定义的最大速度（在 `Car` 类中设置为 100），如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Simple Exception Example *****");
    Console.WriteLine("=> Creating a car and stepping on it!");
    Car myCar = new Car("Zippy", 20);
    myCar.CrankTunes(true);
    for (int i = 0; i < 10; i++)
        myCar.Accelerate(10);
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

#### 抛出一个通用异常（更新版）

现在你已经有了一个功能完整的 `Car` 类，我将演示抛出异常的最简单方法。`Accelerate()` 的当前实现仅在调用者试图将 `Car` 加速到超过其上限时显示一条错误消息。

为了改造此方法，使其在用户试图加速一辆已经报废的汽车时抛出异常，你需要创建并配置 `System.Exception` 类的一个新实例，并通过类构造函数设置只读属性 `Message` 的值。当你想要将异常对象发送回调用者时，请使用 C# 的 `throw` 关键字。以下是 `Accelerate()` 方法的相关代码更新：

```csharp
// 这次，如果用户加速超过 MaxSpeed，则抛出异常。
public void Accelerate(int delta)
{
    if (carIsDead)
        Console.WriteLine("{0} is out of order...", PetName);
    else
    {
        CurrentSpeed += delta;
        if (CurrentSpeed >= MaxSpeed)
        {
            carIsDead = true;
            CurrentSpeed = 0;
            // 使用 "throw" 关键字引发异常。
            throw new Exception($"{PetName} has overheated!");
        }
        else
            Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

在探讨调用者如何捕获此异常之前，我们先来看几个要点。首先，当你抛出异常时，完全由你决定什么构成所讨论的错误，以及何时应该抛出异常。在这里，你假设如果程序试图将 `Car` 对象的速度增加到超过最大值，就应该抛出一个 `System.Exception` 对象，以表明 `Accelerate()` 方法无法继续（这个假设可能有效也可能无效；这取决于你正在创建的应用程序，需要你自己做出判断）。

或者，你也可以实现 `Accelerate()` 使其自动恢复，而无需一开始就抛出异常。总的来说，只有在满足更严重的条件时（例如，找不到必要的文件、无法连接到数据库等），才应该抛出异常。准确判断什么情况需要抛出异常是一个你必须始终面对的设计问题。就当前目的而言，假设要求一辆已经报废的汽车加速是抛出异常的理由。

无论如何，如果你此时使用 `Main()` 中的先前逻辑重新运行应用程序，异常最终会被抛出。如下面的输出所示，不处理此错误的结果并不理想，因为你会收到一个冗长的错误转储，随后程序终止：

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
Unhandled Exception: System.Exception: Zippy has overheated!
   at SimpleException.Car.Accelerate(Int32 delta) in C:\MyBooks\C# Book (7th ed)\Code\Chapter_7\SimpleException\Car.cs:line 62
   at SimpleException.Program.Main(String[] args) in C:\MyBooks\C# Book (7th ed)\Code\Chapter_7\SimpleException\Program.cs:line 20
Press any key to continue . . .
```

在 C# 7 之前，`throw` 是一个语句，这意味着你只能在允许使用语句的地方抛出异常。从 C# 7 开始，`throw` 也可以作为表达式使用，并且可以在允许使用表达式的任何地方调用。

### 捕获异常

**注意**

对于从 Java 背景转向 .NET 的开发者来说，需要了解的是，类型成员不会用它们可能抛出的异常集进行原型声明（换句话说，.NET 不支持受检异常）。无论好坏，你都不必处理给定成员抛出的每一个异常。

由于 `Accelerate()` 方法现在会抛出异常，调用者需要准备好处理可能发生的异常。当调用一个可能抛出异常的方法时，你需要使用 `try`/`catch` 块。捕获异常对象后，你可以调用异常对象的成员来提取问题的详细信息。

如何处理这些数据很大程度上取决于你。你可能希望将这些信息记录到报告文件中、写入 Windows 事件日志、通过电子邮件通知系统管理员，或者向最终用户显示问题。在这里，我们只需将内容输出到控制台窗口：

```csharp
// 处理抛出的异常。
static void Main(string[] args)
{
    Console.WriteLine("***** 简单异常示例 *****");
    Console.WriteLine("=> 创建一辆汽车并猛踩油门！");
    Car myCar = new Car("Zippy", 20);
    myCar.CrankTunes(true);
    // 加速超过汽车的最大速度以触发异常。
    try
    {
        for(int i = 0; i < 10; i++)
            myCar.Accelerate(10);
    }
    catch(Exception e)
    {
        Console.WriteLine("\n*** 错误！***");
        Console.WriteLine("方法: {0}", e.TargetSite);
        Console.WriteLine("消息: {0}", e.Message);
        Console.WriteLine("源: {0}", e.Source);
    }
    // 错误已被处理，程序继续执行下一条语句。
    Console.WriteLine("\n***** 异常逻辑之外 *****");
    Console.ReadLine();
}
```

本质上，`try` 块是一组在执行过程中可能抛出异常的语句。如果检测到异常，程序执行流程将转到相应的 `catch` 块。另一方面，如果 `try` 块中的代码没有触发异常，则完全跳过 `catch` 块，一切正常。以下输出显示了该程序的测试运行结果：

```
***** 简单异常示例 *****
=> 创建一辆汽车并猛踩油门！
Jamming...
=> CurrentSpeed = 30
=> CurrentSpeed = 40
=> CurrentSpeed = 50
=> CurrentSpeed = 60
=> CurrentSpeed = 70
=> CurrentSpeed = 80
=> CurrentSpeed = 90
*** 错误！***
方法: Void Accelerate(Int32)
消息: Zippy 已过热！
源: SimpleException
***** 异常逻辑之外 *****
```

如你所见，异常被处理后，应用程序可以从 `catch` 块之后的点继续执行。在某些情况下，给定的异常可能严重到需要终止应用程序。然而，在大多数情况下，异常处理程序中的逻辑将确保应用程序能够继续正常运行（尽管其功能可能会略有降低，例如无法连接到远程数据源）。

### 配置异常的状态

目前，在 `Accelerate()` 方法中配置的 `System.Exception` 对象仅设置了通过构造函数参数暴露给 `Message` 属性的值。然而，如前文表 7-1 所示，`Exception` 类还提供了许多其他成员（`TargetSite`、`StackTrace`、`HelpLink` 和 `Data`），这些成员有助于进一步限定问题的性质。为了改进当前示例，让我们逐一详细探讨这些成员。

#### TargetSite 属性

`System.Exception.TargetSite` 属性允许你确定抛出给定异常的方法的各种详细信息。如之前的 `Main()` 方法所示，打印 `TargetSite` 的值将显示抛出异常的方法的返回类型、名称和参数类型。然而，`TargetSite` 返回的不仅仅是一个普通字符串，而是一个强类型的 `System.Reflection.MethodBase` 对象。此类型可用于收集有关引发问题的方法以及定义该方法的类的详细信息。为了说明这一点，假设之前的 `catch` 逻辑已更新如下：

```csharp
static void Main(string[] args)
{
    ...
    // TargetSite 实际上返回一个 MethodBase 对象。
    catch(Exception e)
    {
        Console.WriteLine("\n*** 错误！***");
        Console.WriteLine("成员名称: {0}", e.TargetSite);
        Console.WriteLine("定义成员的类: {0}",
            e.TargetSite.DeclaringType);
        Console.WriteLine("成员类型: {0}", e.TargetSite.MemberType);
        Console.WriteLine("消息: {0}", e.Message);
        Console.WriteLine("源: {0}", e.Source);
    }
    Console.WriteLine("\n***** 异常逻辑之外 *****");
    Console.ReadLine();
}
```

这次，我们使用 `MethodBase.DeclaringType` 属性来确定抛出错误的类的完全限定名称（本例中为 `SimpleException.Car`），并使用 `MethodBase` 对象的 `MemberType` 属性来标识此异常起源的成员类型（例如属性与方法）。在这种情况下，`catch` 逻辑将显示以下内容：

```
*** 错误！***
成员名称: Void Accelerate(Int32)
定义成员的类: SimpleException.Car
成员类型: Method
消息: Zippy 已过热！
源: SimpleException
```

#### StackTrace 属性

`System.Exception.StackTrace` 属性允许你识别导致异常的调用序列。请注意，你永远不需要设置 `StackTrace` 的值，因为它会在异常创建时自动建立。为了说明这一点，假设你再次更新了 `catch` 逻辑。

```csharp
catch(Exception e)
{
    ...
    Console.WriteLine("堆栈: {0}", e.StackTrace);
}
```

如果你运行该程序，你会发现以下堆栈跟踪信息被打印到控制台（当然，你的行号和文件路径可能不同）：

```
堆栈: 位于 SimpleException.Car.Accelerate(Int32 delta)
      在 c:\MyApps\SimpleException\car.cs:第 65 行
      位于 SimpleException.Program.Main()
      在 c:\MyApps\SimpleException\Program.cs:第 21 行
```

从 `StackTrace` 返回的 `string` 记录了导致抛出此异常的调用序列。请注意，此 `string` 最底部的行号标识了序列中的第一个调用，而最顶部的行号则标识了引发问题的成员的确切位置。显然，在调试或记录特定应用程序时，这些信息非常有用，因为你可以“追踪”错误起源的流程。

#### HelpLink 属性

虽然 `TargetSite` 和 `StackTrace` 属性能让程序员深入了解特定异常，但这些信息对最终用户来说用处不大。正如你已经看到的，`System.Exception.Message` 属性可用于获取可读信息并显示给当前用户。此外，`HelpLink` 属性可以设置为指向一个特定的 URL 或标准的 Windows 帮助文件，其中包含更详细的信息。

默认情况下，`HelpLink` 属性管理的值为空字符串。如果你想用更有意义的值填充此属性，需要在抛出 `System.Exception` 对象之前进行设置。以下是 `Car.Accelerate()` 方法的相关更新：

## `Data` 属性

`System.Exception` 的 `Data` 属性允许你用相关的辅助信息（例如时间戳）填充异常对象。`Data` 属性返回一个实现名为 `IDictionary` 的接口的对象，该接口定义在 `System.Collections` 命名空间中。第 8 章将探讨基于接口的编程以及 `System.Collections` 命名空间的作用。目前，你只需理解字典集合允许你创建一组可通过特定键检索的值。观察 `Car.Accelerate()` 方法的下一次更新：

```csharp
public void Accelerate(int delta)
{
    if (carIsDead)
        Console.WriteLine("{0} is out of order...", PetName);
    else
    {
        CurrentSpeed += delta;
        if (CurrentSpeed >= MaxSpeed)
        {
            carIsDead = true;
            CurrentSpeed = 0;
            // 我们需要调用 HelpLink 属性，因此需要在抛出 Exception 对象之前
            // 创建一个局部变量。
            Exception ex = new Exception($"{PetName} has overheated!");
            ex.HelpLink = "http://www.CarsRUs.com";
            // 填充关于错误的自定义数据。
            ex.Data.Add("TimeStamp",$"The car exploded at {DateTime.Now}");
            ex.Data.Add("Cause", "You have a lead foot.");
            throw ex;
        }
        else
            Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

要成功枚举键值对，你必须首先确保在包含实现 `Main()` 方法的类的文件中，为 `System.Collections` 命名空间指定一个 `using` 指令，因为你会用到 `DictionaryEntry` 类型。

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
        Console.WriteLine("-> {0}: {1}", de.Key, de.Value);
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
Stack: at SimpleException.Car.Accelerate(Int32 delta)
       at SimpleException.Program.Main(String[] args)
Help Link: http://www.CarsRUs.com
-> Custom Data:
   -> TimeStamp: The car exploded at 9/12/2015 9:02:12 PM
   -> Cause: You have a lead foot.
***** Out of exception logic *****
```

`Data` 属性很有用，因为它允许你打包关于当前错误的自定义信息，而无需构建新的类类型来扩展 `Exception` 基类。然而，尽管 `Data` 属性很有帮助，.NET 开发者仍然普遍会构建强类型异常类，这些类使用强类型属性来处理自定义数据。

这种方法允许调用者捕获特定的 `exception` 派生类型，而不必深入数据集合来获取额外细节。要理解如何做到这一点，你需要研究系统级异常和应用级异常之间的区别。

**源代码**

你可以在第 `7` 章的子目录中找到 `SimpleException` 项目。

### 系统级异常 (`System.SystemException`)

.NET 基类库定义了许多最终派生自 `System.Exception` 的类。例如，`System` 命名空间定义了核心异常对象，如 `ArgumentOutOfRangeException`、`IndexOutOfRangeException`、`StackOverflowException` 等。其他命名空间定义了反映该命名空间行为的异常。例如，`System.Drawing.Printing` 定义了打印异常，`System.IO` 定义了基于输入/输出的异常，`System.Data` 定义了以数据库为中心的异常，等等。

由 .NET 平台抛出的异常（恰当地）被称为系统异常。这些异常通常被视为不可恢复的致命错误。系统异常直接派生自名为 `System.SystemException` 的基类，而 `System.SystemException` 又派生自 `System.Exception`（后者派生自 `System.Object`）。

```csharp
public class SystemException : Exception
{
    // 各种构造函数。
}
```

鉴于 `System.SystemException` 类型除了提供一组自定义构造函数外，并未添加任何额外功能，你可能会好奇为什么 `SystemException` 会存在。简单来说，当一个异常类型派生自 `System.SystemException` 时，你就能确定抛出该异常的是 .NET 运行时实体，而不是正在执行的应用程序的代码库。你可以使用 `is` 关键字非常简单地验证这一点。

```csharp
// 正确！NullReferenceException 是 SystemException 的一种。
NullReferenceException nullRefEx = new NullReferenceException();
Console.WriteLine("NullReferenceException is-a SystemException? : {0}",
    nullRefEx is SystemException);
```

### 应用级异常 (`System.ApplicationException`)

鉴于所有 .NET 异常都是类类型，你可以自由创建自己的应用程序特定异常。然而，由于 `System.SystemException` 基类代表从 CLR 抛出的异常，你可能会自然地认为应该从 `System.Exception` 类型派生自定义异常。你可以这样做，但也可以选择从 `System.ApplicationException` 类派生。

# 构建自定义异常

与 `SystemException` 类似，`ApplicationException` 除了定义一组构造函数外，没有定义任何其他成员。从功能上讲，`System.ApplicationException` 的唯一目的是标识错误的来源。当你处理派生自 `System.ApplicationException` 的异常时，可以假设该异常是由正在执行的应用程序的代码库引发的，而不是由 .NET 基类库或 .NET 运行时引擎引发的。

**注意**

在实践中，很少有 .NET 开发者构建扩展 `ApplicationException` 的自定义异常。更常见的是直接继承 `System.Exception`；不过，从技术上讲，这两种方法都是有效的。

## 构建自定义异常，第一步

虽然你总是可以抛出 `System.Exception` 的实例来指示运行时错误（如第一个示例所示），但有时构建一个强类型异常来表示当前问题的独特细节会更有优势。例如，假设你想构建一个自定义异常（命名为 `CarIsDeadException`）来表示加速一辆报废汽车的错误。第一步是从 `System.Exception`/`System.ApplicationException` 派生一个新类（按照惯例，所有异常类都以 `Exception` 后缀结尾；事实上，这是 .NET 的最佳实践）。

**注意**

作为规则，所有自定义异常类都应定义为公共类（回想一下，非嵌套类型的默认访问修饰符是 `internal`）。原因是异常通常会被传递到程序集边界之外，因此应该对调用代码库可访问。

创建一个名为 `CustomException` 的新控制台应用程序项目，并使用“项目”->“添加现有项”菜单选项将之前的 `Car.cs` 和 `Radio.cs` 文件复制到你的新项目中（为清晰起见，请确保将定义 `Car` 和 `Radio` 类型的命名空间从 `SimpleException` 更改为 `CustomException`）。接下来，添加以下类定义：

```csharp
// 此自定义异常描述了汽车报废情况的详细信息。
// （记住，你也可以直接扩展 Exception。）
public class CarIsDeadException : ApplicationException
{}
```

与任何类一样，你可以自由包含任意数量的自定义成员，这些成员可以在调用逻辑的 `catch` 块中被调用。你也可以自由重写父类定义的任何虚成员。例如，你可以通过重写虚属性 `Message` 来实现 `CarIsDeadException`。

此外，与其在抛出异常时填充数据字典（通过 `Data` 属性），构造函数允许发送者传入时间戳和错误原因。最后，时间戳数据和错误原因可以通过强类型属性获取。

```csharp
public class CarIsDeadException : ApplicationException
{
    private string messageDetails = String.Empty;
    public DateTime ErrorTimeStamp {get; set;}
    public string CauseOfError {get; set;}
    public CarIsDeadException(){}
    public CarIsDeadException(string message,
    string cause, DateTime time)
    {
        messageDetails = message;
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
    // 重写 Exception.Message 属性。
    public override string Message => $"汽车错误消息：{messageDetails}";
}
```

这里，`CarIsDeadException` 类维护了一个私有字段（`messageDetails`），它表示当前异常的数据，可以通过自定义构造函数设置。从 `Accelerate()` 方法中抛出此异常很简单。只需分配、配置并抛出一个 `CarIsDeadException` 类型，而不是 `System.Exception`（注意，在这种情况下，你不再需要手动填充数据集合）。

```csharp
// 抛出自定义的 CarIsDeadException。
public void Accelerate(int delta)
{
    CarIsDeadException ex =
        new CarIsDeadException($"{PetName} 已过热！",
        "你的脚太重了", DateTime.Now);
    ex.HelpLink = "http://www.CarsRUs.com";
    throw ex;
    ...
}
```

为了捕获这个传入的异常，你的 `catch` 作用域现在可以更新为捕获特定的 `CarIsDeadException` 类型（然而，鉴于 `CarIsDeadException` “是一个” `System.Exception`，仍然允许捕获 `System.Exception`）。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 自定义异常乐趣多 *****\n");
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

那么，既然你已经理解了构建自定义异常的基本过程，你可能会想知道何时需要这样做。通常，只有当错误与发出错误的类紧密绑定时，你才需要创建自定义异常（例如，一个自定义的以文件为中心的类，它抛出许多与文件相关的错误；一个 `Car` 类，它抛出许多与汽车相关的错误；一个数据访问对象，它抛出与特定数据库表相关的错误，等等）。通过这样做，你为调用者提供了按描述性错误逐个处理多种异常的能力。

## 构建自定义异常，第二步

当前的 `CarIsDeadException` 类型重写了虚属性 `System.Exception.Message` 以配置自定义错误消息，并提供了两个自定义属性来容纳额外的数据位。然而，实际上，你不需要重写虚属性 `Message`，因为你可以简单地将传入的消息传递给父类的构造函数，如下所示：

```csharp
public class CarIsDeadException : ApplicationException
{
    public DateTime ErrorTimeStamp { get; set; }
    public string CauseOfError { get; set; }
    public CarIsDeadException() { }
    // 将消息传递给父类构造函数。
    public CarIsDeadException(string message, string cause, DateTime time)
        :base(message)
    {
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
}
```

注意，这次你没有定义字符串变量来表示消息，也没有重写 `Message` 属性。相反，你只是将参数传递给了基类构造函数。通过这种设计，自定义异常类只不过是一个从 `System.ApplicationException` 派生的、名称独特的类（如果合适的话，再加上一些额外的属性），没有任何基类重写。

如果你的大多数（如果不是全部）自定义异常类都遵循这种简单模式，请不要感到惊讶。很多时候，自定义异常的作用不一定是在基类继承的功能之外提供额外的功能，而是提供一个强命名的类型，清晰地标识错误的性质，以便客户端可以为不同类型的异常提供不同的处理逻辑。

## 构建自定义异常，第三版

如果你想构建一个真正严谨规范的自定义异常类，你需要确保你的类型遵循 .NET 最佳实践。具体来说，这要求你的自定义异常满足以下条件：

- 派生自 `Exception`/`ApplicationException`
- 标记有 `[System.Serializable]` 特性
- 定义一个默认构造函数

# 构建自定义异常

- 定义一个设置继承的 `Message` 属性的构造函数
- 定义一个处理“内部异常”的构造函数
- 定义一个处理类型序列化的构造函数

现在，基于你目前的 .NET 背景，你可能对特性或对象序列化的作用毫无经验，这完全没问题。我将在后面讨论这些主题（关于特性的信息请参见第 15 章，关于序列化服务的详细信息请参见第 20 章）。不过，为了完成你对构建自定义异常的研究，以下是 `CarIsDeadException` 的最终版本，它包含了所有这些特殊的构造函数（其他自定义属性和构造函数与“构建自定义异常，第二版”示例中所示相同）：

```csharp
[Serializable]
public class CarIsDeadException : ApplicationException
{
    public CarIsDeadException() { }
    public CarIsDeadException(string message) : base( message ) { }
    public CarIsDeadException(string message,
        System.Exception inner)
        : base( message, inner ) { }
    protected CarIsDeadException(
        System.Runtime.Serialization.SerializationInfo info,
        System.Runtime.Serialization.StreamingContext context)
        : base( info, context ) { }
    // 任何其他自定义属性、构造函数和数据成员...
}
```

鉴于构建遵循 .NET 最佳实践的自定义异常实际上只是名称不同，你会很高兴地知道 Visual Studio 提供了一个名为 `Exception` 的代码片段模板（见图 7-1），它可以自动生成一个遵循 .NET 最佳实践的新异常类。（回顾第 2 章，代码片段可以通过输入其名称（本例中为 `exception`）并按两次 Tab 键来激活。）

![A340876_8_En_7_Fig1_HTML.jpg](img/A340876_8_En_7_Fig1_HTML.jpg)

图 7-1. `Exception` 代码片段模板 源代码

你可以在 `Chapter` `7` 子目录中找到 `CustomException` 项目。

## 处理多个异常

在最简单的形式中，一个 `try` 块只有一个 `catch` 块。但实际上，你经常会遇到 `try` 块中的语句可能触发多种异常的情况。创建一个名为 `ProcessMultipleExceptions` 的新 C# 控制台应用程序项目；将之前 `CustomException` 示例中的 `Car.cs`、`Radio.cs` 和 `CarIsDeadException.cs` 文件添加到新项目中（通过“项目”➤“添加现有项”），并相应地更新你的命名空间名称。

现在，更新 `Car` 的 `Accelerate()` 方法，使其在传入无效参数（你可以假定任何小于零的值）时，也抛出一个预定义的基类库 `ArgumentOutOfRangeException`。请注意，此异常类的构造函数将违规参数的名称作为第一个 `string` 参数，后跟描述错误的消息。

```csharp
// 在继续之前测试无效参数。
public void Accelerate(int delta)
{
    if(delta < 0)
        throw new
            ArgumentOutOfRangeException("delta", "Speed must be greater than zero!");
    ...
}
```

`catch` 逻辑现在可以针对每种异常类型做出具体响应。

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

在编写多个 `catch` 块时，你必须注意，当抛出异常时，它将由第一个合适的 `catch` 处理。为了准确说明“第一个合适的”`catch` 的含义，假设你修改了之前的逻辑，添加了一个额外的 `catch` 作用域，该作用域通过捕获通用的 `System.Exception` 来尝试处理除 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 之外的所有异常，如下所示：

```csharp
// 此代码将无法编译！
static void Main(string[] args)
{
    Console.WriteLine("***** Handling Multiple Exceptions *****\n");
    Car myCar = new Car("Rusty", 90);
    try
    {
        // 触发参数超出范围异常。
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

这种异常处理逻辑会产生编译时错误。问题在于第一个 `catch` 块可以处理任何派生自 `System.Exception` 的类型（基于“is-a”关系），包括 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 类型。因此，最后两个 `catch` 块是不可达的！

要记住的经验法则是，确保你的 `catch` 块的结构使得第一个 `catch` 是最具体的异常（即异常类型继承链中最派生的类型），而最后一个 `catch` 留给最通用的异常（即给定异常继承链的基类，在本例中为 `System.Exception`）。

因此，如果你想定义一个 `catch` 块来处理除 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 之外的任何错误，你可以编写如下代码：

```csharp
// 此代码可以正常编译。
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
    // 这将捕获除 CarIsDeadException 或
    // ArgumentOutOfRangeException 之外的任何其他异常。
    catch (Exception e)
    {
        Console.WriteLine(e.Message);
    }
    Console.ReadLine();
}
```

> **注意**
> 只要有可能，始终优先捕获特定的异常类，而不是通用的 `System.Exception`。虽然短期内这似乎能让事情变得简单（你可能会想，“啊！这捕获了所有我不关心的其他东西。”），但从长远来看，你可能会遇到奇怪的运行时崩溃，因为代码中没有直接处理更严重的错误。请记住，处理 `System.Exception` 的最终 `catch` 块实际上确实非常通用。

### 通用 catch 语句

C# 也支持“通用”`catch` 作用域，它不显式接收由给定成员抛出的异常对象。

```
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

显然，这不是处理异常最有效的方式，因为你无法获取有关所发生错误的有意义数据（例如方法名称、调用堆栈或自定义消息）。尽管如此，C# 确实允许这种构造，当你想要以通用方式处理所有错误时，这会很有帮助。

### 重新抛出异常

当你捕获一个异常时，`try` 块中的逻辑允许将该异常重新抛回调用堆栈，交给上一级调用者。为此，只需在 `catch` 块中使用 `throw` 关键字即可。这会将异常沿着调用逻辑链向上传递，如果你的 `catch` 块只能部分处理当前错误，这会很有帮助。

```
// 甩锅。
static void Main(string[] args)
{
    ...
    try
    {
        // 加速汽车的逻辑...
    }
    catch(CarIsDeadException e)
    {
        // 对此错误进行部分处理，然后甩锅。
        throw;
    }
    ...
}
```

请注意，在此示例代码中，`CarIsDeadException` 的最终接收者是 CLR，因为重新抛出异常的是 `Main()` 方法。因此，最终用户会看到一个系统提供的错误对话框。通常，你只应将部分处理的异常重新抛给能够更优雅地处理传入异常的调用者。

另外请注意，你并没有显式地重新抛出 `CarIsDeadException` 对象，而是使用了不带参数的 `throw` 关键字。你并没有创建新的异常对象，只是重新抛出了原始的异常对象（及其所有原始信息）。这样做可以保留原始目标的上下文。

### 内部异常

你可能已经猜到，在处理一个异常的同时，完全有可能触发另一个异常。例如，假设你在某个特定的 `catch` 作用域内处理 `CarIsDeadException`，并且在处理过程中，你尝试将堆栈跟踪记录到 `C:` 驱动器上一个名为 `carErrors.txt` 的文件中（你必须指定使用 `System.IO` 命名空间才能访问这些以 I/O 为中心的类型）。

```
catch(CarIsDeadException e)
{
    // 尝试打开 C 盘上名为 carErrors.txt 的文件。
    FileStream fs = File.Open(@"C:\carErrors.txt", FileMode.Open);
    ...
}
```

现在，如果指定的文件不在你的 `C:` 驱动器上，对 `File.Open()` 的调用将导致 `FileNotFoundException`！在本书的后面部分，你将全面了解 `System.IO` 命名空间，并学会如何在尝试打开文件之前，以编程方式判断硬盘上是否存在该文件（从而完全避免此异常）。但是，为了专注于异常这一主题，我们假设这个异常已经发生了。

当你在处理一个异常时遇到另一个异常，最佳实践建议是将新的异常对象记录为初始异常同类型新对象中的“内部异常”。（这说起来有点绕口！）你需要分配一个正在处理的异常的新对象，原因是记录内部异常的唯一途径是通过构造函数参数。请考虑以下代码：

```
catch (CarIsDeadException e)
{
    try
    {
        FileStream fs = File.Open(@"C:\carErrors.txt", FileMode.Open);
        ...
    }
    catch (Exception e2)
    {
        // 抛出一个异常，该异常记录了新异常以及第一个异常的消息。
        throw new CarIsDeadException(e.Message, e2);
    }
}
```

请注意，在这种情况下，我将 `FileNotFoundException` 对象作为第二个参数传递给了 `CarIsDeadException` 构造函数。配置好这个新对象后，我将其抛回调用堆栈，交给下一个调用者，在此例中就是 `Main()` 方法。

由于 `Main()` 之后没有“下一个调用者”来捕获该异常，你将再次看到一个错误对话框。与重新抛出异常的行为类似，记录内部异常通常只在调用者能够首先优雅地捕获异常时才有用。如果是这种情况，调用者的 `catch` 逻辑可以使用 `InnerException` 属性来提取内部异常对象的详细信息。

### finally 块

`try`/`catch` 作用域还可以定义一个可选的 `finally` 块。`finally` 块的目的是确保一组代码语句无论是否发生异常（任何类型），都始终会执行。为了说明这一点，假设无论处理了何种异常，你都希望在退出 `Main()` 之前始终关闭汽车的收音机。

```
static void Main(string[] args)
{
    Console.WriteLine("***** 处理多个异常 *****\n");
    Car myCar = new Car("Rusty", 90);
    myCar.CrankTunes(true);
    try
    {
        // 加速汽车的逻辑。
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
        // 这总是会发生。无论是否有异常。
        myCar.CrankTunes(false);
    }
    Console.ReadLine();
}
```

如果你没有包含 `finally` 块，那么在遇到异常时收音机将不会关闭（这可能会或可能不会成为问题）。在更真实的场景中，当你需要释放对象、关闭文件或断开数据库连接（或其他任何操作）时，`finally` 块确保了进行适当清理的位置。

### 异常筛选器

C# 6 引入了一个新的子句，可以通过 `when` 关键字将其放置在 `catch` 作用域上。当你添加此子句时，你能够确保 `catch` 块内的语句仅在你代码中的某个条件成立时才会执行。此表达式必须求值为布尔值（`true` 或 `false`），并且可以通过在 `when` 定义本身中使用简单的代码语句，或通过调用代码中的其他方法来获得。简而言之，这种方法允许你为异常逻辑添加“筛选器”。

首先，假设你为 `CarIsDeadException` 添加了几个自定义属性。

```
public class CarIsDeadException : ApplicationException
{
    ...
    // 我们异常的自定义成员。
    public DateTime ErrorTimeStamp { get; set; }
    public string CauseOfError { get; set; }
    public CarIsDeadException(string message, string cause, DateTime time)
        : base(message)
    {
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
}
```

同时假设 `Accelerate()` 方法在抛出错误时使用了这个新的构造函数。

```
CarIsDeadException ex =
    new CarIsDeadException($"{PetName} 已过热！",
        "你的脚太重了", DateTime.Now);
```

现在，考虑以下修改后的异常逻辑。这里，我为 `CarIsDeadException` 处理程序添加了一个 `when` 子句，以确保 `catch` 块在星期五永远不会执行（这是一个人为的例子，但谁想让自己的汽车在周末抛锚呢？）。请注意，`when` 子句中的单个布尔语句必须用括号括起来（同时注意，你现在在此作用域中打印了一条新消息，该消息仅在 `when` 条件为 `true` 时才会输出）。

```
catch (CarIsDeadException e) when (e.ErrorTimeStamp.DayOfWeek != DayOfWeek.Friday)
{
    // 仅当 when 子句求值为 true 时，这行新代码才会打印。
    Console.WriteLine("捕获到汽车熄火！");
    Console.WriteLine(e.Message);
}
```

虽然你在任何条件下都可能会为某个给定的错误简单地使用一个 `catch` 子句，但正如你所见，新的 `when` 关键字允许你在响应运行时错误时进行更细粒度的控制。

### 使用 Visual Studio 调试未处理的异常
```

请注意，Visual Studio 提供了多种工具来帮助你调试未处理的自定义异常。再次假设你已将 `Car` 对象的速度提升至最大值，但这次没有将调用包装在 `try` 块中。

```
Car myCar = new Car("Rusty", 90);
myCar.Accelerate(2000);
```

如果在 Visual Studio 中启动调试会话（使用“调试”➤“开始调试”菜单选项），Visual Studio 会在抛出未捕获的异常时自动中断。更棒的是，你会看到一个窗口（见图 7-2），其中显示了 `Message` 属性的值。

![A340876_8_En_7_Fig2_HTML.jpg](img/A340876_8_En_7_Fig2_HTML.jpg)

图 7-2. 使用 Visual Studio 调试未处理的自定义异常

**注意**

如果你未能处理 .NET 基类库中方法抛出的异常，Visual Studio 调试器会在调用该问题方法的语句处中断。

如果单击“查看详细信息”链接，你将找到有关对象状态的详细信息（见图 7-3）。

![A340876_8_En_7_Fig3_HTML.jpg](img/A340876_8_En_7_Fig3_HTML.jpg)

图 7-3. 查看异常详细信息

**源代码**

你可以在 `Chapter 7` 子目录中找到 `ProcessMultipleExceptions` 项目。

### 总结

在本章中，你学习了结构化异常处理的作用。当方法需要向调用者发送错误对象时，它会通过 C# 的 `throw` 关键字分配、配置并抛出一个特定的 `System.Exception` 派生类型。调用者可以使用 C# 的 `catch` 关键字和可选的 `finally` 作用域来处理任何可能传入的异常。自 C# 6.0 起，增加了使用可选 `when` 关键字创建异常筛选器的功能，而 C# 7 则扩展了可以抛出异常的位置。

当你创建自己的自定义异常时，你最终会创建一个派生自 `System.ApplicationException` 的类类型，这表示从当前正在执行的应用程序抛出的异常。相比之下，派生自 `System.SystemException` 的错误对象表示由 CLR 抛出的严重（且致命）错误。最后但同样重要的是，本章展示了 Visual Studio 中可用于创建自定义异常（遵循 .NET 最佳实践）以及调试异常的各种工具。