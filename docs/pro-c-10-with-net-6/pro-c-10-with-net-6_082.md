# 使用 SQL Server Profiler 收集的语句

本节中显示的语句是使用 SQL Server Profiler 收集的。

## 第一个示例：检查是否存在记录

第一个示例检查*是否*有任何汽车记录的 `MakeId` 为 1。

```csharp
static void AnyAndAll()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var resultAny = context.Cars.Any(x => x.MakeId == 1);
    //This executes the same query as the preceding line
    var resultAnyWithWhere = context.Cars.IgnoreQueryFilters().Where(x => x.MakeId == 1).Any();
    Console.WriteLine($"Exist? {resultAny}");
    Console.WriteLine($"Exist? {resultAnyWithWhere}");
}
```

第一个示例执行的 SQL 如下：

```sql
SELECT CASE
    WHEN EXISTS (
        SELECT 1
        FROM [dbo].[Inventory] AS [i]
        WHERE [i].[MakeId] = 1) THEN CAST(1 AS bit)
    ELSE CAST(0 AS bit)
END
```

## 第二个示例：检查所有记录

第二个示例检查*是否所有*汽车记录都具有特定的 `MakeId`。

```csharp
static void AnyAndAll()
{
    ...
    var resultAll = context.Cars.All(x => x.MakeId == 1);
    Console.WriteLine($"All? {resultAll}");
}
```

第一个理论测试执行的 SQL 如下：

```sql
SELECT CASE
    WHEN NOT EXISTS (
        SELECT 1
        FROM [dbo].[Inventory] AS [i]
        WHERE [i].[MakeId] <> 1) THEN CAST(1 AS bit)
    ELSE CAST(0 AS bit)
END
```

