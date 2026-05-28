# 1. ASP.NET Core 简介

本章向您介绍 ASP.NET Core 的基础知识。它讨论了 ASP.NET Core 中可用的主要开发选项，即 MVC、Razor Pages 和 Web API。由于您将在后续章节中大量使用 ASP.NET Core 项目，因此学习如何使用 Visual Studio IDE 创建 ASP.NET Core Web 应用程序是值得的。为此，本章将帮助您：

*   了解 ASP.NET Core 中可用的主要开发选项。

*   创建一个 ASP.NET Core MVC 应用程序。

*   创建一个 ASP.NET Core Razor Pages 应用程序。

*   创建一个 ASP.NET Core Web API 应用程序。

*   安装 Northwind 示例数据库。

## ASP.NET Core 概述

ASP.NET Core 是一个用于构建现代 Web 应用程序和服务的框架。它是 .NET Core 的一部分，并且是一个跨平台的开源框架。这意味着你可以针对所有主流操作系统（如 Windows、Linux 和 macOS）开发和部署你的 Web 应用程序。

ASP.NET Core 是一个经过重新设计和编写的框架，用于构建现代 Web 应用程序。虽然我们不会在此讨论该框架的每一个特性，但其一些重要的技术特性列举如下：

*   **跨平台框架**。你可以在 Windows、Linux 和 macOS 上开发和运行 Web 应用程序。

*   **开源**，拥有广泛的社区参与。

*   **内置依赖注入（DI）框架**。

*   ASP.NET Core 包含一个名为 `Kestrel` 的内置 Web 服务器。你可以单独使用 `Kestrel`，也可以将你的 Web 应用程序托管在 `IIS`、`Nginx` 或 `Apache` 下。

*   **多种 UI 开发选项**，包括 MVC、Razor Pages 和 Blazor。（当然，你也可以使用客户端 JavaScript 框架来开发前端。）

*   **统一的编程模型**，适用于 MVC Web 应用程序和 Web API。

*   **高性能的模块化请求管道**，适用于现代、云优化的应用程序。

图 1-1 展示了 ASP.NET Core 的层次结构。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig1_HTML.jpg](img/481875_1_En_1_Fig1_HTML.jpg)

图 1-1

.NET Core 和 ASP.NET Core 的层次结构

如图 1-1 所示，最底层是操作系统。由于 .NET Core 是一个跨平台框架，这可以是 Windows、Linux 或 macOS。无论底层操作系统如何，你的 Web 应用程序代码都将保持一致。

要开发和运行 .NET Core 应用程序，你必须拥有语言编译器和其他必要的运行时组件。当你在机器上安装 .NET Core 时，它们会被一并安装。

下一层主要由 .NET Core 库和框架级服务组成。这些库为你提供了多种功能，包括数据类型和文件 IO。ASP.NET Core 使用了 .NET Core 库，因此显示在该层之上。

ASP.NET Core 提供了三种主要的开发选项，即 ASP.NET Core MVC、ASP.NET Core Razor Pages 和 ASP.NET Core Web API。这些选项构成了图表的顶层。

ASP.NET Core 是考虑到模块化而构建的。大多数 ASP.NET Core 应用程序（MVC/Razor Pages/Web API）都使用了位于 `NuGet` 包中的功能。

从上述讨论中，你知道有三种主要的开发选项——MVC、Razor Pages 和 Web API。在我们深入代码级细节之前，让我们简要地讨论一下它们。

### 注意

你也可以使用 `Blazor` 通过 C#、HTML 和 CSS 构建交互式富客户端 UI。然而，`Blazor` 是 ASP.NET Core 家族中相对较新的成员，因此本章不讨论它。你将在第 8 章中了解更多关于 `Blazor` 的内容。

### ASP.NET Core MVC

ASP.NET Core MVC 允许你使用模型-视图-控制器（MVC）模式构建 Web 应用程序。虽然对 MVC 模式的详细讨论超出了本书的范围，但下面将简要讨论适用于 ASP.NET Core 的 MVC。

使用 ASP.NET Core MVC 构建的 Web 应用程序的职责分为三个组件：模型、视图和控制器。模型代表应用程序的数据，可以是原始类型到复杂对象的任何东西。视图容纳应用程序的用户界面（UI），通常显示模型持有的数据。视图还接受用户输入和命令。控制器在模型和视图之间进行协调。它的工作是准备视图所需的模型，并根据视图捕获的用户输入和命令采取行动。它还通过决定接下来向用户发送哪个模型和视图来决定程序流程。因此，控制器可能需要处理许多模型和许多视图。最终用户从不直接与模型和视图打交道；而是调用控制器。

图 1-2 展示了模型、视图和控制器之间的关系。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig2_HTML.jpg](img/481875_1_En_1_Fig2_HTML.jpg)

图 1-2

应用于 ASP.NET Core MVC 的 MVC 模式

就 ASP.NET Core MVC 而言，模型通常采用 C# 对象的形式，并且通常包含来自某些数据存储（如 SQL Server）的数据。视图以 `.cshtml` 文件的形式存在，主要包含标记和 Razor 代码。控制器是一个 C# 类，通常包含一个或多个称为操作方法的方法。如前所述，控制器的职责由其操作方法完成。最终用户调用控制器来完成某些工作。

当你的程序流程复杂且涉及多个模型和视图时，ASP.NET Core MVC 是一个很好的开发选择。它也是基于 Ajax 的场景和单页应用程序（SPA）的首选开发选项。

### ASP.NET Core Razor Pages

ASP.NET Core Razor Pages 允许你构建使用类似模型-视图-视图模型（MVVM）模式的 Web 应用程序。模型-视图-视图模型模式将应用程序功能分为三个组件：模型、视图和 ViewModel。MVC 和 MVVM 之间的显著区别在于缺少单独的控制器类。

在 MVVM 中，模型和视图具有与 MVC 模式中相同的职责。ViewModel 与视图密切相关，负责视图特定的事情，如数据绑定、UI 事件处理和 UI 通知。它封装了视图特定的数据和行为。它还在必要时更新底层数据模型。

图 1-3 展示了适用于 Razor Pages 的 MVVM。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig3_HTML.jpg](img/481875_1_En_1_Fig3_HTML.jpg)

图 1-3

应用于 ASP.NET Core Razor Pages 的 MVVM 模式

就 ASP.NET Core Razor Pages 而言，视图位于 `.cshtml` 文件中，就像 MVC 应用程序一样。对于每个视图，都有一个 `PageModel`（来自 MVVM 的 ViewModel）C# 类，它包含可绑定的属性和称为处理程序的表单处理操作。`PageModel` 类还处理数据模型以更新或获取应用程序数据。

Razor Pages 是页面导向场景且程序流程简单的首选开发选项。缺少控制器类也使得它们的代码组织更简单。

### ASP.NET Core Web API

ASP.NET Core Web API 采用了与 MVC 应用程序相同的基于控制器的编程模型。然而，它们不包含任何视图。Web API 使用 REST（表述性状态转移）指南来公开特定功能。通常，一个 Web API 由一个包含五个操作的控制器组成。这些操作处理 HTTP 动词，即 GET、POST、PUT 和 DELETE。Web API 操作包含当使用特定 HTTP 动词调用 Web API 时你想要执行的逻辑。

一旦 Web API 准备就绪，它就会被托管在服务器上，以便客户端应用程序可以消费它。客户端可以是任何类型的应用程序，例如 JavaScript 应用程序、服务器端 Web 应用程序，甚至是桌面应用程序。

图 1-4 展示了 Web API 的架构。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig4_HTML.jpg](img/481875_1_En_1_Fig4_HTML.jpg)

图 1-4

实现 REST 指南的 Web API

如图 1-4 所示，一个 Web API 是一个名为 `CustomerApiController` 的控制器，它包含五个操作：`Select()`、`SelectByID()`、`Insert()`、`Update()` 和 `Delete()`。操作名称可以是任意的，但它们会被映射到某个 HTTP 动词。例如，`Select()` 操作被映射到处理 GET 动词，`Insert()` 操作被映射到处理 POST 动词，以此类推。

同时请注意这些操作的参数。`Select()` 有两种可能的变体——一种不接受参数，另一种接受一个资源的 ID 作为其参数。前一种变体旨在检索多个资源的信息，而后一种变体旨在检索与指定 ID 匹配的特定资源的信息。`Insert()` 操作接受一个对象，该对象指示要在服务器上创建的新资源。`Update()` 操作接受一个要更新的资源的 ID 以及一个包含该资源修改后值的对象。`Delete()` 操作接受一个要删除的资源的 ID。

Web API 通过一个众所周知的 URL（在此示例中为 `http://localhost/api/customer`）提供访问。然后，客户端应用程序向 Web API 发出 HTTP 请求，以尝试调用所需的功能。

在需要通过服务公开功能的场景中，Web API 非常常见。这包括基于 Ajax 的场景、单页应用程序（SPA）以及服务层。

现在你已经了解了 ASP.NET Core 中的主要开发选项，让我们使用每种选项构建一个简单的“Hello World”应用程序。

### 注意

如果你已经熟悉 Visual Studio IDE 和 ASP.NET Core 项目的使用，可以跳到第 2 章。如果你是 ASP.NET Core 开发的新手，或者最近才开始接触它，你可能希望阅读以下部分，以了解整体项目结构和代码组织。

## 创建 ASP.NET Core MVC 项目

在本节中，你将使用 ASP.NET Core MVC 创建一个“Hello World”项目。你开发的应用程序将在浏览器中输出一条消息——Hello World!——并且还允许你指定自定义消息。图 1-5 显示了应用程序的主页面。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig5_HTML.jpg](img/481875_1_En_1_Fig5_HTML.jpg)

图 1-5：“Hello World”应用程序的主页面

如图所示，页面在标题中显示了一条 Hello World! 消息，但也允许你在文本框中输入不同的消息。点击“提交”按钮后，Hello World! 将被你指定的新消息替换。如图 1-6 所示，消息被更改为 Hello Universe!。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig6_HTML.jpg](img/481875_1_En_1_Fig6_HTML.jpg)

图 1-6：消息更改为“Hello Universe!”

要开始开发此应用程序，请打开 Visual Studio，然后从启动窗口点击“创建新项目”选项（图 1-7）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig7_HTML.jpg](img/481875_1_En_1_Fig7_HTML.jpg)

图 1-7：创建新项目

这样做将打开另一个对话框，你可以在其中为新项目选择项目模板。此对话框如图 1-8 所示。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig8_HTML.jpg](img/481875_1_En_1_Fig8_HTML.jpg)

图 1-8：选择项目模板

在此对话框中选择“ASP.NET Core Web 应用程序”，然后点击“下一步”按钮。系统将要求你输入项目名称及其位置（图 1-9）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig9_HTML.jpg](img/481875_1_En_1_Fig9_HTML.jpg)

图 1-9：指定项目名称和位置

指定这些详细信息，然后点击“创建”按钮。作为最后一步，你需要选择一个 ASP.NET Core 项目模板（图 1-10）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig10_HTML.jpg](img/481875_1_En_1_Fig10_HTML.jpg)

图 1-10：选择 ASP.NET Core 项目模板

在这里，你将看到许多项目模板，例如“空”、“API”、“Web 应用程序”和“Web 应用程序（模型-视图-控制器）”。你还可以从顶部的下拉列表中选择 .NET 框架类型（.NET Core 或 .NET Framework）以及 ASP.NET Core 版本。默认情况下，这些下拉列表中将选中 .NET Core 和 ASP.NET Core 3.0。保持该选择不变。从列表中选择“空”项目模板。

“高级”部分下的“配置为 HTTPS”复选框默认处于选中状态。如果选中此复选框，项目将配置为使用 HTTPS 自签名证书。由于证书是自签名的，当你运行此类应用程序时，浏览器可能会显示安全警告。并且你需要配置浏览器以信任此证书（只需按照浏览器的说明操作即可）。如果取消选中此复选框，项目将使用 HTTP。你在本书中创建的项目可以使用任何方案（HTTP 或 HTTPS），但在大多数实际情况下，出于安全原因，你会更倾向于使用 HTTPS。现在点击“创建”来创建项目。

### 注意

虽然我们本可以为项目选择“Web 应用程序（模型-视图-控制器）”模板，但我们没有这样做，而是选择了“空”项目模板。这个选择将使你有机会学习如何自行添加应用程序所需的所有组件，而不是依赖项目模板添加的组件。

创建空项目后，通过右键单击项目，然后选择“添加 ➤ 新建文件夹”快捷菜单选项，在项目根目录下添加三个文件夹——Models、Views 和 Controllers。同时，在 Views 文件夹下添加一个名为 Home 的子文件夹。

然后右键单击 Models 文件夹，从快捷菜单中选择“添加 ➤ 类”。这将打开一个对话框，如图 1-11 所示。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig11_HTML.jpg](img/481875_1_En_1_Fig11_HTML.jpg)

图 1-11：向 Models 文件夹添加新类

将类命名为 `AppMessage`，然后点击“添加”按钮。添加类后，将清单 1-1 中所示的代码写入其中。

```
public class AppMessage
{
public string Message { get; set; }
}
清单 1-1
AppMessage 类
```

`AppMessage` 类只有一个名为 `Message` 的公共属性，它表示要在浏览器中显示的消息。

接下来，右键单击 Controllers 文件夹，从快捷菜单中选择“添加 ➤ 新建项”。这将打开“添加新项”对话框，如图 1-12 所示。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig12_HTML.jpg](img/481875_1_En_1_Fig12_HTML.jpg)

图 1-12：向项目添加新控制器

从列表中选择“控制器类”，将控制器命名为 `HomeController`，然后点击“添加”按钮。添加 `HomeController` 后，删除其中的默认 `Index()` 操作，并添加两个新操作，如清单 1-2 所示。

```
public IActionResult Index()
{
AppMessage obj = new AppMessage() {
Message = "Hello World!"
};
return View(obj);
}
[HttpPost]
public IActionResult Index(AppMessage obj)
{
ViewBag.Message = "Message changed.";
return View(obj);
}
清单 1-2
HomeController 包含两个操作
```

第一个 `Index()` 操作在首次向应用程序发出请求时被调用。在其中，你创建一个新的 `AppMessage` 对象，并将其 `Message` 属性设置为 Hello World!。此对象通过 `View()` 方法传递给视图。`View()` 方法存在于 `HomeController` 的基类——Controller 中。

### 注意

你会注意到`HomeController`类继承自`Controller`类。`Controller`基类位于`Microsoft.AspNetCore.Mvc`命名空间中。在使用ASP.NET Core MVC项目时，你需要在许多地方使用此命名空间。你还需要使用`HelloWorldMVC.Models`命名空间，以便能够使用`AppMessage`类。

第二个`Index()`操作在HTML表单被POST到服务器时被调用。此HTML表单是视图文件的一部分，你将在本节稍后创建它。此`Index()`操作接收用户输入的消息，该消息封装在`AppMessage`对象中。文本框值到`AppMessage`的`Message`属性的映射由框架通过一个称为模型绑定的过程完成。在其中，你像之前一样将对象传递给`View()`方法。此外，你还在`ViewBag`对象上设置了`Message`属性。`ViewBag`是ASP.NET Core提供的一个内置对象，用于将数据从控制器传递到视图。此`Message`值将在视图上输出。

请注意，第二个`Index()`操作使用了`[HttpPost]`特性进行修饰。`[HttpPost]`特性表示底层操作将仅针对POST请求被调用。

### 注意

在前面的代码中，你创建了`Index()`操作的两个重载。但请记住，这种重载之所以能按预期工作，是因为它们处理不同类型的请求。例如，第一个`Index()`处理对操作的初始请求，而第二个`Index()`处理表单提交的POST请求。如果你注释掉添加到第二个`Index()`上的`[HttpPost]`特性，你将收到`AmbiguousMatchException`异常，表明框架无法决定使用哪个操作。你可以使用`[ActionName]`特性来解决此问题。你将在本书后面的章节中使用`[ActionName]`。

到目前为止，你已经完成了应用程序所需的模型和控制器。让我们添加最后一部分——视图——它承载着应用程序的用户界面。

要添加视图，请右键单击`Views ➤ Home`文件夹，然后选择“添加新建项”菜单选项。这次，选择“Razor视图”，并将名称指定为`Index.cshtml`（图1-13）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig13_HTML.jpg](img/481875_1_En_1_Fig13_HTML.jpg)

图 1-13：向项目添加`Index`视图

请注意，操作的名称与视图的名称相匹配。这样，`View()`方法会假定模型将被提供给`Index`视图。

`Index`视图将使用所谓的“标记帮助器”来渲染用户界面。默认情况下，标记帮助器对视图不可用。要添加对标记帮助器的支持，请再次打开“添加新项”对话框，然后选择“Razor视图导入”（图1-14）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig14_HTML.jpg](img/481875_1_En_1_Fig14_HTML.jpg)

图 1-14：添加视图导入文件

添加视图导入文件（`_ViewImports.cshtml`）后，将以下代码行写入其中：

```
@addTagHelper *,Microsoft.AspNetCore.Mvc.TagHelpers
```

使用`@addTagHelper`指令从紧随其后的程序集中向项目添加标记帮助器。在这种情况下，内置的标记帮助器位于`Microsoft.AspNetCore.Mvc.TagHelpers`程序集中。`*`表示将添加指定程序集中的所有标记帮助器。

### 注意

在后续章节中，你将更详细地了解标记帮助程序。目前请记住，它们允许你渲染ASP.NET Core Web应用程序的用户界面元素。

接下来，打开`Index.cshtml`文件，并将清单1-3中所示的标记和代码写入其中。

```
@model HelloWorldMVC.Models.AppMessage

Hello World App

@Model.Message

@ViewBag.Message

Enter Message :

Submit

清单 1-3
Index 视图中的标记和代码
```

视图标记以`@model`指令开头，该指令指定了提供给此视图的模型类的类型。回想一下，你正在向`View()`方法提供一个`AppMessage`类的对象。因此，`@model`将`AppMessage`指定为视图的模型类型。

通过`View()`方法传递的实际模型对象可以在视图文件中使用`Model`属性进行访问。在此示例中，你使用`@`Razor表达式语法在响应中输出模型的`Message`属性。类似地，代码也在响应中渲染了`ViewBag`的`Message`属性。

表单标记帮助程序（`<form>`标签）渲染一个包含三个字段的HTML表单：一个标签、一个文本框和一个按钮。请注意，表单标记帮助程序看起来与标准HTML`<form>`标签非常相似。然而，它有一些特殊的属性，例如`asp-controller`和`asp-action`。`asp-controller`和`asp-action`属性决定了提交表单时由哪个控制器和操作来处理。在此例中，表单将提交给`HomeController`的`Index()`操作。`method`属性将表单配置为使用POST方法提交其内容。

`Label`和`Input`标记帮助程序使用`asp-for`属性将底层表单字段绑定到模型的`Message`属性。这样，文本框就会显示`Message`属性的值。用户可以编辑文本框中的值，然后点击“提交”按钮。

至此，`Index`视图就完成了。在运行应用程序之前，你需要配置应用程序的启动。为此，请打开`Startup.cs`文件并转到其`ConfigureServices()`方法。按清单1-4所示修改`ConfigureServices()`。

```
public void ConfigureServices(IServiceCollection services)
{
services.AddControllersWithViews();
}
清单 1-4
ConfigureServices() 方法
```

清单1-4中所示的代码调用了`IServiceCollection`的`services.AddControllersWithViews()`扩展方法。这样做会将多个与MVC应用程序相关的内置类型注册到ASP.NET Core的依赖注入框架中。

现在，按清单1-5所示修改`Startup.cs`中的`Configure()`方法。

```
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
}
app.UseRouting();
app.UseEndpoints(endpoints =>
{
endpoints.MapControllerRoute(
name: "default",
pattern: "{controller=Home}/{action=Index}/{id?}");
});
}
清单 1-5
Configure() 方法
```

`Configure()`方法用于配置应用程序的HTTP管道。它将所需的中间件添加到HTTP管道中。在此示例中，代码检查应用程序是在开发环境还是生产环境中运行。这是通过`IWebHostEnvironment`的`IsDevelopment()`方法完成的。相应地，调用`UseDeveloperExceptionPage()`将开发人员异常页面中间件添加到管道中。该中间件负责在发生错误时在浏览器中显示实际的异常详细信息。

最后，代码为应用程序添加了路由功能。`UseRouting()`调用将所谓的端点路由中间件添加到HTTP管道中。`UseEndpoints()`调用在应用程序中连接端点中间件。`UseEndpoints()`内部提到的模式处理形式为`https://localhost:1234/<controller_name>/<action_name>`的请求URL。例如，可以使用此URL调用`Index()`：`https://localhost:1234/Home/Index`。`UseEndpoints()`方法还将`HomeController`配置为默认控制器，并将`Index()`操作配置为路由的默认操作。

至此，应用程序就完成了。此时，你的解决方案资源管理器应类似于图1-15。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig15_HTML.jpg](img/481875_1_En_1_Fig15_HTML.jpg)

图 1-15

包含各种文件的解决方案资源管理器视图

确认你是否已按照解决方案资源管理器中的显示将各种文件添加到正确的文件夹中，然后按 F5 运行应用程序。

### 注意

在使用 `ASP.NET Core` MVC 项目时，你可以将模型和控制器存储在任何文件夹中，尽管许多开发人员分别将它们存储在 `Models` 和 `Controllers` 文件夹中（就像你在前面的示例中所做的那样）。例如，你可以将模型存储在一个名为 `AppModels` 的文件夹中。视图文件的推荐位置是 `Views` 文件夹（或其子文件夹），因为默认情况下框架会在此文件夹中搜索视图。

如果一切顺利，`Visual Studio` 将启动 `IIS Express`，你将看到应用程序的 `Index` 视图加载到浏览器中。默认情况下，应用程序将显示 `Hello World!` 消息。在文本框中输入一些不同的消息，然后点击“提交”按钮。标题现在应反映新输入的消息。

## 创建 `ASP.NET Core Razor Pages` 项目

在本节中，你将使用 `ASP.NET Core Razor Pages` 创建相同的“Hello World”应用程序。要开始开发此应用程序，请使用空项目模板创建一个新的 `ASP.NET Core` 项目。此任务与之前完全相同，只是项目名称这次为 `HelloWorldRazorPages`。

创建新项目后，向其中添加两个文件夹，即 `Models` 和 `Pages`。`Models` 文件夹用于存储模型类，而 `Pages` 文件夹用于存储 `Razor Pages` 和关联的页面模型。

然后，按照前面的示例，将 `AppMessage` 类添加到 `Models` 文件夹。同时，将视图导入文件（`_ViewImports.cshtml`）放置到 `Pages` 文件夹。现在，右键单击 `Pages` 文件夹，然后从快捷菜单中选择“添加新项”。这次，向 `Pages` 文件夹添加一个名为 `Index.cshtml` 的新 `Razor Page`（图 1-16）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig16_HTML.jpg](img/481875_1_En_1_Fig16_HTML.jpg)

图 1-16

添加新的 `Razor Page`

当你添加 `Index` Razor Page 时，实际上会添加两个文件——`Index.cshtml` 和 `Index.cshtml.cs`。`Index.cshtml` 文件包含构成用户界面的 `Razor` 代码和标记，而 `Index.cshtml.cs` 文件表示页面模型类。

开始之前，你的解决方案资源管理器应类似于图 1-17。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig17_HTML.jpg](img/481875_1_En_1_Fig17_HTML.jpg)

图 1-17

解决方案资源管理器中的 `HelloWorldRazorPages` 项目

现在打开 `Index.cshtml.cs` 文件。此文件包含一个名为 `IndexModel` 的页面模型类。修改 `IndexModel` 类，如清单 1-6 所示。

```csharp
public class IndexModel : PageModel
{
    [BindProperty]
    public AppMessage Heading { get; set; }
    public string SubHeading { get; set; }
    public void OnGet()
    {
        this.Heading = new AppMessage();
        this.Heading.Message = "Hello World!";
    }
    public void OnPost()
    {
        this.SubHeading = "Message changed.";
    }
}
```
清单 1-6 `Index` 页面模型类

`IndexModel` 类继承自位于 `Microsoft.AspNetCore.Mvc.RazorPages` 命名空间中的 `PageModel` 类。`IndexModel` 类包含两个公共属性和两个公共方法。

`Heading` 公共属性的类型为 `AppMessage`，并使用 `[BindProperty]` 特性进行修饰。`[BindProperty]` 特性指示此属性将参与模型绑定。

`SubHeading` 字符串属性用于在文本框值更改时向用户显示消息。

`OnGet()` 方法称为页面处理程序，用于处理对页面的 GET 请求。与 `OnGet()` 类似，你可以使用 `OnPost()`、`OnPut()` 和 `OnDelete()` 页面处理程序来处理 POST、PUT 和 DELETE 谓词。

`OnGet()` 页面处理程序将 `Heading` 属性初始化为一个新的 `AppMessage` 实例，并将其 `Message` 属性设置为 `Hello World!`。当用户点击“提交”按钮并将表单 POST 到服务器时，将调用 `OnPost()` 页面处理程序。在内部，代码将 `SubHeading` 属性设置为一条消息。`Heading` 和 `SubHeading` 值显示在 `Index.cshtml` 文件中。`Index.cshtml` 的标记和代码如清单 1-7 所示。

```razor
@page
@model HelloWorldRazorPages.Pages.IndexModel

<h1>Hello World App</h1>

<h2>@Model.Heading.Message</h2>

<p>@Model.SubHeading</p>

<form method="post">
    <label>Enter Message :</label>
    <input type="text" asp-for="Heading.Message" />
    <button type="submit">Submit</button>
</form>
```
清单 1-7 显示 `Heading` 和 `SubHeading`

请注意，`Index.cshtml` 以 `@page` 指令开头。`@page` 指令将 `.cshtml` 文件标记为 `Razor Page`。`@model` 指令指向页面模型类的类型（本例中为 `IndexModel`）。

页面标题显示 `AppMessage` 的 `Message` 属性。请注意如何使用 `Model` 属性访问页面模型类中的 `Heading` 对象。通过这种方式，可以使用 `Model` 对象访问页面模型类的所有公共属性。`SubHeading` 也以类似方式呈现。

表单标签的 `method` 属性设置为 `post`，表示表单在提交时将使用 `POST` 方法。在内部，表单包含一个标签、一个文本框和一个按钮，与前面的示例相同。

至此，`Index Razor Page` 完成。在运行应用程序之前，你需要使用 `Startup.cs` 文件配置启动。因此，打开 `Startup.cs` 文件并修改 `ConfigureServices()` 和 `Configure()` 方法，如清单 1-8 所示。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddRazorPages();
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    app.UseRouting();
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapRazorPages();
    });
}
```
清单 1-8 配置应用程序启动

清单 1-9 中的代码对你来说应该很熟悉。这次，我们使用 `AddRazorPages()` 向依赖注入框架注册 `Razor Pages` 相关服务。`Razor Pages` 使用的路由机制与 `MVC` 应用程序略有不同。路由和 URL 处理在单个页面中使用 `@page` 指令定义。默认情况下，`Razor Pages` URL 遵循以下模式：`https://localhost:1234/<razor_page_name>`。例如，要访问 `Index` 页面，URL 将为 `https://localhost:1234/Index`。此配置通过 `UseEndpoints()` 调用中的 `MapRazorPages()` 方法完成。

现在按 F5 运行应用程序，并通过指定新消息来测试功能。

### 注意

当你运行 `MVC` 和 `Razor Pages` 应用程序时，浏览器的地址栏可能只显示此 URL——`https://localhost:1234`（端口号对你来说会不同）。这是因为 `/Home/Index` 是 `MVC` 应用程序的默认值，而 `/Index` 是 `Razor Pages` 应用程序的默认值。你可以手动输入完整 URL，以确认它们确实分别由相应的操作和页面处理程序处理。

## 创建 `ASP.NET Core Web API` 项目

现在你已经对 ASP.NET Core MVC 和 Razor Pages 应用程序有了一定了解，让我们创建一个在调用时返回消息的 Web API。

要开始创建 Web API，请基于“空”项目模板创建一个名为 `HelloWorldWebApi` 的新项目。Web API 采用以控制器为中心的方法来构建 RESTful 服务。

项目创建完成后，向其中添加 `Models` 和 `Controllers` 文件夹。同时，将 `AppMessage` 类添加到 `Models` 文件夹。由于 Web API 是关于服务的，因此项目中不会包含任何用户界面元素。

然后，打开“添加新项”对话框，并向 `Controllers` 文件夹添加一个新的 API 控制器类（图 1-18）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig18_HTML.jpg](img/481875_1_En_1_Fig18_HTML.jpg)

图 1-18：添加新的 API 控制器类

默认的 API 控制器名称为 `ValuesController`；请保持此名称不变。你会注意到 `ValuesController` 使用了 `[Route]` 特性进行修饰。这就是在 Web API 应用程序中配置路由的方式。`[Route("api/[controller]")]` 特性表明该 API 将在 `https://localhost:1234/api/Values` 地址可用（端口号会根据你的设置而有所不同）。

现在，删除 `ValuesController` 中除第一个 `Get()` 操作之外的所有操作。在此示例中，你只需处理 GET 请求，因此其他操作并非必需。修改 `Get()` 操作，如代码清单 1-9 所示。

```
[HttpGet]
public List Get()
{
    List messages = new List();
    messages.Add(new AppMessage() { Message = "Hello World!" });
    messages.Add(new AppMessage() { Message = "Hello Galaxy!" });
    messages.Add(new AppMessage() { Message = "Hello Universe!" });
    return messages;
}
```

代码清单 1-9：从 `Get()` 操作返回消息

`Get()` 操作使用了 `[HttpGet]` 特性进行修饰，表明它将处理对该 API 的 GET 请求。请注意，`Get()` 操作返回的是 `AppMessage` 对象的 `List`。在代码内部，它创建了一个新的 `AppMessage` 的 `List`，并向其中添加了三个 `AppMessage` 对象。这些对象的 `Message` 属性分别设置为 Hello World!、Hello Galaxy! 和 Hello Universe!。最后，从 `Get()` 操作返回 `AppMessage` 对象的 `List`。

虽然 API 已经就绪，但你需要像为 MVC 和 Razor Pages 项目所做的那样配置启动项。因此，请修改 `Startup` 类的 `ConfigureServices()` 和 `Configure()` 方法，如代码清单 1-10 所示。

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers();
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.UseRouting();
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllers();
    });
}
```

代码清单 1-10：配置 Web API 启动项

请注意，`ConfigureServices()` 内部的代码调用了 `AddControllers()` 方法，以向依赖注入框架注册 API 特定的服务。`Configure()` 方法现在在 `UseEndpoints()` 内部使用 `MapControllers()` 方法来设置 API 的路由。

至此，Web API 就完成了。按 F5 运行应用程序。当浏览器窗口打开后，转到浏览器的地址栏，手动输入 API URL – `https://localhost:1234/api/Values`（根据你的设置更改端口号）。这将向 API 发送一个 GET 请求，并调用 `Get()` 操作返回消息，如图 1-19 所示。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig19_HTML.jpg](img/481875_1_En_1_Fig19_HTML.jpg)

图 1-19：消息以 JavaScript 对象表示法 (JSON) 格式返回

如果你观察响应的原始数据，它将是 JSON 格式。在使用 Web API 时，以 JSON 格式序列化和反序列化数据非常常见。ASP.NET Core 拥有自己的类来完成此任务。此外，ASP.NET Core 还支持一个流行的 JSON 处理库 – Json.NET。由于 Json.NET 是一个非常流行的库，你可能需要使用它来代替 ASP.NET Core 的默认 JSON 处理机制。幸运的是，有一种简单的方法可以在你的 ASP.NET Core 应用程序中切换到 Json.NET（尽管在此示例中你不需要这样做）。你需要添加一个 NuGet 包 `Microsoft.AspNetCore.Mvc.NewtonsoftJson`。你可以通过右键单击 `Dependencies` 文件夹并选择“管理 NuGet 包”快捷菜单选项来完成此操作（图 1-20）。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig20_HTML.jpg](img/481875_1_En_1_Fig20_HTML.jpg)

图 1-20：添加 `Microsoft.AspNetCore.Mvc.NewtonsoftJson` NuGet 包

添加此 NuGet 包后，你需要像这样更改 `ConfigureServices()` 中的代码：

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers()
        .AddNewtonsoftJson();
}
```

`AddNewtonsoftJson()` 方法添加了对 JSON 相关功能的支持，并使用 Json.NET 来实现其功能。

## 安装 Northwind 数据库

在本书讨论的许多示例中，你将使用 Northwind 示例数据库。因此，你需要将其安装到你的 SQL Server 实例中。你可以从其 GitHub 仓库 [`https://github.com/Microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs`](https://github.com/Microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs) 下载 Northwind 数据库脚本。具体来说，`instnwnd.sql` 文件包含创建 Northwind 数据库所需的脚本。图 1-21 显示了 GitHub 仓库中的此文件。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig21_HTML.jpg](img/481875_1_En_1_Fig21_HTML.jpg)

图 1-21：下载 Northwind 示例数据库的脚本

获得数据库脚本后，你可以使用 SQL Server Management Studio 运行它。图 1-22 显示了脚本成功运行后创建的 Northwind 数据库。

![../images/481875_1_En_1_Chapter/481875_1_En_1_Fig22_HTML.jpg](img/481875_1_En_1_Fig22_HTML.jpg)

图 1-22：安装 Northwind 示例数据库

我们主要需要访问 Northwind 数据库的 `Employees` 表。你将在下一章中看到 Northwind 数据库的 `Employees` 表。

## 总结

本章向你介绍了 ASP.NET Core。你学习了 MVC 和 MVVM 模式的基础知识。你还了解了 ASP.NET Core 提供的主要开发选项，即 MVC、Razor Pages 和 Web API。你通过使用 Visual Studio 创建一个简单的“Hello World”应用程序，熟悉了这三种风格。你使用了“空”项目模板和各种代码文件来构建示例应用程序。你还初步了解了应用程序的 `Startup` 类、`ConfigureServices()` 方法和 `Configure()` 方法。最后，你安装了 Northwind 示例数据库，以便在后续章节中使用。