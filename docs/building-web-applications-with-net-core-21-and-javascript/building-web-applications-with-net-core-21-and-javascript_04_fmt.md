# 2. Entity Framework Core 简介

虽然数据访问是大多数开发项目中非常重要的一部分，但它通常不会被用户注意到。除非出现问题，例如无法检索数据或无法正确保存更改，否则数据访问只是隐藏在用户界面表层之下的管道工程。

除了仅存在于幕后之外，数据访问代码通常也是使用相同的基本代码块构建的，不同项目之间通常只有细微的差别。第一步涉及创建连接、SQL 语句、命令和数据读取器。接下来，执行命令以将数据获取到数据读取器中，并将关系数据从数据库传输和/或转换为 .NET 对象。

当对象在应用程序中被使用时，代码必须跟踪哪些内容被更改、添加或删除，然后反向执行该过程以更新数据库。这可能是一个繁琐且重复的过程，虽然必要，但不会为应用程序增加直接价值。

开发人员不应在每个应用程序中编写相同的基本代码，而应该为他们正在构建的应用程序添加功能和差异化特性。这些特性可能意味着业务兴隆与初创公司失败之间的区别。随着对象关系映射器的出现，数据访问本质上已是一个已解决的问题，编写数据访问代码不应减损更有影响力的工作。

## 对象关系映射器

.NET 中`对象关系映射`框架（通常称为 ORM）的可用性通过为开发人员管理大部分创建、读取、更新和删除 (CRUD) 数据访问任务，极大地增强了数据访问能力。开发人员在 .NET 对象和关系数据库之间创建映射，而 ORM 则管理连接、查询生成、更改跟踪和数据持久化。这使得开发人员可以专注于应用程序的业务需求。

### 注意

重要的是要记住，ORM 并非骑着彩虹而来的神奇独角兽。每个决策都涉及权衡。ORM 减少了开发人员创建数据访问层的工作量，但如果使用不当，也可能引入性能和扩展性问题。将 ORM 用于 CRUD 操作，并将数据库的强大功能用于基于集合的操作。

微软在 ORM 领域的代表是`Entity Framework`（或简称为`EF`）。它随 .NET 3.5 Service Pack 1 一起推出，初始版本饱受诟病，包括 .NET 社区一些直言不讳的社区领袖投出的（现在）臭名昭著的“不信任票”。该版本确实存在一些粗糙之处，但随后的每个新版本，EF 都得到了显著改进。完整 .NET Framework 的当前版本是 EF 6.1.3，并在整个 .NET 开发者社区中成功使用。

如第一章所述，Entity Framework Core（通常称为 EF Core）是对 Entity Framework 6 的完全重写。它构建在 .NET Core 框架之上，使 EF Core 能够在多个平台上运行。重写 EF Core 使团队能够为 EF Core 添加无法在 EF 6 中合理实现的新功能和性能改进。

从头开始重新创建整个框架需要仔细审视哪些功能将在新框架中得到支持，哪些功能将被舍弃。EF 6 中未包含在 EF Core 中（并且不太可能添加）的功能之一是对实体设计器的支持。EF Core 仅支持 Code First 开发范式。如果您当前正在使用 Code First，则可以安全地忽略前一句。

### 注意

EF Core 既可以与现有数据库一起使用，也可以与空白和/或新数据库一起使用。这两种机制都称为“`code first`”，这可能不是最好的名称。实体类和派生的`DbContext`可以从现有数据库搭建，也可以从实体类创建和更新数据库。

当 .NET Core 及相关框架（包括 ASP.NET Core 和 EF Core）于 2016 年 6 月首次发布时，EF Core 因其功能列表短小且与 EF 6 相比缺少大量功能而受到了相当多的批评。*当时发布*的功能是可靠的，并且性能明显优于其 EF 6.x 对应版本，但如果您的应用程序需要任何缺失的功能，那时 EF Core 就不是一个可选项。

随着每个版本的发布，EF Core 都增加了更多 EF 6 中已有的功能，以及 EF 6 中从未有过的全新功能。2.1 版本显著缩短了 EF Core（与 EF 6 相比）所缺少的基本功能列表。事实上，对于大多数项目而言，EF Core 已具备您所需的一切。

### 注意

EF Core 2.2 发布的一项重大新功能是对空间数据的支持。虽然本书使用的是 2.1 版本，但所有示例均可在 2.2 版本上运行。如果你需要空间数据支持，我建议你在阅读本书时使用 2.2 版本。

EF Core 除了支持 .NET Core 之外，也支持完整的 .NET 框架。这使得完整的 .NET 框架应用程序（如 ASP.NET MVC、ASP.NET WebAPI 和 Windows Presentation Foundation）能够利用 EF Core 的改进。即使在同一解决方案中使用了 EF 6 也是如此。

### 注意

仅用三章内容远不足以涵盖整个 Entity Framework Core，本书也无意成为 EF Core 的详尽参考。但它涵盖了大多数（如果不是全部）业务线应用程序所需的内容，并包含了你需要了解的知识，以便在你的项目中有效使用 EF Core。

## Entity Framework Core 的组件

EF Core 有五个主要组件，详情如下：

*   `DbContext`/`DbContextOptions`

*   `ChangeTracker`

*   `DbSet<T>`/`DbQuery<T>`

*   Entities

*   Database Providers

### DbContext/DbContextOptions

`DbContext` 是 EF Core 的核心。它代表与数据库的一个会话，是持有 `DbSet<T>` 和 `DbQuery<T>` 集合实例以及 `ChangeTracker` 的中央控制器。派生的 `DbContext` 类通过 `DbContextOptions` 的实例进行配置。

#### DbContext 类

`DbContext` 不直接使用，而是通过继承 `DbContext` 类的类来使用。映射到数据库的实体作为 `DbSet<T>` 和 `DbQuery<T>` 属性添加到派生类中。`OnModelCreating` 方法用于进一步定义实体与数据库之间的映射。

`SaveChanges` 方法在一个隐式事务中将所有更改持久化到数据库。表 2-1 和 2-2 列出了本书中使用的 `DbContext` 的一些常用属性和方法。

表 2-2

`DbContext` 公开的部分方法

| **DbContext 方法** | **定义** |
| --- | --- |
| `Entry`/`Entry<TEntity>` | 提供对实体的更改跟踪信息和操作（例如更改 `EntityState`）的访问。也可以对未跟踪的实体调用此方法，以将其状态更改为已跟踪。 |
| `SaveChanges`/`SaveChangesAsync` | 将所有实体更改保存到数据库，并返回受影响的记录数。 |
| `OnConfiguring` | 用于创建或修改上下文选项的生成器。每次创建 `DbContext` 实例时执行。**注意：** 建议不要使用此方法，而应使用 `DbContextOptions` 在运行时配置上下文，并在设计时使用 `IDesignTimeDbContextFactory` 的实例。 |
| `OnModelCreating` | 在模型初始化之后、最终确定之前调用。Fluent API 的方法放置在此方法中，以最终确定模型的形状。 |

表 2-1

`DbContext` 公开的部分属性

| **DbContext 属性** | **定义** |
| --- | --- |
| `Database` | 提供对数据库相关信息和功能的访问，包括执行 SQL 语句。 |
| `Model` | 关于实体形状、实体间关系以及它们如何映射到数据库的元数据。**注意：** 通常不直接与此属性交互。 |
| `ChangeTracker` | 提供对此上下文正在跟踪的实体实例的信息和操作的访问。 |
| `DbSet<T>` | 用于查询和保存应用程序实体的实例。针对 `DbSet<T>` 属性的语言集成查询 (LINQ) 会被转换为 SQL 查询。**注意：** 这些作为自定义属性添加到你的 `DbContext` 中。例如：`public DbSet<Category> Categories {get;set;}`。 |
| `DbQuery<T>` | 用于使用非表源（例如视图）从数据库查询数据。 |

#### DbContextOptions 类

`DbContextOptions` 类配置派生 `DbContext` 类的实例，并通过构造函数注入注入到派生 `DbContext` 类中。这些选项是使用 `DbContextOptionsBuilder` 创建的，因为 `DbContextOptions` 不应在代码中直接构造。

### ChangeTracker

更改跟踪器监视派生 `DbContext` 上 `DbSet<T>` 属性中的实体。当执行 `SaveChanges` 时，已添加、删除或更改的项目会报告给 `DbContext`，以便执行正确的 SQL 语句来持久化数据。

`ChangeTracker` 使用 `EntityState` 来跟踪 `DbSet<T>` 属性中实体的状态。实体的不同状态列于表 2-3 中。

表 2-3

### 实体状态

| 实体状态 | 定义 |
| --- | --- |
| `Added` | 实体正在被跟踪，但数据库中尚不存在。 |
| `Deleted` | 实体正在被跟踪，并标记为从数据库中删除。 |
| `Detached` | 上下文未跟踪该实体。 |
| `Modified` | 条目正在被跟踪，并且已被更改。 |
| `Unchanged` | 实体正在被跟踪，存在于数据库中，且未被修改。 |

### `DbSet<T>` 和 `DbQuery<T>` 集合类型

`DbSet<T>` 和 `DbQuery<T>` 是 EF Core 使用的专用集合，用于保存映射到数据库的实体实例。`DbSet<T>` 用于读/写操作，`DbQuery<T>` 用于只读操作。

#### `DbSet<T>` 集合类型

每个可以更新的模型集合都由 `DbContext` 类中的 `DbSet<T>` 专用集合属性表示。每个 `DbSet<T>` 属性包含上下文中跟踪的所有同类实体（例如 `Category` 记录），并公开从数据库获取数据以及将数据持久化回数据库的方法。

数据检索通过 LINQ 查询完成，这些查询被转换为 SQL 然后在数据库上执行。添加到集合或从集合中移除的数据，以及修改过的数据，只有在执行派生 `DbContext` 上的 `SaveChanges` 方法后才会持久化到数据库。

放置在 `DbSet<T>` 集合中的实体必须定义主键（简单或复合）。表 2-4 列出了此数据访问层中使用的 `DbSet<T>` 上可用的一些方法。

表 2-4

### `DbSet<T>` 公开的部分方法

| `DbSet<T>` 方法 | 定义 |
| --- | --- |
| `Add/AddRange` | 开始以 `Added` 状态跟踪实体。调用 `SaveChanges` 时将添加项目。也提供异步版本。 |
| `Find` | 按主键在 `ChangeTracker` 中搜索实体。如果未找到，则查询数据存储以获取该对象。也提供异步版本。 |
| `Update/UpdateRange` | 开始以 `Modified` 状态跟踪实体。调用 `SaveChanges` 时将更新项目。也提供异步版本。 |
| `Remove/Remove` | 开始以 `Deleted` 状态跟踪实体。调用 `SaveChanges` 时将移除项目。也提供异步版本。 |
| `Attach/AttachRange` | 开始以 `Unchanged` 状态跟踪实体。调用 `SaveChanges` 时不会执行任何操作。也提供异步版本。 |

### 注意

表 2-4 中的所有方法除了可以在 `DbSet<T>` 属性上调用外，也可以直接在派生的 `DbContext` 类上调用。我个人偏好仅使用 `DbSet<T>` 属性公开的方法，因为这样代码更易于阅读和维护。

#### `DbQuery<T>` 集合类型

`DbQuery<T>` 是在 EF Core 2.1 中新增的，用于直接查询数据库，其数据源可以是表以外的对象，例如视图和存储过程。使用 `DbQuery<T>` 时，解除了需要主键的限制，这使得该集合类型非常适合只读场景。

### 实体

实体是简单的 POCO（Plain Old C# Objects，普通旧式 C# 对象），通过约定、属性和/或 `OnModelCreating` 方法中的代码映射到数据库。每个实体通过 `DbSet<T>` 或 `DbQuery<T>` 属性添加到 `DbContext`。实体通过导航属性相互关联，这些导航属性在数据库模型中会成为外键。

继承类和拥有类（EF Core 2.1 中的新特性）在映射到数据库时，会被合并到单个表中。这被称为每个层次结构一张表（table-per-hierarchy）模式。

#### 实体配置

EF Core 中的实体是映射到数据库表的 C# 类。映射关系通过内置约定、C# 属性（称为数据注解）以及 `SpyStoreContext OnModelCreating` 方法中的 C# 代码来定义。后者被称为 Fluent API。

##### 约定

EF Core 内置了许多约定，用于定义实体与表之间的映射关系。它们基于名称和数据类型等条件，减少了所需的手动配置量。然而，需要了解的约定很多，这可能会引发问题。如果未能理解所有约定，可能会导致混淆甚至错误。

关于主键字段的约定就是一个例子。主键约定会在你的实体拥有名为 `Id` 或 `<类名>Id`（例如，名为 `Customer` 的类中的 `CustomerId`）的字段时，为表创建主键。对于 SQL Server，如果属性的数据类型是 `int` 或 `GUID`，则在添加新记录时，值将由服务器生成。每个数据库提供程序对此约定也有各自的变体。

虽然约定可能很有用，但一个项目中的“秘方”越多，出现问题的可能性就越大。常见的做法（也是本书采用的做法）是，不单纯依赖约定，而是通过使用数据注解和/或 Fluent API 来显式定义实体。

##### 数据注解

数据注解以 .NET 属性的形式应用，用于将实体显式映射到表，将属性映射到列和键（主键和外键）。数据注解的优先级高于约定，并会覆盖任何冲突。表 2-5 列出了 EF Core 中一些更常用的数据注解。

表 2-5

### EF Core 支持的部分数据注解

| 数据注解 | 定义 |
| --- | --- |
| `Table` | 定义实体的架构和表名 |
| `Column` | 定义模型属性的列名 |
| `Key` | 定义模型的主键。键字段隐式地也是 `[Required]`。 |
| `Required` | 将属性声明为数据库中不可为 null |
| `ForeignKey` | 声明用作导航属性外键的属性 |
| `InverseProperty` | 声明关系另一端的导航属性 |
| `MaxLength` | 指定字符串属性的最大长度 |
| `TimeStamp` | 在 SQL Server 中将类型声明为 `rowversion`，并为涉及该实体的数据库操作添加并发检查 |
| `DatabaseGenerated` | 指定字段是否由数据库生成。接受 `Computed`、`Identity` 或 `None` 的 `DatabaseGeneratedOption` 值 |
| `NotMapped` | 将属性或类排除在数据库字段和表之外 |
| `DataType` | 提供比固有数据类型更具体的字段定义 |

##### Fluent API

Fluent API 通过 C# 代码配置应用程序实体。这些方法由 `DbContext OnModelCreating` 方法中可用的 `ModelBuilder` 实例公开。Fluent API 是最强大的配置方法，会覆盖任何冲突的数据注解或约定。某些配置选项（如复合键和索引）只能使用 Fluent API。

##### 导航属性和外键

*导航属性*表示模型类如何相互关联，并允许代码遍历对象模型。在数据库端，导航属性被转换为表之间的外键关系。EF Core 直接支持一对一和一对多关系。如果在两个表之间使用联接实体，则支持多对多关系。

要创建一对多关系，“一”方的类会添加一个子对象的 `List<T>`。“多”方的类会添加一个父类型的属性，以及一个与父类型主键类型相同的属性。例如，名为 `Blogs` 的表与名为 `Posts` 的表存在一对多关系。

`Blog` 和 `Post` 类的相关属性如清单 2-1 所示。

```
public class Blog
{
    [Key]
    public int Id {get; set;}
    // 为简洁起见省略
    // 指向子 Post 记录的导航属性
    [InverseProperty(nameof(Post.Blog))]
    public List<Post> Posts {get; set;}
}

public class Post
{
    // 为简洁起见省略
    public int BlogId {get;set;}
    // 指向父 Blog 记录的导航属性
    [ForeignKey(nameof(BlogId))]
    public Blog Blog {get; set;}
}
```
清单 2-1

`Blog` 和 `Post` 导航属性

### 注意

由于属性和类型符合一对多关系的约定，这些数据注解并非必需，但我总是添加它们以保持清晰。

如果外键属性（上例中的 `Post.BlogId`）不是可为 null 的类型，则删除父记录会同时删除子记录（级联删除）。如果它是可为 null 的类型（例如 `int?`），则删除父记录时不会删除子记录。

### 注意

有关构建关系（包括一对一和多对多）的更多信息，请参阅以下 URL 的帮助文档：[`https://docs.microsoft.com/zh-cn/ef/core/modeling/relationships`](https://docs.microsoft.com/zh-cn/ef/core/modeling/relationships)。

### 数据库提供程序

EF Core 使用提供程序模型来支持不同的数据库。每个提供程序必须实现基本功能，但也可以添加特定于数据库的功能。受支持的提供程序列表（包括免费和商业版本）随着每个版本发布而增长。当前支持的提供程序可以在此处找到：[`https://docs.microsoft.com/zh-cn/ef/core/providers/`](https://docs.microsoft.com/zh-cn/ef/core/providers/)。

### 注意

在撰写本文时，仍然没有免费的 Oracle 提供程序。EF Core 团队开发了一个概念验证来证明这是可行的，但它不能用于生产代码。Oracle 曾表示将在 2018 年发布一个提供程序，但最终只发布了一个测试版。

## 查询执行

数据检索查询是使用 `DbSet<T>` LINQ 方法（或 `FromSql` 方法）创建的。LINQ 查询由数据库提供程序的 LINQ 转换引擎转换为特定于数据库的语言（例如 T-SQL），并在服务器端执行。多记录（或潜在多记录）LINQ 查询直到对查询进行迭代（例如，使用 `foreach`）或将其绑定到控件进行显示（如数据网格）时才会执行。这种延迟执行允许在代码中构建查询，而不会因与数据库的频繁通信而出现性能问题。

单记录查询（例如使用 `FirstOrDefault` 时）在调用该操作（例如 `FirstOrDefault`）时立即执行，而创建、更新和删除语句则在执行 `DbContext.SaveChanges` 方法时立即执行。

### 混合客户端-服务器评估

EF Core 引入了混合执行服务器端和客户端代码的能力。这允许在无法转换为特定数据库语言的 LINQ 语句中使用 C# 函数。混合使用服务器端和客户端语句时必须谨慎，因为执行顺序可能会对性能产生重大影响。

例如，如果 LINQ 查询中的第一个语句是客户端函数调用，那么表中的所有记录都将被传回客户端以便执行该函数。之后，即使后续调用可以转换为 SQL，其余的 LINQ 语句也会作为 LINQ to Objects 在客户端执行，而不是在服务器端执行。对于大型表，这会严重影响应用程序的性能。

当发生混合客户端-服务器评估时，EF Core 会发出警告。默认情况下，此警告不会向用户显示。我建议你禁用混合客户端和服务器评估的能力；然而，目前还没有实现这一点的机制。你能做的最好的事情是配置 `DbContext`，使其在发出警告时抛出异常。

### 跟踪查询与非跟踪查询

当从数据库读取数据到 `DbSet<T>` 时，实体默认会被更改跟踪器跟踪。这通常是你在应用程序中想要的。但是，有时你可能需要从数据库获取一些数据，但又不希望它们被更改跟踪器跟踪。原因可能是出于性能考虑（跟踪大量记录的原始值和当前值会增加内存压力），或者你可能知道这些记录永远不会被需要该数据的应用程序部分更改。

要将数据加载到 `DbSet<T>` 中而不将其添加到更改跟踪器，请在 LINQ 语句中添加 `AsNoTracking`。这会指示 EF Core 检索数据，但不将其添加到 `ChangeTracker` 中。

## 值得注意的 EF Core 功能

每个版本为 EF Core 添加的功能列表都很庞大，并且 EF 6 的许多功能现在已在 EF Core 中复制。虽然本书没有足够的篇幅涵盖 EF Core 的所有内容，但以下部分将介绍一些更有益的功能（排名不分先后）。括号内是引入该功能的 EF Core 版本。

### 事务支持 (1.0)

`SaveChanges` 方法隐式地将所有更改包装在单个数据库事务中（如果数据库支持事务）。如果其中一个语句失败，则在 `SaveChanges` 调用范围内执行的所有语句都将回滚。还支持显式创建的事务以及 `DbContext` 实例之间的事务共享。

EF Core 2.1 增加了对 `System.Transactions` 命名空间中其他项（如 `TransactionScope`）的支持。

### 并发检查 (1.0)

当两个独立的进程（用户或系统）试图大致同时更新同一条记录时，就会出现并发问题。例如，用户 1 和用户 2 都获取了客户 A 的数据。用户 1 更新了地址并保存了更改。用户 2 更新了信用评级并试图保存同一条记录。如果用户 2 的保存成功，则用户 1 的更改将被还原，因为地址是在用户 2 检索记录后被更改的。另一种选择是让用户 2 的保存失败，在这种情况下，用户 1 的更改得以保留，但用户 2 的更改则不会。

如何处理这种情况取决于应用程序的需求。解决方案包括什么都不做（第二次更新覆盖第一次）、乐观并发（第二次更新失败），以及更复杂的解决方案，例如检查单个字段。除了选择什么都不做（普遍认为这是一个糟糕的编程思路）之外，开发人员需要知道何时出现并发问题，以便正确编码。

幸运的是，许多现代数据库都提供了工具来帮助开发团队处理并发问题。SQL Server 有一个名为 `timestamp` 的内置数据类型，它是 `rowversion` 的同义词。如果某列被定义为 `timestamp` 数据类型，那么当一条记录添加到数据库时，该列的值由 SQL Server 创建；当一条记录更新时，该列的值也会被更新。该值几乎可以保证是唯一的，并由 SQL Server 控制。

EF Core 可以通过在实体上实现一个 `Timestamp` 属性（在 C# 中表示为 `byte[]`）来利用 SQL Server 的 `timestamp` 数据类型。使用 `Timestamp` 属性或 Fluent API 指定的实体属性，在更新或删除记录时会被添加到 `where` 子句中。生成的 SQL 不仅使用主键值，还会将 `timestamp` 属性的值添加到 `where` 子句中。这将结果限制为主键和 `timestamp` 值都匹配的那些记录。如果另一个用户（或系统）已经更新了该记录，则 `timestamp` 值将不匹配，因为 SQL Server 已经更新了该列的值，并且 `update` 或 `delete` 语句将不会影响任何记录。

当调用 `SaveChanges` 影响的记录数与 `ChangeTracker` 预期更改的记录数不同时，EF Core 会抛出 `DbUpdateConcurrencyException` 并将整个事务回滚。`DbUpdateConcurrencyException` 包含所有未持久化的记录的信息，包括原始值（从数据库加载实体时的值）和当前值（用户/系统更新后的值）。还有一个方法可以获取当前数据库值（这需要再次调用服务器）。有了这些丰富的信息，开发人员就可以根据应用程序的需要处理并发错误。

### 连接弹性 (1.1)

瞬态连接错误很难调试，更难重现。幸运的是，许多数据库提供程序都内置了针对网络连接故障的重试机制，EF Core 可以利用这些机制。对于 SQL Server，`SqlServerRetryingExecutionStrategy` 会捕获与连接相关的错误（由 SQL Server 团队定义），如果通过 `DbContextOptions` 在派生的 `DbContext` 上启用，EF Core 会自动重试该操作，直到达到最大重试次数限制。最大重试次数和重试之间的时间限制可以根据应用程序的要求进行配置。如果在操作完成前达到重试限制，EF Core 将通过抛出 `RetryLimitExceededException` 来通知应用程序连接问题。当开发人员处理此异常时，可以将相关信息传递给用户，从而提供更好的体验。

### 预先加载 (1.0)

预先加载是指在一个数据库调用中从多个表加载相关记录。这类似于在 T-SQL 中创建将两个或多个表通过连接关联起来的查询。当实体具有导航属性并且这些属性在 LINQ 查询中使用时，转换引擎会使用连接从相关表中获取数据并加载相应的实体。这比执行一个查询从一个表中获取数据，然后为每个相关表运行额外查询要高效得多。

`Include` 和 `ThenInclude` 方法用于遍历 LINQ 查询中的导航属性。如果某些相关记录已被 EF Core 跟踪，则实体实例将连接到相关记录，而不会创建重复实例。

### 注意

延迟加载已在 2.1 版本中重新引入 EF Core。应谨慎使用延迟加载，因为它可能导致应用程序性能下降。因此，与 EF 6（默认启用）不同，EF Core 中默认禁用了延迟加载。

### 显式加载 (1.1)

显式加载是指在核心对象加载完成后，沿着导航属性加载数据。此过程涉及执行额外的数据库调用来获取相关数据。如果你的应用程序需要根据某些用户操作有选择地获取相关记录，而不是拉取所有相关记录，这会非常有用。

### 全局查询过滤器 (2.0)

全局查询过滤器允许将标准的 `where` 子句添加到所有 LINQ 查询中。例如，一种常见的数据库设计模式是使用软删除而非硬删除。在表中添加一个字段来指示记录的删除状态。如果记录被“删除”，则该值设置为 true（或 1），但不会从数据库中移除。这被称为软删除。

为了在常规操作中过滤掉软删除的记录，每个 `where` 子句（包括 `select`、`update` 和 `delete`）都必须检查此字段的值。记住在每个查询的每个 `where` 子句中包含此过滤器，即使不麻烦，也可能非常耗时。

全局查询过滤器是模型级别的过滤器，应用于涉及该模型的所有查询。对于前面描述的软删除示例，你在模型类上设置一个过滤器以排除软删除的记录。EF Core 创建的涉及这些模型的任何查询（即使是在将实体作为相关记录急切加载到另一个实体时）都将应用该过滤器。你不再需要记住在每个查询中都包含 where 子句。

如果你需要查看被过滤掉的记录，请在 LINQ 查询中添加 `IgnoreQueryFilters`，这将禁用该 LINQ 查询中所有模型的全局查询过滤器。

## 使用 LINQ 的原始 SQL 查询 (1.0)

有时，为复杂查询编写正确的 LINQ 语句可能比直接编写 SQL 更困难。幸运的是，EF Core 提供了一种机制，允许在 `DbSet<T>` 上执行原始 SQL 语句。`FromSql` 方法接受一个字符串，该字符串成为 LINQ 查询的基础。此查询在服务器端执行。

如果 `FromSql` 方法中的语句是非终止的（例如，既不是存储过程、用户定义函数，也不以分号结尾），则可以向查询中添加其他 LINQ 语句。其他 LINQ 语句，例如 `Include`、`OrderBy` 或 `Where` 子句，将与原始的 `FromSql` 调用结合，整个查询在服务器端执行。

### 使用 FromSql 和 ExecuteSqlCommand 进行字符串插值 (2.0)

从 EF Core 2.0 版本开始，当 C# 字符串插值与 LINQ 一起使用时，插值字符串中的 C# 变量会被转换为 SQL 参数。这对于安全性来说是一个很好的补充，因为所有原始查询都应该参数化，以帮助防止 SQL 注入攻击。这也可能对你较旧的 EF Core 代码造成重大更改，具体取决于 C# 字符串插值的使用方式，正如本书前一版本的读者在数据初始化器代码示例中断时发现的那样。

## 语句批处理 (1.0)

与 EF 6 不同，EF Core 通过批量执行语句显著提高了保存更改到数据库时的性能，而 EF 6 会为每个持久化的更改创建单独的查询。在数据库和 Web 服务器物理上相邻且服务器成本已沉没的传统数据中心中，这无关紧要。然而，许多云服务的成本模型可能基于事务数量而非事务大小。每次调用 `SaveChanges` 时发送那么多小事务可能会成本高昂。即使成本不是问题，通过网络在单独往返中发送所有更改也可能导致严重的性能问题。

EF Core 使用表值参数对 create、update 和 delete 语句进行批处理。批处理的数量取决于多种因素，包括更改数量、表和数据的大小等等。批处理大小也可以通过 `DbContextOptions` 进行配置，但建议在大多数（如果不是全部）情况下让 EF Core 自行计算批处理大小。

## 自有对象类型 (2.1)

使用 C# 类作为实体的属性来为另一个实体定义属性集合，这一功能最初在 2.0 版本中引入，但在 2.1 版本中变得更加实用。当标记有 `[Owned]` 属性的类型作为实体的属性添加时，EF Core 会将 `[Owned]` 实体类中的所有属性添加到拥有实体中。这增加了 C# 代码重用的可能性。

自有类型的默认列名将格式化为 `OwnedTypeName_OwnedPropertyName`（例如，`Details_Description`）。可以使用 Fluent API 更改默认名称。

## 附加新实体和现有实体 (2.0)

只要实体支持生成的键，EF Core 就支持将新实体和现有实体的混合体添加到 `ChangeTracker` 中。当通过调用 `DbSet<T>.Attach` 添加对象图（直接添加到 `DbSet<T>` 的对象以及通过导航属性引用的实体）时，具有键值的实体被标记为 `Unchanged`，而没有键值的实体被标记为 `Added`。当通过调用 `DbSet<T>.Update` 添加对象图时，具有键值的实体被标记为 `Modified` 而不是 `Unchanged`。

## 数据库函数映射 (2.0)

SQL Server 标量用户定义函数 (UDF) 可以映射到 C# 方法，类似于将实体映射到数据库表。然后可以在 LINQ 查询中使用映射的 C# 方法；该函数会被转换为 SQL，并在服务器端执行。

## EF Core 迁移

当派生 `DbContext` 中包含的实体（以及通过所含实体的导航属性可访问的任何实体）发生更改时，需要将这些更改转换为适当的 SQL 数据定义语言 (DDL) 语句并部署到数据库。使用 EF Core 时，这是通过使用 EF Core 迁移来完成的。EF Core 迁移系统支持直接将更改部署到数据库，以及创建用于手动执行的 SQL 脚本。

每次迁移都会创建必要的 DDL 来更新数据库以匹配当前模型状态，并且仅包含自上次迁移以来的更改。这保持了迁移的小型化，并要求按顺序执行迁移。迁移设计器包含整个对象模型状态，包括迁移本身。为了确定发生了什么变化，EF Core 将所有可访问的实体与其先前状态（在先前迁移中定义）进行比较。除了更新数据库所需的代码外，每次迁移还包含撤销更改并将数据库恢复到先前迁移所代表状态的代码。

除了迁移文件及其设计器之外，还会在第一次迁移时创建另一个文件，并在每次后续迁移时维护该文件。此文件名为 `<ContextName>ModelShapshot`，包含该上下文中项目中所有迁移的累积 DDL。当从项目中删除迁移时，`<ContextName>ModelShapshot.cs` 代码会回滚到上一个迁移。因此，应仅使用 EF Core 命令删除迁移，而不要直接从项目中删除。

创建迁移只是该过程的第一部分。第二步是针对目标数据库执行更改，可以直接使用迁移，也可以使用从迁移创建的 SQL 脚本。要回滚迁移，只需执行先前的迁移即可。这会将任何后续迁移回滚到正在应用的迁移。

EF Core 在目标数据库中一个名为 `__EFMigrationsHistory` 的表中跟踪已执行的迁移。当执行迁移时，迁移的名称会添加到该表中。当回滚迁移时，包含该名称的行会从表中删除。

## EF Core CLI 命令

EF Core 工具包含三个主要命令，如表 2-6 所示。每个主要命令都有额外的子命令。与 .NET Core 命令一样，每个命令都有一个丰富的帮助系统，可以通过在命令后输入 `-h` 来访问。

表 2-6 EF Core 工具命令

| 数据注解 | 定义 |
| --- | --- |
| `Database` | 用于管理数据库的命令。子命令包括 `drop` 和 `update`。 |
| `DbContext` | 用于管理 `DbContext` 类型的命令。子命令包括 `scaffold`、`list` 和 `info`。 |
| `Migrations` | 用于管理迁移的命令。子命令包括 `add`、`list`、`remove` 和 `script`。 |

EF Core 命令在 .NET Core 项目文件（而非解决方案文件）上执行。目标项目需要引用 EF Core 工具 NuGet 包 `Microsoft.EntityFrameworkCore.Design` 或 `Microsoft.AspNetCore.App` 元包。

### 注意

`Microsoft.AspNetCore.App` 元包引用了 EF Core 和 EF Core SQL Server 包。这在 .NET Core 3 中发生了变化，届时将不会引用任何 EF Core 包，并且需要显式引用。

这些命令对位于运行命令的同一目录中的项目文件进行操作，或者如果通过命令行选项引用，则对其他目录中的项目文件进行操作。

许多 EF Core 命令需要一个派生的 `DbContext` 类的实例才能运行。如果目标项目中只有一个派生的 `DbContext`，则会自动使用该类的实例。如果项目中有多个派生的 `DbContext`，则必须使用命令行选项指定要使用的类。如果在作用域内可以找到实现 `IDesignTimeDbContextFactory<TContext>` 接口的类的实例，则将使用该实例实例化派生的 `DbContext` 类。如果工具找不到，则将使用派生上下文的无参数构造函数实例化上下文。如果两者都不存在，命令将失败。

### 注意

Visual Studio 2017/2019 中没有用于执行 EF Core 命令的图形支持。必须通过包管理器控制台或命令提示符执行命令。

### 数据库命令

数据库命令用于删除或更新数据库。`drop` 命令删除数据库（如果存在）。`update` 命令使用迁移更新数据库。

#### 数据更新命令

`update` 命令接受一个参数（迁移名称）和几个参数，所有参数都是可选的。如果在没有迁移名称的情况下执行该命令，则该命令会将数据库更新到最新的迁移，并在必要时创建数据库。如果指定了迁移名称，则数据库将更新到该迁移。所有尚未应用的先前迁移也将被应用。随着迁移的应用，它们的名称会存储在 `__EFMigrationsHistory` 表中。

如果指定的迁移早于其他已应用的迁移，则所有后续迁移都将被回滚。如果传入 0（零）作为指定的迁移，则所有迁移都将被还原，留下一个空数据库（`__EFMigrationsHistory` 表除外）。

可选参数设置上下文、项目或启动项目等选项。

### DbContext 命令

`DbContext` 命令 `list` 和 `info` 对项目中的派生 `DbContext` 类进行操作。`info` 命令提供有关指定派生 `DbContext` 类的详细信息，包括连接字符串、提供程序名称、数据库名称和数据源。`list` 命令列出项目中找到的任何派生 `DbContext` 类的完整名称。`scaffold` 命令用于对现有数据库进行反向工程。

#### DbContext Scaffold 命令

`scaffold` 命令从现有数据库创建 C# 类（派生的 `DbContext` 和实体），并包含数据注解和 Fluent API 命令。有两个必需的参数：数据库连接字符串和完全限定的提供程序（例如 `Microsoft.EntityFrameworkCore.SqlServer`）。可用的选项包括选择特定的架构和表、创建的上下文类名称、输出目录等等。

### 迁移命令

`migrations` 命令用于添加、删除、列出和编写迁移脚本。`add` 命令根据先前迁移的更改创建新的迁移。`remove` 命令首先检查项目中最后的迁移是否已应用到数据库，如果没有，则删除迁移文件及其设计器，然后将快照类回滚到上一个迁移。`list` 命令列出项目中的所有迁移。

`script` 命令根据指定的迁移创建 SQL 脚本。该命令接受两个命名的迁移：`from` 和 `to`。如果没有指定迁移，则创建的脚本将是所有迁移的累积总和。如果提供了命名的迁移，则脚本将包含这两个迁移之间的更改（包括这两个迁移）。运行该脚本也会更新 `__EFMigrationsHistory` 表。

## 选择你的 SQL Server 数据库选项

在单台机器上开发 .NET Core 应用程序时，你可以选择使用哪种类型的 SQL Server 实例，包括 LocalDb、SQL Server Express、完整版 SQL Server（Developer、Standard 或 Enterprise），或者运行 SQL Server 的 Docker 容器。使用哪种方案取决于你的典型工作流程和开发机器的性能。本书使用在 Docker 容器中运行的 SQL Server，因为它能为你提供最大的灵活性。请随意使用你最熟悉的方案，或者你开发机器上已经配置好的方案。本书中使用的连接字符串设置为连接到在 Docker 容器中运行的 SQL Server。如果你从以下列表中选择其他选项，请确保相应地更新你的连接字符串。

### 注意

我强烈建议使用安装在本地机器上的实例，这样你可以在不依赖数据库环境的情况下完成示例操作。

### LocalDb

LocalDb 是 SQL Server Express 版的一个特殊版本，随 Visual Studio 2017/2019 一起安装。它是 SQL Server Express 的一个专用版本，仅在 Windows 环境中运行。根据你安装 Visual Studio 的时间（或者你是否从 Microsoft.com 网站安装了 LocalDb），你的机器将安装 SQL Server 2016（版本 13）或 SQL Server 2017（版本 14）。LocalDb 使用 Windows 身份验证，作为当前 Windows 用户，你对数据库实例拥有完全访问权限。

LocalDb 的默认连接字符串是 `(localdb)\mssqllocaldb`。要找出你安装的是哪个版本，请打开 SQL Server Management Studio，连接到该实例，然后打开一个新的查询窗口。当你运行以下命令时，结果网格将显示 SQL Server 引擎的版本：

```sql
Select @@version
```

查询结果网格将显示 Microsoft SQL Server 2016 或 Microsoft SQL Server 2017 作为字符串的第一部分。出于这些目的，你可以忽略字符串值的其余部分。

#### LocalDb 2016

如果你想使用 LocalDb 并且安装了版本 13（SQL Server 2016），请使用以下连接字符串（全部在一行内）：

```
Server=(localdb)\mssqllocaldb;Database=SpyStore21;Trusted_Connection=True;MultipleActiveResultSets=true;
```

#### LocalDb 2017

如果你想使用 LocalDb 并且安装了版本 14（SQL Server 2017），则存在一个问题（在撰写本文时）。EF Core 命令和 SQL Server 提供程序尝试在受限目录中为 SQL Server 2017 数据库创建 LocalDb。交互式用户将能够创建数据库（例如，使用 SQL Server Management Studio），但在使用命令行时会失败。如果你安装的是这个版本，我建议使用其他选项（如 Docker），但有一个变通方法。将设置连接字符串的行更新为以下代码（连接字符串必须在一行内）：

```csharp
var path = Environment.GetEnvironmentVariable("APPDATA");
var connectionString =
$@"Data Source=(localdb)\mssqllocaldb2017;Initial Catalog=SpyStore21;Trusted_Connection=True;MultipleActiveResultSets=true;AttachDbFileName={path}\SpyStore21.mdf;";
```

### SQL Server Express、Developer、Standard 或 Enterprise

如果你的工作站上已经安装了 Express、Developer、Standard 或 Enterprise，请随意使用该实例来运行本书中的代码。确保更新连接字符串，以正确表示你的数据库的服务器、实例和安全选项。

### Docker

Docker 是一种容器化技术，支持 Windows、MacOS 和 Linux。Docker Desktop Community Edition 是免费使用的，可以从 [`www.docker.com/get-started`](https://www.docker.com/get-started) 为你的操作系统安装。在安装和配置 Docker 时，请确保选择 Linux 容器（而不是 Windows 容器）。要开始使用，你需要从 DockerHub 拉取 SQL Server 镜像。

### 注意

Docker 镜像类似于类定义，而 Docker 容器则类似于该类定义的一个实例。

要获取 Linux 版 SQL Server 2017 的最新镜像，请使用以下命令从 DockerHub 拉取：

```bash
docker pull mcr.microsoft.com/mssql/server:2017-latest
```

要基于该镜像创建并运行一个容器，请输入以下命令（全部在一行内）：

```bash
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -e "MSSQL_PID=Express" -p 5433:1433 --name SpyStore21 -d mcr.microsoft.com/mssql/server:2017-latest
```

### 注意

在 Windows 上，使用双引号（"）。在 Mac 和 Linux 上，使用单引号（'）。

这里有三个环境变量。前两个（`-e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd"`）是必需的。如果你决定使用不同的密码，请确保在后续章节中遇到连接字符串时进行更新。第三个环境变量（`-e "MSSQL_PID=Express"`）将实例设置为使用 SQL Server Express 版。将实例设置为使用 Express 版是可选的，但这会为你的容器创建一个稍小的占用空间。

`-p 5433:1433` 参数将容器端口 1433（SQL Server 的默认端口）映射到主机端口 5433。这可以防止与你机器上可能已有的实例发生冲突。`–name SpyStore21` 参数设置容器的名称，最后一个参数指示使用哪个镜像来创建容器（并且与你上一步从 DockerHub 拉取的镜像相同）。

要确认容器已启动并正在运行，请执行以下命令：

```bash
docker ps -all
```

你应该会看到类似于以下的输出（为了本书的可读性进行了换行）：

```
CONTAINER ID IMAGE
9134b876f1b7 mcr.microsoft.com/mssql/server:2017-latest
COMMAND                  CREATED     STATUS
"/opt/mssql/bin/sqls..." 4 hours ago Up 4 hours
PORTS                    NAMES
0.0.0.0:5433->1433/tcp   SpyStore21
```

# 将 EF Core 添加到数据访问层

作为最后一步，执行以下命令以显示日志来检查容器的状态：

```
Docker logs SpyStore21
```

日志中包含大量信息。指示成功状态的具体行类似于以下内容：

```
2019-01-27 22:15:35.60 spid18s     SQL Server is now ready for client connections. This is an informational message; no user action is required.
```

现在你有了一个运行着 Linux 版 SQL Server 2017 的容器，可以用来开发 .NET Core 应用程序。每次你想使用它时，都必须确保它正在运行。你可以通过执行前面的 `docker run` 命令，或者使用 KiteMatic（一个用于管理 Docker 容器的 UI，是 Docker 安装的一部分）来实现。有关更多信息，请参阅 [www.docker.com/get-started](https://www.docker.com/get-started) 上的 Docker 文档。

本书中使用的连接字符串如下（连接字符串需要在一行内）：

```
Server=.,5433;Database=SpyStore21; User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=true;
```

如果你决定使用不同的密码，请确保相应地更新连接字符串。

构成数据访问层（`SpyStore.Dal` 和 `SpyStore.Models`）的类库需要将所需的 NuGet 包引用添加到项目文件中。EF Core 的模块化特性显著减少了所需包的数量和大小，因为你只需添加应用程序中需要的包。例如，本书中的应用程序仅使用 SQL Server 数据提供程序，因此未引用其他数据提供程序的包。

## 使用命令行界面添加包

安装 NuGet 包时，其依赖包也会一并安装。适用于 SQL Server 的主要 EF Core 包是 `Microsoft.EntityFrameworkCore.SqlServer`。其他 EF Core 包无需在项目文件中引用，因为它们会随主包自动添加。

要安装此包，请在 `SpyStore.Dal` 目录中打开命令提示符，并执行以下命令：

```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer -v 2.1.1
```

### 注意

EF Core 2.2 可在 .NET Core 2.1（以及完整的 .NET Framework）上运行，因此除非指定了版本，否则即使目标框架为 2.1，NuGet 也会安装 2.2 版本。为了与 `Microsoft.AspNetCore.App` 元包保持版本一致，你必须指定 2.1.1 版本。如果你的目标版本不同（例如 2.2），请检查 `SpyStore.Mvc` 或 `SpyStore.Service` 项目中元包的当前版本，并安装相同版本的 EF Core 包。

`add package` 命令会作用于执行命令所在目录下的项目文件，但也可以通过命令行选项指定其他目标目录。例如，以下命令将在从解决方案文件夹目录执行时，将包添加到 `SpyStore.Dal` 项目（所有内容写在一行）：

```
dotnet add SpyStore.Dal package Microsoft.EntityFrameworkCore.SqlServer -v 2.1.1
```

使用此格式，在解决方案目录中，通过以下命令将 EF Core SQL Server 包添加到测试项目（所有内容写在一行）：

```
dotnet add SpyStore.Dal.Tests package Microsoft.EntityFrameworkCore.SqlServer -v 2.1.1
```

随着 .NET Core 2.0 的发布，EF Core 命令已作为全局工具安装，因此不再需要在项目文件中将其作为命令行包引用。这意味着你可以从机器上的任何目录执行这些命令。要查看实际效果，请在任意目录中打开命令提示符，并输入 `dotnet ef`。你将看到 EF 独角兽（EF Core 产品的官方吉祥物）的美国信息交换标准代码（ASCII）艺术图和帮助信息。

### 注意

当 .NET Core 3.0 发布时，EF Core 命令将不再作为全局工具安装。你必须通过执行以下命令手动安装它们：`dotnet tool install --global dotnet-ef`。

尽管命令是全局安装的，但设计时工具必须安装到你的项目中，才能启用 EF Core 命令的访问权限。导航到 `SpyStore.Dal` 目录，并使用以下命令安装 `Microsoft.EntityFrameworkCore.Design` 包：

```
dotnet add package Microsoft.EntityFrameworkCore.Design -v 2.1.1
```

如果你想在 Visual Studio 的包管理器控制台中使用 NuGet 风格的命令（例如 `add-migration`、`update-database` 等）来使用 EF Core 命令，则需要安装另一个工具包 `Microsoft.EntityFrameworkCore.Tools`。你可以使用以下命令安装它：

```
dotnet add package Microsoft.EntityFrameworkCore.Tools -v 2.1.1
```

此项目还需要 `Newtonsoft.Json`。要安装该包的最新版本，请输入以下命令：

```
dotnet add package Newtonsoft.Json
```

至此，`SpyStore.Dal` 项目所需的包已安装完成。

## 使用 NuGet 包管理器 GUI 添加包

如果你使用的是 Visual Studio，可以通过 NuGet 包管理器 GUI 添加包。右键单击 `SpyStore.Models` 项目，然后选择“管理 NuGet 包…”。单击左上角的“浏览”，在搜索框中输入 `Microsoft.EntityFrameworkCore.Abstractions`。在对话框左侧选择该包，选择 2.1.1 版本，然后单击“安装”。这些步骤如图 2-1 所示。

![../images/416920_2_En_2_Chapter/416920_2_En_2_Fig1_HTML.jpg](img/416920_2_En_2_Fig1_HTML.jpg)

图 2-1

在 Visual Studio 中使用 NuGet 包管理器 GUI 添加包

`Microsoft.EntityFrameworkCore.Abstractions` 包提供了配置 EF Core 实体所需的属性（将在接下来的两章中介绍）。

## 使用项目文件安装/更新包

你也可以通过直接编辑 .NET Core 项目文件来更新和安装 NuGet 包。右键单击 `SpyStore.Models` 项目，然后选择“编辑 SpyStore.Models.csproj”。`SpyStore.Models` 项目中还需要两个包：`AutoMapper` 和 `Newtonsoft.Json`。更新项目文件以匹配清单 2-2（新增的包以粗体显示）。

```

netcoreapp2.1
latest

清单 2-2
更新后的 SpyStore.Models.csproj 文件
```

现在所有包都已安装完毕，你可以开始为 SpyStore 构建数据访问层了。

### 注意

请检查 `Newtonsoft.Json` 和 `AutoMapper` 包的版本，并安装最新的官方版本。

## 总结

在本章中，你了解了实体框架（EF）和对象关系映射器，以及它们如何帮助应用程序的开发。你了解了 .NET Core 和 Entity Framework Core（`EF Core`），这是流行的 .NET 和 EF 框架的新跨平台版本。

在下一节中，解释了 EF Core 的主要组件，包括 `DbContext`、`ChangeTracker`、`DbSet<T>` 以及实体的作用。接着，解释了查询评估和执行，以及服务器端和客户端之间的区别。

接下来介绍了 EF Core 中一些值得注意的功能，包括事务支持、并发、数据加载、全局查询过滤器以及使用 LINQ 的原始 SQL 查询。

解释了 EF Core 迁移，并将 EF Core 的 NuGet 包和其他必要依赖项添加到了项目中。

最后，你设置了数据库环境，并根据你的决策准备了连接字符串。

在下一章中，你将创建实体模型并运行迁移，以更新数据库使其与模型匹配。