# 4. 核心 C# 编程构造，第二部分

本章承接第 3 章的内容，完成你对 C# 编程语言核心方面的研究。你将首先研究使用 C# 语法操作数组的细节，并了解相关 `System.Array` 类类型中包含的功能。

接下来，你将考察有关 C# 方法构造的各种细节，探索 `out`、`ref` 和 `params` 关键字。在此过程中，你还会了解可选参数和命名参数的作用。我将通过介绍方法重载来结束关于方法的讨论。

然后，本章讨论枚举和结构类型的构造，包括对值类型和引用类型之间区别的相当详细的考察。本章最后考察了可为空数据类型及相关运算符的作用。

完成本章后，你将处于一个绝佳的位置，可以从第 5 章开始学习 C# 的面向对象能力。

## 理解 C# 数组

我想你已经知道，数组是一组数据项，通过数字索引进行访问。更具体地说，数组是一组相同类型的连续数据点（例如 `int` 数组、`string` 数组、`SportsCar` 数组等）。使用 C# 声明、填充和访问数组都非常直接。为了说明这一点，创建一个名为 `FunWithArrays` 的新控制台应用程序项目，其中包含一个名为 `SimpleArrays()` 的辅助方法，该方法从 `Main()` 中调用。

```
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
        // 创建并填充一个包含 3 个整数的数组
        int[] myInts = new int[3];
        // 创建一个包含 100 个字符串项的数组，索引为 0 - 99
        string[] booksOnDotNet = new string[100];
        Console.WriteLine();
    }
}
```

仔细看前面的代码注释。使用这种语法声明 C# 数组时，数组声明中使用的数字表示项的总数，而不是上限。还要注意，数组的下限始终从 `0` 开始。因此，当你编写 `int[] myInts = new int[3]` 时，最终会得到一个包含三个元素的数组，索引位置为 `0`、`1` 和 `2`。

定义数组变量后，你就可以逐个索引地填充元素，如下面更新的 `SimpleArrays()` 方法所示：

```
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
    {
        Console.WriteLine(i);
    }
    Console.WriteLine();
}
```

**注意**

请注意，如果你声明了一个数组但没有显式填充每个索引，则每个项将被设置为该数据类型的默认值（例如，`bool` 数组将被设置为 `false`，`int` 数组将被设置为 `0`）。

### C# 数组初始化语法

除了逐个元素填充数组之外，你还可以使用 C# 数组初始化语法来填充数组项。为此，请在大括号（`{}`）内指定每个数组项。当你创建一个已知大小的数组并希望快速指定初始值时，这种语法会很有帮助。例如，考虑以下替代数组声明：

```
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

请注意，当你使用这种“大括号”语法时，不需要指定数组的大小（在构造 `stringArray` 变量时可见），因为这将由大括号内的项数推断出来。还要注意，`new` 关键字是可选的（在构造 `boolArray` 类型时可见）。

在 `intArray` 声明的情况下，再次提醒，指定的数值表示数组中的元素数量，而不是上限的值。如果声明的大小与初始化器的数量不匹配（无论初始化器是太多还是太少），都会出现编译时错误。以下是一个示例：

```
// 哎呀！大小和元素不匹配！
int[] intArray = new int[2] { 20, 22, 23, 0 };
```

### 隐式类型本地数组

在第 3 章中，你学习了隐式类型本地变量的主题。回顾一下，`var` 关键字允许你定义一个变量，其底层类型由编译器决定。类似地，`var` 关键字也可用于定义*隐式类型本地数组*。使用这种技术，你可以分配一个新的数组变量，而无需指定数组本身包含的类型（注意，使用这种方法时必须使用 `new` 关键字）。

```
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

当然，就像使用显式 C# 语法分配数组时一样，数组初始化列表中的项必须具有相同的底层类型（例如，全部是 `int`、全部是 `string` 或全部是 `SportsCar`）。与你可能预期的不同，隐式类型本地数组默认不是 `System.Object`；因此，以下代码会产生编译时错误：

```
// 错误！混合类型！
var d = new[] { 1, "one", 2, "two", false };
```

### 定义对象数组

在大多数情况下，定义数组时，你会指定数组变量中可以包含的项的显式类型。虽然这看起来相当直接，但有一个值得注意的变通情况。正如你将在第 6 章中了解到的，`System.Object` 是 .NET Core 类型系统中所有类型（包括基本数据类型）的最终基类。基于这一事实，如果你定义一个 `System.Object` 数据类型的数组，其子项可以是任何内容。考虑以下 `ArrayOfObjects()` 方法（同样可以从 `Main()` 中调用以进行测试）：

```
static void ArrayOfObjects()
{
    Console.WriteLine("=> 对象数组。");
    // 对象数组可以包含任何内容。
    object[] myObjects = new object[4];
    myObjects[0] = 10;
    myObjects[1] = false;
    myObjects[2] = new DateTime(1969, 3, 24);
    myObjects[3] = "Form & Void";
    foreach (object obj in myObjects)
    {
        // 打印数组中每个项的类型和值。
        Console.WriteLine("类型: {0}, 值: {1}", obj.GetType(), obj);
    }
    Console.WriteLine();
}
```

在这里，当你遍历 `myObjects` 的内容时，你使用 `System.Object` 的 `GetType()` 方法打印每个项的底层类型，以及当前项的值。在本文中，关于 `System.Object.GetType()` 的细节暂且不深入讨论，只需理解此方法可用于获取项的完全限定名称（第 17 章将详细讨论类型信息和反射服务的主题）。以下输出显示了调用 `ArrayOfObjects()` 的结果：

```
=> 对象数组。
类型: System.Int32, 值: 10
类型: System.Boolean, 值: False
类型: System.DateTime, 值: 3/24/1969 12:00:00 AM
类型: System.String, 值: Form & Void
```

### 使用多维数组

除了到目前为止你看到的单维数组之外，C# 还支持两种多维数组。第一种称为`矩形数组`，它只是一个多维数组，其中每一行长度相同。要声明和填充一个多维矩形数组，请按如下步骤操作：

```
static void RectMultidimensionalArray()
{
Console.WriteLine("=> 矩形多维数组。");
// 一个矩形多维数组。
int[,] myMatrix;
myMatrix = new int[3,4];
// 填充 (3 * 4) 数组。
for(int i = 0; i < 3; i++)
{
for(int j = 0; j < 4; j++)
{
myMatrix[i, j] = i * j;
}
}
// 打印 (3 * 4) 数组。
for(int i = 0; i < 3; i++)
{
for(int j = 0; j < 4; j++)
{
Console.Write(myMatrix[i, j] + "\t");
}
Console.WriteLine();
}
Console.WriteLine();
}
```

第二种多维数组称为`锯齿数组`。顾名思义，锯齿数组包含一定数量的内部数组，每个内部数组可能有不同的上限。示例如下：

```
static void JaggedMultidimensionalArray()
{
Console.WriteLine("=> 锯齿多维数组。");
// 一个锯齿多维数组（即数组的数组）。
// 这里我们有一个包含 5 个不同数组的数组。
int[][] myJagArray = new int[5][];
// 创建锯齿数组。
for (int i = 0; i < myJagArray.Length; i++)
{
myJagArray[i] = new int[i + 7];
// 打印每一行（记住，每个元素默认初始化为零！）。
for(int i = 0; i < 5; i++)
{
for(int j = 0; j < myJagArray[i].Length; j++)
{
Console.Write(myJagArray[i][j] + " ");
}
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
=> 锯齿多维数组：
0 0 0 0 0 0 0
0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0
```

### 数组作为参数或返回值

创建数组后，你可以自由地将其作为参数传递或作为成员返回值接收。例如，以下 `PrintArray()` 方法接受一个传入的 `int` 数组并将每个成员打印到控制台，而 `GetStringArray()` 方法填充一个 `string` 数组并将其返回给调用者：

```
static void PrintArray(int[] myInts)
{
for(int i = 0; i < myInts.Length; i++)
{
Console.WriteLine("项 {0} 是 {1}", i, myInts[i]);
}
}
static string[] GetStringArray()
{
string[] theStrings = {"Hello", "from", "GetStringArray"};
return theStrings;
}
```

这些方法可以按你预期的方式调用。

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
{
Console.WriteLine(s);
}
Console.WriteLine();
}
```

至此，你应该对定义、填充和检查 C# 数组变量内容的过程感到得心应手了。为了完整起见，现在让我们来探讨一下 `System.Array` 类的作用。

### `System.Array` 基类

你创建的每个数组都从 `System.Array` 类中获得了大部分功能。利用这些公共成员，你可以使用一致的对象模型对数组进行操作。表 4-1 列出了一些比较有趣的成员（请务必查阅文档以获取完整详细信息）。

**表 4-1.** `System.Array` 的精选成员

| `Array` 类的成员 | 含义 |
| --- | --- |
| `Clear()` | 此静态方法将数组中的一系列元素设置为空值（数字为 0，对象引用为 `null`，布尔值为 `false`）。 |
| `CopyTo()` | 此方法用于将元素从源数组复制到目标数组。 |
| `Length` | 此属性返回数组中的项数。 |
| `Rank` | 此属性返回当前数组的维度数。 |
| `Reverse()` | 此静态方法反转一维数组的内容。 |
| `Sort()` | 此静态方法对一维数组的内置类型进行排序。如果数组中的元素实现了 `IComparer` 接口，你也可以对你的自定义类型进行排序（参见第 8 章和第 10 章）。 |

让我们看看其中一些成员的实际应用。下面的辅助方法使用了静态的 `Reverse()` 和 `Clear()` 方法，将 `string` 类型数组的信息输出到控制台：

```
static void SystemArrayFunctionality()
{
    Console.WriteLine("=> 使用 System.Array.");
    // 在启动时初始化项目。
    string[] gothicBands = {"Tones on Tail", "Bauhaus", "Sisters of Mercy"};
    // 按声明顺序打印名称。
    Console.WriteLine("-> 这是数组：");
    for (int i = 0; i < gothicBands.Length; i++)
    {
        // 打印一个名称。
        Console.Write(gothicBands[i] + ", ");
    }
    Console.WriteLine("\n");
    // 反转它们...
    Array.Reverse(gothicBands);
    Console.WriteLine("-> 反转后的数组");
    // ... 并打印它们。
    for (int i = 0; i < gothicBands.Length; i++)
    {
        // 打印一个名称。
        Console.Write(gothicBands[i] + ", ");
    }
    Console.WriteLine("\n");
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

如果你在 `Main()` 中调用此方法，你将得到如下所示的输出：

```
=> 使用`System.Array`.
-> 这是数组：
Tones on Tail, Bauhaus, Sisters of Mercy,
-> 反转后的数组
Sisters of Mercy, Bauhaus, Tones on Tail,
-> 清除了除一个之外的所有成员...
Sisters of Mercy, , ,
```

请注意，`System.Array` 的许多成员被定义为静态成员，因此在类级别调用（例如，`Array.Sort()` 和 `Array.Reverse()` 方法）。这些方法会传入你想要处理的数组。`System.Array` 的其他成员（例如 `Length` 属性）则绑定在对象级别；因此，你可以直接在数组上调用该成员。

### 索引和范围（C# 8.0 新特性）

为了简化对序列（包括数组）的操作，C# 8 引入了两种新类型和两个新运算符，用于处理数组：

*   `System.Index` 表示序列中的一个索引。
*   `System.Range` 表示索引的一个子范围。
*   末尾索引运算符 `^` 指定索引相对于序列的末尾。
*   范围运算符 (`..`) 将范围的开始和结束指定为其操作数。

**注意**

索引和范围可用于数组、字符串、`Span<T>` 和 `ReadOnlySpan<T>`。

正如你已经看到的，数组的索引从零 (0) 开始。序列的末尾是序列的长度减 1。之前打印 `gothicBands` 数组的 `for` 循环可以更新为以下形式：

```
for (int i = 0; i < gothicBands.Length; i++)
{
    Index idx = i;
    // 打印一个名称
    Console.Write(gothicBands[idx] + ", ");
}
```

末尾索引运算符允许你指定距离序列末尾的位置数，从长度开始计算。请记住，序列中的最后一项比实际长度小一，因此 `⁰` 实际上会导致错误。以下代码反向打印数组：

```
for (int i = 1; i <= gothicBands.Length; i++)
{
    Index idx = ^i;
    // 打印一个名称
    Console.Write(gothicBands[idx] + ", ");
}
```

范围运算符指定开始和结束索引，并允许访问列表中的子序列。范围的开始是包含的，范围的结束是排除的。例如，要提取数组的前两个成员，请创建从 0（第一个成员）到 2（比所需索引位置多一）的范围。

```
foreach (var itm in gothicBands[0..2])
{
    // 打印一个名称
    Console.Write(itm + ", ");
}
Console.WriteLine("\n");
```

也可以使用新的 `Range` 数据类型将范围传递给序列，如下所示：

```
Range r = 0..2; //范围的结束是排除的
foreach (var itm in gothicBands[r])
{
    // 打印一个名称
    Console.Write(itm + ", ");
}
Console.WriteLine("\n");
```

范围可以使用整数或 `Index` 变量来定义。以下代码将产生相同的结果：

```
Index idx1 = 0;
Index idx2 = 2;
Range r = idx1..idx2; //范围的结束是排除的
foreach (var itm in gothicBands[r])
{
    // 打印一个名称
    Console.Write(itm + ", ");
}
Console.WriteLine("\n");
```

如果省略范围的开始，则使用序列的开始。如果省略范围的结束，则使用范围的长度。这不会导致错误，因为范围末尾的值是排除的。对于前面包含三个项的数组示例，以下所有范围都表示相同的子集：

```
gothicBands[..]
gothicBands[0..⁰]
gothicBands[0..3]
```

## 方法

让我们详细了解一下方法的定义。方法由访问修饰符、返回类型（如果没有返回类型则为 `void`）定义，并且可以接受参数，也可以不接受参数。向调用者返回值的方法通常被称为函数，而不返回值的方法通常被称为方法。

**注意**

方法（和类）的访问修饰符将在第 5 章中介绍。方法参数将在下一节中介绍。

在本文的这一点上，你的每个方法都遵循以下基本格式：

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

正如你将在接下来的几章中看到的，方法可以在类、结构或（C# 8 中的新特性）接口的范围内实现。

### 表达式主体成员

你已经了解了返回值的简单方法，例如 `Add()` 方法。C# 6 引入了表达式主体成员，它缩短了单行方法的语法。例如，`Add()` 可以使用以下语法重写：

```
static int Add(int x, int y) => x + y;
```

这通常被称为*语法糖*，意味着生成的 IL 没有区别。这只是编写方法的另一种方式。有些人觉得它更容易阅读，而另一些人则不这么认为，因此选择哪种风格取决于你（或你的团队）。

**注意**

不要对 `=>` 运算符感到惊慌。这是一个 lambda 操作，将在第 12 章中详细介绍。该章还确切解释了表达式主体成员*如何*工作。现在，只需将它们视为编写单行语句的快捷方式即可。

### 局部函数（C# 7.0 新特性）

C# 7.0 引入的一项新特性是能够在方法内部创建方法，官方称之为*局部函数*。局部函数是在另一个函数内部声明的函数。

为了了解其工作原理，创建一个名为 `FunWithLocalFunctions` 的新控制台应用程序项目。举个例子，假设你想扩展之前使用的 `Add()` 示例，使其包含输入验证。实现这一目标的方法有很多，其中一种简单的方法是将验证逻辑直接添加到 `Add()` 方法中。我们就采用这种方式，将之前的示例更新如下（注释代表验证逻辑）：

```
static int Add(int x, int y)
{
//在此处进行一些验证
return x + y;
}
```

如你所见，没有太大的变化。只是添加了一条注释，表明实际代码应该执行某些操作。如果你想将方法的实际目的（返回参数之和）与参数验证分离开来，该怎么办？你可以创建额外的方法，并从 `Add()` 方法中调用它们。但这需要创建另一个仅供一个其他方法使用的方法。这可能有点小题大做。局部函数允许你先进行验证，然后将方法的真正目标封装在 `AddWrapper()` 方法内部定义的方法中，如下所示：

```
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

被包含的 `Add()` 方法只能从包装它的 `AddWrapper()` 方法中调用。所以，我相信你正在思考的问题是：“这给我带来了什么好处？” 对于这个例子，答案很简单，好处微乎其微（如果有的话）。此特性被添加到 C# 规范中，主要是为了自定义迭代器方法（第 8 章）和异步方法（第 15 章），当你学习到这些主题时，就会看到它的好处。

### 静态局部函数（C# 8.0 新特性）

C# 8 中对局部函数的一项改进是能够将局部函数声明为静态的。在前面的示例中，局部 `Add()` 函数直接引用了主函数中的变量。这可能会导致意外的副作用，因为局部函数可以更改变量的值。

为了演示这一点，创建一个名为 `AddWrapperWithSideEffect()` 的新方法，如下所示：

```
static int AddWrapperWithSideEffect(int x, int y)
{
//在此处进行一些验证
return Add();
int Add()
{
x += 1;
return x + y;
}
}
```

当然，这个例子非常简单，在实际代码中可能不会发生。为了防止此类错误，可以在局部函数上添加 `static` 修饰符。这会阻止局部函数直接访问主方法的变量，并导致编译器错误 `CS8421`：静态局部函数不能包含对“<变量名>”的引用。

改进后的方法版本如下所示：

```
static int AddWrapperWithStatic(int x, int y)
{
//在此处进行一些验证
return Add(x,y);
static int Add(int x, int y)
{
return x + y;
}
}
```

### 方法参数

方法参数用于将数据传递到方法调用中。在接下来的几节中，你将详细了解方法（及其调用者）如何处理参数。

#### 方法参数修饰符
```

## 参数传递给函数的默认方式是*按值传递*。简单来说，如果你没有使用参数修饰符标记参数，那么数据的副本会被传递到函数中。正如本章后面所述，*具体复制什么*取决于参数是值类型还是引用类型。

虽然 C# 中方法的定义相当直接，但你可以使用几种方法来控制参数如何传递给方法，如表 4-2 所列。

**表 4-2. C# 参数修饰符**

| 参数修饰符 | 含义 |
| --- | --- |
| (无) | 如果值类型参数没有用修饰符标记，则假定为按值传递，这意味着被调用的方法接收原始数据的一个副本。没有修饰符的引用类型则按引用传递。 |
| `out` | 输出参数必须由被调用的方法赋值，因此是按引用传递。如果被调用的方法未能给输出参数赋值，则会生成编译器错误。 |
| `ref` | 值最初由调用者赋值，并且被调用的方法可以选择性地修改它（因为数据也是按引用传递的）。如果被调用的方法未能给 `ref` 参数赋值，不会生成编译器错误。 |
| `in` | C# 7.2 中新增，`in` 修饰符表示被调用的方法将 `ref` 参数视为只读。 |
| `params` | 此参数修饰符允许你将可变数量的参数作为单个逻辑参数发送。一个方法只能有一个 `params` 修饰符，并且它必须是方法的最后一个参数。实际上，你可能不会经常使用 `params` 修饰符；但请注意，基类库中的许多方法确实使用了这个 C# 语言特性。 |

为了说明这些关键字的用法，创建一个名为 `FunWithMethods` 的新控制台应用程序项目。现在，让我们逐一了解每个关键字的作用。

## 默认参数传递行为

当参数没有修饰符时，对于值类型，默认行为是按值传递参数；对于引用类型，默认行为是按引用传递参数。

> **注意：** 值类型和引用类型将在本章后面介绍。

### 值类型的默认行为

值类型参数传递给函数的默认方式是*按值传递*。简单来说，如果你没有用修饰符标记参数，那么数据的副本会被传递到函数中。将以下方法添加到 `Program` 类中，该方法对两个按值传递的数值数据类型进行操作：

```
// 值类型参数默认按值传递。
static int Add(int x, int y)
{
    int ans = x + y;
    // 调用者不会看到这些更改
    // 因为你正在修改原始数据的副本。
    x = 10000;
    y = 88888;
    return ans;
}
```

数值数据属于*值类型*。因此，如果你在成员的作用域内更改参数的值，调用者将毫不知情，因为你正在更改的是调用者原始数据*副本*的值。

```
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Methods *****\n");
    // 按值传递两个变量。
    int x = 9, y = 10;
    Console.WriteLine("Before call: X: {0}, Y: {1}", x, y);
    Console.WriteLine("Answer is: {0}", Add(x, y));
    Console.WriteLine("After call: X: {0}, Y: {1}", x, y);
    Console.ReadLine();
}
```

正如你所期望的，在调用 `Add()` 前后，`x` 和 `y` 的值保持不变，如下面的输出所示，因为数据是按值传递的。因此，调用者看不到 `Add()` 方法内对这些参数所做的任何更改，因为 `Add()` 方法操作的是数据的副本。

```
***** Fun with Methods *****
Before call: X: 9, Y: 10
Answer is: 19
After call: X: 9, Y: 10
```

### 引用类型的默认行为

引用类型参数传递给函数的默认方式是*对于其属性按引用传递，但对于其自身按值传递*。这将在本章后面，在讨论了值类型和引用类型之后，进行详细说明。

> **注意：** 尽管字符串数据类型在技术上是引用类型，但正如第 3 章所述，它是一个特例。当字符串参数没有修饰符时，它是*按值传递*的。

## `out` 修饰符（更新于 7.0）

接下来，你将接触到*输出参数*的使用。被定义为接受输出参数（通过 `out` 关键字）的方法，有义务在退出方法作用域之前为其分配一个合适的值（如果未能做到，你将收到编译器错误）。

为了说明这一点，这里有一个 `Add()` 方法的替代版本，它使用 C# `out` 修饰符返回两个整数的和（请注意，此方法的实际返回值现在是 `void`）：

```
// 输出参数必须由被调用的方法赋值。
static void Add(int x, int y, out int ans)
{
    ans = x + y;
}
```

调用带有输出参数的方法也需要使用 `out` 修饰符。但是，作为输出变量传递的局部变量在作为输出参数传入之前不需要被赋值（如果你这样做了，原始值将在调用后丢失）。编译器允许你传入看似未赋值的数据，原因是被调用的方法*必须*进行赋值。要调用更新后的 `Add` 方法，请创建一个 `int` 类型的变量，并在调用中使用 `out` 修饰符，如下所示：

```
int ans;
Add(90, 90, out ans);
```

从 C# 7.0 开始，`out` 参数在使用前无需声明。换句话说，它们可以在方法调用内部声明，如下所示：

```
Add(90, 90, out int ans);
```

以下代码是调用一个方法并内联声明 `out` 参数的示例：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 方法乐趣多 *****");
    ...
    // 无需为用作输出参数的局部变量分配初始值，
    // 前提是第一次使用它们时是作为输出参数。
    // C# 7 允许在方法调用中声明 out 参数
    Add(90, 90, out int ans);
    Console.WriteLine("90 + 90 = {0}", ans);
    Console.ReadLine();
}
```

前面的示例本质上是说明性的；你实际上没有理由使用输出参数来返回求和的结果。然而，C# `out` 修饰符确实有一个有用的目的：它允许调用者从单个方法调用中获取多个输出。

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

```
static void Main(string[] args)
{
    Console.WriteLine("***** 方法乐趣多 *****");
    FillTheseValues(out int i, out string str, out bool b);
    Console.WriteLine("整数是: {0}", i);
    Console.WriteLine("字符串是: {0}", str);
    Console.WriteLine("布尔值是: {0}", b);
    Console.ReadLine();
}
```

**注意**

C# 7 引入了元组，这是从方法调用中返回多个值的另一种方式。你将在本章后面部分了解更多相关信息。

始终记住，定义输出参数的方法必须在退出方法作用域之前为该参数分配一个有效值。因此，以下代码将导致编译器错误，因为输出参数未在方法作用域内赋值：

```
static void ThisWontCompile(out int a)
{
    Console.WriteLine("错误！忘记给输出参数赋值了！");
}
```

### 弃元（新增于 7.0）

如果你不关心某个 `out` 参数的值，可以使用弃元作为占位符。弃元是临时性的、虚拟的变量，故意不被使用。它们未被赋值，没有值，甚至可能不分配任何内存。这可以带来性能上的好处，并使你的代码更具可读性。弃元可以与 `out` 参数、元组（本章后面部分）、模式匹配（第 6 章和第 8 章）一起使用，甚至可以作为独立变量使用。

例如，如果你只想获取前面示例中 `int` 的值，而不关心另外两个参数，你可以编写以下代码：

```
// 这只获取 a 的值，并忽略其他两个参数
FillTheseValues(out int a, out _, out _);
```

请注意，被调用的方法仍然会为所有三个参数设置值；只是在方法调用返回时，最后两个参数被*丢弃*了。

### 构造函数和初始化器中的 `out` 修饰符（新增于 7.3）

C# 7.3 扩展了允许使用 `out` 参数的位置。除了方法之外，构造函数、字段和属性初始化器以及查询子句的参数都可以使用 `out` 修饰符进行修饰。本书后面将介绍这些示例。

## `ref` 修饰符

现在考虑 C# `ref` 参数修饰符的使用。当你希望允许方法操作（并且通常改变）在调用者作用域中声明的各种数据点（例如排序或交换例程）的值时，引用参数是必需的。请注意输出参数和引用参数之间的区别：

- 输出参数在传递给方法之前不需要初始化。原因在于方法必须在退出前为输出参数赋值。

- 引用参数在传递给方法之前必须初始化。原因在于你传递的是对现有变量的引用。如果你没有为其分配初始值，那就相当于操作一个未赋值的局部变量。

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

此方法可以如下调用：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 方法乐趣多 *****");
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

### `in` 修饰符（7.2 新增）

`in` 修饰符通过引用传递值（适用于值类型和引用类型），并阻止被调用方法修改这些值。这既在代码中清晰地表达了设计意图，也可能减少内存压力。当值类型按值传递时，它们会被被调用方法（在内部）复制。如果对象很大（例如一个大型结构体），为本地使用而进行复制所产生的额外开销可能会非常显著。此外，即使引用类型在传递时没有使用修饰符，它们也可能被被调用方法修改。这两个问题都可以通过使用 `in` 修饰符来解决。

回顾之前的 `Add` 方法，有两行代码修改了参数，但并未影响调用方法中的值。这些值不受影响是因为 `Add` 方法复制了变量 `x` 和 `y` 以供本地使用。虽然调用方法没有任何不良副作用，但如果 `Add` 方法被修改为以下代码会怎样：

```csharp
static int Add2(int x, int y)
{
    x = 10000;
    y = 88888;
    int ans = x + y;
    return ans;
}
```

运行这段代码将返回 `98888`，无论传入方法的数字是什么。这显然是个问题。要修正此问题，请将方法更新为以下内容：

```csharp
static int AddReadOnly(in int x, in int y)
{
    //错误 CS8331：无法分配给变量 'in int'，因为它是只读变量
    //x = 10000;
    //y = 88888;
    int ans = x + y;
    return ans;
}
```

当代码尝试更改参数的值时，编译器会引发 `CS8331` 错误，指示由于 `in` 修饰符，这些值不能被修改。

### `params` 修饰符

C# 支持使用 `params` 关键字来使用*参数数组*。`params` 关键字允许您将数量可变的、类型相同的参数（或通过继承相关的类）作为*单个逻辑参数*传递给方法。此外，如果调用者传入一个强类型数组或一个逗号分隔的项列表，则可以对标记有 `params` 关键字的参数进行处理。是的，这可能会令人困惑！为了澄清，假设您想创建一个函数，允许调用者传入任意数量的参数并返回计算出的平均值。

如果您将此方法原型设计为接受一个 `double` 数组，这将迫使调用者先定义数组，然后填充数组，最后将其传递给方法。但是，如果您将 `CalculateAverage` 定义为接受 `double[]` 数据类型的 `params`，调用者只需传递一个逗号分隔的 `double` 列表即可。.NET Core 运行时会在后台自动将这组 `double` 打包成一个 `double` 类型的数组。

```csharp
// 返回“若干”个 double 的平均值。
static double CalculateAverage(params double[] values)
{
    Console.WriteLine("你传入了 {0} 个 double。", values.Length);
    double sum = 0;
    if(values.Length == 0)
    {
        return sum;
    }
    for (int i = 0; i < values.Length; i++)
    {
        sum += values[i];
    }
    return (sum / values.Length);
}
```

此方法被定义为接受一个 `double` 类型的参数数组。这个方法实际上是在说：“给我任意数量的 `double`（包括零个），我将计算平均值。” 鉴于此，您可以通过以下任何一种方式调用 `CalculateAverage()`：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 方法乐趣多 *****");
    ...
    // 传入一个逗号分隔的 double 列表...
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

如果您在 `CalculateAverage()` 的定义中没有使用 `params` 修饰符，那么该方法的第一次调用将导致编译器错误，因为编译器会寻找一个接受五个 `double` 参数的 `CalculateAverage()` 版本。

**注意**

为避免歧义，C# 要求一个方法只支持一个 `params` 参数，并且该参数必须是参数列表中的最后一个参数。

正如您可能猜到的，这种技术对调用者来说仅仅是一种便利，因为数组是由 CoreCLR 在必要时创建的。当数组进入被调用方法的作用域时，您可以将其视为一个完整的 .NET Core 数组，它包含 `System.Array` 基类库类型的所有功能。请考虑以下输出：

```
你传入了 5 个 double。
数据的平均值是: 32.864
你传入了 3 个 double。
数据的平均值是: 4.3
你传入了 0 个 double。
数据的平均值是: 0
```

### 定义可选参数

C# 允许您创建可以接受*可选参数*的方法。此技术允许调用者调用单个方法，同时省略被认为不必要的参数，前提是调用者对指定的默认值满意。

为了说明可选参数的使用，假设您有一个名为 `EnterLogData()` 的方法，它定义了一个可选参数。

```csharp
static void EnterLogData(string message, string owner = "Programmer")
{
    Console.Beep();
    Console.WriteLine("错误: {0}", message);
    Console.WriteLine("错误所有者: {0}", owner);
}
```

这里，最后一个 `string` 参数通过参数定义中的赋值被赋予了默认值 `"Programmer"`。鉴于此，您可以从 `Main()` 中以两种方式调用 `EnterLogData()`。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 方法乐趣多 *****");
    ...
    EnterLogData("哦不！网格找不到数据");
    EnterLogData("哦不！我找不到工资数据", "CFO");
    Console.ReadLine();
}
```

因为第一次调用 `EnterLogData()` 没有指定第二个 `string` 参数，您会发现程序员是对网格数据丢失负责的人，而 CFO 则放错了工资数据（由第二次方法调用中的第二个参数指定）。

## 可选参数

需要注意的重要一点是，分配给可选参数的值必须在编译时已知，不能在运行时解析（如果您尝试这样做，将会收到编译时错误！）。为了说明，假设您想用以下额外的可选参数更新 `EnterLogData()`：

```
// 错误！可选参数的默认值必须在编译时已知！
static void EnterLogData(string message, string owner = "Programmer", DateTime timeStamp = DateTime.Now)
{
Console.Beep();
Console.WriteLine("错误: {0}", message);
Console.WriteLine("错误所有者: {0}", owner);
Console.WriteLine("错误时间: {0}", timeStamp);
}
```

这将无法编译，因为 `DateTime` 类的 `Now` 属性的值是在运行时解析的，而不是编译时。

**注意**

为避免歧义，可选参数必须始终放在方法签名的`末尾`。在非可选参数之前列出可选参数是编译器错误。

### 使用命名参数（更新于 7.2 版本）

C# 中另一个语言特性是对`命名参数`的支持。命名参数允许你以任意顺序指定参数值来调用方法。因此，你无需仅按位置传递参数（在大多数情况下你会这样做），而是可以选择使用冒号运算符按名称指定每个参数。为了说明命名参数的用法，假设你已在 `Program` 类中添加了以下方法：

```
static void DisplayFancyMessage(ConsoleColor textColor,
ConsoleColor backgroundColor, string message)
{
// 存储旧颜色，以便在打印消息后恢复。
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

现在，按照 `DisplayFancyMessage()` 的编写方式，你会期望调用者通过传递两个 `ConsoleColor` 变量后跟一个 `string` 类型来调用此方法。然而，使用命名参数，以下调用是完全合法的：

```
static void Main(string[] args)
{
Console.WriteLine("***** 方法乐趣多 *****");
...
DisplayFancyMessage(message: "哇！真是花哨！",
textColor: ConsoleColor.DarkRed,
backgroundColor: ConsoleColor.White);
DisplayFancyMessage(backgroundColor: ConsoleColor.Green,
message: "测试中...",
textColor: ConsoleColor.DarkBlue);
Console.ReadLine();
}
```

使用命名参数的规则在 C# 7.2 中略有更新。在 7.2 之前，如果你开始使用位置参数调用方法，则必须将它们列在任何命名参数之前。从 C# 7.2 及更高版本开始，只要参数位于正确的位置，命名参数和未命名参数可以混合使用。

> **注意**：尽管在 C# 7.2 及更高版本中可以混合使用命名参数和位置参数，但这并非好习惯。能这样做并不意味着你应该这样做！

以下是一个示例代码：

```
// 这是可以的，因为位置参数列在命名参数之前。
DisplayFancyMessage(ConsoleColor.Blue,
message: "测试中...",
backgroundColor: ConsoleColor.White);
// 这是可以的，所有参数顺序正确。
DisplayFancyMessage(textColor: ConsoleColor.White, backgroundColor:ConsoleColor.Blue, "测试中...");
// 这是一个错误，因为位置参数列在命名参数之后。
DisplayFancyMessage(message: "测试中...",
backgroundColor: ConsoleColor.White,
ConsoleColor.Blue);
```

抛开这个限制不谈，你可能仍然想知道何时会用到这个语言特性。毕竟，如果你需要向方法指定三个参数，为什么还要费心去调换它们的位置呢？

实际上，如果你有一个定义了可选参数的方法，这个特性会非常有用。假设 `DisplayFancyMessage()` 已被重写以支持可选参数，并且你已为其分配了合适的默认值。

```
static void DisplayFancyMessage(ConsoleColor textColor = ConsoleColor.Blue,
ConsoleColor backgroundColor = ConsoleColor.White,
string message = "测试消息")
{
...
}
```

鉴于每个参数都有默认值，命名参数允许调用者仅指定那些他们不希望使用默认值的参数。因此，如果调用者希望看到 `"你好！"` 这个值以蓝色文本显示在白色背景上，他们可以简单地指定如下：

```
DisplayFancyMessage(message: "你好！");
```

或者，如果调用者希望看到“测试消息”以蓝色文本打印在绿色背景上，他们可以这样调用：

```
DisplayFancyMessage(backgroundColor: ConsoleColor.Green);
```

如你所见，可选参数和命名参数往往相辅相成。在结束对构建 C# 方法的探讨之前，我需要讨论一下`方法重载`这个主题。

### 理解方法重载

与其他现代面向对象语言一样，C# 允许方法被`重载`。简单来说，当你定义一组名称相同但参数数量（或类型）不同的方法时，该方法就被称为`重载`。

为了理解重载为何如此有用，设想一下作为老式 Visual Basic 6.0 (VB6) 开发者的生活。假设你正在使用 VB6 构建一组方法，这些方法返回各种传入数据类型（`Integer`、`Double` 等）的总和。鉴于 VB6 不支持方法重载，你需要定义一组本质上做相同事情（返回参数总和）的独特方法。

```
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

这样的代码不仅难以维护，而且调用者现在必须痛苦地记住每个方法的名称。使用重载，你可以让调用者调用一个名为 `Add()` 的单一方法。同样，关键在于确保每个版本的方法都有一组不同的参数（仅返回类型不同的方法不够独特）。

> **注意**：正如将在第 10 章中解释的那样，可以构建泛型方法，将重载的概念提升到一个新的水平。使用泛型，你可以为方法实现定义`类型占位符`，这些占位符在你调用相关成员时被指定。

为了亲身体验这一点，创建一个名为 `MethodOverloading` 的新控制台应用程序项目。现在，考虑以下类定义：

```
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

现在，调用者可以简单地使用所需的参数调用 `Add()`，编译器会很乐意配合，因为编译器能够根据提供的参数解析出要调用的正确实现。

```
static void Main(string[] args)
{
Console.WriteLine("***** 方法重载乐趣多 *****\n");
// 调用 Add() 的 int 版本
Console.WriteLine(Add(10, 10));
// 调用 Add() 的 long 版本
Console.WriteLine(Add(900_000_000_000, 900_000_000_000));
// 调用 Add() 的 double 版本
Console.WriteLine(Add(4.3, 4.4));
Console.ReadLine();
}
```

Visual Studio IDE 在调用重载方法时也提供了辅助。当你输入重载方法的名称（例如你的老朋友 `Console.WriteLine()`）时，IntelliSense 会列出该方法的每个版本。请注意，你可以使用图 4-1 中所示的上下箭头键循环浏览重载方法的每个版本。

![../images/340876_9_En_4_Chapter/340876_9_En_4_Fig1_HTML.jpg](img/340876_9_En_4_Fig1_HTML.jpg)

图 4-1. 重载方法的 Visual Studio IntelliSense

如果你的重载方法包含可选参数，那么编译器将根据命名参数和/或位置参数，选择与调用代码最匹配的方法。添加以下方法：

```
static int Add(int x, int y, int z = 0)
{
return x + (y*z);
}
```

如果调用者没有传入可选参数，编译器将匹配第一个签名（没有可选参数的那个）。虽然存在方法定位的规则集，但通常不建议创建仅在可选参数上有所不同的方法。

最后，当使用多个修饰符时，`in`、`ref` 和 `out` 不被视为方法重载签名的一部分。换句话说，以下重载将引发编译器错误：

```
static int Add(ref int x) { /* */ }
static int Add(out int x) { /* */ }
```

然而，如果只有一个方法使用了 `in`、`ref` 或 `out`，编译器就能区分这些签名。因此，以下写法是允许的：

```
static int Add(ref int x) { /* */ }
static int Add(int x) { /* */ }
```

至此，我们初步探讨了如何使用 C# 语法构建方法。接下来，让我们看看如何构建和操作枚举与结构体。

## 理解 `enum` 类型

回顾第 1 章，.NET Core 类型系统由类、结构体、枚举、接口和委托组成。为了开始探索这些类型，让我们通过一个名为 `FunWithEnums` 的新控制台应用程序项目，来了解枚举（或简称为 `enum`）的作用。

> **注意**
>
> 不要将术语 *enum* 与 *enumerator* 混淆；它们是两个完全不同的概念。`enum` 是一种由名称-值对组成的自定义数据类型。而 enumerator 是实现了名为 `IEnumerable` 的 .NET Core 接口的类或结构体。通常，该接口在集合类以及 `System.Array` 类上实现。正如你将在第 8 章中看到的，支持 `IEnumerable` 的对象可以在 `foreach` 循环中使用。

在构建系统时，创建一组映射到已知数值的符号名称通常很方便。例如，如果你正在创建一个薪资系统，你可能希望使用诸如副总裁、经理、承包商和普通员工等常量来指代员工类型。正是出于这个原因，C# 支持自定义枚举的概念。例如，下面是一个名为 `EmpTypeEnum` 的枚举（你可以将其定义在与 `Program` 类相同的文件中，就在类定义之前）：

```
// 一个自定义枚举。
enum EmpTypeEnum
{
    Manager,      // = 0
    Grunt,        // = 1
    Contractor,   // = 2
    VicePresident // = 3
}
```

> **注意**
>
> 按照惯例，枚举类型通常以 `Enum` 作为后缀。这不是必须的，但可以使代码更具可读性。

`EmpTypeEnum` 枚举定义了四个命名常量，对应离散的数值。默认情况下，第一个元素被设置为值零（0），随后按 n+1 递增。你可以根据需要自由更改初始值。例如，如果合理地将 `EmpTypeEnum` 的成员编号为 102 到 105，你可以这样做：

```
// 从 102 开始。
enum EmpTypeEnum
{
    Manager = 102,
    Grunt,        // = 103
    Contractor,   // = 104
    VicePresident // = 105
}
```

枚举不一定需要遵循顺序排列，也不需要有唯一的值。如果（出于某种原因）像下面这样建立你的 `EmpTypeEnum` 是合理的，编译器仍然会欣然接受：

```
// 枚举的元素不必是连续的！
enum EmpType
{
    Manager = 10,
    Grunt = 1,
    Contractor = 100,
    VicePresident = 9
}
```

### 控制 `enum` 的底层存储

默认情况下，用于保存枚举值的存储类型是 `System.Int32`（C# 中的 `int`）；但是，你可以根据自己的喜好更改它。C# 枚举可以以类似的方式为任何核心系统类型（`byte`、`short`、`int` 或 `long`）定义。例如，如果你想将 `EmpTypeEnum` 的底层存储值设置为 `byte` 而不是 `int`，可以编写以下代码：

```
// 这次，EmpTypeEnum 映射到底层 byte。
enum EmpTypeEnum : byte
{
    Manager = 10,
    Grunt = 1,
    Contractor = 100,
    VicePresident = 9
}
```

如果你正在构建一个将部署到低内存设备并需要尽可能节省内存的 .NET Core 应用程序，更改枚举的底层类型会很有帮助。当然，如果你确实将枚举设置为使用 `byte` 作为存储，那么每个值都必须在其范围内！例如，以下版本的 `EmpTypeEnum` 将导致编译器错误，因为值 999 超出了 byte 的范围：

```
// 编译时错误！999 对于 byte 来说太大了！
enum EmpTypeEnum : byte
{
    Manager = 10,
    Grunt = 1,
    Contractor = 100,
    VicePresident = 999
}
```

### 声明 `enum` 变量

一旦你确定了枚举的范围和存储类型，就可以用它来代替所谓的魔法数字。因为枚举只不过是一种用户定义的数据类型，所以你可以将它们用作函数返回值、方法参数、局部变量等。假设你有一个名为 `AskForBonus()` 的方法，它接受一个 `EmpTypeEnum` 变量作为唯一参数。根据传入参数的值，你将打印出对加薪请求的适当回应。

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("**** 枚举乐趣无穷 *****");
        // 创建一个 EmpTypeEnum 变量。
        EmpTypeEnum emp = EmpType.Contractor;
        AskForBonus(emp);
        Console.ReadLine();
    }
    // 枚举作为参数。
    static void AskForBonus(EmpTypeEnum e)
    {
        switch (e)
        {
            case EmpType.Manager:
                Console.WriteLine("用股票期权代替怎么样？");
                break;
            case EmpType.Grunt:
                Console.WriteLine("你一定是在开玩笑...");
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

请注意，当你为 `enum` 变量赋值时，必须将枚举名称（`EmpTypeEnum`）限定到值（`Grunt`）。由于枚举是一组固定的名称-值对，因此将 `enum` 变量设置为未由枚举类型直接定义的值是非法的。

```
static void ThisMethodWillNotCompile()
{
    // 错误！SalesManager 不在 EmpTypeEnum 枚举中！
    EmpTypeEnum emp = EmpType.SalesManager;
    // 错误！忘记将 Grunt 值限定到 EmpTypeEnum 枚举！
    emp = Grunt;
}
```

### `System.Enum` 类型

.NET Core 枚举的有趣之处在于它们从 `System.Enum` 类类型中获得了功能。这个类定义了许多方法，允许你查询和转换给定的枚举。一个有用的方法是静态的 `Enum.GetUnderlyingType()`，顾名思义，它返回用于存储枚举类型值的数据类型（在当前 `EmpTypeEnum` 声明的情况下是 `System.Byte`）。

```
static void Main(string[] args)
{
    Console.WriteLine("**** 枚举乐趣无穷 *****");
    // 创建一个承包商类型。
    EmpTypeEnum emp = EmpType.Contractor;
    AskForBonus(emp);
    // 打印枚举的存储类型。
    Console.WriteLine("EmpTypeEnum 使用 {0} 进行存储",
        Enum.GetUnderlyingType(emp.GetType()));
    Console.ReadLine();
}
```

`Enum.GetUnderlyingType()` 方法要求你传入一个 `System.Type` 作为第一个参数。正如在第 17 章中详细探讨的那样，`Type` 表示给定 .NET Core 实体的元数据描述。

获取元数据的一种可能方式（如前所示）是使用 `GetType()` 方法，该方法在 .NET Core 基类库中的所有类型中都是通用的。另一种方法是使用 C# 的 `typeof` 运算符。这样做的一个好处是，你不需要拥有想要获取其元数据描述的实体的变量。

```
// 这次使用 typeof 来提取一个 Type。
Console.WriteLine("EmpTypeEnum 使用 {0} 进行存储",
    Enum.GetUnderlyingType(typeof(EmpTypeEnum)));
```

### 动态发现枚举的名称-值对

除了 `Enum.GetUnderlyingType()` 方法之外，所有 C# 枚举都支持一个名为 `ToString()` 的方法，该方法返回当前枚举值的字符串名称。以下代码是一个示例：

```
static void Main(string[] args)
{
    EmpTypeEnum emp = EmpTypeEnum.Contractor;
    ...
    // 输出 "emp is a Contractor"。
    Console.WriteLine("emp is a {0}.", emp.ToString());
    Console.ReadLine();
}
```

如果你有兴趣发现给定枚举变量的值（而不是其名称），你可以简单地将 `enum` 变量强制转换为其底层存储类型。以下是一个示例：

```
static void Main(string[] args)
{
    Console.WriteLine("**** Fun with Enums *****");
    EmpTypeEnum emp = EmpTypeEnum.Contractor;
    ...
    // 输出 "Contractor = 100"。
    Console.WriteLine("{0} = {1}", emp.ToString(), (byte)emp);
    Console.ReadLine();
}
```

**注意**

静态方法 `Enum.Format()` 通过指定所需的格式标志，提供了更精细的格式化选项。请查阅文档以获取完整的格式化标志列表。

`System.Enum` 还定义了另一个名为 `GetValues()` 的静态方法。该方法返回一个 `System.Array` 实例。数组中的每一项都对应指定枚举的一个成员。考虑以下方法，它将打印出你作为参数传入的任何枚举中的每个名称-值对：

```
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

为了测试这个新方法，请更新你的 `Main()` 方法，创建几个在 `System` 命名空间中声明的枚举类型的变量（为了稳妥起见，再加一个 `EmpTypeEnum` 枚举）。以下代码是一个示例：

```
static void Main(string[] args)
{
    Console.WriteLine("**** Fun with Enums *****");
    ...
    EmpTypeEnum e2 = EmpType.Contractor;
    // 这些类型是 System 命名空间中的枚举。
    DayOfWeek day = DayOfWeek.Monday;
    ConsoleColor cc = ConsoleColor.Gray;
    EvaluateEnum(e2);
    EvaluateEnum(day);
    EvaluateEnum(cc);
    Console.ReadLine();
}
```

部分输出如下所示：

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

正如你将在本书中看到的，枚举在 .NET Core 基类库中被广泛使用。当你使用任何枚举时，请始终记住，你可以使用 `System.Enum` 的成员来与名称-值对进行交互。

## 理解结构（即值类型）

现在你已经了解了枚举类型的作用，让我们来考察一下 .NET Core *结构*（或简称为 *structs*）的使用。结构类型非常适合对应用程序中的数学、几何和其他“原子”实体进行建模。结构（如枚举）是一种用户定义的类型；然而，结构不仅仅是名称-值对的集合。相反，结构是可以包含任意数量的数据字段以及对这些字段进行操作的成员的类型。

**注意**

如果你有面向对象编程的背景，你可以将结构视为“轻量级类类型”，因为结构提供了一种定义支持封装但无法用于构建相关类型家族的类型的方法。当你需要通过继承构建相关类型家族时，你将需要使用类类型。

从表面上看，定义和使用结构的过程很简单，但正如他们所说，细节决定成败。为了开始理解结构类型的基础知识，创建一个名为 `FunWithStructures` 的新项目。在 C# 中，结构是使用 `struct` 关键字定义的。定义一个名为 `Point` 的新结构，它定义了两个 `int` 类型的成员变量以及一组用于与所述数据进行交互的方法。

# C# 结构体详解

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

在这里，你使用 `public` 关键字定义了两个整数字段（`X` 和 `Y`），这是一个访问控制修饰符（第 5 章将进一步讨论这一点）。使用 `public` 关键字声明数据可确保调用者能够通过给定的 `Point` 变量（通过点运算符）直接访问数据。

**注意**

在类或结构中定义公共数据通常被认为是不良风格。相反，你应该定义`私有`数据，并通过`公共`属性进行访问和更改。这些细节将在第 5 章中讨论。

以下是一个 `Main()` 方法，它对 `Point` 类型进行了测试：

```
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

### 创建结构变量

当你想要创建一个结构变量时，你有多种选择。在这里，你只需创建一个 `Point` 变量，并在调用其成员之前分配每个公共字段数据。如果在使用结构之前*没有*分配每个公共字段数据（在本例中为 `X` 和 `Y`），你将收到一个编译器错误。

```
// 错误！未分配 Y 值。
Point p1;
p1.X = 10;
p1.Display();
// 正确！两个字段在使用前均已分配。
Point p2;
p2.X = 10;
p2.Y = 10;
p2.Display();
```

作为替代方案，你可以使用 C# 的 `new` 关键字创建结构变量，这将调用结构的*默认构造函数*。根据定义，默认构造函数不接受任何参数。调用结构的默认构造函数的好处是，每个字段数据都会自动设置为其默认值。

```
// 使用默认构造函数将所有字段设置为默认值。
Point p1 = new Point();
// 输出 X=0,Y=0。
p1.Display();
```

也可以使用*自定义构造函数*来设计结构。这允许你在创建变量时指定字段数据的值，而不必逐个字段地设置每个数据成员。第 5 章将详细讨论构造函数；不过，为了说明这一点，请使用以下代码更新 `Point` 结构：

```
struct Point
{
    // 结构的字段。
    public int X;
    public int Y;
    // 自定义构造函数。
    public Point(int xPos, int yPos)
    {
        X = xPos;
        Y = yPos;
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

### 只读结构体（C# 7.2 新增）

如果需要结构体不可变，可以将其标记为只读。不可变对象必须在构造时设置，并且由于无法更改，因此性能可能更高。将结构体声明为只读时，其所有属性也必须是只读的。但你可能要问，如果属性是只读的，那该如何设置它（因为结构体必须包含所有属性）？答案是，该值必须在结构体构造期间设置。

将点类更新为以下示例：

```
readonly struct ReadOnlyPoint
{
    // 结构体的字段。
    public int X {get; }
    public int Y { get; }
    // 显示当前位置和名称。
    public void Display()
    {
        Console.WriteLine($"X = {X}, Y = {Y}");
    }
    public ReadOnlyPoint(int xPos, int yPos, string name)
    {
        X = xPos;
        Y = yPos;
    }
}
```

`Increment` 和 `Decrement` 方法已被移除，因为变量是只读的。同时注意两个属性 `X` 和 `Y`。它们没有被设置为字段，而是创建为只读自动属性。自动属性将在第 5 章中介绍。

### 只读成员（C# 8.0 新增）

C# 8.0 新增了将结构体的单个字段声明为 `readonly` 的功能。这比将整个结构体设为只读更精细。`readonly` 修饰符可以应用于方法、属性和属性访问器。将以下结构体代码添加到你的文件中，位于 `Program` 类之外：

```
struct PointWithReadOnly
{
    // 结构体的字段。
    public int X;
    public readonly int Y;
    public readonly string Name;
    // 显示当前位置和名称。
    public readonly void Display()
    {
        Console.WriteLine($"X = {X}, Y = {Y}, Name = {Name}");
    }
    // 自定义构造函数。
    public PointWithReadOnly(int xPos, int yPos, string name)
    {
        X = xPos;
        Y = yPos;
        Name = name;
    }
}
```

要使用这个新结构体，请将以下代码添加到 `Main` 方法中：

```
PointWithReadOnly p3 =
    new PointWithReadOnly(50,60,"Point w/RO");
p3.Display();
```

### ref 结构体（C# 7.2 新增）

同样在 C# 7.2 中新增，定义结构体时可以使用 `ref` 修饰符。这要求结构体的所有实例都必须在栈上分配，并且不能作为另一个类的属性进行赋值。其技术原因是 ref 结构体不能从堆中引用。栈和堆的区别将在下一节中介绍。

ref 结构体还有一些额外的限制：

- 不能赋值给类型为 `object`、`dynamic` 或接口类型的变量。

- 不能实现接口。

- 不能用作非 ref 结构体的属性。

- 不能在异步方法、迭代器、Lambda 表达式或本地函数中使用。

以下代码创建了一个简单结构体，然后尝试在该结构体中创建一个类型为 ref 结构体的属性，这将无法编译：

```
struct NormalPoint
{
    // 这无法编译
    public PointWithRef PropPointer { get; set; }
}
```

只读和 ref 修饰符可以组合使用，以同时获得两者的优势和限制。

### 可释放的 ref 结构体（C# 8.0 新增）

如上一节所述，ref 结构体（和只读 ref 结构体）不能实现接口，因此不能实现 `IDisposable`。C# 8.0 新增了通过添加 `public void Dispose()` 方法使 ref 结构体和只读 ref 结构体可释放的功能。

将以下结构体定义添加到主文件中：

# 理解值类型和引用类型

```csharp
ref struct DisposableRefStruct
{
    public int X;
    public readonly int Y;
    public readonly void Display()
    {
        Console.WriteLine($"X = {X}, Y = {Y}");
    }
    // 自定义构造函数。
    public DisposableRefStruct(int xPos, int yPos)
    {
        X = xPos;
        Y = yPos;
        Console.WriteLine("Created!");
    }
    public void Dispose()
    {
        // 在此处清理任何资源
        Console.WriteLine("Disposed!");
    }
}
```

接下来，将以下代码添加到 `Main` 方法的末尾，以创建并释放新结构体：

```csharp
var s = new DisposableRefStruct(50, 60);
s.Display();
s.Dispose();
```

> **注意：** 对象生命周期和对象释放将在第 9 章中深入介绍。

为了加深对栈和堆分配的理解，你需要探索 .NET Core 值类型和 .NET Core 引用类型之间的区别。

> **注意：** 以下关于值类型和引用类型的讨论假设你具备面向对象编程的背景。如果不是这样，你可能想跳到本章的“理解 C# 可空类型”部分，并在阅读完第 5 章和第 6 章后再回到本节。

与数组、字符串或枚举不同，C# 结构体在 .NET Core 库中没有同名的表示形式（即没有 `System.Structure` 类），而是隐式派生自 `System.ValueType`。`System.ValueType` 的作用是确保派生类型（例如任何结构体）分配在*栈*上，而不是由垃圾回收管理的*堆*上。简单来说，分配在栈上的数据可以快速创建和销毁，因为其生命周期由定义它的作用域决定。另一方面，堆上分配的数据由 .NET Core 垃圾回收器监控，其生命周期由多种因素决定，这些因素将在第 9 章中探讨。

从功能上讲，`System.ValueType` 的唯一目的是重写 `System.Object` 定义的虚方法，以使用基于值的语义而非基于引用的语义。你可能知道，重写是更改基类中定义的虚（或可能抽象）方法实现的过程。`ValueType` 的基类是 `System.Object`。实际上，`System.ValueType` 定义的实例方法与 `System.Object` 的实例方法完全相同。

```csharp
// 结构体和枚举隐式扩展 System.ValueType。
public abstract class ValueType : object
{
    public virtual bool Equals(object obj);
    public virtual int GetHashCode();
    public Type GetType();
    public virtual string ToString();
}
```

鉴于值类型使用基于值的语义，结构体（包括所有数值数据类型 [`int`、`float`] 以及任何 `enum` 或结构体）的生命周期是可预测的。当结构体变量超出定义它的作用域时，它会立即从内存中移除。

```csharp
// 当方法返回时，局部结构体
// 从栈中弹出。
static void LocalValueTypes()
{
    // 回忆一下！“int”实际上是一个 System.Int32 结构体。
    int i = 0;
    // 回忆一下！Point 是一个结构体类型。
    Point p = new Point();
} // “i”和“p”在此处从栈中弹出！
```

## 值类型、引用类型与赋值运算符

将一个值类型赋值给另一个时，会逐成员复制字段数据。对于像 `System.Int32` 这样的简单数据类型，唯一需要复制的成员就是数值。然而，对于你的 `Point` 结构，`X` 和 `Y` 的值会被复制到新的结构变量中。为了说明这一点，创建一个名为 `ValueAndReferenceTypes` 的新控制台应用程序项目，然后将之前的 `Point` 定义复制到新的命名空间中。接下来，在 `Program` 类型中添加以下方法：

```csharp
// 将两个内部值类型赋值，会在栈上产生两个独立的变量。
static void ValueTypeAssignment()
{
    Console.WriteLine("赋值值类型\n");
    Point p1 = new Point(10, 10);
    Point p2 = p1;
    // 打印两个点。
    p1.Display();
    p2.Display();
    // 修改 p1.X 并再次打印。p2.X 不会改变。
    p1.X = 100;
    Console.WriteLine("\n=> 修改了 p1.X\n");
    p1.Display();
    p2.Display();
}
```

这里，你创建了一个 `Point` 类型的变量（名为 `p1`），然后将其赋值给另一个 `Point` 变量（`p2`）。由于 `Point` 是值类型，栈上会有两个 `Point` 类型的副本，每个副本都可以独立操作。因此，当你修改 `p1.X` 的值时，`p2.X` 的值不受影响。

```
赋值值类型
X = 10, Y = 10
X = 10, Y = 10
=> 修改了 p1.X
X = 100, Y = 10
X = 10, Y = 10
```

与值类型形成鲜明对比的是，当你将赋值运算符应用于引用类型（即所有类实例）时，你实际上是在重定向引用变量在内存中所指向的对象。为了说明这一点，创建一个名为 `PointRef` 的新类类型，它拥有与 `Point` 结构相同的成员，只需将构造函数重命名以匹配类名即可。

```csharp
// 类始终是引用类型。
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

现在，在以下新方法中使用你的 `PointRef` 类型。请注意，除了使用 `PointRef` 类而非 `Point` 结构之外，代码与 `ValueTypeAssignment()` 方法完全相同。

```csharp
static void ReferenceTypeAssignment()
{
    Console.WriteLine("赋值引用类型\n");
    PointRef p1 = new PointRef(10, 10);
    PointRef p2 = p1;
    // 打印两个点引用。
    p1.Display();
    p2.Display();
    // 修改 p1.X 并再次打印。
    p1.X = 100;
    Console.WriteLine("\n=> 修改了 p1.X\n");
    p1.Display();
    p2.Display();
}
```

在这种情况下，你有两个引用指向托管堆上的同一个对象。因此，当你通过 `p1` 引用修改 `X` 的值时，`p2.X` 也会报告相同的值。假设你在 `Main()` 中调用了这个新方法，输出应该如下所示：

```
赋值引用类型
X = 10, Y = 10
X = 10, Y = 10
=> 修改了 p1.X
X = 100, Y = 10
X = 100, Y = 10
```

## 包含引用类型的值类型

现在你已经对值类型和引用类型的基本区别有了更好的理解，让我们来看一个更复杂的例子。假设你有以下引用（类）类型，它维护一个信息性的 `string`，可以通过自定义构造函数进行设置：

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

## 值类型与引用类型

```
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
            RectInfo.infoString, RectTop, RectBottom, RectLeft, RectRight);
    }
}
```

至此，你在一个值类型中包含了一个引用类型。现在最关键的问题是：“如果你将一个 `Rectangle` 变量赋值给另一个，会发生什么？” 根据你已经了解的值类型知识，可以正确推断出整数数据（它本身就是一个结构——`System.Int32`）对于每个 `Rectangle` 变量来说应该是独立的实体。但内部的引用类型呢？对象的*状态*会被完全复制，还是对该对象的引用会被复制？为了回答这个问题，定义以下方法并从 `Main()` 中调用它：

```
static void ValueTypeContainingRefType()
{
    // 创建第一个 Rectangle。
    Console.WriteLine("-> 创建 r1");
    Rectangle r1 = new Rectangle("First Rect", 10, 10, 50, 50);
    // 现在将一个新的 Rectangle 赋值给 r1。
    Console.WriteLine("-> 将 r2 赋值给 r1");
    Rectangle r2 = r1;
    // 修改 r2 的一些值。
    Console.WriteLine("-> 修改 r2 的值");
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
-> 修改 r2 的值
String = This is new info!, Top = 10, Bottom = 50, Left = 10, Right = 50
String = This is new info!, Top = 10, Bottom = 4444, Left = 10, Right = 50
```

如你所见，当你通过 `r2` 引用修改信息字符串的值时，`r1` 引用也显示相同的值。默认情况下，当一个值类型包含其他引用类型时，赋值会导致引用的复制。这样，你就有了两个独立的结构，每个结构都包含一个指向内存中同一对象的引用（即浅拷贝）。当你想要执行深拷贝（将内部引用的状态完全复制到一个新对象中）时，一种方法是实现 `ICloneable` 接口（你将在第 8 章中这样做）。

### 按值传递引用类型

如本章前面所述，引用类型或值类型可以作为参数传递给方法。然而，按引用传递引用类型（例如类）与按值传递它有着显著区别。为了理解这一区别，假设你在一个名为 `RefTypeValTypeParams` 的新控制台应用程序项目中定义了一个简单的 `Person` 类，定义如下：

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

现在，如果你创建一个允许调用者按值发送 `Person` 对象的方法（注意没有参数修饰符，例如 `out` 或 `ref`），会发生什么？

```
static void SendAPersonByValue(Person p)
{
    // 改变 "p" 的年龄？
    p.personAge = 99;
    // 调用者能看到这个重新赋值吗？
    p = new Person("Nikki", 99);
}
```

请注意 `SendAPersonByValue()` 方法如何尝试将传入的 `Person` 引用重新赋值给一个新的 `Person` 对象，同时更改一些状态数据。现在，让我们使用以下 `Main()` 方法来测试这个方法：

```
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

如你所见，`personAge` 的值已被修改。结合引用类型的工作方式，前面讨论过的这种行为现在应该更清晰了。既然你能够更改传入的 `Person` 的状态，那么复制了什么？答案是：指向调用者对象的引用的副本。因此，由于 `SendAPersonByValue()` 方法与调用者指向同一个对象，所以可以更改该对象的状态数据。但无法做到的是重新赋值该引用*所指向的内容*。

### 按引用传递引用类型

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

正如你所料，这允许被调用者完全灵活地操作传入的参数。被调用者不仅可以更改对象的状态，如果它愿意，还可以将引用重新赋值给一个新的 `Person` 对象。现在思考以下更新后的 `Main()` 方法：

```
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

如你所见，一个名为 `Mel` 的对象在调用后返回时变成了名为 `Nikki` 的对象，因为该方法能够更改传入引用在内存中所指向的内容。在传递引用类型时需要牢记的金科玉律如下：

- 如果引用类型是按引用传递的，被调用者可以更改对象状态数据的值，以及它所引用的对象。

- 如果引用类型是按值传递的，被调用者可以更改对象状态数据的值，但*不能*更改它所引用的对象。

### 关于值类型和引用类型的最终细节

为了总结这个主题，请考虑表 4-3 中的信息，该表总结了值类型和引用类型之间的核心区别。

**表 4-3.** 值类型与引用类型对比

| 有趣的问题 | 值类型 | 引用类型 |
| --- | --- | --- |
| 对象分配在哪里？ | 分配在栈上。 | 分配在托管堆上。 |

| 变量如何表示？ | 值类型变量是本地副本。 | 引用类型变量指向分配实例所占用的内存。 |
| --- | --- | --- |
| 基类型是什么？ | 隐式扩展 `System.ValueType`。 | 可以从任何其他类型派生（除了 `System.ValueType`），只要该类型不是“密封的”（更多细节见第 6 章）。 |
| 此类型能否作为其他类型的基类型？ | 不能。值类型始终是密封的，不能被继承。 | 可以。如果该类型不是密封的，它可以作为其他类型的基类型。 |
| 默认的参数传递行为是什么？ | 变量按值传递（即变量的副本被传入被调用的函数）。 | 对于引用类型，引用是按值复制的。 |
| 此类型能否重写 `System.Object.Finalize()`？ | 不能。 | 可以，间接地（更多细节见第 9 章）。 |
| 我可以为此类型定义构造函数吗？ | 可以，但默认构造函数是保留的（即你的自定义构造函数必须都有参数）。 | 当然可以！ |
| 此类型的变量何时消亡？ | 当它们超出定义的作用域时。 | 当对象被垃圾回收时（见第 9 章）。 |

尽管存在差异，值类型和引用类型都具有实现接口的能力，并且可以支持任意数量的字段、方法、重载运算符、常量、属性和事件。

## 理解 C# 可空类型

让我们使用一个名为 `NullableValueTypes` 的控制台应用程序项目来探讨`可空数据类型`的作用，并将解决方案名称更改为 `NullableTypes`。如你所知，C# 数据类型具有固定的范围，并表示为 `System` 命名空间中的一种类型。例如，`System.Boolean` 数据类型可以被赋值为集合 `{true, false}` 中的一个值。现在，回想一下，所有数值数据类型（以及 `Boolean` 数据类型）都是`值类型`。值类型永远不能被赋值为 `null`，因为 `null` 用于建立空对象引用。

```csharp
static void Main(string[] args)
{
    // 编译器错误！
    // 值类型不能设置为 null！
    bool myBool = null;
    int myInt = null;
}
```

C# 支持`可空数据类型`的概念。简单来说，可空类型可以表示其基础类型的所有值，再加上 `null` 值。因此，如果你声明一个可空的 `bool`，它可以被赋值为集合 `{true, false, null}` 中的一个值。这在处理关系数据库时非常有用，因为数据库表中经常会出现未定义的列。如果没有可空数据类型的概念，在 C# 中就没有方便的方法来表示没有数值的数值数据点。

要定义可空变量类型，需要在基础数据类型后加上问号符号（`?`）。在 C# 8.0 之前，此语法仅适用于值类型（更多信息请参见“可空引用类型”部分）。与非可空变量一样，局部可空变量在使用前必须被赋予初始值。

```csharp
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

### 可为空值类型

在 C# 中，`?` 后缀表示法是创建泛型 `System.Nullable<T>` 结构类型实例的简写形式。它也用于创建可为空引用类型（将在下一节介绍），尽管其行为略有不同。虽然要到第 10 章才会详细讲解泛型，但理解 `System.Nullable<T>` 类型提供了一组所有可为空类型都能使用的成员，这一点非常重要。

例如，你可以通过编程方式，使用 `HasValue` 属性或 `!=` 运算符来检测可为空变量是否确实被赋值为 `null`。可为空类型的赋值可以直接获取，也可以通过 `Value` 属性获取。实际上，由于 `?` 后缀只是使用 `Nullable<T>` 的简写，你可以像下面这样实现 `LocalNullableVariables()` 方法：

```csharp
static void LocalNullableVariablesUsingNullable()
{
    // 使用 Nullable<T> 定义一些局部可为空类型。
    Nullable<int> nullableInt = 10;
    Nullable<double> nullableDouble = 3.14;
    Nullable<bool> nullableBool = null;
    Nullable<char> nullableChar = 'a';
    Nullable<int>[] arrayOfNullableInts = new Nullable<int>[10];
}
```

如前所述，在与数据库交互时，可为空数据类型特别有用，因为数据表中的列可能有意为空（例如，未定义）。为了说明这一点，假设有以下类，它模拟了访问一个包含两列可能为 `null` 的数据库表的过程。请注意，`GetIntFromDatabase()` 方法没有为可为空整数成员变量赋值，而 `GetBoolFromDatabase()` 方法则为 `bool?` 成员赋了一个有效值。

```csharp
class DatabaseReader
{
    // 可为空数据字段。
    public int? numericValue = null;
    public bool? boolValue = true;

    // 注意可为空的返回类型。
    public int? GetIntFromDatabase()
    { return numericValue; }

    // 注意可为空的返回类型。
    public bool? GetBoolFromDatabase()
    { return boolValue; }
}
```

现在，假设有以下 `Main()` 方法，它调用了 `DatabaseReader` 类的每个成员，并使用 `HasValue` 和 `Value` 成员以及 C# 相等运算符（确切地说是“不等于”运算符）来检测赋值情况：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 可为空值类型乐趣多 *****\n");
    DatabaseReader dr = new DatabaseReader();

    // 从“数据库”获取整数。
    int? i = dr.GetIntFromDatabase();
    if (i.HasValue)
    {
        Console.WriteLine("'i' 的值为: {0}", i.Value);
    }
    else
    {
        Console.WriteLine("'i' 的值未定义。");
    }

    // 从“数据库”获取布尔值。
    bool? b = dr.GetBoolFromDatabase();
    if (b != null)
    {
        Console.WriteLine("'b' 的值为: {0}", b.Value);
    }
    else
    {
        Console.WriteLine("'b' 的值未定义。");
    }
    Console.ReadLine();
}
```

### 可为空引用类型（C# 8.0 新特性）

C# 8 中的一个重大变化是支持可为空引用类型。事实上，这一变化如此重大，以至于 .NET Framework 无法更新以支持此新功能。因此，决定仅在 .NET Core 3.0 及更高版本中支持 C# 8，并且对可为空引用类型的支持是选择加入的。默认情况下，当你在 .NET Core 3.0/3.1 中创建新项目时，引用类型的工作方式与 C# 7 中相同。这是为了防止破坏 C# 8 之前生态系统中存在的数十亿行代码。

可为空引用类型遵循许多与可为空值类型相同的规则。不可为空引用类型必须在初始化时被赋予非空值，并且之后不能更改为空值。可为空引用类型可以为 `null`，但在首次使用之前仍然必须被赋予某个值（可以是某个对象的实际实例，也可以是 `null` 值）。

可为空引用类型使用相同的符号（`?`）来指示它们可为空。然而，这并不是使用 `System.Nullable<T>` 的简写，因为只有值类型才能用作 `T`。提醒一下，泛型和约束将在第 10 章中介绍。

#### 选择加入可为空引用类型

对可为空引用类型的支持通过设置“可为空上下文”来控制。这个上下文可以大到整个项目（通过更新项目文件），也可以小到几行代码（通过使用编译器指令）。可以设置两种上下文：

- **可为空注释上下文**：启用/禁用可为空引用类型的可为空注释（`?`）。

- **可为空警告上下文**：启用/禁用可为空引用类型的编译器警告。

要查看这些功能的效果，请在解决方案资源管理器中右键单击 `NullableTypes` 解决方案名称，选择 **添加 ➤ 新建项目**，添加一个名为 `NullableReferenceTypes` 的新控制台应用程序。在解决方案资源管理器中双击项目名称（或右键单击项目名称并选择“编辑项目文件”）打开项目文件。通过添加 `<Nullable>` 节点来更新项目文件以支持可为空引用类型（所有可用选项如表 4-4 所示）。

**表 4-4.** 项目文件中 `Nullable` 的值

| 值 | 含义 |
| --- | --- |
| `enable` | 启用可为空注释，并启用可为空警告。 |
| `warnings` | 禁用可为空注释，并启用可为空警告。 |
| `annotations` | 启用可为空注释，并禁用可为空警告。 |
| `disable` | 禁用可为空注释，并禁用可为空警告。 |

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

`<Nullable>` 元素影响整个项目。要控制项目的较小部分，请使用表 4-5 中所示的编译器指令。

**表 4-5.** `#nullable` 编译器指令的值

| 值 | 含义 |
| --- | --- |
| `enable` | 启用注释并启用警告。 |
| `disable` | 禁用注释并禁用警告。 |
| `restore` | 将所有设置恢复为项目设置。 |
| `disable warnings` | 禁用警告，注释不受影响。 |
| `enable warnings` | 启用警告，注释不受影响。 |
| `restore warnings` | 警告重置为项目设置，注释不受影响。 |
| `disable annotations` | 禁用注释，警告不受影响。 |
| `enable annotations` | 启用注释，警告不受影响。 |
| `restore annotations` | 注释重置为项目设置，警告不受影响。 |

## 可空引用类型实战

很大程度上由于这一变更的重要性，可空类型仅在不正确使用时才会抛出错误。将以下类添加到 `Program.cs` 文件中：

```csharp
public class TestClass
{
    public string Name { get; set; }
    public int Age { get; set; }
}
```

如你所见，这只是一个普通的类。当你在代码中使用这个类时，可空性就体现出来了。请看以下声明：

```csharp
string? nullableString = null;
TestClass? myNullableClass = null;
```

项目文件设置使整个项目成为可空上下文。可空上下文允许 `string` 和 `TestClass` 类型的声明使用可空注释（`?`）。以下代码行因在可空上下文中将 `null` 赋值给不可空类型而生成警告（CS8600）：

```csharp
// 警告 CS8600：将 null 字面量或可能的 null 值转换为不可空类型
TestClass myNonNullableClass = myNullableClass;
```

为了更精细地控制项目中可空上下文的位置，你可以使用编译器指令（如前所述）来启用或禁用该上下文。以下代码关闭了可空上下文（在项目级别设置），然后通过恢复项目设置重新启用它：

```csharp
#nullable disable
TestClass anotherNullableClass = null;
// 警告 CS8632：可空引用类型的注释仅应在 '#nullable' 注释范围内的代码中使用
TestClass? badDefinition = null;
// 警告 CS8632：可空引用类型的注释仅应在 '#nullable' 注释范围内的代码中使用
string? anotherNullableString = null;
#nullable restore
```

要运行 `NullableReferenceTypes` 项目，请在解决方案资源管理器中右键单击该项目，然后选择“设为启动项目”。这会告知 Visual Studio，当你按下 F5（或单击绿色运行箭头）时启动此项目。

最后一点，可空引用类型没有 `HasValue` 和 `Value` 属性，因为这些属性是由 `System.Nullable<T>` 提供的。

## 迁移注意事项

当将代码从 C# 7 迁移到 C# 8 并希望使用可空引用类型时，你可以结合使用项目设置和编译器指令来处理代码。一种常见做法是，首先为整个项目启用警告并禁用可空注释。然后，在清理代码区域时，使用编译器指令逐步启用注释。

### null 合并运算符

接下来要注意的是，任何可能具有 `null` 值的变量都可以使用 C# 的 `??` 运算符，其正式名称为 *null 合并运算符*。如果检索到的值实际上是 `null`，此运算符允许你为可空类型赋值。在此示例中，假设如果 `GetIntFromDatabase()` 返回的值是 `null`，你想将本地可空整数赋值为 100（当然，这个方法被编程为始终返回 `null`，但我相信你明白大意）。回到 `NullableValueTypes` 项目（并将其设为启动项目），然后输入以下代码：

```csharp
static void Main(string[] args)
{
    // 为简洁起见省略
    Console.WriteLine("***** 可空数据类型趣谈 *****\n");
    DatabaseReader dr = new DatabaseReader();
    ...
    // 如果 GetIntFromDatabase() 返回的值为 null，
    // 则将本地变量赋值为 100。
    int myData = dr.GetIntFromDatabase() ?? 100;
    Console.WriteLine("myData 的值：{0}", myData);
    Console.ReadLine();
}
```

使用 `??` 运算符的好处是，它提供了传统 `if`/`else` 条件语句的更紧凑版本。不过，如果你愿意，也可以编写以下功能等效的代码，以确保如果返回值为 `null`，它确实会被设置为 100：

```csharp
// 不使用 ?? 语法的详细写法。
int? moreData = dr.GetIntFromDatabase();
if (!moreData.HasValue)
{
    moreData = 100;
}
Console.WriteLine("moreData 的值：{0}", moreData);
```

### null 合并赋值运算符（C# 8.0 新增）

在 null 合并运算符的基础上，C# 8 引入了 *null 合并赋值运算符*（`??=`）。此运算符仅在左侧为 `null` 时，才将左侧赋值为右侧的值。例如，输入以下代码：

```csharp
// null 合并赋值运算符
int? nullableInt = null;
nullableInt ??= 12;
nullableInt ??= 14;
Console.WriteLine(nullableInt);
```

`nullableInt` 变量被初始化为 `null`。下一行将变量赋值为 12，因为左侧确实为 `null`。再下一行*不会*将变量赋值为 14，因为它已经不是 `null` 了。

### null 条件运算符

编写软件时，检查传入参数（即从类型成员（方法、属性、索引器）返回的值）是否为 `null` 是很常见的。例如，假设你有一个方法，它接受一个字符串数组作为单个参数。为了安全起见，你可能想在继续操作之前测试是否为 `null`。这样，如果数组为空，你就不会遇到运行时错误。以下是执行此类检查的传统方式：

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

这里，你使用条件作用域来确保如果数组为 `null`，则不会访问 `string` 数组的 `Length` 属性。如果调用者未能创建数据数组，而是像这样调用你的方法，你仍然是安全的，不会触发运行时错误：

```csharp
TesterMethod(null);
```

C# 包含了 `null` 条件运算符标记（放置在变量类型之后但访问运算符之前的问号）来简化之前的错误检查。现在，你无需显式构建条件语句来检查 `null`，可以编写如下代码：

```csharp
static void TesterMethod(string[] args)
{
    // 在访问数组数据之前，我们应该检查是否为 null！
    Console.WriteLine($"你向我发送了 {args?.Length} 个参数。");
}
```

在这种情况下，你没有使用条件语句。相反，你直接在 `string` 数组变量后添加了 `?` 运算符。如果变量为 `null`，它对 `Length` 属性的调用不会引发运行时错误。如果你想打印一个实际值，可以利用 null 合并运算符来分配一个默认值，如下所示：

```csharp
Console.WriteLine($"你向我发送了 {args?.Length ?? 0} 个参数。");
```

在编码的其他一些领域，C# 6.0 的 `null` 条件运算符也会非常方便，尤其是在处理委托和事件时。这些主题将在本书后面（参见第 12 章）讨论，届时你将看到更多示例。

## 元组（新增/更新于 7.0 版本）

在本章结束前，让我们通过一个名为 `FunWithTuples` 的控制台应用程序项目来探讨元组的作用。正如本章前面提到的，使用 `out` 参数的一种方式是从方法调用中获取多个返回值。另一种方式是使用一种非常轻量的结构，称为元组。

元组是包含多个字段的轻量级数据结构。它们实际上在 C# 6 中就被引入语言，但功能非常有限。C# 6 的实现还存在一个潜在的重大问题：每个字段都被实现为引用类型，这可能会造成内存和/或性能问题（由于装箱/拆箱）。

在 C# 7 中，元组使用新的 `ValueTuple` 数据类型代替引用类型，从而可能节省大量内存。`ValueTuple` 数据类型会根据元组属性的数量创建不同的结构体。C# 7 中新增的另一个特性是，元组中的每个属性都可以被赋予特定的名称（就像变量一样），这极大地增强了可用性。

关于元组，有两个重要的注意事项：

-   字段不会被验证。

-   你不能定义自己的方法。

它们的设计初衷仅仅是作为一种轻量级的数据传输机制。

### 元组入门

理论讲够了，让我们来写一些代码！要创建一个元组，只需将要赋给元组的值用圆括号括起来，如下所示：

```csharp
("a", 5, "c")
```

请注意，这些值不必都是相同的数据类型。这种圆括号结构也用于将元组赋值给一个变量（或者你可以使用 `var` 关键字，编译器会为你分配数据类型）。要将前面的例子赋值给一个变量，下面两行代码实现的效果相同。`values` 变量将是一个包含两个 `string` 属性和一个夹在中间的 `int` 属性的元组。

```csharp
(string, int, string) values = ("a", 5, "c");
var values = ("a", 5, "c");
```

默认情况下，编译器会将每个属性命名为 `ItemX`，其中 `X` 表示该属性在元组中从 1 开始的位置。对于前面的例子，属性名称是 `Item1`、`Item2` 和 `Item3`。访问它们的方式如下：

```csharp
Console.WriteLine($"第一个项目: {values.Item1}");
Console.WriteLine($"第二个项目: {values.Item2}");
Console.WriteLine($"第三个项目: {values.Item3}");
```

也可以在语句的右侧或左侧为元组中的每个属性添加特定的名称。虽然在语句的两侧都分配名称不会导致编译器错误，但如果这样做，右侧的名称将被忽略，只会使用左侧的名称。下面两行代码展示了在左侧和右侧设置名称，并且达到相同效果：

```csharp
(string FirstLetter, int TheNumber, string SecondLetter) valuesWithNames = ("a", 5, "c");
var valuesWithNames2 = (FirstLetter: "a", TheNumber: 5, SecondLetter: "c");
```

现在，元组上的属性既可以使用字段名称访问，也可以使用 `ItemX` 表示法访问，如下面的代码所示：

```csharp
Console.WriteLine($"第一个项目: {valuesWithNames.FirstLetter}");
Console.WriteLine($"第二个项目: {valuesWithNames.TheNumber}");
Console.WriteLine($"第三个项目: {valuesWithNames.SecondLetter}");
// 使用项目表示法仍然有效！
Console.WriteLine($"第一个项目: {valuesWithNames.Item1}");
Console.WriteLine($"第二个项目: {valuesWithNames.Item2}");
Console.WriteLine($"第三个项目: {valuesWithNames.Item3}");
```

请注意，当在右侧设置名称时，你必须使用关键字 `var` 来声明变量。明确指定数据类型（即使没有自定义名称）会触发编译器使用左侧，使用 `ItemX` 表示法分配属性，并忽略右侧设置的任何自定义名称。以下两个例子忽略了 `Custom1` 和 `Custom2` 名称：

```csharp
(int, int) example = (Custom1:5, Custom2:7);
(int Field1, int Field2) example = (Custom1:5, Custom2:7);
```

同样重要的是要指出，自定义字段名称仅在编译时存在，在运行时使用反射检查元组时不可用（反射将在第 17 章中介绍）。

元组也可以嵌套，即元组中包含元组。由于元组中的每个属性都是一个数据类型，而元组本身也是一种数据类型，因此以下代码是完全合法的：

### 推断变量名称（更新于 7.1 版本）

C# 7.1 中对元组的一个更新是 C# 能够推断元组的变量名称，如下所示：

```csharp
Console.WriteLine("=> 推断的元组名称");
var foo = new {Prop1 = "first", Prop2 = "second"};
var bar = (foo.Prop1, foo.Prop2);
Console.WriteLine($"{bar.Prop1};{bar.Prop2}");
```

### 元组相等性/不等性（新增于 7.3 版本）

C# 7.1 中新增的一个特性是元组的相等性（`==`）和不等性（`!=`）比较。在测试不等性时，比较运算符会对元组内的数据类型执行隐式转换，包括比较可为空和不可为空的元组和/或属性。这意味着尽管 `int`/`long` 类型不同，以下测试也能完美运行：

```csharp
Console.WriteLine("=> 元组相等性/不等性");
// 提升转换
var left = (a: 5, b: 10);
(int? a, int? b) nullableMembers = (5, 10);
Console.WriteLine(left == nullableMembers); // 也为 true
// left 转换后的类型为 (long, long)
(long a, long b) longTuple = (5, 10);
Console.WriteLine(left == longTuple); // 也为 true
// 在 (long, long) 元组上执行比较
(long a, int b) longFirst = (5, 10);
(int a, long b) longSecond = (5, 10);
Console.WriteLine(longFirst == longSecond); // 也为 true
```

包含元组的元组也可以进行比较，但前提是它们具有相同的结构。你不能将一个包含三个 `int` 属性的元组与另一个包含两个 `int` 和一个元组的元组进行比较。

### 元组作为方法返回值

在本章前面，我们使用 `out` 参数从方法调用中返回多个值。还有其他方法可以做到这一点，例如专门创建一个类或结构体来返回这些值。但是，如果这个类或结构体仅用于一个方法的数据传输，那么这就是额外的工作和不需要开发的额外代码。元组非常适合这个任务，它轻量级，易于声明和使用。

这是来自 `out` 参数部分的一个例子。它返回三个值，但需要传入三个参数作为调用代码的传输机制。

```csharp
static void FillTheseValues(out int a, out string b, out bool c)
{
    a = 9;
    b = "Enjoy your string.";
    c = true;
}
```

通过使用元组，你可以移除这些参数，但仍然能取回这三个值。

```
static (int a,string b,bool c) FillTheseValues()
{
return (9,"Enjoy your string.",true);
}
```

调用这个方法就像调用任何其他方法一样简单。

```
var samples = FillTheseValues();
Console.WriteLine($"整数是: {samples.a}");
Console.WriteLine($"字符串是: {samples.b}");
Console.WriteLine($"布尔值是: {samples.c}");
```

也许一个更好的例子是将全名分解成各个部分（名、中间名、姓）。以下代码接收一个全名并返回一个包含不同部分的元组：

```
static (string first, string middle, string last) SplitNames(string fullName)
{
// 执行拆分名称所需的操作
return ("Philip", "F", "Japikse");
}
```

### 元组与弃元

接着上面的 `SplitNames()` 例子，假设你知道你只需要名和姓，而不关心中间名。通过为你想要返回的值提供变量名，并用下划线（`_`）占位符填充不需要的值，你可以像这样精简返回值：

```
var (first, _, last) = SplitNames("Philip F Japikse");
Console.WriteLine($"{first}:{last}");
```

元组中的中间名值被丢弃了。

#### 元组模式匹配 Switch 表达式（C# 8.0 新特性）

现在你已经对元组有了透彻的理解，是时候重新审视第 3 章中关于元组的 switch 表达式了。以下是该示例的再次呈现：

```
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

在此示例中，两个参数在传入 switch 表达式时被转换为一个元组。相关的值在 switch 表达式中被表示出来，而任何其他情况则由最后一个由两个弃元组成的元组处理。

`RockPaperScissors` 方法签名也可以写成接收一个元组，如下所示：

```
static string RockPaperScissors2(
(string first, string second) value)
{
return value switch
{
//为简洁起见，此处省略
};
}
```

### 解构元组

`解构` 是指将元组的属性分离出来以便单独使用的术语。`FillTheseValues` 方法正是这样做的。但这种模式还有另一个有用的用途，那就是解构自定义类型。

以本章前面使用的 `Point` 结构的一个简化版本为例。新增了一个名为 `Deconstruct()` 的方法，用于将 `Point` 实例的各个属性作为包含 `XPos` 和 `YPos` 属性的元组返回。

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

注意上面代码清单中加粗显示的新 `Deconstruct()` 方法。这个方法可以任意命名，但按照惯例，通常命名为 `Deconstruct()`。这允许通过返回一个元组，仅通过一次方法调用就能获取结构的各个值。

```
Point p = new Point(7,5);
var pointValues = p.Deconstruct();
Console.WriteLine($"X is: {pointValues.XPos}");
Console.WriteLine($"Y is: {pointValues.YPos}");
```

#### 使用位置模式匹配解构元组（C# 8.0 新特性）

当元组具有可访问的 `Deconstruct` 方法时，可以在基于元组的 switch 表达式中使用该解构。使用 `Point` 示例，以下代码使用生成的元组，并将这些值用于每个表达式的 `when` 子句：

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

如果 `Deconstruct` 方法使用两个 `out` 参数定义，那么 switch 表达式将自动解构该点。按如下方式向 `Point` 添加另一个 `Deconstruct` 方法：

```
public void Deconstruct(out int XPos, out int YPos)
=> (XPos,YPos)=(X, Y);
```

现在你可以将 `GetQuadrant` 方法更新（或新增一个）为：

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

这个变化非常细微（并以粗体突出显示）。在 switch 表达式中，不再调用 `p.Deconstruct`，而是直接使用 `Point` 变量。

## 本章小结

本章首先探讨了数组。然后，我们讨论了允许你构建自定义方法的 C# 关键字。回顾一下，默认情况下参数是按值传递的；但是，如果你使用 `ref` 或 `out` 标记参数，则可以按引用传递参数。你还了解了可选参数或命名参数的作用，以及如何定义和调用接受参数数组的方法。

在研究了方法重载的主题之后，本章的大部分内容探讨了关于枚举和结构如何在 C# 中定义以及在 .NET Core 基类库中表示的几个细节。在此过程中，你研究了关于值类型和引用类型的几个细节，包括当它们作为参数传递给方法时的行为方式，以及如何使用 `?`、`??`、`??=` 运算符与可为空的数据类型和可能为 `null` 的变量（例如，引用类型变量和可为空的值类型变量）进行交互。

本章的最后一部分探讨了 C# 中一个期待已久的功能：元组。在理解了它们是什么以及如何工作之后，你使用它们从方法中返回多个值，以及解构自定义类型。

在第 5 章中，你将开始深入探讨面向对象开发的细节。