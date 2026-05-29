# 理解继承与多态

第 5 章探讨了面向对象编程的第一大支柱：封装。当时，你学习了如何构建一个单一的、定义良好的类类型，其中包含构造函数和各种成员（字段、属性、方法、常量和只读字段）。本章将重点介绍面向对象编程的另外两大支柱：继承和多态。

首先，你将学习如何使用`继承`来构建一系列相关的类。正如你将看到的，这种代码复用形式允许你在父类中定义通用功能，这些功能可以由子类利用，也可能被子类修改。在此过程中，你将学习如何使用虚成员和抽象成员在类层次结构中建立`多态接口`，以及显式强制转换的作用。

本章最后将探讨 .NET 基类库中终极父类`System.Object`的作用。

## 继承的基本机制

回顾第 5 章，继承是面向对象编程的一个方面，它促进了代码复用。具体来说，代码复用有两种形式：继承（“is-a”关系）和包含/委托模型（“has-a”关系）。让我们从研究“is-a”关系的经典继承模型开始本章。

当你在类之间建立“is-a”关系时，你就是在构建两个或多个类类型之间的依赖关系。经典继承的基本思想是，可以使用现有类作为起点来创建新类。从一个简单的例子开始，创建一个名为`BasicInheritance`的控制台应用程序项目。现在假设你设计了一个名为`Car`的类，它对汽车的一些基本细节进行了建模。

```
// 一个简单的基类。
class Car
{
    public readonly int MaxSpeed;
    private int _currSpeed;
    public Car(int max)
    {
        MaxSpeed = max;
    }
    public Car()
    {
        MaxSpeed = 55;
    }
    public int Speed
    {
        get { return _currSpeed; }
        set
        {
            _currSpeed = value;
            if (_currSpeed > MaxSpeed)
            {
                _currSpeed = MaxSpeed;
            }
        }
    }
}
```

请注意，`Car`类使用封装服务，通过一个名为`Speed`的公共属性来控制对私有字段`_currSpeed`的访问。此时，你可以像下面这样使用你的`Car`类型：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 基本继承 *****\n");
    // 创建一个 Car 对象，设置最大速度和当前速度。
    Car myCar = new Car(80) {Speed = 50};
    // 打印当前速度。
    Console.WriteLine("我的车当前速度为 {0} 英里/小时", myCar.Speed);
    Console.ReadLine();
}
```

### 指定现有类的父类

现在假设你想构建一个名为`MiniVan`的新类。像基本的`Car`一样，你希望定义`MiniVan`类来支持最大速度、当前速度的数据，以及一个名为`Speed`的属性，以允许对象使用者修改对象的状态。显然，`Car`和`MiniVan`类是相关的；事实上，可以说`MiniVan`“`是一种`”`Car`类型。“is-a”关系（正式名称为`经典继承`）允许你构建新的类定义，以扩展现有类的功能。

作为新类基础的现有类称为`基类`、`超类`或`父类`。基类的作用是为扩展它的类定义所有通用的数据和成员。扩展类正式称为`派生类`或`子类`。在 C# 中，你可以在类定义中使用冒号运算符来建立类之间的“is-a”关系。假设你编写了以下新的`MiniVan`类：

```
// MiniVan "是一种" Car。
class MiniVan : Car
{
}
```

目前，这个新类根本没有定义任何成员。那么，通过从`Car`基类扩展你的`MiniVan`，你获得了什么？简单来说，`MiniVan`对象现在可以访问父类中定义的每个公共成员。

注意

尽管构造函数通常被定义为公共的，但派生类永远不会继承父类的构造函数。构造函数仅用于构造它们在其中定义的类，尽管派生类可以通过构造函数链式调用来调用它们。这一点稍后会介绍。

鉴于这两个类类型之间的关系，你现在可以像下面这样使用`MiniVan`类：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 基本继承 *****\n");
    ...
    // 现在创建一个 MiniVan 对象。
    MiniVan myVan = new MiniVan {Speed = 10};
    Console.WriteLine("我的货车当前速度为 {0} 英里/小时", myVan.Speed);
    Console.ReadLine();
}
```

再次注意，尽管你没有向`MiniVan`类添加任何成员，但你可以直接访问父类的公共`Speed`属性，从而实现了代码复用。这比创建一个与`Car`具有相同成员（例如`Speed`属性）的`MiniVan`类要好得多。如果你在这两个类之间重复代码，那么你将需要维护两套代码，这无疑是在浪费你的时间。

永远记住，继承保留了封装性；因此，以下代码会导致编译器错误，因为私有成员永远不能通过对象引用访问：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 基本继承 *****\n");
    ...
    // 创建一个 MiniVan 对象。
    MiniVan myVan = new MiniVan();
    myVan.Speed = 10;
    Console.WriteLine("我的货车当前速度为 {0} 英里/小时",
        myVan.Speed);
    // 错误！无法访问私有成员！
    myVan._currSpeed = 55;
    Console.ReadLine();
}
```

与此相关的是，即使`MiniVan`定义了自己的成员集，它仍然无法访问`Car`基类的任何私有成员。请记住，私有成员`只能`由定义它的类访问。例如，`MiniVan`中的以下方法会导致编译器错误：

```
// MiniVan 派生自 Car。
class MiniVan : Car
{
    public void TestMethod()
    {
        // 好的！可以在派生类型中访问父类的公共成员
        Speed = 10;
        // 错误！无法在派生类型中访问父类的私有成员
        _currSpeed = 10;
    }
}
```

### 关于多重基类

谈到基类，务必记住 C# 要求一个给定的类只能有`一个`直接基类。无法创建一个直接继承自两个或更多基类的类类型（这种非托管 C++ 支持的技术被称为`多重继承`，简称`MI`）。如果你尝试创建一个指定两个直接父类的类，如下代码所示，将会收到编译器错误：

```
// 非法！C# 不允许
// 类进行多重继承！
class WontWork
    : BaseClassOne, BaseClassTwo
{}
```

正如你将在第 8 章中看到的，.NET Core 平台允许一个给定的类或结构实现任意数量的独立接口。通过这种方式，C# 类型可以展现多种行为，同时避免多重继承带来的复杂性。与此相关的是，虽然一个类只能有一个直接基类，但一个接口允许直接派生自多个接口。利用这种技术，你可以构建复杂的接口层次结构来模拟复杂的行为（同样，请参见第 8 章）。

### `sealed` 关键字

C# 提供了另一个关键字`sealed`，用于阻止继承的发生。当你将一个类标记为`sealed`时，编译器将不允许你从此类型派生。例如，假设你已决定进一步扩展`MiniVan`类没有意义。

```
// MiniVan 类不能被扩展！
sealed class MiniVan : Car
{
}
```

如果你（或你的队友）尝试从此类派生，将会收到一个编译时错误。

```
// 错误！无法扩展
// 标记为 sealed 关键字的类！
class DeluxeMiniVan
    : MiniVan
{}
```

大多数情况下，当你设计一个工具类时，密封类是最合理的。例如，`System`命名空间定义了许多密封类，比如`String`类。因此，就像`MiniVan`一样，如果你尝试构建一个扩展`System.String`的新类，将会收到编译时错误。

```
// 另一个错误！无法扩展
// 标记为 sealed 的类！
class MyString
    : String
{}
```

注意

在第 4 章中，你了解到 C# 结构总是隐式密封的（参见表 4-3）。因此，你永远不能从一个结构派生另一个结构，从一个类派生结构，或从一个结构派生类。结构只能用于建模独立的、原子的、用户自定义的数据类型。如果你想利用 is-a 关系，必须使用类。

正如你所料，关于继承还有许多细节，你将在本章剩余部分逐渐了解。现在，只需记住冒号运算符允许你建立基类/派生类关系，而`sealed`关键字则阻止后续的继承发生。

## 重温 Visual Studio 类图

在第 2 章中，我简要提到 Visual Studio 允许你在设计时以可视化方式建立基类/派生类关系。要利用 IDE 的这一特性，第一步是在当前项目中包含一个新的类图文件。为此，请访问“项目”➤“添加新项”菜单选项，并单击“类图”图标（在图 6-1 中，我将文件从 `ClassDiagram1.cd` 重命名为 `Cars.cd`）。

![../images/340876_9_En_6_Chapter/340876_9_En_6_Fig1_HTML.jpg](img/340876_9_En_6_Fig1_HTML.jpg)

图 6-1. 插入新的类图

单击“添加”按钮后，你将看到一个空的设计器界面。要向类设计器添加类型，只需将每个文件从“解决方案资源管理器”窗口拖放到界面上。另外请记住，如果你从可视化设计器中删除一个项目（只需选中它并按 Delete 键），这不会破坏相关的源代码，而只是将该项目从设计器界面中移除。图 6-2 显示了当前的类层次结构。

![../images/340876_9_En_6_Chapter/340876_9_En_6_Fig2_HTML.jpg](img/340876_9_En_6_Fig2_HTML.jpg)

图 6-2. Visual Studio 的可视化设计器

除了简单显示当前应用程序中类型的关系之外，回顾第 2 章，你还可以使用“类设计器工具箱”和“类详细信息”窗口创建新类型并填充其成员。

如果你希望在本书剩余部分使用这些可视化工具，请随意使用。但是，请务必确保分析生成的代码，以便扎实理解这些工具为你做了什么。

## 面向对象编程的第二大支柱：继承的细节

现在你已经了解了继承的基本语法，让我们创建一个更复杂的示例，并深入了解构建类层次结构的众多细节。为此，你将重用你在第 5 章中设计的 `Employee` 类。首先，创建一个名为 `Employees` 的新 C# 控制台应用程序项目。

接下来，激活“项目”➤“添加现有项”菜单选项，导航到你在第 5 章的 `EmployeeApp` 示例中创建的 `Employee.cs` 和 `Employee.Core.cs` 文件所在位置。通过 Ctrl+单击选中这两个文件，然后点击“添加”按钮。Visual Studio 会将每个文件复制到当前项目中（由于是完整副本，你无需担心修改第 5 章项目中的原始工作）。

在开始构建派生类之前，你需要处理两个细节。由于原始的 `Employee` 类是在名为 `EmployeeApp` 的项目中创建的，因此该类被包装在了一个同名的 .NET Core 命名空间中。第 16 章将详细讲解命名空间；但为了简单起见，请将当前命名空间（在两个文件中）重命名为 `Employees`，以匹配你的新项目名称。

```
// 确保在两个 C# 文件中都更改命名空间名称！
namespace Employees
{
partial class Employee
{...}
}
```

第二个细节是移除第 5 章示例中 `Employee` 类不同迭代版本里的所有注释代码。

注意

作为完整性检查，请按 Ctrl+F5 编译并运行你的新项目。此时程序不会执行任何操作；但这可以确保你没有编译错误。

你的目标是创建一个类族，用于模拟公司中不同类型的员工。假设你想利用 `Employee` 类的功能来创建两个新类（`SalesPerson` 和 `Manager`）。新的 `SalesPerson` 类“是一个” `Employee`（`Manager` 也是如此）。请记住，在经典继承模型下，基类（如 `Employee`）用于定义所有子类共有的通用特征。子类（如 `SalesPerson` 和 `Manager`）在扩展这些通用功能的同时，添加更具体的功能。

对于本例，你将假设 `Manager` 类通过记录股票期权数量来扩展 `Employee`，而 `SalesPerson` 类则维护已完成的销售数量。插入一个新的类文件（`Manager.cs`），使用以下自动属性定义 `Manager` 类：

```
// 管理者需要知道他们的股票期权数量。
class Manager : Employee
{
public int StockOptions { get; set; }
}
```

接下来，添加另一个新的类文件（`SalesPerson.cs`），使用一个合适的自动属性定义 `SalesPerson` 类。

```
// 销售人员需要知道他们的销售数量。
class SalesPerson : Employee
{
public int SalesNumber { get; set; }
}
```

注意

如果你在第 5 章修改 `Employee` 类时移除了默认构造函数，请确保将其重新添加到类中。

现在你已经建立了“是一个”关系，`SalesPerson` 和 `Manager` 自动继承了 `Employee` 基类的所有公共成员。为了说明这一点，请按如下方式更新你的 `Main()` 方法：

```
// 创建子类对象并访问基类功能。
static void Main(string[] args)
{
Console.WriteLine("***** 员工类层次结构 *****\n");
SalesPerson fred = new SalesPerson
{
Age = 31, Name = "Fred", SalesNumber = 50
};
Console.ReadLine();
}
```

### 使用 `base` 关键字控制基类创建

目前，`SalesPerson` 和 `Manager` 只能使用“免费的”默认构造函数创建（参见第 5 章）。考虑到这一点，假设你为 `Manager` 类型添加了一个新的七参数构造函数，其调用方式如下：

```
static void Main(string[] args)
{
...
// 假设 Manager 有一个匹配此签名的构造函数：
// (string fullName, int age, int empId,
// float currPay, string ssn, int numbOfOpts)
Manager chucky = new Manager("Chucky", 50, 92, 100000, "333-23-2322", 9000);
Console.ReadLine();
}
```

如果你查看参数列表，可以清楚地看到这些参数中的大部分应该存储在由 `Employee` 基类定义的成员变量中。为此，你可以在 `Manager` 类上按如下方式实现这个自定义构造函数：

```
public Manager(string fullName, int age, int empId,
float currPay, string ssn, int numbOfOpts)
{
// 此属性由 Manager 类定义。
StockOptions = numbOfOpts;
// 使用父类的继承属性分配传入参数。
Id = empId;
Age = age;
Name = fullName;
Pay = currPay;
PayType = EmployeePayTypeEnum.Salaried;
// 哎呀！如果 SSN 属性是只读的，这将是编译错误！
SocialSecurityNumber = ssn;
}
```

这种方法第一个问题是，如果你将任何属性定义为只读（例如 `SocialSecurityNumber` 属性），你将无法将传入的 `string` 参数赋值给该字段，如该自定义构造函数的最后一条代码语句所示。

第二个问题是，你间接创建了一个相当低效的构造函数，因为在 C# 中，除非你另有指定，否则基类的默认构造函数会在派生构造函数逻辑执行之前自动调用。在此之后，当前实现会访问 `Employee` 基类的多个公共属性来建立其状态。因此，在创建 `Manager` 对象的过程中，你实际上进行了八次调用（六次继承属性访问和两次构造函数调用）！

为了优化派生类的创建，你最好将子类构造函数实现为显式调用合适的自定义基类构造函数，而不是默认构造函数。这样，你可以减少对继承初始化成员的调用次数（从而节省处理时间）。首先，确保你的 `Employee` 父类具有以下六参数构造函数：

```
// 添加到 Employee 基类。
public Employee(string name, int age, int id, float pay, string empSsn, EmployeePayTypeEnum payType)
{
Name = name;
Id = id;
Age = age;
Pay = pay;
SocialSecurityNumber = empSsn;
PayType = payType;
}
```

现在，让我们使用 `base` 关键字改造 `Manager` 类型的自定义构造函数，以调用此构造函数。

### 构造函数调用与继承

```csharp
public Manager(string fullName, int age, int empId,
float currPay, string ssn, int numbOfOpts)
: base(fullName, age, empId, currPay, ssn,
EmployeePayTypeEnum.Salaried)
{
// 此属性由 Manager 类定义。
StockOptions = numbOfOpts;
}
```

在这里，`base`关键字挂在构造函数签名之后（很像第 5 章讨论的使用`this`关键字在单个类上链接构造函数的语法），这始终表示派生构造函数正在将数据传递给直接父构造函数。在这种情况下，你显式调用了由`Employee`定义的六参数构造函数，从而在创建子类时节省了不必要的调用。此外，你为`Manager`类添加了一个特定行为，即支付类型始终设置为`Salaried`。自定义的`SalesPerson`构造函数看起来几乎相同，只是支付类型设置为`Commission`。

```csharp
// 作为一般规则，所有子类都应显式调用适当的基类构造函数。
public SalesPerson(string fullName, int age, int empId,
float currPay, string ssn, int numbOfSales)
: base(fullName, age, empId, currPay, ssn,
EmployeePayTypeEnum.Commission)
{
// 这属于我们自己的部分！
SalesNumber = numbOfSales;
}
```

> **注意**
> 当子类想要访问父类定义的公共或受保护成员时，可以使用 `base` 关键字。该关键字的使用不仅限于构造函数逻辑。在本章后续讨论多态性时，你将看到以这种方式使用 `base` 的示例。

最后，请记住，一旦向类定义中添加了自定义构造函数，默认构造函数就会被静默移除。因此，请务必为 `SalesPerson` 和 `Manager` 类型重新定义默认构造函数。示例如下：

```csharp
// 重新添加默认构造函数
// 同样在 Manager 类中也要添加。
public SalesPerson() {}
```

### 家族秘密：`protected` 关键字

如你所知，公共成员可以从任何地方直接访问，而私有成员只能由定义它们的类访问。回顾第 5 章，C# 借鉴了许多其他现代面向对象语言的做法，提供了一个额外的关键字来定义成员的可访问性：`protected`。

当基类定义了受保护的数据或受保护成员时，它就建立了一组可由任何后代直接访问的项。如果你希望允许 `SalesPerson` 和 `Manager` 子类直接访问 `Employee` 定义的数据字段，可以按如下方式更新原始的 `Employee` 类定义：

```csharp
// 受保护的状态数据。
partial class Employee
{
// 派生类现在可以直接访问这些信息。
protected string EmpName;
protected int EmpId;
protected float CurrPay;
protected int EmpAge;
protected string EmpSsn;
protected EmployeePayTypeEnum EmpPayType;...
}
```

> **注意**
> 惯例是受保护成员采用帕斯卡命名法（`EmpName`），而不是下划线驼峰命名法（`_empName`）。这不是语言的要求，而是一种常见的代码风格。如果你决定像我在这里所做的那样更新名称，请确保将 `_payType` 重命名为 `EmpPayType`，因为 `PayType` 是公共属性的名称。

在基类中定义受保护成员的好处是，派生类型不再需要通过公共方法或属性间接访问数据。当然，可能的缺点是，当派生类型可以直接访问其父类的内部数据时，可能会意外绕过公共属性中现有的业务规则。当你定义受保护成员时，你就在父类和子类之间建立了一定程度的信任，因为编译器不会捕获任何违反类型业务规则的行为。

最后，需要理解的是，对于对象用户而言，受保护数据被视为私有数据（因为用户“处于家族之外”）。因此，以下代码是非法的：

```csharp
static void Main(string[] args)
{
// 错误！无法从客户端代码访问受保护数据。
Employee emp = new Employee();
emp.empName = "Fred";
}
```

> **注意**
> 尽管 `protected` 字段数据可能会破坏封装性，但定义 `protected` 方法是相当安全（且有用）的。在构建类层次结构时，通常会定义一组仅供派生类型使用、不供外部世界使用的方法。

### 添加 `sealed` 类

回顾一下，*密封*类不能被其他类扩展。如前所述，这种技术最常用于设计工具类。然而，在构建类层次结构时，你可能会发现继承链中的某个分支应该被“封顶”，因为进一步扩展该分支没有意义。例如，假设你向程序中添加了另一个类（`PtSalesPerson`），它扩展了现有的 `SalesPerson` 类型。图 6-3 显示了当前的更新。

![../images/340876_9_En_6_Chapter/340876_9_En_6_Fig3_HTML.jpg](img/340876_9_En_6_Fig3_HTML.jpg)

**图 6-3.** `PtSalesPerson` 类

`PtSalesPerson` 类当然代表兼职销售人员。为了便于讨论，假设你想确保没有其他开发者能够从 `PTSalesPerson` 派生子类。（毕竟，还有比“兼职”更兼职的吗？）同样，要防止其他人扩展类，请使用 `sealed` 关键字。

```csharp
sealed class PtSalesPerson : SalesPerson
{
public PtSalesPerson(string fullName, int age, int empId,
float currPay, string ssn, int numbOfSales)
: base(fullName, age, empId, currPay, ssn, numbOfSales)
{
}
// 假设此处还有其他成员...
}
```

### 编程实现包含/委托

回顾一下，代码复用有两种形式。你刚刚探讨了经典的“is-a”（是一个）关系。在探讨面向对象编程的第三大支柱（多态性）之前，让我们先来看看“has-a”（有一个）关系（也称为*包含/委托模型*或*聚合*）。假设你创建了一个新类，用于模拟员工福利包，如下所示：

```csharp
// 这个新类型将作为一个被包含的类。
class BenefitPackage
{
// 假设我们还有其他成员，代表牙科/健康福利等。
public double ComputePayDeduction()
{
return 125.0;
}
}
```

显然，在 `BenefitPackage` 类和员工类型之间建立“is-a”关系会相当奇怪。（`Employee` “is-a” `BenefitPackage`？我不这么认为。）然而，很明显，两者之间可以建立某种关系。简而言之，你想表达每个员工“has-a” `BenefitPackage` 这一概念。为此，你可以按如下方式更新 `Employee` 类定义：

```csharp
// 员工现在拥有福利。
partial class Employee
{
// 包含一个 BenefitPackage 对象。
protected BenefitPackage empBenefits = new BenefitPackage();
...
}
```

至此，你已经成功包含了另一个对象。然而，向外部世界公开被包含对象的功能需要委托。*委托*简单来说就是向包含类添加公共成员，这些成员使用被包含对象的功能。

例如，你可以更新 `Employee` 类，通过自定义属性公开被包含的 `empBenefits` 对象，并通过一个名为 `GetBenefitCost()` 的新方法在内部使用其功能。

```csharp
partial class Employee
{
// 包含一个 BenefitPackage 对象。
protected BenefitPackage EmpBenefits = new BenefitPackage();
// 公开对象的某些福利行为。
public double GetBenefitCost()
=> EmpBenefits.ComputePayDeduction();
// 通过自定义属性公开对象。
public BenefitPackage Benefits
{
get { return EmpBenefits; }
set { EmpBenefits = value; }
}
...
}
```

在以下更新的 `Main()` 方法中，请注意如何与 `Employee` 类型定义的内部 `BenefitsPackage` 类型进行交互：

```markdown
# 理解嵌套类型定义

第 5 章简要提到了嵌套类型的概念，这是对刚刚探讨的“包含”关系的一种变体。在 C#（以及其他 .NET 语言）中，可以在类或结构体的作用域内直接定义类型（`enum`、`class`、`interface`、`struct` 或 `delegate`）。完成此操作后，嵌套（或“内部”）类型被视为嵌套（或“外部”）类的一个成员，并且在运行时看来，可以像任何其他成员（字段、属性、方法和事件）一样对其进行操作。嵌套类型的语法相当直接。

```csharp
public class OuterClass
{
    // 公共嵌套类型可以被任何人使用。
    public class PublicInnerClass {}

    // 私有嵌套类型只能由包含类的成员使用。
    private class PrivateInnerClass {}
}
```

尽管语法相当清晰，但理解为什么要这样做可能并不显而易见。要掌握这一技术，请思考嵌套类型的以下特性：

- 嵌套类型允许你完全控制内部类型的访问级别，因为它们可以被声明为私有的（回想一下，非嵌套类不能使用 `private` 关键字声明）。
- 由于嵌套类型是包含类的一个成员，它可以访问包含类的私有成员。
- 通常，嵌套类型仅作为外部类的辅助工具而有用，并不打算供外部世界使用。

当一个类型嵌套了另一个类类型时，它可以创建该类型的成员变量，就像对待任何数据点一样。但是，如果你想从包含类型的外部使用嵌套类型，则必须通过嵌套类型的作用域来限定它。请考虑以下代码：

```csharp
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

要在员工示例中使用这一概念，假设现在你将 `BenefitPackage` 直接嵌套在 `Employee` 类类型中。

```csharp
partial class Employee
{
    public class BenefitPackage
    {
        // 假设我们还有其他成员代表牙科/健康福利等。
        public double ComputePayDeduction()
        {
            return 125.0;
        }
    }
    ...
}
```

嵌套过程可以根据需要达到任意“深度”。例如，假设你想创建一个名为 `BenefitPackageLevel` 的枚举，用于记录员工可能选择的各种福利级别。为了在编程上强制 `Employee`、`BenefitPackage` 和 `BenefitPackageLevel` 之间的紧密联系，你可以如下嵌套该枚举：

```csharp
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

由于嵌套关系，请注意你如何使用这个枚举：

```csharp
static void Main(string[] args)
{
    ...
    // 定义我的福利级别。
    Employee.BenefitPackage.BenefitPackageLevel myBenefitLevel =
        Employee.BenefitPackage.BenefitPackageLevel.Platinum;
    Console.ReadLine();
}
```

太棒了！至此，你已经接触了许多关键字（和概念），这些关键字允许你通过经典继承、包含和嵌套类型来构建相关类型的层次结构。如果细节现在还不完全清晰，别担心。在本书的剩余部分，你还会构建许多其他的层次结构。接下来，让我们探讨 OOP 的最后一个支柱：多态。

# OOP 的第三个支柱：C# 的多态支持

回想一下，`Employee` 基类定义了一个名为 `GiveBonus()` 的方法，该方法最初实现如下（在更新为使用属性模式之前）：

```csharp
public partial class Employee
{
    public void GiveBonus(float amount) => _currPay += amount;
    ...
}
```

由于该方法已使用 `public` 关键字定义，你现在可以向销售人员和经理（以及兼职销售人员）发放奖金。

```csharp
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

当前设计的问题在于，公开继承的 `GiveBonus()` 方法对所有子类的操作完全相同。理想情况下，销售人员或兼职销售人员的奖金应考虑其销售数量。也许经理除了获得货币加薪外，还应获得额外的股票期权。鉴于此，你突然面临一个有趣的问题：“相关类型如何对同一请求做出不同的响应？” 再次，很高兴你问到了！

## `virtual` 和 `override` 关键字

多态性为子类提供了一种方式，使其能够通过*方法重写*这一过程，来定义基类中某个方法自身的版本。为了改造你当前的设计，你需要理解 `virtual` 和 `override` 关键字的含义。如果基类想要定义一个*可能被*（但不必须）子类重写的方法，它必须使用 `virtual` 关键字标记该方法。

```csharp
partial class Employee
{
    // 此方法现在可以被派生类“重写”。
    public virtual void GiveBonus(float amount)
    {
        Pay += amount;
    }
    ...
}
```

> **注意**
> 使用 `virtual` 关键字标记的方法（毫不意外地）被称为*虚方法*。

当子类想要改变虚方法的实现细节时，它使用 `override` 关键字来实现。例如，`SalesPerson` 和 `Manager` 可以如下重写 `GiveBonus()`（假设 `PTSalesPerson` 不会重写 `GiveBonus()`，因此直接继承 `SalesPerson` 定义的版本）：
```

# C# 类继承与虚方法

```
class SalesPerson : Employee
{
...
// 销售人员的奖金受销售数量影响。
public override void GiveBonus(float amount)
{
int salesBonus = 0;
if (SalesNumber >= 0 && SalesNumber = 101 && SalesNumber <= 200)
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

请注意每个重写的方法如何自由地使用 `base` 关键字来利用默认行为。

通过这种方式，你无需完全重新实现 `GiveBonus()` 背后的逻辑，而是可以重用（并可能扩展）父类的默认行为。

同时假设 `Employee` 类当前的 `DisplayStats()` 方法已被声明为虚方法。

```
public virtual void DisplayStats()
{
Console.WriteLine("Name: {0}", Name);
Console.WriteLine("ID: {0}", ID);
Console.WriteLine("Age: {0}", Age);
Console.WriteLine("Pay: {0}", Pay);
Console.WriteLine("SSN: {0}", SocialSecurityNumber);
}
```

通过这样做，每个子类都可以重写此方法，以显示销售数量（针对销售人员）和当前股票期权（针对经理）。例如，考虑 `Manager` 版本的 `DisplayStats()` 方法（`SalesPerson` 类会以类似方式实现 `DisplayStats()` 来显示销售数量）。

```
public override void DisplayStats()
{
base.DisplayStats();
Console.WriteLine("Number of Stock Options: {0}", StockOptions);
}
```

现在，每个子类都可以自行解释这些虚方法的意义，每个对象实例的行为都更像一个独立的实体。

```
static void Main(string[] args)
{
Console.WriteLine("***** The Employee Class Hierarchy *****\n");
// 一个更好的奖金系统！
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

### 使用 Visual Studio IDE 重写虚成员

你可能已经注意到，在重写成员时，你必须记住每个参数的类型——更不用说方法名和参数传递约定（`ref`、`out` 和 `params`）。Visual Studio 有一个有用的功能，可以在重写虚成员时使用。如果你在类类型的作用域内输入 `override` 关键字（然后按空格键），IntelliSense 将自动显示父类中定义的所有可重写成员的列表，不包括已经重写的方法。

当你选择一个成员并按 Enter 键时，IDE 会响应，自动为你填充方法存根。请注意，你还会收到一条调用父类虚成员版本的代码语句（如果不需要，你可以自由删除此行）。例如，如果你在重写 `DisplayStats()` 方法时使用了此技术，你可能会发现以下自动生成的代码：

```
public override void DisplayStats()
{
base.DisplayStats();
}
```

### 密封虚成员

回顾一下，`sealed` 关键字可以应用于类类型，以防止其他类型通过继承扩展其行为。你可能还记得，你密封了 `PtSalesPerson`，因为你认为其他开发者进一步扩展此继承链没有意义。

与此相关，有时你可能不想密封整个类，而只是希望防止派生类型重写特定的虚方法。例如，假设你不希望兼职销售人员获得定制的奖金。为了防止 `PTSalesPerson` 类重写虚方法 `GiveBonus()`，你可以在 `SalesPerson` 类中有效地密封此方法，如下所示：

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

在这里，`SalesPerson` 确实重写了 `Employee` 类中定义的虚方法 `GiveBonus()`；但是，它明确地将其标记为 sealed。因此，如果你尝试在 `PtSalesPerson` 类中重写此方法，你将收到编译时错误，如下代码所示：

```
sealed class PTSalesPerson : SalesPerson
{
...
// 编译器错误！无法在 PTSalesPerson 类中重写此方法，
// 因为它已被密封。
public override void GiveBonus(float amount)
{
}
}
```

### 理解抽象类

目前，`Employee` 基类被设计为为其派生类提供各种数据成员，以及提供两个可能被派生类重写的虚方法（`GiveBonus()` 和 `DisplayStats()`）。虽然这看起来不错，但当前设计有一个相当奇怪的副作用：你可以直接创建 `Employee` 基类的实例。

```
// 这到底意味着什么？
Employee X = new Employee();
```

在这个例子中，`Employee` 基类的唯一真正目的是为所有子类定义公共成员。很可能，你并不希望任何人直接创建这个类的实例，原因是 `Employee` 类型本身的概念过于泛化。例如，如果我走到你面前说“我是一名员工！”，我敢打赌你的第一个问题会是“你是哪种*类型的*员工？” “你是顾问、培训师、行政助理、文字编辑，还是白宫助理？”

鉴于许多基类往往是相当模糊的实体，对于这个例子来说，一个更好的设计是阻止在代码中直接创建新的 `Employee` 对象的能力。在 C# 中，你可以通过在类定义中使用 `abstract` 关键字来以编程方式强制执行这一点，从而创建一个*抽象基类*。

```
// 将 Employee 类更新为抽象类
// 以防止直接实例化。
abstract partial class Employee
{
...
}
```

这样一来，如果你现在尝试创建 `Employee` 类的实例，就会收到一个编译时错误。

```
// 错误！无法创建抽象类的实例！
Employee X = new Employee();
```

乍一看，定义一个不能直接创建实例的类可能看起来很奇怪。然而，请记住，基类（无论是否抽象）都是有用的，因为它们包含了派生类型的所有公共数据和功能。使用这种抽象形式，你能够建模出“员工”这个“概念”是完全有效的；它只是一个非具体的实体。同时也要理解，虽然你不能*直接*创建抽象类的实例，但在创建派生类时，它仍然会在内存中被组装。因此，抽象类定义任意数量的构造函数是完全合理的（也很常见），这些构造函数会在派生类被分配时*间接*调用。

至此，你已经构建了一个相当有趣的员工层次结构。在本章后面检查 C# 强制转换规则时，你将为此应用程序添加更多功能。在此之前，图 6-4 说明了当前设计的要点。

![../images/340876_9_En_6_Chapter/340876_9_En_6_Fig4_HTML.jpg](img/340876_9_En_6_Fig4_HTML.jpg)

图 6-4. 员工层次结构

# 理解多态接口

当一个类被定义为抽象基类（通过 `abstract` 关键字）时，它可以定义任意数量的*抽象成员*。当你想要定义一个*不*提供默认实现但*必须*由每个派生类处理的成员时，可以使用抽象成员。通过这样做，你在每个后代上强制实施了一个*多态接口*，让它们负责处理为你的抽象方法提供细节的任务。

简而言之，抽象基类的多态接口仅指其虚方法和抽象方法的集合。这比初看起来要有趣得多，因为 OOP 的这一特性允许你构建易于扩展和灵活的软件应用程序。为了说明这一点，你将在第 5 章 OOP 支柱概述中简要检查的形状层次结构的基础上进行实现（并稍作修改）。首先，创建一个名为 `Shapes` 的新 C# 控制台应用程序项目。

在图 6-5 中，请注意 `Hexagon` 和 `Circle` 类型都扩展了 `Shape` 基类。像任何基类一样，`Shape` 定义了许多对所有后代通用的成员（在本例中是一个 `PetName` 属性和 `Draw()` 方法）。

![../images/340876_9_En_6_Chapter/340876_9_En_6_Fig5_HTML.jpg](img/340876_9_En_6_Fig5_HTML.jpg)

图 6-5. 形状层次结构

与员工层次结构非常相似，你应该能够判断出你不希望允许对象用户直接创建 `Shape` 的实例，因为它是一个过于抽象的概念。同样，为了防止直接创建 `Shape` 类型，你可以将其定义为抽象类。此外，鉴于你希望派生类型对 `Draw()` 方法做出独特的响应，让我们将其标记为 `virtual` 并定义一个默认实现。请注意，构造函数被标记为 `protected`，因此只能从派生类调用。

```csharp
// 层次结构的抽象基类。
abstract class Shape
{
    protected Shape(string name = "NoName")
    { PetName = name; }
    public string PetName { get; set; }
    // 一个虚方法。
    public virtual void Draw()
    {
        Console.WriteLine("Inside Shape.Draw()");
    }
}
```

请注意，虚方法 `Draw()` 提供了一个默认实现，它只是打印一条消息，告诉你正在 `Shape` 基类中调用 `Draw()` 方法。现在回想一下，当一个方法被标记为 `virtual` 关键字时，该方法提供了一个所有派生类型自动继承的默认实现。如果子类选择这样做，它*可以*重写该方法，但*不必*这样做。鉴于此，请考虑以下 `Circle` 和 `Hexagon` 类型的实现：

```csharp
// Circle 没有重写 Draw()。
class Circle : Shape
{
    public Circle() {}
    public Circle(string name) : base(name){}
}
// Hexagon 重写了 Draw()。
class Hexagon : Shape
{
    public Hexagon() {}
    public Hexagon(string name) : base(name){}
    public override void Draw()
    {
        Console.WriteLine("Drawing {0} the Hexagon", PetName);
    }
}
```

当你再次记住子类*从不要求*重写虚方法时（如 `Circle` 的情况），抽象方法的有用性就变得一目了然了。因此，如果你创建 `Hexagon` 和 `Circle` 类型的实例，你会发现 `Hexagon` 知道如何正确地“绘制”自身，或者至少向控制台打印一条适当的消息。然而，`Circle` 则有点困惑。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Polymorphism *****\n");
    Hexagon hex = new Hexagon("Beth");
    hex.Draw();
    Circle cir = new Circle("Cindy");
    // 调用基类实现！
    cir.Draw();
    Console.ReadLine();
}
```

现在考虑前面 `Main()` 方法的以下输出：

```
***** Fun with Polymorphism *****
Drawing Beth the Hexagon
Inside Shape.Draw()
```

## 抽象方法与多态

显然，这对于当前层次结构来说并非明智的设计。为了强制每个子类重写 `Draw()` 方法，你可以将 `Draw()` 定义为 `Shape` 类的抽象方法，这意味着你不提供任何默认实现。在 C# 中，要标记一个方法为抽象方法，需要使用 `abstract` 关键字。请注意，抽象成员不提供任何实现。

```csharp
abstract class Shape
{
    // Force all child classes to define how to be rendered.
    public abstract void Draw();
    ...
}
```

**注意**

抽象方法只能定义在抽象类中。如果你试图在其他地方定义，编译器将报错。

标记为 `abstract` 的方法纯粹是协议。它们仅定义名称、返回类型（如果有）和参数集（如果需要）。在这里，抽象的 `Shape` 类告知派生类型：“我有一个名为 `Draw()` 的方法，它不接受参数且不返回任何值。如果你从我这个类派生，你需要自己实现细节。”

因此，你现在必须在 `Circle` 类中重写 `Draw()` 方法。如果你不这样做，`Circle` 也将被视为不可实例化的抽象类型，并且必须用 `abstract` 关键字标记（在这个例子中显然没有用处）。以下是代码更新：

```csharp
// If we did not implement the abstract Draw() method, Circle would also be
// considered abstract, and would have to be marked abstract!
class Circle : Shape
{
    public Circle() {}
    public Circle(string name) : base(name) {}
    public override void Draw()
    {
        Console.WriteLine("Drawing {0} the Circle", PetName);
    }
}
```

简而言之，你现在可以假设任何从 `Shape` 派生的类确实拥有一个独特的 `Draw()` 方法版本。为了完整说明多态的概念，请考虑以下代码：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Polymorphism *****\n");
    // Make an array of Shape-compatible objects.
    Shape[] myShapes = {new Hexagon(), new Circle(), new Hexagon("Mick"),
        new Circle("Beth"), new Hexagon("Linda")};
    // Loop over each item and interact with the
    // polymorphic interface.
    foreach (Shape s in myShapes)
    {
        s.Draw();
    }
    Console.ReadLine();
}
```

以下是修改后的 `Main()` 方法的输出：

```
***** Fun with Polymorphism *****
Drawing NoName the Hexagon
Drawing NoName the Circle
Drawing Mick the Hexagon
Drawing Beth the Circle
Drawing Linda the Hexagon
```

这个 `Main()` 方法完美地展示了多态。虽然无法*直接*创建抽象基类（`Shape`）的实例，但你可以自由地将任何子类的引用存储在抽象基类变量中。因此，当你创建一个 `Shape` 数组时，该数组可以容纳任何从 `Shape` 基类派生的对象（如果你试图将不兼容 `Shape` 的对象放入数组，编译器会报错）。

由于 `myShapes` 数组中的所有项确实都派生自 `Shape`，你知道它们都支持相同的“多态接口”（或者更简单地说，它们都有一个 `Draw()` 方法）。当你遍历 `Shape` 引用的数组时，底层类型是在运行时确定的。此时，内存中会调用正确的 `Draw()` 方法版本。

这种技术也使得安全地扩展当前层次结构变得简单。例如，假设你从抽象的 `Shape` 基类派生了更多类（`Triangle`、`Square` 等）。由于多态接口的存在，`foreach` 循环中的代码完全不需要更改，因为编译器强制只有 `Shape` 兼容的类型才能放入 `myShapes` 数组中。

## 理解成员隐藏

# C# 中的成员隐藏与类转换规则

C# 提供了一种与方法重写逻辑上相反的功能，称为`隐藏`。正式地说，如果派生类定义了一个与基类中成员完全相同的成员，那么派生类就隐藏了父类的版本。在实际开发中，这种情况最可能发生在你（或你的团队）从并非自己创建的类进行子类化时（例如，当你购买第三方软件包时）。

为了说明，假设你从同事（或同学）那里收到一个名为`ThreeDCircle`的类，该类定义了一个名为`Draw()`且不带参数的方法。

```csharp
class ThreeDCircle
{
    public void Draw()
    {
        Console.WriteLine("Drawing a 3D Circle");
    }
}
```

你认为`ThreeDCircle`“是一个”`Circle`，因此你从现有的`Circle`类型派生。

```csharp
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
'ThreeDCircle.Draw()' hides inherited member 'Circle.Draw()'. To make the current member override that implementation, add the override keyword. Otherwise add the new keyword.
```

问题在于你有一个派生类（`ThreeDCircle`），它包含一个与继承方法完全相同的方法。要解决这个问题，你有几个选择。你可以简单地使用`override`关键字更新父类的`Draw()`版本（正如编译器所建议的）。通过这种方法，`ThreeDCircle`类型可以根据需要扩展父类的默认行为。然而，如果你无法访问定义基类的代码（同样，这在许多第三方库中很常见），你将无法将`Draw()`方法修改为虚成员，因为你无法访问代码文件！

作为替代方案，你可以向派生类型（本例中为`ThreeDCircle`）中引起问题的`Draw()`成员添加`new`关键字。这样做明确声明派生类型的实现是有意设计为忽略父类的版本（再次强调，在实际开发中，如果外部软件与当前软件发生冲突，这会很有帮助）。

```csharp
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

你也可以将`new`关键字应用于从基类继承的任何成员类型（字段、常量、静态成员或属性）。作为进一步的示例，假设`ThreeDCircle`想要隐藏继承的`PetName`属性。

```csharp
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

最后，请注意，仍然可以通过显式转换来触发基类对隐藏成员的实现，如下一节所述。以下代码展示了一个示例：

```csharp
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

## 理解基类/派生类转换规则

现在你已经能够构建相关的类类型家族，接下来需要学习类`转换操作`的规则。为此，让我们回到本章前面创建的 `Employee` 层级结构，并为 `Program` 类添加一些新方法（如果你在跟着操作，请在 Visual Studio 中打开 `Employees` 项目）。如本章后面所述，系统中的最终基类是 `System.Object`。因此，所有内容都“是一个” `Object`，并且可以这样对待。基于这一事实，将任何类型的实例存储在对象变量中都是合法的。

```csharp
static void CastingExamples()
{
    // Manager "是一个" System.Object，因此我们可以
    // 将 Manager 引用存储在对象变量中，完全没问题。
    object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
}
```

在 `Employees` 项目中，`Manager`、`SalesPerson` 和 `PtSalesPerson` 类型都继承自 `Employee`，因此你可以将这些对象中的任何一个存储在有效的基类引用中。因此，以下语句也是合法的：

```csharp
static void CastingExamples()
{
    // Manager "是一个" System.Object，因此我们可以
    // 将 Manager 引用存储在对象变量中，完全没问题。
    object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
    // Manager "也是一个" Employee。
    Employee moonUnit = new Manager("MoonUnit Zappa", 2, 3001, 20000, "101-11-1321", 1);
    // PtSalesPerson "是一个" SalesPerson。
    SalesPerson jill = new PtSalesPerson("Jill", 834, 3002, 100000, "111-12-1119", 90);
}
```

类类型之间转换的第一条法则是：当两个类通过“是一个”关系相关联时，将派生对象存储在基类引用中始终是安全的。从形式上讲，这被称为`隐式转换`，因为根据继承法则，“它就能正常工作”。这带来了一些强大的编程结构。例如，假设你在当前的 `Program` 类中定义了一个新方法。

```csharp
static void GivePromotion(Employee emp)
{
    // 加薪...
    // 在公司车库分配新的停车位...
    Console.WriteLine("{0} 获得了晋升！", emp.Name);
}
```

由于此方法接受一个 `Employee` 类型的参数，鉴于“是一个”关系，你可以有效地将任何 `Employee` 类的后代直接传递给此方法。

```csharp
static void CastingExamples()
{
    // Manager "是一个" System.Object，因此我们可以
    // 将 Manager 引用存储在对象变量中，完全没问题。
    object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
    // Manager "也是一个" Employee。
    Employee moonUnit = new Manager("MoonUnit Zappa", 2, 3001, 20000, "101-11-1321", 1);
    GivePromotion(moonUnit);
    // PTSalesPerson "是一个" SalesPerson。
    SalesPerson jill = new PtSalesPerson("Jill", 834, 3002, 100000, "111-12-1119", 90);
    GivePromotion(jill);
}
```

由于从基类类型（`Employee`）到派生类型的隐式转换，上述代码可以编译。但是，如果你还想晋升 Frank Zappa（当前存储在一个通用的 `System.Object` 引用中）呢？如果你将 `frank` 对象直接传递给此方法，你会发现一个编译器错误，如下所示：

```csharp
object frank = new Manager("Frank Zappa", 9, 3000, 40000, "111-11-1111", 5);
// 错误！
GivePromotion(frank);
```

问题在于你试图传递一个未声明为 `Employee` 而是更通用的 `System.Object` 的变量。由于 `object` 在继承链中的位置高于 `Employee`，编译器不允许进行隐式转换，这是为了尽可能保持代码的类型安全。

尽管你可以推断出 `object` 引用在内存中指向一个与 `Employee` 兼容的类，但编译器无法做到这一点，因为这要到运行时才能确定。你可以通过执行显式转换来满足编译器的要求。这是转换的第二条法则：在这种情况下，你可以使用 C# 的转换运算符进行显式向下转换。执行显式转换时要遵循的基本模板如下所示：

```
(ClassIWantToCastTo)referenceIHave
```

因此，要将对象变量传递给 `GivePromotion()` 方法，你可以编写以下代码：

```
// 没问题！
GivePromotion((Manager)frank);
```

### C# `as` 关键字

请注意，显式转换是在运行时（而非编译时）进行评估的。为了便于讨论，假设你的 `Employees` 项目包含本章前面创建的 `Hexagon` 类的副本。为简单起见，你可以将以下类添加到当前项目中：

```
class Hexagon
{
    public void Draw()
    {
        Console.WriteLine("正在绘制一个六边形！");
    }
}
```

尽管将员工对象转换为形状对象毫无意义，但像下面这样的代码却可以无错误地编译：

```
// 哎呀！你不能将 frank 转换为 Hexagon，但这却能编译通过！
object frank = new Manager();
Hexagon hex = (Hexagon)frank;
```

然而，你会收到一个运行时错误，或者更正式地说，一个运行时异常。第 7 章将详细讨论结构化异常处理；不过，目前值得指出的是，在执行显式转换时，你可以使用 `try` 和 `catch` 关键字来捕获无效转换的可能性（同样，详细信息请参见第 7 章）。

```
// 捕获可能的无效转换。
object frank = new Manager();
Hexagon hex;
try
{
    hex = (Hexagon)frank;
}
catch (InvalidCastException ex)
{
    Console.WriteLine(ex.Message);
}
```

显然，这是一个刻意构造的例子；在这种情况下，你绝不会费心在这些类型之间进行转换。但是，假设你有一个 `System.Object` 类型的数组，其中只有少数包含与 `Employee` 兼容的对象。在这种情况下，你希望首先确定数组中的某个项是否兼容，如果兼容，则执行转换。

C# 提供了 `as` 关键字，用于在运行时快速判断给定类型是否与另一个类型兼容。当你使用 `as` 关键字时，可以通过检查 `null` 返回值来确定兼容性。请考虑以下内容：

```
// 使用 "as" 来测试兼容性。
object[] things = new object[4];
things[0] = new Hexagon();
things[1] = false;
things[2] = new Manager();
things[3] = "最后一项";
foreach (object item in things)
{
    Hexagon h = item as Hexagon;
    if (h == null)
    {
        Console.WriteLine("该项不是六边形");
    }
    else
    {
        h.Draw();
    }
}
```

在这里，你遍历对象数组中的每一项，检查每一项是否与 `Hexagon` 类兼容。如果（并且仅当！）你找到了一个与 `Hexagon` 兼容的对象，就调用 `Draw()` 方法。否则，你只需报告这些项不兼容。

### C# 中的 `is` 关键字（更新至 7.0）

除了 `as` 关键字之外，C# 语言还提供了 `is` 关键字，用于判断两个项是否兼容。但与 `as` 关键字不同的是，如果类型不兼容，`is` 关键字返回的是 `false`，而不是 `null` 引用。目前，`GivePromotion()` 方法被设计为接受任何可能派生自 `Employee` 的类型。请考虑以下更新，该更新现在会检查传入的究竟是哪种“员工类型”：

```
static void GivePromotion(Employee emp)
{
    Console.WriteLine("{0} was promoted!", emp.Name);
    if (emp is SalesPerson)
    {
        Console.WriteLine("{0} made {1} sale(s)!", emp.Name,
            ((SalesPerson)emp).SalesNumber);
        Console.WriteLine();
    }
    else if (emp is Manager)
    {
        Console.WriteLine("{0} had {1} stock options...", emp.Name,
            ((Manager)emp).StockOptions);
        Console.WriteLine();
    }
}
```

在这里，你正在执行运行时检查，以确定传入的基类引用在内存中实际指向什么。在确定你接收到的是 `SalesPerson` 还是 `Manager` 类型后，你可以执行显式转换以访问该类的专用成员。另请注意，你无需将转换操作包装在 `try`/`catch` 结构中，因为根据你的条件检查，一旦进入任一 `if` 作用域，即可知道转换是安全的。

C# 7.0 中的新特性是，如果转换成功，`is` 关键字还可以将转换后的类型赋值给一个变量。这通过防止“双重转换”问题，简化了上述方法。在前面的示例中，第一次转换是在检查类型是否匹配时完成的，如果匹配，则必须再次转换该变量。请考虑对上述方法进行如下更新：

```
static void GivePromotion(Employee emp)
{
    Console.WriteLine("{0} was promoted!", emp.Name);
    //检查是否为 SalesPerson，如果是，则赋值给变量 s
    if (emp is SalesPerson s)
    {
        Console.WriteLine("{0} made {1} sale(s)!", s.Name,
            s.SalesNumber);
        Console.WriteLine();
    }
    //检查是否为 Manager，如果是，则赋值给变量 m
    else if (emp is Manager m)
    {
        Console.WriteLine("{0} had {1} stock options...",
            m.Name, m.StockOptions);
        Console.WriteLine();
    }
}
```

#### 在 `is` 关键字中使用弃元（7.0 新特性）

`is` 关键字还可以与弃元变量占位符结合使用。如果你想在 `if` 或 `switch` 语句中创建一个捕获所有情况的子句，可以按如下方式操作：

```
if (obj is var _)
{
    //执行某些操作
}
```

这将匹配所有内容，因此在使用弃元进行比较时，请注意顺序。更新后的 `GivePromotion` 方法如下所示：

```
if (emp is SalesPerson s)
{
    Console.WriteLine("{0} made {1} sale(s)!", s.Name, s.SalesNumber);
    Console.WriteLine();
}
//检查是否为 Manager，如果是，则赋值给变量 m
else if (emp is Manager m)
{
    Console.WriteLine("{0} had {1} stock options...", m.Name, m.StockOptions);
    Console.WriteLine();
}
else if (emp is var _)
{
    Console.WriteLine("Unable to promote {0}. Wrong employee type", emp.Name);
    Console.WriteLine();
}
```

最后的 `if` 语句将捕获任何不是 `Manager`、`SalesPerson` 或 `PtSalesPerson` 的 `Employee` 实例。请记住，你可以向下转换为基类，因此 `PtSalesPerson` *会*被识别为 `SalesPerson`。

### 重温模式匹配（7.0 新特性）

第 3 章介绍了 C# 7 的模式匹配功能。既然你已经对类型转换有了扎实的理解，现在是时候看一个更好的例子了。前面的示例现在可以干净地更新为使用模式匹配的 `switch` 语句，如下所示：

## 超父类：`System.Object`

在本章结束之际，我想深入探讨一下超父类 `Object` 的细节。在阅读上一节时，你可能已经注意到，你定义的类层次结构中的基类（`Car`、`Shape`、`Employee`）从未显式指定它们的父类。

```csharp
// Car 的父类是谁？
class Car
{...}
```

在 .NET Core 世界中，每个类型最终都派生自一个名为 `System.Object` 的基类，该基类可以用 C# 的 `object` 关键字（小写 *o*）表示。`Object` 类为框架中的每个类型定义了一组公共成员。实际上，当你构建一个没有显式定义其父类的类时，编译器会自动让你的类型派生自 `Object`。如果你想明确表达意图，也可以像下面这样自由地定义派生自 `Object` 的类（不过，再次强调，没有必要这样做）：

```csharp
// 这里我们显式地从 System.Object 派生。
class Car : object
{...}
```

与任何类一样，`System.Object` 定义了一组成员。在下面的正式 C# 定义中，请注意其中一些成员被声明为 `virtual`，这表示该成员可以被子类重写，而另一些则被标记为 `static`（因此需要在类级别调用）：

```csharp
public class Object
{
    // 虚成员。
    public virtual bool Equals(object obj);
    protected virtual void Finalize();
    public virtual int GetHashCode();
    public virtual string ToString();
    // 实例级别，非虚成员。
    public Type GetType();
    protected object MemberwiseClone();
    // 静态成员。
    public static bool Equals(object objA, object objB);
    public static bool ReferenceEquals(object objA, object objB);
}
```

表 6-1 概述了你最可能用到的一些方法所提供的功能。

**表 6-1.** `System.Object` 的核心成员

| `Object` 类的实例方法 | 含义 |
| --- | --- |
| `Equals()` | 默认情况下，仅当被比较的项目引用内存中的同一项目时，此方法才返回 `true`。因此，`Equals()` 用于比较对象引用，而非对象的状态。通常，仅当被比较的对象具有相同的内部状态值（即基于值的语义）时，才会重写此方法以返回 `true`。 |
| | 请注意，如果你重写了 `Equals()`，也应该重写 `GetHashCode()`，因为这些方法在 `Hashtable` 类型内部用于从容器中检索子对象。 |
| | 另外，回顾第 4 章，`ValueType` 类为所有结构重写了此方法，因此它们可以基于值进行比较。 |
| `Finalize()` | 目前，你可以将此方法（当被重写时）理解为在对象被销毁前调用，以释放任何已分配的资源。我将在第 9 章中更详细地讨论 CoreCLR 垃圾回收服务。 |
| `GetHashCode()` | 此方法返回一个标识特定对象实例的 `int`。 |
| `ToString()` | 此方法使用 `<命名空间>.<类型名称>` 格式（称为*完全限定名*）返回此对象的字符串表示形式。子类通常会重写此方法，以返回表示对象内部状态的名称/值对标记化字符串，而不是其完全限定名。 |
| `GetType()` | 此方法返回一个 `Type` 对象，该对象完整描述了你当前引用的对象。简而言之，这是一个所有对象都可用的运行时类型标识（RTTI）方法（在第 16 章中会更详细地讨论）。 |
| `MemberwiseClone()` | 此方法用于返回当前对象的逐成员副本，通常在克隆对象时使用（参见第 8 章）。 |

为了说明 `Object` 基类提供的一些默认行为，创建一个名为 `ObjectOverrides` 的最终 C# 控制台应用程序项目。插入一个新的 C# 类类型，其中包含一个名为 `Person` 的类型的空类定义，如下所示：

```csharp
// 记住！Person 扩展了 Object。
class Person {}
```

现在，像下面这样更新你的 `Main()` 方法，以与 `System.Object` 的继承成员进行交互：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 玩转 System.Object *****\n");
        Person p1 = new Person();
        // 使用 System.Object 的继承成员。
        Console.WriteLine("ToString: {0}", p1.ToString());
        Console.WriteLine("Hash code: {0}", p1.GetHashCode());
        Console.WriteLine("Type: {0}", p1.GetType());
        // 创建一些指向 p1 的其他引用。
        Person p2 = p1;
        object o = p2;
        // 这些引用是否指向内存中的同一个对象？
        if (o.Equals(p1) && p2.Equals(o))
        {
            Console.WriteLine("同一实例！");
        }
        Console.ReadLine();
    }
}
```

以下是当前 `Main()` 方法的输出：

```
***** 玩转 System.Object *****
ToString: ObjectOverrides.Person
Hash code: 58225482
Type: ObjectOverrides.Person
同一实例！
```

### 在 `switch` 语句中使用弃元（7.0 新特性）

弃元也可以在 `switch` 语句中使用，如下代码所示：

```csharp
switch (emp)
{
    case SalesPerson s when s.SalesNumber > 5:
        Console.WriteLine("{0} made {1} sale(s)!", emp.Name,
            s.SalesNumber);
        break;
    case Manager m:
        Console.WriteLine("{0} had {1} stock options...",
            emp.Name, m.StockOptions);
        break;
    case Employee _:
        Console.WriteLine("Unable to promote {0}. Wrong employee type", emp.Name);
        break;
}
```

传入的每个类型都已经是 `Employee`，因此最后的 `case` 语句始终为真。然而，正如在第 3 章介绍模式匹配时所讨论的，一旦匹配成功，就会退出 `switch` 语句。这说明了正确排序的重要性。如果将最后的语句移到最前面，那么任何 `Employee` 都不会得到晋升。

### `switch` 语句与 `when` 子句

当在 `case` 语句中添加 `when` 子句时，可以使用对象*在转换后*的完整定义。例如，`SalesNumber` 属性仅存在于 `SalesPerson` 类上，而不存在于 `Employee` 类上。如果第一个 `case` 语句中的转换成功，变量 `s` 将保存一个 `SalesPerson` 类的实例，因此 `case` 语句可以更新为以下内容：

```csharp
case SalesPerson s when s.SalesNumber > 5:
```

正如前面的示例所示，`is` 和 `switch` 语句的这些新增功能提供了很好的改进，有助于减少执行匹配所需的代码量。

```csharp
static void GivePromotion(Employee emp)
{
    Console.WriteLine("{0} was promoted!", emp.Name);
    switch (emp)
    {
        case SalesPerson s:
            Console.WriteLine("{0} made {1} sale(s)!", emp.Name,
                s.SalesNumber);
            break;
        case Manager m:
            Console.WriteLine("{0} had {1} stock options...",
                emp.Name, m.StockOptions);
            break;
    }
    Console.WriteLine();
}
```

请注意，`ToString()` 的默认实现如何返回当前类型的完全限定名（`ObjectOverrides.Person`）。正如你稍后在研究第 15 章中构建自定义命名空间时所看到的，每个 C# 项目都定义了一个“根命名空间”，其名称与项目本身相同。在这里，你创建了一个名为 `ObjectOverrides` 的项目；因此，`Person` 类型和 `Program` 类都被放置在了 `ObjectOverrides` 命名空间中。

`Equals()` 的默认行为是测试两个变量是否指向内存中的同一个对象。在这里，你创建了一个名为 `p1` 的新 `Person` 变量。此时，一个新的 `Person` 对象被放置在托管堆上。`p2` 也是 `Person` 类型。但是，你并没有创建一个新实例，而是将此变量赋值为引用 `p1`。因此，`p1` 和 `p2` 都指向内存中的同一个对象，变量 `o`（类型为 `object`，为了保险起见也加入了进来）也是如此。鉴于 `p1`、`p2` 和 `o` 都指向同一个内存位置，相等性测试成功。

尽管 `System.Object` 的预设行为在许多情况下都能满足要求，但自定义类型重写其中一些继承方法也是非常常见的。为了说明这一点，更新 `Person` 类以支持一些表示个人名字、姓氏和年龄的属性，每个属性都可以通过自定义构造函数设置。

```
// 记住！Person 扩展了 Object。
class Person
{
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
    public int Age { get; set; }
    public Person(string fName, string lName, int personAge)
    {
        FirstName = fName;
        LastName = lName;
        Age = personAge;
    }
    public Person(){}
}
```

## 重写 `System.Object.ToString()`

你创建的许多类（和结构）都可以通过重写 `ToString()` 来返回一个表示类型当前状态的字符串文本，从而从中受益。这对于调试（以及其他原因）非常有用。如何构造这个字符串是个人的选择；不过，推荐的方法是用分号分隔每个名称-值对，并将整个字符串用方括号括起来（.NET Core 基类库中的许多类型都遵循这种方法）。请考虑为你的 `Person` 类重写 `ToString()`，如下所示：

```
public override string ToString() => $"[First Name: {FirstName}; Last Name: {LastName}; Age: {Age}]";
```

鉴于 `Person` 类只有三个状态数据片段，这个 `ToString()` 的实现相当直接。但是，请始终记住，一个正确的 `ToString()` 重写还应该考虑*继承链上*定义的任何数据。

当你为一个扩展了自定义基类的类重写 `ToString()` 时，首要任务是使用 `base` 关键字从父类获取 `ToString()` 值。获取父类的字符串数据后，你可以附加派生类的自定义信息。

## 重写 `System.Object.Equals()`

让我们也重写 `Object.Equals()` 的行为，使其基于值语义工作。回想一下，默认情况下，`Equals()` 仅当被比较的两个对象引用内存中的同一个对象实例时才返回 `true`。对于 `Person` 类，如果被比较的两个变量包含相同的状态值（例如，名字、姓氏和年龄），则实现 `Equals()` 返回 `true` 可能会很有帮助。

首先，请注意 `Equals()` 方法的传入参数是一个通用的 `System.Object`。鉴于此，你的首要任务是确保调用者确实传入了一个 `Person` 对象，并且作为额外的保障，确保传入的参数不是 `null` 引用。

在确定调用者传入了一个已分配的 `Person` 之后，实现 `Equals()` 的一种方法是将传入对象的数据与当前对象的数据进行逐字段比较。

```
public override bool Equals(object obj)
{
    if (!(obj is Person temp))
    {
        return false;
    }
    if (temp.FirstName == this.FirstName
        && temp.LastName == this.LastName
        && temp.Age == this.Age)
    {
        return true;
    }
    return false;
}
```

在这里，你将传入对象的值与内部值进行比较（注意使用了 `this` 关键字）。如果两者的姓名和年龄都相同，那么你就有了两个具有相同状态数据的对象，因此返回 `true`。任何其他可能性都导致返回 `false`。

虽然这种方法确实有效，但你可以想象，对于可能包含数十个数据字段的非平凡类型，实现自定义 `Equals()` 方法的工作量会有多大。一种常见的捷径是利用你自己对 `ToString()` 的实现。如果一个类有一个严谨且恰当的 `ToString()` 实现，该实现考虑了继承链上的所有字段数据，那么你可以简单地比较对象的字符串数据（检查 null）。

```
// 不再需要将 "obj" 转换为 Person，
// 因为所有对象都有 ToString() 方法。
public override bool Equals(object obj)
    => obj?.ToString() == ToString();
```

请注意，在这种情况下，你不再需要检查传入参数是否为正确的类型（在此示例中为 `Person`），因为 .NET 中的所有内容都支持 `ToString()` 方法。更好的是，你不再需要逐属性进行相等性检查，因为你只是测试从 `ToString()` 返回的值。

## 重写 `System.Object.GetHashCode()`

当一个类重写 `Equals()` 方法时，你也应该重写 `GetHashCode()` 的默认实现。简单来说，*哈希码*是一个数值，它代表处于特定状态的对象。例如，如果你创建两个值为 `Hello` 的 `string` 变量，你将获得相同的哈希码。但是，如果其中一个 `string` 对象全是小写（`hello`），你将获得不同的哈希码。

默认情况下，`System.Object.GetHashCode()` 使用对象在内存中的当前位置来生成哈希值。但是，如果你正在构建一个打算存储在 `Hashtable` 类型（位于 `System.Collections` 命名空间中）中的自定义类型，你应该始终重写此成员，因为 `Hashtable` 会在内部调用 `Equals()` 和 `GetHashCode()` 来检索正确的对象。

> **注意**
> 更具体地说，`System.Collections.Hashtable` 类在内部调用 `GetHashCode()` 来大致了解对象的位置，但随后（内部）调用 `Equals()` 来确定精确匹配。

虽然在此示例中你不打算将 `Person` 放入 `System.Collections.Hashtable`，但为了完整性，让我们重写 `GetHashCode()`。有许多算法可用于创建哈希码——有些很花哨，有些则不然。大多数情况下，你可以通过利用 `System.String` 的 `GetHashCode()` 实现来生成哈希码值。

鉴于 `String` 类已经有一个可靠的哈希码算法，该算法使用 `String` 的字符数据来计算哈希值，如果你能在你的类上找到一个对所有实例都应该是唯一的字段数据（例如社会安全号码），只需在该字段数据上调用 `GetHashCode()`。因此，如果 `Person` 类定义了一个 `SSN` 属性，你可以编写以下代码：

```
// 假设我们有一个如下的 SSN 属性。
class Person
{
    public string SSN {get; } = "";
    public Person(string fName, string lName, int personAge,
        string ssn)
    {
        FirstName = fName;
        LastName = lName;
        Age = personAge;
        SSN = ssn;
    }
    // 基于唯一的字符串数据返回哈希码。
    public override int GetHashCode() => SSN.GetHashCode();
}
```

如果你使用读/写属性作为哈希码的基础，你将收到一个警告。一旦创建了对象，哈希码应该是不可变的。在前面的示例中，`SSN` 属性只有一个 get 方法，这使得该属性是只读的，并且只能在构造函数中设置。

如果你找不到一个唯一的 `string` 数据点，但你已经重写了 `ToString()`（这满足了只读约定），那么在你自己的字符串表示上调用 `GetHashCode()`。

# 测试修改后的 `Person` 类

现在你已经重写了 `Object` 的 `virtual` 成员，请更新 `Main()` 方法来测试你的修改。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with System.Object *****\n");
    // 注意：我们希望这两个对象完全相同，以测试
    // Equals() 和 GetHashCode() 方法。
    Person p1 = new Person("Homer", "Simpson", 50,
        "111-11-1111");
    Person p2 = new Person("Homer", "Simpson", 50,
        "111-11-1111");
    // 获取对象的字符串化版本。
    Console.WriteLine("p1.ToString() = {0}", p1.ToString());
    Console.WriteLine("p2.ToString() = {0}", p2.ToString());
    // 测试重写的 Equals() 方法。
    Console.WriteLine("p1 = p2?: {0}", p1.Equals(p2));
    // 测试哈希码。
    // 仍然使用 SSN 的哈希值
    Console.WriteLine("Same hash codes?: {0}", p1.GetHashCode() == p2.GetHashCode());
    Console.WriteLine();
    // 修改 p2 的年龄并再次测试。
    p2.Age = 45;
    Console.WriteLine("p1.ToString() = {0}", p1.ToString());
    Console.WriteLine("p2.ToString() = {0}", p2.ToString());
    Console.WriteLine("p1 = p2?: {0}", p1.Equals(p2));
    // 仍然使用 SSN 的哈希值
    Console.WriteLine("Same hash codes?: {0}", p1.GetHashCode() == p2.GetHashCode());
    Console.ReadLine();
}
```

输出如下所示：

```
***** Fun with System.Object *****
p1.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p2.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p1 = p2?: True
Same hash codes?: True
p1.ToString() = [First Name: Homer; Last Name: Simpson; Age: 50]
p2.ToString() = [First Name: Homer; Last Name: Simpson; Age: 45]
p1 = p2?: False
Same hash codes?: True
```

# `System.Object` 的静态成员

除了你刚刚了解的实例级成员之外，`System.Object` 还定义了两个（非常有用的）静态成员，它们也用于测试基于值或基于引用的相等性。请考虑以下代码：

```csharp
static void StaticMembersOfObject()
{
    // System.Object 的静态成员。
    Person p3 = new Person("Sally", "Jones", 4);
    Person p4 = new Person("Sally", "Jones", 4);
    Console.WriteLine("P3 and P4 have same state: {0}", object.Equals(p3, p4));
    Console.WriteLine("P3 and P4 are pointing to same object: {0}",
        object.ReferenceEquals(p3, p4));
}
```

在这里，你只需传入两个对象（任何类型），然后让 `System.Object` 类自动处理细节。

输出如下所示：

```
***** Fun with System.Object *****
P3 and P4 have the same state: True
P3 and P4 are pointing to the same object: False
```

# 总结

本章探讨了继承和多态的作用及细节。在这些篇幅中，你接触到了许多支持这些技术的新关键字和标记。例如，回顾一下，冒号标记用于建立给定类型的父类。父类型可以定义任意数量的 `virtual` 和/或 `abstract` 成员，以建立多态接口。派生类型使用 `override` 关键字重写这些成员。

除了构建多个类层次结构之外，本章还研究了如何在基类型和派生类型之间进行显式转换，并最后深入探讨了 .NET 基类库中的宇宙父类：`System.Object`。