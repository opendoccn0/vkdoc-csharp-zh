# 默认值

Fluent API 提供了为列设置默认值的方法。默认值可以是值类型或 SQL 字符串。例如，要将新`Car`的默认颜色设置为`Black`，请使用以下代码：

```
modelBuilder.Entity<Car>(entity =>
{
    ...
    entity.Property(e => e.Color)
        .IsRequired()
        .HasMaxLength(50)
        .HasDefaultValue("Black");
});
```

要将值设置为数据库函数（如`getdate()`），请使用`HasDefaultValueSql()`方法。

假设`Car`类中添加了一个名为`DateBuilt`的`DateTime`属性：

```
public class Car : BaseEntity
{
    ...
    public DateTime? DateBuilt { get; set; }
}
```

默认值应为使用 SQL Server `getdate()`方法的当前日期。要配置此属性具有此默认值，请使用以下 Fluent API 代码：

```
modelBuilder.Entity<Car>(entity =>
{
    ...
    entity.Property(e => e.DateBuilt)
        .HasDefaultValueSql("getdate()");
});
```

如果实体上的`DateBuilt`属性在保存到数据库时没有值，SQL Server 将使用`getdate()`函数的结果。

## 布尔或数值属性的默认值问题

当布尔或数值属性具有与 CLR 默认值矛盾的数据库默认值时，会出现问题。例如，如果布尔属性（如`IsDrivable`）在数据库中设置了默认值为`true`，则在插入记录时，如果未为该列指定值，数据库会将值设置为`true`。当然，这是数据库方面的预期行为。然而，布尔属性的 CLR 默认值是`false`，这会导致 EF Core 处理默认值时出现问题。

例如，向`Car`类添加一个名为`IsDrivable`的`bool`属性。如果您正在跟随操作，请确保创建并应用新的迁移以更新数据库。

```
// Car.cs
public class Car : BaseEntity
{
    ...
    public bool IsDrivable { get; set; }
}
```

在讨论默认值之前，让我们先检查一下 EF Core 对`Boolean`数据类型的行为。以下代码创建了一个新的`Car`记录，其中`IsDrivable`设置为`false`：



`context.Cars.Add(new() { MakeId = 1, Color = "Rust", PetName = "Lemon", IsDrivable = false }); context.SaveChanges();`

以下是生成的插入 SQL：

```sql
exec sp_executesql N'SET NOCOUNT ON;

INSERT INTO [dbo].[Inventory] ([Color], [IsDrivable], [MakeId], [PetName], [Price])

VALUES (@p0, @p1, @p2, @p3, @p4);

SELECT [Id], [DateBuilt], [Display], [IsDeleted], [TimeStamp], [ValidFrom], [ValidTo]

FROM [dbo].[Inventory]

WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();

',N'@p0 nvarchar(50),@p1 bit,@p2 int,@p3 nvarchar(50),@p4 decimal(18,2)',@p0=N'Rust',@p1=0,

@p2=1,@p3=N'Lemon',@p4=NULL
```

现在，在 `ApplicationDbContext` 的 `OnModelCreating()` 方法中将该属性列映射的默认值设置为 `true`（再次创建并应用新的数据库迁移）：

```csharp
//ApplicationDbContext
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Car>(entity =>
    {
        ...
        entity.Property(e => e.IsDrivable).HasDefaultValue(true);
    });
}
```

执行相同的代码插入之前的 `Car` 记录会生成不同的 SQL：

```sql
exec sp_executesql N'SET NOCOUNT ON;

INSERT INTO [dbo].[Inventory] ([Color], [MakeId], [PetName], [Price])

VALUES (@p0, @p1, @p2, @p3);

SELECT [Id], [DateBuilt], [Display], [IsDeleted], [IsDrivable], [TimeStamp], [ValidFrom],

[ValidTo]

FROM [dbo].[Inventory]

WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();

',N'@p0 nvarchar(50),@p1 int,@p2 nvarchar(50),@p3 decimal(18,2)',@p0=N'Rust',@p1=1,

@p2=N'Lemon',@p3=NULL
```

请注意，`IsDrivable` 列并未包含在插入语句中。EF Core 知道 `IsDrivable` 属性的值是 CLR 默认值，并且知道该列具有 SQL Server 默认值，因此该列不会被包含在语句中。因此，当你使用 `IsDrivable = false` 保存新记录时，该值会被忽略，并将使用数据库默认值。这意味着 `IsDrivable` 的值将始终为 `true`！

当你创建迁移时，EF Core 确实会提醒你注意此问题。在此特定示例中，会输出以下警告：

> 实体类型 `'Car'` 上的 `'bool'` 属性 `'IsDrivable'` 配置了数据库生成的默认值。当该属性值为 `'false'` 时，此默认值将始终用于插入操作，因为这是 `'bool'` 类型的 CLR 默认值。请考虑改用可为 null 的 `'bool?'` 类型，这样仅当属性值为 `'null'` 时才会使用默认值进行插入操作。

一种解决方案是使你的公共属性（以及相应的列）可为 null，因为可为 null 值类型的默认值是 `null`，因此将布尔属性设置为 `false` 可以按预期工作。但是，更改属性的可空性可能不符合业务需求。

另一种解决方案由 EF Core 提供，它支持后备字段。回想一下，如果存在后备字段（并且通过约定、数据注释或 Fluent API 将其标识为该属性的后备字段），则 EF Core 将使用该后备字段进行读写操作，而不是使用公共属性。

如果你将 `IsDrivable` 更新为使用可为 null 的后备字段（但保持属性不可为 null），EF Core 将从后备字段进行读写，而不是从属性。可为 null 的 `bool` 的默认值是 `null`，而不是 `false`。此更改现在使属性按预期工作。

```csharp
public class Car
{
    ...
    private bool? _isDrivable;
    public bool IsDrivable
    {
        get => _isDrivable ?? true;
        set => _isDrivable = value;
    }
}
```

使用 Fluent API 通知 EF Core 有关后备字段的信息。

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.Property(p => p.IsDrivable)
        .HasField("_isDrivable")
        .HasDefaultValue(true);
});
```

> **注意** 在此示例中，`HasField()` 方法并非必需，因为后备字段的名称遵循命名约定。我将其包含在内是为了展示如何使用 Fluent API 进行设置，并保持代码的可读性。

EF Core 将该字段转换为以下 SQL 定义：

```sql
CREATE TABLE [dbo].[Inventory](
    ...
    [IsDrivable] [BIT] NOT NULL,
```


```sql
ALTER TABLE [dbo].[Inventory] ADD DEFAULT (CONVERT([BIT],(1))) FOR [IsDrivable]
```

虽然前面的示例中没有展示，但数值属性的处理方式相同。如果设置非零默认值，则后备字段（或未使用后备字段时的属性本身）必须可为空。

最后一点说明：即使字段已正确配置为可空后备字段，警告仍会出现。可以抑制该警告；但我建议保留它，作为提醒以检查字段/属性是否配置正确。如需抑制，请在 `DbContextOptions` 中设置以下选项：

```csharp
options.ConfigureWarnings(wc => wc.Ignore(RelationalEventId.BoolWithDefaultWarning));
```

## 行版本/并发令牌

要将属性设置为行版本数据类型，请使用 `IsRowVersion()` 方法。若同时将该属性设置为并发令牌，请使用 `IsConcurrencyToken()` 方法。这两种方法的组合效果与 `[Timestamp]` 数据注释相同：

```csharp
modelBuilder.Entity<Car>(entity =>
{
    ...
    entity.Property(e => e.TimeStamp)
        .IsRowVersion()
        .IsConcurrencyToken();
});
```

并发检查将在下一章中介绍。

## SQL Server 稀疏列

SQL Server 稀疏列经过优化，可高效存储空值。EF Core 6 通过 Fluent API 中的 `IsSparse()` 方法增加了对稀疏列的支持。以下代码演示了如何将虚构的 `IsRaceCar` 属性设置为使用 SQL Server 稀疏列：

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.Property(p => p.IsRaceCare).IsSparse();
});
```

## 计算列

列也可以根据数据存储的能力设置为计算列。对于 SQL Server，两种常见选项是：基于同一记录中其他字段的值进行计算，或使用标量函数。例如，要在 `Inventory` 表上创建一个计算列，该列结合 `PetName` 和 `Color` 值生成名为 `Display` 的属性，请使用 `HasComputedColumnSql()` 函数。

首先，向 `Car` 类添加新列：

```csharp
public class Car : BaseEntity
{
    ...
    public string Display { get; set; }
}
```

然后，添加对 `HasComputedColumnSql()` 的 Fluent API 调用：

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.Property(p => p.Display)
        .HasComputedColumnSql("[PetName] + ' (' + [Color] + ')'");
});
```

从 EF Core 5 开始引入的功能，计算值可以持久化，因此仅在创建或更新行时计算该值。虽然 SQL Server 支持此功能，但并非所有数据存储都支持，请查阅数据库提供商的文档。

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.Property(p => p.Display)
        .HasComputedColumnSql("[PetName] + ' (' + [Color] + ')'", stored: true);
});
```

`DatabaseGenerated` 数据注释常与 Fluent API 结合使用，以提高代码的可读性。以下是包含该注释的 `Display` 属性更新版本：

```csharp
public class Car : BaseEntity
{
    ...
    [DatabaseGenerated(DatabaseGeneratedOption.Computed)]
    public string Display { get; set; }
}
```

## 检查约束

检查约束是 SQL Server 的一项功能，用于定义行必须满足的条件。例如，在电商系统中，可以添加检查约束以确保数量大于零，或价格大于折扣价。由于我们的系统中没有数值，我们将创建一个人为的约束，禁止在 `Makes` 表中使用名称“Lemon”。

在 `ApplicationDbContext` 类的 `OnModelCreating()` 方法中添加以下代码，该代码创建检查约束，阻止在 `Makes` 表中出现 `Name` 为“Lemon”的情况：

```csharp
modelBuilder.Entity<Make>()
    .HasCheckConstraint(name: "CH_Name", sql: "[Name]<>'Lemon'",
        buildAction: c => c.HasName("CK_Check_Name"));
```


第一个参数为模型中的约束指定一个名称，第二个参数是约束的 SQL，最后一个参数为检查约束指定 SQL Server 名称。以下是 SQL 中定义的检查约束：

```sql
ALTER TABLE [dbo].[Makes] WITH CHECK ADD CONSTRAINT [CK_Check_Name]
CHECK (([Name]<>'Lemon'))
```

现在，当向表中添加 `Name` 为“Lemon”的记录时，将抛出 SQL 异常。

执行以下代码查看异常的实际效果：

```csharp
var context = new ApplicationDbContextFactory().CreateDbContext(null);
context.Makes.Add(new Make { Name = "Lemon" });
context.SaveChanges();
```

这将抛出以下异常：

```
The INSERT statement conflicted with the CHECK constraint "CK_Check_Name". The conflict
occurred in database "AutoLotSamples", table "dbo.Makes", column 'Name'.
```

请随意回滚检查约束的迁移并删除该迁移，因为本书其余部分不会使用此检查约束。它仅在本节中添加用于演示目的。

## 一对多关系

要使用 Fluent API 定义一对多关系，请选择*一个*要更新的实体。导航链的两端都在一个代码块中设置。

```csharp
modelBuilder.Entity<Car>(entity =>
{
    ...
    entity.HasOne(d => d.MakeNavigation)
        .WithMany(p => p.Cars)
        .HasForeignKey(d => d.MakeId)
        .OnDelete(DeleteBehavior.ClientSetNull)
        .HasConstraintName("FK_Inventory_Makes_MakeId");
});
```

如果选择主体实体作为导航属性配置的基础，代码将如下所示：

```csharp
modelBuilder.Entity<Make>(entity =>
{
    ...
    entity.HasMany(e=>e.Cars)
        .WithOne(c=>c.MakeNavigation)
        .HasForeignKey(c=>c.MakeId)
        .OnDelete(DeleteBehavior.ClientSetNull)
        .HasConstraintName("FK_Inventory_Makes_MakeId");
});
```

## 一对一关系

一对一关系的配置方式相同，只是使用 `WithOne()` Fluent API 方法代替 `WithMany()`。此外，需要在依赖实体上设置唯一索引，如果未定义，则会自动创建。以下示例显式创建唯一索引以指定名称。以下是使用依赖实体（`Radio`）的 `Car` 和 `Radio` 实体之间的关系代码：

```csharp
modelBuilder.Entity<Radio>(entity =>
{
    entity.HasIndex(e => e.CarId, "IX_Radios_CarId")
        .IsUnique();
    entity.HasOne(d => d.CarNavigation)
        .WithOne(p => p.RadioNavigation)
        .HasForeignKey<Radio>(d => d.CarId);
});
```

如果在主体实体上定义关系，仍会向依赖实体添加唯一索引。以下是使用主体实体定义关系并指定依赖实体上索引名称的 `Car` 和 `Radio` 实体之间的关系代码：

```csharp
modelBuilder.Entity<Radio>(entity =>
{
    entity.HasIndex(e => e.CarId, "IX_Radios_CarId")
        .IsUnique();
});

modelBuilder.Entity<Car>(entity =>
{
    entity.HasOne(d => d.RadioNavigation)
        .WithOne(p => p.CarNavigation)
        .HasForeignKey<Radio>(d => d.CarId);
});
```

## 多对多关系

多对多关系使用 Fluent API 可以更加灵活地定制。外键字段名称、索引名称和级联行为都可以在定义关系的语句中设置。它还允许直接指定中间表，从而可以添加额外字段并简化查询。

首先添加一个 `CarDriver` 实体：

```csharp
//CarDriver.cs
namespace AutoLot.Samples.Models;

[Table("InventoryToDrivers", Schema = "dbo")]
public class CarDriver : BaseEntity
{
    public int DriverId {get;set;}
    [ForeignKey(nameof(DriverId))]
    public Driver DriverNavigation {get;set;}
    [Column("InventoryId")]
    public int CarId {get;set;}
    [ForeignKey(nameof(CarId))]
    public Car CarNavigation {get;set;}
}
```

在 `ApplicationDbContext` 中为新实体添加 `DbSet<T>`：

```csharp
public DbSet<CarDriver> CarsToDrivers {get;set;}
```

接下来，更新 `Car` 实体，为新的 `CarDriver` 实体添加导航属性：

```csharp
public class Car : BaseEntity
{
    ...
}
```



`[InverseProperty(nameof(CarDriver.CarNavigation))]`
`public IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();`

现在，更新 `Driver` 实体中指向 `CarDriver` 实体的导航属性：

```csharp
public class Driver : BaseEntity
{
    [InverseProperty(nameof(CarDriver.DriverNavigation))]
    public IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();
}
```

最后，添加多对多关系的 Fluent API 代码：

```csharp
modelBuilder.Entity<Car>()
    .HasMany(p => p.Drivers)
    .WithMany(p => p.Cars)
    .UsingEntity<CarDriver>(
        j => j
            .HasOne(cd => cd.DriverNavigation)
            .WithMany(d => d.CarDrivers)
            .HasForeignKey(nameof(CarDriver.DriverId))
            .HasConstraintName("FK_InventoryDriver_Drivers_DriverId")
            .OnDelete(DeleteBehavior.Cascade),
        j => j
            .HasOne(cd => cd.CarNavigation)
            .WithMany(c => c.CarDrivers)
            .HasForeignKey(nameof(CarDriver.CarId))
            .HasConstraintName("FK_InventoryDriver_Inventory_InventoryId")
            .OnDelete(DeleteBehavior.ClientCascade),
        j =>
        {
            j.HasKey(cd => new { cd.CarId, cd.DriverId });
        });
```

## 从迁移中排除实体

如果一个实体在多个 `DbContext` 之间共享，每个 `DbContext` 都会在迁移文件中为该实体的创建或更改生成代码。这会导致问题，因为如果更改已存在于数据库中，第二个迁移脚本将会失败。在 EF Core 5 之前，唯一的解决方法是手动编辑其中一个迁移文件以移除这些更改。

在 EF Core 5 中，`DbContext` 可以将实体标记为从迁移中排除，让其他 `DbContext` 成为该实体的记录系统。以下代码展示了如何将实体从迁移中排除：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<LogEntry>().ToTable("Logs", t => t.ExcludeFromMigrations());
}
```

## 使用 `IEntityTypeConfiguration` 类

正如你在使用 Fluent API 的这个阶段可能已经推测到的，随着模型变得越来越复杂，`OnModelCreating()` 方法可能会变得相当冗长（且难以处理）。EF Core 6 中引入的 `IEntityTypeConfiguration` 接口和 `EntityTypeConfiguration` 属性允许将实体的 Fluent API 配置移动到其自己的类中。这使得 `ApplicationDbContext` 更加简洁，并支持关注点分离的设计原则。

首先，在 `Models` 目录中创建一个名为 `Configuration` 的新目录。在此新目录中，添加一个名为 `CarConfiguration.cs` 的新文件，将其设为公共类，并实现 `IEntityTypeConfiguration<Car>` 接口，如下所示：

```csharp
namespace AutoLot.Samples.Models.Configuration;

public class CarConfiguration : IEntityTypeConfiguration<Car>
{
    public void Configure(EntityTypeBuilder<Car> builder)
    {
    }
}
```

接下来，将 `ApplicationDbContext` 中 `OnModelCreating()` 方法里关于 `Car` 实体的配置内容，移动到 `CarConfiguration` 类的 `Configure()` 方法中。将 `entity` 变量替换为 `builder` 变量，使 `Configure()` 方法如下所示：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    builder.ToTable("Inventory", "dbo");
    builder.HasKey(e => e.Id);
    builder.HasIndex(e => e.MakeId, "IX_Inventory_MakeId");
    builder.Property(e => e.Color)
        .IsRequired()
        .HasMaxLength(50)
        .HasDefaultValue("Black");
    builder.Property(e => e.PetName)
        .IsRequired()
        .HasMaxLength(50);
    builder.Property(e => e.DateBuilt).HasDefaultValueSql("getdate()");
    builder.Property(e => e.IsDrivable)
        .HasField("_isDrivable")
        .HasDefaultValue(true);
    builder.Property(e => e.TimeStamp)
        .IsRowVersion()
        .IsConcurrencyToken();
    builder.Property(e => e.Display).HasComputedColumnSql("[PetName] + ' (' + [Color] + ')'", stored: true);
    builder.HasOne(d => d.MakeNavigation)
        .WithMany(p => p.Cars)
        .HasForeignKey(d => d.MakeId)
        .OnDelete(DeleteBehavior.ClientSetNull)
        .HasConstraintName("FK_Inventory_Makes_MakeId");
}
```

此配置也适用于 `Car` 和 `Driver` 之间的流畅多对多配置。你可以选择将配置添加到 `CarConfiguration` 类中，或者创建一个 `DriverConfiguration` 类。对于此示例，将其移动到 `CarConfiguration` 类的 `Configure()` 方法末尾：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    // ... (之前的配置代码)
    builder
        .HasMany(p => p.Drivers)
        .WithMany(p => p.Cars)
        .UsingEntity<CarDriver>(
            j => j
                .HasOne(cd => cd.DriverNavigation)
                .WithMany(d => d.CarDrivers)
                .HasForeignKey(nameof(CarDriver.DriverId))
                .HasConstraintName("FK_InventoryDriver_Drivers_DriverId")
                .OnDelete(DeleteBehavior.Cascade),
            j => j
                .HasOne(cd => cd.CarNavigation)
                .WithMany(c => c.CarDrivers)
                .HasForeignKey(nameof(CarDriver.CarId))
                .HasConstraintName("FK_InventoryDriver_Inventory_InventoryId")
                .OnDelete(DeleteBehavior.ClientCascade),
            j =>
            {
                j.HasKey(cd => new { cd.CarId, cd.DriverId });
            });
}
```

更新 `GlobalUsings.cs` 文件，以包含配置类的新命名空间：

```csharp
global using AutoLot.Samples.Models.Configuration;
```

将 `OnModelBuilding()` 方法（位于 `ApplicationDbContext.cs` 类中）中配置 `Car` 类以及 `Car` 到 `Driver` 多对多关系的所有代码，替换为以下单行代码：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    // ...
}
```

`Car` 类的最后一步是添加 `EntityTypeConfiguration` 属性：

```csharp
[Table("Inventory", Schema = "dbo")]
[Index(nameof(MakeId), Name = "IX_Inventory_MakeId")]
[EntityTypeConfiguration(typeof(CarConfiguration))]
public class Car : BaseEntity
{
    // ...
}
```

接下来，对 `Radio` 的 Fluent API 代码重复相同的步骤。创建一个名为 `RadioConfiguration` 的新类，实现 `IEntityTypeConfiguration<Radio>` 接口，并从 `ApplicationDbContext` 的 `OnModelBuilding()` 方法中添加代码：

```csharp
namespace AutoLot.Samples.Models.Configuration;

public class RadioConfiguration : IEntityTypeConfiguration<Radio>
{
    public void Configure(EntityTypeBuilder<Radio> builder)
    {
        builder.Property(e => e.CarId).HasColumnName("InventoryId");
        builder.HasIndex(e => e.CarId, "IX_Radios_CarId").IsUnique();
        builder.HasOne(d => d.CarNavigation)
            .WithOne(p => p.RadioNavigation)
            .HasForeignKey<Radio>(d => d.CarId);
    }
}
```

更新 `ApplicationDbContext` 中的 `OnModelCreating()` 方法：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
}
```

最后，将 `EntityTypeConfiguration` 属性添加到 `Radio` 类：

```csharp
[Table("Radios", Schema = "dbo")]
[EntityTypeConfiguration(typeof(RadioConfiguration))]
public class Radio : BaseEntity
{
    // ...
}
```

虽然这并没有减少代码的总行数，但这项新功能使 `ApplicationDbContext` 变得简洁得多。

## 约定、注解和 Fluent API，天哪！

在阅读本章的此时，你可能想知道应该使用这三种选项中的哪一种来塑造你的实体及其彼此之间以及与数据存储之间的关系。答案是三者都用。约定始终处于活动状态（除非你使用数据注解或 Fluent API 覆盖它们）。数据注解几乎可以完成 Fluent API 方法能做的所有事情，并将信息保留在实体类本身中，这可以提高代码的可读性和可维护性。Fluent API 是三者中最强大的。无论你使用数据注解还是 Fluent API，都要知道数据注解会覆盖内置约定，而 Fluent API 的方法会覆盖所有其他内容。

## 拥有的实体类型



当两个或多个实体包含相同的属性集时，就会出现这种情况。在 EF Core 2.0 版本中，首次引入了使用 C# 类作为实体的属性来为另一个实体定义属性集合的方法。当标记了 `[Owned]` 特性（或通过 Fluent API 配置）的类型作为实体的属性添加时，EF Core 会将 `[Owned]` 实体类中的所有属性添加到所属实体中。

这增加了 C# 代码重用的可能性。

在后台，EF Core 将此视为一对一关系。被拥有的类是依赖实体，而拥有类则是主体实体。被拥有的类，即使被视为一个实体，也不能脱离拥有实体而存在。来自被拥有类型的默认列名将格式化为 `导航属性名 _ 被拥有实体属性名`（例如，`PersonalNavigation_FirstName`）。可以使用 Fluent API 更改默认名称。

以这个 `Person` 类为例（注意 `Owned` 特性）：

```csharp
namespace AutoLot.Samples.Models;

[Owned]
public class Person
{
    [Required, StringLength(50)]
    public string FirstName { get; set; }

    [Required, StringLength(50)]
    public string LastName { get; set; }
}
```

有了这个类，我们就可以用新的 `Person` 类替换 `Driver` 类上的 `FirstName` 和 `LastName` 属性：

```csharp
namespace AutoLot.Samples.Models;

[Table("Drivers", Schema = "dbo")]
public class Driver : BaseEntity
{
    public Person PersonInfo { get; set; } = new Person();
    public IEnumerable<Car> Cars { get; set; } = new List<Car>();

    [InverseProperty(nameof(CarDriver.DriverNavigation))]
    public IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();
}
```

默认情况下，这两个 `Person` 属性会被映射到名为 `PersonInfo_FirstName` 和 `PersonInfo_LastName` 的列。要更改此设置，首先在 `Configuration` 文件夹中添加一个名为 `DriverConfiguration.cs` 的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Samples.Models.Configuration;

public class DriverConfiguration : IEntityTypeConfiguration<Driver>
{
    public void Configure(EntityTypeBuilder<Driver> builder)
    {
        builder.OwnsOne(o => o.PersonInfo,
            pd =>
            {
                pd.Property<string>(nameof(Person.FirstName))
                    .HasColumnName(nameof(Person.FirstName))
                    .HasColumnType("nvarchar(50)");
                pd.Property<string>(nameof(Person.LastName))
                    .HasColumnName(nameof(Person.LastName))
                    .HasColumnType("nvarchar(50)");
            });
    }
}
```

更新 `ApplicationDbContext.OnConfiguring()` 方法：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
}
```

最后，更新 `Driver` 类：

```csharp
[Table("Drivers", Schema = "dbo")]
[EntityTypeConfiguration(typeof(DriverConfiguration))]
public class Driver : BaseEntity
{
    // ...
}
```

`Drivers` 表更新如下（请注意，`FirstName` 和 `LastName` 列的可空性与 `Person` 被拥有实体上的 `Required` 数据注释不匹配）：

```sql
CREATE TABLE [dbo].Drivers NOT NULL,
    [FirstName] NVARCHAR NULL,
    [LastName] NVARCHAR NULL,
    [TimeStamp] [TIMESTAMP] NULL,
    CONSTRAINT [PK_Drivers] PRIMARY KEY CLUSTERED
    (
        [Id] ASC
    ) WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
```

尽管 `Person` 类在其两个属性上都使用了 `Required` 数据注释，但 SQL Server 列都被设置为 `NULL`。这是由于迁移系统在将拥有的实体与*可选*关系一起使用时，其处理方式存在一个问题。



要纠正这个问题，有几种选择。第一种是启用 C#可为空引用类型（在项目级别或类中）。这使得`PersonInfo`导航属性不可为空，EF Core 会遵循这一点，并相应地配置自有实体中的列。另一种选择是添加 Fluent API 语句，将该导航属性设为必需。

```
public class DriverConfiguration : IEntityTypeConfiguration<Driver>
{
    public void Configure(EntityTypeBuilder<Driver> builder)
    {
        ...
        builder.Navigation(d => d.PersonInfo).IsRequired(true);
    }
}
```

这会更新`Person`自有类型的属性，使其在 SQL Server 中设置为非空列：

```
CREATE TABLE [dbo].Drivers NOT NULL,
    [FirstName] NVARCHAR NOT NULL,
    [LastName] NVARCHAR NOT NULL,
    [TimeStamp] [TIMESTAMP] NULL,
    CONSTRAINT [PK_Drivers] PRIMARY KEY CLUSTERED 
    (
        [Id] ASC
    )WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF,
           IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON,
           OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
```

使用自有类型时有四个限制：

- 不能为自有类型创建`DbSet<T>`。
- 不能在`ModelBuilder`上使用自有类型调用`Entity<T>()`。
- 自有实体类型的实例不能在多个所有者之间共享。
- 自有实体类型不能有继承层次结构。

自有实体还有其他可探索的选项，包括集合、表拆分和嵌套。这些都已超出本书范围。要了解更多信息，请查阅 EF Core 关于自有实体的文档：[`docs.microsoft.com/en-us/ef/core/modeling/owned-entities`](https://docs.microsoft.com/en-us/ef/core/modeling/owned-entities)。

## 查询类型

查询类型是用于表示视图、SQL 语句或无主键表的`DbSet<T>`集合。EF Core 的早期版本使用`DbQuery<T>`来实现这些功能，但从 EF Core 3.x 开始，`DbQuery`类型已被淘汰。查询类型通过`DbSet<T>`属性添加到派生的`DbContext`中，并配置为无键。

查询类型通常用于表示表的组合，例如结合`Make`和`Inventory`表的详细信息。以下面的查询为例：

```
SELECT m.Id MakeId, m.Name Make,
       i.Id CarId, i.IsDrivable, i.Display, i.DateBuilt, i.Color, i.PetName
FROM dbo.Makes m
INNER JOIN dbo.Inventory i ON i.MakeId = m.Id
```

要保存此查询的结果，请创建一个名为`ViewModels`的新文件夹，并在该文件夹中创建一个名为`CarMakeViewModel`的新类：

```
namespace AutoLot.Samples.ViewModels;

[Keyless]
public class CarMakeViewModel
{
    public int MakeId { get; set; }
    public string Make { get; set; }
    public int CarId { get; set; }
    public bool IsDrivable { get; set; }
    public string Display { get; set; }
    public DateTime DateBuilt { get; set; }
    public string Color { get; set; }
    public string PetName { get; set; }

    [NotMapped]
    public string FullDetail => $" The {Color} {Make} is named {PetName}";

    public override string ToString() => FullDetail;
}
```

`Keyless`属性指示 EF Core 此实体是一个查询类型，永远不会用于更新，并且在查询时将从更改跟踪器中排除。注意使用`NotMapped`属性来创建一个显示字符串，该字符串将多个属性组合成一个可读的字符串。更新`ApplicationDbContext`以包含视图模型的`DbSet<T>`：

```
public class ApplicationDbContext : DbContext
{
    ...
    public DbSet<Car> Cars { get; set; }
    public DbSet<Make> Makes { get; set; }
    public DbSet<Radio> Radios { get; set; }
    public DbSet<Driver> Drivers { get; set; }
    public DbSet<CarMakeViewModel> CarMakeViewModels { get; set; }
    ...
}
```

更新`GlobalUsings.cs`文件，以包含视图模型和配置（接下来将创建）的新命名空间。



`global using AutoLot.Samples.ViewModels;`

`global using AutoLot.Samples.ViewModels.Configuration;`

其余配置在 Fluent API 中完成。在 `ViewModels` 文件夹下新建一个名为 `Configuration` 的文件夹，并在该文件夹中创建一个名为 `CarMakeViewModelConfiguration` 的新类，然后将代码更新如下：

```
namespace AutoLot.Samples.ViewModels.Configuration;

public class CarMakeViewModelConfiguration : IEntityTypeConfiguration<CarMakeViewModel>
{
    public void Configure(EntityTypeBuilder<CarMakeViewModel> builder)
    {
    }
}
```

更新 `CarMakeViewModel` 类，添加 `EntityTypeConfiguration` 特性：

```
[Keyless]
[EntityTypeConfiguration(typeof(CarMakeViewModelConfiguration))]
public class CarMakeViewModel : INonPersisted
{
    ...
}
```

将 `OnModelCreating()` 方法更新如下：

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarMakeViewModelConfiguration().Configure(modelBuilder.Entity<CarMakeViewModel>());
}
```

以下示例将实体设置为无键，并将查询类型映射到原始 SQL 查询。如果模型上已存在 `Keyless` 数据注解，则无需使用 `HasNoKey()` Fluent API 方法，反之亦然，但此处为完整起见仍展示该方法：

```
public void Configure(EntityTypeBuilder<CarMakeViewModel> builder)
{
    builder.HasNoKey().ToSqlQuery(@"
        SELECT m.Id MakeId, m.Name Make, i.Id CarId, i.IsDrivable,
               i.DisplayName, i.DateBuilt, i.Color, i.PetName
        FROM dbo.Makes m
        INNER JOIN dbo.Inventory i ON i.MakeId = m.Id");
}
```

查询类型也可以映射到数据库视图。假设存在一个名为 `dbo.CarMakeView` 的视图，配置将如下所示：

```
builder.HasNoKey().ToView("CarMakeView", "dbo");
```

**注意：** 使用 EF Core 迁移更新数据库时，映射到视图的查询类型不会作为表创建。未映射到视图的查询类型会作为无键表创建。

如果不希望视图模型映射到数据库中的表，且没有可映射的视图，请使用 `ToTable()` 方法的以下重载来从迁移中排除该项：

```
builder.ToTable( x => x.ExcludeFromMigrations());
```

查询类型可使用的最后一种机制是 `FromSqlRaw()` 和 `FromSqlInterpolated()` 方法。这些将在下一章详细讨论，但这里先预览一下：

```
var records = context.CarMakeViewModel.FromSqlRaw(
    @" SELECT m.Id MakeId, m.Name Make, i.Id CarId, i.IsDrivable,
              i.Display, i.DateBuilt, i.Color, i.PetName
       FROM dbo.Makes m
       INNER JOIN dbo.Inventory i ON i.MakeId = m.Id ");
```

## 灵活的查询/表映射

EF Core 5 引入了将同一个类映射到多个数据库对象的能力。这些对象可以是表、视图或函数。例如，第 20 章的 `CarViewModel` 可以映射到返回包含 `Car` 数据的制造商名称的视图以及 `Inventory` 表。EF Core 随后将从视图查询，并将更新发送到表。

```
modelBuilder.Entity<CarViewModel>()
    .ToTable("Inventory")
    .ToView("InventoryWithMakesView");
```

## 查询执行

数据检索查询是通过针对 `DbSet<T>` 属性编写的 LINQ 查询创建的。LINQ 查询由数据库提供程序的 LINQ 转换引擎转换为特定于数据库的语言（例如 T-SQL），并在服务器端执行。多记录（或潜在多记录）LINQ 查询直到对查询进行迭代（例如使用 `foreach`）或绑定到用于显示的控件（如数据网格）时才会执行。这种延迟执行允许在代码中构建查询，而不会因与数据库的频繁交互或检索超出预期的记录而影响性能。



例如，要从数据库中获取所有黄色的 `Car` 记录，请执行以下查询：

```
//工厂模式不应如此使用，但这只是演示代码 :-)
var context = new ApplicationDbContextFactory().CreateDbContext(null);
var cars = context.Cars.Where(x=>x.Color == "Yellow");
```

由于延迟执行，实际上直到遍历结果时才会查询该数据库。若要让查询立即执行，请使用 `ToList()`。

```
var listOfCars = context.Cars.Where(x=>x.Color == "Yellow").ToList();
```

由于查询在触发前不会执行，因此可以通过多行代码逐步构建。以下代码示例的执行结果与上一个示例相同：

```
var query = context.Cars.AsQueryable();
query = query.Where(x=>x.Color == "Yellow");
var moreCars = query.ToList();
```

单记录查询（例如使用 `First()`/`FirstOrDefault()` 时）会在调用操作（如 `FirstOrDefault()`）时立即执行，而创建、更新和删除语句则在执行 `DbContext.SaveChanges()` 方法时立即执行。

> **注意** 下一章将详细介绍如何执行 CRUD 操作。

## 混合客户端-服务器评估

EF Core 的早期版本引入了混合服务器端和客户端执行的能力。这意味着可以在 LINQ 语句中间使用 C# 函数，这实际上否定了我在上一段中描述的内容。C# 函数之前的部分会在服务器端执行，但之后所有结果（在该查询点）都会被带回客户端，然后剩余的查询会作为 LINQ to Objects 执行。这最终导致的问题比解决的问题还多，随着 EF Core 3.1 的发布，此功能已被更改。现在，只有 LINQ 语句的最后一个节点可以在客户端执行。

## 跟踪查询与非跟踪查询

当数据从数据库读取到具有主键的 `DbSet<T>` 实例时，实体（默认情况下）会被更改跟踪器跟踪。这通常是应用程序中所需的行为。对项目的任何更改都可以通过调用派生 `DbContext` 实例上的 `SaveChanges()` 持久化到数据库，而无需您进行任何额外工作。此外，一旦实例被更改跟踪器跟踪，后续对同一项目（基于主键）的任何数据库调用都将导致项目更新，而不会重复创建。

然而，有时您可能需要从数据库中获取一些数据，但又不希望被更改跟踪器跟踪。原因可能是性能（跟踪大量记录的原始值和当前值会增加内存压力），或者您知道这些记录永远不会被需要数据的应用程序部分更改。

要将数据加载到 `DbSet<T>` 实例中而不将其添加到 `ChangeTracker`，请在 LINQ 语句中添加 `AsNoTracking()`。这会指示 EF Core 检索数据而不将其添加到 `ChangeTracker` 中。例如，要加载 `Car` 记录而不将其添加到 `ChangeTracker`，请执行以下操作：

```
var untrackedCar = context.Cars.Where(x=>x.Id == 1).AsNoTracking();
```

这样做的好处是不会增加潜在的内存压力，但有一个潜在缺点：后续检索同一 `Car` 的调用会创建该记录的额外副本。为了在消耗更多内存和执行速度稍慢的情况下，确保未映射的 `Car` 只有一个实例，可以修改查询如下：

```
var untrackedWithIdResolution = context.Cars.Where(x=>x.Id == 1).AsNoTrackingWithIdentityResolution();
```

查询类型永远不会被跟踪，因为它们无法更新。使用灵活的查询/表映射时例外。在这种情况下，实例默认会被跟踪，以便它们可以持久化到目标表。

## Code First 与 Database First



无论你是构建新应用程序，还是将 EF Core 添加到现有应用程序中，你都会面临两种情况：要么有一个需要处理的现有数据库，要么还没有数据库，需要创建一个。

`Code first`（代码优先）意味着你在代码中创建并配置实体类和派生的 `DbContext`，然后使用迁移来更新数据库。大多数全新项目或新项目都是这样开发的。其优势在于，在构建应用程序时，你的实体将根据应用程序的需求不断演变。迁移机制能保持数据库同步，因此数据库设计会随应用程序一同演进。这种渐进式的设计流程在敏捷开发团队中很受欢迎，因为你可以在合适的时间构建合适的部分。

## 第 21 章 ■ 介绍 Entity Framework Core

如果你已有数据库，或者更倾向于让数据库设计驱动应用程序，这被称为 `database first`（数据库优先）。你无需手动创建派生的 `DbContext` 和所有实体，而是从数据库搭建（scaffold）这些类。当数据库发生变化时，你需要重新搭建类，以使代码与数据库保持同步。实体或派生 `DbContext` 中的任何自定义代码都必须放在分部类中，这样在重新搭建类时就不会被覆盖。幸运的是，搭建过程正是为此目的而创建分部类的。

无论你选择哪种方法，`code first` 还是 `database first`，要知道这本质上是一种承诺。如果使用 `code first`，所有更改都针对实体和上下文类进行，并通过迁移更新数据库。如果采用 `database first`，所有更改都必须在数据库中进行，然后重新搭建类。通过一定的努力和规划，你可以从 `database first` 切换到 `code first`（反之亦然），但你不应该同时手动修改代码和数据库。

## EF Core 全局工具 CLI 命令

`dotnet-ef` 全局 CLI 工具 EF Core 工具集包含将现有数据库搭建为代码、创建/删除数据库迁移以及对数据库进行操作（更新、删除等）所需的命令。在使用 `dotnet-ef` 全局工具之前，必须使用以下命令进行安装：

```
dotnet tool install --global dotnet-ef --version 6.0.0
```

> **注意** 如果你安装了较早版本的 EF Core 命令行工具，则需要先卸载旧版本，再安装最新版本。要卸载全局工具，请使用：
> ```
> dotnet tool uninstall --global dotnet-ef
> ```

要测试安装，请打开命令提示符并输入以下命令：

```
dotnet ef
```

如果工具安装成功，你将看到 EF Core 独角兽（团队吉祥物）和可用命令列表，如下所示（独角兽在屏幕上看起来更漂亮）：

```
_/\__
---==/ \\
___ ___ |. \|\
| __|| __| | ) \\\
| _| | _| \_/ | //|\\
|___||_| / \\\/\\
Entity Framework Core .NET 命令行工具 6.0.0
用法: dotnet ef [options] [command]
选项:
  --version         显示版本信息
  -h|--help         显示帮助信息
  -v|--verbose      显示详细输出。
  --no-color        不彩色化输出。
  --prefix-output   在输出前添加级别前缀。
命令:
  database          管理数据库的命令。
  dbcontext         管理 DbContext 类型的命令。
  migrations        管理迁移的命令。
使用 "dotnet ef [command] --help" 获取有关某个命令的更多信息。
```

表 21-9 描述了 EF Core 全局工具中的三个主要命令。每个主要命令都有额外的子命令。与所有 .NET 命令一样，每个命令都有一个丰富的帮助系统，可以通过输入 `-h` 和命令来访问。

**表 21-9.** EF Core 工具命令

| 命令        | 功能说明                                                     |
|------------|--------------------------------------------------------------|
| `Database` | 管理数据库的命令。子命令包括 `drop` 和 `update`。 |
| `DbContext`| 管理 `DbContext` 类型的命令。子命令包括 `scaffold`、`list` 和 `info`。 |



