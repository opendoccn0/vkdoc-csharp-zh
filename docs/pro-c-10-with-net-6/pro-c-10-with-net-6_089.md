# 核心需求是让 EF Core *相信*迁移已应用

幸运的是，借助 EF Core 完成大部分工作，这很简单。首先，使用以下命令从迁移中创建 SQL 脚本：`dotnet ef migrations script --idempotent -o FirstMigration.sql`

该脚本的相关部分是创建 `__EFMigrationsHistory` 表，然后将迁移记录插入表中以表明迁移已应用的部分。将这些代码片段复制到 Azure Data Studio 或 SQL Server Manager Studio 的新查询中。以下是所需的 SQL 代码（你的时间戳会有所不同）：

```sql
IF OBJECT_ID(N'[__EFMigrationsHistory]') IS NULL
BEGIN
    CREATE TABLE [__EFMigrationsHistory] (
        [MigrationId] nvarchar(150) NOT NULL,
        [ProductVersion] nvarchar(32) NOT NULL,
        CONSTRAINT [PK___EFMigrationsHistory] PRIMARY KEY ([MigrationId])
    );
END;
GO

...

IF NOT EXISTS(SELECT * FROM [__EFMigrationsHistory] WHERE [MigrationId] = N'20210703194100_Initial')
BEGIN
    INSERT INTO [__EFMigrationsHistory] ([MigrationId], [ProductVersion])
    VALUES (N'20210703194100_Initial', N'6.0.0');
END;
GO
```

现在，如果你运行 `list` 命令，它将不再显示 Initial 迁移为待处理状态。应用了初始迁移后，项目和数据库保持同步，开发可以继续采用代码优先的方式。

在继续数据库开发之前，需要创建项目的自定义异常。

## 创建 GlobalUsings 文件

为了整理项目中的代码，我们将利用 C# 10 中关于全局 using 语句的新特性。将 `AutoLot.Dal` 和 `AutoLot.Models` 项目中的 `Class1.cs` 文件重命名为 `GlobalUsings.cs`。清除每个文件中的所有代码，并替换为以下内容：

```csharp
//AutoLot.Dal
//GlobalUsings.cs

global using AutoLot.Dal.EfStructures;
global using AutoLot.Dal.Exceptions;
global using AutoLot.Models.Entities;
global using AutoLot.Models.Entities.Configuration;
global using AutoLot.Models.Entities.Base;
global using System.Data;
global using System.Linq.Expressions;
global using Microsoft.Data.SqlClient;
global using Microsoft.EntityFrameworkCore;
global using Microsoft.EntityFrameworkCore.ChangeTracking;
global using Microsoft.EntityFrameworkCore.Design;
global using Microsoft.EntityFrameworkCore.Metadata;
global using Microsoft.EntityFrameworkCore.Migrations;
global using Microsoft.EntityFrameworkCore.Query;
global using Microsoft.EntityFrameworkCore.Storage;
global using Microsoft.Extensions.DependencyInjection;
```

```csharp
//AutoLot.Models
//GlobalUsings.cs

global using AutoLot.Models.Entities.Base;
global using AutoLot.Models.Entities.Owned;
global using AutoLot.Models.Entities.Configuration;
global using Microsoft.EntityFrameworkCore;
global using Microsoft.EntityFrameworkCore.Metadata.Builders;
global using System.ComponentModel;
global using System.ComponentModel.DataAnnotations;
global using System.ComponentModel.DataAnnotations.Schema;
global using System.Globalization;
global using System.Xml.Linq;
```

> **注意：** 一次性添加所有命名空间会导致代码无法编译，因为这里列出的所有命名空间尚不存在。通常，你会在开发项目时逐步向此文件添加内容。我们在这里一次性添加大部分命名空间，是为了在已经很长的章节中节省篇幅。

## 创建自定义异常

异常处理中一种常见模式是捕获系统异常（和/或 EF Core 异常，如本例所示），记录异常，然后抛出自定义异常。如果在上游方法中捕获到自定义异常，开发人员就知道该异常已被记录，只需在当前代码块中适当处理该异常即可。

在 `AutoLot.Dal` 项目中创建一个名为 `Exceptions` 的新目录。在该目录中，创建四个新的类文件：`CustomException.cs`、`CustomConcurrencyException.cs`、`CustomDbUpdateException.cs` 和



`CustomRetryLimitExceededException.cs`。所有四个文件如下所示：

```csharp
//CustomException.cs
namespace AutoLot.Dal.Exceptions;

public class CustomException : Exception
{
    public CustomException() {}
    public CustomException(string message) : base(message) { }
    public CustomException(string message, Exception innerException)
        : base(message, innerException) { }
}
```

```csharp
//CustomConcurrencyException.cs
namespace AutoLot.Dal.Exceptions;

public class CustomConcurrencyException : CustomException
{
    public CustomConcurrencyException() { }
    public CustomConcurrencyException(string message) : base(message) { }
    public CustomConcurrencyException(
        string message, DbUpdateConcurrencyException innerException)
        : base(message, innerException) { }
}
```

```csharp
//CustomDbUpdateException.cs
namespace AutoLot.Dal.Exceptions;

public class CustomDbUpdateException : CustomException
{
    public CustomDbUpdateException() { }
    public CustomDbUpdateException(string message) : base(message) { }
    public CustomDbUpdateException(
        string message, DbUpdateException innerException)
        : base(message, innerException) { }
}
```

```csharp
//CustomRetryLimitExceededException.cs
namespace AutoLot.Dal.Exceptions;

public class CustomRetryLimitExceededException : CustomException
{
    public CustomRetryLimitExceededException() { }
    public CustomRetryLimitExceededException(string message)
        : base(message) { }
    public CustomRetryLimitExceededException(
        string message, RetryLimitExceededException innerException)
        : base(message, innerException) { }
}
```

> **注意**：自定义异常处理已在第[7 章](https://doi.org/10.1007/978-1-4842-7869-7_7)中详细讨论。

## 最终确定实体和视图模型

本节将脚手架生成的实体更新为最终版本，添加前两章中的额外实体，并添加一个日志实体。

> **注意**：在完成本节之前，你的项目将无法编译。

### 实体

在`AutoLot.Models`项目的`Entities`目录中，你将找到六个文件，分别对应数据库中的每个表以及一个数据库视图。请注意，名称是单数形式而非复数形式（与数据库中的名称不同）。这是从 EF Core 5 开始的变化，其中复数化器在从数据库脚手架生成实体时默认启用。顾名思义，复数化器将单数实体名称映射到复数表名称，反之亦然。

前几章深入介绍了 EF Core 约定、数据注解和 Fluent API，因此本节大部分内容将是代码清单和简要说明。

### `BaseEntity`类

`BaseEntity`类将包含每个实体上都有的`Id`和`TimeStamp`列。在`AutoLot.Models`项目的`Entities`目录中创建一个名为`Base`的新目录。在此目录中，创建一个名为`BaseEntity.cs`的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Base;

public abstract class BaseEntity
{
    [Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Timestamp]
    public byte[] TimeStamp { get; set; }
}
```

所有实体（日志实体除外）将在接下来的章节中更新为使用此基类。

### 拥有的`Person`实体

`Customer`、`CreditRisk`和`Driver`实体都具有`FirstName`和`LastName`属性。每个实体中具有相同属性的实体可以从拥有的类中受益。虽然将这两个属性移动到一个拥有的类中是一个相对简单的示例，但拥有的实体有助于减少代码重复并提高一致性。

在`AutoLot.Models`项目的`Entities`目录中创建一个名为`Owned`的新目录。在此新目录中，创建一个名为`Person.cs`的新文件。将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Owned;

[Owned]
public class Person
{
    [Required, StringLength(50)]
    public string FirstName { get; set; }

    [Required, StringLength(50)]
    public string LastName { get; set; }
}
```


```csharp
[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
public string FullName { get; set; }
```

注意，额外的计算列将名称组合成`FullName`属性。拥有的类被配置为拥有类的一部分，因此列名映射和计算列的配置是`Customer`、`CreditRisk`和`Driver`配置的一部分。

### `Car`（`Inventory`）实体

`Inventory`表被脚手架生成为一个名为`Inventory`的实体类。我们将把实体名称改为`Car`，同时保留表名不变。这是将实体映射到不同名称表的一个示例。这很容易修复：将文件名改为`Car.cs`，并将类名改为`Car`。`Table`属性已经正确应用，因此只需添加`dbo`架构。请注意，架构参数是可选的，因为 SQL Server 默认使用`dbo`，但为了完整性我将其包含在内。命名空间也可以删除，因为它们已被全局命名空间覆盖。

```csharp
[Table("Inventory", Schema = "dbo")]
[Index(nameof(MakeId), Name = "IX_Inventory_MakeId")]
public partial class Car
{
    ...
}
```

接下来，继承`BaseEntity`，并移除`Id`（及其属性）和`TimeStamp`属性以及构造函数。以下是这些更改后的类代码：

```csharp
namespace AutoLot.Models.Entities;

[Table("Inventory", Schema = "dbo")]
[Index(nameof(MakeId), Name = "IX_Inventory_MakeId")]
public partial class Car : BaseEntity
{
    public int MakeId { get; set; }

    [Required]
    [StringLength(50)]
    public string Color { get; set; }

    [Required]
    [StringLength(50)]
    public string PetName { get; set; }

    [ForeignKey(nameof(MakeId))]
    [InverseProperty("Inventories")]
    public virtual Make Make { get; set; }

    [InverseProperty(nameof(Order.Car))]
    public virtual ICollection<Order> Orders { get; set; }
}
```

向`PetName`属性添加`DisplayName`属性，添加带有`DatabaseGenerated`属性的`Display`属性以保存来自 SQL Server 的计算值，并添加`Price`和`DateBuilt`属性。将代码更新为以下内容（更改部分以粗体显示）：

```csharp
[Required]
[StringLength(50)]
[DisplayName("Pet Name")]
public string PetName { get; set; }

[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
public string Display { get; set; }

public string Price { get; set; }

public DateTime? DateBuilt { get; set; }
```

> **注意**：`DisplayName`属性由 ASP.NET Core 使用，将在该部分中介绍。

`Make`导航属性需要重命名为`MakeNavigation`，并且反向属性使用的是魔术字符串而不是 C#的`nameof()`方法。以下是更新后的属性：

```csharp
[ForeignKey(nameof(MakeId))]
[InverseProperty(nameof(Make.Cars))]
public virtual Make MakeNavigation { get; set; }
```

> **注意**：这是一个典型的例子，说明为什么将属性命名为与类名相同会带来问题。如果属性名保留为`Make`，那么`nameof`函数将无法正常工作，因为这里的`Make`指的是*属性*而不是*类型*。

`Orders`导航属性的脚手架代码确实在反向属性中使用了`nameof()`方法，但由于所有引用导航属性都将添加后缀`Navigation`，因此需要更新。该导航属性的最终更改是将属性的类型改为`IEnumerable<Order>`而不是`ICollection<Order>`，并使用`new List<Order>()`进行初始化。这不是必需的更改，因为`ICollection<Order>`也能正常工作。我更喜欢在集合导航属性上使用较低级别的`IEnumerable<T>`（因为`IQueryable<T>`和`ICollection<T>`都派生自`IEnumerable<T>`）。将代码更新为以下内容：

```csharp
[InverseProperty(nameof(Order.CarNavigation))]
public virtual IEnumerable<Order> Orders { get; set; } = new List<Order>();
```


为`Driver`和`CarDriver`实体添加集合导航属性，为`Radio`实体添加引用导航属性：

```csharp
[InverseProperty(nameof(Driver.Cars))]
public virtual IEnumerable<Driver> Drivers { get; set; } = new List<Driver>();

[InverseProperty(nameof(CarDriver.CarNavigation))]
public virtual IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();

[InverseProperty(nameof(Radio.CarNavigation))]
public virtual Radio RadioNavigation { get; set; }
```

接下来，添加一个`NotMapped`属性，用于显示`Car`的`Make`值。如果相关的`Make`信息与`Car`记录一起从数据库中检索到，将显示`Make Name`。如果未检索到相关数据，该属性将显示“Unknown”。提醒一下，`NotMapped`属性不属于数据库，仅存在于实体上。添加以下代码：

```csharp
[NotMapped]
public string MakeName => MakeNavigation?.Name ?? "Unknown";
```

添加对`ToString()`方法的重写，以显示车辆信息。

```csharp
public override string ToString()
{
    // Since the PetName column could be empty, supply
    // the default name of **No Name**.
    return $"{PetName ?? "**No Name**"} is a {Color} {MakeNavigation?.Name} with ID {Id}.";
}
```

为`MakeId`添加`Required`和`DisplayName`属性。尽管`MakeId`属性由于不可为空，被 EF Core 视为必需属性，但我总是添加它以增强可读性和 UI 框架支持。更新代码以匹配以下内容：

```csharp
[Required]
[DisplayName("Make")]
public int MakeId { get; set; }
```

下一个更改是添加不可为空的`bool IsDrivable`属性，并附带一个可为空的后备字段和一个显示名称。

```csharp
private bool? _isDrivable;

[DisplayName("Is Drivable")]
public bool IsDrivable
{
    get => _isDrivable ?? true;
    set => _isDrivable = value;
}
```

`Car`类的最后一步是添加`EntityTypeConfiguration`属性：

```csharp
[Table("Inventory", Schema = "dbo")]
[Index(nameof(MakeId), Name = "IX_Inventory_MakeId")]
[EntityTypeConfiguration(typeof(CarConfiguration))]
public class Car : BaseEntity
{
    ...
}
```

至此，对`Car`实体类的更新已完成，以下是其完整代码：

```csharp
namespace AutoLot.Models.Entities;

[Table("Inventory", Schema = "dbo")]
[Index(nameof(MakeId), Name = "IX_Inventory_MakeId")]
[EntityTypeConfiguration(typeof(CarConfiguration))]
public partial class Car : BaseEntity
{
    [Required]
    [StringLength(50)]
    public string Color { get; set; }

    public string Price { get; set; }

    private bool? _isDrivable;

    [DisplayName("Is Drivable")]
    public bool IsDrivable
    {
        get => _isDrivable ?? true;
        set => _isDrivable = value;
    }

    public DateTime? DateBuilt { get; set; }

    [DatabaseGenerated(DatabaseGeneratedOption.Computed)]
    public string Display { get; set; }

    [Required]
    [StringLength(50)]
    [DisplayName("Pet Name")]
    public string PetName { get; set; }

    [Required]
    [DisplayName("Make")]
    public int MakeId { get; set; }

    [ForeignKey(nameof(MakeId))]
    [InverseProperty(nameof(Make.Cars))]
    public virtual Make MakeNavigation { get; set; }

    [InverseProperty(nameof(Radio.CarNavigation))]
    public virtual Radio RadioNavigation { get; set; }

    [InverseProperty(nameof(Driver.Cars))]
    public virtual IEnumerable<Driver> Drivers { get; set; } = new List<Driver>();

    [InverseProperty(nameof(CarDriver.CarNavigation))]
    public virtual IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();

    [InverseProperty(nameof(Order.CarNavigation))]
    public virtual IEnumerable<Order> Orders { get; set; } = new List<Order>();

    [NotMapped]
    public string MakeName => MakeNavigation?.Name ?? "Unknown";

    public override string ToString()
    {
        // Since the PetName column could be empty, supply
        // the default name of **No Name**.
        return $"{PetName ?? "**No Name**"} is a {Color} {MakeNavigation?.Name} with ID {Id}.";
    }
}
```

## 更新`ApplicationDbContext`类

由于`Inventory`类已重命名为`Car`，因此必须更新`ApplicationDbContext`类。找到



##### 排版后的内容

`DbSet<Inventory>`属性，并将该行更新为以下内容：

`public virtual DbSet<Car> Cars { get; set; }`

## 第 23 章 ■ 使用 Entity Framework Core 构建数据访问层

### `CarConfiguration`类

正如我们在第 21 章中所做的那样，我们将使用`IEntityTypeConfiguration<T>`来保存 Fluent API 代码。这将每个实体的配置保存在其自己的类中，从而显著减小`ApplicationDbContext.OnModelCreating()`方法的大小。首先，在`Entities`目录下创建一个名为`Configuration`的新目录。在此新目录中，添加一个名为`CarConfiguration.cs`的新文件，将其设为`public`，并实现`IEntityTypeConfiguration<Car>`接口，如下所示：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class CarConfiguration : IEntityTypeConfiguration<Car>
{
    public void Configure(EntityTypeBuilder<Car> builder)
    {
    }
}
```

接下来，将`Car`实体（注意它仍将被命名为`Inventory`）的配置内容从`ApplicationDbContext`中的`OnModelCreating()`方法移动到`CarConfiguration`类的`Configure()`方法中。每个实体的脚手架 Fluent API 代码都包裹在类似于以下的结构中：

```csharp
modelBuilder.Entity<Car>(entity =>
{
    //Fluent API code here
});
```

每个`IEntityTypeConfiguration<T>`都是强类型绑定到一个实体的，因此每个实体的外层代码是不需要的，只需要脚手架的内部代码。移动整个代码块，然后删除实体说明符。将每个内部代码块中的`entity`变量替换为`builder`变量，然后添加额外的 Fluent API 代码，使`Configure()`方法如下所示：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    builder.HasQueryFilter(c => c.IsDrivable);
    builder.Property(p => p.IsDrivable)
        .HasField("_isDrivable")
        .HasDefaultValue(true);
    builder.Property(e => e.DateBuilt).HasDefaultValueSql("getdate()");
    builder.Property(e => e.Display)
        .HasComputedColumnSql("[PetName] + ' (' + [Color] + ')'", stored: true);
    CultureInfo provider = new CultureInfo("en-us");
    NumberStyles style = NumberStyles.Number | NumberStyles.AllowCurrencySymbol;
    builder.Property(p => p.Price)
        .HasConversion(
            v => decimal.Parse(v, style, provider),
            v => v.ToString("C2"));
    builder.HasOne(d => d.MakeNavigation)
        .WithMany(p => p.Cars)
        .HasForeignKey(d => d.MakeId)
        .OnDelete(DeleteBehavior.ClientSetNull)
        .HasConstraintName("FK_Inventory_Makes_MakeId");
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

`Inventory`表将被配置为临时表，因此将以下内容添加到`Configure()`方法中：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    //为简洁起见省略
    builder.ToTable(b => b.IsTemporal(t =>
    {
        t.HasPeriodEnd("ValidTo");
        t.HasPeriodStart("ValidFrom");
        t.UseHistoryTable("InventoryAudit");
    }));
}
```

确保`OnModelBuilding()`方法（在`ApplicationDbContext.cs`类中）中所有配置`Inventory`类的代码都被删除，并在其位置添加以下单行代码：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    ...
}
```

## `Driver`实体

第 21 章添加了一个名为`Driver`的新实体，并建立了与`Car`实体的多对多关系。



由于该表不在第 20 章的数据库中，因此也未包含在我们的脚手架代码中。请在`Entities`文件夹中添加一个名为`Driver.cs`的新文件，并将文件中的代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities;

[Table("Drivers", Schema = "dbo")]

[EntityTypeConfiguration(typeof(DriverConfiguration))]

public class Driver : BaseEntity

{

public Person PersonInformation{ get; set; } = new Person();

[InverseProperty(nameof(Car.Drivers))]

public virtual IEnumerable<Car> Cars { get; set; } = new List<Car>();

[InverseProperty(nameof(CarDriver.DriverNavigation))]

public virtual IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();

}
```

## 更新 `ApplicationDbContext` 类

由于这是一个新表，必须在`ApplicationDbContext`类中添加一个新的`DbSet<Driver>`属性。请在`DbSet<T>`属性中添加以下内容：

```csharp
public virtual DbSet<Driver> Drivers { get; set; }
```

## `DriverConfiguration` 类

在`Configuration`文件夹中添加一个名为`DriverConfiguration.cs`的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class DriverConfiguration : IEntityTypeConfiguration<Driver>

{

public void Configure(EntityTypeBuilder<Driver> builder)

{

builder.OwnsOne(o => o. PersonInformation,

pd =>

{

pd.Property<string>(nameof(Person.FirstName))

.HasColumnName(nameof(Person.FirstName))

.HasColumnType("nvarchar(50)");

pd.Property<string>(nameof(Person.LastName))

.HasColumnName(nameof(Person.LastName))

.HasColumnType("nvarchar(50)");

pd.Property(p => p.FullName)

.HasColumnName(nameof(Person.FullName))

.HasComputedColumnSql("[LastName] + ', ' + [FirstName]");

});

builder.Navigation(d => d.PersonInformation).IsRequired(true);

}

}
```

`Driver`实体使用了`Person`拥有的属性，因此不能将其配置为临时表。

更新`ApplicationDbContext.OnModelCreating()`方法：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)

{

new CarConfiguration().Configure(modelBuilder.Entity<Car>());

new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());

}
```

## `CarDriver` 实体

继续配置`Car`和`Driver`之间的多对多关系，添加一个名为`CarDriver`的新类。将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities;

[Table("InventoryToDrivers", Schema = "dbo")]

[EntityTypeConfiguration(typeof(CarDriverConfiguration))]

public class CarDriver : BaseEntity

{

public int DriverId { get; set; }

[ForeignKey(nameof(DriverId))]

public virtual Driver DriverNavigation { get; set; }

[Column("InventoryId")]

public int CarId { get; set; }

[ForeignKey(nameof(CarId))]

public virtual Car CarNavigation { get; set; }

}
```

## 更新 `ApplicationDbContext` 类

由于这是一个新表，必须在`ApplicationDbContext`类中添加一个新的`DbSet<CarDriver>`属性。请在`DbSet<T>`属性中添加以下内容：

```csharp
public virtual DbSet<CarDriver> CarsToDrivers { get; set; }
```

## `CarDriverConfiguration` 类

由于`Car`类上存在针对不可驾驶车辆的查询过滤器，相关表（`CarDriver`和`Order`）需要对其导航属性应用相同的查询过滤器。在`Configuration`文件夹中添加一个名为`CarDriverConfiguration.cs`的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class CarDriverConfiguration : IEntityTypeConfiguration<CarDriver>

{

public void Configure(EntityTypeBuilder<CarDriver> builder)

{

builder.HasQueryFilter(cd=>cd.CarNavigation.IsDrivable);

}

}
```

`InventoryToDrivers`表将被配置为临时表，因此请在`Configure()`方法中添加以下内容：

```csharp
public void Configure(EntityTypeBuilder<CarDriver> builder)

{

//为简洁起见，省略了部分内容

builder.ToTable( b => b.IsTemporal(t =>

{

t.HasPeriodEnd("ValidTo");

t.HasPeriodStart("ValidFrom");

t.UseHistoryTable("InventoryToDriversAudit");

}));

}
```



更新`ApplicationDbContext.OnModelCreating()`方法：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarDriverConfiguration().Configure(modelBuilder.Entity<CarDriver>());
}
```

## Radio 实体

第 21 章还添加了一个名为`Radio`的新实体，并设置了与`Car`实体的一对一关系。

在`Entities`文件夹中添加一个名为`Radio.cs`的新文件，并将文件中的代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities;

[Table("Radios", Schema = "dbo")]
[EntityTypeConfiguration(typeof(RadioConfiguration))]
public class Radio : BaseEntity
{
    public bool HasTweeters { get; set; }
    public bool HasSubWoofers { get; set; }
    [Required, StringLength(50)]
    public string RadioId { get; set; }
    [Column("InventoryId")]
    public int CarId { get; set; }
    [ForeignKey(nameof(CarId))]
    public virtual Car CarNavigation { get; set; }
}
```

