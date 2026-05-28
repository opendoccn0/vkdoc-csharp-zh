# 4. ASP.NET Core MVC Web 应用程序简介

现在，数据库、数据访问层和 RESTful 服务已经构建完成，是时候创建用户界面了。接下来的两章将停留在 ASP.NET .NET Core 技术栈内，使用 Core MVC 创建 SpyStore Web 应用程序。本章为 Web 应用程序奠定基础，然后在下一章完成 UI。

注意：这两章关于 Core MVC Web 应用程序的内容是按自底向上的顺序编排的，这可能与大多数开发者在构建 Web 应用程序时的工作流程不同。首先构建站点基础设施，然后下一章构建 UI 的视图。我通常以更并行的、自顶向下的方式构建应用程序，先处理 UI，然后在需要时构建支持性项目。这些章节的初稿就是按这种方式记录的，但由于需要在不同主题之间来回跳跃，导致编写（和阅读）非常困难。

## ASP.NET Core MVC 中的“V”简介

上一章介绍了使用 Core MVC 构建 RESTful 服务层。在构建服务时，只使用了 Core MVC 的“M”（模型）和“C”（控制器）。本章（以及下一章）将通过引入“V”（视图）来扩展你的知识。ASP.NET Web API 与 ASP.NET Core MVC 的合并意味着你用于构建 Core MVC 服务的所有工具和代码都适用于 Core MVC。第 3 章探讨的 Core MVC 新特性——包括（但不限于）精简的 HTTP 管道配置、改进的配置系统和原生依赖注入——在 Core MVC Web 应用程序中也同样得到支持。

Core MVC 支持你在以前版本的 MVC 中习惯的所有功能，包括（但不限于）路由、模型绑定、验证、视图和编辑器模板、强类型视图、Razor 视图引擎和区域。本章介绍了 Core MVC 的两个新特性——标签助手和视图组件。标签助手是放置在 HTML 标签中的服务器端代码，有助于塑造该标签的渲染效果。视图组件是子操作和分部视图的组合。所有这些功能都将用于构建 `SpyStore.MVC` Web 应用程序。

## 创建解决方案和 Core MVC 项目

通过点击“文件”➤“新建项目”，然后在“已安装”➤“模板”➤“Visual C#”➤“Web”下选择 `ASP.NET Core Web 应用程序 (.NET Core)` 模板来创建新解决方案。将项目和解决方案命名为 `SpyStore.MVC`，如图 4-1 所示。

![A416920_1_En_4_Fig1_HTML.jpg](img/A416920_1_En_4_Fig1_HTML.jpg)

图 4-1. 添加新的 ASP.NET Web 应用程序

注意：如果你尚未安装 Visual Studio 2017 和 .NET Core，请按照第 1 章概述的步骤进行安装。

在“新建 ASP.NET Core Web 应用程序 (.NET Core)”屏幕上，在“ASP.NET Core 模板 1.1”部分下选择“Web 应用程序”模板，取消选中“启用 Docker 支持”复选框，并将“身份验证”设置为“无身份验证”，如图 4-2 所示。

![A416920_1_En_4_Fig2_HTML.jpg](img/A416920_1_En_4_Fig2_HTML.jpg)

图 4-2. 选择 Web 应用程序项目模板

点击“确定”，新的解决方案和项目即创建完成。你的解决方案和项目应如图 4-3 所示。

![A416920_1_En_4_Fig3_HTML.jpg](img/A416920_1_En_4_Fig3_HTML.jpg)

图 4-3. Core MVC Web API 应用生成的文件和文件夹

如果你使用过以前版本的 ASP.NET MVC（以及上一章），那么项目结构应该看起来很熟悉。对于 Core MVC 服务应用程序，`wwwroot` 目录是空的，并且没有 Views 文件夹。这两者都将在后续章节中介绍。

### 更新和添加 NuGet 包

右键单击 `SpyStore.MVC` 项目，然后选择“管理 NuGet 包”。确保选中“包括预发行版”复选框。点击 NuGet 包管理器屏幕顶部的“更新”，选中“全选”复选框，然后点击“更新”按钮。根据你的 NuGet 设置，系统可能会提示你确认安装并接受许可协议。只需在对话框中点击“确定”即可安装更新的包。

接下来，点击“浏览”，在搜索框中输入 `SpyStore`，并将“包源”更改为“全部”（包括刚刚创建的本地包源）。安装 `SpyStore.Models` 包。

最后，通过点击屏幕顶部的“浏览”并在搜索框中输入 `AutoMapper` 来安装 `AutoMapper` 包。找到该包后，在对话框左侧选中它，然后点击右侧的“安装”按钮。`AutoMapper` 是由 Jimmy Bogard 构建的一个实用工具，旨在扁平化复杂模型以实现更好的 JSON 序列化（以及其他用途）。它将在后面的应用程序中使用。

注意：编写本书时使用的 ASP.NET Core 和 Visual Studio 2017 版本与 BrowserLink 存在兼容性问题。由于本书不讨论 BrowserLink，你可以从项目中移除 BrowserLink 包（通过从 `SpyStore.MVC.csproj` 文件中删除该行，或使用 NuGet 包管理器），并注释掉 `Startup.cs` 文件中的 `UseBrowserLink` 行（本章后面会介绍）。

## 路由再探

第 3 章已详细介绍了使用属性路由进行路由的方式。在 Core MVC 中，除了属性路由之外，还可以使用早期 MVC 版本中采用的传统路由（即使用 `MapRoute` 方法向路由表添加路由）。

注意：所有 Core MVC 项目都同时支持属性路由和在路由表中定义路由的“传统”方法，也支持两者结合使用。Core MVC Web API 项目倾向于使用属性路由，而 Core MVC Web 应用程序则倾向于采用组合方式，但这并非硬性规定。请选择最适合你的方法。

### 路由表

MVC Web 应用程序使用一个集中式的路由表来保存应用程序的路由信息，该路由表由 `RouterMiddleware` 处理。路由中间件利用路由表中的值将传入的 URL 路径分解为正确的控制器和操作方法，以及传递给该方法的任何参数。可以从路由表创建出站路由，从而避免在应用程序中硬编码实际的 URL 字符串。`MvcRouteHandler`（由路由中间件创建）会选择路由表中第一个匹配的路由，即使它可能不是最“正确”的路由，因此在定义路由时必须格外小心。

### URL 模板和默认值

属性路由中使用的相同标记在此处同样有效，不过它们是用花括号（`{}`）而不是方括号（`[]`）来界定的。通过 `MapRoute` 命令添加路由时，还可以为标记分配默认值。例如，以下路由是 MVC 中标准的“默认”路由：

```
{controller=Home}/{action=Index}/{id?}
```

这与第 3 章中使用的许多路由格式相同，只是增加了默认值，这些默认值从左到右依次生效。例如，如果向站点发出的请求未指定控制器，此路由将映射到 `\Home\Index`。如果指定了控制器（例如 `ProductsController`），但未指定操作，则请求将被路由到 `\Products\Index`。与属性路由一样，在构建路由时会省略名称中的 `Controller` 部分。

## MVC Web 应用程序项目和文件

本节介绍 Core MVC 服务中未使用或与创建 Core MVC 服务时使用方式有所不同的文件和文件夹。

### Program.cs 文件

Web 应用程序的模板会创建与 Web API 模板相同的 `program.cs` 文件和 `Main` 方法。唯一需要做的更改是更新此应用程序的 Kestrel 配置，使其使用端口 40002，如下所示：

```csharp
var host = new WebHostBuilder()
    .UseKestrel()
    .UseUrls("http://*:40002/")
    .UseContentRoot(Directory.GetCurrentDirectory())
    .UseIISIntegration()
    .UseStartup()
    .Build();
host.Run();
```

为 Kestrel 指定端口是可选的，因为该 Web 应用程序是从另一个应用程序调用的，但通过浏览器查看。我发现更改默认端口是一个好习惯，可以防止不同的 Core MVC 应用程序在你的开发机器上发生冲突。

### appsettings.json 文件

需要将 `SpyStore.Service` MVC Web API 应用程序的根 URL 添加到 `appsettings.json` 文件中。通过将文本更新为以下内容，将服务的基础 URL 和端口添加到 `appsettings.json` 文件中：

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "WebServiceLocator": {
    "ServiceAddress": "http://localhost:40001/"
  }
}
```

# ASP.NET Core MVC 应用程序结构

无需对 `appsettings.development.json` 文件进行任何更改。

### Startup.cs 文件

MVC Web API 和 MVC Web 应用程序的 `Startup.cs` 文件大部分内容相同。差异将在接下来的章节中介绍。

#### ConfigureServices 方法

在 `ConfigureServices` 方法中，添加以下代码行：

```
services.AddSingleton(_ => Configuration);
```

这会将 `Configuration` 属性添加到 DI 容器中，以便在应用程序的其余部分使用。

#### Configure 方法

MVC Web 应用程序模板在 `Configure` 方法中创建了以下代码：

```
public void Configure(
IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
loggerFactory.AddConsole(Configuration.GetSection("Logging"));
loggerFactory.AddDebug();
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
```

前两行设置了应用程序的日志记录。`if` 块检查环境，如果是开发环境，则添加两个中间件包。第一个（`UseDeveloperExceptionPage`）是一个诊断包，会显示一个专为调试而设计的增强型错误页面。第二个添加了 `BrowserLink` 支持。如果你已从项目中移除了 `BrowserLink` 包，请注释掉此行。如果环境不是开发环境，则会启动错误路由 `"/Home/Error"`。`SpyStore.MVC` 应用程序使用 `ProductsController`（稍后介绍）作为基础控制器，而不是模板创建的 `HomeController`。将 `UseExceptionHandler` 方法更新为使用 `ProductsController`，如下所示：

```
app.UseExceptionHandler("/Products/Error");
```

下一行添加了对位于默认 `wwwroot` 目录中的静态文件的支持。如果未添加此中间件，站点将无法提供任何样式表或其他静态内容。当不带参数调用 `UseStaticFiles` 时，将使用 `Main` 方法中调用 `UseContentRoot` 时指定的目录。也可以通过向 `UseStaticFiles` 调用传递新位置来更改此目录。

最后一行启用了完整的 MVC 支持。构造函数中的 lambda 表达式向路由表添加了一条路由。提供的路由是默认路由，它非常常用，以至于有一个便捷方法可以替代 `UseMvc` 方法并添加默认路由：

```
app.UseMvcWithDefaultRoute();
```

此应用程序唯一需要的更改是将默认路由改为使用 `ProductsController` 而不是 `HomeController`，如下所示：

```
app.UseMvc(routes =>
{
routes.MapRoute(
name: "default",
template: "{controller=Products}/{action=Index}/{id?}");
});
```

### Controllers 文件夹

Web API 和 Web 应用程序中的控制器负责相同的工作负载。MVC 约定要求所有控制器都位于此目录中。控制器和操作方法将在本章后面介绍。现在，请删除 `HomeController.cs` 文件。

### Views 文件夹

视图是 MVC 应用程序的用户界面组件。MVC 约定要求所有视图都位于此目录中。视图将在本章后面深入介绍。现在，请删除 `Views` 下的 `Home` 文件夹。

### wwwroot 文件夹

此文件夹包含由 `UseStaticFiles` 中间件提供的所有客户端资源（例如样式表、JavaScript 文件和图像）。Core MVC Web 应用程序模板预加载了关键的客户端文件（图像、样式表、JavaScript 文件等），如图 4-4 所示。

![A416920_1_En_4_Fig4_HTML.jpg](img/A416920_1_En_4_Fig4_HTML.jpg)

图 4-4. Core MVC Web API 应用程序的 wwwroot 下生成的文件和文件夹

接下来的章节将介绍 `wwwroot` 目录中包含的目录和文件。

#### 站点 CSS、JavaScript 和图片

`wwwroot` 目录下最初有四个文件夹。其中三个用于存放特定于应用程序的代码和内容：一个用于样式表文件，一个用于 JavaScript 文件，一个用于图片文件。这是模板的默认组织结构，如果应用程序需求要求更改默认结构，可以轻松调整。只要更新 `UseStaticFiles` 以指定新位置，也可以将内容移出 `wwwroot`。但这会打破惯例，本书不对此进行介绍。

##### 添加站点 CSS 和图片文件

本应用程序的样式表和图片包含在本章可下载代码的 `WebArtifacts` 目录下。从 `SpyStore.MVC` 项目中删除 CSS 和图片文件，然后从下载文件中将以下文件添加到 `css` 目录：

*   `site.css`
*   `spystore-bootstrap.css`
*   `spystore-bootstrap.min.css`
*   `spystore-bootstrap.min.css.map`

接下来，在 `css` 目录下添加一个名为 `fonts` 的文件夹。从下载文件中将以下文件添加到 `fonts` 文件夹：

*   `glyphicons-halflings-regular.eot`
*   `glyphicons-halflings-regular.svg`
*   `glyphicons-halflings-regular.ttf`
*   `glyphicons-halflings-regular.woff`
*   `glyphicons-halflings-regular.woff2`

最后，从下载文件中将以下文件添加到 `images` 文件夹：

*   `bg.jpg`
*   `jumbo.png`
*   `product-image.png`
*   `product-image-lg.png`
*   `product-thumb.png`
*   `store-logo.png`

##### 添加 JavaScript 文件

在 `js` 目录下创建一个名为 `validations` 的新目录。在此目录中，右键单击 `validations` 目录并选择“添加”➤“新建项”，创建两个名为 `validators.js` 和 `errorFormatting.js` 的空 JavaScript 文件。在对话框左侧选择“ASP.NET Core”，在右侧选择“JavaScript 文件”。这些文件将在本章后面使用。

#### lib 文件夹

此文件夹用于存放安装到应用程序中的 Bower 包（稍后介绍）。通常，无需更改此文件夹或其内容，因为它们由 Bower 管理。

#### favicon.ico 文件

这是所有网站都应拥有的标准图片文件。您可以在此处添加自定义图片，或者保留模板提供的图片。

## 控制器、操作和视图

控制器和操作不仅在 Core MVC Web 应用程序和 Core MVC 服务中的工作方式相同，而且现在完全相同——无需再在 `Controller` 和 `APIController` 之间做出选择。最大的区别在于操作方法的行为。在 Core MVC 服务中，操作方法通常接受并返回 JSON 格式的值。

在用户（而非服务）与站点交互的 Web 应用程序中，操作方法旨在接受从用户收集的数据，使用这些数据与模型交互，然后向用户返回 `ViewResult`。

### ViewResults

`ViewResult` 是一种封装了 Razor 视图的 `ActionResult`。`PartialViewResult` 是一种 `ViewResult`，旨在在其他视图中呈现。视图和分部视图将在稍后详细介绍。

#### 用于返回 ViewResults 的控制器辅助方法

正如基类 `Controller` 具有用于返回 HTTP 结果代码和格式化对象结果的辅助方法一样，它也包含用于从 `*.cshtml` 文件创建 `ViewResult` 和 `PartialViewResult` 实例（分别命名为 `View` 和 `PartialView`）的辅助方法。如果该方法在没有任何参数的情况下执行，则将呈现与操作方法同名的视图，且不包含任何模型数据。例如，以下代码将呈现 `MyAction.cshtml` 视图：

```csharp
public ActionResult MyAction()
{
    return View();
}
```

要更改呈现的特定 `*.cshtml` 文件，请传入文件名（不带扩展名）。以下代码将呈现 `CustomViewName.cshtml` 视图。

```csharp
public ActionResult MyAction()
{
    return View("CustomViewName");
}
```

最后两个重载提供了传入一个数据对象作为视图模型的功能。以下示例展示了这一点。第一个示例使用默认视图名称，第二个示例指定了不同的视图名称。

```csharp
public ActionResult MyAction()
{
    var myModel = new MyActionViewModel();
    return View(myModel);
}
public ActionResult MyAction()
{
    var myModel = new MyActionViewModel();
    return View("CustomViewName",myModel);
}
```

## 视图

视图封装了 Core MVC Web 应用程序中的表示层。它们使用 HTML 标记、CSS、JavaScript 和 Razor 语法的组合编写。如果您是 ASP.NET MVC 的新手，Razor 用于将服务器端代码嵌入到视图的客户端标记中。

### Views 文件夹

顾名思义，Views 文件夹是 MVC 项目中存储视图的地方。在 `Views` 文件夹的根目录下有两个文件：`_ViewStart.cshtml` 和 `_ViewImports.cshtml`。`_ViewStart.cshtml` 文件指定了当视图未特别指定布局时要使用的默认布局。这将在“布局”部分更详细地讨论。`_ViewImports.cshtml` 文件定义了要应用于所有视图的默认 `using` 语句。这些文件在位于任何下级目录中的视图执行之前执行。

> **注意**
>
> 为什么 `_ViewStart.html`、`_ViewImports.cshtml` 和 `_Layout.cshtml` 要加下划线前缀？Razor 视图引擎最初是为 WebMatrix 创建的，它允许渲染任何不以 `下划线` 开头的文件，因此核心文件（如布局和配置文件）的名称都以 `下划线` 开头。这不是 MVC 关心的约定，因为 MVC 没有 WebMatrix 的相同问题，但下划线的传统仍然保留了下来。

每个控制器在 `Views` 文件夹下都有自己的目录，用于存储其特定的视图。目录名称与控制器的名称匹配（去掉“Controller”一词）。例如，`Views\Account` 目录存放了 `AccountController` 的所有视图。

默认情况下，视图以操作方法命名，但名称可以更改，如前所示。例如，当请求 `ViewResult` 时，`AccountController` 的 `Index` 方法将加载 `Views\Account\Index.cshtml`。

#### Shared 文件夹

`Views` 下有一个名为 `Shared` 的特殊目录。此目录存放可供所有控制器和操作使用的视图。如果在特定于控制器的目录中找不到请求的 `*.cshtml` 文件，则会搜索共享文件夹。

#### DisplayTemplates 文件夹

`DisplayTemplates` 文件夹用于存放通过 `@Html.Display`、`@Html.DisplayFor` 或 `@Html.DisplayForModel` 帮助器渲染的自定义模板。可以在这些调用中指定模板名称，否则 Razor 会搜索与所渲染类型同名的文件（例如 `Customer.cshtml`）。搜索路径从 `Views\{当前控制器名称}\DisplayTemplates` 文件夹开始，如果未找到，则继续在 `Views\Shared\DisplayTemplates` 文件夹中查找。

为了演示这一点，请在 `Views\Shared` 文件夹下创建一个名为 `DisplayTemplates` 的新文件夹。通过选择“添加 ➤ 新建项”，然后从“添加新项”对话框中选择“MVC 视图页”，添加一个名为 `Boolean.cshtml` 的新视图，如图 4-5 所示。

![A416920_1_En_4_Fig5_HTML.jpg](img/A416920_1_En_4_Fig5_HTML.jpg)

图 4-5. 添加新的 MVC Razor 视图页

清除所有现有内容，并添加以下 Razor 代码：

```csharp
@model bool?
@{
    if (!Model.HasValue)
    {
        @:未知
    }
    else if (Model.Value)
    {
        @:是
    }
    else
    {
        @:否
    }
}
```

该模板非常简单，适用于标准布尔属性和可空布尔属性。如果属性可为空且没有值，模板会显示“未知”。否则，它会根据情况显示“是”或“否”。该显示模板将自动用于布尔（以及可空布尔）属性。

#### EditorTemplates 文件夹

`EditorTemplates` 文件夹的工作方式与 `DisplayTemplates` 文件夹相同，区别在于其模板由 `@Html.Editor` 和 `@Html.EditorFor` Razor 帮助器以及输入标记帮助器（将在下一章介绍）使用。

在 `Views\Shared` 文件夹中创建一个名为 `EditorTemplates` 的新文件夹。向该文件夹添加一个名为 `Boolean.cshtml` 的新 MVC 视图页。清除模板内容并添加以下代码：

```csharp
@model Boolean?
@{
    var value = false;
    var selectionMade = false;
    var list = new List();
    if (ViewData.ModelMetadata.IsNullableValueType)
    {
        list.Add(new SelectListItem
        {
            Text = "",
            Value = "",
        });
        if (!Model.HasValue)
        {
            list[0].Selected = true;
            selectionMade = true;
        }
        else
        {
            value = Model.Value;
        }
    }
    else
    {
        value = (bool)Model;
    }
    list.Add(new SelectListItem
    {
        Text = "是",
        Value = "true",
        Selected = (!selectionMade && value == true)
    });
    list.Add(new SelectListItem
    {
        Text = "否",
        Value = "false",
        Selected = (!selectionMade && value == false)
    });
}
@Html.DropDownList(string.Empty, list, ViewData["htlmAttributes"])
```

该模板创建了一个用于选择“是”或“否”的下拉列表，而不是标准的复选框控件。如果类型是可空 `bool`，则会增加一个用于“未决定”的额外选择项。

### Razor 视图引擎

Razor 视图引擎旨在作为 Web Forms 视图引擎的改进版，并使用 Razor 作为核心语言。Razor 是嵌入到视图中的服务器端代码，基于 C#，并修正了 Web Forms 视图引擎的许多不便之处。将 Razor 融入 HTML 和 CSS 后，生成的代码更加清晰易读，因此也更易于支持和维护。

#### Razor 语法

Web Forms 视图引擎与 Razor 视图引擎的第一个区别在于，使用 `@` 符号添加 Razor 代码。Razor 还内置了智能识别功能，消除了大量 Web Forms 的“标记块”（`<% %>`）。例如，Razor 能够正确识别电子邮件地址中的 `@` 符号。

语句块以 `@` 开头并用大括号括起来，如下所示（注意 `@` 不作为语句终止符使用）：

```csharp
@foreach (var item in Model)
{
}
```

代码块可以混合使用标记和代码。以标记开头的行会被解释为 HTML，而以代码开头的行则被解释为代码，如下所示：

```csharp
@foreach (var item in Model)
{
    int x = 0;
    
}
```

行内也可以混合使用标记和代码，如下所示：

```html
你好，@username
```

变量前的 `@` 符号等同于 `Response.Write`，并且默认会对所有值进行 HTML 编码。如果要输出未编码的数据（即潜在不安全的数据），必须使用 `@Html.Raw(username)` 语法。

### Razor 的最终说明

本书篇幅有限，无法详述 Razor 的所有功能。在阅读本章剩余内容时，您将看到更多 Razor 的示例。

### 布局

与 Web Forms 母版页类似，MVC 支持布局。MVC 视图可以（并且通常）基于单个基础布局，以使网站具有统一的外观和风格。导航到 `Views\Shared` 文件夹并打开 `_Layout.cshtml` 文件。它看起来像一个完整的 HTML 文件，包含 `<head>` 和 `<body>` 标签。

此文件是其他视图渲染到其中的基础。这为网站创建了一致的外观和风格。此外，由于页面的大部分内容（如导航、页眉和/或页脚标记）由布局页面处理，因此视图页面保持简洁。向下滚动文件，直到看到以下 Razor 代码行：

```
@RenderBody()
```

该行指示布局页面渲染视图的内容。现在向下滚动到 `</body>` 结束标签之前的那一行。以下行为布局创建了一个新节，并将其设置为可选。

```
@RenderSection("scripts", required: false)
```

节也可以通过传入 `true` 作为第二个参数来标记为 `required`，如下所示：

```
@RenderSection("Header",true)
```

`@section` Razor 块让布局页面知道该块中的内容应渲染到特定节中。例如，要在视图中加载 `jquery.validate.js` 文件，请添加以下标记：

```
@section Scripts {
@{

}
}
```

#### 为视图指定默认布局

默认布局页面在 `_ViewStart.cshtml` 文件中定义。打开此文件并检查其内容，如下所示：

```
@{
Layout = "∼/Views/Shared/_Layout.cshtml";
}
```

此文件只有一个 Razor 代码块，用于将布局设置为特定文件。如果视图未指定自己的布局文件，则将使用此处指定的文件。

### 分部视图

分部视图在概念上类似于 Web Forms 中的用户控件。分部视图对于封装 UI 非常有用，可以减少（或消除）重复代码。分部视图（通过 `@Html.Partial` 帮助器注入到另一个视图中，或通过 `PartialView` 方法从控制器返回）不使用布局，除非指定了布局。

### 向视图发送数据

MVC 视图是基于模型（或 `ViewModel`）的强类型视图。模型数据通过在操作方法中将对象传递给基础控制器的 `View` 方法来传入视图。

#### 强类型视图和视图模型

当模型或 `ViewModel` 被传递给视图方法时，该值会被赋值给强类型视图的 `@model` 属性，如下所示：

```
@model IEnumerable
```

`@model` 设置了视图的类型，然后可以通过使用 `@Model` Razor 命令来访问它，如下所示：

```
@foreach (var item in Model)
{
//在此处执行一些有趣的操作
}
```

#### ViewBag、ViewData 和 TempData

`ViewBag`、`ViewData` 和 `TempData` 对象是向视图发送少量数据的机制。表 4-1 列出了从控制器向视图（除了 `Model` 属性之外）或从视图向视图传递数据的三种机制。

表 4-1.

向视图发送数据的方式

| 数据传输对象 | 用途说明 |
| --- | --- |
| `TempData` | 这是一个短生命周期对象，仅在当前请求和下一个请求期间有效。通常用于重定向到另一个视图时。 |
| `ViewData` | 一个字典，允许以名称/值对的形式存储值（例如 `ViewData["Title"] = "Foo"`）。 |
| `ViewBag` | `ViewData` 字典的动态包装器（例如 `ViewBag.Title = "Foo"`）。 |

### 使用 Bower 进行包管理

Bower ( [`https://bower.io/`](https://bower.io/) ) 是一个强大的网站客户端库管理器，包含数千个包。它的库比 NuGet 丰富得多，并且由整个网络社区管理。Bower 并非 NuGet 的替代品，而应被视为一种补充。Visual Studio 2017 和 .NET Core 使用 Bower 来管理客户端包。

`.bowerrc` 文件是 Bower 的配置文件。它用于设置包安装到应用程序中的根目录的相对路径，默认路径是 `wwwroot` 下的 `lib` 目录，如下所示：

```
{
"directory": "wwwroot/lib"
}
```

Core MVC 应用程序中包含的 Bower 包通过 `bower.json` 文件进行管理。你可以直接编辑此文件来添加/删除包，或者使用 VS2017 的 Bower 包管理器图形界面。Bower 包管理器的使用方式与 NuGet 包管理器完全相同，可以通过在解决方案资源管理器中右键单击项目名称并选择“管理 Bower 包”来访问。

`bower.json` 文件在 `dependencies` 节点下列出所有包。VS2017 模板安装了四个包，如下所示：

```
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

#### 更新和添加 Bower 包

在解决方案资源管理器中右键单击 `bower.json`（或项目名称），然后单击顶部的“检查更新”，即可打开 Bower 包管理器图形界面。你将看到一个类似于图 4-6 所示的界面。

![A416920_1_En_4_Fig6_HTML.jpg](img/A416920_1_En_4_Fig6_HTML.jpg)

图 4-6.

更新 Bower 包

在图形界面的左侧部分选择 `jquery`，然后在右侧选择版本 2.2.4。单击“更新”。选择 `jquery.validation`，然后在图形界面的右侧单击“更新”。由于 Ben（我的合著者之一）为网站创建了自定义版本的 Bootstrap，因此无需更新 Bootstrap。由于自定义的 Bootstrap 实现以及所使用的 Bootstrap 版本，jQuery 不能更新到 2.2.4 以上。

接下来，单击顶部的“浏览”，在搜索框中输入 `jquery-unobtrusive-ajax`。在图形界面的左侧选择该包，并安装最新版本（撰写本文时为 3.2.4）。此包启用了 `data-ajax-` 属性，该属性将在下一章中使用。

#### Bower 执行

Visual Studio 2017 会监视 `bower.json` 文件的变化，当检测到变化时，包会被添加或删除（基于列出的包）到 `wwwroot\lib` 下的各个子目录中。你可以通过右键单击 `bower.json` 文件并选择“还原包”来强制 Visual Studio 更新包。该过程也可以从包管理器控制台手动执行。打开包管理器控制台，导航到 `bower.json` 文件所在的目录（例如 `src/SpyStore.MVC`），然后输入以下命令：

```
bower install
```

### 捆绑与压缩

捆绑和压缩是提高应用程序性能的重要工具。将自定义的 JavaScript 和 CSS 文件拆分成更小、更集中的文件可以提高可维护性，但这可能会导致性能问题。浏览器有内置的限制，控制着可以从同一 URL 同时下载的文件数量，因此文件过多（即使它们非常小）会导致页面加载变慢。捆绑是将较小的文件合并成较大文件的过程。这绕过了浏览器文件下载限制，但必须明智地执行，因为过大的文件也可能导致问题。

压缩是通过删除不必要的空白字符来减小文件大小的过程，对于 JavaScript 文件，本质上是对内容进行混淆。变量和函数名会被重命名为更短的值，此外还会进行其他大小优化。这不是一种安全的混淆方案，但它确实使文件变得极其难以阅读。

#### BundlerMinifier 项目

在早期版本中，.NET Core 项目的捆绑和压缩似乎一直在不断变化。团队最终确定了由 Mads Kristensen 创建的 `BundlerMinifier` 项目。它既可以作为 Visual Studio 扩展运行，也可以作为 .NET Core CLI 的 NuGet 包运行。更多信息可以在这里找到：[`https://github.com/madskristensen/BundlerMinifier`](https://github.com/madskristensen/BundlerMinifier) 。

注意

# .NET Core 和 VS2017 仍然支持 Gulp、Grunt、WebPack 以及许多其他构建工具

由于模板支持的生命周期（LTS 版本为三年）以及 JavaScript 社区情绪的快速变化，微软放弃了选择特定框架作为默认框架。第 6 章涵盖了多个客户端构建工具，包括 Gulp、Grunt 和 WebPack。

## 配置捆绑与压缩

`bundleconfig.json` 文件配置了目标文件和输出文件。默认配置如下所示：

```
// 为项目配置捆绑和压缩。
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

每个 JSON 块至少定义了输入文件（支持通配符）以及输出捆绑和/或压缩文件的名称和位置。例如，此文件列表中的第一个块获取 `site.css` 文件并创建名为 `site.min.css` 的压缩版本。如果 `inputFiles` 数组中有多个文件（或使用了通配符），则列出的所有文件都将捆绑到输出文件中。第二个块对 `site.js` 文件执行相同操作，并显示了可选的 `minify` 和 `sourceMap` 参数。这两个参数都是可选的。此处显示它们设置为各自的默认值，仅用于说明目的。`sourceMap` 选项用于从输入的 JavaScript 文件创建源映射文件。

### 添加要捆绑和压缩的文件

随可下载代码提供的 Bootstrap 文件已经过压缩，因此无需将它们添加到 `bundleconfig.json` 文件中。之前创建的两个 JavaScript 文件（但仍然是空的）则需要添加。将以下内容添加到 `bundleconfig.json` 文件中：

```
{
"outputFileName": "wwwroot/js/validations/validations.min.js",
"inputFiles": [
"wwwroot/js/validations/*.js"
],
"minify": {
"enabled": true,
"renameLocals": true
},
"sourceMap": false
}
```

此块配置 `BundlerMinifier` 压缩 `wwwroot/js/validations` 目录中找到的任何 `.js` 文件，然后将它们捆绑到 `validations.min.js` 中。此文件暂时不会创建，因为空文件（或不存在的文件）会被忽略。当源文件包含内容时，它们将被捆绑并压缩到输出文件中。

## Visual Studio 集成

通过选择“工具” ➤ “扩展和更新”，然后在对话框左侧选择“已安装”，检查 Visual Studio 中安装的 `BundlerMinifier` 扩展版本。如果未安装该扩展，请选择“联机” ➤ “Visual Studio 库”。它应该会出现在最受欢迎的扩展的第一页，如果没有，请在搜索框中输入 `Bundler` 进行搜索，如图 4-7 所示。如果您的机器上安装的版本有更新，它将出现在“更新”部分。将扩展安装或更新到最新版本，在撰写本文时，该版本为 2.2.307。这可能需要重启 Visual Studio。

![A416920_1_En_4_Fig7_HTML.jpg](img/A416920_1_En_4_Fig7_HTML.jpg)

图 4-7. 添加 BundlerMinifier 扩展

### 更改时捆绑

要配置捆绑和压缩以监视更改，请在解决方案资源管理器中右键单击项目名称，然后选择“Bundler & Minifier”。确保选中“生成输出文件”，如图 4-8 所示。

![A416920_1_En_4_Fig8_HTML.jpg](img/A416920_1_En_4_Fig8_HTML.jpg)

图 4-8. 添加 BundlerMinifier 扩展

选中此选项会为 `bundleconfig.json` 中引用的文件添加一个监视器。要测试此功能，请导航到 `wwwroot` 下的 `css` 目录，并删除 `site.min.css` 文件。打开 `site.css` 文件，对其进行一个无关紧要的更改（例如添加一个空格，或键入一个字符然后按退格键删除），然后保存。`site.min.css` 文件会重新生成。

### 生成时捆绑

有两种方法可以在 VS2017 生成项目时启用捆绑。第一种是右键单击 `bundleconfig.json` 文件，选择“Bundler & Minifier”，然后选中“在生成时启用捆绑…”选项，如图 4-9 所示。

![A416920_1_En_4_Fig9_HTML.jpg](img/A416920_1_En_4_Fig9_HTML.jpg)

图 4-9. 在生成时启用捆绑

这会下载另一个 NuGet 包，该包将 `BundlerMinifier` 挂钩到 MSBuild 进程中。您需要确认安装，如图 4-10 所示。

![A416920_1_En_4_Fig10_HTML.jpg](img/A416920_1_En_4_Fig10_HTML.jpg)

图 4-10. 添加对 MSBuild 集成的支持

### 使用任务运行器资源管理器

任务运行器资源管理器也可用于将捆绑任务绑定到生成过程中。任务运行器资源管理器是 Mads Kristensen 创建的另一个 Visual Studio 扩展，但现在已成为 Visual Studio 的一部分。它可以将命令行调用绑定到 MSBuild 进程中。通过选择“工具” ➤ “任务运行器资源管理器”打开它。资源管理器的左侧显示可用的命令，右侧显示已分配的绑定（目前没有），如图 4-11 所示。

![A416920_1_En_4_Fig11_HTML.jpg](img/A416920_1_En_4_Fig11_HTML.jpg)

图 4-11. 在生成时启用捆绑

要分配绑定，请右键单击“更新所有文件”命令，然后选择“绑定” ➤ “生成后”，如图 4-12 所示。

![A416920_1_En_4_Fig12_HTML.jpg](img/A416920_1_En_4_Fig12_HTML.jpg)

图 4-12. 每次生成后更新所有文件

为了清理输出文件，请分配“生成前”和“清理”绑定。这将在生成开始前或执行 `clean` 命令时删除压缩和捆绑的文件。

## .NET Core CLI 集成

除了与 Visual Studio 集成之外，`BundlerMinifier` 还可以通过使用 `BundlerMinifier.Core` NuGet 包与 .NET Core CLI 配合使用。通过打开 NuGet 包管理器并搜索 `BundlerMinifier.Core` 来确认可用版本。在撰写本文时，当前版本是 2.2.301，略落后于 VS 扩展。通过在解决方案资源管理器中右键单击项目名称，然后选择“编辑 SpyStoreMVC.csproj”来打开 `SpyStoreMVC.csproj` 文件。添加以下标记：

清理和更新过程也可以从包管理器控制台运行。打开包管理器控制台，导航到包含项目文件的目录，然后执行以下命令：

```
dotnet bundle
```

要删除所有生成的文件，请输入 `clean` 命令，如下所示：

```
dotnet bundle clean
```

## 创建 Web 服务定位器

之前，RESTful 服务的 URL 和端口已添加到 `appsettings.json` 文件中。现在是时候利用配置系统创建一个调用，将该值暴露给应用程序的其余部分。该类将被挂接到 DI 框架中，以便可以将其注入到任何需要 URL 和端口信息的类中。

### 创建 IWebServiceLocator 接口

在 `SpyStore.MVC` 项目中创建一个名为 `Configuration` 的新目录。在此目录中，创建一个名为 `IWebServiceLocator` 的接口，清除模板代码，并添加以下内容：

```
namespace SpyStore.MVC.Configuration
{
public interface IWebServiceLocator
{
string ServiceAddress { get; }
}
}
```

### 创建 WebServiceLocator 类

在 `Configuration` 目录中，创建另一个名为 `WebServiceLocator.cs` 的类。清除该类中的代码并添加以下内容（包括 `using` 语句）：

```csharp
using Microsoft.Extensions.Configuration;
namespace SpyStore.MVC.Configuration
{
public class WebServiceLocator : IWebServiceLocator
{
public WebServiceLocator(IConfigurationRoot config)
{
var customSection = config.GetSection(nameof(WebServiceLocator));
ServiceAddress = customSection?.GetSection(nameof(ServiceAddress))?.Value;
}
public string ServiceAddress { get; }
}
}
```

构造函数从 DI 容器中获取一个 `IConfigurationRoot` 实例，并使用它从 `appsettings.json` 文件中获取 Web 服务 URL 的值。

### 将 WebServiceLocator 类添加到 DI 容器

最后一步是将 `WebServiceLocator` 添加到 DI 容器。打开 `Startup.cs` 并在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.MVC.Configuration;
```

接下来，导航到 `ConfigureServices` 方法，并在调用 `AddMvc` 之前添加以下行：

```csharp
services.AddSingleton();
```

当应用程序中的代码请求类型为 `IWebServiceLocator` 的参数时，将提供 `WebServiceLocator` 类的新实例。

## 创建 WebAPICalls 类以调用 Web API 服务

`WebApiCalls` 类将封装对上一章中构建的 Core MVC 服务的所有 API 调用。在 `SpyStore.MVC` 项目中创建一个名为 `WebServiceAccess` 的新目录，并在该目录中添加一个名为 `Base` 的子目录。

注意

如果您之前使用 .NET 调用过 Web API 服务，本节中的其余代码是相当标准的，并非 .NET Core 或 MVC 特有的。如果您觉得调用 RESTful 服务很熟悉，那么完成的文件位于本章可下载代码的 `WebServiceAccess` 目录中。将它们复制到您的项目中，然后跳到“将 WebApiCalls 类添加到 DI 容器”部分。

### 创建 IWebApiCalls 接口

在刚刚创建的 `Base` 目录中添加一个名为 `IWebApiCalls.cs` 的新接口。打开 `IWebApiCalls.cs` 接口文件，并将代码更新为以下内容：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.Models.ViewModels.Base;
namespace SpyStore.MVC.WebServiceAccess.Base
{
public interface IWebApiCalls
{
Task> GetCategoriesAsync();
Task GetCategoryAsync(int id);
Task> GetProductsForACategoryAsync(int categoryId);
Task> GetCustomersAsync();
Task GetCustomerAsync(int id);
Task> GetOrdersAsync(int customerId);
Task GetOrderDetailsAsync(int customerId, int orderId);
Task GetOneProductAsync(int productId);
Task> GetFeaturedProductsAsync();
Task> SearchAsync(string searchTerm);
Task> GetCartAsync(int customerId);
Task GetCartRecordAsync(int customerId, int productId);
Task AddToCartAsync(int customerId, int productId, int quantity);
Task UpdateCartItemAsync(ShoppingCartRecord item);
Task RemoveCartItemAsync(int customerId, int shoppingCartRecordId, byte[] timeStamp);
Task PurchaseCartAsync(Customer customer);
}
}
```

### 创建基类代码

在 `Base` 目录中，添加一个名为 `WebApiCallsBase.cs` 的类。这个类将包含执行 HTTP `Get`、`Put`、`Post` 和 `Delete` 命令的所有核心代码。将命名空间更新为以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;
using SpyStore.MVC.Configuration;
```

将类设为 `public` 和 `abstract`，然后添加类级变量来保存 Web 服务的 URI 以及服务控制器的核心 URI。代码应如下所示：

```csharp
namespace SpyStore.MVC.WebServiceAccess.Base
{
public abstract class WebApiCallsBase
{
protected readonly string ServiceAddress;
protected readonly string CartBaseUri;
protected readonly string CategoryBaseUri;
protected readonly string CustomerBaseUri;
protected readonly string ProductBaseUri;
protected readonly string OrdersBaseUri;
}
}
```

`WebServiceLocator` 用于获取 Web 服务的基础 URL，而此类获取 `WebServiceLocator` 实例的最佳方式是通过依赖注入。创建一个接受 `IWebServiceLocator` 实例的 `protected` 构造函数，并使用它来获取基础 URI。接下来，构造函数构建控制器 URI，如下所示：

```csharp
protected WebApiCallsBase(IWebServiceLocator settings)
{
ServiceAddress = settings.ServiceAddress;
CartBaseUri = $"{ServiceAddress}api/ShoppingCart/";
CategoryBaseUri = $"{ServiceAddress}api/category/";
CustomerBaseUri = $"{ServiceAddress}api/customer/";
ProductBaseUri = $"{ServiceAddress}api/product/";
OrdersBaseUri = $"{ServiceAddress}api/orders/";
}
```

#### 实现基础 HTTP Get 调用

第一组方法用于 `Get` 调用。`GetJsonFromGetResponseAsync` 方法负责执行对服务的调用，并以 JSON 格式返回响应消息的内容。`GetItemAsync` 和 `GetItemListAsync` 调用 `GetJsonFromGetResponseAsync` 方法，分别返回单个项目或项目列表。这两个方法都使用了 `System.Net.HTTP` 命名空间中的 `GetAsync` 辅助方法。此辅助方法及其三个同类方法（`PostAsync`、`PutAsync` 和 `DeleteAsync`）是从头创建 `HttpRequestMessage` 并在 `HttpClient` 上执行 `Send` 操作的快捷方式。以下是需要添加到基类中的三个方法：

# 实现基础 HTTP 方法

## 实现基础 HTTP Get 调用

首先，我们创建用于处理 HTTP Get 调用的方法。`GetJsonFromGetResponseAsync` 方法执行请求，检查响应是否成功，然后返回消息正文的内容。`GetItemAsync` 和 `GetItemListAsync` 方法使用此方法来反序列化响应。

```csharp
internal async Task<string> GetJsonFromGetResponseAsync(string uri)
{
    try
    {
        using (var client = new HttpClient())
        {
            var response = await client.GetAsync(uri);
            if (!response.IsSuccessStatusCode)
            {
                throw new Exception($"The Call to {uri} failed.  Status code: {response.StatusCode}");
            }
            return await response.Content.ReadAsStringAsync();
        }
    }
    catch (Exception ex)
    {
        //Do something intelligent here
        Console.WriteLine(ex);
        throw;
    }
}
internal async Task<T> GetItemAsync<T>(string uri) where T : class, new()
{
    try
    {
        var json = await GetJsonFromGetResponseAsync(uri);
        return JsonConvert.DeserializeObject<T>(json);
    }
    catch (Exception ex)
    {
        //Do something intelligent here
        Console.WriteLine(ex);
        throw;
    }
}
internal async Task<List<T>> GetItemListAsync<T>(string uri) where T : class, new()
{
    try
    {
        return JsonConvert.DeserializeObject<List<T>>(await GetJsonFromGetResponseAsync(uri));
    }
    catch (Exception ex)
    {
        //Do something intelligent here
        Console.WriteLine(ex);
        throw;
    }
}
```

## 实现基础 HTTP Post 和 Put 调用

接下来要创建的方法用于处理来自 `Post` 和 `Put` 调用的响应消息。在这两种情况下，都会执行一个请求，检查响应是否成功，然后返回消息正文的内容。`ExecuteRequestAndProcessResponse` 的代码如下所示：

```csharp
protected static async Task<string> ExecuteRequestAndProcessResponse(
    string uri, Task<HttpResponseMessage> task)
{
    try
    {
        var response = await task;
        if (!response.IsSuccessStatusCode)
        {
            throw new Exception($"The Call to {uri} failed.  Status code: {response.StatusCode}");
        }
        return await response.Content.ReadAsStringAsync();
    }
    catch (Exception ex)
    {
        //Do something intelligent here
        Console.WriteLine(ex);
        throw;
    }
}
```

下一个辅助方法创建 `StringContent` 类的实例，用于格式化请求消息的有效负载：

```csharp
protected StringContent CreateStringContent(string json)
{
    return new StringContent(json, Encoding.UTF8, "application/json");
}
```

`SubmitPostRequestAsync` 和 `SubmitPutRequestAsync` 使用 `PostAsync` 和 `PutAsync` 辅助方法（以及 `CreateStringContent` 辅助方法）来创建各自的任务。然后将这些任务发送到 `ExecuteRequestAndProcessResponse` 方法进行处理。以下是这些方法：

```csharp
protected async Task<string> SubmitPostRequestAsync(string uri, string json)
{
    using (var client = new HttpClient())
    {
        var task = client.PostAsync(uri, CreateStringContent(json));
        return await ExecuteRequestAndProcessResponse (uri, task);
    }
}
protected async Task<string> SubmitPutRequestAsync(string uri, string json)
{
    using (var client = new HttpClient())
    {
        Task<HttpResponseMessage> task = client.PutAsync(uri, CreateStringContent(json));
        return await ExecuteRequestAndProcessResponse (uri, task);
    }
}
```

## 实现基础 HTTP Delete 调用

要添加的最后一个基础方法是用于执行 HTTP Delete 的。这个方法相当直接，因为 `Delete` 请求没有正文，也不返回任何内容。将以下代码添加到基类中：

```csharp
protected async Task SubmitDeleteRequestAsync(string uri)
{
    try
    {
        using (var client = new HttpClient())
        {
            Task<HttpResponseMessage> deleteAsync = client.DeleteAsync(uri);
            var response = await deleteAsync;
            if (!response.IsSuccessStatusCode)
            {
                throw new Exception(response.StatusCode.ToString());
            }
        }
    }
    catch (Exception ex)
    {
        //Do something intelligent here
        Console.WriteLine(ex);
        throw;
    }
}
```

# 创建 `WebApiCalls` 类

接下来，在 `WebServiceAccess` 目录中创建一个名为 `WebApiCalls.cs` 的类。在文件顶部添加以下 `using` 语句：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Newtonsoft.Json;
using SpyStore.MVC.Configuration;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.Models.ViewModels.Base;
using SpyStore.MVC.WebServiceAccess.Base;
```

继承自 `WebApiCallsBase` 并实现 `IWebApiCalls` 接口。让公共构造函数接受一个 `IWebServiceLocator` 实例，并将其传递给基类构造函数。代码应如下所示：

```csharp
public class WebApiCalls : WebApiCallsBase, IWebApiCalls
{
    public WebApiCalls(IWebServiceLocator settings) : base(settings)
    {
    }
}
```

该类中的方法使用从控制器传递的特定值来调用基类方法。下面列表中的每个方法都以描述对 Web API 服务的实际调用的注释开头，然后是进行调用的实际代码。输入以下代码（或从可下载文件中复制）：

```
public async Task> GetCartAsync(int customerId)
{
    // http://localhost:40001/api/ShoppingCart/0
    return await GetItemListAsync($"{CartBaseUri}{customerId}");
}
public async Task GetCartRecordAsync(int customerId, int productId)
{
    // http://localhost:40001/api/ShoppingCart/0/0
    return await GetItemAsync(
        $"{CartBaseUri}{customerId}/{productId}");
}
public async Task AddToCartAsync(int customerId, int productId, int quantity)
{
    //http://localhost:40001/api/shoppingcart/{customerId} HTTPPost
    //注意：ProductId 和 Quantity 在请求体中
    //http://localhost:40001/api/shoppingcart/0 {"ProductId":22,"Quantity":2}
    //            Content-Type:application/json
    string uri = $"{CartBaseUri}{customerId}";
    string json = $"{{\"ProductId\":{productId},\"Quantity\":{quantity}}}";
    return await SubmitPostRequestAsync(uri, json);
}
public async Task PurchaseCartAsync(Customer customer)
{
    //购买：http://localhost:40001/api/shoppingcart/{customerId}/buy HTTPPost
    //注意：Customer 在请求体中
    //{ "Id":1,"FullName":"Super Spy","EmailAddress":"spy@secrets.com"}
    //  http://localhost:40001/api/shoppingcart/0/buy
    var json = JsonConvert.SerializeObject(customer);
    var uri = $"{CartBaseUri}{customer.Id}/buy";
    return int.Parse(await SubmitPostRequestAsync(uri, json));
}
public async Task UpdateCartItemAsync(ShoppingCartRecord item)
{
    //更改购物车项目（数量）：http://localhost:40001/api/shoppingcart/{customerId}/{id} HTTPPut
    //   注意：Id、CustomerId、ProductId、TimeStamp、DateCreated 和 Quantity 在请求体中
    //{"Id":0,"CustomerId":0,"ProductId":32,"Quantity":2,
    //   "TimeStamp":"AAAAAAAA86s=","DateCreated":"1/20/2016"}
    //http://localhost:40001/api/shoppingcart/0/AAAAAAAA86s=
    string uri = $"{CartBaseUri}{item.CustomerId}/{item.Id}";
    var json = JsonConvert.SerializeObject(item);
    return await SubmitPutRequestAsync(uri, json);
}
public async Task RemoveCartItemAsync(
    int customerId, int shoppingCartRecordId, byte[] timeStamp)
{
    //移除购物车项目：
    //  http://localhost:40001/api/shoppingcart/{customerId}/{id}/{TimeStamp} HTTPDelete
    //  http://localhost:40001/api/shoppingcart/0/0/AAAAAAAA1Uc=
    var timeStampString = JsonConvert.SerializeObject(timeStamp);
    var uri = $"{CartBaseUri}{customerId}/{shoppingCartRecordId}/{timeStampString}";
    await SubmitDeleteRequestAsync(uri);
}
public async Task> GetCategoriesAsync()
{
    //http://localhost:40001/api/category
    return await GetItemListAsync(CategoryBaseUri);
}
public async Task GetCategoryAsync(int id)
{
    //http://localhost:40001/api/category/{id}
    return await GetItemAsync($"{CategoryBaseUri}{id}");
}
public async Task> GetProductsForACategoryAsync(int categoryId)
{
    // http://localhost:40001/api/category/{categoryId}/products
    var uri = $"{CategoryBaseUri}{categoryId}/products";
    return await GetItemListAsync(uri);
}
public async Task> GetCustomersAsync()
{
    //获取所有客户：http://localhost:40001/api/customer
    return await GetItemListAsync($"{CustomerBaseUri}");
}
public async Task GetCustomerAsync(int id)
{
    //获取单个客户：http://localhost:40001/api/customer/{id}
    //http://localhost:40001/api/customer/1
    return await GetItemAsync($"{CustomerBaseUri}{id}");
}
public async Task> GetFeaturedProductsAsync()
{
    // http://localhost:40001/api/product/featured
    return await GetItemListAsync($"{ProductBaseUri}featured");
}
public async Task GetOneProductAsync(int productId)
{
    // http://localhost:40001/api/product/{id}
    return await GetItemAsync($"{ProductBaseUri}{productId}");
}
public async Task> GetOrdersAsync(int customerId)
{
    //获取订单历史：http://localhost:40001/api/orders/{customerId}
    return await GetItemListAsync($"{OrdersBaseUri}{customerId}");
}
public async Task GetOrderDetailsAsync(
    int customerId, int orderId)
{
    //获取订单详情：http://localhost:40001/api/orders/{customerId}/{orderId}
    var url = $"{OrdersBaseUri}{customerId}/{orderId}";
    return await GetItemAsync(url);
}
public async Task> SearchAsync(string searchTerm)
{
    var uri = $"{ServiceAddress}api/search/{searchTerm}";
    return await GetItemListAsync(uri);
}
```

### 将 `WebApiCalls` 类添加到 DI 容器

最后一步是将 `WebApiCalls` 添加到 DI 容器。打开 `Startup.cs` 并在文件顶部添加以下 `using` 语句：

```
using SpyStore.MVC.WebServiceAccess;
using SpyStore.MVC.WebServiceAccess.Base;
```

接下来，导航到 `ConfigureServices` 方法并添加以下行（在添加 `WebServiceLocator` 类的行之后）：

```
services.AddSingleton();
```

## 添加虚假身份验证

`SpyStore.MVC` 应用程序使用一种虚假的安全机制，该机制会自动“登录”数据库中示例数据中包含的单个用户。这个虚假的身份验证系统非常简单——一个用于调用 Web 服务以获取客户信息的类，以及一个用于设置客户 ID 和名称的 `ViewBag` 属性的操作过滤器。

注意

如果您是 ASP.NET MVC 的新手，`ViewBag` 是 `ViewData` 对象的一个动态包装器，允许将数据从控制器传递到视图。这是数据的单向传递，因此占用空间非常小且生命周期很短。

### 构建身份验证辅助类

在 `SpyStore.MVC` 项目中创建一个名为 `Authentication` 的新目录，并在该目录中添加一个名为 `IAuthHelper.cs` 的接口。清除现有代码并将其替换为以下内容：

```
using Microsoft.AspNetCore.Http;
using SpyStore.Models.Entities;
namespace SpyStore.MVC.Authentication
{
public interface IAuthHelper
{
Customer GetCustomerInfo();
}
}
```

接下来，向该目录添加一个名为 `AuthHelper.cs` 的类。清除现有代码并将其替换为以下内容：

```
using System;
using System.Linq;
using Microsoft.AspNetCore.Http;
using SpyStore.MVC.WebServiceAccess.Base;
using SpyStore.Models.Entities;
namespace SpyStore.MVC.Authentication
{
public class AuthHelper : IAuthHelper
{
private readonly IWebApiCalls _webApiCalls;
public AuthHelper(IWebApiCalls webApiCalls)
{
_webApiCalls = webApiCalls;
}
public Customer GetCustomerInfo()
{
return _webApiCalls.GetCustomersAsync().Result.FirstOrDefault();
}
}
}
```

该类实现了 `IAuthHelper` 接口，这使得它可以从 DI 容器中加载。构造函数接受一个 `IWebApiCalls` 接口的实例（该实例也从 DI 容器加载），然后将其分配给一个类级别的变量。`GetCustomerInfo` 方法返回它找到的第一个客户记录。

### 将 AuthHelper 类添加到 DI 容器

通过打开 `Startup.cs` 文件并在文件顶部添加以下 `using` 语句，将 `AuthHelper` 类添加到 DI 容器：

```
using SpyStore.MVC.Authentication;
```

接下来，导航到 `ConfigureServices` 方法，并在添加 `WebApiCalls` 类的代码行之后添加以下代码行：

```
services.AddSingleton();
```

整个方法应如下所示：

```
public void ConfigureServices(IServiceCollection services)
{
// 添加框架服务。
services.AddSingleton(_ => Configuration);
services.AddSingleton();
services.AddSingleton();
services.AddSingleton();
services.AddMvc();
}
```

### 为伪造身份验证创建操作筛选器

在第 3 章中，你构建了一个异常筛选器来捕获操作方法中任何未处理的异常。操作筛选器与之非常相似。它们不是捕获异常，而是有两个事件处理程序——一个在操作方法执行之前触发，另一个在操作方法执行之后触发。与异常筛选器一样，操作筛选器可以应用于单个操作、控制器或整个应用程序。

在 `SpyStore.MVC` 项目中创建一个名为 `Filters` 的新目录，并添加一个名为 `AuthActionFilter.cs` 的新类。在类的顶部添加以下 `using` 语句：

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using SpyStore.MVC.Authentication;
```

接下来，将类更改为公共类并实现 `IActionFilter` 接口，如下所示：

```
public class AuthActionFilter : IActionFilter
{
public void OnActionExecuting(ActionExecutingContext context)
{
// 在操作执行之前执行某些操作
}
public void OnActionExecuted(ActionExecutedContext context)
{
// 在操作执行之后执行某些操作
}
}
```

该筛选器需要注入一个 `IAuthHelper` 实例。创建一个以 `IAuthHelper` 为参数的构造函数。在构造函数中，将注入的实例分配给一个类级别变量，如下所示：

```
private IAuthHelper _authHelper;
public AuthActionFilter(IAuthHelper authHelper)
{
_authHelper = authHelper;
}
```

`ActionExecutingContext` 允许访问当前的 `HTTPContext`，进而允许访问当前的 `HTTPRequest`（如果需要）和 MVC `ViewBag`。该方法的目的是从 `Customer` 记录中获取 `Id` 和 `FullName` 值，并将它们放入 `ViewBag` 中。此处显示了整个方法：

```
public void OnActionExecuting(ActionExecutingContext context)
{
var viewBag = ((Controller)context.Controller).ViewBag;
var customer = _authHelper.GetCustomerInfo();
viewBag.CustomerId = customer.Id;
viewBag.CustomerName = customer.FullName;
}
```

将服务注入筛选器的另一种方法是使用 `RequestServices` 方法，该方法提供对 DI 容器中所有服务的访问，如下行所示：

```
(IAuthHelper)context.HttpContext.RequestServices.GetService(typeof(IAuthHelper));
```

### 为所有操作添加操作筛选器

打开 `Startup.cs` 并在文件顶部添加以下 `using` 语句：

```
using SpyStore.MVC.Filters;
```

接下来，导航到 `ConfigureServices` 方法。将 `services.AddMvc` 行更改为以下内容：

```
services.AddMvc(config => {
config.Filters.Add(
new AuthActionFilter(services.BuildServiceProvider().GetService()));
});
```

这将为应用程序中的所有操作设置 `AuthActionFilter`。

## 添加视图模型

正如在创建数据访问层时所讨论的，视图模型将不同的基础模型组合到一个实体类中，以便在层之间传递数据时提供便利。除了已创建的视图模型之外，UI 还需要一些额外的视图模型。

在 `SpyStore.MVC` 项目的根目录中创建一个名为 `ViewModels` 的新目录。在 `ViewModels` 目录中创建一个名为 `Base` 的子目录，并添加一个名为 `CartViewModelBase.cs` 的新类。在类的顶部添加以下 `using` 语句：

```
using System.ComponentModel.DataAnnotations;
using Newtonsoft.Json;
using SpyStore.Models.ViewModels.Base;
```

使此类成为公共类并继承自 `ProductAndCategoryBase`。添加以下属性和特性，使类看起来像这样：

```csharp
public class CartViewModelBase : ProductAndCategoryBase
{
    public int? CustomerId { get; set; }
    [DataType(DataType.Currency), Display(Name = "总计")]
    public decimal LineItemTotal { get; set; }
    public string TimeStampString =>
        TimeStamp != null ? JsonConvert.SerializeObject(TimeStamp).Replace("\"",""):string.Empty;
}
```

`TimeStampString` 属性将 `TimeStamp` 字节数组序列化为字符串值，以便在视图中更易于使用。

### 添加 `AddToCartViewModel`

接下来，在 `ViewModels` 目录中，添加一个名为 `AddToCartViewModel.cs` 的新类。添加以下 `using` 语句：

```csharp
using SpyStore.MVC.ViewModels.Base;
```

使该类成为公共类，继承自 `CartViewModelBase`，并添加一个属性：

```csharp
public class AddToCartViewModel :CartViewModelBase
{
    public int Quantity { get; set; }
}
```

### 添加 `CartRecordViewModel`

添加另一个名为 `CartRecordViewModel.cs` 的类，并按如下方式更新代码：

```csharp
using SpyStore.MVC.ViewModels.Base;
namespace SpyStore.MVC.ViewModels
{
    public class CartRecordViewModel : CartViewModelBase
    {
        public int Quantity { get; set; }
    }
}
```

你可能想知道为什么有两个具有完全相同属性但名称不同的类。原因是这些类使用的业务规则略有不同。在下一章向应用程序添加验证时，这一点将变得清晰。

### 添加 `CartViewModel`

再添加一个名为 `CartViewModel` 的类，并更新 `using` 语句和属性以匹配以下内容：

```csharp
using SpyStore.Models.Entities;
using System.Collections.Generic;
namespace SpyStore.MVC.ViewModels
{
    public class CartViewModel
    {
        public Customer Customer { get; set; }
        public IList<CartRecordViewModel> CartRecords { get; set; }
    }
}
```

### 源代码

本章中 `SpyStore.MVC` 解决方案的部分可以在下载文件的 `Chapter 04` 子目录中找到。

## 总结

本章介绍了 Core MVC Web 应用程序，并涵盖了 Core MVC RESTful 服务与 Core MVC Web 应用程序在项目结构上的一些差异。针对 SpyStore MVC 应用程序，对项目结构进行了详细说明和适当更新。重新讨论了路由，探讨了属性路由与直接将路由添加到路由表之间的差异。重新讨论了控制器和操作，以涵盖 MVC Web 应用程序的附加功能，并介绍了视图，以及显示模板和编辑器模板。

接下来的两个部分涵盖了使用 Bower 管理客户端包以及使用 BundlerMinifier 处理 JavaScript 和 CSS 文件的捆绑与压缩的基础设施项目。

利用配置服务构建了 Web 服务定位器。所有对 RESTful 服务的 API 调用都是在 `WebAPICalls` 类及其基类中创建的。接着，利用这些创建了伪造的身份验证处理程序和操作筛选器。最后，创建了应用程序的视图模型。

在下一章中，将利用所有这些基础工作来创建 SpyStore MVC Web 应用程序。