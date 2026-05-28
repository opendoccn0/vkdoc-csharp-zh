# .NET 术语中的异常

在 .NET 术语中，异常涵盖了程序缺陷、无效用户输入和运行时错误，尽管程序员可能将这些问题视为不同类型。不过，在深入讨论之前，我们先来正式定义结构化异常处理的作用，并了解它与传统错误处理技术的区别。

![图片](img/image01664.jpeg) **注意** 为了使本书中的代码示例尽可能简洁，我不会捕获基类库中给定方法可能抛出的每一个异常。在你的生产级项目中，当然应该充分运用本章介绍的技术。

## .NET 异常处理的作用

在 .NET 出现之前，Windows 操作系统下的错误处理是各种技术的混乱混合体。许多程序员在特定应用程序的上下文中自行实现错误处理逻辑。例如，开发团队可以定义一组代表已知错误条件的数值常量，并将其用作方法返回值。以下面的部分 C 代码为例：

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

这种方法并不理想，因为常量 `E_FILENOTFOUND` 仅仅是一个数值，对于如何处理问题几乎没有任何帮助。理想情况下，你希望将错误名称、描述性消息以及其他有用的错误信息封装到一个定义良好的单一包中（这正是结构化异常处理所做的事情）。除了开发人员的临时技术外，Windows API 还通过 `#defines`、`HRESULT` 以及简单布尔值（`bool`、`BOOL`、`VARIANT_BOOL` 等）的无数变体定义了数百个错误代码。

这些旧技术的明显问题是极度缺乏一致性。每种方法或多或少都是针对特定技术、特定语言，甚至特定项目量身定制的。为了终结这种混乱局面，.NET 平台提供了一种发送和捕获运行时错误的标准技术：结构化异常处理。这种方法的美妙之处在于，开发人员现在拥有统一的错误处理方法，这对于所有面向 .NET 平台的语言都是通用的。因此，C# 程序员处理错误的方式在语法上与 VB 程序员或使用 C++/CLI 的 C++ 程序员相似。

额外的好处是，跨程序集和计算机边界抛出和捕获异常的语法是相同的。例如，如果你使用 C# 构建 Windows Communication Foundation (WCF) 服务，你可以向远程调用方抛出 SOAP 错误，使用的关键字与在同一应用程序的方法之间抛出异常的关键字相同。

.NET 异常的另一个好处是，异常不再是神秘的数值，而是包含人类可读的问题描述以及首次触发异常的调用堆栈的详细快照的对象。此外，你还可以向最终用户提供帮助链接信息，指向提供错误详细信息的 URL，以及自定义的程序员定义数据。

## .NET 异常处理的构建块

使用结构化异常处理进行编程涉及四个相互关联的实体。

*   表示异常详细信息的类类型
*   在适当条件下向调用方*抛出*异常类实例的成员
*   调用方端调用可能引发异常的成员的代码块
*   调用方端处理（或*捕获*）异常的代码块（如果发生异常）

C# 编程语言提供了五个关键字（`try`、`catch`、`throw`、`finally` 和 `when`），允许你抛出和处理异常。表示当前问题的对象是扩展 `System.Exception`（或其派生类）的类。鉴于此，让我们来看看这个以异常为中心的基类的作用。

### `System.Exception` 基类

所有异常最终都派生自 `System.Exception` 基类，而该类又派生自 `System.Object`。以下是该类的核心内容（请注意，其中一些成员是虚拟的，因此可以由派生类重写）：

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

如你所见，`System.Exception` 定义的许多属性本质上是只读的。这是因为派生类型通常会为每个属性提供默认值。例如，`IndexOutOfRangeException` 类型的默认消息是“索引超出了数组界限。”

![图片](img/image01664.jpeg) **注意** `Exception` 类实现了两个 .NET 接口。虽然你尚未学习接口（请参阅第 8 章），但只需理解 `_Exception` 接口允许非托管代码库（如 COM 应用程序）处理 .NET 异常，而 `ISerializable` 接口允许异常对象跨边界（如计算机边界）持久化。

表 7-1 描述了 `System.Exception` 最重要的成员。

表 7-1. `System.Exception` 类型的核心成员

| `System.Exception` 属性 | 含义 |
| --- | --- |
| `Data` | 此只读属性检索键/值对集合（由实现 `IDictionary` 的对象表示），这些键/值对提供关于异常的附加程序员定义信息。默认情况下，此集合为空。 |
| `HelpLink` | 此属性获取或设置指向帮助文件或网站的 URL，该 URL 详细描述错误。 |
| `InnerException` | 此只读属性可用于获取有关导致当前异常发生的先前异常的信息。先前异常通过将其传递给当前异常的构造函数来记录。 |
| `Message` | 此只读属性返回给定错误的文本描述。错误消息本身作为构造函数参数设置。 |
| `Source` | 此属性获取或设置引发当前异常的程序集或对象的名称。 |
| `StackTrace` | 此只读属性包含一个字符串，标识触发异常的调用序列。正如你所料，此属性在调试期间或当你希望将错误转储到外部错误日志时非常有用。 |
| `TargetSite` | 此只读属性返回一个 `MethodBase` 对象，该对象描述有关引发异常的方法的许多详细信息（调用 `ToString()` 将按名称标识该方法）。 |

### 最简单的示例

为了说明结构化异常处理的实用性，你需要创建一个类，在正确（或者可以说是*异常*）的情况下抛出异常。假设你已经创建了一个新的 C#控制台应用程序项目（命名为`SimpleException`），该项目定义了两个通过“has-a”关系关联的类类型（`Car`和`Radio`）。`Radio`类型定义了一个单一方法，用于打开或关闭收音机的电源。

```csharp
class Radio
{
  public void TurnOn(bool on)
  {
    if(on)
      Console.WriteLine("Jamming...");
    else
      Console.WriteLine("Quiet time...");
  }
}
```

除了通过包含/委托来利用`Radio`类之外，`Car`类（如下所示）的定义方式使得：如果用户将`Car`对象加速到超过预定义的最大速度（通过一个名为`MaxSpeed`的常量成员变量指定），其引擎就会爆炸，导致`Car`无法使用（由一个名为`carIsDead`的私有`bool`成员变量捕获）。

除此之外，`Car`类型还有一些属性来表示当前速度和用户提供的“昵称”，以及用于设置新`Car`对象状态的各种构造函数。以下是完整的定义（包含代码注释）：

## 抛出一个通用异常

现在你已经有了一个功能性的 `Car` 类，我将演示抛出异常的最简单方法。`Accelerate()` 的当前实现仅在调用者试图将 `Car` 加速到超过其上限时显示一条错误消息。

为了改造此方法，使其在用户试图加速已经报废的汽车时抛出异常，你需要创建并配置一个新的 `System.Exception` 类实例，通过类构造函数设置只读属性 `Message` 的值。当你想要将异常对象发送回调用者时，请使用 C# 的 `throw` 关键字。以下是 `Accelerate()` 方法的相关代码更新：

```csharp
// This time, throw an exception if the user speeds up beyond MaxSpeed.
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

      // Use the "throw" keyword to raise an exception.
      throw new Exception(string.Format("{0} has overheated!", PetName));
    }
    else
      Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
  }
}
```

在检查调用者如何捕获此异常之前，让我们先看几个要点。首先，当你抛出异常时，始终由你决定什么构成相关错误以及何时应抛出异常。在这里，你假设如果程序试图将 `Car` 对象的速度提高到最大值以上，则应抛出一个 `System.Exception` 对象，以指示 `Accelerate()` 方法无法继续（这可能是也可能不是一个有效的假设；这将基于你正在创建的应用程序，由你自行判断）。

或者，你也可以实现 `Accelerate()` 以自动恢复，而无需首先抛出异常。总的来说，异常只应在遇到更严重的情况时抛出（例如，找不到必需的文件、无法连接到数据库等）。确切地决定什么情况才值得抛出异常，是你必须始终面对的设计问题。就当前目的而言，假设要求一辆已报废的汽车提高速度是抛出异常的原因。

无论如何，如果你此时使用 `Main()` 中的先前逻辑重新运行应用程序，异常最终将被抛出。如下面的输出所示，不处理此错误的结果并不理想，因为你会收到一个冗长的错误转储，随后程序终止：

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
   at SimpleException.Car.Accelerate(Int32 delta) in C:\MyBooks\C# Book (7th ed)
\Code\Chapter_7\SimpleException\Car.cs:line 62
   at SimpleException.Program.Main(String[] args) in C:\MyBooks\C# Book (7th ed)
\Code\Chapter_7\SimpleException\Program.cs:line 20
Press any key to continue . . .
```

### 捕获异常

![Image](img/image01664.jpeg) **注意** 对于从 Java 背景来到.NET 的开发者，请理解类型成员不会用它们可能抛出的异常集进行原型声明（换句话说，.NET 不支持受检异常）。无论好坏，你都不必处理从给定成员抛出的每个异常。

因为 `Accelerate()` 方法现在会抛出异常，调用者需要准备好处理该异常（如果发生）。当你调用一个可能抛出异常的方法时，你需要使用 `try`/`catch` 块。捕获异常对象后，你可以调用异常对象的成员来提取问题的详细信息。

如何处理这些数据在很大程度上取决于你。你可能希望将此信息记录到报告文件中，将数据写入 Windows 事件日志，向系统管理员发送电子邮件，或者向最终用户显示问题。在这里，你将简单地将内容转储到控制台窗口：

```csharp
class Car
{
  // Constant for maximum speed.
  public const int MaxSpeed = 100;

  // Car properties.
  public int CurrentSpeed {get; set;} = 0;
  public string PetName {get; set;} = "";

  // Is the car still operational?
  private bool carIsDead;

  // A car has-a radio.
  private Radio theMusicBox = new Radio();

  // Constructors.
  public Car() {}
  public Car(string name, int speed)
  {
    CurrentSpeed = speed;
    PetName = name;
  }

  public void CrankTunes(bool state)
  {
    // Delegate request to inner object.
    theMusicBox.TurnOn(state);
  }

  // See if Car has overheated.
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

```
// Handle the thrown exception.
static void Main(string[] args)
{
  Console.WriteLine("***** Simple Exception Example *****");
  Console.WriteLine("=> Creating a car and stepping on it!");
  Car myCar = new Car("Zippy", 20);
  myCar.CrankTunes(true);
```

```csharp
// 加速超过汽车最大速度以触发异常
try
{
    for (int i = 0; i < 10; i++)
        myCar.Accelerate(10);
}
catch (Exception e)
{
    Console.WriteLine("\n*** 错误！ ***");
    Console.WriteLine("方法: {0}", e.TargetSite);
    Console.WriteLine("消息: {0}", e.Message);
    Console.WriteLine("来源: {0}", e.Source);
}

// 错误已处理，程序继续执行后续语句
Console.WriteLine("\n***** 异常逻辑之外 *****");
Console.ReadLine();
```

本质上，`try` 块是一组在执行过程中可能抛出异常的语句。如果检测到异常，程序执行流程将跳转到相应的 `catch` 块。另一方面，如果 `try` 块内的代码未触发异常，则 `catch` 块会被完全跳过，一切正常。以下输出展示了该程序的测试运行结果：

```
***** 简单异常示例 *****
=> 创建汽车并猛踩油门！
加速中...
=> 当前速度 = 30
=> 当前速度 = 40
=> 当前速度 = 50
=> 当前速度 = 60
=> 当前速度 = 70
=> 当前速度 = 80
=> 当前速度 = 90

*** 错误！ ***
方法: Void Accelerate(Int32)
消息: Zippy 已过热！
来源: SimpleException

***** 异常逻辑之外 *****
```

如您所见，异常被处理后，应用程序可以从 `catch` 块之后的代码点继续执行。在某些情况下，某个异常可能严重到足以终止应用程序。然而，在大多数情况下，异常处理程序中的逻辑会确保应用程序能够继续正常运行（尽管功能可能略有减弱，例如无法连接到远程数据源）。

## 配置异常的状态

目前，在 `Accelerate()` 方法中配置的 `System.Exception` 对象仅通过构造函数参数为 `Message` 属性设置了一个值。如前面表 7-1 所示，`Exception` 类还提供了许多其他成员（`TargetSite`、`StackTrace`、`HelpLink` 和 `Data`），这些成员有助于进一步描述问题的性质。为了完善当前示例，让我们逐一详细探讨这些成员。

### TargetSite 属性

`System.Exception.TargetSite` 属性允许您确定抛出特定异常的方法的各种详细信息。如之前的 `Main()` 方法所示，打印 `TargetSite` 的值将显示抛出异常的方法的返回类型、名称和参数类型。然而，`TargetSite` 返回的并非普通字符串，而是一个强类型的 `System.Reflection.MethodBase` 对象。该类型可用于收集有关引发异常的方法以及定义该方法的类的详细信息。为了说明这一点，假设之前的 `catch` 逻辑已更新如下：

```csharp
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
    Console.WriteLine("成员类型: {0}", e.TargetSite.MemberType);
    Console.WriteLine("消息: {0}", e.Message);
    Console.WriteLine("来源: {0}", e.Source);
  }
  Console.WriteLine("\n***** 异常逻辑之外 *****");
  Console.ReadLine();
}
```

这次，我们使用 `MethodBase.DeclaringType` 属性来确定抛出错误的类的完全限定名称（本例中为 `SimpleException.Car`），并使用 `MethodBase` 对象的 `MemberType` 属性来识别异常起源的成员类型（例如属性与方法）。在这种情况下，`catch` 逻辑将显示以下内容：

```
*** 错误！ ***
成员名称: Void Accelerate(Int32)
定义成员的类: SimpleException.Car
成员类型: 方法
消息: Zippy 已过热！
来源: SimpleException
```

### StackTrace 属性

`System.Exception.StackTrace` 属性允许您识别导致异常的调用序列。请注意，您永远不需要设置 `StackTrace` 的值，因为它会在异常创建时自动建立。为了说明这一点，假设您再次更新了 `catch` 逻辑。

```csharp
catch(Exception e)
{
  ...
  Console.WriteLine("堆栈: {0}", e.StackTrace);
}
```

如果运行该程序，您会发现以下堆栈跟踪信息被打印到控制台（当然，您的行号和文件路径可能不同）：

```
堆栈: 位于 SimpleException.Car.Accelerate(Int32 delta)
在 c:\MyApps\SimpleException\car.cs:第 65 行 位于 SimpleException.Program.Main()
在 c:\MyApps\SimpleException\Program.cs:第 21 行
```

从 `StackTrace` 返回的字符串记录了导致抛出此异常的调用序列。请注意，此字符串最底部的行号标识了序列中的第一个调用，而最顶部的行号则标识了引发异常的成员的确切位置。显然，这些信息在调试或记录特定应用程序时非常有用，因为您可以“追踪”错误起源的流程。

### HelpLink 属性

虽然 `TargetSite` 和 `StackTrace` 属性允许程序员了解特定异常，但这些信息对最终用户几乎没有用处。如您所见，`System.Exception.Message` 属性可用于获取可读的信息并显示给当前用户。此外，`HelpLink` 属性可以设置为指向包含更详细信息的特定 URL 或标准 Windows 帮助文件。

默认情况下，`HelpLink` 属性管理的值为空字符串。如果您想为此属性设置更有意义的值，需要在抛出 `System.Exception` 对象之前进行设置。以下是 `Car.Accelerate()` 方法的相关更新：

```csharp
public void Accelerate(int delta)
{
  if (carIsDead)
    Console.WriteLine("{0} 已损坏...", PetName);
  else
  {
    CurrentSpeed += delta;
    if (CurrentSpeed >= MaxSpeed)
    {
      carIsDead = true;
      CurrentSpeed = 0;

      // 我们需要调用 HelpLink 属性，因此需要在抛出 Exception 对象之前创建一个局部变量。
      Exception ex =
        new Exception(string.Format("{0} 已过热！", PetName));
      ex.HelpLink = "http://www.CarsRUs.com";
      throw ex;
    }
    else
      Console.WriteLine("=> 当前速度 = {0}", CurrentSpeed);
  }
}
```

现在可以更新 `catch` 逻辑以打印此帮助链接信息，如下所示：

```csharp
catch(Exception e)
{
  ...
  Console.WriteLine("帮助链接: {0}", e.HelpLink);
}
```

### Data 属性

`System.Exception` 的 `Data` 属性允许您用相关的辅助信息（例如时间戳）填充异常对象。`Data` 属性返回一个实现名为 `IDictionary` 的接口的对象，该接口定义在 `System.Collections` 命名空间中。第 8 章将探讨基于接口的编程以及 `System.Collections` 命名空间的作用。目前，只需理解字典集合允许您创建一组通过特定键检索的值。请观察 `Car.Accelerate()` 方法的下一次更新：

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

      // 我们需要调用 HelpLink 属性，因此
      // 在抛出 Exception 对象之前，必须先创建一个局部变量。
      Exception ex =
        new Exception(string.Format("{0} has overheated!", PetName));
      ex.HelpLink = "http://www.CarsRUs.com";

      // 填充关于错误的自定义数据。
      ex.Data.Add("TimeStamp",
        string.Format("The car exploded at {0}", DateTime.Now));
      ex.Data.Add("Cause", "You have a lead foot.");
      throw ex;
    }
    else
      Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
  }
}
```

要成功枚举键值对，首先必须确保为 `System.Collections` 命名空间指定一个 `using` 指令，因为你将在包含实现 `Main()` 方法的类的文件中使用 `DictionaryEntry` 类型。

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

这样，你将看到最终输出如下：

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

### 数据属性的用处

`Data` 属性的用处在于，它允许你打包关于当前错误的自定义信息，而无需构建一个新的类类型来扩展 `Exception` 基类。然而，尽管 `Data` 属性很有用，.NET 开发者仍然普遍会构建强类型异常类，这些类使用强类型属性来处理自定义数据。

这种方法允许调用者捕获特定的 `exception` 派生类型，而不必深入数据集合来获取额外细节。要理解如何做到这一点，你需要考察系统级异常和应用程序级异常之间的区别。

![Image](img/image01664.jpeg) **源代码** `SimpleException` 项目包含在 `Chapter 7` 子目录中。

## 系统级异常（`System.SystemException`）

.NET 基类库定义了许多最终派生自 `System.Exception` 的类。例如，`System` 命名空间定义了核心异常对象，如 `ArgumentOutOfRangeException`、`IndexOutOfRangeException`、`StackOverflowException` 等。其他命名空间定义了反映该命名空间行为的异常。例如，`System.Drawing.Printing` 定义了打印异常，`System.IO` 定义了基于输入/输出的异常，`System.Data` 定义了以数据库为中心的异常，等等。

由 .NET 平台抛出的异常（恰当地）被称为*系统异常*。这些异常通常被视为不可恢复的致命错误。系统异常直接派生自名为 `System.SystemException` 的基类，而后者又派生自 `System.Exception`（它派生自 `System.Object`）。

```csharp
public class SystemException : Exception
{
  // 各种构造函数。
}
```

鉴于 `System.SystemException` 类型除了提供一组自定义构造函数外，并未添加任何额外功能，你可能会好奇为什么 `SystemException` 会存在。简单来说，当一个异常类型派生自 `System.SystemException` 时，你能够确定抛出该异常的是 .NET 运行时实体，而不是正在执行的应用程序的代码库。你可以使用 `is` 关键字非常简单地验证这一点。

```csharp
// 正确！NullReferenceException 是 SystemException 的一种。
NullReferenceException nullRefEx = new NullReferenceException();
Console.WriteLine("NullReferenceException is-a SystemException? : {0}",
                   nullRefEx is SystemException);
```

## 应用程序级异常（`System.ApplicationException`）

鉴于所有 .NET 异常都是类类型，你可以自由创建自己的应用程序特定异常。然而，由于 `System.SystemException` 基类代表从 CLR 抛出的异常，你可能会自然认为应该从 `System.Exception` 类型派生自定义异常。你可以这样做，但也可以选择从 `System.ApplicationException` 类派生。

```csharp
public class ApplicationException : Exception
{
  // 各种构造函数。
}
```

与 `SystemException` 类似，`ApplicationException` 除了提供一组构造函数外，没有定义任何额外成员。从功能上讲，`System.ApplicationException` 的唯一目的是标识错误的来源。当你处理派生自 `System.ApplicationException` 的异常时，可以假设该异常是由正在执行的应用程序的代码库引发的，而不是由 .NET 基类库或 .NET 运行时引擎引发的。

![Image](img/image01664.jpeg) **注意** 在实践中，很少有 .NET 开发者构建扩展 `ApplicationException` 的自定义异常。更常见的做法是直接继承 `System.Exception`；不过，从技术上讲，两种方法都是有效的。

## 构建自定义异常，第一步

虽然你总是可以抛出 `System.Exception` 的实例来指示运行时错误（如第一个示例所示），但有时构建一个*强类型异常*来表示当前问题的独特细节会更有利。例如，假设你想构建一个自定义异常（命名为 `CarIsDeadException`）来表示加速一辆注定报废的汽车时发生的错误。第一步是从 `System.Exception`/`System.ApplicationException` 派生一个新类（按照惯例，所有异常类都以 `Exception` 后缀结尾；实际上，这是 .NET 的最佳实践）。

![Image](img/image01664.jpeg) **注意** 作为规则，所有自定义异常类都应定义为公共类（回想一下，非嵌套类型的默认访问修饰符是 `internal`）。原因是异常经常被传递到程序集边界之外，因此应该对调用代码库可访问。

创建一个名为 `CustomException` 的新控制台应用程序项目，并使用“项目”->“添加现有项”菜单选项将之前的 `Car.cs` 和 `Radio.cs` 文件复制到新项目中（为清晰起见，请确保将定义 `Car` 和 `Radio` 类型的命名空间从 `SimpleException` 更改为 `CustomException`）。接下来，添加以下类定义：

```csharp
// 此自定义异常描述了汽车报废情况的详细信息。
// （记住，你也可以直接扩展 Exception。）
public class CarIsDeadException : ApplicationException
{}
```

与任何类一样，你可以自由包含任意数量的自定义成员，这些成员可以在调用逻辑的 `catch` 块中被调用。你也可以自由重写父类定义的任何虚成员。例如，你可以通过重写虚属性 `Message` 来实现 `CarIsDeadException`。

此外，在抛出异常时，与其通过 `Data` 属性填充数据字典，构造函数允许发送者传入时间戳和错误原因。最后，可以使用强类型属性获取时间戳数据和错误原因。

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
  public override string Message
  {
    get
    {
      return string.Format("Car Error Message: {0}", messageDetails);
    }
  }
}
```

这里，`CarIsDeadException` 类维护了一个私有字段（`messageDetails`），用于表示当前异常的相关数据，该字段可以通过自定义构造函数进行设置。从 `Accelerate()` 方法中抛出此异常非常简单。只需分配、配置并抛出一个 `CarIsDeadException` 类型，而不是 `System.Exception`（请注意，在这种情况下，你不再需要手动填充数据集合）。

```csharp
// 抛出自定义 CarIsDeadException。
public void Accelerate(int delta)
{
  ...
  CarIsDeadException ex =
   new CarIsDeadException (string.Format("{0} has overheated!", PetName),
                           "You have a lead foot", DateTime.Now);
  ex.HelpLink = "http://www.CarsRUs.com";
  throw ex;
  ...
}
```

为了捕获这个传入的异常，你的 `catch` 作用域现在可以更新为捕获特定的 `CarIsDeadException` 类型（然而，鉴于 `CarIsDeadException` “是一个” `System.Exception`，仍然允许捕获 `System.Exception`）。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Custom Exceptions *****\n");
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

那么，既然你已经了解了构建自定义异常的基本过程，你可能会想知道何时需要这样做。通常，只有当错误与引发错误的类紧密绑定时，才需要创建自定义异常（例如，一个自定义的以文件为中心的类抛出了多个与文件相关的错误，一个 `Car` 类抛出了多个与汽车相关的错误，一个数据访问对象抛出了关于特定数据库表的错误，等等）。这样做，你可以为调用者提供能力，使其能够基于描述性的逐个错误来处理众多异常。

## 构建自定义异常，第二版

当前的 `CarIsDeadException` 类型重写了虚拟的 `System.Exception.Message` 属性以配置自定义错误消息，并提供了两个自定义属性来容纳额外的数据位。然而，实际上，你并不需要重写虚拟的 `Message` 属性，因为你可以简单地将传入的消息传递给父类的构造函数，如下所示：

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

## 构建自定义异常，第三版

请注意，这次你*没有*定义一个字符串变量来表示消息，也*没有*重写 `Message` 属性。相反，你只是将参数传递给了基类构造函数。通过这种设计，自定义异常类不过是一个从 `System.ApplicationException` 派生的、名称独特的类（如果合适，可以添加额外的属性），没有任何基类重写。

如果你的大多数（如果不是全部）自定义异常类都遵循这种简单模式，请不要感到惊讶。很多时候，自定义异常的作用并不一定是在继承自基类的功能之外提供额外的功能，而是提供一个*强命名类型*，清晰地标识错误的性质，以便客户端可以为不同类型的异常提供不同的处理逻辑。

如果你想构建一个真正严谨且恰当的自定义异常类，你需要确保你的类型遵循 .NET 最佳实践。具体来说，这要求你的自定义异常执行以下操作：

*   派生自 `Exception`/`ApplicationException`
*   使用 `[System.Serializable]` 属性进行标记
*   定义一个默认构造函数
*   定义一个设置继承的 `Message` 属性的构造函数
*   定义一个处理“内部异常”的构造函数
*   定义一个处理类型序列化的构造函数

现在，基于你目前的 .NET 背景，你可能对属性或对象序列化的作用没有经验，这完全没问题。我将在后面讨论这些主题（关于属性的信息请参见第 15 章，关于序列化服务的详细信息请参见第 20 章）。然而，为了完成你对构建自定义异常的研究，这里是 `CarIsDeadException` 的最终迭代版本，它包含了所有这些特殊的构造函数（其他自定义属性和构造函数将如“构建自定义异常，第二版”示例所示）：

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

  // 任何额外的自定义属性、构造函数和数据成员...
}
```

鉴于构建遵循 .NET 最佳实践的自定义异常实际上仅在其名称上有所不同，你会很高兴地知道 Visual Studio 提供了一个名为 `Exception` 的代码片段模板（参见图 7-1），它将自动生成一个遵循 .NET 最佳实践的新异常类。（回顾第 2 章，代码片段可以通过键入其名称（本例中为 `exception`）并按两次 Tab 键来激活。）

![9781484213339_Fig07-01.jpg](img/image01713.jpeg)

图 7-1. `Exception` 代码片段模板

![Image](img/image01664.jpeg) **源代码** `CustomException` 项目包含在 `第 7 章` 子目录中。

### 处理多个异常

在最简单的形式中，一个 `try` 块只有一个 `catch` 块。但实际上，你经常会遇到 `try` 块中的语句可能触发*多种*可能异常的情况。创建一个名为 `ProcessMultipleExceptions` 的新 C# 控制台应用程序项目；将之前 `CustomException` 示例中的 `Car.cs`、`Radio.cs` 和 `CarIsDeadException.cs` 文件添加到新项目中（通过 项目 ![image](img/image01665.jpeg) 添加现有项）；并相应地更新你的命名空间名称。

现在，更新 `Car` 的 `Accelerate()` 方法，使其在传入无效参数（假设任何小于零的值）时，也抛出一个预定义的基类库异常 `ArgumentOutOfRangeException`。请注意，此异常类的构造函数将违规参数的名称作为第一个 `string` 参数，后跟一条描述错误的消息。

```csharp
// Test for invalid argument before proceeding.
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
    // Trip Arg out of range exception.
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

在编写多个 `catch` 块时，必须注意：当抛出异常时，它将被第一个合适的 `catch` 块处理。为了说明“第一个合适的”具体含义，假设你将之前的逻辑改造为增加一个额外的 `catch` 作用域，该作用域通过捕获通用的 `System.Exception` 来尝试处理 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 之外的所有异常，如下所示：

```csharp
// This code will not compile!
static void Main(string[] args)
{
  Console.WriteLine("***** Handling Multiple Exceptions *****\n");

  Car myCar = new Car("Rusty", 90);

  try
  {
    // Trigger an argument out of range exception.
    myCar.Accelerate(-10);
  }
  catch(Exception e)
  {
    // Process all other exceptions?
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

这种异常处理逻辑会产生编译时错误。问题在于第一个 `catch` 块可以处理任何派生自 `System.Exception` 的对象（基于“is-a”关系），包括 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 类型。因此，最后两个 `catch` 块是不可达的！

需要牢记的经验法则是：确保你的 `catch` 块结构合理，使得第一个 `catch` 捕获最具体的异常（即异常类型继承链中最派生的类型），而最后一个 `catch` 则留给最通用的异常（即给定异常继承链中的基类，在本例中为 `System.Exception`）。

因此，如果你想定义一个 `catch` 块来处理 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 之外的任何错误，可以编写如下代码：

```csharp
// This code compiles just fine.
static void Main(string[] args)
{
  Console.WriteLine("***** Handling Multiple Exceptions *****\n");
```

## 异常处理最佳实践

当你在处理一个异常时又遇到了另一个异常，最佳实践建议将新的异常对象记录为初始异常类型新对象中的“内部异常”。（这说起来有点拗口！）之所以需要为正在处理的异常分配一个新对象，是因为记录内部异常的唯一途径是通过构造函数参数。请参考以下代码：

```csharp
catch (CarIsDeadException e)
{
  try
  {
    FileStream fs = File.Open(@"C:\carErrors.txt", FileMode.Open);
    ...
  }
  catch (Exception e2)
  {
    // 抛出一个异常，该异常记录新异常以及第一个异常的消息。
    throw new CarIsDeadException(e.Message, e2);
  }
}
```

请注意，在此例中，我将 `FileNotFoundException` 对象作为第二个参数传递给了 `CarIsDeadException` 构造函数。配置好这个新对象后，你将其抛回调用堆栈中的下一个调用方，在此例中即 `Main()` 方法。

由于 `Main()` 之后没有“下一个调用方”来捕获此异常，你将再次看到一个错误对话框。与重新抛出异常类似，记录内部异常通常仅在调用方有能力首先优雅地捕获异常时才有用。如果是这种情况，调用方的 `catch` 逻辑可以使用 `InnerException` 属性来提取内部异常对象的详细信息。

### 通用 catch 语句

C# 也支持一种“通用”的`catch`作用域，它不显式接收由给定成员抛出的异常对象。

```csharp
// A generic catch.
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

显然，这不是处理异常最有效的方式，因为你无法获取关于所发生错误的有意义数据（例如方法名、调用堆栈或自定义消息）。尽管如此，C# 确实允许这种构造，当你希望以通用方式处理所有错误时，这会很有帮助。

### 重新抛出异常

当你捕获一个异常时，`try`块中的逻辑允许将异常*重新抛出*到调用堆栈中的上一个调用者。为此，只需在`catch`块中使用`throw`关键字。这会将异常向上传递到调用逻辑链，如果你的`catch`块只能部分处理当前错误，这会很有帮助。

```csharp
// Passing the buck.
static void Main(string[] args)
{
...
  try
  {
    // Speed up car logic...
  }
  catch(CarIsDeadException e)
  {
    // Do any partial processing of this error and pass the buck.
    throw;
  }
...
}
```

请注意，在此示例代码中，`CarIsDeadException`的最终接收者是 CLR，因为重新抛出异常的是`Main()`方法。因此，最终用户会看到一个系统提供的错误对话框。通常，你只应将部分处理的异常重新抛给能够更优雅地处理传入异常的调用者。

还要注意，你并没有显式地重新抛出`CarIsDeadException`对象，而是使用了不带参数的`throw`关键字。你并没有创建新的异常对象，只是重新抛出了原始的异常对象（包含其所有原始信息）。这样做保留了原始目标的上下文。

### 内部异常

正如你可能猜到的，在处理另一个异常时，完全有可能触发另一个异常。例如，假设你在某个`catch`作用域内处理`CarIsDeadException`，并且在处理过程中，你尝试将堆栈跟踪记录到 C 盘上一个名为`carErrors.txt`的文件中（你必须指定使用`System.IO`命名空间才能访问这些 I/O 相关的类型）。

```csharp
catch(CarIsDeadException e)
{
  // Attempt to open a file named carErrors.txt on the C drive.
  FileStream fs = File.Open(@"C:\carErrors.txt", FileMode.Open);
  ...
}
```

现在，如果指定的文件不在你的 C 盘上，对`File.Open()`的调用将导致`FileNotFoundException`！在本书的后面部分，你将全面了解`System.IO`命名空间，并学习如何在尝试打开文件之前，以编程方式确定硬盘上是否存在该文件（从而完全避免异常）。然而，为了专注于异常这一主题，我们假设该异常已经发生。

![Image](img/image01664.jpeg) 注意 在任何可能的情况下，始终优先捕获特定的异常类，而不是通用的`System.Exception`。尽管短期内这似乎让事情变得简单（你可能会想：“啊！这捕获了所有我不关心的其他东西。”），但从长远来看，你可能会遇到奇怪的运行时崩溃，因为代码中没有直接处理更严重的错误。请记住，处理`System.Exception`的最终`catch`块往往非常通用。

### `finally` 块

`try`/`catch` 作用域也可以定义一个可选的 `finally` 块。`finally` 块的目的是确保一组代码语句*始终*会执行，无论是否发生异常（任何类型）。为了说明这一点，假设你希望在退出 `Main()` 之前始终关闭汽车的收音机，无论是否处理了任何异常。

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
    // 这总是会发生。无论是否有异常。
    myCar.CrankTunes(false);
  }

  Console.ReadLine();
}
```

如果你没有包含 `finally` 块，那么如果遇到异常，收音机将不会关闭（这可能会或可能不会成为问题）。在更真实的场景中，当你需要释放对象、关闭文件或断开数据库连接（或其他操作）时，`finally` 块确保了进行适当清理的位置。

### 异常筛选器

当前版本的 C# 引入了一个新的（且完全可选的）子句，可以通过 `when` 关键字将其放置在 `catch` 作用域上。当你添加此子句时，你能够确保 `catch` 块内的语句仅在你的代码中某个条件成立时执行。此表达式必须计算为布尔值（`true` 或 `false`），并且可以通过在 `when` 定义本身中使用简单的代码语句或调用代码中的其他方法来获得。简而言之，这种方法允许你向异常逻辑添加“筛选器”。

首先，假设你为 `CarIsDeadException` 添加了几个自定义属性。

```csharp
public class CarIsDeadException : ApplicationException
{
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

```csharp
CarIsDeadException ex =
  new CarIsDeadException(string.Format("{0} 已过热！", PetName),
                         "你的脚太重了", DateTime.Now);
```

现在，考虑以下修改后的异常逻辑。这里，我为 `CarIsDeadException` 处理程序添加了一个 `when` 子句，以确保 `catch` 块永远不会在星期五执行（这是一个虚构的例子，但谁想让自己的汽车在周末抛锚呢？）。请注意，`when` 子句中的单个布尔语句必须用括号括起来（同时注意，你现在在此作用域中打印一条新消息，该消息仅在 `when` 条件为 `true` 时输出）。

```csharp
catch (CarIsDeadException e) when (e.ErrorTimeStamp.DayOfWeek != DayOfWeek.Friday)
{
  // 仅当 when 子句评估为 true 时，这行新代码才会打印。
  Console.WriteLine("捕获到汽车熄火异常！");
  Console.WriteLine(e.Message);
}
```

虽然你很可能在任何条件下都只为给定的错误设置一个 `catch` 子句，但正如你所见，新的 `when` 关键字允许你在响应运行时错误时进行更精细的控制。

### 使用 Visual Studio 调试未处理的异常

请注意，Visual Studio 提供了许多工具来帮助你调试未处理的自定义异常。再次假设你将 `Car` 对象的速度提升到了最大值，但这次没有费心将调用包装在 `try` 块中。

```csharp
Car myCar = new Car("Rusty", 90);
myCar.Accelerate(2000);
```

如果你在 Visual Studio 中启动调试会话（使用“调试”![image](img/image01665.jpeg) -> “开始调试”菜单选项），Visual Studio 会在抛出未捕获的异常时自动中断。更棒的是，你会看到一个窗口（参见图 7-2），其中显示了 `Message` 属性的值。

![9781484213339_Fig07-02.jpg](img/image01714.jpeg)

图 7-2. 使用 Visual Studio 调试未处理的自定义异常

![Image](img/image01664.jpeg) `注意` 如果你未能处理 .NET 基类库中方法抛出的异常，Visual Studio 调试器会在调用该问题方法的语句处中断。

如果单击“查看详细信息”链接，你将找到有关对象状态的详细信息（参见图 7-3）。

![9781484213339_Fig07-03.jpg](img/image01715.jpeg)

图 7-3. 查看异常详细信息

![Image](img/image01664.jpeg) `源代码` `ProcessMultipleExceptions` 项目包含在 `第 7 章` 子目录中。

## 总结

在本章中，你学习了结构化异常处理的作用。当一个方法需要向调用方发送错误对象时，它会通过 C# 的 `throw` 关键字分配、配置并抛出一个特定的 `System.Exception` 派生类型。调用方能够使用 C# 的 `catch` 关键字和可选的 `finally` 作用域来处理任何可能传入的异常。如所示，C# 6.0 现在支持使用可选的 `when` 关键字创建异常筛选器。

当你创建自己的自定义异常时，你最终会创建一个派生自 `System.ApplicationException` 的类类型，这表示从当前正在执行的应用程序抛出的异常。相比之下，派生自 `System.SystemException` 的错误对象表示由 CLR 抛出的关键（且致命的）错误。最后但同样重要的是，本章展示了 Visual Studio 中可用于创建自定义异常（遵循 .NET 最佳实践）以及调试异常的各种工具。

---

# 第 8 章 使用接口

本章将基于你对面向对象开发的现有理解，深入探讨基于接口的编程这一主题。你将学习如何定义和实现接口，并理解构建支持多种行为的类型所带来的好处。在此过程中，你还会研究一系列相关主题，例如获取接口引用、显式接口实现以及接口层次结构的构建。你还将研究 .NET 基类库中定义的许多标准接口。正如你将看到的，你的自定义类和结构可以自由地实现这些预定义接口，以支持多种有用的行为，例如对象克隆、对象枚举和对象排序。

## 理解接口类型

在开始本章之前，请允许我给出接口类型的正式定义。接口只不过是一组命名的抽象成员。回顾第 6 章，抽象方法是纯粹的协议，因为它们不提供默认实现。接口定义的特定成员取决于它所要建模的具体行为。换句话说，接口表达了一个给定的类或结构可能选择支持的行为。此外，正如你将在本章中看到的，一个类或结构可以根据需要支持任意数量的接口，从而（本质上）支持多种行为。

你可能已经猜到，.NET 基类库附带了大量预定义的接口类型，这些接口由各种类和结构实现。例如，正如你将在第 21 章中看到的，ADO.NET 附带了多个数据提供程序，允许你与特定的数据库管理系统进行通信。因此，在 ADO.NET 下，你有许多连接对象可供选择（`SqlConnection`、`OleDbConnection`、`OdbcConnection` 等）。此外，第三方数据库供应商（以及众多开源项目）提供了用于与大量其他数据库（MySQL、Oracle 等）通信的 .NET 库，所有这些库都包含实现这些接口的对象。

尽管每个连接类都有唯一的名称，定义在不同的命名空间中，并且（在某些情况下）打包在不同的程序集中，但所有连接类都实现了一个名为 `IDbConnection` 的公共接口。

```csharp
// IDbConnection 接口定义了所有连接对象支持的公共成员集。
public interface IDbConnection : IDisposable
{
   // 方法
   IDbTransaction BeginTransaction();
   IDbTransaction BeginTransaction(IsolationLevel il);
   void ChangeDatabase(string databaseName);
   void Close();
   IDbCommand CreateCommand();
   void Open();

   // 属性
   string ConnectionString { get; set;}
   int ConnectionTimeout { get; }
   string Database { get; }
   ConnectionState State { get; }
}
```

# 接口类型详解

![Image](img/image01664.jpeg) `注意` 按照惯例，.NET 接口以大写字母 `I` 作为前缀。当你创建自己的自定义接口时，最佳实践也是如此。

目前不必关心这些成员具体做什么的细节。只需理解 `IDbConnection` 接口定义了一组所有 ADO.NET 连接类共有的成员。鉴于此，你可以保证每个连接对象都支持诸如 `Open()`、`Close()`、`CreateCommand()` 等成员。此外，由于接口成员总是抽象的，每个连接对象都可以自由地以自己独特的方式实现这些方法。

在阅读本书剩余部分的过程中，你将接触到 .NET 基类库附带的数十个接口。正如你将看到的，这些接口可以在你自己的自定义类和结构上实现，以定义与框架紧密集成的类型。同样，一旦你理解了接口类型的用处，你肯定会找到构建自己接口的理由。

### 接口类型与抽象基类

根据你在第 6 章中的学习，接口类型可能看起来与抽象基类有些相似。回想一下，当一个类被标记为抽象时，它 *可以* 定义任意数量的抽象成员，以便为所有派生类型提供多态接口。然而，即使一个类确实定义了一组抽象成员，它也可以自由地定义任意数量的构造函数、字段数据、非抽象成员（带有实现）等等。相比之下，接口 *仅* 包含成员定义。

由抽象父类建立的多态接口有一个主要限制，即 *只有派生类型* 支持抽象父类定义的成员。然而，在较大的软件系统中，通常会开发多个类层次结构，这些层次结构除了 `System.Object` 之外没有共同的父类。由于抽象基类中的抽象成员仅适用于派生类型，因此你无法配置不同层次结构中的类型来支持相同的多态接口。举例来说，假设你定义了以下抽象类：

```csharp
public abstract class CloneableType
{
   // 只有派生类型可以支持此
   // "多态接口"。其他层次结构中的类
   // 无法访问此抽象成员。
   public abstract object Clone();
}
```

根据这个定义，只有扩展了 `CloneableType` 的成员才能支持 `Clone()` 方法。如果你创建了一组不扩展此基类的新类，则无法获得此多态接口。此外，你可能还记得 C# 不支持类的多重继承。因此，如果你想创建一个既是 `Car` 又是 `CloneableType` 的 `MiniVan`，你是无法做到的。

```csharp
// 不行！C# 不支持类的多重继承。
public class MiniVan : Car, CloneableType
{
}
```

正如你可能猜到的，接口类型可以解决这个问题。一旦定义了接口，它就可以被任何类或结构实现，无论其层次结构、命名空间或程序集如何（使用任何 .NET 编程语言编写）。正如你所见，接口是 `高度` 多态的。考虑定义在 `System` 命名空间中的标准 .NET 接口 `ICloneable`。此接口定义了一个名为 `Clone()` 的单一方法：

```csharp
public interface ICloneable
{
   object Clone();
}
```

如果你查阅 .NET Framework 4.6 SDK 文档，你会发现大量看似不相关的类型（`System.Array`、`System.Data.SqlClient.SqlConnection`、`System.OperatingSystem`、`System.String` 等）都实现了此接口。尽管这些类型没有共同的父类（除了 `System.Object`），但你可以通过 `ICloneable` 接口类型对它们进行多态处理。

例如，如果你有一个名为 `CloneMe()` 的方法，它接受一个 `ICloneable` 接口参数，那么你可以将任何实现了该接口的对象传递给此方法。考虑以下在名为 `ICloneableExample` 的控制台应用程序项目中定义的简单 `Program` 类：

```csharp
class Program
{
   static void Main(string[] args)
   {
     Console.WriteLine("***** 接口初探 *****\n");

     // 所有这些类都支持 ICloneable 接口。
     string myStr = "Hello";
     OperatingSystem unixOS = new OperatingSystem(PlatformID.Unix, new Version());
     System.Data.SqlClient.SqlConnection sqlCnn =
       new System.Data.SqlClient.SqlConnection();

     // 因此，它们都可以传入接受 ICloneable 类型参数的方法中。
     CloneMe(myStr);
     CloneMe(unixOS);
     CloneMe(sqlCnn);

     Console.ReadLine();
   }

   private static void CloneMe(ICloneable c)
   {
       // 克隆传入的对象并打印其名称。
       object theClone = c.Clone();
       Console.WriteLine("Your clone is a: {0}",
         theClone.GetType().Name);
   }
}
```

运行此应用程序时，每个类的类名会通过从 `System.Object` 继承的 `GetType()` 方法打印到控制台。如第 15 章所述，此方法（以及 .NET 反射服务）允许你在运行时了解任何类型的组成。无论如何，上述程序的输出如下所示：

```
***** A First Look at Interfaces *****
Your clone is a: String
Your clone is a: OperatingSystem
Your clone is a: SqlConnection
```

![Image](img/image01664.jpeg) `源代码` `ICloneableExample` 项目位于第 8 章子目录中。

抽象基类的另一个限制是 *每个派生类型* 都必须处理抽象成员集合并提供实现。要了解这个问题，请回想你在第 6 章中定义的形状层次结构。假设你在 `Shape` 基类中定义了一个名为 `GetNumberOfPoints()` 的新抽象方法，该方法允许派生类型返回渲染形状所需的点数。

```csharp
abstract class Shape
{
...
  // 每个派生类现在都必须支持此方法！
  public abstract byte GetNumberOfPoints();
}
```

显然，唯一有点的类是 `Hexagon`。然而，经过此更新，*每个* 派生类（`Circle`、`Hexagon` 和 `ThreeDCircle`）现在都必须提供此函数的具体实现，即使这样做毫无意义。同样，接口类型提供了一种解决方案。如果你定义一个表示“有点”行为的接口，你可以简单地将其插入 `Hexagon` 类型，而保持 `Circle` 和 `ThreeDCircle` 不变。

### 定义自定义接口

既然你已经更好地理解了接口类型的整体作用，让我们看一个定义和实现自定义接口的示例。首先，创建一个名为 `CustomInterface` 的新控制台应用程序项目。使用“项目”![image](img/image01665.jpeg)“添加现有项”菜单选项，插入你在第 6 章的 `Shapes` 示例中创建的包含形状类型定义的文件（或文件）（在本书的解决方案代码中为 `Shapes.cs`）。完成后，将定义以形状为中心的类型的命名空间重命名为 `CustomInterface`（只是为了避免在新项目中导入命名空间定义）。

```csharp
namespace CustomInterface
{
   // 在此处定义你的形状类型...
}
```

现在，使用“项目”![image](img/image01665.jpeg)“添加新项”菜单选项，向项目中插入一个名为 `IPointy` 的新接口，如图 8-1 所示。

![9781484213339_Fig08-01.jpg](img/image01716.jpeg)

图 8-1. 接口与类一样，可以在任何 `*.cs` 文件中定义

在语法层面上，接口是使用 C# `interface` 关键字定义的。与类不同，接口从不指定基类（甚至不指定 `System.Object`；但是，正如你将在本章后面看到的，接口可以指定基接口）。此外，接口的成员从不指定访问修饰符（因为所有接口成员都隐式地为 public 和 abstract）。为了开始，这里有一个用 C# 定义的自定义接口：

```csharp
// 此接口定义了“有点”的行为。
public interface IPointy
{
   // 隐式地为 public 和 abstract。
```

# 接口定义

```csharp
   byte GetNumberOfPoints();
}
```

请记住，当你定义接口成员时，你并未定义所讨论成员的作用域实现。接口是纯协议，因此从不定义实现（这由支持的类或结构负责）。因此，以下版本的 `IPointy` 会导致各种编译器错误：

```csharp
// 啊！错误百出！
public interface IPointy
{
   // 错误！接口不能有数据字段！
   public int numbOfPoints;

   // 错误！接口没有构造函数！
   public IPointy() { numbOfPoints = 0; }

   // 错误！接口不提供成员的实现！
   byte GetNumberOfPoints() { return numbOfPoints; }
}
```

无论如何，这个初始的 `IPointy` 接口定义了一个单一方法。然而，.NET 接口类型也能够定义任意数量的属性原型。例如，让我们更新 `IPointy` 接口，使用一个只读属性而不是传统的访问器方法。

```csharp
// 作为只读属性的“有点”行为。
public interface IPointy
{
   // 接口中的读写属性看起来像：
   // retType PropName { get; set; }
   //
   // 而接口中的只写属性将是：
   // retType PropName { set; }
   byte Points { get; }
}
```

![Image](img/image01664.jpeg) **注意** 接口类型还可以包含事件（参见第 10 章）和索引器（参见第 11 章）定义。

接口类型本身是相当无用的，因为它们只不过是一个命名的抽象成员集合。例如，你不能像分配类或结构那样分配接口类型。

```csharp
// 啊！分配接口类型是非法的。
static void Main(string[] args)
{
   IPointy p = new IPointy(); // 编译器错误！
}
```

接口在被类或结构实现之前，并没有多大用处。这里，`IPointy` 是一个表达“有点”行为的接口。这个想法很简单：形状层次结构中的某些类有点（例如 `Hexagon`），而其他类（例如 `Circle`）则没有。

## 实现接口

当一个类（或结构）选择通过支持接口来扩展其功能时，它通过在类型定义中使用逗号分隔的列表来实现。请注意，直接基类必须是冒号运算符后列出的第一项。当你的类类型直接从 `System.Object` 派生时，你可以自由地仅列出该类支持的接口（或接口），因为如果你不另行说明，C# 编译器会将你的类型从 `System.Object` 扩展。相关地，鉴于结构总是从 `System.ValueType` 派生（参见第 4 章），只需在结构定义后直接列出每个接口。思考以下示例：

```csharp
// 此类派生自 System.Object 并
// 实现单个接口。
public class Pencil : IPointy
{...}

// 此类也派生自 System.Object
// 并实现单个接口。
public class SwitchBlade : object, IPointy
{...}

// 此类派生自自定义基类
// 并实现单个接口。
public class Fork : Utensil, IPointy
{...}

// 此结构隐式派生自 System.ValueType 并
// 实现两个接口。
public struct PitchFork : ICloneable, IPointy
{...}
```

要理解的是，实现接口是一个全有或全无的命题。支持类型不能选择性地选择它将实现哪些成员。鉴于 `IPointy` 接口定义了一个单一的只读属性，这并不算太大的负担。然而，如果你正在实现一个定义了十个成员的接口（例如前面展示的 `IDbConnection` 接口），那么该类型现在负责充实所有十个抽象成员的细节。

在本例中，插入一个名为 `Triangle` 的新类类型，它“是一个”（is-a）`Shape` 并支持 `IPointy`。请注意，只读属性 `Points` 的实现只是返回了正确的点数（3）。

```csharp
// 名为 Triangle 的新 Shape 派生类。
class Triangle : Shape, IPointy
{
   public Triangle() { }
   public Triangle(string name) : base(name) { }

   public override void Draw()
   { Console.WriteLine("正在绘制 {0}（三角形）", PetName); }

   // IPointy 实现。
   public byte Points
   {
     get { return 3; }
   }
}
```

现在，更新你现有的 `Hexagon` 类型，使其也支持 `IPointy` 接口类型。

```csharp
// Hexagon 现在实现了 IPointy。
class Hexagon : Shape, IPointy
{
   public Hexagon(){ }
   public Hexagon(string name) : base(name){ }

   public override void Draw()
   { Console.WriteLine("正在绘制 {0}（六边形）", PetName); }

   // IPointy 实现。
   public byte Points
   {
     get { return 6; }
   }
}
```

到目前为止，总结一下，图 8-2 所示的 Visual Studio 类图使用流行的“棒棒糖”表示法展示了与 `IPointy` 兼容的类。再次注意，`Circle` 和 `ThreeDCircle` 没有实现 `IPointy`，因为这种行为对于这些特定类来说没有意义。

![9781484213339_Fig08-02.jpg](img/image01717.jpeg)

图 8-2. 形状层次结构，现在加入了接口

![Image](img/image01664.jpeg) **注意** 要在类设计器中显示或隐藏接口名称，请右键单击接口图标并选择“折叠”或“展开”选项。

## 在对象级别调用接口成员

现在你已经拥有了一些支持 `IPointy` 接口的类，接下来的问题是如何与这个新功能进行交互。与给定接口提供的功能进行交互的最直接方式是在对象级别直接调用其成员（前提是接口成员没有被显式实现；稍后在“显式接口实现”一节中会有更多细节）。例如，考虑以下 `Main()` 方法：

```csharp
static void Main(string[] args)
{
   Console.WriteLine("***** 接口乐趣多 *****\n");

   // 调用由 IPointy 定义的 Points 属性。
   Hexagon hex = new Hexagon();
   Console.WriteLine("点数: {0}", hex.Points);

   Console.ReadLine();
}
```

在这种特定情况下，这种方法运行良好，因为你很清楚 `Hexagon` 类型已经实现了所讨论的接口，因此拥有一个 `Points` 属性。然而，在其他时候，你可能无法确定给定类型支持哪些接口。例如，假设你有一个包含 50 个 `Shape` 兼容类型的数组，其中只有一部分支持 `IPointy`。显然，如果你试图在一个没有实现 `IPointy` 的类型上调用 `Points` 属性，将会收到一个错误。那么，如何动态地确定一个类或结构是否支持正确的接口呢？

在运行时确定一个类型是否支持特定接口的一种方法是使用显式强制转换。如果该类型不支持所请求的接口，你会收到一个 `InvalidCastException`。为了优雅地处理这种可能性，可以使用结构化异常处理，如下例所示：

```csharp
static void Main(string[] args)
{
...
  // 捕获可能的 InvalidCastException。
  Circle c = new Circle("Lisa");
  IPointy itfPt = null;
  try
  {
    itfPt = (IPointy)c;
    Console.WriteLine(itfPt.Points);
  }
  catch (InvalidCastException e)
  {
    Console.WriteLine(e.Message);
  }
  Console.ReadLine();
}
```

## 接口引用的获取与使用

虽然你可以使用 `try`/`catch` 逻辑并寄希望于一切顺利，但理想的做法是在调用接口成员之前就确定哪些接口是被支持的。让我们看看两种实现方法。

### 获取接口引用：`as` 关键字

你可以使用第 6 章介绍的 `as` 关键字来确定给定类型是否支持某个接口。如果该对象可以被视为指定的接口，你将获得一个指向该接口的引用。如果不能，你将收到一个 `null` 引用。因此，在继续操作之前，务必检查是否为 `null` 值。

```csharp
static void Main(string[] args)
{
    ...
    // 我们可以将 hex2 视为 IPointy 吗？
    Hexagon hex2 = new Hexagon("Peter");
    IPointy itfPt2 = hex2 as IPointy;
    if(itfPt2 != null)
        Console.WriteLine("点数: {0}", itfPt2.Points);
    else
        Console.WriteLine("哎呀！没有尖角...");
    Console.ReadLine();
}
```

请注意，当你使用 `as` 关键字时，无需使用 `try`/`catch` 逻辑，因为如果引用不为 `null`，你就知道正在调用一个有效的接口引用。

### 获取接口引用：`is` 关键字

你也可以使用 `is` 关键字（同样首次在第 6 章中讨论）来检查是否实现了某个接口。如果所讨论的对象与指定的接口不兼容，你将返回 `false` 值。另一方面，如果该类型与所讨论的接口兼容，你可以安全地调用其成员，而无需使用 `try`/`catch` 逻辑。

为了说明这一点，假设你有一个包含一些实现 `IPointy` 的成员的 `Shape` 类型数组。请注意，在下面这个经过改造的 `Main()` 方法中，你是如何使用 `is` 关键字来确定数组中的哪些项支持此接口的：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 接口乐趣多 *****\n");
    // 创建一个 Shape 数组。
    Shape[] myShapes = { new Hexagon(), new Circle(),
                         new Triangle("Joe"), new Circle("JoJo")} ;
    for(int i = 0; i < myShapes.Length; i++)
    {
        // 回想一下，Shape 基类定义了一个抽象的 Draw()
        // 成员，因此所有形状都知道如何绘制自己。
        myShapes[i].Draw();
        // 谁有尖角？
        if(myShapes[i] is IPointy)
            Console.WriteLine("-> 点数: {0}", ((IPointy) myShapes[i]).Points);
        else
            Console.WriteLine("-> {0} 没有尖角！", myShapes[i].PetName);
        Console.WriteLine();
    }
    Console.ReadLine();
}
```

输出如下：

```
***** 接口乐趣多 *****
正在绘制 NoName（六边形）
-> 点数: 6
正在绘制 NoName（圆形）
-> NoName 没有尖角！
正在绘制 Joe（三角形）
-> 点数: 3
正在绘制 JoJo（圆形）
-> JoJo 没有尖角！
```

### 接口作为参数

鉴于接口是有效的 .NET 类型，你可以构造将接口作为参数的方法，如本章前面的 `CloneMe()` 方法所示。对于当前示例，假设你定义了另一个名为 `IDraw3D` 的接口。

```csharp
// 模拟以惊人的 3D 效果渲染类型的能力。
public interface IDraw3D
{
    void Draw3D();
}
```

接下来，假设你的三个形状中的两个（`ThreeDCircle` 和 `Hexagon`）已被配置为支持这种新行为。

```csharp
// Circle 支持 IDraw3D。
class ThreeDCircle : Circle, IDraw3D
{
    ...
    public void Draw3D()
    { Console.WriteLine("正在以 3D 方式绘制圆形！"); }
}

// Hexagon 支持 IPointy 和 IDraw3D。
class Hexagon : Shape, IPointy, IDraw3D
{
    ...
    public void Draw3D()
    { Console.WriteLine("正在以 3D 方式绘制六边形！"); }
}
```

图 8-3 展示了更新后的 Visual Studio 类图。

![9781484213339_Fig08-03.jpg](img/image01718.jpeg)

图 8-3. 更新后的形状层次结构

如果你现在定义一个以 `IDraw3D` 接口为参数的方法，你可以有效地传入任何实现了 `IDraw3D` 的对象。（如果你尝试传入一个不支持必要接口的类型，将会收到一个编译时错误。）考虑在 `Program` 类中定义的以下方法：

```csharp
// 我会绘制任何支持 IDraw3D 的对象。
static void DrawIn3D(IDraw3D itf3d)
{
    Console.WriteLine("-> 正在绘制 IDraw3D 兼容类型");
    itf3d.Draw3D();
}
```

现在你可以测试 `Shape` 数组中的某个项是否支持这个新接口，如果支持，就将其传入 `DrawIn3D()` 方法进行处理。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 接口的乐趣 *****\n");
    Shape[] myShapes = { new Hexagon(), new Circle(),
                         new Triangle("Joe"), new Circle("JoJo") } ;
    for(int i = 0; i < myShapes.Length; i++)
    {
        ...
        // 我能以 3D 形式绘制你吗？
        if(myShapes[i] is IDraw3D)
            DrawIn3D((IDraw3D)myShapes[i]);
    }
}
```

以下是更新后应用程序的输出。请注意，只有 `Hexagon` 对象能以 3D 形式打印，因为 `Shape` 数组中的其他成员没有实现 `IDraw3D` 接口。

```
***** 接口的乐趣 *****
绘制无名 Hexagon
-> 点数: 6
-> 正在绘制 IDraw3D 兼容类型
以 3D 形式绘制 Hexagon！
绘制无名 Circle
-> 无名没有尖角！
绘制 Joe 的 Triangle
-> 点数: 3
绘制 JoJo 的 Circle
-> JoJo 没有尖角！
```

### 接口作为返回值

接口也可以用作方法的返回值。例如，你可以编写一个方法，该方法接收一个 `Shape` 对象数组，并返回对第一个支持 `IPointy` 的项的引用。

```csharp
// 此方法返回数组中第一个实现 IPointy 的对象。
static IPointy FindFirstPointyShape(Shape[] shapes)
{
    foreach (Shape s in shapes)
    {
        if (s is IPointy)
            return s as IPointy;
    }
    return null;
}
```

你可以像下面这样与此方法交互：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 接口的乐趣 *****\n");
    // 创建一个 Shape 数组。
    Shape[] myShapes = { new Hexagon(), new Circle(),
                         new Triangle("Joe"), new Circle("JoJo")};
    // 获取第一个有尖角的项。
    // 为了安全起见，在继续之前，你应该检查 firstPointyItem 是否为 null。
    IPointy firstPointyItem = FindFirstPointyShape(myShapes);
```

Console.WriteLine("该项有 {0} 个点", firstPointyItem.Points);

...

}

```

### 接口类型数组

回想一下，同一个接口可以被多种类型实现，即使它们不在同一个类层次结构中，并且除了 `System.Object` 之外没有共同的父类。这可以产生一些强大的编程结构。例如，假设你在当前项目中开发了三个新的类类型，分别模拟厨房用具（通过 `Knife` 和 `Fork` 类）和另一个模拟园艺设备（如 `PitchFork`）。请参考图 8-4。

![9781484213339_Fig08-04.jpg](img/image01719.jpeg)

图 8-4。回顾一下，接口可以“插入”到类层次结构中任何部分的任何类型中

如果你定义了 `PitchFork`、`Fork` 和 `Knife` 类型，那么你现在可以定义一个 `IPointy` 兼容对象的数组。鉴于这些成员都支持同一个接口，你可以遍历该数组，并将每个项视为 `IPointy` 兼容对象，而不管类层次结构的整体多样性如何。

```
static void Main(string[] args)
{
    ...

    // 此数组只能包含实现 IPointy 接口的类型。
    IPointy[] myPointyObjects = {new Hexagon(), new Knife(),
      new Triangle(), new Fork(), new PitchFork()};

    foreach(IPointy i in myPointyObjects)
        Console.WriteLine("对象有 {0} 个点。", i.Points);

    Console.ReadLine();
}
```

为了强调这个例子的重要性，请记住：当你拥有一个给定接口的数组时，该数组可以包含任何实现该接口的类或结构。

![Image](img/image01664.jpeg) `源代码` `CustomInterface` 项目位于 `第 8 章` 子目录中。

### 使用 Visual Studio 实现接口

尽管基于接口的编程是一种强大的技术，但实现接口可能需要大量的输入工作。鉴于接口是一组命名的抽象成员，你需要为支持该行为的*每个*类型上的*每个*接口方法输入定义和实现。因此，如果你想支持一个定义了总共五个方法和三个属性的接口，你需要处理所有八个成员（否则你将收到编译器错误）。

正如你所期望的，Visual Studio 支持各种工具，使实现接口的任务不那么繁重。通过一个简单的测试，在你的当前项目中插入一个名为 `PointyTestClass` 的最终类。当你向一个类类型添加诸如 `IPointy`（或任何接口）这样的接口时，你可能已经注意到，当你完成接口名称的输入（或者当你在代码窗口中将鼠标光标悬停在接口名称上时），第一个字母会带有下划线（正式称为*智能标记*）。当你单击智能标记时，将出现一个下拉列表，允许你实现该接口（参见图 8-5）。

![9781484213339_Fig08-05.jpg](img/image01720.jpeg)

图 8-5。使用 Visual Studio 实现接口

请注意，你看到了两个选项，第二个选项（显式接口实现）将在下一节中讨论。暂时先选择第一个选项，你会看到 Visual Studio 生成了供你更新的存根代码（请注意，默认实现会抛出一个 `System.NotImplementedException`，显然可以将其删除）。

```
namespace CustomInterface
{
    class PointyTestClass : IPointy
    {
        public byte Points
        {
            get { throw new NotImplementedException(); }
        }
    }
}
```

![Image](img/image01664.jpeg) `注意` Visual Studio 还支持提取接口重构，可从“快速操作”菜单的“提取接口”选项中获得。这允许你从现有的类定义中提取出一个新的接口定义。例如，你可能在编写一个类的过程中突然意识到，你可以将行为泛化为一个接口（从而为替代实现打开可能性）。

### 显式接口实现

正如本章前面所示，一个类或结构可以实现任意数量的接口。鉴于此，总是存在你实现的接口可能包含相同成员的可能性，因此需要处理名称冲突。为了说明解决此问题的各种方法，创建一个名为 `InterfaceNameClash` 的新控制台应用程序项目。现在设计三个接口，它们代表实现类型可以渲染其输出的各种位置。

```
// 将图像绘制到窗体。
public interface IDrawToForm
{
    void Draw();
}

// 绘制到内存中的缓冲区。
public interface IDrawToMemory
{
    void Draw();
}

// 渲染到打印机。
public interface IDrawToPrinter
{
    void Draw();
}
```

请注意，每个接口都定义了一个名为 `Draw()` 的方法，具有相同的签名（恰好没有参数）。如果你现在想在一个名为 `Octagon` 的类类型上支持所有这些接口，编译器将允许以下定义：

```
class Octagon : IDrawToForm, IDrawToMemory, IDrawToPrinter
{
    public void Draw()
    {
        // 共享的绘制逻辑。
        Console.WriteLine("正在绘制 Octagon...");
    }
}
```

尽管代码可以干净地编译，但你确实可能遇到一个问题。简而言之，提供 `Draw()` 方法的单一实现不允许你根据从 `Octagon` 对象获取的是哪个接口来采取独特的操作。例如，无论你获取哪个接口，以下代码都将调用相同的 `Draw()` 方法：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 接口名称冲突的乐趣 *****\n");

    // 所有这些调用都指向同一个
    // Draw() 方法！
    Octagon oct = new Octagon();

    IDrawToForm itfForm = (IDrawToForm)oct;
    itfForm.Draw();

    IDrawToPrinter itfPriner = (IDrawToPrinter)oct;
    itfPriner.Draw();

    IDrawToMemory itfMemory = (IDrawToMemory)oct;
    itfMemory.Draw();

    Console.ReadLine();
}
```

显然，将图像渲染到窗口所需的代码与渲染到网络打印机或内存区域所需的代码截然不同。当你实现多个具有相同成员的接口时，可以使用*显式接口实现*语法来解决这种名称冲突。请考虑对 `Octagon` 类型进行如下更新：

```csharp
class Octagon : IDrawToForm, IDrawToMemory, IDrawToPrinter
{
    // 将 Draw() 实现显式绑定
    // 到特定接口。
    void IDrawToForm.Draw()
    {
        Console.WriteLine("绘制到窗体...");
    }

    void IDrawToMemory.Draw()
    {
        Console.WriteLine("绘制到内存...");
    }

    void IDrawToPrinter.Draw()
    {
        Console.WriteLine("绘制到打印机...");
    }
}
```

如你所见，在显式实现接口成员时，通用模式分解如下：

```
返回类型 接口名.方法名(参数){}
```

请注意，使用此语法时，无需提供访问修饰符；显式实现的成员自动为私有。例如，以下语法是非法的：

```csharp
// 错误！没有访问修饰符！
public void IDrawToForm.Draw()
{
    Console.WriteLine("绘制到窗体...");
}
```

由于显式实现的成员始终是隐式私有的，因此这些成员不再从对象级别可用。实际上，如果你对 `Octagon` 类型应用点运算符，你会发现 IntelliSense 不会显示任何 `Draw()` 成员。正如预期的那样，你必须使用显式强制转换才能访问所需的功能。示例如下：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 接口名称冲突的乐趣 *****\n");
```

# C# 接口编程详解

## 接口类型转换与显式实现

```csharp
Octagon oct = new Octagon();

// 现在我们必须使用强制转换来访问 Draw()

// 成员。

IDrawToForm itfForm = (IDrawToForm)oct;

itfForm.Draw();

// 如果后续不需要使用接口变量，

// 可以使用简写符号。

((IDrawToPrinter)oct).Draw();

// 也可以使用 "is" 关键字。

if(oct is IDrawToMemory)

    ((IDrawToMemory)oct).Draw();

Console.ReadLine();

}
```

虽然这种语法在需要解决名称冲突时非常有用，但你也可以使用显式接口实现来简单地将更“高级”的成员隐藏在对象级别。这样，当对象用户应用点运算符时，用户将只看到类型整体功能的一个子集。然而，那些需要更高级行为的用户可以通过显式强制转换来提取所需的接口。

![Image](img/image01664.jpeg) `源代码` `InterfaceNameClash` 项目位于 `Chapter 8` 子目录中。

### 设计接口层次结构

接口可以排列成接口层次结构。与类层次结构类似，当一个接口扩展现有接口时，它会继承父接口（或多个父接口）定义的抽象成员。当然，与基于类的继承不同，派生接口永远不会继承真正的实现。相反，派生接口只是通过添加额外的抽象成员来扩展自身的定义。

当你想要扩展现有接口的功能而不破坏现有代码库时，接口层次结构非常有用。为了说明这一点，创建一个名为 `InterfaceHierarchy` 的新控制台应用程序项目。现在，让我们设计一组新的以渲染为中心的接口，使得 `IDrawable` 成为该族系的根。

```csharp
public interface IDrawable
{
   void Draw();
}
```

鉴于 `IDrawable` 定义了一个基本的绘制行为，你现在可以创建一个派生接口，通过添加以修改格式进行渲染的能力来扩展此接口。示例如下：

```csharp
public interface IAdvancedDraw : IDrawable
{
   void DrawInBoundingBox(int top, int left, int bottom, int right);
   void DrawUpsideDown();
}
```

根据此设计，如果一个类要实现 `IAdvancedDraw`，那么它现在需要实现继承链中定义的每个成员（具体来说，就是 `Draw()`、`DrawInBoundingBox()` 和 `DrawUpsideDown()` 方法）。

```csharp
public class BitmapImage : IAdvancedDraw
{
   public void Draw()
   {
     Console.WriteLine("绘制中...");
   }
   public void DrawInBoundingBox(int top, int left, int bottom, int right)
   {
     Console.WriteLine("在框中绘制...");
   }
   public void DrawUpsideDown()
   {
     Console.WriteLine("倒置绘制！");
   }
}
```

现在，当你使用 `BitmapImage` 时，你可以在对象级别调用每个方法（因为它们都是 `public` 的），也可以通过强制转换显式提取对每个支持接口的引用。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 简单的接口层次结构 *****");
  // 从对象级别调用。
  BitmapImage myBitmap = new BitmapImage();
   myBitmap.Draw();
   myBitmap.DrawInBoundingBox(10, 10, 100, 150);
   myBitmap.DrawUpsideDown();
  // 显式获取 IAdvancedDraw。
   IAdvancedDraw iAdvDraw = myBitmap as IAdvancedDraw;
   if(iAdvDraw != null)
     iAdvDraw.DrawUpsideDown();
   Console.ReadLine();
}
```

![Image](img/image01664.jpeg) `源代码` `InterfaceHierarchy` 项目位于 `Chapter 8` 子目录中。

## 接口类型的多重继承

与类类型不同，一个接口可以扩展多个基接口，这使你能够设计出一些强大且灵活的抽象。创建一个名为 `MIInterfaceHierarchy` 的新控制台应用程序项目。以下是另一组接口集合，它们模拟了各种渲染和形状抽象。请注意，`IShape` 接口同时扩展了 `IDrawable` 和 `IPrintable`。

```csharp
// 接口类型的多重继承是允许的。
interface IDrawable
{
   void Draw();
}

interface IPrintable
{
   void Print();
   void Draw(); // <-- 注意此处可能的名称冲突！
}

// 多重接口继承。没问题！
interface IShape : IDrawable, IPrintable
{
   int GetNumberOfSides();
}
```

图 8-6 展示了当前的接口层次结构。

![9781484213339_Fig08-06.jpg](img/image01721.jpeg)

**图 8-6**。与类不同，接口可以扩展多个接口类型

此时，关键问题是，如果你有一个支持 `IShape` 的类，它需要实现多少个方法？答案是：视情况而定。如果你想为 `Draw()` 方法提供一个简单的实现，你只需要提供三个成员，如下面的 `Rectangle` 类型所示：

```csharp
class Rectangle : IShape
{
   public int GetNumberOfSides()
   { return 4; }

   public void Draw()
   { Console.WriteLine("绘制中..."); }

   public void Print()
   { Console.WriteLine("打印中..."); }
}
```

如果你希望为每个 `Draw()` 方法提供特定的实现（在这种情况下这最有意义），你可以使用显式接口实现来解决名称冲突，如下面的 `Square` 类型所示：

```csharp
class Square : IShape
{
  // 使用显式实现来处理成员名称冲突。
  void IPrintable.Draw()
  {
    // 绘制到打印机...
  }

  void IDrawable.Draw()
  {
    // 绘制到屏幕...
  }

  public void Print()
  {
    // 打印...
  }

  public int GetNumberOfSides()
  { return 4; }
}
```

理想情况下，现在您应该对使用 C# 语法定义和实现自定义接口的过程感到更加得心应手了。老实说，基于接口的编程可能需要一段时间才能适应，因此如果您仍然感到有些困惑，这完全是正常反应。

但请注意，接口是 .NET 框架的一个基本方面。无论您正在开发哪种类型的应用程序（基于 Web 的、桌面 GUI、数据访问库等），使用接口都将是该过程的一部分。总结到目前为止的内容，请记住，在以下情况下，接口会非常有用：

*   您有一个单一的层次结构，其中只有一部分派生类型支持共同的行为。
*   您需要建模一种跨多个层次结构发现的共同行为，而这些层次结构除了`System.Object`之外没有共同的父类。

现在您已经深入了解了构建和实现自定义接口的具体细节，本章的其余部分将检查 .NET 基类库中包含的一些预定义接口。您将看到，您可以在自定义类型上实现标准的 .NET 接口，以确保它们无缝地集成到框架中。

![Image](img/image01664.jpeg) `源代码` `MIInterfaceHierarchy`项目位于`Chapter 8`子目录中。

## `IEnumerable`和`IEnumerator`接口

为了开始检查实现现有 .NET 接口的过程，让我们首先看看`IEnumerable`和`IEnumerator`的作用。回想一下，C# 支持一个名为`foreach`的关键字，它允许您遍历任何数组类型的内容。

# 使用 `foreach` 构造与 `IEnumerable` 接口

## 基本用法与扩展性

```csharp
// Iterate over an array of items.
int[] myArrayOfInts = {10, 20, 30, 40};
foreach(int i in myArrayOfInts)
{
   Console.WriteLine(i);
}
```

虽然看起来只有数组类型可以使用此构造，但事实是，任何支持名为 `GetEnumerator()` 方法的类型都可以被 `foreach` 构造评估。为了说明这一点，首先创建一个名为 `CustomEnumerator` 的新控制台应用程序项目。接下来，通过项目 ![image](img/image01665.jpeg) 添加现有项菜单选项，添加第 7 章的 `SimpleException` 示例中定义的 `Car.cs` 和 `Radio.cs` 文件。

![Image](img/image01664.jpeg) **注意** 您可能希望将包含 `Car` 和 `Radio` 类型的命名空间重命名为 `CustomEnumerator`，以避免在此新项目中导入 `CustomException` 命名空间。

## 创建 `Garage` 类

现在，插入一个名为 `Garage` 的新类，它将一组 `Car` 对象存储在 `System.Array` 中。

```csharp
// Garage contains a set of Car objects.
public class Garage
{
   private Car[] carArray = new Car[4];
   // Fill with some Car objects upon startup.
   public Garage()
   {
     carArray[0] = new Car("Rusty", 30);
     carArray[1] = new Car("Clunker", 55);
     carArray[2] = new Car("Zippy", 30);
     carArray[3] = new Car("Fred", 30);
   }
}
```

理想情况下，使用 `foreach` 构造遍历 `Garage` 对象的子项会很方便，就像遍历数据值数组一样。

```csharp
// This seems reasonable ...
public class Program
{
   static void Main(string[] args)
   {
     Console.WriteLine("***** Fun with IEnumerable / IEnumerator *****\n");
     Garage carLot = new Garage();
     // Hand over each car in the collection?
     foreach (Car c in carLot)
     {
         Console.WriteLine("{0} is going {1} MPH",
         c.PetName, c.CurrentSpeed);
     }
     Console.ReadLine();
   }
}
```

遗憾的是，编译器会通知您，`Garage` 类没有实现名为 `GetEnumerator()` 的方法。此方法由 `IEnumerable` 接口正式定义，该接口位于 `System.Collections` 命名空间中。

![Image](img/image01664.jpeg) **注意** 在第 9 章中，您将了解泛型和 `System.Collections.Generic` 命名空间的作用。您将看到，此命名空间包含 `IEnumerable/IEnumerator` 的泛型版本，它们提供了一种更类型安全的方式来遍历项。

## `IEnumerable` 和 `IEnumerator` 接口

支持此行为的类或结构表明它们能够向调用者（在此示例中为 `foreach` 关键字本身）公开包含的项。以下是此标准 .NET 接口的定义：

```csharp
// This interface informs the caller
// that the object’s items can be enumerated.
public interface IEnumerable
{
   IEnumerator GetEnumerator();
}
```

如您所见，`GetEnumerator()` 方法返回对另一个名为 `System.Collections.IEnumerator` 的接口的引用。此接口提供了允许调用者遍历由 `IEnumerable` 兼容容器包含的内部对象的基础结构。

```csharp
// This interface allows the caller to
// obtain a container’s items.
public interface IEnumerator
{
   bool MoveNext ();        // Advance the internal position of the cursor.
   object Current { get;}   // Get the current item (read-only property).
   void Reset ();           // Reset the cursor before the first member.
}
```

## 实现接口

如果您想更新 `Garage` 类型以支持这些接口，您可以走一条漫长的道路，手动实现每个方法。虽然您当然可以自由提供 `GetEnumerator()`、`MoveNext()`、`Current` 和 `Reset()` 的自定义版本，但有一种更简单的方法。由于 `System.Array` 类型（以及许多其他集合类）已经实现了 `IEnumerable` 和 `IEnumerator`，您可以简单地将请求委托给 `System.Array`，如下所示（请注意，您需要将 `System.Collections` 命名空间导入到您的代码文件中）：

```csharp
using System.Collections;
...
public class Garage : IEnumerable
{
   // System.Array already implements IEnumerator!
   private Car[] carArray = new Car[4];
   public Garage()
   {
     carArray[0] = new Car("FeeFee", 200);
     carArray[1] = new Car("Clunker", 90);
     carArray[2] = new Car("Zippy", 30);
     carArray[3] = new Car("Fred", 30);
   }
   public IEnumerator GetEnumerator()
   {
     // Return the array object’s IEnumerator.
     return carArray.GetEnumerator();
   }
}
```

更新您的 `Garage` 类型后，您就可以安全地在 C# `foreach` 构造中使用该类型。此外，鉴于 `GetEnumerator()` 方法已公开定义，对象用户也可以与 `IEnumerator` 类型交互。

```csharp
// Manually work with IEnumerator.
IEnumerator i = carLot.GetEnumerator();
i.MoveNext();
Car myCar = (Car)i.Current;
Console.WriteLine("{0} is going {1} MPH", myCar.PetName, myCar.CurrentSpeed);
```

但是，如果您希望从对象级别隐藏 `IEnumerable` 的功能，只需使用显式接口实现。

```csharp
IEnumerator IEnumerable.GetEnumerator()
{
   // Return the array object’s IEnumerator.
   return carArray.GetEnumerator();
}
```

通过这样做，普通的对象用户将找不到`Garage`的`GetEnumerator()`方法，而`foreach`构造将在需要时在后台获取该接口。

![Image](img/image01664.jpeg) `源代码` `CustomEnumerator`项目位于`Chapter 8`子目录中。

使用`yield`关键字构建迭代器方法

还有一种替代方法可以构建与`foreach`循环一起工作的类型，即通过*迭代器*。简而言之，*迭代器*是一个成员，它指定当通过`foreach`处理时，容器的内部项应如何返回。为了说明这一点，创建一个名为`CustomEnumeratorWithYield`的新控制台应用程序项目，并从上一个示例中插入`Car`、`Radio`和`Garage`类型（同样，如果您愿意，将命名空间定义重命名为当前项目）。现在，按如下方式改造当前的`Garage`类型：

```csharp
public class Garage : IEnumerable
{
   private Car[] carArray = new Car[4];
   ...
   // 迭代器方法。
   public IEnumerator GetEnumerator()
   {
     foreach (Car c in carArray)
     {
       yield return c;
     }
   }
}
```

请注意，此`GetEnumerator()`的实现使用内部的`foreach`逻辑遍历子项，并通过`yield return`语法将每个`Car`返回给调用方。`yield`关键字用于指定要返回给调用方`foreach`构造的值（或多个值）。当执行到`yield return`语句时，容器中的当前位置会被存储，下次调用迭代器时，执行会从该位置重新开始。

迭代器方法不一定要使用`foreach`关键字来返回其内容。也可以按如下方式定义此迭代器方法：

```csharp
public IEnumerator GetEnumerator()
{
   yield return carArray[0];
   yield return carArray[1];
   yield return carArray[2];
   yield return carArray[3];
}
```

在此实现中，请注意`GetEnumerator()`方法在每次遍历时都显式地向调用方返回一个新值。对于此示例而言，这样做意义不大，因为如果你向`carArray`成员变量添加更多对象，你的`GetEnumerator()`方法就会不同步。不过，当你希望从方法中返回本地数据以供`foreach`语法处理时，这种语法可能会很有用。

### 构建命名迭代器

同样值得注意的是，`yield`关键字从技术上讲可以在任何方法中使用，无论其名称如何。这些方法（技术上称为*命名迭代器*）的另一个独特之处在于它们可以接受任意数量的参数。在构建命名迭代器时，请注意该方法将返回`IEnumerable`接口，而不是预期的`IEnumerator`兼容类型。为了说明这一点，你可以将以下方法添加到`Garage`类型中：

```csharp
public IEnumerable GetTheCars(bool ReturnRevesed)
{
   // 按相反顺序返回项。
   if (ReturnRevesed)
   {
     for (int i = carArray.Length; i != 0; i--)
     {
       yield return carArray[i-1];
     }
   }
   else
   {
     // 按数组中的顺序返回项。
     foreach (Car c in carArray)
     {
      yield return c;
     }
   }
}
```

请注意，如果传入参数值为`true`，这个新方法允许调用方按顺序以及相反顺序获取子项。现在你可以像这样与你的新方法进行交互：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 使用 Yield 关键字的乐趣 *****\n");
  Garage carLot = new Garage();
  // 使用 GetEnumerator() 获取项。
  foreach (Car c in carLot)
  {
    Console.WriteLine("{0} 正以 {1} MPH 的速度行驶",
      c.PetName, c.CurrentSpeed);
  }
  Console.WriteLine();
  // 使用命名迭代器获取项（相反顺序！）。
  foreach (Car c in carLot.GetTheCars(true))
  {
    Console.WriteLine("{0} 正以 {1} MPH 的速度行驶",
      c.PetName, c.CurrentSpeed);
  }
  Console.ReadLine();
}
```

你可能同意，命名迭代器是有用的构造，因为单个自定义容器可以定义多种方式来请求返回的集合。

因此，总结一下关于构建可枚举对象的讨论，请记住，要使自定义类型能够与C#的`foreach`关键字一起使用，容器必须定义一个名为`GetEnumerator()`的方法，该方法已由`IEnumerable`接口类型正式定义。此方法的实现通常通过简单地将其委托给持有子对象的内部成员来完成；然而，也可以使用`yield return`语法来提供多个“命名迭代器”方法。

![Image](img/image01664.jpeg) `源代码` `CustomEnumeratorWithYield`项目位于`Chapter 8`子目录中。

## ICloneable 接口

你可能还记得`第 6 章`中，`System.Object`定义了一个名为`MemberwiseClone()`的方法。此方法用于获取当前对象的*浅拷贝*。对象用户不能直接调用此方法，因为它是受保护的。然而，在*克隆*过程中，给定对象可以自己调用此方法。为了说明这一点，创建一个名为`CloneablePoint`的新控制台应用程序项目，该项目定义一个名为`Point`的类。

```csharp
// 一个名为 Point 的类。
public class Point
{
   public int X {get; set;}
   public int Y {get; set;}
   public Point(int xPos, int yPos) { X = xPos; Y = yPos;}
   public Point(){}
   // 重写 Object.ToString()。
   public override string ToString()
   { return string.Format("X = {0}; Y = {1}", X, Y ); }
}
```

根据你已经了解的关于引用类型和值类型的知识（参见`第 4 章`），你意识到如果将某个引用变量赋值给另一个，那么这两个引用指向内存中的同一个对象。因此，以下赋值操作会导致两个引用指向堆上的同一个`Point`对象；使用任一引用进行的修改都会影响堆上的同一个对象：

```csharp
static void Main(string[] args)
{
   Console.WriteLine("***** 对象克隆的乐趣 *****\n");
   // 两个引用指向同一个对象！
   Point p1 = new Point(50, 50);
   Point p2 = p1;
   p2.X = 0;
   Console.WriteLine(p1);
   Console.WriteLine(p2);
   Console.ReadLine();
}
```

当你希望让你的自定义类型能够向调用方返回自身的相同副本时，你可以实现标准的`ICloneable`接口。如本章开头所示，此类型定义了一个名为`Clone()`的方法。

```csharp
public interface ICloneable
{
   object Clone();
}
```

显然，`Clone()`方法的实现因类而异。然而，基本功能往往是相同的：将成员变量的值复制到相同类型的新对象实例中，并将其返回给用户。为了说明这一点，请思考对`Point`类的以下更新：

```csharp
// Point 现在支持“可克隆性”。
public class Point : ICloneable
{
   public int X { get; set; }
```

# 对象克隆详解

通过这种方式，你可以创建 `Point` 类型的精确独立副本，如下代码所示：

```csharp
static void Main(string[] args)
{
   Console.WriteLine("***** 对象克隆的乐趣 *****\n");
   // 注意 Clone() 返回一个普通的 object 类型。
   // 你必须执行显式转换才能获取派生类型。
   Point p3 = new Point(100, 100);
   Point p4 = (Point)p3.Clone();
   // 更改 p4.X（这不会改变 p3.X）。
   p4.X = 0;
   // 打印每个对象。
   Console.WriteLine(p3);
   Console.WriteLine(p4);
   Console.ReadLine();
}
```

虽然 `Point` 的当前实现符合要求，但你可以稍微简化一下。由于 `Point` 类型不包含任何内部引用类型变量，你可以将 `Clone()` 方法的实现简化为如下形式：

```csharp
public object Clone()
{
   // 逐个成员复制 Point 的每个字段。
   return this.MemberwiseClone();
}
```

但请注意，如果 `Point` 确实包含任何引用类型成员变量，`MemberwiseClone()` 将复制对这些对象的引用（即*浅拷贝*）。如果你希望支持真正的*深拷贝*，则需要在克隆过程中创建任何引用类型变量的新实例。接下来让我们看一个例子。

## 一个更复杂的克隆示例

现在假设 `Point` 类包含一个类型为 `PointDescription` 的引用类型成员变量。该类维护点的友好名称以及一个表示为 `System.Guid` 的标识号（全局唯一标识符 [GUID] 是一个统计上唯一的 128 位数字）。以下是实现代码：

```csharp
// This class describes a point.
public class PointDescription
{
   public string PetName {get; set;}
   public Guid PointID {get; set;}

   public PointDescription()
   {
       PetName = "No-name";
       PointID = Guid.NewGuid();
   }
}
```

对 `Point` 类本身的初始更新包括修改 `ToString()` 以考虑这些新的状态数据，以及定义和创建 `PointDescription` 引用类型。为了允许外部世界为 `Point` 设置一个友好名称，你还更新了传递给重载构造函数的参数。

```csharp
public class Point : ICloneable
{
   public int X { get; set; }
   public int Y { get; set; }
   public PointDescription desc = new PointDescription();

   public Point(int xPos, int yPos, string petName)
   {
       X = xPos; Y = yPos;
       desc.PetName = petName;
   }
   public Point(int xPos, int yPos)
   {
       X = xPos; Y = yPos;
   }
   public Point() { }

   // Override Object.ToString().
   public override string ToString()
   {
       return string.Format("X = {0}; Y = {1}; Name = {2};\nID = {3}\n",
       X, Y, desc.PetName, desc.PointID);
   }

   // Return a copy of the current object.
   public object Clone()
   { return this.MemberwiseClone(); }
}
```

请注意，你尚未更新 `Clone()` 方法。因此，当对象用户使用当前实现请求克隆时，将执行浅拷贝（逐成员复制）。为了说明这一点，假设你已按如下方式更新了 `Main()`：

```csharp
static void Main(string[] args)
{
   Console.WriteLine("***** Fun with Object Cloning *****\n");
   Console.WriteLine("Cloned p3 and stored new Point in p4");
   Point p3 = new Point(100, 100, "Jane");
   Point p4 = (Point)p3.Clone();

   Console.WriteLine("Before modification:");
   Console.WriteLine("p3: {0}", p3);
   Console.WriteLine("p4: {0}", p4);
   p4.desc.PetName = "My new Point";
   p4.X = 9;

   Console.WriteLine("\nChanged p4.desc.petName and p4.X");
   Console.WriteLine("After modification:");
   Console.WriteLine("p3: {0}", p3);
   Console.WriteLine("p4: {0}", p4);
   Console.ReadLine();
}
```

在以下输出中请注意，虽然值类型确实已被更改，但内部引用类型保持了相同的值，因为它们“指向”内存中的同一对象（具体来说，请注意两个对象的友好名称现在都是“My new Point”）。

```
***** Fun with Object Cloning *****

Cloned p3 and stored new Point in p4
Before modification:
p3: X = 100; Y = 100; Name = Jane;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509

p4: X = 100; Y = 100; Name = Jane;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509

Changed p4.desc.petName  and p4.X
After modification:
p3: X = 100; Y = 100; Name = My new Point;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509

p4: X = 9; Y = 100; Name = My new Point;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
```

为了让你的 `Clone()` 方法对内部引用类型进行完整的深拷贝，你需要配置由 `MemberwiseClone()` 返回的对象，以考虑当前点的名称（`System.Guid` 类型实际上是一个结构体，因此数值数据确实被复制了）。以下是一种可能的实现：

## 克隆对象

```csharp
// Now we need to adjust for the PointDescription member.
public object Clone()
{
   // First get a shallow copy.
   Point newPoint = (Point)this.MemberwiseClone();

   // Then fill in the gaps.
   PointDescription currentDesc = new PointDescription();
   currentDesc.PetName = this.desc.PetName;
   newPoint.desc = currentDesc;
   return newPoint;
}
```

如果你再次运行应用程序并查看输出（如下所示），你会看到从 `Clone()` 返回的 `Point` 确实复制了其内部引用类型成员变量（请注意，`p3` 和 `p4` 的友好名称现在是唯一的）。

```
***** Fun with Object Cloning *****

Cloned p3 and stored new Point in p4
Before modification:
p3: X = 100; Y = 100; Name = Jane;
ID = 51f64f25-4b0e-47ac-ba35-37d263496406

p4: X = 100; Y = 100; Name = Jane;
ID = 0d3776b3-b159-490d-b022-7f3f60788e8a

Changed p4.desc.petName  and p4.X
After modification:
p3: X = 100; Y = 100; Name = Jane;
ID = 51f64f25-4b0e-47ac-ba35-37d263496406

p4: X = 9; Y = 100; Name = My new Point;
ID = 0d3776b3-b159-490d-b022-7f3f60788e8a
```

总结克隆过程，如果你有一个只包含值类型的类或结构体，请使用 `MemberwiseClone()` 实现你的 `Clone()` 方法。但是，如果你有一个维护其他引用类型的自定义类型，你可能需要创建一个新对象，该对象考虑每个引用类型成员变量，以获得“深拷贝”。

![Image](img/image01664.jpeg) **源代码** `CloneablePoint` 项目位于 `Chapter 8` 子目录中。

## IComparable 接口

`System.IComparable` 接口指定了一种行为，允许对象基于某个指定的键进行排序。以下是正式定义：

```csharp
// This interface allows an object to specify its
// relationship between other like objects.
public interface IComparable
{
   int CompareTo(object o);
}
```

![Image](img/image01664.jpeg) **注意** 该接口的泛型版本（`IComparable<T>`）提供了一种更类型安全的方式来处理对象之间的比较。你将在 `Chapter 9` 中学习泛型。

假设你有一个名为 `ComparableCar` 的新控制台应用程序项目，该项目按如下方式更新了 `Chapter 7` 中的 `Car` 类（请注意，你基本上只是添加了一个新属性来表示每辆车的唯一 ID 以及一个修改后的构造函数）：

```csharp
public class Car
{
...
   public int CarID {get; set;}
   public Car(string name, int currSp, int id)
   {
       CurrentSpeed = currSp;
       PetName = name;
       CarID = id;
   }
   ...
}
```

现在假设你有一个如下的 `Car` 对象数组：

```csharp
static void Main(string[] args)
{
   Console.WriteLine("***** Fun with Object Sorting *****\n");

   // Make an array of Car objects.
   Car[] myAutos = new Car[5];
   myAutos[0] = new Car("Rusty", 80, 1);
   myAutos[1] = new Car("Mary", 40, 234);
   myAutos[2] = new Car("Viper", 40, 34);
   myAutos[3] = new Car("Mel", 40, 4);
   myAutos[4] = new Car("Chucky", 40, 5);

   Console.ReadLine();
}
```

`System.Array` 类定义了一个名为 `Sort()` 的静态方法。当你对内部类型（`int`、`short`、`string` 等）的数组调用此方法时，你可以按数字/字母顺序对数组中的项进行排序，因为这些内部数据类型实现了 `IComparable`。但是，如果你将 `Car` 类型的数组发送给 `Sort()` 方法，如下所示，会发生什么？

```csharp
// Sort my cars? Not yet!
Array.Sort(myAutos);
```

如果你运行此测试，将会得到一个运行时异常，因为 `Car` 类不支持必要的接口。当你构建自定义类型时，可以实现 `IComparable` 以允许对你的类型数组进行排序。当你充实 `CompareTo()` 的细节时，将由你来决定排序操作的基础是什么。对于 `Car` 类型，内部的 `CarID` 似乎是合乎逻辑的候选。

```csharp
// Car 的迭代可以基于 CarID 进行排序。
public class Car : IComparable
{
...
   // IComparable 实现。
   int IComparable.CompareTo(object obj)
   {
     Car temp = obj as Car;
     if (temp != null)
     {
        if (this.CarID > temp.CarID)
          return 1;
        if (this.CarID < temp.CarID)
          return -1;
        else
          return 0;
     }
     else
       throw new ArgumentException("参数不是 Car 类型！");
   }
}
```

如你所见，`CompareTo()` 背后的逻辑是基于特定的数据点，将传入对象与当前实例进行比较。`CompareTo()` 的返回值用于判断当前类型是小于、大于还是等于与之比较的对象（参见表 8-1）。

表 8-1. `CompareTo()` 返回值

| `CompareTo()` 返回值 | 描述 |
| --- | --- |
| 任何小于零的数 | 当前实例在排序顺序中位于指定对象之前。 |
| 零 | 当前实例等于指定对象。 |
| 任何大于零的数 | 当前实例在排序顺序中位于指定对象之后。 |

鉴于 C# 的 `int` 数据类型（它只是 CLR `System.Int32` 的简写符号）实现了 `IComparable`，你可以简化之前的 `CompareTo()` 实现。你可以将 `Car` 的 `CompareTo()` 实现如下：

```csharp
int IComparable.CompareTo(object obj)
{
   Car temp = obj as Car;
   if (temp != null)
     return this.CarID.CompareTo(temp.CarID);
   else
     throw new ArgumentException("参数不是 Car 类型！");
}
```

无论采用哪种方式，为了让你的 `Car` 类型理解如何与同类对象进行比较，你可以编写以下用户代码：

```markdown
# 练习 IComparable 接口

```csharp
// 练习 IComparable 接口。
static void Main(string[] args)
{
   // 创建一个 Car 对象数组。
...
   // 显示当前数组。
   Console.WriteLine("以下是未排序的汽车集合：");
   foreach(Car c in myAutos)
     Console.WriteLine("{0} {1}", c.CarID, c.PetName);

// 现在，使用 IComparable 对它们进行排序！
   Array.Sort(myAutos);
   Console.WriteLine();

// 显示排序后的数组。
   Console.WriteLine("以下是已排序的汽车集合：");
   foreach(Car c in myAutos)
     Console.WriteLine("{0} {1}", c.CarID, c.PetName);
   Console.ReadLine();
}
```

以下是前面 `Main()` 方法的输出：

```
***** 对象排序乐趣多 *****

以下是未排序的汽车集合：
1 Rusty
234 Mary
34 Viper
4 Mel
5 Chucky

以下是已排序的汽车集合：
1 Rusty
4 Mel
5 Chucky
34 Viper
234 Mary
```

## 使用 `IComparer` 指定多种排序顺序

在这个版本的 `Car` 类型中，你使用了汽车的 ID 作为排序顺序的基础。另一种设计可能使用汽车的昵称作为排序算法的基础（按字母顺序列出汽车）。现在，如果你想要构建一个既能按 ID 排序*又能*按昵称排序的 `Car`，该怎么办？如果你对这种行为感兴趣，你需要熟悉另一个名为 `IComparer` 的标准接口，它定义在 `System.Collections` 命名空间中，如下所示：

```csharp
// 比较两个对象的通用方法。
interface IComparer
{
   int Compare(object o1, object o2);
}
```

![Image](img/image01664.jpeg) **注意** 此接口的泛型版本（`IComparer<T>`）提供了一种更类型安全的方式来处理对象之间的比较。你将在第 9 章中学习泛型。

与 `IComparable` 接口不同，`IComparer` 通常*不*在你试图排序的类型（即 `Car`）上实现。相反，你在任意数量的辅助类上实现此接口，每个排序顺序（昵称、汽车 ID 等）对应一个辅助类。目前，`Car` 类型已经知道如何根据内部汽车 ID 与其他汽车进行比较。因此，允许对象用户按昵称对 `Car` 对象数组进行排序，需要一个实现 `IComparer` 的额外辅助类。代码如下（确保在代码文件中导入 `System.Collections` 命名空间）：

```csharp
// 此辅助类用于按昵称对 Car 数组进行排序。
public class PetNameComparer : IComparer
{
   // 测试每个对象的昵称。
   int IComparer.Compare(object o1, object o2)
   {

Car t1 = o1 as Car;
   Car t2 = o2 as Car;
   if(t1 != null && t2 != null)
      return String.Compare(t1.PetName, t2.PetName);
   else
     throw new ArgumentException("参数不是 Car 类型！");
   }
}
```

对象用户代码能够使用这个辅助类。`System.Array` 有多个重载的 `Sort()` 方法，其中一个恰好接受一个实现 `IComparer` 的对象。

```csharp
static void Main(string[] args)
{
...
   // 现在按昵称排序。
   Array.Sort(myAutos, new PetNameComparer());

// 输出排序后的数组。
   Console.WriteLine("按昵称排序：");
   foreach(Car c in myAutos)
     Console.WriteLine("{0} {1}", c.CarID, c.PetName);
...
}
```

### 自定义属性和自定义排序类型

值得指出的是，你可以使用自定义静态属性来帮助对象用户按特定数据点对 `Car` 类型进行排序。假设 `Car` 类添加了一个名为 `SortByPetName` 的静态只读属性，该属性返回一个实现 `IComparer` 接口的对象实例（在本例中为 `PetNameComparer`；确保导入 `System.Collections`）。

```csharp
// 我们现在支持一个自定义属性来返回
// 正确的 IComparer 接口。
public class Car : IComparable
{
   ...
   // 返回 PetNameComparer 的属性。
   public static IComparer SortByPetName
   { get { return (IComparer)new PetNameComparer(); } }
}
```

现在，对象用户代码可以通过强关联的属性按昵称排序，而不必“必须知道”使用独立的 `PetNameComparer` 类类型。

```csharp
// 按昵称排序变得更简洁了。
Array.Sort(myAutos, Car.SortByPetName);
```

![Image](img/image01664.jpeg) **源代码** `ComparableCar` 项目位于 `Chapter 8` 子目录中。

理想情况下，此时你不仅理解了如何定义和实现自己的接口，还理解了它们的实用性。可以肯定的是，接口存在于每个主要的 .NET 命名空间中，并且你将在本书的其余部分继续使用各种标准接口。

## 总结

接口可以定义为*抽象成员*的命名集合。由于接口不提供任何实现细节，通常将接口视为给定类型可能支持的一种行为。当两个或多个类实现相同的接口时，你可以以相同的方式对待每种类型（基于接口的多态性），即使这些类型定义在独特的类层次结构中。

C# 提供了 `interface` 关键字，允许你定义新接口。如你所见，一个类型可以使用逗号分隔的列表支持任意数量的接口。此外，允许构建从多个基接口派生的接口。

除了构建自定义接口之外，.NET 库还定义了许多标准（即框架提供的）接口。如你所见，你可以自由构建实现这些预定义接口的自定义类型，以获得许多理想的特性，例如克隆、排序和枚举。

# 第四部分

![image](img/image01666.jpeg)

## 高级 C# 编程

# 第 9 章

![image](img/image01666.jpeg)

## 集合与泛型
```