# 使用配置文件配置应用程序

虽然可以将 .NET 应用程序所需的所有信息保存在源代码中，但在大多数重要的应用程序中，能够在运行时更改某些值至关重要。一种常见的选择是使用随应用程序可执行文件一起提供（或部署）的一个或多个配置文件。

.NET Framework 主要依赖名为 `app.config`（或 ASP.NET 应用程序的 `web.config`）的 XML 文件进行配置。虽然仍可使用基于 XML 的配置文件，但配置 .NET 应用程序最常用的方法是使用 JavaScript 对象表示法 (JSON) 文件。

> **注意：** 如果你不熟悉 JSON，它是一种名称-值对格式，每个对象都用花括号括起来。值也可以是使用相同名称-值对格式的对象。第 20 章将深入介绍如何处理 JSON 文件。

为了说明这个过程，创建一个名为 `FunWithConfiguration` 的新 .NET 控制台应用程序，并向项目添加以下包引用：

```
dotnet new console -lang c# -n FunWithConfiguration -o .\FunWithConfiguration -f net6.0
dotnet add FunWithConfiguration package Microsoft.Extensions.Configuration
dotnet add FunWithConfiguration package Microsoft.Extensions.Configuration.Binder
dotnet add FunWithConfiguration package Microsoft.Extensions.Configuration.Json
```

这会将配置子系统、基于 JSON 文件的 .NET 配置子系统以及配置的绑定扩展的引用添加到你的项目中。首先，在项目中添加一个名为 `appsettings.json` 的新 JSON 文件。更新项目文件，确保在构建项目时该文件始终被复制到输出目录。

```xml
<ItemGroup>
  <None Update="appsettings.json">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

最后，更新 `appsettings.json` 文件以匹配以下内容：

```json
{
  "CarName": "Suzy"
}
```

将配置添加到应用程序的最后一步是读取配置文件并获取 `CarName` 值。将 `Program.cs` 文件更新为以下内容：

```csharp
using Microsoft.Extensions.Configuration;

IConfiguration config = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json", true, true)
    .Build();
```



