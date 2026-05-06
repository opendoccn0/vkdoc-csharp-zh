# 7. 使用属性和索引器实现封装  

在面向对象编程中，我们不允许数据在系统内自由流动。相反，我们倾向于将数据和函数（即方法）包装成一个单一单元（类似于形成胶囊）。为什么这很重要？答案是，如果你想提升安全性，你的数据不应对外部世界可见。因此，通常你只允许通过类内部定义的方法来访问这些数据。因此，你可以将这些方法视为对象数据与外部世界之间的接口。这就是为什么数据封装是类的关键特性之一。你可以说封装的目的至少是以下之一：  

* 创建限制，使得对象的数据不能直接访问  
* 将数据与将作用于该数据的方法绑定  

在 C# 中，你可以通过多种方式实现封装。例如，你可以在此上下文中使用访问说明符（即修饰符）和 getter/setter 方法。getter 和 setter 的使用在 Java 中很常见，但在 C# 中，我们更喜欢使用它们的简化版本，称为*属性*。索引器与属性类似，但它们允许类或结构的实例像数组一样被索引。本章重点介绍它们，并涵盖以下主题：  

* 封装简介及其与抽象的区别  
* 属性及其用法  
* 创建属性的不同方式  
* `get` 和 `set` 访问器的用法  
* 虚拟属性和抽象属性  
* `init` 访问器  
* 索引器及其用法  
* 索引器和属性如何与接口一起工作  
* 属性和索引器的不同方面  

现在让我们回顾并测试你对这些主题的理解。



## 理论概念

本节包含关于 C# 中数据封装及相关主题的理论问答。

**7.T1 抽象与封装有何不同？**

**答案：**

抽象关注的是对象可观察到的行为，而封装则关注该行为的实现部分。封装帮助你捆绑数据，同时可以隐藏一些你不想向外界披露的信息。

因此，抽象的关键目的是只展示必要的细节，并隐藏实现的背景细节。抽象也与封装密切相关，但通过一个简单的日常场景就能轻松理解其区别：当你按下遥控器上的按钮来打开电视时，你可能不了解电视的内部电路或遥控器如何控制电视。你只知道遥控器上的不同按钮具有不同的功能，只要它们正常工作，你就满意了。因此，用户与封装在遥控器（或电视）内部的复杂实现细节是*隔离*的。同时，通过遥控器可以执行的常见操作可以被视为遥控器的*抽象*。

**7.T2 C# 中的属性是什么意思？它有什么用处？**

**答案：**

属性是一种成员，它提供了一种灵活的机制来读取、写入或计算私有字段的值。起初，属性看起来可能类似于字段，但它们具有 `get` 块或 `set` 块，或者两者兼具。这些特殊的块代表了一些被称为*访问器*的方法。但这种构造帮助我们使用更简单的语法替换任何 `GetX` 或 `SetX` 方法，而无需公开暴露数据。简单来说，`get` 块用于读取目的，`set` 块用于赋值目的。

**注意**

当一个属性只有 `get` 访问器时，你称之为*只读属性*。如果属性只包含 `set` 访问器，你称之为*只写属性*。通常，你会看到具有两个访问器的属性，这种属性被称为*读写属性*。

除了这种控制和灵活性之外，你还可以使用属性施加一些约束和验证，这些特性使其独一无二。你还可以根据验证规则采取行动，例如引发事件或通知。最后，C# 中的属性非常重要且有用，因为它们有助于封装对象的状态。

**7.T3 为什么你对类的私有数据如此重视？**

**答案：**

遵循封装原则，类应该保护其数据的完整性。一般来说，对于经验丰富的开发者来说，有一条“不成文但众所周知的规则”：类应将其内部数据保持为私有，但可以允许公共方法读取该数据的当前状态。如果需要，开发者还可以允许用户使用另一个公共方法为该数据设置新值。这使得类能够充当守门人，只允许对其做出可接受的更改。

**7.T4 我有点困惑：当一个类允许更改其数据时，它如何充当守门人？**

**答案：**

只允许你进行合理的更改。为了避免不必要的更改，你可以在方法内部提供约束，以验证更改请求是否合理/有效。如果需要，你还可以在存储数据或返回数据之前对数据执行一些额外的计算。你知道属性允许使用一些简单的语法来实现这类方法。（你可以在此上下文中参考 7.P3。）

### 创建属性

**7.T5 你如何演示 C# 中属性的使用？**

**答案：**

这是一个示例程序。这里你看到一个 `Game` 类，它有一个名为 `Score` 的读写属性。我保留了一些注释以便你更容易理解。

```
Console.WriteLine("Properties.Demo-1.");
Game game = new();
// game._score = 10;//错误 CS0122：不可访问
// 设置新值
game.Score = 70; // 正常。
// 读取值
Console.WriteLine($"当前分数:{game.Score}");
class Game
{
private int _score; // “后备”字段
public int Score // 公共属性
{
get
{
return _score;
}
set
{
_score = value;
}
}
}
```

当你执行此程序时，你将看到以下输出：

```
Properties.Demo-1.
当前分数:70
```

**要点记住**

*   上下文关键字 `value` 是与属性关联的隐式参数。你通常将其用于赋值。
*   有时，存储由公共属性公开的数据的私有字段被称为*后备存储*或*后备字段*。因此，在前面的示例中，`_score` 是私有的后备字段。
*   你可以将属性标记为 `public`、`private`、`internal`、`protected`、`protected internal` 或 `private protected`。你还可以使用其他关键字（如 `virtual`、`abstract`、`new`、`override`、`sealed` 或 `static`）来标记它。
*   从 C# 9 开始，我们可以使用 `init` 关键字在属性（或索引器）中定义访问器方法。仅限 `init` 的设置器只能在对象构造期间为属性（或索引器）元素赋值。

### 创建属性的替代代码

从 C# 7.0 开始，你可以使用表达式主体成员来简化 `Game` 类中的 `Score` 属性，如下所示：

```
class Game
{
private int _score; // “后备”字段
public int Score // 公共属性
{
get => _score;
set => _score = value;
}
}
```

我没有在 `get` 或 `set` 访问器中使用任何验证逻辑。因此，使用自动实现的属性，你可以进一步简化此代码，如下所示：

```
class Game
{
public int Score
{
get;set;
}
}
```

前面的代码段在幕后创建了一个后备字段。这是一种创建简单属性的常用技术。但在这种情况下，你无法直接访问后备字段。

你也可以在前面的代码段中设置默认值。这是一个代码片段：

```
class Game
{
public int Score
{
get; set;
} = 60;
}
```

**作者注：** 当你从 Apress 网站下载源代码时，你可以在 `Demo_7.T5`、`Demo_7.T5B` 和 `Demo_7.T5C` 文件夹中看到完整的程序。

**7.T6 为什么我应该优先使用公共属性而不是公共字段？**

**答案：**

你可以促进封装，这是面向对象编程的关键特性之一。

**7.T7 什么时候应该优先使用只读属性？**

**答案：**

一个可能的用例是创建不可变类型。

**7.T8 创建不可变属性的不同方式有哪些？**

**答案：**

不可变性是一个大话题。但 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/how-to-implement-a-lightweight-class-with-auto-implemented-properties`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/how-to-implement-a-lightweight-class-with-auto-implemented-properties) 上的文档很好地总结了这一点：

*   仅声明 `get` 访问器，这使得该属性在除类型构造函数之外的任何地方都是不可变的。
*   声明 `init` 访问器而不是 `set` 访问器，这使得该属性只能在构造函数中或通过对象初始化器进行设置。
*   将 `set` 访问器声明为私有。该属性在类型内部是可设置的，但对使用者来说是不可变的。



### 创建索引器

**7.T9 什么是索引器？它们有什么用处？**

**答案：**

索引器与属性类似，区别在于其访问器可以接受参数。

使用索引器，你可以像使用数组一样对类（或结构体）的实例进行索引操作。

这些索引值可以轻松设置或检索，而无需指定类型或实例成员。以下是一些有用的说明。

关键字 `this` 用于定义索引器。因此，你会发现下面的程序（参见 7.T10）与属性类似，但关键区别在于属性的名称是 `this`。

**7.T10 如何在 C# 中创建索引器？**

**答案：**

下面是一个简单的演示程序：

```
Console.WriteLine("***Indexer Demo.***");
Animals animals = new();
Console.WriteLine("Here are the animals:");
Console.WriteLine(animals[0]);
Console.WriteLine(animals[1]);
// Updating the animal type at index 0
animals[0] = "Cat";
Console.WriteLine("The updated list of the animals:");
Console.WriteLine(animals[0]);
Console.WriteLine(animals[1]);
class Animals
{
private string[] _names;
public Animals()
{
_names = new string[] { "Tiger", "Lion" };
}
public string this[int index]
{
get
{
string temp = String.Empty;
if (index >= 0 && index < _names.Length)
{
temp = _names[index];
}
return temp;
}
set
{
if (index >= 0 && index < _names.Length)
{
_names[index] = value;
}
else
{
// You can throw an error
}
}
}
}
```

编译并运行此程序后，你将看到以下输出：

```
***Indexer Demo.***
Here are the animals:
Tiger
Lion
The updated list of the animals:
Cat
Lion
```

**要点记忆**

*   你可以对索引器应用不同的修饰符，例如 `private`、`public`、`protected`、`internal`、`protected internal` 或 `private protected`。
*   返回类型可以是有效的 C# 数据类型。
*   你可以创建一个包含多个索引器的类型，每个索引器可以有不同的参数类型。
*   像往常一样，你可以通过省略 `set` 访问器来创建只读索引器。虽然这在语法上是正确的，但有些开发者喜欢在这种情况下使用方法（例如，使用方法来检索与员工 ID 对应的员工信息总是好的）。因此，我通常避免这样做：

```
class Employee
{
    // Using indexers to get employee details
    public string this[int empId]
    {
        get
        {
            //return Employee details
        }
    }
}
```

**7.T11 我们可以在接口中声明属性或索引器吗？**

**答案：**

可以。整体概念是相同的：在这些情况下，你可以提供显式或隐式的接口实现。你将在 7.P13、7.P14 和 7.P15 中看到一些代码示例。

> **注意：** 从 C# 8.0 开始，接口也可以为属性定义默认实现。但这种实现方式很少见，因为接口可能不会定义实例数据字段。

**7.T12 属性与索引器有何不同？**

**答案：**

*   最显著的区别是，属性通过名称访问，而索引器通过索引访问。
*   此外，属性可以允许某些方法像公共数据成员一样被调用。但索引器允许通过对象本身的数组表示法来访问对象内部集合的元素。
*   索引器必须是实例成员，但属性可以是静态成员或实例成员。

当你阅读本章中的程序片段时，许多其他差异会变得明显。此外，我在前一章中也没有涵盖其中一些差异。因此，我倾向于不在此处列出所有差异。但你可以参考以下链接来了解这两者之间的区别：

[`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/comparison-between-properties-and-indexers`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/comparison-between-properties-and-indexers)

## 编程技能

通过回答以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 基本概念

**7.P1 预测以下代码段的输出：**

```
Console.WriteLine("Experimenting properties in C#.");
Game game = new();
Console.WriteLine($"Current level: {game.Level}");
game.Level = 2;
Console.WriteLine($"Current level: {game.Level}");
class Game
{
private int _level;
public Game() { _level = 1; }
public int Level
{
get => _level;
set => _level = value;
}
}
```

**答案：**

此代码可以编译并成功运行。你将得到以下输出：

```
Experimenting properties in C#.
Current level: 1
Current level: 2
```

**解释：**

你看到了 `Game` 类中一个名为 `Level` 的读写属性的简单示例。此示例还演示了表达式主体成员和简化的 `new()` 表达式的用法。

**7.P2 你能编译以下代码吗？**

```
Console.WriteLine("Experimenting properties in C#.");
Game game = new();
game.Level = 2;
class Game
{
private int level;
public int Level
{
get => level;
private set => level = value;
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0272   The property or indexer 'Game.Level' cannot be used in this context because the set accessor is inaccessible.
```

**解释：**

请记住 Microsoft 文档中的以下指南（参见

[`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/how-to-implement-a-lightweight-class-with-auto-implemented-properties`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/how-to-implement-a-lightweight-class-with-auto-implemented-properties) ），其中指出：

> *当你声明一个私有的* `set` *访问器时，不能使用对象初始化器来初始化该属性。你必须使用构造函数或工厂方法。*

**7.P3 预测以下代码段的输出：**

```
Game game = new();
Console.WriteLine($"Current level: {game.Level}");
game.Level = 2;
Console.WriteLine($"Current level: {game.Level}");
game.Level = 3;
Console.WriteLine($"Current level: {game.Level}");
class Game
{
private int level=1;
public int Level
{
get => level;
set
{
if (value < 0 || value > 2)
{ level = 0; }
else { level = value; }
}
}
}
```

**答案：**

此代码可以编译并成功运行。你将得到以下输出：

```
Current level: 1
Current level: 2
Current level: 0
```

**解释：**

这是一个对属性应用约束的示例。你可以看到，当我尝试将游戏等级设置为大于 2 时，程序逻辑将新等级设置为 0。

**7.P4 你能编译以下代码吗？**

```
Game game = new();
Console.WriteLine($"The current level: {game.Level}");
game.Level = 3;
Console.WriteLine($"The current level: {game.Level}");
class Game
{
public int Level
{
get; set;
} = 2;
}
```

**答案：**

可以，此代码可以编译并成功运行。你将得到以下输出：

```
The current level: 2
The current level: 3
```

**解释：**

这里的 `Level` 是一个自动实现的属性。我将其初始值设置为 2。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


### 虚拟属性和抽象属性

**7.P5 你能预测以下代码段的输出吗？**

```
Console.WriteLine("Experimenting with a virtual property in C#.");
Shape shape = new();
Console.WriteLine($"The area of the {shape} is {shape.Area} square units.");
shape = new Circle(10);
Console.WriteLine($"The area of the {shape} is {shape.Area} square units.");
class Shape
{
    public virtual double Area
    {
        get => 0;
    }
    public override string ToString()
    {
        return "unknown shape";
    }
}
class Circle : Shape
{
    readonly int _radius;
    public Circle(int radius)
    {
        this._radius = radius;
    }
    public int Radius
    {
        get => _radius;
    }
    public override double Area
    {
        get => 3.14 * _radius * _radius;
    }
    public override string ToString()
    {
        return "circle";
    }
}
```

**答案：**

以下是输出结果：

```
Experimenting with a virtual property in C#.
The area of the unknown shape is 0 square units.
The area of the circle is 314 square units.
```

**解释：**

该程序展示了虚拟属性的用法。此外，`shape` 变量被多态地使用。

在 `Circle` 类中，我使用 `override` 关键字重写了 `Area` 属性。如果在这个程序中使用 `new` 关键字而不是 `override` 关键字，会发生什么？正如你可能猜到的，在这种情况下，你将得到以下输出（变化部分以粗体显示）：

```
Experimenting with a virtual property in C#.
The area of the unknown shape is 0 square units.
The area of the circle is 0 square units.
```

原因显而易见：`shape` 变量在此程序中被多态地使用，但我们并没有重写虚拟属性 `Area`。因此，父类变量 `shape` 会考虑使用父类的属性，而不是子类的属性。

但在这种情况下，如果你使用子类变量，程序将再次考虑使用子类的属性。因此，以下代码段：

```
Circle circle = new Circle(10);
Console.WriteLine($"The area of the {shape} is {circle.Area} square units.");
```

可以产生以下输出：

```
The area of the circle is 314 square units.
```

**7.P6 预测以下代码段的输出：**

```
Console.WriteLine("Experimenting with an abstract property in C#.");
Shape shape = new Rectangle();
Console.WriteLine($"The area of the {shape} is {shape.Area} square units.");
abstract class Shape
{
    public abstract double Area { get; }
    public override string ToString()
    {
        return "unknown shape";
    }
}
class Rectangle : Shape
{
    public override double Area
    {
        get => 100;
    }
    public override string ToString()
    {
        return "rectangle";
    }
}
```

**答案：**

以下是输出结果：

```
Experimenting with an abstract property in C#.
The area of the rectangle is 100 square units.
```

**解释：**

该程序展示了如何使用抽象属性。此外，`shape` 变量被多态地使用。

**作者注：** 我之前提到过，你可以使用不同类型的修饰符创建属性。在本节中，我们实践了其中两种：虚拟属性和抽象属性。

### `init` 关键字的用法

**7.P7 你能编译以下代码吗？**

```
Console.WriteLine("Experiment with the 'init' keyword.");
Game game = new();
Console.WriteLine($"Game name: {game.Name}");
class Game
{
    private string _name;
    public Game() { _name = "SuperGame"; }
    public string Name
    {
        get => _name;
        init => _name = value;
    }
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
Experiment with the 'init' keyword.
Game name: SuperGame
```

**解释：**

你已经看到了名为 `Name` 的属性的 `init` 访问器的简单用法。这里我使用单个语句来赋值；因此，我能够将 `init` 访问器实现为表达式主体成员。

**7.P8 你能编译以下代码吗？**

```
Console.WriteLine("Experiment with the 'init' keyword.");
Game game = new();
game.Name = "SuperGame2";
class Game
{
    private string _name;
    public Game() { _name = "SuperGame"; }
    public string Name
    {
        get => _name;
        init => _name = value;
    }
}
```

**答案：**

不能。你将收到以下自解释的编译时错误：

```
CS8852   Init-only property or indexer 'Game.Name' can only be assigned in an object initializer, or on 'this' or 'base' in an instance constructor or an 'init' accessor.
```

**7.P9 你能预测以下代码段的输出吗？**

```
Game game = new();
Console.WriteLine($"The game name: {game.Name}");
game = new() { Name="Airplane Simulator"};
Console.WriteLine($"The new game name: {game.Name}");
class Game
{
    private string _name;
    public Game() { _name = "Car Simulator"; }
    public string Name
    {
        get => _name;
        init => _name = value;
    }
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
The game name: Car Simulator
The new game name: Airplane Simulator
```

**作者注：** 该程序演示了对象初始化器语法与 `init` 访问器的结合使用。

**7.P10 你能编译以下代码吗？**

```
Console.WriteLine("A usage of auto-implemented property with the 'init' keyword.");
Game game = new();
Console.WriteLine($"Game name: {game.Name}");
class Game
{
    public string Name { get; init; } = "SuperGame";
}
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
A usage of auto-implemented property with the 'init' keyword.
Game name: SuperGame
```

### 使用索引器

**7.P11 你能编译以下代码吗？**

```
Console.WriteLine("***Indexer Demo.***");
Animals animals = new();
Console.WriteLine("Here are the animals:");
Console.WriteLine(animals[0]);
Console.WriteLine(animals[1]);
class Animals
{
    private string[] _names;
    public Animals()
    {
        _names = new string[] { "Tiger", "Lion" };
    }
    public string this[int index]
    {
        get => _names[index];
        set => _names[index] = value;
    }
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
***Indexer Demo.***
Here are the animals:
Tiger
Lion
```

**解释：**

该程序展示了 `get` 和 `set` 访问器都可以实现为表达式主体成员。自 C# 7.0 起，这已被允许。

**7.P12 假设在前一个程序中，我将下面这一行：**

```
Console.WriteLine(animals[1]);
```

**替换为下面这一行：**

```
Console.WriteLine(animals[2]);
```

**预期的输出是什么？**

**答案：**

在这种情况下，你将收到以下运行时错误：

```
System.IndexOutOfRangeException: 'Index was outside the bounds of the array.'
```

**作者注：** 在类似这样的程序中处理索引值时需要小心。例如，如果没有适当的验证，下面这行也会导致类似的错误：

```
animals[2] = "Cat";//Error again
```

因此，适当的验证可以使你的代码更安全。



### 接口中的属性和索引器

**7.P13 预测以下代码段的输出：**

```
Console.WriteLine("Case studies with the interfaces.");
IEmployee emp = new Employee("Sam", 1);
Console.WriteLine($"Name: {emp.Name}, ID:{emp.Id}");
interface IEmployee
{
public string Name { get; set; }
public int Id { get; set; }
}
class Employee : IEmployee
{
string _name;
int _id;
public Employee(string name, int Id)
{
this._name = name;
this._id = Id;
}
public string Name
{
get => _name;
set => _name = value;
}
public int Id
{
get => _id;
set => _id = value;
}
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
Case studies with the interfaces.
Name: Sam, ID:1
```

**作者注：** 你已经看到了一个接口属性的示例。

**7.P14 预测以下代码段的输出：**

```
Console.WriteLine("Case studies with the interfaces.");
IEmployee emp = new Employee("Kate", 2);
Console.WriteLine($"Name: {emp.Name}, ID:{emp.Id}");
interface IEmployee
{
public string Name { get; set; }
public int Id { get; set; }
}
class Employee : IEmployee
{
string _name;
int _id;
public Employee(string name, int Id)
{
this._name = name;
this._id = Id;
}
string IEmployee.Name
{
get => _name;
set => _name = value;
}
int IEmployee.Id
{
get => _id;
set => _id = value;
}
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
Case studies with the interfaces.
Name: Kate, ID:2
```

**作者注：** 该程序演示了属性的显式接口实现用法。

**7.P15 让我们分析一个更长的程序。其中包含一些辅助注释来帮助你理解代码。这段代码能编译吗？如果能，你能预测输出吗？**

```
Console.WriteLine("Case studies with the interfaces.");
IEmployee emp = new EmployeeStore();
// 根据 ID 获取员工姓名
Console.WriteLine($"The name of emp[0] is {emp[0]}");
Console.WriteLine($"The name of emp[1] is {emp[1]}");
Console.WriteLine($"The name of emp[2] is {emp[2]}");
Console.WriteLine("**************");
// 根据姓名获取员工 ID
Console.WriteLine($"The ID of Sam is {emp["Sam"]}");
Console.WriteLine($"The ID of Kate is {emp["Kate"]}");
Console.WriteLine($"The ID of Jack is {emp["Jack"]}");
class Employee
{
string _name;
int _id;
public Employee(string name, int Id)
{
this._name = name;
this._id = Id;
}
public int EmployeeId
{
get => _id;
}
public string Name
{
get => _name;
}
}
interface IEmployee
{
public string this[int id] { get; }
public int this[string name] { get; }
}
class EmployeeStore : IEmployee
{
Employee[] employees;
public EmployeeStore()
{
employees = new Employee[] {
new Employee("Sam", 1),
new Employee("Kate", 2),
new Employee("Jack", 3),
};
}
public string this[int id]
{
get => employees[id].Name;
}
public int this[string name]
{
get
{
int temp = 0;
if (name.Equals("Sam")) temp =
employees[0].EmployeeId;
if (name.Equals("Kate")) temp =
employees[1].EmployeeId;
if (name.Equals("Jack")) temp =
employees[2].EmployeeId;
return temp;
}
}
}
```

**答案：**

是的，这段代码可以成功编译并运行。你将得到以下输出：

```
Case studies with the interfaces.
The name of emp[0] is Sam
The name of emp[1] is Kate
The name of emp[2] is Jack
**************
The ID of Sam is 1
The ID of Kate is 2
The ID of Jack is 3
```

**解释：**

如果你能理解这个程序，说明你做得非常好。以下是关于该程序的一些关键点：

-   我们不必使用 `int` 作为索引。也可以使用其他类型（例如 `string`）。这就是为什么使用 `emp["Sam"]` 时，我可以获取他的 ID。因此，你可以决定如何定义具体的查找机制。
-   该程序还展示了索引器可以被重载。
-   该程序还表明，在特定的代码段中，`set` 访问器不是必需的。请注意，`EmployeeId` 和 `Name` 是只读属性。
-   尽管前面的代码可以编译和运行，但它并不是高质量的代码，因为我没有对这些索引进行适当的验证。因此，如果你尝试使用类似 `emp[3]` 的代码，可能会遇到运行时异常 `System.IndexOutOfRangeException`。原因不难理解：在这个程序中，有效的员工 ID 是 `1`、`2` 和 `3`。

### 附加问答

**7.P16 你能编译以下代码吗？如果能，你能预测输出吗？**

```
Console.WriteLine("***Indexers with multiple parameters.***");
IEmployee emp = new EmployeeStore();
// 根据姓名获取员工 ID
Console.WriteLine($"Does the employee Sam with ID 1 exist?
{emp["Sam", 1]}");
Console.WriteLine($"Does the employee Kate with ID 3 exist?
{emp["Kate", 3]}");
Console.WriteLine($"Does the employee Jack with ID 3 exist?
{emp["Jack", 3]}");
class Employee
{
string _name;
int _id;
public Employee(string name, int Id)
{
this._name = name;
this._id = Id;
}
}
interface IEmployee
{
public bool this[string name, int id] { get; }
}
class EmployeeStore : IEmployee
{
Employee[] employees;
public EmployeeStore()
{
employees = new Employee[] {
new Employee("Sam", 1),
new Employee("Kate", 2),
new Employee("Jack", 3),
};
}
public bool this[string name, int id]
{
get
{
bool temp = false;
if (name.Equals("Sam") && id == 1) temp = true;
if (name.Equals("Kate") && id == 2) temp = true;
if (name.Equals("Jack") && id == 3) temp = true;
return temp;
}
}
}
```

**答案：**

是的，这段代码可以成功编译并运行。你将得到以下输出：

```
***Indexers with multiple parameters.***
Does the employee Sam with ID 1 exist? True
Does the employee Kate with ID 3 exist? False
Does the employee Jack with ID 3 exist? True
```

**作者注：** 该程序演示了索引器可以接受多个参数，并且这些参数可以是不同的类型。

**7.P17 你能编译以下代码吗？**

```
Rectangle rect = new(5.5,10);
Console.WriteLine($"The area of the rectangle is {rect.Area}
square units.");
class Rectangle
{
double length, breadth;
public Rectangle(double length, double breadth)
{
this.length = length;
this.breadth = breadth;
}
public double Area
{
get => length * breadth;
}
}
```

**答案：**

是的，这段代码可以成功编译并运行。你将得到以下输出：

```
The area of the rectangle is 55 square units.
```

**解释：**

这段代码演示了属性可以根据其他数据进行计算。因此，在这个例子中，矩形的面积是根据其 `length` 和 `breadth` 计算得出的。

