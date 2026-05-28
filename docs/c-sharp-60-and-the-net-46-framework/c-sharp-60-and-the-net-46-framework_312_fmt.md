# 第 4 章

![image](img/image01666.jpeg)

## C# 核心编程构造，第二部分

本章接续第 3 章的内容，完成你对 C# 编程语言核心方面的考察。你将首先研究有关 C# 方法构造的各种细节，探索 `out`、`ref` 和 `params` 关键字。在此过程中，你还将了解可选参数和命名参数的作用。

在研究了`方法重载`的主题之后，下一个任务是探究使用 C# 语法操作数组的细节，并了解相关 `System.Array` 类类型中包含的功能。

此外，本章还讨论了枚举和结构类型的构造，包括对`值类型`和`引用类型`之间区别的相当详细的考察。本章最后研究了`可为空`数据类型及相关运算符的作用。

完成本章后，你将处于一个绝佳的位置，可以从第 5 章开始学习 C# 的面向对象能力。

## 方法与参数修饰符

首先，让我们研究一下定义方法的细节。就像 `Main()` 方法（见第 3 章）一样，你的自定义方法可以接受参数，也可以不接受参数；可以向调用者返回值，也可以不返回值。正如你将在接下来的几章中看到的，方法可以在类或结构的作用域内实现（也可以在接口类型中定义原型），并且可以使用各种关键字（例如 `static`、`virtual`、`public`、`new`）来修饰以限定其行为。在本书的当前阶段，你的每个方法都遵循以下基本格式：

```
// 回想一下，静态方法可以直接调用，
// 无需创建类实例。
class Program
{
  // static returnType MethodName(parameter list) { /* 实现 */ }
  static int Add(int x, int y){ return x + y; }
}
```

虽然在 C# 中定义方法相当直接，但你可以使用一些方法来控制参数如何传递给所讨论的方法，如表 4-1 所列。

表 4-1. C# 参数修饰符

| 参数修饰符 | 在编程中的含义 |
| --- | --- |
| (无) | 如果参数未标记参数修饰符，则默认按值传递，即被调用的方法接收原始数据的一个副本。 |
| `out` | 输出参数必须由被调用的方法赋值，因此是按引用传递。如果被调用的方法未能为输出参数赋值，将会产生编译器错误。 |
| `ref` | 值由调用方初始赋值，被调用的方法可以选择性地修改该值（因为数据也是按引用传递的）。如果被调用的方法未能为 `ref` 参数赋值，不会产生编译器错误。 |
| `params` | 此参数修饰符允许你将数量可变的参数作为单个逻辑参数传入。一个方法只能有一个 `params` 修饰符，并且它必须是方法的最后一个参数。实际上，你可能并不需要经常使用 `params` 修饰符；但请注意，基类库中的许多方法确实使用了这一 C# 语言特性。 |

为了说明这些关键字的用法，创建一个名为 `FunWithMethods` 的新控制台应用程序项目。现在，让我们逐一了解每个关键字的作用。

## 默认的按值参数传递行为

参数传入函数的默认方式是`按值`传递。简单来说，如果你没有用参数修饰符标记参数，那么数据的一个副本会被传入函数。正如本章末尾所解释的，`具体复制什么`取决于参数是值类型还是引用类型。目前，假设 `Program` 类中有以下方法，它对两个按值传递的数值数据类型进行操作：

```
// 参数默认按值传递。
static int Add(int x, int y)
{
  int ans = x + y;
  // 调用方不会看到这些更改，
  // 因为你正在修改原始数据的一个副本。
  x = 10000;
  y = 88888;
  return ans;
}
```

数值数据属于`值类型`。因此，如果你在成员的作用域内更改了参数的值，调用方对此毫不知情，因为你是在调用方原始数据的`副本`上更改值。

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

正如你所期望的，`x` 和 `y` 的值在调用 `Add()` 前后保持不变，如下输出所示，因为数据是按值传入的。因此，`Add()` 方法对这些参数所做的任何更改都不会被调用方看到，因为 `Add()` 方法是在数据的副本上操作的。

```
***** Fun with Methods *****

Before call: X: 9, Y: 10
Answer is: 19
After call: X: 9, Y: 10
```

## out 修饰符

接下来，你将了解`输出参数`的用法。定义为接受输出参数（通过 `out` 关键字）的方法有义务在退出方法作用域之前为其赋适当的值（如果未能做到，将会收到编译器错误）。

为了说明这一点，这里有一个 `Add()` 方法的替代版本，它使用 C# 的 `out` 修饰符返回两个整数的和（注意，此方法的物理返回值现在是 `void`）：

```
// 输出参数必须由被调用的方法赋值。
static void Add(int x, int y, out int ans)
{
  ans = x + y;
}
```

调用带有输出参数的方法也需要使用 `out` 修饰符。但是，作为输出变量传递的局部变量在作为输出参数传入之前不需要被赋值（如果你这样做了，原始值会在调用后丢失）。编译器允许你传入看似未赋值的数据，原因是被调用的方法`必须`进行赋值。以下代码是一个示例：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Methods *****");
  ...
  // 无需为用作输出参数的局部变量赋初始值，
  // 前提是你第一次使用它们时是作为输出参数。
  int ans;
  Add(90, 90, out ans);
  Console.WriteLine("90 + 90 = {0}", ans);
  Console.ReadLine();
}
```

前面的示例本质上是用于说明；你实际上没有理由使用输出参数来返回求和的结果。然而，C# 的 `out` 修饰符确实有一个有用的目的：它允许调用方从单个方法调用中获取多个输出。

```
// 返回多个输出参数。
static void FillTheseValues(out int a, out string b, out bool c)
{
  a = 9;
  b = "Enjoy your string.";
  c = true;
}
```

调用方可以调用 `FillTheseValues()` 方法。请记住，在调用方法时以及实现方法时，都必须使用 `out` 修饰符。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Methods *****");
  ...
  int i; string str; bool b;
  FillTheseValues(out i, out str, out b);

  Console.WriteLine("Int is: {0}", i);
  Console.WriteLine("String is: {0}", str);
  Console.WriteLine("Boolean is: {0}", b);
  Console.ReadLine();
}
```

最后，始终记住，定义输出参数的方法必须在退出方法作用域之前为参数赋一个有效值。因此，以下代码将导致编译器错误，因为输出参数未在方法作用域内赋值：

```
static void ThisWontCompile(out int a)
{
  Console.WriteLine("Error! Forgot to assign output arg!");
}
```

## ref 修饰符

现在考虑 C# 的 `ref` 参数修饰符的用法。当你希望允许方法操作（并且通常更改）调用方作用域中声明的各种数据点（例如排序或交换例程）时，引用参数是必需的。请注意输出参数和引用参数之间的区别。

*   输出参数在传递给方法之前不需要初始化。原因在于方法必须在退出前为输出参数赋值。
*   引用参数在传递给方法之前必须初始化。原因在于你传递的是对现有变量的引用。如果你没有为其赋初始值，那就相当于操作一个未赋值的局部变量。

让我们通过一个交换两个 `string` 变量的方法来检查 `ref` 关键字的用法（当然，这里可以使用任何两种数据类型，包括 `int`、`bool`、`float` 等）。

# C# 方法参数详解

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
  Console.WriteLine("***** Fun with Methods *****");
  ...
  string str1 = "Flip";
  string str2 = "Flop";
  Console.WriteLine("Before: {0}, {1} ", str1, str2);
  SwapStrings(ref str1, ref str2);
  Console.WriteLine("After: {0}, {1} ", str1, str2);
  Console.ReadLine();
}
```

在这里，调用方已为局部字符串数据（`str1` 和 `str2`）赋了初始值。在调用 `SwapStrings()` 返回后，`str1` 现在包含值 `"Flop"`，而 `str2` 报告值为 `"Flip"`。

```
Before: Flip, Flop
After: Flop, Flip
```

![Image](img/image01664.jpeg) **注意** 本章稍后在“理解值类型和引用类型”一节中会再次讨论 C# 的 `ref` 关键字。正如你将看到的，该关键字的行为会根据参数是值类型还是引用类型而略有变化。

## `params` 修饰符

C# 支持使用 `params` 关键字来使用参数数组。要理解这一语言特性，你必须（顾名思义）先了解如何操作 C# 数组。如果还不熟悉，建议你先阅读本章稍后的“理解 C# 数组”一节，再回到这里。

`params` 关键字允许你向方法传递数量可变的、类型相同的参数（或通过继承相关的类），并将其视为单个逻辑参数。此外，如果调用方传入强类型数组或逗号分隔的项列表，标记了 `params` 关键字的参数也能被处理。是的，这可能会让人困惑！为了理清思路，假设你想创建一个函数，允许调用方传入任意数量的参数，并返回计算出的平均值。

如果你将此方法原型设计为接受一个 `double` 数组，那么调用方就必须先定义数组，然后填充数组，最后再将其传入方法。然而，如果你将 `CalculateAverage()` 定义为接受 `double[]` 数据类型的 `params` 参数，调用方就可以直接传入一个逗号分隔的 `double` 列表。.NET 运行时会自动在后台将这组 `double` 打包成一个 `double` 类型的数组。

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

此方法被定义为接受一个 `double` 类型的参数数组。它实际上是在说：“给我任意数量的 `double`（包括零个），我来计算平均值。”因此，你可以通过以下任意方式调用 `CalculateAverage()`：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 方法的乐趣 *****");
  ...
  // 传入逗号分隔的 double 列表…
  double average;
  average = CalculateAverage(4.0, 3.2, 5.7, 64.22, 87.2);
  Console.WriteLine("数据的平均值为: {0}", average);

  // …或者传入一个 double 数组。
  double[] data = { 4.0, 3.2, 5.7 };
  average = CalculateAverage(data);
  Console.WriteLine("数据的平均值为: {0}", average);

  // 0 个数的平均值为 0！
  Console.WriteLine("数据的平均值为: {0}", CalculateAverage());
  Console.ReadLine();
}
```

如果你在 `CalculateAverage()` 的定义中没有使用 `params` 修饰符，那么第一次调用该方法时就会导致编译器错误，因为编译器会寻找一个接受五个 `double` 参数的 `CalculateAverage()` 版本。

![Image](img/image01664.jpeg) **注意** 为避免歧义，C# 要求一个方法只能支持一个 `params` 参数，并且该参数必须是参数列表中的最后一个参数。

正如你可能猜到的，这种技术对调用方来说只是一种便利，因为数组是由 CLR 在必要时创建的。当数组进入被调用方法的作用域时，你可以将其视为一个功能完整的 .NET 数组，它包含了 `System.Array` 基类库类型的所有功能。请看以下输出：

```
你传入了 5 个 double。
数据的平均值为: 32.864
你传入了 3 个 double。
数据的平均值为: 4.3
你传入了 0 个 double。
数据的平均值为: 0
```

## 定义可选参数

C# 允许你创建可以接受可选参数的方法。这种技术允许调用方在省略认为不必要的参数时调用同一个方法，前提是调用方对指定的默认值感到满意。

![Image](img/image01664.jpeg) **注意** 正如你将在第 16 章中看到的，为 C# 添加可选参数的一个关键动机是简化与 COM 对象的交互。多个微软对象模型（例如 Microsoft Office）通过 COM 对象暴露其功能，其中许多对象编写较早，使用了可选参数，而早期版本的 C# 并不支持这些参数。

为了演示可选参数的使用，假设你有一个名为 `EnterLogData()` 的方法，它定义了一个可选参数。

```csharp
static void EnterLogData(string message, string owner = "Programmer")
{
  Console.Beep();
  Console.WriteLine("Error: {0}", message);
  Console.WriteLine("Owner of Error: {0}", owner);
}
```

在这里，最后一个 `string` 参数通过参数定义中的赋值被赋予了默认值 `"Programmer"`。因此，你可以在 `Main()` 中以两种方式调用 `EnterLogData()`。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Methods *****");
  ...
  EnterLogData("Oh no! Grid can’t find data");
  EnterLogData("Oh no! I can’t find the payroll data", "CFO");

  Console.ReadLine();
}
```

由于第一次调用 `EnterLogData()` 时没有指定第二个 `string` 参数，你会发现程序员是导致网格数据丢失的责任人，而 CFO 则弄丢了工资数据（由第二次方法调用中的第二个参数指定）。

需要注意的重要一点是，分配给可选参数的值必须在编译时已知，不能在运行时解析（如果尝试这样做，将会收到编译时错误！）。为了说明这一点，假设你想用以下额外的可选参数更新 `EnterLogData()`：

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

这段代码无法编译，因为 `DateTime` 类的 `Now` 属性的值是在运行时解析的，而不是编译时。

![Image](img/image01664.jpeg) **注意** 为避免歧义，可选参数必须始终放在方法签名的`末尾`。在非可选参数之前列出可选参数会导致编译器错误。

## 使用命名参数调用方法

C#中的另一个语言特性是对`命名参数`的支持。说实话，乍一看，这个语言构造似乎除了让代码变得混乱之外没什么用处。再继续说实话，情况确实可能如此！与可选参数类似，支持命名参数的部分动机是为了简化与 COM 互操作层交互的过程（再次参见第 16 章）。

命名参数允许你以任意顺序指定参数值来调用方法。因此，你不仅可以通过位置传递参数（在大多数情况下你会这样做），还可以选择使用冒号运算符按名称指定每个参数。为了演示命名参数的使用，假设你向`Program`类添加了以下方法：

```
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

按照`DisplayFancyMessage()`的编写方式，你会期望调用者通过传递两个`ConsoleColor`变量后跟一个`string`类型来调用此方法。然而，使用命名参数，以下调用是完全合法的：

```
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

```
// 这是可以的，因为位置参数在命名参数之前列出。
DisplayFancyMessage(ConsoleColor.Blue,
  message: "Testing...",
  backgroundColor: ConsoleColor.White);

// 这是错误的，因为位置参数在命名参数之后列出。
DisplayFancyMessage(message: "Testing...",
  backgroundColor: ConsoleColor.White,
  ConsoleColor.Blue);
```

除了这个限制之外，你可能仍然想知道什么时候会用到这个语言特性。毕竟，如果你需要向方法指定三个参数，为什么还要费心去调换它们的位置呢？

事实证明，如果你有一个定义了可选参数的方法，这个特性实际上会非常有用。假设`DisplayFancyMessage()`已被重写以支持可选参数，并且你分配了合适的默认值。

```
static void DisplayFancyMessage(ConsoleColor textColor = ConsoleColor.Blue,
  ConsoleColor backgroundColor = ConsoleColor.White,
  string message = "Test Message")
{
   ...
}
```

鉴于每个参数都有默认值，命名参数允许调用者只指定那些他们不想使用默认值的参数。因此，如果调用者希望以蓝色文本显示在白色背景上的值`"Hello!"`，他们可以简单地指定以下内容：

```
DisplayFancyMessage(message: "Hello!");
```

或者，如果调用者希望看到“Test Message”以蓝色文本打印在绿色背景上，他们可以调用`DisplayFancyMessage()`。

```
DisplayFancyMessage(backgroundColor: ConsoleColor.Green);
```

如你所见，可选参数和命名参数往往相辅相成。在结束对构建 C#方法的探讨之前，我需要讨论一下`方法重载`的主题。

![Image](img/image01664.jpeg) **源代码** FunWithMethods 应用程序位于`第 4 章`子目录中。

## 理解方法重载

与其他现代面向对象语言一样，C#允许方法被`重载`。简单来说，当你定义一组名称相同但参数数量（或类型）不同的方法时，该方法就被称为重载。

为了理解为什么重载如此有用，考虑一下作为老式 Visual Basic 6.0（VB6）开发者的生活。假设你正在使用 VB6 构建一组方法，这些方法返回各种传入数据类型（`Integer`、`Double`等）的总和。鉴于 VB6 不支持方法重载，你需要定义一组本质上做相同事情（返回参数之和）的独特方法。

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