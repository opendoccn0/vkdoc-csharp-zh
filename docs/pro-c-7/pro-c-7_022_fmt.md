# 8. 使用接口

本章通过探讨基于接口的编程主题，进一步加深你对面向对象开发的理解。你将学习如何定义和实现接口，并理解构建支持多种行为的类型的好处。在此过程中，你还会研究许多相关主题，例如获取接口引用、显式接口实现以及接口层次结构的构建。你还将研究 .NET 基类库中定义的许多标准接口。正如你将看到的，你的自定义类和结构可以自由实现这些预定义接口，以支持许多有用的行为，例如对象克隆、对象枚举和对象排序。

### 理解接口类型

在开始本章之前，请允许我给出接口类型的正式定义。接口只不过是一组命名抽象成员。回顾第 6 章，抽象方法是纯协议，因为它们不提供默认实现。接口定义的特定成员取决于它建模的具体行为。换句话说，接口表达了给定类或结构可能选择支持的一种行为。此外，正如你将在本章中看到的，一个类或结构可以根据需要支持任意数量的接口，从而（本质上）支持多种行为。

正如你可能猜到的，.NET 基类库附带了大量预定义的接口类型，这些接口由各种类和结构实现。例如，正如你将在第 21 章中看到的，ADO.NET 附带了多个数据提供程序，允许你与特定的数据库管理系统进行通信。因此，在 ADO.NET 下，你有很多连接对象可供选择（`SqlConnection`、`OleDbConnection`、`OdbcConnection` 等）。此外，第三方数据库供应商（以及众多开源项目）提供了 .NET 库来与大量其他数据库（MySQL、Oracle 等）通信，所有这些库都包含实现这些接口的对象。

尽管每个连接类都有唯一的名称，定义在不同的命名空间中，并且（在某些情况下）打包在不同的程序集中，但所有连接类都实现了一个名为 `IDbConnection` 的公共接口。

```
// IDbConnection 接口定义了所有连接对象支持的
// 一组公共成员。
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

注意

按照惯例，.NET 接口以大写字母 `I` 为前缀。当你创建自己的自定义接口时，遵循相同的做法被认为是最佳实践。

此时不必关心这些成员具体做什么的细节。只需理解 `IDbConnection` 接口定义了一组所有 ADO.NET 连接类通用的成员。鉴于此，你可以保证每个连接对象都支持诸如 `Open()`、`Close()`、`CreateCommand()` 等成员。此外，由于接口成员始终是抽象的，每个连接对象都可以自由地以自己独特的方式实现这些方法。

在阅读本书剩余部分的过程中，你将接触到 .NET 基类库附带的数十个接口。正如你将看到的，这些接口可以在你自己的自定义类和结构上实现，以定义与框架紧密集成的类型。同样，一旦你理解了接口类型的用处，你肯定会找到构建自己接口的理由。

#### 接口类型 vs. 抽象基类

鉴于你在第 6 章中的工作，接口类型可能看起来与抽象基类有些相似。回想一下，当一个类被标记为 `abstract` 时，它可以定义任意数量的抽象成员，以便为所有派生类型提供多态接口。然而，即使一个类确实定义了一组抽象成员，它也可以自由地定义任意数量的构造函数、字段数据、非抽象成员（带有实现）等。相比之下，接口只包含成员定义。

由抽象父类建立的多态接口有一个主要限制，即只有派生类型支持抽象父类定义的成员。然而，在较大的软件系统中，通常会开发多个类层次结构，这些层次结构除了 `System.Object` 之外没有共同的父类。鉴于抽象基类中的抽象成员仅适用于派生类型，你无法配置不同层次结构中的类型来支持相同的多态接口。举例来说，假设你定义了以下抽象类：

```
public abstract class CloneableType
{
    // 只有派生类型可以支持此
    // “多态接口”。其他层次结构中的类
    // 无法访问此抽象成员。
    public abstract object Clone();
}
```

根据此定义，只有扩展了 `CloneableType` 的成员才能支持 `Clone()` 方法。如果你创建了一组不扩展此基类的新类，则无法获得此多态接口。此外，你可能还记得 C# 不支持类的多重继承。因此，如果你想创建一个既是 `Car` 又是 `CloneableType` 的 `MiniVan`，你将无法做到。

```
// 不行！C# 中类不支持多重继承。
public class MiniVan : Car, CloneableType
{
}
```

正如你可能猜到的，接口类型可以解决这个问题。一旦定义了接口，它就可以被任何类或结构实现，无论它们处于哪个层次结构、命名空间或程序集中（用任何 .NET 编程语言编写）。如你所见，接口具有高度的多态性。考虑在 `System` 命名空间中定义的标准 .NET 接口 `ICloneable`。此接口定义了一个名为 `Clone()` 的单一方法：

```
public interface ICloneable
{
    object Clone();
}
```

如果你查阅 .NET Framework 4.7 SDK 文档，你会发现大量看似无关的类型（`System.Array`、`System.Data.SqlClient.SqlConnection`、`System.OperatingSystem`、`System.String` 等）都实现了此接口。尽管这些类型没有共同的父类（除了 `System.Object`），但你可以通过 `ICloneable` 接口类型以多态方式处理它们。

例如，如果你有一个名为 `CloneMe()` 的方法，它接受一个 `ICloneable` 接口参数，你可以将任何实现了该接口的对象传递给此方法。考虑以下在名为 `ICloneableExample` 的控制台应用程序项目中定义的简单 `Program` 类：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 接口初探 *****\n");

        // 所有这些类都支持 ICloneable 接口。
        string myStr = "Hello";
        OperatingSystem unixOS = new OperatingSystem(PlatformID.Unix, new Version());
        System.Data.SqlClient.SqlConnection sqlCnn =
            new System.Data.SqlClient.SqlConnection();

        // 因此，它们都可以被传递给接受 ICloneable 的方法。
        CloneMe(myStr);
        CloneMe(unixOS);
        CloneMe(sqlCnn);

        Console.ReadLine();
    }

    private static void CloneMe(ICloneable c)
    {
        // 克隆我们得到的任何对象并打印其名称。
        object theClone = c.Clone();
        Console.WriteLine("你的克隆对象是：{0}",
            theClone.GetType().Name);
    }
}
```

当你运行此应用程序时，每个类的类名会通过你从 `System.Object` 继承的 `GetType()` 方法打印到控制台。如第 15 章所述，此方法（以及 .NET 反射服务）允许你在运行时了解任何类型的组成。无论如何，上述程序的输出如下所示：

```
***** 接口初探 *****
你的克隆对象是：String
你的克隆对象是：OperatingSystem
你的克隆对象是：SqlConnection
```

**源代码**

你可以在第 8 章的子目录中找到 `ICloneableExample` 项目。

抽象基类的另一个限制是每个派生类型都必须处理抽象成员集并提供实现。要了解此问题，请回想你在第 6 章中定义的形状层次结构。假设你在 `Shape` 基类中定义了一个名为 `GetNumberOfPoints()` 的新抽象方法，该方法允许派生类型返回渲染形状所需的点数。

```csharp
abstract class Shape
{
    ...
    // 每个派生类现在都必须支持此方法！
    public abstract byte GetNumberOfPoints();
}
```

显然，首先具有任何点的唯一类是 `Hexagon`。但是，通过此更新，每个派生类（`Circle`、`Hexagon` 和 `ThreeDCircle`）现在都必须提供此函数的具体实现，即使这样做毫无意义。同样，接口类型提供了一种解决方案。如果你定义一个表示“具有点”行为的接口，你可以简单地将其插入到 `Hexagon` 类型中，而保持 `Circle` 和 `ThreeDCircle` 不变。

### 定义自定义接口

现在你已经更好地理解了接口类型的整体作用，让我们来看一个定义和实现自定义接口的示例。首先，创建一个名为 `CustomInterface` 的新控制台应用程序项目。使用“项目”➤“添加现有项”菜单选项，插入在第 6 章的 `Shapes` 示例中创建的包含形状类型定义的文件（或文件集）（在本书的解决方案代码中为 `Shapes.cs`）。完成此操作后，将定义以形状为中心的类型的命名空间重命名为 `CustomInterface`（只是为了避免在新项目中导入命名空间定义）。

```csharp
namespace CustomInterface
{
// 在此处定义你的形状类型...
}
```

现在，使用“项目”➤“添加新项”菜单选项，向项目中插入一个名为 `IPointy` 的新接口，如图 8-1 所示。

![A340876_8_En_8_Fig1_HTML.jpg](img/A340876_8_En_8_Fig1_HTML.jpg)

图 8-1。 接口与类一样，可以在任何 `*.cs` 文件中定义

在语法层面上，接口是使用 C# 的 `interface` 关键字定义的。与类不同，接口从不指定基类（甚至不指定 `System.Object`；但是，正如你将在本章后面看到的，接口可以指定基接口）。此外，接口的成员从不指定访问修饰符（因为所有接口成员都是隐式公共和抽象的）。为了开始介绍，这里有一个用 C# 定义的自定义接口：

```csharp
// 此接口定义了“具有顶点”的行为。
public interface IPointy
{
// 隐式公共和抽象。
byte GetNumberOfPoints();
}
```

请记住，在定义接口成员时，你并未定义所讨论成员的作用域实现。接口是纯粹的协议，因此从不定义实现（这由支持的类或结构负责）。因此，以下版本的 `IPointy` 会导致各种编译器错误：

```csharp
// 啊！错误百出！
public interface IPointy
{
// 错误！接口不能有数据字段！
public int numbOfPoints;
// 错误！接口没有构造函数！
public IPointy() { numbOfPoints = 0;}
// 错误！接口不提供成员的实现！
byte GetNumberOfPoints() { return numbOfPoints; }
}
```

无论如何，这个初始的 `IPointy` 接口定义了一个单一方法。然而，.NET 接口类型也能够定义任意数量的属性原型。例如，让我们更新 `IPointy` 接口，使用一个只读属性而不是传统的访问器方法。

```csharp
// 作为只读属性的顶点行为。
public interface IPointy
{
// 接口中的读写属性看起来像：
// retType PropName { get; set; }
//
// 而接口中的只写属性将是：
// retType PropName { set; }
byte Points { get; }
}
```

注意：接口类型还可以包含事件（参见第 10 章）和索引器（参见第 11 章）定义。

接口类型本身毫无用处，因为它们只不过是一个命名的抽象成员集合。例如，你不能像分配类或结构那样分配接口类型。

```csharp
// 啊！分配接口类型是非法的。
static void Main(string[] args)
{
IPointy p = new IPointy(); // 编译器错误！
}
```

接口在被类或结构实现之前，并没有多大用处。这里，`IPointy` 是一个表达“具有顶点”行为的接口。这个想法很简单：形状层次结构中的某些类具有顶点（例如 `Hexagon`），而其他类（例如 `Circle`）则没有。

### 实现接口

当一个类（或结构）选择通过支持接口来扩展其功能时，它会在类型定义中使用逗号分隔的列表来实现。请注意，直接基类必须是冒号运算符后列出的第一项。当你的类类型直接派生自 `System.Object` 时，你可以自由地列出该类支持的接口（或接口），因为如果你不另行说明，C# 编译器会将你的类型扩展自 `System.Object`。与此相关，鉴于结构总是派生自 `System.ValueType`（参见第 4 章），只需在结构定义之后直接列出每个接口即可。思考以下示例：

```csharp
// 此类派生自 System.Object 并
// 实现一个接口。
public class Pencil : IPointy
{...}
// 此类也派生自 System.Object
// 并实现一个接口。
public class SwitchBlade : object, IPointy
{...}
// 此类派生自自定义基类
// 并实现一个接口。
public class Fork : Utensil, IPointy
{...}
// 此结构隐式派生自 System.ValueType 并
// 实现两个接口。
public struct PitchFork : ICloneable, IPointy
{...}
```

要理解的是，实现接口是一个全有或全无的命题。支持类型不能有选择地选择它将实现哪些成员。鉴于 `IPointy` 接口定义了一个单一的只读属性，这负担并不太大。但是，如果你正在实现一个定义了十个成员的接口（例如前面展示的 `IDbConnection` 接口），则该类型现在负责充实所有十个抽象成员的细节。

对于此示例，插入一个名为 `Triangle` 的新类类型，它是 `Shape` 并支持 `IPointy`。请注意，只读属性 `Points` 的实现只是返回正确的顶点数（3）。

```csharp
// 名为 Triangle 的新 Shape 派生类。
class Triangle : Shape, IPointy
{
public Triangle() { }
public Triangle(string name) : base(name) { }
public override void Draw()
{ Console.WriteLine("绘制 {0} 三角形", PetName); }
// IPointy 实现。
public byte Points
{
get { return 3; }
}
}
```

现在，更新你现有的 `Hexagon` 类型，使其也支持 `IPointy` 接口类型。

```csharp
// Hexagon 现在实现了 IPointy。
class Hexagon : Shape, IPointy
{
public Hexagon(){ }
public Hexagon(string name) : base(name){ }
public override void Draw()
{ Console.WriteLine("绘制 {0} 六边形", PetName); }
// IPointy 实现。
public byte Points
{
get { return 6; }
}
}
```

总结到目前为止的情况，图 8-2 中所示的 Visual Studio 类图使用流行的“棒棒糖”表示法说明了与 `IPointy` 兼容的类。再次注意，`Circle` 和 `ThreeDCircle` 没有实现 `IPointy`，因为这种行为对这些特定类没有意义。

![A340876_8_En_8_Fig2_HTML.jpg](img/A340876_8_En_8_Fig2_HTML.jpg)

图 8-2。 形状层次结构，现在带有接口

注意：要在类设计器中显示或隐藏接口名称，请右键单击接口图标并选择“折叠”或“展开”选项。

### 在对象级别调用接口成员

现在你已经拥有了一些支持 `IPointy` 接口的类，接下来的问题是如何与这些新功能进行交互。与给定接口提供的功能进行交互最直接的方式是在对象级别直接调用其成员（前提是接口成员未显式实现；更多细节请参见后续“显式接口实现”一节）。例如，考虑以下 `Main()` 方法：

```
static void Main(string[] args)
{
Console.WriteLine("***** 接口乐趣无穷 *****\n");
// 调用由 IPointy 定义的 Points 属性。
Hexagon hex = new Hexagon();
Console.WriteLine("点数: {0}", hex.Points);
Console.ReadLine();
}
```

在这种特定情况下，这种方法运行良好，因为你很清楚 `Hexagon` 类型已经实现了所讨论的接口，因此拥有一个 `Points` 属性。然而，在其他情况下，你可能无法确定某个给定类型支持哪些接口。例如，假设你有一个包含 50 个 `Shape` 兼容类型的数组，其中只有部分类型支持 `IPointy`。显然，如果你尝试在一个未实现 `IPointy` 的类型上调用 `Points` 属性，将会收到一个错误。那么，如何动态判断一个类或结构是否支持正确的接口呢？

在运行时判断一个类型是否支持特定接口的一种方法是使用显式强制转换。如果该类型不支持所请求的接口，你将收到一个 `InvalidCastException`。为了优雅地处理这种可能性，可以使用结构化异常处理，如下例所示：

```
static void Main(string[] args)
{
...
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
}
```

虽然你可以使用 `try`/`catch` 逻辑并寄希望于一切顺利，但理想的做法是在调用接口成员之前就确定哪些接口被支持。让我们来看看两种实现方式。

## 接口作为参数

鉴于接口是有效的 .NET 类型，你可以构造以接口为参数的方法，正如本章前面 `CloneMe()` 方法所展示的那样。对于当前示例，假设你定义了另一个名为 `IDraw3D` 的接口。

```
// 模拟以惊艳的 3D 效果渲染类型的能力。
public interface IDraw3D
{
void Draw3D();
}
```

接下来，假设你的三个形状中的两个（`ThreeDCircle` 和 `Hexagon`）已被配置为支持这一新行为。

```
// Circle 支持 IDraw3D。
class ThreeDCircle : Circle, IDraw3D
{
...
public void Draw3D()
{ Console.WriteLine("以 3D 效果绘制圆形！"); }
}
// Hexagon 支持 IPointy 和 IDraw3D。
class Hexagon : Shape, IPointy, IDraw3D
{
...
public void Draw3D()
{ Console.WriteLine("以 3D 效果绘制六边形！"); }
}
```

图 8-3 展示了更新后的 Visual Studio 类图。

![A340876_8_En_8_Fig3_HTML.jpg](img/A340876_8_En_8_Fig3_HTML.jpg)

图 8-3. 更新后的形状层次结构

如果你现在定义一个以 `IDraw3D` 接口为参数的方法，那么你可以有效地传入任何实现了 `IDraw3D` 的对象。（如果你尝试传入一个不支持必要接口的类型，将会收到编译时错误。）请考虑在 `Program` 类中定义的以下方法：

```
// 我会绘制任何支持 IDraw3D 的类型。
static void DrawIn3D(IDraw3D itf3d)
{
Console.WriteLine("-> 正在绘制 IDraw3D 兼容类型");
itf3d.Draw3D();
}
```

你现在可以测试 `Shape` 数组中的某个项是否支持这个新接口，如果支持，就将其传入 `DrawIn3D()` 方法进行处理。

```
static void Main(string[] args)
{
Console.WriteLine("***** 接口乐趣无穷 *****\n");
Shape[] myShapes = { new Hexagon(), new Circle(),
new Triangle("Joe"), new Circle("JoJo") } ;
for(int i = 0; i < myShapes.Length; i++)
{
...
// 我能以 3D 效果绘制你吗？
if(myShapes[i] is IDraw3D)
DrawIn3D((IDraw3D)myShapes[i]);
}
}
```

以下是更新后应用程序的输出。请注意，只有 `Hexagon` 对象以 3D 效果打印出来，因为 `Shape` 数组中的其他成员没有实现 `IDraw3D` 接口。

```
***** 接口乐趣无穷 *****
正在绘制 NoName 的 Hexagon
-> 点数: 6
-> 正在绘制 IDraw3D 兼容类型
以 3D 效果绘制六边形！
正在绘制 NoName 的 Circle
-> NoName 没有尖角！
正在绘制 Joe 的 Triangle
-> 点数: 3
正在绘制 JoJo 的 Circle
-> JoJo 没有尖角！
```

## 接口作为返回值

接口也可以用作方法的返回值。例如，你可以编写一个方法，该方法接收一个 `Shape` 对象数组，并返回第一个支持 `IPointy` 的项的引用。

```
// 此方法返回数组中第一个实现了 IPointy 的对象。
static IPointy FindFirstPointyShape(Shape[] shapes)
{
foreach (Shape s in shapes)
{
if (s is IPointy ip)
return ip;
}
return null;
}
```

你可以像下面这样与此方法进行交互：

```
static void Main(string[] args)
{
Console.WriteLine("***** 接口乐趣无穷 *****\n");
// 创建一个 Shapes 数组。
Shape[] myShapes = { new Hexagon(), new Circle(),
new Triangle("Joe"), new Circle("JoJo")};
// 获取第一个有尖角的项。
// 为安全起见，你需要在继续操作前检查 firstPointyItem 是否为 null。
IPointy firstPointyItem = FindFirstPointyShape(myShapes);
Console.WriteLine("该项有 {0} 个点", firstPointyItem.Points);
...
}
```

## 接口类型数组

回想一下，同一个接口可以被多种类型实现，即使它们不在同一个类层次结构中，并且除了 `System.Object` 之外没有共同的父类。这可以产生一些强大的编程结构。例如，假设你在当前项目中开发了三个新的类类型，分别模拟厨房用具（通过 `Knife` 和 `Fork` 类）和另一个模拟园艺设备（如 `PitchFork`）。请考虑图 8-4。

![A340876_8_En_8_Fig4_HTML.jpg](img/A340876_8_En_8_Fig4_HTML.jpg)

图 8-4. 回想一下，接口可以“插入”到类层次结构中任何部分的任何类型中

如果你定义了 `PitchFork`、`Fork` 和 `Knife` 类型，那么你现在可以定义一个 `IPointy` 兼容对象的数组。鉴于这些成员都支持同一个接口，你可以遍历该数组，并将每个项视为 `IPointy` 兼容对象，而不管类层次结构的整体多样性如何。

```
static void Main(string[] args)
{
...
// 此数组只能包含实现了 IPointy 接口的类型。
IPointy[] myPointyObjects = {new Hexagon(), new Knife(),
new Triangle(), new Fork(), new PitchFork()};
foreach(IPointy i in myPointyObjects)
Console.WriteLine("对象有 {0} 个点。", i.Points);
Console.ReadLine();
}
```

为了强调这个例子的重要性，请记住：当你拥有一个给定接口的数组时，该数组可以包含任何实现了该接口的类或结构。

## 使用 Visual Studio 实现接口

# 接口编程详解

尽管基于接口的编程是一种强大的技术，但实现接口可能需要大量的键入工作。由于接口是一组命名的抽象成员，你需要为每个支持该行为的类型，输入并实现每个接口方法的定义和实现。因此，如果你想支持一个定义了五个方法和三个属性的接口，你需要处理所有这八个成员（否则你会收到编译器错误）。

正如你所期望的，Visual Studio 提供了多种工具，使得实现接口的任务不那么繁重。通过一个简单的测试，在你当前的项目中插入一个名为 `PointyTestClass` 的最终类。当你向一个类类型添加诸如 `IPointy` 之类的接口（或任何接口）时，你可能已经注意到，当你完成接口名称的键入（或者将鼠标光标悬停在代码窗口中的接口名称上时），第一个字母会被加下划线（正式术语称为智能标记）。当你点击智能标记时，会看到一个下拉列表，允许你实现该接口（参见图 8-5）。

![A340876_8_En_8_Fig5_HTML.jpg](img/A340876_8_En_8_Fig5_HTML.jpg)
图 8-5. 使用 Visual Studio 实现接口

注意你会看到两个选项，第二个选项（显式接口实现）将在下一节中讨论。暂时先选择第一个选项，你会看到 Visual Studio 生成了供你更新的存根代码（注意，默认实现会抛出一个 `System.NotImplementedException`，显然可以将其删除）。

```csharp
namespace CustomInterface
{
    class PointyTestClass : IPointy
    {
        public byte Points
        {
            get { throw new NotImplementedException(); }
        }
    }
}
```

**注意：** Visual Studio 还支持提取接口重构，可通过“快速操作”菜单中的“提取接口”选项使用。这允许你从现有的类定义中提取出一个新的接口定义。例如，你可能在编写一个类的过程中，突然意识到可以将该行为泛化为一个接口（从而为替代实现打开可能性）。

**源代码：** 你可以在 `Chapter` `8` 子目录中找到 `CustomInterface` 项目。

## 显式接口实现

正如本章前面所示，一个类或结构可以实现任意数量的接口。鉴于此，你总是有可能实现包含相同成员的接口，因此需要处理名称冲突。为了说明解决此问题的各种方式，创建一个名为 `InterfaceNameClash` 的新控制台应用程序项目。现在设计三个接口，分别代表实现类型可以输出其内容的不同位置。

```csharp
// 将图像绘制到窗体。
public interface IDrawToForm
{
    void Draw();
}
// 绘制到内存缓冲区。
public interface IDrawToMemory
{
    void Draw();
}
// 渲染到打印机。
public interface IDrawToPrinter
{
    void Draw();
}
```

注意每个接口都定义了一个名为 `Draw()` 的方法，且签名相同（恰好都没有参数）。如果你现在想在一个名为 `Octagon` 的类类型上支持所有这些接口，编译器将允许以下定义：

```csharp
class Octagon : IDrawToForm, IDrawToMemory, IDrawToPrinter
{
    public void Draw()
    {
        // 共享的绘制逻辑。
        Console.WriteLine("绘制八边形...");
    }
}
```

尽管代码可以顺利编译，但你确实可能遇到一个问题。简而言之，为 `Draw()` 方法提供一个单一的实现，不允许你根据从 `Octagon` 对象获取的接口来采取独特的操作。例如，无论你获取哪个接口，以下代码都将调用相同的 `Draw()` 方法：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 接口名称冲突的乐趣 *****\n");
    // 所有这些调用都调用
    // 相同的 Draw() 方法！
    Octagon oct = new Octagon();
    IDrawToForm itfForm = (IDrawToForm)oct;
    itfForm.Draw();
    IDrawToPrinter itfPriner = (IDrawToPrinter)oct;
    itfPriner.Draw();
    IDrawToMemory itfMemory = (IDrawToMemory)oct;
    itfMemory.Draw();
    Console.ReadLine();
}
```

显然，将图像渲染到窗口所需的代码与将图像渲染到网络打印机或内存区域所需的代码截然不同。当你实现多个具有相同成员的接口时，可以使用显式接口实现语法来解决这种名称冲突。考虑对 `Octagon` 类型进行如下更新：

```csharp
class Octagon : IDrawToForm, IDrawToMemory, IDrawToPrinter
{
    // 将 Draw() 实现显式绑定
    // 到给定的接口。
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

如你所见，当显式实现接口成员时，通用模式归结为：

```
returnType InterfaceName.MethodName(params){}
```

请注意，使用此语法时，你不需要提供访问修饰符；显式实现的成员自动是私有的。例如，以下是非法语法：

```csharp
// 错误！没有访问修饰符！
public void IDrawToForm.Draw()
{
    Console.WriteLine("绘制到窗体...");
}
```

因为显式实现的成员始终是隐式私有的，所以这些成员不再在对象级别可用。事实上，如果你对 `Octagon` 类型应用点运算符，你会发现 IntelliSense 不会显示任何 `Draw()` 成员。正如预期的那样，你必须使用显式强制转换来访问所需的功能。示例如下：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 接口名称冲突的乐趣 *****\n");
    Octagon oct = new Octagon();
    // 我们现在必须使用强制转换来访问 Draw()
    // 成员。
    IDrawToForm itfForm = (IDrawToForm)oct;
    itfForm.Draw();
    // 如果以后不需要使用接口变量，
    // 可以使用简写表示法。
    ((IDrawToPrinter)oct).Draw();
    // 也可以使用 "is" 关键字。
    if (oct is IDrawToMemory dtm)
        dtm.Draw();
    Console.ReadLine();
}
```

虽然这种语法在需要解决名称冲突时非常有用，但你也可以使用显式接口实现，仅仅是为了在对象级别隐藏更“高级”的成员。这样，当对象用户应用点运算符时，用户将只看到类型整体功能的一个子集。然而，那些需要更高级行为的用户可以通过显式强制转换来提取所需的接口。

**源代码：** 你可以在 `Chapter` `8` 子目录中找到 `InterfaceNameClash` 项目。

## 设计接口层次结构

接口可以按接口层次结构进行组织。与类层次结构类似，当接口扩展现有接口时，它会继承父接口（或多个父接口）定义的抽象成员。当然，与基于类的继承不同，派生接口永远不会继承真正的实现。相反，派生接口只是通过添加额外的抽象成员来扩展自身的定义。

当你希望扩展现有接口的功能而又不破坏现有代码库时，接口层次结构会非常有用。为了说明这一点，创建一个名为 `InterfaceHierarchy` 的新控制台应用程序项目。现在，让我们设计一组新的以渲染为中心的接口，其中 `IDrawable` 是家族树的根。

```csharp
public interface IDrawable
{
    void Draw();
}
```

鉴于 `IDrawable` 定义了一个基本的绘制行为，你现在可以创建一个派生接口，通过添加以修改格式进行渲染的能力来扩展此接口。示例如下：

## 接口继承与实现

```csharp
public interface IAdvancedDraw : IDrawable
{
    void DrawInBoundingBox(int top, int left, int bottom, int right);
    void DrawUpsideDown();
}
```

根据此设计，如果一个类要实现 `IAdvancedDraw`，那么它现在需要实现继承链中定义的每一个成员（具体来说，就是 `Draw()`、`DrawInBoundingBox()` 和 `DrawUpsideDown()` 方法）。

```csharp
public class BitmapImage : IAdvancedDraw
{
    public void Draw()
    {
        Console.WriteLine("Drawing...");
    }
    public void DrawInBoundingBox(int top, int left, int bottom, int right)
    {
        Console.WriteLine("Drawing in a box...");
    }
    public void DrawUpsideDown()
    {
        Console.WriteLine("Drawing upside down!");
    }
}
```

现在，当你使用 `BitmapImage` 时，你可以在对象级别调用每个方法（因为它们都是 `public` 的），也可以通过强制转换显式地获取每个受支持接口的引用。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Simple Interface Hierarchy *****");
    // 从对象级别调用。
    BitmapImage myBitmap = new BitmapImage();
    myBitmap.Draw();
    myBitmap.DrawInBoundingBox(10, 10, 100, 150);
    myBitmap.DrawUpsideDown();
    // 显式获取 IAdvancedDraw。
    IAdvancedDraw iAdvDraw = myBitmap as IAdvancedDraw;
    if(iAdvDraw != null)
        iAdvDraw.DrawUpsideDown();
    Console.ReadLine();
}
```

### 源代码

你可以在 `Chapter` `8` 子目录中找到 `InterfaceHierarchy` 项目。

## 使用接口类型实现多重继承

与类类型不同，接口可以扩展多个基接口，这使你能够设计一些强大且灵活的抽象。创建一个名为 `MIInterfaceHierarchy` 的新控制台应用程序项目。以下是另一组接口集合，它们模拟了各种渲染和形状抽象。请注意，`IShape` 接口同时扩展了 `IDrawable` 和 `IPrintable`。

```csharp
// 接口类型的多重继承是允许的。
interface IDrawable
{
    void Draw();
}
interface IPrintable
{
    void Print();
    void Draw(); // <-- 注意这里可能存在的名称冲突！
}
// 多重接口继承。没问题！
interface IShape : IDrawable, IPrintable
{
    int GetNumberOfSides();
}
```

图 8-6 展示了当前的接口层次结构。

![A340876_8_En_8_Fig6_HTML.jpg](img/A340876_8_En_8_Fig6_HTML.jpg)

**图 8-6.** 与类不同，接口可以扩展多种接口类型

此时，关键问题是，如果你有一个支持 `IShape` 的类，它需要实现多少个方法？答案是：视情况而定。如果你想为 `Draw()` 方法提供一个简单的实现，你只需要提供三个成员，如下面的 `Rectangle` 类型所示：

```csharp
class Rectangle : IShape
{
    public int GetNumberOfSides()
    { return 4; }
    public void Draw()
    { Console.WriteLine("Drawing..."); }
    public void Print()
    { Console.WriteLine("Printing..."); }
}
```

如果你希望为每个 `Draw()` 方法提供特定的实现（在这种情况下这最有意义），你可以使用显式接口实现来解决名称冲突，如下面的 `Square` 类型所示：

```csharp
class Square : IShape
{
    // 使用显式实现来处理成员名称冲突。
    void IPrintable.Draw()
    {
        // 绘制到打印机...
    }
    void IDrawable.Draw()
    {
        // 绘制到屏幕...
    }
    public void Print()
    {
        // 打印...
    }
    public int GetNumberOfSides()
    { return 4; }
}
```

理想情况下，此时你对使用 C# 语法定义和实现自定义接口的过程会更加得心应手。老实说，基于接口的编程可能需要一段时间才能熟练掌握，所以如果你现在仍然感到有些困惑，这完全是正常反应。

但请注意，接口是 .NET 框架的一个基本方面。无论你正在开发哪种类型的应用程序（基于 Web 的、桌面 GUI 的、数据访问库等），使用接口都将是该过程的一部分。总结一下到目前为止的内容，请记住，接口在以下情况下非常有用：

- 你有一个单一的层次结构，其中只有一部分派生类型支持共同的行为。

- 你需要对跨多个层次结构（除了 `System.Object` 之外没有共同的父类）发现的共同行为进行建模。

既然你已经深入了解了构建和实现自定义接口的具体细节，本章的剩余部分将检查 .NET 基类库中包含的一些预定义接口。正如你将看到的，你可以在自定义类型上实现标准的 .NET 接口，以确保它们无缝地集成到框架中。

### 源代码

你可以在 `Chapter` `8` 子目录中找到 `MIInterfaceHierarchy` 项目。

## IEnumerable 和 IEnumerator 接口

为了开始探究实现现有 .NET 接口的过程，我们首先来看一下 `IEnumerable` 和 `IEnumerator` 的作用。回顾一下，C# 支持一个名为 `foreach` 的关键字，它允许你遍历任何数组类型的内容。

```csharp
// 遍历一个项目数组。
int[] myArrayOfInts = {10, 20, 30, 40};
foreach(int i in myArrayOfInts)
{
    Console.WriteLine(i);
}
```

虽然看起来似乎只有数组类型可以使用这个结构，但事实上，任何支持名为 `GetEnumerator()` 方法的类型都可以被 `foreach` 结构评估。为了说明这一点，首先创建一个名为 `CustomEnumerator` 的新控制台应用程序项目。接下来，添加第 7 章 `SimpleException` 示例中定义的 `Car.cs` 和 `Radio.cs` 文件（通过“项目” ➤ “添加现有项”菜单选项）。

### 注意

你可能希望将包含 `Car` 和 `Radio` 类型的命名空间重命名为 `CustomEnumerator`，以避免在这个新项目中导入 `CustomException` 命名空间。

现在，插入一个名为 `Garage` 的新类，它将一组 `Car` 对象存储在一个 `System.Array` 中。

```csharp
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

理想情况下，使用 `foreach` 结构遍历 `Garage` 对象的子项会很方便，就像遍历数据值数组一样。

```csharp
// 这看起来很合理 ...
public class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 使用 IEnumerable / IEnumerator 的乐趣 *****\n");
        Garage carLot = new Garage();
        // 遍历集合中的每辆车？
        foreach (Car c in carLot)
        {
            Console.WriteLine("{0} 正以 {1} MPH 的速度行驶",
                c.PetName, c.CurrentSpeed);
        }
        Console.ReadLine();
    }
}
```

遗憾的是，编译器会通知你，`Garage` 类没有实现名为 `GetEnumerator()` 的方法。这个方法由 `IEnumerable` 接口正式定义，该接口位于 `System.Collections` 命名空间中。

**注意**

在第 9 章中，你将了解泛型和 `System.Collections.Generic` 命名空间的作用。你将看到，该命名空间包含 `IEnumerable`/`IEnumerator` 的泛型版本，它们提供了一种更类型安全的方式来遍历项目。

支持此行为的类或结构表明它们能够将包含的项目暴露给调用者（在此示例中，即 `foreach` 关键字本身）。以下是这个标准 .NET 接口的定义：

```
// 此接口通知调用者
// 该对象的项目可以被枚举。
public interface IEnumerable
{
IEnumerator GetEnumerator();
}
```

如你所见，`GetEnumerator()` 方法返回对另一个名为 `System.Collections.IEnumerator` 的接口的引用。此接口提供了允许调用者遍历由兼容 `IEnumerable` 的容器所包含的内部对象的基础结构。

```
// 此接口允许调用者
// 获取容器的项目。
public interface IEnumerator
{
bool MoveNext ();        // 推进内部光标位置。
object Current { get;}   // 获取当前项目（只读属性）。
void Reset ();           // 将光标重置到第一个成员之前。
}
```

如果你想更新 `Garage` 类型以支持这些接口，你可以走一条漫长的路，手动实现每个方法。虽然你当然可以自由提供 `GetEnumerator()`、`MoveNext()`、`Current` 和 `Reset()` 的自定义版本，但有一种更简单的方法。由于 `System.Array` 类型（以及许多其他集合类）已经实现了 `IEnumerable` 和 `IEnumerator`，你可以简单地将请求委托给 `System.Array`，如下所示（注意，你需要在代码文件中导入 `System.Collections` 命名空间）：

```
using System.Collections;
...
public class Garage : IEnumerable
{
// System.Array 已经实现了 IEnumerator！
private Car[] carArray = new Car[4];
public Garage()
{
carArray[0] = new Car("FeeFee", 200);
carArray[1] = new Car("Clunker", 90);
carArray[2] = new Car("Zippy", 30);
carArray[3] = new Car("Fred", 30);
}
public IEnumerator GetEnumerator()
{
// 返回数组对象的 IEnumerator。
return carArray.GetEnumerator();
}
}
```

更新完你的 `Garage` 类型后，你就可以安全地在 C# `foreach` 结构中使用该类型了。此外，由于 `GetEnumerator()` 方法已被公开定义，对象用户也可以与 `IEnumerator` 类型进行交互。

```
// 手动使用 IEnumerator。
IEnumerator i = carLot.GetEnumerator();
i.MoveNext();
Car myCar = (Car)i.Current;
Console.WriteLine("{0} 正以 {1} MPH 的速度行驶", myCar.PetName, myCar.CurrentSpeed);
```

然而，如果你希望向对象层隐藏 `IEnumerable` 的功能，只需使用显式接口实现即可。

```
IEnumerator IEnumerable.GetEnumerator()
{
// 返回数组对象的 IEnumerator。
return carArray.GetEnumerator();
}
```

通过这样做，普通的对象用户将找不到 `Garage` 的 `GetEnumerator()` 方法，而 `foreach` 结构在需要时会在后台获取该接口。

**源代码**

你可以在第 `8` 章的子目录中找到 `CustomEnumerator` 项目。

#### 使用 yield 关键字构建迭代器方法

还有一种替代方法可以通过迭代器构建与 `foreach` 循环配合使用的类型。简而言之，迭代器是一个成员，它指定了当被 `foreach` 处理时，应如何返回容器的内部项目。为了说明这一点，创建一个名为 `CustomEnumeratorWithYield` 的新控制台应用程序项目，并从上一个示例中插入 `Car`、`Radio` 和 `Garage` 类型（同样，如果你愿意，可以将命名空间定义重命名为当前项目）。现在，按如下方式改造当前的 `Garage` 类型：

```
public class Garage : IEnumerable
{
private Car[] carArray = new Car[4];
...
// 迭代器方法。
public IEnumerator GetEnumerator()
{
foreach (Car c in carArray)
{
yield return c;
}
}
}
```

请注意，这个 `GetEnumerator()` 的实现使用内部的 `foreach` 逻辑遍历子项，并使用 `yield return` 语法将每个 `Car` 返回给调用者。`yield` 关键字用于指定要返回给调用者 `foreach` 结构的值（或值）。当遇到 `yield return` 语句时，容器中的当前位置会被存储，并且下次调用迭代器时，会从该位置重新开始执行。

迭代器方法不一定要使用 `foreach` 关键字来返回其内容。也可以按如下方式定义此迭代器方法：

```
public IEnumerator GetEnumerator()
{
yield return carArray[0];
yield return carArray[1];
yield return carArray[2];
yield return carArray[3];
}
```

在这个实现中，请注意 `GetEnumerator()` 方法在每次传递时都显式地向调用者返回一个新值。对于这个示例来说，这样做意义不大，因为如果你向 `carArray` 成员变量添加更多对象，你的 `GetEnumerator()` 方法就会不同步。然而，当你想要从一个方法返回本地数据以供 `foreach` 语法处理时，这种语法可能会很有用。

##### 使用局部函数（新特性）

当调用 `GetEnumerator()` 方法时，代码并不会立即执行，而是直到对方法返回的值进行迭代时才会执行。请将方法更新为以下代码，以便在第一行抛出异常：

```
public IEnumerator GetEnumerator()
{
//在调用 MoveNext() 之前，此行不会抛出异常
throw new Exception("此行不会被调用");
foreach (Car c in carArray)
{
yield return c;
}
}
```

如果你像这样调用该函数而不做其他操作，异常将永远不会被抛出：

```
IEnumerator carEnumerator = carLot.GetEnumerator();
```

直到调用 `MoveNext()` 时，代码才会执行并抛出异常。根据程序的需求，这可能完全没问题，但也可能不行。回顾第 4 章中介绍的 C# 7 局部函数特性；局部函数是其他函数内部的私有函数。这个新特性的主要用途之一就是解决这个问题（另一个用途是用于 `async` 方法，这将在第 19 章中介绍）。

将方法更新为以下代码：

```
public IEnumerator GetEnumerator()
{
//此行会立即抛出异常
throw new Exception("此行会被调用");
return actualImplementation();
//这是私有函数
IEnumerator actualImplementation()
{
foreach (Car c in carArray)
{
yield return c;
}
}
}
```

#### 构建命名迭代器

同样值得注意的是，从技术上讲，`yield` 关键字可以在任何方法中使用，无论其名称如何。这些方法（技术上称为命名迭代器）的另一个独特之处在于它们可以接受任意数量的参数。在构建命名迭代器时，请注意该方法将返回 `IEnumerable` 接口，而不是预期的 `IEnumerator` 兼容类型。为了说明这一点，你可以向 `Garage` 类型添加以下方法（使用局部函数来封装迭代功能）：

```
public IEnumerable GetTheCars(bool returnReversed)
{
    //在此进行一些错误检查
    return actualImplementation();
    IEnumerable actualImplementation()
    {
        // 按逆序返回项目。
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

请注意，如果传入的参数值为 `true`，这个新方法允许调用者按顺序以及逆序获取子项。现在你可以像下面这样与你的新方法进行交互：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Yield 关键字的乐趣 *****\n");
    Garage carLot = new Garage();
    // 使用 GetEnumerator() 获取项目。
    foreach (Car c in carLot)
    {
        Console.WriteLine("{0} 正以 {1} MPH 的速度行驶",
            c.PetName, c.CurrentSpeed);
    }
    Console.WriteLine();
    // 使用命名迭代器获取项目（逆序！）。
    foreach (Car c in carLot.GetTheCars(true))
    {
        Console.WriteLine("{0} 正以 {1} MPH 的速度行驶",
            c.PetName, c.CurrentSpeed);
    }
    Console.ReadLine();
}
```

你可能也会同意，命名迭代器是非常有用的结构，因为单个自定义容器可以定义多种方式来请求返回的集合。

因此，总结一下构建可枚举对象的内容：请记住，为了让你的自定义类型能够与 C# 的 `foreach` 关键字一起使用，容器必须定义一个名为 `GetEnumerator()` 的方法，该方法已由 `IEnumerable` 接口类型规范化。此方法的实现通常通过简单地将其委托给持有子对象的内部成员来完成；然而，也可以使用 `yield return` 语法来提供多个“命名迭代器”方法。

`源代码`

你可以在第 `8` 章的 `CustomEnumeratorWithYield` 项目中找到相关代码。

### ICloneable 接口

你可能还记得第 6 章中，`System.Object` 定义了一个名为 `MemberwiseClone()` 的方法。此方法用于获取当前对象的浅表副本。对象使用者不会直接调用此方法，因为它是受保护的。然而，一个给定的对象可以在克隆过程中自行调用此方法。为了说明这一点，创建一个名为 `CloneablePoint` 的新控制台应用程序项目，该项目定义一个名为 `Point` 的类。

```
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

根据你已经了解的关于引用类型和值类型的知识（参见第 4 章），你意识到如果将某个引用变量赋值给另一个引用变量，那么这两个引用将指向内存中的同一个对象。因此，以下赋值操作会导致两个引用指向堆上的同一个 `Point` 对象；使用任一引用进行的修改都会影响堆上的同一个对象：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 对象克隆的乐趣 *****\n");
    // 两个引用指向同一个对象！
    Point p1 = new Point(50, 50);
    Point p2 = p1;
    p2.X = 0;
    Console.WriteLine(p1);
    Console.WriteLine(p2);
    Console.ReadLine();
}
```

当你希望自定义类型能够向调用者返回自身的相同副本时，可以实现标准的 `ICloneable` 接口。如本章开头所示，该类型定义了一个名为 `Clone()` 的单一方法。

```
public interface ICloneable
{
    object Clone();
}
```

显然，`Clone()` 方法的实现因类而异。然而，基本功能往往是相同的：将成员变量的值复制到相同类型的新对象实例中，并将其返回给用户。为了说明这一点，请思考对 `Point` 类的以下更新：

```
// Point 现在支持“可克隆性”。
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

通过这种方式，你可以创建 `Point` 类型的精确独立副本，如下代码所示：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 对象克隆的乐趣 *****\n");
    // 注意 Clone() 返回的是普通的 object 类型。
    // 你必须执行显式转换才能获取派生类型。
    Point p3 = new Point(100, 100);
    Point p4 = (Point)p3.Clone();
    // 更改 p4.X（这不会改变 p3.X）。
    p4.X = 0;
    // 打印每个对象。
    Console.WriteLine(p3);
    Console.WriteLine(p4);
    Console.ReadLine();
}
```

虽然当前的 `Point` 实现满足了要求，但你可以稍微简化一下。由于 `Point` 类型不包含任何内部引用类型变量，你可以将 `Clone()` 方法的实现简化为如下形式：

```
// 逐个成员复制 Point 的每个字段。
public object Clone() => this.MemberwiseClone();
```

但请注意，如果 `Point` 确实包含任何引用类型成员变量，`MemberwiseClone()` 将复制对这些对象的引用（即浅表副本）。如果你希望支持真正的深层副本，则需要在克隆过程中创建任何引用类型变量的新实例。接下来让我们看一个例子。

#### 更复杂的克隆示例

现在假设 `Point` 类包含一个类型为 `PointDescription` 的引用类型成员变量。该类维护点的友好名称以及一个表示为 `System.Guid` 的标识号（全局唯一标识符 [GUID] 是一个统计上唯一的 128 位数字）。以下是实现代码：

```
// This class describes a point.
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

对 `Point` 类本身的初始更新包括修改 `ToString()` 以考虑这些新的状态数据，以及定义和创建 `PointDescription` 引用类型。为了允许外部世界为 `Point` 设置一个友好名称，你还更新了传递给重载构造函数的参数。

# 对象克隆与比较

## 浅拷贝与深拷贝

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
    // Override Object.ToString().
    public override string ToString()
        => $"X = {X}; Y = {Y}; Name = {desc.PetName};\nID = {desc.PointID}\n";
    // Return a copy of the current object.
    public object Clone() => this.MemberwiseClone();
}
```

请注意，你尚未更新 `Clone()` 方法。因此，当对象用户使用当前实现请求克隆时，会得到一个浅拷贝（逐成员复制）。为了说明这一点，假设你已将 `Main()` 更新如下：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Object Cloning *****\n");
    Console.WriteLine("Cloned p3 and stored new Point in p4");
    Point p3 = new Point(100, 100, "Jane");
    Point p4 = (Point)p3.Clone();
    Console.WriteLine("Before modification:");
    Console.WriteLine("p3: {0}", p3);
    Console.WriteLine("p4: {0}", p4);
    p4.desc.PetName = "My new Point";
    p4.X = 9;
    Console.WriteLine("\nChanged p4.desc.petName and p4.X");
    Console.WriteLine("After modification:");
    Console.WriteLine("p3: {0}", p3);
    Console.WriteLine("p4: {0}", p4);
    Console.ReadLine();
}
```

在下面的输出中请注意，虽然值类型确实已被更改，但内部引用类型保持了相同的值，因为它们“指向”内存中的同一对象（具体来说，注意两个对象的友好名称现在都是“My new Point”）。

```
***** Fun with Object Cloning *****
Cloned p3 and stored new Point in p4
Before modification:
p3: X = 100; Y = 100; Name = Jane;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
p4: X = 100; Y = 100; Name = Jane;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
Changed p4.desc.petName  and p4.X
After modification:
p3: X = 100; Y = 100; Name = My new Point;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
p4: X = 9; Y = 100; Name = My new Point;
ID = 133d66a7-0837-4bd7-95c6-b22ab0434509
```

为了让你的 `Clone()` 方法对内部引用类型进行完整的深拷贝，你需要配置由 `MemberwiseClone()` 返回的对象，以考虑当前点的名称（`System.Guid` 类型实际上是一个结构体，因此数值数据确实会被复制）。以下是一种可能的实现：

```csharp
// Now we need to adjust for the PointDescription member.
public object Clone()
{
    // First get a shallow copy.
    Point newPoint = (Point)this.MemberwiseClone();
    // Then fill in the gaps.
    PointDescription currentDesc = new PointDescription();
    currentDesc.PetName = this.desc.PetName;
    newPoint.desc = currentDesc;
    return newPoint;
}
```

如果你再次运行应用程序并查看输出（如下所示），你会看到从 `Clone()` 返回的 `Point` 确实复制了其内部引用类型成员变量（注意，`p3` 和 `p4` 的友好名称现在是唯一的）。

```
***** Fun with Object Cloning *****
Cloned p3 and stored new Point in p4
Before modification:
p3: X = 100; Y = 100; Name = Jane;
ID = 51f64f25-4b0e-47ac-ba35-37d263496406
p4: X = 100; Y = 100; Name = Jane;
ID = 0d3776b3-b159-490d-b022-7f3f60788e8a
Changed p4.desc.petName  and p4.X
After modification:
p3: X = 100; Y = 100; Name = Jane;
ID = 51f64f25-4b0e-47ac-ba35-37d263496406
p4: X = 9; Y = 100; Name = My new Point;
ID = 0d3776b3-b159-490d-b022-7f3f60788e8a
```

总结克隆过程：如果你的类或结构只包含值类型，请使用 `MemberwiseClone()` 实现 `Clone()` 方法。但是，如果你有一个包含其他引用类型的自定义类型，你可能需要创建一个新对象，并考虑每个引用类型成员变量，以获得“深拷贝”。

`源代码`

你可以在第 `8` 章的 `Chapter` 子目录中找到 `CloneablePoint` 项目。

### IComparable 接口

`System.IComparable` 接口定义了一种行为，允许对象根据某个指定的键进行排序。以下是其正式定义：

```csharp
// 此接口允许对象指定其
// 与其他同类对象之间的关系。
public interface IComparable
{
    int CompareTo(object o);
}
```

注意

该接口的泛型版本（`IComparable<T>`）提供了一种更类型安全的方式来处理对象之间的比较。你将在第 9 章中学习泛型。

假设你有一个名为 `ComparableCar` 的新控制台应用程序项目，它更新了第 7 章中的 `Car` 类，如下所示（注意，你基本上只是添加了一个新属性来表示每辆车的唯一 ID，并修改了构造函数）：

```csharp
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

现在假设你有一个 `Car` 对象数组，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 对象排序乐趣无穷 *****\n");
    // 创建一个 Car 对象数组。
    Car[] myAutos = new Car[5];
    myAutos[0] = new Car("Rusty", 80, 1);
    myAutos[1] = new Car("Mary", 40, 234);
    myAutos[2] = new Car("Viper", 40, 34);
    myAutos[3] = new Car("Mel", 40, 4);
    myAutos[4] = new Car("Chucky", 40, 5);
    Console.ReadLine();
}
```

`System.Array` 类定义了一个名为 `Sort()` 的静态方法。当你对内部类型（`int`、`short`、`string` 等）的数组调用此方法时，你可以按数字/字母顺序对数组中的项进行排序，因为这些内部数据类型实现了 `IComparable`。但是，如果你将 `Car` 类型的数组传递给 `Sort()` 方法，会发生什么呢？

```csharp
// 对我的汽车进行排序？还不行！
Array.Sort(myAutos);
```

如果你运行此测试，将会得到一个运行时异常，因为 `Car` 类不支持必要的接口。当你构建自定义类型时，可以实现 `IComparable` 以允许对你的类型数组进行排序。当你充实 `CompareTo()` 的细节时，将由你来决定排序操作的基础是什么。对于 `Car` 类型，内部的 `CarID` 似乎是合乎逻辑的选择。

```csharp
// Car 的迭代可以基于 CarID 进行排序。
public class Car : IComparable
{
    ...
    // IComparable 实现。
    int IComparable.CompareTo(object obj)
    {
        Car temp = obj as Car;
        if (temp != null)
        {
            if (this.CarID > temp.CarID)
                return 1;
            if (this.CarID < temp.CarID)
                return -1;
            else
                return 0;
        }
        else
            throw new ArgumentException("参数不是 Car 类型！");
    }
}
```

如你所见，`CompareTo()` 背后的逻辑是基于特定的数据点来测试传入对象与当前实例。`CompareTo()` 的返回值用于判断此类型是小于、大于还是等于与之比较的对象（参见表 8-1）。

表 8-1. `CompareTo()` 返回值

| `CompareTo()` 返回值 | 描述 |
| --- | --- |
| 任何小于零的数 | 此实例在排序顺序中位于指定对象之前。 |
| 零 | 此实例等于指定对象。 |
| 任何大于零的数 | 此实例在排序顺序中位于指定对象之后。 |

鉴于 C# `int` 数据类型（它只是 CLR `System.Int32` 的简写表示法）实现了 `IComparable`，你可以简化之前的 `CompareTo()` 实现。你可以按如下方式实现 `Car` 的 `CompareTo()`：

```csharp
int IComparable.CompareTo(object obj)
{
    Car temp = obj as Car;
    if (temp != null)
        return this.CarID.CompareTo(temp.CarID);
    else
        throw new ArgumentException("参数不是 Car 类型！");
}
```

无论采用哪种方式，为了让你的 `Car` 类型知道如何与同类对象进行比较，你可以编写以下用户代码：

```csharp
// 练习 IComparable 接口。
static void Main(string[] args)
{
    // 创建一个 Car 对象数组。
    ...
    // 显示当前数组。
    Console.WriteLine("以下是未排序的汽车集合：");
    foreach(Car c in myAutos)
        Console.WriteLine("{0} {1}", c.CarID, c.PetName);
    // 现在，使用 IComparable 对它们进行排序！
    Array.Sort(myAutos);
    Console.WriteLine();
    // 显示排序后的数组。
    Console.WriteLine("以下是排序后的汽车集合：");
    foreach(Car c in myAutos)
        Console.WriteLine("{0} {1}", c.CarID, c.PetName);
    Console.ReadLine();
}
```

以下是上述 `Main()` 方法的输出：

```
***** 对象排序乐趣无穷 *****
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

### 使用 IComparer 指定多种排序顺序

在此版本的 `Car` 类型中，你使用汽车的 ID 作为排序顺序的基础。另一种设计可能使用汽车的昵称作为排序算法的基础（按字母顺序列出汽车）。现在，如果你想要构建一个既能按 ID 排序又能按昵称排序的 `Car`，该怎么办？如果你对这种行为感兴趣，你需要熟悉另一个标准接口 `IComparer`，它在 `System.Collections` 命名空间中定义如下：

```csharp
// 比较两个对象的通用方法。
interface IComparer
{
    int Compare(object o1, object o2);
}
```

> **注意**
> 该接口的泛型版本（`IComparer<T>`）提供了一种更类型安全的方式来处理对象之间的比较。你将在第 9 章中学习泛型。

与 `IComparable` 接口不同，`IComparer` 通常不会在你试图排序的类型（即 `Car`）上实现。相反，你可以在任意数量的辅助类上实现此接口，每个排序顺序对应一个辅助类（昵称、汽车 ID 等）。目前，`Car` 类型已经知道如何根据内部汽车 ID 与其他汽车进行比较。因此，允许对象用户按昵称对 `Car` 对象数组进行排序，需要一个额外的辅助类来实现 `IComparer`。代码如下（确保在代码文件中导入 `System.Collections` 命名空间）：

```csharp
// 此辅助类用于按昵称对 Car 数组进行排序。
public class PetNameComparer : IComparer
{
    // 测试每个对象的昵称。
    int IComparer.Compare(object o1, object o2)
    {
        Car t1 = o1 as Car;
        Car t2 = o2 as Car;
        if(t1 != null && t2 != null)
            return String.Compare(t1.PetName, t2.PetName);
        else
            throw new ArgumentException("参数不是 Car 类型！");
    }
}
```

对象用户代码可以使用这个辅助类。`System.Array` 有多个重载的 `Sort()` 方法，其中一个恰好接受一个实现 `IComparer` 的对象。

```csharp
static void Main(string[] args)
{
    ...
    // 现在按昵称排序。
    Array.Sort(myAutos, new PetNameComparer());
    // 输出排序后的数组。
    Console.WriteLine("按昵称排序：");
    foreach(Car c in myAutos)
        Console.WriteLine("{0} {1}", c.CarID, c.PetName);
    ...
}
```

### 自定义属性和自定义排序类型

值得指出的是，你可以使用自定义静态属性来帮助对象用户在按特定数据点对 `Car` 类型进行排序时提供便利。假设 `Car` 类添加了一个名为 `SortByPetName` 的静态只读属性，该属性返回一个实现了 `IComparer` 接口的对象实例（本例中为 `PetNameComparer`；请确保导入 `System.Collections`）。

```csharp
// 我们现在支持一个自定义属性来返回
// 正确的 IComparer 接口。
public class Car : IComparable
{
    ...
    // 返回 PetNameComparer 的属性。
    public static IComparer SortByPetName
    { get { return (IComparer)new PetNameComparer(); } }
}
```

现在，对象用户代码可以通过一个强关联的属性按宠物名进行排序，而不必“必须知道”要使用独立的 `PetNameComparer` 类类型。

```csharp
// 按宠物名排序变得更简洁了。
Array.Sort(myAutos, Car.SortByPetName);
```

**源代码**

你可以在第 `8` 章的 `Chapter` 子目录中找到 `ComparableCar` 项目。

理想情况下，此时你不仅理解了如何定义和实现自己的接口，还理解了它们的实用性。可以肯定的是，接口存在于每一个主要的 .NET 命名空间中，在本书的剩余部分中，你将继续使用各种标准接口。

### 总结

接口可以定义为抽象成员的命名集合。由于接口不提供任何实现细节，通常将接口视为给定类型可能支持的一种行为。当两个或多个类实现同一个接口时，你可以以相同的方式处理每种类型（基于接口的多态性），即使这些类型是在不同的类层次结构中定义的。

C# 提供了 `interface` 关键字，允许你定义新接口。如你所见，一个类型可以使用逗号分隔的列表支持任意数量的接口。此外，允许构建从多个基接口派生的接口。

除了构建自定义接口外，.NET 库还定义了许多标准（即框架提供的）接口。如你所见，你可以自由构建实现这些预定义接口的自定义类型，以获得许多理想的特性，例如克隆、排序和枚举。