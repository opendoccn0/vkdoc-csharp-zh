# 4. 核心 C# 编程构造，第二部分

本章接续第 3 章的内容，完成你对 C# 编程语言核心方面的考察。你将首先研究使用 C# 语法操作数组的细节，并了解相关 `System.Array` 类类型中包含的功能。

接下来，你将考察有关 C# 方法构造的各种细节，探索 `out`、`ref` 和 `params` 关键字。在此过程中，你还将了解可选参数和命名参数的作用。我将通过介绍方法重载来结束关于方法的讨论。

然后，本章讨论枚举和结构类型的构造，包括对值类型和引用类型之间区别的相当详细的考察。本章最后考察了可为空数据类型及相关运算符的作用。

完成本章后，你将处于一个绝佳的位置，可以从第 5 章开始学习 C# 的面向对象能力。

## 理解 C# 数组

我想你已经知道，数组是一组数据项，通过数字索引来访问。更具体地说，数组是一组相同类型的连续数据点（例如 `int` 数组、`string` 数组、`SportsCar` 数组等）。使用 C# 声明、填充和访问数组都非常简单。为了说明这一点，创建一个名为 `FunWithArrays` 的新控制台应用程序项目，其中包含一个名为 `SimpleArrays()` 的辅助方法，该方法从 `Main()` 中调用。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with Arrays *****");
        SimpleArrays();
        Console.ReadLine();
    }
    static void SimpleArrays()
    {
        Console.WriteLine("=> Simple Array Creation.");
        // 创建一个包含 3 个元素的 int 数组，索引为 0, 1, 2
        int[] myInts = new int[3];
        // 创建一个包含 100 个元素的 string 数组，索引为 0 - 99
        string[] booksOnDotNet = new string[100];
        Console.WriteLine();
    }
}
```

仔细看上面的代码注释。使用这种语法声明 C# 数组时，数组声明中使用的数字表示元素的总数，而不是上限。另外请注意，数组的下限始终从 `0` 开始。因此，当你编写 `int[] myInts = new int[3]` 时，你最终会得到一个包含三个元素的数组，索引位置分别为 `0`、`1` 和 `2`。

定义数组变量后，你就可以逐个索引地填充元素，如下面更新的 `SimpleArrays()` 方法所示：

```csharp
static void SimpleArrays()
{
    Console.WriteLine("=> Simple Array Creation.");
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

`注意：` 请注意，如果你声明了一个数组但没有显式填充每个索引，则每个项将被设置为该数据类型的默认值（例如，`bool` 数组将被设置为 `false`，`int` 数组将被设置为 `0`）。

### C# 数组初始化语法

除了逐个元素填充数组外，你还可以使用 C# 数组初始化语法来填充数组项。为此，请在大括号（`{}`）范围内指定每个数组项。当你创建一个已知大小的数组并希望快速指定初始值时，这种语法会很有帮助。例如，考虑以下替代数组声明：

```csharp
static void ArrayInitialization()
{
    Console.WriteLine("=> Array Initialization.");
    // 使用 new 关键字的数组初始化语法。
    string[] stringArray = new string[]
    { "one", "two", "three" };
    Console.WriteLine("stringArray has {0} elements", stringArray.Length);
    // 不使用 new 关键字的数组初始化语法。
    bool[] boolArray = { false, false, true };
    Console.WriteLine("boolArray has {0} elements", boolArray.Length);
    // 使用 new 关键字和指定大小的数组初始化。
    int[] intArray = new int[4] { 20, 22, 23, 0 };
    Console.WriteLine("intArray has {0} elements", intArray.Length);
    Console.WriteLine();
}
```

请注意，当你使用这种“大括号”语法时，不需要指定数组的大小（如在构造 `stringArray` 变量时所看到的），因为这将由大括号范围内的项数推断出来。还要注意，`new` 关键字是可选的（如在构造 `boolArray` 类型时所展示的）。

在 `intArray` 声明的情况下，再次提醒，指定的数值表示数组中的元素数量，而不是上限的值。如果声明的大小与初始化器的数量不匹配（无论初始化器是太多还是太少），都会出现编译时错误。示例如下：

```csharp
// 哎呀！大小和元素不匹配！
int[] intArray = new int[2] { 20, 22, 23, 0 };
```

### 隐式类型局部数组

在第 3 章中，你学习了隐式类型局部变量的主题。回想一下，`var` 关键字允许你定义一个变量，其底层类型由编译器确定。类似地，`var` 关键字可用于定义隐式类型局部数组。使用这种技术，你可以分配一个新的数组变量，而无需指定数组本身包含的类型（请注意，使用此方法时必须使用 `new` 关键字）。

```csharp
static void DeclareImplicitArrays()
{
    Console.WriteLine("=> Implicit Array Initialization.");
    // a 实际上是 int[]。
    var a = new[] { 1, 10, 100, 1000 };
    Console.WriteLine("a is a: {0}", a.ToString());
    // b 实际上是 double[]。
    var b = new[] { 1, 1.5, 2, 2.5 };
    Console.WriteLine("b is a: {0}", b.ToString());
    // c 实际上是 string[]。
    var c = new[] { "hello", null, "world" };
    Console.WriteLine("c is a: {0}", c.ToString());
    Console.WriteLine();
}
```

当然，就像使用显式 C# 语法分配数组时一样，数组初始化列表中的项必须具有相同的底层类型（例如，全部是 `int`、全部是 `string` 或全部是 `SportsCar`）。与你可能期望的不同，隐式类型局部数组不会默认为 `System.Object`；因此，以下代码会产生编译时错误：

```csharp
// 错误！混合类型！
var d = new[] { 1, "one", 2, "two", false };
```

### 定义对象数组

在大多数情况下，定义数组时，你会指定数组变量中可以包含的项的显式类型。虽然这看起来很简单，但有一个值得注意的变通。正如你将在第 6 章中了解到的，`System.Object` 是 .NET 类型系统中所有类型（包括基本数据类型）的最终基类。鉴于此，如果你定义一个 `System.Object` 数据类型的数组，其子项可以是任何东西。考虑以下 `ArrayOfObjects()` 方法（同样可以从 `Main()` 中调用以进行测试）：

```csharp
static void ArrayOfObjects()
{
    Console.WriteLine("=> Array of Objects.");
    // 对象数组可以是任何东西。
    object[] myObjects = new object[4];
    myObjects[0] = 10;
    myObjects[1] = false;
    myObjects[2] = new DateTime(1969, 3, 24);
    myObjects[3] = "Form & Void";
    foreach (object obj in myObjects)
    {
        // 打印数组中每个项的类型和值。
        Console.WriteLine("Type: {0}, Value: {1}", obj.GetType(), obj);
    }
    Console.WriteLine();
}
```

在这里，当你遍历 `myObjects` 的内容时，你使用 `System.Object` 的 `GetType()` 方法打印每个项的底层类型，以及当前项的值。在本文中，我们不会深入讨论 `System.Object.GetType()` 的细节，只需理解此方法可用于获取项的完全限定名称（第 15 章将详细讨论类型信息和反射服务）。以下输出显示了调用 `ArrayOfObjects()` 的结果：

```
=> Array of Objects.
Type: System.Int32, Value: 10
Type: System.Boolean, Value: False
Type: System.DateTime, Value: 3/24/1969 12:00:00 AM
Type: System.String, Value: Form & Void
```

#### 处理多维数组

除了目前所见的一维数组，C# 还支持两种多维数组。第一种称为矩形数组，它只是一个多维数组，其中每一行的长度都相同。声明并填充一个多维矩形数组的步骤如下：

```
static void RectMultidimensionalArray()
{
    Console.WriteLine("=> 矩形多维数组。");
    // 一个矩形多维数组。
    int[,] myMatrix;
    myMatrix = new int[3,4];
    // 填充 (3 * 4) 数组。
    for(int i = 0; i < 3; i++)
        for(int j = 0; j < 4; j++)
            myMatrix[i, j] = i * j;
    // 打印 (3 * 4) 数组。
    for(int i = 0; i < 3; i++)
    {
        for(int j = 0; j < 4; j++)
            Console.Write(myMatrix[i, j] + "\t");
        Console.WriteLine();
    }
    Console.WriteLine();
}
```

第二种多维数组称为交错数组。顾名思义，交错数组包含若干内部数组，每个内部数组的上限可能不同。示例如下：

```
static void JaggedMultidimensionalArray()
{
    Console.WriteLine("=> 交错多维数组。");
    // 一个交错多维数组（即数组的数组）。
    // 这里我们有一个包含 5 个不同数组的数组。
    int[][] myJagArray = new int[5][];
    // 创建交错数组。
    for (int i = 0; i < myJagArray.Length; i++)
        myJagArray[i] = new int[i + 7];
    // 打印每一行（记住，每个元素默认值为零！）。
    for(int i = 0; i < 5; i++)
    {
        for(int j = 0; j < myJagArray[i].Length; j++)
            Console.Write(myJagArray[i][j] + " ");
        Console.WriteLine();
    }
    Console.WriteLine();
}
```

在 `Main()` 中分别调用 `RectMultidimensionalArray()` 和 `JaggedMultidimensionalArray()` 方法的输出如下所示：

```
=> 矩形多维数组：
0       0       0       0
0       1       2       3
0       2       4       6
=> 交错多维数组：
0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0
```

#### 数组作为参数或返回值

创建数组后，你可以将其作为参数传递，或将其作为成员返回值接收。例如，下面的 `PrintArray()` 方法接收一个 `int` 类型的传入数组，并将每个成员打印到控制台，而 `GetStringArray()` 方法则填充一个 `string` 类型的数组并将其返回给调用者：

```
static void PrintArray(int[] myInts)
{
    for(int i = 0; i < myInts.Length; i++)
        Console.WriteLine("项目 {0} 是 {1}", i, myInts[i]);
}
static string[] GetStringArray()
{
    string[] theStrings = {"Hello", "from", "GetStringArray"};
    return theStrings;
}
```

这些方法可以按预期方式调用。

```
static void PassAndReceiveArrays()
{
    Console.WriteLine("=> 数组作为参数和返回值。");
    // 将数组作为参数传递。
    int[] ages = {20, 22, 23, 0} ;
    PrintArray(ages);
    // 将数组作为返回值获取。
    string[] strs = GetStringArray();
    foreach(string s in strs)
        Console.WriteLine(s);
    Console.WriteLine();
}
```

至此，你应该对定义、填充和检查 C# 数组变量内容的过程感到得心应手了。为了完整起见，现在让我们来考察一下 `System.Array` 类的作用。

#### System.Array 基类

你创建的每个数组的大部分功能都继承自 `System.Array` 类。使用这些公共成员，你可以通过一致的对象模型对数组进行操作。表 4-1 列出了一些比较有趣的成员（请务必查看 .NET Framework 4.7 SDK 文档以获取完整详细信息）。

**表 4-1.** `System.Array` 的选定成员

| `Array` 类的成员 | 含义 |
| --- | --- |
| `Clear()` | 此静态方法将数组中的一系列元素设置为空值（数字为 0，对象引用为 `null`，布尔值为 `false`）。 |
| `CopyTo()` | 此方法用于将元素从源数组复制到目标数组。 |
| `Length` | 此属性返回数组中的项数。 |
| `Rank` | 此属性返回当前数组的维度数。 |
| `Reverse()` | 此静态方法反转一维数组的内容。 |
| `Sort()` | 此静态方法对一维内部类型数组进行排序。如果数组中的元素实现了 `IComparer` 接口，你也可以对自定义类型进行排序（请参阅第 9 章）。 |

让我们看看其中一些成员的实际应用。下面的辅助方法使用静态的 `Reverse()` 和 `Clear()` 方法，将 `string` 类型数组的信息输出到控制台：

```
static void SystemArrayFunctionality()
{
    Console.WriteLine("=> 使用 System.Array。");
    // 在启动时初始化项目。
    string[] gothicBands = {"Tones on Tail", "Bauhaus", "Sisters of Mercy"};
    // 按声明顺序打印名称。
    Console.WriteLine("-> 这是数组：");
    for (int i = 0; i < gothicBands.Length; i++)
    {
        Console.Write(gothicBands[i] + ", ");
    }
    Console.WriteLine();
    // 反转它们...
    Array.Reverse(gothicBands);
    Console.WriteLine("-> 反转后的数组");
    // ... 并打印它们。
    for (int i = 0; i < gothicBands.Length; i++)
    {
        Console.Write(gothicBands[i] + ", ");
    }
    Console.WriteLine();
    // 清除除第一个成员之外的所有成员。
    Console.WriteLine("-> 清除了除一个之外的所有成员...");
    Array.Clear(gothicBands, 1, 2);
    for (int i = 0; i < gothicBands.Length; i++)
    {
        // 打印一个名称。
        Console.Write(gothicBands[i] + ", ");
    }
    Console.WriteLine();
}
```

如果你在 `Main()` 中调用此方法，将得到如下所示的输出：

```
=> 使用 System.Array。
-> 这是数组：
Tones on Tail, Bauhaus, Sisters of Mercy,
-> 反转后的数组
Sisters of Mercy, Bauhaus, Tones on Tail,
-> 清除了除一个之外的所有成员...
Sisters of Mercy, , ,
```

请注意，`System.Array` 的许多成员被定义为静态成员，因此在类级别调用（例如，`Array.Sort()` 和 `Array.Reverse()` 方法）。此类方法会传入你想要处理的数组。`System.Array` 的其他成员（例如 `Length` 属性）则绑定在对象级别；因此，你可以直接在数组上调用该成员。

# 源代码

你可以在第 `4` 章的子目录中找到 `FunWithArrays` 应用程序。

## 方法和参数修饰符

在本节开始时，让我们先考察定义方法的细节。就像 `Main()` 方法（请参阅第 3 章）一样，你的自定义方法可以带参数或不带参数，并且可以向调用者返回值或不返回值。正如你将在接下来的几章中看到的，方法可以在类或结构的作用域内实现（也可以在接口类型中定义原型），并且可以使用各种关键字（例如 `static`、`virtual`、`public`、`new`）来修饰其行为。在本文的这一点上，你的每个方法都遵循以下基本格式：

```
// 回想一下，静态方法可以直接调用
// 而无需创建类实例。
class Program
{
    // static returnType MethodName(parameter list) { /* 实现 */ }
    static int Add(int x, int y)
    {
        return x + y;
    }
}
```

### 返回值与表达式主体成员（更新）

你已经了解了返回值的简单方法，例如 `Add()` 方法。C# 6 引入了表达式主体成员，简化了单行方法的语法。例如，`Add()` 可以使用以下语法重写：

```
static int Add(int x, int y) => x + y;
```

这通常被称为语法糖，意味着生成的 IL 代码并无区别。这只是编写方法的另一种方式。有些人觉得它更易读，而另一些人则不这么认为，因此选择哪种风格取决于你（或你的团队）。

此语法也适用于只读成员属性（类和成员属性将在第 5 章中介绍）。

C# 7 将此功能扩展到了单行构造函数、终结器以及属性和索引器上的 `get` 和 `set` 访问器（所有这些都将在本书后续章节中介绍，从第 5 章开始）。在本书中，你将看到表达式主体成员和更传统方法的混合使用。

**注意**

不要对 `=>` 运算符感到惊慌。这是一个 lambda 操作，将在第 10 章中详细讲解。该章还会精确解释表达式主体成员的工作原理。目前，只需将其视为编写单行语句的快捷方式即可。

### 方法参数修饰符

参数传递给函数的默认方式是按值传递。简单来说，如果你没有用参数修饰符标记参数，那么数据的副本会被传递到函数中。正如本章后面所述，具体复制什么内容取决于参数是值类型还是引用类型。

虽然 C# 中方法的定义相当直接，但你可以使用几种方法来控制参数如何传递给所讨论的方法，如表 4-2 所列。

**表 4-2.** C# 参数修饰符

| 参数修饰符 | 含义 |
| --- | --- |
| (无) | 如果参数没有用参数修饰符标记，则假定为按值传递，这意味着被调用的方法接收的是原始数据的副本。 |
| `out` | 输出参数必须由被调用的方法赋值，因此是按引用传递。如果被调用的方法未能给输出参数赋值，则会引发编译器错误。 |
| `ref` | 值最初由调用者赋值，并且被调用的方法可以选择性地修改它（因为数据也是按引用传递的）。如果被调用的方法未能给 `ref` 参数赋值，不会产生编译器错误。 |
| `params` | 此参数修饰符允许你将可变数量的参数作为单个逻辑参数传入。一个方法只能有一个 `params` 修饰符，并且它必须是方法的最后一个参数。实际上，你可能不会经常使用 `params` 修饰符；但请注意，基类库中的许多方法确实使用了这个 C# 语言特性。 |

为了说明这些关键字的用法，创建一个名为 `FunWithMethods` 的控制台应用程序项目。现在，让我们逐一了解每个关键字的作用。

### 弃元

弃元是临时、虚拟的变量，故意不被使用。它们未被赋值，没有值，甚至可能不分配任何内存。这可以带来性能上的好处，但至少能让你的代码更易读。弃元可以与 `out` 参数、元组、模式匹配（第 6 章和第 8 章）一起使用，甚至可以作为独立变量使用。

你可能会想，为什么要给一个废弃变量赋值。在异步编程中，它会派上用场，正如你将在第 19 章中看到的那样。

### 默认的按值参数传递行为

参数传递给函数的默认方式是按值传递。简单来说，如果你没有用参数修饰符标记参数，那么数据的副本会被传递到函数中。正如本章后面所述，具体复制什么内容取决于参数是值类型还是引用类型。目前，假设 `Program` 类中的以下方法对两个按值传递的数值数据类型进行操作：

```
// 参数默认按值传递。
static int Add(int x, int y)
{
    int ans = x + y;
    // 调用者不会看到这些更改，
    // 因为你正在修改原始数据的副本。
    x = 10000;
    y = 88888;
    return ans;
}
```

数值数据属于值类型。因此，如果你在成员的作用域内更改了参数的值，调用者对此毫不知情，因为你是在调用者原始数据的副本上更改值。

```
static void Main(string[] args)
{
    Console.WriteLine("***** 方法乐趣多 *****\n");

    // 按值传递两个变量。
    int x = 9, y = 10;
    Console.WriteLine("调用前: X: {0}, Y: {1}", x, y);
    Console.WriteLine("答案是: {0}", Add(x, y));
    Console.WriteLine("调用后: X: {0}, Y: {1}", x, y);
    Console.ReadLine();
}
```

正如你所期望的那样，`x` 和 `y` 的值在调用 `Add()` 前后保持不变，如下输出所示，因为数据点是按值传递的。因此，调用者看不到 `Add()` 方法内对这些参数所做的任何更改，因为 `Add()` 方法是在数据的副本上操作的。

```
***** 方法乐趣多 *****
调用前: X: 9, Y: 10
答案是: 19
调用后: X: 9, Y: 10
```

### `out` 修饰符（更新版）

接下来，你将了解输出参数的使用。被定义为接受输出参数（通过 `out` 关键字）的方法，有义务在退出方法作用域之前为其分配一个合适的值（如果未能做到，你将收到编译器错误）。

为了说明这一点，下面是 `Add()` 方法的另一个版本，它使用 C# 的 `out` 修饰符返回两个整数的和（请注意，此方法的实际返回值现在是 `void`）：

```
// 输出参数必须由被调用的方法赋值。
static void Add(int x, int y, out int ans)
{
    ans = x + y;
}
```

调用带有输出参数的方法也需要使用 `out` 修饰符。然而，作为输出变量传递的局部变量，在作为输出参数传入之前不需要被赋值（如果你这样做了，调用后原始值会丢失）。编译器允许你传入看似未赋值的数据，原因是被调用的方法必须进行赋值。从 C# 7 开始，`out` 参数在使用前无需声明。换句话说，它们可以在方法调用内部声明，如下所示：

```
Add(90, 90, out int ans);
```

以下代码是一个调用带有内联声明的 `out` 参数的方法的示例：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 方法与乐趣 *****");
    ...
    // 用作输出参数的局部变量无需赋初始值，
    // 前提是第一次使用它们时是作为输出参数。
    // C# 7 允许在方法调用中声明 out 参数
    Add(90, 90, out int ans);
    Console.WriteLine("90 + 90 = {0}", ans);
    Console.ReadLine();
}
```

前面的示例本质上是用于说明；你实际上没有理由使用输出参数来返回求和的结果。然而，C# 的 `out` 修饰符确实有一个有用的目的：它允许调用者从单个方法调用中获取多个输出。

```
// 返回多个输出参数。
static void FillTheseValues(out int a, out string b, out bool c)
{
    a = 9;
    b = "享受你的字符串。";
    c = true;
}
```

调用者可以调用 `FillTheseValues()` 方法。请记住，在调用方法时以及实现方法时，都必须使用 `out` 修饰符。

# 方法参数

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 方法与乐趣 *****");
    ...
    int i; string str; bool b;
    FillTheseValues(out i, out str, out b);
    Console.WriteLine("整数是: {0}", i);
    Console.WriteLine("字符串是: {0}", str);
    Console.WriteLine("布尔值是: {0}", b);
    Console.ReadLine();
}
```

**注意**
C# 7 引入了元组，这是从方法调用中返回多个值的另一种方式。你将在本章后面部分了解更多相关信息。

始终记住，定义输出参数的方法必须在退出方法作用域之前为参数分配一个有效值。因此，以下代码将导致编译器错误，因为输出参数未在方法作用域内赋值：

```csharp
static void ThisWontCompile(out int a)
{
    Console.WriteLine("错误！忘记分配输出参数！");
}
```

最后，如果你不关心 `out` 参数的值，可以使用弃元作为占位符。例如，如果你想确定一个字符串是否为有效的日期格式，但不关心解析后的日期，你可以编写以下代码：

```csharp
if (DateTime.TryParse(dateString, out _)
{
    //执行某些操作
}
```

### `ref` 修饰符

现在考虑 C# 的 `ref` 参数修饰符的使用。当你希望允许方法操作（并且通常更改）在调用者作用域中声明的各种数据点（例如排序或交换例程）时，引用参数是必需的。请注意输出参数和引用参数之间的区别。

- 输出参数在传递给方法之前不需要初始化。原因在于方法必须在退出前为输出参数赋值。
- 引用参数在传递给方法之前必须初始化。原因在于你传递的是对现有变量的引用。如果你不为其赋初始值，那就相当于操作一个未赋值的局部变量。

让我们通过一个交换两个 `string` 变量的方法来检查 `ref` 关键字的使用（当然，这里可以使用任何两种数据类型，包括 `int`、`bool`、`float` 等）。

```csharp
// 引用参数。
public static void SwapStrings(ref string s1, ref string s2)
{
    string tempStr = s1;
    s1 = s2;
    s2 = tempStr;
}
```

该方法可以如下调用：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 方法与乐趣 *****");
    ...
    string str1 = "Flip";
    string str2 = "Flop";
    Console.WriteLine("交换前: {0}, {1} ", str1, str2);
    SwapStrings(ref str1, ref str2);
    Console.WriteLine("交换后: {0}, {1} ", str1, str2);
    Console.ReadLine();
}
```

在这里，调用者为局部字符串数据（`str1` 和 `str2`）分配了初始值。在调用 `SwapStrings()` 返回后，`str1` 现在包含值 `"Flop"`，而 `str2` 报告值为 `"Flip"`。

```
交换前: Flip, Flop
交换后: Flop, Flip
```

**注意**
C# 的 `ref` 参数修饰符关键字将在本章后面的“理解值类型和引用类型”部分中再次讨论。正如你将看到的，该关键字的行为会根据参数是值类型还是引用类型而略有变化。

### `ref` 局部变量和返回值（新增）

除了使用 `ref` 关键字修改参数外，C# 7 还引入了使用和返回在其他位置定义的变量的引用的能力。在展示其工作原理之前，我们先来看一下下面的方法：

```csharp
// 返回数组位置上的值。
public static string SimpleReturn(string[] strArray, int position)
{
    return strArray[position];
}
```

这里传入了一个字符串数组（按值传递）和一个位置值。然后返回该位置上的数组元素值。如果从该方法返回的字符串在方法外部被修改，你可能会认为数组仍然保留原始值。如下代码所示，情况确实如此：

```csharp
#region Ref 局部变量和参数
string[] stringArray = { "one", "two", "three" };
int pos = 1;
Console.WriteLine("=> 使用简单返回");
Console.WriteLine("之前: {0}, {1}, {2} ", stringArray[0], stringArray[1], stringArray[2]);
var output = SimpleReturn(stringArray, pos);
output = "new";
Console.WriteLine("之后: {0}, {1}, {2} ", stringArray[0], stringArray[1], stringArray[2]);
#endregion
```

这段代码在控制台输出以下结果：

```
=> 使用简单返回
之前: one, two, three
之后: one, two, three
```

但是，如果你不想要数组位置上的值，而是想要该数组位置的引用呢？这在 C# 7 之前当然也可以实现，但使用 `ref` 关键字的新功能使其变得更加简单。

需要对简单方法进行两处修改。第一处是，方法必须执行 `return ref [要返回的引用]`，而不是直接的 `return [要返回的值]`。第二处修改是，方法声明也必须包含 `ref` 关键字。像这样创建一个名为 `SampleRefReturn` 的新方法：

```csharp
// 返回一个引用。
public static ref string SampleRefReturn(string[] strArray, int position)
{
    return ref strArray[position];
}
```

这本质上与之前的方法相同，只是添加了两个 `ref` 关键字实例。现在，它返回的是对数组中该位置的引用，而不是该位置保存的值。调用此方法也需要使用 `ref` 关键字，既用于返回变量，也用于方法调用本身，如下所示：

```csharp
ref var refOutput = ref SampleRefReturn(stringArray, pos);
```

对返回的引用所做的任何更改也会更新数组，如下代码所示：

```csharp
#region Ref 局部变量和参数
Console.WriteLine("=> 使用引用返回");
Console.WriteLine("之前: {0}, {1}, {2} ", stringArray[0], stringArray[1], stringArray[2]);
ref var refOutput = ref SampleRefReturn(stringArray, pos);
refOutput = "new";
Console.WriteLine("之后: {0}, {1}, {2} ", stringArray[0], stringArray[1], stringArray[2]);
```

将数组值打印到控制台显示了更改从新方法返回的引用变量的值所带来的影响：

```
=> 使用引用返回
之前: one, two, three
之后: one, new, three
```

关于这个新功能，有一些规则值得注意：

*   标准方法的结果不能赋值给 `ref` 局部变量。该方法必须被创建为 `ref` 返回方法。
*   `ref` 方法内部的局部变量不能作为 `ref` 局部变量返回。以下代码无法工作：

    ```csharp
    ThisWillNotWork(string[] array)
    {
        int foo = 5;
        return ref foo;
    }
    ```

*   此新功能不适用于异步方法（将在第 19 章中介绍）。

### `params` 修饰符

C# 支持使用 `params` 关键字来使用参数数组。要理解这个语言特性，你必须（顾名思义）理解如何操作 C# 数组。如果不是这样，你可能希望在阅读本章后面“理解 C# 数组”一节后再回到本节。

`params` 关键字允许你将数量可变的、类型相同的参数（或通过继承相关的类）作为单个逻辑参数传递给方法。此外，如果调用方传入强类型数组或逗号分隔的项列表，则可以使用标记了 `params` 关键字的参数进行处理。是的，这可能会令人困惑！为了澄清，假设你想创建一个函数，允许调用方传入任意数量的参数并返回计算出的平均值。

如果你将此方法原型设计为接受一个 `double` 数组，这将迫使调用方先定义数组，然后填充数组，最后将其传递给方法。但是，如果你将 `CalculateAverage()` 定义为接受 `double[]` 数据类型的 `params`，调用方只需传入一个逗号分隔的 `double` 列表即可。.NET 运行时会在后台自动将这组 `double` 打包成一个 `double` 类型的数组。

```csharp
// 返回“若干”double 的平均值。
static double CalculateAverage(params double[] values)
{
    Console.WriteLine("你传入了 {0} 个 double。", values.Length);
    double sum = 0;
    if(values.Length == 0)
        return sum;
    for (int i = 0; i < values.Length; i++)
        sum += values[i];
    return (sum / values.Length);
}
```

此方法被定义为接受一个 `double` 类型的参数数组。这个方法实际上是在说：“给我任意数量的 `double`（包括零个），我会计算平均值。” 鉴于此，你可以通过以下任何一种方式调用 `CalculateAverage()`：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 方法的乐趣 *****");
    ...
    // 传入逗号分隔的 double 列表...
    double average;
    average = CalculateAverage(4.0, 3.2, 5.7, 64.22, 87.2);
    Console.WriteLine("数据的平均值是: {0}", average);
    // ...或者传入一个 double 数组。
    double[] data = { 4.0, 3.2, 5.7 };
    average = CalculateAverage(data);
    Console.WriteLine("数据的平均值是: {0}", average);
    // 0 个数的平均值是 0！
    Console.WriteLine("数据的平均值是: {0}", CalculateAverage());
    Console.ReadLine();
}
```

如果你在 `CalculateAverage()` 的定义中没有使用 `params` 修饰符，那么该方法的第一次调用将导致编译器错误，因为编译器会寻找一个接受五个 `double` 参数的 `CalculateAverage()` 版本。

注意：为避免任何歧义，C# 要求一个方法只支持一个 `params` 参数，并且该参数必须是参数列表中的最后一个参数。

正如你可能猜到的，这种技术对调用方来说只是一种便利，因为数组是由 CLR 在必要时创建的。当数组进入被调用方法的作用域时，你可以将其视为一个功能完备的 .NET 数组，它包含 `System.Array` 基类库类型的所有功能。请考虑以下输出：

```
你传入了 5 个 double。
数据的平均值是: 32.864
你传入了 3 个 double。
数据的平均值是: 4.3
你传入了 0 个 double。
数据的平均值是: 0
```

### 定义可选参数

C# 允许你创建包含可选参数的方法。这种技术允许调用者在调用单个方法时，如果对指定的默认值满意，则可以省略认为不必要的参数。

注意：正如你将在第 16 章中看到的，为 C# 添加可选参数的一个关键动机是为了简化与 COM 对象的交互。几个 Microsoft 对象模型（例如 Microsoft Office）通过 COM 对象公开其功能，其中许多对象在很久以前编写时就使用了可选参数，而早期版本的 C# 并不支持。

为了说明可选参数的使用，假设你有一个名为 `EnterLogData()` 的方法，它定义了一个可选参数。

```csharp
static void EnterLogData(string message, string owner = "Programmer")
{
    Console.Beep();
    Console.WriteLine("Error: {0}", message);
    Console.WriteLine("Owner of Error: {0}", owner);
}
```

在这里，最后一个 `string` 参数通过参数定义中的赋值被赋予了默认值 `"Programmer"`。因此，你可以从 `Main()` 中以两种方式调用 `EnterLogData()`。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Methods *****");
    ...
    EnterLogData("Oh no! Grid can't find data");
    EnterLogData("Oh no! I can't find the payroll data", "CFO");
    Console.ReadLine();
}
```

因为第一次调用 `EnterLogData()` 时没有指定第二个 `string` 参数，你会发现程序员是对网格数据丢失负责的人，而 CFO 则放错了工资数据（由第二次方法调用中的第二个参数指定）。

需要注意的一件重要事情是，分配给可选参数的值必须在编译时已知，不能在运行时解析（如果你尝试这样做，将会收到编译时错误！）。为了说明，假设你想用以下额外的可选参数更新 `EnterLogData()`：

```csharp
// 错误！可选参数的默认值必须在编译时已知！
static void EnterLogData(string message,
    string owner = "Programmer", DateTime timeStamp = DateTime.Now)
{
    Console.Beep();
    Console.WriteLine("Error: {0}", message);
    Console.WriteLine("Owner of Error: {0}", owner);
    Console.WriteLine("Time of Error: {0}", timeStamp);
}
```

这将无法编译，因为 `DateTime` 类的 `Now` 属性的值是在运行时解析的，而不是编译时。

注意：为避免歧义，可选参数必须始终放在方法签名的末尾。在非可选参数之前列出可选参数是编译器错误。

### 使用命名参数调用方法

C# 中的另一个语言特性是对命名参数的支持。说实话，乍一看，这个语言构造似乎除了导致代码混乱之外没什么作用。再继续说实话，情况可能确实如此！与可选参数类似，包含对命名参数的支持部分是为了简化与 COM 互操作层交互的过程（再次参见第 16 章）。

命名参数允许你以任意选择的顺序指定参数值来调用方法。因此，你可以选择使用冒号运算符按名称指定每个参数，而不是仅按位置传递参数（在大多数情况下你会这样做）。为了说明命名参数的使用，假设你向 `Program` 类添加了以下方法：

```csharp
static void DisplayFancyMessage(ConsoleColor textColor,
    ConsoleColor backgroundColor, string message)
{
    // 存储旧颜色以便在打印消息后恢复。
    ConsoleColor oldTextColor = Console.ForegroundColor;
    ConsoleColor oldbackgroundColor = Console.BackgroundColor;
    // 设置新颜色并打印消息。
    Console.ForegroundColor = textColor;
    Console.BackgroundColor = backgroundColor;
    Console.WriteLine(message);
    // 恢复之前的颜色。
    Console.ForegroundColor = oldTextColor;
    Console.BackgroundColor = oldbackgroundColor;
}
```

现在，按照 `DisplayFancyMessage()` 的编写方式，你会期望调用者通过传递两个 `ConsoleColor` 变量后跟一个 `string` 类型来调用此方法。然而，使用命名参数，以下调用是完全可行的：

## 命名参数

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Methods *****");
    ...
    DisplayFancyMessage(message: "Wow! Very Fancy indeed!",
        textColor: ConsoleColor.DarkRed,
        backgroundColor: ConsoleColor.White);
    DisplayFancyMessage(backgroundColor: ConsoleColor.Green,
        message: "Testing...",
        textColor: ConsoleColor.DarkBlue);
    Console.ReadLine();
}
```

关于命名参数的一个小“陷阱”是，如果你开始使用位置参数调用方法，则必须在任何命名参数之前列出它们。换句话说，命名参数必须始终放在方法调用的末尾。以下代码是一个示例：

```csharp
// 这是可以的，因为位置参数在命名参数之前列出。
DisplayFancyMessage(ConsoleColor.Blue,
    message: "Testing...",
    backgroundColor: ConsoleColor.White);

// 这是一个错误，因为位置参数在命名参数之后列出。
DisplayFancyMessage(message: "Testing...",
    backgroundColor: ConsoleColor.White,
    ConsoleColor.Blue);
```

撇开这个限制不谈，你可能仍然想知道什么时候会想使用这个语言特性。毕竟，如果你需要为一个方法指定三个参数，为什么还要费心去调换它们的位置呢？

嗯，事实证明，如果你有一个定义了可选参数的方法，这个特性实际上会非常有用。假设 `DisplayFancyMessage()` 已被重写以支持可选参数，并且你分配了合适的默认值。

```csharp
static void DisplayFancyMessage(ConsoleColor textColor = ConsoleColor.Blue,
    ConsoleColor backgroundColor = ConsoleColor.White,
    string message = "Test Message")
{
    ...
}
```

鉴于每个参数都有默认值，命名参数允许调用者只指定那些他们不想使用默认值的参数。因此，如果调用者希望看到 `"Hello!"` 这个值以蓝色文本显示在白色背景上，他们可以简单地指定以下内容：

```csharp
DisplayFancyMessage(message: "Hello!");
```

或者，如果调用者希望看到“Test Message”以蓝色文本打印在绿色背景上，他们可以调用 `DisplayFancyMessage()`。

```csharp
DisplayFancyMessage(backgroundColor: ConsoleColor.Green);
```

如你所见，可选参数和命名参数往往协同工作。为了结束我们对构建 C# 方法的探讨，我需要讨论一下方法重载这个主题。

**源代码**

你可以在第 `4` 章的子目录中找到 `FunWithMethods` 应用程序。

## 理解方法重载

与其他现代面向对象语言一样，`C#` 允许方法被重载。简单来说，当你定义一组名称相同但参数数量（或类型）不同的方法时，该方法就被称为重载方法。

要理解重载为何如此有用，不妨设想一下作为老派 Visual Basic 6.0（`VB6`）开发者的生活。假设你正在使用 `VB6` 构建一组方法，用于返回各种传入数据类型（`Integer`、`Double` 等）的总和。鉴于 `VB6` 不支持方法重载，你需要定义一组本质上做同一件事（返回参数总和）的独特方法。

```vb
' VB6 代码示例。
Public Function AddInts(ByVal x As Integer, ByVal y As Integer) As Integer
AddInts = x + y
End Function
Public Function AddDoubles(ByVal x As Double, ByVal y As Double) As Double
AddDoubles = x + y
End Function
Public Function AddLongs(ByVal x As Long, ByVal y As Long) As Long
AddLongs = x + y
End Function
```

这样的代码不仅难以维护，而且调用者还必须痛苦地记住每个方法的名称。使用重载，你可以让调用者调用一个名为 `Add()` 的单一方法。再次强调，关键在于确保每个版本的方法都有一组不同的参数（仅返回类型不同的方法并不具备足够的唯一性）。

**注意**

正如第 9 章所述，可以构建泛型方法，将重载的概念提升到新高度。使用泛型，你可以为方法实现定义类型占位符，这些占位符在你调用该成员时被指定。

为了亲身体验，创建一个名为 `MethodOverloading` 的控制台应用程序项目。现在，考虑以下类定义：

```csharp
// C# 代码。
class Program
{
static void Main(string[] args)
{
}
// 重载的 Add() 方法。
static int Add(int x, int y)
{ return x + y; }
static double Add(double x, double y)
{ return x + y; }
static long Add(long x, long y)
{ return x + y; }
}
```

现在，调用者只需使用所需的参数调用 `Add()`，编译器就会欣然接受，因为它能够根据提供的参数解析出要调用的正确实现。

```csharp
static void Main(string[] args)
{
Console.WriteLine("***** 方法重载的乐趣 *****\n");
// 调用 Add() 的 int 版本
Console.WriteLine(Add(10, 10));
// 调用 Add() 的 long 版本（使用新的数字分隔符）
Console.WriteLine(Add(900_000_000_000, 900_000_000_000));
// 调用 Add() 的 double 版本
Console.WriteLine(Add(4.3, 4.4));
Console.ReadLine();
}
```

Visual Studio IDE 在调用重载方法时也会提供帮助。当你输入重载方法的名称（例如你的老朋友 `Console.WriteLine()`）时，IntelliSense 会列出该方法的每个版本。请注意，你可以使用图 4-1 中所示的上下箭头键循环浏览重载方法的每个版本。

![A340876_8_En_4_Fig1_HTML.jpg](img/A340876_8_En_4_Fig1_HTML.jpg)

**图 4-1.** 重载方法的 Visual Studio IntelliSense

**源代码**

你可以在第 `4` 章的子目录中找到 `MethodOverloading` 应用程序。

## 局部函数（新特性）

`C# 7` 引入的另一个新特性是在方法内部创建方法的能力，官方称之为**局部函数**。局部函数是在另一个函数内部声明的函数。

**注意**

在本文中，到目前为止我们一直使用术语“方法”。为什么我突然引入了“函数”这个术语？它和方法有什么不同吗？从学术上讲，可以认为它们是不同的。实际上，它们可以互换使用。在本文中，将方法和函数视为等同。这个新特性官方命名为局部函数，我不想仅仅为了本文的一致性而更改名称。从现在开始，我将重新称它们为方法。

要了解其工作原理，请创建一个名为 `FunWithLocalFunctions` 的新控制台应用程序项目。举个例子，假设你想扩展上一节中的 `Add()` 示例，加入对输入的验证。有很多方法可以实现这一点，一种简单的方法是将验证直接添加到 `Add()` 方法中。我们就采用这种方式，将之前的示例更新如下：

```csharp
static int Add(int x, int y)
{
//在此处进行一些验证
return x + y;
}
```

如你所见，没有大的变化。只有一个注释，表明真正的代码应该做一些事情。如果你想将方法的实际目的（返回参数总和）与参数验证分离开来呢？你可以创建额外的方法，并从 `Add()` 方法中调用它们。但这需要创建另一个仅供一个其他方法使用的方法。也许这有点小题大做。这个新特性允许你先进行验证，然后将方法的真正目标封装在 `AddWrapper()` 方法内部定义的方法中，如下所示：

# 理解 `enum` 类型

回顾第 1 章，.NET 类型系统由类、结构、枚举、接口和委托组成。为了开始探索这些类型，让我们通过一个名为 `FunWithEnums` 的新控制台应用程序项目来了解枚举（或简称为 `enum`）的作用。

**注意：** 不要将术语 `enum` 与枚举器混淆；它们是完全不同的概念。`enum` 是一种自定义的名称-值对数据类型。枚举器是实现名为 `IEnumerable` 的 .NET 接口的类或结构。通常，该接口在集合类以及 `System.Array` 类上实现。正如你将在第 8 章中看到的，支持 `IEnumerable` 的对象可以在 `foreach` 循环中使用。

在构建系统时，创建一组映射到已知数值的符号名称通常很方便。例如，如果你正在创建一个薪资系统，你可能希望使用诸如副总裁、经理、承包商和普通员工之类的常量来引用员工类型。正是出于这个原因，`C#` 支持自定义枚举的概念。例如，下面是一个名为 `EmpType` 的枚举（你可以将其定义在与 `Program` 类相同的文件中，就在类定义之前）：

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

`EmpType` 枚举定义了四个命名常量，对应于离散的数值。默认情况下，第一个元素被设置为值零 (0)，随后按 n+1 递增。你可以根据需要自由更改初始值。例如，如果合理地将 `EmpType` 的成员编号为 102 到 105，你可以这样做：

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

枚举不一定需要遵循顺序排列，也不需要有唯一的值。如果（出于某种原因）像这样建立你的 `EmpType` 是合理的，编译器仍然会满意：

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

## 控制 `enum` 的底层存储

默认情况下，用于保存枚举值的存储类型是 `System.Int32`（`C#` 中的 `int`）；但是，你可以根据自己的喜好更改它。`C#` 枚举可以以类似的方式为任何核心系统类型（`byte`、`short`、`int` 或 `long`）定义。例如，如果你想将 `EmpType` 的底层存储值设置为 `byte` 而不是 `int`，可以编写以下代码：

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

如果你正在构建一个将部署到低内存设备并需要尽可能节省内存的 .NET 应用程序，更改枚举的底层类型会很有帮助。当然，如果你确实将枚举设置为使用 `byte` 作为存储，那么每个值都必须在其范围内！例如，以下版本的 `EmpType` 将导致编译器错误，因为值 999 超出了 `byte` 的范围：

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

## 声明 `enum` 变量

一旦你确定了枚举的范围和存储类型，就可以用它来代替所谓的魔法数字。因为枚举只不过是一种用户定义的数据类型，所以你可以将它们用作函数返回值、方法参数、局部变量等。假设你有一个名为 `AskForBonus()` 的方法，它接受一个 `EmpType` 变量作为唯一参数。根据传入参数的值，你将打印出对加薪请求的适当回应。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("**** Fun with Enums *****");
        // 创建一个 EmpType 变量。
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
                Console.WriteLine("不如换成股票期权？");
                break;
            case EmpType.Grunt:
                Console.WriteLine("你是在开玩笑吧...");
                break;
            case EmpType.Contractor:
                Console.WriteLine("你拿到的钱已经够多了...");
                break;
            case EmpType.VicePresident:
                Console.WriteLine("非常好，先生！");
                break;
        }
    }
}
```

请注意，当你为 `enum` 变量赋值时，必须将 `enum` 名称（`EmpType`）限定到值（`Grunt`）。由于枚举是一组固定的名称-值对，将 `enum` 变量设置为枚举类型未直接定义的值是非法的。

```csharp
static void ThisMethodWillNotCompile()
{
    // 错误！SalesManager 不在 EmpType 枚举中！
    EmpType emp = EmpType.SalesManager;

    // 错误！忘记将 Grunt 值限定到 EmpType 枚举！
    emp = Grunt;
}
```

## `System.Enum` 类型

.NET 枚举的有趣之处在于它们从 `System.Enum` 类类型中获得功能。该类定义了许多方法，允许你查询和转换给定的枚举。一个有用的方法是静态的 `Enum.GetUnderlyingType()`，顾名思义，它返回用于存储枚举类型值的数据类型（在当前 `EmpType` 声明的情况下是 `System.Byte`）。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("**** Fun with Enums *****");
    // 创建一个承包商类型。
    EmpType emp = EmpType.Contractor;
    AskForBonus(emp);

    // 打印枚举的存储类型。
    Console.WriteLine("EmpType 使用 {0} 进行存储",
        Enum.GetUnderlyingType(emp.GetType()));
    Console.ReadLine();
}
```

如果你查看 Visual Studio 对象浏览器，你将能够验证 `Enum.GetUnderlyingType()` 方法要求你传入一个 `System.Type` 作为第一个参数。正如在第 15 章中详细讨论的，`Type` 表示给定 .NET 实体的元数据描述。

# 局部函数

包含的 `Add()` 方法只能从包装它的 `AddWrapper()` 方法中调用。所以，我确信你正在思考的问题是：“这给我带来了什么好处？”对于这个例子，答案很简单，好处微乎其微（如果有的话）。这个特性被添加到 `C#` 规范中，是为了自定义迭代器方法（第 8 章）和异步方法（第 19 章），当你学习到这些主题时，就会看到它的好处。

```csharp
static int AddWrapper(int x, int y)
{
    //在此处进行一些验证
    return Add();
    int Add()
    {
        return x + y;
    }
}
```

## 源代码

你可以在第 `4` 章的子目录中找到 `LocalFunctions` 应用程序。

至此，我们初步探讨了如何使用 `C#` 语法构建方法。接下来，让我们看看如何构建和操作枚举与结构。

获取元数据的一种可能方式（如前所示）是使用 `GetType()` 方法，该方法在 .NET 基类库中的所有类型中都是通用的。另一种方法是使用 C# 的 `typeof` 运算符。这样做的一个好处是，你不需要拥有要获取其元数据描述的实体的变量。

```csharp
// 这次使用 typeof 来提取 Type。
Console.WriteLine("EmpType 使用 {0} 进行存储",
    Enum.GetUnderlyingType(typeof(EmpType)));
```

##### 动态发现枚举的名称-值对

除了 `Enum.GetUnderlyingType()` 方法之外，所有 C# 枚举都支持一个名为 `ToString()` 的方法，该方法返回当前枚举值的字符串名称。以下代码是一个示例：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("**** Fun with Enums *****");
    EmpType emp = EmpType.Contractor;
    AskForBonus(emp);
    // 输出 "emp is a Contractor"。
    Console.WriteLine("emp is a {0}.", emp.ToString());
    Console.ReadLine();
}
```

如果你有兴趣发现给定枚举变量的值（而不是其名称），你可以简单地将 `enum` 变量强制转换为其底层存储类型。以下是一个示例：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("**** Fun with Enums *****");
    EmpType emp = EmpType.Contractor;
    ...
    // 输出 "Contractor = 100"。
    Console.WriteLine("{0} = {1}", emp.ToString(), (byte)emp);
    Console.ReadLine();
}
```

**注意**

静态方法 `Enum.Format()` 通过指定所需的格式标志，提供了更精细的格式化选项。有关 `System.Enum.Format()` 方法的完整详细信息，请查阅 .NET Framework 4.7 SDK 文档。

`System.Enum` 还定义了另一个名为 `GetValues()` 的静态方法。该方法返回一个 `System.Array` 实例。数组中的每一项都对应于指定枚举的一个成员。考虑以下方法，它将打印出你作为参数传入的任何枚举中的每个名称-值对：

```csharp
// 此方法将打印出任何枚举的详细信息。
static void EvaluateEnum(System.Enum e)
{
    Console.WriteLine("=> Information about {0}", e.GetType().Name);
    Console.WriteLine("Underlying storage type: {0}",
        Enum.GetUnderlyingType(e.GetType()));
    // 获取传入参数的所有名称-值对。
    Array enumData = Enum.GetValues(e.GetType());
    Console.WriteLine("This enum has {0} members.", enumData.Length);
    // 现在使用 D 格式标志显示字符串名称和关联值（参见第 3 章）。
    for(int i = 0; i < enumData.Length; i++)
    {
        Console.WriteLine("Name: {0}, Value: {0:D}",
            enumData.GetValue(i));
    }
    Console.WriteLine();
}
```

为了测试这个新方法，请更新你的 `Main()` 方法，创建几个在 `System` 命名空间中声明的枚举类型的变量（以及一个 `EmpType` 枚举，以示完整）。以下代码是一个示例：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("**** Fun with Enums *****");
    ...
    EmpType e2 = EmpType.Contractor;
    // 这些类型是 System 命名空间中的枚举。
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

正如你将在本书中看到的，枚举在 .NET 基类库中被广泛使用。例如，ADO.NET 使用大量枚举来表示数据库连接的状态（例如，已打开或已关闭）或 `DataTable` 中行的状态（例如，已更改、新增或已分离）。因此，当你使用任何枚举时，请始终记住，你可以使用 `System.Enum` 的成员与名称-值对进行交互。

**源代码**

你可以在 `Chapter` `4` 子目录中找到 `FunWithEnums` 项目。

### 理解结构（又称值类型）

现在你已经理解了枚举类型的作用，让我们来研究一下 .NET 结构（或简称为 `struct`）的使用。结构类型非常适合在你的应用程序中对数学、几何和其他“原子”实体进行建模。结构（如枚举）是一种用户定义的类型；然而，结构不仅仅是名称-值对的集合。相反，结构是可以包含任意数量的数据字段以及对这些字段进行操作成员的类型。

**注意**

如果你有面向对象编程的背景，你可以将结构视为“轻量级类类型”，因为结构提供了一种定义支持封装但无法用于构建相关类型家族的类型的方法。当你需要通过继承构建相关类型家族时，你将需要使用类类型。

从表面上看，定义和使用结构的过程很简单，但俗话说，细节决定成败。为了开始理解结构类型的基础知识，创建一个名为 `FunWithStructures` 的新项目。在 C# 中，结构是使用 `struct` 关键字定义的。定义一个名为 `Point` 的新结构，它定义了两个 `int` 类型的成员变量和一组用于与所述数据进行交互的方法。

```csharp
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

在这里，你使用 `public` 关键字定义了两个整数字段（`X` 和 `Y`），这是一个访问控制修饰符（第 5 章将进一步讨论）。使用 `public` 关键字声明数据可确保调用者能够通过给定的 `Point` 变量（使用点运算符）直接访问数据。

**注意**

在类或结构中定义公共数据通常被认为是不良风格。相反，你应该定义私有数据，并通过公共属性进行访问和更改。这些细节将在第 5 章中讨论。

这是一个 `Main()` 方法，它对 `Point` 类型进行了测试：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** A First Look at Structures *****\n");
    // 创建一个初始 Point。
    Point myPoint;
    myPoint.X = 349;
    myPoint.Y = 76;
    myPoint.Display();
    // 调整 X 和 Y 值。
    myPoint.Increment();
    myPoint.Display();
    Console.ReadLine();
}
```

输出正如你所预期的那样。

```
***** A First Look at Structures *****
X = 349, Y = 76
X = 350, Y = 77
```

#### 创建结构变量

# 创建结构变量

创建结构变量时，有多种选择。这里，你只需创建一个 `Point` 变量，并在调用其成员之前，为每个公共字段数据赋值。如果在使用结构之前没有为每个公共字段数据（本例中的 `X` 和 `Y`）赋值，将会收到编译器错误。

```csharp
// 错误！未给 Y 赋值。
Point p1;
p1.X = 10;
p1.Display();
// 正确！使用前两个字段均已赋值。
Point p2;
p2.X = 10;
p2.Y = 10;
p2.Display();
```

另一种方法是使用 C# 的 `new` 关键字创建结构变量，这将调用结构的默认构造函数。根据定义，默认构造函数不接受任何参数。调用结构默认构造函数的好处在于，每个字段数据都会自动设置为其默认值。

```csharp
// 使用默认构造函数将所有字段设置为默认值。
Point p1 = new Point();
// 输出 X=0,Y=0。
p1.Display();
```

也可以使用自定义构造函数来设计结构。这样，你可以在创建变量时指定字段数据的值，而不必逐个字段地设置每个数据成员。第 5 章将详细讲解构造函数；不过，为了说明问题，请用以下代码更新 `Point` 结构：

```csharp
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

```csharp
// 调用自定义构造函数。
Point p2 = new Point(50, 60);
// 输出 X=50,Y=60。
p2.Display();
```

如前所述，表面上使用结构非常简单。然而，要加深对此类型的理解，你需要探索 .NET 值类型与 .NET 引用类型之间的区别。

**源代码**

你可以在 `Chapter` `4` 子目录中找到 `FunWithStructures` 项目。

## 理解值类型和引用类型

**注意**

以下关于值类型和引用类型的讨论假设你具备面向对象编程的背景。如果情况并非如此，你可能想先跳到本章的“理解 C# 可空类型”一节，并在阅读完第 5 章和第 6 章后再返回本节。

与数组、字符串或枚举不同，C# 结构在 .NET 库中没有同名的表示形式（即没有 `System.Structure` 类），而是隐式派生自 `System.ValueType`。简单来说，`System.ValueType` 的作用是确保派生类型（例如任何结构）分配在栈上，而不是垃圾回收堆上。简而言之，分配在栈上的数据可以快速创建和销毁，因为其生命周期由定义它的作用域决定。而堆上分配的数据则由 .NET 垃圾回收器监控，其生命周期由多种因素决定，这将在第 13 章中讨论。

从功能上讲，`System.ValueType` 的唯一目的是重写 `System.Object` 定义的虚方法，以使用基于值的语义而非基于引用的语义。你可能知道，重写是更改基类中定义的虚（或可能抽象）方法实现的过程。`ValueType` 的基类是 `System.Object`。事实上，`System.ValueType` 定义的实例方法与 `System.Object` 的实例方法完全相同。

```csharp
// 结构和枚举隐式扩展 System.ValueType。
public abstract class ValueType : object
{
    public virtual bool Equals(object obj);
    public virtual int GetHashCode();
    public Type GetType();
    public virtual string ToString();
}
```

鉴于值类型使用基于值的语义，结构（包括所有数值数据类型 [`int`、`float`] 以及任何 `enum` 或结构）的生命周期是可预测的。当结构变量超出定义它的作用域时，它会立即从内存中移除。

```csharp
// 当方法返回时，局部结构会从栈中弹出。
static void LocalValueTypes()
{
    // 记住！"int" 实际上是一个 System.Int32 结构。
    int i = 0;
    // 记住！Point 是一个结构类型。
    Point p = new Point();
} // 此处 "i" 和 "p" 从栈中弹出！
```

### 包含引用类型的值类型

现在你对值类型和引用类型的基本区别有了更好的理解，让我们来看一个更复杂的例子。假设你有以下引用（类）类型，它维护一个可以通过自定义构造函数设置的 `string` 信息：

```csharp
class ShapeInfo
{
    public string InfoString;
    public ShapeInfo(string info)
    {
        InfoString = info;
    }
}
```

现在假设你想在一个名为 `Rectangle` 的值类型中包含一个此类的变量。为了允许调用者设置内部 `ShapeInfo` 成员变量的值，你还提供了一个自定义构造函数。以下是 `Rectangle` 类型的完整定义：

```csharp
struct Rectangle
{
    // Rectangle 结构包含一个引用类型成员。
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
        Console.WriteLine("String = {0}, Top = {1}, Bottom = {2}, " +
            "Left = {3}, Right = {4}",
            RectInfo.InfoString, RectTop, RectBottom, RectLeft, RectRight);
    }
}
```

至此，你已经在值类型中包含了一个引用类型。现在最关键的问题是，如果你将一个 `Rectangle` 变量赋值给另一个，会发生什么？根据你已经了解的值类型知识，可以正确推断出整数数据（它实际上是一个结构——`System.Int32`）对于每个 `Rectangle` 变量应该是独立的实体。但内部的引用类型呢？对象的状态会被完全复制，还是对该对象的引用会被复制？为了回答这个问题，请定义以下方法并从 `Main()` 中调用它：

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
    r2.RectInfo.InfoString = "This is new info!";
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
String = This is new info!, Top = 10, Bottom = 50, Left = 10, Right = 50
String = This is new info!, Top = 10, Bottom = 4444, Left = 10, Right = 50
```

如你所见，当你使用 `r2` 引用更改信息字符串的值时，`r1` 引用显示相同的值。默认情况下，当一个值类型包含其他引用类型时，赋值会导致引用的复制。这样，你就有了两个独立的结构，每个结构都包含一个指向内存中同一对象的引用（即浅拷贝）。当你想要执行深拷贝（将内部引用的状态完全复制到一个新对象中）时，一种方法是实现 `ICloneable` 接口（正如你将在第 8 章中所做的那样）。

`源代码`

你可以在 `Chapter 4` 子目录中找到 `ValueAndReferenceTypes` 项目。

## 按值传递引用类型

显然，引用类型或值类型都可以作为参数传递给方法。然而，按引用传递引用类型（例如，一个类）与按值传递它有着显著区别。为了理解这种差异，假设你有一个简单的 `Person` 类，定义在一个名为 `RefTypeValTypeParams` 的新控制台应用程序项目中，定义如下：

```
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

现在，如果你创建一个允许调用者按值传递 `Person` 对象的方法（注意没有参数修饰符，例如 `out` 或 `ref`），会发生什么？

```
static void SendAPersonByValue(Person p)
{
// 改变 "p" 的年龄？
p.personAge = 99;
// 调用者会看到这个重新赋值吗？
p = new Person("Nikki", 99);
}
```

请注意 `SendAPersonByValue()` 方法如何尝试将传入的 `Person` 引用重新赋值给一个新的 `Person` 对象，同时也更改了一些状态数据。现在，让我们使用以下 `Main()` 方法来测试这个方法：

```
static void Main(string[] args)
{
// 按值传递引用类型。
Console.WriteLine("***** Passing Person object by value *****");
Person fred = new Person("Fred", 12);
Console.WriteLine("\nBefore by value call, Person is:");
fred.Display();
SendAPersonByValue(fred);
Console.WriteLine("\nAfter by value call, Person is:");
fred.Display();
Console.ReadLine();
}
```

以下是此调用的输出：

```
***** Passing Person object by value *****
Before by value call, Person is:
Name: Fred, Age: 12
After by value call, Person is:
Name: Fred, Age: 99
```

如你所见，`personAge` 的值已被修改。这种行为似乎与按值传递参数的含义相悖。既然你能够更改传入的 `Person` 的状态，那么被复制的是什么？答案是：指向调用者对象的引用的副本。因此，由于 `SendAPersonByValue()` 方法与调用者指向同一个对象，所以可以更改该对象的状态数据。但无法做到的是重新赋值该引用所指向的对象。

## 按引用传递引用类型

现在假设你有一个 `SendAPersonByReference()` 方法，它按引用传递一个引用类型（注意 `ref` 参数修饰符）。

```
static void SendAPersonByReference(ref Person p)
{
// 更改 "p" 的一些数据。
p.personAge = 555;
// "p" 现在指向堆上的一个新对象！
p = new Person("Nikki", 999);
}
```

正如你所料，这为被调用者如何操作传入参数提供了完全的灵活性。被调用者不仅可以更改对象的状态，如果它愿意，还可以将引用重新赋值给一个新的 `Person` 对象。现在思考一下以下更新后的 `Main()` 方法：

```
static void Main(string[] args)
{
// 按引用传递引用类型。
Console.WriteLine("***** Passing Person object by reference *****");
...
Person mel = new Person("Mel", 23);
Console.WriteLine("Before by ref call, Person is:");
mel.Display();
SendAPersonByReference(ref mel);
Console.WriteLine("After by ref call, Person is:");
mel.Display();
Console.ReadLine();
}
```

请注意以下输出：

```
***** Passing Person object by reference *****
Before by ref call, Person is:
Name: Mel, Age: 23
After by ref call, Person is:
Name: Nikki, Age: 999
```

如你所见，一个名为 `Mel` 的对象在调用后返回时变成了一个名为 `Nikki` 的对象，因为该方法能够更改传入引用在内存中所指向的对象。在传递引用类型时需要牢记的金科玉律如下：

- 如果引用类型是按引用传递的，被调用者可以更改对象状态数据的值，以及它所引用的对象。

- 如果引用类型是按值传递的，被调用者可以更改对象状态数据的值，但不能更改它所引用的对象。

`源代码`

你可以在第 `4` 章的 `Chapter` 子目录中找到 `RefTypeValTypeParams` 项目。

### 关于值类型和引用类型的最终细节

为了总结这个主题，请考虑表 4-3 中的信息，该表总结了值类型和引用类型之间的核心区别。

**表 4-3.** 值类型与引用类型对比

| 有趣的问题 | 值类型 | 引用类型 |
| --- | --- | --- |
| 对象分配在哪里？ | 分配在栈上。 | 分配在托管堆上。 |
| 变量如何表示？ | 值类型变量是本地副本。 | 引用类型变量指向已分配实例所占用的内存。 |
| 基类型是什么？ | 隐式扩展 `System.ValueType`。 | 可以从任何其他类型派生（除了 `System.ValueType`），只要该类型不是“密封的”（更多细节见第 6 章）。 |
| 此类型能否作为其他类型的基类型？ | 不能。值类型始终是密封的，不能被继承。 | 可以。如果该类型不是密封的，它可以作为其他类型的基类型。 |
| 默认的参数传递行为是什么？ | 变量按值传递（即，变量的副本被传递到被调用的函数中）。 | 对于引用类型，引用是按值复制的。 |
| 此类型能否重写 `System.Object.Finalize()`？ | 不能。 | 可以，间接地（更多细节见第 13 章）。 |
| 我可以为此类型定义构造函数吗？ | 可以，但默认构造函数是保留的（即，你的自定义构造函数必须都有参数）。 | 当然可以！ |
| 此类型的变量何时消亡？ | 当它们超出定义的作用域时。 | 当对象被垃圾回收时。 |

尽管存在差异，值类型和引用类型都具有实现接口的能力，并且可以支持任意数量的字段、方法、重载运算符、常量、属性和事件。

### 理解 C# 可空类型

让我们通过一个名为 `NullableTypes` 的控制台应用程序项目来探讨可空数据类型的作用。如你所知，C# 数据类型具有固定的范围，并在 `System` 命名空间中表示为一种类型。例如，`System.Boolean` 数据类型可以被赋值为集合 `{true, false}` 中的值。现在，回想一下，所有数值数据类型（以及 `Boolean` 数据类型）都是值类型。值类型永远不能被赋值为 `null`，因为 `null` 用于建立空对象引用。

```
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

# C# 可空数据类型

C# 支持可空数据类型的概念。简单来说，可空类型可以表示其基础类型的所有值，再加上 `null` 值。因此，如果你声明一个可空的 `bool`，它可以被赋值为集合 `{true, false, null}` 中的值。这在处理关系数据库时非常有用，因为数据库表中经常会出现未定义的列。如果没有可空数据类型的概念，在 C# 中就没有方便的方法来表示一个没有值的数值数据点。

要定义一个可空变量类型，需要在基础数据类型后加上问号符号（`?`）。请注意，此语法仅适用于值类型。如果你尝试创建一个可空引用类型（包括 `string`），将会引发编译时错误。与非可空变量一样，局部可空变量在使用前必须被赋予初始值。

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

在 C# 中，`?` 后缀表示法是创建泛型 `System.Nullable<T>` 结构类型实例的简写形式。虽然你将在第 9 章中学习泛型，但理解 `System.Nullable<T>` 类型提供了一组所有可空类型都可以使用的成员是很重要的。

例如，你可以通过 `HasValue` 属性或 `!=` 运算符以编程方式发现可空变量是否确实被赋值为 `null`。可空类型的赋值可以直接获取，也可以通过 `Value` 属性获取。实际上，鉴于 `?` 后缀只是使用 `Nullable<T>` 的简写，你可以像下面这样实现你的 `LocalNullableVariables()` 方法：

```csharp
static void LocalNullableVariablesUsingNullable()
{
    // 使用 Nullable 定义一些局部可空类型。
    Nullable<int> nullableInt = 10;
    Nullable<double> nullableDouble = 3.14;
    Nullable<bool> nullableBool = null;
    Nullable<char> nullableChar = 'a';
    Nullable<int>[] arrayOfNullableInts = new Nullable<int>[10];
}
```

## 使用可空类型

如前所述，可空数据类型在与数据库交互时特别有用，因为数据表中的列可能有意为空（例如，未定义）。为了说明这一点，假设有以下类，它模拟了访问一个包含两列可能为 `null` 的表的数据库的过程。请注意，`GetIntFromDatabase()` 方法没有为可空整数成员变量赋值，而 `GetBoolFromDatabase()` 方法则为 `bool?` 成员赋了一个有效值。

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

现在，假设有以下 `Main()` 方法，它调用了 `DatabaseReader` 类的每个成员，并使用 `HasValue` 和 `Value` 成员以及 C# 相等运算符（确切地说是“不等于”）来发现赋值情况：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 可空数据类型趣谈 *****\n");
    DatabaseReader dr = new DatabaseReader();
    // 从“数据库”获取整数。
    int? i = dr.GetIntFromDatabase();
    if (i.HasValue)
        Console.WriteLine("'i' 的值是: {0}", i.Value);
    else
        Console.WriteLine("'i' 的值未定义。");
    // 从“数据库”获取布尔值。
    bool? b = dr.GetBoolFromDatabase();
    if (b != null)
        Console.WriteLine("'b' 的值是: {0}", b.Value);
    else
        Console.WriteLine("'b' 的值未定义。");
    Console.ReadLine();
}
```

## 空合并运算符

接下来需要注意的一点是，任何可能具有 `null` 值的变量（即引用类型变量或可空值类型变量）都可以使用 C# 的 `??` 运算符，其正式名称为空合并运算符。如果检索到的值实际上是 `null`，此运算符允许你为可空类型赋值。对于此示例，假设如果 `GetIntFromDatabase()` 返回的值是 `null`，你想将一个局部可空整数赋值为 100（当然，这个方法被编程为总是返回 `null`，但我相信你明白大意）。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 可空数据类型趣谈 *****\n");
    DatabaseReader dr = new DatabaseReader();
    ...
    // 如果 GetIntFromDatabase() 返回的值是 null，
    // 则将局部变量赋值为 100。
    int myData = dr.GetIntFromDatabase() ?? 100;
    Console.WriteLine("myData 的值: {0}", myData);
    Console.ReadLine();
}
```

使用 `??` 运算符的好处是它提供了传统 `if`/`else` 条件语句的更紧凑版本。但是，如果你愿意，也可以编写以下功能等效的代码，以确保如果返回的值为 `null`，它确实会被设置为 100：

```csharp
// 不使用 ?? 语法的长格式写法。
int? moreData = dr.GetIntFromDatabase();
if (!moreData.HasValue)
    moreData = 100;
Console.WriteLine("moreData 的值: {0}", moreData);
```

## 空条件运算符

编写软件时，通常需要检查传入的参数（即从类型成员（方法、属性、索引器）返回的值）是否为 `null`。例如，假设有一个方法，它接受一个字符串数组作为唯一参数。为了安全起见，你可能希望在继续操作之前先检查 `null`。这样，如果数组为空，就不会出现运行时错误。以下是执行此类检查的传统方式：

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

这里，你使用了一个条件作用域来确保如果数组为 `null`，则不会访问 `string` 数组的 `Length` 属性。如果调用者未能创建数据数组，并像这样调用你的方法，你仍然是安全的，不会触发运行时错误：

```csharp
TesterMethod(null);
```

在 C# 语言的当前版本中，现在可以利用空条件运算符标记（一个问号，放在变量类型之后、访问运算符之前）来简化之前的错误检查。现在，你可以编写以下代码，而不是显式构建一个条件语句来检查 `null`：

```csharp
static void TesterMethod(string[] args)
{
    // 在访问数组数据之前，我们应该检查是否为 null！
    Console.WriteLine($"你向我发送了 {args?.Length} 个参数。");
}
```

在这种情况下，你没有使用条件语句。相反，你直接在 `string` 数组变量后面添加了 `?` 运算符。如果该变量为 `null`，则其对 `Length` 属性的调用不会引发运行时错误。如果你想打印一个实际值，可以利用空合并运算符来分配一个默认值，如下所示：

```
Console.WriteLine($"你向我发送了 {args?.Length ?? 0} 个参数。");
```

在编码的其他一些领域，新的 C# 6.0 空条件运算符将非常方便，尤其是在处理委托和事件时。但是，由于这些主题将在本书后面部分（参见第 10 章）才涉及，我们将暂时搁置其他用例。至此，你对 C# 编程语言的初步探索就完成了！在第 5 章中，你将开始深入探讨面向对象开发的细节。

源代码

你可以在 `Chapter 4` 子目录中找到 `NullableTypes` 应用程序。

### 元组（新增）

为了结束本章，让我们通过一个名为 `FunWithTuples` 的最终控制台应用程序项目来研究元组的作用。正如本章前面提到的，使用 `out` 参数的一种方法是从方法调用中检索多个值。虽然这样做确实可行，但这有点取巧。使用为此设计的构造要好得多。

元组是包含多个字段的轻量级数据结构，实际上是在 C# 6 中添加的，但功能非常有限。字段未经验证，你不能定义自己的方法，而且（可能）更重要的是，每个属性都是引用类型，可能会导致内存和性能问题。

在 C# 7 中，元组使用新的 `ValueTuple` 数据类型而不是引用类型，从而可能节省大量内存。`ValueTuple` 数据类型根据元组的属性数量创建不同的结构体。C# 7 中增加的另一个功能是，元组中的每个属性都可以被赋予一个特定的名称（就像变量一样），这大大增强了可用性。

#### 元组入门

理论够了，让我们写一些代码吧！要创建一个元组，只需将要分配给元组的值括在圆括号中，如下所示：

```
("a", 5, "c")
```

请注意，它们不必都是相同的数据类型。圆括号结构也用于将元组分配给变量（或者你可以使用 `var` 关键字，编译器会为你分配数据类型）。要将前面的示例分配给一个变量，以下两行代码实现相同的效果。`values` 变量将是一个包含两个 `string` 属性和一个 `int` 属性的元组。

```
(string, int, string) values = ("a", 5, "c");
var values = ("a", 5, "c");
```

注意

如果前面的代码无法编译，你将需要安装 `System.ValueTuple` NuGet 包。在解决方案资源管理器中右键单击项目名称，选择管理 NuGet 包，当 NuGet 包管理器加载后，单击左上角的浏览。接下来，在搜索框中输入 `System.ValueTuple`，然后单击安装。我在 Windows 10 上运行 VS 2017 Community 版，不需要安装它就能支持元组。但是，你的配置可能不同。

默认情况下，编译器为每个属性分配名称 `ItemX`，其中 `X` 表示元组中基于 1 的位置。对于前面的示例，属性名称是 `Item1`、`Item2` 和 `Item3`。访问它们的方式如下：

```
Console.WriteLine($"第一项: {values.Item1}");
Console.WriteLine($"第二项: {values.Item2}");
Console.WriteLine($"第三项: {values.Item3}");
```

还可以在语句的右侧或左侧为元组中的每个属性添加特定名称。虽然在语句的两侧都分配名称不是编译器错误，但如果这样做，右侧将被忽略，仅使用左侧的名称。以下两行代码展示了在左侧和右侧设置名称，并达到相同效果：

```
(string FirstLetter, int TheNumber, string SecondLetter) valuesWithNames = ("a", 5, "c");
var valuesWithNames2 = (FirstLetter: "a", TheNumber: 5, SecondLetter: "c");
```

现在，可以使用字段名称以及 `ItemX` 表示法来访问元组上的属性，如下面的代码所示：

```
Console.WriteLine($"第一项: {valuesWithNames.FirstLetter}");
Console.WriteLine($"第二项: {valuesWithNames.TheNumber}");
Console.WriteLine($"第三项: {valuesWithNames.SecondLetter}");
// 使用 Item 表示法仍然有效！
Console.WriteLine($"第一项: {valuesWithNames.Item1}");
Console.WriteLine($"第二项: {valuesWithNames.Item2}");
Console.WriteLine($"第三项: {valuesWithNames.Item3}");
```

请注意，在右侧设置名称时，必须使用关键字 `var`。明确设置数据类型（即使没有自定义名称）会触发编译器使用左侧，使用 `ItemX` 表示法分配属性，并忽略右侧设置的任何自定义名称。以下两个示例忽略了 `Custom1` 和 `Custom2` 名称：

```
(int, int) example = (Custom1:5, Custom2:7);
(int Field1, int Field2) example = (Custom1:5, Custom2:7);
```

同样重要的是要指出，自定义字段名称仅在编译时存在，在运行时使用反射检查元组时不可用（反射在第 15 章中介绍）。

#### 推断变量名称（C# 7.1）

C# 7.1 新增的功能是，C# 能够在某些条件下推断元组的变量名称。但是，必须启用 7.1 才能使其工作。例如，以下代码最初会在元组属性名称（在最后一行）上给出编译错误：

```
Console.WriteLine("=> 推断的元组名称");
var foo = new {Prop1 = "first", Prop2 = "second"};
var bar = (foo.Prop1, foo.Prop2);
Console.WriteLine($"{bar.Prop1};{bar.Prop2}");
```

将鼠标悬停在错误上，让 Visual Studio 将项目更新为使用 C# 7.1（或者像你在第 2 章中所做的那样手动更改）。项目更新后，元组在创建时会推断属性名称。

#### 元组作为方法返回值

在本章前面部分，我们使用 `out` 参数从方法调用中返回多个值。还有其他方法可以实现这一点，例如专门创建一个类或结构来返回这些值。但如果这个类或结构仅用于单个方法的数据传输，那么这就成了额外的工作和不需要开发的额外代码。元组非常适合这项任务，它轻量级，且易于声明和使用。

以下是 `out` 参数部分的一个示例。它返回三个值，但需要传入三个参数作为调用代码的传输机制。

```
static void FillTheseValues(out int a, out string b, out bool c)
{
    a = 9;
    b = "Enjoy your string.";
    c = true;
}
```

通过使用元组，你可以移除这些参数，同时仍然获得这三个返回值。

```
static (int a,string b,bool c) FillTheseValues()
{
    return (9,"Enjoy your string.",true);
}
```

调用此方法与调用任何其他方法一样简单。

```
var samples = FillTheseValues();
Console.WriteLine($"Int is: {samples.a}");
Console.WriteLine($"String is: {samples.b}");
Console.WriteLine($"Boolean is: {samples.c}");
```

或许一个更好的例子是将全名分解为其各个组成部分（名、中间名、姓）。以下代码接收一个全名，并返回一个包含不同部分的元组：

```
static (string first, string middle, string last) SplitNames(string fullName)
{
    //执行拆分名称所需的操作
    return ("Philip", "F", "Japikse");
}
```

#### 元组弃元

接着上面的 `SplitNames()` 示例，假设你只需要名和姓，而不关心中间名。通过为你想要返回的值提供变量名，并用下划线（`_`）占位符填充不需要的值，你可以像这样精简返回值：

```
var (first, _, last) = SplitNames("Philip F Japikse");
Console.WriteLine($"{first}:{last}");
```

元组中的中间名值被丢弃了。

#### 解构元组

解构是指将元组的属性分离出来单独使用的术语。`FillTheseValues` 方法正是这样做的。但这种模式还有另一个有用的用途，那就是解构自定义类型。

以本章前面使用的 `Point` 结构的一个简化版本为例。添加了一个名为 `Deconstruct()` 的新方法，用于将 `Point` 实例的各个属性作为元组返回，该元组包含名为 `XPos` 和 `YPos` 的属性。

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

注意新的 `Deconstruct()` 方法，在上面的代码清单中以粗体显示。这个方法可以任意命名，但按照惯例，通常命名为 `Deconstruct()`。这允许通过返回一个元组，用单个方法调用来获取结构的各个值。

```
Point p = new Point(7,5);
var pointValues = p.Deconstruct();
Console.WriteLine($"X is: {pointValues.XPos}");
Console.WriteLine($"Y is: {pointValues.YPos}");
```

源代码

你可以在第 `4` 章的 `FunWithTuples` 应用程序中找到相关代码。

### 本章小结

本章首先探讨了数组。然后，我们讨论了允许你构建自定义方法的 C# 关键字。回顾一下，默认情况下参数是按值传递的；但是，如果你用 `ref` 或 `out` 标记参数，则可以按引用传递。你还了解了可选参数或命名参数的作用，以及如何定义和调用包含参数数组的方法。

在研究了方法重载的主题之后，本章的大部分内容探讨了关于枚举和结构如何在 C# 中定义以及在 .NET 基类库中表示的若干细节。在此过程中，你研究了关于值类型和引用类型的若干细节，包括当它们作为参数传递给方法时的响应方式，以及如何使用 `?` 和 `??` 运算符与可为空的数据类型和可能为 `null` 的变量（例如，引用类型变量和可为空的值类型变量）进行交互。

本章的最后一部分探讨了 C# 中一个期待已久的功能——元组。在理解了它们是什么以及如何工作之后，你使用它们从方法中返回多个值，以及解构自定义类型。