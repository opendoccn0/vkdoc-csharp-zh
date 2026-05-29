# 5. 继承

没有人喜欢为了创建一个应用程序而反复编写相同的代码。事实上，新手程序员常常喜欢复制粘贴现有代码，然后修改这些代码以满足需求。而专家程序员知道这不是一种推荐的做法。为什么？简短的回答是，你会继承任何现有的错误。此外，当你复制粘贴一段代码并在应用程序的不同部分开始使用它时，你会引入大量重复代码。结果，整体维护变得困难，因为一个地方的更新要求你找到并更新所有其他出现该代码的地方。那么，有哪些替代方案呢？你知道一个可能的答案：继承。本章涵盖以下主题：

* 继承及其类型

* 方法和构造函数重载

* 方法重写

* `virtual`、`override` 和 `new` 关键字的使用

* `sealed` 关键字的使用

* 协变和逆变的入门讨论

现在让我们回顾并测试你对这些主题的理解。

## 理论概念

本节包含关于继承的理论问答。

### 基本概念

**5.T1 继承是什么意思？**

**答案：**

继承的主要目标是促进代码复用并消除冗余。通过使用这个概念，你可以通过将一个类扩展为该类的更具体类型来重用该类。因此，这个子类可以获得其父类的特性/特征。用编程术语来说，我们说子类是从另一个类*派生*出来的，这个类被称为它的*父类*（或*基类*）。因此，父类位于类层次结构中更高的层级。

通常，你会处理四种类型的继承。

* *单继承*：一个子类从一个基类派生。

* *层次继承*：多个子类可以从一个基类派生。

* *多级继承*：父类有一个孙子类。

* *多重继承*：一个子类可以从多个父类派生。

要点记忆

* C# 不支持通过类实现多重继承；也就是说，一个子类不能从多个父类派生。要处理这种情况，你可以使用接口。

* 还有另一种类型的继承，称为*混合继承*。它是两种或多种继承类型的组合。

### 继承的类型

**5.T2 你能用代码示例演示每种继承类型吗？**

**答案：**

供你参考，这里我总结了每种继承类型。

**单继承**

一个子类从一个父类派生。图 5-1 展示了这种继承类型。

![](img/527480_1_En_5_Fig1_HTML.jpg)

单继承示意图。子类通过向上的箭头连接到其上方的父类。

图 5-1

单继承

以下是一些示例代码：

```
// 单继承演示
class Parent
{
// 一些代码
}
class Child : Parent
{
// 一些代码
}
```

**层次继承**

多个子类可以从一个父类派生。图 5-2 展示了这种继承类型。

![](img/527480_1_En_5_Fig2_HTML.jpg)

层次继承示意图。通过使用箭头，子类 1 和 2 与它们上方的父类形成一个三角形结构。

图 5-2

层次继承

以下是一些示例代码：

```
// 层次继承演示
class Parent
{
// 一些代码
}
class Child1 : Parent
{
// 一些代码
}
class Child2 : Parent
{
// 一些代码
}
```

**多级继承**

父类可以有一个孙子类。图 5-3 展示了这种继承类型。

![](img/527480_1_En_5_Fig3_HTML.jpg)

多级继承示意图。孙子类连接到其上方的子类，而子类又连接到顶部的父类。两个箭头帮助实现这三个元素之间的连接。

图 5-3

多级继承

以下是一些示例代码：

```
// 多级继承演示
class Parent
{
// 一些代码
}
class Child : Parent
{
// 一些代码
}
class Grandchild : Child
{
// 一些代码
}
```

**多重继承**

一个子类可以从多个父类派生。但这种类型的继承在 C# 中不支持通过类实现。你需要学习接口。图 5-4 展示了这种继承类型。

![](img/527480_1_En_5_Fig4_HTML.jpg)

多重继承示意图。子类通过箭头分别连接到左上方的父类 1 和右上方的父类 2。

图 5-4

多重继承

以下是一些示例代码：

```
// 多重继承演示。
interface IParent1
{
// 一些代码
}
interface IParent2
{
// 一些代码
}
class MyClass : IParent1, IParent2
{
// 一些代码
}
```

**作者注：** 由于 C# 不支持通过类实现多重继承，我将在第 6 章中展示如何使用接口来演示这种继承类型。

### 继承的不同方面

**5.T3 在 C# 编程中使用继承时，你需要了解什么？**

**答案：**

以下是一些典型要点：

- 在 C# 中，`Object` 是 .NET Framework 中所有类的根。换句话说，`System.Object` 是类型层次结构中的最终基类。

- 除了构造函数（实例和静态）和析构函数之外，所有成员都会被继承（即，与访问说明符无关）。但由于其可访问性限制，所有继承的成员在子/派生类中可能并非都可访问。

- 子类可以添加新成员，但不能移除父类成员的定义。（就像你可以为自己选择一个新名字，但不能改变你父母的姓氏。）

- 继承层次结构是可传递的；也就是说，如果类 C 继承自类 B，而类 B 又派生自类 A，那么类 C 包含类 B 和类 A 的所有成员。

**5.T4 你之前说过私有成员也会被继承。这是正确的吗？**

**答案：**

是的。

**5.T5 我如何验证私有成员也会被继承这一事实？**

**答案：**

你可以参考以下程序并分析输出：

```
B obB = new B();
// 这证明了 'a' 也被继承了。
// 请查看错误信息。
Console.WriteLine(obB._flag1); // 'A._flag1' 由于其保护级别
// 而不可访问
Console.WriteLine(obB._flag2); // 'B' 不包含 '_flag2'
// 的定义等。
class A
{
private int _flag1;
}
class B : A
{
}
```

一旦你尝试编译上述程序，你会看到以下错误信息：

```
Error   CS0122   'A._flag1' 由于其保护级别而不可访问
Error   CS1061   'B' 不包含 '_flag2' 的定义，并且找不到可访问的扩展方法 '_flag2' 接受类型为 'B' 的第一个参数（是否缺少 using 指令或程序集引用？）
```

你可以看到有两种不同类型的错误：`CS0122` 和 `CS1061`。

- `CS0122`：这表明来自类 A 的私有成员 `_flag1` 在子类 B 中被继承了。

- `CS1061`：你还用了一个在此类层次结构中不存在的字段（即，该字段不存在——既不在 A 中也不在 B 中）来检验这个案例。当你尝试使用 B 类型的对象访问该成员时，遇到了一个不同的错误。因此，如果 `_flag1` 在类 B 中不存在，那么你应该会得到一个类似的错误。

**5.T6 为什么 C# 不支持通过类实现多重继承？**

**答案：**

主要原因是为了避免歧义。它在典型场景中可能会引起混淆；例如，假设你的父类中有一个名为 `Show()` 的方法。我们进一步假设父类有多个子类——`Child1` 和 `Child2`，它们根据各自的需求重新定义（用编程术语来说，就是重写）了该方法。代码可能如下所示：

```
class Parent
{
public void Show()
{
Console.WriteLine("I am in Parent");
}
}
class Child1 : Parent
{
public void Show()
{
Console.WriteLine("I am in Child-1");
}
}
class Child2 :Parent
{
public void Show()
{
Console.WriteLine("I am in Child-2");
}
}
```

现在，假设有一个新类 `GrandChild`，它同时派生自 `Child1` 和 `Child2`，但没有重写 `Show()` 方法。见图 5-5。

![](img/527480_1_En_5_Fig5_HTML.jpg)

一个典型多重继承的菱形图。孙子类分别连接到左上和右上的子类 1 和子类 2。然后，子类 1 和子类 2 连接到顶部的单个父类。在示例关系中可以看到四个箭头。

**图 5-5** 一个典型的多重继承示例

现在你遇到了一个歧义：孙子类将从哪个类继承/调用 `Show()` 方法——`Child1` 还是 `Child2`？为了避免这种类型的歧义，C# 不支持通过类实现多重继承。这被称为*菱形问题*。

所以，如果你像这样编码：

```
class Grandchild : Child1, Child2 // 错误
{
public void Show()
{
Console.WriteLine("Inside the Grandchild class.");
}
}
```

C# 编译器将显示以下错误：

```
CS1721   类 'Grandchild' 不能有多个基类：'Child1' 和 'Child2'
```

**5.T7 为什么 C++ 设计者支持多重继承？看起来菱形问题也会影响他们。**

**答案：**

我可以分享我的观点：他们可能不想放弃多重继承（即，他们希望包含这个特性以使语言更丰富）。他们把这个特性给了开发者，但将正确使用的控制权留给了开发者自己。

另一方面，C# 设计者希望避免由于这种支持而导致的任何意外结果。他们只是想让语言更简单，更不容易出错。

**5.T8 C# 中有混合继承吗？**

**答案：**

混合继承是两种或多种继承类型的组合。所以，这个问题的答案是肯定的，前提是你不要尝试组合任何通过类实现的多重继承类型。否则，C# 编译器会立即提出异议。

**5.T9 有时我不确定：在继承层次结构中，哪个应该是父类，哪个应该是子类？我该如何处理这种情况？**

**答案：**

你可以尝试记住一个简单的陈述：足球运动员是运动员，但反过来不一定成立。或者，公共汽车是交通工具，但反过来不一定成立。这种“is-a”测试可以帮助你决定谁应该是父类；例如，“运动员”是父类，“足球运动员”是子类。

你也可以应用这个“is-a”测试来预先确定是否可以将一个类放在同一个继承层次结构中。

**5.T10 在我看来，子类可以使用其基类的方法。但是，有没有什么方法可以让超类使用其子类的方法呢？**

**答案：**

没有。你可以认识到这样一个事实：父类/基类在其子类之前就已经准备好了，所以它不应该对其子类的方法有任何了解。它只是宣布一些东西（想想一些契约/方法），这些东西可以被其子类使用。它只是给予，而不期望从子类那里得到任何回报。

如果你仔细观察，你会发现“is-a”测试是单向的（例如，足球运动员总是运动员，但反过来不一定成立，所以不存在反向继承的概念）。

**5.T11 在面向对象编程（OOP）中，继承帮助我们重用行为。有没有其他方法可以实现这一点？**

**答案：**

有的。尽管继承的概念在很多地方都有使用，但它并不能在所有可能的情况下都提供最佳解决方案。为了更好地理解它，你需要理解设计模式的概念。在这种情况下，一个常见的替代方案是使用组合的概念，你可能会在各种应用程序中注意到这一点。

**5.T12 看起来，当开发者为应用程序创建一个方法时，他们应该总是通过继承的概念来重用同一个方法，以避免重复劳动。这种理解正确吗？**

**答案：**

完全不是。你不能以这种方式泛化继承。这取决于应用程序的性质。例如，假设有人已经创建了一个 `Show()` 方法来描述 `Car` 类的详细信息。现在假设你也创建了一个名为 `Animal` 的类，并且你也需要用一种方法描述动物的特征。假设你也认为 `Show()` 这个名字最适合你的方法。

在这种情况下，既然你已经在名为 `Car` 的类中有了一个 `Show()` 方法，并且如果你认为你需要为你的 `Animal` 类重用这个方法，你会写出类似这样的代码：`class Animal : Car{...}`。

现在思考一下：这样的设计好吗？你一定会同意，汽车和动物之间没有任何关系。因此，你不应该将它们放在同一个继承层次结构中。

**5.T13 为什么使用 `sealed` 关键字？**

**答案：**

这个关键字可以帮助你防止一个类（或方法）被继承。

**5.T14 如何继承构造函数或析构函数？**

**答案：**

构造函数和析构函数不能被继承。

**作者注：** 在此上下文中，你需要注意，使用 `base` 关键字，派生类构造函数可以调用父类构造函数。在 5.P3 中，你将看到一个这样的示例。

**T5.15 什么是方法重载？**

**答案：**

方法重载意味着你可以有多个同名但签名不同的方法。理想情况下，方法名、参数的数量、类型以及参数的顺序共同构成了方法的签名。C# 编译器可以区分同名但参数不同的方法。例如，C# 编译器可以区分 `double Add(double x){..}` 与 `int Add(int x) {..}` 或 `double Add(double x, double y){...}` 是不同的。你还需要记住，方法重载不包括参数名称，只包括它们的类型。

**T5.16 什么是方法签名？**

**答案：**

MSDN 文档（`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods#:~:text=see%20Lambda%20expressions.-,Method%20signatures,method%2C%20and%20any%20method%20parameters`）指出：

> *方法在类、结构或接口中声明，通过指定访问级别（如 public 或 private）、可选修饰符（如 abstract 或 sealed）、返回值、方法名称以及任何方法参数。这些部分共同构成了方法的签名。*

MSDN 还指出：

> *就方法重载而言，方法的返回类型不属于方法签名的一部分。然而，在确定委托与其指向的方法之间的兼容性时，返回类型是方法签名的一部分。*

**作者注：** 你将在第 10 章中看到关于委托的讨论。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提到命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 基础知识

**5.P1 预测以下代码段的输出：**

```
GrandChild grandChild = new GrandChild();
class Parent
{
    public Parent()
    {
        Console.WriteLine("父类构造函数被调用。");
    }
}
class Child : Parent
{
    public Child()
    {
        Console.WriteLine("子类构造函数被调用。");
    }
}
class GrandChild : Child
{
    public GrandChild()
    {
        Console.WriteLine("孙类构造函数被调用。");
    }
}
```

**答案：**

```
父类构造函数被调用。
子类构造函数被调用。
孙类构造函数被调用。
```

**解释：**

构造函数的调用遵循从父类到子类的路径。

**作者注：**

如果你了解 C# 中的表达式主体定义，你会知道我可以将前面的代码重写如下：

```
GrandChild grandChild = new GrandChild();
class Parent
{
    public Parent()=> Console.WriteLine("父类构造函数被调用。");
}
class Child : Parent
{
    public Child()=> Console.WriteLine("子类构造函数被调用。");
}
class GrandChild : Child
{
    public GrandChild()=> Console.WriteLine("孙类构造函数被调用。");
}
```

注意

表达式主体定义有助于编写更简洁、更易读的代码。许多入门级程序员对此不太确定。因此，在本书中，我采用了混合方法：在某些代码段中使用它们，在其他代码段中则不使用。这种方法可以帮助你理解两种类型的代码。

**5.P2 预测以下代码段的输出：**

```
B obB = new B();
Console.WriteLine($"x={obB.x}");
Console.WriteLine($"y={obB.y}");
class A
{
    internal int x = 1;
}
class B : A
{
    internal int y = x + 2;
}
```

**答案：**

此程序将无法编译。你将看到以下错误：

```
Error   CS0236   字段初始值设定项无法引用非静态字段、方法或属性 'A.x'
```

**作者注：** 关于这个主题有很多讨论。前面示例中的语句 `y = x + 2;` 等同于 `y = this.x + 2`；`this` 表示当前对象。因此，如果我们想进行像 `this.x` 这样的调用，需要先完成当前对象的初始化。但在某些情况下，当前对象可能尚未完成（例如，如果 `x` 是一个属性而不是字段，该属性尚未创建，或者它是另一个实例的一部分等）。你还应该记住，构造函数就是为了处理这种初始化而创建的。因此，如果允许这种类型的构造，它们也可能质疑构造函数存在的意义。

我认为阅读以下 MSDN 资源是值得的：

*   `https://blogs.msdn.microsoft.com/ericlippert/2008/02/15/why-do-initializers-run-in-the-opposite-order-as-constructors-part-one/`

*   `https://blogs.msdn.microsoft.com/ericlippert/2008/02/18/why-do-initializers-run-in-the-opposite-order-as-constructors-part-two/`

**5.P3 预测以下代码段的输出：**

```
Child child = new Child(1, 2);
child.Display();
class Parent
{
protected int a;
public Parent() { }
public Parent(int a)
{
this.a = a;
}
}
class Child : Parent
{
internal int b;
public Child(int a, int b) : base(a)
{
this.b = b;
}
public void Display()
{
Console.WriteLine("初始化的值是：");
Console.WriteLine($"a={a}");
Console.WriteLine($"b={b}");
}
}
```

**答案：**

```
初始化的值是：
a=1
b=2
```

**解释：**

你已经看到了 `base` 关键字的一种用法，即用它来调用父类构造函数。这在决定在创建派生类实例之前应调用哪个基类构造函数时非常有用。

**5.P4 预测以下代码段的输出：**

```csharp
Employee emp = new ();
emp.DisplayInfo();
class Person
{
    protected string ssn = "123-45-6789";
    protected string name = "K. Peterson";
    protected void GetInfo()
    {
        Console.WriteLine($"Name: {name}");
        Console.WriteLine($"SSN: {ssn}");
    }
}
class Employee : Person
{
    private string id;
    public Employee() => id = "E001";
    public void DisplayInfo()
    {
        base.GetInfo();
        Console.WriteLine($"ID: {id}");
    }
}
```

**答案：**

```
Name: K. Peterson
SSN: 123-45-6789
ID: E001
```

**解释：**

你看到了 `base` 关键字的另一种用法，即用它来访问被派生类方法重写的基类方法。

## 要点记忆

- 根据语言规范，基类访问仅允许在构造函数、实例方法或实例属性访问中使用。

- 关键字 `base` 不应在静态方法上下文中使用。

- 它类似于 Java 中的 `super` 关键字和 C++ 中的 `base` 关键字。它与 C++ 的 `base` 关键字几乎相同，后者正是其来源。然而，在 Java 中有一个限制。你可以参考 [`https://docs.oracle.com/javase/tutorial/java/IandI/super.xhtml`](https://docs.oracle.com/javase/tutorial/java/IandI/super.xhtml)，其中指出对超类构造函数的调用必须是子类构造函数中的第一行。

- 在此程序中，你可以使用 `GetInfo()` 代替 `base.GetInfo()` 来产生相同的输出。为什么？请注意，在此继承层次结构中只有一个名为 `GetInfo()` 的方法。

## 分析 `sealed` 关键字

### 5.P5 以下代码能编译吗？

```csharp
Console.WriteLine("Case-Study: 5.P5");
sealed class Parent
{
    public void ShowClassName() =>
        Console.WriteLine("Inside the Parent class");
}
class ChildClass : Parent // 错误
{
    // 一些代码
}
```

**答案：**

不能。你将收到以下编译时错误：

```
Error   CS0509   'ChildClass': cannot derive from sealed type 'Parent'
```

### 5.P6 以下代码能编译吗？

```csharp
Polygon polygon = new Square();
class Polygon
{
    public Polygon() => Console.WriteLine("Polygon class constructor.");
}
sealed class Square : Polygon
{
    public Square() => Console.WriteLine("Square class constructor.");
}
```

**答案：**

能。这段代码将产生以下输出：

```
Polygon class constructor.
Square class constructor.
```

**解释：**

请注意，`sealed` 关键字应用于 `Square` 类，但未应用于 `Polygon` 类。因此，你可以继承 `Polygon` 类，但不能继承 `Square` 类。我相信你还记得构造函数的调用顺序。因此，当你实例化一个 `Square` 实例时，基类构造函数首先被调用。这就是为什么你可以在派生类中使用以下代码行来获得相同输出：

```csharp
public Square() : base() =>
    Console.WriteLine("Square class constructor.");
```

### 5.P7 以下代码能编译吗？

```csharp
class Polygon
{
    sealed int _flag = 1;
    sealed Polygon() => Console.WriteLine("Polygon class constructor.");
}
```

**答案：**

不能，你将看到两条同类错误消息：

```
Error   CS0106   The modifier 'sealed' is not valid for this item
Error   CS0106   The modifier 'sealed' is not valid for this item
```

**解释：**

你不能将 `sealed` 关键字应用于字段或构造函数。你还了解到构造函数根本不会被继承。

## 方法重载

### 5.P8 预测以下代码段的输出：

```csharp
Sample sample = new Sample();
Console.WriteLine(sample.Add(2, 3));
Console.WriteLine(sample.Add("Mike", "Proctor"));
class Sample
{
    public int Add(int x, int y)
    {
        return x + y;
    }
    public string Add(string s1, string s2)
    {
        return string.Concat(s1, ",", s2);
    }
}
```

**答案：**

```
5
Mike,Proctor
```

**解释：**

你在 `Sample` 类定义中看到了一个方法重载的示例。

**附加说明：**

使用 C# 的表达式主体定义，你可以将前面的代码重写如下（注意，表达式主体定义中缺少 `return` 关键字）：

```csharp
Sample sample = new Sample();
Console.WriteLine(sample.Add(2, 3));
Console.WriteLine(sample.Add("Mike", "Proctor"));
class Sample
{
    public int Add(int x, int y) => x + y;
    public string Add(string s1, string s2) =>
        string.Concat(s1, ",", s2);
}
```

### 5.P9 以下代码能编译吗？

```csharp
class Sample
{
    public int Sum(int x, int y)
    {
        return x + y;
    }
    public double Sum(int x, int y)
    {
        return x + y;
    }
}
```

**答案：**

不能，你将看到以下错误：

```
Error   CS0111   Type 'Sample' already defines a member called 'Sum' with the same parameter types.
```

**解释：**

编译器不考虑"返回类型"来区分这些方法。之前（参见 5.T16）我提到了 MSDN 参考，其中说明如下：

> *就方法重载而言，方法的返回类型不是方法签名的一部分。*

### 5.P10 预测以下代码段的输出：

```csharp
Employee employee = new Employee();
Employee employee2 = new Employee("Jim", 2);
Employee employee3 = new Employee(3);
class Employee
{
    public Employee() =>
        Console.WriteLine("Employee name: Unknown, ID: Not given");
    public Employee(int id) =>
        Console.WriteLine($"Employee name: Unknown, ID: {id}");
    public Employee(string name, int id) =>
        Console.WriteLine($"Employee name: {name}, ID: {id}");
}
```

**答案：**

```
Employee name: Unknown, ID: Not given
Employee name: Jim, ID: 2
Employee name: Unknown, ID: 3
```

**解释：**

你现在看到了一个构造函数重载的示例。

**作者注：** 方法和构造函数有什么区别？构造函数与类同名，并且没有返回类型。因此，你可以将构造函数视为一种特殊的方法，它与类同名且没有返回类型。但还有许多其他区别：构造函数的主要焦点是初始化对象。你不能直接调用它们。

### 5.P11 以下代码能编译吗？

```csharp
Console.WriteLine("Overloading the Main() method.");
Main(5);
static void Main(int a)
{
    Console.WriteLine("I am inside Main(int a) now.");
}
```

**答案：**

能。当你运行此代码时，可以得到以下输出：

```
Overloading the Main() method.
I am inside Main(int a) now.
```

**解释：**

我使用了 C# 顶级语句的最新特性之一。因此，前面的代码段等同于编写以下代码：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Overloading the Main() method.");
        Main(5);
        static void Main(int a)
        {
            Console.WriteLine("I am inside Main(int a) now.");
        }
    }
}
```

### 5.P12 以下代码能编译吗？

```csharp
Console.WriteLine("Overloading the Main() method.");
Main();
static void Main() => Console.WriteLine("I am inside Main() now.");
```

**答案：**

你可以编译并运行此代码，但会看到以下警告消息：

```
CS7022   The entry point of the program is global code; ignoring 'Main()' entry point.
```

当你运行此代码时，可以得到以下输出：

```
Overloading the Main() method.
I am inside Main() now.
```

**解释：**

您可以在[`https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements#:~:text=CS7022%20The%20entry%20point%20of,one%20or%20more%20Main%20methods`](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements%2523:%257E:text%253DCS7022%2520The%2520entry%2520point%2520of,one%2520or%2520more%2520Main%2520methods)查阅最新文档，其中包含以下信息：

> ***你可以显式编写一个`Main`方法，但它不能作为入口点。编译器会发出以下警告：***

> 

> ***CS7022 程序的入口点是全局代码；忽略`'Main()'`入口点。***

> 

> ***在包含顶级语句的项目中，即使项目有一个或多个`Main`方法，也不能使用`-main`编译器选项来选择入口点。***

### 5.P13 以下代码能编译吗？

```csharp
class Sample
{
    public Sample()
    {
        // 一些代码
    }
    public void Sample()
    {
        // 一些代码
    }
}
```

**答案：**

不能。在 C# 中，这是不允许的。你会收到以下错误：

```
CS0542   'Sample': 成员名称不能与其所在类型相同
```

在此背景下，Java 编程爱好者可以注意到，Java（在 JDK 17.0.1 中测试）允许以下代码编译并执行：

```java
public class MyClass {
    public static void main(String args[]) {
        Sample sample=new Sample();
        sample.Sample();
    }
}
class Sample
{
    public Sample()
    {
        System.out.println("在 Sample 类构造函数内部。");
    }
    public void Sample()
    {
        System.out.println("在 Sample() 方法内部。");
    }
}
```

**记住要点**

如果可能，尽量保持重载方法的参数名称及其对应顺序一致。例如，以下代码展示了一个良好设计的示例：

`public void ShowMe(int a) {..}`

`public void ShowMe(int a, int b){…}`

注意，在第二个方法中，`int a` 的位置与第一个方法相同。

以下代码*不*推荐：

`public void ShowMe(int a) {..}`

`public void ShowMe(int x, int b){…}` // 尝试使用 'a' 而不是 'x'

注意，在第二个方法中，你以 `int x` 开头，而不是 `int a`。

### 方法重写

**5.P14 预测以下代码段的输出：**

```csharp
Derived derived = new Derived();
derived.DoNotChangeMe();
derived.ChangeMe();
class Parent
{
    public virtual void ChangeMe()
    {
        Console.WriteLine("ChangeMe() 的初始版本。");
    }
    public void DoNotChangeMe()
    {
        Console.WriteLine("DoNotChangeMe() 的初始版本。");
    }
}
class Derived : Parent
{
    public override void ChangeMe()
    {
        Console.WriteLine("ChangeMe() 的更新版本。");
    }
}
```

**答案：**

你已经看到了 C# 中方法重写的示例。以下是前面代码段的输出：

```
DoNotChangeMe() 的初始版本。
ChangeMe() 的更新版本。
```

**解释：**

基类/父类中 `virtual` 关键字的存在表明，你可以使用 `override` 关键字更改方法，使其在派生类中表现不同。你可以这样理解：基类中的 `virtual` 关键字表示"你可以提供此方法的替代实现"，而派生类中的 `override` 关键字表示"你给了我权限，所以我要抓住这个机会，根据我的需求对其进行更改。"

**注意**

理解这一点很重要：你*不是*被迫重写 `virtual` 方法，而是被允许这样做。如果一个类有多个虚方法，你可以根据需要，在派生类中重写其中一部分。

### 5.P15 以下代码能编译吗？

```
class Parent
{
    public void DoNotChangeMe()
    {
        Console.WriteLine("DoNotChangeMe() 的初始版本。");
    }
}
class Derived : Parent
{
    public override void DoNotChangeMe()
    {
        Console.WriteLine("ChangeMe() 的更新版本。");
    }
}
```

**答案：**

不能。你会收到以下编译时错误：

```
Error CS0506 'Derived.DoNotChangeMe()': 无法重写继承的成员 'Parent.DoNotChangeMe()'，因为它未标记为 virtual、abstract 或 override
```

**解释：**

错误信息不言自明。你明白，由于你没有用 `virtual` 关键字标记父类方法，因此不能在 `Derived` 类中重写它。

**5.P16 以下代码能编译吗？**

```
Derived derived = new Derived();
derived.ShowMe();
class Parent
{
    public void ShowMe() =>
        Console.WriteLine("Sample 的 ShowMe()。");
}
class Derived : Parent
{
    public void ShowMe() =>
        Console.WriteLine("Derived 的 ShowMe()。");
}
```

**答案：**

这段代码没有使用 `virtual` 或 `override` 关键字。尽管如此，这段代码仍然可以编译并运行，产生以下输出：

```
Derived 的 ShowMe()。
```

但你会看到一条警告信息，内容如下：

```
CS0108   'Derived.ShowMe()' 隐藏了继承的成员 'Parent.ShowMe()'。如果是有意隐藏，请使用 new 关键字。
```

**5.P17 以下代码能编译吗？**

```
Derived derived = new Derived();
derived.ShowMe();
class Parent
{
    public virtual void ShowMe() =>
        Console.WriteLine("父类的 ShowMe()。");
}
class Derived : Parent
{
    public void ShowMe() =>
        Console.WriteLine("派生类的 ShowMe()。");
}
```

**答案：**

可以。C# 编译器允许你编译并运行此程序，它可以产生以下输出：

```
派生类的 ShowMe()。
```

但你会看到一条警告信息，内容如下：

```
CS0114   'Derived.ShowMe()' 隐藏了继承的成员 'Parent.ShowMe()'。要使当前成员重写该实现，请添加 override 关键字。否则，请添加 new 关键字。
```

**5.P18 以下代码能编译吗？**

```
class Parent
{
    public virtual int GetNumber(int i)
    {
        Console.WriteLine("我在 Parent 类内部。");
        return i;
    }
}
class Child : Parent
{
    public override int GetNumber(int i, int j)
    {
        Console.WriteLine("我在 Child 类内部");
        return i + 10;
    }
}
```

**答案：**

不能。你会收到以下编译时错误：

```
CS0115   'Child.GetNumber(int, int)': 未找到适合重写的方法
```

`Parent` 类方法和 `Child` 类方法的签名不同。因此，你不能在 `Child` 类方法上使用 `override` 关键字。

**5.P19 预测以下代码段的输出：**

```
Parent parent = new Parent();
int value1 = parent.GetNumber(5);
Console.WriteLine($"Value1:{value1}");
Child child = new Child();
int value2 = child.GetNumber(5);
int value3 = child.GetNumber(5, 7);
Console.WriteLine($"Value2:{value2}");
Console.WriteLine($"Value3:{value3}");
class Parent
{
    public virtual int GetNumber(int i) => i;
}
class Child : Parent
{
    public override int GetNumber(int i) => i + 2;
    public int GetNumber(int i, int j) => i + j;
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
Value1:5
Value2:7
Value3:12
```

**解释：**

此代码段向你展示了一个同时涉及方法重载和方法重写的示例。你可以看到，`GetNumber(int i)` 和 `GetNumber(int i, int j)` 在 `Child` 类内部是重载关系。此外，`GetNumber(int i)` 方法在 `Child` 类内部被重写了。

**5.P20 以下代码能否编译？**

```
Console.WriteLine("---5.P20---");
class Parent
{
    public virtual int GetNumber(int i)=> i;
}
class Child : Parent
{
    protected override int GetNumber(int i)=>  i + 2;
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0507   'Child.GetNumber(int)': 重写 'public' 继承成员 'Parent.GetNumber(int)' 时无法更改访问修饰符
```

**5.P21 以下代码能否编译？**

```
Console.WriteLine("Case study-(5.P21)");
class Parent
{
    internal virtual int GetNumber(int i) => i;
}
class Child : Parent
{
    internal override double GetNumber(int i)=> i * 2;
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0508   'Child.GetNumber(int)': 返回类型必须是 'int' 才能匹配被重写的成员 'Parent.GetNumber(int)'
```

**记住要点**

前面的程序段向你展示了虚方法和重写方法的返回类型（参见 5.P21）、方法参数（参见 5.P18）和访问说明符（参见 5.P20）必须相同；否则，你将看到编译时错误。

### 方法隐藏

**5.P22 你能预测输出吗？**

```
Console.WriteLine("Understanding the new Keyword in C#.");
Parent parent = new Parent();
Console.WriteLine(parent.GetNumber(5));
Console.WriteLine(parent.GetNumber(5, 7));
Console.WriteLine("-----.");
Child child = new Child();
Console.WriteLine(child.GetNumber(5));
Console.WriteLine(child.GetNumber(5, 7));
class Parent
{
    internal virtual int GetNumber(int i) => i;
    public virtual int GetNumber(int i, int j) => i + j;
}
class Child : Parent
{
    internal override int GetNumber(int i) => i + 2;
    internal new int GetNumber(int i, int j) => i + j + 15;
}
```

**答案：**

此代码段将产生以下输出：

```
Understanding the new Keyword in C#.

-----.

```

**解释：**

这个程序向你展示了 `virtual`、`override` 和 `new` 关键字的用法。请注意，当你使用 `new` 关键字时，你也可以为 `Child` 类内部的方法选择不同的访问修饰符。我们将在下一章（参见 `6.​P1`）中再次讨论这个程序，届时你将看到我使用多态代码。

**注意**

在下一章中，我们将讨论多态代码，并研究 `virtual`、`override` 和 `new` 关键字在该上下文中的使用。

### 协变与逆变

**5.P23 以下代码能否编译？**

```csharp
Console.WriteLine("Experimenting covariance.");
Parent parent = new Parent();
Console.WriteLine($"The flag value in the parent class
is: {parent.GetFlag(5).Flag}");
parent = new Child();
Console.WriteLine($"The flag value in the child class
is: {parent.GetFlag(5).Flag}");
public class Parent
{
public int Flag;
public virtual Parent GetFlag(int flag)
{
this.Flag = flag;
return this;
}
}
public class Child : Parent
{
public override Child GetFlag(int flag)
{
this.Flag = flag * 2;
return this;
}
}
```

**答案：**

可以。尽管返回类型不同，但这次你可以编译并运行此代码，产生以下输出：

```
Experimenting covariance.
The flag value in the parent class is: 5
The flag value in the child class is: 10
```

**解释：**

在旧版本的 C# 中，在类似上下文中你会看到以下错误：

```
CS8830   'Child.GetFlag(int)': 目标运行时不支持重写中的协变返回类型。返回类型必须是 'Parent' 才能匹配被重写的成员 'Parent.GetFlag(int)'
```

你是否注意到，在 `5.P21` 中，因为你使用了不同的返回类型（`int` 和 `double`），所以遇到了编译时错误？但这个程序没有显示任何编译时错误。为什么？因为从 C# 9 开始，支持协变返回类型。要了解更多信息，你可以参考 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-9.0/covariant-returns`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-9.0/covariant-returns) 。

简而言之，协变允许你使用比原始指定类型更具体的派生类型，而逆变则相反，它允许你使用比原始指定类型更不具体的派生类型。

在 C# 中，协变和逆变支持数组类型、委托类型和泛型类型参数的隐式引用转换。（你将在第 10 章详细讨论委托时看到相关讨论。）你可以在 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/) 找到微软的相关文档。

**5.P24 以下代码能否编译？**

```csharp
public class Parent
{
public int Flag;
public Parent()
{
Flag = 5;
}
public virtual void ShowFlag(Child child)
{
Console.WriteLine($”The flag value is:{this.Flag}”);
}
}
public class Child : Parent
{
public Child()
{
this.Flag = base.Flag * 10;
}
public override void ShowFlag(Parent parent)
{
Console.WriteLine($"The flag value is:{this.Flag}");
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0115   'Child.ShowFlag(Parent)': 未找到适合重写的方法
```

**解释：**

在此上下文中，尚不支持逆变参数类型。其原因在 [`https://github.com/dotnet/csharplang/discussions/3562`](https://github.com/dotnet/csharplang/discussions/3562) 中有讨论。但你可能注意到，泛型接口或泛型委托类型可以同时具有协变和逆变类型参数。你将在第 10 章中了解更多相关信息。