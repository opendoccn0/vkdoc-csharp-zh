# 9. 有用的概念

在进入本书第三部分之前，让我们回顾一下 C# 中其他一些有用的概念。这将有助于你消除许多常见疑问并提升编程技能。本章涵盖以下主题：

*   类型转换，包括装箱和拆箱

*   静态数据

*   扩展方法

*   C# 中的值类型和引用类型

*   按值传递值类型与按引用传递值类型的区别

*   C# 中指针的快速概览

*   在程序中使用 `const` 和 `readonly` 关键字

现在让我们回顾这些主题并测试你的理解。

## 理论概念

本节包含关于 C# 中各种主题的理论问题和答案。

### 类型转换

**9.T1 为什么使用强制转换？如何区分不同类型的强制转换？**

**答案：**

强制转换帮助你将一种数据类型转换为另一种数据类型。它通常被称为*类型转换*。基本上，有两种类型的强制转换：隐式转换和显式转换。

顾名思义，隐式转换是自动的，你无需担心。但是，显式转换需要强制转换运算符。

在隐式转换中，转换路径遵循从小整数类型到大整数类型，或从派生类型到基类型的规则。例如，以下代码段可以完美编译和运行：

```
int a = 1;
// 隐式转换
double b = a; // 正确
```

显式转换则考虑相反的情况。如果你编写如下代码：

```
double d = 12.5;
int c = d;// 错误 CS0266
```

你会看到编译时错误：

```
CS0266   无法将类型“double”隐式转换为“int”。存在一个显式转换(是否缺少强制转换？)
```

要避免此错误，你可以应用如下显式转换：

```
// 显式转换
int c = (int)d; // 正确
```

在此上下文中，你必须记住以下几点：

- 仅当一种类型可转换为另一种类型时，才能进行强制转换。例如，你不能将字符串赋值给整数。此类尝试总会遇到错误。例如，使用以下代码：

`int c1 = (int) "hello"; // 错误 CS0030`

你可以观察到编译时错误 `CS0030 无法将类型“string”转换为“int”`。

- 隐式转换是类型安全的（因为数据从小容器移到大容器，有足够的空间，所以不会丢失数据）。显式转换不是类型安全的（因为在这种情况下，数据从大容器移到小容器）。

**9.T2 你能区分装箱和拆箱吗？**

**答案：**

当你将值类型转换为 `object` 类型（或转换为该值类型实现的任何接口类型）时，此过程称为*装箱*，而反向过程称为*拆箱*。

**注意：** 请注意我使用了*对象*类型这个词。你可能记得，在 C# 中，所有类型（预定义和用户定义）、值类型和引用类型都直接或间接继承自 `System.Object`，而 `object` 类型是 `System.Object` 的别名。

使用装箱，值类型在堆上分配一个对象实例，然后将复制的值装箱（存储）到该对象中。以下是一个装箱示例：

```
int i = 1;
object o = i; // 装箱
```

现在考虑相反的场景，看看以下代码段中的最后一行。如果你尝试编写如下代码：

```
int i = 1;
object o = i; // 装箱
// int j = o; // 错误 CS0266
```

你将得到如下编译时错误：

```
CS0266  无法将类型“object”隐式转换为“int”。存在一个显式转换(是否缺少强制转换？)
```

要避免此问题，你需要进行拆箱，如下所示：

```
object o = i;
int j = (int)o; // 拆箱
```

你可能还会注意到装箱是隐式的。因此，你无需编写如下代码（请注意以下代码段中的粗体行）：

```
int i = 1;
object o = (object)i;
// object o=i; // 这是正确的，因为装箱是隐式的。
```

**9.T3 你能在 C# 中创建顶级静态类吗？另外，你能提及一些可以应用 `static` 关键字的 C# 构造吗？**

**答案：**

问题第一部分的答案是肯定的。以下代码不会引发任何编译时错误：

```
// 静态类 Rectangle
static class Rectangle
{
readonly static int _flag = 20;
public static void CalculateArea()
{
Console.WriteLine("显示面积。");
}
}
```

要回答这个问题的第二部分，请参考微软的以下总结（`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static`）：

> *static 修饰符可用于声明静态类。在类、接口和结构中，你可以将 static 修饰符添加到字段、方法、属性、运算符、事件和构造函数中。static 修饰符不能与索引器或终结器一起使用。*

**9.T4 C# 中静态类的主要特征是什么？**

**答案：**

在撰写本文时，C# 中静态类的主要特征如下：

- 静态类内部只允许有静态成员。

- 你不能实例化静态类。

- 静态类本质上是密封的。

- 静态类不能包含实例构造函数。

**9.T5 何时应考虑使用静态类？**

**答案：**

当你的类包含不依赖于实例字段的方法时，最适合使用静态类。例如，请注意内置的 `System.Math` 类。此类包含常数字段和静态方法。这些方法仅对输入参数进行操作。以下是一个示例：

```
double flag = -625.0;
Console.WriteLine(Math.Abs(flag)); // 打印 625
Console.WriteLine(Math.Sqrt(-flag)); // 打印 25
```

### C# 类型

**9.T6 C# 中有哪些不同的类型？**

**答案：**

C# 类型可以大致分为以下几类：

- 值类型

- 引用类型

- 指针类型

- 泛型类型

你将在本书中看到值类型和引用类型的使用。泛型类型在第 13 章中讨论。

**作者注：** 指针类型通常用于非托管代码（例如，与 C API 的互操作）。对它们的详细讨论超出了本书的范围。

**9.T7 请给出一些 C# 中值类型的例子。**

**答案：**

如第 3 章所述，我们通常将 `bool` 类型、`char` 类型、整数和浮点数数值类型称为简单类型。所有简单类型都是 C# 中的内置值类型。值类型可以进一步分为以下几类：结构类型和枚举类型。所有简单类型都是结构类型。

**作者注：** 请记住 `string` 是一种内置的引用类型。

**9.T8 你能给出一些 C# 中引用类型的例子吗？**

**答案：**

内置的 `object`、`dynamic` 和 `string` 类型属于引用类型。你经常看到使用 `class`、`interface` 和 `delegate` 关键字来声明引用类型。从 C# 9 开始，你也可以使用 `record` 关键字来定义引用类型。

**9.T9 值类型与引用类型有何不同？**

**答案：**

这些类型之间的根本区别在于它们在内存中的处理方式。微软（`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/reference-types`）很好地总结了这种区别，如下所示：

> *引用类型的变量存储对其数据（对象）的引用，而值类型的变量直接包含其数据。对于引用类型，两个变量可以引用同一个对象；因此，对一个变量的操作可能会影响另一个变量所引用的对象。对于值类型，每个变量都有自己的数据副本，并且对一个变量的操作不可能影响另一个变量（除非使用 `in`、`ref` 和 `out` 参数变量）。*

### 不安全代码

**9.T10 我经常听到安全代码和不安全代码。这些术语是什么意思？**

**答：**

到目前为止，你只见过安全代码。这类代码不会分配原始内存，也不会直接使用指针来访问内存位置。由于 .NET 工具可以验证代码的安全性，微软称其为*可验证的安全代码*。

但在“不安全”的上下文中，你可以使用指针编写不可验证的代码。在这里，你可以分配或释放内存块，并使用函数指针。由于 .NET 工具无法验证这些操作的安全性，这类代码被称为*不可验证代码*或*不安全代码*。

**注意**

关键要点是，“不安全”代码有风险，但不一定危险。它通常能提升应用程序的性能。当你的代码调用需要指针的本机函数时，不安全代码也很有用。

**9.T11 你能演示一个使用指针的简单程序吗？**

**答：**

在你看程序之前，你需要熟悉常用术语及其用法。那么，让我提醒你一下这些常用术语：

- 指针类型声明的示例是 `type* identifier` 或 `void* identifier`。

- 星号（`*`）之前指定的类型称为*所指*类型。

- 只有非托管类型才能作为所指类型。

- *指针间接引用运算符*（`*`）用于获取指针所指向的变量。

以下是一些指针类型声明的示例及其含义，供你参考：

- `int* p` 表示 `p` 是一个指向整数的指针。

- `int** p` 表示 `p` 是一个指向整数指针的指针。

- `char* p` 表示 `p` 是一个指向字符的指针。

- `void* p` 表示 `p` 是一个指向未知类型的指针（虽然允许，但请谨慎使用）。

考虑以下代码，并在编译此程序前遵循说明：

```
int a = 100;
unsafe
{
    int* p;
    p = &a;
    Console.WriteLine("指针类型演示。");
    Console.WriteLine($"*p 的值是 {*p}");
}
```

如果你看到以下错误：

`CS0227 不安全代码只有在使用 /unsafe 编译时才出现`

你就知道需要按照 Visual Studio IDE 的建议来编译此程序。当你处理不安全代码时，可以应用图 9-1 中所示的设置（参见箭头）。

![img/527480_1_En_9_Fig1_HTML.jpg](img/527480_1_En_9_Fig1_HTML.jpg)

一张截图显示了一个页面的一部分。左侧面板展示了一个展开的“生成”部分，其中“常规”选项被高亮显示。一个箭头指向已勾选的复选框，该复选框用于允许使用 `unsafe` 关键字的代码在不安全代码部分下编译。其上方是设置为“任何 CPU”的“平台目标”部分。

图 9-1

项目中允许使用不安全代码。

现在你可以运行此程序，并得到以下输出：

```
指针类型演示。
*p 的值是 100
```

**附加说明：**

对于声明 `int* p`，表达式 `*p` 表示位于 `p` 所包含地址处的 `int` 变量。**以下是一些额外信息：**

- 你不能在指针类型和对象之间进行转换。

- 指针不继承自对象。

- 装箱和拆箱不适用于指针。

- 要在同一位置声明多个指针，`*` 应与基础类型一起书写，例如 `int* a, b, c; // 正确`

- 但如果我们像下面这样写，就会遇到编译器错误：

```
int *a,*b,*c;// C# 中错误
```

- 你可能听说过垃圾回收（在我的书《交互式 C#》中对此有详细讨论），它基本上是对引用进行操作。垃圾回收器可以在清理过程中回收对象引用，即使某些指针指向它们。这就是指针不能指向引用（或任何包含引用的结构）的原因。

但如果你需要可移动的托管变量该怎么办？答案是，你需要熟悉 `fixed` 语句，它可以在不安全上下文中“固定”变量。这样，垃圾回收器（GC）就无法重新定位该变量。所以，你可以说 `fixed` 语句“固定”了变量。

### 扩展方法

**9.T12 什么是 C# 中的扩展方法？**

**答：**

扩展方法表明，你可以向现有类型“添加”自定义方法，而无需创建新的派生类型、重新编译或以其他方式修改原始类型。这些方法是静态方法，但使用实例方法语法进行调用。

在 9.P5、9.P6、9.P7 和 9.P8 中，你将看到关于此主题的详细讨论及示例。

### C# 中的常量

**9.T13 如何在 C# 中处理常量？**

**答：**

在此上下文中，C# 支持两个特殊关键字 `const` 和 `readonly`，以防止字段被修改。不过，它们有一些不同的特性。

首先，你需要理解可以有两种类型的常量：编译时常量和运行时常量。对于编译时常量，你使用 `const` 关键字。但在使用 `const` 关键字之前，你需要了解以下限制：

- 你只能将 `const` 应用于内置类型（`System.Object` 除外）。在撰写本文时，你不能将其用于用户定义的类型，包括 `class`、`struct` 和 `arrays`。

- 你不能将其应用于方法、事件或属性。

- 你只能在声明时初始化常量字段。

相反，对于运行时常量，你应该使用 `readonly` 关键字。你可以多次为 `readonly` 字段赋值。你必须在字段声明或构造函数内部对其进行初始化。但是，一旦控制权从构造函数中退出，你就不能再为该字段赋予新值。

**9.T14 在程序中使用常量有哪些优点？**

**答：**

它们易于阅读和修改。你可以在单个位置修改变量，以反映整个程序中的更改。否则，你需要在程序中找到该变量的每一次出现。你可以理解，这种替代方法完全不推荐，因为它既繁琐又容易出错。

**9.T15 什么时候应该优先使用 `readonly` 而不是 `const`？**

**答：**

在 9.T13 中，我已经告诉过你，`readonly` 帮助你处理运行时常量。此外，你可以将 `readonly` 应用于静态变量和非静态变量，而编译时常量始终是静态的。因此，使用 `readonly` 修饰符，一个类的不同实例可以拥有不同的字段值。为了理解这一点，让我们考虑以下程序：

```
Console.WriteLine(new Sample()._flag2);
Console.WriteLine(new Sample()._flag2);
class Sample
{
    // 下面这行会导致错误 CS0133
    //public const int _flag1 = new Random().Next();
    public readonly int _flag2 = new Random().Next(500);
}
```

以下是此程序可能的输出（在你的系统上可能不同，因为我生成了随机整数）：

```
（此处应为程序输出，但原文为空）
```

请注意，在此程序中，有一行被注释掉了。如果你取消注释这一行，你将看到以下错误：

```
CS0133   赋值给 'Sample._flag1' 的表达式必须是常量。
```

**作者注：** 当你设置关于软件许可证的信息时，可以找到 `readonly` 修饰符的常见用法。

### 附加问答

**9.T16 我经常看到人们混用术语** ***装箱*** **/** ***拆箱*** **和** ***类型转换*** **。它们之间有区别吗？**

**答案：**

是的，有区别；这看起来可能令人困惑，但如果你专注于主要规则，就能轻松避免混淆。基本上，使用这些术语时，你是在向外界表明你正试图将一种类型转换为另一种类型，这就是它们的相似之处。

现在让我们关注装箱和拆箱的特殊性。装箱和拆箱是值类型和对象类型之间的转换。通过装箱，值类型的一份副本从栈移动到堆，而拆箱则执行相反的操作。因此，你可以说，通过使用装箱，你将值类型转换为引用类型（显然，拆箱是这类操作的对立面）。

但从更广泛的意义上讲，*转换*这个词并不强制你假设元素在栈和堆之间的移动。例如，当你编写如下代码时：

```
int i = 1;
double d = i;
```

这没有问题，而且这肯定不是装箱。

**9.T17 我经常听说拆箱有风险。你能解释一下这种说法的原因吗？**

**答案：**

这不仅适用于拆箱，任何类型的向下转换都有风险。这是因为你在运行该代码时可能会遇到异常。例如，尝试拆箱一个空对象会导致 `NullReferenceException`。此外，如果目标对象不兼容，你会遇到 `InvalidCastException`。因此，在向下转换或拆箱一个对象之前，你需要小心谨慎。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 静态数据

**9.P1 你能编译以下代码吗？**

```
double length = 15.5;
double breadth = 7;
double area = Rectangle.GetArea(length, breadth);
Console.WriteLine($"The rectangle's area is {area} square units.");
class Rectangle
{
    public static double GetArea(double len, double bre)
    {
        return len * bre;
    }
}
```

**答案：**

是的，这段代码可以成功编译并运行。你将得到以下输出：

```
The rectangle's area is 108.5 square units.
```

**解释：**

`GetArea` 方法是静态的。因此，无需创建 `Rectangle` 类的实例，你可以直接通过类名访问此方法。请记住，当一个方法用 `static` 关键字标记时，它属于整个类，而不是某个实例。微软是这样说的（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static)）：

> *使用 static 修饰符声明静态成员，该成员属于类型本身，而不是特定对象。*

注意

在本书中，你会看到使用 `Console.WriteLine(...)`。你是否注意到 `WriteLine` 是 `Console` 类中的一个静态方法？

**9.P2 在** **9.P1** **中，如果你将下面这行：**

```
double area = Rectangle.Area(length, breadth);
```

**替换为下面这行：**

```
double area = new Rectangle().Area(length, breadth);
```

**你能编译这段代码吗？**

**答案：**

不能。你将收到以下编译时错误：

```
CS0176   Member 'Rectangle.GetArea(double, double)' cannot be accessed with an instance reference; qualify it with a type name instead
```

**9.P3 你能编译以下代码吗？**

```
// static class Rectangle
static class Rectangle
{
    public static void CalculateArea()
    {
        Console.WriteLine("The area is shown.");
    }
    public void DisplaySomethingElse()
    {
        Console.WriteLine("Display something (except area).");
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0708   'DisplaySomethingElse': cannot declare instance members in a static class
```

**附加说明：**

以下代码段可以正常工作：

```
// Non-static class Rectangle2
class Rectangle2
{
    // NO ERROR
    public static void CalculateArea()
    {
        Console.WriteLine("The area is shown.");
    }
    public void DisplaySomethingElse()
    {
        Console.WriteLine("Display something (except area).");
    }
}
```

从这些代码段可以看出，静态类可以包含 `static` 方法，但不能包含非静态方法。相反，非静态类可以包含这两种类型的方法。

微软的文档在这方面很有用（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members)）：

> *因此，创建静态类基本上等同于创建一个仅包含静态成员和私有构造函数的类。私有构造函数可防止类被实例化。使用静态类的优点是编译器可以进行检查，确保不会意外添加任何实例成员。编译器将保证无法创建此类的实例。*

**9.P4 你能编译以下代码吗？**

```
class Rectangle
{
    readonly int _flag = 20;
    public static void DisplayFlag()
    {
        Console.WriteLine($"Flag1 is{_flag}");
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0120   An object reference is required for the non-static field, method, or property 'Rectangle._flag'
```

**附加说明：**

错误信息不言自明。你可以使用以下任一选项来消除此编译时错误：

* 将该字段设为静态；例如，你可以使用 `static readonly int _flag = 20;`。

* 通过移除 `static` 修饰符，将 `DisplayFlag` 方法改为非静态方法。

### 使用扩展方法

**9.P5 预测以下代码段的输出：**

```
using Extensions;
int flag1 = 15;
int flag2 = flag1.IncrementByFive();
Console.WriteLine($"flag2 is {flag2}");
namespace Extensions
{
    public static class IntExtension
    {
        public static int IncrementByFive(this int i)
        {
            return i + 5;
        }
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
flag2 is 20
```

**解释：**

你看到了一个扩展方法的示例。它是一个静态方法，但你可以使用实例方法语法来调用它。因此，以下代码段不会导致任何错误：

```
int flag1 = 15;
int flag2 = flag1.IncrementByFive();
```

现在仔细看看这个扩展方法：

```
public static int IncrementByFive(this int i)
{
    // 剩余代码已省略
}
```

你可以看到，`int` 参数前面有 `this` 修饰符。这意味着你正在对 `int` 类型进行操作。

**注意点**

你可能已经注意到我使用了 `using` 指令。为什么？扩展方法让它看起来像是在原始类型中定义的，但实际上并非如此。只有在你显式导入所需的命名空间时，它才在作用域内。因此，如果你注释掉（或排除）以下行：

```
using Extensions;
```

你将看到一个编译时错误，内容如下：

`CS1061 “int”不包含“IncrementByFive”的定义，并且找不到可访问的扩展方法“IncrementByFive”来接受类型为“int”的第一个参数（是否缺少 using 指令或程序集引用？）`

**9.P6 预测以下代码段的输出：**

```
using Extensions;
Sample sample = new();
sample.DisplayNumber();
sample.DisplayString();
public class Sample
{
    int _flag = 10;
    public void DisplayNumber()
    {
        Console.WriteLine(_flag);
    }
}
namespace Extensions
{
    public static class SampleExtension
    {
        public static void DisplayString(this Sample s)
        {
            Console.WriteLine(s.ToString());
        }
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
10
Sample
```

**附加说明：**

这次你看到了一个扩展方法作用于自定义类型（即 `Sample`）的示例。

**9.P7 假设在前一个程序（9.P6）中，你向扩展方法添加了一行代码，如下所示：**

```
public static void DisplayString(this Sample s)
{
    Console.WriteLine(s.ToString());
    Console.WriteLine(s._flag);
}
```

**你能预测输出吗？**

**答案：**

你将收到以下编译时错误：

```
CS0122   “Sample._flag”由于其保护级别而不可访问
```

**解释：**

扩展方法无法访问它所扩展的类型中的私有变量。这就是为什么使用扩展方法不会违反封装原则。

**9.P8 预测以下代码段的输出：**

```
using Extensions;
Sample sample = new();
sample.Display();
public class Sample
{
    public void Display()
    {
        Console.WriteLine("The instance method is called.");
    }
}
namespace Extensions
{
    public static class SampleExtension
    {
        public static void Display(this Sample s)
        {
            Console.WriteLine("The extension method is called.");
        }
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
The instance method is called.
```

**解释：**

使用扩展方法，你无法覆盖原始定义。因此，如果你有一个与接口或类方法同名且签名相同的扩展方法，它将永远不会被调用。微软通过以下说明明确了这一点 (https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)：

> *当编译器遇到方法调用时，它首先在类型的实例方法中查找匹配项。如果未找到匹配项，它将搜索为该类型定义的任何扩展方法，并绑定到它找到的第一个扩展方法。*

### 按值传递值类型

**9.P9 预测以下代码段的输出：**

```
Console.WriteLine("Passing a value type by value.");
int flag = 50;
Sample.Change(flag);
Console.WriteLine($"The final value is {flag}");
class Sample
{
    internal static void Change(int x)
    {
        x *= 2;
        Console.WriteLine($"Inside Change(), the value is {x}");
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
Passing a value type by value.
Inside Change(), the value is 100
The final value is 50
```

**解释：**

值类型变量直接包含其数据，而引用类型变量包含对其数据的引用。

因此，按值将值类型变量传递给方法意味着你向该方法传递了一个副本。所以，如果该方法对该复制的参数进行了任何更改，它不会影响原始数据。

**注意**

如果你希望被调用方法所做的更改反映到原始数据中，你需要使用 `ref` 关键字或 `out` 关键字通过引用传递它。你将在后续程序中看到它们。

### 按引用传递值类型

**9.P10 预测以下代码段的输出：**

```
int flag = 50;
Sample.Change(ref flag);
Console.WriteLine($"最终值为 {flag}");
class Sample
{
    internal static void Change(ref int x)
    {
        x *= 2;
        Console.WriteLine($"在 Change() 内部，值为 {x}");
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
在 Change() 内部，值为 100
最终值为 100
```

**解释：**

这次，更改后的值也反映在了 `Change()` 方法外部。请注意，我们使用了 `ref` 关键字，它起到了关键作用。通过使用 `ref int x`，我们针对的不是整数参数的值；相反，它是一个指向该整数的引用（在本例中即 `flag` 变量）。

**注意事项**

在将 `flag` 变量传递给 `Change()` 方法之前，你需要对其进行初始化；否则，你将看到以下编译时错误：

`CS0165 使用了未赋值的局部变量 'flag'`

**9.P11 预测以下代码段的输出：**

```
int flag;
Sample.Change(out flag);
Console.WriteLine($"最终值为 {flag}");
class Sample
{
    internal static void Change(out int x)
    {
        x = 100;
        Console.WriteLine($"在 Change() 内部，值为 {x}");
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
在 Change() 内部，值为 100
最终值为 100
```

**解释：**

这次你看到了 `out` 关键字的使用。它同样会导致参数按引用传递。但是，在此程序中，我在将 `flag` 变量传递给 `Change` 方法之前并未对其进行初始化。因此，你明白在使用 `out` 关键字时，这种初始化不是强制性的（但对于 `ref` 则是必须的）。你可能还会注意到，在 `Change` 方法中，我在函数返回之前为（传递进来的参数）赋了一个值。这是强制性的，因为微软官方文档（ [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out-parameter-modifier`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out-parameter-modifier) ）指出：

> *要使用 out 参数，方法定义和调用方法都必须显式使用 out 关键字。*

因此，如果你在 9.P11 中注释掉 `x=100;` 这一行，你将看到以下错误：

```
CS0177   out 参数 'x' 必须在控制权离开当前方法之前被赋值
CS0269   使用了未赋值的 out 参数 'x'
```

**要点记忆**

对于 `out` 参数，初始化不是强制性的（但对于 `ref` 则是必须的）。另一方面，你需要在函数返回之前为其赋一个值。

### 使用 `is` 运算符

**9.P12 以下代码能否编译？**

```
Circle circle = new();
Rectangle rectangle = new();
Console.WriteLine($"这个圆是形状的一种特殊类型吗？
{circle is Shape}");
Console.WriteLine($"这个圆是矩形的一种特殊类型吗？
{circle is Rectangle}");
class Shape { }
class Circle : Shape { }
class Rectangle : Shape { }
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
这个圆是形状的一种特殊类型吗？True
这个圆是矩形的一种特殊类型吗？False
```

**解释：**

`is` 关键字检查表达式的运行时类型是否与给定类型兼容。它会与给定类型进行比较，如果转换是可能的，则返回 `true`；否则，返回 `false`。

**9.P13 以下代码能否编译？**

```
double i = 60.5;
object iBoxed = i;
double? jNullable = 40.2;
if (iBoxed is double a && jNullable is double b)
{
    Console.WriteLine($"结果是 {a + b}");
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
结果是 100.7
```

**解释：**

此示例展示了*声明模式*的使用。它有助于检查表达式的运行时类型是否与给定类型兼容。你可以看到，使用此模式，你可以声明一个新的局部变量。当声明模式与表达式匹配时，你可以将表达式的结果赋值给声明的变量。此程序演示了这种用法。

### 使用 `as` 运算符

**9.P14 以下代码能否编译？**

```
Shape shape = new();
Circle circle = new();
Shape? convertedShape = circle as Shape;
Console.WriteLine($" 转换 'circle as Shape' 产生
{convertedShape}");
Circle? convertedCircle = shape as Circle;
if (convertedCircle == null)
{
    Console.WriteLine($" 转换 'shape as Circle'
产生 null。");
}
else
{
    Console.WriteLine($" 转换 'shape as Circle'
产生 {convertedCircle}");
}
class Shape { }
class Circle : Shape { }
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
转换 'circle as Shape' 产生 Circle
转换 'shape as Circle' 产生 null。
```

**解释：**

你经常会在表达式 `E as T` 中看到 `as` 关键字的使用，其中 `E` 是一个返回值的表达式，`T` 是类型或类型参数的名称。使用 `as` 关键字，你可以将给定的对象转换为指定的类型（如果可转换）；否则，它将返回 `null`。因此，使用此关键字，你可以同时检查“转换可能性”和“实际转换”。`as` 关键字非常有用，因为它永远不会抛出异常。

此程序展示了一个常见模式：你将 `as` 表达式的结果与 `null` 进行比较，以检查转换是否成功。

你可能需要注意一个重要点：从 C# 7.0 开始，`is` 关键字获得了额外的灵活性。在 9.P13 中，你看到可以使用 `is` 运算符来测试转换是否成功，并将其结果赋值给一个新变量。

**9.P15 以下代码能否编译？**

```csharp
Circle circle = new();
Shape? shape = circle as Rectangle;
class Shape { }
class Circle : Shape { }
class Rectangle : Shape { }
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0039   无法通过引用转换、装箱转换、拆箱转换、包装转换或 null 类型转换将类型 'Circle' 转换为 'Rectangle'
```

**解释：**

错误信息不言自明。此外，我想让你注意另一个重要点：微软文档指出（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#as-operator`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#as-operator) ）：

> *as 运算符仅考虑引用、可为 null、装箱和拆箱转换。你不能使用 as 运算符执行用户定义的转换。要执行此类转换，请使用强制转换表达式。*

### 返回多个值的方法

**9.P16 以下代码能编译吗？**

```csharp
Console.WriteLine("Testing a method that returns multiple
values.");
double radius = 10.0;
double area, perimeter;
string description = string.Empty;
Sample.UpdateDetails(radius, out area, out perimeter,
out description);
Console.WriteLine($"The area of the circle is  {area} sq.
units.");
Console.WriteLine($"The perimeter of the circle is {perimeter}
units.");
Console.WriteLine($"Description: it is a {description}
circle.");
class Sample
{
public static void UpdateDetails(double x,
out double area,
out double peri,
out string desc)
{
area = 3.14 * x * x;
peri = 2 * 3.14 * x;
desc = "filled";
}
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
Testing a method that returns multiple values.
The area of the circle is  314 sq. units.
The perimeter of the circle is 62.800000000000004 units.
Description: it is a filled circle.
```

**补充说明：**

你已经看到了一种通过单个方法设置多个值的技术。

### 比较 `const` 和 `readonly` 关键字

**9.P17 以下代码能编译吗？**

```csharp
new Sample().Display();
class Sample
{
private static readonly int s_flag = 1;
static Sample()
{
s_flag = 25;
}
public void Display()
{
Console.WriteLine($"Flag is {s_flag}");
}
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
Flag is 25
```

**解释：**

你可以在构造函数内部修改 `readonly` 字段。请参考在线文档（ [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly) ），其中说明如下：

> *`readonly` 字段可以在字段声明和任何构造函数中被多次赋值。因此，`readonly` 字段的值可能因所使用的构造函数而异。*

**9.P18 以下代码能编译吗？**

```csharp
new Sample().Display();
class Sample
{
private static readonly int s_flag = 1;
public Sample()
{
s_flag = 25;
}
public void Display()
{
Console.WriteLine($"Flag is {s_flag}");
}
}
```

**答案：**

不能。请注意，这次构造函数不是静态的。你将收到以下编译时错误：

```
CS0198   A static readonly field cannot be assigned to (except in a static constructor or a variable initializer)
```

**9.P19 以下代码能编译吗？**

```csharp
new Sample().Display();
class Sample
{
private const int _flag = 1;
public Sample()
{
_flag = 25;
}
public void Display()
{
Console.WriteLine($"Flag is {_flag}");
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0131   The left-hand side of an assignment must be a variable, property or indexer
```

**解释：**

微软明确说明了以下内容（ [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly) ）：

> *`const` 字段只能在字段声明时进行初始化。*

**9.P20 以下代码能编译吗？**

```csharp
Console.WriteLine(new Sample()._flag);
class Sample
{
internal const int _flag = 1;
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0176   Member 'Sample._flag' cannot be accessed with an instance reference; qualify it with a type name instead
```

**解释：**

`_flag` 变量是隐式 `static` 的。因此，你不能通过实例引用来访问它。微软的在线文档（ [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constants`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constants) ）对此说明如下：

> *常量被当作 `static` 字段来访问，因为常量的值对于该类型的所有实例都是相同的。你不需要使用 `static` 关键字来声明它们。*

**补充说明：**

请注意，以下代码：

```csharp
internal static const int _flag = 1; // ERROR CS0504
```

也会引发编译时错误：

```
CS0504   The constant '_flag' cannot be marked static
```

位于 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/cs0504?f1url=%3FappId%3Droslyn%26k%3Dk(CS0504)`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/cs0504?f1url=%253FappId%253Droslyn%2526k%253Dk(CS0504)) 的文档明确描述了这种情况。

> *常量“variable”不能标记为 `static`。如果变量是 `const`，它同时也是 `static`。如果你想要一个 `const` 和 `static` 变量，只需将该变量声明为 `const`；如果你只想要一个 `static` 变量，只需将其标记为 `static`。*

### 9.P21 你能预测输出结果吗？

```
new Sample().Display();
class Sample
{
    private static readonly int s_flag = 1;
    public void Display()
    {
        s_flag = 25; // ERROR CS0198
        Console.WriteLine($"Flag is {s_flag}");
    }
}
```

**答案：**

你将收到以下编译时错误：

```
CS0198   A static readonly field cannot be assigned to (except in a static constructor or a variable initializer)
```

**解释：**

我告诉过你（参见 9.T13），你可以多次给 `readonly` 字段赋值。但你必须在字段声明或构造函数内部进行初始化。一旦控制权从构造函数中出来，你就不能再给该字段赋新值。

### 一个 C# 10 特性

#### 9.P22 以下代码能编译吗？

```
const string Language = "C#";
const string Version = "10.0";
const string Info = "supports constant interpolated strings";
const string Description = $"{Language} {Version} {Info}.";
Console.WriteLine(Description);
```

**答案：**

从 C# 10 开始，这段代码可以成功编译并运行。你将得到以下输出：

```
C# 10.0 supports constant interpolated strings.
```

**补充说明：**

如果你尝试在 C# 9 中运行此代码，会出现两种类型的错误：

```
CS8773   Feature 'constant interpolated strings' is not available in C# 9.0\. Please use language version 10.0 or greater.
CS8773   Feature 'global using directive' is not available in C# 9.0\. Please use language version 10.0 or greater.
```