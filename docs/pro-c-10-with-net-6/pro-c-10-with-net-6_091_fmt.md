# 第 23 章 ■ 使用 Entity Framework Core 构建数据访问层

## Customer 实体

`Customers` 表被脚手架生成为一个名为 `Customer` 的实体类。继承自 `BaseEntity` 并移除 `Id` 和 `TimeStamp` 属性。删除构造函数并添加带有模式的 `Table` 属性。移除 `FirstName` 和 `LastName` 属性，因为它们将被 `Person` 拥有的实体替换。这是该类代码当前的状态：

```csharp
namespace AutoLot.Models.Entities;

[Table("Customers", Schema = "dbo")]
public partial class Customer : BaseEntity
{
    [InverseProperty(nameof(CreditRisk.Customer))]
    public virtual ICollection<CreditRisk> CreditRisks { get; set; }
    [InverseProperty(nameof(Order.Customer))]
    public virtual ICollection<Order> Orders { get; set; }
}
```

与 `Car` 实体类似，这段代码仍然存在一些问题需要修复，并且必须添加拥有的实体。反向属性特性需要更新为 `Navigation` 后缀，并将类型更改为 `IEnumerable<T>` 并进行初始化。将代码更新为以下内容：

```csharp
[InverseProperty(nameof(CreditRisk.CustomerNavigation))]
public virtual IEnumerable<CreditRisk> CreditRisks { get; set; } = new List<CreditRisk>();
[InverseProperty(nameof(Order.CustomerNavigation))]
public virtual IEnumerable<Order> Orders { get; set; } = new List<Order>();
```

下一步是添加自有属性。该关系将在 Fluent API 中进一步配置。

```csharp
public Person PersonInformation { get; set; } = new Person();
```

最后一步是添加 `EntityTypeConfiguration` 特性。以下是完整的类，最终更新部分以粗体显示：

```csharp
namespace AutoLot.Models.Entities;

[Table("Customers", Schema = "dbo")]
[EntityTypeConfiguration(typeof(CustomerConfiguration))]
public partial class Customer : BaseEntity
{
    public Person PersonInformation { get; set; } = new Person();

    [InverseProperty(nameof(CreditRisk.CustomerNavigation))]
    public virtual IEnumerable<CreditRisk> CreditRisks { get; set; } = new List<CreditRisk>();

    [InverseProperty(nameof(Order.CustomerNavigation))]
    public virtual IEnumerable<Order> Orders { get; set; } = new List<Order>();
}
```

## `CustomerConfiguration` 类

在 `Configuration` 文件夹中添加一个名为 `CustomerConfiguration.cs` 的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class CustomerConfiguration : IEntityTypeConfiguration<Customer>
{
    public void Configure(EntityTypeBuilder<Customer> builder)
    {
        builder.OwnsOne(o => o.PersonInformation,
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

`Customer` 实体使用了 `Person` 自有属性，因此无法将其配置为临时表。删除 `ApplicationDbContext.OnModelCreating()` 方法中的 `Customer` 配置代码，并添加 `Customer` 的配置行：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarDriverConfiguration().Configure(modelBuilder.Entity<CarDriver>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
    new CustomerConfiguration().Configure(modelBuilder.Entity<Customer>());
}
```

## `Make` 实体

`Makes` 表被脚手架生成为一个名为 `Make` 的实体类。继承自 `BaseEntity` 并移除 `Id` 和 `TimeStamp` 属性。删除构造函数并添加带架构的 `Table` 特性。以下是该实体的当前状态：

```csharp
namespace AutoLot.Models.Entities;

[Table("Makes", Schema = "dbo")]
public partial class Make : BaseEntity
{
    [Required]
    [StringLength(50)]
    public string Name { get; set; }

    [InverseProperty(nameof(Inventory.Make))]
    public virtual ICollection<Inventory> Inventories { get; set; }
}
```

以下代码展示了修正后的 `Cars` 导航属性：将 `Inventory`/`Inventories` 引用重命名为 `Car`/`Cars`，类型更改为 `IEnumerable`，并添加了初始化器：

```csharp
[InverseProperty(nameof(Car.MakeNavigation))]
public virtual IEnumerable<Car> Cars { get; set; } = new List<Car>();
```

## `MakeConfiguration` 类

创建一个名为 `MakeConfiguration` 的新类，实现 `IEntityTypeConfiguration<Make>` 接口，并从 `ApplicationDbContext.OnModelBuilding()` 方法中添加代码：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class MakeConfiguration : IEntityTypeConfiguration<Make>
{
    public void Configure(EntityTypeBuilder<Radio> builder)
    {
    }
}
```

`Makes` 表将被配置为临时表，因此请在 `Configure()` 方法中添加以下内容：

```csharp
public void Configure(EntityTypeBuilder<Make> builder)
{
    builder.ToTable(b => b.IsTemporal(t =>
    {
        t.HasPeriodEnd("ValidTo");
        t.HasPeriodStart("ValidFrom");
        t.UseHistoryTable("MakesAudit");
    }));
}
```

从 `ApplicationDbContext` 的 `Configure()` 方法中删除为 `Make` 实体搭建的配置，以完成 `Make` 实体。更新 `ApplicationDbContext` 中的 `OnModelCreating()` 方法：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarDriverConfiguration().Configure(modelBuilder.Entity<CarDriver>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
    new CustomerConfiguration().Configure(modelBuilder.Entity<Customer>());
    new MakeConfiguration().Configure(modelBuilder.Entity<Make>());
}
```

## `CreditRisk` 实体

`CreditRisks` 表被搭建为一个名为 `CreditRisk` 的实体类。继承自 `BaseEntity`，并移除 `Id` 和 `TimeStamp` 属性。删除构造函数，并添加带有 `schema` 的 `Table` 属性。移除 `FirstName` 和 `LastName` 属性，因为它们将被 `Person` 拥有的实体替换。以下是更新后的类代码：

```csharp
namespace AutoLot.Models.Entities;

[Table("CreditRisks", Schema = "dbo")]
[Index(nameof(CustomerId), Name = "IX_CreditRisks_CustomerId")]
[EntityTypeConfiguration(typeof(CreditRiskConfiguration))]
public partial class CreditRisk : BaseEntity
{
    public int CustomerId { get; set; }

    [ForeignKey(nameof(CustomerId))]
    [InverseProperty("CreditRisks")]
    public virtual Customer Customer { get; set; }
}
```

通过使用 `nameof()` 方法修复 `InverseProperty` 属性中的导航属性，并为属性名称添加 `Navigation` 后缀。

```csharp
[ForeignKey(nameof(CustomerId))]
[InverseProperty(nameof(Customer.CreditRisks))]
public virtual Customer CustomerNavigation { get; set; }
```

最后的更改是添加拥有的属性。该关系将在 Fluent API 中进一步配置。

```csharp
public Person PersonInformation { get; set; } = new Person();
```

> **注意**：正如在介绍 `CreditRisk` 表时所讨论的，拥有 `Person` 拥有的类以及指向 `Customer` 表的导航属性感觉像是一个奇怪的设计，事实上也确实如此。所有这些表都是为了教授 EF Core 的不同方面而创建的，这一点也不例外。将额外的 `FirstName`/`LastName` 视为存放信用不良个人别名的位置。

这样就完成了 `CreditRisk` 实体。

## `CreditRiskConfiguration` 类

在 `Configuration` 文件夹中添加一个名为 `CreditRiskConfiguration.cs` 的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class CreditRiskConfiguration : IEntityTypeConfiguration<CreditRisk>
{
    public void Configure(EntityTypeBuilder<CreditRisk> builder)
    {
        builder.HasOne(d => d.CustomerNavigation)
            .WithMany(p => p.CreditRisks)
            .HasForeignKey(d => d.CustomerId)
            .HasConstraintName("FK_CreditRisks_Customers");

        builder.OwnsOne(o => o.PersonInformation,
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

`CreditRisk` 实体使用了 `Person` 拥有的属性，因此不能将其配置为临时表。通过移除 `CreditRisk` 配置并添加 `CreditRiskConfiguration` 类的行来更新 `ApplicationDbContext` 的 `OnModelCreating()` 方法。

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarDriverConfiguration().Configure(modelBuilder.Entity<CarDriver>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
```

```csharp
new CustomerConfiguration().Configure(modelBuilder.Entity<Customer>());
new MakeConfiguration().Configure(modelBuilder.Entity<Make>());
new CreditRiskConfiguration().Configure(modelBuilder.Entity<CreditRisk>());
```

## Order 实体

`Orders` 表被脚手架工具生成了一个名为 `Order` 的实体类。继承自 `BaseEntity`，并移除 `Id` 和 `TimeStamp` 属性。删除构造函数，并添加带有架构（schema）的 `Table` 特性。以下是当前代码：

```csharp
namespace AutoLot.Models.Entities;

[Table("Orders", Schema = "dbo")]
[Index(nameof(CarId), Name = "IX_Orders_CarId")]
[Index(nameof(CustomerId), nameof(CarId), Name = "IX_Orders_CustomerId_CarId", IsUnique = true)]
public partial class Order : BaseEntity
{
    public int CarId { get; set; }

    [ForeignKey(nameof(CarId))]
    [InverseProperty(nameof(Inventory.Orders))]
    public virtual Inventory Car { get; set; }

    public int CustomerId { get; set; }

    [ForeignKey(nameof(CustomerId))]
    [InverseProperty("Orders")]
    public virtual Customer { get; set; }
}
```

`Car` 和 `Customer` 导航属性需要在其属性名后添加 `Navigation` 后缀。`Car` 导航属性的类型需要从 `Inventory` 更正为 `Car`。反向属性（Inverse property）需要使用 `nameof()` 方法引用 `Car.Orders` 而非 `Inventory.Orders`。`Customer` 导航属性需要在 `InverseProperty` 中使用 `nameof()` 方法。

```csharp
[ForeignKey(nameof(CarId))]
[InverseProperty(nameof(Car.Orders))]
public virtual Car CarNavigation { get; set; }

[ForeignKey(nameof(CustomerId))]
[InverseProperty(nameof(Customer.Orders))]
public virtual Customer CustomerNavigation { get; set; }
```

最后一步是添加 `EntityTypeConfiguration` 特性，更新内容以粗体显示：

```csharp
namespace AutoLot.Models.Entities;

[Table("Orders", Schema = "dbo")]
[Index(nameof(CarId), Name = "IX_Orders_CarId")]
[Index(nameof(CustomerId), nameof(CarId), Name = "IX_Orders_CustomerId_CarId", IsUnique = true)]
[EntityTypeConfiguration(typeof(OrderConfiguration))]
public partial class Order : BaseEntity
{
    // ...
}
```

至此，`Order` 实体已完成。

## OrderConfiguration 类

在 `Configuration` 文件夹中添加一个名为 `OrderConfiguration.cs` 的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.HasIndex(cr => new { cr.CustomerId, cr.CarId }).IsUnique(true);
        builder.HasQueryFilter(e => e.CarNavigation!.IsDrivable);
        builder.HasOne(d => d.CarNavigation)
            .WithMany(p => p.Orders)
            .HasForeignKey(d => d.CarId)
            .OnDelete(DeleteBehavior.ClientSetNull)
            .HasConstraintName("FK_Orders_Inventory");
        builder.HasOne(d => d.CustomerNavigation)
            .WithMany(p => p.Orders)
            .HasForeignKey(d => d.CustomerId)
            .HasConstraintName("FK_Orders_Customers");
    }
}
```

`Orders` 表将被配置为时态表（temporal table），因此需要在 `Configure()` 方法中添加以下内容：

```csharp
public void Configure(EntityTypeBuilder<CarDriver> builder)
{
    // 为简洁起见省略
    builder.ToTable(b => b.IsTemporal(t =>
    {
        t.HasPeriodEnd("ValidTo");
        t.HasPeriodStart("ValidFrom");
        t.UseHistoryTable("OrdersAudit");
    }));
}
```

更新 `ApplicationDbContext.OnModelCreating()` 方法，移除 `Order` 配置，并添加 `OrderConfiguration` 类的配置行：

```markdown
# 第 23 章：使用 Entity Framework Core 构建数据访问层

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarDriverConfiguration().Configure(modelBuilder.Entity<CarDriver>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
    new CustomerConfiguration().Configure(modelBuilder.Entity<Customer>());
    new MakeConfiguration().Configure(modelBuilder.Entity<Make>());
    new CreditRiskConfiguration().Configure(modelBuilder.Entity<CreditRisk>());
}
```

`new OrderConfiguration().Configure(modelBuilder.Entity<Order>());`

**注意：** 此时，`AutoLot.Models`项目和`AutoLot.Dal`项目都应能正常生成。

## `SeriLogEntry`实体

数据库需要一个额外的表来存储日志记录。本书后续的 ASP.NET Core 项目将使用 SeriLog 日志框架，其中一个选项是将日志记录写入 SQL Server 表。我们现在就添加这个表，知道它将在几章后被使用。

该表不与其他任何表关联，也不使用`BaseEntity`类。在`Entities`文件夹中添加一个名为`SeriLogEntry.cs`的新类文件。以下是完整代码：

```csharp
namespace AutoLot.Models.Entities;

[Table("SeriLogs", Schema = "Logging")]
[EntityTypeConfiguration(typeof(SeriLogEntryConfiguration))]
public class SeriLogEntry
{
    [Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }
    public string Message { get; set; }
    public string MessageTemplate { get; set; }
    [MaxLength(128)]
    public string Level { get; set; }
    [DataType(DataType.DateTime)]
    public DateTime TimeStamp { get; set; }
    public string Exception { get; set; }
    public string Properties { get; set; }
    public string LogEvent { get; set; }
    public string SourceContext { get; set; }
    public string RequestPath { get; set; }
    public string ActionName { get; set; }
    public string ApplicationName { get; set; }
    public string MachineName { get; set; }
    public string FilePath { get; set; }
    public string MemberName { get; set; }
    public int LineNumber { get; set; }
    [NotMapped]
    public XElement PropertiesXml => (Properties != null) ? XElement.Parse(Properties) : null;
}
```

**注意：** 此实体中的`TimeStamp`属性与`BaseEntity`类中的`TimeStamp`属性不同。名称相同，但在此表中，它保存的是条目被记录时的日期和时间，而不是其他实体中使用的行版本。

## 更新`ApplicationDbContext`类

由于这是一个新表，必须在`ApplicationDbContext`类中添加一个新的`DbSet<SeriLogEntry>`属性。在`DbSet<T>`属性中添加以下内容：

```csharp
public virtual DbSet<SeriLogEntry> SeriLogEntries { get; set; }
```

## `SerilogEntryConfiguration`类

在`Configuration`文件夹中添加一个名为`SeriLogEntryConfiguration.cs`的新文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class SeriLogEntryConfiguration : IEntityTypeConfiguration<SeriLogEntry>
{
    public void Configure(EntityTypeBuilder<SeriLogEntry> builder)
    {
        builder.Property(e => e.Properties).HasColumnType("Xml");
        builder.Property(e => e.TimeStamp).HasDefaultValueSql("GetDate()");
    }
}
```

通过添加`SeriLogEntryConfiguration`类的行来更新`ApplicationDbContext.OnModelCreating()`方法：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarDriverConfiguration().Configure(modelBuilder.Entity<CarDriver>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
    new CustomerConfiguration().Configure(modelBuilder.Entity<Customer>());
    new CreditRiskConfiguration().Configure(modelBuilder.Entity<CreditRisk>());
    new OrderConfiguration().Configure(modelBuilder.Entity<Order>());
    new SeriLogEntryConfiguration().Configure(modelBuilder.Entity<SeriLogEntry>());
}
```

### 视图模型

`CustomerOrderView`与数据库表一起被搭建为无键实体。无键实体的另一个术语是视图模型，因为它们旨在查看数据，通常来自多个表。

本节将把搭建的实体更新为其最终形式，并添加一个新的视图模型来查看时态数据。首先在`AutoLot.Models`项目中添加一个名为`ViewModels`的新文件夹。

#### `CustomerOrderViewModel`
```

# 修改视图模型

将`CustomerOrderViewModel.cs`类从`Entities`文件夹移入此文件夹，并将文件重命名为`CustomerOrderViewModel.cs`，类重命名为`CustomerOrderViewModel`。为即将创建的配置类添加`EntityTypeConfiguration`特性。同时实现`INonPersisted`接口（该接口将在下一步创建）：

```csharp
namespace AutoLot.Models.ViewModels;

[Keyless]
[EntityTypeConfiguration(typeof(CustomerOrderViewModelConfiguration))]
public partial class CustomerOrderViewModel : INonPersisted
{
}
```

添加一个名为`FullDetail`的新`NotMapped`属性，如下所示：

```csharp
[NotMapped]
public string FullDetail => $"{FirstName} {LastName} ordered a {Color} {Make} named {PetName}";
```

`FullDetail`属性使用了`NotMapped`数据注解。回顾一下，这会告知 EF Core 该属性不包含在来自数据库的数据中。

接下来，将`Car`实体的四个新属性添加到视图模型中：

```csharp
public bool? IsDrivable { get; set; }
public string Display { get; set; }
public string Price { get; set; }
public DateTime? DateBuilt { get; set; }
```

然后添加对`ToString()`方法的重写。`ToString()`重写同样会被 EF Core 忽略：

```csharp
public override string ToString() => FullDetail;
```

至此，视图模型的更改完成。完整的文件如下所示：

```csharp
namespace AutoLot.Models.ViewModels;

[Keyless]
[EntityTypeConfiguration(typeof(CustomerOrderViewModelConfiguration))]
public partial class CustomerOrderViewModel : INonPersisted
{
    [Required]
    [StringLength(50)]
    public string FirstName { get; set; }

    [Required]
    [StringLength(50)]
    public string LastName { get; set; }

    [Required]
    [StringLength(50)]
    public string Color { get; set; }

    [Required]
    [StringLength(50)]
    public string PetName { get; set; }

    [Required]
    [StringLength(50)]
    public string Make { get; set; }

    public bool? IsDrivable { get; set; }
    public string Display { get; set; }

    [NotMapped]
    public string FullDetail => $"{FirstName} {LastName} ordered a {Color} {Make} named {PetName}";

    public override string ToString() => FullDetail;
}
```

提醒一下，`Keyless`数据注解表示这是一个处理没有主键的数据的实体。

### 添加`INonPersisted`接口

在`ViewModels`文件夹中创建一个名为`Interfaces`的新文件夹。在此文件夹中，添加一个名为`INonPersisted`的新接口，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.ViewModels.Interfaces;

public interface INonPersisted { }
```

### 更新`ApplicationDbContext`类

由于`CustomerOrderView`类已重命名为`CustomerOrderViewModel`，因此必须更新`ApplicationDbContext`类。找到`DbSet<CustomerOrderView>`属性，并将该行更新为以下内容：

```csharp
public virtual DbSet<CustomerOrderViewModel> CustomerOrderViewModels { get; set; }
```

### `CustomerOrderViewModelConfiguration`类

在`ViewModels`文件夹中创建一个名为`Configuration`的新文件夹。在此文件夹中，将名为`CustomerOrderViewModelConfiguration.cs`的新文件添加到`Configuration`文件夹，并将代码更新为以下内容：

```csharp
namespace AutoLot.Models.ViewModels.Configuration;

public class CustomerOrderViewModelConfiguration : IEntityTypeConfiguration<CustomerOrderViewModel>
{
    public void Configure(EntityTypeBuilder<CustomerOrderViewModel> builder)
    {
        builder.ToView("CustomerOrderView");
    }
}
```

更新`ApplicationDbContext`的`OnModelCreating()`方法，删除`CustomerOrderView`类的配置，并添加`CustomerOrderViewModelConfiguration`类的配置行：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
    new CustomerConfiguration().Configure(modelBuilder.Entity<Customer>());
}
```

```csharp
new CreditRiskConfiguration().Configure(modelBuilder.Entity<CreditRisk>());

new OrderConfiguration().Configure(modelBuilder.Entity<Order>());

new SeriLogEntryConfiguration().Configure(modelBuilder.Entity<SeriLogEntry>());

new CustomerOrderViewModelConfiguration()
    .Configure(modelBuilder.Entity<CustomerOrderViewModel>());
```

### 更新`GlobalUsings.cs`文件

需要在`AutoLot.Dal`和`AutoLot.Models`项目的`GlobalUsings.cs`文件中添加新的命名空间。请将以下全局 using 语句添加到每个文件中：

```markdown
```csharp
// AutoLot.Models
global using AutoLot.Models.ViewModels.Configuration;
global using AutoLot.Models.ViewModels.Interfaces;

// AutoLot.Dal
global using AutoLot.Models.ViewModels;
global using AutoLot.Models.ViewModels.Configuration;
global using AutoLot.Models.ViewModels.Interfaces;
```

### `TemporalViewModel`

回顾上一章，在处理时态数据时，拥有一个存储行及其起始和结束日期的类会很有帮助。在 `Entities` 文件夹中创建一个名为 `TemporalViewModel` 的新类。将代码更新为以下内容：

```csharp
namespace AutoLot.Models.ViewModels;

public class TemporalViewModel<T> where T : BaseEntity, new()
{
    public T Entity { get; set; }
    public DateTime ValidFrom { get; set; }
    public DateTime ValidTo { get; set; }
}
```

由于此类仅用于存储对时态表的查询结果，因此无需在 `ApplicationDbContext` 中进行配置。

### 更新 `ApplicationDbContext`

现在需要更新 `ApplicationDbContext.cs` 文件。删除默认构造函数，因为我们不再需要它。它仅与 `OnConfiguring()` 方法一起使用，而如前所述，使用该方法被认为不是一种好的做法。下一个构造函数接受 `DbContextOptions` 对象的实例，目前来说没有问题。`DbContext` 和 `ChangeTracker` 的事件钩子将在本章后面添加。

#### 添加映射的数据库函数

回顾一下，用户定义的数据库函数可以映射到 C# 函数，以便在 LINQ 查询中使用。为两个用户定义函数在 `ApplicationDbContext` 中添加以下函数：

```csharp
[DbFunction("udf_CountOfMakes", Schema = "dbo")]
public static int InventoryCountFor(int makeId)
    => throw new NotSupportedException();

[DbFunction("udtf_GetCarsForMake", Schema = "dbo")]
public IQueryable<Car> GetCarsFor(int makeId)
    => FromExpression(() => GetCarsFor(makeId));
```

#### 处理 `DbContext` 和 `ChangeTracker` 事件

导航到 `ApplicationDbContext` 的构造函数，并添加上一章讨论的三个 `DbContext` 事件。

```csharp
public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
    : base(options)
{
    SavingChanges += (sender, args) =>
    {
        string cs = ((ApplicationDbContext)sender).Database!.GetConnectionString();
        Console.WriteLine($"正在为 {cs} 保存更改");
    };
    SavedChanges += (sender, args) =>
    {
        string cs = ((ApplicationDbContext)sender).Database!.GetConnectionString();
        Console.WriteLine($"已为 {cs} 保存了 {args!.EntitiesSavedCount} 项更改");
    };
    SaveChangesFailed += (sender, args) =>
    {
        Console.WriteLine($"发生异常！{args.Exception.Message} 个实体");
    };
}
```

接下来，为 `ChangeTracker`、`StateChanged` 和 `Tracked` 事件添加处理程序。

```csharp
public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
    : base(options)
{
    // ...（先前的事件处理程序）
    ChangeTracker.Tracked += ChangeTracker_Tracked;
    ChangeTracker.StateChanged += ChangeTracker_StateChanged;
}
```

作为回顾，`EntityTrackedEventArgs` 包含触发事件的实体的引用，以及该实体是来自查询（从数据库加载）还是通过编程方式添加的。在 `ApplicationDbContext` 中添加以下事件处理程序：

```csharp
private void ChangeTracker_Tracked(object sender, EntityTrackedEventArgs e)
{
    var source = (e.FromQuery) ? "数据库" : "代码";
    if (e.Entry.Entity is Car c)
    {
        Console.WriteLine($"Car entry {c.PetName} was added from {source}");
    }
}
```

当被追踪实体的状态发生变化时，会触发 `StateChanged` 事件。在以下事件处理程序中，如果实体的 `NewState` 为 `Unchanged`，则会检查 `OldState` 以确定该实体是新增还是修改。将以下事件处理程序添加到 `ApplicationDbContext` 中：

```csharp
private void ChangeTracker_StateChanged(object sender, EntityStateChangedEventArgs e)
{
    if (e.Entry.Entity is not Car c)
    {
        return;
    }

    var action = string.Empty;
    Console.WriteLine($"Car {c.PetName} was {e.OldState} before the state changed to {e.NewState}");

    switch (e.NewState)
    {
        case EntityState.Unchanged:
            action = e.OldState switch
            {
                EntityState.Added => "Added",
                EntityState.Modified => "Edited",
                _ => action
            };
            Console.WriteLine($"The object was {action}");
            break;
    }
}
```

## 重写约定

添加 `ConfigureConventions` 的重写方法。提醒一下，以下重写会将字符串默认设置为 `nvarchar(50)`，并忽略实现 `INonPersisted` 接口的实体。任何与这两个设置相矛盾的数据注解或 Fluent API 命令都将覆盖已配置的约定：

```csharp
protected override void ConfigureConventions(ModelConfigurationBuilder configurationBuilder)
{
    configurationBuilder.Properties<string>().HaveMaxLength(50);
    configurationBuilder.IgnoreAny<INonPersisted>();
}
```

## 重写 SaveChanges 方法
```

# 重写 SaveChanges 方法

回顾一下，基类 `DbContext` 上的 `SaveChanges()` 方法会将数据的更新、添加和删除操作持久化到数据库中。在派生类 `DbContext` 中重写该方法可以将异常处理封装在一个地方。将以下重写添加到 `SaveChanges()` 方法中：

```csharp
public override int SaveChanges()
{
    try
    {
        return base.SaveChanges();
    }
    catch (DbUpdateConcurrencyException ex)
    {
        //发生并发错误
        //应记录并智能处理
        throw new CustomConcurrencyException("A concurrency error happened.", ex);
    }
    catch (RetryLimitExceededException ex)
    {
        //数据库弹性重试次数超限
        //应记录并智能处理
        throw new CustomRetryLimitExceededException("There is a problem with SQL Server.", ex);
    }
    catch (DbUpdateException ex)
    {
        //应记录并智能处理
        throw new CustomDbUpdateException("An error occurred updating the database", ex);
    }
    catch (Exception ex)
    {
        //应记录并智能处理
        throw new CustomException("An error occurred updating the database", ex);
    }
}
```

## 创建下一个迁移并更新数据库

在本章的这个阶段，我们准备创建另一个迁移来更新数据库。在 `AutoLot.Dal` 项目目录中输入以下命令（每条命令必须在一行内输入）：

```shell
dotnet ef migrations add UpdatedEntities -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
dotnet ef database update UpdatedEntities -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

## 使用 EF 迁移创建/更新数据库对象

虽然 `CustomerOrderViewModel` 是从数据库中的 `CustomerOrderView` 搭建的，但该视图本身并未在 C# 代码中表示。如果你删除数据库并使用 EF Core 迁移重新创建它，该视图将不存在。对于数据库对象，你有两个选择：单独维护它们并使用 SSMS/Azure Data Studio 应用，或者利用 EF Core 迁移来处理它们的创建。

回顾一下，每个 EF Core 迁移文件都有一个 `Up()` 方法（用于将迁移应用到数据库）和一个 `Down()` 方法（用于回滚更改）。`MigrationBuilder` 还有一个 `Sql()` 方法，可以直接对数据库执行 SQL 语句。通过将 `CREATE` 和 `DROP` 语句添加到迁移的 `Up()` 和 `Down()` 方法中，迁移系统将处理数据库更改的应用（和回滚）。

## 添加 MigrationHelpers 类

一个辅助类将保存自定义迁移使用的所有 SQL 语句。这种分离可以防止在迁移从系统中移除时丢失代码。在 `AutoLot.Dal` 项目的 `EfStructures` 文件夹中创建一个名为 `MigrationHelpers` 的新静态类。

在 `AutoLot.Dal` 项目的 `EfStructures` 文件夹中添加一个名为 `MigrationHelpers.cs` 的新文件。添加一个用于 `Microsoft.EntityFrameworkCore.Migrations` 的 `using` 语句，将类设为 `public` 和 `static`，并添加以下方法，这些方法使用 `MigrationBuilder` 对数据库执行 SQL 语句：

# 使用迁移创建数据库对象

```csharp
namespace AutoLot.Dal.EfStructures;

public static class MigrationHelpers
{
    public static void CreateCustomerOrderView(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql(@"exec (N'
            CREATE VIEW [dbo].[CustomerOrderView]
            AS
            SELECT c.FirstName, c.LastName, i.Color, i.PetName,
                   i.DateBuilt, i.IsDrivable, i.Price, i.Display, m.Name AS Make
            FROM dbo.Orders o
            INNER JOIN dbo.Customers c ON c.Id = o.CustomerId
            INNER JOIN dbo.Inventory i ON i.Id = o.CarId
            INNER JOIN dbo.Makes m ON m.Id = i.MakeId')");
    }

    public static void DropCustomerOrderView(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql("EXEC (N' DROP VIEW [dbo].[CustomerOrderView] ')");
    }

    public static void CreateSproc(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql(@"exec (N'
            CREATE PROCEDURE [dbo].[GetPetName]
            @carID int,
            @petName nvarchar(50) output
            AS
            SELECT @petName = PetName from dbo.Inventory where Id = @carID')");
    }

    public static void DropSproc(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql("EXEC (N' DROP PROCEDURE [dbo].[GetPetName]')");
    }

    public static void CreateFunctions(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql(@"exec (N'
            CREATE FUNCTION [dbo].[udtf_GetCarsForMake] ( @makeId int )
            RETURNS TABLE
            AS
            RETURN
            (
                SELECT Id, IsDrivable, DateBuilt, Color, PetName, MakeId, TimeStamp,
                       Display, Price
                FROM Inventory WHERE MakeId = @makeId
            )')");
        migrationBuilder.Sql(@"exec (N'
            CREATE FUNCTION [dbo].[udf_CountOfMakes] ( @makeid int )
            RETURNS int
            AS
            BEGIN
                DECLARE @Result int
                SELECT @Result = COUNT(makeid) FROM dbo.Inventory WHERE makeid = @makeid
                RETURN @Result
            END')");
    }

    public static void DropFunctions(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql("EXEC (N' DROP FUNCTION [dbo].[udtf_GetCarsForMake]')");
        migrationBuilder.Sql("EXEC (N' DROP FUNCTION [dbo].[udf_CountOfMakes]')");
    }
}
```

> **注意**：`CREATE` 语句被包含在 SQL Server 的 `exec` 语句中，以便在脚本化迁移时能成功运行。每个迁移过程都被包裹在一个 `IF` 块中，并且创建语句在 `IF` 内部执行时必须被包裹在 `exec` 语句中。

## 创建并更新迁移

当没有模型更改时，调用 `dotnet migrations add` 命令仍会创建带有正确时间戳的迁移文件，其中包含空的 `Up()` 和 `Down()` 方法。执行以下命令来创建空迁移（但不要应用该迁移）：

```bash
dotnet ef migrations add SQL -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

打开新创建的迁移类，注意 `Up()` 和 `Down()` 方法是空的。这是该技术的关键。使用 `MigrationHelpers` 方法更新空白迁移，可以防止自定义代码与 EF Core 生成的代码混合。创建数据库对象的静态方法进入迁移的 `Up()` 方法，而删除数据库对象的方法进入迁移的 `Down()` 方法。当应用此迁移时，SQL Server 对象被创建；当回滚迁移时，SQL Server 对象被删除。以下是更新后的迁移代码清单：

```csharp
namespace AutoLot.Dal.EfStructures.Migrations'

public partial class SQL : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        MigrationHelpers.CreateCustomerOrderView(migrationBuilder);
        MigrationHelpers.CreateSproc(migrationBuilder);
        MigrationHelpers.CreateFunctions(migrationBuilder);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        MigrationHelpers.DropCustomerOrderView(migrationBuilder);
        MigrationHelpers.DropSproc(migrationBuilder);
        MigrationHelpers.DropFunctions(migrationBuilder);
    }
}
```

## 应用迁移

如果你为了运行初始迁移而删除了数据库，你可以应用此迁移并继续。通过执行以下命令来应用迁移：

```bash
dotnet ef database update -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

如果你没有为第一次迁移删除数据库，那么存储过程和视图已经存在，这些数据库对象的 `CREATE` SQL 语句将会失败，从而导致整个迁移回滚。简单的修复方法是使用 SSMS 或 Azure Data Studio 删除存储过程和视图，如下所示：

```sql
DROP VIEW [dbo].[CustomerOrderView]
GO
DROP PROCEDURE [dbo].[GetPetName]
GO
```

现在，应用迁移以将 SQL 对象添加到 `AutoLot` 数据库中：

```markdown
# 添加仓库

一种常见的数据访问设计模式是*仓库模式*。正如 Martin Fowler 所描述的，该模式的核心是在领域层和数据映射层之间进行调解。拥有一个包含通用数据访问代码的泛型基础仓库有助于消除代码重复。拥有从基础仓库派生的特定仓库和接口也能很好地与 ASP.NET Core 中的依赖注入框架配合使用。

> **注意**：接下来的部分并非（也不假装是）对 Fowler 先生设计模式的字面解释。如果你对这个版本的原始模式感兴趣，可以在 [www.martinfowler.com/eaaCatalog/repository.html](http://www.martinfowler.com/eaaCatalog/repository.html) 找到更多关于仓库模式的信息。

`AutoLot` 数据访问层中的每个领域实体都将有一个强类型的仓库来封装所有数据访问工作。首先，在 `AutoLot.Dal` 项目中创建一个名为 `Repos` 的文件夹来存放所有类。

## 添加 `IBaseViewRepo` 接口

`IBaseViewRepo` 接口公开了三个用于从视图模型获取数据的方法。在 `Repos` 目录中创建一个名为 `Base` 的新文件夹。在 `Repos\Base` 文件夹中添加一个名为 `IBaseViewRepo` 的新接口。将代码更新为以下内容：

```csharp
namespace AutoLot.Dal.Repos.Base;

public interface IBaseViewRepo<T>: IDisposable where T : class,new()
{
    ApplicationDbContext Context {get;}
    IEnumerable<T> ExecuteSqlString(string sql);
    IEnumerable<T> GetAll();
    IEnumerable<T> GetAllIgnoreQueryFilters();
}
```

## 添加 `BaseViewRepo` 实现

接下来，在 `Repos\Base` 目录中添加一个名为 `BaseViewRepo` 的类。这个类将实现 `IBaseViewRepo` 接口并提供接口的实现。将类设为泛型，类型参数为 `T`，并将其约束为 `class` 和 `new()`，这将类型限制为具有无参数构造函数的类。实现 `IBaseViewRepo<T>` 接口，如下所示：

```csharp
namespace AutoLot.Dal.Repos.Base;

public abstract class BaseViewRepo<T> : IBaseViewRepo<T> where T : class, new()
{
    //implementation goes here
}
```

仓库需要一个通过构造函数注入的 `ApplicationDbContext` 实例。当与 ASP.NET Core 依赖注入（DI）容器一起使用时，容器将处理上下文的生命周期。

第二个构造函数用于集成测试，它将接受一个 `DbContextOptions` 实例，并用它来创建 `ApplicationDbContext` 的实例。由于该上下文不受 DI 容器管理，因此需要释放它。由于此类是抽象的，因此两个构造函数都是受保护的。为公共的 `ApplicationDbContext`、两个构造函数以及 `Dispose` 模式添加以下代码：

```csharp
private readonly bool _disposeContext;

public ApplicationDbContext Context { get; }

protected BaseViewRepo(ApplicationDbContext context)
{
    Context = context;
    _disposeContext = false;
}

protected BaseViewRepo(DbContextOptions<ApplicationDbContext> options) : this(new ApplicationDbContext(options))
{
    _disposeContext = true;
}

public virtual void Dispose()
{
    Dispose(true);
    GC.SuppressFinalize(this);
}

private bool _isDisposed;

protected virtual void Dispose(bool disposing)
{
    if (_isDisposed)
    {
        return;
    }
    if (disposing)
    {
        if (_disposeContext)
        {
            Context.Dispose();
        }
    }
    _isDisposed = true;
}

~BaseViewRepo()
{
    Dispose(false);
}
```

可以通过使用 `DbContext.Set<T>()` 方法来引用 `ApplicationDbContext` 的 `DbSet<T>` 属性。创建一个名为 `Table` 的 `DbSet<T>` 类型的公共属性，并在初始构造函数中设置其值，如下所示：

```csharp
public DbSet<T> Table { get; }

protected BaseViewRepo(ApplicationDbContext context)
{
    Context = context;
    Table = Context.Set<T>();
    _disposeContext = false;
}
```

## 实现读取方法

接下来的一系列方法使用 LINQ 语句或 SQL 查询返回记录。`GetAll()` 方法返回表中的所有记录。第一个方法按数据库顺序检索记录，第二个方法则关闭所有查询过滤器。

```csharp
public virtual IEnumerable<T> GetAll()
    => Table.AsQueryable();

public virtual IEnumerable<T> GetAllIgnoreQueryFilters()
    => Table.AsQueryable().IgnoreQueryFilters();
```

`ExecuteSqlString()` 方法用于执行 `FromSqlRaw()` 查询：

```csharp
public IEnumerable<T> ExecuteSqlString(string sql) => Table.FromSqlRaw(sql);
```

## 添加 `IBaseRepo` 接口

`IBaseRepo` 接口公开了许多在数据访问中常用的方法，这些方法使用 `DbSet<T>` 属性，其中 `T` 的类型为 `BaseEntity`。在 `Repos\Base` 文件夹中添加一个名为 `IBaseRepo` 的新接口。

此处列出了完整的接口：

```bash
dotnet ef database update SQL -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

> **注意**：你也可以编写代码，首先检查对象是否存在，如果存在则删除它，但我认为对于仅在从数据库优先过渡到代码优先时发生一次的问题，这样做有些过度。
```

# AutoLot.Dal.Repos.Base

```csharp
namespace AutoLot.Dal.Repos.Base;

public interface IBaseRepo<T> : IBaseViewRepo<T> where T : BaseEntity, new()
{
    T Find(int? id);
    T FindAsNoTracking(int id);
    T FindIgnoreQueryFilters(int id);
    void ExecuteParameterizedQuery(string sql, object[] sqlParametersObjects);
    int Add(T entity, bool persist = true);
    int AddRange(IEnumerable<T> entities, bool persist = true);
    int Update(T entity, bool persist = true);
    int UpdateRange(IEnumerable<T> entities, bool persist = true);
    int Delete(int id, byte[] timeStamp, bool persist = true);
    int Delete(T entity, bool persist = true);
    int DeleteRange(IEnumerable<T> entities, bool persist = true);
    int SaveChanges();
}
```

## 添加 `BaseRepo` 实现

接下来，在 `Repos\Base` 目录中添加一个名为 `BaseRepo` 的类。此类实现了 `IBaseRepo` 接口，继承自 `BaseViewRepo<T>` 抽象类，并为将要为每个实体构建的类型特定仓库提供核心功能。使该类成为泛型类，类型参数为 `T`，并将其约束为 `BaseEntity` 和 `new()`，这会将类型限制为继承自 `BaseEntity` 并具有无参数构造函数的类。实现 `IBaseRepo<T>` 接口，如下所示：

```csharp
namespace AutoLot.Dal.Repos.Base;

public abstract class BaseRepo<T> : BaseViewRepo<T>, IBaseRepo<T> where T : BaseEntity, new()
{
    //实现代码写在这里
}
```

该仓库利用 `BaseViewRepo<T>` 来处理 `ApplicationDbContext` 实例以及 `Dispose()` 模式的实现。为两个构造函数添加以下代码：

```csharp
protected BaseRepo(ApplicationDbContext context) : base(context) {}
protected BaseRepo(DbContextOptions<ApplicationDbContext> options) : this(new ApplicationDbContext(options)) {}
```

## 实现 `SaveChanges` 方法

`BaseRepo` 包含一个 `SaveChanges()` 方法，该方法会调用 `ApplicationDbContext` 类中重写的 `SaveChanges()` 方法。请将以下代码添加到 `BaseRepo` 类中：

```csharp
public int SaveChanges()
{
    try
    {
        return Context.SaveChanges();
    }
    catch (CustomException ex)
    {
        //应智能处理 - 已记录日志
        throw;
    }
    catch (Exception ex)
    {
        //应记录日志并智能处理
        throw new CustomException("更新数据库时发生错误", ex);
    }
}
```

## 实现通用读取方法

接下来的一系列方法使用 LINQ 语句返回记录。`Find()` 方法接收主键值，并首先在 `ChangeTracker` 中搜索。如果实体已被跟踪，则返回跟踪的实例；否则，从数据库中检索记录。

```csharp
public virtual T Find(int? id) => Table.Find(id);
```

另外两个 `Find()` 方法对基础的 `Find()` 方法进行了增强。下一个方法演示了如何检索记录，但通过 `AsNoTrackingWithIdentityResolution()` 不将其添加到 `ChangeTracker` 中。请将以下代码添加到类中：

```csharp
public virtual T FindAsNoTracking(int id) =>
    Table.AsNoTrackingWithIdentityResolution().FirstOrDefault(x => x.Id == id);
```

下一个变体移除了实体的查询过滤器，然后使用简写形式（跳过 `Where()` 方法）来获取 `FirstOrDefault()`。请将以下代码添加到类中：

```csharp
public virtual T FindIgnoreQueryFilters(int id) =>
    Table.IgnoreQueryFilters().FirstOrDefault(x => x.Id == id);
```

最后一个方法的变体用于执行参数化存储过程。请将最后一个方法添加到类中：

```csharp
public virtual void ExecuteParameterizedQuery(string sql, object[] sqlParametersObjects)
    => Context.Database.ExecuteSqlRaw(sql, sqlParametersObjects);
```

## 添加、更新和删除方法

接下来要添加的代码块封装了特定 `DbSet<T>` 属性上对应的 `Add()`/`AddRange()`、`Update()`/`UpdateRange()` 和 `Remove()`/`RemoveRange()` 方法。`persist` 参数决定了在调用仓库方法时是否立即执行 `SaveChanges()`。所有方法都标记为 `virtual`，以便下游进行重写。请将以下代码添加到您的类中：

```csharp
public virtual int Add(T entity, bool persist = true)
{
    Table.Add(entity);
    return persist ? SaveChanges() : 0;
}

public virtual int AddRange(IEnumerable<T> entities, bool persist = true)
{
    Table.AddRange(entities);
    return persist ? SaveChanges() : 0;
}

public virtual int Update(T entity, bool persist = true)
{
    Table.Update(entity);
    return persist ? SaveChanges() : 0;
}

public virtual int UpdateRange(IEnumerable<T> entities, bool persist = true)
{
    Table.UpdateRange(entities);
    return persist ? SaveChanges() : 0;
}

public virtual int Delete(T entity, bool persist = true)
{
    Table.Remove(entity);
    return persist ? SaveChanges() : 0;
}

public virtual int DeleteRange(IEnumerable<T> entities, bool persist = true)
{
    Table.RemoveRange(entities);
    return persist ? SaveChanges() : 0;
}
```

还有一个 `Delete()` 方法不遵循相同的模式。此方法使用 `EntityState` 来执行删除操作，这在 ASP.NET Core 操作中经常使用，以减少网络流量。其代码如下：

# 第 23 章：使用 Entity Framework Core 构建数据访问层

```csharp
public int Delete(int id, byte[] timeStamp, bool persist = true)
{
    var entity = new T {Id = id, TimeStamp = timeStamp};
    Context.Entry(entity).State = EntityState.Deleted;
    return persist ? SaveChanges() : 0;
}
```

至此，`BaseRepo` 类的内容结束。接下来，我们将构建支持临时表的仓库。

## 添加 `ITemporalTableBaseRepo` 接口

`ITemporalTableBaseRepo` 接口公开了 EF Core 的临时表功能。请在 `Repos\Base` 文件夹中新建一个名为 `ITemporalTableBaseRepo` 的接口。完整的接口代码如下：

```csharp
namespace AutoLot.Dal.Repos.Base;

public interface ITemporalTableBaseRepo<T> : IBaseRepo<T> where T : BaseEntity, new()
{
    IEnumerable<TemporalViewModel<T>> GetAllHistory();
    IEnumerable<TemporalViewModel<T>> GetHistoryAsOf(DateTime dateTime);
    IEnumerable<TemporalViewModel<T>> GetHistoryBetween(DateTime startDateTime, DateTime endDateTime);
    IEnumerable<TemporalViewModel<T>> GetHistoryContainedIn(DateTime startDateTime, DateTime endDateTime);
    IEnumerable<TemporalViewModel<T>> GetHistoryFromTo(DateTime startDateTime, DateTime endDateTime);
}
```

## 添加 `TemporalTableBaseRepo` 实现

接下来，在 `Repos\Base` 目录中添加一个名为 `TemporalTableBaseRepo` 的类。该类实现了 `ITemporalTableBaseRepo` 接口，继承自 `BaseRepo<T>`，并提供了使用临时表的功能。同时，将类设为泛型类型 `T`，并将类型约束为 `BaseEntity` 和 `new()`。

按如下方式实现 `ITemporalTableBaseRepo<T>` 接口：

```csharp
namespace AutoLot.Dal.Repos.Base;

public abstract class TemporalTableBaseRepo<T> : BaseRepo<T>, ITemporalTableBaseRepo<T> 
    where T : BaseEntity, new()
{
    //实现代码写在这里
}
```

该仓库利用 `BaseRepo<T>` 来处理 `ApplicationDbContext` 实例以及 `Dispose()` 模式的实现。添加以下两个构造函数的代码：

```csharp
protected TemporalTableBaseRepo(ApplicationDbContext context) : base(context) {}

protected TemporalTableBaseRepo(DbContextOptions<ApplicationDbContext> options)
    : this(new ApplicationDbContext(options))
{
}
```

## 实现辅助方法

该类中有两个辅助方法。第一个方法将当前时间（基于执行计算机的 `TimeZoneInfo`）转换为 UTC 时间，第二个方法封装了查询的执行和到 `TemporalViewModel` 的投影。添加以下代码到类中，将当前时间转换为 UTC：

```csharp
internal static DateTime ConvertToUtc(DateTime dateTime)
    => TimeZoneInfo.ConvertTimeToUtc(dateTime, TimeZoneInfo.Local);
```

下一个方法接收一个 `IQueryable<T>`，为 `ValidFrom` 字段添加 `OrderBy` 子句，并将结果投影到 `TemporalViewModel` 实例的集合中：

```csharp
internal static IEnumerable<TemporalViewModel<T>> ExecuteQuery(IQueryable<T> query)
    => query.OrderBy(e => EF.Property<DateTime>(e, "ValidFrom"))
             .Select(e => new TemporalViewModel<T>
             {
                 Entity = e,
                 ValidFrom = EF.Property<DateTime>(e, "ValidFrom"),
                 ValidTo = EF.Property<DateTime>(e, "ValidTo")
             });
```

## 实现临时方法

最后一步是实现接口中五个基于临时表的方法。它们接收所需的数据参数，调用相关的 EF Core 临时方法，然后将执行传递给 `ExecuteQuery()` 辅助方法：

```csharp
public IEnumerable<TemporalViewModel<T>> GetAllHistory()
    => ExecuteQuery(Table.TemporalAll());

public IEnumerable<TemporalViewModel<T>> GetHistoryAsOf(DateTime dateTime)
    => ExecuteQuery(Table.TemporalAsOf(ConvertToUtc(dateTime)));

public IEnumerable<TemporalViewModel<T>> GetHistoryBetween(
    DateTime startDateTime, DateTime endDateTime)
    => ExecuteQuery(Table.TemporalBetween(ConvertToUtc(startDateTime),
        ConvertToUtc(endDateTime)));

public IEnumerable<TemporalViewModel<T>> GetHistoryContainedIn(
    DateTime startDateTime, DateTime endDateTime)
    => ExecuteQuery(Table.TemporalContainedIn(ConvertToUtc(startDateTime),
        ConvertToUtc(endDateTime)));

public IEnumerable<TemporalViewModel<T>> GetHistoryFromTo(
    DateTime startDateTime, DateTime endDateTime)
    => ExecuteQuery(Table.TemporalFromTo(ConvertToUtc(startDateTime), ConvertToUtc(endDateTime)));
```

现在所有基础仓库都已完成，接下来是构建实体特定的仓库。

## 实体特定的仓库接口

每个实体和视图模型都将拥有一个派生自 `BaseRepo<T>` 的强类型仓库，以及一个实现 `IRepo<T>` 的接口。在 `AutoLot.Dal` 项目的 `Repos` 目录下添加一个名为 `Interfaces` 的新文件夹。在此新目录中，添加以下接口：

- `ICarDriverRepo`
- `ICarRepo.cs`
- `ICreditRiskRepo.cs`
- `ICustomerOrderViewModelRepo.cs`