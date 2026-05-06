# 高级 C#语言特性

##### 使用指针类型

现在进入本章的最后一个主题，这可能是大多数.NET 项目中最不常用的 C#特性。

> **注意** 在接下来的示例中，我假设你具备 C++指针操作的相关背景。如果不具备，可以完全跳过此主题。对大多数 C#应用程序而言，使用指针并不是常见任务。

在第 4 章中，你了解到.NET 平台定义了两种主要的数据类别：值类型和引用类型。但事实上，还有第三种类别：*指针类型*。要使用指针类型，你需要使用特定的运算符和关键字，这些工具允许你绕过.NET 运行时的内存管理方案，自行掌控内存（参见表 11-2）。

***表 11-2.** 指针相关的 C#运算符和关键字*

| 运算符/关键字 | 含义 |
| --- | --- |
| `*` | 此运算符用于创建指针变量（即表示内存中直接位置的变量）。与 C++一样，此运算符也用于指针间接引用。 |
| `&` | 此运算符用于获取变量在内存中的地址。 |
| `->` | 此运算符用于访问由指针表示的类型的字段（C#点运算符的不安全版本）。 |
| `[]` | 此运算符（在不安全上下文中）允许你索引指针变量指向的槽位（如果你是 C++程序员，你会记得指针变量与`[]`运算符之间的相互作用）。 |
| `++`, `--` | 在不安全上下文中，递增和递减运算符可应用于指针类型。 |
| `+`, `-` | 在不安全上下文中，加法和减法运算符可应用于指针类型。 |
| `==`, `!=`, `<`, `>`, `<=`, `=>` | 在不安全上下文中，比较和相等运算符可应用于指针类型。 |
| `stackalloc` | 在不安全上下文中，`stackalloc`关键字可用于直接在栈上分配 C#数组。 |
| `fixed` | 在不安全上下文中，`fixed`关键字可用于临时固定变量，以便找到其地址。 |

在深入细节之前，让我再次指出，你*几乎永远*不需要使用指针类型。尽管 C#允许你下降到指针操作层面，但请理解.NET 运行时完全不知道你的意图。因此，如果你错误地管理了指针，你需要自行承担后果。鉴于这些警告，究竟何时需要使用指针类型？有两种常见情况：

- 你希望通过直接操作.NET 5 运行时管理之外的内存来优化应用程序的特定部分。
- 你正在调用基于 C 的`.dll`或 COM 服务器的方法，这些方法要求指针类型作为参数。即使在这种情况下，你通常也可以绕过指针类型，转而使用`System.IntPtr`类型和`System.Runtime.InteropServices.Marshal`类型的成员。

当你决定使用这个 C#语言特性时，你需要通过启用项目对“不安全代码”的支持来告知 C#编译器你的意图。创建一个名为`UnsafeCode`的新控制台应用程序项目，并通过在`UnsafeCode.csproj`文件中添加以下内容来设置项目支持不安全代码：

```xml
<PropertyGroup>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
```

Visual Studio 2022 提供了设置此属性的图形界面。访问项目的属性页，导航到“生成”选项卡，然后选中“允许不安全代码”复选框。参见图 11-1。

***图 11-1.** 使用 Visual Studio 2022 启用不安全代码*



要选择设置的生成配置，请将鼠标悬停在复选框或“不安全代码”标签左侧，此时会出现一个齿轮图标。点击齿轮即可选择该设置的应用位置。见图 11-2.

![](img/index-510_1.jpg)

## 第 11 章 ■ 高级 C# 语言特性

**图 11-2.** 指定不安全代码设置的配置

### `unsafe` 关键字

当你想在 C# 中使用指针时，必须使用 `unsafe` 关键字明确声明一个“不安全代码”块（任何未使用 `unsafe` 关键字标记的代码都会自动被视为“安全”代码）。

例如，以下 `Program.cs` 文件在安全的顶级语句中声明了一个不安全代码的作用域：

```
using UnsafeCode;

Console.WriteLine("***** 调用包含不安全代码的方法 *****");

unsafe
{
    // 在此处使用指针类型！
}

// 不能在此处使用指针！
```

除了在方法内部声明不安全代码的作用域外，你还可以构建“不安全”的结构、类、类型成员和参数。以下是一些可供参考的示例（无需在当前项目中定义 `Node` 或 `Node2` 类型）：

```
// 整个结构是“不安全的”，
// 只能在 unsafe 上下文中使用。
unsafe struct Node
{
    public int Value;
    public Node* Left;
    public Node* Right;
}

// 这个结构是安全的，但 Node2* 成员不安全。
// 从技术上讲，你可以在 unsafe 上下文之外访问 "Value"，
// 但不能访问 "Left" 和 "Right"。
public struct Node2
{
    public int Value;

    // 这些只能在 unsafe 上下文中访问！
    public unsafe Node2* Left;
    public unsafe Node2* Right;
}
```

方法（静态或实例级别）也可以标记为 `unsafe`。例如，假设你知道某个静态方法会使用指针逻辑。为了确保该方法只能在 unsafe 上下文中被调用，你可以按如下方式定义该方法：

```
static unsafe void SquareIntPointer(int* myIntPointer)
{
    // 仅作测试，对值进行平方运算。
    *myIntPointer *= *myIntPointer;
}
```

这种方法的配置要求调用者按如下方式调用 `SquareIntPointer()`：

```
unsafe
{
    int myInt = 10;

    // 没问题，因为我们在 unsafe 上下文中。
    SquareIntPointer(&myInt);
    Console.WriteLine("myInt: {0}", myInt);
}

int myInt2 = 5;

// 编译器错误！必须在 unsafe 上下文中！
SquareIntPointer(&myInt2);
Console.WriteLine("myInt: {0}", myInt2);
```

如果你不想强制调用者将调用包裹在 `unsafe` 上下文中，你可以将所有顶级语句包裹在一个 `unsafe` 块中。如果你使用 `Main()` 方法作为入口点，可以用 `unsafe` 关键字更新 `Main()`。在这种情况下，以下代码将编译通过：

```
static unsafe void Main(string[] args)
{
    int myInt2 = 5;
    SquareIntPointer(&myInt2);
    Console.WriteLine("myInt: {0}", myInt2);
}
```

如果你运行此版本的代码，将看到以下输出：

```
myInt: 25
```

> **注意** 需要强调的是，选择“不安全”一词是有原因的。直接访问堆栈和使用指针可能会给应用程序及其运行的机器带来意外问题。如果你必须使用不安全代码，请格外谨慎。

### 使用 `*` 和 `&` 运算符

在建立了 unsafe 上下文之后，你就可以使用 `*` 运算符构建指向数据类型的指针，并使用 `&` 运算符获取被指向内容的地址。与 C 或 C++ 不同，在 C# 中，`*` 运算符仅应用于基础类型，而不是作为每个指针变量名的前缀。例如，考虑以下代码，它展示了声明指向整数变量的指针的正确和错误方式：

```
// 不行！这在 C# 中是不正确的！
int *pi, *pj;

// 正确！这才是 C# 的方式。
int* pi, pj;
```

考虑以下不安全方法：

```
static unsafe void PrintValueAndAddress()
{
    int myInt;

    // 定义一个 int 指针，
    // 并将其赋值为 myInt 的地址。
    int* ptrToMyInt = &myInt;
```

```csharp
// 通过指针间接引用为 myInt 赋值。
*ptrToMyInt = 123;

// 打印一些统计信息。
Console.WriteLine("myInt 的值为 {0}", myInt);
Console.WriteLine("myInt 的地址为 {0:X}", (int)&ptrToMyInt);
```

## 第 11 章 ■ 高级 C# 语言特性

如果你从 unsafe 块中运行此方法，将看到以下输出：

```
**** 打印值和地址 ****
myInt 的值为 123
myInt 的地址为 90F7E698
```

### 一个不安全（及安全）的交换函数

当然，声明指向局部变量的指针仅仅是为了给它们赋值（如上一个示例所示），这并非必要，也不完全实用。为了说明不安全代码的一个更实际的例子，假设你想使用指针算术构建一个交换函数。

```csharp
unsafe static void UnsafeSwap(int* i, int* j)
{
    int temp = *i;
    *i = *j;
    *j = temp;
}
```

非常像 C 语言，你不觉得吗？然而，鉴于你之前的工作，你应该意识到，你可以使用 C# 的 `ref` 关键字编写以下安全的交换算法版本：

```csharp
static void SafeSwap(ref int i, ref int j)
{
    int temp = i;
    i = j;
    j = temp;
}
```

每个方法的功能是相同的，这进一步强化了一个观点：在 C# 中，直接操作指针并非强制任务。以下是使用安全顶级语句并在不安全上下文中调用的逻辑：

```csharp
Console.WriteLine("***** 使用不安全代码调用方法 *****");

// 用于交换的值。
int i = 10, j = 20;

// “安全地”交换值。
Console.WriteLine("\n***** 安全交换 *****");
Console.WriteLine("安全交换前的值：i = {0}, j = {1}", i, j);
SafeSwap(ref i, ref j);
Console.WriteLine("安全交换后的值：i = {0}, j = {1}", i, j);

// “不安全地”交换值。
Console.WriteLine("\n***** 不安全交换 *****");
Console.WriteLine("不安全交换前的值：i = {0}, j = {1}", i, j);
unsafe { UnsafeSwap(&i, &j); }
Console.WriteLine("不安全交换后的值：i = {0}, j = {1}", i, j);
Console.ReadLine();
```

### 通过指针访问字段（`->` 运算符）

现在假设你定义了一个简单的、安全的 `Point` 结构，如下所示：

```csharp
struct Point
{
    public int x;
    public int y;
    public override string ToString() => $"({x}, {y})";
}
```

如果你声明一个指向 `Point` 类型的指针，则需要使用指针字段访问运算符（由 `->` 表示）来访问其公共成员。如表 11-2 所示，这是标准（安全）点运算符（`.`）的不安全版本。实际上，使用指针间接引用运算符（`*`），可以解引用指针以（再次）应用点运算符表示法。请查看这个不安全方法：

```csharp
static unsafe void UsePointerToPoint()
{
    // 通过指针访问成员。
    Point point;
    Point* p = &point;
    p->x = 100;
    p->y = 200;
    Console.WriteLine(p->ToString());

    // 通过指针间接引用访问成员。
    Point point2;
    Point* p2 = &point2;
    (*p2).x = 100;
    (*p2).y = 200;
    Console.WriteLine((*p2).ToString());
}
```

### `stackalloc` 关键字

在不安全上下文中，你可能需要声明一个局部变量，直接从调用堆栈分配内存（因此不受 .NET 垃圾回收的影响）。为此，C# 提供了 `stackalloc` 关键字，它是 C 运行时库中 `_alloca` 函数的 C# 等价物。以下是一个简单示例：

```csharp
static unsafe string UnsafeStackAlloc()
{
    char* p = stackalloc char[52];
    for (int k = 0; k < 52; k++)
    {
        p[k] = (char)(k + 65);
    }
    return new string(p);
}
```

### 通过 `fixed` 关键字固定类型

正如你在前面的示例中所见，在不安全上下文中分配一块内存可以通过 `stackalloc` 关键字实现。由于此操作的本质，一旦分配方法返回，分配的内存就会被清理（因为内存是从堆栈获取的）。然而，假设一个更复杂的例子。在我们研究 `->` 运算符时，你创建了一个名为 `Point` 的值类型。与所有值类型一样，一旦执行作用域终止，分配的内存就会从堆栈中弹出。为了便于讨论，假设 `Point` 被定义为*引用*类型，如下所示：

```csharp
class PointRef // <= 重命名并更改类型。
{
    public int x;
    public int y;
    public override string ToString() => $"({x}, {y})";
}
```

如你所知，如果调用者声明了一个 `Point` 类型的变量，内存将在垃圾回收堆上分配。那么关键问题就变成了：“如果不安全上下文想要与此对象（或堆上的任何对象）交互，会发生什么？” 考虑到垃圾回收可能随时发生，想象一下在堆进行清理的精确时间点访问 `Point` 成员时遇到的问题。理论上，不安全上下文可能正在尝试访问一个不再可访问的成员，或者该成员在经历代际清理后已在堆上重新定位（这显然是一个问题）。

为了在不安全上下文中将引用类型变量锁定在内存中，C# 提供了 `fixed` 关键字。`fixed` 语句设置一个指向托管类型的指针，并在代码执行期间“固定”该变量。没有 `fixed`，指向托管变量的指针将几乎无用，因为垃圾回收可能会不可预测地重新定位这些变量。（实际上，C# 编译器不允许你在 `fixed` 语句之外设置指向托管变量的指针。）

因此，如果你创建了一个 `PointRef` 对象并希望与其成员交互，你必须编写以下代码（否则会收到编译器错误）：

```csharp
unsafe static void UseAndPinPoint()
{
    PointRef pt = new PointRef
    {
        x = 5,
        y = 6
    };

    // 将 pt 固定到位，使其不会被移动或回收。
    fixed (int* p = &pt.x)
    {
        // 在此处使用 int* 变量！
    }
    // pt 现在已解除固定，准备在方法完成后被回收。
    Console.WriteLine("Point 为：{0}", pt);
}
```

简而言之，`fixed` 关键字允许你构建一个语句，将引用变量锁定在内存中，使其地址在该语句（或作用域块）期间保持不变。任何时候你在不安全代码的上下文中与引用类型交互时，都必须固定该引用。

### `sizeof` 关键字

最后一个需要关注的以不安全为中心的 C# 关键字是 `sizeof`。与 C++ 类似，C# 的 `sizeof` 关键字用于获取*内置数据类型*的字节大小，但不能用于自定义类型，除非在不安全上下文中。

例如，以下方法不需要声明为“unsafe”，因为 `sizeof` 关键字的所有参数都是内置类型：

```csharp
static void UseSizeOfOperator()
{
    Console.WriteLine("short 的大小为 {0}。", sizeof(short));
    Console.WriteLine("int 的大小为 {0}。", sizeof(int));
    Console.WriteLine("long 的大小为 {0}。", sizeof(long));
}
```

但是，如果你想获取自定义 `Point` 结构的大小，你需要像这样更新此方法（注意已添加 `unsafe` 关键字）：

```csharp
unsafe static void UseSizeOfOperator()
{
    // ...
    unsafe {
        Console.WriteLine("Point 的大小为 {0}。", sizeof(Point));
    }
}
```

至此，我们结束了对 C# 编程语言一些更高级特性的探讨。为了确保我们在此达成共识，我必须再次说明，你大部分的 .NET 项目可能永远不需要直接使用这些特性（尤其是指针）。尽管如此，正如你将在后续章节中看到的，某些主题在使用 LINQ API 时非常有用，甚至必不可少，最值得注意的是扩展方法和匿名类型。

#### 总结

本章的目的是加深你对 C# 编程语言的理解。首先，你研究了各种高级类型构造技术（索引器方法、重载运算符和自定义转换例程）。接下来，你考察了扩展方法和匿名类型的作用。正如你将在后续章节中详细看到的


##### 排版后的内容

在第[13 章](https://doi.org/10.1007/978-1-4842-7869-7_13)中，这些特性在与以`LINQ`为中心的 API 一起工作时非常有用（尽管如果它们有用，你可以在代码中的任何地方使用它们）。回想一下，匿名方法允许你快速建模类型的“形状”，而扩展方法允许你向类型添加新功能，而无需子类化。

本章剩余部分你研究了一小组不太知名的关键字（`sizeof`、`unsafe`等），并在此过程中学习了如何使用原始指针类型。正如在整个指针类型的研究中所指出的，大多数 C#应用程序永远不需要使用它们。

## 第 12 章

## 委托、事件和

###### Lambda 表达式

到目前为止，在本书中，你开发的大多数应用程序都将各种代码片段作为顶级语句添加到`Program.cs`中，这些语句以某种方式向给定对象发送请求。然而，许多应用程序要求对象能够使用回调机制与创建它的实体进行*反向*通信。虽然回调机制可以在任何应用程序中使用，但它们对于图形用户界面尤其关键，因为控件（例如按钮）需要在正确的情况下（当按钮被点击时，当鼠标进入按钮表面时等）调用外部方法。

在.NET 平台上，*委托*类型是在应用程序中定义和响应回调的首选方式。本质上，.NET 委托类型是一个类型安全的对象，它“指向”一个方法或一组可以在以后调用的方法。然而，与传统的 C++函数指针不同，委托是内置支持多播的类。

■ **注意** 在早期版本的.NET 中，委托使用`BeginInvoke()`/`EndInvoke()`公开了异步方法调用。虽然编译器仍然会生成这些方法，但它们在.NET 中不受支持。这是因为委托使用的`IAsyncResult()`/`BeginInvoke()`模式已被基于任务的异步模式所取代。有关异步执行的更多信息，请参见第[15 章](https://doi.org/10.1007/978-1-4842-7869-7_15)。

在本章中，你将学习如何创建和操作委托类型，然后你将研究 C#的`event`关键字，它简化了使用委托类型的过程。在此过程中，你还将研究 C#的几个以委托和事件为中心的语言特性，包括匿名方法和方法组转换。

我通过研究*lambda 表达式*来结束本章。使用 C# lambda 运算符（`=>`），你可以在需要强类型委托的任何地方指定一个代码语句块（以及要传递给这些代码语句的参数）。正如你将看到的，lambda 表达式不过是一个伪装起来的匿名方法，并提供了一种使用委托的简化方法。此外，同样的操作（从.NET Framework 4.6 及更高版本开始）可以使用简洁的语法来实现单语句方法或属性。

© Andrew Troelsen, Phil Japikse 2022
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_12`](https://doi.org/10.1007/978-1-4842-7869-7_12#DOI)

##### 理解委托类型

在正式定义委托之前，让我们先获得一些视角。历史上，Windows API 频繁使用 C 风格的函数指针来创建称为*回调函数*或简称为*回调*的实体。

使用回调，程序员能够配置一个函数来向应用程序中的另一个函数报告（回调）。通过这种方法，Windows 开发人员能够处理按钮点击、鼠标移动、菜单选择以及内存中两个实体之间的一般双向通信。

在.NET 和.NET Core（以及.NET 5+）框架中，回调是以类型安全的方式完成的。



面向对象的方式使用*委托*。委托是一种类型安全的对象，它指向应用程序中的另一个方法（或方法列表），并可在之后被调用。具体来说，委托维护三个重要信息。

-   它所调用方法的*地址*
-   该方法的*参数*（如果有）
-   该方法的*返回类型*（如果有）

■ **注意** .NET 委托可以指向静态方法或实例方法。

在创建委托对象并赋予必要信息后，它可以在运行时动态调用其所指向的方法。

###### 在 C# 中定义委托类型

当你想在 C# 中创建委托类型时，需要使用`delegate`关键字。委托类型的名称可以任意指定。但是，你必须定义委托以匹配它将指向的方法的签名。例如，以下委托类型（名为`BinaryOp`）可以指向任何返回整数并接受两个整数作为输入参数的方法（本章稍后你将亲自构建并使用此委托，请稍安勿躁）：

```csharp
// 此委托可以指向任何方法，
// 该方法接受两个整数并返回一个整数。
public delegate int BinaryOp(int x, int y);
```

当 C# 编译器处理委托类型时，它会自动生成一个派生自`System.MulticastDelegate`的密封类。该类（连同其基类`System.Delegate`）提供了必要的基础设施，使委托能够持有一个待调用的方法列表。例如，如果你使用`ildasm.exe`检查`BinaryOp`委托，你会发现一些细节，如下所示（如果你想亲自验证，稍后即可构建此完整示例）：

```
// -------------------------------------------------------
// TypDefName:BinaryOp
// Extends : System.MulticastDelegate
// Method #1
// -------------------------------------------------------
// MethodName: .ctor
// ReturnType: Void
// 2 Arguments
// Argument #1: Object
// Argument #2: I
// 2 Parameters
// (1) ParamToken :Name : object flags: [none]
// (2) ParamToken : Name : method flags: [none]
// Method #2
// -------------------------------------------------------
// MethodName: Invoke
// ReturnType: I4
// 2 Arguments
// Argument #1: I4
// Argument #2: I4
// 2 Parameters
// (1) ParamToken : Name : x flags: [none]
// (2) ParamToken : Name : y flags: [none] //
// Method #3
// -------------------------------------------------------
// MethodName: BeginInvoke
// ReturnType: Class System.IAsyncResult
// 4 Arguments
// Argument #1: I4
// Argument #2: I4
// Argument #3: Class System.AsyncCallback
// Argument #4: Object
// 4 Parameters
// (1) ParamToken : Name : x flags: [none]
// (2) ParamToken : Name : y flags: [none]
// (3) ParamToken : Name : callback flags: [none]
// (4) ParamToken : Name : object flags: [none]
//
// Method #4
// -------------------------------------------------------
// MethodName: EndInvoke
// ReturnType: I4 (int32)
// 1 Arguments
// Argument #1: Class System.IAsyncResult
// 1 Parameters
// (1) ParamToken : Name : result flags: [none]
```

如你所见，编译器生成的`BinaryOp`类定义了三个公共方法。`Invoke()`是 .NET 中的关键方法，因为它用于以*同步*方式调用委托对象所维护的每个方法，这意味着调用方必须等待调用完成才能继续执行。奇怪的是，你可能不需要在 C# 代码中显式调用同步的`Invoke()`方法。稍后你将看到，当你使用适当的 C# 语法时，`Invoke()`会在幕后被调用。

■ **注意** 虽然会生成`BeginInvoke()`和`EndInvoke()`，但在 .NET Core 或 .NET 5+ 下运行代码时，它们不受支持。这可能会令人沮丧，因为如果你使用它们，不会收到编译器错误，而是运行时错误。



