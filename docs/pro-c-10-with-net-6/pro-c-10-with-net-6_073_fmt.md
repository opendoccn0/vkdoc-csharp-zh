# 导航属性与外键

`导航属性`表示实体类之间的关联方式，使代码能够从一个实体实例导航到另一个实体实例。根据定义，导航属性是映射到数据库提供程序定义的非标量类型的任何属性。在实践中，导航属性映射到另一个实体（称为`引用导航属性`）或另一个实体的集合（称为`集合导航属性`）。

在数据库层面，导航属性会转换为表之间的外键关系。

EF Core 直接支持一对一、一对多以及（EF Core 5 新增的）多对多关系。实体类也可以包含指向自身的导航属性，用于表示自引用表。

**注意** 我发现将包含导航属性的对象视为链表很有帮助，如果导航属性是双向的，这些对象的行为就像双向链表。

在详细介绍导航属性和实体关系模式之前，请参考表 21-4。 这些术语在三种关系模式中都会用到。

**表 21-4.** 用于描述导航属性和关系的术语

| 术语 | 实际含义 |
| :--- | :--- |
| 主体实体 | 关系中的父级。 |
| 依赖实体 | 关系中的子级。 |
| 主体键 | 用于定义主体实体的属性。可以是主键或备用键。键可以通过单个属性或多个属性进行配置。 |
| 外键 | 子实体用于存储主体键的属性。 |
| 必需关系 | 外键值必须存在（不可为空）的关系。 |
| 可选关系 | 外键值可以为空的关系。 |

## 缺少外键属性

如果具有引用导航属性的实体没有用于存储外键值的属性，EF Core 会在该实体上创建必要的属性。这些属性被称为`影子外键属性`，其命名格式为 `<导航属性名称><主体键属性名称>` 或 `<主体实体名称><主体键属性名称>`。这适用于所有关系类型（一对多、一对一、多对多）。相比让 EF Core 自动创建，在实体中显式定义外键属性是一种更清晰的做法。

## 一对多关系

要创建一对多关系，位于“一”侧的实体类（主体）需要添加一个集合属性，该属性包含位于“多”侧的实体类（依赖实体）。依赖实体还应包含指向主体的外键属性。如果没有，EF Core 会如前所述创建影子外键属性。

例如，在第 [20](https://doi.org/10.1007/978-1-4842-7869-7_20) 章创建的数据库中，`Makes` 表（由 `Make` 实体类表示）和 `Inventory` 表（由 `Car` 实体类表示）之间存在一对多关系。

**注意** 在这些初始示例中，`Car` 类将映射到名为 `Cars` 的表。本章稍后会将 `Car` 类映射到 `Inventory` 表。

回到 `AutoLot.Samples` 项目，创建一个名为 `Models` 的新文件夹。按代码清单所示添加以下 `BaseEntity.cs`、`Make.cs` 和 `Car.cs` 文件。加粗代码显示了表示一对多关系的双向导航属性：

```csharp
//BaseEntity.cs

namespace AutoLot.Samples.Models;

public abstract class BaseEntity
{
    public int Id { get; set; }
    public byte[] TimeStamp { get; set; }
}

//Make.cs

namespace AutoLot.Samples.Models;

public class Make : BaseEntity
{
    public string Name { get; set; }
    public IEnumerable<Car> Cars { get; set; } = new List<Car>();
}

//Car.cs

namespace AutoLot.Samples.Models;

public class Car : BaseEntity
{
    public string Color { get; set; }
    public string PetName { get; set; }
    public int MakeId { get; set; }
    public Make MakeNavigation { get; set; }
}
```

**注意** 当从现有数据库搭建基架时（你将在下一章中进行此操作），EF Core 会将引用导航属性命名为与属性类型名称相同的名称（例如 `public Make Make {get; set;}`）。这可能会导致导航和 IntelliSense 出现问题，并使代码难以处理。为了清晰起见，我倾向于在引用导航属性后添加后缀 `Navigation`，如前面的示例所示。

在 `Car`/`Make` 示例中，`Car` 实体是依赖实体（一对多关系中的*多*方），而 `Make` 实体是主体实体（一对多关系中的*一*方）。

更新 `GlobalUsings.cs` 文件，为模型添加新的命名空间：

```csharp
global using AutoLot.Samples.Models;
```

接下来，将 `DbSet<Car>` 和 `DbSet<Make>` 属性添加到 `ApplicationDbContext` 中，如下所示：

```csharp
public DbSet<Car> Cars { get; set; }
public DbSet<Make> Makes { get; set; }
```

## 第 21 章 ■ Entity Framework Core 入门

当使用 EF Core 迁移更新数据库时，将创建以下表：

```sql
CREATE TABLE [dbo].[Makes] (
    [Id] [int] NOT NULL,
    [Name] [nvarchar](50) NULL,
    [TimeStamp] [varbinary](max) NULL,
    CONSTRAINT [PK_Makes] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON,
          ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

CREATE TABLE [dbo].[Cars] (
    [Id] [int] NOT NULL,
    [Color] [nvarchar](50) NULL,
    [PetName] [nvarchar](50) NULL,
    [TimeStamp] [varbinary](max) NULL,
    [MakeId] [int] NOT NULL,
    CONSTRAINT [PK_Cars] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON,
          ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

ALTER TABLE [dbo].[Cars] WITH CHECK ADD CONSTRAINT [FK_Cars_Makes_MakeId]
FOREIGN KEY([MakeId]) REFERENCES [dbo].[Makes] ([Id])
ON DELETE CASCADE
GO

ALTER TABLE [dbo].[Cars] CHECK CONSTRAINT [FK_Cars_Makes_MakeId]
GO
```

请注意在依赖表（`Cars`）上创建的外键和检查约束。

**注意** 使用 EF Core 迁移更新数据库的内容将在本章后面介绍。如果你已经熟悉 EF Core 迁移，或者想跳过本节，直接阅读关于 EF Core CLI 命令的部分以了解迁移，那么创建这些表的具体命令如下：

```bash
dotnet ef migrations add Initial -o Migrations -c AutoLot.Samples.ApplicationDbContext
dotnet ef database update Initial -c AutoLot.Samples.ApplicationDbContext
```

## 一对一关系

# EF Core 关系配置

在一对一关系中，两个实体都拥有指向对方的引用导航属性。虽然一对多关系能清晰地指明主体实体和依赖实体，但在构建一对一关系时，必须告知 EF Core 哪一方是主体实体。这可以通过两种方式实现：要么在依赖实体中明确定义指向主体实体的外键，要么使用 Fluent API 指明主体实体。如果未通过这两种方式告知 EF Core，它将根据自身检测外键的能力来选择一方。在实践中，你应该通过添加外键属性来明确定义依赖实体。这可以消除任何歧义，并确保你的表配置正确。

添加一个名为 `Radio.cs` 的新类，并将代码更新为以下内容：

```csharp
namespace AutoLot.Samples.Models;

public class Radio : BaseEntity
{
    public bool HasTweeters { get; set; }
    public bool HasSubWoofers { get; set; }
    public string RadioId { get; set; }
    public int CarId { get; set; }
    public Car CarNavigation { get; set; }
}
```

将 `Radio` 导航属性添加到 `Car` 类：

```csharp
namespace AutoLot.Samples.Models;

public class Car : BaseEntity
{
    public Radio RadioNavigation { get; set; }
}
```

由于 `Radio` 类具有指向 `Car` 类的外键（基于约定，稍后介绍），因此 `Radio` 是从属实体，`Car` 是主体实体。EF Core 会在从属实体的外键属性上隐式创建所需的唯一索引。如果要更改索引的名称，可以使用数据注释或 Fluent API 来实现。

将 `DbSet<Radio>` 属性添加到 `ApplicationDbContext` 类：

```csharp
public DbSet<Car> Cars { get; set; }
public DbSet<Make> Makes { get; set; }
public DbSet<Radio> Radios { get; set; }
```

当使用以下 EF Core 迁移更新数据库时，`Cars` 表保持不变，并创建以下 `Radios` 表：

```bash
dotnet ef migrations add Radio -o Migrations -c AutoLot.Samples.ApplicationDbContext
dotnet ef database update Radio -c AutoLot.Samples.ApplicationDbContext
```

以下显示了添加的 `Radios` 表：

```sql
CREATE TABLE [dbo].[Radios](
    [Id] [int] IDENTITY(1,1) NOT NULL,
    [HasTweeters] [bit] NOT NULL,
    [HasSubWoofers] [bit] NOT NULL,
    [RadioId] [nvarchar](50) NULL,
    [TimeStamp] [varbinary](max) NULL,
    [CarId] [int] NOT NULL,
    CONSTRAINT [PK_Radios] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON,
          ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

ALTER TABLE [dbo].[Radios] WITH CHECK ADD CONSTRAINT [FK_Radios_Cars_CarId] FOREIGN
KEY([CarId])
REFERENCES [dbo].[Cars] ([Id])
ON DELETE CASCADE
GO

ALTER TABLE [dbo].[Radios] CHECK CONSTRAINT [FK_Radios_Cars_CarId]
GO
```

注意在从属（`Radios`）表上创建的外键和检查约束（以粗体显示）。

## 多对多关系

在多对多关系中，两个实体都拥有指向另一个实体的集合导航属性。这在数据存储中通过两个实体表之间的联接表来实现。默认情况下，此联接表以两个表的名称命名，格式为 `<Entity1Entity2>`，但可以通过 Fluent API 以编程方式更改。联接实体与每个实体表具有一对多关系。

首先创建一个 `Driver` 类，它将与 `Car` 类建立多对多关系。在 `Driver` 端，这是通过指向 `Car` 类的集合导航属性实现的：

```csharp
namespace AutoLot.Samples.Models;

public class Driver : BaseEntity
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public IEnumerable<Car> Cars { get; set; } = new List<Car>();
}
```

将 `DbSet<Driver>` 属性添加到 `ApplicationDbContext` 类：

```csharp
public DbSet<Car> Cars { get; set; }
public DbSet<Make> Makes { get; set; }
public DbSet<Radio> Radios { get; set; }
public DbSet<Driver> Drivers { get; set; }
```

接下来，更新 `Car` 类，使其拥有指向新 `Driver` 类的集合导航属性：

```csharp
namespace AutoLot.Samples.Models;

public class Car : BaseEntity
{
    public string Color { get; set; }
    public string PetName { get; set; }
    public int MakeId { get; set; }
    public Make MakeNavigation { get; set; }
    public Radio RadioNavigation { get; set; }
    public IEnumerable<Driver> Drivers { get; set; } = new List<Driver>();
}
```

要更新数据库，请使用以下迁移命令（同样，迁移将在本章后面详细解释）：

```bash
dotnet ef migrations add Drivers -o Migrations -c AutoLot.Samples.ApplicationDbContext
dotnet ef database update Drivers -c AutoLot.Samples.ApplicationDbContext
```

当数据库更新后，`Cars` 表保持不变，并创建 `Drivers` 和 `CarDriver` 表。以下是新表的定义：

```sql
CREATE TABLE [dbo].[Drivers](
    [Id] [int] IDENTITY(1,1) NOT NULL,
    [FirstName] [nvarchar](50) NULL,
    [LastName] [nvarchar](50) NULL,
    [TimeStamp] [varbinary](max) NULL,
    CONSTRAINT [PK_Drivers] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON,
          ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
```

```sql
[LastName] NVARCHAR NULL,
[TimeStamp] VARBINARY NULL,
CONSTRAINT [PK_Drivers] PRIMARY KEY CLUSTERED
(
    [Id] ASC
) WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

CREATE TABLE [dbo].CarDriver WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[CarDriver] WITH CHECK ADD CONSTRAINT [FK_CarDriver_Cars_CarsId] FOREIGN KEY([CarsId]) REFERENCES [dbo].[Cars] ([Id]) ON DELETE CASCADE
GO
ALTER TABLE [dbo].[CarDriver] CHECK CONSTRAINT [FK_CarDriver_Cars_CarsId]
GO
ALTER TABLE [dbo].[CarDriver] WITH CHECK ADD CONSTRAINT [FK_CarDriver_Drivers_DriversId] FOREIGN KEY([DriversId]) REFERENCES [dbo].[Drivers] ([Id]) ON DELETE CASCADE
GO
ALTER TABLE [dbo].[CarDriver] CHECK CONSTRAINT [FK_CarDriver_Drivers_DriversId]
GO
```

请注意，复合主键、检查约束（外键）以及级联行为均由 EF Core 创建，以确保 `CarDriver` 表被配置为正确的联接表。

## EF Core 5 之前的多对多关系

等效的 Car-Driver 多对多关系可以通过显式创建三个表来实现，这也是在 EF Core 5 之前的 EF Core 版本中必须采用的方式。以下是一个简化的示例：

```csharp
public class Driver
{
    ...
    public IEnumerable<CarDriver> CarDrivers { get; set; }
}

public class Car
{
    ...
    public IEnumerable<CarDriver> CarDrivers { get; set; }
}

public class CarDriver
{
    public int CarId { get; set; }
    public Car CarNavigation { get; set; }
    public int DriverId { get; set; }
    public Driver DriverNavigation { get; set; }
}
```

## 级联行为

大多数数据存储（如 SQL Server）都有控制删除行时行为的规则。如果相关（依赖）记录也应被删除，这被称为*级联删除*。在 EF Core 中，当删除一个主体实体（且依赖实体已加载到内存中）时，可能发生三种操作：

- 依赖记录被删除。

- 依赖的外键被设置为 null。

- 依赖实体保持不变。

可选关系和必需关系的默认行为不同。该行为也可以配置为七个值之一，但仅推荐使用其中五个。该行为通过 Fluent API 使用 `DeleteBehavior` 枚举进行配置。枚举中可用的选项如下：

- `Cascade`

- `ClientCascade`

- `ClientNoAction`（不推荐使用）

- `ClientSetNull`

- `NoAction`（不推荐使用）

- `SetNull`

- `Restrict`

在 EF Core 中，指定的行为仅在实体被删除且对派生的 `DbContext` 调用 `SaveChanges()` 后触发。有关 EF Core 何时与数据存储交互的更多详细信息，请参阅“查询执行”部分。

## 可选关系

回顾表 21-4，可选关系是指依赖实体*可以*将外键值设置为 null 的关系。对于可选关系，默认行为是 `ClientSetNull`。表 21-5 显示了使用 SQL Server 时，依赖实体的级联行为及其对数据库记录的影响。

**表 21-5.** 可选关系的级联行为

| 删除行为 | 对依赖实体的影响（内存中） | 对依赖实体的影响（数据库中） |
| :--- | :--- | :--- |
| `Cascade` | 实体被删除。 | 实体由数据库删除。 |
| `ClientCascade` | 实体被删除。 | 对于不支持级联删除的数据库，EF Core 会删除实体。 |
| `ClientSetNull`（默认） | 外键属性被设置为 null。 | 无。 |