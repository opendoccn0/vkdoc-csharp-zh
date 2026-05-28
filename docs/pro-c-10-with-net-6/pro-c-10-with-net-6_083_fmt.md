# 从存储过程获取数据

最后要检查的数据检索模式是从存储过程获取数据。虽然 EF Core 在存储过程方面存在一些差距（与 EF 6 相比），但请记住 EF Core 是建立在 ADO.NET 之上的。我们只需要降低一个层次，并记住在 ORM 之前我们是如何调用存储过程的。

## 第一步：创建存储过程

第一步是在数据库中创建存储过程：

```sql
CREATE PROCEDURE [dbo].[GetPetName]
    @carID int,
    @petName nvarchar(50) output
AS
    SELECT @petName = PetName from dbo.Inventory where Id = @carID
```

## 第二步：调用存储过程

以下方法创建所需的参数（输入和输出），利用 `ApplicationDbContext` 的 `Database` 属性，并调用 `ExecuteSqlRaw()`：

```csharp
static string GetPetName(ApplicationDbContext context, int id)
{
    var parameterId = new SqlParameter
    {
        ParameterName = "@carId",
        SqlDbType = System.Data.SqlDbType.Int,
        Value = id,
    };
    var parameterName = new SqlParameter
    {
        ParameterName = "@petName",
        SqlDbType = System.Data.SqlDbType.NVarChar,
        Size = 50,
        Direction = ParameterDirection.Output
    };
    var result = context.Database
        .ExecuteSqlRaw("EXEC [dbo].[GetPetName] @carId, @petName OUTPUT", parameterId, parameterName);
    return (string)parameterName.Value;
}
```

## 第三步：遍历记录并获取数据

下一步是获取汽车记录（以获取每条汽车记录的 `Id` 值），遍历它们，并使用存储过程获取它们的 `PetName`：

```csharp
static void GetDataFromStoredProc()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    var cars = context.Cars.IgnoreQueryFilters().ToList();
    foreach (var c in cars)
    {
        Console.WriteLine($"PetName: {GetPetName(context, c.Id)}");
    }
}
```

> **注意**：这个例子有些牵强，因为获取所有汽车记录也会获取记录的 `PetName` 属性。获取所有记录是演示多次调用存储过程的一种便捷方式。

## 生成的 SQL

当代码运行时，EF Core 为列表中的每辆汽车执行以下 SQL（此处仅显示一个）：

```sql
declare @p4 nvarchar(50)
set @p4=N'Hank'
exec sp_executesql N'EXEC [dbo].[GetPetName] @carId, @petName OUTPUT',
    N'@carId int,@petName nvarchar(50) output',@carId=1,@petName=@p4 output
select @p4
```