## 这个初始示例应该能帮助你深入理解使用 Entity Framework 的基本原理。

### 源代码

你可以在第 `22` 章的 `AutoLotConsoleApp` 示例中找到相关代码。

## 创建 AutoLot 数据访问层

在上一节中，你使用向导从现有数据库创建了实体和上下文。EF 也可以根据你的模型类和派生的 `DbContext` 类为你创建数据库。除了创建初始数据库外，EF 还允许你使用迁移来更新数据库以匹配任何模型更改。更棒的是，你可以使用向导创建初始模型和上下文，然后切换到以 C# 为中心的方法，并使用迁移来保持数据库同步。

> **注意**：这是 `AutoLotDAL.dll` 的版本，将在本书后续部分继续使用。

首先，创建一个名为 `AutoLotDAL` 的新类库项目。删除创建的默认类，并添加两个文件夹，分别命名为 `EF` 和 `Models`。使用 NuGet 将 Entity Framework 添加到项目中。右键单击项目名称，然后点击“管理 NuGet 包”。在之前的示例中，你不需要显式添加 EF，因为向导已经为你处理了。加载 NuGet 包管理器后，在搜索框中输入 `EntityFramework`，选择 `EntityFramework` 包，然后点击“安装”，如图 22-7 所示。

![A340876_8_En_22_Fig7_HTML.jpg](img/A340876_8_En_22_Fig7_HTML.jpg)

**图 22-7.** 将 Entity Framework 安装到项目中

接受更改和许可协议，Entity Framework（撰写本文时为版本 6.1.3）将安装到你的项目中。

### 添加模型类

首先，将模型（`Car.cs`、`CarPartial.cs`、`CreditRisk.cs`、`Customer.cs` 和 `Order.cs`）从 `AutoLotConsoleApp` 项目复制到新应用程序的 `Models` 文件夹中。更正所有命名空间（将它们更改为 `AutoLotDAL.Models`），并还原上一节中的更改：

*   将 `Car` 类、构造函数和文件名改回 `Inventory`。

*   将 `CarPartial` 文件名更改为 `InventoryPartial`，并将类名命名为 `Inventory`。

*   在 `Order` 类中将 `Car` 类型更改为 `Inventory`。

*   将 `Inventory.CarNickName` 属性名称恢复为 `PetName`。

*   更新 `Inventory` 分部类中的 `ToString()` 方法以使用 `PetName`。

*   在 `Order` 类中将 `Foo` 改回 `CarId`。

### 更新 Inventory 模型类

打开 `Inventory.cs`，并将 `HashSet<Order>` 的初始化移动到 `Orders` 属性，如下所示：

```csharp
public virtual ICollection Orders { get; set; } = new HashSet();
```

这不会改变代码的工作方式；它只是利用了新的 C# 特性来清理代码。

### 更新 InventoryPartial 类

将以下命名空间导入到 `InventoryPartial.cs` 文件中：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
```

添加一个计算字段，该字段结合了汽车的 `Make` 和 `Color`。这是一个不存储在数据库中，也不在从数据读取器实例化对象时填充的字段。`[NotMapped]` 属性告知 EF 这是一个仅限 .NET 的属性。

```csharp
[NotMapped]
public string MakeColor => $"{Make} + ({Color})";
```

### 更新 Customer 模型类

打开 `Customer.cs` 类，并将新的 `HashSet<Order>` 的创建移动到属性，如下所示：

```csharp
public virtual ICollection Orders { get; set; } = new HashSet();
```

接下来，添加一个仅限 .NET 的字段以返回 `Customer` 的 `FullName`，如下所示：

```csharp
[NotMapped]
public string FullName => FirstName + " " + LastName;
```

### 更新 DbContext

将 `AutoLotEntities` 类从上一个项目复制到当前项目的 `EF` 文件夹中。更新命名空间并将 `DbSet<Car>` 更改为 `DbSet<Inventory>`。同时，在 `OnModelCreating` 方法中将 `Car` 更改为 `Inventory`。

### 更新 App.config 文件

打开 `App.config` 文件，查看安装 `EntityFramework` 包时 NuGet 所做的更改。其中大部分内容你应该都很熟悉。缺少的是连接字符串，因此将其添加到 `App.Config` 文件中，如下所示：

> **注意**：你可能想知道刚才做了什么，因为你只是在重新创建上一节中数据库逆向工程所创建的内容。你所做的是节省了大量的打字和打印页面。你正在复制的场景是数据库尚不存在的情况，因此所有内容都是先用 C# 代码创建，然后（你很快就会看到）迁移到数据库。我恰好有一些现成的优秀代码，这为我节省了时间，也节省了这本已经很长的章节的篇幅。

## 初始化数据库

EF 的一个强大功能是能够确保数据库与模型匹配，并使用数据初始化数据库。这在开发和测试期间特别方便，因为该过程可以在每次运行代码之前将数据库恢复到已知状态。有两个类可以派生以启用此功能：`DropCreateDatabaseIfModelChanges<TContext>` 和 `DropCreateDatabaseAlways<TContext>`。

首先，在 `EF` 目录中创建一个名为 `MyDataInitializer` 的新类。将该类设为公共类，并继承 `DropCreateDatabaseAlways<AutoLotEntities>`。添加以下 `using` 语句：

```csharp
using AutoLotDAL.Models;
```

接下来，添加对 `Seed()` 方法的重写，如下所示：

```csharp
public class MyDataInitializer : DropCreateDatabaseAlways
{
    protected override void Seed(AutoLotEntities context)
    {
        base.See(context);
    }
}
```

`DropCreateDatabaseAlways` 类是一个泛型类，其类型参数为 `DbContext` 类，在本例中为 `AutoLotEntities` 类。顾名思义，它将在每次执行初始化程序时删除并重新创建数据库。还有一个 `DropCreateDatabaseIfModelChanges<TContext>` 类，当模型发生更改时，它会删除并重新创建数据库。

### 执行 Upsert

Upsert 是一个术语，是更新（update）和插入（insert）的组合，EF 通过 `DbSet<T>` 上的 `AddOrUpdate()` 方法支持该操作。该方法接受一个 lambda 表达式来指定每条记录的唯一性定义，然后接受要 upsert 的对象列表。如果记录（基于唯一性键）存在于数据库中，它将被更新。如果不存在，它将被插入。以下是 `Inventory` 类的 upsert 示例，它在插入记录之前检查每辆车的 `Make` 和 `Color`：

```csharp
context.Cars.AddOrUpdate(x=>new {x.Make,x.Color},car);
```

### 为数据库填充种子数据

两个初始化类中的 `Seed()` 方法都用于填充数据库。通过使用 `AddOrUpdate()` 方法，你可以确保数据库恢复到相同状态，而不会重复数据。

以下是如何使用上一章中相同的记录为数据库填充种子数据的示例：

```markdown
## 测试驱动 AutoLotDAL

测试驱动代码与你之前在 `AutoLotDal.dll` 旧版本中所做的类似。本章稍后你将更新它以使用自定义仓库，但现在，你需要测试数据初始化和种子代码。首先，向解决方案中添加一个名为 `AutoLotTestDrive` 的新控制台应用程序项目，并将该项目设置为启动项目。通过 NuGet 向项目添加 EF，并将 `App.config` 中的 `connectionStrings` 更新为以下内容：

添加对 `AutoLotDAL` 项目的引用。打开 `Program.cs` 并添加以下 `using` 语句：

```csharp
using AutoLotDAL.EF;
using AutoLotDAL.Models;
```

现在，将以下代码添加到 `Main()` 方法中：

```csharp
static void Main(string[] args)
{
    Database.SetInitializer(new MyDataInitializer());
    Console.WriteLine("***** 使用 ADO.NET EF Code First 的乐趣 *****\n");
    using (var context = new AutoLotEntities())
    {
        foreach (Inventory c in context.Inventory)
        {
            Console.WriteLine(c);
        }
    }
    Console.ReadLine();
}
```

`SetInitializer()` 方法会删除并重新创建数据库，然后运行 `Seed()` 方法来填充数据库。虽然这与你在上一节中完成的工作基本相同，但真正的强大之处在于接下来要介绍的 EF 迁移。

## Entity Framework 迁移

一旦将应用程序部署到生产环境，就不能在用户每次运行应用时都删除数据库。如果模型发生变化，你需要保持数据库同步。这就是 EF 迁移发挥作用的地方。在创建第一个迁移之前，你将进行一些更改以说明问题。首先打开 `Program.cs` 并注释掉以下行：

```csharp
// Database.SetInitializer(new MyDataInitializer());
```

> **注意**
>
> 如前所述，数据初始化器会在每次应用运行时或模型更改时删除并重新创建数据库。如果你不注释掉 `SetInitializer` 这一行，下一节的内容将无法正常工作。

### 创建初始迁移

每次创建上下文并用于执行数据库操作时，它都会检查 `__MigrationHistory` 表是否存在。如果该表存在，上下文会检查表中的最新记录，并将当前 EF 模型的哈希值与表中存储的最新哈希值进行比较。如果值不同，EF 将抛出异常。

> **注意**
>
> 当你从现有数据库创建模型时，`__MigrationHistory` 表不会被创建。这为什么重要？当你的 `DbContext` 类被实例化，并且在自定义代码首次调用数据库之前，EF 会检查迁移历史。由于该表不存在，框架会生成并吞掉一系列异常。众所周知，异常操作可能代价高昂，这可能会导致性能问题。即使你从未计划使用迁移，也应该按照下一节所述启用迁移。

### 启用迁移

首先，使用 SSMS 中的对象资源管理器删除 `AutoLot` 数据库。接下来，为你的项目启用迁移。为此，请通过选择 **视图** ➤ **其他窗口** ➤ **包管理器控制台** 来打开包管理器控制台（用于管理 NuGet 包的命令行工具）。确保 **默认项目** 设置为 `AutoLotDAL`，然后输入 `enable-migrations`，如图 22-8 所示。

![A340876_8_En_22_Fig8_HTML.jpg](img/A340876_8_En_22_Fig8_HTML.jpg)

**图 22-8.** 在 AutoLotDAL 上启用迁移

你将看到一条消息，显示“正在检查上下文是否针对现有数据库……”。你会看到创建了一个 `Migrations` 文件夹，其中包含一个名为 `Configuration.cs` 的类。

检查 `Configuration.cs` 类。构造函数中的代码指示 EF 禁用自动迁移（这是你大多数时候会使用的设置，因为你希望控制迁移的工作方式）。`Seed()` 方法使你能够像数据库初始化器中的 `Seed()` 方法一样向数据库添加数据。

```csharp
internal sealed class Configuration : DbMigrationsConfiguration
{
    public Configuration()
    {
        AutomaticMigrationsEnabled = false;
    }
    protected override void Seed(AutoLotDAL.EF.AutoLotEntities context)
    {
    }
}
```

### 创建初始迁移

在包管理器控制台中，输入以下内容：

```
Add-migration Initial
```

最后一步是设置初始化器，使用以下代码（你将在下一节中添加）：

```csharp
Database.SetInitializer(new MyDataInitializer());
```

```csharp
protected override void Seed(AutoLotEntities context)
{
    var customers = new List<Customer>
    {
        new Customer {FirstName = "Dave", LastName = "Brenner"},
        new Customer {FirstName = "Matt", LastName = "Walton"},
        new Customer {FirstName = "Steve", LastName = "Hagen"},
        new Customer {FirstName = "Pat", LastName = "Walton"},
        new Customer {FirstName = "Bad", LastName = "Customer"},
    };
    customers.ForEach(x => context.Customers.AddOrUpdate(
        c=>new {c.FirstName, c.LastName},x));
    var cars = new List<Inventory>
    {
        new Inventory {Make = "VW", Color = "Black", PetName = "Zippy"},
        new Inventory {Make = "Ford", Color = "Rust", PetName = "Rusty"},
        new Inventory {Make = "Saab", Color = "Black", PetName = "Mel"},
        new Inventory {Make = "Yugo", Color = "Yellow", PetName = "Clunker"},
        new Inventory {Make = "BMW", Color = "Black", PetName = "Bimmer"},
        new Inventory {Make = "BMW", Color = "Green", PetName = "Hank"},
        new Inventory {Make = "BMW", Color = "Pink", PetName = "Pinky"},
        new Inventory {Make = "Pinto", Color = "Black", PetName = "Pete"},
        new Inventory {Make = "Yugo", Color = "Brown", PetName = "Brownie"},
    };
    context.Inventory.AddOrUpdate(x=>new {x.Make,x.Color},cars.ToArray());
    var orders = new List<Order>
    {
        new Order {Inventory= cars[0], Customer = customers[0]},
        new Order {Inventory= cars[1], Customer = customers[1]},
        new Order {Inventory= cars[2], Customer = customers[2]},
        new Order {Inventory= cars[3], Customer = customers[3]},
    };
    orders.ForEach(x => context.Orders.AddOrUpdate(c=>new{c.CarId,c.CustId},x));
    context.CreditRisks.AddOrUpdate(x=>new {x.FirstName,x.LastName},
        new CreditRisk
        {
            CustID = customers[4].CustID,
            FirstName = customers[4].FirstName,
            LastName = customers[4].LastName,
        });
}
```

这会在`Migrations`文件夹中创建一个额外的文件，名称类似于`201707262033409_Initial.cs`。文件名以日期和CPU时间开头，后跟迁移名称。这种命名格式使EF能够按正确的时间顺序运行迁移（如果存在多个迁移）。

打开`201707262033409_Initial.cs`类。注意两个方法，一个名为`Up()`，另一个名为`Down()`。`Up()`方法用于将更改应用到数据库，而`Down()`方法用于回滚更改。当你应用迁移时，任何尚未应用的早期迁移都会通过运行`Up()`方法来应用，而任何较晚的迁移都会使用`Down()`方法自动回滚。

## 更新数据库

要更新数据库，请在包管理器控制台中输入以下内容：

```
update-database
```

这将创建数据库和表，以及`__MigrationHistory`表。它会为刚刚应用的迁移添加一行。

```
MigrationId             ContextKey                            Model           ProductVersion
201707262033409_Initial AutoLotDAL.Migrations.Configuration   0x1F8B08000000... 6.1.3-40302
```

现在数据库和模型已同步，你可以安全地开始更新模型了。

## 更新模型

你希望对模型进行几项更改。一旦完成，你将创建另一个迁移来同步数据库。

### 添加EntityBase

您的模型与其主键名称不一致，这是您需要更改的地方。您将把所有主键字段的名称改为`Id`，并将`Id`字段推入一个基类。首先，在`Models`文件夹中创建一个名为`Base`的新文件夹。添加一个名为`EntityBase.cs`的新类。将代码更新为以下内容（注意`using`语句）：

```csharp
using System.ComponentModel.DataAnnotations;
namespace AutoLotDAL.Models.Base
{
public class EntityBase
{
[Key]
public int Id { get; set; }
}
}
```

更新所有模型类以继承自`EntityBase`，移除主键字段，并更新`Order`类中的外键名称。我还使用`ForeignKey`数据注解更新了`Order`类上的导航属性。以下是更新后的`Order`类：

```csharp
public partial class Order : EntityBase
{
public int CustomerId { get; set; }
public int CarId { get; set; }
[ForeignKey(nameof(CustomerId))]
public virtual Customer Customer { get; set; }
[ForeignKey(nameof(CarId))]
public virtual Inventory Car { get; set; }
}
```

您还需要修复`MyDataInitializer`中的生成错误。

### 添加时间戳属性

另一个要做的更改是向数据库添加并发检查。为此，您将使用`Timestamp`数据注解向所有表添加一个`Timestamp`属性。将`EntityBase`类更新为以下内容：

```csharp
public class EntityBase
{
[Key]
public int Id { get; set; }
[Timestamp]
public byte[] Timestamp { get; set; }
}
```

`Timestamp`数据注解将该字段映射到SQL Server的`RowVersion`数据类型，在C#中表示为`byte[]`。此字段现在将参与并发检查，稍后将介绍。

### 更新信用风险类

最后，您将使用数据注解在`FirstName`和`LastName`属性上创建一个唯一索引。由于这是一个复合键，您还需要为索引指定一个名称以及索引中每列的顺序。在此示例中，索引名称为`IDX_CreditRisk_Name`，索引的列顺序为`LastName`，然后是`FirstName`，并且该索引创建为唯一索引。添加以下`using`语句：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
```

最后，将类更新为以下内容：

```csharp
public partial class CreditRisk : EntityBase
{
[StringLength(50)]
[Index("IDX_CreditRisk_Name",IsUnique = true,Order=2)]
public string FirstName { get; set; }
[StringLength(50)]
[Index("IDX_CreditRisk_Name", IsUnique = true, Order = 1)]
public string LastName { get; set; }
}
```

### 创建最终迁移

现在模型已更新，是时候为示例创建最终迁移了。在包管理器控制台中，输入以下内容：

```
Add-migration Final
```

这将在`Migrations`文件夹中创建一个名为`201707262025040_Final.cs`的附加文件。

如果现在运行迁移，您会遇到一些错误。毕竟，这个过程并不完美！您需要对`Up()`方法进行一些小的修改。将最后四行移到粗体所示的位置。

```csharp
public override void Up()
{
DropForeignKey("dbo.Orders", "CarId", "dbo.Inventory");
DropForeignKey("dbo.Orders", "CustId", "dbo.Customers");
RenameColumn(table: "dbo.Orders", name: "CustId", newName: "CustomerId");
RenameIndex(table: "dbo.Orders", name: "IX_CustId", newName: "IX_CustomerId");
DropPrimaryKey("dbo.Inventory");
DropPrimaryKey("dbo.Orders");
DropPrimaryKey("dbo.Customers");
DropPrimaryKey("dbo.CreditRisks");
DropColumn("dbo.Inventory", "CarId");
DropColumn("dbo.Orders", "OrderId");
DropColumn("dbo.Customers", "CustID");
DropColumn("dbo.CreditRisks", "CustID");
AddColumn("dbo.Inventory", "Id", c => c.Int(nullable: false, identity: true));
AddColumn("dbo.Orders", "Id", c => c.Int(nullable: false, identity: true));
AddColumn("dbo.Customers", "Id", c => c.Int(nullable: false, identity: true));
AddColumn("dbo.CreditRisks", "Id", c => c.Int(nullable: false, identity: true));
AddPrimaryKey("dbo.Inventory", "Id");
AddPrimaryKey("dbo.Orders", "Id");
AddPrimaryKey("dbo.Customers", "Id");
AddPrimaryKey("dbo.CreditRisks", "Id");
CreateIndex("dbo.CreditRisks", new[] { "LastName", "FirstName" }, unique: true, name: "IDX_CreditRisk_Name");
AddForeignKey("dbo.Orders", "CarId", "dbo.Inventory", "Id");
AddForeignKey("dbo.Orders", "CustomerId", "dbo.Customers", "Id", cascadeDelete: true);
//DropColumn("dbo.Inventory", "CarId");
//DropColumn("dbo.Orders", "OrderId");
//DropColumn("dbo.Customers", "CustID");
//DropColumn("dbo.CreditRisks", "CustID");
}
```

您还需要更新`Down()`方法，如下所示：

```csharp
public override void Down()
{
DropForeignKey("dbo.Orders", "CustomerId", "dbo.Customers");
DropForeignKey("dbo.Orders", "CarId", "dbo.Inventory");
DropPrimaryKey("dbo.CreditRisks");
DropPrimaryKey("dbo.Customers");
DropPrimaryKey("dbo.Orders");
DropPrimaryKey("dbo.Inventory");
DropColumn("dbo.CreditRisks", "Id");
DropColumn("dbo.Customers", "Id");
DropColumn("dbo.Orders", "Id");
DropColumn("dbo.Inventory", "Id");
AddColumn("dbo.CreditRisks", "CustID", c => c.Int(nullable: false, identity: true));
AddColumn("dbo.Customers", "CustID", c => c.Int(nullable: false, identity: true));
AddColumn("dbo.Orders", "OrderId", c => c.Int(nullable: false, identity: true));
AddColumn("dbo.Inventory", "CarId", c => c.Int(nullable: false, identity: true));
//DropForeignKey("dbo.Orders", "CustomerId", "dbo.Customers");
//DropForeignKey("dbo.Orders", "CarId", "dbo.Inventory");
DropIndex("dbo.CreditRisks", "IDX_CreditRisk_Name");
//DropPrimaryKey("dbo.CreditRisks");
//DropPrimaryKey("dbo.Customers");
//DropPrimaryKey("dbo.Orders");
//DropPrimaryKey("dbo.Inventory");
//DropColumn("dbo.CreditRisks", "Id");
//DropColumn("dbo.Customers", "Id");
//DropColumn("dbo.Orders", "Id");
//DropColumn("dbo.Inventory", "Id");
AddPrimaryKey("dbo.CreditRisks", "CustID");
AddPrimaryKey("dbo.Customers", "CustID");
AddPrimaryKey("dbo.Orders", "OrderId");
AddPrimaryKey("dbo.Inventory", "CarId");
RenameIndex(table: "dbo.Orders", name: "IX_CustomerId", newName: "IX_CustId");
RenameColumn(table: "dbo.Orders", name: "CustomerId", newName: "CustId");
AddForeignKey("dbo.Orders", "CustId", "dbo.Customers", "CustID", cascadeDelete: true);
AddForeignKey("dbo.Orders", "CarId", "dbo.Inventory", "CarId");
}
```

再次使用`包管理器控制台`更新数据库。最后一项任务是更新数据库。在`包管理器控制台`中键入`update-database`，您将收到一条消息，提示迁移已应用。

## 为数据库填充种子数据

将`MyDataInitializer`中的`Seed()`代码复制到`Configure`类的`Seed()`方法中。使用`包管理器控制台`再次更新数据库，`Seed()`方法将执行，用数据填充数据库。

## 添加存储库以实现代码重用

数据访问的常见设计模式是`存储库模式`。正如`Martin Fowler`所描述的，此模式的核心是在领域层和数据映射层之间进行中介。

注意