# 全局引用与强类型视图

```csharp
global using AutoLot.Models.Entities.Base;
global using AutoLot.Mvc.Controllers;
global using AutoLot.Services.DataServices.Interfaces;
global using Microsoft.AspNetCore.Http.Features;
global using Microsoft.AspNetCore.Mvc;
global using Microsoft.AspNetCore.Mvc.Infrastructure;
global using Microsoft.AspNetCore.Mvc.Rendering;
global using Microsoft.AspNetCore.Mvc.Routing;
global using Microsoft.AspNetCore.Mvc.ViewComponents;
global using Microsoft.AspNetCore.Razor.TagHelpers;
global using Microsoft.Extensions.DependencyInjection.Extensions;
global using System.Diagnostics;
```

## 强类型视图与视图模型

当模型或视图模型被传递到视图方法时，该值会被赋值给强类型视图的`@model`属性，如下所示（注意小写`m`）：

```razor
@model IEnumerable<Order>
```

`@model`设置了视图的类型，然后可以通过`@Model`Razor 命令访问该实例，如下所示（注意大写`M`）：

```razor
@foreach (var item in Model)
{
    //Do something interesting here
}
```

如果你还记得，`RazorSyntax.cshtml`视图是强类型为`Car`类型的，但没有任何内容被发送到视图。将操作方法更新为以下内容，以使用`ICarDataService`获取`Car`记录（确保`appsettings.Development.json`文件中的`UseApi`设置设为`false`）：

```csharp
[HttpGet]
public async Task<IActionResult> RazorSyntaxAsync([FromServices]ICarDataService dataService)
{
    var car = await dataService.FindAsync(6);
    return View(car);
}
```

将实例传递到视图后，在视图末尾添加以下内容：

```html
<hr/>
The Car named @Model.PetName is a <span style="color:@Model.Color">@Model.Color</span>
@Model.MakeNavigation.Name
```

在定义视图类型时，`@model`指令使用小写`m`。在引用实例时，使用大写`M`。请注意，Razor 代码与原始文本内联使用，作为样式值，并在`<span>`标签中使用，这展示了在 HTML 中使用 Razor 的多功能性。上一行在浏览器中输出以下内容：

```
The Car named Hank is a Green BMW
```

模型值也可以使用`<partial>`标签助手传递到分部视图，如下所示：

```html
<partial name="Partials/_CarListPartial" model="@Model" />
```

作为另一个示例，回想一下`HomeController`的`Index()`操作方法正在将配置的`DealerInfo`传递到视图：

```csharp
public IActionResult Index([FromServices] IOptionsMonitor<DealerInfo> dealerMonitor)
{
    var vm = dealerMonitor.CurrentValue;
    return View(vm);
}
```

要使用该信息，将`Index.cshtml`文件更新为以下内容：

```razor
@model AutoLot.Services.ViewModels.DealerInfo
@{
    ViewData["Title"] = "Home Page";
}
<div class="text-center">
    <h1 class="display-4">Welcome to @Model.DealerName</h1>
    <p class="lead">Located in @Model.City, @Model.State</p>
</div>
```

## ViewBag、ViewData 和 TempData

`ViewBag`、`ViewData`和`TempData`对象是用于向视图发送少量数据的机制。表 33-1 列出了除了使用`View()`/`PartialView()`方法将模型传递到视图之外，将数据从控制器传递到视图的三种机制。这些机制也可用于在视图和控制器操作方法之间传递数据。

**表 33-1.** 向视图发送数据的其他方式

| 数据传输对象 | 使用说明 |
| --- | --- |
| `TempData` | 这是一个短生命周期对象，仅在当前请求和下一个请求期间有效。通常用于重定向到另一个操作方法时。 |
| `ViewData` | 一个字典，允许以名称-值对的形式存储值（例如，`ViewData["Title"] = "My Page"`）。 |
| `ViewBag` | `ViewData`字典的动态包装器（例如，`ViewBag.Title = "My Page"`）。 |

`ViewBag`和`ViewData`都指向同一个对象；它们只是提供了不同的数据访问方式。

让我们再看一下您之前从原始`_Layout.cshtml`文件创建的`_HeadPartial.cshtml`文件（重要行以粗体显示）：

```html
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>@ViewData["Title"] - AutoLot.Mvc</title>
<link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
<link rel="stylesheet" href="~/css/site.css" />
```

你会注意到 `<title>` 属性使用了 `ViewData` 来设置值。由于 `ViewData` 是 Razor 的构造，因此前面需要加上 `@` 符号。要查看实际效果，请用以下内容更新 `RazorSyntax.cshtml` 视图：

```razor
@model AutoLot.Models.Entities.Car

@{
    ViewData["Title"] = "RazorSyntax";
}

<h1>Razor 语法</h1>
...
```

现在，当你运行应用程序并导航到 `https://localhost:5001/Home/RazorSyntax` 时，你将在浏览器标签页中看到标题“Razor Syntax – AutoLot.Mvc”。

## 注入数据

任何在 `IServiceCollection` 中的内容都可以注入到视图中。将以下内容添加到 `_Layout.cshtml` 文件的顶部，用于注入 `IWebHostEnvironment`：

```razor
@inject IWebHostEnvironment _env
```

接下来，更新页脚以显示应用程序当前运行的环境：

`&copy; 2021 - AutoLot.Mvc - @_env.EnvironmentName` - `<a asp-area="" asp-controller="Home" asp-action="Privacy">隐私</a>`

## 管理客户端库

构建 Web 应用程序用户界面的一个重要部分是管理客户端的 CSS 和 JavaScript 库。默认模板安装了 jQuery、jQuery Validation 和 jQuery Validation Unobtrusive。然而，由于 CSS 和 JavaScript 库的更新速度很快，当你创建新项目时，这些库可能已经过时了。手动更新它们可能是一项繁琐且耗时的任务。

# LibraryManager 简介

幸运的是，`LibraryManager` 项目（最初由 Mads Kristensen 构建）现在已成为 Visual Studio 的一部分，并且也可作为 .NET 全局工具使用。`LibraryManager` 使用一个简单的 JSON 文件从 `CDNJS.com`、`UNPKG.com`、`JSDeliver` 或文件系统中拉取 CSS 和 JavaScript 工具。引用的库可以设置为按需拉取，或者在每次构建项目时拉取。

## 将 Library Manager 安装为 .NET 全局工具

`LibraryManager` 现已内置于 Visual Studio 中。要将其安装为 .NET 全局工具，请输入以下命令：

```bash
dotnet tool install --global Microsoft.Web.LibraryManager.Cli
```

## 将客户端库添加到 AutoLot.Mvc

默认模板将 CSS 和 JavaScript 库加载到了 `wwwroot\lib` 目录中。要切换到使用 `LibraryManager` 管理库，请先删除整个 `lib` 目录及其包含的所有子目录和文件。

## 添加 libman.json 文件

`libman.json` 文件控制安装哪些内容、从哪些源安装以及安装文件的目标位置。

### Visual Studio

如果你使用的是 Visual Studio，请右键单击 `AutoLot.Mvc` 项目，然后选择“管理客户端库”。这会将 `libman.json` 文件添加到项目的根目录。Visual Studio 中还有一个选项可以将 `LibraryManager` 关联到 MSBuild 流程。如果你在添加 `libman.json` 文件之前没有安装 `Microsoft.Web.LibraryManager.Build` NuGet 包（我们在第 30 章构建项目时已经安装过），请右键单击 `libman.json` 文件并选择“在生成时启用还原”。这会提示你允许将 NuGet 包添加到项目中。如果出现提示，请允许安装该包。通过先安装该包，项目会自动设置为在生成时还原。

初始文件将默认提供程序指定为 `cdnjs`，它引用的是 `api.cdnjs.com`：

```json
{
  "version": "1.0",
  "defaultProvider": "cdnjs",
  "libraries": []
}
```

### 命令行

使用以下命令创建一个新的 `libman.json` 文件（这将默认提供程序设置为 `cdnjs.com`）：

```bash
libman init --default-provider cdnjs
```

如果你选择不在命令行中设置默认提供程序，系统将提示你选择一个，默认值为 `cdnjs`。

## 更新 libman.json 文件

在搜索要安装的库时，`CDNJS.com` 提供了一个友好且可读的 API。使用以下 URL 列出所有可用的库：

`https://api.cdnjs.com/libraries?output=human`

找到要安装的库后，用列出的库名称更新 URL，即可查看每个版本的所有版本和文件。例如，要查看 jQuery 的所有可用内容，请输入以下内容：

`https://api.cdnjs.com/libraries/jquery?output=human`

确定要安装的版本和文件后，添加库名称（和版本）、目标路径（通常是 `wwwroot/lib/<库名称>`）以及要加载的文件。例如，要加载 jQuery，请在库的 JSON 数组中输入以下内容：

```json
{
  "library": "jquery@3.6.0",
  "destination": "wwwroot/lib/jquery",
  "files": [ "jquery.js" ]
}
```

添加此应用所需的所有文件后，完整的 `libman.json` 文件如下所示：

```json
{
  //https://api.cdnjs.com/libraries?output=human
  //https://api.cdnjs.com/libraries/jquery?output=human
  "version": "1.0",
  "defaultProvider": "cdnjs",
  "defaultDestination": "wwwroot/lib",
  "libraries": [
    {
      "library": "jquery@3.6.0",
      "destination": "wwwroot/lib/jquery",
      "files": [ "jquery.js", "jquery.min.js", "jquery.min.map" ]
    },
    {
      "library": "jquery-validate@1.19.3",
      "destination": "wwwroot/lib/jquery-validation",
      "files": [ "jquery.validate.js", "jquery.validate.min.js", "additional-methods.js",
        "additional-methods.min.js" ]
    },
    {
      "library": "jquery-validation-unobtrusive@3.2.12",
      "destination": "wwwroot/lib/jquery-validation-unobtrusive",
      "files": [ "jquery.validate.unobtrusive.js", "jquery.validate.unobtrusive.min.js" ]
    },
    {
      "library": "bootstrap@5.1.3",
      "destination": "wwwroot/lib/bootstrap",
      "files": [
        "css/bootstrap.css",
        "css/bootstrap.css.map",
        "css/bootstrap.min.css",
        "css/bootstrap.min.css.map",
        "js/bootstrap.bundle.js",
        "js/bootstrap.bundle.js.map",
        "js/bootstrap.bundle.min.js",
        "js/bootstrap.bundle.min.js.map",
        "js/bootstrap.js",
        "js/bootstrap.js.map",
        "js/bootstrap.min.js",
        "js/bootstrap.min.js.map"
      ]
    },
    {
      "library": "font-awesome@5.15.4",
      "destination": "wwwroot/lib/font-awesome/",
      "files": [
        "js/all.js",
        "js/all.min.js",
        "css/all.css",
        "css/all.min.css",
        "sprites/brands.svg",
        "sprites/regular.svg",
        "sprites/solid.svg",
        "webfonts/fa-brands-400.eot",
        "webfonts/fa-brands-400.svg",
        "webfonts/fa-brands-400.ttf",
        "webfonts/fa-brands-400.woff",
        "webfonts/fa-brands-400.woff2",
        "webfonts/fa-regular-400.eot",
        "webfonts/fa-regular-400.svg",
        "webfonts/fa-regular-400.ttf",
        "webfonts/fa-regular-400.woff",
        "webfonts/fa-regular-400.woff2",
        "webfonts/fa-solid-900.eot",
        "webfonts/fa-solid-900.svg",
        "webfonts/fa-solid-900.ttf",
        "webfonts/fa-solid-900.woff",
        "webfonts/fa-solid-900.woff2"
      ]
    }
  ]
}
```

保存文件后（在 Visual Studio 中），文件将被加载到项目的 `wwwroot\lib` 文件夹中。如果从命令行运行，请输入以下命令以重新加载所有文件：

`libman restore`

还有其他命令行选项可用。输入 `libman -h` 可探索所有选项。

## 更新 JavaScript 和 CSS 引用

许多 JavaScript 和 CSS 文件的位置因迁移到库管理器而发生了变化。在原始脚手架代码中，Bootstrap 和 jQuery 是从 `\dist` 文件夹加载的。更新为使用 `libman.json` 后，还将 Font Awesome 添加到了应用程序中。

Bootstrap 文件的位置需要更新为 `~/lib/bootstrap/css` 而不是 `~/lib/bootstrap/dist/css`，并且需要添加 Font Awesome。将 `_Head.cshtml` 文件更新为以下内容：

```html
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>@ViewData["Title"] - AutoLot.Mvc</title>
<link rel="stylesheet" href="~/lib/bootstrap/css/bootstrap.min.css" />
<link rel="stylesheet" href="~/lib/font-awesome/css/all.css" />
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
```

```html
<link rel="stylesheet" href="~/AutoLot.Mvc.styles.css" asp-append-version="true" />
```

接下来，更新 `_JavaScriptFiles.cshtml`，将 jQuery 和 Bootstrap 位置中的 `\dist` 移除。

```html
<script src="~/lib/jquery/jquery.min.js"></script>
<script src="~/lib/bootstrap/js/bootstrap.bundle.min.js"></script>
<script src="~/js/site.js" asp-append-version="true"></script>
```

最后的更改是更新 `_ValidationScriptsPartial.cshtml` 分部视图中 `jquery.validation` 的位置。

```html
<script src="~/lib/jquery-validation/jquery.validate.min.js"></script>
<script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>
```

## 捆绑与压缩

Library Manager 以一种简单高效的方式处理将客户端库安装到项目中的问题。使用客户端库构建 Web 应用程序时，还有两个额外的考虑因素：**捆绑**和**压缩**，以提高性能。

### 捆绑

Web 浏览器对从同一端点并发下载的文件数量有固定限制。如果你使用 SOLID 开发技术处理 JavaScript 和 CSS 文件，将相关代码和样式分离到更小、更易于维护的文件中，这可能会带来问题。这虽然提供了更好的开发体验，但在文件等待下载时会严重影响应用程序的性能。捆绑只是将文件连接在一起，以防止它们在等待浏览器下载限制时被阻塞。

### 压缩

同样，为了提高性能，压缩过程会更改 CSS 和 JavaScript 文件，使其更小。不必要的空白和行尾被移除，非关键字名称被缩短。虽然这使得文件对人类几乎不可读，但功能不受影响，并且文件大小可以显著减小。这反过来加快了下载过程，从而提高了应用程序的性能。

## WebOptimizer 解决方案

有许多开发工具可以在构建过程中捆绑和压缩文件。这些工具确实有效，但如果进程不同步，可能会出现问题，因为原始文件与捆绑压缩后的文件之间没有很好的比较器。

WebOptimizer 是一个开源包，它使用中间件在 ASP.NET Core 管道中捆绑和压缩文件。这确保了捆绑压缩后的文件准确代表原始文件。它们不仅准确，而且作为过程的一部分被缓存，显著减少了页面请求的磁盘读取次数。

WebOptimizer 使用缓存破坏技术来确保文件始终是最新的。每个配置的文件链接都会将文件的哈希值附加到 URL 中，如下所示：

`https://localhost:5001/AutoLot.Mvc.styles.css?v=9Ozsx8PuquAgpHzcVo7FiIxEbbs`

当文件更改时，哈希值也会更改，由于 URL 已更改，浏览器会重新加载文件。这与 `asp-append-version` 标签助手的工作方式相同。标签助手将在本章后面介绍。

在[第 30 章](https://doi.org/10.1007/978-1-4842-7869-7_30)创建项目时，你已经添加了 `Libershark.WebOptimizer.Core` NuGet 包。现在是时候使用它了。

### 添加并配置 WebOptimizer

第一步是将 WebOptimizer 添加到管道中。打开 `AutoLot.Mvc` 项目中的 `Program.cs` 文件，并添加以下行（就在 `app.UseStaticFiles()` 调用之前）：

```csharp
app.UseWebOptimizer();
```

下一步是配置要压缩和捆绑的内容。通常，在开发应用程序时，你希望使用非捆绑/非压缩版本的文件，而在暂存和生产环境中使用捆绑/压缩版本。在 `Program.cs` 文件中，在 `var app = builder.Build()` 之前添加以下代码块：

```csharp
if (builder.Environment.IsDevelopment())
{
    builder.Services.AddWebOptimizer(false,false);
}
else
{
    builder.Services.AddWebOptimizer(options =>
    {
        //Configuration goes here
    });
}
```

在前面的代码块中，如果环境是 Development，则禁用所有捆绑和压缩：

```csharp
builder.Services.AddWebOptimizer(false,false);
```

WebOptimizer 可以设置为压缩 `wwwroot` 目录中找到的所有 CSS 文件和所有 JavaScript 文件：

```csharp
options.MinifyCssFiles(); //Minifies all CSS files
options.MinifyJsFiles(); //Minifies all JS files
```

WebOptimizer 也可以配置为压缩特定文件或特定目录中的所有文件：

```csharp
options.MinifyCssFiles("css/site.css"); //Minifies the site.css file
options.MinifyCssFiles("lib/**/*.css"); //Minifies all CSS files under the wwwroot/lib directory
options.MinifyJsFiles("js/site.js"); //Minifies the site.js file
options.MinifyJsFiles("lib/**/*.js"); //Minifies all JavaScript files under the wwwroot/lib directory
```

开源库已经通过 Library Manager 下载了压缩版本，因此只需要压缩项目特定的文件，包括使用 CSS 隔离时生成的 CSS 文件。将 `if` 块更新为以下内容：

```markdown
## 控制器

在继续探索 MVC 风格应用程序的用户界面方面之前，是时候更新`HomeController`以使用属性路由，并为主要应用程序添加额外的控制器了。`AutoLot.Mvc`有一个基控制器和两个派生控制器。

`AutoLot.Mvc`应用程序将仅使用属性路由，因此可以移除 MVC 模板添加的默认路由。要进行此更改，请注释掉`Program.cs`中的`MapControllerRoute()`方法，并添加`MapControllers()`方法：

```csharp
app.MapControllers();
//app.MapControllerRoute(
//    name: "default",
//    pattern: "{controller=Home}/{action=Index}/{id?}");
```

### HomeController

当默认路由被注释掉后，路由引擎无法再定位`HomeController`或其操作方法。通过在控制器和/或操作方法上添加`Route`属性来纠正此问题。

当在控制器级别添加`Route`属性时，所有操作方法都继承相同的路由模板。操作方法可以添加或重置模板。使用以下`Route`属性更新控制器声明，添加控制器的默认路由：

```csharp
[Route("[controller]/[action]")]
public class HomeController : Controller
{
    // 为简洁起见省略
}
```

虽然标准路由表允许为路由令牌指定默认值，但属性路由不支持。如果请求中没有指定完全限定的路由，这可能会导致路由问题。要创建等效于默认路由的路由，请向`Index()`方法添加以下三个`Route`属性，如下所示：

```csharp
[Route("/")]
[Route("/[controller]")]
[Route("/[controller]/[action]")]
public IActionResult Index([FromServices] IOptionsMonitor<DealerInfo> dealerMonitor)
```

回想一下，可以通过以正斜杠（`/`）开头来重置操作方法的路由。第一个属性（`[Route("/")]`）匹配未指定任何路由参数的请求（例如`www.skimedic.com`）。第二个属性（`[Route("/[controller]")]`）匹配仅指定路由的控制器部分的请求（`www.skimedic.com/home`），最后一个属性（`[Route("/[controller]/[action]")]`）匹配指定了控制器和操作方法的路由（`www.skimedic.com/home/index`）。这三个路由模板一起使用，重新创建了原始应用程序模板中的默认路由。

> **注意**：即使控制器路由指定了`controller/action`模板，也必须在`Index()`方法上重复它，因为操作方法上的其他`Route`属性会重置控制器路由。

最后，使用`HttpGet`属性标记`Index()`和`Privacy()`方法。`Error()`方法未使用`HttpGet`属性标记，因为它需要在发生错误时执行，无论请求的 HTTP 谓词是什么：

```csharp
[HttpGet]
[Route("/")]
[Route("/[controller]")]
[Route("/[controller]/[action]")]
public IActionResult Index([FromServices] IOptionsMonitor<DealerInfo> dealerMonitor)

[HttpGet]
public IActionResult Privacy()
{
    return View();
}
```

### BaseCrudController

`BaseCrudController`包含基本的创建、读取、更新和删除（CRUD）方法，这些方法将由派生控制器使用。开始构建这个基础控制器，在`Controllers`目录中添加一个名为`Base`的新目录，右键单击`Base`目录，选择**添加** ➤ **控制器**，然后选择**MVC 控制器 - 空**，并将控制器命名为`BaseCrudController`。将其设为`public`和`abstract`，并使其泛型化，类型参数为`BaseEntity`（用于 CRUD 方法）和任何类（用于日志记录）。为类分配`[controller]/[action]`路由：

```csharp
namespace AutoLot.Mvc.Controllers.Base;

[Route("[controller]/[action]")]
public abstract class BaseCrudController<TEntity,TController> : Controller
    where TEntity : BaseEntity, new()
    where TController: class
{
    public IActionResult Index()
    {
        return View();
    }
}
```

将以下全局 using 语句添加到`GlobalUsings.cs`文件中：

```csharp
global using AutoLot.Mvc.Controllers.Base;
```

添加一个构造函数，该函数接受`IAppLogging<TController>`和`IDataService<TEntity>`的实例，并将它们分配给类级别的字段：

```csharp
// 在开发范围内，代码设置为你可以注释/取消注释不同的选项，以便在不切换到生产环境的情况下复制生产环境。
if (builder.Environment.IsDevelopment())
{
    builder.Services.AddWebOptimizer(false,false);
    /*
    builder.Services.AddWebOptimizer(options =>
    {
        options.MinifyCssFiles("AutoLot.Mvc.styles.css");
        options.MinifyCssFiles("css/site.css");
        options.MinifyJsFiles("js/site.js");
    });
    */
}
else
{
    builder.Services.AddWebOptimizer(options =>
    {
        options.MinifyCssFiles("AutoLot.Mvc.styles.css");
        options.MinifyCssFiles("css/site.css");
        options.MinifyJsFiles("js/site.js");
    });
}
```

WebOptimizer 还支持 CSS 和 JavaScript 文件的捆绑。第一个示例使用文件通配符创建 JavaScript 捆绑包，第二个示例通过列出特定名称创建 JavaScript 捆绑包。

```csharp
options.AddJavaScriptBundle("js/validations/validationCode.js", "js/validations/**/*.js");
options.AddJavaScriptBundle("js/validations/validationCode.js", "js/validations/validators.js", "js/validations/errorFormatting.js");
```

要捆绑 CSS 文件，请使用`AddCssBundle()`方法。

需要注意的是，压缩和捆绑的文件实际上并不存在于磁盘上，而是放在缓存中。同样重要的是，压缩后的文件保持相同的名称（`site.js`），并且名称中没有通常的`min`（`site.min.js`）。

> **注意**：当更新视图以添加捆绑文件的链接时，Visual Studio 会提示捆绑文件不存在。不用担心，它仍然会从缓存中渲染。

### 更新 _ViewImports.cshtml

最后一步是将 WebOptimizer 标签助手添加到系统中。将以下行添加到`_ViewImports.cshtml`文件的末尾：

```csharp
@addTagHelper *, WebOptimizer.Core
```
```

```csharp
protected readonly IAppLogging<TController> AppLoggingInstance;
protected readonly IDataServiceBase<TEntity> MainDataService;

protected BaseCrudController(
    IAppLogging<TController> appLogging,
    IDataServiceBase<TEntity> mainDataService)
{
    AppLoggingInstance = appLogging;
    MainDataService = mainDataService;
}
```

接下来，添加一个受保护的方法，使用注入的数据服务获取单个实体：

```csharp
protected async Task<TEntity> GetOneEntityAsync(int id)
    => await MainDataService.FindAsync(id);
```

添加一个受保护的抽象方法，该方法将返回一个`SelectList`，用于填充下拉列表，例如`Car`类的查找值（如`Models`）：

```csharp
protected abstract Task<SelectList> GetLookupValuesAsync();
```