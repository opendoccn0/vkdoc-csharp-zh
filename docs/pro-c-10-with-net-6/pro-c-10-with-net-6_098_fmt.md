# 第 23 章 ■ 使用 Entity Framework Core 构建数据访问层

创建另一个名为 `ClearData()` 的方法，用于删除数据库中的所有数据，并重置每个表主键的标识值。该方法遍历领域实体列表，使用 `DbContext` 的 `Model` 属性获取每个实体映射到的架构和表名。然后，它执行删除语句，并通过 `DbContext` 的 `Database` 属性上的 `ExecuteSqlRaw()` 方法重置每个表的标识。如果表是时态表，则还会清除历史数据。

```
internal static void ClearData(ApplicationDbContext context)
{
    var entities = new[]
    {
        typeof(Order).FullName,
        typeof(Customer).FullName,
        typeof(CarDriver).FullName,
        typeof(Driver).FullName,
        typeof(Radio).FullName,
        typeof(Car).FullName,
        typeof(Make).FullName,
        typeof(CreditRisk).FullName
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
        context.Database.ExecuteSqlRaw($"DBCC CHECKIDENT (\"{schemaName}.{tableName}\", RESEED, 1);");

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

`注意` 应谨慎使用数据库外观的 `ExecuteSqlRaw()` 方法，以防止潜在的 SQL 注入攻击。

现在你已经可以删除和创建数据库并清除数据，是时候创建添加示例数据的方法了。

## 数据初始化

我们将构建自己的可按需运行的数据种子系统。第一步是创建示例数据，然后将方法添加到用于将示例数据加载到数据库的 `SampleDataInitializer` 中。

### 创建示例数据

在 `Initialization` 文件夹中添加一个名为 `SampleData.cs` 的新文件。将类设为公共和静态：

```
namespace AutoLot.Dal.Initialization;

public static class SampleData
{
    //实现代码写在这里
}
```

该文件包含八个创建示例数据的静态方法。

```
public static List<Customer> Customers => new()
{
    new() { Id = 1, PersonInformation = new() { FirstName = "Dave", LastName = "Brenner" } },
    new() { Id = 2, PersonInformation = new() { FirstName = "Matt", LastName = "Walton" } },
    new() { Id = 3, PersonInformation = new() { FirstName = "Steve", LastName = "Hagen" } },
    new() { Id = 4, PersonInformation = new() { FirstName = "Pat", LastName = "Walton" } },
    new() { Id = 5, PersonInformation = new() { FirstName = "Bad", LastName = "Customer" } },
};

public static List<Make> Makes => new()
{
    new() { Id = 1, Name = "VW" },
    new() { Id = 2, Name = "Ford" },
    new() { Id = 3, Name = "Saab" },
    new() { Id = 4, Name = "Yugo" },
    new() { Id = 5, Name = "BMW" },
    new() { Id = 6, Name = "Pinto" },
};

public static List<Driver> Drivers => new()
{
    new() { Id = 1, PersonInformation = new() { FirstName = "Fred", LastName = "Flinstone" } },
    new() { Id = 2, PersonInformation = new() { FirstName = "Barney", LastName = "Rubble" } }
};
```

```
public static List<Car> Inventory => new()
{
```

```csharp
new() { Id = 1, MakeId = 1, Color = "Black", PetName = "Zippy" },
new() { Id = 2, MakeId = 2, Color = "Rust", PetName = "Rusty" },
new() { Id = 3, MakeId = 3, Color = "Black", PetName = "Mel" },
new() { Id = 4, MakeId = 4, Color = "Yellow", PetName = "Clunker" },
new() { Id = 5, MakeId = 5, Color = "Black", PetName = "Bimmer" },
new() { Id = 6, MakeId = 5, Color = "Green", PetName = "Hank" },
new() { Id = 7, MakeId = 5, Color = "Pink", PetName = "Pinky" },
new() { Id = 8, MakeId = 6, Color = "Black", PetName = "Pete" },
new() { Id = 9, MakeId = 4, Color = "Brown", PetName = "Brownie" },
new() { Id = 10, MakeId = 1, Color = "Rust", PetName = "Lemon", IsDrivable = false },
};

public static List<Radio> Radios => new()
{
    new() { Id = 1, CarId = 1, HasSubWoofers = true, RadioId = "SuperRadio 1", HasTweeters = true },
    new() { Id = 2, CarId = 2, HasSubWoofers = true, RadioId = "SuperRadio 2", HasTweeters = true },
    new() { Id = 3, CarId = 3, HasSubWoofers = true, RadioId = "SuperRadio 3", HasTweeters = true },
    new() { Id = 4, CarId = 4, HasSubWoofers = true, RadioId = "SuperRadio 4", HasTweeters = true },
    new() { Id = 5, CarId = 5, HasSubWoofers = true, RadioId = "SuperRadio 5", HasTweeters = true },
    new() { Id = 6, CarId = 6, HasSubWoofers = true, RadioId = "SuperRadio 6", HasTweeters = true },
    new() { Id = 7, CarId = 7, HasSubWoofers = true, RadioId = "SuperRadio 7", HasTweeters = true },
    new() { Id = 8, CarId = 8, HasSubWoofers = true, RadioId = "SuperRadio 8", HasTweeters = true },
    new() { Id = 9, CarId = 9, HasSubWoofers = true, RadioId = "SuperRadio 9", HasTweeters = true },
    new() { Id = 10, CarId = 10, HasSubWoofers = true, RadioId = "SuperRadio 10", HasTweeters = true },
};

public static List<CarDriver> CarsAndDrivers => new()
{
    new() { Id = 1, CarId = 1, DriverId = 1 },
    new() { Id = 2, CarId = 2, DriverId = 2 }
};

public static List<Order> Orders => new()
{
    new() { Id = 1, CustomerId = 1, CarId = 5 },
    new() { Id = 2, CustomerId = 2, CarId = 1 },
    new() { Id = 3, CustomerId = 3, CarId = 4 },
    new() { Id = 4, CustomerId = 4, CarId = 7 },
    new() { Id = 5, CustomerId = 5, CarId = 10 },
};

public static List<CreditRisk> CreditRisks => new()
{
    new()
    {
        Id = 1,
        CustomerId = Customers[4].Id,
        PersonInformation = new()
        {
            FirstName = Customers[4].PersonInformation.FirstName,
            LastName = Customers[4].PersonInformation.LastName
        }
    }
};
```

`SampleDataInitializer` 类中的内部 `SeedData()` 方法将 `SampleData` 方法中的数据添加到 `ApplicationDbContext` 的实例中，然后将数据持久化到数据库。

### 总结

本章利用上一章获得的知识完成了 AutoLot 数据库的数据访问层。你使用 EF Core 命令行工具从现有数据库搭建模型，将模型更新到最终版本，然后创建并应用迁移。添加了仓储以封装数据访问，并编写了包含示例数据的数据库初始化代码，能够以可重复、可靠的方式删除和创建数据库。下一章将重点对数据访问层进行测试驱动。

```csharp
internal static void SeedData(ApplicationDbContext context)
{
    try
    {
        ProcessInsert(context, context.Customers, SampleData.Customers);
        ProcessInsert(context, context.Makes, SampleData.Makes);
        ProcessInsert(context, context.Drivers, SampleData.Drivers);
        ProcessInsert(context, context.Cars, SampleData.Inventory);
        ProcessInsert(context, context.Radios, SampleData.Radios);
        ProcessInsert(context, context.CarsToDrivers, SampleData.CarsAndDrivers);
        ProcessInsert(context, context.Orders, SampleData.Orders);
        ProcessInsert(context, context.CreditRisks, SampleData.CreditRisks);
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);
        //在此处设置断点以确定问题所在
        throw;
    }

    static void ProcessInsert<TEntity>(
        ApplicationDbContext context,
        DbSet<TEntity> table,
        List<TEntity> records) where TEntity : BaseEntity
    {
        if (table.Any())
        {
            return;
        }

        IExecutionStrategy strategy = context.Database.CreateExecutionStrategy();
        strategy.Execute(() =>
        {
            using var transaction = context.Database.BeginTransaction();
            try
            {
                var metaData = context.Model.FindEntityType(typeof(TEntity).FullName);
                context.Database.ExecuteSqlRaw(
                    $"SET IDENTITY_INSERT {metaData.GetSchema()}.{metaData.GetTableName()} ON");
                table.AddRange(records);
                context.SaveChanges();
                context.Database.ExecuteSqlRaw(
                    $"SET IDENTITY_INSERT {metaData.GetSchema()}.{metaData.GetTableName()} OFF");
                transaction.Commit();
            }
            catch (Exception)
            {
                transaction.Rollback();
            }
        });
    }
}
```

`SeedData()` 方法使用局部函数来处理数据。它首先检查表中是否有任何记录，如果没有，则继续处理示例数据。从数据库外观创建一个 `ExecutionStrategy`，用于创建显式事务，这是启用和禁用标识插入所必需的。添加记录，如果全部成功，则提交事务；否则，回滚事务。

接下来的两个方法是公共的，用于重置数据库。`InitializeData()` 在填充数据之前删除并重新创建数据库，而 `ClearDatabase()` 方法仅删除所有记录，重置标识，然后填充数据。

```csharp
public static void InitializeData(ApplicationDbContext context)
{
    DropAndCreateDatabase(context);
    SeedData(context);
}

public static void ClearAndReseedDatabase(ApplicationDbContext context)
{
    ClearData(context);
    SeedData(context);
}
```

初始化代码将在下一章中大量使用。