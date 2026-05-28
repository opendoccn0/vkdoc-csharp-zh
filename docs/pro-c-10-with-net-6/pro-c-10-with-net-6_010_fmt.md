# 第 4 章：核心 C#编程结构（第二部分）

## 控制`enum`的底层存储

默认情况下，用于存储枚举值的类型是`System.Int32`（即 C#中的`int`）；不过，你可以根据喜好自由更改。C#枚举可以针对任何核心系统类型（`byte`、`short`、`int`或`long`）以类似方式定义。例如，如果你希望将`EmpTypeEnum`的底层存储值设为`byte`而非`int`，可以编写如下代码：

```csharp
// 这次，EmpTypeEnum 映射到底层 byte 类型。
enum EmpTypeEnum : byte
{
    Manager = 10,
    Grunt = 1,
    Contractor = 100,
    VicePresident = 9
}
```

如果你正在构建一个将部署到低内存设备的.NET Core 应用程序，并且需要尽可能节省内存，那么更改枚举的底层类型会很有帮助。当然，如果你确实将枚举的存储类型设为`byte`，那么每个值都必须在其范围内！例如，以下版本的`EmpTypeEnum`会导致编译器错误，因为值`999`超出了`byte`的范围：

```csharp
// 编译时错误！999 对于 byte 来说太大了！
enum EmpTypeEnum : byte
{
    Manager = 10,
    Grunt = 1,
    Contractor = 100,
    VicePresident = 999
}
```

## 声明`enum`变量

一旦确定了枚举的范围和存储类型，就可以用它来代替所谓的魔法数字。由于枚举本质上是一种用户自定义数据类型，因此你可以将它们用作函数返回值、方法参数、局部变量等。假设你有一个名为`AskForBonus()`的方法，它接受一个`EmpTypeEnum`变量作为唯一参数。根据传入参数的值，你将打印出对加薪请求的适当回应。

```csharp
Console.WriteLine("**** 枚举乐趣多 *****");

// 创建一个 EmpTypeEnum 变量。
EmpTypeEnum emp = EmpTypeEnum.Contractor;
AskForBonus(emp);

Console.ReadLine();

// 枚举作为参数。
static void AskForBonus(EmpTypeEnum e)
{
    switch (e)
    {
        case EmpTypeEnum.Manager:
            Console.WriteLine("不如考虑股票期权？");
            break;
        case EmpTypeEnum.Grunt:
            Console.WriteLine("你是在开玩笑吧...");
            break;
        case EmpTypeEnum.Contractor:
            Console.WriteLine("你已经拿到足够的钱了...");
            break;
        case EmpTypeEnum.VicePresident:
            Console.WriteLine("非常好，先生！");
            break;
    }
}
```

请注意，当给`enum`变量赋值时，必须将枚举名称（`EmpTypeEnum`）限定到值（`Grunt`）。由于枚举是一组固定的名称-值对，因此将`enum`变量设置为枚举类型未直接定义的值是非法的。

```csharp
static void ThisMethodWillNotCompile()
{
    // 错误！SalesManager 不在 EmpTypeEnum 枚举中！
    EmpTypeEnum emp = EmpTypeEnum.SalesManager;

    // 错误！忘记将 Grunt 值限定到 EmpTypeEnum 枚举！
    emp = Grunt;
}
```

## 使用`System.Enum`类型

.NET Core 枚举的有趣之处在于，它们从`System.Enum`类类型中获得了功能。该类定义了多种方法，允许你查询和转换给定的枚举。一个有用的方法是静态的`Enum.GetUnderlyingType()`，顾名思义，它返回用于存储枚举类型值的数据类型（在当前`EmpTypeEnum`声明的情况下为`System.Byte`）。

```csharp
Console.WriteLine("**** 枚举乐趣多 *****");
// ...

// 打印枚举的存储类型。
Console.WriteLine("EmpTypeEnum 使用{0}作为存储类型",
    Enum.GetUnderlyingType(emp.GetType()));

Console.ReadLine();
```

`Enum.GetUnderlyingType()`方法要求你传入一个`System.Type`作为第一个参数。正如第[17](https://doi.org/10.1007/978-1-4842-7869-7_17)章中详细讨论的那样，`Type`表示给定.NET Core 实体的元数据描述。获取元数据的一种可能方式（如前所示）是使用`GetType()`方法，该方法`is common to all types in the .NET Core base class libraries.` 是 .NET Core 基类库中所有类型的通用方法。另一种方法是使用 C# 的 `typeof` 运算符。这样做的一个好处是，你无需拥有要获取其元数据描述的实体变量。

###### 第 4 章 ■ 核心 C# 编程结构，第 2 部分

```csharp
// 这次使用 typeof 来提取 Type。
Console.WriteLine("EmpTypeEnum 使用 {0} 进行存储",
    Enum.GetUnderlyingType(typeof(EmpTypeEnum)));
```

### 动态发现枚举的名称-值对

除了 `Enum.GetUnderlyingType()` 方法之外，所有 C# 枚举都支持一个名为 `ToString()` 的方法，该方法返回当前枚举值的字符串名称。以下代码是一个示例：

```csharp
EmpTypeEnum emp = EmpTypeEnum.Contractor;
...
// 输出 "emp is a Contractor"。
Console.WriteLine("emp is a {0}.", emp.ToString());
Console.ReadLine();
```

如果你有兴趣发现给定枚举变量的值（而不是其名称），你可以简单地将枚举变量强制转换为其底层存储类型。以下是一个示例：

```csharp
Console.WriteLine("**** 枚举乐趣无穷 *****");
EmpTypeEnum emp = EmpTypeEnum.Contractor;
...
// 输出 "Contractor = 100"。
Console.WriteLine("{0} = {1}", emp.ToString(), (byte)emp);
Console.ReadLine();
```

> **注意：** 静态方法 `Enum.Format()` 通过指定所需的格式标志，提供了更精细的格式化选项。请查阅文档以获取完整的格式标志列表。

`System.Enum` 还定义了另一个名为 `GetValues()` 的静态方法。该方法返回一个 `System.Array` 实例。数组中的每一项都对应于指定枚举的一个成员。考虑以下方法，它将打印出你作为参数传入的任何枚举中的每个名称-值对：

```csharp
// 此方法将打印出任何枚举的详细信息。
static void EvaluateEnum(System.Enum e)
{
    Console.WriteLine("=> 关于 {0} 的信息", e.GetType().Name);
    Console.WriteLine("底层存储类型: {0}",
        Enum.GetUnderlyingType(e.GetType()));
    // 获取传入参数的所有名称-值对。
    Array enumData = Enum.GetValues(e.GetType());
    Console.WriteLine("此枚举有 {0} 个成员。", enumData.Length);
    // 现在显示字符串名称和关联值，使用 D 格式
    // 标志（参见第 3 章）。
    for(int i = 0; i < enumData.Length; i++)
    {
        Console.WriteLine("名称: {0}, 值: {0:D}",
            enumData.GetValue(i));
    }
}
```

为了测试这个新方法，更新你的代码以创建在 `System` 命名空间中声明的几种枚举类型的变量（以及一个 `EmpTypeEnum` 枚举，以示全面）。以下代码是一个示例：

```csharp
Console.WriteLine("**** 枚举乐趣无穷 *****");
...
EmpTypeEnum e2 = EmpTypeEnum.Contractor;
// 这些类型是 System 命名空间中的枚举。
DayOfWeek day = DayOfWeek.Monday;
ConsoleColor cc = ConsoleColor.Gray;
EvaluateEnum(e2);
EvaluateEnum(day);
EvaluateEnum(cc);
Console.ReadLine();
```

此处显示部分输出：

```
=> 关于 DayOfWeek 的信息
底层存储类型: System.Int32
此枚举有 7 个成员。
名称: Sunday, 值: 0
名称: Monday, 值: 1
名称: Tuesday, 值: 2
名称: Wednesday, 值: 3
名称: Thursday, 值: 4
名称: Friday, 值: 5
名称: Saturday, 值: 6
```

正如你将在本书中看到的，枚举在 .NET Core 基类库中被广泛使用。当你使用任何枚举时，请始终记住，你可以使用 `System.Enum` 的成员与名称-值对进行交互。

## 使用枚举、标志和位运算

位运算提供了一种在位级别对二进制数进行操作的快速机制。表 4-3 包含了 C# 的位运算符、它们的作用以及每个运算符的示例。

**表 4-3.** 位运算

| 运算符 | 操作 | 示例 |
|----------|-----------|---------|
| `&` (AND) | 如果位在两个操作数中都存在，则复制该位 | `0110 & 0100 = 0100 (4)` |
| `|` (OR) | 如果位在两个操作数中都存在，则复制该位 | `0110 | 0100 = 0110 (6)` |
| `^` (XOR) | 如果位在两个操作数中都存在，则复制该位 | （示例缺失） |

`^` (XOR) 复制存在于一个操作数但不同时存在于两个操作数中的位。`0110 ^ 0100 = 0010` (2)

`~` (按位取反) 翻转所有位。`~0110 = -7` (由于溢出)

`<<` (左移) 将位向左移动。`0110 << 1 = 1100` (12)

`>>` (右移) 将位向右移动。`0110 >> 1 = 0011` (3)

为了演示这些操作，创建一个名为 `FunWithBitwiseOperations` 的新控制台应用程序项目。

将 `Program.cs` 文件更新为以下代码：

```csharp
using FunWithBitwiseOperations;

Console.WriteLine("===== Fun wih Bitwise Operations");

Console.WriteLine("6 & 4 = {0} | {1}", 6 & 4, Convert.ToString((6 & 4),2));

Console.WriteLine("6 | 4 = {0} | {1}", 6 | 4, Convert.ToString((6 | 4),2));

Console.WriteLine("6 ^ 4 = {0} | {1}", 6 ^ 4, Convert.ToString((6 ^ 4),2));

Console.WriteLine("6 << 1 = {0} | {1}", 6 << 1, Convert.ToString((6 << 1),2)); Console.WriteLine("6 >> 1 = {0} | {1}", 6 >> 1, Convert.ToString((6 >> 1),2)); Console.WriteLine("~6 = {0} | {1}", ~6, Convert.ToString(~((short)6),2));

Console.WriteLine("Int.MaxValue {0}", Convert.ToString((int.MaxValue),2));

Console.readLine();
```

执行代码后，你将看到以下结果：

```
===== Fun wih Bitwise Operations
6 & 4 = 4 | 100
6 | 4 = 6 | 110
6 ^ 4 = 2 | 10
6 << 1 = 12 | 1100
6 >> 1 = 3 | 11
~6 = -7 | 11111111111111111111111111111001
Int.MaxValue 1111111111111111111111111111111
```

现在你已经了解了位运算的基础知识，是时候将它们应用到枚举上了。添加一个名为 `ContactPreferenceEnum.cs` 的新文件，并将代码更新为以下内容：

```csharp
namespace FunWithBitwiseOperations
{
    [Flags]
    public enum ContactPreferenceEnum
    {
        None = 1,
        Email = 2,
        Phone = 4,
        Ponyexpress = 6
    }
}
```

注意 `Flags` 特性。这允许将枚举中的多个值组合到一个变量中。例如，`Email` 和 `Phone` 可以像这样组合：

```csharp
ContactPreferenceEnum emailAndPhone = ContactPreferenceEnum.Email | ContactPreferenceEnum.Phone;
```

这允许你检查组合值中是否存在某个值。例如，如果你想检查 `emailAndPhone` 变量中包含哪个 `ContactPreference` 值，可以使用以下代码：

```csharp
Console.WriteLine("None? {0}", (emailAndPhone | ContactPreferenceEnum.None) == emailAndPhone);
Console.WriteLine("Email? {0}", (emailAndPhone | ContactPreferenceEnum.Email) == emailAndPhone);
Console.WriteLine("Phone? {0}", (emailAndPhone | ContactPreferenceEnum.Phone) == emailAndPhone);
Console.WriteLine("Text? {0}", (emailAndPhone | ContactPreferenceEnum.Text) == emailAndPhone);
```

执行后，控制台窗口将显示以下内容：

```
None? False
Email? True
Phone? True
Text? False
```

### 理解结构

现在你已经了解了枚举类型的作用，让我们来研究一下.NET Core *结构*（或简称为*structs*）的使用。结构类型非常适合为应用程序中的数学、几何和其他“原子”实体建模。结构（如枚举）是一种用户定义的类型；然而，结构不仅仅是名称-值对的集合。相反，结构是可以包含任意数量的数据字段和操作这些字段的成员的类型。

> **注意** 如果你有面向对象编程的背景，可以将结构视为“轻量级类类型”，因为结构提供了一种定义支持封装但无法用于构建相关类型家族的类型的方法。它们不能继承自其他类或结构类型，也不能作为类的基类。继承将在第[5](https://doi.org/10.1007/978-1-4842-7869-7_5)章中介绍。结构可以实现接口，这将在第[8](https://doi.org/10.1007/978-1-4842-7869-7_8)章中介绍。当你需要通过继承构建相关类型的家族时，需要使用类类型。

从表面上看，定义和使用结构的过程很简单，但正如他们所说，细节决定成败。为了开始理解结构类型的基础知识，创建一个名为 `FunWithBitwiseOperations` 的新项目。

#### FunWithStructures

在 C# 中，结构体使用 `struct` 关键字定义。定义一个名为 `Point` 的新结构体，它定义了两个 `int` 类型的成员变量以及一组用于与该数据进行交互的方法。

## C# 结构体基础

```csharp
struct Point
{
    // Fields of the structure.
    public int X;
    public int Y;

    // Add 1 to the (X, Y) position.
    public void Increment()
    {
        X++; Y++;
    }

    // Subtract 1 from the (X, Y) position.
    public void Decrement()
    {
        X--; Y--;
    }

    // Display the current position.
    public void Display()
    {
        Console.WriteLine("X = {0}, Y = {1}", X, Y);
    }
}
```

在这里，你使用`public`关键字定义了两个整数字段（`X`和`Y`），这是一个访问控制修饰符（第[5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)会继续讨论这个话题）。使用`public`关键字声明数据可以确保调用者能够通过给定的`Point`变量（使用点运算符）直接访问这些数据。

> **注意**：在类或结构体中定义公共数据通常被认为是不良风格。相反，你应该定义*私有*数据，并通过*公共*属性来访问和修改它们。这些细节将在第[5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)中讨论。

以下是测试`Point`类型的代码：

```csharp
Console.WriteLine("***** A First Look at Structures *****\n");

// Create an initial Point.
Point myPoint;
myPoint.X = 349;
myPoint.Y = 76;
myPoint.Display();

// Adjust the X and Y values.
myPoint.Increment();
myPoint.Display();

Console.ReadLine();
```

输出结果正如你所预期：

```
***** A First Look at Structures *****
X = 349, Y = 76
X = 350, Y = 77
```

关于结构体有一些规则。首先，结构体不能继承自其他类或结构体类型，也不能作为类的基类。结构体可以实现接口。

### 创建结构体变量

当你想要创建一个结构体变量时，有多种选择。这里，你简单地创建了一个`Point`变量，并在调用其成员之前为每个公共字段数据赋值。如果在使用结构体之前*没有*为每个公共字段数据（本例中的`X`和`Y`）赋值，将会收到编译器错误。

```csharp
// Error! Did not assign Y value.
Point p1;
p1.X = 10;
p1.Display();

// OK! Both fields assigned before use.
Point p2;
p2.X = 10;
p2.Y = 10;
p2.Display();
```

作为替代方案，你可以使用 C# 的`new`关键字创建结构体变量，这将调用结构体的*默认构造函数*。根据定义，默认构造函数不接受任何参数。调用结构体默认构造函数的好处是，每个字段数据都会自动设置为其默认值。

```csharp
// Set all fields to default values
// using the default constructor.
Point p1 = new Point();

// Prints X=0,Y=0.
p1.Display();
```

### 结构体构造函数（更新至 10.0）

也可以使用*自定义构造函数*来设计结构体。这允许你在创建变量时指定字段数据的值，而不必逐个设置每个数据成员。第[5 章](https://doi.org/10.1007/978-1-4842-7869-7_5)将详细讨论构造函数；不过，为了说明问题，请用以下代码更新`Point`结构体：

```csharp
struct Point
{
    // Fields of the structure.
    public int X;
    public int Y;

    // A custom constructor.
    public Point(int xPos, int yPos)
    {
        X = xPos;
        Y = yPos;
    }
    ...
}
```

这样，你现在可以按如下方式创建`Point`变量：

```csharp
// Call custom constructor.
Point p2 = new Point(50, 60);

// Prints X=50,Y=60.
p2.Display();
```

在 C# 10 之前，你不能在结构体上声明无参数（即默认）构造函数，因为它是由结构体类型的实现提供的。现在你可以按如下方式创建`Point`变量：

```csharp
// Call custom constructor.
Point p2 = new Point(50, 60);

// Prints X=50,Y=60.
p2.Display();
```

无论你选择添加哪个构造函数，在 C# 10 之前，你都不能声明一个

## C# 结构体增强功能

### 无参构造函数

结构体类型实现中提供了无参（即默认）构造函数。现在，只要在构造函数结束前为所有值类型赋值，就可以使用无参构造函数。通过此功能，您现在可以将 `Point` 结构体更新为以下形式：

```csharp
struct Point
{
    // 为简洁起见省略部分内容
    // 无参构造函数
    public Point()
    {
        X = 0;
        Y = 0;
    }

    // 自定义构造函数
    public Point(int xPos, int yPos)
    {
        X = xPos;
        Y = yPos;
    }
}
```

> **注意**：C# 10 和 .NET 6 引入了 `record struct`，这将在第 [5](https://doi.org/10.1007/978-1-4842-7869-7_5) 章中介绍。

### 使用字段初始化器（C# 10.0 新增）

C# 10 新增了在声明时初始化结构体字段的功能。将代码更新为以下内容，其中 `X` 初始化为值 5，`Y` 初始化为值 7：

```csharp
struct Point
{
    // 结构体的字段
    public int X = 5;
    public int Y = 7;

    // 为简洁起见省略部分内容
}
```

通过此更新，无参构造函数不再需要初始化 `X` 和 `Y` 字段：

```csharp
struct Point
{
    // 为简洁起见省略部分内容
    // 无参构造函数
    public Point() { }
    // 为简洁起见省略部分内容
}
```

### 使用只读结构体（C# 7.2 新增）

如果需要结构体是不可变的，可以将其标记为 `readonly`。不可变对象必须在构造时设置，并且由于它们不能被更改，因此性能可能更高。将结构体声明为 `readonly` 时，所有属性也必须是只读的。但您可能会问，如果属性是只读的，如何设置属性值（因为结构体上必须存在所有属性）？答案是在结构体构造期间设置值。

将 `Point` 类更新为以下示例：

```csharp
readonly struct ReadOnlyPoint
{
    // 结构体的字段
    public int X { get; }
    public int Y { get; }

    // 显示当前位置和名称
    public void Display()
    {
        Console.WriteLine($"X = {X}, Y = {Y}");
    }

    public ReadOnlyPoint(int xPos, int yPos)
    {
        X = xPos;
        Y = yPos;
    }
}
```

由于变量是只读的，`Increment` 和 `Decrement` 方法已被移除。同时注意两个属性 `X` 和 `Y`，它们被创建为只读自动属性，而不是字段。自动属性将在第 [5](https://doi.org/10.1007/978-1-4842-7869-7_5) 章中介绍。

### 使用只读成员（C# 8.0 新增）

## readonly 结构体字段（C# 8.0 新增）

C# 8.0 新增了将结构体的单个字段声明为 `readonly` 的功能。这比将整个结构体设为只读更精细。`readonly` 修饰符可以应用于方法、属性和属性访问器。将以下结构体代码添加到您的文件中（在 `Program.cs` 文件之外）：

```csharp
struct PointWithReadOnly
{
    // 结构体的字段
    public int X;
    public readonly int Y;
    public readonly string Name;

    // 显示当前位置和名称
    public readonly void Display()
    {
        Console.WriteLine($"X = {X}, Y = {Y}, Name = {Name}");
    }

    // 自定义构造函数
    public PointWithReadOnly(int xPos, int yPos, string name)
    {
        X = xPos;
        Y = yPos;
        Name = name;
    }
}
```

要使用这个新的结构体，请将以下代码添加到顶级语句中：

```csharp
PointWithReadOnly p3 =
    new PointWithReadOnly(50, 60, "Point w/RO");
p3.Display();
```

## 使用 `ref` 结构体（C# 7.2 新增）

C# 7.2 还新增了在定义结构体时使用 `ref` 修饰符的功能。这要求结构体的所有实例都在栈上分配，并且不能作为另一个类的属性。技术原因是 `ref` 结构体不能从堆中引用。栈和堆的区别将在下一节中介绍。

以下是 `ref` 结构体的一些其他限制：

- 不能赋值给 `object` 或 `dynamic` 类型的变量，也不能是接口类型。
- 不能实现接口。
- 不能用作非 `ref` 结构体的属性。
- 不能在异步方法、迭代器、Lambda 表达式或本地函数中使用。

以下代码创建了一个简单的结构体，然后尝试在该结构体中创建一个类型为 `ref struct` 的属性，这段代码将无法编译：

```csharp
struct NormalPoint
{
    //This does not compile
    public PointWithRef PropPointer { get; set; }
}
```

请注意，`readonly` 和 `ref` 修饰符可以组合使用，以同时获得两者的优势和限制。

## 使用可释放的 `ref struct`（C# 8.0 新特性）

如上一节所述，`ref struct`（以及只读 `ref struct`）无法实现接口，因此也无法实现 `IDisposable`。C# 8.0 中的新特性是，`ref struct` 和只读 `ref struct` 可以通过添加一个 `public void Dispose()` 方法变为可释放的。

将以下结构体定义添加到 `Program.cs` 文件中：

```csharp
ref struct DisposableRefStruct
{
    public int X;
    public readonly int Y;
    public readonly void Display()
    {
        Console.WriteLine($"X = {X}, Y = {Y}");
    }
    // A custom constructor.
    public DisposableRefStruct(int xPos, int yPos)
    {
        X = xPos;
        Y = yPos;
        Console.WriteLine("Created!");
    }
    public void Dispose()
    {
        //clean up any resources here
        Console.WriteLine("Disposed!");
    }
}
```

接下来，在顶级语句的末尾添加以下代码，以创建并释放新的结构体：

```csharp
var s = new DisposableRefStruct(50, 60);
s.Display();
s.Dispose();
```

> **注意**：对象的生命周期和释放对象将在第[9](https://doi.org/10.1007/978-1-4842-7869-7_9)章中深入介绍。