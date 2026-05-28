# 创建简单的数据录入应用

在本章剩余部分，我将通过构建一个简单的数据录入应用来探索更多 MVC 基础特性。本节我会加快节奏，目标是演示 MVC 的实际运作，因此会跳过部分幕后原理的说明。不过别担心，后续章节我会深入探讨这些主题。

## 场景设定

假设有位朋友决定举办跨年派对，她委托我开发一个让受邀者能在线回复的网页应用。她提出了以下四个核心功能：

* 展示派对信息的主页
* 用于回复的表格
* 回复表格的验证功能，验证通过后显示感谢页面
* 显示出席人员名单的汇总页面

接下来，我将基于本章开头创建的 MVC 项目逐步添加这些功能。首先运用之前学到的知识，在现有视图中添加派对详情 HTML 代码，完成列表中的第一项。清单 2-7 展示了对`Views/Home/MyView.cshtml`文件的修改。

```
@{
Layout = null;
}

Index

@ViewBag.Greeting World (from the view)
We're going to have an exciting party.
(To do: sell it better. Add pictures or something.)
```

清单 2-7. 在 `MyView.cshtml` 文件中显示派对详情

项目已初具雏形。运行应用（从调试菜单中选择“开始调试”），你将看到派对详情（目前只是占位符，但你能理解其用意），如图 2-14 所示。

![A338050_6_En_2_Fig14_HTML.jpg](img/A338050_6_En_2_Fig14_HTML.jpg)

图 2-14. 向视图添加 HTML 内容

## 设计数据模型

在 MVC 中，M 代表模型（Model），它是应用最重要的组成部分。模型是对定义应用领域（Domain）的现实世界对象、流程和规则的抽象表示。模型（常称为领域模型）包含构成应用世界的 C#对象（即领域对象）及其操作方法。视图和控制器以一致的方式向客户端呈现领域内容，一个设计良好的 MVC 应用始于精心设计的模型，随后控制器和视图的添加都围绕这个核心展开。

对于`PartyInvites`项目，我不需要复杂的模型——这个应用很简单，只需创建一个名为`GuestResponse`的领域类。该对象将负责存储、验证和确认回复信息。

MVC 的惯例是将构成模型的类放在`Models`文件夹中。要创建该文件夹，右键点击`PartyInvites`项目（包含`Controllers`和`Views`文件夹的项），从弹出菜单中选择“添加 ➤ 新建文件夹”，将文件夹命名为`Models`。

**注意：** 如果应用仍在运行，你将无法设置新文件夹名称。请从调试菜单中选择“停止调试”，右键点击已添加到解决方案资源管理器的`NewFolder`项，从弹出菜单中选择“重命名”，将其改为`Models`。

要创建类文件，右键点击解决方案资源管理器中的`Models`文件夹，选择“添加 ➤ 类”。将新类命名为`GuestResponse.cs`，点击“添加”按钮。编辑新类文件的内容，使其与清单 2-8 一致。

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

清单 2-8. 在 `Models` 文件夹的 `GuestResponse.cs` 文件中定义的 `GuestResponse` 领域类

**提示：** 你可能注意到`WillAttend`属性是可为空的`bool`类型，这意味着它可以为`true`、`false`或`null`。我将在本章后面的“添加验证”部分解释这样设计的原因。

## 创建第二个操作方法和强类型视图

我的应用目标之一是包含一个回复表格，这意味着需要定义一个能接收请求的操作方法。单个控制器类可以定义多个操作方法，惯例是将相关操作分组到同一个控制器中。清单 2-9 展示了向`Home`控制器添加新操作方法的过程。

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
```

清单 2-9. 在 `HomeController.cs` 文件中添加操作方法

`RsvpForm`操作方法调用不带参数的`View`方法，这告诉 MVC 渲染与该操作方法关联的默认视图——即与操作方法同名的视图，此处为`RsvpForm.cshtml`。

右键点击`Views/Home`文件夹，从弹出菜单中选择“添加 ➤ 新建项”。从 ASP.NET 类别中选择“MVC 视图页”模板，将新文件命名为`RsvpForm.cshtml`，点击“添加”按钮创建文件。修改文件内容使其与清单 2-10 一致。

```
@model PartyInvites.Models.GuestResponse
@{
Layout = null;
}

RsvpForm

This is the RsvpForm.cshtml View
```

清单 2-10. 在 `Views/Home` 文件夹中设置 `RsvpForm.cshtml` 文件的内容

这段内容主要是 HTML，但添加了`@model` Razor 表达式，用于创建强类型视图。强类型视图旨在渲染特定的模型类型，如果我指定要使用的类型（此处为`PartyInvites.Models`命名空间中的`GuestResponse`类），MVC 可以创建一些有用的快捷方式使操作更简便。稍后我将利用这个强类型特性。

要测试新的操作方法及其视图，从调试菜单中选择“开始调试”启动应用，在浏览器中导航到`/Home/RsvpForm` URL。

MVC 将使用我之前描述的命名约定将请求定向到`Home`控制器定义的`RsvpForm`操作方法。该操作方法告诉 MVC 渲染默认视图，通过再次应用命名约定，将从`Views/Home`文件夹渲染`RsvpForm.cshtml`。图 2-15 显示了结果。

![A338050_6_En_2_Fig15_HTML.jpg](img/A338050_6_En_2_Fig15_HTML.jpg)

图 2-15. 渲染第二个视图

### 链接操作方法

我希望能够从 `MyView` 视图创建一个链接，这样访客无需知道指向特定操作方法的 URL 就能看到 `RsvpForm` 视图，如清单 2-11 所示。

```
@{
Layout = null;
}

Index

@ViewBag.Greeting World (from the view)
We're going to have an exciting party.
(To do: sell it better. Add pictures or something.)

RSVP Now
```

清单 2-11. 在 `MyView.cshtml` 文件中添加指向 RSVP 表单的链接

清单中的新增内容是一个带有 `asp-action` 属性的 `a` 元素。该属性是标签助手属性的一个示例，它是 Razor 在渲染视图时执行的一条指令。`asp-action` 属性指示为 `a` 元素添加一个 `href` 属性，该属性包含指向某个操作方法的 URL。我将在第 24、25 和 26 章中解释标签助手的工作原理，但这是针对 `a` 元素的最简单的标签助手属性类型，它告诉 Razor 插入一个 URL，该 URL 指向当前视图所对应控制器中定义的操作方法。你可以通过启动项目来查看助手创建的链接，如图 2-16 所示。

![A338050_6_En_2_Fig16_HTML.jpg](img/A338050_6_En_2_Fig16_HTML.jpg)

图 2-16. 在操作方法之间建立链接

启动应用程序，将鼠标悬停在浏览器中的“RSVP Now”链接上。你会看到该链接指向以下 URL（考虑到 Visual Studio 为你的项目分配的不同端口号）：

`http://localhost:57628/Home/RsvpForm`

这里有一个重要的原则：你应该使用 MVC 提供的功能来生成 URL，而不是在视图中硬编码它们。当标签助手为 `a` 元素创建 `href` 属性时，它会检查应用程序的配置以确定 URL 应该是什么。这样，就可以更改应用程序的配置以支持不同的 URL 格式，而无需更新任何视图。我将在第 15 章中解释其工作原理。

## 构建表单

现在我已经创建了强类型视图，并且可以从 `Index` 视图访问它，接下来我将构建 `RsvpForm.cshtml` 文件的内容，使其成为一个用于编辑 `GuestResponse` 对象的 HTML 表单，如清单 2-12 所示。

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
Creating a Form View in the RsvpForm.cshtml File
```

我为 `GuestResponse` 模型类的每个属性定义了一个 `label` 和 `input` 元素（对于 `WillAttend` 属性，则是一个 `select` 元素）。每个元素都通过 `asp-for` 属性与模型属性关联，这是另一个标签助手属性。这些标签助手属性配置元素，使其与模型对象绑定。以下是标签助手生成的 HTML 示例，该 HTML 会被发送到浏览器：

```
Your name:

```

`label` 元素上的 `asp-for` 属性设置了 `for` 属性的值。`input` 元素上的 `asp-for` 属性设置了 `id` 和 `name` 属性。目前这看起来并不特别有用，但随着应用程序功能的定义，你会看到将元素与模型属性关联会带来额外的好处。

更直接有用的是应用于 `form` 元素的 `asp-action` 属性，它使用应用程序的 URL 路由配置将 `action` 属性设置为指向特定操作方法的 URL，如下所示：

```

与我应用于 `a` 元素的助手属性一样，这种方法的好处是，你可以更改应用程序使用的 URL 系统，而标签助手生成的内容会自动反映这些更改。

你可以通过运行应用程序并单击“RSVP Now”链接来查看表单，如图 2-17 所示。

![A338050_6_En_2_Fig17_HTML.jpg](img/A338050_6_En_2_Fig17_HTML.jpg)

图 2-17. 向应用程序添加 HTML 表单

## 接收表单数据

我还没有告诉 MVC 当表单提交到服务器时我想要做什么。目前，单击“Submit RSVP”按钮只会清除你在表单中输入的任何值。这是因为表单会回发到 `Home` 控制器中的 `RsvpForm` 操作方法，而该方法只是告诉 MVC 再次渲染视图。为了接收和处理提交的表单数据，我将使用一个核心控制器功能。我将添加第二个 `RsvpForm` 操作方法，以创建以下内容：

*   一个响应 HTTP `GET` 请求的方法：`GET` 请求是浏览器在每次有人点击链接时通常发出的请求。此版本的操作将负责在某人首次访问 `/Home/RsvpForm` 时显示初始的空白表单。
*   一个响应 HTTP `POST` 请求的方法：默认情况下，使用 `Html.BeginForm()` 渲染的表单会由浏览器作为 `POST` 请求提交。此版本的操作将负责接收提交的数据并决定如何处理它。

在单独的 C# 方法中处理 `GET` 和 `POST` 请求有助于保持控制器代码的整洁，因为这两个方法有不同的职责。两个操作方法都由同一个 URL 调用，但 MVC 会根据我处理的是 `GET` 还是 `POST` 请求来确保调用适当的方法。清单 2-13 显示了对 `HomeController` 类的更改。

```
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

// TODO: store repsonse from guest

return View();

}

}

}

清单 2-13.

在 HomeController.cs 文件中添加支持 POST 请求的操作方法
```

我已为现有的 `RsvpForm` 操作方法添加了 `HttpGet` 特性。这告诉 MVC 此方法仅应用于 `GET` 请求。然后，我添加了一个重载版本的 `RsvpForm` 方法，该方法接受一个 `GuestResponse` 对象。我为该方法应用了 `HttpPost` 特性，这告诉 MVC 新方法将处理 `POST` 请求。我将在以下各节中解释这些添加到清单中的内容如何工作。我还导入了 `PartyInvites.Models` 命名空间——这只是为了让我能够引用 `GuestResponse` 模型类型，而无需限定类名。

## 使用模型绑定

`RsvpForm` 操作方法的第一个重载渲染与之前相同的视图——`RsvpForm.cshtml` 文件——以生成图 2-17 所示的表单。第二个重载由于参数而更有趣，但考虑到该操作方法将响应 HTTP `POST` 请求而被调用，并且 `GuestResponse` 类型是一个 C# 类，这两者是如何关联的呢？

答案是模型绑定，这是一个有用的 MVC 功能，它解析传入的数据，并使用 HTTP 请求中的键/值对来填充领域模型类型的属性。

模型绑定是一个强大且可自定义的功能，它消除了直接处理 HTTP 请求的繁琐和辛劳，让你能够使用 C# 对象，而不是处理浏览器发送的单个数据值。作为参数传递给操作方法的 `GuestResponse` 对象会自动填充表单字段中的数据。我将在第 26 章深入探讨模型绑定的细节，包括如何自定义它。

应用程序的目标之一是提供一个汇总页面，显示谁将参加，这意味着我需要跟踪收到的回复。我将通过创建一个内存中的对象集合来实现这一点。这在真实应用程序中并不实用，因为当应用程序停止或重新启动时，回复数据将会丢失，但这种方法可以让我将重点放在 MVC 上，并创建一个可以轻松重置为初始状态的应用程序。

**提示**

我将在第 8 章中演示如何将 MVC 用于持久存储和访问数据，作为更真实示例应用程序的一部分。

我通过右键单击 `Models` 文件夹并从弹出菜单中选择“添加 ➤ 类”来向项目添加一个文件。我将文件名设置为 `Repository.cs`，并使用它来定义清单 2-14 中所示的类。

```
using System.Collections.Generic;

namespace PartyInvites.Models {

public static class Repository {

private static List responses = new List();

public static IEnumerable Responses {

get {

return responses;

}

}

public static void AddResponse(GuestResponse response) {

responses.Add(response);

}

}

}

清单 2-14.

Models 文件夹中 Repository.cs 文件的内容
```

`Repository` 类及其成员是 `static` 的，这将使我能够轻松地在应用程序的不同位置存储和检索数据。MVC 提供了一种更复杂的方法来定义通用功能，称为依赖注入，我将在第 18 章中描述，但对于像这样的简单应用程序，静态类是一个很好的入门方式。

## 存储回复

现在我已经有了存储数据的地方，我可以更新接收 HTTP POST 请求的操作方法，如清单 2-15 所示。

```
using System;

using Microsoft.AspNetCore.Mvc;

using PartyInvites.Models;

namespace PartyInvites.Controllers {
```

# 在 HomeController.cs 文件中更新操作方法

```csharp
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
```

清单 2-15.

处理请求中发送的表单数据，我所需要做的就是处理传递给操作方法的 `GuestResponse` 对象——在本例中，将其作为参数传递给 `Repository.AddResponse` 方法，以便存储回复。

## 为什么模型绑定不同于 Web Forms

在第 1 章中，我解释了传统 ASP.NET Web Forms 的缺点之一是它向开发者隐藏了 HTTP 和 HTML 的细节。你可能想知道，我在清单 2-15 中用于从 HTTP POST 请求创建 `GuestResponse` 对象的 MVC 模型绑定是否在做同样的事情。

并非如此。模型绑定使我免于检查 HTTP 请求并提取所需所有数据值这一繁琐且容易出错的任务，但是（这是重要的一点）如果我想要手动处理请求，我也可以这样做，因为 MVC 提供了对所有请求数据的轻松访问。没有任何东西对开发者隐藏，但有许多有用的功能使处理 HTTP 和 HTML 更简单、更容易；然而，使用这些功能是可选的。

这似乎是一个微妙的区别，但随着你对 MVC 的了解更多，你会看到开发体验与传统的 Web Forms 完全不同，并且你始终清楚应用程序接收的请求是如何处理的。

在 `RsvpForm` 操作方法中调用 `View` 方法告诉 MVC 渲染一个名为 `Thanks` 的视图，并将 `GuestResponse` 对象传递给该视图。要创建该视图，请在解决方案资源管理器中右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择“添加 ➤ 新建项”。在 ASP.NET 类别中选择 MVC 视图页模板，将名称设置为 `Thanks.cshtml`，然后单击“添加”按钮。Visual Studio 将创建 `Views/Home/Thanks.cshtml` 文件并打开它进行编辑。将文件内容更改为与清单 2-16 匹配。

```razor
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

感谢

谢谢您，@Model.Name！

@if (Model.WillAttend == true) {
    @:很高兴您能来。饮料已经在冰箱里了！
} else {
    @:很遗憾您不能来，但感谢您让我们知道。
}

点击此处查看谁将参加。
```

清单 2-16.

Views/Home 文件夹中 Thanks.cshtml 文件的内容

`Thanks.cshtml` 视图使用 Razor 根据我传递给 `RsvpForm` 操作方法中 `View` 方法的 `GuestResponse` 属性的值来显示内容。Razor 的 `@model` 表达式指定了视图强类型化的领域模型类型。

## 访问域对象中的属性

要访问域对象中某个属性的值，我使用 `Model.PropertyName`。例如，要获取 `Name` 属性的值，我调用 `Model.Name`。如果 Razor 语法看起来不太明白，不用担心——我将在第 5 章中详细解释。

现在我已经创建了 `Thanks` 视图，就有了一个使用 MVC 处理表单的基本工作示例。在 Visual Studio 中，从调试菜单中选择"开始调试"启动应用程序，点击"RSVP Now"链接，向表单添加一些数据，然后点击"Submit RSVP"按钮。你将看到如图 2-18 所示的结果（如果你的名字不是 Joe 或者你表示无法参加，结果会有所不同）。

![A338050_6_En_2_Fig18_HTML.jpg](img/A338050_6_En_2_Fig18_HTML.jpg)

图 2-18. Thanks 视图

## 显示响应结果

在 `Thanks.cshtml` 视图的末尾，我添加了一个 `a` 元素来创建一个链接，用于显示参加派对的人员列表。我使用了 `asp-action` 标签助手属性来创建一个指向名为 `ListResponses` 的操作方法的 URL，如下所示：

```html
...

<a asp-action="ListResponses">点击此处查看参加者名单。</a>

...
```

如果将鼠标悬停在浏览器显示的链接上，你会看到它指向 `/Home/ListResponses` URL。这个 URL 与 `Home` 控制器中的任何操作方法都不对应，如果你点击该链接，将看到一个空白页面。打开浏览器的开发者工具并查看服务器发送的响应，会发现服务器返回了一个 `404 - Not Found` 错误（Chrome 有点奇怪，它不会向用户显示错误消息，但我将在第 14 章中解释如何生成有意义的错误消息）。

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
            ViewBag.Greeting = hour < 12 ? "早上好" : "下午好";
            return View("MyIndex");
        }

        public ViewResult RsvpForm() {
            return View();
        }

        public ViewResult ListResponses() {
            return View(Repository.Responses.Where(r => r.WillAttend == true));
        }
    }
}
```

清单 2-17. 在 HomeController.cs 文件中添加操作方法

新的操作方法名为 `ListResponses`，它调用 `View` 方法，并使用 `Repository.Responses` 属性作为参数。这就是操作方法如何向强类型视图提供数据的方式。`GuestResponse` 对象的集合使用 LINQ 进行过滤，以便只使用肯定回复。

`ListResponses` 操作方法没有指定用于显示 `GuestResponse` 对象集合的视图名称，这意味着将使用默认命名约定，MVC 将在 `Views/Home` 和 `Views/Shared` 文件夹中查找名为 `ListResponses.cshtml` 的视图。要创建该视图，在解决方案资源管理器中右键单击 `Views/Home` 文件夹，从弹出菜单中选择"添加"➤"新建项"。在 ASP.NET 类别中选择"MVC 视图页"模板，将名称设置为 `ListResponses.cshtml`，然后点击"添加"按钮。编辑新视图的内容，使其与清单 2-18 匹配。

```razor
@model IEnumerable<PartyInvites.Models.GuestResponse>

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>回复列表</title>
</head>
<body>
    <h2>以下是参加派对的人员名单</h2>
    <table>
        <thead>
            <tr>
                <th>姓名</th>
                <th>邮箱</th>
                <th>电话</th>
            </tr>
        </thead>
        <tbody>
```

# 显示回复列表

```html
@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ListResponses</title>
</head>
<body>
    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Email</th>
                <th>Phone</th>
            </tr>
        </thead>
        <tbody>
            @foreach (PartyInvites.Models.GuestResponse r in Model)
            {
                <tr>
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

清单 2-18. 在 `Views/Home` 文件夹的 `ListResponses.cshtml` 文件中显示接受回复

Razor 视图文件具有 `cshtml` 文件扩展名，因为它们是 C# 代码和 HTML 元素的混合体。你可以在清单 2-18 中看到这一点，我使用了一个 `foreach` 循环来处理操作方法通过 `View` 方法传递给视图的每个 `GuestResponse` 对象。与普通的 C# `foreach` 循环不同，Razor `foreach` 循环的主体包含 HTML 元素，这些元素将被添加到发送回浏览器的响应中。在这个视图中，每个 `GuestResponse` 对象生成一个 `tr` 元素，其中包含填充了对象属性值的 `td` 元素。

要查看列表的实际效果，从“开始”菜单中选择“开始调试”运行应用程序，提交一些表单数据，然后点击链接查看回复列表。你将看到自应用程序启动以来所输入数据的摘要，如图 2-19 所示。该视图没有以吸引人的方式呈现数据，但这暂时足够了，我将在本章后面处理应用程序的样式问题。

![A338050_6_En_2_Fig19_HTML.jpg](img/A338050_6_En_2_Fig19_HTML.jpg)

图 2-19. 显示派对参加者列表

# 添加验证

现在我可以为应用程序添加数据验证了。没有验证，用户可以输入无意义的数据，甚至提交空表单。在 MVC 应用程序中，你通常会将验证应用于域模型，而不是用户界面。这意味着你在一个地方定义验证，但它在应用程序中使用模型类的任何地方都生效。MVC 支持使用 `System.ComponentModel.DataAnnotations` 命名空间中的属性来定义声明性验证规则，这意味着验证约束使用标准的 C# 属性功能来表达。清单 2-19 展示了如何将这些属性应用于 `GuestResponse` 模型类。

```csharp
using System.ComponentModel.DataAnnotations;

namespace PartyInvites.Models
{
    public class GuestResponse
    {
        [Required(ErrorMessage = "请输入您的姓名")]
        public string Name { get; set; }

        [Required(ErrorMessage = "请输入您的邮箱地址")]
        [RegularExpression(".+\\@.+\\..+",
            ErrorMessage = "请输入有效的邮箱地址")]
        public string Email { get; set; }

        [Required(ErrorMessage = "请输入您的电话号码")]
        public string Phone { get; set; }

        [Required(ErrorMessage = "请指定您是否参加")]
        public bool? WillAttend { get; set; }
    }
}
```

清单 2-19. 在 `GuestResponse.cs` 文件中应用验证

MVC 会自动检测这些属性，并在模型绑定过程中使用它们来验证数据。我导入了包含验证属性的命名空间，这样我就可以在不限定其名称的情况下引用它们。

> **提示**：如前所述，我对 `WillAttend` 属性使用了可空的 `bool`。这样做是为了能够应用 `Required` 验证属性。如果我使用了普通的 `bool`，通过模型绑定接收到的值只能是 `true` 或 `false`，我将无法判断用户是否选择了值。可空的 `bool` 有三个可能的值：`true`、`false` 和 `null`。如果用户没有选择值，浏览器会发送 `null` 值，这会导致 `Required` 属性报告验证错误。这是一个很好的例子，展示了 MVC 如何优雅地将 C# 特性与 HTML 和 HTTP 融合在一起。

我使用控制器类中的 `ModelState.IsValid` 属性来检查是否存在验证问题。清单 2-20 展示了如何在 `Home` 控制器类中启用 `POST` 的 `RsvpForm` 操作方法中实现这一点。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;
using System.Linq;

namespace PartyInvites.Controllers
{
    public class HomeController : Controller
    {
        public ViewResult Index()
        {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View();
        }

        [HttpGet]
        public ViewResult RsvpForm()
        {
            return View();
        }

        [HttpPost]
        public ViewResult RsvpForm(GuestResponse guestResponse)
        {
            if (ModelState.IsValid)
            {
                Repository.AddResponse(guestResponse);
                return View("Thanks", guestResponse);
            }
            else
            {
                return View();
            }
        }

        public ViewResult ListResponses()
        {
            return View(Repository.Responses.Where(r => r.WillAttend == true));
        }
    }
}
```

清单 2-20. 在 `HomeController.cs` 文件中检查表单验证错误

`Controller` 基类提供了一个名为 `ModelState` 的属性，该属性提供有关 HTTP 请求数据转换为 C# 对象的信息。如果 `ModelState.IsValid` 属性返回 `true`，则表明 MVC 已能够满足我通过 `GuestResponse` 类上的属性指定的验证约束。此时，我会像之前一样渲染 `Thanks` 视图。

如果 `ModelState.IsValid` 属性返回 `false`，则表明存在验证错误。`ModelState` 属性返回的对象提供了所遇到的每个问题的详细信息，但我无需深入这些细节，因为我可以利用一个有用的功能：通过调用不带任何参数的 `View` 方法，自动引导用户解决所有问题。

当 MVC 渲染视图时，Razor 可以访问与请求相关的任何验证错误的详细信息，而标记帮助器可以访问这些详细信息，向用户显示验证错误。清单 2-21 展示了向 `RsvpForm` 视图添加验证标记帮助器属性的过程。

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
            <label asp-for="Name">您的姓名：</label>
            <input asp-for="Name" />
        </p>
        <p>
            <label asp-for="Email">您的邮箱：</label>
            <input asp-for="Email" />
        </p>
        <p>
            <label asp-for="Phone">您的电话：</label>
            <input asp-for="Phone" />
        </p>
        <p>
            <label>您会参加吗？</label>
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

## 清单 2-21. 向 `RsvpForm.cshtml` 文件添加验证摘要

`asp-validation-summary` 属性应用于 `div` 元素，当视图被渲染时，它会显示一个验证错误列表。`asp-validation-summary` 属性的值来自一个名为 `ValidationSummary` 的枚举，该枚举指定摘要将包含哪些类型的验证错误。我指定了 `All`，这对于大多数应用程序来说是一个很好的起点，我将在第 27 章中描述其他值并解释它们的工作原理。

要查看验证摘要的工作方式，请运行应用程序，填写 `Name` 字段，然后在不输入任何其他数据的情况下提交表单。您将看到验证错误的摘要，如图 2-20 所示。

![A338050_6_En_2_Fig20_HTML.jpg](img/A338050_6_En_2_Fig20_HTML.jpg)

**图 2-20.** 显示验证错误

`RsvpForm` 操作方法将不会渲染 `Thanks` 视图，直到应用于 `GuestResponse` 类的所有验证约束都得到满足。请注意，当 Razor 渲染带有验证摘要的视图时，输入到 `Name` 字段的数据被保留并再次显示。这是模型绑定的另一个好处，它简化了表单数据的处理。

> **注意**
> 如果您使用过 ASP.NET Web Forms，您会知道 Web Forms 有一个服务器控件的概念，它通过将值序列化到一个名为 `__VIEWSTATE` 的隐藏表单字段中来保持状态。MVC 模型绑定与 Web Forms 的服务器控件、回发或视图状态概念无关。MVC 不会向您渲染的 HTML 页面中注入隐藏的 `__VIEWSTATE` 字段。相反，它通过设置 `input` 元素的 `value` 属性来包含数据。

### 高亮无效字段

将模型属性与元素关联的标记帮助器属性具有一个方便的功能，可以与模型绑定结合使用。当模型类属性验证失败时，帮助器属性将生成略有不同的 HTML。以下是当没有验证错误时为 `Phone` 字段生成的 `input` 元素：

```html
<input type="text" id="Phone" name="Phone" value="">
```

作为对比，以下是用户在未向文本字段输入任何数据的情况下提交表单后生成的相同 HTML 元素（这是一个验证错误，因为我将 `Required` 验证属性应用于了 `GuestResponse` 类的 `Phone` 属性）：

```html
<input type="text" id="Phone" name="Phone" value="" class="input-validation-error">
```

我已突出显示了差异：`asp-for` 标记帮助器属性将 `input` 元素添加到了一个名为 `input-validation-error` 的类中。我可以通过创建一个包含此类以及其他 HTML 帮助器属性使用的类的 CSS 样式的样式表来利用此功能。

MVC 项目中的惯例是，发送给客户端的静态内容放置在 `wwwroot` 文件夹中，并按内容类型组织，因此 CSS 样式表放入 `wwwroot/css` 文件夹，JavaScript 文件放入 `wwwroot/js` 文件夹，依此类推。

要创建样式表，请在 Visual Studio 解决方案资源管理器中右键单击 `wwwroot/css` 文件夹，选择 **添加 ➤ 新建项**，导航到 **客户端** 部分，然后从模板列表中选择 **样式表**，如图 2-21 所示。

![A338050_6_En_2_Fig21_HTML.jpg](img/A338050_6_En_2_Fig21_HTML.jpg)

**图 2-21.** 创建 CSS 样式表

> **提示**
> 当使用模板，，，...

...

有**，，
，
，，，。






3

我添加了一个`link`元素，其`href`属性从`wwwroot/lib/bootstrap/dist/css folder`加载`bootstrap.css`文件。惯例是第三方CSS和JavaScript包被安装到`wwwroot/lib`文件夹中，我将在第6章中描述用于管理这些包的工具。

导入`Bootstrap`样式表后，我需要为我的元素设置样式。这是一个简单的示例，因此我只需要使用少量的`Bootstrap` CSS类：`text-center`、`btn`和`btn-primary`。

`text-center`类使元素及其子元素的内容居中。`btn`类将`button`、`input`或`a`元素样式化为漂亮的按钮，而`btn-primary`则指定了我想要的按钮颜色范围中的一种。您可以通过运行应用程序来查看效果，如图2-23所示。

![A338050_6_En_2_Fig23_HTML.jpg](img/A338050_6_En_2_Fig23_HTML.jpg)

**图 2-23.** 为视图设置样式

您会明显看出我不是一个网页设计师。事实上，小时候我因为完全没有艺术天赋而被免除了美术课。这带来了一个令人高兴的结果：为数学课腾出了更多时间，但也意味着我的艺术技能从未超越普通十岁孩子的水平。对于一个真正的项目，我会寻求专业人士来帮助设计和样式化内容，但对于这个示例，我将独自完成，这意味着要尽可能克制和一致地应用`Bootstrap`。

## 为 RsvpForm 视图添加样式

`Bootstrap`定义了可用于样式化表单的类。我不打算深入细节，但您可以在清单2-25中看到我如何应用这些类。

```csharp
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <title>RsvpForm</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="text-center">
        <h3>RSVP</h3>
        <form asp-action="RsvpForm" method="post">
            <div class="form-group">
                <label>Your name:</label>
                <input asp-for="Name" class="form-control" />
            </div>
            <div class="form-group">
                <label>Your email:</label>
                <input asp-for="Email" class="form-control" />
            </div>
            <div class="form-group">
                <label>Your phone:</label>
                <input asp-for="Phone" class="form-control" />
            </div>
            <div class="form-group">
                <label>Will you attend?</label>
                <select asp-for="WillAttend" class="form-control">
                    <option value="">Choose an option</option>
                    <option value="true">Yes, I'll be there</option>
                    <option value="false">No, I can't come</option>
                </select>
            </div>
            <button type="submit" class="btn btn-primary">Submit RSVP</button>
        </form>
    </div>
</body>
</html>
```

**Listing 2-25.** Adding Bootstrap to the RsvpForm.cshtml File

此示例中的`Bootstrap`类创建了一个标题，只是为了给布局提供结构。为了样式化表单，我使用了`form-group`类，它用于样式化包含`label`和关联的`input`或`select`元素的元素。您可以在图2-24中看到样式的效果。

![A338050_6_En_2_Fig24_HTML.jpg](img/A338050_6_En_2_Fig24_HTML.jpg)

**图 2-24.** 为 RsvpForm 视图设置样式

## 为 Thanks 视图添加样式

下一个需要样式化的视图文件是`Thanks.cshtml`，您可以在清单2-26中看到我是如何做到的，使用的CSS类与我用于其他视图的类相似。为了使应用程序更易于管理，一个良好的原则是尽可能避免重复代码和标记。MVC提供了几个有助于减少重复的功能，我将在后续章节中描述这些功能。这些功能包括Razor布局（第5章）、分部视图（第21章）和视图组件（第22章）。

```csharp
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <title>Thanks</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="text-center">
        <h3>Thank you, @Model.Name!</h3>
        @if (Model.WillAttend == true)
        {
            @:It's great that you're coming. The drinks are already in the fridge!
        }
        else
        {
            @:Sorry to hear that you can't make it, but thanks for letting us know.
        }
        <p>Click here to see who is coming.</p>
    </div>
</body>
</html>
```

**Listing 2-26.** Applying Bootstrap to the Thanks.cshtml File

图2-25显示了样式的效果。

![A338050_6_En_2_Fig25_HTML.jpg](img/A338050_6_En_2_Fig25_HTML.jpg)

**图 2-25.** 为 Thanks 视图设置样式

## 为 List 视图添加样式

最后一个需要样式化的视图是`ListResponses`，它展示了与会者列表。样式化内容遵循与所有`Bootstrap`样式相同的基本方法，如清单2-27所示。

```csharp
@model IEnumerable<PartyInvites.Models.GuestResponse>

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <title>Responses</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="text-center">
        <h3>Here is the list of people attending the party</h3>
        <table class="table">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Email</th>
                    <th>Phone</th>
                </tr>
            </thead>
            <tbody>
                @foreach (PartyInvites.Models.GuestResponse r in Model)
                {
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

**Listing 2-27.** Adding Bootstrap to the ListResponses.cshtml File

图 2-26 显示了与会者表格的呈现方式。将这些样式添加到视图中，完成了示例应用程序，该应用程序现在满足了所有开发目标，并且外观有了很大改善。

![A338050_6_En_2_Fig26_HTML.jpg](img/A338050_6_En_2_Fig26_HTML.jpg)

**图 2-26.** 为 `ListResponses` 视图设置样式

# 总结

在本章中，我创建了一个新的 MVC 项目，并使用它构建了一个简单的数据输入应用程序，让您初步了解了 ASP.NET Core MVC 的架构和方法。我跳过了一些关键特性（包括 Razor 语法、路由和测试），但我将在后续章节中深入探讨这些主题。在下一章中，我将描述 MVC 设计模式，这是使用 ASP.NET Core MVC 进行有效开发的基础。

# 3. MVC 模式、项目与约定

在深入探讨 ASP.NET Core MVC 的细节之前，我想确保您熟悉 MVC 设计模式、其背后的思想以及它如何转化为 ASP.NET Core MVC 项目。您可能已经了解我在本章中讨论的一些思想和约定，特别是如果您进行过高级 ASP.NET 或 C# 开发。如果没有，我鼓励您仔细阅读——充分理解 MVC 背后的原理，有助于您在继续阅读本书时将框架的特性置于上下文中。

## MVC 的历史

术语 `model-view-controller` 自 20 世纪 70 年代末就已开始使用，它起源于 Xerox PARC 的 Smalltalk 项目，最初被构想为一种组织早期 GUI 应用程序的方式。原始 MVC 模式的一些细节与 Smalltalk 特定的概念（如屏幕和工具）紧密相关，但更广泛的概念仍然适用于应用程序，并且特别适合 Web 应用程序。

## 理解 MVC 模式

从高层次来看，MVC 模式意味着一个 MVC 应用程序将被拆分为至少三个部分：

*   **模型**，包含或表示用户处理的数据
*   **视图**，用于将模型的某些部分渲染为用户界面
*   **控制器**，处理传入请求，对模型执行操作，并选择要渲染给用户的视图

MVC 架构的每一部分都定义明确且自包含，这被称为**关注点分离**。操作模型中数据的逻辑仅包含在模型中；显示数据的逻辑仅在视图中；处理用户请求和输入的代码仅包含在控制器中。通过清晰划分每个部分，无论应用程序变得多大，在其生命周期内都将更易于维护和扩展。

### 理解模型

模型——MVC 中的 M——包含用户处理的数据。模型有两种主要类型：视图模型，它仅表示从控制器传递给视图的数据；以及领域模型，它包含业务领域中的数据，以及用于创建、存储和操作这些数据的操作、转换和规则，这些统称为模型逻辑。

模型是应用程序工作领域的定义。例如，在银行应用程序中，模型代表应用程序所支持的银行中的所有内容，例如账户、总账和客户的信用额度，以及可用于操作模型中数据的操作，例如存款和从账户中取款。模型还负责维护数据的整体状态和一致性——例如，确保所有交易都添加到分类账中，并且客户提取的金额不超过其有权提取的金额或银行拥有的金额。

对于 MVC 模式中的每个组件，我将描述应该包含和不应该包含的内容。使用 MVC 模式构建的应用程序中的模型应该：

*   包含领域数据
*   包含用于创建、管理和修改领域数据的逻辑
*   提供一个干净的 API，公开模型数据及其上的操作

模型不应该：

*   公开模型数据如何获取或管理的细节（换句话说，数据存储机制的细节不应暴露给控制器和视图）
*   包含基于用户交互转换模型的逻辑（因为这是控制器的工作）
*   包含向用户显示数据的逻辑（这是视图的工作）

确保模型与控制器和视图隔离的好处是，您可以更轻松地测试逻辑（我将在第 7 章中描述单元测试），并且增强和维护整个应用程序更简单、更容易。

**提示**

许多刚接触 MVC 模式的开发者会对在数据模型中包含逻辑的想法感到困惑，认为 MVC 模式的目标是将数据与逻辑分离。这是一种误解：MVC 模式的目标是将应用程序划分为三个功能区域，每个区域都可能包含逻辑和数据。目标不是从模型中消除逻辑。相反，是确保模型只包含用于创建和管理模型数据的逻辑。

### 理解控制器

控制器是 MVC 模式中的连接组织，充当数据模型和视图之间的通道。控制器定义了一些操作，这些操作提供了操作数据模型的业务逻辑，并提供了视图向用户显示的数据。

使用 MVC 模式构建的控制器应该：

*   包含基于用户交互更新模型所需的操作

控制器不应该：

*   包含管理数据外观的逻辑（这是视图的工作）
*   包含管理数据持久性的逻辑（这是模型的工作）

### 理解视图

视图包含向用户显示数据或从用户捕获数据以便控制器操作处理所需的逻辑。视图应该：

*   包含向用户呈现数据所需的逻辑和标记

视图不应该：

*   包含复杂的逻辑（这最好放在控制器中）

视图可以包含逻辑，但应保持简单并谨慎使用。在视图中放置除最简单的方法调用或表达式之外的任何内容，都会使整个应用程序更难以测试和维护。

## ASP.NET 对 MVC 的实现

顾名思义，ASP.NET Core MVC 将抽象的 MVC 模式适配到 ASP.NET 和 C# 开发领域。在 ASP.NET Core MVC 中，控制器是 C# 类，通常派生自 `Microsoft.AspNetCore.Mvc.Controller` 类。从 `Controller` 派生的类中的每个 `public` 方法都是一个操作方法，它与一个 URL 相关联。当向与操作方法关联的 URL 发送请求时，该操作方法中的语句会按顺序执行，以对领域模型执行某些操作，然后选择要显示给客户端的视图。图 3-1 展示了控制器、模型和视图之间的交互。

![A338050_6_En_3_Fig1_HTML.jpg](img/A338050_6_En_3_Fig1_HTML.jpg)

**图 3-1.** MVC 应用程序中的交互

ASP.NET Core MVC 使用一个名为 Razor 的视图引擎，该引擎负责处理视图以生成对浏览器的响应。Razor 视图是包含 C# 逻辑的 HTML 模板，这些逻辑用于处理模型数据，以生成响应模型变化的动态内容。我将在第 5 章解释 Razor 的工作原理。

ASP.NET Core MVC 对领域模型的实现没有任何约束。你可以使用常规的 C# 对象创建模型，并使用 .NET 支持的任何数据库、对象关系映射框架或其他数据工具来实现持久化。

## 将 MVC 与其他模式进行比较

MVC 当然不是唯一的软件架构模式。还有许多其他模式，其中一些非常流行，或者至少曾经非常流行。通过观察替代方案，你可以学到很多关于 MVC 的知识。在接下来的章节中，我将简要描述构建应用程序的不同方法，并将它们与 MVC 进行对比。有些模式是 MVC 主题的近似变体，而另一些则完全不同。

我并不是说 MVC 是适用于所有情况的完美模式。我主张选择最佳的方法来解决手头的问题。正如你将看到的，在某些情况下，一些竞争模式与 MVC 一样有用，甚至更好。我鼓励你在选择模式时做出明智且深思熟虑的决定。你正在阅读这本书的事实表明你已经对 MVC 模式有了一定的承诺，但保持尽可能广阔的视野总是有益的。

### 理解智能 UI 模式

最常见的设计模式之一被称为智能用户界面（smart UI）。大多数程序员在其职业生涯中都曾创建过智能 UI 应用程序——我当然也做过。如果你使用过 Windows Forms 或 ASP.NET Web Forms，那么你也做过。

为了构建智能 UI 应用程序，开发者构建一个用户界面，通常是通过将一组组件或控件拖放到设计图面或画布上。控件通过为按钮按下、按键、鼠标移动等事件发出事件来报告与用户的交互。开发者添加代码以在一系列事件处理程序中响应这些事件；这些是当特定组件上的特定事件被触发时被调用的小代码块。这创建了一个单体应用程序，如图 3-2 所示。处理用户界面的代码和业务代码完全混合在一起，没有任何关注点分离。定义数据输入可接受值、查询数据或修改用户帐户的代码最终分散在各处，通过事件预期的顺序耦合在一起。

![A338050_6_En_3_Fig2_HTML.jpg](img/A338050_6_En_3_Fig2_HTML.jpg)

**图 3-2.** 智能 UI 模式

智能 UI 非常适合简单项目，因为你可以快速获得良好的结果（相比之下，MVC 开发需要初始投入才能交付成果，你将在第 8 章看到）。智能 UI 也适用于用户界面原型设计。这些设计图面工具可能非常出色，如果你与客户坐在一起并希望捕获界面的外观和流程需求，智能 UI 工具可以是一种快速且响应迅速的方式来生成和测试不同的想法。

最大的缺点是智能 UI 难以维护和扩展。将领域模型和业务逻辑代码与用户界面代码混合在一起会导致重复，其中相同的业务逻辑片段被复制并粘贴以支持新添加的组件。找到所有重复的部分并应用修复可能很困难。在不破坏现有功能的情况下添加新功能几乎是不可能的。测试智能 UI 应用程序也可能很困难。唯一的方法是模拟用户交互，这远非理想，并且难以提供完整的测试覆盖率。

在 MVC 的世界中，智能 UI 通常被称为反模式：一种应该不惜一切代价避免的东西。这种反感至少部分源于人们在花费了部分职业生涯试图开发和维护失控的智能 UI 应用程序之后，来寻找 MVC 作为替代方案。

话虽如此，断然拒绝智能 UI 模式是错误的。智能 UI 模式并非一无是处，这种方法也有积极的方面。智能 UI 应用程序开发快速且容易。组件和设计工具的生产商投入了大量精力来使开发体验愉快，即使是最缺乏经验的程序员也能在短短几个小时内制作出看起来专业且功能合理的东西。

智能 UI 应用程序最大的弱点——可维护性——在小型开发工作中不会出现。如果你正在为一个小众受众制作一个简单的工具，智能 UI 应用程序可能是一个很好的解决方案。MVC 应用程序的额外复杂性根本不值得。

### 理解模型-视图架构

在智能 UI 应用程序中，维护问题往往出现在业务逻辑领域，这些逻辑最终分散在整个应用程序中，使得进行更改或添加功能成为一个令人担忧的过程。模型-视图架构在这方面提供了改进，它将业务逻辑提取到一个单独的领域模型中。这样做时，数据、流程和规则都集中在应用程序的一个部分中，如图 3-3 所示。

![A338050_6_En_3_Fig3_HTML.jpg](img/A338050_6_En_3_Fig3_HTML.jpg)

**图 3-3.** 模型-视图模式

模型-视图架构可能比单体智能 UI 模式有所改进——例如，它更容易维护——但会出现两个问题。第一个问题是，由于 UI 和领域模型紧密集成，对两者进行单元测试可能很困难。第二个问题源于实践，而不是模式的定义。模型通常包含大量的数据访问代码——这并非必然，但通常如此——这意味着数据模型不仅包含业务数据、操作和规则。

### 理解经典三层架构

为了解决模型-视图架构的问题，三层模式将持久化代码从领域模型中分离出来，并将其放置在一个称为数据访问层（DAL）的新组件中。如图 3-4 所示。

![A338050_6_En_3_Fig4_HTML.jpg](img/A338050_6_En_3_Fig4_HTML.jpg)

**图 3-4.** 三层模式

三层架构是业务应用程序中使用最广泛的模式。它对用户界面的实现方式没有限制，并且在不至于过于复杂的前提下，提供了良好的关注点分离。此外，如果处理得当，可以创建数据访问层（DAL），使得单元测试相对容易。你可以看到经典的三层应用程序与 MVC 模式之间的明显相似之处。区别在于，当 UI 层直接与点击事件驱动的 GUI 框架（如 Windows Forms 或 ASP.NET Web Forms）耦合时，几乎不可能执行自动化单元测试。而且，由于三层应用程序的 UI 部分可能很复杂，因此存在大量无法进行严格测试的代码。

在最坏的情况下，三层模式在 UI 层缺乏强制性的约束，意味着许多此类应用程序最终只是伪装成智能 UI 应用程序，实际上并没有真正的关注点分离。这会导致最糟糕的结果：一个无法测试、难以维护且过度复杂的应用程序。

## 理解 MVC 的变体

我已经描述了 MVC 应用程序的核心设计原则，特别是它们如何应用于 ASP.NET Core MVC。其他人对模式的某些方面有不同的解释，并对其进行了补充、调整或改编，以适应其项目的范围和主题。在接下来的章节中，我将简要概述 MVC 主题的两种最流行的变体。理解这些变体对于使用 ASP.NET Core MVC 并非必需，我提供这些信息只是为了完整性，因为你会在大多数关于软件模式的讨论中听到这些术语。

### 理解模型-视图-展示器模式

模型-视图-展示器（MVP）是 MVC 的一种变体，旨在更轻松地适应有状态的 GUI 平台，如 Windows Forms 或 ASP.NET Web Forms。这是一种值得尝试的方法，旨在获得智能 UI 模式的最佳方面，同时避免其通常带来的问题。

在这种模式中，展示器承担与 MVC 控制器相同的职责，但它与有状态的视图有更直接的关系，根据用户的输入和操作直接管理 UI 组件中显示的值。这种模式有两种实现方式。

-   被动视图实现：在这种实现中，视图不包含任何逻辑。视图只是 UI 控件的容器，由展示器直接操作。
-   监督控制器实现：在这种实现中，视图可能负责部分表示逻辑（例如数据绑定），并且被赋予了对来自领域模型的数据源的引用。

这两种方法的区别在于视图的智能程度。无论哪种方式，展示器都与 GUI 框架解耦，这使得展示器逻辑更简单，并且适合进行单元测试。

### 理解模型-视图-视图模型模式

模型-视图-视图模型（MVVM）模式是 MVC 的一种较新变体。它起源于微软，并用于 Windows Presentation Foundation（WPF）。在 MVVM 模式中，模型和视图的角色与它们在 MVC 中的角色相同。区别在于 MVVM 中的视图模型概念，它是用户界面的抽象表示——通常是一个 C#类，它既公开要在 UI 中显示的数据的属性，也公开可以从 UI 调用的数据操作。与 MVC 控制器不同，MVVM 视图模型不认为存在视图（或任何特定的 UI 技术）。MVVM 视图使用 WPF 的绑定功能，将视图中控件公开的属性（如下拉菜单中的项目，或按下按钮的效果）与视图模型公开的属性进行双向关联。

> **提示**
> MVC 模式也使用术语“视图模型”，但指的是一个简单的模型类，仅用于将数据从控制器传递到视图，这与领域模型不同，领域模型是数据、操作和规则的复杂表示。

## 理解 ASP.NET Core MVC 项目

当你创建一个新的 ASP.NET Core MVC 项目时，Visual Studio 会为你提供一些关于项目中初始内容的选择。其目的是为了简化新开发人员的学习过程，并为常见功能和任务应用一些省时的最佳实践。我并不喜欢这种千篇一律的项目或代码生成方法。初衷是好的，但执行效果总是差强人意。我最喜欢 ASP.NET 和 MVC 的特点之一就是，在定制平台以适应我的开发风格方面，我有极大的灵活性。Visual Studio 创建并填充的项目、类和视图让我感觉受到了约束，不得不按照别人的风格工作。我还发现这些内容和配置过于通用和乏味，没什么用处。微软不可能知道需要什么样的应用程序，所以它覆盖了所有基础，但方式过于笼统，以至于我最终还是会删除默认内容。

我的建议（给那些碰巧问起的人）是从一个空项目开始，然后添加你需要的文件夹、文件和包。这样你不仅能学到更多关于 MVC 工作方式的知识，还能完全控制你的应用程序包含什么。

但我的偏好不应影响你的开发体验。你可能会发现这些模板比我认为的更有用，特别是如果你是 ASP.NET 开发新手，并且还没有形成适合自己的开发风格。你也可能会发现项目模板是一个有用的资源和创意的来源，不过在你完全理解某个功能的工作原理之前，应该谨慎地将其添加到应用程序中。

### 创建项目

当你首次创建一个新的 ASP.NET Core 项目时，有三个基本的起点可供选择：空模板、Web API 模板和 Web 应用程序模板，如图 3-5 所示。

![A338050_6_En_3_Fig5_HTML.jpg](img/A338050_6_En_3_Fig5_HTML.jpg)

**图 3-5.** ASP.NET Core 项目模板

空项目模板包含 ASP.NET Core 的基础结构，但不包含 MVC 应用程序所需的库或配置。Web API 项目模板包含 ASP.NET Core 和 MVC，并附带一个示例应用程序，演示如何接收和处理来自客户端的 Ajax 请求。Web 应用程序项目模板包含 ASP.NET Core 和 MVC，并附带一个示例应用程序，演示如何生成 HTML 内容。Web API 和 Web 应用程序模板可以配置不同的用户身份验证和授权访问方案。

项目模板可能会给人一种印象，即你需要遵循特定的路径来创建某种类型的 ASP.NET 应用程序，但事实并非如此。这些模板只是通向相同功能的不同起点，你可以向使用任何模板创建的项目中添加你需要的任何功能。例如，我将在第 20 章解释如何处理 Ajax 请求，在第 28-30 章解释身份验证和授权，所有这些我都是从空项目模板开始的。

因此，项目模板之间的真正区别在于 Visual Studio 创建项目时添加的初始库、配置文件、代码和内容集。最简单的模板（Empty）与最复杂的模板（Web Application）之间存在许多差异，如图 3-6 所示，该图展示了使用每种模板创建项目后的解决方案资源管理器。对于 Web Application 模板，我不得不将解决方案资源管理器聚焦到不同的文件夹，因为单个列表对于印刷页面来说太长了。

![A338050_6_En_3_Fig6_HTML.jpg](img/A338050_6_En_3_Fig6_HTML.jpg)

**图 3-6.** Empty 和 Web Application 模板添加到项目中的默认内容

Web Application 模板添加到项目中的额外文件看起来令人生畏，但其中一些只是占位符或通用功能的示例实现。其他一些文件则用于设置 MVC 或配置 ASP.NET。还有一些是客户端库，你将把它们整合到应用程序生成的 HTML 中。文件列表现在可能看起来令人不知所措，但当你读完本书时，你就会理解每个文件的作用。

无论你使用哪个模板创建项目，都会出现一些通用的文件夹和文件。项目中的某些项目具有特殊角色，这些角色被硬编码到 ASP.NET、MVC 或 Visual Studio 提供的某个工具中。其他项目则遵循大多数 ASP.NET 或 MVC 项目中使用的命名约定。在表 3-1 中，我描述了在 ASP.NET Core MVC 项目中会遇到的重要文件和文件夹，其中一些默认情况下不存在于项目中，但我会在后续章节中介绍。

**表 3-1.** MVC 项目项摘要

| 文件夹或文件 | 描述 |
| --- | --- |
| `/Areas` | Areas 是将大型应用程序划分为较小部分的一种方式。我在第 16 章中描述了 Areas。 |
| `/Dependencies` | Dependencies 项提供了项目所依赖的所有包的详细信息。我在第 6 章中描述了 Visual Studio 使用的包管理器。 |
| `/Components` | 这是定义视图组件类的地方，这些组件用于显示购物车等独立功能。我在第 22 章中描述了视图组件。 |
| `/Controllers` | 这是放置控制器类的地方。这是一个约定。你可以将控制器类放在任何你喜欢的地方，因为它们都会被编译到同一个程序集中。我在第 17 章中详细描述了控制器。 |
| `/Data` | 这是定义数据库上下文类的地方，尽管我倾向于忽略这个约定，并在 `Models` 文件夹中定义它们，如第 8 章所示。 |
| `/Migrations` | 这是存储数据库架构详细信息的地方，以便可以更新部署数据库。我在第 12 章中演示了部署过程。 |
| `/Models` | 这是放置视图模型和领域模型类的地方。这是一个约定。你可以在项目中的任何位置或单独的项目中定义模型类。 |
| `/Views` | 此目录保存视图和分部视图，通常按与其关联的控制器命名的文件夹分组。我在第 21 章中详细描述了视图。 |
| `/Views/Shared` | 此目录保存不特定于单个控制器的布局和视图。我在第 21 章中详细描述了视图。 |
| `/Views/_ViewImports.cshtml` | 此文件用于指定将包含在 Razor 视图文件中的命名空间，如第 5 章所述。它还用于设置标记帮助器，如第 23 章所述。 |
| `/Views/_ViewStart.cshtml` | 此文件用于为 Razor 视图引擎指定默认布局，如第 5 章所述。 |
| `/bower.json` | 此文件默认是隐藏的。它包含由 Bower 包管理器管理的包列表，如第 6 章所述。 |
| `/project.json` | 此文件为项目指定一些基本配置选项，包括其使用的 NuGet 包，如第 6 章所述。 |
| `/Program.cs` | 此类配置应用程序的托管平台，如第 14 章所述。 |
| `/Startup.cs` | 此类配置应用程序，如第 14 章所述。 |
| `/wwwroot` | 这是放置 CSS 文件和图像等静态内容的地方。Bower 包管理器也在此处安装 JavaScript 和 CSS 包，如第 6 章所述。 |

**注意**

表 3-1 中描述的所有文件夹和文件都位于 `src` 文件夹中，Visual Studio 在项目解决方案中创建 ASP.NET Core MVC 项目的位置。

### 理解 MVC 约定

MVC 项目中有两种约定。第一种只是关于你可能希望如何组织项目的建议。例如，通常将你依赖的第三方 JavaScript 和 CSS 包放在 `wwwroot/lib` 文件夹中。这是其他 MVC 开发者期望找到它们的地方，也是包管理器安装它们的地方。但你可以自由地重命名 `lib` 文件夹，或者完全删除它并将你的包放在其他地方。只要你的视图中的 `script` 和 `link` 元素引用你最终确定的位置，这不会阻止 MVC 运行你的应用程序。

另一种约定源于“约定优于配置”原则，这是使 Ruby on Rails 如此受欢迎的主要卖点之一。例如，约定优于配置意味着你不需要显式配置控制器及其视图之间的关联。你只需为文件遵循特定的命名约定，一切就能正常工作。在处理这种约定时，更改项目结构的灵活性较小。以下各节解释了用于替代配置的约定。

**提示**

所有约定都可以通过用你自己的实现替换标准 MVC 组件来更改。我在本书中描述了实现此目的的不同方法，以帮助解释 MVC 应用程序的工作原理，但这些是你在大多数项目中会遇到的约定。

#### 遵循控制器类的约定

控制器类的名称以 `Controller` 结尾，例如 `ProductController`、`AdminController` 和 `HomeController`。当从项目中的其他地方引用控制器时（例如，使用 HTML 帮助器方法时），你指定名称的第一部分（例如 `Product`），MVC 会自动将 `Controller` 附加到名称并开始查找控制器类。

**提示**

你可以通过创建模型约定来更改此行为，我在第 31 章中对此进行了描述。

#### 遵循视图的约定

视图位于 `/Views/Controllername` 文件夹中。例如，与 `ProductController` 类关联的视图将位于 `/Views/Product` 文件夹中。注意我省略了类名中的 `Controller` 部分，从 `Views` 文件夹来看：`/Views/Product`，而不是 `/Views/ProductController`。这起初可能看起来违反直觉，但很快就会成为习惯。

MVC 期望动作方法的默认视图应以该方法命名。例如，与名为 `List` 的动作方法关联的默认视图应命名为 `List.cshtml`。因此，对于 `ProductController` 类中的 `List` 动作方法，默认视图应为 `/Views/Product/List.cshtml`。当你在动作方法中返回调用 `View` 方法的结果时，会使用默认视图，如下所示：

```csharp
public ViewResult List()
{
    return View();
}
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

注意，我没有包含文件扩展名或视图的路径。在查找视图时，MVC 会先查找以控制器命名的文件夹，然后查找`/Views/Shared`文件夹。这意味着我可以将多个控制器共用的视图放在`/Views/Shared`文件夹中，MVC 会找到它们。

## 遵循布局约定

布局的命名约定是在文件名前加上下划线（`_`）字符，布局文件放置在`/Views/Shared`文件夹中。此布局通过`/Views/_ViewStart.cshtml`文件默认应用于所有视图。如果你不希望将默认布局应用于视图，可以在`_ViewStart.cshtml`中更改设置（或完全删除该文件），以在视图中指定其他布局，如下所示：

```
@{
    Layout = "∼/_MyLayout.cshtml";
}
```

或者你可以禁用某个视图的任何布局，如下所示：

```
@{
    Layout = null;
}
```

# 总结

在本章中，我向你介绍了 MVC 架构模式，并将其与你可能之前见过或听说过的其他模式进行了比较。我讨论了领域模型的重要性，并介绍了依赖注入，它允许你解耦组件，以强制实现应用程序各部分之间的严格分离。在下一章中，我将解释 Visual Studio MVC 项目的结构，并描述 MVC Web 应用程序开发中使用的 C# 语言基本特性。

# 4. 基本 C# 特性

在本章中，我描述了 Web 应用程序开发中使用的 C# 特性，这些特性并未被广泛理解，或者经常引起混淆。然而，这不是一本关于 C# 的书，因此我只为每个特性提供一个简短的示例，以便你能够理解本书其余部分的示例，并在自己的项目中利用这些特性。表 4-1 总结了本章内容。

**表 4-1. 章节总结**

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 避免访问 null 引用上的属性 | 使用 null 条件运算符 | 6–9 |
| 简化 C# 属性 | 使用自动实现的属性 | 10–12 |
| 简化字符串组合 | 使用字符串插值 | 13 |
| 在单个步骤中创建对象并设置其属性 | 使用对象或集合初始化器 | 14–17 |
| 向无法修改的类添加功能 | 使用扩展方法 | 18–25 |
| 简化委托和单语句方法的使用 | 使用 Lambda 表达式 | 26–33 |
| 使用隐式类型 | 使用`var`关键字 | 34 |
| 创建对象而不定义类型 | 使用匿名类型 | 35–36 |
| 简化异步方法的使用 | 使用`async`和`await`关键字 | 37–40 |
| 获取类方法或属性的名称而不定义静态字符串 | 使用`nameof`表达式 | 41–42 |

## 准备示例项目

在本章中，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为`LanguageFeatures`的新 Visual Studio 项目。我取消了“将 Application Insights 添加到项目”选项，并单击了“确定”按钮，如图 4-1 所示。

![A338050_6_En_4_Fig1_HTML.jpg](img/A338050_6_En_4_Fig1_HTML.jpg)

**图 4-1. 选择项目类型**

当显示不同的 ASP.NET 项目配置时，我选择了“空”模板，如图 4-2 所示，并单击“确定”按钮创建项目。

![A338050_6_En_4_Fig2_HTML.jpg](img/A338050_6_En_4_Fig2_HTML.jpg)

**图 4-2. 选择初始项目内容**

## 启用 ASP.NET Core MVC

空项目模板创建的项目包含最少的 ASP.NET Core 配置，没有任何 MVC 支持。这意味着 Web 应用程序模板添加的占位符内容不存在，但也意味着需要一些额外的步骤来启用 MVC，以便控制器和视图等功能能够正常工作。在本节中，我进行了必要的更改以在项目中启用 MVC 设置，但我暂时不会详细说明每个步骤的作用。第一步是添加 MVC 的 .NET 程序集，这是在`project.json`文件的`dependencies`部分完成的，如代码清单 4-1 所示。

```
"dependencies": {
    "Microsoft.NETCore.App": {
        "version": "1.0.0",
        "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0"
},
```

**代码清单 4-1. 在`project.json`文件中添加 MVC 程序集**

`project.json`文件的`dependencies`部分列出了项目所需的程序集。我添加了`Microsoft.AspNetCore.Mvc`程序集，其中包含 MVC 类。请注意，在添加`Microsoft.AspNetCore.Mvc`程序集的那一行之前，其上一行的末尾添加了逗号。JSON 配置文件对正确格式很敏感，很容易忘记添加逗号，这会导致错误。

> **提示**
> 每个程序集都指定了一个版本号。你必须确保指定的所有程序集版本能够协同工作。当你编辑`project.json`文件时，Visual Studio 会提供可用程序集版本的列表，最简单的方法是确保你为`Microsoft.AspNetCore.Mvc`指定的版本与`dependencies`部分中 Visual Studio 在创建项目时添加的现有程序集的版本相同。

下一步是告诉 ASP.NET 使用 MVC，这是在`Startup`类中完成的，如代码清单 4-2 所示。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace LanguageFeatures {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**代码清单 4-2. 在`Startup.cs`文件中启用 MVC**

我将在第 14 章解释如何配置 ASP.NET Core MVC 应用程序，但代码清单 4-2 中添加的两个语句使用默认配置和约定提供了基本的 MVC 设置。

## 创建 MVC 应用程序组件

现在 MVC 已设置好，我可以添加 MVC 应用程序组件，这些组件将用于演示重要的 C# 语言特性。

## 创建模型

我首先创建了一个简单的模型类，以便有一些数据可以处理。我添加了一个名为`Models`的文件夹，并在其中创建了一个名为`Product.cs`的类文件，用于定义代码清单 4-3 中所示的类。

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

**清单 4-3：`Models` 文件夹中 `Product.cs` 文件的内容**

`Product` 类定义了 `Name` 和 `Price` 属性，并包含一个名为 `GetProducts` 的 `static` 方法，该方法返回一个 `Product` 数组。`GetProducts` 方法返回的数组中包含的一个元素被设置为 `null`。

### 创建控制器和视图

对于本章的示例，我使用一个简单的控制器来演示不同的语言特性。我创建了一个 `Controllers` 文件夹，并在其中添加了一个名为 `HomeController.cs` 的类文件，其内容如清单 4-4 所示。使用默认的 MVC 配置时，`Home` 控制器是 MVC 默认发送 HTTP 请求的目标。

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

**清单 4-4：`Controllers` 文件夹中 `HomeController.cs` 文件的内容**

`Index` 操作方法指示 MVC 渲染默认视图，并向其传递一个字符串数组，该数组将包含在发送给客户端的 HTML 中。为了创建相应的视图，我添加了一个 `Views/Home` 文件夹（先创建 `Views` 文件夹，再在其中添加 `Home` 文件夹），并添加了一个名为 `Index.cshtml` 的视图文件，其内容如清单 4-5 所示。

```html
@model IEnumerable<string>

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Language Features</title>

</head>

<body>

    <ul>

    @foreach (string s in Model) {

        <li>@s</li>

    }

    </ul>

</body>

</html>
```

**清单 4-5：`Views/Home` 文件夹中 `Index.cshtml` 文件的内容**

如果通过从“调试”菜单中选择“开始调试”来运行示例应用程序，您将看到如图 4-3 所示的输出。

![A338050_6_En_4_Fig3_HTML.jpg](img/A338050_6_En_4_Fig3_HTML.jpg)

**图 4-3：运行示例应用程序**

由于本章所有示例的输出都是文本，我将像这样显示浏览器显示的消息：

```
C#

Language

Features
```

## 使用 Null 条件运算符

Null 条件运算符允许更优雅地检测 `null` 值。在 MVC 开发中，当您需要判断请求是否包含特定的标头或值，或者模型是否包含特定的数据项时，可能需要进行大量的 `null` 值测试。传统上，处理 `null` 值需要进行显式检查，当需要同时检查对象及其属性时，这会变得繁琐且容易出错。Null 条件运算符使这个过程更简单、更简洁，如清单 4-6 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using System.Collections.Generic;

using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

List<string> results = new List<string>();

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

**清单 4-6：在 `HomeController.cs` 文件中检测 `null` 值**

`Product` 类定义的静态 `GetProducts` 方法返回一个对象数组，我在控制器的 `Index` 操作方法中检查该数组，以获取 `Name` 和 `Price` 值的列表。问题在于，数组中的对象和属性的值都可能为 `null`，这意味着我不能在 `foreach` 循环中直接引用 `p.Name` 或 `p.Price`，否则会导致 `NullReferenceException`。为了避免这种情况，我使用了 null 条件运算符，如下所示：

```csharp
...

string name = p?.Name;

decimal? price = p?.Price;

...
```

Null 条件运算符是一个问号（`?` 字符）。如果 `p` 为 `null`，那么 `name` 也将被设置为 `null`。如果 `p` 不为 `null`，那么 `name` 将被设置为 `Person.Name` 属性的值。`Price` 属性也经过同样的测试。请注意，使用 null 条件运算符时，您赋值的变量必须能够被赋值为 `null`，这就是为什么 `price` 变量被声明为可空 decimal 类型（`decimal?`）的原因。

### 链式使用 Null 条件运算符

Null 条件运算符可以链式使用，以在对象层次结构中导航，这使其真正成为简化代码和实现安全导航的有效工具。在清单 4-7 中，我为 `Product` 类添加了一个属性，该属性嵌套了引用，从而创建了更复杂的对象层次结构。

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

**清单 4-7：在 `Product.cs` 文件中添加属性**

每个 `Product` 对象都有一个 `Related` 属性，该属性可以引用另一个 `Product` 对象。在 `GetProducts` 方法中，我为代表皮划艇的 `Product` 对象设置了 `Related` 属性。清单 4-8 展示了如何链式使用 null 条件运算符来导航对象属性，而不会引发异常。

```csharp
using Microsoft.AspNetCore.Mvc;

using System.Collections.Generic;

using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

List<string> results = new List<string>();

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

**清单 4-8：在 `HomeController.cs` 文件中检测嵌套的 `null` 值**

`null` 条件运算符可以应用于属性链的每个部分，如下所示：

```csharp
...
string relatedName = p?.Related?.Name;
...
```

结果是，当 `p` 为 `null` 或 `p.Related` 为 `null` 时，`relatedName` 变量将为 `null`。否则，该变量将被赋值为 `p.Related.Name` 属性的值。如果运行该示例，您将在浏览器窗口中看到以下输出：

```
Name: Kayak, Price: 275, Related: Lifejacket
Name: Lifejacket, Price: 48.95, Related:
Name: , Price: , Related:
```

### 结合使用条件运算符和合并运算符

将 `null` 条件运算符（单个问号）与 `null` 合并运算符（两个问号）结合使用，可以设置一个回退值，以避免在应用程序中使用 `null` 值，这非常有用，如清单 4-9 所示。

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
                results.Add(string.Format("Name: {0}, Price: {1}, Related: {2}",
                    name, price, relatedName));
            }
            return View(results);
        }
    }
}
```

**清单 4-9.** 在 `HomeController.cs` 文件中组合使用空值运算符

空条件运算符确保在遍历对象属性时不会出现 `NullReferenceException`，而空合并运算符则确保浏览器显示的结果中不包含 `null` 值。如果运行该示例，你将在浏览器窗口中看到以下结果：

```
Name: Kayak, Price: 275, Related: Lifejacket
Name: Lifejacket, Price: 48.95, Related: 
Name: , Price: 0, Related: 
```

### 使用自动实现的属性

C# 支持自动实现的属性，我在上一节中为 `Person` 类定义属性时就使用了该特性，如下所示：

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

该特性允许我定义属性时无需实现 `get` 和 `set` 方法体。使用自动实现的属性特性意味着，像这样定义一个属性：

```csharp
...
public string Name { get; set; }
...
```

等价于以下代码：

```csharp
...
public string Name {
    get { return name; }
    set { name = value; }
}
...
```

这种特性被称为语法糖，它让 C# 使用起来更愉悦——在本例中，它消除了每个属性都要重复编写的冗余代码，同时并未实质性地改变语言的行为方式。“糖”这个术语可能听起来带有贬义，但任何能让代码更易于编写和维护的改进都是有益的，尤其是在大型复杂项目中。

### 使用自动实现属性初始化器

自动实现的属性自 C# 3.0 起就已得到支持。最新版本的 C# 支持为自动实现的属性使用初始化器，这样无需使用构造函数即可设置初始值，如清单 4-10 所示。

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

**清单 4-10.** 在 `Product.cs` 文件中使用自动实现属性初始化器

为自动实现的属性赋值并不会阻止后续使用 setter 来更改该属性，它只是让那些最终需要通过构造函数包含一系列属性赋值来提供默认值的简单类型的代码更加整洁。在示例中，初始化器为 `Category` 属性赋值为 `Watersports`。该初始值可以被更改——我在创建 `kayak` 对象时指定了 `Water Craft` 作为其值，就体现了这一点。

### 创建只读的自动实现属性

你可以通过使用初始化器并省略自动实现属性中的 `set` 关键字来创建只读属性，如清单 4-11 所示。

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

**清单 4-11.** 在 `Product.cs` 文件中创建只读属性

`InStock` 属性被初始化为 `true` 且无法更改；但是，可以在类型的构造函数中为其赋值，如清单 4-12 所示。

```csharp
namespace LanguageFeatures.Models {
    public class Product {
        public Product(bool stock = true) {
            InStock = stock;
        }
```

## 清单 4-12. 在 `Product.cs` 文件中为只读属性赋值

```csharp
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

构造函数允许将只读属性的值作为参数指定，如果未提供值，则默认为 `true`。一旦由构造函数设置，该属性值便无法更改。

## 使用字符串内插

`string.Format` 方法是 C# 中用于组合包含数据值的字符串的传统工具。以下是 `Home` 控制器中使用该技术的一个示例：

```csharp
...
results.Add(string.Format("Name: {0}, Price: {1}, Related: {2}",
    name, price, relatedName));
...
```

C# 6.0 增加了一种不同方法的支持，称为字符串内插，它避免了需要确保字符串模板中的 `{0}` 引用与作为参数指定的变量相匹配的问题。相反，字符串内插直接使用变量名，如清单 4-13 所示。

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

## 清单 4-13. 在 `HomeController.cs` 文件中使用字符串内插

内插字符串以 `$` 字符为前缀，并包含“孔位”，即包含在 `{` 和 `}` 字符内的值引用。当字符串被求值时，这些孔位会被指定的变量或常量的当前值填充。

Visual Studio 为创建内插字符串提供 IntelliSense 支持，并在键入 `{` 字符时列出可用的成员；这有助于最大限度地减少拼写错误，并且生成的字符串格式更易于理解。

> **提示：** 字符串内插支持 `string.Format` 方法可用的所有格式说明符。格式说明符作为孔位的一部分包含在内，因此 `$"Price: {price:C2}"` 会将 `price` 值格式化为带有两位小数的货币值。

## 使用对象和集合初始化器

当我在 `Product` 类的静态 `GetProducts` 方法中创建对象时，我使用了对象初始化器，这让我可以在一步操作中创建对象并指定其属性值，如下所示：

```csharp
...
Product kayak = new Product {
    Name = "Kayak",
    Category = "Water Craft",
    Price = 275M
};
...
```

这是另一种语法糖特性，让 C# 更易于使用。如果没有这个特性，我就必须先调用 `Product` 构造函数，然后使用新创建的对象来逐一设置每个属性，如下所示：

```csharp
...
Product kayak = new Product();
kayak.Name = "Kayak";
kayak.Category = "Water Craft";
kayak.Price = 275M;
...
```

一个相关的特性是集合初始化器，它允许在一步操作中创建集合并指定其内容。例如，如果没有初始化器，创建字符串数组需要分别指定数组的大小和数组元素，如清单 4-14 所示。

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

## 清单 4-14. 在 `HomeController.cs` 文件中初始化对象

使用集合初始化器可以将数组的内容作为构造过程的一部分来指定，这隐式地向编译器提供了数组的大小，如清单 4-15 所示。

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

## 清单 4-15. 在 `HomeController.cs` 文件中使用集合初始化器

数组元素在 `{` 和 `}` 字符之间指定，这使得集合的定义更加简洁，并且可以在方法调用中内联定义集合。清单 4-15 中的代码与清单 4-14 中的代码效果相同，如果你运行示例应用程序，将在浏览器窗口中看到以下输出：

```
Bob
Joe
Alice
```

## 使用索引初始化器

C# 6 改进了集合初始化器用于创建使用索引的集合（如字典）的方式。清单 4-16 展示了 `Index` 操作方法，该方法使用 C# 5 初始化字典的方式来定义集合。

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

## 清单 4-16. 在 `HomeController.cs` 文件中初始化字典

初始化此类集合的语法过于依赖 `{` 和 `}` 字符，尤其是在使用对象初始化器创建集合值时。C# 6 编译器支持一种更自然的方式来初始化索引集合，这种方式与集合初始化后检索或修改值的方式一致，如清单 4-17 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
```

## 清单 4-17

在 `HomeController.cs` 文件中使用 C# 集合初始化器语法

```csharp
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

效果是一样的——创建一个字典，其键为 `Kayak` 和 `Lifejacket`，值为 `Product` 对象——但元素是使用用于其他集合操作的索引表示法创建的。如果你运行应用程序，将在浏览器中看到以下结果：

```
Kayak
Lifejacket
```

## 使用扩展方法

扩展方法是一种便捷的方式，可以为你不拥有且无法直接修改的类添加方法。清单 4-18 展示了 `ShoppingCart` 类的定义，我将其添加到 `Models` 文件夹中一个名为 `ShoppingCart.cs` 的文件中，该类表示 `Product` 对象的集合。

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {

public class ShoppingCart {

public IEnumerable<Product> Products { get; set; }

}

}
```

### 清单 4-18

`Models` 文件夹中 `ShoppingCart.cs` 文件的内容

这是一个简单的类，充当 `Product` 对象的 `List` 的包装器（对于这个示例，我只需要一个基本的类）。假设我需要能够确定 `ShoppingCart` 类中 `Product` 对象的总价值，但我无法修改该类本身，可能是因为它来自第三方，我没有源代码。我可以使用扩展方法来添加所需的功能。清单 4-19 展示了 `MyExtensionMethods` 类，我将其添加到 `Models` 文件夹中的 `MyExtensionMethods.cs` 文件中。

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

### 清单 4-19

`Models` 文件夹中 `MyExtensionMethods.cs` 文件的内容

第一个参数前面的 `this` 关键字将 `TotalPrices` 标记为扩展方法。第一个参数告诉 .NET 该扩展方法可以应用于哪个类——在本例中是 `ShoppingCart`。我可以通过使用 `cartParam` 参数来引用应用了扩展方法的 `ShoppingCart` 实例。我的方法枚举 `ShoppingCart` 中的 `Product`，并返回 `Product.Price` 属性的总和。清单 4-20 展示了如何在 `Home` 控制器的操作方法中应用扩展方法。

**注意**

扩展方法不能让你突破类为其方法、字段和属性定义的访问规则。你可以通过使用扩展方法来扩展类的功能，但只能使用你本来就有访问权限的类成员。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            ShoppingCart cart
                = new ShoppingCart { Products = Product.GetProducts() };
            decimal cartTotal = cart.TotalPrices();
            return View("Index", new string[] { $"Total: {cartTotal:C2}" });
        }
    }
}
```

### 清单 4-20

在 `HomeController.cs` 文件中应用扩展方法

关键语句是这一行：

```csharp
...
decimal cartTotal = cart.TotalPrices();
...
```

我调用 `TotalPrices` 方法在 `ShoppingCart` 对象上，就好像它是 `ShoppingCart` 类的一部分一样，尽管它是由另一个完全不同的类定义的扩展方法。.NET 会在当前类的范围内查找扩展类，这意味着它们属于同一个命名空间，或者属于某个 `using` 语句所引用的命名空间。如果你运行该应用程序，你将在浏览器窗口中看到以下输出：

```
Total: $323.95
```

## 将扩展方法应用于接口

我还可以创建应用于接口的扩展方法，这允许我在所有实现该接口的类上调用该扩展方法。清单 4-21 展示了更新后的 `ShoppingCart` 类，它实现了 `IEnumerable<Product>` 接口。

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

### 清单 4-21

在 `ShoppingCart.cs` 文件中实现一个接口

我现在可以更新扩展方法，使其处理 `IEnumerable<Product>`，如清单 4-22 所示。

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

### 清单 4-22

在 `MyExtensionMethods.cs` 文件中更新一个扩展方法

第一个参数类型已更改为 `IEnumerable<Product>`，这意味着方法体中的 `foreach` 循环直接操作 `Product` 对象。使用接口的更改意味着我可以计算任何 `IEnumerable<Product>` 所枚举的 `Product` 对象的总值，这包括 `ShoppingCart` 的实例，也包括 `Product` 对象的数组，如清单 4-23 所示。

# 扩展方法与Lambda表达式

```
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
$"Array Total: {arrayTotal:C2}" });
}
}
}
```
Listing 4-23. Applying an Extension Method to an Array in the HomeController.cs File

如果你启动项目，你将看到以下结果，这表明无论`Product`对象是如何收集的，我从扩展方法中得到的结果都是相同的：

```
Cart Total: $323.95
Array Total: $323.95
```

## 创建过滤扩展方法

关于扩展方法，我想向你展示的最后一点是，它们可以用于过滤对象集合。一个操作于`IEnumerable<T>`并返回`IEnumerable<T>`的扩展方法，可以使用`yield`关键字将选择标准应用于源数据中的项，以生成一个缩减的结果集。清单 4-24 演示了这样一个方法，我已将其添加到`MyExtensionMethods`类中。

```
using System.Collections.Generic;
namespace LanguageFeatures.Models {
public static class MyExtensionMethods {
public static decimal TotalPrices(this IEnumerable products) {
decimal total = 0;
foreach (Product prod in products) {
total += prod?.Price ?? 0;
}
return total;
}
public static IEnumerable FilterByPrice(
this IEnumerable productEnum, decimal minimumPrice) {
foreach (Product prod in productEnum) {
if ((prod?.Price ?? 0) >= minimumPrice) {
yield return prod;
}
}
}
}
}
```
Listing 4-24. Adding Filtering Extension Method in the MyExtensionMethods.cs File

这个名为`FilterByPrice`的扩展方法接受一个额外的参数，允许我过滤产品，以便返回那些`Price`属性匹配或超过该参数的`Product`对象。清单 4-25 展示了此方法的使用。

```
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
Listing 4-25. Using the Filtering Extension Method in the HomeController.cs File

当我在`Product`对象数组上调用`FilterByPrice`方法时，只有那些价格超过 20 美元的对象才会被`TotalPrices`方法接收并用于计算总额。如果你运行该应用程序，你将在浏览器窗口中看到以下输出：

```
Total: $358.90
```

## 使用 Lambda 表达式

Lambda 表达式是一个引起很多困惑的特性，这不仅仅是因为它们所简化的特性本身也很令人困惑。要理解正在解决的问题，请考虑我在上一节中定义的`FilterByPrice`扩展方法。这个方法的编写方式使其能够按价格过滤`Product`对象，这意味着如果我想按名称过滤，我必须创建第二个方法，如清单 4-26 所示。

```
using System.Collections.Generic;
namespace LanguageFeatures.Models {
public static class MyExtensionMethods {
public static decimal TotalPrices(this IEnumerable products) {
decimal total = 0;
foreach (Product prod in products) {
total += prod?.Price ?? 0;
}
return total;
}
public static IEnumerable FilterByPrice(
this IEnumerable productEnum, decimal minimumPrice) {
foreach (Product prod in productEnum) {
if ((prod?.Price ?? 0) >= minimumPrice) {
yield return prod;
}
}
}
public static IEnumerable FilterByName(
this IEnumerable productEnum, char firstLetter) {
foreach (Product prod in productEnum) {
if (prod?.Name?[0] == firstLetter) {
yield return prod;
}
}
}
}
}
```
Listing 4-26. Adding a Filter Method in the MyExtensionMethods.cs File

清单 4-27 展示了在控制器中应用这两个过滤方法来创建两个不同总额的使用方式。

# 过滤器方法与Lambda表达式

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

清单 4-27. 在 `HomeController.cs` 文件中使用两个过滤器方法

第一个过滤器选择所有价格在 20 美元或以上的产品，第二个过滤器选择名称以字母 `S` 开头的产品。如果运行示例应用程序，你将在浏览器窗口中看到以下输出：

```
Price Total: $358.90
Name Total: $19.50
```

## 定义函数

我可以无限重复这个过程，为我感兴趣的每个属性和每个属性组合创建不同的过滤器方法。一种更优雅的方法是将处理枚举的代码与选择标准分离开来。C# 通过允许将函数作为对象传递，使这变得容易。清单 4-28 展示了一个扩展方法，它过滤 `Product` 对象的枚举，但将决定哪些对象包含在结果中的决策委托给一个单独的函数。

```csharp
using System.Collections.Generic;
using System;
namespace LanguageFeatures.Models {
public static class MyExtensionMethods {
public static decimal TotalPrices(this IEnumerable products) {
decimal total = 0;
foreach (Product prod in products) {
total += prod?.Price ?? 0;
}
return total;
}
public static IEnumerable Filter(
this IEnumerable productEnum,
Func selector) {
foreach (Product prod in productEnum) {
if (selector(prod)) {
yield return prod;
}
}
}
}
}
```

清单 4-28. 在 `MyExtensionMethods.cs` 文件中创建通用过滤器方法

`Filter` 方法的第二个参数是一个函数，它接受一个 `Product` 对象并返回一个 `bool` 值。`Filter` 方法为每个 `Product` 对象调用该函数，如果函数返回 `true`，则将该对象包含在结果中。要使用 `Filter` 方法，我可以指定一个方法或创建一个独立的函数，如清单 4-29 所示。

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
Func nameFilter = delegate (Product prod) {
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

清单 4-29. 在 `HomeController.cs` 文件中使用函数过滤产品对象

两种方法都不理想。定义像 `FilterByPrice` 这样的方法会使类定义变得杂乱。创建一个 `Func<Product, bool>` 对象避免了这个问题，但使用了笨拙的语法，难以阅读和维护。正是这个问题促使了 lambda 表达式的出现，它允许以更优雅和更具表现力的方式定义函数，如清单 4-30 所示。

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

清单 4-30. 在 `HomeController.cs` 文件中使用 Lambda 表达式

lambda 表达式以粗体显示。参数无需指定类型，类型会被自动推断。`=>` 字符读作“goes to”，它将参数与 lambda 表达式的结果连接起来。在我的示例中，一个名为 `p` 的 `Product` 参数指向一个 `bool` 结果，如果第一个表达式中的 `Price` 属性大于或等于 20，或者第二个表达式中的 `Name` 属性以 `S` 开头，则该结果为 `true`。这段代码的工作方式与单独的方法和函数委托相同，但更简洁，并且对大多数人来说更容易阅读。

## Lambda 表达式的其他形式

我不需要在 lambda 表达式中表达委托的逻辑。我也可以轻松地调用一个方法，像这样：

```
prod => EvaluateProduct(prod)
```

如果我需要一个具有多个参数的委托的 lambda 表达式，我必须将参数括在括号中，像这样：

```
(prod, count) => prod.Price > 20 && count > 0
```

最后，如果我在 lambda 表达式中需要包含多个语句的逻辑，我可以使用花括号（`{}`）并以 `return` 语句结束，像这样：

```
(prod, count) => {
// ...多个代码语句...
return result;
}
```

你不必在代码中使用 lambda 表达式，但它们是一种简洁、可读且清晰地表达复杂函数的好方法。我非常喜欢它们，你会在本书中看到它们被大量使用。

## 使用 Lambda 表达式方法和属性

在 C# 6 中，对 lambda 表达式的支持得到了扩展，因此它们可以用于实现方法和属性。在 MVC 开发中，尤其是在编写控制器时，你经常会遇到包含单个语句的方法，这些语句选择要显示的数据和要呈现的视图。在清单 4-31 中，我重写了 `Index` 操作方法，使其遵循这种常见模式。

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

清单 4-31. 在 `HomeController.cs` 文件中创建常见操作模式

该操作方法从静态方法 `Product.GetProducts` 获取一个 `Product` 对象集合，并使用 LINQ 投影 `Name` 属性的值，然后将这些值用作默认视图的视图模型。如果运行应用程序，你将在浏览器窗口中看到以下输出：

```
Kayak
Lifejacket
```

浏览器窗口中还会有一个空的列表项，因为 `GetProducts` 方法在其结果中包含了一个 `null` 引用，但这对于本章的这一部分来说无关紧要。

当一个方法体由单个语句组成时，它可以被重写为 lambda 表达式，如清单 4-32 所示。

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

清单 4-32. 在 `HomeController.cs` 文件中将操作方法表示为 Lambda 表达式

方法的 Lambda 表达式省略了 `return` 关键字，并使用 `=>`（goes to）将方法签名（包括其参数）与其实现关联起来。清单 4-32 中所示的 `Index` 方法的工作方式与清单 4-31 中所示的方法相同，但表达方式更为简洁。

同样的基本方法也可用于定义属性。清单 4-33 展示了向 `Product` 类添加一个使用 Lambda 表达式的属性。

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

清单 4-33. 在 `Product.cs` 文件中将属性表示为 Lambda 表达式

## 使用类型推断和匿名类型

C# 的 `var` 关键字允许你在不显式指定变量类型的情况下定义局部变量，如清单 4-34 所示。这被称为类型推断，或隐式类型。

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

清单 4-34. 在 `HomeController.cs` 文件中使用类型推断

这并不是说 `names` 变量没有类型；而是我要求编译器从代码中推断出类型。编译器检查数组声明，并推断出它是一个字符串数组。运行该示例将产生以下输出：

```
Kayak
Lifejacket
Soccer ball
```

## 使用匿名类型

通过结合对象初始值设定项和类型推断，我可以创建简单的视图模型对象，这些对象对于在控制器和视图之间传输数据非常有用，而无需定义类或结构，如清单 4-35 所示。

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
return View(products.Select(p => p.Name));
}
}
}
```

清单 4-35. 在 `HomeController.cs` 文件中创建匿名类型

`products` 数组中的每个对象都是一个匿名类型对象。这并不意味着它像 JavaScript 变量那样是动态的。它只是意味着类型定义将由编译器自动创建。强类型仍然被强制执行。例如，你只能获取和设置在初始值设定项中定义的属性。如果运行该示例，你将在浏览器窗口中看到以下输出：

```
Kayak
Lifejacket
Soccer ball
Corner flag
```

C# 编译器根据初始值设定项中参数的名称和类型生成类。具有相同属性名称和类型的两个匿名类型对象将被分配给同一个自动生成的类。这意味着 `products` 数组中的所有对象都将具有相同的类型，因为它们定义了相同的属性。

> **提示：** 我必须使用 `var` 关键字来定义匿名类型对象的数组，因为该类型直到代码编译时才会创建，所以我无法知道要使用的类型名称。匿名类型对象数组中的元素必须都定义相同的属性；否则，编译器无法确定数组类型应该是什么。

为了演示这一点，我更改了清单 4-36 中示例的输出，使其显示类型名称而不是 `Name` 属性的值。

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

**清单 4-36.** 在 `HomeController.cs` 文件中显示匿名类型名称

数组中的所有对象都被分配了相同的类型，如果你运行该示例，就可以看到这一点。类型名称对用户不友好，但也不打算直接使用，并且你可能会看到与以下输出中不同的名称：

```
f__AnonymousType0`2
f__AnonymousType0`2
f__AnonymousType0`2
f__AnonymousType0`2
```

## 使用异步方法

C# 近期的一大改进是处理异步方法的方式。异步方法会在后台执行工作，并在完成时通知你，从而允许你的代码在后台工作执行期间处理其他事务。异步方法是消除代码瓶颈的重要工具，并允许应用程序利用多个处理器和处理器核心来并行执行工作。

在 MVC 中，异步方法可以通过允许服务器在请求调度和执行方式上具有更大的灵活性来提高应用程序的整体性能。两个 C# 关键字——`async` 和 `await`——用于异步执行工作。

为了准备本节内容，我需要向示例项目添加一个新的 .NET 程序集，以便能够发出异步 HTTP 请求。清单 4-37 显示了我对 `project.json` 文件的 `dependencies` 部分所做的添加。

```json
...
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0",
"System.Net.Http": "4.1.0"
},
...
```

**清单 4-37.** 在 `project.json` 文件中添加程序集引用

当你保存 `project.json` 文件时，Visual Studio 将下载 `System.Net.Http` 程序集并将其添加到项目中。我将在第 6 章中更详细地描述这个过程。

## 直接使用 Task