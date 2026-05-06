# 第 12 章 ■ 委托、事件和 Lambda 表达式

请注意，`MyGenericDelegate<T>` 定义了一个类型参数，该参数表示要传递给委托目标方法的参数。在创建此类型的实例时，需要指定类型参数的值，以及委托将调用的方法名称。因此，如果你指定了字符串类型，就需要向目标方法传递一个字符串值。

```
// 创建 MyGenericDelegate<T> 的实例
// 并将 string 作为类型参数。
MyGenericDelegate<string> strTarget = StringTarget;
strTarget("Some string data");
```

鉴于 `strTarget` 对象的格式，`StringTarget()` 方法现在必须接受一个字符串作为参数。

```
static void StringTarget(string arg)
{
    Console.WriteLine(
        "大写形式的参数是：{0}", arg.ToUpper());
}
```

## 泛型 `Action<>` 和 `Func<>` 委托

在本章中，你已经看到，当你想使用委托在应用程序中实现回调时，通常需要遵循以下步骤：

1. 定义一个与目标方法格式匹配的自定义委托。
2. 创建自定义委托的实例，并将方法名称作为构造函数参数传入。
3. 通过对委托对象调用 `Invoke()` 来间接调用该方法。

采用这种方法时，你最终通常会定义几个自定义委托，而这些委托可能除了当前任务之外再也不会被用到（例如 `MyGenericDelegate<T>`、`CarEngineHandler` 等）。虽然在某些情况下，你的项目确实需要一个自定义的、具有唯一名称的委托类型，但其他时候，委托类型的具体*名称*并不重要。在许多情况下，你只是想要“某个委托”，它接受一组参数，并且可能有一个非 void 的返回值。在这些情况下，你可以使用框架内置的 `Action<>` 和 `Func<>` 委托类型。为了说明它们的实用性，创建一个名为 `ActionAndFuncDelegates` 的新控制台应用程序项目。

泛型 `Action<>` 委托定义在 `System` 命名空间中，你可以使用这个泛型委托来“指向”一个最多接受 *16 个参数*（这应该足够了！）并返回 void 的方法。现在回想一下，因为 `Action<>` 是一个泛型委托，你还需要指定每个参数的基础类型。

更新你的 `Program.cs` 文件，定义一个接受三个（或更多）不同参数的新静态方法。示例如下：

```
// 这是 Action<> 委托的目标方法。
static void DisplayMessage(string msg, ConsoleColor txtColor, int printCount)
{
    // 设置控制台文本颜色。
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

现在，你无需手动构建自定义委托来将程序流程传递给 `DisplayMessage()` 方法，可以直接使用现成的 `Action<>` 委托，如下所示：

```
Console.WriteLine("***** 使用 Action 和 Func 的乐趣 *****");

// 使用 Action<> 委托指向 DisplayMessage。
Action<string, ConsoleColor, int> actionTarget =
    DisplayMessage;
actionTarget("Action 消息！", ConsoleColor.Yellow, 5);

Console.ReadLine();
```

如你所见，使用 `Action<>` 委托省去了你定义自定义委托类型的麻烦。但是，请记住，`Action<>` 委托类型只能指向返回 void 的方法。如果你想指向一个有返回值的方法（并且不想自己编写自定义委托），可以使用 `Func<>`。

泛型 `Func<>` 委托可以指向那些（像 `Action<>` 一样）最多接受 16 个参数并具有自定义返回值的方法。为了说明这一点，将以下新方法添加到 `Program.cs` 文件中：

```
// Func<> 委托的目标方法。
static int Add(int x, int y)
{
    return x + y;
}
```



##### 排版后的内容

在本章前面部分，我让你构建了一个自定义的 `BinaryOp` 委托来“指向”加法和减法方法。不过，你可以使用接受三个类型参数的 `Func<>` 版本来简化操作。请注意，`Func<>` 的*最后一个*类型参数*始终*是方法的返回值。为了巩固这一点，假设 `Program.cs` 文件还定义了以下方法：

```
static string SumToString(int x, int y)
{
    return (x + y).ToString();
}
```

现在，调用代码可以像这样调用这些方法：

```
Func<int, int, int> funcTarget = Add;
int result = funcTarget.Invoke(40, 40);
Console.WriteLine("40 + 40 = {0}", result);
```

```
Func<int, int, string> funcTarget2 = SumToString;
string sum = funcTarget2(90, 300);
Console.WriteLine(sum);
```

无论如何，既然 `Action<>` 和 `Func<>` 可以省去手动定义自定义委托的步骤，你可能会想是否应该一直使用它们。答案与编程的许多方面一样，是“视情况而定”。在许多情况下，`Action<>` 和 `Func<>` 会是首选方案（并非双关语）。然而，如果你需要一个具有自定义名称的委托，并且你认为这个名称有助于更好地描述你的问题领域，那么构建一个自定义委托就像编写一行代码语句一样简单。在本书剩余部分的学习中，你将看到这两种方法。

> **注意** 许多重要的 .NET API 都大量使用了 `Action<>` 和 `Func<>` 委托，包括并行编程框架和 LINQ（以及其他）。

至此，我们对委托类型的初步介绍就告一段落了。接下来，让我们进入相关主题：C# 的 `event` 关键字。

##### 理解 C# 事件

委托是一种有趣的构造，它们使得内存中的对象能够进行双向通信。然而，直接使用原始委托可能需要编写一些样板代码（定义委托、声明必要的成员变量、创建自定义的注册和注销方法以保持封装性等）。

此外，当你将原始委托用作应用程序的回调机制时，如果没有将类的委托成员变量定义为私有，调用者将能够直接访问委托对象。在这种情况下，调用者可以将变量重新赋值给一个新的委托对象（实际上会删除当前要调用的函数列表），更糟糕的是，调用者将能够直接调用委托的调用列表。为了演示这个问题，创建一个名为 `PublicDelegateProblem` 的新控制台应用程序，并添加以下对之前 `CarDelegate` 示例中 `Car` 类的重写（和简化）版本：

```
namespace PublicDelegateProblem;

public class Car
{
    public delegate void CarEngineHandler(string msgForCaller);

    // 现在是一个公共成员！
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

请注意，你不再拥有封装了自定义注册方法的私有委托成员变量。因为这些成员确实是公共的，调用者可以直接访问 `ListOfHandlers` 成员变量，将其重新赋值给新的 `CarEngineHandler` 对象，并且可以随时调用该委托。

```
using PublicDelegateProblem;

Console.WriteLine("***** 啊！没有封装！*****\n");

// 创建一辆 Car。
Car myCar = new Car();

// 我们可以直接访问委托！
myCar.ListOfHandlers = CallWhenExploded;
myCar.Accelerate(10);

// 我们现在可以将其赋值给一个全新的对象...
// 这至少会造成混淆。
myCar.ListOfHandlers = CallHereToo;
myCar.Accelerate(10);

// 调用者甚至可以直接调用委托！
myCar.ListOfHandlers.Invoke("嘻嘻，嘻嘻...");

Console.ReadLine();

static void CallWhenExploded(string msg)
{
    Console.WriteLine(msg);
}

static void CallHereToo(string msg)
{
    Console.WriteLine(msg);
}
```



