# 启动 AutoLot.Dal 项目

本章剩余部分将首先通过代码重新创建第 21 章中的 AutoLot 数据库，并检查结果。随后，我们将对数据访问层进行重构和改进，直至获得最终版本，该版本将在本书后续章节中使用。

> **注意：** 下一章将使用 AutoLot 数据访问层检查 CRUD 操作，并构建自定义的强类型仓库。

创建一个名为 `AutoLot.Dal` 的新 .NET Core 类库，并删除模板创建的默认类。将以下 NuGet 包添加到项目中：

- `Microsoft.EntityFrameworkCore.SqlServer`
- `Microsoft.EntityFrameworkCore.Design`

接下来，打开包管理器控制台，切换到 `AutoLot.Dal` 项目目录。使用 EF Core CLI 工具，通过以下命令（全部在一行内）将 AutoLot 数据库逆向工程为实体和派生自 `DbContext` 的类：

```
dotnet ef dbcontext scaffold "server=.,5433;Database=AutoLot;User Id=sa;Password=P@ssw0rd;" Microsoft.EntityFrameworkCore.SqlServer -d -c ApplicationDbContext --context-dir EfStructures -o Entities -f
```

上述命令使用 SQL Server 数据库提供程序，对位于指定连接字符串（这是第 21 章中使用的 Docker 容器的连接字符串）的数据库进行逆向工程。`-d` 标志用于尽可能优先使用数据注释（而非流畅 API）。`-c` 用于命名上下文，`--context-dir` 指示派生 `DbContext` 类的目录（在当前项目中），`-o` 是实体的输出目录。`-f` 强制重新生成所有代码，替换目标目录中可能存在的文件。

> **注意：** 对数据库进行逆向工程时，可以设置许多其他选项。要了解更多信息，请执行 `dotnet ef dbcontext scaffold -h`。

### 实体

在 `Entities` 目录中，您将找到四个文件，每个文件对应数据库中的一个表。请注意，名称与数据库完全一致（这将在下一章中修正）。此处列出了所有四个文件：

```
public partial class CreditRisks
{
[Key]
public int Id { get; set; }
public int CustomerId { get; set; }
[StringLength(50)]
public string FirstName { get; set; }
[StringLength(50)]
public string LastName { get; set; }
[ForeignKey(nameof(CustomerId))]
[InverseProperty(nameof(Customers.CreditRisks))]
public virtual Customers Customer { get; set; }
}
public partial class Customers
{
public Customers()
{
CreditRisks = new HashSet();
Orders = new HashSet();
}
[Key]
public int Id { get; set; }
[StringLength(50)]
public string FirstName { get; set; }
[StringLength(50)]
public string LastName { get; set; }
[InverseProperty("Customer")]
public virtual ICollection CreditRisks { get; set; }
[InverseProperty("Customer")]
public virtual ICollection Orders { get; set; }
}
public partial class Inventory
{
public Inventory()
{
Orders = new HashSet();
}
[Key]
public int Id { get; set; }
[StringLength(50)]
public string Make { get; set; }
[StringLength(50)]
public string Color { get; set; }
[StringLength(50)]
public string PetName { get; set; }
[InverseProperty("Car")]
public virtual ICollection Orders { get; set; }
}
public partial class Orders
{
[Key]
public int Id { get; set; }
public int CustomerId { get; set; }
public int CarId { get; set; }
[ForeignKey(nameof(CarId))]
[InverseProperty(nameof(Inventory.Orders))]
public virtual Inventory Car { get; set; }
[ForeignKey(nameof(CustomerId))]
[InverseProperty(nameof(Customers.Orders))]
public virtual Customers Customer { get; set; }
}
```

请注意导航属性是如何被创建为虚拟属性的。这是为了支持延迟加载（本书未涉及）。数据注释和导航属性已在本章前面部分介绍过。

## ApplicationDbContext

在 `EfStructures` 目录中，您将找到一个文件 `ApplicationDbContext`。该文件内容如下：

```
public partial class ApplicationDbContext : DbContext
{
public ApplicationDbContext()
{
}
public ApplicationDbContext(DbContextOptions options)
: base(options)
{
}
public virtual DbSet CreditRisks { get; set; }
public virtual DbSet Customers { get; set; }
public virtual DbSet Inventory { get; set; }
public virtual DbSet Orders { get; set; }
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
if (!optionsBuilder.IsConfigured)
{
#warning To protect potentially sensitive information in your connection string, you should move it out of source code. See http://go.microsoft.com/fwlink/?LinkId=723263 for guidance on storing connection strings.
optionsBuilder.UseSqlServer("server=.,5433;Database=AutoLot;User Id=sa;Password=P@ssw0rd;");
}
}
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
modelBuilder.Entity(entity =>
{
entity.HasOne(d => d.Customer)
.WithMany(p => p.CreditRisks)
.HasForeignKey(d => d.CustomerId)
.HasConstraintName("FK_CreditRisks_Customers");
});
modelBuilder.Entity(entity =>
{
entity.HasOne(d => d.Car)
.WithMany(p => p.Orders)
.HasForeignKey(d => d.CarId)
.OnDelete(DeleteBehavior.ClientSetNull)
.HasConstraintName("FK_Orders_Inventory");
entity.HasOne(d => d.Customer)
.WithMany(p => p.Orders)
.HasForeignKey(d => d.CustomerId)
.HasConstraintName("FK_Orders_Customers");
});
OnModelCreatingPartial(modelBuilder);
}
partial void OnModelCreatingPartial(ModelBuilder modelBuilder);
}
```

该文件以一个无参构造函数开头。请将其删除，因为我们不需要它。下一个构造函数接收一个 `DbContextOptions` 对象的实例。这是我们稍后将使用的构造函数。关于 `DbContextOptions` 的更多信息稍后介绍。

接下来是 `DbSet<T>` 属性，每个实体对应一个。它们也被标记为虚拟属性以支持延迟加载。

`OnConfiguring` 重写是一个兜底方法，允许在未向构造函数提供配置时为 `ApplicationDbContext` 提供默认配置。这通常被认为是一种不良实践，因为连接字符串被硬编码到了类中。请删除此方法，因为我们同样不需要它。

下一个方法是 `OnModelCreating` 重写。此方法包含流畅 API 代码。`CreditRisk` 表为关系添加了一个约束名称，但除此之外，数据注释实现了相同的结果。对我们来说更有趣的是 `Orders` 表的代码，此处再次展示：

```
entity.HasOne(d => d.Car)
.WithMany(p => p.Orders)
.HasForeignKey(d => d.CarId)
.OnDelete(DeleteBehavior.ClientSetNull)
.HasConstraintName("FK_Orders_Inventory");
entity.HasOne(d => d.Customer)
.WithMany(p => p.Orders)
.HasForeignKey(d => d.CustomerId)
.HasConstraintName("FK_Orders_Customers");
```

两者都配置了关系的级联行为。在前者中，如果删除了一个 `Car`（`Inventory` 记录），则 `Orders` 表中的相关记录将被设置为 null。但是，`CarId` 字段是必需的（非空），因此会抛出异常。这是一个配置属性的示例，对于阅读代码的人来说并不总是显而易见的。在第二个中，使用了默认设置，即级联删除。然而，这只是默认设置，因为 `CustomerId` 记录也非空。将代码块更新为以下内容，以便对读者更清晰：

```
entity.HasOne(d => d.CustomerNavigation)
.WithMany(p => p.Orders)
.HasForeignKey(d => d.CustomerId)
.OnDelete(DeleteBehavior.Cascade)
.HasConstraintName("FK_Orders_Customers");
```



### 清理实体

在开始使用这些实体访问数据之前，我们先对它们进行清理，并运行首次迁移。第一步是重命名所有实体类。数据库表名通常使用复数形式，而实体名则通常使用单数形式。

> **注意：** 可以通过实现 `IPluralizer` 或使用 Brice Lams 的包来更改脚手架生成时的复数化规则：[`https://github.com/bricelam/EFCore.Pluralizer`](https://github.com/bricelam/EFCore.Pluralizer)。

你会注意到，这导致了一些编译时问题。我们现在就来修复它们。首先，在 `CreditRisk` 实体中，指向 `Customer` 记录的导航属性也被命名为 `Customer`。像这样让属性名和类名（以及命名空间）发生冲突是有问题的。因此，为了解决这个问题，我将单数形式的导航属性命名为 `<ClassName>Navigation`。更新后的 `CreditRisk` 类如下所示：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using AutoLot.Dal.Entities.Base;
public partial class CreditRisk
{
    [Key]
    public int Id { get; set; }
    public int CustomerId { get; set; }
    [StringLength(50)]
    public string FirstName { get; set; }
    [StringLength(50)]
    public string LastName { get; set; }
    [ForeignKey(nameof(CustomerId))]
    [InverseProperty(nameof(Customer.CreditRisks))]
    public virtual Customer CustomerNavigation { get; set; }
}
```

接下来是 `Customer` 类。虽然没有名称冲突，但请注意，集合属性被定义为 `ICollection<T>` 并初始化为 `HashSet<T>`。我更喜欢使用更底层的 `IEnumerable<T>`（因为 `IQueryable<T>` 和 `ICollection<T>` 都派生自 `IEnumerable<T>`）。将类型更改为 `IEnumerable<T>`，并使用属性初始化器将它们初始化为 `new List<T>`。然后，你可以删除构造函数及其代码。最后一个问题是 `InverseProperties` 中使用的魔字符串。更新这些字符串以使用 `nameof` 方法，最终结果如下所示（在我们完成所有清理工作之前，此代码将无法编译）：

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using AutoLot.Dal.Entities.Base;
public partial class Customer
{
    [Key]
    public int Id { get; set; }
    [StringLength(50)]
    public string FirstName { get; set; }
    [StringLength(50)]
    public string LastName { get; set; }
    [InverseProperty(nameof(CreditRisk.CustomerNavigation))]
    public virtual IEnumerable CreditRisks { get; set; } = new List();
    [InverseProperty(nameof(Order.CustomerNavigation))]
    public virtual IEnumerable Orders { get; set; } = new List();
}
```

接下来，我们将清理 `Order` 类。将 `Inventory` 和 `Customer` 导航属性的名称分别更改为 `CarNavigation` 和 `CustomerNavigation`。将 `CarNavigation` 的反向属性从 `Inventory.Orders` 更改为 `Car.Orders`（我们稍后会将 `Inventory` 类重命名为 `Car`），并将类型从 `Inventory` 更改为 `Car`，如下所示：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using AutoLot.Dal.Entities.Base;
public partial class Order
{
    [Key]
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public int CarId { get; set; }
    [ForeignKey(nameof(CarId))]
    [InverseProperty(nameof(Car.Orders))]
    public virtual Car CarNavigation { get; set; }
    [ForeignKey(nameof(CustomerId))]
    [InverseProperty(nameof(Customer.Orders))]
    public virtual Customer CustomerNavigation { get; set; }
}
```

最后，将 `Inventory` 类名更新为 `Car`。这包括添加 `Table` 属性以将类映射到 `Inventory` 表，并删除构造函数。将 `Orders` 属性更新为 `IEnumerable<Order>`，使用属性初始化将属性设置为新的 `List<Car>`，并更新 `InverseProperty` 以使用 `nameof` 函数：

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using AutoLot.Dal.Entities.Base;
[Table("Inventory", Schema = "dbo")]
public partial class Car
{
    [Key]
    public int Id { get; set; }
    [StringLength(50)]
    public string Make { get; set; }
    [StringLength(50)]
    public string Color { get; set; }
    [StringLength(50)]
    public string PetName { get; set; }
    [InverseProperty(nameof(Order.CarNavigation))]
    public virtual IEnumerable Orders { get; set; } = new List();
}
```

对于这个类，你还需要更新 `ApplicationDbContext`。将 `DbSet<Car>` 更新为以下内容：

```csharp
public virtual DbSet Cars { get; set; }
```

### 清理 ApplicationDbContext

对实体的更改也会影响 `ApplicationDbContext`。我们已经删除了一些不需要的代码，现在需要更新这些更改以反映更新后的实体。打开 `ApplicationDbContext` 文件，将所有类名改为单数形式，并将 `Inventory` 改为 `Car`（保持属性名为复数形式，因为它们反映的是实体的集合）：

```csharp
public virtual DbSet CreditRisks { get; set; }
public virtual DbSet Customers { get; set; }
public virtual DbSet Inventory { get; set; }
public virtual DbSet Orders { get; set; }
```

接下来，更新 `OnModelCreating` 中的类名。你需要将类名改为单数形式，并为导航属性添加 `Navigation`：

```csharp
modelBuilder.Entity(entity =>
{
    entity.HasOne(d => d.CustomerNavigation)
        .WithMany(p => p.CreditRisks)
        .HasForeignKey(d => d.CustomerId)
        .HasConstraintName("FK_CreditRisks_Customers");
});
modelBuilder.Entity(entity =>
{
    entity.HasOne(d => d.CarNavigation)
        .WithMany(p => p.Orders)
        .HasForeignKey(d => d.CarId)
        .OnDelete(DeleteBehavior.ClientSetNull)
        .HasConstraintName("FK_Orders_Inventory");
    entity.HasOne(d => d.CustomerNavigation)
        .WithMany(p => p.Orders)
        .HasForeignKey(d => d.CustomerId)
        .HasConstraintName("FK_Orders_Customers");
});
```

### 添加基实体类

所有实体都有一个作为主键的 `Id` 属性，并且它们都需要添加一个 `TimeStamp` 字段。这非常适合创建一个基类。在 EF Core 中，基类会无缝地成为下游类所代表的表的一部分。在 `Entities` 文件夹中添加一个名为 `Base` 的新文件夹，并在该文件夹中添加一个名为 `BaseEntity` 的新类。将类更新为以下内容：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
namespace AutoLot.Dal.Entities.Base
{
    public abstract class BaseEntity
    {
        [Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
        public int Id { get; set; }
        [Timestamp]
        public byte[] TimeStamp { get; set; }
    }
}
```

接下来，更新每个类以继承自 `BaseEntity`，并删除它们的 `Id` 属性。以下是 `Car` 类的部分代码示例：

```csharp
public partial class Car : BaseEntity
{
    // [Key] public int Id { get; set; } (删除此行)
    [StringLength(50)] public string Make { get; set; }
    // ...
}
```



### 添加自有属性

EF Core 引入了一项功能，允许你将公共属性封装到一个类中，以便在不同实体中重用。这些“自有”类会像原始类的一部分一样被合并到表中，但默认的列命名约定除外。稍后会详细介绍这一点。

在 `Entities` 文件夹下创建一个名为 `Owned` 的新文件夹。在此文件夹中，添加一个名为 `Person.cs` 的新类。添加以下命名空间：

```
using System.ComponentModel.DataAnnotations;
using Microsoft.EntityFrameworkCore;
```

将代码更新为以下内容（注意 `[Owned]` 特性）：

```
[Owned]
public class Person
{
    [StringLength(50)]
    public string FirstName { get; set; }
    [StringLength(50)]
    public string LastName { get; set; }
}
```

现在，`CreditRisk` 和 `Customer` 类中的 `FirstName` 和 `LastName` 属性可以替换为以下代码（请确保添加 `AutoLot.Dal.Entities.Owned` 命名空间）：

```
public Person PersonalInformation { get; set; } = new Person();
```

当你将此更改应用到数据库时，列将按照 `<OwnedClass_PropertyName>_<PropertyName>` 的格式命名。在此示例中，列将被命名为 `PersonalInformation_FirstName` 和 `PersonalInformation_LastName`。这也许没问题，但通过使用 Fluent API，你可以调整名称，使其恢复为 `FirstName` 和 `LastName`。

打开 `ApplicationDbContext` 并导航到 `OnModelCreating` 方法。在 `CreditRisk` 配置中，添加以下代码（以粗体突出显示）：

```
modelBuilder.Entity<CreditRisk>(entity =>
{
    entity.HasOne(d => d.CustomerNavigation)
        .WithMany(p => p.CreditRisks)
        .HasForeignKey(d => d.CustomerId)
        .HasConstraintName("FK_CreditRisks_Customers");
    entity.OwnsOne(o => o.PersonalInformation,
        pd =>
        {
            pd.Property(p => p.FirstName).HasColumnName(nameof(Person.FirstName));
            pd.Property(p => p.LastName).HasColumnName(nameof(Person.LastName));
        });
});
```

接下来，为 `Customer` 类添加一个配置块，并添加相同的代码：

```
modelBuilder.Entity<Customer>(entity =>
{
    entity.OwnsOne(o => o.PersonalInformation,
        pd =>
        {
            pd.Property(p => p.FirstName).HasColumnName(nameof(Person.FirstName));
            pd.Property(p => p.LastName).HasColumnName(nameof(Person.LastName));
        });
});
```

### 添加 ApplicationDbContextFactory

当执行 EF Core CLI 来处理需要上下文实例的命令时，CLI 会查找一个派生自 `IDesignTimeDbContextFactory<TContext>` 的类。如果未找到，CLI 将尝试使用默认构造函数直接创建实例。默认构造函数的问题在于它依赖于 `OnConfiguring` 重写，而我们已经从上下文中删除了该方法。

创建上下文工厂的主要优势在于它*仅*由 EF Core CLI 使用，因此你可以安全地硬编码开发连接字符串，而不会影响任何其他数据库。

在 `EfStructures` 文件夹中创建一个名为 `ApplicationDbContextFactory` 的新类。继承 `IDesignTimeDbContextFactory<ApplicationDbContext>`，并在文件顶部添加以下 using 语句：

```
using System;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;
```

按如下方式实现 `CreateDbContext` 方法：

```
public ApplicationDbContext CreateDbContext(string[] args)
{
    var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
    var connectionString = @"server=.,5433;Database=AutoLotFinal;User Id=sa;Password=P@ssw0rd;";
    optionsBuilder.UseSqlServer(connectionString);
    Console.WriteLine(connectionString);
    return new ApplicationDbContext(optionsBuilder.Options);
}
```

`CreateDbContext` 接受一个当前未使用的参数，但该参数是为将来使用而保留的。在该方法中，创建一个类型为 `ApplicationDbContext` 的 `DbContextOptionsBuilder` 实例。设置连接字符串后（注意数据库名称已更改为 `AutoLotFinal`），调用 `UseSqlServer(connectionString)`。这是所有 .NET Core 框架的“选择加入”性质的另一个示例。你必须启用希望 `DbContext` 类使用的数据库提供程序。下一行将连接字符串打印到控制台（非必需，但有助于故障排除）。最后，使用 `DbContextOptions` 创建一个新的 `ApplicationDbContext` 实例并将其返回给调用方。

### 更新数据库

在本节中，我们对实体进行了相当多的更改。现在是时候将这些更改应用到数据库了。如果你没有更改 `ApplicationDbContextFactory` 连接字符串设置中的数据库名称，则应删除当前的 `AutoLot` 数据库，为创建更新后的数据库做准备。

**注意：** 你不必每次运行迁移时都删除数据库，但混合使用基架和迁移可能会很棘手。稍后将详细介绍迁移的工作原理。



#### 创建初始迁移

你必须使用 .NET Core CLI（以及 EF Core 全局工具）来创建和应用迁移。在 `AutoLot.Dal` 项目所在的目录中打开命令提示符，然后运行以下命令：

```
dotnet ef migrations add Initial -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

此命令会添加一个名为 `Initial` 的迁移，并将创建的文件放置在 `EfStructures\Migrations` 文件夹中（如果该文件夹不存在则会自动创建），同时使用 `ApplicationDbContext`。

**注意**

EF Core 命令不会保存已编辑的文件（与在 Visual Studio 中生成项目不同），因此你必须在运行任何 CLI 命令之前保存所有文件并生成解决方案。

这会在目标目录中创建三个文件。迁移的名称参数用作迁移的 C# 类名，并作为文件名的一部分。文件名的其余部分是创建迁移时的时间戳（`YYYYMMDDHHMMSS`）。完整名称（时间戳加迁移名称）的类名会放置在迁移类设计器的 `Migration` 特性中。EF Core 使用时间戳来按正确顺序运行迁移。

```
20200529024239_Initial.cs（你的时间戳值会不同）
20200529024239_Initial.Designer.cs（你的时间戳值会不同）
ApplicationDbContextModelSnapshot.cs
```

**注意**

在 Visual Studio 中，这三个文件会显示为两个文件，因为 Visual Studio 解决方案资源管理器会将迁移文件和迁移设计器折叠在一起。

`20200529024239_Initial.cs` 文件包含两个方法：`Up` 和 `Down`。`Up` 方法将更改应用到数据库，而 `Down` 方法则回滚这些更改。传入 `Up` 和 `Down` 方法的 `MigrationBuilder` 实例提供了直接与数据库交互的 API，以及执行原始 SQL 语句的选项（你将在下一章中执行此操作）。以下是 `Up` 方法的一部分和整个 `Down` 方法：

```
public partial class Initial : Migration
{
protected override void Up(MigrationBuilder migrationBuilder)
{
migrationBuilder.EnsureSchema(name: "dbo");
migrationBuilder.CreateTable(
name: "Customers",
columns: table => new
{
Id = table.Column(nullable: false)
.Annotation("SqlServer:Identity", "1, 1"),
TimeStamp = table.Column(rowVersion: true, nullable: true),
FirstName = table.Column(maxLength: 50, nullable: true),
LastName = table.Column(maxLength: 50, nullable: true)
},
constraints: table =>
{
table.PrimaryKey("PK_Customers", x => x.Id);
}
);
}
protected override void Down(MigrationBuilder migrationBuilder)
{
migrationBuilder.DropTable(name: "CreditRisks");
migrationBuilder.DropTable(name: "Orders");
migrationBuilder.DropTable(name: "Inventory",schema: "dbo");
migrationBuilder.DropTable(name: "Customers");
}
}
```

`EnsureSchema` 方法会检查架构是否存在，如果不存在则创建它。请注意，`Down` 方法不会删除架构，因为 EF Core 不会检查它是否不再被使用。如果你需要完全清理数据库，可以编辑 `Down` 方法来删除架构。

`20200529024239_Initial.Designer.cs` 类是数据库的累积形状，包括此迁移和所有之前的迁移（在此示例中，没有其他迁移）。`ApplicationDbContextModelSnapshot.cs` 类是基于所有迁移的数据库当前形状（同样，在此示例中，只有一个迁移）。

#### 应用迁移

创建迁移后，需要将其应用到数据库。可以使用 `dotnet ef database update` 命令手动应用迁移，也可以通过代码应用迁移。应用迁移会检查数据库是否存在，如果不存在则创建它。接下来，迁移系统会检查 `__EFMigrationHistory` 表以查找最近应用的迁移。如果该表不存在，则会创建它。

文件名中的时间戳（以及相关设计器类中的特性）用于确定迁移应用的顺序。如果使用特定的迁移名称执行数据库更新命令，则在该指定迁移之后应用的迁移将按相反顺序回滚。同样，回滚过程会执行迁移类中的 `Down` 方法。如果指定的迁移尚未应用，则所有未应用的迁移（直到并包括指定的迁移）将按顺序应用。最后，跟踪已应用迁移的 `__EFMigrationsHistory` 表会相应更新。

如果你不指定迁移名称，则所有迁移都将被应用。如果你指定 `0`（零）作为名称，则所有迁移都将被回滚。要应用你刚刚创建的 `Initial` 迁移，请在命令提示符中输入以下命令：

```
dotnet ef database update Initial -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

**注意**

严格来说，由于 `AutoLot.Dal` 项目中只有一个 `DbContext`，并且你正在更新到最新迁移，因此你只需输入 `dotnet ef database update` 即可。当只有一个 `DbContext` 类时，上下文类是可选的；如果你要更新到最新迁移，则迁移名称也是可选的。

应用命令时，你会在命令窗口中看到连接字符串输出（由于在 `ApplicationDbContextFactory` 中添加了 `Console.Writeline` 调用），如果一切成功，则会显示一条消息：

```
Done.
```

考虑到到目前为止所做的所有工作，这多少有些虎头蛇尾！

#### 删除迁移

如果你想删除迁移，首先回滚到较早的迁移，或者使用 `dotnet ef database update 0` 回滚所有迁移。你不能删除已应用到数据库的迁移。

一旦迁移被取消应用（或从未被应用），你可以从最近的迁移开始，一次删除一个。使用 `dotnet ef migrations remove` 命令删除最后一个迁移。此过程会将 `ApplicationDbContextModelSnapshot` 恢复为与先前迁移的设计器类匹配，然后从项目中删除该迁移。

**注意**

虽然可能很诱人，但不要通过文件系统删除迁移文件来移除它们。这将迫使你重建所有迁移，因为 `ModelSnapshot` 和设计器文件将不同步。

## 最终实体更新

数据模型还需要进行一些更改。首先，我们将创建一个 `Make` 类以进一步规范化数据。然后，我们将在类中将其他字段设为必填字段。首先是 `Make` 实体。



### 添加 Make 实体

目前，`Inventory` 表中的 `Make` 属性只是一个字符串。更好的设计是创建一个 `Makes` 表，并在 `Makes` 表和 `Inventory` 表之间建立外键关系。在 `Entities` 目录中添加一个名为 `Make` 的新类。在类的顶部添加以下 `using` 语句：

```
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using AutoLot.Dal.Entities.Base;
```

确保该类是 `public` 的，并继承自 `BaseEntity`。然后更新代码，使其包含一个 `Name` 属性和一个 `Cars` 导航属性：

```
public class Make : BaseEntity
{
    [StringLength(50)]
    public string Name { get; set; }
    [InverseProperty(nameof(Car.MakeNavigation))]
    public IEnumerable Cars { get; set; } = new List();
}
```

更新 `Car` 类以利用这个新关系：

```
public partial class Car : BaseEntity
{
    [Required]
    public int MakeId { get; set; }
    [ForeignKey(nameof(MakeId))]
    [InverseProperty(nameof(Make.Cars))]
    public Make MakeNavigation { get; set; }
    ...
}
```

最后，在 `ApplicationDbContext` 中为 `Make` 类添加另一个 `DbSet<T>` 属性：

```
public virtual DbSet Makes { get; set; }
```

**注意：** 如果实体类没有 `Table` 属性或用于表名的 Fluent API 配置，则表名的约定是 `DbSet<T>` 属性的名称。在这种情况下，表将被命名为 `Makes`。

现在创建另一个迁移并应用到数据库（请确保先构建项目）。每个命令必须单独一行（且仅占一行）：

```
dotnet ef migrations add AddMakeTable -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
dotnet ef database update AddMakeTable -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

当你创建此迁移时，会收到一个警告，提示可能存在数据丢失。这是因为要从 `Car` 表中删除一个列（`Make`）。这正是我们所预期（且希望）的，因此继续执行并应用迁移。

#### 在 Car 实体上添加全局查询过滤器

向 `Car` 实体添加一个全局查询过滤器，该过滤器将基于 `MakeId` 进行过滤。这与大多数经销商只销售一个品牌汽车的事实相符。所有涉及 `Car` 实体的默认查询都将根据 `MakeId` 进行过滤，除非在 LINQ 语句中使用了 `IgnoreQueryFilters`。`MakeId` 将被分配为 `ApplicationDbContext` 上的一个属性。

在 `ApplicationDbContext` 类的顶部添加一个名为 `MakeId` 的公共属性：

```
public int MakeId { get; set; }
```

接下来，在 `OnModelCreating` 重写方法中为 `Car` 类添加一个配置块。在此块中，调用 `HasQueryFilter` Fluent API 方法，并分配查询过滤器：

```
modelBuilder.Entity<Car>(entity => {
    entity.HasQueryFilter(c => c.MakeId == MakeId);
});
```

### 更新必填字段

`Car` 类上的 `PetName` 和 `Color` 属性以及 `Make` 类上的 `Name` 属性是可选的，因为字符串是可为 null 的类型。要使它们在数据库中成为不可为 null 的类型，我们可以添加 `Required` 数据注解，或者启用 C# 8 的可空性。在我们的案例中，我们将同时采用这两种方法。启用可空性将修复数据库端的问题，但 ASP.NET Core 需要 `Required` 属性用于其验证系统。

打开 `AutoLot.Dal` 项目文件，并像这样启用 C# 8 的可空性：

```
<PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <Nullable>enable</Nullable>
</PropertyGroup>
```

这也会使 SQL Server 中的 `TimeStamp` 属性变为不可为 null，因此我们希望将其恢复为可为 null。回想一下，当启用可空性时，引用类型会像值类型一样，通过在类型声明中添加问号（`?`）来使其可为 null。像这样更新 `BaseEntity` 类：

```
[Timestamp]
public byte[]? TimeStamp { get; set; }
```

现在添加一个新的迁移并将其应用到数据库（请记住，每个命令必须是一行——由于此页面大小限制，此处换行显示）：

```
dotnet ef migrations add AddRequired -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
dotnet ef database update AddRequired -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

接下来，通过添加 `Required` 属性来更新 `PetName`、`Color`（在 `Car` 中）和 `Name`（在 `Make` 中）：

```
public partial class Car : BaseEntity
{
    ...
    [StringLength(50), Required]
    public string Color { get; set; }
    [StringLength(50), Required]
    public string PetName { get; set; }
    ...
}
public class Make : BaseEntity
{
    [StringLength(50), Required]
    public string Name { get; set; }
    ...
}
```

最后一个更改，不影响 EF Core，但会影响 ASP.NET Core。ASP.NET Core 也遵循可空性，因此所有单个导航属性要么需要初始化（如列表），要么设置为可为 null 的类型。要解决此问题，请进行以下代码更改：

```
public partial class Car : BaseEntity
{
    ...
    [ForeignKey(nameof(MakeId))]
    [InverseProperty(nameof(Make.Cars))]
    public Make? MakeNavigation { get; set; }
    ...
}
public partial class CreditRisk : BaseEntity
{
    ...
    [ForeignKey(nameof(CustomerId))]
    [InverseProperty(nameof(Customer.CreditRisks))]
    public virtual Customer? CustomerNavigation { get; set; }
}
public partial class Order : BaseEntity
{
    ...
    [ForeignKey(nameof(CarId))]
    [InverseProperty(nameof(Car.Orders))]
    public virtual Car? CarNavigation { get; set; }
    [ForeignKey(nameof(CustomerId))]
    [InverseProperty(nameof(Customer.Orders))]
    public virtual Customer? CustomerNavigation { get; set; }
}
```

### 在 Order 上创建唯一索引

创建约束（唯一约束、索引等）是通过 Fluent API 完成的。要在 `Order` 表上创建一个使用 `CarId` 和 `CustomerId` 的唯一约束，请将 `Order` 配置块更新为以下内容：

```
modelBuilder.Entity<Order>(entity =>
{
    ...
    entity.HasIndex(cr => new { cr.CustomerId, cr.CarId }).IsUnique(true);
});
```

创建一个新的迁移并将其应用到数据库：

```
dotnet ef migrations add UniqueIndex -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
dotnet ef database update UniqueIndex -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

## 添加视图和 ViewModel

对我们数据库的最终更改将是添加一个 T-SQL 视图，用于检索包含 `Customer`、`Car` 和 `Make` 详细信息的 `Order` 记录，以及一个用于接收数据的 `ViewModel`。



### 添加视图

我们将通过迁移将此视图应用到数据库，尽管需要手动编写迁移代码。这样做的原因（而不是直接打开 Azure Data Studio 并运行 T-SQL 代码）是为了保持更新数据库的一站式流程。这样一来，开发人员无需先运行迁移，再运行其他脚本来使项目保持最新状态。

首先创建一个新的迁移，但先不要应用它。`Up` 和 `Down` 方法将为空，因为没有任何模型更改。然后，我们将在 `Up` 方法中编写将视图添加到数据库的代码，并在 `Down` 方法中添加删除视图的代码。

```
dotnet ef migrations add SQL -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

现在，在 `EfStructures` 文件夹中添加一个名为 `MigrationHelper` 的新类。添加 `Microsoft.EntityFrameworkCore.Migrations` 的 `using` 语句，将类设为 `static`，并添加以下方法，这些方法使用 `MigrationBuilder` 对数据库执行 SQL 语句：

```
public static class MigrationHelpers
{
public static void CreateView(MigrationBuilder migrationBuilder)
{
var sql = @"
CREATE VIEW [dbo].[CustomerOrderView]
AS
SELECT dbo.Customers.FirstName, dbo.Customers.LastName, dbo.Inventory.Color, dbo.Inventory.PetName, dbo.Makes.Name AS Make
FROM   dbo.Orders
INNER JOIN dbo.Customers ON dbo.Orders.CustomerId = dbo.Customers.Id
INNER JOIN dbo.Inventory ON dbo.Orders.CarId = dbo.Inventory.Id
INNER JOIN dbo.Makes ON dbo.Makes.Id = dbo.Inventory.MakeId ";
migrationBuilder.Sql(sql);
}
public static void DropView(MigrationBuilder migrationBuilder)
{
var sql = @"DROP VIEW [dbo].[ CustomerOrderView]";
migrationBuilder.Sql(sql);
}
}
```

接下来，更新 `20200529142150_SQL.cs` 类（你的时间戳可能不同）中的 `Up` 和 `Down` 方法，以调用这些辅助方法：

```
public partial class SQL : Migration
{
protected override void Up(MigrationBuilder migrationBuilder)
{
MigrationHelpers.CreateView(migrationBuilder);
}
protected override void Down(MigrationBuilder migrationBuilder)
{
MigrationHelpers.DropView(migrationBuilder);
}
}
```

现在，当你应用迁移时，视图将被创建。如果你回滚迁移（通过应用更早的迁移），视图将被删除。

### 添加 ViewModel

“ViewModel”一词有多种定义。我在此处（以及本书其余部分，除非另有说明）使用的定义是：一种基于模型子集或多个实体组合的数据传输机制。

> **注意**  
> 在 Windows Presentation Foundation (WPF) 领域中，当使用 MVVM 模式时，ViewModel 具有额外的含义。

在 `AutoLot.Dal` 项目中添加一个名为 `ViewModels` 的新文件夹。在此文件夹中，添加一个名为 `CustomerOrderViewModel.cs` 的类，并将以下 `using` 语句添加到文件中：

```
using System.ComponentModel.DataAnnotations.Schema;
```

接下来，将代码更新为以下内容：

```
public class CustomerOrderViewModel
{
public string FirstName { get; set; }
public string LastName { get; set; }
public string Color { get; set; }
public string PetName { get; set; }
public string Make { get; set; }
[NotMapped]
public string FullDetail => $"{FirstName} {LastName} ordered a {Color} {Make} named {PetName}";
public override string ToString() => FullDetail;
}
```

前五个属性表示来自视图的数据。`FullDetail` 属性使用 `NotMapped` 数据注释进行修饰。这通知 EF Core 此属性不应包含在数据库中。`ToString` 重写以及来自 `System.Object` 的其他属性始终被 EF Core 忽略。

### 将 ViewModel 添加到 ApplicationDbContext

最后一步是在 `ApplicationDbContext` 中注册 `CustomerOrderViewModel`，以便可以使用 LINQ 查询来获取数据。将 `AutoLot.Dal.ViewModels` 的 `using` 语句添加到 `ApplicationDbContext`，然后添加 `DbSet<T>` 属性：

```
public virtual DbSet CustomerOrderViewModels { get; set; }
```

接下来，我们必须确保让 EF Core 知道这并不代表一个可以更新其数据的表，而是一个只读视图。这是通过 Fluent API 完成的。将以下内容添加到 `OnModelCreating` 方法中：

```
modelBuilder.Entity(entity =>
{
entity.HasNoKey().ToView("CustomerOrderView","dbo");
});
```

`HasNoKey` 方法让 EF Core 知道此实体代表只读数据。这可以是一个没有主键的表，或者（像我们的情况一样）是一个视图。

## 自动数据库和迁移处理

回顾表 22-2，`DbContext` 公开了一个 `Database` 属性。这代表一个数据库外观，其中包含许多属性和方法，包括删除和创建数据库以及运行迁移的方法。与这些操作相关的三个方法列于表 22-6 中。

**表 22-6.** 以编程方式处理数据库

| `Database` 的成员 | 含义 |
| --- | --- |
| `EnsureDeleted` | 如果数据库存在则删除。如果不存在则不执行任何操作。 |
| `EnsureCreated` | 如果数据库不存在则创建。如果不存在则不执行任何操作。根据从 `DbSet<T>` 属性可访问的类创建表和列。不应用任何迁移。**注意** 不应与迁移一起使用。 |
| `Migrate` | 如果数据库不存在则创建。将所有迁移应用到数据库。 |

如表中所述，`EnsureCreated` 方法会在数据库不存在时创建它，然后根据实体模型创建表、列和索引。它不应用任何迁移。如果你正在使用迁移（就像我们一样），这会导致大量问题。每当使用迁移时，都应始终使用 `Migration` 方法以编程方式创建数据库。

### 删除并重新创建数据库

在开发过程中，删除并重新创建开发数据库，然后使用示例数据填充它可能是有益的。这创建了一个环境，可以在其中执行测试（手动或自动），而无需担心因更改数据而破坏其他测试。下一节将介绍填充数据库，但在运行种子方法之前，需要清理数据库，要么通过删除并重新创建它，要么通过删除所有记录。

在 `AutoLot.Dal` 项目中创建一个名为 `Initialization` 的新文件夹。在此文件夹中，创建一个名为 `SampleDataInitializer.cs` 的新类。在文件顶部，将 `using` 语句更新为以下内容：

```
using System;
using System.Collections.Generic;
using System.Linq;
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Entities.Base;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;
```

将类设为 `public` 和 `static`，并添加一个名为 `DropAndCreateDatabase` 的方法，该方法接受一个 `ApplicationDbContext` 实例作为参数。在此方法中，使用注入的 `ApplicationDbContext` 的 `Database` 属性调用 `EnsureDeleted` 和 `Migrate`，如下所示：

```
public static void DropAndCreateDatabase(ApplicationDbContext context)
{
context.Database.EnsureDeleted();
context.Database.Migrate();
}
```

## 数据初始化

EF Core 2.1 中添加了数据种子机制，但此过程与迁移系统紧密相关，难以使用。相反，我们将构建自己的数据种子系统，该系统可以按需运行。你在上一节中创建的 `SampleDataInitializer` 类将包含用于创建、加载和清理数据库的所有代码。另一个文件将保存所有示例数据，你现在将创建该文件。



### 创建示例数据

在 `Initialization` 文件夹中添加一个名为 `SampleData.cs` 的新文件。将该类设为公共静态类，并将 `using` 语句更新为以下内容：

```
using System.Collections.Generic;
using AutoLot.Dal.Entities;
using AutoLot.Dal.Entities.Owned;
```

该文件包含五个用于创建示例数据的静态函数：

```
public static class SampleData
{
public static List<Customer> Customers =>
new List<Customer>
{
new Customer {Id = 1, PersonalInformation = new Person{FirstName = "Dave", LastName = "Brenner"}},
new Customer {Id = 2, PersonalInformation = new Person{FirstName = "Matt", LastName = "Walton"}},
new Customer {Id = 3, PersonalInformation = new Person{FirstName = "Steve", LastName = "Hagen"}},
new Customer {Id = 4, PersonalInformation = new Person{FirstName = "Pat", LastName = "Walton"}},
new Customer {Id = 5, PersonalInformation = new Person{FirstName = "Bad", LastName = "Customer"}},
};
public static List<Make> Makes => new List<Make>
{
new Make {Id = 1, Name = "VW"},
new Make {Id = 2, Name = "Ford"},
new Make {Id = 3, Name = "Saab"},
new Make {Id = 4, Name = "Yugo"},
new Make {Id = 5, Name = "BMW"},
new Make {Id = 6, Name = "Pinto"},
};
public static List<Car> Inventory => new List<Car>
{
new Car {Id = 1, MakeId = 1, Color = "Black", PetName = "Zippy"},
new Car {Id = 2, MakeId = 2, Color = "Rust", PetName = "Rusty"},
new Car {Id = 3, MakeId = 3, Color = "Black", PetName = "Mel"},
new Car {Id = 4, MakeId = 4, Color = "Yellow", PetName = "Clunker"},
new Car {Id = 5, MakeId = 5, Color = "Black", PetName = "Bimmer"},
new Car {Id = 6, MakeId = 5, Color = "Green", PetName = "Hank"},
new Car {Id = 7, MakeId = 5, Color = "Pink", PetName = "Pinky"},
new Car {Id = 8, MakeId = 6, Color = "Black", PetName = "Pete"},
new Car {Id = 9, MakeId = 4, Color = "Brown", PetName = "Brownie"},
};
public static List<Order> Orders => new List<Order>
{
new Order {Id = 1, CustomerId = 1, CarId = 5},
new Order {Id = 2, CustomerId = 2, CarId = 1},
new Order {Id = 3, CustomerId = 3, CarId = 4},
new Order {Id = 4, CustomerId = 4, CarId = 7},
};
public static List<CreditRisk> CreditRisks => new List<CreditRisk>
{
new CreditRisk
{
Id = 1,
CustomerId = Customers[4].Id,
PersonalInformation = new Person{
FirstName = Customers[4].PersonalInformation.FirstName,
LastName = Customers[4].PersonalInformation.LastName
}
}
};
}
```

### 加载或删除示例数据

下一步是创建将示例数据添加到数据库以及从数据库中删除的方法。

#### 删除数据并重置标识列

打开 `StoreDataInitializer.cs` 类，并添加一个名为 `ResetIdentity` 的方法。此方法会重置数据库中所有表的标识列。该方法利用 `ApplicationDbContext` 的 `Model` 属性来获取实际的架构和表名，因为 `DBCC ChecIdent` 函数需要使用数据库名称，而不能使用它们映射到的 C# 类名：

```
internal static void ResetIdentity(ApplicationDbContext context)
{
foreach (var entity in context.Model.GetEntityTypes())
{
if (entity.FindPrimaryKey()==null)
{
continue;
}
var tableName = entity.GetTableName();
var schemaName = entity.GetSchema();
context.Database.ExecuteSqlRaw($"DBCC CHECKIDENT (\"{schemaName}.{tableName}\", RESEED, 1);");
}
}
```

> **注意**  
> 应谨慎使用数据库外观的 `ExecuteSqlRaw` 方法，以防止潜在的 SQL 注入攻击。

下一个方法会清除数据库中的数据并重置标识列。字符串数组确保按正确顺序清除表。

```
internal static void ClearData(ApplicationDbContext context)
{
var entities = new[] {
typeof(Order).FullName,
typeof(Customer).FullName,
typeof(Car).FullName,
typeof(Make).FullName,
typeof(CreditRisk).FullName
};
foreach (var entityName in entities)
{
var entity = context.Model.FindEntityType(entityName);
var tableName = entity.GetTableName();
var schemaName = entity.GetSchema();
context.Database.ExecuteSqlRaw($"DELETE FROM {schemaName}.{tableName}");
context.Database.ExecuteSqlRaw($"DBCC CHECKIDENT (\"{schemaName}.{tableName}\", RESEED, 1);");
}
}
```

#### 将数据加载到数据库

内部的 `SeedData` 方法将 `SampleData` 方法中的数据添加到 `ApplicationDbContext` 的实例中，然后将数据持久化到数据库。

```
internal static void SeedData(ApplicationDbContext context)
{
ProcessInsert(context, context.Customers, SampleData.Customers);
ProcessInsert(context, context.Makes, SampleData.Makes);
ProcessInsert(context, context.Cars, SampleData.Inventory);
ProcessInsert(context, context.Orders, SampleData.Orders);
ProcessInsert(context, context.CreditRisks, SampleData.CreditRisks);
static void ProcessInsert<TEntity>(
ApplicationDbContext context,
DbSet<TEntity> table,
List<TEntity> records) where TEntity : BaseEntity
{
//检查是否存在任何记录
if (!table.Any())
{
//创建执行策略以持有显式事务
IExecutionStrategy strategy = context.Database.CreateExecutionStrategy();
strategy.Execute(() =>
{
using var transaction = context.Database.BeginTransaction();
try
{
var metaData = context.Model.FindEntityType(typeof(TEntity).FullName);
context.Database.ExecuteSqlRaw(
$"SET IDENTITY_INSERT {metaData.GetSchema()}.{metaData.GetTableName()} ON");
table.AddRange(records);
context.SaveChanges();
context.Database.ExecuteSqlRaw(
$"SET IDENTITY_INSERT {metaData.GetSchema()}.{metaData.GetTableName()} OFF");
transaction.Commit();
}
catch (Exception)
{
transaction.Rollback();
}
});
}
}
}
```

`SeedData` 方法使用一个局部函数来处理数据。此方法使用了大量代码，这些代码将在下一章中更详细地解释。它首先检查表是否有任何记录，如果没有，则继续处理示例数据。从数据库外观创建一个 `ExecutionStrategy`，用于创建显式事务，这是打开和关闭标识插入所必需的。添加记录，如果一切成功，则提交事务；否则，回滚事务。

这两个方法是公共的，用于重置数据库。`InitializeData` 在填充数据之前删除并重新创建数据库，而 `ClearDatabase` 方法仅删除所有记录，重置标识，然后填充数据。

```
public static void InitializeData(ApplicationDbContext context)
{
DropAndCreateDatabase(context);
SeedData(context);
}
public static void ClearAndReseedDatabase(ApplicationDbContext context)
{
context.Database.Migrate();
ClearData(context);
SeedData(context);
}
```

## 将实体和视图模型与数据访问层分离

目前，数据访问层是一个一体化项目，所有 EF Core 代码和实体都组合在一起。虽然这对于某些应用程序来说已经足够，但更常见的是将它们分开会更有益。幸运的是，这非常简单。

向解决方案中添加一个名为 `AutoLot.Dal.Models` 的新 .NET Core 类库项目，并删除生成的 `Class1.cs` 类。添加 `Microsoft.EntityFrameworkCore.Abstractions` NuGet 包，并为新项目启用 C# 8 可为空性：

```
<PropertyGroup>
  <TargetFramework>netcoreapp3.1</TargetFramework>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

将 `Entities` 和 `ViewModels` 文件夹移动到新项目中。清理命名空间，现在您就实现了更好的关注点分离。



## 总结

本章开启了 Entity Framework Core 的探索之旅。本章研究了 EF Core 的基础知识、查询的执行方式以及 EF Core 命令行界面。接着，你从第 21 章的 AutoLot 数据库中生成了实体和一个派生的`DbContext`类。

本章其余部分重点构建了 AutoLot 数据访问层的核心。首先从现有数据中生成了实体（及其数据注解）和视图模型，然后根据当前需求进行了更新。还探讨了如何使用 Fluent API 配置关系与数据库约束。通过创建迁移将实体应用到数据库，并用于创建 SQL Server 对象（在 AutoLot 中是一个视图）。

下一章，你将深入探讨创建、读取、更新和删除（CRUD）操作，并通过在`AutoLot.Dal`中实现仓储模式来完成数据访问层。

