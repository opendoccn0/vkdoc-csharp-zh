# `AddVersionedApiExplorer()` 扩展方法

`AddVersionedApiExplorer()` 扩展方法接受一个 `Action<ApiExlorerOptions>` 委托，用于设置资源管理器的选项。表 32-4 列出了 `ApiExplorerOptions` 的属性：

**表 32-4.** `APIExplorerOptions` 的部分属性

| 选项 | 含义 |
|------|------|
| `GroupNameFormat` | 获取或设置用于根据 API 版本创建组名称的格式。默认值为 `null`。 |
| `SubstitutionFormat` | 获取或设置用于格式化路由模板中替换的 API 版本的格式。默认值为 `"VVV"`，用于格式化主版本和可选次版本。 |
| `SubstitueApiVersionInUrl` | 获取或设置一个值，指示是否应在路由模板中替换 API 版本参数。默认值为 `false`。 |
| `DefaultApiVersionParameterDescription` | 获取或设置用于 API 版本参数的默认描述。默认值为 `"The requested API version"`。 |
| `AddApiVersionParametersWhenVersionNeutral` | 获取或设置一个值，指示当 API 为版本中立时是否添加 API 版本参数。默认值为 `false`。 |
| `DefaultApiVersion` | 获取或设置当请求未指定版本信息时的默认版本。默认值为 `ApiVersion.Default (1.0)`。 |
| `AssumeDefaultVersionWhenUnspecified` | 获取或设置一个值，指示当客户端未提供服务 API 版本时是否假定使用默认版本。默认值派生自 `ApiVersioningOptions` 中同名的属性。 |
| `ApiVersionParameterSource` | 获取或设置用于定义 API 版本参数的来源。 |

在 `ApiVersionConfiguration` 类的 `AddAutoLotApiVersionConfiguration()` 方法中添加对 `AddVersionedApiExplorer()` 方法的调用。以下代码设置了默认版本，如果客户端未提供版本则使用默认版本，将报告的版本格式设置为 `"v'Major.Minor-Status"`，并启用了 URL 中的版本替换：

```csharp
public static IServiceCollection AddAutoLotApiVersionConfiguration(
    this IServiceCollection services, ApiVersion defaultVersion = null)
{
    //为简洁起见省略了部分代码
    // 添加版本化 API 资源管理器，同时添加 IApiVersionDescriptionProvider 服务
    services.AddVersionedApiExplorer(
        options =>
        {
            options.DefaultApiVersion = defaultVersion;
            options.AssumeDefaultVersionWhenUnspecified = true;
            // 注意：指定的格式代码将版本格式化为 "'v'主版本[.次版本][-状态]"
            options.GroupNameFormat = "'v'VVV";
            // 注意：仅当通过 URL 段进行版本控制时才需要此选项。SubstitutionFormat
            // 也可用于控制路由模板中 API 版本的格式
            options.SubstituteApiVersionInUrl = true;
        });
}
```

## 更新 Swagger/OpenAPI 设置

Swagger（也称为 OpenAPI）是用于记录 RESTful API 的开放标准。将 Swagger 添加到 ASP.NET Core API 的两个主要开源库是 Swashbuckle 和 NSwag。自 ASP.NET Core 5 起，Swashbuckle 已作为新项目模板的一部分包含在内（尽管实现非常基础）。Swashbuckle 会为您的应用程序生成一个 `swagger.json` 文档，其中包含站点、每个端点以及端点中涉及的任何对象的信息。

Swashbuckle 还提供了一个名为 Swagger UI 的交互式 UI，用于呈现 `swagger.json` 文件的内容，正如您在之前的示例中已经使用过的那样。通过将额外的应用程序文档添加到生成的 `swagger.json` 文件中，可以增强此体验。

首先，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using Microsoft.Extensions.Options;
global using Microsoft.OpenApi.Any;
global using Microsoft.OpenApi.Models;
global using Swashbuckle.AspNetCore.Annotations;
global using Swashbuckle.AspNetCore.SwaggerGen;
global using System.Reflection;
global using System.Text.Json;
```

## 添加 XML 文档文件

.NET 可以通过检查方法签名从您的项目生成 XML 文档文件，



##### 排版后的文本

以及包含在三斜线（`///`）注释中的开发者编写的方法文档。你必须选择启用此文件的生成。

要使用 Visual Studio 启用 XML 文档文件的创建，请右键单击 `AutoLot.Api` 项目并打开“属性”窗口。在左侧栏中选择“生成/输出”，勾选“XML 文档文件”复选框，并输入 `AutoLot.Api.xml` 作为文件名，如图 32-3 所示。

![](img/index-1464_1.png)

**图 32-3.** 添加 XML 文档文件并抑制 1591 警告

此外，在“抑制警告”文本框中输入 `1591`，如图 32-4 所示。此设置会关闭针对没有三斜线 XML 注释的方法的编译器警告。

![](img/index-1465_1.png)

**图 32-4.** 添加 XML 文档文件并抑制 1591 警告

> **注意** `1701` 和 `1702` 警告是经典 .NET 早期遗留的警告，由 .NET Core 编译器暴露出来。

更新设置后，会对项目文件进行以下更改（以粗体显示）：

```
<PropertyGroup>
  <TargetFramework>net6.0</TargetFramework>
  <Nullable>disable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
  <GenerateDocumentationFile>True</GenerateDocumentationFile>
  <DocumentationFile>AutoLot.Api.xml</DocumentationFile>
</PropertyGroup>
<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
  <NoWarn>1701;1702;1591</NoWarn>
</PropertyGroup>
<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
  <NoWarn>1701;1702;1591</NoWarn>
</PropertyGroup>
```

同样的过程可以直接在项目文件中以更简洁的格式完成：

```
<PropertyGroup>
  <DocumentationFile>AutoLot.Api.xml</DocumentationFile>
  <NoWarn>1701;1702;1591;1573</NoWarn>
</PropertyGroup>
```

项目生成后，生成的文件将创建在项目的根目录中。最后，将生成的 XML 文件设置为始终复制到输出目录。

```
<ItemGroup>
  <None Update="AutoLot.Api.xml">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

要添加将包含在文档文件中的自定义注释，请向 `ValuesController` 的 `Get()` 方法添加三斜线（`///`）注释，如下所示：

```
/// <summary>
/// 这是一个返回 JSON 的示例 Get 方法
/// </summary>
/// <remarks>这是返回 JSON 的几个示例之一：
/// <pre>
/// [
///   "value1",
///   "value2"
/// ]
/// </pre>
/// </remarks>
/// <returns>字符串列表</returns>
[HttpGet]
public IActionResult Get()
{
    return Ok(new string[] { "value1", "value2" });
}
```

当你生成项目时，会在项目根目录中创建一个名为 `AutoLot.Api.xml` 的新文件。打开该文件即可看到你刚刚添加的注释。

```
<?xml version="1.0"?>
<doc>
  <assembly>
    <name>AutoLot.Api</name>
  </assembly>
  <members>
    <member name="M:AutoLot.Api.Controllers.ValuesController.Get">
      <summary>
        这是一个返回 JSON 的示例 Get 方法
      </summary>
      <remarks>这是返回 JSON 的几个示例之一：
        <pre>
          [
            "value1",
            "value2"
          ]
        </pre>
      </remarks>
      <returns>字符串列表</returns>
    </member>
  </members>
</doc>
```

> **注意** 使用 Visual Studio 时，如果在类或方法定义前输入三个反斜杠，Visual Studio 会自动为你生成初始的 XML 注释。

这些 XML 注释稍后将合并到生成的 `swagger.json` 文件中。

## 应用程序的 Swagger 设置

Swagger 页面有几个可自定义的设置，例如标题、描述和联系信息。这些信息不会硬编码在应用程序中，而是使用选项模式使其可配置。



首先，在 `AutoLot.Api` 项目的根目录下创建一个名为 `Swagger` 的新文件夹。在此文件夹中，再创建一个名为 `Models` 的文件夹。在 `Models` 文件夹中，创建一个名为 `SwaggerVersionDescription.cs` 的新类，并将该类更新为以下内容：

```csharp
namespace AutoLot.Api.Swagger.Models;

public class SwaggerVersionDescription
{
    public int MajorVersion { get; set; }
    public int MinorVersion { get; set; }
    public string Status {get;set;}
    public string Description { get; set; }
}
```

接下来，创建另一个名为 `SwaggerApplicationSettings.cs` 的类，并将其更新为以下内容：

```csharp
namespace AutoLot.Api.Swagger.Models;

public class SwaggerApplicationSettings
{
    public string Title { get; set; }
    public List<SwaggerVersionDescription> Descriptions { get; set; } = new List<SwaggerVersionDescription>();
    public string ContactName { get; set; }
    public string ContactEmail {get; set; }
}
```

由于这些设置在不同环境之间不会改变，因此将它们添加到 `appsettings.json` 文件中：

```json
{
  "AllowedHosts": "*",
  "SwaggerApplicationSettings": {
    "Title": "AutoLot APIs",
    "Descriptions": [
      {
        "MajorVersion": 0,
        "MinorVersion": 0,
        "Status": "",
        "Description": "无法获取版本描述。"
      },
      {
        "MajorVersion": 0,
        "MinorVersion": 5,
        "Status": "",
        "Description": "已弃用的版本 0.5"
      },
      {
        "MajorVersion": 1,
        "MinorVersion": 0,
        "Status": "",
        "Description": "版本 1.0"
      },
      {
        "MajorVersion": 2,
        "MinorVersion": 0,
        "Status": "",
        "Description": "版本 2.0"
      },
      {
        "MajorVersion": 2,
        "MinorVersion": 0,
        "Status": "Beta",
        "Description": "版本 2.0-Beta"
      }
    ],
    "ContactName": "Phil Japikse",
    "ContactEmail": "blog@skimedic.com"
  }
}
```

更新 `GlobalUsings.cs` 文件以包含新的命名空间：

```csharp
global using AutoLot.Api.Swagger;
global using AutoLot.Api.Swagger.Models;
```

遵循使用扩展方法注册服务的模式，在 `Swagger` 文件夹中创建一个名为 `SwaggerConfiguration` 的新公共静态类。接下来，添加一个名为 `AddAndConfigureSwagger()` 的新公共静态扩展方法，该方法扩展 `IServiceCollection`，接受 `IConfiguration` 实例、生成的 `AutoLot.Api.xml` 文件的路径和名称，以及一个用于启用/禁用 Swagger UI 中安全功能的 `bool` 参数：

```csharp
namespace AutoLot.Api.Swagger;

public static class SwaggerConfiguration
{
    public static void AddAndConfigureSwagger(
        this IServiceCollection services,
        IConfiguration config,
        string xmlPathAndFile,
        bool addBasicSecurity)
    {
        //实现代码写在这里
    }
}
```

现在扩展方法已设置好，使用 Options 模式注册设置：

```csharp
public static void AddAndConfigureSwagger(
    this IServiceCollection services,
    IConfiguration config,
    string xmlPathAndFile,
    bool addBasicSecurity)
{
    services.Configure<SwaggerApplicationSettings>(
        config.GetSection(nameof(SwaggerApplicationSettings)));
}
```

最后，在 `Program.cs` 文件中，在调用 `AddSwaggerGen()` 之前调用该扩展方法：

```csharp
builder.Services.AddAndConfigureSwagger(
    builder.Configuration,
    Path.Combine(AppContext.BaseDirectory, $"{Assembly.GetExecutingAssembly().GetName().Name}.xml"),
    true);

builder.Services.AddSwaggerGen();
```

## SwaggerDefaultValues 操作过滤器

当 API 进行版本控制时（如本例所示），默认 ASP.NET Core RESTful 服务模板附带的 Swagger 代码并未设置为处理版本。幸运的是，微软的好心人在 DotNet GitHub 网站上提供了解决方案（请参阅注释中的链接）。

> **注意** `SwaggerDefaultValues.cs` 和 `ConfigureSwaggerOptions.cs` 类的原始版本来自 DotNet GitHub 网站的版本控制示例，位于[此处](https://github.com/dotnet/aspnet-api-versioning/blob/master/samples/aspnetcore/SwaggerSample/SwaggerDefaultValues.cs)。



[com/dotnet/aspnet-api-versioning/blob/master/samples/aspnetcore/SwaggerSample/](https://github.com/dotnet/aspnet-api-versioning/blob/master/samples/aspnetcore/SwaggerSample/SwaggerDefaultValues.cs)

[SwaggerDefaultValues.cs](https://github.com/dotnet/aspnet-api-versioning/blob/master/samples/aspnetcore/SwaggerSample/SwaggerDefaultValues.cs)

