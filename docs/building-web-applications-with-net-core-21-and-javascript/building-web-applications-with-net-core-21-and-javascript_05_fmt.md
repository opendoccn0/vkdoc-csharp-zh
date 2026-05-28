# 3. 构建数据访问层，第 1 部分

在 EF Core 基础就绪后，是时候开始为 SpyStore 应用程序构建数据访问层了。如果你没有阅读本书的引言，简而言之：本书构建了一个我们称之为 SpyStore 的虚构电子商务网站。它大致基于随 .NET 1.1 SDK 作为示例应用程序提供的 IBuySpy 数据库。在本章中，你将构建实体类、派生的 `DbContext` 和 `IDesignTimeDbContextFactory`，然后创建迁移以更新数据库使其与实体模型匹配。

完成基本实体后，你将使用 EF Core 迁移添加 SQL Server 对象（一个 T-SQL 函数、两个视图和一个存储过程）。接下来，你将向实体添加计算列，并将 SQL Server 函数映射到 C#。最后，你将创建视图模型，完成数据访问层的对象图。

### 注意

本书本质上是高度水平化的——首先构建数据访问层，然后是 Web 服务，最后是用户界面。这样划分章节有助于教学，但与应用程序应如何开发（即垂直开发）相反。本书还（在很大程度上）忽略了错误处理。这是有意为之，以免使示例过于臃肿。

## SpyStore 数据库

SpyStore 数据库如图 3-1 所示。该数据库非常简单，只有六个表：用于商店目录的 `Categories` 和 `Products`，用于存储客户信息的 `Customers`，用于购物车的 `ShoppingCartRecords`，以及用于客户订单历史的 `Orders` 和 `OrderDetails`。

![../images/416920_2_En_3_Chapter/416920_2_En_3_Fig1_HTML.jpg](img/416920_2_En_3_Fig1_HTML.jpg)

图 3-1

SpyStore 数据库

## 构建上下文和实体类

派生的 `DbContext` 类与实体紧密关联，通常需要同时开发。本章的这一部分将构建实体和 `StoreContext` 类。

### StoreContext 类

要创建的第一个 EF Core 组件是派生的 `DbContext` 类。从 `SpyStore.Dal` 项目中删除 `Class1.cs` 文件。在 `SpyStore.Dal` 项目中，创建一个名为 `EfStructures` 的新文件夹，并在该文件夹中添加一个名为 `StoreContext.cs` 的新类。向该类添加以下命名空间：

```
using Microsoft.EntityFrameworkCore;
using SpyStore.Models.Entities;
using SpyStore.Models.Entities.Base;
```

将类设为 `public`，继承自 `DbContext`，并添加 `OnModelCreating` 重写方法。`OnModelCreating` 方法将用于放置 Fluent API 代码。更新后的代码如下所示：

```
public class StoreContext : DbContext
{
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
    }
}
```

接下来，创建一个公共构造函数，该函数接收 `DbContextOptions<StoreContext>` 类的实例。然后将这些选项传递给基类，以配置派生的 `DbContext` 实例：

```
public class StoreContext : DbContext
{
    public StoreContext(DbContextOptions<StoreContext> options)
        : base(options)
    {
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
    }
}
```

这是基本的 `StoreContext` 类。随着实体的创建，此文件将被更新，以添加 `DbSet<T>` 属性和 Fluent API 代码。

### 注意

`DbContext` 类包含另一个可重写的方法 `OnConfiguring`。这是一个备用方法，如果 `DbContext` 类未在其他地方配置，则可以使用它来配置该类。这通常用于为 EF Core 工具配置类实例。`IDesignTimeDbContextFactory<TContext>` 接口是更好的选择，将在下一节介绍。

### StoreContextFactory 类

`IDesignTimeDbContextFactory<TContext>` 接口由 EF Core 工具使用，用于创建 `TContext` 派生 `DbContext` 类的实例。需要派生 `DbContext` 类实例的 EF Core 工具将查找 `IDesignTimeDbContextFactory<TContext>` 的实现，其中 `TContext` 是要创建的实例。`IDesignTimeDbContextFactory<TContext>` 类永远不会被正在运行的应用程序使用，仅由 EF Core 工具使用。

`IDesignTimeDbContextFactory<T>` 接口中只有一个方法 `CreateDbContext`。此方法接受一个参数，即字符串数组。此参数目前未被 EF Core 使用，但保留用于将来的版本，届时命令行参数可以传递到该方法中。

首先，在 `SpyStore.Dal` 项目的 `EfStructures` 文件夹中添加一个名为 `StoreContextFactory.cs` 的新类。在文件顶部添加以下命名空间：

```
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;
using Microsoft.EntityFrameworkCore.Diagnostics;
```

将类更改为 `public` 并实现 `IDesignTimeDbContextFactory<StoreContext>` 接口，如下所示：

```
public class StoreContextFactory
    : IDesignTimeDbContextFactory<StoreContext>
{
}
```

需要实现一个方法 `CreateDbContext`。`CreateDbContext` 方法返回一个已配置的 `StoreContext` 类实例。按如下所示实现该方法：

```
public class StoreContextFactory
    : IDesignTimeDbContextFactory<StoreContext>
{
    public StoreContext CreateDbContext(string[] args)
    {
    }
}
```

要创建一个已配置的 `StoreContext`，首先创建 `DbContextOptionsBuilder<StoreContext>` 的实例，并添加连接字符串变量。将以下代码添加到 `CreateDbContext` 方法中：

```
var optionsBuilder = new DbContextOptionsBuilder<StoreContext>();
var connectionString = @"Server=.,5433;Database=SpyStore21; User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=true;";
```

### 注意

如果你没有使用 Docker，或者以不同方式配置了 Docker 实例的 SQL Server，则需要更新连接字符串以匹配你的环境。

使用 `optionsBuilder` 将提供程序设置为 SQL Server。除了必需的连接字符串外，还可以使用 `EnableRetryOnFailure` 方法启用 SQL Server 连接弹性。这是一个便捷的简写方法，它创建一个 `SqlServerRetryingExecutionStrategy` 实例，默认重试次数为 5（重试延迟为 30 秒），并使用 `SqlServerTransientExceptionDetector` 来确定是否应重试该操作。接下来添加以下代码：

```
optionsBuilder.UseSqlServer(connectionString, options => options.EnableRetryOnFailure());
```

### 注意

你也可以创建自定义执行策略。虽然我在上一版中介绍过这一点，但我发现在我为客户构建的任何生产应用程序中，我从未需要创建过自定义执行策略。但是，如果你想创建自己的策略，可以在帮助文档中找到更多信息：[`https://docs.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency`](https://docs.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency)。

要设置的最后一个选项是将客户端评估警告视为错误选项。以下代码行配置 `EF Core`，使其在引发客户端评估警告时抛出异常：

```
optionsBuilder.ConfigureWarnings(warnings =>
warnings.Throw(RelationalEventId.QueryClientEvaluationWarning));
```

接下来，添加一行代码，将连接字符串写入控制台窗口。这会在执行命令时打印上下文工厂使用的连接字符串，有助于排查 `EF Core` 工具的问题：

```
Console.WriteLine(connectionString);
```

最后，使用 `DbContextOptionsBuilder` 中的选项创建 `StoreContext` 的实例，并将其返回给调用代码：

```
return new StoreContext(optionsBuilder.Options);
```

完整的文件如清单 3-1 所示。

```
public class StoreContextFactory :
IDesignTimeDbContextFactory
{
public StoreContext CreateDbContext(string[] args)
{
var optionsBuilder = new DbContextOptionsBuilder();
var connectionString = @"Server=.,5433;Database=SpyStore21;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=true;";
optionsBuilder.UseSqlServer(connectionString,
options => options.EnableRetryOnFailure());
optionsBuilder.ConfigureWarnings(warnings =>
warnings.Throw(RelationalEventId.QueryClientEvaluationWarning));
Console.WriteLine(connectionString);
return new StoreContext(optionsBuilder.Options);
}
}
清单 3-1
完整的 StoreContextFactory.cs 文件
```

## 构建 SpyStore 实体

构成 SpyStore 实体模型的类是继承类和拥有类的组合，它们共同创建了 SpyStore 数据库。图 3-1 中的每个表都将由一个主实体类、其基类以及（对于 `ProductDetails` 表）一个 `Owned` 实体来表示。

> **注意**
>
> 本章将完成实体的大部分配置。两个计算列将在下一章中创建。

### 构建基础实体类

SpyStore 数据库中的所有表都有一个名为 `Id` 的整数主键和一个名为 `TimeStamp` 的 `Timestamp` 字段。这些公共属性将被放置在一个基类中，并用于所有实体。

在 `SpyStore.Models` 项目中，删除 `Class1.cs` 文件。在项目中添加一个名为 `Entities` 的新文件夹，在 `Entities` 文件夹下创建一个名为 `Base` 的新文件夹，然后在 `Base` 文件夹中添加一个名为 `EntityBase.cs` 的新类。向该类添加以下命名空间：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

将类设为公共和抽象（因为它只会被继承），并添加两个自动属性：`Id`（`int` 类型）和 `TimeStamp`（`byte[]` 类型）：

```
public abstract class EntityBase
{
public int Id { get; set; }
public byte[] TimeStamp { get; set; }
}
```

> **注意**
>
> 本书篇幅有限，无法完整介绍 EF 约定、数据注释和 Fluent API 方法。要探索塑造实体和底层数据库的所有可用选项，请阅读以下网址的文档：[`https://docs.microsoft.com/en-us/ef/core/modeling/`](https://docs.microsoft.com/en-us/ef/core/modeling/)。

#### 配置 EntityBase 类

使用 SQL Server 提供程序时，约定规定实体上名为 `Id` 且数据类型为 `int` 的属性将映射为 `int` 类型的标识序列和主键。您将要添加的数据注释执行完全相同的操作，但使代码更具可读性。`Key` 属性将模型上的属性标识为主键。`DatabaseGenerated` 属性与 `DatabaseGeneratedOption` 的 `Identity` 选项一起使用，将该属性映射到 SQL Server 中的 `Identity` 列。通过添加以下代码更新 `Id` 属性：

```
[Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
public int Id { get; set; }
```

接下来要添加的数据注释是 `Timestamp` 属性。这会将属性映射到 SQL Server 中的 `TimeStamp` 列，为并发检查提供支持。按如下方式使用该属性更新 `TimeStamp` 属性：

```
[Timestamp]
public byte[] TimeStamp { get; set; }
```

完整的基类如清单 3-2 所示。

```
public abstract class EntityBase
{
[Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
public int Id { get; set; }
[Timestamp]
public byte[] TimeStamp { get; set; }
}
清单 3-2
EntityBase 类
```

### 创建 Category 实体类

在 `Entities` 文件夹中，添加一个名为 `Category.cs` 的新类。向该类添加以下命名空间：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
```

将类更改为公共，继承自 `EntityBase`，并添加一个名为 `CategoryName` 的字符串属性，如下代码所示：

```
public class Category : EntityBase
{
public string CategoryName { get; set; }
}
```

#### 配置 Category 类

与 `EntityBase` 类一样，将使用数据注释来塑造从 `Category` 类创建的表。对于 `CategoryName` 字段，添加 `DataType` 和 `MaxLength` 注释。`DataType` 注释将类型细化到高级字符串数据类型之外，而 `MaxLength` 注释设置 SQL Server 中文本字段的大小。`MaxLength` 属性也用于 Core MVC 验证，这将在本书后面介绍。将 `Category.cs` 类中的代码更新为以下内容：

```
public class Category : EntityBase
{
[DataType(DataType.Text), MaxLength(50)]
public string CategoryName { get; set; }
}
```

`EF Core` 中的表名约定基于 `DbContext` 类中 `DbSet<T>` 属性的名称。表名也可以使用 `Table` 属性设置。为了指定架构，必须使用 `Table` 属性。要将表名设置为 Store 架构中的 `Categories`，请将代码更新为以下内容：

```
[Table("Categories", Schema = "Store")]
public class Category : EntityBase
{
[DataType(DataType.Text), MaxLength(50)]
public string CategoryName { get; set; }
}
```

#### 添加导航属性

`Categories` 表位于与 `Products` 表的一对多关系的“一”端。这由 `List<Product>` 表示，其中 `Product` 类代表 `Products` 表。添加一个新属性来表示这一点，如下所示：

## 创建 Customer 实体类

在 `Entities` 目录中添加一个名为 `Customer.cs` 的新类文件。向该类添加以下 using 语句：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Newtonsoft.Json;
using SpyStore.Models.Entities.Base;
```

将代码更新为以下内容：

```csharp
public class Customer : EntityBase
{
    public string FullName { get; set; }
    public string EmailAddress { get; set; }
    public string Password { get; set; }
}
```

#### 配置 Customer 类

除了您已经使用过的属性之外，`Customer` 类还使用 `Required` 属性来指示修饰的字段将映射到 `not null` 列。`Required` 属性也用于 ASP.NET Core 验证。`Display` 和 `EmailAddress` 属性由 ASP.NET Core 使用，EF Core 不使用它们。这些将在后面的章节中介绍。将类更新为以下内容：

```csharp
[Table("Customers", Schema = "Store")]
public class Customer : EntityBase
{
    [DataType(DataType.Text), MaxLength(50), Display(Name = "Full Name")]
    public string FullName { get; set; }
    [Required]
    [EmailAddress]
    [DataType(DataType.EmailAddress), MaxLength(50)]
    [Display(Name = "Email Address")]
    public string EmailAddress { get; set; }
    [Required]
    [DataType(DataType.Password), MaxLength(50)]
    public string Password { get; set; }
}
```

#### 添加导航属性

`Customers` 表与 `Orders` 和 `ShoppingCartRecords` 表处于一对多关系的“一”端。添加两个新属性及其特性来表示这种关系，如下所示：

```csharp
[InverseProperty(nameof(Order.CustomerNavigation))]
public List<Order> Orders { get; set; } = new List<Order>();
[InverseProperty(nameof(ShoppingCartRecord.CustomerNavigation))]
public List<ShoppingCartRecord> ShoppingCartRecords { get; set; } =
    new List<ShoppingCartRecord>();
```

需要向这些列表添加一个额外的特性 `JsonIgnore`。EF Core 不使用此特性，但它用于 JSON 序列化。它可以防止 JSON 序列化器遍历标记了此特性的属性，否则会导致循环引用。本书后面介绍的 ASP.NET Core RESTful 服务需要此特性。将属性更新为以下内容：

```csharp
[InverseProperty(nameof(Order.CustomerNavigation))]
[JsonIgnore]
public List<Order> Orders { get; set; } = new List<Order>();
[InverseProperty(nameof(ShoppingCartRecord.CustomerNavigation))]
[JsonIgnore]
public List<ShoppingCartRecord> ShoppingCartRecords { get; set; } =
    new List<ShoppingCartRecord>();
```

完整的客户类如清单 3-4 所示。

##### 清单 3-4 Customer 类

```csharp
public class Customer : EntityBase
{
    [DataType(DataType.Text), MaxLength(50), Display(Name = "Full Name")]
    public string FullName { get; set; }
    [Required]
    [EmailAddress]
    [DataType(DataType.EmailAddress), MaxLength(50)]
    [Display(Name = "Email Address")]
    public string EmailAddress { get; set; }
    [Required]
    [DataType(DataType.Password), MaxLength(50)]
    public string Password { get; set; }
    [InverseProperty(nameof(Order.CustomerNavigation))]
    [JsonIgnore]
    public List<Order> Orders { get; set; } = new List<Order>();
    [InverseProperty(nameof(ShoppingCartRecord.CustomerNavigation))]
    [JsonIgnore]
    public List<ShoppingCartRecord> ShoppingCartRecords { get; set; } =
        new List<ShoppingCartRecord>();
}
```

#### 将 Customer 实体添加到 StoreContext

在 `SpyStoreContext` 类的构造函数之后、`OnModelCreating` 方法之前添加以下代码：

```csharp
public DbSet<Customer> Customers { get; set; }
```

#### 配置唯一索引

索引是通过在 `OnModelCreating` 方法中使用 `ModelBuilder` 类的方法，通过 C# 代码配置的。要在 `Customer` 表的 `EmailAddress` 属性上创建唯一索引，请在 `OnModelCreating` 方法中输入以下代码，如下所示：

```csharp
modelBuilder.Entity<Customer>(entity =>
{
    entity.HasIndex(e => e.EmailAddress).HasName("IX_Customers").IsUnique();
});
```

## 创建 Order 实体类

`Order` 模型被分为两个类。`OrderBase` 类将包含所有直接映射到数据库的属性。`Order` 类将包含导航属性，并直接映射到数据库表 Orders。基类将在本章后面用于创建视图模型。

#### OrderBase 类

在 `Entities/Base` 目录中添加一个名为 `OrderBase.cs` 的新类文件。向该类添加以下 using 语句：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

将类改为`public`，继承自`EntityBase`，并向该类添加以下属性和特性。完整的`OrderBase`类如清单 3-5 所示。

```csharp
public class OrderBase : EntityBase
{
    [DataType(DataType.Date)]
    [Display(Name = "Date Ordered")]
    public DateTime OrderDate { get; set; }
    [DataType(DataType.Date)]
    [Display(Name = "Date Shipped")]
    public DateTime ShipDate { get; set; }
    [Display(Name="Customer")]
    public int CustomerId { get; set; }
}
// 清单 3-5
// OrderBase 类
```

基类将与`Order`类结合使用，因此它不包含`Table`特性。

## 添加 Order 模型类

在`Entities`目录中添加一个名为`Order.cs`的新类文件。向该类添加以下`using`语句：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
```

将类设为`public`，继承自`OrderBase`，并添加`Table`特性：

```csharp
[Table("Orders", Schema = "Store")]
public class Order : OrderBase
{
}
```

### 添加导航属性

`Orders`表与`OrderDetails`表处于一对多关系的“一”端。这与之前相同，使用`List<OrderDetail>`属性表示，如下所示：

```csharp
[InverseProperty(nameof(OrderDetail.OrderNavigation))]
public List<OrderDetail> OrderDetails { get; set; } =
    new List<OrderDetail>();
```

`Orders`表还与`Customers`表存在多对一关系（你在本章前面已经创建了`Customers` → `Orders`的导航属性）。多端必须有一个外键来表示关系的父端。在此模型中，外键属性是添加到`OrderBase`类的`CustomerId`属性。导航属性本身与父属性类型相同，并带有`ForeignKey`数据注释。向`Order`类添加以下代码：

```csharp
[ForeignKey(nameof(CustomerId))]
public Customer CustomerNavigation { get; set; }
```

我使用`<ClassName>Navigation`的命名约定来命名导航属性，以减少属性名称与类名相同造成的混淆。完整的`Order`类如清单 3-6 所示。

```csharp
[Table("Orders", Schema = "Store")]
public class Order : OrderBase
{
    [ForeignKey(nameof(CustomerId))]
    public Customer CustomerNavigation { get; set; }
    [InverseProperty(nameof(OrderDetail.OrderNavigation))]
    public List<OrderDetail> OrderDetails { get; set; } =
        new List<OrderDetail>();
}
// 清单 3-6
// Order 类
```

### 将 Order 实体添加到 StoreContext

在`SpyStoreContext`类的构造函数之后、`OnModelCreating`方法之前添加以下代码：

```csharp
public DbSet<Order> Orders { get; set; }
```

### 配置数据类型和默认值

Fluent API 可以更好地控制为表创建的数据类型，并允许设置服务器端默认值。`ShipDate`和`OrderDate`列应设置为 SQL Server 数据类型`datetime`，默认值为 SQL Server 函数`getdate`。

在`OnModelCreating`方法中添加以下代码：

```csharp
modelBuilder.Entity<Order>(entity =>
{
    entity.Property(e =>
        e.OrderDate).HasColumnType("datetime").HasDefaultValueSql("getdate()");
    entity.Property(e =>
        e.ShipDate).HasColumnType("datetime").HasDefaultValueSql("getdate()");
});
```

### 添加模型级查询过滤器

无需将客户 ID 添加到每个查询中，而是使用全局查询过滤器向每个查询添加一个`where`子句，将结果限制为上下文中设置的客户 ID。可以在 LINQ 中使用`IgnoreQueryFilters()`忽略此过滤器。在`StoreContext`类的顶部添加以下属性：

```csharp
public int CustomerId { get; set; }
```

此属性用于全局查询过滤器。要将过滤器添加到`Order`实体，请在`OnModelCreating`方法中添加以下代码：

```csharp
modelBuilder.Entity<Order>()
    .HasQueryFilter(x => x.CustomerId == CustomerId);
```

## 添加 Order Detail 模型类

`OrderDetail`实体也将导航属性与基属性分开。

### OrderDetailBase 类

在`Entities\Base`目录下添加一个名为`OrderDetailBase.cs`的新类文件。向该类中添加以下`using`语句：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

将类改为`public`，继承自`EntityBase`，并向该类添加以下属性和特性，如代码清单 3-7 所示。

```csharp
public class OrderDetailBase : EntityBase
{
    [Required]
    public int OrderId { get; set; }
    [Required]
    public int ProductId { get; set; }
    [Required]
    public int Quantity { get; set; }
    [Required, DataType(DataType.Currency), Display(Name = "Unit Cost")]
    public decimal UnitCost { get; set; }
}
// 代码清单 3-7
// OrderDetailBase 类
```

`OrderId`和`ProductId`属性将用作`OrderDetail`类中`ForeignKey`特性的目标。

### OrderDetail 类

在`Entities`目录下添加一个名为`OrderDetail.cs`的新类文件。向该类中添加以下`using`语句：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
```

将类设为`public`，继承自`OrderDetailBase`，并添加适当的`Table`特性。导航属性将在本章后面添加。

```csharp
[Table("OrderDetails", Schema = "Store")]
public class OrderDetail : OrderDetailBase
{
}
```

### 添加导航属性

`OrderDetail`实体位于`OrderDetails`表与`Orders`和`Products`表之间一对多关系的多端。`OrderId`和`ProductId`属性是外键。向`OrderDetail`类中添加以下代码：

```csharp
[ForeignKey(nameof(OrderId))]
public Order OrderNavigation { get; set; }
[ForeignKey(nameof(ProductId))]
public Product ProductNavigation { get; set; }
```

完整的`OrderDetail`类如代码清单 3-8 所示。


# 代码清单 3-8: `OrderDetail` 类

```csharp
[Table("OrderDetails", Schema = "Store")]
public class OrderDetail : OrderDetailBase
{
    [ForeignKey(nameof(OrderId))]
    public Order OrderNavigation { get; set; }
    [ForeignKey(nameof(ProductId))]
    public Product ProductNavigation { get; set; }
}
```

## 将 `OrderDetail` 实体添加到 Store 上下文

在 `SpyStoreContext` 类中，构造函数之后、`OnModelCreating` 方法之前添加以下代码：

```csharp
public DbSet<OrderDetail> OrderDetails { get; set; }
```

## 配置 `UnitCost` 列类型

`UnitCost` 字段需要映射到 SQL 数据类型为 `money` 的列：

```csharp
modelBuilder.Entity<OrderDetail>(entity =>
{
    entity.Property(e => e.UnitCost).HasColumnType("money");
});
```

## 添加 Product 和 ProductDetails 模型类

`ProductDetails` 类是一个“自有”实体，将作为属性添加到 `Product` 类中。

### ProductDetails 自有类

在 `Entities\Base` 目录下添加一个名为 `ProductDetails.cs` 的新类文件。向该类中添加以下 using 语句：

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.EntityFrameworkCore;
```

将类改为 `public`，并向该类添加以下属性和特性。注意类顶部的 `Owned` 特性。这将该类配置为能够作为属性添加到另一个实体中。完整的类如代码清单 3-9 所示。

```csharp
[Owned]
public class ProductDetails
{
    [MaxLength(3800)]
    public string Description { get; set; }
    [MaxLength(50)]
    public string ModelNumber { get; set; }
    [MaxLength(50)]
    public string ModelName { get; set; }
    [MaxLength(150)]
    public string ProductImage { get; set; }
    [MaxLength(150)]
    public string ProductImageLarge { get; set; }
    [MaxLength(150)]
    public string ProductImageThumb { get; set; }
}
```

**代码清单 3-9: `ProductDetails` 自有类**

### Product 类

在 `Entities` 目录下添加一个名为 `Product.cs` 的新类文件。向该类中添加以下 using 语句：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Newtonsoft.Json;
using SpyStore.Models.Entities.Base;
```

将 `Product` 类更新为以下代码。注意 `ProductDetails` 类只是另一种可用于塑造实体的数据类型。除非使用 Fluent API 进行配置，否则 `ProductDetails` 类中的所有字段都将以 `Details_<PropertyName>` 的名称带入 `Products` 表：

```csharp
[Table("Products", Schema = "Store")]
public class Product : EntityBase
{
    public ProductDetails Details { get; set; } = new ProductDetails();
    public bool IsFeatured { get; set; }
    [DataType(DataType.Currency)]
    public decimal UnitCost { get; set; }
    [DataType(DataType.Currency)]
    public decimal CurrentPrice { get; set; }
    public int UnitsInStock { get; set; }
    [Required]
    public int CategoryId { get; set; }
}
```

### 添加导航属性

`Products` 表位于与 `ShoppingCartRecords` 和 `OrderDetails` 表的一对多关系的一端。这与之前相同，使用 `List<T>` 属性表示，如下所示：

```csharp
[InverseProperty(nameof(ShoppingCartRecord.ProductNavigation))]
public List<ShoppingCartRecord> ShoppingCartRecords { get; set; }
= new List<ShoppingCartRecord>();
[InverseProperty(nameof(OrderDetail.ProductNavigation))]
public List<OrderDetail> OrderDetails { get; set; }
= new List<OrderDetail>();
```

`Products` 表也位于与 `Categories` 表的一对多关系的多端。向 `Product` 类中添加以下代码：

```csharp
[JsonIgnore]
[ForeignKey(nameof(CategoryId))]
public Category CategoryNavigation { get; set; }
```

### 添加 NotMapped 属性

标记有 `NotMapped` 特性的属性存在于 C# 中，但不会映射到数据库。`NotMapped` 字段的一个用途是在实体级别公开导航属性上的属性。这消除了 JSON 序列化器遍历相关实体的需要。需要为 API 在 Product 实体上公开 `Category` 类的 `CategoryName` 属性。向 `Product` 类中添加以下代码：

```csharp
[NotMapped]
public string CategoryName => CategoryNavigation?.CategoryName;
```

如果相关的 `Category` 实体已加载到更改跟踪器中，则 `CategoryName` 属性会在 `Product` 级别公开。整个 Product 类如代码清单 3-10 所示。


# StoreContext 和实体配置

## 将 Product 实体添加到 StoreContext

在 `SpyStoreContext` 类中，构造函数之后、`OnModelCreating` 方法之前添加以下代码：

```csharp
public DbSet<Product> Products { get; set; }
```

## 配置数据类型和自有实体属性名称

`UnitCost` 和 `CurrentPrice` 列需要映射到 SQL Server 的 money 数据类型。将以下代码添加到 `OnModelCreating` 方法中：

```csharp
modelBuilder.Entity<Product>(entity =>
{
    entity.Property(e => e.UnitCost).HasColumnType("money");
    entity.Property(e => e.CurrentPrice).HasColumnType("money");
});
```

Fluent API 用于覆盖 `Owned` 实体的默认命名约定。添加到 `OnModelCreating` 方法中的完整代码如清单 3-11 所示（`Owned` 实体名称代码以粗体显示）。

```csharp
modelBuilder.Entity<Product>(entity =>
{
    entity.Property(e => e.UnitCost).HasColumnType("money");
    entity.Property(e => e.CurrentPrice).HasColumnType("money");
    entity.OwnsOne(o => o.Details,
        pd =>
        {
            pd.Property(p =>
                p.Description).HasColumnName(nameof(ProductDetails.Description));
            pd.Property(p =>
                p.ModelName).HasColumnName(nameof(ProductDetails.ModelName));
            pd.Property(p =>
                p.ModelNumber).HasColumnName(nameof(ProductDetails.ModelNumber));
            pd.Property(p =>
                p.ProductImage).HasColumnName(nameof(ProductDetails.ProductImage));
            pd.Property(p =>
                p.ProductImageLarge)
                .HasColumnName(nameof(ProductDetails.ProductImageLarge));
            pd.Property(p =>
                p.ProductImageThumb)
                .HasColumnName(nameof(ProductDetails.ProductImageThumb));
        });
});
```

**清单 3-11** 在 Fluent API 中配置 Product 类

# 添加购物车记录模型类

`ShoppingCartRecord` 实体也将导航属性与基础属性分离开来。

## ShoppingCartRecordBase 类

在 `Entities\Base` 目录下添加一个名为 `ShoppingCartRecordBase.cs` 的新类文件。向该类添加以下 using 语句：

```csharp
using System.ComponentModel.DataAnnotations;
```

将类改为 `public`，继承自 `EntityBase`，并向该类添加以下属性和特性，如清单 3-12 所示。

```csharp
public class ShoppingCartRecordBase : EntityBase
{
    [DataType(DataType.Date), Display(Name = "创建日期")]
    public DateTime? DateCreated { get; set; }
    [Required]
    public int CustomerId { get; set; }
    [Required]
    public int Quantity { get; set; }
    [Required]
    public int ProductId { get; set; }
    [DataType(DataType.Currency), Display(Name = "行总计")]
    public decimal LineItemTotal { get; set; }
}
```

**清单 3-12** `ShoppingCartRecordBase` 类

## ShoppingCartRecord 类

在 `Entities` 目录下添加一个名为 `ShoppingCartRecord.cs` 的新类文件。向该类添加以下 using 语句：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
using Newtonsoft.Json;
```

将类设为 `public`，继承自 `ShoppingCartRecordBase`，并添加适当的 `Table` 特性。导航属性将在本章后面添加。

```csharp
[Table("ShoppingCartRecords", Schema = "Store")]
public class ShoppingCartRecord : ShoppingCartRecordBase
{
}
```

### 添加导航属性

`ShoppingCartRecords` 表位于与 `Customers` 和 `Products` 表的一对多关系的多端。向该类添加以下 using 语句：

```csharp
[JsonIgnore]
[ForeignKey(nameof(CustomerId))]
public Customer CustomerNavigation { get; set; }
[JsonIgnore]
[ForeignKey(nameof(ProductId))]
public Product ProductNavigation { get; set; }
```

完整的 `ShoppingCartRecord` 类如清单 3-13 所示。

```csharp
[Table("ShoppingCartRecords", Schema = "Store")]
public class ShoppingCartRecord : ShoppingCartRecordBase
{
    [JsonIgnore]
    [ForeignKey(nameof(CustomerId))]
    public Customer CustomerNavigation { get; set; }
    [JsonIgnore]
    [ForeignKey(nameof(ProductId))]
    public Product ProductNavigation { get; set; }
}
```

**清单 3-13** `ShoppingCartRecord` 类

# 代码清单参考

```csharp
[Table("Products", Schema = "Store")]
public class Product : EntityBase
{
    public ProductDetails Details { get; set; } = new ProductDetails();
    public bool IsFeatured { get; set; }
    [DataType(DataType.Currency)]
    public decimal UnitCost { get; set; }
    [DataType(DataType.Currency)]
    public decimal CurrentPrice { get; set; }
    public int UnitsInStock { get; set; }
    [Required]
    public int CategoryId { get; set; }
    [JsonIgnore]
    [ForeignKey(nameof(CategoryId))]
    public Category CategoryNavigation { get; set; }
    [InverseProperty(nameof(ShoppingCartRecord.ProductNavigation))]
    public List<ShoppingCartRecord> ShoppingCartRecords { get; set; }
        = new List<ShoppingCartRecord>();
    [InverseProperty(nameof(OrderDetail.ProductNavigation))]
    public List<OrderDetail> OrderDetails { get; set; }
        = new List<OrderDetail>();
    [NotMapped]
    public string CategoryName => CategoryNavigation?.CategoryName;
}
```

**代码清单 3-10** `Product` 类

### 将 `ShoppingCartRecord` 实体添加到 `StoreContext`

在 `SpyStoreContext` 类的构造函数之后、`OnModelCreating` 方法之前添加以下代码：

```csharp
public DbSet ShoppingCartRecords { get; set; }
```

### 配置数据类型、索引和默认值

`DateCreated` 列需要映射到 SQL Server 的 `datetime` 数据类型，并使用 SQL Server 的 `getdate` 函数设置默认值。`Quantity` 列的默认值应设为 1。将以下代码添加到 `OnModelCreating` 方法中：

```csharp
modelBuilder.Entity(entity =>
{
    entity.Property(e => e.DateCreated)
        .HasColumnType("datetime").HasDefaultValueSql("getdate()");
    entity.Property(e => e.Quantity).HasDefaultValue(1);
});
```

#### 注意

当将默认值设置为常量（例如 1）时，使用 `HasDefaultValue`。当将默认值设置为服务器特定项（如 `getdate` 函数）时，请使用 `HasDefaultValueSql` 函数。

`ShoppingCartRecord` 需要为 `ProductId` 和 `CustomerId` 列设置唯一索引。以下 Fluent API 代码创建了多列索引，为其命名，并将其设置为唯一：

```csharp
entity.HasIndex(
    e => new { ShoppingCartRecordId = e.Id, e.ProductId, e.CustomerId })
    .HasName("IX_ShoppingCart").IsUnique();
```

完整代码如清单 3-14 所示。

```csharp
modelBuilder.Entity(entity =>
{
    entity.HasIndex(
        e => new {ShoppingCartRecordId = e.Id, e.ProductId, e.CustomerId})
        .HasName("IX_ShoppingCart").IsUnique();
    entity.Property(e => e.DateCreated)
        .HasColumnType("datetime").HasDefaultValueSql("getdate()");
    entity.Property(e => e.Quantity).HasDefaultValue(1);
});
```
*清单 3-14 配置 ShoppingCartRecord 类*

### 添加模型级查询过滤器

`ShoppingCartRecords` 还将使用全局查询过滤器，将默认结果限制为当前客户。要将过滤器添加到 `ShoppingCartRecords` 实体，请将以下代码添加到 `OnModelCreating` 方法中：

```csharp
modelBuilder.Entity()
    .HasQueryFilter(x => x.CustomerId == CustomerId);
```

### 更新后的 `StoreContext` 类

除了向 `StoreContext` 类添加 `DbSet<T>` 属性外，还使用了 Fluent API 来优化对象图中的实体，并添加了全局查询过滤器。清单 3-15 展示了更新后的 `StoreContext` 类。

```csharp
public class StoreContext : DbContext
{
    public StoreContext(DbContextOptions options)
        : base(options) { }

    public DbSet Categories { get; set; }
    public DbSet Customers { get; set; }
    public DbSet Orders { get; set; }
    public DbSet OrderDetails { get; set; }
    public DbSet Products { get; set; }
    public DbSet ShoppingCartRecords { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity(entity =>
        {
            Entity.HasIndex(e => e.EmailAddress)
                .HasName("IX_Customers").IsUnique();
        });

        modelBuilder.Entity(entity =>
        {
            entity.Property(e => e.OrderDate)
                .HasColumnType("datetime")
                .HasDefaultValueSql("getdate()");
            entity.Property(e => e.ShipDate)
                .HasColumnType("datetime")
                .HasDefaultValueSql("getdate()");
        });

        modelBuilder.Entity(entity =>
        {
            entity.Property(e => e.UnitCost).HasColumnType("money");
        });

        modelBuilder.Entity(entity =>
        {
            entity.Property(e => e.UnitCost).HasColumnType("money");
            entity.Property(e => e.CurrentPrice).HasColumnType("money");
            entity.OwnsOne(o => o.Details,
                pd =>
                {
                    pd.Property(p => p.Description)
                        .HasColumnName(nameof(ProductDetails.Description));
                    pd.Property(p => p.ModelName)
                        .HasColumnName(nameof(ProductDetails.ModelName));
                    pd.Property(p => p.ModelNumber)
                        .HasColumnName(nameof(ProductDetails.ModelNumber));
                    pd.Property(p => p.ProductImage)
                        .HasColumnName(nameof(ProductDetails.ProductImage));
                    pd.Property(p => p.ProductImageLarge)
                        .HasColumnName(nameof(ProductDetails.ProductImageLarge));
                    pd.Property(p => p.ProductImageThumb)
                        .HasColumnName(nameof(ProductDetails.ProductImageThumb));
                });
        });

        modelBuilder.Entity(entity =>
        {
            Entity.HasIndex( e =>
                new {ShoppingCartRecordId = e.Id, e.ProductId, e.CustomerId})
                .HasName("IX_ShoppingCart").IsUnique();
            entity.Property(e => e.DateCreated)
                .HasColumnType("datetime").HasDefaultValueSql("getdate()");
            entity.Property(e => e.Quantity).HasDefaultValue(1);
        });
    }
}
```
*清单 3-15 StoreContext 类*

`StoreContext` 类将在下一章中更新，届时会将计算列添加到 `Order` 和 `OrderDetails` 实体中。

## 创建首次迁移

新迁移所需的名称参数将用作迁移的 C# 类名以及文件名的一部分。文件名的其余部分是创建迁移时的时间戳（YYYYMMDDHHMMSS）。完整名称（时间戳加迁移名称）的类名会放置在迁移类设计器的 `Migration` 属性中。EF Core 使用该时间戳按正确顺序运行迁移。

如果命令是在包含正确项目文件的目录中运行，并且该项目中只有一个上下文，则上下文、项目和启动项目选项可以留空。如果未指定输出目录，迁移将放置在项目根目录下名为 `Migrations` 的目录中。要指定迁移文件所在的目录，请使用 `-o` 参数。上下文使用 `-c` 参数指定，并附带上下文的完全限定名称。

#### 注意

虽然在大多数情况下是可选的，但通常建议在创建迁移时限定上下文和输出目录，以控制项目的结构。这可以防止以后添加其他 `DbContext` 类时出现问题。

# EF Core 迁移

EF Core 命令不会保存编辑过的文件或生成解决方案，因此您必须在运行任何 EF 命令之前保存所有文件并生成解决方案。要为 `StoreContext` 创建初始迁移，请在 `SpyStore.Dal` 项目目录的命令提示符下输入以下命令（全部在一行内）：

```
dotnet ef migrations add Initial -o EfStructures\Migrations -c SpyStore.Dal.EfStructures.StoreContext
```

执行此命令会在 `SpyStore.Dal` 项目中创建 `EfStructures\Migrations` 文件夹（如果尚不存在），创建一个名为 `Initial` 的新迁移，并向该目录添加三个文件：

```
20190202034052_Initial.cs（您的时间戳值会不同）
20190202034052_Initial.Designer.cs（您的时间戳值会不同）
StoreContextModelSnapshot.cs
```

## 注意

在 VS2017/2019 中，这三个文件会显示为两个文件，因为 Visual Studio 解决方案资源管理器会将迁移文件和迁移设计器折叠在一起。

`20190202034052_Initial.cs` 文件包含两个方法：`Up` 和 `Down`。`Up` 方法将更改应用到数据库，而 `Down` 方法则回滚更改。清单 3-16 展示了 `Up` 方法的一部分。传递给 `Up` 和 `Down` 方法的 `MigrationBuilder` 实例提供了直接与数据库交互的 API，以及执行原始 SQL 语句的选项。

```
public partial class Initial : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.EnsureSchema(name: "Store");
        migrationBuilder.CreateTable(
            name: "Categories",
            schema: "Store",
            columns: table => new
            {
                Id = table.Column(nullable: false)
                    .Annotation("SqlServer:ValueGenerationStrategy", SqlServerValueGenerationStrategy.IdentityColumn),
                TimeStamp = table.Column(rowVersion: true, nullable: true),
                CategoryName = table.Column(maxLength: 50, nullable: true)
            },
            constraints:table=>{table.PrimaryKey("PK_Categories", x => x.Id);}
        );
        //为简洁起见，省略部分内容
        migrationBuilder.CreateIndex(
            name: "IX_Customers",
            schema: "Store",
            table: "Customers",
            column: "EmailAddress",
            unique: true);
        //为简洁起见，省略部分内容
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "OrderDetails", schema: "Store");
        //为简洁起见，省略部分内容
    }
}
清单 3-16
初始迁移类示例
```

`EnsureSchema` 方法会检查架构是否存在，如果不存在则创建它。请注意，`Down` 方法不会删除架构，因为 EF Core 不会检查它是否不再使用。如果您需要完全清理数据库，可以编辑 `Down` 方法来删除架构。

`20190202340052_Initial.Designer.cs` 类是数据库的累积形状，包括此迁移和所有之前的迁移。`StoreContextModelSnapshot.cs` 类是基于所有迁移的数据库当前形状。

## 移除迁移

只能移除最新的迁移，并且仅当它尚未应用到数据库时。如果已应用，则需要通过应用更早的迁移来回滚数据库，或将数据库重置为空。要移除迁移，请输入以下命令：

```
dotnet ef migrations remove -c SpyStore.Dal.EfStructures.StoreContext
```

## 应用迁移

创建迁移后，需要将其应用到数据库。迁移可以通过 `dotnet ef database update` 命令手动应用，也可以将项目配置为自动应用迁移。应用迁移时，系统会检查数据库是否存在，若不存在则创建它。接着，迁移系统会按正确顺序应用所有之前未应用的迁移，直至并包括指定的迁移。如果指定迁移之后存在已应用的迁移，则会按相反顺序回滚这些迁移。最后，用于跟踪已应用迁移的 `__EFMigrationsHistory` 表会相应更新。

如果不指定迁移名称，则会应用所有迁移。如果指定名称为 0（零），则会回滚所有迁移。

要应用刚刚创建的 `Initial` 迁移，请在命令提示符中输入以下命令：

```
dotnet ef database update Initial -c SpyStore.Dal.EfStructures.StoreContext
```

应用该命令时，你会在命令窗口中看到连接字符串输出（由于在 `StoreCotextFactory` 中添加了 `Console.Writeline` 调用），如果一切顺利，还会显示一条消息：

```
Done. To undo this action, use 'ef migrations remove'
```

考虑到此前投入的所有工作，这个结果多少有些虎头蛇尾！

## 查看数据库

要查看创建的数据库，请使用 SQL Server Management Studio、Visual Studio 2017/2019 中的服务器资源管理器，或你选择的 SQL Server 工具。你会看到根据实体建模的六个表，以及 `__EFMigrationsHistory` 表。从历史记录表中选择所有数据，将显示所有已应用的迁移。

## 创建迁移 SQL 脚本

部署到生产环境时，通常需要在应用数据库更改之前对其进行审查。幸运的是，EF Core 迁移系统可以为这些更改创建 SQL 脚本，而不是直接应用它们。

要为目标迁移中包含的更改编写脚本，请使用 `dotnet ef migrations script` 命令。该命令有两个可选参数：`from` 和 `to`。如果提供了这两个参数，它们会将创建的脚本范围限定为这些迁移（包括这两个迁移）及其之间的所有迁移。如果未提供，`from` 参数默认为 0（零），即空数据库；`to` 参数默认为该上下文的最后一个迁移。除了这些参数，还可以指定上下文和输出文件。

要为 `Initial` 迁移创建 SQL 脚本，请输入以下命令：

```
dotnet ef migrations script 0 Initial -o migration.sql -c SpyStore.Dal.EfStructures.StoreContext
```

创建的 SQL 脚本会应用迁移中包含的更改，并更新 `__EFMigrationHistory` 表。

### 注意

但是，如果数据库不存在，创建的脚本不会创建数据库。

## 使用迁移添加 SQL Server 对象

初始迁移根据实体和 `StoreContext` 确定了需要对数据库进行的更改。迁移也可用于创建 SQL Server 对象（如视图、存储过程和函数）并将其部署到数据库。使用迁移添加这些对象的优势在于，可以将它们与所有 EF Core 生成的对象一起部署，从而简化开发工作流程。

即使自上次迁移以来模型未发生更改，`add` 命令也会创建一个包含空 `Up` 和 `Down` 方法的迁移。空迁移正是用于通过 T-SQL 创建 SQL Server 对象的正确方式，因为将生成的代码与自定义代码混合使用，在需要删除并重新创建迁移时可能会导致问题。

该过程是：首先创建一个空迁移，然后向 `Up` 方法添加代码以创建 SQL Server 对象，并向 `Down` 方法添加代码以删除它们。最后，以与其他迁移相同的方式应用这些迁移。

## 所需的 SQL Server 对象

SpyStore 数据库需要多个服务器端对象。这些对象将通过手动创建的迁移来创建。

### 用户定义函数

`GetOrderTotal` 函数将用于计算某个订单 `Id` 的订单明细记录总和。该函数将用于在 Orders 表中创建一个计算列（该列将在后续迁移中创建）。

### 存储过程

#### 存储过程

`PurchaseItemsInCart` 存储过程用于将购物车中的商品转换为订单。这个过程非常简单，不使用支付处理器；它只是简单地创建一条 `Orders` 记录，并将每条 `ShoppingCartRecord` 添加到 `OrderDetails` 表中。

#### 视图

数据库需要两个视图。第一个是 `CreateOrderDetailWithProductInfoView`，第二个是 `CreateCartRecordWithProductInfoView`。这两个视图将在下一章中由 `DbQuery<T>` 属性使用。

### 添加新的空白迁移

在 SpyStore.Dal 项目目录的命令窗口中输入以下内容：

```
dotnet ef migrations add TSQL -c SpyStore.Dal.EfStructures.StoreContext
```

#### 注意

创建第一个迁移后，所有后续迁移都将放置在与之前迁移相同的目录中，因此不需要 `-o` 选项。

在生成的迁移文件 `20190203031622_TSQL.cs`（你的时间戳会不同）中，添加以下 using 语句：

```
using SpyStore.Dal.EfStructures.MigrationHelpers;
```

#### 注意

为 T-SQL 创建空白迁移时，我倾向于在迁移名称中添加 TSQL，以便其他开发人员知道该迁移是手动创建的。

### 创建迁移辅助类

与其直接将代码添加到 `Up` 和 `Down` 方法中，不如将它们放在辅助类中，这样可以在需要删除并重新创建迁移时防止工作丢失。在 SpyStore.Dal 项目的 `EfStructures` 文件夹下，创建一个名为 `MigrationHelpers` 的新目录。在此目录中，添加三个类：`FunctionsHelper.cs`、`SprocsHelper.cs` 和 `ViewsHelper.cs`。将每个类更改为 `public` 和 `static`，并向每个文件添加以下命名空间：

```
using Microsoft.EntityFrameworkCore.Migrations;
```

这些类将包含由 `TSQL` 迁移的 `Up` 和 `Down` 方法调用的代码。每个类都将使用 `MigrationBuilder` 类的实例来操作数据库，通过执行 SQL 语句提供创建或回滚对象的方法。

#### FunctionsHelper 类

向 `FunctionsHelper.cs` 类添加两个公共静态方法：`CreateOrderTotalFunction` 和 `DropOrderTotalFunction`。这两个函数都接受一个 `MigrationBuilder` 实例。更新后的类如下所示：

```
public static class FunctionsHelper
{
public static void CreateOrderTotalFunction(
MigrationBuilder migrationBuilder)
{
}
public static void DropOrderTotalFunction(
MigrationBuilder builder)
{
}
}
```

更新 `CreateOrderTotalFunction` 以通过执行相应的 SQL 来创建 `GetOrderTotal` 函数，而 `DropOrderTotalFunction` 则执行 SQL 来删除该函数。清单 3-17 显示了 `FunctionsHelper` 类的完整代码。

```
public static class FunctionsHelper
{
public static void CreateOrderTotalFunction(
MigrationBuilder migrationBuilder)
{
string sql = @"
CREATE FUNCTION Store.GetOrderTotal ( @OrderId INT )
RETURNS MONEY WITH SCHEMABINDING
BEGIN
DECLARE @Result MONEY;
SELECT @Result = SUM([Quantity]*[UnitCost]) FROM Store.OrderDetails
WHERE OrderId = @OrderId;
RETURN coalesce(@Result,0)
END";
migrationBuilder.Sql(sql);
}
public static void DropOrderTotalFunction(MigrationBuilder builder)
{
builder.Sql("drop function [Store].[GetOrderTotal]");
}
}
清单 3-17
FunctionsHelper 类
```

#### SprocsHelper 类

向 `SprocsHelper.cs` 类中添加两个公共静态方法：`CreatePurchaseSproc` 和 `DropPurchaseSproc`。`CreatePurchaseSproc` 方法将存储过程添加到数据库中，而 `DropPurchaseSproc` 方法则删除该存储过程：

```
public static class SprocsHelper
{
public static void CreatePurchaseSproc(MigrationBuilder migrationBuilder)
{
}
public static void DropPurchaseSproc(MigrationBuilder migrationBuilder)
{
}
}
```

完整代码如清单 3-18 所示。

```
public static class SprocsHelper
{
public static void CreatePurchaseSproc(MigrationBuilder migrationBuilder)
{
var sql = @"
CREATE PROCEDURE [Store].[PurchaseItemsInCart]
(@customerId INT = 0,   @orderId INT OUTPUT) AS
BEGIN
SET NOCOUNT ON;
INSERT INTO Store.Orders (CustomerId, OrderDate, ShipDate)
VALUES(@customerId, GETDATE(), GETDATE());
SET @orderId = SCOPE_IDENTITY();
DECLARE @TranName VARCHAR(20);SELECT @TranName = 'CommitOrder';
BEGIN TRANSACTION @TranName;
BEGIN TRY
INSERT INTO Store.OrderDetails (
OrderId, ProductId, Quantity, UnitCost)
SELECT @orderId, scr.ProductId, scr.Quantity, p.CurrentPrice
FROM Store.ShoppingCartRecords scr
INNER JOIN Store.Products p ON p.Id = scr.ProductId
WHERE scr.CustomerId = @customerId;
DELETE FROM Store.ShoppingCartRecords
WHERE CustomerId = @customerId;
COMMIT TRANSACTION @TranName;
END TRY
BEGIN CATCH
ROLLBACK TRANSACTION @TranName;
SET @OrderId = -1;
END CATCH;
END;";
migrationBuilder.Sql(sql);
}
public static void DropPurchaseSproc(MigrationBuilder migrationBuilder)
{
migrationBuilder.Sql("DROP PROCEDURE [Store].[PurchaseItemsInCart]");
}
}
清单 3-18
SprocsHelper 类
```

#### ViewsHelper 类

向 `ViewsHelper.cs` 类中添加四个公共静态方法：`CreateOrderTotalFunction` 和 `DropOrderTotalFunction`。这两个函数都接收一个 `MigrationBuilder` 类的实例。更新后的类如下所示：

## 添加计算列

现在，大部分实体和用户定义函数已经完成并部署，可以进行最后两项更改。`OrderDetail` 和 `Order` 实体各自获得一个计算列。

### 更新 OrderDetail 类

`OrderDetail` 实体的 `LineItemTotal` 字段是一个服务器端计算列，它将 `UnitCost` 乘以 `Quantity`。

#### 实体更改

打开 `SpyStore.Models` 项目中 `Entities\Base` 文件夹下的 `OrderDetailBase.cs` 类。`DatabaseGeneratedOption.Computed` 属性特性指示 EF Core 从数据库填充该字段，并且永远不要为该列传递任何更新。将以下代码添加到该类中：

```csharp
[DataType(DataType.Currency), Display(Name = "Total")]
[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
public decimal LineItemTotal { get; set; }
```

> **注意**
>
> `DatabaseGenerated` 特性会被下一节中的 Fluent API 代码覆盖。我仍然在属性上使用该特性，以便其他开发人员知道它是一个计算列。

#### Fluent API 配置

计算列的定义必须在 Fluent API 中完成。`ModelBuilder` 上的 `HasComputedPropertySql` 方法用于设置计算列。打开 `SpyStore.Dal` 项目中 `EfStructures` 文件夹下的 `StoreContext.cs` 类，并导航到 `OnModelCreating` 方法。

找到配置 OrderDetail 实体的代码，并使用以下代码更新该方法（更改部分以粗体显示）：

```csharp
// ... 此处省略其他实体配置
modelBuilder.Entity<OrderDetail>(
builder =>
{
// ... 其他配置
builder.Property(x => x.LineItemTotal)
.HasComputedColumnSql(" Quantity * UnitCost", stored: true);
});
```

接下来，添加创建和删除视图的代码。完成的代码如清单 3-19 所示。

```csharp
public static class ViewsHelper
{
    public static void CreateOrderDetailWithProductInfoView(
        MigrationBuilder builder)
    {
        builder.Sql(@"
            CREATE VIEW [Store].[OrderDetailWithProductInfo] AS
            SELECT od.Id, od.TimeStamp, od.OrderId, od.ProductId,
                   od.Quantity, od.UnitCost,
                   od.Quantity * od.UnitCost AS LineItemTotal,
                   p.ModelName, p.Description, p.ModelNumber, p.ProductImage,
                   p.ProductImageLarge, p.ProductImageThumb, p.CategoryId,
                   p.UnitsInStock, p.CurrentPrice, c.CategoryName
            FROM Store.OrderDetails od
            INNER JOIN Store.Orders o ON o.Id = od.OrderId
            INNER JOIN Store.Products AS p ON od.ProductId = p.Id
            INNER JOIN Store.Categories AS c ON p.CategoryId = c.id");
    }

    public static void CreateCartRecordWithProductInfoView(
        MigrationBuilder builder)
    {
        builder.Sql(@"
            CREATE VIEW [Store].[CartRecordWithProductInfo] AS
            SELECT scr.Id, scr.TimeStamp, scr.DateCreated, scr.CustomerId,
                   scr.Quantity, scr.LineItemTotal, scr.ProductId, p.ModelName,
                   p.Description, p.ModelNumber, p.ProductImage,
                   p.ProductImageLarge, p.ProductImageThumb, p.CategoryId,
                   p.UnitsInStock, p.CurrentPrice, c.CategoryName
            FROM Store.ShoppingCartRecords scr
            INNER JOIN Store.Products p ON p.Id = scr.ProductId
            INNER JOIN Store.Categories c ON c.Id = p.CategoryId");
    }

    public static void DropOrderDetailWithProductInfoView(
        MigrationBuilder builder)
    {
        builder.Sql("drop view [Store].[OrderDetailWithProductInfo]");
    }

    public static void DropCartRecordWithProductInfoView(
        MigrationBuilder builder)
    {
        builder.Sql("drop view [Store].[CartRecordWithProductInfo]");
    }
}
```

**清单 3-19 `ViewsHelper` 类**

### 实现 TSQL 迁移的 Up 和 Down 方法

在 `Up` 方法中，调用辅助类中的方法来创建视图、存储过程和函数。使用这些辅助类来创建所有 SQL Server 对象。在 `Down` 方法中，使用这些辅助类来移除所有 SQL Server 对象。完整代码如清单 3-20 所示。

```csharp
public partial class TSQL : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        ViewsHelper.CreateOrderDetailWithProductInfoView(migrationBuilder);
        ViewsHelper.CreateCartRecordWithProductInfoView(migrationBuilder);
        FunctionsHelper.CreateOrderTotalFunction(migrationBuilder);
        SprocsHelper.CreatePurchaseSproc(migrationBuilder);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        ViewsHelper.DropOrderDetailWithProductInfoView(migrationBuilder);
        ViewsHelper.DropCartRecordWithProductInfoView(migrationBuilder);
        FunctionsHelper.DropOrderTotalFunction(migrationBuilder);
        SprocsHelper.DropPurchaseSproc(migrationBuilder);
    }
}
```

**清单 3-20 `TSQL` 迁移类**

此过程将编写用于创建 SQL Server 对象的 C# 代码的工作与物理迁移文件分离开来。如果出于任何原因（例如重置所有迁移并重新开始）需要从项目中移除迁移，那么大部分工作将安全地保留在辅助类中。

### 应用迁移

最后一步是执行迁移。在包管理器控制台（或命令行）的命令提示符下输入以下内容：

```bash
dotnet ef database update TSQL -c SpyStore.Dal.EfStructures.StoreContext
```

> **注意**
>
> 在运行更新命令之前，请确保保存更新后的迁移文件。

```
modelBuilder.Entity(entity =>
{
entity.Property(e => e.UnitCost).HasColumnType("money");
entity.Property(e => e.LineItemTotal).HasColumnType("money")
.HasComputedColumnSql("[Quantity]*[UnitCost]");
});
```

新代码将 SQL Server 数据类型设置为 `money`，并定义了列的计算方式。

### 注意

一旦将列添加到表中，如果不删除并重新添加该列，就无法将其更改为计算列。这就是本章前面没有添加该列的原因。

### 更新订单类

`Order` 类上的 `OrderTotal` 属性将使用 `Store.GetOrderTotal` SQL Server 函数来计算与每个订单记录相关的所有 `OrderDetail` 记录的总成本。

#### 实体变更

在 `SpyStore.Models` 项目的 `Entities\Base` 文件夹中打开 `OrderBase.cs` 类，并添加以下属性定义：

```csharp
[Display(Name = "总计")]
[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
public decimal OrderTotal { get; set; }
```

#### Fluent API 配置

在 `SpyStore.Dal` 项目的 `EfStructures` 文件夹中打开 `StoreContext.cs` 类，并导航到 `OnModelCreating` 方法。

找到配置 `Order` 实体的代码，并使用以下代码更新该方法（粗体部分为变更内容）：

```csharp
modelBuilder.Entity(entity =>
{
    entity.Property(e => e.OrderDate)
        .HasColumnType("datetime").HasDefaultValueSql("getdate()");
    entity.Property(e => e.ShipDate)
        .HasColumnType("datetime").HasDefaultValueSql("getdate()");
    entity.Property(e => e.OrderTotal).HasColumnType("money")
        .HasComputedColumnSql("Store.GetOrderTotal([Id])");
});
```

### 更新数据库

在 `SpyStore.Dal` 目录中打开命令提示符，并创建一个新的迁移。使用以下命令：

```
dotnet ef migrations add Final -c SpyStore.Dal.EfStructures.StoreContext
```

更新数据库：

```
dotnet ef database update Final -c SpyStore.Dal.EfStructures.StoreContext
```

至此，`SpyStore` 数据库的创建完成。

### 将 SQL Server 函数映射到 C#

SQL Server 标量函数可以映射到 C# 函数，从而允许在 LINQ 查询中使用它们并保持服务器端执行。要将 `Store.GetOrderTotal` 函数映射到 C#，请在 `SpyStore.Dal` 项目中打开 `StoreContext` 类。在类的顶部附近添加以下代码：

```csharp
[DbFunction("GetOrderTotal", Schema = "Store")]
public static int GetOrderTotal(int orderId)
{
    // 此处的代码无关紧要
    throw new Exception();
}
```

C# 方法中的实际代码无关紧要，因为它永远不会被执行。该方法仅用于映射到 SQL Server 函数。

#### 注意

也可以使用 Fluent API 来映射函数。

### 视图模型

*视图模型*在单个实体（或实体集合）无法为特定需求提供足够数据，而多个实体（或实体集合）又提供过多数据时非常有用。它们通常通过将两个或多个现有实体的部分组合到一个类中，用于用户界面，因此得名“视图”模型。

`SpyStore` 应用使用了四个视图模型。首先，在 `SpyStore.Models` 项目中创建一个名为 `ViewModels` 的新文件夹。

### 包含产品信息的购物车记录视图模型

`CartRecordWithProductInfo` 视图模型继承并扩展了 `ShoppingCartRecordBase` 实体。提醒一下，`ShoppingCartRecordBase` 实体包含数据库中为购物车记录存储的所有数据，而 `ShoppingCartRecord` 实体继承自 `ShoppingCartRecordBase` 并包含导航属性。

除了购物车记录数据外，该视图模型还包含 `Product` 和 `Category` 信息。它通过 `CartRecordWithProductInfo` 视图进行填充。

#### 创建视图模型

在 `SpyStore.Models` 项目的 `ViewModels` 目录中添加一个名为 `CartRecordWithProductInfo.cs` 的新类。将以下命名空间添加到该类中：

```csharp
using SpyStore.Models.Entities.Base;
using System.ComponentModel.DataAnnotations;
```

接下来，将类设为 `public` 并继承 `ShoppingCartRecordBase`。`ShoppingCartRecordBase` 实体继承自 `EntityBase`，其中包含一个设置为`主键`的 `Id` 字段。分配给 `DbQuery<T>` 集合类型的实体不能有主键，因此必须使用一个新的 `Id` 属性来隐藏基类的 `Id` 字段。更新后的类如下所示：

```csharp
public class CartRecordWithProductInfo : ShoppingCartRecordBase
{
    public new int Id {get;set;}
}
```

最后一步是添加产品表中的字段。更新代码以匹配清单 3-21。

```csharp
public class CartRecordWithProductInfo : ShoppingCartRecordBase
{
    public new int Id { get; set; }
    // 目前不支持
    //public ProductDetails Details { get; set; }
    public string Description { get; set; }
    [Display(Name="型号")]
    public string ModelNumber { get; set; }
    [Display(Name = "名称")]
    public string ModelName { get; set; }
    public string ProductImage { get; set; }
    public string ProductImageLarge { get; set; }
    public string ProductImageThumb { get; set; }
    [Display(Name = "库存")]
    public int UnitsInStock { get; set; }
    [Display(Name = "价格"),DataType(DataType.Currency)]
    public decimal CurrentPrice { get; set; }
    public int CategoryId { get; set; }
    [Display(Name = "类别")]
    public string CategoryName { get; set; }
}
```

清单 3-21
包含产品信息的购物车记录视图模型

#### 注意

在 EF Core 的 2.1 和 2.2 版本中，`DbQuery<T>` 集合类型无法使用`自有实体`。这阻止了像我们对 `Product` 实体那样，使用 `ProductDetails` 类来替代所有属性。为查询类型添加支持已在 EF Core 的待办事项列表中，但未说明何时会添加。

#### 更新 StoreContext

在上一章中，实体通过 `StoreContext` 中的 `DbSet<T>` 集合类型映射到数据库表。通过视图填充的实体作为 `DbQuery<T>` 集合类型添加到派生的 `DbContext` 中。然后需要将视图映射到 `DbQuery<T>` 属性。与实体不同，查询类型永远不会通过约定进行映射。

在 `SpyStore.Dal` 项目中打开 `StoreContext.cs` 类，并添加以下 `using` 语句：

```csharp
using SpyStore.Models.ViewModels;
```

将 `DbQuery<T>` 属性添加到该类中：

```csharp
public DbQuery CartRecordWithProductInfos
{ get; set; }
```

最后一步是在 `OnModelCreating` 方法中将视图模型映射到视图：

```csharp
modelBuilder.Query()
.ToView("CartRecordWithProductInfo", "Store");
```

### 包含客户信息的购物车视图模型

该视图模型是一个便利包装器，包含一个 `Customer` 记录和该客户的 `CartRecordWithProductInfo` 记录。在 `ViewModels` 目录中创建一个名为 `CartWithCustomerInfo.cs` 的新类。在类的顶部添加以下 using 语句：

```csharp
using SpyStore.Models.Entities;
using System.Collections.Generic;
```

将类设为 `public`，并添加一个 `Customer` 实体属性和一个 `IList<CartRecordWithProductInfo>` 属性。完成的类如清单 3-22 所示。

```csharp
public class CartWithCustomerInfo
{
    public Customer Customer { get; set; }
    public IList CartRecords { get; set; }
    = new List();
}
```

清单 3-22 包含客户信息的购物车视图模型

### 包含产品信息的订单详情视图模型

`OrderDetailWithProductInfo` 视图模型继承 `OrderDetailBase` 类，并使用 `Product` 和 `Category` 信息对其进行扩展。该视图模型通过 `OrderDetailWithProductInfo` 数据库视图进行填充。

#### 创建视图模型

在 `ViewModels` 文件夹中创建一个名为 `OrderDetailWithProductInfo.cs` 的新类。在类顶部添加以下 using 语句：

```csharp
using SpyStore.Models.Entities.Base;
using System.ComponentModel.DataAnnotations;
```

将类设为 `public` 并继承 `OrderDetailBase`。再次创建一个新的 `Id` 字段来隐藏基类的 Id 键字段：

```csharp
public class OrderDetailWithProductInfo : OrderDetailBase
{
    public new int Id { get; set; }
}
```

添加产品属性以完成该类，如清单 3-23 所示。

```csharp
public class OrderDetailWithProductInfo : OrderDetailBase
{
    public new int Id { get; set; }
    public string Description { get; set; }
    [Display(Name = "Model Number")]
    public string ModelNumber { get; set; }
    [Display(Name = "Name")]
    public string ModelName { get; set; }
    public string ProductImage { get; set; }
    public string ProductImageLarge { get; set; }
    public string ProductImageThumb { get; set; }
    [Display(Name = "In Stock")]
    public int UnitsInStock { get; set; }
    [Display(Name = "Price"), DataType(DataType.Currency)]
    public decimal CurrentPrice { get; set; }
    public int CategoryId { get; set; }
    [Display(Name = "Category")]
    public string CategoryName { get; set; }
}
```

清单 3-23 `OrderDetailWithProductInfo` 视图模型

#### 更新 `StoreContext`

打开 `SpyStore.Dal` 项目中的 `StoreContext.cs` 类，并向该类添加 `DbQuery<T>` 属性：

```csharp
public DbQuery<OrderDetailWithProductInfo> OrderDetailWithProductInfos
{ get; set; }
```

最后一步是在 `OnModelCreating` 方法中将视图模型映射到视图：

```csharp
modelBuilder.Query<OrderDetailWithProductInfo>()
.ToView("OrderDetailWithProductInfo", "Store");
```

### 包含订单详情和产品信息的订单视图模型

该视图模型继承自 `OrderBase`，并作为 `Customer` 记录和与 `Order` 相关的 `OrderDetailWithProductInfo` 视图模型记录列表的传输机制。

#### 创建视图模型

在 `ViewModels` 文件夹中创建一个名为 `OrderWithDetailsAndProductInfo.cs` 的新类。在类顶部添加以下 using 语句：

```csharp
using System.Collections.Generic;
using System.Linq;
using AutoMapper;
using SpyStore.Models.Entities;
using SpyStore.Models.Entities.Base;
```

将类设为 `public` 并继承自 `OrderBase`。添加一个 `Customer` 属性和一个 `IList<OrderDetailWithProductInfo>` 属性。更新后的代码如下所示：

```csharp
public class OrderWithDetailsAndProductInfo : OrderBase
{
    public Customer Customer { get; set; }
    public IList<OrderDetailWithProductInfo> OrderDetails { get; set; }
}
```

#### 创建视图模型实例

该视图模型将一个 `Order` 与一个 `Customer` 记录以及一个 `OrderDetailWithProductInfo` 视图模型列表组合在一起。这需要一些代码，通常将这些代码作为静态方法放在实体本身上。在编写静态 `Create` 方法之前，需要添加一个静态构造函数来配置 `Automapper`。

##### `Automapper` 配置

`Automapper` 是一个开源项目，用于基于另一个类实例创建类实例。这些类可以是相同类型，也可以是完全不同的类型。新类实例的属性值根据从源类到目标类的映射，从原始类实例的属性值中设置。默认情况下，映射基于反射，但可以根据应用程序需求进行自定义。

在类顶部添加以下静态属性来保存 `Automapper` 配置：

```csharp
private static readonly MapperConfiguration _mapperCfg;
```

创建一个 `static` 构造函数，并添加以下代码来创建 `Automapper` 配置：

```csharp
static OrderWithDetailsAndProductInfo()
{
    _mapperCfg = new MapperConfiguration(cfg =>
    {
        cfg.CreateMap<Order, OrderWithDetailsAndProductInfo>()
           .ForMember(record => record.OrderDetails, y => y.Ignore());
    });
}
```

该代码创建了一个包含一个映射的 `Automapper` 配置。映射通过 `CreateMap` 调用创建，它定义了 *from*（`Order`）和 *to*（`OrderWithDetailsAndProductInfo`）类型。设置好 `from` 和 `to` 类型后，可以添加额外的自定义设置。在此例中，映射不会将 `OrderDetails` 属性从源复制到目标。

##### `Create` 方法

创建一个名为 `Create` 的新静态方法，包含三个参数：`Order`、`Customer` 和 `IEnumerable<OrderDetailWithProductInfo>`。`Order` 参数与 `Automapper` 配置结合使用，以创建 `OrderWithDetailsAndProductInfo` 实体的新实例。然后，将 `Customer` 和订单详情分配给它们各自的属性，并将新的、完整的实例返回给调用方法。完整的方法如下所示：

```
public static OrderWithDetailsAndProductInfo Create(Order order,
Customer customer, IEnumerable<OrderDetailWithProductInfo> details)
{
var viewModel =
_mapperCfg.CreateMapper().Map<OrderWithDetailsAndProductInfo>(order);
viewModel.OrderDetails = details.ToList();
viewModel.Customer = customer;
return viewModel;
}
```

### 完成的类

完整的类如清单 3-24 所示。

```
public class OrderWithDetailsAndProductInfo : OrderBase
{
private static readonly MapperConfiguration _mapperCfg;
static OrderWithDetailsAndProductInfo()
{
_mapperCfg = new MapperConfiguration(cfg =>
{
cfg.CreateMap<Order, OrderWithDetailsAndProductInfo>()
.ForMember(record => record.OrderDetails, y => y.Ignore());
});
}
public static OrderWithDetailsAndProductInfo Create(Order order,
Customer customer, IEnumerable<OrderDetailWithProductInfo> details)
{
var viewModel =
_mapperCfg.CreateMapper().Map<OrderWithDetailsAndProductInfo>(order);
viewModel.OrderDetails = details.ToList();
viewModel.Customer = customer;
return viewModel;
}
public Customer Customer { get; set; }
public IList<OrderDetailWithProductInfo> OrderDetails { get; set; }
}
清单 3-24
OrderWithDetailsAndProductInfo 视图模型
```

## 总结

在本章中，你创建了 `StoreContext` 类，该类派生自 `DbContext` 基类。你还创建了 `StoreContextFactory`，它实现了 `IDesignTimeDbContextFactory<StoreContext>` 接口。

接下来，你为 `SpyStore` 数据库创建了所有实体类。创建实体后，你添加了实体之间的导航属性，并使用数据注解和 Fluent API 的组合对它们进行了配置。

实体和 `StoreContext` 类完成后，你创建了一个迁移以将更改应用到数据库。创建迁移后，你创建了数据库并添加了由实体表示的表。

接着，使用 EF Core 迁移系统和自定义 T-SQL 创建了 SQL Server 用户定义函数、视图和存储过程。添加了两个计算列，并将该函数映射到 C# 以便在 LINQ 调用中使用。

本章的最后部分构建了视图模型，完成了数据访问层的对象图。

下一章将完成 SpyStore 应用程序的数据访问层。