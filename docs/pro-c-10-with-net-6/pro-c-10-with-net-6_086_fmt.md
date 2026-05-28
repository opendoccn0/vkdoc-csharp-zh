# 数据库查询与更新操作

## SQL 查询示例

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [Makes] AS [m]
WHERE [m].[Id] = 5
```

如果您想了解更多关于延迟加载以及如何在 EF Core 中使用它的信息，请查阅此处的文档：[`docs.microsoft.com/en-us/ef/core/querying/related-data/lazy`](https://docs.microsoft.com/en-us/ef/core/querying/related-data/lazy)

## 更新记录

通过将记录加载到`DbSet<T>`中作为跟踪实体，通过代码修改它们，然后在上下文中调用`SaveChanges()`来更新记录。当执行`SaveChanges()`时，`ChangeTracker`会报告所有已修改的实体，EF Core（连同数据库提供程序）会创建适当的 SQL 语句来更新记录。

### 实体状态

当编辑跟踪实体时，`EntityState`被设置为`Modified`。在更改成功保存后，状态将恢复为`Unchanged`。

### 更新跟踪实体

更新单条记录与添加单条记录非常相似，不同之处在于初始记录是从数据库中检索的，而不是通过代码创建的。将记录从数据库加载到跟踪实体中，进行一些更改，然后调用`SaveChanges()`。请注意，您不必在`DbSet<T>`上调用`Update()`/`UpdateRange()`方法，因为实体已经被跟踪。以下代码仅更新一条记录，但如果更新并保存多个跟踪实体，过程是相同的。

```csharp
static void UpdateRecords()
{
    // 工厂不应该这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var car = context.Cars.First();
    car.Color = "Green";
    context.SaveChanges();
}
```

执行的 SQL 语句如下：

```sql
exec sp_executesql N'SET NOCOUNT ON;
UPDATE [dbo].[Inventory] SET [Color] = @p0
WHERE [Id] = @p1 AND [TimeStamp] = @p2;
SELECT [Display], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = @p1;
',N'@p1 int,@p0 nvarchar(50),@p2 varbinary(8)',@p1=2,@p0=N'Green',@p2=0x0000000000000867
```

> **注意**：前面的`WHERE`子句不仅检查了`Id`列，还检查了`TimeStamp`列。这是 EF Core 使用并发检查，将在本章后面介绍。

### 更新非跟踪实体

非跟踪实体也可以用于更新数据库记录。该过程类似于更新跟踪实体，不同之处在于实体是在代码中创建的（而不是查询出来的），并且必须通知 EF Core 该实体应该已经存在于数据库中并且需要更新。有两种方法可以通知 EF Core 该实体需要作为更新处理。

第一种方法是在`DbSet<T>`上调用`Update()`方法，该方法将状态设置为`Modified`，如下所示：

```csharp
context.Cars.Update(updatedCar);
```

第二种方法是使用上下文实例和`Entry()`方法将状态设置为`Modified`，如下所示：

```csharp
context.Entry(updatedCar).State = EntityState.Modified;
```

无论哪种方式，仍然需要调用`SaveChanges()`才能使值持久化。

> **注意**：您可能想知道何时会更新非跟踪实体。想象一下 ASP.NET Core 的 POST 调用，它通过 HTTP 发送实体的值。更新后的数据需要持久化，使用此技术可以避免再次调用数据库以将实体获取到`ChangeTracker`中。

以下示例将记录作为非跟踪读取（模拟 ASP.NET Core 中的回发），并更改一个属性（`Color`）。然后通过调用`DbSet<T>`上的`Update()`方法将状态设置为`Modified`。

```csharp
static void UpdateRecords()
{
    ...
    var carToUpdate = context.Cars.AsNoTracking().First(x => x.Id == 1);
    carToUpdate.Color = "Orange";
    context.Cars.Update(carToUpdate);
    context.SaveChanges();
}
```

由于实体未被跟踪，EF Core 会在生成的 SQL 中更新所有属性值：

```sql
exec sp_executesql N'SET NOCOUNT ON;
UPDATE [dbo].[Inventory] SET [Color] = @p0, [DateBuilt] = @p1, [IsDrivable] = @p2,
[MakeId] = @p3, [PetName] = @p4
WHERE [Id] = @p5 AND [TimeStamp] = @p6;
SELECT [Display], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = @p5;
',N'@p5 int,@p0 nvarchar(50),@p1 datetime2(7),@p2 bit,@p3 int,@p4 nvarchar(50),
@p6 varbinary(8)',@p5=1,@p0=N'Orange',@p1='2021-06-21 01:12:46.5800000',@p2=1,@p3=5,
@p4=N'Hank',@p6=0x000000000000088F
```

下一个示例遵循相同的逻辑，但代码不是调用`Update()`方法，而是手动将`EntityState`更改为`Modified`，然后调用`SaveChanges()`。在`ChangeTracker`上调用`Clear()`方法，以确保不同执行路径之间没有交叉影响。生成的 SQL 与上一个示例相同。

```csharp
static void UpdateRecords()
{
    context.ChangeTracker.Clear();
    var carToUpdate2 = context.Cars.AsNoTracking().First(x => x.Id == 1);
    carToUpdate2.Color = "Orange";
    context.Entry(carToUpdate2).State = EntityState.Modified;
    context.SaveChanges();
}
```

## 删除记录

通过在相应的`DbSet<T>`属性上调用`Remove()`（针对单个实体）或`RemoveRange()`（针对实体列表），或者将实体/实体的状态设置为`Deleted`，可以将一个或多个实体标记为删除。

删除过程会根据`OnModelCreating()`中配置的规则（或 EF Core 约定）对导航属性产生级联影响。如果由于级联策略而阻止删除，则会抛出异常。

### 实体状态

当对正在跟踪的实体调用`Remove()`方法时，其`EntityState`会被设置为`Deleted`。

成功执行`SaveChanges()`方法后，该实体将从`ChangeTracker`中移除，其状态将变为`Detached`。请注意，该实体在应用程序中仍然存在，除非它已超出作用域并被垃圾回收。

### 删除已跟踪的记录

删除过程与更新过程类似。一旦实体被跟踪，就在该实例上调用`Remove()`，然后调用`SaveChanges()`从数据库中删除记录。

```markdown
## 删除操作

```csharp
static void DeleteRecords()
{
    //工厂不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    ClearSampleData();
    LoadMakeAndCarData();
    var car = context.Cars.First(x=>x.Color != "Green");
    context.Cars.Remove(car);
    context.SaveChanges();
}
```

此处列出了删除操作所执行的 SQL 调用：

```sql
exec sp_executesql N'SET NOCOUNT ON;
DELETE FROM [dbo].[Inventory]
WHERE [Id] = @p0 AND [TimeStamp] = @p1;
SELECT @@ROWCOUNT;
',N'@p0 int,@p1 varbinary(8)',@p0=2,@p1=0x00000000000008EB
```

需要强调的是，调用 `SaveChanges()` 后，实体实例仍然存在，但不再位于 `ChangeTracker` 中。检查 `EntityState` 时，状态将为 `Detached`。

```csharp
static void DeleteRecords()
{
    ...
    Console.WriteLine($"{car.PetName}'s state is {context.Entry(car).State}");
}
```

## 删除未跟踪的实体

未跟踪的实体删除记录的方式与未跟踪的实体更新记录的方式相同。区别在于，通过调用 `Remove()`/`RemoveRange()` 或将状态设置为 `Deleted` 来跟踪实体，然后调用 `SaveChanges()`。

以下示例遵循与更新未跟踪实体相同的模式。它首先以未跟踪的方式读取一条记录，然后在 `DbSet<T>` 上使用 `Remove()` 方法（第一个示例），或者手动将 `EntityState` 更改为 `Deleted`（第二个示例）。在每种情况下，代码都会调用 `SaveChanges()` 来持久化删除操作。对 `ChangeTracker` 调用 `Clear()` 可确保第一个示例和第二个示例之间没有任何污染。

```csharp
static void DeleteRecords()
{
    ...
    context.ChangeTracker.Clear();
    var carToDelete = context.Cars.AsNoTracking().First(x=>x.Color != "Green");
    context.Cars.Remove(carToDelete);
    context.SaveChanges();

    context.ChangeTracker.Clear();
    var carToDelete2 = context.Cars.AsNoTracking().First(x=>x.Color != "Green");
    context.Entry(carToDelete2).State = EntityState.Deleted;
    context.SaveChanges();
}
```

## 捕获级联删除失败

当由于级联规则导致删除记录失败时，EF Core 将抛出 `DbUpdateException`。

以下测试展示了这一功能：

```csharp
static void DeleteRecords()
{
    ...
    context.ChangeTracker.Clear();
    var make = context.Makes.First();
    context.Makes.Remove(make);
    try
    {
        context.SaveChanges();
    }
    catch (DbUpdateException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

至此，关于使用 EF Core 进行创建、读取、更新和删除（CRUD）操作的内容已全部完成。

下一节将介绍 EF Core 中一些值得注意的功能，这些功能有助于提升数据访问代码的质量和开发人员的效率。

## 值得注意的 EF Core 功能

EF 6 中的许多功能已在 EF Core 中得以复现，并且每个新版本都在不断增加更多功能。其中许多功能在 EF Core 的实现中得到了大幅改进，无论是在功能上还是性能上。除了继承 EF 6 的功能外，EF Core 还新增了许多新功能。以下是 EF Core 中一些较为突出的功能（排名不分先后）。

### 全局查询过滤器

全局查询过滤器允许为特定实体的所有 LINQ 查询添加一个 `where` 子句。例如，一种常见的数据库设计模式是使用软删除而非硬删除。在表中添加一个字段来指示记录的删除状态。如果记录被“删除”，则该值被设置为 `true`（或 `1`），但不会从数据库中移除。这被称为`软删除`。为了在常规操作中过滤掉软删除的记录，每个 `where` 子句都必须检查该字段的值。在每个查询中都记得包含这个过滤器，即使不是问题，也会非常耗时。

EF Core 允许向实体添加一个`全局查询过滤器`，该过滤器随后会应用于涉及该实体的每个查询。对于前面描述的软删除示例，你可以在实体类上设置一个过滤器，以排除软删除的记录。这样，你就不再需要在编写的每个查询中都记得包含 `where` 子句来过滤掉软删除的记录。

假设所有不可驾驶的 `Car` 记录都应在常规查询中被过滤掉。打开 `CarConfiguration` 类，并在 `Configure()` 方法中添加以下代码行：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    ...
    builder.HasQueryFilter(c => c.IsDrivable == true);
    ...
}
```

有了全局查询过滤器后，涉及 `Car` 实体的查询将自动过滤掉不可驾驶的汽车。以下 LINQ 查询会检索所有未被查询过滤器排除的汽车：

```csharp
static void QueryFilters()
{
    //此工厂不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var cars = context.Cars.ToList();
    Console.WriteLine($"可驾驶汽车总数: {cars.Count}");
}
```

生成的 SQL 如下：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
```

> **注意：** 查询过滤器不可叠加。最后一个生效。如果你为 `Car` 实体添加另一个查询过滤器，它将*替换*现有的查询过滤器。

如果需要检索所有记录，包括那些被全局查询过滤器过滤掉的记录，请在 LINQ 查询中添加 `IgnoreQueryFilters()` 方法：

```csharp
static void QueryFilters()
{
    ...
    var allCars = context.Cars.IgnoreQueryFilters().ToList();
    Console.WriteLine($"汽车总数: {allCars.Count}");
    var radios = context.Radios.ToList();
    var allRadios = context.Radios.IgnoreQueryFilters().ToList();
}
```

在 LINQ 查询中添加了 `IgnoreQueryFilters()` 后，生成的 SQL 语句将不再包含排除软删除记录的 `where` 子句：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
```
```

需要注意的是，调用 `IgnoreQueryFilters()` 会移除 LINQ 查询中*所有*实体的查询筛选器，包括 `Include()` 或 `ThenInclude()` 语句中涉及的任何实体。

**注意：** 全局查询筛选器完全是 EF Core 的构造。数据库不会发生任何更改。即使设置了排除不可驾驶汽车的筛选器，如果你打开 SSMS/Azure Data Studio 并运行查询来选择所有 `Inventory`（请记住 `Car` 实体映射到 `Inventory` 表）记录，你仍然会看到所有记录，包括不可驾驶的记录。

## 导航属性上的全局查询筛选器

全局查询筛选器也可以设置在导航属性上。假设你想过滤掉任何位于不可驾驶的 `Car` 中的收音机。该查询筛选器是在 `Radio` 实体的 `CarNavigation` 导航属性上创建的，如下所示（使用 `RadioConfiguration` 类）：

```csharp
public void Configure(EntityTypeBuilder<Radio> builder)
{
    ...
    builder.HasQueryFilter(e => e.CarNavigation.IsDrivable);
    ...
}
```

在执行标准 LINQ 查询时，任何包含不可驾驶汽车的订单都将从结果中排除。以下是 LINQ 语句和生成的 SQL 语句：

```csharp
//C# 代码
static void QueryFilters()
{
    ...
    var radios = context.Radios.ToList();
}
```

```sql
/* 生成的 SQL 查询 */
SELECT [r].[Id], [r].[InventoryId], [r].[HasSubWoofers],
       [r].[HasTweeters], [r].[RadioId], [r].[TimeStamp]
FROM [Radios] AS [r]
INNER JOIN (
    SELECT [i].[Id], [i].[IsDrivable]
    FROM [dbo].[Inventory] AS [i]
    WHERE [i].[IsDrivable] = CAST(1 AS bit)
) AS [t] ON [r].[InventoryId] = [t].[Id]
WHERE [t].[IsDrivable] = CAST(1 AS bit)
```

要移除查询筛选器，请使用 `IgnoreQueryFilters()`。以下是更新后的 LINQ 语句及随后生成的 SQL：

```csharp
//C# 代码
static void QueryFilters()
{
    ...
    var allRadios = context.Radios.IgnoreQueryFilters().ToList();
}
```

```sql
/* 生成的 SQL 查询 */
SELECT [r].[Id], [r].[InventoryId], [r].[HasSubWoofers], [r].[HasTweeters],
       [r].[RadioId], [r].[TimeStamp]
FROM [Radios] AS [r]
```

这里需要提醒一句：EF Core 不会检测循环的全局查询筛选器，因此在向导航属性添加查询筛选器时要小心。

## 使用全局查询筛选器进行显式加载

在显式加载相关数据时，全局查询筛选器同样生效。例如，如果你想加载某个 `Make` 的 `Car` 记录，`IsDrivable` 筛选器将阻止不可驾驶的汽车加载到内存中。以下面的代码片段为例：

```csharp
static void RelatedDataWithQueryFilters()
{
    //工厂方法不应这样使用，但这只是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var make = context.Makes.First(x => x.Id == 1);
    //获取 Cars 集合
    context.Entry(make).Collection(c => c.Cars).Load();
    context.ChangeTracker.Clear();
}
```

现在，生成的 SQL 查询包含不可驾驶汽车的筛选器应该不足为奇。

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
       [i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND ([i].[MakeId] = 1)
```

在显式加载数据时忽略查询筛选器有一个小问题。`Collection()` 方法返回的类型是 `CollectionEntry<Make,Car>`，它没有显式实现 `IQueryable<T>` 接口。要调用 `IgnoreQueryFilters()`，你必须先调用 `Query()`，它会返回一个 `IQueryable<Car>`。

```csharp
static void RelatedDataWithQueryFilters()
{
    ...
    //获取 Cars 集合
    context.Entry(make).Collection(c => c.Cars).Query().IgnoreQueryFilters().Load();
}
```

现在，EF Core 生成的 SQL 不包含不可驾驶汽车的筛选器应该不足为奇：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
       [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[MakeId] = 1
```

使用 `Reference()` 方法从引用导航属性检索数据时，也适用相同流程。首先调用 `Query()`，然后调用 `IgnoreQueryFilters()`。

## 使用 LINQ 执行原始 SQL 查询

有时，为复杂查询编写正确的 LINQ 语句可能比直接编写 SQL 更困难。或者，LINQ 查询生成的 SQL 并非最优。幸运的是，EF Core 提供了一种机制，允许在 `DbSet<T>` 上执行原始 SQL 语句。`FromSqlRaw()` 和 `FromSqlRawInterpolated()` 方法接受一个字符串，该字符串将替换 LINQ 查询。此查询在服务器端执行。

如果原始 SQL 语句是非终止性的（例如，既不是存储过程、用户定义函数、使用公用表表达式的语句，也不是以分号结尾），则可以向查询添加其他 LINQ 语句。其他 LINQ 语句（例如 `Include()`、`OrderBy()` 或 `Where()` 子句）将与原始 SQL 调用以及任何全局查询过滤器组合，整个查询在服务器端执行。

使用 `FromSql` 变体之一时，必须使用数据存储架构和表名（而非实体名称）编写查询。`FromSqlRaw()` 将按原样发送字符串。`FromSqlInterpolated()` 使用 C# 字符串插值，每个插值字符串都会转换为 SQL 参数。只要使用变量，就应该使用插值版本，以获得参数化查询固有的额外保护。

要获取数据库架构和表名，请使用派生 `DbContext` 的 `Model` 属性。`Model` 公开了一个名为 `FindEntityType()` 的方法，该方法返回一个 `IEntityType`，而 `IEntityType` 又具有获取架构和表名的方法。本章前面曾使用此方法为 SQL Server 设置标识插入。

以下代码显示了架构和表名：

```csharp
static void UsingFromSql()
{
    // 工厂不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    IEntityType metadata = context.Model.FindEntityType(typeof(Car).FullName);
    Console.WriteLine(metadata.GetSchema());
    Console.WriteLine(metadata.GetTableName());
}
```

假设上一节中的全局查询过滤器已设置在 `Car` 实体上，以下 LINQ 语句将获取 `Id` 为 1 的第一条库存记录，包含相关的 `Make` 数据，并过滤掉不可驾驶的汽车：

```csharp
int carId = 1;
var car = context.Cars
    .FromSqlInterpolated($"Select * from dbo.Inventory where Id = {carId}")
    .Include(x => x.MakeNavigation)
    .First();
```

**注意：** 遗憾的是，无法使用 C# 字符串插值将表和架构名称添加到查询中，因为 SQL Server 不支持对这些项进行参数化。

LINQ 到 SQL 的转换引擎将原始 SQL 语句与其余 LINQ 语句组合，并执行以下查询：

```sql
SELECT TOP(1) [c].[Id], [c].[Color], [c].[DateBuilt], [c].[Display],
[c].[IsDrivable], [c].[MakeId], [c].[PetName], [c].[TimeStamp],
[m].[Id], [m].[Name], [m].[TimeStamp]
FROM (
    Select * from dbo.Inventory where Id = @p0
) AS [c]
INNER JOIN [Makes] AS [m] ON [c].[MakeId] = [m].[Id]
WHERE [c].[IsDrivable] = CAST(1 AS bit)',N'@p0 int',@p0=1
```

请注意，将原始 SQL 与 LINQ 一起使用时，必须遵守一些规则。

- SQL 查询必须返回实体类型所有属性的数据。

- 列名必须与其映射到的属性匹配（相比 EF 6 中忽略映射的情况有所改进）。

- SQL 查询不能包含相关数据。

## 投影

除了将原始 SQL 查询与 LINQ 一起使用之外，还可以使用投影填充视图模型。投影是指在 LINQ 查询末尾组合另一个对象类型，将数据*投影*到另一种数据类型中。投影可以是原始数据的子集（例如，获取与 where 子句匹配的所有 `Car` 实体的 `Id` 值），也可以是自定义类型，例如 `CarMakeViewModel`。

### 排版后的内容

要获取所有 `Car` 记录的主键列表，请将以下方法添加到你的顶级语句中：

```csharp
static void Projections()
{
    //工厂本不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    List<int> ids = context.Cars.Select(x => x.Id).ToList();
}
```

此语句生成的 SQL 如下所示。请注意，投影中遵循了全局查询过滤器：

```sql
SELECT [i].[Id]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
```

要填充自定义类型，请在 `Select()` 方法中使用 `new` 关键字。新类型的值通过对象初始化进行填充，LINQ to SQL 转换引擎会确保从数据库中检索用于新类型的导航属性。这是通过预先加载实现的，本章稍后将详细介绍。使用以下代码更新 `Projections()` 方法，以创建 `CarMakeViewModel` 实体列表（请注意，必须在文件顶部添加额外的 `using` 语句）：

```csharp
static void Projections()
{
    ...
    var vms = context.Cars.Select(x => new CarMakeViewModel
    {
        CarId = x.Id,
        Color = x.Color,
        DateBuilt = x.DateBuilt.GetValueOrDefault(new DateTime(2020, 01, 01)),
        Display = x.Display,
        IsDrivable = x.IsDrivable,
        Make = x.MakeNavigation.Name,
        MakeId = x.MakeId,
        PetName = x.PetName
    });

    foreach (CarMakeViewModel c in vms)
    {
        Console.WriteLine($"{c.PetName} is a {c.Make}");
    }
}
```

此语句生成的 SQL 如下所示。请注意，为了检索 `Make` 的 `Name` 属性而进行了内连接，并且再次遵循了全局查询过滤器：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
       [i].[IsDrivable], [m].[Name], [i].[MakeId], [i].[PetName]
FROM [dbo].[Inventory] AS [i]
INNER JOIN [Makes] AS [m] ON [i].[MakeId] = [m].[Id]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
```

## 处理数据库生成的值

除了变更跟踪和从 LINQ 生成 SQL 查询之外，使用 EF Core 相比原始 ADO.NET 的一个显著优势是能够无缝处理数据库生成的值。在添加或更新实体后，EF Core 会查询任何数据库生成的数据，并自动用正确的值更新实体。而在原始 ADO.NET 中，你需要自己完成这项工作。

例如，`Inventory` 表有一个整数主键，在 SQL Server 中定义为 `Identity` 列。当添加记录时，SQL Server 会用唯一编号（来自序列）填充 `Identity` 列，并且在正常更新记录期间不允许更新此主键（除非启用了标识插入这一特殊情况）。此外，`Inventory` 表还有一个用于并发检查的 `Timestamp` 列。并发检查将在下一节介绍，但目前只需知道 `Timestamp` 列由 SQL Server 维护，并在任何添加或编辑操作时更新。我们还向表中添加了两个具有默认值的列 `DateBuilt` 和 `IsDrivable`，以及一个计算列 `Display`。

以下代码向 `Inventory` 表添加了一辆新的 `Car`，类似于本章前面使用的代码：

```csharp
static void AddACar()
{
    //工厂本不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var car = new Car
    {
        Color = "Yellow",
        MakeId = 1,
        PetName = "Herbie"
    };
    context.Cars.Add(car);
    context.SaveChanges();
}
```

当执行 `SaveChanges()` 时，会对数据库运行两个查询。第一个查询（如下所示）将新记录插入表中：

```sql
--处理插入操作
INSERT INTO [Dbo].[Inventory] ([Color], [MakeId], [PetName])
VALUES (N'Yellow', 1, N'Herbie');
```

第二个查询返回主键和所有其他服务器生成的数据的值。在此例中，查询返回了 `Id`、`DateBuilt`、`Display`、`IsDrivable` 和 `Timestamp` 的值。然后，EF Core 会用服务器生成的值更新实体。

--将服务器维护的值返回给 EF Core

```sql
SELECT [Id], [DateBuilt], [Display], [IsDrivable], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
```

> **注意**：EF Core 实际执行的是参数化查询，但为了便于阅读，我对 SQL 示例做了简化。

当添加一条记录并为具有默认值的属性赋值时，你会发现 EF Core 不会查询这些属性，因为实体已经拥有正确的值。请看以下示例代码：

## 第 22 章：探索 Entity Framework Core

```csharp
static void AddACarWithDefaultsSet()
{
    //工厂类本不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var car = new Car
    {
        Color = "Yellow",
        MakeId = 1,
        PetName = "Herbie",
        IsDrivable = true,
        DateBuilt = new DateTime(2021,01,01)
    };
    context.Cars.Add(car);
    context.SaveChanges();
}
```

当执行 `SaveChanges()` 时，会运行以下两条 SQL 语句。请注意，仅检索了 `Id`（主键）、`Display` 和 `TimeStamp` 的值：

```sql
--插入值
INSERT INTO [dbo].[Inventory] ([Color], [DateBuilt], [IsDrivable], [MakeId], [PetName])
VALUES (N'Yellow','2021-01-01 00:00:00',1,1, N'Herbie');

--获取数据库管理的值
SELECT [Id], [Display], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
```

更新记录时，主键值已知，因此仅返回由数据库控制的非主键字段。沿用之前的 `Car` 示例，当记录更新时，仅查询并返回更新后的 `Timestamp` 值。以下代码从数据库中检索一条 `Car` 记录，更改颜色，然后保存更新后的 `Car`：

```csharp
static void UpdateACar()
{
    //工厂类本不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var car = context.Cars.First(c => c.Id == 1);
    car.Color = "White";
    context.SaveChanges();
}
```

`SaveChanges()` 命令执行以下 SQL，首先保存更新，然后返回新的 `Display` 和 `TimeStamp` 值。同样，此 SQL 已从参数化版本简化。不必担心 `where` 子句中的 `TimeStamp` 值，这将在下一节中解释。

```sql
//更新汽车记录
UPDATE [dbo].[Inventory] SET [Color] = N'White'
WHERE [Id] = 1 AND [TimeStamp] = 0x00000000000007E1;

//将更新后的 Display 和 TimeStamp 值返回给 EF Core
SELECT [Display], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = 1;
```

此过程同样适用于向数据库添加和/或更新多个项目。EF Core 知道如何将从数据库检索到的值与集合中的正确实体进行关联。

## 并发检查

当两个独立的进程（用户或系统）试图大致同时更新同一条记录时，就会产生并发问题。例如，用户 1 和用户 2 都获取了客户 A 的数据。用户 1 更新地址并保存更改。用户 2 更新信用评级并尝试保存同一条记录。

如果用户 2 的保存成功，则用户 1 的更改将被还原，因为地址是在用户 2 检索记录之后更改的。另一种选择是让用户 2 的保存失败，在这种情况下，用户 1 的更改得以保留，但用户 2 的更改不会保存。

如何处理这种情况取决于应用程序的需求。解决方案包括从什么都不做（第二次更新覆盖第一次），到使用乐观并发（第二次更新失败），再到更复杂的解决方案（例如检查单个字段）。除了选择什么都不做（普遍认为这是一个糟糕的编程思路）之外，开发人员需要了解何时会出现并发问题，以便能够妥善处理。

幸运的是，许多现代数据库都提供了工具来帮助开发团队处理并发问题。

SQL Server 有一个内置数据类型 `timestamp`，它是 `rowversion` 的同义词。如果某列定义为 `timestamp` 数据类型，当向数据库添加记录时，该列的值由 SQL Server 创建；当更新记录时，该列的值也会被更新。该值实际上保证唯一，且完全由 SQL Server 控制，因此你只需“选择加入”即可，无需做其他操作。

EF Core 可以通过在实体上实现 `Timestamp` 属性（在 C# 中表示为 `byte[]`）来利用 SQL Server 的 `timestamp` 数据类型。使用 `Timestamp` 特性或 Fluent API 指定的实体属性，在更新或删除记录时会被添加到 `where` 子句中。如你在上一个示例中所见，生成的 SQL 不仅使用主键值，还会将 `timestamp` 属性的值添加到 `where` 子句中。这将结果限制为主键和 `timestamp` 值都匹配的记录。如果其他用户（或系统）已更新了该记录，则 `timestamp` 值将不匹配，更新或删除语句将不会更新该记录。以下是上一个更新示例，突出显示了使用 `Timestamp` 列的查询：

```sql
UPDATE [dbo].[Inventory] SET [Color] = N'White'
WHERE [Id] = 1 AND [TimeStamp] = 0x00000000000007E1;
```

数据库（如 SQL Server）在添加、更新或删除记录时会报告受影响的行数。如果数据库报告的受影响行数与 `ChangeTracker` 预期更改的行数不同，EF Core 会抛出 `DbUpdateConcurrencyException` 并回滚整个事务。`DbUpdateConcurrencyException` 包含所有未持久化记录的信息，包括原始值（从数据库加载实体时的值）和当前值（用户/系统更新后的值）。还有一个方法可以获取当前数据库值（这需要再次调用服务器）。有了这些丰富的信息，开发人员就可以根据应用程序的需求处理并发错误。以下代码展示了这一过程：

```csharp
static void ThrowConcurrencyException()
{
    //此工厂不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    try
    {
        //获取一条汽车记录（哪条记录无关紧要）
        var car = context.Cars.First();
        //在上下文外部更新数据库
        context.Database.ExecuteSqlInterpolated($"Update dbo.Inventory set Color='Pink' where Id = {car.Id}");
        //在更改跟踪器中更新汽车记录，然后尝试保存更改
        car.Color = "Yellow";
        context.SaveChanges();
    }
    catch (DbUpdateConcurrencyException ex)
    {
        //获取更新失败的实体
        var entry = ex.Entries[0];
        //获取原始值（加载实体时的值）
        PropertyValues originalProps = entry.OriginalValues;
        //获取当前值（由此代码路径更新后的值）
        PropertyValues currentProps = entry.CurrentValues;
        //从数据存储中获取当前值 –
        //注意：这需要再次调用数据库
        PropertyValues databaseProps = entry.GetDatabaseValues();
    }
}
```

## 连接弹性

## 瞬时错误处理与重试机制

瞬时错误难以调试，更难以重现。幸运的是，许多数据库提供程序都内置了重试机制，用于处理数据库系统中的故障（如 `tempdb` 问题、用户限制等），EF Core 可以利用这些机制。对于 SQL Server，`SqlServerRetryingExecutionStrategy` 会捕获瞬时错误（由 SQL Server 团队定义），如果通过 `DbContextOptions` 在派生的 `DbContext` 上启用，EF Core 会自动重试操作，直到达到最大重试次数。

对于 SQL Server，有一个快捷方法可以使用所有默认设置来启用 `SqlServerRetryingExecutionStrategy`。与 `SqlServerOptions` 一起使用的方法是 `EnableRetryOnFailure()`，如下所示：

```csharp
public ApplicationDbContext CreateDbContext(string[] args)
{
    var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
    var connectionString = @"server=.,5433;Database=AutoLot50;User Id=sa;Password=P@ssw0rd;";
    optionsBuilder.UseSqlServer(connectionString, options => options.EnableRetryOnFailure());
    return new ApplicationDbContext(optionsBuilder.Options);
}
```

最大重试次数和重试间隔时间可根据应用程序需求进行配置。如果操作未完成且已达到重试限制，EF Core 将通过抛出 `RetryLimitExceededException` 来通知应用程序连接问题。开发人员处理此异常时，可将相关信息传达给用户，从而提供更好的体验。

```csharp
try
{
    Context.SaveChanges();
}
catch (RetryLimitExceededException ex)
{
    // 发生重试限制错误
    // 应智能处理
    Console.WriteLine($"超出重试限制！{ex.Message}");
}
```

使用执行策略时，必须在执行策略的上下文中创建显式事务：

```csharp
static void TransactionWithExecutionStrategies()
{
    // 工厂本不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var strategy = context.Database.CreateExecutionStrategy();
    strategy.Execute(() =>
    {
        using var trans = context.Database.BeginTransaction();
        try
        {
            //actionToExecute();
            trans.Commit();
        }
        catch (Exception ex)
        {
            trans.Rollback();
        }
    });
}
```

对于未提供内置执行策略的数据库提供程序，也可以创建自定义执行策略。更多信息，请参阅 EF Core 文档：[`docs.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency`](https://docs.microsoft.com/en-us/ef/core/miscellaneous/connection-resiliency)

## 数据库函数映射

SQL Server 函数可以映射到 C# 方法，并包含在 LINQ 语句中。C# 方法仅作为占位符，服务器函数会被折叠到查询生成的 SQL 中。EF Core 在已有的标量函数映射支持基础上，新增了对表值函数映射的支持。

EF Core 已支持许多内置的 SQL Server 函数。C# 的空合并运算符（`??`）会转换为 SQL Server 的 `coalesce` 函数。`String.IsNullOrEmpty()` 会转换为空值检查，并使用 SQL Server 的 `len` 函数检查空字符串。

要查看用户定义函数的实际映射效果，请创建一个基于 `MakeId` 返回 Car 记录数量的用户定义函数：

```sql
CREATE FUNCTION udf_CountOfMakes ( @makeid int )
RETURNS int
AS
BEGIN
    DECLARE @Result int
    SELECT @Result = COUNT(makeid) FROM dbo.Inventory WHERE makeid = @makeid
    RETURN @Result
END
GO
```

要在 C# 中使用此函数，请在派生的 `DbContext` 类中创建一个新函数。此函数的 C# 主体永远不会执行；它仅作为映射到 SQL Server 函数的占位符。请注意，此方法可以放在任何位置，但通常放在派生的 `DbContext` 类中以便于发现：

```csharp
[DbFunction("udf_CountOfMakes", Schema = "dbo")]
public static int InventoryCountFor(int makeId)
    => throw new NotSupportedException();
```

现在，此函数可以在 LINQ 查询中使用，并成为生成 SQL 的一部分。要查看实际效果，请将以下代码添加到顶级语句中：

```csharp
static void UsingMappedFunctions()
{
    // 工厂本不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var makes = context.Makes
        .Where(x=> ApplicationDbContext.InventoryCountFor(x.Id) > 1).ToList();
}
```

执行此代码时，将执行以下 SQL：

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [Makes] AS [m]
WHERE [dbo].udf_CountOfMakes > 1
```

EF Core 还支持映射表值函数。请将以下函数添加到您的数据库中：

```sql
CREATE FUNCTION udtf_GetCarsForMake ( @makeId int )
RETURNS TABLE
AS
RETURN
(
    -- 在此处添加带有参数引用的 SELECT 语句
    SELECT Id, IsDrivable, DateBuilt, Color, PetName, MakeId, TimeStamp, Display
    FROM Inventory WHERE MakeId = @makeId
)
GO
```

将以下代码添加到你的 `ApplicationDbContext` 类中：

```csharp
[DbFunction("udtf_GetCarsForMake", Schema = "dbo")]
public IQueryable<Car> GetCarsFor(int makeId)
=> FromExpression(()=>GetCarsFor(makeId));
```

`FromExpression()` 调用允许直接在派生的 `DbContext` 上调用该函数，而无需使用常规的 `DbSet<T>`。将以下代码添加到你的顶级语句中，以执行表值函数：

```csharp
static void UsingMappedFunctions()
{
    // 工厂本不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var makes = context.Makes.Where(x=>ApplicationDbContext.InventoryCountFor(x.Id)>1).ToList();
    var cars = context.GetCarsFor(1).ToList();
}
```

以下 SQL 语句会被执行（请注意，使用数据库函数时，全局查询过滤器会生效）：

```sql
exec sp_executesql N'SELECT [u].[Id], [u].[Color], [u].[DateBuilt],
[u].[Display], [u].[IsDrivable], [u].[MakeId],
[u].[PetName], [u].[TimeStamp]
FROM [dbo].udtf_GetCarsForMake AS [u]
WHERE [u].[IsDrivable] = CAST(1 AS bit)',
N'@__makeId_1 int',@__makeId_1=1
```

有关数据库函数映射的更多信息，请查阅文档：[`docs.microsoft.com/en-us/ef/core/querying/user-defined-function-mapping`](https://docs.microsoft.com/en-us/ef/core/querying/user-defined-function-mapping)

## `EF.Functions`

静态类 `EF` 被创建为 CLR 方法的占位符，这些方法会通过上一节介绍的数据库函数映射机制转换为数据库函数。主要区别在于，所有实现细节都由数据库提供程序处理。表 22-1 列出了可用的函数。

**表 22-1.** 通过 `EF.Functions` 提供的函数

| 函数 | 含义 |
|----------|-----------------|
| `Like()` | SQL `LIKE` 操作的实现。大小写敏感性和语法取决于数据库。对于 SQL Server，比较不区分大小写，并且必须提供通配符（`%`）。 |
| `Random()` | 在 EF Core 6 中引入，返回一个介于 0 和 1（含）之间的伪随机数。映射到 SQL Server 的 `RAND` 函数。 |
| `Collate<TProperty>()` | 指定在 LINQ 查询中使用的排序规则。 |
| `Contains()` | 映射到 SQL Server 的 `CONTAINS` 函数。表必须建立全文索引才能使用 `Contains()`。 |
| `FreeText()` | 映射到服务器的 `FREETEXT` 存储函数。表必须建立全文索引才能使用 `FreeText()`。 |
| `DataLength()` | 返回用于表示表达式的字节数。 |
| `DateDiffYear()` | 计算开始日期和结束日期之间跨越的边界时间间隔数。映射到 SQL Server 的 `DATEDIFF` 函数。 |
| `DateDiffMonth()` | （同上） |
| `DateDiffWeek()` | （同上） |
| `DateDiffDay()` | （同上） |
| `DateDiffHour()` | （同上） |
| `DateDiffMinute()` | （同上） |
| `DateDiffSecond()` | （同上） |
| `DateDiffMillisecond()` | （同上） |
| `DateDiffMicrosecond()` | （同上） |
| `DateDiffNansecond()` | （同上） |
| `DateFromParts()` | 为指定的年、月、日初始化 `DateTime` 结构的新实例。映射到 SQL Server 的 `DATEFROMPARTS` 函数。 |
| `DateTime2FromParts()` | 为指定的年、月、日、时、分、秒、小数部分和精度初始化 `DateTime` 结构的新实例。映射到 SQL Server 的 `DATETIME2FROMPARTS` 函数。 |
| `DateTimeFromParts()` | 为指定的年、月、日、时、分、秒、毫秒初始化 `DateTime` 结构的新实例。映射到 SQL Server 的 `DATETIMEFROMPARTS` 函数。 |
| `DateTimeOffsetFromParts()` | 为指定的年、月、日、时、分、秒……初始化 `DateTimeOffset` 结构的新实例。`fractions`、`hourOffset`、`minuteOffset` 和 `precision`。映射到 SQL Server 的 `DATETIMEOFFSETFROMPARTS` 函数。 |
| `SmallDateTimeFromParts()` | 使用指定的年、月、日、小时和分钟初始化 `DateTime` 结构的新实例。对应于 SQL Server 的 `SMALLDATETIMEFROMPARTS` 函数。 |
| `TimeFromParts()` | 使用指定的小时、分钟、秒、`fractions` 和 `precision` 初始化 `TimeSpan` 结构的新实例。映射到 SQL Server 的 `TIMEFROMPARTS` 函数。 |
| `IsDate()` | 验证给定字符串是否为日期。映射到 SQL Server 的 `ISDATE()`。 |

为了演示如何使用 `EF.Functions.Like` 方法，请将以下本地函数添加到你的顶级语句中：

```csharp
static void UseEFFunctions()
{
    Console.WriteLine("Using Like");
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);

    //Same as contains
    var cars = context.Cars.IgnoreQueryFilters().Where(x=>EF.Functions.Like(x.PetName,"%Clunk%")).ToList();
    foreach (var c in cars)
    {
        Console.WriteLine($"{c.PetName} was found");
    }

    //Same as Starts with
    cars = context.Cars.IgnoreQueryFilters().Where(x=>EF.Functions.Like(x.PetName,"Clun%")).ToList();
    foreach (var c in cars)
    {
        Console.WriteLine($"{c.PetName} was found");
    }

    //Same as Ends with
    cars = context.Cars.IgnoreQueryFilters().Where(x=>EF.Functions.Like(x.PetName,"%er")).ToList();
    foreach (var c in cars)
    {
        Console.WriteLine($"{c.PetName} was found");
    }
}
```

请注意，SQL Server 通配符（`%`）的使用方式与 T-SQL 查询中完全相同。

## 语句批处理

EF Core 通过在一个或多个批处理中执行语句，显著提升了将更改保存到数据库时的性能。这减少了应用程序与数据库之间的往返次数，从而提高了性能，并可能降低成本（例如，对于按事务收费的云数据库）。

EF Core 使用表值参数对创建、更新和删除语句进行批处理。EF 批处理的语句数量取决于数据库提供程序。例如，对于 SQL Server，批处理在少于 4 条语句和超过 40 条语句时效率较低，因此 EF Core 会将语句数量上限设为 42。无论批处理数量如何，所有语句仍在一个事务中执行。批处理大小也可以通过 `DbContextOptions` 进行配置，但建议在大多数（如果不是全部）情况下让 EF Core 自行计算批处理大小。

如果你要在一个事务中插入四辆汽车，如下所示：

## 值转换器

值转换器用于在从数据库检索数据和保存数据时自动进行数据转换。EF Core 附带了一系列内置值转换器（你可以在[此处](https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.storage.valueconversion)查看完整列表）。除了内置值转换器之外，你还可以创建自己的转换器。例如，你可以将 `Car` 的价格以数值形式存储在数据库中，但以货币字符串形式显示价格。

表 22-2 列出了 EF Core 中许多可用的内置值转换器。除了 EF Core 自带的转换器外，你还可以创建自己的转换器。

**第 22 章 ■ 探索 Entity Framework Core**

***表 22-2.** 部分 EF Core 值转换器*

| **值转换器** | **用途说明** |
| --- | --- |
| `BoolToStringConverter` | 将布尔值与两个字符串值之间进行相互转换。 |
| `BytesToStringConverter` | 将字节数组与字符串之间进行相互转换。 |
| `CharToStringConverter` | 将 `Char` 与单字符 `String` 之间进行相互转换。 |
| `DateTimeOffsetToBinaryConverter` | 将 `DateTime` 与二进制表示形式（`long` 类型）之间进行相互转换。`DateTime` 的精度会被截断至 0.1 毫秒以上。 |
| `DateTimeOffsetToBytesConverter` | 将 `DateTime` 与字节数组之间进行相互转换。 |
| `DateTimeOffsetToStringConverter` | 将 `DateTimeOffset` 与字符串之间进行相互转换。 |
| `DateTimeToBinaryConverter` | 使用 `ToBinary()` 方法转换 `DateTime`。这将保留 `DateTimeKind`。 |
| `DateTimeToStringConverter` | 将 `DateTime` 与字符串之间进行相互转换。 |
| `DateTimeToTicksConverter` | 将 `DateTime` 与 `Ticks` 之间进行相互转换。 |
| `EnumToNumberConverter<TEnum,TNumber>` | 将枚举值与其底层数值表示形式之间进行相互转换。 |
| `EnumToStringConverter<TEnum>` | 将枚举值与其字符串表示形式之间进行相互转换。 |
| `GuidToStringConverter` | 使用标准的“8-4-4-4-12”格式将 `Guid` 与 `String` 之间进行相互转换。 |
| `NumberToStringConverter<TNumber>` | 将数值与其字符串表示形式之间进行相互转换。 |
| `StringToBoolConverter` | 将字符串与布尔值之间进行相互转换。 |
| `StringToBytesConverter` | 将字符串与字节数组之间进行相互转换。 |
| `StringToCharConverter` | 将字符串与 `Char` 值之间进行相互转换。 |
| `StringToDateTimeConverter` | 将字符串与 `DateTime` 值之间进行相互转换。 |
| `StringToDateTimeOffsetConverter` | 将字符串与 `DateTimeOffset` 值之间进行相互转换。 |
| `StringToEnumConverter<TEnum>` | 将字符串与枚举值之间进行相互转换。 |
| `StringToGuidConverter` | 使用标准的“8-4-4-4-12”格式将字符串与 `Guid` 之间进行相互转换。 |
| `StringToNumberConverter<TNumber>` | 将字符串与数值之间进行相互转换。 |
| `StringToTimeSpanConverter` | 将字符串与 `TimeSpan` 值之间进行相互转换。 |
| `StringToUriConverter` | 将字符串与 `Uri` 值之间进行相互转换。 |
| `TimeSpanToStringConverter` | 将 `TimeSpan` 与字符串之间进行相互转换。 |
| `TimeSpanToTicksConverter` | 将 `TimeSpan` 与 `Ticks` 之间进行相互转换。 |
| `UriToStringConverter` | 将 `Uri` 与 `String` 之间进行相互转换。 |
| `ValueConverter` | 定义模型中一种类型的对象与存储中相同或不同类型对象之间的转换。 |

**第 22 章 ■ 探索 Entity Framework Core**

许多内置值转换器无需任何配置。在许多情况下，EF Core 会自动将 C# 的 `bool` 转换为 SQL Server 的 `bit` 数据类型，无需你进行任何干预。

```csharp
static void Batching()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var cars = new List<Car>
    {
        new Car { Color = "Yellow", MakeId = 1, PetName = "Herbie" },
        new Car { Color = "White", MakeId = 2, PetName = "Mach 5" },
        new Car { Color = "Pink", MakeId = 3, PetName = "Avon" },
        new Car { Color = "Blue", MakeId = 4, PetName = "Blueberry" },
    };
    context.Cars.AddRange(cars);
    context.SaveChanges();
}
```

EF Core 会将语句批处理为单个调用。生成的查询如下所示：

```sql
exec sp_executesql N'SET NOCOUNT ON;
DECLARE @inserted0 TABLE ([Id] int, [_Position] [int]);
MERGE [dbo].[Inventory] USING (
    VALUES (@p0, @p1, @p2, 0),
           (@p3, @p4, @p5, 1),
           (@p6, @p7, @p8, 2),
           (@p9, @p10, @p11, 3)) AS i ([Color], [MakeId], [PetName], _Position) ON 1=0
WHEN NOT MATCHED THEN
    INSERT ([Color], [MakeId], [PetName])
    VALUES (i.[Color], i.[MakeId], i.[PetName])
    OUTPUT INSERTED.[Id], i._Position
    INTO @inserted0;
SELECT [t].[Id], [t].[DateBuilt], [t].[Display], [t].[IsDrivable], [t].[TimeStamp] FROM
    [dbo].[Inventory] t
    INNER JOIN @inserted0 i ON ([t].[Id] = [i].[Id])
ORDER BY [i].[_Position];
',N'@p0 nvarchar(50),@p1 int,@p2 nvarchar(50),@p3 nvarchar(50),@p4 int,@p5 nvarchar(50),
@p6 nvarchar(50),@p7 int,@p8 nvarchar(50),@p9 nvarchar(50),@p10 int,@p11 nvarchar(50)',
@p0=N'Yellow',@p1=1,@p2=N'Herbie',@p3=N'White',@p4=2,@p5=N'Mach 5',@p6=N'Pink',@p7=3,
@p8=N'Avon',@p9=N'Blue',@p10=4,@p11=N'Blueberry'
```

# 值转换器

> **注意** 值转换器是在模型上设置的。虽然它们允许在模型和数据库之间映射不同的数据类型，但转换器仅在使用 EF Core 查询数据库时才会被使用。直接查询数据库将返回数据库类型，而不是转换后的类型。

例如，要从数据库返回字符串值而不是十进制值，首先更新 `Car` 类，使其包含一个字符串类型的 `Price` 属性：

```csharp
public class Car : BaseEntity
{
    ...
    public string Price { get; set; }
    ...
}
```

如果你正在跟随学习，请确保通过创建和应用迁移来更新数据库：

```
dotnet ef migrations add Price -o Migrations -c AutoLot.Samples.ApplicationDbContext
```

```
dotnet ef database update Price -c AutoLot.Samples.ApplicationDbContext
```

将以下全局 `using` 语句添加到 `GlobalUsings.cs` 文件中：

```
global using Microsoft.EntityFrameworkCore.Storage.ValueConversion;
global using System.Globalization;
```

接下来，在 `CarConfiguration` 类的 `Configure()` 方法中添加代码，以使用内置的 `StringToNumberConverter`，如下所示：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    ...
    builder.Property(p=>p.Price).HasConversion(new StringToNumberConverter<decimal>());
    ...
}
```

如果你希望对值有更多控制，例如将价格格式化为货币，你可以创建自定义转换器。将 `CarConfiguration` 类中的值转换更新为以下内容：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    ...
    CultureInfo provider = new CultureInfo("en-us");
    NumberStyles style = NumberStyles.Number | NumberStyles.AllowCurrencySymbol;
    builder.Property(p => p.Price)
        .HasConversion(
            v => decimal.Parse(v, style, provider),
            v => v.ToString("C2"));
    ...
}
```

第一个参数是将进入数据库的值进行转换，第二个参数是将从数据库出来的数据进行格式化。

添加 `Price` 列破坏了本章前面创建的表值函数。要修正此问题，请更新函数以包含新列：

```sql
ALTER FUNCTION udtf_GetCarsForMake ( @makeId int )
RETURNS TABLE
AS
RETURN
(
    -- Add the SELECT statement with parameter references here
    SELECT Id, IsDrivable, DateBuilt, Color, PetName, MakeId, TimeStamp, Display, Price
    FROM Inventory WHERE MakeId = @makeId
)
```

有关值转换的更多信息，请阅读文档：[`docs.microsoft.com/en-us/ef/core/modeling/value-conversions`](https://docs.microsoft.com/en-us/ef/core/modeling/value-conversions)

## 影子属性

影子属性是未在模型中显式定义，但由于 EF Core 而存在的属性。这些属性的值和状态完全由更改跟踪器维护。影子属性的一个用途是表示导航属性的外键（如果外键未定义为实体的一部分）。另一个用途是用于临时表，接下来将讨论。

未由 EF Core 添加到实体的影子属性只能通过使用 `Property()` 方法的 Fluent API 来定义。如果传递给 `Property()` 方法的属性名称与实体的现有属性（先前定义的影子属性或显式属性）匹配，则 Fluent API 代码会配置该现有属性。否则，会为实体创建一个影子属性。要向 `Car` 实体添加一个类型为 `bool?`、名为 `IsDeleted` 且默认值为 `true` 的影子属性，请将以下代码添加到 `CarConfiguration` 类的 `Configure()` 方法中：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    builder.Property<bool?>("IsDeleted").IsRequired(false).HasDefaultValue(true);
    // omitted for brevity
}
```

影子属性只能通过更改跟踪器访问，因此必须从数据库作为跟踪实体加载。例如，以下代码将无法编译：

```csharp
static void ShadowProperties()
{
    Console.WriteLine("Shadow Properties");
    // The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var newCar = new Car
    {
        Color = "Blue",
        PetName = "TestRecord",
        MakeId = context.Makes.First().Id,
        // Can't do this (compile error):
        // IsDeleted = false
    };
}
```

但是，一旦记录添加到更改跟踪器，就可以访问 `IsDeleted` 属性：

```csharp
static void ShadowProperties()
{
    Console.WriteLine("Shadow Properties");
    // omitted for brevity
    context.Cars.Add(newCar);
    context.Entry(newCar).Property("IsDeleted").CurrentValue = true;
}
```

影子属性也可以在 LINQ 查询中访问。以下代码首先将所有 `Car` 记录加载到更改跟踪器中，然后每隔一条记录将 `IsDeleted` 设置为 `false`。更新数据库后，下一个 LINQ 查询检索所有已删除的汽车：

```markdown
## SQL Server 临时表支持

SQL Server 临时表会自动跟踪表中曾经存储的所有数据。这是通过使用历史表来实现的，每当对主表进行更改或删除时，数据的带时间戳副本就会存储到历史表中。然后，历史数据可用于查询、审计或恢复。`EF Core` 6 增加了对创建临时表、将普通表转换为临时表、查询历史数据以及从某个时间点恢复数据的支持。

### 配置临时表

要添加默认的临时表支持，请使用 `ToTable()` Fluent API 方法。此方法也可用于指定表名和架构，但在我们的示例中，由于 `Car` 实体上的 `Table` 属性，不需要这样做。更新 `CarConfiguration` 类的 `Configure()` 方法以添加 `ToTable()` 调用：

```csharp
public void Configure(EntityTypeBuilder<Car> builder)
{
    // specify table name and schema – not needed because of the Table attribute
    // builder.ToTable("Inventory", "dbo", b=> b.IsTemporal());
    builder.ToTable(b=> b.IsTemporal());
    // omitted for brevity
}
```

> **注意：** 拆分表不支持用作临时表。这包括从使用拥有实体的实体生成的任何表。

创建新的 `EF Core` 迁移并更新数据库后，`Inventory` 表将转换为系统版本控制的临时表，并带有两个额外的 `datetime2` 列：`PeriodEnd` 和 `PeriodStart`。这还会在与主表相同的架构（在此示例中为 `dbo`）中创建一个名为 `<ClassName>History`（在此示例中为 `CarHistory`）的历史表。此历史表是更新后的 `Inventory` 表的克隆，并存储对 `Inventory` 表所做的任何更改的历史记录。

可以在 `IsTemporal()` 方法中控制额外列和表的名称（以及历史表的架构）。以下示例分别使用名称 `ValidFrom` 和 `ValidTo` 作为 `PeriodStart` 和 `PeriodEnd`；将表命名为 `InventoryAudit`；并将表放置在 `audits` 架构中：

```csharp
builder.ToTable(b => b.IsTemporal(t =>
{
    t.HasPeriodEnd("ValidTo");
    t.HasPeriodStart("ValidFrom");
    t.UseHistoryTable("InventoryAudit", "audits");
}));
```

![img/index-1023_1.png](img/index-1023_1.png)

**注意**：在撰写本文时，`EF Core` 和 `SQL Server` 都不会在架构不存在时为历史表创建架构。请确保使用现有架构，或通过添加以下内容更新迁移以确保架构存在：`migrationBuilder.EnsureSchema("audits");`

将此更改迁移到数据库后，当您使用 `Azure Data Studio`（或 `SSMS`）检查表时，您将看到 `Inventory` 表被标记为“系统版本控制”，并且当展开节点时，您将看到 `audits.InventoryAudit` 表。`InventoryAudit` 表被标记为“历史”，如图 22-1 所示。

**图 22-1.** Inventory 和 InventoryAudit 表

如果展开 `Columns` 节点，您将看到添加到表中的两个新字段，展开 `InventoryAudit` 表，您将看到该表是 `Inventory` 表的克隆，如图 22-2 所示。

![img/index-1024_1.png](img/index-1024_1.png)

**图 22-2.** Inventory 和 InventoryAudit 列

关于临时表的一个重要说明：常规查询不会返回时间戳字段，因为 `EF Core` 将它们配置为 `HIDDEN`。如果执行以下查询，您将只看到常规字段返回：

```sql
SELECT * FROM dbo.Inventory
```

要返回新字段，必须显式指定它们，如下所示：

```sql
SELECT *,ValidFrom, ValidTo FROM dbo.Inventory
```

当使用 `LINQ` 查询表时，`EF Core` 会在查询中包含时间戳属性。例如，以下查询无需对 `Car` 类进行任何修改即可正常工作：

```csharp
var c = context.Cars.First();
```

注意生成的 `SQL` 中包含两个时间戳列：

```sql
SELECT TOP(1) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDeleted],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp],
[i].[ValidFrom], [i].[ValidTo]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
```

`EF Core` 将附加列作为影子属性添加到您的实体中。如前一节所示，影子属性作为数据库表中的列存在，但未在实体上显式定义。

当您使用 `FromSqlRaw()`/`FromSqlInterpolated()`、存储过程或用户定义函数实例化类时，问题就会出现。正如您所学到的，当通过 `LINQ` 以外的任何方式填充实体时，查询必须返回预期的每个属性。即使 `ValidFrom` 和 `ValidTo` 属性未在 `Car` 实体上定义，`EF Core` 仍然期望它们被返回。

这破坏本章中的一些先前代码。要修复它，首先回到 `UsingFromSql()` 局部函数，并将 `FromSqlInterpolated()` 调用更新为以下内容：

```csharp
var car = context.Cars
.FromSqlInterpolated($"Select *,ValidFrom,ValidTo from dbo.Inventory where Id = {carId}")
.Include(x => x.MakeNavigation)
.First();
```

接下来，将表值函数 `udtf_GetCarsForMake()` 更新为以下内容：

```sql
ALTER FUNCTION udtf_GetCarsForMake ( @makeId int )
RETURNS TABLE
AS
RETURN
(
    -- Add the SELECT statement with parameter references here
    SELECT Id, IsDrivable, DateBuilt, Color, PetName, MakeId, TimeStamp, Display, Price, IsDeleted
    FROM Inventory WHERE MakeId = @makeId
)
```

```csharp
static void ShadowProperties()
{
    Console.WriteLine("Shadow Properties");
    // The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    // omitted for brevity
    var cars = context.Cars.ToList();
    foreach (var c in cars.Where(c=>c.Id % 2 == 0))
    {
        context.Entry(c).Property("IsDeleted").CurrentValue = false;
    }
    context.SaveChanges();
    var nonDeletedCars = context.Cars.Where(c=> !EF.Property<bool>(c,"IsDeleted")).ToList();
    foreach (Car c in nonDeletedCars)
    {
        Console.WriteLine($"{c.PetName} is deleted? {context.Entry(c).Property("IsDeleted").CurrentValue}");
    }
}
```

添加 `IsDeleted` 列也破坏了本章前面创建的表值函数。更新函数以包含新列：

```sql
ALTER FUNCTION udtf_GetCarsForMake ( @makeId int )
RETURNS TABLE
AS
RETURN
(
    -- Add the SELECT statement with parameter references here
    SELECT Id, IsDrivable, DateBuilt, Color, PetName, MakeId, TimeStamp, Display, Price, IsDeleted
    FROM Inventory WHERE MakeId = @makeId
)
```
```

```
ALTER FUNCTION `udtf_GetCarsForMake` ( `@makeId` int )
RETURNS TABLE
AS
RETURN
(
-- 在此处添加带有参数引用的 SELECT 语句
SELECT Id, IsDrivable, DateBuilt, Color, PetName, MakeId,
TimeStamp, Display, Price, IsDeleted, ValidFrom, ValidTo
FROM Inventory WHERE MakeId = `@makeId`
)
```

## 主表与历史表的交互

由于`PeriodStart`和`PeriodEnd`列值由`SQL Server`维护，您可以像添加临时表支持之前一样继续使用`Car`实体。更新和删除始终针对主表，而不引用影子属性的查询会检索表的当前状态。虽然在使用基于`LINQ`的正常`CRUD`操作时，非临时表和临时表之间似乎没有任何区别，但在幕后，与历史表之间存在持续的交互。