# 理解 C# 数组

我想你已经知道，`数组`是一组数据项，通过数字索引进行访问。更具体地说，数组是一组相同类型的连续数据点（例如 `int` 数组、`string` 数组、`SportsCar` 数组等）。使用 C# 声明、填充和访问数组非常简单。为了说明这一点，创建一个新的控制台应用程序项目（名为 `FunWithArrays`），其中包含一个名为 `SimpleArrays()` 的辅助方法，并从 `Main()` 中调用它。

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** 数组的乐趣 *****");
    SimpleArrays();
    Console.ReadLine();
  }

  static void SimpleArrays()
  {
    Console.WriteLine("=> 简单数组创建。");
    // 创建一个包含 3 个元素的 int 数组，索引为 0, 1, 2
    int[] myInts = new int[3];

    // 创建一个包含 100 个元素的字符串数组，索引为 0 - 99
    string[] booksOnDotNet = new string[100];
    Console.WriteLine();
  }
}
```

仔细看前面的代码注释。使用这种语法声明 C# 数组时，数组声明中使用的数字表示元素的总数，而不是上限。还要注意，数组的下限始终从 `0` 开始。因此，当你编写 `int[] myInts = new int[3]` 时，最终会得到一个包含三个元素的数组，索引位置为 `0, 1, 2`。

定义数组变量后，你可以逐个索引地填充元素，如下面的更新版 `SimpleArrays()` 方法所示：

```csharp
static void SimpleArrays()
{
  Console.WriteLine("=> 简单数组创建。");
  // 创建并填充一个包含 3 个整数的数组
  int[] myInts = new int[3];
  myInts[0] = 100;
  myInts[1] = 200;
  myInts[2] = 300;

  // 现在打印每个值。
  foreach(int i in myInts)
    Console.WriteLine(i);
  Console.WriteLine();
}
```

![Image](img/image01664.jpeg) `注意` 请注意，如果你声明了一个数组但没有显式填充每个索引，每个元素将被设置为该数据类型的默认值（例如，`bool` 数组将被设置为 `false`，`int` 数组将被设置为 `0`）。

## C# 数组初始化语法

除了逐个元素填充数组外，你还可以使用 C# `数组初始化语法`来填充数组项。为此，请在大括号（`{}`）范围内指定每个数组项。当你创建一个已知大小的数组并希望快速指定初始值时，这种语法会很有帮助。例如，考虑以下替代数组声明：

```csharp
static void ArrayInitialization()
{
  Console.WriteLine("=> 数组初始化。");

  // 使用 new 关键字的数组初始化语法。
  string[] stringArray = new string[]
    { "one", "two", "three" };
  Console.WriteLine("stringArray 有 {0} 个元素", stringArray.Length);

  // 不使用 new 关键字的数组初始化语法。
  bool[] boolArray = { false, false, true };
  Console.WriteLine("boolArray 有 {0} 个元素", boolArray.Length);

  // 使用 new 关键字和指定大小的数组初始化。
  int[] intArray = new int[4] { 20, 22, 23, 0 };
  Console.WriteLine("intArray 有 {0} 个元素", intArray.Length);
  Console.WriteLine();
}
```

请注意，当你使用这种“大括号”语法时，不需要指定数组的大小（在构造 `stringArray` 变量时可以看到），因为编译器会根据大括号范围内的项数推断出来。还要注意，`new` 关键字是可选的（在构造 `boolArray` 类型时可以看到）。

在 `intArray` 声明的情况下，再次提醒，指定的数值表示数组中的元素数量，而不是上限的值。如果声明的大小与初始化器的数量不匹配（无论初始化器过多还是过少），都会出现编译时错误。以下是一个示例：

```csharp
// 哎呀！大小和元素不匹配！
int[] intArray = new int[2] { 20, 22, 23, 0 };
```

## 隐式类型局部数组

在第 3 章中，你学习了隐式类型局部变量的主题。回想一下，`var` 关键字允许你定义一个变量，其底层类型由编译器确定。类似地，`var` 关键字可用于定义`隐式类型局部数组`。使用这种技术，你可以分配一个新的数组变量，而无需指定数组本身包含的类型（请注意，使用这种方法时必须使用 `new` 关键字）。

```csharp
static void DeclareImplicitArrays()
{
  Console.WriteLine("=> 隐式数组初始化。");

  // a 实际上是 int[]。
  var a = new[] { 1, 10, 100, 1000 };
  Console.WriteLine("a 是: {0}", a.ToString());

  // b 实际上是 double[]。
  var b = new[] { 1, 1.5, 2, 2.5 };
  Console.WriteLine("b 是: {0}", b.ToString());

  // c 实际上是 string[]。
  var c = new[] { "hello", null, "world" };
  Console.WriteLine("c 是: {0}", c.ToString());
  Console.WriteLine();
}
```

当然，就像使用显式 C# 语法分配数组一样，数组初始化列表中的项必须具有相同的底层类型（例如，所有`int`、所有`string`或所有`SportsCar`）。与你可能预期的不同，隐式类型化的局部数组不会默认为`System.Object`；因此，以下代码会产生编译时错误：

```csharp
// Error! Mixed types!
var d = new[] { 1, "one", 2, "two", false };
```

## 定义对象数组

在大多数情况下，定义数组时，你需要指定数组中项可以使用的显式类型。虽然这看起来很简单，但有一个值得注意的例外。正如你将在第 6 章中了解到的，`System.Object`是 .NET 类型系统中所有类型（包括基本数据类型）的最终基类。鉴于此，如果你定义一个`System.Object`数据类型的数组，其子项可以是任何类型。考虑以下`ArrayOfObjects()`方法（同样可以从`Main()`调用以进行测试）：

```csharp
static void ArrayOfObjects()
{
  Console.WriteLine("=> Array of Objects.");

  // An array of objects can be anything at all.
  object[] myObjects = new object[4];
  myObjects[0] = 10;
  myObjects[1] = false;
  myObjects[2] = new DateTime(1969, 3, 24);
  myObjects[3] = "Form & Void";
  foreach (object obj in myObjects)
  {
    // Print the type and value for each item in array.
    Console.WriteLine("Type: {0}, Value: {1}", obj.GetType(), obj);
  }
  Console.WriteLine();
}
```

在这里，当你遍历`myObjects`的内容时，你会使用`System.Object`的`GetType()`方法打印每个项的底层类型，以及当前项的值。在本文中，我们不会深入探讨`System.Object.GetType()`的细节，只需理解此方法可用于获取项的完全限定名称（第 15 章将详细讨论类型信息和反射服务）。以下输出显示了调用`ArrayOfObjects()`的结果：

```
=> Array of Objects.
Type: System.Int32, Value: 10
Type: System.Boolean, Value: False
Type: System.DateTime, Value: 3/24/1969 12:00:00 AM
Type: System.String, Value: Form & Void
```

## 使用多维数组

除了到目前为止你看到的单维数组之外，C# 还支持两种多维数组。第一种称为`矩形数组`，它只是一个多维数组，其中每一行具有相同的长度。要声明和填充多维矩形数组，请按如下步骤操作：

```csharp
static void RectMultidimensionalArray()
{
  Console.WriteLine("=> Rectangular multidimensional array.");
  // A rectangular MD array.
  int[,] myMatrix;
  myMatrix = new int[3,4];

  // Populate (3 * 4) array.
  for(int i = 0; i < 3; i++)
    for(int j = 0; j < 4; j++)
      myMatrix[i, j] = i * j;

  // Print (3 * 4) array.
  for(int i = 0; i < 3; i++)
  {
    for(int j = 0; j < 4; j++)
      Console.Write(myMatrix[i, j] + "\t");
    Console.WriteLine();
  }
  Console.WriteLine();
}
```

第二种类型的多维数组称为`锯齿数组`。顾名思义，锯齿数组包含一些内部数组，每个内部数组可能具有不同的上限。示例如下：

```csharp
static void JaggedMultidimensionalArray()
{
  Console.WriteLine("=> Jagged multidimensional array.");
  // A jagged MD array (i.e., an array of arrays).
  // Here we have an array of 5 different arrays.
  int[][] myJagArray = new int[5][];

  // Create the jagged array.
  for (int i = 0; i < myJagArray.Length; i++)
    myJagArray[i] = new int[i + 7];

  // Print each row (remember, each element is defaulted to zero!).
  for(int i = 0; i < 5; i++)
  {
    for(int j = 0; j < myJagArray[i].Length; j++)
      Console.Write(myJagArray[i][j] + " ");
    Console.WriteLine();
  }
  Console.WriteLine();
}
```

在`Main()`中调用`RectMultidimensionalArray()`和`JaggedMultidimensionalArray()`方法的输出如下所示：

```
=> Rectangular multidimensional array:

0       0       0       0
0       1       2       3
0       2       4       6

=> Jagged multidimensional array:

0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0
```

## 数组作为参数或返回值

创建数组后，你可以将其作为参数传递或作为成员返回值接收。例如，以下`PrintArray()`方法接受一个传入的`int`数组并将每个成员打印到控制台，而`GetStringArray()`方法填充一个`string`数组并将其返回给调用者：

```csharp
static void PrintArray(int[] myInts)
{
  for(int i = 0; i < myInts.Length; i++)
    Console.WriteLine("Item {0} is {1}", i, myInts[i]);
}

static string[] GetStringArray()
{
  string[] theStrings = {"Hello", "from", "GetStringArray"};
  return theStrings;
}
```

这些方法可以按你期望的方式调用：

```csharp
static void PassAndReceiveArrays()
{
  Console.WriteLine("=> Arrays as params and return values.");
  // Pass array as parameter.
  int[] ages = {20, 22, 23, 0} ;
  PrintArray(ages);

  // Get array as return value.
  string[] strs = GetStringArray();
  foreach(string s in strs)
    Console.WriteLine(s);

  Console.WriteLine();
}
```

至此，你应该对定义、填充和检查 C# 数组变量内容的过程感到得心应手了。为了完整起见，现在让我们来探讨一下`System.Array`类的作用。

## System.Array 基类

你创建的每个数组的大部分功能都来自`System.Array`类。使用这些公共成员，你可以使用一致的对象模型对数组进行操作。表 4-2 列出了一些比较有趣的成员（请务必查看 .NET Framework 4.6 SDK 文档以获取完整详细信息）。

**表 4-2. System.Array 的选定成员**

| Array 类的成员 | 含义 |
| --- | --- |
| `Clear()` | 此静态方法将数组中的一系列元素设置为空值（数字为 0，对象引用为`null`，布尔值为`false`）。 |
| `CopyTo()` | 此方法用于将元素从源数组复制到目标数组。 |
| `Length` | 此属性返回数组中的项数。 |
| `Rank` | 此属性返回当前数组的维度数。 |
| `Reverse()` | 此静态方法反转一维数组的内容。 |
| `Sort()` | 此静态方法对一维数组的内部类型进行排序。如果数组中的元素实现了`IComparer`接口，你也可以对你的自定义类型进行排序（参见第 9 章）。 |

让我们看看这些成员的实际应用。以下辅助方法使用静态的`Reverse()`和`Clear()`方法将有关`string`类型数组的信息输出到控制台：

# 数组操作与枚举类型

## 数组操作示例

```csharp
static void SystemArrayFunctionality()
{
  Console.WriteLine("=> Working with System.Array.");
  // Initialize items at startup.
  string[] gothicBands = {"Tones on Tail", "Bauhaus", "Sisters of Mercy"};

  // Print out names in declared order.
  Console.WriteLine("-> Here is the array:");
  for (int i = 0; i < gothicBands.Length; i++)
  {
    // Print a name.
    Console.Write(gothicBands[i] + ", ");
  }
  Console.WriteLine("\n");

  // Reverse them...
  Array.Reverse(gothicBands);
  Console.WriteLine("-> The reversed array");

  // ... and print them.
  for (int i = 0; i < gothicBands.Length; i++)
  {
    // Print a name.
    Console.Write(gothicBands[i] + ", ");
  }
  Console.WriteLine("\n");

  // Clear out all but the first member.
  Console.WriteLine("-> Cleared out all but one...");
  Array.Clear(gothicBands, 1, 2);
}
```

```csharp
for (int i = 0; i < gothicBands.Length; i++)
{
    // Print a name.
    Console.Write(gothicBands[i] + ", ");
}
Console.WriteLine();
```

如果在 `Main()` 方法中调用此方法，你将得到如下输出：

```
=> Working with System.Array.
-> Here is the array:
Tones on Tail, Bauhaus, Sisters of Mercy,

-> The reversed array
Sisters of Mercy, Bauhaus, Tones on Tail,

-> Cleared out all but one...
Sisters of Mercy, , ,
```

请注意，`System.Array` 的许多成员被定义为静态成员，因此在类级别调用（例如 `Array.Sort()` 和 `Array.Reverse()` 方法）。这些方法需要传入你想要处理的数组。`System.Array` 的其他成员（如 `Length` 属性）则绑定在对象级别；因此，你可以直接在数组上调用该成员。

![Image](img/image01664.jpeg) **源代码** `FunWithArrays` 应用程序位于 `第 4 章` 子目录中。

## 理解 `enum` 类型

回顾第 1 章，.NET 类型系统由类、结构、枚举、接口和委托组成。为了开始探索这些类型，让我们通过一个名为 `FunWithEnums` 的新控制台应用程序项目来了解`枚举`（或简称为 `enum`）的作用。

![Image](img/image01664.jpeg) **注意** 不要将术语 `enum` 与 `enumerator` 混淆；它们是完全不同的概念。`enum` 是一种名称-值对的自定义数据类型。而 `enumerator` 是实现名为 `IEnumerable` 的 .NET 接口的类或结构。通常，该接口在集合类以及 `System.Array` 类上实现。正如你将在后面的第 8 章中看到的，支持 `IEnumerable` 的对象可以在 `foreach` 循环中使用。

在构建系统时，创建一组映射到已知数值的符号名称通常很方便。例如，如果你正在创建一个薪资系统，你可能希望使用诸如副总裁、经理、承包商和普通员工等常量来指代员工类型。正是出于这个原因，C# 支持自定义枚举的概念。例如，这里有一个名为 `EmpType` 的枚举（你可以将其定义在与 `Program` 类相同的文件中，就在类定义之前）：

```csharp
// 一个自定义枚举。
enum EmpType
{
    Manager,      // = 0
    Grunt,        // = 1
    Contractor,   // = 2
    VicePresident // = 3
}
```

`EmpType` 枚举定义了四个命名常量，对应离散的数值。默认情况下，第一个元素被设置为值零 (0)，随后按 n+1 递增。你可以根据需要自由更改初始值。例如，如果合理地将 `EmpType` 的成员编号为 102 到 105，你可以这样做：

```csharp
// 从 102 开始。
enum EmpType
{
    Manager = 102,
    Grunt,        // = 103
    Contractor,   // = 104
    VicePresident // = 105
}
```

枚举不一定需要遵循顺序排列，也不需要有唯一的值。如果（出于某种原因）像这样建立你的 `EmpType` 是合理的，编译器仍然会接受：

```csharp
// 枚举的元素不必是连续的！
enum EmpType
{
    Manager = 10,
    Grunt = 1,
    Contractor = 100,
    VicePresident = 9
}
```

### 控制枚举的底层存储类型

默认情况下，用于保存枚举值的存储类型是 `System.Int32`（C# 中的 `int`）；但是，你可以根据自己的喜好更改它。C# 枚举可以以类似的方式为任何核心系统类型（`byte`、`short`、`int` 或 `long`）定义。例如，如果你想将 `EmpType` 的底层存储值设置为 `byte` 而不是 `int`，可以编写以下代码：

```csharp
// 这次，EmpType 映射到底层 byte。
enum EmpType : byte
{
    Manager = 10,
    Grunt = 1,
    Contractor = 100,
    VicePresident = 9
}
```

更改枚举的底层类型在构建将部署到低内存设备并需要尽可能节省内存的 .NET 应用程序时非常有用。当然，如果你确实将枚举设置为使用 `byte` 作为存储类型，那么每个值都必须在其范围内！例如，以下版本的 `EmpType` 将导致编译器错误，因为值 999 超出了 `byte` 的范围：

```csharp
// 编译时错误！999 对于 byte 来说太大了！
enum EmpType : byte
{
  Manager = 10,
  Grunt = 1,
  Contractor = 100,
  VicePresident = 999
}
```

## 声明枚举变量

一旦你确定了枚举的范围和存储类型，就可以用它来代替所谓的魔数。因为枚举只不过是一种用户自定义的数据类型，所以你可以将它们用作函数返回值、方法参数、局部变量等。假设你有一个名为 `AskForBonus()` 的方法，它接受一个 `EmpType` 变量作为唯一参数。根据传入参数的值，你将打印出对加薪请求的适当回应。

# C# 枚举详解

## 基本用法与赋值

```csharp
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("**** Fun with Enums *****");
    // 创建一个 `EmpType` 变量。
    EmpType emp = EmpType.Contractor;
    AskForBonus(emp);
    Console.ReadLine();
  }

  // 枚举作为参数。
  static void AskForBonus(EmpType e)
  {
    switch (e)
    {
      case EmpType.Manager:
        Console.WriteLine("How about stock options instead?");
        break;
      case EmpType.Grunt:
        Console.WriteLine("You have got to be kidding...");
        break;
      case EmpType.Contractor:
        Console.WriteLine("You already get enough cash...");
        break;
      case EmpType.VicePresident:
        Console.WriteLine("VERY GOOD, Sir!");
        break;
    }
  }
}
```

请注意，当你为 `enum` 变量赋值时，必须将 `enum` 名称（`EmpType`）限定到值（`Grunt`）。因为枚举是一组固定的名称-值对，所以将 `enum` 变量设置为未由枚举类型直接定义的值是非法的。

```csharp
static void ThisMethodWillNotCompile()
{
  // 错误！`SalesManager` 不在 `EmpType` 枚举中！
  EmpType emp = EmpType.SalesManager;

  // 错误！忘记将 `Grunt` 值限定到 `EmpType` 枚举！
  emp = Grunt;
}
```

## System.Enum 类型

.NET 枚举的有趣之处在于它们从 `System.Enum` 类类型中获得功能。该类定义了许多方法，允许你查询和转换给定的枚举。一个有用的方法是静态的 `Enum.GetUnderlyingType()`，顾名思义，它返回用于存储枚举类型值的数据类型（在当前 `EmpType` 声明的情况下为 `System.Byte`）。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("**** Fun with Enums *****");
  // 创建一个 contractor 类型。
  EmpType emp = EmpType.Contractor;
  AskForBonus(emp);

  // 打印枚举的存储类型。
  Console.WriteLine("EmpType uses a {0} for storage",
    Enum.GetUnderlyingType(emp.GetType()));
  Console.ReadLine();
}
```

如果你查看 Visual Studio 对象浏览器，你将能够验证 `Enum.GetUnderlyingType()` 方法要求你传入一个 `System.Type` 作为第一个参数。正如在第 15 章中详细讨论的那样，`Type` 表示给定 .NET 实体的元数据描述。

获取元数据的一种可能方式（如前所示）是使用 `GetType()` 方法，该方法在 .NET 基类库中的所有类型中都是通用的。另一种方法是使用 C# 的 `typeof` 运算符。这样做的一个好处是你不需要拥有要获取其元数据描述的实体的变量。

```csharp
// 这次使用 `typeof` 来提取一个 `Type`。
Console.WriteLine("EmpType uses a {0} for storage",
    Enum.GetUnderlyingType(typeof(EmpType)));
```

## 动态发现枚举的名称/值对

除了 `Enum.GetUnderlyingType()` 方法之外，所有 C# 枚举都支持一个名为 `ToString()` 的方法，该方法返回当前枚举值的字符串名称。以下是一个代码示例：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("**** Fun with Enums *****");
  EmpType emp = EmpType.Contractor;
  AskForBonus(emp);

  // 打印出 "emp is a Contractor"。
  Console.WriteLine("emp is a {0}.", emp.ToString());
  Console.ReadLine();
}
```

如果你有兴趣发现给定枚举变量的值，而不是其名称，你可以简单地将 `enum` 变量强制转换为其底层存储类型。以下是一个示例：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("**** Fun with Enums *****");
  EmpType emp = EmpType.Contractor;
  ...

  // 打印出 "Contractor = 100"。
  Console.WriteLine("{0} = {1}", emp.ToString(), (byte)emp);
  Console.ReadLine();
}
```

**注意** 静态的 `Enum.Format()` 方法通过指定所需的格式标志提供了更精细的格式化选项。有关 `System.Enum.Format()` 方法的完整详细信息，请查阅 .NET Framework 4.6 SDK 文档。

`System.Enum` 还定义了另一个名为 `GetValues()` 的静态方法。该方法返回一个 `System.Array` 实例。数组中的每个项对应于指定枚举的一个成员。考虑以下方法，它将打印出你作为参数传入的任何枚举中的每个名称-值对：

```csharp
// 此方法将打印出任何枚举的详细信息。
static void EvaluateEnum(System.Enum e)
{
  Console.WriteLine("=> Information about {0}", e.GetType().Name);

  Console.WriteLine("Underlying storage type: {0}",
    Enum.GetUnderlyingType(e.GetType()));

  // 获取传入参数的所有名称/值对。
  Array enumData = Enum.GetValues(e.GetType());
  Console.WriteLine("This enum has {0} members.", enumData.Length);

  // 现在显示字符串名称和关联值，使用 D 格式标志（参见第 3 章）。
  for(int i = 0; i < enumData.Length; i++)
  {
    Console.WriteLine("Name: {0}, Value: {0:D}",
      enumData.GetValue(i));
  }
  Console.WriteLine();
}
```

为了测试这个新方法，更新你的 `Main()` 方法，创建几个在 `System` 命名空间中声明的枚举类型的变量（以及一个 `EmpType` 枚举，以示公平）。以下是一个代码示例：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("**** Fun with Enums *****");
  ...
  EmpType e2 = EmpType.Contractor;

  // 这些类型是 `System` 命名空间中的枚举。
  DayOfWeek day = DayOfWeek.Monday;
  ConsoleColor cc = ConsoleColor.Gray;

  EvaluateEnum(e2);
  EvaluateEnum(day);
  EvaluateEnum(cc);
  Console.ReadLine();
}
```

此处显示部分输出：

```
=> Information about DayOfWeek
Underlying storage type: System.Int32
This enum has 7 members.
Name: Sunday, Value: 0
Name: Monday, Value: 1
Name: Tuesday, Value: 2
Name: Wednesday, Value: 3
Name: Thursday, Value: 4
Name: Friday, Value: 5
Name: Saturday, Value: 6
```

正如你将在本书中看到的，枚举在 .NET 基类库中被广泛使用。例如，ADO.NET 使用大量枚举来表示数据库连接的状态（例如，已打开或已关闭）或 `DataTable` 中行的状态（例如，已更改、新建或已分离）。因此，当你使用任何枚举时，请始终记住，你可以使用 `System.Enum` 的成员与名称-值对进行交互。

**源代码** `FunWithEnums` 项目位于 `第 4 章` 子目录下。

## 理解结构（即值类型）

现在你已经了解了枚举类型的作用，接下来我们来探讨 .NET *结构*（或简称为 *structs*）的使用。结构类型非常适合为应用程序中的数学、几何及其他“原子”实体建模。结构（如枚举）是一种用户自定义类型；然而，结构不仅仅是名称-值对的集合。更准确地说，结构是可以包含任意数量的数据字段以及对这些字段进行操作的成员的类型。

![图片](img/image01664.jpeg) **注意** 如果你有面向对象编程的背景，可以将结构视为一种“轻量级类类型”，因为结构提供了一种定义支持封装但无法用于构建相关类型家族的类型的方法。当你需要通过继承来构建相关类型家族时，就需要使用类类型。

从表面上看，定义和使用结构的过程很简单，但俗话说，细节决定成败。为了开始理解结构类型的基础知识，创建一个名为 `FunWithStructures` 的新项目。在 C# 中，结构使用 `struct` 关键字定义。定义一个名为 `Point` 的新结构，它包含两个 `int` 类型的成员变量以及一组与该数据进行交互的方法。

```
struct Point
{
  // 结构的字段。
  public int X;
  public int Y;

  // 将 (X, Y) 位置加 1。
  public void Increment()
  {
    X++; Y++;
  }

  // 将 (X, Y) 位置减 1。
  public void Decrement()
  {
    X--; Y--;
  }

  // 显示当前位置。
  public void Display()
  {
    Console.WriteLine("X = {0}, Y = {1}", X, Y);
  }
}
```

在这里，你使用 `public` 关键字定义了两个整数字段（`X` 和 `Y`），`public` 是一个访问控制修饰符（第 5 章将进一步讨论这一点）。使用 `public` 关键字声明数据可以确保调用者能够通过给定的 `Point` 变量（使用点运算符）直接访问这些数据。

![图片](img/image01664.jpeg) **注意** 在类或结构中定义公共数据通常被认为是不好的风格。相反，你应该定义*私有*数据，并通过*公共*属性来访问和修改这些数据。这些细节将在第 5 章中讨论。

下面是一个 `Main()` 方法，它对 `Point` 类型进行了测试：

```
static void Main(string[] args)
{
  Console.WriteLine("***** 结构初探 *****\n");

  // 创建一个初始的 Point。
  Point myPoint;
  myPoint.X = 349;
  myPoint.Y = 76;
  myPoint.Display();

  // 调整 X 和 Y 的值。
  myPoint.Increment();
  myPoint.Display();
  Console.ReadLine();
}
```

输出结果正如你所预期的那样。

```
***** 结构初探 *****

X = 349, Y = 76
X = 350, Y = 77
```

## 创建结构变量

当你想要创建一个结构变量时，有多种选择。在这里，你只需创建一个 `Point` 变量，并在调用其成员之前为每个公共字段数据赋值。如果在使用结构之前*没有*为每个公共字段数据（本例中为 `X` 和 `Y`）赋值，将会收到编译器错误。

```
// 错误！未给 Y 赋值。
Point p1;
p1.X = 10;
p1.Display();

// 正确！使用前两个字段都已赋值。
Point p2;
p2.X = 10;
p2.Y = 10;
p2.Display();
```

另一种方法是，你可以使用 C# 的 `new` 关键字创建结构变量，这将调用结构的*默认构造函数*。根据定义，默认构造函数不接受任何参数。调用结构的默认构造函数的好处是，每个字段数据都会自动设置为其默认值。

```
// 使用默认构造函数将所有字段设置为默认值。
Point p1 = new Point();

// 输出 X=0,Y=0。
p1.Display();
```

也可以使用*自定义构造函数*来设计结构。这允许你在创建变量时指定字段数据的值，而不必逐个字段地设置每个数据成员。第 5 章将详细讨论构造函数；不过，为了说明问题，请用以下代码更新 `Point` 结构：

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
...
}
```

有了这个，你现在可以像下面这样创建 `Point` 变量：

```
// 调用自定义构造函数。
Point p2 = new Point(50, 60);

// 输出 X=50,Y=60。
p2.Display();
```

如前所述，从表面上看，使用结构非常简单。然而，为了加深对这种类型的理解，你需要探索 .NET 值类型和 .NET 引用类型之间的区别。

![图片](img/image01664.jpeg) **源代码** `FunWithStructures` 项目位于第 4 章子目录中。

## 理解值类型和引用类型

![图片](img/image01664.jpeg) **注意** 以下关于值类型和引用类型的讨论假设你具有面向对象编程的背景。如果不是这样，你可能想跳到本章的“理解 C# 可空类型”部分，并在阅读完第 5 章和第 6 章后再返回本节。

与数组、字符串或枚举不同，C# 结构在 .NET 库中没有同名的表示形式（即没有 `System.Structure` 类），而是隐式派生自 `System.ValueType`。简而言之，`System.ValueType` 的作用是确保派生类型（例如任何结构）分配在*栈*上，而不是由垃圾回收管理的*堆*上。简单来说，分配在栈上的数据可以快速创建和销毁，因为其生命周期由定义它的作用域决定。而堆上分配的数据则由 .NET 垃圾回收器监控，其生命周期由多种因素决定，这些将在第 13 章中讨论。

从功能上讲，`System.ValueType` 的唯一目的是重写 `System.Object` 定义的虚方法，以使用基于值的语义，而不是基于引用的语义。你可能知道，重写是更改基类中定义的虚（或可能抽象）方法实现的过程。`ValueType` 的基类是 `System.Object`。事实上，`System.ValueType` 定义的实例方法与 `System.Object` 的实例方法完全相同。

```
// 结构和枚举隐式扩展 System.ValueType。
public abstract class ValueType : object
{
  public virtual bool Equals(object obj);
  public virtual int GetHashCode();
  public Type GetType();
  public virtual string ToString();
}
```

由于值类型使用基于值的语义，结构（包括所有数值数据类型 [`int`、`float`] 以及任何 `enum` 或结构）的生命周期是可预测的。当一个结构变量超出其定义的作用域时，它会立即从内存中移除。

```
// 当方法返回时，局部结构会从栈中弹出。
static void LocalValueTypes()
{
  // 记住！"int" 实际上是一个 System.Int32 结构。
  int i = 0;

  // 记住！Point 是一个结构类型。
  Point p = new Point();
} // "i" 和 "p" 在此处从栈中弹出！
```

### 值类型、引用类型和赋值运算符
```

当你将一个值类型赋值给另一个时，会逐成员复制字段数据。对于像`System.Int32`这样的简单数据类型，唯一需要复制的成员就是数值。然而，对于你的`Point`类型，`X`和`Y`值会被复制到新的结构体变量中。为了说明这一点，创建一个名为`ValueAndReferenceTypes`的新控制台应用程序项目，然后将之前的`Point`定义复制到你的新命名空间中。接下来，将以下方法添加到你的`Program`类型中：

```csharp
// Assigning two intrinsic value types results in
// two independent variables on the stack.
static void ValueTypeAssignment()
{
    Console.WriteLine("Assigning value types\n");

    Point p1 = new Point(10, 10);
    Point p2 = p1;

    // Print both points.
    p1.Display();
    p2.Display();

    // Change p1.X and print again. p2.X is not changed.
    p1.X = 100;
    Console.WriteLine("\n=> Changed p1.X\n");
    p1.Display();
    p2.Display();
}
```

在这里，你创建了一个`Point`类型的变量（名为`p1`），然后将其赋值给另一个`Point`（`p2`）。由于`Point`是值类型，栈上会有两个`MyPoint`类型的副本，每个副本都可以独立操作。因此，当你更改`p1.X`的值时，`p2.X`的值不受影响。

```
Assigning value types
X = 10, Y = 10
X = 10, Y = 10
=> Changed p1.X
X = 100, Y = 10
X = 10, Y = 10
```

与值类型截然不同的是，当你对引用类型（即所有类实例）应用赋值运算符时，你是在重定向引用变量在内存中所指向的位置。为了说明这一点，创建一个名为`PointRef`的新类类型，它拥有与`Point`结构体相同的成员，只需将构造函数重命名为与类名匹配即可。

```csharp
// Classes are always reference types.
class PointRef
{
    // Same members as the Point structure...
    // Be sure to change your constructor name to PointRef!
    public PointRef(int XPos, int YPos)
    {
        X = XPos;
        Y = YPos;
    }
}
```

现在，在以下新方法中使用你的`PointRef`类型。请注意，除了使用`PointRef`类而非`Point`结构体之外，代码与`ValueTypeAssignment()`方法完全相同。

```csharp
static void ReferenceTypeAssignment()
{
    Console.WriteLine("Assigning reference types\n");
    PointRef p1 = new PointRef(10, 10);
    PointRef p2 = p1;

    // Print both point refs.
    p1.Display();
    p2.Display();

    // Change p1.X and print again.
    p1.X = 100;
    Console.WriteLine("\n=> Changed p1.X\n");
    p1.Display();
    p2.Display();
}
```

在这种情况下，你有两个引用指向托管堆上的同一个对象。因此，当你使用`p1`引用更改`X`的值时，`p2.X`会报告相同的值。假设你已经在`Main()`中调用了这个新方法，你的输出应该如下所示：

```
Assigning reference types
X = 10, Y = 10
X = 10, Y = 10
=> Changed p1.X
X = 100, Y = 10
X = 100, Y = 10
```

## 包含引用类型的值类型

现在你已经对值类型和引用类型之间的基本区别有了更好的理解，让我们来看一个更复杂的例子。假设你有以下引用（类）类型，它维护一个可通过自定义构造函数设置的`string`信息：

```csharp
class ShapeInfo
{
    public string infoString;
    public ShapeInfo(string info)
    {
        infoString = info;
    }
}
```

现在假设你想在一个名为`Rectangle`的值类型中包含一个此类的变量。为了允许调用者设置内部`ShapeInfo`成员变量的值，你还提供了一个自定义构造函数。以下是`Rectangle`类型的完整定义：

```csharp
struct Rectangle
{
    // The Rectangle structure contains a reference type member.
    public ShapeInfo rectInfo;

    public int rectTop, rectLeft, rectBottom, rectRight;

    public Rectangle(string info, int top, int left, int bottom, int right)
    {
        rectInfo = new ShapeInfo(info);
        rectTop = top; rectBottom = bottom;
        rectLeft = left; rectRight = right;
    }

    public void Display()
    {
        Console.WriteLine("String = {0}, Top = {1}, Bottom = {2}, " +
          "Left = {3}, Right = {4}",
          rectInfo.infoString, rectTop, rectBottom, rectLeft, rectRight);
    }
}
```

至此，你已在值类型中包含了一个引用类型。现在最关键的问题是：将一个`Rectangle`变量赋值给另一个变量时会发生什么？根据你对值类型的已有了解，可以正确推断出整数数据（它实际上是一个结构——`System.Int32`）对于每个`Rectangle`变量而言应是独立的实体。但内部的引用类型呢？对象的`状态`会被完整复制，还是指向该对象的引用会被复制？要回答这个问题，请定义以下方法并从`Main()`中调用它：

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
    r2.rectInfo.infoString = "This is new info!";
    r2.rectBottom = 4444;

    // 打印两个矩形的值。
    r1.Display();
    r2.Display();
}
```

输出结果如下：

```
-> 创建 r1
-> 将 r2 赋值给 r1
-> 更改 r2 的值
String = This is new info!, Top = 10, Bottom = 50, Left = 10, Right = 50
String = This is new info!, Top = 10, Bottom = 4444, Left = 10, Right = 50
```

如你所见，当你使用`r2`引用更改信息字符串的值时，`r1`引用显示的是相同的值。默认情况下，当一个值类型包含其他引用类型时，赋值操作会导致引用的复制。这样一来，你就有了两个独立的结构，每个结构都包含一个指向内存中同一对象的引用（即浅拷贝）。当你想要执行深拷贝（将内部引用的状态完整复制到一个新对象中）时，一种方法是实现`ICloneable`接口（你将在第 8 章中这样做）。

![Image](img/image01664.jpeg) **源代码** `ValueAndReferenceTypes`项目位于`Chapter 4`子目录中。

## 按值传递引用类型

显然，引用类型或值类型可以作为参数传递给方法。然而，按引用传递引用类型（例如类）与按值传递它有很大不同。为了理解这种区别，假设你有一个简单的 `Person` 类，定义在一个名为 `RefTypeValTypeParams` 的新控制台应用程序项目中，定义如下：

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
    public Person() { }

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

    // 调用者会看到这个重新赋值吗？
    p = new Person("Nikki", 99);
}
```

请注意 `SendAPersonByValue()` 方法如何尝试将传入的 `Person` 引用重新赋值给一个新的 `Person` 对象，以及更改一些状态数据。现在让我们使用以下 `Main()` 方法来测试这个方法：

```csharp
static void Main(string[] args)
{
    // 按值传递引用类型。
    Console.WriteLine("***** 按值传递 Person 对象 *****");
    Person fred = new Person("Fred", 12);
    Console.WriteLine("\n 按值调用前，Person 为：");
    fred.Display();

    SendAPersonByValue(fred);
    Console.WriteLine("\n 按值调用后，Person 为：");
    fred.Display();
    Console.ReadLine();
}
```

以下是此调用的输出：

```
***** 按值传递 Person 对象 *****

按值调用前，Person 为：
Name: Fred, Age: 12

按值调用后，Person 为：
Name: Fred, Age: 99
```

如你所见，`personAge` 的值已被修改。这种行为似乎与“按值”传递参数的含义相悖。既然你能够更改传入的 `Person` 的状态，那么复制了什么？答案是：复制了指向调用者对象的引用。因此，由于 `SendAPersonByValue()` 方法指向与调用者相同的对象，因此可以更改对象的状态数据。但无法重新赋值该引用*所指向的对象*。

## 按引用传递引用类型

现在假设你有一个 `SendAPersonByReference()` 方法，它按引用传递引用类型（注意 `ref` 参数修饰符）。

```csharp
static void SendAPersonByReference(ref Person p)
{
    // 更改 "p" 的一些数据。
    p.personAge = 555;

    // "p" 现在指向堆上的一个新对象！
    p = new Person("Nikki", 999);
}
```

正如你所料，这为被调用者操作传入参数提供了完全的灵活性。被调用者不仅可以更改对象的状态，还可以选择将引用重新赋值给一个新的 `Person` 对象。现在思考以下更新后的 `Main()` 方法：

```csharp
static void Main(string[] args)
{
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
}
```

请注意以下输出：

```
***** 按引用传递 Person 对象 *****
按引用调用前，Person 为：
Name: Mel, Age: 23
按引用调用后，Person 为：
Name: Nikki, Age: 999
```

如你所见，一个名为 `Mel` 的对象在调用后返回时变成了一个名为 `Nikki` 的对象，因为该方法能够更改传入引用在内存中所指向的对象。在传递引用类型时需要牢记的金科玉律如下：

*   如果引用类型按引用传递，被调用者可以更改对象状态数据的值，以及它引用的对象。
*   如果引用类型按值传递，被调用者可以更改对象状态数据的值，但*不能*更改它引用的对象。

![Image](img/image01664.jpeg) **源代码** `RefTypeValTypeParams` 项目位于 `Chapter 4` 子目录中。

## 关于值类型和引用类型的最终细节

为了总结这个主题，请考虑表 4-3 中的信息，该表总结了值类型和引用类型之间的核心区别。

表 4-3. 值类型与引用类型比较

| 引人深思的问题 | 值类型 | 引用类型 |
| --- | --- | --- |
| 对象分配在哪里？ | 分配在栈上。 | 分配在托管堆上。 |
| 变量如何表示？ | 值类型变量是局部副本。 | 引用类型变量指向已分配实例所占用的内存。 |
| 基类型是什么？ | 隐式继承 `System.ValueType`。 | 只要该类型不是“密封的”，就可以从任何其他类型（`System.ValueType` 除外）派生（更多细节请参见第 6 章）。 |
| 此类型能否作为其他类型的基类型？ | 不能。值类型始终是密封的，不能被继承。 | 可以。如果类型不是密封的，它可以作为其他类型的基类型。 |
| 默认参数传递行为是什么？ | 变量按值传递（即变量的副本被传入被调用的函数）。 | 对于引用类型，引用本身是按值复制的。 |
| 此类型能否重写 `System.Object.Finalize()`？ | 不能。 | 可以，间接重写（更多细节请参见第 13 章）。 |
| 我可以为此类型定义构造函数吗？ | 可以，但默认构造函数是保留的（即你的自定义构造函数必须都带有参数）。 | 当然可以！ |
| 此类型的变量何时消亡？ | 当它们超出定义的作用域时。 | 当对象被垃圾回收时。 |

尽管存在差异，值类型和引用类型都具有实现接口的能力，并且可以支持任意数量的字段、方法、重载运算符、常量、属性和事件。

## 理解 C# 可空类型

为了结束本章，让我们通过一个名为 `NullableTypes` 的最终控制台应用程序项目来研究*可空数据类型*的作用。如你所知，C# 数据类型具有固定的范围，并在 `System` 命名空间中表示为一种类型。例如，`System.Boolean` 数据类型可以被赋值为集合 `{true, false}` 中的一个值。现在，回想一下，所有数值数据类型（以及 `Boolean` 数据类型）都是*值类型*。值类型永远不能被赋值为 `null`，因为 `null` 用于建立空对象引用。

```csharp
static void Main(string[] args)
{
  // 编译器错误！
  // 值类型不能设置为 null！
  bool myBool = null;
  int myInt = null;

  // 正确！字符串是引用类型。
  string myString = null;
}
```

C# 支持*可空数据类型*的概念。简单来说，可空类型可以表示其基础类型的所有值，再加上 `null` 值。因此，如果你声明一个可空的 `bool`，它可以被赋值为集合 `{true, false, null}` 中的一个值。这在处理关系数据库时非常有用，因为数据库表中经常会出现未定义的列。如果没有可空数据类型的概念，在 C# 中就没有方便的方法来表示一个没有值的数值数据点。

## 可空类型基础

要定义可空变量类型，需要在基础数据类型后加上问号符号（`?`）。请注意，此语法仅适用于值类型。如果你尝试创建可空引用类型（包括 `string`），将会遇到编译时错误。与非可空变量一样，局部可空变量在使用前必须被赋予初始值。

```csharp
static void LocalNullableVariables()
{
  // 定义一些局部可空变量。
  int? nullableInt = 10;
  double? nullableDouble = 3.14;
  bool? nullableBool = null;
  char? nullableChar = 'a';
  int?[] arrayOfNullableInts = new int?[10];

  // 错误！字符串是引用类型！
  // string? s = "oops";
}
```

在 C# 中，`?` 后缀表示法是创建泛型 `System.Nullable<T>` 结构类型实例的简写形式。虽然你将在第 9 章中才学习泛型，但理解 `System.Nullable<T>` 类型提供了一组所有可空类型都可以使用的成员是很重要的。

例如，你可以通过 `HasValue` 属性或 `!=` 运算符以编程方式发现可空变量是否确实被赋值为 `null`。可空类型的赋值可以直接获取，也可以通过 `Value` 属性获取。实际上，鉴于 `?` 后缀只是使用 `Nullable<T>` 的简写，你可以像下面这样实现你的 `LocalNullableVariables()` 方法：

```csharp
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

## 使用可空类型

如前所述，可空数据类型在与数据库交互时特别有用，因为数据表中的列可能有意为空（例如，未定义）。为了说明这一点，假设有以下类，它模拟了访问一个包含两列可能为 `null` 的表的数据库的过程。请注意，`GetIntFromDatabase()` 方法没有给可空整数成员变量赋值，而 `GetBoolFromDatabase()` 方法给 `bool?` 成员赋了一个有效值。

```csharp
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

现在，假设有以下 `Main()` 方法，它调用了 `DatabaseReader` 类的每个成员，并使用 `HasValue` 和 `Value` 成员以及 C# 相等运算符（确切地说是“不等于”）来发现赋值的值：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 可空数据类型乐趣多 *****\n");
  DatabaseReader dr = new DatabaseReader();

  // 从“数据库”获取 int。
  int? i = dr.GetIntFromDatabase();
  if (i.HasValue)
    Console.WriteLine("'i' 的值是: {0}", i.Value);
  else
    Console.WriteLine("'i' 的值未定义。");
  // 从“数据库”获取 bool。
  bool? b = dr.GetBoolFromDatabase();
  if (b != null)
    Console.WriteLine("'b' 的值是: {0}", b.Value);
  else
    Console.WriteLine("'b' 的值未定义。");
  Console.ReadLine();
}
```

## 空合并运算符

接下来需要注意的一点是，任何可能具有 `null` 值的变量（即引用类型变量或可空值类型变量）都可以使用 C# 的 `??` 运算符，该运算符的正式名称为*空合并运算符*。如果检索到的值实际上是 `null`，此运算符允许你为可空类型赋值。在此示例中，假设如果 `GetIntFromDatabase()` 返回的值是 `null`，你想将一个局部可空整数赋值为 100（当然，这个方法被编程为总是返回 `null`，但我相信你明白大意）。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 可空数据类型乐趣多 *****\n");
  DatabaseReader dr = new DatabaseReader();
  ...
  // 如果 GetIntFromDatabase() 返回的值是 null，
  // 则将局部变量赋值为 100。
  int myData = dr.GetIntFromDatabase() ?? 100;
  Console.WriteLine("myData 的值: {0}", myData);
  Console.ReadLine();
}
```

使用 `??` 运算符的好处是它提供了比传统的 `if`/`else` 条件更紧凑的版本。但是，如果你愿意，也可以编写以下功能等效的代码，以确保如果返回的值为 `null`，它确实会被设置为 100：

```csharp
// 不使用 ?? 语法的长格式写法。
int? moreData = dr.GetIntFromDatabase();
if (!moreData.HasValue)
    moreData = 100;
Console.WriteLine("moreData 的值: {0}", moreData);
```

## 空条件运算符

编写软件时，通常需要检查传入参数、类型成员（方法、属性、索引器）返回的值是否为 `null`。例如，假设你有一个方法，它接受一个字符串数组作为唯一参数。为了安全起见，你可能希望在继续执行之前先检查 `null`。这样，即使数组为空，也不会出现运行时错误。以下是执行此类检查的传统方式：

```csharp
static void TesterMethod(string[] args)
{
  // 在访问数组数据之前，我们应该检查是否为 null！
  if (args != null)
  {
    Console.WriteLine($"你向我发送了 {args.Length} 个参数。");
  }
}
```

这里，你使用了一个条件作用域来确保如果数组为 `null`，则不会访问 `string` 数组的 `Length` 属性。如果调用者未能创建数据数组，而是像这样调用你的方法，你仍然是安全的，不会触发运行时错误：

```csharp
TesterMethod(null);
```

在 C# 语言的当前版本中，现在可以利用 `null` 条件运算符标记（一个问号，放在变量类型之后、访问运算符之前）来简化之前的错误检查。现在，你无需显式构建条件语句来检查 `null`，而是可以编写以下代码：

```csharp
static void TesterMethod(string[] args)
{
  // 在访问数组数据之前，我们应该检查是否为 null！
  Console.WriteLine($"你向我发送了 {args?.Length} 个参数。");
}
```

在这种情况下，你没有使用条件语句。相反，你是在 `string` 数组变量之后直接添加了 `?` 运算符。如果该变量为 `null`，则其对 `Length` 属性的调用不会引发运行时错误。如果你想打印一个实际值，可以利用 null 合并运算符来分配一个默认值，如下所示：

```csharp
Console.WriteLine($"你向我发送了 {args?.Length ?? 0} 个参数。");
```

在编码的其他一些领域，新的 C# 6.0 `null` 条件运算符也会非常方便，尤其是在处理委托和事件时。然而，由于这些主题将在本书后面才涉及（请参阅第 10 章），我们将暂时搁置其他用例。至此，你对 C# 编程语言的初步探索就完成了！在第 5 章中，你将开始深入探讨面向对象开发的细节。

![Image](img/image01664.jpeg) `源代码` `NullableTypes` 应用程序位于 `第 4 章` 子目录中。

## 总结

本章首先考察了几个允许你构建自定义方法的 C# 关键字。回顾一下，默认情况下参数是按值传递的；但是，如果你用 `ref` 或 `out` 标记参数，则可以按引用传递参数。你还了解了可选参数或命名参数的作用，以及如何定义和调用接受参数数组的方法。

在研究了方法重载的主题之后，本章的大部分内容考察了关于如何在 C# 中定义数组、枚举和结构，以及它们在 .NET 基类库中如何表示的几个细节。在此过程中，你考察了关于值类型和引用类型的几个细节，包括当它们作为参数传递给方法时的响应方式，以及如何使用 `?` 和 `??` 运算符与可能为 `null` 的可空数据类型和变量（例如，引用类型变量和可空值类型变量）进行交互。