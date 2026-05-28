# 时态表

以下本地函数通过常规的 EF Core 操作，演示了如何向 `Inventory` 表中添加、更新和删除记录：

```csharp
static void TemporalTables()
{
    Console.WriteLine("Temporal Tables");
    //工厂类本不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    //确保至少有一条 Make 记录
    var make = new Make { Name = "Honda" };
    context.Makes.Add(make);
    context.SaveChanges();
    //创建一条 Car 记录用于操作
    var car = new Car
    {
        Color = "LightBlue",
        MakeId = context.Makes.First().Id,
        PetName = "Sky",
        IsDrivable = true,
        DateBuilt = new DateTime(2021, 01, 01)
    };
    context.Cars.Add(car);
    context.SaveChanges();
    car.Color = "Cloudy";
    context.Cars.Update(car);
    context.SaveChanges();
    context.Cars.Remove(car);
    context.SaveChanges();
}
```

每次插入、编辑或删除操作都会被记录在历史表中。当一条记录被插入到主表时，`ValidFrom` 值被设置为插入事务开始的时间，而 `ValidTo` 值被设置为 `datetime2` 的最大日期，即 `12/31/9999 23:59:59.9999999`。此时历史表中没有任何记录。

> **注意** 所有时间均以 UTC 时间存储，并在事务开始时记录。因此，同一事务中的所有行在其相应的跟踪字段中都会记录相同的时间。

如果你单步执行代码，并在插入新 `Car` 实体的 `SaveChanges()` 调用之后立即暂停，可以在 Azure Data Studio（或 SSMS）中执行以下查询，以验证 `Inventory` 表中存在一条记录，而 `InventoryAudit` 表中没有记录，同时检查 `ValidFrom` 和 `ValidTo` 的值：

```sql
SELECT *,ValidFrom,ValidTo FROM dbo.Inventory
SELECT * FROM audits.InventoryAudit
```

> **注意** 历史表不会隐藏时间戳字段，因此使用 `SELECT *` 语法将检索所有列。只有主表会隐藏时间戳字段。

当记录被更新时，被更新记录的副本（在更新语句执行之前）会被添加到历史表中，并且 `ValidTo` 值被设置为事务开始的时间。在主表中，`ValidFrom` 值被设置为更新事务开始的时间，而 `ValidTo` 值被设置为最大日期。如果在更新 `Car` 记录的 `SaveChanges()` 调用之后查询这两个表，你会看到两条记录，每个表中各有一条。

当记录被删除时，被删除记录的副本（在删除语句执行之前）会被添加到历史表中，并且 `ValidTo` 值被设置为事务开始的时间。在主表中，该记录被直接删除。此时查询这两个表，你会看到 `Inventory` 表中没有任何数据，而 `InventoryAudit` 表中有两条记录。

## 查询时态表

前面的示例展示了如何同时查询 `Inventory` 表和 `InventoryAudit` 表。虽然这展示了两表之间的交互，但通常并不需要直接查询历史表。SQL Server 添加了 `FOR SYSTEM_TIME` 子句，该子句利用主表和历史表来重建指定时间点的数据状态。`FOR SYSTEM_TIME` 子句有五个可用的子子句，如表 22-3 所示。

**表 22-3.** 查询时态表时的系统时间子子句 (T-SQL)

| 子子句 | 符合条件的行 | 含义 |
|---|---|---|
| `AS OF <date_time>` | `PeriodFrom <= date_time` 且 `PeriodTo > date_time` | 返回在指定时间点处于有效状态的行。内部通过主表和历史表的联合查询来返回有效行。 |
| `FROM <start_date_time> TO <end_date_time>` | `PeriodFrom < end_date_time` 且 `PeriodTo > start_date_time` | 返回在指定时间范围内曾处于有效状态的所有行版本。注意边界是排他性的。 |
| `BETWEEN <start_date_time> TO <end_date_time>` | `PeriodFrom <= end_date_time` 且 `PeriodTo > start_date_time` | 返回在指定时间范围内曾处于有效状态的所有行版本。 |

`FOR SYSTEM_TIME` 子句会过滤掉有效期为 0 的记录（`PeriodFrom = PeriodTo`）。为了让示例更有意义，在每个 `SaveChanges()` 调用后添加一些 `Thread.Sleep()` 调用：

```csharp
static void TemporalTables()
{
    // 为简洁起见省略部分代码
    context.Cars.Add(car);
    context.SaveChanges();
    Thread.Sleep(5000);
    car.Color = "Cloudy";
    context.Cars.Update(car);
    context.SaveChanges();
    Thread.Sleep(5000);
    context.Cars.Remove(car);
    context.SaveChanges();
}
```

EF Core 6 新增了查询运算符，这些运算符会被 SQL Server 提供程序转换为 `FOR SYSTEM_TIME` 及表 22-3 中列出的子句。表 22-4 展示了这些新运算符。

**表 22-4.** EF Core 对查询时态表时系统时间子句的支持

| 子句 | 转换结果 | 实际含义 |
|---|---|---|
| `TemporalAsOf()` | `AS OF <date_time>` | 返回在指定时间点处于有效状态的行。内部通过主表与历史表的联合查询返回有效行。 |
| `TemporalFromTo()` | `FROM <start_date_time> TO <end_date_time>` | 返回在指定时间范围内处于有效状态的所有行版本。注意边界是排除的。 |
| `TemporalBetween()` | `BETWEEN <start_date_time> TO <end_date_time>` | 返回在指定时间范围内处于有效状态的所有行版本。注意 `PeriodFrom` 边界是包含的，`PeriodTo` 边界是排除的。 |
| `TemporalContainedIn()` | `CONTAINED IN (<start_date_time>, <end_date_time>)` | 返回仅在指定时间范围内处于活动状态的所有行。注意边界是包含的。 |
| `TemporalAll()` | `ALL` | 返回所有记录。 |

请记住，`PeriodStart` 和 `PeriodEnd`（示例中的 `ValidFrom` 和 `ValidTo`）是影子属性，并未在 `Car` 实体中定义。因此，以下查询将无法工作：

```csharp
// 影子属性不支持这种方式
var cars = context.Cars.TemporalAll().OrderBy(e => e.ValidFrom);
```

相反，你需要使用 `EF.Property<>()` 方法来访问影子属性：

```csharp
var cars = context.Cars.TemporalAll().OrderBy(e => EF.Property<DateTime>(e, "ValidFrom"));
```

需要注意的是，如果你想要获取历史起始和结束日期，必须在查询中使用 `EF.Property<>()` 方法显式检索它们。以下 LINQ 语句通过投影捕获每一行及其时间值，返回所有当前和历史数据：

## 查询时态表

```csharp
var cars = context.Cars
    .TemporalAll()
    .OrderBy(e => EF.Property<DateTime>(e, "ValidFrom"))
    .Select(
        e => new
        {
            Car = e,
            ValidFrom = EF.Property<DateTime>(e, "ValidFrom"),
            ValidTo = EF.Property<DateTime>(e, "ValidTo")
        });

foreach (var c in cars)
{
    Console.WriteLine(
        $"{c.Car.PetName} was painted {c.Car.Color} was active from {c.ValidFrom} to {c.ValidTo}");
}
```

当你检查生成的 SQL 时，可以看到调用使用了带有 `ALL` 子句的 `FOR SYSTEM_TIME`：

```sql
SELECT [i].[Id], [i].[Color], [i].[DateBuilt], [i].[Display], [i].[IsDeleted], [i].[IsDrivable],
       [i].[MakeId], [i].[PetName], [i].[Price], [i].[TimeStamp], [i].[ValidFrom], [i].[ValidTo]
FROM [dbo].[Inventory] FOR SYSTEM_TIME ALL AS [i]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
ORDER BY [i].[ValidFrom]
```

关于查询时态表的最后一点说明：所有使用时态运算符的查询都是非跟踪查询。例如，如果你想恢复一条已删除的记录，可以使用某个时态运算符获取历史记录，然后在 `DbSet<T>` 上调用 `Add()` 方法，最后调用 `SaveChanges()`。

## 清空时态表

在这一点上，您可能想知道如何完全清除临时表。简短的回答是，您无法做到，除非先移除版本控制、清除历史数据，然后再重新添加版本控制。当版本控制关闭时，历史表与主表会解除关联。然后，您可以删除主表（不再记录历史）和历史表中的所有记录；之后可以重新开启版本控制，表将重新关联。要在 Azure Data Studio 或 SSMS 中执行此操作，请输入以下命令：

```sql
ALTER TABLE [dbo].[Inventory]
SET (SYSTEM_VERSIONING = OFF)

DELETE FROM [dbo].[Inventory]

DELETE FROM [audits].[InventoryAudit]

ALTER TABLE [dbo].[Inventory]
SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE=audits.InventoryAudit))
```

如果历史表有自定义名称（如 `audits.InventoryAudit`），则在重新开启版本控制时必须指定该名称，否则将创建一个新的历史表。

要使用 EF Core 清除历史表，可以在显式事务中执行相同的语句，通过上下文数据库外观上的 `ExecuteSqlRaw()` 命令：

```csharp
var strategy = context.Database.CreateExecutionStrategy();
strategy.Execute(() =>
{
    using var trans = context.Database.BeginTransaction();
    context.Database.ExecuteSqlRaw($"ALTER TABLE dbo.Inventory SET (SYSTEM_VERSIONING = OFF)");
    context.Database.ExecuteSqlRaw($"DELETE FROM audits.InventoryHistory");
    context.Database.ExecuteSqlRaw($"ALTER TABLE dbo.Inventory SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE={historySchema}.{historyTable}))");
    trans.Commit();
});
```

使其更通用会稍微复杂一些。实体上有一个方法（`IsTemporal()`）用于检查表是否为临时表，以及两个方法用于获取历史表名称（`GetHistoryTableName()`）和架构（`GetHistoryTableSchema()`）。虽然 `IsTemporal()` 在运行时有效，但获取表名称和架构的方法在运行时模型上不起作用。运行时模型仅包含 EF Core（以及您的代码）执行所需的内容，而设计时模型则包含*所有内容*。要使用这些方法，您必须在运行时获取设计时模型的实例。

为了在运行时启用对设计时模型的访问，必须更新项目文件。`Microsoft.EntityFrameworkCore.Design` 包是一个 `DevelopmentDependency` 包。这意味着该依赖项不会流入其他项目，并且默认情况下您无法引用其类型。要在代码中引用其类型，请通过移除 `<IncludeAssets>` 标签来更新项目文件中的包元数据：

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="6.0.0-rc.1.21452.10">
    <!--<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>-->
    <PrivateAssets>all</PrivateAssets>
</PackageReference>
```

要获取设计时模型，请创建一个新的 `ServiceCollection` 并添加 `DbContextDesignTimeServices`。构建服务提供程序后，您可以获取设计时模型的实例：

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddDbContextDesignTimeServices(context);
var serviceProvider = serviceCollection.BuildServiceProvider();
var designTimeModel = serviceProvider.GetService<IModel>();
```

> **注意**：如果您不熟悉 `ServiceCollection`，它由 .NET Core 用于依赖注入。依赖注入将在本书后续的 ASP.NET Core 章节中深入介绍。

有了这些，您可以按如下方式更新清除历史数据的调用：

```csharp
var strategy = context.Database.CreateExecutionStrategy();
strategy.Execute(() =>
{
    using var trans = context.Database.BeginTransaction();
    var designTimeEntity = designTimeModel.FindEntityType(entityName);
    var historySchema = designTimeEntity.GetHistoryTableSchema();
    var historyTable = designTimeEntity.GetHistoryTableName();
    context.Database.ExecuteSqlRaw(
        $"ALTER TABLE {schemaName}.{tableName} SET (SYSTEM_VERSIONING = OFF)");
    context.Database.ExecuteSqlRaw($"DELETE FROM {historySchema}.{historyTable}");
    context.Database.ExecuteSqlRaw(
        $"ALTER TABLE {schemaName}.{tableName} SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE={historySchema}.{historyTable}))");
    trans.Commit();
});
```

以下是完整的 `ClearSampleData()` 方法更新版：

# 第 23 章：使用 Entity Framework Core 构建数据访问层

前几章介绍了 EF Core 的组件和功能。本章重点是将您学到的 EF Core 知识应用于构建 AutoLot 数据访问层。本章首先创建一个项目用于存放实体，再创建另一个项目用于存放数据访问库代码。将模型与数据访问代码分离是一种常见的设计决策，并将在 ASP.NET Core 章节中加以利用。

下一步是使用 EF Core 命令行界面（CLI）将第 20 章的现有数据库反向工程为实体和派生的 `DbContext`。这演示了*数据库优先*流程。然后将项目改为*代码优先*，即数据库设计由 C# 实体驱动。

第 20 章的实体将更新到最终版本，第 21 章和第 22 章的新实体将添加到模型中，并使用 EF Core 迁移更新数据库。然后，存储过程、数据库视图和用户定义函数将集成到 EF Core 迁移系统中，为开发者提供获取完整数据库副本的单一机制。最终的 EF Core 迁移将完成数据库的构建。

下一步是创建存储库，提供封装好的创建、读取、更新和删除（CRUD）数据库访问。本章的最后一步是添加数据初始化代码以提供示例数据，这是测试数据访问层的常见做法。

## 创建 AutoLot.Dal 和 AutoLot.Models 项目

AutoLot 数据访问层由两个项目组成：一个用于存放 EF Core 特定代码（派生的 `DbContext`、上下文工厂、存储库、迁移等），另一个用于存放实体和视图模型。创建一个名为 `Chapter23_AllProjects` 的新解决方案，在解决方案中添加一个名为 `AutoLot.Models` 的 .NET Core 类库，并向该项目添加 `Microsoft.EntityFrameworkCore`、`Microsoft.EntityFrameworkCore.SqlServer` 和 `System.Text.Json` NuGet 包。

`Microsoft.EntityFrameworkCore.Abstractions` 包提供了对许多 EF Core 构造（如数据注解）的访问，它比 `Microsoft.EntityFrameworkCore` 包更轻量，通常用于模型项目。但是，对新的 `IEntityTypeConfiguration<T>` 功能的支持不在 `Abstractions` 包中，而是在完整的 EF Core 包中。

在解决方案中添加另一个名为 `AutoLot.Dal` 的 .NET Core 类库项目。添加对 `AutoLot.Models` 项目的引用，并向该项目添加 `Microsoft.EntityFrameworkCore`、`Microsoft.EntityFrameworkCore.SqlServer` 和 `Microsoft.EntityFrameworkCore.Design` NuGet 包。

作为回顾，`Microsoft.EntityFrameworkCore` 包提供了 EF Core 的通用功能。`Microsoft.EntityFrameworkCore.SqlServer` 包提供了 SQL Server 数据提供程序，而 `Microsoft.EntityFrameworkCore.Design` 包是 EF Core 命令行工具所必需的。

要使用命令行完成所有这些步骤，请使用以下命令（在您希望创建解决方案的目录中）：

```csharp
static void ClearSampleData()
{
    // 工厂本不应如此使用，但这是演示代码 :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var entities = new[]
    {
        typeof(Car).FullName,
        typeof(Make).FullName,
    };
    var serviceCollection = new ServiceCollection();
    serviceCollection.AddDbContextDesignTimeServices(context);
    var serviceProvider = serviceCollection.BuildServiceProvider();
    var designTimeModel = serviceProvider.GetService<IModel>();
    foreach (var entityName in entities)
    {
        var entity = context.Model.FindEntityType(entityName);
        var tableName = entity.GetTableName();
        var schemaName = entity.GetSchema();
        context.Database.ExecuteSqlRaw($"DELETE FROM {schemaName}.{tableName}");
        context.Database.ExecuteSqlRaw($"DBCC CHECKIDENT (\"{schemaName}.{tableName}\", RESEED, 0);");
        if (entity.IsTemporal())
        {
            var strategy = context.Database.CreateExecutionStrategy();
            strategy.Execute(() =>
            {
                using var trans = context.Database.BeginTransaction();
                var designTimeEntity = designTimeModel.FindEntityType(entityName);
                var historySchema = designTimeEntity.GetHistoryTableSchema();
                var historyTable = designTimeEntity.GetHistoryTableName();
                context.Database.ExecuteSqlRaw(
                    $"ALTER TABLE {schemaName}.{tableName} SET (SYSTEM_VERSIONING = OFF)");
                context.Database.ExecuteSqlRaw($"DELETE FROM {historySchema}.{historyTable}");
                context.Database.ExecuteSqlRaw($"ALTER TABLE {schemaName}.{tableName} SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE={historySchema}.{historyTable}))");
                trans.Commit();
            });
        }
    }
}
```

## 总结

本章首先详细介绍了使用 EF Core 进行创建、读取、更新和删除（CRUD）操作，然后探讨了 EF Core 的若干功能，以帮助提高开发效率。

现在您已经对 EF Core 的工作原理有了扎实的基础，下一章将构建 AutoLot 数据访问层。

# 创建解决方案和项目

```bash
dotnet new sln -n Chapter23_AllProjects
dotnet new classlib -lang c# -n AutoLot.Models -o .\AutoLot.Models -f net6.0
dotnet sln .\Chapter23_AllProjects.sln add .\AutoLot.Models
dotnet add AutoLot.Models package Microsoft.EntityFrameworkCore
dotnet add AutoLot.Models package Microsoft.EntityFrameworkCore.SqlServer
dotnet add AutoLot.Models package System.Text.Json
dotnet new classlib -lang c# -n AutoLot.Dal -o .\AutoLot.Dal -f net6.0
dotnet sln .\Chapter23_AllProjects.sln add .\AutoLot.Dal
dotnet add AutoLot.Dal package Microsoft.EntityFrameworkCore
dotnet add AutoLot.Dal package Microsoft.EntityFrameworkCore.Design
dotnet add AutoLot.Dal package Microsoft.EntityFrameworkCore.SqlServer
dotnet add AutoLot.Dal reference AutoLot.Models
```

> **注意：** 如果您使用的不是基于 Windows 的机器，请根据您的操作系统调整上述命令中的目录分隔符。本章中的所有 CLI 命令都需要进行此调整。

创建项目的最后一步是关闭 C# 的可空引用类型功能。虽然 EF Core 支持此功能，但我们不会在此解决方案中使用它。将两个项目的项目文件更新为以下内容（更改部分以粗体显示）：

```xml
<PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>disable</Nullable>
</PropertyGroup>
```

最后，更新 `AutoLot.Dal` 项目文件，以允许在运行时访问设计时模型。将 `Microsoft.EntityFrameworkCore.Design` 包的元数据更新为以下内容。此更改对于清除临时表是必需的，这将在“数据初始化”部分中介绍：

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="6.0.0-rc.1.21452.10">
    <!--<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>-->
    <PrivateAssets>all</PrivateAssets>
</PackageReference>
```

## 添加数据库视图