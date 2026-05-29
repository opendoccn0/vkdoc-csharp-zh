# 添加事务处理方法

`BaseTest` 类中的最后两个方法将支持在事务中运行测试。这两个方法将接受一个 `Action` 委托作为唯一参数，创建显式事务，执行该 `Action`，然后回滚事务。由于 `ApplicationDbContext` 配置为在发生暂时性错误时启用重试，因此整个过程必须通过执行策略来执行。

`ExecuteInATransaction` 使用单个 `ApplicationDbContext` 实例执行。`ExecuteInASharedTransaction` 允许多个 `ApplicationDbContext` 实例共享一个事务。关于这些方法的更多用法将在本章后面介绍。现在，请将以下代码添加到 `BaseTest` 类中：

```csharp
protected void ExecuteInATransaction(Action actionToExecute)
{
    var strategy = Context.Database.CreateExecutionStrategy();
    strategy.Execute(() =>
    {
        using var trans = Context.Database.BeginTransaction();
        actionToExecute();
        trans.Rollback();
    });
}

protected void ExecuteInASharedTransaction(
    Action actionToExecute)
{
    var strategy = Context.Database.CreateExecutionStrategy();
    strategy.Execute(() =>
    {
        using IDbContextTransaction trans =
            Context.Database.BeginTransaction(
                IsolationLevel.ReadUncommitted);
        actionToExecute(trans);
        trans.Rollback();
    });
}
```

## 添加 EnsureDatabase 类

xUnit 测试框架提供了一种机制，可以在任何测试运行之前和之后执行代码。通常，这并不被认为是最佳实践，但在我们的场景中，我们希望确保在任何测试运行之前数据库已创建并加载了数据。在每个测试之前运行初始化代码会拖慢测试执行速度。实现 `IClassFixture<T>` 的测试类将在任何测试运行之前执行 `T` 的构造函数代码，并在所有测试完成后执行 `Dispose` 代码。

在 `/Base` 目录中添加一个名为 `EnsureAutoLotDatabaseTestFixture.cs` 的新公共密封类，并实现 `IDisposable`。添加以下 using 语句：

```csharp
using System;
using AutoLot.Dal.Initialization;
```

构造函数代码与 `BaseTest` 类类似，不同之处在于该类调用了 `SampleDataInitializer` 中的 `ClearAndReseedDatabase` 方法：

```csharp
public sealed class EnsureAutoLotDatabaseTestFixture :
    IDisposable
{
    public EnsureAutoLotDatabaseTestFixture()
    {
        var configuration = TestHelpers.GetConfiguration();
        var context = TestHelpers.GetContext(configuration);
        SampleDataInitializer.ClearAndReseedDatabase(context);
        context.Dispose();
    }

    public void Dispose()
    {
    }
}
```

## 添加 TestFixture 类

由于篇幅限制，我们不会测试所有实体，但足以演示本章的概念。在 `AutoLot.Dal.Tests` 文件夹中添加一个名为 `ContextTests` 的新文件夹，并向该文件夹中添加两个文件：`CarTests.cs` 和 `CustomerTests.cs`。将以下 using 语句添加到这两个文件中：

```csharp
using System.Collections.Generic;
using System.Linq;
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Tests.Base;
using Microsoft.EntityFrameworkCore;
using Xunit;
```

根据测试运行器的能力，xUnit 测试在测试夹具（类）内按顺序运行，但在不同测试夹具之间并行运行。这在执行与数据库交互的集成测试时可能会出现问题。可以通过为测试夹具指定集合名称来改变这一点。共享相同集合名称的夹具中的所有测试将按顺序运行。在两个类的顶部添加 `Collection` 属性：

```csharp
[Collection("Integration Tests")]
```

接下来，在两个类中继承 `BaseTest` 并实现 `IClassFixture` 接口：

```csharp
[Collection("Integration Tests")]
public class CustomerTests : BaseTest,
    IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
}

[Collection("Integration Tests")]
public class CarTests : BaseTest,
    IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
}
```

### Fact 和 Theory 方法

无参数的测试方法称为 Facts（使用 `Fact` 属性）。带参数的测试称为 Theories（使用 `Theory` 属性），并且可以运行多次迭代，每次向参数传递不同的值。

## 读取记录

从数据库数据创建实体实例通常涉及对 `DbSet<T>` 属性执行 LINQ 语句。LINQ 语句由数据库提供程序和 LINQ 转换引擎转换为 SQL，并从数据库中读取相应的数据。也可以使用 `FromSqlRaw` 或 `FromSqlInterpolated` 方法通过原始 SQL 字符串加载数据。加载到 `DbSet<T>` 集合中的实体默认会添加到 `ChangeTracker` 中，但也可以不进行跟踪加载（稍后介绍）。加载到无键 `DbSet<T>` 集合中的数据永远不会被跟踪。

如果相关实体已经加载到 `DbSet<T>` 中，EF Core 会将新实例沿导航属性连接起来。例如，如果 `Cars` 加载到 `DbSet<Car>` 集合中，然后相关的 `Orders` 加载到同一 `ApplicationDbContext` 实例的 `DbSet<Order>` 中，则 `Car.Orders` 导航属性将返回相关的 `Order` 实体，而无需重新查询数据库。

### 实体状态

当通过从数据库读取数据创建实体时，`EntityState` 被设置为 `Unchanged`。

### LINQ 查询

`DbSet<T>` 集合类型实现了（除其他接口外）`IQueryable<T>` 和 `IEnumerable<T>`。这允许使用 C# LINQ 命令创建查询以从数据库获取数据。虽然所有 C# LINQ 语句都可用于 `DbSet<T>` 集合类型，但某些 LINQ 语句可能不受数据库提供程序支持。不支持的 LINQ 语句无法转换为数据库提供程序的语言，并且会在客户端执行。除非不可转换的语句是 LINQ 命令的最后一条语句，否则将抛出异常。

> **注意**
>
> 本书并非完整的 LINQ 参考，仅展示几个示例。有关更多 LINQ 查询示例，微软已在 [`https://code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b`](https://code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b) 发布了 101 个 LINQ 示例。

#### LINQ 执行

提醒一下，当使用 LINQ 查询数据库以获取实体列表时，查询不会执行，直到对查询进行迭代、转换为 `List<T>` 或绑定到列表控件（如数据网格）。对于单条记录查询，当单条记录调用添加到 LINQ 语句时，该语句即被执行。

#### 获取所有记录

要获取表的所有记录，只需直接使用 `DbSet<T>` 属性。由于我们将其定义为 `IEnumerable`，因此应调用 `ToList()` 将其转换为 `List<T>`。在 `CustomerTests` 类中，添加以下 Fact：

```csharp
[Fact]
public void ShouldGetAllOfTheCustomers()
{
    var cars = Context.Customers.ToList();
    Assert.Equal(5, cars.Count);
}
```

加粗的行从 `DbSet<Customer>` 属性中获取所有值（`ToList()` 对数据库执行查询）。这会被转换为：

# 全局查询过滤器

```sql
Select * from dbo.Customers
```

该方法的最后一行断言返回的记录数符合我们的预期。

上述查询的一个问题是实体上可能存在全局查询过滤器。打开 `CarTests.cs` 类并添加以下测试：

```csharp
[Fact]
public void ShouldReturnNoCarsWithQueryFilterNotSet()
{
    var cars = Context.Cars.ToList();
    Assert.Empty( cars);
}
```

你可能会期望返回一些汽车，而不是一个空列表，或者认为数据库中没有记录。实际情况是，`Car` 实体上的查询过滤器排除了所有汽车。该过滤器位于 `ApplicationDbContext` 的 `OnModelCreating` 重写中，此处列出以供参考：

```csharp
modelBuilder.Entity(entity => {
    entity.HasQueryFilter(c => c.MakeId == MakeId);
});
```

`MakeId` 属性未在 `ApplicationDbContext` 上设置，因此默认为零 (0)。该过滤器排除了所有 `MakeId` 不等于零的记录，而在我们的数据中，这排除了所有记录。

## 禁用查询过滤器

要禁用全局查询过滤器，请在 LINQ 查询中添加 `IgnoreQueryFilters` 方法。这会禁用查询中所有实体上的所有过滤器。如果实体上有多个过滤器，并且其中一些过滤器是必需的，则必须使用 `Where` 方法重新应用它们。

将以下测试添加到 `CarTests` 类中，该测试禁用了查询过滤器并返回所有记录：

```csharp
[Fact]
public void ShouldGetAllOfTheCars()
{
    var cars = Context.Cars.IgnoreQueryFilters().ToList();
    Assert.Equal(9, cars.Count);
}
```

## 使用查询过滤器

要在我们的示例中使用 `Car` 实体上的查询过滤器，必须在执行查询之前设置 `ApplicationDbContext` 上的 `MakeId`。以下 `Theory` 使用 `InlineData` 属性将值传递给测试参数。第一个参数是 Make Id，第二个参数是该制造商预期的汽车数量。

```csharp
[Theory]
[InlineData(1, 1)]
[InlineData(2, 1)]
[InlineData(3, 1)]
[InlineData(4, 2)]
[InlineData(5, 3)]
[InlineData(6, 1)]
public void ShouldGetTheCarsByMake(
    int makeId, int expectedCount)
{
    Context.MakeId = makeId;
    var cars = Context.Cars.ToList();
    Assert.Equal(expectedCount, cars.Count);
}
```

当使用 `FromSqlRaw` 或 `FromSqlInterpolated` 时，查询过滤器也会被应用。这两种方法稍后会介绍，但以下是显示查询过滤器仍在生效的测试：

```csharp
[Fact]
public void ShouldNotGetTheCarsUsingFromSql()
{
    var entity =
        Context.Model.FindEntityType($"{typeof(Car).FullName}");
    var tableName = entity.GetTableName();
    var schemaName = entity.GetSchema();
    var cars = Context.Cars
        .FromSqlRaw($"Select * from {schemaName}.{tableName}")
        .ToList();
    Assert.Empty(cars);
}

[Fact]
public void ShouldGetTheCarsUsingFromSqlWithIgnoreQueryFilters()
{
    var entity =
        Context.Model.FindEntityType($"{typeof(Car).FullName}");
    var tableName = entity.GetTableName();
    var schemaName = entity.GetSchema();
    var cars = Context.Cars
        .FromSqlRaw($"Select * from {schemaName}.{tableName}")
        .IgnoreQueryFilters()
        .ToList();
    Assert.Equal(9, cars.Count);
}

[Theory]
[InlineData(1, 1)]
[InlineData(2, 1)]
[InlineData(3, 1)]
[InlineData(4, 2)]
[InlineData(5, 3)]
[InlineData(6, 1)]
public void ShouldGetTheCarsByMakeUsingFromSql(int makeId, int expectedCount)
{
    Context.MakeId = makeId;
    var entity =
        Context.Model.FindEntityType($"{typeof(Car).FullName}");
    var tableName = entity.GetTableName();
    var schemaName = entity.GetSchema();
    var cars = Context.Cars
        .FromSqlRaw($"Select * from {schemaName}.{tableName}")
        .ToList();
    Assert.Equal(expectedCount, cars.Count);
}
```

# 检索单条记录

有两种主要方法可以通过查询仅返回单条记录：`First` 和 `Single`。两者都返回与查询条件匹配的第一条记录（基于排序语句，如果未指定排序，则基于数据库顺序）。使用 `Single` 时，如果有多条记录与查询匹配，则会抛出异常。当调用 `First` 或 `Single` 方法时，会立即执行。

如果找不到与查询匹配的记录，`First`/`Single` 方法会抛出异常。这些方法还有其他的变体，包括 `FirstOrDefault` 和 `SingleOrDefault`。当使用 `-OrDefault` 版本时，如果查询未返回任何数据，则会返回该类型的默认值。

## 使用 First

当使用无参数形式的 `First` 和 `FirstOrDefault` 时，将返回第一条记录（基于数据库顺序或任何前置的 where 子句）。这两种方法也可以接受一个 `Expression<Func<Customer, bool>>`（一个 lambda 表达式）来缩小结果集。过滤将在下一节“过滤和排序记录”中介绍。将以下测试添加到 `CustomerTests` 类中以演示如何使用 `First()`：

```csharp
[Fact]
public void FirstGetFirstMatchingRecord()
{
    //获取第一条记录，按数据库顺序
    var customer = Context.Customers.First();
    Assert.Equal(1,customer.Id);
}

[Fact]
public void FirstShouldThrowExceptionIfNoneMatch()
{
    //基于 Id 过滤。由于没有匹配项而抛出异常
    Assert.Throws(
        ()=> Context.Customers.First(x=>x.Id == 10));
}

[Fact]
public void FirstOrDefaultShouldReturnDefaultIfNoneMatch()
{
    //Expression> 是一个 lambda 表达式
    Expression> expression = x=>x.Id == 10;
    //未找到时返回 null
    var customer = Context.Customers.FirstOrDefault(expression);
    Assert.Null(customer);
}
```

对于上述包含 lambda 表达式的示例，等效的 SQL 语句如下：

```sql
Select * from dbo.Customers where Id = 10
```

## 使用 Single

当使用无参数形式的 `Single` 和 `SingleOrDefault` 时，将返回第一条记录（基于数据库顺序或任何前置的 `where` 子句）。这两种方法也可以接受一个 `Expression<Func<Customer, bool>>` 来缩小结果集。如果有多条记录与查询匹配，`Single` 和 `SingleOrDefault` 会抛出异常。如果没有记录与语句匹配，`Single` 会抛出异常。

将以下测试添加到 `CustomerTests` 类中以演示如何使用 `Single()`：

```
[Fact]
public void GetOneMatchingRecordWithSingle()
{
//获取第一条记录，按数据库顺序
var customer = Context.Customers.Single(x=>x.Id == 1);
Assert.Equal(1,customer.Id);
}
[Fact]
public void SingleShouldThrowExceptionIfNoneMatch()
{
//基于 Id 过滤。由于没有匹配项而抛出异常
Assert.Throws(
()=> Context.Customers.Single(x=>x.Id == 10));
}
[Fact]
public void SingleShouldThrowExceptionIfMoreThenOneMatch()
{
//基于 Id 过滤。由于没有匹配项而抛出异常
Assert.Throws(()=> Context.Customers.Single());
}
[Fact]
public void SingleOrDefaultShouldReturnDefaultIfNoneMatch()
{
//Expression> 是一个 lambda 表达式
Expression> expression = x=>x.Id == 10;
//未找到时返回 null
var customer =
Context.Customers.SingleOrDefault(expression);
Assert.Null(customer);
}
```

## 筛选记录

`Where` 方法用于从 `DbSet<T>` 中筛选记录。与 `First[OrDefault]` 和 `Single[OrDefault]` 类似，`where` 子句通过 lambda 表达式指定。与之前的示例不同，多个 `Where` 方法可以流畅地链式调用，以动态构建查询。链式调用的 `Where` 方法始终以 *and* 子句的形式组合。要创建 *or* 语句，请使用同一个 `Where` 子句。

在 `First`/`Single` 示例中，你已经看到了一些筛选操作的实际应用。当访问自有表的属性时，必须通过实体上的自有属性名称，然后再访问其属性。例如，要获取 `Customer` 的 `LastName`，请使用以下代码：

```
Var fName = customerInstance.PersonalInformation.LastName
```

添加以下演示各种记录筛选器的测试：

```
[Fact]
public void ShouldGetCustomersWithLastNameWithW()
{
var customers =
Context.Customers.Where(x =>
x.PersonalInformation.LastName.StartsWith("W"))
.ToList();
Assert.Equal(2, customers.Count);
}
[Fact]
public void ShouldGetCustomersWithLastNameWithWAndFirstNameM()
{
var customers =
Context.Customers.Where(x =>
x.PersonalInformation.LastName.StartsWith("W"))
.Where(x=>
x.PersonalInformation.FirstName.StartsWith("M"))
.ToList();
Assert.Single(customers);
}
[Fact]
public void ShouldGetCustomersWithLastNameWithWOrH()
{
var customers =
Context.Customers.Where(x =>
x.PersonalInformation.LastName.StartsWith("W") ||
x.PersonalInformation.LastName.StartsWith("H"))
.ToList();
Assert.Equal(3, customers.Count);
}
```

## 排序记录

`OrderBy` 和 `OrderByDescending` 方法分别用于设置查询的升序和降序排序。如果需要后续排序，请使用 `ThenBy` 和 `ThenByDescending` 方法。排序操作如下代码所示：

```
[Fact]
public void ShouldSortByFirstNameThenLastName()
{
var customers = Context.Customers
.OrderBy(x => x.PersonalInformation.LastName)
.ThenBy(x => x.PersonalInformation.FirstName).ToList();
}
```

## 预先加载相关数据

通过导航属性关联的实体可以使用预先加载在一次查询中实例化。`Include` 和 `ThenInclude` 方法在查询中创建表之间的连接。`Include` 作用于主体实体（`DbSet<T>`），而 `ThenInclude` 方法将前一个 `Include` 中的实体作为主体实体。

必需的关系将使用内连接，而可选关系将使用左连接。将以下测试添加到 `CarTests.cs` 类中：

```
[Fact]
public void ShouldGetAllOfTheCarsWithMakes()
{
var cars = Context.Cars.IgnoreQueryFilters()
.Include(c => c.MakeNavigation)
.ToList();
Assert.Equal(9, cars.Count);
}
[Fact]
public void ShouldGetCarsOnOrderWithRelatedProperties()
{
var cars = Context.Cars.IgnoreQueryFilters()
.Where(c => c.Orders.Any())
.Include(c => c.MakeNavigation)
.Include(c => c.Orders)
.ThenInclude(o => o.CustomerNavigation)
.ToList();
Assert.Equal(4, cars.Count);
cars.ForEach(c =>
{
Assert.NotNull(c.MakeNavigation);
Assert.NotNull(c.Orders.ToList()[0].CustomerNavigation);
});
}
```

第一个测试将 `MakeNavigation` 属性添加到结果中，执行内连接，生成的 SQL 如下：

```
SELECT [i].[Id], [i].[Color], [i].[MakeId], [i].[PetName], [i].[TimeStamp], [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [Makes] AS [m] ON [i].[MakeId] = [m].[Id]
```

第二个测试使用了两组相关数据。第一组是获取 Make 信息（与上一个测试相同），第二组是获取 Orders，然后获取附加到 Orders 的 Customers。整个测试还过滤掉了有任何订单的 Car 记录。可选关系会生成左连接。

## 显式加载相关数据

如果在加载主体实体之后需要加载相关数据，可以通过后续的数据库调用从数据库中检索相关实体。这是通过派生 `DbContext` 上的 `Entry` 方法触发的。当加载一对多关系中“多”端的实体时，请使用 `Entry` 结果上的 `Collection` 方法。要加载一对多关系（或一对一关系）中“一”端的实体，请使用 `Reference` 方法。以下代码展示了加载相关数据的两种选项：

# 使用 LINQ 进行 SQL 查询

## 非跟踪查询

通过 LINQ 或 `FromSql` 方法调用从数据库实例化的实体默认会被添加到 `ChangeTracker` 中。如果数据以只读方式使用，将实体排除在 `ChangeTracker` 之外可以带来轻微的性能提升。要禁用跟踪，请将 `AsNoTracking` 方法添加到 LINQ 语句中，如下所示：

```csharp
context.Customers.AsNoTracking().ToList();
```

要为整个 `ApplicationDbContext` 禁用跟踪，请在 `ChangeTracker` 上设置 `QueryTrackingBehavior`，如下所示：

```csharp
context.ChangeTracker.QueryTrackingBehavior=
QueryTrackingBehavior.NoTracking
```

如果特定查询的 LINQ 语句过于复杂，或者测试显示性能不理想，则可以使用 `DbSet<T>` 集合类型的 `FromSqlRaw` 或 `FromSqlInterpolated` 方法，通过原始 SQL 语句检索数据。SQL 语句可以是 T-SQL 选择语句、存储过程或表值函数。如果查询是开放式查询（不带终止分号的 T-SQL 语句），则可以将其他 LINQ 语句添加到 `FromSql` 方法，并且所有代码都在服务器端执行。如果查询是终止的，则必须首先执行它，然后后续调用将作为 LINQ to Objects 在客户端执行。

`FromSqlRaw` 完全按照输入的方式执行查询。`FromSqlInterpolated` 使用 C# 字符串插值，然后将插值后的值转换为参数。以下三个测试（其中两个之前已展示）展示了使用这两种方法的示例：

```csharp
[Fact]
public void ShouldNotGetTheCarsUsingFromSql()
{
var entity = Context.Model
.FindEntityType($"{typeof(Car).FullName}");
var tableName = entity.GetTableName();
var schemaName = entity.GetSchema();
var cars = Context.Cars
.FromSqlRaw($"Select * from {schemaName}.{tableName}")
.ToList();
Assert.Empty(cars);
}
[Fact]
public void ShouldGetTheCarsUsingFromSqlWithIgnoreQueryFilters()
{
var entity = Context.Model
.FindEntityType($"{typeof(Car).FullName}");
var tableName = entity.GetTableName();
var schemaName = entity.GetSchema();
var cars = Context.Cars
.FromSqlRaw($"Select * from {schemaName}.{tableName}")
.IgnoreQueryFilters()
.ToList();
Assert.Equal(9, cars.Count);
}
[Fact]
public void ShouldGetOneCarUsingInterpolation()
{
var carId = 1;
var car = Context.Cars
.FromSqlInterpolated(
$"Select * from dbo.Inventory where Id = {carId}")
.Include(x=>x.MakeNavigation)
.IgnoreQueryFilters()
.First();
Assert.Equal("Black",car.Color);
Assert.Equal("VW",car.MakeNavigation.Name);
}
```

使用 `FromSql` 方法时有一些规则。SQL 语句返回的列必须与模型上映射的列匹配，必须返回所有列，并且不能返回相关数据。

对于开放式查询，可以使用其他 LINQ 方法加载相关数据，如第三个测试所示。

---

```csharp
[Fact]
public void ShouldGetRelatedInformationExplicitly()
{
var car = Context.Cars.IgnoreQueryFilters()
.First(x => x.Id == 1);
Assert.Null(car.MakeNavigation);
Context.Entry(car).Reference(c=>c.MakeNavigation).Load();
Assert.NotNull(car.MakeNavigation);
Assert.Empty(car.Orders);
Context.Entry(car).Collection(c=>c.Orders).Load();
Assert.Single(car.Orders);
}
```

数据库执行发生在调用 `Load` 方法时。