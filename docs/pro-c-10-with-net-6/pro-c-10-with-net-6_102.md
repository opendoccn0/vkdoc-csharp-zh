# 第 24 章 ■ 测试驱动 AutoLot

`ExecuteInASharedTransaction()`方法允许多个`ApplicationDbContext`实例共享单个事务。将以下代码添加到`BaseTest`类中：

```csharp
protected void ExecuteInASharedTransaction(Action<IDbContextTransaction> actionToExecute)
{
    var strategy = Context.Database.CreateExecutionStrategy();
    strategy.Execute(() =>
    {
        using IDbContextTransaction trans =
            Context.Database.BeginTransaction(IsolationLevel.ReadUncommitted);
        actionToExecute(trans);
        trans.Rollback();
    });
}
```

## 添加 EnsureAutoLotDatabase Test Fixture 类

xUnit 测试框架提供了一种机制，可以在运行任何测试之前（称为*fixture setup*）和所有测试运行之后（称为*fixture teardown*）执行代码。通常不推荐这种做法，但在我们的案例中，我们希望确保数据库在*任何*测试运行之前被创建并加载数据，而不是在*每个*测试运行之前。实现`IClassFixture<T>`（其中`T: TestFixtureClass`）的测试类将在任何测试运行之前执行`T`（`TestFixtureClass`）的构造函数代码，而`Dispose()`代码将在所有测试完成后运行。

在`Base`目录中添加一个名为`EnsureAutoLotDatabaseTestFixture.cs`的新类，并实现`IDisposable`。将类设为`public`和`sealed`，并添加以下`using`语句：

```csharp
namespace AutoLot.Dal.Tests.Base;

public sealed class EnsureAutoLotDatabaseTestFixture : IDisposable
{
    //add implementation code here
    public void Dispose()
    {
    }
}
```

构造函数代码使用`TestHelpers`类获取`IConfiguration`实例，然后获取`ApplicationDbContext`实例。接下来，它调用`SampleDataInitializer`中的`ClearAndReseedDatabase()`方法。最后一行释放上下文实例。在我们的示例中，`Dispose()`方法没有任何代码，但需要实现以满足`IDisposable`接口。以下清单显示了更新后的构造函数：

```csharp
public EnsureAutoLotDatabaseTestFixture()
{
    var configuration = TestHelpers.GetConfiguration();
    var context = TestHelpers.GetContext(configuration);
    SampleDataInitializer.ClearAndReseedDatabase(context);
    context.Dispose();
}
```

## 添加集成测试类

下一步是添加将包含自动化测试的类。这些类被称为*test fixtures*。在`AutoLot.Dal.Tests`文件夹中添加一个名为`IntegrationTests`的新文件夹，并向该文件夹添加五个文件：`CarTests.cs`、`CustomerOrderViewModelTests.cs`、`CustomerTests.cs`、`MakeTests.cs`和`OrderTests.cs`。

根据测试运行器的能力，xUnit 测试在测试夹具（类）内串行运行，但在不同测试夹具之间并行运行。当执行与数据库交互的集成测试时，这可能会带来问题。使用单个数据库实例的并行数据库测试可能导致阻塞、产生错误结果，并且通常问题重重。

通过将测试夹具添加到同一个测试集合中，可以将 xUnit 测试执行更改为跨测试夹具串行运行。测试集合通过类上的`Collection`属性按名称定义。在所有四个类的顶部添加以下`Collection`属性：

```csharp
[Collection("Integration Tests")]
```

接下来，从`BaseTest`继承并在两个类中实现`IClassFixture`接口。添加一个构造函数以接收`ITestOutputHelper`实例并将其传递给基类。将每个类更新为以下内容：

```csharp
//CarTests.cs
namespace AutoLot.Dal.Tests.IntegrationTests;

[Collection("Integation Tests")]
public class CarTests
    : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    public CarTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
    }
}

//CustomerOrderViewModelTests.cs
namespace AutoLot.Dal.Tests.IntegrationTests;

[Collection("Integation Tests")]
public class CustomerOrderViewModelTests
    : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    public CustomerOrderViewModelTests(ITestOutputHelper outputHelper)
        : base(outputHelper)
    {
    }
}
```



```csharp
//CustomerTests.cs

namespace AutoLot.Dal.Tests.IntegrationTests;

[Collection("Integation Tests")]
public class CustomerTests
    : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    public CustomerTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
    }
}

//MakeTests.cs

namespace AutoLot.Dal.Tests.IntegrationTests;

[Collection("Integation Tests")]
public class MakeTests
    : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    public MakeTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
    }
}

//OrderTests.cs

namespace AutoLot.Dal.Tests.IntegrationTests;

[Collection("Integation Tests")]
public class OrderTests
    : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    public OrderTests(ITestOutputHelper outputHelper):base(outputHelper)
    {
    }
}
```

对于 `CarTests` 类，更新构造函数以创建 `CarRepo` 的实例，并将该实例赋值给一个私有的只读类级变量。重写 `Dispose()` 方法，并在该方法中释放该仓库。

```csharp
[Collection("Integration Tests")]
public class CarTests : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    private readonly ICarRepo _carRepo;

    public CarTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
        _carRepo = new CarRepo(Context);
    }

    public override void Dispose()
    {
        _carRepo.Dispose();
        base.Dispose();
    }
}
```

对 `CustomerOrderViewModelTests` 类重复此过程，但使用 `CustomerOrderViewModelRepo`：

```csharp
[Collection("Integration Tests")]
public class CustomerOrderViewModelTests : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    private readonly ICustomerOrderViewModelRepo _repo;

    public CustomerOrderViewModelTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
        _repo = new CustomerOrderViewModelRepo(Context);
    }

    public override void Dispose()
    {
        _repo.Dispose();
        base.Dispose();
    }
}
```

`CustomerTests` 类的设置更简单，因为它不使用 `CustomerRepo`：

```csharp
[Collection("Integration Tests")]
public class CustomerTests : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    public CustomerOrderViewModelTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
    }
}
```

`MakeTests` 类也需要同样的过程，使用 `MakeRepo`：

```csharp
[Collection("Integration Tests")]
public class MakeTests : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    private readonly IMakeRepo _repo;

    public MakeTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
        _repo = new MakeRepo(Context);
    }

    public override void Dispose()
    {
        _repo.Dispose();
        base.Dispose();
    }
}
```

最后的仓库更新在 `OrderTests` 类中，使用 `OrderRepo`：

```csharp
[Collection("Integration Tests")]
public class OrderTests : BaseTest, IClassFixture<EnsureAutoLotDatabaseTestFixture>
{
    private readonly IOrderRepo _repo;

    public OrderTests(ITestOutputHelper outputHelper) : base(outputHelper)
    {
        _repo = new OrderRepo(Context);
    }

    public override void Dispose()
    {
        _repo.Dispose();
        base.Dispose();
    }
}
```

## 查询数据库

回顾一下，从数据库数据创建实体实例涉及对 `DbSet<T>` 属性执行 LINQ 语句或 SQL 语句（使用 `FromSqlRaw()`/`FromSqlInterpolated()`）。使用 LINQ 时，语句由数据库提供程序和 LINQ 转换引擎转换为 SQL，并从数据库中读取相应的数据。也可以使用 `FromSqlRaw()` 或 `FromSqlInterpolated()` 方法加载数据，这些方法使用原始 SQL 字符串，并可选择性地附加其他 LINQ 语句。加载到 `DbSet<T>` 集合中的实体默认会添加到 `ChangeTracker` 中，但也可以不进行跟踪加载。加载到无键 `DbSet<T>` 集合中的数据永远不会被跟踪。

如果相关实体已经加载到 `DbSet<T>` 中，EF Core 将沿着导航属性连接新实例。例如，如果 `Cars` 被加载到 `DbSet<Car>` 集合中，然后相关的 `Orders` 被加载到同一个 `ApplicationDbContext` 实例的 `DbSet<Order>` 中，那么 `Car.Orders` 导航属性将返回相关的 `Order` 实体，而无需重新查询数据库。

这里演示的许多方法都有可用的异步版本。LINQ 查询的语法在结构上是相同的，因此我将只演示非异步版本。

### LINQ 查询

`DbSet<T>` 集合类型实现了（除其他接口外）`IQueryable<T>`。这允许使用 C# LINQ 命令创建查询以从数据库获取数据。虽然所有 C# LINQ 语句都可用于 `DbSet<T>` 集合类型，但某些 LINQ 语句可能不受数据库提供程序支持，并且 EF Core 会添加额外的 LINQ 语句。无法转换为数据库提供程序查询语言的不受支持的 LINQ 语句将引发运行时异常。某些不可转换的 LINQ 语句如果是 LINQ 链中的最后一条语句，则会在客户端执行；但是，其他语句（例如与范围一起使用的 `Take()` 方法的更新）仍会引发错误，除非首先使用 `ToList()` 或类似构造执行查询。

### LINQ 执行

在可以使用 `ToQueryString()` 的地方，下一节中的测试会将此值设置为一个变量（`qs`），并使用 `ITestOutputHelper` 输出到测试结果中，以便您在运行测试时检查查询。

### 获取所有记录

要获取表的所有记录，只需直接使用 `DbSet<T>` 属性，无需任何 LINQ 语句。将以下 `Fact` 添加到 `CustomerTests.cs` 类中：

```csharp
[Fact]
public void ShouldGetAllOfTheCustomers()
{
    var qs = Context.Customers.ToQueryString();
    var customers = Context.Customers.ToList();
    Assert.Equal(5, customers.Count);
}
```

该语句被转换为以下 SQL：

```sql
SELECT [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
```

同样的过程也适用于无键实体，例如 `CustomerOrderViewModel`，它被配置为从 `CustomerOrderView` 获取数据。将以下测试添加到 `CustomerOrderViewModelTest.cs` 类中，以演示从视图中获取数据：

```csharp
[Fact]
public void ShouldGetAllViewModels()
{
    var qs = Context.CustomerOrderViewModels.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    List<Models.ViewModels.CustomerOrderViewModel> list =
        Context.CustomerOrderViewModels.ToList();
    Assert.NotEmpty(list);
    Assert.Equal(5, list.Count);
}
```

该语句被转换为以下 SQL：

```sql
SELECT [c].[Color], [c].[DateBuilt], [c].[Display], [c].[FirstName],
[c].[IsDrivable], [c].[LastName], [c].[Make], [c].[PetName], [c].[Price]
FROM [CustomerOrderView] AS [c]
```

### 筛选记录

`CustomerTests` 类中的以下测试演示了查询姓氏以 *W* 开头的客户（不区分大小写）：

```csharp
[Fact]
public void ShouldGetCustomersWithLastNameW()
{
    IQueryable<Customer> query = Context.Customers
        .Where(x => x.PersonInformation.LastName.StartsWith("W"));
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    List<Customer> customers = query.ToList();
    Assert.Equal(2, customers.Count);
    foreach (var customer in customers)
    {
        var pi = customer.PersonInformation;
        Assert.StartsWith("W", pi.LastName, StringComparison.OrdinalIgnoreCase);
    }
}
```

该 LINQ 查询被转换为以下 SQL：

```sql
SELECT [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [dbo].[Customers] AS [c]
WHERE [c].[LastName] IS NOT NULL AND ([c].[LastName] LIKE N'W%')
```

`CustomerTests` 类中的下一个测试演示了在 LINQ 查询中链式调用 `Where()` 方法，以



查找姓氏以`W`开头且名字以`M`开头的客户。请注意，由于 SQL Server 不区分大小写，这些查询也不区分大小写：

```
[Fact]
public void ShouldGetCustomersWithLastNameWAndFirstNameM()
{
    IQueryable<Customer> query = Context.Customers
        .Where(x => x.PersonInformation.LastName.StartsWith("W"))
        .Where(x => x.PersonInformation.FirstName.StartsWith("M"));
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    List<Customer> customers = query.ToList();
    Assert.Single(customers);
    foreach (var customer in customers)
    {
        var pi = customer.PersonInformation;
        Assert.StartsWith("W", pi.LastName, StringComparison.OrdinalIgnoreCase);
        Assert.StartsWith("M", pi.FirstName, StringComparison.OrdinalIgnoreCase);
    }
}
```

`CustomerTests`类中的这个测试使用单个`Where()`方法（而不是两个链式方法）重复相同的筛选条件：

```
[Fact]
public void ShouldGetCustomersWithLastNameWAndFirstNameM()
{
    IQueryable<Customer> query = Context.Customers
        .Where(x => x.PersonInformation.LastName.StartsWith("W") &&
                    x.PersonInformation.FirstName.StartsWith("M"));
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    List<Customer> customers = query.ToList();
    Assert.Single(customers);
    foreach (var customer in customers)
    {
        var pi = customer.PersonInformation;
        Assert.StartsWith("W", pi.LastName, StringComparison.OrdinalIgnoreCase);
        Assert.StartsWith("M", pi.FirstName, StringComparison.OrdinalIgnoreCase);
    }
}
```

两个查询都被转换为以下 SQL：

```sql
SELECT [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [dbo].[Customers] AS [c]
WHERE ([c].[LastName] IS NOT NULL AND ([c].[LastName] LIKE N'W%'))
  AND ([c].[FirstName] IS NOT NULL AND ([c].[FirstName] LIKE N'M%'))
```

`CustomerTests`类中的下一个测试演示了查询姓氏以`W`（不区分大小写）**或**姓氏以`H`（不区分大小写）开头的客户：

```
[Fact]
public void ShouldGetCustomersWithLastNameWOrH()
{
    IQueryable<Customer> query = Context.Customers
        .Where(x => x.PersonInformation.LastName.StartsWith("W") ||
                    x.PersonInformation.LastName.StartsWith("H"));
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    List<Customer> customers = query.ToList();
    Assert.Equal(3, customers.Count);
    foreach (var customer in customers)
    {
        var pi = customer.PersonInformation;
        Assert.True(
            pi.LastName.StartsWith("W", StringComparison.OrdinalIgnoreCase) ||
            pi.LastName.StartsWith("H", StringComparison.OrdinalIgnoreCase));
    }
}
```

这被转换为以下 SQL：

```sql
SELECT [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [dbo].[Customers] AS [c]
WHERE ([c].[LastName] IS NOT NULL AND ([c].[LastName] LIKE N'W%'))
   OR ([c].[LastName] IS NOT NULL AND ([c].[LastName] LIKE N'H%'))
```

`CustomerTests`类中的以下测试也查询姓氏以`W`（不区分大小写）**或**姓氏以`H`（不区分大小写）开头的客户。此测试演示了使用`EF.Functions.Like()`方法。请注意，您必须自己包含通配符（`%`）。

```
[Fact]
public void ShouldGetCustomersWithLastNameWOrH()
{
    IQueryable<Customer> query = Context.Customers
        .Where(x => EF.Functions.Like(x.PersonInformation.LastName, "W%") ||
                    EF.Functions.Like(x.PersonInformation.LastName, "H%"));
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    List<Customer> customers = query.ToList();
    Assert.Equal(3, customers.Count);
}
```

这被转换为以下 SQL（注意它不检查`NULL`）：

```sql
SELECT [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
WHERE ([c].[LastName] LIKE N'W%') OR ([c].[LastName] LIKE N'H%')
```

`CarTests.cs`类中的以下测试使用`Theory`来查询`Inventory`表中基于指定`MakeId`的`Car`记录数量（无论是否可驾驶）：

```
[Theory]
```


```csharp
[InlineData(1, 2)]
[InlineData(2, 1)]
[InlineData(3, 1)]
[InlineData(4, 2)]
[InlineData(5, 3)]
[InlineData(6, 1)]

public void ShouldGetTheCarsByMake(int makeId, int expectedCount)
{
    IQueryable<Car> query = Context.Cars.IgnoreQueryFilters().Where(x => x.MakeId == makeId);
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var cars = query.ToList();
    Assert.Equal(expectedCount, cars.Count);
}
```

每个 `InlineData` 行在测试运行器中都会成为一个独立的测试。在此示例中，会处理六个测试，并对数据库执行六次查询。以下是其中一个测试的 SQL（该 `Theory` 中其他测试的查询唯一区别在于 `MakeId` 的值）：

```sql
DECLARE @__makeId_0 int = 1;

SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
       [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[MakeId] = @__makeId_0
```

下一个测试使用 `Car` 仓库来获取每个 `Make` 的记录数。由于 `GetCarsBy()` 方法保留了查询过滤器，因此当 `MakeId` 为 1 时，会少一条记录。

```csharp
[Theory]
[InlineData(1, 1)]
[InlineData(2, 1)]
[InlineData(3, 1)]
[InlineData(4, 2)]
[InlineData(5, 3)]
[InlineData(6, 1)]

public void ShouldGetTheCarsByMakeUsingTheRepo(int makeId, int expectedCount)
{
    var qs = _carRepo.GetAllBy(makeId).AsQueryable().ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var cars = _carRepo.GetAllBy(makeId).ToList();
    Assert.Equal(expectedCount, cars.Count);
}
```

检查生成的查询时，可以看到排除了不可驾驶记录的查询过滤器：

```sql
DECLARE @__makeId_0 int = 1;

SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
       [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp], [m].[Id],
       [m].[Name], [m].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND ([i].[MakeId] = @__makeId_0)
ORDER BY [i].[PetName]
```

## 排序记录

回顾一下，排序是通过使用 `OrderBy()`/`OrderByDescending()` 实现的。如果需要多个排序层级，则为每个后续属性添加 `ThenBy()`/`ThenByDescending()`。不同属性的升序和降序排序可以结合使用，如下面 `CustomerTests.cs` 文件中的测试所示：

```csharp
[Fact]
public void ShouldSortByLastNameThenFirstName()
{
    //先按姓氏排序，再按名字排序
    var query = Context.Customers
        .OrderBy(x => x.PersonInformation.LastName)
        .ThenByDescending(x => x.PersonInformation.FirstName);

    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var customers = query.ToList();

    for (int x = 0; x < customers.Count - 1; x++)
    {
        Compare(customers[x].PersonInformation, customers[x + 1].PersonInformation);
    }

    static void Compare(Person p1, Person p2)
    {
        var compareValue = string.Compare(p1.LastName, p2.LastName,
            StringComparison.CurrentCultureIgnoreCase);
        Assert.True(compareValue <= 0);

        if (compareValue == 0)
        {
            //名字降序排序
            Assert.True(string.Compare(p1.FirstName, p2.FirstName,
                StringComparison.CurrentCultureIgnoreCase) >= 0);
        }
    }
}
```

上述 LINQ 查询会被翻译成以下 SQL：

```sql
SELECT [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [dbo].[Customers] AS [c]
ORDER BY [c].[LastName], [c].[FirstName] DESC
```

## 反向排序记录

`Reverse()` 方法会反转整个排序顺序，如下一个测试所示：

```csharp
[Fact]
public void ShouldSortByFirstNameThenLastNameUsingReverse()
{
    //先按姓氏排序，再按名字降序排序，然后反转排序顺序
    var query = Context.Customers
        .OrderBy(x => x.PersonInformation.LastName)
        .ThenByDescending(x => x.PersonInformation.FirstName)
        .Reverse();

    var qs = query.ToQueryString();
    var customers = query.ToList();

    //如果只有一个客户，则无需测试
    if (customers.Count <= 1) { return; }

    for (int x = 0; x < customers.Count - 1; x++)
    {
        var pi1 = customers[x].PersonInformation;
```


`var pi2 = customers[x + 1].PersonInformation;`

`var compareLastName = string.Compare(pi1.LastName, pi2.LastName, StringComparison.CurrentCultureIgnoreCase);`

`Assert.True(compareLastName >= 0);`

`if (compareLastName != 0) continue;`

`var compareFirstName = string.Compare(pi1.FirstName, pi2.FirstName, StringComparison.CurrentCultureIgnoreCase);`

`Assert.True(compareFirstName <= 0);`

上述 LINQ 查询会被翻译为以下内容，反转了原始的 `OrderBy()`/`ThenByDescending()` 查询：

```sql
SELECT [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [dbo].[Customers] AS [c]
ORDER BY [c].[LastName] DESC, [c].[FirstName]
```

## 单记录查询

由于单记录 LINQ 语句会立即执行，因此 `ToQueryString()` 方法不可用。列出的查询翻译结果是通过使用 SQL Server Profiler 提供的。所有单记录测试都位于 `CustomerTests.cs` 文件中。

### 使用 `First`

当使用 `First()` 和 `FirstOrDefault()` 的无参数形式时，将返回第一条记录（基于数据库顺序或任何前置排序子句）。以下测试展示了基于数据库顺序查询第一条记录：

```csharp
[Fact]
public void GetFirstMatchingRecordDatabaseOrder()
{
    //获取第一条记录，按数据库顺序
    var customer = Context.Customers.First();
    Assert.Equal(1, customer.Id);
}
```

上述 LINQ 查询会被翻译为以下内容：

```sql
SELECT TOP(1) [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
```

以下测试演示了基于“姓氏、名字”顺序获取第一条记录：

```csharp
[Fact]
public void GetFirstMatchingRecordNameOrder()
{
    //获取第一条记录，按姓氏、名字顺序
    var customer = Context.Customers
        .OrderBy(x => x.PersonInformation.LastName)
        .ThenBy(x => x.PersonInformation.FirstName)
        .First();
    Assert.Equal(1, customer.Id);
}
```

上述 LINQ 查询会被翻译为以下内容：

```sql
SELECT TOP(1) [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
ORDER BY [c].[LastName], [c].[FirstName]
```

以下测试断言，当使用 `First()` 时，如果没有匹配项，则会抛出异常：

```csharp
[Fact]
public void FirstShouldThrowExceptionIfNoneMatch()
{
    //基于 Id 进行筛选。由于没有匹配项而抛出异常
    Assert.Throws<InvalidOperationException>(() => Context.Customers.First(x => x.Id == 10));
}
```

> **注意：** `Assert.Throws()` 是一种特殊类型的断言语句。它期望表达式中的代码会抛出异常。如果异常*没有*被抛出，则断言失败。

当使用 `FirstOrDefault()` 时，如果没有返回数据，结果将是空记录，而不是抛出异常。此测试展示了创建一个表达式变量：

```csharp
[Fact]
public void FirstOrDefaultShouldReturnDefaultIfNoneMatch()
{
    //Expression<Func<Customer>> 是一个 lambda 表达式
    Expression<Func<Customer, bool>> expression = x => x.Id == 10;
    //未找到任何内容时返回 null
    var customer = Context.Customers.FirstOrDefault(expression);
    Assert.Null(customer);
}
```

上述 LINQ 查询会被翻译为与之前相同的内容：

```sql
SELECT TOP(1) [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
WHERE [c].[Id] = 10
```

### 使用 `Last`

当使用 `Last()` 和 `LastOrDefault()` 的无参数形式时，将返回最后一条记录（基于任何前置排序子句）。提醒一下，如果未指定排序，EF Core 将抛出异常。以下测试基于“姓氏、名字”顺序获取最后一条记录：

```csharp
[Fact]
public void GetLastMatchingRecordNameOrder()
{
    //获取最后一条记录，按姓氏降序、名字降序排列
    var customer = Context.Customers
        .OrderBy(x => x.PersonInformation.LastName)
        .ThenBy(x => x.PersonInformation.FirstName)
        .Last();
    Assert.Equal(4, customer.Id);
}
```

EF Core 会反转排序语句，然后取 `TOP(1)` 来获取结果。以下是


```sql
executed query:

SELECT TOP(1) [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
ORDER BY [c].[LastName] DESC, [c].[FirstName] DESC
```

