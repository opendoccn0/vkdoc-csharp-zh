# 第 31 章 ■ 深入探索 ASP.NET Core

在 `AutoLot.Mvc` 和 `AutoLot.Web` 两个项目的 `GlobalUsings.cs` 文件中添加以下全局 using 语句：

```csharp
global using AutoLot.Services.DataServices.Api;
global using AutoLot.Services.DataServices.Dal;
```

最后，在 `DataServiceConfiguration` 类中添加一个名为 `AddDataServices()` 的新公共静态方法。在此方法中，检查 `UseApi` 配置标志的值，如果设置为 `true`，则将数据服务类的 API 版本添加到服务集合中；否则使用数据访问层版本：

```csharp
public static IServiceCollection AddDataServices(
    this IServiceCollection services,
    ConfigurationManager config)
{
    if (config.GetValue<bool>("UseApi"))
    {
        services.AddScoped<ICarDataService, CarApiDataService>();
        services.AddScoped<IMakeDataService, MakeApiDataService>();
    }
    else
    {
        services.AddScoped<ICarDataService, CarDalDataService>();
        services.AddScoped<IMakeDataService, MakeDalDataService>();
    }
    return services;
}
```

在 `AutoLot.Mvc` 和 `AutoLot.Web` 项目的 `Program.cs` 顶层语句中调用新的扩展方法：

```csharp
builder.Services.AddRepositories();
builder.Services.AddDataServices(builder.Configuration);
```

## ASP.NET Core 中的选项模式

选项模式提供了一种机制，可以从配置设置中实例化类，并通过依赖注入将配置好的类注入到其他类中。这些类通过 `IOptions<T>` 的某个版本注入到另一个类中。该接口有多个版本，如表 31-6 所示。

