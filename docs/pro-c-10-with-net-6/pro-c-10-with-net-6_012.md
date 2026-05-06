# 第 4 章：核心 C#编程结构（第二部分）

##### 使用值类型、引用类型与赋值运算符

当你将一个值类型赋值给另一个值类型时，会逐成员复制字段数据。对于像`System.Int32`这样的简单数据类型，唯一需要复制的成员就是数值。然而，对于你的`Point`结构，`X`和`Y`的值会被复制到新的结构变量中。为了说明这一点，创建一个名为`FunWithValueAndReferenceTypes`的新控制台应用程序项目，然后将之前的`Point`定义复制到新的命名空间中。接下来，在顶层语句中添加以下局部函数：

```
// 赋值两个内在值类型会在栈上产生两个独立变量
static void ValueTypeAssignment()
{
  Console.WriteLine("赋值值类型\n");
  Point p1 = new Point(10, 10);
  Point p2 = p1;

  // 打印两个点
  p1.Display();
  p2.Display();

  // 修改 p1.X 并再次打印，p2.X 不会改变
  p1.X = 100;
  Console.WriteLine("\n=> 修改了 p1.X\n");
  p1.Display();
  p2.Display();
}
```

这里，你创建了一个`Point`类型的变量（名为`p1`），然后将其赋值给另一个`Point`（`p2`）。由于`Point`是值类型，栈上会有两个独立的`Point`类型副本，每个都可以独立操作。因此，当你修改`p1.X`的值时，`p2.X`的值不受影响。

```
赋值值类型
X = 10, Y = 10
X = 10, Y = 10
=> 修改了 p1.X
X = 100, Y = 10
X = 10, Y = 10
```

与值类型截然不同的是，当你对引用类型（即所有类实例）应用赋值运算符时，你是在重定向引用变量在内存中所指向的对象。为了说明这一点，创建一个名为`PointRef`的新类类型，它拥有与`Point`结构相同的成员，只需将构造函数名称改为与类名一致即可。

```
// 类始终是引用类型
class PointRef
{
  // 与 Point 结构相同的成员...
  // 务必将构造函数名称改为 PointRef！
  public PointRef(int xPos, int yPos)
  {
    X = xPos;
    Y = yPos;
  }
}
```

现在，在以下新方法中使用你的`PointRef`类型。请注意，除了使用`PointRef`类而非`Point`结构外，代码与`ValueTypeAssignment()`方法完全相同。

```
static void ReferenceTypeAssignment()
{
  Console.WriteLine("赋值引用类型\n");
  PointRef p1 = new PointRef(10, 10);
  PointRef p2 = p1;

  // 打印两个点引用
  p1.Display();
  p2.Display();

  // 修改 p1.X 并再次打印
  p1.X = 100;
  Console.WriteLine("\n=> 修改了 p1.X\n");
  p1.Display();
  p2.Display();
}
```

在这种情况下，你有两个引用指向托管堆上的同一个对象。因此，当你通过`p1`引用修改`X`的值时，`p2.X`也会报告相同的值。假设你调用了这个新方法，输出结果应如下所示：

```
赋值引用类型
X = 10, Y = 10
X = 10, Y = 10
=> 修改了 p1.X
X = 100, Y = 10
X = 100, Y = 10
```

##### 使用包含引用类型的值类型

现在你已经对值类型和引用类型的基本区别有了更好的理解，让我们来看一个更复杂的例子。假设你有以下引用（类）类型，它维护一个可通过自定义构造函数设置的字符串信息：

```
class ShapeInfo
{
  public string InfoString;
  public ShapeInfo(string info)
  {
    InfoString = info;
  }
}
```

现在假设你想在一个名为`Rectangle`的值类型中包含这个类类型的变量。为了允许调用者设置内部`ShapeInfo`成员变量的值，你还提供了一个自定义构造函数。以下是`Rectangle`类型的完整定义：

```
struct Rectangle
{
  // Rectangle 结构包含一个引用类型成员
  public ShapeInfo RectInfo;
  public int RectTop, RectLeft, RectBottom, RectRight;

  public Rectangle(string info, int top, int left, int bottom, int right)
  {
    RectInfo = new ShapeInfo(info);
    RectTop = top; RectBottom = bottom;
    RectLeft = left; RectRight = right;
  }

  public void Display()
  {
```


```csharp
Console.WriteLine("String = {0}, Top = {1}, Bottom = {2}, " +
"Left = {3}, Right = {4}",
RectInfo.InfoString, RectTop, RectBottom, RectLeft, RectRight);
```

此时，你已在值类型中包含了一个引用类型。现在最关键的问题来了：“如果将某个 `Rectangle` 变量赋值给另一个，会发生什么？” 基于你对值类型的已有了解，可以正确推断出整数数据（它实际上是一个结构体 `System.Int32`）对于每个 `Rectangle` 变量来说都应是独立的实体。但内部的引用类型呢？对象的*状态*会被完整复制，还是仅复制对该对象的引用？要回答这个问题，请定义以下方法并调用它：

```csharp
static void ValueTypeContainingRefType()
{
    // 创建第一个 Rectangle。
    Console.WriteLine("-> 创建 r1");
    Rectangle r1 = new Rectangle("First Rect", 10, 10, 50, 50);

    // 现在将一个新的 Rectangle 赋值给 r1。
    Console.WriteLine("-> 将 r2 赋值给 r1");
    Rectangle r2 = r1;

    // 更改 r2 的一些值。
    Console.WriteLine("-> 更改 r2 的值");
    r2.RectInfo.InfoString = "这是新信息！";
    r2.RectBottom = 4444;

    // 打印两个矩形的值。
    r1.Display();
    r2.Display();
}
```

输出如下所示：

```
-> 创建 r1
-> 将 r2 赋值给 r1
-> 更改 r2 的值
String = 这是新信息！, Top = 10, Bottom = 50, Left = 10, Right = 50
String = 这是新信息！, Top = 10, Bottom = 4444, Left = 10, Right = 50
```

如你所见，当你使用 `r2` 引用更改信息字符串的值时，`r1` 引用也显示相同的值。默认情况下，当一个值类型包含其他引用类型时，赋值操作会导致引用的复制。这样一来，你便拥有了两个独立的结构体，每个结构体都包含一个指向内存中同一对象的引用（即浅拷贝）。当你希望执行深拷贝（将内部引用的状态完整复制到一个新对象中）时，一种方法是实现 `ICloneable` 接口（你将在[第 8 章](https://doi.org/10.1007/978-1-4842-7869-7_8)中实现）。

##### 按值传递引用类型

正如本章前面所述，引用类型或值类型可以作为参数传递给方法。然而，按引用传递引用类型（例如类）与按值传递它有很大不同。为了理解这种区别，假设你在一个名为 `FunWithRefTypeValTypeParams` 的新控制台应用程序项目中定义了一个简单的 `Person` 类，定义如下：

```csharp
class Person
{
    public string personName;
    public int personAge;

    // 构造函数。
    public Person(string name, int age)
    {
        personName = name;
        personAge = age;
    }

    public Person(){}

    public void Display()
    {
        Console.WriteLine("Name: {0}, Age: {1}", personName, personAge);
    }
}
```

现在，如果你创建一个允许调用者按值发送 `Person` 对象的方法（注意没有参数修饰符，例如 `out` 或 `ref`），会发生什么？

```csharp
static void SendAPersonByValue(Person p)
{
    // 更改 "p" 的年龄？
    p.personAge = 99;

    // 调用者能看到这个重新赋值吗？
    p = new Person("Nikki", 99);
}
```

请注意，`SendAPersonByValue()` 方法尝试将传入的 `Person` 引用重新赋值给一个新的 `Person` 对象，并更改一些状态数据。现在，让我们使用以下代码测试此方法：

```csharp
// 按值传递引用类型。
Console.WriteLine("***** 按值传递 Person 对象 *****");
Person fred = new Person("Fred", 12);
Console.WriteLine("\n 按值调用前，Person 为：");
fred.Display();

SendAPersonByValue(fred);

Console.WriteLine("\n 按值调用后，Person 为：");
fred.Display();
Console.ReadLine();
```

以下是此调用的输出：

```
***** 按值传递 Person 对象 *****
按值调用前，Person 为：
Name: Fred, Age: 12
按值调用后，Person 为：
Name: Fred, Age: 99
```



如你所见，`personAge` 的值已被修改。之前讨论过的这种行为，现在在你理解了引用类型的工作方式后，应该更有意义了。既然你能够改变传入的 `Person` 对象的状态，那么复制的是什么呢？答案是：指向调用者对象的引用的副本。

因此，由于 `SendAPersonByValue()` 方法与调用者指向同一个对象，所以可以修改该对象的状态数据。但无法做到的是，重新分配该引用*所指向的内容*。

##### 按引用传递引用类型

现在假设你有一个 `SendAPersonByReference()` 方法，它按引用传递一个引用类型（注意 `ref` 参数修饰符）。

```
static void SendAPersonByReference(ref Person p)
{
    // 修改 "p" 的一些数据。
    p.personAge = 555;

    // "p" 现在指向堆上的一个新对象！
    p = new Person("Nikki", 999);
}
```

正如你所料，这为被调用方操作传入参数提供了完全的灵活性。被调用方不仅可以改变对象的状态，还可以选择将引用重新分配到一个新的 `Person` 对象。现在思考以下更新后的代码：

```
// 按引用传递引用类型。
Console.WriteLine("***** 按引用传递 Person 对象 *****");
...
Person mel = new Person("Mel", 23);
Console.WriteLine("按引用调用前，Person 为：");
mel.Display();
SendAPersonByReference(ref mel);
Console.WriteLine("按引用调用后，Person 为：");
mel.Display();
Console.ReadLine();
```

注意以下输出：

```
***** 按引用传递 Person 对象 *****
按引用调用前，Person 为：
Name: Mel, Age: 23
按引用调用后，Person 为：
Name: Nikki, Age: 999
```

如你所见，一个名为 Mel 的对象在调用后变成了名为 Nikki 的对象，因为该方法能够改变传入引用在内存中所指向的内容。在传递引用类型时需要牢记的金科玉律如下：

- 如果引用类型按引用传递，被调用方可以更改对象状态数据的值，以及它所引用的对象。
- 如果引用类型按值传递，被调用方可以更改对象状态数据的值，但*不能*更改它所引用的对象。

##### 关于值类型和引用类型的最终细节

为了总结这个主题，请考虑表 4-4 中的信息，该表总结了值类型和引用类型之间的核心区别。

**表 4-4.** 值类型与引用类型对比

| 有趣的问题 | 值类型 | 引用类型 |
| :--- | :--- | :--- |
| 对象分配在哪里？ | 分配在栈上。 | 分配在托管堆上。 |
| 变量如何表示？ | 值类型变量是本地副本。 | 引用类型变量指向已分配实例所占用的内存。 |
| 基类型是什么？ | 隐式扩展 `System.ValueType`。 | 可以从任何其他类型派生（除非该类型是“密封的”，更多细节见第 6 章），但不能从 `System.ValueType` 派生。 |
| 此类型能否作为其他类型的基类型？ | 不能。值类型始终是密封的，不能被继承。 | 可以。如果类型不是密封的，它可以作为其他类型的基类型。 |
| 默认的参数传递行为是什么？ | 变量按值传递（即变量的副本被传入被调用的函数）。 | 对于引用类型，引用被按值复制。 |
| 此类型能否重写 `System.Object.Finalize()`？ | 不能。 | 可以，间接地（更多细节见第 9 章）。 |
| 我可以为此类型定义构造函数吗？ | 可以，但默认构造函数是保留的（即你的自定义构造函数必须都带有参数）。 | 当然可以！ |
| 此类型的变量何时消亡？ | 当它们超出定义的作用域时。 | 当对象被垃圾回收时（见第 9 章）。 |



###### 第 9 章

尽管值类型和引用类型存在差异，但它们都能实现接口，并且可以支持任意数量的字段、方法、重载运算符、常量、属性和事件。

## 理解 C#可空类型

让我们通过一个名为`FunWithNullableValueTypes`的控制台应用程序项目来探讨*可空数据类型*的作用。如你所知，C#数据类型具有固定的取值范围，并表示为`System`命名空间中的一种类型。例如，`System.Boolean`数据类型可以被赋值为集合`{true, false}`中的某个值。现在，请回想一下，所有数值数据类型（以及`Boolean`数据类型）都是*值类型*。值类型永远不能被赋值为`null`，因为`null`用于建立空对象引用。

```
// 编译器错误！
// 值类型不能设置为 null！
bool myBool = null;
int myInt = null;
```

C#支持*可空数据类型*的概念。简而言之，可空类型可以表示其基础类型的所有值，再加上`null`值。因此，如果你声明一个可空的`bool`，它可以被赋值为集合`{true, false, null}`中的某个值。这在处理关系数据库时极其有用，因为在数据库表中遇到未定义的列是非常普遍的情况。如果没有可空数据类型的概念，在 C#中就没有一种便捷的方式来代表一个没有数值的数值数据点。

要定义一个可空变量类型，需要在基础数据类型后面加上问号符号（`?`）。与非可空变量一样，局部可空变量在使用前必须被赋予一个初始值。

```
static void LocalNullableVariables()
{
    // 定义一些局部可空变量。
    int? nullableInt = 10;
    double? nullableDouble = 3.14;
    bool? nullableBool = null;
    char? nullableChar = 'a';
    int?[] arrayOfNullableInts = new int?[10];
}
```

###### 使用可空值类型

在 C#中，`?`后缀符号是创建泛型`System.Nullable<T>`结构类型实例的简写形式。它也用于创建可空引用类型（将在下一节介绍），尽管其行为略有不同。虽然你直到第 10 章才会学习泛型，但理解`System.Nullable<T>`类型提供了一组所有可空类型都可以使用的成员是很重要的。

例如，你可以使用`HasValue`属性或`!=`运算符以编程方式发现可空变量是否确实被赋值为`null`。可空类型的赋值可以直接获取，也可以通过`Value`属性获取。实际上，鉴于`?`后缀只是使用`Nullable<T>`的简写形式，你可以像下面这样实现你的`LocalNullableVariables()`方法：

```
static void LocalNullableVariablesUsingNullable()
{
    // 使用 Nullable<T> 定义一些局部可空类型。
    Nullable<int> nullableInt = 10;
    Nullable<double> nullableDouble = 3.14;
    Nullable<bool> nullableBool = null;
    Nullable<char> nullableChar = 'a';
    Nullable<int>[] arrayOfNullableInts = new Nullable<int>[10];
}
```

如前所述，可空数据类型在与数据库交互时特别有用，因为数据表中的列可能有意为空（例如，未定义）。为了说明这一点，假设有以下类，它模拟了访问一个包含两列可能为空的表的过程。请注意，`GetIntFromDatabase()`方法没有给可空整型成员变量赋值，而`GetBoolFromDatabase()`方法则给`bool?`成员赋了一个有效值。

```
class DatabaseReader
{
    // 可空数据字段。
    public int? numericValue = null;
    public bool? boolValue = true;

    // 注意可空返回类型。
    public int? GetIntFromDatabase()
    { return numericValue; }

    // 注意可空返回类型。
    public bool? GetBoolFromDatabase()
    { return boolValue; }
}
```



现在，请检查以下代码，它调用了 `DatabaseReader` 类的每个成员，并使用 `HasValue` 和 `Value` 成员以及 C# 相等运算符（确切地说是“不等于”）来发现赋值后的值：

```
Console.WriteLine("***** Fun with Nullable Value Types *****\n");

DatabaseReader dr = new DatabaseReader();

// 从“数据库”获取 int 值。
int? i = dr.GetIntFromDatabase();

if (i.HasValue)
{
    Console.WriteLine("Value of 'i' is: {0}", i.Value);
}
else
{
    Console.WriteLine("Value of 'i' is undefined.");
}

// 从“数据库”获取 bool 值。
bool? b = dr.GetBoolFromDatabase();

if (b != null)
{
    Console.WriteLine("Value of 'b' is: {0}", b.Value);
}
else
{
    Console.WriteLine("Value of 'b' is undefined.");
}

Console.ReadLine();
```

###### 使用可为空引用类型（C# 8.0 新增，10.0 更新）

C# 8 新增的一个重要特性是对可为空引用类型的支持。事实上，这一变化意义重大，以至于 .NET Framework 无法更新以支持此新特性，这也是 .NET Core 3.0 及以上版本才支持 C# 8 的原因之一。

当你在 .NET Core 3.0/3.1 或 .NET 5 中创建新项目时，引用类型的工作方式与 C# 7 中相同。这是为了防止破坏 C# 8 之前生态系统中存在的数十亿行代码。开发者必须选择启用才能在应用程序中使用可为空引用类型。

C# 10 和 .NET 6（及更高版本）更改了默认设置，并在所有项目模板中启用了可为空引用类型。

可为空引用类型遵循许多与可为空值类型相同的规则。不可为空的引用类型必须在初始化时被赋予一个非空值，并且之后不能更改为 `null` 值。可为空引用类型可以为 `null`，但在首次使用之前仍然必须被赋予某个值（可以是某个对象的实际实例，也可以是 `null` 值）。

可为空引用类型使用相同的符号（`?`）来指示它们可为空。然而，这并不是使用 `System.Nullable<T>` 的简写形式，因为只有值类型才能用作 `T`。提醒一下，泛型和约束将在第 [10](https://doi.org/10.1007/978-1-4842-7869-7_10) 章中介绍。

第 4 章 ■ 核心 C# 编程构造，第 2 部分

###### 选择启用可为空引用类型（10.0 更新）

对可为空引用类型的支持是通过设置可为空上下文来控制的。这个上下文可以大到整个项目（通过更新项目文件），也可以小到几行代码（通过使用编译器指令）。还可以设置两种上下文：

- **可为空注释上下文**：启用/禁用可为空引用类型的可为空注释（`?`）。
- **可为空警告上下文**：启用/禁用编译器对可为空引用类型的警告。

为了演示这些功能，创建一个名为 `FunWithNullableReferenceTypes` 的新控制台应用程序。打开项目文件（如果你使用的是 Visual Studio，请在解决方案资源管理器中双击项目名称，或右键单击项目名称并选择“编辑项目文件”）。如前所述，在 C# 10 中，每个新项目默认启用可为空引用类型。请注意项目文件列表中的 `<Nullable>` 节点（所有可用选项如表 4-5 所示）：

```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

**表 4-5.** 项目文件中 Nullable 的值

| 值 | 含义 |
| :--- | :--- |
| `enable` | 启用可为空注释，并启用可为空警告。 |
| `warnings` | 禁用可为空注释，并启用可为空警告。 |
| `annotations` | 启用可为空注释，并禁用可为空警告。 |
| `disable` | 禁用可为空注释，并禁用可为空警告。 |

正如所料，项目文件中的 `<Nullable>` 元素会影响整个项目。要控制项目的较小部分，请使用表 4-6 中所示的编译器指令。



####### 表 4-6. `#nullable` 编译器指令的值

| 值 | 含义 |
|-------|----------------|
| `enable` | 启用注解，并启用警告。 |
| `disable` | 禁用注解，并禁用警告。 |
| `restore` | 将所有设置恢复为项目设置。 |
| `disable warnings` | 禁用警告，注解不受影响。 |
| `enable warnings` | 启用警告，注解不受影响。 |

*(续)*

####### 表 4-6. (续)

| 值 | 含义 |
|-------|----------------|
| `restore warnings` | 警告重置为项目设置；注解不受影响。 |
| `disable annotations` | 禁用注解，警告不受影响。 |
| `enable annotations` | 启用注解，警告不受影响。 |
| `restore annotations` | 注解重置为项目设置；警告不受影响。 |

> **注意：** 如前所述，随着 C# 10/.NET 6 的引入，可为空引用类型（NRT）默认启用。在本书的其余部分，除非示例中特别说明，否则所有代码示例均*禁用* NRT。这并不是说你不应该使用 NRT——这需要根据项目需求来决定。我禁用它们是为了让本书中的示例专注于特定的教学目标。

###### 可为空引用类型实战

由于这一变更的重要性，可为空类型仅在不正确使用时才会抛出错误。

将以下类添加到 `Program.cs` 文件中：

```csharp
public class TestClass
{
    public string Name { get; set; }
    public int Age { get; set; }
}
```

如你所见，这只是一个普通的类。当你在代码中使用这个类时，可空性就体现出来了。

请看以下声明：

```csharp
string? nullableString = null;
TestClass? myNullableClass = null;
```

项目文件设置使整个项目处于可为空上下文中。可为空上下文允许 `string` 和 `TestClass` 类型的声明使用可为空注解（`?`）。以下代码行由于在可为空上下文中将 null 赋值给不可为空类型，会生成警告（`CS8600`）：

```csharp
// 警告 CS8600 将 null 文本或可能的 null 值转换为不可为空类型
TestClass myNonNullableClass = myNullableClass;
```

为了更精细地控制项目中可为空上下文的位置，你可以使用编译器指令（如前所述）来启用或禁用该上下文。以下代码关闭了可为空上下文（在项目级别设置），然后通过恢复项目设置重新启用它：

```csharp
#nullable disable
TestClass anotherNullableClass = null;
// 警告 CS8632 可为空引用类型的注解
// 只应在 '#nullable' 注解的代码中使用

TestClass? badDefinition = null;
// 警告 CS8632 可为空引用类型的注解
// 只应在 '#nullable' 注解的代码中使用

string? anotherNullableString = null;
#nullable restore
```

将前面的示例方法 `EnterLogData()` 添加到当前项目的顶级语句中：

```csharp
static void EnterLogData(string message, string owner = "Programmer")
{
    ArgumentNullException.ThrowIfNull(message);
    Console.WriteLine("Error: {0}", message);
    Console.WriteLine("Owner of Error: {0}", owner);
}
```

由于此项目启用了可为空引用类型，`message` 和 `owner` 参数不可为空。`owner` 参数设置了默认值，因此它永远不会为 null。然而，`message` 参数没有设置默认值，因此像这样调用它会引发编译器警告：

```csharp
EnterLogData(null);
// 警告 CS8625 无法将 null 文本转换为不可为空引用类型。
```

你很可能不会显式传递 null 值，但更有可能传递一个恰好为 null 的变量：

```csharp
string? msg = null;
EnterLogData(msg);
// 警告 CS8604 'void EnterLogData(string message, string owner = "Programmer")' 中参数 'message' 的可能 null 引用参数。
```

这并不能解决将 null 值传递给方法的问题，但它确实提供了一定程度的编译时代码检查。

最后一点，可为空引用类型没有 `HasValue` 和 `Value` 属性，因为这些属性由 `System.Nullable<T>` 提供。

###### 迁移注意事项

当将代码从 C# 7 迁移到 C# 8、C# 9 或 C# 10，并且希望使用可为空引用类型时，可以结合使用项目设置和编译器指令来处理代码。

一种常见的做法是，首先为整个项目启用警告并禁用可为空注解。然后，在清理代码区域时，使用编译器指令逐步启用注解。

请记住，在 C# 10 中，项目模板默认启用了可为空引用类型。

####### 将可为空警告更改为错误

当你准备好全面采用可为空引用类型时，可以将可为空警告配置为错误。为项目执行此操作的最简单方法是将以下内容添加到项目文件中：

```xml
<PropertyGroup>
    <WarningsAsErrors>CS8604,CS8625</WarningsAsErrors>
</PropertyGroup>
```

事实上，如果你希望将所有与可为空引用类型相关的警告视为错误，可以使用以下语法：

```xml
<PropertyGroup>
    <WarningsAsErrors>Nullable</WarningsAsErrors>
</PropertyGroup>
```

> **注意：** 你可以将任何警告的严重性更改为错误，而不仅仅是与可为空引用类型相关的警告。你也可以通过在项目文件中使用 `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` 而不是 `WarningsAsErrors` 节点，将所有警告更改为错误。

###### 对可为空类型进行操作

C# 提供了几个用于处理可为空类型的运算符。接下来的部分将介绍 null 合并运算符、null 合并赋值运算符和 null 条件运算符。对于这些示例，请回到 `FunWithNullableValueTypes` 项目。

####### Null 合并运算符

接下来需要注意的一点是，任何可能具有 null 值的变量都可以使用 C# 的 `??` 运算符，其正式名称为 *null 合并运算符*。如果检索到的值实际上为 null，此运算符允许你为可为空类型赋值。在此示例中，假设如果从 `GetIntFromDatabase()` 返回的值为 null，你希望将本地可为空整数赋值为 100（当然，这个方法被编程为始终返回 null，但我相信你明白大意）。回到 `FunWithNullableValueTypes` 项目（并将其设置为启动项目），然后输入以下代码：

```csharp
Console.WriteLine("***** Fun with Nullable Value Types *****\n");

DatabaseReader dr = new DatabaseReader();

// 如果 GetIntFromDatabase() 返回的值为 null，
// 则将本地变量赋值为 100。
int myData = dr.GetIntFromDatabase() ?? 100;
Console.WriteLine("Value of myData: {0}", myData);

Console.ReadLine();
```

使用 `??` 运算符的好处是它提供了比传统 `if/else` 条件更紧凑的版本。但是，如果你愿意，也可以编写以下功能等效的代码，以确保如果值返回为 null，它确实会被设置为 100：

```csharp
// 不使用 ?? 语法的长格式表示法。
int? moreData = dr.GetIntFromDatabase();
if (!moreData.HasValue)
{
    moreData = 100;
}
Console.WriteLine("Value of moreData: {0}", moreData);
```

####### Null 合并赋值运算符（C# 8.0 新增）

在 null 合并运算符的基础上，C# 8 引入了 *null 合并赋值运算符*（`??=`）。此运算符仅在左侧为 null 时，才将左侧赋值为右侧的值。例如，输入以下代码：

```csharp
// Null 合并赋值运算符
int? nullableInt = null;
nullableInt ??= 12;
nullableInt ??= 14;
Console.WriteLine(nullableInt);
```



`nullableInt`变量被初始化为`null`。下一行将值`12`赋给该变量，因为左侧确实为`null`。再下一行不会将`14`赋给该变量，因为它不为`null`。

###### 空条件运算符

编写软件时，通常需要检查传入参数（即从类型成员（方法、属性、索引器）返回的值）是否为`null`。例如，假设有一个方法接受一个字符串数组作为单个参数。为了安全起见，你可能希望在继续操作之前检查`null`。这样，如果数组为空，就不会出现运行时错误。以下是执行此类检查的传统方式：

```csharp
static void TesterMethod(string[] args)
{
    // 在访问数组数据之前，我们应该检查是否为 null！
    if (args != null)
    {
        Console.WriteLine($"You sent me {args.Length} arguments.");
    }
}
```

这里，你使用条件作用域来确保在数组为`null`时不会访问`string`数组的`Length`属性。如果调用者未能创建数组数据，而是像这样调用你的方法，你仍然是安全的，不会触发运行时错误：

```csharp
TesterMethod(null);
```

C# 包含了空条件运算符标记（一个问号，放在变量类型之后但在访问运算符之前）来简化之前的错误检查。无需显式构建条件语句来检查`null`，现在可以编写如下代码：

```csharp
static void TesterMethod(string[] args)
{
    // 在访问数组数据之前，我们应该检查是否为 null！
    Console.WriteLine($"You sent me {args?.Length} arguments.");
}
```

在这种情况下，你没有使用条件语句。而是直接在`string`数组变量后添加了`?`运算符。如果变量为`null`，其对`Length`属性的调用不会抛出运行时错误。如果你想打印一个实际值，可以利用空合并运算符来分配一个默认值，如下所示：

```csharp
Console.WriteLine($"You sent me {args?.Length ?? 0} arguments.");
```

在编码的其他一些领域，C# 6.0 的空条件运算符会非常方便，尤其是在处理委托和事件时。这些主题将在本书后面（参见[第 12 章](https://doi.org/10.1007/978-1-4842-7869-7_12)）讨论，届时你将看到更多示例。

##### 理解元组（新增/更新于 7.0）

为了结束本章，让我们使用一个名为`FunWithTuples`的控制台应用程序项目来探讨元组的作用。正如本章前面提到的，使用`out`参数的一种方式是从方法调用中检索多个值。另一种方式是使用一种称为*元组*的轻量级构造。

元组是包含多个字段的轻量级数据结构。它们在 C# 6 中被添加到语言中，但功能极其有限。C# 6 的实现还存在一个潜在的重大问题：每个字段都实现为引用类型，这可能会造成内存和/或性能问题（由于装箱/拆箱）。

> **注意** *装箱*发生在值类型被存储为引用变量（存储在堆上）时，而*拆箱*发生在值类型被返回到值类型变量（存储在栈上）时。装箱和拆箱及其性能影响将在第[10 章](https://doi.org/10.1007/978-1-4842-7869-7_10)中深入讨论。

在 C# 7 中，元组使用新的`ValueTuple`数据类型代替引用类型，从而可能节省大量内存。`ValueTuple`数据类型根据元组的属性数量创建不同的结构体。C# 7 中增加的另一个特性是，元组中的每个属性都可以被赋予一个特定的名称（就像变量一样），这大大增强了可用性。

关于元组，有两个重要的考虑因素：

- 字段不会被验证。
- 你不能定义自己的方法。

它们实际上被设计为仅作为一种轻量级的数据传输机制。

###### 元组入门



理论讲够了，让我们来写点代码吧！要创建一个元组，只需将要赋给元组的值用圆括号括起来，如下所示：

```
("a", 5, "c")
```

请注意，这些值不必都是相同的数据类型。圆括号结构也用于将元组赋值给变量（或者你可以使用 `var` 关键字，编译器会为你分配数据类型）。要将前面的示例赋值给一个变量，下面两行代码实现的效果相同。`values` 变量将是一个元组，包含两个字符串属性和一个夹在中间的 `int` 属性。

```
(string, int, string) values = ("a", 5, "c");
var values = ("a", 5, "c");
```

默认情况下，编译器为每个属性分配名称 `ItemX`，其中 `X` 表示元组中从 1 开始的位置。对于前面的示例，属性名称分别是 `Item1`、`Item2` 和 `Item3`。访问它们的方式如下：

```
Console.WriteLine($"第一个元素: {values.Item1}");
Console.WriteLine($"第二个元素: {values.Item2}");
Console.WriteLine($"第三个元素: {values.Item3}");
```

还可以在语句的右侧或左侧为元组中的每个属性添加特定名称。虽然在语句两侧都分配名称不会导致编译器错误，但如果这样做，右侧的名称将被忽略，仅使用左侧的名称。下面两行代码展示了在左侧和右侧设置名称以达到相同效果的方式：

```
(string FirstLetter, int TheNumber, string SecondLetter) valuesWithNames = ("a", 5, "c");
var valuesWithNames2 = (FirstLetter: "a", TheNumber: 5, SecondLetter: "c");
```

现在，可以使用字段名称以及 `ItemX` 表示法来访问元组上的属性，如下列代码所示：

```
Console.WriteLine($"第一个元素: {valuesWithNames.FirstLetter}");
Console.WriteLine($"第二个元素: {valuesWithNames.TheNumber}");
Console.WriteLine($"第三个元素: {valuesWithNames.SecondLetter}");

// 使用 Item 表示法仍然有效！
Console.WriteLine($"第一个元素: {valuesWithNames.Item1}");
Console.WriteLine($"第二个元素: {valuesWithNames.Item2}");
Console.WriteLine($"第三个元素: {valuesWithNames.Item3}");
```

请注意，在右侧设置名称时，必须使用关键字 `var` 来声明变量。具体指定数据类型（即使没有自定义名称）会触发编译器使用左侧，使用 `ItemX` 表示法分配属性，并忽略右侧设置的任何自定义名称。以下两个示例忽略了 `Custom1` 和 `Custom2` 名称：

```
(int, int) example = (Custom1:5, Custom2:7);
(int Field1, int Field2) example = (Custom1:5, Custom2:7);
```

同样重要的是要指出，自定义字段名称仅在编译时存在，在运行时使用反射检查元组时不可用（反射将在第 [17](https://doi.org/10.1007/978-1-4842-7869-7_17) 章中介绍）。

元组也可以嵌套，即元组中包含元组。由于元组中的每个属性都是一个数据类型，而元组本身也是一种数据类型，因此以下代码是完全合法的：

```
Console.WriteLine("=> 嵌套元组");
var nt = (5, 4, ("a", "b"));
```

##### 使用推断的变量名称（更新于 7.1）

C# 7.1 中对元组的一个更新是，C# 能够推断元组的变量名称，如下所示：

```
Console.WriteLine("=> 推断的元组名称");
var foo = new {Prop1 = "first", Prop2 = "second"};
var bar = (foo.Prop1, foo.Prop2);
Console.WriteLine($"{bar.Prop1};{bar.Prop2}");
```

##### 理解元组相等性/不等性（新增于 7.3）

C# 7.3 中新增的功能是元组相等性（`==`）和不等性（`!=`）。在测试不等性时，比较运算符会对元组内的数据类型执行隐式转换，包括比较可为空和不可为空的元组和/或属性。这意味着尽管 `int`/`long` 类型不同，以下测试也能完美运行：

```
Console.WriteLine("=> 元组相等性/不等性");
// 提升转换
var left = (a: 5, b: 10);
```



```csharp
(int? a, int? b) nullableMembers = (5, 10);

Console.WriteLine(left == nullableMembers); // 同样为 true

// left 的转换类型为 (long, long)

(long a, long b) longTuple = (5, 10);

Console.WriteLine(left == longTuple); // 同样为 true

// 比较基于 (long, long) 元组进行

(long a, int b) longFirst = (5, 10);

(int a, long b) longSecond = (5, 10);

Console.WriteLine(longFirst == longSecond); // 同样为 true
```

包含元组的`元组`也可以进行比较，但前提是它们具有相同的结构。你不能将一个包含三个`int`属性的元组与另一个包含两个`int`和一个元组的元组进行比较。

##### 理解作为方法返回值的元组

在本章前面部分，我们使用`out`参数从方法调用中返回多个值。还有其他方法可以实现这一点，例如专门创建一个类或结构来返回这些值。但如果这个类或结构仅用于一个方法的数据传输，那么这就成了额外的工作和不需要开发的额外代码。元组非常适合这项任务，它轻量级，且易于声明和使用。

这是`out`参数部分的一个示例。它返回三个值，但需要传入三个参数作为调用代码的传输机制。

```csharp
static void FillTheseValues(out int a, out string b, out bool c)
{
    a = 9;
    b = "Enjoy your string.";
    c = true;
}
```

通过使用元组，你可以移除这些参数，同时仍然获得三个返回值。

```csharp
static (int a, string b, bool c) FillTheseValues()
{
    return (9, "Enjoy your string.", true);
}
```

调用这个方法就像调用任何其他方法一样简单。

```csharp
var samples = FillTheseValues();
Console.WriteLine($"Int is: {samples.a}");
Console.WriteLine($"String is: {samples.b}");
Console.WriteLine($"Boolean is: {samples.c}");
```

也许一个更好的例子是将全名分解成各个部分（名、中间名、姓）。以下代码接收一个全名，并返回一个包含不同部分的元组：

```csharp
static (string first, string middle, string last) SplitNames(string fullName)
{
    //执行拆分姓名所需操作
    return ("Philip", "F", "Japikse");
}
```

##### 理解元组中的弃元

接着上面的`SplitNames()`示例，假设你只需要名和姓，而不关心中间名。通过为你想要返回的值提供变量名，并用下划线（`_`）占位符填充不需要的值，你可以像这样优化返回值：

```csharp
var (first, _, last) = SplitNames("Philip F Japikse");
Console.WriteLine($"{first}:{last}");
```

元组中的中间名值被丢弃了。

##### 理解元组模式匹配的 switch 表达式（C# 8.0 新特性）

现在你已经对元组有了透彻的理解，是时候重新审视第[3](https://doi.org/10.1007/978-1-4842-7869-7_3)章中关于元组的`switch`表达式了。这里再次给出示例：

```csharp
//使用元组的 Switch 表达式
static string RockPaperScissors(string first, string second)
{
    return (first, second) switch
    {
        ("rock", "paper") => "Paper wins.",
        ("rock", "scissors") => "Rock wins.",
        ("paper", "rock") => "Paper wins.",
        ("paper", "scissors") => "Scissors wins.",
        ("scissors", "rock") => "Rock wins.",
        ("scissors", "paper") => "Scissors wins.",
        (_, _) => "Tie.",
    };
}
```

在这个例子中，两个参数在传入`switch`表达式时被转换为一个元组。相关的值在`switch`表达式中表示，任何其他情况则由最后一个由两个弃元组成的元组处理。

`RockPaperScissors()`方法签名也可以写成接收一个元组，如下所示：

```csharp
static string RockPaperScissors(
    (string first, string second) value)
{
    return value switch
    {
        //为简洁起见，此处省略
    };
}
```

##### 解构元组（C# 10.0 更新）



###### 解构元组

*解构*是指将元组的属性分离出来单独使用的术语。`SplitNames()` 示例正是如此。第一个和最后一个变量独立于任何元组结构进行访问。变量可以在解构元组时初始化，也可以预先初始化。以下示例展示了这两种模式：

```
(int X, int Y) myTuple = (4,5);
int x = 0;
int y = 0;
(x,y) = myTuple;
Console.WriteLine($"X is: {x}");
Console.WriteLine($"Y is: {y}");

(int x1, int y1) = myTuple;
Console.WriteLine($"x1 is: {x}");
Console.WriteLine($"y1 is: {y}");
```

C# 10 新增了混合赋值和声明的功能，如下所示：

```
int x2 = 0;
(x2, int y2) = myTuple;
Console.WriteLine($"x2 is: {x}");
Console.WriteLine($"y2 is: {y}");
```

这种模式还有另一个有用的用途，那就是解构自定义类型。以本章前面使用的 `Point` 结构的简化版本为例。新增了一个名为 `Deconstruct()` 的方法，用于将 `Point` 实例的各个属性作为包含 `XPos` 和 `YPos` 属性的元组返回。

```
struct Point
{
    // 结构的字段。
    public int X;
    public int Y;

    // 自定义构造函数。
    public Point(int XPos, int YPos)
    {
        X = XPos;
        Y = YPos;
    }

    public (int XPos, int YPos) Deconstruct() => (X, Y);
}
```

请注意前面代码清单中以粗体显示的新 `Deconstruct()` 方法。这个方法可以任意命名，但按照惯例通常命名为 `Deconstruct()`。这允许通过一次方法调用，返回一个元组来获取结构的各个值。

```
Point p = new Point(7,5);
var pointValues = p.Deconstruct();
Console.WriteLine($"X is: {pointValues.XPos}");
Console.WriteLine($"Y is: {pointValues.YPos}");
```

##### 使用位置模式匹配解构元组（C# 8.0 新增）

当元组具有可访问的 `Deconstruct()` 方法时，解构可以隐式发生，而无需调用 `Deconstruct()` 方法。以下代码展示了这种隐式解构：

```
Point p2 = new Point(8,3);
int xp2 = 0;
int yp2 = 0;
(xp2,yp2) = p2;
Console.WriteLine($"XP2 is: {xp2}");
Console.WriteLine($"YP2 is: {yp2}");
```

此外，解构还可以用于基于元组的 switch 表达式。使用 `Point` 示例，以下代码使用生成的元组，并将这些值用于每个表达式的 `when` 子句：

```
static string GetQuadrant1(Point p)
{
    return p.Deconstruct() switch
    {
        (0, 0) => "Origin",
        var (x, y) when x > 0 && y > 0 => "One",
        var (x, y) when x < 0 && y > 0 => "Two",
        var (x, y) when x < 0 && y < 0 => "Three",
        var (x, y) when x > 0 && y < 0 => "Four",
        var (_, _) => "Border",
    };
}
```

如果 `Deconstruct()` 方法使用两个 `out` 参数定义，那么 switch 表达式将自动解构该点。向 `Point` 添加另一个 `Deconstruct` 方法，如下所示：

```
public void Deconstruct(out int XPos, out int YPos)
    => (XPos,YPos)=(X, Y);
```

现在，你可以将 `GetQuadrant()` 方法更新（或新增一个）为：

```
static string GetQuadrant2(Point p)
{
    return p switch
    {
        (0, 0) => "Origin",
        var (x, y) when x > 0 && y > 0 => "One",
        var (x, y) when x < 0 && y > 0 => "Two",
        var (x, y) when x < 0 && y < 0 => "Three",
        var (x, y) when x > 0 && y < 0 => "Four",
        var (_, _) => "Border",
    };
}
```

这个变化非常细微（并以粗体突出显示）。switch 表达式中不再调用 `p.Deconstruct()`，而是直接使用 `Point` 变量。

#### 总结

本章首先探讨了数组。然后，我们讨论了允许你构建自定义方法的 C# 关键字。回顾一下，默认情况下参数是按值传递的；但是，如果你使用 `ref` 或 `out` 标记参数，则可以按引用传递参数。你还了解了可选参数或命名参数的作用，以及如何定义和调用包含参数数组的方法。

在研究了方法重载的主题之后，本章的大部分内容详细探讨了在 C# 中如何定义枚举和结构，以及它们在 .NET Core 基类库中的表示方式。在此过程中，你详细了解了值类型和引用类型的几个细节，包括将它们作为参数传递给方法时的行为，以及如何使用 `?`、`??` 和 `??=` 运算符与可为空的数据类型和可能为空的变量（例如，引用类型变量和可为空的值类型变量）进行交互。

本章的最后一部分探讨了 C# 中一个期待已久的功能——元组。在了解了它们是什么以及如何工作之后，你使用它们从方法中返回多个值，以及解构自定义类型。

在[第 5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)中，你将开始深入探讨面向对象开发的细节。

#### 理解封装

在[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)和[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中，你研究了许多核心语法结构，这些结构在你可能正在开发的任何 .NET Core 应用程序中都很常见。在这里，你将开始研究 C# 的面向对象能力。首要任务是研究构建支持任意数量*构造函数*的、定义良好的类类型的过程。在理解了定义类和分配对象的基础知识之后，本章的其余部分将探讨*封装*的作用。在此过程中，你将学习如何定义类属性，并理解 `static` 关键字、对象初始化语法、只读字段、常量数据和分部类的细节。

#### 介绍 C# 类类型

就 .NET 平台而言，最基本的编程结构之一是*类类型*。正式地说，类是一种用户定义的类型，由字段数据（通常称为*成员变量*）和操作这些数据的成员（例如构造函数、属性、方法、事件等）组成。统称为字段数据的集合代表了类实例（也称为*对象*）的“状态”。像 C# 这样的面向对象语言的强大之处在于，通过将数据和相关功能分组到一个统一的类定义中，你能够根据现实世界中的实体来建模你的软件。

首先，创建一个名为 `SimpleClassExample` 的新 C# 控制台应用程序项目。接下来，向项目中插入一个新的类文件（命名为 `Car.cs`）。在这个新文件中，添加以下文件范围的命名空间：`namespace SimpleClassExample;`

在 C# 中，使用 `class` 关键字定义类。以下是最简单的声明（确保在 `SimpleClassExample` 命名空间之后添加类声明）：

```
class Car
{
}
```

在定义了类类型之后，你需要考虑将用于表示其状态的一组成员变量。例如，你可能决定汽车维护一个 `int` 数据类型来表示当前速度，以及一个 `string` 数据类型来表示汽车的友好昵称。根据这些初始设计说明，按如下方式更新你的 `Car` 类：

```
class Car
{
    // Car 的“状态”。
    public string petName;
    public int currSpeed;
}
```

请注意，这些成员变量是使用 `public` 访问修饰符声明的。一旦创建了此类型的对象，类的公共成员就可以直接访问。回想一下，术语*对象*用于描述使用 `new` 关键字创建的给定类类型的实例。



##### 注意

类的字段数据很少（如果有的话）应定义为公共（public）字段。为了保持状态数据的完整性，更好的设计是将数据定义为私有（private）（或受保护（protected）），并通过属性（如本章后面所示）允许对数据进行受控访问。然而，为了让第一个示例尽可能简单，使用公共数据是合适的。

在定义了表示类状态的一组成员变量之后，下一步设计是建立模拟其行为的成员。对于此示例，`Car` 类将定义一个名为 `SpeedUp()` 的方法和另一个名为 `PrintState()` 的方法。请按如下方式更新你的类：

```csharp
class Car
{
    // Car 的“状态”
    public string petName;
    public int currSpeed;

    // Car 的功能
    // 使用第 4 章介绍的表达式主体成员语法
    public void PrintState()
        => Console.WriteLine("{0} 正以 {1} MPH 的速度行驶。", petName, currSpeed);

    public void SpeedUp(int delta)
        => currSpeed += delta;
}
```

`PrintState()` 基本上是一个诊断函数，它会将给定 `Car` 对象的当前状态简单地输出到命令窗口。`SpeedUp()` 将根据传入的 `int` 参数指定的数值增加 `Car` 对象的速度。现在，用以下代码更新 `Program.cs` 文件中的顶级语句：

```csharp
using SimplClassExample;

Console.WriteLine("***** 类类型乐趣无穷 *****\n");

// 分配并配置一个 Car 对象。
Car myCar = new Car();
myCar.petName = "Henry";
myCar.currSpeed = 10;

// 加速几次并打印出新状态。
for (int i = 0; i <= 10; i++)
{
    myCar.SpeedUp(5);
    myCar.PrintState();
}

Console.ReadLine();
```

运行程序后，你会看到 `Car` 变量（`myCar`）在整个应用程序生命周期中保持其当前状态，如下输出所示：

```
***** 类类型乐趣无穷 *****
Henry 正以 15 MPH 的速度行驶。
Henry 正以 20 MPH 的速度行驶。
Henry 正以 25 MPH 的速度行驶。
Henry 正以 30 MPH 的速度行驶。
Henry 正以 35 MPH 的速度行驶。
Henry 正以 40 MPH 的速度行驶。
Henry 正以 45 MPH 的速度行驶。
Henry 正以 50 MPH 的速度行驶。
Henry 正以 55 MPH 的速度行驶。
Henry 正以 60 MPH 的速度行驶。
Henry 正以 65 MPH 的速度行驶。
```

#### 使用 `new` 关键字分配对象

如前面的代码示例所示，必须使用 `new` 关键字将对象分配到内存中。如果你没有使用 `new` 关键字，并试图在后续代码语句中使用你的类变量，你将收到编译器错误。例如，以下顶级语句将无法编译：

```csharp
Console.WriteLine("***** 类类型乐趣无穷 *****\n");

// 编译器错误！忘记使用 'new' 创建对象！
Car myCar;
myCar.petName = "Fred";
```

要使用 `new` 关键字正确创建对象，你可以在单行代码中定义并分配一个 `Car` 对象：

```csharp
Console.WriteLine("***** 类类型乐趣无穷 *****\n");

Car myCar = new Car();
myCar.petName = "Fred";
```

或者，如果你想在不同的代码行上定义和分配一个类实例，可以按如下方式操作：

```csharp
Console.WriteLine("***** 类类型乐趣无穷 *****\n");

Car myCar;
myCar = new Car();
myCar.petName = "Fred";
```

这里，第一条代码语句只是声明了一个对尚未确定的 `Car` 对象的引用。直到你为对象分配了一个引用，这个引用才指向内存中的一个有效对象。

无论如何，此时你已经有了一个简单的类，它定义了一些数据点和一些基本操作。为了增强当前 `Car` 类的功能，你需要理解*构造函数*的作用。

#### 理解构造函数

鉴于对象具有状态（由对象成员变量的值表示），程序员通常希望在对象使用前为其字段数据分配相关值。目前，`Car` 类要求逐个字段地分配 `petName` 和 `currSpeed` 字段。对于当前示例，由于只有两个公共数据点，这问题不大。然而，一个类有几十个字段需要处理的情况并不少见。显然，编写 20 条初始化语句来设置 20 个数据点是不可取的！

幸运的是，C# 支持使用*构造函数*，它允许在创建对象时建立其状态。构造函数是类的一种特殊方法，在使用 `new` 关键字创建对象时会被间接调用。然而，与“普通”方法不同，构造函数永远没有返回值（甚至没有 `void`），并且其名称始终与它所构造的类相同。

##### 理解默认构造函数的作用

每个 C# 类都自带一个“免费的”*默认构造函数*，如果需要，你可以重新定义它。根据定义，默认构造函数从不接受参数。在将新对象分配到内存后，默认构造函数确保类的所有字段数据都设置为适当的默认值（关于 C# 数据类型默认值的信息，请参见第 [3](https://doi.org/10.1007/978-1-4842-7869-7_3) 章）。

如果你对这些默认赋值不满意，你可以重新定义默认构造函数以满足你的需求。为了说明，请按如下方式更新你的 C# `Car` 类：

```csharp
class Car
{
    // Car 的“状态”
    public string petName;
    public int currSpeed;

    // 自定义默认构造函数。
    public Car()
    {
        petName = "Chuck";
        currSpeed = 10;
    }
    ...
}
```

在这种情况下，你强制所有 `Car` 对象在创建时命名为 `Chuck`，速度为 10 MPH。这样，你可以按如下方式创建一个设置为这些默认值的 `Car` 对象：

```csharp
Console.WriteLine("***** 类类型乐趣无穷 *****\n");

// 调用默认构造函数。
Car chuck = new Car();

// 打印 "Chuck 正以 10 MPH 的速度行驶。"
chuck.PrintState();
...
```

##### 定义自定义构造函数

通常，类会定义除默认构造函数之外的其他构造函数。这样做，你为对象使用者提供了一种简单且一致的方式，在创建对象时直接初始化其状态。思考一下对 `Car` 类的以下更新，它现在总共支持三个构造函数：

```csharp
class Car
{
    // Car 的“状态”
    public string petName;
    public int currSpeed;

    // 自定义默认构造函数。
    public Car()
    {
        petName = "Chuck";
        currSpeed = 10;
    }

    // 这里，currSpeed 将接收 int 的默认值（零）。
    public Car(string pn)
    {
        petName = pn;
    }

    // 让调用者设置 Car 的完整状态。
    public Car(string pn, int cs)
    {
        petName = pn;
        currSpeed = cs;
    }
    ...
}
```

请记住，在 C# 编译器看来，一个构造函数与另一个构造函数的区别在于构造函数参数的数量和/或类型。回顾第 [4](https://doi.org/10.1007/978-1-4842-7869-7_4) 章，当你定义一个名称相同但参数数量或类型不同的方法时，你就是在*重载*该方法。因此，`Car` 类重载了构造函数，以提供多种在声明时创建对象的方式。无论如何，你现在可以使用任何一个公共构造函数来创建 `Car` 对象。示例如下：

```csharp
Console.WriteLine("***** 类类型乐趣无穷 *****\n");

// 创建一个名为 Chuck、速度为 10 MPH 的 Car。
Car chuck = new Car();
chuck.PrintState();

// 创建一个名为 Mary、速度为 0 MPH 的 Car。
Car mary = new Car("Mary");
mary.PrintState();

// 创建一个名为 Daisy、速度为 75 MPH 的 Car。
Car daisy = new Car("Daisy", 75);
daisy.PrintState();
...
```

##### 构造函数作为表达式主体成员（C# 7.0 新特性）

C# 7 为表达式主体成员风格增加了更多用途。构造函数、终结器以及



###### 使用表达式体成员的属性和索引器

属性和索引器上的 `get`/`set` 访问器现在支持新语法。基于此，之前的构造函数可以写成这样：

```csharp
// 这里，currSpeed 将接收
// int 类型的默认值（零）。
public Car(string pn) => petName = pn;
```

第二个自定义构造函数无法转换为表达式，因为表达式体成员必须是单行方法。

##### 带 `out` 参数的构造函数（C# 7.3 新特性）

从 C# 7.3 开始，构造函数（以及稍后介绍的字段和属性初始化器）可以使用 `out` 参数。举一个简单的例子，在 `Car` 类中添加以下构造函数：

```csharp
public Car(string pn, int cs, out bool inDanger)
{
    petName = pn;
    currSpeed = cs;
    if (cs > 100)
    {
        inDanger = true;
    }
    else
    {
        inDanger = false;
    }
}
```

必须遵循 `out` 参数的所有规则。在此示例中，必须在构造函数结束前为 `inDanger` 参数赋值。

##### 重新理解默认构造函数

正如你刚刚学到的，所有类都会免费获得一个默认构造函数。在项目中插入一个名为 `Motorcycle.cs` 的新文件，并添加以下内容来定义一个 `Motorcycle` 类：

```csharp
namespace SimpleClassExample;

class Motorcycle
{
    public void PopAWheely()
    {
        Console.WriteLine("Yeeeeeee Haaaaaeewww!");
    }
}
```

现在，你可以直接通过默认构造函数创建 `Motorcycle` 类型的实例。

```csharp
Console.WriteLine("***** Fun with Class Types *****\n");
Motorcycle mc = new Motorcycle();
mc.PopAWheely();
...
```

然而，一旦你定义了任意数量的自定义构造函数，默认构造函数就会被静默地从类中移除，不再可用。可以这样理解：如果你没有定义自定义构造函数，C# 编译器会为你提供一个默认构造函数，允许对象使用者分配你的类型的实例，并将字段数据设置为正确的默认值。但是，当你定义了一个独特的构造函数时，编译器会认为你已经接管了控制权。

因此，如果你希望对象使用者既能通过默认构造函数创建你的类型的实例，也能通过自定义构造函数创建，你必须*显式地*重新定义默认构造函数。为此，需要理解的是，在绝大多数情况下，类的默认构造函数的实现是有意留空的，因为你所需要的只是能够创建一个具有默认值的对象。请考虑对 `Motorcycle` 类进行如下更新：

```csharp
class Motorcycle
{
    public int driverIntensity;
    public void PopAWheely()
    {
        for (int i = 0; i <= driverIntensity; i++)
        {
            Console.WriteLine("Yeeeeeee Haaaaaeewww!");
        }
    }
    // 恢复默认构造函数，它将
    // 将所有数据成员设置为默认值。
    public Motorcycle() {}
    // 我们的自定义构造函数。
    public Motorcycle(int intensity)
    {
        driverIntensity = intensity;
    }
}
```

> **注意：** 既然你已经更好地理解了类构造函数的作用，这里有一个好用的快捷方式。Visual Studio 和 Visual Studio Code 都提供了 `ctor` 代码片段。当你输入 `ctor` 并按 Tab 键时，IDE 会自动定义一个自定义默认构造函数。然后你可以添加自定义参数和实现逻辑。试试看。

#### 理解 `this` 关键字的作用

C# 提供了 `this` 关键字，用于访问当前类实例。`this` 关键字的一个可能用途是解决作用域歧义，当传入的参数与类的数据字段同名时，可能会产生这种歧义。然而，你也可以采用一种不会导致此类歧义的命名约定；为了说明 `this` 关键字的这种用法，请用一个新的字符串字段（名为 `name`）更新你的 `Motorcycle` 类，以表示驾驶员的姓名。接下来，添加一个名为 `SetDriverName()` 的方法，实现如下：

```csharp
class Motorcycle
{
    public int driverIntensity;
    // 表示驾驶员姓名的新成员。
    public string name;
    public void SetDriverName(string name) => name = name;
    ...
}
```

尽管这段代码可以编译，但 C# 编译器会显示一条警告消息，告知你已将变量赋值给了自身！为了说明这一点，请更新你的代码以调用 `SetDriverName()`，然后打印出 `name` 字段的值。你可能会惊讶地发现 `name` 字段的值是一个空字符串！

```csharp
// 创建一个驾驶员名为 Tiny 的 Motorcycle？
Motorcycle c = new Motorcycle(5);
c.SetDriverName("Tiny");
c.PopAWheely();
Console.WriteLine("Rider name is {0}", c.name);  // 打印出一个空的名称值！
```

问题在于，`SetDriverName()` 的实现将传入的参数*赋值给了自身*，因为编译器假定 `name` 指的是当前方法作用域中的变量，而不是类作用域中的 `name` 字段。为了告知编译器你想要将当前对象的 `name` 数据字段设置为传入的 `name` 参数，只需使用 `this` 来解决歧义。

```csharp
public void SetDriverName(string name) => this.name = name;
```

如果没有歧义，在访问数据字段或成员时，你不需要使用 `this` 关键字。例如，如果你将字符串数据成员从 `name` 重命名为 `driverName`（这也需要你更新顶层语句），那么 `this` 的使用是可选的，因为不再存在作用域歧义。

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;
    public void SetDriverName(string name)
    {
        // 这两个语句在功能上是相同的。
        driverName = name;
        this.driverName = name;
    }
    ...
}
```

尽管在无歧义的情况下使用 `this` 几乎没有什么好处，但在实现类成员时，你仍然可能会发现这个关键字很有用，因为像 Visual Studio 和 Visual Studio Code 这样的 IDE 在指定 `this` 时会启用 IntelliSense。当你忘记了类成员的名称并想快速回忆其定义时，这会很有帮助。

> **注意：** 一种常见的命名约定是以下划线开头命名私有（或内部）类级变量（例如 `_driverName`），这样 IntelliSense 会将所有变量显示在列表顶部。在我们这个简单的示例中，所有字段都是公共的，因此此命名约定不适用。在本书的其余部分，你将看到以开头下划线命名的私有和内部变量。

##### 使用 `this` 进行构造函数链式调用

`this` 关键字的另一个用途是使用一种称为*构造函数链式调用*的技术来设计类。当你有一个定义了多个构造函数的类时，这种设计模式会很有用。鉴于构造函数通常会验证传入的参数以强制执行各种业务规则，因此在类的构造函数集中发现冗余的验证逻辑是很常见的。请考虑以下更新的 `Motorcycle`：

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;
    public Motorcycle() { }
    // 冗余的构造函数逻辑！
    public Motorcycle(int intensity)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
    }
    public Motorcycle(int intensity, string name)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

这里（也许是为了确保骑手的安全），每个构造函数都在确保强度级别永远不会超过 10。虽然这很好，但你在两个构造函数中确实有冗余的代码语句。这并不理想，因为如果你的规则发生变化（例如，强度不应超过 5 而不是 10），你将需要在多个位置更新代码。



一种改善当前状况的方法是在`Motorcycle`类中定义一个方法来验证传入的参数。如果这样做，每个构造函数在赋值前都可以调用此方法。虽然这种方法允许你在业务规则变化时隔离需要更新的代码，但现在你面临以下冗余：

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;

    // 构造函数。
    public Motorcycle() { }
    public Motorcycle(int intensity)
    {
        SetIntensity(intensity);
    }
    public Motorcycle(int intensity, string name)
    {
        SetIntensity(intensity);
        driverName = name;
    }

    public void SetIntensity(int intensity)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
    }
    ...
}
```

更简洁的方法是将接受**最多参数**的构造函数指定为“主构造函数”，并让其实现执行所需的验证逻辑。其余构造函数可以利用`this`关键字将传入的参数转发给主构造函数，并根据需要提供任何附加参数。这样，你只需维护整个类的一个构造函数，而其余构造函数基本上为空。

#### 理解封装

以下是`Motorcycle`类的最终版本（为了说明，增加了一个额外的构造函数）。在链式构造函数中，请注意`this`关键字是如何通过冒号运算符“悬挂”在构造函数声明之外（位于构造函数本身的作用域之外）。

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;

    // 构造函数链式调用。
    public Motorcycle() {}
    public Motorcycle(int intensity)
        : this(intensity, "") {}
    public Motorcycle(string name)
        : this(0, name) {}

    // 这是执行所有实际工作的“主”构造函数。
    public Motorcycle(int intensity, string name)
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

需要理解的是，使用`this`关键字进行构造函数链式调用并非强制要求。然而，当你使用这种技术时，最终往往会得到一个更易于维护且更简洁的类定义。再次强调，使用这种技术可以简化编程任务，因为实际工作被委托给单个构造函数（通常是参数最多的构造函数），而其他构造函数只是“传递责任”。

> **注意**：回顾第[4](https://doi.org/10.1007/978-1-4842-7869-7_4)章，C#支持可选参数。如果在类构造函数中使用可选参数，可以用更少的代码实现与构造函数链式调用相同的优势。稍后你将看到如何做到这一点。

##### 观察构造函数流程

最后一点，要知道一旦构造函数将参数传递给指定的主构造函数（并且该构造函数已处理完数据），最初由调用者调用的构造函数将完成执行任何剩余的代码语句。为了说明这一点，请使用适当的`Console.WriteLine()`调用更新`Motorcycle`类的每个构造函数。

```csharp
class Motorcycle
{
    public int driverIntensity;
    public string driverName;

    // 构造函数链式调用。
    public Motorcycle()
    {
        Console.WriteLine("在默认构造函数中");
    }
    public Motorcycle(int intensity)
        : this(intensity, "")
    {
        Console.WriteLine("在接收 int 参数的构造函数中");
    }
    public Motorcycle(string name)
        : this(0, name)
    {
        Console.WriteLine("在接收 string 参数的构造函数中");
    }

    // 这是执行所有实际工作的“主”构造函数。
    public Motorcycle(int intensity, string name)
    {
        Console.WriteLine("在主构造函数中");
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

现在，确保你的顶级语句按如下方式操作一个`Motorcycle`对象：

```csharp
Console.WriteLine("***** 类类型乐趣无穷 *****\n");

// 创建一个 Motorcycle 对象。
Motorcycle c = new Motorcycle(5);
c.SetDriverName("Tiny");
c.PopAWheely();
```



```csharp
Console.WriteLine("Rider name is {0}", c.driverName);

Console.ReadLine();
```

###### 第 5 章 ■ 理解封装

至此，请思考前面代码的输出结果：

```
***** Fun with Motorcycles *****
In main constructor
In constructor taking an int
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Yeeeeeee Haaaaaeewww!
Rider name is Tiny
```

如你所见，构造器逻辑的执行流程如下：

- 你通过调用需要单个`int`参数的构造器来创建对象。
- 该构造器将提供的数据转发给主构造器，并提供调用者未指定的任何其他启动参数。
- 主构造器将传入的数据分配给对象的字段数据。
- 控制权返回给最初调用的构造器，并执行剩余的代码语句。

使用构造器链的好处在于，这种编程模式适用于任何版本的 C#语言和.NET 平台。然而，如果你的目标是.NET 4.0 及更高版本，你可以利用可选参数作为传统构造器链的替代方案，进一步简化编程任务。

##### 重温可选参数

在[第 4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中，你学习了可选参数和命名参数。回顾一下，可选参数允许你为传入的参数定义默认值。如果调用者对这些默认值满意，则无需指定特定值；但他们也可以指定自定义数据来提供对象。

请考虑以下版本的`Motorcycle`类，它现在通过*单个*构造器定义提供了多种构造对象的方式：

```csharp
class Motorcycle
{
    // 使用可选参数的单个构造器。
    public Motorcycle(int intensity = 0, string name = "")
    {
        if (intensity > 10)
        {
            intensity = 10;
        }
        driverIntensity = intensity;
        driverName = name;
    }
    ...
}
```

有了这一个构造器，你现在可以使用零个、一个或两个参数来创建新的`Motorcycle`对象。回顾一下，命名参数语法允许你跳过可接受的默认设置（参见[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)）。

```csharp
static void MakeSomeBikes()
{
    // driverName = "", driverIntensity = 0
    Motorcycle m1 = new Motorcycle();
    Console.WriteLine("Name= {0}, Intensity= {1}",
        m1.driverName, m1.driverIntensity);

    // driverName = "Tiny", driverIntensity = 0
    Motorcycle m2 = new Motorcycle(name:"Tiny");
    Console.WriteLine("Name= {0}, Intensity= {1}",
        m2.driverName, m2.driverIntensity);

    // driverName = "", driverIntensity = 7
    Motorcycle m3 = new Motorcycle(7);
    Console.WriteLine("Name= {0}, Intensity= {1}",
        m3.driverName, m3.driverIntensity);
}
```

无论如何，至此你已经能够定义一个包含字段数据（即成员变量）以及各种操作（如方法和构造器）的类。接下来，让我们正式确定`static`关键字的作用。

## 理解`static`关键字

一个 C#类可以定义任意数量的*静态成员*，这些成员使用`static`关键字声明。当你这样做时，所涉及的成员必须直接从类级别调用，而不是通过对象引用变量。为了说明区别，请考虑你的老朋友`System.Console`。如你所见，你不能从对象级别调用`WriteLine()`方法，如下所示：

```csharp
// 编译器错误！WriteLine() 不是对象级别的方法！
Console c = new Console();
c.WriteLine("I can't be printed...");
```

相反，只需在静态`WriteLine()`成员前加上类名即可。

```csharp
// 正确！WriteLine() 是一个静态方法。
Console.WriteLine("Much better! Thanks...");
```

简而言之，静态成员是被（类设计者）认为非常常见，以至于在调用成员之前无需创建类实例的项。虽然任何类都可以定义静态成员，但它们通常出现在*工具类*中。根据定义，工具类是不维护任何对象级别状态，并且不使用`new`关键字创建的类。相反，工具类将所有功能作为类级别（即静态）成员公开。

例如，如果你使用 Visual Studio 对象浏览器（通过**视图 ➤ 对象浏览器**菜单项）查看`System`命名空间，你会看到`Console`、`Math`、`Environment`和`GC`类（以及其他类）的所有成员都通过静态成员公开其功能。这些只是.NET Core 基类库中的几个工具类。

再次提醒，请注意静态成员不仅存在于工具类中；它们可以是任何类定义的一部分。只需记住，静态成员将给定项提升到类级别，而不是对象级别。正如你将在接下来的几节中看到的，`static`关键字可以应用于以下内容：

- 类的数据
- 类的方法
- 类的属性
- 构造器
- 整个类定义
- 与 C# `using`关键字结合使用

让我们逐一了解这些选项，从静态数据的概念开始。

> **注意** 本章稍后在讨论属性本身时，你将研究静态属性的作用。

##### 定义静态字段数据

在设计类时，大多数情况下你会将数据定义为实例级别数据，或者换句话说，定义为非静态数据。当你定义实例级别数据时，你知道每次创建新对象时，该对象都会维护自己独立的数据副本。相反，当你定义类的*静态*数据时，该内存由该类别中的所有对象共享。

为了说明区别，创建一个名为`StaticDataAndMembers`的新控制台应用程序项目。现在，将一个名为`SavingsAccount.cs`的文件插入到你的项目中，并在该文件中创建一个名为`SavingsAccount`的新类。首先定义一个实例级别变量（用于模拟当前余额）和一个自定义构造器来设置初始余额。

```csharp
namespace StaticDataAndMembers;

// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 实例级别数据。
    public double currBalance;

    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }
}
```

当你创建`SavingsAccount`对象时，会为每个对象分配`currBalance`字段的内存。因此，你可以创建五个不同的`SavingsAccount`对象，每个对象都有自己独特的余额。此外，如果你更改一个账户的余额，其他对象不会受到影响。

另一方面，静态数据只分配一次，并在同一类别的所有对象之间共享。向`SavingsAccount`类添加一个名为`currInterestRate`的静态变量，并将其设置为默认值`0.04`。

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 一个静态数据点。
    public static double currInterestRate = 0.04;

    // 实例级别数据。
    public double currBalance;

    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }
}
```

在顶级语句中创建三个`SavingsAccount`实例，如下所示：

```csharp
using StaticDataAndMembers;

Console.WriteLine("***** Fun with Static Data *****\n");

SavingsAccount s1 = new SavingsAccount(50);
SavingsAccount s2 = new SavingsAccount(100);
SavingsAccount s3 = new SavingsAccount(10000.75);

Console.ReadLine();
```

内存中的数据分配将类似于图 5-1。

***图 5-1.** 静态数据只分配一次，并在类的所有实例之间共享*



这里假设所有储蓄账户的利率都相同。由于静态数据被同一类别的所有对象共享，如果你以任何方式修改它，所有对象在下次访问该静态数据时都会“看到”新值，因为它们本质上都在查看同一内存位置。

要理解如何修改（或获取）静态数据，你需要考虑静态方法的作用。

###### 第 5 章 ■ 理解封装

##### 定义静态方法

让我们更新 `SavingsAccount` 类，定义两个静态方法。第一个静态方法（`GetInterestRate()`）将返回当前利率，而第二个静态方法（`SetInterestRate()`）允许你修改利率。

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 实例级数据。
    public double currBalance;

    // 静态数据点。
    public static double currInterestRate = 0.04;

    public SavingsAccount(double balance)
    {
        currBalance = balance;
    }

    // 用于获取/设置利率的静态成员。
    public static void SetInterestRate(double newRate)
    => currInterestRate = newRate;

    public static double GetInterestRate()
    => currInterestRate;
}
```

现在，观察以下用法：

```csharp
using StaticDataAndMembers;

Console.WriteLine("***** 静态数据乐趣多 *****\n");

SavingsAccount s1 = new SavingsAccount(50);
SavingsAccount s2 = new SavingsAccount(100);

// 打印当前利率。
Console.WriteLine("利率为：{0}", SavingsAccount.GetInterestRate());

// 创建新对象，这不会“重置”利率。
SavingsAccount s3 = new SavingsAccount(10000.75);
Console.WriteLine("利率为：{0}", SavingsAccount.GetInterestRate());

Console.ReadLine();
```

上述代码的输出如下：

```
***** 静态数据乐趣多 *****
利率为：0.04
利率为：0.04
```

如你所见，当你创建 `SavingsAccount` 类的新实例时，静态数据的值不会被重置，因为 CoreCLR 只会将静态数据分配一次内存。此后，所有 `SavingsAccount` 类型的对象都操作同一个静态 `currInterestRate` 字段的值。

在设计任何 C# 类时，你的设计挑战之一是确定哪些数据应定义为静态成员，哪些不应定义。虽然没有硬性规定，但请记住，静态数据字段由该类型的所有对象共享。因此，如果你要定义一个*所有*对象都应共享的数据点，静态就是最佳选择。

考虑一下，如果利率变量*没有*使用 `static` 关键字定义，会发生什么情况。这意味着每个 `SavingsAccount` 对象都会拥有自己的 `currInterestRate` 字段副本。现在，假设你创建了 100 个 `SavingsAccount` 对象，并且需要修改利率。那就需要调用 `SetInterestRate()` 方法 100 次！显然，这不是建模“共享数据”的有效方式。再次强调，当你有一个值应该对该类别的所有对象通用时，静态数据是完美的选择。

> **注意：** 静态成员在其实现中引用非静态成员会导致编译器错误。相关地，在静态成员上使用 `this` 关键字也是错误的，因为 `this` 隐含着一个对象！

##### 定义静态构造函数

典型的构造函数用于在创建对象时设置其实例级数据的值。然而，如果你尝试在普通构造函数中为静态数据点赋值，会发生什么？你可能会惊讶地发现，每次创建新对象时，该值都会被重置。

为了说明这一点，假设你已按如下方式更新了 `SavingsAccount` 类的构造函数（同时请注意，你不再内联分配 `currInterestRate` 字段）：

```csharp
class SavingsAccount
{
    public double currBalance;
    public static double currInterestRate;

    // 注意，我们的构造函数正在设置
    // 静态的 currInterestRate 值。
    public SavingsAccount(double balance)
    {
```



`currInterestRate = 0.04;` // 这是静态数据！

`currBalance = balance;`

}

...

}

现在，假设你在顶级语句中编写了以下代码：

```csharp
// 创建一个账户。
SavingsAccount s1 = new SavingsAccount(50);

// 打印当前利率。
Console.WriteLine("利率为：{0}", SavingsAccount.GetInterestRate());
```

第 5 章 ■ 理解封装

```csharp
// 尝试通过属性更改利率。
SavingsAccount.SetInterestRate(0.08);

// 创建第二个账户。
SavingsAccount s2 = new SavingsAccount(100);

// 应该打印 0.08……对吧？？
Console.WriteLine("利率为：{0}", SavingsAccount.GetInterestRate());

Console.ReadLine();
```

如果你执行了上述代码，你会发现每次创建新的 `SavingsAccount` 对象时，`currInterestRate` 变量都会被重置，并且始终设置为 `0.04`。显然，在普通的实例级构造函数中设置静态数据的值，在某种程度上违背了其初衷。每次创建新对象时，类级数据都会被重置。设置静态字段的一种方法是使用成员初始化语法，就像你最初所做的那样。

```csharp
class SavingsAccount
{
  public double currBalance;

  // 一个静态数据点。
  public static double currInterestRate = 0.04;

  ...
}
```

这种方法可以确保静态字段只被赋值一次，无论你创建了多少个对象。然而，如果你的静态数据的值需要在运行时获取，该怎么办呢？例如，在典型的银行应用程序中，利率变量的值需要从数据库或外部文件中读取。执行此类任务通常需要一个方法作用域（例如构造函数）来执行代码语句。

因此，C# 允许你定义一个静态构造函数，它可以让你安全地设置静态数据的值。请考虑对类进行如下更新：

```csharp
class SavingsAccount
{
  public double currBalance;
  public static double currInterestRate;

  public SavingsAccount(double balance)
  {
    currBalance = balance;
  }

  // 一个静态构造函数！
  static SavingsAccount()
  {
    Console.WriteLine("进入静态构造函数！");
    currInterestRate = 0.04;
  }

  ...
}
```

第 5 章 ■ 理解封装

简而言之，静态构造函数是一种特殊的构造函数，当静态数据的值在编译时未知时（例如，你需要从外部文件读取值、从数据库读取值、生成随机数等），它是初始化这些静态数据值的理想场所。如果你重新运行之前的代码，你会发现输出符合预期。请注意，消息“进入静态构造函数！”只打印一次，因为 CoreCLR 会在首次使用之前调用所有静态构造函数（并且对于该应用程序实例，不会再调用它们）。

```
***** 静态数据趣谈 *****
进入静态构造函数！
利率为：0.04
利率为：0.08
```

以下是关于静态构造函数的一些要点：

- 一个给定的类只能定义一个静态构造函数。换句话说，静态构造函数不能被重载。
- 静态构造函数不接受访问修饰符，也不能接受任何参数。
- 无论创建了多少个该类型的对象，静态构造函数都只执行一次。
- 运行时在创建类的实例时，或在访问调用者调用的第一个静态成员之前，会调用静态构造函数。
- 静态构造函数在任何实例级构造函数之前执行。

经过这样的修改，当你创建新的 `SavingsAccount` 对象时，静态数据的值得以保留，因为无论创建了多少个对象，静态成员都只在静态构造函数中被设置一次。

##### 定义静态类

也可以将 `static` 关键字直接应用于类级别。当一个类被定义为 `static` 时，它不能使用 `new` 关键字创建，并且只能包含标记有 `static` 关键字的成员或数据字段。如果不是这样，你将收到编译器错误。



■ **注意**：请记住，仅公开静态功能的类（或结构）通常被称为*工具类*。

在设计工具类时，最佳实践是在类定义上应用 `static` 关键字。

乍一看，这似乎是一个相当奇怪的功能，因为一个无法创建的类看起来并没有多大用处。然而，如果你创建一个只包含静态成员和/或常量数据的类，那么这个类根本不需要被分配内存！为了说明这一点，创建一个名为 `TimeUtilClass` 的新类，并按如下方式定义它：

```
namespace StaticDataAndMembers;

// 静态类只能
// 包含静态成员！
static class TimeUtilClass
{
    public static void PrintTime()
        => Console.WriteLine(DateTime.Now.ToShortTimeString());
    public static void PrintDate()
        => Console.WriteLine(DateTime.Today.ToShortDateString());
}
```

由于这个类是用 `static` 关键字定义的，你不能使用 `new` 关键字创建 `TimeUtilClass` 的实例。相反，所有功能都在类级别公开。要测试这个类，请将以下内容添加到顶级语句中：

```
// 这些编译没有问题。
TimeUtilClass.PrintDate();
TimeUtilClass.PrintTime();

// 编译器错误！无法创建静态类的实例！
TimeUtilClass u = new TimeUtilClass();

Console.ReadLine();
```

##### 通过 C# 的 using 关键字导入静态成员

C# 6 增加了对使用 `using` 关键字导入静态成员的支持。为了说明这一点，请考虑当前定义工具类的 C# 文件。由于你正在调用 `Console` 类的 `WriteLine()` 方法，以及 `DateTime` 类的 `Now` 和 `Today` 属性，你必须为 `System` 命名空间添加一个 `using` 语句。由于这些类的成员都是静态的，你可以用以下静态 `using` 指令修改你的代码文件：

```
// 导入 Console 和 DateTime 的静态成员。
using static System.Console;
using static System.DateTime;
```

有了这些“静态导入”，你代码文件的其余部分就可以直接使用 `Console` 和 `DateTime` 类的静态成员，而无需前缀定义类。例如，你可以像这样更新你的工具类：

```
static class TimeUtilClass
{
    public static void PrintTime()
        => WriteLine(Now.ToShortTimeString());
    public static void PrintDate()
        => WriteLine(Today.ToShortDateString());
}
```

一个更实际的通过导入静态成员简化代码的例子可能涉及一个大量使用 `System.Math` 类（或其他工具类）的 C# 类。由于这个类只有静态成员，为此类型添加一个静态 `using` 语句，然后在代码文件中直接调用 `Math` 类的成员可能会稍微容易一些。

然而，请注意，过度使用静态导入语句可能会导致潜在的混淆。首先，如果多个类定义了 `WriteLine()` 方法怎么办？编译器会困惑，阅读你代码的其他人也会困惑。其次，除非开发人员熟悉 .NET Core 代码库，否则他们可能不知道 `WriteLine()` 是 `Console` 类的成员。除非人们注意到 C# 代码文件顶部的静态导入集合，否则他们可能非常不确定这个方法实际上是在哪里定义的。出于这些原因，我将在本文中限制静态 `using` 语句的使用。

无论如何，在阅读本章的这一点时，你应该能够轻松地定义包含构造函数、字段以及各种静态（和非静态）成员的简单类类型。既然你已经理解了类构造的基础知识，就可以正式研究面向对象编程的三大支柱了。

#### 定义 OOP 的支柱

所有面向对象的语言（C#、Java、C++、Visual Basic 等）都必须处理这三个核心原则，通常被称为面向对象编程（OOP）的*支柱*：



##### 面向对象编程支柱

-   **封装**：该语言如何隐藏对象的内部实现细节并维护数据完整性？
-   **继承**：该语言如何促进代码复用？
-   **多态**：该语言如何让你以相似的方式处理相关对象？

在深入探讨每个支柱的细节之前，理解它们的基本作用非常重要。以下是每个支柱的概述，将在本章剩余部分和下一章中进行全面详细的探讨。

> **注意** 本节中的示例包含在本章代码示例的 `oopexamples` 项目中。

##### 理解封装的作用

OOP 的第一个支柱称为*封装*。这一特性归结为语言隐藏对象用户不必要的实现细节的能力。例如，假设你正在使用一个名为 `DatabaseReader` 的类，它有两个主要方法，名为 `Open()` 和 `Close()`。

```csharp
// 假设这个类封装了打开和关闭数据库的细节。
DatabaseReader dbReader = new DatabaseReader();
dbReader.Open(@"C:\AutoLot.mdf");
// 对数据文件进行操作并关闭文件。
dbReader.Close();
```

虚构的 `DatabaseReader` 类封装了定位、加载、操作和关闭数据文件的内部细节。程序员喜欢封装，因为 OOP 的这一支柱使编码任务更简单。

无需担心幕后为执行 `DatabaseReader` 类工作而运行的无数行代码。你只需创建一个实例并发送适当的消息（例如，“打开位于我 C 盘上名为 `AutoLot.mdf` 的文件”）。

与封装编程逻辑的概念密切相关的是数据保护的思想。理想情况下，对象的状态数据应使用 `private`、`internal` 或 `protected` 关键字来指定。这样，外部世界必须礼貌地请求才能更改或获取底层值。这是一件好事，因为公开声明的数据点很容易被破坏（理想情况下是意外而非故意！）。

稍后你将正式研究封装的这一方面。

![](img/index-260_1.jpg)

##### 理解继承的作用

OOP 的下一个支柱，*继承*，归结为语言允许你基于现有类定义构建新类定义的能力。本质上，继承允许你通过将核心功能继承到派生子类（也称为*子类*）中来扩展基类（或*父类*）的行为。

图 5-2 显示了一个简单的例子。

***图 5-2.** “is-a”关系*

你可以将图 5-2 中的图表解读为“一个 `Hexagon` 是一个 `Shape`，而 `Shape` 是一个 `Object`”。当类通过这种继承形式相关联时，你就在类型之间建立了*“is-a”关系*。“is-a”关系被称为*继承*。

在这里，你可以假设 `Shape` 定义了一些所有后代共有的成员（可能是一个表示绘制形状颜色的值，以及其他表示高度和宽度的值）。

鉴于 `Hexagon` 类扩展了 `Shape`，它继承了 `Shape` 和 `Object` 定义的核心功能，并定义了它自己额外的与六边形相关的细节（无论这些细节是什么）。

> **注意** 在 .NET/.NET Core 平台下，`System.Object` 始终是任何类层次结构中最顶层的父类，它为所有类型定义了一些通用功能（在第 [6](https://doi.org/10.1007/978-1-4842-7869-7_6) 章中完整描述）。

在 OOP 世界中还有另一种代码复用形式：包含/委托模型，也称为*“has-a”关系*或聚合。这种复用形式不用于建立父子关系。相反，“has-a”关系允许一个类定义另一个类的成员变量，并间接地向对象用户公开其功能（如果需要）。

例如，假设你再次模拟一辆汽车。你可能想表达汽车“has-a”（拥有）收音机这个概念。尝试从 `Radio` 派生 `Car` 类，反之亦然（一辆 `Car` “is-a” `Radio`？我认为不是！）是不合逻辑的。相反，你有两个独立的类协同工作，其中 `Car` 类创建并公开 `Radio` 的功能。

```csharp
namespace OopExamples;

class Radio
{
    public void Power(bool turnOn)
    {
        Console.WriteLine("Radio on: {0}", turnOn);
    }
}

namespace OopExamples;

class Car
{
    // Car 'has-a' Radio.
    private Radio myRadio = new Radio();

    public void TurnOnRadio(bool onOff)
    {
        // 委托调用给内部对象。
        myRadio.Power(onOff);
    }
}
```

请注意，对象用户完全不知道 `Car` 类正在使用内部的 `Radio` 对象。

```csharp
using OopExamples;

Console.WriteLine("--- Fun with OOP examples ---");

// 调用被内部转发给 Radio。
Car viper = new Car();
viper.TurnOnRadio(false);
```

##### 理解多态的作用

OOP 的最后一个支柱是*多态*。这一特性体现了语言以相似方式处理相关对象的能力。具体来说，面向对象语言的这一原则允许基类定义一组对所有后代可用的成员（正式称为*多态接口*）。类的多态接口是使用任意数量的*虚拟*或*抽象*成员构建的（详见第 [6](https://doi.org/10.1007/978-1-4842-7869-7_6) 章）。

简而言之，*虚拟成员*是基类中定义了一个默认实现的成员，该实现可以被派生类更改（或更正式地说，*重写*）。相比之下，*抽象方法*是基类中不提供默认实现但提供签名的成员。

当一个类从定义了抽象方法的基类派生时，它*必须*被派生类型重写。无论哪种情况，当派生类型重写基类定义的成员时，它们本质上是在重新定义自己如何响应相同的请求。

为了预览多态，让我们为图 5-3 中所示的形状层次结构提供一些细节。

假设 `Shape` 类定义了一个名为 `Draw()` 的虚拟方法，该方法不带参数。鉴于每个形状都需要以独特的方式渲染自身，像 `Hexagon` 和 `Circle` 这样的子类可以自由地根据自己的喜好重写此方法（见图 5-3）。

![](img/index-262_1.png)

***图 5-3.** 经典多态*

设计好多态接口后，你就可以开始在代码中做出各种假设。例如，鉴于 `Hexagon` 和 `Circle` 派生自一个共同的父类（`Shape`），一个 `Shape` 类型的数组可以包含任何从此基类派生的对象。此外，鉴于 `Shape` 为所有派生类型定义了一个多态接口（本例中的 `Draw()` 方法），你可以假设数组中的每个成员都具有此功能。

考虑以下代码，它指示一个 `Shape` 派生类型的数组使用 `Draw()` 方法渲染自身：

```csharp
Shape[] myShapes = new Shape[3];
myShapes[0] = new Hexagon();
myShapes[1] = new Circle();
myShapes[2] = new Hexagon();

foreach (Shape s in myShapes)
{
    // 使用多态接口！
    s.Draw();
}

Console.ReadLine();
```

至此，我们对 OOP 支柱的简要概述就结束了。既然你已经在脑海中有了理论，本章的剩余部分将进一步探讨在 C# 中如何处理封装的细节，首先从访问修饰符开始。第 [6](https://doi.org/10.1007/978-1-4842-7869-7_6) 章将详细讨论继承和多态。

#### 理解 C# 访问修饰符（更新于 7.2）



##### 使用封装时

在使用封装时，你必须始终考虑类型的哪些方面对应用程序的各个部分可见。具体来说，类型（类、接口、结构、枚举和委托）及其成员（属性、方法、构造函数和字段）都使用特定的关键字来定义，以控制该项对应用程序其他部分的“可见性”。虽然 C# 定义了多个用于控制访问的关键字，但它们在可成功应用的位置（类型或成员）上有所不同。表 5-1 记录了每个访问修饰符的作用及其可应用的位置。

**表 5-1.** C# 访问修饰符

| C# 访问修饰符 | 可应用于 | 含义 |
| --- | --- | --- |
| `public` | 类型或类型成员 | 公共项没有访问限制。公共成员可以从对象以及任何派生类访问。公共类型可以从其他外部程序集访问。 |
| `private` | 类型成员或嵌套类型 | 私有项只能由定义该项的类（或结构）访问。 |
| `protected` | 类型成员或嵌套类型 | 受保护项可以由定义它的类及其任何子类使用。它们不能从继承链外部访问。 |
| `internal` | 类型或类型成员 | 内部项只能在当前程序集内访问。可以显式授予其他程序集查看内部项的权限。 |
| `protected internal` | 类型成员或嵌套类型 | 当 `protected` 和 `internal` 关键字组合在一个项上时，该项可在定义程序集、定义类以及定义程序集内部或外部的派生类中访问。 |
| `private protected`（7.2 新增） | 类型成员或嵌套类型 | 当 `private` 和 `protected` 关键字组合在一个项上时，该项可在定义类以及同一程序集中的派生类中访问。 |

在本章中，你只需关注 `public` 和 `private` 关键字。后续章节将探讨 `internal` 和 `protected internal` 修饰符（在构建代码库和单元测试时很有用）以及 `protected` 修饰符（在创建类层次结构时很有用）的作用。

##### 使用默认访问修饰符

默认情况下，类型成员是*隐式私有的*，而类型是*隐式内部的*。因此，以下类定义自动设置为内部，而类型的默认构造函数自动设置为私有（不过，你可能会想到，很少有需要私有类构造函数的情况）：

```csharp
// 一个具有私有默认构造函数的内部类。
class Radio
{
    Radio(){}
}
```

如果你想显式声明，可以自己添加这些关键字，不会产生不良影响（除了多敲几个键）。

```csharp
// 一个具有私有默认构造函数的内部类。
internal class Radio
{
    private Radio(){}
}
```

要允许程序的其他部分调用对象的成员，你必须使用 `public` 关键字（或者可能使用 `protected` 关键字，你将在下一章了解）来定义它们。同样，如果你想将 `Radio` 暴露给外部程序集（同样，在构建大型解决方案或代码库时很有用），则需要添加 `public` 修饰符。

```csharp
// 一个具有公共默认构造函数的公共类。
public class Radio
{
    public Radio(){}
}
```

##### 使用访问修饰符和嵌套类型

如表 5-1 所述，`private`、`protected`、`protected internal` 和 `private protected` 访问修饰符可以应用于*嵌套类型*。[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)将详细探讨嵌套。然而，此时你需要知道的是，嵌套类型是直接在类或结构的作用域内声明的类型。

举例来说，这里有一个私有枚举（名为 `CarColor`）嵌套在一个公共类（名为 `SportsCar`）中：

```csharp
namespace OopExamples;

public class SportsCar
{
    // 好的！嵌套类型可以标记为私有。
}
```


```csharp
private enum CarColor
{
    Red, Green, Blue
}
```

此处，允许在嵌套类型上应用 `private` 访问修饰符。然而，非嵌套类型（例如 `SportsCar`）只能使用 `public` 或 `internal` 修饰符进行定义。因此，以下类定义是非法的：

```csharp
// 错误！非嵌套类型不能标记为 private！
private class SportsCar
{}
```

#### 理解第一支柱：C# 的封装服务

封装的概念围绕这样一个理念：对象的数据不应直接从对象实例访问。相反，类数据被定义为 `private`。如果对象用户想要更改对象的状态，则应通过公共成员间接进行。为了说明封装服务的必要性，假设你创建了以下类定义：

```csharp
// 一个包含单个公共字段的类。
class Book
{
    public int numberOfPages;
}
```

公共数据的问题在于，数据本身无法“理解”当前赋予它的值是否与系统的当前业务规则相符。如你所知，C# 中 `int` 的上限非常大（2,147,483,647）。因此，编译器允许以下赋值：

```csharp
// 嗯，这可真是一本超长微型小说！
Book miniNovel = new Book();
miniNovel.numberOfPages = 30_000_000;
```

虽然你没有超出 `int` 数据类型的边界，但很明显，一本页数达到 30,000,000 页的微型小说有点不合理。如你所见，公共字段无法捕获逻辑上的上限（或下限）。如果你的当前系统有一条业务规则规定一本书的页数必须在 1 到 1,000 页之间，你将无法通过编程方式强制执行此规则。因此，公共字段在生产级别的类定义中通常没有立足之地。

> **注意：** 更具体地说，表示对象状态的类成员不应标记为 `public`。正如你将在本章后面看到的，公共常量和公共只读字段非常有用。

封装提供了一种保持对象状态数据完整性的方法。与其定义公共字段（这很容易导致数据损坏），你应该养成定义*私有数据*的习惯，并通过以下两种主要技术之一间接操作这些数据。

- 你可以定义一对公共访问器（`get`）和修改器（`set`）方法。
- 你可以定义一个公共属性。

无论你选择哪种技术，关键在于，一个封装良好的类应该保护其数据，并隐藏其操作细节，使其免受外部世界的窥探。这通常被称为*黑盒编程*。这种方法的美妙之处在于，对象可以自由地更改给定方法在底层实现的方式。只要方法的参数和返回值保持不变，它就不会破坏任何使用它的现有代码。

##### 使用传统访问器和修改器进行封装

在本章剩余部分，你将构建一个相当完整的类，用于模拟一个通用员工。为了开始，创建一个名为 `EmployeeApp` 的新控制台应用程序项目，并创建一个名为 `Employee.cs` 的新类文件。使用以下命名空间、字段、方法和构造函数更新 `Employee` 类：

```csharp
namespace EmployeeApp;

class Employee
{
    // 字段数据。
    private string _empName;
    private int _empId;
    private float _currPay;

    // 构造函数。
    public Employee() {}
    public Employee(string name, int id, float pay)
    {
        _empName = name;
        _empId = id;
        _currPay = pay;
    }

    // 方法。
    public void GiveBonus(float amount) => _currPay += amount;
    public void DisplayStats()
    {
        Console.WriteLine("姓名: {0}", _empName);
        Console.WriteLine("ID: {0}", _empId);
        Console.WriteLine("薪资: {0}", _currPay);
    }
}
```


注意，`Employee`类的字段当前是使用`private`关键字定义的。因此，`_empName`、`_empId`和`_currPay`字段无法从对象变量直接访问。因此，代码中的以下逻辑会导致编译器错误：

```
Employee emp = new Employee();

// Error! Cannot directly access private members
// from an object!
emp._empName = "Marv";
```

如果你希望外部世界与员工的完整姓名进行交互，传统方法是定义一个访问器（`get`方法）和一个修改器（`set`方法）。`get`方法的作用是向调用者返回底层状态数据的当前值。`set`方法允许调用者更改底层状态数据的当前值，前提是满足定义的业务规则。

为了说明这一点，让我们封装`empName`字段。为此，请将以下公共方法添加到`Employee`类中。注意，`SetName()`方法对传入数据执行检查，以确保字符串长度不超过 15 个字符。如果超过，则向控制台打印错误信息并返回，而不更改`empName`字段。

> **注意**：如果这是一个生产级别的类，你可能还需要在构造函数逻辑中检查员工姓名的字符长度。暂时忽略这个细节，稍后在学习属性语法时你会清理这段代码。

```
class Employee
{
    // Field data.
    private string _empName;
    ...

    // Accessor (get method).
    public string GetName() => _empName;

    // Mutator (set method).
    public void SetName(string name)
    {
        // Do a check on incoming value
        // before making assignment.
        if (name.Length > 15)
        {
            Console.WriteLine("Error! Name length exceeds 15 characters!");
        }
        else
        {
            _empName = name;
        }
    }
}
```

这种技术需要两个名称不同的方法来操作单个数据点。要测试你的新方法，请按如下方式更新你的代码方法：

```
using EmployeeApp;

Console.WriteLine("***** Fun with Encapsulation *****\n");

Employee emp = new Employee("Marvin", 456, 30_000);
emp.GiveBonus(1000);
emp.DisplayStats();

// Use the get/set methods to interact with the object's name.
emp.SetName("Marv");
Console.WriteLine("Employee is named: {0}", emp.GetName());

Console.ReadLine();
```

由于`SetName()`方法中的代码，如果你尝试指定超过 15 个字符（见下文），你会发现硬编码的错误信息被打印到控制台：

```
// Longer than 15 characters! Error will print to console.
Employee emp2 = new Employee();
emp2.SetName("Xena the warrior princess");

Console.ReadLine();
```

到目前为止一切顺利。你已经使用两个公共方法`GetName()`和`SetName()`封装了私有字段`empName`。如果你要进一步封装`Employee`类中的数据，则需要添加各种其他方法（例如`GetID()`、`SetID()`、`GetCurrentPay()`、`SetCurrentPay()`）。每个修改器方法还可以包含各种代码行来检查其他业务规则。虽然这当然可以做到，但 C#语言提供了一种有用的替代表示法来封装类数据。

##### 使用属性进行封装

虽然你可以使用传统的`get`和`set`方法封装字段数据，但.NET Core 语言更倾向于使用*属性*来强制封装状态数据。首先，要理解属性只是“真正的”访问器和修改器方法（分别命名为`get`和`set`）的容器。因此，作为类设计者，你仍然可以在进行值赋值之前执行任何必要的内部逻辑（例如，将值转换为大写、清除非法字符、检查数值的边界等）。

以下是更新后的`Employee`类，现在使用属性语法（而不是传统的`get`和`set`方法）强制封装每个字段：

```
class Employee
{
    // Field data.
    private string _empName;
    private int _empId;
    private float _currPay;

    // Properties!
```



`public string Name`

`{`

`get { return _empName; }`

`set`

`{`

`if (value.Length > 15)`

`{`

`Console.WriteLine("错误！姓名长度超过 15 个字符！");`

`}`

`else`

`{`

`_empName = value;`

`}`

`}`

`}`

`// 我们可以为这些属性的 set 访问器添加额外的业务规则；`
`// 不过，对于本例而言，没有必要这样做。`

`public int Id`

`{`

`get { return _empId; }`

`set { _empId = value; }`

`}`

`public float Pay`

`{`

`get { return _currPay; }`

`set { _currPay = value; }`

`}`

`...`

`}`

C# 属性是通过在属性内部直接定义 `get` 作用域（访问器）和 `set` 作用域（赋值器）来构成的。请注意，属性通过看似返回值的方式指定了其封装的数据类型。同时也要注意，与方法不同，属性在定义时不使用括号（即使是空括号也不行）。请思考以下对你当前 `Id` 属性的说明：

```
// 'int' 表示此属性封装的数据类型。
public int Id // 注意没有括号。
{
    get { return _empId; }
    set { _empID = value; }
}
```

在属性的 `set` 作用域内，你会使用一个名为 `value` 的标记，它用于表示调用者传入的、用于给属性赋值的值。这个标记*并非*真正的 C# 关键字，而是一种被称为*上下文关键字*的东西。当标记 `value` 位于属性的 `set` 作用域内时，它始终表示调用者正在赋值的值，并且其底层数据类型始终与属性本身相同。

因此，请注意 `Name` 属性是如何像这样测试字符串长度的：

```
public string Name
{
    get { return _empName; }
    set
    {
        // 这里，value 实际上是一个字符串。
        if (value.Length > 15)
        { Console.WriteLine("错误！姓名长度超过 15 个字符！");
        }
        else
        {
            empName = value;
        }
    }
}
```

当你设置好这些属性后，对于调用者而言，它看起来就像是在获取和设置一个*公共*的*数据点*；然而，正确的 `get` 和 `set` 代码块会在幕后被调用，以保持封装性。

```
using EmployeeApp;

Console.WriteLine("***** 封装乐趣多 *****\n");

Employee emp = new Employee("Marvin", 456, 30000);
emp.GiveBonus(1000);
emp.DisplayStats();

// 重置并获取 Name 属性。
emp.Name = "Marv";
Console.WriteLine("员工姓名为: {0}", emp.Name);
Console.ReadLine();
```

属性（相对于访问器和赋值器方法）还能让你的类型更易于操作，因为属性能够响应 C# 的内置运算符。为了说明这一点，假设 `Employee` 类类型有一个表示员工年龄的内部私有成员变量。以下是相关的更新（注意构造函数链的使用）：

```
class Employee
{
    ...
    // 新字段和属性。
    private int _empAge;
    public int Age
    {
        get { return _empAge; }
        set { _empAge = value; }
    }

    // 更新后的构造函数。
    public Employee() {}
    public Employee(string name, int id, float pay)
        :this(name, 0, id, pay){}
    public Employee(string name, int age, int id, float pay)
    {
        _empName = name;
        _empId = id;
        _empAge = age;
        _currPay = pay;
    }

    // 更新后的 DisplayStats() 方法现在考虑了年龄。
    public void DisplayStats()
    {
        Console.WriteLine("姓名: {0}", _empName);
        Console.WriteLine("ID: {0}", _empId);
        Console.WriteLine("年龄: {0}", _empAge);
        Console.WriteLine("薪资: {0}", _currPay);
    }
}
```

现在假设你创建了一个名为 `joe` 的 `Employee` 对象。在他生日那天，你想将年龄增加一岁。使用传统的访问器和赋值器方法，你需要编写如下代码：

```
Employee joe = new Employee();
joe.SetAge(joe.GetAge() + 1);
```

然而，如果你使用名为 `Age` 的属性来封装 `empAge`，你就可以简单地这样写：

```
Employee joe = new Employee();
joe.Age++;
```

###### 属性作为表达式体成员（C# 7.0 新特性）

如前所述，属性的 `get` 和 `set` 访问器也可以编写为表达式体成员。



###### 第 5 章：理解封装

##### 在类定义中使用属性

属性，特别是属性的 set 部分，是封装类业务规则的常见位置。目前，`Employee` 类有一个 `Name` 属性，确保名称不超过 15 个字符。其余属性（`ID`、`Pay` 和 `Age`）也可以添加相应的逻辑。

虽然这很好，但也要考虑类构造函数通常内部执行的操作。它会接收传入的参数，检查数据的有效性，然后赋值给内部的私有字段。

目前，你的主构造函数*没有*检查传入字符串数据的有效范围，因此你可以像这样更新该成员：

```csharp
public Employee(string name, int age, int id, float pay)
{
    // 嗯，这似乎是个问题...
    if (name.Length > 15)
    {
        Console.WriteLine("错误！名称长度超过 15 个字符！");
    }
    else
    {
        _empName = name;
    }
    _empId = id;
    _empAge = age;
    _currPay = pay;
}
```

我相信你能看出这种方法的问题。`Name` 属性和主构造函数在执行相同的错误检查。如果你还要对其他数据点进行检查，就会产生大量重复代码。为了精简代码并将所有错误检查集中到一处，你应该*始终*在需要获取或设置值时使用类中的属性。请看下面更新后的构造函数：

```csharp
public Employee(string name, int age, int id, float pay)
{
    // 更好！在设置类数据时使用属性。
    // 这减少了重复错误检查的数量。
    Name = name;
    Age = age;
    ID = id;
    Pay = pay;
}
```

除了在赋值时更新构造函数以使用属性外，在整个类实现中使用属性也是一个好习惯，这样可以确保始终执行业务规则。在许多情况下，唯一直接引用底层私有数据的地方就是属性本身。基于此，以下是更新后的 `Employee` 类：

```csharp
class Employee
{
    // 字段数据。
    private string _empName;
    private int _empId;
    private float _currPay;
    private int _empAge;

    // 构造函数。
    public Employee() { }
    public Employee(string name, int id, float pay)
        :this(name, 0, id, pay){}
    public Employee(string name, int age, int id, float pay)
    {
        Name = name;
        Age = age;
        ID = id;
        Pay = pay;
    }

    // 方法。
    public void GiveBonus(float amount) => Pay += amount;
    public void DisplayStats()
    {
        Console.WriteLine("姓名: {0}", Name);
        Console.WriteLine("ID: {0}", Id);
        Console.WriteLine("年龄: {0}", Age);
        Console.WriteLine("薪资: {0}", Pay);
    }

    // 属性与之前相同...
    ...
}
```

##### 只读属性

在封装数据时，你可能希望配置一个*只读属性*。为此，只需省略 `set` 块即可。例如，假设你有一个名为 `SocialSecurityNumber` 的新属性，它封装了一个名为 `empSSN` 的私有字符串变量。如果你想将其设为只读属性，可以这样写：

```csharp
public string SocialSecurityNumber
{
    get { return _empSSN; }
}
```

只有 getter 的属性也可以使用表达式主体成员进行简化。下面这行代码与前面的代码块等效：

```csharp
public string SocialSecurityNumber => _empSSN;
```

现在假设你的类构造函数有一个新参数，允许调用者设置对象的 SSN。由于 `SocialSecurityNumber` 属性是只读的，你不能像这样设置值：

```csharp
public Employee(string name, int age, int id, float pay, string ssn)
{
    Name = name;
    Age = age;
    ...
}
```



`ID = id;`

`Pay = pay;`

// 哎呀！如果属性是只读的，这就不再可行了。

`SocialSecurityNumber = ssn;`

}

除非你愿意将属性重新设计为可读写（你很快就会这么做），否则对于只读属性，你唯一的选择就是在构造函数逻辑中使用底层的 `empSSN` 成员变量，如下所示：

```
public Employee(string name, int age, int id, float pay, string ssn)
{
    ...
    // 根据需要检查传入的 ssn 参数，然后设置值。
    empSSN = ssn;
}
```

##### 只写属性

如果你想将属性配置为*只写属性*，请省略 `get` 块，如下所示：

```
public int Id
{
    set { _empId = value; }
}
```

##### 在属性中混合使用私有和公共的 Get/Set 方法

在定义属性时，`get` 和 `set` 方法的访问级别可以不同。以社会保障号码为例，如果目标是防止从类*外部*修改该号码，那么可以将 `get` 方法声明为公共的，而将 `set` 方法声明为私有的，如下所示：

```
public string SocialSecurityNumber
{
    get => _empSSN;
    private set => _empSSN = value;
}
```

请注意，这会将属性从只读更改为可读写。区别在于，写入操作对定义类之外的任何内容都是隐藏的。

##### 重温 `static` 关键字：定义静态属性

在本章前面部分，你已经了解了 `static` 关键字的作用。既然你已经理解了 C# 属性语法的使用，那么可以正式定义静态属性了。在本章前面创建的 `StaticDataAndMembers` 项目中，你的 `SavingsAccount` 类有两个用于获取和设置利率的公共静态方法。然而，更标准的做法是将这个数据点封装在一个静态属性中。示例如下（注意 `static` 关键字的使用）：

```
// 一个简单的储蓄账户类。
class SavingsAccount
{
    // 实例级数据。
    public double currBalance;

    // 一个静态数据点。
    private static double _currInterestRate = 0.04;

    // 一个静态属性。
    public static double InterestRate
    {
        get { return _currInterestRate; }
        set { _currInterestRate = value; }
    }
    ...
}
```

如果你想用这个属性替换之前的静态方法，可以像这样更新你的代码：

```
// 通过属性打印当前利率。
Console.WriteLine("Interest Rate is: {0}", SavingsAccount.InterestRate);
```

##### 使用属性模式进行模式匹配（C# 8.0 新特性）

当表达式结果非空，并且每个嵌套模式都与表达式结果的相应属性或字段匹配时，属性模式会匹配该表达式。换句话说，属性模式允许你匹配对象的属性。为了设置示例，在 `EmployeeApp` 项目中添加一个新文件（`EmployeePayTypeEnum.cs`），用于定义员工薪酬类型的枚举，如下所示：

```
namespace EmployeeApp;

public enum EmployeePayTypeEnum
{
    Hourly,
    Salaried,
    Commission
}
```

为 `Employee` 类添加一个薪酬类型属性，并在构造函数中对其进行初始化。相关的代码更改如下所示：

```
private EmployeePayTypeEnum _payType;
public EmployeePayTypeEnum PayType
{
    get => _payType;
    set => _payType = value;
}
```

```
public Employee(string name, int id, float pay, string empSsn)
    : this(name, 0, id, pay, empSsn, EmployeePayTypeEnum.Salaried)
{
}

public Employee(string name, int age, int id,
    float pay, string empSsn, EmployeePayTypeEnum payType)
{
    Name = name;
    Id = id;
    Age = age;
    Pay = pay;
    SocialSecurityNumber = empSsn;
    PayType = payType;
}
```

现在所有部分都已就位，`GiveBonus()` 方法可以根据员工的薪酬类型进行更新。佣金制员工获得奖金的 10%，时薪制员工获得相当于 40 小时按比例计算的奖金，而固定薪资制员工则获得输入的金额。更新后的 `GiveBonus()` 方法如下所示：

```
public void GiveBonus(float amount)
{
    Pay = this switch
    {
        { PayType: EmployeePayTypeEnum.Commission }
            => Pay += .10F * amount,
        { PayType: EmployeePayTypeEnum.Hourly }
            => Pay += 40F * amount / 2080F,
    };
}
```



```csharp
{PayType: EmployeePayTypeEnum.Salaried }
=> Pay += amount,
_ => Pay+=0
};
```

与其他使用模式匹配的 `switch` 语句一样，要么必须包含一个兜底的 `case` 语句，要么当没有任何 `case` 语句匹配时，`switch` 语句必须抛出异常。

为了测试这一点，请将以下代码添加到顶层语句中：

```csharp
Employee emp = new Employee("Marvin",45,123,1000,"111-11-1111",EmployeePayTypeEnum.Salaried);
Console.WriteLine(emp.Pay);
emp.GiveBonus(100);
Console.WriteLine(emp.Pay);
```

模式中可以包含多个属性。假设你想确保每个获得奖金的员工年龄都大于 18 岁。你可以将方法更新为以下形式：

```csharp
public void GiveBonus(float amount)
{
    Pay = this switch
    {
        {Age: >= 18, PayType: EmployeePayTypeEnum.Commission }
            => Pay += .10F * amount,
        { Age: >= 18, PayType: EmployeePayTypeEnum.Hourly }
            => Pay += 40F * amount/2080F,
        { Age: >= 18, PayType: EmployeePayTypeEnum.Salaried }
            => Pay += amount,
        _ => Pay+=0
    };
}
```

属性模式可以嵌套，以便沿着属性链向下导航。为了演示这一点，请为 `HireDate` 添加一个公共属性，如下所示：

```csharp
private DateTime _hireDate;
public DateTime HireDate
{
    get => _hireDate;
    set => _hireDate = value;
}
```

接下来，更新 `switch` 语句，检查每位员工的入职年份是否在 2020 年之后，以确定其是否有资格获得奖金：

```csharp
public void GiveBonus(float amount)
{
    Pay = this switch
    {
        {Age: >= 18, PayType: EmployeePayTypeEnum.Commission , HireDate: { Year: > 2020 }}
            => Pay += .10F * amount,
        { Age: >= 18, PayType: EmployeePayTypeEnum.Hourly , HireDate: { Year: > 2020 } }
            => Pay += 40F * amount/2080F,
        { Age: >= 18, PayType: EmployeePayTypeEnum.Salaried , HireDate: { Year: > 2020 } }
            => Pay += amount,
        _ => Pay+=0
    };
}
```

##### 扩展属性模式（C# 10 新特性）

C# 10 中新增了扩展属性模式，可用于替代嵌套下游属性的写法。这一更新简化了前面的示例，如下所示：

```csharp
public void GiveBonus(float amount)
{
    Pay = this switch
    {
        { Age: >= 18, PayType: EmployeePayTypeEnum.Commission, HireDate.Year: > 2020 }
            => Pay += .10F * amount,
        { Age: >= 18, PayType: EmployeePayTypeEnum.Hourly, HireDate.Year: > 2020 }
            => Pay += 40F * amount / 2080F,
        { Age: >= 18, PayType: EmployeePayTypeEnum.Salaried, HireDate.Year: > 2020 }
            => Pay += amount,
        _ => Pay += 0
    };
}
```

#### 理解自动属性

在构建属性来封装数据时，你经常会发现 `set` 作用域中包含用于强制执行程序业务规则的代码。然而，在某些情况下，除了简单的获取和设置值之外，你可能不需要任何实现逻辑。这意味着你最终可能会编写大量类似如下的代码：

```csharp
// 使用标准属性语法的 Car 类型。
class Car
{
    private string carName = "";
    public string PetName
    {
        get { return carName; }
        set { carName = value; }
    }
}
```

在这些情况下，多次定义私有支持字段和简单的属性定义会显得相当冗长。举例来说，如果你正在建模一个需要九个私有字段数据点的类，最终你将编写九个相关的属性，而这些属性不过是用于封装服务的薄包装器。

为了简化提供字段数据简单封装的过程，你可以使用*自动属性语法*。顾名思义，这一特性将使用一种新的语法，把定义私有支持字段及相关 C# 属性成员的工作交给编译器处理。为了说明这一点，创建一个名为 `AutoProps` 的新控制台应用程序项目，并添加一个名为 `Car.cs` 的新类文件。现在，考虑使用这种语法快速创建三个属性的 `Car` 类的重写版本：

```csharp
namespace AutoProps;

class Car
{
    // 自动属性！无需定义支持字段。
    public string PetName { get; set; }
    public int Speed { get; set; }
    public string Color { get; set; }
}
```



■ **注意** Visual Studio 和 Visual Studio Code 提供了 `prop` 代码片段。如果在类定义中输入 `prop` 并按两次 Tab 键，IDE 将生成一个新自动属性的起始代码。然后，你可以使用 Tab 键遍历定义的每个部分来填写详细信息。试试看！

在定义自动属性时，只需指定访问修饰符、基础数据类型、属性名称以及空的 `get`/`set` 作用域。在编译时，你的类型将获得一个自动生成的私有支持字段以及 `get`/`set` 逻辑的合适实现。

■ **注意** 自动生成的私有支持字段的名称在你的 C# 代码库中不可见。唯一能看到它的方法是使用诸如 `ildasm.exe` 之类的工具。

###### 第 5 章 ■ 理解封装

自 C# 6 起，可以通过省略 `set` 作用域来定义“只读自动属性”。只读自动属性只能在构造函数中设置。但是，无法定义只写属性。为了巩固理解，请考虑以下代码：

```csharp
// 只读属性？这是可以的！
public int MyReadOnlyProp { get; }

// 只写属性？错误！
public int MyWriteOnlyProp { set; }
```

##### 与自动属性交互

由于编译器会在编译时定义私有支持字段（并且这些字段在 C# 代码中不能直接访问），因此定义自动属性的类始终需要使用属性语法来获取和设置基础值。这一点很重要，因为许多程序员会在类定义中直接使用私有字段，而在此情况下这是不可能的。例如，如果 `Car` 类要提供一个 `DisplayStats()` 方法，它需要使用属性名称来实现此方法。

```csharp
class Car
{
    // 自动属性！
    public string PetName { get; set; }
    public int Speed { get; set; }
    public string Color { get; set; }

    public void DisplayStats()
    {
        Console.WriteLine("Car Name: {0}", PetName);
        Console.WriteLine("Speed: {0}", Speed);
        Console.WriteLine("Color: {0}", Color);
    }
}
```

当你使用通过自动属性定义的对象时，可以使用预期的属性语法来赋值和获取值。

```csharp
using AutoProps;

Console.WriteLine("***** 自动属性乐趣多 *****\n");

Car c = new Car();
c.PetName = "Frank";
c.Speed = 55;
c.Color = "Red";

Console.WriteLine("你的车叫 {0}？这有点奇怪……", c.PetName);
c.DisplayStats();

Console.ReadLine();
```

##### 自动属性与默认值

当你使用自动属性封装数值或布尔数据时，可以直接在代码库中使用自动生成的类型属性，因为隐藏的支持字段会被分配一个安全的默认值（布尔值为 `false`，数值数据为 `0`）。但是请注意，如果使用自动属性语法包装另一个类变量，隐藏的私有引用类型也会被设置为默认值 `null`（如果不小心，这可能会带来问题）。

让我们在当前项目中插入一个名为 `Garage.cs` 的新类文件，它使用了两个自动属性（当然，一个真实的车库类可能会维护一个 `Car` 对象的集合；但这里忽略这个细节）。

```csharp
namespace AutoProps;

class Garage
{
    // 隐藏的 int 支持字段被设置为零！
    public int NumberOfCars { get; set; }

    // 隐藏的 Car 支持字段被设置为 null！
    public Car MyAuto { get; set; }
}
```

鉴于 C# 对字段数据的默认值，你可以直接打印出 `NumberOfCars` 的值（因为它自动被赋值为零），但如果直接调用 `MyAuto`，你将在运行时收到“空引用异常”，因为后台使用的 `Car` 成员变量尚未被分配新对象。

```csharp
...
Garage g = new Garage();

// 没问题，打印默认值零。
Console.WriteLine("Number of Cars: {0}", g.NumberOfCars);

// 运行时错误！支持字段当前为 null！
Console.WriteLine(g.MyAuto.PetName);

Console.ReadLine();
```

为了解决这个问题，你可以更新类构造函数，确保对象以安全的方式创建。示例如下：

```csharp
class Garage
{
    // 隐藏的支持字段被设置为零！
    public int NumberOfCars { get; set; }

    // 隐藏的支持字段被设置为 null！
    public Car MyAuto { get; set; }

    // 必须使用构造函数来覆盖分配给隐藏支持字段的默认值。
    public Garage()
    {
        MyAuto = new Car();
        NumberOfCars = 1;
    }

    public Garage(Car car, int number)
    {
        MyAuto = car;
        NumberOfCars = number;
    }
}
```

经过此修改，你现在可以将一个 `Car` 对象放入 `Garage` 对象中，如下所示：

```csharp
using AutoProps;

Console.WriteLine("***** 自动属性乐趣多 *****\n");

// 创建一辆车。
Car c = new Car();
c.PetName = "Frank";
c.Speed = 55;
c.Color = "Red";
c.DisplayStats();

// 把车放进车库。
Garage g = new Garage();
g.MyAuto = c;

Console.WriteLine("车库中的车辆数：{0}", g.NumberOfCars);
Console.WriteLine("你的车叫：{0}", g.MyAuto.PetName);

Console.ReadLine();
```

##### 初始化自动属性

虽然前面的方法可行，但自 C# 6 发布以来，你获得了一种语言特性，可以简化自动属性如何接收其初始值赋值的过程。回想本章开头，类的数据字段可以在声明时直接分配初始值。示例如下：

```csharp
class Car
{
    private int numberOfDoors = 2;
}
```

类似地，C# 现在允许你为编译器生成的基础支持字段分配初始值。这让你免去了在类构造函数中添加代码语句以确保属性数据按预期创建的麻烦。

以下是 `Garage` 类的更新版本，它将自动属性初始化为合适的值。请注意，你不再需要向默认类构造函数添加逻辑来进行安全赋值。在此版本中，你直接将一个新的 `Car` 对象赋值给 `MyAuto` 属性。

```csharp
class Garage
{
    // 隐藏的支持字段被设置为 1。
    public int NumberOfCars { get; set; } = 1;

    // 隐藏的支持字段被设置为一个新的 Car 对象。
    public Car MyAuto { get; set; } = new Car();

    public Garage() { }

    public Garage(Car car, int number)
    {
        MyAuto = car;
        NumberOfCars = number;
    }
}
```

你可能同意，自动属性是 C# 编程语言的一个不错特性，因为你可以使用简化的语法为一个类定义多个属性。当然，请注意，如果你正在构建一个需要超出获取和设置基础私有字段之外的额外代码（例如数据验证逻辑、写入事件日志、与数据库通信等）的属性，你将需要手动定义一个“常规”的 .NET Core 属性类型。C# 自动属性除了为底层（编译器生成的）私有数据提供简单封装外，不会做更多事情。

#### 理解对象初始化

如本章所示，构造函数允许你在创建新对象时指定起始值。与此相关，属性允许你以安全的方式获取和设置基础数据。当你使用其他人的类（包括 .NET Core 基类库中的类）时，经常会发现没有一个构造函数允许你设置所有底层状态数据。鉴于此，程序员通常被迫选择最佳的构造函数，然后使用一些提供的属性进行赋值。

##### 查看对象初始化语法



为了帮助简化获取对象并使其运行的过程，C# 提供了*对象初始化器语法*。使用这种技术，可以在几行代码内创建一个新的对象变量并分配一系列属性和/或公共字段。从语法上讲，对象初始化器由一组用逗号分隔的指定值组成，这些值包含在`{`和`}`标记中。初始化列表中的每个成员都映射到正在初始化的对象的公共字段或公共属性的名称。

为了演示这种语法，创建一个名为`ObjectInitializers`的新控制台应用程序项目。现在，考虑一个名为`Point`的简单类，该类使用自动属性创建（这对于对象初始化语法不是必需的，但有助于编写简洁的代码）。

```
class Point
{
    public int X { get; set; }
    public int Y { get; set; }

    public Point(int xVal, int yVal)
    {
        X = xVal;
        Y = yVal;
    }

    public Point() { }

    public void DisplayStats()
    {
        Console.WriteLine("[{0}, {1}]", X, Y);
    }
}
```

现在考虑如何使用以下任何一种方法创建`Point`对象：

```
using ObjectInitializers;

Console.WriteLine("***** Fun with Object Init Syntax *****\n");

// 通过手动设置每个属性来创建一个 Point 对象。
Point firstPoint = new Point();
firstPoint.X = 10;
firstPoint.Y = 10;
firstPoint.DisplayStats();

// 或者通过自定义构造函数创建一个 Point 对象。
Point anotherPoint = new Point(20, 20);
anotherPoint.DisplayStats();

// 或者使用对象初始化语法创建一个 Point 对象。
Point finalPoint = new Point { X = 30, Y = 30 };
finalPoint.DisplayStats();

Console.ReadLine();
```

最后一个`Point`变量没有使用自定义构造函数（就像传统做法那样），而是将值设置给公共的`X`和`Y`属性。在幕后，会调用该类型的默认构造函数，然后将值设置给指定的属性。为此，对象初始化语法只是使用默认构造函数创建类变量并逐个设置状态数据属性的语法的简写形式。

**注意**：重要的是要记住，对象初始化过程隐式地使用了属性设置器。如果属性设置器被标记为`private`，则无法使用此语法。

##### 使用仅初始化设置器（C# 9.0 新特性）

C# 9.0 中新增的一个特性是仅初始化设置器。这些设置器允许属性在初始化期间设置其值，但在对象构造完成后，该属性变为只读。

这类属性被称为*不可变的*。向项目中添加一个名为`ReadOnlyPointAfterCreation.cs`的新类文件，并添加以下代码：

```
namespace ObjectInitializers;

class PointReadOnlyAfterCreation
{
    public int X { get; init; }
    public int Y { get; init; }

    public void DisplayStats()
    {
        Console.WriteLine("InitOnlySetter: [{0}, {1}]", X, Y);
    }

    public PointReadOnlyAfterCreation(int xVal, int yVal)
    {
        X = xVal;
        Y = yVal;
    }

    public PointReadOnlyAfterCreation() { }
}
```

使用以下代码来测试这个新类：

```
// 创建构造后只读的 Point 对象
PointReadOnlyAfterCreation firstReadonlyPoint = new PointReadOnlyAfterCreation(20, 20);
firstReadonlyPoint.DisplayStats();

// 或者使用对象初始化语法创建一个 Point 对象。
PointReadOnlyAfterCreation secondReadonlyPoint = new PointReadOnlyAfterCreation { X = 30, Y = 30 };
secondReadonlyPoint.DisplayStats();
```

请注意，除了类名之外，与为`Point`类编写的代码相比没有任何变化。区别在于，一旦类被创建，`X`或`Y`的值就不能被修改。例如，以下代码将无法编译：

```
// 下面两行代码将无法编译
secondReadonlyPoint.X = 10;
secondReadonlyPoint.Y = 10;
```

##### 使用初始化语法调用自定义构造函数

前面的示例通过隐式调用类型的默认构造函数来初始化`Point`类型。

```
// 这里，默认构造函数被隐式调用。
Point finalPoint = new Point { X = 30, Y = 30 };
```



如果你想明确这一点，可以像下面这样显式调用默认构造函数：

```
// 此处显式调用了默认构造函数。
Point finalPoint = new Point() { X = 30, Y = 30 };
```

请注意，当你使用初始化语法构造类型时，可以调用该类定义的*任何*构造函数。你的 `Point` 类型当前定义了一个双参数构造函数来设置 (*x*, *y*) 位置。因此，下面的 `Point` 声明会导致 `X` 值为 100，`Y` 值为 100，尽管构造函数参数指定了值 10 和 16：

```
// 调用自定义构造函数。
Point pt = new Point(10, 16) { X = 100, Y = 100 };
```

###### 第 5 章 ■ 理解封装

鉴于 `Point` 类型的当前定义，在使用初始化语法的同时调用自定义构造函数并不是特别有用（而且有点冗长）。然而，如果你的 `Point` 类型提供了一个新的构造函数，允许调用者设置颜色（通过一个名为 `PointColor` 的自定义枚举），那么自定义构造函数和对象初始化语法的结合就变得清晰了。

向你的项目中添加一个名为 `PointColorEnum.cs` 的新类，并添加以下代码来创建一个颜色枚举：

```csharp
namespace ObjectInitializers;

enum PointColorEnum
{
    LightBlue,
    BloodRed,
    Gold
}
```

现在，按如下方式更新 `Point` 类：

```csharp
class Point
{
    public int X { get; set; }
    public int Y { get; set; }
    public PointColorEnum Color{ get; set; }

    public Point(int xVal, int yVal)
    {
        X = xVal;
        Y = yVal;
        Color = PointColorEnum.Gold;
    }

    public Point(PointColorEnum ptColor)
    {
        Color = ptColor;
    }

    public Point() : this(PointColorEnum.BloodRed){ }

    public void DisplayStats()
    {
        Console.WriteLine("[{0}, {1}]", X, Y);
        Console.WriteLine("Point is {0}", Color);
    }
}
```

有了这个新的构造函数，你现在可以像下面这样创建一个金色点（位于 90, 20）：

```
// 使用初始化语法调用一个更有趣的自定义构造函数。
Point goldPoint = new Point(PointColorEnum.Gold){ X = 90, Y = 20 };
goldPoint.DisplayStats();
```

###### 第 5 章 ■ 理解封装

##### 使用初始化语法初始化数据

正如本章前面简要提到的（并在第 [6](https://doi.org/10.1007/978-1-4842-7869-7_6) 章中详细讨论），"has-a" 关系允许你通过定义现有类的成员变量来组合新类。例如，假设你现在有一个 `Rectangle` 类，它使用 `Point` 类型来表示其左上角和右下角坐标。由于自动属性会将类变量的所有字段设置为 `null`，你将使用"传统"属性语法来实现这个新类。

```csharp
namespace ObjectInitializers;

class Rectangle
{
    private Point topLeft = new Point();
    private Point bottomRight = new Point();

    public Point TopLeft
    {
        get { return topLeft; }
        set { topLeft = value; }
    }

    public Point BottomRight
    {
        get { return bottomRight; }
        set { bottomRight = value; }
    }

    public void DisplayStats()
    {
        Console.WriteLine("[TopLeft: {0}, {1}, {2} BottomRight: {3}, {4}, {5}]",
            topLeft.X, topLeft.Y, topLeft.Color,
            bottomRight.X, bottomRight.Y, bottomRight.Color);
    }
}
```

使用对象初始化语法，你可以创建一个新的 `Rectangle` 变量并按如下方式设置内部的 `Point`：

```
// 创建并初始化一个 Rectangle。
Rectangle myRect = new Rectangle
{
    TopLeft = new Point { X = 10, Y = 10 },
    BottomRight = new Point { X = 200, Y = 200}
};
```

同样，对象初始化语法的好处在于它基本上减少了按键次数（假设没有合适的构造函数）。以下是创建类似 `Rectangle` 的传统方法：

```
// 老派方法。
Rectangle r = new Rectangle();
Point p1 = new Point();
p1.X = 10;
p1.Y = 10;
r.TopLeft = p1;
Point p2 = new Point();
p2.X = 200;
p2.Y = 200;
r.BottomRight = p2;
```

虽然你可能会觉得对象初始化语法需要一点时间来适应，但一旦你习惯了，




对代码感到`舒适`后，你会惊喜地发现，只需极少的麻烦和干扰，就能快速建立新对象的状态。

#### 使用常量和只读字段数据

有时你需要一个完全不允许更改的属性，也称为*不可变*属性，无论是从编译时开始，还是在构造过程中设置后都不能更改。我们已经探讨过仅初始化设置器的一个示例。现在我们将研究常量和只读字段。

##### 理解常量字段数据

C# 提供了 `const` 关键字来定义常量数据，这些数据在初始赋值后永远不能更改。正如你所猜测的，当你在应用程序中定义一组与给定类或结构逻辑相关的已知值时，这会非常有用。

假设你正在构建一个名为 `MyMathClass` 的工具类，该类需要定义一个圆周率 pi 的值（为简单起见，假设为 3.14）。首先创建一个名为 `ConstData` 的新控制台应用程序项目，并添加一个名为 `MyMathClass.cs` 的文件。考虑到你不希望允许其他开发人员在代码中更改此值，pi 可以用以下常量来建模：

```csharp
//MyMathClass.cs
namespace ConstData;

class MyMathClass
{
    public const double PI = 3.14;
}
```

将 `Program.cs` 文件中的代码更新为以下内容：

```csharp
using ConstData;

Console.WriteLine("***** 常量乐趣多 *****\n");
Console.WriteLine("PI 的值是：{0}", MyMathClass.PI);

// 错误！不能更改常量！
// MyMathClass.PI = 3.1444;

Console.ReadLine();
```

请注意，你使用类名前缀（即 `MyMathClass.PI`）来引用 `MyMathClass` 定义的常量数据。这是因为类的常量字段是隐式 *静态* 的。不过，在方法或属性的作用域内定义和访问局部常量变量也是允许的。示例如下：

```csharp
static void LocalConstStringVariable()
{
    // 可以直接访问局部常量数据点。
    const string fixedStr = "固定字符串数据";
    Console.WriteLine(fixedStr);

    // 错误！
    // fixedStr = "这行不通！";
}
```

无论你在何处定义常量数据，始终要记住的一点是：在定义常量时必须指定其初始值。如下代码所示，在类构造函数中为 pi 赋值会导致编译错误：

```csharp
class MyMathClass
{
    // 尝试在构造函数中设置 PI？
    public const double PI;

    public MyMathClass()
    {
        // 不可能——必须在声明时赋值。
        PI = 3.14;
    }
}
```

这种限制的原因在于常量数据的值必须在编译时已知。而构造函数（或任何其他方法）是在运行时调用的。

###### 常量内插字符串（C# 10.0 新增）

C# 10 引入了新特性：只要赋值语句中使用的所有组件也都是 `const` 字符串，`const` 字符串值就可以使用字符串内插。举一个简单的例子，将以下代码添加到顶级语句中：

```csharp
Console.WriteLine("=> 常量字符串内插：");
const string foo = "Foo";
const string bar = "Bar";
const string foobar = $"{foo}{bar}";
Console.WriteLine(foobar);
```

##### 理解只读字段

与常量数据密切相关的是*只读字段数据*（不要与只读属性混淆）。与常量类似，只读字段在初始赋值后不能更改，否则会出现编译时错误。然而，与常量不同的是，只读字段的值可以在运行时确定，因此可以在构造函数的作用域内合法赋值，但不能在其他地方赋值。

当你直到运行时才知道某个字段的值时（例如，可能需要读取外部文件来获取该值，但又希望确保该值在此之后不会更改），这会非常有用。

为了便于说明，假设对 `MyMathClass` 进行如下更新：




```csharp
class MyMathClass
{
    // 只读字段可以在构造函数中赋值，
    // 但不能在其他任何地方赋值。
    public readonly double PI;

    public MyMathClass()
    {
        PI = 3.14;
    }
}
```

同样，任何在构造函数作用域之外对标记为 `readonly` 的字段进行赋值的尝试都会导致编译器错误。

```csharp
class MyMathClass
{
    public readonly double PI;

    public MyMathClass()
    {
        PI = 3.14;
    }

    // 错误！
    public void ChangePI()
    { PI = 3.14444; }
}
```

#### 理解静态只读字段

与常量字段不同，只读字段并非隐式静态的。因此，如果你想在类级别公开 `PI`，必须显式使用 `static` 关键字。如果你在编译时就知道静态只读字段的值，其初始赋值方式与常量类似（不过在这种情况下，既然你是在声明时赋值，直接使用 `const` 关键字会更简单）。

```csharp
class MyMathClass
{
    public static readonly double PI = 3.14;
}
```

```csharp
//Program.cs
using ConstData;

Console.WriteLine("***** 玩转常量 *****");
Console.WriteLine("PI 的值是：{0}", MyMathClass.PI);
Console.ReadLine();
```

然而，如果静态只读字段的值直到运行时才能确定，则必须使用本章前面描述的静态构造函数。

```csharp
class MyMathClass
{
    public static readonly double PI;

    static MyMathClass()
    { PI = 3.14; }
}
```

#### 理解分部类

在处理类时，理解 C# 中 `partial` 关键字的作用非常重要。`partial` 关键字允许将单个类分割到多个代码文件中。当你从数据库搭建 Entity Framework Core 类时，生成的类都是作为分部类创建的。这样一来，你为扩充这些文件而编写的任何代码都不会被覆盖，前提是你的代码位于用 `partial` 关键字标记的独立类文件中。另一个原因是，你的类可能随着时间的推移变得难以管理，作为重构该类的中间步骤，你可以将其拆分为多个分部类。

在 C# 中，你可以将单个类分割到多个代码文件中，以便将样板代码与更实用（且更复杂）的成员隔离开来。为了说明分部类的用途，请在 Visual Studio 或 Visual Studio Code 中打开你之前在本章创建的 `EmployeeApp` 项目，然后打开 `Employee.cs` 文件进行编辑。回想一下，这个单一文件包含了该类的所有方面的代码。

```csharp
class Employee
{
    // 字段数据
    // 构造函数
    // 方法
    // 属性
}
```

使用分部类，你可以选择将（例如）属性、构造函数和字段数据移动到一个名为 `Employee.Core.cs` 的新文件中（文件名无关紧要）。第一步是在当前类定义中添加 `partial` 关键字，并剪切要放入新文件的代码。

```csharp
// Employee.cs
partial class Employee
{
    // 方法
    // 属性
}
```

接下来，假设你已在项目中插入了一个新的类文件，你可以通过简单的剪切粘贴操作将数据字段和属性移动到新文件中。此外，你*必须*在类定义的这一部分添加 `partial` 关键字。示例如下：

```csharp
// Employee.Core.cs
partial class Employee
{
    // 字段数据
    // 属性
}
```

> **注意：** 请记住，每个分部类都必须用 `partial` 关键字标记！

编译修改后的项目后，你应该看不到任何区别。分部类的整个概念仅在设计时实现。应用程序编译后，程序集中只有一个统一的类。定义分部类型时，唯一的要求是类型名称（本例中为 `Employee`）必须相同，并且定义在同一个 .NET Core 命名空间内。

回顾关于顶级语句的讨论，顶级语句中的任何方法都必须是一个



##### 局部函数

顶级语句隐式定义在部分 `Program` 类中，因此可以创建另一个部分 `Program` 类来容纳常规方法。

创建一个名为 `FunWithPartials` 的新控制台应用程序，并添加一个名为 `Program.Partial.cs` 的新类文件。将代码更新为以下内容：

```csharp
public partial class Program
{
    public static string SayHello() => return "Hello";
}
```

现在，你可以在 `Program.cs` 文件的顶级语句中调用该方法，如下所示：

```csharp
Console.WriteLine(SayHello());
```

使用哪种方法取决于个人偏好。

#### 记录（C# 9.0 新特性）

C# 9.0 中新增的*记录类型*是一种特殊的引用类型，它提供了使用值语义进行相等性比较的合成方法，并支持数据封装。记录类型可以使用不可变属性或标准属性创建。要开始体验记录，请创建一个名为 `FunWithRecords` 的新控制台应用程序。

考虑以下 `Car` 类，它根据本章前面的示例进行了修改：

```csharp
class Car
{
    public string Make { get; set; }
    public string Model { get; set; }
    public string Color { get; set; }
    public Car() {}
    public Car(string make, string model, string color)
    {
        Make = make;
        Model = model;
        Color = color;
    }
}
```

现在你应该很清楚，一旦创建了此类的实例，就可以在运行时更改任何属性。如果之前的 `Car` 类的属性需要是不可变的，你可以将其属性定义更改为使用仅初始化 setter，如下所示：

```csharp
public string Make { get; init; }
public string Model { get; init; }
public string Color { get; init; }
```

为了使用这个新类，以下代码创建了两个 `Car` 类的实例，一个通过对象初始化，另一个通过自定义构造函数。将 `Program.cs` 文件更新为以下内容：

```csharp
using FunWithRecords;

Console.WriteLine("Fun with Records!");

//使用对象初始化
Car myCar = new Car
{
    Make = "Honda",
    Model = "Pilot",
    Color = "Blue"
};
Console.WriteLine("我的车：");
DisplayCarStats(myCar);
Console.WriteLine();

//使用自定义构造函数
Car anotherMyCar = new Car("Honda", "Pilot", "Blue");
Console.WriteLine("我的车的另一个变量：");
DisplayCarStats(anotherMyCar);
Console.WriteLine();

//如果尝试更改属性，将引发编译错误
//myCar.Color = "Red";

Console.ReadLine();

static void DisplayCarStats(Car c)
{
    Console.WriteLine("汽车品牌：{0}", c.Make);
    Console.WriteLine("汽车型号：{0}", c.Model);
    Console.WriteLine("汽车颜色：{0}", c.Color);
}
```

正如预期，两种对象创建方法都有效，属性得以显示，并且尝试在构造后更改属性会引发编译错误。

##### 使用标准属性语法的不可变记录类型

使用标准属性语法创建不可变的 `Car` 记录类型，与创建具有不可变属性的类类似。要查看实际效果，请向项目添加一个名为 `CarRecord.cs` 的新文件，并添加以下代码：

```csharp
record CarRecord
{
    public string Make { get; init; }
    public string Model { get; init; }
    public string Color { get; init; }
    public CarRecord () {}
    public CarRecord (string make, string model, string color)
    {
        Make = make;
        Model = model;
        Color = color;
    }
}
```

> **注意：** 记录类型允许使用 `class` 关键字来帮助区分它们与记录结构，但该关键字是可选的。因此 `record class` 和 `record` 含义相同。

你可以通过在 `Program.cs` 中运行以下代码来确认其行为与具有仅初始化设置的 `Car` 类相同：

```csharp
using FunWithRecords;

Console.WriteLine("*************** 记录 *********************");

//使用对象初始化
CarRecord myCarRecord = new CarRecord
{
    Make = "Honda",
    Model = "Pilot",
    Color = "Blue"
};
Console.WriteLine("我的车：");
DisplayCarRecordStats(myCarRecord);
Console.WriteLine();

//使用自定义构造函数
CarRecord anotherMyCarRecord = new CarRecord("Honda", "Pilot", "Blue");
Console.WriteLine("我的车的另一个变量：");
Console.WriteLine(anotherMyCarRecord.ToString());
Console.WriteLine();
```



```csharp
//如果属性被修改，则编译错误
//myCarRecord.Color = "Red";
```

###### 第 5 章 ■ 理解封装

```csharp
Console.ReadLine();

static void DisplayCarStats(Car c)
{
    Console.WriteLine("汽车品牌: {0}", c.Make);
    Console.WriteLine("汽车型号: {0}", c.Model);
    Console.WriteLine("汽车颜色: {0}", c.Color);
}
```

虽然我们尚未涉及记录类型的相等性（下一节）或继承（下一章），但初次接触记录类型似乎并未带来太多好处。当前的 `Car` 示例包含了我们习以为常的所有样板代码。唯一的显著区别在于输出：记录类型的 `ToString()` 方法经过了优化，如下方示例输出所示：

```
*************** 记录类型 *********************
我的汽车：
CarRecord { Make = Honda, Model = Pilot, Color = Blue }
另一辆我的汽车变量：
CarRecord { Make = Honda, Model = Pilot, Color = Blue }
```

##### 使用位置语法的不可变记录类型

请考虑以下更新后（且大幅简化）的 `Car` 记录定义：

```csharp
record CarRecord(string Make, string Model, string Color);
```

这种被称为*位置记录类型*的语法，其构造函数定义了记录上的属性，并移除了所有其他样板代码。使用此语法时需注意三点：第一，不能使用紧凑定义语法对记录类型进行对象初始化；第二，必须按正确位置传入属性来构造记录；第三，构造函数中属性的大小写会直接映射到记录类型属性的大小写。

通过查看简化的 IL 列表，我们可以确认 `Car` 记录中的 `Make`、`Model` 和 `Color` 均为仅初始化属性。请注意，传入构造函数的每个参数都有对应的支持字段，且每个字段都带有 `private` 和 `initonly` 修饰符。

```csharp
.class private auto ansi beforefieldinit FunWithRecords.CarRecord
    extends [System.Runtime]System.Object
    implements class [System.Runtime]System.IEquatable`1<class FunWithRecords.CarRecord>
{
    .field private initonly string '<Make>k__BackingField'
    .field private initonly string '<Model>k__BackingField'
    .field private initonly string '<Color>k__BackingField'
    ...
}
```

使用位置语法时，记录类型会提供一个与记录声明中位置参数相匹配的主构造函数。

###### 解构可变记录类型

使用位置参数的记录类型还会提供一个 `Deconstruct()` 方法，该方法为声明中的每个位置参数提供一个 `out` 参数。以下代码使用提供的构造函数创建新记录，然后将属性解构为单独的变量：

```csharp
CarRecord myCarRecord = new CarRecord("Honda", "Pilot", "Blue");
myCarRecord.Deconstruct(out string make, out string model, out string color);
Console.WriteLine($"品牌: {make} 型号: {model} 颜色: {color}");
```

请注意，虽然记录上的公共属性与声明的大小写一致，但 `Deconstruct()` 方法中的 `out` 变量只需匹配参数的*位置*。即使更改 `Deconstruct()` 方法中变量的名称，仍会按顺序返回 `Make`、`Model` 和 `Color`：

```csharp
myCarRecord.Deconstruct(out string a, out string b, out string c);
Console.WriteLine($"品牌: {a} 型号: {b} 颜色: {c}");
```

解构记录时也可以使用元组语法。请注意以下对示例的补充：

```csharp
var (make2, model2, color2) = myCarRecord;
Console.WriteLine($"品牌: {make2} 型号: {model2} 颜色: {color2}");
```

##### 可变记录类型

C# 还支持通过使用标准（非仅初始化）setter 来创建可变记录类型。以下是一个示例：

```csharp
record CarRecord
{
    public string Make { get; set; }
    public string Model { get; set; }
    public string Color { get; set; }

    public CarRecord() {}

    public CarRecord(string make, string model, string color)
    {
        Make = make;
        Model = model;
        Color = color;
    }
}
```



##### 记录类型与值相等性

虽然支持这种语法，但记录类型旨在用于不可变数据模型。

###### 记录类型的值相等性

在 `Car` 类示例中，两个 `Car` 实例是用相同的数据创建的。人们*可能*会认为这两个类是相等的，如下面的代码行所测试的那样：

```
Console.WriteLine($"两辆车相同吗？ {myCar.Equals(anotherMyCar)}");
```

然而，它们并不相等。回想一下，记录类型是一种专门的类类型，而类是*引用类型*。要使两个引用类型相等，它们必须指向内存中的同一个对象。作为进一步测试，检查两个 `Car` 对象是否指向同一个对象：

```
Console.WriteLine($"两辆车是同一引用吗？ {ReferenceEquals(myCar, anotherMyCar)}");
```

再次运行程序会产生以下（简化的）结果：

```
两辆车相同吗？ False
两个 CarRecord 相同吗？ False
```

记录类型的行为则不同。记录类型隐式重写了 `Equals`、`==` 和 `!=`，如果两个记录类型持有相同的值并且是同一类型，则它们被视为相等，就像实例是值类型一样。考虑以下代码及其结果：

```
Console.WriteLine($"两个 CarRecord 相同吗？ {myCarRecord.Equals(anotherMyCarRecord)}");
Console.WriteLine($"两个 CarRecord 是同一引用吗？ {ReferenceEquals(myCarRecord, anotherMyCarRecord)}");
Console.WriteLine($"两个 CarRecord 相同吗？ {myCarRecord == anotherMyCarRecord}");
Console.WriteLine($"两个 CarRecord 不相同吗？ {myCarRecord != anotherMyCarRecord}");
```

```
/*************** 记录 *********************/
我的车：
CarRecord { Make = Honda, Model = Pilot, Color = Blue }
我的车的另一个变量：
CarRecord { Make = Honda, Model = Pilot, Color = Blue }
两个 CarRecord 相同吗？ True
两个 CarRecord 是同一引用吗？ false
两个 CarRecord 相同吗？ True
两个 CarRecord 不相同吗？ False
```

请注意，即使变量指向内存中的两个不同变量，它们也被视为相等。

##### 使用 `with` 表达式复制记录类型

对于记录类型，将记录类型实例赋值给一个新变量会创建一个指向同一引用的指针，这与类的行为相同。以下代码演示了这一点：

```
CarRecord carRecordCopy = anotherMyCarRecord;
Console.WriteLine("CarRecord 复制结果");
Console.WriteLine($"两个 CarRecord 相同吗？ {carRecordCopy.Equals(anotherMyCarRecord)}");
Console.WriteLine($"两个 CarRecord 是同一引用吗？ {ReferenceEquals(carRecordCopy, anotherMyCarRecord)}");
```

执行时，两个测试都返回 `true`，证明它们在值和引用上都是相同的。

要创建一个记录的真实副本，并修改一个或多个属性（称为*非破坏性变更*），C# 9.0 引入了 `with` 表达式。在 `with` 构造中，任何需要更新的属性都用其新值指定，而未列出的属性则进行浅复制。请查看以下示例：

```
CarRecord ourOtherCar = myCarRecord with {Model = "Odyssey"};
Console.WriteLine("我复制的车：");
Console.WriteLine(ourOtherCar.ToString());
Console.WriteLine("使用 with 表达式复制 CarRecord 的结果");
Console.WriteLine($"两个 CarRecord 相同吗？ {ourOtherCar.Equals(myCarRecord)}");
Console.WriteLine($"两个 CarRecord 是同一引用吗？ {ReferenceEquals(ourOtherCar, myCarRecord)}");
```

该代码创建了一个 `CarRecord` 类型的新实例，复制了 `myCarRecord` 实例的 `Make` 和 `Color` 值，并将 `Model` 设置为字符串 `Odyssey`。此代码的结果如下所示：

```
/*************** 记录 *********************/
我复制的车：
CarRecord { Make = Honda, Model = Odyssey, Color = Blue }
使用 with 表达式复制 CarRecord 的结果
两个 CarRecord 相同吗？ False
两个 CarRecord 是同一引用吗？ False
```

使用 `with` 表达式，你可以轻松地将复杂的记录类型转换为具有更新属性值的新记录类型实例。

#### 记录结构体（C# 10.0 新特性）

C# 10.0 中的新特性，*记录结构体*是记录类型的值类型等价物。记录结构体也可以使用位置参数或标准属性语法，并提供值相等性、非破坏性变更和内置的显示格式。要开始尝试记录，请创建一个名为 `FunWithRecordStructs` 的新控制台应用程序。记录结构体和记录之间的一个主要区别是，记录结构体默认是可变的。要使记录结构体不可变，必须添加 `readonly` 修饰符。

##### 可变记录结构体

要创建一个记录结构体，让我们重新审视我们的老朋友 `Point` 结构体。以下展示了如何创建两种不同的记录结构体类型，一种使用位置语法，另一种使用标准属性：

```
public record struct Point(double X, double Y, double Z);

public record struct PointWithPropertySyntax()
{
    public double X { get; set; } = default;
    public double Y { get; set; } = default;
    public double Z { get; set; } = default;

    public PointWithPropertySyntax(double x, double y, double z) : this()
    {
        X = x;
        Y = y;
        Z = z;
    }
};
```

以下代码演示了两种记录结构体类型的可变性以及改进的 `ToString()` 方法：

```
Console.WriteLine("***** 有趣的记录结构体 *****");
var rs = new Point(2, 4, 6);
Console.WriteLine(rs.ToString());
rs.X = 8;
Console.WriteLine(rs.ToString());

var rs2 = new PointWithPropertySyntax(2, 4, 6);
Console.WriteLine(rs2.ToString());
rs2.X = 8;
Console.WriteLine(rs2.ToString());
```

##### 不可变记录结构体

可以通过添加 `readonly` 关键字使前面的两个记录结构体示例变为不可变：

```
public readonly record struct ReadOnlyPoint(double X, double Y, double Z);

public readonly record struct ReadOnlyPointWithPropertySyntax()
{
    public double X { get; init; } = default;
    public double Y { get; init; } = default;
    public double Z { get; init; } = default;

    public ReadOnlyPointWithPropertySyntax(double x, double y, double z) : this()
    {
        X = x;
        Y = y;
        Z = z;
    }
};
```

你可以通过以下代码确认它们现在是不可变的（由编译器强制执行）：

```
var rors = new ReadOnlyPoint(2, 4, 6);
//编译器错误：
//rors.X = 8;

var rors2 = new ReadOnlyPointWithPropertySyntax(2, 4, 6);
//编译器错误：
//rors2.X = 8;
```

值相等性和使用 `with` 表达式进行复制的工作方式与记录类型相同。

##### 解构记录结构体

与记录类型一样，使用位置语法的记录结构体也提供了一个 `Deconstruct()` 方法。其行为与可变和不可变记录结构体相同。以下代码使用提供的构造函数创建一个新记录，然后将属性解构为单独的变量：

```
Console.WriteLine("解构：");
var (x1, y1, z1) = rs;
Console.WriteLine($"X: {x1} Y: {y1} Z: {z1}");

var (x2, y2, z2) = rors;
Console.WriteLine($"X: {x2} Y: {y2} Z: {z2}");

rs.Deconstruct(out double x3, out double y3, out double z3);
Console.WriteLine($"X: {x3} Y: {y3} Z: {z3}");

rors.Deconstruct(out double x4, out double y4, out double z4);
Console.WriteLine($"X: {x4} Y: {y4} Z: {z4}");
```

#### 总结

本章的目的是向你介绍 C# 类类型以及新的 C# 9.0 记录类型的作用。正如你所见，类可以采用任意数量的*构造函数*，使对象用户能够在创建时建立对象的状态。本章还阐述了几种类设计技术（以及相关关键字）。`this` 关键字可用于获取对当前对象的访问。`static` 关键字



`const`关键字、`readonly`修饰符和仅初始化设置器允许你定义一个在初始赋值或对象构造后永远不会改变的数据点。记录类型是一种特殊的类，默认情况下是不可变的，并且在将一个记录类型与同一记录类型的另一个实例进行比较时，其行为类似于值类型。记录结构体是默认情况下可变的，并提供与记录类型相同的相等性和非破坏性变异能力。

本章的大部分内容深入探讨了面向对象编程的第一个支柱：封装。你学习了 C#的访问修饰符、类型属性的作用、对象初始化语法和分部类。

掌握了这些知识后，你现在可以进入下一章，在那里你将学习使用继承和多态来构建一系列相关的类。

### 第六章 理解继承和多态

第五章探讨了面向对象编程的第一个支柱：封装。当时，你学习了如何使用构造函数和各种成员（字段、属性、方法、常量和只读字段）构建一个定义良好的单一类类型。本章将重点介绍面向对象编程的剩余两个支柱：继承和多态。

首先，你将学习如何使用*继承*来构建一系列相关的类。你将看到，这种代码复用形式允许你在父类中定义通用功能，这些功能可以由子类利用，也可能被修改。在此过程中，你将学习如何使用虚成员和抽象成员在类层次结构中建立*多态接口*，以及显式转换的作用。

本章最后将探讨.NET 基类库中终极父类的作用：`System.Object`。

#### 理解继承的基本机制

回顾第五章，继承是面向对象编程中促进代码复用的一个方面。具体来说，代码复用有两种形式：继承（“is-a”关系）和包含/委托模型（“has-a”关系）。让我们从研究“is-a”关系的经典继承模型开始本章。

当你在类之间建立“is-a”关系时，你正在构建两个或多个类类型之间的依赖关系。经典继承的基本思想是，可以使用现有的类作为起点来创建新类。从一个简单的例子开始，创建一个名为`BasicInheritance`的新控制台应用程序项目。现在假设你设计了一个名为`Car`的类，它模拟了汽车的一些基本细节。

```csharp
namespace BasicInheritance;

// 一个简单的基类。
class Car
{
    public readonly int MaxSpeed;
    private int _currSpeed;

    public Car(int max)
    {
        MaxSpeed = max;
    }

    public Car()
    {
        MaxSpeed = 55;
    }

    public int Speed
    {
        get { return _currSpeed; }
        set
        {
            _currSpeed = value;
            if (_currSpeed > MaxSpeed)
            {
                _currSpeed = MaxSpeed;
            }
        }
    }
}
```

注意，`Car`类使用封装服务，通过一个名为`Speed`的公共属性来控制对私有字段`currSpeed`的访问。此时，你可以像下面这样使用你的`Car`类型：

```csharp
using BasicInheritance;

Console.WriteLine("***** Basic Inheritance *****\n");

// 创建一个 Car 对象，设置最大速度和当前速度。
Car myCar = new Car(80) {Speed = 50};

// 打印当前速度。
Console.WriteLine("My car is going {0} MPH", myCar.Speed);

Console.ReadLine();
```

##### 指定现有类的父类



现在假设您想要构建一个名为`MiniVan`的新类。与基本的`Car`类类似，您希望定义`MiniVan`类来支持最大速度、当前速度的数据，以及一个名为`Speed`的属性，以便对象用户可以修改对象的状态。显然，`Car`和`MiniVan`类是相关的；事实上，可以说`MiniVan`是`Car`的一种类型（“is-a”关系）。“is-a”关系（正式术语称为*经典继承*）允许您构建新的类定义，以扩展现有类的功能。

作为新类基础的现有类被称为*基类*、*超类*或*父类*。基类的作用是定义所有公共数据和成员，供扩展它的类使用。

扩展类正式称为*派生类*或*子类*。在 C#中，您可以在类定义中使用冒号运算符来建立类之间的“is-a”关系。假设您已经编写了以下新的`MiniVan`类：

```
namespace BasicInheritance;

// MiniVan "is-a" Car.

class MiniVan : Car

{

}
```

目前，这个新类尚未定义任何成员。那么，通过将`MiniVan`从`Car`基类扩展，您获得了什么？简单来说，`MiniVan`对象现在可以访问父类中定义的每个公共成员。

> **注意**：尽管构造函数通常被定义为公共的，但派生类永远不会继承父类的构造函数。构造函数仅用于构造它们所定义的类，尽管派生类可以通过构造函数链式调用来调用它们。这一点将在稍后介绍。

鉴于这两个类类型之间的关系，您现在可以像这样使用`MiniVan`类：

```
Console.WriteLine("***** Basic Inheritance *****\n");

// Now make a MiniVan object.

MiniVan myVan = new MiniVan {Speed = 10};

Console.WriteLine("My van is going {0} MPH", myVan.Speed);

Console.ReadLine();
```

再次注意，尽管您没有向`MiniVan`类添加任何成员，但您可以直接访问父类的公共`Speed`属性，从而实现了代码复用。这比创建一个与`Car`具有相同成员（如`Speed`属性）的`MiniVan`类要好得多。如果您在这两个类之间重复代码，那么您将需要维护两套代码，这无疑是在浪费您的时间。

始终记住，继承保留了封装性；因此，以下代码会导致编译器错误，因为私有成员永远无法通过对象引用访问：

```
Console.WriteLine("***** Basic Inheritance *****\n");

...

// Make a MiniVan object.

MiniVan myVan = new MiniVan();

myVan.Speed = 10;

Console.WriteLine("My van is going {0} MPH", myVan.Speed);

// Error! Can't access private members!

myVan._currSpeed = 55;

Console.ReadLine();
```

与此相关，如果`MiniVan`定义了自己的成员集，它仍然无法访问`Car`基类的任何私有成员。请记住，私有成员只能由定义它的类访问。例如，`MiniVan`中的以下方法会导致编译器错误：

```
// MiniVan derives from Car.

class MiniVan : Car

{

    public void TestMethod()

    {

        // OK! Can access public members

        // of a parent within a derived type.

        Speed = 10;

        // Error! Cannot access private

        // members of parent within a derived type.

        _currSpeed = 10;

    }

}
```

##### 关于多个基类

谈到基类，重要的是要记住，C#要求一个给定的类只能有*一个*直接基类。不可能创建一个直接派生自两个或多个基类的类类型（这种技术在非托管 C++中受支持，被称为*多重继承*，或简称为*MI*）。如果您尝试创建一个指定两个直接父类的类，如下面的代码所示，您将收到编译器错误：


```csharp
// 非法！C# 不允许
// 类进行多重继承！
class WontWork
    : BaseClassOne, BaseClassTwo
{ }
```

正如你将在第 8 章中看到的，.NET Core 平台允许一个给定的类或结构实现任意数量的独立接口。通过这种方式，C# 类型可以展现多种行为，同时避免多重继承带来的复杂性。利用这一技术，你可以构建复杂的接口层次结构来模拟复杂的行为（再次参见第 8 章）。

#### 使用 `sealed` 关键字

C# 提供了另一个关键字 `sealed`，用于阻止继承的发生。当你将一个类标记为 `sealed` 时，编译器将不允许你从此类型派生。例如，假设你已决定进一步扩展 `MiniVan` 类是没有意义的。

```csharp
// MiniVan 类不能被扩展！
sealed class MiniVan : Car
{
}
```

如果你（或你的队友）试图从此类派生，将会收到编译时错误。

```csharp
// 错误！不能扩展
// 标记为 sealed 关键字的类！
class DeluxeMiniVan
    : MiniVan
{
}
```

大多数情况下，在设计工具类时，将类密封是最合理的。例如，`System` 命名空间定义了多个密封类，如 `String` 类。因此，就像 `MiniVan` 一样，如果你试图构建一个扩展 `System.String` 的新类，将会收到编译时错误。

```csharp
// 另一个错误！不能扩展
// 标记为 sealed 的类！
class MyString
    : String
{
}
```

> **注意** 在第 4 章中，你了解到 C# 结构始终是隐式密封的（见表 4-3）。因此，你永远不能从一个结构派生另一个结构，不能从结构派生类，也不能从类派生结构。

结构只能用于建模独立的、原子的、用户定义的数据类型。如果你想利用“is-a”关系，则必须使用类。

正如你所料，关于继承还有许多细节，你将在本章剩余部分逐渐了解。现在，只需记住冒号运算符允许你建立基类/派生类关系，而 `sealed` 关键字则阻止后续继承的发生。

#### 重温 Visual Studio 类图

在第 2 章中，我简要提到 Visual Studio 允许你在设计时以可视化方式建立基类/派生类关系。要利用 IDE 的这一功能，第一步是将新的类图文件添加到当前项目中。为此，请访问 **项目 ➤ 添加新项** 菜单选项，并单击 **类图** 图标（在图 6-1 中，我将文件从 `ClassDiagram1.cd` 重命名为 `Cars.cd`）。

***图 6-1.** 插入新的类图*

单击 **添加** 按钮后，你将看到一个空白的设计器界面。要将类型添加到类设计器中，只需将每个文件从 **解决方案资源管理器** 窗口拖放到界面上。另外请记住，如果你从可视化设计器中删除某个项（只需选中它并按 **Delete** 键），这不会破坏相关的源代码，而只是将该项从设计器界面中移除。图 6-2 显示了当前的类层次结构。

***图 6-2.** Visual Studio 的可视化类设计器*

除了显示当前应用程序中类型之间的关系外，回顾第 2 章的内容，你还可以使用 **类设计器** 工具箱和 **类详细信息** 窗口创建新类型并填充其成员。

如果你希望在本书剩余部分使用这些可视化工具，请随意使用。然而，


始终确保分析生成的代码，以便你能够扎实理解这些工具为你做了什么。

###### 第 6 章 ■ 理解继承与多态

#### 理解 OOP 的第二大支柱：继承的细节

现在你已经了解了继承的基本语法，让我们创建一个更复杂的示例，并深入了解构建类层次结构的众多细节。为此，你将重用你在第[5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)中设计的`Employee`类。首先，创建一个名为`Employees`的新 C#控制台应用程序项目。

接下来，将你在第[5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)的`EmployeeApp`示例中创建的`Employee.cs`、`Employee.Core.cs`和`EmployeePayTypeEnum.cs`文件复制到`Employees`项目中。

> **注意**：在.NET Core 之前，需要在`.csproj`文件中引用这些文件才能在 C#项目中使用它们。使用.NET Core 时，当前目录结构中的所有文件都会自动包含在你的项目中。只需将这两个文件从另一个项目复制到当前项目目录中，就足以将它们包含在你的项目中。

在开始构建一些派生类之前，你需要处理两个细节。由于原始的`Employee`类是在名为`EmployeeApp`的项目中创建的，因此该类被包装在了一个同名的.NET Core 命名空间中。第[16 章](https://doi.org/10.1007/978-1-4842-7869-7_16)将详细讨论命名空间；但为了简单起见，请将当前命名空间（在所有三个文件位置中）重命名为`Employees`，以匹配你的新项目名称。

```csharp
// 确保在两个 C#文件中都更改命名空间名称！
namespace Employees;

partial class Employee
{...}
```

> **注意**：如果你在第[5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)中对`Employee`类进行更改时移除了默认构造函数，请确保将其重新添加到类中。

第二个细节是移除第[5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)示例中`Employee`类不同迭代版本中的任何注释代码。

> **注意**：作为完整性检查，通过在命令提示符（在你的项目目录中）中输入`dotnet run`或如果你使用 Visual Studio 则按`Ctrl+F5`来编译并运行你的新项目。此时程序不会执行任何操作；但这将确保你没有编译错误。

你的目标是创建一个类族，用于模拟公司中各种类型的员工。假设你想利用`Employee`类的功能来创建两个新类（`SalesPerson`和`Manager`）。新的`SalesPerson`类“是一个”（is-a）`Employee`（`Manager`也是如此）。请记住，在经典继承模型下，基类（如`Employee`）用于定义所有子类共有的通用特征。子类（如`SalesPerson`和`Manager`）扩展了这种通用功能，同时添加了更具体的功能。

对于你的示例，你将假设`Manager`类通过记录股票期权的数量来扩展`Employee`，而`SalesPerson`类则维护已完成的销售数量。插入一个新的类文件（`Manager.cs`），该文件使用以下自动属性定义`Manager`类：

```csharp
namespace Employees;

// 经理需要知道他们的股票期权数量。
class Manager : Employee
{
    public int StockOptions { get; set; }
}
```

接下来，添加另一个新的类文件（`SalesPerson.cs`），该文件使用一个合适的自动属性定义`SalesPerson`类。

```csharp
namespace Employees;

// 销售人员需要知道他们的销售数量。
class SalesPerson : Employee
{
    public int SalesNumber { get; set; }
}
```

现在你已经建立了“是一个”（is-a）关系，`SalesPerson`和`Manager`自动继承了`Employee`基类的所有公共成员。为了说明这一点，请按如下方式更新你的顶级语句：

```csharp
using Employees;

// 创建一个子类对象并访问基类功能。
```



```csharp
Console.WriteLine("***** 员工类层次结构 *****\n");

SalesPerson fred = new SalesPerson
{
    Age = 31, Name = "Fred", SalesNumber = 50
};
```

##### 使用 `base` 关键字调用基类构造函数

目前，`SalesPerson` 和 `Manager` 只能使用“免费”的默认构造函数创建（参见第 5 章）。考虑到这一点，假设你已向 `Manager` 类型添加了一个新的七参数构造函数，其调用方式如下：

```csharp
// 假设 Manager 有一个与此签名匹配的构造函数：
// (string fullName, int age, int empId,
//  float currPay, string ssn, int numbOfOpts)
Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
```

如果查看参数列表，可以清楚地看到，这些参数中的大部分应存储在由 `Employee` 基类定义的成员变量中。为此，你可以在 `Manager` 类上按如下方式实现此自定义构造函数：

```csharp
public Manager(string fullName, int age, int empId,
    float currPay, string ssn, int numbOfOpts)
{
    // 此属性由 Manager 类定义。
    StockOptions = numbOfOpts;

    // 使用父类的继承属性分配传入参数。
    Id = empId;
    Age = age;
    Name = fullName;
    Pay = currPay;
    PayType = EmployeePayTypeEnum.Salaried;

    // 哎呀！如果 SSN 属性是只读的，这将是一个编译器错误！
    SocialSecurityNumber = ssn;
}
```

这种方法的首要问题是，如果你将任何属性定义为只读（例如 `SocialSecurityNumber` 属性），则无法将传入的字符串参数分配给此字段，如该自定义构造函数的最后一条代码语句所示。

第二个问题是，你间接创建了一个效率相当低下的构造函数，因为在 C# 中，除非另有说明，否则在执行派生构造函数的逻辑之前，会自动调用基类的默认构造函数。在此之后，当前实现会访问 `Employee` 基类的众多公共属性来建立其状态。因此，在创建 `Manager` 对象的过程中，你实际上进行了八次命中（六次继承属性访问和两次构造函数调用）！

为了帮助优化派生类的创建，你最好实现子类构造函数以显式调用适当的自定义基类构造函数，而不是默认构造函数。通过这种方式，你能够减少对继承的初始化成员的调用次数（从而节省处理时间）。首先，确保你的 `Employee` 父类具有以下六参数构造函数：

```csharp
// 添加到 Employee 基类。
public Employee(string name, int age, int id, float pay, string empSsn, EmployeePayTypeEnum payType)
{
    Name = name;
    Id = id;
    Age = age;
    Pay = pay;
    SocialSecurityNumber = empSsn;
    PayType = payType;
}
```

现在，让我们改造 `Manager` 类型的自定义构造函数，使用 `base` 关键字调用此构造函数。

```csharp
public Manager(string fullName, int age, int empId, float currPay, string ssn, int numbOfOpts)
    : base(fullName, age, empId, currPay, ssn, EmployeePayTypeEnum.Salaried)
{
    // 此属性由 Manager 类定义。
    StockOptions = numbOfOpts;
}
```

在这里，`base` 关键字挂在构造函数签名上（很像第 5 章讨论的使用 `this` 关键字在单个类上链接构造函数的语法），它始终表示派生构造函数正在将数据传递给直接父构造函数。在这种情况下，你显式调用了由 `Employee` 定义的六参数构造函数，并在创建子类时节省了不必要的调用。此外，你为 `Manager` 类添加了一个特定行为，即支付类型始终设置为 `Salaried`。自定义的 `SalesPerson` 构造函数看起来几乎相同，只是支付类型设置为 `Commission`。

```csharp
// 作为一般规则，所有子类都应显式调用适当的基类构造函数。
public SalesPerson(string fullName, int age, int empId,
    float currPay, string ssn, int numbOfSales)
    : base(fullName, age, empId, currPay, ssn, EmployeePayTypeEnum.Commission)
{
    // 这属于我们！
    SalesNumber = numbOfSales;
}
```

> **注意：** 每当子类想要访问由父类定义的公共或受保护成员时，都可以使用 `base` 关键字。此关键字的使用不限于构造函数逻辑。在本章后面讨论多态性时，你将看到以这种方式使用 `base` 的示例。

最后，请记住，一旦你向类定义添加了自定义构造函数，默认构造函数就会被静默移除。因此，请务必为 `SalesPerson` 和 `Manager` 类型重新定义默认构造函数。示例如下：

```csharp
// 在 Manager 类中也添加回默认构造函数。
public SalesPerson() {}
```

##### 保守家族秘密：`protected` 关键字

正如你所知，公共项可以直接从任何地方访问，而私有项只能由定义它们的类访问。回顾第 5 章，C# 借鉴了许多其他现代面向对象语言的做法，并提供了一个额外的关键字来定义成员可访问性：`protected`。

当基类定义受保护的数据或受保护的成员时，它建立了一组可由任何后代直接访问的项。如果你希望允许 `SalesPerson` 和 `Manager` 子类直接访问由 `Employee` 定义的数据字段，你可以按如下方式更新原始的 `Employee` 类定义（在 `EmployeeCore.cs` 文件中）：

```csharp
// 受保护的状态数据。
partial class Employee
{
    // 派生类现在可以直接访问此信息。
    protected string EmpName;
    protected int EmpId;
    protected float CurrPay;
    protected int EmpAge;
    protected string EmpSsn;
    protected EmployeePayTypeEnum EmpPayType;
    // ...
}
```

> **注意：** 约定是受保护成员使用 Pascal 命名法（`EmpName`）而不是下划线驼峰命名法（`_empName`）。这不是语言的要求，而是一种常见的代码风格。如果你决定像我在这里所做的那样更新名称，请确保重命名属性中的所有后备方法，以匹配 Pascal 命名法的受保护属性。

在基类中定义受保护成员的好处是，派生类型不再需要间接使用公共方法或属性来访问数据。当然，可能的缺点是，当派生类型可以直接访问其父类的内部数据时，可能会意外绕过公共属性中存在的现有业务规则。当你定义受保护成员时，你是在父类和子类之间建立一定程度的信任，因为编译器不会捕获任何违反类型业务规则的行为。

最后，要理解的是，对于对象用户而言，受保护的数据被视为私有数据（因为用户“在家族之外”）。因此，以下代码是非法的：

```csharp
// 错误！无法从客户端代码访问受保护的数据。
Employee emp = new Employee();
emp.empName = "Fred";
```

> **注意：** 尽管受保护的字段数据可能会破坏封装，但定义受保护的方法是非常安全（且有用）的。在构建类层次结构时，通常定义一组仅供派生类型使用且不打算供外部世界使用的方法。

##### 添加 `sealed` 类



##### 理解继承与多态

回顾一下，*密封*（`sealed`）类不能被其他类继承。如前所述，这种技术最常用于设计工具类。然而，在构建类层次结构时，您可能会发现继承链中的某个分支应该被“封顶”，因为进一步扩展该分支没有意义。例如，假设您已在程序中添加了另一个类（`PtSalesPerson`），它扩展了现有的`SalesPerson`类型。图 6-3 显示了当前的更新。

![图 6-3](img/index-310_1.png)

**图 6-3.** `PtSalesPerson`类

`PtSalesPerson`类当然代表兼职销售人员。为了便于讨论，假设您希望确保没有其他开发人员能够从`PtSalesPerson`创建子类。要防止其他人扩展类，请使用`sealed`关键字。

```csharp
namespace Employees;

sealed class PtSalesPerson : SalesPerson
{
    public PtSalesPerson(string fullName, int age, int empId,
        float currPay, string ssn, int numbOfSales)
        : base(fullName, age, empId, currPay, ssn, numbOfSales)
    {
    }

    // Assume other members here...
}
```

#### 理解记录类型的继承（C# 9.0 新特性）

新的 C# 9.0 记录类型也支持继承。为了探索这一点，请将您的工作暂停在`Employees`项目中，并创建一个名为`RecordInheritance`的新控制台应用程序。

##### 具有标准属性的记录类型的继承

添加两个新文件，分别命名为`Car.cs`和`MiniVan.cs`，并将以下记录定义代码添加到各自的文件中：

```csharp
// Car.cs
namespace RecordInheritance;

// Car record type
public record Car
{
    public string Make { get; init; }
    public string Model { get; init; }
    public string Color { get; init; }

    public Car(string make, string model, string color)
    {
        Make = make;
        Model = model;
        Color = color;
    }
}
```

```csharp
// MiniVan.cs
namespace RecordInheritance;

// MiniVan record type
public sealed record MiniVan : Car
{
    public int Seating { get; init; }

    public MiniVan(string make, string model, string color, int seating) :
        base(make, model, color)
    {
        Seating = seating;
    }
}
```

请注意，这些使用记录类型的示例与之前使用类的示例之间没有太大区别。记录类型上的`sealed`访问修饰符可防止其他记录类型从密封的记录类型派生。尽管在列出的示例中未使用，但属性和方法上的`protected`访问修饰符的行为与类继承相同。您还会发现本章剩余的主题适用于继承的记录类型。这是因为记录类型只是类的一种特殊类型（详见第 5 章）。

记录类型还包括到其基类的隐式转换，如下代码所示：

```csharp
using RecordInheritance;

Console.WriteLine("Record type inheritance!");

Car c = new Car("Honda", "Pilot", "Blue");
MiniVan m = new MiniVan("Honda", "Pilot", "Blue", 10);

Console.WriteLine($"Checking MiniVan is-a Car:{m is Car}");
```

正如所料，检查`m is Car`的输出返回`true`，如下输出所示：

```
Record type inheritance!
Checking minvan is-a car:True
```

需要注意的是，尽管记录类型是专门的类，但您不能在类和记录之间进行交叉继承。明确地说，类不能继承自记录类型，记录类型也不能继承自类。请考虑以下代码，并注意最后两个示例无法编译：

```csharp
namespace RecordInheritance;

public class TestClass { }
public record TestRecord { }

// Classes cannot inherit records
// public class Test2 : TestRecord { }

// Records types cannot inherit from classes
// public record Test2 : TestClass { }
```

##### 具有位置参数的记录类型的继承



###### 位置记录类型的继承

继承同样适用于位置记录类型。派生记录会声明基记录中所有参数的位置参数。派生记录不会隐藏这些参数，而是直接使用基记录中的参数。派生记录仅创建并初始化基记录中不存在的属性。

要查看实际效果，请在项目中创建一个名为 `PositionalRecordTypes.cs` 的新文件。将以下代码添加到文件中：

```csharp
namespace RecordInheritance;

public record PositionalCar (string Make, string Model, string Color);

public record PositionalMiniVan (string Make, string Model, string Color, int seating)
    : PositionalCar(Make, Model, Color);

public record MotorCycle(string Make, string Model);

public record Scooter(string Make, string Model) : MotorCycle(Make,Model);

public record FancyScooter(string Make, string Model, string FancyColor)
    : Scooter(Make, Model);
```

添加以下代码来验证你已经知道的事实：位置记录类型的工作方式与记录类型完全相同：

```csharp
PositionalCar pc = new PositionalCar("Honda", "Pilot", "Blue");
PositionalMiniVan pm = new PositionalMiniVan("Honda", "Pilot", "Blue", 10);
Console.WriteLine($"Checking PositionalMiniVan is-a PositionalCar:{pm is PositionalCar}");
```

##### 继承记录类型的非破坏性变更

使用 `with` 表达式创建新的记录类型实例时，生成的记录类型与操作数的运行时类型相同。请看以下示例：

```csharp
MotorCycle mc = new FancyScooter("Harley", "Lowrider","Gold");
Console.WriteLine($"mc is a FancyScooter: {mc is FancyScooter}");

MotorCycle mc2 = mc with { Make = "Harley", Model = "Lowrider" };
Console.WriteLine($"mc2 is a FancyScooter: {mc2 is FancyScooter}");
```

在这两个示例中，实例的运行时类型都是 `FancyScooter`，而不是 `MotorCycle`：

```
Record type inheritance!
mc is a FancyScooter: True
mc2 is a FancyScooter: True
```

##### 继承记录类型的相等性

回顾第 [5](https://doi.org/10.1007/978-1-4842-7869-7_5) 章，记录类型使用值语义来确定相等性。关于记录类型还有一个额外细节：记录的*类型*也是相等性判断的一部分。请考虑前面提到的 `MotorCycle` 和 `Scooter` 类型：

```csharp
public record MotorCycle(string Make, string Model);
public record Scooter(string Make, string Model) : MotorCycle(Make,Model);
```

暂且忽略继承类通常会扩展基类这一事实，这些简单示例定义了两个具有相同属性的不同记录类型。当创建属性值相同的实例时，由于类型不同，它们无法通过相等性测试。以下面的代码和结果为例：

```csharp
MotorCycle mc3 = new MotorCycle("Harley","Lowrider");
Scooter sc = new Scooter("Harley", "Lowrider");
Console.WriteLine($"MotorCycle and Scooter are equal: {Equals(mc3,sc)}");
```

```
Record type inheritance!
MotorCycle and Scooter are equal: False
```

两者不相等的原因是，记录类型的相等性检查使用的是*运行时*类型，而不是*声明*类型。以下示例进一步说明了这一点：

```csharp
MotorCycle mc3 = new MotorCycle("Harley","Lowrider");
MotorCycle scMotorCycle = new Scooter("Harley", "Lowrider");
Console.WriteLine($"MotorCycle and Scooter Motorcycle are equal: {Equals(mc3,scMotorCycle)}");
```

请注意，`mc3` 和 `scMotorCycle` 变量都被声明为 `MotorCycle` 记录类型。尽管如此，这两个类型并不相等，因为它们的运行时类型不同：

```
Record type inheritance!
MotorCycle and Scooter Motorcycle are equal: False
```

##### 继承记录类型的解构器行为

派生记录的 `Deconstruct()` 方法会返回声明时（编译时）类型的所有位置属性的值。在第一个示例中，`FancyColor` 属性不会被解构，因为编译时类型是 `MotorCycle`：


```csharp
MotorCycle mc = new FancyScooter("Harley", "Lowrider","Gold");

var (make1, model1) = mc; // 不会解构 FancyColor

var (make2, model2, fancyColor2) = (FancyScooter)mc;
```

然而，如果将变量强制转换为派生类型，则会解构派生类型的所有位置属性，如下所示：

```csharp
MotorCycle mc = new FancyScooter("Harley", "Lowrider","Gold");

var (make2, model2, fancyColor2) = (FancyScooter)mc;
```

#### 包容/委托编程

回顾一下，代码复用有两种形式。你刚刚探索了经典的"is-a"关系。在探讨 OOP 的第三大支柱（多态）之前，让我们先看看"has-a"关系（也称为*包容/委托模型*或*聚合*）。回到 Employees 项目，创建一个名为 `BenefitPackage.cs` 的新文件，并添加以下代码来模拟员工福利包：

```csharp
namespace Employees;

// 这个新类型将作为一个被包容的类。
class BenefitPackage
{
    // 假设我们还有其他成员代表
    // 牙科/健康福利等。
    public double ComputePayDeduction()
    {
        return 125.0;
    }
}
```

显然，在 `BenefitPackage` 类和员工类型之间建立"is-a"关系会显得很奇怪。（员工"是"一个 `BenefitPackage`？我不这么认为。）然而，两者之间建立某种关系应该是显而易见的。简而言之，你想要表达每个员工"拥有"一个 `BenefitPackage` 的概念。为此，你可以按如下方式更新 `Employee` 类定义：

```csharp
// 员工现在拥有福利。
partial class Employee
{
    // 包含一个 BenefitPackage 对象。
    protected BenefitPackage EmpBenefits = new BenefitPackage();
    ...
}
```

至此，你已经成功包容了另一个对象。然而，将包容对象的功能暴露给外部世界需要委托。*委托*简单来说就是在包容类中添加公共成员，这些成员使用被包容对象的功能。

例如，你可以更新 `Employee` 类，通过自定义属性暴露被包容的 `empBenefits` 对象，并通过一个名为 `GetBenefitCost()` 的新方法在内部使用其功能。

```csharp
partial class Employee
{
    // 包含一个 BenefitPackage 对象。
    protected BenefitPackage EmpBenefits = new BenefitPackage();

    // 暴露对象的某些福利行为。
    public double GetBenefitCost()
        => EmpBenefits.ComputePayDeduction();

    // 通过自定义属性暴露对象。
    public BenefitPackage Benefits
    {
        get { return EmpBenefits; }
        set { EmpBenefits = value; }
    }
}
```

在以下更新后的代码中，请注意如何与 `Employee` 类型定义的内部 `BenefitsPackage` 类型进行交互：

```csharp
Console.WriteLine("***** 员工类层次结构 *****\n");
...
Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
double cost = chucky.GetBenefitCost();
Console.WriteLine($"福利成本: {cost}");
Console.ReadLine();
```

#### 理解嵌套类型定义

第 5 章简要提到了嵌套类型的概念，这是你刚刚探讨的"has-a"关系的一种变体。在 C#（以及其他 .NET 语言）中，可以在类或结构的作用域内直接定义类型（枚举、类、接口、结构或委托）。当你这样做时，嵌套（或"内部"）类型被视为嵌套（或"外部"）类的成员，并且在运行时看来，可以像任何其他成员（字段、属性、方法和事件）一样被操作。嵌套类型的语法相当直接。

```csharp
public class OuterClass
{
    // 公共嵌套类型可以被任何人使用。
    public class PublicInnerClass {}

    // 私有嵌套类型只能被包容类的成员使用。
    private class PrivateInnerClass {}
}
```

虽然语法相当清晰，但理解为什么要这样做可能并不显而易见。为了理解这种技术，请思考嵌套类型的以下特性：

- 嵌套类型允许你完全控制内部类型的访问级别，因为它们可以被声明为私有的（回想一下，非嵌套类不能使用 `private` 关键字声明）。
- 因为嵌套类型是包容类的成员，它可以访问包容类的私有成员。
- 通常，嵌套类型仅作为外部类的辅助工具，不打算供外部世界使用。

当一个类型嵌套了另一个类类型时，它可以创建该类型的成员变量，就像对待任何数据点一样。然而，如果你想从包容类型外部使用嵌套类型，必须通过嵌套类型的作用域来限定它。考虑以下代码：

```csharp
// 创建并使用公共内部类。没问题！
OuterClass.PublicInnerClass inner;
inner = new OuterClass.PublicInnerClass();

// 编译器错误！无法访问私有类。
OuterClass.PrivateInnerClass inner2;
inner2 = new OuterClass.PrivateInnerClass();
```

要在员工示例中使用这个概念，假设你现在将 `BenefitPackage` 直接嵌套在 `Employee` 类类型中。

```csharp
partial class Employee
{
    public class BenefitPackage
    {
        // 假设我们还有其他成员代表
        // 牙科/健康福利等。
        public double ComputePayDeduction()
        {
            return 125.0;
        }
    }
    ...
}
```

嵌套过程可以根据需要达到任意"深度"。例如，假设你想创建一个名为 `BenefitPackageLevel` 的枚举，用于记录员工可能选择的各种福利级别。为了在编程上强制 `Employee`、`BenefitPackage` 和 `BenefitPackageLevel` 之间的紧密联系，你可以按如下方式嵌套枚举：

```csharp
// Employee 嵌套 BenefitPackage。
public partial class Employee
{
    // BenefitPackage 嵌套 BenefitPackageLevel。
    public class BenefitPackage
    {
        public enum BenefitPackageLevel
        {
            Standard, Gold, Platinum
        }

        public double ComputePayDeduction()
        {
            return 125.0;
        }
    }
    ...
}
```

由于嵌套关系，请注意你如何使用这个枚举：

```csharp
...
// 定义我的福利级别。
Employee.BenefitPackage.BenefitPackageLevel myBenefitLevel =
    Employee.BenefitPackage.BenefitPackageLevel.Platinum;
```

太棒了！至此，你已经接触了许多关键字（和概念），这些关键字允许你通过经典继承、包容和嵌套类型来构建相关类型的层次结构。如果细节现在还不完全清晰，别担心。在本书的剩余部分，你将构建许多额外的层次结构。接下来，让我们探讨 OOP 的最后一个支柱：多态。

#### 理解 OOP 的第三大支柱：C# 的多态支持

回顾一下，`Employee` 基类定义了一个名为 `GiveBonus()` 的方法，最初实现如下（在更新为使用属性模式之前）：

```csharp
public partial class Employee
{
    public void GiveBonus(float amount) => _currPay += amount;
    ...
}
```

由于这个方法是用 `public` 关键字定义的，你现在可以给销售人员和经理（以及兼职销售人员）发放奖金。

```csharp
Console.WriteLine("***** 员工类层次结构 *****\n");

// 给每个员工发奖金？
Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
chucky.GiveBonus(300);
chucky.DisplayStats();
Console.WriteLine();

SalesPerson fran = new SalesPerson("Fran", 43, 93, 3000, "932-32-3232", 31);
fran.GiveBonus(200);
fran.DisplayStats();
Console.ReadLine();
```

当前设计的问题在于，公开继承的 `GiveBonus()` 方法操作


##### 使用 `virtual` 和 `override` 关键字

多态性提供了一种方式，让子类通过*方法重写*这一过程来定义基类中某个方法的自有版本。要改造你当前的设计，你需要理解 `virtual` 和 `override` 关键字的含义。如果基类希望定义一个*可能被*（但不一定被）子类重写的方法，它必须使用 `virtual` 关键字来标记该方法。

```
partial class Employee
{
    // 此方法现在可以被派生类“重写”。
    public virtual void GiveBonus(float amount)
    {
        Pay += amount;
    }
    ...
}
```

**注意** 使用 `virtual` 关键字标记的方法（毫不意外地）被称为*虚方法*。

当子类想要改变某个虚方法的实现细节时，它使用 `override` 关键字来实现。例如，`SalesPerson` 和 `Manager` 可以如下重写 `GiveBonus()`（假设 `PTSalesPerson` 不会重写 `GiveBonus()`，因此直接继承 `SalesPerson` 定义的版本）：

```
//SalesPerson.cs
namespace Employees;

class SalesPerson : Employee
{
    ...
    // 销售人员的奖金受销售数量影响。
    public override void GiveBonus(float amount)
    {
        int salesBonus = 0;
        if (SalesNumber >= 0 && SalesNumber <= 100)
        {
            salesBonus = 10;
        }
        else
        {
            if (SalesNumber >= 101 && SalesNumber <= 200)
            {
                salesBonus = 15;
            }
            else
            {
                salesBonus = 20;
            }
        }
        base.GiveBonus(amount * salesBonus);
    }
}
```

```
//Manager.cs
namespace Employees;

class Manager : Employee
{
    ...
    public override void GiveBonus(float amount)
    {
        base.GiveBonus(amount);
        Random r = new Random();
        StockOptions += r.Next(500);
    }
}
```

请注意，每个重写的方法都可以自由地使用 `base` 关键字来利用默认行为。这样一来，你无需完全重新实现 `GiveBonus()` 背后的逻辑，而是可以重用（并可能扩展）父类的默认行为。

同时假设 `Employee` 类当前的 `DisplayStats()` 方法已被声明为虚方法。

```
public virtual void DisplayStats()
{
    Console.WriteLine("Name: {0}", Name);
    Console.WriteLine("Id: {0}", Id);
    Console.WriteLine("Age: {0}", Age);
    Console.WriteLine("Pay: {0}", Pay);
    Console.WriteLine("SSN: {0}", SocialSecurityNumber);
}
```

通过这样做，每个子类都可以重写此方法，以显示销售数量（针对销售人员）和当前股票期权（针对经理）。例如，考虑 `Manager` 版本的 `DisplayStats()` 方法（`SalesPerson` 类会以类似方式实现 `DisplayStats()` 来显示销售数量）。

```
//Manager.cs
public override void DisplayStats()
{
    base.DisplayStats();
    Console.WriteLine("Number of Stock Options: {0}", StockOptions);
}
```

```
//SalesPerson.cs
public override void DisplayStats()
{
    base.DisplayStats();
    Console.WriteLine("Number of Sales: {0}", SalesNumber);
}
```

现在，每个子类都可以自行解释这些虚方法的意义，每个对象实例都表现得像一个更独立的实体。

```
Console.WriteLine("***** The Employee Class Hierarchy *****\n");

// 更好的奖金系统！
Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
chucky.GiveBonus(300);
chucky.DisplayStats();
Console.WriteLine();

SalesPerson fran = new SalesPerson("Fran", 43, 93, 3000, "932-32-3232", 31);
fran.GiveBonus(200);
fran.DisplayStats();
Console.ReadLine();
```

以下输出展示了到目前为止应用程序的一次可能测试运行结果：

```
***** The Employee Class Hierarchy *****

Name: Chucky
ID: 92
Age: 50
Pay: 100300
SSN: 333-23-2322
Number of Stock Options: 9337

Name: Fran
ID: 93
Age: 43
Pay: 5000
```



###### SSN: 932-32-3232

###### 销售数量：31

###### 第 6 章：理解继承与多态

##### 使用 Visual Studio/Visual Studio Code 重写虚拟成员

你可能已经注意到，在重写成员时，你必须记住每个参数的类型——更不用说方法名和参数传递约定（`ref`、`out` 和 `params`）了。

Visual Studio 和 Visual Studio Code 都有一个有用的功能，可以在重写虚拟成员时使用。如果你在类类型的作用域内键入 `override` 关键字（然后按空格键），IntelliSense 会自动显示父类中定义的所有可重写成员的列表，不包括已经重写的方法。

当你选择一个成员并按 Enter 键时，IDE 会自动为你填充方法存根。请注意，你还会收到一条调用父类虚拟成员版本的代码语句（如果不需要，可以自由删除此行）。例如，如果你在重写 `DisplayStats()` 方法时使用此技术，你可能会看到以下自动生成的代码：

```
public override void DisplayStats()
{
    base.DisplayStats();
}
```

##### 密封虚拟成员（更新至 10.0）

回顾一下，`sealed` 关键字可以应用于类类型，以防止其他类型通过继承扩展其行为。你可能还记得，我们密封了 `PtSalesPerson`，因为我们认为其他开发者进一步扩展这条继承线是没有意义的。

与此相关的是，有时你可能不想密封整个类，而只是希望防止派生类型重写特定的虚拟方法。例如，假设你不希望兼职销售人员获得自定义奖金。为了防止 `PTSalesPerson` 类重写虚拟的 `GiveBonus()` 方法，你可以在 `SalesPerson` 类中有效地密封此方法，如下所示：

```
// SalesPerson 已经密封了 GiveBonus() 方法！
class SalesPerson : Employee
{
    ...
    public override sealed void GiveBonus(float amount)
    {
        ...
    }
}
```

在这里，`SalesPerson` 确实重写了 `Employee` 类中定义的虚拟 `GiveBonus()` 方法；但是，它明确将其标记为 `sealed`。因此，如果你尝试在 `PtSalesPerson` 类中重写此方法，你将收到编译时错误，如下代码所示：

```
sealed class PTSalesPerson : SalesPerson
{
    ...
    // 编译器错误！无法在 PTSalesPerson 类中重写此方法，
    // 因为它已被密封。
    public override void GiveBonus(float amount)
    {
    }
}
```

C# 10 中的新特性是，记录的 `ToString()` 方法可以被密封，从而阻止编译器为任何派生记录类型合成 `ToString()` 方法。回到第 5 章的 `CarRecord`，注意密封的 `ToString()` 方法：

```
public record CarRecord
{
    public string Make { get; init; }
    public string Model { get; init; }
    public string Color { get; init; }
    public CarRecord() {}
    public CarRecord(string make, string model, string color)
    {
        Make = make;
        Model = model;
        Color = color;
    }
    public sealed override string ToString() => $"这是一辆 {Color} 色的 {Make} {Model}";
}
```

##### 理解抽象类

目前，`Employee` 基类被设计为其后代提供各种数据成员，并提供两个可能被给定后代重写的虚拟方法（`GiveBonus()` 和 `DisplayStats()`）。虽然这很好，但当前设计有一个相当奇怪的副产品；你可以直接创建 `Employee` 基类的实例。

```
// 这到底意味着什么？
Employee X = new Employee();
```

在这个例子中，`Employee` 基类的唯一真正目的是为所有子类定义公共成员。很可能，你并不希望任何人直接创建这个类的实例，原因是 `Employee` 类型本身是一个过于通用的概念。例如，如果我走到你面前说“我是一名员工”，我敢打赌你的第一个问题会是“你是哪种*类型的*员工？你是顾问、培训师、行政助理、文字编辑还是白宫助理？”

鉴于许多基类往往是相当模糊的实体，对于这个例子来说，一个更好的设计是阻止在代码中直接创建新的 `Employee` 对象的能力。在 C# 中，你可以通过在类定义中使用 `abstract` 关键字来以编程方式强制执行此操作，从而创建一个*抽象基类*。

```
// 将 Employee 类更新为抽象类
// 以防止直接实例化。
abstract partial class Employee
{
    ...
}
```

这样，如果你现在尝试创建 `Employee` 类的实例，将会收到编译时错误。

```
// 错误！无法创建抽象类的实例！
Employee X = new Employee();
```

乍一看，定义一个不能直接创建实例的类似乎很奇怪。然而，请记住，基类（无论是抽象的还是非抽象的）非常有用，因为它们包含了派生类型的所有公共数据和功能。使用这种抽象形式，你能够对“员工”这个概念进行建模，这是完全合理的；它只是一个非具体的实体。还要理解，虽然你不能*直接*创建抽象类的实例，但在创建派生类时，它仍然会在内存中组装。因此，抽象类定义任意数量的构造函数是完全合理的（也是常见的），这些构造函数在分配派生类时会被*间接*调用。

至此，你已经构建了一个相当有趣的员工层次结构。在本章后面检查 C# 转换规则时，你将为此应用程序添加更多功能。在此之前，图 6-4 说明了当前设计的核心。

***图 6-4.** 员工层次结构*

##### 理解多态接口

当一个类被定义为抽象基类（通过 `abstract` 关键字）时，它可以定义任意数量的*抽象成员*。当你想要定义一个*不*提供默认实现但*必须*由每个派生类处理的成员时，可以使用抽象成员。通过这样做，你在每个后代上强制实施了一个*多态接口*，让它们负责处理为你的抽象方法提供细节的任务。

简而言之，抽象基类的多态接口仅指其虚拟方法和抽象方法的集合。这比乍看起来要有趣得多，因为 OOP 的这一特性允许你构建易于扩展和灵活的软件应用程序。为了说明这一点，你将实现（并稍作修改）在第 5 章 OOP 支柱概述中简要讨论的形状层次结构。首先，创建一个名为 `Shapes` 的新 C# 控制台应用程序项目。

在图 6-5 中，请注意 `Hexagon` 和 `Circle` 类型都扩展了 `Shape` 基类。像任何基类一样，`Shape` 定义了许多对所有后代通用的成员（在本例中为 `PetName` 属性和 `Draw()` 方法）。

***图 6-5.** 形状层次结构*




与员工层级结构类似，你应该能意识到，你不希望允许对象用户直接创建`Shape`实例，因为它是一个过于抽象的概念。同样，为了防止直接创建`Shape`类型，你可以将其定义为抽象类。此外，鉴于你希望派生类型对`Draw()`方法做出独特的响应，我们将其标记为`virtual`并定义一个默认实现。

请注意，构造函数被标记为`protected`，因此只能从派生类中调用。

```csharp
// The abstract base class of the hierarchy.

namespace Shapes;

abstract class Shape
{
    protected Shape(string name = "NoName")
    {
        PetName = name;
    }

    public string PetName { get; set; }

    // A single virtual method.
    public virtual void Draw()
    {
        Console.WriteLine("Inside Shape.Draw()");
    }
}
```

请注意，虚拟`Draw()`方法提供了一个默认实现，该实现仅打印一条消息，告知你正在调用`Shape`基类中的`Draw()`方法。现在回想一下，当一个方法被标记为`virtual`关键字时，该方法提供了一个所有派生类型自动继承的默认实现。如果子类选择这样做，它*可以*重写该方法，但并非*必须*。鉴于此，请考虑以下`Circle`和`Hexagon`类型的实现：

```csharp
//Circle.cs
namespace Shapes;

// Circle DOES NOT override Draw().
class Circle : Shape
{
    public Circle() {}
    public Circle(string name) : base(name){}
}

//Hexagon.cs
namespace Shapes;

// Hexagon DOES override Draw().
class Hexagon : Shape
{
    public Hexagon() {}
    public Hexagon(string name) : base(name){}
    public override void Draw()
    {
        Console.WriteLine("Drawing {0} the Hexagon", PetName);
    }
}
```

抽象方法的有用性在你再次记住子类*从不要求*重写虚拟方法（如`Circle`的情况）时变得一目了然。因此，如果你创建了`Hexagon`和`Circle`类型的实例，你会发现`Hexagon`知道如何正确地“绘制”自身，或者至少向控制台打印一条适当的消息。然而，`Circle`则有些困惑。

```csharp
using Shapes;

Console.WriteLine("***** Fun with Polymorphism *****\n");

Hexagon hex = new Hexagon("Beth");
hex.Draw();

Circle cir = new Circle("Cindy");
// Calls base class implementation!
cir.Draw();

Console.ReadLine();
```

现在考虑上述代码的以下输出：

```
***** Fun with Polymorphism *****
Drawing Beth the Hexagon
Inside Shape.Draw()
```

显然，对于当前的层级结构来说，这不是一个明智的设计。为了强制每个子类重写`Draw()`方法，你可以将`Draw()`定义为`Shape`类的抽象方法，这一定义意味着你根本不提供任何默认实现。要在 C#中将方法标记为抽象，请使用`abstract`关键字。请注意，抽象成员不提供任何实现。

```csharp
abstract class Shape
{
    // Force all child classes to define how to be rendered.
    public abstract void Draw();
    ...
}
```

> **注意** 抽象方法只能在抽象类中定义。如果你尝试在其他地方定义，将会收到编译器错误。

标记为`abstract`的方法是纯协议。它们仅定义名称、返回类型（如果有）和参数集（如果需要）。在这里，抽象类`Shape`告知派生类型：“我有一个名为`Draw()`的方法，它不接受任何参数且不返回任何内容。如果你从我的派生，请自行处理细节。”

鉴于此，你现在有义务在`Circle`类中重写`Draw()`方法。如果你不这样做，`Circle`也将被视为一个不可创建的抽象类型，并且必须用`abstract`关键字修饰（在这个例子中显然没有用处）。以下是代码更新：

```csharp
// If we did not implement the abstract Draw() method, Circle would also be
// considered abstract, and would have to be marked abstract!
class Circle : Shape
{
    public Circle() {}
    ...
}
```


```csharp
public Circle(string name) : base(name) {}

public override void Draw()
{
    Console.WriteLine("Drawing {0} the Circle", PetName);
}
```

简而言之，你现在可以假设任何派生自 `Shape` 的类确实拥有 `Draw()` 方法的独特版本。为了全面说明多态性的原理，请考虑以下代码：

```csharp
Console.WriteLine("***** Fun with Polymorphism *****\n");

// 创建一个与 Shape 兼容的对象数组。
Shape[] myShapes = {new Hexagon(), new Circle(), new Hexagon("Mick"),
    new Circle("Beth"), new Hexagon("Linda")};

// 遍历每个对象并通过多态接口进行交互。
foreach (Shape s in myShapes)
{
    s.Draw();
}

Console.ReadLine();
```

以下是修改后代码的输出：

```
***** Fun with Polymorphism *****
Drawing NoName the Hexagon
Drawing NoName the Circle
Drawing Mick the Hexagon
Drawing Beth the Circle
Drawing Linda the Hexagon
```

这段代码完美展示了多态性。虽然无法*直接*创建抽象基类（`Shape`）的实例，但你可以通过抽象基类变量自由存储任何子类的引用。因此，当你创建 `Shape` 数组时，该数组可以容纳任何派生自 `Shape` 基类的对象（如果尝试将不兼容 `Shape` 的对象放入数组，则会收到编译器错误）。

由于 `myShapes` 数组中的所有项确实派生自 `Shape`，因此你知道它们都支持相同的“多态接口”（更通俗地说，它们都有 `Draw()` 方法）。当你遍历 `Shape` 引用数组时，底层类型是在运行时确定的。此时，内存中会调用正确的 `Draw()` 方法版本。

这种技术也使得安全扩展当前层次结构变得简单。例如，假设你从抽象基类 `Shape` 派生出更多类（如 `Triangle`、`Square` 等）。由于多态接口的存在，`foreach` 循环中的代码完全无需修改，因为编译器强制要求只有与 `Shape` 兼容的类型才能放入 `myShapes` 数组。

##### 理解成员隐藏

C# 提供了一种与方法重写逻辑相反的功能，称为*隐藏*。正式来说，如果派生类定义的成员与基类中定义的成员完全相同，则派生类隐藏了父类的版本。在实际开发中，当你（或你的团队）从并非自己创建的类（例如购买第三方软件包时）派生子类时，这种情况发生的可能性最大。

为了便于说明，假设你从同事（或同学）那里收到一个名为 `ThreeDCircle` 的类，该类定义了一个名为 `Draw()` 且不带参数的方法。

```csharp
namespace Shapes;

class ThreeDCircle
{
    public void Draw()
    {
        Console.WriteLine("Drawing a 3D Circle");
    }
}
```

你认为 `ThreeDCircle` “是一个” `Circle`，因此你从现有的 `Circle` 类型派生。

```csharp
class ThreeDCircle : Circle
{
    public void Draw()
    {
        Console.WriteLine("Drawing a 3D Circle");
    }
}
```

重新编译后，你发现以下警告：

```
'ThreeDCircle.Draw()' 隐藏了继承的成员 'Circle.Draw()'。要使当前成员覆盖该实现，请添加 override 关键字。否则请添加 new 关键字。
```

问题在于你有一个派生类（`ThreeDCircle`），其中包含一个与继承方法完全相同的方法。要解决此问题，你有几个选项。你可以简单地使用 `override` 关键字更新子类的 `Draw()` 版本（如编译器所建议）。通过这种方法，`ThreeDCircle` 类型能够根据需要扩展父类的默认行为。然而，如果你无法访问定义基类的代码（同样，这在许多第三方库中很常见），你将无法将 `Draw()` 方法修改为虚拟成员，因为你无法访问代码文件！


##### 理解继承与多态

作为另一种选择，你可以将 `new` 关键字添加到派生类型（本例中为 `ThreeDCircle`）有问题的 `Draw()` 成员上。这样做可以明确声明：派生类型的实现是有意设计为有效忽略父类版本的（再次强调，在现实世界中，如果外部软件与当前软件发生冲突，这会很有帮助）。

```
// 此类继承自 Circle 并隐藏了继承的 Draw() 方法。
class ThreeDCircle : Circle
{
    // 隐藏上方所有的 Draw() 实现。
    public new void Draw()
    {
        Console.WriteLine("绘制一个 3D 圆形");
    }
}
```

你也可以将 `new` 关键字应用于从基类继承的任何成员类型（字段、常量、静态成员或属性）。再举一个例子，假设 `ThreeDCircle` 想要隐藏继承的 `PetName` 属性。

```
class ThreeDCircle : Circle
{
    // 隐藏上方的 PetName 属性。
    public new string PetName { get; set; }

    // 隐藏上方所有的 Draw() 实现。
    public new void Draw()
    {
        Console.WriteLine("绘制一个 3D 圆形");
    }
}
```

最后，请注意，仍然可以通过显式强制转换来触发被隐藏成员的基类实现，如下一节所述。以下代码展示了一个示例：

```
...
// 这将调用 ThreeDCircle 的 Draw() 方法。
ThreeDCircle o = new ThreeDCircle();
o.Draw();

// 这将调用父类的 Draw() 方法！
((Circle)o).Draw();

Console.ReadLine();
```

#### 理解基类/派生类强制转换规则

既然你已经能够构建一系列相关的类类型，现在需要学习类*强制转换操作*的规则。为此，让我们回到本章前面创建的员工层次结构，并在 `Program.cs` 文件中添加一些新方法（如果你在跟着操作，请打开 `Employees` 项目）。正如本章后面所述，系统中的最终基类是 `System.Object`。因此，所有东西“是一个”`Object`，并且可以这样对待。基于此，将任何类型的实例存储在 `object` 变量中都是合法的。

```
static void CastingExamples()
{
    // Manager "是一个" System.Object，因此我们可以
    // 将 Manager 引用存储在 object 变量中，这完全没问题。
    object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
}
```

在 `Employees` 项目中，`Managers`、`SalesPerson` 和 `PtSalesPerson` 类型都继承自 `Employee`，因此你可以将这些对象中的任何一个存储在有效的基类引用中。因此，以下语句也是合法的：

```
static void CastingExamples()
{
    // Manager "是一个" System.Object，因此我们可以
    // 将 Manager 引用存储在 object 变量中，这完全没问题。
    object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);

    // Manager "也是一个" Employee。
    Employee moonUnit = new Manager("MoonUnit Zappa", 2, 3001, 20000, "101-11-1321", 1);

    // PtSalesPerson "是一个" SalesPerson。
    SalesPerson jill = new PtSalesPerson("Jill", 834, 3002, 100000, "111-12-1119", 90);
}
```

类类型之间强制转换的第一条法则是：当两个类通过“是一个”关系相关联时，将派生对象存储在基类引用中始终是安全的。正式地，这被称为*隐式强制转换*，因为根据继承法则，“它就能正常工作”。这带来了一些强大的编程结构。例如，假设你在当前的 `Program.cs` 文件中定义了一个新方法。

```
static void GivePromotion(Employee emp)
{
    // 加薪...
    // 在公司车库分配新停车位...
    Console.WriteLine("{0} 获得了晋升！", emp.Name);
}
```

由于此方法接受一个 `Employee` 类型的参数，鉴于“是一个”关系，你可以有效地将任何 `Employee` 类的后代直接传递给此方法。

```
static void CastingExamples()
{
    // Manager "是一个" System.Object，因此我们可以
    // 将 Manager 引用存储在 object 变量中，这完全没问题。
    object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);

    // Manager "也是一个" Employee。
    ...
}
```



```csharp
Employee moonUnit = new Manager("MoonUnit Zappa", 2, 3001, 20000, "101-11-1321", 1); 
GivePromotion(moonUnit);

// PTSalesPerson "是一种" SalesPerson。
SalesPerson jill = new PtSalesPerson("Jill", 834, 3002, 100000, "111-12-1119", 90); 
GivePromotion(jill);
```

###### 第 6 章 ■ 理解继承与多态

上述代码之所以能编译通过，是因为存在从基类类型（`Employee`）到派生类型的隐式转换。但是，如果你想晋升 Frank Zappa（当前存储在一个通用的 `System.Object` 引用中）呢？如果你直接将 `frank` 对象传入该方法，将会遇到如下编译器错误：

```csharp
object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
// 错误！
GivePromotion(frank);
```

问题在于，你试图传入的变量并未声明为 `Employee` 类型，而是更通用的 `System.Object` 类型。由于 `object` 在继承链中的位置高于 `Employee`，编译器为了尽可能保证代码的类型安全，不允许进行隐式转换。

尽管你可以推断出该 `object` 引用在内存中指向的是一个与 `Employee` 兼容的类，但编译器无法做到这一点，因为这在运行时才能确定。你可以通过执行*显式转换*来满足编译器的要求。这是类型转换的第二条法则：在这种情况下，你可以使用 C# 的强制转换运算符进行显式向下转换。执行显式转换时需遵循的基本模板如下所示：

`(ClassIWantToCastTo)referenceIHave`

因此，要将 `object` 变量传入 `GivePromotion()` 方法，你可以编写如下代码：

```csharp
// 正确！
GivePromotion((Manager)frank);
```

##### 使用 C# 的 `as` 关键字

请注意，显式转换是在*运行时*（而非编译时）进行求值的。为了便于讨论，假设你的 `Employees` 项目中包含了本章前面创建的 `Hexagon` 类副本。为简单起见，你可以将以下类添加到当前项目中：

```csharp
namespace Shapes;

class Hexagon
{
    public void Draw()
    {
        Console.WriteLine("正在绘制一个六边形！");
    }
}
```

尽管将 `Employee` 对象强制转换为形状对象毫无意义，但如下代码却可以编译通过而不会报错：

```csharp
// 哎呀！你不能将 frank 转换为 Hexagon，但这段代码编译通过了！
object frank = new Manager();
Hexagon hex = (Hexagon)frank;
```

然而，你会遇到一个运行时错误，或者更正式地说，一个*运行时异常*。第 [7](https://doi.org/10.1007/978-1-4842-7869-7_7) 章将详细讲解结构化异常处理；不过，这里值得指出的是，在执行显式转换时，你可以使用 `try` 和 `catch` 关键字来捕获无效转换的可能性（同样，详见第 [7](https://doi.org/10.1007/978-1-4842-7869-7_7) 章）。

```csharp
// 捕获可能的无效转换。
object frank = new Manager();
Hexagon hex;

try
{
    hex = (Hexagon)frank;
}
catch (InvalidCastException ex)
{
    Console.WriteLine(ex.Message);
}
```

显然，这是一个刻意构造的例子；在实际情况下，你绝不会费心在这两种类型之间进行转换。但是，假设你有一个 `System.Object` 类型的数组，其中只有少数元素包含与 `Employee` 兼容的对象。在这种情况下，你希望首先判断数组中的某个元素是否兼容，如果兼容，再执行转换。

C# 提供了 `as` 关键字，用于在运行时快速判断给定类型是否与另一个类型兼容。使用 `as` 关键字时，你可以通过检查返回值是否为 `null` 来判断兼容性。请看以下示例：

```csharp
// 使用 "as" 测试兼容性。
object[] things = new object[4];
things[0] = new Hexagon();
things[1] = false;
things[2] = new Manager();
things[3] = "最后一个元素";

foreach (object item in things)
{
    Hexagon h = item as Hexagon;
    if (h == null)
    {
        Console.WriteLine("该元素不是六边形");
    }
    else
    {
        h.Draw();
    }
}
```

在这里，你遍历对象数组中的每个元素，逐一检查它们是否与 `Hexagon` 类型兼容。



###### Hexagon 类

`Hexagon` 类。如果（且仅当！）你找到一个与 `Hexagon` 兼容的对象，就调用 `Draw()` 方法。

否则，只需报告这些项不兼容。

###### 第 6 章：理解继承与多态

##### 使用 C# `is` 关键字（更新至 7.0、9.0）

除了 `as` 关键字，C# 语言还提供了 `is` 关键字来判断两个项是否兼容。然而，与 `as` 关键字不同，如果类型不兼容，`is` 关键字返回 `false`，而不是 `null` 引用。目前，`GivePromotion()` 方法被设计为接受任何可能派生自 `Employee` 的类型。请考虑以下更新，它现在会检查传入的究竟是哪种“员工类型”：

```csharp
static void GivePromotion(Employee emp)
{
    Console.WriteLine("{0} was promoted!", emp.Name);
    if (emp is SalesPerson)
    {
        Console.WriteLine("{0} made {1} sale(s)!", emp.Name, ((SalesPerson)emp).SalesNumber);
        Console.WriteLine();
    }
    else if (emp is Manager)
    {
        Console.WriteLine("{0} had {1} stock options...", emp.Name, ((Manager)emp).StockOptions);
        Console.WriteLine();
    }
}
```

在这里，你正在执行运行时检查，以确定传入的基类引用在内存中实际指向什么。在确定你接收到的是 `SalesPerson` 还是 `Manager` 类型后，你可以执行显式转换以访问该类的专用成员。另请注意，你不需要将转换操作包装在 `try/catch` 结构中，因为根据你的条件检查，你知道如果进入任一 `if` 作用域，转换是安全的。

C# 7.0 中的新特性：如果转换成功，`is` 关键字还可以将转换后的类型赋值给一个变量。这通过防止“双重转换”问题来简化前面的方法。在前面的示例中，第一次转换是在检查类型是否匹配时进行的，如果匹配，则必须再次转换变量。请考虑对前面方法的以下更新：

```csharp
static void GivePromotion(Employee emp)
{
    Console.WriteLine("{0} was promoted!", emp.Name);
    //检查是否为 SalesPerson，如果是，则赋值给变量 s
    if (emp is SalesPerson s)
    {
        Console.WriteLine("{0} made {1} sale(s)!", s.Name, s.SalesNumber);
        Console.WriteLine();
    }
    //检查是否为 Manager，如果是，则赋值给变量 m
    else if (emp is Manager m)
    {
        Console.WriteLine("{0} had {1} stock options...", m.Name, m.StockOptions);
        Console.WriteLine();
    }
}
```

###### C# 9.0 模式匹配

C# 9.0 引入了额外的模式匹配功能（详见[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)）。这些更新的模式匹配可以与 `is` 关键字一起使用。例如，要检查员工是否既不是 `Manager` 也不是 `SalesPerson`，请使用以下代码：

```csharp
if (emp is not Manager and not SalesPerson)
{
    Console.WriteLine("Unable to promote {0}. Wrong employee type", emp.Name);
    Console.WriteLine();
}
```

###### 将弃元与 `is` 关键字结合使用（7.0 新增）

`is` 关键字还可以与弃元变量占位符结合使用。如果你想在 `if` 或 `switch` 语句中创建一个捕获所有情况的子句，可以按如下方式操作：

```csharp
if (obj is var _)
{
    //执行某些操作
}
```

这将匹配所有内容，因此在使用弃元进行比较时，请注意顺序。更新后的 `GivePromotion()` 方法如下所示：

```csharp
if (emp is SalesPerson s)
{
    Console.WriteLine("{0} made {1} sale(s)!", s.Name, s.SalesNumber);
    Console.WriteLine();
}
//检查是否为 Manager，如果是，则赋值给变量 m
else if (emp is Manager m)
{
    Console.WriteLine("{0} had {1} stock options...", m.Name, m.StockOptions);
    Console.WriteLine();
}
else if (emp is var _)
{
    Console.WriteLine("Unable to promote {0}. Wrong employee type", emp.Name);
    Console.WriteLine();
}
```

最后的 `if` 语句将捕获任何不是 `Manager`、`SalesPerson` 或 `PtSalesPerson` 的 `Employee` 实例。请记住，你可以向下转换为基类，因此 `PtSalesPerson` *会*被识别为 `SalesPerson`。

###### 重温模式匹配（7.0 新增）



###### 第 3 章：模式匹配与 C# 9.0 更新

[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)介绍了 C# 7 的模式匹配功能以及 C# 9.0 带来的更新。

现在你已经对类型转换有了扎实的理解，是时候看一个更好的示例了。前面的示例可以干净地更新为使用模式匹配的`switch`语句，如下所示：

```
static void GivePromotion(Employee emp)
{
    Console.WriteLine("{0} was promoted!", emp.Name);
    switch (emp)
    {
        case SalesPerson s:
            Console.WriteLine("{0} made {1} sale(s)!", emp.Name, s.SalesNumber);
            break;
        case Manager m:
            Console.WriteLine("{0} had {1} stock options...", emp.Name, m.StockOptions);
            break;
    }
    Console.WriteLine();
}
```

当在`case`语句中添加`when`子句时，对象的完整定义（*在转换后*）即可使用。例如，`SalesNumber`属性仅存在于`SalesPerson`类中，而不存在于`Employee`类中。如果第一个`case`语句中的转换成功，变量`s`将持有`SalesPerson`类的实例，因此`case`语句可以更新为以下形式：

```
case SalesPerson s when s.SalesNumber > 5:
```

正如前面的示例所示，这些对`is`和`switch`语句的新增功能提供了很好的改进，有助于减少执行匹配所需的代码量。

## 在`switch`语句中使用弃元（7.0 新增）

弃元也可以在`switch`语句中使用，如下代码所示：

```
switch (emp)
{
    case SalesPerson s when s.SalesNumber > 5:
        Console.WriteLine("{0} made {1} sale(s)!", emp.Name, s.SalesNumber);
        break;
    case Manager m:
        Console.WriteLine("{0} had {1} stock options...", emp.Name, m.StockOptions);
        break;
    case Employee _:
        Console.WriteLine("Unable to promote {0}. Wrong employee type", emp.Name);
        break;
}
```

传入的每个类型都是`Employee`，因此最后一个`case`语句始终为真。然而，正如[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)中介绍模式匹配时所讨论的，一旦匹配成功，`switch`语句就会退出。这说明了正确排序的重要性。如果将最后一个语句移到最前面，那么任何`Employee`都不会被晋升。

#### 理解超级父类：`System.Object`

在本章结束之前，我想详细探讨一下超级父类：`Object`。在阅读上一节时，你可能已经注意到，层次结构中的基类（`Car`、`Shape`、`Employee`）从未显式指定它们的父类。

```
// Car 的父类是谁？
class Car
{...}
```

在 .NET Core 世界中，每个类型最终都派生自一个名为`System.Object`的基类，该基类可以用 C# 的`object`关键字（小写 *o*）表示。`Object`类为框架中的每个类型定义了一组公共成员。事实上，当你构建一个没有显式定义父类的类时，编译器会自动让你的类型派生自`Object`。如果你想明确表达意图，也可以自由地定义派生自`Object`的类，如下所示（不过，同样地，没有必要这样做）：

```
// 这里我们显式地从 System.Object 派生。
class Car : object
{...}
```

与任何类一样，`System.Object`定义了一组成员。在下面的正式 C# 定义中，请注意其中一些成员被声明为`virtual`，这表示给定成员可以被子类重写，而其他成员则标记为`static`（因此需要在类级别调用）：

```
public class Object
{
    // 虚成员。
    public virtual bool Equals(object obj);
    protected virtual void Finalize();
    public virtual int GetHashCode();
    public virtual string ToString();

    // 实例级非虚成员。
    public Type GetType();
    protected object MemberwiseClone();

    // 静态成员。
    public static bool Equals(object objA, object objB);
    public static bool ReferenceEquals(object objA, object objB);
}
```

[表 6-1](https://doi.org/10.1007/978-1-4842-7869-7_6#index_split_006.html#p337)概述了你最可能使用的一些方法所提供的功能。



###### 第 6 章 ■ 理解继承与多态

**表 6-1.** `System.Object`的核心成员

| `Object`类的实例方法 | 含义 |
| --- | --- |
| `Equals()` | 默认情况下，此方法仅在比较的项目引用内存中的同一项目时返回`true`。因此，`Equals()`用于比较对象引用，而非对象的状态。通常，此方法会被重写，以便仅在比较的对象具有相同的内部状态值（即基于值的语义）时返回`true`。请注意，如果重写了`Equals()`，也应重写`GetHashCode()`，因为这些方法被`Hashtable`类型内部用于从容器中检索子对象。另请回顾第[4](https://doi.org/10.1007/978-1-4842-7869-7_4)章，`ValueType`类为所有结构重写了此方法，因此它们使用基于值的比较。 |
| `Finalize()` | 目前，您可以理解此方法（当重写时）在对象被销毁前被调用，以释放任何已分配的资源。我将在第[9](https://doi.org/10.1007/978-1-4842-7869-7_9)章中更详细地讨论 CoreCLR 垃圾回收服务。 |
| `GetHashCode()` | 此方法返回一个标识特定对象实例的`int`值。 |
| `ToString()` | 此方法返回此对象的字符串表示形式，使用`<命名空间>.<类型名称>`格式（称为*完全限定名称*）。子类通常会重写此方法，以返回表示对象内部状态的名称-值对的标记化字符串，而不是其完全限定名称。 |
| `GetType()` | 此方法返回一个`Type`对象，该对象完整描述了您当前引用的对象。简而言之，这是一个所有对象都可用的运行时类型标识（RTTI）方法（在第[17](https://doi.org/10.1007/978-1-4842-7869-7_17)章中详细讨论）。 |
| `MemberwiseClone()` | 此方法用于返回当前对象的逐成员副本，通常在克隆对象时使用（见第[8](https://doi.org/10.1007/978-1-4842-7869-7_8)章）。 |

为了说明`Object`基类提供的一些默认行为，创建一个名为`ObjectOverrides`的最终 C#控制台应用程序项目。插入一个新的 C#类类型，其中包含一个名为`Person`的类型的空类定义：

```csharp
namespace ObjectOverrides;

// 记住！Person 扩展了 Object。
class Person
{

}
```

现在，更新您的顶级语句以与`System.Object`的继承成员交互，如下所示：

```csharp
using ObjectOverrides;

Console.WriteLine("***** Fun with System.Object *****\n");

Person p1 = new Person();

// 使用 System.Object 的继承成员。
Console.WriteLine("ToString: {0}", p1.ToString());
Console.WriteLine("Hash code: {0}", p1.GetHashCode());
Console.WriteLine("Type: {0}", p1.GetType());

// 创建一些其他指向 p1 的引用。
Person p2 = p1;
object o = p2;

// 这些引用是否指向内存中的同一个对象？
if (o.Equals(p1) && p2.Equals(o))
{
    Console.WriteLine("Same instance!");
}

Console.ReadLine();
```

以下是当前代码的输出：

```
***** Fun with System.Object *****
ToString: ObjectOverrides.Person
Hash code: 58225482
Type: ObjectOverrides.Person
Same instance!
```

请注意`ToString()`的默认实现如何返回当前类型的完全限定名称（`ObjectOverrides.Person`）。正如您稍后在研究第[15](https://doi.org/10.1007/978-1-4842-7869-7_15)章中构建自定义命名空间时所看到的，每个 C#项目都定义了一个“根命名空间”，其名称与项目本身相同。在这里，您创建了一个名为`ObjectOverrides`的项目；因此，`Person`类型和`Program.cs`文件都被放置在`ObjectOverrides`命名空间中。

`Equals()`的默认行为是测试两个变量是否指向内存中的同一个对象。在这里，您创建了一个名为`p1`的新`Person`变量。此时，一个新的`Person`对象被放置



在托管堆上。`p2`也是`Person`类型。然而，你并没有创建一个*新*实例，而是将这个变量赋值为引用`p1`。因此，`p1`和`p2`都指向内存中的同一个对象，变量`o`（类型为`object`，为了更好说明而引入）也是如此。由于`p1`、`p2`和`o`都指向同一个内存位置，相等性测试成功。

虽然`System.Object`的默认行为在许多情况下都能满足需求，但自定义类型重写这些继承方法中的一部分也是相当常见的。为了说明这一点，更新`Person`类以支持表示个人名字、姓氏和年龄的属性，每个属性都可以通过自定义构造函数设置。

```csharp
namespace ObjectOverrides;

// 记住！Person 继承自 Object。

class Person
{
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
    public int Age { get; set; }

    public Person(string fName, string lName, int personAge)
    {
        FirstName = fName;
        LastName = lName;
        Age = personAge;
    }

    public Person() { }
}
```

##### 重写 `System.Object.ToString()`

你创建的许多类（和结构体）都可以通过重写`ToString()`来返回一个表示类型当前状态的字符串文本来获益。这对于调试（以及其他原因）非常有用。如何构造这个字符串是个人的选择；然而，一种推荐的方法是用分号分隔每个名称-值对，并将整个字符串包裹在方括号内（.NET Core 基类库中的许多类型都遵循这种方法）。考虑以下为你的`Person`类重写的`ToString()`：

```csharp
public override string ToString() => $"[First Name: {FirstName}; Last Name: {LastName}; Age: {Age}]";
```

这个`ToString()`的实现非常简单，因为`Person`类只有三个状态数据。然而，永远记住，一个正确的`ToString()`重写也应该考虑*继承链上游*定义的任何数据。

当你为一个扩展了自定义基类的类重写`ToString()`时，首要任务是使用`base`关键字从父类获取`ToString()`的值。获取父类的字符串数据后，你可以附加派生类的自定义信息。

##### 重写 `System.Object.Equals()`

让我们也重写`Object.Equals()`的行为，使其基于值语义工作。回想一下，默认情况下，`Equals()`仅在两个被比较的对象引用内存中同一个对象实例时才返回`true`。对于`Person`类，如果被比较的两个变量包含相同的状态值（例如，名字、姓氏和年龄），实现`Equals()`返回`true`可能会很有帮助。

首先，注意`Equals()`方法的传入参数是一个通用的`System.Object`。鉴于此，你的首要任务是确保调用者确实传入了一个`Person`对象，并且作为额外的安全措施，确保传入的参数不是`null`引用。

在确定调用者向你传递了一个已分配的`Person`之后，实现`Equals()`的一种方法是逐字段地将传入对象的数据与当前对象的数据进行比较。

```csharp
public override bool Equals(object obj)
{
    if (!(obj is Person temp))
    {
        return false;
    }

    if (temp.FirstName == this.FirstName
        && temp.LastName == this.LastName
        && temp.Age == this.Age)
    {
        return true;
    }

    return false;
}
```

在这里，你将传入对象的值与你内部的值进行比较（注意`this`关键字的使用）。如果两者的名字和年龄都相同，那么你就拥有了两个具有相同状态数据的对象，因此返回`true`。任何其他可能性都导致返回`false`。

虽然这种方法确实有效，但你可以想象，如果对象包含许多数据字段，这将是一项多么劳动密集型的工作。



###### 实现自定义 `Equals()` 和 `GetHashCode()` 方法

为可能包含数十个数据字段的非平凡类型实现自定义 `Equals()` 方法。一种常见的捷径是利用你自己实现的 `ToString()` 方法。如果一个类有一个严谨且恰当的 `ToString()` 实现，能够涵盖继承链上的所有字段数据，那么你可以简单地执行对象字符串数据的比较（检查是否为 `null`）。

```csharp
// 不再需要将 "obj" 强制转换为 Person，
// 因为所有对象都有 ToString() 方法。
public override bool Equals(object obj)
    => obj?.ToString() == ToString();
```

注意，在这种情况下，你不再需要检查传入参数的类型是否正确（在此示例中为 `Person`），因为 .NET 中的所有对象都支持 `ToString()` 方法。更棒的是，你不再需要逐属性进行相等性检查，因为你现在只需测试 `ToString()` 返回的值。

##### 重写 `System.Object.GetHashCode()`

当一个类重写 `Equals()` 方法时，你也应该重写 `GetHashCode()` 的默认实现。简单来说，*哈希码* 是一个数值，它代表对象处于特定状态。例如，如果你创建两个字符串变量，它们都保存值 `Hello`，你将获得相同的哈希码。但是，如果其中一个字符串对象全是小写（`hello`），你将获得不同的哈希码。

默认情况下，`System.Object.GetHashCode()` 使用对象当前在内存中的位置来生成哈希值。但是，如果你正在构建一个自定义类型，并打算将其存储在 `Hashtable` 类型（位于 `System.Collections` 命名空间内）中，你应该始终重写此成员，因为 `Hashtable` 会在内部调用 `Equals()` 和 `GetHashCode()` 来检索正确的对象。

> **注意** 更具体地说，`System.Collections.Hashtable` 类在内部调用 `GetHashCode()` 来大致了解对象的位置，但随后（内部）调用 `Equals()` 来确定精确匹配。

虽然在此示例中你不会将 `Person` 放入 `System.Collections.Hashtable`，但为了完整性，我们还是重写 `GetHashCode()`。有许多算法可用于创建哈希码——有些很花哨，有些则不然。大多数情况下，你可以通过利用 `System.String` 的 `GetHashCode()` 实现来生成哈希码值。

鉴于 `String` 类已经拥有一个可靠的哈希码算法，该算法使用 `String` 的字符数据来计算哈希值，如果你能在你的类上找到一个对于所有实例都应该是唯一的字段数据（例如社会安全号码），只需在该字段数据上调用 `GetHashCode()`。因此，如果 `Person` 类定义了一个 `SSN` 属性，你可以编写以下代码：

```csharp
// 假设我们有一个 SSN 属性，如下所示。
class Person
{
    public string SSN { get; } = "";

    public Person(string fName, string lName, int personAge, string ssn)
    {
        FirstName = fName;
        LastName = lName;
        Age = personAge;
        SSN = ssn;
    }

    // 基于唯一的字符串数据返回哈希码。
    public override int GetHashCode() => SSN.GetHashCode();
}
```

如果你使用读写属性作为哈希码的基础，你将收到一个警告。一旦创建了对象，哈希码应该是不可变的。在前面的示例中，`SSN` 属性只有一个 `get` 方法，这使得该属性是只读的，并且只能在构造函数中设置。

如果你找不到一个唯一的字符串数据点，但你已经重写了 `ToString()`（这满足了只读约定），那么就在你自己的字符串表示上调用 `GetHashCode()`。

```csharp
// 基于 Person 的 ToString() 值返回哈希码。
public override int GetHashCode() => ToString().GetHashCode();
```

##### 测试你修改后的 `Person` 类

既然你已经重写了 `Object` 的虚成员，请更新顶层语句来测试你的修改。

```csharp
// 注意：我们希望这两个对象完全相同，以测试
// Equals() 和 GetHashCode() 方法。
Person p1 = new Person("Homer", "Simpson", 50, "111-11-1111");
Person p2 = new Person("Homer", "Simpson", 50, "111-11-1111");

// 获取对象的字符串化版本。
Console.WriteLine("p1.ToString() = {0}", p1.ToString());
Console.WriteLine("p2.ToString() = {0}", p2.ToString());

// 测试重写的 Equals()。
Console.WriteLine("p1 = p2?: {0}", p1.Equals(p2));

// 测试哈希码。
// 仍然使用 SSN 的哈希值
Console.WriteLine("Same hash codes?: {0}", p1.GetHashCode() == p2.GetHashCode());
Console.WriteLine();

// 更改 p2 的年龄并再次测试。
p2.Age = 45;
Console.WriteLine("p1.ToString() = {0}", p1.ToString());
Console.WriteLine("p2.ToString() = {0}", p2.ToString());
Console.WriteLine("p1 = p2?: {0}", p1.Equals(p2));

// 仍然使用 SSN 的哈希值
Console.WriteLine("Same hash codes?: {0}", p1.GetHashCode() == p2.GetHashCode());
Console.ReadLine();
```

输出如下所示：

```
***** Fun with System.Object *****
p1.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p2.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p1 = p2?: True
Same hash codes?: True

p1.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p2.ToString() = [First Name: Homer; Last Name: Simpson; Age: 45]
p1 = p2?: False
Same hash codes?: True
```

##### 使用 `System.Object` 的静态成员

除了你刚刚研究的实例级成员之外，`System.Object` 还定义了两个静态成员，它们也用于测试基于值或基于引用的相等性。考虑以下代码：

```csharp
static void StaticMembersOfObject()
{
    // System.Object 的静态成员。
    Person p3 = new Person("Sally", "Jones", 4);
    Person p4 = new Person("Sally", "Jones", 4);

    Console.WriteLine("P3 and P4 have same state: {0}", object.Equals(p3, p4));
    Console.WriteLine("P3 and P4 are pointing to same object: {0}",
        object.ReferenceEquals(p3, p4));
}
```

在这里，你可以简单地传入两个对象（任何类型），并让 `System.Object` 类自动确定细节。

输出（从顶层语句调用时）如下所示：

```
***** Fun with System.Object *****
P3 and P4 have the same state: True
P3 and P4 are pointing to the same object: False
```

#### 总结

本章探讨了继承和多态的作用及细节。在这些篇幅中，你接触到了许多支持这些技术的新关键字和标记。例如，回顾一下，冒号标记用于建立给定类型的父类。父类型可以定义任意数量的虚成员和/或抽象成员来建立多态接口。派生类型使用 `override` 关键字重写此类成员。

除了构建众多类层次结构之外，本章还研究了如何在基类和派生类型之间进行显式转换，并通过深入探讨 .NET 基类库中的宇宙级父类 `System.Object` 的细节来结束本章。

---

###### 第 7 章：理解结构化异常处理

在本章中，你将学习如何通过使用*结构化异常处理*来处理 C# 代码中的运行时异常。你不仅将研究允许你处理此类问题的 C# 关键字（`try`、`catch`、`throw`、`finally`、`when`），还将理解应用程序级异常和系统级异常之间的区别，以及 `System.Exception` 基类的作用。这个讨论将引出构建自定义异常的主题，最后，快速浏览一下 Visual Studio 中一些以异常为中心的调试工具。

#### 致错误、Bug 和异常的颂歌

尽管我们（有时膨胀的）自我可能会告诉我们，但没有程序员是完美的。编写软件是一项复杂的工作，鉴于这种复杂性，即使是最好的软件也常常会发布...



##### 理解结构化异常处理

应用程序中可能出现各种*问题*。有时问题是由糟糕的代码引起的（例如数组越界）。其他时候，问题则是由应用程序代码库中未考虑到的虚假用户输入导致的（例如，将电话号码输入字段赋值为`Chucky`）。无论问题的原因是什么，最终结果都是应用程序无法按预期工作。为了帮助构建接下来关于结构化异常处理的讨论，请允许我提供三个常用的与异常相关的术语定义。

- **Bug**：简而言之，就是程序员犯的错误。例如，假设你正在使用非托管 C++ 进行编程。如果你未能删除动态分配的内存，导致内存泄漏，那么你就遇到了一个 bug。
- **用户错误**：另一方面，用户错误通常是由运行你应用程序的个人引起的，而不是由创建它的人引起的。例如，最终用户在文本框中输入了格式错误的字符串，*如果*你未能在代码库中处理这个错误输入，就很可能产生一个错误。
- **异常**：异常通常被视为运行时异常情况，在编程时很难（甚至不可能）考虑到。可能的异常包括尝试连接一个已不存在的数据库、打开一个损坏的 XML 文件，或尝试联系一台当前离线的机器。在每种情况下，程序员（或最终用户）对这些“异常”情况几乎无法控制。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_7`](https://doi.org/10.1007/978-1-4842-7869-7_7)

###### 第 7 章：理解结构化异常处理

根据这些定义，应该清楚 .NET 结构化*异常*处理是一种处理运行时*异常*的技术。然而，即使对于你未曾发现的 bug 和用户错误，运行时也常常会生成一个相应的异常来标识当前的问题。举例来说，.NET 基类库定义了大量的异常，例如 `FormatException`、`IndexOutOfRangeException`、`FileNotFoundException`、`ArgumentOutOfRangeException` 等等。

在 .NET 术语中，*异常*涵盖了 bug、虚假用户输入和运行时错误，尽管程序员可能将每一种都视为不同的问题。但是，在我过于深入之前，让我们先正式定义结构化异常处理的作用，并了解它与传统错误处理技术的区别。

> **注意**：为了使本书中使用的代码示例尽可能简洁，我不会捕获基类库中给定方法可能抛出的每一个可能的异常。在你的生产级项目中，当然应该大量使用本章介绍的技术。

#### .NET 异常处理的作用

在 .NET 之前，Windows 操作系统下的错误处理是各种技术的混乱混合体。许多程序员在特定应用程序的上下文中自行设计错误处理逻辑。例如，一个开发团队可以定义一组代表已知错误条件的数值常量，并将它们用作方法返回值。举例来说，请考虑以下部分 C 代码：

```c
/* 一种非常 C 风格的错误捕获机制。 */
#define E_FILENOTFOUND 1000

int UseFileSystem()
{
    // 假设此函数中发生了某些事情
    // 导致了以下返回值。
    return E_FILENOTFOUND;
}

void main()
{
    int retVal = UseFileSystem();
    if(retVal == E_FILENOTFOUND)
        printf("找不到文件...");
}
```

这种方法并不理想，因为常量 `E_FILENOTFOUND` 仅仅是一个数值，远非处理该问题的有用工具。理想情况下，你希望将错误的名称、描述性消息以及关于此错误条件的其他有用信息打包成一个定义良好的单一包（这正是结构化异常处理所做的事情）。

除了开发人员的临时技术外，Windows API 还通过 `#defines`、`HRESULT` 以及简单布尔值（`bool`、`BOOL`、`VARIANT_BOOL` 等）的无数变体定义了数百个错误代码。

这些旧技术的明显问题是极度缺乏对称性。每种方法或多或少都是针对特定技术、特定语言，甚至可能是特定项目量身定制的。为了终结这种混乱，.NET 平台提供了一种发送和捕获运行时错误的标准技术：结构化异常处理。这种方法的美妙之处在于，开发人员现在拥有了一种统一的错误处理方法，该方法对所有面向 .NET 平台的语言都是通用的。因此，C# 程序员处理错误的方式在语法上与 VB 程序员或使用 C++/CLI 的 C++ 程序员相似。

额外的好处是，用于跨程序集和机器边界抛出和捕获异常的语法是相同的。例如，如果你使用 C# 构建一个 ASP.NET Core RESTful 服务，你可以使用与在同一应用程序的方法之间抛出异常相同的关键字，向远程调用者抛出一个 JSON 错误。

.NET 异常的另一个好处是，异常不再是神秘的数值，而是包含人类可读的问题描述以及首次触发异常的调用堆栈的详细快照的对象。此外，你还可以向最终用户提供帮助链接信息，指向提供错误详细信息的 URL，以及自定义的程序员定义数据。

#### .NET 异常处理的构建块

使用结构化异常处理进行编程涉及四个相互关联的实体：

- 一个表示异常细节的类类型
- 一个在正确情况下向调用者*抛出*异常类实例的成员
- 调用者端调用可能引发异常的成员的一段代码块
- 调用者端处理（或*捕获*）异常（如果发生）的一段代码块

C# 编程语言提供了五个关键字（`try`、`catch`、`throw`、`finally` 和 `when`），允许你抛出和处理异常。表示当前问题的对象是一个继承自 `System.Exception`（或其子类）的类。鉴于此，让我们来看看这个以异常为中心的基类的作用。

##### `System.Exception` 基类

所有异常最终都派生自 `System.Exception` 基类，而该类又派生自 `System.Object`。以下是该类的主要定义（请注意，其中一些成员是虚拟的，因此可能被派生类重写）：

```csharp
public class Exception : ISerializable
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
    public int HResult { get; set; }
    public Exception InnerException { get; }
    public virtual string Message { get; }
    public virtual string Source { get; set; }
    public virtual string StackTrace { get; }
    public MethodBase TargetSite { get; }
}
```

如你所见，`System.Exception` 定义的许多属性本质上是只读的。



这是因为派生类型通常会为每个属性提供默认值。例如，`IndexOutOfRangeException`类型的默认消息是“Index was outside the bounds of the array.”

表 7-1 描述了`System.Exception`最重要的成员。

**表 7-1. `System.Exception`类型的核心成员**

| `System.Exception` | 含义 |
| :--- | :--- |
| **属性** | |
| `Data` | 此只读属性检索一个键值对集合（由实现`IDictionary`的对象表示），该集合提供额外的、程序员定义的异常信息。默认情况下，此集合为空。 |
| `HelpLink` | 此属性获取或设置一个指向帮助文件或网站的 URL，该网站详细描述了错误。 |
| `InnerException` | 此只读属性可用于获取有关导致当前异常发生的先前异常的信息。先前的异常通过将它们传递给当前异常的构造函数来记录。 |
| `Message` | 此只读属性返回给定错误的文本描述。错误消息本身作为构造函数参数设置。 |
| `Source` | 此属性获取或设置引发当前异常的程序集或对象的名称。 |
| `StackTrace` | 此只读属性包含一个字符串，该字符串标识触发异常的调用序列。正如您所猜测的，此属性在调试期间或当您想将错误转储到外部错误日志时非常有用。 |
| `TargetSite` | 此只读属性返回一个`MethodBase`对象，该对象描述了引发异常的方法的众多细节（调用`ToString()`将按名称标识该方法）。 |

**最简单的示例**

为了说明结构化异常处理的实用性，您需要创建一个类，该类将在正确（或者可以说是*异常*）的情况下抛出异常。假设您创建了一个新的 C#控制台应用程序项目（名为`SimpleException`），该项目定义了两个通过“has-a”关系关联的类类型（`Car`和`Radio`）。`Radio`类型定义了一个打开或关闭收音机电源的单一方法。

```csharp
namespace SimpleException;

class Radio
{
    public void TurnOn(bool on)
    {
        Console.WriteLine(on ? "Jamming..." : "Quiet time...");
    }
}
```

除了通过包含/委托来利用`Radio`类之外，`Car`类（如下所示）的定义方式是：如果用户将`Car`对象加速到超过预定义的最大速度（使用名为`MaxSpeed`的常量成员变量指定），其引擎将爆炸，导致`Car`无法使用（由名为`_carIsDead`的私有布尔成员变量捕获）。

除此之外，`Car`类型还有一些属性来表示当前速度和用户提供的“昵称”，以及用于设置新`Car`对象状态的各种构造函数。以下是完整的定义（带有代码注释）：

```csharp
namespace SimpleException;

class Car
{
    // 最大速度常量。
    public const int MaxSpeed = 100;

    // Car 属性。
    public int CurrentSpeed { get; set; } = 0;
    public string PetName { get; set; } = "";

    // 汽车是否还能运行？
    private bool _carIsDead;

    // 汽车有一个收音机。
    private readonly Radio _theMusicBox = new Radio();

    // 构造函数。
    public Car() {}
    public Car(string name, int speed)
    {
        CurrentSpeed = speed;
        PetName = name;
    }

    public void CrankTunes(bool state)
    {
        // 将请求委托给内部对象。
        _theMusicBox.TurnOn(state);
    }

    // 检查汽车是否过热。
    public void Accelerate(int delta)
    {
        if (_carIsDead)
        {
            Console.WriteLine("{0} is out of order...", PetName);
        }
        else
        {
            CurrentSpeed += delta;
            if (CurrentSpeed > MaxSpeed)
            {
                Console.WriteLine("{0} has overheated!", PetName);
                CurrentSpeed = 0;
                _carIsDead = true;
            }
            else
            {
                Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
            }
        }
    }
}
```

接下来，更新您的`Program.cs`文件，强制`Car`对象超过预定义的最大速度（在`Car`类中设置为 100），如下所示：

```csharp
using System.Collections;
```



```csharp
using SimpleException;

Console.WriteLine("***** Simple Exception Example *****");

Console.WriteLine("=> Creating a car and stepping on it!");

Car myCar = new Car("Zippy", 20);

myCar.CrankTunes(true);

for (int i = 0; i < 10; i++)

{

    myCar.Accelerate(10);

}

Console.ReadLine();
```

执行代码时，你将看到以下输出：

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
Throwing a General Exception
```

现在你已经有了一个可用的 `Car` 类，我将演示抛出异常的最简单方法。`Accelerate()` 的当前实现是，如果调用者试图将 `Car` 加速到超过其上限，则仅显示一条错误消息。

为了改造此方法，使其在用户试图加速一辆已经报废的汽车时抛出异常，你需要创建并配置 `System.Exception` 类的一个新实例，并通过类构造函数设置只读属性 `Message` 的值。当你想要将异常对象发送回调用者时，请使用 C# 的 `throw()` 语句。以下是 `Accelerate()` 方法的相关代码更新：

```csharp
// 这次，如果用户加速超过 MaxSpeed，则抛出异常。
public void Accelerate(int delta)
{
    if (_carIsDead)
    {
        Console.WriteLine("{0} is out of order...", PetName);
    }
    else
    {
        CurrentSpeed += delta;
        if (CurrentSpeed >= MaxSpeed)
        {
            CurrentSpeed = 0;
            _carIsDead = true;
            // 使用 "throw" 关键字来引发异常。
            throw new Exception($"{PetName} has overheated!");
        }
        Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

在检查调用者如何捕获此异常之前，让我们先看几个要点。首先，当你抛出异常时，始终由你来决定什么构成相关问题中的错误，以及何时应该抛出异常。在这里，你假设如果程序试图将 `Car` 对象的速度提高到最大值以上，则应抛出一个 `System.Exception` 对象，以指示 `Accelerate()` 方法无法继续（这可能是也可能不是一个有效的假设；这将是你根据正在创建的应用程序做出的判断）。

或者，你也可以实现 `Accelerate()` 使其自动恢复，而无需首先抛出异常。总的来说，异常只应在遇到更严重的情况时抛出（例如，找不到必要的文件、无法连接到数据库等），而不应作为逻辑流程机制使用。准确判断什么情况需要抛出异常是一个你必须始终面对的设计问题。就当前目的而言，假设要求一辆已报废的汽车提高速度是抛出异常的理由。

其次，请注意方法中最后的 `else` 是如何被移除的。当抛出异常时（无论是框架抛出还是手动使用 `throw()` 语句），控制权会返回给调用方法（或返回给 `try catch` 中的 `catch` 块）。这消除了对最后那个 `else` 的需求。是否保留它以增强可读性，取决于你和你的编码标准。

无论如何，如果你此时使用顶层语句中的先前逻辑重新运行应用程序，最终将抛出异常。如下面的输出所示，不处理此错误的结果并不理想，因为你会收到一个冗长的错误转储，随后程序终止（其中包含你的特定文件路径和行号）：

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
```



###### `=> CurrentSpeed = 100`

```
Unhandled exception. System.Exception: Zippy has overheated!
   at SimpleException.Car.Accelerate(Int32 delta) in [path to file]\Car.cs:line 52
   at SimpleException.Program.Main(String[] args) in [path to file]\Program.cs:line 16
```

##### 捕获异常

**注意** 对于有 Java 背景转而学习 C# 的开发者，请理解类型成员不会用它们可能抛出的异常集来声明原型（换句话说，.NET Core 不支持受检异常）。无论好坏，你都不必处理给定成员抛出的每一个异常。

由于 `Accelerate()` 方法现在会抛出异常，调用方需要准备好处理可能发生的异常。当调用一个可能抛出异常的方法时，你需要使用 `try/catch` 块。捕获异常对象后，你可以调用异常对象的成员来提取问题的详细信息。

如何处理这些数据很大程度上取决于你。你可能希望将这些信息记录到报告文件中、写入事件日志、发送电子邮件给系统管理员，或者向最终用户显示问题。在这里，我们只需将内容输出到控制台窗口：

```
// 加速超过汽车最大速度以触发异常。
try
{
    for(int i = 0; i < 10; i++)
    {
        myCar.Accelerate(10);
    }
}
catch(Exception e)
{
    // 处理抛出的异常。
    Console.WriteLine("\n*** 错误！ ***");
    Console.WriteLine("方法: {0}", e.TargetSite);
    Console.WriteLine("消息: {0}", e.Message);
    Console.WriteLine("源: {0}", e.Source);
}
// 错误已处理，程序继续执行下一条语句。
Console.WriteLine("\n***** 异常逻辑结束 *****");
Console.ReadLine();
```

本质上，`try` 块是一组在执行过程中可能抛出异常的语句。如果检测到异常，程序执行流程将跳转到相应的 `catch` 块。另一方面，如果 `try` 块中的代码没有触发异常，则完全跳过 `catch` 块，一切正常。以下输出展示了该程序的测试运行结果：

```
***** 简单异常示例 *****
=> 创建一辆汽车并踩下油门！
加速中...
=> CurrentSpeed = 30
=> CurrentSpeed = 40
=> CurrentSpeed = 50
=> CurrentSpeed = 60
=> CurrentSpeed = 70
=> CurrentSpeed = 80
=> CurrentSpeed = 90
=> CurrentSpeed = 100

*** 错误！ ***
方法: Void Accelerate(Int32)
消息: Zippy 已过热！
源: SimpleException
***** 异常逻辑结束 *****
```

如你所见，异常被处理后，应用程序可以从 `catch` 块之后的点继续执行。在某些情况下，某个异常可能严重到足以终止应用程序。但在很多情况下，异常处理程序中的逻辑会确保应用程序能够继续正常运行（尽管功能可能会略有降低，例如无法连接到远程数据源）。

##### 作为表达式的 throw（C# 7.0 新特性）

在 C# 7 之前，`throw()` 是一个语句，这意味着你只能在允许使用语句的地方抛出异常。从 C# 7.0 开始，`throw()` 也可以作为表达式使用，并且可以在任何允许使用表达式的地方调用。

##### 配置异常的状态

目前，`Accelerate()` 方法中配置的 `System.Exception` 对象仅通过构造函数参数为 `Message` 属性设置了一个值。然而，如前文表 7-1 所示，`Exception` 类还提供了许多其他成员（`TargetSite`、`StackTrace`、`HelpLink` 和 `Data`），这些成员有助于进一步描述问题的性质。为了完善当前示例，让我们逐一详细检查这些成员。

###### `TargetSite` 属性



`System.Exception.TargetSite`属性允许你确定抛出给定异常的方法的各种详细信息。如之前的代码示例所示，打印`TargetSite`的值将显示抛出异常的方法的返回类型、名称和参数类型。然而，`TargetSite`返回的并非普通字符串，而是一个强类型的`System.Reflection.MethodBase`对象。此类型可用于收集有关问题方法及其定义类的众多详细信息。为说明这一点，假设之前的`catch`逻辑已更新如下：

```
// TargetSite actually returns a MethodBase object.
catch(Exception e)
{
   Console.WriteLine("\n*** Error! ***");
   Console.WriteLine("Member name: {0}", e.TargetSite);
   Console.WriteLine("Class defining member: {0}", e.TargetSite.DeclaringType);
   Console.WriteLine("Member type: {0}", e.TargetSite.MemberType);
   Console.WriteLine("Message: {0}", e.Message);
   Console.WriteLine("Source: {0}", e.Source);
}
Console.WriteLine("\n***** Out of exception logic *****");
Console.ReadLine();
```

这次，你使用`MethodBase.DeclaringType`属性来确定抛出错误的类的完全限定名称（本例中为`SimpleException.Car`），并使用`MethodBase`对象的`MemberType`属性来识别异常起源的成员类型（例如属性与方法）。在本例中，`catch`逻辑将显示以下内容：

```
*** Error! ***
Member name: Void Accelerate(Int32)
Class defining member: SimpleException.Car
Member type: Method
Message: Zippy has overheated!
Source: SimpleException
```

## `StackTrace`属性

`System.Exception.StackTrace`属性允许你识别导致异常的调用序列。请注意，你永远不需要设置`StackTrace`的值，因为它会在异常创建时自动建立。为说明这一点，假设你再次更新了`catch`逻辑：

```
catch(Exception e)
{
   ...
   Console.WriteLine("Stack: {0}", e.StackTrace);
}
```

如果你运行该程序，会发现以下堆栈跟踪信息被打印到控制台（当然，你的行号和文件路径可能不同）：

```
Stack: at SimpleException.Car.Accelerate(Int32 delta)
   in [path to file]\car.cs:line 57 at <Program>$.<Main>$(String[] args)
   in [path to file]\Program.cs:line 20
```

从`StackTrace`返回的字符串记录了导致抛出此异常的调用序列。请注意，该字符串最底部的行号标识了序列中的第一个调用，而最顶部的行号则标识了问题成员的确切位置。显然，这些信息在调试或记录特定应用程序时非常有用，因为它使你能够“追踪”错误起源的流程。

## `HelpLink`属性

虽然`TargetSite`和`StackTrace`属性让程序员能够理解特定异常，但这些信息对最终用户来说用处不大。如你所见，`System.Exception.Message`属性可用于获取可显示给当前用户的人类可读信息。此外，`HelpLink`属性可以设置为指向包含更详细信息的特定 URL 或标准帮助文件。

默认情况下，`HelpLink`属性管理的值为空字符串。使用对象初始化器更新异常以提供更有意义的值。以下是`Car.Accelerate()`方法的相关更新：

```
public void Accelerate(int delta)
{
   if (_carIsDead)
   {
      Console.WriteLine("{0} is out of order...", PetName);
   }
   else
   {
      CurrentSpeed += delta;
      if (CurrentSpeed >= MaxSpeed)
      {
         CurrentSpeed = 0;
         _carIsDead = true;

         // Use the "throw" keyword to raise an exception and
         // return to the caller.
         throw new Exception($"{PetName} has overheated!")
         {
            HelpLink = "http://www.CarsRUs.com"
         };
      }
   }
}
```


```csharp
Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
```

现在可以更新 `catch` 逻辑，以打印此帮助链接信息，如下所示：

```csharp
catch(Exception e)
{
    ...
    Console.WriteLine("帮助链接: {0}", e.HelpLink);
}
```

###### `Data` 属性

`System.Exception` 的 `Data` 属性允许你用相关的辅助信息（例如时间戳）填充异常对象。`Data` 属性返回一个实现 `IDictionary` 接口的对象，该接口定义在 `System.Collections` 命名空间中。第 8 章将探讨基于接口的编程以及 `System.Collections` 命名空间的作用。目前，你只需理解字典集合允许你创建一组可通过特定键检索的值。观察 `Car.Accelerate()` 方法的下一次更新：

```csharp
public void Accelerate(int delta)
{
    if (_carIsDead)
    {
        Console.WriteLine("{0} 已报废...", PetName);
    }
    else
    {
        CurrentSpeed += delta;
        if (CurrentSpeed >= MaxSpeed)
        {
            Console.WriteLine("{0} 已过热！", PetName);
            CurrentSpeed = 0;
            _carIsDead = true;
            // 使用 "throw" 关键字引发异常
            // 并返回给调用者。
            throw new Exception($"{PetName} 已过热！")
            {
                HelpLink = "http://www.CarsRUs.com",
                Data = {
                    {"TimeStamp",$"汽车在 {DateTime.Now} 爆炸"},
                    {"Cause","你的油门踩得太猛了。"}
                }
            };
        }
        Console.WriteLine("=> CurrentSpeed = {0}", CurrentSpeed);
    }
}
```

要成功枚举键值对，请确保已为 `System.Collections` 命名空间添加了 `using` 指令，因为你将在包含实现顶级语句的类的文件中使用 `DictionaryEntry` 类型。

```csharp
using System.Collections;
```

接下来，你需要更新 `catch` 逻辑，以测试 `Data` 属性返回的值是否为 `null`（默认值）。之后，使用 `DictionaryEntry` 类型的 `Key` 和 `Value` 属性将自定义数据打印到控制台。

```csharp
catch (Exception e)
{
    ...
    Console.WriteLine("\n-> 自定义数据：");
    foreach (DictionaryEntry de in e.Data)
    {
        Console.WriteLine("-> {0}: {1}", de.Key, de.Value);
    }
}
```

至此，你将看到以下最终输出：

```
***** 简单异常示例 *****
=> 创建一辆汽车并猛踩油门！
加速中...
=> CurrentSpeed = 30
=> CurrentSpeed = 40
=> CurrentSpeed = 50
=> CurrentSpeed = 60
=> CurrentSpeed = 70
=> CurrentSpeed = 80
=> CurrentSpeed = 90

*** 错误！***
成员名称：Void Accelerate(Int32)
定义成员的类：SimpleException.Car
成员类型：方法
消息：Zippy 已过热！
源：SimpleException
堆栈：位于 SimpleException.Car.Accelerate(Int32 delta) ...
       位于 SimpleException.Program.Main(String[] args) ...
帮助链接：http://www.CarsRUs.com

-> 自定义数据：
-> TimeStamp：汽车在 2020/3/15 16:22:59 爆炸
-> Cause：你的油门踩得太猛了。
***** 异常逻辑结束 *****
```

`Data` 属性非常有用，它允许你打包关于当前错误的自定义信息，而无需构建新的类类型来扩展 `Exception` 基类。然而，尽管 `Data` 属性很有帮助，开发者仍然普遍会构建强类型异常类，这些类使用强类型属性处理自定义数据。

这种方法允许调用者捕获特定的异常派生类型，而不必深入数据集合来获取额外细节。要理解如何实现这一点，你需要了解系统级异常和应用程序级异常之间的区别。

###### 系统级异常（`System.SystemException`）

.NET 基类库定义了许多最终派生自 `System.Exception` 的类。例如，`System` 命名空间定义了核心异常对象，如 `ArgumentOutOfRangeException`、`IndexOutOfRangeException`、`StackOverflowException` 等。其他命名空间定义了反映该命名空间行为的异常。例如，`System.Drawing.Printing` 定义了与打印相关的异常。


##### 异常处理

`System.IO`定义了基于输入/输出的异常，`System.Data`定义了以数据库为中心的异常，等等。

由.NET 平台抛出的异常（恰当地）被称为**系统异常**。这些异常通常被视为不可恢复的致命错误。系统异常直接派生自名为`System.SystemException`的基类，而`System.SystemException`又派生自`System.Exception`（后者派生自`System.Object`）。

```
public class SystemException : Exception
{
    // Various constructors.
}
```

鉴于`System.SystemException`类型除了提供一组自定义构造函数外，并未添加任何额外功能，您可能会疑惑`SystemException`存在的意义。简而言之，当一个异常类型派生自`System.SystemException`时，您可以确定该异常是由.NET 运行时抛出的，而不是由正在执行的应用程序的代码库抛出的。您可以使用`is`关键字来简单验证这一点。

```
// True! NullReferenceException is-a SystemException.
NullReferenceException nullRefEx = new NullReferenceException();
Console.WriteLine(
    "NullReferenceException is-a SystemException? : {0}",
    nullRefEx is SystemException);
```

###### 应用程序级异常（`System.ApplicationException`）

鉴于所有.NET 异常都是类类型，您可以自由创建自己的应用程序特定异常。然而，由于`System.SystemException`基类代表由运行时抛出的异常，您可能会自然地认为应该从`System.Exception`类型派生自定义异常。您可以这样做，但也可以选择从`System.ApplicationException`类派生。

```
public class ApplicationException : Exception
{
    // Various constructors.
}
```

与`SystemException`类似，`ApplicationException`除了提供一组构造函数外，并未定义任何额外成员。从功能上讲，`System.ApplicationException`的唯一目的是标识错误的来源。当您处理派生自`System.ApplicationException`的异常时，可以假定该异常是由正在执行的应用程序的代码库抛出的，而不是由.NET Core 基类库或.NET 运行时引擎抛出的。

##### 构建自定义异常，第一版

虽然您始终可以抛出`System.Exception`的实例来指示运行时错误（如第一个示例所示），但有时构建一个**强类型异常**来表示当前问题的独特细节会更有优势。例如，假设您想构建一个自定义异常（命名为`CarIsDeadException`）来表示加速一辆注定报废的汽车时发生的错误。第一步是从`System.Exception`/`System.ApplicationException`派生一个新类（按照惯例，所有异常类名都以`Exception`后缀结尾）。

> **注意**：作为规则，所有自定义异常类都应定义为公共类（回想一下，非嵌套类型的默认访问修饰符是`internal`）。原因是异常经常被传递到程序集边界之外，因此应该对调用代码库可访问。

创建一个名为`CustomException`的新控制台应用程序项目，将之前的`Car.cs`和`Radio.cs`文件复制到您的新项目中，并将定义`Car`和`Radio`类型的命名空间从`SimpleException`更改为`CustomException`。接下来，添加一个名为`CarIsDeadException.cs`的新文件，并添加以下类定义：

```
namespace CustomException;

// This custom exception describes the details of the car-is-dead condition.
// (Remember, you can also simply extend Exception.)
public class CarIsDeadException : ApplicationException
{
}
```

与任何类一样，您可以自由包含任意数量的自定义成员，这些成员可以在调用逻辑的`catch`块中被调用。您也可以自由重写由父类定义的任何虚成员。例如，您可以通过重写虚属性`Message`来实现`CarIsDeadException`。



###### 第 7 章：理解结构化异常处理

此外，与其在抛出异常时通过`Data`属性填充数据字典，构造函数允许发送方传入时间戳和错误原因。最后，时间戳数据和错误原因可以通过强类型属性获取。

```csharp
public class CarIsDeadException : ApplicationException
{
    private string _messageDetails = String.Empty;

    public DateTime ErrorTimeStamp { get; set; }
    public string CauseOfError { get; set; }

    public CarIsDeadException() { }

    public CarIsDeadException(string message, string cause, DateTime time)
    {
        _messageDetails = message;
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }

    // 重写 Exception.Message 属性
    public override string Message
        => $"汽车错误信息: {_messageDetails}";
}
```

这里，`CarIsDeadException`类维护了一个私有字段（`_messageDetails`），用于表示当前异常的相关数据，该字段可通过自定义构造函数设置。从`Accelerate()`方法中抛出此异常非常简单：只需分配、配置并抛出一个`CarIsDeadException`类型，而非`System.Exception`。

```csharp
// 抛出自定义 CarIsDeadException
public void Accelerate(int delta)
{
    ...
    throw new CarIsDeadException(
        $"{PetName} 已过热！",
        "你的油门踩得太重了", DateTime.Now)
    {
        HelpLink = "http://www.CarsRUs.com",
    };
    ...
}
```

要捕获此传入异常，现在可以更新`catch`作用域以捕获特定的`CarIsDeadException`类型（不过，鉴于`CarIsDeadException`“是一个”`System.Exception`，仍然允许捕获`System.Exception`）。

```csharp
using CustomException;

Console.WriteLine("***** 自定义异常乐趣多 *****\n");
Car myCar = new Car("Rusty", 90);

try
{
    // 触发异常
    myCar.Accelerate(50);
}
catch (CarIsDeadException e)
{
    Console.WriteLine(e.Message);
    Console.WriteLine(e.ErrorTimeStamp);
    Console.WriteLine(e.CauseOfError);
}

Console.ReadLine();
```

现在你已经了解了构建自定义异常的基本过程，是时候在此基础上进一步学习了。

##### 构建自定义异常，第二版

当前的`CarIsDeadException`类型重写了虚拟的`System.Exception.Message`属性以配置自定义错误消息，并提供了两个自定义属性来存储额外数据。但实际上，你并不需要重写虚拟的`Message`属性，因为你可以简单地将传入的消息传递给父类的构造函数，如下所示：

```csharp
public class CarIsDeadException : ApplicationException
{
    public DateTime ErrorTimeStamp { get; set; }
    public string CauseOfError { get; set; }

    public CarIsDeadException() { }

    // 将消息传递给父类构造函数
    public CarIsDeadException(string message, string cause, DateTime time)
        : base(message)
    {
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
}
```

注意，这次你*没有*定义表示消息的字符串变量，也*没有*重写`Message`属性。相反，你只是将参数传递给了基类构造函数。

按照这种设计，自定义异常类不过是一个从`System.ApplicationException`派生的具有唯一名称的类（如果合适的话，可以添加额外属性），没有任何基类重写。如果大多数（甚至全部）自定义异常类都遵循这种简单模式，请不要感到惊讶。很多时候，自定义异常的作用并不一定是提供超出基类继承的功能，而是提供一个*强命名类型*，清晰标识错误的性质，以便客户端可以为不同类型的异常提供不同的处理逻辑。

##### 构建自定义异常，第三版

如果你想构建一个真正严谨规范的自定义异常类，需要确保你的自定义异常满足以下要求：

- 派生自`Exception`/`ApplicationException`
- 定义默认构造函数



• 定义了一个构造函数，用于设置继承的`Message`属性  
• 定义了一个构造函数，用于处理“内部异常”

为了完成对构建自定义异常的探讨，以下是`CarIsDeadException`的最终迭代版本，它涵盖了这些特殊构造函数（属性与之前的示例相同）：

```csharp
public class CarIsDeadException : ApplicationException
{
    private string _messageDetails = String.Empty;

    public DateTime ErrorTimeStamp {get; set;}
    public string CauseOfError {get; set;}

    public CarIsDeadException(){}

    public CarIsDeadException(string cause, DateTime time) : this(cause, time, string.Empty)
    {
    }

    public CarIsDeadException(string cause, DateTime time, string message) :
        this(cause, time, message, null)
    {
    }

    public CarIsDeadException(string cause, DateTime time, string message, System.Exception inner)
        : base(message, inner)
    {
        CauseOfError = cause;
        ErrorTimeStamp = time;
    }
}
```

通过这次对自定义异常的更新，将`Accelerate()`方法更新为以下内容：

```csharp
throw new CarIsDeadException("You have a lead foot",
    DateTime.Now, $"{PetName} has overheated!")
{
    HelpLink = "http://www.CarsRUs.com",
};
```

鉴于构建符合 .NET Core 最佳实践的自定义异常实际上仅因名称而异，你会很高兴地知道 Visual Studio 提供了一个名为`Exception`的代码片段模板，该模板将自动生成一个符合 .NET 最佳实践的新异常类。要激活它，请在编辑器中键入`exc`，然后按 Tab 键（在 Visual Studio 中，按两次 Tab 键）。

#### 处理多个异常

在最简单的形式中，`try`块只有一个`catch`块。但实际上，你经常会遇到`try`块中的语句可能触发*大量*可能异常的情况。创建一个名为`ProcessMultipleExceptions`的新 C# 控制台应用程序项目；将之前`CustomException`示例中的`Car.cs`、`Radio.cs`和`CarIsDeadException.cs`文件复制到新项目中，并相应地更新命名空间名称。

现在，更新`Car`的`Accelerate()`方法，如果传递了无效参数（你可以假定任何小于零的值都是无效参数），则同时抛出一个预定义的基类库`ArgumentOutOfRangeException`。请注意，此异常类的构造函数将违规参数的名称作为第一个字符串，后跟描述错误的消息。

```csharp
// 在继续之前测试无效参数。
public void Accelerate(int delta)
{
    if (delta < 0)
    {
        throw new ArgumentOutOfRangeException(nameof(delta),
            "Speed must be greater than zero");
    }
    ...
}
```

> **注意**：`nameof()`运算符返回一个表示对象名称的字符串，在此示例中为变量`delta`。当需要字符串版本时，这是一种引用 C# 对象、方法和变量的更安全方式。

`catch`逻辑现在可以专门响应每种类型的异常。

```csharp
using ProcessMultipleExceptions;

Console.WriteLine("***** Handling Multiple Exceptions *****\n");

Car myCar = new Car("Rusty", 90);

try
{
    // 触发参数超出范围异常。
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
```

当编写多个`catch`块时，你必须意识到，当抛出异常时，它将由第一个合适的`catch`处理。为了说明“第一个合适的”`catch`的确切含义，假设你通过捕获一个通用的`System.Exception`来改造之前的逻辑，添加一个额外的`catch`作用域，试图处理除`CarIsDeadException`和`ArgumentOutOfRangeException`之外的所有异常，如下所示：

```csharp
// 此代码将无法编译！
Console.WriteLine("***** Handling Multiple Exceptions *****\n");

Car myCar = new Car("Rusty", 90);

try
{
    // 触发参数超出范围异常。
    myCar.Accelerate(-10);
}
catch(Exception e)
{
    // 处理所有其他异常？
    Console.WriteLine(e.Message);
}
```



```csharp
catch (CarIsDeadException e)
{
    Console.WriteLine(e.Message);
}
catch (ArgumentOutOfRangeException e)
{
    Console.WriteLine(e.Message);
}
Console.ReadLine();
```

这段异常处理逻辑会产生编译时错误。问题在于第一个 `catch` 块可以处理从 `System.Exception` 派生的*任何*内容（基于“is-a”关系），包括 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 类型。因此，最后两个 `catch` 块是无法到达的！

需要牢记的经验法则是：确保你的 `catch` 块结构合理，使得第一个 `catch` 捕获最具体的异常（即异常类型继承链中最派生的类型），而最后一个 `catch` 则留给最通用的异常（即给定异常继承链的基类，在本例中为 `System.Exception`）。

因此，如果你想定义一个能处理除 `CarIsDeadException` 和 `ArgumentOutOfRangeException` 之外任何错误的 `catch` 块，可以编写如下代码：

```csharp
// 这段代码可以正常编译。
Console.WriteLine("***** 处理多个异常 *****\n");
Car myCar = new Car("Rusty", 90);
try
{
    // 触发一个参数超出范围的异常。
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
// 这将捕获除 CarIsDeadException 或
// ArgumentOutOfRangeException 之外的任何其他异常。
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadLine();
```

> **注意** 在任何可能的情况下，始终优先捕获特定的异常类，而不是通用的 `System.Exception`。虽然短期内这可能会让事情变得简单（你可能会想：“啊！这能捕获所有我不关心的其他东西。”），但从长远来看，你可能会遇到奇怪的运行时崩溃，因为代码中没有直接处理更严重的错误。请记住，处理 `System.Exception` 的最终 `catch` 块实际上往往非常通用。

##### 通用 catch 语句

C# 还支持一种“通用”的 `catch` 作用域，它不会显式接收由给定成员抛出的异常对象。

```csharp
// 一个通用的 catch。
Console.WriteLine("***** 处理多个异常 *****\n");
Car myCar = new Car("Rusty", 90);
try
{
    myCar.Accelerate(90);
}
catch
{
    Console.WriteLine("发生了不好的事情...");
}
Console.ReadLine();
```

显然，这不是处理异常最有效的方式，因为你无法获取关于所发生错误的有意义数据（例如方法名称、调用堆栈或自定义消息）。尽管如此，C# 确实允许这种结构，当你希望以通用方式处理所有错误时，这会很有帮助。

##### 重新抛出异常

当你捕获一个异常时，`try` 块中的逻辑允许将异常*重新抛出*到调用堆栈中的上一个调用者。为此，只需在 `catch` 块中使用 `throw()`。这会将异常沿着调用逻辑链向上传递，如果你的 `catch` 块只能部分处理当前错误，这会很有帮助。

```csharp
// 推卸责任。
...
try
{
    // 加速汽车逻辑...
}
catch(CarIsDeadException e)
{
    // 对此错误进行部分处理并推卸责任。
    throw;
}
...
```

请注意，在此示例代码中，`CarIsDeadException` 的最终接收者是 .NET 运行时，因为顶级语句重新抛出了该异常。因此，最终用户会看到一个系统提供的错误对话框。通常，你只应将部分处理的异常重新抛给能够更优雅地处理传入异常的调用者。

还要注意，你并没有显式地重新抛出 `CarIsDeadException` 对象，而是使用了不带参数的 `throw()`。你并没有创建一个新的异常对象，只是重新抛出了原始的异常对象（包含其所有原始信息）。这样做可以保留原始目标的上下文。

##### 内部异常




正如你可能猜到的，在处理一个异常时，完全有可能触发另一个异常。例如，假设你在某个`catch`作用域内处理`CarIsDeadException`，并且在此过程中，你试图将堆栈跟踪记录到`C:`驱动器上一个名为`carErrors.txt`的文件中（隐式全局`using`语句允许你访问`System.IO`命名空间及其面向 I/O 的类型）。

```csharp
catch(CarIsDeadException e)
{
    // 尝试在 C 盘打开一个名为 carErrors.txt 的文件。
    FileStream fs = File.Open(@"C:\carErrors.txt", FileMode.Open);
    ...
}
```

现在，如果指定的文件不在`C:`驱动器上，对`File.Open()`的调用将导致`FileNotFoundException`！在本书后面，你将学习关于`System.IO`命名空间的所有内容，届时你将发现如何在尝试打开文件之前，以编程方式确定硬盘上是否存在该文件（从而完全避免异常）。然而，为了专注于异常这一主题，我们假设异常已经发生。

当你在处理另一个异常时遇到异常，最佳实践指出，你应该将新的异常对象记录为初始异常类型的新对象中的“内部异常”。（这听起来有点拗口！）你需要分配一个正在处理的异常的新对象，原因是记录内部异常的唯一方法是通过构造函数参数。请考虑以下代码：

```csharp
// 更新异常处理程序
catch (CarIsDeadException e)
{
    try
    {
        FileStream fs = File.Open(@"C:\carErrors.txt", FileMode.Open);
        ...
    }
    catch (Exception e2)
    {
        // 这会导致编译错误 - InnerException 是只读的
        // e.InnerException = e2;

        // 抛出一个记录新异常以及第一个异常消息的异常。
        throw new CarIsDeadException(e.CauseOfError, e.ErrorTimeStamp, e.Message, e2);
    }
}
```

请注意，在这种情况下，我将`FileNotFoundException`对象作为第四个参数传递给了`CarIsDeadException`构造函数。配置好这个新对象后，你将其抛回调用堆栈给下一个调用者，在这里就是顶级语句。

由于顶级语句之后没有“下一个调用者”来捕获该异常，你将再次看到一个错误对话框。与重新抛出异常的行为类似，记录内部异常通常仅在调用者首先有能力优雅地捕获异常时才有用。如果是这种情况，调用者的`catch`逻辑可以使用`InnerException`属性来提取内部异常对象的详细信息。

## `finally`块

一个`try/catch`作用域也可以定义一个可选的`finally`块。`finally`块的目的是确保一组代码语句*始终*执行，无论是否发生异常（任何类型）。为了说明这一点，假设你希望在退出程序前始终关闭汽车的收音机，无论是否处理了任何异常。

```csharp
Console.WriteLine("***** Handling Multiple Exceptions *****\n");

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
    // 这总是会发生。无论是否异常。
    myCar.CrankTunes(false);
}

Console.ReadLine();
```

如果你没有包含`finally`块，那么如果遇到异常，收音机将不会被关闭（这可能会或可能不会成为问题）。在更真实的场景中，当你需要释放对象、关闭文件或断开与数据库的连接（或任何其他操作）时，`finally`块确保了进行适当清理的位置。

##### 异常过滤器

C# 6 引入了一个新的子句，可以通过`when`关键字放置在`catch`作用域上。当你添加




###### 异常过滤与接口编程

##### 使用 `when` 子句进行异常过滤

通过 `when` 子句，你可以确保 `catch` 块中的语句仅在代码中某个条件为真时执行。该表达式必须求值为布尔值（`true` 或 `false`），可以通过在 `when` 定义中直接使用简单的代码语句，或通过调用代码中的额外方法来获得。简而言之，这种方法允许你为异常逻辑添加“过滤器”。

考虑以下修改后的异常逻辑。我为 `CarIsDeadException` 处理程序添加了 `when` 子句，以确保 `catch` 块永远不会在星期五执行（这是一个牵强的例子，但谁希望自己的汽车在周末前抛锚呢？）。请注意，`when` 子句中的单个布尔语句必须用括号括起来。

```csharp
catch (CarIsDeadException e) when (e.ErrorTimeStamp.DayOfWeek != DayOfWeek.Friday)
{
    // 仅当 when 子句求值为 true 时，才会执行这行新代码。
    Console.WriteLine("Catching car is dead!");
    Console.WriteLine(e.Message);
}
```

虽然这个例子非常牵强，但使用异常过滤器的一个更实际的用途是捕获 `SystemException`。例如，假设你的代码正在将数据保存到数据库，抛出了一个常规异常。通过检查消息和异常数据，你可以根据导致异常的原因创建特定的处理程序。

##### 使用 Visual Studio 调试未处理的异常

Visual Studio 提供了许多工具来帮助你调试未处理的异常。假设你已经将 `Car` 对象的速度提高到超过最大值，但这次没有将调用包装在 `try` 块中。

```csharp
Car myCar = new Car("Rusty", 90);
myCar.Accelerate(100);
```

如果你在 Visual Studio 中启动调试会话（使用 **Debug** ➤ **Start Debugging** 菜单选项），Visual Studio 会在抛出未捕获异常时自动中断。更棒的是，你会看到一个窗口（见图 7-1），显示 `Message` 属性的值。

![图 7-1](img/index-367_1.png)
![图 7-2](img/index-367_2.jpg)

**图 7-1.** 使用 Visual Studio 调试未处理的自定义异常

> **注意** 如果你未能处理 .NET 基类库中方法抛出的异常，Visual Studio 调试器会在调用该问题方法的语句处中断。

如果你点击 **View Detail** 链接，你将找到关于对象状态的详细信息（见图 7-2）。

**图 7-2.** 查看异常详细信息

#### 总结

在本章中，你学习了结构化异常处理的作用。当方法需要向调用者发送错误对象时，它会通过 `throw()` 分配、配置并抛出一个特定的 `System.Exception` 派生类型。调用者可以使用 `C#` 的 `catch` 关键字和可选的 `finally` 作用域来处理任何可能的传入异常。自 C# 6.0 起，增加了使用可选 `when` 关键字创建异常过滤器的能力，而 C# 7 则扩展了可以抛出异常的位置。

当你创建自己的自定义异常时，你最终会创建一个派生自 `System.ApplicationException` 的类类型，这表示从当前正在执行的应用程序抛出的异常。相比之下，派生自 `System.SystemException` 的错误对象表示由 .NET 运行时抛出的关键（且致命）错误。最后但同样重要的是，本章展示了 Visual Studio 中可用于创建自定义异常（遵循 .NET 最佳实践）以及调试异常的各种工具。

---

###### 第 8 章：使用接口

本章通过探讨基于接口的编程主题，在你当前对面向对象开发的理解基础上进行构建。在这里，你将学习如何定义和实现接口，并理解构建支持多种行为的类型的好处。在此过程中，你将研究几个相关主题，例如获取接口引用、实现显式接口以及构建接口层次结构。你还将检查 .NET Core 基类库中定义的几个标准接口。此外，还将介绍 C# 8 中关于接口引入的新特性，包括默认接口方法、静态成员和访问修饰符。正如你将看到的，你的自定义类和结构可以自由实现这些预定义的接口，以支持几种有用的行为，例如对象克隆、对象枚举和对象排序。

#### 理解接口类型

在开始本章之前，请允许我提供 *接口类型* 的正式定义，该定义随着 C# 8.0 的引入而发生了变化。在 C# 8.0 之前，接口只不过是一组命名的 *抽象成员*。回顾第 [6](https://doi.org/10.1007/978-1-4842-7869-7_6) 章，抽象方法是纯协议，因为它们不提供默认实现。接口定义的具体成员取决于它所建模的确切行为。换句话说，接口表达了一个给定的类或结构可能选择支持的 *行为*。此外，正如你将在本章中看到的，一个类或结构可以根据需要支持任意数量的接口，从而（本质上）支持多种行为。

C# 8.0 中引入的默认接口方法特性允许接口方法包含一个实现，该实现可以被实现类覆盖，也可以不被覆盖。本章稍后将详细介绍这一点。

正如你可能猜到的，.NET Core 基类库附带了大量预定义的接口类型，这些接口由各种类和结构实现。例如，正如你将在第 [20](https://doi.org/10.1007/978-1-4842-7869-7_20) 章中看到的，ADO.NET 附带了多个数据提供程序，允许你与特定的数据库管理系统进行通信。因此，在 ADO.NET 下，你有许多连接对象可供选择（`SqlConnection`、`OleDbConnection`、`OdbcConnection` 等）。此外，第三方数据库供应商（以及许多开源项目）提供了 .NET 库来与大量其他数据库（MySQL、Oracle 等）通信，所有这些库都包含实现这些接口的对象。

尽管每个连接类都有唯一的名称，定义在不同的命名空间中，并且（在某些情况下）捆绑在不同的程序集中，但所有连接类都实现了一个名为 `IDbConnection` 的公共接口。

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
    string ConnectionString { get; set; }
    int ConnectionTimeout { get; }
    string Database { get; }
    ConnectionState State { get; }
}
```

> **注意** 按照惯例，.NET 接口名称以大写字母 *I* 为前缀。当你创建自己的自定义接口时，遵循相同的做法被认为是最佳实践。

此时不要关心这些成员的具体细节。只需理解 `IDbConnection` 接口定义了一组所有 ADO.NET 连接类共有的成员。鉴于此，你可以保证每个连接对象都支持诸如 `Open()` 之类的成员。



`Close()`、`CreateCommand()` 等方法。此外，由于接口成员始终是抽象的，每个连接对象都可以自由地以自己独特的方式实现这些方法。

在阅读本书剩余部分的过程中，你将接触到 .NET Core 基类库中提供的数十个接口。如你所见，这些接口可以在你自己的自定义类和结构体上实现，以定义与框架紧密集成的类型。同时，一旦你理解了接口类型的实用性，你肯定会找到构建自己接口的理由。

##### 接口类型与抽象基类

根据你在[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中的学习，接口类型可能看起来有点像抽象基类。回想一下，当一个类被标记为抽象时，它*可以*定义任意数量的抽象成员，以便为所有派生类型提供多态接口。然而，即使一个类确实定义了一组抽象成员，它也可以自由地定义任意数量的构造函数、字段数据、非抽象成员（带有实现）等。接口（在 C# 8.0 之前）*只*包含成员定义。现在，使用 C# 8，接口可以包含成员定义（如抽象成员）、带有默认实现的成员（如虚方法）和静态成员。实际上只有两个真正的区别：接口不能有非静态构造函数，并且一个类可以实现多个接口。关于第二点，稍后会详细介绍。

由抽象父类建立的多态接口有一个主要限制，即*只有派生类型*支持抽象父类定义的成员。然而，在大型软件系统中，开发多个除了 `System.Object` 之外没有共同父类的类层次结构是很常见的。由于抽象基类中的抽象成员仅适用于派生类型，你无法配置不同层次结构中的类型来支持相同的多态接口。首先，创建一个名为 `CustomInterfaces` 的新控制台应用程序项目。将以下抽象类添加到项目中：

```csharp
namespace CustomInterfaces;

public abstract class CloneableType
{
    // 只有派生类型才能支持此
    // “多态接口”。其他层次结构中的类
    // 无法访问此抽象成员。
    public abstract object Clone();
}
```

根据这个定义，只有扩展了 `CloneableType` 的成员才能支持 `Clone()` 方法。如果你创建了一组不扩展此基类的新类，则无法获得此多态接口。另外，请记住 C# 不支持类的多重继承。因此，如果你想创建一个既是 `Car` 又是 `CloneableType` 的 `MiniVan`，你将无法做到。

```csharp
// 不行！C# 中类不支持多重继承。
public class MiniVan : Car, CloneableType
{
}
```

正如你可能猜到的，接口类型可以解决这个问题。一旦定义了接口，它就可以被任何类或结构体实现，无论它们处于哪个层次结构、命名空间或程序集中（使用任何 .NET Core 编程语言编写）。如你所见，接口是*高度*多态的。考虑一下在 `System` 命名空间中定义的标准 .NET Core 接口 `ICloneable`。该接口定义了一个名为 `Clone()` 的单一方法。

```csharp
public interface ICloneable
{
    object Clone();
}
```

如果你检查 .NET Core 基类库，你会发现许多看似无关的类型（`System.Array`、`System.Data.SqlClient.SqlConnection`、`System.OperatingSystem`、`System.String` 等）都实现了这个接口。尽管这些类型没有共同的父类（除了 `System.Object`），但你可以通过 `ICloneable` 接口类型对它们进行多态处理。

首先，清空 `Program.cs` 中的代码并添加以下内容：

```csharp
using CustomInterfaces;

Console.WriteLine("***** 接口初探 *****\n");

CloneableExample();
```



接下来，将名为`CloneMe()`的本地函数添加到顶级语句中。该函数接受一个`ICloneable`接口参数，可接收任何实现了此接口的对象。函数代码如下：

```
static void CloneableExample()
{
    // All of these classes support the ICloneable interface.
    string myStr = "Hello";
    OperatingSystem unixOS = new OperatingSystem(PlatformID.Unix, new Version());

    // Therefore, they can all be passed into a method taking ICloneable.
    CloneMe(myStr);
    CloneMe(unixOS);

    static void CloneMe(ICloneable c)
    {
        // Clone whatever we get and print out the name.
        object theClone = c.Clone();
        Console.WriteLine("Your clone is a: {0}", theClone.GetType().Name);
    }
}
```

运行此应用程序时，每个类的类名会通过从`System.Object`继承的`GetType()`方法打印到控制台。正如将在[第 17 章](https://doi.org/10.1007/978-1-4842-7869-7_17)中详细解释的那样，此方法允许你在运行时了解任何类型的组成。无论如何，上述程序的输出如下所示：

```
***** A First Look at Interfaces *****
Your clone is a: String
Your clone is a: OperatingSystem
```

抽象基类的另一个限制是，*每个派生类型*都必须处理抽象成员集并提供实现。要了解此问题，请回想你在[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中定义的形状层次结构。假设你在`Shape`基类中定义了一个名为`GetNumberOfPoints()`的新抽象方法，该方法允许派生类型返回渲染形状所需的点数。

```
namespace CustomInterfaces;

abstract class Shape
{
    ...
    // Every derived class must now support this method!
    public abstract byte GetNumberOfPoints();
}
```

显然，唯一有点的类是`Hexagon`。但是，通过此更新，*每个*派生类（`Circle`、`Hexagon`和`ThreeDCircle`）现在都必须提供此函数的具体实现，即使这样做毫无意义。同样，接口类型提供了一种解决方案。如果你定义一个表示“具有点”行为的接口，你可以简单地将其插入到`Hexagon`类型中，而保持`Circle`和`ThreeDCircle`不变。

> **注意**：C# 8 中对接口的更改可能是我能回忆起的对现有语言功能最重大的更改。如前所述，新的接口功能使其更接近抽象类的功能，并增加了类实现多个接口的能力。我的建议是谨慎行事并运用常识。仅仅因为你可以做某事并不意味着你应该做。

#### 定义自定义接口

既然你更好地理解了接口类型的整体作用，让我们看一个定义和实现自定义接口的示例。从你在[第 6 章](https://doi.org/10.1007/978-1-4842-7869-7_6)中创建的`Shapes`解决方案中复制`Shape.cs`、`Hexagon.cs`、`Circle.cs`和`ThreeDCircle.cs`文件。完成后，将定义形状相关类型的命名空间重命名为`CustomInterfaces`（只是为了避免在新项目中导入命名空间定义）。现在，将一个名为`IPointy.cs`的新文件插入到你的项目中。

在语法层面上，接口是使用 C#的`interface`关键字定义的。与类不同，接口从不指定基类（甚至不指定`System.Object`；但是，正如你将在本章后面看到的，接口可以指定基接口）。在 C# 8.0 之前，接口的成员从不指定访问修饰符（因为所有接口成员都隐式地为`public`和`abstract`）。在 C# 8.0 中，还可以定义`private`、`internal`、`protected`甚至`static`成员。稍后将详细介绍。为了开始，这里是一个用 C#定义的自定义接口：

```
namespace CustomInterfaces;

// This interface defines the behavior of "having points."
public interface IPointy
{
```



```csharp
// 隐式公开且抽象。
byte GetNumberOfPoints();
}
```

C# 8 中的`接口`不能定义数据字段或非静态构造函数。因此，以下版本的 `IPointy` 将导致各种编译器错误：

```csharp
// 哎呀！错误百出！
public interface IPointy
{
    // 错误！接口不能包含数据字段！
    public int numbOfPoints;
    // 错误！接口不能包含非静态构造函数！
    public IPointy() { numbOfPoints = 0;}
}
```

无论如何，这个初始的 `IPointy` 接口定义了一个单一方法。接口类型还可以定义任意数量的属性原型。例如，我们可以更新 `IPointy` 接口，使其使用一个读写属性（已注释掉）和一个只读属性。`Points` 属性取代了 `GetNumberOfPoints()` 方法。

```csharp
// 将尖角行为表示为只读属性。
public interface IPointy
{
    // 隐式公开且抽象。
    //byte GetNumberOfPoints();
    // 接口中的读写属性如下所示：
    //string PropName { get; set; }
    // 而接口中的只读属性如下所示：
    byte Points { get; }
}
```

**注意** 接口类型还可以包含事件（见第 12 章）和索引器（见第 11 章）的定义。

接口类型本身用处不大，因为你不能像分配类或结构那样分配接口类型。

```csharp
// 哎呀！分配接口类型是非法的。
IPointy p = new IPointy(); // 编译器错误！
```

接口在被类或结构实现之前，并没有多大用处。这里，`IPointy` 是一个表达“具有尖角”行为的接口。思路很简单：形状层次结构中的某些类具有尖角（例如 `Hexagon`），而其他类（例如 `Circle`）则没有。

#### 实现接口

当一个类（或结构）选择通过支持接口来扩展其功能时，它会在类型定义中使用逗号分隔的列表来实现。请注意，直接基类必须是冒号运算符后列出的第一项。当你的类类型直接派生自 `System.Object` 时，你可以自由地仅列出该类支持的接口（一个或多个），因为如果你不另行指定，C# 编译器会将你的类型扩展为派生自 `System.Object`。与此相关的是，鉴于结构始终派生自 `System.ValueType`（见第 4 章），只需在结构定义后直接列出每个接口即可。思考以下示例：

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

需要理解的是，对于不包含默认实现的接口项，实现接口是一个全有或全无的命题。支持类型不能有选择地选择它将实现哪些成员。鉴于 `IPointy` 接口定义了一个单一的只读属性，这并不算太大的负担。但是，如果你正在实现一个定义了十个成员的接口（例如前面提到的 `IDbConnection` 接口），那么该类型现在有责任充实所有十个抽象成员的细节。

对于此示例，插入一个名为 `Triangle` 的新类类型，它“是一个” `Shape` 并支持 `IPointy`。请注意，只读 `Points` 属性（使用表达式主体成员语法实现）的实现只是返回了正确的尖角数量（三个）。

```csharp
namespace CustomInterfaces;

// 名为 Triangle 的新 Shape 派生类。
class Triangle : Shape, IPointy
{
    public Triangle() { }
```



```csharp
public Triangle(string name) : base(name) { }

public override void Draw()
{
    Console.WriteLine("Drawing {0} the Triangle", PetName);
}

// IPointy 实现。
//public byte Points
//{
//    get { return 3; }
//}
public byte Points => 3;
}
```

现在，更新现有的 `Hexagon` 类型，使其也支持 `IPointy` 接口类型。

```csharp
namespace CustomInterfaces;

// Hexagon 现在实现了 IPointy。
class Hexagon : Shape, IPointy
{
    public Hexagon(){ }
    public Hexagon(string name) : base(name){ }

    public override void Draw()
    {
        Console.WriteLine("Drawing {0} the Hexagon", PetName);
    }

    // IPointy 实现。
    public byte Points => 6;
}
```

总结一下目前的内容，图 8-1 所示的 Visual Studio 类图使用流行的“棒棒糖”表示法展示了与 `IPointy` 兼容的类。再次注意，`Circle` 和 `ThreeDCircle` 没有实现 `IPointy`，因为这种行为对这些类来说没有意义。

![](img/index-376_1.jpg)

**图 8-1.** 形状层次结构，现在加入了接口

> **注意** 要在类设计器中显示或隐藏接口名称，请右键单击接口图标，然后选择“折叠”或“展开”选项。

#### 在对象级别调用接口成员

现在你已经拥有了一些支持 `IPointy` 接口的类，接下来的问题是如何与这些新功能进行交互。与给定接口提供的功能进行交互的最直接方式是在对象级别直接调用其成员（前提是接口成员没有显式实现；更多细节请参见后面的“显式接口实现”部分）。

例如，考虑以下代码：

```csharp
using CustomInterfaces;

Console.WriteLine("***** 接口的乐趣 *****\n");

// 调用由 IPointy 定义的 Points 属性。
Hexagon hex = new Hexagon();
Console.WriteLine("Points: {0}", hex.Points);

Console.ReadLine();
```

在这种情况下，这种方法运行良好，因为你已经知道 `Hexagon` 类型实现了所讨论的接口，因此它拥有一个 `Points` 属性。然而，在其他时候，你可能无法确定某个给定类型支持哪些接口。例如，假设你有一个包含 50 个 `Shape` 兼容类型的数组，其中只有部分类型支持 `IPointy`。显然，如果你尝试在一个未实现 `IPointy` 的类型上调用 `Points` 属性，将会收到一个错误。那么，如何动态地确定一个类或结构是否支持正确的接口呢？

在运行时确定一个类型是否支持特定接口的一种方法是使用显式强制转换。如果该类型不支持所请求的接口，你将收到一个 `InvalidCastException`。为了优雅地处理这种可能性，可以使用结构化异常处理，如下例所示：

```csharp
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
```

虽然你可以使用 `try/catch` 逻辑并寄希望于一切顺利，但最理想的做法是在调用接口成员之前先确定哪些接口是受支持的。让我们看看两种实现方法。

##### 获取接口引用：`as` 关键字

你可以使用第 [6](https://doi.org/10.1007/978-1-4842-7869-7_6) 章中介绍的 `as` 关键字来确定某个给定类型是否支持某个接口。如果该对象可以被视为指定的接口，你将获得一个指向该接口的引用。如果不能，你将收到一个 `null` 引用。因此，在继续操作之前，务必检查是否为 `null` 值。

```csharp
// 我们可以将 hex2 视为 IPointy 吗？
Hexagon hex2 = new Hexagon("Peter");
IPointy itfPt2 = hex2 as IPointy;
if(itfPt2 != null)
{
    Console.WriteLine("Points: {0}", itfPt2.Points);
}
else
{
    Console.WriteLine("哎呀！没有尖角...");
}
Console.ReadLine();
```



注意：当你使用`as`关键字时，无需使用`try/catch`逻辑；如果引用不为`null`，你就知道你在调用一个有效的接口引用。

###### 第 8 章 使用接口

### 获取接口引用：`is`关键字（更新至 7.0）

你也可以使用`is`关键字（首次在第 6 章讨论）来检查是否实现了某个接口。如果所讨论的对象与指定的接口不兼容，则返回`false`。如果你在语句中提供了一个变量名，则类型会被赋值给该变量，从而无需进行类型检查和强制转换。前面的示例如下更新：

```
Console.WriteLine("***** Fun with Interfaces *****\n");

...

if(hex2 is IPointy itfPt3)
{
    Console.WriteLine("Points: {0}", itfPt3.Points);
}
else
{
    Console.WriteLine("OOPS! Not pointy...");
}

Console.ReadLine();
```

##### 默认实现（新特性 8.0）

如前所述，C# 8.0 为接口方法和属性增加了提供默认实现的能力。添加一个名为`IRegularPointy`的新接口，用于表示规则多边形。代码如下所示：

```
namespace CustomInterfaces;

interface IRegularPointy : IPointy
{
    int SideLength { get; set; }
    int NumberOfSides { get; set; }
    int Perimeter => SideLength * NumberOfSides;
}
```

向项目中添加一个名为`Square.cs`的新类，继承`Shape`基类，并实现`IRegularPointy`接口，如下所示：

```
namespace CustomInterfaces;

class Square: Shape, IRegularPointy
{
    public Square() { }
    public Square(string name) : base(name) { }

    //Draw 来自 Shape 基类
    public override void Draw()
    {
        Console.WriteLine("Drawing a square");
    }

    //这来自 IPointy 接口
    public byte Points => 4;

    //这些来自 IRegularPointy 接口
    public int SideLength { get; set; }
    public int NumberOfSides { get; set; }

    //注意：Perimeter 属性未实现
}
```

这里我们无意中引入了使用接口默认实现的第一个“陷阱”。在`IRegularPointy`接口上定义的`Perimeter`属性，并未在`Square`类中定义，因此无法通过`Square`的实例访问。要查看效果，请创建一个新的`Square`类实例，并将相关值输出到控制台，如下所示：

```
Console.WriteLine("\n***** Fun with Interfaces *****\n");

...

var sq = new Square("Boxy")
{NumberOfSides = 4, SideLength = 4};

sq.Draw();

//这行代码无法编译
//Console.WriteLine($"{sq.PetName} has {sq.NumberOfSides} of length {sq.SideLength} and a perimeter of {sq.Perimeter}");
```

相反，必须将`Square`实例显式转换为`IRegularPointy`接口（因为实现位于该接口中），然后才能访问`Perimeter`属性。将代码更新为以下内容：

```
Console.WriteLine($"{sq.PetName} has {sq.NumberOfSides} of length {sq.SideLength} and a perimeter of {((IRegularPointy)sq).Perimeter}");
```

解决此问题的一种方法是始终针对类型的接口进行编码。将`Square`实例的定义从`Square`更改为`IRegularPointy`，如下所示：

```
IRegularPointy sq = new Square("Boxy") {NumberOfSides = 4, SideLength = 4};
```

这种方法（在我们的例子中）的问题在于，`Draw()`方法和`PetName`属性并未在接口上定义，从而导致编译错误。

虽然这是一个简单的例子，但它确实展示了默认接口存在的问题之一。在代码中使用此功能之前，请务必衡量调用代码必须知道实现位置所带来的影响。

##### 静态构造函数和成员（新特性 8.0）

C# 8.0 对接口的另一个新增功能是能够拥有静态构造函数和成员，它们的功能与类定义上的静态成员相同，但定义在接口上。使用一个示例静态属性和一个静态构造函数更新`IRegularPointy`接口。

```
interface IRegularPointy : IPointy
{
    int SideLength { get; set; }
```

```csharp
int NumberOfSides { get; set; }

int Perimeter => SideLength * NumberOfSides;
```

###### 第 8 章：使用接口

```csharp
// C# 8 中也允许使用静态成员
static string ExampleProperty { get; set; }

static IRegularPointy() => ExampleProperty = "Foo";
```

静态构造函数必须无参，且只能访问静态属性和方法。要访问接口的静态属性，请将以下代码添加到顶级语句中：

```csharp
Console.WriteLine($"示例属性: {IRegularPointy.ExampleProperty}");

IRegularPointy.ExampleProperty = "已更新";

Console.WriteLine($"示例属性: {IRegularPointy.ExampleProperty}");
```

请注意，静态属性必须通过接口调用，而不能通过实例变量调用。

#### 接口作为参数

由于接口是有效类型，你可以构造以接口为参数的方法，正如本章前面的 `CloneMe()` 方法所示。在当前示例中，假设你定义了另一个名为 `IDraw3D` 的接口。

```csharp
namespace CustomInterfaces;

// 模拟以惊艳的 3D 效果渲染类型的能力。
public interface IDraw3D
{
    void Draw3D();
}
```

接下来，假设你的三个形状中的两个（`ThreeDCircle` 和 `Hexagon`）已配置为支持此新行为。

```csharp
// Circle 支持 IDraw3D。
class ThreeDCircle : Circle, IDraw3D
{
    ...
    public void Draw3D()
        => Console.WriteLine("正在以 3D 方式绘制圆形！");
}

// Hexagon 支持 IPointy 和 IDraw3D。
class Hexagon : Shape, IPointy, IDraw3D
{
    ...
    public void Draw3D()
        => Console.WriteLine("正在以 3D 方式绘制六边形！");
}
```

图 8-2 展示了更新后的 Visual Studio 类图。

![图 8-2](img/index-381_1.jpg)

**图 8-2.** 更新后的形状层次结构

如果现在定义一个以 `IDraw3D` 接口为参数的方法，你可以有效地传入任何实现了 `IDraw3D` 的对象。如果尝试传入不支持所需接口的类型，则会收到编译时错误。请考虑在 `Program.cs` 文件中定义的以下方法：

```csharp
// 我会绘制任何支持 IDraw3D 的对象。
static void DrawIn3D(IDraw3D itf3d)
{
    Console.WriteLine("-> 正在绘制 IDraw3D 兼容类型");
    itf3d.Draw3D();
}
```

现在，你可以测试 `Shape` 数组中的某个项是否支持此新接口，如果支持，则将其传入 `DrawIn3D()` 方法进行处理。

```csharp
Console.WriteLine("***** 接口乐趣多 *****\n");
...
Shape[] myShapes = { new Hexagon(), new Circle(),
    new Triangle("Joe"), new Circle("JoJo") };

for(int i = 0; i < myShapes.Length; i++)
{
    // 我能以 3D 方式绘制你吗？
    if (myShapes[i] is IDraw3D s)
    {
        DrawIn3D(s);
    }
}
```

以下是更新后应用程序的输出。请注意，只有 `Hexagon` 对象以 3D 方式输出，因为 `Shape` 数组中的其他成员未实现 `IDraw3D` 接口。

```
***** 接口乐趣多 *****
...
-> 正在绘制 IDraw3D 兼容类型
正在以 3D 方式绘制六边形！
```

#### 接口作为返回值

接口也可以用作方法返回值。例如，你可以编写一个方法，该方法接收 `Shape` 对象数组，并返回对第一个支持 `IPointy` 的项的引用。

```csharp
// 此方法返回数组中第一个实现 IPointy 的对象。
static IPointy FindFirstPointyShape(Shape[] shapes)
{
    foreach (Shape s in shapes)
    {
        if (s is IPointy ip)
        {
            return ip;
        }
    }
    return null;
}
```

你可以按如下方式与此方法交互：

```csharp
Console.WriteLine("***** 接口乐趣多 *****\n");
...
// 创建一个形状数组。
Shape[] myShapes = { new Hexagon(), new Circle(),
    new Triangle("Joe"), new Circle("JoJo")};

// 获取第一个尖角物品。
IPointy firstPointyItem = FindFirstPointyShape(myShapes);

// 为安全起见，使用 null 条件运算符。
Console.WriteLine("该物品有 {0} 个尖角",
    firstPointyItem?.Points);
```

#### 接口类型数组

回想一下，同一个接口可以被多种类型实现，即使它们不在同一个类层次结构中，并且除了 `System.Object` 之外没有共同的父类。这可以产生一些强大的编程结构。例如，假设你在当前项目中开发了三个新的类类型，分别模拟厨房用具（通过 `Knife` 和 `Fork` 类）和另一个模拟园艺设备（如 `PitchFork`）。类的相关代码如下所示，更新后的类图如图 8-3 所示：

```csharp
// Fork.cs
namespace CustomInterfaces;

class Fork : IPointy
{
    public byte Points => 4;
}

// PitchFork.cs
namespace CustomInterfaces;

class PitchFork : IPointy
{
    public byte Points => 3;
}

// Knife.cs
namespace CustomInterfaces;

class Knife : IPointy
{
    public byte Points => 1;
}
```

![图 8-3](img/index-383_1.jpg)

**图 8-3.** 回想一下，接口可以“插入”到类层次结构中任何部分的任何类型中。

如果你定义了 `PitchFork`、`Fork` 和 `Knife` 类型，现在可以定义一个 `IPointy` 兼容对象的数组。鉴于这些成员都支持相同的接口，你可以遍历该数组，并将每个项视为 `IPointy` 兼容对象，而不管类层次结构的整体多样性如何。

![IPointy 数组](img/index-384_1.png)

```csharp
...
// 此数组只能包含实现 IPointy 接口的类型。
IPointy[] myPointyObjects = {new Hexagon(), new Knife(),
    new Triangle(), new Fork(), new PitchFork()};

foreach(IPointy i in myPointyObjects)
{
    Console.WriteLine("对象有 {0} 个尖角。", i.Points);
}

Console.ReadLine();
```

为了强调此示例的重要性，请记住：当你拥有一个给定接口的数组时，该数组可以包含任何实现该接口的类或结构。

#### 使用 Visual Studio 或 Visual Studio Code 实现接口

尽管基于接口的编程是一种强大的技术，但实现接口可能需要大量的输入工作。由于接口是一组命名的抽象成员，你需要为支持该行为的*每个*类型输入并实现*每个*接口方法的定义和实现。因此，如果你想支持一个定义了总共五个方法和三个属性的接口，你需要处理所有八个成员（否则你将收到编译器错误）。

如你所愿，Visual Studio 和 Visual Studio Code 都支持各种工具，使实现接口的任务不那么繁重。通过一个简单的测试，在当前项目中插入一个名为 `PointyTestClass` 的最终类。当你向类类型添加诸如 `IPointy`（或任何接口）之类的接口时，你可能已经注意到，当你完成输入接口名称时（或者当你在代码窗口中将鼠标光标悬停在接口名称上时），Visual Studio 和 Visual Studio Code 都会添加一个灯泡，也可以通过 `Ctrl+.`（句点）键组合调用。当你单击灯泡时，将出现一个下拉列表，允许你实现该接口（见图 8-4 和图 8-5）。

![图 8-4](img/index-385_1.jpg)

**图 8-4.** 使用 Visual Studio Code 自动实现接口

![图 8-5](img/index-385_2.jpg)

**图 8-5.** 使用 Visual Studio 自动实现接口

请注意，你看到了两个选项，第二个选项（显式接口实现）将在下一节中介绍。暂时选择第一个选项，你将看到 Visual Studio/Visual Studio Code 生成了供你更新的存根代码。（请注意，默认实现会抛出 `System.NotImplementedException`，显然可以将其删除。）

```csharp
namespace CustomInterfaces;

class PointyTestClass : IPointy
{
    public byte Points => throw new NotImplementedException();
}
```


■ **注意** Visual Studio / Visual Studio Code 也支持提取接口重构，可通过快速操作菜单中的 `Extract interface` 选项使用。这允许你从现有类定义中提取出新的接口定义。例如，你可能在编写类的过程中突然意识到可以将行为泛化为接口（从而为替代实现提供可能性）。

#### 显式接口实现

如本章前面所述，一个类或结构可以实现任意数量的接口。因此，你始终有可能实现包含相同成员的接口，从而需要处理名称冲突。为了说明解决此问题的各种方式，请创建一个名为 `InterfaceNameClash` 的新控制台应用程序项目。现在设计三个接口，分别代表实现类型可以输出其内容的不同位置。

```csharp
namespace InterfaceNameClash;

// 将图像绘制到窗体。
public interface IDrawToForm
{
    void Draw();
}

namespace InterfaceNameClash;

// 绘制到内存缓冲区。
public interface IDrawToMemory
{
    void Draw();
}

namespace InterfaceNameClash;

// 渲染到打印机。
public interface IDrawToPrinter
{
    void Draw();
}
```

请注意，每个接口都定义了一个名为 `Draw()` 的方法，且签名完全相同。如果你现在希望在一个名为 `Octagon` 的类类型上支持所有这些接口，编译器将允许以下定义：

```csharp
namespace InterfaceNameClash;

class Octagon : IDrawToForm, IDrawToMemory, IDrawToPrinter
{
    public void Draw()
    {
        // 共享的绘制逻辑。
        Console.WriteLine("绘制八边形...");
    }
}
```

尽管代码可以顺利编译，但确实存在一个潜在问题。简而言之，为 `Draw()` 方法提供单一实现，无法让你根据从 `Octagon` 对象获取的接口来采取不同的操作。例如，无论你获取哪个接口，以下代码都将调用相同的 `Draw()` 方法：

```csharp
using InterfaceNameClash;

Console.WriteLine("***** 有趣的接口名称冲突 *****\n");

Octagon oct = new Octagon();

// 这两种调用都会调用
// 相同的 Draw() 方法！
// 如果不需要稍后使用接口变量，可使用简写表示法。
((IDrawToPrinter)oct).Draw();

// 也可以使用 "is" 关键字。
if (oct is IDrawToMemory dtm)
{
    dtm.Draw();
}

Console.ReadLine();
```

显然，将图像渲染到窗口所需的代码与将图像渲染到网络打印机或内存区域所需的代码截然不同。当你实现多个具有相同成员的接口时，可以使用*显式接口实现*语法来解决此类名称冲突。请考虑对 `Octagon` 类型进行以下更新：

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

如你所见，在显式实现接口成员时，通用模式如下：

```
返回类型 接口名称.方法名(参数){}
```

请注意，使用此语法时，无需提供访问修饰符；显式实现的成员自动为私有。例如，以下语法是非法的：

```csharp
// 错误！没有访问修饰符！
public void IDrawToForm.Draw()
{
    Console.WriteLine("绘制到窗体...");
}
```

由于显式实现的成员始终是隐式私有的，因此这些成员不再



```markdown
`available` 在对象层级上不可见。实际上，如果你对 `Octagon` 类型应用点运算符，你会发现 IntelliSense 不会显示任何 `Draw()` 成员。正如预期的那样，你必须使用显式强制转换才能访问所需的功能。顶层语句中的先前代码已经使用了显式强制转换，因此它可以与显式接口一起使用。

```csharp
Console.WriteLine("***** 接口名称冲突的乐趣 *****\n");

Octagon oct = new Octagon();

// 现在我们必须使用强制转换来访问 Draw()
// 成员。
IDrawToForm itfForm = (IDrawToForm)oct;
itfForm.Draw();

// 如果以后不需要使用接口变量，可以使用简写符号。
((IDrawToPrinter)oct).Draw();

// 也可以使用 "is" 关键字。
if (oct is IDrawToMemory dtm)
{
    dtm.Draw();
}

Console.ReadLine();
```

虽然这种语法在解决名称冲突时非常有用，但你也可以使用显式接口实现来简单地将更“高级”的成员隐藏在对象层级之外。这样，当对象用户应用点运算符时，用户将只看到类型整体功能的一个子集。然而，那些需要更高级行为的用户可以通过显式强制转换来提取所需的接口。

#### 设计接口层次结构

接口可以按接口层次结构进行排列。与类层次结构类似，当一个接口扩展现有接口时，它会继承父接口（或多个父接口）定义的抽象成员。在 C# 8 之前，派生接口从不继承真正的实现。相反，派生接口只是通过添加额外的抽象成员来扩展其自身的定义。在 C# 8 中，派生接口既继承默认实现，也扩展定义，并可能添加新的默认实现。

当你想要扩展现有接口的功能而不破坏现有代码库时，接口层次结构会非常有用。为了说明这一点，创建一个名为 `InterfaceHierarchy` 的新控制台应用程序项目。现在，让我们设计一组新的以渲染为中心的接口，使得 `IDrawable` 成为家族树的根。

```csharp
namespace InterfaceHierarchy;

public interface IDrawable
{
    void Draw();
}
```

鉴于 `IDrawable` 定义了一个基本的绘制行为，你现在可以创建一个派生接口，该接口通过添加以修改格式进行渲染的能力来扩展此接口。示例如下：

```csharp
namespace InterfaceHierarchy;

public interface IAdvancedDraw : IDrawable
{
    void DrawInBoundingBox(int top, int left, int bottom, int right);
    void DrawUpsideDown();
}
```

根据此设计，如果一个类要实现 `IAdvancedDraw`，那么它现在需要实现继承链中定义的每个成员（具体来说，是 `Draw()`、`DrawInBoundingBox()` 和 `DrawUpsideDown()` 方法）。

```csharp
namespace InterfaceHierarchy;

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

现在，当你使用 `BitmapImage` 时，你可以在对象层级调用每个方法（因为它们都是公共的），也可以通过强制转换显式提取对每个受支持接口的引用。

```csharp
using InterfaceHierarchy;

Console.WriteLine("***** 简单的接口层次结构 *****");

// 从对象层级调用。
BitmapImage myBitmap = new BitmapImage();
myBitmap.Draw();
myBitmap.DrawInBoundingBox(10, 10, 100, 150);
myBitmap.DrawUpsideDown();

// 显式获取 IAdvancedDraw。
if (myBitmap is IAdvancedDraw iAdvDraw)
{
    iAdvDraw.DrawUpsideDown();
}

Console.ReadLine();
```

## 具有默认实现的接口层次结构（C# 8.0 新特性）

当接口层次结构也包含默认实现时，下游接口可以选择继承基接口的实现，或者创建新的默认实现。将 `IDrawable` 接口更新为以下内容：

```csharp
public interface IDrawable
{
```



`void Draw();`

`int TimeToDraw() => 5;`

# 第 8 章 ■ 使用接口

接下来，将顶级语句更新为以下内容：

```csharp
Console.WriteLine("***** 简单接口层次结构 *****");
...
if (myBitmap is IAdvancedDraw iAdvDraw)
{
    iAdvDraw.DrawUpsideDown();
    Console.WriteLine($"绘制时间: {iAdvDraw.TimeToDraw()}");
}
Console.ReadLine();
```

这段代码不仅能编译通过，还会为 `TimeToDraw()` 方法输出值 5。这是因为默认实现会自动传递给派生接口。将 `BitMapImage` 转换为 `IAdvancedDraw` 接口后，即可访问 `TimeToDraw()` 方法，尽管 `BitMapImage` 实例本身无法访问该默认实现。要验证这一点，请输入以下代码并观察编译错误：

```csharp
// 这行代码无法编译
myBitmap.TimeToDraw();
```

如果下游接口想要提供自己的默认实现，则必须隐藏上游的实现。例如，如果 `IAdvancedDraw TimeToDraw()` 方法需要 15 个单位时间绘制，请将接口更新为以下定义：

```csharp
public interface IAdvancedDraw : IDrawable
{
    void DrawInBoundingBox(
        int top, int left, int bottom, int right);
    void DrawUpsideDown();
    new int TimeToDraw() => 15;
}
```

当然，`BitMapImage` 类也可以自由实现 `TimeToDraw()` 方法。与 `IAdvancedDraw TimeToDraw()` 方法不同，该类只需**实现**该方法，而无需隐藏它。

```csharp
public class BitmapImage : IAdvancedDraw
{
    ...
    public int TimeToDraw() => 12;
}
```

当将 `BitmapImage` 实例转换为 `IAdvancedDraw` 或 `IDrawable` 接口时，实例上的方法仍会被执行。将以下代码添加到顶级语句中：

```csharp
// 始终调用实例上的方法：
Console.WriteLine("***** 调用已实现的 TimeToDraw *****");
Console.WriteLine($"绘制时间: {myBitmap.TimeToDraw()}");
Console.WriteLine($"绘制时间: {((IDrawable) myBitmap).TimeToDraw()}");
Console.WriteLine($"绘制时间: {((IAdvancedDraw) myBitmap).TimeToDraw()}");
```

以下是输出结果：

```
***** 简单接口层次结构 *****
...
***** 调用已实现的 TimeToDraw *****
绘制时间: 12
绘制时间: 12
绘制时间: 12
```

## 接口类型的多重继承

与类类型不同，接口可以扩展多个基接口，这使您能够设计出强大而灵活的抽象。创建一个名为 `MiInterfaceHierarchy` 的新控制台应用程序项目。以下是另一组接口集合，它们模拟了各种渲染和形状抽象。请注意，`IShape` 接口同时扩展了 `IDrawable` 和 `IPrintable`。

```csharp
//IDrawable.cs
namespace MiInterfaceHierarchy;

// 接口类型的多重继承是完全可行的。
interface IDrawable
{
    void Draw();
}

//IPrintable.cs
namespace MiInterfaceHierarchy;

interface IPrintable
{
    void Print();
    void Draw(); // <-- 注意此处可能存在的名称冲突！
}

//IShape.cs
namespace MiInterfaceHierarchy;

// 多重接口继承。没问题！
interface IShape : IDrawable, IPrintable
{
    int GetNumberOfSides();
}
```

图 8-6 展示了当前的接口层次结构。

![图 8-6](img/index-392_1.png)

**图 8-6.** 与类不同，接口可以扩展多个接口类型

此时，关键问题来了：“如果一个类支持 `IShape`，它需要实现多少个方法？”答案是：视情况而定。如果您想提供 `Draw()` 方法的简单实现，则只需提供三个成员，如下面的 `Rectangle` 类型所示：

```csharp
namespace MiInterfaceHierarchy;

class Rectangle : IShape
{
    public int GetNumberOfSides() => 4;
    public void Draw() => Console.WriteLine("正在绘制...");
    public void Print() => Console.WriteLine("正在打印...");
}
```

如果您希望为每个 `Draw()` 方法提供特定的实现（在这种情况下这最有意义），则可以使用显式接口实现来解决名称冲突，如下面的 `Square` 类型所示：

```csharp
namespace MiInterfaceHierarchy;

class Square : IShape
{
```


```csharp
// 使用显式实现来处理成员名称冲突。

void IPrintable.Draw()
{
    // 绘制到打印机……
}

void IDrawable.Draw()
{
    // 绘制到屏幕……
}

public void Print()
{
    // 打印……
}

public int GetNumberOfSides() => 4;
```

###### 第 8 章：使用接口

理想情况下，此时你应该对使用 C# 语法定义和实现自定义接口的过程更加得心应手了。说实话，基于接口的编程需要一段时间才能熟练掌握，所以如果你现在仍然有些困惑，这完全是正常反应。

但请注意，接口是 .NET Core 框架的一个基本方面。无论你正在开发哪种类型的应用程序（基于 Web 的、桌面 GUI、数据访问库等），使用接口都将是开发过程的一部分。总结到目前为止的内容，请记住，接口在以下情况下非常有用：

-   你有一个单一层次结构，其中只有一部分派生类型支持共同行为。
-   你需要建模一种跨多个层次结构发现的共同行为，而这些层次结构除了 `System.Object` 之外没有共同的父类。

现在你已经深入了解了构建和实现自定义接口的具体细节，本章的其余部分将研究 .NET Core 基类库中包含的几个预定义接口。你将看到，可以在自定义类型上实现标准的 .NET Core 接口，以确保它们无缝集成到框架中。

### `IEnumerable` 和 `IEnumerator` 接口

为了开始研究实现现有 .NET Core 接口的过程，我们首先来看一下 `IEnumerable` 和 `IEnumerator` 的作用。回想一下，C# 支持一个名为 `foreach` 的关键字，它允许你遍历任何数组类型的内容。

```csharp
// 遍历项目数组。
int[] myArrayOfInts = {10, 20, 30, 40};
foreach(int i in myArrayOfInts)
{
    Console.WriteLine(i);
}
```

虽然看起来只有数组类型可以使用此结构，但事实是，任何支持名为 `GetEnumerator()` 方法的类型都可以被 `foreach` 结构评估。为了说明这一点，首先创建一个名为 `CustomEnumerator` 的新控制台应用程序项目。接下来，将第 [7](https://doi.org/10.1007/978-1-4842-7869-7_7) 章 `SimpleException` 示例中定义的 `Car.cs` 和 `Radio.cs` 文件复制到新项目中。确保将类的命名空间更新为 `CustomEnumerator`。

现在，插入一个名为 `Garage` 的新类，该类在 `System.Array` 中存储一组 `Car` 对象。

```csharp
using System.Collections;

namespace CustomEnumerator;

// Garage 包含一组 Car 对象。
public class Garage
{
    private Car[] carArray = new Car[4];

    // 启动时填充一些 Car 对象。
    public Garage()
    {
        carArray[0] = new Car("Rusty", 30);
        carArray[1] = new Car("Clunker", 55);
        carArray[2] = new Car("Zippy", 30);
        carArray[3] = new Car("Fred", 30);
    }
}
```

理想情况下，使用 `foreach` 结构遍历 `Garage` 对象的子项会很方便，就像遍历数据值数组一样。将 `Program.cs` 文件更新为以下内容：

```csharp
using System.Collections;
using CustomEnumerator;

// 这看起来合理……
Console.WriteLine("***** 使用 IEnumerable / IEnumerator 的乐趣 *****\n");
Garage carLot = new Garage();

// 遍历集合中的每辆车？
foreach (Car c in carLot)
{
    Console.WriteLine("{0} 正以 {1} MPH 的速度行驶",
        c.PetName, c.CurrentSpeed);
}

Console.ReadLine();
```

遗憾的是，编译器会通知你，`Garage` 类没有实现名为 `GetEnumerator()` 的方法。此方法由 `IEnumerable` 接口正式定义，该接口位于 `System.Collections` 命名空间中。

> **注意：** 在第 [10](https://doi.org/10.1007/978-1-4842-7869-7_10) 章中，你将了解泛型和 `System.Collections.Generic` 命名空间的作用。你将看到，该命名空间包含 `IEnumerable`/`IEnumerator` 的泛型版本，它们提供了一种更类型安全的方式来遍历项目。
```


支持此行为的类或结构表明它们可以将包含的项暴露给调用者（在此示例中，即`foreach`关键字本身）。以下是此标准接口的定义：

```csharp
// This interface informs the caller
// that the object's items can be enumerated.
public interface IEnumerable
{
    IEnumerator GetEnumerator();
}
```

如你所见，`GetEnumerator()`方法返回对另一个名为`System.Collections.IEnumerator`的接口的引用。此接口提供了基础设施，允许调用者遍历`IEnumerable`兼容容器所包含的内部对象。

```csharp
// This interface allows the caller to
// obtain a container's items.
public interface IEnumerator
{
    bool MoveNext(); // Advance the internal position of the cursor.
    object Current { get; } // Get the current item (read-only property).
    void Reset(); // Reset the cursor before the first member.
}
```

如果你想更新`Garage`类型以支持这些接口，你可以选择走一条漫长的道路，手动实现每个方法。虽然你当然可以自由提供`GetEnumerator()`、`MoveNext()`、`Current`和`Reset()`的自定义版本，但有一种更简单的方法。由于`System.Array`类型（以及许多其他集合类）已经实现了`IEnumerable`和`IEnumerator`，你可以简单地将请求委托给`System.Array`，如下所示（注意，你需要在代码文件中导入`System.Collections`命名空间）：

```csharp
using System.Collections;

namespace CustomEnumerator;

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

    // Return the array object's IEnumerator.
    public IEnumerator GetEnumerator()
        => carArray.GetEnumerator();
}
```

更新`Garage`类型后，你就可以在 C#的`foreach`结构中安全地使用该类型。此外，由于`GetEnumerator()`方法已被公开定义，对象用户也可以与`IEnumerator`类型进行交互。

```csharp
// Manually work with IEnumerator.
IEnumerator carEnumerator = carLot.GetEnumerator();
carEnumerator.MoveNext();
Car myCar = (Car)i.Current;
Console.WriteLine("{0} is going {1} MPH", myCar.PetName, myCar.CurrentSpeed);
```

然而，如果你更倾向于对对象层隐藏`IEnumerable`的功能，只需使用显式接口实现即可。

```csharp
// Return the array object's IEnumerator.
IEnumerator IEnumerable.GetEnumerator()
    => return carArray.GetEnumerator();
```

通过这样做，普通对象用户将找不到`Garage`的`GetEnumerator()`方法，而`foreach`结构在必要时会在后台获取该接口。

## 使用`yield`关键字构建迭代器方法

还有一种替代方法，可以通过*迭代器*构建与`foreach`循环配合使用的类型。简单来说，*迭代器*是一个成员，它指定了当被`foreach`处理时，容器内部项应如何返回。为了说明这一点，创建一个名为`CustomEnumeratorWithYield`的新控制台应用程序项目，并从之前的示例中插入`Car`、`Radio`和`Garage`类型（同样，将命名空间定义重命名为当前项目）。现在，按如下方式改造当前的`Garage`类型：

```csharp
public class Garage : IEnumerable
{
    ...
    // Iterator method.
    public IEnumerator GetEnumerator()
    {
        foreach (Car c in carArray)
        {
            yield return c;
        }
    }
}
```

请注意，`GetEnumerator()`的这个实现使用内部的`foreach`逻辑遍历子项，并使用`yield return`语法将每个`Car`返回给调用者。`yield`关键字用于指定要返回给调用者`foreach`结构的值（或值）。当遇到`yield return`语句时，容器中的当前位置会被存储，并且下次调用迭代器时，执行会从该位置重新开始。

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

在此实现中，请注意`GetEnumerator()`方法在每次传递时都显式地向调用者返回一个新值。对于此示例来说，这样做意义不大，因为如果你向`carArray`成员变量添加更多对象，你的`GetEnumerator()`方法将不同步。然而，当你想要从方法中返回局部数据以供`foreach`语法处理时，这种语法可能会很有用。

## 使用局部函数进行守卫子句（C# 7.0 新特性）

`GetEnumerator()`方法中的代码在第一次迭代项（或访问任何元素）之前不会执行。这意味着如果在`yield`语句之前出现异常，它不会在方法首次调用时抛出，而只会在首次调用`MoveNext()`时抛出。

为了测试这一点，将`GetEnumerator`方法更新为：

```csharp
public IEnumerator GetEnumerator()
{
    // This will not get thrown until MoveNext() is called
    throw new Exception("This won't get called");
    foreach (Car c in carArray)
    {
        yield return c;
    }
}
```

如果你像这样调用该函数并且*不做其他任何事情*，异常将永远不会被抛出：

```csharp
using System.Collections;
...
Console.WriteLine("***** Fun with the Yield Keyword *****\n");
Garage carLot = new Garage();
IEnumerator carEnumerator = carLot.GetEnumerator();
Console.ReadLine();
```

直到调用`MoveNext()`时，代码才会执行，并且异常才会被抛出。根据程序的需求，这可能完全没问题。但也可能不行。你的`GetEnumerator`方法可能有一个*守卫子句*，需要在方法首次调用时执行。例如，假设列表是从数据库收集的。你可能希望在*调用*方法时检查数据库连接是否可以打开，而不是在迭代列表时。或者你可能想检查迭代器方法（将在下一节介绍）的输入参数的有效性。

回顾第[4 章](https://doi.org/10.1007/978-1-4842-7869-7_4)中 C# 7 的局部函数特性；局部函数是其他函数内部的私有函数。通过将`yield return`移入一个局部函数，并从方法主体返回该局部函数，顶层语句（在返回局部函数之前）中的代码会立即执行。

局部函数在调用`MoveNext()`时执行。

将方法更新为：

```csharp
public IEnumerator GetEnumerator()
{
    // This will get thrown immediately
    throw new Exception("This will get called");
    return ActualImplementation();

    // this is the local function and the actual IEnumerator implementation
    IEnumerator ActualImplementation()
    {
        foreach (Car c in carArray)
        {
            yield return c;
        }
    }
}
```

通过将调用代码更新为以下内容来测试这一点：

```csharp
Console.WriteLine("***** Fun with the Yield Keyword *****\n");
Garage carLot = new Garage();
try
{
    // Error at this time
    var carEnumerator = carLot.GetEnumerator();
}
catch (Exception e)
{
    Console.WriteLine($"Exception occurred on GetEnumerator");
}
Console.ReadLine();
```

通过对`GetEnumerator()`方法的更新，异常会立即抛出，而不是在调用`MoveNext()`时抛出。

## 构建命名迭代器



值得注意的是，`yield`关键字在技术上可以用于任何方法，无论其名称如何。这些方法（技术上称为**命名迭代器**）的另一个独特之处在于它们可以接受任意数量的参数。在构建命名迭代器时，请注意该方法将返回`IEnumerable`接口，而不是预期的`IEnumerator`兼容类型。为了说明这一点，你可以向`Garage`类型添加以下方法（使用局部函数来封装迭代功能）：

```
public IEnumerable GetTheCars(bool returnReversed)
{
    // 在此进行一些错误检查
    return ActualImplementation();

    IEnumerable ActualImplementation()
    {
        // 以相反顺序返回项目。
        if (returnReversed)
        {
            for (int i = carArray.Length; i != 0; i--)
            {
                yield return carArray[i - 1];
            }
        }
        else
        {
            // 按数组中的顺序返回项目。
            foreach (Car c in carArray)
            {
                yield return c;
            }
        }
    }
}
```

请注意，新方法允许调用者按顺序获取子项，如果传入参数为`true`，还可以按相反顺序获取。现在你可以像下面这样与你的新方法进行交互（请确保在`GetEnumerator()`方法中注释掉`throw new exception`语句）：

```
Console.WriteLine("***** Fun with the Yield Keyword *****\n");

Garage carLot = new Garage();

// 使用 GetEnumerator() 获取项目。
foreach (Car c in carLot)
{
    Console.WriteLine("{0} is going {1} MPH",
        c.PetName, c.CurrentSpeed);
}

Console.WriteLine();

// 使用命名迭代器（以相反顺序！）获取项目。
foreach (Car c in carLot.GetTheCars(true))
{
    Console.WriteLine("{0} is going {1} MPH",
        c.PetName, c.CurrentSpeed);
}

Console.ReadLine();
```

正如你可能同意的，命名迭代器是有用的结构，因为单个自定义容器可以定义多种方式来请求返回的集合。

因此，总结一下对构建可枚举对象的探讨，请记住：为了让自定义类型能够与 C#的`foreach`关键字一起工作，容器必须定义一个名为`GetEnumerator()`的方法，该方法已由`IEnumerable`接口类型规范化。此方法的实现通常通过简单地将其委托给持有子对象的内部成员来实现；然而，也可以使用`yield return`语法来提供多个“命名迭代器”方法。

## `ICloneable`接口

你可能还记得，`System.Object`定义了一个名为`MemberwiseClone()`的方法。此方法用于获取当前对象的**浅拷贝**。对象用户不会直接调用此方法，因为它是受保护的。然而，一个给定的对象可以在**克隆**过程中自己调用此方法。为了说明这一点，创建一个名为`CloneablePoint`的新控制台应用程序项目，该项目定义了一个名为`Point`的类。

```
namespace CloneablePoint;

// 一个名为 Point 的类。
public class Point
{
    public int X {get; set;}
    public int Y {get; set;}
    public Point(int xPos, int yPos) { X = xPos; Y = yPos;}
    public Point(){}

    // 重写 Object.ToString()。
    public override string ToString() => $"X = {X}; Y = {Y}";
}
```

根据你已经了解的关于引用类型和值类型的知识（参见第[4](https://doi.org/10.1007/978-1-4842-7869-7_4)章），你知道如果将某个引用变量赋值给另一个引用变量，那么你将有两个引用指向内存中的同一个对象。因此，以下赋值操作会导致两个引用指向堆上的同一个`Point`对象；使用任一引用进行的修改都会影响堆上的同一个对象：

```
using CloneablePoint;

Console.WriteLine("***** Fun with Object Cloning *****\n");

// 两个引用指向同一个对象！
Point p1 = new Point(50, 50);
Point p2 = p1;
p2.X = 0;

Console.WriteLine(p1);
Console.WriteLine(p2);

Console.ReadLine();
```



当你希望自定义类型能够向调用者返回自身的相同副本时，可以实现标准的`ICloneable`接口。如本章开头所示，该类型定义了一个名为`Clone()`的方法。

```csharp
public interface ICloneable
{
    object Clone();
}
```

显然，`Clone()`方法的实现因类而异。然而，基本功能往往是相同的：将成员变量的值复制到同一类型的新对象实例中，并将其返回给用户。为了说明这一点，请思考对`Point`类的以下更新：

```csharp
// Point 现在支持“克隆能力”。
public class Point : ICloneable
{
    public int X { get; set; }
    public int Y { get; set; }

    public Point(int xPos, int yPos) { X = xPos; Y = yPos; }
    public Point() { }

    // 重写 Object.ToString()。
    public override string ToString() => $"X = {X}; Y = {Y}";

    // 返回当前对象的副本。
    public object Clone() => new Point(this.X, this.Y);
}
```

通过这种方式，你可以创建`Point`类型的独立副本，如下列代码所示：

```csharp
Console.WriteLine("***** Fun with Object Cloning *****\n");
...
// 注意 Clone() 返回的是普通的 object 类型。
// 必须执行显式转换才能获得派生类型。
Point p3 = new Point(100, 100);
Point p4 = (Point)p3.Clone();

// 更改 p4.X（这不会改变 p3.X）。
p4.X = 0;

// 打印每个对象。
Console.WriteLine(p3);
Console.WriteLine(p4);
Console.ReadLine();
```

虽然`Point`的当前实现已经满足要求，但你可以稍微简化一下。由于`Point`类型不包含任何内部引用类型变量，你可以将`Clone()`方法的实现简化为如下形式：

```csharp
// 逐个成员复制 Point 的每个字段。
public object Clone() => this.MemberwiseClone();
```

但请注意，如果`Point`包含任何引用类型成员变量，`MemberwiseClone()`将复制对这些对象的引用（即*浅拷贝*）。如果你希望支持真正的*深拷贝*，则需要在克隆过程中为任何引用类型变量创建新实例。接下来看一个例子。

## 更复杂的克隆示例

现在假设`Point`类包含一个`PointDescription`类型的引用类型成员变量。该类维护点的友好名称以及一个表示为`System.Guid`的标识号（全局唯一标识符 [GUID] 是一个统计上唯一的 128 位数字）。以下是其实现：

```csharp
namespace CloneablePoint;

// 此类描述一个点。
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

对`Point`类本身的初始更新包括修改`ToString()`以考虑这些新的状态数据，以及定义和创建`PointDescription`引用类型。为了允许外部世界为`Point`设置一个昵称，你还更新了传递给重载构造函数的参数。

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

    // 重写 Object.ToString()。
    public override string ToString()
        => $"X = {X}; Y = {Y}; Name = {desc.PetName};\nID = {desc.PointID}\n";

    // 返回当前对象的副本。
    public object Clone() => this.MemberwiseClone();
}
```

请注意，你尚未更新`Clone()`方法。因此，当对象用户使用当前实现请求克隆时，将实现浅拷贝（逐成员复制）。为了说明这一点，假设你已将调用代码更新如下：

```csharp
Console.WriteLine("***** Fun with Object Cloning *****\n");
...
Console.WriteLine("Cloned p3 and stored new Point in p4");
```



`Point p3 = new Point(100, 100, "Jane");`

`Point p4 = (Point)p3.Clone();`

`Console.WriteLine("修改前：");`

`Console.WriteLine("p3: {0}", p3);`

`Console.WriteLine("p4: {0}", p4);`

`p4.desc.PetName = "My new Point";`

`p4.X = 9;`

`Console.WriteLine("\n 已更改 p4.desc.petName 和 p4.X");`

`Console.WriteLine("修改后：");`

`Console.WriteLine("p3: {0}", p3);`

`Console.WriteLine("p4: {0}", p4);`

`Console.ReadLine();`

请注意，在以下输出中，虽然值类型确实已被更改，但内部引用类型保持了相同的值，因为它们“指向”内存中的同一对象（具体来说，请注意两个对象的宠物名称现在都是“My new Point”）。

```
***** 对象克隆乐趣多 *****
已克隆 p3 并将新 Point 存储在 p4 中
修改前：
p3: X = 100; Y = 100; Name = Jane;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
p4: X = 100; Y = 100; Name = Jane;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
已更改 p4.desc.petName 和 p4.X
修改后：
p3: X = 100; Y = 100; Name = My new Point;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
p4: X = 9; Y = 100; Name = My new Point;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
```

要让你的 `Clone()` 方法对内部引用类型进行完整的深拷贝，你需要配置由 `MemberwiseClone()` 返回的对象，以处理当前点的名称（`System.Guid` 类型实际上是一个结构体，因此数值数据确实被复制了）。以下是一种可能的实现：

```
// 现在我们需要针对 PointDescription 成员进行调整。
public object Clone()
{
    // 首先获取一个浅拷贝。
    Point newPoint = (Point)this.MemberwiseClone();
    // 然后填补空缺。
    PointDescription currentDesc = new PointDescription();
    currentDesc.PetName = this.desc.PetName;
    newPoint.desc = currentDesc;
    return newPoint;
}
```

如果你再次运行应用程序并查看输出（如下所示），你会看到从 `Clone()` 返回的 `Point` 确实复制了其内部引用类型成员变量（请注意，现在 `p3` 和 `p4` 的宠物名称是唯一的）。

```
***** 对象克隆乐趣多 *****
已克隆 p3 并将新 Point 存储在 p4 中
修改前：
p3: X = 100; Y = 100; Name = Jane;
ID = 51f64f25-4b0e-47ac-ba35-37d263496406
p4: X = 100; Y = 100; Name = Jane;
ID = 0d3776b3-b159-490d-b022-7f3f60788e8a
已更改 p4.desc.petName 和 p4.X
修改后：
p3: X = 100; Y = 100; Name = Jane;
ID = 51f64f25-4b0e-47ac-ba35-37d263496406
p4: X = 9; Y = 100; Name = My new Point;
ID = 0d3776b3-b159-490d-b022-7f3f60788e8a
```

总结克隆过程，如果你有一个只包含值类型的类或结构体，请使用 `MemberwiseClone()` 实现你的 `Clone()` 方法。但是，如果你有一个维护其他引用类型的自定义类型，你可能需要创建一个新对象，该对象会考虑每个引用类型成员变量，以获得“深拷贝”。

## IComparable 接口

`System.IComparable` 接口指定了一种行为，允许对象基于某个指定的键进行排序。以下是其正式定义：

```
// 此接口允许对象指定其
// 与其他类似对象之间的关系。
public interface IComparable
{
    int CompareTo(object o);
}
```

> **注意** 此接口的泛型版本（`IComparable<T>`）提供了一种更类型安全的方式来处理对象之间的比较。你将在第 [10](https://doi.org/10.1007/978-1-4842-7869-7_10) 章中学习泛型。

创建一个名为 `ComparableCar` 的新控制台应用程序项目，从第 [7](https://doi.org/10.1007/978-1-4842-7869-7_7) 章的 `SimpleException` 示例中复制 `Car` 和 `Radio` 类，并将每个文件的命名空间重命名为 `ComparableCar`。

通过添加一个新属性来表示每辆车的唯一 ID 以及一个修改后的构造函数来更新 `Car` 类：

```
using System.Collections;
namespace ComparableCar;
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

现在假设你在顶层语句中有一个如下的 `Car` 对象数组：

```
global using System.Collections;
using ComparableCar;
Console.WriteLine("***** 对象排序乐趣多 *****\n");
// 创建一个 Car 对象数组。
Car[] myAutos = new Car[5];
myAutos[0] = new Car("Rusty", 80, 1);
myAutos[1] = new Car("Mary", 40, 234);
myAutos[2] = new Car("Viper", 40, 34);
myAutos[3] = new Car("Mel", 40, 4);
myAutos[4] = new Car("Chucky", 40, 5);
Console.ReadLine();
```

`System.Array` 类定义了一个名为 `Sort()` 的静态方法。当你对内在类型（`int`、`short`、`string` 等）的数组调用此方法时，你可以按数字/字母顺序对数组中的项进行排序，因为这些内在数据类型实现了 `IComparable`。但是，如果你将 `Car` 类型的数组传递给 `Sort()` 方法，如下所示，会发生什么？

```
// 对我的汽车进行排序？还没呢！
Array.Sort(myAutos);
```

如果你运行此测试，将会得到一个运行时异常，因为 `Car` 类不支持必要的接口。当你构建自定义类型时，可以实现 `IComparable` 以允许对你的类型数组进行排序。当你充实 `CompareTo()` 的细节时，将由你来决定排序操作的基础是什么。对于 `Car` 类型，内部的 `CarID` 似乎是合乎逻辑的候选。

```
// Car 的迭代可以基于 CarID 进行排序。
public class Car : IComparable
{
    ...
    // IComparable 实现。
    int IComparable.CompareTo(object obj)
    {
        if (obj is Car temp)
        {
            if (this.CarID > temp.CarID)
            {
                return 1;
            }
            if (this.CarID < temp.CarID)
            {
                return -1;
            }
            return 0;
        }
        throw new ArgumentException("参数不是 Car！");
    }
}
```

如你所见，`CompareTo()` 背后的逻辑是基于特定的数据点来测试传入对象与当前实例。`CompareTo()` 的返回值用于判断此类型是小于、大于还是等于与之比较的对象（参见表 8-1）。

**表 8-1.** CompareTo 返回值

| 返回值 | 描述 |
| --- | --- |
| 任何小于零的数 | 此实例在排序顺序中位于指定对象之前。 |
| 零 | 此实例等于指定对象。 |
| 任何大于零的数 | 此实例在排序顺序中位于指定对象之后。 |

鉴于 C# `int` 数据类型（它只是 `System.Int32` 的简写符号）实现了 `IComparable`，你可以简化之前的 `CompareTo()` 实现。你可以如下实现 `Car` 的 `CompareTo()`：

```
int IComparable.CompareTo(object obj)
{
    if (obj is Car temp)
    {
        return this.CarID.CompareTo(temp.CarID);
    }
    throw new ArgumentException("参数不是 Car！");
}
```

无论哪种情况，为了让你的 `Car` 类型理解如何与类似对象进行比较，你可以编写以下用户代码：

```
// 练习 IComparable 接口。
// 创建一个 Car 对象数组。
...
// 显示当前数组。
Console.WriteLine("以下是未排序的汽车集合：");
foreach(Car c in myAutos)
{
    Console.WriteLine("{0} {1}", c.CarID, c.PetName);
}
// 现在，使用 IComparable 对它们进行排序！
Array.Sort(myAutos);
Console.WriteLine();
// 显示排序后的数组。
Console.WriteLine("以下是排序后的汽车集合：");
foreach(Car c in myAutos)
{
    Console.WriteLine("{0} {1}", c.CarID, c.PetName);
}
Console.ReadLine();
```

以下是前面代码清单的输出：

```
***** 对象排序乐趣多 *****
以下是未排序的汽车集合：
1 Rusty
234 Mary
34 Viper
4 Mel
5 Chucky
以下是排序后的汽车集合：
1 Rusty
4 Mel
5 Chucky
34 Viper
234 Mary
```

## 使用 IComparer 指定多种排序顺序



在`Car`类型的这个版本中，你使用汽车的 ID 作为排序基准。另一种设计可能使用汽车的昵称作为排序算法的基础（按字母顺序列出汽车）。现在，如果你想要构建一个既能按 ID 排序又能按昵称排序的`Car`，该怎么办？如果你对这种行为感兴趣，你需要熟悉另一个标准接口`IComparer`，它定义在`System.Collections`命名空间中，如下所示：

```
// 比较两个对象的通用方法。
interface IComparer
{
    int Compare(object o1, object o2);
}
```

**注意**：该接口的泛型版本（`IComparer<T>`）提供了一种更类型安全的方式来处理对象之间的比较。你将在第[10](https://doi.org/10.1007/978-1-4842-7869-7_10)章中学习泛型。

与`IComparable`接口不同，`IComparer`通常*不*在你试图排序的类型（即`Car`）上实现。相反，你可以在任意数量的辅助类上实现此接口，每个辅助类对应一种排序顺序（昵称、汽车 ID 等）。目前，`Car`类型已经知道如何根据内部汽车 ID 与其他汽车进行比较。因此，允许对象用户按昵称对`Car`对象数组进行排序，需要一个实现`IComparer`的额外辅助类。代码如下：

```csharp
namespace ComparableCar;

// 此辅助类用于按昵称对 Car 数组进行排序。
public class PetNameComparer : IComparer
{
    // 测试每个对象的昵称。
    int IComparer.Compare(object o1, object o2)
    {
        if (o1 is Car t1 && o2 is Car t2)
        {
            return string.Compare(t1.PetName, t2.PetName,
                StringComparison.OrdinalIgnoreCase);
        }
        else
        {
            throw new ArgumentException("参数不是 Car 类型！");
        }
    }
}
```

对象用户代码可以使用这个辅助类。`System.Array`有几个重载的`Sort()`方法，其中一个恰好接受一个实现`IComparer`的对象。

```csharp
// 现在按昵称排序。
Array.Sort(myAutos, new PetNameComparer());

// 输出排序后的数组。
Console.WriteLine("按昵称排序：");
foreach(Car c in myAutos)
{
    Console.WriteLine("{0} {1}", c.CarID, c.PetName);
}
```

## 自定义属性和自定义排序类型

值得指出的是，你可以使用自定义静态属性来帮助对象用户按特定数据点对`Car`类型进行排序。假设`Car`类添加了一个名为`SortByPetName`的静态只读属性，该属性返回一个实现`IComparer`接口的对象实例（在本例中是`PetNameComparer`；请确保导入`System.Collections`）。

```csharp
// 我们现在支持一个自定义属性来返回
// 正确的 IComparer 接口。
public class Car : IComparable
{
    ...
    // 返回 PetNameComparer 的属性。
    public static IComparer SortByPetName
        => (IComparer)new PetNameComparer();
}
```

现在，对象用户代码可以使用强关联的属性按昵称排序，而不必“知道”要使用独立的`PetNameComparer`类类型。

```csharp
// 按昵称排序，代码更简洁。
Array.Sort(myAutos, Car.SortByPetName);
```

理想情况下，此时你不仅理解了如何定义和实现自己的接口，还理解了它们的实用性。可以肯定的是，接口存在于每个主要的.NET Core 命名空间中，你将在本书的剩余部分继续使用各种标准接口。

#### 总结

接口可以定义为*抽象成员*的命名集合。通常将接口视为给定类型可能支持的一种行为。当两个或多个类实现同一个接口时，即使这些类型定义在独特的类层次结构中，你也可以以相同的方式对待每个类型（基于接口的多态性）。

C#提供了`interface`关键字，允许你定义新接口。如你所见，一个类型可以使用逗号分隔的列表支持任意数量的接口。此外，允许构建从多个基接口派生的接口。



