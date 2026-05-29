# 3. 面向对象编程入门

C# 完全支持面向对象编程。在本章中，你将了解以下 OOP 主题：

1. 面向对象编程简介
2. PIE 中的 OOP
3. 封装
4. 继承
5. 多态

## 面向对象编程简介

面向对象编程（OOP）是一种软件设计技术，有助于将数据和方法组织在单个对象中。它通过定义对象之间的关系，帮助对象之间相互通信。

在 1994 年《滚石》杂志的一次采访中，史蒂夫·乔布斯（苹果公司 CEO）解释了面向对象编程。他的解释至今仍有助于我们用简单的术语理解什么是 OOP。

> 杰夫·古德尔：你能用简单的术语解释一下，到底什么是面向对象软件吗？史蒂夫·乔布斯：对象就像人一样。它们是活生生的、有呼吸的东西，内部拥有关于如何做事的知识，并且有记忆，所以它们能记住事情。而且，你不是在非常低的层次上与之交互，而是在一个非常高的抽象层次上与之交互，就像我们现在这样。举个例子：如果我是你的洗衣对象，你可以把你的脏衣服给我，并给我发一条消息说：“请帮我把衣服洗了。”我碰巧知道旧金山最好的洗衣店在哪里。而且我会说英语，口袋里也有美元。所以我出去叫了一辆出租车，告诉司机带我去旧金山的那个地方。我去把你的衣服洗了，然后跳回出租车，回到这里。我把你的干净衣服给你，说：“这是你的干净衣服。”你完全不知道我是怎么做到的。你对洗衣店一无所知。也许你只会说法语，甚至不会叫出租车。你付不起车费，口袋里也没有美元。然而，我知道如何做所有这一切。而你完全不需要知道这些。所有的复杂性都隐藏在我内部，我们能够在一个非常高的抽象层次上进行交互。这就是对象。它们封装了复杂性，而通向这些复杂性的接口是高级的。来源：[`http://www.edibleapple.com/2011/10/29/steve-jobs-explains-object-oriented-programming/`](http://www.edibleapple.com/2011/10/29/steve-jobs-explains-object-oriented-programming/)

### OOP 的 PIE 原则

简而言之，面向对象编程有三大基本支柱：多态、继承和封装（PIE）。这些支柱定义了与其他对象通信的灵活性、避免重复的可复用性，以及通过隐藏实现复杂性来保护数据免受外部世界影响的数据保护机制。

## 封装

封装是面向对象程序的三大基本支柱之一，它指的是将数据（属性）和方法（行为）定义在单个实体中。它也指一种名为“数据隐藏”的面向对象设计原则，该原则限制了对实体中用户不必要的数据（属性）和方法（行为）的可访问性。

封装通过两种方式实现：

1. 访问说明符
2. 数据保护

### 访问说明符

访问说明符是特殊的关键字，用于定义类型（类、结构体、枚举）及其内部定义的所有数据成员和方法的可访问级别。

在 C# 中，我们有五种访问说明符。每种访问说明符都定义了一个独特的可访问级别。这些访问说明符是：

1. `public`（公共）
2. `private`（私有）
3. `protected`（受保护）
4. `internal`（内部）
5. `protected internal`（受保护内部）

#### Public

使用 `public` 访问说明符定义的成员可以在类内部以及类外部访问。公共数据也可以从项目外部访问。

语法

```
public Type MemberName;
```

代码片段

```
class Access
{
    public void Method()
    {
        Console.WriteLine("Public Method");
    }
}
class Program
{
    static void Main(string[] args)
    {
        Access access = new Access();
        access.Method();
    }
}
清单 3-1.
使用 public 访问说明符定义一个方法
```

#### Private

使用 `private` 访问说明符定义的成员只能在类内部访问，不能从类外部访问。

语法

```
private Type MemberName;
```

代码片段

```
class Access
{
    private int age = 10;
    public int GetAge()
    {
        return age;
    }
    public void SetAge(int a)
    {
        age = a;
    }
}
class Program
{
    static void Main(string[] args)
    {
        Access access = new Access();
        int age = access.GetAge();
    }
}
清单 3-2.
使用 private 访问说明符定义一个字段
```

注意

使用 `public` 方法在外部世界访问 `private` 成员。

#### Protected

使用 `protected` 访问说明符定义的成员可以在类内部以及其子类中访问。它们不能从类外部访问。

语法

```
private Type MemberName;
```

代码片段

```
class Parent
{
    protected int age;
}
class Child : Parent
{
    public void Display()
    {
        Console.WriteLine("Age is = {0}", age);
        //Console.WriteLine("Age is = {0}", base.age);
    }
}
清单 3-3.
使用 protected 访问说明符定义一个字段
```

注意

`base` 是一个关键字，用于访问父类/基类中定义为 `public`/`protected` 访问说明符的成员。

#### Internal

在项目的程序集内，使用 `internal` 访问说明符定义的成员可以在类内部以及类外部访问。但是，它们不能被定义在项目程序集外部的任何类访问。

语法

```
internal Type MemberName;
```

代码片段

```
namespace Csharp
{
    class Access
    {
        internal int age = 10;
    }
    class Program
    {
        static void Main(string[] args)
        {
            Access access = new Access();
            int age = access.age;
        }
    }
}
清单 3-4.
使用 internal 访问说明符定义一个字段
```

注意

在 C# 中，类默认是 `internal` 的，这意味着没有外部程序集可以访问默认类。只有当类被标记为 `public` 访问说明符时，它们才能被其他程序集访问。

#### Internal Protected

`internal protected` 是访问说明符中 `internal` 和 `protected` 行为的联合，它表示：在项目的程序集内，使用 `internal protected` 访问说明符定义的成员可以在类内部、类外部以及其子类中访问。但是，它们不能被定义在项目程序集范围外部的任何类访问。

语法

```
internal protected Type MemberName;
```

代码片段

```
namespace Csharp
{
    class Parent
    {
        internal protected int age = 10;
    }
    class Child : Parent
    {
        public void Display()
        {
            Console.WriteLine("age = {0}", base.age);
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            Parent parent = new Parent();
            int age = parent.age;
        }
    }
}
清单 3-5.
使用 internal protected 访问说明符定义一个字段
```

注意

`internal protected` 成员不仅对其子类可访问，而且对同一项目程序集中的其他类也可访问。

### 数据保护

在 C# 中，数据存储在单个变量或数组中。为了保护这些数据免受意外损坏，我们有以下机制：

1. 属性
2. 索引器

#### 属性

属性用于封装 `private` 字段的值。它们使用访问说明符，从而可以更好地控制字段值的读取、写入或操作。它在字段之上创建了一个沙箱，保护字段免于保存错误数据。

属性有两种：

1.  完整属性

2.  自动属性

### 完整属性

在完整属性中，我们声明 `private` 字段，并将它们封装在属性的定义中。

语法

- `get` 属性访问器用于返回字段的值。

- `set` 属性访问器用于在字段中设置值。

- `value` 是一个关键字，用于为字段赋值。

```
private Type field_name;
Access_Specifier Type Property_Name
{
    get { return field_name; }
    set { field_name = value; }
}
```

代码片段

```
class Student
{
    private int age;
    public int Age
    {
        get { return this.age; }
        set { this.age = value; }
    }
}
class Program
{
    static void Main(string[] args)
    {
        Student std = new Student();
        std.Age = 10;
    }
}
清单 3-6.
定义和使用完整属性
```

注意

我们可以通过两种方式使完整属性成为只读属性。从完整属性的定义中移除 `set{}` 块，或者将 `set` 块标记为 `private` 访问说明符。只读属性用于返回字段的值，用户无法从类外部设置其值。

### 自动属性

自动属性与完整属性非常相似。唯一的关键区别在于，它不需要任何字段或在 `get` 和 `set` 中添加额外逻辑来操作值，因为编译器会自动创建其自己的 `private` 字段。这只是 C# 提供给开发者的一种语法糖。

语法

```
Access_Specifier Type Property_Name { get; set; }
```

代码片段

```
class Student
{
    public int Age { get; set; }
}
class Program
{
    static void Main(string[] args)
    {
        Student std = new Student();
        std.Age = 10;
    }
}
清单 3-7.
定义和使用自动属性
```

注意

我们可以通过两种方式使自动属性成为只读属性。从自动属性定义中移除 `set{}` 块，或者将 `set` 块设为 `private`。

### 索引器

索引器用于封装数组的值。其行为和工作方式与属性类似。它也使用访问说明符，从而能更好地控制对数组值的读取、写入或操作。它在数组之上创建了一个沙箱，以防止以下情况：

1.  在数组中保存错误数据；

2.  在数组中使用错误的索引值；

3.  从外部更改数组的引用。

语法

- `Type` 定义数组的类型，例如 (`int[]`、`object[]`...)

- `this` 定义对象的主数组。

- `[int index]` 定义数组的索引；然而，C# 并不限制索引的类型必须为整数。例如，我们可以使用 `string` 作为索引类型，这有助于从集合（`Dictionary<string, object>`）中搜索特定数据。

```
Access_Specifier Type this[int index]
{
get { /* 在此处返回数组指定索引的值 */ }
set { /* 在此处将指定索引设置为指定值 */ }
}
```

代码片段

```
class Temprature
{
    // 声明一个 float 类型的私有数组。
    private float[] weekTemp =
    { 47.5F, 40.0F, 52.5F, 45.5F, 48.0F, 38.0F, 35.7F };
    // 使用 float 索引器封装 weekTemp
    public float this[int index]
    {
        get
        {
            return weekTemp[index];
        }
        set
        {
            weekTemp[index] = value;
        }
    }
}
清单 3-8. 定义索引器
```

```
class Program
{
    static void Main(string[] args)
    {
        Temprature temp = new Temprature();
        float todayTemp = temp[1]; // 读取
        temp[1] = -5.0F; // 写入
    }
}
清单 3-9. 在 Main 方法中使用索引器
```

请记住，我们通过调用对象名称和数组索引来使用索引器，例如本例中的 `temp[1]`，意思是获取 `temp` 的索引器所封装的索引 1 的值。

注意

一个类中只能有一个索引器。但是，你可以多次重载同一个索引器。

#### 验证索引器数据

可以通过使用 `if-else` 语句在设置或获取数据时对其进行验证。例如，我们可以检查一个值是否大于 0；如果是，则可以将其设置到内存中。类似地，我们可以检查索引值是否必须小于其数组长度且大于或等于 0。

```
private float[] weekTemp =
{ 47.5F, 40.0F, 52.5F, 45.5F, 48.0F, 38.0F, 35.7F };
// 使用 float 索引器封装 weekTemp
public float this[int index]
{
    get
    {
        if (index >= 0 && index < weekTemp.Length)
        {
            return weekTemp[index];
        }
        else
        {
            return -1;
        }
    }
    set
    {
        if (value > 0)
        {
            weekTemp[index] = value;
        }
        else
        {
            Console.WriteLine("请设置大于 0 的值");
        }
    }
}
清单 3-10. 验证索引器的值
```

注意

你可以在 `get` 和 `set` 块内使用简单的 `if-else` 语句来验证索引数据及其值。

## 继承

继承是面向对象编程的三大基本支柱之一。它允许新类重用或继承现有类的属性和方法。

其成员被继承的类称为基类，而继承这些成员的类称为派生类（图 3-1）。

![A430224_1_En_3_Fig1_HTML.jpg](img/A430224_1_En_3_Fig1_HTML.jpg)

图 3-1. 继承

语法

```
Access_Specifier BaseClassName
{
    //TODO: 基类代码
}
Access_Specifier DerivedClassName : BaseClassName
{
    //TODO: 派生类代码
}
```

代码片段

```
class Parent
{
    public string SurName { get; set; }
}
class Child : Parent
{
    private string _name;
    public string Name
    {
        get
        {
            return (_name + " " + base.SurName);
        }
        set
        {
            Name = value;
        }
    }
}
清单 3-11. 在 Child 类中继承 Parent 类
```

注意

在 C# 中，一个类不能继承自多个类，但可以在多个层级上被继承。

### 多层继承

当一个类派生自另一个派生类时，称为多层继承。

![A430224_1_En_3_Fig2_HTML.jpg](img/A430224_1_En_3_Fig2_HTML.jpg)

图 3-2. 多层继承

代码片段

```
class GrandParent
{
    public GrandParent()
    {
        Console.WriteLine("Grand Parent");
    }
}
class Parent : GrandParent
{
    public Parent()
    {
        Console.WriteLine("Parent");
    }
}
class Child : Parent
{
    public Child()
    {
        Console.WriteLine("Child");
    }
}
class Program
{
    static void Main(string[] args)
    {
        Child child = new Child();
    }
}
```

输出

```
Grand Parent
Parent
Child
```

清单 3-12. 使用多层继承

在上述代码片段中，`Child` 类继承自 `Parent` 类，而同一个 `Parent` 类又继承自 `GrandParent` 类。这被称为多层继承。

请记住，在继承中，创建派生类对象时，编译器总是先执行其基类/父类的构造函数，然后再执行其子类的构造函数。如果同一个父类继承自另一个类，那么那个类的构造函数将首先执行，然后依次向下执行到其子类和孙类级别的构造函数。

**注意**

一个类不能继承多个类，但可以同时实现多个接口。

## 抽象类

抽象类不能被实例化。它用作基类，为其所有派生类提供公共成员。它可以被部分重写，也可以完全不重写。它也用于声明抽象方法（没有定义的方法），当继承时，这些方法必须由其派生类重写。

**语法**

```
abstract class Class_Name
{
    //TODO: 代码
}
```

**代码片段**

```
abstract class Vehicle
{
    protected int wheels;
    public int Wheels
    {
        get { return wheels; }
    }
}
class Bike : Vehicle
{
    public Bike()
    {
        base.wheels = 2;
    }
}
class Program
{
    static void Main(string[] args)
    {
        Vehicle vehicle = new Bike();
        Console.WriteLine(vehicle.Wheels);
    }
}
```

清单 3-13. 定义和使用抽象类

**注意**

`Vehicle` 类不能被实例化，但它可以存储对其子类对象 `Bike` 的引用。这被称为多态。你将在后续主题中学习更多关于多态和抽象方法的知识。

## 接口

接口不能被实例化。其成员没有实现细节。所有实现细节由实现（继承）接口的类定义。接口提供了最高级别的抽象。

**语法**

```
interface IName
{
    //TODO:
}
```

在 C# 中，类可以通过两种方式实现接口：

1.  隐式实现接口

2.  显式实现接口

### 隐式实现接口

隐式接口是公开实现的。当不需要对每个接口成员进行显式定义时，使用此方式实现。

**代码片段**

```
interface IVehicle
{
    int Wheels { get; }
}
class Bike : IVehicle
{
    private int wheels;
    public int Wheels
    {
        get
        {
            return wheels;
        }
    }
}
class Program
{
    static void Main(string[] args)
    {
        IVehicle vehicle = new Bike();
        Console.WriteLine(vehicle.Wheels);
    }
}
```

清单 3-14. 定义和使用接口

**关键点**

1.  不要对接口成员使用访问说明符。

2.  不要定义接口成员的定义。

3.  自动属性、索引器、方法和事件可以用作接口的成员。

4.  类必须提供接口成员的完整定义。否则可能在编译/运行时出错。

5.  一个类可以实现多个接口。

### 显式实现接口

显式接口是以私有方式实现的。当需要为每个接口的成员提供单独的定义时，我们会显式实现它们。例如，当一个类实现了多个共享相同成员名称的接口时，就需要显式实现接口来区分每个成员的定义。

**代码片段**

```
interface IEnglish
{
    int Marks { get; }
}
interface IMath
{
    int Marks { get; }
}
class Student : IEnglish, IMath
{
    int english = 10;
    int math = 9;
    int IMath.Marks
    {
        get
        {
            return english;
        }
    }
    int IEnglish.Marks
    {
        get
        {
            return math;
        }
    }
}
class Program
{
    static void Main(string[] args)
    {
        Student std = new Student();
        int english = ((IEnglish)std).Marks;
        int math = ((IMath)std).Marks;
        Console.WriteLine("English Marks = {0} Math Marks = {1}",
            english, math);
    }
}
```

清单 3-15. 定义并使用接口的显式实现

**说明**

1.  `IMath.Marks` 通过在成员名称前写入接口名称来显式实现接口。

2.  实现显式接口时未使用访问说明符。

3.  `((IEnglish)std).Marks` 用于访问 `IEnglish` 接口的 `Marks` 属性。

## 多态性

多态性关乎行为的改变；换句话说，它是一个对象的不同表现形式。

在 C# 中，多态性分为两种类型：

1.  静态多态性

2.  动态多态性

### 静态多态性

编程中的多态性关乎行为的改变。而静态多态性意味着在编译时改变方法的行为，它也被称为早期绑定。

在 C# 中，静态多态性可以通过两种方式实现：

1.  方法重载

2.  运算符重载

#### 方法重载

在类型（类、结构体）定义内部，我们可以拥有多个同名但参数不同的方法；这被称为方法重载。

在 C# 中，我们可以通过两种方式重载一个方法：

1.  通过参数类型

2.  通过参数数量

##### 按参数类型重载方法

可以通过为共享同一方法名的每个方法定义不同的参数类型来重载一个方法。

例如

在以下代码片段中，我们有一个 `Add` 方法，通过定义不同的参数类型进行了重载。

```
class Calculator
{
    public void Add(int a, int b)
    {
        int result = a + b;
        Console.WriteLine("Sum of ints = {0}",result);
    }
    public void Add(string a, string b)
    {
        string result = a + b;
        Console.WriteLine("Sum of strings = {0}", result);
    }
}
class Program
{
    static void Main(string[] args)
    {
        Calculator cal = new Calculator();
        cal.Add(1, 2);
        cal.Add("C", "Sharp");
    }
}
```

输出

```
Sum of ints = 3
Sum of strings = CSharp
```

清单 3-16. 按参数类型定义方法重载

**说明**

*   `cal.Add(1, 2)`；当它被调用时，控制权将转到并执行具有两个 `int` 参数的重载 `Add` 方法。

*   `cal.Add("C", "Sharp")`；当它被调用时，控制权将转到具有两个 `string` 参数的重载 `Add` 方法。

##### 按参数数量重载方法

可以通过为共享同一方法名的每个方法定义不同的参数数量来重载一个方法。

例如

在以下代码片段中，我们有一个 `Show` 方法，通过不同的参数数量进行了重载。

```
class Program
{
    public void Show(string name)
    {
        Console.WriteLine("Name = {0}", name);
    }
    public void Show(string name, int age)
    {
        Console.WriteLine("Name = {0} - Age = {1}", name, age);
    }
    static void Main(string[] args)
    {
        Program program = new Program();
        program.Show("Ali");
        program.Show("Ali", 22);
    }
}
//Output
Name = Ali
Name = Ali - Age = 22
```

清单 3-17. 按参数数量定义方法重载

说明

*   `program.Show("Ali")`；当它被调用时，控制权将转到并执行具有单个 `string` 类型参数的重载 `Show` 方法。

*   `program.Show("Ali", 22)`；当它被调用时，控制权将转到并执行具有 `string` 和 `int` 两个参数的重载 `Show` 方法。

注意

具有相同名称但不同返回类型的方法不被视为重载。

### 运算符重载

在 C# 中，我们可以为自定义类型（类、结构体）重载运算符的定义。为了重载运算符的定义，我们在自定义类型内部定义特殊方法。这些方法帮助编译器区分运算符的不同含义，这些含义会为不同类型产生不同结果。

通常，在 C# 中我们可以重载三种运算符：

1.  一元运算符

2.  二元运算符

3.  比较运算符

#### 重载一元运算符

一元运算符作用于单个操作数（`+`、`-`、`!`、`++`、`--`、`true`、`false`）。这些是在 C# 中可以重载的一元运算符。

语法

*   静态运算符重载方法必须是 `static`。

*   `operator` 是用于定义运算符重载方法的关键字。

*   `op` 使用特殊的运算符符号，描述将要重载哪个运算符的定义，例如（`+`、`-`...）。

*   `Type` 其中类型必须是 `struct` 或 `class`。

```
public static return_type operator op (Type t)
{
    // TODO:
}
```

代码片段

```
class Distance
{
    public int meter { get; set; }
    public static Distance operator ++ (Distance dis )
    {
        dis.meter += 1;
        return dis;
    }
}
class Program
{
    static void Main(string[] args)
    {
        Distance distance = new Distance();
        distance.meter = 5;
        distance++;
        Console.WriteLine(distance.meter);
    }
}
```

清单 3-18. 定义并使用一元运算符重载

说明

`distance++`；它调用了运算符 `++` 方法；它将自身的对象传递给运算符 `++` 的参数。

#### 重载二元运算符

二元运算符作用于两个操作数（`+`、`-`、`*`、`/`、`%`、`&`、`|`、`^`、`<<`、`>>`）。这些是在 C# 中可以重载的二元运算符。

语法

*   `Type t1` 是左侧操作数

*   `Type t2` 是右侧操作数

```
public static return_type operator op (Type1 t1, Type2 t2)
{
    //TODO:
}
```

代码片段

```
class Student
{
    public int Marks { get; set; }
    // + Operator Overloading Method
    public static Student operator + (Student s1, Student s2)
    {
        Student std = new Student();
        std.Marks = s1.Marks + s2.Marks;
        return std;
    }
}
class Program
{
    static void Main(string[] args)
    {
        Student s1 = new Student { Marks = 10 };
        Student s2 = new Student { Marks = 20 };
        Student s3 = s1 + s2;
        Console.WriteLine(s3.Marks);
    }
}
//Output
30
```

清单 3-19. 定义并使用二元运算符重载

说明

`Student s3 = s1 + s2`；当它被调用时，运算符 `+` 方法将被执行，该方法将 `s1` 和 `s2` 作为其参数值。

#### 重载比较运算符

比较运算符对两个操作数进行运算，当比较左侧操作数与右侧操作数的值时，返回布尔值（`==`、`!=`、`<`、`>`、`<=`、`>=`）。这些是可以在 C# 中重载的比较运算符。

语法

```
public static bool operator op (Type1 t1, Type2 t2)
{
    //TODO:
}
```

代码片段

```
class Distance
{
    public int meter { get; set; }
    public static bool operator  (Distance d1, Distance d2)
    {
        return (d1.meter > d2.meter);
    }
}
class Program
{
    static void Main(string[] args)
    {
        Distance d1 = new Distance { meter = 10 };
        Distance d2 = new Distance { meter = 20 };
        if(d1 < d2)
        {
            Console.WriteLine("d1 小于 d2");
        }
        else if(d2 < d1)
        {
            Console.WriteLine("d2 小于 d1");
        }
    }
}
```

清单 3-20. 定义并使用比较运算符

说明

`if(d1 < d2)`: 当执行此代码时，将执行 `operator <` 方法，该方法将 `d1` 和 `d2` 作为其参数。如果 `d1` 的 `meter` 值小于 `d2` 的 `meter` 值，则返回 `true`。

注意

始终重载比较运算符的相反运算符。例如，每当我们重载小于运算符时，也必须重载大于运算符。这同样适用于 `==`、`!=` 运算符。

### 动态多态

编程中的多态性关乎行为的改变，而动态多态性意味着通过在运行时重写方法的定义来改变对象的行为。它也被称为后期绑定。

在 C# 中，通过两种方式重写方法：

1.  虚方法

2.  抽象方法

#### 虚方法

`Virtual` 是一个与基类中的方法一起使用的关键字，用于定义虚方法。虚方法有其方法的定义；其派生类可以继承或重写其定义。因此，在调用方法名称时，运行时将决定调用哪个方法。

语法

```
virtual return_type methodName()
{
    //TODO:
}
```

代码片段

```
class Vehicle
{
    public virtual void Run()
    {
        Console.WriteLine("运行车辆");
    }
}
```

清单 3-21. 定义虚方法

```
class Bike : Vehicle
{
    public override void Run()
    {
        Console.WriteLine("自行车运行");
    }
}
class Program
{
    static void Main(string[] args)
    {
        Vehicle vc = new Bike();
        vc.Run();
    }
}
输出
自行车运行
```

清单 3-22. 重写虚方法

说明

1.  `public virtual void Run(){..}` 在基类中定义一个虚方法。

2.  `public override void Run(){..}` 通过定义自己的 `Run()` 方法实现，在派生类中重写 `Run` 方法。

3.  `Vehicle vc = new Bike();` `vc` 持有其子类 `Bike` 的对象。

4.  `vc.Run();` 控制将首先移动到基类的 `Run` 方法。当运行时遇到它时，它是一个虚方法；然后它将移动到其派生类 `Bike` 的定义中，以查找 `Run()` 方法的实现。如果找到该方法，它将调用它；否则，它将返回到基类以运行虚 `Run()` 方法。

#### 抽象方法

`abstract` 是一个与抽象类中的方法一起使用的关键字，用于声明抽象方法。与虚方法不同，抽象方法没有其方法的定义。因此，其派生类必须实现抽象方法的定义，否则将生成编译时错误。抽象方法总是在抽象类内部声明。

## 语法

```
abstract class_Name
{
public abstract Type Method();
}
```

### 代码片段

```
abstract class Vehicle
{
public abstract void Run();
}
class Bike : Vehicle
{
public override void Run()
{
Console.WriteLine("运行自行车");
}
}
class Program
{
static void Main(string[] args)
{
Vehicle vc = new Bike();
vc.Run();
}
}
清单 3-23.
定义并重写抽象方法
```

## 说明

1. `public abstract void Run();` 声明抽象方法而不实现其定义。

2. `public override void Run();` 在派生类 `Bike` 中重写 `Run` 方法的定义。因此，当调用 `Run()` 方法时，将始终调用派生类的方法。

## 总结

* C# 有五个访问说明符，即：`Public`、`Private`、`Protected`、`Internal`、`Internal Protected`。

* 属性和索引器都用于封装数据。

* 派生类可以继承其基类的所有数据，但使用 `private` 访问说明符标记的数据除外。

* C# 不允许多重继承，但允许多级继承。

* 一个类必须实现接口的所有成员以及抽象类的所有抽象方法。

* 抽象方法只能写在抽象类内部。

## 代码挑战

### 挑战 1：开发一个变形金刚

我们都看过[变形金刚](http://www.imdb.com/title/tt0418279/)电影。它们是智能车辆，可以变形为喷气机、汽车和船只。你的工作是制作一个应用程序，让变形金刚可以将其行为改变为以下车辆。

| 车辆 | 变形条件 | 属性 |
| --- | --- | --- |
| 喷气机 | 当变形金刚在空中时 | 轮子 = 8 最大速度 = 900 |
| 汽车 | 当变形金刚在路上时 | 轮子 = 4 最大速度 = 350 |
| 船只 | 当变形金刚在水上时 | 轮子 = 0 最大速度 = 200 |

你的工作是为每种车辆实现一个 `Run` 方法，当地形改变时，变形金刚会运行该方法。

#### 提示

1. 使用 `Enum` 存储地形，例如：空中、道路、水域。

2. 遵循 OOP 的多态性原则。

### 挑战 2：开发史蒂夫·乔布斯的洗衣系统

史蒂夫·乔布斯用一个非常简单的例子描述了 OOP。你的工作是使用该示例开发一个应用面向对象原则的应用程序。史蒂夫·乔布斯给我们的例子如下：

> 如果我是你的洗衣对象，你可以把你的脏衣服给我，并给我发一条消息说：“请问你能帮我把衣服洗了吗？”我碰巧知道旧金山最好的洗衣店在哪里。而且我会说英语，口袋里也有美元。所以，我出去叫了一辆出租车，告诉司机带我去旧金山的那个地方。我去把你的衣服洗好，跳回出租车，回到这里。我把你的干净衣服给你，并说：“这是你的干净衣服。”

## 实践考试题

### 问题 1

假设您正在开发一个包含以下代码段的应用程序：

```
interface ICricket
{
void Play();
}
interface IFootball
{
void Play();
}
```

您需要在名为 `Player` 的派生类中实现这两个 `Play()` 方法，该类使用每个接口的 `Play()` 方法。

您应该使用哪两个代码段？

```
A)
class Player : ICricket, IFootball
{
void ICricket.Play()
{
//TODO:
}
void IFootball.Play()
{
//TODO:
}
}
B)
Player player = new Player();
((ICricket)player).Play();
((IFootball)player).Play();
C)
Player player = new Player();
player.Play();
D)
Player player = new Player();
player.Play(ICricket);
player.Play(IFootball);
E)
class Player : ICricket, IFootball
{
public void ICricket.Play()
{
//TODO:
}
public void IFootball.Play()
{
//TODO:
}
}
```

### 问题 2

假设您正在开发一个应用程序。该应用程序有两个名为 `Player` 和 `Person` 的类。

`Player` 类必须满足以下要求：

1. 它必须继承自 `Person` 类。

2. 它不能被应用程序中的其他类继承。

您应该使用哪个代码段？

```
A)
sealed class Player : Person
{
//TODO:
}
B)
abstract class Player : Person
{
//TODO:
}
C)
private class Player : Person
{
//TODO:
}
D)
partial class Player : Person
{
//TODO:
}
```

### 问题 3

假设你正在创建一个名为 `Player` 的类。该类公开了一个名为 `HitSpeed` 的字符串属性。以下是 `Player` 类的代码片段。

```
01\. class Player
02\. {
03\.    public int HitSpeed
04\.    {
05\.        get;
06\.        set;
07\.    }
08\.   }
```

`HitSpeed` 属性必须满足以下要求：

1.  该值必须能被 `Player` 类内部的代码访问。

2.  该值必须能被 `Player` 的派生类访问。

3.  该值只能由 `Player` 类内部的代码修改。

你需要确保 `EmployeeType` 属性的实现满足要求。

你应该替换第 05 行和第 06 行的哪个代码段？

1.  将第 05 行替换为 `public get;`。将第 06 行替换为 `private set;`。

2.  将第 05 行替换为 `protected get;`。将第 06 行替换为 `private set;`。

3.  将第 05 行替换为 `internal get;`。将第 06 行替换为 `internal protected set;`。

4.  将第 05 行替换为 `internal protected get;`。将第 06 行替换为 `internal set;`。

### 问题 4

以下 `Display` 方法是否被视为重载？

```
class Person
{
public void Display()
{
//
}
public int Display()
{
//
}
}
```

A) 是。

B) 否。

### 问题 5

如何将一个整数数组封装到索引器中？

你必须选择正确的代码段。

```
A)
private int[] array;
public int this[int index]
{
get { return array[index]; }
set { array[index] = value; }
}
B)
private int[] array;
public int this(int index)
{
get { return array[index]; }
set { array[index] = value; }
}
C)
private int[] array;
public int[] this[int index]
{
get { return array; }
set { array[index] = value; }
}
D)
private int[] array;
private int index;
public int this
{
get { return array[index]; }
set { array[index] = value; }
}
```

### 答案

1.  A, B

2.  A

3.  B

4.  B

5.  A