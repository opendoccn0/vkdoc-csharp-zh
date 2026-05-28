# 第 9 章 列表、委托和 Lambda 表达式

## 使用委托

委托概念自 C# 诞生之初就已存在。委托是一种没有类型的方法。例如，考虑以下类型定义：

```
interface IExample {
    void Method();
}
```

如果该接口被转换为委托，它将看起来像这样：

```
delegate void Method();
```

委托和接口扮演着相同的角色，因为它们都是没有实现的类型，用于构建组件。一个接口可以有多个方法和属性。委托是一个方法声明，只能定义参数和返回类型。委托的目的是定义一种通用的方法调用机制，而无需实现接口带来的额外负担。

在上一节提出的问题中，委托解决方案所使用的方法是定义一个执行迭代的功能块，称为迭代器。然后，为了对迭代执行某些操作，通过委托集成另一个功能块。结果是，我们有两个独立的功能块，通过组件方法论集成在一起。

以下是使用委托的完整重写`foreach`代码：

```
public delegate void ProcessValue(int value);

public static class Extensions {
    public static void Iterate(this ICollection<int> collection, ProcessValue cb) {
        foreach (int element in collection) {
            cb(element);
        }
    }
}

static class Tests {
    static int _runningTotal;
    static void ProcessRunningTotal(int value) {
        _runningTotal += value;
    }

    static int _maxValue;
    static void ProcessMaximumValue(int value) {
        if (value > _maxValue) {
            _maxValue = value;
        }
    }

    static void DoRunningTotalAndMaximum() {
        List<int> lst = new List<int> { 1, 2, 3, 4 };
        _runningTotal = 0;

        lst.Iterate(new ProcessValue(ProcessRunningTotal));

        Console.WriteLine("Running total is (" + _runningTotal + ")");
        _maxValue = int.MinValue;

        lst.Iterate(new ProcessValue(ProcessMaximumValue));

        Console.WriteLine("Maximum value is (" + _maxValue + ")");
    }

    public static void RunAll() {
        DoRunningTotalAndMaximum();
    }
}
```

## 声明委托并使用扩展方法

代码的开头是包含 `delegate` 关键字的单行语句。

```
public delegate void ProcessValue(int value);
```

委托的声明位于类或接口的作用域之外，但委托的使用必须在类的上下文中。因此，虽然声明不需要外围类型，但实现则需要。

委托的类型是方法的标识符，在本例中为 `ProcessValue`。

在代码示例中，该委托将用于为迭代器提供通用的回调机制。以下是迭代器的声明方式：

```
public static class Extensions {
    public static void Iterate(this IList<int> collection, ProcessValue cb) {
        foreach (int element in collection) {
            cb(element);
        }
    }
}
```

`Extensions` 是一个包含静态方法的静态类。如第 4 章所述，这意味着 `Extensions` 永远无法作为类型进行实例化，因此要调用 `Iterate()` 方法，你需要使用以下语法：

`Extensions.Iterate(...);`

`Iterate()` 方法的第一个参数是要迭代的列表，第二个参数是一个委托实例。请注意，第一个参数使用了 `this` 关键字进行声明。想象一下，如果不使用 `this` 声明该方法，而是将其作为静态方法使用，调用结构将如下所示：

```
IList<int> collection;
ProcessValue cb;
Extensions.Iterate(collection, cb);
```

这种语法略显笨拙，因为它明确暗示需要知道某个方法是对列表进行操作的。更好的做法是，声明一个列表后，通过 IntelliSense 就能看到该方法的可用性。在 C# 3.0 中，这可以通过扩展方法实现，它允许开发者让某个类型看起来像是被扩展了，而实际上并未扩展该类型。因此，在本示例的上下文中，扩展方法允许你编写如下代码：

```
IList<int> collection;
ProcessValue cb;
collection.Iterate(cb);
```

`Iterate()` 方法看起来像是 `IList` 的扩展，而无需修改 `IList`。

扩展方法的声明方式是：拥有一个包含静态方法的静态类，并且第一个参数以 `this` 为前缀。在方法调用中不再需要这个第一个参数，但它代表了要被扩展的类型。

> **注意：** 扩展方法是实用性的，因此只应在你想扩展类型而又不修改类型时使用。当你使用标准的 .NET 类型（如 `int`、`double` 和 `IList`）时，或者因为修改类型成本过高时，可能会遇到这种情况。扩展方法仅用于在代码中重复使用的功能。你可以在一两次使用中引入它们，但长期这样做可能会引发问题，因为可能会出现重叠或冲突。

在 `Iterate()` 的实现中，使用 `foreach` 遍历集合的每个元素，然后在循环中，将变量 `cb` 当作方法一样调用。调用 `cb` 正是将迭代器与迭代处理过程分离的关键。想象一下，我们已经实现了一个计算运行总和或最大值的函数。要迭代所有元素，你需要用该函数实例化委托并调用 `Iterate()`，如下所示：

```
lst.Iterate(new ProcessValue(ProcessRunningTotal));
...
lst.Iterate(new ProcessValue(ProcessMaximumValue));
```

通过委托和扩展方法，我们创建了一个紧凑且简单的通用解决方案。想要自动迭代代码的代码只需提供一个委托实现即可。