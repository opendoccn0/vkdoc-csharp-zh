# 第 24 章 ■ 测试驱动 AutoLot

以下测试验证了当使用 `Last()` 方法但未指定 `OrderBy()`/`OrderByDescending()` 时，EF Core 会抛出异常：

```csharp
[Fact]
public void LastShouldThrowIfNoSortSpecified()
{
    Assert.Throws<InvalidOperationException>(() => Context.Customers.Last());
}
```

## 使用 Single

从概念上讲，`Single()`/`SingleOrDefault()` 的工作方式与 `First()`/`FirstOrDefault()` 相同。主要区别在于，`Single()`/`SingleOrDefault()` 返回的是 `TOP(2)` 而非 `TOP(1)`，并且当数据库返回两条记录时会抛出异常。以下测试检索了 `Id == 1` 的单条记录：

```csharp
[Fact]
public void GetOneMatchingRecordWithSingle()
{
    //获取第一条记录，按数据库默认顺序
    var customer = Context.Customers.Single(x => x.Id == 1);
    Assert.Equal(1, customer.Id);
}
```

上述 LINQ 查询会被转换为以下 SQL：

```sql
SELECT TOP(2) [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
WHERE [c].[Id] = 1
```

如果没有返回任何记录，`Single()` 会抛出异常。

```csharp
[Fact]
public void SingleShouldThrowExceptionIfNoneMatch()
{
    //根据 Id 进行筛选，因无匹配项而抛出异常
    Assert.Throws<InvalidOperationException>(() => Context.Customers.Single(x => x.Id == 10));
}
```

当使用 `Single()` 或 `SingleOrDefault()` 且返回的记录超过一条时，会抛出异常。

```csharp
[Fact]
public void SingleShouldThrowExceptionIfMoreThenOneMatch()
{
    //因存在多个匹配项而抛出异常
    Assert.Throws<InvalidOperationException>(() => Context.Customers.Single());
}

[Fact]
public void SingleOrDefaultShouldThrowExceptionIfMoreThenOneMatch()
{
    //因存在多个匹配项而抛出异常
    Assert.Throws<InvalidOperationException>(() => Context.Customers.SingleOrDefault());
}
```

当使用 `SingleOrDefault()` 时，如果没有返回数据，结果会是一个空记录，而不是抛出异常。

```csharp
[Fact]
public void SingleOrDefaultShouldReturnDefaultIfNoneMatch()
{
    //Expression<Func<Customer>> 是一个 lambda 表达式
    Expression<Func<Customer, bool>> expression = x => x.Id == 10;
    //未找到时返回 null
    var customer = Context.Customers.SingleOrDefault(expression);
    Assert.Null(customer);
}
```

上述 LINQ 查询会被转换为以下 SQL：

```sql
SELECT TOP(2) [c].[Id], [c].[TimeStamp], [c].[FirstName], [c].[FullName], [c].[LastName]
FROM [Dbo].[Customers] AS [c]
WHERE [c].[Id] = 10
```

## 全局查询过滤器

回顾一下，在 `Car` 实体上有一个全局查询过滤器，用于过滤掉 `IsDrivable` 为 false 的所有车辆。打开 `CarTests.cs` 类，添加以下测试，该测试将获取所有通过查询过滤器的记录：

```csharp
[Fact]
public void ShouldReturnDrivableCarsWithQueryFilterSet()
{
    IQueryable<Car> query = Context.Cars;
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var cars = query.ToList();
    Assert.NotEmpty(cars);
    Assert.Equal(9, cars.Count);
}
```

回顾一下，我们在数据初始化过程中创建了 10 辆车，其中一辆被设置为不可驾驶。当执行查询时，会应用全局查询过滤器，并执行以下 SQL：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
```

## 禁用查询过滤器

要禁用查询中实体的全局查询过滤器，请在 LINQ 查询中添加 `IgnoreQueryFilters()` 方法。如果存在多个带有全局查询过滤器的实体，并且其中某些实体的过滤器是必需的，则必须将它们添加到 LINQ 语句的 `Where()` 方法中。在 `CarTests.cs` 类中添加以下测试，该测试将禁用查询过滤器并返回所有记录：

```csharp
[Fact]
public void ShouldGetAllOfTheCars()
{
    IQueryable<Car> query = Context.Cars.IgnoreQueryFilters();
}
```


`var qs = query.ToQueryString();`

`OutputHelper.WriteLine($"Query: {qs}");`

`var cars = query.ToList();`

`Assert.Equal(10, cars.Count);`

正如预期，用于排除不可驾驶车辆的 `where` 子句已不再出现在生成的 SQL 中。

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
```

## 导航属性上的查询筛选器

除了 `Car` 实体上的全局查询筛选器外，我们还在 `Order` 实体的 `CarNavigation` 属性上添加了一个查询筛选器。要查看其效果，请将以下测试添加到 `OrderTests.cs` 类中：

```
[Fact]
public void ShouldGetAllOrdersExceptFiltered()
{
    var query = Context.Orders.AsQueryable();
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var orders = query.ToList();
    Assert.NotEmpty(orders);
    Assert.Equal(4,orders.Count);
}
```

生成的 SQL 如下所示：

```
SELECT [o].[Id], [o].[CarId], [o].[CustomerId], [o].[TimeStamp]
FROM [dbo].[Orders] AS [o]
INNER JOIN (
    SELECT [i].[Id], [i].[IsDrivable]
    FROM [dbo].[Inventory] AS [i]
    WHERE [i].[IsDrivable] = CAST(1 AS bit)
) AS [t] ON [o].[CarId] = [t].[Id]
WHERE [t].[IsDrivable] = CAST(1 AS bit)
```

由于 `CarNavigation` 导航属性是一个*必需*的导航属性，查询转换引擎使用了 `INNER JOIN`，从而排除了 `Car` 不可驾驶的 `Order` 记录。

若要返回所有记录，请在 LINQ 查询中添加 `IgnoreQueryFilters()`。

```
[Fact]
public void ShouldGetAllOrders()
{
    var query = Context.Orders.IgnoreQueryFilters();
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var orders = query.ToList();
    Assert.NotEmpty(orders);
    Assert.Equal(5, orders.Count);
}
```

从生成的 SQL 中可以看到，`where` 子句已被移除，查询也得到了简化：

```
SELECT [o].[Id], [o].[CarId], [o].[CustomerId], [o].[TimeStamp]
FROM [dbo].[Orders] AS [o]
```

## 立即加载相关数据

通过导航属性关联的实体可以使用立即加载在一次查询中实例化。`Include()` 方法表示与相关实体的连接，而 `ThenInclude()` 方法用于后续与其他实体的连接。这两种方法都将在这些测试中演示。当 `Include()`/`ThenInclude()` 方法被转换为 SQL 时，必需关系使用内连接，可选关系使用左连接。

将以下测试添加到 `CarTests.cs` 类中，以演示单个 `Include()`：

```
[Fact]
public void ShouldGetAllOfTheCarsWithMakes()
{
    IIncludableQueryable<Car, Make> query =
        Context.Cars.Include(c => c.MakeNavigation);
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var cars = query.ToList();
    Assert.Equal(9, cars.Count);
}
```

该查询将 `MakeNavigation` 属性添加到结果中，并执行内连接，执行以下 SQL。查询返回两个表中的所有列，然后 EF Core 根据返回的数据创建 `Car` 和 `Make` 实例。请注意，全局查询筛选器已生效。

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp], [m].[Id],
[m].[Name], [m].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
```

下一个测试演示了使用两组相关数据。第一组是获取 `Make` 信息（与上一个测试相同），第二组是获取 `Orders`，然后获取附加到 `Orders` 的 `Customers`。整个测试还过滤掉了没有任何订单的 `Car` 记录。

```
[Fact]
public void ShouldGetCarsOnOrderWithRelatedProperties()
{
    IIncludableQueryable<Car, Customer?> query = Context.Cars
        .Where(c => c.Orders.Any())
        .Include(c => c.MakeNavigation)
        .Include(c => c.Orders).ThenInclude(o => o.CustomerNavigation);
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
```


```csharp
var cars = query.ToList();

Assert.Equal(4, cars.Count);

cars.ForEach(c =>
{
    Assert.NotNull(c.MakeNavigation);
    Assert.NotNull(c.Orders.ToList()[0].CustomerNavigation);
});
```

生成的查询相当冗长。以下是生成的查询语句：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp], [m].[Id],
[m].[Name], [m].[TimeStamp], [t0].[Id], [t0].[CarId], [t0].[CustomerId],
[t0].[TimeStamp], [t0].[Id0], [t0].[TimeStamp0], [t0].[FirstName],
[t0].[FullName], [t0].[LastName], [t0].[Id1]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
LEFT JOIN (
    SELECT [o0].[Id], [o0].[CarId], [o0].[CustomerId], [o0].[TimeStamp],
    [c].[Id] AS [Id0], [c].[TimeStamp] AS [TimeStamp0], [c].[FirstName],
    [c].[FullName], [c].[LastName], [t1].[Id] AS [Id1]
    FROM [dbo].[Orders] AS [o0]
    INNER JOIN (
        SELECT [i1].[Id], [i1].[IsDrivable]
        FROM [dbo].[Inventory] AS [i1]
        WHERE [i1].[IsDrivable] = CAST(1 AS bit)
    ) AS [t1] ON [o0].[CarId] = [t1].[Id]
    INNER JOIN [dbo].[Customers] AS [c] ON [o0].[CustomerId] = [c].[Id]
    WHERE [t1].[IsDrivable] = CAST(1 AS bit)
) AS [t0] ON [i].[Id] = [t0].[CarId]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND EXISTS (
    SELECT 1
    FROM [dbo].[Orders] AS [o]
    INNER JOIN (
        SELECT [i0].[Id], [i0].[Color], [i0].[DateBuilt], [i0].[Display],
        [i0].[IsDrivable], [i0].[MakeId], [i0].[PetName], [i0].[Price], [i0].[TimeStamp]
        FROM [dbo].[Inventory] AS [i0]
        WHERE [i0].[IsDrivable] = CAST(1 AS bit)
    ) AS [t] ON [o].[CarId] = [t].[Id]
    WHERE ([t].[IsDrivable] = CAST(1 AS bit)) AND ([i].[Id] = [o].[CarId]))
ORDER BY [i].[Id], [m].[Id], [t0].[Id], [t0].[Id1], [t0].[Id0]
```

如果在没有查询过滤器的情况下运行相同的查询，查询会变得简单得多。以下是移除了查询过滤器的更新测试：

```csharp
[Fact]
public void ShouldGetCarsOnOrderWithRelatedPropertiesIgnoreFilters()
{
    IIncludableQueryable<Car, Customer> query =
        Context.Cars.IgnoreQueryFilters().Where(c => c.Orders.Any())
        .Include(c => c.MakeNavigation)
        .Include(c => c.Orders).ThenInclude(o => o.CustomerNavigation);

    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");

    var cars = query.ToList();
    Assert.Equal(5, cars.Count);

    cars.ForEach(c =>
    {
        Assert.NotNull(c.MakeNavigation);
        Assert.NotNull(c.Orders.ToList()[0].CustomerNavigation);
    });
}
```

生成的查询相当冗长。以下是生成的查询语句：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp], [m].[Id], [m].[Name], [m].[TimeStamp], [t].[Id], [t].[CarId], [t].[CustomerId], [t].[TimeStamp], [t].[Id0], [t].[TimeStamp0], [t].[FirstName], [t].[FullName], [t].[LastName]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
LEFT JOIN (
    SELECT [o0].[Id], [o0].[CarId], [o0].[CustomerId], [o0].[TimeStamp], [c].[Id] AS [Id0], [c].[TimeStamp] AS [TimeStamp0], [c].[FirstName], [c].[FullName], [c].[LastName]
    FROM [dbo].[Orders] AS [o0]
    INNER JOIN [dbo].[Customers] AS [c] ON [o0].[CustomerId] = [c].[Id]
) AS [t] ON [i].[Id] = [t].[CarId]
WHERE EXISTS (
    SELECT 1
    FROM [dbo].[Orders] AS [o]
    WHERE [i].[Id] = [o].[CarId])
ORDER BY [i].[Id], [m].[Id], [t].[Id], [t].[Id0]
```

## 在关联数据上拆分查询

LINQ 查询中添加的联接越多，生成的查询就越复杂。正如前面的示例所示，查询过滤器会使查询变得更加复杂。EF Core 5 引入了通过向 LINQ 查询添加 `AsSplitQuery()` 方法来将复杂联接作为拆分查询执行的功能。如前面章节所述，这可以在数据不一致的风险下提高效率。以下测试演示了刚刚执行的相同查询，但作为拆分查询：

```csharp
[Fact]
public void ShouldGetCarsOnOrderWithRelatedPropertiesAsSplitQuery()
{
    IQueryable<Car> query = Context.Cars.Where(c => c.Orders.Any())
        .Include(c => c.MakeNavigation)
```


`.Include(c => c.Orders).ThenInclude(o => o.CustomerNavigation)`

`.AsSplitQuery();`

`var qs = query.ToQueryString();`

`OutputHelper.WriteLine($"Query: {qs}");`

`var cars = query.ToList();`

`Assert.Equal(4, cars.Count);`

`cars.ForEach(c =>`

`{`

`Assert.NotNull(c.MakeNavigation);`

`Assert.NotNull(c.Orders.ToList()[0].CustomerNavigation);`

`});`

`ToQueryString()`方法只返回第一个查询，因此以下查询是使用 SQL Server Profiler 捕获的：

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable], [i].
[MakeId],
[i].[PetName], [i].[Price], [i].[TimeStamp], [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND EXISTS (
    SELECT 1
    FROM [dbo].[Orders] AS [o]
    INNER JOIN (
        SELECT [i0].[Id], [i0].[Color], [i0].[DateBuilt], [i0].[Display], [i0].[IsDrivable],
        [i0].[MakeId], [i0].[PetName], [i0].[Price], [i0].[TimeStamp]
        FROM [dbo].[Inventory] AS [i0]
        WHERE [i0].[IsDrivable] = CAST(1 AS bit)
    ) AS [t] ON [o].[CarId] = [t].[Id]
    WHERE ([t].[IsDrivable] = CAST(1 AS bit)) AND ([i].[Id] = [o].[CarId]))
ORDER BY [i].[Id], [m].[Id]

SELECT [t0].[Id], [t0].[CarId], [t0].[CustomerId], [t0].[TimeStamp], [t0].[Id0],
[t0].[TimeStamp0], [t0].[FirstName], [t0].[FullName], [t0].[LastName],
[i].[Id], [m].[Id]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
INNER JOIN (
    SELECT [o0].[Id], [o0].[CarId], [o0].[CustomerId], [o0].[TimeStamp],
    [c].[Id] AS [Id0], [c].[TimeStamp] AS [TimeStamp0], [c].[FirstName],
    [c].[FullName], [c].[LastName]
    FROM [dbo].[Orders] AS [o0]
    INNER JOIN (
        SELECT [i1].[Id], [i1].[IsDrivable]
        FROM [dbo].[Inventory] AS [i1]
        WHERE [i1].[IsDrivable] = CAST(1 AS bit)
    ) AS [t1] ON [o0].[CarId] = [t1].[Id]
    INNER JOIN [dbo].[Customers] AS [c] ON [o0].[CustomerId] = [c].[Id]
    WHERE [t1].[IsDrivable] = CAST(1 AS bit)
) AS [t0] ON [i].[Id] = [t0].[CarId]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND EXISTS (
    SELECT 1
    FROM [dbo].[Orders] AS [o]
    INNER JOIN (
        SELECT [i0].[Id], [i0].[Color], [i0].[DateBuilt], [i0].[Display], [i0].[IsDrivable],
        [i0].[MakeId], [i0].[PetName], [i0].[Price], [i0].[TimeStamp]
        FROM [dbo].[Inventory] AS [i0]
        WHERE [i0].[IsDrivable] = CAST(1 AS bit)
    ) AS [t] ON [o].[CarId] = [t].[Id]
    WHERE ([t].[IsDrivable] = CAST(1 AS bit)) AND ([i].[Id] = [o].[CarId]))
ORDER BY [i].[Id], [m].[Id]
```

再次强调，移除查询过滤器极大地简化了生成的查询。以下是更新后的测试：

```
[Fact]
public void ShouldGetCarsOnOrderWithRelatedPropertiesAsSplitQueryIgnoreQueryFilters()
{
    IQueryable<Car> query =
        Context.Cars.IgnoreQueryFilters()
        .Where(c => c.Orders.Any())
        .Include(c => c.MakeNavigation)
        .Include(c => c.Orders).ThenInclude(o => o.CustomerNavigation)
        .AsSplitQuery();

    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");

    var cars = query.ToList();
    Assert.Equal(5, cars.Count);
    cars.ForEach(c =>
    {
        Assert.NotNull(c.MakeNavigation);
        Assert.NotNull(c.Orders.ToList()[0].CustomerNavigation);
    });
}
```

以下是生成的查询：

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp], [m].[Id], [m].[Name], [m].
[TimeStamp]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
WHERE EXISTS (
    SELECT 1
    FROM [dbo].[Orders] AS [o]
    WHERE [i].[Id] = [o].[CarId])
ORDER BY [i].[Id], [m].[Id]

SELECT [t].[Id], [t].[CarId], [t].[CustomerId], [t].[TimeStamp], [t].[Id0],
[t].[TimeStamp0], [t].[FirstName], [t].[FullName], [t].[LastName], [i].[Id], [m].[Id]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
INNER JOIN (
    SELECT [o0].[Id], [o0].[CarId], [o0].[CustomerId], [o0].[TimeStamp],
    [c].[Id] AS [Id0], [c].[TimeStamp] AS [TimeStamp0], [c].[FirstName], [c].[FullName],
    [c].[LastName]
    FROM [dbo].[Orders] AS [o0]
    INNER JOIN [dbo].[Customers] AS [c] ON [o0].[CustomerId] = [c].[Id]
) AS [t] ON [i].[Id] = [t].[CarId]
```



```sql
WHERE EXISTS (
    SELECT 1
    FROM [dbo].[Orders] AS [o]
    WHERE [i].[Id] = [o].[CarId]
)
ORDER BY [i].[Id], [m].[Id]
```

## 筛选关联数据

`EF Core 5` 引入了在包含集合属性时进行筛选的功能。在 `EF Core 5` 之前，为集合导航属性获取筛选列表的唯一方法是使用显式加载。将以下测试添加到 `MakeTests.cs` 类中，该测试演示了如何获取所有 `Make` 记录以及那些黄色的汽车：

```csharp
[Fact]
public void ShouldGetAllMakesAndCarsThatAreYellow()
{
    var query = Context.Makes.IgnoreQueryFilters()
        .Include(x => x.Cars.Where(x => x.Color == "Yellow"));
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var makes = query.ToList();
    Assert.NotNull(makes);
    Assert.NotEmpty(makes);
    Assert.NotEmpty(makes.Where(x => x.Cars.Any()));
    Assert.Empty(makes.First(m => m.Id == 1).Cars);
    Assert.Empty(makes.First(m => m.Id == 2).Cars);
    Assert.Empty(makes.First(m => m.Id == 3).Cars);
    Assert.Single(makes.First(m => m.Id == 4).Cars);
    Assert.Empty(makes.First(m => m.Id == 5).Cars);
}
```

生成的 SQL 如下：

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp], [t].[Id], [t].[Color],
       [t].[DateBuilt], [t].[Display], [t].[IsDrivable], [t].[MakeId],
       [t].[PetName], [t].[Price], [t].[TimeStamp]
FROM [dbo].[Makes] AS [m]
LEFT JOIN (
    SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
           [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp]
    FROM [dbo].[Inventory] AS [i]
    WHERE [i].[Color] = N'Yellow'
) AS [t] ON [m].[Id] = [t].[MakeId]
ORDER BY [m].[Id], [t].[Id]
```

将查询改为拆分查询会生成以下 SQL（来自 SQL Server Profiler 的集合）：

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [dbo].[Makes] AS [m]
ORDER BY [m].[Id]

SELECT [t].[Id], [t].[Color], [t].[DateBuilt], [t].[Display], [t].[IsDrivable],
       [t].[MakeId], [t].[PetName], [t].[Price], [t].[TimeStamp], [m].[Id]
FROM [dbo].[Makes] AS [m]
INNER JOIN (
    SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
           [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp]
    FROM [dbo].[Inventory] AS [i]
    WHERE [i].[Color] = N'Yellow'
) AS [t] ON [m].[Id] = [t].[MakeId]
ORDER BY [m].[Id]
```

## 显式加载关联数据

如果在主实体被查询到内存后需要加载关联数据，则可以通过后续的数据库调用从数据库中检索关联实体。这通过派生 `DbContext` 上的 `Entry()` 方法触发。当加载一对多关系中多端的实体时，请使用 `Entry` 结果上的 `Collection()` 方法。要加载一对多关系（或一对一关系）中一端的实体，请使用 `Reference()` 方法。在 `Collection()` 或 `Reference()` 方法上调用 `Query()` 会返回一个 `IQueryable<T>`，可用于获取查询字符串（如下面的测试所示）以及管理查询筛选器（如下一节所示）。要执行查询并加载记录，请在 `Collection()`、`Reference()` 或 `Query()` 方法上调用 `Load()` 方法。当调用 `Load()` 时，查询会立即执行。

以下测试（回到 `CarTests.cs` 类中）展示了如何在 `Car` 实体上加载引用导航属性：

```csharp
[Fact]
public void ShouldGetReferenceRelatedInformationExplicitly()
{
    var car = Context.Cars.First(x => x.Id == 1);
    Assert.Null(car.MakeNavigation);
    var query = Context.Entry(car).Reference(c => c.MakeNavigation).Query();
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    query.Load();
    Assert.NotNull(car.MakeNavigation);
}
```

获取 `Make` 信息所生成的 SQL 如下（`Car` 记录已被查询）：

```sql
DECLARE @__p_0 int = 1;
SELECT [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [dbo].[Makes] AS [m]
WHERE [m].[Id] = @__p_0
```

此测试展示了如何在 `Car` 实体上加载集合导航属性：

```csharp
[Fact]
public void ShouldGetCollectionRelatedInformationExplicitly()
{
    var car = Context.Cars.First(x => x.Id == 1);
    Assert.Empty(car.Orders);
    var query = Context.Entry(car).Collection(c => c.Orders).Query();
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    query.Load();
    Assert.Single(car.Orders);
}
```

生成的 SQL 如下：

```sql
DECLARE @__p_0 int = 1;
SELECT [o].[Id], [o].[CarId], [o].[CustomerId], [o].[TimeStamp]
FROM [dbo].[Orders] AS [o]
INNER JOIN (
    SELECT [i].[Id], [i].[IsDrivable]
    FROM [dbo].[Inventory] AS [i]
    WHERE [i].[IsDrivable] = CAST(1 AS bit)
) AS [t] ON [o].[CarId] = [t].[Id]
WHERE ([t].[IsDrivable] = CAST(1 AS bit)) AND ([o].[CarId] = @__p_0)
```

## 使用查询筛选器显式加载关联数据

除了在预先加载关联数据时塑造生成的查询外，全局查询筛选器在显式加载关联数据时也是激活的。以下面的测试为例（在 `MakeTests.cs` 类中）：

```csharp
[Theory]
[InlineData(1,1)]
[InlineData(2,1)]
[InlineData(3,1)]
[InlineData(4,2)]
[InlineData(5,3)]
[InlineData(6,1)]
public void ShouldGetAllCarsForAMakeExplicitlyWithQueryFilters(int makeId, int carCount)
{
    var make = Context.Makes.First(x => x.Id == makeId);
    IQueryable<Car> query = Context.Entry(make).Collection(c => c.Cars).Query();
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    query.Load();
    Assert.Equal(carCount, make.Cars.Count());
}
```

此测试类似于“筛选记录”部分中的 `ShouldGetTheCarsByMake()`。然而，该测试并非仅获取具有特定 `MakeId` 的 `Car` 记录，而是首先获取一条 `Make` 记录，然后为已检索到的 `Make` 记录显式加载 `Car` 记录。生成的查询如下所示：

```sql
DECLARE @__p_0 int = 1;
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
       [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND ([i].[MakeId] = @__p_0)
```

请注意，即使查询中的主实体是 `Make` 记录，查询筛选器仍然被使用。要在显式加载记录时关闭查询筛选器，请结合 `Query()` 方法调用 `IgnoreQueryFilters()`。以下是关闭查询筛选器的测试（同样在 `MakeTests.cs` 类中）：

```csharp
[Theory]
[InlineData(1, 2)]
[InlineData(2, 1)]
[InlineData(3, 1)]
[InlineData(4, 2)]
[InlineData(5, 3)]
[InlineData(6, 1)]
public void ShouldGetAllCarsForAMakeExplicitly(int makeId, int carCount)
{
    var make = Context.Makes.First(x => x.Id == makeId);
    IQueryable<Car> query =
        Context.Entry(make).Collection(c => c.Cars).Query().IgnoreQueryFilters();
    var qs = query.IgnoreQueryFilters().ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    query.Load();
    Assert.Equal(carCount, make.Cars.Count());
}
```

## 时态查询

本节练习 `EF Core` 从时态表中检索历史数据的能力。提醒一下，派生自 `TemporalTableBaseRepo` 的仓库包含使用五种时态查询运算符之一查询时态表的方法。为了演示这一点，打开 `MakeTests` 类，并在文件底部添加以下测试：

```csharp
[Fact]
public void ShouldGetAllHistoryRows()
{
    var make = new Make { Name = "TestMake" };
    _repo.Add(make);
    Thread.Sleep(2000);
    make.Name = "Updated Name";
    _repo.Update(make);
    Thread.Sleep(2000);
    _repo.Delete(make);

    var list = _repo.GetAllHistory().Where(x => x.Entity.Id == make.Id).ToList();
    Assert.Equal(2, list.Count);
    Assert.Equal("TestMake", list[0].Entity.Name);
    Assert.Equal("Updated Name", list[1].Entity.Name);
    Assert.Equal(list[0].ValidTo, list[1].ValidFrom);
}
```



