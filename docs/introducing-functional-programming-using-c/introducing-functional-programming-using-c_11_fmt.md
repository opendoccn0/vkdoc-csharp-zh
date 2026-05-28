# 9. 杂项主题

欢迎来到本书的最后一章！你已经了解了许多函数式编程概念，以及它们如何融入 C# 开发。毫无疑问，函数式编程是一个庞大的主题，还有更多内容需要学习。在前面的章节中，我旨在涵盖函数式编程的一些基本方面，以便你能够运用这些概念并编写出更好的程序。我相信我已经实现了这个目标。

那么为什么还要有这一章呢？我想总结一下前面章节中可能遗漏的任何主题。此外，其中一些主题无法在前面的章节中讨论，因为它们相互关联。让我们来探讨这些主题。

## 对函数式编程有用的特性

我们不能忽视 C# 主要是一种面向对象编程语言这一事实。本书前面的章节向你展示了 C# 也支持函数式编程。在本节中，我们将快速回顾一些对函数式编程有帮助的有用特性（和概念）。

### 委托和 Lambda 表达式

在 C# 中，委托和 Lambda 表达式是函数式编程的核心。因此，我在本书的许多示例和练习中都使用了内置委托（`Func` 和 `Action`）和 Lambda 表达式。特别是在第 1 章和第 2 章中，当讨论函数作为一等公民和高阶函数时，你已经看到了它们。这些概念对于函数式编程至关重要。

### 匿名方法

匿名函数的概念在 C# 2.0 中随匿名委托一同引入，但我并未使用它们。原因何在？因为有更好的替代方案，即 lambda 表达式。这些表达式在 C# 3.0 中被引入，你可以用它们来创建匿名函数。由于其简洁的语法，lambda 表达式比匿名委托更受欢迎。为了说明这一点，下面的程序同时使用了匿名委托和 lambda 表达式（我已将重要部分用粗体标出）：

```csharp
using static System.Console;
const int a = 1, b = 2;
// 使用匿名委托（C# 2.0 及以后版本）
WriteLine("使用匿名委托：");
Func<int, int, int> result1 = delegate (int x, int y) { return x + y; };
WriteLine($"{a}+{b}= {result1(a,b)}");
// 使用 lambda 表达式（C# 3.0 及以后版本）
WriteLine("使用 lambda 表达式：");
Func<int, int, int> result2 = (x, y) => x + y;
WriteLine($"{a}+{b}= {result2(a, b)}");
```

当你运行这个程序时，你将看到以下输出：

```
使用匿名委托：
1+2= 3
使用 lambda 表达式：
1+2= 3
```

你可以看到，每个代码段都产生了相同的输出，但与匿名委托相比，lambda 表达式提供了更简洁且更具表现力的代码。

相反，使用 `delegate` 运算符，你可以省略参数列表，并编写如下代码：

```csharp
Action sayHello = delegate { WriteLine("Hello, reader!"); };
sayHello();
```

这段代码同样可以产生以下输出：

`Hello, reader!`

类似地，以下代码：

```csharp
Action<string, int> sayWelcome = delegate { WriteLine("Welcome, reader!"); };
sayWelcome("abc",7);
```

产生输出：

```
Welcome, reader!
```

你可以看到，匿名方法可以转换为具有任意参数列表的委托类型。微软（[`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/delegate-operator`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/delegate-operator)）对此有如下说明：

> 这是 lambda 表达式不支持的匿名方法的唯一功能。在所有其他情况下，lambda 表达式是编写内联代码的首选方式。

### 扩展方法与 LINQ

除了委托和 lambda 表达式，我在本书中还广泛使用了扩展方法。它们在函数式编程中非常有用。

随便问一个 C# 开发者关于 LINQ 的问题。你很可能首先听到的是，它是 C# 中的一个函数式 API。当我讨论内置高阶函数时，我向你展示了 `Where` 函数的签名，它是一个扩展方法。`Select` 函数也是如此。

在第 7 章中，你了解到 LINQ 用户要么选择查询语法，要么选择方法语法。我选择了使用方法语法，并解释了这一选择背后的原因。如果你喜欢查询语法，你会使用 `select` 而不是 `Select`，使用 `where` 而不是 `Where`，等等。以下是一个展示两种方法的代码示例：

```csharp
List<string> names = new() { "Sam", "Jo","Bob" };
// 使用方法语法
var query2 = names
.Where(name => name.Length > 2)
.Select(name=>name);
// 使用查询语法
var query1 = from name in names
where name.Length > 2
select name;
```

进一步分析，你会发现无论你使用 `select` 查询还是 `Select` 函数，在这两种情况下，你都在使用扩展方法。

同时，它们的用途并不仅限于函数式编程。微软通过以下说明很好地总结了它们的重要性（参见 [`https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)）：

> 对于那些原始源代码不受你控制的情况，当派生对象不合适或不可能时，或者当功能不应暴露在其适用范围之外时，扩展方法是一个绝佳的选择。

这就是为什么你在许多情况下会倾向于使用扩展方法。但在使用它们之前，你必须记住以下几点：

*   如果扩展方法与类型中定义的方法（即你为其添加此方法的类型）具有相同的签名，则该扩展方法永远不会被调用。

*   扩展方法通过 `using` 指令引入作用域。但是，如果你在单个命名空间中有多个包含扩展方法的静态类，那么当你使用 `using` 指令时，它们都将被引入作用域。这意味着你可能会引入一些不必要的方法，从而导致这些方法被他人误用。

*   微软也通过以下说明向你发出警告（参见前面的链接）：

> 对于你实现的类库，不应使用扩展方法，以避免增加程序集的版本号。

C# 扩展方法是非常有用的编译器语法糖。例如，当在 `numbers.Where(predicate)` 中使用 LINQ 扩展方法时，实际编译的代码是 `Enumerable.Where(numbers, predicate)`。

同样重要的是要注意，在 CLR 层面，也会发生类似的事情：所有 C# 实例方法在 CLR 中都被像静态方法一样调用，接收 `this` 实例作为参数。例如，在 CLR 层面，`someObject.Method(a, b)` 被转换为 `Method(someObject, a, b)`。这是一个例子，说明了隐藏的参数复杂性如何使函数的使用更加自然和友好。

#### 问答环节

9.1 您提到 `someObject.Method(a, b)` 会被转换为 `Method(someObject, a, b)`。我该如何验证这一点？

ECMA-335（第 5 版）中说明如下：

> 与类型实例关联的方法要么是实例方法，要么是虚方法。当它们被调用时，实例方法和虚方法会传入该调用所操作的实例（称为 this 或 this 指针）。

> 实例方法与虚方法的根本区别在于实现方法的定位方式不同。实例方法通过指定一个类以及该类中的实例方法来调用。除了泛型类型的实例方法外，作为 this 传入的对象可以为 null（一个特殊值，表示未指定任何实例），也可以是继承自定义该方法的类的任何类型的实例。

你也可以通过编写一个简单的程序、编译它并查看 IL 代码来验证这一点。例如，考虑以下程序：

```csharp
using static System.Console;
Person.StaticMethod();
Person person = new();
person.InstanceMethod();
class Person
{
    public void InstanceMethod()
    {
        WriteLine("Invoked InstanceMethod().");
    }
    public static void StaticMethod()
    {
        WriteLine("Invoked StaticMethod().");
    }
}
```

IL 代码如图 9-1 所示。

![](img/603789_1_En_9_Fig1_HTML.png)

一个程序窗口的截图显示了 IL 代码。两个箭头指向代码：IL 0 0 0 0 call 和 IL 0 0 0 d callvirt。

图 9-1

IL 代码

请注意，实例方法使用了 `callvirt` 指令，而静态方法使用了 `call` 指令。`callvirt` 是做什么的？请参阅文档 [`https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.callvirt?view=net-7.0`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes.callvirt%253Fview%253Dnet-7.0)。你可以看到以下信息：

*   `callvirt` 指令在对象上调用一个后期绑定的方法。也就是说，方法的选择是基于 `obj` 的运行时类型，而不是方法指针中可见的编译时类。`callvirt` 可用于调用虚方法和实例方法。

*   `callvirt` 在调用方法之前，会从计算栈中弹出该对象及其关联的参数。如果方法有返回值，则在方法完成时将其推入栈中。在被调用方，`obj` 参数作为参数 0 访问，`arg1` 作为参数 1 访问，依此类推。

注意

要查看 IL 代码，你可以打开 VS 的开发人员命令提示符，输入 `ildasm`，然后按 Enter。ILDASM 窗口将打开，你可以将 `dll` 文件拖入其中。

### 类型推断

类型推断通常被视为 FP 特性而非 OOP 特性。你是否注意到本书不同代码段中使用了 `var` 关键字和 `new()` 表达式？例如，在第 1 章中，你看到了以下代码行：

```
List names = new() { "Sam", "Bob" };
```

而不是这样：

```
List names = new List(){ "Sam", "Bob" };
```

在第 8 章中，我使用了以下代码：

```
var seven = Option.Some(7);
```

而不是这样：

```
Option seven = Option.Some(7);
```

你可以看到，这些特性有助于编译器推断正确的类型。隐式类型局部变量（`var` 关键字）是在 C# 3 中引入的，目标类型 new 表达式是在 C# 9 中引入的。

### 导入静态成员

在本书中，你经常看到我使用以下代码行：

```
using static System.Console;
```

你在其他代码段中也看到过类似的语句。例如，在练习 8.​5 中，你看到了以下代码行：

```
using static Calculator;
using static IO;
```

这种语句允许我导入类的 `static` 成员。使用此功能，我可以避免进一步的限定。例如，我可以编写如下代码：

```
WriteLine("Some message.");
```

而不是这样：

```
Console.WriteLine("Some message.");
```

从 C# 10 开始，你可以将 `global` 修饰符添加到 using 指令中，以指示该 `using` 应用于项目中的所有文件。这里有一个示例：

```
global using static System.Math;
```

#### 问答环节

**9.2 我理解导入静态成员可以避免使用进一步的限定。但这在 FP 中如何提供帮助呢？**

FP 依赖于纯函数，以便你可以隔离地测试它们。通常，这些函数在 C# 函数库中作为静态方法实现。`using static` 语句可以帮助你轻松地使用这些库。

### 不可变性特性

你在第 3 章中看到了关于不可变性的详细讨论。在那里，你了解了不同类型的不可变性，例如外部不可变性、内部不可变性、浅层不可变性和冰棒不可变性。我从私有 setter 和只读属性开始讨论。你看到只能在构造函数内部为只读属性赋值。此特性促进了不可变性。

随后，我继续讨论了有用的特性，例如 `record` 类型、`with` 表达式和 `init` 访问器，这些特性自 C# 9.0 起可用。此外，如果你想使用不可变结构，你也可以使用 `readonly struct` 类型（C# 7.2 起）。

### 表达式体成员

考虑以下程序：

```
using static System.Console;
Employee emp = new("Kevin", "Smith");
WriteLine($"Employee name: {emp.FullName()}");
class Employee
{
    public string FirstName { get; }
    public string LastName { get; }
    public Employee(string firstName, string lastName)
    {
        FirstName= firstName;
        LastName= lastName;
    }
    public string FullName()
    {
        return $"{FirstName} {LastName}";
    }
}
```

这里没有什么神奇之处；执行此程序时，你会看到以下输出：

`Employee name: Kevin Smith`

但你可以使用表达式体定义来编写简洁的代码。表达式体定义具有以下语法：

```
member => SomeValidExpression
```

例如，你可以使用以下代码替换前面代码中的 `FullName()` 方法：

```
public string FullName => $"{FirstName} {LastName}";
```

请注意，与 lambda 表达式类似，这里没有使用 `return` 关键字。因此，现在你可以将前面的程序重构如下（注意粗体部分的变化）：

```
using static System.Console;
Employee emp = new("Kevin", "Smith");
WriteLine($"Employee name: {emp.FullName()}");
class Employee
{
    public string FirstName { get; }
    public string LastName { get; }
    public Employee(string firstName, string lastName)
    {
        FirstName= firstName;
        LastName= lastName;
    }
    public string FullName() => $"{FirstName} {LastName}";
}
```

注意点

在整个第 3 章中，你看到我以这种形式使用 `ToString()` 方法：

```
public override string ToString() =>  $"Name: {Name}, ID: {Id}";
```

最后，我向你展示了如何使用表达式体方法。此外，C# 还支持表达式体属性和构造函数。以下是一个典型示例供你参考（我已将重要更改标记为粗体）：

```
class Employee
{
    public string FirstName { get; }
    public string? LastName { get; }
    public Employee(string firstName) =>
        FirstName = firstName;
    public Employee(string firstName, string lastName)
    {
        FirstName = firstName;
        LastName = lastName;
    }
    public string FullName => $"{FirstName} {LastName}";
}
```

请记住，对于表达式体构造函数，微软（参见 [`https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/expression-bodied-members`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/expression-bodied-members)）指出：

> *构造函数的表达式体定义通常由单个赋值表达式或方法调用组成，用于处理构造函数的参数或初始化实例状态。*

这就是为什么你可能会注意到在表达式体构造函数中没有使用 `lastName`。如果你编写类似以下代码：

```
// 无效代码
public Employee(string firstName, string lastname) =>
{
FirstName = firstName;
LastName=lastName;
}
```

你将看到编译时错误。

如果需要使用多个参数，如何运用表达式体构造函数？答案是你可以使用一行方法调用来设置参数。但这不是推荐的方法。示例如下：

```
// 不推荐的方法
public Employee(string firstName, string lastname) =>
SetName(firstName, lastname);
void SetName(string firstName, string lastName)
{
FirstName = firstName;
LastName = lastName;
}
```

相反，你可以像下面这样使用元组解构：

以下是一个示例解决方案（注意粗体中的重要更改）：

```
class Employee
{
public string FirstName { get; set; }
public string LastName { get; set; }
// 更好的方法
public Employee(string firstName, string lastname) =>
(FirstName, LastName) = (firstName, lastname);
public string FullName => $"{FirstName} {LastName}";
}
```

#### 问答环节

**9.3 表达式体成员如何帮助我进行函数式编程？**

函数式编程使用许多简单的单行函数。之后，你将这些函数组合起来。表达式体成员帮助你以简洁且可读的形式编写这些简单函数。

### 局部函数

C# 允许你在另一个函数内部定义函数。在讨论相关好处之前，让我们先看看以下包含两个局部函数 `MakeDouble` 和 `MakeSquare` 的代码：

```
class Circle
{
public Circle(double radius)
{
Radius = radius;
}
public double Radius { get; }
public double GetCircumference()
{
static double MakeDouble(double value) => 2 * value;
return 3.14* MakeDouble(Radius);
}
public double GetArea()
{
static double MakeSquare(double value) => value * value;
return 3.14 * MakeSquare(Radius);
}
}
```

这是一个刻意设计的示例，但它完美地展示了局部函数的用法。

#### 问答环节

**9.4 局部函数如何帮助我进行函数式编程？**

函数式编程使用大量简单函数，而局部函数正是简单函数。你可以通过将业务逻辑分离到这些局部函数中来重构复杂函数，从而提高代码可读性。

你可能也会同意，要理解复杂代码，命名函数通常比匿名函数是更好的选择。

如果你从另一个函数中提取一个函数但没有将其设为局部函数，会发生什么？在调用/使用之后，它可能会成为孤儿函数并游离在 API 中。因此，最好使用局部函数而不是创建那些孤儿函数。

此外，微软（[`https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/local-functions`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/local-functions)）指出：

> *局部函数使你的代码意图清晰。任何阅读你代码的人都能看到该方法只能由包含它的方法调用。对于团队项目，它们还能防止其他开发者错误地从类或结构中的其他地方直接调用该方法。*

### 元组

C# 允许你轻松创建和使用元组。从 C# 7 开始，使用元组变得更加容易。利用元组，你可以将多个数据元素组合成一个简单的数据结构。例如，请看以下代码（为了更好的对齐，我在这段代码中使用了原始字符串字面量，这是 C# 11 的一个特性）：

```
(int,double,string) tuple = (3,7.5, "hello");
WriteLine($"""
1st element: {tuple.Item1}
2nd element: {tuple.Item2}
3rd element: {tuple.Item3}
""");
```

这段代码将产生以下输出：

```
1st element: 3
2nd element: 7.5
3rd element: hello
```

像往常一样，你可以使用 `var` 关键字，而不是显式地提及元组元素的类型 `(int,double,string)`。

问题是，如果你有多个具有相似数据类型的元素，这种语法会很不方便。随着 C# 中 `ValueTuple` 的引入，这个问题得到了解决。现在，你可以编写如下代码：

```
(string fName, string lName) fullName= ("Sumit", "Jain");
WriteLine($"First name: {fullName.fName} Last name:
{fullName.lName}");
```

显然，这段代码降低了复杂性，并且可读性更强。

让我们分析 `ValueTuple` 的另一个用例。以下代码（参见 `Circle` 类型中的 `GetDetails` 函数）演示了一个典型的用例，即从函数中返回多个值：

```
class Circle
{
static internal (double perimeter,double area) GetDetails(double radius)
{
return (2 * 3.14 * radius, 3.14 * radius * radius);
}
}
```

除了使用方法，你还可以使用具有有意义名称的属性来提高代码可读性。这里有一个示例供你参考（参见 `Details` 属性）：

```
class Circle2
{
public double Radius { get; set; }
public (double Circumference, double Area) Details =>
(2 * 3.14 * Radius, 3.14 * Radius * Radius);
}
```

元组是一个大话题，我建议你多了解一些。

#### 问答环节

**9.5 使用元组有哪些好处？**

简而言之，元组提供了以下好处：

*   你可以从函数中返回多个值，而无需使用 `out` 参数。

*   你可以通过单个参数向函数传递多个值。

*   你可以临时保存一些值，而无需创建专用类型。这一点很重要，因为函数式编程使用了许多小函数。在将这些返回值传递给另一个函数之前，你可能需要临时保存它们。

**9.6 在一些技术讨论中，开发人员有时说元组是值类型。在另一些讨论中，他们又说元组是引用类型。我对此感到困惑。你能解释一下吗？**

你可能对 C# 中的 `ValueTuple` 和 `Tuple` 感到困惑。你已经看到，新引入的 `ValueTuple`（它是一个 `struct`）允许你使用有意义的元素名称，而旧的 `Tuple` 类则无法做到这一点。此外，它们之间还有一些重要的区别。微软（参见 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples)）总结了以下几点：

> *C# 元组由 System.ValueTuple 类型支持，与由 System.Tuple 类型表示的元组不同。主要区别如下：*

*   `System.ValueTuple` 类型是值类型。`System.Tuple` 类型是引用类型。

*   `System.ValueTuple` 类型是可变的。`System.Tuple` 类型是不可变的。

*   `System.ValueTuple` 类型的数据成员是字段。`System.Tuple` 类型的数据成员是属性。

### 模式匹配

模式匹配帮助你测试一个表达式，以确定它是否满足某些特征。函数式编程喜欢在不同场景中经常使用这种技术。这里我包含了一些示例。

**示例 1：**

在第 8 章中，我使用了以下代码：

```
static Option Test5(string? input)
{
return input is not null? input: null;
}
```

这里我使用了“非”模式来检查 `null` 输入。

## 示例 2：

考虑以下程序，它尝试将可为空的值类型转换为其基础类型：

```
using static System.Console;
int? maybe = 25;
string testResult= maybe is int value ?
$"The 'maybe' holds the value: {value}" :
"The nullable int 'maybe' doesn't hold a value";
WriteLine(testResult);
```

运行此程序后，你将看到以下输出：

```
The 'maybe' holds the value: 25
```

示例 2 也检查了空值。示例 1 和示例 2 都代表了模式匹配的常见场景。

## 示例 3：

考虑以下程序。此示例测试变量 `person1` 和 `emp1` 是否匹配给定的类型（`Employee`）。

```
using static System.Console;
Person person1 = new() { Name = "John" };
Person person2 = new Employee { Name = "Bob", ID = 1 };
var result1 = person1 is Employee e1
? $"{e1}"
: $"{person1} is not an employee";
WriteLine(result1);
var result2 = person2 is Employee e2
? $"{e2}"
: $"{person2} is not an employee";
WriteLine(result2);
class Person
{
public string Name { get; set; }
public override string ToString() => $"{Name}";
}
class Employee:Person
{
public int ID { get; set; }
public override string ToString() =>
$"{Name} is an employee with ID: {ID}";
}
```

运行此程序后，你将看到以下输出：

```
John is not an employee
Bob is an employee with ID: 1
```

## 示例 4：

示例 3 可以使用 `switch` 表达式进行简化。例如，如果你将以下代码段：

```
var result1 = person1 is Employee e1
? $"{e1}"
: $"{person1} is not an employee";
WriteLine(result1);
var result2 = person2 is Employee e2
? $"{e2}"
: $"{person2} is not an employee";
WriteLine(result2);
```

替换为使用 `switch` 表达式的以下代码，你将得到相同的输出：

```
var result3=CheckPattern(person1);
WriteLine(result3);
var result4=CheckPattern(person2);
WriteLine(result4);
// Switch 表达式
string CheckPattern(Person p) => p switch
{
Employee e => $"{e}",
_ => $"{p} is not an employee"
};
```

除了这些测试之外，你还可以比较离散值、测试关系模式、列表模式（C# 11 的一个特性）等等。我鼓励你阅读 [`https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/pattern-matching`](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/functional/pattern-matching) 上的在线文档，以了解更多关于模式匹配的信息。

我们已经快速回顾了一些有助于你编写函数式代码的有用 C# 特性。让我们继续下一个主题。

## 重新审视 Option<T>

我在第 7 章讨论了绑定模式，在第 8 章讨论了`Option<T>`类型。这两章内容都很丰富。在讨论单子之前，我将先结合`Option<T>`来讨论绑定模式。

请先完成上一章中的练习 8.​5，再继续阅读。在该练习中，你将绑定模式应用于两个返回类型为`<Exception,int>`的方法。现在我们将使用`Option<T>`。因此，我们需要进行如下必要的修改（关键修改以粗体显示）：

```
/// 
/// 验证用户输入
/// 
public static Option ParseInput(string input)
{
bool flag = int.TryParse(input, out int initialNumber);
return !flag
? Option.None
: initialNumber;
}
/// 
/// 检查整数是否为非负数
/// 
public static Option CheckNonNegativity(int input)
{
return input .None
: input;
}
```

让我问你一个问题：你能编写一个程序，将这些方法链式调用，以便既能处理异常情况，又能显示有效的输入吗？你已经看到`Either`类型有一个`Bind`方法。`Option<T>`也有一个同名的方法，你可以在这里使用它。但在使用那个内置方法之前，让我们先尝试用自定义方法来解决这个问题。这可以帮助你理解（并回顾）绑定模式的概念。

第 7 章中的问答 7.​8 向你展示了绑定模式的一般签名，如下所示：

```
Bind:(C,T->C)->C
```

让我们将`C`替换为`Option`，以理解`Option<T>`的绑定模式。

```
Bind(for Option):(Option,T->Option)->Option
```

这是什么意思？这个`Bind`函数接收一个`Option<T>`和一个返回`Option`的函数（`Option<R>`），并将该函数应用于`Option<T>`的内部值。

对于`Option<T>`类型，其可能的状态是`Some`和`None`。`Some`状态表示存在有效值，而`None`则表示相反的情况（相当于返回`null`）。

因此，我可以编写以下扩展方法（`BindWith`）：

```
public static Option BindWith(
this Option container,
Func> f)
{
return container.Match(
Some: x => f(x),
None: () => Option.None);
}
```

现在，以下代码可以正常工作：

```
var input = GetUserInput(); // 获取用户输入
Validate(input);
```

其中`Validate`函数定义如下：

```
public static void Validate(string input)
{
ParseInput(input)
.BindWith(CheckNonNegativity)
.Match(
Some: x => WriteLine($"太棒了。输入了一个有效的数字：{x}"),
None: () => WriteLine($"您没有输入一个正数（或有效数字）。")
);
}
```

虽然这可以解决问题，但`BindWith`函数的泛型版本会是更好的解决方案。因此，让我们尝试以下实现：

```
// 泛型版本
public static Option GenericBindWith(
this Option container,
Func> f)
{
return container.Match(
Some: x => f(x),
None: () => Option.None);
}
```

现在，你可以将前面代码段中的`BindWith`替换为`GenericBindWith`。这次你的程序将能够编译并运行。

### Bind 函数

但如果`Option<T>`有一个内置的`Bind`方法，就没有必要使用自定义的扩展方法了。让我们改用内置方法，如下所示：

```
//
// 摘要：
// 单子绑定操作
[MethodImpl(MethodImplOptions.AggressiveInlining)]
[Pure]
public Option Bind(Func> f)
{
if (!isSome)
{
return default(Option);
}
return f(Value);
}
```

# 作者注

你可以很容易地猜到`isSome`是一个布尔值。它被定义为`internal readonly bool isSome;`。

和往常一样，你可以将前面代码中的`GenericBindWith`函数替换为 language-ext 库的内置函数`Bind`，如下所示：

```
var input = GetUserInput(); // 获取用户输入
Validate(input);
```

其中`Validate`函数定义如下：

```
public static void Validate(string input)
{
ParseInput(input)
.Bind(CheckNonNegativity)
.Match(
Some: x => WriteLine($"太棒了。输入了一个有效的数字：{x}"),
None: () => WriteLine($"您没有输入一个正数（或有效数字）。")
);
}
```

注意

你可以从 Apress 网站下载`Demo_BindPatternWithOption`项目，查看使用了所有三种不同变体（`BindWith`、`GenericBindWith`和`Bind`）的完整程序。

你可以看到，`ParseInput`和`CheckNonNegativity`这两个函数具有相同的返回类型：`Option<int>`。假设你将`CheckNonNegativity`函数的返回类型从`Option<int>`改为`Option<NonNegativeInteger>`，其中`NonNegativeInteger`类型定义如下：

```
public class NonNegativeInteger
{
public int Number { get; }
public NonNegativeInteger(int number)
{
// 我们不允许任何负数
Number = number >= 0 ? number : 0;
}
public override string ToString()
{
return Number.ToString();
}
}
```

现在我问你一个问题：你能使用`Bind`函数将`ParseInt`和`CheckNonNegativity`链式调用吗？我希望你思考一下。否则，请从 Apress 网站下载`Demo_BindPatternWithOption2`项目，查看一种可能的实现。该程序将向你展示，尽管`ParseInput`返回`Option<int>`，而`CheckNonNegativity`返回`Option<NonNegativeInteger>`，你仍然可以使用`Bind`函数将这些方法链式调用。

## Return 函数

现在让我们测试另一段代码，如下所示：

```
using LanguageExt;
using static System.Console;
var option = Option.Some(125);
WriteLine(option);
WriteLine(option.GetType());
```

你能预测输出结果吗？这很简单。你将看到以下输出：

```
Some(125)
LanguageExt.Option`1[System.Int32]
```

`Some`函数将一个`int`转换为`Option<int>`。换句话说，这个函数将普通值`125`提升为`Some(125)`。流行的函数式语言 Haskell 将这种类型的函数称为**Return**函数。面向对象开发者经常对这个术语感到困惑，因为对他们来说，`return`默认总是一个关键字。这个函数还有其他标准名称吗？谢天谢地，有的。它也被称为**Unit**函数。所以，你可以使用你喜欢的名称。

现在我们可以为`Return`（或`Unit`）函数定义一个通用签名，如下所示：

```
Return(or, Unit): T->C
```

## 介绍单子

一本关于函数式编程的书如果不讨论单子，就不能算完整。**单子**是一种同时具有`Return`函数和`Bind`函数的类型。你已经看到`Option<T>`有一个`Return`函数。你也看到`Option<T>`有一个`Bind`函数。因此，`Option<T>`是一个单子。你在上一章中已经看到了`Either<L,R>`类型。这是单子的另一个例子。

对于面向对象开发者来说，将单子与设计模式联系起来可能会有所帮助。Eric Lippert 在他出色的博客文章（[`https://ericlippert.com/2013/02/25/monads-part-two/#more-464`](https://ericlippert.com/2013/02/25/monads-part-two/%2523more-464)`)`）中说道：

> *“单子模式”是一种针对类型的设计模式，而“单子”是使用该模式的一种类型。*

### 定义

为了方便起见，我们来定义一下单子。单子是一种类型 `C<T>`，它包含以下函数：

```
Return（也称为 Unit）：T->C
Bind：（C，T->C）->C
```

注意，`Return` 函数接收一个普通类型，并将其提升（或放大）为一个“包装”类型。`Bind` 函数则接收这个“包装”类型，并保持这种“放大”效果。

稍后你将了解到，一个正确的单子需要遵循三条基本法则（称为**单子律**）。Haskell 大量使用了单子。让我们从中学习一些额外的信息（[`https://wiki.haskell.org/All_About_Monads#What_is_a_monad.3F`](https://wiki.haskell.org/All_About_Monads%2523What_is_a_monad.3F)），如下所示：

> *任何具有 return 和 bind 操作符，并满足三条单子律的类型构造器都是一个单子*。

这三条法则是什么？这些单子律通常被称为**左单位元**、**右单位元**和**结合律**。

### 数学背景

如果你从数学背景来分析单子律，理解起来会很容易。例如，在数学中，设 (`S, ops`) 是一个集合 `S`，并配备了一个二元运算 `ops`。那么 `S` 中的一个元素 `e` 被称为：

*   一个**左单位元**，如果对于所有 `S` 中的 `s`，有 `e ops s = s`

*   一个**右单位元**，如果对于所有 `S` 中的 `s`，有 `s ops e = s`

为了说明，考虑正整数集合和加法运算。你可以看到以下情况：

```
0+1=1
0+2=2，
0+3=3 等等。
```

所以，**对于正整数和加法运算，0 是一个左单位元**。类似地，我们有：

```
1+0=1
2+0=2
3+0=3 等等。
```

**对于正整数和加法运算，0 也是一个右单位元。**

最后，在**结合律**的情况下，重新排列表达式中的括号不会改变结果。例如，请看以下内容：

```
(1+2)+3=1+(2+3)
```

### 单子律

Haskell 是如何定义这些法则的（参见 [`https://wiki.haskell.org/Monad_laws`](https://wiki.haskell.org/Monad_laws)）？要成为一个正确的单子，`return` 和 `>>=` 函数必须按照三条法则协同工作，如下所示：

```
左单位元：return a >>= h ≡  h a
右单位元：m >>= return ≡ m
结合律：(m>>=g)>>= h ≡ m >>= ( \x -> g x >>=  h)
```

这里，**p ≡ q** 仅仅意味着你可以用 q 替换 p，反之亦然，并且程序的行为不会改变：p 和 q 是等价的。

#### 理解 Haskell 符号

如果你是第一次看到这些 Haskell 符号，理解这些规则会很困难。让我为你简化一下。

*   这里的 `>>=` 表示 `Bind`。类似于加法运算符 (+)，可以将其视为一个二元运算符。Haskell 符号 **m>>f** 表示你将函数 `f` 应用于单子实例 `m`。这相当于在 C# 中写成 `m.Bind(f)`。

*   在 Haskell 中，`return` 是一个接收参数并返回单子值的函数。为了确认这一点，请看 Haskell 中的以下函数声明：

    `return :: Monad m => a -> m a`

*   `\x -> f x` 表示匿名（lambda）函数。因此，表达式 `(\x -> f x >>= g)` 相当于写成：

    `x=>f(x).Bind(g)`

#### 面向 C# 开发者的单子律

让我为 C# 开发者以更好的方式表示这些单子律（在重写单子律时，我喜欢用 f 和 x 代替 h 和 a）。

*   **Return(x).Bind(f) == f(x)**

    这条法则说明，首先对 x 应用 `Return`，然后对结果应用 `Bind` 到函数 f，这等价于直接将 f 应用于 x。换句话说，**Return 是 Bind 的左单位元**。

*   **m.Bind(Return)== m**

# 单子律

这条法则说明，如果你对单子值 `x` 绑定 `Return` 函数，你将得到 `x`。`Bind` 解包该值，然后对其应用 `Return`。换句话说，`Return` 也是 `Bind` 的右单位元。

*   `m.Bind(f).Bind(g) == m.Bind(x => f(x).Bind(g))`

`Bind` 本质上是结合的。你可能会困惑：为什么结合律要写成这样？理想情况下，在 Haskell 符号中，它应该写成如下形式：

```
(m >>= f) >>= g ≡ m >>= (f >>= g)
```

但仔细看看等式的右侧。`Bind` (`>>=`) 期望左操作数是一个单子值，而 `f` 是一个函数，不是单子值。因此，从语法上讲，`f >>= g` 是错误的。但请注意，`f` 可以展开为 lambda 形式 `\x -> f x`，因此你可以将右侧重写如下：

```
m >>= (\x -> f x >>= g)
```

这就是为什么结合律被表示为以下形式：

```
(m >>= f) >>= g ≡ m >>= (\x -> f x >>= g)
```

现在你明白了，在结合律的情况下，以下等式应该成立：

```
(m.Bind(f)).Bind(g) == m.(Bind(f).Bind(g))
```

在等式的右侧，将 `f` 替换为 `x => f(x)`，我们可以写成：

```
m.(Bind(f).Bind(g)) == m.(Bind(x => f(x)).Bind(g))
```

通过移除等式两侧多余的括号，这条法则可以进一步简化为：

```
m.Bind(f).Bind(g) == m.Bind(x => f(x).Bind(g))
```

现在你的任务是测试一个单子是否真正满足这些单子律。我把这个练习留给你（如果你无法解决这个问题，请参考问题 E9.7 的解决方案）。

## 链式调用多参数函数

请看结合律的右侧。我将 `f` 展开为其 lambda 形式。这次，也展开 `g`。所以，`m.Bind(x => f(x).Bind(g))` 变成了：

```
m.Bind(x => f(x).Bind(y => g(y)))
```

注意，这次 `g` 可以同时访问 `x` 和 `y`。这允许你也能处理多参数函数。例如，在下面的程序中，`square` 函数处理单个参数，而 `multiply` 函数处理多个参数。尽管如此，我仍然可以使用 `Bind` 函数将它们链式调用。这是一个示例程序，其中每一步的中间值都通过注释显示：

```csharp
using LanguageExt;
using static System.Console;
Func<Option<int>, Option<int>> square = x => x * x;
Func<Option<int>, Option<int>, Option<int>> multiply = (x, y) => x * y;
// 传递多个参数
var result = Option.Some(3)  // Some(3)
    .Bind(x => square(x)  // Some(9)
    .Bind(y => multiply(x, y)));   // Some(3*9)
WriteLine(result); // Some(27)
```

请注意，你可以通过使用局部函数使代码更具可读性。例如，你可以将前面代码段中的以下几行：

```csharp
Func<Option<int>, Option<int>> square = x => x * x;
Func<Option<int>, Option<int>, Option<int>> multiply = (x, y) => x * y;
```

替换为以下几行，并得到相同的输出：

```csharp
Option<int> square(int x) => x * x;
Option<int> multiply(int x, int y) => x * y;
```

你现在应该理解了单子的基本概念。请记住，单子的概念是一个很大的主题。如果你有兴趣了解更多，可以访问在线 Haskell wiki 页面（[`https://wiki.haskell.org/All_About_Monads#The_three_fundamental_laws`](https://wiki.haskell.org/All_About_Monads%2523The_three_fundamental_laws)）。我还推荐 Eric Lippert 的一系列博客文章（[`https://ericlippert.com/category/monads/`](https://ericlippert.com/category/monads/)）。Enrico Buonanno 的《C# 函数式编程》一书也是另一个不错的资源。

## 最终建议

在我结束本章之前，我想分享一些个人观点，这些观点不限于函数式编程。在你开始为下一个实际应用程序编写代码之前，可以留意一下它们。

### 命令查询分离

在第 6 章中，你了解了“函数式核心，命令式外壳”模式。通过这种模式，你将函数式代码（业务逻辑）与命令式 I/O 代码分离开来。请记住，根据代码的性质进行分离是一个好主意。例如，你可能听说过*命令查询分离*（CQS）。这个术语由 Bertrand Meyer 在其颇具影响力的著作 *《面向对象软件构造》* 中提出。让我们看看什么是命令和查询。

*   *查询*返回结果。它们没有副作用。
*   *命令*改变系统的状态，但不返回值。

你可以将这些命令视为改变器或简单的修改器。维基百科（[`https://en.wikipedia.org/wiki/Command%E2%80%93query_separation`](https://en.wikipedia.org/wiki/Command%25E2%2580%2593query_separation)）对此解释道：

> *它（CQS）规定每个方法要么是一个执行动作的命令，要么是一个向调用者返回数据的查询，但不能两者皆是。换句话说，提出一个问题不应改变答案。*

显然，这条规则有一些例外，但总的来说，将命令与查询分离是一个好主意！请注意，CQS 关注的是面向对象编程中的方法。但你知道，方法本质上就是函数。因此，当你在函数式编程中设计函数时，可以牢记这一点。

### 学习设计模式与反模式

设计模式能帮助你编写更好的代码，并更好地理解专业人士编写的代码。我写过几本关于设计模式的书，并且深信一旦你掌握了它们，你会对自己的编码能力更有信心。同时，你也能更好地组织你的代码。

学习设计模式对于优秀的程序员至关重要。为什么？从很高的层面来看，它们能加速你的开发过程。经验丰富的开发者知道如何通过简单地复用已有的概念来减少未来的工作量。设计模式正是解决这类问题，并为所有开发者提供一个通用平台。你可以将它们视为该领域专家的经验记录。

学习反模式也同样重要。为什么？反模式不仅警告常见的错误，还会提出更好的解决方案。其中一些解决方案起初可能并不吸引人，但从长远来看，它们能节省你的时间、精力和声誉。

### 不要让失败阻止你

我喜欢向伟人学习，因为很多建议是普适的。其中一条建议是：除非你接受它，否则没有失败是真正的失败。作为软件开发人员，我们不断开发新的功能或特性。当测试团队验证它们时，你可能会看到许多测试用例没有通过。例如，如果一个测试套件包含 100 个测试用例，结果可能显示**通过、通过、失败、通过、失败、失败、失败、通过、失败、失败，等等**。这非常自然。但我发现人们通常只喜欢看到“通过”，而不喜欢看到失败。你需要做的就是逐个修复失败。通常，修复一个地方可以解决其他地方的许多问题。事实上，如果我在初始开发中没有看到任何测试失败，我会怀疑测试套件的强度。你不应忘记这个残酷的事实：你的工作是生产高质量的软件，而不是编写能通过测试套件中每个测试的代码。

请看计算机科学先驱 Edsger W. Dijkstra 的以下名言（参见 [`https://www.goodreads.com/quotes/506689-program-testing-can-be-used-to-show-the-presence-of`](https://www.goodreads.com/quotes/506689-program-testing-can-be-used-to-show-the-presence-of)）：

> *程序测试可以用来证明 bug 的存在，但永远无法证明它们不存在！*

所以，不要让失败阻止你。从中学习，认识到错误，并尝试正确地修复它们。

### 我需要多少函数式代码？

医生使用不同的药物治疗疾病。医生也可以为不同的患者调整剂量。作为开发者，你可以使用不同的编程语言来构建应用程序。根据需求标准，你也可以决定使用多少函数式代码（或命令式代码）。这就是为什么在第 1 章中我告诉你，你可以选择最适合你需求的方法（或混合使用多种方法）。

## 函数式编程的应用

C# 日益流行。它被用于许多领域，如 Web 开发、游戏开发、云应用和 Android 开发。同时，函数式编程并不局限于学术界；它在软件行业中也越来越受欢迎。你可能已经注意到，像 Haskell 和 F# 这样的函数式语言也在快速发展。

你现在已经了解了函数式编程的基础知识。你也了解`C#`。由于`C#`支持函数式编程，你可以在所有使用`C#`的领域中展示你的技能。事实上，通过结合这两个概念，你可以构建强大的应用程序。特别是在多线程环境中，通过提供对并行的支持，你可以将你的编码能力提升到一个新的水平。

## 未来之路

恭喜你！你已经读到了本书的结尾。任何人都可以开始一段旅程，但只有少数人能用心完成它。你是那些拥有非凡能力成功走完全程的少数人之一。我希望你享受了这次学习体验。请重温书中的讨论、示例、实现和问答环节，以更清晰地理解这些主题。

如果你想知道接下来该做什么，让我告诉你我在使用`C#`进行函数式编程方面的经历。

我在 2005-2006 年开始使用`C#`，并在 2009 年加入惠普后经常使用它。大部分时间我都在使用`Java`和`C#`。你可以很容易地推断出，我的主要关注点是面向对象编程，而不是函数式编程。因此，当我决定写这本书时，我需要学习很多东西。为什么？作为一个面向对象编程爱好者，我遵循着特定的思维模式，并试图以命令式的方式解决每个问题。但“函数式思维方式”是相当不同的。改变你的思维模式比学习新的语法或规则要困难得多。这就是为什么我建议你不要操之过急。如果你有面向对象编程背景，你需要对函数式编程保持耐心。记住，真正的学习来自于持续的练习。

一旦我熟悉了函数式编程，我就开始阅读更多关于这个主题的书籍和文章。同时，我报名参加了不同的在线课程，以确保我没有遗漏重要的主题。我尽最大努力简化这些材料，使你的学习体验既轻松又愉快。这就是为什么我建议你在完成本书后，去阅读我在附录中提到的材料。那些书籍、课程和文章对我很有帮助，我相信它们对你同样有效。

最后，你已经知道，尽管`C#`支持一些函数式编程特性，但它主要是一种面向对象编程语言。用`C#`编写的大多数代码依赖于面向对象编程，而非函数式编程。`F#`则相反；它主要是一种具备面向对象编程能力的函数式编程语言。它从一开始就是为函数式编程而设计的，因此使用诸如柯里化、默认不可变性、模式匹配、高阶函数、可区分联合等技术要自然得多。它的文化围绕函数式编程展开，因此使用它将帮助你培养“函数式思维方式”。`F#`也是一种强大的语言，易于学习，并得到微软的专业支持。由于`C#`和`F#`都是`.NET`语言，它们可以互操作。当`C#`开发者旨在他们熟悉的环境中使用函数式编程范式进行编码时，这一点非常有用。

感谢你选择这本书。祝你编码愉快！

## 练习

E9.1 你能预测以下代码的输出吗？

```
using LanguageExt;
using static System.Console;
var option = Option.Some(15);
var result = option
.Bind(x => x * 3)
.Bind(y => y + 10);
WriteLine(result);
```

E9.2 你能预测以下代码的输出吗？

```
using LanguageExt;
using static System.Console;
var option = Option.Some(15);
var result2 = option
.Bind(x => x + 3)
.Bind(y => x * y);
WriteLine(result2);
```

E9.3 你能预测以下代码的输出吗？

```
using LanguageExt;
using static System.Console;
var option = Option.Some(15);
Func<int, Option<int>> add3 = x => x + 3;
Func<int, int, Option<int>> multiply = (x, y) => x * y;
var result3 = option
.Bind(x => add3(x)
.Bind(y => multiply(x, y)));
WriteLine(result3);
```

E9.4 你能预测以下代码的输出吗？

```
using LanguageExt;
using static System.Console;
Either<string, string> either1 = "10";
Func<string, Either<string, int>> add4 =
x => int.Parse(x) + 4;
var result4 = either1.Bind(x => add4(x));
WriteLine(result4);
```

E9.5 你能预测以下代码的输出吗？

```
using LanguageExt;
using static System.Console;
Func<int, Either<string, int>> add5 = x => x + 5;
Func<int, int, Either<string, string>> divide =
(x, y) => y/x +" Done";
var either2 = Either<string, int>.Right(10);
var result5 = either2
.Bind(x => add5(x)
.Bind(y => divide(x, y)));
WriteLine(result5);
```

E9.6 你能预测以下代码的输出吗？

```
using LanguageExt;
using static System.Console;
Func<int, Either<string, int>> add6 = x => x + 6;
Func<int, int, Either<string, int>> multiplyNumbers =
(x, y) => x * y;
var either3 = Either<string, int>.Right(10);
var result6 = either3
.Bind(x => add6(x)
.Bind(y => multiplyNumbers(x, y)));
WriteLine(result6);
```

E9.7 我在本章中使用了`LanguageExt’s Option<T>`。我还告诉过你它是一个单子。你能使用以下函数验证这个说法吗？

```
Func<int, Option<int>> f = x => x * 2;
Func<int, Option<double>> g = x => x + 5.5;
```

## 总结

这是本书的最后一章。简而言之，它回答了以下问题：

*   函数式编程中一些重要的`C#`特性有哪些？

*   在`LanguageExt`中，`Option<T>`的`Bind`和`Return`函数是如何定义的？

*   什么是单子？单子定律有哪些？

*   你将来如何运用你的函数式编程知识？

*   如何进一步学习函数式编程？

## 练习答案

以下是本章练习的答案。

### E9.1

该程序产生以下输出：

```
Some(55)
```

[提示：`(15*3)+10=55`]

### E9.2

该程序无法编译。你会看到以下错误：

```
CS0103  当前上下文中不存在名称 'x'
```

### E9.3

该程序产生以下输出：

```
Some(270)
```

[提示：`15*(15+3)=270`]

注意点

你已经了解到，如果将以下几行：

```
Func<int, Option<int>> add3 = x => x + 3;
Func<int, int, Option<int>> multiply = (x, y) => x * y;
```

替换为以下几行（使用局部函数）：

```
Option<int> add3(int x) => x + 3;
Option<int> multiply(int x, int y) => x * y;
```

你将得到相同的输出。同样的说明也适用于本练习中的类似代码。

### E9.4

该程序产生以下输出：

```
Right(14)
```

[提示：`10+4=14`]

### E9.5

该程序产生以下输出。请注意，最终结果是一个`string`，而不是`double`。这就是最终结果处于左状态的原因。

```
Left(1.5 Done)
```

[提示：`10+5=15, 15/10=1.5`, `1.5+"Done"=1.5 Done`]

### E9.6

该程序产生以下输出。请注意，一切顺利，最终结果是一个`int`，而不是`string`。这就是两者都处于右状态的原因。

```
Right(160)
```

[提示：`10+6=16`, `10*16=160`]

### E9.7

你已经看到`Option<T>`同时具有`Return`函数和`Bind`函数。因此，`Option<T>`是一个单子。以下程序表明它也遵循单子定律（请参考注释）。因此，它是一个正确的单子。

# 函数式编程示例：单子定律验证

## 代码示例

```csharp
using LanguageExt;
using static System.Console;
Func<int, Option<int>> f = x => x * 2;
Func<int, Option<double>> g = x => x + 5.5;
var option = Option.Some(15);
//  测试左单位元： Return(x).Bind(f) == f(x)
var result1 = option.Bind(f);
WriteLine(result1);
var result2 = f(15);
WriteLine(result2);
//  测试右单位元： m.Bind(Return)= m
var result3 = option.Bind(Option.Some);
WriteLine(result3);
var result4 = option;
WriteLine(result4);
//  测试结合律： m.Bind(f).Bind(g)=m.Bind(x=>f(x).Bind(g))
var result5 = option.Bind(f).Bind(g);
WriteLine(result5);
var result6 = option.Bind(x=>f(x).Bind(g));
WriteLine(result6);
```

## 输出结果

```
Some(30)
Some(30)
Some(15)
Some(15)
Some(35.5)
Some(35.5)
```

## 解释

输出中的前两行确认了左单位元，接下来两行确认了右单位元，最后两行确认了结合律。

## 术语索引

- **A**: 累加函数 `AddFive`，函数 `AddTwoNumbers`，函数 `Aggregate`，匿名函数
- **B**: `Bind` 函数，`Bind` 模式定义，基于 FP 的解决方案，初始解决方案，单子，问题，`SelectMany` 函数，`BindWith` 函数
- **C**: C# 函数/方法，微软，表示函数，构造，委托，简化代码，静态方法，风格，计算函数，`Calculator` 函数，中央处理器 (CPU)，函数链式调用，分析，演示，输出，`PcAssembler` 类，重构，内聚性，命令查询分离 (CQS)，`Compose` 函数组合，耦合性，柯里化，分析，练习，扩展方法，灵活性，函数命名空间，输出，程序，练习解答，`CustomLibrary` 命名空间
- **D**: `DisplayNumbers` 方法
- **E**: 异常处理，练习，FP 链式调用，异常，`Either` 类型，`LanguageExt`，多个异常，单个异常，`null` 值，`null` 对象模式，`NullReferenceException`，`Option` 类型，OOP，`catch` 语句，`Either` 类型，命令式风格编程，练习解答，`Execute` 函数，外部 NuGet 包，`curryfy`，分析，案例研究，演示，输出，可复用代码，第三方库功能，函数式风格代码
- **F**: `Filter` 模式，初始解决方案，问题，`Where` 函数，一阶函数，`Fold` 模式，内置函数，示例，问题，程序，`ForEach` 函数，`FullName()` 方法，函数组合，练习，HOF，管道化，分析，演示，输出，练习解答，函数式核心，命令式外壳，函数式编程 (FP)，匿名函数，应用，优势，声明式风格，优点，演示，LINQ，输出，语句，委托/Lambda 表达式，设计/反模式，练习，表达式体成员，扩展方法/LINQ，不可变性，分析，演示，输出，程序，演示，局部函数，`Option<T>` 类型，模式匹配，纯函数，特性，演示，I/O，输出，副作用，练习解答，静态成员，元组，类型推断，`Functor`
- **G**: `GenericBindWith` 函数，`GetFinalCost` 函数，`GetPriceAfterDiscount` 函数，`GetQuotient` 函数，`GetResult` 函数，`GetSquareFunction`
- **H**: Haskell 概念，高阶函数 (HOF)，内置，特性，自定义，练习
- **I, J**: 不可变性，定义，练习，外部不可变性，实现，内部不可变，现代特性，代码，可变类型，审查，.NET，不可变对象，冰棒，搜索，解决方案，浅层，练习解答，`Install()` 方法，`InstallEngine` 和 `CompleteBody` 函数
- **K**: `KeyNotFoundException`
- **L**: 语言集成查询 (LINQ)，代码，逻辑编程
- **M**: `Main` 函数，`Main` 方法，`MakeDoubleAndConvert` 函数，`Map` 函数，`Map` 模式，简洁解决方案，设计模式，示例，函数签名，函子，初始解决方案，`select` 函数，任务，解决方案，数学 *vs.* C# 函数，值域，定义，定义域，函数，最高零售价 (MRP)，标签，方法链式调用，单子，定义，定律，C# 开发者，Haskell 概念，数学背景，多参数函数，`MultiplyEachElementByTwo` 方法
- **N**: .NET，编程语言，`NullReferenceException`
- **O**: 面向对象编程 (OOP)
- **P, Q**: 模式匹配，模式，绑定数据结构，练习，`filter`，`fold`，`ForEach`，`ForEach` 函数，`map`，问题，练习解答，管道化，编码，函数组合
- **R**: 真实世界函数式编程，重构，不纯函数，程序，移除杂质，解决方案，`return` 关键字，`Reverse` 函数
- **S**: `Select` 函数，`SelectMany` 函数，`SetNewId` 方法，`ShowSquare` 函数，`Square` 函数，`Sum` 函数，`System.Linq` 命名空间
- **T, U**: 时间耦合，练习，多个函数，识别，问题，`enum` 类型，授权车辆，输出，参与类，程序，不良影响，移除影响，分析，编译时错误，输出，程序，练习解答，不良影响，`ToString()` 方法
- **V**: `Validate` 函数，`var` 关键字，`Verify` 函数
- **W, X, Y, Z**: `Where` 函数