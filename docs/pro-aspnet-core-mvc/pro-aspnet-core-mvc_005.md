# 2. 你的第一个 MVC 应用程序

理解软件开发框架的最佳方式就是直接上手使用。在本章中，你将使用 ASP.NET Core MVC 创建一个简单的数据输入应用程序。我会一步步地讲解，以便你能了解 MVC 应用程序是如何构建的。为了保持简单，我暂时跳过一些技术细节。但别担心。如果你是 MVC 新手，你会发现有很多内容能让你保持兴趣。当我使用某个概念而未加解释时，我会提供相应章节的参考，你可以在那里找到所有细节。

## 安装 Visual Studio

本书依赖于 Visual Studio 2015，它提供了 ASP.NET Core MVC 开发所需的一切。我使用的是免费的 Visual Studio 2015 Community 版，可以从 [`www.visualstudio.com`](http://www.visualstudio.com) 下载。安装 Visual Studio 时，应确保选中 **Microsoft Web Developer Tools** 选项。

**提示：** Visual Studio 仅支持 Windows。你可以使用 Visual Studio Code 在其他平台上创建 ASP.NET Core MVC 应用程序，但它并未提供本书示例所需的全部工具。详情请参阅第 13 章。

如果你已有 Visual Studio 安装，则必须确保应用 Visual Studio Update 3，该更新提供了对 ASP.NET Core 应用程序的支持。对于新的 Visual Studio 安装，该更新将自动应用。如果你需要此更新，可以从 [`http://go.microsoft.com/fwlink/?LinkId=691129`](http://go.microsoft.com/fwlink/?LinkId=691129) 下载。

接下来，你必须下载并安装 .NET Core，可从 [`https://go.microsoft.com/fwlink/?LinkId=817245`](https://go.microsoft.com/fwlink/?LinkId=817245) 获取。即使是新的 Visual Studio 安装，也需要下载 .NET Core。

最后一步是安装一个名为 `git` 的工具，可以从 [`https://git-scm.com/download`](https://git-scm.com/download) 下载。Visual Studio 包含自己的 `git` 版本，但它无法正常工作，并且在被其他工具（包括我将在第 6 章中描述的 Bower）使用时会产生意外结果。安装 `git` 时，请确保告知安装程序将该工具添加到 `PATH` 环境变量中，如图 2-1 所示。这可以确保 Visual Studio 能够找到新版本的 `git`。

![A338050_6_En_2_Fig1_HTML.jpg](img/A338050_6_En_2_Fig1_HTML.jpg)

**图 2-1.** 将 `git` 添加到路径

启动 Visual Studio，选择 **工具** ➤ **选项**，然后导航到 **项目和解决方案** ➤ **外部 Web 工具** 部分，如图 2-2 所示。取消选中 `$(VSINSTALLDIR)\Web\External\git` 项以禁用 Visual Studio 版本的 `git`，并确保启用 `$(PATH)` 项，以便使用你刚刚安装的 `git`。

![A338050_6_En_2_Fig2_HTML.jpg](img/A338050_6_En_2_Fig2_HTML.jpg)

**图 2-2.** 在 Visual Studio 中配置 `git`

### ASP.NET Core MVC 和 Visual Studio 的未来

微软低估了创建 ASP.NET Core 和 ASP.NET Core MVC 所需的时间。最初计划的发布日期本应与 Visual Studio 2015 的发布同时进行，但 ASP.NET 方面的延迟意味着，在我撰写本文时，下一版 Visual Studio 的开发已经启动。这意味着，当下一版 Visual Studio 发布时，用于创建 ASP.NET Core MVC 应用程序的工具支持将会发生变化。当工具稳定后，我将提供创建示例应用程序所需说明的更新。详情请参阅本书的 Apress.com 页面。

## 创建新的 ASP.NET Core MVC 项目

我将从在 Visual Studio 中创建一个新的 ASP.NET Core MVC 项目开始。从 **文件** 菜单中选择 **新建** ➤ **项目**，打开 **新建项目** 对话框。如果你在左侧面板中导航到 **模板** ➤ **Visual C#** ➤ **Web** 部分，你将看到 **ASP.NET Core Web 应用程序 (.Net Core)** 项目模板。选择此项目类型，如图 2-3 所示。

![A338050_6_En_2_Fig3_HTML.jpg](img/A338050_6_En_2_Fig3_HTML.jpg)

**图 2-3.** Visual Studio ASP.NET Core Web 应用程序项目模板

**提示：** 项目模板的选择可能会令人困惑，因为它们的名称非常相似。**ASP.NET Web 应用程序 (.NET Framework)** 模板用于使用 ASP.NET Core 之前的旧版 ASP.NET 和 MVC 框架创建项目。另外两个模板用于创建 ASP.NET Core 应用程序，它们使用的运行时不同，允许你选择 .NET Framework 或 .NET Core。我将在第 6 章解释它们之间的区别，但本书通篇使用 .NET Core 选项，因此你应该选择此选项以确保从示例应用程序中获得相同的结果。

将新项目的 **名称** 字段设置为 `PartyInvites`，并确保取消选中 **将 Application Insights 添加到项目** 选项，如图 2-3 所示。单击 **确定** 按钮继续，你将看到另一个对话框，如图 2-4 所示，要求你设置项目的初始内容。

![A338050_6_En_2_Fig4_HTML.jpg](img/A338050_6_En_2_Fig4_HTML.jpg)

**图 2-4.** 选择初始项目配置

有三个不同的 ASP.NET Core 模板选项，每个选项都会创建具有不同起始内容的项目。对于本章，请选择 **Web 应用程序** 选项，该选项会设置一个包含预定义内容的 MVC 应用程序，以快速启动开发。

**注意：** 这是本书中唯一使用 **Web 应用程序** 项目模板的章节。我不喜欢使用预定义的项目模板，因为它们会促使开发者将某些重要功能（如身份验证）视为黑盒。本书的目标是让你掌握理解和管理 MVC 应用程序各个方面的知识，因此本书其余部分将使用 **空** 模板。本章旨在快速入门，而 **Web 应用程序** 模板非常适合此目的。

单击 **更改身份验证** 按钮，并确保选中 **无身份验证** 选项，如图 2-5 所示。此项目不需要任何身份验证，但我将在第 28-30 章中解释如何保护 ASP.NET 应用程序。

![A338050_6_En_2_Fig5_HTML.jpg](img/A338050_6_En_2_Fig5_HTML.jpg)

**图 2-5.** 选择身份验证设置

单击 **确定** 关闭 **更改身份验证** 对话框。确保取消选中 **托管在云中** 选项，然后单击 **确定** 创建 `PartyInvites` 项目。Visual Studio 创建项目后，你将在 **解决方案资源管理器** 窗口中看到显示的一些文件和文件夹，如图 2-6 所示。这是使用 **Web 应用程序** 模板创建的新 MVC 项目的默认项目结构，你很快就会了解 Visual Studio 创建的每个文件和文件夹的用途。

![A338050_6_En_2_Fig6_HTML.jpg](img/A338050_6_En_2_Fig6_HTML.jpg)

**图 2-6.** ASP.NET Core MVC 项目的初始文件和文件夹结构



你可以通过从 `Debug` 菜单中选择 `Start Debugging` 来运行应用程序（如果提示你启用调试，只需点击 `OK` 按钮）。执行此操作时，Visual Studio 会编译应用程序，使用名为 `IIS Express` 的应用服务器来运行它，并打开一个 Web 浏览器来请求应用程序内容。你可以在图 2-7 中看到结果。

![A338050_6_En_2_Fig7_HTML.jpg](img/A338050_6_En_2_Fig7_HTML.jpg)

图 2-7. 运行示例项目

当 Visual Studio 使用 `Web Application` 模板创建项目时，它会添加一些基本代码和内容，这就是你运行应用程序时看到的内容。在本章的剩余部分，我将替换这些内容来创建一个简单的 MVC 应用程序。

完成后，请务必通过关闭显示错误的浏览器窗口，或返回 Visual Studio 并从 `Debug` 菜单中选择 `Stop Debugging` 来停止调试。

正如你刚才所见，Visual Studio 会打开浏览器来显示项目。你可以通过点击 `IIS Express` 工具栏按钮右侧的箭头，并从 `Web Browser` 菜单的选项列表中进行选择，来选取你已安装的任何浏览器，如图 2-8 所示。

![A338050_6_En_2_Fig8_HTML.jpg](img/A338050_6_En_2_Fig8_HTML.jpg)

图 2-8. 选择浏览器

从现在开始，本书中的所有截图我将使用 `Google Chrome` 或 `Google Chrome Canary`，但你可以使用任何现代浏览器来展示书中的示例，包括 `Microsoft Edge` 和最新版本的 `Internet Explorer`。

### 添加控制器

在 MVC 模式中，传入的请求由控制器处理。在 ASP.NET Core MVC 中，控制器就是 C# 类（通常继承自 `Microsoft.AspNetCore.Mvc.Controller` 类，这是内置的 MVC 控制器基类）。

控制器中的每个公共方法都称为操作方法，这意味着你可以通过某个 URL 从 Web 调用它来执行一个操作。MVC 约定是将控制器放在 `Controllers` 文件夹中，Visual Studio 在设置项目时已创建了该文件夹。

**提示**

你不需要遵循这个或大多数其他 MVC 约定，但我建议你遵循——这至少有助于你理解本书中的示例。

Visual Studio 会向项目添加一个默认的控制器类，展开 `Solution Explorer` 中的 `Controllers` 文件夹即可看到。该文件名为 `HomeController.cs`。控制器类的名称后跟 `Controller` 一词，这意味着当你看到名为 `HomeController.cs` 的文件时，你就知道它包含一个名为 `Home` 的控制器，这是 MVC 应用程序中使用的默认控制器。在 `Solution Explorer` 中点击 `HomeController.cs` 文件，Visual Studio 会打开它供你编辑。你将看到如清单 2-1 所示的 C# 代码。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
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
return View();
}
}
}
```

清单 2-1. `Controllers` 文件夹中 `HomeController.cs` 文件的初始内容

替换 `HomeController.cs` 文件中的代码，使其与清单 2-2 一致。我移除了除一个方法外的所有方法，更改了结果类型及其实现，并删除了未使用命名空间的 `using` 语句。

```
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public string Index() {
return "Hello World";
}
}
}
```

清单 2-2. 修改 `HomeController.cs` 文件

这些更改没有戏剧性的效果，但它们是一个很好的演示。我修改了名为 `Index` 的方法，使其返回字符串 `Hello World`。通过从 Visual Studio 的 `Debug` 菜单中选择 `Start Debugging` 再次运行项目。

**提示**

如果你在上一节中让应用程序保持运行状态，则从 `Debugging` 菜单中选择 `Restart`，或者如果你愿意，也可以先选择 `Stop Debugging`，然后再选择 `Start Debugging`。

浏览器将向服务器发出 HTTP 请求。默认的 MVC 配置意味着该请求将使用 `Index` 方法（称为操作方法或仅称为操作）来处理，并且该方法的结果将发送回浏览器，如图 2-9 所示。

![A338050_6_En_2_Fig9_HTML.jpg](img/A338050_6_En_2_Fig9_HTML.jpg)

图 2-9. 操作方法的输出

**提示**

请注意，Visual Studio 已将浏览器定向到端口 57628。你几乎肯定会看到浏览器请求的 URL 中有一个不同的端口号，因为 Visual Studio 在创建项目时会分配一个随机端口。如果你查看 Windows 任务栏通知区域，你会找到 `IIS Express` 的图标。这是完整 IIS 应用服务器的精简版，随 Visual Studio 一起提供，用于在开发期间提供 ASP.NET 内容和服务的。我将在第 12 章中向你展示如何将 MVC 项目部署到生产环境。

### 理解路由

除了模型、视图和控制器之外，MVC 应用程序还使用 ASP.NET 路由系统，该系统决定 URL 如何映射到控制器和操作。路由是用于决定如何处理请求的规则。当 Visual Studio 创建 MVC 项目时，它会添加一些默认路由来帮助你入门。你可以请求以下任何 URL，它们都将被定向到 `HomeController` 上的 `Index` 操作。

*   `/`
*   `/Home`
*   `/Home/Index`

因此，当浏览器请求 `http://yoursite/` 或 `http://yoursite/Home` 时，它会得到 `HomeController` 的 `Index` 方法的输出。你可以通过更改浏览器中的 URL 来亲自尝试。目前，它将是 `http://localhost:57628/`，只是端口部分可能不同。如果你在 URL 后附加 `/Home` 或 `/Home/Index` 并按回车键，你将看到 MVC 应用程序返回相同的 `Hello World` 结果。

这是一个很好的例子，说明了遵循 ASP.NET Core MVC 实现的约定所带来的好处。在这种情况下，约定是我将有一个名为 `HomeController` 的控制器，并且它将是 MVC 应用程序的起点。Visual Studio 为新项目创建的默认配置假定我将遵循此约定。由于我确实遵循了约定，因此我自动获得了对前面列表中 URL 的支持。如果我没有遵循约定，我将需要修改配置以指向我创建的任何其他控制器。对于这个简单的示例，默认配置就是我需要的全部。

## 渲染网页

上一个示例的输出不是 HTML——它只是字符串 `Hello World`。为了对浏览器请求生成 HTML 响应，我需要一个视图，它告诉 MVC 如何为来自浏览器的请求生成响应。



### 创建并渲染视图

我需要做的第一件事是修改 `Index` 操作方法，如清单 2-3 所示。修改部分以**粗体**显示，这是本书中我遵循的惯例，以便让示例更易于理解。

```
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
return View("MyView");
}
}
}
清单 2-3.
在 HomeController.cs 文件中修改控制器以渲染视图
```

当从操作方法返回 `ViewResult` 对象时，我是在指示 MVC 渲染一个视图。我通过调用 `View` 方法来创建 `ViewResult`，并指定我想要使用的视图名称，即 `MyView`。如果你运行应用程序，可以看到 MVC 尝试查找该视图，如图 2-10 所示的错误信息。

![A338050_6_En_2_Fig10_HTML.jpg](img/A338050_6_En_2_Fig10_HTML.jpg)

图 2-10. MVC 尝试查找视图

这条错误信息非常有帮助。它不仅解释了 MVC 无法找到我为操作方法指定的视图，还显示了它查找的位置。视图存储在 `Views` 文件夹中，并按子文件夹组织。例如，与 `Home` 控制器关联的视图存储在名为 `Views/Home` 的文件夹中。不特定于单个控制器的视图存储在名为 `Views/Shared` 的文件夹中。当使用 Web 应用程序模板时，Visual Studio 会自动创建 `Home` 和 `Shared` 文件夹，并放入一些占位视图来启动项目。

要创建视图，请在解决方案资源管理器中右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择 `添加 > 新建项`。Visual Studio 将显示一个项目模板列表。使用左窗格选择 ASP.NET 类别，然后在中央窗格中选择 MVC 视图页项，如图 2-11 所示。

![A338050_6_En_2_Fig11_HTML.jpg](img/A338050_6_En_2_Fig11_HTML.jpg)

图 2-11. 创建视图

**提示：** 你会在 `Views` 文件夹中看到一些现有文件，这些文件是 Visual Studio 添加到项目中的，用于提供一些初始内容，你在图 2-7 中看到过其中一些。你可以忽略这些文件。

将名称字段设置为 `MyView.cshtml`，然后单击添加按钮创建视图。Visual Studio 将创建 `Views/Home/MyView.cshtml` 文件并打开它进行编辑。视图文件的初始内容只是一些注释和一个占位符。将它们替换为清单 2-4 所示的内容。

**提示：** 很容易将视图文件创建在错误的文件夹中。如果你最终没有在 `Views/Home` 文件夹中得到名为 `MyView.cshtml` 的文件，请删除你创建的文件，然后重试。

```
@{
Layout = null;
}

Index

Hello World (from the view)

清单 2-4.
替换 Views/Home 文件夹中 MyView.cshtml 文件的内容
```

视图文件的新内容主要是 HTML。例外是看起来像这样的部分：

```
...
@{
Layout = null;
}
...
```

这是一个将由 Razor 视图引擎解释的表达式，该引擎处理视图的内容并生成发送到浏览器的 HTML。这是一个简单的 Razor 表达式，它告诉 Razor 我选择不使用布局，布局就像将发送到浏览器的 HTML 的模板（我将在第 5 章中描述）。我暂时忽略 Razor，稍后再回来讨论。要查看创建视图的效果，请从调试菜单中选择 `开始调试` 来运行应用程序。你应该会看到图 2-12 中的结果。

![A338050_6_En_2_Fig12_HTML.jpg](img/A338050_6_En_2_Fig12_HTML.jpg)

图 2-12. 测试视图

当我第一次编辑 `Index` 操作方法时，它返回一个字符串值。这意味着 MVC 除了将字符串值原样传递给浏览器外，什么也没做。现在 `Index` 方法返回一个 `ViewResult`，MVC 渲染一个视图并返回它生成的 HTML。我告诉 MVC 应该使用哪个视图，因此它使用命名约定自动找到它。该约定是视图具有操作方法的名称，并包含在以控制器命名的文件夹中：`/Views/Home/MyView.cshtml`。

除了字符串和 `ViewResult` 对象之外，我还可以从操作方法返回其他结果。例如，如果我返回一个 `RedirectResult`，浏览器将被重定向到另一个 URL。如果我返回一个 `HttpUnauthorizedResult`，我会强制用户登录。这些对象统称为操作结果。操作结果系统允许你在操作中封装和重用常见的响应。我将在第 17 章中告诉你更多关于它们的信息，并解释它们可以使用的不同方式。

### 添加动态输出

Web 应用程序平台的全部意义在于构建和显示动态输出。在 MVC 中，控制器的工作是构建一些数据并将其传递给视图，视图负责将其渲染为 HTML。

将数据从控制器传递到视图的一种方法是使用 `ViewBag` 对象，它是 `Controller` 基类的一个成员。`ViewBag` 是一个动态对象，你可以为其分配任意属性，从而使这些值在随后渲染的任何视图中可用。清单 2-5 演示了在 `HomeController.cs` 文件中以这种方式传递一些简单的动态数据。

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
清单 2-5.
在 HomeController.cs 文件中设置视图数据
```

当我为 `ViewBag.Greeting` 属性赋值时，我为视图提供了数据。`Greeting` 属性在我赋值之前并不存在——这使我能够以自由流畅的方式将数据从控制器传递到视图，而无需提前定义类。我再次在视图中引用 `ViewBag.Greeting` 属性来获取数据值，如清单 2-6 所示，该清单显示了对 `MyView.cshtml` 文件的相应更改。

```
@{
Layout = null;
}

Index

@ViewBag.Greeting World (from the view)

清单 2-6.
在 MyView.cshtml 文件中检索 ViewBag 数据值
```

清单中的新增内容是一个 Razor 表达式，当 MVC 使用视图生成响应时，该表达式会被求值。当我在控制器的 `Index` 方法中调用 `View` 方法时，MVC 定位到 `MyView.cshtml` 视图文件，并要求 Razor 视图引擎解析文件内容。Razor 查找像我在清单中添加的表达式并处理它们。在此示例中，处理表达式意味着将在操作方法中分配给 `ViewBag.Greeting` 属性的值插入到视图中。

属性名称 `Greeting` 没有什么特别之处；你可以将其替换为任何属性名称，只要你在控制器中使用的名称与视图中使用的名称匹配，它就会以相同的方式工作。你可以通过为多个属性赋值，将多个数据值从控制器传递到视图。你可以通过启动项目来查看这些更改的效果，如图 2-13 所示。

![A338050_6_En_2_Fig13_HTML.jpg](img/A338050_6_En_2_Fig13_HTML.jpg)

图 2-13. MVC 的动态响应



