# Car 仓库

打开 `CarRepo.cs` 文件，将类改为公共类，继承自 `TemporalTableBaseRepo<Car>`，并实现 `ICarRepo` 接口和标准构造函数：

```csharp
namespace AutoLot.Dal.Repos;

public class CarRepo : TemporalTableBaseRepo<Car>, ICarRepo
{
    public CarRepo(ApplicationDbContext context) : base(context)
    {
    }

    internal CarRepo(DbContextOptions<ApplicationDbContext> options) : base(options)
    {
    }

    //其余实现代码写在这里
}
```

接下来，创建一个包含 `MakeNavigation` 属性和针对 `PetName` 属性的 `OrderBy()` 的内部方法。请注意，返回的类型是 `IOrderedQueryable<Car>`。这将由公共方法使用：

```csharp
internal IOrderedQueryable<Car> BuildBaseQuery()
    => Table.Include(x => x.MakeNavigation).OrderBy(p => p.PetName);
```

为 `GetAll()` 和 `GetAllIgnoreQueryFilters()` 添加重写，使用基础查询来包含 `MakeNavigation` 属性并按 `PetName` 值排序。

```csharp
public override IEnumerable<Car> GetAll()
    => BuildBaseQuery();

public override IEnumerable<Car> GetAllIgnoreQueryFilters()
    => BuildBaseQuery().IgnoreQueryFilters();
```

实现 `GetAllBy()` 方法。此方法获取所有具有指定 `MakeId` 的 Inventory 记录：

```csharp
public IEnumerable<Car> GetAllBy(int makeId)
    => BuildBaseQuery().Where(x => x.MakeId == makeId);
```

为 `Find()` 添加重写，以包含 `MakeNavigation` 属性并忽略查询过滤器。

```csharp
public override Car Find(int? id)
    => Table
        .IgnoreQueryFilters()
        .Where(x => x.Id == id)
        .Include(m => m.MakeNavigation)
        .FirstOrDefault();
```

最后，添加使用存储过程获取汽车 `PetName` 值的方法。这使用了基础仓库的 `ExecuteParameterizedQuery()` 方法，并返回 OUT 参数的值。

```csharp
public string GetPetName(int id)
{
    var parameterId = new SqlParameter
    {
        ParameterName = "@carId",
        SqlDbType = SqlDbType.Int,
        Value = id,
    };

    var parameterName = new SqlParameter
    {
        ParameterName = "@petName",
        SqlDbType = SqlDbType.NVarChar,
        Size = 50,
        Direction = ParameterDirection.Output
    };

    ExecuteParameterizedQuery("EXEC [dbo].[GetPetName] @carId, @petName OUTPUT",
        new[] { parameterId, parameterName });

    return (string)parameterName.Value;
}
```

