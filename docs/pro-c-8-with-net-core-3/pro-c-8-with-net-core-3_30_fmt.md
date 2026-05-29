# 22. 介绍 Entity Framework Core

上一章探讨了 ADO.NET 的基础知识。自 .NET 平台首次发布以来，ADO.NET 使 .NET 程序员能够（以相对直接的方式）处理关系数据。然而，微软在 .NET 3.5 Service Pack 1 中引入了 ADO.NET API 的一个新组件，称为 *Entity Framework*（或简称 *EF*）。

EF 的总体目标是允许你使用直接映射到应用程序中业务对象（或领域对象）的对象模型，与关系数据库中的数据进行交互。例如，你可以操作一组强类型对象（称为*实体*），而不是将一批数据视为行和列的集合。这些实体本身也支持 LINQ，你可以使用在第 13 章中学到的相同 LINQ 语法对它们进行查询。

与 .NET Core 框架一样，Entity Framework Core 是对 Entity Framework 6 的完全重写。它构建在 .NET Core 框架之上，使 EF Core 能够在多个平台上运行。重写 EF Core 使团队能够为 EF Core 添加新功能和性能改进，而这些在 EF 6 中无法合理实现。

从头开始重建整个框架需要仔细审视哪些功能将在新框架中得到支持，哪些功能将被舍弃。EF 6 中未包含在 EF Core 中（并且不太可能添加）的功能之一是对实体设计器的支持。EF Core 仅支持 Code First 开发范式。如果你当前正在使用 Code First，则可以安全地忽略上一句话。

随着每个版本的发布，EF Core 都添加了更多 EF 6 中已有的功能，以及 EF 6 中从未存在过的全新功能。3.1 版本显著缩短了 EF Core（与 EF 6 相比）缺少的基本功能列表。事实上，对于大多数项目来说，EF Core 拥有你需要的一切。

本章和下一章将向你介绍如何使用 Entity Framework Core 进行数据访问。你将学习创建领域模型、将模型类映射到数据库以及 `DbContext` 类的作用。你还将学习导航属性、事务和并发检查。

完成这些章节后，你将拥有 AutoLot 数据库数据访问层的最终版本。在我们深入探讨 EF Core 之前，先来一般性地讨论一下对象关系映射器。

## 对象关系映射器

`ADO.NET` 为你提供了一套框架，让你能够通过连接、命令和数据读取器来选择、插入、更新和删除数据。虽然这很好，但 `ADO.NET` 的这些方面迫使你以一种与物理数据库模式紧密耦合的方式来处理获取的数据。例如，回想一下，从数据库中获取记录时，你通常需要通过向数据读取器指定列名来遍历每条记录。

当你使用 `ADO.NET` 时，必须始终留意后端数据库的物理结构。你必须了解每个数据表的模式，编写可能很复杂的 SQL 查询来与这些数据表交互，等等。这可能会迫使你编写相当冗长的 C# 代码，因为 C# 本身并不能直接表达数据库模式的语言。

更糟糕的是，物理数据库的构建方式通常完全聚焦于数据库结构，例如外键、视图、存储过程和数据规范化，而不是面向对象编程。

.NET 中*对象关系映射*框架（通常称为 ORM）的出现，通过为开发者管理大部分创建、读取、更新和删除（CRUD）数据访问任务，极大地增强了数据访问能力。开发者创建 .NET 对象与关系数据库之间的映射，而 ORM 则管理连接、查询生成、更改跟踪和数据持久化。这使得开发者可以专注于应用程序的业务需求。

> **注意**
> 务必记住，ORM 并非骑着彩虹而来的神奇独角兽。每个决策都涉及权衡。ORM 减少了开发者创建数据访问层的工作量，但如果使用不当，也可能引入性能和扩展性问题。将 ORM 用于 CRUD 操作，并将数据库的强大功能用于基于集合的操作。

尽管不同的 ORM 可能有不同的名称，但它们本质上都拥有相同的组成部分，并追求相同的目标——使数据访问操作更简单。实体（有时称为模型）是映射到数据库表的 C# 类。`DbSet` 是一种特殊的集合类型，包含一个或多个实体。`ChangeTracker` 跟踪 `DbSet` 中的实体以及对其所做的任何更改，而 `DbContext` 则是整个操作的“大脑”/主导者。所有这些都将在本章和下一章中进行探讨。

> **注意**
> `EF Core` 既可以与现有数据库一起使用，也可以与空白和/或新数据库一起使用。这两种机制都称为“Code First”，这可能不是最好的名称。实体类和派生的 `DbContext` 可以从现有数据库搭建，也可以从实体类创建和更新数据库。你将在这些章节中使用这两种方法。

## 理解 Entity Framework Core 的作用

`EF Core` 只是数据访问 API 的另一种方法，并不一定旨在完全取代直接从 C# 代码使用 `ADO.NET`。然而，一旦你花些时间使用 EF，你会很快发现自己更喜欢这种丰富的对象模型，而不是从头开始创建所有数据访问代码。`EF Core` 是你工具箱中的另一个工具，只有你自己才能决定哪种方法最适合你的项目。

## Entity Framework 的构建块

EF（其核心）使用了你在前一章中已经了解过的 `ADO.NET` 基础架构。与任何 `ADO.NET` 交互一样，EF 使用 `ADO.NET` 数据提供程序与数据存储进行通信。但是，数据提供程序必须更新以支持一组新的服务，然后才能与 EF API 交互。正如你所料，Microsoft SQL Server 数据提供程序已更新了必要的基础架构，这在使用 `System.Data.Entity.dll` 程序集时已考虑在内。

> **注意**
> 许多第三方数据库（例如 Oracle 和 MySQL）都提供了支持 EF 的数据提供程序。如果你未使用 SQL Server，请咨询你的数据库供应商以获取详细信息，或导航至 [`https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview`](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-overview) 查看已知的 `ADO.NET` 数据提供程序列表。

除了向 Microsoft SQL Server 数据提供程序添加必要的部分外，`System.Data.Entity.dll` 程序集还包含各种命名空间，这些命名空间负责 EF 服务本身。EF API 中需要关注的第一个关键部分是 `DbContext` 类。当你将 EF 用于数据访问库时，你将创建一个派生的、特定于模型的上下文。

### 实体

前面提到的强类型类（以及前一章中演示的 `Car` 类）正式名称为*实体*。实体是映射到业务领域的物理数据库的概念模型。正式地说，此模型称为*实体数据模型*（EDM）。EDM 是一组客户端类，通过 Entity Framework Core 约定和配置映射到物理数据库。你应该理解，实体不必直接映射到数据库模式，通常它们也不会直接映射。你可以自由地根据应用程序需求构建实体类，然后将你独特的实体映射到数据库模式。

> **注意**
> 有些人将 POCO 类称为*模型*，并将这些类的集合称为*对象图*。当模型类使用来自数据存储的数据进行实例化时，它们被称为*实体*。实际上，这些术语几乎可以互换使用，并且在本文中都会用到。

例如，以 `AutoLot` 数据库中的简单 `Inventory` 表和上一章中的 `Car` 模型类为例。通过模型配置，你告知 `EF Core`，`Car` 模型代表 `Inventory` 表。这种松散耦合意味着你可以塑造实体，使其紧密地模拟你的业务领域。

`EF Core` 检查实体和上下文类的配置，以获取 `Inventory` 表的客户端表示形式（此处为名为 `Car` 的类），并将其映射回 `Inventory` 表的正确列。这种映射是通过数据注释（实体上的 C# 特性）和 `DbContext` 中的流畅 API 来完成的。

## Entity Framework 数据注解

数据注解是用于塑造实体的 C# 特性。表 22-1 列出了一些最常用的数据注解，用于定义实体类和属性如何映射到数据库表和字段。还有更多注解可用于优化模型和添加验证，你将在本章及本书的其余部分看到。

表 22-1. Entity Framework 支持的数据注解

| 数据注解 | 含义 |
| --- | --- |
| `Table` | 定义实体的架构和表名。 |
| `Column` | 定义模型属性的列名。 |
| `Key` | 定义模型的主键。键字段隐式地也是 `[Required]`。 |
| `Required` | 声明该属性在数据库中不可为空。 |
| `ForeignKey` | 声明用作导航属性外键的属性。 |
| `InverseProperty` | 声明关系另一端的导航属性。 |
| `StringLength` | 指定字符串属性的最大长度。 |
| `TimeStamp` | 在 SQL Server 中将类型声明为 rowversion，并为涉及该实体的数据库操作添加并发检查。 |

| `ConcurrencyCheck` | 标记在执行更新和删除时用于并发检查的字段。 |
| --- | --- |
| `DatabaseGenerated` | 指定字段是否由数据库生成。接受 `Computed`、`Identity` 或 `None` 的 `DatabaseGeneratedOption` 值。 |
| `DataType` | 提供比内在数据类型更具体的字段定义。 |
| `NotMapped` | 将属性或类排除在数据库字段和表之外。 |

以下代码展示了 `Car` 类以及用于在数据库中塑造它的数据注解：

```csharp
[Table("Inventory",Schema = "dbo")]
public partial class Car
{
    [Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }
    [StringLength(50)]
    public string Make { get; set; }
    [StringLength(50)]
    public string Color { get; set; }
    [StringLength(50)]
    public string PetName { get; set; }
    [InverseProperty("Car")]
    public virtual IEnumerable<Order> Orders { get; set; } = new List<Order>();
}
```

`Table` 特性将 `Car` 类映射到数据库中的 `Inventory` 表（位于 `dbo` 架构中）。`Id` 字段被声明为主键，并设置为标识列。三个文本字段的最大字符串长度设置为 50 个字符。`InverseProperty` 特性将在下一节中解释。

> **注意：** EF Core 在塑造数据库时充满了约定。我倾向于显式地使用数据注解和 Fluent API，这样就不会对数据库的形状产生任何混淆或疑问。

### 导航属性和外键

*导航属性*表示模型类如何相互关联，并允许代码遍历对象模型。在数据库端，导航属性被转换为表之间的外键关系。EF Core 直接支持一对一和一对多关系。如果在两个表之间使用联接实体，则支持多对多关系，但 EF Core 5（EF Core 的下一个版本）将直接支持多对多关系。

要创建一对多关系，“一”方的类添加一个子类的 `List<T>`。“多”方的类添加一个父类型的属性，以及一个与父类主键类型相同的属性。例如，`Inventory` 和 `Order` 表具有外键关系。以下代码展示了导航属性的实际应用：

```csharp
public partial class Order
{
    ...
    public int CarId { get; set; }
    [ForeignKey(nameof(CarId))]
    [InverseProperty(nameof(Inventory.Orders))]
    public virtual Car CarNavigation { get; set; }
    ...
}

[Table("Inventory",Schema = "dbo")]
public partial class Car
{
    ...
    [InverseProperty(nameof(Order.CarNavigation))]
    public virtual IEnumerable<Order> Orders { get; set; } = new List<Order>();
}
```

`ForeignKey` 注解让 EF Core 知道哪个属性是导航属性的支持字段。按照约定，`<TypeName>Id` 会自动设置，但这里我显式地设置了该属性。

`InverseProperty` 通知 EF Core 表之间的关系。在这个例子中，这很明显。但是当存在大量不同的关系时，尤其是当单个表与另一个表存在多次关联时，该注解就非常有用（并且可能是必需的）。

### Fluent API

Fluent API 通过 C# 代码配置应用程序实体。这些方法由 `DbContext.OnModelCreating` 方法中可用的 `ModelBuilder` 实例公开。Fluent API 是最强大的配置方法，并且会覆盖任何冲突的数据注解或约定。某些配置选项（例如复合键和索引）只能使用 Fluent API。稍后将对此进行介绍。

### DbContext 类

`DbContext` 不直接使用，而是通过继承自 `DbContext` 类的类来使用。映射到数据库的实体作为 `DbSet<T>` 属性添加到派生类中。`OnModelCreating` 方法用于进一步定义实体与数据库之间的映射。

`SaveChanges` 方法在隐式事务中将所有更改持久化到数据库。表 22-2 显示了 `DbContext` 的一些更常用的成员。

**表 22-2. `DbContext` 的常用成员**

| `DbContext` 的成员 | 含义 |
| --- | --- |
| `Database` | 提供对数据库相关信息和功能的访问，包括执行 SQL 语句。 |
| `Model` | 关于实体形状、实体间关系以及它们如何映射到数据库的元数据。**注意：** 通常不直接与此属性交互。 |
| `ChangeTracker` | 提供对此上下文正在跟踪的实体实例的信息和操作的访问。 |
| `DbSet<T>` | 用于查询和保存应用程序实体的实例。针对 `DbSet<T>` 属性的 LINQ 查询会被转换为 SQL 查询。 |
| `Entry` / `Entry<TEntity>` | 提供对实体的更改跟踪信息和操作（例如更改 `EntityState`）的访问。也可以在未跟踪的实体上调用，以将其状态更改为已跟踪。 |
| `SaveChanges` / `SaveChangesAsync` | 将所有实体更改保存到数据库，并返回受影响的行数。 |
| `OnConfiguring` | 用于创建或修改上下文选项的生成器。每次创建 `DbContext` 实例时执行。**注意：** 建议不要使用此方法，而是使用 `DbContextOptions` 在运行时配置上下文，并在设计时使用 `IDesignTimeDbContextFactory` 的实例。 |
| `OnModelCreating` | 在模型初始化后、最终确定前调用。Fluent API 的方法放置在此方法中，以最终确定模型的形状。 |

#### 事务支持

EF Core 将对 `SaveChanges` / `SaveChangesAsync` 的每次调用包装在一个事务中。这些自动事务的隔离级别与数据库的默认隔离级别相同。为了获得更多控制，你还可以将派生的 `DbContext` 加入显式事务中。

#### DbContextOptions 类

`DbContextOptions` 类用于配置派生 `DbContext` 类的实例，并通过构造函数注入注入到派生 `DbContext` 类中。选项是使用 `DbContextOptionsBuilder` 创建的，因为 `DbContextOptions` 类不应在代码中直接构造。

### `DbSet<T>` 类

对于对象模型中的每个实体，你需要添加一个类型为 `DbSet<T>` 的属性。`DbSet<T>` 是一种专用的集合属性，用于与数据库提供程序交互，以获取、添加、更新或删除数据库中的记录。

每个 `DbSet<T>` 为其集合提供许多核心服务，例如在所代表的表中创建、删除和查找记录。表 22-3 描述了 `DbSet<T>` 类的一些核心成员。

**表 22-3. `DbSet<T>` 的常见成员**

| `DbSet<T>` 的成员 | 含义 |
| --- | --- |
| `Add`/`AddRange` | 开始跟踪处于 `Added` 状态的实体。调用 `SaveChanges` 时，将添加这些项。也提供异步版本。 |
| `Find` | 按主键在 `ChangeTracker` 中搜索实体。如果未找到，则查询数据存储以获取该对象。也提供异步版本。 |
| `Update`/`UpdateRange` | 开始跟踪处于 `Modified` 状态的实体。调用 `SaveChanges` 时，将更新这些项。也提供异步版本。 |
| `Remove`/`RemoveRange` | 开始跟踪处于 `Deleted` 状态的实体。调用 `SaveChanges` 时，将移除这些项。也提供异步版本。 |
| `Attach`/`AttachRange` | 开始跟踪处于 `Unchanged` 状态的实体。调用 `SaveChanges` 时，不会执行任何操作。也提供异步版本。 |

> **注意**
>
> 除了通过 `DbSet<T>` 属性调用外，表 22-3 中的所有方法也可以直接在派生的 `DbContext` 类上调用。我个人偏好仅使用 `DbSet<T>` 属性公开的方法，因为这样代码更易于阅读和维护。

`DbSet<T>`实现了`IQueryable<T>`，通常是 LINQ to Entity 查询的目标。`DbSet<T>`支持你在第 13 章中学到的相同扩展方法，例如`ForEach()`、`Select()`和`All()`。

### 查询类型

查询类型是用于表示没有主键的视图或表的`DbSet<T>`集合。在 EF Core 的早期版本中，使用`DbQuery<T>`来表示这些类型，但现在它们只是通过 Fluent API 更新的`DbSet<T>`类型。

### `DbChangeTracker` 类

`DbChangeTracker`会自动跟踪加载到`DbContext`内`DbSet<T>`中的任何对象的状态。在前面的示例中，在`using`语句内部，对数据的任何更改都将被跟踪，并在调用`AutoLotEntities`类的`SaveChanges`时保存。表 22-4 列出了对象状态的可能值。

**表 22-4.** 实体状态枚举值

| 值 | 含义 |
| --- | --- |
| `Added` | 实体正在被跟踪，但尚未存在于数据库中。 |
| `Deleted` | 实体正在被跟踪，并标记为从数据库中删除。 |
| `Detached` | 实体未被上下文跟踪。 |
| `Modified` | 条目正在被跟踪，并且已被更改。 |
| `Unchanged` | 实体正在被跟踪，存在于数据库中，且未被修改。 |

如果需要检查对象的状态，请使用以下代码：

```
EntityState state = context.Entry(entity).State;
```

### 数据库提供程序

EF Core 使用提供程序模型以支持不同的数据库。每个提供程序必须实现基本功能，但也可以添加特定于数据库的功能。受支持的提供程序（包括免费和商业版本）列表随着每个版本发布而增长。当前支持的提供程序可以在此处找到：[`https://docs.microsoft.com/en-us/ef/core/providers/`](https://docs.microsoft.com/en-us/ef/core/providers/)。

## 查询执行

数据检索查询是通过`DbSet<T>`的 LINQ 方法（或`FromSql`方法）创建的。LINQ 查询由数据库提供程序的 LINQ 转换引擎转换为特定于数据库的语言（例如 T-SQL），并在服务器端执行。多记录（或潜在多记录）LINQ 查询直到对查询进行迭代（例如，使用`foreach`）或将其绑定到用于显示的控件（如数据网格）时才会执行。这种延迟执行允许在代码中构建查询，而不会因与数据库的频繁通信而影响性能。

单记录查询（例如使用`FirstOrDefault`时）在调用该操作（如`FirstOrDefault`）时立即执行，而创建、更新和删除语句则在执行`DbContext.SaveChanges`方法时立即执行。

### 混合客户端-服务器评估

EF Core 的早期版本引入了混合服务器端和客户端执行的能力。这意味着可以在 LINQ 语句中间使用 C#函数，这基本上否定了我在上一段中描述的内容。C#函数之前的部分将在服务器端执行，但之后所有结果（在查询的那个点）都会被带回客户端，然后查询的其余部分将作为 LINQ to Objects 执行。这最终导致的问题比解决的问题多，随着 EF Core 3.1 的发布，此功能已更改。现在，只有 LINQ 语句的最后一个节点可以在客户端执行。

### 跟踪查询与无跟踪查询

当从数据库读取数据到`DbSet<T>`时，实体默认会被更改跟踪器跟踪。这通常是你在应用程序中想要的。但是，有时你可能需要从数据库中获取一些数据，但又不希望它被更改跟踪器跟踪。原因可能是性能（跟踪大量记录的原始值和当前值会增加内存压力），或者你可能知道这些记录永远不会被需要该数据的应用程序部分更改。

要将数据加载到`DbSet<T>`而不将其添加到更改跟踪器，请在 LINQ 语句中添加`AsNoTracking`。这会指示 EF Core 检索数据，但不将其添加到`ChangeTracker`中。

## 值得注意的 EF Core 特性

每个 EF Core 版本添加的功能列表都非常重要，并且 EF 6 的许多功能现在已在 EF Core 中复制。虽然本书没有足够的篇幅涵盖 EF Core 的所有内容，但以下各节将介绍一些更有用的功能（排名不分先后）。

### 并发检查

当两个独立的进程（用户或系统）试图在几乎同一时间更新同一条记录时，就会产生并发问题。例如，用户 1 和用户 2 都获取了客户 A 的数据。用户 1 更新了地址并保存了更改。用户 2 更新了信用评级并试图保存同一条记录。如果用户 2 的保存成功，那么用户 1 的更改将被还原，因为地址是在用户 2 检索记录之后被修改的。另一种选择是让用户 2 的保存失败，在这种情况下，用户 1 的更改得以保留，但用户 2 的更改则不会。

如何处理这种情况取决于应用程序的需求。解决方案包括：不采取任何措施（第二次更新覆盖第一次）、乐观并发（第二次更新失败），以及更复杂的方案，例如检查单个字段。除了选择不采取任何措施（普遍认为这是一种糟糕的编程思路）之外，开发人员需要了解并发问题何时出现，以便能够正确地编写代码。

幸运的是，许多现代数据库都提供了工具来帮助开发团队处理并发问题。SQL Server 有一个名为 `timestamp` 的内置数据类型，它是 `rowversion` 的同义词。如果某个列被定义为 `timestamp` 数据类型，那么当一条记录被添加到数据库时，该列的值由 SQL Server 创建；当一条记录被更新时，该列的值也会被更新。该值实际上保证是唯一的，并由 SQL Server 控制。

EF Core 可以通过在实体上实现一个 `Timestamp` 属性（在 C# 中表示为 `byte[]`）来利用 SQL Server 的 `timestamp` 数据类型。使用 `Timestamp` 特性或 Fluent API 定义的实体属性，在更新或删除记录时会被添加到 `where` 子句中。生成的 SQL 不仅仅使用主键值，还会将 `timestamp` 属性的值添加到 `where` 子句中。这将结果限制为主键和 `timestamp` 值都匹配的那些记录。如果另一个用户（或系统）已经更新了该记录，那么 `timestamp` 值将不匹配，因为 SQL Server 已经更新了该列的值，并且更新或删除语句将不会影响任何记录。

当调用 `SaveChanges` 所影响的记录数量与 `ChangeTracker` 预期要更改的记录数量不同时，EF Core 会抛出 `DbUpdateConcurrencyException` 异常，并回滚整个事务。`DbUpdateConcurrencyException` 包含所有未持久化的记录的信息，包括原始值（从数据库加载实体时的值）和当前值（用户/系统更新后的值）。还有一个方法可以获取当前的数据库值（这需要再次调用服务器）。有了这些丰富的信息，开发人员就可以根据应用程序的需求来处理并发错误。

### 连接弹性

瞬时错误很难调试，更难以重现。幸运的是，许多数据库提供程序都内置了针对系统连接故障（如 `tempdb` 问题、用户限制等）的重试机制，EF Core 可以利用这些机制。对于 SQL Server，`SqlServerRetryingExecutionStrategy` 会捕获瞬时错误（由 SQL Server 团队定义），如果通过在派生的 `DbContext` 上使用 `DbContextOptions` 启用了该策略，EF Core 会自动重试该操作，直到达到最大重试次数。最大重试次数和重试之间的时间限制可以根据应用程序的需求进行配置。如果在操作完成之前达到了重试限制，EF Core 将通过抛出 `RetryLimitExceededException` 异常来通知应用程序连接问题。当开发人员处理此异常时，可以将相关信息传递给用户，从而提供更好的体验。

### 预先加载

预先加载是指在一个数据库调用中从多个表加载相关记录。这类似于在 T-SQL 中创建使用连接关联两个或多个表的查询。当实体具有导航属性，并且这些属性在 LINQ 查询中使用时，转换引擎会使用连接从相关表中获取数据并加载相应的实体。这比执行一个查询从一个表中获取数据，然后为每个相关表运行额外查询要高效得多。

`Include` 和 `ThenInclude` 方法用于遍历 LINQ 查询中的导航属性。如果某些相关记录已经被 EF Core 跟踪，实体实例将连接到这些相关记录，而不会创建重复的实例。

**注意：** 从版本 2.1 开始，延迟加载被重新引入 EF Core。应谨慎使用延迟加载，因为它可能导致应用程序性能下降，尤其是基于 Web 的应用程序。因此，与 EF 6（默认启用）不同，EF Core 默认禁用了延迟加载。

### 显式加载

显式加载是在核心对象已经加载之后，沿着导航属性加载数据。此过程涉及执行额外的数据库调用来获取相关数据。如果你的应用程序需要根据某些用户操作有选择地获取相关记录，而不是拉取所有相关记录，这会很有用。

### 全局查询过滤器

# EF Core 高级功能与工具

## 全局查询过滤器

全局查询过滤器允许为特定实体的所有 LINQ 查询添加一个 `where` 子句。例如，一种常见的数据库设计模式是使用软删除而不是硬删除。在表中添加一个字段来指示记录的删除状态。如果记录被“删除”，则该值被设置为 `true`（或 `1`），但不会从数据库中移除。这被称为软删除。

为了在正常操作中过滤掉软删除的记录，每个 `where` 子句（选择、更新和删除）都必须检查此字段的值。记住在每个查询的每个 `where` 子句中包含此过滤器，即使不是问题，也很耗时。

全局查询过滤器是模型级别的过滤器，应用于涉及该模型的每个查询。对于前面描述的软删除示例，你在模型类上设置一个过滤器以排除软删除的记录。EF Core 创建的涉及这些实体的任何查询（即使是在将实体作为相关记录预先加载到另一个实体时）都将应用该过滤器。你不再需要记住在每个查询中包含 `where` 子句。

如果你需要查看被过滤的记录，可以在 LINQ 查询中添加 `IgnoreQueryFilters`，这将禁用 LINQ 查询中所有模型的全局查询过滤器。

### 使用 LINQ 的原始 SQL 查询

有时，为复杂查询编写正确的 LINQ 语句可能比直接编写 SQL 更困难。幸运的是，EF Core 提供了一种机制，允许在 `DbSet<T>` 上执行原始 SQL 语句。`FromSqlRaw` 和 `FromSqlRawInterpolated` 方法接受一个字符串，该字符串成为 LINQ 查询的基础。此查询在服务器端执行。

如果 `FromSql` 方法中的语句是非终止的（例如，既不是存储过程、用户定义函数，也不是以分号结尾），那么可以向查询中添加额外的 LINQ 语句。额外的 LINQ 语句，例如 `Include`、`OrderBy` 或 `Where` 子句，将与原始的 `FromSql` 调用结合，整个查询在服务器端执行。

#### 使用字符串内插传递参数

从 EF Core 2.0 版本开始，当 C# 字符串内插与 LINQ 一起使用时，内插字符串中的 C# 变量会被转换为 SQL 参数。这对于安全性来说是一个很好的补充，因为所有原始查询都应该参数化，以帮助防止 SQL 注入攻击。

### 语句批处理

EF Core 通过批量执行语句，显著提升了保存数据库更改时的性能，这与 EF 6 不同，后者会为每个持久化的更改创建单独的查询。在数据库和 Web 服务器物理位置相邻且服务器成本已沉没的传统数据中心中，这并非关键因素。然而，许多云服务的计费模型可能基于事务数量而非事务大小。每次调用 `SaveChanges` 时发送大量小事务可能会成本高昂。即使成本不是问题，通过网络单独发送所有更改也可能导致严重的性能问题。

EF Core 使用表值参数对创建、更新和删除语句进行批处理。批处理的数量取决于多种因素，包括更改数量、表和数据的大小等等。批处理大小也可以通过 `DbContextOptions` 进行配置，但建议在大多数（如果不是全部）情况下让 EF Core 自行计算批处理大小。

### 拥有对象类型

使用 C# 类作为实体的属性来为另一个实体定义属性集合，这一功能最初在 2.0 版本中引入，但在 2.1 版本中变得更加实用。当标记了 `[Owned]` 特性的类型作为实体的属性添加时，EF Core 会将 `[Owned]` 实体类中的所有属性添加到拥有实体中。这增加了 C# 代码重用的可能性。

拥有类型的默认列名将格式化为 `OwnedTypeName_OwnedPropertyName`（例如，`Details_Description`）。可以使用 Fluent API 更改默认名称。

### 附加新实体和现有实体

EF Core 支持将新实体和现有实体的混合体添加到 `ChangeTracker` 中，只要这些实体支持生成的键即可。通过调用 `DbSet<T>.Attach` 添加对象图（直接添加到 `DbSet<T>` 的实体以及通过导航属性引用的实体）时，具有键值的实体被标记为 `Unchanged`，而没有键值的实体被标记为 `Added`。通过调用 `DbSet<T>.Update` 添加对象图时，具有键值的实体被标记为 `Modified` 而不是 `Unchanged`。

### 数据库函数映射

SQL Server 标量用户定义函数 (UDF) 可以映射到 C# 方法，类似于将实体映射到数据库表。然后可以在 LINQ 查询中使用映射的 C# 方法，该函数会被转换为 SQL 并在服务器端执行。

## EF Core 全局工具 CLI 命令

`dotnet-ef` 全局 CLI 工具 EF Core 工具包含将现有数据库逆向工程为代码、创建/删除迁移（基于实体的数据结构更改）以及对数据库进行操作（更新、删除等）所需的命令。

在使用 `dotnet-ef` 全局工具之前，必须使用以下命令进行安装：

```
dotnet tool install --global dotnet-ef
```

EF Core 全局工具中的三个主要命令如表 22-5 所示。每个主要命令都有额外的子命令。与所有 .NET Core 命令一样，每个命令都有一个丰富的帮助系统，可以通过输入 `-h` 以及命令来访问。

**表 22-5.** EF Core 工具命令

| 命令 | 含义 |
| --- | --- |
| `Database` | 用于管理数据库的命令。子命令包括 `drop` 和 `update`。 |
| `DbContext` | 用于管理 `DbContext` 类型的命令。子命令包括 `scaffold`、`list` 和 `info`。 |
| `Migrations` | 用于管理迁移的命令。子命令包括 `add`、`list`、`remove` 和 `script`。 |

EF Core 命令在 .NET Core 项目文件（而非解决方案文件）上执行。目标项目需要引用 EF Core 工具 NuGet 包 `Microsoft.EntityFrameworkCore.Design`。这些命令对位于运行命令的同一目录中的项目文件进行操作，或者如果通过命令行选项引用，则对另一个目录中的项目文件进行操作。

对于需要派生 `DbContext` 类实例的 EF Core CLI 命令，如果项目中只有一个，则将使用该实例。如果有多个，则需要指定 `DbContext`。如果可以在作用域内找到实现 `IDesignTimeDbContextFactory<TContext>` 接口的类的实例，则将使用该实例来实例化派生的 `DbContext` 类。如果工具找不到，则将使用派生上下文的无参数构造函数来实例化上下文。如果两者都不存在，则命令将失败。

### 数据库命令

数据库命令用于删除或更新数据库。`drop` 命令会删除数据库（如果存在）。`update` 命令使用迁移更新数据库。

#### 数据库更新命令

`update` 命令接受一个参数（迁移名称）和几个参数，所有参数都是可选的。如果执行命令时没有指定迁移名称，则该命令会将数据库更新到最新的迁移，并在必要时创建数据库。如果指定了迁移名称，则数据库将更新到该迁移。所有尚未应用的先前迁移也将被应用。随着迁移的应用，它们的名称会存储在 `__EFMigrationsHistory` 表中。

如果指定的迁移的时间戳早于其他已应用的迁移，则所有较晚的迁移都将被回滚。如果传入 `0`（零）作为指定的迁移，则所有迁移都将被还原，留下一个空数据库（`__EFMigrationsHistory` 表除外）。

可选参数用于设置上下文、项目或启动项目等选项。

### DbContext 命令

`DbContext` 命令 `list` 和 `info` 对项目中的派生 `DbContext` 类进行操作。`info` 命令提供有关指定派生 `DbContext` 类的详细信息，包括连接字符串、提供程序名称、数据库名称和数据源。`list` 命令列出项目中找到的任何派生 `DbContext` 类的完整名称。`scaffold` 命令用于对现有数据库进行逆向工程。

#### DbContext 脚手架命令

`scaffold` 命令从现有数据库创建 C# 类（派生的 `DbContext` 和实体），并包含数据注释和 Fluent API 命令。有两个必需的参数：数据库连接字符串和完全限定的提供程序（例如，`Microsoft.EntityFrameworkCore.SqlServer`）。可用的选项包括选择特定的架构和表、创建的上下文类名称、输出目录等等。

### 迁移命令

`migrations` 命令用于添加、删除、列出和编写迁移脚本。`add` 命令基于先前迁移的更改创建新的迁移。`remove` 命令首先检查项目中最后的迁移是否已应用于数据库，如果未应用，则删除迁移文件及其设计器文件，然后将快照类回滚到上一个迁移。`list` 命令列出项目中的所有迁移。

`script` 命令基于指定的迁移创建 SQL 脚本。该命令接受两个命名的迁移：`from` 和 `to`。如果未指定迁移，则创建的脚本将是所有迁移的累积总和。如果提供了命名的迁移，则脚本将包含两个迁移之间的更改（包括两端）。运行该脚本还将更新 `__EFMigrationsHistory` 表。