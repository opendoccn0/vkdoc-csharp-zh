# 公开委托成员会破坏封装性

公开委托成员会破坏封装性，这不仅会导致代码难以维护（和调试），还可能为应用程序带来安全风险！以下是当前示例的输出结果：

```
***** 啊！毫无封装性！*****
抱歉，这辆车已经报废了...
抱歉，这辆车已经报废了...
嘿嘿嘿...
```

显然，你不会希望其他应用程序未经许可就更改委托的指向对象或调用其成员。因此，通常的做法是将委托成员变量声明为私有。

## C# 的 event 关键字

作为一种快捷方式，C# 提供了 `event` 关键字，这样你就不必自行构建方法来向委托调用列表添加或移除方法。当编译器处理 `event` 关键字时，会自动为你提供注册和注销方法，以及委托类型所需的成员变量。这些委托成员变量*始终*声明为私有，因此不会直接从触发事件的对象中暴露出来。可以肯定的是，`event` 关键字可用于简化自定义类向外部对象发送通知的方式。

定义事件分为两步。首先，你需要定义一个委托类型（或重用现有类型），该委托将保存事件触发时要调用的方法列表。接着，你基于相关的委托类型声明一个事件（使用 C# 的 `event` 关键字）。

为了演示 `event` 关键字，创建一个名为 `CarEvents` 的新控制台应用程序。在此版本的 `Car` 类中，你将定义两个事件：`AboutToBlow` 和 `Exploded`。这些事件与一个名为 `CarEngineHandler` 的委托类型相关联。以下是 `Car` 类的初始更新：

```csharp
namespace CarEvents;

public class Car
{
    ...
    // 此委托与 Car 的事件协同工作。
    public delegate void CarEngineHandler(string msgForCaller);

    // 这辆车可以发送这些事件。
    public event CarEngineHandler Exploded;
    public event CarEngineHandler AboutToBlow;
    ...
}
```

向调用者发送事件非常简单，只需按名称指定事件，并附带相关委托定义的任何必需参数即可。为了确保调用者确实已注册事件，你需要在调用委托的方法集之前，检查事件是否为 null。基于这些要点，以下是 `Car` 的 `Accelerate()` 方法的新版本：

```csharp
public void Accelerate(int delta)
{
    // 如果汽车已报废，触发 Exploded 事件。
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
            Console.WriteLine("当前速度 = {0}", CurrentSpeed);
        }
    }
}
```

至此，你已经配置了汽车发送两个自定义事件，而无需定义自定义注册函数或声明委托成员变量。稍后你将看到这辆新车的用法，但首先让我们更详细地了解一下事件架构。

## 事件底层原理

当编译器处理 C# 的 `event` 关键字时，会生成两个隐藏方法，一个带有 `add_` 前缀，另一个带有 `remove_` 前缀。每个前缀后面跟着 C# 事件的名称。例如，`Exploded` 事件会生成两个名为 `add_Exploded()` 和 `remove_Exploded()` 的隐藏方法。如果你查看 `add_AboutToBlow()` 的 CIL 指令，会发现它调用了 `Delegate.Combine()` 方法。以下是部分 CIL 代码：

```cil
.method public hidebysig specialname instance void add_AboutToBlow(
    class [System.Runtime]System.EventHandler`1<class CarEvents.CarEventArgs> 'value')
    cil managed
{
    ...
    IL_000b: call class [System.Runtime]System.Delegate [System.Runtime]System.
```



`Delegate::Combine(class [System.Runtime]System.Delegate, class [System.Runtime]System.Delegate)`

```
} // end of method Car::add_AboutToBlow
```

正如你所料，`remove_AboutToBlow()` 会替你调用 `Delegate.Remove()`。

```
.method public hidebysig specialname instance void remove_AboutToBlow (
    class [System.Runtime]System.EventHandler`1<class CarEvents.CarEventArgs> 'value')
    cil managed
{
    ...
    IL_000b: call class [System.Runtime]System.Delegate [System.Runtime]System.Delegate::Remove(class [System.Runtime]System.Delegate, class [System.Runtime]System.Delegate)
    ...
}
```

最后，表示事件本身的 CIL 代码使用 `.addon` 和 `.removeon` 指令来映射要调用的正确 `add_XXX()` 和 `remove_XXX()` 方法的名称。

```
.event class [System.Runtime]System.EventHandler`1<class CarEvents.CarEventArgs> AboutToBlow
{
    .addon instance void CarEvents.Car::add_AboutToBlow(
        class [System.Runtime]System.EventHandler`1<class CarEvents.CarEventArgs>)
    .removeon instance void CarEvents.Car::remove_AboutToBlow(
        class [System.Runtime]System.EventHandler`1<class CarEvents.CarEventArgs>)
} // end of event Car::AboutToBlow
```

既然你已经理解了如何构建一个能够发送 C# 事件的类（并且意识到事件不过是一种节省输入时间的机制），下一个重要问题是如何在调用方监听传入的事件。

###### 监听传入事件

C# 事件也简化了注册调用方事件处理程序的过程。调用方无需指定自定义的辅助方法，只需直接使用 `+=` 和 `-=` 运算符（这会在后台触发正确的 `add_XXX()` 或 `remove_XXX()` 方法）。当你想要注册一个事件时，请遵循以下模式：

```
// NameOfObject.NameOfEvent +=
// new RelatedDelegate(functionToCall);
//
Car.CarEngineHandler d =
    new Car.CarEngineHandler(CarExplodedEventHandler);
myCar.Exploded += d;
```

当你想要从事件源分离时，使用 `-=` 运算符，遵循以下模式：

```
// NameOfObject.NameOfEvent -=
// new RelatedDelegate(functionToCall);
//
myCar.Exploded -= d;
```

请注意，你也可以对事件使用方法组转换语法：

```
Car.CarEngineHandler d = CarExplodedEventHandler;
myCar.Exploded += d;
```

鉴于这些非常可预测的模式，以下是重构后的调用代码，现在使用了 C# 事件注册语法：

```
Console.WriteLine("***** Fun with Events *****\n");

Car c1 = new Car("SlugBug", 100, 10);

// Register event handlers.
c1.AboutToBlow += CarIsAlmostDoomed;
c1.AboutToBlow += CarAboutToBlow;
Car.CarEngineHandler d = CarExploded;
c1.Exploded += d;

Console.WriteLine("***** Speeding up *****");
for (int i = 0; i < 6; i++)
{
    c1.Accelerate(20);
}

// Remove CarExploded method
// from invocation list.
c1.Exploded -= d;

Console.WriteLine("\n***** Speeding up *****");
for (int i = 0; i < 6; i++)
{
    c1.Accelerate(20);
}

Console.ReadLine();

static void CarAboutToBlow(string msg)
{
    Console.WriteLine(msg);
}

static void CarIsAlmostDoomed(string msg)
{
    Console.WriteLine("=> Critical Message from Car: {0}", msg);
}

static void CarExploded(string msg)
{
    Console.WriteLine(msg);
}
```

###### 使用 Visual Studio 简化事件注册

Visual Studio 有助于简化事件处理程序的注册过程。当你在事件注册时应用 `+=` 语法时，会看到一个 IntelliSense 窗口弹出，提示你按 Tab 键来自动完成关联的委托实例（见图 12-1），该实例使用*方法组转换语法*捕获。

**图 12-1.** 委托选择 IntelliSense

按下 Tab 键后，IDE 会自动生成新方法，如图 12-2 所示。

**图 12-2.** 委托目标格式 IntelliSense



注意存根代码的格式符合委托目标的要求（注意该方法已被声明为`static`，因为事件是在静态方法中注册的）。

```csharp
static void NewCar_AboutToBlow(string msg)
{
    throw new NotImplementedException();
}
```

`IntelliSense`适用于所有.NET 事件、你的自定义事件以及基类库中的所有事件。这一 IDE 功能极大地节省了时间，因为你无需再查阅帮助系统来确定事件应使用的正确委托以及委托目标方法的格式。

###### 创建自定义事件参数

说实话，你还可以对`Car`类的当前版本做最后一项改进，以遵循微软推荐的事件模式。当你开始探索基类库中某个类型发送的事件时，你会发现底层委托的第一个参数是`System.Object`，第二个参数是`System.EventArgs`的子类。

`System.Object`参数表示发送事件的对象引用（例如`Car`），而第二个参数表示与当前事件相关的信息。`System.EventArgs`基类表示不发送任何自定义信息的事件。

```csharp
public class EventArgs
{
    public static readonly EventArgs Empty;
    public EventArgs();
}
```

对于简单事件，你可以直接传递`EventArgs`的实例。然而，当需要传递自定义数据时，你应该构建一个从`EventArgs`派生的合适类。在本例中，假设你有一个名为`CarEventArgs`的类，它维护一个表示发送给接收者消息的字符串。

```csharp
namespace CarEvents;

public class CarEventArgs : EventArgs
{
    public readonly string msg;
    public CarEventArgs(string message)
    {
        msg = message;
    }
}
```

有了这个类，你现在可以按如下方式更新`CarEngineHandler`委托类型的定义（事件本身保持不变）：

```csharp
public class Car
{
    public delegate void CarEngineHandler(object sender, CarEventArgs e);
    ...
}
```

现在，在`Accelerate()`方法中触发事件时，你需要提供当前`Car`的引用（通过`this`关键字）和一个`CarEventArgs`类型的实例。例如，考虑以下部分更新：

```csharp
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

在调用方，你只需更新事件处理程序以接收传入参数，并通过只读字段获取消息。示例如下：

```csharp
static void CarAboutToBlow(object sender, CarEventArgs e)
{
    Console.WriteLine($"{sender} says: {e.msg}");
}
```

如果接收方想要与发送事件的对象进行交互，可以显式转换`System.Object`。通过此引用，你可以使用发送事件通知对象的任何公共成员。

```csharp
static void CarAboutToBlow(object sender, CarEventArgs e)
{
    // 为安全起见，在转换前执行运行时检查。
    if (sender is Car c)
    {
        Console.WriteLine(
            $"Critical Message from {c.PetName}: {e.msg}");
    }
}
```

## 泛型 `EventHandler<T>` 委托

鉴于如此多的自定义委托都将`object`作为第一个参数、将`EventArgs`子类作为第二个参数，你可以通过使用泛型`EventHandler<T>`类型（其中`T`是你的自定义`EventArgs`类型）进一步简化前面的示例。考虑对`Car`类型进行如下更新（注意你完全不再需要定义自定义委托类型）：

```csharp
public class Car
{
    ...
    public event EventHandler<CarEventArgs> Exploded;
    public event EventHandler<CarEventArgs> AboutToBlow;
}
```

调用代码可以在之前指定`CarEventHandler`的地方使用`EventHandler<CarEventArgs>`（或者再次使用方法组转换）。

```csharp
Console.WriteLine("***** Prim and Proper Events *****\n");

// 像往常一样制造一辆汽车。
```



`Car c1 = new Car("SlugBug", 100, 10);`

```csharp
// 注册事件处理程序。
c1.AboutToBlow += CarIsAlmostDoomed;
c1.AboutToBlow += CarAboutToBlow;
EventHandler<CarEventArgs> d = CarExploded;
c1.Exploded += d;
```

##### 第 12 章：委托、事件和 Lambda 表达式

太棒了！至此，你已经了解了在 C#语言中使用委托和事件的核心方面。虽然你可以将这些信息用于几乎所有回调需求，但本章最后将介绍一些最终的简化方法，特别是匿名方法和 Lambda 表达式。

## 理解 C#匿名方法

如你所见，当调用方想要监听传入事件时，它必须在类（或结构体）中定义一个与关联委托签名相匹配的自定义方法。示例如下：

```csharp
SomeType t = new SomeType();

// 假设"SomeDelegate"可以指向不带参数且返回 void 的方法。
t.SomeEvent += new SomeDelegate(MyEventHandler);

// 通常仅由 SomeDelegate 对象调用。
static void MyEventHandler()
{
    // 事件触发时执行某些操作。
}
```

然而，仔细想想，像`MyEventHandler()`这样的方法很少会被程序中除了调用它的委托以外的任何部分调用。就生产力而言，手动定义一个单独的方法供委托对象调用有点麻烦（尽管这绝不是阻碍）。

为了解决这个问题，可以在事件注册时直接将事件与一段代码语句块关联起来。正式地，这种代码被称为*匿名方法*。为了演示语法，首先创建一个名为`AnonymousMethods`的新控制台应用程序，并将`CarEvents`项目中的`Car.cs`和`CarEventArgs.cs`类复制到新项目中（确保将其命名空间更改为`AnonymousMethods`）。更新`Program.cs`文件的代码以匹配以下内容，该代码使用匿名方法（而非特定命名的处理程序）处理从`Car`类发送的事件：

```csharp
using AnonymousMethods;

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
{
    c1.Accelerate(20);
}

Console.ReadLine();
```

> **注意** 匿名方法的最后一个花括号必须以分号结尾。如果未能做到这一点，将会出现编译错误。

再次注意，调用代码不再需要定义特定的静态事件处理程序，例如`CarAboutToBlow()`或`CarExploded()`。相反，未命名（即匿名）方法在调用方使用`+=`语法处理事件时内联定义。匿名方法的基本语法与以下伪代码匹配：

```csharp
SomeType t = new SomeType();
t.SomeEvent += delegate (可选指定的委托参数)
{ /* 语句 */ };
```

在前面的代码示例中处理第一个`AboutToBlow`事件时，请注意你没有指定从委托传递的参数。

```csharp
c1.AboutToBlow += delegate
{
    Console.WriteLine("哎呀！开得太快了！");
};
```

严格来说，你不需要接收特定事件发送的传入参数。但是，如果你想利用可能的传入参数，则需要指定委托类型原型中的参数（如第二个`AboutToBlow`和`Exploded`事件处理所示）。示例如下：

```csharp
c1.AboutToBlow += delegate(object sender, CarEventArgs e)
{
    Console.WriteLine("来自汽车的严重消息：{0}", e.msg);
};
```

###### 访问局部变量



匿名方法的一个有趣特性是，它们可以访问定义它们的方法的局部变量。正式来说，这些变量被称为匿名方法的*外部变量*。关于匿名方法作用域与定义方法作用域之间的交互，需要提及以下几点重要内容：

- 匿名方法不能访问定义方法的`ref`或`out`参数。
- 匿名方法不能拥有与外部方法中局部变量同名的局部变量。
- 匿名方法可以访问外部类作用域中的实例变量（或静态变量，视情况而定）。
- 匿名方法可以声明与外部类成员变量同名的局部变量（局部变量具有独立的作用域，并隐藏外部类成员变量）。

假设你的顶级语句定义了一个名为`aboutToBlowCounter`的局部整数。在处理`AboutToBlow`事件的匿名方法中，你将在语句完成前将该计数器加一，并打印出总数。

```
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

...

// 这将最终触发事件。
for (int i = 0; i < 6; i++)
{
    c1.Accelerate(20);
}

Console.WriteLine("AboutToBlow event was fired {0} times.",
    aboutToBlowCounter);

Console.ReadLine();
```

运行这段更新后的代码后，你会发现最后的`Console.WriteLine()`报告`AboutToBlow`事件被触发了两次。

## 在匿名方法中使用`static`（C# 9.0 新特性）

前面的示例演示了匿名方法与在方法自身作用域之外声明的变量进行交互。虽然这可能是你的意图，但它破坏了封装性，并可能在程序中引入意外的副作用。回顾第 4 章，局部函数可以通过将其设置为`static`来与包含代码隔离，如下例所示：

```
static int AddWrapperWithStatic(int x, int y)
{
    // 在此处进行一些验证
    return Add(x, y);

    static int Add(int x, int y)
    {
        return x + y;
    }
}
```

在 C# 9.0 中，匿名方法也可以标记为`static`，以保持封装性并确保该方法不会向包含代码中引入任何副作用。例如，请参见此处更新后的匿名方法：

```
c1.AboutToBlow += static delegate
{
    // 这会导致编译错误，因为它被标记为 static
    aboutToBlowCounter++;
    Console.WriteLine("Eek! Going too fast!");
};
```

由于匿名方法试图访问在其作用域之外声明的变量，上述代码将无法编译。要消除编译错误，请注释掉（或删除）更新计数器的代码行：

```
c1.AboutToBlow += static delegate
{
    //aboutToBlowCounter++;
    Console.WriteLine("Eek! Going too fast!");
};
```

## 在匿名方法中使用弃元（C# 9.0 新特性）

第 3 章中介绍的弃元，在 C# 9.0 中已更新，可用于匿名方法的输入参数，但有一个注意事项。由于下划线（`_`）在 C# 的早期版本中是合法的变量标识符，因此匿名方法中必须使用两个或更多弃元，才能被当作弃元处理。

例如，以下代码创建了一个`Func`委托，该委托接受两个整数并返回另一个整数。此实现忽略了传入的任何变量，并返回`42`：

```
Console.WriteLine("******** Discards with Anonymous Methods ********");

Func<int, int, int> constant = delegate (int _, int _) { return 42; };

Console.WriteLine("constant(3,4)={0}", constant(3, 4));
```



