# 理解继承与多态

第 5 章 探讨了 OOP 的第一个支柱：封装。当时，你学习了如何使用构造函数和各种成员（字段、属性、方法、常量和只读字段）构建一个定义良好的类类型。本章将重点介绍 OOP 的其余两个支柱：继承和多态。

首先，你将学习如何使用*继承*构建一系列相关的类。你将看到，这种代码重用形式允许你在父类中定义通用功能，子类可以利用并可能修改这些功能。在此过程中，你将学习如何使用虚成员和抽象成员在类层次结构中建立*多态接口*，以及显式转换的作用。

本章最后将探讨 .NET 基类库中终极父类 `System.Object` 的作用。

## 继承的基本机制

回顾第 5 章，继承是 OOP 的一个方面，它促进了代码重用。具体来说，代码重用有两种形式：继承（“is-a”关系）和包含/委托模型（“has-a”关系）。让我们从研究“is-a”关系的经典继承模型开始本章。

当你在类之间建立“is-a”关系时，你是在两个或多个类类型之间构建依赖关系。经典继承的基本思想是，可以以现有类为起点创建新类。从一个简单的例子开始，创建一个名为 `Basic Inheritance` 的新控制台应用程序项目。现在假设你设计了一个名为 `Car` 的类，它模拟了汽车的一些基本细节。

```csharp
// 一个简单的基类。
class Car
{
  public readonly int maxSpeed;
  private int currSpeed;

public Car(int max)
  {
    maxSpeed = max;
  }
  public Car()
  {
    maxSpeed = 55;
  }
  public int Speed
  {
    get { return currSpeed; }
    set
    {
      currSpeed = value;
      if (currSpeed > maxSpeed)
      {
        currSpeed = maxSpeed;
      }
    }
  }
}
```

请注意，`Car` 类使用封装服务，通过一个名为 `Speed` 的公共属性来控制对私有字段 `currSpeed` 的访问。此时，你可以像下面这样使用你的 `Car` 类型：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 基本继承 *****\n");
  // 创建一个 Car 对象并设置最大速度。
  Car myCar = new Car(80);

// 设置当前速度，并打印它。
  myCar.Speed = 50;
  Console.WriteLine("我的车以 {0} MPH 的速度行驶", myCar.Speed);
  Console.ReadLine();
}
```

### 指定现有类的父类



现在假设您想要构建一个名为`MiniVan`的新类。与基本的`Car`类类似，您希望定义`MiniVan`类来支持最大速度、当前速度的数据，以及一个名为`Speed`的属性，以便对象使用者可以修改对象的状态。显然，`Car`和`MiniVan`类是相关的；事实上，可以说`MiniVan`是`Car`的一种类型（“is-a”关系）。这种“is-a”关系（正式术语为*经典继承*）允许您构建新的类定义，以扩展现有类的功能。

作为新类基础的现有类被称为*基类*、*超类*或*父类*。基类的作用是定义所有扩展它的类的公共数据和成员。扩展类正式称为*派生类*或*子类*。在 C#中，您可以在类定义中使用冒号运算符来建立类之间的“is-a”关系。假设您已经编写了以下新的`MiniVan`类：

```
// MiniVan "is-a" Car.
class MiniVan : Car
{
}
```

目前，这个新类尚未定义任何成员。那么，通过将`MiniVan`从`Car`基类扩展，您获得了什么？简单来说，`MiniVan`对象现在可以访问父类中定义的每个公共成员。

![Image](img/image01664.jpeg) **注意** 尽管构造函数通常被定义为公共的，但派生类永远不会继承父类的构造函数。构造函数仅用于构造它们所定义的类。

鉴于这两种类类型之间的关系，您现在可以像这样使用`MiniVan`类：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Basic Inheritance *****\n");
...
  // Now make a MiniVan object.
  MiniVan myVan = new MiniVan();
  myVan.Speed = 10;
  Console.WriteLine("My van is going {0} MPH",
    myVan.Speed);
  Console.ReadLine();
}
```

再次注意，尽管您没有向`MiniVan`类添加任何成员，但您可以直接访问父类的公共`Speed`属性，从而实现了代码重用。这比创建一个与`Car`具有相同成员（例如`Speed`属性）的`MiniVan`类要好得多。如果您在这两个类之间重复代码，那么您现在需要维护两套代码，这无疑是对时间的浪费。

请始终记住，继承保留了封装性；因此，以下代码会导致编译器错误，因为私有成员永远无法从对象引用中访问：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Basic Inheritance *****\n");
...
  // Make a MiniVan object.
  MiniVan myVan = new MiniVan();
    myVan.Speed = 10;
  Console.WriteLine("My van is going {0} MPH",
  myVan.Speed);

// Error! Can’t access private members!
  myVan.currSpeed = 55;
  Console.ReadLine();
}
```

与此相关的是，如果`MiniVan`定义了自己的成员集，它仍然无法访问`Car`基类的任何私有成员。请记住，私有成员*只能*由定义它的类访问。例如，`MiniVan`中的以下方法会导致编译器错误：

```
// MiniVan derives from Car.
class MiniVan : Car
{
  public void TestMethod()
  {
   // OK! Can access public members
   // of a parent within a derived type.
   Speed = 10;

// Error! Cannot access private
   // members of parent within a derived type.
   currSpeed = 10;
  }
}
```

## 关于多个基类

谈到基类，重要的是要记住 C#要求一个给定的类只能有*一个*直接基类。不可能创建一个直接派生自两个或多个基类的类类型（这种技术在非托管 C++中受支持，被称为*多重继承*，或简称 MI）。如果您尝试创建一个指定两个直接父类的类，如下面的代码所示，您将收到编译器错误：

```
// Illegal! C# does not allow
// multiple inheritance for classes!
class WontWork
  : BaseClassOne, BaseClassTwo
{}
```

正如您将在第 8 章中看到的，.NET 平台允许一个给定的类或结构实现任意数量的离散接口。通过这种方式，C#类型可以表现出多种行为，同时避免与 MI 相关的复杂性。与此相关的是，虽然一个类只能有一个直接基类，但一个接口可以直接从多个接口派生。使用这种技术，您可以构建复杂的接口层次结构来模拟复杂的行为（再次参见第 8 章）。

## `sealed`关键字

C#提供了另一个关键字`sealed`，用于防止继承发生。当您将一个类标记为`sealed`时，编译器将不允许您从此类型派生。例如，假设您决定进一步扩展`MiniVan`类没有意义。

```
// The MiniVan class cannot be extended!
sealed class MiniVan : Car
{
}
```

如果您（或您的队友）尝试从此类派生，您将收到一个编译时错误。

```
// Error! Cannot extend
// a class marked with the sealed keyword!
class DeluxeMiniVan
  : MiniVan
{}
```

大多数情况下，当您设计一个工具类时，密封类是最有意义的。例如，`System`命名空间定义了大量的密封类。您可以通过打开 Visual Studio 对象浏览器（通过“视图”菜单）并选择`mscorlib.dll`程序集的`System`命名空间中的`String`类来亲自验证这一点。请注意图 6-1 中用于表示`sealed`类的图标。

![9781484213339_Fig06-01.jpg](img/image01706.jpeg)

图 6-1. 基类库定义了大量的密封类型，例如`System.String`

因此，就像`MiniVan`一样，如果您尝试构建一个扩展`System.String`的新类，您将收到一个编译时错误。

```
// Another error! Cannot extend
// a class marked as sealed!
class MyString
  : String
{}
```

![Image](img/image01664.jpeg) **注意** 在第 4 章中，您了解到 C#结构总是隐式密封的（参见表 4-3）。因此，您永远不能从一个结构派生另一个结构，不能从一个类派生一个结构，也不能从一个结构派生一个类。结构只能用于建模独立的、原子的、用户定义的数据类型。如果您想利用“is-a”关系，您必须使用类。

正如您所猜测的，关于继承还有很多细节，您将在本章的剩余部分中了解到。现在，只需记住冒号运算符允许您建立基类/派生类关系，而`sealed`关键字则阻止后续的继承发生。

## 修订 Visual Studio 类图

在第 2 章中，我简要提到 Visual Studio 允许您在设计时以可视方式建立基类/派生类关系。要利用 IDE 的这一方面，您的第一步是将一个新的类图文件包含到当前项目中。为此，请访问“项目”![image](img/image01665.jpeg) “添加新项”菜单选项，然后单击“类图”图标（在图 6-2 中，我将文件从`ClassDiagram1.cd`重命名为`Cars.cd`）。

![9781484213339_Fig06-02.jpg](img/image01707.jpeg)

图 6-2. 插入一个新的类图



点击 **Add** 按钮后，您将看到一个空白的设计图面。要向类设计器添加类型，只需将每个文件从“解决方案资源管理器”窗口拖放到图面上。另外请注意，如果您从可视化设计器中删除某个项（只需选中它并按 **Delete** 键），这不会销毁相关的源代码，而只是将该项从设计图面上移除。图 6-3 显示了当前的类层次结构。

![9781484213339_Fig06-03.jpg](img/image01708.jpeg)

图 6-3. Visual Studio 的可视化设计器

除了显示当前应用程序中类型之间的关系之外，回顾第 2 章的内容，您还可以使用“类设计器”工具箱和“类详细信息”窗口创建新类型并填充其成员。

如果您希望在本书的剩余部分使用这些可视化工具，请随意使用。但是，请务必分析生成的代码，以便对这些工具为您所做的工作有扎实的理解。

![Image](img/image01664.jpeg) **源代码** 基本继承项目位于`第 6 章`子目录中。

## OOP 的第二大支柱：继承的细节

现在您已经了解了继承的基本语法，让我们创建一个更复杂的示例，并深入了解构建类层次结构的众多细节。为此，您将重用您在第 5 章中设计的`Employee`类。首先，创建一个名为`Employees`的新 C# 控制台应用程序项目。

接下来，激活“项目”![image](img/image01665.jpeg) “添加现有项”菜单选项，并导航到您在第 5 章的`EmployeeApp`示例中创建的`Employee.cs`和`Employee.Core.cs`文件的位置。通过 **Ctrl+单击** 选择每个文件，然后单击 **添加** 按钮。Visual Studio 会将每个文件复制到当前项目中（因为这些是完整副本，您无需担心更改您在第 5 章项目中完成的原始工作）。

在开始构建一些派生类之前，您需要处理一个细节。由于原始的`Employee`类是在名为`EmployeeApp`的项目中创建的，因此该类已被包装在名称相同的 .NET 命名空间中。第 14 章将详细讨论命名空间；但是，为简单起见，将当前命名空间（在两个文件位置中）重命名为`Employees`，以匹配您的新项目名称。

```
// 确保在两个 C# 文件中都更改命名空间名称！
namespace Employees
{
  partial class Employee
  {...}
}
```

![Image](img/image01664.jpeg) **注意** 作为健全性检查，请按 **Ctrl+F5** 编译并运行您的新项目。此时程序不会执行任何操作；但这将确保您没有任何编译器错误。

您的目标是创建一个类族，用于模拟公司中各种类型的员工。假设您希望利用`Employee`类的功能来创建两个新类（`SalesPerson`和`Manager`）。新的`SalesPerson`类“是一个”`Employee`（`Manager`也是如此）。请记住，在经典的继承模型下，基类（如`Employee`）用于定义所有后代共有的通用特征。子类（如`SalesPerson`和`Manager`）扩展了这种通用功能，同时添加了更具体的功能。

对于您的示例，您将假设`Manager`类通过记录股票期权的数量来扩展`Employee`，而`SalesPerson`类则维护已完成的销售数量。插入一个新的类文件（`Manager.cs`），该文件使用以下自动属性定义`Manager`类：

```
// 经理需要知道他们的股票期权数量。
class Manager : Employee
{
  public int StockOptions { get; set; }
}
```

接下来，添加另一个新的类文件（`SalesPerson.cs`），该文件使用一个合适的自动属性定义`SalesPerson`类。

```
// 销售人员需要知道他们的销售数量。
class SalesPerson : Employee
{
  public int SalesNumber { get; set; }
}
```

现在您已经建立了“是一个”关系，`SalesPerson`和`Manager`自动继承了`Employee`基类的所有公共成员。为了说明这一点，请按如下方式更新您的`Main()`方法：

```
// 创建一个子类对象并访问基类功能。
static void Main(string[] args)
{
  Console.WriteLine("***** The Employee Class Hierarchy *****\n");
  SalesPerson fred = new SalesPerson();
  fred.Age = 31;
  fred.Name = "Fred";
  fred.SalesNumber = 50;
  Console.ReadLine();
}
```

### 使用 `base` 关键字控制基类创建

目前，`SalesPerson`和`Manager`只能使用“免费的”默认构造函数创建（参见第 5 章）。考虑到这一点，假设您已经向`Manager`类型添加了一个六参数构造函数，其调用方式如下：

```
static void Main(string[] args)
{
...
  // 假设 Manager 有一个匹配此签名的构造函数：
  // (string fullName, int age, int empID,
  // float currPay, string ssn, int numbOfOpts)
  Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
  Console.ReadLine();
}
```

如果您查看参数列表，可以清楚地看到这些参数中的大部分应该存储在由`Employee`基类定义的成员变量中。为此，您可以在`Manager`类上按如下方式实现此自定义构造函数：

```
public Manager(string fullName, int age, int empID,
               float currPay, string ssn, int numbOfOpts)
{
  // 此属性由 Manager 类定义。
  StockOptions = numbOfOpts;

  // 使用父类的继承属性分配传入参数。
  ID = empID;
  Age = age;
  Name = fullName;
  Pay = currPay;

  // 哎呀！如果 SSN 属性是只读的，这将是一个编译器错误！
  SocialSecurityNumber = ssn;
}
```

这种方法第一个问题是，如果您将任何属性定义为只读（例如，`SocialSecurityNumber`属性），您将无法将传入的`string`参数分配给此字段，如该自定义构造函数的最后一条代码语句所示。

第二个问题是，您间接创建了一个效率相当低的构造函数，因为在 C# 中，除非您另行指定，否则基类的默认构造函数会在派生构造函数的逻辑执行之前自动调用。在此之后，当前的实现会访问`Employee`基类的多个公共属性来建立其状态。因此，在创建`Manager`对象的过程中，您实际上进行了七次命中（五次继承的属性调用和两次构造函数调用）！

为了帮助优化派生类的创建，您最好实现子类构造函数以显式调用适当的自定义基类构造函数，而不是默认构造函数。通过这种方式，您能够减少对继承的初始化成员的调用次数（从而节省处理时间）。首先，确保您的`Employee`父类具有以下五参数构造函数：

```
// 添加到 Employee 基类。
public Employee(string name, int age, int id, float pay, string ssn) : this(name, age, id, pay)
{
    empSSN = ssn;
}
```

现在，让我们使用`base`关键字改造`Manager`类型的自定义构造函数来实现这一点。

```
public Manager(string fullName, int age, int empID,
               float currPay, string ssn, int numbOfOpts)
  : base(fullName, age, empID, currPay, ssn)
{
  // 此属性由 Manager 类定义。
  StockOptions = numbOfOpts;
}
```



在这里，`base` 关键字紧跟在构造函数签名之后（这与使用 `this` 关键字在单个类上链式调用构造函数的语法非常相似，如第 5 章所述），它始终表示派生构造函数正在将数据传递给直接父类构造函数。在这种情况下，你显式调用了由 `Employee` 定义的五个参数的构造函数，从而在创建子类时避免了不必要的调用。自定义的 `SalesPerson` 构造函数看起来几乎完全相同。

```
// 作为通用规则，所有子类都应显式调用合适的
// 基类构造函数。
public SalesPerson(string fullName, int age, int empID,
  float currPay, string ssn, int numbOfSales)
  : base(fullName, age, empID, currPay, ssn)
{
  // 这属于我们自己的部分！
  SalesNumber = numbOfSales;
}
```

![Image](img/image01664.jpeg) **注意** 当子类想要访问父类定义的公共或受保护成员时，你可以使用 `base` 关键字。此关键字的使用不限于构造函数逻辑。在本章后面探讨多态性时，你将看到以这种方式使用 `base` 的示例。

最后，请记住，一旦你向类定义中添加了自定义构造函数，默认构造函数就会被静默移除。因此，请务必为 `SalesPerson` 和 `Manager` 类型重新定义默认构造函数。示例如下：

```
// 重新添加默认构造函数
// 同样在 Manager 类中。
public SalesPerson() {}
```

## 家族秘密：`protected` 关键字

如你所知，公共成员可以从任何地方直接访问，而私有成员只能由定义它们的类访问。回顾第 5 章，C# 借鉴了许多其他现代面向对象语言的做法，提供了一个额外的关键字来定义成员的可访问性：`protected`。

当基类定义了受保护的数据或受保护成员时，它就建立了一组可由任何后代直接访问的项。如果你希望允许 `SalesPerson` 和 `Manager` 子类直接访问由 `Employee` 定义的数据字段，可以按如下方式更新原始的 `Employee` 类定义：

```
// 受保护的状态数据。
partial class Employee
{
  // 派生类现在可以直接访问此信息。
  protected string empName;
  protected int empID;
  protected float currPay;
  protected int empAge;
  protected string empSSN;
...
}
```

在基类中定义受保护成员的好处是，派生类型不再需要使用公共方法或属性来间接访问数据。当然，可能的缺点是，当派生类型可以直接访问其父类的内部数据时，可能会意外绕过公共属性中现有的业务规则。当你定义受保护成员时，你是在父类和子类之间建立一种信任级别，因为编译器不会捕获任何违反类型业务规则的行为。

最后，要理解的是，对于对象用户而言，受保护数据被视为私有数据（因为用户“家族之外”）。因此，以下代码是非法的：

```
static void Main(string[] args)
{
  // 错误！无法从客户端代码访问受保护数据。
  Employee emp = new Employee();
  emp.empName = "Fred";
}
```

![Image](img/image01664.jpeg) **注意** 虽然 `protected` 字段数据可能会破坏封装，但定义 `protected` 方法是相当安全（且有用）的。在构建类层次结构时，通常定义一组仅供派生类型使用、不供外部世界使用的方法。

## 添加密封类

回顾一下，*密封*类不能被其他类扩展。如前所述，这种技术最常用于设计工具类时。然而，在构建类层次结构时，你可能会发现继承链中的某个分支应该被“封顶”，因为进一步扩展该分支没有意义。例如，假设你向程序中添加了另一个类（`PTSalesPerson`），它扩展了现有的 `SalesPerson` 类型。图 6-4 显示了当前的更新。

![9781484213339_Fig06-04.jpg](img/image01709.jpeg)

图 6-4. `PTSalesPerson` 类

`PTSalesPerson` 类当然代表兼职销售人员。为了便于讨论，假设你想确保没有其他开发者能够从 `PTSalesPerson` 派生子类。（毕竟，还有比“兼职”更兼职的吗？）同样，为了防止其他人扩展类，请使用 `sealed` 关键字。

```
sealed class PTSalesPerson : SalesPerson
{
  public PTSalesPerson(string fullName, int age, int empID,
                       float currPay, string ssn, int numbOfSales)
    :base (fullName, age, empID, currPay, ssn, numbOfSales)
  {
  }
    // 假设此处还有其他成员...
}
```

## 为包含/委托编程

回顾一下，代码复用有两种形式。你刚刚探讨了经典的“是一个”关系。在检查 OOP 的第三大支柱（多态性）之前，让我们先检查一下“有一个”关系（也称为*包含/委托模型*或*聚合*）。假设你创建了一个新类，用于模拟员工福利包，如下所示：

```
// 这个新类型将作为一个被包含的类。
class BenefitPackage
{
  // 假设我们有其他成员代表
  // 牙科/健康福利等。
  public double ComputePayDeduction()
  {
    return 125.0;
  }
}
```

显然，在 `BenefitPackage` 类和员工类型之间建立“是一个”关系会相当奇怪。（`Employee` “是一个” `BenefitPackage`？我不这么认为。）然而，很明显，两者之间可以建立某种关系。简而言之，你想表达每个员工“有一个” `BenefitPackage` 的想法。为此，你可以按如下方式更新 `Employee` 类定义：

```
// 员工现在拥有福利。
partial class Employee
{
  // 包含一个 BenefitPackage 对象。
  protected BenefitPackage empBenefits = new BenefitPackage();
...
}
```

至此，你已经成功包含了另一个对象。然而，将包含对象的功能暴露给外部世界需要委托。*委托* 简单来说就是在包含类中添加公共成员，这些成员使用被包含对象的功能。

例如，你可以更新 `Employee` 类，通过自定义属性暴露被包含的 `empBenefits` 对象，并通过一个名为 `GetBenefitCost()` 的新方法在内部使用其功能。

```
partial class Employee
{
  // 包含一个 BenefitPackage 对象。
  protected BenefitPackage empBenefits = new BenefitPackage();

// 暴露对象的某些福利行为。
  public double GetBenefitCost()
  { return empBenefits.ComputePayDeduction(); }

// 通过自定义属性暴露对象。
  public BenefitPackage Benefits
  {
    get { return empBenefits; }
    set { empBenefits = value; }
  }
...
}
```

在以下更新的 `Main()` 方法中，请注意如何与由 `Employee` 类型定义的内部 `BenefitsPackage` 类型进行交互。

```
static void Main(string[] args)
{
  Console.WriteLine("***** 员工类层次结构 *****\n");
  ...
  Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
  double cost = chucky.GetBenefitCost();
  Console.ReadLine();
}
```

## 理解嵌套类型定义



第 5 章简要提到了嵌套类型的概念，这是对刚刚探讨的“has-a”（包含）关系的一种变体。在 C#（以及其他.NET 语言）中，可以在类或结构体的作用域内直接定义类型（枚举、类、接口、结构体或委托）。一旦这样做，嵌套（或“内部”）类型就被视为嵌套（或“外部”）类的一个成员，并且在运行时看来，它可以像任何其他成员（字段、属性、方法和事件）一样被操作。嵌套类型的语法相当直接。

```
public class OuterClass
{
  // 公共嵌套类型可以被任何人使用。
  public class PublicInnerClass {}

  // 私有嵌套类型只能被包含类的成员使用。
  private class PrivateInnerClass {}
}
```

虽然语法相当清晰，但理解为什么要这样做可能并不显而易见。要掌握这项技术，请思考嵌套类型的以下特性：

*   嵌套类型允许你完全控制内部类型的访问级别，因为它们可以被声明为私有的（回想一下，非嵌套类不能使用 `private` 关键字声明）。
*   由于嵌套类型是包含类的一个成员，它可以访问包含类的私有成员。
*   通常，嵌套类型仅作为外部类的辅助工具，并不打算供外部世界使用。

当一个类型嵌套了另一个类类型时，它可以创建该类型的成员变量，就像处理任何数据点一样。但是，如果你想从包含类型的外部使用嵌套类型，则必须通过嵌套类型的作用域来限定它。请考虑以下代码：

```
static void Main(string[] args)
{
  // 创建并使用公共内部类。没问题！
  OuterClass.PublicInnerClass inner;
  inner = new OuterClass.PublicInnerClass();

  // 编译器错误！无法访问私有类。
  OuterClass.PrivateInnerClass inner2;
  inner2 = new OuterClass.PrivateInnerClass();
}
```

要在员工示例中使用这个概念，假设你现在将 `BenefitPackage` 直接嵌套在 `Employee` 类类型中。

```
partial class Employee
{
  public class BenefitPackage
  {
    // 假设我们有其他成员代表牙科/健康福利等。
    public double ComputePayDeduction()
    {
      return 125.0;
    }
  }
...
}
```

嵌套过程可以根据需要达到任意“深度”。例如，假设你想创建一个名为 `BenefitPackageLevel` 的枚举，用于记录员工可能选择的各种福利级别。为了在编程上强制 `Employee`、`BenefitPackage` 和 `BenefitPackageLevel` 之间的紧密联系，你可以像下面这样嵌套该枚举：

```
// Employee 嵌套 BenefitPackage。
public partial class Employee
{
  // BenefitPackage 嵌套 BenefitPackageLevel。
  public class BenefitPackage
  {
    public enum BenefitPackageLevel
    {
      Standard, Gold, Platinum
    }

    public double ComputePayDeduction()
    {
      return 125.0;
    }
  }
...
}
```

由于嵌套关系，请注意你需要如何使用这个枚举：

```
static void Main(string[] args)
{
...
  // 定义我的福利级别。
  Employee.BenefitPackage.BenefitPackageLevel myBenefitLevel =
    Employee.BenefitPackage.BenefitPackageLevel.Platinum;
  Console.ReadLine();
}
```

太棒了！至此，你已经接触了许多关键字（和概念），它们允许你通过经典继承、包含关系和嵌套类型来构建相关类型的层次结构。如果细节现在还不完全清晰，别担心。在本书的剩余部分，你还会构建许多其他的层次结构。接下来，让我们探讨面向对象编程的最后一个支柱：多态。

## 面向对象编程的第三大支柱：C# 的多态支持

回想一下，`Employee` 基类定义了一个名为 `GiveBonus()` 的方法，其原始实现如下：

```
public partial class Employee
{
  public void GiveBonus(float amount)
  {
    Pay += amount;
  }
...
}
```

由于这个方法是用 `public` 关键字定义的，你现在可以给销售人员和经理（以及兼职销售人员）发放奖金了。

```
static void Main(string[] args)
{
  Console.WriteLine("***** 员工类层次结构 *****\n");

  // 给每个员工发奖金？
  Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
  chucky.GiveBonus(300);
  chucky.DisplayStats();
  Console.WriteLine();

  SalesPerson fran = new SalesPerson("Fran", 43, 93, 3000, "932-32-3232", 31);
  fran.GiveBonus(200);
  fran.DisplayStats();
  Console.ReadLine();
}
```

当前设计的问题在于，公开继承的 `GiveBonus()` 方法对所有子类的操作方式完全相同。理想情况下，销售人员或兼职销售人员的奖金应该考虑其销售数量。也许经理除了加薪之外，还应该获得额外的股票期权。鉴于此，你突然面临一个有趣的问题：“相关类型如何对相同的请求做出不同的响应？” 再次，很高兴你问了！

### `virtual` 和 `override` 关键字

多态性提供了一种方式，让子类通过称为*方法重写*的过程，定义其基类所定义方法的自有版本。要改造你当前的设计，你需要理解 `virtual` 和 `override` 关键字的含义。如果一个基类想要定义一个*可能被*（但不一定被）子类重写的方法，它必须用 `virtual` 关键字标记该方法。

```
partial class Employee
{
  // 这个方法现在可以被派生类“重写”。
  public virtual void GiveBonus(float amount)
  {
    Pay += amount;
  }
...
}
```

![图片](img/image01664.jpeg) **注意** 用 `virtual` 关键字标记的方法（毫不奇怪）被称为*虚方法*。

当子类想要改变虚方法的实现细节时，它使用 `override` 关键字。例如，`SalesPerson` 和 `Manager` 可以像下面这样重写 `GiveBonus()`（假设 `PTSalesPerson` 不会重写 `GiveBonus()`，因此直接继承 `SalesPerson` 定义的版本）：

```
class SalesPerson : Employee
{
...
  // 销售人员的奖金受销售数量影响。
  public override void GiveBonus(float amount)
  {
    int salesBonus = 0;
    if (SalesNumber >= 0 && SalesNumber <= 100)
      salesBonus = 10;
    else
    {
      if (SalesNumber >= 101 && SalesNumber <= 200)
        salesBonus = 15;
      else
        salesBonus = 20;
    }
    base.GiveBonus(amount * salesBonus);
  }
}

class Manager : Employee
{
...
  public override void GiveBonus(float amount)
  {
    base.GiveBonus(amount);
    Random r = new Random();
    StockOptions += r.Next(500);
  }
}
```

注意每个重写的方法如何自由地利用 `base` 关键字来使用默认行为。

通过这种方式，你无需完全重新实现 `GiveBonus()` 背后的逻辑，而是可以重用（并可能扩展）父类的默认行为。

同时假设 `Employee` 类当前的 `DisplayStats()` 方法已被声明为虚方法。

```
public virtual void DisplayStats()
{
    Console.WriteLine("姓名: {0}", Name);
    Console.WriteLine("ID: {0}", ID);
    Console.WriteLine("年龄: {0}", Age);
    Console.WriteLine("薪资: {0}", Pay);
    Console.WriteLine("社保号: {0}", SocialSecurityNumber);
}
```



通过这种方式，每个子类都可以重写此方法，以分别显示销售数量（针对销售人员）和当前股票期权数量（针对经理）。例如，考虑`Manager`类中`DisplayStats()`方法的版本（`SalesPerson`类将以类似方式实现`DisplayStats()`来显示销售数量）。

```
public override void DisplayStats()
{
  base.DisplayStats();
  Console.WriteLine("Number of Stock Options: {0}", StockOptions);
}
```

现在，每个子类都可以自行解释这些虚方法的意义，每个对象实例都表现得像一个更独立的实体。

```
static void Main(string[] args)
{
  Console.WriteLine("***** The Employee Class Hierarchy *****\n");

// 更好的奖金制度！
  Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
  chucky.GiveBonus(300);
  chucky.DisplayStats();
  Console.WriteLine();

SalesPerson fran = new SalesPerson("Fran", 43, 93, 3000, "932-32-3232", 31);
  fran.GiveBonus(200);
  fran.DisplayStats();
  Console.ReadLine();
}
```

以下输出显示了到目前为止应用程序的一个可能测试运行结果：

```
***** The Employee Class Hierarchy *****

Name: Chucky
ID: 92
Age: 50
Pay: 100300
SSN: 333-23-2322
Number of Stock Options: 9337

Name: Fran
ID: 93
Age: 43
Pay: 5000
SSN: 932-32-3232
Number of Sales: 31
```

## 使用 Visual Studio IDE 重写虚成员

你可能已经注意到，在重写成员时，你必须记住每个参数的类型——更不用说方法名和参数传递约定（`ref`、`out` 和 `params`）。Visual Studio 有一个有用的功能，可以在重写虚成员时使用。如果你在类类型的作用域内键入 `override` 一词（然后按空格键），IntelliSense 将自动显示父类中定义的所有可重写成员的列表，如图 6-5 所示。

![9781484213339_Fig06-05.jpg](img/image01710.jpeg)

图 6-5. 快速查看可重写方法（Visual Studio 风格）

当你选择一个成员并按 Enter 键时，IDE 会响应并自动为你填充方法存根。请注意，你还会收到一条调用父类虚成员版本的代码语句（如果不需要，可以自由删除此行）。例如，如果你在重写 `DisplayStats()` 方法时使用了此技术，你可能会看到以下自动生成的代码：

```
public override void DisplayStats()
{
  base.DisplayStats();
}
```

## 密封虚成员

回顾一下，`sealed` 关键字可以应用于类类型，以防止其他类型通过继承扩展其行为。你可能还记得，我们密封了 `PTSalesPerson`，因为我们假设其他开发者进一步扩展此继承链是没有意义的。

与此相关，有时你可能不想密封整个类，而只是想防止派生类型重写特定的虚方法。例如，假设你不希望兼职销售人员获得定制的奖金。为了防止 `PTSalesPerson` 类重写虚方法 `GiveBonus()`，你可以在 `SalesPerson` 类中有效地密封此方法，如下所示：

```
// SalesPerson 已经密封了 GiveBonus() 方法！
class SalesPerson : Employee
{
...
  public override sealed void GiveBonus(float amount)
  {
    ...
  }
}
```

在这里，`SalesPerson` 确实重写了 `Employee` 类中定义的虚方法 `GiveBonus()`；但是，它明确将其标记为密封。因此，如果你尝试在 `PTSalesPerson` 类中重写此方法，你将收到编译时错误，如下代码所示：

```
sealed class PTSalesPerson : SalesPerson
{
  public PTSalesPerson(string fullName, int age, int empID,
                       float currPay, string ssn, int numbOfSales)
    :base (fullName, age, empID, currPay, ssn, numbOfSales)
  {
  }

// 编译器错误！无法在 PTSalesPerson 类中重写此方法，
  // 因为它已被密封。
  public override void GiveBonus(float amount)
  {
  }
}
```

## 理解抽象类

目前，`Employee` 基类被设计为为其后代提供各种数据成员，并提供两个可能被给定后代重写的虚方法（`GiveBonus()` 和 `DisplayStats()`）。虽然这很好，但当前设计有一个相当奇怪的副产品；你可以直接创建 `Employee` 基类的实例。

```
// 这到底意味着什么？
Employee X = new Employee();
```

在此示例中，`Employee` 基类的唯一真正目的是为所有子类定义公共成员。很可能，你并不希望任何人直接创建此类的实例，原因是 `Employee` 类型本身是一个过于通用的概念。例如，如果我走到你面前说：“我是一名员工！”我敢打赌，你的第一个问题会是：“你是哪种*类型的员工？”你是顾问、培训师、行政助理、文字编辑还是白宫助理？

鉴于许多基类往往是相当模糊的实体，对于此示例，一个更好的设计是防止在代码中直接创建新的 `Employee` 对象。在 C# 中，你可以通过在类定义中使用 `abstract` 关键字来以编程方式强制执行此操作，从而创建一个*抽象基类*。

```
// 将 Employee 类更新为抽象类
// 以防止直接实例化。
abstract partial class Employee
{
  ...
}
```

这样，如果你现在尝试创建 `Employee` 类的实例，将会收到编译时错误。

```
// 错误！无法创建抽象类的实例！
Employee X = new Employee();
```

乍一看，定义一个无法直接创建实例的类可能看起来很奇怪。然而，请记住，基类（无论是抽象的还是非抽象的）非常有用，因为它们包含了派生类型的所有公共数据和功能。使用这种抽象形式，你能够建模“员工”这个概念是完全有效的；它只是一个非具体的实体。还要理解，虽然你不能*直接*创建抽象类的实例，但在创建派生类时，它仍然会在内存中组装。因此，抽象类定义任意数量的构造函数是完全合理的（也是常见的），这些构造函数在分配派生类时会被*间接*调用。

至此，你已经构建了一个相当有趣的员工层次结构。在本章后面检查 C# 强制转换规则时，你将为此应用程序添加更多功能。在此之前，图 6-6 说明了当前设计的核心。

![9781484213339_Fig06-06.jpg](img/image01711.jpeg)

图 6-6. 员工层次结构

![Image](img/image01664.jpeg) **源代码**  Employees 项目包含在 `Chapter 6` 子目录中。

## 理解多态接口

当一个类被定义为抽象基类（通过 `abstract` 关键字）时，它可以定义任意数量的*抽象成员*。当你想要定义一个*不*提供默认实现但*必须*由每个派生类处理的成员时，可以使用抽象成员。通过这样做，你在每个后代上强制实施了一个*多态接口*，让它们负责处理提供抽象方法背后的细节。


简而言之，抽象基类的多态接口指的是其虚方法和抽象方法的集合。这比初看起来要有趣得多，因为面向对象编程的这一特性允许你构建易于扩展和灵活的软件应用程序。为了说明这一点，你将实现（并稍作修改）在第 5 章面向对象编程支柱概述中简要讨论的形状层次结构。首先，创建一个名为`Shapes`的新 C#控制台应用程序项目。

在图 6-7 中，注意`Hexagon`和`Circle`类型都继承自`Shape`基类。与任何基类一样，`Shape`定义了一些所有子类共有的成员（本例中为`PetName`属性和`Draw()`方法）。

![9781484213339_Fig06-07.jpg](img/image01712.jpeg)

图 6-7. 形状层次结构

与员工层次结构非常相似，你应该能看出，你不希望允许对象用户直接创建`Shape`的实例，因为它是一个过于抽象的概念。同样，为了防止直接创建`Shape`类型，你可以将其定义为抽象类。此外，鉴于你希望派生类型对`Draw()`方法做出独特的响应，我们将其标记为`virtual`并定义一个默认实现。

```
// 层次结构的抽象基类。
abstract class Shape
{
  public Shape(string name = "NoName")
  { PetName = name; }

public string PetName { get; set; }

// 一个虚方法。
  public virtual void Draw()
  {
    Console.WriteLine("Inside Shape.Draw()");
  }
}
```

注意，虚方法`Draw()`提供了一个默认实现，该实现仅打印一条消息，告知你正在调用`Shape`基类中的`Draw()`方法。现在回想一下，当一个方法被标记为`virtual`关键字时，该方法提供了一个所有派生类型自动继承的默认实现。如果子类选择这样做，它*可以*重写该方法，但并非*必须*。鉴于此，请考虑以下`Circle`和`Hexagon`类型的实现：

```
// Circle 没有重写 Draw()。
class Circle : Shape
{
  public Circle() {}
  public Circle(string name) : base(name){}
}

// Hexagon 重写了 Draw()。
class Hexagon : Shape
{
  public Hexagon() {}
  public Hexagon(string name) : base(name){}
  public override void Draw()
  {
    Console.WriteLine("Drawing {0} the Hexagon", PetName);
  }
}
```

当你再次记住子类*从不要求*重写虚方法时（如`Circle`的情况），抽象方法的有用性就变得非常清晰。因此，如果你创建`Hexagon`和`Circle`类型的实例，你会发现`Hexagon`知道如何正确地“绘制”自身，或者至少向控制台打印一条适当的消息。然而，`Circle`则有些困惑。

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Polymorphism *****\n");

Hexagon hex = new Hexagon("Beth");
  hex.Draw();
  Circle cir = new Circle("Cindy");
  // 调用基类实现！
  cir.Draw();
  Console.ReadLine();
}
```

现在考虑前面`Main()`方法的以下输出：

```
***** Fun with Polymorphism *****

Drawing Beth the Hexagon
Inside Shape.Draw()
```

显然，对于当前的层次结构来说，这不是一个明智的设计。为了强制每个子类重写`Draw()`方法，你可以将`Draw()`定义为`Shape`类的一个抽象方法，这一定义意味着你不提供任何默认实现。要在 C#中将方法标记为抽象，可以使用`abstract`关键字。注意，抽象成员不提供任何实现。

```
abstract class Shape
{
  // 强制所有子类定义如何被渲染。
  public abstract void Draw();
  ...
}
```

![Image](img/image01664.jpeg) **注意**  抽象方法只能在抽象类中定义。如果你尝试在其他地方定义，将会收到编译器错误。

标记为`abstract`的方法是纯协议。它们仅定义名称、返回类型（如果有）和参数集（如果需要）。在这里，抽象的`Shape`类通知派生类型：“我有一个名为`Draw()`的方法，它不接受参数且不返回任何内容。如果你从我这个类派生，你来弄清楚细节。”

鉴于此，你现在有义务在`Circle`类中重写`Draw()`方法。如果你不这样做，`Circle`也将被视为一个不可创建的抽象类型，必须用`abstract`关键字修饰（在这个例子中显然没有用）。以下是代码更新：

```
// 如果我们没有实现抽象的 Draw() 方法，Circle 也将被视为
// 抽象类，并且必须被标记为 abstract！
class Circle : Shape
{
  public Circle() {}
  public Circle(string name) : base(name) {}
  public override void Draw()
  {
    Console.WriteLine("Drawing {0} the Circle", PetName);
  }
}
```

简而言之，你现在可以假设任何从`Shape`派生的东西确实都有一个独特的`Draw()`方法版本。为了说明多态性的完整故事，请考虑以下代码：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Polymorphism *****\n");

// 创建一个 Shape 兼容对象的数组。
  Shape[] myShapes = {new Hexagon(), new Circle(), new Hexagon("Mick"),
    new Circle("Beth"), new Hexagon("Linda")};

// 遍历每个项目并与多态接口交互。
  foreach (Shape s in myShapes)
  {
    s.Draw();
  }
  Console.ReadLine();
}
```

以下是修改后的`Main()`方法的输出：

```
***** Fun with Polymorphism *****

Drawing NoName the Hexagon
Drawing NoName the Circle
Drawing Mick the Hexagon
Drawing Beth the Circle
Drawing Linda the Hexagon
```

这个`Main()`方法完美地展示了多态性。虽然不可能*直接*创建抽象基类（`Shape`）的实例，但你可以自由地将任何子类的引用存储到抽象基类变量中。因此，当你创建一个`Shape`数组时，该数组可以容纳任何从`Shape`基类派生的对象（如果你尝试将`Shape`不兼容的对象放入数组，将会收到编译器错误）。

鉴于`myShapes`数组中的所有项目确实都派生自`Shape`，你知道它们都支持相同的“多态接口”（或者更简单地说，它们都有一个`Draw()`方法）。当你遍历`Shape`引用数组时，底层类型是在运行时确定的。此时，内存中会调用正确版本的`Draw()`方法。

这种技术也使得安全地扩展当前层次结构变得简单。例如，假设你从抽象的`Shape`基类派生了更多类（`Triangle`、`Square`等）。由于多态接口，你的`foreach`循环中的代码完全不需要更改，因为编译器强制只有`Shape`兼容的类型才能被放入`myShapes`数组中。

理解成员隐藏

C# 提供了一种与重写方法逻辑相反的功能，称为*隐藏*。正式地说，如果派生类定义了一个与基类中定义的成员相同的成员，那么派生类就隐藏了父类的版本。在现实世界中，这种情况最可能发生在你（或你的团队）从并非自己创建的类进行子类化时（例如，当你购买第三方.NET 软件包时）。

为了说明起见，假设你从同事（或同学）那里收到一个名为`ThreeDCircle`的类，该类定义了一个名为`Draw()`且不带参数的子程序。

```
class ThreeDCircle
{
  public void Draw()
  {
    Console.WriteLine("Drawing a 3D Circle");
  }
}
```



你认为 `ThreeDCircle` “是一个” `Circle`，因此你从现有的 `Circle` 类型派生。

```
class ThreeDCircle : Circle
{
  public void Draw()
  {
    Console.WriteLine("Drawing a 3D Circle");
  }
}
```

重新编译后，你发现以下警告：

```
'ThreeDCircle.Draw()' hides inherited member 'Circle.Draw()'. To make the
current member override that implementation, add the override keyword. Otherwise add the new keyword.
```

问题在于你有一个派生类（`ThreeDCircle`），其中包含一个与继承方法完全相同的方法。要解决此问题，你有几个选项。你可以简单地使用 `override` 关键字更新父类的 `Draw()` 版本（如编译器所建议）。通过这种方法，`ThreeDCircle` 类型能够根据需要扩展父类的默认行为。但是，如果你无法访问定义基类的代码（同样，在许多第三方库中就是这种情况），你将无法将 `Draw()` 方法修改为虚拟成员，因为你无法访问代码文件！

作为替代方案，你可以将 `new` 关键字添加到派生类型（本例中为 `ThreeDCircle`）中有问题的 `Draw()` 成员。这样做明确声明派生类型的实现是有意设计为忽略父类的版本（再次强调，在现实世界中，如果外部 .NET 软件与你当前的软件发生冲突，这会很有帮助）。

```
// This class extends Circle and hides the inherited Draw() method.
class ThreeDCircle : Circle
{
  // Hide any Draw() implementation above me.
  public new void Draw()
  {
    Console.WriteLine("Drawing a 3D Circle");
  }
}
```

你也可以将 `new` 关键字应用于从基类继承的任何成员类型（字段、常量、静态成员或属性）。作为进一步的示例，假设 `ThreeDCircle` 想要隐藏继承的 `PetName` 属性。

```
class ThreeDCircle : Circle
{
  // Hide the PetName property above me.
  public new string PetName { get; set; }

  // Hide any Draw() implementation above me.
  public new void Draw()
  {
    Console.WriteLine("Drawing a 3D Circle");
  }
}
```

最后，请注意，仍然可以使用显式转换来触发被隐藏成员的基类实现，如下一节所述。例如，以下代码展示了：

```
static void Main(string[] args)
{
...
  // This calls the Draw() method of the ThreeDCircle.
  ThreeDCircle o = new ThreeDCircle();
  o.Draw();

  // This calls the Draw() method of the parent!
  ((Circle)o).Draw();
  Console.ReadLine();
}
```

![Image](img/image01664.jpeg) **源代码**  Shapes 项目可以在 `第 6 章` 子目录中找到。

## 理解基类/派生类转换规则

现在你已经能够构建一系列相关的类类型，你需要学习类*转换操作*的规则。为此，让我们回到本章前面创建的 `Employees` 层次结构，并向 `Program` 类添加一些新方法（如果你在跟着操作，请在 Visual Studio 中打开 `Employee` 项目）。如本章最后一节所述，系统中的最终基类是 `System.Object`。因此，一切都是一个 `Object`，并且可以这样对待。鉴于这一事实，将任何类型的实例存储在对象变量中是合法的。

```
static void CastingExamples()
{
  // A Manager "is-a" System.Object, so we can
  // store a Manager reference in an object variable just fine.
  object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
}
```

在 `Employees` 示例中，`Manager`、`SalesPerson` 和 `PTSalesPerson` 类型都扩展了 `Employee`，因此你可以将这些对象中的任何一个存储在有效的基类引用中。因此，以下语句也是合法的：

```
static void CastingExamples()
{
  // A Manager "is-a" System.Object, so we can
  // store a Manager reference in an object variable just fine.
  object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);

  // A Manager "is-an" Employee too.
  Employee moonUnit = new Manager("MoonUnit Zappa", 2, 3001, 20000, "101-11-1321", 1);

  // A PTSalesPerson "is-a" SalesPerson.
  SalesPerson jill = new PTSalesPerson("Jill", 834, 3002, 100000, "111-12-1119", 90);
}
```

类类型之间转换的第一条法则是，当两个类通过“是一个”关系关联时，将派生对象存储在基类引用中始终是安全的。正式地，这被称为*隐式转换*，因为根据继承法则，“它就能工作”。这带来了一些强大的编程结构。例如，假设你在当前的 `Program` 类中定义了一个新方法。

```
static void GivePromotion(Employee emp)
{
  // Increase pay...
  // Give new parking space in company garage...

  Console.WriteLine("{0} was promoted!", emp.Name);
}
```

因为此方法接受一个 `Employee` 类型的参数，你可以有效地将任何从 `Employee` 类派生的对象直接传递给此方法，鉴于“是一个”关系。

```
static void CastingExamples()
{
  // A Manager "is-a" System.Object, so we can
  // store a Manager reference in an object variable just fine.
  object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);

  // A Manager "is-an" Employee too.
  Employee moonUnit = new Manager("MoonUnit Zappa", 2, 3001, 20000, "101-11-1321", 1);
  GivePromotion(moonUnit);

  // A PTSalesPerson "is-a" SalesPerson.
  SalesPerson jill = new PTSalesPerson("Jill", 834, 3002, 100000, "111-12-1119", 90);
  GivePromotion(jill);
}
```

由于从基类类型（`Employee`）到派生类型的隐式转换，上述代码可以编译。但是，如果你还想解雇 Frank Zappa（当前存储在一个通用的 `System.Object` 引用中）呢？如果你将 `frank` 对象直接传递给此方法，你会发现一个编译器错误，如下所示：

```
object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
// Error!
GivePromotion(frank);
```

问题在于你试图传递一个未声明为 `Employee` 而是更通用的 `System.Object` 的变量。鉴于 `object` 在继承链中比 `Employee` 更高，编译器不允许隐式转换，以保持代码尽可能类型安全。

即使你可以推断出 `object` 引用在内存中指向一个与 `Employee` 兼容的类，编译器也无法做到，因为这在运行时之前是未知的。你可以通过执行*显式转换*来满足编译器。这是转换的第二条法则：在这种情况下，你可以使用 C# 转换运算符显式向下转换。执行显式转换时要遵循的基本模板如下所示：

```
(ClassIWantToCastTo)referenceIHave
```

因此，要将 `object` 变量传递给 `GivePromotion()` 方法，你可以编写以下代码：

```
// OK!
GivePromotion((Manager)frank);
```

### C# `as` 关键字

请注意，显式转换是在*运行时*评估的，而不是编译时。为了论证，假设你的 `Employees` 项目有一个本章前面创建的 `Hexagon` 类的副本。为简单起见，你可以将以下类添加到当前项目中：

```
class Hexagon
{
  public void Draw() { Console.WriteLine("Drawing a hexagon!"); }
}
```

尽管将员工对象转换为形状对象完全没有意义，但像下面这样的代码可以无错误地编译：

```
// Ack! You can't cast frank to a Hexagon, but this compiles fine!
object frank = new Manager();
Hexagon hex = (Hexagon)frank;
```



