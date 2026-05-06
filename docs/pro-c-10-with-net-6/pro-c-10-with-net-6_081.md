# 可用的选项包括选择特定的架构和表、创建的上下文类名称和命名空间、生成的实体类的输出目录和命名空间，以及更多其他选项。标准选项同样可用。扩展选项列于表 21-19, w，后续将进行讨论。

## 第 21 章 ■ Entity Framework Core 简介

### **表 21-19.** DbContext 脚手架选项

| **选项（缩写 \|\| 全称）** | **含义说明** |
| --- | --- |
| `-d` \|\| `--data-annotations` | 使用特性来配置模型（在可能的情况下）。如果省略，则仅使用 Fluent API。 |
| `-c` \|\| `--context <名称>` | 要创建的派生 `DbContext` 的名称。 |
| `--context-dir <路径>` | 放置派生 `DbContext` 的目录，相对于项目目录。默认为数据库名称。 |
| `-f` \|\| `--force` | 替换目标目录中的任何现有文件。 |
| `-o` \|\| `--output-dir <路径>` | 放置生成的实体类的目录。相对于项目目录。 |
| `--schema <架构名称>...` | 要为其生成实体类型的表的架构。 |
| `-t` \|\| `--table <表名称>...` | 要为其生成实体类型的表。 |
| `--use-database-names` | 直接使用数据库中的表和列名称。 |
| `-n` \|\| `--namespaces <命名空间>` | 生成的实体类的命名空间。默认与目录匹配。 |
| `--context-namespace <命名空间>` | 生成的派生 `DbContext` 类的命名空间。默认与目录匹配。 |
| `--no-onconfiguring` | 不生成 `OnConfiguring` 方法。 |
| `--no-pluralize` | 不使用复数化器。 |

脚手架命令在 EF Core 6.0 中变得更加强大。如您所见，有大量选项可供选择。如果选择了数据注释（`-d`）选项，EF Core 将尽可能使用数据注释，并通过 Fluent API 补充差异。如果未选择该选项，则整个配置（与约定不同的部分）将在 Fluent API 中编码。您可以指定生成的实体和派生 `DbContext` 文件的命名空间、架构和位置。如果您不想为整个数据库搭建脚手架，可以选择特定的架构和表。`--no-onconfiguring` 选项会从脚手架类中移除 `OnConfiguring()` 方法，而 `--no-pluralize` 选项会关闭复数化器，后者在创建迁移时将单数实体（`Car`）转换为复数表（`Cars`），并在搭建脚手架时将复数表转换为单数实体。

EF Core 6 的新功能是，SQL 表和列上的数据库注释也会被搭建到实体类及其属性中。

## DbContext 优化命令

优化命令会优化派生的 `DbContext`，执行许多通常在首次使用派生 `DbContext` 时才会发生的步骤。可用的选项包括指定放置编译结果的目录以及要使用的命名空间。标准选项同样可用。扩展选项列于表 21-20，后续将进行讨论。

### **表 21-20.** DbContext 优化选项

| **选项（缩写 \|\| 全称）** | **含义说明** |
| --- | --- |
| `-o` \|\| `--output-dir` | 放置文件的目录。路径相对于项目目录。 |
| `-n` \|\| `--namespace <命名空间>` | 要使用的命名空间。默认与目录匹配。 |

当派生的 `DbContext` 被编译时，结果包括模型中每个实体的一个类、编译后的派生 `DbContext` 以及编译后的派生 `DbContext` `ModelBuilder`。例如，您可以使用以下命令编译 `AutoLot.Samples.ApplicationDbContext`：

```
dotnet ef dbcontext optimize --output-dir CompiledModels
```

编译后的文件被放置在一个名为 `CompiledModels` 的目录中。文件列表如下：

```
ApplicationDbContextModel.cs
ApplicationDbContextModelBuilder.cs
CarDriverEntityType.cs
CarEntityType.cs
CarMakeViewModelEntityType.cs
DriverEntityType.cs
MakeEntityType.cs
PersonEntityType.cs
RadioEntityType.cs
```



##### 排版后的内容

要使用编译后的模型，请在 `DbContextOptions` 中调用 `UseModel()` 方法，如下所示：

```
var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
var connectionString = @"server=.,5433;Database=AutoLotSamples;User Id=sa;Password=P@ssw0rd;Encrypt=False;";
optionsBuilder.UseSqlServer(connectionString).UseModel(ApplicationDbContextModel.Instance);
var context = new ApplicationDbContext(optionsBuilder.Options);
```

编译派生的 `DbContext` 可以在某些情况下显著提升性能，但存在一些限制：

- 不支持全局查询过滤器。
- 不支持延迟加载代理。
- 不支持更改跟踪代理。
- 模型发生任何更改时都必须重新编译。

如果这些限制对你的情况不构成问题，那么利用 `DbContext` 优化可以显著提升应用程序的性能。

#### 总结

本章开启了 Entity Framework Core 的探索之旅。本章研究了 EF Core 的基础知识、查询执行方式以及更改跟踪。你学习了如何使用约定、数据注解和 Fluent API 来塑造模型。最后一部分介绍了 EF Core 命令行界面和全局工具的强大功能。

##### 第 22 章：探索 Entity Framework Core

上一章介绍了 EF Core 的组成部分。本章将深入探讨 EF Core 的功能，从创建、读取、更新和删除（CRUD）操作开始。在介绍完 CRUD 操作后，将探索 EF Core 的特定功能，包括全局查询过滤器、将 SQL 查询与 LINQ 混合使用、投影等。

> **注意** 本章的代码延续了上一章的内容，因此如果你一直在跟着文本编码，可以继续使用第 21 章的代码。如果你从本章开始并希望跟着文本编码，请从仓库中获取上一章的代码。

首先，清空 `Program.cs` 文件并添加以下 `Console.WriteLine()`：

```
Console.WriteLine("***** 更多 Entity Framework Core 的乐趣 *****");
```

## 创建记录

通过在代码中创建记录、将其添加到对应的 `DbSet<T>` 中，并在上下文中调用 `SaveChanges()`/`SaveChangesAsync()`，即可将记录添加到数据库。当执行 `SaveChanges()` 时，`ChangeTracker` 会报告所有已添加的实体，EF Core（以及数据库提供程序）会创建相应的 SQL 语句来插入记录。在本章前面将示例记录添加到数据库时，你已经看到了相关示例。

回顾第 21 章的内容，除非使用了显式事务，否则 `SaveChanges()` 会在隐式事务中执行。如果保存成功，则会查询服务器生成的值以设置实体上的值。本章后面将深入介绍服务器生成值的处理方式。

本节中显示的所有 SQL 语句均使用 SQL Server Profiler 收集。

> **注意** 也可以使用派生的 `DbContext` 添加记录。这些示例都将使用 `DbSet<T>` 集合属性来添加记录。`DbSet<T>` 和 `DbContext` 都有 `Add()`/`AddRange()` 的异步版本。这里仅显示同步版本。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_22`](https://doi.org/10.1007/978-1-4842-7869-7_22)

## 实体状态

当实体通过代码创建但尚未添加到 `DbSet<T>` 时，`EntityState` 为 `Detached`。一旦新实体被添加到 `DbSet<T>`，`EntityState` 将设置为 `Added`。在 `SaveChanges()` 成功执行后，`EntityState` 将设置为 `Unchanged`。

以下代码显示了一个新创建的 `Make` 记录及其 `EntityState`：

```
static void AddRecords()
{
    //工厂不应该这样使用，但这只是演示代码 :-)
}
```



```csharp
var context = new ApplicationDbContextFactory().CreateDbContext(null);

var newMake = new Make
{
    Name = "BMW"
};

Console.WriteLine($"State of the {newMake.Name} is {context.Entry(newMake).State}");
```

在顶层语句中调用 `AddRecords()` 方法后，您应该会看到以下输出：

```
***** More Fun with Entity Framework Core *****
State of the BMW is Detached
```

## 使用 `Add` 添加单条记录

要向数据库添加新的 `Make` 记录，请创建一个新的实体实例，并调用相应 `DbSet<T>` 的 `Add()` 方法。为了触发数据的持久化，还必须调用派生 `DbContext` 类的 `SaveChanges()` 方法。以下代码将新的 `Make` 记录添加到数据库中：

```csharp
static void AddRecords()
{
    ...
    context.Makes.Add(newMake);
    Console.WriteLine($"State of the {newMake.Name} is {context.Entry(newMake).State}");
    context.SaveChanges();
    Console.WriteLine($"State of the {newMake.Name} is {context.Entry(newMake).State}");
}
```

再次运行程序，您将在控制台窗口中看到以下输出。在实体被添加到更改跟踪器（使用 `Add()` 方法）后，其状态变更为 `Added`。关于保存更改的消息来自 `SavingChanges` 事件处理程序，而“Saved 1 entities”消息则来自 `SavedChanges` 事件处理程序。在上下文上调用 `SaveChanges()` 后，实体的状态变更为 `Unchanged`：

```
***** More Fun with Entity Framework Core *****
State of the BMW is Detached
State of the BMW is Added
Saving changes for server=.,5433;Database=AutoLotSamples;User Id=sa;Password=P@ssw0rd;
Saved 1 entities
State of the BMW is Unchanged
```

此处显示了用于插入操作的已执行 SQL 语句。查询的格式是由于 EF Core 使用的批处理过程，旨在提高数据库操作的性能。批处理将在本章后面介绍。所有传入 SQL 语句的值都已参数化，以帮助降低脚本攻击的威胁。另请注意，新添加的实体被查询以获取数据库生成的属性。EF Core 对服务器管理值的处理也将在本章后面介绍。

```sql
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [Makes] ([Name]) VALUES (@p0);
SELECT [Id], [TimeStamp]
FROM [Makes]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',N'@p0 nvarchar(50)',@p0=N'BMW'
```

## 使用 `Attach` 添加单条记录

当实体的主键映射到 SQL Server 中的标识列时，如果主键属性的值为零，EF Core 会在将该实体实例添加到 `ChangeTracker` 时将其视为 `Added`。以下代码使用 `Attach()` 方法（而非 `Add()` 方法）添加新的 `Car` 记录。请注意，仍然必须调用 `SaveChanges()` 才能持久化数据。

```csharp
static void AddRecords()
{
    ...
    var newCar = new Car()
    {
        Color = "Blue",
        DateBuilt = new DateTime(2016, 12, 01),
        IsDrivable = true,
        PetName = "Bluesmobile",
        MakeId = newMake.Id
    };
    Console.WriteLine($"State of the {newCar.PetName} is {context.Entry(newCar).State}");
    context.Cars.Attach(newCar);
    Console.WriteLine($"State of the {newCar.PetName} is {context.Entry(newCar).State}");
    context.SaveChanges();
    Console.WriteLine($"State of the {newCar.PetName} is {context.Entry(newCar).State}");
}
```

再次运行程序，您将看到与 `Make` 实体相同的状态变化过程：

```
***** More Fun with Entity Framework Core *****
...
State of the Bluesmobile is Detached
State of the Bluesmobile is Added
Saving changes for server=.,5433;Database=AutoLotSamples;User Id=sa;Password=P@ssw0rd;
Saved 1 entities
State of the Bluesmobile is Unchanged
```

此处显示了用于插入操作的已执行 SQL 语句：

```sql
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [dbo].[Inventory] ([Color], [DateBuilt], [IsDrivable], [MakeId], [PetName])
VALUES (@p0, @p1, @p2, @p3, @p4);
SELECT [Id], [Display], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
```



',N'@p0 nvarchar(50),@p1 datetime2(7),@p2 bit,@p3 int,@p4 nvarchar(50)',@p0=N'Blue',
@p1='2016-12-01 00:00:00',@p2=1,@p3=1,@p4=N'Bluesmobile'

## 一次添加多条记录

若要在单个事务中插入多条记录，请使用 `DbSet<T>` 属性的 `AddRange()` 方法，如下例所示：

```csharp
static void AddRecords()
{
    ...
    var cars = new List<Car>
    {
        new() { Color = "Yellow", MakeId = newMake.Id, PetName = "Herbie" },
        new() { Color = "White", MakeId = newMake.Id, PetName = "Mach 5" },
        new() { Color = "Pink", MakeId = newMake.Id, PetName = "Avon" },
        new() { Color = "Blue", MakeId = newMake.Id, PetName = "Blueberry" },
    };
    context.Cars.AddRange(cars);
    context.SaveChanges();
}
```

尽管添加了四条记录，但 EF Core 仅为这些插入操作生成了一条 SQL 语句。插入操作的 SQL 语句如下所示：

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
@p0=N'Yellow',@p1=1,@p2=N'Herbie',@p3=N'White',@p4=1,@p5=N'Mach 5',@p6=N'Pink',@p7=1,
@p8=N'Avon',@p9=N'Blue',@p10=1,@p11=N'Blueberry'
```

## 添加记录时关于标识列的注意事项

当实体具有一个被定义为主键的数值属性时，该属性（默认情况下）会映射到 SQL Server 中的标识列。EF Core 会将主键属性值为默认值（零）的任何实体视为新实体，而将具有非默认值的任何实体视为数据库中已存在的实体。如果你创建一个新实体并将主键属性设置为非零值，然后尝试将其添加到数据库，EF Core 将无法添加该记录，因为标识插入未启用。

对于 SQL Server，可以通过在显式事务中发出 `SET IDENTITY_INSERT` 命令来启用标识插入。此命令需要数据库架构和表名，而不是 C# 命名空间和实体名称。要获取实体的数据库信息，请使用派生 `DbContext` 的 `Model` 属性的 `FindEntityType()` 方法。获得 `EntityType` 后，使用 `GetSchema()` 和 `GetTableName()` 方法：

```csharp
static void AddRecords()
{
    ...
    IEntityType metadata = context.Model.FindEntityType(typeof(Car).FullName);
    var schema = metadata.GetSchema();
    var tableName = metadata.GetTableName();
}
```

回顾上一章，当使用 `ExecutionStrategy` 时，显式事务必须在该策略的范围内执行。作为参考，以下是上一章中的示例：

```csharp
var strategy = context.Database.CreateExecutionStrategy();
strategy.Execute(() =>
{
    using var trans = context.Database.BeginTransaction();
    try
    {
        //actionToExecute();
        trans.Commit();
        Console.WriteLine($"Insert succeeded");
    }
    catch (Exception ex)
    {
        trans.Rollback();
        Console.WriteLine($"Insert failed: {ex.Message}");
    }
});
```

当使用标识插入添加记录时，前面代码块中的 `actionToExecute()` 占位符将被替换为用于打开标识插入、添加记录然后保存更改的代码。如果所有这些都成功，则提交事务。如果任何部分失败，则回滚事务。在 `finally` 块中，标识插入被重新关闭。

EF Core 提供了两种直接针对数据库执行命令的方法。



`ExecuteSqlRaw()` 方法会严格按照字符串原样执行，而 `ExecuteSqlInterpolated()` 则使用 C# 字符串内插来创建参数化查询。在此示例中，请使用 `ExecuteSqlRaw()` 版本。

以下是更新后的代码，新增行以粗体显示：

```
var strategy = context.Database.CreateExecutionStrategy();

strategy.Execute(() =>
{
    using var trans = context.Database.BeginTransaction();
    try
    {
        context.Database.ExecuteSqlRaw(
            $"SET IDENTITY_INSERT {schema}.{tableName} ON");
        var anotherNewCar = new Car()
        {
            Id = 27,
            Color = "Blue",
            DateBuilt = new DateTime(2016, 12, 01),
            IsDrivable = true,
            PetName = "Bluesmobile",
            MakeId = newMake.Id
        };
        context.Cars.Add(anotherNewCar);
        context.SaveChanges();
        trans.Commit();
        Console.WriteLine($"Insert succeeded");
    }
    catch (Exception ex)
    {
        trans.Rollback();
        Console.WriteLine($"Insert failed: {ex.Message}");
    }
    finally
    {
        context.Database.ExecuteSqlRaw(
            $"SET IDENTITY_INSERT {schema}.{tableName} OFF");
    }
});
```

##### 第 22 章：探索 Entity Framework Core

**注意：** 当使用已知值时（如此示例所示），使用 `ExecuteSqlRaw()` 方法是安全的。但是，如果你正在收集用户输入，则应使用 `ExecuteSqlInterpolated()` 版本以获得额外保护。

之前的代码对数据库执行了以下命令：

```
SET IDENTITY_INSERT dbo.Inventory ON
SAVE TRANSACTION [__EFSavePoint];
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [dbo].[Inventory] ([Id], [Color], [DateBuilt], [IsDrivable], [MakeId],
[PetName])
VALUES (@p0, @p1, @p2, @p3, @p4, @p5);
SELECT [Display], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = @p0;
',N'@p0 int,@p1 nvarchar(50),@p2 datetime2(7),@p3 bit,@p4 int,@p5 nvarchar(50)',@p0=27,
@p1=N'Blue',@p2='2016-12-01 00:00:00',@p3=1,@p4=1,@p5=N'Bluesmobile'
SET IDENTITY_INSERT dbo.Inventory OFF
```

## 添加对象图

在向数据库添加实体时，可以在同一次调用中添加子记录，而无需专门将它们添加到它们自己的 `DbSet<T>` 中。这是通过将它们添加到父记录的集合导航属性来实现的。例如，创建一个新的 `Make` 实体，并将一个子 `Car` 记录添加到 `Make` 的 `Cars` 属性中。当 `Make` 实体被添加到 `DbSet<Make>` 属性时，EF Core 会自动开始跟踪子 `Car` 记录，而无需显式地将其添加到 `DbSet<Car>` 属性中。执行 `SaveChanges()` 会同时保存 `Make` 和 `Car`。以下测试演示了这一点：

```
static void AddRecords()
{
    ...
    var anotherMake = new Make {Name = "Honda"};
    var car = new Car { Color = "Yellow", PetName = "Herbie" };
    //将 Cars 属性从 IEnumerable<Car> 转换为 List<Car>
    ((List<Car>) anotherMake.Cars).Add(car);
    context.Makes.Add(make);
    context.SaveChanges();
}
```

执行的 SQL 语句如下所示：

```
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [Makes] ([Name])
VALUES (@p0);
SELECT [Id], [TimeStamp]
FROM [Makes]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',N'@p0 nvarchar(50)',@p0=N'Honda'

exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [dbo].[Inventory] ([Color], [MakeId], [PetName])
VALUES (@p1, @p2, @p3);
SELECT [Id], [DateBuilt], [Display], [IsDrivable], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',N'@p1 nvarchar(50),@p2 int,@p3 nvarchar(50)',@p1=N'Yellow',@p2=2,@p3=N'Herbie'
```

请注意 EF Core 如何检索新 `Make` 记录的 `Id`，并自动将其包含在 `Car` 记录的插入语句中。

## 添加多对多记录

借助 EF Core 对多对多表的新支持，可以直接从一个实体向另一个实体添加记录，而无需通过中间表。现在，你可以编写以下代码，直接将 `Driver` 记录添加到 `Car` 记录：

```
//M2M
var drivers = new List<Driver>
{
    new() { PersonInfo = new Person { FirstName = "Fred", LastName = "Flinstone" } },
```



```csharp
new() { PersonInfo = new Person { FirstName = "Wilma", LastName = "Flinstone" } }, new() { PersonInfo = new Person { FirstName = "BamBam", LastName = "Flinstone" } }, new() { PersonInfo = new Person { FirstName = "Barney", LastName = "Rubble" } },

new() { PersonInfo = new Person { FirstName = "Betty", LastName = "Rubble" } },

new() { PersonInfo = new Person { FirstName = "Pebbles", LastName = "Rubble" } },

};

var carsForM2M = context.Cars.Take(2).ToList();

//将 IEnumerable 转换为 List 以访问 Add 方法

//范围支持适用于 LINQ to Objects，但无法转换为 SQL 调用

((List<Driver>)carsForM2M[0].Drivers).AddRange(drivers.Take(..3));

((List<Driver>)carsForM2M[1].Drivers).AddRange(drivers.Take(3..));

context.SaveChanges();
```

当执行 `SaveChanges()` 方法时，会执行两条插入语句。第一条将六个 `Driver` 记录插入到 `Drivers` 表中，然后第二条将六个记录插入到 `InventoryDriver` 表（中间表）中。以下是中间表的插入语句：

```sql
exec sp_executesql N'SET NOCOUNT ON;
DECLARE @inserted0 TABLE ([InventoryId] int, [DriverId] int, [_Position] [int]);
MERGE [dbo].[InventoryToDrivers] USING (
VALUES (@p12, @p13, 0),
(@p14, @p15, 1),
(@p16, @p17, 2),
(@p18, @p19, 3),
(@p20, @p21, 4),
(@p22, @p23, 5)) AS i ([InventoryId], [DriverId], _Position) ON 1=0
WHEN NOT MATCHED THEN
INSERT ([InventoryId], [DriverId])
VALUES (i.[InventoryId], i.[DriverId])
OUTPUT INSERTED.[InventoryId], INSERTED.[DriverId], i._Position
INTO @inserted0;
SELECT [t].[Id], [t].[TimeStamp] FROM [dbo].[InventoryToDrivers] t
INNER JOIN @inserted0 i ON ([t].[InventoryId] = [i].[InventoryId]) AND ([t].[DriverId] =
[i].[DriverId])
ORDER BY [i].[_Position];
',N'@p12 int,@p13 int,@p14 int,@p15 int,@p16 int,@p17 int,@p18 int,@p19 int,@p20 int,@p21
int,@p22 int,@p23 int',@p12=1,@p13=1,@p14=1,@p15=2,@p16=1,@p17=3,@p18=2,@p19=4,@p20=2,
@p21=5,@p22=2,@p23=6
```

与过去使用多对多关系的 EF Core 版本相比，这提供了更好的体验，因为以前你必须自己管理中间表。

## 添加示例记录

最后一步是为下一节中的查询示例添加一系列 `Make` 和 `Car` 记录。该方法创建多个 `Make` 和 `Car` 实体，并将它们添加到数据库中。

首先创建 `Make` 实体，将它们添加到派生类 `ApplicationDbContext` 的 `Makes` `DbSet<Make>` 属性中，然后调用 `SaveChanges()` 方法。对 `Car` 记录重复此过程，使用 `Cars` `DbSet<Car>` 属性：

```csharp
static void LoadMakeAndCarData()
{
    //工厂本不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    List<Make> makes = new()
    {
        new() { Name = "VW" },
        new() { Name = "Ford" },
        new() { Name = "Saab" },
        new() { Name = "Yugo" },
        new() { Name = "BMW" },
        new() { Name = "Pinto" },
    };
    context.Makes.AddRange(makes);
    context.SaveChanges();

    List<Car> inventory = new()
    {
        new() { MakeId = 1, Color = "Black", PetName = "Zippy" },
        new() { MakeId = 2, Color = "Rust", PetName = "Rusty" },
        new() { MakeId = 3, Color = "Black", PetName = "Mel" },
        new() { MakeId = 4, Color = "Yellow", PetName = "Clunker" },
        new() { MakeId = 5, Color = "Black", PetName = "Bimmer" },
        new() { MakeId = 5, Color = "Green", PetName = "Hank" },
        new() { MakeId = 5, Color = "Pink", PetName = "Pinky" },
        new() { MakeId = 6, Color = "Black", PetName = "Pete" },
        new() { MakeId = 4, Color = "Brown", PetName = "Brownie" },
        new() { MakeId = 1, Color = "Rust", PetName = "Lemon", IsDrivable = false },
    };
    context.Cars.AddRange(inventory);
    context.SaveChanges();
}
```

## 清除示例数据

在本章后面，将深入介绍删除记录。现在，我们将创建一个清除示例数据的方法，以便在多次运行示例时，之前的执行不会干扰示例。

创建一个名为 `ClearSampleData()` 的新方法。该方法使用 `FindEntityType()` 方法



##### 排版后的内容

`ApplicationDbContext`的`Model`属性用于获取表名和模式名，然后删除记录。删除记录后，代码使用`DBCC CHECKIDENT`命令重置每个表的标识列。

```
static void ClearSampleData()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var entities = new[]
    {
        typeof(Driver).FullName,
        typeof(Car).FullName,
        typeof(Make).FullName,
    };
    foreach (var entityName in entities)
    {
        var entity = context.Model.FindEntityType(entityName);
        var tableName = entity.GetTableName();
        var schemaName = entity.GetSchema();
        context.Database.ExecuteSqlRaw($"DELETE FROM {schemaName}.{tableName}");
        context.Database.ExecuteSqlRaw($"DBCC CHECKIDENT (\"{schemaName}.{tableName}\",
RESEED, 0);");
    }
}
```

在顶层语句的开头添加对此方法的调用，以便每次执行程序时重置数据库。同时在`AddRecords()`方法之后添加调用，以清理添加单个记录的示例：

```
Console.WriteLine("***** More Fun with Entity Framework Core *****");
ClearSampleData();
AddRecords();
ClearSampleData();
LoadMakeAndCarData();
```

## 查询数据

使用 EF Core 查询数据通常通过 LINQ 查询完成。提醒一下，当使用 LINQ 查询数据库获取实体列表时，查询不会执行，直到对查询进行迭代、转换为`List<T>`（或数组）或绑定到列表控件（如数据网格）。对于单记录查询，当使用单记录调用（`First()`、`Single()`等）时，语句会立即执行。

> **注意**：本书并非完整的 LINQ 参考，仅展示几个示例。有关更多 LINQ 查询示例，微软已在[`code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b`](https://code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b)发布了 101 个 LINQ 示例。

EF Core 5 新增功能：在大多数 LINQ 查询中，可以调用`ToQueryString()`方法来检查针对数据库执行的查询。主要例外是任何立即执行的查询，例如`First()`/`FirstOrDefault()`。对于拆分查询，`ToQueryString()`方法仅返回将执行的第一个查询。

### 获取所有记录

要获取表的所有记录，直接使用`DbSet<T>`属性，无需任何 LINQ 语句。如需立即执行，请将`ToList()`添加到`DbSet<T>`属性。将以下方法添加到`Program.cs`文件中：

```
static void QueryData()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    //Return all of the cars
    IQueryable<Car> cars = context.Cars;
    foreach (Car c in cars)
    {
        Console.WriteLine($"{c.PetName} is {c.Color}");
    }
    //Clean up the context
    context.ChangeTracker.Clear();
    List<Car> cars2 = context.Cars.ToList();
    foreach (Car c in cars2)
    {
        Console.WriteLine($"{c.PetName} is {c.Color}");
    }
}
```

注意：使用`DbSet<Car>`时返回的类型是`IQueryable<Car>`，而使用`ToList()`方法时返回类型是`List<Car>`。

### 筛选记录

`Where()`方法用于从`DbSet<T>`中筛选记录。多个`Where()`方法可以流畅地链式调用以动态构建查询。链式调用的`Where()`方法在生成的查询中始终组合为`AND`子句。在以下示例中，`cars2`和`cars3`生成的查询是相同的。要创建`OR`语句，必须使用同一个`Where()`子句。

```
static void FilterData()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    //Return all yellow cars
    IQueryable<Car> cars = context.Cars.Where(c=>c.Color == "Yellow");
    Console.WriteLine("Yellow cars");
    foreach (Car c in cars)
    {
        Console.WriteLine($"{c.PetName} is {c.Color}");
    }
    context.ChangeTracker.Clear();
}
```



```csharp
//返回所有昵称为 Clunker 的黄色汽车
IQueryable<Car> cars2 = context.Cars.Where(c => c.Color == "Yellow" && c.PetName == "Clunker");
Console.WriteLine("黄色汽车和 Clunker");
foreach (Car c in cars2)
{
    Console.WriteLine($"{c.PetName} 是 {c.Color}");
}
context.ChangeTracker.Clear();

//返回所有昵称为 Clunker 的黄色汽车
IQueryable<Car> cars3 = context.Cars.Where(c => c.Color == "Yellow").Where(c => c.PetName == "Clunker");
Console.WriteLine("黄色汽车和 Clunker");
foreach (Car c in cars3)
{
    Console.WriteLine($"{c.PetName} 是 {c.Color}");
}
context.ChangeTracker.Clear();

//返回所有黄色汽车或昵称为 Clunker 的汽车
IQueryable<Car> cars4 = context.Cars.Where(c => c.Color == "Yellow" || c.PetName == "Clunker");
Console.WriteLine("黄色汽车或 Clunker");
foreach (Car c in cars4)
{
    Console.WriteLine($"{c.PetName} 是 {c.Color}");
}
context.ChangeTracker.Clear();
```

请注意，使用 `Where` 子句时，返回的类型也是 `IQueryable<Car>`。

## 探索 Entity Framework Core

EF Core 6 的一项改进是处理将 `string.IsNullOrWhiteSpace()` 转换为 SQL 的方式。查看添加到 `FilterData()` 方法末尾的代码：

```csharp
static void FilterData()
{
    ...
    IQueryable<Car> cars5 = context.Cars.Where(c => !string.IsNullOrWhiteSpace(c.Color));
    Console.WriteLine("有颜色的汽车");
    foreach (Car c in cars5)
    {
        Console.WriteLine($"{c.PetName} 是 {c.Color}");
    }
    context.ChangeTracker.Clear();
}
```

在 EF Core 6 之前，生成的查询是 `LTRIM`/`RTRIM` 命令的混合体。随着 EF Core 6 的改进，执行的查询更加简洁：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Color] <> N''
```

## 排序记录

`OrderBy()` 和 `OrderByDescending()` 方法分别按升序或降序设置查询的排序。如果需要后续排序，请使用 `ThenBy()` 和/或 `ThenByDescending()` 方法。

```csharp
static void SortData()
{
    //工厂本不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);

    //返回所有按颜色排序的汽车
    IOrderedQueryable<Car> cars = context.Cars.OrderBy(c => c.Color);
    Console.WriteLine("按颜色排序的汽车");
    foreach (Car c in cars)
    {
        Console.WriteLine($"{c.PetName} 是 {c.Color}");
    }
    context.ChangeTracker.Clear();

    //返回所有先按颜色再按昵称排序的汽车
    IOrderedQueryable<Car> cars1 = context.Cars.OrderBy(c => c.Color).ThenBy(c => c.PetName);
    Console.WriteLine("先按颜色再按昵称排序的汽车");
    foreach (Car c in cars1)
    {
        Console.WriteLine($"{c.PetName} 是 {c.Color}");
    }
    context.ChangeTracker.Clear();

    //返回所有按颜色降序排序的汽车
    IOrderedQueryable<Car> cars2 = context.Cars.OrderByDescending(c => c.Color);
    Console.WriteLine("按颜色降序排序的汽车");
    foreach (Car c in cars2)
    {
        Console.WriteLine($"{c.PetName} 是 {c.Color}");
    }
    context.ChangeTracker.Clear();
}
```

请注意，使用 `OrderBy()`/`OrderByDescending()` 的 LINQ 查询返回的数据类型是 `IOrderedQueryable<Car>`。

升序和降序排序可以混合使用，如下所示：

```csharp
static void SortData()
{
    ...
    //返回所有先按颜色再按昵称降序排序的汽车
    IOrderedQueryable<Car> cars3 = context.Cars.OrderBy(c => c.Color).ThenByDescending(c => c.PetName);
    Console.WriteLine("先按颜色再按昵称降序排序的汽车");
    foreach (Car c in cars3)
    {
        Console.WriteLine($"{c.PetName} 是 {c.Color}");
    }
    context.ChangeTracker.Clear();
}
```

## 反向排序记录

`Reverse()` 方法会反转整个排序顺序，如下所示：

```csharp
static void SortData()
{
    ...
    //返回所有先按颜色再按昵称反向排序的汽车
    IQueryable<Car> cars1 = context.Cars.OrderBy(c => c.Color).ThenBy(c => c.PetName).Reverse();
    Console.WriteLine("先按颜色再按昵称反向排序的汽车");
    foreach (Car c in cars1)
    {
        Console.WriteLine($"{c.PetName} 是 {c.Color}");
    }
    context.ChangeTracker.Clear();
}
```



`Console.WriteLine($"{c.PetName} is {c.Color}");`

`context.ChangeTracker.Clear();`

请注意，使用 `Reverse()` 子句的 LINQ 查询返回的数据类型是 `IQueryable<Car>`，而不是 `IOrderedQueryable<Car>`。

上述 LINQ 查询会被翻译成以下 SQL：

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
ORDER BY [i].[Color] DESC, [i].[PetName] DESC
```

## 分页

EF Core 通过 `Skip()` 和 `Take()` 方法提供分页功能。`Skip()` 用于跳过指定数量的记录，而 `Take()` 用于检索指定数量的记录。

在 SQL Server 中使用 `Skip()` 方法会执行一个包含 `OFFSET` 命令的查询。`OFFSET` 命令是 SQL Server 中用于跳过通常由查询返回的记录的方式。

将以下方法添加到 `Program.cs` 文件中：

```csharp
static void Paging()
{
    //工厂本不应这样使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    Console.WriteLine("分页");
    //跳过前两条记录
    var cars = context.Cars.Skip(2).ToList();
}
```

> **注意** SQL Server 的 `OFFSET` 命令在跳过的记录越多时，性能会下降。大多数应用程序可能不会使用 EF Core（或任何 ORM）处理海量数据，但请务必对任何使用 `Skip()` 的调用进行性能测试。如果存在性能问题，最好降级使用 `FromSqlRaw()`/`FromSqlInterpolated()` 来优化查询。

示例代码跳过了前两条记录并返回了其余记录。为便于阅读，此处展示了稍作编辑的查询语句：

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
ORDER BY (SELECT 1)
OFFSET 2 ROWS
```

请注意，生成的查询添加了一个 `ORDER BY` 子句，即使 LINQ 语句中没有任何排序。这是因为 SQL Server 的 `OFFSET` 命令不能在没有 `ORDER BY` 子句的情况下使用。

`Take()` 方法会生成一个使用 `TOP` 命令的 SQL Server 查询。以下对 `Paging()` 方法的补充使用了 `ChangeTracker` 上的 `Clear()` 方法来重置 `ApplicationDbContext`，然后使用 `Take()` 方法返回两条记录。

```csharp
static void Paging()
{
    ...
    context.ChangeTracker.Clear();
    //获取前两条记录
    cars = context.Cars.Take(2).ToList();
}
```

执行的查询如下所示：

```
SELECT TOP(2) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
```

> **注意** 回顾第 [13](https://doi.org/10.1007/978-1-4842-7869-7_13) 章，在 .NET 6/C# 10 中，`Take()` 方法可以接受一个范围。但 EF Core 不支持此功能。

结合使用 `Skip()` 和 `Take()` 方法可以实现数据分页。例如，如果页面大小为二（由于我们的数据库较小），并且需要获取第二页，请执行以下 LINQ 查询：

```csharp
static void Paging()
{
    ...
    //跳过前两条记录并获取接下来的两条记录
    cars = context.Cars.Skip(2).Take(2).ToList();
}
```

当结合使用 `Skip()` 和 `Take()` 时，SQL Server 不会使用 `TOP` 命令，而是使用 `OFFSET` 命令的另一种形式，如下所示：

```
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDrivable],
[i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
ORDER BY (SELECT 1)
OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY
```

## 检索单条记录

有三种主要方法（及其 `OrDefault` 变体）用于通过查询返回单条记录：`First()`/`FirstOrDefault()`、`Last()`/`LastOrDefault()` 和 `Single()`/`SingleOrDefault()`。虽然这三种方法都返回单条记录，但它们的方式各不相同。这三种方法及其变体详述如下：

- `First()` 返回与查询条件匹配且符合任何排序的第一条记录


- `First()` 返回匹配查询条件和任何排序子句的第一条记录。如果未指定排序，则返回的记录基于数据库顺序。如果没有返回记录，则抛出异常。
- `FirstOrDefault()` 的行为与 `First()` 相同，区别在于如果没有记录匹配查询，该方法返回该类型的默认值（`null`）。
- `Single()` 返回匹配查询条件和任何排序子句的第一条记录。如果未指定排序，则返回的记录基于数据库顺序。如果没有记录或有多条记录匹配查询，则抛出异常。
- `SingleOrDefault()` 的行为与 `Single()` 相同，区别在于如果没有记录匹配查询，该方法返回该类型的默认值（`null`）。
- `Last()` 返回匹配查询条件和任何排序子句的最后一条记录。如果未指定排序，则抛出异常。如果没有返回记录，则抛出异常。
- `LastOrDefault()` 的行为与 `Last()` 相同，区别在于如果没有记录匹配查询，该方法返回该类型的默认值（`null`）。

所有方法也可以接受一个 `Expression<Func<T, bool>>` 参数来过滤结果集。这意味着只要只有一个 `Where()` 子句，就可以将 `Where()` 表达式放在 `First()`/`Single()` 方法的调用内部。以下语句是等价的：

```csharp
Context.Cars.Where(c=>c.Id < 5).First();
Context.Cars.First(c=>c.Id < 5);
```

## 使用 First

当使用 `First()` 和 `FirstOrDefault()` 的无参数形式时，将返回第一条记录（基于数据库顺序或任何前置的排序子句）。以下示例获取基于数据库顺序的第一条记录：

```csharp
static void SingleRecordQueries()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    Console.WriteLine("Single Record with database Sort");
    var firstCar = context.Cars.First();
    Console.WriteLine($"{firstCar.PetName} is {firstCar.Color}");
    context.ChangeTracker.Clear();
}
```

上述 LINQ 查询被转换为以下 SQL：

```sql
SELECT TOP(1) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
```

以下代码获取基于 Color 排序的第一条记录：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("Single Record with OrderBy sort");
    var firstCarByColor = context.Cars.OrderBy(c => c.Color).First();
    Console.WriteLine($"{firstCarByColor.PetName} is {firstCarByColor.Color}");
    context.ChangeTracker.Clear();
}
```

上述 LINQ 查询被转换为以下 SQL：

```sql
SELECT TOP(1) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
ORDER BY [i].[Color]
```

以下代码展示了 `First()` 与 `Where()` 子句一起使用，以及将 `First()` 本身作为 `Where()` 子句使用：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("Single Record with Where clause");
    var firstCarIdThree = context.Cars.Where(c => c.Id == 3).First();
    Console.WriteLine($"{firstCarIdThree.PetName} is {firstCarIdThree.Color}");
    context.ChangeTracker.Clear();
    Console.WriteLine("Single Record Using First as Where clause");
    var firstCarIdThree1 = context.Cars.First(c => c.Id == 3);
    Console.WriteLine($"{firstCarIdThree1.PetName} is {firstCarIdThree1.Color}");
    context.ChangeTracker.Clear();
}
```

上述两个语句都被转换为以下 SQL：

```sql
SELECT TOP(1) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Id] = 3
```

以下示例展示了当使用 `First()` 时，如果没有匹配项会抛出异常：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("Exception when no record is found");
    try
    {
        var firstCarNotFound = context.Cars.First(c => c.Id == 27);
    }
    catch (InvalidOperationException ex)
    {
        // 处理异常
    }
}
```


```csharp
Console.WriteLine(ex.Message);
```

```csharp
context.ChangeTracker.Clear();
```

上述 LINQ 查询会被翻译为以下 SQL：

```sql
SELECT TOP(1) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Id] = 27
```

##### 第 22 章：探索 Entity Framework Core

使用 `FirstOrDefault()` 时，如果没有返回数据，结果会是 `null`，而不是抛出异常。

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("未找到记录时返回默认值（null）");
    var firstCarNotFound = context.Cars.FirstOrDefault(c => c.Id == 27);
    Console.WriteLine(firstCarNotFound == true);
    context.ChangeTracker.Clear();
}
```

上述 LINQ 查询会被翻译为与上一个示例相同的 SQL。

> **注意：** 另外，回顾第 13 章，在 .NET 6/C# 10 中，`OrDefault()` 方法可以在查询未返回任何结果时指定一个默认值。遗憾的是，EF Core 也不支持此功能。

### 使用 `Last`

当使用无参数形式的 `Last()` 和 `LastOrDefault()` 时，将返回最后一条记录（基于任何前置的排序子句）。使用 `Last()` 时，LINQ 查询必须包含 `OrderBy()`/`OrderByDescending()` 子句，否则会抛出 `InvalidOperationException`：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("使用 Last 且无排序时抛出异常");
    try
    {
        context.Cars.Last();
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

以下测试根据 `Color` 排序获取最后一条记录：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("获取按 Color 排序的最后一条记录");
    var lastCar = context.Cars.OrderBy(c => c.Color).Last();
    Console.WriteLine(firstCarNotFoundDefault == null);
    context.ChangeTracker.Clear();
}
```

EF Core 会反转 `ORDER BY` 语句，然后取 `TOP(1)` 来获取结果。以下是执行的查询：

```sql
SELECT TOP(1) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
ORDER BY [i].[Color] DESC
```

### 使用 `Single`

从概念上讲，`Single()`/`SingleOrDefault()` 的工作方式与 `First()`/`FirstOrDefault()` 相同。主要区别在于，`Single()`/`SingleOrDefault()` 返回的是 `TOP(2)` 而不是 `TOP(1)`，并且如果从数据库返回两条记录，则会抛出异常。

以下测试检索 `Id == 1` 的单条记录：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("获取单条记录");
    var singleCar = context.Cars.Single(c => c.Id == 3);
    context.ChangeTracker.Clear();
}
```

上述 LINQ 查询会被翻译为以下 SQL：

```sql
SELECT TOP(2) [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display],
[i].[IsDrivable], [i].[MakeId], [i].[PetName], [i].[TimeStamp]
FROM [dbo].[Inventory] AS [i]
WHERE [i].[Id] = 3
```

如果没有返回记录或返回了多条记录，`Single()` 会抛出异常：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("找到多条记录时抛出异常");
    try
    {
        context.Cars.Single(c => c.Id > 1);
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
    context.ChangeTracker.Clear();

    Console.WriteLine("未找到记录时抛出异常");
    try
    {
        context.Cars.Single(c => c.Id == 27);
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
    context.ChangeTracker.Clear();
}
```

使用 `SingleOrDefault()` 时，如果返回了多条记录，也会抛出异常：

```csharp
static void SingleRecordQueries()
{
    ...
    Console.WriteLine("找到多条记录时抛出异常");
    try
    {
        context.Cars.SingleOrDefault(c => c.Id > 1);
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
    context.ChangeTracker.Clear();
}
```

使用 `SingleOrDefault()` 时，如果没有返回数据，结果会是 `null`，而不是抛出异常。

```csharp
static void SingleRecordQueries()
{
    ...
```


##### 排版后的内容

`var defaultWhenSingleNotFoundCar = context.Cars.SingleOrDefault(c => c.Id == 27);`

`context.ChangeTracker.Clear();`

## 使用 `Find()`

`Find()` 方法同样返回单条记录，但其行为与其他单记录方法略有不同。`Find()` 方法的参数代表实体的主键。它首先会在 `ChangeTracker` 中查找具有匹配主键的实体实例，如果找到则直接返回。如果未找到，则会向数据库发起调用以检索该记录。

```
static void SingleRecordQueries()
{
    ...
    var foundCar = context.Cars.Find(27);
    context.ChangeTracker.Clear();
}
```

如果实体具有复合主键，则传入代表复合键的值：

`var item = context.MyClassWithCompoundKey.Find(27,3);`

## 聚合方法

EF Core 还支持服务器端聚合方法（`Max()`、`Min()`、`Count()` 和 `Average()`）。所有聚合方法均可与 `Where()` 方法结合使用，并返回单个值。聚合查询在服务器端执行。全局查询过滤器同样会影响聚合方法，并可通过 `IgnoreQueryFilters()` 禁用。全局查询过滤器将在本章后续部分介绍。

请注意，每个聚合方法都是终止函数。换句话说，它们会在执行时结束 LINQ 语句，因为每个方法都返回单个数值。查询也会立即执行，类似于前面讨论的单记录方法。

本节中展示的所有 SQL 语句均通过 SQL Server Profiler 收集，因为 `ToQueryString()` 方法不适用于聚合。

第一个示例统计数据库中所有 `Car` 记录的数量。

```
static void Aggregation()
{
    // 工厂不应以这种方式使用，但这只是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var count = context.Cars.Count();
}
```

执行的 SQL 如下所示：

```sql
SELECT COUNT(*)
FROM [dbo].[Inventory] AS [i]
```

`Count()` 方法可以包含筛选表达式，就像 `First()` 和 `Single()` 一样。以下示例演示了带 where 条件的 `Count()` 方法。第一个示例将表达式直接添加到 `Count()` 方法中，第二个示例则将 `Count()` 方法添加到 `Where()` 方法之后的 LINQ 语句末尾。

```
static void Aggregation()
{
    ...
    var countByMake = context.Cars.Count(x => x.MakeId == 1);
    Console.WriteLine($"Count: {countByMake}");

    var countByMake2 = context.Cars.Where(x => x.MakeId == 1).Count();
    Console.WriteLine($"Count: {countByMake2}");
}
```

两行代码都会向服务器发起相同的 SQL 调用，如下所示：

```sql
SELECT COUNT(*)
FROM [dbo].[Inventory] AS [i]
WHERE [i].[MakeId] = 1
```

接下来的示例展示了 `Min()`、`Max()` 和 `Average()`。每个方法都接受一个表达式来指定要操作的属性：

```
static void Aggregation()
{
    ...
    var max = context.Cars.Max(x => x.Id);
    var min = context.Cars.Min(x => x.Id);
    var avg = context.Cars.Average(x => x.Id);

    Console.WriteLine($"Max ID: {max} Min ID: {min} Ave ID: {avg}");
}
```

--生成的 SQL

```sql
SELECT MAX([i].[Id]) FROM [dbo].[Inventory] AS [i]
SELECT MIN([i].[Id]) FROM [dbo].[Inventory] AS [i]
SELECT AVG(CAST([i].[Id] AS float)) FROM [dbo].[Inventory] AS [i]
```

## `Any()` 和 `All()`

`Any()` 和 `All()` 方法用于检查一组记录，判断是否有任何记录符合条件（`Any()`）或是否所有记录都符合条件（`All()`）。与聚合方法类似，`Any()` 方法（但不包括 `All()` 方法）可以添加到带有 `Where()` 方法的 LINQ 查询末尾，或者将筛选表达式包含在方法本身中。`Any()` 和 `All()` 方法在服务器端执行，查询返回一个布尔值。两者都是终止函数。全局查询过滤器同样会影响 `Any()` 和 `All()` 方法，并可通过 `IgnoreQueryFilters()` 禁用。

`ToQueryString()` 方法也不适用于 `Any()`/`All()` 函数，因此所有 SQL



