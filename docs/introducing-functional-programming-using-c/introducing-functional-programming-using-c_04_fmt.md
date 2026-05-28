# 理解不可变性

函数式编程利用不可变性来提高代码质量和可理解性。第 1 章简要概述了不可变性，本章将深入探讨这个主题。它还将提供一些案例研究。

## 什么是不可变性？

根据谷歌的定义，不可变性意味着“随时间不变”或“无法改变”。因此，不可变类型是指不可更改的对象（或数据结构）。你可能会问，这是指它们在创建后不可更改，还是在特定阶段后不可更改？不可变性有不同的变体，我们将在本章中介绍。但让我们先从回顾 .NET 对象的概念开始。

### .NET 中的不可变对象

对象是传统面向对象程序的基础。什么是对象？基本上，它是类的一个实例。每个对象都有两部分：状态和行为。对象的行为由方法建模。那么状态呢？它由对象字段的值表示。对于不可变对象，一旦初始化过程结束，状态就不应更改。因此，在 .NET 世界中，如果一个类型在初始化后不改变其内部状态，我们就称其为`不可变`类型。

我将在本章中讨论不同类型的不可变性。这是一个大话题，所有概念可能并不简单。本章的目标是让整个概念对你来说更简单。基本上，在不可变程序中，程序组件随时间保持不变。更简单地说，不可变对象不应随时间改变。

注意要点

微软文档（[`https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/march/net-framework-immutable-collections`](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/march/net-framework-immutable-collections)）指出：

> 考虑到 F# 是一种函数优先的语言，除非明确指定，否则所有实例都是不可变的。另一方面，C# 是一种面向对象优先的语言，除非明确指定，否则所有实例都是可变的。

因此，要在 C# 中使类型不可变，你需要做一些“额外的编码”。随着本章的深入，你会发现一些有趣的技术来实现这一点。

#### 问答环节

**3.1 为什么函数式编程偏好不可变性？**

微软文档（参见 [`https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/march/net-framework-immutable-collections`](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/march/net-framework-immutable-collections)）很好地阐述了这一点。

> 不可变性的根本好处在于，它使推理代码如何工作变得显著容易，使你能够快速编写正确且优雅的代码。

事实上，一旦你看到不可变类型的基本特性，其优势就显而易见了。由于不可变类型在创建后不可更改，因此它们是线程安全的，并且有助于你避免副作用。避免副作用很重要，因为你知道它们会使代码难以理解，并且常常会损害代码质量。相反，没有副作用则能提高代码的可读性。

简而言之，函数式编程喜欢不可变性，因为它符合运行程序的状态（或数据）不应随时间改变的理念。

**3.2 为什么函数式编程担心状态变更？**

允许状态变更会使程序复杂化。例如，考虑并发更新的情况，这可能导致竞态条件。这种情况很难重现和测试。此外，调试这样的场景也很困难。

另外，一旦你更熟悉函数式编程，如果你限制状态变更，就可以避免代码中许多意外的耦合。

## 回顾可变类型

在我们研究不可变类型之前，理解它们的对立面——可变类型——会很有帮助。回顾可变类型可以帮助你理解使类型不可变所必需的更改。

### 使用可变类型编程

在下面的程序中，你会看到 `Employee` 类的存在。这个类有两个属性：`Name` 和 `Id`。你可以猜到这些属性用于表示员工的姓名和 ID（标识号）。你的任务是识别 `Employee` 是否为不可变类型。

#### 演示 1

让我们运行以下代码，然后查看输出：

```csharp
using static System.Console;
WriteLine("Understanding Mutability.");
Employee emp1 = new("Sam", 1);
WriteLine(emp1);
// 为 emp1 设置新 ID
emp1.Id = 2;
WriteLine(emp1);
class Employee
{
    public string Name { get; set; }
    public int Id { get; set; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
```

#### 输出

该程序产生以下输出：

```
Understanding Mutability.
Name: Sam, ID: 1
Name: Sam, ID: 2
```

#### 分析

输出显示，尽管 `emp1` 初始化为姓名 `Sam` 和 ID 1，但后来 ID 被更改为 2。因此，很明显 `Employee` 是一个可变类型。

现在的问题是：你能重构这段代码，使 `Employee` 类型变为不可变吗？

## 通往不可变性的道路

要使 `Employee` 类型不可变，我们需要处理其属性。在 C# 中，`string` 类型已经是不可变的。因此，要使 `Employee` 类型不可变，你需要关注其 `Id` 属性。但作为迈向不可变性的第一步，我们通常不局限于只关注 `Id` 属性，而是将 setter 设为 `private`。这可以防止客户端代码直接修改 `Employee` 实例。

### 实现外部不可变性

考虑以下代码，关键更改以粗体显示：

```csharp
class Employee
{
    public string Name { get; private set; }
    public int Id { get; private set; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
```

这一次，以下代码（注意粗体行）无法编译：

```csharp
using static System.Console;
Employee emp1 = new("Sam", 1);
WriteLine(emp1);
emp1.Id = 2; // 错误 CS0272
WriteLine(emp1);
```

你将看到以下编译时错误：

```
CS0272  属性或索引器 'Employee.Id' 在此上下文中无法使用，因为 set 访问器不可访问
```

如果你想更改与姓名 `Sam` 关联的 ID，可以创建一个新的 `Employee` 实例，如下所示：

```csharp
// 要更改 Sam 的 ID，我们需要创建一个新对象
emp1 = new("Sam", 2);
```

那么，我们如何区分这个新的员工实例和之前的实例呢（因为我们使用了相同的变量名 `emp1`）？我们可以比较相应的哈希码。

#### 演示 2

这里为你提供一个完整的演示。为了保留初始哈希码，我创建了一个名为 `temp` 的临时变量。之后，我使用这个变量来比较它与新哈希码。

```csharp
using static System.Console;
WriteLine("Understanding Mutability and Immutability.");
Employee emp1 = new("Sam", 1);
WriteLine(emp1);
//emp1.Id = 2; // 错误 CS0272
Employee temp = emp1;
WriteLine($"emp1 的哈希码:{emp1.GetHashCode()}");
WriteLine($"temp 的哈希码:{temp.GetHashCode()}");
// 要更改 Sam 的 ID，我们创建一个新对象
emp1 = new("Sam", 2);
WriteLine(emp1);
WriteLine($"emp1 的哈希码:{emp1.GetHashCode()}");
WriteLine($"temp 的哈希码:{temp.GetHashCode()}");
class Employee
{
    public string Name { get; private set; }
    public int Id { get; private set; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
```

#### 输出

以下是示例输出（哈希码在你的计算机上可能不同）：

# Understanding Mutability and Immutability

```
Name: Sam, ID:1
emp1 的哈希码:43942917
temp 的哈希码:43942917
Name: Sam, ID:2
emp1 的哈希码:59941933
temp 的哈希码:43942917
```

由于外部代码无法再更改属性，因此 `Employee` 类型是**外部不可变的**。

## 强制内部不可变性

让我们在 `Employee` 类中添加一个名为 `SetNewId` 的实例方法，如下所示（注意加粗部分的变化）：

```csharp
class Employee
{
    public string Name { get; private set; }
    public int Id { get; private set; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public void SetNewId(int id)
    {
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
```

你能告诉我 `Employee` 类型现在是否是不可变的吗？起初，该类型似乎是不可变的，因为以下代码无法编译：

```csharp
using static System.Console;
Employee emp1 = new("Sam", 1);
WriteLine(emp1);
emp1.Id = 2; // 错误 CS0272
```

但请注意，这次你公开了一个新方法 `SetNewId`，该类型再次变得可变。通过调用此方法，客户端可以再次更改 `Id` 属性。现在你明白了，该类型从内部来看是可变的。

*这个场景描述了一个事实：如果开发人员在没有仔细分析的情况下向现有的不可变类型添加新方法，该类型可能会改变其内部状态。* 在我们的示例中，添加 `SetNewId` 方法后，`Employee` 类型也失去了其外部不可变性。

解决方案是什么？你可以从一开始就使用只读属性。请看以下程序，重要更改以加粗显示：

```csharp
class Employee
{
    public string Name { get; }
    public int Id { get; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    //public void SetNewId(int id)
    //{
    //    Id = id; // 错误 CS0200
    //}
    public override string ToString()
    {
        return $"Name: {Name}, ID:{Id}";
    }
}
```

在这种情况下，如果你尝试公开 `SetNewId` 方法（如注释代码所示），你将收到以下编译时错误：

```
CS0200  无法对属性或索引器“Employee.Id”赋值 — 它是只读的
```

这解决了问题的一部分。**现在的问题是，我们能否在不破坏** **不可变性** **的情况下使用** **SetNewId** **方法？** 是的，可以。考虑以下代码：

```csharp
public Employee SetNewId(int id)
{
    // 创建一个新对象，
    // 保留现有名称并传入新的 id
    return new Employee(Name,id);
}
```

附带的注释表明，你可以创建一个新的 `Employee` 对象，该对象保留员工的当前名称，但更改了 `Id`。最重要的是，`Employee` 类型仍然是不可变的。

如果你需要处理此类型，你会发现该类型是**内部不可变的**。除非有充分的理由并与团队成员讨论，否则你不太可能再次使该类型变为可变。

### 演示 3

以下程序演示了我刚才讨论的概念：

```csharp
using static System.Console;
WriteLine("实现内部不可变性。");
Employee emp1 = new("Sam", 1);
// emp1.Id = 2; // 现在会报错
Employee emp2 = emp1.SetNewId(2); // 正常
WriteLine($"Emp1: {emp1}");
WriteLine($"Emp2: {emp2}");
class Employee
{
    public string Name { get; }
    public int Id { get; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public Employee SetNewId(int id)
    {
        // 创建一个新对象，
        // 保留现有名称并传入新的 id
        return new Employee(Name, id);
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
```

### 输出

该程序产生以下输出：

```
实现内部不可变性。
Emp1: Name: Sam, ID:1
Emp2: Name: Sam, ID:2
```

## 使用现代特性编写更优代码

如果你仔细研究前面的场景，就会明白向 `Employee` 类型添加 `SetNewId` 是为了创建一个新的 `Employee` 实例，该实例保持相同的名称，但具有不同的 ID。那么，你能编写更好的代码来保持 `Employee` 类型的不可变性吗？我认为可以。请继续阅读。

让我们重构代码。这次我想使用一些有用的特性，例如 `record`、`with` 表达式和 `init` 访问器，这些特性自 **C# 9.0** 起就已可用。在不可变性的上下文中，这些特性非常有用。让我们看看微软是怎么说的（[`https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/builtin-types/record`](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/builtin-types/record)）。

> *从 C# 9 开始，你可以使用 `record` 关键字定义一个引用类型，该类型提供用于封装数据的内置功能。C# 10 允许使用 `record class` 语法作为同义词来明确引用类型，并使用 `record struct` 来定义具有类似功能的值类型。你可以通过使用位置参数或标准属性语法来创建具有不可变属性的记录类型。*

**要点**

这段引文提出了两个重要观点。

*   虽然记录可以是可变的，但它们主要用于支持不可变的数据模型。

*   `record` 或 `record class` 声明一个引用类型。`class` 关键字是可选的，但可以为读者增加清晰度。`record struct` 声明一个值类型。

在本章中，我们从 `class` 开始讨论，所以让我们专注于 `record class`。

现在让我们研究另一个称为 `with` 表达式的特性。微软（[`https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/operators/with-expression`](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/operators/with-expression)）指出：

> *`with` 表达式在 C# 9.0 及更高版本中可用，它会生成其操作数的副本，并修改指定的属性和字段。*

它继续说道：

> *在 C# 9.0 中，`with` 表达式的左操作数必须是记录类型。从 C# 10 开始，`with` 表达式的左操作数也可以是结构类型或匿名类型。*

现在的问题是，如何实现这些修改？你可以使用对象初始值设定项语法来指定要修改的属性及其新值。以下是一个带有注释的示例：

```csharp
// 原始实例
Employee emp1 = new("Sam", 1);
// 创建一个新实例，保持相同的
// 名称，但修改 ID
Employee emp2 = emp1 with { Id = 2};
```

关于 `init` 访问器，微软（[`https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/init`](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/init)）指出：

> *在 C# 9 及更高版本中，`init` 关键字在属性或索引器中定义了一个访问器方法。仅限 init 的 setter 仅在对象构造期间为属性或索引器元素赋值。这强制了不可变性，因此一旦对象被初始化，就不能再更改。*

### 演示 4

所有这些特性都很容易理解。让我们在以下程序中检查它们：

```csharp
using static System.Console;
WriteLine("使用 record 类型、init 访问器和 with 表达式。");
Employee emp1 = new("Sam", 1);
var emp2 = emp1 with { Id = 2};
WriteLine($"Emp1: {emp1}");
WriteLine($"Emp2: {emp2}");
record class Employee
{
    public string Name { get; init; }
    public int Id { get; init; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
```

### 输出

该程序产生以下输出：

```
使用 record 类型、init 访问器和 with 表达式。
Emp1: Name: Sam, ID: 1
Emp2: Name: Sam, ID: 2
```

### 注意

如前所述，你可以使用 `GetHashCode` 方法来验证这些对象（`emp1` 和 `emp2`）是不同的。这意味着不可变性得到了保留。

### 问答环节

**3.3 假设我有以下代码。`Employee`类型是不可变的吗？**

```csharp
class Employee
{
    public string Name { get; }
    public int Id { get; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString()
    {
        return $"Name: {Name}, ID:{Id}";
    }
}
```

是的。

**3.4 我有点困惑。我看到当你初始化一个`Employee`对象（如问答 3.3 所示）时，你需要为`Name`和`Id`属性提供值。在这种情况下，你是在重新分配默认值。这难道不违背函数式编程的原则吗？**

很好的观察。是的，要创建一个 `Employee` 对象，你必须先初始化它。但请看微软对此的说法（[`https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/march/net-framework-immutable-collections`](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/march/net-framework-immutable-collections)）。

> 从技术上讲，不可变性有多种类型。任何在一定程度上限制其自身状态或其实例状态发生变化的类型，都可以在某种意义上被描述为不可变的。

问答 3.3 中的 `Employee` 类型可以被认为是不可变的，因为一旦初始化，你就无法更改员工的姓名或 ID。为了方便你参考，你可以考虑以下会产生编译时错误的代码（以粗体显示）：

```csharp
Employee emp = new ("Sam", 1);
emp.Name = "Jack"; // 错误 CS0200
emp.Id = 2; // 错误 CS0200
```

**3.5 我发现某些程序经常需要更新数据。但我的理解是，不可变性与这种想法相悖。如果我倾向于使用不可变性，该如何处理类似的情况？**

某些 C# 特性可以在类似场景中帮助你。你在演示 4 中看到了 `with` 表达式的使用。但在大多数情况下，你会注意到一个常见的模式如下：你创建一个包含预期更新的新对象，并在需要使用更新值的地方使用这个新对象。（在练习 E3.4 中，我在类似场景下提供了一个示例解决方案。）

## 关于不可变性的更多内容

你已经了解了外部不可变性和内部不可变性。我之前告诉过你，不可变性是一个大话题。因此，有许多有趣的案例研究。在接下来的部分中，你将看到其中一些。

### 理解浅层不可变性

在演示 5 中，你将看到两个类：`Employee` 和 `Department`。第二个类用于使用 `Employee` 实例组成一个部门。你的任务是分析这些类型是否是不可变的。如果不是，你必须使它们变得不可变。

首先，看一下 `Employee` 类型，如下所示：

```csharp
class Employee
{
    public string Name { get; }
    public int Id { get; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
```

你可以看到 `Employee` 类中的 `Name` 和 `Id` 属性是只读的。你只能在实例化 `Employee` 时提供相应的值。这就是为什么你知道 `Employee` 类型是不可变的。

现在让我们看看另一个类。假设为了用一个或多个员工组成一个部门，有人编写了以下代码：

```csharp
class Department
{
    public string Name { get; }
    public List<Employee> Employees { get; }
    public Department(string name, List<Employee> emps)
    {
        Name = name;
        Employees= emps;
    }
}
```

`Department` 是不可变的吗？让我们来分析一下。

你可以看到 `Name` 是一个字符串类型的属性。这意味着它是不可变的。但是 `Employees` 呢？看起来一旦赋值，这个字段的值就无法更改了。在某种程度上，这是一个正确的观察。例如，在以下代码段中：

```csharp
using static System.Console;
List<Employee> mathEmployees = new()
{
    new("Sam", 1),
    new("Bob", 2)
};
Department mathDept = new("Mathematics", mathEmployees);
WriteLine($"Employee count:{mathDept.Employees.Count}");
mathDept.Name = "Physics"; // 错误 CS0200
mathDept.Employees = null; //  错误 CS0200
```

你将观察到以下错误：

```
CS0200  无法分配给属性或索引器 'Department.Name' -- 它是只读的
CS0200  无法分配给属性或索引器 'Department.Employees' -- 它是只读的
```

但请注意，你可以编写以下代码，它不会显示任何编译时错误：

```csharp
mathDept.Employees.Add(new("Jack", 3)); // 正常
```

不仅如此，以下代码行也可以编译通过：

```csharp
mathEmployees.Add(new("Kate", 4)); // 也正常
```

由于你可以向初始员工列表（`mathEmployees`）中添加新员工，因此你可以更改 `mathDept`。你已经看到，虽然你不能直接修改 `mathDept`，但你可以通过 `mathEmployees` 间接修改它。这就是**浅层不可变性**的一个例子。

#### 演示 5

现在是时候进行一个完整的演示，展示我们在本节中讨论的所有内容。以下是完整的程序，并附有支持性注释供你参考：

# 浅层不可变性

## 代码示例

```csharp
using static System.Console;
WriteLine("Understanding Shallow Immutability.");
List<Employee> mathEmployees = new()
{
    new("Sam", 1),
    new("Bob", 2)
};
Department mathDept = new("Mathematics", mathEmployees);
WriteLine($"Employee count:{mathDept.Employees.Count}");
// 我们不能直接改变状态，
// 但我们可以通过 Employees 属性
// 实现同样的效果
// mathDept.Name = "Physics"; // 错误 CS0200
// mathDept.Employees = null; //  错误 CS0200
mathDept.Employees.Add(new("Jack", 3)); // 正常
WriteLine($"Employee count:{mathDept.Employees.Count}");
mathEmployees.Add(new("Kate", 4)); // 也正常
WriteLine($"Employee count:{mathDept.Employees.Count}");
class Employee
{
    public string Name { get; }
    public int Id { get; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
class Department
{
    public string Name { get; }
    public List<Employee> Employees { get; }
    public Department(string name, List<Employee> emps)
    {
        Name = name;
        Employees= emps;
    }
}
```

## 输出

该程序产生以下输出：

```
Understanding Shallow Immutability.
Employee count:2
Employee count:3
Employee count:4
```

## 分析

你已经看到 `Department` 仅在某种程度上是不可变的。尽管我们将 `Employees` 属性设置为只读，但 `Department` 并不是完全不可变的。你不能直接更改 `mathDept`（它是 `Department` 的一个实例）的部门名称或员工详细信息，但当你使用以下任何一行代码时，你可以间接地实现更改：

```csharp
mathDept.Employees.Add(new("Jack", 3));
mathEmployees.Add(new("Kate", 4));
```

在这个例子中，`Department` 类中的 `Employees` 属性是对列表实例的引用，但 C# 列表是可变的。这就是问题的根源。

## 寻找解决方案

你能改善这种情况吗？是的，你可以。在上一节中，你看到了有多种方法可以更新员工列表并更改 `Department` 实例（`mathDept`）。为了保留初始的员工列表并使 `Department` 类不可变，你必须阻止这些更新。那么，让我向你展示 `Department` 的另一个版本，它将在接下来的演示中使用（为了便于参考，我已将旧代码注释掉）：

```csharp
class Department
{
    public string Name { get; }
    // public List<Employee> Employees { get; }
    public IReadOnlyCollection<Employee> Employees { get; }
    public Department(
        string name,
        IReadOnlyCollection<Employee> emps)
    {
        Name = name;
        Employees = emps;
    }
}
```

你可以看到，这次我使用了 `IReadOnlyCollection<Employee>` 而不是 `List<Employee>`。这样做有什么好处？现在客户端无法使用以下任何一行代码：

```csharp
mathDept.Name = "Physics"; // 错误 CS0200
mathDept.Employees = null; //  错误 CS0200
mathDept.Employees.Add(new("Jack", 3)); // 错误 CS1061
```

最重要的是，这段代码的最后一行向你展示了编译时错误。

```
CS1061  'IReadOnlyCollection<Employee>' 不包含 'Add' 的定义，并且找不到可访问的扩展方法 'Add'
该扩展方法接受类型为 'IReadOnlyCollection<Employee>' 的第一个参数（是否缺少 using 指令或程序集引用？）
```

这意味着从使类型不可变的角度来看，我们已经改善了情况。但仍然存在一个问题。为什么？下面这行代码仍然没有显示编译时错误：

`mathEmployees.Add(new("Kate", 4));`

让我们在演示 6 中验证这个事实。

### 演示 6

现在是时候进行另一个完整的演示了，它将展示我们在本节中讨论的所有内容。以下是包含辅助注释的完整程序（请注意以粗体显示的重要更改）：

```csharp
using static System.Console;
WriteLine("Improving the shallow immutability( Demo 7)");
List<Employee> mathEmployees = new()
{
    new("Sam", 1),
    new("Bob", 2)
};
Department mathDept = new("Mathematics", mathEmployees);
WriteLine($"Employee count:{mathDept.Employees.Count}");
// 我们无法直接改变状态
// mathDept.Name = "Physics"; // 错误 CS0200
// mathDept.Employees = null; //  错误 CS0200
// 现在下面这行代码会引发编译时错误
// mathDept.Employees.Add(new("Jack", 3)); // 现在是错误 1061
// 然而，下面这行代码没有显示编译时错误
mathEmployees.Add(new("Kate", 4));
WriteLine($"Employee count:{mathDept.Employees.Count}");
class Employee
{
    public string Name { get; }
    public int Id { get; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}
class Department
{
    public string Name { get; }
    public IReadOnlyCollection<Employee> Employees { get; }
    public Department(string name, IReadOnlyCollection<Employee> emps)
    {
        Name = name;
        Employees = emps;
    }
}
```

### 输出

该程序产生以下输出：

```
Improving the shallow immutability.
Employee count:2
Employee count:3
```

### 分析

我们已经改善了情况，但输出显示客户端仍然可以通过特定操作更改员工数量。让我们继续寻找更好的解决方案。

## 制定更好的解决方案

最初，我从 `List<Employee>` 开始。后来我使用了 `IReadOnlyCollection<Employee>`。但你可以看到，我需要进一步改进才能使 `Department` 类型不可变。让我们尝试以下方法（为了便于参考，我已将旧代码注释掉）：

### 实现冰棒不可变性

在某些特殊情况下，稍微放宽一次性写入的不可变性是允许的，并被视为一种有效场景。这是一种特殊类型的不可变性；请参阅 Eric Lippert 关于此主题的博客文章：

[`https://ericlippert.com/2007/11/13/immutability-in-c-part-one-kinds-of-immutability/`](https://ericlippert.com/2007/11/13/immutability-in-c-part-one-kinds-of-immutability/)

#### 注意点

你可能会注意到开发者之间的术语差异。例如，微软（[`https://devblogs.microsoft.com/premier-developer/read-only-frozen-and-immutable-collections/`](https://devblogs.microsoft.com/premier-developer/read-only-frozen-and-immutable-collections/)）指出，如果一个集合或类型：

> *在冻结之前的某个时间点是可变的，冻结之后则无法更改。*

那么它就是可冻结的。

通过一个现实世界的例子，整体思路会更清晰。

你听说过即兴演讲比赛吗？在我上学的时候，这是很受欢迎的活动。学生从盒子里随机抽取一张纸条。每张纸条上都有一个主题。然后学生就这个主题向观众发表演讲。在没有任何充分准备的情况下向观众展示一个主题是一种非凡的能力。

但是，学生可能会抽到一个他们一无所知的主题。因此，学校实施了一项规则：你最多可以抽取三张纸条，但你必须根据你最后抽取的那张纸条进行演讲。换句话说，你不能说之前的纸条比当前的主题更好。这既有趣又刺激！

你可以在编程中实现同样的想法。假设我给你一个约束，说你可以更改员工的 ID，但不能超过指定的次数。你能为此编写一个程序吗？

##### 演示 8

以下程序演示了这个想法。

**注意**

我在下面的程序中使用了原始字符串字面量。这不是强制性的，但我希望你熟悉这个 C# 11 特性。你可以在 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-11.0/raw-string-literal`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-11.0/raw-string-literal) 了解更多信息。

---

```csharp
class Department
{
    public string Name { get; }
    // public List<Employee> Employees { get; }
    // public IReadOnlyCollection<Employee> Employees { get; }
    public ImmutableList<Employee> Employees { get; }
    public Department(string name, ImmutableList<Employee> emps)
    {
        Name = name;
        Employees = emps;
    }
}
```

这可以解决你在演示 5 和演示 6 中看到的先前问题。我们将通过客户端代码来验证这一点。但在此之前，让我告诉你以下几点：

*   `ToImmutableList<TSource>(IEnumerable<TSource>)` 是一个扩展方法，它枚举一个序列并生成其内容的不可变列表。

*   当你向不可变列表添加或从中删除项目时，会生成原始列表的一个副本，其中包含添加或删除的项目，而原始列表保持不变。

### 演示 7

让我们通过以下程序来验证这些事实，其中我已将重要部分标记为粗体：

```csharp
using static System.Console;
using System.Collections.Immutable;

WriteLine("Improving the shallow immutability using an immutable list.)");

List<Employee> mathEmployees = new()
{
    new("Sam", 1),
    new("Bob", 2)
};

var immutableMathEmployees = mathEmployees.ToImmutableList();

WriteLine($"Initial count in the immutable
list:{immutableMathEmployees.Count}"); // 2

WriteLine($"Forming the Math department with an immutable list
of employees.");

Department mathDept = new("Mathematics",
    immutableMathEmployees);

WriteLine($"Employee count in the Math
department:{mathDept.Employees.Count}"); // 2

// 我们无法直接改变状态，
// mathDept.Name = "Physics"; // 错误 CS0200
// mathDept.Employees = null; //  错误 CS0200

WriteLine($"Adding Jack to the Math department");

Department updatedMathDept= new("Mathematics",
    mathDept.Employees.Add(new("Jack", 3)));

WriteLine($"Employee count in new
department:{updatedMathDept.Employees.Count}");

WriteLine($"Adding Kate to the initial list.");

var updatedMathEmployees=
    immutableMathEmployees.Add(new("Kate", 4));

WriteLine($"Employee count in the updated
list:{updatedMathEmployees.Count}");

WriteLine($"Employee count:{mathDept.Employees.Count}");
WriteLine($"Employee count:{immutableMathEmployees.Count}");

class Employee
{
    public string Name { get; }
    public int Id { get; }
    public Employee(string name, int id)
    {
        Name = name;
        Id = id;
    }
    public override string ToString() =>
        $"Name: {Name}, ID: {Id}";
}

class Department
{
    public string Name { get; }
    public ImmutableList<Employee> Employees { get; }
    public Department (string name,
        ImmutableList<Employee> emps)
    {
        Name = name;
        Employees = emps;
    }
}
```

#### 输出

当你运行此程序时，你将看到以下输出：

```
Improving the shallow immutability using an immutable list.
Initial count in the immutable list:2
Forming the Math department with an immutable list of employees.
Employee count in the Math department:2
Adding Jack to the Math department
Employee count in new department:3
Adding Kate to the initial list.
Employee count in the updated list:3
Employee count:2
Employee count:2
```

#### 分析

输出的最后两行显示，初始员工列表在操作之间不受影响。因此，从不可变性的角度来看，我们创建了一个更好的 `Department` 类型版本。

## 输出

让我们运行这个程序并查看输出：

```
Exploring the popsicle immutability.
The employee's ID is created.
Employee detail: Name: Sam, ID: 1
The employee's ID is created.
Employee detail: Name: Sam, ID: 2
The ID cannot be changed.
(Maximum limit is reached.)
You tried 3 times.
Employee detail: Name: Sam, ID: 2
The ID cannot be changed.
(Maximum limit is reached.)
You tried 4 times.
Employee detail: Name: Sam, ID: 2
```

## 分析

你可以看到，这个程序不允许客户端更改员工 ID 超过指定的次数，并且它会保留在有效尝试期间设置的最后一次 ID。

## 问答环节

**3.6 在 C# 中创建不可变类型是否有通用的指导原则？**

借助现代特性，创建不可变类型变得越来越容易。你在本章前面已经看到过。多年来，工程师们发现了一些有用的技巧。这里列出其中一些：

*   考虑创建一个密封类。

*   使用只读属性（并避免使用 setter）。你已经在本书中看到我大量使用仅 get 访问器。有趣的是，在 C# 6 之前，为了创建只读属性，开发者使用只读后备字段并在构造函数中初始化它。但仅 get 访问器的引入使编程变得简单。

*   尝试使实例方法（即函数）成为纯函数。

*   特别注意非纯函数。你可以将它们设为静态或重构代码。例如，你可以将它们分离到另一个类型中，或者做一些更有意义的事情。考虑带有 void 方法的情况。通常，它们有副作用。因此，你可以尝试最小化这些影响。（在练习 3.4 中，你将看到一个示例，我通过创建一个包含预期更新的新对象来重构现有代码。然后，在需要使用更新值的地方使用这个新对象。）

## 练习

**E3.1** 判断对错？不可变类型一旦初始化，就不会更改其内部状态。

**E3.2** 你能举出一些 C# 中内置不可变类型的例子吗？

**E3.3** 你能预测以下代码的输出并判断 `Circle` 是否是不可变类型吗？

```
using static System.Console;
Circle circle = new(7.5, "Red");
WriteLine($"Current detail: {circle}");
circle.IncrementRadiusBy(2);
WriteLine($"Current detail: {circle}");
class Circle
{
    public double Radius { get; set; }
    public string Color { get; set; }
    public Circle(double radius,string color)
    {
        Radius = radius;
        Color = color;
    }
    public void IncrementRadiusBy(int r)
    {
        Radius += r;
    }
    public override string ToString()=>
        $"Radius:{Radius} units, Color: {Color}";
}
```

**E3.4** 如果你认为上一个问题（E3.3）中的 `Circle` 是可变类型，你如何使其不可变？

**E3.5** 考虑以下代码。你认为 `FifaTitles` 是可变类型吗？

```
sealed class FifaTitles
{
    public string Name { get; }
    public Dictionary CountriesWithNumbers
    {
        get;
    }
    public FifaTitles(string name,Dictionary
winners)
    {
        Name = name;
        CountriesWithNumbers = winners;
    }
}
```

## 总结

本章通过案例研究讨论了不可变性的不同方面。简要地回答了以下问题：

*   什么是不可变性？它有什么帮助？

*   .NET 中的不可变类型是什么？

*   可变类型是什么样的？为什么状态突变在某些场景下具有挑战性？

*   不可变性有哪些不同的形式？

*   现代 C# 特性如何促进不可变性？

*   如何重构代码以将可变类型转换为不可变类型？

以及更多。

## 练习解答

以下是解答。

### E3.1

一般来说，这个陈述是正确的。但是，你看到了冰棒不可变性的例子，其中允许在一定程度上改变值。在这种情况下，这个陈述并非 100% 正确。

### E3.2

`System.String` 和 `System.MulticastDelegate` 是 C# 中内置不可变类型的两个常见例子。数字和 null 值也是如此。

### E3.3

该程序产生以下输出：

```
Current detail: Radius:7.5 units, Color: Red
Current detail: Radius:9.5 units, Color: Red
```

你可以看到，该程序允许你修改现有 `Circle` 实例的半径。因此，这里的 `Circle` 不是不可变的。

### E3.4

以下程序展示了 `Circle` 不可变版本的示例用法（注意粗体显示的重要更改）：

```
using static System.Console;
Circle circle = new(7.5, "Red");
WriteLine($"Current detail: {circle}");
Circle updatedCircle=circle.IncrementRadiusBy(2);
WriteLine($"Current detail: {updatedCircle}");
class Circle
{
    public double Radius { get; set; }
    public string Color { get; set; }
    public Circle(double radius, string color)
    {
        Radius = radius;
        Color = color;
    }
    public Circle IncrementRadiusBy(int r)
    {
        return new Circle(Radius + r, Color);
    }
    public override string ToString() =>
        $"Radius:{Radius} units, Color: {Color}";
}
```

该程序也产生与你在 E3.3 中看到的相同输出。

### E3.5

`FifaTitle` 在一定程度上是不可变的，因为以下代码无法正常工作（错误以粗体显示）：

```
using static System.Console;
WriteLine("Exercise 3.5");
Dictionary worldCupRecords = new()
{
{"Brazil",5 },
{"Italy",4 },
{"Germany",4 }
};
FifaTitles winners = new("MaximumTitleWinners", worldCupRecords);
WriteLine($"Current count: {winners.CountriesWithNumbers.Count}");
// 我们无法直接改变状态
winners.Name = "Atleast Four time winners"; // 错误 CS0200
winners.CountriesWithNumbers = null; // 错误 CS0200
```

然而，它并非 100% 不可变，因为以下代码行不会引起任何编译时错误：

```
// 但我们可以通过 CountriesWithNumbers 属性改变状态
winners.CountriesWithNumbers.Add("Argentina", 3); // 正常
WriteLine($"Current count: {winners.CountriesWithNumbers.Count}"); // 正常
```

所以，你可以看到你可以更新字典元素的元素，该元素是 `FifaTitles` 的一个实例。

**作者注** 你可以从 Apress 网站下载示例程序（练习 3.5）。