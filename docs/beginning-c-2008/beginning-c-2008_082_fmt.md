# 实现委托

实现委托非常简单。你只需在类中声明一个具有相同方法签名的方法即可。委托既可以使用静态方法实现，也可以使用实例方法实现，两者皆可。以下代码演示了如何使用这两种方法实现 `ProcessValue` 委托：

```csharp
class DelegateImplementations
{
    void InstanceProcess(int value) { }
    static void StaticProcess(int value) { }

    public static ProcessValue StaticInstantiate()
    {
        return new ProcessValue(StaticProcess);
    }

    public ProcessValue InstanceInstantiate()
    {
        return new ProcessValue(InstanceProcess);
    }
}
```

在示例中，`InstanceProcess()` 和 `StaticProcess()` 方法都是委托 `ProcessValue` 的实现。委托缺乏关联性。当你在类中实现接口的方法时，你知道哪些方法属于哪些接口。但对于委托，你就没有这么幸运了。如果你有两个参数和返回类型签名完全相同的委托，那么一个具有相同签名的方法可以用于这两个委托的定义。

要让方法被识别为委托，你需要查看 `StaticInstantiate()` 和 `InstanceInstantiate()` 方法。每个方法都使用 `new` 关键字实例化委托，并且每个实例化都有一个构造函数参数，即要与委托实例关联的方法。请注意 `StaticInstantiate()` 是如何使用 `StaticProcess()` 方法实例化委托的。这是可行的，因为这两个方法都是静态的。由于静态方法被转换为委托，因此无论委托被实例化多少次，调用的都是同一个方法实例。

`InstanceInstantiate()` 的实现实例化了一个包装了 `InstanceProcess()` 方法的委托。你可能会认为 `InstanceInstantiate()` 和 `StaticInstantiate()` 的行为类似（因为它们的代码相似），但这两种实例化方法之间有一个很大的区别：要执行 `InstanceInstantiate()`，你需要实例化 `DelegateImplementations`。这是一个重要的考量。请看以下源代码，它使用了实例化后的 `DelegateImplementations`：

```csharp
public ProcessValue GetMeADelegate()
{
    DelegateImplementations cls = new DelegateImplementations();
    return cls.InstanceInstantiate();
}
```

在 `GetMeADelegate()` 的实现中，实例化了 `DelegateImplementations` 类并调用了 `InstanceInstantiate()` 方法。由于 `cls` 的作用域在 `GetMeADelegate()` 方法的上下文中，你可能会认为 `cls` 在方法调用结束后会被垃圾回收。但事实并非如此。当调用 `InstanceInstantiate()` 方法时，会实例化一个委托，该委托引用了 `InstanceProcess()` 方法。尽管委托引用了一个方法，但类实例 `cls` 也被引用了，因此无法被垃圾回收。

> **注意** 关于委托的经验法则是：如果委托引用了一个实例方法，那么该委托会保持对对象的引用，因此该对象不符合垃圾回收的条件。

现在让我们来看一下运行总和与最大值的示例，并了解委托是如何实现的。

```csharp
static class Tests
{
    static int _runningTotal;

    static void ProcessRunningTotal(int value)
    {
        _runningTotal += value;
    }

    static int _maxValue;

    static void ProcessMaximumValue(int value)
    {
        if (value > _maxValue)
        {
            _maxValue = value;
        }
    }
}
```

`ProcessRunningTotal()` 和 `ProcessMaximumValue()` 方法都具有与 `ProcessValue()` 相同的签名，因此它们都是委托的候选方法。在每个委托实现中，要么计算运行总和，要么查找最大值。以下代码使用了这些委托：

```csharp
static void DoRunningTotalAndMaximum()
{
    List<int> lst = new List<int> { 1, 2, 3, 4 }; _runningTotal = 0;

    lst.Iterate(new ProcessValue(ProcessRunningTotal));

    Console.WriteLine("Running total is (" + _runningTotal + ")"); _maxValue = int.MinValue;

    lst.Iterate(new ProcessValue(ProcessMaximumValue));

    Console.WriteLine("Maximum value is (" + _maxValue + ")");
}
```

在该示例中，`DoRunningTotalAndMaximum()` 方法使用对象初始化器语法实例化并赋值 `lst`。然后，为了遍历各个元素，调用了 `lst.Iterate()` 方法，并传入指向 `ProcessRunningTotal()` 方法的委托。在计算并显示累加总和后，接着计算并显示最大值。

委托解决方案比之前的抽象基类解决方案更简洁。其最大优势在于能够使用更小、更零散的方法来解决问题。实现或使用委托并不困难。

## 使用匿名方法

从 C# 2.0 开始，可以通过使用匿名方法来简化委托的实现。在之前的委托示例中，用于计算累加总和或查找最大值的代码是在类型内部定义的显式方法中。

当使用匿名方法时，方法的代码是在方法调用内部定义的。

匿名方法的方式仍然使用相同的类迭代器和委托 `ProcessValue`。

变化在于迭代器和 `ProcessValue()` 的使用方式。委托实现方法 `ProcessRunningTotal()` 和 `ProcessMaximumValue()` 不再是必需的。调用代码更改如下：

```csharp
List<int> lst = new List<int> { 1, 2, 3, 4 }; int runningTotal = 0;

lst.Iterate(
    delegate(int value) {
        runningTotal += value;
    });

Console.WriteLine("Running total is (" + runningTotal + ")"); int maxValue = int.MinValue;

lst.Iterate(
    delegate(int value) {
        if (value > maxValue) {
            maxValue = value;
        }
    });

Console.WriteLine("Maximum value is (" + maxValue + ")");
```

匿名方法显示在加粗的代码中。匿名方法是在另一个方法上下文中的完整方法声明。该方法的签名是标识符 `delegate`，后跟所定义委托的参数。你不需要定义返回值，因为它隐含在委托 `ProcessValue()` 的声明中。

匿名方法背后的理论有点晦涩，因为匿名方法代码在声明时并不会被执行。理解匿名方法的最佳方式是将其视为一种声明稍后才会执行的代码的方式。

如果你查看第一段加粗的代码，会发现其实现与 `ProcessRunningTotal()` 方法完全相同。通过为累加总和声明一个匿名方法，我们的代码相当于在说：“嘿，无论你什么时候准备好做某事，这是你应该执行的代码。”查看这两个匿名方法的实现，你会看到它们引用了在父方法上下文中声明的状态。匿名方法的一大优势是能够共享状态。

使用匿名方法而非正式定义的方法的原因，是能够编写紧凑的代码来解决问题，而无需牺牲可移植性。

## 使用委托进行多播

前面的示例展示了委托与其实现之间的一对一关系。然而，委托天生就支持多播。考虑一下维护累加总和并查找最大值的迭代器示例。没有必要遍历列表两次。以下代码是重写后的示例，通过单次迭代调用两个委托实现：

# C# 委托与 Lambda 表达式

```csharp
List<int> lst = new List<int> { 1, 2, 3, 4 }; int runningTotal = 0;
int maxValue = int.MinValue;

ProcessValue anonymous = new ProcessValue(
    delegate(int value) {
        runningTotal += value;
    });

anonymous += new ProcessValue(
    delegate(int value) {
        if (value > maxValue) {
            maxValue = value;
        }
    });

lst.Iterate(anonymous);

Console.WriteLine("Running total is (" + runningTotal + ")"); Console.WriteLine("Maximum value is (" + maxValue + ")");
```

在该示例中，加粗部分是将委托实现赋值并添加到变量中的过程。变量 `anonymous` 是一个单一变量，当使用委托表示法调用时，它代表一个单一方法调用。.NET 运行时理解一个单一变量可以引用多个委托实现，并添加了所有处理多播的底层机制。这种多播的结果是，我们只需要调用 `Iterate()` 一次即可执行两个操作。

要从变量中移除一个委托实现，请使用 `-=` 运算符。

```csharp
void RemoveDelegate(ProcessValue toRemove) {
    anonymous -= toRemove;
}
```

## 使用 Lambda 表达式

现在，我们准备通过创建 lambda 表达式来解决这个问题，它使用了与匿名方法相同的理念。以下是我们示例的完整代码——已修改为使用 lambda 表达式：

```csharp
public static class Extensions {
    public static void Iterate(this ICollection<int> collection, Func<int, bool> lambda) {
        foreach (int element in collection) {
            lambda(element);
        }
    }
}

static class Tests {
    static void DoRunningTotalAndMaximum() {
        List<int> lst = new List<int> { 1, 2, 3, 4 }; int runningTotal = 0;

        lst.Iterate(
            (value) => {
                runningTotal += value;
                return true;
            });

        Console.WriteLine("Running total is (" + runningTotal + ")"); int maxValue = int.MinValue;

        lst.Iterate(
            (value) => {
                if (value > maxValue) {
                    maxValue = value;
                }
                return true;
            });

        Console.WriteLine("Maximum value is (" + maxValue + ")");
    }

    public static void RunAll() {
        DoRunningTotalAndMaximum();
    }
}
```

加粗的代码是来自匿名方法示例的修改代码。编写使用 lambda 表达式的代码时，第一个主要变化是你不需要定义委托——相反，它们是预定义的。考虑以下声明：`Func<int, bool> MyMethod;`

该声明表示一个参数类型为 `int`、返回类型为 `bool` 的方法，即以下方法：

```csharp
bool MyMethod(int value) { return false; }
```

.NET API 允许你使用相同的方法来定义最多包含五个参数的方法。如果你有一个包含五个参数的方法，那么将会有六个 .NET 泛型参数——最后一个将是方法的返回类型（`bool`）。

`Func<int, int, bool, int, int, bool> FiveArgs;`

如果你有一个没有参数的方法，一个单一的 .NET 泛型参数将代表返回类型。

`Func<bool> NoArgs;`

没有必要声明委托标识符，因为借助 .NET 泛型和委托声明，你可以定义所需的任何方法声明组合。

唯一无法实现的方法声明是一个没有参数且没有返回类型的委托方法。

> **注意：** 如果你想定义一个没有返回类型的 `Func<>`，那么你需要定义一个显式委托，例如 `void Func()`。你仍然可以使用 lambda 表达式，因为 C# 编译器会进行调整并适配正确的代码。

让我们看看代码中取代了实现 `int` 参数和 `bool` 返回类型委托签名的匿名方法的 lambda 表达式：

```csharp
(value) => {
    runningTotal += value;
    return true;
}
```

lambda 表达式没有像 `delegate` 这样的关键字，也没有委托标识符。