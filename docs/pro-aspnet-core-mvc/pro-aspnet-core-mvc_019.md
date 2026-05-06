# 创建数据库

起点是为 SportsStore 应用程序创建将在生产环境中使用的数据库。这可以作为 Visual Studio 部署过程的一部分来完成，但这类似于“先有鸡还是先有蛋”的问题，因为你在部署之前需要知道数据库的连接字符串，而部署过程正是创建数据库的过程。

> **警告**：随着 Microsoft 添加新功能和修订现有功能，Azure 门户经常发生变化。本节中的说明在编写时是准确的，但当你阅读时，所需的步骤可能已略有变化。基本方法应该仍然相同，但数据字段的名称和步骤的确切顺序可能需要一些尝试才能获得正确的结果。

最简单的方法是使用你的 Azure 账户登录[`http://portal.azure.com`](http://portal.azure.com)并手动创建数据库。登录后，选择“SQL 数据库”资源类别，然后单击“添加”按钮以创建新数据库。

对于第一个数据库，输入名称`products`。单击“配置所需设置”链接，然后单击“创建新服务器”链接。输入一个新的服务器名称——该名称在 Azure 中必须是唯一的——并选择数据库管理员用户名和密码。我输入了服务器名称`sportsstorecoredb`，管理员名称为`sportsstoreadmin`，密码为`Secret123$`。你必须使用不同的服务器名称，我建议你使用更强大的密码。为你的数据库选择一个位置，然后单击“确定”按钮关闭选项，再单击“创建”按钮创建数据库本身。Azure 将需要几分钟来执行创建过程，之后它将出现在“SQL 数据库”资源类别中。

创建另一个 SQL 服务器，这次输入名称`identity`。你可以使用刚才创建的数据库服务器，而不是创建一个新的。结果是 Azure 托管了两个 SQL Server 数据库，详细信息如表 12-1 所示。你将拥有不同的数据库服务器名称，并且——理想情况下——更好的密码。

**表 12-1. SportsStore 应用程序的 Azure 数据库**

| 数据库名称 | 服务器名称 | 管理员 | 密码 |
| --- | --- | --- | --- |
| `products` | `sportsstorecoredb` | `sportsstoreadmin` | `Secret123$` |
| `identity` | `sportsstorecoredb` | `sportsstoreadmin` | `Secret123$` |

### 打开防火墙访问以进行配置

我需要用数据库模式填充数据库，最简单的方法是通过打开 Azure 防火墙访问，以便我可以从开发机器运行 Entity Framework Core 命令。

在“SQL 数据库”资源类别中选择任一数据库，单击“工具”按钮，然后单击“在 Visual Studio 中打开”链接。现在单击“配置防火墙”链接，单击“添加客户端 IP”按钮，然后单击“保存”。这将允许你当前的 IP 地址访问数据库服务器并执行配置命令。（你可以通过单击“在 Visual Studio 中打开”按钮来检查数据库模式，该按钮将打开 Visual Studio 并使用 SQL Server 对象资源管理器检查数据库。）

### 获取连接字符串

我很快将需要新数据库的连接字符串。当你单击“SQL 数据库”资源类别中的数据库时，Azure 通过“显示数据库连接字符串”链接提供此信息。连接字符串针对不同的开发平台提供，而.NET 应用程序需要的是 ADO.NET 字符串。以下是 Azure 门户为`identity`数据库提供的连接字符串：

```
Server=tcp:sportsstorecoredb.database.windows.net,1433;Data Source=sportsstorecoredb.database.windows.net;Initial Catalog=products;Persist Security Info=False;User ID={your_username};Password={your_password};Pooling=False;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;
```

你将看到不同的配置选项，具体取决于 Azure 如何配置你的数据库。请注意，用户名和密码有占位符（我已用粗体标出），在使用连接字符串配置应用程序时必须更改这些占位符。

### 准备应用程序

在部署应用程序之前，我需要做一些基本的准备工作，使其为生产环境做好准备。在接下来的部分中，我将更改错误显示的方式，并设置数据库的生产连接字符串。

#### 创建错误控制器和视图

目前，应用程序配置为使用对开发人员友好的错误页面，当出现问题时，这些页面会提供有用的信息。这些信息不应被最终用户看到，因此我向`Controllers`文件夹添加了一个名为`ErrorController.cs`的类文件，并使用它来定义清单 12-12 中所示的简单控制器。

```
using Microsoft.AspNetCore.Mvc;
namespace SportsStore.Controllers {
    public class ErrorController : Controller {
        public ViewResult Error() => View();
    }
}
```
**清单 12-12. Controllers 文件夹中 ErrorController.cs 文件的内容**

该控制器定义了一个`Error`操作，该操作呈现默认视图。为了给控制器提供视图，我创建了`Views/Error`文件夹，添加了一个名为`Error.cshtml`的 Razor 视图文件，并应用了清单 12-13 中所示的标记。

```
@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Error</title>
</head>
<body>
    <h1>Error.</h1>
    <h2>An error occurred while processing your request.</h2>
</body>
</html>
```
**清单 12-13. Views/Error 文件夹中 Error.cshtml 文件的内容**

这种错误页面是最后的手段，最好尽可能保持简单，不要依赖共享视图、视图组件或其他丰富功能。在本例中，我禁用了共享布局，并定义了一个简单的 HTML 文档，说明发生了错误，但不提供任何有关发生了什么的信息。

#### 定义生产数据库设置



下一步是创建一个文件，用于在生产环境中为应用程序提供数据库连接字符串。我在 SportsStore 项目中添加了一个名为 `appsettings.production.json` 的新 ASP.NET 配置文件，并添加了清单 12-14 所示的内容。

**提示**

解决方案资源管理器将此文件嵌套在文件列表中的 `appsettings.json` 下，如果你稍后需要再次编辑该文件，则必须展开它。

```
{
"Data": {
"SportStoreProducts": {
"ConnectionString": "Server=tcp:sportsstorecoredb.database.windows.net,1433;Data Source=sportsstorecoredb.database.windows.net;Initial Catalog=products;Persist Security Info=False;User ID={your_username};Password={your_password};MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
},
"SportStoreIdentity": {
"ConnectionString": "Server=tcp:sportsstorecoredb.database.windows.net,1433;Data Source=sportsstorecoredb.database.windows.net;Initial Catalog=identity;Persist Security Info=False;User ID={your_username};Password={your_password};MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
}
}
}
清单 12-14.
appsettings.production.json 文件的内容
```

这个文件很难阅读，因为连接字符串不能跨多行拆分。该文件的内容复制了 `appsettings.json` 文件的连接字符串部分，但使用了 Azure 连接字符串。（请记得替换用户名和密码占位符。）

## 配置应用程序

现在我可以修改 `Startup` 类，使应用程序在生产环境中表现不同，并使用 `Error` 控制器和 Azure 连接字符串。清单 12-15 显示了我所做的更改。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
namespace SportsStore {
public class Startup {
IConfigurationRoot Configuration;
public Startup(IHostingEnvironment env) {
Configuration = new ConfigurationBuilder()
.SetBasePath(env.ContentRootPath)
.AddJsonFile("appsettings.json")
.AddJsonFile($"appsettings.{env.EnvironmentName}.json", true)
.Build();
}
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreProducts:ConnectionString"]));
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity()
.AddEntityFrameworkStores();
services.AddTransient();
services.AddScoped(sp => SessionCart.GetCart(sp));
services.AddSingleton();
services.AddTransient();
services.AddMvc();
services.AddMemoryCache();
services.AddSession();
}
public void Configure(IApplicationBuilder app,
IHostingEnvironment env, ILoggerFactory loggerFactory) {
if (env.IsDevelopment()) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
} else {
app.UseExceptionHandler("/Error");
}
app.UseStaticFiles();
app.UseSession();
app.UseIdentity();
app.UseMvc(routes => {
routes.MapRoute(name: "Error", template: "Error",
defaults: new { controller = "Error", action = "Error" });
routes.MapRoute(
name: null,
template: "{category}/Page{page:int}",
defaults: new { controller = "Product", action = "List" }
);
routes.MapRoute(
name: null,
template: "Page{page:int}",
defaults: new { controller = "Product", action = "List",
page = 1 }
);
routes.MapRoute(
name: null,
template: "{category}",
defaults: new { controller = "Product", action = "List",
page = 1 }
);
routes.MapRoute(
name: null,
template: "",
defaults: new { controller = "Product", action = "List",
page = 1 });
routes.MapRoute(name: null, template: "{controller}/{action}/{id?}");
});
SeedData.EnsurePopulated(app);
IdentitySeedData.EnsurePopulated(app);
}
}
}
清单 12-15.
在 Startup.cs 文件中配置应用程序
```

`IHostingEnvironment` 接口用于提供有关应用程序运行环境的信息，例如开发环境或生产环境。

我利用此功能加载了不同的配置文件，这些文件包含适用于开发和生产环境的正确连接字符串，并更改了用于处理请求的组件集，以便在部署应用程序时不启用特定于开发人员的功能（如 Browser Link）。有许多选项可用于在不同环境中定制应用程序的配置，我将在第 14 章中解释。

## 更新项目配置

需要对 SportsStore 的 `project.json` 文件进行一些最终调整，以确保部署应用程序的正确部分，如清单 12-16 所示。



```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    },
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.EntityFrameworkCore.SqlServer": "1.0.0",
    "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.AspNetCore.Session": "1.0.0",
    "Microsoft.Extensions.Caching.Memory": "1.0.0",
    "Microsoft.AspNetCore.Http.Extensions": "1.0.0",
    "Microsoft.AspNetCore.Identity.EntityFrameworkCore": "1.0.0"
  },
  "tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.EntityFrameworkCore.Tools": {
      "version": "1.0.0-preview2-final",
      "imports": [ "portable-net45+win8+dnxcore50", "portable-net45+win8" ]
    }
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": [ "dotnet5.6", "portable-net45+win8" ]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": {
      "System.GC.Server": true
    }
  },
  "publishOptions": {
    "include": ["wwwroot", "Views", "appsettings.json",
      "appsettings.production.json", "web.config"]
  },
  "scripts": {
    "postpublish": [ "dotnet publish-iis --publish-folder %publish:OutputPath% --framework %publish:FullTargetFramework%" ]
  }
}
```
清单 12-16. 更新 SportsStore 项目的 project.json 文件

在 `publishOptions` 部分新增的内容包含了部署过程中项目的关键部分，包括 Razor 视图和包含生产数据库连接字符串的配置文件。

## 应用数据库迁移

为了使用应用程序所需的架构设置数据库，请打开包管理器控制台并运行以下命令：

```
Update-Database -Context ApplicationDbContext -Environment Production
Update-Database -Context AppIdentityDbContext -Environment Production
```

`-Environment` 选项指定用于获取数据库连接字符串的托管环境。如果这些命令不起作用，请确保已按照本章前面的描述配置 Azure 防火墙以允许访问你的开发机器。

## 部署应用程序

要部署应用程序，请在解决方案资源管理器中右键单击 SportsStore 项目（是项目，不是解决方案），然后从弹出菜单中选择“发布”。Visual Studio 将为你提供发布方法的选择，如图 12-2 所示。

![A338050_6_En_12_Fig2_HTML.jpg](img/A338050_6_En_12_Fig2_HTML.jpg)

图 12-2. 选择发布方法

选择“Microsoft Azure 应用服务”选项。系统将提示你提供 Azure 账户凭据。单击“新建”按钮，如图 12-3 所示。

![A338050_6_En_12_Fig3_HTML.jpg](img/A338050_6_En_12_Fig3_HTML.jpg)

图 12-3. 创建新的 Azure 应用服务

下一个对话框窗口要求你配置 Azure Web 应用程序设置，如图 12-4 所示。为你的应用程序选择一个名称，该名称在 Azure 中必须是唯一的，因为默认情况下所有应用程序共享一个公共域名。我选择了 `sportsstorecore`，这意味着我的应用程序部署将在 [`http://sportsstorecore.azurewebsites.com`](http://sportsstorecore.azurewebsites.com) 上可用。

![A338050_6_En_12_Fig4_HTML.jpg](img/A338050_6_En_12_Fig4_HTML.jpg)

图 12-4. 配置应用服务

接下来，选择一个资源组或从下拉列表中选择一个。资源组用于对为应用程序创建的云资产进行分类，对于管理不同应用程序的大型部署非常有用。在此示例中，我创建了一个名为 `SportsStore` 的资源组。

你还必须创建一个服务计划。单击“新建”按钮，输入名称，选择一个区域，并选择用于托管应用程序的类别，如图 12-5 所示。我指定了一个名为 `SportsStoreCorePlan` 的计划，位于美国东部区域，并使用免费大小选项。

![A338050_6_En_12_Fig5_HTML.jpg](img/A338050_6_En_12_Fig5_HTML.jpg)

图 12-5. 选择应用服务计划

单击“确定”按钮选择服务计划选项，然后单击“创建”按钮继续部署过程。当 Visual Studio 完成部署设置后，你将看到如图 12-6 所示的发布屏幕。

![A338050_6_En_12_Fig6_HTML.jpg](img/A338050_6_En_12_Fig6_HTML.jpg)

图 12-6. 准备发布应用程序

最后一步是单击“发布”按钮。Visual Studio 将启动发布过程并将应用程序部署到 Azure 云中。这个过程可能需要一些时间，因为首次部署项目需要传输大量文件；后续更新会更快，因为只会上传新文件和更改过的文件。

发布过程完成后，Azure 将启动应用程序，Visual Studio 将打开一个浏览器窗口指向托管 URL，如图 12-7 所示。

![A338050_6_En_12_Fig7_HTML.jpg](img/A338050_6_En_12_Fig7_HTML.jpg)

图 12-7. 已部署的应用程序

