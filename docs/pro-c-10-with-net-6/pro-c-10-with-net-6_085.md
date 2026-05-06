# EF Core 自动关联与预先加载

除了能够使用导航属性加载相关数据外，EF Core 还会在实体加载到更改跟踪器（`Change Tracker`）时自动修复它们之间的关系。例如，假设所有 `Make` 记录都已加载到 `DbSet<Make>` 集合属性中。接下来，所有 `Car` 记录都加载到 `DbSet<Car>` 中。即使这些记录是分别加载的，它们仍然可以通过导航属性相互访问。

## 预先加载（Eager Loading）

*预先加载* 是指通过一次数据库调用从多个表中加载相关记录的技术。这类似于在 T-SQL 中创建使用连接（`join`）关联两个或多个表的查询。当实体具有导航属性，并且这些属性在 LINQ 查询中使用时，翻译引擎会使用连接从相关表中获取数据并加载相应的实体。这通常比先执行一个查询从一个表中获取数据，然后为每个相关表运行额外查询要高效得多。对于那些使用单个查询效率较低的情况，EF Core 5 引入了查询拆分（query splitting），将在下一节介绍。

`Include()` 和 `ThenInclude()`（用于后续导航属性）方法用于在 LINQ 查询中遍历导航属性。如果关系是必需的，LINQ 翻译引擎将创建内连接（`inner join`）。如果关系是可选的，翻译引擎将创建左连接（`left join`）。

例如，要加载所有 `Car` 记录及其相关的 `Make` 信息，请执行以下 LINQ 查询：

```csharp
static void RelatedData()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var carsWithMakes = context.Cars.Include(c => c.MakeNavigation).ToList();
    context.ChangeTracker.Clear();
}
```

上述 LINQ 查询对数据库执行以下查询：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
       [i].[MakeId], [i].[PetName], [i].[TimeStamp],
       [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [Dbo].[Inventory] AS [i]
INNER JOIN [dbo].[Makes] AS [m] ON [i].[MakeId] = [m].[Id]
```

> **注意**：`SELECT` 语句返回 `Inventory` 和 `Makes` 表的所有字段。EF Core 随后正确连接数据，返回正确的对象图。

`MakeNavigation` 属性是一个必需的关系，因为 `Car` 实体的 `MakeId` 属性是不可为空的。由于它是必需的，`Make` 表通过 `INNER JOIN` 连接到 `Inventory` 表。如果导航属性是可选的（`MakeId` 定义为可为空的 `int`），则连接将是 `OUTER JOIN`。下一个示例演示了生成的查询中的可选关系。

可以在同一个查询中使用多个 `Include()` 语句，将多个实体连接到原始实体。要向下遍历导航属性树，请在 `Include()` 之后使用 `ThenInclude()`。例如，要获取所有 `Make` 记录及其相关的 `Car` 记录以及这些 `Car` 的 `Driver` 记录，请使用以下语句：

```csharp
var makesWithCarsAndDrivers = context.Makes.Include(c => c.Cars).ThenInclude(d => d.Drivers).ToList();
```

> **注意**：在 `ChangeTracker` 上调用 `Clear()` 是为了确保之前的代码示例不会干扰正在讨论的代码结果。

上述 LINQ 查询对数据库执行以下查询：

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp], [t0].[Id], [t0].[Color], [t0].[DateBuilt],
       [t0].[Display], [t0].[IsDrivable], [t0].[MakeId], [t0].[PetName], [t0].[TimeStamp],
       [t0].[CarId],
       [t0].[DriverId], [t0].[Id0], [t0].[FirstName], [t0].[LastName], [t0].[TimeStamp0]
FROM [Makes] AS [m]
LEFT JOIN (
    SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
           [i].[MakeId],
           [i].[PetName], [i].[TimeStamp], [t].[CarId], [t].[DriverId], [t].[Id] AS [Id0],
           [t].[FirstName],
           [t].[LastName], [t].[TimeStamp] AS [TimeStamp0]
    FROM [dbo].[Inventory] AS [i]
    LEFT JOIN (
```



```sql
SELECT [c].[CarId], [c].[DriverId], [d].[Id], [d].[FirstName], [d].[LastName], [d].[TimeStamp]
FROM [CarDriver] AS [c]
INNER JOIN [Drivers] AS [d] ON [c].[DriverId] = [d].[Id]
) AS [t] ON [i].[Id] = [t].[CarId]
) AS [t0] ON [m].[Id] = [t0].[MakeId]
ORDER BY [m].[Id], [t0].[Id], [t0].[CarId], [t0].[DriverId], [t0].[Id0]
```

有一点可能看起来很奇怪，那就是 `ORDER BY` 子句，因为 LINQ 查询中并没有包含任何排序。当使用链式包含（通过 `Include()`/`ThenInclude()` 语句）时，LINQ 翻译引擎会根据所包含表的顺序及其主键和外键，自动添加一个 `ORDER BY` 子句。这个排序是附加在你于 LINQ 查询中指定的任何排序之上的。

请看以下更新后的示例：

```csharp
var orderedMakes = context.Makes.Include(c => c.Cars).ThenInclude(d => d.Drivers).OrderBy(d=>d.Name).ToList();
```

生成的 SQL 将首先按照 LINQ 查询中的所有排序子句进行排序，然后再附加自动生成的 `ORDER BY` 子句：

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp], [t0].[Id], [t0].[Color], [t0].[DateBuilt],
[t0].[Display], [t0].[IsDrivable], [t0].[MakeId], [t0].[PetName], [t0].[TimeStamp],
[t0].[CarId],
[t0].[DriverId], [t0].[Id0], [t0].[FirstName], [t0].[LastName], [t0].[TimeStamp0]
FROM [Makes] AS [m]
LEFT JOIN (
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable], [i].[MakeId],
[i].[PetName], [i].[TimeStamp], [t].[CarId], [t].[DriverId], [t].[Id] AS [Id0],
[t].[FirstName],
[t].[LastName], [t].[TimeStamp] AS [TimeStamp0]
FROM [dbo].[Inventory] AS [i]
LEFT JOIN (
SELECT [c].[CarId], [c].[DriverId], [d].[Id], [d].[FirstName], [d].[LastName], [d].[TimeStamp]
FROM [CarDriver] AS [c]
INNER JOIN [Drivers] AS [d] ON [c].[DriverId] = [d].[Id]
) AS [t] ON [i].[Id] = [t].[CarId]
) AS [t0] ON [m].[Id] = [t0].[MakeId]
ORDER BY [m].[Name], [m].[Id], [t0].[Id], [t0].[CarId], [t0].[DriverId], [t0].[Id0]
```

## 筛选式包含（Filtered Include）

从 EF Core 5 开始引入，可以对包含的数据进行筛选和排序。在集合导航属性上允许的操作包括 `Where()`、`OrderBy()`、`OrderByDescending()`、`ThenBy()`、`ThenByDescending()`、`Skip()` 和 `Take()`。例如，如果你想获取所有 `Make` 记录，但只获取颜色为黄色的相关 `Car` 记录，你可以在 lambda 表达式中筛选导航属性，如下所示：

```csharp
//添加此行以保持演示代码整洁
context.ChangeTracker.Clear();
var makesWithYellowCars = context.Makes
.Include(x => x.Cars.Where(x=>x.Color == "Yellow"))
.ToList();
```

执行的查询如下：

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp], [t].[Id], [t].[Color], [t].[DateBuilt],
[t].[Display], [t].[IsDrivable], [t].[MakeId], [t].[PetName], [t].[TimeStamp]
FROM [Makes] AS [m]
LEFT JOIN (
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable], [i].[MakeId],
[i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Color] = N'Yellow'
) AS [t] ON [m].[Id] = [t].[MakeId]
ORDER BY [m].[Id], [t].[Id]
```

## 使用拆分查询的预先加载（Eager Loading with Split Queries）

当 LINQ 查询包含大量 `Include` 时，可能会对性能产生负面影响。为了解决这种情况，EF Core 5 引入了拆分查询。EF Core 不会执行单个查询，而是将 LINQ 查询拆分为多个 SQL 查询，然后将所有相关数据关联起来。例如，可以通过在 LINQ 查询中添加 `AsSplitQuery()` 将之前的查询拆分为多个 SQL 查询，如下所示：

```csharp
//添加此行以保持演示代码整洁
context.ChangeTracker.Clear();
var splitMakes = context.Makes.AsSplitQuery()
.Include(x => x.Cars.Where(x=>x.Color == "Yellow")).ToList();
```

此处展示了所执行的查询：

```sql
SELECT [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [dbo].[Makes] AS [m]
ORDER BY [m].[Id]

SELECT [t].[Id], [t].[Color], [t].[DateBuilt], [t].[Display], [t].[IsDrivable],
[t].[MakeId], [t].[PetName], [t].[TimeStamp], [m].[Id]
FROM [Makes] AS [m]
INNER JOIN (
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable], [i].[MakeId],
[i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Color] = N'Yellow'
) AS [t] ON [m].[Id] = [t].[MakeId]
ORDER BY [m].[Id]
```



##### 第 22 章：探索 Entity Framework Core

```
[i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Color] = N'Yellow'
) AS [t] ON [m].[Id] = [t].[MakeId]
ORDER BY [m].[Id]
```

使用拆分查询有一个缺点：如果在执行查询之间数据发生了变化，那么返回的数据将不一致。

## 多对多查询

EF Core 对设计多对多表的新支持延续到了使用 LINQ 查询数据上。在多对多支持出现之前，查询必须经过中间表。现在，你可以编写以下 LINQ 语句来获取 `Car` 和相关的 `Driver` 记录：

```
var carsAndDrivers = context.Cars.Include(x => x.Drivers).Where(x=>x.Drivers.Any());
```

从生成的 SQL 选择语句可以看出，EF Core 负责处理中间表，以正确匹配 `Car` 和 `Driver` 记录：

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDeleted], [i].
[IsDrivable], [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp], [i].[ValidFrom],
[i].[ValidTo], [t].[InventoryId], [t].[DriverId], [t].[Id], [t].[TimeStamp], [t].[Id0], [t].
[TimeStamp0], [t].[FirstName], [t].[LastName]
FROM [dbo].[Inventory] AS [i]
LEFT JOIN (
    SELECT [i1].[InventoryId], [i1].[DriverId], [i1].[Id], [i1].[TimeStamp], [d0].[Id] AS
    [Id0], [d0].[TimeStamp] AS [TimeStamp0], [d0].[FirstName], [d0].[LastName]
    FROM [dbo].[InventoryToDrivers] AS [i1]
    INNER JOIN [dbo].[Drivers] AS [d0] ON [i1].[DriverId] = [d0].[Id]
) AS [t] ON [i].[Id] = [t].[InventoryId]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND EXISTS (
    SELECT 1
    FROM [dbo].[InventoryToDrivers] AS [i0]
    INNER JOIN [dbo].[Drivers] AS [d] ON [i0].[DriverId] = [d].[Id]
    WHERE [i].[Id] = [i0].[InventoryId])
ORDER BY [i].[Id], [t].[InventoryId], [t].[DriverId]
```

## 显式加载

显式加载是指在核心对象已加载后，再沿着导航属性加载数据。这个过程涉及执行额外的数据库调用来获取相关数据。如果你的应用程序有选择性地需要获取相关记录，而不是总是拉取它们，这会很有用。

该过程从一个已加载的实体开始，并使用派生自 `DbContext` 的 `Entry()` 方法。当查询引用导航属性（例如，获取汽车的 `Make` 信息）时，使用 `Reference()` 方法。当查询集合导航属性时，使用 `Collection()` 方法。查询会延迟执行，直到调用 `Load()`、`ToList()` 或聚合函数（例如 `Count()`、`Max()`）。

以下示例展示了如何获取 `Car` 记录的相关 `Make` 数据以及任何 `Drivers`：

```
//获取 Car 记录
var car = Context.Cars.First(x => x.Id == 1);

//获取 Make 信息
context.Entry(car).Reference(c => c.MakeNavigation).Load();

//获取 Car 相关的任何 Drivers
context.Entry(car).Collection(c => c.Drivers).Query().Load();
```

前面的语句会生成以下查询：

```
//获取 Car 记录
SELECT TOP(1) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Id] = 1

//获取 Make 信息
SELECT [m].[Id], [m].[Name], [m].[TimeStamp]
FROM [Makes] AS [m]
WHERE [m].[Id] = 5

//获取 Car 相关的任何 Drivers
SELECT [t].[Id], [t].[FirstName], [t].[LastName], [t].[TimeStamp], [i].[Id], [t].[CarId],
[t].[DriverId],
[t0].[CarId], [t0].[DriverId], [t0].[Id], [t0].[Color], [t0].[DateBuilt], [t0].[Display],
[t0].[IsDrivable], [t0].[MakeId], [t0].[PetName], [t0].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
INNER JOIN (
    SELECT [d].[Id], [d].[FirstName], [d].[LastName], [d].[TimeStamp], [c].[CarId], [c].
    [DriverId]
    FROM [CarDriver] AS [c]
    INNER JOIN [Drivers] AS [d] ON [c].[DriverId] = [d].[Id]
) AS [t] ON [i].[Id] = [t].[CarId]
LEFT JOIN (
    SELECT [c0].[CarId], [c0].[DriverId], [t1].[Id], [t1].[Color], [t1].[DateBuilt], [t1].
    [Display],
    [t1].[IsDrivable], [t1].[MakeId], [t1].[PetName], [t1].[TimeStamp]
```



```sql
FROM [CarDriver] AS [c0]

INNER JOIN (
  SELECT [i0].[Id], [i0].[Color], [i0].[DateBuilt], [i0].[Display], [i0].[IsDrivable],
         [i0].[MakeId], [i0].[PetName], [i0].[TimeStamp]
  FROM [dbo].[Inventory] AS [i0]
  WHERE [i0].[IsDrivable] = CAST(1 AS bit)
) AS [t1] ON [c0].[CarId] = [t1].[Id]

WHERE [t1].[Id] = 1
) AS [t0] ON [t].[Id] = [t0].[DriverId]

WHERE [i].[Id] = 1

ORDER BY [i].[Id], [t].[CarId], [t].[DriverId], [t].[Id], [t0].[CarId], [t0].[DriverId],
         [t0].[Id]
```

如你所见，第三个也是最后一个查询为了获取所选 `Car` 记录的 `Driver` 记录做了大量工作。这向我们揭示了两点重要事实：1）如果你能使用预先加载将所有内容写在一个查询中，通常这样做更好，这样就不必返回数据库获取相关记录；2）EF Core 并不总是生成最优的查询。我已在上一节中向你展示了如何使用预先加载。在本章后面，我将展示如何使用带或不带额外 LINQ 语句的 SQL 语句从数据库中检索数据。当 EF Core 生成次优查询时，这种方法非常有用。

## 延迟加载

延迟加载是指在使用导航属性访问尚未加载到内存中的相关记录时，按需加载记录。延迟加载是 EF 6 中的一项功能，在 EF Core 2.1 版本中重新加入。虽然启用它听起来是个好主意，但启用延迟加载可能会导致应用程序出现性能问题，因为它可能会对数据库进行不必要的往返访问。

延迟加载在智能客户端（WPF、WinForms）应用程序中可能很有用，但建议不要在 Web 或服务应用程序中使用。因此，EF Core 默认关闭延迟加载（EF 6 中默认启用）。

要使用延迟加载，需要延迟加载的导航属性必须标记为 `virtual`。这是因为导航属性会被代理包装。当应用程序中引用的导航属性尚未加载时，该代理会让 EF Core 调用数据库。

要使用带代理的延迟加载，派生的 `DbContext` 必须正确配置。首先，将 `Microsoft.EntityFrameworkCore.Proxies` 包添加到项目中。然后，必须在派生的 `DbContext` 选项中启用延迟加载代理。虽然这通常会在配置派生 `DbContext` 时在应用程序代码中设置，但我们将使用之前构建的 `ApplicationDbContextFactory` 类来启用代理。请记住，此类仅用于设计时使用，不应在应用程序代码中使用。不过，对于学习和探索来说，它完全够用。

打开 `ApplicationDbContextFactory.cs` 文件，找到 `CreateDbContext()` 方法。我们将利用 `args` 参数来指示该方法返回一个配置为使用延迟加载代理的派生 `DbContext`。将 `CreateDbContext()` 方法更新为以下内容：

```csharp
public ApplicationDbContext CreateDbContext(string[] args)
{
    var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
    var connectionString = @"server=.,5433;Database=AutoLotSamples;User Id=sa;Password=P@ssw0rd;";

    if (args != null && args.Length == 1 && args[0].Equals("lazy", StringComparison.OrdinalIgnoreCase))
    {
        optionsBuilder = optionsBuilder.UseLazyLoadingProxies();
    }

    optionsBuilder = optionsBuilder.UseSqlServer(connectionString);
    Console.WriteLine(connectionString);
    return new ApplicationDbContext(optionsBuilder.Options);
}
```

接下来，将 `Car` 类更新为以下内容：

```csharp
[Table("Inventory", Schema = "dbo")]
[Index(nameof(MakeId), Name = "IX_Inventory_MakeId")]
[EntityTypeConfiguration(typeof(CarConfiguration))]
public class Car : BaseEntity
{
    private string _color;

    [Required, StringLength(50)]
    public string Color
    {
        get => _color;
        set => _color = value;
    }

    private bool? _isDrivable;
```



```csharp
public bool IsDrivable
{
    get => _isDrivable ?? true;
    set => _isDrivable = value;
}

[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
public string Display { get; set; }

public DateTime? DateBuilt { get; set; }

[Required, StringLength(50)]
public string PetName { get; set; }

public int MakeId { get; set; }

[ForeignKey(nameof(MakeId))]
public virtual Make MakeNavigation { get; set; }

public virtual Radio RadioNavigation { get; set; }

[InverseProperty(nameof(Driver.Cars))]
public virtual IEnumerable<Driver> Drivers { get; set; } = new List<Driver>();

[InverseProperty(nameof(CarDriver.CarNavigation))]
public virtual IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();
```

现在，这些属性被标记为 `virtual`，因此可以用于延迟加载。将以下方法添加到你的 `Program.cs` 文件中（注意，我们尚未使用 `CreateDbContext()` 方法的 `args` 参数），并在顶层语句中调用该方法：

```csharp
static void LazyLoadCar()
{
    //工厂方法不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var query = context.Cars.AsQueryable();
    var cars = query.ToList();
    var make = cars[0].MakeNavigation;
    Console.WriteLine(make.Name);
}
```

运行此示例时，尝试访问 `Make` 实例的 `Name` 属性会收到空引用异常。这是因为 `Make` 记录尚未加载，并且我们未使用派生 `DbContext()` 的启用代理版本。更新该方法，向 `CreateDbContext()` 传入 `"lazy"` 参数，以启用延迟加载代理支持：

```csharp
var context = new ApplicationDbContextFactory().CreateDbContext(new string[] {"lazy"});
```

再次运行代码时，你可能会惊讶地收到一个 `InvalidOperationException`。使用延迟代理时，模型中的*所有*导航属性都必须标记为 `virtual`，即使它们不直接参与执行的代码块。到目前为止，我们只更新了 `Car` 实体。将其他模型更新为以下内容（更新部分以粗体显示）：

```csharp
//CarDriver
[Table("InventoryToDrivers", Schema = "dbo")]
public class CarDriver : BaseEntity
{
    public int DriverId {get;set;}
    [ForeignKey(nameof(DriverId))]
    public virtual Driver DriverNavigation {get;set;}
    [Column("InventoryId")]
    public int CarId {get;set;}
    [ForeignKey(nameof(CarId))]
    public virtual Car CarNavigation {get;set;}
}

//Driver.cs
[Table("Drivers", Schema = "dbo")]
[EntityTypeConfiguration(typeof(DriverConfiguration))]
public class Driver : BaseEntity
{
    public Person PersonInfo { get; set; } = new Person();
    [InverseProperty(nameof(Car.Drivers))]
    public virtual IEnumerable<Car> Cars { get; set; } = new List<Car>();
    [InverseProperty(nameof(CarDriver.DriverNavigation))]
    public virtual IEnumerable<CarDriver> CarDrivers { get; set; } = new List<CarDriver>();
}

//Make.cs
[Table("Makes", Schema = "dbo")]
public class Make : BaseEntity
{
    ...
    [InverseProperty(nameof(Car.MakeNavigation))]
    public virtual IEnumerable<Car> Cars { get; set; } = new List<Car>();
}

//Radio.cs
[Table("Radios", Schema = "dbo")]
[EntityTypeConfiguration(typeof(RadioConfiguration))]
public class Radio : BaseEntity
{
    ...
    [ForeignKey(nameof(CarId))]
    public virtual Car CarNavigation { get; set; }
}
```

> **注意：** 尽管拥有的 `Person` 类表示一种关系，但它不是导航属性，并且属于拥有类型的属性无需标记为 `virtual`。

现在，再次运行程序时，汽车的 `Make` 信息将打印到控制台。在探查器中查看 SQL Server 活动时，可以清晰地看到执行了两个查询：

```sql
--获取初始的 Inventory/Car 记录
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
       [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]

--获取第一条 Inventory/Car 记录的 Make 记录
--为便于阅读，已移除参数
```



