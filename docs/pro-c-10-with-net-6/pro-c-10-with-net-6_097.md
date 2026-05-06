# CreditRisk 仓库



打开`CreditRiskRepo.cs`文件，将类改为`public`，继承自`BaseRepo<CreditRisk>`，实现`ICreditRiskRepo`，并添加两个必需的构造函数。

```csharp
namespace AutoLot.Dal.Repos;

public class CreditRiskRepo : BaseRepo<CreditRisk>, ICreditRiskRepo
{
    public CreditRiskRepo(ApplicationDbContext context) : base(context)
    {
    }

    internal CreditRiskRepo(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

## CustomerOrderViewModel 仓库

打开`CustomerOrderViewModelRepo.cs`文件，将类改为`public`，继承自`BaseViewRepo<CreditRisk>`，实现`ICreditRiskRepo`，并添加两个必需的构造函数。

```csharp
namespace AutoLot.Dal.Repos;

public class CustomerOrderViewModelRepo
    : BaseViewRepo<CustomerOrderViewModel>, ICustomerOrderViewModelRepo
{
    public CustomerOrderViewModelRepo(ApplicationDbContext context) : base(context)
    {
    }

    internal CustomerOrderViewModelRepo(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

## Customer 仓库

打开`CustomerRepo.cs`文件，将类改为`public`，继承自`BaseRepo<Customer>`，实现`ICustomerRepo`，并添加两个必需的构造函数。

```csharp
namespace AutoLot.Dal.Repos;

public class CustomerRepo : BaseRepo<Customer>, ICustomerRepo
{
    public CustomerRepo(ApplicationDbContext context)
        : base(context)
    {
    }

    internal CustomerRepo(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

最后一步是添加一个方法，该方法返回所有按`LastName`排序的客户记录及其订单。将以下方法添加到类中：

```csharp
public override IEnumerable<Customer> GetAll()
    => Table
        .Include(c => c.Orders)
        .OrderBy(o => o.PersonInformation.LastName);
```

## Driver 仓库

打开`DriverRepo.cs`文件，将类改为`public`，继承自`BaseRepo<Driver>`，实现`IDriverRepo`，并添加两个构造函数。

```csharp
namespace AutoLot.Dal.Repos;

public class DriverRepo : BaseRepo<Driver>, IDriverRepo
{
    public DriverRepo(ApplicationDbContext context) : base(context)
    {
    }

    internal DriverRepo(DbContextOptions<ApplicationDbContext> options) : base(options)
    {
    }

    //remaining implementation code goes here
}
```

接下来，创建一个内部方法，该方法包含按`PersonInformation`所属类的`LastName`和`FirstName`属性排序。注意返回类型是`IOrderedQueryable<Driver>`。此方法将被公共函数使用：

```csharp
internal IOrderedQueryable<Driver> BuildQuery()
    => Table
        .OrderBy(m => m.PersonInformation.LastName)
        .ThenBy(f => f.PersonInformation.FirstName);
```

重写`GetAll()`和`GetAllIgnoreQueryFilters()`方法以使用内部方法：

```csharp
public override IEnumerable<Driver> GetAll() => BuildQuery();

public override IEnumerable<Driver> GetAllIgnoreQueryFilters()
    => BuildQuery().IgnoreQueryFilters();
```

## Make 仓库

打开`MakeRepo.cs`类，将类改为`public`，继承自`TemporalTableBaseRepo<Make>`，实现`IMakeRepo`，并添加两个必需的构造函数。

```csharp
namespace AutoLot.Dal.Repos;

public class MakeRepo : TemporalTableBaseRepo<Make>, IMakeRepo
{
    public MakeRepo(ApplicationDbContext context)
        : base(context)
    {
    }

    internal MakeRepo(
        DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

接下来，创建一个内部方法，该方法包含按`Name`属性排序。注意返回类型是`IOrderedQueryable<Make>`：

```csharp
internal IOrderedQueryable<Make> BuildQuery()
    => Table.OrderBy(m => m.Name);
```

最后要重写的方法是`GetAll()`和`GetAllIgnoreQueryFilters()`，按名称对`Make`值进行排序。

```csharp
public override IEnumerable<Make> GetAll() => BuildQuery();

public override IEnumerable<Make> GetAllIgnoreQueryFilters()
    => BuildQuery().IgnoreQueryFilters();
```

## Order 仓库

打开`OrderRepo.cs`类，将类改为`public`，继承自`TemporalTableBaseRepo<Order>`，实现`IOrderRepo`，并添加两个构造函数：

```csharp
namespace AutoLot.Dal.Repos;
```



##### 排版后的内容

**public** class `OrderRepo` **: `TemporalTableBaseRepo<Order>`, `IOrderRepo`**
```
{
    public OrderRepo(ApplicationDbContext context)
        : base(context)
    {
    }

    internal OrderRepo(
        DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

## 无线电仓库

打开 `RadioRepo.cs` 文件，将类改为 public，继承自 `TemporalTableBaseRepo<CreditRisk>`，实现 `ICreditRiskRepo`，并添加两个必需的构造函数。

```
namespace AutoLot.Dal.Repos;

public class RadioRepo : TemporalTableBaseRepo<Radio>, IRadioRepo
{
    public RadioRepo(ApplicationDbContext context) : base(context)
    {
    }

    internal RadioRepo(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

至此，所有仓库已完成。下一节将创建用于删除、创建、填充和清理数据库的代码。

## 更新 `GlobalUsings.cs` 文件

需要将新的仓库命名空间添加到 `AutoLot.Dal` 项目中的 `GlobalUsings.cs` 文件中。

将以下全局 using 语句添加到该文件中：

```
//AutoLot.Dal
global using AutoLot.Dal.Repos.Base;
global using AutoLot.Dal.Repos.Interfaces;
```

## 编程式数据库与迁移处理

`DbContext` 的 `Database` 属性提供了用于删除和创建数据库以及运行所有迁移的编程方法。表 23-1 描述了与这些操作相关的方法。

**表 23-1.** 以编程方式处理数据库

| `Database` 的成员 | 含义 |
|---|---|
| `EnsureDeleted()` | 如果数据库存在则删除。如果不存在则不执行任何操作。 |
| `EnsureCreated()` | 如果数据库不存在则创建。如果已存在则不执行任何操作。根据 `DbSet<T>` 属性可访问的类创建表和列。不应用任何迁移。**注意：** 此方法不应与迁移一起使用。 |
| `Migrate()` | 如果数据库不存在则创建。将所有迁移应用到数据库。 |

如表中所述，`EnsureCreated()` 方法会在数据库不存在时创建它，然后根据实体模型创建表、列和索引。它不会应用任何迁移。如果你正在使用迁移（就像我们这样），那么在操作数据库时会出现错误，并且你需要欺骗 EF Core（就像我们之前做的那样）使其相信迁移已经应用。你还需要手动将任何自定义 SQL 对象应用到数据库。当你使用迁移时，请始终使用 `Migrate()` 方法以编程方式创建数据库，而不是 `EnsureCreated()` 方法。

## 删除、创建和清理数据库

在开发过程中，删除并重新创建开发数据库，然后用示例数据填充它可能会很有用。这创建了一个稳定且可预测的数据库设置，在测试（手动或自动）时非常有用。在 `AutoLot.Dal` 项目中创建一个名为 `Initialization` 的新文件夹。在此文件夹中，创建一个名为 `SampleDataInitializer.cs` 的新类。将类设为 public 和 static，如下所示：

```
namespace AutoLot.Dal.Initialization;

public static class SampleDataInitializer
{
    //实现代码放在这里
}
```

创建一个名为 `DropAndCreateDatabase` 的方法，该方法接受一个 `ApplicationDbContext` 实例作为唯一参数。此方法使用 `ApplicationDbContext` 的 `Database` 属性先删除数据库（使用 `EnsureDeleted()` 方法），然后创建数据库（使用 `Migrate()` 方法）。

```
internal static void DropAndCreateDatabase(ApplicationDbContext context)
{
    context.Database.EnsureDeleted();
    context.Database.Migrate();
}
```

**注意：** 当你使用本地数据库（例如，在 Docker 容器中、本地驱动器上等）时，此过程效果很好。但在使用 SQL Azure 时无效，因为 EF Core 命令无法创建 SQL Azure 数据库实例。如果你使用的是 SQL Azure，请改用下面详细介绍的 `ClearData()` 方法。



