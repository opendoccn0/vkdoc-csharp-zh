# 重载与泛型

在第 2 章中，你学习了重载（overloading）是定义单个方法的多个版本的行为，这些版本通过参数的数量或类型来区分。

虽然重载在面向对象语言中是一个有用的特性，但一个问题是你很容易最终得到大量本质上做同一件事的方法。例如，假设你需要构建一些方法，这些方法可以使用简单的交换例程来交换两个数据。你可能会先编写一个新的静态类，其中包含一个可以对整数进行操作的方法，如下所示：

```csharp
namespace CustomGenericMethods;

static class SwapFunctions
{
    // Swap two integers.
    static void Swap(ref int a, ref int b)
    {
        int temp = a;
        a = b;
        b = temp;
    }
}
```

到目前为止，一切顺利。但现在假设你还需要交换两个`Person`对象；这将需要编写`Swap()`的一个新版本。

```csharp
// Swap two Person objects.
static void Swap(ref Person a, ref Person b)
{
    Person temp = a;
    a = b;
    b = temp;
}
```

毫无疑问，你可以预见这会走向何方。如果你还需要交换浮点数、位图、汽车、按钮等，你将不得不构建更多的方法，这将变成一场维护噩梦。你可以构建一个对`object`参数进行操作的单一（非泛型）方法，但随后你会面临本章前面检查过的所有问题，包括装箱、拆箱、缺乏类型安全、显式强制转换等等。

每当你有一组仅因传入参数而不同的重载方法时，这就是一个线索，表明泛型可以让你的生活更轻松。考虑以下可以交换任意两个`T`的泛型`Swap<T>()`方法：

```csharp
// This method will swap any two items.
// as specified by the type parameter <T>.
static void Swap<T>(ref T a, ref T b)
{
    Console.WriteLine("You sent the Swap() method a {0}", typeof(T));
    T temp = a;
    a = b;
    b = temp;
}
```

注意，泛型方法是通过在方法名之后、参数列表之前指定类型参数来定义的。在这里，你声明`Swap<T>()`方法可以对类型`<T>`的任意两个参数进行操作。为了增加一点趣味，你还使用 C#的`typeof()`操作符将所提供占位符的类型名称打印到控制台。现在考虑以下调用代码，它交换整数和字符串：

```csharp
Console.WriteLine("***** Fun with Custom Generic Methods *****\n");

// Swap 2 ints.
int a = 10, b = 90;
Console.WriteLine("Before swap: {0}, {1}", a, b);
SwapFunctions.Swap<int>(ref a, ref b);
Console.WriteLine("After swap: {0}, {1}", a, b);
Console.WriteLine();

// Swap 2 strings.
string s1 = "Hello", s2 = "There";
Console.WriteLine("Before swap: {0} {1}!", s1, s2);
SwapFunctions.Swap<string>(ref s1, ref s2);
Console.WriteLine("After swap: {0} {1}!", s1, s2);
Console.ReadLine();
```

输出如下所示：

```
***** Fun with Custom Generic Methods *****

Before swap: 10, 90
You sent the Swap() method a System.Int32
After swap: 90, 10

Before swap: Hello There!
You sent the Swap() method a System.String
After swap: There Hello!
```

这种方法的主要好处是你只需要维护`Swap<T>()`的一个版本，但它可以以类型安全的方式对任何给定类型的任意两个项进行操作。更好的是，基于栈的项留在栈上，而基于堆的项留在堆上！

## 类型参数推断

当你调用像`Swap<T>`这样的泛型方法时，如果（且仅当）泛型方法需要参数，你可以选择省略类型参数，因为编译器可以根据成员参数推断出类型参数。例如，你可以通过将以下代码添加到你的顶级语句中来交换两个`System.Boolean`值：

```csharp
// Compiler will infer System.Boolean.
bool b1 = true, b2 = false;
Console.WriteLine("Before swap: {0}, {1}", b1, b2);
SwapFunctions.Swap(ref b1, ref b2);
Console.WriteLine("After swap: {0}, {1}", b1, b2);
```

即使编译器可以根据用于调用`Swap()`的数据类型发现正确的类型参数，上述代码也能正常工作。



声明`b1`和`b2`时，你应该养成始终显式指定类型参数的习惯。

`SwapFunctions.Swap<bool>(ref b1, ref b2);`

第 10 章 ■ 集合与泛型

这向你的程序员同伴清楚地表明，这个方法确实是泛型的。此外，类型参数推断仅在泛型方法至少有一个参数时才有效。例如，假设你在`Program.cs`文件中有以下泛型方法：

```csharp
static void DisplayBaseClass<T>()
{
    // BaseType 是一种用于反射的方法，
    // 这将在第 17 章中讨论。
    Console.WriteLine("Base class of {0} is: {1}.", typeof(T), typeof(T).BaseType);
}
```

在这种情况下，你必须在调用时提供类型参数。

```csharp
// 如果方法不接受参数，则必须提供类型参数。
DisplayBaseClass<int>();
DisplayBaseClass<string>();

// 编译器错误！没有参数？必须提供占位符！
// DisplayBaseClass();

Console.ReadLine();
```

当然，泛型方法不必像这些示例中那样是静态的。非泛型方法的所有规则和选项同样适用。

**创建自定义泛型结构和类**

现在你已经了解了如何定义和调用泛型方法，是时候将注意力转向在一个名为`GenericPoint`的新控制台应用程序项目中构建泛型结构（构建泛型类的过程是相同的）了。假设你构建了一个泛型`Point`结构，它支持一个类型参数，该参数表示`(x, y)`坐标的底层存储。调用者可以像这样创建`Point<T>`类型：

```csharp
// 使用 int 的 Point。
Point<int> p = new Point<int>(10, 10);

// 使用 double 的 Point。
Point<double> p2 = new Point<double>(5.4, 3.3);

// 使用 string 的 Point。
Point<string> p3 = new Point<string>("", "3");
```

一开始，使用字符串创建一个点可能看起来有点奇怪，但考虑一下虚数的情况。那么，使用字符串来表示点的`X`和`Y`值可能就说得通了。无论如何，这展示了泛型的能力。以下是`Point<T>`的完整定义：

```csharp
namespace GenericPoint;

// 一个泛型 Point 结构。
public struct Point<T>
{
    // 泛型状态数据。
    private T _xPos;
    private T _yPos;

    // 泛型构造函数。
    public Point(T xVal, T yVal)
    {
        _xPos = xVal;
        _yPos = yVal;
    }

    // 泛型属性。
    public T X
    {
        get => _xPos;
        set => _xPos = value;
    }

    public T Y
    {
        get => _yPos;
        set => _yPos = value;
    }

    public override string ToString() => $"[{_xPos}, {_yPos}]";
}
```

如你所见，`Point<T>`在其字段数据、构造函数参数和属性定义的定义中利用了其类型参数。

**泛型的默认值表达式**

随着泛型的引入，C#的`default`关键字被赋予了双重身份。除了在`switch`结构中使用外，它还可以用于将类型参数设置为其默认值。这很有帮助，因为泛型类型事先不知道实际的占位符，这意味着它无法安全地假设默认值是什么。类型参数的默认值如下：

*   数值的默认值为`0`。
*   引用类型的默认值为`null`。
*   结构的字段被设置为`0`（对于值类型）或`null`（对于引用类型）。

要重置`Point<T>`的实例，你可以直接将`X`和`Y`值设置为`0`。但这假设调用者只会提供数值数据。字符串版本怎么办？这就是`default(T)`语法派上用场的地方。`default`关键字将变量重置为该变量数据类型的默认值。添加一个名为`ResetPoint()`的方法，如下所示：

```csharp
// 将字段重置为类型参数的默认值。
// "default" 关键字在 C# 中被重载。
// 当与泛型一起使用时，它表示类型参数的默认值。
public void ResetPoint()
{
    _xPos = default(T);
    _yPos = default(T);
}
```

现在你已经有了`ResetPoint()`方法，就可以完全使用`Point<T>`结构的方法了。

```csharp
using GenericPoint;
```



`Console.WriteLine("***** Fun with Generic Structures *****\n");`

```csharp
// Point using ints.
Point<int> p = new Point<int>(10, 10);
Console.WriteLine("p.ToString()={0}", p.ToString());
p.ResetPoint();
Console.WriteLine("p.ToString()={0}", p.ToString());
Console.WriteLine();

// Point using double.
Point<double> p2 = new Point<double>(5.4, 3.3);
Console.WriteLine("p2.ToString()={0}", p2.ToString());
p2.ResetPoint();
Console.WriteLine("p2.ToString()={0}", p2.ToString());
Console.WriteLine();

// Point using strings.
Point<string> p3 = new Point<string>("i", "3i");
Console.WriteLine("p3.ToString()={0}", p3.ToString());
p3.ResetPoint();
Console.WriteLine("p3.ToString()={0}", p3.ToString());
Console.ReadLine();
```

以下是输出结果：

```
***** Fun with Generic Structures *****
p.ToString()=[10, 10]
p.ToString()=[0, 0]
p2.ToString()=[5.4, 3.3]
p2.ToString()=[0, 0]
p3.ToString()=[i, 3i]
p3.ToString()=[, ]
```

## 第 10 章 ■ 集合与泛型

### 默认字面量表达式（C# 7.1 新特性）

除了设置属性的默认值之外，C# 7.1 还引入了默认字面量表达式。这消除了在 `default` 语句中指定变量类型的需要。将 `ResetPoint()` 方法更新为以下内容：

```csharp
public void ResetPoint()
{
    _xPos = default;
    _yPos = default;
}
```

`default` 表达式不仅限于简单变量，还可以应用于复杂类型。例如，要创建并初始化 `Point` 结构，可以编写以下代码：

```csharp
Point<string> p4 = default;
Console.WriteLine("p4.ToString()={0}", p4.ToString());
Console.WriteLine();

Point<int> p5 = default;
Console.WriteLine("p5.ToString()={0}", p5.ToString());
```

### 泛型模式匹配（C# 7.1 新特性）

C# 7.1 的另一个更新是能够对泛型进行模式匹配。以下方法检查 `Point` 实例所基于的数据类型（虽然可能不完整，但足以说明概念）：

```csharp
static void PatternMatching<T>(Point<T> p)
{
    switch (p)
    {
        case Point<string> pString:
            Console.WriteLine("Point is based on strings");
            return;
        case Point<int> pInt:
            Console.WriteLine("Point is based on ints");
            return;
    }
}
```

为了测试模式匹配代码，将顶层语句更新为以下内容：

```csharp
Point<string> p4 = default;
Point<int> p5 = default;
PatternMatching(p4);
PatternMatching(p5);
```

## 第 10 章 ■ 集合与泛型

### 约束类型参数

如本章所述，任何泛型项至少有一个类型参数，你需要在与泛型类型或成员交互时指定它。仅此一点就能让你构建类型安全的代码；然而，你还可以使用 `where` 关键字来极其精确地指定给定类型参数必须满足的条件。

使用此关键字，你可以为给定的类型参数添加一组约束，C# 编译器将在编译时检查这些约束。具体来说，你可以按照表 10-8 所述的方式约束类型参数。

**表 10-8.** 泛型类型参数的可能约束

| 泛型约束 | 含义 |
| --- | --- |
| `where T : struct` | 类型参数 `<T>` 在其继承链中必须包含 `System.ValueType`（即 `<T>` 必须是结构）。 |
| `where T : class` | 类型参数 `<T>` 在其继承链中不得包含 `System.ValueType`（即 `<T>` 必须是引用类型）。 |
| `where T : new()` | 类型参数 `<T>` 必须具有默认构造函数。如果你的泛型类型需要创建类型参数的实例，这很有帮助，因为你无法假设自定义构造函数的格式。请注意，在多重约束的类型中，此约束必须列在最后。 |
| `where T : NameOfBaseClass` | 类型参数 `<T>` 必须派生自 `NameOfBaseClass` 指定的类。 |
| `where T : NameOfInterface` | 类型参数 `<T>` 必须实现 `NameOfInterface` 指定的接口。多个接口可以用逗号分隔列表的形式列出。 |

除非你需要构建一些极其类型安全的自定义集合，否则你可能永远不需要使用



