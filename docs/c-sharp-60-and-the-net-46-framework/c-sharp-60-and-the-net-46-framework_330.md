# 启用多播



回忆一下，.NET 委托具有内置的*多播*能力。换句话说，一个委托对象可以维护一个要调用的方法列表，而不仅仅是单个方法。当你想要向委托对象添加多个方法时，只需使用重载的`+=`运算符，而不是直接赋值。为了在`Car`类上启用多播，你可以像这样更新`RegisterWithCarEngine()`方法：

```csharp
public class Car
{
  // Now with multicasting support!
  // Note we are now using the += operator, not
  // the assignment operator (=).
  public void RegisterWithCarEngine(CarEngineHandler methodToCall)
  {
    listOfHandlers += methodToCall;
  }
...
}
```

当你在委托对象上使用`+=`运算符时，编译器会将其解析为对静态`Delegate.Combine()`方法的调用。实际上，你可以直接调用`Delegate.Combine()`；然而，`+=`运算符提供了一种更简单的替代方案。无需修改你当前的`RegisterWithCarEngine()`方法，但这里有一个使用`Delegate.Combine()`而不是`+=`运算符的示例：

```csharp
public void RegisterWithCarEngine( CarEngineHandler methodToCall )
{
  if (listOfHandlers == null)
    listOfHandlers = methodToCall;
  else
    Delegate.Combine(listOfHandlers, methodToCall);
}
```

无论如何，调用者现在可以为同一个回调通知注册多个目标。这里，第二个处理程序将传入的消息打印为大写，仅用于展示目的：

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Delegates as event enablers *****\n");

    // First, make a Car object.
    Car c1 = new Car("SlugBug", 100, 10);

    // Register multiple targets for the notifications.
    c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));
    c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent2));

    // Speed up (this will trigger the events).
    Console.WriteLine("***** Speeding up *****");
    for (int i = 0; i < 6; i++)
      c1.Accelerate(20);
    Console.ReadLine();
  }
  // We now have TWO methods that will be called by the Car
  // when sending notifications.
  public static void OnCarEngineEvent(string msg)
  {
    Console.WriteLine("\n***** Message From Car Object *****");
    Console.WriteLine("=> {0}", msg);
    Console.WriteLine("***********************************\n");
  }

  public static void OnCarEngineEvent2(string msg)
  {
    Console.WriteLine("=> {0}", msg.ToUpper());
  }
}
```

## 从委托的调用列表中移除目标

`Delegate`类还定义了一个静态的`Remove()`方法，允许调用者动态地从委托对象的调用列表中移除一个方法。这使得调用者可以在运行时轻松地“取消订阅”某个通知。虽然你可以直接在代码中调用`Delegate.Remove()`，但 C#开发者可以使用`-=`运算符作为一种便捷的简写符号。让我们向`Car`类添加一个新方法，允许调用者从调用列表中移除一个方法。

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

通过对`Car`类进行当前更新，你可以通过如下更新`Main()`来停止接收第二个处理程序的引擎通知：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Delegates as event enablers *****\n");

  // First, make a Car object.
  Car c1 = new Car("SlugBug", 100, 10);
  c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));

  // This time, hold onto the delegate object,
  // so we can unregister later.
  Car.CarEngineHandler handler2 = new Car.CarEngineHandler(OnCarEngineEvent2);
  c1.RegisterWithCarEngine(handler2);

  // Speed up (this will trigger the events).
  Console.WriteLine("***** Speeding up *****");
  for (int i = 0; i < 6; i++)
    c1.Accelerate(20);

  // Unregister from the second handler.
  c1.UnRegisterWithCarEngine(handler2);

  // We won't see the "uppercase" message anymore!
  Console.WriteLine("***** Speeding up *****");
  for (int i = 0; i < 6; i++)
    c1.Accelerate(20);

  Console.ReadLine();
}
```

`Main()`中的一个区别是，这次你创建了一个`Car.CarEngineHandler`对象并将其存储在一个局部变量中，以便稍后可以使用此对象取消注册通知。因此，当你第二次加速`Car`对象时，你将不再看到传入消息数据的大写版本，因为你已从委托的调用列表中移除了这个目标。

![Image](img/image01664.jpeg) **源代码** `CarDelegate`项目位于`第 10 章`子目录中。

## 方法组转换语法

在之前的`CarDelegate`示例中，你显式创建了`Car.CarEngineHandler`委托对象的实例来注册和取消注册引擎通知。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Delegates as event enablers *****\n");

  Car c1 = new Car("SlugBug", 100, 10);
  c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));

  Car.CarEngineHandler handler2 =
      new Car.CarEngineHandler(OnCarEngineEvent2);
  c1.RegisterWithCarEngine(handler2);
...
}
```

可以肯定的是，如果你需要调用`MulticastDelegate`或`Delegate`的任何继承成员，手动创建委托变量是最直接的方法。然而，在大多数情况下，你实际上并不需要持有委托对象。相反，你通常只需要使用委托对象将方法名称作为构造函数参数传入。

作为一种简化，C#提供了一种称为*方法组转换*的快捷方式。此功能允许你在调用接受委托作为参数的方法时，直接提供方法名称，而不是委托对象。

![Image](img/image01664.jpeg) **注意** 正如你将在本章后面看到的，你也可以使用方法组转换语法来简化如何注册 C#事件。

为了说明这一点，创建一个名为`CarDelegateMethodGroupConversion`的新控制台应用程序项目，并插入你在`CarDelegate`项目中定义的包含`Car`类的文件（并将`Car.cs`文件中的命名空间名称更新为与你新的命名空间名称匹配）。现在，考虑以下`Program`类，它使用方法组转换来注册和取消注册引擎通知：

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Method Group Conversion *****\n");
    Car c1 = new Car();

    // Register the simple method name.
    c1.RegisterWithCarEngine(CallMeHere);

    Console.WriteLine("***** Speeding up *****");
    for (int i = 0; i < 6; i++)
      c1.Accelerate(20);

    // Unregister the simple method name.
    c1.UnRegisterWithCarEngine(CallMeHere);

    // No more notifications!
    for (int i = 0; i < 6; i++)
      c1.Accelerate(20);

    Console.ReadLine();
  }

  static void CallMeHere(string msg)
  {
    Console.WriteLine("=> Message from Car: {0}", msg);
  }
}
```

请注意，你没有直接分配关联的委托对象，而是简单地指定了一个与委托期望签名匹配的方法（在本例中，是一个返回`void`并接受单个`string`的方法）。需要理解的是，C#编译器仍然在确保类型安全。因此，如果`CallMeHere()`方法没有接受一个`string`并返回`void`，你将收到一个编译器错误。

![Image](img/image01664.jpeg) **源代码** `CarDelegateMethodGroupConversion`项目位于`第 10 章`子目录中。

## 理解泛型委托



在上一章中，我提到 C# 允许你定义泛型委托类型。例如，假设你想定义一个委托类型，它可以调用任何返回 `void` 并接收单个参数的方法。如果所讨论的参数可能不同，你可以使用类型参数对此进行建模。为了说明这一点，请考虑在一个名为 `GenericDelegate` 的新控制台应用程序项目中的以下代码：

```
namespace GenericDelegate
{
  // 这个泛型委托可以表示任何返回 void 并接受单个类型为 T 的参数的方法。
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

请注意，`MyGenericDelegate<T>` 定义了一个类型参数，该参数表示要传递给委托目标的参数。创建此类型的实例时，需要指定类型参数的值以及委托将调用的方法的名称。因此，如果你指定了字符串类型，则需要向目标方法发送一个字符串值。

```
// 创建一个 MyGenericDelegate<T> 的实例，其中 string 作为类型参数。
MyGenericDelegate<string> strTarget =
  new MyGenericDelegate<string>(StringTarget);
strTarget("一些字符串数据");
```

鉴于 `strTarget` 对象的格式，`StringTarget()` 方法现在必须接受一个字符串作为参数。

```
static void StringTarget(string arg)
{
  Console.WriteLine("大写形式的参数是: {0}", arg.ToUpper());
}
```

![Image](img/image01664.jpeg) **源代码** `GenericDelegate` 项目位于 `第 10 章` 子目录中。

## 泛型 `Action<>` 和 `Func<>` 委托

在本章中，你已经看到，当你想在应用程序中使用委托来实现回调时，通常遵循以下步骤：

*   定义一个与所指向方法格式匹配的自定义委托。
*   创建自定义委托的实例，将方法名称作为构造函数参数传入。
*   通过对委托对象调用 `Invoke()` 来间接调用该方法。

当你采用这种方法时，通常会得到许多自定义委托，这些委托可能永远不会在当前任务之外被使用（例如，`MyGenericDelegate<T>`、`CarEngineHandler` 等）。虽然你的项目确实可能需要一个自定义的、唯一命名的委托类型，但其他时候，委托类型的确切*名称*是无关紧要的。在许多情况下，你只是想要“某个委托”，它接受一组参数，并且可能有一个非 `void` 的返回值。在这些情况下，你可以使用框架内置的 `Action<>` 和 `Func<>` 委托类型。为了说明它们的实用性，创建一个名为 `ActionAndFuncDelegates` 的新控制台应用程序项目。

泛型 `Action<>` 委托定义在 `mscorlib.dll` 和 `System.Core.dll` 程序集的 `System` 命名空间中。你可以使用这个泛型委托来“指向”一个接受最多 *16 个参数*（这应该足够了！）并返回 `void` 的方法。现在回想一下，因为 `Action<>` 是一个泛型委托，你还需要指定每个参数的基础类型。

更新你的 `Program` 类，定义一个接受三个（或更多）唯一参数的新静态方法。示例如下：

```
// 这是 Action<> 委托的目标。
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

```
static void Main(string[] args)
{
  Console.WriteLine("***** Action 和 Func 的乐趣 *****");

  // 使用 Action<> 委托指向 DisplayMessage。
  Action<string, ConsoleColor, int> actionTarget =
    new Action<string, ConsoleColor, int>(DisplayMessage);
  actionTarget("Action 消息!", ConsoleColor.Yellow, 5);

  Console.ReadLine();
}
```

如你所见，使用 `Action<>` 委托省去了你定义自定义委托类型的麻烦。但是，请记住，`Action<>` 委托类型只能指向返回 `void` 的方法。如果你想指向一个具有返回值的方法（并且不想自己编写自定义委托），你可以使用 `Func<>`。

泛型 `Func<>` 委托可以指向那些（像 `Action<>` 一样）接受最多 16 个参数并具有自定义返回值的方法。为了说明这一点，将以下新方法添加到 `Program` 类中：

```
// Func<> 委托的目标。
static int Add(int x, int y)
{
    return x + y;
}
```

在本章前面，我让你构建了一个自定义的 `BinaryOp` 委托来“指向”加法和减法方法。但是，你可以使用一个接受总共三个类型参数的 `Func<>` 版本来简化你的工作。请注意，`Func<>` 的*最后一个*类型参数*始终*是方法的返回值。为了巩固这一点，假设 `Program` 类还定义了以下方法：

```
static string SumToString(int x, int y)
{
  return (x + y).ToString();
}
```

现在，`Main()` 方法可以像这样调用这些方法：

```
Func<int, int, int> funcTarget = new Func<int, int, int>(Add);
int result = funcTarget.Invoke(40, 40);
Console.WriteLine("40 + 40 = {0}", result);

Func<int, int, string> funcTarget2 = new Func<int, int, string>(SumToString);
string sum = funcTarget2(90, 300);
Console.WriteLine(sum);
```

还要记住，方法组转换语法允许你将前面的代码简化为以下形式：

```
Func<int, int, int> funcTarget = Add;
int result = funcTarget.Invoke(40, 40);
Console.WriteLine("40 + 40 = {0}", result);

Func<int, int, string> funcTarget2 = SumToString;
string sum = funcTarget2(90, 300);
Console.WriteLine(sum);
```

无论如何，鉴于 `Action<>` 和 `Func<>` 可以省去你手动定义自定义委托的步骤，你可能会想是否应该一直使用它们。答案，就像编程的许多方面一样，是“视情况而定”。在许多情况下，`Action<>` 和 `Func<>` 将是首选的操作方式（无意双关）。但是，如果你需要一个具有自定义名称的委托，并且你认为该名称有助于更好地捕捉你的问题领域，那么构建一个自定义委托就像编写一行代码一样简单。在阅读本书的其余部分时，你将看到这两种方法。

![Image](img/image01664.jpeg) **注意** 许多重要的 .NET API 都大量使用了 `Action<>` 和 `Func<>` 委托，包括并行编程框架和 LINQ（以及其他）。

至此，我们对 .NET 委托类型的初步介绍就结束了。你将在本章结尾以及第 19 章中研究多线程和异步调用时，再次了解使用委托的一些其他细节。接下来，让我们继续讨论 C# `event` 关键字的相关主题。



![Image](img/image01664.jpeg) **源代码** `ActionAndFuncDelegates` 项目位于 `Chapter 10` 子目录中。

## 理解 C# 事件

委托是相当有趣的构造，因为它们使内存中的对象能够进行双向通信。然而，直接使用原始委托可能需要编写一些样板代码（定义委托、声明必要的成员变量、创建自定义的注册和注销方法以保持封装性等）。

此外，当你将原始委托用作应用程序的回调机制时，如果你没有将类的委托成员变量声明为私有，调用者将可以直接访问委托对象。在这种情况下，调用者可以将变量重新赋值给一个新的委托对象（实际上会删除当前要调用的函数列表），更糟糕的是，调用者将能够直接调用委托的调用列表。为了说明这个问题，请考虑对之前 CarDelegate 示例中的 `Car` 类进行如下重写（并简化）：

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

请注意，你不再拥有封装了自定义注册方法的私有委托成员变量。因为这些成员确实是公共的，调用者可以直接访问 `listOfHandlers` 成员变量，将其重新赋值为新的 `CarEngineHandler` 对象，并随时自行调用该委托。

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

显然，你不会希望其他应用程序有权更改委托指向的内容，或者在未经你许可的情况下调用其成员。鉴于此，通常的做法是声明私有的委托成员变量。

![Image](img/image01664.jpeg) **源代码** `PublicDelegateProblem` 项目位于 `Chapter 10` 子目录中。

## C# event 关键字

作为一种快捷方式，这样你就不必构建自定义方法来向委托的调用列表添加或移除方法，C# 提供了 `event` 关键字。当编译器处理 `event` 关键字时，它会自动为你提供注册和注销方法，以及委托类型所需的任何成员变量。这些委托成员变量*始终*被声明为私有，因此它们不会直接从触发事件的对象中暴露出来。可以肯定的是，`event` 关键字可用于简化自定义类向外部对象发送通知的方式。

定义事件分为两步。首先，你需要定义一个委托类型（或重用现有类型），该委托将保存事件触发时要调用的方法列表。接下来，你根据相关的委托类型声明一个事件（使用 C# `event` 关键字）。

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

向调用者发送事件就像按名称指定事件以及关联委托定义的任何必需参数一样简单。为了确保调用者确实已注册了该事件，你需要在调用委托的方法集之前，检查事件是否为 `null` 值。考虑到这些要点，以下是 `Car` 的 `Accelerate()` 方法的新版本：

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

至此，你已经配置了汽车以发送两个自定义事件，而无需定义自定义注册函数或声明委托成员变量。稍后你将看到如何使用这辆新汽车，但首先让我们更详细地了解一下事件架构。

### 事件的内幕

当编译器处理 C# `event` 关键字时，它会生成两个隐藏方法，一个带有 `add_` 前缀，另一个带有 `remove_` 前缀。每个前缀后面都跟着 C# 事件的名称。例如，`Exploded` 事件会生成两个名为 `add_Exploded()` 和 `remove_Exploded()` 的隐藏方法。如果你查看 `add_AboutToBlow()` 背后的 CIL 指令，你会发现对 `Delegate.Combine()` 方法的调用。请考虑部分 CIL 代码：

```
.method public hidebysig specialname instance void
add_AboutToBlow(class CarEvents.Car/CarEngineHandler ’value’) cil managed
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
  remove_AboutToBlow(class CarEvents.Car/CarEngineHandler ’value’)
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

既然你已经了解了如何构建一个能够发送 C# 事件的类（并且意识到事件不过是一种节省输入时间的方式），那么下一个重要问题就是如何在调用者端监听传入的事件。

### 监听传入事件



C# 事件还简化了注册调用方事件处理程序的操作。调用方无需指定自定义辅助方法，只需直接使用 `+=` 和 `-=` 运算符（这会在后台触发正确的 `add_XXX()` 或 `remove_XXX()` 方法）。当您想要注册事件时，请遵循以下模式：

```
// NameOfObject.NameOfEvent += new RelatedDelegate(functionToCall);
//
Car.CarEngineHandler d = new Car.CarEngineHandler(CarExplodedEventHandler);
myCar.Exploded += d;
```

当您想要从事件源分离时，请使用 `-=` 运算符，遵循以下模式：

```
// NameOfObject.NameOfEvent -= new RelatedDelegate(functionToCall);
//
myCar.Exploded -= d;
```

鉴于这些非常可预测的模式，以下是重构后的 `Main()` 方法，现在使用 C# 事件注册语法：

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

    // 从调用列表中移除 CarExploded 方法。
    c1.Exploded -= d;

    Console.WriteLine("\n***** Speeding up *****");
    for (int i = 0; i < 6; i++)
      c1.Accelerate(20);
    Console.ReadLine();
  }

  public static void CarAboutToBlow(string msg)
  { Console.WriteLine(msg); }

  public static void CarIsAlmostDoomed(string msg)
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

## 使用 Visual Studio 简化事件注册

Visual Studio 为注册事件处理程序的过程提供了帮助。当您在事件注册期间应用 `+=` 语法时，您会发现显示了一个 IntelliSense 窗口，提示您按 Tab 键以自动完成关联的委托实例（参见图 10-2），该实例使用*方法组转换语法*捕获。

![9781484213339_Fig10-02.jpg](img/image01724.jpeg)

图 10-2. 委托选择 IntelliSense

按 Tab 键后，IDE 将自动生成新方法，如图 10-3 所示。

![9781484213339_Fig10-03.jpg](img/image01725.jpeg)

图 10-3. 委托目标格式 IntelliSense

请注意，存根代码采用委托目标的正确格式（注意此方法已声明为 `static`，因为事件是在静态方法内注册的）。

```
static void NewCar_AboutToBlow(string msg)
{
  // 删除以下行并添加您的代码！
  throw new NotImplementedException();
}
```

IntelliSense 可用于基类库中的所有 .NET 事件。此 IDE 功能可以节省大量时间，因为它使您无需搜索 .NET 帮助系统来确定要与特定事件一起使用的正确委托以及委托目标方法的格式。

## 使用 C# 6.0 空条件运算符清理事件调用

在当前示例中，您很可能注意到，在向任何侦听器触发事件之前，您确保检查了 `null`。这一点很重要，因为如果没有人侦听您的事件，但您仍然触发了它，则会在运行时收到空引用异常。虽然这很重要，但您可能会同意，对 `null` 进行多次条件检查有点笨拙。

幸运的是，使用当前版本的 C#，您可以利用空条件运算符（`?`），它本质上会自动执行此类检查。请注意，使用这种新的简化语法时，您必须手动调用底层委托的 `Invoke()` 方法。例如，与其这样写：

```
// 如果汽车报废，触发 Exploded 事件。
if (carIsDead)
{
    if (Exploded != null)
        Exploded("Sorry, this car is dead...");
}
```

我们现在可以简单地这样写：

```
// 如果汽车报废，触发 Exploded 事件。
if (carIsDead)
{
    Exploded?.Invoke("Sorry, this car is dead...");
}
```

您还可以以类似方式更新触发 `AboutToBlow` 事件的代码（请注意，这里我将 `null` 检查移出了原始的 `if` 语句）：

```
// 快要报废了？
if (10 == MaxSpeed - CurrentSpeed)
{
    AboutToBlow?.Invoke("Careful buddy!  Gonna blow!");
}
```

由于语法简化，您可能会倾向于在触发事件时使用空条件运算符。但是，在必要时手动检查 `null` 仍然是完全可以接受的。

![Image](img/image01664.jpeg) **源代码**  `CarEvents` 项目位于 `Chapter 10` 子目录中。

## 创建自定义事件参数

说实话，您还可以对 `Car` 类的当前迭代版本进行一项最终增强，以反映 Microsoft 推荐的事件模式。当您开始探索基类库中给定类型发送的事件时，您会发现底层委托的第一个参数是 `System.Object`，而第二个参数是 `System.EventArgs` 的后代。

`System.Object` 参数表示对发送事件的对象（例如 `Car`）的引用，而第二个参数表示有关当前事件的信息。`System.EventArgs` 基类表示不发送任何自定义信息的事件。

```
public class EventArgs
{
  public static readonly EventArgs Empty;
  public EventArgs();
}
```

对于简单事件，您可以直接传递 `EventArgs` 的实例。但是，当您想要传递自定义数据时，应构建一个从 `EventArgs` 派生的合适类。对于此示例，假设您有一个名为 `CarEventArgs` 的类，它维护一个表示发送给接收者的消息的字符串。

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

有了这个，您现在可以按如下方式更新 `CarEngineHandler` 委托类型定义（事件将保持不变）：

```
public class Car
{
  public delegate void CarEngineHandler(object sender, CarEventArgs e);
  ...
}
```

在这里，当从 `Accelerate()` 方法内部触发事件时，您现在需要提供对当前 `Car` 的引用（通过 `this` 关键字）和 `CarEventArgs` 类型的实例。例如，考虑以下部分更新：

```
public void Accelerate(int delta)
{
  // 如果汽车报废，触发 Exploded 事件。
  if (carIsDead)
  {
    Exploded?.Invoke(this, new CarEventArgs("Sorry, this car is dead..."));
  }
  ...
}
```

在调用方，您需要做的就是更新您的事件处理程序以接收传入参数，并通过只读字段获取消息。示例如下：

```
public static void CarAboutToBlow(object sender, CarEventArgs e)
{
  Console.WriteLine("{0} says: {1}", sender, e.msg);
}
```



如果接收方想要与发送事件的对象进行交互，可以显式地强制转换`System.Object`。通过此引用，你可以使用发送事件通知的对象的任何公共成员。

```
public static void CarAboutToBlow(object sender, CarEventArgs e)
{
  // Just to be safe, perform a
  // runtime check before casting.
  if (sender is Car)
  {
    Car c = (Car)sender;
    Console.WriteLine("Critical Message from {0}: {1}", c.PetName, e.msg);
  }
}
```

![Image](img/image01664.jpeg) **源代码** `CarEventArgs`项目位于`第 10 章`子目录中。

## 泛型 `EventHandler<T>` 委托

鉴于许多自定义委托都将`object`作为第一个参数，将`EventArgs`派生类作为第二个参数，你可以通过使用泛型`EventHandler<T>`类型（其中`T`是你的自定义`EventArgs`类型）来进一步简化前面的示例。考虑对`Car`类型进行以下更新（注意，你不再需要定义自定义委托类型）：

```
public class Car
{
  public event EventHandler<CarEventArgs> Exploded;
  public event EventHandler<CarEventArgs> AboutToBlow;
...
}
```

然后，`Main()`方法可以在之前指定`CarEventHandler`的任何位置使用`EventHandler<CarEventArgs>`（或者再次使用方法组转换）。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Prim and Proper Events *****\n");

// Make a car as usual.
  Car c1 = new Car("SlugBug", 100, 10);

// Register event handlers.
  c1.AboutToBlow += CarIsAlmostDoomed;
  c1.AboutToBlow += CarAboutToBlow;

EventHandler<CarEventArgs> d = new EventHandler<CarEventArgs>(CarExploded);
  c1.Exploded += d;
...
}
```

很好！至此，你已经了解了在 C# 语言中使用委托和事件的核心方面。虽然你可以将这些信息用于几乎所有回调需求，但本章最后将介绍一些最终的简化方法，特别是匿名方法和 Lambda 表达式。

![Image](img/image01664.jpeg) **源代码** `GenericCarEventArgs`项目位于`第 10 章`子目录中。

## 理解 C# 匿名方法

如你所见，当调用方想要监听传入的事件时，它必须在类（或结构）中定义一个与关联委托签名匹配的自定义方法。示例如下：

```
class Program
{
  static void Main(string[] args)
  {
    SomeType t = new SomeType();

// Assume "SomeDelegate" can point to methods taking no
    // args and returning void.
    t.SomeEvent += new SomeDelegate(MyEventHandler);
  }

// Typically only called by the SomeDelegate object.
  public static void MyEventHandler()
  {
    // Do something when event is fired.
  }
}
```

然而，仔细想想，像`MyEventHandler()`这样的方法除了被调用的委托使用外，很少被程序的任何其他部分调用。就生产力而言，手动定义一个单独的方法供委托对象调用有点麻烦（尽管这绝不是障碍）。

为了解决这个问题，可以在事件注册时直接将事件与一段代码语句关联起来。形式上，这样的代码被称为*匿名方法*。为了说明语法，请查看下面的`Main()`方法，它使用匿名方法（而不是特定命名的事件处理程序）处理来自`Car`类的事件：

```
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Anonymous Methods *****\n");
    Car c1 = new Car("SlugBug", 100, 10);

// Register event handlers as anonymous methods.
    c1.AboutToBlow += delegate
    {
      Console.WriteLine("Eek! Going too fast!");
    };

c1.AboutToBlow += delegate(object sender, CarEventArgs e)
    {
      Console.WriteLine("Message from Car: {0}", e.msg);
    };

c1.Exploded += delegate(object sender, CarEventArgs e)
    {
      Console.WriteLine("Fatal Message from Car: {0}", e.msg);
    };

// This will eventually trigger the events.
    for (int i = 0; i < 6; i++)
      c1.Accelerate(20);

Console.ReadLine();
  }
}
```

![Image](img/image01664.jpeg) **注意** 匿名方法的最后一个花括号必须以分号结尾。如果忘记这样做，将会出现编译错误。

再次注意，`Program`类型不再定义特定的静态事件处理程序，例如`CarAboutToBlow()`或`CarExploded()`。相反，未命名（即匿名）方法是在调用方使用`+=`语法处理事件时内联定义的。匿名方法的基本语法与以下伪代码匹配：

```
class Program
{
  static void Main(string[] args)
  {
    SomeType t = new SomeType();
    t.SomeEvent += delegate (optionallySpecifiedDelegateArgs)
    { /* statements */ };
  }
}
```

在处理前面`Main()`方法中的第一个`AboutToBlow`事件时，请注意你没有指定从委托传递的参数。

```
c1.AboutToBlow += delegate
{
  Console.WriteLine("Eek! Going too fast!");
};
```

严格来说，你不需要接收特定事件发送的传入参数。但是，如果你想利用可能的传入参数，则需要指定委托类型定义的原型参数（如第二个`AboutToBlow`和`Exploded`事件的处理所示）。示例如下：

```
c1.AboutToBlow += delegate(object sender, CarEventArgs e)
{
  Console.WriteLine("Critical Message from Car: {0}", e.msg);
};
```

### 访问局部变量

匿名方法的有趣之处在于它们能够访问定义它们的方法的局部变量。形式上，这些变量被称为匿名方法的*外部变量*。关于匿名方法作用域与定义方法作用域之间的交互，有几个要点需要提及。

*   匿名方法不能访问定义方法的`ref`或`out`参数。
*   匿名方法不能拥有与外部方法中的局部变量同名的局部变量。
*   匿名方法可以访问外部类作用域中的实例变量（或静态变量，视情况而定）。
*   匿名方法可以声明与外部类成员变量同名的局部变量（局部变量具有不同的作用域，并隐藏外部类成员变量）。

假设你的`Main()`方法定义了一个名为`aboutToBlowCounter`的局部整数。在处理`AboutToBlow`事件的匿名方法中，你将此计数器加一，并在`Main()`完成之前打印出计数。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Anonymous Methods *****\n");
  int aboutToBlowCounter = 0;

// Make a car as usual.
  Car c1 = new Car("SlugBug", 100, 10);

// Register event handlers as anonymous methods.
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

// This will eventually trigger the events.
  for (int i = 0; i < 6; i++)
    c1.Accelerate(20);

Console.WriteLine("AboutToBlow event was fired {0} times.",
    aboutToBlowCounter);
  Console.ReadLine();
}
```

运行此更新后的`Main()`方法后，你会发现最终的`Console.WriteLine()`报告`AboutToBlow`事件被触发了两次。

![Image](img/image01664.jpeg) **源代码** `AnonymousMethods`项目位于`第 10 章`子目录中。

## 理解 Lambda 表达式



