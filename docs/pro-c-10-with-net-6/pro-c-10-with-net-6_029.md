# 第 12 章 ■ 委托、事件与 Lambda 表达式

鉴于`BinaryOp`委托*只能*指向接受两个整数并返回一个整数的方法，以下代码是非法的，无法通过编译：

```csharp
// 编译器错误！方法不匹配委托模式！
BinaryOp b2 = new BinaryOp(SimpleMath.SquareNumber);
```

###### 探究委托对象

让我们通过在当前示例的`Program.cs`文件中创建一个静态方法（名为`DisplayDelegateInfo()`）来增加趣味性。该方法将打印出委托对象所维护的方法名称，以及定义该方法的类名。为此，你需要遍历由`GetInvocationList()`返回的`System.Delegate`数组，并调用每个对象的`Target`和`Method`属性。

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

假设你已经更新了`Main()`方法来调用这个新的辅助方法，如下所示：

```csharp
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

请注意，在调用`Target`属性时，目标类（`SimpleMath`）的名称当前*并未*显示。原因在于你的`BinaryOp`委托指向的是一个*静态方法*，因此没有要引用的对象！然而，如果你将`Add()`和`Subtract()`方法改为非静态方法（只需删除`static`关键字），就可以创建`SimpleMath`类的实例，并使用对象引用来指定要调用的方法。

```csharp
using SimpleDelegate;

Console.WriteLine("***** 简单委托示例 *****\n");

// 委托也可以指向实例方法。
SimpleMath m = new SimpleMath();
BinaryOp b = new BinaryOp(m.Add);

// 显示此对象的信息。
DisplayDelegateInfo(b);

Console.WriteLine("10 + 10 等于 {0}", b(10, 10));
Console.ReadLine();
```

在这种情况下，你将看到如下输出：

```
***** 简单委托示例 *****
方法名称: Int32 Add(Int32, Int32)
类型名称: SimpleDelegate.SimpleMath
10 + 10 等于 20
```

###### 使用委托发送对象状态通知

显然，之前的`SimpleDelegate`示例本质上只是用于说明，因为仅仅为了两个数相加而定义一个委托并没有令人信服的理由。为了提供委托类型更实际的应用，让我们使用委托来定义一个`Car`类，该类可以将其当前引擎状态通知给外部实体。为此，你需要执行以下步骤：

1. 定义一个新的委托类型，用于向调用者发送通知。
2. 在`Car`类中声明该委托的一个成员变量。
3. 在`Car`上创建一个辅助函数，允许调用者指定要回调的方法。
4. 实现`Accelerate()`方法，使其在适当条件下调用委托的调用列表。

首先，创建一个名为`CarDelegate`的新控制台应用程序项目。现在，定义一个初始状态如下的新`Car`类：

```csharp
namespace CarDelegate;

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

    // 2) 定义该委托的一个成员变量。
    private CarEngineHandler _listOfHandlers;
```


```csharp
// 3) 为调用方添加注册函数。
public void RegisterWithCarEngine(CarEngineHandler methodToCall)
{
    _listOfHandlers = methodToCall;
}
```

请注意，在此示例中，你直接在 `Car` 类的作用域内定义了委托类型，这并非必要，但确实有助于强化委托与该类自然协作的理念。委托类型 `CarEngineHandler` 可以指向任何接受单个 `string` 参数并返回 `void` 的方法。

接下来，请注意你声明了一个委托类型的私有成员变量（名为 `_listOfHandlers`）和一个辅助函数（名为 `RegisterWithCarEngine()`），该函数允许调用方将方法分配给委托的调用列表。

> **注意：** 严格来说，你可以将委托成员变量定义为公共的，从而避免创建额外的注册方法。然而，通过将委托成员变量定义为私有的，你是在强制实施封装服务，并提供更类型安全的解决方案。在本章后面讨论 C# `event` 关键字时，你将重新审视公共委托成员变量的风险。

此时，你需要创建 `Accelerate()` 方法。回顾一下，这里的目的是允许 `Car` 对象向任何订阅的监听器发送与引擎相关的消息。以下是更新后的代码：

```csharp
// 4) 实现 Accelerate() 方法，在适当情况下调用委托的调用列表。
public void Accelerate(int delta)
{
    // 如果这辆车已“报废”，则发送报废消息。
    if (_carIsDead)
    {
        _listOfHandlers?.Invoke("抱歉，这辆车已经报废了...");
    }
    else
    {
        CurrentSpeed += delta;

        // 这辆车是否“即将报废”？
        if (10 == (MaxSpeed - CurrentSpeed))
        {
            _listOfHandlers?.Invoke("小心点，伙计！要爆了！");
        }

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

请注意，在尝试调用由 `_listOfHandlers` 成员变量维护的方法时，你使用了 null 传播语法。原因是调用方需要通过调用 `RegisterWithCarEngine()` 辅助方法来分配这些对象。如果调用方未调用此方法，而你尝试调用委托的调用列表，则会在运行时触发 `NullReferenceException`。

现在委托基础设施已经就位，请观察 `Program.cs` 文件的更新内容，如下所示：

```csharp
using CarDelegate;

Console.WriteLine("** 委托作为事件启用器 **\n");

// 首先，创建一个 Car 对象。
Car c1 = new Car("SlugBug", 100, 10);

// 现在，告诉汽车当它想要向我们发送消息时调用哪个方法。
c1.RegisterWithCarEngine(
    new Car.CarEngineHandler(OnCarEngineEvent));

// 加速（这将触发事件）。
Console.WriteLine("***** 正在加速 *****");
for (int i = 0; i < 6; i++)
{
    c1.Accelerate(20);
}

Console.ReadLine();

// 这是传入事件的目标。
static void OnCarEngineEvent(string msg)
{
    Console.WriteLine("\n*** 来自汽车对象的消息 ***");
    Console.WriteLine("=> {0}", msg);
    Console.WriteLine("********************\n");
}
```

代码首先简单地创建了一个新的 `Car` 对象。由于你希望监听引擎事件，下一步是调用自定义注册函数 `RegisterWithCarEngine()`。回顾一下，此方法期望接收一个嵌套的 `CarEngineHandler` 委托实例，并且与任何委托一样，你需要指定一个“要指向的方法”作为构造函数参数。此示例中的技巧在于，所涉及的方法位于 `Program.cs` 文件中！再次注意，`OnCarEngineEvent()` 方法与相关委托完全匹配，因为它接受一个 `string` 作为输入并返回 `void`。

考虑当前示例的输出：

```
***** 委托作为事件启用器 *****

***** 正在加速 *****
CurrentSpeed = 30
CurrentSpeed = 50
CurrentSpeed = 70

*** 来自汽车对象的消息 ***
```


=> 小心点，伙计！要爆炸了！

***********************************

`CurrentSpeed = 90`

***** 来自汽车对象的消息 *****

=> 抱歉，这辆车已经报废了……

***********************************

###### 启用多播

回顾一下，.NET 委托具有内置的*多播*能力。换句话说，一个委托对象可以维护一个要调用的方法列表，而不仅仅是单个方法。当你想要向委托对象添加多个方法时，只需使用重载的 `+=` 运算符，而不是直接赋值。要在 `Car` 类上启用多播，你可以像这样更新 `RegisterWithCarEngine()` 方法：

```csharp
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

当你在委托对象上使用 `+=` 运算符时，编译器会将其解析为对静态方法 `Delegate.Combine()` 的调用。实际上，你也可以直接调用 `Delegate.Combine()`；不过，`+=` 运算符提供了一种更简单的替代方案。无需修改你当前的 `RegisterWithCarEngine()` 方法，但这里有一个使用 `Delegate.Combine()` 而非 `+=` 运算符的示例：

```csharp
public void RegisterWithCarEngine(CarEngineHandler methodToCall)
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

无论如何，调用者现在可以为同一个回调通知注册多个目标。这里，第二个处理程序将传入的消息以大写形式打印出来，仅用于展示目的：

```csharp
Console.WriteLine("***** 委托作为事件启用器 *****\n");

// 首先，创建一个 Car 对象。
Car c1 = new Car("SlugBug", 100, 10);

// 为通知注册多个目标。
c1.RegisterWithCarEngine(
    new Car.CarEngineHandler(OnCarEngineEvent));
c1.RegisterWithCarEngine(
    new Car.CarEngineHandler(OnCarEngineEvent2));

// 加速（这将触发事件）。
Console.WriteLine("***** 正在加速 *****");
for (int i = 0; i < 6; i++)
{
    c1.Accelerate(20);
}
Console.ReadLine();

// 现在，当 Car 发送通知时，将调用两个方法。
static void OnCarEngineEvent(string msg)
{
    Console.WriteLine("\n*** 来自汽车对象的消息 ***");
    Console.WriteLine("=> {0}", msg);
    Console.WriteLine("*********************************\n");
}

static void OnCarEngineEvent2(string msg)
{
    Console.WriteLine("=> {0}", msg.ToUpper());
}
```

## 从委托的调用列表中移除目标

`Delegate` 类还定义了一个静态方法 `Remove()`，允许调用者动态地从委托对象的调用列表中移除一个方法。这使得调用者可以在运行时轻松地“取消订阅”某个给定的通知。虽然你可以直接在代码中调用 `Delegate.Remove()`，但 C# 开发者可以使用 `-=` 运算符作为便捷的简写形式。让我们向 `Car` 类添加一个新方法，允许调用者从调用列表中移除一个方法。

```csharp
public class Car
{
    ...
    public void UnRegisterWithCarEngine(CarEngineHandler methodToCall)
    {
        _listOfHandlers -= methodToCall;
    }
}
```

通过对 `Car` 类进行上述更新，你可以通过如下方式修改调用代码，从而停止接收第二个处理程序的引擎通知：

```csharp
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
Console.WriteLine("***** 正在加速 *****");
for (int i = 0; i < 6; i++)
{
    c1.Accelerate(20);
}

// 从第二个处理程序取消注册。
```



`c1.UnRegisterWithCarEngine(handler2);`

`// 我们将不再看到“大写”消息！`

`Console.WriteLine("***** 加速中 *****");`

`for (int i = 0; i < 6; i++)`

`{`

`c1.Accelerate(20);`

`}`

`Console.ReadLine();`

## 第 12 章 ■ 委托、事件和 Lambda 表达式

这段代码的一个不同之处在于，这次你创建了一个 `Car.CarEngineHandler` 对象并将其存储在一个局部变量中，以便稍后可以使用该对象取消注册通知。因此，当你第二次加速 `Car` 对象时，将不再看到传入消息数据的大写版本，因为你已从委托的调用列表中移除了这个目标。

###### 方法组转换语法

在之前的 `CarDelegate` 示例中，你显式创建了 `Car.CarEngineHandler` 委托对象的实例，用于注册和取消注册引擎通知。

`Console.WriteLine("***** 委托作为事件启用器 *****\n");`

`Car c1 = new Car("SlugBug", 100, 10);`

`c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));`

`Car.CarEngineHandler handler2 = new Car.CarEngineHandler(OnCarEngineEvent2);`

`c1.RegisterWithCarEngine(handler2);`

……

诚然，如果你需要调用 `MulticastDelegate` 或 `Delegate` 的任何继承成员，手动创建委托变量是最直接的方式。然而，在大多数情况下，你并不需要真正持有委托对象。相反，你通常只需要使用委托对象将方法名作为构造函数参数传入。

为简化操作，C# 提供了一种称为*方法组转换*的快捷方式。此功能允许你在调用接受委托作为参数的方法时，直接提供方法名，而不是委托对象。

**注意：** 正如你将在本章后面看到的，你也可以使用方法组转换语法来简化向 C# 事件注册的过程。

为了说明这一点，请考虑对 `Program.cs` 文件进行以下更新，该文件使用方法组转换来注册和取消注册引擎通知：

……

`Console.WriteLine("***** 方法组转换 *****\n");`

`Car c2 = new Car();`

`// 注册简单的方法名。`

`c2.RegisterWithCarEngine(OnCarEngineEvent);`

`Console.WriteLine("***** 加速中 *****");`

`for (int i = 0; i < 6; i++)`

`{`

`c2.Accelerate(20);`

`}`

`// 取消注册简单的方法名。`

`c2.UnRegisterWithCarEngine(OnCarEngineEvent);`

`// 不再有通知！`

`for (int i = 0; i < 6; i++)`

`{`

`c2.Accelerate(20);`

`}`

`Console.ReadLine();`

请注意，你并没有直接分配关联的委托对象，而只是指定了一个与委托期望签名相匹配的方法（在本例中，是一个返回 `void` 并接受单个 `string` 参数的方法）。需要理解的是，C# 编译器仍然在确保类型安全。因此，如果 `OnCarEngineEvent()` 方法不接受 `string` 参数或不返回 `void`，编译器将会报错。

###### 理解泛型委托

在第 10 章中，我提到 C# 允许你定义泛型委托类型。例如，假设你想定义一个委托类型，它可以调用任何返回 `void` 并接收单个参数的方法。如果相关的参数类型可能不同，你可以使用类型参数来建模。为了说明这一点，请考虑在一个名为 `GenericDelegate` 的新控制台应用程序项目中的以下代码：

`Console.WriteLine("***** 泛型委托 *****\n");`

`// 注册目标。`

`MyGenericDelegate<string> strTarget = new MyGenericDelegate<string>(StringTarget);`

`strTarget("一些字符串数据");`

`// 使用方法组转换语法`

`MyGenericDelegate<int> intTarget = IntTarget;`

`intTarget(9);`

`Console.ReadLine();`

`static void StringTarget(string arg)`

`{`

`Console.WriteLine("大写形式的参数是：{0}", arg.ToUpper());`

`}`

`static void IntTarget(int arg)`

`{`

`Console.WriteLine("++arg 的值是：{0}", ++arg);`

`}`

`// 这个泛型委托可以表示任何返回 void 并接收单个类型为 T 的参数的方法。`



`public delegate void MyGenericDelegate<T>(T arg);`

