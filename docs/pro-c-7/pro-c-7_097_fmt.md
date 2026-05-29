# 使用数据初始化数据库

EF Core 缺少使用迁移来种子数据库的选项，也缺少删除和重新创建数据库的基类。幸运的是，可以手动轻松地重新创建此功能。首先在`AutoLotDAL_Core2`项目中创建一个名为`DataInitialization`的新文件夹。在此文件夹中，添加一个名为`MyDataInitializer.cs`的类。

将类设为`public`和`static`，并在文件顶部添加以下`using`语句：

```csharp
using System.Collections.Generic;
using AutoLotDAL_Core2.EF;
using AutoLotDAL_Core2.Models;
using Microsoft.EntityFrameworkCore;
```

## 种子数据库

种子数据库只是意味着在代码中创建记录，并使用标准的 EF 函数添加它们。添加`static InitializeData()`方法如下（后续讨论）：

```csharp
public static void InitializeData(AutoLotContext context)
{
var customers = new List
{
new Customer {FirstName = "Dave", LastName = "Brenner"},
new Customer {FirstName = "Matt", LastName = "Walton"},
new Customer {FirstName = "Steve", LastName = "Hagen"},
new Customer {FirstName = "Pat", LastName = "Walton"},
new Customer {FirstName = "Bad", LastName = "Customer"},
};
customers.ForEach(x => context.Customers.Add(x));
context.SaveChanges();
var cars = new List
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
context.Cars.AddRange(cars);
context.SaveChanges();
var orders = new List
{
new Order {Car = cars[0], Customer = customers[0]},
new Order {Car = cars[1], Customer = customers[1]},
new Order {Car = cars[2], Customer = customers[2]},
new Order {Car = cars[3], Customer = customers[3]},
};
orders.ForEach(x => context.Orders.Add(x));
context.SaveChanges();
context.CreditRisks.Add(
new CreditRisk
{
Id = customers[4].Id,
FirstName = customers[4].FirstName,
LastName = customers[4].LastName,
});
context.Database.OpenConnection();
try
{
var tableName = context.GetTableName(typeof(CreditRisk));
//在 2.0 中，必须将 .NET 字符串插值与 SQL 插值分开
var rawSqlString = $"SET IDENTITY_INSERT dbo.{tableName} ON;";
context.Database.ExecuteSqlCommand(rawSqlString);
context.SaveChanges();
rawSqlString = $"SET IDENTITY_INSERT dbo.{tableName} OFF";
context.Database.ExecuteSqlCommand(rawSqlString);
}
finally
{
context.Database.CloseConnection();
}
}
```

这与 EF 6 版本非常接近，只有几个显著的变化。首先，`DbSet<T>` 上不再有 `AddOrUpdate()` 方法，因此所有操作都是 `Add()` 或 `AddRange()`。其次是关于启用标识插入的语法。以下代码展示了如何将现有连接注册到一起执行多个命令的示例。这也可以通过事务来实现。

```csharp
context.Database.OpenConnection();
try
{
var tableName = context.GetTableName(typeof(CreditRisk));
//在 2.0 中，必须将 .NET 字符串插值与 SQL 插值分开
var rawSqlString = $"SET IDENTITY_INSERT dbo.{tableName} ON;";
context.Database.ExecuteSqlCommand(rawSqlString);
context.SaveChanges();
rawSqlString = $"SET IDENTITY_INSERT dbo.{tableName} OFF";
context.Database.ExecuteSqlCommand(rawSqlString);
}
finally
{
context.Database.CloseConnection();
}
```

最后一个变化是字符串插值对原始 SQL 命令的影响，接下来将介绍。

## 原始 SQL 查询中的字符串插值

EF Core 2.0 的新特性是，在使用 `FromSql()` 和 `ExecuteSqlCommand()` 时，将 C# 字符串插值与原始 SQL 查询的参数化相结合。在 EF 6 和 2.0 之前的 EF Core 中，以下语句是等效的（假设 `tableName` 的值为 `CreditRisk`）：

```csharp
context.Database.ExecuteSqlCommand($"SET IDENTITY_INSERT dbo.{tableName} ON;");
context.Database.ExecuteSqlCommand("SET IDENTITY_INSERT dbo.CreditRisk ON;");
```

在 EF Core 2 中，第一个查询会被转换为参数化查询，如下所示：

```sql
SET IDENTITY_INSERT dbo.@p0 ON
```

在大多数情况下，处理插值字符串的新方法更好。然而，在这种特定情况下并非如此，因此如果你不想要参数化查询，则必须将 C# 字符串插值移出原始 SQL 命令。

## 清除数据库并重置序列

除了加载数据库之外，在测试期间将数据库重置为其原始状态也很有帮助。这在 EF 6 中是通过 `DropCreateDatabaseAlways<T>` 基类完成的。在 EF Core 中，这需要手动完成。

要删除并重新创建数据库，上下文类的 `Database` 属性上提供了一些辅助方法。这些方法如表 32-2 所示。

**表 32-2.** 用于删除和创建数据库的 Database 辅助方法

| 方法 | 作用说明 |
| --- | --- |
| `EnsureDeleted` | 如果数据库存在则删除；如果不存在则不执行任何操作。 |
| `EnsureCreated` | 如果数据库不存在，则根据 `<context>ModelSnapshot` 代码创建数据库；如果存在则不执行任何操作。此方法与 `Migrate()` 互斥。 |

| `Migrate` | 如果数据库不存在，则创建数据库并执行所有迁移；如果存在，则应用任何缺失的迁移。此方法与 `EnsureCreated()` 互斥。 |

除非你在迁移中有特定的代码（例如，创建存储过程），否则 `EnsureCreated()` 和 `Migrate()` 会产生相同的状态，除了 `__EFMigrationsHistory` 表的填充。`EnsureCreated()` 方法从不运行迁移，因此不会填充该表。因此，如果你在调用 `EnsureCreated()` 后尝试运行迁移，它们将会失败，因为迁移中的对象已经存在。

要删除并创建数据库，请将以下静态方法添加到 `MyDataInitializer` 类中：

```csharp
public static void RecreateDatabase(AutoLotContext context)
{
    context.Database.EnsureDeleted();
    context.Database.Migrate();
}
```

你可能并不总是想要删除并创建数据库，因此接下来你将创建方法来删除现有数据并重置序列。添加以下代码来实现这一点：

```csharp
public static void ClearData(AutoLotContext context)
{
    ExecuteDeleteSql(context, "Orders");
    ExecuteDeleteSql(context, "Customers");
    ExecuteDeleteSql(context, "Inventory");
    ExecuteDeleteSql(context, "CreditRisks");
    ResetIdentity(context);
}
private static void ExecuteDeleteSql(AutoLotContext context, string tableName)
{
    //在 2.0 中，如果不传递参数，则必须分开字符串插值
    var rawSqlString = $"Delete from dbo.{tableName}";
    context.Database.ExecuteSqlCommand(rawSqlString);
}
private static void ResetIdentity(AutoLotContext context)
{
    var tables = new[] { "Inventory", "Orders", "Customers", "CreditRisks" };
    foreach (var itm in tables)
    {
        //在 2.0 中，如果不传递参数，则必须分开字符串插值
        var rawSqlString = $"DBCC CHECKIDENT (\"dbo.{itm}\", RESEED, -1);";
        context.Database.ExecuteSqlCommand(rawSqlString);
    }
}
```

这样就完成了数据初始化代码。

## 添加仓库以实现代码复用

EF Core 2.0 版本中的仓库与 EF 6 中的略有不同。它们被修改以利用 EF Core 2.0 的改进。首先，在 `AutoLotDAL_Core2` 项目中添加一个名为 `Repos` 的新文件夹。

### 添加 IRepo 接口

在 `Repos` 文件夹中添加一个名为 `IRepo.cs` 的新接口。将 `using` 语句更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Linq.Expressions;
```

完整的接口如下所示：

```csharp
public interface IRepo<T>
{
    int Add(T entity);
    int Add(IList<T> entities);
    int Update(T entity);
    int Update(IList<T> entities);
    int Delete(int id, byte[] timeStamp);
    int Delete(T entity);
    T GetOne(int? id);
    List<T> GetSome(Expression<Func<T, bool>> where);
    List<T> GetAll();
    List<T> GetAll(Expression<Func<T, object>> orderBy, bool ascending);
    List<T> ExecuteQuery(string sql);
    List<T> ExecuteQuery(string sql, object[] sqlParametersObjects);
}
```

在本版本中，`Add()`/`AddRange()` 和 `Update()`/`UpdateRange()` 方法已分别转换为仅使用带有重载的 `Add()` 和 `Update()`。新增了一个 `GetSome()` 方法，它接受一个用于 `where` 子句的表达式，并且 `GetAll()` 有一个接受排序表达式的重载。

要查看这些方法的具体使用，可以像这样调用它们：

```
return GetSome(x=>x.Color == "Pink");
return GetAll(x=>x.PetName,true);
```

### 添加 `BaseRepo`

接下来，在 `Repos` 目录中添加另一个名为 `BaseRepo` 的类。这个类将实现 `IRepo` 接口，并为特定类型的仓库提供核心功能。将 `using` 语句更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using AutoLotDAL_Core2.EF;
using AutoLotDAL_Core2.Models.Base;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;
```

将类设为公共泛型类，实现 `IRepo` 和 `IDisposable`，并将泛型类型限制为 `EntityBase` 的子类，如下所示：

```csharp
public class BaseRepo<T> : IDisposable, IRepo<T> where T : EntityBase, new()
```

添加两个 `private readonly` 变量来保存上下文和 `DbSet<T>`，并添加一个受保护字段以向任何子类公开上下文。

```csharp
private readonly DbSet<T> _table;
private readonly AutoLotContext _db;
protected AutoLotContext Context => _db;
```

需要更新构造函数。添加一个新的构造函数，它接受一个 `AutoLotContext` 实例，以利用 ASP.NET Core 中的依赖注入功能。无参构造函数将链接到接受上下文实例的版本。`Dispose()` 方法与 EF 6 版本相同。将以下代码添加到类中：

```csharp
public BaseRepo() : this(new AutoLotContext())
{
}
public BaseRepo(AutoLotContext context)
{
    _db = context;
    _table = _db.Set<T>();
}
public void Dispose()
{
    _db?.Dispose();
}
```

`Add()` 方法与 EF 6 版本类似，只是在本版本中，我选择仅使用带有重载的 `Add()`。但底层功能是相同的。

```csharp
public int Add(T entity)
{
    _table.Add(entity);
    return SaveChanges();
}
public int Add(IList<T> entities)
{
    _table.AddRange(entities);
    return SaveChanges();
}
```

`Update()` 方法有所改变，因为 EF Core 添加了 `Update()` 和 `UpdateRange()` 方法。无需再将 `EntityState` 更改为 `EntityState.Modified`，只需在 `DbSet<T>` 上调用 `Update()`/`UpdateRange()` 即可。

```csharp
public int Update(T entity)
{
    _table.Update(entity);
    return SaveChanges();
}
public int Update(IList<T> entities)
{
    _table.UpdateRange(entities);
    return SaveChanges();
}
```

`Delete()`、`GetOne()` 和空的 `GetAll()` 方法与 EF 6 版本相同。

```
# 基础仓库方法

```csharp
public int Delete(int id, byte[] timeStamp)
{
    _db.Entry(new T() {Id = id, Timestamp = timeStamp}).State = EntityState.Deleted;
    return SaveChanges();
}
public int Delete(T entity)
{
    _db.Entry(entity).State = EntityState.Deleted;
    return SaveChanges();
}
public T GetOne(int? id) => _table.Find(id);
public virtual List GetAll() => _table.ToList();
```

更新后的 `GetAll()` 和新的 `GetSome()` 方法使用表达式来优化查询。`GetAll()` 方法根据 `ascending` 参数的值改变排序方向。

```csharp
public List GetAll(Expression> orderBy, bool ascending)
    => (ascending? _table.OrderBy(orderBy) : _table.OrderByDescending(orderBy)).ToList();
public List GetSome(Expression> where)
    => _table.Where(where).ToList();
```

其余方法将在接下来的章节中介绍。

## 使用 `FromSql()` 检索记录

EF Core 引入了一种用于处理原始 SQL 查询的新方法。目前，`FromSql()` 方法只能填充上下文的 `DbSet<T>` 属性。有一个待办事项允许临时类填充，但尚未确定时间表。这并不意味着该类需要映射到数据库表；它只需要作为 `DbSet<T>` 存在于上下文中。您可以向上下文添加一个未映射的属性，如下所示，并将其与 `FromSql()` 一起使用：

```csharp
[NotMapped]
public DbSet ViewModels {get;set;}
```

查询列必须与模型上的映射列匹配，必须返回所有列，并且不能返回相关数据（来自初始查询）。`FromSql()` 的一大优点是可以在调用之上添加 LINQ 查询。例如，如果您想返回所有 `Inventory` 记录以及相关的 `Order` 和 `Customer` 记录，可以编写以下代码：

```csharp
return Context.Cars.FromSql("SELECT * FROM Inventory").Include(x => x.Orders).ThenInclude(x => x.Customer).ToList();
```

这也演示了新的 `ThenInclude()` 方法，用于在 `Include()` 之后拉取相关数据。

> `注意`
> 正如我在第 22 章中所述，您应该非常小心地对数据存储运行原始 SQL 字符串，特别是当字符串接受用户输入时。这样做会使您的应用程序容易受到 SQL 注入攻击。本书不涉及安全性，但我确实想指出运行原始 SQL 语句的危险。

## 实现 `SaveChanges()` 辅助方法

最后一个方法包装了上下文的 `SaveChanges()` 方法。`DbContext` 上 `SaveChanges()` 方法的异常处理程序只是存根。在生产应用程序中，您需要相应地处理任何异常。

```csharp
internal int SaveChanges()
{
    try
    {
        return _db.SaveChanges();
    }
    catch (DbUpdateConcurrencyException ex)
    {
        //Thrown when there is a concurrency error
        //for now, just rethrow the exception
        throw;
    }
    catch (RetryLimitExceededException ex)
    {
        //Thrown when max retries have been hit
        //Examine the inner exception(s) for additional details
        //for now, just rethrow the exception
        throw;
    }
    catch (DbUpdateException ex)
    {
        //Thrown when database update fails
        //Examine the inner exception(s) for additional
        //details and affected objects
        //for now, just rethrow the exception
        throw;
    }
    catch (Exception ex)
    {
        //some other exception happened and should be handled
        throw;
    }
}
```

> `注意`
> 从性能角度来看，创建 `DbContext` 的新实例可能是一个昂贵的操作。ASP.NET Core 2 和 EF Core 2 已添加对上下文池的支持，您将在第 33 章中看到。

## 创建 `InventoryRepo`

要构建的最后一个仓库是 `InventoryRepo`。它处理 `Inventory` 表上基础仓库未涵盖的特定工作。您还需要创建一个 `IInventoryRepo` 接口，以便为 ASP.NET Core 依赖注入做好准备。

在 `Repos` 目录中添加一个名为 `IInventoryRepo.cs` 的新接口，并将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using AutoLotDAL_Core2.Models;
namespace AutoLotDAL_Core2.Repos
{
    public interface IInventoryRepo : IRepo
    {
        List Search(string searchString);
        List GetPinkCars();
        List GetRelatedData();
    }
}
```

接下来，在 `Repos` 目录中添加一个名为 `InventoryRepo.cs` 的新类。将以下 `using` 语句添加到文件顶部：

```csharp
using System.Collections.Generic;
using System.Linq;
using AutoLotDAL_Core2.EF;
using AutoLotDAL_Core2.Models;
using Microsoft.EntityFrameworkCore;
using static Microsoft.EntityFrameworkCore.EF;
```

将类设为公共类，继承自 `BaseRepo<Inventory>`，并实现 `IInventoryRepo`，如下所示：

```csharp
public class InventoryRepo : BaseRepo, IInventoryRepo
```

### 添加构造函数

添加一个以`AutoLotContext`为参数的构造函数，并将其链接到基类构造函数。这将由 ASP.NET Core 中的 DI 框架使用，以使用其中一个池化的`AutoLotContext`实例来创建仓库。

```csharp
public InventoryRepo(AutoLotContext context) : base(context)
{
}
```

添加`GetAll()`重写方法和`GetPinkCars()`方法，这两个方法都已讨论过。

```csharp
public override List GetAll() => GetAll(x => x.PetName, true).ToList();
public List GetPinkCars() => GetSome(x => x.Color == "Pink");
```