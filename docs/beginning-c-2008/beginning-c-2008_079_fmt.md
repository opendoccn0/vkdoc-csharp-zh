# 列表、委托和 Lambda 表达式

通常，你会发现需要编写管理许多对象实例的代码。在第 8 章的示例中，许多对象实例是通过使用数组来管理的。在该章中，你了解到，与索引器和 `yield` 关键字结合使用的链表可以使一个普通的对象看起来像一个集合。本章介绍 .NET 集合类，它提供了一种管理一组对象实例的简便方法。将集合类想象成一个无限堆栈，可以在其中添加、迭代和检索内容。

本章首先讨论如何管理集合。然后，我们将看一个“感觉不对的代码”示例，并通过使用委托来改进它。接下来，我们将讨论匿名方法，最后讨论 lambda 表达式。

本章使用的项目结构是一个简单的控制台应用程序，但我们不会构建完整的应用程序。相反，我们将开发一组示例代码片段——不涉及测试或库。

## 管理集合

集合实际上是一个恰好指向许多其他对象的对象。将该描述与关系数据库进行比较，在关系数据库中，结果集可以包含单条记录、零条记录或多条记录。要与数据库交互，通常使用结构化查询语言（SQL），它将所有内容视为一个集合。不存在单条记录这样的东西。（在某些数据库实现中，SQL 已被扩展以允许与单条记录交互，但这样做的性能损失通常很高。）C# 集合中的性能水平很好，但易用性却不佳。

C# 提供了用于管理集合的集合类。C# 2.0 引入了一种不同的集合处理方法，解决了早期 C# 版本中出现的许多问题。在这里，我们将研究管理集合，包括 C# 2.0 之前的遗留应用程序，这将帮助你理解集合是如何使用的。

### C# 2.0 之前管理集合

在 C# 2.0 之前，主要的集合类存储在 `System.Collections` 命名空间中。以下是该命名空间中的一些类和接口：

- `ArrayList`：一个通用集合，使用内部数组管理所有引用的对象。该类处理数组大小增加的问题。
- `HashTable`：一个集合类，其中各个对象使用键/值对存储。在上一章中，索引器用于根据其标识符检索房间分组。你可以使用 `HashTable` 来实现相同的功能。
- `ICollection`：由 `ArrayList` 实现的接口，提供将引用复制到另一个数组的基本功能。
- `IDictionary`：由 `HashTable` 实现的接口，允许程序员将键与值关联。
- `IList`：由 `ArrayList` 实现的接口，提供用于操作项目集合的通用访问机制。
- `Queue`：实现先进先出（FIFO）机制的集合。在处理一组指令时，你可以使用队列。要处理的第一条指令将是添加到集合中的第一条指令。
- `Stack`：实现后进先出（LIFO）机制的集合。将其想象成自助餐厅里的一叠脏盘子。当一个盘子放在另一个盘子上面时，第一个要洗的盘子是最后添加到堆栈中的盘子。

所有集合类型——`ArrayList`、`HashTable`、`Queue` 和 `Stack`——都实现了一种存储一组类型的方法。集合类型之间的区别在于各个对象如何从集合中存储和检索。我们将在本章末尾进一步使用这些集合类型。

### 一个简单的集合示例

让我们通过一个使用 C# 2.0 之前风格的集合示例。我们将首先创建一个控制台应用程序，并将其命名为 `OneToManySamples`。然后，我们将添加一个新类（右键单击控制台应用程序项目，选择“添加”>“类”>“类”）。我们将其命名为 `Example.cs`，并将以下所有代码添加到其中：

```csharp
using System.Collections;

...

class Example {
    int _value;
    public int Value {
        get {
            return _value;
        }
        set {
            _value = value;
        }
    }
}

static class Tests {
    static void PlainVanillaObjects() {
        IList objects = new ArrayList();
        objects.Add(new Example { Value = 10 });
        objects.Add(new Example { Value = 20 });
        foreach (Example obj in objects) {
            Console.WriteLine("Object value (" + obj.Value + ")");
        }
    }

    public static void RunAll() {
        PlainVanillaObjects();
    }
}
```

这是 C# 2.0 之前编写的代码类型，它遵循一组标准步骤：

1. 定义自定义类型（此处为 `Example`）。
2. 实例化自定义类型并将实例添加到集合中。在示例中，两个 `Example` 实例被添加到集合类型 `ArrayList` 中。
3. 操作集合以允许你访问和操作自定义类型的实例。在示例中，集合 `ArrayList` 是 `IList` 的接口实例。

示例中加粗的代码是实际操作发生的地方。实例化 `ArrayList` 类型就是实例化一个集合管理器。然后，`ArrayList` 实例被赋值给变量 `objects`，其类型为 `IList`。而 `IList` 是一个接口，使得在面向组件的开发环境中使用集合成为可能。要添加两个对象到集合中，我们调用 `Add()` 方法两次。要迭代集合中的元素，我们使用 `foreach` 语句。

> **注意** 集合类可以在面向组件的应用程序的上下文中使用并非巧合。当微软创建其 .NET 库时，组件是库的重要组成部分。

要运行测试，请在控制台应用程序中打开 `Program.cs` 并按如下方式编辑：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Tests.RunAll();
    }
}
```

按 `Ctrl+F5` 运行应用程序并查看结果。

### 混合类型的问题

该示例代码之所以独特，是因为 `foreach` 语句能够正常工作，并且恰好知道集合中的对象类型为 `Example`。然而，以下代码向集合中添加了一个不同的对象，这将导致迭代失败：

```
class Another { }
```

```csharp
IList objects = new ArrayList();
objects.Add(new Example { Value = 10 });
objects.Add(new Example { Value = 20 });
objects.Add(new Another());
foreach (Example obj in objects) {
    Console.WriteLine("Object value (" + obj.Value + ")");
}
```

加粗的代码说明了集合对象包含两个 `Example` 实例和一个 `Another` 实例。这段代码能够编译通过，这可能会误导你，让你以为一切正常。如果你尝试运行该应用程序（无论是正常模式还是调试模式），你将看到以下内容：

```
Unable to cast object of type 'Another' to type 'Example'.
```

那么，一个集合是否应该包含多种类型？对此观点有支持和反对的论据，但问题并不在于能否混合类型。问题在于你*可以*混合类型，即使你并非真正有意这样做。

对混合类型使用 `foreach` 关键字将导致异常，因为在每次迭代中，集合中的对象都会被强制转换为 `Example` 类型。由于集合中的最后一个对象是 `Another` 类型，强制转换将失败，并生成异常。.NET 2.0 之前的集合无法强制类型一致性，这确实是一个问题。

如果你确实希望混合类型，正确的 `foreach` 循环应该像这样：

```csharp
foreach (object obj in objects) {
    if (obj is Example) {
        // ...
    }
    else if (obj is Another) {
        // ...
    }
}
```

## 值类型的问题

C# 2.0 之前的集合的另一个问题是存在性能问题。考虑以下操作值类型的代码：

```csharp
IList objects = new ArrayList();
objects.Add(1);
objects.Add(2);
foreach (int val in objects) {
    Console.WriteLine("Value (" + val + ")");
}
```

在该示例中，再次实例化了一个 `ArrayList`，但这次向集合中添加了数字 1 和 2。然后，在 `foreach` 语句中，对整数进行了迭代。代码可以工作，但存在隐藏的性能损失。添加到集合中的项是值类型，这意味着你操作的是基于栈的内存。

然而，`IList` 的定义使用的是对象。

```csharp
public interface IList : ICollection, IEnumerable
{
    // 方法
    int Add(object value);
    void Clear();
    bool Contains(object value);
    int IndexOf(object value);
    void Insert(int index, object value);
    void Remove(object value);
    void RemoveAt(int index);
    // 属性
    bool IsFixedSize { get; }
    bool IsReadOnly { get; }
    object this[int index] { get; set; }
}
```

`IList` 的定义方式以及值类型的定义方式应该会引发警报。`object` 是引用类型，因此我们遇到了冲突：`IList` 存储引用类型，但 `int` 是值类型。

这是怎么回事呢？实际上，.NET 环境识别到了冲突并添加了一个修复方案。不要将这个修复方案视为一种权宜之计，而应将其视为解决所有像 .NET 这样的虚拟机环境都需要处理的问题的一种方式。.NET 环境使用术语*装箱*和*拆箱*来表示将值类型转换为引用类型（装箱），然后再转换回来（拆箱）。

为了理解装箱和拆箱，让我们考虑一下上下文。我们将创建一个引用值类型的列表。数组是存储在堆上的引用类型，但值类型存储在栈上。如果我们设置数组来引用栈上的数据，就会遇到一致性问题，因为栈会发生变化。因此，我们需要将内存从栈移动到堆。但这会违反值类型背后的原则。解决方案就是装箱和拆箱这种折中方案。

为了说明装箱的作用，我编写了一些与值类型装箱类似的代码。不同之处在于我的代码是显式的，而装箱是自动完成的。

```csharp
class ReferenceHeap {
    public int Value;
}
...
public static void Method() {
    int onStack = 1;
    ReferenceHeap onHeap = new ReferenceHeap { Value = onStack };
}
```

在示例中，`Method()`声明了值类型`onStack`，它是在方法的上下文中分配的，因此位于栈上。类型`ReferenceHeap`是一个类，因此是引用类型。所以，其所有数据都自动存储在堆上。当变量`onHeap`被分配和初始化时，`onStack`中的值被移动到堆上并赋值给实例`onHeap`。这就是装箱的作用，只不过C#会自动且透明地完成。当你使用C# 2.0之前的列表时，所有值类型都会被自动装箱和拆箱。

> **注意** 请务必记住，装箱和拆箱时，你是在传递值。因此，如果变量`onStack`被更改，`onHeap`的值不会改变。

拆箱指的是将值从堆移动到栈，在示例中，这意味着将值从变量`onHeap`传输到`onStack`。

装箱/拆箱是自动发生的，但会有性能开销，因为需要分配和分配内存。

## 管理 C# 2.0 之后的集合

刚才提到的两个集合问题（存储混合对象类型以及装箱/拆箱的性能开销）促使微软仔细考虑解决方案。经过大量讨论和辩论，微软引入了.NET 泛型。简而言之，.NET 泛型通过强制类型解决了这两个集合问题。（.NET 泛型也解决了更广泛的问题。）集合是.NET 泛型的理想应用，因为集合是实用性的。

例如，你不会使用集合来解决计算税款的问题。相反，你会使用集合来创建一个收入集合和一个扣除额集合。

以下是使用基于.NET 泛型的集合的示例：

```csharp
IList<Example> lst = new List<Example>();
lst.Add(new Example { Value = 10 });
lst.Add(new Example { Value = 20 });
foreach(Example item in lst) {
    Console.WriteLine( "item (" + item.Value + ")");
}
```

加粗的行代表了基于.NET 泛型的代码。用于添加对象和`foreach`循环的代码与C# 2.0之前的示例中使用的代码相同。

尖括号（`<>`）内是一个标识符，代表通用方法的一种特化。当你声明`IList`或`List`时，括号内的内容是在说：“我希望我的集合包含括号内定义的类型实例。”你不能添加与`IList`或`List`中定义的类型无关的类型，因此以下代码将无法编译：

```csharp
lst.Add(new Another());
```

.NET 泛型集合是类型安全的，不允许混合类型。它只允许`Example`类型的对象。

当你像这样声明一个列表时：

```csharp
IList<Example> lst;
```

你是在说该列表有一个像这样声明的方法：`void Add(Example item);`

如果你使用C# 3.0编程，你应该使用C# 2.0及更高版本的集合类。非.NET 泛型集合类在很大程度上是遗留代码。只要可能，请使用基于.NET 泛型的集合类。

现在你已经知道如何管理对象集合，下一节将介绍一个常见的与集合相关的问题，然后演示如何解决该问题。

## 感觉不对的代码案例

让我们从一个常见问题开始：对集合中所有元素求和。考虑以下代码：

```csharp
IList<int> elements = new List<int>();
elements.Add(1);
elements.Add(2);
elements.Add(3);
int runningTotal = 0;
foreach (int value in elements) {
    runningTotal += value;
}
```

这段代码包含三个部分：`elements`的初始化、向`elements`添加数字，以及遍历`elements`中的所有值并将其累加到变量`runningTotal`。这段代码看起来可以接受。但是，假设你需要编写另一段代码，不是计算总和，而是查找最大值，如下所示：

```csharp
IList<int> elements = new List<int>();
elements.Add(1);
elements.Add(2);
elements.Add(3);
int maxValue = int.MinValue;
foreach (int value in elements) {
    if (value > maxValue) {
        maxValue = value;
    }
}
```

两段代码之间的差异在加粗的代码行中显示。初始化不同，这没问题，但内部循环不同，这就有问题了。在代码库中，这种重复并不明显，但如果你想合并代码库呢？以下代码同时执行了求和与查找最大值：

```csharp
IList<int> elements = new List<int>();
elements.Add(1);
elements.Add(2);
elements.Add(3);
int runningTotal = 0;
foreach (int value in elements) {
    runningTotal += value;
}
Console.WriteLine("RunningTotal (" + runningTotal + ")");
int maxValue = int.MinValue;
foreach (int value in elements) {
    if (value > maxValue) {
        maxValue = value;
    }
}
Console.WriteLine("Maximum value is (" + maxValue + ")");
```

另一种变体如下所示：

```csharp
IList<int> elements = new List<int>();
elements.Add(1);
elements.Add(2);
elements.Add(3);
int runningTotal = 0;
int maxValue = int.MinValue;
foreach (int value in elements) {
    if (value > maxValue) {
        maxValue = value;
    }
    runningTotal += value;
}
```

无论我们采用哪种变体，我们都在使用复制粘贴作为解决问题的方法。对于一两个实例，编写`foreach`循环问题不大，但如果你需要在十几个地方使用迭代代码，那就会很麻烦。这种类型的代码更难维护和扩展。

# 提高代码效率：使用抽象基类委托

提高代码效率的一种方法是将代码委托给一个抽象基类，该基类被实现为计算总和或最大值。以下是完整代码。（如果你想测试这段代码，可以将这三个类分别放在名为`IteratorBaseClass.cs`、`RunningTotal.cs`和`MaximumValue.cs`的文件中。）

```csharp
abstract class IteratorBaseClass {
    IList<int> _collection;
    protected IteratorBaseClass(IList<int> collection) {
        _collection = collection;
    }
    protected abstract void ProcessElement(int value);
    public IteratorBaseClass Iterate() {
        foreach (int element in _collection) {
            ProcessElement(element);
        }
        return this;
    }
}

class RunningTotal : IteratorBaseClass {
    public int Total;
    public RunningTotal(IList<int> collection) : base(collection) {
        Total = 0;
    }
    protected override void ProcessElement(int value) {
        Total += value;
    }
}

class MaximumValue : IteratorBaseClass {
    public int MaxValue;
    public MaximumValue(IList<int> collection) : base(collection) {
        MaxValue = int.MinValue;
    }
    protected override void ProcessElement(int value) {
        if (value > MaxValue) {
            MaxValue = value;
        }
    }
}

static void Main(string[] args) {
    IList<int> elements = new List<int>();
    elements.Add(1);
    elements.Add(2);
    elements.Add(3);
    Console.WriteLine("RunningTotal (" +
        ((new RunningTotal(elements).Iterate()) as RunningTotal).Total +
        ") Maximum Value (" +
        ((new MaximumValue(elements).Iterate()) as MaximumValue).MaxValue +
        ")");
}
```