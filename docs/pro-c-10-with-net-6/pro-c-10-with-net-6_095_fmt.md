# CarDriver 仓库

## 打开文件并修改类定义

打开 `CarDriverRepo.cs` 文件，将类改为公共类，继承自 `TemporalTableBaseRepo<CarDriver>`，并实现 `ICarDriverRepo` 接口。

```csharp
namespace AutoLot.Dal.Repos;

public class CarDriverRepo : TemporalTableBaseRepo<CarDriver>, ICarDriverRepo
{
    //实现代码写在这里
}
```

## 实现构造函数

每个仓库都必须实现 `BaseRepo` 中的两个构造函数。第一个构造函数将由 ASP.NET Core 及其内置的依赖注入过程使用。第二个构造函数将用于集成测试（将在下一章介绍）和 Windows Presentation Foundation (WPF) 章节。

```csharp
public CarDriverRepo(ApplicationDbContext context) : base(context)
{
}

internal CarDriverRepo(DbContextOptions<ApplicationDbContext> options) : base(options)
{
}
```

## 创建内部查询构建方法

接下来，创建一个包含 `CarNavigation` 和 `DriverNavigation` 属性的内部方法。请注意，返回类型是 `IIncludableQueryable<CarDriver, Driver>`。当使用多个 Include 时，公开的类型使用基类型 (`CarDriver`) 和最终包含的类型 (`Driver`)。此方法将由仓库的公共方法使用。

```csharp
internal IIncludableQueryable<CarDriver, Driver> BuildBaseQuery()
    => Table.Include(c => c.CarNavigation).Include(d => d.DriverNavigation);
```

## 重写公共查询方法

重写 `GetAll()`、`GetAllIgnoreQueryFilters()` 和 `Find()` 方法以使用该内部方法：

```csharp
public override IEnumerable<CarDriver> GetAll()
    => BuildBaseQuery();

public override IEnumerable<CarDriver> GetAllIgnoreQueryFilters()
    => BuildBaseQuery().IgnoreQueryFilters();

public override CarDriver Find(int? id)
    => BuildBaseQuery().IgnoreQueryFilters().Where(x => x.Id == id).FirstOrDefault();
```