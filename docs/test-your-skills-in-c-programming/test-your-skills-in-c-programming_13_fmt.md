# 6. 多态

问一位开发者：“面向对象编程（OOP）的基本特征是什么？”你会立刻听到回答：类（和对象）、继承、抽象、封装和多态是 OOP 最重要的特征。本章重点讨论多态。

通常，面向对象程序员会经历三个重要阶段。第一阶段，他们熟悉非面向对象的构造/结构。在这个阶段，他们使用判断语句、循环结构等。第二阶段，他们开始创建类和对象，并使用继承机制。最后，第三阶段，他们利用多态实现后期绑定，使程序更加灵活。这就是企业级代码经常大量使用多态代码的原因。但事实上，新手程序员很少能充分利用多态的强大功能。

本章将通过一些简单有趣的代码示例，帮助你回顾这一原则。我们将涵盖以下主题：

- 多态及其优势
- 抽象类及其用途
- 接口及其用途
- 不同类型的接口
- 使用以下方式编写多态代码：
    - 抽象类
    - 接口

每个主题都内容庞大。多年来，我们在 C#中看到了该领域的新特性。来看一个例子：早期，接口不能包含默认实现。从 C# 8.0 开始，这被允许了。但你必须记住相关限制（参见 6.P22 和 6.P23）。以前，接口可以包含方法、属性、索引器和事件。现在，接口还可以包含常量、运算符、嵌套类型、静态字段和静态构造函数。在本章中，我们将使用你在前几章已经见过的构造来讨论这些主题。现在，让我们回顾并测试你对这些主题的理解。

## 理论概念

本节包含关于多态的理论问答。

### 多态

**6.T1 什么是多态？**

**答案：**

多态是一个希腊词。我们用它来表示“*一个名字，多种形态*”。以宠物狗的行为为例：当它看到陌生人时，会生气并开始狂吠。但当它看到主人时，会发出不同的声音，行为也不同。在这两种情况下，狗都是用眼睛看，但根据观察结果，它的行为不同。

多态代码的工作方式与此类似。为了说明这一点，假设你听我说有一个方法可以对某些操作数进行加法运算。你的第一反应是什么？答案很简单：如果操作数是整数，你会期望得到整数的和。但如果操作数是字符串，你会期望得到拼接后的字符串。

你也可以考虑一下流行的搜索引擎，如 Google、Microsoft Bing 或 Yahoo。你知道它们都以自己的方式执行相同的基本任务（即搜索）。

多态可以分为两种类型。

- *编译时多态*：程序编译后，编译器就知道在哪种情况下调用哪个方法。这也称为*静态绑定*或*早期绑定*。
- *运行时多态*：实际的方法调用在运行时才确定，但在编译时，你无法预测程序运行时将调用哪个方法。考虑一个简单的用例：假设你在执行程序的第一行生成一个随机数。如果生成的数字是偶数，你将调用一个方法`Method1()`，它打印“Hello”；否则，你将调用一个同名的方法，但它打印“Hi”。现在，你会同意，只有当你执行程序时，才能看到哪个方法被调用（即编译器无法在编译时解析调用）。在程序执行之前，你无法预知会看到“Hello”还是“Hi”。这就是为什么它有时也被称为动态绑定或后期绑定。

**6.T2 你能举一个多态代码的例子吗？**

**答案：**

在我展示代码示例之前，你需要记住以下几点：

- 多态代码允许你使用以不同方式实现相同方法的派生类。这意味着这些类可以以自定义的方式执行相同的任务。
- 你使用`virtual`关键字标记基类方法。你知道`virtual`方法可以在派生类中被重写。因此，使用`virtual`关键字，你表明派生类可以根据需要提供父类方法的替代实现。当派生类这样做时，它也会用`override`关键字标记该方法。
- 在接下来的程序中，`Tiger`和`Dog`是`Animal`类的两个派生类。在`Animal`类内部，有一个名为`Sound()`的虚方法。`Animal`类的子类根据需要重写此方法。
- 理解当你使用`Dog dog = new Dog();`时，我们称之为“面向实现编程”。注意，在这种情况下，引用（变量）类型和对象都是同一类型。
- 现在到了有趣的部分：你可以不写`Dog dog = new Dog()`，而是写`Animal animal = new Dog();`，C#编译器对此是允许的。为什么？因为`Dog`类继承自`Animal`类。所以，它允许你在任何需要`Animal`对象的地方使用它们。（你可以理解这种设计背后的原因：老虎和狗都是动物，但反过来不一定成立。）
- 因此，当公共语言运行时（CLR）看到以下代码时：

```
Animal animal = new Tiger();
animal.Sound();
animal = new Dog();
animal.Sound();
```

它会在运行时确定调用哪个方法。这种编码方式被称为“*面向超类型编程*”，它为你提供了更大的灵活性。它允许你以多态的方式使用引用变量。

- 多态意味着“多种形态”，在这种情况下，你可以看到调用相同的方法会产生不同的行为。这种编码方式是多态的核心。

**注意** 你可以使用不同的语言构造编写多态代码，例如抽象类、接口、属性、索引器等。由于我们尚未讨论这些构造，我将先在不使用它们的情况下编写多态代码。

请查看以下程序及其输出：

```
Console.WriteLine("多态代码示例。");
Animal animal = new Tiger();
animal.Sound();
animal = new Dog();
animal.Sound();
class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("动物可以发出声音。");
    }
}
class Tiger: Animal
{
    public override void Sound()
    {
        Console.WriteLine("老虎咆哮。");
    }
}
class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("狗吠叫。");
    }
}
```

这段代码产生以下输出：

```
多态代码示例。
老虎咆哮。
狗吠叫。
```

**6.T3 我看到父类变量（引用）可以指向子类对象，但反向操作会出现编译时错误。以下是一个带有注释的示例代码片段：**

```
Animal animal = new Tiger();// 正确
Tiger tiger = new Animal();// 错误
```

**你能解释这种设计背后的原因吗？**

**答案：**

你可以说所有老虎都是动物，但反过来不一定成立，因为还有其他动物，比如狮子、猴子等。同样，在编程术语中，所有派生类都是基类，但反过来不一定成立。

因此，你可以对继承层次结构进行“is-a”测试，因为“is-a”的方向总是单向的。

### 抽象类

**6.T4 什么是抽象类？**

**答案：**

在 C# 中，没有方法体的方法被称为*抽象方法*。`abstract` 修饰符用于表示存在一些不完整的信息。因此，一个至少包含一个抽象方法的类也是不完整的，需要使用 `abstract` 关键字进行标记。这样的类被称为*抽象类*。

由于这些类是不完整的，因此无法从中实例化对象。抽象类的子类必须通过提供抽象类（即其父类）中定义的抽象方法的方法体来完成它。否则，它也是不完整的，并成为另一个抽象类。

以下是一个代码示例，其中 `Home` 是抽象类，其子类 `CompleteHome` 是一个具体类：

```
abstract class Home
{
    public abstract void ShowStatus();
}
class CompleteHome: Home
{
    public override void ShowStatus()
    {
        Console.WriteLine("The home construction is finished.");
    }
}
```

**注意**

根据 C# 语言参考，你可以将 `abstract` 修饰符应用于类、方法、属性、索引器和事件。

**6.T5 能否同时使用 `abstract` 和 `sealed` 关键字标记一个方法？**

**答案：**

不能。这就像你说你想探索 C#，但不会通过任何资料学习一样。类似地，通过声明 `abstract`，你希望跨派生类共享一些公共信息，并表明它们必须进行重写（即继承链需要增长），但同时，通过声明 `sealed`，你又想终止派生过程，使得继承链无法增长。这里你试图同时实现两个相反的约束。

### 接口

**6.T6 什么是接口？**

**答案：**

接口定义了一组特定的功能，而不指定如何实现它们。简单来说，接口定义了一个契约。让我们考虑一个现实世界的例子：当今世界的智能手机。你知道智能手机有一个触摸屏。这是用户用来拨号或连接互联网（使用移动热点）的接口。现在，仔细思考这个例子中的以下几点：

- 智能手机用户知道如何拨号，但可能不知道它是“如何”工作的。
- 当用户购买这款智能手机的升级型号时，用户期望看到类似的接口以获得更好的服务（例如高速连接和更快的互联网服务）。

类似地，在 C# 编程中，有一种称为*接口*的结构，它扮演着与前一个例子中提到的相同角色。微软文档（`https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces`）指出：

> 接口可以包含实例方法、属性、事件、索引器，或这四种成员类型的任意组合。接口可以包含静态构造函数、字段、常量或运算符。接口不能包含实例字段、实例构造函数或终结器。接口成员默认是公共的，你可以显式指定可访问性修饰符，例如 `public`、`protected`、`internal`、`private`、`protected internal` 或 `private protected`。`private` 成员必须具有默认实现。

按照惯例，C# 中的接口名称以大写字母 `I` 开头。以下是一个使用接口的示例：

```csharp
interface IAnimal
{
    void Sound();
}
class Tiger : IAnimal
{
    public void Sound()
    {
        Console.WriteLine("Tigers roar.");
    }
}
```

### 注意点

你可能会注意到一个重要变化：你可以为接口成员指定可访问性修饰符。因此，以下代码将在 .NET 6（支持 C# 10）中编译：

```csharp
interface ISomeInterface
{
    protected void Show(); // 在 C# 7.3 中会报错
}
```

但在 C# 7.3 中，你会遇到以下错误：

```
CS8703 修饰符 'protected internal' 在 C# 7.3 中对此项无效。请使用语言版本 '8.0' 或更高版本。
CS8707 目标运行时不支持接口成员的 'protected'、'protected internal' 或 'private protected' 可访问性。
```

### 6.T7 你能告诉我抽象类和接口之间的区别吗？

**答案：**

以下是一些区别：

- 在 C# 中，接口不允许有实例字段，但抽象类中可以存在实例字段。

- 接口可以继承自另一个接口。但它不能继承自抽象类。相反，抽象类可以继承自另一个抽象类或另一个接口。为了便于你参考，我提供以下带有注释的代码片段：

```csharp
interface IParent1 { }
abstract class Parent2 { }
interface IChild1 : IParent1 { } // 正确
abstract class Child2 : Parent2, IParent1 { } // 正确
interface IChild3 : Parent2 { } // 错误 CS0527
```

上一段代码的最后一行会引发以下编译时错误：

```
CS0527   接口列表中的类型 'Parent2' 不是接口
```

你还记得，接口通常包含行为契约。在 C# 8.0 之前，接口不能有具体方法。但抽象类可以完全实现或部分实现；也就是说，在抽象类中，你可以看到具体方法。然而，从 C# 8.0 开始，你可以拥有默认接口方法。

### 6.T8 如何在抽象类和接口之间做出选择？

**答案：**

我认为，如果你希望拥有集中式或默认的行为，抽象类是紧密相关对象的更好选择。此外，如果你想在类型中定义一些字段，你应该使用抽象类。

另一方面，通常接口实现是从头开始的。接口指明了“做什么”的某种规则/契约，但不会强制执行“如何做”的部分。它最适合为不相关的类提供通用功能。因此，接口中定义的功能可以被任何类型采用，无论该类型在继承层次结构中处于什么位置。

此外，当你尝试实现多重继承的概念时，接口是首选方案。

### 6.T9 如何使用接口实现多重继承的概念？

**答案：**

在 `6.P17` 中，你会看到这样一个例子。为了保持章节简洁，此处不再重复代码。

### 6.T10 使用接口有哪些好处？

**答案：**

以下是一些好处：

- 你可以编写多态代码。

- 你可以实现多重继承的概念。

- 你可以开发松耦合系统。

- 你可以获得对并行开发的支持。

### 6.T11 为什么需要显式接口实现？

**答案：**

假设一个类实现了两个具有相同签名方法的接口。那么，当你在这个类中为该方法提供实现时，将使用相同的实现（例如，当你编写多态代码时）。但你可能不希望这样。相反，你希望根据正在使用的接口来调用不同的实现。在这种情况下，你可以使用显式接口技术。我在本章中通过各种示例讨论了此功能。（参见 `6.P18` 和 `6.P20`。）

### 6.T12 什么是标记接口？

**答案：**

空接口被称为标签/标记接口。这里有一个例子：

```csharp
interface IMarkerInterface
{
}
```

在这种情况下，实现类不需要定义任何方法，因为接口本身没有任何此类方法。开发人员可能出于以下原因选择标记接口：

- 创建一个公共父类。

- 如果一个类（或结构）实现了一个接口，那么它的实例会隐式转换为该接口类型。

但微软建议避免使用它，而改用特性。`https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1040` 上的文档说明如下：

> “如果你的设计包含期望类型实现的空接口，那么你可能正在将接口用作标记或识别一组类型的方式。如果此识别将在运行时发生，那么正确的做法是使用自定义特性。”

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 基本概念

#### 6.P1 你能预测输出结果吗？

```csharp
Console.WriteLine("Understanding the new Keyword in C#.");
Parent parent = new Parent();
Console.WriteLine(parent.GetNumber(5));
Console.WriteLine(parent.GetNumber(5, 7));
Console.WriteLine("-----.");
parent = new Child();
Console.WriteLine(parent.GetNumber(5));
Console.WriteLine(parent.GetNumber(5, 7));
class Parent
{
    internal virtual int GetNumber(int i)=> i;
    public virtual int GetNumber(int i, int j)=> i + j;
}
class Child : Parent
{
    internal override int GetNumber(int i)=> i + 2;
    internal new int GetNumber(int i, int j)=> i + j + 15;
}
```

**答案：**

这段代码将产生以下输出：

```
Understanding the new Keyword in C#.

-----.

```

**解释：**

如果你将此代码与第 `5` 章的 `5.P22` 进行比较，你会发现它们非常相似，但这次你可以在输出中看到变化（注意最后一行）。输出的前两行很直接。但是等等！这次你也使用了多态的概念。这就是为什么父类引用被用来指向子类对象。所以，请看下面的代码：

```csharp
parent = new Child();
```

现在仔细注意以下几行：

```csharp
Console.WriteLine(parent.GetNumber(5));
Console.WriteLine(parent.GetNumber(5, 7));
```

当 `Parent` 类引用指向 `Child` 类对象，然后使用以下代码：

```csharp
parent.GetNumber(5);
```

它会调用 `Child` 类中重写的方法。但是，如果你使用以下代码：

```csharp
parent.GetNumber(5, 7);
```

它不会调用 `Child` 类中新定义的方法。如果你想从 `Child` 类中调用 `GetNumber(int i, int j)` 方法，你可以使用以下几行（类似于第 `5` 章的 `P5.22`）：

```csharp
Child child = new Child();
Console.WriteLine(child.GetNumber(5, 7));// 调用子类方法
```

以下是带注释的总结代码段，供你参考：

```csharp
parent = new Child();
// GetNumber(int i) 被标记为 override 关键字
Console.WriteLine(parent.GetNumber(5));// 调用派生类方法。
// GetNumber(int i, int j) 被标记为 new 关键字
Console.WriteLine(parent.GetNumber(5, 7));// 调用父类方法。
```

### 要点记忆

- 在 C# 中，所有方法默认是非虚拟的。但是，在 Java 中，它们默认是 `virtual` 的。因此，你需要标记 `override` 关键字以避免任何无意识的重写。

- C# 也使用 `new` 关键字来标记一个方法为非重写方法。

我提醒你，从 C# 9.0+ 开始，对于明显的类型，你可以简化`new`表达式。例如，你可以使用`Parent parent = new();`代替`Parent parent = new Parent()`，你可以参考以下链接：`https://docs.microsoft.com/en-gb/dotnet/fundamentals/code-analysis/style-rules/ide0090`。

## 6.P2 你能编译以下代码吗？

```csharp
Vehicle vehicle = new Vehicle();
vehicle.ShowCommonFeature();
vehicle.ShowSpecialFeature();
class Vehicle
{
    public virtual void ShowCommonFeature()
    {
        Console.WriteLine("Inside Vehicle.ShowCommonFeature");
    }
}
class Bus : Vehicle
{
    public override void ShowCommonFeature()
    {
        Console.WriteLine("Inside Bus.ShowCommonFeature");
    }
    public void ShowSpecialFeature()
    {
        Console.WriteLine("Inside Bus.ShowSpecialFeature");
    }
}
```

**答案：**

不能。你会收到以下编译时错误：

```
Error   CS1061   'Vehicle' does not contain a definition for 'ShowSpecialFeature' and no accessible extension method 'ShowSpecialFeature' accepting a first argument of type 'Vehicle' could be found (are you missing a using directive or an assembly reference?)
```

**解释：**

继承机制允许子类在其类定义中添加新方法。这本身没有问题，但当您使用父类引用来调用子类特有的方法时，问题就出现了。这是因为父类是在其子类之前创建的。因此，父类对其子类一无所知。这就是为什么父类引用具有限制性视图的原因。所以，在类似上下文中您需要小心。

## 6.P3 预测以下代码段的输出：

```csharp
Vehicle vehicle = new Bus();
vehicle.ShowCommonFeature();
class Vehicle
{
    public virtual void ShowCommonFeature()
    {
        Console.WriteLine("The basic features are added.");
    }
}
class Bus : Vehicle
{
    public override void ShowCommonFeature()
    {
        base.ShowCommonFeature();
        Console.WriteLine("The bus-specific features are added.");
    }
}
```

**答案：**

您将得到以下输出：

```
The basic features are added.
The bus-specific features are added.
```

**解释：**

您已经看到了`base`关键字的另一种常见用法。通过这种方法，您重写了一个方法，执行了旧方法所做的所有操作，然后添加了更多内容。

### 抽象类案例研究

## 6.P4 预测以下代码段的输出：

```csharp
Home home = new CompleteHome();
home.ShowStatus();
abstract class Home
{
    public abstract void ShowStatus();
}
class CompleteHome : Home
{
    public override void ShowStatus() =>
        Console.WriteLine("The home construction is finished.");
}
```

**答案：**

此代码将编译，并产生以下输出：

```
The home construction is finished.
```

**解释：**

您已经看到了抽象类的一种常见用法。请注意，派生类`CompleteHome`提供了`ShowStatus()`方法的完整实现。

## 6.P5 您能编译以下代码吗？

```csharp
class Shape
{
    public void About()
    {
        // Some code
    }
    public void ShowArea()
    {
        // Some code
    }
    public abstract void SpecialFeature();
}
```

**答案：**

不能。在这种情况下，您将看到以下错误：

```
CS0513   'Shape.SpecialFeature()' is abstract but it is contained in non-abstract type 'Shape'
```

**解释：**

如果一个类包含抽象方法，那么这个类本身是不完整的。因此，您需要使用`abstract`关键字标记`Shape`类。

## 6.P6 您能编译以下代码吗？

```csharp
abstract class Shape
{
    public void About()
    {
        // Some code
    }
    public void ShowArea()
    {
        // Some code
    }
}
```

**答案：**

可以。此代码没有编译时错误。但需要注意的是，您不能创建此类的实例，因为您将其声明为抽象类。您可以这样做来强制用户从`Shape`的派生类进行实例化。

## 6.P7 您能编译以下代码吗？

```csharp
Shape shape = new Shape();
abstract class Shape
{
    public void About()
    {
        // Some code
    }
    public void ShowArea()
    {
        // Some code
    }
    public abstract void SpecialFeature();
}
```

**答案：**

不能。在这种情况下，您将看到以下错误：

```
CS0144   Cannot create an instance of the abstract type or interface 'Shape'
```

## 6.P8 预测以下代码段的输出：

```csharp
Animal monkey = new Monkey("black");
monkey.Run();
monkey.Jump();
abstract class Animal
{
    string? color;
    public Animal(string color)
    {
        Console.WriteLine($"Instantiating an animal with {color} color.");
    }
    public void Run() =>
        Console.WriteLine("It can run.");
    public abstract void Jump();
}
class Monkey : Animal
{
    public Monkey(string color) : base(color) =>
        Console.WriteLine("It becomes a monkey.");
    public override void Jump() =>
        Console.WriteLine("It can jump.");
}
```

**答案：**

此代码将编译并产生以下输出：

```
Instantiating an animal with black color.
It becomes a monkey.
It can run.
It can jump.
```

**解释：**

此代码展示了以下几点：

*   抽象类可以包含字段。（注意`color`参数。）

*   派生类必须为抽象类中定义的抽象方法提供完整的实现。（注意`Jump()`方法。）

*   派生类可以使用抽象类中定义的具体方法。（注意`Run()`方法。）

*   遵循构造初始化顺序，基类在派生类之前被实例化。

## 6.P9 您能编译以下代码吗？

```csharp
abstract class Shape
{
    public abstract void AboutMe();
    public abstract void ShowArea();
}
class Polygon : Shape
{
    public override void AboutMe() =>
        Console.WriteLine("Polygon");
}
```

**答案：**

不能。您将看到以下错误：

```
CS0534   'Polygon' does not implement inherited abstract member 'Shape.ShowArea()'
```

**解释：**

简单的规则如下：如果您想创建一个类的对象，该类必须是完整的；也就是说，它不应包含任何抽象方法。因此，如果子类无法提供所有抽象方法的实现（即方法体），它应该再次使用`abstract`关键字标记自身，如下所示：

```
abstract class Shape
{
public abstract void AboutMe();
public abstract void ShowArea();
}
abstract class Polygon : Shape
{
public override void AboutMe()=>
Console.WriteLine("Polygon");
}
```

**6.P10 您能编译以下代码吗？**

```
abstract sealed class Shape
{
public abstract void AboutMe();
public void ShowArea()
{
// Some code
}
}
```

**答案：**

不能。您将看到以下错误：

```
CS0418   'Shape': an abstract type cannot be sealed or static
```

**6.P11 您能编译以下代码吗？**

```
abstract class Shape
{
public abstract Shape()
{
// Some code
}
public void AboutMe()
{
// Some code
}
}
```

**答案：**

在 C# 编程中，您不能使用`abstract`或`sealed`关键字标记构造函数。在这种情况下，您将看到以下错误：

```
CS0106   The modifier 'abstract' is not valid for this item
```

### 接口案例研究

**6.P12 你能预测输出结果吗？**

```
Console.WriteLine("接口案例研究。");
IAnimal animal = new Tiger();
animal.Sound();
animal = new Dog();
animal.Sound();
interface IAnimal
{
void Sound();
}
class Tiger : IAnimal
{
public void Sound()
{
Console.WriteLine("老虎咆哮。");
}
}
class Dog : IAnimal
{
public void Sound()
{
Console.WriteLine("狗吠叫。");
}
}
```

**答案：**

这段代码可以编译并产生以下输出：

```
接口案例研究。
老虎咆哮。
狗吠叫。
```

**解释：**

你已经了解了如何使用接口和多态代码。

**6.P13 你能编译以下代码吗？**

```
Console.WriteLine("案例研究-6.P13");
interface IAnimal
{
void Sound();
void Run();
}
class Tiger : IAnimal
{
public void Sound()=> Console.WriteLine("老虎咆哮。");
}
```

**答案：**

不能。在这种情况下，你会看到以下错误：

```
CS0535   'Tiger' 未实现接口成员 'IAnimal.Run()'
```

**解释：**

一个类需要实现接口的所有方法；否则，它需要用`abstract`关键字标记自身。如果你不想在`Tiger`类中提供`Run()`方法的实现，这里有一个可能的修复方案：

```
// 其余代码已省略
abstract class Tiger : IAnimal
{
public abstract void Run();
public void Sound()=>
Console.WriteLine("老虎咆哮。");
}
```

**6.P14 你能编译以下代码吗？**

```
IAnimal tiger = new BengalTiger();
tiger.Sound();
tiger.Run();
interface IAnimal
{
void Sound();
void Run();
}
abstract class Tiger : IAnimal
{
public abstract void Run();
public void Sound() => Console.WriteLine("老虎咆哮。");
}
class BengalTiger : Tiger
{
public override void Run() =>
Console.WriteLine("孟加拉虎跑得很快。");
}
```

**答案：**

能。这段代码可以编译并运行，产生以下输出：

```
老虎咆哮。
孟加拉虎跑得很快。
```

**6.P15 你能编译以下代码吗？**

```
IElectronicDevice laptop = new IdeaPad330S();
laptop.ShowConfiguration();
laptop.DisplayStorage();
interface IElectronicDevice
{
void DisplayStorage();
void ShowConfiguration();
}
class Laptop
{
public virtual void ShowConfiguration()
{
Console.WriteLine("笔记本电脑必须有一个操作系统和内存。");
}
}
class IdeaPad330S : Laptop, IElectronicDevice
{
public override void ShowConfiguration()
{
base.ShowConfiguration();
Console.WriteLine("一台 IdeaPad330S 支持 Windows 操作系统、4GB 内存和 1TB HDD 存储。");
}
public void DisplayStorage()=>
Console.WriteLine("一台 IdeaPad330S 有 1TB HDD 存储。");
}
```

**答案：**

能。这段代码可以编译并运行，产生以下输出：

```
笔记本电脑必须有一个操作系统和内存。
一台 IdeaPad330S 支持 Windows 操作系统、4GB 内存和 1TB HDD 存储。
一台 IdeaPad330S 有 1TB HDD 存储。
```

**6.P16 假设在前面的代码段中，你将`Ideapad330s`类定义如下：**

```
class IdeaPad330S : IElectronicDevice, Laptop
{
// 其余代码已省略
}
```

**现在代码能编译吗？**

**答案：**

不能。你会看到以下错误：

```
CS1722   基类 'Laptop' 必须出现在任何接口之前。
```

**解释：**

前面的错误描述是不言自明的。当一个类继承自另一个类（前提是该类未被密封或没有其他类似约束）和一个接口时，你需要记住*位置标记法*。父类放在第一位，后面跟一个逗号，然后是接口名称，如下所示：

```
class ChildClass: BaseClass,IInterface1,IInterface2
{
// 一些代码
}
```

**6.P17 你能编译以下代码吗？**

```
SuperCar car = new ();
Console.WriteLine("汽车详情：");
Console.WriteLine($"有空调吗？{car.AirConditioner()}");
Console.WriteLine($"轮子数量：{car.ShowNumberOfWheels()}");
interface IWheels
{
int ShowNumberOfWheels();
}
interface IACFacility
{
bool AirConditioner();
}
class SuperCar : IACFacility, IWheels
{
public bool AirConditioner() => true;
public int ShowNumberOfWheels() => 4;
}
```

**答案：**

能。这段代码可以编译并运行，产生以下输出：

```
汽车详情：
有空调吗？True
轮子数量：4
```

**解释：**

这个例子展示了你可以使用 C# 中的接口实现多重继承的概念。你可能也注意到了，我使用了一个简化的`new()`语句。所以，下面这行代码`SuperCar car = new ();`也能编译。

**6.P18 你能编译以下代码吗？**

```
IVehicle car = new Car();
car.Describe();
interface IVehicle
{
void Describe();
}
class Car : IVehicle
{
void IVehicle.Describe()
{
Console.WriteLine("这是一辆汽车。");
}
}
```

**答案：**

能。这段代码可以编译并运行，产生以下输出：

```
这是一辆汽车。
```

**解释：**

这里我编写了一些多态代码。此外，你还看到了一个*显式接口实现*。请注意，在显式接口实现中，方法名称前面带有接口名称，例如 `<接口名称>.方法名称(){...}`。

**6.P19 你能编译以下代码吗？**

```
XyzCar car = new ();
car.Describe();
interface IVehicle
{
void Describe();
}
interface ICompany
{
void Describe();
}
class XyzCar : IVehicle,ICompany
{
public void Describe()=>
Console.WriteLine("这是一辆来自 XYZ 公司的汽车。");
}
```

**答案：**

能。这段代码可以编译并运行，产生以下输出：

```
这是一辆来自 XYZ 公司的汽车。
```

**解释：**

位于 `https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces/explicit-interface-implementation` 的微软文档说明如下：

> *如果一个类实现了两个包含相同签名成员的接口，那么在类上实现该成员将导致两个接口都使用该成员作为其实现。*

**6.P20 你能编译以下代码吗？**

```
Console.WriteLine("实验隐式和显式接口实现。");
XyzCar car = new();
car.Describe();
((IVehicle)car).Describe();
((ICompany)car).Describe();
// 案例研究-6.P20
interface IVehicle
{
void Describe();
}
interface ICompany
{
void Describe();
}
class XyzCar : IVehicle, ICompany
{
public void Describe() =>
Console.WriteLine("这是一辆来自 XYZ 公司的汽车。");
void IVehicle.Describe() =>
Console.WriteLine("实现 IVehicle.Describe()。");
void ICompany.Describe() =>
Console.WriteLine("实现 ICompany.Describe()。");
}
```

**答案：**

能。这段代码可以编译并运行，产生以下输出：

```
实验隐式和显式接口实现。
这是一辆来自 XYZ 公司的汽车。
实现 IVehicle.Describe()。
实现 ICompany.Describe()。
```

**解释：**

当接口具有相同签名的方法时，你看到了显式接口实现的力量。在这种情况下，你可能不希望为两个接口调用相同的实现。

为了实现这一点，你通过指定的接口调用类成员。我们通过在类成员前面加上接口名称和一个句点来命名它。

**6.P21 你能编译以下代码吗？**

```
Console.WriteLine("实验默认接口方法。");
IVehicle vehicle = new Car();
vehicle.Describe();
interface IVehicle
{
internal void Describe()=>
Console.WriteLine("XYZ 公司制造了这辆车。");
}
class Car : IVehicle
{
}
```

**答案：**

能。这段代码可以编译并运行，产生以下输出：

```
Experimenting with a default interface method.
The XYZ company makes this car.
```

**解释：**

你已经看到了一种调用默认接口方法的方式（从 C# 8.0 开始，这是允许的）。

**6.P22 以下代码能编译吗？**

```
Console.WriteLine("Experimenting a default interface method.");
Car car = new();
car.Describe();
interface IVehicle
{
    internal void Describe() =>
        Console.WriteLine("The XYZ company makes this car.");
}
class Car : IVehicle
{
}
```

**答案：**

不能。这次你会看到以下错误：

```
CS1061   'Car' does not contain a definition for 'Describe' and no accessible extension method 'Describe' accepting a first argument of type 'Car' could be found (are you missing a using directive or an assembly reference?)
```

**解释：**

微软文档（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces/explicit-interface-implementation`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces/explicit-interface-implementation)）对此类错误说明如下：

> *如果类从接口继承了方法实现，则只能通过接口类型的引用来访问该方法。继承的成员不会作为公共接口的一部分出现。*

在类似情况下，你可以重写默认接口方法。你可以应用显式接口实现，也可以将其重写为公共方法。以下是一些示例代码：

```
Car car = new();
car.Describe(); // 现在可以了
// 调用显式接口实现
((IVehicle)car).Describe();
interface IVehicle
{
    internal void Describe() =>
        Console.WriteLine("The XYZ company makes this car.");
}
class Car : IVehicle
{
    internal void Describe()
    {
        Console.WriteLine("Overriding the default interface method.");
        // 其他代码（如果有）
    }
    void IVehicle.Describe()
    {
        Console.WriteLine("Explicitly overriding the default interface method.");
        // 其他代码（如果有）
    }
}
```

**6.P23 以下代码能编译吗？**

```
Console.WriteLine("Can an interface inherit from a class?");
class SomeClass
{
    // 一些代码
}
interface ISomeInterface : SomeClass { }
```

**答案：**

不能。你会看到以下错误：

```
CS0527   Type 'SomeClass' in interface list is not an interface
```

**解释：**

你必须记住，接口可以继承自一个或多个基接口，但不能继承自类。类或结构可以包含一些实现。因此，如果允许接口继承自它们，接口可能会包含实现，这与接口的核心目标相悖。

**6.P24 以下代码能编译吗？**

```
Console.WriteLine("Can an interface contain fields?");
interface ISomeInterface
{
    int _flag;
}
```

**答案：**

不能。你会看到以下错误：

```
CS0525   Interfaces cannot contain instance fields.
```

**解释：**

微软文档通过以下说明确认了这一点（你可以参考 [`https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces`](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces)）：

> *接口不得声明实例数据，例如字段、自动实现的属性或类似属性的事件。*

**6.P25 以下代码能编译吗？**

```
Console.WriteLine("Can an tag an interface method with the abstract keyword?");
interface ISomeInterface
{
    abstract void Show();
}
```

**答案：**

从 C# 8.0 开始，这段代码可以编译并运行。但在早期版本中，你会看到错误。例如，如果你在 .NET Framework 4.5 中使用此接口定义，你会看到以下编译时错误：

```
CS8703   The modifier 'abstract' is not valid for this item in C# 7.3. Please use language version '8.0' or greater.
```

**6.P26 以下代码能编译吗？**

```
Console.WriteLine("Can an interface contain a class?.");
public interface ISample
{
    public class SomeClass
    {
    }
}
```

**答案：**

如果你在 C# 8 之前运行此代码，你会看到编译时错误。但现在这是正确的行为。如果有兴趣，你可以参考 [`https://github.com/dotnet/docs/issues/28427`](https://github.com/dotnet/docs/issues/28427)。

### 一个 C# 11 特性

**6.P27 以下代码能编译吗？**

```
Console.WriteLine("Testing a C#11 feature");
public interface ISample
{
    static abstract void ShowInterfaceName();
}
```

**答案：**

如果你在 C# 10 之前运行此代码，你会看到编译时错误。示例如下：

```
CS8703   The modifier 'abstract' is not valid for this item in C# 10.0. Please use language version 'preview' or greater.
```

这条消息不言自明。因此，你明白这个特性是在 C# 11 中添加的。但你需要记住，只有非字段的接口成员才能是 `static abstract`。所以，如果你编写如下代码：

```
public interface ISample
{
    static abstract int SomeFlag; // ERROR CS0681
}
```

你会看到以下错误：

`CS0681 The modifier 'abstract' is not valid on fields. Try using a property instead.`

简而言之，你可以记住以下带有支持注释的代码片段：

```
public interface ISample
{
    // static abstract int SomeFlag1; // ERROR CS0681
    // CA 2211: 非常量字段不应可见
    static int SomeFlag2 = 1; // 可以，但有警告消息 (CA2211)
    // int _someFlag3; // ERROR CS0525
    const int SomeFlag3 = 3;
    static abstract void ShowInterfaceName1(); // 可以
    void ShowInterfaceName(); // 可以
}
```

**注意** 在第 15 章中，你将看到如何测试预览特性。在那里你也会看到一些新特性。