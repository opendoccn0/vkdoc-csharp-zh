# 2. 你的第一个 MVC 应用程序

理解软件开发框架的最佳方式就是直接上手使用。在本章中，你将使用 `ASP.NET Core MVC` 创建一个简单的数据录入应用程序。我会逐步引导你，让你了解一个 `MVC` 应用程序是如何构建的。为了保持简单，我暂时跳过一些技术细节。但别担心，如果你是 `MVC` 新手，你会发现很多有趣的内容。当我使用某个概念而未作解释时，我会提供相应章节的参考，你可以在那里找到所有细节。

## 本书的更新

微软对 `.NET Core` 和 `ASP.NET Core MVC` 有着活跃的开发计划，这意味着当你阅读本书时，可能已有新版本发布。要求读者每隔几个月就购买一本新书似乎不太公平，尤其是大多数变更相对较小。因此，对于因小版本发布导致的重大变更，我会在本书的 GitHub 仓库（[`https://github.com/apress/pro-asp.net-core-mvc-2`](https://github.com/apress/pro-asp.net-core-mvc-2)）中免费发布更新。

这种更新方式对我（以及 Apress 出版社）来说是一次尝试，我尚不清楚这些更新会以何种形式呈现——尤其是因为我不知道 `ASP.NET Core MVC` 未来的主要版本会包含什么——但目标是通过补充书中的示例来延长本书的生命周期。

对于更新的具体内容、形式，以及在将其纳入新版本之前我会持续更新多久，我无法做出任何承诺。请保持开放的心态，并在新版本 `ASP.NET Core MVC` 发布时查看本书的仓库。如果你对如何改进更新有任何想法，请发送邮件至 `adam@adam-freeman.com` 告知我。

## 安装 Visual Studio

本书依赖 `Visual Studio 2017`，它为 `ASP.NET Core MVC` 项目提供了开发环境。我使用的是免费的 `Visual Studio 2017 Community` 版，可从 [`www.visualstudio.com`](http://www.visualstudio.com) 下载。安装 `Visual Studio 2017` 时，必须选择 `.NET Core 跨平台开发` 工作负载，如图 2-1 所示。

**注意**

`Visual Studio 2017` 的发布早于 `ASP.NET Core MVC 2`。如果你已安装用于早期版本 `ASP.NET Core MVC` 的 `Visual Studio`，则必须应用最新更新。你可以通过运行 `Visual Studio` 安装程序，并为你使用的 `Visual Studio` 版本选择 `更新` 来应用更新。

![A338050_7_En_2_Fig1_HTML.jpg](img/A338050_7_En_2_Fig1_HTML.jpg)

图 2-1. 选择 `Visual Studio` 工作负载

**提示**

`Visual Studio` 仅支持 Windows。你可以使用 `Visual Studio Code` 在其他平台上创建 `ASP.NET Core MVC` 应用程序。`Visual Studio Code` 不提供 `Visual Studio` 的所有功能，但它是一个出色的编辑器，能够满足 `MVC` 应用程序开发的所有需求。详情请参见第 13 章。

## 安装 .NET Core 2.0 SDK

`Visual Studio` 安装包含了 `ASP.NET Core MVC` 开发所需的所有功能，但不包含 `.NET Core 2.0`，后者需要单独下载并安装。

请访问 [`https://www.microsoft.com/net/core`](https://www.microsoft.com/net/core)，下载并运行适用于 Windows 的 `.NET Core SDK` 安装程序。安装完成后，打开一个新的命令提示符或 `PowerShell` 窗口，运行以下命令以显示已安装的 `.NET` 版本：

```
dotnet --version
```

如果安装成功，该命令的结果将显示为 `2.0.0`。

## 创建新的 ASP.NET Core MVC 项目

我将从在 Visual Studio 中创建一个新的 ASP.NET Core MVC 项目开始。从“文件”菜单中选择“新建”➤“项目”，打开“新建项目”对话框。在左侧面板中导航到“已安装”➤“Visual C#”➤“Web”部分，你会看到 `ASP.NET Core Web Application (.NET Core)` 项目模板。选择此项目类型，如图 2-2 所示。

**提示**

项目模板的选择可能会令人困惑，因为它们的名称非常相似。`ASP.NET Web Application (.NET Framework)` 模板用于使用 ASP.NET 的旧版本和早于 ASP.NET Core 的 MVC 框架创建项目。另外两个模板用于创建 ASP.NET Core 应用程序，它们使用的运行时不同，允许你选择 .NET Framework 或 .NET Core。我将在第 6 章中解释它们之间的区别，但在本书中我将一直使用 .NET Core 选项，因此你应该选择此选项，以确保从示例应用程序中获得相同的结果。

![A338050_7_En_2_Fig2_HTML.jpg](img/A338050_7_En_2_Fig2_HTML.jpg)

图 2-2. ASP.NET Core Web Application 项目模板

在“名称”字段中输入 `PartyInvites` 作为新项目的名称。单击“确定”按钮继续，你将看到另一个对话框，如图 2-3 所示，该对话框要求你设置项目的初始内容。确保从下拉菜单中选择了 `.NET Core` 和 `ASP.NET Core 2.0`，如图所示。

![A338050_7_En_2_Fig3_HTML.jpg](img/A338050_7_En_2_Fig3_HTML.jpg)

图 2-3. 选择初始项目配置

有几个模板选项，每个选项都会创建一个具有不同起始内容的项目。对于本章，请选择 `Web Application (Model-View-Controller)` 选项，该选项会创建一个包含预定义内容的 MVC 应用程序，以快速启动开发。

**注意**

这是我唯一使用 `Web Application (Model-View-Controller)` 项目模板的章节。我不喜欢使用预定义的项目模板，因为它们会促使开发者将某些重要功能（例如身份验证）视为黑盒。本书的目标是让你掌握理解和管理 MVC 应用程序各个方面的知识，因此在本书的其余部分，我将使用 `Empty` 模板。本章旨在快速入门，而 `Web Application (Model-View-Controller)` 模板非常适合此目的。

单击“更改身份验证”按钮，并确保选择了“无身份验证”选项，如图 2-4 所示。此项目不需要任何身份验证，但我将在第 28、29 和 30 章中解释如何保护 ASP.NET 应用程序。

![A338050_7_En_2_Fig4_HTML.jpg](img/A338050_7_En_2_Fig4_HTML.jpg)

图 2-4. 选择身份验证设置

单击“确定”关闭“更改身份验证”对话框。确保“启用 Docker 支持”选项未选中，然后单击“确定”创建 `PartyInvites` 项目。

Visual Studio 创建项目后，你将在“解决方案资源管理器”窗口中看到许多文件和文件夹，如图 2-5 所示。这是使用 `Web Application (Model-View-Controller)` 模板创建的新 MVC 项目的默认项目结构，你很快就会了解 Visual Studio 创建的每个文件和文件夹的用途。

**提示**

如果你看到的是 `Pages` 文件夹，而不是 `Controllers`、`Models` 和 `Views` 文件夹，那么你选择的是 `Web Application` 模板，而不是（名称极其相似的）`Web Application (Model-View-Controller)` 模板。我不知道微软为什么认为如此相似的名称是个好主意，但你必须删除已创建的项目并重新开始。

![A338050_7_En_2_Fig5_HTML.jpg](img/A338050_7_En_2_Fig5_HTML.jpg)

图 2-5. ASP.NET Core MVC 项目的初始文件和文件夹结构

你可以通过从“调试”菜单中选择“开始调试”来运行应用程序（如果提示你启用调试，只需单击“确定”按钮）。执行此操作时，Visual Studio 会编译应用程序，使用名为 `IIS Express` 的应用程序服务器运行它，并打开 Web 浏览器请求应用程序内容。Visual Studio 首次运行项目可能需要一些时间，当过程完成时，你将看到如图 2-6 所示的结果。

![A338050_7_En_2_Fig6_HTML.jpg](img/A338050_7_En_2_Fig6_HTML.jpg)

图 2-6. 运行示例项目

当 Visual Studio 使用 `Web Application (Model-View-Controller)` 模板创建项目时，它会添加一些基本代码和内容，这就是你运行应用程序时看到的内容。在本章的其余部分，我将替换这些内容来创建一个简单的 MVC 应用程序。

完成后，请务必通过关闭浏览器窗口或返回 Visual Studio 并从“调试”菜单中选择“停止调试”来停止调试。

正如你刚才所见，Visual Studio 会打开浏览器来显示项目。你可以通过单击 `IIS Express` 工具栏按钮右侧的箭头，然后从“Web 浏览器”菜单的选项列表中进行选择，来选择你已安装的任何浏览器，如图 2-7 所示。

![A338050_7_En_2_Fig7_HTML.jpg](img/A338050_7_En_2_Fig7_HTML.jpg)
图 2-7. 选择浏览器

从现在开始，本书中的所有截图我将使用 Google Chrome 或 Google Chrome Canary，但你可以使用任何现代浏览器来显示本书中的示例，包括 Microsoft Edge。

## 添加控制器

在 MVC 模式中，传入的请求由控制器处理。在 ASP.NET Core MVC 中，控制器就是 C# 类（通常继承自内置的 MVC 控制器基类 `Microsoft.AspNetCore.Mvc.Controller`）。

控制器中的每个公共方法都称为操作方法，这意味着你可以通过某个 URL 从 Web 调用它来执行操作。MVC 的惯例是将控制器放在 `Controllers` 文件夹中，Visual Studio 在创建项目时已自动生成了该文件夹。

> **提示**
> 你并非必须遵循此惯例或大多数其他 MVC 惯例，但我建议你遵循——至少这能帮助你理解本书中的示例。

Visual Studio 在项目中添加了一个默认的控制器类，展开解决方案资源管理器中的 `Controllers` 文件夹即可看到。该文件名为 `HomeController.cs`。控制器类的名称以单词 `Controller` 结尾，这意味着当你看到名为 `HomeController.cs` 的文件时，就知道它包含一个名为 `Home` 的控制器，这是 MVC 应用程序中使用的默认控制器。在解决方案资源管理器中单击 `HomeController.cs` 文件，Visual Studio 会打开它供编辑。你将看到清单 2-1 中所示的 C# 代码。

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public IActionResult Index() {
return View();
}
public IActionResult About() {
ViewData["Message"] = "Your application description page.";
return View();
}
public IActionResult Contact() {
ViewData["Message"] = "Your contact page.";
return View();
}
public IActionResult Error() {
return View(new ErrorViewModel { RequestId = Activity.Current?.Id
?? HttpContext.TraceIdentifier });
}
}
}
清单 2-1.
Controllers 文件夹中 HomeController.cs 文件的初始内容
```

替换 `HomeController.cs` 文件中的代码，使其与清单 2-2 一致。我删除了除一个方法外的所有方法，更改了结果类型及其实现，并移除了未使用命名空间的 `using` 语句。

```
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public string Index() {
return "Hello World";
}
}
}
清单 2-2.
更改 Controllers 文件夹中的 HomeController.cs 文件
```

这些更改不会产生戏剧性的效果，但能很好地演示功能。我修改了名为 `Index` 的方法，使其返回字符串 `Hello World`。通过从 Visual Studio 的“调试”菜单中选择“开始调试”来再次运行项目。

> **提示**
> 如果你在上一节中让应用程序保持运行状态，请从“调试”菜单中选择“重新启动”，或者如果你愿意，也可以选择“停止调试”然后“开始调试”。

浏览器将向服务器发出 HTTP 请求。默认的 MVC 配置意味着该请求将使用 `Index` 方法（称为操作方法或简称操作）处理，并且该方法的结果将发送回浏览器，如图 2-8 所示。

![A338050_7_En_2_Fig8_HTML.jpg](img/A338050_7_En_2_Fig8_HTML.jpg)
**图 2-8.** 操作方法的输出

> **提示**
> 请注意，Visual Studio 已将浏览器定向到端口 57628。你几乎肯定会看到浏览器请求的 URL 中使用不同的端口号，因为 Visual Studio 在创建项目时会分配一个随机端口。如果你查看 Windows 任务栏通知区域，会找到 IIS Express 的图标。这是完整 IIS 应用服务器的精简版，随 Visual Studio 一起提供，用于在开发期间提供 ASP.NET Core 内容和服务的支持。我将在第 12 章中向你展示如何将 MVC 项目部署到生产环境。

## 理解路由

除了模型、视图和控制器之外，MVC 应用程序还使用 ASP.NET 路由系统，该系统决定 URL 如何映射到控制器和操作。路由是用于决定如何处理请求的规则。当 Visual Studio 创建 MVC 项目时，它会添加一些默认路由来帮助你入门。你可以请求以下任何 URL，它们都将被定向到 `HomeController` 上的 `Index` 操作：

*   `/`

*   `/Home`

*   `/Home/Index`

因此，当浏览器请求 `http://yoursite/` 或 `http://yoursite/Home` 时，它会返回 `HomeController` 的 `Index` 方法的输出。你可以通过更改浏览器中的 URL 来亲自尝试。目前，它将是 `http://localhost:57628/`，但端口部分可能不同。如果你在 URL 后附加 `/Home` 或 `/Home/Index`，你将看到 MVC 应用程序返回相同的 `Hello World` 结果。

这是一个遵循 ASP.NET Core MVC 所实现惯例而受益的好例子。在这种情况下，惯例是我将有一个名为 `HomeController` 的控制器，它将是 MVC 应用程序的起点。Visual Studio 为新项目创建的默认配置假定我将遵循此惯例。由于我确实遵循了惯例，因此自动获得了对上述列表中的 URL 的支持。如果我没有遵循惯例，则需要修改配置以指向我创建的任何其他控制器。对于这个简单的示例，默认配置就足够了。

## 渲染网页

上一个示例的输出不是 HTML——它只是字符串 `Hello World`。为了对浏览器请求生成 HTML 响应，我需要一个视图，它告诉 MVC 如何生成对浏览器请求的响应。

### 创建并渲染视图

我需要做的第一件事是修改 `Index` 操作方法，如代码清单 2-3 所示。修改部分以粗体显示，这是我在本书中遵循的惯例，以便让示例更易于理解。

```
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
return View("MyView");
}
}
}
代码清单 2-3.
在 Controllers 文件夹的 HomeController.cs 文件中渲染视图
```

当从操作方法返回 `ViewResult` 对象时，我是在指示 MVC 渲染一个视图。我通过调用 `View` 方法来创建 `ViewResult` 对象，并指定要使用的视图名称，即 `MyView`。如果运行应用程序，可以看到 MVC 尝试查找该视图，如图 2-9 的错误消息所示。

![A338050_7_En_2_Fig9_HTML.jpg](img/A338050_7_En_2_Fig9_HTML.jpg)

图 2-9. MVC 尝试查找视图

这是一条很有帮助的错误消息。它解释了 MVC 无法找到我为操作方法指定的视图，并显示了查找位置。视图存储在 `Views` 文件夹中，并按子文件夹组织。例如，与 `Home` 控制器关联的视图存储在名为 `Views/Home` 的文件夹中。不特定于单个控制器的视图存储在名为 `Views/Shared` 的文件夹中。当使用 Web 应用程序（模型-视图-控制器）模板时，Visual Studio 会自动创建 `Home` 和 `Shared` 文件夹，并放入一些占位视图来启动项目。

要创建此示例所需的视图，请在解决方案资源管理器中展开 `Views` 文件夹，右键单击 `Home` 文件夹，然后从弹出菜单中选择“添加 ➤ 新建项”。Visual Studio 将显示一个项目模板列表。使用左侧窗格导航到 ASP.NET Core ➤ Web ➤ ASP.NET 类别，然后在中央窗格中选择“MVC 视图页”项，如图 2-10 所示。（不要使用 Razor 页面模板，它与 MVC 框架无关。）

**提示：** 你会在 `Views` 文件夹中看到一些现有文件，这些文件是 Visual Studio 添加到项目中的，用于提供一些初始内容，其中一些你已在图 2-6 中看到。你可以忽略这些文件。

![A338050_7_En_2_Fig10_HTML.jpg](img/A338050_7_En_2_Fig10_HTML.jpg)

图 2-10. 创建视图

将名称字段设置为 `MyView.cshtml`，然后单击“添加”按钮创建视图。Visual Studio 将创建 `Views/Home/MyView.cshtml` 文件并打开它进行编辑。视图文件的初始内容只是一些注释和一个占位符。将它们替换为代码清单 2-4 所示的内容。

**提示：** 很容易将视图文件创建到错误的文件夹中。如果你最终没有在 `Views/Home` 文件夹中得到名为 `MyView.cshtml` 的文件，请删除你创建的文件并重试。

```
@{
Layout = null;
}

Index

Hello World (from the view)
```

视图文件的新内容主要是 HTML。例外部分是如下所示的部分：

```
@{
Layout = null;
}
```

代码清单 2-4. 替换 `Views/Home` 文件夹中 `MyView.cshtml` 文件的内容

这是一个将由 Razor 视图引擎解释的表达式，该引擎处理视图的内容并生成发送到浏览器的 HTML。这是一个简单的 Razor 表达式，它告诉 Razor 我选择不使用布局，布局类似于将发送到浏览器的 HTML 的模板（我将在第 5 章中描述）。我暂时先忽略 Razor，稍后再回来讨论。要查看创建视图的效果，请从“调试”菜单中选择“开始调试”来运行应用程序。你应该会看到图 2-11 中的结果。

![A338050_7_En_2_Fig11_HTML.jpg](img/A338050_7_En_2_Fig11_HTML.jpg)

图 2-11. 测试视图

当我第一次编辑 `Index` 操作方法时，它返回一个字符串值。这意味着 MVC 除了将字符串值原样传递给浏览器外，什么也没做。现在 `Index` 方法返回一个 `ViewResult`，MVC 会渲染一个视图并返回它生成的 HTML。我告诉了 MVC 应该使用哪个视图，因此它使用命名约定自动找到了它。该约定是视图具有操作方法的名称，并包含在以控制器命名的文件夹中：`/Views/Home/MyView.cshtml`。

除了字符串和 `ViewResult` 对象之外，我还可以从操作方法返回其他结果。例如，如果返回 `RedirectResult`，浏览器将被重定向到另一个 URL。如果返回 `HttpUnauthorizedResult`，我可以提示用户登录。这些对象统称为操作结果。操作结果系统允许你在操作中封装和重用常见的响应。我将在第 17 章中向你详细介绍它们，并解释它们的不同使用方式。

### 添加动态输出

Web 应用程序平台的全部意义在于构建和显示动态输出。在 MVC 中，控制器的工作是构建一些数据并将其传递给视图，视图负责将其渲染为 HTML。

将数据从控制器传递到视图的一种方法是使用 `ViewBag` 对象，它是 `Controller` 基类的一个成员。`ViewBag` 是一个动态对象，你可以为其分配任意属性，从而使这些值在随后渲染的任何视图中可用。代码清单 2-5 演示了在 `HomeController.cs` 文件中以这种方式传递一些简单的动态数据。

```
using System;
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
int hour = DateTime.Now.Hour;
ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
return View("MyView");
}
}
}
```

代码清单 2-5. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中设置视图数据

当我为 `ViewBag.Greeting` 属性赋值时，我为视图提供了数据。`Greeting` 属性在我赋值之前并不存在——这使我能够以自由流畅的方式将数据从控制器传递到视图，而无需提前定义类。我在视图中再次引用 `ViewBag.Greeting` 属性来获取数据值，如代码清单 2-6 所示，该清单显示了 `MyView.cshtml` 文件的相应更改。

```
@{
Layout = null;
}

Index

@ViewBag.Greeting World (from the view)
```

代码清单 2-6. 在 `Views/Home` 文件夹的 `MyView.cshtml` 文件中检索 `ViewBag` 数据值

清单中的新增内容是一个 Razor 表达式，当 MVC 使用视图生成响应时，该表达式会被求值。当我在控制器的 `Index` 方法中调用 `View` 方法时，MVC 会定位 `MyView.cshtml` 视图文件，并要求 Razor 视图引擎解析文件内容。Razor 会查找像我在清单中添加的表达式并处理它们。在此示例中，处理表达式意味着将操作方法中分配给 `ViewBag.Greeting` 属性的值插入到视图中。

属性名 `Greeting` 没有什么特别之处；你可以将其替换为任何属性名，效果相同，只要你在控制器中使用的名称与在视图中使用的名称匹配即可。你可以通过为多个属性赋值，将多个数据值从控制器传递到视图。启动项目即可看到这些更改的效果，如图 2-12 所示。

![A338050_7_En_2_Fig12_HTML.jpg](img/A338050_7_En_2_Fig12_HTML.jpg)

图 2-12. MVC 的动态响应

## 创建简单的数据录入应用

在本章剩余部分，我将通过构建一个简单的数据录入应用来探索更多 MVC 基础特性。本节我会加快节奏，目标是演示 MVC 的实际运作，因此会跳过部分幕后原理的说明。不过别担心，后续章节我会深入探讨这些主题。

### 场景设定

假设有位朋友决定举办跨年派对，她请我开发一个让受邀者能在线回复的网页应用。她提出了以下四个核心功能：

* 展示派对信息的主页
* 用于回复的表格
* 回复表格的验证功能，验证通过后显示感谢页面
* 显示出席人员名单的汇总页面

接下来，我将基于本章开头创建的 MVC 项目逐步添加这些功能。首先运用之前学到的知识，在现有视图中添加派对详情 HTML 代码，完成列表中的第一项。清单 2-7 展示了我在 `Views/Home/MyView.cshtml` 文件中添加的内容。

```
@{
Layout = null;
}

Index

@ViewBag.Greeting World (from the view)
We're going to have an exciting party.
(To do: sell it better. Add pictures or something.)
```

代码清单 2-7. 在 `Views/Home` 文件夹的 `MyView.cshtml` 文件中显示派对详情

进展顺利。通过调试菜单选择"开始调试"运行应用，你将看到派对详情（目前只是占位符，但你能理解其意图），如图 2-13 所示。

![A338050_7_En_2_Fig13_HTML.jpg](img/A338050_7_En_2_Fig13_HTML.jpg)

图 2-13. 向视图添加 HTML 内容

### 设计数据模型

在 MVC 中，M 代表模型，这是应用最重要的部分。模型是对现实世界对象、流程和规则的抽象表示，定义了应用的领域（domain）。模型（常称为领域模型）包含构成应用世界的 C#对象（即领域对象）及其操作方法。视图和控制器以一致的方式向客户端呈现领域，一个设计良好的 MVC 应用始于精心设计的模型，随后控制器和视图的添加都围绕这个核心展开。

`PartyInvites`项目不需要复杂模型，因为这是个简单应用，我只需要一个名为`GuestResponse`的领域类。该对象将负责存储、验证和确认回复信息。

MVC 的惯例是将构成模型的类放在`Models`文件夹中，使用 Web 应用程序（模型-视图-控制器）模板时，Visual Studio 会自动创建该文件夹。

要创建类文件，在解决方案资源管理器中右键点击`Models`文件夹，从弹出菜单中选择"添加"➤"类"。将新类命名为`GuestResponse.cs`，点击"添加"按钮。编辑新类文件的内容，使其与清单 2-8 一致。

```
namespace PartyInvites.Models {
public class GuestResponse {
public string Name { get; set; }
public string Email { get; set; }
public string Phone { get; set; }
public bool? WillAttend { get; set; }
}
}
清单 2-8.
Models 文件夹中 GuestResponse.cs 文件的内容
```

**提示**

你可能注意到`WillAttend`属性是可空布尔类型，这意味着它可以为`true`、`false`或`null`。我将在本章后面的"添加验证"部分解释这样设计的原因。

### 创建第二个操作方法和强类型视图

我的应用目标之一是包含回复表格，因此需要定义一个能接收该表格请求的操作方法。单个控制器类可以定义多个操作方法，惯例是将相关操作分组到同一个控制器中。清单 2-9 展示了在`Home`控制器中添加新操作方法的过程。

```
using System;
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
int hour = DateTime.Now.Hour;
ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
return View("MyView");
}
public ViewResult RsvpForm() {
return View();
}
}
}
清单 2-9.
在 Controllers 文件夹的 HomeController.cs 文件中添加操作方法
```

`RsvpForm`操作方法调用不带参数的`View`方法，这告诉 MVC 渲染与该操作方法关联的默认视图，即与操作方法同名的视图，此处为`RsvpForm.cshtml`。

右键点击`Views/Home`文件夹，从弹出菜单中选择"添加"➤"新建项"。选择"MVC 视图页"模板，将新文件命名为`RsvpForm.cshtml`，点击"添加"按钮创建文件。修改文件内容使其与清单 2-10 一致。

```
@model PartyInvites.Models.GuestResponse
@{
Layout = null;
}

RsvpForm

This is the RsvpForm.cshtml View

清单 2-10.
设置 Views/Home 文件夹中 RsvpForm.cshtml 文件的内容
```

这部分内容主要是 HTML，但添加了`@model` Razor 表达式，用于创建强类型视图。强类型视图旨在渲染特定的模型类型，如果指定了要处理的类型（此处是`PartyInvites.Models`命名空间中的`GuestResponse`类），MVC 会创建一些有用的快捷方式使操作更简便。稍后我将利用这个强类型特性。

要测试新的操作方法及其视图，从调试菜单中选择"开始调试"启动应用，在浏览器中导航到`/Home/RsvpForm` URL。

MVC 将使用我之前描述的命名约定，将请求路由到`Home`控制器定义的`RsvpForm`操作方法。该操作方法告诉 MVC 渲染默认视图，通过再次应用命名约定，将从`Views/Home`文件夹渲染`RsvpForm.cshtml`。图 2-14 显示了结果。

![A338050_7_En_2_Fig14_HTML.jpg](img/A338050_7_En_2_Fig14_HTML.jpg)

图 2-14. 渲染第二个视图

### 链接操作方法

我希望能够从 `MyView` 视图创建一个链接，这样访客无需知道指向特定操作方法的 URL 即可看到 `RsvpForm` 视图，如代码清单 2-11 所示。

```
@{
Layout = null;
}

Index

@ViewBag.Greeting World (from the view)
We're going to have an exciting party.
(To do: sell it better. Add pictures or something.)

RSVP Now

Listing 2-11.
Adding a Link to the RSVP Form in the MyView.cshtml File in the Views/Home Folder
```

该清单新增了一个包含 `asp-action` 属性的 `a` 元素。该属性是标签助手属性的一个示例，它指示 Razor 在渲染视图时执行相应操作。`asp-action` 属性指示为 `a` 元素添加一个 `href` 属性，该属性包含指向某个操作方法的 URL。我将在第 24、25 和 26 章解释标签助手的工作原理，但这是 `a` 元素最简单的标签助手属性类型，它告诉 Razor 为当前视图所对应的同一控制器中定义的操作方法插入 URL。启动项目即可看到助手创建的链接，如图 2-15 所示。

![A338050_7_En_2_Fig15_HTML.jpg](img/A338050_7_En_2_Fig15_HTML.jpg)

图 2-15. 在操作方法之间建立链接

启动应用程序，将鼠标悬停在浏览器中的“RSVP Now”链接上。您会看到该链接指向以下 URL（考虑到 Visual Studio 为项目分配的不同端口号）：

```
http://localhost:57628/Home/RsvpForm
```

这里有一个重要的原则：您应该使用 MVC 提供的功能来生成 URL，而不是在视图中硬编码它们。当标签助手为 `a` 元素创建 `href` 属性时，它会检查应用程序的配置以确定 URL 应该是什么。这使得应用程序的配置可以更改以支持不同的 URL 格式，而无需更新任何视图。我将在第 15 章解释其工作原理。

### 构建表单

现在我已经创建了强类型视图，并且可以从 `Index` 视图访问它，接下来我将构建 `RsvpForm.cshtml` 文件的内容，使其成为一个用于编辑 `GuestResponse` 对象的 HTML 表单，如代码清单 2-12 所示。

```
@model PartyInvites.Models.GuestResponse
@{
Layout = null;
}

RsvpForm

Your name:

Your email:

Your phone:

Will you attend?

Choose an option
Yes, I'll be there
No, I can't come

Submit RSVP

Listing 2-12.
Creating a Form View in the RsvpForm.cshtml File in the Views/Home Folder
```

我为 `GuestResponse` 模型类的每个属性定义了一个 `label` 和 `input` 元素（对于 `WillAttend` 属性，则定义了一个 `select` 元素）。每个元素都通过 `asp-for` 属性（另一个标签助手属性）与模型属性关联。标签助手属性配置这些元素，使其与模型对象绑定。以下是标签助手生成的 HTML 示例，该 HTML 会发送到浏览器：

```
Your name:

```

`label` 元素上的 `asp-for` 属性设置了 `for` 属性的值。`input` 元素上的 `asp-for` 属性设置了 `id` 和 `name` 属性。目前这看起来并不特别有用，但随着应用程序功能的定义，您会发现将元素与模型属性关联会带来额外的好处。

更直接有用的是应用于 `form` 元素的 `asp-action` 属性，它使用应用程序的 URL 路由配置将 `action` 属性设置为指向特定操作方法的 URL，如下所示：

与我应用于 `a` 元素的助手属性一样，这种方法的好处在于，您可以更改应用程序使用的 URL 系统，而标签助手生成的内容会自动反映这些更改。

运行应用程序并点击“RSVP Now”链接即可看到表单，如图 2-16 所示。

![A338050_7_En_2_Fig16_HTML.jpg](img/A338050_7_En_2_Fig16_HTML.jpg)

图 2-16. 向应用程序添加 HTML 表单

## 接收表单数据

我还没有告诉 MVC 当表单提交到服务器时我想要做什么。目前，点击“Submit RSVP”按钮只会清除您在表单中输入的任何值。这是因为表单会回发到 `Home` 控制器中的 `RsvpForm` 操作方法，而该方法只是告诉 MVC 再次渲染视图。为了接收和处理提交的表单数据，我将使用一个核心控制器功能。我将添加第二个 `RsvpForm` 操作方法，以创建以下内容：

* 一个响应 HTTP GET 请求的方法：`GET` 请求是浏览器在有人点击链接时通常发出的请求。此版本的操作将负责在用户首次访问 `/Home/RsvpForm` 时显示初始空白表单。
* 一个响应 HTTP POST 请求的方法：默认情况下，使用 `Html.BeginForm()` 渲染的表单会由浏览器作为 `POST` 请求提交。此版本的操作将负责接收提交的数据并决定如何处理它。

在单独的 C# 方法中处理 `GET` 和 `POST` 请求有助于保持控制器代码的整洁，因为这两种方法具有不同的职责。两个操作方法都由相同的 URL 调用，但 MVC 会根据我处理的是 `GET` 还是 `POST` 请求来确保调用适当的方法。代码清单 2-13 显示了对 `HomeController` 类的更改。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View("MyView");
        }

        [HttpGet]
        public ViewResult RsvpForm() {
            return View();
        }

        [HttpPost]
        public ViewResult RsvpForm(GuestResponse guestResponse) {
            // TODO: 存储来自宾客的回复
            return View();
        }
    }
}
```

**清单 2-13. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加一个方法**

我为现有的 `RsvpForm` 操作方法添加了 `HttpGet` 特性。这告诉 MVC 此方法应仅用于 `GET` 请求。然后我添加了一个重载版本的 `RsvpForm` 方法，该方法接受一个 `GuestResponse` 对象。我为此方法应用了 `HttpPost` 特性，告诉 MVC 这个新方法将处理 `POST` 请求。我将在后续章节中解释这些添加到清单中的内容是如何工作的。我还导入了 `PartyInvites.Models` 命名空间——这样我就可以直接引用 `GuestResponse` 模型类型，而无需限定类名。

## 使用模型绑定

`RsvpForm` 操作方法的第一个重载渲染了与之前相同的视图——即 `RsvpForm.cshtml` 文件——以生成图 2-16 所示的表单。第二个重载由于参数的存在而更有趣，但考虑到该操作方法将在响应 HTTP `POST` 请求时被调用，并且 `GuestResponse` 类型是一个 C# 类，这两者是如何关联起来的呢？

答案是模型绑定，这是一个有用的 MVC 特性，它解析传入的数据，并使用 HTTP 请求中的键/值对来填充领域模型类型的属性。

模型绑定是一个强大且可定制的特性，它消除了直接处理 HTTP 请求的繁琐工作，让你能够处理 C# 对象，而不是处理浏览器发送的单个数据值。作为参数传递给操作方法的 `GuestResponse` 对象会自动填充表单字段中的数据。我将在第 26 章深入探讨模型绑定的细节，包括如何对其进行定制。

应用程序的目标之一是呈现一个包含出席者详细信息的摘要页面，这意味着我需要跟踪收到的回复。我将通过创建一个内存中的对象集合来实现这一点。这在真实应用程序中并不实用，因为当应用程序停止或重启时，回复数据将会丢失，但这种方法可以让我将重点放在 MVC 上，并创建一个可以轻松重置为初始状态的应用程序。

> **提示**
> 我将在第 8 章中演示如何使用 MVC 持久化存储和访问数据，作为名为 SportsStore 的更真实示例应用程序的一部分。

我通过右键单击 `Models` 文件夹并从弹出菜单中选择“添加 ➤ 类”来向项目添加一个文件。我将文件名设置为 `Repository.cs`，并用它来定义清单 2-14 中所示的类。

```csharp
using System.Collections.Generic;

namespace PartyInvites.Models {
    public static class Repository {
        private static List<GuestResponse> responses = new List<GuestResponse>();

        public static IEnumerable<GuestResponse> Responses {
            get {
                return responses;
            }
        }

        public static void AddResponse(GuestResponse response) {
            responses.Add(response);
        }
    }
}
```

**清单 2-14. `Models` 文件夹中 `Repository.cs` 文件的内容**

`Repository` 类及其成员被设置为 `static`，这将使我能够轻松地在应用程序的不同位置存储和检索数据。MVC 提供了一种更复杂的方法来定义通用功能，称为依赖注入，我将在第 18 章中描述，但对于像这样简单的应用程序，静态类是一个很好的入门方式。

## 存储回复

现在我已经有了存储数据的地方，我可以更新接收 HTTP POST 请求的操作方法，如清单 2-15 所示。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View("MyView");
        }

        [HttpGet]
        public ViewResult RsvpForm() {
            return View();
        }

        [HttpPost]
        public ViewResult RsvpForm(GuestResponse guestResponse) {
            Repository.AddResponse(guestResponse);
            return View("Thanks", guestResponse);
        }
    }
}
```

## 清单 2-15. 更新 `HomeController.cs` 文件中的一个操作方法

处理请求中发送的表单数据，我所要做的就是处理传递给操作方法的 `GuestResponse` 对象——在本例中，将其作为参数传递给 `Repository.AddResponse` 方法，以便存储回复。

### 为什么模型绑定不像 Web Forms

在第 1 章中，我解释了传统 ASP.NET Web Forms 的缺点之一是它向开发者隐藏了 HTTP 和 HTML 的细节。你可能想知道，我在清单 2-15 中用于从 HTTP POST 请求创建 `GuestResponse` 对象的 MVC 模型绑定是否在做同样的事情。

并非如此。模型绑定使我免于检查 HTTP 请求并提取所需所有数据值这一繁琐且容易出错的任务，但是（这是重要的一点）如果我想要手动处理请求，我完全可以做到，因为 MVC 提供了对所有请求数据的简便访问。没有任何东西对开发者隐藏，但有许多有用的特性使得处理 HTTP 和 HTML 更加简单和容易；然而，使用这些特性是可选的。

这看起来可能是一个微妙的区别，但随着你对 MVC 的深入了解，你会发现开发体验与传统的 Web Forms 完全不同，并且你始终清楚应用程序接收的请求是如何被处理的。

在 `RsvpForm` 操作方法中调用 `View` 方法告诉 MVC 渲染一个名为 `Thanks` 的视图，并将 `GuestResponse` 对象传递给该视图。要创建该视图，请在解决方案资源管理器中右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择“添加 ➤ 新建项”。在 ASP.NET 类别中选择 MVC 视图页模板，将名称设置为 `Thanks.cshtml`，然后单击“添加”按钮。Visual Studio 将创建 `Views/Home/Thanks.cshtml` 文件并打开它进行编辑。将文件内容更改为与清单 2-16 匹配。

```html
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>感谢</title>
</head>
<body>
    <h1>谢谢你，@Model.Name！</h1>
    @if (Model.WillAttend == true) {
        @:你能来真是太好了。饮料已经放在冰箱里了！
    } else {
        @:很遗憾你不能来，但感谢你让我们知道。
    }
    <p>点击此处查看谁要来。</p>
</body>
</html>
```

## 清单 2-16. `Views/Home` 文件夹中 `Thanks.cshtml` 文件的内容

`Thanks.cshtml` 视图使用 Razor 根据我传递给 `RsvpForm` 操作方法中 `View` 方法的 `GuestResponse` 属性的值来显示内容。Razor 的 `@model` 表达式指定了该视图强类型化的领域模型类型。

为了访问域对象中属性的值，我使用 `Model.PropertyName`。例如，要获取 `Name` 属性的值，我调用 `Model.Name`。如果 Razor 语法看起来难以理解，请不要担心——我将在第 5 章中详细解释。

现在我已经创建了 `Thanks` 视图，就有了一个使用 MVC 处理表单的基本工作示例。在 Visual Studio 中，从“调试”菜单中选择“开始调试”来启动应用程序，点击“RSVP Now”链接，向表单添加一些数据，然后点击“Submit RSVP”按钮。您将看到如图 2-17 所示的结果（如果您的名字不是 Joe 或者您表示无法参加，结果会有所不同）。

![A338050_7_En_2_Fig17_HTML.jpg](img/A338050_7_En_2_Fig17_HTML.jpg)

图 2-17. Thanks 视图

### 显示响应

在 `Thanks.cshtml` 视图的末尾，我添加了一个 `a` 元素来创建一个链接，用于显示参加聚会的人员列表。我使用了 `asp-action` 标签助手属性来创建一个指向名为 `ListResponses` 的操作方法的 URL，如下所示：

```html
...
<a asp-action="ListResponses">Click here to see who is coming.</a>
...
```

如果将鼠标悬停在浏览器显示的链接上，您会看到它指向 `/Home/ListResponses` URL。这个 URL 与 `Home` 控制器中的任何操作方法都不对应，如果您点击该链接，将会看到一个 404 Not Found 错误页面。

我将通过在 `Home` 控制器中创建该 URL 所指向的操作方法来解决这个问题，如清单 2-17 所示。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;
using System.Linq;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View("MyView");
        }

        public ViewResult RsvpForm() {
            return View();
        }

        public ViewResult Thanks(GuestResponse guestResponse) {
            Repository.AddResponse(guestResponse);
            return View(guestResponse);
        }

        public ViewResult ListResponses() {
            return View(Repository.Responses.Where(r => r.WillAttend == true));
        }
    }
}
```

清单 2-17. 在 Controllers 文件夹的 `HomeController.cs` 文件中添加一个操作方法

新的操作方法名为 `ListResponses`，它调用 `View` 方法，并将 `Repository.Responses` 属性作为参数传递。这就是操作方法如何向强类型视图提供数据的方式。`GuestResponse` 对象的集合使用 LINQ 进行过滤，以便只使用肯定的响应。

`ListResponses` 操作方法没有指定用于显示 `GuestResponse` 对象集合的视图名称，这意味着将使用默认的命名约定，MVC 将在 `Views/Home` 和 `Views/Shared` 文件夹中查找名为 `ListResponses.cshtml` 的视图。要创建该视图，请在解决方案资源管理器中右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择“添加” ➤ “新建项”。选择“MVC 视图页”模板，将名称设置为 `ListResponses.cshtml`，然后点击“添加”按钮。编辑新视图的内容，使其与清单 2-18 匹配。

```html
@model IEnumerable<PartyInvites.Models.GuestResponse>

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Responses</title>
</head>
<body>
    <h2>Here is the list of people attending the party</h2>
    <table>
        <thead>
            <tr><th>Name</th><th>Email</th><th>Phone</th></tr>
        </thead>
        <tbody>
            @foreach (PartyInvites.Models.GuestResponse r in Model) {
                <tr>
```

## 显示接受情况

```html
<td>@r.Name</td>

<td>@r.Email</td>

<td>@r.Phone</td>

</tr>

}

</tbody>

</table>

</body>

</html>
```

清单 2-18. 在 `Views/Home` 文件夹的 `ListResponses.cshtml` 文件中显示接受情况

Razor 视图文件具有`cshtml`文件扩展名，因为它们是 C#代码和 HTML 元素的混合体。您可以在清单 2-18 中看到这一点，我使用了一个`foreach`循环来处理操作方法通过`View`方法传递给视图的每个`GuestResponse`对象。与普通的 C# `foreach`循环不同，Razor `foreach`循环的主体包含 HTML 元素，这些元素会被添加到将发送回浏览器的响应中。在此视图中，每个`GuestResponse`对象都会生成一个`tr`元素，该元素包含填充了对象属性值的`td`元素。

要查看列表的效果，请从“开始”菜单中选择“开始调试”来运行应用程序，提交一些表单数据，然后点击链接查看响应列表。您将看到自应用程序启动以来所输入数据的摘要，如图 2-18 所示。该视图没有以吸引人的方式呈现数据，但这暂时足够了，我将在本章后面处理应用程序的样式问题。

![A338050_7_En_2_Fig18_HTML.jpg](img/A338050_7_En_2_Fig18_HTML.jpg)

图 2-18. 显示聚会参加者列表

## 添加验证

现在我可以为应用程序添加数据验证了。如果没有验证，用户可能会输入无意义的数据，甚至提交空表单。在 MVC 应用程序中，您通常将验证应用于域模型，而不是用户界面。这意味着您在一个地方定义验证，但它在应用程序中使用该模型类的任何地方都生效。MVC 支持使用`System.ComponentModel.DataAnnotations`命名空间中的属性进行声明式验证规则定义，这意味着验证约束是使用标准的 C#属性功能来表达的。清单 2-19 展示了如何将这些属性应用于`GuestResponse`模型类。

```csharp
using System.ComponentModel.DataAnnotations;

namespace PartyInvites.Models {

    public class GuestResponse {

        [Required(ErrorMessage = "Please enter your name")]

        public string Name { get; set; }

        [Required(ErrorMessage = "Please enter your email address")]

        [RegularExpression(".+\\@.+\\..+",

            ErrorMessage = "Please enter a valid email address")]

        public string Email { get; set; }

        [Required(ErrorMessage = "Please enter your phone number")]

        public string Phone { get; set; }

        [Required(ErrorMessage = "Please specify whether you'll attend")]

        public bool? WillAttend { get; set; }

    }

}
```

清单 2-19. 在 `Models` 文件夹的 `GuestResponse.cs` 文件中应用验证

MVC 会自动检测这些属性，并在模型绑定过程中使用它们来验证数据。我导入了包含验证属性的命名空间，因此无需限定名称即可引用它们。

**提示**

如前所述，我对`WillAttend`属性使用了可为空的`bool`。这样做是为了能够应用`Required`验证属性。如果我使用了常规的`bool`，那么通过模型绑定接收到的值只能是`true`或`false`，并且我无法判断用户是否选择了值。可为空的`bool`有三个可能的值：`true`、`false`和`null`。如果用户没有选择值，浏览器会发送`null`值，这会导致`Required`属性报告验证错误。这是一个很好的例子，展示了 MVC 如何将 C#功能与 HTML 和 HTTP 优雅地结合起来。

我使用控制器类中的`ModelState.IsValid`属性来检查是否存在验证问题。清单 2-20 展示了如何在`Home`控制器类中启用`POST`的`RsvpForm`操作方法中执行此操作。

```csharp
using System;

using Microsoft.AspNetCore.Mvc;

using PartyInvites.Models;

using System.Linq;

namespace PartyInvites.Controllers {

    public class HomeController : Controller {

        public ViewResult Index() {

            int hour = DateTime.Now.Hour;

            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";

            return View("MyView");

        }

        [HttpGet]

        public ViewResult RsvpForm() {

            return View();

        }

        [HttpPost]

        public ViewResult RsvpForm(GuestResponse guestResponse) {

            if (ModelState.IsValid) {

                Repository.AddResponse(guestResponse);

                return View("Thanks", guestResponse);

            } else {

                return View();

            }

        }

        public ViewResult ListResponses() {

            return View(Repository.Responses.Where(r => r.WillAttend == true));

        }

    }

}
```

清单 2-20. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中检查验证错误

`Controller`基类提供了一个名为`ModelState`的属性，该属性提供有关 HTTP 请求数据转换为 C#对象的信息。如果`ModelState.IsValid`属性返回`true`，那么我就知道 MVC 已经能够满足我通过`GuestResponse`类上的属性指定的验证约束。当发生这种情况时，我会渲染`Thanks`视图，就像之前所做的那样。

如果 `ModelState.IsValid` 属性返回 `false`，则表明存在验证错误。`ModelState` 属性返回的对象提供了所遇到的每个问题的详细信息，但我无需深入这些细节，因为我可以利用一个有用的功能：通过调用不带任何参数的 `View` 方法，自动引导用户解决所有问题。

当 MVC 渲染视图时，Razor 能够访问与请求相关的所有验证错误的详细信息，而标签助手可以访问这些细节，向用户显示验证错误。清单 2-21 展示了向 `RsvpForm` 视图添加验证标签助手属性的过程。

```html
@model PartyInvites.Models.GuestResponse

@{

    Layout = null;

}

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>RsvpForm</title>

</head>

<body>

    <form asp-action="RsvpForm" method="post">

        <div asp-validation-summary="All"></div>

        <p>
```

清单 2-21. 在 `Views/Home` 文件夹的 `RsvpForm.cshtml` 文件中添加验证摘要

```html
<label asp-for="Name">你的名字：</label>
<input asp-for="Name" />
</p>
<p>
<label asp-for="Email">你的邮箱：</label>
<input asp-for="Email" />
</p>
<p>
<label asp-for="Phone">你的电话：</label>
<input asp-for="Phone" />
</p>
<p>
<label>你会参加吗？</label>
<select asp-for="WillAttend">
<option value="">选择一个选项</option>
<option value="true">是的，我会去</option>
<option value="false">不，我去不了</option>
</select>
</p>
<button type="submit">提交 RSVP</button>
</form>
</body>
</html>
```

`asp-validation-summary` 属性应用于 `div` 元素，当视图被渲染时，它会显示一个验证错误列表。`asp-validation-summary` 属性的值来自一个名为 `ValidationSummary` 的枚举，该枚举指定摘要将包含哪些类型的验证错误。我指定了 `All`，这对大多数应用程序来说是一个很好的起点，我将在第 27 章中描述其他值并解释它们的工作原理。

要查看验证摘要的工作方式，请运行应用程序，填写“名字”字段，然后在不输入任何其他数据的情况下提交表单。您将看到验证错误的摘要，如图 2-19 所示。

![A338050_7_En_2_Fig19_HTML.jpg](img/A338050_7_En_2_Fig19_HTML.jpg)

图 2-19. 显示验证错误

`RsvpForm` 操作方法只有在应用于 `GuestResponse` 类的所有验证约束都得到满足后，才会渲染 `Thanks` 视图。请注意，输入到 `Name` 字段的数据被保留下来，并在 Razor 渲染带有验证摘要的视图时再次显示。这是模型绑定的另一个好处，它简化了表单数据的处理。

> **注意**
> 如果您使用过 ASP.NET Web Forms，您会知道 Web Forms 有一个服务器控件的概念，它通过将值序列化到一个名为 `__VIEWSTATE` 的隐藏表单字段中来保留状态。MVC 模型绑定与 Web Forms 的服务器控件、回发或视图状态概念无关。MVC 不会在渲染的 HTML 页面中注入隐藏的 `__VIEWSTATE` 字段。相反，它通过设置 `input` 元素的 `value` 属性来包含数据。

## 高亮无效字段

将模型属性与元素关联的标签助手属性具有一个便捷功能，可与模型绑定结合使用。当模型类属性验证失败时，助手属性会生成略有不同的 HTML。以下是当没有验证错误时，为 Phone 字段生成的 `input` 元素：

```html
<input class="form-control" id="Phone" name="Phone" type="text" value="" />
```

作为对比，以下是用户在未向文本字段输入任何数据的情况下提交表单后（这是一个验证错误，因为我将 `Required` 验证属性应用于 `GuestResponse` 类的 `Phone` 属性）生成的相同 HTML 元素：

```html
<input class="form-control input-validation-error" id="Phone" name="Phone" type="text" value="" />
```

我已突出显示了差异：`asp-for` 标签助手属性将 `input` 元素添加到了一个名为 `input-validation-error` 的类中。我可以通过创建一个包含此类以及其他不同 HTML 助手属性所用类的 CSS 样式的样式表来利用此功能。

MVC 项目中的惯例是，交付给客户端的静态内容放置在 `wwwroot` 文件夹中，并按内容类型组织，因此 CSS 样式表放入 `wwwroot/css` 文件夹，JavaScript 文件放入 `wwwroot/js` 文件夹，依此类推。

要创建样式表，请在 Visual Studio 的解决方案资源管理器中右键单击 `wwwroot/css` 文件夹，选择“添加” ➤ “新建项”，导航到“ASP.NET Core” ➤ “Web” ➤ “内容”部分，然后从模板列表中选择“样式表”，如图 2-20 所示。

> **提示**
> 使用 Web 应用程序模板创建项目时，Visual Studio 会在 `wwwroot/css` 文件夹中创建一个 `site.css` 文件。你可以忽略此文件，本章中我不会使用它。

![A338050_7_En_2_Fig20_HTML.jpg](img/A338050_7_En_2_Fig20_HTML.jpg)

图 2-20. 创建 CSS 样式表

将文件名设置为 `styles.css`，单击“添加”按钮创建样式表，然后编辑新文件，使其包含清单 2-22 中所示的样式。

清单 2-22. `wwwroot/css` 文件夹中 `styles.css` 文件的内容

```css
.field-validation-error    {color: #f00;}
.field-validation-valid    { display: none;}
.input-validation-error    { border: 1px solid #f00; background-color: #fee; }
.validation-summary-errors { font-weight: bold; color: #f00;}
.validation-summary-valid  { display: none;}
```

为了应用此样式表，我在 `RsvpForm` 视图的 `head` 部分添加了一个 `link` 元素，如清单 2-23 所示。

清单 2-23. 在 `RsvpForm.cshtml` 视图中添加对样式表的引用

```html
...
RsvpForm
...
```

**清单 2-23.** 在 `Views/Home` 文件夹的 `RsvpForm.cshtml` 文件中应用样式表

`link` 元素使用 `href` 属性来指定样式表的位置。请注意，URL 中省略了 `wwwroot` 文件夹。`ASP.NET` 的默认配置包含对提供静态内容（如图像、CSS 样式表和 JavaScript 文件）的支持，并且它会自动将请求映射到 `wwwroot` 文件夹。我将在第 14 章中描述 `ASP.NET` 和 `MVC` 的配置过程。

> **提示**
> 有一个专门用于处理样式表的标签帮助程序，如果你有大量文件需要管理，它会非常有用。详情请见第 25 章。

应用样式表后，当提交的数据导致验证错误时，将显示更直观的验证错误，如图 2-21 所示。

![A338050_7_En_2_Fig21_HTML.jpg](img/A338050_7_En_2_Fig21_HTML.jpg)

**图 2-21.** 自动高亮显示的验证错误

## 为内容设置样式

应用程序的所有功能目标都已实现，但应用程序的整体外观很差。当你像我为本示例所做的那样，使用 Web 应用程序模板创建项目时，Visual Studio 会安装一些常见的客户端开发包。虽然我不喜欢使用模板项目，但我确实喜欢微软选择的客户端库。其中一个库叫做 Bootstrap，它是一个很棒的 CSS 框架，最初由 Twitter 开发，后来本身已成为一个主要的开源项目，并已成为 Web 应用程序开发的中流砥柱。

> **注意**
> 在我撰写本文时，Bootstrap 3 是当前版本，但版本 4 正在开发中。微软可能会在 Visual Studio 的后续版本中更新 Web 应用程序模板所使用的 Bootstrap 版本，这可能会导致内容显示不同。这对本书的其他章节来说不是问题，因为我会向你展示如何显式指定包版本，以便获得预期的结果。

### 为 Welcome 视图设置样式

Bootstrap 的基本功能是通过将类应用于元素来实现的，这些类对应于添加到 `wwwroot/lib/bootstrap` 文件夹中的文件中定义的 CSS 选择器。你可以从 [`http://getbootstrap.com`](http://getbootstrap.com) 获取 Bootstrap 定义的类的完整详细信息，但你可以看到我如何在清单 2-24 中对 `MyView.cshtml` 视图文件应用了一些基本样式。

```
@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="text-center">
        <h2>We're going to have an exciting party!</h2>
        <h3>And you are invited</h3>
        <a class="btn btn-primary" asp-action="RsvpForm">RSVP Now</a>
    </div>
</body>
</html>
```

**清单 2-24.** 将 Bootstrap 添加到 `Views/Home` 文件夹的 `MyView.cshtml` 文件中

我添加了一个 `link` 元素，其 `href` 属性从 `wwwroot/lib/bootstrap/dist/css` 文件夹加载 `bootstrap.css` 文件。惯例是将第三方 CSS 和 JavaScript 包安装到 `wwwroot/lib` 文件夹中，我将在第 6 章中描述用于管理这些包的工具。

导入 Bootstrap 样式表后，我需要为我的元素设置样式。这是一个简单的示例，因此我只需要使用少量的 Bootstrap CSS 类：`text-center`、`btn` 和 `btn-primary`。

`text-center` 类使元素及其子元素的内容居中。`btn` 类将 `button`、`input` 或 `a` 元素样式化为漂亮的按钮，而 `btn-primary` 类指定我希望按钮呈现的颜色范围中的哪一种。你可以通过运行应用程序来查看效果，如图 2-22 所示。

![A338050_7_En_2_Fig22_HTML.jpg](img/A338050_7_En_2_Fig22_HTML.jpg)

**图 2-22.** 为视图设置样式

你显然会看出我不是一个网页设计师。事实上，小时候，我因为完全没有艺术天赋而被免除了美术课。这带来了一个令人愉快的结果，即腾出了更多时间上数学课，但也意味着我的艺术技能从未超过普通 10 岁孩子的水平。对于一个真正的项目，我会寻求专业人士来帮助设计和样式化内容，但对于这个示例，我将独自完成，这意味着要尽可能克制和一致地应用 Bootstrap。

### 为 RsvpForm 视图设置样式

Bootstrap 定义了可用于样式化表单的类。我不打算详细说明，但你可以看到我如何在清单 2-25 中应用这些类。

```
@model PartyInvites.Models.GuestResponse
@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>RsvpForm</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="panel panel-success">
        <div class="panel-heading text-center"><h4>RSVP</h4></div>
        <div class="panel-body">
            <form class="p-a-1" asp-action="RsvpForm" method="post">
                <div asp-validation-summary="All"></div>
                <div class="form-group">
                    <label asp-for="Name">Your name:</label>
                    <input class="form-control" asp-for="Name" />
                </div>
                <div class="form-group">
                    <label asp-for="Email">Your email:</label>
                    <input class="form-control" asp-for="Email" />
                </div>
                <div class="form-group">
                    <label asp-for="Phone">Your phone:</label>
                    <input class="form-control" asp-for="Phone" />
                </div>
                <div class="form-group">
                    <label>Will you attend?</label>
                    <select class="form-control" asp-for="WillAttend">
                        <option value="">Choose an option</option>
                        <option value="true">Yes, I'll be there</option>
                        <option value="false">No, I can't come</option>
                    </select>
                </div>
                <div class="text-center">
```

## 为 RsvpForm 视图设置样式

此示例中的 Bootstrap 类创建了一个标题，只是为了给布局提供结构。为了样式化表单，我使用了 `form-group` 类，它用于样式化包含 `label` 和关联的 `input` 或 `select` 元素的元素。你可以在图 2-23 中看到样式的效果。

![A338050_7_En_2_Fig23_HTML.jpg](img/A338050_7_En_2_Fig23_HTML.jpg)

**图 2-23.** 为 RsvpForm 视图设置样式

## 为 Thanks 视图设置样式

下一个要设置样式的视图文件是 `Thanks.cshtml`，你可以在清单 2-26 中看到我是如何做到这一点的，使用的 CSS 类与我用于其他视图的类类似。为了使应用程序更易于管理，一个良好的原则是尽可能避免重复代码和标记。MVC 提供了几个有助于减少重复的功能，我将在后续章节中介绍这些功能。这些功能包括 Razor 布局（第 5 章）、分部视图（第 21 章）和视图组件（第 22 章）。

```html
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Thanks</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="text-center">
        <h2>Thank you, @Model.Name!</h2>
        @if (Model.WillAttend == true) {
            @:It's great that you're coming. The drinks are already in the fridge!
        } else {
            @:Sorry to hear that you can't make it, but thanks for letting us know.
        }
        <p>Click <a asp-action="ListResponses">here</a> to see who is coming.</p>
    </div>
</body>
</html>
```

**清单 2-26.** 将 Bootstrap 应用于 `Views/Home` 文件夹的 `Thanks.cshtml` 文件

图 2-24 显示了样式的效果。

![A338050_7_En_2_Fig24_HTML.jpg](img/A338050_7_En_2_Fig24_HTML.jpg)

**图 2-24.** 为 Thanks 视图设置样式

## 为 List 视图设置样式

最后需要样式化的视图是 `ListResponses`，它展示了与会者列表。样式化内容遵循与所有 Bootstrap 样式相同的基本方法，如代码清单 2-27 所示。

```html
@model IEnumerable<PartyInvites.Models.GuestResponse>

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Responses</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="panel panel-default">
        <div class="panel-heading">
            <h3>Here is the list of people attending the party</h3>
        </div>
        <table class="table table-striped">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Email</th>
                    <th>Phone</th>
                </tr>
            </thead>
            <tbody>
                @foreach (PartyInvites.Models.GuestResponse r in Model) {
                    <tr>
                        <td>@r.Name</td>
                        <td>@r.Email</td>
                        <td>@r.Phone</td>
                    </tr>
                }
            </tbody>
        </table>
    </div>
</body>
</html>
```

**清单 2-27.** 将 Bootstrap 添加到 `Views/Home` 文件夹的 `ListResponses.cshtml` 文件中

图 2-25 展示了与会者表格的呈现方式。将这些样式添加到视图中，就完成了示例应用程序，该应用程序现在满足了所有开发目标，并且外观得到了改进。

![A338050_7_En_2_Fig25_HTML.jpg](img/A338050_7_En_2_Fig25_HTML.jpg)

图 2-25. 样式化`ListResponses`视图

## 总结

在本章中，我创建了一个新的 MVC 项目，并用它构建了一个简单的数据输入应用程序，让您初步了解了 ASP.NET Core MVC 的架构和方法。我跳过了一些关键特性（包括 Razor 语法、路由和测试），但将在后续章节中深入探讨这些主题。在下一章中，我将描述 MVC 设计模式，这些模式构成了使用 ASP.NET Core MVC 进行有效开发的基础。

# 3. MVC 模式、项目和约定

在深入探讨 ASP.NET Core MVC 的细节之前，我想确保您熟悉 MVC 设计模式、其背后的思想，以及它如何转化为 ASP.NET Core MVC 项目。您可能已经了解本章中讨论的一些思想和约定，特别是如果您做过高级 ASP.NET 或 C# 开发。如果没有，我建议您仔细阅读——充分理解 MVC 背后的原理，有助于您在继续阅读本书时，将框架的特性置于上下文中理解。

## MVC 的历史

术语“模型-视图-控制器”（model-view-controller）自 20 世纪 70 年代末开始使用，起源于 Xerox PARC 的 Smalltalk 项目，当时它被构想为一种组织早期 GUI 应用程序的方式。原始 MVC 模式的一些细节与 Smalltalk 特定的概念（如屏幕和工具）紧密相关，但更广泛的概念仍然适用于应用程序，并且特别适合 Web 应用程序。

## 理解 MVC 模式

从高层次来看，MVC 模式意味着一个 MVC 应用程序将被拆分为至少三个部分。

*   `模型`，包含或表示用户处理的数据
*   `视图`，用于将模型的某些部分渲染为用户界面
*   `控制器`，处理传入请求，对模型执行操作，并选择要渲染给用户的视图

MVC 架构的每个部分都是明确定义且自包含的，这被称为`关注点分离`。操作模型中数据的逻辑仅包含在模型中，显示数据的逻辑仅包含在视图中，处理用户请求和输入的代码仅包含在控制器中。通过在每个部分之间进行清晰的划分，您的应用程序在其生命周期内将更易于维护和扩展，无论它变得多大。

### 理解模型

模型——MVC 中的 M——包含用户处理的数据。模型有两种主要类型：`视图模型`，仅表示从控制器传递给视图的数据；以及`领域模型`，包含业务领域中的数据，以及用于创建、存储和操作这些数据的操作、转换和规则，这些统称为`模型逻辑`。

模型是您的应用程序所处理领域的定义。例如，在银行应用程序中，模型代表了银行中应用程序支持的一切，例如账户、总账和客户信用额度，以及可用于操作模型中数据的操作，例如存款和从账户取款。模型还负责维护数据的整体状态和一致性——例如，确保所有交易都添加到分类账中，并且客户不能提取超出其权限或银行拥有的资金。

对于 MVC 模式中的每个组件，我将描述应该包含和不应该包含的内容。使用 MVC 模式构建的应用程序中的模型应该：

*   包含领域数据
*   包含用于创建、管理和修改领域数据的逻辑
*   提供一个干净的 API，公开模型数据及其操作

模型不应该：

*   公开模型数据如何获取或管理的细节（换句话说，数据存储机制的细节不应暴露给控制器和视图）
*   包含基于用户交互转换模型的逻辑（因为这是控制器的工作）
*   包含向用户显示数据的逻辑（这是视图的工作）

确保模型与控制器和视图隔离的好处是，您可以更轻松地测试逻辑（我将在第 7 章中描述单元测试），并且增强和维护整个应用程序更简单、更容易。

> **提示**
>
> 许多刚接触 MVC 模式的开发人员对在数据模型中包含逻辑的想法感到困惑，认为 MVC 模式的目标是将数据与逻辑分离。这是一种误解：MVC 模式的目标是将应用程序划分为三个功能区域，每个区域都可能包含逻辑和数据。目标不是从模型中消除逻辑。相反，是确保模型只包含用于创建和管理模型数据的逻辑。

## 理解控制器

控制器是 MVC 模式中的连接组织，充当数据模型和视图之间的管道。控制器定义了提供业务逻辑的动作，这些逻辑操作数据模型，并提供视图向用户显示的数据。

使用 MVC 模式构建的控制器应该：

*   包含基于用户交互更新模型所需的动作

控制器不应该：

*   包含管理数据外观的逻辑（这是视图的工作）
*   包含管理数据持久性的逻辑（这是模型的工作）

### 理解视图

视图包含向用户显示数据或从用户捕获数据以便控制器动作处理的逻辑。视图应该：

*   包含向用户呈现数据所需的逻辑和标记

视图不应该：

*   包含复杂的逻辑（这最好放在控制器中）
*   包含创建、存储或操作领域模型的逻辑

视图可以包含逻辑，但应该简单且谨慎使用。在视图中放置除了最简单的方法调用或表达式之外的任何内容，都会使整个应用程序更难测试和维护。

## ASP.NET 对 MVC 的实现

## ASP.NET Core MVC 与单页应用模式对比

### ASP.NET Core MVC 概述

顾名思义，ASP.NET Core MVC 将抽象的 MVC 模式适配到 ASP.NET 和 C# 开发领域。在 ASP.NET Core MVC 中，控制器是 C# 类，通常派生自 `Microsoft.AspNetCore.Mvc.Controller` 类。每个从 `Controller` 派生的类中的 `public` 方法都是一个动作方法（action method），它与一个 URL 相关联。当请求发送到与该动作方法关联的 URL 时，该动作方法中的语句会按顺序执行，以对领域模型执行某些操作，然后选择要显示给客户端的视图。图 3-1 展示了控制器、模型和视图之间的交互。

![A338050_7_En_3_Fig1_HTML.jpg](img/A338050_7_En_3_Fig1_HTML.jpg)

图 3-1. MVC 应用程序中的交互

ASP.NET Core MVC 使用一种名为 Razor 的视图引擎，该引擎负责处理视图以生成浏览器响应。Razor 视图是包含 C# 逻辑的 HTML 模板，这些逻辑用于处理模型数据，以生成响应模型变化的动态内容。我将在第 5 章中解释 Razor 的工作原理。

ASP.NET Core MVC 对领域模型的实现没有任何约束。你可以使用常规 C# 对象创建模型，并使用 .NET 支持的任何数据库、对象关系映射框架或其他数据工具实现持久化。

### 理解单页应用

Web 应用程序开发的历史倾向于将浏览器视为用于渲染 HTML 和响应鼠标点击的简单显示设备。这被称为往返式（round-trip）Web 应用程序风格。每次用户点击链接时，都会向 ASP.NET Core MVC 应用程序发送一个 HTTP 请求，控制器选择一个由 Razor 渲染的视图，并将其发送回浏览器，以便向用户显示新的 HTML 页面。所有逻辑、数据和状态都驻留在 ASP.NET Core MVC 服务器中，这简化了开发，并且意味着除了确保浏览器能够处理 Razor 视图中包含的 HTML 功能外，你无需过多关注浏览器。

相比之下，单页应用将浏览器纳入应用程序平台。服务器负责管理应用程序的数据，而运行在浏览器中的 JavaScript 代码请求这些数据，将其显示给用户，并响应用户交互。在单页应用中，模型、视图和控制器的职责由浏览器和服务器共同承担。应用程序的 ASP.NET Core MVC 部分不是向浏览器发送完整的 HTML 页面，而是提供对应用程序数据的访问，这些数据由 JavaScript 框架（如 Angular 或 React）查询和显示。

单页应用可能比往返式应用响应更快，但创建起来更复杂，并且需要同时具备 C# 和 JavaScript 技能才能有效开发，其难度不应被低估。在第 20 章中，我将演示如何在此类应用中使用 ASP.NET Core MVC 提供数据，但我不会演示单页应用开发，这本身就是一个独立的主题。我偏好的 JavaScript 框架是 Angular，我曾在《Pro Angular》一书中介绍过它。如果你想将 Angular 与 ASP.NET Core MVC 结合使用，请参阅我的《Essential Angular for ASP.NET Core MVC》一书。

## MVC 与其他模式的比较

当然，MVC 并不是唯一的软件架构模式。还有许多其他模式，其中一些非常流行，或者曾经非常流行。通过观察替代方案，你可以学到很多关于 MVC 的知识。在以下小节中，我将简要描述构建应用程序的不同方法，并将其与 MVC 进行对比。其中一些模式是 MVC 主题的变体，而另一些则完全不同。

我并不是说 MVC 适用于所有情况。我主张选择最佳的方法来解决手头的问题。正如你将看到的，在某些情况下，一些竞争模式与 MVC 一样有用，甚至更好。我鼓励你在选择模式时做出明智且深思熟虑的决定。你正在阅读本书这一事实表明你已经对 MVC 模式有了一定的承诺，但保持尽可能广阔的视野总是有益的。

### 理解智能 UI 模式

最常见的设计模式之一是智能用户界面（smart UI）。大多数程序员在其职业生涯中都曾创建过智能 UI 应用程序——我当然也创建过。如果你使用过 Windows Forms 或 ASP.NET Web Forms，那么你也创建过。

要构建智能 UI 应用程序，开发人员需要构建用户界面，通常是通过将一组组件或控件拖放到设计图面或画布上。控件通过为按钮按下、按键、鼠标移动等事件发出事件来报告与用户的交互。开发人员添加代码以在一系列事件处理程序中响应这些事件；这些是当特定组件上的特定事件被触发时被调用的小代码块。这创建了一个单体应用程序，如图 3-2 所示。处理用户界面和业务逻辑的代码完全混合在一起，没有任何关注点分离。定义数据输入可接受值、查询数据或修改用户帐户的代码最终分散在各处，并通过事件预期的顺序耦合在一起。

![A338050_7_En_3_Fig2_HTML.jpg](img/A338050_7_En_3_Fig2_HTML.jpg)

图 3-2. 智能 UI 模式

智能 UI 非常适合简单项目，因为你可以快速获得良好的结果（相比之下，MVC 开发需要先期投入时间才能交付成果，正如你将在第 8 章中看到的那样）。智能 UI 也适用于用户界面原型设计。这些设计图面工具可能非常出色，如果你与客户坐在一起，想要捕获界面的外观和流程需求，智能 UI 工具可以是一种快速且响应迅速的方式来生成和测试不同的想法。

最大的缺点是智能 UI 难以维护和扩展。将领域模型和业务逻辑代码与用户界面代码混合在一起会导致重复，相同的业务逻辑片段被复制粘贴以支持新添加的组件。找到所有重复的部分并应用修复可能很困难。在不破坏现有功能的情况下添加新功能几乎是不可能的。测试智能 UI 应用程序也可能很困难。唯一的方法是模拟用户交互，这远非理想，并且难以提供完整的测试覆盖。

在 MVC 世界中，智能 UI 通常被称为反模式（anti-pattern）：一种应该不惜一切代价避免的东西。这种反感至少部分源于人们在花费了部分职业生涯试图开发和维护失控的智能 UI 应用程序之后，转而寻找 MVC 作为替代方案。

话虽如此，完全拒绝智能 UI 模式是错误的。智能 UI 模式并非一无是处，这种方法也有积极的方面。智能 UI 应用程序开发快速且容易。组件和设计工具的生产商投入了大量精力来使开发体验愉快，即使是最缺乏经验的程序员也能在短短几个小时内制作出看起来专业且功能合理的东西。

#### 智能 UI 应用程序的最大弱点

智能 UI 应用程序的最大弱点——可维护性——在小型开发项目中并不会显现。如果你正在为一个小众用户群体制作一个简单的工具，智能 UI 应用程序可能是一个不错的解决方案。MVC 应用程序带来的额外复杂性根本没必要。

### 理解模型-视图架构

在智能 UI 应用程序中，维护问题往往出现在业务逻辑层面，这些逻辑最终会分散到整个应用程序中，使得修改或添加功能变得充满风险。模型-视图架构在这方面提供了改进，它将业务逻辑抽取到一个独立的领域模型中。这样一来，数据、流程和规则都集中在应用程序的一个部分，如图 3-3 所示。

![A338050_7_En_3_Fig3_HTML.jpg](img/A338050_7_En_3_Fig3_HTML.jpg)

图 3-3. 模型-视图模式

模型-视图架构相比整体式的智能 UI 模式是一种改进——例如，它更容易维护——但会出现两个问题。第一个问题是，由于 UI 和领域模型紧密集成，对其中任何一个进行单元测试都可能很困难。第二个问题源于实践，而非模式本身的定义。模型通常包含大量数据访问代码——这并非必然，但通常如此——这意味着数据模型不仅包含业务数据、操作和规则。

### 理解经典三层架构

为了解决模型-视图架构的问题，三层架构将持久化代码从领域模型中分离出来，并将其放入一个名为数据访问层（DAL）的新组件中。如图 3-4 所示。

![A338050_7_En_3_Fig4_HTML.jpg](img/A338050_7_En_3_Fig4_HTML.jpg)

图 3-4. 三层模式

三层架构是业务应用程序中使用最广泛的模式。它对 UI 的实现方式没有限制，并且在不至于过于复杂的情况下提供了良好的关注点分离。而且，只要稍加注意，就可以创建出相对容易进行单元测试的 DAL。你可以看到经典三层应用程序与 MVC 模式之间的明显相似之处。区别在于，当 UI 层直接与点击事件驱动的 GUI 框架（如 Windows Forms 或 ASP.NET Web Forms）耦合时，几乎不可能进行自动化单元测试。并且由于三层应用程序的 UI 部分可能很复杂，因此存在大量无法进行严格测试的代码。

在最坏的情况下，三层模式在 UI 层缺乏强制约束，意味着许多此类应用程序最终会沦为伪装成智能 UI 应用程序，实际上并没有真正的关注点分离。这会导致最糟糕的结果：一个无法测试、无法维护且过度复杂的应用程序。

## 理解 MVC 的变体

我已经描述了 MVC 应用程序的核心设计原则，特别是它们如何应用于 ASP.NET Core MVC。其他人对该模式的不同方面有不同的解读，并对其进行了补充、调整或改编，以适应其项目的范围和主题。在接下来的章节中，我将简要概述 MVC 主题的两种最流行的变体。理解这些变体对于使用 ASP.NET Core MVC 并非必需，我提供这些信息只是为了完整性，因为你会在大多数关于软件模式的讨论中听到这些术语。

### 理解模型-视图-展示器模式

模型-视图-展示器（MVP）是 MVC 的一种变体，旨在更轻松地适应有状态的 GUI 平台，如 Windows Forms 或 ASP.NET Web Forms。这是一次值得尝试的努力，旨在获得智能 UI 模式的最佳方面，同时避免其通常带来的问题。

在这种模式中，展示器承担与 MVC 控制器相同的职责，但它与有状态的视图有更直接的关系，根据用户的输入和操作直接管理 UI 组件中显示的值。该模式有两种实现方式。

*   **被动视图实现**：其中视图不包含任何逻辑。视图是 UI 控件的容器，由展示器直接操作。
*   **监督控制器实现**：其中视图可能负责部分展示逻辑（例如数据绑定），并被赋予对领域模型中数据源的引用。

这两种方法的区别在于视图的智能程度。无论哪种方式，展示器都与 GUI 框架解耦，这使得展示器逻辑更简单，适合进行单元测试。

### 理解模型-视图-视图模型模式

模型-视图-视图模型（MVVM）模式是 MVC 的一种较新变体。它源自微软，并用于 Windows Presentation Foundation（WPF）。在 MVVM 模式中，模型和视图的角色与它们在 MVC 中的角色相同。区别在于 MVVM 的视图模型概念，它是用户界面的抽象表示。通常，视图模型是一个 C# 类，它公开了要在 UI 中显示的数据的属性，以及可以从 UI 调用的数据操作。与 MVC 控制器不同，MVVM 视图模型不认为存在视图（或任何特定的 UI 技术）。MVVM 视图使用 WPF 的绑定功能，将视图中控件公开的属性（如下拉菜单中的项目或按下按钮的效果）与视图模型公开的属性进行双向关联。

> **提示**
> MVC 模式也使用术语“视图模型”，但指的是一个简单的模型类，仅用于将数据从控制器传递到视图，这与领域模型不同，后者是数据、操作和规则的复杂表示。

## 理解 ASP.NET Core MVC 项目

当你创建一个新的 ASP.NET Core MVC 项目时，Visual Studio 会为你提供一些关于项目中初始内容的选择。其目的是为了简化新开发人员的学习过程，并对常见功能和任务应用一些节省时间的最佳实践。我并不喜欢这种千篇一律的项目或代码方法。初衷是好的，但执行效果却不尽如人意。我最喜欢 ASP.NET Core 和 MVC 的特点之一，就是我在定制平台以适应自己的开发风格方面拥有极大的灵活性。Visual Studio 创建并填充的项目、类和视图让我感觉受到了束缚，不得不按照别人的风格工作。我还发现这些内容和配置过于通用和乏味，没什么用处。微软不可能知道需要什么样的应用程序，所以它覆盖了所有基础，但方式过于泛化，以至于我最终还是会删掉默认内容。

我的建议（给那些错误地来问我的人）是，从一个空项目开始，然后添加你需要的文件夹、文件和包。这样你不仅能学到更多关于 MVC 工作方式的知识，还能完全控制你的应用程序包含什么。

但我的偏好不应影响你的开发体验。你可能会发现这些模板比我更有用，特别是如果你刚接触 ASP.NET 开发，并且还没有形成适合自己的开发风格。你也可能会发现项目模板是一个有用的资源和创意的来源，不过你应该谨慎行事，在完全理解某个功能的工作原理之前，不要将其添加到应用程序中。

### 创建项目

当你首次创建一个新的 ASP.NET Core 项目时，你会看到一系列起始选项，如图 3-5 所示。

![A338050_7_En_3_Fig5_HTML.jpg](img/A338050_7_En_3_Fig5_HTML.jpg)

图 3-5. ASP.NET Core 项目模板

`Empty` 项目模板包含 ASP.NET Core 的基础结构，但不包含 MVC 应用程序所需的库或配置。`Web API` 项目模板包含 ASP.NET Core 和 MVC，并附带一个示例应用程序，演示如何使用 API 控制器（我将在第 20 章中介绍）接收和处理来自客户端的数据请求。

`Web Application (Model-View-Controller)` 项目模板包含 ASP.NET Core 和 MVC，并附带一个示例应用程序，演示如何生成 HTML 内容。`Web API` 和 `Web Application (Model-View-Controller)` 模板可以配置不同的方案，用于验证用户身份并授权其访问应用程序。

其他模板则提供了适用于单页应用程序框架（Angular 和 React）以及 Razor Pages（允许在文件中混合代码和标记，融合控制器和视图的角色，并以牺牲 MVC 模型的某些优势来换取简洁性）的初始内容。

项目模板可能会给人一种印象，即你需要遵循特定路径来创建某种 ASP.NET Core 应用程序，但事实并非如此。这些模板只是通向相同功能的不同起点，你可以向使用任何模板创建的项目中添加所需的任何功能。例如，我将在第 20 章中解释如何处理 HTTP 数据请求，并在第 28、29 和 30 章中解释身份验证和授权，所有这些操作都是从 `Empty` 项目模板开始的。

项目模板之间的真正区别在于 Visual Studio 创建项目时添加的初始库、配置文件、代码和内容集。最简单的模板（`Empty`）和最复杂的模板（`Web Application (Model-View-Controller)`）之间存在许多差异，如图 3-6 所示，该图显示了使用每个模板创建项目后的解决方案资源管理器。对于 `Web Application (Model-View-Controller)` 模板，我不得不将解决方案资源管理器聚焦到不同的文件夹，因为单个列表对于打印页面来说太长了。

![A338050_7_En_3_Fig6_HTML.jpg](img/A338050_7_En_3_Fig6_HTML.jpg)

图 3-6. Empty 和 Web Application (MVC) 模板添加到项目中的默认内容

`Web Application (Model-View-Controller)` 模板添加到项目中的额外文件看起来令人生畏，但其中许多只是常见功能的占位符或示例实现。其他一些文件则用于设置 MVC 或配置 ASP.NET Core。还有一些是客户端库，你将把它们合并到应用程序生成的 HTML 中。现在这些文件列表可能看起来令人不知所措，但当你读完本书时，你就会理解每个文件的作用。

无论你使用哪个模板创建项目，都会出现一些通用的文件夹和文件。项目中的某些项目具有特殊角色，这些角色被硬编码到 ASP.NET Core、MVC 或 Visual Studio 提供的某个工具中。其他项目则遵循大多数 ASP.NET Core 或 MVC 项目中使用的命名约定。在表 3-1 中，我描述了在 ASP.NET Core MVC 项目中会遇到的重要文件和文件夹，其中一些默认情况下不存在于项目中，但我将在后续章节中介绍它们。

表 3-1. MVC 项目项摘要

| 文件夹或文件 | 描述 |
| --- | --- |
| `/Areas` | 区域是将大型应用程序划分为较小部分的一种方式。我将在第 16 章中介绍区域。 |
| `/Dependencies` | 依赖项项提供项目所依赖的所有包的详细信息。我将在第 6 章中介绍 Visual Studio 使用的包管理器。 |
| `/Components` | 这是定义视图组件类的位置，这些类用于显示购物车等独立功能。我将在第 22 章中介绍视图组件。 |
| `/Controllers` | 这是放置控制器类的位置。这是一个约定。你可以将控制器类放在任何你喜欢的地方，因为它们都会被编译到同一个程序集中。我将在第 17 章中详细介绍控制器。 |
| `/Data` | 这是定义数据库上下文类的位置，尽管我倾向于忽略此约定，并在 `Models` 文件夹中定义它们，如第 8 章所示。 |
| `/Data/Migrations` | 这是存储 Entity Framework Core 迁移的位置，以便可以准备数据库来存储应用程序数据。我在第 8、9、10 和 11 章中，作为 SportsStore 项目的一部分使用了迁移。 |
| `/Models` | 这是放置视图模型和领域模型类的位置。这是一个约定。你可以在项目中的任何位置或单独的项目中定义模型类。 |
| `/Views` | 此目录包含视图和分部视图，通常按与其关联的控制器命名的文件夹分组。我将在第 21 章中详细介绍视图。 |
| `/Views/Shared` | 此目录包含不特定于单个控制器的布局和视图。我将在第 21 章中详细介绍视图。 |
| `/Views/_ViewImports.cshtml` | 此文件用于指定将包含在 Razor 视图文件中的命名空间，如第 5 章所述。它也用于设置标记助手，如第 23 章所述。 |
| `/Views/_ViewStart.cshtml` | 此文件用于为 Razor 视图引擎指定默认布局，如第 5 章所述。 |
| `/appsettings.json` | 此文件包含可为不同环境（如开发、测试和生产）定制的配置设置。此文件最常见的用途是定义数据库服务器连接字符串和日志记录/调试设置，我将在第 14 章中介绍。 |
| `/bower.json` | 此文件包含由 Bower 包管理器管理的包列表，如第 6 章所述。 |
| `/<project>.csproj` | 此文件包含项目的配置，包括应用程序所需的 NuGet 包，如第 6 和 14 章所述。此文件是隐藏的，只能通过右键单击解决方案资源管理器窗口中的项目项并选择 `Edit <project>.csproj` 菜单项来编辑。 |
| `/Program.cs` | 此类配置应用程序的托管平台，如第 14 章所述。 |
| `/Startup.cs` | 此类配置应用程序，如第 14 章所述。 |
| `/wwwroot` | 这是放置 CSS 文件和图像等静态内容的位置。这也是 Bower 包管理器安装 JavaScript 和 CSS 包的位置，如第 6 章所述。 |

## 理解 MVC 约定

### MVC 项目中的约定

MVC 项目中有两种约定。第一种只是关于如何组织项目结构的建议。例如，通常将项目依赖的第三方 JavaScript 和 CSS 包放在 `wwwroot/lib` 文件夹中。这是其他 MVC 开发者期望找到它们的位置，也是包管理器安装它们的位置。但你可以自由重命名 `lib` 文件夹，或完全删除它，将包放在其他地方。只要视图中的 `script` 和 `link` 元素指向你最终确定的位置，这并不会阻止 MVC 运行你的应用程序。

另一种约定源于“约定优于配置”原则，这也是 Ruby on Rails 如此受欢迎的主要卖点之一。例如，“约定优于配置”意味着你无需显式配置控制器与其视图之间的关联。你只需为文件遵循特定的命名约定，一切就能自动运行。在处理这类约定时，更改项目结构的灵活性较低。以下各节将解释用于替代配置的约定。

> **提示**
> 所有约定都可以通过用你自己的实现替换标准 MVC 组件来更改。我在本书中描述了实现此目的的不同方法，以帮助解释 MVC 应用程序的工作原理，但这些是你在大多数项目中会遇到的约定。

### 遵循控制器类的约定

控制器类的名称以 `Controller` 结尾，例如 `ProductController`、`AdminController` 和 `HomeController`。在项目其他地方引用控制器时（例如使用 HTML 辅助方法时），你指定名称的第一部分（例如 `Product`），MVC 会自动将 `Controller` 附加到该名称，并开始查找控制器类。

> **提示**
> 你可以通过创建模型约定来更改此行为，我将在第 31 章中介绍。

### 遵循视图的约定

视图放在名为 `/Views/Controllername` 的文件夹中。例如，与 `ProductController` 类关联的视图应放在 `/Views/Product` 文件夹中。

> **提示**
> 请注意，我从 `Views` 文件夹中省略了类名的 `Controller` 部分：是 `/Views/Product`，而不是 `/Views/ProductController`。起初这似乎有悖直觉，但很快就会成为习惯。

MVC 期望操作方法的默认视图应以该方法命名。例如，与名为 `List` 的操作方法关联的默认视图应命名为 `List.cshtml`。因此，对于 `ProductController` 类中的 `List` 操作方法，默认视图应位于 `/Views/Product/List.cshtml`。当你在操作方法中返回调用 `View` 方法的结果时，会使用默认视图，如下所示：

```

...

`return View()`;

...

```

你可以按名称指定不同的视图，如下所示：

```

...

`return View("MyOtherView")`;

...

```

请注意，我未包含文件扩展名或视图的路径。查找视图时，MVC 会先在以控制器命名的文件夹中查找，然后在 `/Views/Shared` 文件夹中查找。这意味着我可以将多个控制器共用的视图放在 `/Views/Shared` 文件夹中，MVC 会找到它们。

### 遵循布局的约定

布局的命名约定是在文件名前加上下划线（`_`）字符，布局文件放在 `/Views/Shared` 文件夹中。默认情况下，此布局通过 `/Views/_ViewStart.cshtml` 文件应用于所有视图。如果你不希望将默认布局应用于视图，可以在 `_ViewStart.cshtml` 中更改设置（或完全删除该文件），以在视图中指定其他布局，如下所示：

```

@{

Layout = "∼/_MyLayout.cshtml";

}

```

或者，你可以禁用给定视图的任何布局，如下所示：

```

@{

Layout = null;

}

```

## 总结

在本章中，我向你介绍了 MVC 架构模式，并将其与你之前可能见过或听说过的其他模式进行了比较。我讨论了领域模型的重要性，并介绍了依赖注入，它允许你解耦组件，以强制实现应用程序各部分之间的严格分离。在下一章中，我将介绍 MVC Web 应用程序开发中使用的关键 C# 语言特性。

# 4. 关键 C# 特性

在本章中，我将介绍 Web 应用程序开发中使用的 C# 特性，这些特性要么未被广泛理解，要么经常引起混淆。然而，这不是一本关于 C# 的书，因此我仅为每个特性提供一个简短示例，以便你能够理解本书其余部分的示例，并在自己的项目中利用这些特性。表 4-1 总结了本章内容。

**表 4-1. 章节总结**

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 避免访问 null 引用上的属性 | 使用 null 条件运算符 | 5–8 |
| 简化 C# 属性 | 使用自动实现的属性 | 9–11 |
| 简化字符串组合 | 使用字符串插值 | 12 |
| 一步创建对象并设置其属性 | 使用对象或集合初始化器 | 13–16 |
| 测试对象的类型或特征 | 使用模式匹配 | 17–18 |
| 向无法修改的类添加功能 | 使用扩展方法 | 19–26 |
| 简化委托和单语句方法的使用 | 使用 Lambda 表达式 | 27–34 |
| 使用隐式类型 | 使用 `var` 关键字 | 35 |
| 无需定义类型即可创建对象 | 使用匿名类型 | 36–37 |
| 简化异步方法的使用 | 使用 `async` 和 `await` 关键字 | 38–41 |
| 获取类方法或属性的名称，无需定义静态字符串 | 使用 `nameof` 表达式 | 42–43 |

### 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序 (.NET Core) 模板创建了一个名为 `LanguageFeatures` 的新 Visual Studio 项目，如图 4-1 所示。

![A338050_7_En_4_Fig1_HTML.jpg](img/A338050_7_En_4_Fig1_HTML.jpg)

**图 4-1.** 选择项目类型

当显示不同的项目配置时，我选择了“空”模板，如图 4-2 所示。我在对话框顶部的列表中选择了 .NET Core 和 ASP.NET Core 2.0，确保“身份验证”选项设置为“无身份验证”，并且“启用 Docker 支持”选项未选中，然后单击“确定”按钮创建项目。

![A338050_7_En_4_Fig2_HTML.jpg](img/A338050_7_En_4_Fig2_HTML.jpg)

**图 4-2.** 选择项目模板

## 启用 ASP.NET Core MVC

“空”项目模板创建的项目包含最少的 ASP.NET Core 配置，没有任何 MVC 支持。这意味着 Web 应用程序（模型-视图-控制器）模板添加的占位符内容不存在，但也意味着需要一些额外的步骤来启用 MVC，以便控制器和视图等功能能够工作。在本节中，我将进行必要的更改以在项目中启用 MVC 设置，但暂时不会深入介绍每个步骤的具体作用。

要启用 MVC 框架，请对 `Startup` 类进行清单 4-1 中所示的更改。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace LanguageFeatures {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            if (env.IsDevelopment()) {
                app.UseDeveloperExceptionPage();
            }
            //app.Run(async (context) => {
            //    await context.Response.WriteAsync("Hello World!");
            //});
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 4-1.** 在 `LanguageFeatures` 文件夹的 `Startup.cs` 文件中启用 MVC

我将在第 14 章中解释如何配置 ASP.NET Core MVC 应用程序，但清单 4-1 中添加的两个语句使用默认配置和约定提供了基本的 MVC 设置。

## 创建 MVC 应用程序组件

现在 MVC 已设置完毕，我可以添加 MVC 应用程序组件，这些组件将用于演示重要的 C# 语言特性。

### 创建模型

我首先创建一个简单的模型类，以便有一些数据可以处理。我添加了一个名为 `Models` 的文件夹，并在其中创建了一个名为 `Product.cs` 的类文件，用于定义清单 4-2 中所示的类。

```csharp
namespace LanguageFeatures.Models {
    public class Product {
        public string Name { get; set; }
        public decimal? Price { get; set; }

        public static Product[] GetProducts() {
            Product kayak = new Product {
                Name = "Kayak", Price = 275M
            };
            Product lifejacket = new Product {
                Name = "Lifejacket", Price = 48.95M
            };
            return new Product[] { kayak, lifejacket, null };
        }
    }
}
```

**清单 4-2.** `Models` 文件夹中 `Product.cs` 文件的内容

`Product` 类定义了 `Name` 和 `Price` 属性，并且有一个名为 `GetProducts` 的 `static` 方法，该方法返回一个 `Product` 数组。`GetProducts` 方法返回的数组中包含的一个元素被设置为 `null`，我将在本章后面用它来演示一些有用的语言特性。

### 创建控制器和视图

对于本章中的示例，我使用一个简单的控制器来演示不同的语言特性。我创建了一个 `Controllers` 文件夹，并在其中添加了一个名为 `HomeController.cs` 的类文件，其内容如清单 4-3 所示。使用默认的 MVC 配置时，`Home` 控制器是 MVC 默认发送 HTTP 请求的地方。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            return View(new string[] { "C#", "Language", "Features" });
        }
    }
}
```

**清单 4-3.**

# Controllers 文件夹中 HomeController.cs 文件的内容

`Index` 操作方法告诉 MVC 渲染默认视图，并传递一个字符串数组，该数组将包含在发送给客户端的 HTML 中。为了创建相应的视图，我添加了一个 `Views/Home` 文件夹（先创建 `Views` 文件夹，然后在其中添加 `Home` 文件夹），并添加了一个名为 `Index.cshtml` 的视图文件，其内容如清单 4-4 所示。

```html
@model IEnumerable

@{ Layout = null; }

Language Features

@foreach (string s in Model) {

@s

}
```

清单 4-4. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

如果通过从“调试”菜单中选择“开始调试”来运行示例应用程序，您将看到如图 4-3 所示的输出。

![A338050_7_En_4_Fig3_HTML.jpg](img/A338050_7_En_4_Fig3_HTML.jpg)

图 4-3. 运行示例应用程序

由于本章所有示例的输出都是文本，我将像这样显示浏览器显示的消息：

```
C#

Language

Features
```

## 使用 Null 条件运算符

`null` 条件运算符允许更优雅地检测 `null` 值。在 MVC 开发中，当您需要判断请求是否包含特定的标头或值，或者模型是否包含特定的数据项时，可能会进行大量的 null 检查。传统上，处理 null 需要进行显式检查，当需要同时检查对象及其属性时，这可能会变得繁琐且容易出错。`null` 条件运算符使这个过程更简单、更简洁，如清单 4-5 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using System.Collections.Generic;

using LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

List results = new List();

foreach (Product p in Product.GetProducts()) {

string name = p?.Name;

decimal? price = p?.Price;

results.Add(string.Format("Name: {0}, Price: {1}", name, price));

}

return View(results);

}

}

}
```

清单 4-5. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中检测 `null` 值

`Product` 类定义的静态 `GetProducts` 方法返回一个对象数组，我在控制器的 `Index` 操作方法中检查这些对象，以获取 `Name` 和 `Price` 值的列表。问题在于数组中的对象和属性的值都可能为 `null`，这意味着我不能在 `foreach` 循环中直接引用 `p.Name` 或 `p.Price`，否则会导致 `NullReferenceException`。为了避免这种情况，我使用了 `null` 条件运算符，如下所示：

```csharp
...

string name = p?.Name;

decimal? price = p?.Price;

...
```

`null` 条件运算符是一个问号（`?` 字符）。如果 `p` 为 `null`，那么 `name` 也将被设置为 `null`。如果 `p` 不为 `null`，那么 `name` 将被设置为 `Person.Name` 属性的值。`Price` 属性也经过同样的测试。请注意，使用 `null` 条件运算符时，您赋值的变量必须能够被赋值为 `null`，这就是为什么 `price` 变量被声明为可空 decimal 类型（`decimal?`）。

### 链式使用 Null 条件运算符

`null` 条件运算符可以链式使用，以遍历对象的层次结构，这正是它成为简化代码和实现安全导航的有效工具之处。在清单 4-6 中，我为 `Product` 类添加了一个嵌套引用的属性，创建了一个更复杂的对象层次结构。

```csharp
namespace LanguageFeatures.Models {

public class Product {

public string Name { get; set; }

public decimal? Price { get; set; }

public Product Related { get; set; }

public static Product[] GetProducts() {

Product kayak = new Product {

Name = "Kayak", Price = 275M

};

Product lifejacket = new Product {

Name = "Lifejacket", Price = 48.95M

};

kayak.Related = lifejacket;

return new Product[] { kayak, lifejacket, null };

}

}

}
```

清单 4-6. 在 `Models` 文件夹的 `Product.cs` 文件中添加属性

每个 `Product` 对象都有一个 `Related` 属性，该属性可以引用另一个 `Product` 对象。在 `GetProducts` 方法中，我为代表皮划艇的 `Product` 对象设置了 `Related` 属性。清单 4-7 展示了如何链式使用 `null` 条件运算符来遍历对象属性，而不会引发异常。

```csharp
using Microsoft.AspNetCore.Mvc;

using System.Collections.Generic;

using LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

List results = new List();

foreach (Product p in Product.GetProducts()) {

string name = p?.Name;

decimal? price = p?.Price;

string relatedName = p?.Related?.Name;

results.Add(string.Format("Name: {0}, Price: {1}, Related: {2}",

name, price, relatedName));

}

return View(results);

}

}

}
```

清单 4-7. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中检测嵌套的 `null` 值

`null` 条件运算符可以应用于属性链的每个部分，如下所示：

```csharp
...

string relatedName = p?.Related?.Name;

...
```

结果是，当 `p` 为 `null` 或 `p.Related` 为 `null` 时，`relatedName` 变量将为 `null`。否则，该变量将被赋值为 `p.Related.Name` 属性的值。如果运行该示例，你将在浏览器窗口中看到以下输出：

```
Name: Kayak, Price: 275, Related: Lifejacket

Name: Lifejacket, Price: 48.95, Related:

Name: , Price: , Related:
```

## 结合条件运算符和合并运算符

将 `null` 条件运算符（单个问号）与 `null` 合并运算符（两个问号）结合使用，可以设置一个回退值，以避免在应用程序中使用 `null` 值，这非常有用，如清单 4-8 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using System.Collections.Generic;

using LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

List results = new List();

foreach (Product p in Product.GetProducts()) {
```

```markdown
string name = p?.Name ?? "";

decimal? price = p?.Price ?? 0;

string relatedName = p?.Related?.Name ?? "";

results.Add(string.Format("Name: {0}, Price: {1}, Related: {2}",

name, price, relatedName));

}

return View(results);

}

}

}

```

*清单 4-8：在 `Controllers` 文件夹的 `HomeController.cs` 文件中结合使用 null 运算符*

null 条件运算符确保我在遍历对象属性时不会遇到 `NullReferenceException`，而 null 合并运算符则确保我不会在浏览器显示的结果中包含 `null` 值。如果运行该示例，你将在浏览器窗口中看到以下结果：

```
Name: Kayak, Price: 275, Related: Lifejacket

Name: Lifejacket, Price: 48.95, Related: 

Name: , Price: 0, Related: 
```

## 使用自动实现的属性

C# 支持自动实现的属性，我在上一节中为 `Person` 类定义属性时使用了它们，如下所示：

```csharp
namespace LanguageFeatures.Models {

public class Product {

public string Name { get; set; }

public decimal? Price { get; set; }

public Product Related { get; set; }

public static Product[] GetProducts() {

Product kayak = new Product {

Name = "Kayak", Price = 275M

};

Product lifejacket = new Product {

Name = "Lifejacket", Price = 48.95M

};

kayak.Related = lifejacket;

return new Product[] { kayak, lifejacket, null };

}

}

}
```

此功能允许我定义属性，而无需实现 `get` 和 `set` 主体。使用自动实现的属性功能意味着，像这样定义一个属性：

```csharp
...

public string Name { get; set; }

...
```

等同于以下代码：

```csharp
...

public string Name {

get { return name; }

set { name = value; }

}

...
```

这种类型的特性被称为语法糖，这意味着它让 C# 使用起来更愉快——在这种情况下，它消除了每个属性最终都会重复的冗余代码——而不会显著改变语言的行为方式。“糖”这个术语可能听起来带有贬义，但任何能让代码更易于编写和维护的增强都是有益的，尤其是在大型复杂项目中。

## 使用自动实现的属性初始化器

自 C# 3.0 起就支持自动实现的属性。最新版本的 C# 支持自动实现属性的初始化器，这允许在不使用构造函数的情况下设置初始值，如清单 4-9 所示。

```csharp
namespace LanguageFeatures.Models {

public class Product {

public string Name { get; set; }

public string Category { get; set; } = "Watersports";

public decimal? Price { get; set; }

public Product Related { get; set; }

public static Product[] GetProducts() {

Product kayak = new Product {

Name = "Kayak",

Category = "Water Craft",

Price = 275M

};

Product lifejacket = new Product {

Name = "Lifejacket", Price = 48.95M

};

kayak.Related = lifejacket;

return new Product[] { kayak, lifejacket, null };

}

}

}
```

*清单 4-9：在 `Models` 文件夹的 `Product.cs` 文件中使用自动实现的属性初始化器*

为自动实现的属性赋值并不会阻止稍后使用 setter 更改该属性，它只是简化了简单类型的代码，这些类型最终会有一个包含一系列属性赋值以提供默认值的构造函数。在示例中，初始化器将 `"Watersports"` 值赋给了 `Category` 属性。初始值可以被更改，我在创建 `kayak` 对象并指定 `"Water Craft"` 值时就是这样做的。

## 创建只读的自动实现属性

你可以通过使用初始化器并从具有初始化器的自动实现属性中省略 `set` 关键字来创建只读属性，如清单 4-10 所示。

```csharp
namespace LanguageFeatures.Models {

public class Product {

public string Name { get; set; }

public string Category { get; set; } = "Watersports";

public decimal? Price { get; set; }

public Product Related { get; set; }

public bool InStock { get; } = true;

public static Product[] GetProducts() {

Product kayak = new Product {

Name = "Kayak",

Category = "Water Craft",

Price = 275M

};

Product lifejacket = new Product {

Name = "Lifejacket", Price = 48.95M

};

kayak.Related = lifejacket;

return new Product[] { kayak, lifejacket, null };

}

}

}
```

*清单 4-10：在 `Models` 文件夹的 `Product.cs` 文件中创建只读属性*

`InStock` 属性被初始化为 `true` 并且无法更改；但是，可以在类型的构造函数中为其赋值，如清单 4-11 所示。

```csharp
namespace LanguageFeatures.Models {

public class Product {

public Product(bool stock = true) {

InStock = stock;

}

public string Name { get; set; }

public string Category { get; set; } = "Watersports";

public decimal? Price { get; set; }

public Product Related { get; set; }

public bool InStock { get; }

public static Product[] GetProducts() {

Product kayak = new Product {

Name = "Kayak",

Category = "Water Craft",

Price = 275M

};

Product lifejacket = new Product(false) {

Name = "Lifejacket",

Price = 48.95M

};

kayak.Related = lifejacket;

return new Product[] { kayak, lifejacket, null };

}

}

}
```

*清单 4-11：在 `Models` 文件夹的 `Product.cs` 文件中为只读属性赋值*

构造函数允许将只读属性的值作为参数指定，如果未提供值，则默认为 `true`。一旦由构造函数设置，该属性值便无法更改。

## 使用字符串插值

`string.Format` 方法是传统的 C# 工具，用于组合包含数据值的字符串。以下是 `Home` 控制器中此技术的一个示例：

```csharp
...

results.Add(string.Format("Name: {0}, Price: {1}, Related: {2}",
```

# C# 语言特性

## 字符串内插

C# 还支持一种不同的方法，称为字符串内插，它避免了确保字符串模板中的 `{0}` 引用与指定为参数的变量相匹配的需要。相反，字符串内插直接使用变量名，如清单 4-12 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            List<string> results = new List<string>();
            foreach (Product p in Product.GetProducts()) {
                string name = p?.Name ?? "";
                decimal? price = p?.Price ?? 0;
                string relatedName = p?.Related?.Name ?? "";
                results.Add($"Name: {name}, Price: {price}, Related: {relatedName}");
            }
            return View(results);
        }
    }
}
```

清单 4-12. 在 Controllers 文件夹的 `HomeController.cs` 文件中使用字符串内插

内插字符串以 `$` 字符为前缀，并包含占位符，这些占位符是对包含在 `{` 和 `}` 字符内的值的引用。当字符串被求值时，占位符会被指定的变量或常量的当前值填充。

Visual Studio 为创建内插字符串提供 IntelliSense 支持，并在键入 `{` 字符时提供可用成员的列表；这有助于最大限度地减少拼写错误，并且结果是一种更易于理解的字符串格式。

**提示**

字符串内插支持 `string.Format` 方法可用的所有格式说明符。格式说明符作为占位符的一部分包含在内，因此 `$"Price: {price:C2}"` 会将 `price` 值格式化为带有两位小数的货币值。

## 使用对象和集合初始化器

当我在 `Product` 类的静态 `GetProducts` 方法中创建对象时，我使用对象初始化器，它允许我一步创建对象并指定其属性值，如下所示：

```csharp
Product kayak = new Product {
    Name = "Kayak",
    Category = "Water Craft",
    Price = 275M
};
```

这是另一种语法糖特性，使 C# 更易于使用。如果没有这个特性，我将不得不调用 `Product` 构造函数，然后使用新创建的对象来设置每个属性，如下所示：

```csharp
Product kayak = new Product();
kayak.Name = "Kayak";
kayak.Category = "Water Craft";
kayak.Price = 275M;
```

一个相关的特性是集合初始化器，它允许一步创建集合并指定其内容。例如，如果没有初始化器，创建一个字符串数组需要分别指定数组的大小和数组元素，如清单 4-13 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            string[] names = new string[3];
            names[0] = "Bob";
            names[1] = "Joe";
            names[2] = "Alice";
            return View("Index", names);
        }
    }
}
```

清单 4-13. 在 Controllers 文件夹的 `HomeController.cs` 文件中初始化一个对象

使用集合初始化器允许将数组的内容指定为构造的一部分，这隐式地向编译器提供了数组的大小，如清单 4-14 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            return View("Index", new string[] { "Bob", "Joe", "Alice" });
        }
    }
}
```

清单 4-14. 在 Controllers 文件夹的 `HomeController.cs` 文件中使用集合初始化器

数组元素在 `{` 和 `}` 字符之间指定，这使得集合的定义更加简洁，并使得可以在方法调用中内联定义集合。清单 4-14 中的代码与清单 4-13 中的代码具有相同的效果，如果你运行示例应用程序，你将在浏览器窗口中看到以下输出：

```
Bob
Joe
Alice
```

## 使用索引初始化器

C# 的最新版本整理了使用索引的集合（例如字典）的初始化方式。清单 4-15 展示了使用传统的 C# 方法初始化字典的 `Index` 操作的重写版本。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Dictionary<string, Product> products = new Dictionary<string, Product> {
                { "Kayak", new Product { Name = "Kayak", Price = 275M } },
                { "Lifejacket",  new Product{ Name = "Lifejacket", Price = 48.95M } }
            };
            return View("Index", products.Keys);
        }
    }
}
```

清单 4-15. 在 Controllers 文件夹的 `HomeController.cs` 文件中初始化一个字典

初始化这种类型集合的语法过于依赖 `{` 和 `}` 字符，尤其是当使用对象初始化器创建集合值时。C# 的最新版本支持一种更自然的方法来初始化索引集合，该方法与集合初始化后检索或修改值的方式一致，如清单 4-16 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Dictionary<string, Product> products = new Dictionary<string, Product> {
                ["Kayak"] = new Product { Name = "Kayak", Price = 275M },
                ["Lifejacket"] = new Product { Name = "Lifejacket", Price = 48.95M }
            };
            return View("Index", products.Keys);
        }
    }
}
```

清单 4-16. 在 Controllers 文件夹的 `HomeController.cs` 文件中使用集合初始化器语法

效果是一样的——创建一个键为 `Kayak` 和 `Lifejacket`、值为 `Product` 对象的字典——但元素是使用用于其他集合操作的索引表示法创建的。如果你运行该应用程序，你将在浏览器中看到以下结果：

```
Kayak
Lifejacket
```

### 模式匹配

C# 最近最有用的新增功能之一是对模式匹配的支持，它可以用来测试对象是否属于特定类型或具有特定特征。这是另一种形式的语法糖，它可以极大地简化复杂的条件语句块。`is` 关键字用于执行类型测试，如清单 4-17 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
```

## Switch 语句中的模式匹配

模式匹配也可以用在 `switch` 语句中，它支持 `when` 关键字来限制 `case` 语句匹配值的条件，如清单 4-18 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            object[] data = new object[] { 275M, 29.95M,
                "apple", "orange", 100, 10 };
            decimal total = 0;
            for (int i = 0; i < data.Length; i++) {
                switch (data[i]) {
                    case decimal decimalValue:
                        total += decimalValue;
                        break;
                    case int intValue when intValue > 50:
                        total += intValue;
                        break;
                }
            }
            return View("Index", new string[] { $"Total: {total:C2}" });
        }
    }
}
```

清单 4-18. Controllers 文件夹中 `HomeController.cs` 文件里的模式匹配

要匹配特定类型的任何值，请在 `case` 语句中使用类型和变量名，如下所示：

```csharp
case decimal decimalValue:
```

此 `case` 语句匹配任何 `decimal` 值，并将其赋给一个名为 `decimalValue` 的新变量。为了更具选择性，可以包含 `when` 关键字，如下所示：

```csharp
case int intValue when intValue > 50:
```

此 `case` 语句匹配 `int` 值，并将其赋给一个名为 `intValue` 的变量，但仅当该值大于 50 时。如果运行应用程序，你将在浏览器窗口中看到以下输出：

```
Total: $404.95
```

## 使用扩展方法

扩展方法是一种便捷的方式，可以为那些你不拥有且无法直接修改的类添加方法。清单 4-19 展示了 `ShoppingCart` 类的定义，我将其添加到 `Models` 文件夹中一个名为 `ShoppingCart.cs` 的文件里，该类表示一个 `Product` 对象的集合。

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {
    public class ShoppingCart {
        public IEnumerable<Product> Products { get; set; }
    }
}
```

清单 4-19. Models 文件夹中 `ShoppingCart.cs` 文件的内容

这是一个简单的类，充当 `Product` 对象序列的包装器（对于这个示例，我只需要一个基础类）。假设我需要能够计算 `ShoppingCart` 类中 `Product` 对象的总价值，但我无法修改该类本身，可能是因为它来自第三方，而我没有源代码。我可以使用扩展方法来添加所需的功能。清单 4-20 展示了 `MyExtensionMethods` 类，我将其添加到 `Models` 文件夹中名为 `MyExtensionMethods.cs` 的文件里。

```csharp
namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
        public static decimal TotalPrices(this ShoppingCart cartParam) {
            decimal total = 0;
            foreach (Product prod in cartParam.Products) {
                total += prod?.Price ?? 0;
            }
            return total;
        }
    }
}
```

清单 4-20. Models 文件夹中 `MyExtensionMethods.cs` 文件的内容

第一个参数前面的 `this` 关键字将 `TotalPrices` 标记为扩展方法。第一个参数告诉 .NET 该扩展方法可以应用于哪个类——在本例中是 `ShoppingCart`。我可以使用 `cartParam` 参数来引用应用了该扩展方法的 `ShoppingCart` 类实例。我的方法枚举 `ShoppingCart` 中的 `Product` 对象，并返回 `Product.Price` 属性值的总和。清单 4-21 展示了如何在 `Home` 控制器的操作方法中应用该扩展方法。

> **注意**
> 扩展方法不能让你突破类为方法、字段和属性定义的访问规则。你可以通过扩展方法扩展类的功能，但只能使用你本来就有访问权限的类成员。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            ShoppingCart cart = new ShoppingCart { Products = Product.GetProducts() };
            decimal cartTotal = cart.TotalPrices();
            return View("Index", new string[] { $"Total: {cartTotal:C2}" });
        }
    }
}
```

清单 4-21. Controllers 文件夹中 `HomeController.cs` 文件里应用扩展方法

关键语句是这一行：

```csharp
decimal cartTotal = cart.TotalPrices();
```

我在 `ShoppingCart` 对象上调用 `TotalPrices` 方法，就好像它是 `ShoppingCart` 类的一部分一样，尽管它是由完全不同的类定义的扩展方法。如果扩展类在当前类的范围内，.NET 就会找到它们，这意味着它们属于同一个命名空间，或者位于某个 `using` 语句引用的命名空间中。如果运行应用程序，你将在浏览器窗口中看到以下输出：

```
Total: $323.95
```

### 将扩展方法应用于接口

我还可以创建应用于接口的扩展方法，这允许我在所有实现该接口的类上调用该扩展方法。清单 4-22 展示了更新后的 `ShoppingCart` 类，它实现了 `IEnumerable<Product>` 接口。

```csharp
using System.Collections;
using System.Collections.Generic;

namespace LanguageFeatures.Models {
    public class ShoppingCart : IEnumerable<Product> {
        public IEnumerable<Product> Products { get; set; }

        public IEnumerator<Product> GetEnumerator() {
            return Products.GetEnumerator();
        }

        IEnumerator IEnumerable.GetEnumerator() {
            return GetEnumerator();
        }
    }
}
```

清单 4-22. Models 文件夹中 `ShoppingCart.cs` 文件里实现接口

我现在可以更新扩展方法，使其处理 `IEnumerable<Product>`，如清单 4-23 所示。

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
        public static decimal TotalPrices(this IEnumerable<Product> products) {
            decimal total = 0;
            foreach (Product prod in products) {
                total += prod?.Price ?? 0;
            }
            return total;
        }
    }
}
```

清单 4-23. Models 文件夹中 `MyExtensionMethods.cs` 文件里更新扩展方法

第一个参数类型已更改为 `IEnumerable<Product>`，这意味着方法体中的 `foreach` 循环直接对 `Product` 对象进行操作。改为使用接口意味着我可以计算任何 `IEnumerable<Product>` 所枚举的 `Product` 对象的总价值，这包括 `ShoppingCart` 的实例，也包括 `Product` 对象的数组，如清单 4-24 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            ShoppingCart cart
                = new ShoppingCart { Products = Product.GetProducts() };

            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M}
            };

            decimal cartTotal = cart.TotalPrices();
            decimal arrayTotal = productArray.TotalPrices();

            return View("Index", new string[] {
                $"Cart Total: {cartTotal:C2}",
                $"Array Total: {arrayTotal:C2}"
            });
        }
    }
}
```

清单 4-24. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用扩展方法

如果启动项目，你将看到以下结果，这表明无论 `Product` 对象如何收集，我从扩展方法中获得的结果都是相同的：

```
Cart Total: $323.95
Array Total: $323.95
```

### 创建筛选扩展方法

关于扩展方法，我想向你展示的最后一点是，它们可用于筛选对象集合。一个操作于 `IEnumerable<T>` 并返回 `IEnumerable<T>` 的扩展方法可以使用 `yield` 关键字将选择条件应用于源数据中的项，从而生成一个缩减的结果集。清单 4-25 演示了这样一个方法，我已将其添加到 `MyExtensionMethods` 类中。

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
        public static decimal TotalPrices(this IEnumerable<Product> products) {
            decimal total = 0;
            foreach (Product prod in products) {
                total += prod?.Price ?? 0;
            }
            return total;
        }

        public static IEnumerable<Product> FilterByPrice(
            this IEnumerable<Product> productEnum, decimal minimumPrice) {
            foreach (Product prod in productEnum) {
                if ((prod?.Price ?? 0) >= minimumPrice) {
                    yield return prod;
                }
            }
        }
    }
}
```

清单 4-25. 在 `Controllers` 文件夹的 `MyExtensionMethods.cs` 文件中的筛选扩展方法

这个名为 `FilterByPrice` 的扩展方法接受一个额外的参数，允许我筛选产品，以便返回 `Price` 属性匹配或超过该参数的 `Product` 对象。清单 4-26 展示了此方法的使用。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M},
                new Product {Name = "Soccer ball", Price = 19.50M},
                new Product {Name = "Corner flag", Price = 34.95M}
            };

            decimal arrayTotal = productArray.FilterByPrice(20).TotalPrices();

            return View("Index", new string[] { $"Array Total: {arrayTotal:C2}" });
        }
    }
}
```

清单 4-26. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用筛选扩展方法

当我在 `Product` 对象数组上调用 `FilterByPrice` 方法时，只有那些价格超过 20 美元的对象才会被 `TotalPrices` 方法接收并用于计算总额。如果你运行该应用程序，将在浏览器窗口中看到以下输出：

```
Total: $358.90
```

### 使用 Lambda 表达式

Lambda 表达式是一个容易引起很多混淆的特性，这不仅仅是因为它们所简化的特性本身也很令人困惑。为了理解所要解决的问题，请考虑我在上一节中定义的 `FilterByPrice` 扩展方法。这个方法的编写方式使其能够按价格筛选 `Product` 对象，这意味着如果我想按名称筛选，就必须创建第二个方法，如清单 4-27 所示。

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
```

# 扩展方法与筛选

```csharp
public static decimal TotalPrices(this IEnumerable<Product> products) {
    decimal total = 0;
    foreach (Product prod in products) {
        total += prod?.Price ?? 0;
    }
    return total;
}

public static IEnumerable<Product> FilterByPrice(
    this IEnumerable<Product> productEnum, decimal minimumPrice) {
    foreach (Product prod in productEnum) {
        if ((prod?.Price ?? 0) >= minimumPrice) {
            yield return prod;
        }
    }
}

public static IEnumerable<Product> FilterByName(
    this IEnumerable<Product> productEnum, char firstLetter) {
    foreach (Product prod in productEnum) {
        if (prod?.Name?[0] == firstLetter) {
            yield return prod;
        }
    }
}
}
}
```

**清单 4-27.** 在 `Models` 文件夹的 `MyExtensionMethods.cs` 文件中添加筛选方法

清单 4-28 展示了在控制器中应用这两个筛选方法来创建两个不同的总额。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M},
                new Product {Name = "Soccer ball", Price = 19.50M},
                new Product {Name = "Corner flag", Price = 34.95M}
            };
            decimal priceFilterTotal = productArray.FilterByPrice(20).TotalPrices();
            decimal nameFilterTotal = productArray.FilterByName('S').TotalPrices();
            return View("Index", new string[] {
                $"Price Total: {priceFilterTotal:C2}",
                $"Name Total: {nameFilterTotal:C2}" });
        }
    }
}
```

**清单 4-28.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用两个筛选方法

第一个筛选器选择所有价格在 20 美元或以上的产品，第二个筛选器选择名称以字母 S 开头的产品。如果你运行示例应用程序，将在浏览器窗口中看到以下输出：

```
Price Total: $358.90
Name Total: $19.50
```

## 定义函数

我可以无限重复此过程，为我感兴趣的每个属性和每个属性组合创建筛选方法。一种更优雅的方法是将处理枚举的代码与选择条件分离开来。C# 通过允许将函数作为对象传递，使这变得很容易。清单 4-29 展示了一个单一的扩展方法，它筛选 `Product` 对象的枚举，但将哪些对象包含在结果中的决定委托给一个单独的函数。

```csharp
using System.Collections.Generic;
using System;

namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
        public static decimal TotalPrices(this IEnumerable<Product> products) {
            decimal total = 0;
            foreach (Product prod in products) {
                total += prod?.Price ?? 0;
            }
            return total;
        }

        public static IEnumerable<Product> Filter(
            this IEnumerable<Product> productEnum,
            Func<Product, bool> selector) {
            foreach (Product prod in productEnum) {
                if (selector(prod)) {
                    yield return prod;
                }
            }
        }
    }
}
```

**清单 4-29.** 在 `Models` 文件夹的 `MyExtensionMethods.cs` 文件中创建通用筛选方法

`Filter` 方法的第二个参数是一个函数，它接受一个 `Product` 对象并返回一个 `bool` 值。`Filter` 方法为每个 `Product` 对象调用该函数，如果函数返回 `true`，则将其包含在结果中。要使用 `Filter` 方法，我可以指定一个方法或创建一个独立的函数，如清单 4-30 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        bool FilterByPrice(Product p) {
            return (p?.Price ?? 0) >= 20;
        }

        public ViewResult Index() {
            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M},
                new Product {Name = "Soccer ball", Price = 19.50M},
                new Product {Name = "Corner flag", Price = 34.95M}
            };
            Func<Product, bool> nameFilter = delegate (Product prod) {
                return prod?.Name?[0] == 'S';
            };
            decimal priceFilterTotal = productArray
                .Filter(FilterByPrice)
                .TotalPrices();
            decimal nameFilterTotal = productArray
                .Filter(nameFilter)
                .TotalPrices();
            return View("Index", new string[] {
                $"Price Total: {priceFilterTotal:C2}",
                $"Name Total: {nameFilterTotal:C2}" });
        }
    }
}
```

**清单 4-30.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用函数来筛选对象

这两种方法都不理想。定义像 `FilterByPrice` 这样的方法会使类定义变得臃肿。创建 `Func<Product, bool>` 对象可以避免这个问题，但使用的语法笨拙，难以阅读和维护。正是这个问题促使了 lambda 表达式的出现，它允许以更优雅、更具表现力的方式定义函数，如清单 4-31 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
```

# Lambda 表达式

```csharp
new Product {Name = "Lifejacket", Price = 48.95M},
new Product {Name = "Soccer ball", Price = 19.50M},
new Product {Name = "Corner flag", Price = 34.95M}
};

decimal priceFilterTotal = productArray
    .Filter(p => (p?.Price ?? 0) >= 20)
    .TotalPrices();

decimal nameFilterTotal = productArray
    .Filter(p => p?.Name?[0] == 'S')
    .TotalPrices();

return View("Index", new string[] {
    $"Price Total: {priceFilterTotal:C2}",
    $"Name Total: {nameFilterTotal:C2}" });
}
}
}
```

**清单 4-31.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用 Lambda 表达式

Lambda 表达式以粗体显示。参数无需指定类型，类型会被自动推断。`=>` 字符读作“goes to”，它将参数与 lambda 表达式的结果连接起来。在我的示例中，一个名为 `p` 的 `Product` 参数指向一个 `bool` 结果，如果第一个表达式中的 `Price` 属性大于或等于 20，或者第二个表达式中的 `Name` 属性以 S 开头，则该结果为 `true`。这段代码与单独的方法和函数委托的工作方式相同，但更简洁，并且对大多数人来说更容易阅读。

## Lambda 表达式的其他形式

我不需要在 lambda 表达式中表达委托的逻辑。我可以轻松地调用一个方法，如下所示：

```
prod => EvaluateProduct(prod)
```

如果我需要一个具有多个参数的委托的 lambda 表达式，我必须将参数括在括号中，如下所示：

```
(prod, count) => prod.Price > 20 && count > 0
```

最后，如果我的 lambda 表达式需要包含多条语句的逻辑，我可以使用花括号（`{}`）并以 `return` 语句结束，如下所示：

```
(prod, count) => {
    // ...多条代码语句...
    return result;
}
```

你不必在代码中使用 lambda 表达式，但它们是一种简洁、清晰且易读地表达复杂函数的好方法。我非常喜欢它们，你会在本书中看到它们被大量使用。

## 使用 Lambda 表达式方法及属性

Lambda 表达式可用于实现构造函数、方法和属性。在 MVC 开发中，尤其是在编写控制器时，你经常会遇到包含单个语句的方法，这些语句用于选择要显示的数据和要渲染的视图。在清单 4-32 中，我重写了 `Index` 操作方法，使其遵循这种常见模式。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            return View(Product.GetProducts().Select(p => p?.Name));
        }
    }
}
```

**清单 4-32.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中创建常见操作模式

该操作方法从静态方法 `Product.GetProducts` 获取一个 `Product` 对象集合，并使用 LINQ 投影 `Name` 属性的值，然后将这些值用作默认视图的视图模型。如果你运行该应用程序，你将在浏览器窗口中看到以下输出：

```
Kayak
Lifejacket
```

浏览器窗口中还会有一个空的列表项，因为 `GetProducts` 方法的结果中包含一个 `null` 引用，但这对于本章节来说无关紧要。

当构造函数或方法体由单个语句组成时，它可以被重写为 lambda 表达式，如清单 4-33 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() =>
            View(Product.GetProducts().Select(p => p?.Name));
    }
}
```

**清单 4-33.** 在 `HomeController.cs` 文件中以 Lambda 表达式表示的操作方法

用于方法的 Lambda 表达式省略了 `return` 关键字，并使用 `=>`（goes to）将方法签名（包括其参数）与其实现关联起来。清单 4-33 中所示的 `Index` 方法与清单 4-32 中所示的方法工作方式相同，但表达更简洁。同样的基本方法也可用于定义属性。清单 4-34 展示了向 `Product` 类添加一个使用 lambda 表达式的属性。

```csharp
namespace LanguageFeatures.Models {
    public class Product {
        public Product(bool stock = true) {
            InStock = stock;
        }
        public string Name { get; set; }
        public string Category { get; set; } = "Watersports";
        public decimal? Price { get; set; }
        public Product Related { get; set; }
        public bool InStock { get; }
        public bool NameBeginsWithS => Name?[0] == 'S';
        public static Product[] GetProducts() {
            Product kayak = new Product {
                Name = "Kayak",
                Category = "Water Craft",
                Price = 275M
            };
            Product lifejacket = new Product(false) {
                Name = "Lifejacket",
                Price = 48.95M
            };
            kayak.Related = lifejacket;
            return new Product[] { kayak, lifejacket, null };
        }
    }
}
```

**清单 4-34.** 在 `Models` 文件夹的 `Product.cs` 文件中将属性表示为 Lambda 表达式

# 使用类型推断和匿名类型

`var` 关键字允许你在不显式指定变量类型的情况下定义局部变量，如清单 4-35 所示。这被称为类型推断或隐式类型。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var names = new [] { "Kayak", "Lifejacket", "Soccer ball" };
            return View(names);
        }
    }
}
```

**清单 4-35.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用类型推断

## 使用匿名类型

通过结合对象初始化器和类型推断，我可以创建简单的视图模型对象，这些对象在控制器和视图之间传输数据时非常有用，而无需定义类或结构体，如清单 4-36 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
```

## 清单 4-36. 在 Controllers 文件夹中的 HomeController.cs 文件中创建匿名类型

```csharp
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var products = new [] {
                new { Name = "Kayak", Price = 275M },
                new { Name = "Lifejacket", Price = 48.95M },
                new { Name = "Soccer ball", Price = 19.50M },
                new { Name = "Corner flag", Price = 34.95M }
            };
            return View(products.Select(p => p.Name));
        }
    }
}
```

`products` 数组中的每个对象都是匿名类型对象。这并不意味着它像 JavaScript 变量那样是动态的。它只是意味着类型定义将由编译器自动创建。强类型仍然被强制执行。例如，你只能获取和设置在初始化器中定义的属性。如果你运行这个示例，你将在浏览器窗口中看到以下输出：

```
Kayak
Lifejacket
Soccer ball
Corner flag
```

C# 编译器根据初始化器中参数的名称和类型生成类。两个具有相同属性名称和类型的匿名类型对象将被分配给同一个自动生成的类。这意味着 `products` 数组中的所有对象都将具有相同的类型，因为它们定义了相同的属性。

### 提示

我必须使用 `var` 关键字来定义匿名类型对象的数组，因为类型直到代码编译时才会创建，所以我无法知道要使用的类型名称。匿名类型对象数组中的元素必须全部定义相同的属性；否则，编译器无法确定数组类型应该是什么。

为了演示这一点，我更改了清单 4-37 中示例的输出，使其显示类型名称而不是 `Name` 属性的值。

## 清单 4-37. 在 Controllers 文件夹中的 HomeController.cs 文件中显示类型名称

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var products = new [] {
                new { Name = "Kayak", Price = 275M },
                new { Name = "Lifejacket", Price = 48.95M },
                new { Name = "Soccer ball", Price = 19.50M },
                new { Name = "Corner flag", Price = 34.95M }
            };
            return View(products.Select(p => p.GetType().Name));
        }
    }
}
```

数组中的所有对象都被分配了相同的类型，如果你运行示例就能看到。类型名称对用户不友好，但也不打算直接使用，并且你可能会看到与以下输出中不同的名称：

```
f__AnonymousType0`2
f__AnonymousType0`2
f__AnonymousType0`2
f__AnonymousType0`2
```

## 使用异步方法

异步方法在后台执行工作，并在完成时通知你，允许你的代码在后台工作执行期间处理其他事务。异步方法是消除代码瓶颈的重要工具，并允许应用程序利用多个处理器和处理器核心并行执行工作。

在 MVC 中，异步方法可以通过允许服务器在请求调度和执行方式上拥有更多灵活性，来提高应用程序的整体性能。两个 C# 关键字——`async` 和 `await`——用于异步执行工作。

为了准备本节内容，我需要向示例项目添加一个新的 .NET 程序集，以便能够发出异步 HTTP 请求。在解决方案资源管理器中右键单击 `LanguageFeatures` 项目项，从弹出菜单中选择编辑 `LanguageFeatures.csproj`，并添加清单 4-38 中所示的元素。

## 清单 4-38. 在 LanguageFeatures 文件夹中的 LanguageFeatures.csproj 文件中添加包

```xml
<PackageReference Include="System.Net.Http" Version="2.0.0" TargetFramework="netcoreapp2.0" />
```

当你保存文件时，Visual Studio 将下载 `System.Net.Http` 程序集并将其添加到项目中。我将在第 6 章中更详细地描述这个过程。

### 直接使用任务

C# 和 .NET 对异步方法有出色的支持，但代码往往冗长，不习惯并行编程的开发人员常常被不寻常的语法所困扰。例如，清单 4-39 展示了一个名为 `GetPageLength` 的异步方法，我在一个名为 `MyAsyncMethods` 的类中定义了它，并将其添加到 `Models` 文件夹中一个名为 `MyAsyncMethods.cs` 的类文件中。

## 清单 4-39. Models 文件夹中 MyAsyncMethods.cs 文件的内容

```csharp
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures.Models {
    public class MyAsyncMethods {
        public static Task GetPageLength() {
            HttpClient client = new HttpClient();
            var httpTask = client.GetAsync("http://apress.com");
            return httpTask.ContinueWith((Task antecedent) => {
                return antecedent.Result.Content.Headers.ContentLength;
            });
        }
    }
}
```

这个方法使用 `System.Net.Http.HttpClient` 对象请求 Apress 主页的内容，并返回其长度。.NET 将要在后台完成的工作表示为 `Task`。`Task` 对象根据后台工作产生的结果进行强类型化。因此，当我调用 `HttpClient.GetAsync` 方法时，我得到的是一个 `Task<HttpResponseMessage>`。这告诉我请求将在后台执行，并且请求的结果将是一个 `HttpResponseMessage` 对象。

### 提示

当我使用像“后台”这样的词时，我跳过了很多细节，只强调对 MVC 世界重要的关键点。.NET 对异步方法和并行编程的支持非常出色，如果你想创建能够利用多核和多处理器硬件的高性能应用程序，我鼓励你进一步学习。在本书中，随着我介绍不同的功能，你将看到 MVC 如何使创建异步 Web 应用程序变得容易。

大多数程序员感到困惑的部分是延续，这是一种机制，通过它你可以指定后台任务完成时你想要发生的事情。在示例中，我使用了 `ContinueWith` 方法来处理从 `HttpClient.GetAsync` 方法获得的 `HttpResponseMessage` 对象，我使用一个 lambda 表达式来实现，该表达式返回一个属性的值，该属性包含我从 Apress Web 服务器获取的内容的长度。以下是延续代码：

```csharp
...
return httpTask.ContinueWith((Task antecedent) => {
    return antecedent.Result.Content.Headers.ContentLength;
});
...
```

注意我使用了两次 `return` 关键字。这是导致混淆的部分。第一次使用 `return` 关键字指定我正在返回一个 `Task<HttpResponseMessage>` 对象，当任务完成时，它将返回 `ContentLength` 头的长度。`ContentLength` 头返回一个 `long?` 结果（一个可为空的 long 值），这意味着我的 `GetPageLength` 方法的结果是 `Task<long?>`，如下所示：

```csharp
...
public static Task GetPageLength() {
    ...
}
```

如果这段代码让你感到困惑，不必担心——有这种困惑的不止你一人。正是因为这个原因，微软在 C# 中增加了关键字来简化异步方法。

### 应用 `async` 和 `await` 关键字

微软为 C# 引入了两个关键字，专门用于简化像 `HttpClient.GetAsync` 这样的异步方法的使用。这两个关键字是 `async` 和 `await`，你可以看到我如何在清单 4-40 中使用它们来简化我的示例方法。

```csharp
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures.Models {
    public class MyAsyncMethods {
        public async static Task GetPageLength() {
            HttpClient client = new HttpClient();
            var httpMessage = await client.GetAsync("http://apress.com");
            return httpMessage.Content.Headers.ContentLength;
        }
    }
}
```
清单 4-40. 在 Models 文件夹的 `MyAsyncMethods.cs` 文件中使用 `async` 和 `await` 关键字

我在调用异步方法时使用了 `await` 关键字。这告诉 C# 编译器，我希望等待 `GetAsync` 方法返回的 `Task` 的结果，然后继续执行同一方法中的其他语句。

应用 `await` 关键字意味着我可以将 `GetAsync` 方法的结果视为普通方法的结果，并将其返回的 `HttpResponseMessage` 对象直接赋值给一个变量。更棒的是，我还可以像平常一样使用 `return` 关键字从另一个方法产生结果——在本例中，就是 `ContentLength` 属性的值。这是一种更自然的技术，意味着我不必担心 `ContinueWith` 方法和多次使用 `return` 关键字。

当你使用 `await` 关键字时，还必须像我在示例中那样在方法签名中添加 `async` 关键字。方法的返回类型不会改变——我的示例 `GetPageLength` 方法仍然返回 `Task<long?>`。这是因为 `await` 和 `async` 是通过一些巧妙的编译器技巧实现的，这意味着它们允许更自然的语法，但不会改变它们所应用的方法内部的实际行为。调用我的 `GetPageLength` 方法的人仍然需要处理 `Task<long?>` 结果，因为后台仍然有一个生成 `nullable` long 类型的操作——当然，那个程序员也可以选择使用 `await` 和 `async` 关键字。

这种模式延续到了 MVC 控制器中，使得编写异步操作方法变得容易，如清单 4-41 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public async Task Index() {
            long? length = await MyAsyncMethods.GetPageLength();
            return View(new string[] { $"Length: {length}" });
        }
    }
}
```
清单 4-41. 在 Controllers 文件夹的 `HomeController.cs` 文件中的异步操作方法

我将 `Index` 操作方法的返回类型改为 `Task<ViewResult>`，这告诉 MVC 该操作方法将返回一个 `Task`，当它完成时会生成一个 `ViewResult` 对象，该对象将提供应渲染的视图及其所需数据的详细信息。我在方法定义中添加了 `async` 关键字，这允许我在调用 `MyAsyncMethods.GetPathLength` 方法时使用 `await` 关键字。MVC 和 .NET 负责处理延续操作，结果是易于编写、易于阅读且易于维护的异步代码。如果你运行应用程序，你将看到类似于以下的输出（尽管长度可能不同，因为 Apress 网站的内容经常变化）：

```
Length: 54576
```

### 获取名称

在 Web 应用程序开发中，有许多任务需要引用参数、变量、方法或类的名称。常见的例子包括在抛出异常或处理用户输入时创建验证错误。传统的方法是使用硬编码名称的字符串值，如清单 4-42 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var products = new [] {
                new { Name = "Kayak", Price = 275M },
                new { Name = "Lifejacket", Price = 48.95M },
                new { Name = "Soccer ball", Price = 19.50M },
                new { Name = "Corner flag", Price = 34.95M }
            };
            return View(products.Select(p => $"Name: {p.Name}, Price: {p.Price}"));
        }
    }
}
```
清单 4-42. 在 Controllers 文件夹的 `HomeController.cs` 文件中硬编码名称

对 LINQ `Select` 方法的调用生成一个字符串序列，每个字符串都包含对 `Name` 和 `Price` 属性的硬编码引用。运行应用程序会在浏览器窗口中产生以下输出：

```
Name: Kayap, Price: 275
Name: Lifejacket, Price: 48.95
Name: Soccer ball, Price: 19.50
Name: Corner flag, Price: 34.95
```

这种方法的问题在于容易出错，要么是因为名称拼写错误，要么是代码重构后字符串中的名称没有正确更新。结果可能具有误导性，这对于显示给用户的消息尤其成问题。C# 支持 `nameof` 表达式，其中编译器负责生成名称字符串，如清单 4-43 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;
using System;
using System.Linq;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var products = new [] {
                new { Name = "Kayak", Price = 275M },
                new { Name = "Lifejacket", Price = 48.95M },
                new { Name = "Soccer ball", Price = 19.50M },
                new { Name = "Corner flag", Price = 34.95M }
            };
            return View(products.Select(p =>
                $"{nameof(p.Name)}: {p.Name}, {nameof(p.Price)}: {p.Price}"));
        }
    }
}
```
清单 4-43. 在 Controllers 文件夹的 `HomeController.cs` 文件中使用 `nameof` 表达式

编译器处理像 `p.Name` 这样的引用，使得只有最后一部分包含在字符串中，产生与之前示例相同的输出。Visual Studio 为 `nameof` 表达式提供了 IntelliSense 支持，因此系统会提示你选择引用，并且在重构代码时表达式会正确更新。由于编译器负责处理 `nameof`，使用无效引用会导致编译器错误，从而防止不正确或过时的引用被忽视。

## 总结

在本章中，我向你概述了一个高效的 MVC 程序员需要了解的关键 C# 语言特性。C# 是一种足够灵活的语言，通常有多种方法来解决任何问题，但这些是你在 Web 应用程序开发中最常遇到的功能，并且会在本书的示例中反复出现。在下一章中，我将介绍 Razor 视图引擎，并解释如何在 MVC Web 应用程序中使用它来生成动态内容。

# 5. 使用 Razor

在 ASP.NET Core MVC 应用程序中，使用一个称为视图引擎的组件来生成发送给客户端的内容。默认的视图引擎称为 Razor，它处理带有注释的 HTML 文件中的指令，以将动态内容插入到发送给浏览器的输出中。

## Razor 语法概述

本章我将快速介绍 Razor 语法，以便你见到 Razor 表达式时能够识别。本章不会提供详尽的 Razor 参考手册，更多是作为语法的速成课程。随着本书的深入，我将在其他 MVC 功能的上下文中深入探讨 Razor。表 5-1 展示了 Razor 的上下文。

**表 5-1.** Razor 上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | Razor 是负责将数据整合到 HTML 文档中的视图引擎。 |
| 它有何用处？ | 动态生成内容的能力对于编写 Web 应用程序至关重要。Razor 提供了易于使用 C# 语句与 ASP.NET Core MVC 其他部分配合使用的功能。 |
| 如何使用？ | Razor 表达式被添加到视图文件中的静态 HTML 中。这些表达式会被求值，以生成对客户端请求的响应。 |
| 是否存在陷阱或限制？ | Razor 表达式几乎可以包含任何 C# 语句，因此很难判断逻辑应该属于视图还是控制器，这可能会侵蚀 MVC 模式核心的**关注点分离**原则。 |
| 是否有替代方案？ | 你可以编写自己的视图引擎，我将在第 21 章中解释。有一些第三方视图引擎可用，但它们通常适用于特定场景，并且难以获得长期支持。 |

表 5-2 总结了本章内容。

**表 5-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 访问视图模型 | 使用 `@model` 表达式定义模型类型，使用 `@Model` 表达式访问模型对象 | 5, 14, 17 |
| 使用类型名称而无需限定命名空间 | 创建视图导入文件 | 6, 7 |
| 定义将被多个视图使用的内容 | 使用布局 | 8–10 |
| 指定默认布局 | 使用视图启动文件 | 11–13 |
| 将数据从控制器传递到视图（视图模型之外） | 使用视图包 | 15–16 |
| 有选择地生成内容 | 使用 Razor 条件表达式 | 18, 19 |
| 为数组或集合中的每个项生成内容 | 使用 Razor `foreach` 表达式 | 20–21 |

### 准备示例项目

为了演示 Razor 的工作原理，我使用空模板创建了一个名为 Razor 的 ASP.NET Core Web 应用程序（.NET Core）项目，就像上一章一样。我通过对 `Startup` 类进行清单 5-1 所示的更改来启用 MVC 框架。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace Razor {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            if (env.IsDevelopment()) {
                app.UseDeveloperExceptionPage();
            }
            //app.Run(async (context) => {
            //    await context.Response.WriteAsync("Hello World!");
            //});
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 5-1.** 在 Razor 文件夹的 `Startup.cs` 文件中启用 MVC

### 定义模型

接下来，我创建了一个 `Models` 文件夹，并在其中添加了一个名为 `Product.cs` 的类文件，用于定义清单 5-2 中所示的简单模型类。

```csharp
namespace Razor.Models {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

**清单 5-2.** `Models` 文件夹中 `Product.cs` 文件的内容

## 创建控制器

我在 `Startup.cs` 文件中设置的默认配置遵循 MVC 约定，默认将请求发送到名为 `Home` 的控制器。我创建了一个 `Controllers` 文件夹，并在其中添加了一个名为 `HomeController.cs` 的类文件，用于定义清单 5-3 中所示的简单控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Razor.Models;

namespace Razor.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product myProduct = new Product {
                ProductID = 1,
                Name = "Kayak",
                Description = "A boat for one person",
                Category = "Watersports",
                Price = 275M
            };
            return View(myProduct);
        }
    }
}
```

**清单 5-3.** `Controllers` 文件夹中 `HomeController.cs` 文件的内容

该控制器定义了一个名为 `Index` 的操作方法，在其中我创建并填充了一个 `Product` 对象的属性。我将 `Product` 对象传递给 `View` 方法，以便在渲染视图时将其用作模型。调用 `View` 方法时，我没有指定视图文件的名称，因此将使用该操作方法的默认视图。

## 创建视图

为了创建 `Index` 操作方法的默认视图，我创建了一个 `Views/Home` 文件夹，并在其中添加了一个名为 `Index.cshtml` 的 MVC 视图页面文件，并向其中添加了清单 5-4 所示的内容。

```html
@model Razor.Models.Product

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
```

# 使用模型对象

让我们从 `Index.cshtml` 视图文件的第一行开始：

```
@model Razor.Models.Product
```

Razor 表达式以 `@` 字符开头。在这种情况下，`@model` 表达式声明了将从操作方法传递给视图的模型对象的类型。这允许我通过 `@Model` 引用视图模型对象的方法、字段和属性，如清单 5-5 所示，该清单展示了 `Index` 视图的一个简单添加。

```
@model Razor.Models.Product

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <div>
        @Model.Name
    </div>
</body>
</html>
```

**清单 5-5.** 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中引用视图模型对象属性

> **注意：** 请注意，我使用 `@model`（小写 `m`）声明视图模型对象类型，并使用 `@Model`（大写 `M`）访问 `Name` 属性。刚开始使用 Razor 时这有点令人困惑，但很快就会成为习惯。

如果你运行该应用程序，你将看到如图 5-2 所示的输出。

![A338050_7_En_5_Fig2_HTML.jpg](img/A338050_7_En_5_Fig2_HTML.jpg)

**图 5-2.** 在视图中读取属性值的效果

使用 `@model` 表达式指定类型的视图称为强类型视图。当你在 `@Model` 后输入句点时，Visual Studio 能够利用 `@model` 表达式弹出成员名称的建议，如图 5-3 所示。

![A338050_7_En_5_Fig3_HTML.jpg](img/A338050_7_En_5_Fig3_HTML.jpg)

**图 5-3.** Visual Studio 基于 `@model` 表达式提供成员名称建议

### Visual Studio 成员名称建议

Visual Studio 对成员名称的建议有助于避免 Razor 视图中的错误。如果你愿意，可以忽略这些建议，Visual Studio 会高亮显示成员名称的问题，以便你进行更正，就像处理常规 C# 类文件一样。你可以在图 5-4 中看到问题高亮显示的示例，其中我尝试引用了 `@Model.NotARealProperty`。Visual Studio 已经意识到我在模型类型中指定的 `Product` 类没有这样的属性，并在编辑器中高亮显示了错误。

![A338050_7_En_5_Fig4_HTML.jpg](img/A338050_7_En_5_Fig4_HTML.jpg)

**图 5-4.** Visual Studio 报告 `@Model` 表达式的问题

# 使用视图导入

当我在 `Index.cshtml` 文件开头定义模型对象时，我必须包含包含模型类的命名空间，如下所示：

```
@model Razor.Models.Product
```

默认情况下，强类型 Razor 视图中引用的所有类型都必须使用命名空间限定。当唯一的类型引用是模型对象时，这没什么大不了的，但在编写更复杂的 Razor 表达式（例如我将在本章后面描述的表达式）时，这会使视图更难阅读。

你可以通过向项目添加视图导入文件来指定应搜索类型的一组命名空间。视图导入文件放置在 `Views` 文件夹中，名为 `_ViewImports.cshtml`。

> **注意**
>
> `Views` 文件夹中名称以下划线（`_` 字符）开头的文件不会返回给用户，这允许文件名区分你想要渲染的视图和支持它们的文件。视图导入文件和布局（我将在稍后描述）以下划线为前缀。

要创建视图导入文件，请在解决方案资源管理器中右键单击 `Views` 文件夹，从弹出菜单中选择“添加 ➤ 新建项”，然后从“ASP.NET Core ➤ Web”类别中选择“MVC 视图导入页”模板，如图 5-5 所示。

![A338050_7_En_5_Fig5_HTML.jpg](img/A338050_7_En_5_Fig5_HTML.jpg)

**图 5-5.** 创建视图导入文件

Visual Studio 会自动将文件名设置为 `_ViewImports.cshtml`，单击“添加”按钮将创建该文件，该文件将是空的。添加清单 5-6 中所示的表达式。

```
@using Razor.Models
```

**清单 5-6.** `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

应在 Razor 视图中搜索类的命名空间使用 `@using` 表达式指定，后跟命名空间。在清单 5-6 中，我为包含示例应用程序中模型类的 `Razor.Models` 命名空间添加了一个条目。

现在 `Razor.Models` 命名空间已包含在视图导入文件中，我可以从 `Index.cshtml` 文件中删除该命名空间，如清单 5-7 所示。

```
@model Product

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <div>
        @Model.Name
    </div>
</body>
</html>
```

**清单 5-7.** 在 `Views/Home` 文件夹中的 `Index.cshtml` 文件中省略模型命名空间

> **提示**
>
> 你也可以向单个视图文件添加 `@using` 表达式，这允许在单个视图中使用不带命名空间的类型。

# 使用布局

`Index.cshtml` 视图文件中还有另一个重要的 Razor 表达式：

```
@{
    Layout = null;
}
```

这是一个 Razor 代码块的示例，它允许我在视图中包含 C# 语句。代码块以`@{`开头，以`}`结尾，其中包含的语句在视图渲染时进行评估。

此代码块将`Layout`属性的值设置为`null`。Razor 视图在 MVC 应用程序中被编译为 C# 类，所使用的基类定义了`Layout`属性。我将在第 21 章中向你展示这一切是如何工作的，但将`Layout`属性设置为`null`的效果是告诉 MVC 该视图是自包含的，并将渲染客户端所需的所有内容。

自包含视图适用于简单的示例应用程序，但实际项目可能有数十个视图，并且某些视图将包含共享内容。在视图中复制共享内容变得难以管理，尤其是当你需要进行更改并且必须跟踪所有需要更改的视图时。

更好的方法是使用 Razor 布局，它是一个包含通用内容的模板，可以应用于一个或多个视图。当你对布局进行更改时，更改将自动影响所有使用它的视图。

## 创建布局

布局通常由多个控制器使用的视图共享，并存储在名为`Views/Shared`的文件夹中，这是 Razor 在尝试查找文件时查找的位置之一。要创建布局，请创建`Views/Shared`文件夹，右键单击它，然后从弹出菜单中选择“添加 ➤ 新建项”。从“ASP.NET”类别中选择“MVC 视图布局页”模板，并将文件名设置为`_BasicLayout.cshtml`，如图 5-6 所示。单击“添加”按钮创建文件。（与视图导入文件一样，布局文件的名称以下划线开头。）

![A338050_7_En_5_Fig6_HTML.jpg](img/A338050_7_En_5_Fig6_HTML.jpg)

图 5-6. 创建布局

清单 5-8 显示了 Visual Studio 创建`_BasicLayout.cshtml`文件时添加的初始内容。

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

清单 5-8. `Views/Shared`文件夹中`_BasicLayout.cshtml`文件的初始内容

布局是视图的一种特殊形式，清单中有两个`@`表达式。对`@RenderBody`方法的调用将操作方法指定的视图内容插入到布局标记中，如下所示：

```
...
<div>
    @RenderBody()
</div>
...
```

布局中的另一个 Razor 表达式查找名为`ViewBag.Title`的属性，以便设置`title`元素的内容，如下所示：

```
...
<title>@ViewBag.Title</title>
...
```

`ViewBag`是一个方便的功能，允许数据值在应用程序中传递，在这种情况下，在视图及其布局之间传递。你将看到当我将布局应用于视图时这是如何工作的。

布局中的 HTML 元素将应用于任何使用它的视图，为定义通用内容提供模板。在清单 5-9 中，我向布局添加了一些简单的标记，以便其模板效果显而易见。

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style>
        #mainDiv {
            padding: 20px;
            border: solid medium black;
            font-size: 20pt
        }
    </style>
</head>
<body>
    <h1>Product Information</h1>
    <div id="mainDiv">
        @RenderBody()
    </div>
</body>
</html>
```

清单 5-9. 向`Views/Shared`文件夹中的`_BasicLayout.cshtml`文件添加内容

我添加了一个标题元素以及一些 CSS 来设置包含`@RenderBody`表达式的`div`元素的样式，只是为了明确哪些内容来自布局，哪些来自视图。

## 应用布局

要将布局应用于视图，我需要设置`Layout`属性的值，并删除现在将由布局提供的 HTML，例如`html`、`head`和`body`元素，如清单 5-10 所示。

```
@model Product
@{
    Layout = "_BasicLayout";
    ViewBag.Title = "Product Name";
}
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Product Name</title>
</head>
<body>
    <div>
        Product Name: @Model.Name
    </div>
</body>
</html>
```

清单 5-10. 在`Views/Home`文件夹中的`Index.cshtml`文件中应用布局

`Layout`属性指定了视图所使用的布局文件的名称，不包含`cshtml`文件扩展名。Razor 会在`/Views/Home`和`Views/Shared`文件夹中查找指定的布局文件。

我还在该列表中设置了`ViewBag.Title`属性。当视图被渲染时，布局将使用该属性来设置`title`元素的内容。

即使对于这样一个简单的应用程序，视图的转换也是巨大的。布局包含了任何 HTML 响应所需的所有结构，这使得视图可以专注于仅向用户呈现动态内容。当 MVC 处理`Index.cshtml`文件时，它会应用布局来创建一个统一的 HTML 响应，如图 5-7 所示。

![A338050_7_En_5_Fig7_HTML.jpg](img/A338050_7_En_5_Fig7_HTML.jpg)

图 5-7. 对视图应用布局的效果

## 使用视图起始文件

我仍然有一个小问题需要解决，那就是我必须在每个视图中指定所需的布局文件。如果我需要重命名布局文件，我将不得不找到所有引用它的视图并进行修改，这将是一个容易出错的过程，并且与贯穿 MVC 开发的易于维护的总体主题相悖。

我可以通过使用视图起始文件来解决这个问题。当渲染视图时，MVC 会查找一个名为`_ViewStart.cshtml`的文件。该文件的内容将被视为包含在视图文件本身中，我可以利用此功能自动为`Layout`属性设置一个值。

要创建视图起始文件，请右键单击`Views`文件夹，从弹出菜单中选择“添加 ➤ 新建项”，然后从 ASP.NET 类别中选择“MVC 视图起始页”模板，如图 5-8 所示。

![A338050_7_En_5_Fig8_HTML.jpg](img/A338050_7_En_5_Fig8_HTML.jpg)

图 5-8. 创建视图起始文件

Visual Studio 会将文件名设置为`_ViewStart.cshtml`，单击“添加”按钮将创建该文件，其初始内容如列表 5-11 所示。

```
@{
    Layout = "_Layout";
}
```

列表 5-11. `Views`文件夹中`_ViewStart.cshtml`文件的初始内容

为了将我的布局应用于应用程序中的所有视图，我更改了分配给`Layout`属性的值，如列表 5-12 所示。

```
@{
    Layout = "_BasicLayout";
}
```

列表 5-12. 在`Views`文件夹中的`_ViewStart.cshtml`文件中应用默认视图

由于视图起始文件包含了`Layout`属性的值，我可以从`Index.cshtml`文件中移除相应的表达式，如列表 5-13 所示。

```
@model Product
@{
    ViewBag.Title = "Product Name";
}
Product Name: @Model.Name
```

列表 5-13. 在`Views/Home`文件夹中的`Index.cshtml`文件中应用视图起始文件

## 使用 Razor 表达式

现在我已经向您展示了视图和布局的基础知识，我将转向 Razor 支持的不同类型的表达式，以及如何使用它们来创建视图内容。在一个良好的 MVC 应用程序中，操作方法（`Action Method`）和视图（`View`）所扮演的角色之间有明确的分离。规则很简单；我在表 5-3 中总结了它们。

**表 5-3.** 操作方法和视图所扮演的角色

| 组件 | 职责 | 非职责 |
| :--- | :--- | :--- |
| 操作方法 | 将视图模型对象传递给视图 | 将格式化后的数据传递给视图 |
| 视图 | 使用视图模型对象向用户呈现内容 | 更改视图模型对象的任何方面 |

我将在本书中反复提及这个主题。为了从 MVC 中获得最佳效果，您需要尊重并强制执行应用程序不同部分之间的分离。正如您将看到的，您可以使用 Razor 做很多事情，包括使用 C#语句——但您不应使用 Razor 来执行业务逻辑或以任何方式操作您的领域模型对象。列表 5-14 展示了向`Index`视图中添加一个新表达式。

```
@model Product

@{
    ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
```

**Listing 5-14.** Adding an Expression to the Index.cshtml File in the Views/Home Folder

我本可以在操作方法中格式化`Price`属性的值，然后将其传递给视图。这样做是可行的，但这种方法会削弱 MVC 模式的优势，并降低我未来应对变化的能力。正如我所说，我会再次回到这个主题，但您应该记住，ASP.NET Core MVC 并不会强制执行 MVC 模式的正确使用，您必须时刻意识到您所做的设计和编码决策的影响。

## 处理数据与格式化数据

区分处理数据和格式化数据非常重要。视图负责格式化数据，这就是为什么我在上一节中将`Product`对象传递给视图，而不是将对象的属性格式化为显示字符串。处理数据——包括选择要显示的数据对象——是控制器的职责，控制器将调用模型来获取和修改其所需的数据。有时可能很难确定处理与格式化之间的界限，但根据经验法则，我建议宁可谨慎，将除了最简单的表达式之外的所有内容都移出视图并放入控制器中。

## 插入数据值

使用 Razor 表达式可以做的最简单的事情就是将数据值插入到标记中。最常见的方式是使用`@Model`表达式。`Index`视图已经包含了这种方法的示例，如下所示：

```
...
Product Name: @Model.Name
...
```

您还可以使用`ViewBag`功能来插入值，这是我之前在布局中用来设置`title`元素内容的功能。`ViewBag`可用于将数据从控制器传递到视图，作为对模型的补充，如列表 5-15 所示。

```
using Microsoft.AspNetCore.Mvc;
using Razor.Models;

namespace Razor.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product myProduct = new Product {
                ProductID = 1,
                Name = "Kayak",
                Description = "A boat for one person",
                Category = "Watersports",
                Price = 275M
            };
            ViewBag.StockLevel = 2;
            return View(myProduct);
        }
    }
}
```

**Listing 5-15.** Using the View Bag in the HomeController.cs File in the Controllers Folder

## `ViewBag` 属性

`ViewBag` 属性返回一个 `dynamic` 对象，可用于定义任意属性。在清单中，我定义了一个名为 `StockLevel` 的属性，并为其赋值为 2。由于 `ViewBag` 属性是动态的，因此无需提前声明属性名称，但这意味着 Visual Studio 无法为视图包属性提供自动补全建议。

何时使用视图包以及何时应扩展模型，这取决于经验和个人偏好。我个人的风格是仅使用视图包来为视图提供关于如何渲染数据的提示，而不将其用于向用户显示的数据值。但这只是适合我的做法。如果你确实使用视图包来存储想要显示给用户的数据，那么你可以使用 `@ViewBag` 表达式来访问这些值，如清单 5-16 所示。

```
@model Product

@{
    ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
Stock Level: @ViewBag.StockLevel
```

**清单 5-16.** 在 Views/Home 文件夹的 Index.cshtml 文件中显示视图包值

图 5-9 展示了新数据值的结果。

![A338050_7_En_5_Fig9_HTML.jpg](img/A338050_7_En_5_Fig9_HTML.jpg)

**图 5-9.** 使用 Razor 表达式插入数据值

## 设置属性值

到目前为止，所有示例都设置了元素的内容，但你也可以使用 Razor 表达式来设置元素属性的值。清单 5-17 展示了如何使用 `@Model` 和 `@ViewBag` 表达式来设置 `Index` 视图中元素属性的内容。

```
@model Product

@{
    ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
Stock Level: @ViewBag.StockLevel
```

**清单 5-17.** 在 Views/Home 文件夹的 Index.cshtml 文件中设置属性值

我使用 Razor 表达式为 `div` 元素上的一些 `data` 属性设置了值。

> **提示**
> 数据属性，即名称以 `data-` 为前缀的属性，多年来一直是一种非正式创建自定义属性的方式，并已作为 HTML5 的一部分被纳入正式标准。它们最常用于让 JavaScript 代码定位特定元素，或让 CSS 样式能够更精确地应用。

如果你运行示例应用程序并查看发送到浏览器的 HTML 源代码，你会看到 Razor 已经设置了属性的值，如下所示：

```
Product Name: Kayak
Product Price: £275.00
Stock Level: 2
```

## 使用条件语句

Razor 能够处理条件语句，这意味着我可以根据视图数据中的值来定制视图的输出。这种技术是 Razor 的核心，它允许你创建复杂且灵活的布局，同时仍然保持相当简单的可读性和可维护性。在清单 5-18 中，我更新了 `Index` 视图，使其包含一个条件语句。

```
@model Product

@{
    ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
Stock Level:
@switch (ViewBag.StockLevel) {
    case 0:
        @:Out of Stock
        break;
    case 1:
    case 2:
    case 3:
        Low Stock (@ViewBag.StockLevel)
        break;
    default:
        @: @ViewBag.StockLevel in Stock
        break;
}
```

**清单 5-18.** 在 Views/Home 文件夹的 Index.cshtml 文件中使用条件 Razor 语句

# 5. Razor 视图引擎

要开始一个条件语句，你需要在 C# 条件关键字（本例中为 `switch`）前放置一个 `@` 字符。与常规的 C# 代码块一样，你使用右大括号字符 (`}`) 来终止代码块。

在 Razor 代码块内部，你可以通过直接定义 HTML 和 Razor 表达式来将 HTML 元素和数据值包含到视图输出中，如下所示：

```
...

Low Stock (@ViewBag.StockLevel)

...
```

我不必将元素或表达式放在引号中或以任何特殊方式标记它们——Razor 引擎会将这些解释为要处理的输出。但是，如果你想在视图中插入不在 HTML 元素内的纯文本，那么你需要给 Razor 一点帮助，像这样在行前加上前缀：

```
...

@: Out of Stock

...
```

`@:` 字符防止 Razor 将其解释为 C# 语句，这是它遇到文本时的默认行为。你可以在图 5-10 中看到条件语句的结果。

![A338050_7_En_5_Fig10_HTML.jpg](img/A338050_7_En_5_Fig10_HTML.jpg)

图 5-10. 在 Razor 视图中使用 `switch` 语句

条件语句在 Razor 视图中很重要，因为它们允许根据视图从操作方法接收的数据值来变化内容。作为额外的演示，清单 5-19 展示了在 `Index.cshtml` 视图中添加一个 `if` 语句。正如你可能想象的，这是一个常用的条件语句。

```
@model Product

@{

ViewBag.Title = "Product Name";

}

Product Name: @Model.Name

Product Price: @($"{Model.Price:C2}")

Stock Level:

@if (ViewBag.StockLevel == 0) {

@:Out of Stock

} else if (ViewBag.StockLevel > 0 && ViewBag.StockLevel < 4) {

@:Low Stock (@ViewBag.StockLevel)

} else {

@: @ViewBag.StockLevel in Stock

}
```

清单 5-19. 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中使用 `if` 语句的 Razor 视图

这个条件语句产生与 `switch` 语句相同的结果，但我想演示如何将 C# 条件语句与 Razor 视图结合起来。我将在第 21 章深入描述视图时解释其工作原理。

## 枚举数组和集合

在编写 MVC 应用程序时，你经常需要枚举数组或其他对象集合的内容，并生成详细描述每个对象的输出。为了演示如何做到这一点，在清单 5-20 中，我修改了 `Home` 控制器中的 `Index` 操作，使其将一个 `Product` 对象数组传递给视图。

```
using Microsoft.AspNetCore.Mvc;

using Razor.Models;

namespace Razor.Controllers {

public class HomeController : Controller {

public IActionResult Index() {

Product[] array = {

new Product {Name = "Kayak", Price = 275M},

new Product {Name = "Lifejacket", Price = 48.95M},

new Product {Name = "Soccer ball", Price = 19.50M},

new Product {Name = "Corner flag", Price = 34.95M}

};

return View(array);

}

}

}
```

清单 5-20. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用数组

这个操作方法创建了一个包含简单数据值的 `Product[]` 对象，并将其传递给 `View` 方法，以便使用默认视图渲染数据。在清单 5-21 中，我更改了 `Index` 视图的模型类型，并使用 `foreach` 循环来枚举数组中的对象。

> **提示**
> 清单 5-21 中的 `Model` 术语不需要以 `@` 字符为前缀，因为它是更大 C# 表达式的一部分。有时很难判断何时需要 `@` 字符，何时不需要，但 Visual Studio 针对 Razor 文件的 IntelliSense 会通过下划线标出错误来告诉你何时出错。

```
@model Product[]

@{

ViewBag.Title = "Product Name";

}

<table>

<thead><tr><th>Name</th><th>Price</th></tr></thead>

<tbody>

@foreach (Product p in Model) {

<tr>

<td>@p.Name</td>

<td>@($"{p.Price:C2}")</td>

</tr>

}

</tbody>

</table>
```

清单 5-21. 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中枚举数组

`@foreach` 语句枚举模型数组的内容，并为每个对象生成表格中的一行。你可以看到我如何在 `foreach` 循环中创建了一个名为 `p` 的局部变量，然后使用 Razor 表达式 `@p.Name` 和 `@p.Price` 引用其属性。你可以在图 5-11 中看到结果。

![A338050_7_En_5_Fig11_HTML.jpg](img/A338050_7_En_5_Fig11_HTML.jpg)

图 5-11. 使用 Razor 枚举数组

## 本章小结

在本章中，我概述了 Razor 视图引擎及其在生成 HTML 方面的用途。我演示了如何引用通过视图模型对象和视图包从控制器传递的数据，以及如何利用 Razor 表达式根据数据值定制面向用户的响应。在本书后续章节中，你将看到许多关于 Razor 用法的不同示例，我将在第 21 章详细描述 MVC 视图机制的工作原理。下一章，我将介绍 Visual Studio 为处理 ASP.NET Core MVC 项目提供的一些功能。

# 6. 使用 Visual Studio

在本章中，我将介绍 Visual Studio 为开发 ASP.NET Core MVC 项目提供的关键功能。表 6-1 对本章内容进行了总结。

表 6-1. 本章小结

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 向项目添加包 | 对 .NET 包使用 NuGet 工具，对客户端包使用 Bower | 6-8 |
| 查看视图或类更改的效果 | 使用迭代开发模型 | 9–11 |
| 在浏览器中显示详细消息 | 使用开发人员异常页面 | |
| 获取应用程序执行的详细信息和控制 | 使用调试器 | |
| 使用 Visual Studio 重新加载一个或多个浏览器 | 使用 Browser Link | 14–15 |
| 减少 JavaScript 和 CSS 文件所需的 HTTP 请求数量和带宽 | 使用 Bundler & Minifier 扩展 | 16–23 |

### 准备示例项目

在本章中，我使用空模板创建了一个名为 `WorkingWithVisualStudio` 的新 ASP.NET Core Web 应用程序（.NET Core）项目。我在 `Startup.cs` 文件中启用了 MVC 及其默认配置，如代码清单 6-1 所示。

```
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

namespace WorkingWithVisualStudio {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app, IHostingEnvironment env) {

app.UseMvcWithDefaultRoute();

}

}

}
```

```
**代码清单 6-1.** 在`WorkingWithVisualStudio`文件夹的`Startup.cs`文件中启用 MVC

## 创建模型

我创建了一个`Models`文件夹，并在其中添加了一个名为`Product.cs`的类文件，用于定义代码清单 6-2 中所示的类。

```csharp
namespace WorkingWithVisualStudio.Models {

public class Product {

public string Name { get; set; }

public decimal Price { get; set; }

}

}
```

**代码清单 6-2.** `Models`文件夹中`Product.cs`文件的内容

为了创建一个简单的`Product`对象存储，我在`Models`文件夹中添加了一个名为`SimpleRepository.cs`的类文件，并用于定义代码清单 6-3 中所示的类。

```csharp
using System.Collections.Generic;

namespace WorkingWithVisualStudio.Models {

public class SimpleRepository {

private static SimpleRepository sharedRepository = new SimpleRepository();

private Dictionary<string, Product> products

= new Dictionary<string, Product>();

public static SimpleRepository SharedRepository => sharedRepository;

public SimpleRepository() {

var initialItems = new[] {

new Product { Name = "Kayak", Price = 275M },

new Product { Name = "Lifejacket", Price = 48.95M },

new Product { Name = "Soccer ball", Price = 19.50M },

new Product { Name = "Corner flag", Price = 34.95M }

};

foreach (var p in initialItems) {

AddProduct(p);

}

}

public IEnumerable<Product> Products => products.Values;

public void AddProduct(Product p) => products.Add(p.Name, p);

}

}
```

**代码清单 6-3.** `Models`文件夹中`SimpleRepository.cs`文件的内容

该类将模型对象存储在内存中，这意味着当应用程序停止或重启时，对模型的任何更改都会丢失。非持久化存储足以满足本章示例的需求，但这并非适用于许多实际项目的方法；有关使用关系数据库创建持久化存储模型对象的存储库示例，请参见第 8 章。

> **注意** 在代码清单 6-3 中，我定义了一个名为`SharedRepository`的静态属性，它提供了对单个`SimpleRepository`对象的访问，该对象可在整个应用程序中使用。这并非最佳实践，但我希望演示一个在 MVC 开发中常见的典型问题；我将在第 18 章中描述一种更好的处理共享组件的方法。

### 创建控制器和视图

我向项目添加了一个`Controllers`文件夹，并在其中添加了一个名为`HomeController.cs`的类文件，用于定义代码清单 6-4 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;

using WorkingWithVisualStudio.Models;

namespace WorkingWithVisualStudio.Controllers {

public class HomeController : Controller {

public IActionResult Index()

=> View(SimpleRepository.SharedRepository.Products);

}

}
```

**代码清单 6-4.** `Controllers`文件夹中`HomeController.cs`文件的内容

有一个名为`Index`的单一操作，它获取所有模型对象并将其传递给`View`方法以渲染默认视图。为了添加该视图，我创建了`Views/Home`文件夹，并添加了一个名为`Index.cshtml`的视图文件，其内容如代码清单 6-5 所示。

```html
@model IEnumerable<WorkingWithVisualStudio.Models.Product>

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Working with Visual Studio</title>

</head>

<body>

    <table>

        <thead>

            <tr><th>Name</th><th>Price</th></tr>

        </thead>

        <tbody>

            @foreach (var p in Model) {

                <tr>

                    <td>@p.Name</td>

                    <td>@p.Price</td>

                </tr>

            }

        </tbody>

    </table>

</body>

</html>
```

```

**代码清单 6-5.** `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

该视图包含一个表格，使用 Razor `foreach` 循环为每个模型对象创建行，每行包含 `Name` 和 `Price` 属性的单元格。如果运行示例应用程序，你将看到如图 6-1 所示的结果。

![A338050_7_En_6_Fig1_HTML.jpg](img/A338050_7_En_6_Fig1_HTML.jpg)

**图 6-1.** 运行示例应用程序

## 管理软件包

ASP.NET Core MVC 项目需要两种不同类型的软件包。在接下来的章节中，我将介绍每种类型的包以及 Visual Studio 提供的用于管理它们的工具。

### 了解 NuGet

Visual Studio 提供了一个图形化工具来管理项目中包含的 .NET 包。要打开该工具，请从 **工具 ➤ NuGet 包管理器** 菜单中选择 **管理解决方案的 NuGet 包**。NuGet 工具打开并显示已安装包的列表，如图 6-2 所示。

![A338050_7_En_6_Fig2_HTML.jpg](img/A338050_7_En_6_Fig2_HTML.jpg)

**图 6-2.** 使用 NuGet 包管理器

**已安装** 选项卡提供了项目中已安装包的摘要。**浏览** 选项卡可用于查找和安装新包，**更新** 选项卡可用于列出已发布更新版本的包。

### 了解 `Microsoft.AspNetCore.All` 包

如果你使用过早期版本的 ASP.NET Core，你会熟悉需要向新项目添加一长串 NuGet 包的情况。ASP.NET Core 2 采用了不同的方法，依赖于一个名为 `Microsoft.AspNetCore.All` 的单一包。

### 理解 NuGet 包

`Microsoft.AspNetCore.All` 包是一个元包，它包含了 ASP.NET Core 和 MVC 框架所需的所有独立 NuGet 包，这意味着你无需逐个添加包。当你发布应用程序时，任何属于该元包但未被应用程序使用的独立包都将被移除，从而确保你不会部署超出需要的包。

### 理解 NuGet 包列表和位置

NuGet 工具在 `<项目名>.csproj` 文件中跟踪项目的包，其中 `<项目名>` 会被替换为实际的项目名称。对于示例应用程序，这意味着 NuGet 包的详细信息存储在一个名为 `WorkingWithVisualStudio.csproj` 的文件中。Visual Studio 不会在解决方案资源管理器窗口中显示 `.csproj` 文件。要编辑该文件，请在解决方案资源管理器窗口中右键单击项目项，然后从弹出菜单中选择 **编辑 WorkingWithVisualStudio.csproj**。Visual Studio 将打开该文件以供编辑。`.csproj` 文件是 XML 格式，你会看到类似下面这样的元素，它将 ASP.NET Core 元包添加到项目中：

```
...
```

包通过其名称和所需的版本号来指定。尽管元包包含了 ASP.NET Core MVC 所需的所有功能，但你仍然需要向项目添加包，以便使用额外的功能。可以使用图 6-2 所示的界面或命令行工具来添加包。你也可以直接编辑 `.csproj` 文件，Visual Studio 会检测到更改并下载和安装这些包。

当你使用 NuGet 向项目添加包时，它会自动与它所依赖的任何包一起安装。你可以通过打开解决方案资源管理器中的 **依赖项 ➤ NuGet** 项来浏览 NuGet 包及其依赖项，它会显示 `.csproj` 文件中的每个包及其依赖项。ASP.NET Core 元包有大量的依赖项，其中一些可以在图 6-3 中看到。

![A338050_7_En_6_Fig3_HTML.jpg](img/A338050_7_En_6_Fig3_HTML.jpg)

**图 6-3.** 解决方案资源管理器的引用部分

### 理解 Bower

客户端包是包含发送给客户端的内容的包，例如 JavaScript 文件、CSS 样式表或图片。NuGet 过去也管理这些项目，但 ASP.NET Core MVC 现在依赖于一个名为 Bower 的工具。Bower 是一个在微软和 .NET 世界之外开发的开源工具，并广泛用于非 ASP.NET Core 的 Web 应用程序开发。

> **注意：** Bower 最近已被弃用。你可能会看到推荐替代工具的警告；然而，Bower 仍在积极维护中，并且对 Bower 的支持已集成到 Visual Studio 中。在某个时候，你可以预期微软会支持另一种用于管理客户端包的工具，但在那之前，你应该继续使用 Bower。

### 理解 Bower 包列表

Bower 包通过 `bower.json` 文件来指定。要创建此文件，请在解决方案资源管理器中右键单击 **WorkingWithVisualStudio** 项目项，从弹出菜单中选择 **添加 ➤ 新建项**，然后从 **ASP.NET Core ➤ Web ➤ 常规** 类别中选择 **Bower 配置文件** 项模板，如图 6-4 所示。

![A338050_7_En_6_Fig4_HTML.jpg](img/A338050_7_En_6_Fig4_HTML.jpg)

**图 6-4.** 创建 Bower 配置文件

Visual Studio 将名称设置为 `bower.json`，单击 **添加** 按钮会将文件添加到项目中，其默认内容如清单 6-6 所示。

```
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
  }
}
```

**清单 6-6.** `bower.json` 文件的默认内容

清单 6-7 展示了向 `bower.json` 文件添加客户端包的方法，即通过向 `dependencies` 部分添加一个条目来实现。

> **提示：** Bower 包的仓库地址是 [`bower.io/search`](http://bower.io/search)，你可以在此搜索要添加到项目中的包。

```
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.7"
  }
}
```

# 向项目添加客户端包

**清单 6-7.** 向 `bower.json` 文件添加包

清单中的添加操作将 Bootstrap CSS 包添加到了示例项目中。当你编辑 `bower.json` 文件时，Visual Studio 会提供包名称列表，并列出可用的包版本，如图 6-5 所示。

![A338050_7_En_6_Fig5_HTML.jpg](img/A338050_7_En_6_Fig5_HTML.jpg)

**图 6-5.** 列出客户端包的可用版本

在撰写本文时，`bootstrap` 包的最新版本是 `3.3.7`。但请注意，Visual Studio 提供了三个选项：`3.3.7`、`³.3.7` 和 `~3.3.7`。在 `bower.json` 文件中，版本号可以通过多种不同的方式指定，其中最有用的方式在表 6-2 中进行了描述。指定包最安全的方法是使用明确的版本号。这可以确保你始终使用相同的版本，除非你特意更新 `bower.json` 文件以请求不同的版本。

**表 6-2.** `bower.json` 文件中版本号的常见格式

| 格式 | 描述 |
| --- | --- |
| `3.3.7` | 直接指定版本号将安装具有完全匹配版本号的包，例如 `3.3.7`。 |
| `*` | 使用星号将允许 Bower 下载并安装任何版本的包。 |
| `>3.3.7` 或 `>=3.3.7` | 在版本号前加上 `>` 或 `>=` 将允许 Bower 安装任何大于或大于等于给定版本的包。 |
| `<3.3.7` 或 `<=3.3.7` | 在版本号前加上 `<` 或 `<=` 将允许 Bower 安装任何小于或小于等于给定版本的包。 |
| `~3.3.7` | 在版本号前加上波浪号（`~` 字符）将允许 Bower 安装即使补丁级别号（三个版本号中的最后一个）不匹配的版本。例如，指定 `~3.3.7` 将允许 Bower 安装版本 `3.3.8` 或 `3.3.9`（这将是版本 `3.3.7` 的补丁），但不能安装版本 `3.4.0`（这将是一个新的次要版本）。 |
| `³.3.7` | 在版本号前加上脱字符（`^` 字符）将允许 Bower 安装即使次要版本号（三个版本号中的第二个）或补丁号不匹配的版本。例如，指定 `³.3.0` 将允许 Bower 安装版本 `3.3.1`、`3.4.0` 和 `3.5.0` 等，但不能安装版本 `4.0.0`。 |

> **提示：** 对于本书中的示例，我直接创建并编辑 `bower.json` 文件。该文件易于编辑，并且有助于确保如果你跟着操作，能得到预期的结果。Visual Studio 还提供了一个用于管理 Bower 包的图形工具，可以通过右键单击 `bower.json` 文件并从弹出菜单中选择 `管理 Bower 包` 来打开。

Visual Studio 会监视 `bower.json` 文件的更改，并自动使用 Bower 工具下载和安装包。当你保存对清单 6-7 文件的更改时，Visual Studio 将下载 Bootstrap 包并将其安装到 `wwwroot/lib` 文件夹中，如图 6-6 所示。

![A338050_7_En_6_Fig6_HTML.jpg](img/A338050_7_En_6_Fig6_HTML.jpg)

**图 6-6.** 向项目添加客户端包

与 NuGet 类似，Bower 管理着你添加到项目中的包的依赖关系。Bootstrap 依赖 jQuery JavaScript 库来实现其某些高级功能，这就是图中显示两个包的原因。你可以通过展开`解决方案资源管理器`中的`依赖项`来查看包及其依赖项的列表，如图 6-7 所示。

![A338050_7_En_6_Fig7_HTML.jpg](img/A338050_7_En_6_Fig7_HTML.jpg)

图 6-7. 检查客户端包及其依赖项

## 更新 Bootstrap 包

在本书的其余部分，我将使用 Bootstrap CSS 框架的一个预发布版本。在我撰写本书时，Bootstrap 团队正在开发 Bootstrap 4 版本，并已发布了几个早期版本。这些版本被标记为“alpha”，但质量很高，并且足够稳定，可用于本书的示例。考虑到在即将过时的 Bootstrap 3 和 Bootstrap 4 的预发布版本之间选择，我决定使用新版本，尽管用于样式化 HTML 元素的一些类名在最终版本发布前可能会发生变化。这意味着你必须使用相同版本的 Bootstrap 才能从示例中获得预期结果。

要更新 Bootstrap 包，请更改 `bower.json` 文件中的版本号，如清单 6-8 所示。

```
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "4.0.0-alpha.6"
    }
}
```

清单 6-8. 在 WorkingWithVisualStudio 文件夹的 `bower.json` 文件中更改包版本

当你将对 `bower.json` 文件的更改保存后，Visual Studio 将下载新版本的 Bootstrap 包。

## 理解迭代开发

Web 应用程序开发通常是一个迭代过程，你在此过程中对视图或类进行小的更改，然后运行应用程序以测试其效果。MVC 和 Visual Studio 协同工作以支持这种迭代方法，使得查看更改的影响变得快速而简单。

### 对 Razor 视图进行更改

在开发过程中，一旦浏览器收到 HTTP 请求，对 Razor 视图的更改就会立即生效。为了演示其工作原理，请从`调试`菜单中选择`开始调试`来启动应用程序，一旦浏览器选项卡打开并显示数据，就对 `Index.cshtml` 文件进行清单 6-9 中所示的更改。

```
@model IEnumerable<Product>
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <title>Working with Visual Studio</title>
</head>
<body>
    <h2>Products</h2>
    <table>
        <thead>
            <tr><th>Name</th><th>Price</th></tr>
        </thead>
        <tbody>
            @foreach (var p in Model) {
                <tr>
                    <td>@p.Name</td>
                    <td>@($"{p.Price:C2}")</td>
                </tr>
            }
        </tbody>
    </table>
</body>
</html>
```

清单 6-9. 对 `Index.cshtml` 文件进行更改

保存对 `Index` 视图的更改，并使用浏览器刷新按钮重新加载网页。对视图的更改（添加标题元素并将 `Price` 模型属性格式化为货币）会生效并显示在浏览器中，如图 6-8 所示。

**提示：** 我将在第 21 章中解释 Razor 视图准备使用的过程。

![A338050_7_En_6_Fig8_HTML.jpg](img/A338050_7_En_6_Fig8_HTML.jpg)

图 6-8. 对视图进行更改

### 对 C# 类进行更改

对于 C# 类（包括控制器和模型），处理更改的方式取决于你如何启动应用程序。在接下来的几节中，我将介绍两种可用的方法，这些方法通过`调试`菜单中的不同项进行选择，如表 6-3 所述，以便快速参考。

**表 6-3.** 调试菜单项

| 菜单项 | 描述 |
| --- | --- |
| `开始执行(不调试)` | 当收到 HTTP 请求时，项目中的类会自动编译，从而提供更动态的开发体验。应用程序在没有调试器的情况下运行，无法用于控制代码执行。 |
| `开始调试` | 你必须显式编译项目并重新启动应用程序，更改才能生效。调试器在应用程序运行时附加到应用程序，允许检查其状态并分析任何问题。 |

#### 自动编译类

在正常开发过程中，快速的迭代周期让你可以立即看到更改的效果，无论是添加新操作还是更改视图模型数据的选择方式。对于此类开发，Visual Studio 支持在浏览器收到 HTTP 请求时立即检测更改并自动重新编译类。要了解其工作原理，请从 Visual Studio 的`调试`菜单中选择`开始执行(不调试)`。一旦浏览器显示应用程序数据，就对 `Home` 控制器进行清单 6-10 中所示的更改。

```
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;

namespace WorkingWithVisualStudio.Controllers {
    public class HomeController : Controller {
        public IActionResult Index()
            => View(SimpleRepository.SharedRepository.Products
                .Where(p => p.Price < 50));
    }
}
```

清单 6-10. 在 `HomeController.cs` 文件中过滤模型数据

这些更改使用 LINQ 来过滤 `Product` 对象，以便只将 `Price` 属性小于 50 的对象传递给视图。保存对控制器类文件的更改，并在不停止或重新启动 Visual Studio 中的应用程序的情况下重新加载浏览器窗口。来自浏览器的 HTTP 请求将触发编译过程，应用程序将使用修改后的控制器类重新启动，产生如图 6-9 所示的结果，该结果从表中省略了 `Kayak` 产品。

![A338050_7_En_6_Fig9_HTML.jpg](img/A338050_7_En_6_Fig9_HTML.jpg)

图 6-9. 自动编译类

当一切按计划进行时，自动编译功能非常有用。其缺点是编译器和运行时错误会显示在浏览器中，而不是 Visual Studio 中，这可能会使出现问题时难以弄清楚发生了什么。例如，清单 6-11 显示了向存储库中的模型对象集合添加一个 `null` 引用。

```csharp
using System.Collections.Generic;

namespace WorkingWithVisualStudio.Models {

    public class SimpleRepository {

        private static SimpleRepository sharedRepository = new SimpleRepository();

        private Dictionary<string, Product> products
            = new Dictionary<string, Product>();

        public static SimpleRepository SharedRepository => sharedRepository;

        public SimpleRepository() {

            var initialItems = new[] {

                new Product { Name = "Kayak", Price = 275M },

                new Product { Name = "Lifejacket", Price = 48.95M },

                new Product { Name = "Soccer ball", Price = 19.50M },

                new Product { Name = "Corner flag", Price = 34.95M }

            };

            foreach (var p in initialItems) {

                AddProduct(p);

            }

            products.Add("Error", null);

        }

        public IEnumerable<Product> Products => products.Values;

        public void AddProduct(Product p) => products.Add(p.Name, p);

    }

}
```

清单 6-11. 在 `SimpleRepository.cs` 文件中添加一个 `null` 引用

像 `null` 引用这样的问题直到应用程序运行时才会显现。重新加载浏览器页面将导致 `SimpleRepository` 类被编译，并且应用程序将重新启动。当 MVC 创建一个控制器类的实例来处理来自浏览器的 HTTP 请求时，`HomeController` 构造函数将实例化 `SimpleRepository` 类，该类又会尝试处理清单中添加的 `null` 引用。`null` 值会导致问题，但问题并不明显，因为浏览器没有显示有用的消息。

### 启用开发人员异常页面

在开发过程中，当出现问题时，在浏览器窗口中显示更多有用的信息会很有帮助。这可以通过启用开发者异常页面来实现，这需要在 `Startup` 类中进行配置更改，如清单 6-12 所示。

我将在第 14 章详细解释 `Startup` 类的作用，但目前，只需知道调用 `UseDeveloperExceptionPage` 扩展方法即可设置描述性错误页面。

```csharp
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

namespace WorkingWithVisualStudio {

    public class Startup {

        public void ConfigureServices(IServiceCollection services) {

            services.AddMvc();

        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {

            app.UseDeveloperExceptionPage();

            app.UseMvcWithDefaultRoute();

        }

    }

}
```

清单 6-12. 在 `Startup.cs` 文件中启用开发者异常页面

如果重新加载浏览器窗口，自动编译过程将重新构建应用程序，并在浏览器中生成更有用的错误消息，如图 6-10 所示。

![A338050_7_En_6_Fig10_HTML.jpg](img/A338050_7_En_6_Fig10_HTML.jpg)
图 6-10. 开发者异常页面

浏览器显示的错误消息足以找出简单问题，尤其是因为迭代式开发风格意味着最近所做的更改很可能是原因所在。但对于更复杂的问题——以及那些不会立即显现的问题——则需要使用 Visual Studio 调试器。

## 使用调试器

Visual Studio 还支持使用调试器运行 MVC 应用程序，这允许暂停执行以检查应用程序的状态以及请求在代码中遵循的路径。这需要一种不同的开发风格，因为对 C# 类的修改只有在应用程序重新启动后才会生效（尽管对 Razor 视图的更改仍然会自动生效）。

这种开发风格不如使用自动编译功能那样动态，但 Visual Studio 调试器非常出色，可以更深入地了解应用程序的工作方式。

要使用调试器运行应用程序，请从 Visual Studio 的“调试”菜单中选择“开始调试”。Visual Studio 将在启动应用程序之前编译项目中的 C# 类，但你也可以使用“生成”菜单中的项目手动编译代码。

示例应用程序仍然包含 `null` 引用，这意味着 `SimpleRepository` 类抛出的未处理 `NullReferenceException` 将中断应用程序并将执行控制权传递给开发者，如图 6-11 所示。

> **提示**
> 如果调试器没有拦截异常，请从 Visual Studio 的“调试”菜单中选择“窗口” ➤ “异常设置”，并确保“公共语言运行时异常”列表中的所有异常类型都已勾选。

![A338050_7_En_6_Fig11_HTML.jpg](img/A338050_7_En_6_Fig11_HTML.jpg)
图 6-11. 处理未处理的异常

## 设置断点

调试器并不指示问题的根本原因，只指示问题出现的位置。Visual Studio 高亮显示的语句表明，问题发生在使用 LINQ 过滤对象时，但需要做一些工作来深入细节并找到根本原因。

断点是一条指令，告诉调试器暂停应用程序的执行并将控制权交给程序员。你可以检查应用程序的状态，查看正在发生的事情，并且可以选择恢复执行。

要创建断点，请右键单击代码语句，然后从弹出菜单中选择“断点” ➤ “插入断点”。作为演示，在 `SimpleRepository` 类的 `AddProduct` 方法上应用一个断点，如图 6-12 所示。

![A338050_7_En_6_Fig12_HTML.jpg](img/A338050_7_En_6_Fig12_HTML.jpg)
图 6-12. 创建断点

选择“调试” ➤ “开始调试”以使用调试器启动应用程序，如果应用程序已在运行，则选择“调试” ➤ “重新启动”。在来自浏览器的初始 HTTP 请求期间，`SimpleRepository` 类将被实例化，代码执行将到达断点，此时应用程序的执行将停止。

此时，你可以使用 Visual Studio 的“调试”菜单项或窗口顶部的控件来控制应用程序的执行，或者通过“调试” ➤ “窗口”菜单使用不同的调试器视图来检查应用程序的状态。

## 在代码编辑器中查看数据值

断点最常见的用途是追踪代码中的错误。在修复错误之前，你必须弄清楚发生了什么，而 Visual Studio 提供的最有用的功能之一就是能够在代码编辑器中直接查看和监视变量的值。

如果将鼠标悬停在调试器高亮显示的 `AddProduct` 方法的 `p` 参数上，将出现一个弹出窗口，显示 `p` 的当前值，如图 6-13 所示。弹出窗口可能难以辨认，因此我在图中显示了一个放大的版本。

![A338050_7_En_6_Fig13_HTML.jpg](img/A338050_7_En_6_Fig13_HTML.jpg)
图 6-13. 检查数据值

这可能看起来并不令人印象深刻，因为数据对象是在与断点相同的构造函数中定义的，但此功能适用于任何变量。你可以探索值以查看其属性和字段值。每个值的右侧都有一个小的图钉按钮，你可以使用它在代码继续执行时监视某个值。

将鼠标悬停在 `p` 变量上，并固定 `Product` 引用。展开固定的引用，以便你还可以固定 `Name` 和 `Price` 属性，从而产生如图 6-14 所示的效果。

![A338050_7_En_6_Fig14_HTML.jpg](img/A338050_7_En_6_Fig14_HTML.jpg)
图 6-14. 在代码编辑器中固定值

从 Visual Studio 的“调试”菜单中选择“继续”以继续执行应用程序。由于应用程序正在执行 `foreach` 循环，当再次遇到断点时，执行将再次暂停。固定的值显示了分配给 `p` 变量的对象及其属性如何变化，如图 6-15 所示。

![A338050_7_En_6_Fig15_HTML.jpg](img/A338050_7_En_6_Fig15_HTML.jpg)
图 6-15. 使用固定值监视状态变化

## 使用局部变量窗口

一个相关的功能是“局部变量”窗口，通过选择“调试” ➤ “窗口” ➤ “局部变量”菜单项打开。“局部变量”窗口以类似于固定的方式显示数据值，但它显示与断点相关的所有局部对象，如图 6-16 所示。

![A338050_7_En_6_Fig16_HTML.jpg](img/A338050_7_En_6_Fig16_HTML.jpg)
图 6-16. 局部变量窗口

每次选择“继续”时，应用程序的执行将恢复，并且 `foreach` 循环将处理另一个对象。如果继续执行，你将看到 `null` 引用出现在“局部变量”窗口以及代码编辑器中显示的固定值中。通过使用调试器控制应用程序的执行，你可以跟踪代码中的流程并了解正在发生的事情。

我可以通过清理 `Product` 对象集合来解决 `null` 引用问题，但另一种方法是让控制器更健壮，如清单 6-13 所示，其中我应用了 null 条件运算符来检查 `null` 值（如第 4 章所述）。

```csharp
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;

namespace WorkingWithVisualStudio.Controllers {
    public class HomeController : Controller {
        public IActionResult Index()
            => View(SimpleRepository.SharedRepository.Products
                .Where(p => p?.Price < 50));
    }
}
```

清单 6-13. 修复 `HomeController.cs` 文件中的 `null` 引用问题

右键单击已设置断点的代码语句，然后从弹出菜单中选择“删除断点”来禁用断点。重新启动应用程序，您将看到如图 6-17 所示的简单数据表。

![A338050_7_En_6_Fig17_HTML.jpg](img/A338050_7_En_6_Fig17_HTML.jpg)
图 6-17. 修复 bug

与需要真正调试 bug 的问题相比，这是一个简单的问题，但 Visual Studio 调试器非常出色，通过使用应用程序提供的多种不同视图并控制执行，您可以真正深入细节，找出问题所在。

### 使用 Browser Link

Browser Link 功能可以通过将一个或多个浏览器置于 Visual Studio 的控制之下，从而简化开发过程。如果您需要查看更改在一系列浏览器上的效果，此功能尤其有用。Browser Link 功能无论是否使用调试器都能工作，但我发现它在使用自动类编译功能时最为有用，因为它意味着我可以修改项目中的任何文件，并看到更改的效果，而无需切换到浏览器并手动重新加载页面。

### 设置 Browser Link

启用 Browser Link 需要对 `Startup` 类进行配置更改，如清单 6-14 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace WorkingWithVisualStudio {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }
    }
}
```

# 使用 Browser Link

要了解 `Browser Link` 的工作原理，请从 Visual Studio 的“调试”菜单中选择“开始执行(不调试)”。Visual Studio 将启动应用程序并打开一个新的浏览器选项卡来显示结果。检查发送到浏览器的 HTML，您会看到它包含一个如下所示的附加部分：

```
Working with Visual Studio

Products

NamePrice

Lifejacket£48.95

Soccer ball£19.50

Corner flag£34.95

{"requestId":"968949d8affc47c4a9c6326de21dfa03","requestMappingFromServer":false}
```

**提示：** 如果您没有看到附加部分，请从图 6-18 所示的菜单中选择“启用 Browser Link”，然后重新加载浏览器。

Visual Studio 会向发送到浏览器的 HTML 中添加一对 `script` 元素，用于打开一个到应用服务器的长连接 HTTP 连接，以便 Visual Studio 可以强制浏览器重新加载页面。（如果您没有看到 `script` 元素，请确保在图 6-18 所示的菜单中选中了“启用 Browser Link”。）清单 6-15 显示了对 `Index` 视图的更改，这将说明使用 `Browser Link` 的效果。

```
@model IEnumerable

@{ Layout = null; }

Working with Visual Studio

Products

Request Time: @DateTime.Now.ToString("HH:mm:ss")

NamePrice

@foreach (var p in Model) {

@p.Name

@($"{p.Price:C2}")

}
```

清单 6-15. 在 `Index.cshtml` 文件中添加时间戳

保存对视图文件的更改，然后从 Visual Studio 工具栏的 `Browser Link` 菜单中选择“刷新链接的浏览器”，如图 6-18 所示。（如果 `Browser Link` 不起作用，请尝试重新加载浏览器或重新启动 Visual Studio 并重试。）

![A338050_7_En_6_Fig18_HTML.jpg](img/A338050_7_En_6_Fig18_HTML.jpg)

图 6-18. 使用 `Browser Link` 重新加载浏览器

嵌入在发送到浏览器的 HTML 中的 JavaScript 代码将重新加载页面，显示添加的效果，即添加一个简单的时间戳。每次您选择 Visual Studio 菜单项时，浏览器都会向服务器发出新请求。该请求将导致渲染 `Index` 视图，生成一个带有更新时间戳的新 HTML 页面。

**注意：** `Browser Link` 的 `script` 元素仅嵌入在成功的响应中，这意味着如果在编译类、渲染 Razor 视图或处理请求时抛出异常，则浏览器与 Visual Studio 之间的连接将丢失，您必须在解决问题后使用浏览器重新加载页面。

## 使用多个浏览器

`Browser Link` 可用于同时在多个浏览器中显示应用程序，当您想要消除浏览器之间的实现差异或查看应用程序在桌面和移动浏览器混合环境中的渲染效果时，这非常有用。

要选择将使用的浏览器，请从 Visual Studio 工具栏上的 `IIS Express` 按钮中选择“浏览方式”，如图 6-19 所示。

![A338050_7_En_6_Fig19_HTML.jpg](img/A338050_7_En_6_Fig19_HTML.jpg)

图 6-19. 选择多个浏览器

Visual Studio 会显示它已知的浏览器列表。图 6-20 显示了我系统上安装的浏览器，其中一些是随 Windows 安装的（`Internet Explorer` 和 `Edge`），另一些是我因为广泛使用而安装的。

![A338050_7_En_6_Fig20_HTML.jpg](img/A338050_7_En_6_Fig20_HTML.jpg)

图 6-20. 从列表中选择浏览器

Visual Studio 在安装过程中会查找常见浏览器，但您可以使用“添加”按钮来设置未自动发现的浏览器。您还可以设置第三方测试工具，如 `Browser Stack`，这些工具在云托管的虚拟机上运行浏览器，这样您就不必管理大量的操作系统和浏览器矩阵来进行测试。

我在图中选择了三个浏览器：`Chrome`、`Internet Explorer` 和 `Edge`。单击“浏览”按钮将启动所有三个浏览器，并使它们加载示例应用程序的 URL，如图 6-21 所示。

![A338050_7_En_6_Fig21_HTML.jpg](img/A338050_7_En_6_Fig21_HTML.jpg)

图 6-21. 使用多个浏览器

您可以通过选择“`Browser Link` 仪表板”菜单项来查看 `Browser Link` 正在管理哪些浏览器，这将打开如图 6-22 所示的窗口。仪表板显示每个浏览器显示的 URL，并且可以单独刷新每个浏览器。

![A338050_7_En_6_Fig22_HTML.jpg](img/A338050_7_En_6_Fig22_HTML.jpg)

图 6-22. `Browser Link` 仪表板窗口

# 准备部署 JavaScript 和 CSS

当您创建 Web 应用的客户端部分时，通常会创建一些自定义的 JavaScript 和 CSS 文件，用于补充 `Bower` 安装的包中的文件。这些文件需要经过处理，以便在生产环境中进行优化交付，从而最大限度地减少 HTTP 请求次数以及向客户端传输所需的网络带宽。这个过程被称为捆绑和压缩。在本节中，我将解释如何启用静态内容的交付，以及如何准备这些内容以供部署。

## 启用静态内容交付

ASP.NET Core 支持从 `wwwroot` 文件夹向客户端交付静态文件，但在使用空模板创建项目时，默认情况下并未启用此功能。通过在 `Startup` 类中添加清单 6-16 中所示的语句，即可启用对静态内容的支持。

```
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

namespace WorkingWithVisualStudio {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app, IHostingEnvironment env) {

app.UseDeveloperExceptionPage();

app.UseBrowserLink();

app.UseStaticFiles();

app.UseMvcWithDefaultRoute();

}

}

}
```

清单 6-16. 在 `WorkingWithVisualStudio` 文件夹的 `Startup.cs` 文件中启用静态内容

## 向项目添加静态内容

为了演示捆绑和压缩过程，我需要向项目添加一些静态内容，并将其整合到示例应用程序中。首先，我创建了 `wwwroot/css` 文件夹，这是自定义 CSS 文件的常规存放位置。然后，我使用样式表项模板添加了一个名为 `first.css` 的文件，如图 6-23 所示。样式表模板位于 ASP.NET Core ➤ Web ➤ Content 部分。

![A338050_7_En_6_Fig23_HTML.jpg](img/A338050_7_En_6_Fig23_HTML.jpg)

图 6-23. 创建 CSS 样式表

我编辑了 `first.css` 文件，添加了清单 6-17 中所示的 CSS 样式。

```
h3 {

font-size: 18pt;
```

## MVC 应用程序中的静态文件

### CSS 样式表

自定义 CSS 样式表通常存储在 `wwwroot/css` 文件夹中。我创建了这个文件夹，并使用 CSS 文件项模板创建了一个名为 `first.css` 的文件，如清单 6-17 所示。CSS 文件模板位于 ASP.NET Core ➤ Web ➤ Styles 部分。

```css
table, td {
    border: 2px solid black;
    border-collapse: collapse;
    padding: 5px;
    font-family: sans-serif;
}
```

*清单 6-17. `wwwroot/css` 文件夹中 `first.css` 文件的内容*

我重复此过程，在 `wwwroot/css` 文件夹中创建了另一个名为 `second.css` 的样式表，其内容如清单 6-18 所示。

```css
p {
    font-family: sans-serif;
    font-size: 10pt;
    color: darkgreen;
    background-color: antiquewhite;
    border: 1px solid black;
    padding: 2px;
}
```

*清单 6-18. `wwwroot/css` 文件夹中 `second.css` 文件的内容*

### JavaScript 文件

自定义 JavaScript 文件通常存储在 `wwwroot/js` 文件夹中。我创建了这个文件夹，并使用 JavaScript 文件项模板创建了一个名为 `third.js` 的文件，如图 6-24 所示。JavaScript 文件模板位于 ASP.NET Core ➤ Web ➤ Scripts 部分。

![A338050_7_En_6_Fig24_HTML.jpg](img/A338050_7_En_6_Fig24_HTML.jpg)

*图 6-24. 创建 JavaScript 文件*

我向新文件添加了一些简单的 JavaScript 代码，如清单 6-19 所示。

```javascript
document.addEventListener("DOMContentLoaded", function () {
    var element = document.createElement("p");
    element.textContent = "This is the element from the third.js file";
    document.querySelector("body").appendChild(element);
});
```

*清单 6-19. `wwwroot/js` 文件夹中 `third.js` 文件的内容*

我还需要一个 JavaScript 文件。我在 `wwwroot/js` 文件夹中创建了一个名为 `fourth.js` 的文件，并添加了清单 6-20 中所示的代码。

```javascript
document.addEventListener("DOMContentLoaded", function () {
    var element = document.createElement("p");
    element.textContent = "This is the element from the fourth.js file";
    document.querySelector("body").appendChild(element);
});
```

*代码清单 6-20. `wwwroot/js` 文件夹中 `fourth.js` 文件的内容*

## 更新视图

最后的准备步骤是更新 `Index.cshtml` 视图，以使用新的 CSS 样式表和 JavaScript 文件，如代码清单 6-21 所示。

```html
@model IEnumerable<Product>
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <title>Working with Visual Studio</title>
    <link rel="stylesheet" href="~/css/first.css" />
    <link rel="stylesheet" href="~/css/second.css" />
    <script src="~/js/third.js"></script>
    <script src="~/js/fourth.js"></script>
</head>
<body>
    <h2>Products</h2>
    <p>Request Time: @DateTime.Now.ToString("HH:mm:ss")</p>
    <table>
        <thead>
            <tr><th>Name</th><th>Price</th></tr>
        </thead>
        <tbody>
            @foreach (var p in Model) {
                <tr>
                    <td>@p.Name</td>
                    <td>@($"{p.Price:C2}")</td>
                </tr>
            }
        </tbody>
    </table>
</body>
</html>
```

*代码清单 6-21. 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中添加 `script` 和 `link` 元素*

如果运行示例应用程序，您将看到如图 6-25 所示的内容。现有内容已通过 CSS 样式表进行样式化，并且 JavaScript 代码已添加了新内容。

![A338050_7_En_6_Fig25_HTML.jpg](img/A338050_7_En_6_Fig25_HTML.jpg)

*图 6-25. 运行示例应用程序*

## MVC 应用程序中的捆绑与压缩

目前，有四个静态文件，浏览器必须发出四个请求才能获取这些静态文件。而且，每个文件在传输到客户端时所需的带宽都超出了应有的大小，因为它们包含了对开发者有意义但对浏览器无意义的空白和变量名。

将相同类型的文件合并称为**捆绑**。使文件变小称为**压缩**。在 ASP.NET Core MVC 应用程序中，这两项任务均由 Visual Studio 的 **Bundler & Minifier** 扩展执行。

### 安装 Visual Studio 扩展

第一步是安装扩展。选择 **工具 ➤ 扩展和更新** 菜单，然后点击 **联机** 类别以显示可用 Visual Studio 扩展的库。在窗口右上角的搜索框中输入 `Bundler`，如图 6-26 所示。找到 **Bundler & Minifier** 扩展并点击 **下载** 按钮将其添加到 Visual Studio。重启 Visual Studio 以完成安装过程。

![A338050_7_En_6_Fig26_HTML.jpg](img/A338050_7_En_6_Fig26_HTML.jpg)

*图 6-26. 查找 Visual Studio 扩展*

### 捆绑与压缩文件

安装扩展后，重启 Visual Studio 并打开示例项目。添加扩展后，您可以在**解决方案资源管理器**中选择多个相同类型的文件，将它们捆绑在一起，并压缩其内容。例如，在**解决方案资源管理器**中选择 `first.css` 和 `second.css` 文件，右键单击，然后从弹出菜单中选择 **Bundler & Minifier ➤ Bundle and Minify Files**，如图 6-27 所示。

![A338050_7_En_6_Fig27_HTML.jpg](img/A338050_7_En_6_Fig27_HTML.jpg)

*图 6-27. 捆绑和压缩 CSS 文件*

将输出文件保存为 `bundle.css`，扩展将处理这些 CSS 文件。**解决方案资源管理器**将显示一个新的 `bundle.css` 项，您可以展开它以查看压缩后的文件，名为 `bundle.min.css`。如果打开压缩文件，您会看到两个独立 CSS 文件的内容已被合并，并且所有空白字符都已被移除。您不会直接使用此文件，但它更小，并且只需要一次 HTTP 连接即可将 CSS 样式传递给客户端。

对 `third.js` 和 `fourth.js` 文件重复此过程，以在 `wwwroot/js` 文件夹中创建名为 `bundle.js` 和 `bundle.min.js` 的新文件。

> **注意：** 请确保按照浏览器加载文件的顺序选择文件，以保持输出文件中样式或代码语句的顺序。例如，确保在选择 `fourth.js` 文件之前先选择 `third.js` 文件，以确保代码按正确顺序执行。

在代码清单 6-22 中，我将用于单独文件的 `link` 元素替换为在 `Index.cshtml` 视图中请求捆绑和压缩文件的元素。

```html
@model IEnumerable<Product>
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <title>Working with Visual Studio</title>
    <link rel="stylesheet" href="~/css/bundle.min.css" />
    <script src="~/js/bundle.min.js"></script>
</head>
<body>
    <h2>Products</h2>
    <p>Request Time: @DateTime.Now.ToString("HH:mm:ss")</p>
    <table>
        <thead>
            <tr><th>Name</th><th>Price</th></tr>
        </thead>
        <tbody>
            @foreach (var p in Model) {
                <tr>
                    <td>@p.Name</td>
                    <td>@($"{p.Price:C2}")</td>
                </tr>
            }
        </tbody>
    </table>
</body>
</html>
```

*代码清单 6-22. 在 `Index.cshtml` 文件中使用捆绑和压缩后的文件*

运行应用程序时不会有任何视觉变化，但捆绑和压缩后的文件用于向浏览器提供在单独文件中定义的所有样式和代码。

在执行捆绑和压缩操作时，扩展会在项目根文件夹中一个名为 `bundleconfig.json` 的文件中记录已处理的文件。以下是示例应用程序中文件生成的配置：

```json
[
  {
    "outputFileName": "wwwroot/css/bundle.css",
    "inputFiles": [
      "wwwroot/css/first.css",
      "wwwroot/css/second.css"
    ]
  },
  {
    "outputFileName": "wwwroot/js/bundle.js",
    "inputFiles": [
      "wwwroot/js/third.js",
      "wwwroot/js/fourth.js"
    ]
  }
]
```

该扩展会自动监视输入文件的更改，并在发生更改时重新生成输出文件，确保您所做的任何编辑都能反映在捆绑和压缩的文件中。为了演示，代码清单 6-23 显示了对 `third.js` 文件的更改。

```javascript
document.addEventListener("DOMContentLoaded", function () {
    var element = document.createElement("p");
    element.textContent = "This is the element from the (modified) third.js file";
    document.querySelector("body").appendChild(element);
});
```

代码清单 6-23. 对 `third.js` 文件进行更改

文件保存后，扩展会立即重新生成 `bundle.min.js` 文件。如果重新加载浏览器，您将看到如图 6-28 所示的变化。

![A338050_7_En_6_Fig28_HTML.jpg](img/A338050_7_En_6_Fig28_HTML.jpg)

图 6-28. 捆绑和压缩文件中的更改检测

## 总结

在本章中，我描述了 Visual Studio 为 Web 应用程序开发提供的功能，包括自动类编译、Browser Link 以及捆绑和压缩。在下一章中，我将解释 ASP.NET Core MVC 项目如何适合进行单元测试。

# 7. 单元测试 MVC 应用程序

在本章中，我将演示如何对 MVC 应用程序进行单元测试。单元测试是一种测试形式，其中各个组件与应用程序的其余部分隔离，以便可以彻底验证其行为。ASP.NET Core MVC 的设计使其易于创建单元测试，并且 Visual Studio 支持多种单元测试框架。我将向您展示如何设置单元测试项目，解释如何安装最流行的测试框架之一，并描述编写和运行测试的过程。表 7-1 总结了本章内容。

表 7-1. 章节总结

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 创建单元测试 | 创建一个单元测试项目，安装一个测试包，并添加包含测试的类 | 5, 6 |
| 隔离组件以进行单元测试 | 使用接口分离应用程序组件，并在单元测试中使用带有受限测试数据的假实现 | 7–14 |
| 使用不同的数据值运行相同的 xUnit 测试 | 使用参数化单元测试或从方法或属性获取测试数据 | 15–17 |
| 简化创建假测试对象的过程 | 使用模拟框架 | 18–19 |

### 决定是否进行单元测试

能够轻松执行单元测试是使用 ASP.NET Core MVC 的好处之一，但这并不适合所有人，我也不打算假装不是这样。

## MVC 应用程序的单元测试

我喜欢单元测试，并在自己的项目中使用它，但并非所有项目都使用，也不像你想象的那样始终如一。我倾向于为那些我知道编写起来会很困难、并且可能在部署中成为错误来源的特性和函数编写单元测试。在这些情况下，单元测试有助于我构建关于如何最佳实现所需功能的思路。我发现，仅仅思考需要测试什么，就能帮助我产生关于潜在问题的想法，而这还是在开始处理实际错误和缺陷之前。

话虽如此，单元测试是一种工具，而非一种信仰，只有你自己知道需要多少测试。如果你觉得单元测试没有用，或者你有更适合自己的不同方法，那么不必仅仅因为它流行就觉得必须进行单元测试。（然而，如果你没有更好的方法，并且根本不进行任何测试，那么你可能是在让用户帮你发现错误，这通常并不理想。你不必进行单元测试，但你真的应该考虑进行某种形式的测试。）

如果你以前没有接触过单元测试，那么我鼓励你尝试一下，看看它效果如何。如果你不喜欢单元测试，那么可以跳过本章，直接进入第 8 章，在那里我将开始构建一个更真实的 MVC 应用程序。

### 准备示例项目

在本章中，我继续使用在第 6 章中创建的 `WorkingWithVisualStudio` 项目。在本章中，我将添加对在仓库中创建新的 `Product` 对象的支持。

### 启用内置标签助手

我在本章中使用一个内置的标签助手来设置锚元素的 `href` 属性。我将在第 23、24 和 25 章中详细解释标签助手的工作原理，但为了简单地启用它们，我通过右键单击 `Views` 文件夹，从弹出菜单中选择“添加 ➤ 新建项”，然后从 ASP.NET 类别中选择“MVC 视图导入页”项模板，创建了一个视图导入文件。Visual Studio 会自动将文件名设置为 `_ViewImports.cshtml`，单击“添加”按钮创建了该文件，这使我能够添加清单 7-1 中所示的语句。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 7-1. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

此语句启用了内置的标签助手，包括我稍后在 `Index` 视图中使用的那个。我可以添加 `using` 语句来从项目中导入命名空间，但视图在本章的示例应用程序中并不是重要的部分，因此使用命名空间引用模型类型也没有问题。

### 向控制器添加操作

第一步是向 `Home` 控制器添加操作，这些操作将渲染一个用于输入数据的视图，并接收来自浏览器的数据，如清单 7-2 所示。这些操作遵循我在第 2 章中使用的相同模式，我将在第 17 章中详细解释。

```csharp
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;

namespace WorkingWithVisualStudio.Controllers {
    public class HomeController : Controller {
        SimpleRepository Repository = SimpleRepository.SharedRepository;

        public IActionResult Index() => View(Repository.Products
            .Where(p => p?.Price < 50));

        public IActionResult AddProduct() => View(new Product());

        [HttpPost]
        public IActionResult AddProduct(Product p) {
            Repository.AddProduct(p);
            return RedirectToAction("Index");
        }
    }
}
```

清单 7-2. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加操作方法

### 创建数据输入表单

为了允许用户创建新产品，我在 `Views/Home` 文件夹中创建了一个名为 `AddProduct.cshtml` 的 Razor 视图。这是与 `Home` 控制器中 `AddProduct` 方法渲染的默认视图相对应的文件名和位置约定。清单 7-3 显示了新视图的内容，它依赖于我在第 6 章中使用 Bower 添加到项目中的 Bootstrap 包。

```html
@model WorkingWithVisualStudio.Models.Product
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>使用 Visual Studio</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body class="m-1 p-1">
    <h2>创建产品</h2>
    <form asp-action="AddProduct" method="post">
        <div class="form-group">
            <label asp-for="Name"></label>
            <input asp-for="Name" class="form-control" />
        </div>
        <div class="form-group">
            <label asp-for="Price"></label>
            <input asp-for="Price" class="form-control" />
        </div>
        <button type="submit" class="btn btn-primary">添加</button>
        <a asp-action="Index" class="btn btn-secondary">取消</a>
    </form>
</body>
</html>
```

清单 7-3. `Views/Home` 文件夹中 `AddProduct.cshtml` 文件的内容

此视图包含一个 HTML 表单，该表单使用 HTTP `POST` 请求将 `Name` 和 `Price` 值发送到 `Home` 控制器上的 `AddProduct` 操作。内容使用 Bootstrap CSS 包进行样式设置。

## 更新 Index 视图

最后的准备步骤是更新 `Index` 视图，使其包含一个指向新表单的链接，如清单 7-4 所示。我还借此机会删除了上一章中使用的 JavaScript 文件，并用 Bootstrap 替换了自定义 CSS 样式表，并将其应用于视图中的 HTML 元素。

```html
@model IEnumerable<Product>

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

<meta name="viewport" content="width=device-width" />

<title>使用 Visual Studio</title>

<link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />

</head>

<body class="m-1 p-1">

<h2>产品</h2>

<table class="table table-bordered table-striped">

<thead>

<tr><th>名称</th><th>价格</th></tr>

</thead>

<tbody>

@foreach (var p in Model) {

<tr>

<td>@p.Name</td>

<td>@($"{p.Price:C2}")</td>

</tr>

}

</tbody>

</table>

<a asp-action="AddProduct" class="btn btn-primary">添加新产品</a>

</body>

</html>
```

清单 7-4. 更新 `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

如果你运行该示例，你将看到新样式的内容和“添加新产品”按钮，该按钮会引导至数据输入表单。提交表单将向仓库添加一个新的 `Product` 对象，并重定向浏览器，以便显示初始应用程序视图，如图 7-1 所示。

> **提示**
> 请记住，此示例中的仓库仅将对象存储在内存中，这意味着你创建的任何新产品在应用程序重新启动时都会丢失。

![A338050_7_En_7_Fig1_HTML.jpg](img/A338050_7_En_7_Fig1_HTML.jpg)

**图 7-1.** 运行示例应用程序

## MVC 应用程序的单元测试

单元测试用于验证应用程序中各个组件和功能的行为，而 ASP.NET Core 和 MVC 框架的设计使得为 Web 应用程序设置和运行单元测试尽可能简单。在接下来的部分中，我将解释如何在 Visual Studio 中设置单元测试，并演示如何为 MVC 应用程序编写单元测试。我还将介绍一些有用的工具，这些工具可以使单元测试更简单、更可靠。

有各种不同的单元测试包可用。我在本书中使用的包叫做 xUnit.net；我选择它是因为它与 Visual Studio 集成良好，并且微软团队也使用它为 ASP.NET Core 编写单元测试。表 7-2 展示了 xUnit.net 的上下文。

> **注意**
> 关于单元测试，几乎所有事情都是个人偏好问题，并且是激烈争论的主题。有些开发人员不喜欢将单元测试与应用程序代码分开，而更倾向于在同一项目甚至同一类文件中定义测试。我在这里描述的方法是常用的，也是我遵循的方法，但如果感觉不合适，你应该尝试不同的测试风格，直到找到你喜欢的方式。

**表 7-2.** xUnit.net 的上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | xUnit.net 是一个单元测试框架，可用于测试 ASP.NET Core MVC 应用程序。 |
| 它为什么有用？ | xUnit 是一个编写良好的测试框架，可以轻松集成到 Visual Studio 中。 |
| 如何使用？ | 测试被定义为带有 `Fact` 或 `Theory` 特性的方法。在方法体内，使用 `Assert` 类定义的方法来比较测试的预期结果与实际发生的结果。 |
| 是否存在陷阱或限制？ | 单元测试的主要陷阱在于未能有效隔离被测试的组件。更多详情请参阅“为单元测试隔离组件”一节。xUnit.net 特有的最大问题是文档匮乏。在 [`http://xunit.github.io`](http://xunit.github.io) 上可以找到一些基本信息，但高级用法需要一些试错。 |
| 有哪些替代方案？ | 可用的测试框架很多。两个流行的替代方案是 MSTest（来自微软）和 NUnit。 |

## 创建单元测试项目

对于 ASP.NET Core 应用程序，通常创建一个单独的 Visual Studio 项目来存放单元测试，每个测试被定义为 C# 类中的一个方法。使用单独的项目意味着你可以部署应用程序而无需同时部署测试。

要创建测试项目，在解决方案资源管理器中右键单击 `WorkingWithVisualStudio` 解决方案项，然后从弹出菜单中选择“添加”➤“新建项目”。从 Visual C# ➤ .NET Core 类别中选择“xUnit 测试项目 (.NET Core)”模板，如图 7-2 所示。

![A338050_7_En_7_Fig2_HTML.jpg](img/A338050_7_En_7_Fig2_HTML.jpg)

图 7-2. 选择单元测试项目模板

**警告：** 请确保选择了正确的项目模板。Visual Studio 为单元测试项目提供了多个模板，它们的名称相似。

惯例是将单元测试项目命名为 `<应用程序名称>.Tests`。将新项目的名称设置为 `WorkingWithVisualStudio.Tests`，然后单击“确定”按钮创建新项目。Visual Studio 将创建项目并安装 xUnit 及其依赖项的 NuGet 包。

### 删除默认测试类

Visual Studio 会向测试项目添加一个 C# 类文件，这会影响后续示例的结果。在 `WorkingWithVisualStudio.Tests` 项目中右键单击 `UnitTest1.cs` 文件，然后从弹出菜单中选择“删除”。在提示时单击“确定”，Visual Studio 将删除该类文件。

### 创建项目引用

为了使主项目中的类可用于测试，在解决方案资源管理器中右键单击 `WorkingWithVisualStudio.Tests` 项，然后从弹出菜单中选择“添加”➤“引用”。

在“解决方案”部分勾选 `WorkingWithVisualStudio` 项的选项，如图 7-3 所示。

![A338050_7_En_7_Fig3_HTML.jpg](img/A338050_7_En_7_Fig3_HTML.jpg)

图 7-3. 创建对应用程序项目的引用

单击“确定”按钮创建对应用程序项目的引用。你可能会在解决方案资源管理器中看到测试项目的“依赖项”项上显示一个工作图标，但一旦你生成项目，该图标就会消失。

## 编写和运行单元测试

现在所有准备工作都已完成，我可以编写一些测试了。首先，我在 `WorkingWithVisualStudio.Tests` 项目中添加了一个名为 `ProductTests.cs` 的类文件，并定义了清单 7-5 中所示的类。这是一个简单的类，但它包含了开始单元测试所需的一切。

**注意：** `CanChangeProductPrice` 方法包含一个故意引入的错误，我将在本节后面解决它。

```csharp
using WorkingWithVisualStudio.Models;

using Xunit;

namespace WorkingWithVisualStudio.Tests {

public class ProductTests {

[Fact]

public void CanChangeProductName() {

// 准备

var p = new Product { Name = "Test", Price = 100M };

// 执行

p.Name = "New Name";

// 断言

Assert.Equal("New Name", p.Name);

}

[Fact]

public void CanChangeProductPrice() {

// 准备

var p = new Product { Name = "Test", Price = 100M };

// 执行

p.Price = 200M;

// 断言

Assert.Equal(100M, p.Price);

}

}

}
```

清单 7-5. `WorkingWithVisualStudio.Tests` 文件夹中 `ProductTests.cs` 文件的内容

`ProductTests` 类中有两个单元测试，每个测试都测试来自 `WorkingWithVisualStudio` 项目的 `Product` 模型类的不同行为。一个测试项目可以包含许多类，每个类又可以包含许多单元测试。

按照惯例，测试方法的名称描述了测试的功能，而类的名称描述了被测试的内容。这使得在项目中组织测试结构更容易，并且在 Visual Studio 运行测试时更容易理解所有测试的结果。名称 `ProductTests` 表示该类包含对 `Product` 类的测试，而方法名称表示它们测试更改 `Product` 对象名称和价格的能力。

每个方法都应用了 `Fact` 特性，以表明它是一个测试。在方法体内，单元测试遵循一种称为“准备、执行、断言”（A/A/A）的模式。“准备”指设置测试条件，“执行”指执行测试，“断言”指验证结果是否符合预期。

这些测试的“准备”和“执行”部分都是常规的 C# 代码，但“断言”部分由 xUnit.net 处理，它提供了一个名为 `Assert` 的类，其方法用于检查操作的结果是否符合预期。

提示：`Fact` 特性和 `Assert` 类定义在 `Xunit` 命名空间中，每个测试类中都必须有 `using` 语句。

`Assert` 类的方法是静态的，用于在预期结果和实际结果之间执行不同类型的比较。表 7-3 显示了最常用的 `Assert` 方法。

表 7-3. 常用的 xUnit.net Assert 方法

| 名称 | 描述 |
| --- | --- |
| `Equal(预期值, 结果)` | 此方法断言结果等于预期结果。此方法有重载版本，用于比较不同类型和比较集合。还有一个版本接受一个实现了 `IEqualityComparer<T>` 接口的对象作为额外参数，用于比较对象。 |
| `NotEqual(预期值, 结果)` | 此方法断言结果不等于预期结果。 |
| `True(结果)` | 此方法断言结果为 `true`。 |
| `False(结果)` | 此方法断言结果为 `false`。 |
| `IsType(预期类型, 结果)` | 此方法断言结果是特定类型。 |
| `IsNotType(预期类型, 结果)` | 此方法断言结果不是特定类型。 |
| `IsNull(结果)` | 此方法断言结果为 `null`。 |
| `IsNotNull(结果)` | 此方法断言结果不为 `null`。 |
| `InRange(结果, 下限, 上限)` | 此方法断言结果介于 `下限` 和 `上限` 之间。 |
| `NotInRange(结果, 下限, 上限)` | 此方法断言结果不在 `下限` 和 `上限` 之间。 |
| `Throws(异常类型, 表达式)` | 此方法断言指定的表达式会抛出特定的异常类型。 |

## 每个 `Assert` 方法

每个 `Assert` 方法都允许进行不同类型的比较，如果结果不符合预期，则会抛出异常。该异常用于指示测试失败。在清单 7-5 的测试中，我使用了 `Equal` 方法来确定属性的值是否已正确更改。

```
Assert.Equal("New Name", p.Name);
```

## 使用测试资源管理器运行测试

Visual Studio 支持通过 `测试资源管理器` 窗口查找和运行单元测试，该窗口可通过 `测试 ➤ 窗口 ➤ 测试资源管理器` 菜单打开，如图 7-4 所示。

> **提示**
> 如果在 `测试资源管理器` 窗口中看不到单元测试，请生成解决方案。编译会触发发现单元测试的过程。

![A338050_7_En_7_Fig4_HTML.jpg](img/A338050_7_En_7_Fig4_HTML.jpg)

**图 7-4.** Visual Studio 测试资源管理器

通过单击 `测试资源管理器` 窗口中的 `全部运行` 来运行测试。Visual Studio 将使用 xUnit.net 运行项目中的测试并显示结果。如前所述，`CanChangeProductPrice` 测试包含一个导致测试失败的错误。问题出在 `Assert.Equal` 方法的参数上，该方法将测试结果与原始的 `Price` 属性值进行比较，而不是与更改后的值进行比较。清单 7-6 纠正了这个问题。

> **提示**
> 当测试失败时，在检查目标组件之前，最好先检查测试的准确性，特别是当测试是新的或最近被修改过时。

```
using WorkingWithVisualStudio.Models;
using Xunit;

namespace WorkingWithVisualStudio.Tests {
    public class ProductTests {
        [Fact]
        public void CanChangeProductName() {
            // 安排
            var p = new Product { Name = "Test", Price = 100M };
            // 操作
            p.Name = "New Name";
            // 断言
            Assert.Equal("New Name", p.Name);
        }

        [Fact]
        public void CanChangeProductPrice() {
            // 安排
            var p = new Product { Name = "Test", Price = 100M };
            // 操作
            p.Price = 200M;
            // 断言
            Assert.Equal(200M, p.Price);
        }
    }
}
```

**清单 7-6.** 在 `ProductTests.cs` 文件中纠正测试

如果你有很多测试，全部执行可能需要一段时间。为了能够快速迭代工作，`测试资源管理器` 窗口提供了不同的选项来选择要执行的测试子集。最有用的子集是已失败的测试集，如图 7-5 所示。再次运行纠正后的测试，`测试资源管理器` 将显示没有测试失败。

![A338050_7_En_7_Fig5_HTML.jpg](img/A338050_7_En_7_Fig5_HTML.jpg)

**图 7-5.** 选择性运行测试

## 隔离组件以进行单元测试

为像 `Product` 这样的模型类编写单元测试很容易。`Product` 类不仅简单，而且是自包含的，这意味着当我对 `Product` 对象执行操作时，我可以确信我正在测试 `Product` 类提供的功能。

对于 MVC 应用程序中的其他组件，情况更为复杂，因为它们之间存在依赖关系。我接下来定义的一组测试将对控制器进行操作，检查在控制器和视图之间传递的 `Product` 对象序列。

当比较从自定义类实例化的对象时，你需要使用接受一个实现 `IEqualityComparer<T>` 接口的参数的 xUnit.net `Assert.Equal` 方法，以便可以比较这些对象。我的第一步是向单元测试项目添加一个名为 `Comparer.cs` 的类文件，并使用它来定义清单 7-7 中所示的辅助类。

```
using System;
using System.Collections.Generic;

namespace WorkingWithVisualStudio.Tests {
    public class Comparer {
        public static Comparer<T> Get(Func<T, T, bool> func) {
            return new Comparer<T>(func);
        }
    }

    public class Comparer<T> : Comparer, IEqualityComparer<T> {
        private Func<T, T, bool> comparisonFunction;

        public Comparer(Func<T, T, bool> func) {
            comparisonFunction = func;
        }

        public bool Equals(T x, T y) {
            return comparisonFunction(x, y);
        }

        public int GetHashCode(T obj) {
            return obj.GetHashCode();
        }
    }
}
```

**清单 7-7.** `WorkingWithVisualStudio.Tests` 文件夹中 `Comparer.cs` 文件的内容

这些类将允许我使用 lambda 表达式创建 `IEqualityComparer<T>` 对象，而不必为每种想要进行的比较类型定义一个新类。这不是必需的，但它将简化我的单元测试类中的代码，并使它们更易于阅读和维护。

现在我可以轻松地进行比较了，我可以说明应用程序中组件之间依赖关系的问题。我向 `WorkingWithVisualStudio.Tests` 项目添加了一个名为 `HomeControllerTests.cs` 的新类，并使用它来定义清单 7-8 中所示的单元测试。

```
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
```

# WorkingWithVisualStudio.Tests 单元测试与组件隔离

## 清单 7-8. `WorkingWithVisualStudio.Tests` 文件夹中的 `HomeControllerTests.cs` 文件

清单中的单元测试检查 `Index` 操作方法是否将存储库中的所有对象传递给视图。（暂时忽略测试的操作部分；我将在第 17 章解释 `ViewResult` 类及其在 MVC 应用程序中的作用。目前，只需知道我正在获取由 `Index` 操作方法返回的模型数据即可。）

如果你运行测试，你会看到它失败，表明存储库中的对象集与 `Index` 方法返回的对象集不同。但是，当要弄清楚测试失败的原因时，存在一个问题：测试本应对 `Home` 控制器进行操作，但控制器类依赖于 `SimpleRepository` 类，这使得很难判断测试是揭示了其目标类的问题，还是应用程序其他部分的问题。

示例应用程序足够简单，你只需查看 `HomeController` 和 `SimpleRepository` 类的代码就能轻松找出问题。但在实际应用程序中，目视检查并不容易，因为依赖链可能使得难以理解导致测试失败的原因。通常，存储库会依赖于某种持久化存储系统（例如数据库）以及提供对其访问权限的库，而单元测试可能会作用于整个复杂的组件链，其中任何一个都可能导致问题。

当单元测试针对应用程序的小部分（例如单个方法或类）时，它们才是有效的。我需要的是将 `Home` 控制器与应用程序的其余部分隔离开来的能力，以便我可以限制测试范围并排除存储库造成的任何影响。

### 隔离组件

隔离组件的关键是使用 C# 接口。为了将控制器与存储库分离，我向 `Models` 文件夹添加了一个名为 `IRepository.cs` 的新类文件，并使用它来定义清单 7-9 中所示的接口。

```csharp
using System.Collections.Generic;

namespace WorkingWithVisualStudio.Models {
    public interface IRepository {
        IEnumerable<Product> Products { get; }
        void AddProduct(Product p);
    }
}
```

*列表 7-9. `Models` 文件夹中 `IRepository.cs` 文件的内容*

这个接口本身并无特别之处（除了它并未定义 Web 应用中通常所需的全部操作；更真实、更完整的示例请参见第 8 章）。不过，添加这样一个接口可以让我轻松地隔离组件进行测试。第一步是更新 `SimpleRepository` 类，使其实现新接口，如列表 7-10 所示。

```csharp
using System.Collections.Generic;

namespace WorkingWithVisualStudio.Models {
    public class SimpleRepository : IRepository {
        private static SimpleRepository sharedRepository = new SimpleRepository();
        private Dictionary<string, Product> products
            = new Dictionary<string, Product>();

        public static SimpleRepository SharedRepository => sharedRepository;

        public SimpleRepository() {
            var initialItems = new[] {
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M },
                new Product { Name = "Soccer ball", Price = 19.50M },
                new Product { Name = "Corner flag", Price = 34.95M }
            };

            foreach (var p in initialItems) {
                AddProduct(p);
            }
            products.Add("Error", null);
        }

        public IEnumerable<Product> Products => products.Values;

        public void AddProduct(Product p) => products.Add(p.Name, p);
    }
}
```

*列表 7-10. 在 `Models` 文件夹的 `SimpleRepository.cs` 文件中实现接口*

下一步是修改控制器，使其用于引用仓库的属性使用接口而非类类型，如列表 7-11 所示。

> **提示**
> ASP.NET Core MVC 支持一种更优雅的解决方案，称为依赖注入，我将在第 18 章中介绍。依赖注入常常引起混淆，因此本章我将以更简单、更手动的方式隔离组件。

```csharp
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;

namespace WorkingWithVisualStudio.Controllers {
    public class HomeController : Controller {
        public IRepository Repository = SimpleRepository.SharedRepository;

        public IActionResult Index() => View(Repository.Products
            .Where(p => p?.Price < 50));

        [HttpPost]
        public IActionResult AddProduct(Product p) {
            Repository.AddProduct(p);
            return RedirectToAction("Index");
        }
    }
}
```

*列表 7-11. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加仓库属性*

这看起来可能不是一个重大变化，但它允许我在测试期间更改控制器使用的仓库，这正是我隔离控制器的方式。在列表 7-12 中，我更新了控制器单元测试，使其使用仓库的特殊版本。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;

namespace WorkingWithVisualStudio.Tests {
    public class HomeControllerTests {
        class ModelCompleteFakeRepository : IRepository {
            public IEnumerable<Product> Products { get; } = new Product[] {
                new Product { Name = "P1", Price = 275M },
                new Product { Name = "P2", Price = 48.95M },
                new Product { Name = "P3", Price = 19.50M },
                new Product { Name = "P3", Price = 34.95M }};

            public void AddProduct(Product p) {
                // 不执行任何操作——测试不需要
            }
        }

        [Fact]
        public void IndexActionModelIsComplete() {
            // 准备
            var controller = new HomeController();
```

controller.Repository = new ModelCompleteFakeRepository();

// 操作

var model = (controller.Index() as ViewResult)?.ViewData.Model

as IEnumerable;

// 断言

Assert.Equal(controller.Repository.Products, model,

Comparer.Get((p1, p2) => p1.Name == p2.Name

&& p1.Price == p2.Price));

}

}

}

```

*列表 7-12. 在 `HomeControllerTests.cs` 文件的单元测试中隔离控制器*

我定义了一个 `IRepository` 接口的伪实现，它仅实现了测试所需的属性，并使用始终一致的测试数据（这在处理真实数据库时可能无法保证，尤其是当你与其他会自行修改数据的开发者共享数据库时）。

修订后的单元测试仍然失败，这表明问题是由 `HomeController` 类中的 `Index` 操作方法引起的，而非其依赖的组件。单元测试所针对的操作方法足够简单，因此通过检查即可发现明显问题。

```csharp
...
public IActionResult Index() => View(Repository.Products.Where(p => p.Price < 50));
...
```

问题在于使用了 LINQ 的 `Where` 方法，该方法用于过滤掉 `Price` 属性值为 50 或更高的所有 `Product` 对象。此时，我已经对问题的原因有了明确线索，但在进行修正之前，最好先创建一个确认问题的测试，如列表 7-13 所示。

> **提示**
> 这些测试中存在大量重复。我将在下一节中介绍如何简化测试。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;

namespace WorkingWithVisualStudio.Tests {
    public class HomeControllerTests {
        class ModelCompleteFakeRepository : IRepository {
            public IEnumerable<Product> Products { get; } = new Product[] {
                new Product { Name = "P1", Price = 275M },
                new Product { Name = "P2", Price = 48.95M },
                new Product { Name = "P3", Price = 19.50M },
                new Product { Name = "P3", Price = 34.95M }
            };
            public void AddProduct(Product p) {
                // 无需操作——测试不需要
            }
        }

        [Fact]
        public void IndexActionModelIsComplete() {
            // 安排
            var controller = new HomeController();
            controller.Repository = new ModelCompleteFakeRepository();
            // 操作
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;
            // 断言
            Assert.Equal(controller.Repository.Products, model,
                Comparer.Get((p1, p2) => p1.Name == p2.Name
                    && p1.Price == p2.Price));
        }

        class ModelCompleteFakeRepositoryPricesUnder50 : IRepository {
            public IEnumerable<Product> Products { get; } = new Product[] {
                new Product { Name = "P1", Price = 5M },
                new Product { Name = "P2", Price = 48.95M },
                new Product { Name = "P3", Price = 19.50M },
                new Product { Name = "P3", Price = 34.95M }
            };
            public void AddProduct(Product p) {
                // 无需操作——测试不需要
            }
        }

        [Fact]
        public void IndexActionModelIsCompletePricesUnder50() {
            // 安排
            var controller = new HomeController();
            controller.Repository = new ModelCompleteFakeRepositoryPricesUnder50();
            // 操作
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;
            // 断言
            Assert.Equal(controller.Repository.Products, model,
                Comparer.Get((p1, p2) => p1.Name == p2.Name
                    && p1.Price == p2.Price));
        }
    }
}
```

**清单 7-13.** 在 `WorkingWithVisualStudio.Tests` 文件夹的 `HomeControllerTests.cs` 文件中添加一个测试

我定义了一个新的假存储库，其中只包含 `Price` 值小于 50 的 `Product` 对象，并在一个新测试中使用了它。如果你运行这个测试，你会看到它通过了，这进一步支持了问题是由 `Index` 操作方法中使用 `Where` 方法引起的观点。

在一个真实项目中，理解测试失败的原因是你需要将测试目的与应用程序规范进行协调的关键点。很可能 `Index` 方法本应通过 `Price` 过滤 `Product` 对象，在这种情况下，测试将需要修改。这是一种常见的结果，测试失败并不总是表明应用程序中存在真正的问题。另一方面，如果 `Index` 操作方法不应该过滤模型对象，那么就需要进行修正性更改，如清单 7-14 所示。

## 理解测试驱动开发

在本章中，我遵循了最常用的单元测试风格：先编写应用程序功能，然后进行测试以确保其按预期工作。这种方法很流行，因为大多数开发者首先考虑的是应用程序代码，测试是其次的（我当然也属于这一类）。

这种方法的问题在于，它往往会产生只关注应用程序代码中难以编写或需要认真调试的部分的单元测试，从而导致功能的某些方面仅被部分测试或完全未经测试。

另一种方法是测试驱动开发（TDD）。TDD 有很多变体，但其核心思想是在实现功能之前先编写该功能的测试。先编写测试会让你更仔细地思考你要实现的规范，以及如何判断一个功能是否已正确实现。TDD 不是让你一头扎进实现细节，而是让你提前考虑成功或失败的衡量标准。

你编写的测试最初都会失败，因为你的新功能尚未实现。但随着你向应用程序添加代码，你的测试会逐渐从红色变为绿色，当功能完成时，所有测试都将通过。TDD 需要自律，但它确实能产生更全面的测试集，并可能带来更健壮、更可靠的代码。

```csharp
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;

namespace WorkingWithVisualStudio.Controllers {
    public class HomeController : Controller {
        public IRepository Repository = SimpleRepository.SharedRepository;
        public IActionResult Index() => View(Repository.Products);
        [HttpGet]
        public IActionResult AddProduct() => View(new Product());
        [HttpPost]
        public IActionResult AddProduct(Product p) {
            Repository.AddProduct(p);
            return RedirectToAction("Index");
        }
    }
}
```

**清单 7-14.** 在`Controllers`文件夹的`HomeController.cs`文件中移除 LINQ 过滤器

如果你再次运行测试，你会看到它们全部通过，如图 7-6 所示。

![A338050_7_En_7_Fig6_HTML.jpg](img/A338050_7_En_7_Fig6_HTML.jpg)

**图 7-6.** 所有测试通过

对于这样一个简单的问题，这可能看起来需要做很多工作，但在一个真实应用程序中，测试特定组件的能力是至关重要的。只有当你能够有效地隔离组件时，才能达到识别问题并编写测试来验证修复方案的地步。

## 改进单元测试

上一节介绍了在 Visual Studio 中编写单元测试和运行测试的基本方法，并强调了隔离被测试组件的重要性。在本节中，我将介绍一些更高级的工具和功能，你可以使用它们更简洁、更具表现力地编写测试。如果你深入单元测试的文化，你最终可能会编写大量测试代码，而这些代码的清晰度就变得很重要，尤其是在开发及维护期间，你需要修改测试以反映它们所应用的应用程序的变化。

### 参数化单元测试

我为`HomeController`类编写的测试揭示了一个仅在某些数据值下才存在的问题。为了测试这种情况，我最终创建了两个相似的测试，每个测试都有自己的假存储库。这是一种重复的方法，尤其是因为这些测试之间的唯一区别是假存储库中`Product`对象的`Price`属性所使用的`decimal`值集合。

`xUnit.net`支持参数化测试，其中测试中使用的数据被从测试中分离出来，以便一个方法可以用于多个测试。在清单 7-15 中，我使用了参数化测试功能来消除`HomeController`类测试中的重复。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;

namespace WorkingWithVisualStudio.Tests {
    public class HomeControllerTests {
        class ModelCompleteFakeRepository : IRepository {
            public IEnumerable<Product> Products { get; set; }
            public void AddProduct(Product p) {
                // 不做任何操作——测试不需要
            }
        }

        [Theory]
        [InlineData(275, 48.95, 19.50, 24.95)]
        [InlineData(5, 48.95, 19.50, 24.95)]
        public void IndexActionModelIsComplete(decimal price1, decimal price2,
            decimal price3, decimal price4) {
            // 准备
            var controller = new HomeController();
            controller.Repository = new ModelCompleteFakeRepository {
                Products = new Product[] {
                    new Product {Name = "P1", Price = price1 },
                    new Product {Name = "P2", Price = price2 },
                    new Product {Name = "P3", Price = price3 },
                    new Product {Name = "P4", Price = price4 },
                }
            };

            // 执行
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;

            // 断言
            Assert.Equal(controller.Repository.Products, model,
                Comparer.Get((p1, p2) => p1.Name == p2.Name
                    && p1.Price == p2.Price));
        }
    }
}
```

**清单 7-15.** 在测试项目的`HomeControllerTests.cs`文件中参数化单元测试

参数化单元测试使用`Theory`属性进行标记，而非标准测试所用的`Fact`属性。我还使用了`InlineData`属性，该属性允许我为单元测试方法定义的参数指定值。C# 限制了数据值在属性中的表达方式，因此我在测试方法上定义了四个`decimal`参数，并使用`InlineData`属性为它们提供值。我在测试方法内部使用这些`decimal`值生成一个`Product`对象数组，并用该数组设置伪造仓库对象的`Products`属性。

每个`Inline`属性定义一个独立的单元测试，在 Visual Studio 测试资源管理器中显示为不同的条目，如图 7-7 所示。测试资源管理器条目会显示将用于单元测试方法参数的值。

![A338050_7_En_7_Fig7_HTML.jpg](img/A338050_7_En_7_Fig7_HTML.jpg)

**图 7-7.** Visual Studio 测试资源管理器中的参数化测试

### 从方法或属性获取测试数据

在属性中表达数据所受到的限制降低了`InlineData`属性的实用性，但另一种方法是创建一个返回测试所需对象的静态方法或属性。在这种情况下，数据定义方式没有限制，你可以创建更广泛的测试值。为了演示其工作原理，我在单元测试项目中添加了一个名为`ProductTestData.cs`的类文件，并用它定义了清单 7-16 中所示的类。

```csharp
using System.Collections;
using System.Collections.Generic;
using WorkingWithVisualStudio.Models;

namespace WorkingWithVisualStudio.Tests {
    public class ProductTestData : IEnumerable<object[]> {
        public IEnumerator<object[]> GetEnumerator() {
            yield return new object[] { GetPricesUnder50() };
            yield return new object[] { GetPricesOver50() };
        }

        IEnumerator IEnumerable.GetEnumerator() {
            return this.GetEnumerator();
        }

        private IEnumerable<Product> GetPricesUnder50() {
            decimal[] prices = new decimal[] { 275, 49.95M, 19.50M, 24.95M };
            for (int i = 0; i < prices.Length; i++) {
                if (prices[i] < 50) {
                    yield return new Product { Name = "P" + (i + 1), Price = prices[i] };
                }
            }
        }

        private IEnumerable<Product> GetPricesOver50() {
            decimal[] prices = new decimal[] { 275, 49.95M, 19.50M, 24.95M };
            for (int i = 0; i < prices.Length; i++) {
                if (prices[i] > 50) {
                    yield return new Product { Name = "P" + (i + 1), Price = prices[i] };
                }
            }
        }
    }
}
```

## 清单 7-16. `WorkingWithVisualStudio.Tests` 文件夹中 `ProductTestData.cs` 文件的内容

测试数据通过一个实现了 `IEnumerable<object[]>` 接口的类提供，该接口返回一个对象数组序列。序列中的每个对象数组包含一组将传递给测试方法的参数。我将重新定义测试方法，使其接受一个 `Product` 对象数组，这为测试数据增加了一层结构。这一层是对象数组的枚举，每个对象数组包含一个 `Product` 对象数组。测试数据中的这种深度结构可能会令人困惑，但正确理解它很重要，因为如果 Xunit.net 尝试传递给测试方法的参数数量与方法签名不匹配，你的测试将无法运行。

我喜欢这样组织测试数据类：用 `private` 方法或属性定义单独的测试数据集，然后通过 `GetEnumerator` 方法将这些数据集组合成对象数组序列。为了演示不同的技术，我同时使用方法与属性创建了 `Product` 对象数组，但在自己的项目中我倾向于只使用一种方法（具体选择取决于我正在测试的数据类型）。清单 7-17 展示了如何使用带有 `Theory` 属性的测试数据类来设置测试。

**提示：** 如果你想将测试数据与单元测试放在同一个类中，可以使用 `MemberData` 属性代替 `ClassData`。`MemberData` 属性通过一个字符串进行配置，该字符串指定一个静态方法的名称，该方法将提供 `IEnumerable<object[]>`，其中序列中的每个对象数组都是测试方法的一组参数。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;

namespace WorkingWithVisualStudio.Tests {
    public class HomeControllerTests {
        class ModelCompleteFakeRepository : IRepository {
            public IEnumerable<Product> Products { get; set; }
            public void AddProduct(Product p) {
                // 不做任何操作——测试不需要
            }
        }

        [Theory]
        [ClassData(typeof(ProductTestData))]
        public void IndexActionModelIsComplete(Product[] products ) {
            // 准备
            var controller = new HomeController();
            controller.Repository = new ModelCompleteFakeRepository {
                Products = products
            };
            // 执行
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;
            // 断言
            Assert.Equal(controller.Repository.Products, model,
                Comparer.Get((p1, p2) => p1.Name == p2.Name
                    && p1.Price == p2.Price));
        }
    }
}
```

## 清单 7-17. 在测试项目的 `HomeControllerTests.cs` 文件中使用测试数据类

`ClassData` 属性通过测试数据类的类型进行配置，在本例中为 `ProductTestData`。当运行测试时，Xunit.net 会创建 `ProductTestData` 类的新实例，并用它获取测试的测试数据序列。

**注意：** 如果你查看测试资源管理器中的测试列表，会发现 `IndexActionModelIsComplete` 测试只有一个条目，尽管 `ProductTestData` 类提供了两组测试数据。当测试数据对象无法序列化时会发生这种情况，可以通过对测试对象应用 `Serializable` 属性来解决。

## 改进伪造实现

## 隔离组件与模拟框架

有效隔离组件需要伪造类（fake implementations）来提供测试数据或检查组件行为是否符合预期。在之前的示例中，我创建了一个实现 `IRepository` 接口的类。这种方法虽然有效，但会导致为每种测试创建实现类。例如，清单 7-18 展示了一个新增的测试，用于检查 `Index` 操作方法仅调用了一次仓库中的 `Products` 方法。（当担心组件对仓库进行重复查询导致多次数据库查询时，这类测试很常见。）

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
using System;

namespace WorkingWithVisualStudio.Tests {
    public class HomeControllerTests {
        class ModelCompleteFakeRepository : IRepository {
            public IEnumerable<Product> Products { get; set; }
            public void AddProduct(Product p) {
                // do nothing - not required for test
            }
        }

        [Theory]
        [ClassData(typeof(ProductTestData))]
        public void IndexActionModelIsComplete(Product[] products ) {
            // Arrange
            var controller = new HomeController();
            controller.Repository = new ModelCompleteFakeRepository {
                Products = products
            };
            // Act
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;
            // Assert
            Assert.Equal(controller.Repository.Products, model,
                Comparer.Get((p1, p2) => p1.Name == p2.Name
                    && p1.Price == p2.Price));
        }

        class PropertyOnceFakeRepository : IRepository {
            public int PropertyCounter { get; set; } = 0;
            public IEnumerable<Product> Products {
                get {
                    PropertyCounter++;
                    return new[] { new Product { Name = "P1", Price = 100 } };
                }
            }
            public void AddProduct(Product p) {
                // do nothing - not required for test
            }
        }

        [Fact]
        public void RepositoryPropertyCalledOnce() {
            // Arrange
            var repo = new PropertyOnceFakeRepository();
```

## 添加模拟框架

伪造实现并不总是简单的数据源；它们也可以用于评估组件执行工作的方式。在这个例子中，我添加了一个简单的计数器属性，每次读取伪造仓库的`Products`属性时都会递增，并使用`Assert.Equal`方法确保该属性只被调用一次。

像这样创建伪造对象会变得难以控制，而重新掌控局面的最佳方法是使用伪造框架（fakes framework），也称为模拟框架（mocking framework）。（伪造对象和模拟对象之间存在技术差异，但现代测试工具为了易用性模糊了它们之间的界限，因此我将互换使用这些术语。）本章使用的框架是 Moq，如表 7-4 所述。

**表 7-4 Moq 上下文说明**

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | Moq 是一个用于在应用程序中创建组件伪造实现的软件包。 |
| 为什么它有用？ | 模拟框架使创建伪造组件变得更容易，从而隔离应用程序的各个部分进行单元测试。 |
| 如何使用它？ | Moq 使用 lambda 表达式定义伪造组件的功能，并且只需要定义测试所需的功能。 |
| 是否有陷阱或限制？ | 熟悉其语法可能需要一些努力。请参阅[`https://github.com/Moq/moq4`](https://github.com/Moq/moq4)获取文档和示例。 |
| 是否有替代方案？ | 有几种可选的框架，包括 NSubstitute（[`http://nsubstitute.github.io`](http://nsubstitute.github.io)）和 FakeItEasy（[`http://fakeiteasy.github.io`](http://fakeiteasy.github.io)）。所有这些框架都提供类似的功能，选择它们取决于您偏好的语法。 |

要安装 Moq，请在解决方案资源管理器中右键单击`WorkingWithVisualStudio.Tests`项目，然后从弹出菜单中选择管理 NuGet 包。单击浏览并在搜索框中输入`Moq`。从包列表中选择`Moq`，如图 7-8 所示，然后单击安装将包添加到项目。

![A338050_7_En_7_Fig8_HTML.jpg](img/A338050_7_En_7_Fig8_HTML.jpg)

*图 7-8 向单元测试项目添加包*

> **注意**：Moq 包是添加到单元测试项目，而不是应用程序项目。

Visual Studio 安装 Moq 包后，关闭 NuGet 包管理窗口。

## 创建模拟对象

创建模拟对象意味着告诉 Moq 您想要什么类型的对象，配置其行为，并将该对象应用于测试主体。在清单 7-19 中，我使用 Moq 替换了`HomeController`测试中的两个伪造仓库。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
using System;
using Moq;

namespace WorkingWithVisualStudio.Tests {
    public class HomeControllerTests {
        [Theory]
        [ClassData(typeof(ProductTestData))]
        public void IndexActionModelIsComplete(Product[] products ) {
            // Arrange
            var mock = new Mock<IRepository>();
            mock.SetupGet(m => m.Products).Returns(products);
            var controller = new HomeController { Repository = mock.Object };

            // Act
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;

            // Assert
            Assert.Equal(controller.Repository.Products, model,
                Comparer<Product>.Get((p1, p2) => p1.Name == p2.Name
                    && p1.Price == p2.Price));
        }

        [Fact]
        public void RepositoryPropertyCalledOnce() {
            // Arrange
            var mock = new Mock<IRepository>();
            mock.SetupGet(m => m.Products)
                .Returns(new[] { new Product { Name = "P1", Price = 100 } });
            var controller = new HomeController { Repository = mock.Object };

            // Act
            var result = controller.Index();

            // Assert
            mock.VerifyGet(m => m.Products, Times.Once);
        }
    }
}
```

*清单 7-19 在 HomeControllerTests.cs 文件中使用模拟对象*

使用 Moq 让我能够移除`IRepository`接口的伪造实现，并用几行代码替换它们。我不打算详细讨论 Moq 支持的不同功能，但我会解释在示例中使用 Moq 的方式。（有关 Moq 的示例和文档，请参阅[`https://github.com/Moq/moq4`](https://github.com/Moq/moq4)。后续章节在解释如何对不同类型的 MVC 组件进行单元测试时，也会提供示例。）

第一步是创建一个新的`Mock<T>`对象实例，指定应实现的接口，如下所示：

```csharp
...
var mock = new Mock<IRepository>();
...
```

我创建的`Mock<T>`对象将伪造`IRepository`接口。下一步是定义测试所需的功能。与接口的常规类实现不同，模拟对象仅配置测试所需的行为。对于第一个模拟仓库，我需要实现`Products`属性，使其返回通过`ClassData`属性传递给测试方法的`Product`对象集合，如下所示：

```csharp
...
mock.SetupGet(m => m.Products).Returns(products);
...
```

`SetupGet`方法用于实现属性的 getter。该方法的参数是一个 lambda 表达式，指定要实现的属性，在本例中是`Products`。`Returns`方法在`SetupGet`方法的结果上调用，用于指定读取属性值时返回的结果。我对第二个模拟仓库采用了相同的方法，但指定了一个固定值，如下所示：

```csharp
...
mock.SetupGet(m => m.Products)
    .Returns(new[] { new Product { Name = "P1", Price = 100 } });
...
```

`Mock`类定义了一个`Object`属性，该属性返回实现了指定接口并具有已定义行为的对象。在两个单元测试中，我都使用`Object`属性获取仓库来配置控制器，如下所示：

```csharp
...
var controller = new HomeController { Repository = mock.Object };
...
```

# 8. SportsStore：一个真实的应用程序

在前面的章节中，我构建了快速简单的 MVC 应用程序。我描述了 MVC 模式、基本的 C# 特性以及优秀的 MVC 开发者所需的各种工具。现在是时候将所有内容整合起来，构建一个简单但真实的电子商务应用程序了。

我的应用程序名为 `SportsStore`，将遵循各地在线商店的经典方法。我将创建一个在线产品目录，客户可以按类别和页面浏览；一个购物车，用户可以在其中添加和删除产品；以及一个结账页面，客户可以在其中输入送货详细信息。我还将创建一个管理区域，其中包含用于管理目录的创建、读取、更新和删除（CRUD）功能，并且我会保护它，以便只有登录的管理员才能进行更改。

在本章及后续章节中，我的目标是通过创建一个尽可能真实的示例，让您了解真正的 MVC 开发是什么样的。当然，我想专注于 ASP.NET Core MVC，因此我简化了与外部系统（如数据库）的集成，并完全省略了其他系统（如支付处理）。

您可能会觉得我构建所需的基础设施层时进度有点慢，但对 MVC 应用程序的初始投资会带来回报，最终形成可维护、可扩展、结构良好且对单元测试有出色支持的代码。

## 总结

本章重点介绍了单元测试，它可以成为提高代码质量的强大工具。单元测试并非适合每一位开发者，但值得尝试，即使仅用于复杂功能或问题诊断也很有用。我描述了 xUnit.net 测试框架的使用，解释了隔离组件进行测试的重要性，并演示了一些简化单元测试代码的工具和技术。在下一章中，我将开始创建一个更真实的 MVC 应用程序，名为 `SportsStore`。

## 单元测试

我一直在强调 MVC 中单元测试的易用性，以及单元测试如何成为开发过程中重要且有用的一部分。您将在本书的这一部分中看到这一点，因为我将详细说明与关键 MVC 功能相关的单元测试和技术。

我知道这并非普遍观点。如果您不想进行单元测试，我完全理解。为此，当我有纯粹关于测试的内容要说时，我会将其放在像这样的侧边栏中。如果您对单元测试不感兴趣，可以跳过这些部分，`SportsStore` 应用程序仍然可以正常运行。您无需进行任何单元测试即可获得 ASP.NET Core MVC 的技术优势，当然，对测试的支持是采用 ASP.NET Core MVC 的一个关键原因。

我在 `SportsStore` 应用程序中使用的大多数 MVC 功能在本书后面都有专门的章节。我不会在这里重复所有内容，而是只告诉您理解示例应用程序所需的信息，并引导您查阅其他章节以获取深入信息。

我将指出构建应用程序所需的每个步骤，以便您了解 MVC 功能是如何组合在一起的。在创建视图时，您应特别注意。如果您没有仔细遵循示例，可能会得到一些奇怪的结果。

## 入门

如果您计划在阅读本书这一部分时在自己的计算机上编写 `SportsStore` 应用程序，则需要安装 Visual Studio，并确保安装了 LocalDB 选项，这是持久存储数据所必需的。如果您按照第 [2] 章的说明操作，LocalDB 将自动安装。

> **注意**
>
> 如果您只想跟随项目而不必重新创建它，那么您可以从本书的 GitHub 仓库下载 `SportsStore` 项目：[`https://github.com/apress/pro-asp.net-core-mvc-2`](https://github.com/apress/pro-asp.net-core-mvc-2)。当然，您不必跟着做。我已经尽量使屏幕截图和代码清单易于理解，以防您是在火车上、咖啡馆等地方阅读本书。

## 创建 MVC 项目

我将采用与前面章节相同的基本方法，即从一个空项目开始，然后添加我所需的所有配置文件和组件。我首先从 Visual Studio 的“文件”菜单中选择“新建”>“项目”，然后选择“ASP.NET Core Web 应用程序”项目模板，如图 8-1 所示。我将项目名称设置为 `SportsStore`，然后单击“确定”按钮。

![A338050_7_En_8_Fig1_HTML.jpg](img/A338050_7_En_8_Fig1_HTML.jpg)

**图 8-1.** 选择项目类型

我选择了“空”模板，如图 8-2 所示。我确保在对话框窗口顶部的菜单中选择了“.NET Core”和“ASP.NET Core 2.0”，并且“启用 Docker 支持”选项未被选中，然后单击“确定”按钮创建 `SportsStore` 项目。

![A338050_7_En_8_Fig2_HTML.jpg](img/A338050_7_En_8_Fig2_HTML.jpg)

**图 8-2.** 选择项目模板

## 创建文件夹结构

下一步是添加将包含 MVC 应用程序所需组件的文件夹：模型、控制器和视图。对于表 8-1 中描述的每个文件夹，右键单击“解决方案资源管理器”中的 `SportsStore` 项目项，从弹出菜单中选择“添加”>“新建文件夹”，然后设置文件夹名称。稍后还需要其他文件夹，但这些文件夹反映了 MVC 应用程序的主要部分，足以开始使用。

**表 8-1.** `SportsStore` 项目所需的文件夹

| 名称 | 描述 |
| --- | --- |
| `Models` | 此文件夹将包含模型类。 |
| `Controllers` | 此文件夹将包含控制器类。 |
| `Views` | 此文件夹包含与视图相关的所有内容，包括单个 Razor 文件、视图启动文件和视图导入文件。 |

## 配置应用程序

`Startup` 类负责配置 ASP.NET Core 应用程序。清单 8-1 展示了我对 `Startup` 类所做的更改，以启用 MVC 框架和一些对开发有用的相关功能。

> **注意**
> `Startup` 类是 ASP.NET Core 的一个重要特性。我将在第 14 章中详细描述它。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace SportsStore {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
            });
        }
    }
}
```

**清单 8-1.** 在 `SportsStore` 文件夹的 `Startup.cs` 文件中启用功能

我使用的最后一个 Moq 特性是检查 `Products` 属性是否被调用了一次，如下所示：

```csharp
mock.VerifyGet(m => m.Products, Times.Once);
```

`VerifyGet` 方法是 `Mock` 类定义的用于在测试完成后检查模拟对象状态的方法之一。在这种情况下，`VerifyGet` 方法允许我检查 `Products` 属性方法被读取的次数。`Times.Once` 值指定，如果该属性没有被恰好读取一次，`VerifyGet` 方法将抛出异常，这将导致测试失败。（测试中通常使用的 `Assert` 方法通过抛出异常来指示测试失败，这就是为什么在处理模拟对象时，`VerifyGet` 方法可以替代 `Assert` 方法。）

`ConfigureServices` 方法用于设置共享对象，这些对象可以通过依赖注入功能在整个应用程序中使用，我将在第 18 章中描述。我在 `ConfigureServices` 方法中调用的 `AddMvc` 方法是一个扩展方法，用于设置 MVC 应用程序中使用的共享对象。

`Configure` 方法用于设置接收和处理 HTTP 请求的功能。我在 `Configure` 方法中调用的每个方法都是一个扩展方法，用于设置 HTTP 请求处理器，如表 8-2 所述。

**表 8-2.** 在 `Start` 类中调用的初始功能方法

| 方法 | 描述 |
| --- | --- |
| `UseDeveloperExceptionPage()` | 此扩展方法显示应用程序中发生的异常的详细信息，这在开发过程中非常有用。它不应在已部署的应用程序中启用，我在第 12 章部署应用程序时会禁用此功能。 |
| `UseStatusCodePages()` | 此扩展方法向原本没有正文的 HTTP 响应（例如 `404 - Not Found` 响应）添加一条简单消息。 |
| `UseStaticFiles()` | 此扩展方法启用对从 `wwwroot` 文件夹提供静态内容的支持。 |
| `UseMvc()` | 此扩展方法启用 ASP.NET Core MVC。 |

接下来，我需要为 Razor 视图准备应用程序。右键单击 `Views` 文件夹，从弹出菜单中选择 **添加 ➤ 新建项**，然后从 ASP.NET 类别中选择 **MVC 视图导入页** 项，如图 8-3 所示。

![A338050_7_En_8_Fig3_HTML.jpg](img/A338050_7_En_8_Fig3_HTML.jpg)

**图 8-3.** 创建视图导入文件

单击 **添加** 按钮创建 `_ViewImports.cshtml` 文件，并将新文件的内容设置为与清单 8-2 匹配。

```
@using SportsStore.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 8-2. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

`@using` 语句将允许我在视图中使用 `SportsStore.Models` 命名空间中的类型，而无需引用该命名空间。`@addTagHelper` 语句启用内置的标记帮助程序，我稍后将使用它来创建反映 SportsStore 应用程序配置的 HTML 元素。

## 创建单元测试项目

创建单元测试项目需要与第 7 章中描述的相同过程。在解决方案资源管理器中右键单击 `SportsStore` 解决方案项，然后从弹出菜单中选择 **添加 ➤ 新建项目**。选择 **xUnit 测试项目 (.NET Core)** 项目模板，如图 8-4 所示，并将项目名称设置为 `SportsStore.Tests`。单击 **确定** 创建单元测试项目。

![A338050_7_En_8_Fig4_HTML.jpg](img/A338050_7_En_8_Fig4_HTML.jpg)

**图 8-4.** 创建单元测试项目

创建单元测试项目后，在解决方案资源管理器中右键单击 `SportsStore.Tests` 项目，然后从弹出菜单中选择 **编辑 SportsStore.Tests.csproj**。添加清单 8-3 中所示的新元素，以将 `Moq` 包添加到测试项目，并创建对主 `SportsStore` 项目的引用。确保为 `Moq` 包指定清单中显示的版本。

```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Moq" Version="4.7.49" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\SportsStore\SportsStore.csproj" />
  </ItemGroup>

</Project>
```

清单 8-3. 在 `SportsStore.Tests` 文件夹的 `SportsStore.Tests.csproj` 文件中添加包

保存对 `csproj` 文件的更改后，Visual Studio 会将 `Moq` 包下载并安装到单元测试项目中，并创建对主 `SportsStore` 项目的引用，以便可以在测试中使用其包含的类。

## 检查并运行应用程序

应用程序和单元测试项目已创建并配置完毕，可以开始开发。解决方案资源管理器应包含图 8-5 中所示的项。如果您看到不同的项或项不在相同的位置，则会出现问题，因此请花点时间检查所有内容是否都存在且位于正确的位置。

![A338050_7_En_8_Fig5_HTML.jpg](img/A338050_7_En_8_Fig5_HTML.jpg)

**图 8-5.** SportsStore 应用程序和单元测试项目的解决方案资源管理器

如果您从“调试”菜单中选择 **开始调试**（或者如果您更喜欢我在第 6 章中描述的迭代开发风格，则选择 **开始执行(不调试)**），您将看到一个错误页面，如图 8-6 所示。显示错误消息是因为应用程序中目前没有控制器来处理请求，我稍后将解决这个问题。

![A338050_7_En_8_Fig6_HTML.jpg](img/A338050_7_En_8_Fig6_HTML.jpg)

**图 8-6.** 运行 SportsStore 应用程序

## 开始领域模型

所有项目都从领域模型开始，它是 MVC 应用程序的核心。由于这是一个电子商务应用程序，我最需要的模型是产品模型。我向 `Models` 文件夹添加了一个名为 `Product.cs` 的类文件，并用它来定义清单 8-4 中所示的类。

```
namespace SportsStore.Models {

public class Product {

public int ProductID { get; set; }

public string Name { get; set; }

public string Description { get; set; }

public decimal Price { get; set; }

public string Category { get; set; }

}

}
```

清单 8-4. `Models` 文件夹中 `Product.cs` 文件的内容

## 创建仓库

我需要某种从数据库获取 `Product` 对象的方法。正如我在第 3 章中解释的，模型包含从持久化数据存储中存储和检索数据的逻辑。我暂时不担心如何实现数据持久化，但我会开始为其定义接口。我向 `Models` 文件夹添加了一个名为 `IProductRepository.cs` 的新 C# 接口文件，并用它来定义清单 8-5 中所示的接口。

```
using System.Linq;

namespace SportsStore.Models {

public interface IProductRepository {

IQueryable<Product> Products { get; }

}

}
```

清单 8-5. `Models` 文件夹中 `IProductRepository.cs` 文件的内容

### 此接口使用 `IQueryable<T>` 允许调用方获取 `Product` 对象的序列。`IQueryable<T>` 接口派生自更常见的 `IEnumerable<T>` 接口，表示一个可查询的对象集合，例如由数据库管理的对象集合。

依赖于 `IProductRepository` 接口的类可以获取 `Product` 对象，而无需了解这些对象如何存储或实现类将如何交付它们的细节。

### 理解 `IEnumerable<T>` 和 `IQueryable<T>` 接口

`IQueryable<T>` 接口非常有用，因为它允许高效地查询对象集合。在本章稍后部分，我将添加对从数据库中检索 `Product` 对象子集的支持，并且使用 `IQueryable<T>` 接口使我能够使用标准 LINQ 语句仅向数据库请求我需要的对象，而无需知道哪个数据库服务器存储数据或它如何处理查询。如果没有 `IQueryable<T>` 接口，我将不得不从数据库中检索所有 `Product` 对象，然后丢弃我不需要的对象，随着应用程序使用的数据量增加，这将成为一项昂贵的操作。正因如此，在数据库仓库接口和类中通常使用 `IQueryable<T>` 接口而不是 `IEnumerable<T>`。

但是，使用 `IQueryable<T>` 接口时必须小心，因为每次枚举对象集合时，都会重新评估查询，这意味着会向数据库发送一个新查询。这可能会削弱使用 `IQueryable<T>` 带来的效率提升。在这种情况下，你可以使用 `ToList` 或 `ToArray` 扩展方法将 `IQueryable<T>` 转换为更可预测的形式。

### 创建假仓库

现在我已经定义了一个接口，可以实现持久化机制并将其连接到数据库，但我想先添加应用程序的其他部分。为此，我将创建一个 `IProductRepository` 接口的假实现，它将暂时替代，直到我回到数据存储的主题。为了创建假仓库，我在 `Models` 文件夹中添加了一个名为 `FakeProductRepository.cs` 的类文件，并使用它来定义清单 8-6 中所示的类。

```csharp
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.Models {
    public class FakeProductRepository : IProductRepository {
        public IQueryable<Product> Products => new List<Product> {
            new Product { Name = "Football", Price = 25 },
            new Product { Name = "Surf board", Price = 179 },
            new Product { Name = "Running shoes", Price = 95 }
        }.AsQueryable();
    }
}
```

清单 8-6. `Models` 文件夹中 `FakeProductRepository.cs` 文件的内容

`FakeProductRepository` 类通过返回一个固定的 `Product` 对象集合作为 `Products` 属性的值来实现 `IProductRepository` 接口。`AsQueryable` 方法用于将固定的对象集合转换为 `IQueryable<Product>`，这是实现 `IProductRepository` 接口所必需的，并允许我创建一个兼容的假仓库，而无需处理真实的查询。

### 注册仓库服务

MVC 强调使用松散耦合的组件，这意味着你可以在应用程序的一个部分进行更改，而无需在其他地方进行相应的更改。这种方法将应用程序的各个部分归类为服务，这些服务提供应用程序其他部分使用的功能。提供服务的类可以被更改或替换，而无需更改使用它的类。我将在第 18 章中深入解释这一点，但对于 SportsStore 应用程序，我想创建一个仓库服务，它允许控制器获取实现 `IProductRepository` 接口的对象，而无需知道正在使用哪个类。这将使我能够使用上一节中创建的简单 `FakeProductRepository` 类开始开发应用程序，然后稍后将其替换为真正的仓库，而无需更改所有需要访问仓库的类。服务在 `Startup` 类的 `ConfigureServices` 方法中注册，在清单 8-7 中，我为仓库定义了一个新服务。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using SportsStore.Models;

namespace SportsStore {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IProductRepository, FakeProductRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
            });
        }
    }
}
```

清单 8-7. 在 `SportsStore` 文件夹的 `Startup.cs` 文件中创建仓库服务

我添加到 `ConfigureServices` 方法的语句告诉 ASP.NET Core，当组件（例如控制器）需要 `IProductRepository` 接口的实现时，它应该接收一个 `FakeProductRepository` 类的实例。`AddTransient` 方法指定每次需要 `IProductRepository` 接口时，都应创建一个新的 `FakeProductRepository` 对象。如果目前这看起来不太合理，请不要担心；你很快就会看到它如何融入应用程序，我将在第 18 章中详细解释正在发生的事情。

## 显示产品列表

我可以花掉本章剩余的时间来构建领域模型和仓库，而完全不触及应用程序的其他部分。不过，我认为你会觉得那样很无聊，所以我将转换思路，开始认真使用 MVC，并在需要时再回来添加模型和仓库功能。

在本节中，我将创建一个控制器和一个操作方法，它们可以显示仓库中产品的详细信息。目前，这仅针对假仓库中的数据，但我稍后会解决这个问题。我还将设置一个初始路由配置，以便 MVC 知道如何将对应用程序的请求映射到我创建的控制器。

### 使用 Visual Studio MVC 脚手架

在本书中，我通过右键单击解决方案资源管理器中的文件夹，从弹出菜单中选择“添加”>“新建项”，然后从“添加新项”窗口中选择一个项模板来创建 MVC 控制器和视图。还有一种替代方法，称为脚手架，其中 Visual Studio 在“添加”菜单中提供专门用于创建控制器和视图的项。当你选择这些菜单项时，系统会提示你为要创建的组件选择一个场景，例如具有读/写操作的控制器或包含将用于创建特定模型对象的表单的视图。

我并未使用本书中的脚手架。脚手架生成的代码和标记过于通用，几乎毫无用处，同时其支持的场景范围狭窄，无法解决常见的开发问题。我在本书中的目标不仅是确保你了解如何创建 MVC 应用程序，还要解释一切在幕后是如何运作的，而当创建组件的责任被交给脚手架时，这一点就更难实现了。

话虽如此，这是另一种情况，你的开发风格可能与我不同，你可能会发现自己更喜欢在自己的项目中使用脚手架。这完全合理，尽管我建议你花时间理解脚手架的作用，这样如果得不到预期的结果，你就知道该去哪里查找问题。

### 添加控制器

为了在应用程序中创建第一个控制器，我在 `Controllers` 文件夹中添加了一个名为 `ProductController.cs` 的类文件，并定义了清单 8-8 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;

        public ProductController(IProductRepository repo) {
            repository = repo;
        }
    }
}
```

清单 8-8.

Controllers 文件夹中 ProductController.cs 文件的内容

当 MVC 需要创建 `ProductController` 类的新实例来处理 HTTP 请求时，它会检查构造函数，发现需要一个实现 `IProductRepository` 接口的对象。为了确定应使用哪个实现类，MVC 会查阅 `Startup` 类中的配置，该配置告诉它应使用 `FakeRepository`，并且每次都应创建一个新实例。MVC 会创建一个新的 `FakeRepository` 对象，并用它来调用 `ProductController` 构造函数，以创建将处理 HTTP 请求的控制器对象。

这被称为依赖注入，其方法允许 `ProductController` 构造函数通过 `IProductRepository` 接口访问应用程序的存储库，而无需知道已配置了哪个实现类。稍后，我将用真实的存储库替换这个假的存储库，而依赖注入意味着控制器无需更改即可继续工作。

**注意**

有些开发者不喜欢依赖注入，认为它使应用程序变得更复杂。这不是我的观点，但如果你是依赖注入的新手，那么我建议你等到读完第 18 章后再做决定。

接下来，我添加了一个名为 `List` 的操作方法，它将渲染一个视图，显示存储库中产品的完整列表，如清单 8-9 所示。

清单 8-9.

在 Controllers 文件夹的 ProductController.cs 文件中添加操作方法

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;

        public ProductController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult List() => View(repository.Products);
    }
}
```

像这样调用 `View` 方法（不指定视图名称）会告诉 MVC 为该操作方法渲染默认视图。将存储库中的 `Product` 对象集合传递给 `View` 方法，为框架提供了数据，用于在强类型视图中填充 `Model` 对象。

### 添加并配置视图

我需要创建一个视图来向用户呈现内容，但需要一些准备步骤，这些步骤将使编写视图更简单。第一步是创建一个共享布局，该布局将定义将包含在所有发送给客户端的 HTML 响应中的公共内容。共享布局是确保视图一致并包含重要的 JavaScript 文件和 CSS 样式表的有用方法，我在第 5 章中解释了它们的工作原理。

我创建了 `Views/Shared` 文件夹，并向其中添加了一个名为 `_Layout.cshtml` 的新 MVC 视图布局页面，这是 Visual Studio 分配给此项目类型的默认名称。清单 8-10 显示了 `_Layout.cshtml` 文件。我对默认内容做了一处更改，即将 `title` 元素的内容设置为 `SportsStore`。

清单 8-10.

Views/Shared 文件夹中 _Layout.cshtml 文件的内容

```html
<html>
<head>
    <title>SportsStore</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

接下来，我需要配置应用程序，以便默认应用 `_Layout.cshtml` 文件。这是通过向 `Views` 文件夹添加一个名为 `_ViewStart.cshtml` 的 MVC 视图起始页文件来完成的。Visual Studio 添加的默认内容（如清单 8-11 所示）选择了一个名为 `_Layout.cshtml` 的布局，该布局对应于清单 8-10 中所示的文件。

清单 8-11.

Views 文件夹中 _ViewStart.cshtml 文件的内容

```csharp
@{
    Layout = "_Layout";
}
```

现在我需要添加当使用 `List` 操作方法处理请求时将显示的视图。我创建了 `Views/Product` 文件夹，并向其中添加了一个名为 `List.cshtml` 的 Razor 视图文件。然后我添加了清单 8-12 中所示的标记。

清单 8-12.

Views/Product 文件夹中 List.cshtml 文件的内容

```html
@model IEnumerable<Product>

@foreach (var p in Model) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

文件顶部的 `@model` 表达式指定视图将从操作方法接收一系列 `Product` 对象作为其模型数据。我使用 `@foreach` 表达式遍历序列，并为接收到的每个 `Product` 对象生成一组简单的 HTML 元素。

该视图不知道 `Product` 对象来自何处、如何获取，也不知道它们是否代表了应用程序已知的所有产品。相反，视图只处理如何使用 HTML 元素显示每个 `Product` 的详细信息，这与我在第 3 章中描述的关注点分离原则是一致的。

**提示**

我使用 `ToString("c")` 方法将 `Price` 属性转换为字符串，该方法会根据服务器上生效的区域设置将数值渲染为货币格式。例如，如果服务器设置为 `en-US`，那么 `(1002.3).ToString("c")` 将返回 `$1,002.30`；但如果服务器设置为 `en-GB`，则相同的方法将返回 `£1,002.30`。

### 设置默认路由

我需要告诉 MVC，它应将到达应用程序根 URL（`http://mysite/`）的请求发送到 `ProductController` 类中的 `List` 操作方法。我通过编辑 `Startup` 类中设置处理 HTTP 请求的 MVC 类的语句来实现这一点，如清单 8-13 所示。

清单 8-13.

在 Startup 类中配置 MVC 路由

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using SportsStore.Models;

namespace SportsStore {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IProductRepository, FakeRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Product}/{action=List}/{id?}");
            });
        }
    }
}
```

清单 8-13. 在 `SportsStore` 文件夹的 `Startup.cs` 文件中更改默认路由

`Startup` 类的 `Configure` 方法用于设置请求管道，该管道由一系列类（称为中间件）组成，这些类将检查 HTTP 请求并生成响应。`UseMvc` 方法设置 MVC 中间件，其中一个配置选项是将 URL 映射到控制器和操作方法的方案。我将在第 15 章和第 16 章中详细描述路由系统，但清单 8-13 中的更改告诉 MVC，除非请求 URL 另有指定，否则将请求发送到 `Product` 控制器的 `List` 操作方法。

**提示**

请注意，我在清单 8-13 中将控制器名称设置为 `Product`，而不是类名 `ProductController`。这是 MVC 命名约定的一部分，其中控制器类名通常以 `Controller` 结尾，但在引用类时省略名称的这一部分。我将在第 31 章中解释命名约定及其影响。

### 运行应用程序

所有基础工作都已就绪。我有一个带有操作方法的控制器，当请求应用程序的默认 URL 时，MVC 将使用该控制器。MVC 将创建 `FakeRepository` 类的实例，并使用它创建一个新的控制器对象来处理请求。假存储库将为控制器提供一些简单的测试数据，其操作方法将这些数据传递给 Razor 视图，以便发送到浏览器的 HTML 响应将包含每个 `Product` 对象的详细信息。在生成 HTML 响应时，MVC 将把操作方法选择的视图中的数据与共享布局中的内容结合起来，生成一个完整的 HTML 文档，浏览器可以解析并显示该文档。您可以通过启动应用程序来查看结果，如图 8-7 所示。

这是 ASP.NET Core MVC 的典型开发模式。最初需要投入时间进行设置，然后应用程序的基本功能就会快速组合在一起。

![A338050_7_En_8_Fig7_HTML.jpg](img/A338050_7_En_8_Fig7_HTML.jpg)

图 8-7. 查看基本应用程序功能

### 准备数据库

我可以显示一个包含产品详细信息的简单视图，但它使用的是假存储库中包含的测试数据。在我能够使用真实数据实现真实存储库之前，我需要设置一个数据库并用一些数据填充它。

我将使用 SQL Server 作为数据库，并使用 Entity Framework Core（EF Core）访问数据库，这是 Microsoft .NET 对象关系映射（ORM）框架。ORM 框架通过常规的 C# 对象呈现关系数据库的表、列和行。

**注意**

这是一个您可以从多种工具和技术中进行选择的领域。不仅有可用的不同关系数据库，您还可以使用对象存储、文档存储和一些深奥的替代方案。还有其他 .NET ORM 框架，每个框架都采用略有不同的方法；这些变体可能更适合您的项目。

我使用 Entity Framework Core 有几个原因：它易于使用，与 LINQ 的集成是一流的（我喜欢使用 LINQ），并且它与 ASP.NET Core MVC 配合得很好。早期版本有些时好时坏，但当前版本优雅且功能丰富。

SQL Server 的一个不错的功能是 LocalDB，它是专门为开发人员设计的、无需管理的基本 SQL Server 功能实现。使用此功能，我可以在构建项目时跳过设置数据库的过程，稍后再部署到完整的 SQL Server 实例。大多数 MVC 应用程序都部署到由专业管理员管理的托管环境中，因此 LocalDB 功能意味着数据库配置可以留给 DBA 处理，而开发人员可以继续编码。

**提示**

如果您在安装 Visual Studio 时没有选择 LocalDB，那么现在需要这样做。可以通过 Visual Studio 安装程序的“单个组件”部分选择它。如果您按照第 2 章中的说明操作，那么 LocalDB 功能应该已安装并可以使用。

#### 安装 Entity Framework Core 工具包

当 Visual Studio 创建项目时，默认会将主要的 Entity Framework Core 功能添加到项目中。还需要一个额外的 NuGet 包来提供命令行工具，这些工具用于创建准备数据库以存储应用程序数据的类，称为迁移。

要将包添加到项目，请在解决方案资源管理器中右键单击 `SportsStore` 项目项，从弹出窗口中选择“编辑 `SportsStore.csproj`”，并对文件进行清单 8-14 中所示的更改。请注意使用清单中指定的版本，并注意该包是使用 `DotNetCliToolReference` 元素添加的，而不是用于现有包的 `PackageReference` 元素。

**注意**

您必须通过编辑文件来安装此包。无法使用 NuGet 包管理器或 `dotnet` 命令行工具添加此类型的包。

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.0" />
  </ItemGroup>
</Project>
```

清单 8-14. 在 `SportsStore` 文件夹的 `SportsStore.csproj` 文件中添加包

保存文件后，Visual Studio 将下载并安装 Entity Framework Core 命令行工具，并将其添加到项目中。

#### 创建数据库类

数据库上下文类是应用程序与 Entity Framework Core 之间的桥梁，并使用模型对象提供对应用程序数据的访问。为了创建 SportsStore 应用程序的数据库上下文类，我在 `Models` 文件夹中添加了一个名为 `ApplicationDbContext.cs` 的类文件，并定义了清单 8-15 中所示的类。

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;
using Microsoft.Extensions.DependencyInjection;

namespace SportsStore.Models {
    public class ApplicationDbContext : DbContext {
        public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
            : base(options) { }

        public DbSet<Product> Products { get; set; }
    }
}
```

清单 8-15. `Models` 文件夹中 `ApplicationDbContext.cs` 文件的内容

`DbContext` 基类提供了对 Entity Framework Core 底层功能的访问，`Products` 属性将提供对数据库中 `Product` 对象的访问。`ApplicationDbContext` 类派生自 `DbContext`，并添加了用于读写应用程序数据的属性。目前只有一个属性，它将提供对 `Product` 对象的访问。

#### 创建仓库类

目前看来可能并不明显，但设置数据库所需的大部分工作已经完成。下一步是创建一个实现 `IProductRepository` 接口并使用 Entity Framework Core 获取数据的类。我在 `Models` 文件夹中添加了一个名为 `EFProductRepository.cs` 的类文件，并用它来定义清单 8-16 中所示的仓库类。

```csharp
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.Models {
    public class EFProductRepository : IProductRepository {
        private ApplicationDbContext context;

        public EFProductRepository(ApplicationDbContext ctx) {
            context = ctx;
        }

        public IQueryable<Product> Products => context.Products;
    }
}
```

# 清单 8-16：`Models`文件夹中`EFProductRepository.cs`文件的内容

随着我为应用程序添加功能，我也会添加相应的功能，但目前，仓库实现只是将`IProductRepository`接口定义的`Products`属性映射到`ApplicationDbContext`类定义的`Products`属性上。上下文类中的`Products`属性返回一个`DbSet<Product>`对象，该对象实现了`IQueryable<T>`接口，使得在使用 Entity Framework Core 时很容易实现`IProductRepository`接口。这确保了数据库查询将只检索所需的对象，正如本章前面所解释的那样。

## 定义连接字符串

连接字符串指定了数据库的位置和名称，并提供了应用程序应如何连接到数据库服务器的配置设置。连接字符串存储在一个名为`appsettings.json`的 JSON 文件中，该文件是我使用“添加新项”窗口的“常规”部分中的“ASP.NET 配置文件项”模板在 SportsStore 项目中创建的。

Visual Studio 在创建`appsettings.json`文件时会添加一个占位符连接字符串，我在清单 8-17 中替换了它。

提示：连接字符串必须表示为连续的一行，这在 Visual Studio 编辑器中没问题，但不适合打印页面，这也解释了清单 8-17 中格式别扭的原因。在你自己的项目中定义连接字符串时，请确保`ConnectionString`项的值在一行内。

```json
{
  "Data": {
    "SportStoreProducts": {
      "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=SportsStore;Trusted_Connection=True;MultipleActiveResultSets=true"
    }
  }
}
```

清单 8-17：编辑 SportsStore 文件夹中`appsettings.json`文件中的连接字符串

在配置文件的`Data`部分中，我将连接字符串的名称设置为`SportsStoreProducts`。`ConnectionString`项的值指定了应对名为`SportsStore`的数据库使用 LocalDB 功能。

## 配置应用程序

接下来的步骤是读取连接字符串并配置应用程序以使用它连接到数据库。清单 8-18 显示了对`Startup`类所需的更改，以接收`appsettings.json`文件中包含的配置数据的详细信息，并使用它来配置 Entity Framework Core。（读取 JSON 文件的工作由`Program`类处理，我将在第 14 章中描述。）

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;

namespace SportsStore {
    public class Startup {
        public Startup(IConfiguration configuration) =>
            Configuration = configuration;

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services) {
            services.AddDbContext<ApplicationDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreProducts:ConnectionString"]));
            services.AddTransient<IProductRepository, EFProductRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Product}/{action=List}/{id?}");
            });
        }
    }
}
```

清单 8-18：在 SportsStore 文件夹的`Startup.cs`文件中配置应用程序

我添加到`Startup`类的构造函数接收从`appsettings.json`文件加载的配置数据，该数据通过一个实现`IConfiguration`接口的对象呈现。构造函数将`IConfiguration`对象分配给一个名为`Configuration`的属性，以便`Startup`类的其余部分可以使用它。

我将在第 14 章中解释如何读取和访问配置数据。对于 SportsStore 应用程序，我在`ConfigureServices`方法中添加了一系列方法调用来设置 Entity Framework Core。

```csharp
...
services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(Configuration["Data:SportStoreProducts:ConnectionString"]));
...
```

`AddDbContext`扩展方法为我在清单 8-15 中创建的数据库上下文类设置 Entity Framework Core 提供的服务。正如我在第 14 章中解释的，`Startup`类中使用的许多方法允许使用选项参数来配置服务和中间件功能。`AddDbContext`方法的参数是一个 lambda 表达式，它接收一个选项对象，该对象为上下文类配置数据库。在这种情况下，我使用`UseSqlServer`方法配置了数据库，并指定了从`Configuration`属性获取的连接字符串。

我在`Startup`类中做的下一个更改是用真实的仓库替换了假的仓库，如下所示：

```csharp
...
services.AddTransient<IProductRepository, EFProductRepository>();
...
```

应用程序中使用`IProductRepository`接口的组件（目前只是`Product`控制器）在创建时将收到一个`EFProductRepository`对象，这将使它们能够访问数据库中的数据。我将在第 18 章中详细解释这是如何工作的，但其效果是，无需更改`ProductController`类，假数据将被无缝替换为数据库中的真实数据。

### 禁用范围验证

使用 Entity Framework Core 需要对依赖注入功能进行配置更改，我将在第 18 章中描述。`Program`类负责在将控制权交给`Startup`类之前启动和配置 ASP.NET Core，清单 8-19 显示了所需的更改。如果不进行此更改，在下一节尝试创建数据库架构时将抛出异常。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;

namespace SportsStore {
    public class Program {
        public static void Main(string[] args) {
            BuildWebHost(args).Run();
        }

        public static IWebHost BuildWebHost(string[] args) =>
            WebHost.CreateDefaultBuilder(args)
                .UseStartup<Startup>()
```

```markdown
### 在 SportsStore 文件夹的 Program.cs 文件中准备 Entity Framework Core

```csharp
.UseDefaultServiceProvider(options =>
    options.ValidateScopes = false)
.Build();
```

我在第 14 章详细解释了 ASP.NET Core 的配置方式，但此处是 SportsStore 应用对 `Program` 类所做的唯一修改。

### 创建数据库迁移

Entity Framework Core 能够通过一项名为“迁移”的功能，利用模型类生成数据库架构。当你准备迁移时，EF Core 会创建一个 C# 类，其中包含准备数据库所需的 SQL 命令。如果需要修改模型类，则可以创建一个新的迁移，其中包含反映这些更改所需的 SQL 命令。这样，你无需手动编写和测试 SQL 命令，只需专注于应用程序中的 C# 模型类即可。

Entity Framework Core 命令通过命令行执行。打开一个新的命令提示符或 PowerShell 窗口，导航到 SportsStore 项目文件夹（包含 `Startup.cs` 和 `appsettings.json` 文件的文件夹），然后运行以下命令来创建迁移类，以便为数据库的首次使用做好准备：

```
dotnet ef migrations add Initial
```

此命令完成后，你将在 Visual Studio 解决方案资源管理器窗口中看到一个 `Migrations` 文件夹。这是 Entity Framework Core 存储其迁移类的地方。其中一个文件名将是一个时间戳后跟 `_Initial.cs`，该类将用于创建数据库的初始架构。如果检查此文件的内容，可以看到 `Product` 模型类是如何用于创建架构的。

#### 关于 Add-Migration 和 Update-Database 命令呢？

如果你是一位经验丰富的 Entity Framework 开发者，你可能习惯于使用 `Add-Migration` 命令创建数据库迁移，并使用 `Update-Database` 命令将其应用到数据库。

随着 .NET Core 的引入，Entity Framework Core 添加了集成到 `dotnet` 命令行工具中的命令，这些命令使用了列表 8-14 中添加到项目的 `Microsoft.EntityFrameworkCore.Tools.DotNet` 包。这些是我在本章中使用的命令，因为它们与其他 .NET 命令一致，并且可以在任何命令提示符或 PowerShell 窗口中使用，这与 `Add-Migration` 和 `Update-Database` 命令不同，后者只能在特定的 Visual Studio 窗口中工作。

### 创建种子数据

为了填充数据库并提供一些示例数据，我在 `Models` 文件夹中添加了一个名为 `SeedData.cs` 的类文件，并定义了列表 8-20 中所示的类。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.EntityFrameworkCore;

namespace SportsStore.Models {
    public static class SeedData {
        public static void EnsurePopulated(IApplicationBuilder app) {
            ApplicationDbContext context = app.ApplicationServices
                .GetRequiredService<ApplicationDbContext>();
            context.Database.Migrate();
            if (!context.Products.Any()) {
                context.Products.AddRange(
                    new Product {
                        Name = "Kayak", Description = "A boat for one person",
                        Category = "Watersports", Price = 275 },
                    new Product {
                        Name = "Lifejacket",
                        Description = "Protective and fashionable",
                        Category = "Watersports", Price = 48.95m },
                    new Product {
                        Name = "Soccer Ball",
                        Description = "FIFA-approved size and weight",
                        Category = "Soccer", Price = 19.50m },
                    new Product {
                        Name = "Corner Flags",
                        Description = "Give your playing field a professional touch",
                        Category = "Soccer", Price = 34.95m },
                    new Product {
                        Name = "Stadium",
                        Description = "Flat-packed 35,000-seat stadium",
                        Category = "Soccer", Price = 79500 },
                    new Product {
                        Name = "Thinking Cap",
                        Description = "Improve brain efficiency by 75%",
                        Category = "Chess", Price = 16 },
                    new Product {
                        Name = "Unsteady Chair",
                        Description = "Secretly give your opponent a disadvantage",
                        Category = "Chess", Price = 29.95m },
                    new Product {
                        Name = "Human Chess Board",
                        Description = "A fun game for the family",
                        Category = "Chess", Price = 75 },
                    new Product {
                        Name = "Bling-Bling King",
                        Description = "Gold-plated, diamond-studded King",
                        Category = "Chess", Price = 1200
                    }
                );
                context.SaveChanges();
            }
```

}

}

}

```
*列表 8-20. Models 文件夹中 SeedData.cs 文件的内容*

静态方法 `EnsurePopulated` 接收一个 `IApplicationBuilder` 参数，该接口用于 `Startup` 类的 `Configure` 方法中注册处理 HTTP 请求的中间件组件，我将在此处确保数据库包含内容。

`EnsurePopulated` 方法通过 `IApplicationBuilder` 接口获取一个 `ApplicationDbContext` 对象，并调用 `Database.Migrate` 方法以确保迁移已应用，这意味着数据库将被创建并准备好，以便存储 `Product` 对象。接下来，检查数据库中 `Product` 对象的数量。如果数据库中没有对象，则使用 `AddRange` 方法通过一组 `Product` 对象填充数据库，然后使用 `SaveChanges` 方法写入数据库。

最后的更改是在应用程序启动时播种数据库，我通过在 `Startup` 类中添加对 `EnsurePopulated` 方法的调用来实现，如列表 8-21 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;

namespace SportsStore {
    public class Startup {
        public Startup(IConfiguration configuration) =>
            Configuration = configuration;

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services) {
            services.AddDbContext<ApplicationDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreProducts:ConnectionString"]));
            services.AddTransient<IProductRepository, EFProductRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Product}/{action=List}/{id?}");
            });
            SeedData.EnsurePopulated(app);
        }
    }
}
```
*列表 8-21. 在 SportsStore 文件夹的 Startup.cs 文件中播种数据库*

启动应用程序，数据库将被创建、填充并用于为应用程序提供数据。（请耐心等待，数据库的创建可能需要一些时间）。

当浏览器请求应用程序的默认 URL 时，应用程序配置会告知 MVC 需要创建一个 `Product` 控制器来处理该请求。创建新的 `Product` 控制器意味着调用 `ProductController` 构造函数，该构造函数需要一个实现 `IProductRepository` 接口的对象，而新的配置会告知 MVC 应创建并使用一个 `EFProductRepository` 对象。`EFProductRepository` 对象利用 Entity Framework Core 的功能从 SQL Server 加载数据，并将其转换为 `Product` 对象。所有这些对 `ProductController` 类都是透明的，它只接收一个实现 `IProductRepository` 接口的对象，并处理该对象提供的数据。最终结果是浏览器窗口显示数据库中的示例数据，如图 8-8 所示。

![A338050_7_En_8_Fig8_HTML.jpg](img/A338050_7_En_8_Fig8_HTML.jpg)

图 8-8. 使用数据库仓库

这种让 Entity Framework Core 将 SQL Server 数据库呈现为一系列模型对象的方法简单易用，并且使我能够将注意力集中在 ASP.NET Core MVC 上。我跳过了 EF Core 运作方式的大量细节以及众多可用的配置选项。我非常喜欢 Entity Framework Core，并建议您花些时间深入了解它。一个很好的起点是 Entity Framework Core 的微软网站（`http://ef.readthedocs.io`），或者我即将由 Apress 出版的关于 Entity Framework Core 的新书。

## 添加分页

从图 8-8 中可以看到，`List.cshtml` 视图将数据库中的所有产品显示在一个页面上。在本节中，我将添加对分页的支持，以便视图每页显示较少的产品，并且用户可以在页面之间移动以查看整个目录。为此，我将在 `Product` 控制器的 `List` 方法中添加一个参数，如清单 8-22 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

        public ProductController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult List(int productPage = 1)
            => View(repository.Products
                .OrderBy(p => p.ProductID)
                .Skip((productPage - 1) * PageSize)
                .Take(PageSize));
    }
}
```

清单 8-22. 在 Controllers 文件夹的 ProductController.cs 文件中添加分页

`PageSize` 字段指定我希望每页显示四个产品。我为 `List` 方法添加了一个可选参数，这意味着如果我调用该方法时不带参数（`List()`），则调用会被视为我已提供参数定义中指定的值（`List(1)`）。其效果是，当 MVC 不带参数调用该操作方法时，它会显示第一页产品。在操作方法的主体中，我获取 `Product` 对象，按主键排序，跳过当前页开始之前的产品，并获取 `PageSize` 字段指定数量的产品。

### 单元测试：分页

我可以通过创建一个模拟仓库，将其注入到 `ProductController` 类的构造函数中，然后调用 `List` 方法请求特定页面来对分页功能进行单元测试。然后，我可以将获得的 `Product` 对象与模拟实现中测试数据的预期结果进行比较。有关如何设置单元测试的详细信息，请参见第 7 章。以下是我为此目的创建的单元测试，位于一个名为 `ProductControllerTests.cs` 的类文件中，该文件已添加到 `SportsStore.Tests` 项目中：

```
using System.Collections.Generic;
using System.Linq;
using Moq;
using SportsStore.Controllers;
using SportsStore.Models;
using Xunit;
namespace SportsStore.Tests {
public class ProductControllerTests {
[Fact]
public void Can_Paginate() {
// Arrange
Mock mock = new Mock();
mock.Setup(m => m.Products).Returns((new Product[] {
new Product {ProductID = 1, Name = "P1"},
new Product {ProductID = 2, Name = "P2"},
new Product {ProductID = 3, Name = "P3"},
new Product {ProductID = 4, Name = "P4"},
new Product {ProductID = 5, Name = "P5"}
}).AsQueryable());
ProductController controller = new ProductController(mock.Object);
controller.PageSize = 3;
// Act
IEnumerable result =
controller.List(2).ViewData.Model as IEnumerable;
// Assert
Product[] prodArray = result.ToArray();
Assert.True(prodArray.Length == 2);
Assert.Equal("P4", prodArray[0].Name);
Assert.Equal("P5", prodArray[1].Name);
}
}
}
```

从操作方法获取返回的数据有点麻烦。结果是一个`ViewResult`对象，我必须将其`ViewData.Model`属性的值转换为预期的数据类型。我将在第 17 章中解释操作方法可以返回的不同结果类型以及如何处理它们。

## 显示页面链接

如果您运行应用程序，您会看到页面上现在显示四个项目。如果您想查看另一页，可以在 URL 末尾附加查询字符串参数，如下所示：

```
http://localhost:5000/?productPage=2
```

您需要更改 URL 的端口部分，以匹配分配给项目的端口。使用这些查询字符串，您可以浏览产品目录。

客户无法知道这些查询字符串参数的存在，即使知道，他们也不会愿意以这种方式导航。相反，我需要在每个产品列表的底部渲染一些页面链接，以便客户可以在页面之间导航。为此，我将创建一个标签助手，用于生成所需链接的 HTML 标记。

### 添加视图模型

为了支持标签助手，我将向视图传递关于可用页数、当前页以及仓库中产品总数的信息。最简单的方法是创建一个视图模型类，该类专门用于在控制器和视图之间传递数据。我在`SportsStore`项目中创建了一个`Models/ViewModels`文件夹，并向其中添加了一个名为`PagingInfo.cs`的类文件，定义如清单 8-23 所示。

```
using System;
namespace SportsStore.Models.ViewModels {
public class PagingInfo {
public int TotalItems { get; set; }
public int ItemsPerPage { get; set; }
public int CurrentPage { get; set; }
public int TotalPages =>
(int)Math.Ceiling((decimal)TotalItems / ItemsPerPage);
}
}
```

清单 8-23. `Models/ViewModels` 文件夹中 `PagingInfo.cs` 文件的内容

### 添加标签助手类

现在我已经有了视图模型，就可以创建标签助手类了。我在`SportsStore`项目中创建了`Infrastructure`文件夹，并在其中添加了一个名为`PageLinkTagHelper.cs`的类文件，用于定义清单 8-24 所示的类。标签助手是 ASP.NET Core MVC 的重要组成部分，我将在第 23、24 和 25 章中解释它们的工作原理以及如何创建它们。

提示

`Infrastructure`文件夹用于存放为应用程序提供基础功能但与应用程序领域无关的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;
using SportsStore.Models.ViewModels;
namespace SportsStore.Infrastructure {
[HtmlTargetElement("div", Attributes = "page-model")]
public class PageLinkTagHelper : TagHelper {
private IUrlHelperFactory urlHelperFactory;
public PageLinkTagHelper(IUrlHelperFactory helperFactory) {
urlHelperFactory = helperFactory;
}
[ViewContext]
[HtmlAttributeNotBound]
public ViewContext ViewContext { get; set; }
public PagingInfo PageModel { get; set; }
public string PageAction { get; set; }
public override void Process(TagHelperContext context,
TagHelperOutput output) {
IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContext);
TagBuilder result = new TagBuilder("div");
for (int i = 1; i <= PageModel.TotalPages; i++) {
TagBuilder tag = new TagBuilder("a");
tag.Attributes["href"] = urlHelper.Action(PageAction,
new { productPage = i });
tag.InnerHtml.Append(i.ToString());
result.InnerHtml.AppendHtml(tag);
}
output.Content.AppendHtml(result.InnerHtml);
}
}
}
```

清单 8-24：`Infrastructure` 文件夹中 `PageLinkTagHelper.cs` 文件的内容

这个标签助手用与产品页面对应的`a`元素填充`div`元素。我不打算现在详细讨论标签助手；只需知道它们是在视图中引入 C#逻辑最有用的方法之一就足够了。标签助手的代码可能看起来有些复杂，因为 C#和 HTML 不容易混合使用。但是，使用标签助手比在视图中包含 C#代码块更可取，因为标签助手可以轻松地进行单元测试。

大多数 MVC 组件（如控制器和视图）都是自动发现的，但标签助手必须注册。在清单 8-25 中，我在`Views`文件夹的`_ViewImports.cshtml`文件中添加了一条语句，告诉 MVC 在`SportsStore.Infrastructure`命名空间中查找标签助手类。我还添加了一个`@using`表达式，以便在视图中引用视图模型类时无需使用命名空间限定其名称。

```csharp
@using SportsStore.Models
@using SportsStore.Models.ViewModels
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper SportsStore.Infrastructure.*, SportsStore
```

清单 8-25：在 `Views/Shared` 文件夹的 `_ViewImports.cshtml` 文件中注册标签助手

单元测试：创建页面链接

# 测试 `PageLinkTagHelper` 标签助手

为了测试 `PageLinkTagHelper` 标签助手类，我使用测试数据调用 `Process` 方法，并提供一个 `TagHelperOutput` 对象来检查生成的 HTML，如下所示。我在 `SportsStore.Tests` 项目的一个新 `PageLinkTagHelperTests.cs` 文件中定义了这些内容：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Razor.TagHelpers;
using Moq;
using SportsStore.Infrastructure;
using SportsStore.Models.ViewModels;
using Xunit;
namespace SportsStore.Tests {
public class PageLinkTagHelperTests {
[Fact]
public void Can_Generate_Page_Links() {
// Arrange
var urlHelper = new Mock<IUrlHelper>();
urlHelper.SetupSequence(x => x.Action(It.IsAny<UrlActionContext>()))
.Returns("Test/Page1")
.Returns("Test/Page2")
.Returns("Test/Page3");
var urlHelperFactory = new Mock<IUrlHelperFactory>();
urlHelperFactory.Setup(f =>
f.GetUrlHelper(It.IsAny<ActionContext>()))
.Returns(urlHelper.Object);
PageLinkTagHelper helper =                      new PageLinkTagHelper(urlHelperFactory.Object) {
PageModel = new PagingInfo {
CurrentPage = 2,
TotalItems = 28,
ItemsPerPage = 10
},
PageAction = "Test"
};
TagHelperContext ctx = new TagHelperContext(
new TagHelperAttributeList(),
new Dictionary<object, object>(), "");
var content = new Mock<TagHelperContent>();
TagHelperOutput output = new TagHelperOutput("div",
new TagHelperAttributeList(),
(cache, encoder) => Task.FromResult(content.Object));
// Act
helper.Process(ctx, output);
// Assert
Assert.Equal(@"<a href=""Test/Page1"">1</a>"
+ @"<a href=""Test/Page2"">2</a>"
+ @"<a href=""Test/Page3"">3</a>",
output.Content.GetContent());
}
}
}
```

这个测试的复杂性在于创建使用标签助手所需的对象。标签助手使用 `IUrlHelperFactory` 对象生成指向应用程序不同部分的 URL，我使用 Moq 创建了该接口以及相关 `IUrlHelper` 接口的实现，以提供测试数据。

测试的核心部分通过使用包含双引号的字符串字面量来验证标签助手的输出。C# 完全能够处理此类字符串，只要字符串以 `@` 为前缀，并使用两组双引号（`""`）代替一组双引号即可。请记住，不要将字符串字面量拆分成单独的行，除非您要比较的字符串也以相同方式拆分。例如，我在测试方法中使用的字面量由于印刷页面宽度较窄而换行到了几行。我没有添加换行符；如果添加了，测试将会失败。

## 添加视图模型数据

我还没有准备好使用标签助手，因为我尚未向视图提供 `PagingInfo` 视图模型类的实例。我可以使用视图包功能来实现这一点，但我更愿意将所有要从控制器发送到视图的数据封装在单个视图模型类中。为此，我在 `SportsStore` 项目的 `Models/ViewModels` 文件夹中添加了一个名为 `ProductsListViewModel.cs` 的类文件。清单 8-26 显示了新文件的内容。

```csharp
using System.Collections.Generic;
using SportsStore.Models;
namespace SportsStore.Models.ViewModels {
public class ProductsListViewModel {
public IEnumerable<Product> Products { get; set; }
public PagingInfo PagingInfo { get; set; }
}
}
```

*清单 8-26：`Models/ViewModels` 文件夹中 `ProductsListViewModel.cs` 文件的内容*

我可以更新 `ProductController` 类中的 `List` 操作方法，使用 `ProductsListViewModel` 类向视图提供要显示在页面上的产品详细信息以及分页详细信息，如清单 8-27 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
public class ProductController : Controller {
private IProductRepository repository;
public int PageSize = 4;
public ProductController(IProductRepository repo) {
repository = repo;
}
public ViewResult List(int productPage = 1)
=> View(new ProductsListViewModel {
Products = repository.Products
.OrderBy(p => p.ProductID)
.Skip((productPage - 1) * PageSize)
.Take(PageSize),
PagingInfo = new PagingInfo {
CurrentPage = productPage,
ItemsPerPage = PageSize,
TotalItems = repository.Products.Count()
}
});
}
}
```

**清单 8-27.** 更新 `Controllers` 文件夹中 `ProductController.cs` 文件里的 `List` 方法

这些更改将一个 `ProductsListViewModel` 对象作为模型数据传递给视图。

## 单元测试：页面模型视图数据

我需要确保控制器向视图发送了正确的分页数据。以下是我在测试项目的 `ProductControllerTests` 类中添加的单元测试，用于验证这一点：

# 分页功能的实现与优化

我还需要修改之前包含在 `Can_Paginate` 方法中的分页单元测试。该测试依赖于 `List` 操作方法返回一个 `ViewResult`，其 `Model` 属性是 `Product` 对象的序列，但我已经将该数据包装在另一个视图模型类型中。以下是修改后的测试：

```csharp
...
[Fact]
public void Can_Paginate() {
    // 准备
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }).AsQueryable());
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;
    // 执行
    ProductsListViewModel result =
        controller.List(2).ViewData.Model as ProductsListViewModel;
    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.True(prodArray.Length == 2);
    Assert.Equal("P4", prodArray[0].Name);
    Assert.Equal("P5", prodArray[1].Name);
}
...
```

鉴于这两个测试方法之间存在大量重复，我通常会创建一个通用的设置方法。但是，由于我是在像这样的独立边栏中提供单元测试，因此我将保持所有内容独立，以便您可以单独查看每个测试。

视图当前期望接收一个 `Product` 对象的序列，因此我需要更新 `List.cshtml` 文件，如清单 8-28 所示，以处理新的视图模型类型。

```html
@model ProductsListViewModel
@foreach (var p in Model.Products) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

**清单 8-28.** 更新 `Views/Product` 文件夹中的 `List.cshtml` 文件

我更改了 `@model` 指令，以告知 Razor 我现在正在使用不同的数据类型。我更新了 `foreach` 循环，使数据源变为模型数据的 `Products` 属性。

## 显示页面链接

我已经准备好所有内容，可以将页面链接添加到 `List` 视图中。我创建了包含分页信息的视图模型，更新了控制器以将此信息传递给视图，并更改了 `@model` 指令以匹配新的模型视图类型。剩下的就是添加一个 HTML 元素，标签帮助程序将处理该元素以创建页面链接，如清单 8-29 所示。

```html
@model ProductsListViewModel
@foreach (var p in Model.Products) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
<div page-model="@Model.PagingInfo" page-action="List"></div>
```

**清单 8-29.** 在 `Views/Product` 文件夹的 `List.cshtml` 文件中添加分页链接

如果您运行应用程序，您将看到新的页面链接，如图 8-9 所示。样式仍然很基础，我将在本章后面进行修复。目前重要的是，这些链接允许用户在目录中逐页浏览，并探索待售产品。当 Razor 在 `div` 元素上找到 `page-model` 属性时，它会要求 `PageLinkTagHelper` 类转换该元素，从而生成图中所示的一组链接。

![A338050_7_En_8_Fig9_HTML.jpg](img/A338050_7_En_8_Fig9_HTML.jpg)

**图 8-9.** 显示页面导航链接

## 为什么不直接使用 Gridview？

如果您以前使用过 ASP.NET，您可能会认为为了一个不起眼的结果做了大量工作。我花了大量篇幅才得到一个简单的分页产品列表。如果我使用的是 Web Forms，我本可以使用 ASP.NET Web Forms 的 `GridView` 或 `ListView` 控件，开箱即用，直接将它们连接到 `Products` 数据库表即可完成同样的工作。

我在本章中完成的工作可能看起来不多，但它与将控件拖放到设计图面上有着根本的不同。首先，我正在构建一个具有健全且可维护架构的应用程序，该架构涉及适当的关注点分离。与 `ListView` 控件最简单的用法不同，我没有将 UI 和数据库直接耦合，这种方法虽然能快速得到结果，但随着时间的推移会带来痛苦和麻烦。其次，我在开发过程中一直在创建单元测试，这些测试使我能够以一种自然的方式验证应用程序的行为，而这在使用复杂的 Web Forms 控件时几乎是不可能的。最后，请记住，本章的大部分内容都用于创建构建应用程序所依赖的基础架构。例如，我只需要定义和实现一次存储库，现在我已经完成了，我将能够快速轻松地构建和测试新功能，后续章节将对此进行演示。

当然，这些都不会削弱 Web Forms 能够提供的即时结果，但正如我在第 3 章中解释的那样，这种即时性是有代价的，在大型复杂项目中可能会非常昂贵和痛苦。

## 改进 URL

页面链接已经可以工作，但它们仍然使用查询字符串将页面信息传递给服务器，如下所示：

```
http://localhost/?productPage=2
```

我可以创建一个遵循可组合 URL 模式的方案，从而创建更具吸引力的 URL。可组合 URL 是对用户有意义的 URL，如下所示：

```
http://localhost/Page2
```

MVC 使得更改应用程序中的 URL 方案变得容易，因为它使用了 ASP.NET Core 路由功能，该功能负责处理 URL 以确定它们针对应用程序的哪个部分。我所需要做的就是在 `Startup` 类的 `Configure` 方法中注册 MVC 中间件时添加一条新路由，如清单 8-30 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;
namespace SportsStore {
public class Startup {
public Startup(IConfiguration configuration) =>
Configuration = configuration;
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreProducts:ConnectionString"]));
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "pagination",
template: "Products/Page{productPage}",
defaults: new { Controller = "Product", action = "List" });
routes.MapRoute(
name: "default",
template: "{controller=Product}/{action=List}/{id?}");
});
SeedData.EnsurePopulated(app);
}
}
}
```

清单 8-30：在 SportsStore 文件夹的 `Startup.cs` 文件中添加新路由

务必在方法中已有的 `Default` 路由之前添加新路由。正如你将在第 15 章中学到的，路由系统会按照列出的顺序处理路由，我需要新路由优先于现有路由。

这是更改产品分页 URL 方案所需的唯一修改。MVC 和路由功能紧密集成，因此应用程序会自动在所使用的 URL 中反映此类更改，包括由标签助手（例如我用来生成页面导航链接的标签助手）生成的 URL。如果现在你还不理解路由，不必担心。我将在第 15 章和第 16 章中详细解释。

如果你运行应用程序并单击分页链接，你将看到新的 URL 方案生效，如图 8-10 所示。

![A338050_7_En_8_Fig10_HTML.jpg](img/A338050_7_En_8_Fig10_HTML.jpg)

图 8-10：浏览器中显示的新 URL 方案

## 样式化内容

我已经构建了大量基础设施，应用程序的基本功能开始成形，但我还没有关注外观。尽管本书并非关于设计或 CSS，但 SportsStore 应用程序的设计过于简陋，以至于削弱了其技术优势。在本节中，我将对此进行一些改进。我将实现一个经典的带标题的两列布局，如图 8-11 所示。

![A338050_7_En_8_Fig11_HTML.jpg](img/A338050_7_En_8_Fig11_HTML.jpg)

图 8-11：SportsStore 应用程序的设计目标

### 安装 Bootstrap 包

我将使用 Bootstrap 包来提供应用于应用程序的 CSS 样式。我将依靠 Visual Studio 对 Bower 的支持来安装 Bootstrap 包，因此我从“添加新项”对话框的“常规”类别中选择了“Bower 配置文件”项模板，在 SportsStore 项目中创建了一个名为 `bower.json` 的文件，如第 6 章所示。然后，我将 Bootstrap 包添加到所创建文件的 `dependencies` 部分，如清单 8-31 所示。如前所述，本书示例使用的是 Bootstrap 的预发布版本。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6"
  }
}
```

清单 8-31：在 SportsStore 项目的 `bower.json` 文件中添加 Bootstrap

当对 `bower.json` 文件的更改被保存时，Visual Studio 会使用 Bower 将 Bootstrap 包下载到 `wwwroot/lib/bootstrap` 文件夹中。Bootstrap 依赖于 jQuery 包，该包也会自动添加到项目中。

### 将 Bootstrap 样式应用于布局

在第 5 章中，我解释了 Razor 布局的工作原理、使用方法以及如何整合布局。我在本章开头添加的视图启动文件指定了一个名为 `_Layout.cshtml` 的文件作为默认布局，而初始的 Bootstrap 样式将应用于该文件，如清单 8-32 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SportsStore</title>
    <link asp-href-include="~/lib/bootstrap/dist/css/*.min.css" rel="stylesheet" />
</head>
<body>
    <div class="navbar navbar-inverse bg-inverse" role="navigation">
        <a class="navbar-brand" href="#">SPORTS STORE</a>
    </div>
    <div class="row panel">
        <div id="categories" class="col-xs-3">
            稍后在此处放置有用的内容
        </div>
        <div class="col-xs-8">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

清单 8-32：将 Bootstrap CSS 应用于 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件

此清单中的 `link` 元素具有 `asp-href-include` 和 `asp-href-exclude` 属性，这代表了一个内置标签助手类的示例。在这种情况下，标签助手会查看属性的值，并为所有匹配包含属性指定的路径以及排除属性指定的路径的文件生成 `link` 元素。属性使用的路径可以包含通配符，这使得此功能非常有用，可以确保你能够在不破坏应用程序的情况下向 `wwwroot` 文件夹结构添加或删除文件。但是，正如我在第 25 章中解释的那样，需要谨慎操作，以确保你指定的路径只选择你期望的文件。

将 Bootstrap CSS 样式表添加到布局中意味着我可以在任何依赖该布局的视图中使用它定义的样式。在清单 8-33 中，你可以看到我应用于 `List.cshtml` 文件的样式。

# 本章小结

在本章中，我构建了 SportsStore 应用程序的核心基础设施。目前它还没有太多可以向客户展示的功能，但在幕后，已经有了一个领域模型的雏形，其中包含一个由 SQL Server 和 Entity Framework Core 支持的产品仓库。有一个单一的控制器 `ProductController`，它可以生成分页的产品列表，并且我设置了一个简洁友好的 URL 方案。

## 创建分部视图

作为本章的收尾工作，我将重构应用程序以简化 `List.cshtml` 视图。我将创建一个分部视图，它是一个可以嵌入到其他视图中的内容片段，类似于模板。我在第 21 章中详细介绍了分部视图，当需要在应用程序的不同位置显示相同内容时，它们有助于减少重复。与其将相同的 Razor 标记复制粘贴到多个视图中，不如在分部视图中定义一次。为了创建分部视图，我在 `Views/Shared` 文件夹中添加了一个名为 `ProductSummary.cshtml` 的 Razor 视图文件，并添加了清单 8-35 中所示的标记。

```html
@model Product

@Model.Name

@Model.Price.ToString("c")

@Model.Description
```

清单 8-35. `Views/Shared` 文件夹中 `ProductSummary.cshtml` 文件的内容

现在我需要更新 `Views/Products` 文件夹中的 `List.cshtml` 文件，使其使用该分部视图，如清单 8-36 所示。

```html
@model ProductsListViewModel
@foreach (var p in Model.Products) {
    @Html.Partial("ProductSummary", p)
}
```

清单 8-36. 在 `List.cshtml` 文件中使用分部视图

我将之前位于 `List.cshtml` 视图 `foreach` 循环中的标记移到了新的分部视图中。我使用 `Html.Partial` 辅助方法调用分部视图，参数为视图名称和视图模型对象。像这样切换到分部视图是一种良好的实践，因为它允许将相同的标记插入到任何需要显示产品摘要的视图中。如图 8-13 所示，添加分部视图并不会改变应用程序的外观；它只是改变了 Razor 查找用于生成发送给浏览器响应的内容的位置。

![A338050_7_En_8_Fig13_HTML.jpg](img/A338050_7_En_8_Fig13_HTML.jpg)

图 8-13. 应用分部视图

```html
@model ProductsListViewModel
@foreach (var p in Model.Products) {
    <div class="well">
        <h3>
            <strong>@p.Name</strong>
            <span class="pull-right label label-primary">@p.Price.ToString("c")</span>
        </h3>
        <span class="lead">@p.Description</span>
    </div>
}
```

清单 8-33：在 `Views/Product` 文件夹中的 `List.cshtml` 文件中样式化内容

我需要样式化由 `PageLinkTagHelper` 类生成的按钮，但我不想将 Bootstrap 类硬编码到 C# 代码中，因为这会使标签助手在应用程序的其他地方重用或更改按钮外观变得更加困难。相反，我在 `div` 元素上定义了自定义属性，这些属性指定了我需要的类，这些属性对应于我添加到标签助手类中的属性，然后这些属性用于样式化生成的 `a` 元素，如清单 8-34 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;
using SportsStore.Models.ViewModels;

namespace SportsStore.Infrastructure {
    [HtmlTargetElement("div", Attributes = "page-model")]
    public class PageLinkTagHelper : TagHelper {
        private IUrlHelperFactory urlHelperFactory;

        public PageLinkTagHelper(IUrlHelperFactory helperFactory) {
            urlHelperFactory = helperFactory;
        }

        [ViewContext]
        [HtmlAttributeNotBound]
        public ViewContext ViewContext { get; set; }
        public PagingInfo PageModel { get; set; }
        public string PageAction { get; set; }
        public bool PageClassesEnabled { get; set; } = false;
        public string PageClass { get; set; }
        public string PageClassNormal { get; set; }
        public string PageClassSelected { get; set; }

        public override void Process(TagHelperContext context,
            TagHelperOutput output) {
            IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContext);
            TagBuilder result = new TagBuilder("div");
            for (int i = 1; i <= PageModel.TotalPages; i++) {
                TagBuilder tag = new TagBuilder("a");
                tag.Attributes["href"] = urlHelper.Action(PageAction,
                    new { productPage = i });
                if (PageClassesEnabled) {
                    tag.AddCssClass(PageClass);
                    tag.AddCssClass(i == PageModel.CurrentPage
                        ? PageClassSelected : PageClassNormal);
                }
                tag.InnerHtml.Append(i.ToString());
                result.InnerHtml.AppendHtml(tag);
            }
            output.Content.AppendHtml(result.InnerHtml);
        }
    }
}
```

清单 8-34. 在 `PageLinkTagHelper.cs` 文件中为生成的元素添加类

属性的值会自动用于设置标签助手的属性值，同时会考虑 HTML 属性名称格式（`page-class-normal`）与 C# 属性名称格式（`PageClassNormal`）之间的映射关系。这使得标签助手能够根据 HTML 元素的属性做出不同的响应，从而在 MVC 应用程序中创建更灵活的内容生成方式。

如果你运行应用程序，你会看到应用程序的外观得到了改善——至少是稍微改善了一点——如图 8-12 所示。

![A338050_7_En_8_Fig12_HTML.jpg](img/A338050_7_En_8_Fig12_HTML.jpg)

图 8-12. 设计增强后的 SportsStore 应用程序


如果本章让你感觉做了很多准备工作但收益甚微，那么下一章将会平衡这种感受。既然基本结构已经就位，我们可以继续前进，添加所有面向客户的功能：按类别导航、购物车以及结账流程的开始。
