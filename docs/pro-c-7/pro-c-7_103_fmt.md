# 内置标签助手

前面的 HTML 和标签助手产生的输出与 HTML 助手示例相同，但可读性更强，尤其对于可能不熟悉 C# 或 HTML 助手的设计师而言。

有许多内置的标签助手，它们被设计用来替代各自的 HTML 助手。然而，并非所有 HTML 助手都有对应的标签助手。表 33-3 列出了可用的标签助手、它们对应的 HTML 助手以及可用的属性。除了已经讨论过的 `label` 标签助手之外，每个标签助手将在后续章节中解释。

**表 33-3. 内置标签助手**

| 标签助手 | HTML 助手 | 可用属性 |
| --- | --- | --- |
| `Form` | `Html.BeginForm`<br>`Html.BeginRouteForm`<br>`Html.AntiForgeryToken` | `asp-route`：用于命名路由（不能与 `controller` 或 `action` 属性一起使用）。<br>`asp-antiforgery`：设置是否应添加防伪造令牌（默认为 `true`）。<br>`asp-area`：设置区域名称。<br>`asp-controller`：设置控制器。<br>`asp-action`：设置操作。<br>`asp-route-<ParameterName>`：向路由添加参数（例如，`asp-route-id="1"`）。<br>`asp-all-route-data`：用于额外路由值的字典。<br>**注意**：此标签助手会自动添加 `antiforgery` 令牌，除非使用 `asp-antiforgery` 标签助手明确关闭。 |
| `Anchor` | `Html.ActionLink` | `asp-route`：用于命名路由（不能与 `controller` 或 `action` 属性一起使用）。<br>`asp-area`：设置区域名称。<br>`asp-controller`：定义控制器。<br>`asp-action`：定义操作。<br>`asp-protocol`：定义 HTTP 或 HTTPS。<br>`asp-fragment`：定义 URL 片段。<br>`asp-host`：设置主机名。<br>`asp-route-<ParameterName>`：向路由添加参数（例如，`asp-route-id="1"`）。<br>`asp-all-route-data`：用于额外路由值的字典。 |
| `Input` | `Html.TextBox/TextBoxFor`<br>`Html.Editor/EditorFor` | `asp-for`：一个模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。`id` 和 `name` 属性是自动生成的。任何 HTML5 `data-val` 属性都是自动生成的。 |
| `TextArea` | `Html.TextAreaFor` | `asp-for`：一个模型属性。可以导航模型（`Customer.Address.Description`）并使用表达式（`asp-for="@localVariable"`）。`id` 和 `name` 属性是自动生成的。任何 HTML5 `data-val` 属性都是自动生成的。 |
| `Label` | `Html.LabelFor` | `asp-for`：一个模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。 |
| `Select` | `Html.DropDownListFor`<br>`Html.ListBoxFor` | `asp-for`：一个模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。<br>`asp-items`：指定 `options` 元素。<br>自动生成 `selected="selected"` 属性。<br>`id` 和 `name` 属性是自动生成的。<br>任何 HTML5 `data-val` 属性都是自动生成的。 |
| `Validation Message (Span)` | `Html.ValidationMessageFor` | `asp-validation-for`：一个模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。<br>将 `data-valmsg-for` 属性添加到 `span`。 |
| `Validation Summary (Div)` | `Html.ValidationSummaryFor` | `asp-validation-summary`：选择 `All`、`ModelOnly` 或 `None` 之一。<br>将 `data-valmsg-summary` 属性添加到 `div`。 |
| `Link` | `N/A` | `asp-append-version`：将版本附加到文件名。<br>`asp-fallback-href`：如果主要文件不可用，则使用的备用文件，通常与 CDN 源一起使用。<br>`asp-fallback-href-include`：在备用时包含的全局文件列表。<br>`asp-fallback-href-exclude`：在备用时排除的全局文件列表。<br>`asp-fallback-test-*`：用于备用测试的属性。包括 `class`、`property` 和 `value`。<br>`asp-href-include`：要包含的全局文件模式。<br>`asp-href-exclude`：要排除的文件的通配符模式。 |
| `Script` | `N/A` | `asp-append-version`：向文件名追加版本号。<br>`asp-fallback-src`：当主要源不可用时使用的备用文件，通常与 CDN 源一起使用。<br>`asp-fallback-src-include`：在回退时要包含的文件的通配符列表。<br>`asp-fallback-src-exclude`：在回退时要排除的文件的通配符列表。<br>`asp-fallback-test`：在回退测试中使用的脚本方法。<br>`asp-src-include`：要包含的文件的通配符模式。<br>`asp-src-exclude`：要排除的文件的通配符模式。 |
| `Image` | `N/A` | `asp-append-version`：向文件名追加版本号。 |
| `Environment` | `N/A` | `name`：`Development`、`Staging` 或 `Production` 之一。 |

除了提供的大量内置标签帮助器之外，还可以创建自定义标签帮助器，这将在内置标签帮助器之后讨论。

## Form 标签帮助器

Form 标签帮助器替代了 `Html.BeginForm` 和 `Html.BeginRouteForm` HTML 帮助器。与 HTML 帮助器版本相比，Form 标签帮助器的一个优势是，所有 Form 标签帮助器默认都包含防伪令牌。

例如，要创建一个表单，该表单提交到 `InventoryController` 上 `Edit` 操作的 HTTP POST 版本，并带有一个参数（`id`），请使用以下代码：

与其对应的 `HTML.BeginForm` 类似，可以省略默认值。假设 Edit 页面的路由是 `\Inventory\Edit\5`，并且 `HttpPost` 也应指向同一路由，则 form 标签可以这样编写：

请注意，必须至少包含一个标签帮助器，ASP.NET Core 才会将其视为 MVC 表单。这会为视图生成以下 HTML：

## Anchor 标签帮助器

Anchor 标签帮助器替代了 `Html.ActionLink` HTML 帮助器。例如，要创建一个编辑项目的链接，请使用以下代码：

```
编辑
```

标签帮助器使用 `InventoryController`、`Edit` 操作方法以及 `Id` 的当前值，从路由表生成 URL。如你所料，锚点标签文本是“编辑”。生成的 URL 如下所示：

```
编辑
```

## Input 标签帮助器

Input 标签帮助器是功能最丰富的标签帮助器。除了自动生成 HTML `id` 和 `name` 属性以及任何 HTML5 `data-val` 验证属性外，该标签帮助器还会根据目标属性的数据类型构建适当的 HTML 标记。表 33-4 列出了根据属性的 .NET 类型创建的 HTML 类型。

**表 33-4.** 使用 Input 标签帮助器从 .NET 类型生成的 HTML 类型

| .NET 类型 | 生成的 HTML 类型 |
| --- | --- |
| `Bool` | `type="checkbox"` |
| `String` | `type="text"` |

## Input 标签帮助器

| `DateTime` | `type="datetime"` |
| --- | --- |
| `Byte, Int, Single, Double` | `type="number"` |

此外，`Input` 标签帮助器会根据数据注释添加 HTML5 类型属性。表 33-5 列出了一些最常见的注释及其生成的 HTML5 类型属性。

表 33-5. 从 .NET 数据注释生成的 HTML5 类型属性

| .NET 数据注释 | 生成的 HTML5 类型属性 |
| --- | --- |
| `EmailAddress` | `type="email"` |
| `Url` | `type="url"` |
| `HiddenInput` | `type="hidden"` |
| `Phone` | `type="tel"` |
| `DataType(DataType.Password)` | `type="password"` |
| `DataType(DataType.Date)` | `type="date"` |
| `DataType(DataType.Time)` | `type="time"` |

例如，要显示一个用于编辑汽车 `Make` 值的文本框，请输入以下内容：

```
```

假设 `Make` 字段的值为 BMW，则会生成以下 HTML：

```
```

`id`、`name`、`value` 和 `data-val` 属性都会自动添加。

## TextArea 标签帮助器

`TextArea` 标签帮助器会自动添加 `id` 和 `name` 属性，以及为该属性定义的任何 HTML5 验证标签。例如，以下代码行为 `Description` 属性创建了一个 `textarea` 标签：

```
```

生成的标记如下：

```
这是显示在文本区域控件中的文本
```

## Select 标签助手

`select` 标签助手根据模型属性和集合生成输入 `select` 标签。与其他输入标签助手一样，`id` 和 `name` 会被添加到标记中，同时也会添加任何 HTML5 `data-val` 属性。如果模型属性值与某个选择列表项的值匹配，则该选项会被添加 `selected` 属性到标记中。

例如，有一个模型，它包含一个名为 `Country` 的属性和一个名为 `Countries` 的 `SelectList`，列表定义如下：

```
public List<SelectListItem> Countries { get; } = new List<SelectListItem>
{
    new SelectListItem { Value = "MX", Text = "Mexico" },
    new SelectListItem { Value = "CA", Text = "Canada" },
    new SelectListItem { Value = "US", Text = "USA"  },
};
```

以下标记将渲染带有相应选项的 `select` 标签：

```
<select asp-for="Country" asp-items="Model.Countries"></select>
```

如果 `Country` 属性的值设置为 `CA`，则以下完整标记将输出到视图中：

```
<select id="Country" name="Country">
    <option value="MX">Mexico</option>
    <option selected="selected" value="CA">Canada</option>
    <option value="US">USA</option>
</select>
```

这只是 `select` 标签助手的冰山一角。更多信息，请参考文档 [`https://docs.microsoft.com/en-us/aspnet/core/mvc/views/working-with-forms#the-select-tag-helper`](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/working-with-forms#the-select-tag-helper)。

## 验证标签助手

验证消息和验证摘要标签助手与 `Html.ValidationMessageFor` 和 `Html.ValidationSummaryFor` HTML 助手非常相似。前者应用于模型中特定属性的 `span` HTML 标签，后者应用于 `div` 标签，代表整个模型。验证摘要标签助手具有 `All` 错误、`ModelOnly`（排除模型属性上的错误）或 `None` 选项。

以下代码为模型的 `Make` 属性添加了一个验证消息标签助手：

```
<span asp-validation-for="Make"></span>
```

如果 `Make` 属性存在错误，输出将类似于：

```
<span class="field-validation-error" data-valmsg-for="Make" data-valmsg-replace="true">字段 Make 必须是最大长度为 50 的字符串。</span>
```

验证和模型绑定的工作方式与 ASP.NET MVC 5 和 ASP.NET Web API 2.2 相同。

## 链接和脚本标签助手

链接和脚本标签助手用于改善用户体验。`asp-append-version` 会向 `href` 添加所引用文件的哈希值，以便在文件更改时使浏览器缓存失效。即使文件的实际名称没有改变，这也会强制重新加载。以下是 `asp-append-version` 属性的示例：

```
<link rel="stylesheet" href="~/css/site.min.css" asp-append-version="true" />
```

渲染后的代码如下：

进入`/css/site.min.css`目录，找到`site.min.css`。

```csharp
```

# ASP.NET Core 应用程序配置与启动

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        BuildWebHost(args).Run();
    }

    public static IWebHost BuildWebHost(string[] args) =>
        WebHost.CreateDefaultBuilder(args)
            .UseStartup()
            .Build();
}
```

`CreateDefaultBuilder()`方法将常规设置压缩为一次方法调用。此方法由以下代码支持：

```csharp
return new WebHostBuilder()
    .UseKestrel()
    .UseContentRoot(Directory.GetCurrentDirectory())
    .ConfigureAppConfiguration(
        (Action) ((hostingContext, config) =>
        {
            IHostingEnvironment hostingEnvironment = hostingContext.HostingEnvironment;
            config.AddJsonFile("appsettings.json", true, true).AddJsonFile(
                string.Format("appsettings.{0}.json",
                    (object) hostingEnvironment.EnvironmentName), true, true);
            if (hostingEnvironment.IsDevelopment())
            {
                Assembly assembly = Assembly.Load(new AssemblyName(hostingEnvironment.ApplicationName));
                if (assembly != (Assembly) null)
                    config.AddUserSecrets(assembly, true);
            }
            config.AddEnvironmentVariables();
            if (args == null)
                return;
            config.AddCommandLine(args);
        }))
        .ConfigureLogging((Action) ((hostingContext, logging) =>
        {
            logging.AddConfiguration((IConfiguration) hostingContext.Configuration.GetSection("Logging"));
            logging.AddConsole();
            logging.AddDebug();
        }))
        .UseIISIntegration()
        .UseDefaultServiceProvider((Action)
            ((context, options) => options.ValidateScopes = context.HostingEnvironment.IsDevelopment()));
```

上述代码展示了 ASP.NET Core 的模块化及其服务的可选加入特性。在创建`WebHostBuilder`的新实例后，代码仅启用了应用程序所需的功能。启用了 Kestrel Web 服务器，并将内容根目录设置为项目目录。下一个代码块配置了应用程序，并演示了如何根据当前执行环境使用不同的 JSON 文件。

> `注意`
> 这与之前版本的 ASP.NET Core 有所不同，之前所有配置代码都在`Startup.cs`类中处理，而不是在`Main`中。现在将其移至`Main`，以使`Startup.cs`类更简洁，并更贴近单一职责原则。

配置应用程序和日志记录后，添加了 IIS 集成（除了 Kestrel 之外）。最后，配置了用于依赖注入的默认服务提供程序。

回到`BuildWebHost()`方法，`UseStartup`方法将配置类设置为`Startup.cs`，然后构建完全为应用程序配置的`WebHostBuilder`实例。

回到`Main()`方法，`WebHostBuilder`被赋予`Run()`命令以激活 Web 主机。

## 添加数据初始化支持

数据初始化应在`Program.cs`文件中进行。这里将执行`AutoLotDAL_Core2`数据初始化器。首先，在`Program.cs`文件顶部添加以下`using`语句：

```csharp
using AutoLotDAL_Core2.DataInitialization;
using AutoLotDAL_Core2.EF;
using Microsoft.Extensions.DependencyInjection;
```

现在，将`Main()`方法中的代码更新为以下内容：

```csharp
var webHost = BuildWebHost(args);
using (var scope = webHost.Services.CreateScope())
{
    var services = scope.ServiceProvider;
    var context = services.GetRequiredService<AutoLotContext>();
    MyDataInitializer.RecreateDatabase(context);
    MyDataInitializer.InitializeData(context);
}
webHost.Run();
```

该代码获取 DI 容器的范围，并使用它从容器中获取`AutoLotContext`。然后调用方法删除并重新创建数据库，并添加测试数据。

> `注意`
> 如果现在尝试运行项目，将会失败，因为 DI 容器尚未配置。这将在下一步完成。

## Startup.cs 文件

`Startup`类配置应用程序如何处理 HTTP 请求和响应，配置任何所需的服务，并设置依赖注入容器。类名可以是任何名称，只要与`WebHostBuilder`配置中的`UseStartup<T>`行匹配即可，但惯例是将类命名为`Startup.cs`。

打开`Startup.cs`文件，并将`using`语句更新为以下内容：

```csharp
using AutoLotDAL_Core2.EF;
using AutoLotDAL_Core2.Repos;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
```

现在已放置了正确的`using`语句，是时候了解`Startup`类中可用的服务了。

### Startup 的可用服务

启动过程需要访问框架和环境服务及值，这些由框架注入到类中。`Startup`类有五种可用于配置应用程序的服务，列于表 33-6 中。以下各节将展示这些服务的实际应用。

**表 33-6. Startup 中的可用服务**

| 服务 | 提供的功能 |
| --- | --- |
| `IApplicationBuilder` | 定义一个类，提供配置应用程序请求管道的机制。 |
| `IHostingEnvironment` | 提供有关应用程序正在运行的 Web 托管环境的信息。 |
| `ILoggerFactory` | 用于配置日志记录系统，并从已注册的日志记录提供程序创建记录器实例。 |
| `IServiceCollection` | 指定服务描述符集合的契约。这是依赖注入框架的一部分。 |
| `IConfiguration` | 这是应用程序配置的一个实例，在`Program`类的`Main()`方法中创建。 |

构造函数接受`IConfiguration`的实例和可选的`IHostingEnvironment`实例，尽管典型实现仅使用`IConfiguration`参数。`Configure`方法必须接受`IApplicationBuilder`的实例，但也可以接受`IHostingEnvironment`和/或`ILoggerFactory`的实例。`ConfigureServices`方法接受`IServiceCollection`的实例。

注入服务的模板化`Startup`类如下所示：

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfiguration Configuration { get; }

    // This method gets called by the runtime. Use this method to add services to the container.
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();
    }

    // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
            app.UseBrowserLink();
        }
        else
        {
            app.UseExceptionHandler("/Home/Error");
        }

        app.UseStaticFiles();

        app.UseMvc(routes =>
        {
            routes.MapRoute(
                name: "default",
                template: "{controller=Home}/{action=Index}/{id?}");
        });
    }
}
```

每个方法将在接下来的章节中讨论。

### 构造函数

构造函数接受由`Program.cs`文件中的`WebHost.CreateDefaultBuilder()`方法创建的`IConfiguration`接口实例，并将其分配给`Configuration`属性，以便在类中的其他地方使用。

### Configure() 方法

`Configure()`方法用于设置应用程序以响应 HTTP 请求。如果环境设置为开发环境，则启用增强的调试异常页面以及 Browserlink。如果不是开发环境，则在发生错误时使用标准异常路由。

```csharp
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseBrowserLink();
}
else
{
    app.UseExceptionHandler("/Home/Error");
}
```

接下来，添加对静态文件的支持。这是 ASP.NET Core 选择性加入特性的一个示例。只有你需要的服务才会被显式添加进来。

```csharp
app.UseStaticFiles();
```

最后一行设置了运行 MVC 应用程序所需的所有服务，包括默认路由：

```csharp
app.UseMvc(routes =>
{
    routes.MapRoute(
        name: "default",
        template: "{controller=Home}/{action=Index}/{id?}");
});
```

## 添加其他路由

ASP.NET Core 既支持传统路由表，也支持属性路由。更新 `app.UseMvc()` 代码，以包含你为 MVC 5 版本创建的 `Contact` 和 `About` 路由。

```csharp
app.UseMvc(routes =>
{
    routes.MapRoute("Contact", "Contact/{*pathInfo}", new { controller = "Home", action = "Contact" });
    routes.MapRoute("About", "About/{*pathinfo}", new { controller = "Home", action = "About" });
    routes.MapRoute(name: "default", template: "{controller=Home}/{action=Index}/{id?}");
});
```

## `ConfigureServices()` 方法

`ConfigureServices` 方法用于配置应用程序所需的任何服务，并将它们插入到依赖注入容器中。默认服务是 MVC。

```csharp
services.AddMvc();
```

## 为依赖注入配置 `AutoLotContext` 和 `InventoryRepo`

EF Core 也使用 `IServiceCollection` 进行配置。配置 EF `DbContext` 类包括设置所需的 `DbContextOptions`，并将其添加到 DI 容器中。`AutoLot` 上下文类的配置在第 32 章中已深入介绍。将 `DbContext` 添加到 DI 容器中，你只需在类的构造函数中指定一个 `AutoLotContext` 类型的参数，DI 容器就会为你创建一个已配置的实例。ASP.NET Core 2.0 和 EF Core 2.0 新增了添加实例池的功能，可大幅提升性能。在调用 `services.AddMvc()` 之后添加以下代码：

```csharp
services.AddDbContextPool<AutoLotContext>(
    options => options.UseSqlServer(Configuration.GetConnectionString("AutoLot"),
        o => o.EnableRetryOnFailure())
    .ConfigureWarnings(warnings => warnings.Throw(RelationalEventId.QueryClientEvaluationWarning)));
```

`AddDbContextPool` 命令在 DI 框架中创建了一个上下文类池。由于创建 `DbContext` 实例可能是一项相对昂贵的操作，因此池化多个实例可以显著提高应用程序的性能。虽然你可以在早期版本的 ASP.NET Core 和 EF Core 中自行实现类似功能，但使用上下文池的优势在于，当每个实例被添加回池中时，`DbChangeTracker` 会被重置。这可以防止一个用户的数据泄漏到另一个用户。

在 `AutoLotContext` 配置之后添加一行新代码，将 `InventoryRepo` 添加到 DI 容器中。

```csharp
services.AddScoped<IInventoryRepo, InventoryRepo>();
```

现在，任何在其构造函数中具有 `AutoLotContext` 或 `IInventoryRepo` 参数的类，都将获得为其创建的相应实例。

## 使用 Bower 进行包管理

Bower（[`https://bower.io/`](https://bower.io/)）是一个强大的网站客户端库管理器，包含数千个包。它的库比 NuGet 丰富得多，并由整个 Web 社区管理。Bower 不是 NuGet 的替代品，而应被视为一种补充。Visual Studio 2017 和 ASP.NET Core 使用 Bower 来管理客户端包。

`.bowerrc` 文件是 Bower 的配置文件。它在解决方案资源管理器中位于 `bower.json` 文件下方。它用于设置包安装到应用程序的根位置的相对路径，默认为 `wwwroot` 下的 `lib` 目录，如下所示：

```json
{
    "directory": "wwwroot/lib"
}
```

ASP.NET Core 应用程序中包含的 Bower 包通过 `bower.json` 文件进行管理。你可以直接编辑此文件来添加/删除包，或使用 Visual Studio 2017 的 Bower 包管理器 GUI。Bower 包管理器的工作方式与 NuGet 包管理器类似，可通过在解决方案资源管理器中右键单击项目名称并选择“管理 Bower 包”来访问。

`bower.json` 文件在 `dependencies` 节点下列出所有包。Visual Studio 2017 模板安装了四个包，如下所示：

```json
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "3.3.7",
        "jquery": "2.2.0",
        "jquery-validation": "1.14.0",
        "jquery-validation-unobtrusive": "3.2.6"
    }
}
```

### Bower 执行

Visual Studio 2017 会监视 `bower.json` 文件的变化，当检测到变化时，包会根据列出的包被添加或删除到 `wwwroot\lib` 下的各个子目录中。你可以通过右键单击 `bower.json` 文件并选择“还原包”来强制 Visual Studio 更新包。

## 捆绑与压缩

捆绑与压缩是提高应用程序性能的重要工具。将自定义 JavaScript 和 CSS 文件拆分成更小、更集中的文件可以提高可维护性，但这可能会导致性能问题。浏览器有内置的限制，控制着可以从同一 URL 同时下载的文件数量，因此文件过多（即使它们非常小）可能会导致页面加载变慢。捆绑是将较小的文件合并成较大文件的过程。这绕过了浏览器文件下载限制，但必须明智地进行，因为巨大的文件也可能导致问题。

压缩是通过将变量和函数名称重命名为更短的形式、删除不必要的空白以及删除换行符来减小文件大小的过程。其目标是在不影响功能的前提下使文件尽可能小。

### BundlerMinifier 项目

在早期版本中，.NET Core 项目的捆绑与压缩似乎一直处于不断变化之中。ASP.NET Core 团队最终采用了由 Mads Kristensen 创建的 `BundlerMinifier` 项目。它既可以作为 Visual Studio 扩展运行，也可以作为 .NET Core CLI 的 NuGet 包运行。你可以在 [`https://github.com/madskristensen/BundlerMinifier`](https://github.com/madskristensen/BundlerMinifier) 找到更多信息。

> **注意：** .NET Core 和 Visual Studio 2017 仍然支持 Gulp、Grunt、WebPack 以及许多其他构建工具。由于模板支持的生命周期（LTS 版本为三年）以及 JavaScript 社区的快速变化趋势，微软放弃了选择特定的开源框架作为默认框架。

### 配置捆绑与压缩

`bundleconfig.json` 文件配置目标和输出文件。默认配置如下所示：

```json
// 为项目配置捆绑与压缩。
// 更多信息请访问 https://go.microsoft.com/fwlink/?LinkId=808241
[
    {
        "outputFileName": "wwwroot/css/site.min.css",
        // 相对输入文件路径的数组。支持通配符模式
        "inputFiles": [
            "wwwroot/css/site.css"
        ]
    },
    {
        "outputFileName": "wwwroot/js/site.min.js",
        "inputFiles": [
            "wwwroot/js/site.js"
        ],
        // 可选地指定压缩选项
        "minify": {
            "enabled": true,
            "renameLocals": true
        },
        // 可选地生成 .map 文件
        "sourceMap": false
    }
]
```

# 打包与压缩

每个 JSON 块（至少）包含输入文件（支持通配符）的定义，以及输出打包和/或压缩文件的名称和位置。例如，上述文件列表中的第一个块获取 `site.css` 文件，并创建名为 `site.min.css` 的压缩版本。如果 `inputFiles` 数组中有多个文件（或使用了通配符），则列出的所有文件都会被打包到输出文件中。第二个块对 `site.js` 文件执行相同操作，并展示了可选的 `minify` 和 `sourceMap` 参数。这两个参数都是可选的。此处将它们设置为各自的默认值，仅用于说明目的。`sourceMap` 选项用于从输入的 JavaScript 文件创建源映射文件。

## Visual Studio 集成

通过选择“工具” ➤ “扩展和更新”，然后在对话框左侧选择“已安装”，检查 Visual Studio 中安装的 `BundlerMinifier` 扩展版本。如果该扩展未安装，请选择“联机” ➤ “Visual Studio 库”。它应该会出现在“最热门扩展”的第一页，如果没有，请在搜索框中输入 `Bundler` 进行搜索。

如果存在比您机器上安装的版本更新的版本，它将会显示在“更新”部分。请将扩展安装或更新到最新版本，在撰写本文时，最新版本为 2.4.340。这可能需要重启 Visual Studio。

## 更改时打包

要配置打包和压缩以监视更改，请在解决方案资源管理器中右键单击项目名称，然后选择“Bundler & Minifier”。确保选中“生成输出文件”，如图 33-4 所示。

![A340876_8_En_33_Fig4_HTML.jpg](img/A340876_8_En_33_Fig4_HTML.jpg)

图 33-4. 配置 `BundlerMinifier` Visual Studio 扩展

勾选此选项会为 `bundleconfig.json` 中引用的文件添加一个监视器。要测试此功能，请导航到 `wwwroot` 下的 `css` 目录，并删除 `site.min.css` 文件。打开 `site.css` 文件，对其进行一个无关紧要的更改（例如添加一个空格或键入一个字符然后按退格键删除），然后保存文件。`site.min.css` 文件会被重新创建。

## 生成时打包

在 Visual Studio 2017 生成项目时，有两种方法可以启用打包。第一种是右键单击 `bundleconfig.json` 文件，选择“Bundler & Minifier”，然后选择“在生成时启用打包”选项，如图 33-5 所示。

![A340876_8_En_33_Fig5_HTML.jpg](img/A340876_8_En_33_Fig5_HTML.jpg)

图 33-5. 在生成时启用打包

这会下载另一个 NuGet 包，将 `BundlerMinifier` 挂钩到 MSBuild 流程中。您需要确认安装，如图 33-6 所示。

![A340876_8_En_33_Fig6_HTML.jpg](img/A340876_8_En_33_Fig6_HTML.jpg)

图 33-6. 添加对 MSBuild 集成的支持

## 使用任务运行器资源管理器

第二种方法是使用任务运行器资源管理器将打包任务绑定到生成流程中。任务运行器资源管理器是 Mads Kristensen 创建的另一个 Visual Studio 扩展，但现在已成为 Visual Studio 2017 标准安装的一部分。它允许将命令行调用绑定到 MSBuild 流程中。通过选择“工具” ➤ “任务运行器资源管理器”打开它。任务运行器资源管理器的左侧显示可用的命令，右侧显示已分配的绑定。

要分配绑定以在每次生成后更新所有文件，请右键单击“更新所有文件”命令，然后选择“绑定” ➤ “生成后”，如图 33-7 所示。

![A340876_8_En_33_Fig7_HTML.jpg](img/A340876_8_En_33_Fig7_HTML.jpg)

图 33-7. 每次生成后更新所有文件

对于“清理输出文件”任务，请分配“生成前”和“清理”绑定。这将在生成开始前或执行清理命令时移除压缩和打包的文件。

# .NET Core CLI 集成

除了与 Visual Studio 集成外，`BundlerMinifier` 还可以通过使用 `BundlerMinifier.Core` NuGet 包与 .NET Core CLI 配合使用。打开 NuGet 包管理器并搜索 `BundlerMinifier.Core` 来确认可用版本，但不要安装它。Visual Studio 工具（在撰写本文时）没有内置支持将 CLI 包引用添加到项目中，因此必须手动完成。

在解决方案资源管理器中右键单击项目名称，然后选择编辑 `AutoLotMVC_Core2.csproj`，打开该文件。将包作为 `DotNetCliToolReference` 添加到 Web 生成工具之后，如下所示（确保使用当前版本）：

这样即可通过包管理器控制台或简单的命令提示符，使用 .NET CLI 执行捆绑和/或清理操作。打开包管理器控制台，导航到包含项目文件的目录，然后执行以下命令：

```
dotnet bundle
```

要删除所有生成的文件，请输入 `clean` 命令，如下所示：

```
dotnet bundle clean
```

# 客户端内容（wwwroot 文件夹）

`wwwroot` 文件夹用于存放网站的 CSS 文件、图像以及其他将直接呈现的内容。默认模板创建了四个文件夹：`css`、`images`、`js` 和 `lib`，用于存放客户端内容。一个自定义 CSS 文件（名为 `site.css`）和一个自定义 JavaScript 文件（名为 `site.js`）分别包含网站的初始 CSS 和 JavaScript。`lib` 文件夹由 Bower 使用，用于存放 `bower.json` 文件中指定的客户端框架。

任何额外的 JavaScript、CSS 文件或图像都应放置在此处，因为部署过程期望这些内容位于此位置。同时请记得将任何额外的 JavaScript 和/或 CSS 文件添加到捆绑和压缩过程中。

# Models、Controllers 和 Views 文件夹

这些文件夹的作用与它们在 MVC 5 中的对应文件夹相同。此应用程序中唯一的项目特定模型是 `ErrorViewModel.cs`，由 `HomeController` 和 `Error.cshtml` 视图使用。

控制器和视图将在本章后面的专门章节中介绍。

# 控制器和操作

与 MVC 5 和 ASP.NET Web API 一样，控制器和操作是 ASP.NET Core 应用程序的主力。它们在 ASP.NET MVC 5 章节中已有详细说明，因此这里仅介绍 ASP.NET Core 的特定内容。

## 控制器基类

如前所述，ASP.NET Core 统一了 ASP.NET MVC 5 和 ASP.NET Web API。它将 MVC 5 和 Web API 2.2 中的 `Controller`、`ApiController` 和 `AsyncController` 基类合并为一个新的基类 `Controller`。

控制器基类中还有许多用于返回 HTTP 状态码的辅助方法。表 33-7 列出了一些最常用的返回 HTTP 状态码结果的辅助方法。

**表 33-7.** 基控制器类提供的一些辅助方法

| 控制器辅助方法 | HTTP 状态码操作结果 | 原始代码等效值 |
| --- | --- | --- |
| `NoContent` | `NoContentResult` | `204` |
| `Ok` | `OkResult` | `200` |
| `NotFound` | `NotFoundResult` | `404` |
| `BadRequest` | `BadRequestResult` | `400` |
| `Created`<br>`CreateAtAction`<br>`CreatedAtRoute` | `CreatedResult`<br>`CreatedAtActionResult`<br>`CreateAtRouteResult` | `201` |
| `Accepted`<br>`AcceptedAtAction`<br>`AcceptedAtRoute` | `AcceptedResult`<br>`AcceptedAtActionResult`<br>`AcceptedAtRouteResult` | `202` |

例如，以下代码在参数值为 null 时返回 400 Bad Request，在未找到记录时返回 404 Not Found：

```csharp
public IActionResult Edit(int? id)
{
    if (id == null)
    {
        return BadRequest();
    }

    var inventory = _repo.GetOne(id);

    if (inventory == null)
    {
        return NotFound();
    }
```

# ASP.NET Core 操作返回类型

ASP.NET Core 操作返回 `IActionResult`（异步操作为 `Task<IActionResult>`）或实现 `IActionResult` 的类（如 `ActionResult`）。以下各节将介绍最常用的实现 `IActionResult` 的类。

## 操作结果

表 33-8 列出了一些较常用的派生自 `ActionResult` 的类型。

**表 33-8.** 典型的 `ActionResult` 派生类

| 操作结果 | 含义 |
|---|---|
| `ViewResult`, `PartialViewResult` | 返回视图（或分部视图）作为网页 |
| `RedirectResult`, `RedirectToRouteResult` | 重定向到另一个操作 |
| `JsonResult` | 向客户端返回序列化的 JSON 结果 |
| `FileResult` | 向客户端返回二进制文件内容 |
| `ContentResult` | 向客户端返回用户定义的内容类型 |
| `HttpStatusCodeResult` | 返回特定的 HTTP 状态码 |

## 格式化响应结果

要返回格式化为 JSON 的对象（或对象集合），请将对象包装在 `Json` 对象（或 `ObjectResult` 对象）中，这将创建一个 `JsonResult`。示例如下：

```csharp
public IActionResult GetAll()
{
    IEnumerable customers = _repo.GetAllCustomers();
    return Json(customers);
}
```

返回类型（或强类型集合）的操作与上述方法功能相同。上述操作的另一种写法如下：

```csharp
public IEnumerable GetAll()
{
    return Repo.GetAll();
}
```

格式化响应结果可以通过将对象结果包装在某个状态码操作结果中，与 HTTP 状态码结合使用，如下所示：

```csharp
public IActionResult GetAll()
{
    return Ok(_repo.GetAllCustomers());
}
```

## 重定向结果

`RedirectToActionResult` 将用户重定向到另一个操作。以下示例将用户重定向到当前控制器的 `Index` 操作。

```csharp
return RedirectToAction(nameof(Index));
```

存在用于指定不同控制器以及路由值的重载。

## ViewResults

与 MVC 5 一样，`ViewResult` 是一种封装了 Razor 视图的 `ActionResult`。`PartialViewResult` 是一种设计用于在其他视图中渲染的 `ViewResult`。

## 添加 Inventory 控制器

使用 Visual Studio 2017 15.3 和 ASP.NET Core 2.0，许多辅助功能（例如控制器和视图的脚手架）已经回归。右键单击 `Controllers` 文件夹，然后选择 **添加 ➤ 控制器**，如图 33-8 所示。

![A340876_8_En_33_Fig8_HTML.jpg](img/A340876_8_En_33_Fig8_HTML.jpg)

**图 33-8.** 启动添加新控制器脚手架对话框

如果这是您第一次为项目执行此操作，系统将提示您添加脚手架依赖项，如图 33-9 所示。选择 **最小依赖项** 选项，然后单击 **添加**。

![A340876_8_En_33_Fig9_HTML.jpg](img/A340876_8_En_33_Fig9_HTML.jpg)

**图 33-9.** 添加脚手架

这将创建一个文本文件（名为 `ScaffoldingReadMe.txt`），您可以基本忽略它，因为您已经完成了它所建议的所有操作。它还会更新项目文件，添加以下包：

```xml
<PackageReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Design" Version="2.0.0" />
```

现在依赖项已安装，再次右键单击 `Controllers` 文件夹，然后选择 **添加 ➤ 控制器**。这将弹出 **添加脚手架** 对话框，如图 33-10 所示。有几个可用选项，您需要选择“使用 Entity Framework 的 MVC 控制器视图”。

![A340876_8_En_33_Fig10_HTML.jpg](img/A340876_8_En_33_Fig10_HTML.jpg)

**图 33-10.** 添加脚手架对话框

这将弹出一个额外的对话框（如图 33-11 所示），允许您配置控制器和视图。第一个任务是指定模型类，它决定了控制器和操作方法的类型。从下拉列表中选择 `Inventory` 类。

下一个问题要求您指定上下文类。如果您不选择，向导将为您创建一个。对于数据上下文，选择 `AutoLotContext`。

“生成视图”选项（默认选中）指示向导为每个生成的操作方法创建相关视图。与 MVC 5 向导一样，将创建用于列出、添加、编辑、删除记录以及显示单条记录详细信息的操作方法和视图。

请注意缺少使用 `async` 操作的复选框。默认情况下，在 ASP.NET Core 中，脚手架使操作方法成为 `async`。“引用脚本库”和“使用布局页”的工作方式与 MVC 5 向导相同。保持这些选项选中。最后，将控制器名称从 `InventoriesController` 更改为 `InventoryController`。完成的向导如图 33-11 所示。单击 **添加** 继续。

![A340876_8_En_33_Fig11_HTML.jpg](img/A340876_8_En_33_Fig11_HTML.jpg)

**图 33-11.** 选择模型、上下文和其他选项

这为您做了几件事。首先，它在 `Controllers` 文件夹中创建了一个 `InventoryController` 类。它还在 `Views` 文件夹中创建了一个 `Inventory` 文件夹，并在该文件夹下添加了五个视图。

## 更新 InventoryController

生成的控制器的主体部分与 MVC 5 版本类似。实际上，您可以将第 29 章中的 `InventoryController` 类的大部分内容用于此应用程序，只需稍作调整。主要区别在于操作方法默认使用 `async`。另一个区别是使用新的控制器辅助方法返回状态码，而不是手动创建 `HttpStatusCodeResult`。在接下来的部分中，您将更新控制器以使用 `AutoLotDAL_Core2` 数据访问层，更具体地说是 `InventoryRepo`。您还将更改为它们的同步版本，返回 `IActionResult` 而不是 `Task<IActionResult>`。

> **注意：** 我并非主张使用同步方法而非异步方法。本书已详细讨论了两者之间的差异，由您（读者）自行决定使用同步还是异步操作方法。无论您决定使用哪个版本，请务必彻底测试您的应用程序。

在控制器的末尾有一个名为 `InventoryExists()` 的方法。可以将其删除。它被脚手架代码使用，但不会被更新后的代码使用。

### 更新 using 语句

首先将 `using` 语句更新为以下内容：

```csharp
using System;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using AutoLotDAL_Core2.Models;
using AutoLotDAL_Core2.Repos;
```

### 更新构造函数

在添加控制器向导中，您为数据源选择了 `AutoLotContext`。虽然这可行，但您希望改用 `InventoryRepo` 仓库。将私有变量和构造函数更新为以下内容：

```csharp
private readonly IInventoryRepo _repo;

public InventoryController(IInventoryRepo repo)
{
    _repo = repo;
}
```

仓库只需要接口作为参数，DI 容器将完成其余工作，创建 `InventoryRepo` 类的实例。DI 容器还会创建 `AutoLotContext` 类的实例，该实例通过构造函数传递给 `InventoryRepo`。

```csharp
public InventoryRepo(AutoLotContext context) : base(context)
{
}
```

### 更新 `Index()` 和 `Details()` 操作方法

`Index()` 和 `Details()` 操作方法的更新很简单，只需将 `AutoLotContext` 替换为 `InventoryRepo` 实例，如下所示：

# 发布-重定向-获取模式

与 MVC 5 一样，ASP.NET Core 使用发布-重定向-获取模式来帮助减少用户重复提交的问题。该模式用于 `Create()`、`Edit()` 和 `Delete()` 流程。

这在第 29 章中已经介绍过，但作为复习，它的原理是将每个成功的 HTTP POST 操作重定向到一个 HTTP GET 操作，这样如果用户再次点击提交，它只会刷新由 GET 操作呈现的页面，而不会重新提交 POST 请求。

## 更新 `Create()` 操作方法

`Create()` 操作方法的 HTTP GET 版本无需任何更改。

```csharp
// GET: Inventory/Create
public IActionResult Create()
{
    return View();
}
```

HTTP POST 版本的 `Create()` 操作方法在默认基础上进行了一些更新。就像你在第 29 章中所做的那样，从 `Bind` 属性中移除 `Id` 和 `Timestamp` 字段。这些是服务器生成的字段，用户在创建新记录时不会输入。将签名改为同步，并更新代码以使用更好的错误处理。

```csharp
// POST: Inventory/Create
// 为防止过度发布攻击，请启用要绑定的特定属性，有关
// 更多详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=317598。
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Create([Bind("Make,Color,PetName")] Inventory inventory)
{
    if (!ModelState.IsValid) return View(inventory);
    try
    {
        _repo.Add(inventory);
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $@"无法创建记录: {ex.Message}");
        return View(inventory);
    }
    return RedirectToAction(nameof(Index));
}
```

## 更新 `Edit()` 操作方法

`Edit()` 操作方法的 HTTP GET 版本已更新为同步并利用存储库。

```csharp
// GET: Inventory/Edit/5
public IActionResult Edit(int? id)
{
    if (id == null)
    {
        return BadRequest();
    }
    var inventory = _repo.GetOne(id);
    if (inventory == null)
    {
        return NotFound();
    }
    return View(inventory);
}
```

HTTP POST 版本也已更新为使用存储库并改为同步。

```csharp
// POST: Inventory/Edit/5
// 为防止过度发布攻击，请启用要绑定的特定属性，有关
// 更多详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=317598。
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Edit(int id, [Bind("Make,Color,PetName,Id,Timestamp")] Inventory inventory)
{
    if (id != inventory.Id)
    {
        return BadRequest();
    }
    if (!ModelState.IsValid) return View(inventory);
    try
    {
        _repo.Update(inventory);
    }
    catch (DbUpdateConcurrencyException ex)
    {
        ModelState.AddModelError(string.Empty,
            $@"无法保存记录。另一位用户已更新了它。{ex.Message}");
        return View(inventory);
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $@"无法保存记录。{ex.Message}");
        return View(inventory);
    }
    return RedirectToAction(nameof(Index));
}
```

## 更新 `Delete()` 操作方法

`Delete()` 方法的 HTTP GET 版本已更新为使用存储库，如下所示：

```csharp
// GET: Inventory/Delete/5
public IActionResult Delete(int? id)
{
    if (id == null)
    {
        return BadRequest();
    }
    var inventory = _repo.GetOne(id);
    if (inventory == null)
    {
        return NotFound();
    }
    return View(inventory);
}
```

HTTP POST 版本进行了与你在第 29 章中相同的改造：将签名更新为接受一个 `Inventory` 记录，并将名称从 `DeleteConfirmed()` 改回 `Delete()`。

```csharp
// POST: Inventory/Delete
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Delete([Bind("Id,Timestamp")] Inventory inventory)
{
    try
    {
        _repo.Delete(inventory);
    }
    catch (DbUpdateConcurrencyException ex)
    {
        ModelState.AddModelError(string.Empty,
            $@"无法删除记录。另一位用户更新了该记录。{ex.Message}");
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $@"无法创建记录: {ex.Message}");
    }
    return RedirectToAction(nameof(Index));
}
```

## 总结控制器和操作

具有 ASP.NET MVC 深厚背景的人会注意到，上述控制器和操作代码与多年来一直使用的代码非常相似。

# 视图

虽然 ASP.NET Core 中的控制器和操作对 MVC 5 开发者来说应该很熟悉，但视图利用了许多新功能。MVC 5 风格的 HTML 帮助程序仍然受支持，但新的标签帮助程序（前面讨论过）被大量使用，使得 ASP.NET Core 中的视图对 HTML 更加友好。

接下来的部分将介绍更新 `AutoLotMVC_Core2` 应用程序的视图和模板。

## 更新视图导入文件

打开 `_ViewImports.cshtml` 文件并添加以下 `using` 语句：

```csharp
@using AutoLotMVC_Core2
@using AutoLotMVC_Core2.Models
```

> **注意**：由于在撰写本文时框架存在一个明显的故障，视图实际上并未从`_ViewImports.cshtml`文件中获取`using`语句。除了在`_ViewImports.cshtml`文件中指定`using`语句外，还需要在视图中也指定它们。

## 布局视图

`_Layout.cshtml`视图（位于`Views\Shared`目录中）与MVC 5版本类似，包括使用Bootstrap进行样式和响应式设计。主要区别在于所使用的标签帮助程序。例如，`environment`标签帮助程序用于确定加载哪些CSS和JavaScript文件。

除了`environment`标签帮助程序，上述代码还使用了`script`和`link`标签帮助程序。

菜单是使用`link`标签帮助程序构建的。为`Inventory`页面添加一个新的菜单项，如下所示：

```html
<li><a asp-area="" asp-controller="Home" asp-action="Index">首页</a></li>
<li><a asp-area="" asp-controller="Home" asp-action="About">关于</a></li>
<li><a asp-area="" asp-controller="Home" asp-action="Contact">联系</a></li>
<li><a asp-area="" asp-controller="Inventory" asp-action="Index">库存</a></li>
```

## 验证脚本分部视图

虽然`ValidationScriptsPartialView.cshtml`不需要更改，但它也是`environment`和`script`标签帮助程序的另一个绝佳示例。

## 库存显示模板

与MVC 5一样，ASP.NET Core支持显示和编辑器模板。在`Views\Inventory`文件夹下创建一个名为`DisplayTemplates`的新文件夹。在此目录中，添加一个名为`InventoryList.cshtml`的新分部视图。清除模板代码，并将其替换为以下内容：

```cshtml
@using AutoLotDAL_Core2.Models
@model Inventory

<div>
    @Html.DisplayFor(model => model.Make)
</div>
<div>
    @Html.DisplayFor(model => model.Color)
</div>
<div>
    @Html.DisplayFor(model => model.PetName)
</div>
<div>
    <a asp-action="Edit" asp-route-id="@Model.Id">编辑</a> |
    <a asp-action="Details" asp-route-id="@Model.Id">详情</a> |
    <a asp-action="Delete" asp-route-id="@Model.Id">删除</a>
</div>
```

从前面的标记可以看出，HTML帮助程序仍然是ASP.NET Core开发的重要组成部分，尤其是在显示数据方面。所有与MVC 5相同的规则都适用。

新的标记使用了`anchor`标签帮助程序，演示了`asp-action`和`asp-route-<变量名>`属性。

## 库存编辑器模板

在`Views\Inventory`文件夹下创建一个名为`EditorTemplates`的新文件夹。在此目录中，添加一个名为`Inventory.cshtml`的新分部视图。清除模板代码，并将其替换为以下内容：

```cshtml
@using AutoLotDAL_Core2.Models
@model Inventory

<h2>库存</h2>
<div asp-validation-summary="ModelOnly" class="text-danger"></div>
<div class="form-group">
    <label asp-for="Make" class="control-label col-md-2"></label>
    <div class="col-md-10">
        <input asp-for="Make" class="form-control" />
        <span asp-validation-for="Make" class="text-danger"></span>
    </div>
</div>
<div class="form-group">
    <label asp-for="Color" class="control-label col-md-2"></label>
    <div class="col-md-10">
        <input asp-for="Color" class="form-control" />
        <span asp-validation-for="Color" class="text-danger"></span>
    </div>
</div>
<div class="form-group">
    <label asp-for="PetName" class="control-label col-md-2"></label>
    <div class="col-md-10">
        <input asp-for="PetName" class="form-control" />
        <span asp-validation-for="PetName" class="text-danger"></span>
    </div>
</div>
```

此模板使用了验证和验证摘要标签帮助程序，以及标签和输入标签帮助程序。为了与MVC 5版本进行比较，以下是使用Razor的相同模板：

```cshtml
@model AutoLotDAL.Models.Inventory

<h2>库存</h2>
@Html.ValidationSummary(false, "", new { @class = "text-danger" })
<div class="form-group">
    @Html.LabelFor(model => model.Make, htmlAttributes: new { @class = "control-label col-md-2" })
    <div class="col-md-10">
        @Html.EditorFor(model => model.Make, new { htmlAttributes = new { @class = "form-control" } })
        @Html.ValidationMessageFor(model => model.Make, "", new { @class = "text-danger" })
    </div>
</div>
```

```cshtml
@Html.LabelFor(model => model.Color, htmlAttributes: new { @class = "control-label col-md-2" })
@Html.EditorFor(model => model.Color, new { htmlAttributes: new { @class = "form-control" } })
@Html.ValidationMessageFor(model => model.Color, "", new { @class = "text-danger" })
```

```cshtml
@Html.LabelFor(model => model.PetName, htmlAttributes: new { @class = "control-label col-md-2" })
@Html.EditorFor(model => model.PetName, new { htmlAttributes: new { @class = "form-control" } })
@Html.ValidationMessageFor(model => model.PetName, "", new { @class = "text-danger" })
```

这两段代码列表之间的差异清晰地展示了使用`标记帮助程序`相对于`HTML 帮助程序`的优势。需要明确的是，第二段代码在ASP.NET Core中同样可以正常工作。

## Index 视图

`Index.cshtml`文件已更新，使用了Razor函数以及`InventoryList.cshtml`显示模板。

```cshtml
```

# ASP.NET Core MVC 视图与视图组件

## Index 视图

```cshtml
@using AutoLotDAL_Core2.Models

@model IEnumerable<Inventory>

@functions
{
    public IList<Inventory> SortCars(IList<Inventory> cars)
    {
        var list = from s in cars orderby s.PetName select s;
        return list.ToList();
    }
}

@{
    ViewData["Title"] = "Index";
}

<h2>Index</h2>

<p>
    <a asp-action="Create">Create New</a>
</p>

<table class="table">
    <thead>
        <tr>
            <th>
                @Html.DisplayNameFor(model => model.Make)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.Color)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.PetName)
            </th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (var item in SortCars(Model.ToList()))
        {
            <tr>
                <td>
                    @Html.DisplayFor(modelItem => item, "InventoryList")
                </td>
            </tr>
        }
    </tbody>
</table>
```

## Details 视图

对 `Details.cshtml` 视图的唯一更改是移除了时间戳数据的显示。更新后的文件如下所示，供您参考：

```cshtml
@model AutoLotDAL_Core2.Models.Inventory

@{
    ViewData["Title"] = "Details";
}

<h2>Details</h2>

<div>
    <h4>Inventory</h4>
    <hr />
    <dl class="dl-horizontal">
        <dt>
            @Html.DisplayNameFor(model => model.Make)
        </dt>
        <dd>
            @Html.DisplayFor(model => model.Make)
        </dd>
        <dt>
            @Html.DisplayNameFor(model => model.Color)
        </dt>
        <dd>
            @Html.DisplayFor(model => model.Color)
        </dd>
        <dt>
            @Html.DisplayNameFor(model => model.PetName)
        </dt>
        <dd>
            @Html.DisplayFor(model => model.PetName)
        </dd>
    </dl>
</div>
<p>
    @Html.ActionLink("Edit", "Edit", new { /* id = Model.PrimaryKey */ }) |
    @Html.ActionLink("Back to List", "Index")
</p>
```

## Create 视图

`Create.cshtml` 视图结合了 HTML 帮助程序、Razor 编辑器模板和标记帮助程序，以最大限度地减少所需的 HTML 代码。请将视图更新为以下内容：

```cshtml
@model AutoLotDAL_Core2.Models.Inventory

@{
    ViewData["Title"] = "Create";
}

<h2>Create</h2>

<form asp-action="Create">
    <div class="form-horizontal">
        <h4>Inventory</h4>
        <hr />
        <div asp-validation-summary="ModelOnly" class="text-danger"></div>
        @Html.EditorForModel()
        <div class="form-group">
            <div class="col-md-offset-2 col-md-10">
                <input type="submit" value="Create" class="btn btn-default" />
            </div>
        </div>
    </div>
</form>

<div>
    @Html.ActionLink("Back to List", "Index")
</div>

@section Scripts {
    @{await Html.RenderPartialAsync("_ValidationScriptsPartial");}
}
```

请注意使用了 `form` 标记帮助程序，并且没有使用 `Html.AntiforgeryToken()`。回想一下，防伪令牌是由 `form` 标记帮助程序自动提供的。

## Edit 视图

`Edit.cshtml` 视图遵循 `Create.cshtml` 视图的模式，并额外添加了两个隐藏字段，使用了 `input` 标记帮助程序。请将标记更新为以下内容：

```cshtml
@model AutoLotDAL_Core2.Models.Inventory

@{
    ViewData["Title"] = "Edit";
}

<h2>Edit</h2>

<form asp-action="Edit">
    <div class="form-horizontal">
        <h4>Inventory</h4>
        <hr />
        <div asp-validation-summary="ModelOnly" class="text-danger"></div>
        @Html.EditorForModel()
        <div class="form-group">
            <div class="col-md-offset-2 col-md-10">
                <input type="submit" value="Save" class="btn btn-default" />
            </div>
        </div>
    </div>
</form>

<div>
    @Html.ActionLink("Back to List", "Index")
</div>

@section Scripts {
    @{await Html.RenderPartialAsync("_ValidationScriptsPartial");}
}
```

## Delete 视图

对于 `Delete.cshtml` 视图，首先移除 `Timestamp` 列的显示。接着，在 `form` 标签内为 `Timestamp` 列添加一个隐藏的 `input`。最终的表单如下所示：

```cshtml
@model AutoLotDAL_Core2.Models.Inventory

@{
    ViewData["Title"] = "Delete";
}

<h2>Delete</h2>

<h3>Are you sure you want to delete this?</h3>
<div>
    <h4>Inventory</h4>
    <hr />
    <dl class="dl-horizontal">
        <dt>
            @Html.DisplayNameFor(model => model.Make)
        </dt>
        <dd>
            @Html.DisplayFor(model => model.Make)
        </dd>
        <dt>
            @Html.DisplayNameFor(model => model.Color)
        </dt>
        <dd>
            @Html.DisplayFor(model => model.Color)
        </dd>
        <dt>
            @Html.DisplayNameFor(model => model.PetName)
        </dt>
        <dd>
            @Html.DisplayFor(model => model.PetName)
        </dd>
    </dl>

    <form asp-action="Delete">
        <div class="form-actions no-color">
            <input type="submit" value="Delete" class="btn btn-default" /> |
            @Html.ActionLink("Back to List", "Index")
        </div>
    </form>
</div>
```

## 视图总结

ASP.NET Core 引入了 `标记帮助程序`，作为许多与表单相关的标签中 HTML 帮助程序的替代方案。虽然 MVC 5 的 HTML 帮助程序仍然受支持，但前面的章节展示了在可能的情况下使用标记帮助程序的优势。它们能生成更简洁、更易读的标记，最终使代码更易于维护。

## 视图组件

如前所述，视图组件是 ASP.NET Core 中的新特性。其用例是任何将服务器端代码与 UI 标记相结合，且不应成为用户操作端点的场景。一个典型的例子是基于数据库中的记录动态构建菜单系统。用户没有理由直接调用那段代码。在本例中，您将用一个视图组件替换 `Index.cshtml` 视图。

### 构建服务器端代码

视图组件由一个派生自 `ViewComponent` 的服务器端类组成，并使用命名约定 `<customname>ViewComponent`。这段代码可以放在项目中的任何位置，不过我通常将它们放在一个名为（恰当地）`ViewComponents` 的文件夹中。在 AutoLotMVC_Core2 项目的根目录下创建一个名为 `ViewComponents` 的新文件夹。将一个名为 `InventoryViewComponent.cs` 的新类文件添加到该文件夹中。将以下 `using` 语句添加到文件顶部：

```csharp
using System.Threading.Tasks;
using AutoLotDAL_Core2.Repos;
using Microsoft.AspNetCore.Mvc;
```

将类改为 `public`，并继承自 `ViewComponent`。视图组件不必继承自 `ViewComponent` 基类，但就像 `Controller` 基类一样，这样做是有益的。将类更新为：

```csharp
public class InventoryViewComponent : ViewComponent
{
}
```

为了复制 `InventoryController` 中的 `Index` 视图，此视图组件需要调用 `InventoryRepo` 类上的 `GetAll()` 方法。幸运的是，视图组件也利用了 ASP.NET Core 内置的 DI 容器。创建一个类级变量来保存 `IInventoryRepo` 接口的实例，并创建一个接收该接口实例的构造函数，如下所示：

```csharp
public class InventoryViewComponent : ViewComponent
{
    private readonly IInventoryRepo _repo;

    public InventoryViewComponent(IInventoryRepo repo)
    {
        _repo = repo;
    }
}
```

视图组件通过调用公共方法 `InvokeAsync` 从视图中呈现。此方法返回一个 `Task<IViewComponentResult>`，它在概念上类似于 `IActionResult`。将以下代码添加到 `InventoryViewComponent` 类中：

```csharp
public async Task<IViewComponentResult> InvokeAsync()
{
    var cars = _repo.GetAll(x => x.Make, true);
    if (cars != null)
    {
        return View("InventoryPartialView", cars);
    }
    return new ContentViewComponentResult("Unable to locate records.");
}
```

此方法获取所有汽车的列表，按`Make`（升序）排序，如果成功，则使用基类`ViewComponent`中的`View()`辅助方法返回一个`ViewComponentResult`，并将`Inventory`记录列表作为视图模型传入。如果无法检索到列表，则视图组件返回一个带有错误消息的`ContentViewComponentResult`。

基类`ViewComponent`中的`View`辅助方法的工作方式与同名的基类`Controller`方法类似，但有几个关键区别。第一个区别是默认的`View`文件名是`Default.cshtml`。与`View()` `Controller`方法一样，可以通过在第一个参数中传入名称来为分部视图使用其他名称。第二个区别是要呈现的分部视图的位置必须是以下两个目录之一。

```
Views/<ControllerName>/Components/<ViewComponentName>/
Views/Shared/Components/<ViewComponentName>/
```

完整的类如下所示：

```csharp
public class InventoryViewComponent : ViewComponent
{
    private readonly IInventoryRepo _repo;

    public InventoryViewComponent(IInventoryRepo repo)
    {
        _repo = repo;
    }

    public async Task InvokeAsync()
    {
        var cars = _repo.GetAll(x => x.Make, true);
        return View("InventoryPartialView", cars);
    }
}
```

## 构建客户端代码

# 视图组件渲染的视图

由视图组件渲染的视图是简单的分部视图。在`Views\Shared`文件夹下创建一个名为`Components`的新文件夹。在这个新文件夹中，再创建一个名为`Inventory`的文件夹。这个最终文件夹的名称必须与之前创建的视图组件类的名称一致，但要去掉`ViewComponent`后缀。在此文件夹中，创建一个名为`InventoryPartialView.cshtml`的分部视图。

清除现有代码，并添加以下标记：

```html
@using AutoLotDAL_Core2.Models
@model IEnumerable<Car>

<table>
    <thead>
        <tr>
            <th>
                @Html.DisplayNameFor(model => model.Make)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.Color)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.PetName)
            </th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (var item in Model.ToList())
        {
            <tr>
                <td>
                    @Html.DisplayFor(modelItem => item.Make)
                </td>
                <td>
                    @Html.DisplayFor(modelItem => item.Color)
                </td>
                <td>
                    @Html.DisplayFor(modelItem => item.PetName)
                </td>
                <td>
                    @Html.ActionLink("Edit", "Edit", new { id = item.Id }) |
                    @Html.ActionLink("Details", "Details", new { id = item.Id }) |
                    @Html.ActionLink("Delete", "Delete", new { id = item.Id })
                </td>
            </tr>
        }
    </tbody>
</table>
```

现在你应该已经熟悉这个标记了。视图组件的视图只是位于指定位置的视图，其构建方式与分部视图相同。

# 调用视图组件

视图组件通常从视图中调用（尽管也可以从控制器操作方法中渲染）。语法很简单：`Component.Invoke(<视图组件的字符串名称>)`。与控制器一样，调用视图组件时必须去掉`ViewComponent`后缀。

```html
@await Component.InvokeAsync("Inventory")
```

# 将视图组件作为自定义标签助手调用

在ASP.NET Core 1.1中新增的功能，视图组件可以作为标签助手调用。无需使用`Component.InvokeAsync`，只需像这样调用视图组件：

```html
<inventory></inventory>
```

要使用这种调用视图组件的方法，必须使用`@addTagHelper`命令将它们添加为标签助手。本章前面已经在`_ViewImports.cshtml`文件中添加了该命令，以启用自定义的Email视图组件。作为回顾，以下是添加的那行代码：

```html
@addTagHelper *, AutoLotMVC_Core2
```