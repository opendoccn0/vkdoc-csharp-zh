# 第 31 章 ■ 深入探索 ASP.NET Core

```csharp
public async Task DeleteAsync(TEntity entity, bool persist = true)
    => throw new NotImplementedException();

public async Task<TEntity> AddAsync(TEntity entity, bool persist = true)
{
    throw new NotImplementedException();
}
```

在 `GlobalUsings.cs` 文件中添加以下全局 using 语句：

```csharp
global using AutoLot.Services.DataServices.Api;
global using AutoLot.Services.DataServices.Api.Base;
```

在 `Dal` 目录中新建一个名为 `MakeDalDataService.cs` 的类，并将其更新为以下内容：

```csharp
namespace AutoLot.Services.DataServices.Api;

public class MakeApiDataService : ApiDataServiceBase<Make>, IMakeDataService
{
    public MakeApiDataService() : base()
    {
    }
}
```

最后，添加一个名为 `CarDalDataService.cs` 的类，并将其更新为以下内容，该类实现了接口中额外的一个方法：

```csharp
namespace AutoLot.Services.DataServices.Api;

public class CarApiDataService : ApiDataServiceBase<Car>, ICarDataService
{
    public CarApiDataService() : base()
    {
    }

    public async Task<IEnumerable<Car>> GetAllByMakeIdAsync(int? makeId) =>
        throw new NotImplementedException();
}
```

## 将数据服务添加到 DI 容器

最后一步是将 `ICarDataService` 和 `IMakeDataService` 添加到服务集合中。首先，在 `AutoLot.Mvc` 和 `AutoLot.Web` 项目的 `appsettings.Development.json` 和 `appsettings.Production.json` 文件中添加以下行：

```json
"RebuildDatabase": false,
"UseApi": false,
```

