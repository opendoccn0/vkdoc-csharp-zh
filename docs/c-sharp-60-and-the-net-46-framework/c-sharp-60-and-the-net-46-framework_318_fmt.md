# 面向对象编程支柱概述

本章快速概述了面向对象编程的支柱。现在您已经掌握了理论知识，本章剩余部分将进一步探讨 C#中如何处理封装。第 6 章将详细讨论继承和多态。

## C#访问修饰符

在处理封装时，您必须始终考虑类型的哪些方面对应用程序的各个部分可见。具体来说，类型（类、接口、结构、枚举和委托）及其成员（属性、方法、构造函数和字段）是使用特定关键字定义的，以控制该项对应用程序其他部分的“可见性”。虽然 C#定义了多个用于控制访问的关键字，但它们在可以成功应用的位置（类型或成员）上有所不同。表 5-1 记录了每个访问修饰符的作用及其可应用的位置。

表 5-1。C#访问修饰符

| C#访问修饰符 | 可应用于 | 含义 |
| --- | --- | --- |
| `public` | 类型或类型成员 | 公共项没有访问限制。公共成员可以从对象以及任何派生类访问。公共类型可以从其他外部程序集访问。 |
| `private` | 类型成员或嵌套类型 | 私有项只能由定义该项的类（或结构）访问。 |
| `protected` | 类型成员或嵌套类型 | 受保护项可以由定义它的类以及任何子类使用。但是，受保护项不能使用 C#点运算符从外部世界访问。 |
| `internal` | 类型或类型成员 | 内部项只能在当前程序集内访问。因此，如果您在.NET 类库中定义了一组内部类型，其他程序集将无法使用它们。 |
| `protected internal` | 类型成员或嵌套类型 | 当`protected`和`internal`关键字组合在一个项上时，该项可在定义程序集、定义类以及派生类中访问。 |

在本章中，您只关注`public`和`private`关键字。后续章节将探讨`internal`和`protected internal`修饰符（在构建.NET 代码库时很有用）以及`protected`修饰符（在创建类层次结构时很有用）的作用。

## 默认访问修饰符

默认情况下，类型成员是`隐式私有`的，而类型是`隐式内部`的。因此，以下类定义自动设置为`internal`，而类型的默认构造函数自动设置为`private`（但是，正如您所料，很少有需要私有类构造函数的情况）：

```csharp
// 一个具有私有默认构造函数的内部类。
class Radio
{
  Radio(){}
}
```

如果您想明确指定，可以自己添加这些关键字，不会产生不良影响（除了多敲几个键）。

```csharp
// 一个具有私有默认构造函数的内部类。
internal class Radio
{
  private Radio(){}
}
```

要允许程序的其他部分调用对象的成员，必须使用`public`关键字（或者可能使用`protected`关键字，您将在下一章中了解）定义它们。同样，如果您想将`Radio`暴露给外部程序集（同样，在构建.NET 代码库时很有用；请参阅第 14 章），则需要添加`public`修饰符。

```csharp
// 一个具有公共默认构造函数的公共类。
public class Radio
{
  public Radio(){}
}
```

## 访问修饰符和嵌套类型

如表 5-1 所述，`private`、`protected`和`protected internal`访问修饰符可以应用于*嵌套类型*。第 6 章将详细讨论嵌套。但是，您现在需要知道的是，嵌套类型是直接在类或结构的作用域内声明的类型。举例来说，以下是一个公共类（名为`SportsCar`）中嵌套的私有枚举（名为`CarColor`）：

```csharp
public class SportsCar
{
  // 好的！嵌套类型可以标记为私有。
  private enum CarColor
  {
    Red, Green, Blue
  }
}
```

在这里，允许在嵌套类型上应用`private`访问修饰符。但是，非嵌套类型（例如`SportsCar`）只能使用`public`或`internal`修饰符定义。因此，以下类定义是非法的：

```csharp
// 错误！非嵌套类型不能标记为私有！
private class SportsCar
{}
```

## 第一支柱：C#的封装服务

封装的概念围绕着一个对象的*数据*不应直接从对象实例访问这一概念展开。相反，类数据被定义为私有。如果对象用户想要更改对象的状态，它会间接地使用公共成员来实现。为了说明封装服务的必要性，假设您创建了以下类定义：

```csharp
// 一个具有单个公共字段的类。
class Book
{
  public int numberOfPages;
}
```

公共数据的问题在于，数据本身没有能力“理解”当前分配给它们的值对于系统的当前业务规则是否有效。如您所知，C# `int`的上限非常大（2,147,483,647）。因此，编译器允许以下赋值：

```csharp
// 嗯。这可真是一本超长篇小说！
static void Main(string[] args)
{
  Book miniNovel = new Book();
  miniNovel.numberOfPages = 30000000;
}
```

虽然您没有溢出`int`数据类型的边界，但很明显，一本页数为 30,000,000 页的超短篇小说有点不合理。如您所见，公共字段无法提供捕获逻辑上限（或下限）的方法。如果您的当前系统有一条业务规则规定一本书必须在 1 到 1,000 页之间，那么您将无法通过编程方式强制执行此规则。因此，公共字段在生产级类定义中通常没有位置。

![Image](img/image01664.jpeg) **注意** 更具体地说，表示对象状态的类成员不应标记为公共。正如您将在本章后面看到的，公共常量和公共只读字段非常有用。

封装提供了一种保护对象状态数据完整性的方法。与其定义公共字段（这很容易导致数据损坏），您应该养成定义*私有数据*的习惯，这些数据通过两种主要技术之一间接操作。

*   您可以定义一对公共访问器（`get`）和修改器（`set`）方法。

*   您可以定义一个公共.NET 属性。

无论您选择哪种技术，关键在于一个封装良好的类应该保护其数据，并隐藏其操作细节，不让外部世界窥探。这通常被称为*黑盒编程*。这种方法的美妙之处在于，对象可以自由地更改给定方法在底层实现的方式。只要方法的参数和返回值保持不变，它就不会破坏任何使用它的现有代码。

## 使用传统访问器和修改器进行封装

在本章剩余页面中，你将构建一个相当完整的类，用于模拟一名普通员工。首先，创建一个名为`EmployeeApp`的新控制台应用程序项目，并使用“项目”->“添加类”菜单项插入一个新的类文件（命名为`Employee.cs`）。用以下字段、方法和构造函数更新`Employee`类：

```csharp
class Employee
{
  // 字段数据。
  private string empName;
  private int empID;
  private float currPay;

  // 构造函数。
  public Employee() {}
  public Employee(string name, int id, float pay)
  {
    empName = name;
    empID = id;
    currPay = pay;
  }

  // 方法。
  public void GiveBonus(float amount)
  {
    currPay += amount;
  }

  public void DisplayStats()
  {
    Console.WriteLine("姓名: {0}", empName);
    Console.WriteLine("ID: {0}", empID);
    Console.WriteLine("薪资: {0}", currPay);
  }
}
```

注意，`Employee`类的字段当前使用`private`关键字定义。因此，`empName`、`empID`和`currPay`字段不能直接从对象变量访问。所以，`Main()`中的以下逻辑会导致编译器错误：

```csharp
static void Main(string[] args)
{
  Employee emp = new Employee();

  // 错误！无法直接从对象访问私有成员！
  emp.empName = "Marv";
}
```

如果你希望外部世界与员工的完整姓名进行交互，传统方法（在 Java 中很常见）是定义一个访问器（`get`方法）和一个修改器（`set`方法）。`get`方法的作用是向调用者返回底层状态数据的当前值。`set`方法允许调用者更改底层状态数据的当前值，前提是满足定义的业务规则。

为了说明这一点，让我们封装`empName`字段。为此，向`Employee`类添加以下`public`方法。注意，`SetName()`方法对传入数据执行检查，以确保`string`不超过 15 个字符。如果超过，则向控制台打印错误信息并返回，而不更改`empName`字段。

![Image](img/image01664.jpeg) **注意**：如果这是一个生产级别的类，你还应在构造函数逻辑中检查员工姓名的字符长度。暂时忽略这个细节，稍后在学习.NET 属性语法时，你会清理这段代码。

```csharp
class Employee
{
  // 字段数据。
  private string empName;
  ...

  // 访问器（get 方法）。
  public string GetName()
  {
    return empName;
  }

  // 修改器（set 方法）。
  public void SetName(string name)
  {
    // 在赋值前对传入值进行检查。
    if (name.Length > 15)
      Console.WriteLine("错误！姓名长度超过 15 个字符！");
    else
      empName = name;
  }
}
```

这种技术需要两个名称唯一的方法来操作单个数据点。为了测试你的新方法，按如下方式更新`Main()`方法：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 封装乐趣 *****\n");
  Employee emp = new Employee("Marvin", 456, 30000);
  emp.GiveBonus(1000);
  emp.DisplayStats();

  // 使用 get/set 方法与对象的姓名进行交互。
  emp.SetName("Marv");
  Console.WriteLine("员工姓名为: {0}", emp.GetName());
  Console.ReadLine();
}
```

由于`SetName()`方法中的代码，如果你尝试指定超过 15 个字符（见下文），会发现硬编码的错误信息被打印到控制台。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 封装乐趣 *****\n");
  ...
  // 超过 15 个字符！错误信息将打印到控制台。
  Employee emp2 = new Employee();
  emp2.SetName("Xena the warrior princess");

  Console.ReadLine();
}
```

到目前为止，一切顺利。你已经使用两个公共方法`GetName()`和`SetName()`封装了私有字段`empName`。如果你要进一步封装`Employee`类中的数据，则需要添加各种额外的方法（例如`GetID()`、`SetID()`、`GetCurrentPay()`、`SetCurrentPay()`）。每个修改器方法内部都可以包含多行代码来检查额外的业务规则。虽然这完全可以做到，但 C#语言提供了一种有用的替代表示法来封装类数据。

## 使用.NET 属性进行封装

虽然你可以使用传统的`get`和`set`方法来封装字段数据，但.NET 语言更倾向于使用`属性`来强制实现数据封装状态。首先，要理解属性只是对“真正”的访问器和修改器方法的简化。因此，作为类设计者，你仍然可以在进行值赋值之前执行任何内部逻辑（例如，将值转换为大写、清除非法字符、检查数值的边界等）。

以下是更新后的`Employee`类，现在使用属性语法而非传统的`get`和`set`方法来强制封装每个字段：

```csharp
class Employee
{
  // 字段数据。
  private string empName;
  private int empID;
  private float currPay;

  // 属性！
  public string Name
  {
    get { return empName; }
    set
    {
      if (value.Length > 15)
        Console.WriteLine("错误！姓名长度超过 15 个字符！");
      else
        empName = value;
    }
  }

  // 我们可以为这些属性的 set 添加额外的业务规则；
  // 不过，本示例中无需这样做。
  public int ID
  {
    get { return empID; }
    set { empID = value; }
  }
  public float Pay
  {
    get { return currPay; }
    set { currPay = value; }
  }
  ...
}
```

C#属性通过直接在属性内部定义`get`作用域（访问器）和`set`作用域（修改器）来构成。注意，属性通过看似返回值的方式指定它封装的数据类型。还要注意，与方法不同，属性在定义时不使用括号（即使是空括号）。考虑一下对你当前`ID`属性的注释：

```csharp
// 'int'表示此属性封装的数据类型。
public int ID // 注意没有括号。
{
  get { return empID; }
  set { empID = value; }
}
```

在属性的`set`作用域内，你使用一个名为`value`的标记，它表示调用者用于赋值给属性的传入值。这个标记*不是*真正的 C#关键字，而是所谓的*上下文关键字*。当`value`标记位于属性的`set`作用域内时，它始终表示调用者正在赋的值，并且其底层数据类型始终与属性本身相同。因此，注意`Name`属性如何仍然可以像这样测试`string`的范围：

```csharp
public string Name
{
  get { return empName; }
  set
  {
    // 这里，value 实际上是一个 string。
    if (value.Length > 15)
       Console.WriteLine("错误！姓名长度超过 15 个字符！");
    else
      empName = value;
  }
}
```

当你将这些属性就位后，对调用者来说，它看起来像是在获取和设置一个*公共数据点*；然而，正确的`get`和`set`块会在幕后被调用，以保持封装性。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 封装乐趣 *****\n");
  Employee emp = new Employee("Marvin", 456, 30000);
  emp.GiveBonus(1000);
  emp.DisplayStats();

  // 重置并获取 Name 属性。
  emp.Name = "Marv";
  Console.WriteLine("员工姓名为: {0}", emp.Name);
  Console.ReadLine();
}
```

属性（与访问器和修改器方法相对）还能让你的类型更易于操作，因为属性能够响应 C# 的内置运算符。为了说明这一点，假设 `Employee` 类类型有一个表示员工年龄的内部私有成员变量。以下是相关的更新（注意构造函数链的使用）：

```csharp
class Employee
{
...
   // 新字段和属性。
   private int empAge;
   public int Age
   {
     get { return empAge; }
     set { empAge = value; }
   }

// 更新后的构造函数。
   public Employee() {}
   public Employee(string name, int id, float pay)
   :this(name, 0, id, pay){}

public Employee(string name, int age, int id, float pay)
   {
     empName = name;
     empID = id;
     empAge = age;
     currPay = pay;
   }

// 更新后的 DisplayStats() 方法现在考虑了年龄。
   public void DisplayStats()
   {
     Console.WriteLine("Name: {0}", empName);
     Console.WriteLine("ID: {0}", empID);
     Console.WriteLine("Age: {0}", empAge);
     Console.WriteLine("Pay: {0}", currPay);
   }
}
```

现在假设你创建了一个名为 `joe` 的 `Employee` 对象。在他生日那天，你想将年龄增加一岁。使用传统的访问器和修改器方法，你需要编写如下代码：

# 在类定义内部使用属性

属性，特别是属性的 `set` 部分，是封装类业务规则的常见位置。目前，`Employee` 类有一个 `Name` 属性，用于确保名称不超过 15 个字符。其余属性（`ID`、`Pay` 和 `Age`）也可以根据相关逻辑进行更新。

虽然这很好，但也要考虑类构造函数内部通常做什么。它会接收传入的参数，检查数据的有效性，然后赋值给内部的私有字段。目前，你的主构造函数没有测试传入的字符串数据是否在有效范围内，因此你可以像这样更新这个成员：

```csharp
public Employee(string name, int age, int id, float pay)
{
   // 嗯，这似乎是个问题...
   if (name.Length > 15)
     Console.WriteLine("Error! Name length exceeds 15 characters!");
   else
     empName = name;

   empID = id;
   empAge = age;
   currPay = pay;
}
```

我相信你能看出这种方法的问题。`Name` 属性和你的主构造函数正在执行相同的错误检查。如果你还要对其他数据点进行检查，就会产生大量重复代码。为了简化代码并将所有错误检查集中到一个位置，最好在需要获取或设置值时始终在类内部使用属性。请考虑以下更新后的构造函数：

```csharp
public Employee(string name, int age, int id, float pay)
{
   // 更好！在设置类数据时使用属性。
   // 这减少了重复错误检查的数量。
   Name = name;
   Age = age;
   ID = id;
   Pay = pay;
}
```

除了在赋值时更新构造函数以使用属性之外，在整个类实现中使用属性也是一个好习惯，以确保你的业务规则始终得到执行。在许多情况下，唯一直接引用底层私有数据的地方就是属性本身。考虑到这一点，以下是更新后的 `Employee` 类：

```csharp
class Employee
{
   // 字段数据。
   private string empName;
   private int empID;
   private float currPay;
   private int empAge;

   // 构造函数。
   public Employee() { }
   public Employee(string name, int id, float pay)
     :this(name, 0, id, pay){}
   public Employee(string name, int age, int id, float pay)
   {
     Name = name;
     Age = age;
     ID = id;
     Pay = pay;
   }

   // 方法。
   public void GiveBonus(float amount)
   { Pay += amount; }

   public void DisplayStats()
   {
     Console.WriteLine("Name: {0}", Name);
     Console.WriteLine("ID: {0}", ID);
     Console.WriteLine("Age: {0}", Age);
     Console.WriteLine("Pay: {0}", Pay);
   }

   // 属性与之前相同...
   ...
}
```

# 只读和只写属性

在封装数据时，你可能希望配置一个只读属性。为此，只需省略 `set` 块。同样，如果你想要一个只写属性，则省略 `get` 块。例如，假设你有一个名为 `SocialSecurityNumber` 的新属性，它封装了一个名为 `empSSN` 的私有 `string` 变量。如果你想将其设为只读属性，可以这样写：

```csharp
public string SocialSecurityNumber
{
  get { return empSSN; }
}
```

现在假设你的类构造函数有一个新参数，允许调用者设置对象的 SSN。由于 `SocialSecurityNumber` 属性是只读的，你不能像这样设置值：

```csharp
public Employee(string name, int age, int id, float pay, string ssn)
{
   Name = name;
   Age = age;
   ID = id;
   Pay = pay;

   // 哎呀！如果属性是只读的，这就不再可能了。
   SocialSecurityNumber = ssn;
}
```

除非你愿意将属性重新设计为读写属性，否则你唯一的选择就是在构造函数逻辑中使用底层的 `empSSN` 成员变量，如下所示：

```csharp
public Employee(string name, int age, int id, float pay, string ssn)
{
   ...
   // 根据需要检查传入的 ssn 参数，然后设置值。
   empSSN = ssn;
}
```

![Image](img/image01664.jpeg) **源代码** `EmployeeApp` 项目可以在 `Chapter 5` 子目录下找到。

# 重温 static 关键字：定义静态属性

在本章前面，你学习了 `static` 关键字的作用。既然你已经理解了 C# 属性语法的使用，你可以正式定义静态属性了。在本章前面创建的 `StaticDataAndMembers` 项目中，你的 `SavingsAccount` 类有两个用于获取和设置利率的公共静态方法。然而，更标准的做法是将这个数据点包装在一个静态属性中。示例如下（注意 `static` 关键字的使用）：

```csharp
// 一个简单的储蓄账户类。
class SavingsAccount
{
   // 实例级数据。
   public double currBalance;

   // 一个静态数据点。
   private static double currInterestRate = 0.04;

   // 一个静态属性。
   public static double InterestRate
   {
     get { return currInterestRate; }
     set { currInterestRate = value; }
   }
   ...
}
```

如果你想使用这个属性来代替之前的静态方法，你可以像这样更新你的 `Main()` 方法：

```csharp
// 通过属性打印当前利率。
Console.WriteLine("Interest Rate is: {0}", SavingsAccount.InterestRate);
```

# 理解自动属性

当你构建属性来封装数据时，通常会发现在 `set` 作用域中有代码来强制执行程序的业务规则。然而，在某些情况下，你可能除了获取和设置值之外，不需要任何实现逻辑。这意味着你最终可能会得到大量如下所示的代码：

```csharp
// 一个使用标准属性语法的 Car 类型。
class Car
{
   private string carName = "";
   public string PetName
   {
     get { return carName; }
     set { carName = value; }
   }
}
```

在这些情况下，多次定义私有支持字段和简单的属性定义可能会变得相当冗长。举例来说，如果你正在建模一个需要九个私有字段数据点的类，你最终会编写九个相关的属性，而这些属性几乎只是封装服务的薄包装器。

为了简化提供字段数据简单封装的过程，你可以使用自动属性语法。顾名思义，此特性将使用一种新的语法，把定义私有支持字段及相关 C# 属性成员的工作交给编译器处理。为了演示，创建一个名为 `AutoProps` 的新控制台应用程序项目。现在，考虑对 `Car` 类的重新设计，它使用此语法快速创建三个属性：

```csharp
class Car
{
   // 自动属性！无需定义支持字段。
   public string PetName { get; set; }
   public int Speed { get; set; }
   public string Color { get; set; }
}
```

![Image](img/image01664.jpeg) **注意** Visual Studio 提供了`prop`代码片段。如果在类定义中键入`prop`并按两次 Tab 键，IDE 将生成新自动属性的起始代码。然后，你可以使用 Tab 键循环遍历定义的每个部分以填写详细信息。试试看！

定义自动属性时，只需指定访问修饰符、基础数据类型、属性名称以及空的`get`/`set`作用域。在编译时，你的类型将获得一个自动生成的私有支持字段以及`get`/`set`逻辑的合适实现。

![Image](img/image01664.jpeg) **注意** 自动生成的私有支持字段的名称在你的 C# 代码库中不可见。查看它的唯一方法是使用诸如`ildasm.exe`之类的工具。

在当前的 C# 版本中，现在可以通过省略`set`作用域来定义“只读自动属性”。但是，无法定义只写属性。为了巩固理解，请考虑以下内容：

```
// 只读属性？这是可以的！
public int MyReadOnlyProp { get; }

// 只写属性？错误！
public int MyWriteOnlyProp { set; }
```

## 与自动属性交互

由于编译器会在编译时定义私有支持字段（并且这些字段在 C# 代码中无法直接访问），因此定义自动属性的类始终需要使用属性语法来获取和设置底层值。这一点很重要，因为许多程序员在类定义内部直接使用私有字段，而在此情况下这是不可能的。例如，如果`Car`类要提供一个`DisplayStats()`方法，它需要使用属性名称来实现此方法。

```
class Car
{
   // 自动属性！
   public string PetName { get; set; }
   public int Speed { get; set; }
   public string Color { get; set; }

   public void DisplayStats()
   {
       Console.WriteLine("Car Name: {0}", PetName);
       Console.WriteLine("Speed: {0}", Speed);
       Console.WriteLine("Color: {0}", Color);
   }
}
```

当你使用通过自动属性定义的对象时，你将能够使用预期的属性语法来赋值和获取值。

```
static void Main(string[] args)
{
   Console.WriteLine("***** Fun with Automatic Properties *****\n");

   Car c = new Car();
   c.PetName = "Frank";
   c.Speed = 55;
   c.Color = "Red";

   Console.WriteLine("Your car is named {0}? That’s odd...",
       c.PetName);
   c.DisplayStats();

   Console.ReadLine();
}
```

## 自动属性与默认值

当你使用自动属性封装数值或布尔数据时，你可以直接在代码库中使用自动生成的类型属性，因为隐藏的支持字段将被分配一个安全的默认值（布尔值为`false`，数值数据为`0`）。但是，请注意，如果你使用自动属性语法包装另一个类变量，隐藏的私有引用类型也将被设置为默认值`null`（如果不小心，这可能会带来问题）。

让我们在当前项目中插入一个名为`Garage`的新类，它使用两个自动属性（当然，一个真实的车库类可能会维护一个`Car`对象的集合；但这里请忽略这个细节）。

```csharp
class Garage
{
   // 隐藏的 int 类型后备字段被设置为零！
   public int NumberOfCars { get; set; }

   // 隐藏的 Car 类型后备字段被设置为 null！
   public Car MyAuto { get; set; }
}
```

鉴于 C# 中字段数据的默认值，你可以直接打印 `NumberOfCars` 的值（因为它会被自动赋值为零），但如果你直接调用 `MyAuto`，在运行时将会收到“空引用异常”，因为后台使用的 `Car` 成员变量尚未被分配新对象。

```csharp
static void Main(string[] args)
{
   ...
   Garage g = new Garage();

   // 正常，打印默认值零。
   Console.WriteLine("Number of Cars: {0}", g.NumberOfCars);

   // 运行时错误！后备字段当前为 null！
   Console.WriteLine(g.MyAuto.PetName);
   Console.ReadLine();
}
```

为了解决这个问题，你可以更新类的构造函数，确保对象以安全的方式创建。示例如下：

```csharp
class Garage
{
   // 隐藏的后备字段被设置为零！
   public int NumberOfCars { get; set; }

   // 隐藏的后备字段被设置为 null！
   public Car MyAuto { get; set; }

   // 必须使用构造函数来覆盖分配给隐藏后备字段的默认值。
   public Garage()
   {
       MyAuto = new Car();
       NumberOfCars = 1;
   }
   public Garage(Car car, int number)
   {
       MyAuto = car;
       NumberOfCars = number;
   }
}
```

经过这样的修改，你现在可以将一个 `Car` 对象放入 `Garage` 对象中，如下所示：

```csharp
static void Main(string[] args)
{
   Console.WriteLine("***** Fun with Automatic Properties *****\n");

   // 创建一辆车。
   Car c = new Car();
   c.PetName = "Frank";
   c.Speed = 55;
   c.Color = "Red";
   c.DisplayStats();

   // 将车放入车库。
   Garage g = new Garage();
   g.MyAuto = c;
   Console.WriteLine("Number of Cars in garage: {0}", g.NumberOfCars);
   Console.WriteLine("Your car is named: {0}", g.MyAuto.PetName);

   Console.ReadLine();
}
```

## 自动属性的初始化

虽然前面的方法运行良好，但随着最新版本 C# 语言的发布，你获得了一个新的语言特性，可以简化自动属性如何接收其初始值赋值的过程。回顾本章开头，类的数据字段可以在声明时直接赋初始值。示例如下：

```csharp
class Car
{
   private int numberOfDoors = 2;
}
```

类似地，C# 现在允许你为编译器生成的底层后备字段赋初始值。这让你免去了在类构造函数中添加额外代码语句以确保属性数据按预期创建的麻烦。

下面是一个更新后的 `Garage` 类版本，它将自动属性初始化为合适的值。请注意，你不再需要在默认类构造函数中添加额外的逻辑来确保安全赋值。在这个版本中，你直接将一个新的 `Car` 对象赋值给了 `MyAuto` 属性。

```csharp
class Garage
{
    // 隐藏的后备字段被设置为 1。
    public int NumberOfCars { get; set; } = 1;

    // 隐藏的后备字段被设置为一个新的 Car 对象。
    public Car MyAuto { get; set; } = new Car();

    public Garage() { }
    public Garage(Car car, int number)
    {
        MyAuto = car;
        NumberOfCars = number;
    }
}
```

你可能也会同意，自动属性是 C# 编程语言的一个不错特性，因为你可以使用简化的语法为一个类定义多个属性。当然，请注意，如果你正在构建一个需要除获取和设置底层私有字段之外的额外代码（例如数据验证逻辑、写入事件日志、与数据库通信等）的属性，你将需要手动定义一个“常规”的 .NET 属性类型。C# 自动属性除了为底层（编译器生成的）私有数据提供简单的封装外，不会做更多的事情。

![Image](img/image01664.jpeg) **源代码** `AutoProps` 项目可以在 `Chapter 5` 子目录中找到。

## 理解对象初始化语法

如本章所示，构造函数允许你在创建新对象时指定起始值。与此相关，属性允许你以安全的方式获取和设置底层数据。当你使用其他人的类（包括 .NET 基类库中的类）时，你经常会发现没有一个构造函数允许你设置所有的底层状态数据。鉴于此，程序员通常被迫选择最佳的构造函数，然后使用一些提供的属性进行赋值。

为了简化让对象启动并运行的过程，C# 提供了*对象初始化语法*。使用这种技术，可以在几行代码内创建一个新的对象变量并分配一系列属性和/或公共字段。在语法上，对象初始化器由一个逗号分隔的指定值列表组成，并用 `{` 和 `}` 标记括起来。初始化列表中的每个成员都映射到正在初始化的对象的公共字段或公共属性的名称。

为了演示这种语法，创建一个名为 `ObjectInitializers` 的新控制台应用程序项目。现在，考虑一个名为 `Point` 的简单类，它使用自动属性创建（这对于对象初始化语法不是必需的，但有助于编写简洁的代码）。

```csharp
class Point
{
   public int X { get; set; }
   public int Y { get; set; }

   public Point(int xVal, int yVal)
   {
       X = xVal;
       Y = yVal;
   }
   public Point() { }

   public void DisplayStats()
   {
       Console.WriteLine("[{0}, {1}]", X, Y);
   }
}
```

现在考虑如何使用以下任何一种方法创建 `Point` 对象：

```csharp
static void Main(string[] args)
{
   Console.WriteLine("***** Fun with Object Init Syntax *****\n");

   // 通过手动设置每个属性来创建一个 Point。
   Point firstPoint = new Point();
   firstPoint.X = 10;
   firstPoint.Y = 10;
   firstPoint.DisplayStats();

   // 或者通过自定义构造函数创建一个 Point。
   Point anotherPoint = new Point(20, 20);
   anotherPoint.DisplayStats();

   // 或者使用对象初始化语法创建一个 Point。
   Point finalPoint = new Point { X = 30, Y = 30 };
   finalPoint.DisplayStats();
   Console.ReadLine();
}
```

最后一个 `Point` 变量没有使用自定义构造函数（就像传统做法那样），而是将值设置给公共的 `X` 和 `Y` 属性。在幕后，会调用该类型的默认构造函数，然后将值设置给指定的属性。就此而言，对象初始化语法只是使用默认构造函数创建类变量并逐个属性设置状态数据的语法的简写形式。

### 使用初始化语法调用自定义构造函数

前面的示例通过隐式调用类型的默认构造函数来初始化 `Point` 类型。

```csharp
// 这里，隐式调用了默认构造函数。
Point finalPoint = new Point { X = 30, Y = 30 };
```

如果你想明确这一点，也可以显式调用默认构造函数，如下所示：

```csharp
// 这里，显式调用了默认构造函数。
Point finalPoint = new Point() { X = 30, Y = 30 };
```

请注意，当你使用初始化语法构造一个类型时，你可以调用该类定义的*任何*构造函数。我们的 `Point` 类型当前定义了一个双参数构造函数来设置 (*x, y*) 位置。因此，下面的 `Point` 声明会导致 `X` 值为 `100`，`Y` 值为 `100`，尽管构造函数参数指定了值 `10` 和 `16`：

```csharp
// 调用自定义构造函数。
Point pt = new Point(10, 16) { X = 100, Y = 100 };
```

鉴于当前 `Point` 类型的定义，在初始化语法中使用自定义构造函数并不是特别有用（而且略显冗长）。然而，如果你的 `Point` 类型提供了一个新的构造函数，允许调用者（通过名为 `PointColor` 的自定义 `enum`）设置颜色，那么自定义构造函数与对象初始化语法的结合就变得清晰了。假设你已将 `Point` 更新如下：

```csharp
enum PointColor
{ LightBlue, BloodRed, Gold }

class Point
{
   public int X { get; set; }
   public int Y { get; set; }
   public PointColor Color{ get; set; }

   public Point(int xVal, int yVal)
   {
     X = xVal;
     Y = yVal;
     Color = PointColor.Gold;
   }

   public Point(PointColor ptColor)
   {
     Color = ptColor;
   }

   public Point()
     : this(PointColor.BloodRed){ }

   public void DisplayStats()
   {
     Console.WriteLine("[{0}, {1}]", X, Y);
     Console.WriteLine("Point is {0}", Color);
   }
}
```

有了这个新的构造函数，你现在可以按如下方式创建一个金色点（位于 90, 20）：

```csharp
// 使用初始化语法调用一个更有趣的自定义构造函数。
Point goldPoint = new Point(PointColor.Gold){ X = 90, Y = 20 };
goldPoint.DisplayStats();
```

## 使用初始化语法初始化数据

正如本章前面简要提到的（并在第 6 章中详细讨论过），“has-a”（拥有）关系允许你通过定义现有类的成员变量来组合新类。例如，假设你现在有一个 `Rectangle` 类，它使用 `Point` 类型来表示其左上角和右下角坐标。由于自动属性会将类变量的所有字段设置为 `null`，你将使用“传统”属性语法来实现这个新类。

```csharp
class Rectangle
{
   private Point topLeft = new Point();
   private Point bottomRight = new Point();

   public Point TopLeft
   {
     get { return topLeft; }
     set { topLeft = value; }
   }
   public Point BottomRight
   {
     get { return bottomRight; }
     set { bottomRight = value; }
   }

   public void DisplayStats()
   {
     Console.WriteLine("[TopLeft: {0}, {1}, {2} BottomRight: {3}, {4}, {5}]",
       topLeft.X, topLeft.Y, topLeft.Color,
       bottomRight.X, bottomRight.Y, bottomRight.Color);
   }
}
```

使用对象初始化语法，你可以按如下方式创建一个新的 `Rectangle` 变量并设置内部的 `Point`：

```csharp
// 创建并初始化一个 Rectangle。
Rectangle myRect = new Rectangle
{
   TopLeft = new Point { X = 10, Y = 10 },
   BottomRight = new Point { X = 200, Y = 200}
};
```

同样，对象初始化语法的好处在于它基本上减少了按键次数（假设没有合适的构造函数）。以下是创建类似 `Rectangle` 的传统方法：

```csharp
// 老派方法。
Rectangle r = new Rectangle();
Point p1 = new Point();
p1.X = 10;
p1.Y = 10;
r.TopLeft = p1;
Point p2 = new Point();
p2.X = 200;
p2.Y = 200;
r.BottomRight = p2;
```

虽然你可能觉得对象初始化语法需要一点时间来适应，但一旦你熟悉了这种代码，你会非常满意于它能以最小的麻烦和干扰，快速建立新对象的状态。

![Image](img/image01664.jpeg) 源代码 `ObjectInitilizers` 项目可以在 `Chapter 5` 子目录中找到。

# 使用常量字段数据

C# 提供了 `const` 关键字来定义常量数据，这些数据在初始赋值后永远不能更改。正如你可能猜到的，当你在应用程序中定义一组与给定类或结构逻辑相关的已知值时，这会很有帮助。

假设你正在构建一个名为 `MyMathClass` 的工具类，它需要为 PI 定义一个值（为简单起见，我们假设为 3.14）。首先创建一个名为 `ConstData` 的新控制台应用程序项目。考虑到你不希望允许其他开发人员在代码中更改此值，PI 可以用以下常量来建模：

```csharp
namespace ConstData
{
   class MyMathClass
   {
     public const double PI = 3.14;
   }

   class Program
   {
     static void Main(string[] args)
     {
       Console.WriteLine("***** Fun with Const *****\n");
       Console.WriteLine("The value of PI is: {0}", MyMathClass.PI);
       // 错误！不能更改常量！
       // MyMathClass.PI = 3.1444;

       Console.ReadLine();
     }
   }
}
```

请注意，你使用类名前缀（即 `MyMathClass.PI`）来引用由 `MyMathClass` 定义的常量数据。这是因为类的常量字段是隐式 *static*（静态）的。但是，允许在方法或属性的作用域内定义和访问局部常量变量。示例如下：

```csharp
static void LocalConstStringVariable()
{
   // 可以直接访问局部常量数据点。
   const string fixedStr = "Fixed string Data";
   Console.WriteLine(fixedStr);

   // 错误！
   // fixedStr = "This will not work!";
}
```

无论你在何处定义常量数据，始终要记住的一点是，分配给常量的初始值必须在定义常量时指定。因此，如果你要修改 `MyMathClass`，使得 PI 的值在类构造函数中赋值，如下所示：

```csharp
class MyMathClass
{
   // 尝试在构造函数中设置 PI？
   public const double PI;

   public MyMathClass()
   {
     // 不可能——必须在声明时赋值。
     PI = 3.14;
   }
}
```

你会收到一个编译时错误。这个限制的原因在于常量数据的值必须在编译时已知。如你所知，构造函数（或任何其他方法）是在运行时调用的。

# 理解只读字段

与常量数据密切相关的是*只读字段数据*（不应与只读属性混淆）。与常量一样，只读字段在初始赋值后不能更改。但是，与常量不同，分配给只读字段的值可以在运行时确定，因此可以在构造函数的作用域内合法赋值，但不能在其他地方赋值。

当你直到运行时才知道字段的值时（可能是因为需要读取外部文件来获取该值），但又希望确保该值在那之后不会改变，这会很有帮助。为了说明，假设对 `MyMathClass` 进行如下更新：

```csharp
class MyMathClass
{
   // 只读字段可以在构造函数中赋值，
   // 但不能在其他地方赋值。
   public readonly double PI;

   public MyMathClass ()
   {
     PI = 3.14;
   }
}
```

同样，任何在构造函数作用域之外对标记为 `readonly` 的字段进行赋值的尝试都会导致编译器错误。

```csharp
class MyMathClass
{
   public readonly double PI;
   public MyMathClass ()
   {
     PI = 3.14;
   }

   // 错误！
   public void ChangePI()
   { PI = 3.14444;}
}
```

## 静态只读字段

与常量字段不同，只读字段不是隐式静态的。因此，如果你想在类级别公开 `PI`，必须显式使用 `static` 关键字。如果你在编译时就知道静态只读字段的值，那么初始赋值看起来与常量类似（然而，在这种情况下，首先使用 `const` 关键字会更简单，因为你是在声明时分配数据字段）。

```csharp
class MyMathClass
{
   public static readonly double PI = 3.14;
}
```

```csharp
class Program
{
   static void Main(string[] args)
   {
     Console.WriteLine("***** 常量趣味编程 *****");
     Console.WriteLine("PI 的值是: {0}", MyMathClass.PI);
     Console.ReadLine();
   }
}
```

然而，如果静态只读字段的值在运行时才能确定，则必须使用本章前面介绍的静态构造函数。

```csharp
class MyMathClass
{
   public static readonly double PI;

   static MyMathClass()
   { PI = 3.14; }
}
```

![Image](img/image01664.jpeg) 源代码 `ConstData` 项目包含在 `第 5 章` 子目录中。

# 理解分部类

最后但同样重要的是，理解 C# `partial` 关键字的作用至关重要。一个生产级别的类很容易在一个 `*.cs` 文件中包含成百上千行（甚至数千行）代码。事实证明，在创建类时，许多样板代码在处理好之后通常可以基本忽略。例如，字段数据、属性和构造函数在生产过程中往往保持不变，而方法则经常需要修改以适应更新的算法等。

在 C# 中，你可以将一个类分割到多个代码文件中，从而将样板代码与更实用（且更复杂）的成员隔离开来。为了说明分部类的用途，请在 Visual Studio 中打开本章前面创建的 `EmployeeApp` 项目，然后打开 `Employee.cs` 文件进行编辑。回想一下，这个单一文件包含了该类的所有方面的代码。

```csharp
class Employee
{
   // 字段数据

   // 构造函数

   // 方法

   // 属性
}
```

使用分部类，你可以选择将（例如）属性、构造函数和字段数据移动到一个名为 `Employee.Core.cs` 的新文件中（文件名无关紧要）。第一步是在当前类定义中添加 `partial` 关键字，并剪切要放入新文件的代码。

```csharp
// Employee.cs
partial class Employee
{
   // 方法

   // 属性
}
```

接下来，假设你已在项目中插入了一个新的类文件，你可以通过简单的剪切/粘贴操作将数据字段和构造函数移动到新文件中。此外，你*必须*在类定义的这一部分添加 `partial` 关键字。示例如下：

```csharp
// Employee.Core.cs
partial class Employee
{
   // 字段数据

   // 构造函数
}
```

![Image](img/image01664.jpeg) 注意 请记住，分部类定义的每个部分都必须使用 `partial` 关键字进行标记！

编译修改后的项目后，你应该看不到任何区别。分部类的整个概念仅在设计时实现。应用程序编译后，程序集中只有一个统一的类。定义分部类型时唯一的要求是类型名称（本例中为 `Employee`）必须相同，并且定义在同一个 .NET 命名空间内。

## 分部类的使用场景？

现在你已经了解了如何定义分部类的机制，你可能会想知道究竟何时（以及是否）需要这样做。老实说，你可能不需要经常使用分部类定义。然而，Visual Studio 在后台一直在使用它们。例如，如果你正在使用 Windows Presentation Foundation (WPF) 构建图形用户界面，你会注意到 Visual Studio 将所有设计器生成的代码放入一个专用的分部类文件中，让你可以专注于自定义编程逻辑（而不会受到设计器生成代码的干扰）。

![Image](img/image01664.jpeg) 源代码 `EmployeeAppPartial` 项目可以在 `第 5 章` 子目录中找到。

# 总结

本章的重点是向你介绍 C# 类类型的作用。如你所见，类可以包含任意数量的`构造函数`，使对象用户能够在创建时建立对象的状态。本章还阐述了几种类设计技术（以及相关关键字）。回顾一下，`this` 关键字可用于获取对当前对象的访问权，`static` 关键字允许你定义绑定在类（而非对象）级别的字段和成员，而 `const` 关键字（以及 `readonly` 修饰符）允许你定义一个在初始赋值后永远不能更改的数据点。

本章的大部分内容深入探讨了 OOP 的第一个支柱：封装。你学习了 C# 的访问修饰符、类型属性的作用、对象初始化语法以及分部类。掌握了这些知识后，你现在可以转向下一章，学习如何使用继承和多态性构建一系列相关的类。