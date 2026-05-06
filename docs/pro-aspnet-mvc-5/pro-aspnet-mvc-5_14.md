# 您的第一个 MVC 应用程序

理解软件开发框架的最佳方式就是直接上手使用它。在本章中，您将使用 ASP.NET MVC 框架创建一个简单的数据输入应用程序。我一步一步地进行，以便您了解 ASP.NET MVC 应用程序是如何构建的。为了简单起见，我暂时跳过一些技术细节。但别担心。如果您是 MVC 新手，您会发现很多让您感兴趣的内容。在我使用某些东西而未加解释的地方，我会提供参考章节，您可以在其中找到所有详细信息。

## 准备 Visual Studio

Visual Studio Express 包含创建、测试和部署 MVC 框架应用程序所需的所有功能，但其中一些功能在您主动请求之前是隐藏的。要启用所有功能，请从 Visual Studio 的 `Tools` ![image](img/arrow.jpg) `Settings` 菜单中选择 `Expert Settings`。

![image](img/sq.jpg) **提示** 出于某种原因，微软决定 Visual Studio 中的顶级菜单应全部大写，这意味着我提到的菜单实际上是 `TOOLS`。我认为这有点像在喊叫，因此在本书中我将菜单名称大写为 `Tools`。

## 创建新的 ASP.NET MVC 项目



我首先在 Visual Studio 中创建一个新的 MVC 框架项目。从 `File` 菜单中选择 `New Project`，打开 `New Project` 对话框。如果在 `Visual C#` 部分选择 `Web` 模板，你会看到 `ASP.NET Web Application` 项目模板。选择此项目类型，如图 Figure 2-1 所示。

![9781430265290_Fig02-01.jpg](img/9781430265290_Fig02-01.jpg)

Figure 2-1. Visual Studio ASP.NET Web 应用程序项目模板

将新项目名称设置为 `PartyInvites`，然后点击 `OK` 按钮继续。你会看到另一个对话框，如图 Figure 2-2 所示，该对话框要求你设置 ASP.NET 项目的初始内容。这是微软为了更好地将 ASP.NET 的不同部分整合为一套一致的工具和模板而采取的措施之一。

![9781430265290_Fig02-02.jpg](img/9781430265290_Fig02-02.jpg)

Figure 2-2. 选择初始项目配置

![image](img/sq.jpg) **提示** 请确保在窗口顶部选择 .NET Framework 4.5.1 版本。这是 .NET 的最新版本，本书中描述的一些高级功能需要此版本。

这些模板创建的项目具有不同的起点和配置，适用于身份验证、导航和视觉主题等功能。我将保持简单：选择 `Empty` 选项，并在 `Add folders and core references` 部分勾选 `MVC` 复选框，如图所示。这将创建一个基本的 MVC 项目，其中包含最少的预定义内容，并且将作为本书所有示例的起点。点击 `OK` 按钮创建新项目。

![image](img/sq.jpg) **注意** 其他项目模板选项旨在为你的 ASP.NET 项目提供更完整的起点。我不喜欢这些模板，因为它们鼓励开发者将一些重要功能（如身份验证）视为黑盒。本书的目标是让你掌握理解和管理 MVC 应用程序各个方面的知识，因此，在本书的大部分示例中，我将使用 `Empty` 模板——唯一的例外是在第 14 章中，我将展示 MVC 模板添加到新项目中的内容。

一旦 Visual Studio 创建了项目，你会在 `Solution Explorer` 窗口中看到显示的一些文件和文件夹，如图 Figure 2-3 所示。这是新 MVC 项目的默认项目结构，你很快就会了解 Visual Studio 创建的每个文件和文件夹的用途。

![9781430265290_Fig02-03.jpg](img/9781430265290_Fig02-03.jpg)

Figure 2-3. MVC 项目的初始文件和文件夹结构

现在，你可以尝试通过从 `Debug` 菜单中选择 `Start Debugging` 来运行应用程序（如果提示你启用调试，只需点击 `OK` 按钮）。你可以在 Figure 2-4 中看到结果。由于我从空项目模板开始，应用程序不包含任何可运行的内容，因此服务器会生成一个 `404 Not Found Error`。

![9781430265290_Fig02-04.jpg](img/9781430265290_Fig02-04.jpg)

Figure 2-4. 尝试运行空项目

完成后，请务必通过关闭显示错误的浏览器窗口，或返回 Visual Studio 并从 `Debug` 菜单中选择 `Stop Debugging` 来停止调试。

正如你刚刚看到的，Visual Studio 会打开浏览器来显示项目。默认浏览器当然是 Internet Explorer，但你可以通过使用图 Figure 2-5 所示的工具栏来选择你安装的任何浏览器。如图所示，我安装了一系列浏览器，我发现这些浏览器在开发过程中测试 Web 应用程序时非常有用。



![9781430265290_Fig02-05.jpg](img/9781430265290_Fig02-05.jpg)

图 2-5. 更改 Visual Studio 用于运行项目的浏览器

本书将全程使用 Internet Explorer 11，但这仅仅是因为我知道 IE 的安装范围非常广泛。过去，Internet Explorer 对 Web 标准的支持较为随意，但近期的版本在实现 HTML5 标准方面表现良好。Google Chrome 也是开发的不错选择，我倾向于在自己的项目中使用它。

## 添加第一个控制器

在 MVC 架构中，传入的请求由*控制器*处理。在 ASP.NET MVC 中，控制器只是 C# 类（通常继承自框架内置的控制器基类 `System.Web.Mvc.Controller`）。

控制器中的每个公共方法被称为*操作方法*，这意味着你可以通过某个 URL 从 Web 调用它来执行操作。MVC 的惯例是将控制器放在 `Controllers` 文件夹中，Visual Studio 在创建项目时已生成该文件夹。

![image](img/sq.jpg) **提示** 你无需遵循此惯例或大多数其他 MVC 惯例，但我建议你遵循——尤其是因为这有助于你理解本书中的示例。

要向项目添加控制器，请在 Visual Studio 的解决方案资源管理器窗口中右键单击 `Controllers` 文件夹，然后从弹出菜单中选择“添加”和“控制器”，如图 2-6 所示。

![9781430265290_Fig02-06.jpg](img/9781430265290_Fig02-06.jpg)

图 2-6. 向 MVC 项目添加控制器

当“添加支架”对话框出现时，选择“MVC 5 控制器 - 空”选项，如图 2-7 所示，然后单击“添加”按钮。

![9781430265290_Fig02-07.jpg](img/9781430265290_Fig02-07.jpg)

图 2-7. 从“添加支架”对话框中选择空控制器

将出现“添加控制器”对话框。将名称设置为 `HomeController`，然后单击“添加”按钮。此名称体现了几个惯例：控制器的名称应表明其用途；默认控制器名为 `Home`；控制器名称带有 `Controller` 后缀。

![image](img/sq.jpg) **提示** 如果你曾使用早期版本的 Visual Studio 创建 MVC 应用程序，你会注意到此过程略有不同。微软已更改了 Visual Studio 使用预配置类和其他项填充项目的方式。

Visual Studio 将在 `Controllers` 文件夹中创建一个名为 `HomeController.cs` 的新 C# 文件，并打开它进行编辑。我在代码清单 2-1 中列出了 Visual Studio 放入该类文件的默认内容。你可以看到该类名为 `HomeController`，它派生自位于 `System.Web.Mvc` 命名空间中的 `Controller` 类。

***代码清单 2-1***. `HomeController.cs` 文件的默认内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

public ActionResult Index() {
            return View();
        }
    }
}
```

开始使用 MVC 的一个好方法是对控制器类进行一些简单的更改。编辑 `HomeController.cs` 文件中的代码，使其与代码清单 2-2 一致。我已突出显示更改过的语句，以便更易于查看。

***代码清单 2-2***. 修改 `HomeController.cs` 文件

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Hello World";
        }
    }
}
```



这些改动虽然效果不显著，但足以作为一次不错的演示。我将名为 `Index` 的操作方法修改为返回字符串“Hello World”。通过从 Visual Studio 的 `Debug` 菜单中选择 `Start Debugging` 来重新运行项目。浏览器将显示 `Index` 操作方法的结果，如图 2-8 所示。

![9781430265290_Fig02-08.jpg](img/9781430265290_Fig02-08.jpg)

图 2-8. 控制器操作方法输出的结果

![image](img/sq.jpg) **提示** 请注意，Visual Studio 已将浏览器定向到端口 37782。你几乎肯定会看到浏览器请求的 URL 中显示不同的端口号，因为 Visual Studio 在创建项目时会分配一个随机端口。如果查看 Windows 任务栏通知区域，你会找到 IIS Express 的图标。这是完整版 IIS 应用服务器的精简版本，随 Visual Studio 一起提供，用于在开发期间提供 ASP.NET 内容和服务的支持。我将在第 13 章中展示如何将 MVC 项目部署到生产环境。

## 理解路由

除了模型、视图和控制器之外，MVC 应用程序还使用 ASP.NET *路由系统*，该系统决定 URL 如何映射到控制器和操作。当 Visual Studio 创建 MVC 项目时，它会添加一些默认路由以便我们入门。你可以请求以下任意 URL，它们都将被定向到 `HomeController` 的 `Index` 操作：

*   `/`
*   `/Home`
*   `/Home/Index`

因此，当浏览器请求 `http://yoursite/` 或 `http://yoursite/Home` 时，它会返回 `HomeController` 的 `Index` 方法的输出。你可以通过更改浏览器中的 URL 来亲自尝试。目前，它将是 `http://localhost:37782/`，但端口部分可能不同。如果你在 URL 后附加 `/Home` 或 `/Home/Index` 并按回车键，你将看到 MVC 应用程序返回相同的 Hello World 结果。

这是一个遵循 MVC 约定而受益的好例子。在这种情况下，约定是我将有一个名为 `HomeController` 的控制器，并且它将作为我 MVC 应用程序的起点。Visual Studio 为新项目创建的默认路由假定我将遵循此约定。由于我*确实*遵循了约定，因此自动获得了对上述列表中的 URL 的支持。

如果我*没有*遵循约定，则需要修改路由以指向我创建的任何其他控制器。对于这个简单的示例，默认配置就足够了。

![image](img/sq.jpg) **提示** 你可以通过打开 `App_Start` 文件夹中的 `RouteConfig.cs` 文件来查看和编辑路由配置。我将在第 16 章和第 17 章中解释此文件中条目的作用。

## 渲染网页

上一个示例的输出不是 HTML——它只是字符串“Hello World”。为了对浏览器请求生成 HTML 响应，我需要一个*视图*。

### 创建并渲染视图

我需要做的第一件事是修改我的 `Index` 操作方法，如清单 2-3 所示。

**清单 2-3.** 修改控制器以在 `HomeController.cs` 文件中渲染视图

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

public ViewResult Index() {
            return View();
        }
    }
}
```

清单 2-3 中的更改以粗体显示。当从操作方法返回 `ViewResult` 对象时，我是在指示 MVC *渲染*一个视图。我通过调用不带参数的 `View` 方法来创建 `ViewResult`。这告诉 MVC 渲染该操作的*默认*视图。



如果此时运行应用程序，你会看到 MVC 框架试图寻找一个默认视图，如图 2-9 所示的错误信息。

![9781430265290_Fig02-09.jpg](img/9781430265290_Fig02-09.jpg)

图 2-9. MVC 框架试图寻找默认视图

这条错误信息非常有帮助。它不仅说明了 MVC 无法找到操作方法的视图，还显示了它查找的位置。这再次很好地说明了 MVC 的一个约定：视图通过命名约定与操作方法关联。操作方法名为 `Index`，控制器名为 `Home`，从图 2-9 中可以看到，MVC 正在 `Views` 文件夹中尝试查找具有该名称的不同文件。

创建视图最简单的方法是让 Visual Studio 为你完成。在 `HomeController.cs` 文件的代码编辑窗口中，右键单击 `Index` 操作方法定义中的任意位置，然后从弹出菜单中选择“添加视图”，如图 2-10 所示。

![9781430265290_Fig02-10.jpg](img/9781430265290_Fig02-10.jpg)

图 2-10. 请求 Visual Studio 为操作方法创建视图

Visual Studio 会显示“添加视图”对话框，允许你配置将要创建的视图文件的初始内容。将“视图名称”设置为 `Index`（即视图将关联的操作方法的名称——这是另一个约定），将“模板”设置为“空（不含模型）”，并取消选中“创建为分部视图”和“使用布局页”复选框，如图 2-11 所示。暂时不必担心所有这些选项的含义——我将在后续章节中详细解释所有细节。单击“添加”按钮创建新的视图文件。

![9781430265290_Fig02-11.jpg](img/9781430265290_Fig02-11.jpg)

图 2-11. 配置视图文件的初始内容

Visual Studio 将在 `Views/Home` 文件夹中创建一个名为 `Index.cshtml` 的文件。如果实际效果并非如此，请删除你创建的文件并重试。这是 MVC 框架的另一个约定：视图放置在 `Views` 文件夹中，并按与它们关联的控制器名称组织到相应的子文件夹中。

![image](img/sq.jpg) **提示** `.cshtml` 文件扩展名表示将由 Razor 处理的 C# 视图。早期版本的 MVC 依赖于 ASPX 视图引擎，其视图文件扩展名为 `.aspx`。

我让你在“添加视图”对话框中输入的值的效果是，告诉 Visual Studio 创建最基本的视图，其内容如代码清单 2-4 所示。

***代码清单 2-4***. `Index.cshtml` 文件的初始内容

```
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
    </div>
</body>
</html>
```

Visual Studio 会打开 `Index.cshtml` 文件进行编辑。你会看到该文件主要包含 HTML。例外部分是如下所示的内容：

```
...
@{
    Layout = null;
}
...
```

这是一个将由 Razor 视图引擎解释的表达式，该引擎处理视图内容并生成发送到浏览器的 HTML。这是一个简单的 Razor 表达式，它告诉 Razor 我选择不使用布局，布局类似于将发送到浏览器的 HTML 的模板（我将在第 5 章中描述）。我暂时先忽略 Razor，稍后再回来讨论。请对 `Index.cshtml` 文件进行代码清单 2-5 中以粗体显示的添加。

***代码清单 2-5***. 在 `Index.cshtml` 文件中添加视图 HTML

```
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
        Hello World (from the view)
    </div>
</body>
</html>
```

添加的内容显示了另一个简单的消息。从“调试”菜单中选择“开始调试”来运行应用程序并测试视图。你应该会看到类似于图 2-12 的内容。

![9781430265290_Fig02-12.jpg](img/9781430265290_Fig02-12.jpg)

图 2-12. 测试视图

当我第一次编辑 `Index` 操作方法时，它返回了一个字符串值。这意味着 MVC 除了将字符串值原样传递给浏览器外，什么也没做。现在 `Index` 方法返回一个 `ViewResult`，MVC 框架会渲染一个视图并返回它生成的 HTML。我没有告诉 MVC 应该使用哪个视图，因此它使用命名约定自动找到了一个。该约定是：视图的名称与操作方法名称相同，并包含在以控制器命名的文件夹中：`/Views/Home/Index.cshtml`。

除了字符串和 `ViewResult` 对象之外，我还可以从操作方法返回其他结果。例如，如果我返回一个 `RedirectResult`，浏览器将被重定向到另一个 URL。如果我返回一个 `HttpUnauthorizedResult`，则会强制用户登录。这些对象统称为*操作结果*，它们都派生自 `ActionResult` 类。操作结果系统允许我们在操作中封装和重用常见的响应。我将在第 17 章中详细介绍它们并展示更复杂的用法。

## 添加动态输出

Web 应用程序平台的全部意义在于构建和显示*动态*输出。在 MVC 中，控制器的工作是构建一些数据并将其传递给视图，视图负责将其渲染为 HTML。

将数据从控制器传递到视图的一种方法是使用 `ViewBag` 对象，它是 `Controller` 基类的一个成员。`ViewBag` 是一个动态对象，你可以为其分配任意属性，从而使这些值在随后渲染的任何视图中可用。代码清单 2-6 演示了在 `HomeController.cs` 文件中以这种方式传递一些简单的动态数据。

***代码清单 2-6***. 在 `HomeController.cs` 文件中设置一些视图数据

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View();
        }
    }
}
```

当我为 `ViewBag.Greeting` 属性赋值时，就为视图提供了数据。`Greeting` 属性在我赋值的那一刻才存在——这使我能够以自由流畅的方式将数据从控制器传递到视图，而无需提前定义类。我在视图中再次引用 `ViewBag.Greeting` 属性来获取数据值，如代码清单 2-7 所示，该清单显示了 `Index.cshtml` 文件中的相应更改。

***代码清单 2-7***. 在 `Index.cshtml` 文件中检索 `ViewBag` 数据值

```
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
        @ViewBag.Greeting World (from the view)
    </div>
</body>
</html>
```



### MVC 视图的补充内容

清单 2-7 中新增的内容是一个 Razor 表达式。当我在控制器的 `Index` 方法中调用 `View` 方法时，MVC 框架会定位到 `Index.cshtml` 视图文件，并让 Razor 视图引擎解析该文件的内容。Razor 会查找并处理类似我在清单中添加的表达式。在此示例中，处理表达式意味着将操作方法中分配给 `ViewBag.Greeting` 属性的值插入到视图中。

属性名 `Greeting` 并无特殊之处；你可以将其替换为任何属性名，只要控制器中使用的名称与视图中使用的名称一致，其效果完全相同。你可以通过为多个属性赋值，将多个数据值从控制器传递到视图。启动项目即可看到这些更改的效果，如图 2-13 所示。

![9781430265290_Fig02-13.jpg](img/9781430265290_Fig02-13.jpg)

图 2-13 MVC 的动态响应

## 创建简单的数据输入应用程序

在本章的剩余部分，我将通过构建一个简单的数据输入应用程序，来探索更多 MVC 的基本特性。在本节中，我会加快节奏。我的目标是演示 MVC 的实际应用，因此会跳过一些关于幕后工作原理的解释。但别担心，我将在后续章节中深入探讨这些主题。

### 场景设定

假设一位朋友决定举办一场跨年晚会，她请我创建一个 Web 应用，以便受邀者能够在线回复（RSVP）。她提出了四个关键功能：

*   一个展示晚会信息的主页
*   一个可用于回复的表格
*   对回复表格进行验证，并显示一个感谢页面
*   回复完成后，通过电子邮件发送给晚会主办方

在接下来的章节中，我将基于本章开头创建的 MVC 项目进行构建，并添加这些功能。通过应用之前介绍的内容，我可以先完成列表中的第一项：在现有视图中添加一些 HTML 代码，以展示晚会的详细信息。清单 2-8 展示了我在 `Views/Home/Index.cshtml` 文件中添加的内容。

**清单 2-8** 在 `Index.cshtml` 文件中显示晚会详情

```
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
        @ViewBag.Greeting World (from the view)
       <p>We're going to have an exciting party.<br />
       (To do: sell it better. Add pictures or something.)
       </p>
    </div>
</body>
</html>
```

我已经迈出了第一步。如果你运行该应用程序，将会看到晚会的详细信息——好吧，目前只是占位符，但你明白我的意思——如图 2-14 所示。

![9781430265290_Fig02-14.jpg](img/9781430265290_Fig02-14.jpg)

图 2-14 向视图 HTML 添加内容

## 设计数据模型

在 MVC 中，*M* 代表*模型*，它是应用程序最重要的部分。模型是对现实世界对象、过程和规则的表示，这些对象、过程和规则定义了应用程序的主题，即*领域*。模型（通常称为*领域模型*）包含构成应用程序世界的 C# 对象（称为*领域对象*）以及操作这些对象的方法。视图和控制器以一致的方式将领域暴露给客户端，一个设计良好的 MVC 应用程序始于一个设计良好的模型，然后以此为焦点添加控制器和视图。

对于 `PartyInvites` 应用程序，我不需要复杂的模型，因为它是一个非常简单的应用程序，我只需要创建一个领域类，我将其命名为 `GuestResponse`。该对象将负责存储、验证和确认回复。

### 添加模型类

MVC 的惯例是将构成模型的类放在 `Models` 文件夹中，Visual Studio 在初始项目设置时已创建了该文件夹。在解决方案资源管理器窗口中右键单击 `Models`，从弹出菜单中选择“添加”，然后选择“类”。将文件名设置为 `GuestResponse.cs`，然后单击“添加”按钮创建该类。编辑类的内容，使其与 清单 2-9 一致。

![image](img/sq.jpg) **提示** 如果你没有看到“类”菜单项，那么可能是你让 Visual Studio 调试器保持运行状态。Visual Studio 在运行应用程序时会限制你对项目所做的更改。

**清单 2-9** 在 `GuestResponse.cs` 文件中定义的 `GuestResponse` 领域类

```
namespace PartyInvites.Models {
    public class GuestResponse {
        public string Name { get; set; }
        public string Email { get; set; }
        public string Phone { get; set; }
        public bool? WillAttend { get; set; }
    }
}
```

![image](img/sq.jpg) **提示** 你可能已经注意到 `WillAttend` 属性是一个*可为空*的布尔值，这意味着它可以是 `true`、`false` 或 `null`。我将在本章后面的“添加验证”部分解释这样做的理由。

### 链接操作方法

我的应用程序目标之一是包含一个回复表单，因此我需要从 `Index.cshtml` 视图中添加一个指向该表单的链接，如 清单 2-10 所示。

**清单 2-10** 在 `Index.cshtml` 文件中添加指向回复表单的链接

```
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
        @ViewBag.Greeting World (from the view)
       <p>We're going to have an exciting party.<br />
       (To do: sell it better. Add pictures or something.)
       </p>
       @Html.ActionLink("RSVP Now", "RsvpForm")
    </div>
</body>
</html>
```

`Html.ActionLink` 是一个 HTML *辅助方法*。MVC 框架附带了一组内置的辅助方法，用于方便地渲染 HTML 链接、文本输入框、复选框、选择框和其他类型的内容。`ActionLink` 方法接受两个参数：第一个是链接中显示的文本，第二个是用户点击链接时要执行的操作。我将在第 21 章 到第 23 章 中介绍完整的 HTML 辅助方法集。启动项目即可看到辅助方法创建的链接，如图 2-15 所示。

![9781430265290_Fig02-15.jpg](img/9781430265290_Fig02-15.jpg)

图 2-15 向视图添加链接

如果你将鼠标悬停在浏览器中的链接上，你会看到该链接指向 `http://yourserver/Home/RsvpForm`。`Html.ActionLink` 方法检查了应用程序的 URL 路由配置，并确定 `/Home/RsvpForm` 是名为 `HomeController` 的控制器上名为 `RsvpForm` 的操作的 URL。

![image](img/sq.jpg) **提示** 请注意，与传统的 ASP.NET 应用程序不同，MVC URL 并不对应物理文件。每个操作方法都有自己的 URL，MVC 使用 ASP.NET 路由系统将这些 URL 转换为操作。

### 创建操作方法

如果你点击该链接，将会看到 404 Not Found 错误。这是因为我还没有创建与 `/Home/RsvpForm` URL 对应的操作方法。为此，我将在 `HomeController` 类中添加一个名为 `RsvpForm` 的方法，如 清单 2-11 所示。



***清单 2-11***。在 `HomeController.cs` 文件中添加新的操作方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View();
        }

public ViewResult RsvpForm() {
            return View();
        }
    }
}
```

添加强类型视图

我将为 `RsvpForm` 操作方法添加一个视图，但方式略有不同——我将创建一个*强类型*视图。强类型视图旨在呈现特定的领域类型，如果我指定了要处理的类型（此处为 `GuestResponse`），MVC 可以创建一些有用的快捷方式来简化操作。

![image](img/sq.jpg) **注意** 在继续操作之前，请确保你的 MVC 项目已编译。如果你已创建 `GuestResponse` 类但尚未编译，MVC 将无法为此类型创建强类型视图。要编译应用程序，请从 Visual Studio 的“生成”菜单中选择“生成解决方案”。

在代码编辑器中右键单击 `RsvpForm` 方法，然后从弹出菜单中选择“添加视图”，打开“添加视图”对话框。确保视图名称设置为 `RsvpForm`，将模板设置为“空”，并从模型类的下拉列表中选择 `GuestResponse`。保持视图选项复选框未选中状态，如图 2-16 所示。

![9781430265290_Fig02-16.jpg](img/9781430265290_Fig02-16.jpg)

图 2-16。向项目添加新视图

单击“添加”按钮，Visual Studio 将在 `Views/Home` 文件夹中创建一个名为 `RvspForm.cshtml` 的新文件，并打开它进行编辑。你可以在清单 2-12 中看到初始内容。这是另一个骨架 HTML 文件，但它包含一个 `@model` Razor 表达式。稍后你将看到，这是强类型视图及其便利性的关键。

***清单 2-12***。`RsvpForm.cshtml` 文件的初始内容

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
</head>
<body>
    <div>
    </div>
</body>
</html>
```

![image](img/sq.jpg) **提示** 创建视图时选择或勾选的选项决定了视图文件的初始内容，但也仅此而已。例如，你只需在代码编辑器中添加或删除 `@model` 指令，即可从常规视图切换为强类型视图。

构建表单

现在我已经创建了强类型视图，可以构建 `RsvpForm.cshtml` 的内容，使其成为用于编辑 `GuestResponse` 对象的 HTML 表单，如清单 2-13 所示。

***清单 2-13***。在 `RsvpForm.cshtml` 文件中创建表单视图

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
</head>
<body>
    @using (Html.BeginForm()) {
        <p>你的名字：@Html.TextBoxFor(x => x.Name) </p>
        <p>你的邮箱：@Html.TextBoxFor(x => x.Email)</p>
        <p>你的电话：@Html.TextBoxFor(x => x.Phone)</p>
        <p>
            你会参加吗？
            @Html.DropDownListFor(x => x.WillAttend, new[] {
                new SelectListItem() {Text = "是的，我会参加",
                    Value = bool.TrueString},
                new SelectListItem() {Text = "不，我来不了",
                    Value = bool.FalseString}
            }, "选择一个选项")
        </p>
        <input type="submit" value="提交 RSVP" />
    }
</body>
</html>
```



对于`GuestResponse`模型类的每个属性，我使用一个 HTML 辅助器方法来渲染合适的 HTML 输入控件。这些方法允许你通过 lambda 表达式选择输入元素关联的属性，如下所示：

```
...
@Html.TextBoxFor(x => x.Phone)
...
```

HTML `TextBoxFor` 辅助器方法会生成一个输入元素的 HTML，将 `type` 参数设置为 `text`，并将 `id` 和 `name` 属性设置为 `Phone`（所选领域类属性的名称），如下所示：

```
<input id="Phone" name="Phone" type="text" value="" />
```

这个便捷功能之所以有效，是因为 `RsvpForm` 视图是强类型的，并且我已经告诉 MVC，`GuestResponse` 是我希望用此视图渲染的类型。这为 HTML 辅助器方法提供了所需的信息，使其能够通过 `@model` 表达式理解我要从哪个数据类型读取属性。

如果你不熟悉 C# lambda 表达式，不必担心。我在第 4 章中提供了概述，但使用 lambda 表达式的一种替代方法是将模型类型属性的名称作为字符串引用，如下所示：

```
...
@Html.TextBox("Email")
...
```

我发现 lambda 表达式技术可以防止我输错模型类型属性的名称，因为 Visual Studio IntelliSense 会弹出并让我自动选择属性，如图 2-17 所示。

![9781430265290_Fig02-17.jpg](img/9781430265290_Fig02-17.jpg)

图 2-17. HTML 辅助器方法中 lambda 表达式的 Visual Studio IntelliSense

另一个便捷的辅助器方法是 `Html.BeginForm`，它会生成一个配置为回发到操作方法的 HTML 表单元素。由于我没有向辅助器方法传递任何参数，它假定我想回发到请求 HTML 文档的同一 URL。一个巧妙的技巧是将此包装在 C# `using` 语句中，如下所示：

```
...
@using (Html.BeginForm()) {
    ... 表单内容放在这里 ...
}
...
```

通常，这样应用时，`using` 语句确保对象在超出作用域时被释放。例如，它常用于数据库连接，以确保查询完成后立即关闭连接。（`using` 关键字的这种应用与将命名空间中的类引入类作用域的类型不同。）

`Html.BeginForm` 辅助器方法不是释放对象，而是在超出作用域时关闭 HTML 表单元素。这意味着 `Html.BeginForm` 辅助器方法会创建表单元素的两个部分，如下所示：

```
<form action="/Home/RsvpForm" method="post">
    ... 表单内容放在这里 ...
</form>
```

如果你不熟悉 C# 对象的释放，不必担心。这里的重点是演示如何使用 HTML 辅助器方法创建表单。

### 设置起始 URL

Visual Studio 会出于好意，让浏览器根据当前正在编辑的视图请求一个 URL。这是一个碰运气的功能，因为当你编辑其他类型的文件时它不起作用，而且在大多数复杂的 Web 应用中，你不能随意跳转到任何位置。

要为浏览器设置一个固定的请求 URL，请从 Visual Studio 的**项目**菜单中选择 **PartyInvites 属性**，选择 **Web** 部分，并在**启动操作**类别中勾选**特定页面**选项，如图 2-18 所示。你无需在字段中输入值——Visual Studio 会请求项目的默认 URL，该 URL 将指向 `Home` 控制器的 `Index` 操作方法。（我将在第 15 章和第 16 章中向你展示如何使用 URL 路由系统更改默认映射。）

![9781430265290_Fig02-18.jpg](img/9781430265290_Fig02-18.jpg)

图 2-18. 设置项目的默认起始 URL

当你运行应用程序并单击 **RSVP Now** 链接时，可以在 `RsvpForm` 视图中看到该表单。图 2-19 显示了结果。

![9781430265290_Fig02-19.jpg](img/9781430265290_Fig02-19.jpg)

图 2-19. `RspvForm` 视图

## 处理表单

我还没有告诉 MVC 当表单被发布到服务器时我想要做什么。目前，单击 **Submit RSVP** 按钮只会清除你在表单中输入的任何值。这是因为表单回发到 `Home` 控制器中的 `RsvpForm` 操作方法，而该方法只是告诉 MVC 再次渲染视图。

![image](img/sq.jpg) **注意** 你可能会惊讶于当视图再次渲染时输入数据会丢失。如果是这样，你可能一直在使用 ASP.NET Web Forms 开发应用程序，它会自动保留这种情况下的数据。我将很快向你展示如何使用 MVC 实现相同的效果。

为了接收和处理提交的表单数据，我将使用一个巧妙的功能。我将添加第二个 `RsvpForm` 操作方法，以创建以下内容：

*   **一个响应 HTTP GET 请求的方法**：GET 请求是浏览器在每次有人单击链接时通常发出的请求。此版本的操作方法将负责在有人首次访问 `/Home/RsvpForm` 时显示初始空白表单。
*   **一个响应 HTTP POST 请求的方法**：默认情况下，使用 `Html.BeginForm()` 渲染的表单由浏览器作为 POST 请求提交。此版本的操作方法将负责接收提交的数据并决定如何处理它。

在单独的 C# 方法中处理 GET 和 POST 请求有助于保持控制器代码的整洁，因为这两种方法具有不同的职责。两个操作方法都由相同的 URL 调用，但 MVC 会根据我处理的是 GET 还是 POST 请求来确保调用适当的方法。清单 2-14 显示了我对 `HomeController` 类所做的更改。

**清单 2-14**。在 `HomeController.cs` 文件中添加支持 POST 请求的操作方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using PartyInvites.Models;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View();
        }

[HttpGet]
        public ViewResult RsvpForm() {
            return View();
        }

[HttpPost]
        public ViewResult RsvpForm(GuestResponse guestResponse) {
            // TODO: 向派对组织者发送电子邮件回复
            return View("Thanks", guestResponse);
        }
    }
}
```

我已将 `HttpGet` 属性添加到现有的 `RsvpForm` 操作方法中。这告诉 MVC 此方法应仅用于 GET 请求。然后，我添加了一个重载版本的 `RsvpForm`，它接受一个 `GuestResponse` 参数并应用了 `HttpPost` 属性。该属性告诉 MVC 新方法将处理 POST 请求。我还导入了 `PartyInvites.Models` 命名空间——这只是为了让我能够引用 `GuestResponse` 模型类型，而无需限定类名。我将在以下部分解释这些添加到清单中的内容是如何工作的。

### 使用模型绑定

`RsvpForm` 操作方法的第一个重载渲染与之前相同的视图——`RsvpForm.cshtml` 文件——以生成图 2-18 中所示的表单。

第二个重载由于参数而更有趣，但考虑到该操作方法将响应 HTTP POST 请求而被调用，并且 `GuestResponse` 类型是一个 C# 类，这两者是如何关联的呢？



答案就是**模型绑定**，这是一个极其有用的 MVC 特性，它解析传入的数据，并使用 HTTP 请求中的键/值对来填充领域模型类型的属性。这个过程与使用 HTML 辅助方法相反；也就是说，在创建要发送给客户端的表单数据时，我生成了 HTML 输入元素，其中`id`和`name`属性的值源自模型类的属性名。

相比之下，使用模型绑定时，输入元素的名称用于设置模型类实例中属性的值，然后该实例被传递给支持 POST 的操作方法。

模型绑定是一个强大且可自定义的特性，它消除了直接处理 HTTP 请求的繁琐和辛劳，让我们能够使用 C#对象，而不是处理`Request.Form[]`和`Request.QueryString[]`值。作为参数传递给操作方法的`GuestResponse`对象会自动填充表单字段中的数据。我将在第 24 章中深入探讨模型绑定的细节，包括如何自定义它。

## 渲染其他视图

`RsvpForm`操作方法的第二个重载还演示了如何告诉 MVC 渲染特定视图以响应请求，而不是默认视图。以下是相关语句：

```
...
return View("Thanks", guestResponse);
...
```

对`View`方法的这个调用告诉 MVC 查找并渲染一个名为`Thanks`的视图，并将`GuestResponse`对象传递给该视图。要创建我指定的视图，请右键单击`HomeController`中的任何方法，从弹出菜单中选择“添加视图”，然后使用“添加视图”对话框创建一个名为`Thanks`的强类型视图，该视图使用`GuestResponse`模型类，并基于“空”模板。（如果需要，请参阅“添加强类型视图”部分以获取分步详细信息）。Visual Studio 将创建视图为`Views/Home/Thanks.cshtml`。编辑新视图，使其与清单 2-15 匹配——我已突出显示需要添加的标记。

***清单 2-15***。`Thanks.cshtml`文件的内容

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Thanks</title>
</head>
<body>
    <div>
        <h1>Thank you, @Model.Name!</h1>
        @if (Model.WillAttend == true) {
            @:It's great that you're coming. The drinks are already in the fridge!
        } else {
            @:Sorry to hear that you can't make it, but thanks for letting us know.
        }
    </div>
</body>
</html>
```

`Thanks`视图使用 Razor 根据我在`RsvpForm`操作方法中传递给`View`方法的`GuestResponse`属性的值来显示内容。Razor 的`@model`表达式指定了视图强类型化的领域模型类型。要访问领域对象中属性的值，我使用`Model.PropertyName`。例如，要获取`Name`属性的值，我调用`Model.Name`。如果 Razor 语法看起来难以理解，请不要担心——我将在第 5 章中更详细地解释它。

现在我已经创建了`Thanks`视图，就有了一个使用 MVC 处理表单的基本工作示例。在 Visual Studio 中启动应用程序，单击“RSVP Now”链接，向表单添加一些数据，然后单击“Submit RSVP”按钮。您将看到如图 2-20 所示的结果（如果您的名字不是 Joe 或者您表示无法参加，结果会有所不同）。

![9781430265290_Fig02-20.jpg](img/9781430265290_Fig02-20.jpg)

图 2-20。`Thanks`视图

## 添加验证

现在我可以向应用程序添加验证了。没有验证，用户可能会输入无意义的数据，甚至提交空表单。在 MVC 应用程序中，验证通常应用于领域模型，而不是用户界面。这意味着我可以在一个地方定义验证标准，并在应用程序中使用该模型类的任何地方生效。ASP.NET MVC 支持使用`System.ComponentModel.DataAnnotations`命名空间中的属性定义的**声明式验证规则**，这意味着验证约束是使用标准的 C#属性特性来表达的。清单 2-16 展示了如何将这些属性应用于`GuestResponse`模型类。

***清单 2-16***。在`GuestResponse.cs`文件中应用验证

```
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

验证规则以粗体显示。MVC 会自动检测这些属性，并在模型绑定过程中使用它们来验证数据。请注意，我导入了包含验证的命名空间，这样我就可以引用它们而无需限定其名称。

![image](img/sq.jpg) **提示** 如前所述，我对`WillAttend`属性使用了可为空的`bool`。这样做是为了能够应用`Required`验证属性。如果我使用了常规的`bool`，那么通过模型绑定接收到的值只能是`true`或`false`，并且我无法判断用户是否选择了值。可为空的`bool`有三个可能的值：`true`、`false`和`null`。如果用户没有选择值，将使用`null`值，这会导致`Required`属性报告验证错误。这是一个很好的例子，展示了 MVC 框架如何优雅地将 C#特性与 HTML 和 HTTP 融合在一起。

我使用控制器类中的`ModelState.IsValid`属性来检查是否存在验证问题。清单 2-17 展示了我在`Home`控制器类中支持 POST 的`RsvpForm`操作方法中是如何做到这一点的。

***清单 2-17***。在`HomeController.cs`文件中检查表单验证错误

```
...
[HttpPost]
public ViewResult RsvpForm(GuestResponse guestResponse) {
    if (ModelState.IsValid) {
        // TODO: Email response to the party organizer
        return View("Thanks", guestResponse);
    } else {
        // there is a validation error
        return View();
    }
}
...
```

如果没有验证错误，我告诉 MVC 渲染`Thanks`视图，就像我之前做的那样。如果*有*验证错误，我通过调用不带任何参数的`View`方法重新渲染`RsvpForm`视图。

仅仅在出错时显示表单是没有帮助的——我还需要向用户提供一些关于问题是什么以及为什么我无法接受他们表单提交的指示。我通过在`RsvpForm`视图中使用`Html.ValidationSummary`辅助方法来做到这一点，如清单 2-18 所示。

***清单 2-18***。在`RsvpForm.cshtml`文件中使用`Html.ValidationSummary`辅助方法

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>
```



```html
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>RsvpForm</title>
</head>
<body>
    @using (Html.BeginForm()) {
        @Html.ValidationSummary()
        <p>Your name: @Html.TextBoxFor(x => x.Name) </p>
        <p>Your email: @Html.TextBoxFor(x => x.Email)</p>
        <p>Your phone: @Html.TextBoxFor(x => x.Phone)</p>
        <p>
            Will you attend?
            @Html.DropDownListFor(x => x.WillAttend, new[] {
                new SelectListItem() {Text = "Yes, I'll be there",
                    Value = bool.TrueString},
                new SelectListItem() {Text = "No, I can't come",
                    Value = bool.FalseString}
            }, "Choose an option")
        </p>
        <input type="submit" value="Submit RSVP" />
    }
</body>
</html>
```

如果没有错误，`Html.ValidationSummary` 方法会在表单中创建一个隐藏的列表项作为占位符。MVC 会使该占位符可见，并添加由验证特性定义的错误消息。你可以在图 2-21 中看到其显示效果。

![9781430265290_Fig02-21.jpg](img/9781430265290_Fig02-21.jpg)

图 2-21. 验证摘要

只有当应用于 `GuestResponse` 类的所有验证约束都得到满足时，用户才会看到“感谢”视图。请注意，当视图与验证摘要一起渲染时，表单中输入的数据被保留并再次显示。这是模型绑定功能的另一个好处，它简化了表单数据的处理。

![image](img/sq.jpg) **注意** 如果你使用过 ASP.NET Web Forms，你会知道 Web Forms 有一个*服务器控件*的概念，它通过将值序列化到一个名为 `__VIEWSTATE` 的隐藏表单字段中来保持状态。ASP.NET MVC 模型绑定与 Web Forms 的服务器控件、回发或视图状态概念无关。ASP.NET MVC 不会在你的渲染 HTML 页面中注入一个隐藏的 `__VIEWSTATE` 字段。

## 高亮无效字段

创建文本框、下拉列表和其他元素的 HTML 辅助方法具有一个便捷功能，可与模型绑定结合使用。用于保留用户在表单中输入数据的相同机制，也可用于高亮显示未通过验证检查的单个字段。

当模型类属性验证失败时，HTML 辅助方法会生成略有不同的 HTML。例如，以下是在没有验证错误时调用 `Html.TextBoxFor(x => x.Name)` 生成的 HTML：

```
<input data-val="true" data-val-required="Please enter your name" id="Name" name="Name"
    type="text" value="" />
```

以下是当用户未提供值时（这是一个验证错误，因为我在 `GuestResponse` 模型类的 `Name` 属性上应用了 `Required` 特性）同一调用生成的 HTML：

```
<input class="input-validation-error" data-val="true" data-val-required="Please enter your name" id="Name" name="Name" type="text" value="" />
```

我用粗体标出了差异：辅助方法向 `input` 元素添加了一个名为 `input-validation-error` 的类。我可以利用此功能，创建一个包含针对此类以及其他由不同 HTML 辅助方法应用的类的 CSS 样式的样式表。

MVC 项目中的惯例是，静态内容（如 CSS 样式表）放置在名为 `Content` 的文件夹中。通过在解决方案资源管理器中右键单击 `PartyInvites` 项，从菜单中选择“添加”![image](img/arrow.jpg)“新建文件夹”，并将名称设置为 `Content` 来创建此文件夹。

要创建 CSS 文件，请右键单击新创建的 `Content` 文件夹，从菜单中选择“添加”![image](img/arrow.jpg)“新建项”，然后从项目模板集中选择“样式表”。将新文件的名称设置为 `Styles.css`，如图 2-22 所示。

![9781430265290_Fig02-22.jpg](img/9781430265290_Fig02-22.jpg)

图 2-22. 创建新样式表

单击“添加”按钮，Visual Studio 将创建 `Content/Styles.css` 文件。将新文件的内容设置为与清单 2-19 匹配。

**清单 2-19**. `Styles.css` 文件的内容

```
.field-validation-error    {color: #f00;}
.field-validation-valid    { display: none;}
.input-validation-error    { border: 1px solid #f00; background-color: #fee; }
.validation-summary-errors { font-weight: bold; color: #f00;}
.validation-summary-valid  { display: none;}
```

要使用此样式表，我在 `RsvpForm` 视图的 `head` 部分添加了一个新引用，如清单 2-20 所示。你可以像在常规静态 HTML 文件中一样向视图添加 `link` 元素，不过在第 27 章中，我将介绍 *bundles* 功能，该功能允许将 JavaScript 和 CSS 样式表合并，并通过单个 HTTP 请求传送到浏览器。

![image](img/sq.jpg) **提示** 你可以从解决方案资源管理器窗口拖动 JavaScript 和 CSS 文件，并将其放到代码编辑器上。Visual Studio 会为你选择的文件创建 `script` 和 `link` 元素。

**清单 2-20**. 在 `RsvpForm.cshtml` 文件中添加 `Link` 元素

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link rel="stylesheet" type="text/css" href="∼/Content/Styles.css" />
    <title>RsvpForm</title>
</head>
<body>
    @using (Html.BeginForm()) {
        @Html.ValidationSummary()
        <p>Your name: @Html.TextBoxFor(x => x.Name) </p>
        <p>Your email: @Html.TextBoxFor(x => x.Email)</p>
        <p>Your phone: @Html.TextBoxFor(x => x.Phone)</p>
        <p>
            Will you attend?
            @Html.DropDownListFor(x => x.WillAttend, new[] {
                new SelectListItem() {Text = "Yes, I'll be there",
                    Value = bool.TrueString},
                new SelectListItem() {Text = "No, I can't come",
                    Value = bool.FalseString}
            }, "Choose an option")
        </p>
        <input type="submit" value="Submit RSVP" />
    }
</body>
</html>
```

![image](img/sq.jpg) **提示** 如果你直接从 MVC 3 迁移到 MVC 5，你可能期望我们通过将 `href` 属性指定为 `@Href("∼/Content/Site.css")` 或 `@Url.Content("∼/Content/Site.css")` 来将 CSS 文件添加到视图中。从 MVC 4 开始，Razor 会检测以 `∼/` 开头的属性，并自动为你插入 `@Href` 或 `@Url` 调用。

应用样式表后，当提交的数据导致验证错误时，将显示更直观的验证错误，如图 2-23 所示。

![9781430265290_Fig02-23.jpg](img/9781430265290_Fig02-23.jpg)

图 2-23. 自动高亮显示的验证错误

## 样式化内容

应用程序的基本功能已经就位——除了发送电子邮件，我稍后会讲到——但整体外观相当简陋。虽然这是一本专注于服务器端开发的书籍，但微软已经采用了许多开源库，并将它们包含在一些 Visual Studio 项目模板中。

我不喜欢这些模板，但我确实喜欢它们使用的一些库，MVC 5 中新增的库之一是 Bootstrap，这是一个最初由 Twitter 开发的优秀 CSS 库，现已得到广泛使用。
```


### 使用 NuGet 安装 Bootstrap

当然，你不必非得使用 Visual Studio 项目模板才能使用像 `Bootstrap` 这样的库。你可以直接从项目网站下载文件，或者使用集成在 Visual Studio 中的 `NuGet`，它提供了一个预打包软件的目录，可以自动下载和安装。`NuGet` 最好的特性之一是其管理包之间依赖关系的能力，例如，如果你安装 `Bootstrap`，`NuGet` 也会下载并安装某些 `Bootstrap` 功能所依赖的 `jQuery`。

### 使用 NuGet 安装 Bootstrap

要安装 `Bootstrap` 包，请从 Visual Studio 的 `工具` 菜单中选择 `库程序包管理器` ![image](img/arrow.jpg) `程序包管理器控制台`。Visual Studio 将打开 `NuGet` 命令行。输入以下命令并按回车键：

```
Install-Package -version 3.0.0 bootstrap
```

`Install-Package` 命令指示 `NuGet` 下载一个包及其依赖项，并将它们添加到项目中。我想要的包名是 `bootstrap`，你可以从 `NuGet` 网站 ([`www.nuget.org`](http://www.nuget.org)) 或使用 Visual Studio 的 `NuGet` 用户界面（选择 `工具` ![image](img/arrow.jpg) `库程序包管理器` ![image](img/arrow.jpg) `管理解决方案的 NuGet 程序包`）来搜索包名。

我使用了 `–version` 来指定我想要 `Bootstrap` 版本 3，这是在我撰写本文时可用的最新稳定版本。如果不使用 `–version`，`NuGet` 会下载该包的最新版本，但我希望确保你能完全按照我展示的方式重现示例，因此安装特定版本有助于我保证一致性。

`NuGet` 将下载 `Bootstrap` 及其依赖的 `jQuery` 所需的所有文件。CSS 文件会被添加到 `Content` 文件夹，并创建一个 `Scripts` 文件夹（这是 MVC 中 JavaScript 文件的标准位置），其中填充了 `Bootstrap` 和 `jQuery` 文件。（还会创建一个 `fonts` 文件夹——这是 `Bootstrap` 排版功能的一个特性，它期望文件位于特定位置）。

![image](img/sq.jpg) **注意** 我在本章中向你展示 `Bootstrap` 的原因是为了说明 MVC 框架生成的 HTML 可以多么容易地与流行的 CSS 和 JavaScript 库一起使用。然而，我不想失去对服务器端开发的关注，因此如果你想了解使用 MVC 框架进行*客户端*开发的完整细节，请参阅我的书 *Pro ASP.NET MVC 5 Client*，该书将于 2014 年由 Apress 出版。

### 为 Index 视图设置样式

基本的 `Bootstrap` 功能通过将类应用于与 `Content` 文件夹中添加的文件中定义的 CSS 选择器相对应的元素来实现。你可以从 [`getbootstrap.com`](http://getbootstrap.com) 获取 `Bootstrap` 定义的类的完整详细信息，但你可以从 清单 2-21 中看到我如何将一些基本样式应用于 `Index.cshtml` 视图文件。

**清单 2-21.** 将 Bootstrap 添加到 `Index.cshtml` 文件

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <title>Index</title>
    <style>
        .btn a { color: white; text-decoration: none}
        body { background-color: #F1F1F1; }
    </style>
</head>
<body>
    <div class="text-center">
        <h2>We're going to have an exciting party!</h2>
        <h3>And you are invited</h3>
        <div class="btn btn-success">
            @Html.ActionLink("RSVP Now", "RsvpForm")
        </div>
    </div>
</body>
</html>
```

我为 `Content` 文件夹中的 `bootstrap.css` 和 `bootstrap-theme.css` 文件添加了 `link` 元素。这些是该库提供基本 CSS 样式所需的 `Bootstrap` 文件，并且在 `Scripts` 文件夹中有对应的 JavaScript 文件，但本章中我不会用到它。我还定义了一个 `style` 元素，用于设置 `body` 元素的背景颜色以及 `a` 元素的文本样式。

![image](img/sq.jpg) **提示** 你会注意到 `Content` 文件夹中的每个 `Bootstrap` 文件都有一个带有前缀 `min` 的孪生文件——例如，`bootstrap.css` 和 `bootstrap.min.cs`。在将应用程序部署到生产环境时，通常的做法是*压缩* JavaScript 和 CSS 文件，这是一个删除所有空白字符的过程，对于 JavaScript，还会用更短的标签替换函数和变量名。压缩的目的是减少将内容传送到浏览器所需的带宽，在第 27 章中，我将描述 ASP.NET 自动管理此过程的功能。对于本章——以及本书中的大多数其他章节——我将使用常规文件，这是开发和测试期间的常见做法。

导入 `Bootstrap` 样式并定义了我自己的一些样式后，我需要为元素设置样式。这是一个简单的示例，因此我只需要使用三个 `Bootstrap` CSS 类：`text-center`、`btn` 和 `btn-success`。

`text-center` 类使元素及其子元素的内容居中。`btn` 类将按钮、`input` 或 `a` 元素样式化为漂亮的按钮，而 `btn-success` 则指定了我想要的按钮颜色范围。按钮的颜色取决于所使用的主题——我使用的是默认主题（由 `bootstrap-theme.css` 文件定义），但通过在线搜索可以找到无数替代方案。你可以在图 2-24 中看到我创建的效果。

![9781430265290_Fig02-24.jpg](img/9781430265290_Fig02-24.jpg)

图 2-24. 为 Index 视图设置样式

你显然会看出我不是一个网页设计师。事实上，小时候，我因为完全没有艺术天赋而被免除了美术课。这带来了一个令人高兴的结果，即有了更多的时间上数学课，但也意味着我的艺术技能从未超过普通 10 岁孩子的水平。对于一个真正的项目，我会寻求专业人士来帮助设计和样式化内容，但对于这个示例，我将独自完成，这意味着要尽可能克制和一致地应用 `Bootstrap`。

### 为 RsvpForm 视图设置样式

`Bootstrap` 定义了可用于样式化表单的类。我不打算详细说明，但你可以从清单 2-22 中看到我如何应用这些类。

**清单 2-22.** 将 Bootstrap 添加到 `RsvpForm.cshtml` 文件

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>
```



```html
<html>
<head>
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <meta name="viewport" content="width=device-width" />
    <link href="∼/Content/Styles.css" rel="stylesheet" />
    <title>RsvpForm</title>
</head>
<body>
    <div class="panel panel-success">
        <div class="panel-heading text-center"><h4>RSVP</h4></div>
        <div class="panel-body">
            @using (Html.BeginForm()) {
                @Html.ValidationSummary()
                <div class="form-group">
                    <label>您的姓名：</label>
                    @Html.TextBoxFor(x => x.Name, new { @class = "form-control"})
                </div>
                <div class="form-group">
                    <label>您的邮箱：</label>
                    @Html.TextBoxFor(x => x.Email, new { @class = "form-control"})
                </div>
                <div class="form-group">
                    <label>您的电话：</label>
                    @Html.TextBoxFor(x => x.Phone, new { @class = "form-control"})
                </div>
                <div class="form-group">
                    <label>您会出席吗？</label>
                    @Html.DropDownListFor(x => x.WillAttend, new[] {
                            new SelectListItem() {Text = "是的，我会出席",
                                Value = bool.TrueString},
                            new SelectListItem() {Text = "不，我来不了",
                                Value = bool.FalseString}
                        }, "请选择一个选项", new { @class = "form-control" })
                </div>
                <div class="text-center">
                    <input class="btn btn-success" type="submit" value="提交 RSVP" />
                </div>
            }
        </div>
    </div>
</body>
</html>
```

此示例中的 Bootstrap 类创建了一个带标题的面板，仅为布局提供结构。为了设置表单样式，我使用了 `form-group` 类，该类用于设置包含标签及相关输入或选择元素的容器的样式。

这些元素是使用 HTML 辅助方法创建的，这意味着没有可供我应用所需 `form-control` 类的静态定义元素。幸运的是，辅助方法接受一个可选的 `object` 参数，让我可以指定它们所创建元素的属性，如下所示：

```
...
@Html.TextBoxFor(x => x.Name, new { @class = "form-control"})
...
```

我使用 C# 的*匿名类型*功能创建了该对象（详见第 4 章），并指定 `TextBoxFor` 辅助方法生成的元素上的 `class` 属性应设置为 `form-control`。该对象定义的属性用于添加到 HTML 元素的属性名称，而 `class` 是 C# 语言中的保留关键字，因此我必须在其前面加上 `@` 前缀。这是 C# 的一项标准功能，允许在表达式中使用关键字。您可以在图 2-25 中看到我的样式效果。

![9781430265290_Fig02-25.jpg](img/9781430265290_Fig02-25.jpg)

图 2-25. 设置 `RsvpForm` 视图的样式

### 设置 Thanks 视图的样式

最后一个需要设置样式的视图文件是 `Thanks.cshtml`，您可以在清单 2-23 中看到我是如何操作的。您会注意到，我添加的标记与 `Index.cshtml` 视图中的类似。为了使应用程序更易于管理，一个良好的原则是尽可能避免重复代码和标记，在第 5 章中，我将向您介绍 Razor *布局*，在第 20 章中，我将介绍*分部视图*，两者都可用于减少标记的重复。

**清单 2-23**. 将 Bootstrap 应用于 `Thanks.cshtml` 文件

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <meta name="viewport" content="width=device-width" />
    <title>感谢</title>
    <style>
        body { background-color: #F1F1F1; }
    </style>
</head>
<body>
    <div class="text-center">
        <h1>谢谢您，@Model.Name！</h1>
        <div class="lead">
            @if (Model.WillAttend == true) {
                @:很高兴您能来。饮料已经在冰箱里了！
            } else {
                @:很遗憾您不能来，但感谢您让我们知道。
            }
        </div>
    </div>
</body>
</html>
```

`lead` 类应用了 Bootstrap 的一种排版样式，您可以在图 2-26 中看到效果。

![9781430265290_Fig02-26.jpg](img/9781430265290_Fig02-26.jpg)

图 2-26. 设置 Thanks 视图的样式

## 完成示例

我的示例应用程序的最后一个需求是将已完成的 RSVP 通过电子邮件发送给派对组织者。我可以通过添加一个操作方法，使用 .NET Framework 中的电子邮件类来创建和发送电子邮件来实现这一点——这也是最符合 MVC 模式的技术。不过，我将改用 `WebMail` 辅助方法。这不是 MVC 框架的一部分，但它能让我在不陷入设置其他发送电子邮件方式的细节中完成此示例。我希望在渲染 Thanks 视图时发送电子邮件。清单 2-24 显示了我需要应用的更改。

**清单 2-24**. 在 `Thanks.cshtml` 文件中使用 `WebMail` 辅助方法

```
...
<body>
    @{
        try {
            WebMail.SmtpServer = "smtp.example.com";
            WebMail.SmtpPort = 587;
            WebMail.EnableSsl = true;
            WebMail.UserName = "mySmtpUsername";
            WebMail.Password = "mySmtpPassword";
            WebMail.From = "rsvps@example.com";

WebMail.Send("party-host@example.com", "RSVP 通知",
                Model.Name + " 将" + ((Model.WillAttend ?? false) ? "" : "不")
                    + "出席");

} catch (Exception) {
            @:<b>抱歉 - 我们无法发送电子邮件来确认您的 RSVP。</b>
        }
    }
    <div class="text-center">
        <h1>谢谢您，@Model.Name！</h1>
        <div class="lead">
            @if (Model.WillAttend == true) {
                @:很高兴您能来。饮料已经在冰箱里了！
            } else {
                @:很遗憾您不能来，但感谢您让我们知道。
            }
        </div>
    </div>
</body>
...
```

![image](img/sq.jpg) **注意** 我使用了 `WebMail` 辅助方法，因为它能让我们以最少的努力演示发送电子邮件。然而，通常我更倾向于将此功能放在操作方法中。我将在第 3 章描述 MVC 架构模式时解释原因。

我添加了一个 Razor 表达式，使用 `WebMail` 辅助方法来配置我的电子邮件服务器的详细信息，包括服务器名称、服务器是否需要 SSL 连接以及账户详细信息。配置完所有详细信息后，我使用 `WebMail.Send` 方法发送电子邮件。

我将所有电子邮件代码包含在一个 `try...catch` 块中，以便在电子邮件未发送时提醒用户。我通过在 Thanks 视图的输出中添加一段文本来实现这一点。更好的方法是在无法发送电子邮件时显示一个单独的错误视图，但对于这第一个 MVC 应用程序，我想保持简单。

## 总结
```


