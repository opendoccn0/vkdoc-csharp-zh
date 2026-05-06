# 12. Lambda 表达式

Lambda 表达式和匿名方法是高级编程中的两个重要概念。它们通常统称为匿名函数。匿名委托（或方法）的概念是在 C# 2.0 中引入的，而 Lambda 表达式是在 C# 3.0 中引入的。随着时间的推移，Lambda 表达式变得比匿名方法更受欢迎。如果你的目标平台是 .NET Framework 3.5 或更高版本，建议使用 Lambda 表达式。因此，在当今大多数情况下，Lambda 表达式已取代了匿名方法。本章重点介绍 Lambda 表达式，涵盖以下主题：

- Lambda 表达式及其使用
- 表达式主体成员
- 在 Lambda 表达式内部使用局部变量
- 使用 Lambda 表达式进行事件处理
- 静态 Lambda 的使用
- 理解自然类型

现在，让我们回顾并测试你对这些主题的理解。

## 理论概念

本节包含关于 C# 中 Lambda 表达式的理论问答。

### 理解 Lambda

**12.T1 什么是 C# 中的 Lambda 表达式？**

**答案：**

简单来说，Lambda 表达式是一种以不同形式编写且易于阅读的匿名方法。但什么是匿名方法，它为什么有用？顾名思义，匿名方法是一种没有名称的方法。在某些情况下，它们非常有用。例如，考虑这样一种情况：你使用委托指向一个方法，但该方法位于源文件的不同位置（或者，在极端情况下，位于不同的源文件中）。这种分离的代码难以理解、调试和维护。在这种情况下，匿名方法就很有帮助，因为你可以定义一个没有名称的“内联”方法来满足你的需求。

*Lambda* 这个名称来源于 Lambda 演算，它可以用来模拟图灵机。它的拼写使用希腊字母 lambda (λ)，但你的键盘上没有这个字母。因此，为了表示 Lambda 运算符，你使用符号 `=>`。该运算符的左侧指定输入参数（如果有），右侧指定一个表达式或语句块。`=>` 部分是右结合的，其优先级与 `=` 相同。在阅读包含 Lambda 运算符的代码时，你可以将 Lambda 运算符理解为“goes to”或“go to”或“arrow”或“become(s)”。例如，你将 `x => x + 5;` 读作“x goes to x+5”。类似地，你将 `(x, y) => x + y;` 读作“`x` 和 `y` go to `x+y`”。

**作者注：** C# 编译器可以将 Lambda 表达式转换为委托实例或表达式树。本书不会详细讨论 LINQ，但你已经学习了委托，并在第 10 章中看到了几个示例。因此，我们在此重点讨论委托实例。

注意

当 Lambda 表达式转换为委托类型时，结果取决于输入参数和返回类型。如果 Lambda 表达式没有返回类型，它可以转换为某个 `Action` 委托类型；如果它有返回类型，则可以转换为某个 `Func` 委托类型。

**12.T2 你能编写一个简单的程序来演示 Lambda 表达式的用法吗？**

**答案：**

为简单起见，我将向你展示一个简单的程序（参见演示 1），该程序使用多种方法计算两个整数（10 和 5）的和，如下所示：

- 在第一种方法中，你会注意到使用了普通方法（你已经熟悉）。你可以使用此方法计算 `int` 类型的和。
- 然后，我向你展示如何使用委托实例来完成此操作。
- 最后两段代码分别展示了匿名方法和 Lambda 表达式的使用。

每个程序段都产生相同的输出，这些选项让你可以选择在程序中使用哪种方法。为了更好地理解，请阅读代码中的注释。

**演示 1**


```csharp
Console.WriteLine(" 使用普通方法调用。");
int a = 10, b = 5;
Console.WriteLine(" 在不使用委托的情况下调用 Sum() 方法。");
Console.WriteLine($"{a} 和 {b} 的和为：{Sample.Sum(a, b)}");
// 使用内置委托
Func<int, int, int> del1 = Sample.Sum;
Console.WriteLine("\n 现在使用委托。");
Console.WriteLine("使用委托调用 Sum() 方法。");
Console.WriteLine($"{a} 和 {b} 的和为：{del1(a, b)}");
// 使用匿名方法（C# 2.0 起）
Console.WriteLine("\n 现在使用匿名方法。");
Sample.Mydel del2 = delegate (int x, int y) { return x + y; };
Console.WriteLine("使用匿名方法调用 Sum() 方法。");
Console.WriteLine($"{a} 和 {b} 的和为：{del2(a, b)}");
// 使用 Lambda 表达式（C# 3.0 起）
Console.WriteLine("\n 现在使用 Lambda 表达式。");
Func<int, int, int> del3 = (x, y) => x + y;
Console.WriteLine($"{a} 和 {b} 的和为：{del3(a, b)}");
class Sample
{
    public delegate int Mydel(int x, int y);
    public static int Sum(int x, int y)
    {
        return x + y;
    }
}
```

**输出**

运行此程序时，你将收到以下输出：

```
Using a normal method call.
Invoking the Sum() method without using a delegate.
The sum of 10 and 5 is 15
Using delegate now.
Invoking the Sum() method using a delegate.
The sum of 10 and 5 is 15
Using an anonymous method now.
Invoking the Sum() method using an anonymous method.
The sum of 10 and 5 is 15
Using lambda expression now.
The sum of 10 and 5 is 15
```

**分析：**

让我们回顾一下用于匿名方法和 Lambda 表达式的语句。在匿名方法的情况下，我使用了以下内容：

```
delegate (int x, int y) { return x + y; };
```

在 Lambda 表达式的情况下，我使用了以下内容：

```
(x, y) => x + y;
```

在大多数情况下，编译器在处理 Lambda 表达式时可以识别输入参数和返回类型。用编程术语来说，这被称为*类型推断*。尽管如此，在某些特殊情况下，你可能需要保留此类类型信息，以便编译器正确评估表达式。但这是一个简单的案例，即使你不提及输入参数的类型，编译器也能正确理解（在此上下文中，请注意委托声明）。

**要点提示**

Lambda 表达式可以接受一个或多个参数。你也可以使用不接受任何参数的 Lambda 表达式。

- 在前面的程序中，Lambda 表达式使用了多个参数。你已经看到，你可以将它们列在括号中，用逗号分隔，如下所示：`(x,y)=> x+y;`。
- 如果 Lambda 表达式只接受一个参数，你可以省略括号。例如，你可以使用 `(x)=> x*x;` 或 `x=>x*x;`。两者都能达到相同的目的。
- 最后，`() => Console.WriteLine("No parameter.");` 可以被视为一个没有任何参数的 Lambda 表达式的示例。

**12.T3 假设你有以下代码：**

```
class Sample2
{
    bool IsPositive1(int x) { return x > 0; }
}
```

**你能使用 Lambda 表达式编写等效的代码吗？**

**答案：**

以下代码使用 Lambda 表达式替换了普通方法 `IsPositive1`，如下所示：

```
class Sample2
{
    bool IsPositive2(int x) => x > 0;
}
```

**12.T4 什么是图灵机？**

**答案：**

简单来说：图灵机是一种抽象机器，它可以按照某些规则操作无限长记忆磁带上的符号。这条磁带被分成多个单元格，每个单元格可以包含一个符号（包括空白）。这台机器有一个“磁头”，可以在特定时刻读取这些符号。它是不同编程语言的数学基础。

### Lambda 表达式的类型

**12.T5 Lambda 表达式有哪些不同类型？**

**答案：**

Lambda 表达式分为两种类型，称为表达式 Lambda 和语句 Lambda。表达式 Lambda 以单个表达式出现，而语句 Lambda 包含一个语句块。因此，在语句 Lambda 的情况下，你可能会注意到使用了花括号、分号和 return 语句。语句 Lambda 可以包含任意数量的语句，但通常它们包含两到三个语句。

此外，在撰写本文时，你不能将语句 Lambda 用于表达式主体方法，但你可以在这些上下文中使用表达式 Lambda。文档 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/expression-trees/`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/expression-trees/) 也指出：

> *C# 编译器只能从表达式 Lambda（或单行 Lambda）生成表达式树。它无法解析语句 Lambda（或多行 Lambda）。*

**作者注：** 如果你在 Lambda 表达式中使用超过三行，可能会使理解复杂化，在这种情况下，你可以选择普通方法而不是 Lambda 表达式。此外，我排除了对表达式树的讨论，因为它是与 LINQ 相关的功能，但对 LINQ 的讨论超出了本书的范围。

**12.T6 什么是表达式？**

**答案：**

根据微软的说法，表达式可以是运算符和操作数的组合。它可以被计算为单个值、方法、对象或命名空间。表达式可以包括方法调用、带操作数的运算符、字面值（字面值是没有名称的常量值），或者仅仅是变量、类型成员、方法参数、命名空间或类型的名称。以下是表达式语句的一个简单示例：

```
int flag=1;
```

这里 `flag` 是一个简单名称，`1` 是字面值。字面值和简单名称是两种最简单的表达式类型。

### 限制

**12.T7 你能提到一些与 Lambda 表达式相关的限制吗？**

**答案：**

这里我从在线文档 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions) 中提及两个重要的限制：

- 如果跳转语句的目标在 Lambda 表达式块之外，则 Lambda 表达式不能包含 `goto`、`break` 或 `continue` 语句。如果跳转语句在 Lambda 表达式块之外，而目标在块内，这也是一个错误。
- Lambda 表达式不能直接从封闭方法中捕获 `in`、`ref` 或 `out` 参数。

你将在 12.P12 和 12.P13 中看到涵盖这些概念的代码片段。

对属性的讨论超出了本书的范围。但如果你熟悉它，微软希望你注意，由于 Lambda 表达式是通过底层委托类型调用的，但委托的 `Invoke` 方法不检查这些表达式上的属性，因此属性对这些表达式没有任何影响。

**12.T8 你能重载 Lambda 运算符吗？**

**答案：**

在撰写本文时，答案是否定的。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。


### 基本概念

**12.P1** 预测以下代码段的输出：

```
Console.WriteLine("***Experimenting lambda expressions with different parameters.***");
Action del1 = () => Console.WriteLine("Hello");
del1();
Func del2 = x => x * x;
Console.WriteLine($"Square of 9 is {del2(9)}");
Action del3 = (int x, int y) =>
{
    int sum = x + y;
    Console.WriteLine($"The sum of {x} and {y} is {sum}");
};
del3(10, 20);
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
***Experimenting lambda expressions with different parameters.***
Hello
Square of 9 is 81
The sum of 10 and 20 is 30
```

**补充说明：**

该程序向你展示了 lambda 表达式可以使用零个、一个或多个参数。

### 表达式主体成员

**12.P2** 你能编译以下代码吗？

```
Test test = new();
Console.WriteLine($"The sum of 5 and 10 is {test.CalculateSum1(5,10)}");
Console.WriteLine($"The sum of 25 and 100 is {test.CalculateSum2(25, 100)}");
class Test
{
    public int CalculateSum1(int a, int b)
    {
        int sum = a + b;
        return sum;
    }
    public int CalculateSum2(int a, int b) => a + b;
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
The sum of 5 and 10 is 15
The sum of 25 and 100 is 125
```

**解释：**

请注意，`CalculateSum1` 和 `CalculateSum2` 执行相同的操作。但第二个方法更简洁、更易读。表达式主体定义的一般语法如下：

```
member => expression
```

微软在 C# 6 中引入了方法和只读属性的表达式主体定义，并在 C# 7.0 中扩展了此功能。表达式主体定义可用于以下类型成员：方法、属性、构造函数、终结器和索引器。

**12.P3** 预测以下代码段的输出：

```
Console.WriteLine("---12.P3---");
class Test
{
    int CalculateSum(int a, int b) =>
    {
        int sum = a + b;
        return sum;
    }
}
```

**答案：**

你将收到包含许多错误消息的编译时错误。供你参考，我在此列出其中几个：

```
CS1525 Invalid expression term '{'
CS1519 Invalid token 'return' in class, record, struct, or interface member declaration
CS1519 Invalid token '{' in class, record, struct, or interface member declaration
```

**解释：**

用于定义非 lambda 方法的表达式语法不适用于语句 lambda。它只能用于表达式 lambda。

**12.P4** 预测以下代码段的输出：

```
Employee emp = new(1);
emp.Name = "Kevin Turner ";
Console.WriteLine($"{emp.Name} works in the {emp.Company} as an employee.");
Console.WriteLine($"His ID is {emp.Id}.");
Console.ReadKey();
class Employee
{
    readonly int empId=0;
    readonly string company = "XYZ company";
    string name = string.Empty;
    public Employee(int id) => empId = id;
    public string Company => company;
    public string Name
    {
        get => name;
        set => name = value;
    }
    public int Id
    {
        get => empId;
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
Kevin Turner works in the XYZ company as an employee.
His ID is 1.
```

**解释：**

你已经看到了表达式主体成员的使用，但你可以将此概念应用于属性、构造函数和终结器。在此程序中，你在构造函数、只读属性和读写属性中看到了此概念。为了便于你参考，请阅读以下代码段及其注释以了解发生了什么：

```
//  构造函数的常规实现。
//public Employee(int id)
//{
//    empId = id;
//}
//  以下代码展示了表达式主体构造函数
public Employee(int id) => empId = id; // 正确
//  只读属性的常见实现
//public string Company
//{
//    get
//    {
//        return company;
//    }
//}
//  只读属性。从 C#6.0 开始支持。
public string Company => company;
//  读写属性的常见实现
//public string Name
//{
//    get
//    {
//        return name;
//    }
//    set
//    {
//        name = value;
//    }
//}
//  从 C#7.0 开始，你可以对 get 和 set 访问器使用表达式主体定义
public string Name
{
    get => name;
    set => name = value;
}
```

### Lambda 表达式中的局部变量

**12.P5** 预测以下代码段的输出：

```
List numbers = new() { 12, 23, 37, 45, 52 };
Console.WriteLine("The list contains the following numbers:");
foreach (int number in numbers)
{
    Console.Write(number+"\t");
}
Console.WriteLine("\nFinding the numbers which are greater than 30.");
#region Using method call syntax
Console.WriteLine("\nUsing the method call syntax:");
IEnumerable numbersAbove30 = numbers.Where(x => x > 30);
foreach (int number in numbersAbove30)
{
    Console.WriteLine(number);
}
#endregion
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
The list contains the following numbers:
12      23      37      45      52
Finding the numbers which are greater than 30.
Using the method call syntax:
```

**解释：**

你可以在 lambda 表达式中使用局部变量，但该变量必须在作用域内。

在类似的程序中，你可以使用查询语法或方法调用语法。这里，我使用了带有 lambda 表达式的方法调用语法。如果你熟悉 LINQ 编程，你就会知道查询语法。通过使用它，你可以编写等效的代码来查找大于 30 的数字，如下所示：

```
#region Using the query syntax
var query = from num in numbers
            where num > 30
            select num;
Console.WriteLine("Using the query syntax now.");
foreach (int number in query)
{
    Console.WriteLine(number);
}
#endregion
```



### Lambda 表达式中的元组

**12.P6 你能预测以下代码段的输出吗？**

```
var input = Tuple.Create(1, 2.3);
Console.WriteLine("The input tuple is as follows:");
Console.WriteLine("First Element: " + input.Item1);
Console.WriteLine("Second Element: " + input.Item2);
Sample.DoubleMaker del =
(Tuple input) => Tuple.Create(input.Item1 * 2,
input.Item2 * 2);
var result = del(input);
Console.WriteLine("\nThe resultant tuple is as follows:");
Console.WriteLine("First Element: " + result.Item1);
Console.WriteLine("Second Element: " + result.Item2);
class Sample
{
internal delegate Tuple DoubleMaker(Tuple input);
static internal Tuple MakeDouble(Tuple input)
{
return Tuple.Create(input.Item1 * 2, input.Item2 * 2);
}
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
The input tuple is as follows:
First Element: 1
Second Element: 2.3
The resultant tuple is as follows:
First Element: 2
Second Element: 4.6
```

**解释：**

从 C# 7.0 开始，元组获得了内置支持。如果你不了解元组，让我为你简化说明。

要得到相同的结果元组，你可以像下面这样使用普通方法调用：

```
Console.WriteLine("\nUsing normal method call.");
result = Sample.MakeDouble(input);
Console.WriteLine("The resultant tuple is as follows:");
Console.WriteLine("First Element: " + result.Item1);
Console.WriteLine("Second Element: " + result.Item2);
```

这是如何工作的？注意该元组只有两个分量。你可以将这个元组传递给 `MakeDouble` 方法，从而得到一个元组，其中每个元素都是原始元组元素的两倍。这就是为什么你会看到以下方法（我在使用 lambda 表达式时并未使用此方法）：

```
static internal Tuple MakeDouble(Tuple input)
{
return Tuple.Create(input.Item1 * 2, input.Item2 * 2);
}
```

你可以看到，在元组内部，第一个分量是 `int` 类型，第二个分量是 `double` 类型。我将输入参数乘以 2，得到每个分量的两倍值，然后用另一个元组返回结果。由于我是从静态上下文中调用该方法，因此我将 `MakeDouble` 方法声明为静态的。

现在你知道了如何将元组与方法一起使用。那么，我们来理解如何将其与 lambda 表达式一起使用。在许多应用程序中，你会看到元组与内置委托（例如 `Func`、`Action` 等）以及 lambda 表达式一起使用。在 12.P7 中，你将看到在此上下文中使用 `Func` 委托。在本例中，你看到的是用户自定义委托的使用。

作为第一步，我在 `Sample` 类中声明了以下委托：

```
internal delegate Tuple DoubleMaker(Tuple input);
```

现在我已经有了这个委托。因此，我可以像下面这样使用 lambda 表达式：

```
Sample.DoubleMaker del =
(Tuple input) => Tuple.Create(input.Item1 * 2,
input.Item2 * 2);
```

如果你不使用命名分量，默认情况下，元组的字段会被命名为 `Item1`、`Item2`、`Item3`，依此类推。因此，要得到预期的结果，你可以使用以下代码行：

```
var result = del(input);
Console.WriteLine("\nThe resultant tuple is as follows:");
Console.WriteLine("First Element: " + result.Item1);
Console.WriteLine("Second Element: " + result.Item2);
```

**12.P7 预测以下代码段的输出：**

```
var input = Tuple.Create(1, 2.3);
Console.WriteLine("The input tuple is as follows:");
Console.WriteLine("First Element: " + input.Item1);
Console.WriteLine("Second Element: " + input.Item2);
Func, Tuple> del =
(Tuple input) => Tuple.Create(input.Item1 * 2,
input.Item2 * 2);
var result = del(input);
Console.WriteLine("\nThe resultant tuple is as follows:");
Console.WriteLine("First Element: " + result.Item1);
Console.WriteLine("Second Element: " + result.Item2);
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
The input tuple is as follows:
First Element: 1
Second Element: 2.3
The resultant tuple is as follows:
First Element: 2
Second Element: 4.6
```

**解释：**

你在 12.P6 中看到了等效的代码。唯一的区别是，这次你看到了内置 `Func` 委托的使用。



### 事件订阅

**12.P8 预测以下代码段的输出：**

```
Sender sender = new Sender();
EventHandler myEvent =
(object sender, EventArgs e) =>
Console.WriteLine("The flag is changed.");
Console.WriteLine("Registering the event.");
sender.MyIntChanged += myEvent;
Console.WriteLine("Setting the flag to 1.");
sender.Flag = 1;
Console.WriteLine("Setting the flag to 2.");
sender.Flag = 2;
Console.WriteLine("\nUnregistering the event.");
sender.MyIntChanged -= myEvent;
Console.WriteLine("Setting the flag to 3.");
sender.Flag = 3;
class Sender
{
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag= value;
OnMyIntChanged();
}
}
public event EventHandler? MyIntChanged;
public void OnMyIntChanged()
{
MyIntChanged?.Invoke(this, EventArgs.Empty);
}
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
Registering the event.
Setting the flag to 1.
The flag is changed.
Setting the flag to 2.
The flag is changed.
Unregistering the event.
Setting the flag to 3.
```

**解释：**

该程序演示了如何使用 lambda 表达式进行事件订阅。

**12.P9 预测以下代码段的输出：**

```
Sender sender = new Sender();
Console.WriteLine("Registering the event.");
// Using lambda expression as an event handler
// Bad practise
sender.MyIntChanged += (object sender, System.EventArgs e) =>
Console.WriteLine("The flag is changed.");
Console.WriteLine("Setting the flag to 1.");
sender.Flag = 1;
Console.WriteLine("Setting the flag to 2.");
sender.Flag = 2;
Console.WriteLine("\nUnregistering the event.");
// Unregistering now (it is a bad practise)
sender.MyIntChanged -= (object sender, System.EventArgs e) =>
Console.WriteLine("Unregistered event notification.");
Console.WriteLine("Setting the flag to 3.");
sender.Flag = 3;
class Sender
{
private int _flag;
public int Flag
{
get
{
return _flag;
}
set
{
_flag = value;
OnMyIntChanged();
}
}
public event EventHandler? MyIntChanged;
public void OnMyIntChanged()
{
MyIntChanged?.Invoke(this, EventArgs.Empty);
}
}
```

**答案：**

此代码展示了一种不良实践。以下是可能的输出：

```
Registering the event.
Setting the flag to 1.
The flag is changed.
Setting the flag to 2.
The flag is changed.
Unregistering the event.
Setting the flag to 3.
The flag is changed.
```

**解释：**

这是一个令人困惑的输出。为什么？请注意输出的最后一行。你可能会疑惑，为什么在取消订阅事件后，仍然看到了消息“The flag is changed”。原因在于，如果你使用以下代码行订阅事件：

```
sender.MyIntChanged += (object sender, System.EventArgs e) =>
Console.WriteLine("The flag is changed.");
```

然后，在之后的某个时间点，使用以下代码行取消订阅：

```
// Unregistering now (it is a bad practise)
sender.MyIntChanged -= (object sender, System.EventArgs e) =>
Console.WriteLine("Unregistered event notification.");
```

编译器并不能保证会取消订阅此事件。这就是为什么你应该遵循 12.P8 中展示的方法。

**注意事项**

你可能知道，在实际应用中为了避免内存泄漏，一旦订阅了某个事件，就应该在预期任务完成后取消订阅。你在 12.P8（良好实践）和 12.P9（不良实践）中看到了相关程序段。专家建议将匿名方法/lambda 表达式存储在一个委托变量中，然后将此委托添加到事件中。这样，你就可以对其进行跟踪，并在需要时正确地取消订阅事件。因此，一个常见的建议是：如果你确实需要在稍后的时间点取消订阅事件，就不应该使用匿名函数来订阅事件。

### 静态 Lambda

**12.P10 以下代码能否编译？**

```
Sample sample = new();
sample.del(97, 3);
class Sample
{
internal Action del = static (x, y) =>
Console.Write(x + y);
}
```

**答案：**

此代码可以在 C# 9 及更高版本中成功编译并运行。你将得到以下输出：

```

```

因此，如果你在 .NET Core 3.1（支持 C# 8.0）中运行此代码，将会看到许多错误，其中一个错误如下：

```
CS8400   Feature 'static anonymous function' is not available in C# 8.0\. Please use language version 9.0 or greater.
```

### 自然类型

**12.P11 以下代码能否编译？**

```
// Code Segment-1
Func del = (string s) => double.Parse(s);
double flag2 = del("23.4");
Console.WriteLine(flag2);
// Code Segment-2
var flag1 = (string s) => double.Parse(s);
Console.WriteLine(flag1("23.4"));
```

**答案：**

此代码可以成功编译并运行。这两个代码段将产生相同的输出。

```
23.4
23.4
```

**解释：**

实际上，lambda 表达式本身并没有类型。但 lambda 表达式的非正式“类型”指的是 lambda 表达式转换成的委托类型或 `Expression` 类型。微软（ [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions) ）指出：

> *从 C# 10 开始，lambda 表达式可以具有* ***自然类型*** *。*

> *编译器不再强制你为 lambda 表达式声明委托类型（例如* `Func<...>` *或* `Action<...>` *），而是可以从 lambda 表达式推断出委托类型。*

因此，在此示例中，编译器可以将代码段 2 中的 `Parse` 方法推断为 `Func<string, double>` 类型。



### 附加题

**12.P12 预测以下代码段的输出（该程序允许使用不安全代码）：**

```
Action del = new Test().SampleMethod;
del();
class Test
{
internal unsafe void SampleMethod()
{
int a = 10;
int* p = &a;
Console.WriteLine($"a={a}");
Console.WriteLine($"*p={*p}");
}
}
```

**答案：**

此代码将编译成功并输出以下内容：

```
a=10
*p=10
```

**12.P13 预测以下代码段的输出：**

```
Action del = () =>
{
int _flag = 10;
while (_flag < 15)
{
Console.WriteLine(_flag);
_flag++;
goto xx;
}
};
del();
xx: Console.WriteLine("Level xx");
```

**答案：**

此代码无法编译。你将收到以下错误：

```
CS0159   No such label 'xx' within the scope of the goto statement
```

**12.P14 预测以下代码段的输出：**

```
Func del = (x, int y) => (x > y) ? "Yes." : "No.";
string result=del(10, 7);
Console.WriteLine(result);
```

**答案：**

你将收到以下编译时错误：

```
CS0748   Inconsistent lambda parameter usage; parameter types must be all explicit or all implicit
```

**解释：**

你可以看到编译器无法推断类型。根据错误信息，以下是可能的修正方法：

```
Func del = (x, y) =>
(x > y) ? "Yes." : "No."; // 正确
```

或者，

```
Func del = (int x, int y) =>
(x > y) ? "Yes." : "No."; // 正确
```

在类型推断的上下文中，微软（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions)）提供了以下指导原则：

*   Lambda 必须包含与委托类型相同数量的参数。
*   Lambda 中的每个输入参数必须能够隐式转换为其对应的委托参数。
*   Lambda 的返回值（如果有）必须能够隐式转换为委托的返回类型。

**12.P15 预测以下代码段的输出：**

```
int a = 99;
Sample.Increment(ref a);
class Sample
{
public delegate int Mydel(int x);
public static void Increment(ref int a)
{
// 使用匿名方法
Mydel del = delegate (int x)
{
x = a;
return x + 1;
};
Console.WriteLine(del(a));
}
}
```

**答案：**

此代码无法编译。你将收到以下错误：

```
CS1628   Cannot use ref, out, or in parameter 'a' inside an anonymous method, lambda expression, query expression, or local function
```

如果你注释掉前面代码中的 `x=a;` 这一行，可以看到输出为 100。

