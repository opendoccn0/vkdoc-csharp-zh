# 4. 完成数据访问层

上一章介绍了如何使用 EF Core 迁移构建 `StoreContext` 类、C# 实体、数据库、表、视图、存储过程和用户定义函数。本章将完成 SpyStore 应用程序的数据访问层。

第一部分介绍如何使用 Entity Framework Core 创建、读取、更新和删除数据库记录。

存储库用于减少（或消除）重复代码并集中处理横切关注点，例如错误处理。为数据访问层中的每个实体创建了一组存储库及其各自的接口。

最后，使用自定义数据初始化代码将示例数据添加到应用程序中。

## 使用 EF Core 进行 CRUD 操作

`DbQuery<T>` 和 `DbSet<T>` 集合类型具有从数据库读取数据的方法。`DbSet<T>` 集合类型还具有用于创建、更新和删除数据库记录的额外方法。

### 注意

`StoreContext` 包含许多与 `DbSet<T>` 类相同的方法。我更倾向于使用 `DbSet<T>` 属性上的方法，这样其他开发人员就能一目了然地理解意图。

本节中的示例可从本书的仓库下载。它们位于第 4 章的 `SpyStore.Dal.Tests` 项目的 `CrudTests` 文件夹中。这些示例以 xUnit 测试的形式编写。如果你不熟悉 xUnit 和测试项目，单元测试和集成测试将在第 8 章中介绍。

### 创建记录

当一个新的实体被添加到 `DbSet<T>` 时，其状态会被设置为 `Added`。当执行 `SaveChanges` 时，`ChangeTracker` 会报告所有状态为 `Added` 的实体，然后 EF Core（连同数据库提供程序）会生成相应的 SQL 语句来插入记录。接着，会查询服务器生成的值，以便在实体上设置这些值。代码清单 4-1 展示了一个包含 C# 代码和生成的 SQL 的示例。

```
StoreContext _context = new StoreContextFactory().CreateDbContext(null);
var cat = new Category {CategoryName = "CatName"};
_context.Categories.Add(cat);
_context.SaveChanges();
--生成的 SQL 示例
SET NOCOUNT ON;
INSERT INTO [Store].[Categories] ([CategoryName])
VALUES (@p0);
--获取服务器计算的值
SELECT [Id], [TimeStamp]
FROM [Store].[Categories]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',N'@p0 nvarchar(50)',@p0=N'CatName'
代码清单 4-1
添加单个类别记录
```

要在单个事务中插入多条记录，请使用 `AddRange` 方法并传入一个 `IEnumerable<T>`，如代码清单 4-2 所示。

```
StoreContext _context = new StoreContextFactory().CreateDbContext(null);
var cats = new List
{
new Category {CategoryName = "Cat1Name"},
new Category {CategoryName = "Cat2Name"},
new Category {CategoryName = "Cat3Name"},
};
_context.Categories.AddRange(cats);
_context.SaveChanges();
代码清单 4-2
添加类别记录列表
```

#### 实体状态

当创建一个实体但尚未将其添加到 `DbSet<T>` 属性时，`EntityState` 被设置为 `Detached`。一旦新实体被添加到 `DbSet<T>`，`EntityState` 就被设置为 `Added`。当 `SaveChanges` 成功执行后，`EntityState` 被设置为 `Unchanged`。

#### 服务器端计算列

那些值由服务器端设置的数据库列，例如序列、时间戳和计算列，不应使用 C# 设置其值。当实体成功保存到数据库时，EF Core 会在调用 `SaveChanges` 的过程中填充实体的服务器端计算属性。

与其他所有 C# 类属性一样，当创建新实例时，标记为服务器生成的列会将其初始值设置为 C# 的默认值（例如，数值类型为 0（零），`byte[]` 为 `null`）。当一个实例被添加到 `DbSet<T>` 时，如果主键是服务器生成的（例如 `int` 和 `sequence`），则该值会被设置为一个负数，该负数在 `DbSet<T>` 中所有其他已添加的实体中是唯一的。一旦实体成功保存，这个负值就会被替换为数据库生成的值。

将值设置为唯一的负整数，使得 EF Core 能够在设置真正的、唯一的主键值之前跟踪对象图。这将在下一节中介绍。

#### 添加对象图

当向数据库添加实体时，可以在同一次调用中添加子记录，而无需专门将它们添加到各自的 `DbSet<T>` 中。例如，创建一个新的 `Category` 实体；然后将子 `Product` 记录添加到 `Category` 的 `Products` 属性中。当 `Category` 实体被添加到 `DbSet<Category>` 属性时，EF Core 会自动开始跟踪子 `Product` 记录，而无需显式地将它们添加到 `DbSet<Product>` 属性中。执行 `SaveChanges` 会同时保存 `Category` 和 `Products`。代码清单 4-3 对代码清单 4-1 进行了更新，添加了一个 Product 实体。

```
var prod = new Product
{
CurrentPrice = 12.99M,
UnitCost = 10.99M,
UnitsInStock = 5,
};
var cat = new Category { CategoryName = "CatName"};
cat.Products.Add(prod);
_context.Categories.Add(cat);
_context.SaveChanges();
代码清单 4-3
添加对象图
```

在添加对象图时，必须使用根实体的导航属性，而不是子实体的导航属性。这种自上而下的导航方式可以防止递归问题。

在上一个代码清单中，必须将 `Product` 添加到 `Category` 的 `Products` 属性中才能保存。如果将 `Category` 实例添加到 `Product` 实例的 `CategoryNavigation` 属性中，则 `Products` 记录不会被添加到数据库中。

### 读取记录

从数据库数据创建实体实例通常涉及对 `DbSet<T>` 或 `DbQuery<T>` 属性执行 LINQ 语句。LINQ 语句会被转换为 SQL，并从数据库中读取相应的数据。也可以使用 `FromSql` 方法和原始 SQL 字符串来加载数据。加载到 `DbSet<T>` 集合中的实体默认会被添加到 ChangeTracker 中，但也可以在不跟踪的情况下添加（稍后介绍）。加载到 `DbQuery<T>` 集合中的数据永远不会被跟踪。

如果相关实体已经加载到 `DbSet<T>` 中，EF Core 会沿着导航属性连接新实例。例如，如果将 `Products` 加载到 `DbSet<Product>` 集合中，然后将相关的 `Categories` 加载到同一个 `StoreContext` 实例的 `DbSet<Category>` 中，那么 `Category.Products` 导航属性将返回相关的 Product 实体，而无需重新查询数据库。

#### 实体状态

当通过从数据库读取数据来创建实体时，`EntityState` 被设置为 `Unchanged`。

#### LINQ 查询

`DbSet<T>` 和 `DbQuery<T>` 集合类型实现了（除其他接口外）`IQueryable<T>` 和 `IEnumerable<T>`。这使得可以使用 C# LINQ 命令来创建查询，以从数据库中获取数据。虽然所有 C# LINQ 语句都可以与 `DbSet<T>` 和 `DbQuery<T>` 集合类型一起使用，但某些 LINQ 语句可能不被数据库提供程序支持。不支持的 LINQ 语句无法转换为数据库提供程序的语言，并且会在客户端执行。客户端执行会导致引发客户端评估警告。在 `StoreContext` 上设置的选项会将此警告转换为异常。

### 注意

这不是一个完整的 LINQ 参考，仅提供几个示例。有关更多 LINQ 查询示例，微软已在 [`https://code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b`](https://code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b) 发布了 101 个 LINQ 示例。

##### LINQ 执行

当使用 LINQ 查询数据库以获取实体列表时，查询不会立即执行，直到对查询进行迭代、将其转换为 `List<T>` 或绑定到列表控件（如数据网格）时才会执行。对于单条记录查询，当在 LINQ 语句中添加单条记录调用时，该语句会被执行。

### 获取所有记录

要获取表中的所有记录，直接使用 `DbSet<T>` 属性即可。代码清单 4-4 展示了一个从数据库中获取所有 `Product` 记录的示例。

```
//尚未执行
var products = Context.Products;
//执行发生
var productList = products.ToList();
//所有函数现在都是 LINQ to Objects
var count = productList.Count();
//代码清单 4-4
//返回所有产品记录
```

### 检索单条记录

使用查询仅返回单条记录主要有两种方法：`First` 和 `Single`。两者都返回符合查询条件的第一条记录（基于排序语句，若未指定排序则按数据库顺序）。使用 `Single` 时，如果存在多条匹配查询的记录，则会抛出异常。当调用 `First` 或 `Single` 方法时，会立即执行查询。

如果找不到匹配查询的记录，`First`/`Single` 方法会抛出异常。这些方法还有额外的变体，包括 `FirstOrDefault` 和 `SingleOrDefault`。当使用 `-OrDefault` 版本时，如果查询未返回任何数据，则会返回该类型的默认值。

### 筛选和排序记录

`Where` 方法用于从 `DbSet<T>` 中筛选记录。可以流畅地链式调用多个 `Where` 方法来动态构建查询。链式调用的 `Where` 方法始终以 *and* 子句的形式组合。

`OrderBy` 和 `OrderByDescending` 方法分别设置查询的升序和降序排序。如果需要后续排序，请使用 `ThenBy` 和 `ThenByDescending` 方法。筛选和排序如代码清单 4-5 所示。

```
var query = Context.Products.Where(x=>x.CurrentPrice > 10);
//添加另一个 where 子句
query = query.Where(x => x.CurrentPrice  x.CurrentPrice)
.ThenByDescending(x => x.Details.ModelName);
//执行查询
var productList = query.ToList();
//代码清单 4-5
//使用 LINQ 进行筛选和排序
```

#### 映射的 SQL Server 函数

映射的 SQL Server 函数可以在 LINQ `Where` 方法中使用，并在服务器端执行。上一章映射的 `GetOrderTotal` 函数可以如下使用：

```
Context.Orders
.Where(x=>x.OrderTotal > StoreContext.GetOrderTotal(4))
.ToList();
```

此 LINQ 查询生成的用于执行的 SQL 类似于以下内容：

```
SELECT [x].[Id], [x].[CustomerId], [x].[OrderDate], [x].[OrderTotal],
[x].[ShipDate], [x].[TimeStamp]
FROM [Store].[Orders] AS [x]
WHERE [x].[OrderTotal] > [Store].GetOrderTotal)
```

### 预先加载相关数据

通过导航属性关联的实体可以使用预先加载在一次查询中实例化。`Include` 和 `ThenInclude` 方法在查询中创建表之间的联接。`Include` 作用于主体实体（`DbSet<T>`），而 `ThenInclude` 方法将前一个 `Include` 中的实体作为主体实体。代码清单 4-6 展示了使用 `Include` 和 `ThenInclude` 方法的示例。

```
var cats = Context.Categories
.Include(x=>x.Products)
.ThenInclude(x=>x.ShoppingCartRecords)
.ToList();
//代码清单 4-6
//查询类别、产品和购物车记录
```

执行上述代码清单时，SQL Server LINQ 翻译引擎会创建一个类似于代码清单 4-7 中的查询。

```
exec sp_executesql N'SELECT [x1].[Id], [x1].[CustomerId], [x1].[DateCreated], [x1].[LineItemTotal], [x1].[ProductId], [x1].[Quantity], [x1].[TimeStamp]
FROM [Store].[ShoppingCartRecords] AS [x1]
INNER JOIN (
SELECT DISTINCT [x.Products0].[Id], [t0].[Id] AS [Id0]
FROM [Store].[Products] AS [x.Products0]
INNER JOIN (
SELECT [x2].[Id]
FROM [Store].[Categories] AS [x2]
) AS [t0] ON [x.Products0].[CategoryId] = [t0].[Id]
) AS [t1] ON [x1].[ProductId] = [t1].[Id]
//代码清单 4-7
//LINQ 翻译引擎生成的查询
```

### 显式加载相关数据

如果在加载主体实体后需要选择性地加载相关数据，可以通过后续的数据库调用从数据库中检索相关实体。这通过在派生的 `DbContext` 上使用 `Entry` 方法来触发。当加载一对多关系中“多”端的实体时，请对 `Entry` 结果使用 `Collection` 方法。要加载一对多关系中“一”端的实体（或在一对一关系中），请使用 `Reference` 方法。代码清单 4-8 展示了加载相关数据的两种选项。

```
//获取一个 Category 实例
var cat = Context.Categories.ToList()[0];
//获取相关的 Products
Context.Entry(cat).Collection(c=>c.Products).Load();
//获取一个 Product 实例
var prod = Context.Products.ToList()[0];
//获取相关的 Category
Context.Entry(prod).Reference(c=>c.CategoryNavigation).Load();
//代码清单 4-8
//显式加载数据
```

当调用 `Load` 方法时，会执行数据库操作。

### 禁用全局查询筛选器

要禁用全局查询筛选器，请将 `IgnoreQueryFilters` 方法添加到 LINQ 查询中。这会禁用查询中所有实体上的所有筛选器。如果需要某些筛选器，则必须使用 `Where` 方法重新应用它们。

`Order` 实体有一个全局查询筛选器，它会向每个查询添加 `Where Customer Id = x`，其中 x 是 `StoreContext` 上的一个属性。通过调用以下代码执行的 SQL 包含了该筛选器：

```
Context.CustomerId = 1;
Context.Orders.ToList();
```

并生成类似于以下的 SQL：

```
SELECT [x].[Id], [x].[CustomerId], [x].[OrderDate], [x].[OrderTotal],
[x].[ShipDate], [x].[TimeStamp]
FROM [Store].[Orders] AS [x]
WHERE [x].[CustomerId] = 1
```

### 注意

所有值都作为参数执行。为了便于阅读，SQL 代码清单已简化。

在以下代码中禁用了查询筛选器：

```
Context.Categories.IgnoreQueryFilters().ToList();
```

并生成以下 SQL：

```
SELECT [o].[Id], [o].[CustomerId], [o].[OrderDate], [o].[OrderTotal],
[o].[ShipDate], [o].[TimeStamp]
FROM [Store].[Orders] AS [o]
```

#### 非跟踪查询

默认情况下，通过 LINQ 或 `FromSql` 方法调用从数据库实例化的实体会被添加到 `ChangeTracker` 中。如果数据以只读方式使用，将实体排除在 `ChangeTracker` 之外可以带来轻微的性能提升。要禁用跟踪，请将 `AsNoTracking` 方法添加到 LINQ 语句中，如下所示：

```
context.Categories.AsNoTracking().ToList();
```

## EF Core 数据操作

要在派生的 `DbContext` 级别禁用跟踪，请在 `ChangeTracker` 上设置 `QueryTrackingBehavior`，如下所示：

```csharp
context.ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
```

### 使用 LINQ 的 SQL 查询

如果特定查询的 LINQ 语句过于复杂，或者测试显示性能不理想，可以使用 `DbSet<T>` 或 `DbQuery<T>` 集合类型的 `FromSql` 方法，通过原始 SQL 语句检索数据。SQL 语句可以是 T-SQL select 语句、存储过程或表值函数。如果查询是开放式查询（不带终止分号的 T-SQL 语句），则可以向 `FromSql` 方法添加额外的 LINQ 语句，并且所有代码都在服务器端执行。代码清单 4-9 展示了使用 `DbSet<T>` 和 `DbQuery<T>` 类型的 `FromSql` 示例。

```csharp
var products = Context
    .Products
    .FromSql("Select * from Store.Products")
    .OrderBy(x => x.Details.ModelName)
    .ToList();
var details = Context.OrderDetailWithProductInfos
    .FromSql("SELECT * FROM Store.OrderDetailWithProductInfo")
    .OrderBy(x => x.ModelName)
    .ToList();
// 代码清单 4-9
// 使用 FromSql 加载数据
```

使用 `FromSql` 方法时有一些规则。SQL 语句返回的列必须与模型上映射的列匹配，必须返回所有列，并且不能返回相关数据。

对于开放式查询，可以使用额外的 LINQ 方法加载相关数据。例如，要返回所有 `Category` 记录及其相关的 `Product` 记录，请执行以下代码：

```csharp
// 获取相关数据
var categories = Context.Categories
    .FromSql("Select * from Store.Categories")
    .Include(x => x.Products)
    .OrderBy(x => x.Products)
    .ToList();
```

## 更新记录

当被跟踪的实体修改其状态并设置为 `Modified` 时，`ChangeTracker` 和 EF Core（以及数据库提供程序）会在执行 `SaveChanges` 方法时创建相应的 SQL 语句来更新记录。然后，会查询服务器生成的值以设置实体上的值。清单 4-10 展示了一个包含 C# 代码和生成的 SQL 的示例。它展示了更新 `Category` 类并将更改持久化到数据库的代码，随后是 LINQ 转换引擎生成的 SQL 查询。

```csharp
// C# 示例
var cat = Context.Categories.First();
cat.CategoryName = "Changed";
Context.SaveChanges();
```

```sql
-- 生成的 SQL
exec sp_executesql N'SET NOCOUNT ON;
UPDATE [Store].[Categories] SET [CategoryName] = @p0
WHERE [Id] = @p1 AND [TimeStamp] = @p2;
-- 检索服务器生成的值
SELECT [TimeStamp]
FROM [Store].[Categories]
WHERE @@ROWCOUNT = 1 AND [Id] = @p1;',
N'@p1 int, @p0 nvarchar(50), @p2 varbinary(8)',
@p1=103, @p0=N'Changed', @p2=0x0000000000004655
-- 清单 4-10
-- 更新 Category 实体并将更改保存到数据库
```

### 实体状态

当被跟踪的实体被编辑时，`EntityState` 会被设置为 `Modified`。在更改成功保存后，状态会恢复为 `UnChanged`。

### 并发检查

当实体定义了 `Timestamp` 属性时，在将更改持久化到数据库时，该属性的值会用于 `where` 子句中。清单 4-10 的相关部分在此处展示，其中并发检查部分以粗体显示：

```sql
UPDATE [Store].[Categories] SET [CategoryName] = @p0
WHERE [Id] = @p1 AND [TimeStamp] = @p2;
```

`ChangeTracker` 会将受影响的记录数（由 SQL Server 返回）与 `ChangeTracker` 标记为 `Modified` 的记录数进行比较。如果这两个数字不相等，EF Core 将抛出 `DbUpdateConcurrencyException` 异常。此异常提供了对未能更新其原始属性值（当实体从数据库加载时）的实体以及当前实体值的访问。清单 4-11 展示了一个示例，演示如何创建并发异常、捕获它，并使用条目获取原始值、当前值以及当前存储在数据库中的值。最后一组值需要另一次数据库调用。

```csharp
var cat1 = context1.Categories.First();
var cat2 = context2.Categories.First();
cat1.CategoryName = "First In";
context1.SaveChanges();
cat2.CategoryName = "Last in";
try
{
    context2.SaveChanges();
}
catch (DbUpdateConcurrencyException ex)
{
    var entry = ex.Entries[0];
    PropertyValues originalProps = entry.OriginalValues;
    PropertyValues currentProps = entry.CurrentValues;
    // 这需要另一次数据库调用
    PropertyValues databaseProps = entry.GetDatabaseValues();
}
// 清单 4-11
// 并发异常示例
```

## 删除记录

当从 `DbSet<T>` 中移除被跟踪的实体时，其状态会被设置为 `Deleted`。当执行 `SaveChanges` 时，`ChangeTracker` 会报告所有状态为 `Deleted` 的实体，EF Core（以及数据库提供程序）会创建相应的 SQL 语句来删除记录。清单 4-12 展示了一个示例。

```csharp
var cat = Context.Categories.First();
Context.Categories.Remove(cat);
Context.SaveChanges();
// 清单 4-12
// 删除实体
```

调用 `SaveChanges` 后，实体实例仍然存在，但不再位于 `ChangeTracker` 中。检查 `EntityState` 时，状态将为 `Detached`。

### 实体状态

当被跟踪的实体被移除时，`EntityState` 会被设置为 `Deleted`。在删除语句成功执行后，该实体将从 `ChangeTracker` 中移除，其状态将更改为 `Detached`。

### 并发检查

删除语句的并发检查与更新语句的工作方式相同。`TimeStamp` 属性会被添加到 `where` 子句中，如果处理的记录数与预期数量不匹配，则会抛出 `DbUpdateConcurrency` 异常。

## 创建自定义异常

在实现日志记录和异常处理时，一种成功的模式是捕获所有系统异常，记录该异常，然后用自定义异常包装该异常并抛出自定义异常。当自定义异常在调用堆栈中被捕获时，它已经被记录，因此调用代码只需抛出该异常即可。这样，UI 或 API 仍然可以访问异常信息，但只会生成一条日志记录。

`SpyStore` 数据访问层使用了六个自定义异常：一个基类异常和五个特定的条件异常。在 `SpyStore.Dal` 项目中创建一个名为 `Exceptions` 的新文件夹。

### 创建通用异常

在 `Exceptions` 文件夹中添加一个名为 `SpyStoreException.cs` 的新文件。添加清单 4-13 中所示的代码。

```csharp
public class SpyStoreException : Exception
{
    public SpyStoreException() { }
    public SpyStoreException(string message) : base(message) { }
    public SpyStoreException(string message, Exception innerException)
        : base(message, innerException) { }
}
// 清单 4-13
// SpyStore 通用异常
```

### 创建特定异常

### 自定义异常

在`Exceptions`文件夹中添加另外五个文件：

- `SpyStoreConcurrencyException.cs`
- `SpyStoreInvalidCustomerException.cs`
- `SpyStoreInvalidProductException.cs`
- `SpyStoreInvalidQuantityException.cs`
- `SpyStoreRetryLimitExceededException.cs`

将每个类更改为`public`，继承自`SpyStoreException`，并实现三个必需的构造函数。所有类一起展示在清单 4-14 中。

清单 4-14
自定义异常类

```csharp
//SpyStoreConcurrencyException.cs
public class SpyStoreConcurrencyException : SpyStoreException
{
    public SpyStoreConcurrencyException() { }
    public SpyStoreConcurrencyException(string message) : base(message) { }
    public SpyStoreConcurrencyException(
        string message, Exception innerException)
        : base(message, innerException) { }
}

//SpyStoreInvalidCustomerException.cs
public class SpyStoreInvalidCustomerException : SpyStoreException
{
    public SpyStoreInvalidCustomerException() { }
    public SpyStoreInvalidCustomerException(string message):base(message) { }
    public SpyStoreInvalidCustomerException(
        string message, Exception innerException)
        : base(message, innerException) { }
}

//SpyStoreInvalidProductException.cs
public class SpyStoreInvalidProductException : SpyStoreException
{
    public SpyStoreInvalidProductException() { }
    public SpyStoreInvalidProductException(string message) :base(message) { }
    public SpyStoreInvalidProductException(
        string message, Exception innerException)
        : base(message, innerException) { }
}

//SpyStoreInvalidQuantityException.cs
public class SpyStoreInvalidQuantityException : SpyStoreException
{
    public SpyStoreInvalidQuantityException() { }
    public SpyStoreInvalidQuantityException(string message):base(message) { }
    public SpyStoreInvalidQuantityException(
        string message, Exception innerException)
        : base(message, innerException) { }
}

//SpyStoreRetryLimitExceededException.cs
public class SpyStoreRetryLimitExceededException : SpyStoreException
{
    public SpyStoreRetryLimitExceededException() { }
    public SpyStoreRetryLimitExceededException(string message) :
        base(message) { }
    public SpyStoreRetryLimitExceededException(
        string message, Exception innerException)
        : base(message, innerException) { }
}
```

这些异常将被存储库和 SpyStore 服务使用。

### 添加仓储

一种常见的数据访问设计模式是*仓储模式*。正如 Martin Fowler（[`www.martinfowler.com/eaaCatalog/repository.html`](http://www.martinfowler.com/eaaCatalog/repository.html)）所述，该模式的核心是在领域层和数据映射层之间进行协调。这有助于消除代码重复。在 ASP.NET Core 中，还需要定义特定的仓储和接口，以便与依赖注入框架配合使用。

SpyStore 数据访问层中的每个实体都将拥有一个强类型仓储，用于封装所有数据访问工作。首先，在`SpyStore.Dal`项目中创建一个名为`Repos`的文件夹，用于存放所有类。

#### 注意

本节展示的代码并非该模式官方实现的范例。它是我对该模式的理解，并结合了多年在生产环境中使用 EF 的经验。

#### 添加基础接口和实现

SpyStore 数据访问层中实现的仓储模式版本，首先为所有派生仓储将使用的通用方法创建一个基础仓储。该基础类还封装了`StoreContext.SaveChanges`方法，从而可以将所有错误处理集中在一个地方。

##### 添加 IRepo 接口

在`SpyStore.Dal`项目中，在`Repos`文件夹下添加一个名为`Base`的新文件夹。在`Base`文件夹中添加一个名为`IRepo.cs`的新接口。在新接口文件中，添加以下命名空间：

```csharp
using System.Linq;
using System.Linq.Expressions;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Models.Entities.Base;
```

将接口设为公开，添加一个约束为`EntityBase`类型的泛型参数`T`，并添加`IDisposable`，如下所示：

```csharp
public interface IRepo : IDisposable where T : EntityBase
```

更新接口以匹配清单 4-15。所有方法将在下一节的`RepoBase`类中实现。

清单 4-15
`IRepo`接口

```csharp
public interface IRepo<T> : IDisposable where T : EntityBase
{
    DbSet<T> Table { get; }
    StoreContext Context { get; }
    (string Schema, string TableName) TableSchemaAndName { get; }
    bool HasChanges { get; }
    T Find(int? id);
    T FindAsNoTracking(int id);
    T FindIgnoreQueryFilters(int id);
    IEnumerable<T> GetAll();
    IEnumerable<T> GetAll(Expression<Func<T, object>> orderBy);
    IEnumerable<T> GetRange(IQueryable<T> query, int skip, int take);
    int Add(T entity, bool persist = true);
    int AddRange(IEnumerable<T> entities, bool persist = true);
    int Update(T entity, bool persist = true);
    int UpdateRange(IEnumerable<T> entities, bool persist = true);
    int Delete(T entity, bool persist = true);
    int DeleteRange(IEnumerable<T> entities, bool persist = true);
    int SaveChanges();
}
```

##### 实现 IRepo 接口

接下来，在`Repos\Base`目录中添加一个名为`RepoBase.cs`的类。该类将实现`IRepo`接口中定义的通用功能。在文件顶部添加以下`using`语句：

## 构造函数

仓储需要一个 `StoreContext` 类的实例，以便对数据库和对象模型中的实体进行操作。在典型使用中，这将通过依赖注入传入。ASP.NET Core 依赖注入框架负责资源的构造和释放，因此无需直接释放 `StoreContext` 实例。创建一个接受 `StoreContext` 类实例的构造函数，并将其赋值给一个公共类级变量，如下所示：

```csharp
public StoreContext Context {get;}
protected RepoBase(StoreContext context)
{
Context = context;
}
```

另一个构造函数接受 `DbContextOptions` 实例，用于直接实例化 `StoreContext`。由于此实例不受 DI 框架管理，因此设置一个类级变量，指示在释放仓储时应释放 `StoreContext`。此构造函数调用前一个构造函数，并传入 `StoreContext` 类的新实例。`Dispose` 方法会释放由仓储创建的上下文类（如果存在）。将以下构造函数和变量添加到类中：

```csharp
private readonly bool _disposeContext;
protected RepoBase(DbContextOptions options)
: this(new StoreContext(options))
{
_disposeContext = true;
}
public virtual void Dispose()
{
if (_disposeContext)
{
Context.Dispose();
}
}
```

### 注意

构造函数具有公共保护级别，用于测试目的。`RepoBase` 设计为仅从派生仓储类实例化。

`StoreContext` 的 `DbSet<T>` 属性可以通过 `Context.Set<T>` 方法引用。创建一个名为 `Table` 的公共属性，类型为 `DbSet<T>`，并在初始构造函数中设置其值。更新构造函数以匹配清单 4-16 中的代码。

```csharp
public DbSet<T> Table { get; }
public StoreContext Context { get; }
private readonly bool _disposeContext;
protected RepoBase(StoreContext context)
{
Context = context;
Table = Context.Set<T>();
}
protected RepoBase(DbContextOptions options)
: this(new StoreContext(options))
{
_disposeContext = true;
}
public virtual void Dispose()
{
if (_disposeContext)
{
Context.Dispose();
}
}
```

清单 4-16 `StoreContext` 构造函数、属性和 `Dispose` 方法

## SaveChanges 方法

将 `DbSet<T>` 操作封装在仓储类中的一个显著优势是能够包装对 `StoreContext.SaveChanges` 的调用。这实现了集中化的错误处理和日志记录。清单 4-17 中的代码展示了 `SaveChanges` 的调用、一些特定的错误处理，以及使用 SpyStore 特定异常重新抛出错误。将以下代码添加到 `RepoBase` 类中：

```csharp
public int SaveChanges()
{
try
{
return Context.SaveChanges();
}
catch (DbUpdateConcurrencyException ex)
{
//发生并发错误
//应记录并智能处理
throw new SpyStoreConcurrencyException(
"发生并发错误。",ex);
}
catch (RetryLimitExceededException ex)
{
//DbResiliency 重试次数超限
//应记录并智能处理
throw new SpyStoreRetryLimitExceededException(
"您的连接出现问题。", ex);
}
catch (DbUpdateException ex)
{
//应记录并智能处理
if (ex.InnerException is SqlException sqlException)
{
if (sqlException.Message.Contains(
"FOREIGN KEY constraint", StringComparison.OrdinalIgnoreCase))
{
if (sqlException.Message.Contains(
"table \"Store.Products\", column 'Id'",
StringComparison.OrdinalIgnoreCase))
{
throw new SpyStoreInvalidProductException(
$"无效的产品 ID\r\n{ex.Message}", ex);
}
if (sqlException.Message.Contains(
"table \"Store.Customers\", column 'Id'",
StringComparison.OrdinalIgnoreCase))
{
throw new SpyStoreInvalidCustomerException(
$"无效的客户 ID\r\n{ex.Message}", ex);
}
}
}
throw new SpyStoreException(
"更新数据库时发生错误",ex);
}
catch (Exception ex)
{
//应记录并智能处理
throw new SpyStoreException(
"更新数据库时发生错误", ex);
}
}
```

清单 4-17 `SaveChanges` 方法

如前所述，当数据库中更新的记录数与 `ChangeTracker` 预期更新的记录数不匹配时，会抛出 `DbUpdateConcurrencyException`。当 `ConnectionStrategy` 中的最大重试次数超限时，会抛出 `RetryLimitExceededException`。当发生约束冲突或其他与数据库相关的错误时，会抛出 `DbUpdateException`。最后的异常处理程序是一个通用的兜底异常处理程序。

### 注意

所有处理程序均未执行任何日志记录或实际的错误处理。它们仅用于演示捕获特定错误并抛出自定义错误。

## Add、Update 和 Delete 方法

接下来要添加的代码块包装了特定 `DbSet<T>` 属性上对应的 `Create`、`Update` 和 `Delete` 调用（及其相关的 `Async` 方法）。`persist` 参数设置仓储在调用 `Create/Update/Delete` 方法时是否执行 `SaveChanges`，或者仅将更改添加到 `ChangeTracker`。所有方法都标记为 `virtual`，以允许下游重写。将清单 4-18 中的代码添加到您的类中：

### 清单 4-18：Add、Update 和 Delete 方法

```csharp
public virtual int Add(T entity, bool persist = true)
{
    Table.Add(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int AddRange(IEnumerable entities, bool persist = true)
{
    Table.AddRange(entities);
    return persist ? SaveChanges() : 0;
}
public virtual int Update(T entity, bool persist = true)
{
    Table.Update(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int UpdateRange(IEnumerable entities, bool persist = true)
{
    Table.UpdateRange(entities);
    return persist ? SaveChanges() : 0;
}
public virtual int Delete(T entity, bool persist = true)
{
    Table.Remove(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int DeleteRange(IEnumerable entities, bool persist = true)
{
    Table.RemoveRange(entities);
    return persist ? SaveChanges() : 0;
}
```

### 通用读取方法

接下来的一系列方法使用 LINQ 语句返回记录。`Find` 方法接收主键值，并首先搜索 `ChangeTracker`。如果找到实体，则返回该实例。如果未找到，则从数据库中检索记录：

```csharp
public T Find(int? id) => Table.Find(id);
```

另外两个 `Find` 方法扩展了基础的 `Find` 方法。下一个方法演示了检索记录但不使用 `AsNoTracking` 将其添加到 `ChangeTracker`。请注意，此方法使用 `Where` 方法而非 `Find` 方法，因此它不会在 `ChangeTracker` 中搜索该实例；它始终查询数据库。将以下代码添加到类中：

```csharp
public T FindAsNoTracking(int id) =>
    Table.Where(x => x.Id == id).AsNoTracking().FirstOrDefault();
```

下一个变体从实体中移除查询过滤器，然后使用简写形式（跳过 `Where` 方法）获取 `FirstOrDefault`。将以下代码添加到类中：

```csharp
public T FindIgnoreQueryFilters(int id) =>
    Table.IgnoreQueryFilters().FirstOrDefault(x => x.Id == id);
```

`GetAll` 方法返回表中的所有记录。第一个方法按数据库顺序检索记录；第二个方法接受一个 `Expression` 参数，允许动态生成 `OrderBy` 子句。将以下代码添加到 `RepoBase` 类中：

```csharp
public virtual IEnumerable GetAll() => Table;
public virtual IEnumerable GetAll(Expression> orderBy)
    => Table.OrderBy(orderBy);
```

`GetRange` 方法用于从数据库中分块获取数据。第一个参数是 `IQueryable<T>`，后两个参数指定要跳过的记录数和要获取的记录数：

```csharp
public IEnumerable GetRange(IQueryable query, int skip, int take)
    => query.Skip(skip).Take(take);
```

### 辅助方法

有两个辅助属性方便开发者使用。第一个是 `Boolean` 类型，返回 `ChangeTracker` 是否正在跟踪已添加、已删除或已更新的记录。第二个以 `tuple` 形式返回映射的架构和表名。将以下 `public` 属性添加到类中：

```csharp
public bool HasChanges => Context.ChangeTracker.HasChanges();
public (string Schema, string TableName) TableSchemaAndName
{
    get
    {
        var metaData = Context.Model
            .FindEntityType(typeof(T).FullName)
            .SqlServer();
        return (metaData.Schema, metaData.TableName);
    }
}
```

### 添加实体仓储接口

每个实体都将拥有一个派生自 `RepoBase` 的强类型仓储，以及一个实现 `IRepo` 的接口。在 `SpyStore.Dal` 项目的 `Repos` 目录下添加一个名为 `Interfaces` 的新文件夹。在此新目录中，添加以下六个接口：

*   `ICategoryRepo.cs`
*   `ICustomerRepo.cs`
*   `IOrderDetailRepo.cs`
*   `IOrderRepo.cs`
*   `IProductRepo.cs`
*   `IShoppingCartRepo.cs`

下一节将完成这些接口。

#### 类别仓储接口

打开 `ICategoryRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.Dal.Repos.Base;
using SpyStore.Models.Entities;
```

将接口更改为 `public`，并实现 `IRepo<Category>`，如下所示：

```csharp
public interface ICategoryRepo : IRepo
{
}
```

接口至此完成，因为所有必要的 API 端点都已包含在基类中。

#### 客户仓储接口

打开 `ICustomerRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.Dal.Repos.Base;
using SpyStore.Models.Entities;
```

将接口更改为 `public`，并实现 `IRepo<Customer>`，如下所示：

```csharp
public interface ICustomerRepo : IRepo
{
}
```

接口至此完成，因为所有必要的 API 端点都已包含在基类中。

#### OrderDetail 仓储接口

打开 `IOrderDetailRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.Dal.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
```

将接口改为 `public`，并实现 `IRepo<OrderDetail>`，如下所示：

```csharp
public interface IOrderDetailRepo : IRepo
{
}
```

添加一个方法，用于获取 `OrderDetailWithProductInfo` 记录列表：

```csharp
IEnumerable
    GetOrderDetailsWithProductInfoForOrder(int orderId);
```

#### Order 仓储接口

打开 `IOrderRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.Dal.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
```

将接口改为 `public`，并实现 `IRepo<Order>`，如下所示：

```csharp
public interface IOrderRepo : IRepo
{
}
```

添加一个获取订单历史记录的方法，以及另一个获取包含 `OrderWithDetailsAndProductInfo` 列表的订单的方法：

```csharp
IList GetOrderHistory();
OrderWithDetailsAndProductInfo GetOneWithDetails(int orderId);
```

由于 `Order` 实体上存在全局查询过滤器，`GetOrderHistory` 方法不需要 `Customer Id`。

#### Product 仓储接口

打开 `IProductRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```
using SpyStore.Dal.Repos.Base;
using SpyStore.Models.Entities;
```

将接口改为 `public`，并实现 `IRepo<Product>`，如下所示：

```
public interface IProductRepo : IRepo<Product>
{
}
```

`Product` 仓储中还有四个额外的方法。一个用于搜索目录，一个用于获取某个 `Category` 的所有 `Product` 记录，另一个用于获取特色 `Product` 记录，最后一个用于获取包含 `Category` 信息的单个 `Product`。将以下内容添加到接口中：

```
IList<Product> Search(string searchString);
IList<Product> GetProductsForCategory(int id);
IList<Product> GetFeaturedWithCategoryName();
Product GetOneWithCategoryName(int id);
```

#### ShoppingCart 仓储接口

打开 `IShoppingCartRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```
using SpyStore.Dal.Repos.Base;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
```

将接口改为 `public`，并实现 `IRepo<ShoppingCartRecord>`，如下所示：

```
public interface IShoppingCartRepo : IRepo<ShoppingCartRecord>
{
}
```

该仓储暴露了最多的端点，共 7 个。前三个方法将数据检索到视图模型中。下一个方法根据 `Customer Id` 和 `Product Id` 获取单个购物车记录（`Customer Id` 由全局查询过滤器提供）。`Update` 方法用于更新现有的 `ShoppingCartRecord`，`Add` 方法用于创建记录，`Purchase` 方法将 `ShoppingCartRecord` 转换为 `Order` 和 `OrderDetailRecord`。

将以下代码添加到接口中：

```
CartRecordWithProductInfo GetShoppingCartRecord(int id);
IEnumerable<CartRecordWithProductInfo> GetShoppingCartRecords(int customerId);
CartWithCustomerInfo GetShoppingCartRecordsWithCustomer(int customerId);
ShoppingCartRecord GetBy(int productId);
int Update(ShoppingCartRecord entity, Product product, bool persist = true);
int Add(ShoppingCartRecord entity, Product product, bool persist = true);
int Purchase(int customerId);
```

由于 `ShoppingCartRecord` 实体上存在全局查询过滤器，`GetShoppingCartRecords`、`GetShoppingCartRecordsWithCustomer`、`Find` 和 `Purchase` 方法不需要 `Customer Id`。

### 实现实体特定的仓储

已实现的仓储大部分功能继承自基类。本节介绍在基仓储基础上新增或重写的功能。在 `SpyStore.Dal` 项目的 `Repos` 目录中，添加以下六个仓储类：

*   `CategoryRepo.cs`
*   `CustomerRepo.cs`
*   `OrderDetailRepo.cs`
*   `OrderRepo.cs`
*   `ProductRepo.cs`
*   `ShoppingCartRepo.cs`

下一节将完成接口的实现。

#### Category 仓储

打开 `CategoryRepo.cs` 类，并在文件顶部添加以下 `using` 语句：

```
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Repos.Base;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

将类改为 `public`，继承自 `RepoBase<Category>`，并实现 `ICategoryRepo`：

```
public class CategoryRepo : RepoBase<Category>, ICategoryRepo
{
}
```

每个仓储都必须实现 `RepoBase` 中的两个构造函数：

```
public CategoryRepo(StoreContext context) : base(context)
{
}
internal CategoryRepo(DbContextOptions<StoreContext> options)
: base(options)
{
}
```

最后一步是提供一个方法，返回按 `CategoryName` 排序的所有 `Category` 记录。实现此功能的 LINQ 语句如下：

```
Context.Categories.OrderBy(x => x.CategoryName)
```

`lambda` 表达式 `x => x.CategoryName` 的类型是 `Expression<Func<Category, string>>`。`GetAll` 基方法的一个重载接受 `Expression<Func<T, object>>` 参数，在派生的 `Category` 仓储类中，该参数变为 `Expression<Func<Category, object>>`。要返回按 `CategoryName` 排序的所有 `Category` 记录，请将以下方法添加到类中：

```
public override IEnumerable<Category> GetAll()
    => base.GetAll(x => x.CategoryName);
```

#### Customer 仓储

打开 `CustomerRepo.cs` 类，并在文件顶部添加以下 `using` 语句：

```
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Repos.Base;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

将类改为 `public`，继承自 `RepoBase<Customer>`，实现 `ICustomerRepo`，并添加两个必需的构造函数：

```
public class CustomerRepo : RepoBase<Customer>, ICustomerRepo
{
    public CustomerRepo(StoreContext context) : base(context)
    {
    }
    internal CustomerRepo(DbContextOptions<StoreContext> options)
    : base(options)
    {
    }
}
```

最后一步是添加一个方法，返回按 `FullName` 排序的所有 `Customer` 记录。将以下方法添加到类中：

```
public override IEnumerable<Customer> GetAll()
    => base.GetAll(x => x.FullName);
```

#### OrderDetail 仓储

打开 `OrderDetailRepo.cs` 类，并在文件顶部添加以下 `using` 语句：

```
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Repos.Base;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
```

将类改为 `public`，继承自 `RepoBase<OrderDetail>`，实现 `IOrderDetailRepo`，并添加两个必需的构造函数：

进入 `OrderDetailRepo.cs`，最后一个方法是利用 `OrderDetailWithProductInfos` DbQuery 类型来获取包含 `Product` 信息的 `OrderDetail` 记录列表。将以下方法添加到仓储类中以完成接口实现：

```
public IEnumerable
GetOrderDetailsWithProductInfoForOrder(int orderId)
=> Context
.OrderDetailWithProductInfos
.Where(x => x.OrderId == orderId)
.OrderBy(x => x.ModelName);
```

## 订单仓储

打开 `OrderRepo.cs` 类，并在文件顶部添加以下 using 语句：

```
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Repos.Base;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
```

将类改为 `public`，继承自 `RepoBase<Order>`，并实现 `IOrderRepo`：

```
public class OrderRepo : RepoBase, IOrderRepo
{
}
```

`OrderRepo` 需要在构造函数中注入一个 `OrderDetailRepo` 实例。创建一个私有变量来保存该仓储实例，并实现构造函数以接收标准参数和一个 `IOrderDetailRepo` 实例。将以下代码添加到类中：

```
private readonly IOrderDetailRepo _orderDetailRepo;
public OrderRepo(StoreContext context, IOrderDetailRepo orderDetailRepo)
: base(context)
{
_orderDetailRepo = orderDetailRepo;
}
internal OrderRepo(DbContextOptions options) : base(options)
{
_orderDetailRepo = new OrderDetailRepo(Context);
}
public override void Dispose()
{
_orderDetailRepo.Dispose();
base.Dispose();
}
```

`GetOrderHistory` 方法是对 `GetAll` 的调用，并按 `OrderDate` 排序：

```
public IList GetOrderHistory()
=> GetAll(x => x.OrderDate).ToList();
```

最后一个方法使用了本章前面创建的两个视图模型。该方法的第一部分根据 `Order Id` 检索包含 `Customer` 的 `Order`。如果订单上的 `CustomerId` 与上下文中设置的 `CustomerId`（用于全局查询过滤器）不匹配，即使该订单记录存在于数据库中，也不会返回任何订单记录。该方法的下一部分使用 `OrderDetailRepo` 获取所有 `OrderDetailsWithProductInfo` 记录。接着，使用静态 `Create` 方法创建一个 `OrderWithDetailsAndProductInfo` 实例。最后，将该实例返回给调用方法。完整方法如代码清单 4-19 所示。

```
public OrderWithDetailsAndProductInfo GetOneWithDetails(int orderId)
{
var order = Table.IgnoreQueryFilters().Include(x=>x.CustomerNavigation)
.FirstOrDefault(x => x.Id == orderId);
if (order == null)
{
return null;
}
var orderDetailsWithProductInfoForOrder = _orderDetailRepo
.GetOrderDetailsWithProductInfoForOrder(order.Id);
var orderWithDetailsAndProductInfo = OrderWithDetailsAndProductInfo
.Create(order,order.CustomerNavigation,
orderDetailsWithProductInfoForOrder);
return orderWithDetailsAndProductInfo;
}
代码清单 4-19
OrderWithDetailsAndProductInfo 方法
```

## 产品仓储

打开 `ProductRepo.cs` 类，并在文件顶部添加以下 using 语句：

```
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Repos.Base;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

将类改为 `public`，继承自 `RepoBase<Product>`，实现 `ICustomerRepo`，并添加两个必需的构造函数：

```
public class ProductRepo : RepoBase, IProductRepo
{
public ProductRepo(StoreContext context) : base(context)
{
}
internal ProductRepo(DbContextOptions options)
: base(options)
{
}
}
```

`GetAll` 方法重写了基类方法，以按 `ModelName` 属性顺序返回 `Product` 记录：

```
public override IEnumerable GetAll()
=> base.GetAll(x => x.Details.ModelName);
```

`GetProductsForCategory` 方法返回特定 `Category Id` 的所有 `Product` 记录以及 `Category` 数据，并按 `ModelName` 排序。由于 `ModelName` 是 `ProductDetails` Owned 类上的一个属性，lambda 表达式必须导航到 `ModelName`：

```
public IList GetProductsForCategory(int id)
=> Table.Where(p => p.CategoryId == id)
.Include(p => p.CategoryNavigation)
.OrderBy(x => x.Details.ModelName)
.ToList();
```

`GetFeaturedWithCategoryName` 获取所有特色 `Products` 及其 `Category` 数据。`GetOneWithCategoryName` 对单个产品执行相同操作：

```
public IList GetFeaturedWithCategoryName()
=> Table.Where(p => p.IsFeatured)
.Include(p => p.CategoryNavigation)
.OrderBy(x => x.Details.ModelName)
.ToList();
public Product GetOneWithCategoryName(int id)
=> Table.Where(p => p.Id == id)
.Include(p => p.CategoryNavigation)
.FirstOrDefault();
```

### ShoppingCartRecord 仓储

最后一个方法使用 `EF` 类的静态 `Functions` 属性公开的 `DbFunctions` 类，对 `Product Description` 和 `ModelName` 执行搜索。`DbFunctions` 类用于包装特定于提供程序的函数。SQL Server 提供程序除了多个日期函数外，还实现了 `Like` 和 `FreeText`。使用 `Like` 函数时，必须将百分号 (%) 应用于搜索字符串。对于产品搜索，搜索应在输入字符串的前后两端保持开放：

```
public IList Search(string searchString) => Table
.Where(p => EF.Functions.Like(p.Details.Description, $"%{searchString}%")
|| EF.Functions.Like(p.Details.ModelName, $"%{searchString}%"))
.Include(p => p.CategoryNavigation)
.OrderBy(x => x.Details.ModelName)
.ToList();
```

打开 `ShoppingCartRepo.cs` 类，并将 `using` 语句更新为以下内容：

```
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;
using System.Linq;
using System.Text;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Repos.Base;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Dal.Exceptions;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
```

将类改为 `public`，继承自 `RepoBase<ShoppingCartRecord>`，并实现 `IShoppingCartRepo`：

```
public class ShoppingCartRepo : RepoBase, IShoppingCartRepo
{
}
```

`ShoppingCartRepo` 需要在构造函数中注入 `ProductRepo` 和 `CustomerRepo` 的实例。创建私有变量来保存这些仓储实例，并实现构造函数以接收标准参数以及 `IProductRepo` 和 `ICustomerRepo` 的实例。将以下代码添加到类中：

```
private readonly IProductRepo _productRepo;
private readonly ICustomerRepo _customerRepo;
public ShoppingCartRepo(StoreContext context, IProductRepo productRepo,
ICustomerRepo customerRepo) : base(context)
{
_productRepo = productRepo;
_customerRepo = customerRepo;
}
internal ShoppingCartRepo(DbContextOptions options)
: base(new StoreContext(options))
{
_productRepo = new ProductRepo(Context);
_customerRepo = new CustomerRepo(Context);
base.Dispose();
}
public override void Dispose()
{
_productRepo.Dispose();
_customerRepo.Dispose();
base.Dispose();
}
```

添加 `GetAll` 方法的重写，按 `DateCreated` 对记录进行排序：

```
public override IEnumerable GetAll()
=> base.GetAll(x => x.DateCreated).ToList();
```

`GetBy` 方法根据 `ProductId` 和 `CustomerId` 获取记录（`CustomerId` 值由全局查询过滤器过滤）：

```
public ShoppingCartRecord GetBy(int productId)
=> Table.FirstOrDefault(x => x.ProductId == productId);
```

`GetShoppingCartRecord` 和 `GetShoppingCartRecords` 方法使用 `DbQuery<CartRecordWithProductInfo>` 集合分别从购物车中获取一条记录或获取某个客户的所有购物车记录：

```
public CartRecordWithProductInfo GetShoppingCartRecord(int id)
=> Context.CartRecordWithProductInfos
.FirstOrDefault(x => x.Id == id);
```

`CartRecordWithProductInfo` 视图模型没有全局查询过滤器，因此将 `CustomerId` 传递给后者进行过滤：

```
public IEnumerable
GetShoppingCartRecords(int customerId)
=> Context.CartRecordWithProductInfos
.Where(x => x.CustomerId == customerId)
.OrderBy(x => x.ModelName);
```

`GetShoppingCartRecordsWithCustomer` 方法使用 `GetShoppingCartRecords` 方法获取某个 `CustomerId` 的购物车记录，并使用 `CustomerRepo` 获取客户信息。这些调用的结果随后用于创建 `CartWithCustomerInfo` 视图模型的实例：

```
public CartWithCustomerInfo GetShoppingCartRecordsWithCustomer(
int customerId)
=> new CartWithCustomerInfo()
{
CartRecords = GetShoppingCartRecords(customerId).ToList(),
Customer = _customerRepo.Find(customerId)
};
```

当用户更新购物车记录时，如果数量设置为零（或小于零），则删除该购物车记录。如果数量设置为超过库存量，则值不变，并抛出异常以提醒用户。重写基类方法以重定向到完整的 `Update` 方法：


```csharp
public override int Update(ShoppingCartRecord entity, bool persist = true)
{
    var product = _productRepo.FindAsNoTracking(entity.ProductId);
    if (product == null)
    {
        throw new SpyStoreInvalidProductException("Unable to locate product");
    }
    return Update(entity, product, persist);
}

public int Update(
    ShoppingCartRecord entity, Product product, bool persist = true)
{
    if (entity.Quantity > product.UnitsInStock)
    {
        throw new SpyStoreInvalidQuantityException(
            "Can't add more product than available in stock");
    }
    var dbRecord = Find(entity.Id);
    if (entity.TimeStamp != null &&
        dbRecord.TimeStamp.SequenceEqual(entity.TimeStamp))
    {
        dbRecord.Quantity = entity.Quantity;
        dbRecord.LineItemTotal = entity.Quantity * product.CurrentPrice;
        return base.Update(dbRecord, persist);
    }
    throw new SpyStoreConcurrencyException(
        "Record was changed since it was loaded");
}
```

传入方法的`ShoppingCartRecord`实例源自调用方法，而非数据库。为了确保自记录首次加载以来数据未发生变化，会从数据库中读取当前值并比较并发值。如果数据库中的记录未更改，则更新从数据库读取的记录中的数量，并将其持久化回数据库。

`UpdateRange`方法遍历实体，并为每个实体调用自定义的`Update`方法：

```csharp
public override int UpdateRange(
    IEnumerable<ShoppingCartRecord> entities, bool persist = true)
{
    int counter = 0;
    foreach (var item in entities)
    {
        var product = _productRepo.FindAsNoTracking(item.ProductId);
        counter += Update(item, product, false);
    }
    return persist ? SaveChanges() : counter;
}
```

向购物车添加记录时，首先判断该产品是否已在购物车中。如果存在，则更新记录。如果不存在，则创建新记录：

```csharp
public override int Add(ShoppingCartRecord entity, bool persist = true)
{
    var product = _productRepo.FindAsNoTracking(entity.ProductId);
    if (product == null)
    {
        throw new SpyStoreInvalidProductException(
            "Unable to locate the product");
    }
    return Add(entity, product, persist);
}

public int Add(
    ShoppingCartRecord entity, Product product, bool persist = true)
{
    var item = GetBy(entity.ProductId);
    if (item == null)
    {
        if (entity.Quantity > product.UnitsInStock)
        {
            throw new SpyStoreInvalidQuantityException(
                "Can't add more product than available in stock");
        }
        entity.LineItemTotal = entity.Quantity * product.CurrentPrice;
        return base.Add(entity, persist);
    }
    item.Quantity += entity.Quantity;
    return item.Quantity > product.UnitsInStock
        ? throw new SpyStoreInvalidQuantityException(
            "Can't add more product than available in stock")
        : base.Update(item, persist);
}
```

批量添加时，`AddRange`方法遍历实体，并为每个实体调用自定义的`Add`方法：

```csharp
public override int AddRange(
    IEnumerable<ShoppingCartRecord> entities, bool persist = true)
{
    int counter = 0;
    foreach (var item in entities)
    {
        var product = _productRepo.FindAsNoTracking(item.ProductId);
        counter += Add(item, product, false);
    }
    return persist ? SaveChanges() : counter;
}
```

最后要实现的方法是`Purchase`方法，它调用`PurchaseItemsInCart`存储过程：

```csharp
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
        return -1;
    }
    return (int)orderIdParam.Value;
}
```

### 注意
SpyStore数据访问层现已完成。本章剩余部分将介绍如何为数据库填充种子数据。

## 自动数据库与迁移处理

`Database` Facade包含删除和创建数据库的方法。`EnsureDeleted`方法会删除数据库（如果存在），如果不存在则不执行任何操作。`EnsureCreated`方法会创建数据库（如果不存在），然后根据实体模型创建表、列和索引。如果数据库已存在，该方法不执行任何操作。`Migrate`方法会创建数据库（如果不存在），然后运行所有待处理的数据库迁移。

### `EnsureCreated`方法的问题
如果使用`EnsureCreated`方法创建数据库，则不会对数据库执行任何迁移。这意味着创建后的数据库将缺少所有自定义工作（例如创建SQL Server对象）。ERD是基于EF约定、实体和属性的数据注释以及派生`DbContext`中的任何Fluent API代码构建的。此外，后续将无法通过迁移来更新该数据库。

### 删除并重新创建数据库
在开发过程中，删除并重新创建开发数据库，然后为其填充示例数据会很有帮助。这创建了一个环境，可以在其中执行测试（手动或自动），而无需担心因数据更改而破坏其他测试。下一节将介绍如何填充数据库，但在此之前，需要先清理数据库。

### 注意
使用Docker时，可以销毁并重建容器，然后执行迁移并填充数据。然而，该过程比仅删除数据库、执行迁移并填充数据要慢得多。

在`SpyStore.Dal`项目中创建一个名为`Initialization`的新文件夹。在此文件夹中，创建一个名为`SampleDataInitializer.cs`的新类。在文件顶部，添加以下using语句：

```csharp
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Models.Entities;
```

将类设为`public`和`static`，并添加一个名为`DropAndCreateDatabase`的方法，该方法接受一个`StoreContext`实例作为参数。在此方法中，使用注入的`StoreContext`的`Database`属性调用`EnsureDeleted`和`Migrate`，如清单4-20所示。


```
public static void DropAndCreateDatabase(StoreContext context)
{
    context.Database.EnsureDeleted();
    context.Database.Migrate();
}
清单 4-20
使用迁移删除并创建数据库
```

## 数据初始化

在开发应用程序时，数据库中拥有测试数据通常很有帮助。能够按需并以自动化方式加载测试数据也很有益。EF Core 2.1 中增加了数据种子功能，但数据直接与模型绑定。测试数据应在开发环境中加载，但不应在任何其他环境中加载。或者，可能每个环境都需要加载不同的数据，而控制数据加载最清晰的方式是通过自定义代码。

你在上一节中创建的 `SampleDataInitializer` 类将包含用于创建、加载和清理数据库的所有代码。另一个文件将保存所有示例数据。

### 创建示例数据

向 `Initialization` 文件夹添加一个名为 `SampleData.cs` 的新文件。将类设为 public 和 static，并在文件顶部添加以下 `using` 语句：

```
using System;
using System.Collections.Generic;
using System.Linq;
using SpyStore.Models.Entities;
using SpyStore.Models.Entities.Base;
```

### 注意

本节中显示的代码是可下载章节文件中完整代码的一小部分。为节省本章篇幅，示例已做精简。

该文件包含两个用于创建示例数据的静态函数。

#### 创建类别和产品记录

`GetCategories` 函数返回 `Category` 和 `Product` 记录的对象图。清单 4-21 中的代码展示了仅加载 Communications 类别及其两个产品。其余 `Category` 和 `Product` 数据可在线从本书的 Git 仓库获取。

```
public static IEnumerable GetCategories() => new List
{
    new Category
    {
        CategoryName = "Communications",
        Products = new List
        {
            new Product
            {
                Details = new ProductDetails
                {
                    ProductImage = "product-image.png",
                    ProductImageLarge = "product-image-lg.png",
                    ProductImageThumb = "product-thumb.png",
                    ModelName = "Communications Device",
                    Description = "Subversively stay in touch with this miniaturized wireless communications device. Speak into the pointy end and listen with the other end! Voice-activated dialing makes calling for backup a breeze. Excellent for undercover work at schools, rest homes, and most corporate headquarters. Comes in assorted colors.",
                    ModelNumber = "RED1",
                },
                UnitCost = 49.99M,
                CurrentPrice = 49.99M,
                UnitsInStock = 2,
                IsFeatured = true
            },
            new Product
            {
                Details = new ProductDetails
                {
                    ProductImage = "product-image.png",
                    ProductImageLarge = "product-image-lg.png",
                    ProductImageThumb = "product-thumb.png",
                    ModelName = "Persuasive Pencil",
                    Description = "Persuade anyone to see your point of view!  Captivate your friends and enemies alike!  Draw the crime-scene or map out the chain of events .  All you need is several years of training or copious amounts of natural talent. You’re halfway there with the Persuasive Pencil. Purchase this item with the Retro Pocket Protector Rocket Pack for optimum disguise.",
                    ModelNumber = "LK4TLNT",
                },
                UnitCost = 1.99M,
                CurrentPrice = 1.99M,
                UnitsInStock = 5,
            }
        }
    }
};
清单 4-21
部分 GetCategories 方法
```

#### 创建客户、购物车记录、订单和订单详情记录

`GetAllCustomerRecords` 方法返回 `Customer`、`ShoppingCartRecord`、`Order` 和 `OrderDetails` 对象图。该方法接受一个 `IList<Product>` 参数，该参数将用于 `ShoppingCartRecord` 和 `OrderDetail` 实体。该方法如清单 4-22 所示。

```
public static IEnumerable GetAllCustomerRecords(
    IList products)
    => new List
    {
        new Customer()
        {
            EmailAddress = "spy@secrets.com",
            Password = "Foo",
            FullName = "Super Spy",
            Orders = new List
            {
                new Order()
                {
                    OrderDate = DateTime.Now.Subtract(new TimeSpan(20, 0, 0, 0)),
                    ShipDate = DateTime.Now.Subtract(new TimeSpan(5, 0, 0, 0)),
                    OrderDetails = new List
                    {
                        new OrderDetail()
                        {
                            ProductNavigation = products[0],
                            Quantity = 3,
                            UnitCost = products[0].CurrentPrice
                        },
                        new OrderDetail()
                        {
                            ProductNavigation = products[1],
                            Quantity = 2,
                            UnitCost = products[1].CurrentPrice
                        },
                        new OrderDetail()
                        {
                            ProductNavigation = products[2],
                            Quantity = 5,
                            UnitCost = products[3].CurrentPrice
                        },
                    }
                }
            },
            ShoppingCartRecords = new List
            {
                new ShoppingCartRecord
                {
                    DateCreated = DateTime.Now,
                    ProductNavigation = products[3],
                    Quantity = 1,
                    LineItemTotal = products[3].CurrentPrice
                }
            }
        }
    };
清单 4-22
GetAllCustomerRecords 方法
```

### 加载或删除示例数据

下一步是创建将示例数据添加到数据库以及从数据库中删除这些数据的方法。

#### 删除数据并重新设定标识列种子

打开 `StoreDataInitializer.cs` 类，并添加一个名为 `ResetIdentity` 的方法。此方法为数据库中所有表重新设定标识列种子。将清单 4-23 中的代码添加到 `StoreDataInitializer` 类中。

```
```

### 注意

EF Core 在使用 C# 字符串插值时会进行参数化查询。如果在调用 `ExecuteSqlCommand`（如清单 4-23 所示）或 `FromSql` 之前使用了字符串插值，EF Core 会发出警告，提示可能存在 SQL 注入风险。清单中的 `#pragma` 语句用于禁用这些警告。

下一个方法会清除数据库中的数据，然后调用 `ResetIdentity` 方法。在 `SpyStore` 实体中设置的一对多关系的默认行为是启用级联删除。这使得可以通过按顺序删除 `Customer` 记录和 `Category` 记录来清空整个数据库。请添加清单 4-24 中的代码。

```
internal static void ResetIdentity(StoreContext context)
{
    var tables = new[] {"Categories","Customers",
                        "OrderDetails","Orders","Products","ShoppingCartRecords"};
    foreach (var itm in tables)
    {
        var rawSqlString = $"DBCC CHECKIDENT (\"Store.{itm}\", RESEED, 0);";
        #pragma warning disable EF1000 // 可能的 SQL 注入漏洞。
        context.Database.ExecuteSqlCommand(rawSqlString);
        #pragma warning restore EF1000 // 可能的 SQL 注入漏洞。
    }
}
清单 4-23
重置标识列
```

```
public static void ClearData(StoreContext context)
{
    context.Database.ExecuteSqlCommand("Delete from Store.Categories");
    context.Database.ExecuteSqlCommand("Delete from Store.Customers");
    ResetIdentity(context);
}
清单 4-24
`ClearData` 方法
```

### 将数据加载到数据库

内部的 `SeedData` 方法将 `SampleData` 方法中的对象图添加到 `StoreContext` 的实例中，然后将数据持久化到数据库。

### 注意

清单 4-25 中的代码无法与清单 4-21 中显示的示例代码一起使用，因为它只是完整 `GetCategories` 方法的一个子集。你必须使用 Git 仓库中的完整 `SampleData.cs` 类，或者调整调用，使其仅使用所示摘录中加载的 `Category` 和 `Product` 记录。

```
internal static void SeedData(StoreContext context)
{
    try
    {
        if (!context.Categories.Any())
        {
            context.Categories.AddRange(SampleData.GetCategories());
            context.SaveChanges();
        }
        if (!context.Customers.Any())
        {
            var prod1 = context.Categories
                .Include(c => c.Products).FirstOrDefault()?
                .Products.Skip(3).FirstOrDefault();
            var prod2 = context.Categories.Skip(2)
                .Include(c => c.Products).FirstOrDefault()?
                .Products.Skip(2).FirstOrDefault();
            var prod3 = context.Categories.Skip(5)
                .Include(c => c.Products).FirstOrDefault()?
                .Products.Skip(1).FirstOrDefault();
            var prod4 = context.Categories.Skip(2)
                .Include(c => c.Products).FirstOrDefault()?
                .Products.Skip(1).FirstOrDefault();
            context.Customers.AddRange(SampleData.GetAllCustomerRecords(
                new List { prod1, prod2, prod3, prod4 }));
            context.SaveChanges();
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);
    }
}
清单 4-25
`SeedData` 方法
```

最后一个方法是 `InitializeData` 方法。该方法确保数据库已创建且迁移已应用，然后清除并填充数据。请添加该类的最后一个方法，如清单 4-26 所示。

```
public static void InitializeData(StoreContext context)
{
    //确保数据库存在且为最新版本
    context.Database.Migrate();
    ClearData(context);
    SeedData(context);
}
清单 4-26
`InitializeData` 方法
```

`StoreDataInitializer` 代码将用于 ASP.NET RESTful 服务以及 `SpyStore.Dal.Tests` 项目。

### 测试数据访问层

关于如何测试数据访问层，存在不同的学派。EF Core 提供了一个内存数据库提供程序，可以将其插入到 `SpyStoreContext` 中，以替代 SQL Server 提供程序。虽然这可以作为单元测试的替代方案，但在某个阶段，仍然需要测试实际的数据访问层。这种测试（从技术上讲是集成测试）应利用 SpyStore 数据访问层创建的数据初始化过程。在每次测试运行之前，数据库都会重置为标准的起始点，从而使每个测试独立于其他任何测试。

.NET Core 开发人员可以使用多种单元测试框架，选择主要取决于个人偏好。本书使用的单元测试框架（也是我在工作中使用的）是 xUnit（[`http://xunit.github.io`](http://xunit.github.io)），它支持 .NET 和 .NET Core。对于单元测试，我遵循 xUnit 中的构造函数和 Dispose 模式，具体文档见此处：[`http://xunit.github.io/docs/shared-context.html#constructor`](http://xunit.github.io/docs/shared-context.html%2523constructor)，这要求每个测试类实现 `IDisposable`。如果你需要在每个测试之前和/或之后运行代码，此模式非常有用：类构造函数中的代码在每个测试之前运行，`Dispose` 方法中的代码在每个测试之后运行。

接下来的测试旨在验证 `StoreContext` 能否对数据库中的 `Categories` 表执行 CRUD 操作。有人可能会争辩说，没有必要添加测试来仅仅验证 EF 是否按预期工作。虽然这没错，但这些测试实际上是在验证*我们*对 EF 的理解和实现，而不一定是测试 EF 本身。简而言之，关于测试存在广泛的观点，不同并不意味着错误。

### 注意

自动化测试是开发中极其重要的一部分。由于篇幅限制（在已经很长的一组关于 EF Core 的章节中），本书仅印刷了少量针对 EF 的测试。本书在线仓库的 `SpyStore.Dal.Tests` 项目中包含 80 个测试。

### 创建 CategoryTests 类

在 `SpyStore.Dal.Tests` 项目的根目录下添加一个名为 `ContextTests` 的新文件夹，然后在该文件夹中添加一个名为 `CategoryTests.cs` 的新类。更新 `using` 语句，使其包含以下所有内容：

```
using System;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Initialization;
using SpyStore.Models.Entities;
using Xunit;
```

接下来，实现 `IDisposable` 并创建一个构造函数：

```
public class CategoryTests : IDisposable
{
    public CategoryTests()
    {
    }
    public void Dispose()
    {
    }
}
```

# xUnit 测试配置与实践

## 串行与并行测试配置

xUnit 的默认行为是串行运行一个类中的所有测试，并行运行不同类中的测试。由于本项目中的所有测试都针对同一个数据库，因此串行运行它们可以使它们与其他所有测试隔离。为此，请添加类级别的 `Collection` 属性，并将文本 `"SpyStore.Dal"` 添加到该属性的构造函数中。所有具有相同键的 `Collection` 属性的类，其测试将串行运行。按如下方式添加该属性：

```csharp
[Collection("SpyStore.Dal")]
public class CategoryTests : IDisposable
{
    // 为简洁起见，省略了其他内容
}
```

## 数据库上下文管理

添加一个私有只读变量来保存 `StoreContext` 的实例，并在构造函数中使用 `StoreContextFactory` 对其进行实例化。在 `Dispose` 方法中释放它。这将使每个测试都获得一个新实例化的 `StoreContext`，并且在每个测试之后，`StoreContext` 都会被释放。更新代码以匹配以下内容：

```csharp
private readonly StoreContext _db;
public CategoryTests()
{
    _db = new StoreContextFactory().CreateDbContext(new string[0]);
}
public void Dispose()
{
    _db.Dispose();
}
```

### 注意

在每次使用之前创建存储上下文的新实例应谨慎并经过深思熟虑。创建 `DbContext` 的新实例会产生相关成本。然而，出于测试目的，最好为每个测试都使用一个干净的上下文，因此创建新实例是最佳方法。

最后的设置代码是确保清除添加到数据库中的任何记录，并重新设置序列。创建一个名为 `CleanDatabase` 的方法，并从构造函数和 `Dispose` 方法中调用它，如下所示：

```csharp
private void CleanDatabase()
{
    SampleDataInitializer.ClearData(_db);
}
public CategoryTests()
{
    _db = new StoreContextFactory().CreateDbContext(new string[0]);
    CleanDatabase();
}
public void Dispose()
{
    CleanDatabase();
    _db.Dispose();
}
```

## 创建并运行第一个测试

与其他测试框架不同，xUnit 使用 `[Fact]` 特性来标记测试。这类似于其他测试框架中使用的 `[Test]` 特性（还有一个用于数据驱动测试的 `[Theory]` 特性，但本章不涉及）。第一个测试将简单演示 xUnit 以及在 Visual Studio 中运行测试。将以下代码添加到 `CategoryTests.cs` 类中：

```csharp
[Fact]
public void FirstTest()
{
    Assert.True(true);
}
```

要在 Visual Studio 中执行测试，请选择“测试”➤“窗口”➤“测试资源管理器”打开测试资源管理器窗口。重新生成解决方案后，解决方案中的单元测试将显示在测试资源管理器窗口中。

要运行测试，请单击“全部运行”箭头，或右键单击测试名称并选择“运行选定的测试”。如果一切顺利，测试将显示为绿色。如果没有，可以单击测试查看失败原因。要快速跳转到测试背后的代码，请双击测试名称。

要从命令行运行测试，请在包含 `SpyStore.Dal.Tests` 项目文件夹的文件夹中打开命令提示符，然后输入：

```
dotnet test
```

## 测试 EF CRUD 操作

下一步是添加一个测试，演示如何使用 `SpyStoreContext` 的 `Categories` 属性添加 `Category` 记录。将以下代码添加到 `CategoryTests.cs` 类中：

```csharp
[Fact]
public void ShouldAddACategoryWithDbSet()
{
    var category = new Category { CategoryName = "Foo" };
    _db.Categories.Add(category);
    Assert.Equal(EntityState.Added, _db.Entry(category).State);
    Assert.True(category.Id < 0);
    Assert.Null(category.TimeStamp);
    _db.SaveChanges();
    Assert.Equal(EntityState.Unchanged, _db.Entry(category).State);
    Assert.NotNull(category.TimeStamp);
    Assert.Equal(1, _db.Categories.Count());
}
```

测试的第一部分创建一个新的 `Category` 实例，然后通过 `Add()` 方法将其添加到 `DbSet<Category>` 集合中。下一行确认 `EntityState` 被设置为 `EntityState.Added`。由数据库设置 `Id` 值的实体会被分配一个随机的负数。由于尚未填充，`TimeStamp` 属性为 `null`。

### 注意

要执行测试，请确保数据库实例正在运行。如果使用 Docker，请确保容器已启动并正在运行。

如前所述，在 `StoreContext` 上调用 `SaveChanges()` 会执行添加 SQL 语句，如果成功，会将所有已处理记录的 `EntityState` 设置为 `EntityState.Unchanged`，并填充数据库生成的字段。接下来的三个 `Assert` 验证了这一点。最后一个 `Assert` 验证 `Categories` 表中有一条记录。

### 注意

细心的测试者可能会注意到，我没有遵循单元测试的核心原则之一，因为我实际上将两个操作（`Add` 和 `SaveChanges`）与一系列断言混合在一起。这通常不是一个好主意，但本章涵盖的测试目的是用于教学 EF Core 测试，而非生产开发。

对于下一个测试，不再通过 `DbSet<Category>` 属性添加新记录，而是直接通过 `StoreContext` 类添加新记录。这实际上是唯一的改动。将上一个测试复制到一个名为 `ShouldAddCategoryWithContext` 的新测试中，并将第二行改为以下内容：

```csharp
_db.Add(category);
```

完整的测试如下所示：

```csharp
[Fact]
public void ShouldAddACategoryWithContext()
{
    var category = new Category { CategoryName = "Foo" };
    _db.Add(category);
    Assert.Equal(EntityState.Added, _db.Entry(category).State);
    Assert.True(category.Id < 0);
    Assert.Null(category.TimeStamp);
    _db.SaveChanges();
    Assert.Equal(EntityState.Unchanged, _db.Entry(category).State);
    Assert.NotNull(category.TimeStamp);
    Assert.Equal(1, _db.Categories.Count());
}
```

运行测试，可以看到它也能正常工作。其余测试使用 `DbSet<T>`（或可下载代码中用于测试的存储库）而不是 `DbContext` 来处理数据。这个测试是为了说明 `DbContext` 执行创建操作的能力。

### 测试检索所有 Category 记录

这个测试是一个简单示例，展示了以下 SQL 语句的等效操作：

```sql
SELECT * FROM STORE.Categories Order By CategoryName
```

添加一个新的 `Fact`，代码如下：

```csharp
[Fact]
public void ShouldGetAllCategoriesOrderedByName()
{
    _db.Categories.Add(new Category { CategoryName = "Foo" });
    _db.Categories.Add(new Category { CategoryName = "Bar" });
    _db.SaveChanges();
    var categories = _db.Categories.OrderBy(c=>c.CategoryName).ToList();
    Assert.Equal(2, _db.Categories.Count());
    Assert.Equal("Bar", categories[0].CategoryName);
    Assert.Equal("Foo", categories[1].CategoryName);
}
```

# 测试 Entity Framework Core 操作

这个 `Fact` 首先向数据库添加两条 `Category` 记录。EF 中的 LINQ 语句从 `DbSet<T>` 开始，在这个例子中，没有 `Where` 子句，但有一个 `OrderBy`。实际查询直到遍历列表或调用 `ToList` 时才会执行。在这个测试中，当调用 `ToList` 时，查询被执行并检索数据。断言检查确保 `Category` 记录确实被检索出来，并且顺序正确。

## 测试更新 Category 记录

这个测试演示了修改数据库中的记录。将以下代码添加到测试类中：

```csharp
[Fact]
public void ShouldUpdateACategory()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
_db.SaveChanges();
category.CategoryName = "Bar";
_db.Categories.Update(category);
Assert.Equal(EntityState.Modified, _db.Entry(category).State);
_db.SaveChanges();
Assert.Equal(EntityState.Unchanged, _db.Entry(category).State);
StoreContext context;
using (context = new StoreContextFactory().CreateDbContext(null))
{
Assert.Equal("Bar", context.Categories.First().CategoryName);
}
}
```

创建并保存一条新的 `Category` 记录后，更新该实例。测试确认 `EntityState` 被设置为 `EntityState.Modified`。调用 `SaveChanges` 后，测试确认状态恢复为 `EntityState.Unchanged`。测试的最后一部分创建一个新的 `StoreContext` 实例（以避免 DbTracker 中缓存带来的副作用），并确认 `CategoryName` 已被更改。Assert 使用了 `First` LINQ 方法，这相当于在 SQL 查询中添加 `Top 1`。`First` 方法也会立即执行查询，因此无需遍历结果或调用 `ToList`。

需要注意的是，`Update()` 仅适用于已更改的持久化记录。如果尝试对新的实体调用 `Update()`，EF 将抛出 `InvalidOperationException`。为了演示这一点，添加另一个包含以下代码的 `Fact`：

```csharp
[Fact]
public void ShouldNotUpdateANonAttachedCategory()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
category.CategoryName = "Bar";
Assert.Throws(
() => _db.Categories.Update(category));
}
```

这使用了 xUnit 的 `Assert`，用于确认是否抛出了指定类型的异常。如果抛出异常，测试通过。如果没有抛出异常，测试失败。

## 使用 Remove 方法测试删除类别记录

在测试类中创建一个新的 `Fact`，并输入以下代码：

```csharp
[Fact]
public void ShouldDeleteACategory()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
_db.SaveChanges();
Assert.Equal(1, _db.Categories.Count());
_db.Categories.Remove(category);
Assert.Equal(EntityState.Deleted, _db.Entry(category).State);
_db.SaveChanges();
Assert.Equal(EntityState.Detached, _db.Entry(category).State);
Assert.Equal(0, _db.Categories.Count());
}
```

此测试向 `Categories` 表中添加一条记录，并断言该记录已成功保存。接着，对 `DbSet<T>` 调用 `Remove` 方法，然后通过调用 `SaveChanges` 执行删除操作。**注意：** `Remove` 仅适用于被跟踪的实体。如果该实例未被跟踪，则必须先从数据库将其加载到 `ChangeTracker` 中才能删除，或者使用 `EntityState` 进行删除（将在下一节中展示）。最后的断言验证记录已被删除。

## 使用 EntityState 测试删除记录

为了演示如何使用 `EntityState` 删除记录，创建一个新的 `Fact`，并输入以下代码：

```csharp
[Fact]
public void ShouldDeleteACategoryWithTimestampData()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
_db.SaveChanges();
var context = new StoreContextFactory().CreateDbContext(null);
var catToDelete = new Category
{ Id = category.Id, TimeStamp = category.TimeStamp };
context.Entry(catToDelete).State = EntityState.Deleted;
var affected = context.SaveChanges();
Assert.Equal(1, affected);
}
```

该测试首先向数据库保存一条新的 `Category` 记录。然后创建一个新的 `StoreContext` 以避免任何缓存问题，接着创建一个新的 `Category` 实例，并从已保存的记录中分配 `Id` 和 `Timestamp` 值。该实体的 `EntityState` 被设置为 `EntityState.Deleted`，然后调用 `SaveChanges` 来持久化更改。最后的断言验证有一条记录受到影响。

## 测试并发检查

为了演示 EF 如何使用 `TimeStamp`，创建一个新的 `Fact`，并输入以下代码：

```csharp
[Fact]
public void ShouldNotDeleteACategoryWithoutTimestampData()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
_db.SaveChanges();
var context = new StoreContextFactory().CreateDbContext(null);
var catToDelete = new Category { Id = category.Id };
context.Categories.Remove(catToDelete);
var ex = Assert.Throws(
() => context.SaveChanges());
Assert.Equal(1, ex.Entries.Count);
Assert.Equal(category.Id, ((Category)ex.Entries[0].Entity).Id);
}
```

可下载的代码中还有 72 个测试供你探索。其中许多测试展示了更高级的测试功能，包括事务支持和测试类继承。

## 总结

本章完成了剩余章节所需的数据访问层。

下一节详细介绍了使用 Entity Framework Core 执行创建、读取、更新和删除操作。随后将 CRUD 功能封装到仓储中，减少了代码量并最大限度地提高了复用性。

接下来的部分涵盖了以编程方式处理数据库、迁移和数据初始化。

现在，你已经掌握了在绝大多数业务线应用程序中使用 Entity Framework Core 所需的知识。当然，本书无法涵盖其数量惊人的额外特性和功能。

最后一节展示了使用 xUnit 测试数据访问层的集成测试示例。这仅仅是冰山一角，本书 GitHub 仓库的可下载代码中还有更多测试可供探索。

下一章将介绍 ASP.NET Core，为构建 SpyStore 应用程序的 RESTful 服务和 Web 应用程序做准备。