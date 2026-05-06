# 应用程序配置

此文件与 `AutoLot.Mvc` 应用程序的初始文件相比，仅存在三处差异。

与添加对带视图的控制器的支持不同，这里通过调用 `AddRazorPages()` 来添加对 Razor 页面的支持，通过调用 `MapRazorPages()` 方法来添加 Razor 页面的路由，并且没有配置默认路由。

早期版本的 ASP.NET 使用 `web.config` 文件来配置服务和应用程序，开发者通过 `System.Configuration` 类访问配置设置。当然，站点的*所有*配置设置（不仅仅是特定于应用程序的设置）都被塞进了 `web.config` 文件中，使其成为一个（可能）复杂混乱的文件。

ASP.NET Core 采用了第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章首次引入的基于 .NET JSON 的新配置系统。

提醒一下，它基于保存配置设置的简单 JSON 文件。默认的配置文件是 `appsettings.json` 文件。`appsettings.json` 文件的初始版本（由 ASP.NET Core Web 应用程序和 API 服务模板创建）仅包含日志记录的配置信息，并允许所有主机（例如 `https://localhost:xxxx`）绑定到该应用程序：

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

该模板还会创建一个 `appsettings.Development.json` 文件。配置系统与运行时环境感知协同工作，根据运行时环境加载额外的配置文件。这是通过指示配置系统在加载 `appSettings.json` 文件之后，再加载一个名为 `appsettings.{environmentname}.json` 的文件来实现的。在开发环境下运行时，`appsettings.Development.json` 文件会在初始设置文件之后加载。如果环境是 Staging，则会加载 `appsettings.Staging.json` 文件，以此类推。需要注意的是，当加载多个文件时，任何在两个文件中都出现的设置都会被最后加载的文件覆盖；它们不是累加的。

对于每个 Web 应用程序项目，将以下连接字符串信息（根据第 [23](https://doi.org/10.1007/978-1-4842-7869-7_23) 章更新实际的连接字符串以匹配你的环境）添加到 `appsettings.Development.json` 文件中：

```json
{
  "ConnectionStrings": {
    "AutoLot": "Server=.,5433;Database=AutoLot;User ID=sa;Password=P@ssw0rd;"
  }
}
```

> **注意：** JSON 中的每一项都必须用逗号分隔。当你添加 `ConnectionStrings` 项时，请确保在你添加的项前面的花括号后添加一个逗号。

接下来，将每个 `appsettings.Development.json` 文件复制到一个名为 `appsettings.Production.json` 的新文件中，并放入每个 Web 应用程序项目中。将连接字符串条目更新为以下内容：

```json
{
  "ConnectionStrings": {
    "AutoLot": "It’s a secret"
  }
}
```

这展示了新配置系统的部分强大功能。开发者无法访问机密的生成环境信息（如连接字符串），只能访问非机密信息，但所有内容仍然可以检入源代码管理。

> **注意：** 在使用此模式的生成环境中，机密信息通常会被令牌化。构建和发布过程会用生成环境信息替换这些令牌。

所有配置值都可以通过 `IConfiguration` 的实例访问，该实例可通过 ASP.NET Core 依赖注入系统获得。在构建 Web 应用程序之前的顶层语句中，可以通过 `WebApplicationBuilder` 获取配置，如下所示：

```csharp
var config = builder.Configuration;
```

构建 Web 应用程序之后，可以从 `WebApplication` 实例获取 `IConfiguration` 实例：

```csharp
var config = app.Configuration;
```

可以使用第 [16](https://doi.org/10.1007/978-1-4842-7869-7_16) 章介绍的传统方法来访问设置。还有一个获取应用程序连接字符串的快捷方式：

```csharp
config.GetConnectionString("AutoLot")
```

其他配置功能，包括 Options 模式，将在本章后面讨论。

