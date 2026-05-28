# 使用 LINQ 编写 SQL 查询

本节练习 EF Core 使用 `DbSet<T>` 的 `FromSqlRaw()` 或 `FromSqlInterpolated()` 方法通过原始 SQL 查询检索数据的能力。第一个测试（位于 `CarTests.cs` 类中）使用原始 SQL 查询从 `Inventory` 表中获取所有记录。请注意，查询必须使用数据库名称而非实体名称，并且需要为时态功能添加时间戳列：

```csharp
[Fact]
public void ShouldNotGetTheLemonsUsingFromSql()
{
    var entity = Context.Model.FindEntityType($"{typeof(Car).FullName}");
    var tableName = entity.GetTableName();
    var schemaName = entity.GetSchema();
    var query = Context.Cars
        .FromSqlRaw($"Select *,ValidFrom,ValidTo from {schemaName}.{tableName}");
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var cars = query.ToList();
    Assert.Equal(9, cars.Count);
}
```

使用原始 SQL 查询时，EF Core 会将查询包装成一个更大的查询以支持查询筛选器。如果语句以分号结尾，则该查询将无法在 SQL Server 上执行。

```sql
SELECT [a].[Id], [a].[Color], [a].[DateBuilt], [a].[Display], [a].[IsDrivable], [a].[MakeId], [a].[PetName], [a].[Price], [a].[TimeStamp], [a].[ValidFrom], [a].[ValidTo]
FROM (
    Select *,ValidFrom,ValidTo from dbo.Inventory
) AS [a]
WHERE [a].[IsDrivable] = CAST(1 AS bit)
```

当移除查询筛选器后，生成的 SQL 与传递给 `FromSqlRaw()` 方法的字符串相同：

```sql
Select *,ValidFrom,ValidTo from dbo.Inventory
```

## 使用 FromSqlInterpolated 与 LINQ 语句

以下测试演示了将 `FromSqlInterpolated()` 与附加的 LINQ 语句（包括 `MakeNavigation`）结合使用：

```csharp
[Fact]
public void ShouldGetOneCarUsingInterpolation()
{
    var carId = 1;
    var query = Context.Cars
        .FromSqlInterpolated($"Select *,ValidFrom,ValidTo from dbo.Inventory where Id = {carId}")
        .Include(x => x.MakeNavigation);
    var qs = query.ToQueryString();
    OutputHelper.WriteLine($"Query: {qs}");
    var car = query.First();
    Assert.Equal("Black", car.Color);
    Assert.Equal("VW", car.MakeNavigation.Name);
}
```

以下是生成的 SQL：

```sql
DECLARE p0 int = 1;
SELECT [a].[Id], [a].[Color], [a].[DateBuilt], [a].[Display], [a].[IsDrivable], [a].[MakeId], [a].[PetName], [a].[Price], [a].[TimeStamp], [a].[ValidFrom], [a].[ValidTo],
       [m].[Id], [m].[Name], [m].[TimeStamp], [m].[ValidFrom], [m].[ValidTo]
FROM (
    Select *,ValidFrom,ValidTo from dbo.Inventory where Id = @p0
) AS [a]
INNER JOIN [dbo].[Makes] AS [m] ON [a].[MakeId] = [m].[Id]
WHERE [a].[IsDrivable] = CAST(1 AS bit)
```