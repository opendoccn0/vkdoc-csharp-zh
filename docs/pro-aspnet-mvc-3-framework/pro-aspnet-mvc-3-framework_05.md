# 你的第一个 MVC 应用程序

### 应用程序选项

**Internet 应用程序**选项会创建一个可供修改和扩展的小型示例应用程序。它包含用户注册与身份验证、导航以及一致的视觉风格。

**Intranet 应用程序**选项与 **Internet 应用程序**类似，但专为通过域/Active Directory 基础设施对用户进行身份验证的环境而设计。在本章中，我们将保持简单。选择**空**选项，取消选中**使用 HTML5 语义标记**选项，然后单击**确定**创建新项目。

![图 13](img/index-35_1.png)

> **注意：** 在图 3-2 的模板选项下方，您可以看到一个下拉菜单，用于指定项目的视图引擎。正如我们在第 1 章中提到的，MVC 3 包含一个名为 Razor 的新的改进型视图引擎，我们将在本书中全程使用它。我们建议您也这样做。但如果您想使用常规的 ASP.NET 视图引擎（称为 ASPX 引擎），可以在此处进行选择。

Visual Studio 创建项目后，您会看到**解决方案资源管理器**窗口中显示了许多文件和文件夹。这是 MVC 3 项目的默认结构。您现在可以尝试通过从**调试**菜单中选择**开始调试**来运行应用程序（如果提示您启用调试，只需单击**确定**按钮）。您可以在图 3-3 中看到结果。由于我们从空项目模板开始，应用程序没有任何可运行的内容，因此我们看到一个 404 未找到错误。

*图 3-3. 尝试运行空项目*

完成后，请务必通过关闭显示错误的浏览器窗口，或返回 Visual Studio 并从**调试**菜单中选择**停止调试**来停止调试。

### 添加第一个控制器

在 MVC 架构中，传入的请求由*控制器*处理。在 ASP.NET MVC 中，控制器只是简单的 C# 类（通常继承自框架的内置控制器基类 `System.Web.Mvc.Controller`）。控制器中的每个公共方法都称为*操作方法*，这意味着您可以通过某个 URL 从 Web 调用它来执行操作。MVC 约定是将控制器放在名为 **Controllers** 的文件夹中，Visual Studio 在设置项目时已为我们创建了该文件夹。

您不必遵循此约定或大多数其他 MVC 约定，但我们建议您这样做——尤其是因为这有助于您理解本书中的示例。

![图 14](img/index-36_1.png)

要向项目添加控制器，请右键单击 Visual Studio **解决方案资源管理器**窗口中的 **Controllers** 文件夹，然后从弹出菜单中选择**添加**，然后选择**控制器**，如图 3-4 所示。

*图 3-4. 向 MVC 项目添加控制器*

当**添加控制器**对话框出现时，将名称设置为 `HomeController`，如图 3-5 所示。

这是另一个约定：我们给控制器起的名称应该具有描述性，并以 `Controller` 结尾。

![图 15](img/index-37_1.png)

*图 3-5. 设置控制器名称*

对话框的**基架选项**部分允许我们使用包含常用功能的模板创建控制器。我们不打算使用此功能，因此请确保在**模板**菜单中选择了**空控制器**项，如图所示。

> **注意：** 如果您没有看到如图 3-5 所示的**添加控制器**对话框，则可能是您忘记安装 MVC 3 Tools Update。详情请参阅第 2 章。

单击**添加**按钮创建控制器。Visual Studio 将在 **Controller** 文件夹中创建一个名为 `HomeController.cs` 的新 C# 代码文件，并打开它进行编辑。您可以看到该类名为 `HomeController`，并且派生自 `System.Web.Mvc.Controller`。编辑此文件中的代码，使其与清单 3-1 匹配。

*清单 3-1. 修改 HomeController 类*

```csharp
using System.Web.Mvc;

namespace PartyInvites.Controllers {

    public class HomeController : Controller {

        public string Index() {
            return "Hello, world";
        }
    }
}
```

我们还没有创建任何令人兴奋的东西，但这是开始使用 MVC 的好方法。我们创建了一个名为 `Index` 的操作方法，它返回字符串 "Hello, world"。通过从 Visual Studio **调试**菜单中选择**开始调试**再次运行项目。浏览器将显示 `Index` 操作方法的结果，如图 3-6 所示。

*图 3-6. 我们控制器操作方法的输出形式*

### 理解路由

除了模型、视图和控制器之外，MVC 应用程序还使用 ASP.NET *路由系统*，该系统决定 URL 如何映射到特定的控制器和操作。

当 Visual Studio 创建 MVC 项目时，它会添加一些默认路由以便我们入门。您可以请求以下任何 URL，它们都将被定向到 `HomeController` 上的 `Index` 操作：

- `/`
- `/Home`
- `/Home/Index`

因此，当浏览器请求 `http://yoursite/` 或 `http://yoursite/Home` 时，它会返回 `HomeController` 的 `Index` 方法的输出。目前，输出是字符串 "Hello, world"。这是一个遵循 MVC 约定而受益的好例子。在这种情况下，约定是我们将有一个名为 `HomeController` 的控制器，并且它将成为我们 MVC 应用程序的起点。

Visual Studio 为新项目创建的默认路由假定我们将遵循此约定。由于我们确实遵循了约定，因此我们获得了对前面列表中 URL 的支持。如果我们没有遵循约定，则需要修改路由以指向我们创建的任何控制器。对于这个简单的示例，默认配置就足够了。

> **提示：** 您可以通过打开 `Global.asax.cs` 文件来查看和编辑您的路由配置。在第 7 章中，您将设置自定义路由条目，在第 11 章中，您将了解更多关于路由功能的内容。

### 渲染网页

上一个示例的输出不是 HTML——它只是字符串 "Hello, world"。要生成对浏览器请求的 HTML 响应，我们需要创建一个*视图*。

### 创建并渲染视图

我们需要做的第一件事是修改我们的 `Index` 操作方法，如清单 3-2 所示。

*清单 3-2. 修改控制器以渲染视图*

```csharp
using System.Web.Mvc;

namespace PartyInvites.Controllers {

    public class HomeController : Controller {

        public ViewResult Index() {
            return View();
        }
    }
}
```

清单 3-2 中的更改以粗体显示。当我们从操作方法返回 `ViewResult` 对象时，我们是在指示 MVC 渲染一个视图。我们通过调用不带参数的 `View` 方法来创建 `ViewResult`。这告诉 MVC 渲染该操作的*默认*视图。

如果您此时运行应用程序，您可以看到 MVC 框架试图找到一个默认视图来使用，如图 3-7 所示的错误消息中显示的那样。

![图 17](img/index-40_1.png)

*图 3-7. MVC 框架试图找到默认视图*

这个错误消息比大多数更有帮助。它不仅解释了 MVC 无法为我们的操作方法找到视图，还显示了它查找的位置。这是 MVC 约定的另一个很好的例子：视图通过命名约定与操作方法相关联。我们的操作方法名为 `Index`，从图 3-7 中您可以看到 MVC 正在尝试在 **Views** 文件夹中查找具有该名称的不同文件。



要创建视图，请在 `HomeController.cs` 代码文件中右键点击操作方法（方法名称或方法体内部），然后从弹出菜单中选择**添加视图**。这将打开**添加视图**对话框，如图 3-8 所示。

![图 3-8](img/index-41_1.png)

第 3 章 ■ 你的第一个 MVC 应用程序

*图 3-8. 添加视图对话框*

取消勾选**使用布局或母版页**。本例中我们不使用布局，但将在第 5 章中看到它们的使用。点击**添加**按钮，Visual Studio 将在 `Views/Home` 文件夹中为你创建一个名为 `Index.cshtml` 的新视图文件。回顾图 3-7 中的错误信息，你会发现我们刚刚创建的文件与搜索到的位置之一相匹配。

■ **提示** `.cshtml` 文件扩展名表示将由 Razor 处理的 C# 视图。早期版本的 MVC 依赖于 ASPX 视图引擎，其视图文件扩展名为 `.aspx`。

`Index.cshtml` 文件将打开以供编辑。你会看到该文件主要包含 HTML。例外部分是如下所示的内容：

```
@{
    Layout = null;
}
```

![图 3-9](img/index-42_1.png)

第 3 章 ■ 你的第一个 MVC 应用程序

这是一个将由 Razor 视图引擎解释的代码块。这是一个非常简单的示例，它只是告诉 Razor 我们选择不使用母版页。我们先暂时忽略 Razor。

对 `Index.cshtml` 文件进行如清单 3-3 中加粗部分所示的添加。

*清单 3-3. 向视图 HTML 添加内容*

```
@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <title>Index</title>
</head>
<body>
    <div>
        Hello, world (from the view)
    </div>
</body>
</html>
```

添加的内容显示了另一条简单消息。从**调试**菜单中选择**开始调试**来运行应用程序并测试我们的视图。你应该会看到类似图 3-9 的内容。

*图 3-9. 测试视图*

当我们首次创建 `Index` 操作方法时，它返回了一个字符串值。这意味着 MVC 除了将字符串值原样传递给浏览器外，什么也没做。现在 `Index` 方法返回一个 `ViewResult`，我们指示 MVC 渲染一个视图并返回 HTML。我们没有告诉 MVC 应该使用哪个视图，因此它使用命名约定自动找到一个。该约定是：视图具有操作方法的名称，并包含在以控制器命名的文件夹中——`~/Views/Home/Index.cshtml`。

除了字符串和 `ViewResult` 对象之外，我们还可以从操作方法返回其他结果。例如，如果返回 `RedirectResult`，则会导致浏览器重定向到另一个 URL。如果返回 `HttpUnauthorizedResult`，则会强制用户登录。这些对象统称为*操作结果*，它们都派生自 `ActionResult` 类。操作结果系统允许我们在操作中封装和重用常见的响应。随着本书的深入，我们将向你介绍更多相关内容，并展示一些复杂用法。

第 3 章 ■ 你的第一个 MVC 应用程序

### 添加动态输出

当然，Web 应用程序平台的全部意义在于构建和显示*动态*输出。在 MVC 中，控制器负责构建一些数据，而视图负责将其渲染为 HTML。数据从控制器传递到视图。

将数据从控制器传递到视图的一种方法是使用 `ViewBag` 对象。这是 `Controller` 基类的一个成员。`ViewBag` 是一个动态对象，你可以为其分配任意属性，从而使这些值在随后渲染的任何视图中可用。清单 3-4 演示了以这种方式传递一些简单的动态数据。

*清单 3-4. 设置一些视图数据*

```
using System;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good morning" : "Good afternoon";
            return View();
        }
    }
}
```



**}**

我们为视图提供数据的语句以粗体显示。要在视图中显示数据，我们的操作非常类似，如清单 3-5 所示。

*清单 3-5. 检索 ViewBag 数据值*

```
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <title>Index</title>
</head>
<body>
    <div>
        @ViewBag.Greeting, world (from the view)
    </div>
</body>
</html>
```

![Image 20](img/index-44_1.png)

第 3 章 ■ 你的第一个 MVC 应用程序

清单 3-5 新增了一个 Razor 代码块，用于检索 `ViewBag` 的 `Greeting` 属性中保存的值。属性名 `Greeting` 并无特殊之处；你可以将其替换为任何自定义属性名，效果相同。当然，你也可以用同样的方式从控制器向视图传递多个自定义数据值。

**提示** 请注意，我们不需要终止 Razor 代码块。只需以 `@` 字符开头，然后添加 C# 代码即可。这是 Razor 的优良特性之一。它更具可读性，而且我们无需担心 `<%` 和 `%>` 标签的配对问题。

如果我们再次运行项目，就能看到第一个动态的 MVC 输出，如图 3-10 所示。

*图 3-10. MVC 的动态响应*

### 创建一个简单的数据输入应用程序

在本章剩余部分，我们将通过构建一个简单的数据输入应用程序，来探索更多基本的 MVC 特性。本节我们将加快节奏。我们的目标是演示 MVC 的实际应用，因此会跳过一些关于幕后工作原理的解释。但别担心——我们会在后续章节中深入探讨这些主题。

### 场景设定

假设一位朋友决定举办一场新年夜派对，并请我们创建一个网站，让她的受邀者能够在线回复（RSVP）。她提出了四个关键功能：

-   一个显示派对信息的主页
-   一个可用于回复的表单
-   对回复表单进行验证，并显示感谢页面
-   回复完成后，通过电子邮件发送给派对主办方

在接下来的几节中，我们将基于本章开头创建的 MVC 项目进行构建，并添加这些功能。我们可以应用之前介绍的内容来完成第一项——向现有视图添加一些描述派对细节的 HTML，如清单 3-6 所示。

![Image 21](img/index-45_1.png)

第 3 章 ■ 你的第一个 MVC 应用程序

*清单 3-6. 显示派对详情*

```
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <title>Index</title>
</head>
<body>
    <div>
        @ViewBag.Greeting, world (from the view)
        <p>We're going to have an exciting party.<br />
        (To do: sell it better. Add pictures or something.)
        </p>
    </div>
</body>
</html>
```

我们正在推进。如果运行应用程序，你会看到派对的详细信息——好吧，只是详细信息的占位符，但你明白意思——如图 3-11 所示。

*图 3-11. 向视图 HTML 添加内容*

### 设计数据模型

在 MVC 中，*M* 代表 *模型*，它是应用程序最重要的部分。模型是对现实世界对象、过程和规则的表示，这些定义了应用程序的主题，即 *领域*。模型通常被称为 *领域模型*，它包含构成应用程序世界的 C# 对象（称为 *领域对象*）以及让我们操作这些对象的方法。然后，视图和控制器以一致的方式将领域暴露给客户端。一个设计良好的 MVC 应用程序始于一个设计良好的模型，然后在我们添加控制器和视图时，它将成为焦点。

第 3 章 ■ 你的第一个 MVC 应用程序

对于 `PartyInvites` 应用程序，我们不需要复杂的模型，但会使用一个领域类。我们将其命名为 `GuestResponse`。该对象将负责存储、验证和确认回复。

### 添加模型类

MVC 的惯例是将构成模型的类放在 `~/Models` 文件夹中。在 `解决方案资源管理器` 窗口中右键单击 `Models`，然后从弹出菜单中选择 `添加`，接着选择 `类`。将文件名设置为 `GuestResponse.cs`，然后点击 `添加` 按钮创建类。编辑类的内容，使其与清单 3-7 匹配。

*清单 3-7. GuestResponse 领域类*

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

**提示** 你可能已经注意到，`WillAttend` 属性是一个 *可为空* 的 `bool`，这意味着它可以是 `true`、`false` 或 `null`。我们将在本章后面的“添加验证”部分解释这样做的理由。

### 链接操作方法

我们的应用程序目标之一是包含一个回复表单，因此我们需要从 `Index.cshtml` 视图中添加一个指向该表单的链接，如清单 3-8 所示。

*清单 3-8. 添加指向回复表单的链接*

```
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <title>Index</title>
</head>
<body>
    <div>
        @ViewBag.Greeting, world (from the view)
        <p>We're going to have an exciting party.<br />
        (To do: sell it better. Add pictures or something.)
        </p>
        @Html.ActionLink("RSVP Now", "RsvpForm")
    </div>
</body>
</html>
```

`Html.ActionLink` 是一个 HTML 辅助方法。MVC 框架附带了一系列内置的辅助方法，用于方便地渲染 HTML 链接、文本输入框、复选框、选择框甚至自定义控件。`ActionLink` 方法接受两个参数：第一个是要在链接中显示的文本，第二个是用户点击链接时要执行的操作。我们将在第 15 章和第 16 章解释其余的 HTML 辅助方法。你可以在图 3-12 中看到我们添加的链接。

*图 3-12. 向视图添加链接*

如果在浏览器中将鼠标悬停在该链接上，你会看到链接指向 `http://yourserver/Home/RsvpForm`。`Html.ActionLink` 方法检查了我们应用程序的 URL 路由配置，并确定 `/Home/RsvpForm` 是控制器 `HomeController` 上名为 `RsvpForm` 的操作的 URL。请注意，与传统的 ASP.NET 应用程序不同，MVC 的 URL 并不对应物理文件。每个操作方法都有自己的 URL，MVC 使用 ASP.NET 路由系统将这些 URL 转换为操作。

### 创建操作方法

如果你点击该链接，会看到一个 `404 Not Found` 错误。这是因为我们还没有创建与 `/Home/RsvpForm` URL 对应的操作方法。我们通过在 `HomeController` 类中添加一个名为 `RsvpForm` 的方法来实现这一点，如清单 3-9 所示。

*清单 3-9. 向控制器添加新的操作方法*

```
using System;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewData["greeting"] = hour < 12 ? "Good morning" : "Good afternoon";
            return View();
        }

        public ViewResult RsvpForm() {
            return View();
        }
    }
}
```

### 添加强类型视图

我们将为 `RsvpForm` 操作方法添加一个视图，但这次会稍有不同——我们将创建一个 *强类型* 视图。强类型视图旨在渲染特定的领域类型，如果我们指定要使用的类型（本例中为 `GuestResponse`），MVC 可以创建一些有用的快捷方式来简化操作。



### 注意事项

在执行其他操作之前，请确保你的 MVC 项目已编译。如果你已创建 `GuestResponse` 类但尚未编译，MVC 将无法为此类型创建强类型视图。要编译应用程序，请从 Visual Studio 的**生成**菜单中选择**生成解决方案**。

在 `RsvpForm` 操作方法内部右键单击，然后从弹出菜单中选择**添加视图**来创建视图。在**添加视图**对话框中，勾选**创建强类型视图**选项，并从下拉菜单中选择 `GuestResponse`。取消勾选**使用布局或母版页**，并确保**Razor**被选为视图引擎，且**支架模板**选项设置为**空**，如图 3-13 所示。

![图 23](img/index-49_1.png)

*图 3-13. 添加强类型视图*

点击**添加**按钮创建新视图。Visual Studio 将打开它创建的 `RvspForm.cshtml` 文件。你会看到这是一个包含 `@model` Razor 块的骨架 HTML 文件。稍后你将看到，这正是强类型视图及其便利性的关键所在。

### 构建表单

现在我们已经创建了强类型视图，可以构建 `RsvpForm.cshtml` 的内容，使其成为用于编辑 `GuestResponse` 对象的 HTML 表单。编辑视图，使其与清单 3-10 一致。

*清单 3-10. 创建表单视图*

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <title>RsvpForm</title>
</head>
<body>
    @using (Html.BeginForm()) {
        <p>您的姓名：@Html.TextBoxFor(x => x.Name) </p>
        <p>您的邮箱：@Html.TextBoxFor(x => x.Email)</p>
        <p>您的电话：@Html.TextBoxFor(x => x.Phone)</p>
        <p>
            您会参加吗？
            @Html.DropDownListFor(x => x.WillAttend, new[] {
                new SelectListItem() {Text = "是的，我会参加", Value = bool.TrueString},
                new SelectListItem() {Text = "不，我来不了", Value = bool.FalseString}
            }, "请选择一个选项")
        </p>
        <input type="submit" value="提交 RSVP" />
    }
</body>
</html>
```

对于 `GuestResponse` 模型类的每个属性，我们使用一个 HTML 辅助方法来渲染合适的 HTML `input` 控件。这些方法允许你使用 lambda 表达式来选择 `input` 元素所关联的属性，如下所示：

```
@Html.TextBoxFor(x => x.Phone)
```

如果你不熟悉 C# lambda 表达式，不必担心。我们将在第 5 章提供概述。

HTML 辅助方法会生成创建 `input` 元素的 HTML，将 `type` 参数设置为 `text`，并将 `id` 和 `name` 属性设置为 `Phone`（所选领域类属性的名称），如下所示：

```
<input id="Phone" name="Phone" type="text" value="" />
```

这个便捷功能之所以有效，是因为我们的 `RsvpForm` 视图是强类型的，并且我们已经告诉 MVC，`GuestResponse` 是我们希望用此视图渲染的类型。

使用 lambda 表达式的一种替代方法是将模型类型属性的名称作为字符串引用，如下所示：

```
@Html.TextBox("Email")
```

![图 24](img/index-51_1.png)

我们发现 lambda 表达式技术可以防止我们输错模型类型属性的名称。这是因为 Visual Studio IntelliSense 会弹出并让我们自动选择属性，如图 3-14 所示。

*图 3-14. HTML 辅助方法中 lambda 表达式的 Visual Studio IntelliSense*

另一个便捷的辅助方法是 `Html.BeginForm`，它会生成一个配置为回发到操作方法的 HTML 表单元素。由于我们没有向辅助方法传递任何参数，它假定我们希望回发到相同的 URL。一个巧妙的技巧是将其包裹在 C# `using` 语句中，如下所示：

```
@using (Html.BeginForm()) {
    ... 表单内容放在这里 ...
}
```



