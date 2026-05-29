# 本应用程序将使用 AutoMapper NuGet 包来转换模型类并移除相关实例，就像你在第 30 章中对 Web API 2.2 项目所做的那样。要安装它，请点击 NuGet 包管理器屏幕左上角的“浏览”菜单项，在搜索框中输入 `AutoMapper`，然后安装该包。

## 运行和部署服务应用程序

与 ASP.NET Core Web 应用程序一样，ASP.NET Core 服务应用程序可以使用 Visual Studio（通过 IIS 或 Kestrel）和命令行（通过 Kestrel）来运行。所有选项均由 `launchsettings.json` 文件中的设置控制。

ASP.NET Core 服务应用程序也具有与 ASP.NET Core Web 应用程序相同的部署选项。

## ASP.NET Core 服务中的变化

与 ASP.NET Web API 2.2 相比，ASP.NET Core 服务应用程序有两个潜在的重大变化。第一个是操作方法返回的 JSON 格式，第二个是对 HTTP 动词的显式路由要求。

### 返回的 JSON 格式

早期版本的 ASP.NET Web API 返回的 JSON 采用 Pascal 大小写格式。Pascal 大小写格式中，首字母大写，并且每个后续分隔符字符也大写。这是公共 .NET 属性的标准大小写方案。例如，以下类的属性 `FirstName` 和 `JobTitle` 采用 Pascal 大小写：

```csharp
public class Customer
{
    public string FirstName { get; set; }
    public string JobTitle { get; set; }
}
```

当此类的一个实例在 Web API 2.2 中以 JSON 格式返回时，其格式如下：

```json
{"FirstName":"Bob","JobTitle":"Boss"}
```

ASP.NET Core 加入了互联网上几乎其他所有服务的行列，现在以驼峰大小写格式（首字母小写，每个后续分隔符字符大写）返回数据。如果从 ASP.NET Core 服务返回相同的数据，其格式如下：

```json
{"firstName":"Bob","jobTitle":"Boss"}
```

你可能会问：“这有什么大不了的？” 在完全使用 Microsoft 技术栈的世界里，这确实没什么大不了的。但是，如果你的 RESTful 服务正在向关心大小写的框架提供数据，那么这一变化可能（并且将会）破坏你的应用程序。好消息是，你可以将服务配置为像 Web API 2.2 那样工作。

在 `AutoLotAPI_Core2` 应用程序中打开 `Startup.cs`，并在文件顶部添加以下 `using` 语句：

```csharp
using Newtonsoft.Json.Serialization;
```

接下来，导航到 `ConfigureServices()` 方法，并将 `services.AddMvc()` 行更新为以下内容：

```csharp
services.AddMvc()
    .AddJsonOptions(options =>
    {
        //恢复为 Pascal 大小写以处理 JSON
        options.SerializerSettings.ContractResolver = new DefaultContractResolver();
    });
```

现在，你的服务返回的 JSON 将采用 Pascal 大小写格式。

### HTTP 动词的显式路由

ASP.NET Web API 2.2 允许你在方法名称以 GET、Put、Delete 或 Post 开头时，不指定该方法的 HTTP 动词。正如我在第 30 章中提到的，对于 Web API 项目来说，依赖这种约定通常被认为是一个坏主意，并且在 ASP.NET Core 中已被移除。

如果操作方法没有指定 HTTP 动词，则将使用 HTTP Get 来调用它。

## 控制 ASP.NET Core 中的模型绑定

ASP.NET Core 中的模型绑定，与 MVC 5 和 Web API 2.2 中的模型绑定一样，会首先在提交的表单（如果有）中查找数据，然后在路由数据中查找，最后在查询字符串参数中查找。这可以通过操作方法参数上的属性来控制，如表 34-1 所列。

**表 34-1.** ASP.NET Core 2.0 模板

| 属性 | 含义 |
| --- | --- |
| `BindingRequired` | 如果无法进行绑定，则会添加模型状态错误。 |
| `BindNever` | 告知模型绑定器永远不要绑定到此参数。 |
| `FromHeader` | |
| `FromQuery` | |
| `FromRoute` | |