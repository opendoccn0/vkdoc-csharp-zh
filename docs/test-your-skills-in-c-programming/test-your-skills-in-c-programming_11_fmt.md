# 4. 类与对象

面向对象编程（OOP）主要依赖于两个概念——类和对象。它们是本书其余部分的基础构建块。通常，一个类可以包含不同的成员，例如字段、方法、构造函数、终结器、常量、属性、事件、运算符、索引器和嵌套类型。此外，C# 支持类型及其成员的不同种类的访问修饰符。为了使本章简短明了，本章主要关注以下主题：

- 类和对象的创建
- 实例字段和方法
- 构造函数及其用法
- 可选参数
- 对象初始化器
- 嵌套类
- 类内部 `private`、`internal` 和 `public` 修饰符的使用

现在让我们回顾并测试你对这些主题的理解。你可以在本书后续章节中回顾其余成员的用法。

## 理论概念

本节包含关于类和对象的理论问答。

### 类与对象

**4.T1 什么是类和对象？**

**答案：**

类是一个模板或蓝图，而对象是它的一个实例。对象可以拥有状态和行为。例如，如果你熟悉足球运动，可以说罗纳尔多或贝克汉姆是`Footballer`类的对象。你可能会注意到，他们拥有诸如“比赛状态”或“非比赛状态”这样的状态。在比赛状态下，他们可以展示不同的技能（或行为）——他们可以奔跑、踢球、传球等等。要开始学习面向对象编程，你可以问自己以下问题：

*   我的对象可能有哪些状态？
*   在这些状态下，它们可以执行哪些不同的功能（行为）？

**注意** 你可能会觉得这有点像“先有鸡还是先有蛋”的困境。你可以争辩说，如果我说“X 踢球像罗纳尔多”，那么在这种情况下，罗纳尔多就充当了一个类。是的，这样说也没错。所以，在这种思考方式中没有绝对的对错。但关键要点是：每一类对象都有某些共同的属性，并且它们有一些共同的行为。因此，在面向对象设计中，你通过决定谁先出现来简化事情，并确定那个家伙就是应用程序中的类。然后，基于类的定义，你在应用程序中创建对象。

**4.T2 在 C#中演示一个简单的类和对象的例子。**

**答案：**

在下面的代码片段中，`Sample`是一个类，`sample1`是它的一个对象：

```csharp
Console.WriteLine("***C#中的类和对象演示。***");
// 创建 Sample 的一个对象
Sample sample1 = new Sample(5);
Console.WriteLine($"sample1._id={sample1._id}");
class Sample
{
    internal int _id;
    public Sample(int id)
    {
        this._id = id;
    }
}
```

该程序可以产生以下输出：

```
***C#中的类和对象演示。***
sample1._id=5
```

有趣的是，现在在 C#中创建对象时你可以少打一些字。这里`Sample`类型是显而易见的。因此，你可以使用下面这行代码来创建对象并得到相同的输出：

```csharp
Sample sample1 = new (5); // 可以
```

**注意**

通常，我不喜欢在变量名前使用下划线作为前缀。但微软建议采用以下编码约定：“在命名私有或内部字段时使用驼峰命名法，并为其添加`_`前缀。”你可以参考以下链接了解编码约定：[`https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions`](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)。

### 构造函数

**4.T3 为什么需要构造函数？如何在程序中使用它们？**

**答案：**

我们使用构造函数来初始化对象。关于构造函数，这里有一些重要要点：

*   类名和相应的构造函数名必须相同。
*   它们没有任何返回类型。
*   可以说有两种类型的构造函数：无参构造函数（有时称为无参数构造函数或默认构造函数）和带参数的构造函数（称为*参数化构造函数*）。在 C#术语中，无论你是自己创建无参构造函数，还是由 C#编译器创建，都没有区别。在这两种情况下，我们通常都称之为默认构造函数。
*   你还可以根据构造函数是静态构造函数还是非静态构造函数（或实例构造函数）来区分它们。本章中你将看到实例构造函数的用法。我们使用实例构造函数来初始化类的实例（对象），而静态构造函数则用于在类首次出现时初始化类本身。我将在本书的第 9 章讨论*静态*的含义。
*   通常，像初始化类中所有变量这样的常见任务都是通过构造函数完成的。

**4.T4 如何区分构造函数和方法？**

**答案：**

有两件重要的事情需要记住：

*   类及其构造函数具有相同的名称。
*   构造函数没有返回类型。

**4.T5 “构造函数没有返回类型。”根据这个说法，你的意思是它们的返回类型是 void 吗？**

**答案：**

不是。隐式地，构造函数的返回类型与其类类型相同。你不应该忘记，即使是`void`也被视为一种返回类型。

**4.T6 我对用户定义的无参构造函数和 C#提供的默认构造函数的使用有点困惑。在我看来它们是一样的。它们之间有什么关键区别吗？**

**答案：**

在 C#术语中，无论你是自己创建无参构造函数，还是由 C#编译器创建，都没有区别。在这两种情况下，我们通常都称之为默认构造函数。有时两者可能看起来一样。但是使用用户定义的构造函数，你可以拥有一些灵活性；你可以使用自己的逻辑，并对对象创建有更多的控制。

考虑以下代码段：

```csharp
Sample sample = new Sample();
Console.WriteLine($"变量 _flag 被初始化为{sample._flag}。");
class Sample
{
    internal int _flag;
    internal Sample()
    {
        this._flag = 10;
    }
}
```

编译并运行此程序。你将得到以下输出：

```
变量 _flag 被初始化为 10。
```

现在注释掉（或删除）构造函数。再次编译并运行程序。这次你将看到以下输出：

```
变量 _flag 被初始化为 0。
```

你可以认识到，在这种情况下，变量`_flag`被初始化为`int`的默认值。

让我们在此上下文中参考微软文档（参见[`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/instance-constructors`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/instance-constructors)）。参考以下要点：

*   如果类没有显式的实例构造函数，C#会提供一个无参构造函数，你可以用它来实例化该类的实例。
*   该无参构造函数根据相应的初始值设定项初始化实例字段和属性。如果字段或属性没有初始值设定项，其值将设置为该字段或属性类型的默认值。
*   如果你在类中声明了至少一个实例构造函数，C#就不会提供无参构造函数。

如果你熟悉继承，那么你也会理解以下要点的重要性，这是我从 C#语言参考中摘录的：

*   如果类是抽象的，那么默认构造函数的声明可访问性为 protected。否则，默认构造函数的声明可访问性为 public。

所以，你明白了，对于 C#提供的默认构造函数，你无法更改其访问修饰符，但对于用户定义的构造函数，你也可以选择访问修饰符。

### 附加问答

**4.T7 我经常听到对象和实例，它们是一样的吗？**

**答案：**

是的。我们经常互换使用*对象*和*实例*这两个术语。

**4.T8 `this` 关键字有什么用途？**

**答案：**

有时你需要引用当前对象，为此，你可以使用关键字 `this`。这是因为 `this` 引用指向的是实例本身。为了更好地理解这一点，请参考以下代码和讨论：

```csharp
class Sample
{
    internal int id; // 实例变量
    public Sample(int sampleId) // sampleId 是一个局部变量
    {
        id = sampleId;
    }
}
```

你熟悉像 `a=25` 这样的代码。这里是将 25 赋值给 `a`。但你熟悉像 `5=a;` 这样的代码吗？不熟悉。编译器会报错；它同样假定赋值操作符的左侧是一个变量。

在前面的例子中，`sampleId` 是我们的局部变量（这些变量出现在方法、代码块或构造函数内部），而 `id` 是我们的实例变量（这些变量在类内部声明，但在方法、代码块或构造函数外部）。

因此，如果你使用 `id` 而不是 `sampleId`，你需要告诉编译器你的赋值方向。它不应该对“哪个值赋给了哪里”感到困惑。这里我将局部变量的值赋给实例变量，编译器应该清楚地理解这个意图。使用 `this.id=id;`，编译器会清楚地理解实例变量 `id` 应该用局部变量 `id` 的值来初始化。

假设，在前面的场景中，你错误地写了类似 `id=id;` 的代码。那么从编译器的角度来看，就会产生混淆。因为在这种情况下，它会认为你是在处理两个相同的局部变量。（尽管你的意图不同，你的意思是左边的 `id` 是字段，另一个是方法参数。）在这种情况下，你会看到以下警告：

`CS1717 赋值给了同一个变量；你是否想赋值给其他变量？`

我希望你理解了 `this` 关键字的用途。简而言之，请记住，较小作用域中的变量会隐藏较大作用域中的变量（我们称之为*名称隐藏*）。`this` 关键字帮助你解决这类情况。它是当前实例的一个特殊引用，并帮助你编写可读性更好的代码。

### 4.T9 在 `private`、`public` 和 `internal` 访问级别之间应该如何选择？

**答案：**

一般指导原则是，你应该尽可能限制一切，这意味着你应该优先选择 `private` 而不是 `internal`，优先选择 `internal` 而不是 `public`，但同时要确保一切功能正常。

让我给你一个详细的答案：通常你应该保护类的数据。因此，在大多数情况下，你将类级别的变量设为 `private`。如何在 `public` 和 `internal` 之间做决定呢？嗯，你问自己一个问题：你希望如何重用这个类？如果你希望该类仅在一个项目内部使用，它应该是 `internal` 的。但如果你希望它在多个项目之间重用，你需要用 `public` 关键字标记它。

同样的规则也适用于方法。

### 4.T10 我们可以说类是一种自定义类型吗？

**答案：**

是的。当你熟悉内存管理时，你也会说类是一种引用类型。

### 4.T11 一个类可以包含哪些不同类型的成员？

**答案：**

一个类可以包含不同类型的成员，例如字段、方法、构造函数、终结器、常量、属性、事件、运算符、索引器和嵌套类型。

**作者注：** 如前所述，在本章中，你将看到其中一些类型。其余成员的使用将在后续章节中讨论。

### 4.T12 在我看来，我们可以调用一些方法来初始化那些变量。那么为什么我们还要选择构造函数呢？

**答案：**

从那个角度来看，要完成那个工作，你需要显式地调用方法；也就是说，用简单的话来说，调用不是自动的。但是使用构造函数，我们每次创建对象时都会执行自动初始化。

### 4.T13 哪种初始化先发生，字段初始化还是通过构造函数初始化？

**答案：**

字段初始化先发生。但是当构造函数给字段赋值时，它会覆盖字段声明期间给出的任何值。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。注意，如果我没有提到命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 基本概念与构造函数的使用

#### 4.P1 预测以下代码段的输出：

```
Sample sample = new();
Console.WriteLine($"sample.i={sample.i}");
Console.WriteLine($"sample.d={sample.d}");
class Sample
{
internal int i=5;
internal double d;
internal Sample()
{
Console.WriteLine($"Current value of i is: {i}");
Console.WriteLine($"Current value of d is: {d}");
// 改变值
i += 2;
d++;
}
}
```

**答案：**

```
Current value of i is: 5
Current value of d is: 0
sample.i=7
sample.d=1
```

**解释：**

字段值首先被初始化。因此，你可以看到变量 `i` 和 `d` 的初始值分别是 5 和 0。`d` 没有初始值；所以，这个程序采用了 `double` 数据类型的默认值。之后，在构造函数内部，你改变了这些值（将 `i` 增加了 2，将 `d` 增加了 1）。因此，最终的实例值分别显示为 7 和 1。

有趣的是，在 C# 7.1 中，你可以编写类似下面的代码来用其类型的默认值初始化一个变量：

`internal double d = default;`

#### 4.P2 预测以下代码段的输出：

```
Sample sample = new();
Console.WriteLine($"sample._i={sample._i}");
class Sample
{
internal int _i;
internal Sample(int i)
{ this._i = i; }
}
```

**答案：**

这个程序将无法编译。你会看到以下错误：

```
Error   CS7036   没有给出与
'Sample.Sample(int' 所需的形式参数对应的参数
```

**解释：**

错误信息不言自明。你心中可能唯一的问题是：C# 自动为你提供的默认无参构造函数在哪里？答案是：如果你在类中没有提供任何显式的实例构造函数，那么 C# 才会为你提供一个无参构造函数来实例化该类的对象。（你可以参考 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/instance-constructors`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/instance-constructors)。）但在这个例子中，你是明确的：你使用了一个可以接受整数参数的构造函数。因此，编译器期望你提供所需的参数。

#### 4.P3 预测以下代码段的输出：

```
Sample sample = new();
Console.WriteLine($"sample._flag={sample._flag}");
Console.WriteLine($"sample._number={sample._number}");
class Sample
{
internal int _flag;
internal double _number;
internal Sample() : this(5) { }
internal Sample(int i)
{
this._flag = i;
this._number = _flag * 2;
}
}
```

**答案：**

```
sample._flag=5
sample._number=10
```

**解释：**

在客户端代码中，你使用了一个无参构造函数。但请注意，这个构造函数调用了第二个构造函数，并传入了参数 5。这个参数值现在设置了 `_flag` 的值。然后 `_flag` 的值乘以 2 来设置 `_number` 的值。

### 可选参数与对象初始化器

#### 4.P4 以下代码能否编译？

```
Employee emp1 = new();
Employee emp2 = new("Bob");
Employee emp3 = new("Sumit", 2);
Console.WriteLine("Employee Details:");
Console.WriteLine($"Name: {emp1.Name}, Id: {emp1.Id}");
Console.WriteLine($"Name: {emp2.Name}, Id: {emp2.Id}");
Console.WriteLine($"Name: {emp3.Name}, Id: {emp3.Id}");
class Employee
{
public string Name;
public int Id;
public Employee(string name = "Anonymous", int id = 0)
{
this.Name = name;
this.Id = id;
}
}
```

**答案：**

可以。这是一段有效的代码。它可以产生以下输出：

```
Employee Details:
Name: Anonymous, Id: 0
Name: Bob, Id: 0
Name: Sumit, Id: 2
```

**解释：**

这里你在构造函数中使用了可选参数的概念。该构造函数需要两个参数：一个用于员工姓名，一个用于员工 `Id`。如果你传入的参数数量较少，编译器完全不会报错。这是因为该应用程序可以选用可选参数列表中已设置的默认值。

例如，注意输出的第二行：你可以看到员工对象的默认值是 `Anonymous` 和 `0`（分别对应员工姓名和 ID）。但在下一行，你可以看到程序选取了员工姓名 `Bob`，但由于该对象没有关联的 ID，因此它提供了默认 ID `0`。输出的最后一行证实，当你传入所有必需参数时，程序可以接受所有这些值。

#### 4.P5 以下代码能否编译？

```
Employee emp1 = new() { Name = "Bob", Id = 1 };
Employee emp2 = new("Kate") { Id = 3};
Console.WriteLine("Employee Details:");
Console.WriteLine($"Name: {emp1.Name}, Id: {emp1.Id}");
Console.WriteLine($"Name: {emp2.Name}, Id: {emp2.Id}");
class Employee
{
public string Name;
public int Id;
public Employee() { }
public Employee(string name)
{
this.Name = name;
}
}
```

**答案：**

可以。这是一段有效的代码。它将产生以下输出：

```
Employee Details:
Name: Bob, Id: 1
Name: Kate, Id: 3
```

**解释：**

该程序演示了对象初始化器的使用。你可以看到，仅用一行代码就足以实例化对象`emp1`和`emp2`。你还在该程序中尝试了不同类型的构造函数。但很明显，在所有情况下，对象初始化器都简化了实例化过程。

### 可见性控制基础

**4.P6 以下代码能否编译？**

```
Sample sample = new();
Console.WriteLine($"sample._flag={sample._flag}");
class Sample
{
int _flag;
internal Sample(int i = 0)
{
this._flag = i;
}
}
```

**答案：**

不能。你将看到以下错误：

```
Error   CS0122    'Sample._flag' 因其保护级别而无法访问
```

**解释：**

在命名空间中，`internal`是类的默认访问修饰符，但类成员具有`private`可见性。在此上下文中，微软文档（`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers`）说明如下：

> *直接在命名空间内声明的类、记录和结构体（换句话说，未嵌套在其他类或结构体中的）可以是 public 或 internal。如果未指定访问修饰符，则默认为 internal。类成员和结构体成员（包括嵌套的类和结构体）默认具有 private 访问权限。*

因此，在这种情况下，如果你能将实例变量设为`internal`或`public`，就不会出现编译时错误。在本章的不同代码段中，你已经看到过`internal`实例变量的使用。

### 嵌套类

**4.P7 预测以下代码段的输出：**

```
Sample.NestedSample nested = new();
Console.WriteLine($"Flag2={nested.Flag2}");
class Sample
{
public int Flag1;
public Sample()
{
Flag1 = 1;
Console.WriteLine("Sample is initialized.");
}
public class NestedSample
{
public int Flag2;
public NestedSample()
{
Flag2 = 2;
Console.WriteLine("NestedSample is initialized.");
}
}
}
```

**答案：**

```
NestedSample is initialized.
Flag2=2
```

**解释：**

你看到了 C# 中嵌套类的一个示例。

**附加说明：**

`NestedSample`类内部的公共字段命名为`Flag2`，遵循了微软关于类型公共成员的命名约定。如有兴趣，你可以参考`https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions`。

**4.P8 以下代码能否编译？**

```
Console.WriteLine("---4.P8---");
Sample.NestedSample nested = new();
class Sample
{
class NestedSample
{
public NestedSample()
{
Console.WriteLine("NestedSample is initialized.");
}
}
}
```

**答案：**

不能。你将看到以下错误：

```
Error   CS0122   'Sample.NestedSample' 因其保护级别而无法访问
```

**解释：**

在`4.P6`中你已经看到，在命名空间中，`internal`是类的默认访问修饰符，但类成员（包括嵌套类和结构体）默认具有`private`访问权限。

### 实例方法的使用

**4.P9 你能预测以下代码段的输出吗？**

```
Sample sample = new();
class Sample
{
internal int _flag1,_flag2;
internal Sample(int i = 5)
{
this._flag1 = i;
this._flag2 = 0;
Increment();
}
public void Increment()
{
_flag1++;
_flag2++;
Console.WriteLine($"_flag1={_flag1}");
Console.WriteLine($"_flag2={_flag2}");
}
}
```

**答案：**

```
_flag1=6
_flag2=1
```

**解释：**

这段代码使用了一个可以接受可选参数的默认构造函数。当你不传递参数时，它会将标志值分别设置为 5 和 0，并调用实例方法 `Increment()` 将这些值增加 1。

**4.P10 预测以下代码段的输出：**

```
Sample sample = new();
sample.AddTwoNumbers(5,10.7);
class Sample
{
public void AddTwoNumbers(int num1,double num2)
{
var number1 = num1;
var number2 = num2;
Console.WriteLine($"Result: { number1 + number2}");
}
}
```

**答案：**

该程序可以成功编译并运行。你将收到以下输出：

```
Result: 15.7
```

**4.P11 预测以下代码段的输出：**

```
class Sample
{
int _flag1=5;
var _flag2=7;
public void AddTwoNumbers()
{
var number1 = _flag1;
var number2 = _flag2;
Console.WriteLine(number1 + number2);
}
}
```

**答案：**

你将收到以下编译时错误：

```
Error   CS0825   The contextual keyword 'var' may only appear within a local variable declaration or in script code
```

**解释：**

错误信息不言自明。因此，你不能对实例变量使用 `var`。

**4.P12 预测以下代码段的输出：**

```
Sample sample = new();
Console.WriteLine($"sample._flag = {sample._flag}");
class Sample
{
internal double _flag;
private Sample()
{
_flag = 5.75;
}
}
```

**答案：**

你将收到以下编译时错误：

```
Error   CS0122   'Sample.Sample()' is inaccessible due to its protection level
```

**解释：**

构造函数是私有的，因此你不能使用 `new()` 创建对象。当你希望防止继承或需要遵循单例设计模式时，这很有用。（单例设计模式确保一个类最多只能有一个实例。）

那么，有没有办法访问 `_flag` 变量呢？有的。如果你熟悉 `static` 关键字，可以使用以下代码访问 `Sample` 的 `_flag` 变量：

```
Sample sample = Sample.GetInstance();
Console.WriteLine($"sample._flag = {sample._flag}");
class Sample
{
    internal double _flag;
    private Sample()
    {
        _flag = 5.75;
    }
    public static Sample GetInstance()
    {
        return new Sample();
    }
}
```

这段代码可以产生以下输出：

```
sample._flag = 5.75
```