# 使用委托发送对象状态通知

显然，之前的 `SimpleDelegate` 示例纯粹是为了说明问题，因为实际上没有理由仅仅为了两个数相加而定义一个委托。为了提供更真实的委托类型使用场景，让我们使用委托来定义一个 `Car` 类，使其能够将当前引擎状态通知给外部实体。为此，你需要执行以下步骤：

1. 定义一个新的委托类型，用于向调用方发送通知。
2. 在 `Car` 类中声明一个该委托类型的成员变量。
3. 在 `Car` 类中创建一个辅助函数，允许调用方指定要回调的方法。
4. 实现 `Accelerate()` 方法，使其在适当的情况下调用委托的调用列表。

首先，创建一个名为 `CarDelegate` 的新控制台应用程序项目。现在，定义一个初始状态如下的新 `Car` 类：

```csharp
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

现在，考虑以下更新，这些更新解决了前三个要点：

```csharp
public class Car
{
  ...
  // 1) 定义一个委托类型。
  public delegate void CarEngineHandler(string msgForCaller);

  // 2) 定义一个该委托类型的成员变量。
  private CarEngineHandler listOfHandlers;

  // 3) 为调用方添加注册函数。
  public void RegisterWithCarEngine(CarEngineHandler methodToCall)
  {
    listOfHandlers = methodToCall;
  }
}
```

请注意，在此示例中，你直接在 `Car` 类的作用域内定义了委托类型，这并非必需，但有助于强化委托与此特定类自然协作的理念。委托类型 `CarEngineHandler` 可以指向任何接受单个 `string` 输入并返回 `void` 的方法。

接下来，注意你声明了一个委托类型的私有成员变量（名为 `listOfHandlers`）和一个辅助函数（名为 `RegisterWithCarEngine()`），该函数允许调用方将一个方法分配给委托的调用列表。

![Image](`img/image01664.jpeg`) **注意** 严格来说，你可以将委托成员变量定义为 public，从而避免创建额外的注册方法。但是，通过将委托成员变量定义为 private，你是在强制实施封装服务，并提供更类型安全的解决方案。在本章后面讨论 C# `event` 关键字时，你将重新审视公共委托成员变量的风险。

此时，你需要创建 `Accelerate()` 方法。回想一下，这里的要点是允许 `Car` 对象向任何已订阅的监听器发送与引擎相关的消息。以下是更新内容：

```csharp
// 4) 实现 Accelerate() 方法，使其在适当的情况下调用委托的
//    调用列表。
public void Accelerate(int delta)
{
  // 如果这辆车已“报废”，则发送报废消息。
  if (carIsDead)
  {
    if (listOfHandlers != null)
      listOfHandlers("抱歉，这辆车已经报废了...");
  }
  else
  {
    CurrentSpeed += delta;

    // 这辆车是否“即将报废”？
    if (10 == (MaxSpeed - CurrentSpeed)
        && listOfHandlers != null)
    {
      listOfHandlers("小心点，伙计！要爆了！");
    }
    if (CurrentSpeed >= MaxSpeed)
      carIsDead = true;
    else
      Console.WriteLine("CurrentSpeed = {0}", CurrentSpeed);
  }
}
```

请注意，在调用由 `listOfHandlers` 成员变量维护的方法之前，你正在检查它是否为 `null` 值。原因是调用方需要通过调用 `RegisterWithCarEngine()` 辅助方法来分配这些对象。如果调用方未调用此方法，而你尝试调用委托的调用列表，则会在运行时触发 `NullReferenceException`。现在你已经建立了委托基础设施，请观察对 `Program` 类的更新：

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** 委托作为事件启用器 *****\n");

    // 首先，创建一个 Car 对象。
    Car c1 = new Car("SlugBug", 100, 10);

    // 现在，告诉汽车当它想要向我们发送消息时
    // 应该调用哪个方法。
    c1.RegisterWithCarEngine(new Car.CarEngineHandler(OnCarEngineEvent));

    // 加速（这将触发事件）。
    Console.WriteLine("***** 加速中 *****");
    for (int i = 0; i < 6; i++)
      c1.Accelerate(20);
    Console.ReadLine();
  }

  // 这是传入事件的目标。
  public static void OnCarEngineEvent(string msg)
  {
    Console.WriteLine("\n***** 来自汽车对象的消息 *****");
    Console.WriteLine("=> {0}", msg);
    Console.WriteLine("***********************************\n");
  }
}
```

`Main()` 方法首先创建一个新的 `Car` 对象。由于你希望监听引擎事件，下一步是调用自定义注册函数 `RegisterWithCarEngine()`。回想一下，此方法期望接收一个嵌套的 `CarEngineHandler` 委托实例，并且与任何委托一样，你需要将“要指向的方法”指定为构造函数参数。此示例中的技巧在于，所涉及的方法位于 `Program` 类中！再次注意，`OnCarEngineEvent()` 方法与相关委托完全匹配，因为它接受一个 `string` 作为输入并返回 `void`。考虑当前示例的输出：

```
***** 委托作为事件启用器 *****
***** 加速中 *****
CurrentSpeed = 30
CurrentSpeed = 50
CurrentSpeed = 70

***** 来自汽车对象的消息 *****
=> 小心点，伙计！要爆了！
***********************************
CurrentSpeed = 90
***** 来自汽车对象的消息 *****
=> 抱歉，这辆车已经报废了...
***********************************
```