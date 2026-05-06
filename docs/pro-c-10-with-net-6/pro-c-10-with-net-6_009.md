# 第 4 章 ■ C#核心编程结构，第二部分

```
{
Console.WriteLine(s);
}
Console.WriteLine();
```

至此，你应该已经熟悉了定义、填充和检查 C#数组变量内容的过程。为了完善这一知识体系，现在让我们来探讨一下`System.Array`类的作用。

## 使用`System.Array`基类

你创建的每个数组都从`System.Array`类中获得了大部分功能。利用这些通用成员，你可以使用一致的对象模型对数组进行操作。表 4-1 列出了一些比较有趣的成员（请务必查阅文档以获取完整细节）。

***表 4-1.** `System.Array`的精选成员*

| `Array`类的成员 | 含义 |
| --- | --- |
| `Clear()` | 此静态方法将数组中的一系列元素设置为空值（数字设为 0，对象引用设为`null`，布尔值设为`false`）。 |
| `CopyTo()` | 此方法用于将元素从源数组复制到目标数组。 |
| `Length` | 此属性返回数组中的项数。 |
| `Rank` | 此属性返回当前数组的维度数。 |
| `Reverse()` | 此静态方法反转一维数组的内容。 |
| `Sort()` | 此静态方法对一维数组的内置类型进行排序。如果数组中的元素实现了`IComparer`接口，你也可以对自定义类型进行排序（参见第[8](https://doi.org/10.1007/978-1-4842-7869-7_8)章[和第 10 章](https://doi.org/10.1007/978-1-4842-7869-7_10)）。 |

让我们看看其中一些成员的实际应用。以下辅助方法使用了静态的`Reverse()`和`Clear()`方法，将字符串类型数组的信息输出到控制台：

```csharp
static void SystemArrayFunctionality()
{
    Console.WriteLine("=> 使用 System.Array。");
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
    // ...并打印它们。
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

如果你调用此方法，将得到如下所示的输出：

```
=> 使用 System.Array。
-> 这是数组：
Tones on Tail, Bauhaus, Sisters of Mercy,
-> 反转后的数组
Sisters of Mercy, Bauhaus, Tones on Tail,
-> 清除了除一个之外的所有成员...
Sisters of Mercy, , ,
```

请注意，`System.Array`的许多成员被定义为静态成员，因此在类级别调用（例如，`Array.Sort()`和`Array.Reverse()`方法）。这些方法会传入你想要处理的数组。`System.Array`的其他成员（例如`Length`属性）则绑定在对象级别；因此，你可以直接在数组上调用该成员。

##### 使用索引和范围（新增于 8.0，更新于 10.0）

为了简化对序列（包括数组）的操作，C# 8 引入了两种新类型和两个新运算符，用于处理数组。

- `System.Index` 表示序列中的索引。
- `System.Range` 表示索引的子范围。
- 末尾索引运算符（`^`）指定索引相对于序列的末尾。
- 范围运算符（`..`）将范围的起始和结束指定为其操作数。

> **注意** 索引和范围可用于数组、字符串、`Span<T>`、`ReadOnlySpan<T>`以及（在.NET 6/C# 10 中新增的）`IEnumerable<T>`。



如您所见，数组的索引从零（`0`）开始。序列的末尾是序列的`length - 1`。之前打印`gothicBands`数组的`for`循环可以更新为以下代码：

```
for (int i = 0; i < gothicBands.Length; i++)
{
    Index idx = i;
    // Print a name
    Console.Write(gothicBands[idx] + ", ");
}
```

末尾索引运算符允许您指定距离序列末尾多少个位置，从`length`开始计数。请记住，序列中的最后一个元素比实际长度小一，因此`⁰`会导致错误。以下代码以逆序打印数组：

```
for (int i = 1; i <= gothicBands.Length; i++)
{
    Index idx = ^i;
    // Print a name
    Console.Write(gothicBands[idx] + ", ");
}
```

范围运算符指定一个起始索引和结束索引，允许访问列表中的子序列。范围的起始是包含的，范围的结束是排除的。例如，要提取数组的前两个成员，请创建一个从`0`（第一个成员）到`2`（比所需索引位置多一）的范围。

```
foreach (var itm in gothicBands[0..2])
{
    // Print a name
    Console.Write(itm + ", ");
}
Console.WriteLine("\n");
```

范围也可以使用新的`Range`数据类型传递给序列，如下所示：

```
Range r = 0..2; //the end of the range is exclusive
foreach (var itm in gothicBands[r])
{
    // Print a name
    Console.Write(itm + ", ");
}
Console.WriteLine("\n");
```

范围可以使用整数或`Index`变量来定义。以下代码将产生相同的结果：

```
Index idx1 = 0;
Index idx2 = 2;
Range r = idx1..idx2; //the end of the range is exclusive
foreach (var itm in gothicBands[r])
{
    // Print a name
    Console.Write(itm + ", ");
}
Console.WriteLine("\n");
```

如果省略范围的起始，则使用序列的开头。如果省略范围的结束，则使用序列的长度。这不会导致错误，因为范围结束处的值是排除的。对于之前包含三个元素的数组示例，以下所有范围都代表相同的子集。

```
gothicBands[..]
gothicBands[0..⁰]
gothicBands[0..3]
```

`ElementAt()`扩展方法（位于`System.Linq`命名空间中）从数组的指定位置检索元素。在 .NET 6 / C# 10 中新增的功能是，支持使用末尾索引运算符来获取距离数组末尾指定距离的元素。以下代码从列表中获取倒数第二个乐队：

```
var band = gothicBands.ElementAt(²);
Console.WriteLine(band);
```

> **注意**：对使用`Index`和`Range`参数的支持已添加到 LINQ 中。更多信息请参见第 [13](https://doi.org/10.1007/978-1-4842-7869-7_13) 章。

##### 理解方法

让我们详细了解一下定义方法的细节。方法由访问修饰符和返回类型（如果没有返回类型则为`void`）定义，并且可以接受参数，也可以不接受参数。向调用者返回值的方法通常被称为*函数*，而不返回值的方法通常被称为*方法*。

> **注意**：方法（和类）的访问修饰符将在第 [5](https://doi.org/10.1007/978-1-4842-7869-7_5) 章中介绍。方法参数将在下一节中介绍。

在本文中，您的每个方法都具有以下基本格式：

```
// Recall that static methods can be called directly
// without creating a class instance.
// static returnType MethodName(parameter list) { /* Implementation */ }
static int Add(int x, int y)
{
    return x + y;
}
```

在接下来的几章中，您将看到，方法可以在类、结构体或（C# 8 中新增的）接口的范围内实现。

###### 理解表达式主体成员

您已经了解了返回值的简单方法，例如`Add()`方法。C# 6 引入了表达式主体成员，它简化了单行方法的语法。例如，`Add()`可以使用以下语法重写：

```
static int Add(int x, int y) => x + y;
```



这就是通常所说的*语法糖*，意味着生成的中间语言（IL）并无不同。它只是编写方法的另一种方式。有些人觉得它更易读，有些人则不这么认为，因此选择权在你（或你的团队）手中，决定你们偏好哪种风格。

> **注意** 不要对 `=>` 运算符感到惊慌。这是一个 Lambda 操作，将在[第 12 章](https://doi.org/10.1007/978-1-4842-7869-7_12)中详细讨论。该章节还会精确解释表达式体成员*如何*工作。目前，只需将它们视为编写单行语句的快捷方式即可。

###### 理解局部函数（C# 7.0 新增，9.0 更新）

C# 7.0 引入的一项功能是能够在方法内部创建方法，官方称之为*局部函数*。局部函数是在另一个函数内部声明的函数，它必须是私有的，从 C# 8.0 开始可以是静态的（参见下一节），并且不支持重载。局部函数支持嵌套：一个局部函数内部可以声明另一个局部函数。

为了了解其工作原理，创建一个名为 `FunWithLocalFunctions` 的新控制台应用程序项目。举个例子，假设你想扩展之前使用的 `Add()` 示例，使其包含对输入的验证。实现此目的的方法有很多，其中一种简单的方法是将验证逻辑直接添加到 `Add()` 方法中。我们就采用这种方式，将之前的示例更新为以下代码（注释代表验证逻辑）：

```csharp
static int Add(int x, int y)
{
    //在此处进行一些验证
    return x + y;
}
```

如你所见，并没有大的变化。只是添加了一条注释，表明实际代码应该执行某些操作。如果你想将方法的实际目的（返回参数之和）与参数的验证分离开来，该怎么办？你可以创建额外的方法，并从 `Add()` 方法中调用它们。但这需要仅仅为了一个方法的使用而创建另一个方法。也许这有点小题大做。局部函数允许你先进行验证，然后将方法的真正目标封装在 `AddWrapper()` 方法内部定义的方法中，如下所示：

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

包含在内的 `Add()` 方法只能从包装它的 `AddWrapper()` 方法中调用。所以，我确信你正在思考的问题是：“这给我带来了什么好处？” 对于这个特定的例子，答案很简单：好处微乎其微（如果有的话）。但是，如果 `AddWrapper()` 需要从多个位置执行 `Add()` 函数呢？现在你应该开始看到局部函数在代码复用方面的好处了，它不会暴露在需要它的范围之外。当我们介绍自定义迭代器方法（[第 8 章](https://doi.org/10.1007/978-1-4842-7869-7_8)）和异步方法（[第 15 章](https://doi.org/10.1007/978-1-4842-7869-7_15)）时，你会看到局部函数带来的更多好处。

> **注意** `AddWrapper()` 局部函数是一个包含嵌套局部函数的局部函数示例。回想一下，在顶级语句中声明的函数会被创建为局部函数。`Add()` 局部函数位于 `AddWrapper()` 局部函数内部。这种能力通常不会在教学示例之外使用，但如果你需要嵌套局部函数，请知道 C# 是支持它的。

C# 9.0 更新了局部函数，允许向局部函数、其参数及其类型参数添加特性，如下例所示（不必担心 `NotNullWhen` 特性，本章后面会介绍）：

```csharp
#nullable enable
private static void Process(string?[] lines, string mark)
{
    foreach (var line in lines)
    {
        if (IsValid(line))
        {
            // 处理逻辑...
        }
    }

    bool IsValid([NotNullWhen(true)] string? line)
    {
        return !string.IsNullOrEmpty(line) && line.Length >= mark.Length;
    }
}
```

###### 理解静态局部函数（C# 8.0 新增）



##### C# 8 中对局部函数的改进

C# 8 中对局部函数的一项改进是能够将局部函数声明为 `static`。在前面的示例中，局部函数 `Add()` 直接引用了主函数中的变量。这可能会导致意外的副作用，因为局部函数可以改变这些变量的值。

为了演示这一点，创建一个名为 `AddWrapperWithSideEffect()` 的新方法，如下所示：

```csharp
static int AddWrapperWithSideEffect(int x, int y)
{
    //Do some validation here
    return Add();

    int Add()
    {
        x += 1;
        return x + y;
    }
}
```

当然，这个示例非常简单，在实际代码中可能不会发生。为了防止这种类型的错误，可以在局部函数上添加 `static` 修饰符。这会阻止局部函数直接访问父方法的变量，并导致编译器异常 CS8421：“静态局部函数不能包含对‘<variable name>’的引用。”

改进后的方法如下所示：

```csharp
static int AddWrapperWithStatic(int x, int y)
{
    //Do some validation here
    return Add(x, y);

    static int Add(int x, int y)
    {
        return x + y;
    }
}
```

##### 理解方法参数

方法参数用于将数据传递到方法调用中。在接下来的几个小节中，你将了解方法（及其调用者）如何处理参数的详细信息。

###### 理解方法参数修饰符

参数传递给函数的默认方式是**按值传递**。简单来说，如果你没有使用参数修饰符标记参数，则会向函数传递数据的副本。正如本章后面所述，具体**复制什么**取决于参数是值类型还是引用类型。

虽然 C# 中方法的定义相当直接，但你可以使用几种方法来控制参数如何传递给方法，如表 4-2 所示。

**表 4-2. C# 参数修饰符**

| 参数修饰符 | 含义 |
| --- | --- |
| (无) | 如果值类型参数没有使用修饰符标记，则假定为按值传递，这意味着被调用的方法接收原始数据的副本。没有修饰符的引用类型按引用传递。 |
| `out` | 输出参数必须由被调用的方法赋值，因此按引用传递。如果被调用的方法未能赋值输出参数，则会发出编译器错误。 |
| `ref` | 值最初由调用者赋值，并且可以由被调用的方法可选地修改（因为数据也是按引用传递的）。如果被调用的方法未能赋值 `ref` 参数，则不会生成编译器错误。 |
| `in` | C# 7.2 中新增，`in` 修饰符表示被调用的方法将 `ref` 参数视为只读。 |
| `params` | 此参数修饰符允许你发送可变数量的参数作为单个逻辑参数。一个方法只能有一个 `params` 修饰符，并且它必须是方法的最后一个参数。你可能不需要经常使用 `params` 修饰符；但请注意，基类库中的许多方法确实使用了这个 C# 语言特性。 |

为了说明这些关键字的用法，创建一个名为 `FunWithMethods` 的新控制台应用程序项目。现在，让我们逐一了解每个关键字的作用。

###### 理解默认的参数传递行为

当参数没有修饰符时，值类型的行为是按值传递参数，引用类型的行为是按引用传递参数。

> **注意**：值类型和引用类型将在本章后面介绍。

####### 值类型的默认行为

值类型参数传递给函数的默认方式是**按值传递**。简单来说，如果你没有使用修饰符标记参数，则会向函数传递数据的副本。在 `Program.cs` 文件中添加以下方法，该方法对两个按值传递的数值数据类型进行操作：

```csharp
// Value type arguments are passed by value by default.
static int Add(int x, int y)
{
    int ans = x + y;
```



```csharp
// 调用者不会看到这些更改
// 因为你正在修改的是
// 原始数据的副本。
x = 10000;
y = 88888;
return ans;
```

###### 第 4 章 ■ C# 核心编程结构（第二部分）

数值数据属于*值类型*。因此，如果在成员作用域内更改参数的值，调用者对此毫不知情，因为你更改的是调用者原始数据*副本*上的值。

```csharp
Console.WriteLine("***** Fun with Methods *****\n");

// 按值传递两个变量。
int x = 9, y = 10;
Console.WriteLine("调用前: X: {0}, Y: {1}", x, y);
Console.WriteLine("答案是: {0}", Add(x, y));
Console.WriteLine("调用后: X: {0}, Y: {1}", x, y);
Console.ReadLine();
```

正如你所期望的，`x` 和 `y` 的值在调用 `Add()` 前后保持不变，如下输出所示，因为数据点是按值传递的。因此，调用者看不到 `Add()` 方法内对这些参数所做的任何更改，因为 `Add()` 方法操作的是数据的副本。

```
***** Fun with Methods *****
调用前: X: 9, Y: 10
答案是: 19
调用后: X: 9, Y: 10
```

####### 引用类型的默认行为

引用类型参数传入函数的默认方式是*其属性按引用传递，但其本身按值传递*。这将在本章后面讨论值类型和引用类型之后详细说明。

> **注意：** 尽管 `string` 数据类型在技术上是引用类型，但正如第 [3](https://doi.org/10.1007/978-1-4842-7869-7_3) 章所讨论的，它是一个特例。当 `string` 参数没有修饰符时，它是*按值*传递的。

####### 使用 `out` 修饰符（7.0 更新）

接下来，你将用到*输出参数*。定义为接受输出参数（通过 `out` 关键字）的方法有义务在退出方法作用域之前为其分配一个适当的值（如果未能做到，你将收到编译器错误）。

为了说明这一点，以下是 `Add()` 方法的另一个版本，它使用 C# `out` 修饰符返回两个整数的和（注意此方法的物理返回值现在是 `void`）：

```csharp
// 输出参数必须由被调用的方法赋值。
static void AddUsingOutParam(int x, int y, out int ans)
{
    ans = x + y;
}
```

调用带有输出参数的方法也需要使用 `out` 修饰符。但是，作为输出变量传递的局部变量在作为输出参数传入之前不需要赋值（如果你这样做了，原始值将在调用后丢失）。编译器允许你传入看似未赋值的数据，原因是被调用的方法*必须*进行赋值。要调用更新后的 `Add` 方法，请创建一个 `int` 类型的变量，并在调用中使用 `out` 修饰符，如下所示：

```csharp
int ans;
AddUsingOutParam(90, 90, out ans);
```

从 C# 7.0 开始，`out` 参数在使用前无需声明。换句话说，它们可以在方法调用内部声明，如下所示：

```csharp
AddUsingOutParam(90, 90, out int ans);
```

以下代码是调用带有内联声明的 `out` 参数的方法的示例：

```csharp
Console.WriteLine("***** Fun with Methods *****");

// 无需为用作输出参数的局部变量分配初始值，
// 前提是第一次使用它们时是作为输出参数。
// C# 7 允许在方法调用中声明 out 参数
AddUsingOutParam(90, 90, out int ans);
Console.WriteLine("90 + 90 = {0}", ans);
Console.ReadLine();
```

前面的示例本质上是说明性的；你实际上没有理由使用输出参数来返回求和结果。然而，C# `out` 修饰符确实有一个有用的目的：它允许调用者从单个方法调用中获取多个输出。

```csharp
// 返回多个输出参数。
static void FillTheseValues(out int a, out string b, out bool c)
{
    a = 9;
    b = "Enjoy your string.";
    c = true;
}
```



调用方将能够调用 `FillTheseValues()` 方法。请记住，在调用方法以及实现方法时，都必须使用 `out` 修饰符。

```
Console.WriteLine("***** Fun with Methods *****");
FillTheseValues(out int i, out string str, out bool b);
Console.WriteLine("Int is: {0}", i);
Console.WriteLine("String is: {0}", str);
Console.WriteLine("Boolean is: {0}", b);
Console.ReadLine();
```

**注意：** C# 7 还引入了元组，这是从方法调用中返回多个值的另一种方式。你将在本章后面部分了解更多相关内容。

请始终记住，定义输出参数的方法必须在退出方法作用域之前为参数分配一个有效值。因此，以下代码将导致编译器错误，因为输出参数未在方法作用域内赋值：

```
static void ThisWontCompile(out int a)
{
    Console.WriteLine("Error! Forgot to assign output arg!");
}
```

##### 丢弃输出参数（C# 7.0 新特性）

如果你不关心某个 `out` 参数的值，可以使用弃元作为占位符。弃元是临时性的虚拟变量，故意不被使用。它们未被赋值，没有值，甚至可能不分配任何内存。这可以带来性能上的好处，同时也能让代码更具可读性。弃元可用于 `out` 参数、元组（本章后面部分）、模式匹配（第 6 章和第 8 章），甚至可以作为独立变量使用。

例如，如果你只想获取前面示例中 `int` 的值，而不关心另外两个参数，可以编写以下代码：

```
// 这仅获取 a 的值，并忽略其他两个参数
FillTheseValues(out int a, out _, out _);
```

请注意，被调用的方法仍然会为所有三个参数设置值；只是在方法调用返回时，最后两个参数被*丢弃*了。

##### 构造函数和初始化器中的 out 修饰符（C# 7.3 新特性）

C# 7.3 扩展了允许使用 `out` 参数的位置。除了方法之外，构造函数、字段和属性初始化器以及查询子句中的参数都可以使用 `out` 修饰符进行修饰。本书后面将介绍这些示例。

##### 使用 ref 修饰符

现在考虑 C# `ref` 参数修饰符的使用。当你希望方法能够操作（并且通常改变）调用方作用域中声明的各种数据点的值（例如排序或交换例程）时，引用参数是必需的。请注意输出参数和引用参数之间的区别：

- 输出参数在传递给方法之前不需要初始化。原因在于方法必须在退出前为输出参数赋值。
- 引用参数在传递给方法之前必须初始化。原因在于你传递的是对现有变量的引用。如果你没有为其赋初始值，那就相当于操作一个未赋值的局部变量。

让我们通过一个交换两个字符串变量的方法来检查 `ref` 关键字的使用（当然，这里可以使用任何两种数据类型，包括 `int`、`bool`、`float` 等）。

```
// 引用参数。
public static void SwapStrings(ref string s1, ref string s2)
{
    string tempStr = s1;
    s1 = s2;
    s2 = tempStr;
}
```

该方法可以按如下方式调用：

```
Console.WriteLine("***** Fun with Methods *****");
string str1 = "Flip";
string str2 = "Flop";
Console.WriteLine("Before: {0}, {1} ", str1, str2);
SwapStrings(ref str1, ref str2);
Console.WriteLine("After: {0}, {1} ", str1, str2);
Console.ReadLine();
```



此处，调用方已为局部字符串数据（`str1` 和 `str2`）赋予了初始值。调用 `SwapStrings()` 返回后，`str1` 现在包含值 `"Flop"`，而 `str2` 报告值为 `"Flip"`。

之前：`Flip`、`Flop`

之后：`Flop`、`Flip`

##### 使用 `in` 修饰符（7.2 新增）

`in` 修饰符通过引用传递值（适用于值类型和引用类型），并阻止被调用方法修改这些值。这既在代码中明确表达了设计意图，也可能减少内存压力。当值类型按值传递时，它们会被被调用方法（在内部）复制。如果对象很大（例如大型结构体），为本地使用而进行复制所产生的额外开销可能非常显著。此外，即使引用类型在传递时未使用修饰符，它们也可能被被调用方法修改。这两个问题都可以通过使用 `in` 修饰符来解决。

回顾之前的 `Add()` 方法，其中有两行代码修改了参数，但并未影响调用方的值。这些值不受影响，是因为 `Add()` 方法复制了变量 `x` 和 `y` 以供本地使用。虽然调用方没有任何不良副作用，但如果 `Add()` 方法被修改为以下代码会怎样呢？

```
static int Add2(int x,int y)
{
    x = 10000;
    y = 88888;
    int ans = x + y;
    return ans;
}
```

运行此代码将返回 `98888`，无论传入方法的数字是什么。这显然是个问题。要修正此问题，请将方法更新为以下内容：

```
static int AddReadOnly(in int x,in int y)
{
    //错误 CS8331：无法分配给变量 'in int'，因为它是只读变量
    //x = 10000;
    //y = 88888;
    int ans = x + y;
    return ans;
}
```

当代码尝试更改参数的值时，编译器会引发 `CS8331` 错误，指示由于 `in` 修饰符，这些值无法被修改。

##### 使用 `params` 修饰符

C# 支持使用 `params` 关键字来使用*参数数组*。`params` 关键字允许您将数量可变的、类型相同的参数（或通过继承相关的类）作为*单个逻辑参数*传递给方法。此外，如果调用方发送的是强类型数组或逗号分隔的项列表，则标记有 `params` 关键字的参数也可以被处理。是的，这可能会令人困惑！为了澄清这一点，假设您想创建一个函数，允许调用方传入任意数量的参数并返回计算出的平均值。

如果您将此方法原型设计为接受一个 double 数组，这将迫使调用方先定义数组，然后填充数组，最后将其传递给方法。但是，如果您将 `CalculateAverage()` 定义为接受 `double[]` 数据类型的 `params`，那么调用方只需传递一个逗号分隔的 double 列表即可。这个 double 列表将在幕后被打包成一个 double 数组。

```
// 返回“若干”double 值的平均值。
static double CalculateAverage(params double[] values)
{
    Console.WriteLine("你向我发送了 {0} 个 double 值。", values.Length);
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

此方法被定义为接受一个 double 类型的参数数组。这个方法实际上是在说：“向我发送任意数量的 double 值（包括零个），我将计算平均值。” 鉴于此，您可以通过以下任何一种方式调用 `CalculateAverage()`：

```
Console.WriteLine("***** 方法乐趣多 *****");

// 传入逗号分隔的 double 列表...
double average;
average = CalculateAverage(4.0, 3.2, 5.7, 64.22, 87.2);
Console.WriteLine("数据的平均值为：{0}", average);

// ...或者传入一个 double 数组。
double[] data = { 4.0, 3.2, 5.7 };
average = CalculateAverage(data);
Console.WriteLine("数据的平均值为：{0}", average);

// 0 个数的平均值是 0！
Console.WriteLine("数据的平均值为：{0}", CalculateAverage());
Console.ReadLine();
```



如果你在`CalculateAverage()`的定义中没有使用`params`修饰符，那么该方法的第一次调用将导致编译器错误，因为编译器会寻找一个接受五个`double`参数的`CalculateAverage()`版本。

■ **注意**：为避免歧义，C#要求一个方法只能支持一个`params`参数，并且该参数必须是参数列表中的最后一个参数。

正如你可能猜到的，这种技术仅仅是为调用者提供便利，因为数组是由.NET Core 运行时在必要时创建的。当数组进入被调用方法的作用域时，你可以将其视为一个功能完整的.NET Core 数组，它包含`System.Array`基类库类型的所有功能。请考虑以下输出：

```
You sent me 5 doubles.
Average of data is: 32.864
You sent me 3 doubles.
Average of data is: 4.3
You sent me 0 doubles.
Average of data is: 0
```

##### 定义可选参数

C#允许你创建可以接受*可选参数*的方法。这种技术允许调用者调用单个方法时，省略那些被认为不必要的参数，前提是调用者接受指定的默认值。

为了说明可选参数的使用，假设你有一个名为`EnterLogData()`的方法，它定义了一个可选参数。

```csharp
static void EnterLogData(string message, string owner = "Programmer")
{
    Console.WriteLine("Error: {0}", message);
    Console.WriteLine("Owner of Error: {0}", owner);
}
```

在这里，最后一个`string`参数通过参数定义中的赋值被赋予了默认值`"Programmer"`。因此，你可以通过两种方式调用`EnterLogData()`。

```csharp
Console.WriteLine("***** Fun with Methods *****");
...
EnterLogData("Oh no! Grid can't find data");
EnterLogData("Oh no! I can't find the payroll data", "CFO");
Console.ReadLine();
```

由于第一次调用`EnterLogData()`没有指定第二个`string`参数，你会发现程序员是导致网格数据丢失的责任人，而 CFO 则弄丢了工资数据（由第二次方法调用中的第二个参数指定）。

需要注意的一个重要事项是，赋给可选参数的值必须在编译时已知，不能在运行时解析（如果尝试这样做，你将收到编译时错误！）。为了说明这一点，假设你想用以下额外的可选参数更新`EnterLogData()`：

```csharp
// 错误！可选参数的默认值必须在编译时已知！
static void EnterLogData(string message, string owner = "Programmer", DateTime timeStamp = DateTime.Now)
{
    Console.WriteLine("Error: {0}", message);
    Console.WriteLine("Owner of Error: {0}", owner);
    Console.WriteLine("Time of Error: {0}", timeStamp);
}
```

这段代码无法编译，因为`DateTime`类的`Now`属性的值是在运行时解析的，而不是编译时。

■ **注意**：为避免歧义，可选参数必须始终放在方法签名的*末尾*。将可选参数放在非可选参数之前是编译器错误。

##### 使用命名参数（更新于 7.2）

C#中的另一个语言特性是对*命名参数*的支持。命名参数允许你以任意顺序指定参数值来调用方法。因此，你可以选择使用冒号运算符按名称指定每个参数，而不是仅按位置传递参数（在大多数情况下你会这样做）。为了说明命名参数的使用，假设你已将以下方法添加到`Program.cs`文件中：

```csharp
static void DisplayFancyMessage(ConsoleColor textColor,
    ConsoleColor backgroundColor, string message)
{
    // 存储旧颜色，以便在打印消息后恢复。
    ConsoleColor oldTextColor = Console.ForegroundColor;
    ConsoleColor oldbackgroundColor = Console.BackgroundColor;
    // 设置新颜色并打印消息。
    Console.ForegroundColor = textColor;
    Console.BackgroundColor = backgroundColor;
```



`Console.WriteLine(message);`

###### 第 4 章：C# 核心编程结构（第二部分）

```csharp
// 恢复之前的颜色。
Console.ForegroundColor = oldTextColor;
Console.BackgroundColor = oldbackgroundColor;
```

现在，按照 `DisplayFancyMessage()` 的编写方式，调用者需要先传入两个 `ConsoleColor` 变量，再传入一个字符串类型来调用该方法。然而，使用命名参数后，以下调用方式是完全合法的：

```csharp
Console.WriteLine("***** 趣味方法 *****");

DisplayFancyMessage(message: "哇！确实很花哨！",
                    textColor: ConsoleColor.DarkRed,
                    backgroundColor: ConsoleColor.White);

DisplayFancyMessage(backgroundColor: ConsoleColor.Green,
                    message: "测试中...",
                    textColor: ConsoleColor.DarkBlue);

Console.ReadLine();
```

C# 7.2 对命名参数的使用规则进行了小幅更新。在 7.2 之前，如果你开始使用位置参数调用方法，必须将它们列在任何命名参数之前。从 C# 7.2 及更高版本开始，只要参数处于正确的位置，命名参数和未命名参数可以混合使用。

> **注意：** 尽管在 C# 7.2 及更高版本中你可以混合搭配命名参数和位置参数，但这并非一个好主意。能做并不意味着应该做！

以下代码是一个示例：

```csharp
// 这是可以的，因为位置参数列在命名参数之前。
DisplayFancyMessage(ConsoleColor.Blue,
                    message: "测试中...",
                    backgroundColor: ConsoleColor.White);

// 这是可以的，所有参数顺序正确
DisplayFancyMessage(textColor: ConsoleColor.White, backgroundColor: ConsoleColor.Blue,
                    "测试中...");

// 这是错误的，因为位置参数列在命名参数之后。
DisplayFancyMessage(message: "测试中...",
                    backgroundColor: ConsoleColor.White,
                    ConsoleColor.Blue);
```

抛开这个限制不谈，你可能仍然想知道什么时候会用到这个语言特性。毕竟，如果需要向方法指定三个参数，何必费心去调换它们的位置呢？实际上，如果你有一个定义了可选参数的方法，这个特性会很有用。假设 `DisplayFancyMessage()` 已被重写，现在支持可选参数，并且你已经分配了合适的默认值。

```csharp
static void DisplayFancyMessage(ConsoleColor textColor = ConsoleColor.Blue,
                                ConsoleColor backgroundColor = ConsoleColor.White,
                                string message = "测试消息")
{
    ...
}
```

鉴于每个参数都有默认值，命名参数允许调用者只指定那些他们不想使用默认值的参数。因此，如果调用者希望显示蓝色文本、白色背景的 "Hello!"，他们只需指定以下内容：`DisplayFancyMessage(message: "Hello!");`

或者，如果调用者希望看到 "测试消息" 以蓝色文本、绿色背景打印出来，他们可以这样调用：`DisplayFancyMessage(backgroundColor: ConsoleColor.Green);`

如你所见，可选参数和命名参数往往相辅相成。在结束对 C# 方法构建的探讨之前，我需要讨论一下*方法重载*这个主题。

##### 理解方法重载

与其他现代面向对象语言一样，C# 允许方法被*重载*。简单来说，当你定义一组名称相同但参数数量（或类型）不同的方法时，该方法就被称为*重载*。

要理解重载为何如此有用，不妨设想一下作为老式 Visual Basic 6.0（VB6）开发者的生活。假设你正在使用 VB6 构建一组方法，这些方法返回各种传入数据类型（`整数`、`双精度浮点数`等）的总和。由于 VB6 不支持方法重载，你需要定义一组本质上做相同事情（返回参数总和）的独特方法。

```vb
' VB6 代码示例。
Public Function AddInts(ByVal x As Integer, ByVal y As Integer) As Integer
    AddInts = x + y
End Function
```



`Public Function AddDoubles(ByVal x As Double, ByVal y As Double) As Double`

`AddDoubles = x + y`

`End Function`

`Public Function AddLongs(ByVal x As Long, ByVal y As Long) As Long`

`AddLongs = x + y`

`End Function`

像这样的代码不仅难以维护，而且调用者还必须痛苦地记住每个方法的名称。使用重载，你可以让调用者调用一个名为 `Add()` 的单一方法。

再次强调，关键在于确保每个版本的方法都有一组不同的参数（仅返回类型不同的方法不足以区分）。

###### 第 4 章 ■ 核心 C# 编程构造，第 2 部分

**注意** 正如第 [10](https://doi.org/10.1007/978-1-4842-7869-7_10) 章将要解释的那样，可以构建泛型方法，将重载的概念提升到新的高度。使用泛型，你可以为方法实现定义*类型占位符*，这些占位符在你调用相关成员时被指定。

为了亲身体验这一点，创建一个名为 `FunWithMethodOverloading` 的新控制台应用程序项目。添加一个名为 `AddOperations.cs` 的新类，并将代码更新为以下内容：

```csharp
namespace FunWithMethodOverloading;

// C# 代码。
// 重载的 Add() 方法。
public static class AddOperations
{
    // 重载的 Add() 方法。
    public static int Add(int x, int y)
    {
        return x + y;
    }

    public static double Add(double x, double y)
    {
        return x + y;
    }

    public static long Add(long x, long y)
    {
        return x + y;
    }
}
```

将 `Program.cs` 文件中的代码替换为以下内容：

```csharp
using static FunWithMethodOverloading.AddOperations;

Console.WriteLine("***** 方法重载乐趣多 *****\n");

// 调用 Add() 的 int 版本
Console.WriteLine(Add(10, 10));

// 调用 Add() 的 long 版本（使用新的数字分隔符）
Console.WriteLine(Add(900_000_000_000, 900_000_000_000));

// 调用 Add() 的 double 版本
Console.WriteLine(Add(4.3, 4.4));

Console.ReadLine();
```

**注意** `using static` 语句将在第 [5](https://doi.org/10.1007/978-1-4842-7869-7_5) 章中介绍。目前，可以将其视为使用 `FunWithMethodOverloading` 命名空间中名为 `AddOperations` 的静态类中方法的快捷方式。

![](img/index-201_1.jpg)

![](img/index-201_2.jpg)

###### 第 4 章 ■ 核心 C# 编程构造，第 2 部分

顶级语句调用了 `Add` 方法的三个不同版本，每个版本使用了不同的数据类型。

Visual Studio 和 Visual Studio Code 在调用重载方法时都会提供帮助。当你输入一个重载方法的名称（例如你的老朋友 `Console.WriteLine()`）时，IntelliSense 会列出该方法的每个版本。请注意，你可以使用向上和向下箭头键循环浏览重载方法的每个版本，如图 [4-1](https://doi.org/10.1007/978-1-4842-7869-7_4#p201)（Visual Studio）和图 [4-2](https://doi.org/10.1007/978-1-4842-7869-7_4#p201)（Visual Studio Code）所示。

**图 4-1.** 重载方法的 Visual Studio IntelliSense

**图 4-2.** 重载方法的 Visual Studio Code IntelliSense

如果你的重载方法包含可选参数，那么编译器将根据命名参数和/或位置参数，选择与调用代码最匹配的方法。添加以下方法：

```csharp
static int Add(int x, int y, int z = 0)
{
    return x + (y * z);
}
```

如果调用者没有传入可选参数，编译器将匹配第一个签名（没有可选参数的那个）。虽然方法定位有一套规则，但通常不建议创建仅在可选参数上有所不同的方法。

最后，当使用多个修饰符时，`in`、`ref` 和 `out` 不被视为方法重载签名的一部分。换句话说，以下重载将引发编译器错误：

```csharp
static int Add(ref int x) { /* */ }
static int Add(out int x) { /* */ }
```

然而，如果只有一个方法使用了 `in`、`ref` 或 `out`，编译器可以区分这些签名。因此，这是允许的：

```csharp
static int Add(ref int x) { /* */ }
static int Add(int x) { /* */ }
```



##### C# 核心编程结构，第二部分

至此，我们初步探讨了如何使用 C# 语法构建方法。接下来，让我们看看如何构建和操作枚举与结构体。

###### 检查参数是否为空（C# 10.0 更新）

如果方法参数可为 null（例如，像 `string` 这样的引用类型），并且方法体需要用到该参数，那么在使用它之前检查该参数是否为空是一种良好的编程实践。如果参数为空，方法应抛出 `ArgumentNullException`。请看下面更新后的 `EnterLogData()` 方法，它正是这样做的（更改部分以粗体显示）：

```csharp
static void EnterLogData(string message, string owner = "Programmer")
{
    if (message == null)
    {
        throw new ArgumentNullException(message);
    }
    Console.WriteLine("Error: {0}", message);
    Console.WriteLine("Owner of Error: {0}", owner);
}
```

从 C# 10 开始，`ArgumentNullException` 提供了一个扩展方法，可以用一行代码完成此操作：

```csharp
static void EnterLogData(string message, string owner = "Programmer")
{
    ArgumentNullException.ThrowIfNull(message);
    Console.WriteLine("Error: {0}", message);
    Console.WriteLine("Owner of Error: {0}", owner);
}
```

> **注意：** 异常将在第 [7](https://doi.org/10.1007/978-1-4842-7869-7_7) 章中介绍，扩展方法将在第 [11](https://doi.org/10.1007/978-1-4842-7869-7_11) 章中介绍。

启用可为空引用类型（本章后面会介绍）有助于确保必需的引用类型不为空。

##### 理解 `enum` 类型

回顾第 [1](https://doi.org/10.1007/978-1-4842-7869-7_1) 章，.NET Core 类型系统由类、结构体、枚举、接口和委托组成。为了开始探索这些类型，让我们通过一个名为 `FunWithEnums` 的新控制台应用程序项目来了解*枚举*（或简称为 `enum`）的作用。

> **注意：** 不要将术语 *enum* 与 *enumerator* 混淆；它们是完全不同的概念。`enum` 是一种由名称-值对组成的自定义数据类型。而 enumerator 是实现了名为 `IEnumerable` 的 .NET Core 接口的类或结构体。通常，该接口在集合类以及 `System.Array` 类上实现。正如你将在第 [8](https://doi.org/10.1007/978-1-4842-7869-7_8) 章中看到的，支持 `IEnumerable` 的对象可以在 `foreach` 循环中使用。

在构建系统时，创建一组映射到已知数值的符号名称通常很方便。例如，如果你正在创建一个薪资系统，你可能希望使用诸如 `VicePresident`、`Manager`、`Contractor` 和 `Grunt` 这样的常量来引用员工类型。正是出于这个原因，C# 支持自定义枚举的概念。例如，下面是一个名为 `EmpTypeEnum` 的枚举（你可以将其定义在与顶级语句相同的文件中，只要放在文件末尾即可）：

```csharp
Console.WriteLine("**** Fun with Enums *****\n");
Console.ReadLine();

//局部函数放在这里：

// 一个自定义枚举。
enum EmpTypeEnum
{
    Manager,        // = 0
    Grunt,          // = 1
    Contractor,     // = 2
    VicePresident   // = 3
}
```

> **注意：** 按照惯例，`enum` 类型通常以 `Enum` 作为后缀。这不是必需的，但可以使代码更具可读性。

`EmpTypeEnum` 枚举定义了四个命名常量，对应离散的数值。默认情况下，第一个元素被设置为值零 (0)，随后按 n+1 递增。你可以根据需要自由更改初始值。例如，如果合理地将 `EmpTypeEnum` 的成员编号为 102 到 105，你可以这样做：

```csharp
// 从 102 开始。
enum EmpTypeEnum
{
    Manager = 102,
    Grunt,          // = 103
    Contractor,     // = 104
    VicePresident   // = 105
}
```

枚举不一定需要遵循顺序排列，也不需要有唯一的值。如果（出于某种原因）像下面这样建立你的 `EmpTypeEnum` 是合理的，编译器仍然会欣然接受：

```csharp
// 枚举的元素不必是连续的！
enum EmpTypeEnum
```


