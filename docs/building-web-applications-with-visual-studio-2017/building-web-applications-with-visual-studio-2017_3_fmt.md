# 2. 使用 Entity Framework Core 构建数据访问层

前一章介绍了 Entity Framework Core 和 Visual Studio 2017，并为 `Categories` 表构建了一个端到端的数据访问层。本章将完成数据访问层，并涵盖本书中使用的最后几个 EF 概念——导航属性、存储过程和用户定义函数。

## SpyStore 数据库

作为回顾，完整的 SpyStore 数据库如图 2-1 所示。

![A416920_1_En_2_Fig1_HTML.jpg](img/A416920_1_En_2_Fig1_HTML.jpg)

图 2-1. SpyStore 数据库

## 导航属性和外键

顾名思义，导航属性表示模型类之间的相互关系，并允许遍历对象模型。在数据库端，导航属性被转换为表之间的外键关系。最常见的导航属性表示一对多关系。在“一”的一方，类添加一个子类的 `List<T>`。在“多”的一方，类添加一个父类型的属性。例如，`Blogs` 表与 `Posts` 表存在一对多关系。这在 `Blog` 类中表示如下：

```csharp
public class Blog
{
    // 为简洁起见省略
    public int BlogId {get; set;}
    public List<Post> Posts {get; set;}
}
public class Post
{
    // 为简洁起见省略
    public int BlogId {get;set;}
    public Blog Blog {get; set;}
}
```

按照约定，EF 会在子类（`Post`）上查找名称与 `<NavigationPropertyName>Id` 匹配的属性（以及其他一些格式——请参见下面的注释）。EF 还会在父类（`Blog`）上查找与名称匹配的主键。如果一切匹配，子类上的属性就成为指向父类的外键。如果外键属性不是可空类型，则关系设置为在删除父类时删除子类（级联删除）。如果是可空类型（例如 `int?`），则删除父类时不会删除子类。由于 `List<Post>` 属性，EF 将 `Blog` 表设置为父表。

`注意`：有关构建关系（包括一对一和多对多）以及约定完整细节的更多信息，请参阅以下网址的帮助文档：[`https://docs.microsoft.com/en-us/ef/core/modeling/relationships`](https://docs.microsoft.com/en-us/ef/core/modeling/relationships)。

关系可以使用数据注解以及 EF 的 Fluent API 显式定义。`ForeignKey` 注解标识子类上作为指向父类的导航属性外键的属性。`InverseProperty` 注解标识子类上导航回父类的属性。在 `Blog` 和 `Post` 类中，这两个注解都不是必需的，因为 EF 约定已经定义了关系。使用它们的一个优点是名称可以是任意的——例如，`Post` 表中的外键可以命名为 `FooId`。在复杂情况下约定失效时，它们也成为必需的。

本书为了清晰起见，在每个表上显式使用这些属性，就像在 `EntityBase` 类上使用 `Key` 注解一样。使用注解重构 `Blog` 和 `Post` 表后如下所示（注意使用 `nameof` 函数以避免魔法字符串）：

```csharp
public class Blog
{
    // 为简洁起见省略
    public int BlogId {get; set;}
    [InverseProperty(nameof(Post.Blog))]
    public List<Post> Posts {get; set;}
}
public class Post
{
    // 为简洁起见省略
    public int BlogId {get;set;}
    [ForeignKey(nameof(BlogId))]
    public Blog Blog {get; set;}
}
```

## 处理显示名称

虽然 EF 不使用 `Display` 属性，但 ASP.NET Core MVC 在显示模板中使用它来为字段设置友好名称。例如，`CategoryName` 属性可以设置为具有友好名称“Category”。关于应在何处应用这些属性，存在几种不同观点。一种方法是将它们设置在基础模型本身上。这样做的优点是在整个系统中只需定义一次。反对者认为这混淆了数据层和用户界面层的关注点。支持者认为这集中了模型的所有信息。另一种选择是为 UI 创建视图模型并在那里应用属性。我留给读者自行决定项目的最佳方案。在此示例代码中，显示名称将在数据访问层中设置。

例如，要为 `CategoryName` 属性设置显示名称，请按如下方式更新属性：

```csharp
[Display(Name = "Category")]
public string CategoryName {get; set; }
```

## 将 EF 与存储过程和函数结合使用

客户购物车的购买流程涉及向 `Orders` 表添加新记录、将记录从 `ShoppingCartRecords` 表移动到 `OrderDetails` 表，并将所有这些操作包装到一个事务中，以确保所有更改要么全部成功，要么全部失败。

此外，`Orders` 表应包含一个计算列，用于汇总所有 `OrderDetail` 记录的总计。SQL Server 中的计算列可以基于用户定义的函数来实现此目的。遗憾的是，通过数据注释或 Fluent API 无法实现这一点。

像这样的集合操作并不是 EF 的最佳应用场景。可以编写代码来为订单流程创建插入和删除操作，也可以创建 LINQ 语句来汇总订单的总成本，但 EF 是为 CRUD 操作而设计和优化的。许多应用场景更适合使用存储过程和用户定义函数，而这里只是两个例子。

SQL Server Management Studio 是编写存储过程和用户定义函数的绝佳工具，但这些代码如何集成到现有的 .NET Core 项目中呢？需要执行手动工作流程，以便团队中的所有开发人员都能安装 T-SQL 代码。这可能会造成摩擦，并且应该是一个自动化过程，不仅是为了获取原始代码，也是为了获取任何更新。幸运的是，自定义 T-SQL 语句可以在迁移中执行，就像 EF 创建 DDL 一样。你将在本章后面添加存储过程和函数。

## 完成模型类

其余大部分表和字段都遵循上一章中 `Category` 类的相同模式，因此应该不会有任何意外，只是代码量相当大。遇到变化时会加以解释，但接下来的部分主要展示完成数据模型所需的所有代码。由于它们都通过导航属性进行交互，因此在输入所有类之前，项目将无法编译。

### 更新 Category 模型

之前的 `Category` 示例为了教学目的而过于简单。现在是时候将 `Product` 导航属性添加到类中了。将 `Category.cs` 类更新为以下代码：

```csharp
using System.Collections.Generic;
using SpyStore.Models.Entities.Base;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
namespace SpyStore.Models.Entities
{
    [Table("Categories", Schema = "Store")]
    public class Category : EntityBase
    {
        [DataType(DataType.Text), MaxLength(50)]
        public string CategoryName { get; set; }
        [InverseProperty(nameof(Product.Category))]
        public List<Product> Products { get; set; } = new List<Product>();
    }
}
```

### 添加 Product 模型

在 `SpyStore.Models` 项目的 `Entities` 文件夹中创建一个名为 `Product.cs` 的新类。将代码更新为以下内容：

# SpyStore.Models 实体模型

## Product 模型

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
namespace SpyStore.Models.Entities
{
[Table("Products", Schema = "Store")]
public class Product : EntityBase
{
[MaxLength(3800)]
public string Description { get; set; }
[MaxLength(50)]
public string ModelName { get; set; }
public bool IsFeatured { get; set; }
[MaxLength(50)]
public string ModelNumber { get; set; }
[MaxLength(150)]
public string ProductImage { get; set; }
[MaxLength(150)]
public string ProductImageLarge { get; set; }
[MaxLength(150)]
public string ProductImageThumb { get; set; }
[DataType(DataType.Currency)]
public decimal UnitCost { get; set; }
[DataType(DataType.Currency)]
public decimal CurrentPrice { get; set; }
public int UnitsInStock { get; set; }
[Required]
public int CategoryId { get; set; }
[ForeignKey(nameof(CategoryId))]
public Category Category { get; set; }
[InverseProperty(nameof(ShoppingCartRecord.Product))]
public List ShoppingCartRecords { get; set; }
= new List();
[InverseProperty(nameof(OrderDetail.Product))]
public List OrderDetails { get; set; } = new List();
}
}
```

## 添加购物车记录模型

在 `SpyStore.Models` 项目的 `Entities` 文件夹中创建一个名为 `ShoppingCartRecord.cs` 的新类。将代码更新为以下内容：

```csharp
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
namespace SpyStore.Models.Entities
{
[Table("ShoppingCartRecords", Schema = "Store")]
public class ShoppingCartRecord : EntityBase
{
[DataType(DataType.Date)]
public DateTime? DateCreated { get; set; }
public int CustomerId { get; set; }
[ForeignKey(nameof(CustomerId))]
public Customer Customer { get; set; }
public int Quantity { get; set; }
[NotMapped, DataType(DataType.Currency)]
public decimal LineItemTotal { get; set; }
public int ProductId { get; set; }
[ForeignKey(nameof(ProductId))]
public Product Product { get; set; }
}
}
```

## 添加 Order 模型

在 `SpyStore.Models` 项目的 `Entities` 文件夹中创建一个名为 `Order.cs` 的新类。将代码更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
namespace SpyStore.Models.Entities
{
[Table("Orders", Schema = "Store")]
public class Order : EntityBase
{
public int CustomerId { get; set; }
[DataType(DataType.Date)]
[Display(Name = "Date Ordered")]
public DateTime OrderDate { get; set; }
[DataType(DataType.Date)]
[Display(Name = "Date Shipped")]
public DateTime ShipDate { get; set; }
[ForeignKey("CustomerId")]
public Customer Customer { get; set; }
[InverseProperty("Order")]
public List OrderDetails { get; set; } = new List();
}
}
```

本章稍后将添加一个用于 `OrderTotal` 的额外计算字段。

## 添加 Order Detail 模型

在 `SpyStore.Models` 项目的 `Entities` 文件夹中创建一个名为 `OrderDetail.cs` 的新类。将代码更新为以下内容：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
namespace SpyStore.Models.Entities
{
[Table("OrderDetails", Schema = "Store")]
public class OrderDetail : EntityBase
{
[Required]
public int OrderId { get; set; }
[Required]
public int ProductId { get; set; }
[Required]
public int Quantity { get; set; }
[Required, DataType(DataType.Currency), Display(Name = "Unit Cost")]
public decimal UnitCost { get; set; }
[Display(Name = "Total")]
public decimal? LineItemTotal { get; set; }
[ForeignKey(nameof(OrderId))]
public Order Order { get; set; }
[ForeignKey(nameof(ProductId))]
public Product Product { get; set; }
}
}
```

`LineItemTotal` 字段将使用 `Fluent API`（本章稍后讨论）创建为计算字段。本可以添加 `DatabaseGenerated(DatabaseGeneratedOption.Computed)` 属性来向 EF 指示该字段由数据库计算，但 `Fluent API` 会处理此事。

## 添加客户模型

在 `SpyStore.Models` 项目的 `Entities` 文件夹中创建一个名为 `Customer.cs` 的新类。将代码更新为以下内容：

```
# 更新 StoreContext

在数据模型完成之前，还有两个步骤。首先是在 `StoreContext` 中将新的模型类添加为 `DbSet<T>` 属性。其次是使用 Fluent API 完成模型的设计。

## 为模型添加 DbSet<T> 属性

打开 `SpyStore.DAL` 项目中的 `StoreContext.cs`，为每个模型添加一个 `DbSet<T>`，如下所示（包括已有的 `Categories DbSet<Category>` 行）：

```csharp
public DbSet Categories { get; set; }
public DbSet Customers { get; set; }
public DbSet OrderDetails { get; set; }
public DbSet Orders { get; set; }
public DbSet Products { get; set; }
public DbSet ShoppingCartRecords { get; set; }
```

## 使用 Fluent API 完成模型

Fluent API 是塑造数据库的另一种机制。Fluent API 代码放在 `DbContext` 类中 `OnModelCreating()` 方法的重写中。首先，打开 `SpyStore.DAL` 项目中的 `StoreContext.cs`，并添加以下代码：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
}
```

在此方法中，`ModelBuilder` 参数暴露了 Fluent API，用于进一步定义模型和生成的数据库。

### 为客户表的电子邮件地址创建唯一索引

应用程序要求指定 `Customer` 表中的每个电子邮件地址都是唯一的。要在 `EmailAddress` 字段上创建唯一索引，请在 `OnModelCreating()` 方法中输入以下代码：

```csharp
modelBuilder.Entity(entity =>
{
    entity.HasIndex(e => e.EmailAddress).HasName("IX_Customers").IsUnique();
});
```

### 在订单表上设置默认值

在 `Order` 模型中，应用程序要求指定 `OrderDate` 和 `ShipDate` 字段的默认值均为当前日期。将以下代码添加到 `OnModelBuilding` 方法中：

```csharp
modelBuilder.Entity(entity =>
{
    entity.Property(e => e.OrderDate)
        .HasColumnType("datetime")
        .HasDefaultValueSql("getdate()");
    entity.Property(e => e.ShipDate)
        .HasColumnType("datetime")
        .HasDefaultValueSql("getdate()");
});
```

### 为订单详情创建计算列

`OrderDetail` 模型中的每条记录都有数量和单位成本，如前所述，`LineItemTotal` 字段需要由数据库通过将 `Quantity` 和 `UnitCost` 字段相乘来计算。`UnitCost` 和 `LineItemTotal` 字段都应设置为 SQL Server 的 `money` 类型。将以下代码添加到 `OnModelCreating` 方法中：

```csharp
modelBuilder.Entity(entity =>
{
    entity.Property(e => e.LineItemTotal)
        .HasColumnType("money")
        .HasComputedColumnSql("[Quantity]*[UnitCost]");
    entity.Property(e => e.UnitCost).HasColumnType("money");
});
```

### 为产品表指定 SQL Server Money 类型

对 `Product` 模型的唯一更改是将 `UnitCost` 和 `CurrentPrice` 字段设置为 SQL Server 的 money 类型。将以下代码添加到 `OnModelCreating` 方法中：

```csharp
modelBuilder.Entity(entity =>
{
    entity.Property(e => e.UnitCost).HasColumnType("money");
    entity.Property(e => e.CurrentPrice).HasColumnType("money");
});
```

### 更新购物车记录模型

为了满足应用程序要求，需要对 `ShoppingCartRecord` 模型进行三项更新。首先，基于记录的 `Id`、`CustomerId` 和 `ProductId` 属性创建一个唯一索引。这也演示了如何基于多个属性创建索引。接下来，将 `DateCreated` 值的默认值设置为当前日期，最后，将 `Quantity` 字段的默认值设置为 `1`。为此，将以下代码添加到 `OnModelCreating` 方法中：

```csharp
modelBuilder.Entity(entity =>
{
    entity.HasIndex(e => new {ShoppingCartRecordId = e.Id, e.ProductId, e.CustomerId })
        .HasName("IX_ShoppingCart")
        .IsUnique();
    entity.Property(e => e.DateCreated)
        .HasColumnType("datetime")
        .HasDefaultValueSql("getdate()");
    entity.Property(e => e.Quantity).HasDefaultValue(1);
});
```

# 更新数据库以匹配模型

下一步是将所有更改发布到数据库中。

## 创建迁移

要创建迁移，请打开包管理器控制台，将工作目录更改为 `SpyStore.DAL`，然后运行以下命令：

```
dotnet ef migrations add RemainingTables -o EF\Migrations -c SpyStore.DAL.EF.StoreContext
```

这会在 `SpyStore.DAL` 项目的 `EF\Migrations` 目录中添加另一个迁移类。就像本章前面创建的第一个迁移一样，`Up()` 方法包含更新数据库以匹配当前模型的代码。`Down()` 方法会将状态恢复到之前的迁移。

## 部署迁移

最后一步是执行迁移。在包管理器控制台的命令提示符下输入以下内容：
```

```
dotnet ef database update RemainingTables -c SpyStore.DAL.EF.StoreContext
```

这会将数据库更新为与模型匹配，并在`__EFMigrationHistory`表中添加一条新记录。

## 添加存储过程和用户定义函数

现在数据库基本完成，是时候通过创建新的迁移、手动更新代码并将更改部署到数据库来添加存储过程和用户定义函数（本章前面提到过）了。

### 添加新的迁移

即使模型没有任何更改，也可以随时创建迁移。如果没有任何更改，`Up`和`Down`方法将为空，但添加自定义T-SQL所需的所有基础结构都包含在迁移文件中。打开包管理器控制台（PMC），切换到`SpyStore.DAL`目录，然后创建一个新的迁移。使用以下命令执行此操作（如果PCM已在`SpyStore.DAL`目录中，请跳过第一个命令）：

```
cd .\SpyStore.DAL
dotnet ef migrations add TSQL -o EF\Migrations -c SpyStore.DAL.EF.StoreContext
```

### 实现 Up() 方法

在`Up()`方法中，使用`MigrationBuilder`对象的`Sql()`方法来执行构建存储过程所需的SQL。将以下代码添加到`Up()`方法中：

```
protected override void Up(MigrationBuilder migrationBuilder)
{
string sql = "CREATE FUNCTION Store.GetOrderTotal ( @OrderId INT ) " +
"RETURNS MONEY WITH SCHEMABINDING " +
"BEGIN " +
"DECLARE @Result MONEY; " +
"SELECT @Result = SUM([Quantity]*[UnitCost]) FROM Store.OrderDetails " +
" WHERE OrderId = @OrderId; RETURN @Result END";
migrationBuilder.Sql(sql);
sql = "CREATE PROCEDURE [Store].[PurchaseItemsInCart] " +
" (@customerId INT = 0, @orderId INT OUTPUT) AS BEGIN " +
" SET NOCOUNT ON; " +
" INSERT INTO Store.Orders (CustomerId, OrderDate, ShipDate) " +
"    VALUES(@customerId, GETDATE(), GETDATE()); " +
" SET @orderId = SCOPE_IDENTITY(); " +
" DECLARE @TranName VARCHAR(20);SELECT @TranName = 'CommitOrder'; " +
"   BEGIN TRANSACTION @TranName; " +
"   BEGIN TRY " +
"       INSERT INTO Store.OrderDetails (OrderId, ProductId, Quantity, UnitCost) " +
"       SELECT @orderId, ProductId, Quantity, p.CurrentPrice " +
"       FROM Store.ShoppingCartRecords scr " +
"          INNER JOIN Store.Products p ON p.Id = scr.ProductId " +
"       WHERE CustomerId = @customerId; " +
"       DELETE FROM Store.ShoppingCartRecords WHERE CustomerId = @customerId; " +
"       COMMIT TRANSACTION @TranName; " +
"   END TRY " +
"   BEGIN CATCH " +
"       ROLLBACK TRANSACTION @TranName; " +
"       SET @orderId = -1; " +
"   END CATCH; " +
"END;";
migrationBuilder.Sql(sql);
}
```

上述代码首先创建了一个用户定义函数，用于根据`OrderId`计算订单总额。接下来的代码块创建了用于处理订单的存储过程。

### 实现 Down() 方法

更新`Down`方法，移除函数和存储过程，将数据库恢复到迁移前的状态：

```
protected override void Down(MigrationBuilder migrationBuilder)
{
migrationBuilder.Sql("DROP FUNCTION [Store].[GetOrderTotal]");
migrationBuilder.Sql("DROP PROCEDURE [Store].[PurchaseItemsInCart]");
}
```

### 更新数据库

最后一步是执行迁移。在程序包管理器控制台（或命令行）的命令提示符下输入以下内容：

```
dotnet ef database update
```

## 添加 OrderTotal 计算字段

现在用户定义函数已就位，可以将`OrderTotal`字段添加到`Order`类中。必须遵循此顺序，因为SQL Server不允许将现有字段创建为计算列。必须在创建列时进行设置。

### 更新 Order 类

打开`Order.cs`类并添加以下属性定义：

```
[Display(Name = "Total")]
public decimal? OrderTotal { get; set; }
```

### 将 OrderTotal 设为计算列

最后的更改是使用Fluent API更改列定义。打开`StoreContext.cs`类并将`Order`定义块更新为以下内容：

```
modelBuilder.Entity(entity =>
{
entity.Property(e => e.OrderDate)
.HasColumnType("datetime")
.HasDefaultValueSql("getdate()");
entity.Property(e => e.ShipDate)
.HasColumnType("datetime")
.HasDefaultValueSql("getdate()");
entity.Property(e => e.OrderTotal)
.HasColumnType("money")
.HasComputedColumnSql("Store.GetOrderTotal([Id])");
});
```

### 添加新迁移并更新数据库

打开程序包管理器控制台（PMC），切换到`SpyStore.DAL`目录，并创建一个新的迁移。使用以下命令执行此操作：

```
dotnet ef migrations add Final -o EF\Migrations -c SpyStore.DAL.EF.StoreContext
```

使用以下命令更新数据库：

```
dotnet ef database update
```

至此，SpyStore数据库已完成。

## 自动化迁移

此项目将不再有更多迁移，因此是时候为团队中的其他开发人员自动化迁移的执行了。`Database.Migrate`函数首先确保数据库存在（如果不存在则创建），然后为上下文运行任何挂起的迁移。

打开`StoreContext.cs`文件，将`try...catch`块和`Database.Migrate`命令添加到第二个构造函数中。这是ASP.NET MVC通过依赖注入使用的构造函数。第一个构造函数不需要它，因为数据初始化器（将在本章后面开发）会调用`Database.Migrate`。更新后的代码如下所示：

```
public StoreContext()
{
}
public StoreContext(DbContextOptions options) : base(options)
{
try
{
Database.Migrate();
}
catch (Exception)
{
//此处应执行一些智能操作
}
}
```

> **注意**
> 还有一个`Database.EnsureCreated`函数。此函数确保数据库存在，然后根据`ModelSnapshot`创建表和字段，但不会运行任何迁移。因此，在此项目中，存储过程和用户定义函数将不会被创建。

## 添加视图模型

视图模型用于将数据塑造成对呈现数据更有用的形式。它们通常通过将两个或多个现有模型的部分组合到一个类中来创建。视图模型将在后续章节中由 ASP.NET Core MVC 使用。

### 带类别信息的商品视图模型

此视图模型将 `Product` 和 `Category` 数据组合到一个类中。它还可以作为其他需要同时包含 `Product` 和 `Category` 信息的视图模型的基类。它用于主页和搜索结果页面。在 `SpyStore.Models` 项目中创建一个名为 `ViewModels` 的新文件夹。在此文件夹中，创建一个名为 `Base` 的新文件夹，添加一个名为 `ProductAndCategoryBase.cs` 的新类，并将代码更新为以下内容：

```csharp
using System.ComponentModel.DataAnnotations;
using SpyStore.Models.Entities.Base;
namespace SpyStore.Models.ViewModels.Base
{
public class ProductAndCategoryBase : EntityBase
{
public int CategoryId { get; set; }
[Display(Name = "Category")]
public string CategoryName { get; set; }
public int ProductId { get; set; }
[MaxLength(3800)]
public string Description { get; set; }
[MaxLength(50)]
[Display(Name = "Model")]
public string ModelName { get; set; }
[Display(Name="Is Featured Product")]
public bool IsFeatured { get; set; }
[MaxLength(50)]
[Display(Name = "Model Number")]
public string ModelNumber { get; set; }
[MaxLength(150)]
public string ProductImage { get; set; }
[MaxLength(150)]
public string ProductImageLarge { get; set; }
[MaxLength(150)]
public string ProductImageThumb { get; set; }
[DataType(DataType.Currency), Display(Name = "Cost")]
public decimal UnitCost { get; set; }
[DataType(DataType.Currency), Display(Name = "Price")]
public decimal CurrentPrice { get; set; }
[Display(Name="In Stock")]
public int UnitsInStock { get; set; }
}
}
```

### 带商品信息的订单详情视图模型

订单详情屏幕也显示商品信息，因此下一个视图模型是将订单详情记录与商品信息组合在一起。在 `ViewModels` 文件夹中添加一个名为 `OrderDetailWithProductInfo.cs` 的新文件，并将代码更新为匹配以下内容：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
using SpyStore.Models.ViewModels.Base;
namespace SpyStore.Models.ViewModels
{
public class OrderDetailWithProductInfo : ProductAndCategoryBase
{
public int OrderId { get; set; }
[Required]
public int Quantity { get; set; }
[DataType(DataType.Currency), Display(Name = "Total")]
public decimal? LineItemTotal { get; set; }
}
}
```

### 包含订单明细的订单视图模型

在线查看订单时，订单详情也包含产品和类别信息。在 `ViewModels` 文件夹中添加一个名为 `OrderWithDetailsAndProductInfo.cs` 的新类，并将代码更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using SpyStore.Models.Entities.Base;
namespace SpyStore.Models.ViewModels
{
public class OrderWithDetailsAndProductInfo : EntityBase
{
public int CustomerId { get; set; }
[DataType(DataType.Currency), Display(Name = "总计")]
public decimal? OrderTotal { get; set; }
[DataType(DataType.Date)]
[Display(Name = "订购日期")]
public DateTime OrderDate { get; set; }
[DataType(DataType.Date)]
[Display(Name = "发货日期")]
public DateTime ShipDate { get; set; }
public IList OrderDetails { get; set; }
}
}
```

### 包含产品信息的购物车记录视图模型

最后一个视图模型结合了 `ShoppingCartRecord`、`Product` 和 `Category` 表。在 `ViewModels` 文件夹中添加一个名为 `CartRecordWithProductInfo.cs` 的新类，并将代码更新为以下内容：

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using SpyStore.Models.Entities.Base;
using SpyStore.Models.ViewModels.Base;
namespace SpyStore.Models.ViewModels
{
public class CartRecordWithProductInfo : ProductAndCategoryBase
{
[DataType(DataType.Date), Display(Name = "创建日期")]
public DateTime? DateCreated { get; set; }
public int? CustomerId { get; set; }
public int Quantity { get; set; }
[DataType(DataType.Currency), Display(Name = "行总计")]
public decimal LineItemTotal { get; set; }
}
}
```

## 完成仓库

现在数据库和视图模型已经就位，是时候完成仓库了。

### 扩展接口

ASP.NET Core MVC 内置了对依赖注入（DI）的支持。不是将仓库的实例传递给控制器，而是将所有内容都作为接口引用。每个单独的仓库都需要将其 API 表示为接口，并基于 `IRepo<T>` 接口进行构建。首先，在 `Repos` 目录中添加一个名为 `Interfaces` 的新目录。

#### 添加 ICategoryRepo 接口

在 `Interfaces` 目录中添加一个名为 `ICategoryRepo.cs` 的新文件。将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
namespace SpyStore.DAL.Repos.Interfaces
{
public interface ICategoryRepo : IRepo
{
IEnumerable GetAllWithProducts();
Category GetOneWithProducts(int? id);
}
}
```

#### 添加 IProductRepo 接口

## 添加和更新仓库接口

在 `Interfaces` 目录中添加一个名为 `IProductRepo.cs` 的新文件。将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels.Base;
namespace SpyStore.DAL.Repos.Interfaces
{
public interface IProductRepo : IRepo
{
IEnumerable Search(string searchString);
IEnumerable GetAllWithCategoryName();
IEnumerable GetProductsForCategory(int id);
IEnumerable GetFeaturedWithCategoryName();
ProductAndCategoryBase GetOneWithCategoryName(int id);
}
}
```

### 添加 ICustomerRepo 接口

`Customer` 类没有额外的方法，但为了保持一致性，仍然会添加一个自定义接口。在 `Interfaces` 目录中添加一个名为 `ICustomerRepo.cs` 的新文件。将代码更新为以下内容：

```csharp
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
namespace SpyStore.DAL.Repos.Interfaces
{
public interface ICustomerRepo :IRepo
{
}
}
```

### 添加 IOrderRepo 接口

在 `Interfaces` 目录中添加一个名为 `IOrderRepo.cs` 的新文件。将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
namespace SpyStore.DAL.Repos.Interfaces
{
public interface IOrderRepo :IRepo
{
IEnumerable GetOrderHistory(int customerId);
OrderWithDetailsAndProductInfo GetOneWithDetails(int customerId, int orderId);
}
}
```

### 添加 IOrderDetailRepo 接口

在 `Interfaces` 目录中添加一个名为 `IOrderDetailRepo.cs` 的新文件。将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
namespace SpyStore.DAL.Repos.Interfaces
{
public interface IOrderDetailRepo :IRepo
{
IEnumerable GetCustomersOrdersWithDetails(int customerId);
IEnumerable GetSingleOrderWithDetails(int orderId);
}
}
```

### 添加 IShoppingCartRepo 接口

在 `Interfaces` 目录中添加一个名为 `IShoppingCartRepo.cs` 的新文件。将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
namespace SpyStore.DAL.Repos.Interfaces
{
public interface IShoppingCartRepo :IRepo
{
CartRecordWithProductInfo GetShoppingCartRecord(int customerId, int productId);
IEnumerable GetShoppingCartRecords(int customerId);
int Purchase(int customerId);
ShoppingCartRecord Find(int customerId, int productId);
int Update(ShoppingCartRecord entity, int? quantityInStock, bool persist = true);
int Add(ShoppingCartRecord entity, int? quantityInStock, bool persist = true);
}
}
```

## 添加/更新仓库

每个仓库都派生自 `RepoBase<T>` 以获取基础功能。它们还需要实现刚刚添加到项目中的特定于模型的接口。接下来的章节将详细讨论每个仓库。

### 更新类别仓库

打开 `Repos` 目录中的 `CategoryRepo.cs` 文件。在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.DAL.Repos.Interfaces;
```

将 `ICategoryRepo` 接口添加到类定义中，并添加以下两个方法来实现 `ICategoryRepo` 接口：

```csharp
public Category GetOneWithProducts(int? id) =>
Table.Include(x => x.Products).SingleOrDefault(x => x.Id == id);
public IEnumerable GetAllWithProducts() =>
Table.Include(x => x.Products).ToList();
```

这两种方法都使用 `Include` 扩展方法，以预先加载正在检索的 `Category(s)` 的相关 `Product` 记录。EF 会发起一个 `JOIN` 操作，并运行类似于以下 SQL 查询的查询（通过 SQL Server Profiler 获取）：

```sql
exec sp_executesql N'SELECT [p].[Id], [p].[CategoryId], [p].[CurrentPrice], [p].[Description], [p].[IsFeatured], [p].[ModelName], [p].[ModelNumber], [p].[ProductImage], [p].[ProductImageLarge], [p].[ProductImageThumb], [p].[TimeStamp], [p].[UnitCost], [p].[UnitsInStock]
FROM [Store].[Products] AS [p]
INNER JOIN (
SELECT DISTINCT TOP(2) [x].[Id]
FROM [Store].[Categories] AS [x]
WHERE [x].[Id] = @__id_0
) AS [x] ON [p].[CategoryId] = [x].[Id]
ORDER BY [x].[Id]',N'@__id_0 int',@__id_0=1
```

### 添加产品仓库

首先，在 `Repos` 目录中添加一个名为 `ProductRepo.cs` 的新文件。然后，将代码更新为以下内容：

```
using System.Collections.Generic;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
using SpyStore.DAL.Repos.Base;
using SpyStore.DAL.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels.Base;
namespace SpyStore.DAL.Repos
{
public class ProductRepo : RepoBase, IProductRepo
{
public ProductRepo(DbContextOptions options) : base(options)
{
Table = Context.Products;
}
public ProductRepo() : base()
{
Table = Context.Products;
}
public override IEnumerable GetAll() => Table.OrderBy(x => x.ModelName);
internal ProductAndCategoryBase GetRecord(Product p, Category c)
=> new ProductAndCategoryBase()
{
CategoryName = c.CategoryName,
CategoryId = p.CategoryId,
CurrentPrice = p.CurrentPrice,
Description = p.Description,
IsFeatured = p.IsFeatured,
Id = p.Id,
ModelName = p.ModelName,
ModelNumber = p.ModelNumber,
ProductImage = p.ProductImage,
ProductImageLarge = p.ProductImageLarge,
ProductImageThumb = p.ProductImageThumb,
TimeStamp = p.TimeStamp,
UnitCost = p.UnitCost,
UnitsInStock = p.UnitsInStock
};
public IEnumerable GetProductsForCategory(int id)
=> Table
.Where(p => p.CategoryId == id)
.Include(p => p.Category)
.Select(item => GetRecord(item, item.Category))
.OrderBy(x => x.ModelName);
public IEnumerable GetAllWithCategoryName()
=> Table
.Include(p => p.Category)
.Select(item => GetRecord(item, item.Category))
.OrderBy(x => x.ModelName);
public IEnumerable GetFeaturedWithCategoryName()
=> Table
.Where(p => p.IsFeatured)
.Include(p => p.Category)
.Select(item => GetRecord(item, item.Category))
.OrderBy(x => x.ModelName);
public ProductAndCategoryBase GetOneWithCategoryName(int id)
=> Table
.Where(p => p.Id == id)
.Include(p => p.Category)
.Select(item => GetRecord(item, item.Category))
.SingleOrDefault();
public IEnumerable Search(string searchString)
=> Table
.Where(p =>p.Description.ToLower().Contains(searchString.ToLower())
|| p.ModelName.ToLower().Contains(searchString.ToLower()))
.Include(p => p.Category)
.Select(item => GetRecord(item, item.Category))
.OrderBy(x => x.ModelName);
}
}
```

`GetAll()` 方法重写了基类的 `GetAll()` 方法，以按 `ModelName` 属性的顺序返回 `Product` 记录。`GetProductsForCategory()` 方法返回特定 `Category Id` 的所有 `Product` 记录，并按 `ModelName` 排序。

内部方法 `GetRecord` 用于在以下方法（`GetAllWithCategoryName()`、`GetFeaturedWithCategoryName()`、`GetOneWithCategoryName()` 和 `Search()`）中投影 LINQ 结果，以创建 `ProductAndCategoryBase` 视图模型。

### 添加客户仓库

`CustomerRepo` 提供了 `BaseRepo` 类的核心功能，并实现了 `ICustomerRepo` 接口。在 `Repos` 目录中添加一个名为 `CustomerRepo.cs` 的新类，并将代码更新为以下内容：

```
using System.Collections.Generic;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
using SpyStore.DAL.Repos.Base;
using SpyStore.DAL.Repos.Interfaces;
using SpyStore.Models.Entities;
namespace SpyStore.DAL.Repos
{
public class CustomerRepo : RepoBase, ICustomerRepo
{
public CustomerRepo(DbContextOptions options) : base(options)
{
}
public CustomerRepo() : base()
{
}
public override IEnumerable GetAll() => Table.OrderBy(x => x.FullName);
public override IEnumerable GetRange(int skip, int take)
=> GetRange(Table.OrderBy(x => x.FullName), skip, take);
}
}
```

### 添加订单详情仓库

`OrderDetail` 仓库在你的工具箱中添加了一个新的 LINQ 扩展：`ThenInclude`。这个方法（在 EF Core 中引入）可以在查询遍历领域模型时简化冗长的 LINQ 查询。在 `Repos` 目录中添加一个名为 `OrderDetailRepo.cs` 的新类，并将代码更新为以下内容：

# SpyStore DAL 仓库实现

## OrderDetailRepo 实现

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.DAL.Repos.Interfaces;
namespace SpyStore.DAL.Repos
{
public class OrderDetailRepo : RepoBase, IOrderDetailRepo
{
public OrderDetailRepo(DbContextOptions options) : base(options)
{
}
public OrderDetailRepo()
{
}
public override IEnumerable GetAll()=> Table.OrderBy(x => x.Id);
public override IEnumerable GetRange(int skip, int take)
=> GetRange(Table.OrderBy(x => x.Id), skip, take);
internal IEnumerable GetRecords(IQueryable query)
=> query.Include(x => x.Product).ThenInclude(p => p.Category)
.Select(x => new OrderDetailWithProductInfo
{
OrderId = x.OrderId,
ProductId = x.ProductId,
Quantity = x.Quantity,
UnitCost = x.UnitCost,
LineItemTotal = x.LineItemTotal,
Description = x.Product.Description,
ModelName = x.Product.ModelName,
ProductImage = x.Product.ProductImage,
ProductImageLarge = x.Product.ProductImageLarge,
ProductImageThumb = x.Product.ProductImageThumb,
ModelNumber = x.Product.ModelNumber,
CategoryName = x.Product.Category.CategoryName
})
.OrderBy(x => x.ModelName);
public IEnumerable GetCustomersOrdersWithDetails(
int customerId)
=> GetRecords(Table.Where(x => x.Order.CustomerId == customerId));
public IEnumerable GetSingleOrderWithDetails(int orderId)
=> GetRecords(Table.Where(x => x.Order.Id == orderId));
}
}
```

`internal` 方法 `GetRecords` 从一个 `IQueryable<OrderDetail>` 开始，然后使用投影来填充 `OrderDetailWithProductInfo` 列表。`GetCustomersOrdersWithDetails` 和 `GetSingleOrderWithDetails` 方法创建初始查询（分别按 `CustomerId` 或 `OrderId` 进行搜索）。

## 添加订单仓库

`OrderRepo` 类利用 `OrderDetailRepo` 类将 `OrderDetail` 记录获取到视图模型中。在 `Repos` 目录中添加一个名为 `OrderRepo.cs` 的新类，并将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
using SpyStore.DAL.Repos.Base;
using SpyStore.DAL.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
namespace SpyStore.DAL.Repos
{
public class OrderRepo : RepoBase, IOrderRepo
{
private readonly IOrderDetailRepo _orderDetailRepo;
public OrderRepo(DbContextOptions options, IOrderDetailRepo orderDetailRepo)
: base(options)
{
_orderDetailRepo = orderDetailRepo;
}
public OrderRepo(IOrderDetailRepo orderDetailRepo)
{
_orderDetailRepo = orderDetailRepo;
}
public override IEnumerable GetAll()=> Table.OrderByDescending(x => x.OrderDate);
public override IEnumerable GetRange(int skip, int take)
=> GetRange(Table.OrderByDescending(x => x.OrderDate), skip, take);
public IEnumerable GetOrderHistory(int customerId)
=> Table.Where(x => x.CustomerId == customerId)
.Select(x => new Order
{
Id = x.Id,
TimeStamp = x.TimeStamp,
CustomerId = customerId,
OrderDate = x.OrderDate,
OrderTotal = x.OrderTotal,
ShipDate = x.ShipDate,
});
public OrderWithDetailsAndProductInfo GetOneWithDetails(int customerId, int orderId)
=> Table
.Include(x => x.OrderDetails)
.Where(x => x.CustomerId == customerId && x.Id == orderId)
.Select(x => new OrderWithDetailsAndProductInfo
{
Id = x.Id,
CustomerId = customerId,
OrderDate = x.OrderDate,
OrderTotal = x.OrderTotal,
ShipDate = x.ShipDate,
OrderDetails = _orderDetailRepo.GetSingleOrderWithDetails(orderId).ToList()
})
.FirstOrDefault();
}
}
```

构造函数还将 `IOrderDetailRepo` 作为参数。这将在 ASP.NET Core 中由 DI 框架实例化（或在单元测试类中手动实例化）。`GetOrderHistory` 获取客户的所有订单，并从结果集中移除导航属性。`GetOneWithDetails()` 方法使用 `OrderDetailRepo` 检索包含 `Product` 和 `Category` 信息的 `OrderDetails`，然后将其添加到视图模型中。

## 添加 InvalidQuantityException 类

当尝试向购物车中添加超出库存数量的商品时，`ShoppingCartRepo` 将抛出一个自定义异常。在 `SpyStore.DAL` 项目中新建一个名为 `Exceptions` 的目录。在此目录中，添加一个名为 `InvalidQuantityException.cs` 的新类。将类设为 `public` 并继承自 `System.Exception` 类型。然后按如下方式构建三个主要的构造函数：

## 添加 ShoppingCartRecords 仓库

在`Repos`目录中新建一个名为`ShoppingCartRepo.cs`的类，并将代码更新为以下内容：

```csharp
public class InvalidQuantityException : Exception
{
    public InvalidQuantityException() {}
    public InvalidQuantityException(string message) : base(message) {}
    public InvalidQuantityException(string message, Exception innerException)
        : base(message, innerException) { }
}
```

```
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
using SpyStore.DAL.Exceptions;
using SpyStore.DAL.Repos.Base;
using SpyStore.DAL.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
namespace SpyStore.DAL.Repos
{
public class ShoppingCartRepo : RepoBase, IShoppingCartRepo
{
private readonly IProductRepo _productRepo;
public ShoppingCartRepo(DbContextOptions options,
IProductRepo productRepo) : base(options)
{
_productRepo = productRepo;
}
public ShoppingCartRepo(IProductRepo productRepo) : base()
{
_productRepo = productRepo;
}
public override IEnumerable GetAll()
=> Table.OrderByDescending(x => x.DateCreated);
public override IEnumerable GetRange(int skip, int take)
=> GetRange(Table.OrderByDescending(x => x.DateCreated), skip, take);
public ShoppingCartRecord Find(int customerId, int productId)
{
return Table.FirstOrDefault(
x => x.CustomerId == customerId && x.ProductId == productId);
}
public override int Update(ShoppingCartRecord entity,bool persist = true)
{
return Update(entity, _productRepo.Find(entity.ProductId)?.UnitsInStock,persist);
}
public int Update(ShoppingCartRecord entity, int? quantityInStock, bool persist = true)
{
if (entity.Quantity  quantityInStock)
{
throw new InvalidQuantityException("Can't add more product than available in stock");
}
return base.Update(entity,persist);
}
public override int Add(ShoppingCartRecord entity, bool persist = true)
{
return Add(entity, _productRepo.Find(entity.ProductId)?.UnitsInStock, persist);
}
public int Add(ShoppingCartRecord entity, int? quantityInStock, bool persist = true)
{
var item = Find(entity.CustomerId, entity.ProductId);
if (item == null)
{
if (quantityInStock != null && entity.Quantity > quantityInStock.Value)
{
throw new InvalidQuantityException("Can't add more product than available in stock");
}
return base.Add(entity, persist);
}
item.Quantity += entity.Quantity;
return item.Quantity  new CartRecordWithProductInfo
{
Id = scr.Id,
DateCreated = scr.DateCreated,
CustomerId = customerId,
Quantity = scr.Quantity,
ProductId = scr.ProductId,
Description = p.Description,
ModelName = p.ModelName,
ModelNumber = p.ModelNumber,
ProductImage = p.ProductImage,
ProductImageLarge = p.ProductImageLarge,
ProductImageThumb = p.ProductImageThumb,
CurrentPrice = p.CurrentPrice,
UnitsInStock = p.UnitsInStock,
CategoryName = c.CategoryName,
LineItemTotal = scr.Quantity * p.CurrentPrice,
TimeStamp = scr.TimeStamp
};
public CartRecordWithProductInfo GetShoppingCartRecord(int customerId, int productId)
=> Table
.Where(x => x.CustomerId == customerId && x.ProductId == productId)
.Include(x => x.Product)
.ThenInclude(p => p.Category)
.Select(x => GetRecord(customerId, x, x.Product, x.Product.Category))
.FirstOrDefault();
public IEnumerable GetShoppingCartRecords(int customerId)
=> Table
.Where(x => x.CustomerId == customerId)
.Include(x => x.Product)
.ThenInclude(p => p.Category)
.Select(x => GetRecord(customerId, x, x.Product, x.Product.Category))
.OrderBy(x => x.ModelName);
public int Purchase(int customerId)
{
var customerIdParam = new SqlParameter("@customerId", SqlDbType.Int)
{
Direction = ParameterDirection.Input,
Value = customerId
};
var orderIdParam = new SqlParameter("@orderId", SqlDbType.Int)
{
Direction = ParameterDirection.Output
};
try
{
Context.Database.ExecuteSqlCommand(
"EXEC [Store].[PurchaseItemsInCart] @customerId, @orderid out",
customerIdParam, orderIdParam);
}
catch (Exception ex)
{
Console.WriteLine(ex);
return -1;
}
return (int)orderIdParam.Value;
}
}
}
```

新增的 `Find` 方法使用 `Customer` 的 `Id` 和 `Product` 的 `Id` 来查找特定记录。`Add` 方法会检查购物车中是否已存在相同的商品。如果存在，则更新数量（而不是添加新记录）。如果不存在，则将商品添加到购物车。当购物车更新时，如果新数量小于或等于零，则从购物车中删除该商品。否则，仅更新数量。`Add` 和 `Update` 方法都会检查可用库存，如果用户尝试向购物车中添加超出库存数量的商品，则会抛出 `InvalidQuantityException` 异常。

`GetRecord` 方法简化了 `GetShoppingCartRecord` 和 `GetShoppingCartRecords` 方法中的投影操作。

`Purchase()` 方法执行本章前面构建的存储过程。

注意：SpyStore 数据访问层的数据访问层现已完成。本章的剩余部分将介绍如何用数据填充数据库。

## 使用数据初始化数据库

EF 6.x 的一个强大功能是能够使用内置的 `DropCreateDatabaseIfModelChanges<TContext>` 和 `DropCreateDatabaseAlways<TContext>` 类用数据初始化数据库。这些类在 EF Core 中并未复制，因此需要手动构建初始化数据的过程。

注意：本节中显示的代码是可下载的章节文件中完整代码的一小部分。为了节省本章篇幅，示例已被缩短。

将创建两个文件，一个用于创建示例数据，另一个用于处理数据库的加载和清理。首先，在 `SpyStore.DAL` 项目中创建一个名为 `Initializers` 的文件夹。

### 创建示例数据

在 `Initializers` 文件夹中添加一个名为 `StoreSampleData.cs` 的新文件。将 `using` 语句添加或更新为以下内容：

```
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Models.Entities;
using SpyStore.DAL.EF;
```

该文件包含一系列用于创建示例数据的静态函数。

```
namespace SpyStore.DAL.Initializers
{
public static class StoreSampleData
{
public static IEnumerable GetCategories() => new List
{
new Category {CategoryName = "通讯"},
new Category {CategoryName = "欺骗"},
new Category {CategoryName = "旅行"},
};
public static IList GetProducts(IList categories)
{
var products = new List();
foreach (var category in categories)
{
switch (category.CategoryName)
{
case "通讯":
products.AddRange(new List
{
new Product
{
Category = category,
CategoryId = category.Id,
ProductImage = "product-image.png",
ProductImageLarge = "product-image-lg.png",
ProductImageThumb = "product-thumb.png",
ModelNumber = "RED1",
ModelName = "通讯设备",
UnitCost = 49.99M,
CurrentPrice = 49.99M,
Description = "Lorem ipsum",
UnitsInStock = 2,
IsFeatured = true
},
});
break;
default:
break;
}
}
return products;
}
public static IEnumerable GetAllCustomerRecords(StoreContext context)
=> new List
{
new Customer() { EmailAddress = "spy@secrets.com",Password = "Foo",
FullName = "超级间谍",
}
};
public static List GetOrders(Customer customer, StoreContext context)
=> new List
{
new Order()
{
Customer = customer,
OrderDate = DateTime.Now.Subtract(new TimeSpan(20, 0, 0, 0)),
ShipDate = DateTime.Now.Subtract(new TimeSpan(5, 0, 0, 0)),
OrderDetails = GetOrderDetails(context)
}
};
public static IList GetOrderDetails(
Order order, StoreContext context)
{
var prod1 = context.Categories.Include(c => c.Products).FirstOrDefault()?
.Products.FirstOrDefault();
var prod2 = context.Categories.Skip(1).Include(c => c.Products).FirstOrDefault()?
.Products.FirstOrDefault();
var prod3 = context.Categories.Skip(2).Include(c => c.Products).FirstOrDefault()?
.Products.FirstOrDefault();
return new List
{
new OrderDetail() {Order = order, Product = prod1, Quantity = 3,
UnitCost = prod1.CurrentPrice},
new OrderDetail() {Order = order, Product = prod2, Quantity = 2,
UnitCost = prod2.CurrentPrice},
new OrderDetail() {Order = order, Product = prod3, Quantity = 5,
UnitCost = prod3.CurrentPrice},
};
}
public static IList GetCart(Customer customer, StoreContext context)
{
var prod1 = context.Categories.Skip(1)
.Include(c => c.Products).FirstOrDefault()?
.Products. FirstOrDefault();
return new List
{
new ShoppingCartRecord {
Customer = customer, DateCreated = DateTime.Now,
Product = prod1, Quantity = 1}
};
}
}
}
```

上述代码列表无需过多讨论。每个方法都创建示例记录，用于数据库的种子数据填充。

### 使用示例数据

下一步是创建将示例数据添加到数据库以及删除它们的方法。在 `Initializers` 目录中创建一个名为 `StoreDataInitializer.cs` 的新类。将 `using` 语句添加或更新到文件中：

```
using System;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using SpyStore.DAL.EF;
```

将代码列表更新为以下内容：

# SpyStore.DAL 初始器与 NuGet 包

## 代码初始器

```csharp
namespace SpyStore.DAL.Initializers
{
    public static class SampleData
    {
        public static void InitializeData(IServiceProvider serviceProvider)
        {
            var context = serviceProvider.GetService<StoreContext>();
            InitializeData(context);
        }
        public static void InitializeData(StoreContext context)
        {
            context.Database.Migrate();
            ClearData(context);
            SeedData(context);
        }
        public static void ClearData(StoreContext context)
        {
            ExecuteDeleteSQL(context, "Categories");
            ExecuteDeleteSQL(context, "Customers");
            ResetIdentity(context);
        }
        public static void ExecuteDeleteSQL(StoreContext context, string tableName)
        {
            context.Database.ExecuteSqlCommand($"Delete from Store.{tableName}");
        }
        public static void ResetIdentity(StoreContext context)
        {
            var tables = new[] {"Categories","Customers",
                "OrderDetails","Orders","Products","ShoppingCartRecords"};
            foreach (var itm in tables)
            {
                context.Database.ExecuteSqlCommand($"DBCC CHECKIDENT (\"Store.{itm}\", RESEED, -1);");
            }
        }
        public static void SeedData(StoreContext context)
        {
            try
            {
                if (!context.Categories.Any())
                {
                    context.Categories.AddRange(StoreSampleData.GetCategories());
                    context.SaveChanges();
                }
                if (!context.Products.Any())
                {
                    context.Products.AddRange(StoreSampleData.GetProducts(context.Categories.ToList()));
                    context.SaveChanges();
                }
                if (!context.Customers.Any())
                {
                    context.Customers.AddRange(StoreSampleData.GetAllCustomerRecords(context));
                    context.SaveChanges();
                }
                var customer = context.Customers.FirstOrDefault();
                if (!context.Orders.Any())
                {
                    context.Orders.AddRange(StoreSampleData.GetOrders(customer, context));
                    context.SaveChanges();
                }
                if (!context.ShoppingCartRecords.Any())
                {
                    context.ShoppingCartRecords.AddRange(
                        StoreSampleData.GetCart(customer, context));
                    context.SaveChanges();
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex);
            }
        }
    }
}
```

有两个名为 `InitializeData()` 的静态方法。第一个方法接受一个 `IServiceProvider`，它是 ASP.NET Core 依赖注入框架的一个组件，将在后续章节中使用。第二个方法接受一个 `StoreContext` 实例，供可下载代码中的测试使用。

`ClearData` 方法删除数据库中的所有记录，然后重置所有主键的标识。`SeedData` 方法调用 `StoreSampleData` 类中的方法来填充数据库。

### 在测试中使用初始化器

每个测试都需要从一个可预测且可重复的数据库状态开始。在每次测试运行之前，代码需要确保数据库首先重置为干净状态，然后添加示例数据。每次测试之后，数据库需要重置回初始状态。回顾第 1 章的“单元测试”部分，构造函数在每个测试之前运行，而 `Dispose` 方法在每个测试之后运行。

以下是可下载单元测试中的一个示例。构造函数首先清除数据库（以防其他测试未能执行清理过程），然后填充种子数据。`Dispose` 方法在释放仓库之前清理数据。

```csharp
public class OrderRepoTests : IDisposable
{
    private readonly OrderRepo _repo;
    public OrderRepoTests()
    {
        _repo = new OrderRepo(new OrderDetailRepo());
        StoreDataInitializer.ClearData(_repo.Context);
        StoreDataInitializer.InitializeData(_repo.Context);
    }
    public void Dispose()
    {
        StoreDataInitializer.ClearData(_repo.Context);
        _repo.Dispose();
    }
}
```

使用初始化器代码非常简单。以下是 `ProductRepoTests.cs` 构造函数中的一个示例（可在可下载代码的 `SpyStore.DAL.Tests` 项目中找到）。它首先创建一个 `ProductRepo` 类（这也创建了一个新的 `StoreContext` 实例），然后调用 `StoreDataInitializer` 类的 `ClearData` 和 `InitializeData` 静态方法：

```csharp
_repo = new ProductRepo();
StoreDataInitializer.ClearData(_repo.Context);
StoreDataInitializer.InitializeData(_repo.Context);
```

源代码 完整的 `SpyStore.DAL` 解决方案（包含单元测试）可在下载文件的 `Chapter 02` 子目录中找到。

## 为数据访问库创建 NuGet 包

在团队之间分发代码的最佳方式之一是使用私有 NuGet 包，因为它在其他解决方案中易于创建和管理。`dotnet pack` .NET Core CLI 命令可以从你的项目创建 NuGet 包。

### 设置 NuGet 属性

如果项目文件中未指定版本，则项目将使用程序集版本作为版本前缀进行生成。要在项目文件中设置该值，请将 `Version` 标签添加到 `PropertyGroup`。以下代码块展示了此操作以及可为 NuGet 包设置的其他属性：

```xml
<TargetFramework>netstandard1.6</TargetFramework>
<Version>1.0.0</Version>
<Authors>Phil Japikse</Authors>
<Description>Models for the SpyStore Data Access Library</Description>
<PackageReleaseNotes>Initial Release</PackageReleaseNotes>
<Copyright>Copyright 2016 (c) Phil Japikse. All rights reserved.</Copyright>
<PackageTags>SpyStore Models DAL</PackageTags>
```

有关可为 NuGet 包设置的属性的更多信息，请参阅此处的文档：[`https://docs.nuget.org/ndocs/schema/msbuild-targets#pack-target`](https://docs.nuget.org/ndocs/schema/msbuild-targets#pack-target)。

### 创建 NuGet 包

默认情况下，包将创建在 `bin\debug` 目录中。要更改此设置，请将 `-o` 参数添加到 `pack` 命令。`-version-suffix` 参数在前三个数字组（本例中为 `1.0.0`）之后添加值。如果添加的值是字母，则 NuGet 会将该包视为预发布版本。以下命令将在解决方案的 `nugetpackages` 目录中创建版本标识符为 `1.0.0` 的包。请确保在 `SpyStore.Models` 和 `SpyStore.DAL` 两个项目的项目文件所在目录中执行该命令。

```bash
dotnet pack -o ..\nugetpackages
```

这些包将在下一章中使用。

## 总结

本章为后续章节完成了数据访问层。本章首先讨论了导航属性及其在 EF 模型类中的作用。随后简要讨论了如何处理显示名称、存储过程和用户定义函数。在牢固理解导航属性的基础上，创建了其余的模型类，并使用数据注解和 Fluent API 进行了微调。然后，使用 EF 迁移更新了数据库。

下一部分演示了如何使用 EF 迁移向数据库添加存储过程和用户定义函数。在数据库中创建这些对象后，使用 `Order` 类上的属性和 Fluent API，向 `Orders` 表添加了一个基于该函数的计算列。

添加到对象模型中的最后一些类是视图模型，它们将不同的模型类合并为一个，以方便使用（这些将在后续章节中使用）。在完成整个模型和视图模型后，通过更新 `CategoryRepo` 类并添加所有剩余的仓储类，完成了数据访问层。最后一部分展示了一个为测试目的而填充数据的示例。

现在，你已经掌握了在绝大多数业务线应用程序中使用 Entity Framework Core 所需的知识。然而，尽管这两章篇幅很长，但它们实际上只是触及了 EF Core 所提供的全部功能的皮毛。