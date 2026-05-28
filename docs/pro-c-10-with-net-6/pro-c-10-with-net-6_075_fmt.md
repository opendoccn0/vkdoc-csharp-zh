# 第 21 章：Entity Framework Core 简介

## 实体约定

EF Core 使用许多约定来定义实体及其与数据存储的关系。除非被数据注解或 Fluent API 中的代码覆盖，否则这些约定始终处于启用状态。表 21-7 列出了一些更重要的 EF Core 约定。

**表 21-7.** 部分 EF Core 约定

| **约定** | **含义** |
| --- | --- |
| 包含的表 | 所有具有 `DbSet` 属性的类，以及所有可通过 `DbSet` 类（通过导航属性）访问的类，都将在数据库中创建。 |
| 包含的列 | 所有具有 getter 和 setter 的公共属性（包括自动属性）都会映射到列。 |
| 表名 | 映射到派生 `DbContext` 中 `DbSet` 属性名称。如果不存在 `DbSet`，则使用类名。 |
| 架构 | 表在数据存储的默认架构中创建（SQL Server 上为 `dbo`）。 |
| 列名 | 列名映射到类的属性名。 |
| 列数据类型 | 数据类型基于 .NET 数据类型选择，并由数据库提供程序（SQL Server）进行转换。`DateTime` 映射到 `datetime2(7)`，`string` 映射到 `nvarchar(max)`。作为主键一部分的字符串映射到 `nvarchar(450)`。 |
| 列可空性 | 不可为 null 的数据类型将创建为 `Not Null` 持久化列。EF Core 遵循 C# 8 的可空性规则。 |
| 主键 | 名为 `Id` 或 `<EntityTypeName>Id` 的属性将被配置为主键。类型为 `short`、`int`、`long` 或 `Guid` 的键的值由数据存储控制。数值类型将创建为 `Identity` 列（SQL Server）。 |
| 关系 | 当两个实体类之间存在导航属性时，会在表之间创建关系。 |
| 外键 | 名为 `<OtherClassName>Id` 的属性是类型为 `<OtherClassName>` 的导航属性的外键。 |

前面的导航属性示例都利用了 EF Core 约定来构建表之间的关系。

## 将属性映射到列

按照约定，公共读写属性会映射到同名的列。数据类型与属性 CLR 数据类型在数据存储中的等效类型相匹配。不可为 null 的属性在数据存储中设置为 `not null`，可为 null 的属性（包括 C# 8 中引入的可空引用类型）则设置为允许 null。

EF Core 还支持对属性后备字段进行读写。EF Core 期望后备字段使用以下约定之一命名（按优先级顺序）：

- `_<驼峰式属性名>`
- `_<属性名>`
- `m_<驼峰式属性名>`
- `m_<属性名>`

如果 `Car` 类的 `Color` 属性更新为使用后备字段，则（按照约定）需要命名为 `_color`、`_Color`、`m_color` 或 `m_Color` 之一，如下所示：

```csharp
private string _color;

public string Color
{
    get => _color;
    set => _color = value;
}
```

## 覆盖 EF Core 约定

在 EF Core 6 中，新增了使用 `ConfigureConventions()` 方法覆盖约定的功能。

例如，如果你希望字符串属性默认具有特定长度（而非 `nvarchar(max)`），可以在 `ApplicationDbContext` 类中添加以下代码：

```csharp
protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder)
{
    configurationBuilder.Properties<string>().HaveMaxLength(50);
}
```

当创建并执行新的迁移时，你将看到所有字符串属性都被更新为 `nvarchar(50)`。

## Entity Framework 数据注解

数据注解是用于进一步塑造实体的 C# 特性。表 21-8 列出了一些最常用的数据注解，用于定义实体类及其属性如何映射到数据库表和字段。数据注解会覆盖任何冲突的约定。你还可以使用更多注解来优化模型中的实体，本章及本书后续内容将逐一介绍。

**表 21-8.** Entity Framework Core 支持的部分数据注解（EF Core 6 中的新特性）

| **数据注解** | **含义** |
| --- | --- |
| `Table` | 定义实体的架构和表名。 |
| `EntityTypeConfiguration*` | 与 `IEntityTypeConfiguration` 接口配合使用，允许在单独的类中使用 Fluent API 配置实体。此属性的用法将在 Fluent API 部分介绍。 |
| `Keyless` | 表示实体没有键（例如，表示数据库视图）。 |
| `Column` | 定义实体属性的列名。 |
| `BackingField` | 指定属性的 C# 后备字段。 |
| `Key` | 定义实体的主键。键字段隐式地也是 `[Required]`。 |
| `Index` | 放置在类上，用于指定单列或多列索引。允许指定索引是否唯一。 |
| `Owned` | 声明该类将由另一个实体类拥有。 |
| `Required` | 声明该属性在数据库中不可为 null。 |
| `ForeignKey` | 声明用作导航属性外键的属性。 |
| `InverseProperty` | 声明关系另一端的导航属性。 |
| `StringLength` | 指定字符串属性的最大长度。 |
| `TimeStamp` | 在 SQL Server 中将类型声明为 `rowversion`，并为涉及该实体的数据库操作添加并发检查。 |
| `ConcurrencyCheck` | 标记在执行更新和删除时用于并发检查的字段。 |
| `DatabaseGenerated` | 指定字段是否由数据库生成。接受 `DatabaseGeneratedOption` 值：`Computed`、`Identity` 或 `None`。 |
| `DataType` | 提供比固有数据类型更具体的字段定义。 |
| `Unicode*` | 将字符串属性映射到 Unicode/非 Unicode 数据库列，而不指定原生数据类型。 |
| `Precision*` | 指定数据库列的精度和小数位数，而不指定原生数据类型。 |
| `NotMapped` | 将属性或类排除在数据库字段和表之外。 |

以下代码展示了 `BaseEntity` 类，其中使用注解将 `Id` 字段声明为主键。`Id` 属性上的第二个数据注解表明它在 SQL Server 中是一个标识列。

`TimeStamp` 属性将是一个 SQL Server 时间戳/行版本属性（用于并发检查，本章后续会介绍）。

```csharp
public abstract class BaseEntity
{
    [Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Timestamp]
    public byte[] TimeStamp { get; set; }
}
```

以下是 `Car` 类及其用于在数据库中塑造它的数据注解，代码示例后附有说明：

```csharp
[Table("Inventory", Schema = "dbo")]
[Index(nameof(MakeId), Name = "IX_Inventory_MakeId")]
public class Car : BaseEntity
{
    private string _color;

    [Required, StringLength(50)]
    public string Color
    {
        get => _color;
        set => _color = value;
    }

    [Required, StringLength(50)]
    public string PetName { get; set; }

    public int MakeId { get; set; }
}
```

`[ForeignKey(nameof(MakeId))]`

```csharp
public Make MakeNavigation { get; set; }
public Radio RadioNavigation { get; set; }
```

`[InverseProperty(nameof(Driver.Cars))]`

```csharp
public IEnumerable<Driver> Drivers { get; set; }
```

# EF Core 实体配置

## Car 实体配置

`Table` 属性将 `Car` 类映射到 `dbo` 架构中的 `Inventory` 表。`Column` 属性（此示例中未显示）的工作方式类似，用于更改列名或数据类型。

`Index` 属性在外键 `MakeId` 上创建索引。两个文本字段（`Color` 和 `PetName`）被设置为 `Required`，并且最大 `StringLength` 为 50 个字符。`InverseProperty` 和 `ForeignKey` 属性将在下一节中解释。

与 EF Core 约定的变更如下：

- 将表名从 `Cars` 重命名为 `Inventory`。
- 将 `TimeStamp` 列从 `varbinary(max)` 更改为 SQL Server `timestamp` 数据类型。
- 将 `Color` 和 `PetName` 列的可空性从 `null` 设置为 `not null`。
- 显式将 `Color` 和 `PetName` 列的大小设置为 `nvarchar(50)`。当 EF Core 的字符串属性约定被覆盖时，这已经处理过，但在此处列出以便查看。
- 重命名 `MakeId` 列上的索引。

其余使用的注解与 EF Core 约定定义的配置相匹配。为了确认更改，我们检查 EF Core 创建的表：

```sql
CREATE TABLE [dbo].Inventory NOT NULL,
    [Color] NVARCHAR NOT NULL,
    [PetName] NVARCHAR NOT NULL,
    [MakeId] [INT] NOT NULL,
    [TimeStamp] [TIMESTAMP] NULL,
    CONSTRAINT [PK_Inventory] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

ALTER TABLE [dbo].[Inventory] ADD DEFAULT (N'') FOR [Color]
GO

ALTER TABLE [dbo].[Inventory] ADD DEFAULT (N'') FOR [PetName]
GO

ALTER TABLE [dbo].[Inventory] WITH CHECK ADD CONSTRAINT [FK_Inventory_Makes_MakeId] FOREIGN KEY([MakeId]) REFERENCES [dbo].[Makes] ([Id]) ON DELETE CASCADE
GO

ALTER TABLE [dbo].[Inventory] CHECK CONSTRAINT [FK_Inventory_Makes_MakeId]
GO
```

> **注意**：如果您一直在跟随这些更改并运行迁移，当将 `TimeStamp` 列更新为 SQL Server `timestamp` 数据类型时，可能会看到失败。这是因为 SQL Server 不允许将现有列的数据类型从其他数据类型更改为 `timestamp` 数据类型。必须删除该列，然后使用新的 `timestamp` 数据类型重新添加。EF Core 认为该列已存在，并发出 `alter` 语句，而不是进行更改所需的成对 `drop/add` 命令。要更新数据库，请注释掉基类上的 `TimeStamp` 属性，创建新的迁移并应用它，然后取消注释 `TimeStamp` 属性，再创建另一个迁移并应用它。

请注意添加到 `Color` 和 `PetName` 列的默认值。如果这些列中有任何数据包含 `null` 值，则会导致迁移失败。此更改通过在迁移应用时，如果这些列为 `null` 则放置空字符串，确保更改为 `not null` 的操作成功。

## Radio 实体配置

要将 `Radio` 的 `CarId` 属性映射到名为 `InventoryId` 的字段，并使 `RadioId` 成为必需并显式设置大小为 50，请将 `Radio` 实体更新为以下内容（注意粗体显示的更改）：

```csharp
namespace AutoLot.Samples.Models;

[Table("Radios", Schema="dbo")]
public class Radio : BaseEntity
{
    public bool HasTweeters { get; set; }
    public bool HasSubWoofers { get; set; }

    [Required, StringLength(50)]
    public string RadioId { get; set; }

    [Column("InventoryId")]
    public int CarId { get; set; }

    [ForeignKey(nameof(CarId))]
    public Car CarNavigation { get; set; }
}
```

迁移命令和生成的表如下所示：

`dotnet ef migrations add UpdateRadio -o Migrations -c AutoLot.Samples.ApplicationDbContext`

`dotnet ef database update UpdateRadio -c AutoLot.Samples.ApplicationDbContext`

```sql
CREATE TABLE [dbo].Radios NOT NULL,
[HasTweeters] [BIT] NOT NULL,
[HasSubWoofers] [BIT] NOT NULL,
[RadioId] NVARCHAR NOT NULL,
[InventoryId] [INT] NOT NULL,
[TimeStamp] [TIMESTAMP] NULL,
CONSTRAINT [PK_Radios] PRIMARY KEY CLUSTERED
(
[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Radios] ADD DEFAULT (N'') FOR [RadioId]
GO

ALTER TABLE [dbo].[Radios] WITH CHECK ADD CONSTRAINT [FK_Radios_Inventory_InventoryId] FOREIGN KEY([InventoryId]) REFERENCES [dbo].[Inventory] ([Id]) ON DELETE CASCADE
GO

ALTER TABLE [dbo].[Radios] CHECK CONSTRAINT [FK_Radios_Inventory_InventoryId]
GO
```

作为更新模型的最后一步，将 `Make` 实体上的 `Name` 属性设置为必填，同时将其最大长度设为 50，并对 `Driver` 实体上的 `FirstName` 和 `LastName` 属性执行相同操作：

```csharp
//Make.cs
namespace AutoLot.Samples.Models;

[Table("Makes", Schema="dbo")]
public class Make : BaseEntity
{
    [Required, StringLength(50)]
    public string Name { get; set; }

    [InverseProperty(nameof(Car.MakeNavigation))]
    public IEnumerable<Car> Cars { get; set; } = new List<Car>();
}

//Driver.cs
namespace AutoLot.Samples.Models;

[Table("Drivers", Schema="dbo")]
public class Driver : BaseEntity
{
    [Required, StringLength(50)]
    public string FirstName { get; set; }

    [Required, StringLength(50)]
    public string LastName { get; set; }

    [InverseProperty(nameof(Car.Drivers))]
    public IEnumerable<Car> Cars { get; set; } = new List<Car>();
}
```

## 注解与导航属性

`ForeignKey` 注解让 EF Core 知道哪个属性是导航属性的支持字段。按照约定，`<类型名称>Id` 会自动被设置为外键属性。在前面的示例中，为了可读性而显式设置了该属性。这支持不同的命名风格，以及指向同一张表的多个外键。请注意，在一对一关系中，只有依赖实体拥有外键。

`InverseProperty` 通过指示另一个实体上导航回此实体的导航属性，告知 EF Core 实体之间的关联方式。当一个实体与另一个实体存在多次关联时，`InverseProperty` 是必需的，并且（依我愚见）它还能让代码更具可读性。

## `Fluent API`

`Fluent API` 通过 C# 代码配置应用程序实体。这些方法由 `DbContext.OnModelCreating()` 方法中可用的 `ModelBuilder` 实例公开。`Fluent API` 是最强大的配置方法，它会覆盖任何存在冲突的约定或数据注解。某些配置选项（例如为导航属性设置默认值和级联行为）只能通过 `Fluent API` 使用。

### 类与属性方法

在塑造单个实体时，`Fluent API` 是数据注解的超集。它支持数据注解中包含的所有功能，但具有额外的能力，例如指定复合键和索引，以及定义计算列。

### 类与属性映射

以下代码展示了之前的 `Car` 示例，其中使用了与数据注解等效的 `Fluent API`（省略了导航属性，这些将在后面介绍）。

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.ToTable("Inventory","dbo");
});
```

以下代码将 `Radio` 类的 `CarId` 属性映射到 `Makes` 表的 `InventoryId` 列：

```csharp
modelBuilder.Entity<Radio>(entity =>
{
    entity.Property(e => e.CarId).HasColumnName("InventoryId");
});
```

## 键与索引