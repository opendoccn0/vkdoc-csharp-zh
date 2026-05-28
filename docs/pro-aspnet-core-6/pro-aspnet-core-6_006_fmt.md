# 3. 你的第一个 ASP.NET Core 应用

既然你已经为 ASP.NET Core 开发做好了准备，是时候创建一个简单的应用了。在本章中，你将使用 ASP.NET Core 创建一个数据录入应用。我的目标是演示 ASP.NET Core 的实际运行，因此我会加快节奏，并略过一些关于幕后工作原理的解释。但别担心；我将在后续章节中深入探讨这些主题。

## 场景设定

想象一下，一位朋友决定举办一场跨年晚会，她请我创建一个 Web 应用，让受邀者能够在线回复（RSVP）。她提出了以下四个关键功能：

-   一个显示晚会信息的主页
-   一个可用于回复的表单
-   对回复表单进行验证，并显示一个感谢页面
-   一个显示谁将参加晚会的汇总页面

在本章中，我将创建一个 ASP.NET Core 项目，并用它来构建一个包含这些功能的简单应用；一切就绪后，我会应用一些样式来改善最终应用的外观。

### 创建项目

从 Windows 开始菜单打开 PowerShell 命令提示符，导航到一个方便的位置，然后运行清单 3-1 中的命令来创建一个名为 `PartyInvites` 的项目。

**提示**

你可以从 `https://github.com/apress/pro-asp.net-core-6` 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```
dotnet new globaljson --sdk-version 6.0.100 --output PartyInvites
dotnet new mvc --no-https --output PartyInvites --framework net6.0
dotnet new sln -o PartyInvites
dotnet sln PartyInvites add PartyInvites
```

*清单 3-1：创建新项目*

这些命令与我在第 2 章中用于创建项目的命令相同。这些命令确保你获得正确的项目起点，并使用所需版本的 .NET。

### 准备项目

打开项目（通过使用 Visual Studio 打开 `PartyInvites.sln` 文件，或在 Visual Studio Code 中打开 `PartyInvites` 文件夹），并修改 `Properties` 文件夹中 `launchSettings.json` 文件的内容，如清单 3-2 所示，以设置用于监听 HTTP 请求的端口。

```
{
"iisSettings": {
"windowsAuthentication": false,
"anonymousAuthentication": true,
"iisExpress": {
"applicationUrl": "http://localhost:5000",
"sslPort": 0
}
},
"profiles": {
"PartyInvites": {
"commandName": "Project",
"dotnetRunMessages": true,
"launchBrowser": true,
"applicationUrl": "http://localhost:5000",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
},
"IIS Express": {
"commandName": "IISExpress",
"launchBrowser": true,
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
}
}
}
```

*清单 3-2：在 `Properties` 文件夹的 `launchSettings.json` 文件中设置端口*

将 `Controllers` 文件夹中 `HomeController.cs` 文件的内容替换为清单 3-3 所示的代码。

```
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public IActionResult Index() {
return View();
}
}
}
```

*清单 3-3：替换 `Controllers` 文件夹中 `HomeController.cs` 文件的内容*

这为新的应用提供了一个干净的起点，定义了一个选择默认视图进行渲染的单一操作方法。为了向晚会受邀者提供欢迎信息，请打开 `Views/Home` 文件夹中的 `Index.cshtml` 文件，并将其内容替换为清单 3-4 所示的内容。

```
@{
Layout = null;
}

Party!

We're going to have an exciting party.
(To do: sell it better. Add pictures or something.)
```

*清单 3-4：替换 `Views/Home` 文件夹中 `Index.cshtml` 文件的内容*

在 `PartyInvites` 项目中运行清单 3-5 所示的命令，以编译并执行该项目。

```
dotnet watch
```

*清单 3-5：编译并运行项目*

项目启动后，将打开一个新的浏览器窗口，你将看到晚会的详细信息（好吧，只是详细信息的占位符，但你明白意思），如图 3-1 所示。

![](img/338050_9_En_3_Fig1_HTML.jpg)

*图 3-1：向视图 HTML 添加内容*

保持 `dotnet watch` 命令运行。当你对项目进行更改时，你会看到代码会自动重新编译，并且更改会自动显示在浏览器中。

如果在跟随示例操作时出错，你可能会发现 `dotnet watch` 命令提示无法自动更新浏览器。如果发生这种情况，请选择重新启动应用的选项。

### 添加数据模型

数据模型是任何 ASP.NET Core 应用程序最重要的部分。模型是对现实世界对象、过程和规则的表示，这些对象、过程和规则定义了应用程序的主题，即所谓的*领域*。模型通常被称为*领域模型*，它包含构成应用程序宇宙的 C# 对象（称为*领域对象*）以及操作这些对象的方法。在大多数项目中，ASP.NET Core 应用程序的工作是为用户提供对数据模型的访问，以及允许用户与之交互的功能。

ASP.NET Core 应用程序的惯例是将数据模型类定义在名为 `Models` 的文件夹中，该文件夹由清单 3-1 中使用的模板添加到项目中。

对于 `PartyInvites` 项目，我不需要复杂的模型，因为它是一个非常简单的应用程序。我只需要一个领域类，我将其命名为 `GuestResponse`。这个对象将代表受邀者的 RSVP 回复。

如果你使用的是 Visual Studio，请右键单击 `Models` 文件夹，然后从弹出菜单中选择“添加”➤“类”。将类名设置为 `GuestResponse.cs`，然后单击“添加”按钮。如果你使用的是 Visual Studio Code，请右键单击 `Models` 文件夹，选择“新建文件”，然后输入 `GuestResponse.cs` 作为文件名。使用新文件定义清单 3-6 中所示的类。

```
namespace PartyInvites.Models {
public class GuestResponse {
public string? Name { get; set; }
public string? Email { get; set; }
public string? Phone { get; set; }
public bool? WillAttend { get; set; }
}
}
```

*清单 3-6：`Models` 文件夹中 `GuestResponse.cs` 文件的内容*

请注意，`GuestResponse` 类定义的所有属性都是可为空的。我将在本章后面的“添加验证”部分解释为什么这很重要。

如果你使用的是 Visual Studio Code，你会看到 `dotnet watch` 命令产生的一个警告，提示无法应用热重载。`dotnet watch` 命令无法处理所有类型的更改，当使用 Visual Studio Code 向项目添加一个空的类文件，然后使用它来定义一个类时，自动重建过程会失败。你将在命令行看到以下提示：

```
watch : 是否要重启应用程序 - 是 (y) / 否 (n) / 总是 (a) / 从不 (v)?
```

按 `a` 键以始终重建项目。这个问题也会影响 Visual Studio，但不会影响此清单，因为 Visual Studio 使用模板创建的类文件更适合 `dotnet watch` 命令的工作方式。（你也会在 Visual Studio 中遇到这个问题，但要到本章后面才会遇到。）

### 创建第二个操作和视图

我的应用程序目标之一是包含一个 RSVP 表单，这意味着我需要定义一个能够接收该表单请求的操作方法。单个控制器类可以定义多个操作方法，惯例是将相关的操作分组到同一个控制器中。清单 3-7 向 `Home` 控制器添加了一个新的操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public IActionResult Index() {
return View();
}
public ViewResult RsvpForm() {
return View();
}
}
}
```
清单 3-7
在 Controllers 文件夹的 `HomeController.cs` 文件中添加操作方法

两个操作方法都调用了不带参数的 `View` 方法，这看起来可能有些奇怪，但请记住，如第 2 章所述，Razor 视图引擎在查找视图文件时会使用操作方法的名称。这意味着 `Index` 操作方法的结果告诉 Razor 查找名为 `Index.cshtml` 的视图，而 `RsvpForm` 操作方法的结果告诉 Razor 查找名为 `RsvpForm.cshtml` 的视图。

如果你使用的是 Visual Studio，请右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择“添加”➤“新建项”。选择“Razor 视图 - 空”项，将名称设置为 `RsvpForm.cshtml`，然后单击“添加”按钮创建文件。将其内容替换为清单 3-8 中所示的内容。

如果你使用的是 Visual Studio Code，请右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择“新建文件”。将文件名设置为 `RsvpForm.cshtml`，并添加清单 3-8 中所示的内容。

```html
@{
Layout = null;
}
<h1>RsvpForm</h1>
<p>This is the RsvpForm.cshtml View</p>
```
清单 3-8
`Views/Home` 文件夹中 `RsvpForm.cshtml` 文件的内容

目前，此内容只是静态 HTML。使用浏览器请求 `http://localhost:5000/home/rsvpform`。Razor 视图引擎定位到 `RsvpForm.cshtml` 文件，并使用它来生成响应，如图 3-2 所示。

![img/338050_9_En_3_Fig2_HTML.jpg](img/338050_9_En_3_Fig2_HTML.jpg)
图 3-2
渲染第二个视图

### 链接操作方法

我希望能够从 `Index` 视图创建一个链接，这样客人无需知道指向特定操作方法的 URL 即可看到 `RsvpForm` 视图，如清单 3-9 所示。

```html
@{
Layout = null;
}
<h1>Party!</h1>
<p>We're going to have an exciting party.</p>
<p>(To do: sell it better. Add pictures or something.)</p>
<a asp-action="RsvpForm">RSVP Now</a>
```
清单 3-9
在 `Views/Home` 文件夹的 `Index.cshtml` 文件中添加链接

清单中添加的是一个带有 `asp-action` 属性的 `a` 元素。该属性是一个`标记帮助器`属性的示例，这是 Razor 在渲染视图时将执行的一条指令。`asp-action` 属性是一条指令，用于向 `a` 元素添加一个包含操作方法 URL 的 `href` 属性。我将在第 25 章到第 27 章解释标记帮助器的工作原理，但这个标记帮助器告诉 Razor 插入一个由当前正在渲染视图的同一控制器定义的操作方法的 URL。

使用浏览器请求 `http://localhost:5000`，你将看到帮助器创建的链接，如图 3-3 所示。

![img/338050_9_En_3_Fig3_HTML.jpg](img/338050_9_En_3_Fig3_HTML.jpg)
图 3-3
在操作方法之间建立链接

将鼠标悬停在浏览器中的“RSVP Now”链接上。你会看到该链接指向以下 URL：
```
http://localhost:5000/Home/RsvpForm
```
这里有一个重要的原则在起作用，即你应该使用 ASP.NET Core 提供的功能来生成 URL，而不是将它们硬编码到视图中。当标记帮助器为 `a` 元素创建 `href` 属性时，它会检查应用程序的配置以确定 URL 应该是什么。这使得可以更改应用程序的配置以支持不同的 URL 格式，而无需更新任何视图。

### 构建表单

现在我已经创建了视图，并且可以从 `Index` 视图访问它，接下来我将构建 `RsvpForm.cshtml` 文件的内容，将其转换为用于编辑 `GuestResponse` 对象的 HTML 表单，如代码清单 3-10 所示。

```html
@model PartyInvites.Models.GuestResponse
@{
Layout = null;
}
<h1>RsvpForm</h1>
<form asp-action="RsvpForm" method="post">
<label>您的姓名：</label>
<input asp-for="Name" />
<label>您的邮箱：</label>
<input asp-for="Email" />
<label>您的电话：</label>
<input asp-for="Phone" />
<label>您会参加吗？</label>
<select asp-for="WillAttend">
<option value="">选择一个选项</option>
<option value="true">是的，我会参加</option>
<option value="false">不，我来不了</option>
</select>
<button type="submit">提交 RSVP</button>
</form>
```
代码清单 3-10
在 `Views/Home` 文件夹的 `RsvpForm.cshtml` 文件中创建表单视图

`@model` 表达式指定该视图期望接收一个 `GuestResponse` 对象作为其视图模型。我为 `GuestResponse` 模型类的每个属性定义了一个 `label` 元素和一个 `input` 元素（对于 `WillAttend` 属性，则是一个 `select` 元素）。每个元素都通过 `asp-for` 属性与模型属性关联，这是另一个标签助手属性。这些标签助手属性配置元素，使其与视图模型对象绑定。以下是标签助手生成的 HTML 示例：

```html
<label for="Name">您的姓名：</label>
<input id="Name" name="Name" type="text" value="" />
```
`label` 元素上的 `asp-for` 属性设置了 `for` 属性的值。`input` 元素上的 `asp-for` 属性设置了 `id` 和 `name` 属性。这看起来可能不是特别有用，但随着应用程序功能的定义，您会发现将元素与模型属性关联起来能带来额外的好处。

更直接有用的是应用于 `form` 元素的 `asp-action` 属性，它利用应用程序的 URL 路由配置，将 `action` 属性设置为一个指向特定操作方法的目标 URL，如下所示：
```html
<form action="/Home/RsvpForm" method="post">
```
与应用于 `a` 元素的助手属性一样，这种方法的好处在于，当您更改应用程序使用的 URL 系统时，标签助手生成的内容会自动反映这些更改。

使用浏览器访问 `http://localhost:5000`，然后点击“立即 RSVP”链接查看表单，如图 3-4 所示。

![img/338050_9_En_3_Fig4_HTML.jpg](img/338050_9_En_3_Fig4_HTML.jpg)
图 3-4
向应用程序添加 HTML 表单

### 接收表单数据

我还没有告诉 ASP.NET Core 当表单提交到服务器时我想要做什么。目前，点击“提交 RSVP”按钮只会清除您在表单中输入的任何值。这是因为表单会回发到 `Home` 控制器中的 `RsvpForm` 操作方法，而该方法只是重新渲染视图。为了接收和处理提交的表单数据，我将使用控制器的一个重要特性。我将添加第二个 `RsvpForm` 操作方法，以创建以下内容：

*   一个响应 HTTP `GET` 请求的方法：`GET` 请求是浏览器在有人点击链接时通常发出的请求。当有人首次访问 `/Home/RsvpForm` 时，此版本的操作将负责显示初始的空白表单。
*   一个响应 HTTP `POST` 请求的方法：代码清单 3-10 中定义的 `form` 元素将 `method` 属性设置为 `post`，这会导致表单数据作为 POST 请求发送到服务器。此版本的操作将负责接收提交的数据并决定如何处理它。

在单独的 C# 方法中处理 `GET` 和 `POST` 请求有助于保持控制器代码的整洁，因为这两个方法有不同的职责。两个操作方法都由同一个 URL 调用，但 ASP.NET Core 会根据我处理的是 `GET` 请求还是 `POST` 请求，确保调用正确的方法。代码清单 3-11 显示了对 `HomeController` 类的更改。

```csharp
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
public IActionResult Index() {
return View();
}
[HttpGet]
public ViewResult RsvpForm() {
return View();
}
[HttpPost]
public ViewResult RsvpForm(GuestResponse guestResponse) {
// TODO: 存储来自客人的回复
return View();
}
}
}
```
代码清单 3-11

# 在 Controllers 文件夹的 HomeController.cs 文件中添加方法

我向现有的 `RsvpForm` 操作方法添加了 `HttpGet` 属性，声明此方法应仅用于 `GET` 请求。然后，我添加了一个重载版本的 `RsvpForm` 方法，它接受一个 `GuestResponse` 对象。我向此方法应用了 `HttpPost` 属性，声明它将处理 `POST` 请求。我将在以下部分解释这些添加到代码清单中的内容是如何工作的。我还导入了 `PartyInvites.Models` 命名空间——这只是为了让我可以在不限定类名的情况下引用 `GuestResponse` 模型类型。

## 理解模型绑定

`RsvpForm` 操作方法的第一个重载渲染了与之前相同的视图——`RsvpForm.cshtml` 文件——以生成图 3-4 中所示的表单。第二个重载更有趣，因为它的参数，但考虑到该操作方法将响应 HTTP `POST` 请求而被调用，并且 `GuestResponse` 类型是一个 C# 类，这两者是如何关联的呢？

答案是*模型绑定*，这是 ASP.NET Core 的一个有用特性，通过它，传入的数据会被解析，HTTP 请求中的键值对用于填充领域模型类型的属性。模型绑定是一个强大且可定制的特性，它消除了直接处理 HTTP 请求的繁琐工作，让您可以处理 C# 对象，而不是处理浏览器发送的单个数据值。作为参数传递给操作方法的 `GuestResponse` 对象会自动填充来自表单字段的数据。我将在第 28 章深入探讨模型绑定的细节。

为了演示模型绑定如何工作，我需要做一些准备工作。应用程序的目标之一是呈现一个摘要页面，其中包含谁将参加聚会的详细信息，这意味着我需要跟踪收到的回复。我将通过创建一个对象的内存集合来实现这一点。这在真实应用程序中并不实用，因为当应用程序停止或重启时，回复数据会丢失，但这种方法可以让我将重点放在 ASP.NET Core 上，并创建一个可以轻松重置为初始状态的应用程序。后续章节将演示持久化数据存储。

在 `Models` 文件夹中添加一个名为 `Repository.cs` 的类文件，并使用它来定义代码清单 3-12 中所示的类。

```csharp
namespace PartyInvites.Models {
    public static class Repository {
        private static List<GuestResponse> responses = new();
        public static IEnumerable<GuestResponse> Responses => responses;
        public static void AddResponse(GuestResponse response) {
            Console.WriteLine(response);
            responses.Add(response);
        }
    }
}
```

代码清单 3-12 Models 文件夹中 `Repository.cs` 文件的内容

`Repository` 类及其成员是 `static` 的，这将使我能够轻松地在应用程序的不同位置存储和检索数据。ASP.NET Core 提供了一种更复杂的方法来定义通用功能，称为*依赖注入*，我将在第 14 章中描述，但对于像这样简单的应用程序，静态类是一个很好的入门方式。

如果你使用的是 Visual Studio，保存 `Repository.cs` 文件的内容会触发 `dotnet watch` 命令产生的警告，提示无法应用热重载，这与本章前面为 Visual Studio Code 用户描述的警告相同。你将在命令行看到以下提示：

```
watch : 是否要重启应用 - 是 (y) / 否 (n) / 总是 (a) / 从不 (v)?
```

按 `a` 键以始终重新生成项目。

## 存储响应

现在有了存储数据的地方，我可以更新接收 HTTP POST 请求的操作方法，如清单 3-13 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() {
            return View();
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

清单 3-13 在 Controllers 文件夹的 `HomeController.cs` 文件中更新操作方法

在调用 `RsvpForm` 方法的 POST 版本之前，ASP.NET Core 模型绑定功能会从 HTML 表单中提取值，并将其分配给 `GuestResponse` 对象的属性。结果将作为参数传递给处理 HTTP 请求的方法，我只需处理传递给操作方法的 `GuestResponse` 对象即可处理请求中发送的表单数据——在本例中，将其作为参数传递给 `Repository.AddResponse` 方法，以便存储响应。

## 添加感谢视图

`RsvpForm` 操作方法中对 `View` 方法的调用会创建一个 `ViewResult`，该结果选择名为 `Thanks` 的视图，并将模型绑定器创建的 `GuestResponse` 对象用作视图模型。在 `Views/Home` 文件夹中添加一个名为 `Thanks.cshtml` 的 Razor 视图，其内容如清单 3-14 所示，用于向用户呈现响应。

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
    <h1>谢谢您，@Model?.Name！</h1>
    @if (Model?.WillAttend == true) {
        @:很高兴您能来。饮料已经放在冰箱里了！
    } else {
        @:很遗憾您不能来，但感谢您让我们知道。
    }
    <p>点击<a asp-action="ListResponses">此处</a>查看谁将参加。</p>
</body>
</html>
```

清单 3-14 `Views/Home` 文件夹中 `Thanks.cshtml` 文件的内容

`Thanks.cshtml` 视图生成的 HTML 取决于 `RsvpForm` 操作方法提供的 `GuestResponse` 视图模型所分配的值。要访问领域对象中属性的值，我使用 `@Model.<属性名>` 表达式。例如，要获取 `Name` 属性的值，我使用 `@Model.Name` 表达式。如果 Razor 语法看起来难以理解，不必担心——我将在第 21 章中更详细地解释。

现在我已经创建了 `Thanks` 视图，就有了一个处理表单的基本工作示例。使用浏览器请求 `http://localhost:5000`，点击“立即 RSVP”链接，在表单中添加一些数据，然后点击“提交 RSVP”按钮。您将看到如图 3-5 所示的响应（如果您的名字不是 Joe 或者您表示无法参加，显示会有所不同）。

![](img/338050_9_En_3_Fig5_HTML.jpg)

图 3-5 感谢视图

## 显示响应

在 `Thanks.cshtml` 视图的末尾，我添加了一个 `a` 元素来创建一个链接，用于显示参加派对的人员列表。我使用了 `asp-action` 标签助手属性来创建一个指向名为 `ListResponses` 的操作方法的 URL，如下所示：

```html
...
<a asp-action="ListResponses">此处</a>
...
```

如果将鼠标悬停在浏览器显示的链接上，您会看到它指向 `/Home/ListResponses` URL。这个 URL 与 `Home` 控制器中的任何操作方法都不对应，如果您点击该链接，将会看到 404 Not Found 错误响应。

为了添加一个能处理该 URL 的端点，我需要向 `Home` 控制器添加另一个操作方法，如清单 3-15 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;

namespace PartyInvites.Controllers {
```

# 在 Controllers 文件夹的 HomeController.cs 文件中添加操作方法

```csharp
public class HomeController : Controller {

    public IActionResult Index() {

        return View();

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

    public ViewResult ListResponses() {

        return View(Repository.Responses.Where(r => r.WillAttend == true));

    }

}
```

新的操作方法名为 `ListResponses`，它调用 `View` 方法，并使用 `Repository.Responses` 属性作为参数。这将使 Razor 渲染默认视图，使用操作方法名称作为视图文件名，并将存储库中的数据用作视图模型。视图模型数据使用 LINQ 进行过滤，以便只向视图提供肯定回复。

在 `Views/Home` 文件夹中添加一个名为 `ListResponses.cshtml` 的 Razor 视图，其内容如清单 3-16 所示。

## 在 Views/Home 文件夹的 ListResponses.cshtml 文件中显示接受回复

```html
@model IEnumerable<PartyInvites.Models.GuestResponse>

@{

    Layout = null;

}

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>回复</title>

</head>

<body>

    <h2>以下是参加派对的人员名单</h2>

    <table>

        <thead>

            <tr><th>姓名</th><th>电子邮件</th><th>电话</th></tr>

        </thead>

        <tbody>

            @foreach (PartyInvites.Models.GuestResponse r in Model!) {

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

Razor 视图文件具有 `.cshtml` 文件扩展名，表示 C# 代码和 HTML 元素的混合。您可以在清单 3-16 中看到这一点，我使用了 `@foreach` 表达式来处理操作方法通过 `View` 方法传递给视图的每个 `GuestResponse` 对象。与普通的 C# `foreach` 循环不同，Razor `@foreach` 表达式的主体包含 HTML 元素，这些元素会被添加到将发送回浏览器的响应中。在此视图中，每个 `GuestResponse` 对象都会生成一个 `tr` 元素，其中包含填充了对象属性值的 `td` 元素。

使用浏览器请求 `http://localhost:5000`，点击“立即 RSVP”链接，并填写表单。提交表单，然后点击链接，查看自应用程序首次启动以来输入的数据摘要，如图 3-6 所示。该视图呈现数据的方式并不美观，但目前已经足够，我将在本章后面处理应用程序的样式问题。

![显示派对参加者列表](img/338050_9_En_3_Fig6_HTML.jpg)

## 添加验证

现在我可以向应用程序添加数据验证了。如果没有验证，用户可能会输入无意义的数据，甚至提交空表单。在 ASP.NET Core 应用程序中，验证规则通过将特性应用于模型类来定义，这意味着相同的验证规则可以应用于使用该类的任何表单。ASP.NET Core 依赖于 `System.ComponentModel.DataAnnotations` 命名空间中的特性，我在清单 3-17 中将这些特性应用于 `GuestResponse` 类。

### 在 Models 文件夹的 GuestResponse.cs 文件中应用验证

```csharp
using System.ComponentModel.DataAnnotations;

namespace PartyInvites.Models {

    public class GuestResponse {

        [Required(ErrorMessage = "请输入您的姓名")]

        public string? Name { get; set; }

        [Required(ErrorMessage = "请输入您的电子邮件地址")]

        [EmailAddress]

        public string? Email { get; set; }

        [Required(ErrorMessage = "请输入您的电话号码")]

        public string? Phone { get; set; }

        [Required(ErrorMessage = "请指定您是否参加")]

        public bool? WillAttend { get; set; }

    }

}
```

ASP.NET Core 会检测这些特性，并在模型绑定过程中使用它们来验证数据。如前所述，我使用了可为 null 的类型来定义 `GuestResponse` 属性。这对于表示可能未赋值的属性很有用，但它对 `WillAttend` 属性有特殊价值，因为它允许 `Required` 验证特性正常工作。如果我使用了常规的非可为 null 的 `bool`，那么通过模型绑定接收到的值只能是 `true` 或 `false`，并且我无法判断用户是否选择了某个值。可为 null 的 `bool` 有三个可能的值：`true`、`false` 和 `null`。如果用户未选择任何值，`WillAttend` 属性的值将为 `null`，这会导致 `Required` 特性报告验证错误。这是一个很好的例子，展示了 ASP.NET Core 如何优雅地将 C# 特性与 HTML 和 HTTP 融合在一起。

我通过接收表单数据的操作方法中的 `ModelState.IsValid` 属性来检查是否存在验证问题，如清单 3-18 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using PartyInvites.Models;

namespace PartyInvites.Controllers {

    public class HomeController : Controller {

        public IActionResult Index() {

            return View();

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

### 清单 3-18 在 `Controllers` 文件夹的 `HomeController.cs` 文件中检查验证错误

`Controller` 基类提供了一个名为 `ModelState` 的属性，该属性提供模型绑定过程结果的详细信息。如果 `ModelState.IsValid` 属性返回 `true`，则表明模型绑定器已能够满足我通过 `GuestResponse` 类上的特性指定的验证约束。发生这种情况时，我会像之前一样渲染 `Thanks` 视图。如果 `ModelState.IsValid` 属性返回 `false`，则表明存在验证错误。`ModelState` 属性返回的对象提供了遇到的每个问题的详细信息，但我无需深入了解这些细节，因为我可以依赖一个有用的功能，该功能通过调用不带任何参数的 `View` 方法来自动化要求用户解决任何问题的过程。

在渲染视图时，Razor 可以访问与请求相关的任何验证错误的详细信息，并且标记帮助器可以访问这些详细信息以向用户显示验证错误。清单 3-19 显示了向 `RsvpForm` 视图添加验证标记帮助器属性的情况。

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
            <label asp-for="Email">您的电子邮件：</label>
            <input asp-for="Email" />
        </p>
        <p>
            <label asp-for="Phone">您的电话：</label>
            <input asp-for="Phone" />
        </p>
        <p>
            <label asp-for="WillAttend">您会参加吗？</label>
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

### 清单 3-19 在 `Views/Home` 文件夹的 `RsvpForm.cshtml` 文件中添加验证摘要

`asp-validation-summary` 特性应用于 `div` 元素，当视图被渲染时，它会显示一个验证错误列表。`asp-validation-summary` 特性的值来自一个名为 `ValidationSummary` 的枚举，该枚举指定摘要将包含哪些类型的验证错误。我指定了 `All`，这对于大多数应用程序来说是一个很好的起点，我将在第 29 章中描述其他值并解释它们的工作原理。

要查看验证摘要的工作方式，请运行应用程序，填写 `Name` 字段，然后在不输入任何其他数据的情况下提交表单。您将看到验证错误摘要，如图 3-7 所示。

![图 3-7](img/338050_9_En_3_Fig7_HTML.jpg)

*图 3-7 显示验证错误*

`RsvpForm` 操作方法将不会渲染 `Thanks` 视图，直到应用于 `GuestResponse` 类的所有验证约束都得到满足。请注意，在 `Name` 字段中输入的数据被保留下来，并在 Razor 渲染带有验证摘要的视图时再次显示。这是模型绑定的另一个好处，它简化了表单数据的处理。

### 高亮显示无效字段

将模型属性与元素关联的标记帮助器属性有一个方便的功能，可以与模型绑定结合使用。当模型类属性验证失败时，帮助器属性将生成略有不同的 HTML。以下是当没有验证错误时为 `Phone` 字段生成的 `input` 元素：

```html
<input type="text" id="Phone" name="Phone" value="">
```

作为对比，以下是用户在未向文本字段输入数据的情况下提交表单后相同的 HTML 元素（这是一个验证错误，因为我将 `Required` 特性应用于 `GuestResponse` 类的 `Phone` 属性）：

```html
<input type="text" id="Phone" name="Phone" value="" class="input-validation-error">
```

我已突出显示了差异：`asp-for` 标记帮助器属性将 `input` 元素添加到了一个名为 `input-validation-error` 的类中。我可以通过创建一个包含此类以及其他不同 HTML 帮助器属性使用的类的 CSS 样式的样式表来利用此功能。ASP.NET Core 项目中的约定是将静态内容放入 `wwwroot` 文件夹，并按内容类型组织，以便 CSS 样式表放入 `wwwroot/css` 文件夹，JavaScript 文件放入 `wwwroot/js` 文件夹，依此类推。

**提示：** 清单 3-1 中使用的项目模板在 `wwwroot/css` 文件夹中创建了一个 `site.css` 文件。您可以忽略此文件，我在本章中不会使用它。

如果您使用的是 Visual Studio，请右键单击 `wwwroot/css` 文件夹，然后从弹出菜单中选择“添加”>“新建项”。找到“样式表”项模板，如图 3-8 所示；将文件名设置为 `styles.css`；然后单击“添加”按钮。

![图 3-8](img/338050_9_En_3_Fig8_HTML.jpg)

*图 3-8 创建 CSS 样式表*

如果您使用的是 Visual Studio Code，请右键单击 `wwwroot/css` 文件夹，从弹出菜单中选择“新建文件”，并使用 `styles.css` 作为文件名。无论您使用哪个编辑器，请将文件内容替换为清单 3-20 中所示的样式。

```css
.field-validation-error    {color: #f00;}
.field-validation-valid    { display: none;}
.input-validation-error    { border: 1px solid #f00; background-color: #fee; }
.validation-summary-errors { font-weight: bold; color: #f00;}
.validation-summary-valid  { display: none;}
```

### 清单 3-20 `wwwroot/css` 文件夹中 `styles.css` 文件的内容

为了应用此样式表，我在 `RsvpForm` 视图的 `head` 部分添加了一个 `link` 元素，如清单 3-21 所示。

```html
...
<head>
    <meta name="viewport" content="width=device-width" />
    <title>RsvpForm</title>
    <link rel="stylesheet" href="/css/styles.css" />
</head>
...
```

## 清单 3-21 在 `Views/Home` 文件夹的 `RsvpForm.cshtml` 文件中应用样式表

`link`元素使用`href`属性来指定样式表的位置。请注意，`wwwroot`文件夹已从 URL 中省略。ASP.NET 的默认配置包含对静态内容（如图像、CSS 样式表和 JavaScript 文件）的支持，并自动将请求映射到`wwwroot`文件夹。应用样式表后，当提交导致验证错误的数据时，将显示更明显的验证错误，如图 3-9 所示。

![Figure 3-9](img/338050_9_En_3_Fig9_HTML.jpg)

**图 3-9** 自动高亮显示的验证错误

## 样式化内容

应用程序的所有功能目标均已实现，但整体外观较差。当你使用`mvc`模板创建项目时（正如我在本章示例中所做的那样），会安装一些常见的客户端开发包。虽然我不喜欢使用模板项目，但我确实喜欢微软选择的客户端库。其中之一是`Bootstrap`，这是一个优秀的 CSS 框架，最初由 Twitter 开发，现已成为一个重要的开源项目和 Web 应用程序开发的中流砥柱。

### 样式化欢迎视图

基本的 Bootstrap 功能通过将类应用于元素来实现，这些类对应于添加到`wwwroot/lib/bootstrap`文件夹中的文件所定义的 CSS 选择器。你可以从[`http://getbootstrap.com`](http://getbootstrap.com)获取 Bootstrap 定义的类的完整详细信息，但你可以看到我如何在清单 3-22 中对`Index.cshtml`视图文件应用一些基本样式。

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
        <h3>And YOU are invited!</h3>
        <a class="btn btn-primary" asp-action="RsvpForm">RSVP Now</a>
    </div>
</body>
</html>
```

**清单 3-22** 在`Views/Home`文件夹的`Index.cshtml`文件中添加 Bootstrap

我添加了一个`link`元素，其`href`属性从`wwwroot/lib/bootstrap/dist/css`文件夹加载`bootstrap.css`文件。惯例是第三方 CSS 和 JavaScript 包安装到`wwwroot/lib`文件夹中，我将在第 4 章中描述用于管理这些包的工具。导入 Bootstrap 样式表后，我需要样式化我的元素。这是一个简单的示例，因此我只需要使用少量 Bootstrap CSS 类：`text-center`、`btn`和`btn-primary`。

`text-center`类使元素及其子元素的内容居中。`btn`类将`button`、`input`或`a`元素样式化为漂亮的按钮，而`btn-primary`类则指定了我希望按钮呈现的颜色范围中的一种。你可以通过运行应用程序来查看效果，如图 3-10 所示。

![Figure 3-10](img/338050_9_En_3_Fig10_HTML.jpg)

**图 3-10** 样式化视图

你显然会看出我不是一个网页设计师。事实上，小时候，我因为完全没有艺术天赋而被免除了美术课。这带来了一个令人愉快的结果：为数学课腾出了更多时间，但也意味着我的艺术技能从未超过普通 10 岁孩子的水平。对于一个真正的项目，我会寻求专业人士来帮助设计和样式化内容，但对于这个示例，我将独自完成，这意味着要尽可能克制和一致地应用 Bootstrap。

### 样式化表单视图

Bootstrap 定义了可用于样式化表单的类。我不打算深入细节，但你可以看到我如何在清单 3-23 中应用这些类。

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
                <button class="btn btn-primary" type="submit">Submit RSVP</button>
            </form>
        </div>
    </div>
</body>
</html>
```

**清单 3-23** 在`Views/Home`文件夹的`RsvpForm.cshtml`文件中添加 Bootstrap

此示例中的 Bootstrap 类创建了一个标题，只是为了给布局提供结构。为了样式化表单，我使用了`form-group`类，该类用于样式化包含`label`和关联的`input`或`select`元素的容器，而`input`或`select`元素则被分配了`form-control`类。你可以在图 3-11 中看到样式的效果。

![Figure 3-11](img/338050_9_En_3_Fig11_HTML.jpg)

**图 3-11** 样式化`RsvpForm`视图

### 样式化感谢视图

下一个要样式化的视图文件是`Thanks.cshtml`，你可以在清单 3-24 中看到我是如何做到的，使用的 CSS 类与我用于其他视图的类相似。为了使应用程序更易于管理，一个良好的原则是尽可能避免重复代码和标记。ASP.NET Core 提供了几个有助于减少重复的功能，我将在后续章节中描述这些功能。这些功能包括 Razor 布局（第 22 章）、分部视图（第 22 章）和视图组件（第 24 章）。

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

    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css" />

</head>

<body>

    <div class="text-center">

        <h2>Thank you, @Model?.Name!</h2>

        @if (Model?.WillAttend == true) {

            @:It's great that you're coming. The drinks are already in the fridge!

        } else {

            @:Sorry to hear that you can't make it, but thanks for letting us know.

        }

        <a class="btn btn-primary" asp-action="ListResponses">Click here to see who is coming.</a>

    </div>

</body>

</html>
```

**清单 3-24** 在`Views/Home`文件夹的`Thanks.cshtml`文件中应用 Bootstrap

图 3-12 显示了样式的效果。

![Figure 3-12](img/338050_9_En_3_Fig12_HTML.jpg)

**图 3-12** 样式化`Thanks`视图

### 样式化列表视图

最后一个要样式化的视图是`ListResponses`，它显示与会者列表。样式化内容遵循与其他视图相同的方法，如清单 3-25 所示。

```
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

    <div class="panel panel-success">

        <div class="panel-heading text-center"><h4>Here is the list of people attending the party</h4></div>

        <div class="panel-body">

            <table class="table table-sm table-striped table-bordered">

                <thead><tr><th>Name</th><th>Email</th><th>Phone</th></tr></thead>

                <tbody>

                    @foreach (PartyInvites.Models.GuestResponse r in Model!) {

                        <tr><td>@r.Name</td><td>@r.Email</td><td>@r.Phone</td></tr>

                    }

                </tbody>

            </table>

        </div>

    </div>

</body>

</html>
```

清单 3-25 在`Views/Home`文件夹的`ListResponses.cshtml`文件中添加 Bootstrap

图 3-13 显示了与会者表格的呈现方式。将这些样式添加到视图中，完成了示例应用程序，该应用程序现在满足了所有开发目标，并且外观得到了改进。

![Figure 3-13](img/338050_9_En_3_Fig13_HTML.jpg)

图 3-13 样式化`ListResponses`视图

## 总结

在本章中，我创建了一个新的 ASP.NET Core 项目，并使用它构建了一个简单的数据输入应用程序，让你初步了解了重要的 ASP.NET 功能，例如标签助手、模型绑定和数据验证。在下一章中，我将介绍用于 ASP.NET Core 开发的开发工具。

# 4. 使用开发工具

在本章中，我将介绍微软为 ASP.NET Core 开发提供的工具，这些工具将在本书中全程使用。与本书的早期版本不同，我依赖于.NET SDK 提供的命令行工具以及微软发布的其他工具包。我这样做部分是为了确保你能从示例中获得预期结果，但也因为命令行工具提供了访问 ASP.NET Core 开发所需所有功能的途径，无论你选择了哪个编辑器/IDE。Visual Studio——以及在较小程度上的 Visual Studio Code——通过用户界面提供了对某些工具的访问，我将在本章中描述这些，但 Visual Studio 和 Visual Studio Code 并不支持 ASP.NET Core 开发所需的全部功能，因此有时使用命令行是不可避免的。

随着 ASP.NET Core 的发展，我逐渐转向仅使用命令行工具，除非需要使用调试器（不过，正如我在本章后面所解释的，这种情况很少见）。你的偏好可能有所不同，尤其是如果你习惯于完全在 IDE 中工作，但我建议你尝试一下命令行工具。它们简单、简洁且可预测，而 Visual Studio 和 Visual Studio Code 提供的等效功能则未必如此。表 4-1 总结了本章内容。

**表 4-1 本章小结**

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 创建项目 | 使用 `dotnet new` 命令 | 1–3 |
| 构建和运行项目 | 使用 `dotnet build` 和 `dotnet run` 命令 | 4–10 |
| 向项目添加包 | 使用 `dotnet add package` 命令 | 11–12 |
| 安装工具命令 | 使用 `dotnet tool` 命令 | 14, 15 |
| 管理客户端包 | 使用 `libman` 命令或 Visual Studio 客户端包管理器 | 16–19 |

## 创建 ASP.NET Core 项目

.NET SDK 包含一组用于创建、管理、构建和运行项目的命令行工具。Visual Studio 为其中一些任务提供了集成支持，但如果你使用的是 Visual Studio Code，那么命令行是唯一的选择。我在本书中全程使用命令行工具，因为它们简单且简洁。Visual Studio 的集成支持很笨拙，并且容易在无意中创建配置错误的项目，这一点从困惑的读者（本书早期版本的读者）发来的大量邮件中可以得到证明。

> **提示**
> 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

## 使用命令行创建项目

`dotnet` 命令提供了对 .NET 命令行功能的访问。`dotnet new` 命令用于创建新的项目、配置文件或解决方案文件。要查看可用于创建新项目的模板列表，请打开 PowerShell 命令提示符并运行清单 4-1 中所示的命令。

```
dotnet new --list
```

清单 4-1 列出 .NET 模板

每个模板都有一个便于使用的短名称。可用的模板很多，但表 4-2 描述了对于创建 ASP.NET Core 项目最有用的那些模板。

**表 4-2 有用的 ASP.NET Core 项目模板**

| 名称 | 描述 |
| --- | --- |
| `web` | 此模板创建一个项目，其中包含 ASP.NET Core 开发所需的最小代码和内容。这是我在本书大多数章节中使用的模板。 |
| `mvc` | 此模板创建一个配置为使用 MVC 框架的 ASP.NET Core 项目。 |
| `webapp` | 此模板创建一个配置为使用 Razor Pages 的 ASP.NET Core 项目。 |
| `blazorserver` | 此模板创建一个配置为使用 Blazor Server 的 ASP.NET Core 项目。 |
| `angular` | 此模板创建一个包含使用 Angular JavaScript 框架的客户端功能的 ASP.NET Core 项目。 |
| `react` | 此模板创建一个包含使用 React JavaScript 框架的客户端功能的 ASP.NET Core 项目。 |
| `reactredux` | 此模板创建一个包含使用 React JavaScript 框架和流行的 Redux 库的客户端功能的 ASP.NET Core 项目。 |

还有一些模板可以创建配置项目所需的常用文件，如表 4-3 所述。

> **理解项目模板的局限性**
> 表 4-2 中描述的项目模板旨在通过处理基本配置设置和添加占位符内容来帮助快速启动开发。这些模板可以让你感受到快速的进展，但它们包含了对项目应如何配置和开发的假设。如果你不了解这些假设的影响，你将无法为项目的特定需求获得所需的结果。
> `web` 模板创建的项目具有 ASP.NET Core 开发所需的最小配置。这是我在本书大多数示例中使用的项目模板，这样我就可以解释每个功能是如何配置的，以及这些功能如何一起使用。
> 一旦你理解了 ASP.NET Core 的工作原理，其他项目模板就会变得有用，因为你会知道如何根据你的需求调整它们。但是，在学习过程中，我建议坚持使用 `web` 模板，尽管获得结果可能需要付出更多的努力。

要创建一个项目，请打开一个新的 PowerShell 命令提示符并运行清单 4-2 中所示的命令。

```
dotnet new globaljson --sdk-version 6.0.100 --output MySolution/MyProject

dotnet new web --no-https --output MySolution/MyProject --framework net6.0

dotnet new sln -o MySolution

dotnet sln MySolution add MySolution/MyProject
```

# 创建和配置项目

**清单 4-2** 创建一个新项目

**表 4-3** 配置项模板

| 名称 | 描述 |
| --- | --- |
| `globaljson` | 此模板向项目添加一个 `global.json` 文件，指定将使用的 .NET 版本。 |
| `sln` | 此模板创建一个解决方案文件，用于对多个项目进行分组，通常由 Visual Studio 使用。解决方案文件通过 `dotnet sln add` 命令填充，如清单 4-2 所示。 |
| `gitignore` | 此模板创建一个 `.gitignore` 文件，用于从 Git 源代码管理中排除不需要的项目。 |

第一个命令创建一个 `MySolution/MyProject` 文件夹，其中包含一个 `global.json` 文件，该文件指定项目将使用 .NET 版本 6。顶层文件夹名为 `MySolution`，用于对多个项目进行分组。嵌套的 `MyProject` 文件夹将包含单个项目。

我使用 `globaljson` 模板来帮助确保你在遵循本书示例时获得预期的结果。微软在确保 .NET 版本的向后兼容性方面做得很好，但破坏性变更确实会发生，因此向项目添加一个 `global.json` 文件是一个好主意，这样开发团队中的每个人都能使用相同的版本。

第二个命令使用 `web` 模板创建项目，我在本书的大多数示例中都使用这个模板。如表 4-3 所述，此模板创建的项目包含 ASP.NET Core 开发所需的最小内容。每个模板都有自己的一组参数来影响所创建的项目。`--no-https` 参数创建一个不支持 HTTPS 的项目（我将在第 16 章解释如何使用 HTTPS）。`--framework` 参数选择将用于项目的 .NET 运行时。

其他命令创建一个引用新项目的解决方案文件。解决方案文件是一种同时打开多个相关文件的便捷方式。`MySolution.sln` 文件创建在 `MySolution` 文件夹中，在 Visual Studio 中打开此文件将加载使用 `web` 模板创建的项目。这不是必需的，但它可以阻止 Visual Studio 在你退出代码编辑器时提示你创建该文件。

## 打开项目

要打开项目，请启动 Visual Studio，选择 `打开项目或解决方案`，然后打开 `MySolution` 文件夹中的 `MySolution.sln` 文件。Visual Studio 将打开该解决方案文件，发现对清单 4-2 中最后一条命令所添加项目的引用，并同时打开该项目。

Visual Studio Code 的操作方式有所不同。启动 Visual Studio Code，选择 `文件 ➤ 打开文件夹`，然后导航到 `MySolution` 文件夹。点击 `选择文件夹`，Visual Studio Code 便会打开该项目。

尽管 Visual Studio Code 和 Visual Studio 处理的是同一个项目，但两者显示内容的方式不同。Visual Studio Code 会按字母顺序显示一个简单的文件列表，如图 4-1 左侧所示。Visual Studio 则会隐藏某些文件，并将其他文件嵌套在相关文件项下，如图 4-1 右侧所示。

![img/338050_9_En_4_Fig1_HTML.jpg](img/338050_9_En_4_Fig1_HTML.jpg)

**图 4-1** 在 Visual Studio Code 和 Visual Studio 中打开项目

Visual Studio 解决方案资源管理器顶部有一些按钮，可以禁用文件嵌套并显示项目中的隐藏项。当你首次在 Visual Studio Code 中打开项目时，可能会提示你添加用于构建和调试项目的资产。请点击 `是` 按钮。

# 向项目添加代码和内容

如果你使用的是 Visual Studio Code，则可以通过右键单击应包含该文件的文件夹，然后从弹出菜单中选择 `新建文件` 来向项目添加项（如果要添加文件夹，则选择 `新建文件夹`）。

> **注意**
> 你需要负责确保文件扩展名与要添加的项类型匹配；例如，HTML 文件必须以 `.html` 扩展名添加。在本书中，我会为添加到项目的每个项提供完整的文件名和所在文件夹的名称，这样你就能始终确切地知道需要添加哪些文件。

右键单击文件列表中的 `My Project` 项，然后从弹出菜单中选择 `新建文件夹`。将名称设置为 `wwwroot`，这是 ASP.NET Core 项目中存储静态内容的位置。按 Enter 键，一个名为 `wwwroot` 的文件夹将被添加到项目中。右键单击新的 `wwwroot` 文件夹，选择 `新建文件`，并将名称设置为 `demo.html`。按 Enter 键创建 HTML 文件，并添加清单 4-3 中所示的内容。

```
来自 MyProject 的 HTML 文件
```

**清单 4-3** `wwwroot` 文件夹中 `demo.html` 文件的内容

Visual Studio 提供了一种更全面的方法，这种方法可能很有帮助，但仅在有选择地使用时才如此。要创建文件夹，请右键单击解决方案资源管理器中的 `MyProject` 项，然后从弹出菜单中选择 `添加 ➤ 新建文件夹`。将新项的名称设置为 `wwwroot` 并按 Enter 键；Visual Studio 将创建该文件夹。

右键单击解决方案资源管理器中的新 `wwwroot` 项，然后从弹出菜单中选择 `添加 ➤ 新建项`。Visual Studio 将为你提供大量用于向项目添加项的模板。可以使用窗口右上角的文本字段搜索这些模板，或使用窗口左侧的类别进行筛选。HTML 文件的项模板名为 `HTML 页面`，如图 4-2 所示。

![img/338050_9_En_4_Fig2_HTML.jpg](img/338050_9_En_4_Fig2_HTML.jpg)

**图 4-2** 向示例项目添加项

在 `名称` 字段中输入 `demo.html`，点击 `添加` 按钮创建新文件，并将内容替换为清单 4-3 中所示的元素。（如果省略文件扩展名，Visual Studio 将根据你选择的项模板为你添加。如果你在创建文件时仅在 `名称` 字段中输入了 `demo`，Visual Studio 会创建一个带有 `.html` 扩展名的文件，因为你选择了 `HTML 页面` 项模板。）

# 了解项脚手架

Visual Studio 提供的项模板可能很有用，尤其是对于 C# 类，它会自动设置命名空间和类名。但 Visual Studio 也提供了*脚手架项*，我建议不要使用它们。`添加 ➤ 新建脚手架项` 会引导你选择一些项，通过一个过程来添加更复杂的项。Visual Studio 还会根据你添加项所在的文件夹名称，提供单独的脚手架项。例如，如果你右键单击一个名为 `Views` 的文件夹，Visual Studio 会贴心地向菜单顶部添加脚手架项，如图 4-3 所示。

![img/338050_9_En_4_Fig3_HTML.jpg](img/338050_9_En_4_Fig3_HTML.jpg)

**图 4-3** 添加菜单中的脚手架项

`视图` 和 `控制器` 项是脚手架项，选择它们会为你提供一些选项，这些选项决定了你创建的项的内容。与项目模板一样，我建议不要使用脚手架项，至少在你理解它们创建的内容之前不要使用。在本书中，我仅对示例使用 `添加 ➤ 新建项` 菜单，并立即更改占位符内容。

# 构建和运行项目

构建和运行项目最简单的方法是使用命令行工具。准备就绪后，将清单 4-4 中所示的语句添加到 `MyProject` 文件夹中的 `Program.cs` 类文件中。

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.UseStaticFiles();

app.Run();
```

**清单 4-4** 在 `MyProject` 文件夹的 `Program.cs` 文件中添加一条语句

此语句添加了对使用 `wwwroot` 文件夹中的静态内容（例如上一节中创建的 HTML 文件）响应 HTTP 请求的支持。（我将在第 15 章更详细地解释此功能。）

接下来，设置 ASP.NET Core 将用于接收 HTTP 请求的 HTTP 端口，如清单 4-5 所示。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "MyProject": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
```

```json
"applicationUrl": "http://localhost:5000",

"environmentVariables": {

"ASPNETCORE_ENVIRONMENT": "Development"

}

},

"IIS Express": {

"commandName": "IISExpress",

"launchBrowser": true,

"environmentVariables": {

"ASPNETCORE_ENVIRONMENT": "Development"

}

}

}

}

}
```

**清单 4-5** 在 `Properties` 文件夹的 `launchSettings.json` 文件中设置 HTTP 端口

要构建示例项目，请在 `MyProject` 或 `MySolution` 文件夹中运行清单 4-6 中所示的命令。

```
dotnet build
```

**清单 4-6** 构建项目

你可以通过在 `MyProject` 文件夹中运行清单 4-7 中所示的命令，一步完成构建和运行项目。

```
dotnet run
```

**清单 4-7** 构建并运行项目

编译器将构建项目，然后启动集成的 ASP.NET Core HTTP 服务器，以监听端口 5000 上的 HTTP 请求。你可以通过打开一个新的浏览器窗口并请求 `http://localhost:5000/demo.html` 来查看本章前面添加到项目中的静态 HTML 文件的内容，这将产生如图 4-4 所示的响应。

![](img/338050_9_En_4_Fig4_HTML.jpg)

**图 4-4** 运行示例应用程序

# 使用热重载功能

.NET 集成了热重载功能，可在运行时即时编译并将更新应用到应用程序。对于 ASP.NET Core 应用程序，这意味着对项目的更改会自动反映在浏览器中，无需手动停止 ASP.NET Core 应用程序并使用 `dotnet run` 命令。如果上一节中的应用程序仍在运行，请使用 `Control+C` 停止 ASP.NET Core，然后在 `MyProject` 文件夹中运行清单 4-8 所示的命令。

```
dotnet watch
```

**清单 4-8** 使用热重载启动应用程序

`dotnet watch` 命令会打开一个新的浏览器窗口，这样做是为了确保浏览器加载一小段 JavaScript，该脚本会与用于处理重载的服务器建立 HTTP 连接。（可以通过将清单 4-5 中所示的 `launchBrowser` 属性设置为 `false` 来禁止显示新浏览器窗口，但首次启动或重启 ASP.NET Core 时，您必须手动执行重载。）

`dotnet watch` 命令会监视项目中的更改。检测到更改时，项目会自动重新编译，并且浏览器会重新加载。要查看此过程的实际效果，请对 `wwwroot` 文件夹中的 `demo.html` 文件进行清单 4-9 所示的更改。

```
New Message
```

**清单 4-9** 更改 `wwwroot` 文件夹中 `demo.html` 文件的消息

当您保存对 HTML 文件的更改时，`dotnet watch` 工具将检测到更改并自动更新浏览器，如图 4-5 所示。

![](img/338050_9_En_4_Fig5_HTML.jpg)

**图 4-5** 热重载功能

`dotnet watch` 命令是一项巧妙的工程壮举，它对 ASP.NET Core 应用程序有很好的支持，可以轻松应用更改。但并非所有更改都能通过热重载处理。

如果您使用的是 Visual Studio，请在解决方案资源管理器中右键单击 `MyProject` 项，从弹出菜单中选择“添加”➤“类”，并将新类文件的名称设置为 `MyClass.cs`。当 Visual Studio 打开文件进行编辑时，请按清单 4-10 所示更改命名空间。

```
namespace MyProject.MyNamespace {

public class MyClass {

}

}
```

**清单 4-10** 更改 `MyProject` 文件夹中 `MyClass.cs` 文件的命名空间

如果您使用的是 Visual Studio，请将名为 `MyClass.cs` 的文件添加到 `MyProject` 文件夹，其内容如清单 4-10 所示。

无论您使用哪个编辑器，保存类文件时都会看到类似于以下的输出：

```
watch : File changed: C:\MySolution\MyProject\MyClass.cs.
watch : Unable to apply hot reload because of a rude edit.
watch : Do you want to restart your app - Yes (y) / No (n) / Always (a) / Never (v)?
```

有些更改是 `dotnet watch` 命令无法通过热重载处理的。按下 `a` 键会告诉 `dotnet watch` 命令在检测到此类更改时重启应用程序。热重载功能在实际项目开发中非常有用，尤其是在对应用程序生成的 HTML 进行迭代调整时。但我在本书的大部分章节中并未使用它，因为示例需要许多无法通过热重载处理的更改，这可能会阻止更改生效。

## 使用 Visual Studio Code 生成和运行项目

如果您不想使用命令行，Visual Studio Code 可以为您生成和执行项目。选择“终端”➤“运行生成任务”，选择“生成”，Visual Studio Code 将编译项目。要一步完成生成和运行项目，请选择“调试”➤“无调试启动”。Visual Studio Code 将编译并运行项目，然后打开一个新的浏览器窗口，该窗口将向 ASP.NET Core 服务器发送 HTTP 请求并生成占位符响应。请求 `http://localhost:5000/demo.html`，您将收到如图 4-5 所示的响应。

## 使用 Visual Studio 生成和运行项目

Visual Studio 也能够生成和执行项目。要生成项目，请从“生成”菜单中选择“生成解决方案”或“生成 MyProject”。要生成并运行项目，请选择“调试”➤“无调试启动”。项目编译完成后，Visual Studio 将打开一个新的浏览器窗口。请求 `http://localhost:5000/demo.html`，您将看到如图 4-5 所示的响应。

## 管理包

大多数项目需要项目模板设置之外的其他功能，例如支持访问数据库或发出 HTTP 请求，这些功能都不包含在用于创建示例项目的模板添加到项目的标准 ASP.NET Core 包中。在接下来的部分中，我将介绍可用于管理 ASP.NET Core 开发中使用的不同类型包的工具。

### 管理 NuGet 包

.NET 包通过 `dotnet add package` 命令添加到项目中。使用 PowerShell 命令提示符在 `MyProject` 文件夹中运行清单 4-11 所示的命令，将包添加到示例项目。

```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 6.0.0
```

**清单 4-11** 向示例项目添加包

此命令安装 `Microsoft.EntityFrameworkCore.SqlServer` 包的 6.0.0 版本。.NET 项目的包存储库是 `nuget.org`，您可以在其中搜索包并查看可用的版本。例如，清单 4-11 中安装的包在 [`https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/6.0.0`](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.SqlServer/6.0.0) 中有描述。您可以通过运行清单 4-12 所示的命令来查看项目中安装的包。

**提示**

项目文件（扩展名为 `.csproj` 的文件）用于跟踪添加到项目中的包。您可以通过在 Visual Studio Code 中打开此文件进行编辑，或在 Visual Studio 解决方案资源管理器中右键单击项目项并从弹出菜单中选择“编辑项目文件”来检查此文件。

```
dotnet list package
```

**清单 4-12** 列出项目中的包

在 `MyProject` 文件夹中运行此命令时，会产生以下输出，显示清单 4-11 中添加的包：

```
Project 'MyProject' has the following package references
[net6.0]:

Top-level Package                              Requested   Resolved
```

> Microsoft.EntityFrameworkCore.SqlServer      6.0.0       6.0.0

使用 `dotnet remove package` 命令移除包。要从示例项目中移除包，请在 `MyProject` 文件夹中运行清单 4-13 所示的命令。

```
dotnet remove package Microsoft.EntityFrameworkCore.SqlServer
```

清单 4-13 从示例项目中移除包

## 管理工具包

工具包是可通过命令行安装的命令集合，用于对 .NET 项目执行操作。一个常见的例子是 Entity Framework Core 工具包，它安装的命令用于管理 ASP.NET Core 项目中的数据库。工具包通过 `dotnet tool` 命令进行管理。要安装 Entity Framework Core 工具包，请运行清单 4-14 中所示的命令。

```
dotnet tool uninstall --global dotnet-ef
dotnet tool install --global dotnet-ef --version 6.0.0
```

清单 4-14 安装工具包

第一条命令会移除名为 `dotnet-ef` 的 `dotnet-ef` 包。如果该包尚未安装，此命令将产生错误，但在安装新包之前移除现有版本是一个好习惯。`dotnet tool install` 命令会安装 `dotnet-ef` 包的 3.1.1 版本，这也是本书所使用的版本。工具包安装的命令通过 `dotnet` 命令来使用。要测试清单 4-14 中安装的包，请在 `MyProject` 文件夹中运行清单 4-15 中所示的命令。

**提示**

清单 4-14 中的 `--global` 参数意味着该包是全局安装的，而不仅仅针对特定项目。你也可以将工具包仅安装到一个项目中，在这种情况下，需要通过 `dotnet tool run <command>` 来访问命令。本书中使用的工具都是全局安装的。

```
dotnet ef --help
```

清单 4-15 运行工具包命令

此工具包添加的命令通过 `dotnet ef` 来访问，你将在后续章节中看到依赖这些命令的示例。

## 管理客户端包

客户端包包含交付给客户端的内容，例如图片、CSS 样式表、JavaScript 文件和静态 HTML。客户端包通过库管理器 (LibMan) 工具添加到 ASP.NET Core 项目中。要安装 LibMan 工具包，请运行清单 4-16 中所示的命令。

```
dotnet tool uninstall --global Microsoft.Web.LibraryManager.Cli
dotnet tool install --global Microsoft.Web.LibraryManager.Cli --version 2.1.113
```

清单 4-16 安装 LibMan 工具包

这些命令会移除任何现有的 LibMan 包，并安装本书通篇使用的版本。下一步是初始化项目，这会创建 LibMan 用来跟踪其安装的客户端包的文件。在 `MyProject` 文件夹中运行清单 4-17 中所示的命令来初始化示例项目。

```
libman init -p cdnjs
```

清单 4-17 初始化示例项目

LibMan 可以从不同的仓库下载包。清单 4-17 中的 `-p` 参数指定了仓库地址 [`cdnjs.com`](https://cdnjs.com)，这是最广泛使用的仓库。项目初始化后，就可以安装客户端包了。要安装本书中用于样式化 HTML 内容的 Bootstrap CSS 框架，请在 `MyProject` 文件夹中运行清单 4-18 中所示的命令。

```
libman install bootstrap@5.1.3 -d wwwroot/lib/bootstrap
```

清单 4-18 安装 Bootstrap CSS 框架

该命令会安装 Bootstrap 包的 5.1.3 版本，该包在 CDNJS 仓库中名为 `bootstrap`。`-d` 参数指定了包的安装位置。ASP.NET Core 项目的惯例是将客户端包安装到 `wwwroot/lib` 文件夹中。包安装完成后，将清单 4-19 中所示的类添加到 `demo.html` 文件的元素中。这就是应用 Bootstrap 包提供功能的方式。

**注意**

本书不深入介绍使用 Bootstrap CSS 框架的细节。请参阅 [`getbootstrap.com`](https://getbootstrap.com) 获取 Bootstrap 文档。

```
新消息
```

清单 4-19 在 wwwroot 文件夹的 demo.html 文件中应用 Bootstrap 类

启动 ASP.NET Core 并请求 `http://localhost:5000/demo.html`，你将看到如图 4-6 所示的样式化内容。

![](img/338050_9_En_4_Fig6_HTML.jpg)

图 4-6 使用客户端包

## 调试项目

Visual Studio 和 Visual Studio Code 都提供了调试器，可用于控制和检查 ASP.NET Core 应用程序的执行。打开 `MyProject` 文件夹中的 `Program.cs` 文件，并在代码编辑器中点击以下语句：

```
...

app.MapGet("/", () => "Hello World!");

...
```

在 Visual Studio 中选择`调试`➤`切换断点`，或在 Visual Studio Code 中选择`运行`➤`切换断点`。断点会显示为代码语句旁边的一个红点，如图 4-7 所示，它将中断执行并将控制权交给用户。

![图 4-7 设置断点](img/338050_9_En_4_Fig7_HTML.jpg)

通过在 Visual Studio 中选择`调试`➤`开始调试`，或在 Visual Studio Code 中选择`运行`➤`开始调试`来启动项目。（如果 Visual Studio Code 提示你选择环境，请选择 .NET，然后再次选择`开始调试`菜单项。）应用程序将启动并正常运行，直到到达设置了断点的语句，此时执行会暂停。可以使用`调试`或`运行`菜单，或者 Visual Studio 和 Visual Studio Code 显示的控件来控制执行。这两个调试器都功能丰富——如果你使用的是付费版 Visual Studio，功能会更多——本书不深入介绍它们。Visual Studio 调试器的介绍请参见 [`docs.microsoft.com/en-us/visualstudio/debugger`](https://docs.microsoft.com/en-us/visualstudio/debugger)，Visual Studio Code 调试器的介绍请参见 [`code.visualstudio.com/docs/editor/debugging`](https://code.visualstudio.com/docs/editor/debugging)。

### 我是如何调试代码的

调试器是强大的工具，但我很少使用它们。在大多数情况下，我更喜欢在代码中添加 `Console.WriteLine` 语句来弄清楚发生了什么，这很容易做到，因为我使用 `dotnet run` 命令从命令行运行项目。这是一种适合我的基本方法，尤其是因为我代码中的大多数错误往往发生在由于 `if` 语句中的条件无效而导致某些语句未被调用的情况。如果我想详细检查一个对象，我倾向于将其序列化为 JSON，并将结果传递给 `WriteLine` 方法。如果你是调试器的忠实用户，这看起来可能很疯狂，但它的优点是快速简单。当我试图找出代码为何不工作时，我想快速探索和迭代，我发现启动调试器所需的时间是一个障碍。我的方法也很可靠。Visual Studio 和 Visual Studio Code 的调试器很复杂，但并不总是完全可预测，而且 .NET 和 ASP.NET Core 变化太快，调试器功能尚未完全稳定下来。当我完全被某些代码的行为搞糊涂时，我需要最简单的诊断工具，对我来说，那就是写入控制台的消息。我并不是建议你也采用这种方法，但当你没有得到预期的结果，又不想与调试器搏斗来找出原因时，这可以是一个很好的起点。

## 总结

在本章中，我介绍了用于 ASP.NET Core 开发的工具。我解释了命令行工具是处理 ASP.NET Core 项目最简洁、最可靠的方式，这也是我在本书示例中使用它们的原因。我还演示了 Visual Studio 和 Visual Studio Code 提供的替代用户界面，这些界面可以作为部分（但非全部）命令行工具的有用替代方案。在下一章中，我将介绍对高效进行 ASP.NET Core 开发至关重要的 C# 特性。

## 5. 必备的 C# 特性

在本章中，我将介绍 Web 应用程序开发中使用的一些 C# 特性，这些特性要么未被广泛理解，要么经常引起混淆。然而，本书并非关于 C# 的专著，因此我仅为每个特性提供一个简短的示例，以便您能理解本书后续的示例，并在您的项目中利用这些特性。表 5-1 总结了本章内容。

### 表 5-1：章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 减少 `using` 语句中的重复 | 使用全局或隐式 `using` 语句。 | 8–10 |
| 管理空值 | 使用可为空和不可为空类型，并通过空值管理运算符进行管理。 | 11–18 |
| 在字符串中混合静态值和动态值 | 使用字符串插值。 | 19 |
| 初始化并填充对象 | 使用对象和集合初始化器以及目标类型 `new` 表达式。 | 20–24 |
| 为特定类型赋值 | 使用模式匹配。 | 25, 26 |
| 在不修改类的情况下扩展其功能 | 定义扩展方法。 | 27–34 |
| 简洁地表达函数和方法 | 使用 Lambda 表达式。 | 35–42 |
| 定义变量而不显式声明其类型 | 使用 `var` 关键字。 | 43–45 |
| 修改接口而不要求修改其实现类 | 定义默认实现。 | 46–50 |
| 异步执行工作 | 使用任务或 `async`/`await` 关键字。 | 51–53 |
| 随时间产生值序列 | 使用异步可枚举类型。 | 54–57 |
| 获取类或成员的名称 | 使用 `nameof` 表达式。 | 58, 59 |

### 本章准备

要创建本章的示例项目，请打开一个新的 PowerShell 命令提示符，并运行清单 5-1 中所示的命令。如果您使用的是 Visual Studio 并且不希望使用命令行，可以使用第 4 章中描述的过程创建项目。

> **提示**
> 您可以从 [`github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```powershell
dotnet new globaljson --sdk-version 6.0.100 --output LanguageFeatures

dotnet new web --no-https --output LanguageFeatures --framework net6.0

dotnet new sln -o LanguageFeatures

dotnet sln LanguageFeatures add LanguageFeatures
```

**清单 5-1：** 创建示例项目

### 打开项目

如果您使用的是 Visual Studio，请选择`文件`➤`打开`➤`项目/解决方案`，在 `LanguageFeatures` 文件夹中选择 `LanguageFeatures.sln` 文件，然后单击`打开`按钮以打开解决方案文件及其引用的项目。如果您使用的是 Visual Studio Code，请选择`文件`➤`打开文件夹`，导航到 `LanguageFeatures` 文件夹，然后单击`选择文件夹`按钮。

### 启用 MVC 框架

`web` 项目模板创建的项目包含最小的 ASP.NET Core 配置。这意味着第 3 章中使用的 `mvc` 模板添加的占位符内容不可用，并且需要额外的步骤才能使应用程序生成有用的输出。在本节中，我将进行必要的更改以设置 MVC 框架，正如我在第 1 章中解释的那样，它是 ASP.NET Core 支持的应用程序框架之一。首先，要启用 MVC 框架，请对 `Program.cs` 文件进行清单 5-2 中所示的更改。

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

var app = builder.Build();

//app.MapGet("/", () => "Hello World!");

app.MapDefaultControllerRoute();

app.Run();
```

**清单 5-2：** 在 `LanguageFeatures` 文件夹的 `Program.cs` 文件中启用 MVC

我将在第 2 部分解释如何配置 ASP.NET Core 应用程序，但清单 5-2 中添加的两个语句使用默认配置提供了基本的 MVC 框架设置。

### 创建应用程序组件

现在 MVC 框架已设置完毕，我可以添加用于演示重要 C# 语言特性的应用程序组件。在创建这些组件时，您会看到代码编辑器会在某些表达式下划线以警告潜在问题。在“理解空状态分析”部分之前，可以安全地忽略这些警告，届时我将解释其重要性。

#### 创建数据模型

我首先创建一个简单的模型类，以便有一些数据可以处理。我添加了一个名为 `Models` 的文件夹，并在其中创建了一个名为 `Product.cs` 的类文件，用于定义清单 5-3 中所示的类。

```csharp
namespace LanguageFeatures.Models {

    public class Product {

        public string Name { get; set; }

        public decimal? Price { get; set; }

        public static Product[] GetProducts() {

            Product kayak = new Product {

                Name = "Kayak", Price = 275M

            };
```

# 创建控制器和视图

对于本章中的示例，我使用一个简单的控制器类来演示不同的语言特性。我创建了一个 `Controllers` 文件夹，并在其中添加了一个名为 `HomeController.cs` 的类文件，其内容如清单 5-4 所示。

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

**清单 5-4：** `Controllers` 文件夹中 `HomeController.cs` 文件的内容

`Index` 操作方法告诉 ASP.NET Core 渲染默认视图，并为其提供一个字符串数组作为视图模型，该数组将包含在发送给客户端的 HTML 中。为了创建视图，我添加了一个 `Views/Home` 文件夹（通过先创建 `Views` 文件夹，然后在其中添加 `Home` 文件夹），并添加了一个名为 `Index.cshtml` 的 Razor 视图，其内容如清单 5-5 所示。

```html
@model IEnumerable

@{ Layout = null; }

Language Features

@foreach (string s in Model) {

@s

}
```

**清单 5-5：** `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

代码编辑器会高亮显示此文件的一部分以表示警告，我稍后将对此进行解释。

### 选择 HTTP 端口

更改 ASP.NET Core 用于接收请求的 HTTP 端口，如代码清单 5-6 所示。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "LanguageFeatures": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

*代码清单 5-6：在 `Properties` 文件夹的 `launchSettings.json` 文件中设置 HTTP 端口*

## 运行示例应用程序

通过在 `LanguageFeatures` 文件夹中运行代码清单 5-7 所示的命令来启动 ASP.NET Core。

```bash
dotnet run
```

*代码清单 5-7：运行示例应用程序*

`dotnet run` 命令的输出将包含两个生成警告，我将在“理解 Null 状态分析”部分进行解释。ASP.NET Core 启动后，使用 Web 浏览器请求 `http://localhost:5000`，您将看到如图 5-1 所示的输出。

![图 5-1](img/338050_9_En_5_Fig1_HTML.jpg)

*图 5-1：运行示例应用程序*

由于本章所有示例的输出都是文本，我将像这样显示浏览器显示的消息：

```
C#

Language

Features
```

## 理解顶级语句

顶级语句旨在从类文件中移除不必要的代码结构。一个项目可以包含一个文件，该文件在命名空间或文件外部定义代码语句。对于 ASP.NET Core 应用程序，此功能用于在 `Program.cs` 文件中配置应用程序。提醒一下，以下是本章示例应用程序中 `Program.cs` 文件的内容：

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

var app = builder.Build();

//app.MapGet("/", () => "Hello World!");

app.MapDefaultControllerRoute();

app.Run();
```

如果您使用过早期版本的 ASP.NET Core，您会熟悉用于配置应用程序的 `Startup` 类。顶级语句使得此过程得以简化，所有配置语句现在都在 `Program.cs` 文件中定义。如果项目中存在多个包含顶级语句的文件，编译器将报告错误，因此 `Program.cs` 文件是您在 ASP.NET Core 项目中唯一能找到它们的地方。

## 理解全局 `using` 语句

C# 10 引入了全局 `using` 语句，它允许 `using` 语句只定义一次，但在整个项目中生效。传统上，每个代码文件都包含一系列 `using` 语句，用于声明对其所需命名空间的依赖。代码清单 5-8 添加了一个 `using` 语句，用于提供对 `Models` 命名空间中定义的类型的访问。（代码编辑器将高亮显示此代码清单的一部分，我将在“理解 Null 状态分析”部分进行解释。）

```csharp
using Microsoft.AspNetCore.Mvc;

using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

Product[] products = Product.GetProducts();

return View(new string[] { products[0].Name });

}

}

}
```

*代码清单 5-8：在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加 `using` 语句*

为了访问 `Product` 类，我为其所在的命名空间 `LanguageFeatures.Models` 添加了一个 `using` 语句。该代码文件已经包含了一个用于 `Microsoft.AspNetCore.Mvc` 命名空间的 `using` 语句，该命名空间提供了对 `Controller` 类的访问，`HomeController` 类派生自该类。

在大多数项目中，某些命名空间在整个应用程序中都是必需的，例如包含数据模型类的命名空间。这可能导致一长串 `using` 语句，并在每个代码文件中重复。全局 `using` 语句通过允许将常用命名空间的 `using` 语句定义在单个位置来解决此问题。向 `LanguageFeatures` 项目添加一个名为 `GlobalUsings.cs` 的代码文件，其内容如代码清单 5-9 所示。

```csharp
global using LanguageFeatures.Models;

global using Microsoft.AspNetCore.Mvc;
```

```
*代码清单 5-9：`LanguageFeatures` 文件夹中 `GlobalUsings.cs` 文件的内容*

`global` 关键字用于表示全局 `using`。代码清单 5-9 中的语句使 `LanguageFeatures.Models` 和 `Microsoft.AspNetCore.Mvc` 命名空间在整个应用程序中可用，这意味着可以将它们从 `HomeController.cs` 文件中移除，如代码清单 5-10 所示。

```csharp
//using Microsoft.AspNetCore.Mvc;

//using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

Product[] products = Product.GetProducts();

return View(new string[] { products[0].Name });

}

}

}
```

*代码清单 5-10：在 `Controllers` 文件夹的 `HomeController.cs` 文件中移除 `using` 语句*

如果您运行该示例，您将在浏览器窗口中看到以下结果：

```
Kayak
```

编译项目时您将收到警告，我将在“理解 Null 状态分析”部分进行解释。

> **注意：** 全局 `using` 语句是个好主意，但我在本书中没有使用它们，因为我想在向新命名空间添加依赖项时使其显而易见。

## 理解隐式 `using` 语句

ASP.NET Core 项目模板启用了一个名为*隐式 using* 的功能，它为这些常用命名空间定义了全局 `using` 语句：

- `System`
- `System.Collections.Generic`
- `System.IO`
- `System.Linq`
- `System.Net.Http`
- `System.Net.Http.Json`
- `System.Threading`
- `System.Threading.Tasks`
- `Microsoft.AspNetCore.Builder`
- `Microsoft.AspNetCore.Hosting`
- `Microsoft.AspNetCore.Http`
- `Microsoft.AspNetCore.Routing`
- `Microsoft.Extensions.Configuration`
- `Microsoft.Extensions.DependencyInjection`
- `Microsoft.Extensions.Hosting`
- `Microsoft.Extensions.Logging`

这些命名空间不需要 `using` 语句，它们在整个应用程序中可用。这些命名空间并未涵盖所有 ASP.NET Core 功能，但它们涵盖了基础知识，这就是为什么例如在 `Program.cs` 文件中不需要显式 `using` 语句的原因。

## 理解 Null 状态分析

前面部分中显示的编辑器和编译器警告是由于 ASP.NET Core 项目模板启用了 *null 状态分析*，编译器会识别出尝试访问可能意外为 null 的引用，从而在运行时防止 null 引用异常。

打开 `Product.cs` 文件，编辑器将显示两个警告，如图 5-2 所示。该图显示了 Visual Studio 如何显示警告，但 Visual Studio Code 类似。

![图 5-2](img/338050_9_En_5_Fig2_HTML.jpg)

*图 5-2：Null 状态分析警告*

当启用 null 状态分析时，C# 变量被分为两组：可为 null 和不可为 null。顾名思义，可为 null 的变量可以为 `null`。这是大多数程序员熟悉的行为，完全由开发者自行防范尝试使用 `null` 引用，否则会触发 `NullReferenceException`。相比之下，不可为 null 的变量永远不能为 `null`。当你接收到一个不可为 null 的变量时，无需防范 `null` 值，因为那是一个永远无法被赋值的值。

问号（`?` 字符）被附加到类型后面以表示可为 null 的类型。因此，如果变量的类型是 `string?`，那么它可以被赋值为任何 `string` 值或 `null`。在尝试访问此变量时，你应该先检查以确保它不是 `null`，然后再尝试访问 `string` 类型定义的任何字段、属性或方法。但如果变量的类型是 `string`，那么它可以被赋值为 `null` 值，这意味着你可以自信地访问它提供的功能，而无需防范 `null` 引用。

编译器会检查项目中的代码，并在发现可能违反这些规则的语句时发出警告。最常见的问题是尝试将 `null` 赋值给不可为 null 的变量，以及尝试访问可为 null 变量定义的成员而未检查它们是否为 `null`。在接下来的章节中，我将解释如何解决示例应用程序中编译器引发的各种警告。

> **注意：** 掌握可为 null 和不可为 null 的类型可能会令人沮丧。一个代码文件中的更改可能只是将警告转移到应用程序的另一部分，感觉就像在项目中追逐问题。但坚持使用 null 状态分析是值得的，因为 null 引用异常是最常见的运行时错误，并且很少有程序员在没有编译器分析功能的情况下能够自律地防范 null 值。

## 确保字段和属性被赋值

`Product.cs` 文件中的第一个警告是针对 `Name` 字段的，其类型是 `string`，这是一个不可为 null 的类型（因为它没有用问号注释）。

```csharp
...

public string Name { get; set; }

...
```

使用不可为 null 类型的一个后果是，当创建包含类的新实例时，像 `Name` 这样的属性必须被赋值。如果不是这样，那么 `Name` 属性将不会被初始化，并且会是 `null`。这是一个问题，因为我们不能将 `null` 赋值给不可为 null 的属性，即使是间接赋值也不行。清单 5-11 通过分配一个默认值解决了这个问题，确保 `Name` 属性始终被初始化。

```csharp
namespace LanguageFeatures.Models {

public class Product {

public string Name { get; set; } = string.Empty;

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

*清单 5-11：在 `Models` 文件夹的 `Product.cs` 文件中提供默认值*

## 使用可为 null 的类型

`Product.cs` 文件中剩余的警告是因为用于 `GetProducts` 方法结果的类型与用于初始化它的值之间存在不匹配：

```csharp
...

return new Product[] { kayak, lifejacket, null };

...
```

创建的数组类型是 `Product[]`，它包含不可为 null 的 `Product` 引用。但用于填充数组的值之一是 `null`，这是不允许的。清单 5-12 更改了数组类型，以允许可为 null 的值。

```csharp
namespace LanguageFeatures.Models {

public class Product {

public string Name { get; set; } = string.Empty;

public decimal? Price { get; set; }

public static Product?[] GetProducts() {

Product kayak = new Product {

Name = "Kayak", Price = 275M

};

Product lifejacket = new Product {

Name = "Lifejacket", Price = 48.95M

};

return new Product?[] { kayak, lifejacket, null };

}

}

}
```

*清单 5-12：在 `Models` 文件夹的 `Product.cs` 文件中使用可空类型*
```

类型 `Product?[]` 表示一个 `Product?` 引用的数组，这意味着结果可以包含 `null`。请注意，我必须对 `GetProducts` 方法声明的结果类型进行相同的更改，因为 `Product?[]` 数组不能用于期望 `Product[]` 的地方。

### 选择正确的可为 null 类型

必须小心正确地应用问号，尤其是在处理数组和集合时。类型为 `Product?[]` 的变量表示一个可以包含 `Product` 或 `null` 值的数组，但数组本身不会为 `null`：

```csharp
Product?[] arr1 = new Product?[] { kayak, lifejacket, null };  // OK
Product?[] arr2 = null;                                        // Not OK
```

类型为 `Product[]?` 的变量是一个只能包含 `Product` 值而不能包含 `null` 值的数组，但数组本身可能为 `null`：

```csharp
Product[]? arr1 = new Product?[] { kayak, lifejacket, null }; // Not OK
Product[]? arr2 = null;                                       // OK
```

类型为 `Product?[]?` 的变量是一个可以包含 `Product` 或 `null` 值的数组，并且它本身也可以为 `null`：

```csharp
Product?[]? arr1 = new Product?[] { kayak, lifejacket, null }; // OK
Product?[]? arr2 = null;                                       // Also OK
```

Null 状态分析是一个有用的功能，但这并不意味着它总是容易理解。

### 检查 null 值

我解释过，处理 null 状态分析警告感觉就像在代码中追逐问题，你可以在 `Controllers` 文件夹中的 `HomeController.cs` 文件中看到一个简单的例子。在清单 5-12 中，我更改了 `GetProducts` 方法返回的类型以允许 `null` 值，但这在 `HomeController` 类中造成了不匹配，该类调用该方法并将结果赋值给一个不可为 null 的 `Product` 值数组：

```csharp
Product[] products = Product.GetProducts();
```

这很容易解决，只需将 `products` 变量的类型更改为与 `GetProducts` 方法返回的类型匹配，如清单 5-13 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product?[] products = Product.GetProducts();
            return View(new string[] { products[0].Name });
        }
    }
}
```

**Listing 5-13**
Changing Type in the HomeController.cs File in the Controllers Folder

这解决了一个警告，但又引入了另一个警告，如图 5-3 所示。

![Figure 5-3](img/338050_9_En_5_Fig3_HTML.jpg)

**Figure 5-3**
An additional null state analysis warning

编译器标记的语句尝试访问数组中索引为零的元素的 `Name` 字段，该元素可能为 `null`，因为数组类型是 `Product?[]`。解决此问题需要检查 `null` 值，如清单 5-14 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product?[] products = Product.GetProducts();
            Product? p = products[0];
            string val;
            if (p != null) {
                val = p.Name;
            } else {
                val = "No value";
            }
            return View(new string[] { val });
        }
    }
}
```

**Listing 5-14**
Guarding Against a null Value in the HomeController.cs File in the Controllers Folder

## 在 C# 中避免 Null 引用

这是一种特别冗长的避免 `null` 的方式，稍后我会对其进行精简。但它展示了一个重要观点：编译器在检查 `null` 引用时，能够理解 C# 表达式的效果。在清单 5-14 中，我使用 `if` 语句来判断一个 `Product?` 变量是否不为 `null`，编译器理解该变量在 `if` 子句的作用域内不可能为 `null`，因此在我读取 name 字段时不会生成警告：

```csharp
if (p != null) {
    val = p.Name;
} else {
    val = "No value";
}
```

编译器对 C# 有深入的理解，但并非总是正确的。在“重写 Null 状态分析”一节中，我将解释当编译器无法准确判断变量是否为 `null` 时该如何处理。

### 使用 Null 条件运算符

Null 条件运算符是一种更简洁的避免对 `null` 值进行成员访问的方式，如清单 5-15 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product?[] products = Product.GetProducts();
            string? val = products[0]?.Name;
            if (val != null) {
                return View(new string[] { val });
            }
            return View(new string[] { "No Value" });
        }
    }
}
```

**清单 5-15**
在 Controllers 文件夹的 HomeController.cs 文件中使用 Null 条件运算符

Null 条件运算符是在访问成员之前应用的一个问号，如下所示：

```csharp
string? val = products[0]?.Name;
```

如果该运算符应用于一个为 `null` 的变量，则返回 `null`。在这种情况下，如果 `products` 数组索引为零处的元素为 `null`，那么该运算符将返回 `null`，并阻止尝试访问 `Name` 属性（该操作会引发异常）。如果 `products[0]` 不为 `null`，则该运算符不执行任何操作，表达式返回赋给 `Name` 属性的值。应用 Null 条件运算符可能返回 `null`，其结果必须始终赋值给一个可为 null 的变量，例如本例中使用的 `string?`。

### 使用 Null 合并运算符

Null 合并运算符由两个问号字符（`??`）组成，用于提供回退值，通常与 Null 条件运算符结合使用，如清单 5-16 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Product?[] products = Product.GetProducts();
            return View(new string[] { products[0]?.Name ?? "No Value" });
        }
    }
}
```

**清单 5-16**
在 Controllers 文件夹的 HomeController.cs 文件中使用 Null 合并运算符

如果 `??` 运算符的左操作数不为 `null`，则返回该操作数的值。如果左操作数为 `null`，则 `??` 运算符返回其右操作数的值。此行为与 Null 条件运算符配合良好。如果 `products[0]` 为 `null`，则 `?` 运算符将返回 `null`，而 `??` 运算符将返回 `"No Value"`。如果 `products[0]` 不为 `null`，则结果将是其 `Name` 属性的值。这是一种更简洁的方式，用于执行前面示例中相同的 null 检查。

> **注意**
> `?` 和 `??` 运算符并非总是可用，在后续章节中，您将看到我使用 `if` 语句来检查 `null` 值的示例。一个常见的例子是使用 `await`/`async` 关键字时，这些关键字将在本章后面介绍，并且它们与 Null 条件运算符的集成效果不佳。

## 重写 Null 状态分析

C# 编译器对变量何时可能为 `null` 有深入的理解，但它并非总是正确的。有时，您比编译器更清楚是否可能出现 `null` 值。在这些情况下，可以使用 null 包容运算符来告诉编译器某个变量不为 `null`，无论 null 状态分析结果如何，如清单 5-17 所示。

```csharp
namespace LanguageFeatures.Controllers {

    public class HomeController : Controller {

        public ViewResult Index() {

            Product?[] products = Product.GetProducts();

            return View(new string[] { products[0]!.Name });

        }

    }

}
```

清单 5-17 在 Controllers 文件夹的 `HomeController.cs` 文件中使用 Null 包容运算符

Null 包容运算符是一个感叹号，在本例中用于告诉编译器 `products[0]` 不为 `null`，即使 null 状态分析已识别出它可能为 `null`。使用 `!` 运算符时，您是在告诉编译器，您对变量是否可能为 `null` 有更深入的了解。当然，只有在您完全确信自己是正确的情况下才应这样做。

## 禁用 Null 状态分析警告

Null 包容运算符的替代方案是针对特定代码段或整个代码文件禁用 null 状态分析警告，如清单 5-18 所示。

```cshtml
@{ #pragma warning disable CS8602 }

@model IEnumerable

@{ Layout = null; }

<html>

<head>

    <title>语言特性</title>

</head>

<body>

    @foreach (string s in Model) {

        <p>@s</p>

    }

</body>

</html>
```

清单 5-18 在 Views/Home 文件夹的 `Index.cshtml` 文件中禁用警告

ASP.NET Core 的工作方式存在一个特性，这意味着编译器会在 CSHTML 文件中生成 null 状态分析警告。正如我在后续章节中解释的，编译器是正确的，`Index.cshtml` 文件确实尝试访问一个可为 null 的值而未进行 `null` 检查，但原因很复杂。在本章中，我使用了 `#pragma` 指令来抑制其中一个警告。该指令抑制了 `CS8602`，您可以通过编译器消息或代码编辑器提供的弹出窗口来识别警告。后续章节会更选择性地使用 `#pragma` 指令，因为某些 ASP.NET Core 功能与 null 状态分析存在冲突。

> **注意**
> .NET 包含一组高级属性，可用于为编译器提供 null 状态分析的指导。这些属性并未广泛使用，仅在本书的第 36 章中遇到，因为它们被 ASP.NET Core API 的一部分所使用。详情请参阅 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/nullable-analysis`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/nullable-analysis)。

## 使用字符串内插

C# 支持*字符串内插*来创建格式化字符串，它使用包含变量名的模板，这些变量名会被解析并插入到输出中，如清单 5-19 所示。

```csharp
namespace LanguageFeatures.Controllers {

    public class HomeController : Controller {

        public ViewResult Index() {

            Product?[] products = Product.GetProducts();

            return View(new string[] {

                $"Name: {products[0]?.Name}, Price: { products[0]?.Price }"

            });

        }

    }

}
```

清单 5-19 在 Controllers 文件夹的 `HomeController.cs` 文件中使用字符串内插

内插字符串以 `$` 字符为前缀，并包含*占位符*，这些占位符是对包含在 `{` 和 `}` 字符内的值的引用。当字符串被求值时，占位符会被填充为所指定变量或常量的当前值。

> **提示**
> 字符串内插支持字符串格式说明符，这些说明符可以应用于占位符内。例如，`$"Price: {price:C2}"` 会将 `price` 值格式化为带有两位小数的货币值。

启动 ASP.NET Core 并请求 `http://localhost:5000`，你将看到一个格式化后的字符串：

```
Name: Kayak, Price: 275
```

## 使用对象和集合初始化器

当我在静态方法 `GetProducts` 中创建 `Product` 类的对象时，我使用了*对象初始化器*，它允许我在一步中创建对象并指定其属性值，如下所示：

```csharp
...

Product kayak = new Product {

Name = "Kayak", Price = 275M

};

...
```

这是另一个使 C# 更易用的语法糖特性。如果没有这个特性，我将不得不调用 `Product` 构造函数，然后使用新创建的对象来设置每个属性，如下所示：

```csharp
...

Product kayak = new Product();

kayak.Name = "Kayak";

kayak.Price = 275M;

...
```

一个相关的特性是*集合初始化器*，它允许在一步中创建集合并指定其内容。例如，如果没有初始化器，创建一个字符串数组需要分别指定数组的大小和数组元素，如清单 5-20 所示。

```csharp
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

清单 5-20 Initializing an Object in the `HomeController.cs` File in the Controllers Folder

使用集合初始化器允许将数组的内容作为构造的一部分来指定，这隐式地向编译器提供了数组的大小，如清单 5-21 所示。

```csharp
namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

return View("Index", new string[] { "Bob", "Joe", "Alice" });

}

}

}
```

清单 5-21 Using a Collection Initializer in the `HomeController.cs` File in the Controllers Folder

数组元素在 `{` 和 `}` 字符之间指定，这使得集合的定义更加简洁，并允许在方法调用中内联定义集合。清单 5-21 中的代码与清单 5-20 中的代码具有相同的效果。重新启动 ASP.NET Core 并请求 `http://localhost:5000`，你将在浏览器窗口中看到以下输出：

```
Bob
Joe
Alice
```

## 使用索引初始化器

C# 的最新版本整理了使用索引（如字典）的集合的初始化方式。清单 5-22 展示了使用传统 C# 方法初始化字典的 `Index` 操作。

```csharp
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

**Listing 5-22**
Initializing a Dictionary in the HomeController.cs File in the Controllers Folder

初始化这种类型集合的语法过于依赖 `{` 和 `}` 字符，尤其是当使用对象初始化器创建集合值时。最新版本的 C# 支持一种更自然的初始化索引集合的方法，该方法与集合初始化后检索或修改值的方式一致，如清单 5-23 所示。

```csharp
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

**Listing 5-23**
Using Collection Initializer Syntax in the HomeController.cs File in the Controllers Folder

效果是一样的——创建一个键为 `Kayak` 和 `Lifejacket`、值为 `Product` 对象的字典——但元素是使用用于其他集合操作的索引表示法创建的。重新启动 ASP.NET Core 并请求 `http://localhost:5000`，你将在浏览器中看到以下结果：

```
Kayak
Lifejacket
```

## 使用目标类型 `new` 表达式

清单 5-23 中的示例仍然冗长，它在定义变量和使用 `new` 关键字创建实例时声明了集合类型：

```csharp
...
Dictionary<string, Product> products = new Dictionary<string, Product> {
    ["Kayak"] = new Product { Name = "Kayak", Price = 275M },
    ["Lifejacket"] = new Product { Name = "Lifejacket", Price = 48.95M }
};
...
```

这可以使用目标类型的 `new` 表达式来简化，如清单 5-24 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            Dictionary<string, Product> products = new() {
                ["Kayak"] = new Product { Name = "Kayak", Price = 275M },
                ["Lifejacket"] = new Product { Name = "Lifejacket", Price = 48.95M }
            };
            return View("Index", products.Keys);
        }
    }
}
```

**Listing 5-24**
Using a Target-Typed new Expression in the HomeController.cs File in the Controllers Folder

当编译器可以确定所需的类型并且构造函数参数作为 `new` 方法的参数提供时，类型可以替换为 `new()`。使用 `new()` 表达式创建实例仅在编译器可以确定所需类型时有效。重新启动 ASP.NET Core 并请求 `http://localhost:5000`，你将在浏览器中看到以下结果：

```
Kayak
Lifejacket
```

## 模式匹配

C# 最有用的新增功能之一是支持模式匹配，它可以用于测试对象是否属于特定类型或具有特定特征。这是另一种形式的语法糖，它可以极大地简化复杂的条件语句块。`is` 关键字用于执行类型测试，如清单 5-25 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            object[] data = new object[] { 275M, 29.95M,
                "apple", "orange", 100, 10 };
            decimal total = 0;
            for (int i = 0; i < data.Length; i++) {
                if (data[i] is decimal d) {
                    total += d;
                }
            }
            return View("Index", new string[] { $"Total: {total:C2}" });
        }
    }
}
```

**Listing 5-25**
Performing a Type Test in the HomeController.cs File in the Controllers Folder

`is` 关键字执行类型检查，如果值属于指定类型，则将该值赋给一个新变量，如下所示：

```csharp
...
if (data[i] is decimal d) {
    ...
```

如果 `data[i]` 中存储的值是 `decimal` 类型，则此表达式的计算结果为 `true`。`data[i]` 的值将被赋给变量 `d`，从而允许在后续语句中使用它，而无需执行任何类型转换。`is` 关键字仅匹配指定的类型，这意味着数据数组中只有两个值会被处理（数组中的其他项是 `string` 和 `int` 值）。如果你运行应用程序，你将在浏览器窗口中看到以下输出：

```
Total: $304.95
```

## `switch` 语句中的模式匹配

模式匹配也可以用在 `switch` 语句中，它支持 `when` 关键字来限制 `case` 语句匹配值的条件，如代码清单 5-26 所示。

```csharp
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
```

# 使用扩展方法

*扩展方法*是一种向无法直接修改的类添加方法的便捷方式，通常是因为这些类由微软或第三方包提供。代码清单 5-27 展示了 `ShoppingCart` 类的定义，我将其添加到 `Models` 文件夹中一个名为 `ShoppingCart.cs` 的类文件中，该类表示 `Product` 对象的集合。

```csharp
namespace LanguageFeatures.Models {
    public class ShoppingCart {
        public IEnumerable<Product?>? Products { get; set; }
    }
}
```

*代码清单 5-27：Models 文件夹中 ShoppingCart.cs 文件的内容*

这是一个简单的类，充当 `Product` 对象序列的包装器（对于这个示例，我只需要一个基础类）。注意 `Products` 属性的类型，它表示一个可为空的 `Product` 的可枚举集合，这意味着 `Products` 属性可能为 `null`，并且分配给该属性的任何元素序列都可能包含 `null` 值。

假设我需要能够计算 `ShoppingCart` 类中 `Product` 对象的总价值，但我无法修改该类，因为它来自第三方，并且我没有源代码。我可以使用扩展方法来添加所需的功能。

在 `Models` 文件夹中添加一个名为 `MyExtensionMethods.cs` 的类文件，并使用它来定义代码清单 5-28 中所示的类。

```csharp
namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
        public static decimal TotalPrices(this ShoppingCart cartParam) {
            decimal total = 0;
            if (cartParam.Products != null) {
                foreach (Product? prod in cartParam.Products) {
                    total += prod?.Price ?? 0;
                }
            }
            return total;
        }
    }
}
```

*代码清单 5-28：Models 文件夹中 MyExtensionMethods.cs 文件的内容*

扩展方法定义在与扩展方法所应用类相同的命名空间中的 `static` 类中。在本例中，静态类 `MyExtensionMethods` 位于 `LanguageFeatures.Models` 命名空间中，这意味着它可以包含该命名空间中类的扩展方法。

扩展方法也是静态的，代码清单 5-28 定义了一个名为 `TotalPrices` 的扩展方法。第一个参数前面的 `this` 关键字将 `TotalPrices` 标记为扩展方法。第一个参数告诉 .NET 该扩展方法可以应用于哪个类——在本例中是 `ShoppingCart`。我可以使用 `cartParam` 参数来引用应用了该扩展方法的 `ShoppingCart` 实例。此扩展方法枚举 `ShoppingCart` 中的 `Product` 对象，并返回 `Product.Price` 属性值的总和。

代码清单 5-29 展示了如何在 `Home` 控制器的操作方法中应用扩展方法。

> **注意：** 扩展方法不允许你突破类为方法、字段和属性定义的访问规则。你可以通过使用扩展方法来扩展类的功能，但只能使用你本来就有权访问的类成员。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            ShoppingCart cart
                = new ShoppingCart { Products = Product.GetProducts()};
            decimal cartTotal = cart.TotalPrices();
            return View("Index", new string[] { $"Total: {cartTotal:C2}" });
        }
    }
}
```

*代码清单 5-29：在 Controllers 文件夹的 HomeController.cs 文件中应用扩展方法*

关键语句是这一行：

```csharp
decimal cartTotal = cart.TotalPrices();
```

我在 `ShoppingCart` 对象上调用 `TotalPrices` 方法，就好像它是 `ShoppingCart` 类的一部分一样，尽管它是由完全不同的类定义的扩展方法。如果扩展类在当前类的范围内，.NET 会找到它们，这意味着它们属于同一个命名空间，或者位于某个 `using` 语句引用的命名空间中。

重启 ASP.NET Core 并请求 `http://localhost:5000`，这将在浏览器窗口中产生以下输出：

```
Total: $323.95
```

# 将扩展方法应用于接口

扩展方法也可以应用于接口，这允许我在所有实现该接口的类上调用扩展方法。代码清单 5-30 展示了更新后的 `ShoppingCart` 类，它实现了 `IEnumerable<Product?>` 接口。

```csharp
using System.Collections;
namespace LanguageFeatures.Models {
    public class ShoppingCart : IEnumerable<Product?> {
        public IEnumerable<Product?>? Products { get; set; }
        public IEnumerator<Product?> GetEnumerator() => Products?.GetEnumerator()
            ?? Enumerable.Empty<Product?>().GetEnumerator();
        IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
    }
}
```

*代码清单 5-30：在 Models 文件夹的 ShoppingCart.cs 文件中实现接口*

我现在可以更新扩展方法，使其处理 `IEnumerable<Product?>`，如代码清单 5-31 所示。

```csharp
namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
        public static decimal TotalPrices(this IEnumerable<Product?> products) {
            decimal total = 0;
            foreach (Product? prod in products) {
```

total += prod?.Price ?? 0;

            }

            return total;

        }

    }

}

```

*代码清单 5-31：在 `MyExtensionMethods.cs` 文件中更新扩展方法*

第一个参数类型已更改为 `IEnumerable<Product?>`，这意味着方法体中的 `foreach` 循环直接操作 `Product?` 对象。使用接口的更改意味着我可以计算任何 `IEnumerable<Product?>` 枚举的 `Product` 对象的总价值，这包括 `ShoppingCart` 的实例，也包括 `Product` 对象的数组，如清单 5-32 所示。

```csharp
namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

ShoppingCart cart

= new ShoppingCart { Products = Product.GetProducts()};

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

*清单 5-32 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用扩展方法*

重启 ASP.NET Core 并请求 `http://localhost:5000`，浏览器将产生以下输出，演示无论 `Product` 对象如何收集，我从扩展方法得到的结果都是相同的：

```
Cart Total: $323.95

Array Total: $323.95
```

## 创建过滤扩展方法

关于扩展方法，我想向你展示的最后一点是，它们可以用于过滤对象集合。一个操作于 `IEnumerable<T>` 并返回 `IEnumerable<T>` 的扩展方法，可以使用 `yield` 关键字将选择标准应用于源数据中的项，以生成缩减后的结果集。清单 5-33 演示了这样一个方法，我已将其添加到 `MyExtensionMethods` 类中。

```csharp
namespace LanguageFeatures.Models {

public static class MyExtensionMethods {

public static decimal TotalPrices(this IEnumerable products) {

decimal total = 0;

foreach (Product? prod in products) {

total += prod?.Price ?? 0;

}

return total;

}

public static IEnumerable FilterByPrice(

this IEnumerable productEnum, decimal minimumPrice) {

foreach (Product? prod in productEnum) {

if ((prod?.Price ?? 0) >= minimumPrice) {

yield return prod;

}

}

}

}

}
```

*清单 5-33 在 `Models` 文件夹的 `MyExtensionMethods.cs` 文件中的过滤扩展方法*

这个名为 `FilterByPrice` 的扩展方法接受一个额外的参数，允许我过滤产品，以便 `Price` 属性匹配或超过该参数的 `Product` 对象被返回在结果中。清单 5-34 展示了此方法的使用。

```csharp
namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

ShoppingCart cart

= new ShoppingCart { Products = Product.GetProducts()};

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

*清单 5-34 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用过滤扩展方法*

当我在 `Product` 对象数组上调用 `FilterByPrice` 方法时，只有那些价格超过 20 美元的对象被 `TotalPrices` 方法接收并用于计算总额。如果你运行该应用程序，你将在浏览器窗口中看到以下输出：

```
Total: $358.90
```

## 使用 Lambda 表达式

Lambda 表达式是一个引起很多混淆的特性，很大程度上是因为它们所简化的特性本身也很令人困惑。为了理解正在解决的问题，请考虑我在上一节中定义的 `FilterByPrice` 扩展方法。这个方法是按价格过滤 `Product` 对象编写的，这意味着如果我想按名称过滤，就必须创建第二个方法，如清单 5-35 所示。

```csharp
namespace LanguageFeatures.Models {

public static class MyExtensionMethods {

public static decimal TotalPrices(this IEnumerable products) {

decimal total = 0;

foreach (Product? prod in products) {

total += prod?.Price ?? 0;

}

return total;

}

public static IEnumerable FilterByPrice(

this IEnumerable productEnum, decimal minimumPrice) {

foreach (Product? prod in productEnum) {

if ((prod?.Price ?? 0) >= minimumPrice) {

yield return prod;

}

}

}

public static IEnumerable FilterByName(

this IEnumerable productEnum, char firstLetter) {

foreach (Product? prod in productEnum) {

if (prod?.Name?[0] == firstLetter) {

yield return prod;

}

}

}

}

}
```

*清单 5-35 在 `Models` 文件夹的 `MyExtensionMethods.cs` 文件中添加过滤方法*

清单 5-36 展示了在控制器中应用两个过滤方法以创建两个不同总额的使用方式。

```csharp
namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

ShoppingCart cart

= new ShoppingCart { Products = Product.GetProducts()};

Product[] productArray = {

new Product {Name = "Kayak", Price = 275M},

new Product {Name = "Lifejacket", Price = 48.95M},

## 定义函数

我可以无限重复这个过程，为我感兴趣的每个属性和每个属性组合创建过滤方法。一种更优雅的方法是将处理枚举的代码与选择标准分离开来。C# 通过允许将函数作为对象传递，使这变得容易。清单 5-37 展示了一个单一的扩展方法，它过滤`Product`对象的枚举，但将哪些对象包含在结果中的决定委托给一个单独的函数。

```csharp
namespace LanguageFeatures.Models {
    public static class MyExtensionMethods {
        public static decimal TotalPrices(this IEnumerable<Product?> products) {
            decimal total = 0;
            foreach (Product? prod in products) {
                total += prod?.Price ?? 0;
            }
            return total;
        }

        public static IEnumerable<Product?> FilterByPrice(
            this IEnumerable<Product?> productEnum, decimal minimumPrice) {
            foreach (Product? prod in productEnum) {
                if ((prod?.Price ?? 0) >= minimumPrice) {
                    yield return prod;
                }
            }
        }

        public static IEnumerable<Product?> Filter(
            this IEnumerable<Product?> productEnum,
            Func<Product?, bool> selector) {
            foreach (Product? prod in productEnum) {
                if (selector(prod)) {
                    yield return prod;
                }
            }
        }
    }
}
```

*清单 5-37 在 Models 文件夹的 MyExtensionMethods.cs 文件中创建通用过滤方法*

`Filter`方法的第二个参数是一个接受`Product?`对象并返回`bool`值的函数。`Filter`方法会为每个`Product?`对象调用该函数，如果函数返回`true`，则将该对象包含在结果中。要使用`Filter`方法，我可以指定一个方法或创建一个独立函数，如清单 5-38 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        bool FilterByPrice(Product? p) {
            return (p?.Price ?? 0) >= 20;
        }

        public ViewResult Index() {
            ShoppingCart cart
                = new ShoppingCart { Products = Product.GetProducts()};

            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M},
                new Product {Name = "Soccer ball", Price = 19.50M},
                new Product {Name = "Corner flag", Price = 34.95M}
            };

            Func<Product?, bool> nameFilter = delegate (Product? prod) {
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

*清单 5-38 在 Controllers 文件夹的 HomeController.cs 文件中使用函数过滤对象*

这两种方法都不理想。像`FilterByPrice`这样的方法会使得类定义变得杂乱。创建一个`Func<Product?, bool>`对象可以避免这个问题，但使用的语法笨拙，难以阅读和维护。正是这个问题促使了 lambda 表达式的出现，它允许以更优雅、更具表现力的方式定义函数，如清单 5-39 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        //bool FilterByPrice(Product? p) {
        //    return (p?.Price ?? 0) >= 20;
        //}

        public ViewResult Index() {
            ShoppingCart cart
                = new ShoppingCart { Products = Product.GetProducts()};

            Product[] productArray = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M},
                new Product {Name = "Soccer ball", Price = 19.50M},
                new Product {Name = "Corner flag", Price = 34.95M}
            };

            //Func<Product?, bool> nameFilter = delegate (Product? prod) {
            //    return prod?.Name?[0] == 'S';
            //};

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

*清单 5-39 在 Controllers 文件夹的 HomeController.cs 文件中使用 Lambda 表达式*

lambda 表达式以粗体显示。参数无需指定类型，编译器会自动推断。`=>`字符读作“goes to”，它将参数与 lambda 表达式的结果关联起来。在我的示例中，一个名为`p`的`Product?`参数对应一个`bool`结果，如果第一个表达式中的`Price`属性大于或等于 20，或者第二个表达式中的`Name`属性以*S*开头，则该结果为`true`。这段代码与单独的方法和函数委托的工作方式相同，但更简洁，并且对大多数人来说更容易阅读。

## LAMBDA 表达式的其他形式

我不需要在 lambda 表达式中表达委托的逻辑。我可以轻松地调用一个方法，如下所示：

```
...
prod => EvaluateProduct(prod)
...
```

如果我的委托需要多个参数的 lambda 表达式，我必须将参数括在圆括号中，如下所示：

```
...
(prod, count) => prod.Price > 20 && count > 0
...
```

最后，如果 lambda 表达式中的逻辑需要多个语句，我可以使用花括号（`{}`）并以`return`语句结束，如下所示：

```
...
(prod, count) => {
    // ...multiple code statements...
    return result;
}
...
```

你不必在代码中使用 lambda 表达式，但它们是一种简洁、清晰且易读地表达复杂函数的好方法。我非常喜欢它们，你会在本书中经常看到它们的使用。

## 使用 Lambda 表达式的方法和属性

Lambda 表达式可用于实现构造函数、方法和属性。在 ASP.NET Core 开发中，你经常会遇到包含单个语句的方法，这些语句用于选择要显示的数据和要渲染的视图。在清单 5-40 中，我重写了`Index`操作方法，使其遵循这种常见模式。

```
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            return View(Product.GetProducts().Select(p => p?.Name));
        }
    }
}
```

**Listing 5-40** Creating a Common Action Pattern in the HomeController.cs File in the Controllers Folder

该操作方法从静态方法`Product.GetProducts`获取一个`Product`对象集合，并使用 LINQ 投影`Name`属性的值，然后将这些值作为默认视图的视图模型。如果你运行该应用程序，你将在浏览器窗口中看到以下输出：

```
Kayak
Lifejacket
```

浏览器窗口中还会有一个空列表项，因为`GetProducts`方法在其结果中包含了一个`null`引用，但这对于本章节来说无关紧要。

当构造函数或方法体由单个语句组成时，它可以被重写为 lambda 表达式，如清单 5-41 所示。

```
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View(Product.GetProducts().Select(p => p?.Name));
    }
}
```

**Listing 5-41** A Lambda Action Method in the HomeController.cs File in the Controllers Folder

用于方法的 Lambda 表达式省略了`return`关键字，并使用`=>`（goes to）将方法签名（包括其参数）与其实现关联起来。清单 5-41 中所示的`Index`方法与清单 5-40 中所示的方法工作方式相同，但表达更简洁。相同的基本方法也可用于定义属性。清单 5-42 展示了向`Product`类添加一个使用 lambda 表达式的属性。

```
namespace LanguageFeatures.Models {
    public class Product {
        public string Name { get; set; } = string.Empty;
        public decimal? Price { get; set; }
        public bool NameBeginsWithS => Name?[0] == 'S';
        public static Product?[] GetProducts() {
            Product kayak = new Product {
                Name = "Kayak", Price = 275M
            };
            Product lifejacket = new Product {
                Name = "Lifejacket", Price = 48.95M
            };
            return new Product?[] { kayak, lifejacket, null };
        }
    }
}
```

**Listing 5-42** A Lambda Property in the Product.cs File in the Models Folder

## 使用类型推断和匿名类型

`var`关键字允许你在不显式指定变量类型的情况下定义局部变量，如清单 5-43 所示。这被称为*类型推断*或*隐式类型化*。

```
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var names = new[] { "Kayak", "Lifejacket", "Soccer ball" };
            return View(names);
        }
    }
}
```

**Listing 5-43** Using Type Inference in the HomeController.cs File in the Controllers Folder

这并不是说`names`变量没有类型；相反，我是让编译器从代码中推断类型。编译器检查数组声明并推断出它是一个字符串数组。运行该示例将产生以下输出：

```
Kayak
Lifejacket
Soccer ball
```

## 使用匿名类型

通过结合对象初始化和类型推断，可以创建简单的视图模型对象，这些对象在控制器和视图之间传输数据时非常有用，而无需定义类或结构体，如清单 5-44 所示。

```
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var products = new[] {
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

**清单 5-44** 在 Controllers 文件夹的 HomeController.cs 文件中创建匿名类型

`products`数组中的每个对象都是匿名类型对象。这并不意味着它像 JavaScript 变量那样是动态的，而是指类型定义将由编译器自动创建。强类型仍然被强制执行。例如，只能获取和设置在初始化器中定义的属性。重启 ASP.NET Core 并请求`http://localhost:5000`，将在浏览器窗口中看到以下输出：

```
Kayak
Lifejacket
Soccer ball
Corner flag
```

C#编译器根据初始化器中参数的名称和类型生成类。两个具有相同属性名称和类型且按相同顺序定义的匿名类型对象将被分配给同一个自动生成的类。这意味着`products`数组中的所有对象都具有相同的类型，因为它们定义了相同的属性。

### 提示

我必须使用`var`关键字来定义匿名类型对象的数组，因为类型直到代码编译时才会创建，所以我无法知道要使用的类型名称。匿名类型对象数组中的元素必须定义相同的属性；否则，编译器无法确定数组类型。

为了演示这一点，我更改了清单 5-45 中示例的输出，使其显示类型名称而不是`Name`属性的值。

```
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
```

# 在接口中使用默认实现

C#提供了为接口定义的属性和方法提供默认实现的能力。这看起来可能是一个奇怪的功能，因为接口旨在描述功能而不指定实现，但 C#的这一新增功能使得可以在不破坏现有接口实现的情况下更新接口。

将名为`IProductSelection.cs`的类文件添加到`Models`文件夹，并使用它来定义清单 5-46 中所示的接口。

```csharp
namespace LanguageFeatures.Models {
    public interface IProductSelection {
        IEnumerable<Product>? Products { get; }
    }
}
```

清单 5-46：Models 文件夹中 `IProductSelection.cs` 文件的内容

更新`ShoppingCart`类以实现新接口，如清单 5-47 所示。

```csharp
namespace LanguageFeatures.Models {
    public class ShoppingCart : IProductSelection {
        private List<Product> products = new();
        public ShoppingCart(params Product[] prods) {
            products.AddRange(prods);
        }
        public IEnumerable<Product>? Products { get => products; }
    }
}
```

清单 5-47：在 `ShoppingCart.cs` 文件中实现接口

清单 5-48 更新了`Home`控制器，使其使用`ShoppingCart`类。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            IProductSelection cart = new ShoppingCart(
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M },
                new Product { Name = "Soccer ball", Price = 19.50M },
                new Product { Name = "Corner flag", Price = 34.95M }
            );
            return View(cart.Products?.Select(p => p.Name));
        }
    }
}
```

清单 5-48：在 `HomeController.cs` 文件中使用接口

这是接口的常见用法，如果重启 ASP.NET Core 并请求`http://localhost:5000`，将在浏览器中看到以下输出：

```
Kayak
Lifejacket
Soccer ball
Corner flag
```

如果我想向接口添加新功能，必须找到并更新所有实现它的类，这可能很困难，尤其是当接口被其他开发团队在他们的项目中使用时。这时就可以使用默认实现功能，允许向接口添加新功能，如清单 5-49 所示。

```csharp
namespace LanguageFeatures.Models {
    public interface IProductSelection {
        IEnumerable<Product>? Products { get; }
        IEnumerable<string>? Names => Products?.Select(p => p.Name);
    }
}
```

清单 5-49：在 `IProductSelection.cs` 文件中添加功能

该清单定义了一个`Names`属性并提供了默认实现，这意味着`IProductSelection`接口的使用者即使实现类没有定义它，也可以使用`Names`属性，如清单 5-50 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            IProductSelection cart = new ShoppingCart(
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M },
                new Product { Name = "Soccer ball", Price = 19.50M },
                new Product { Name = "Corner flag", Price = 34.95M }
            );
            return View(cart.Names);
        }
    }
}
```

清单 5-50：在 `HomeController.cs` 文件中使用默认实现

`ShoppingCart`类没有被修改，但`Index`方法可以使用`Names`属性的默认实现。重启 ASP.NET Core 并请求`http://localhost:5000`，将在浏览器中看到以下输出：

```
Kayak
Lifejacket
Soccer ball
Corner flag
```

# 使用异步方法

异步方法在后台执行工作，并在完成时通知您，允许您的代码在后台工作执行期间处理其他事务。异步方法是消除代码瓶颈的重要工具，并允许应用程序利用多个处理器和处理器核心并行执行工作。在 ASP.NET Core 中，异步方法可以通过允许服务器在请求调度和执行方式上具有更大的灵活性来提高应用程序的整体性能。两个 C#关键字——`async`和`await`——用于异步执行工作。

## 直接处理任务

C#和.NET 对异步方法有出色的支持，但代码往往冗长，不熟悉并行编程的开发人员常常被不寻常的语法所困扰。为了创建一个示例，将名为`MyAsyncMethods.cs`的类文件添加到`Models`文件夹，并添加清单 5-51 中所示的代码。

```csharp
namespace LanguageFeatures.Models {
    public class MyAsyncMethods {
        public static Task<long> GetPageLength() {
            HttpClient client = new HttpClient();
            var httpTask = client.GetAsync("http://apress.com");
            return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => {
                return antecedent.Result.Content.Headers.ContentLength;
            });
        }
    }
}
```

# 异步编程基础

*列表 5-51*
*Models 文件夹中 MyAsyncMethods.cs 文件的内容*

该方法使用 `System.Net.Http.HttpClient` 对象请求 Apress 主页的内容并返回其长度。.NET 将异步执行的工作表示为 `Task`。`Task` 对象根据后台工作产生的结果进行强类型化。因此，当我调用 `HttpClient.GetAsync` 方法时，返回的是一个 `Task<HttpResponseMessage>`。这告诉我请求将在后台执行，并且请求的结果将是一个 `HttpResponseMessage` 对象。

> **提示**
> 当我使用像 *后台* 这样的词时，我跳过了许多细节，只突出对 ASP.NET Core 世界至关重要的关键点。.NET 对异步方法和并行编程的支持非常出色，如果你想创建能够充分利用多核和多处理器硬件的高性能应用程序，我鼓励你进一步学习相关知识。在本书介绍不同功能的过程中，你将看到 ASP.NET Core 如何简化异步 Web 应用程序的创建。

大多数程序员感到困惑的部分是 *延续*，这是一种机制，用于指定任务完成时你想要执行的操作。在示例中，我使用了 `ContinueWith` 方法来处理从 `HttpClient.GetAsync` 方法获得的 `HttpResponseMessage` 对象，通过一个 lambda 表达式返回包含从 Apress Web 服务器获取的内容长度的属性值。以下是延续代码：

```csharp
return httpTask.ContinueWith((Task antecedent) => {
    return antecedent.Result.Content.Headers.ContentLength;
});
```

请注意，我使用了两次 `return` 关键字。这正是容易引起混淆的地方。第一次使用 `return` 关键字指定我返回一个 `Task<HttpResponseMessage>` 对象，当任务完成时，它将 `return` `ContentLength` 标头的长度。`ContentLength` 标头返回一个 `long?` 结果（可空的长整型值），这意味着我的 `GetPageLength` 方法的结果是 `Task<long?>`，如下所示：

```csharp
public static Task GetPageLength() {
    // ...
}
```

如果这让你感到困惑，请不要担心——你并非唯一感到困惑的人。正是因为这个原因，微软向 C# 添加了关键字来简化异步方法。

## 应用 async 和 await 关键字

微软向 C# 引入了两个关键字，用于简化使用像 `HttpClient.GetAsync` 这样的异步方法。这两个关键字是 `async` 和 `await`，你可以在列表 5-52 中看到我如何使用它们来简化示例方法。

```csharp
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

*列表 5-52*
*在 Models 文件夹的 MyAsyncMethods.cs 文件中使用 async 和 await 关键字*

我在调用异步方法时使用了 `await` 关键字。这告诉 C# 编译器，我希望等待 `GetAsync` 方法返回的 `Task` 结果，然后继续执行同一方法中的其他语句。应用 `await` 关键字意味着我可以将 `GetAsync` 方法的结果视为常规方法，并直接将返回的 `HttpResponseMessage` 对象赋值给一个变量。更棒的是，我可以正常使用 `return` 关键字从另一个方法产生结果——在本例中，是 `ContentLength` 属性的值。这是一种更自然的技术，意味着我不必担心 `ContinueWith` 方法和多次使用 `return` 关键字。

当你使用 `await` 关键字时，还必须像示例中那样在方法签名中添加 `async` 关键字。方法的结果类型不会改变——我的示例 `GetPageLength` 方法仍然返回 `Task<long?>`。这是因为 `await` 和 `async` 是通过一些巧妙的编译器技巧实现的，它们允许更自然的语法，但不会改变应用它们的方法内部的实际操作。调用我的 `GetPageLength` 方法的人仍然需要处理 `Task<long?>` 结果，因为仍然有一个后台操作产生一个可空的 long 值——当然，该程序员也可以选择使用 `await` 和 `async` 关键字。

这种模式延续到控制器中，使得编写异步操作方法变得容易，如列表 5-53 所示。

> **注意**
> 你也可以在 lambda 表达式中使用 `async` 和 `await` 关键字，我将在后续章节中演示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public async Task Index() {
            long? length = await MyAsyncMethods.GetPageLength();
            return View(new string[] { $"Length: {length}" });
        }
    }
}
```

*列表 5-53*
*Controllers 文件夹中 HomeController.cs 文件中的异步操作方法*

我将 `Index` 操作方法的结果类型更改为 `Task<ViewResult>`，这声明了该操作方法将返回一个 `Task`，当任务完成时，它将生成一个 `ViewResult` 对象，该对象提供应渲染的视图及其所需数据的详细信息。我在方法定义中添加了 `async` 关键字，这允许我在调用 `MyAsyncMethods.GetPathLength` 方法时使用 `await` 关键字。.NET 负责处理延续，结果是易于编写、易于阅读和易于维护的异步代码。重新启动 ASP.NET Core 并请求 `http://localhost:5000`，你将看到类似于以下的输出（但由于 Apress 网站内容经常变化，长度可能不同）：

```
Length: 26973
```

## 使用异步可枚举

异步可枚举描述了一个随时间生成的值序列。为了演示此功能解决的问题，列表 5-54 向 `MyAsyncMethods` 类添加了一个方法。

```csharp
namespace LanguageFeatures.Models {
    public class MyAsyncMethods {
        public async static Task GetPageLength() {
            HttpClient client = new HttpClient();
            var httpMessage = await client.GetAsync("http://apress.com");
            return httpMessage.Content.Headers.ContentLength;
        }

        public static async Task<List<long>> GetPageLengths(List<string> output, params string[] urls) {
            List<long> results = new List<long>();
            HttpClient client = new HttpClient();
            foreach (string url in urls) {
                output.Add($"Started request for {url}");
                var httpMessage = await client.GetAsync($"http://{url}");
                results.Add(httpMessage.Content.Headers.ContentLength);
                output.Add($"Completed request for {url}");
            }
            return results;
        }
    }
}
```

## 列表 5-54
在 `Models` 文件夹的 `MyAsyncMethods.cs` 文件中添加方法

`GetPageLengths` 方法向一系列网站发出 HTTP 请求并获取其长度。这些请求是异步执行的，但无法在结果到达时将其反馈给方法的调用者。相反，该方法会等待所有请求完成，然后一次性返回所有结果。除了将要请求的 URL 之外，该方法还接受一个 `List<string>` 参数，我向其中添加消息以突出代码的工作方式。清单 5-55 更新了 `Home` 控制器的 `Index` 操作方法，以使用新方法。

```csharp
namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public async Task Index() {

List output = new List();

foreach (long? len in await MyAsyncMethods.GetPageLengths(output,

"apress.com", "microsoft.com", "amazon.com")) {

output.Add($"Page length: { len}");

}

return View(output);

}

}

}
```

**Listing 5-55**
Using the New Method in the `HomeController.cs` File in the `Controllers` Folder

操作方法枚举由 `GetPageLengths` 方法生成的序列，并将每个结果添加到 `List<string>` 对象中，该对象生成一系列有序的消息，展示了处理结果的 `Index` 方法中的 `foreach` 循环与生成结果的 `GetPageLengths` 方法中的 `foreach` 循环之间的交互。重启 ASP.NET Core 并请求 `http://localhost:5000`，您将在浏览器中看到以下输出（可能需要几秒钟才能出现，并且页面长度可能不同）：

```
Started request for apress.com
Completed request for apress.com
Started request for microsoft.com
Completed request for microsoft.com
Started request for amazon.com
Completed request for amazon.com
Page length: 26973
Page length: 199526
Page length: 357777
```

您可以看到，`Index` 操作方法直到所有 HTTP 请求完成后才收到结果。这是异步可枚举特性解决的问题，如清单 5-56 所示。

```csharp
namespace LanguageFeatures.Models {

public class MyAsyncMethods {

public async static Task GetPageLength() {

HttpClient client = new HttpClient();

var httpMessage = await client.GetAsync("http://apress.com");

return httpMessage.Content.Headers.ContentLength;

}

public static async IAsyncEnumerable

GetPageLengths(List output, params string[] urls) {

HttpClient client = new HttpClient();

foreach (string url in urls) {

output.Add($"Started request for {url}");

var httpMessage = await client.GetAsync($"http://{url}");

output.Add($"Completed request for {url}");

yield return httpMessage.Content.Headers.ContentLength;

}

}

}

}
```

**Listing 5-56**
Using an Asynchronous Enumerable in the `MyAsyncMethods.cs` File in the `Models` Folder

方法的结果是 `IAsyncEnumerable<long?>`，表示一个可为空的 long 值的异步序列。此结果类型在.NET Core 中具有特殊支持，并与标准的 `yield return` 语句配合使用，否则这是不可能的，因为异步方法的结果约束与 `yield` 关键字冲突。清单 5-57 更新了控制器以使用修改后的方法。

```csharp
namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public async Task Index() {

List output = new List();

await foreach (long? len in MyAsyncMethods.GetPageLengths(output,

"apress.com", "microsoft.com", "amazon.com")) {

output.Add($"Page length: { len}");

}

return View(output);

}

}

}
```

**Listing 5-57**
Using an Asynchronous Enumerable in the `HomeController.cs` File in the `Controllers` Folder

区别在于 `await` 关键字应用于 `foreach` 关键字之前，而不是在调用 `async` 方法之前。重启 ASP.NET Core 并请求 `http://localhost:5000`；一旦 HTTP 请求完成，您将看到响应消息的顺序发生了变化，如下所示：

```
Started request for apress.com
Completed request for apress.com
Page length: 26973
Started request for microsoft.com
Completed request for microsoft.com
Page length: 199528
Started request for amazon.com
Completed request for amazon.com
Page length: 441398
```

控制器在序列中生成下一个结果时立即接收它。正如我在第 19 章中解释的，ASP.NET Core 对在 Web 服务中使用 `IAsyncEnumerable<T>` 结果有特殊支持，允许在生成序列中的值时序列化数据值。

### 获取名称

在 Web 应用程序开发中，有许多任务需要引用参数、变量、方法或类的名称。常见的例子包括在抛出异常或在处理用户输入时创建验证错误。传统方法是使用硬编码名称的字符串值，如清单 5-58 所示。

```csharp
namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public ViewResult Index() {

var products = new[] {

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

**Listing 5-58**
Hard-Coding a Name in the `HomeController.cs` File in the `Controllers` Folder

对 LINQ `Select` 方法的调用生成一个字符串序列，每个字符串都包含对 `Name` 和 `Price` 属性的硬编码引用。重启 ASP.NET Core 并请求 `http://localhost:5000`，您将在浏览器窗口中看到以下输出：

```
Name: Kayak, Price: 275
Name: Lifejacket, Price: 48.95
Name: Soccer ball, Price: 19.50
Name: Corner flag, Price: 34.95
```

这种方法容易出错，要么是因为名称拼写错误，要么是因为代码被重构而字符串中的名称没有正确更新。C#支持`nameof`表达式，其中编译器负责生成名称字符串，如清单 5-59 所示。

```csharp
namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            var products = new[] {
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

**清单 5-59：在 Controllers 文件夹的 HomeController.cs 文件中使用 nameof 表达式**

编译器处理诸如`p.Name`之类的引用，以便只有最后一部分包含在字符串中，产生与先前示例相同的输出。`nameof`表达式具有 IntelliSense 支持，因此系统会提示您选择引用，并且在重构代码时表达式将正确更新。由于编译器负责处理`nameof`，使用无效引用会导致编译器错误，从而防止不正确或过时的引用逃过检查。

## 总结

在本章中，我向您概述了有效的 ASP.NET Core 程序员需要了解的关键 C#语言特性。C#是一种足够灵活的语言，通常有多种方法可以解决任何问题，但这些是您在 Web 应用程序开发中最常遇到的功能，并且您将在本书的示例中反复看到它们。在下一章中，我将解释如何为 ASP.NET Core 设置单元测试项目。

# 6. 测试 ASP.NET Core 应用程序

## 本章内容

本章将演示如何对 ASP.NET Core 应用程序进行单元测试。单元测试是一种将各个组件与应用程序的其他部分隔离，从而对其行为进行彻底验证的测试形式。ASP.NET Core 的设计使其易于创建单元测试，并支持多种单元测试框架。我将展示如何设置单元测试项目，并描述编写和运行测试的过程。表 6-1 对本章进行了总结。

## 决定是否进行单元测试

能够轻松执行单元测试是使用 ASP.NET Core 的优势之一，但这并非适合所有人，我也不打算假装并非如此。

我喜欢单元测试，并在自己的项目中使用它，但并非所有项目都使用，也不像你想象的那样始终如一。我倾向于为那些我知道编写起来会很困难、并且很可能成为部署中错误来源的特性和功能编写单元测试。在这些情况下，单元测试有助于我理清如何最好地实现所需功能的思路。我发现，仅仅思考需要测试什么，就能帮助我产生关于潜在问题的想法，而这还是在开始处理实际错误和缺陷之前。

话虽如此，单元测试是一种工具，而非一种信仰，只有你自己知道需要多少测试。如果你觉得单元测试没有用，或者你有更适合自己的不同方法，那么不要仅仅因为它很流行就觉得需要进行单元测试。（然而，如果你*没有*更好的方法，并且根本不进行任何测试，那么你可能是在让用户发现你的错误，这通常并不理想。你*不必*进行单元测试，但你真的应该考虑进行*某种*类型的*一些*测试。）

如果你以前从未接触过单元测试，那么我鼓励你尝试一下，看看它是如何工作的。如果你不喜欢单元测试，那么可以跳过本章，直接进入第 7 章，在那里我将开始构建一个更真实的 ASP.NET Core 应用程序。

## 表 6-1：章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建单元测试项目 | 使用 `dotnet new` 命令和你偏好的测试框架的项目模板。 | 8 |
| 创建 XUnit 测试 | 创建一个类，其方法使用 `Fact` 属性进行修饰，并使用 `Assert` 类检查测试结果。 | 10 |
| 运行单元测试 | 使用 Visual Studio 或 Visual Studio Code 的测试运行器，或使用 `dotnet test` 命令。 | 12 |
| 隔离组件进行测试 | 为被测组件所需的对象创建模拟实现。 | 13–20 |

### 本章准备工作

为准备本章内容，我需要创建一个简单的 ASP.NET Core 项目。使用 Windows 开始菜单打开一个新的 PowerShell 命令提示符，导航到一个方便的位置，然后运行清单 6-1 中所示的命令。

> **提示**
> 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```shell
dotnet new globaljson --sdk-version 6.0.100 --output Testing/SimpleApp
dotnet new web --no-https --output Testing/SimpleApp --framework net6.0
dotnet new sln -o Testing
dotnet sln Testing add Testing/SimpleApp
```

**清单 6-1：** 创建示例项目

这些命令使用 `web` 模板创建了一个名为 `SimpleApp` 的新项目，该模板包含 ASP.NET Core 应用程序的最小配置。项目文件夹包含在一个同样名为 `Testing` 的解决方案文件夹中。

### 打开项目

如果你使用的是 Visual Studio，请选择 `文件 ➤ 打开 ➤ 项目/解决方案`，选择 `Testing` 文件夹中的 `Testing.sln` 文件，然后点击 `打开` 按钮以打开解决方案文件及其引用的项目。如果你使用的是 Visual Studio Code，请选择 `文件 ➤ 打开文件夹`，导航到 `Testing` 文件夹，然后点击 `选择文件夹` 按钮。

### 选择 HTTP 端口

通过编辑 `Properties` 文件夹中的 `launchSettings.json` 文件来设置 ASP.NET Core 接收 HTTP 请求的端口，如清单 6-2 所示。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "SimpleApp": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

**清单 6-2：** 在 `Properties` 文件夹的 `launchSettings.json` 文件中设置 HTTP 端口

### 启用 MVC 框架

正如我在第 1 章中解释的那样，ASP.NET Core 支持不同的应用程序框架，但本章我将继续使用 MVC 框架。我将在第 7 章开始构建的 SportsStore 应用程序中介绍其他框架，但目前，MVC 框架为我提供了一个基础，用于演示如何执行单元测试，这与之前的示例类似。将清单 6-3 中所示的语句添加到 `SimpleApp` 文件夹的 `Program.cs` 文件中。

```csharp
var builder = WebApplication.CreateBuilder(args);
```

builder.Services.AddControllersWithViews();

var app = builder.Build();

//app.MapGet("/", () => "Hello World!");

app.MapDefaultControllerRoute();

app.Run();

```

**清单 6-3：** 在 `SimpleApp` 文件夹的 `Program.cs` 文件中启用 MVC 框架

## 创建应用程序组件

现在 MVC 框架已设置完毕，我可以添加将用于运行测试的应用程序组件了。

### 创建数据模型

我首先创建了一个简单的模型类，以便有一些数据可以处理。我添加了一个名为 `Models` 的文件夹，并在其中创建了一个名为 `Product.cs` 的类文件，用于定义清单 6-4 中所示的类。

```csharp
namespace SimpleApp.Models {

    public class Product {

        public string Name { get; set; } = string.Empty;

        public decimal? Price { get; set; }

        public static Product[] GetProducts() {

            Product kayak = new Product {

                Name = "Kayak", Price = 275M

            };

            Product lifejacket = new Product {

                Name = "Lifejacket", Price = 48.95M

            };

            return new Product[] { kayak, lifejacket };

        }

    }

}
```

**清单 6-4：** `SimpleApp/Models` 文件夹中 `Product.cs` 文件的内容

`Product` 类定义了 `Name` 和 `Price` 属性，并且有一个名为 `GetProducts` 的 `static` 方法，该方法返回一个 `Products` 数组。

### 创建控制器和视图

对于本章中的示例，我使用一个简单的控制器类来演示不同的语言特性。我创建了一个 `Controllers` 文件夹，并向其中添加了一个名为 `HomeController.cs` 的类文件，其内容如清单 6-5 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using SimpleApp.Models;

namespace SimpleApp.Controllers {

    public class HomeController : Controller {

        public ViewResult Index() {

            return View(Product.GetProducts());

        }

    }

}
```

**清单 6-5：** `SimpleApp/Controllers` 文件夹中 `HomeController.cs` 文件的内容

## `Index` 操作方法

`Index` 操作方法指示 ASP.NET Core 渲染默认视图，并向其提供从静态 `Product.GetProducts` 方法获取的 `Product` 对象。为了创建该操作方法的视图，我添加了一个 `Views/Home` 文件夹（先创建 `Views` 文件夹，再在其中添加 `Home` 文件夹），并添加了一个名为 `Index.cshtml` 的 Razor 视图，其内容如代码清单 6-6 所示。

```html
@using SimpleApp.Models

@model IEnumerable

@{ Layout = null; }

Simple App

@foreach (Product p in Model ?? Enumerable.Empty()) {

Name: @p.Name, Price: @p.Price

}
```

**代码清单 6-6：** `SimpleApp/Views/Home` 文件夹中 `Index.cshtml` 文件的内容

## 运行示例应用程序

在 `SimpleApp` 文件夹中运行代码清单 6-7 所示的命令，启动 ASP.NET Core。

```bash
dotnet run
```

**代码清单 6-7：** 运行示例应用程序

请求 `http://localhost:5000`，你将看到如图 6-1 所示的输出。

![img/338050_9_En_6_Fig1_HTML.jpg](img/338050_9_En_6_Fig1_HTML.jpg)

**图 6-1：** 运行示例应用程序

## 创建单元测试项目

对于 ASP.NET Core 应用程序，通常需要创建一个单独的 Visual Studio 项目来存放单元测试，每个测试在 C# 类中定义为一个方法。使用单独的项目意味着你可以部署应用程序而无需同时部署测试。.NET Core SDK 包含了使用三种流行测试工具的单元测试项目模板，如表 6-2 所述。

**表 6-2：** 单元测试项目工具

| 名称 | 描述 |
| --- | --- |
| `mstest` | 此模板创建一个为 MS Test 框架配置的项目，该框架由微软开发。 |
| `nunit` | 此模板创建一个为 NUnit 框架配置的项目。 |
| `xunit` | 此模板创建一个为 XUnit 框架配置的项目。 |

这些测试框架的功能集大致相同，区别仅在于它们的实现方式以及如何集成到第三方测试环境中。如果你没有既定的偏好，我建议从 XUnit 开始，主要是因为我觉得这个测试框架最容易使用。

按照惯例，单元测试项目命名为 `<ApplicationName>.Tests`。在 `Testing` 文件夹中运行代码清单 6-8 所示的命令，创建名为 `SimpleApp.Tests` 的 XUnit 测试项目，将其添加到解决方案文件中，并在项目之间创建引用，以便单元测试可以应用于 `SimpleApp` 项目中定义的类。

```bash
dotnet new xunit -o SimpleApp.Tests --framework net6.0

dotnet sln add SimpleApp.Tests

dotnet add SimpleApp.Tests reference SimpleApp
```

**代码清单 6-8：** 创建单元测试项目

如果你使用的是 Visual Studio，系统会提示你重新加载解决方案，这将导致新的单元测试项目与现有项目一起显示在解决方案资源管理器中。你可能会发现 Visual Studio Code 无法构建新项目。如果发生这种情况，请选择“终端” ➤ “配置默认生成任务”，从列表中选择“build”，如果出现提示，请从环境列表中选择“.NET Core”。

### 删除默认测试类

项目模板会向测试项目添加一个 C# 类文件，这会影响后续示例的结果。使用解决方案资源管理器或文件资源管理器窗格从 `SimpleApp.Tests` 文件夹中删除 `UnitTest1.cs` 文件，或者在 `Testing` 文件夹中运行代码清单 6-9 所示的命令。

```powershell
Remove-Item SimpleApp.Tests/UnitTest1.cs
```

**代码清单 6-9：** 删除默认测试类文件

## 编写和运行单元测试

现在所有准备工作都已完成，我可以编写一些测试了。首先，我在 `SimpleApp.Tests` 项目中添加了一个名为 `ProductTests.cs` 的类文件，并用它来定义代码清单 6-10 中所示的类。这是一个简单的类，但它包含了开始单元测试所需的一切。

**注意：** `CanChangeProductPrice` 方法包含一个故意引入的错误，我将在本节后面解决它。

```csharp
using SimpleApp.Models;

using Xunit;

namespace SimpleApp.Tests {

public class ProductTests {

[Fact]

public void CanChangeProductName() {

// 准备

var p = new Product { Name = "Test", Price = 100M };

// 操作

p.Name = "New Name";

// 断言

Assert.Equal("New Name", p.Name);

}

[Fact]

public void CanChangeProductPrice() {

// 准备

var p = new Product { Name = "Test", Price = 100M };

// 操作

p.Price = 200M;

// 断言

Assert.Equal(100M, p.Price);

}

}

}
```

# 代码清单 6-10

`SimpleApp.Tests` 文件夹中 `ProductTests.cs` 文件的内容

```
// 代码内容
```

`ProductTests` 类中有两个单元测试，每个测试都测试了 `SimpleApp` 项目中 `Product` 模型类的一个行为。一个测试项目可以包含许多类，每个类又可以包含许多单元测试。按照惯例，测试方法的名称描述了测试的内容，而类的名称描述了被测试的对象。这使得在项目中组织测试以及通过 Visual Studio 运行测试时理解所有测试的结果变得更加容易。名称 `ProductTests` 表示该类包含针对 `Product` 类的测试，而方法名称表示它们测试了更改 `Product` 对象名称和价格的能力。

`Fact` 属性应用于每个方法，以表明它是一个测试。在方法体内，单元测试遵循一种称为*准备、操作、断言*（A/A/A）的模式。*准备*指的是设置测试条件，*操作*指的是执行测试，*断言*指的是验证结果是否符合预期。这些测试的准备和操作部分是常规的 C# 代码，但断言部分由 xUnit.net 处理，它提供了一个名为 `Assert` 的类，其方法用于检查操作的结果是否符合预期。

**提示：** `Fact` 属性和 `Assert` 类定义在 `Xunit` 命名空间中，每个测试类中都必须有 `using` 语句。

`Assert` 类的方法是静态的，用于在预期结果和实际结果之间执行不同类型的比较。表 6-3 显示了常用的 `Assert` 方法。

### 表 6-3 常用的 xUnit.net Assert 方法

| 名称 | 描述 |
| --- | --- |
| `Equal(expected, result)` | 此方法断言结果等于预期结果。此方法有多个重载版本，用于比较不同类型和比较集合。还有一个版本接受一个额外的参数，该参数是一个实现 `IEqualityComparer<T>` 接口的对象，用于比较对象。 |
| `NotEqual(expected, result)` | 此方法断言结果不等于预期结果。 |
| `True(result)` | 此方法断言结果为 `true`。 |
| `False(result)` | 此方法断言结果为 `false`。 |
| `IsType(expected, result)` | 此方法断言结果是特定类型。 |
| `IsNotType(expected, result)` | 此方法断言结果不是特定类型。 |
| `IsNull(result)` | 此方法断言结果为 `null`。 |
| `IsNotNull(result)` | 此方法断言结果不为 `null`。 |
| `InRange(result, low, high)` | 此方法断言结果介于 `low` 和 `high` 之间。 |
| `NotInRange(result, low, high)` | 此方法断言结果不在 `low` 和 `high` 之间。 |
| `Throws(exception, expression)` | 该方法断言指定的表达式会抛出特定类型的异常。 |

每个 `Assert` 方法都允许进行不同类型的比较，如果结果不符合预期，则会抛出异常。该异常用于指示测试失败。在清单 6-10 的测试中，我使用了 `Equal` 方法来确定属性的值是否已正确更改。

```
...

Assert.Equal("New Name", p.Name);

...
```

## 使用 Visual Studio 测试资源管理器运行测试

Visual Studio 支持通过“测试资源管理器”窗口查找和运行单元测试，该窗口可通过“测试” ➤ “测试资源管理器”菜单打开，如图 6-2 所示。

![图 6-2 Visual Studio 测试资源管理器](img/338050_9_En_6_Fig2_HTML.jpg)

**提示：** 如果在测试资源管理器窗口中看不到单元测试，请生成解决方案。编译会触发发现单元测试的过程。

通过单击测试资源管理器窗口中的“全部运行”按钮（该按钮显示两个箭头，是窗口顶部行中的第一个按钮）来运行测试。如前所述，`CanChangeProductPrice` 测试包含一个导致测试失败的错误，这在图中显示的测试结果中清晰可见。

## 使用 Visual Studio Code 运行测试

Visual Studio Code 可以检测测试，并允许使用代码镜头功能运行测试，该功能在编辑器中显示代码功能的详细信息。要运行 `ProductTests` 类中的所有测试，请在单元测试类打开时单击代码编辑器中的“全部运行”，如图 6-3 所示。

![图 6-3 使用 Visual Studio Code 代码镜头功能运行测试](img/338050_9_En_6_Fig3_HTML.jpg)

**提示：** 如果看不到代码镜头测试功能，请在 Visual Studio Code 中关闭并重新打开 `Testing` 文件夹。

Visual Studio Code 使用我将在下一节中描述的命令行工具运行测试，结果将以文本形式显示在终端窗口中。

## 从命令行运行测试

要运行项目中的测试，请在 `Testing` 文件夹中运行清单 6-11 中所示的命令。

```
dotnet test
```

### 清单 6-11 运行单元测试

测试被发现并执行，产生以下结果，其中显示了我之前故意引入的错误：

```
Test run for C:\Testing\SimpleApp.Tests\bin\Debug\net6.0\SimpleApp.Tests.dll (.NETCoreApp,Version=v6.0)

Microsoft (R) Test Execution Command Line Tool Version 17.0.0

Copyright (c) Microsoft Corporation.  All rights reserved.

Starting test execution, please wait...

A total of 1 test files matched the specified pattern.

[xUnit.net 00:00:00.85]     SimpleApp.Tests.ProductTests.CanChangeProductPrice [FAIL]

Failed SimpleApp.Tests.ProductTests.CanChangeProductPrice [5 ms]

Error Message:

Assert.Equal() Failure

Expected: 100

Actual:   200

Stack Trace:

at SimpleApp.Tests.ProductTests.CanChangeProductPrice() in C:\Testing\SimpleApp.Tests\ProductTests.cs:line 31

Failed!  - Failed:     1, Passed:     1, Skipped:     0, Total:     2, Duration: 50 ms - SimpleApp.Tests.dll (net6.0)
```

## 修正单元测试

单元测试的问题在于 `Assert.Equal` 方法的参数，它将测试结果与原始的 `Price` 属性值进行比较，而不是与更改后的值进行比较。清单 6-12 修正了这个问题。

**提示：** 当测试失败时，在检查目标组件之前，最好先检查测试的准确性，特别是当测试是新的或最近被修改过时。

```
using SimpleApp.Models;
using Xunit;

namespace SimpleApp.Tests {
    public class ProductTests {
        [Fact]
        public void CanChangeProductName() {
            // Arrange
            var p = new Product { Name = "Test", Price = 100M };
            // Act
            p.Name = "New Name";
            //Assert
            Assert.Equal("New Name", p.Name);
        }

        [Fact]
        public void CanChangeProductPrice() {
            // Arrange
            var p = new Product { Name = "Test", Price = 100M };
            // Act
            p.Price = 200M;
            //Assert
            Assert.Equal(200M, p.Price);
        }
    }
}
```

### 清单 6-12 在 `SimpleApp.Tests` 文件夹的 `ProductTests.cs` 文件中修正测试

再次运行测试，您将看到它们全部通过。如果您使用的是 Visual Studio，可以单击“运行失败的测试”按钮，该按钮将仅执行失败的测试，如图 6-4 所示。

![](img/338050_9_En_6_Fig4_HTML.jpg)

图 6-4 仅运行失败的测试

## 为单元测试隔离组件

为像 `Product` 这样的模型类编写单元测试很容易。`Product` 类不仅简单，而且是自包含的，这意味着当我对 `Product` 对象执行操作时，我可以确信我正在测试 `Product` 类提供的功能。

对于 ASP.NET Core 应用程序中的其他组件，情况更为复杂，因为它们之间存在依赖关系。我接下来定义的一组测试将对控制器进行操作，检查在控制器和视图之间传递的 `Product` 对象序列。

当比较从自定义类实例化的对象时，您需要使用 xUnit.net 的 `Assert.Equal` 方法，该方法接受一个实现 `IEqualityComparer<T>` 接口的参数，以便可以比较对象。我的第一步是向单元测试项目添加一个名为 `Comparer.cs` 的类文件，并使用它来定义清单 6-13 中所示的辅助类。

```csharp
using System;
using System.Collections.Generic;

namespace SimpleApp.Tests {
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

        public bool Equals(T? x, T? y) {
            return comparisonFunction(x, y);
        }

        public int GetHashCode(T obj) {
            return obj?.GetHashCode() ?? 0;
        }
    }
}
```

清单 6-13 SimpleApp.Tests 文件夹中 Comparer.cs 文件的内容

这些类将允许我使用 lambda 表达式创建 `IEqualityComparer<T>` 对象，而不必为每种想要进行的比较定义一个新类。这不是必需的，但它将简化我的单元测试类中的代码，并使它们更易于阅读和维护。

现在我可以轻松地进行比较了，我可以说明应用程序中组件之间依赖关系的问题。我向 `SimpleApp.Tests` 文件夹添加了一个名为 `HomeControllerTests.cs` 的新类，并使用它来定义清单 6-14 中所示的单元测试。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using SimpleApp.Controllers;
using SimpleApp.Models;
using Xunit;

namespace SimpleApp.Tests {
    public class HomeControllerTests {
        [Fact]
        public void IndexActionModelIsComplete() {
            // Arrange
            var controller = new HomeController();
            Product[] products = new Product[] {
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M}
            };

            // Act
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;

            // Assert
            Assert.Equal(products, model,
                Comparer.Get((p1, p2) => p1?.Name == p2?.Name
                    && p1?.Price == p2?.Price));
        }
    }
}
```

清单 6-14 SimpleApp.Tests 文件夹中的 HomeControllerTests.cs 文件

单元测试创建了一个 `Product` 对象数组，并检查它们是否与 `Index` 操作方法作为视图模型提供的对象一致。（暂时忽略测试的“执行”部分；我将在第 21 章和第 22 章中解释 `ViewResult` 类。目前，只需知道我正在获取 `Index` 操作方法返回的模型数据即可。）

测试通过了，但这并不是一个有用的结果，因为我正在测试的 `Product` 数据来自硬编码的 `Product` 类对象。例如，当存在两个以上的 `Product` 对象时，或者第一个对象的 `Price` 属性包含小数时，我无法编写测试来确保控制器的行为正确。总体效果是，我仅针对特定的硬编码对象测试了 `HomeController` 和 `Product` 类的组合行为。

单元测试在针对应用程序的小部分（例如单个方法或类）时最为有效。我需要的是将 `Home` 控制器与应用程序的其余部分隔离开来，以便限制测试范围，并排除存储库可能带来的任何影响。

## 隔离组件

隔离组件的关键在于使用 C# 接口。为了将控制器与存储库分离，我在 `Models` 文件夹中添加了一个名为 `IDataSource.cs` 的新类文件，并使用它来定义清单 6-15 中所示的接口。

```csharp
namespace SimpleApp.Models {
    public interface IDataSource {
        IEnumerable<Product> Products { get; }
    }
}
```

清单 6-15 `SimpleApp/Models` 文件夹中 `IDataSource.cs` 文件的内容

在清单 6-16 中，我从 `Product` 类中移除了静态方法，并创建了一个实现 `IDataSource` 接口的新类。

```csharp
namespace SimpleApp.Models {
    public class Product {
        public string Name { get; set; } = string.Empty;
        public decimal? Price { get; set; }
        //public static Product[] GetProducts() {
        //    Product kayak = new Product {
        //        Name = "Kayak", Price = 275M
        //    };
        //    Product lifejacket = new Product {
        //        Name = "Lifejacket", Price = 48.95M
        //    };
        //    return new Product[] { kayak, lifejacket };
        //}
    }

    public class ProductDataSource : IDataSource {
        public IEnumerable<Product> Products =>
            new Product[] {
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M }
            };
    }
}
```

清单 6-16 在 `SimpleApp/Models` 文件夹的 `Product.cs` 文件中创建数据源

下一步是修改控制器，使其使用 `ProductDataSource` 类作为数据源，如清单 6-17 所示。

> **提示**
> ASP.NET Core 支持一种更优雅的方法来解决此问题，称为*依赖注入*，我将在第 14 章中介绍。依赖注入常常会引起混淆，因此在本章中，我将以更简单、更手动的方式隔离组件。

```csharp
using Microsoft.AspNetCore.Mvc;
using SimpleApp.Models;

namespace SimpleApp.Controllers {
    public class HomeController : Controller {
        public IDataSource dataSource = new ProductDataSource();

        public ViewResult Index() {
            return View(dataSource.Products);
        }
    }
}
```

**清单 6-17** 在`SimpleApp/Controllers`文件夹的`HomeController.cs`文件中添加属性

这看起来可能不是一个重大的变化，但它允许我在测试期间更改控制器使用的数据源，这就是我隔离控制器的方式。在清单 6-18 中，我更新了控制器单元测试，使其使用存储库的特殊版本。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using SimpleApp.Controllers;
using SimpleApp.Models;
using Xunit;

namespace SimpleApp.Tests {
    public class HomeControllerTests {
        class FakeDataSource : IDataSource {
            public FakeDataSource(Product[] data) => Products = data;
            public IEnumerable<Product> Products { get; set; }
        }

        [Fact]
        public void IndexActionModelIsComplete() {
            // Arrange
            Product[] testData = new Product[] {
                new Product { Name = "P1", Price = 75.10M },
                new Product { Name = "P2", Price = 120M },
                new Product { Name = "P3", Price = 110M }
            };
            IDataSource data = new FakeDataSource(testData);
            var controller = new HomeController();
            controller.dataSource = data;

            // Act
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;

            // Assert
            Assert.Equal(data.Products, model,
                Comparer.Get<Product>((p1, p2) => p1?.Name == p2?.Name
                    && p1?.Price == p2?.Price));
        }
    }
}
```

**清单 6-18** 在`SimpleApp.Tests`文件夹的`HomeControllerTests.cs`文件中隔离控制器

我定义了一个`IDataSource`接口的伪实现，它允许我在控制器中使用任何测试数据。

### 理解测试驱动开发

在本章中，我遵循了最常用的单元测试风格：先编写应用程序功能，然后进行测试以确保其按预期工作。这种方式很流行，因为大多数开发者首先考虑的是应用程序代码，测试是其次的（我当然也属于这一类）。

这种方法的缺点是，它往往会导致单元测试只关注应用程序代码中难以编写或需要认真调试的部分，从而使得功能的某些方面仅得到部分测试或完全未经测试。

另一种方法是*测试驱动开发*（TDD）。TDD 有很多变体，但其核心思想是在实现功能之前先编写测试。先编写测试会让你更仔细地思考正在实现的规范，以及如何知道一个功能已被正确实现。TDD 不是让你一头扎进实现细节，而是让你提前考虑成功或失败的衡量标准。

你编写的测试最初都会失败，因为你的新功能尚未实现。但是，随着你向应用程序添加代码，你的测试将逐渐从红色变为绿色，当功能完成时，所有测试都将通过。TDD 需要自律，但它确实能产生更全面的测试集，并可能带来更健壮、更可靠的代码。

## 使用模拟包

为`IDataSource`接口创建伪实现很容易，但大多数需要伪实现的类都更复杂，无法如此轻松地处理。

更好的方法是使用模拟包，它可以轻松地为测试创建伪对象或模拟对象。有许多可用的模拟包，但我使用（并且多年来一直使用）的是 Moq。要将 Moq 添加到单元测试项目中，请在`Testing`文件夹中运行清单 6-19 中所示的命令。

> **注意**
> Moq 包被添加到单元测试项目中，而不是包含待测试应用程序的项目中。

```bash
dotnet add SimpleApp.Tests package Moq --version 4.16.1
```

**清单 6-19** 安装模拟包

### 创建模拟对象

我可以使用 Moq 框架来创建一个伪`IDataSource`对象，而无需定义自定义测试类，如清单 6-20 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using SimpleApp.Controllers;
using SimpleApp.Models;
using Xunit;
using Moq;

namespace SimpleApp.Tests {
    public class HomeControllerTests {
        //class FakeDataSource : IDataSource {
        //    public FakeDataSource(Product[] data) => Products = data;
        //    public IEnumerable<Product> Products { get; set; }
        //}

        [Fact]
        public void IndexActionModelIsComplete() {
            // Arrange
            Product[] testData = new Product[] {
                new Product { Name = "P1", Price = 75.10M },
                new Product { Name = "P2", Price = 120M },
                new Product { Name = "P3", Price = 110M }
            };
            var mock = new Mock<IDataSource>();
            mock.SetupGet(m => m.Products).Returns(testData);
            var controller = new HomeController();
            controller.dataSource = mock.Object;

            // Act
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;

            // Assert
            Assert.Equal(testData, model,
                Comparer.Get<Product>((p1, p2) => p1?.Name == p2?.Name
                    && p1?.Price == p2?.Price));
            mock.VerifyGet(m => m.Products, Times.Once);
        }
    }
}
```

**清单 6-20** 在 `SimpleApp.Tests` 文件夹的 `HomeControllerTests.cs` 文件中创建 Mock 对象

使用 Moq 让我得以移除 `IDataSource` 接口的虚假实现，并用几行代码取而代之。我不打算详细讨论 Moq 支持的各种功能，但会解释我在示例中使用 Moq 的方式。（有关 Moq 的示例和文档，请参见 [`github.com/Moq/moq4`](https://github.com/Moq/moq4)。后续章节在解释如何对不同类型组件进行单元测试时，也会提供相关示例。）

第一步是创建一个新的 `Mock<T>` 对象实例，并指定应实现的接口，如下所示：

```csharp
...
var mock = new Mock<IDataSource>();
...
```

我创建的 `Mock<T>` 对象将模拟 `IDataSource` 接口。为了实现 `Products` 属性，我使用了 `SetupGet` 方法，如下所示：

```csharp
...
mock.SetupGet(m => m.Products).Returns(testData);
...
```

`SetupGet` 方法用于实现属性的 getter。该方法的参数是一个 lambda 表达式，用于指定要实现的属性，在本例中为 `Products`。在 `SetupGet` 方法的结果上调用 `Returns` 方法，以指定读取属性值时将返回的结果。

`Mock<T>` 类定义了一个 `Object` 属性，该属性返回一个实现了指定接口并具有已定义行为的对象。我使用 `Object` 属性来设置 `HomeController` 定义的 `dataSource` 字段，如下所示：

```csharp
...
controller.dataSource = mock.Object;
...
```

我使用的最后一个 Moq 功能是检查 `Products` 属性是否被调用了一次，如下所示：

```csharp
...
mock.VerifyGet(m => m.Products, Times.Once);
...
```

`VerifyGet` 方法是 `Mock<T>` 类定义的方法之一，用于在测试完成时检查模拟对象的状态。在本例中，`VerifyGet` 方法允许我检查 `Products` 属性方法被读取的次数。`Times.Once` 值指定：如果该属性未被恰好读取一次，`VerifyGet` 方法应抛出异常，这将导致测试失败。（测试中通常使用的 `Assert` 方法，其工作原理是在测试失败时抛出异常，这就是为什么在处理模拟对象时，`VerifyGet` 方法可以替代 `Assert` 方法。）

总体效果与我的虚假接口实现相同，但模拟更加灵活、简洁，并且能更深入地了解被测组件的行为。

## 本章小结

本章重点介绍了单元测试，它是提高代码质量的有力工具。单元测试并非适合每一位开发者，但值得尝试，即使仅用于复杂功能或问题诊断，也大有裨益。我描述了 xUnit.net 测试框架的使用，解释了隔离组件进行测试的重要性，并演示了一些简化单元测试代码的工具和技术。下一章，我将开始开发一个名为 `SportsStore` 的更贴近实际的项目。

## 7. SportsStore：一个真实的应用程序

在前面的章节中，我构建了快速而简单的 ASP.NET Core 应用程序。我描述了 ASP.NET Core 模式、关键的 C# 特性以及优秀的 ASP.NET Core 开发者所需的工具。现在，是时候将所有内容整合起来，构建一个简单但真实的电子商务应用程序了。

我的应用程序名为 `SportsStore`，将遵循各地在线商店的经典方法。我将创建一个在线产品目录，供客户按类别和页面浏览；一个购物车，用户可以在其中添加和删除产品；以及一个结账页面，客户可以在其中输入其配送详细信息。我还将创建一个管理区域，其中包含用于管理目录的创建、读取、更新和删除（CRUD）功能，并且我会对其进行保护，以便只有登录的管理员才能进行更改。

在本章及后续章节中，我的目标是通过创建尽可能真实的示例，让您了解真正的 ASP.NET Core 开发是什么样的。当然，我想专注于 ASP.NET Core，因此我简化了与外部系统（如数据库）的集成，并完全省略了其他系统（如支付处理）。

您可能会觉得我在构建所需的基础设施层时进度有点慢，但最初的投入将换来可维护、可扩展、结构良好且对单元测试有出色支持的代码。

> **单元测试**
>
> 在整个开发过程中，我会包含对 `SportsStore` 应用程序中不同组件进行单元测试的章节，演示如何隔离和测试不同的 ASP.NET Core 组件。
>
> 我知道并非所有人都接受单元测试。如果您不想进行单元测试，我完全理解。为此，当我有纯粹关于测试的内容要讲时，我会将其放在像这样的侧边栏中。如果您对单元测试不感兴趣，可以直接跳过这些部分，`SportsStore` 应用程序仍然可以正常运行。您无需进行任何类型的单元测试即可获得 ASP.NET Core 的技术优势，当然，对测试的支持是许多项目采用 ASP.NET Core 的关键原因之一。

我在 `SportsStore` 应用程序中使用的大多数功能在本书后面都有专门的章节介绍。为了避免在此重复所有内容，我只会提供足够的信息让您理解示例应用程序，并引导您到其他章节获取深入信息。

我将指出构建应用程序所需的每个步骤，以便您了解 ASP.NET Core 功能是如何组合在一起的。当我创建视图时，您应特别注意。如果您没有严格遵循示例，可能会得到一些奇怪的结果。

### 创建项目

我将从一个最小的 ASP.NET Core 项目开始，并根据需要逐步添加所需的功能。从 Windows 开始菜单打开一个新的 PowerShell 命令提示符，并运行清单 7-1 中所示的命令来开始。

> **提示**
>
> 您可以从 [`github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

### 创建 SportsStore 项目

```
dotnet new globaljson --sdk-version 6.0.100 --output SportsSln/SportsStore
dotnet new web --no-https --output SportsSln/SportsStore --framework net6.0
dotnet new sln -o SportsSln
dotnet sln SportsSln add SportsSln/SportsStore
```

这些命令会创建一个 `SportsSln` 解决方案文件夹，其中包含一个使用 `web` 项目模板创建的 `SportsStore` 项目文件夹。`SportsSln` 文件夹还包含一个解决方案文件，`SportsStore` 项目会被添加到该文件中。我特意为解决方案和项目文件夹使用了不同的名称，以便于示例的理解，但如果你使用 Visual Studio 创建项目，默认情况下两个文件夹会使用相同的名称。没有所谓的"正确"方法，你可以使用任何适合你项目的名称。

### 创建单元测试项目

要创建单元测试项目，请在执行清单 7-1 中命令的同一位置，运行清单 7-2 中所示的命令。

```
dotnet new xunit -o SportsSln/SportsStore.Tests --framework net6.0
dotnet sln SportsSln add SportsSln/SportsStore.Tests
dotnet add SportsSln/SportsStore.Tests reference SportsSln/SportsStore
```

我将使用 `Moq` 包来创建模拟对象。运行清单 7-3 中所示的命令，将 `Moq` 包安装到单元测试项目中。请在执行清单 7-2 中命令的同一位置运行此命令。

```
dotnet add SportsSln/SportsStore.Tests package Moq --version 4.16.1
```

### 打开项目

如果你使用的是 Visual Studio Code，请选择"文件"➤"打开文件夹"，导航到 `SportsSln` 文件夹，然后点击"选择文件夹"按钮。Visual Studio Code 将打开该文件夹并发现解决方案和项目文件。当出现如图 7-1 所示的提示时，点击"是"以安装构建项目所需的资产。如果 Visual Studio Code 提示你选择要运行的项目，请选择 `SportsStore`。

如果你使用的是 Visual Studio，请在启动屏幕上点击"打开项目或解决方案"按钮，或选择"文件"➤"打开"➤"项目/解决方案"。在 `SportsSln` 文件夹中选择 `SportsSln.sln` 文件，然后点击"打开"按钮以打开项目。

![](img/338050_9_En_7_Fig1_HTML.jpg)

### 配置 HTTP 端口

要配置 ASP.NET Core 用于监听 HTTP 请求的 HTTP 端口，请对 `SportsStore/Properties` 文件夹中的 `launchSettings.json` 文件进行清单 7-4 所示的更改。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "SportsStore": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
```

"environmentVariables": {

        "ASPNETCORE_ENVIRONMENT": "Development"

      }

    },

    "IIS Express": {

      "commandName": "IISExpress",

      "launchBrowser": true,

      "environmentVariables": {

        "ASPNETCORE_ENVIRONMENT": "Development"

      }

    }

  }

}

```

## 创建应用程序项目文件夹

下一步是创建将包含应用程序组件的文件夹。在 Visual Studio 解决方案资源管理器或 Visual Studio Code 资源管理器窗格中，右键单击 `SportsStore` 项，然后选择“添加”➤“新建文件夹”或“新建文件夹”，以创建表 7-1 中描述的一组文件夹。

| 名称 | 描述 |
| --- | --- |
| `Models` | 此文件夹将包含数据模型以及提供对应用程序数据库中数据访问的类。 |
| `Controllers` | 此文件夹将包含处理 HTTP 请求的控制器类。 |
| `Views` | 此文件夹将包含所有 Razor 文件，这些文件被分组到单独的子文件夹中。 |
| `Views/Home` | 此文件夹将包含特定于 `Home` 控制器的 Razor 文件，我将在“创建控制器和视图”部分中创建该控制器。 |
| `Views/Shared` | 此文件夹将包含所有控制器通用的 Razor 文件。 |

## 准备应用程序服务和请求管道

`Program.cs` 文件用于配置 ASP.NET Core 应用程序。对 `SportsStore` 项目中的 `Program.cs` 文件应用清单 7-5 中所示的更改，以配置基本应用程序功能。

> **注意**：`Program.cs` 文件是一个重要的 ASP.NET Core 功能。我将在第 2 部分中详细描述它。

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

var app = builder.Build();

//app.MapGet("/", () => "Hello World!");

app.UseStaticFiles();

app.MapDefaultControllerRoute();

app.Run();
```

`builder.Service` 属性用于设置对象，称为服务，这些服务可以在整个应用程序中使用，并通过一个称为依赖注入的功能进行访问，我将在第 14 章中描述。`AddControllersWithViews` 方法设置了使用 MVC 框架和 Razor 视图引擎的应用程序所需的共享对象。

ASP.NET Core 接收 HTTP 请求，并将它们传递到请求管道，该管道填充了使用 `app` 属性注册的中间件组件。每个中间件组件都能够检查请求、修改请求、生成响应或修改其他组件已生成的响应。请求管道是 ASP.NET Core 的核心，我将在第 12 章中详细描述它，同时还会解释如何创建自定义中间件组件。

`UseStaticFiles` 方法启用了从 `wwwroot` 文件夹提供静态内容的功能，该文件夹将在本章后面创建。

一个特别重要的中间件组件提供了端点路由功能，该功能将 HTTP 请求匹配到能够为其生成响应的应用程序功能——称为端点，我将在第 13 章中详细描述这个过程。端点路由功能会自动添加到请求管道中，而 `MapDefaultControllerRoute` 则使用默认约定将请求映射到类和方法，从而将 MVC 框架注册为端点的来源。

## 配置 Razor 视图引擎

Razor 视图引擎负责处理具有 `.cshtml` 扩展名的视图文件，以生成 HTML 响应。需要进行一些初步准备来配置 Razor，以便更容易地为应用程序创建视图。

在 `Views` 文件夹中添加一个名为 `_ViewImports.cshtml` 的 Razor 视图导入文件，其内容如清单 7-6 所示。

> **警告**：请密切注意此文件的内容。很容易犯错误，导致应用程序生成不正确的 HTML 内容。

```csharp
@using SportsStore.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

`@using` 语句允许我在视图中使用 `SportsStore.Models` 命名空间中的类型，而无需引用该命名空间。`@addTagHelper` 语句启用了内置的标签助手，我稍后将使用它来创建反映 SportsStore 应用程序配置的 HTML 元素，并在第 15 章中详细描述。（你可能会看到代码编辑器对此文件内容显示警告或错误，但这很快就会解决，可以忽略。）

添加一个名为 `_ViewStart.cshtml` 的 Razor 视图启动文件到 `SportsStore/Views` 文件夹，内容如清单 7-7 所示。（如果你使用 Visual Studio 项目模板创建该文件，它将已包含此表达式。）

```csharp
@{

Layout = "_Layout";

}
```

Listing 7-7

The Contents of the _ViewStart.cshtml File in the SportsStore/Views Folder

Razor 视图启动文件告诉 Razor 在其生成的 HTML 中使用布局文件，从而减少视图中的重复内容。要创建视图，请添加一个名为 `_Layout.cshtml` 的 Razor 布局文件到 `Views/Shared` 文件夹，内容如清单 7-8 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>SportsStore</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

Listing 7-8

The Contents of the _Layout.cshtml File in the SportsStore/Views/Shared Folder

该文件定义了一个简单的 HTML 文档，其他视图的内容将通过 `@RenderBody` 表达式插入其中。我将在第 21 章详细解释 Razor 表达式的工作原理。

## 创建控制器和视图

在 `SportsStore/Controllers` 文件夹中添加一个名为 `HomeController.cs` 的类文件，并使用它定义清单 7-9 中所示的类。这是一个最小化的控制器，仅包含足以生成响应的功能。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace SportsStore.Controllers {

public class HomeController: Controller {

public IActionResult Index() => View();

}

}
```

Listing 7-9

The Contents of the HomeController.cs File in the SportsStore/Controllers Folder

清单 7-5 中使用的 `MapDefaultControllerRoute` 方法告诉 ASP.NET Core 如何将 URL 匹配到控制器类。该方法应用的配置声明，`Home` 控制器定义的 `Index` 操作方法将用于处理请求。

`Index` 操作方法目前还没有做任何有用的事情，它只是返回调用 `View` 方法的结果，该方法继承自 `Controller` 基类。这个结果告诉 ASP.NET Core 渲染与该操作方法关联的默认视图。要创建视图，请添加一个名为 `Index.cshtml` 的 Razor 视图文件到 `Views/Home` 文件夹，内容如清单 7-10 所示。

```html
@{
    Layout = "_Layout";
}

<h2>Welcome to SportsStore</h2>
```

Listing 7-10

The Contents of the Index.cshtml File in the SportsStore/Views/Home Folder

## 启动数据模型

几乎所有的项目都有某种数据模型。由于这是一个电子商务应用程序，我最需要的模型是产品模型。在 `Models` 文件夹中添加一个名为 `Product.cs` 的类文件，并使用它定义清单 7-11 中所示的类。

```csharp
using System.ComponentModel.DataAnnotations.Schema;

namespace SportsStore.Models {

public class Product {

public long? ProductID { get; set; }

public string Name { get; set; } = String.Empty;

public string Description { get; set; } = String.Empty;
```

# SportsStore 应用程序配置与数据访问

## 检查并运行应用程序

在进一步操作之前，最好确保应用程序能够按预期构建和运行。在`SportsStore`文件夹中运行清单 7-12 中所示的命令。

```
dotnet run
```

*清单 7-12 运行示例应用程序*

请求`http://localhost:5000`，你将看到如图 7-2 所示的响应。

![图 7-2 运行示例应用程序](img/338050_9_En_7_Fig2_HTML.jpg)

## 向应用程序添加数据

现在 SportsStore 已经包含了一些基本设置，并且可以生成简单的响应，是时候添加一些数据，以便应用程序能够显示更有用的内容。SportsStore 应用程序将把数据存储在`SQL Server LocalDB`数据库中，并通过`Entity Framework Core`进行访问。`Entity Framework Core`是微软的对象关系映射（ORM）框架，是在`ASP.NET Core`项目中访问数据库最广泛使用的方法。

> **注意**
> 如果你在第 2 章准备开发环境时没有安装`LocalDB`，现在必须安装。没有数据库，SportsStore 应用程序将无法运行。

### 安装 Entity Framework Core 包

第一步是将`Entity Framework Core`添加到项目中。使用 PowerShell 命令提示符在`SportsStore`文件夹中运行清单 7-13 中所示的命令。如果收到要求指定项目的错误，请删除`SportsStore`文件夹中的`SportsStore - Backup.csproj`文件，然后重试。

```
dotnet add package Microsoft.EntityFrameworkCore.Design --version 6.0.0
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 6.0.0
```

*清单 7-13 将 Entity Framework Core 包添加到 SportsStore 项目*

这些包安装了`Entity Framework Core`以及对`SQL Server`的支持。`Entity Framework Core`还需要一个工具包，其中包含用于准备和创建`ASP.NET Core`应用程序数据库的命令行工具。运行清单 7-14 中所示的命令，以删除任何现有版本的工具包（如果有），并安装本书使用的版本。（由于此包是全局安装的，你可以在任何文件夹中运行这些命令。）

```
dotnet tool uninstall --global dotnet-ef
dotnet tool install --global dotnet-ef --version 6.0.0
```

*清单 7-14 安装 Entity Framework Core 工具包*

#### 定义连接字符串

配置设置（例如数据库连接字符串）存储在 JSON 配置文件中。为了描述将用于 SportsStore 数据的数据库连接，请将清单 7-15 中所示的条目添加到`SportsStore`文件夹中的`appsettings.json`文件中。该项目还包含一个`appsettings.Development.json`文件，其中包含仅在开发中使用的配置设置。该文件在解决方案资源管理器中显示为嵌套在`appsettings.json`文件内，但在 Visual Studio Code 中始终可见。在开发 SportsStore 项目时，我只使用`appsettings.json`文件，但我将在第 15 章详细解释这些文件之间的关系以及它们是如何被使用的。

> **提示**
> 连接字符串必须表示为连续不间断的一行，这在代码编辑器中没问题，但打印到页面上时无法完整显示，这也是清单 7-15 中格式别扭的原因。在你自己的项目中定义连接字符串时，请确保`SportsStoreConnection`项的值位于同一行。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "SportsStoreConnection": "Server=(localdb)\\MSSQLLocalDB;Database=SportsStore;MultipleActiveResultSets=true"
  }
}
```

*清单 7-15 在 SportsStore 文件夹的 appsettings.json 文件中添加配置设置*

此配置字符串指定了一个名为`SportsStore`的`LocalDB`数据库，并启用了多活动结果集（MARS）功能，这是 SportsStore 应用程序使用`Entity Framework Core`执行某些数据库查询时所必需的。添加配置设置时请格外注意。JSON 数据必须严格按照清单所示的方式编写，这意味着你必须确保正确引用属性名称和值。如果遇到困难，可以从 GitHub 仓库下载配置文件。

> **提示**
> 每个数据库服务器都需要自己的连接字符串格式。一个有助于构建连接字符串的网站是[`www.connectionstrings.com`](http://www.connectionstrings.com)。

## 创建数据库上下文类

`Entity Framework Core`通过上下文类提供对数据库的访问。在`Models`文件夹中添加一个名为`StoreDbContext.cs`的类文件，并使用它来定义清单 7-16 中所示的类。

```csharp
using Microsoft.EntityFrameworkCore;

namespace SportsStore.Models {
    public class StoreDbContext : DbContext {
        public StoreDbContext(DbContextOptions options) : base(options) { }
        public DbSet<Product> Products => Set<Product>();
    }
}
```

*清单 7-16 SportsStore/Models 文件夹中 StoreDbContext.cs 文件的内容*

`DbContext`基类提供了对`Entity Framework Core`底层功能的访问，而`Products`属性将提供对数据库中`Product`对象的访问。`StoreDbContext`类派生自`DbContext`，并添加了用于读取和写入应用程序数据的属性。目前只有一个属性，它将提供对`Product`对象的访问。

## 配置 Entity Framework Core

必须配置`Entity Framework Core`，使其知道要连接哪种类型的数据库、描述该连接的连接字符串是什么，以及哪个上下文类将呈现数据库中的数据。清单 7-17 显示了对`Program.cs`文件所需的更改。

```csharp
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext<StoreDbContext>(opts => {
    opts.UseSqlServer(
        builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});

var app = builder.Build();
app.UseStaticFiles();
```

app.MapDefaultControllerRoute();

app.Run();

*清单 7-17 在 SportsStore 文件夹的 Program.cs 文件中配置 Entity Framework Core*

`IConfiguration`接口提供了对 ASP.NET Core 配置系统的访问，该系统包含`appsettings.json`文件的内容，我将在第 15 章中详细描述。通过`builder.Configuration`属性可以访问配置数据，从而获取数据库连接字符串。Entity Framework Core 通过`AddDbContext`方法进行配置，该方法注册数据库上下文类并配置与数据库的关系。`UseSQLServer`方法声明正在使用 SQL Server。

## 创建仓库

下一步是创建仓库接口和实现类。仓库模式是最广泛使用的模式之一，它提供了一种一致的方式来访问数据库上下文类提供的功能。并非所有人都觉得仓库有用，但我的经验是，它可以减少重复，并确保对数据库的操作一致地执行。在`Models`文件夹中添加一个名为`IStoreRepository.cs`的类文件，并使用它来定义清单 7-18 中所示的接口。

```csharp
namespace SportsStore.Models {

    public interface IStoreRepository {

        IQueryable Products { get; }

    }

}
```

*清单 7-18 SportsStore/Models 文件夹中 IStoreRepository.cs 文件的内容*

此接口使用`IQueryable<T>`来允许调用者获取`Product`对象的序列。`IQueryable<T>`接口派生自更熟悉的`IEnumerable<T>`接口，表示一个可查询的对象集合，例如由数据库管理的对象集合。依赖于`IStoreRepository`接口的类可以获取`Product`对象，而无需知道它们如何存储或实现类将如何交付它们。

### 理解 `IEnumerable<T>` 和 `IQueryable<T>` 接口

`IQueryable<T>`接口非常有用，因为它允许高效地查询对象集合。在本章后面，我将添加支持从数据库中检索`Product`对象子集的功能，使用`IQueryable<T>`接口，我可以使用标准的 LINQ 语句仅向数据库请求我需要的对象，而无需知道哪个数据库服务器存储数据或它如何处理查询。如果没有`IQueryable<T>`接口，我将不得不从数据库中检索所有`Product`对象，然后丢弃我不需要的对象，随着应用程序使用的数据量增加，这将成为一项昂贵的操作。正因如此，在数据库仓库接口和类中通常使用`IQueryable<T>`接口而不是`IEnumerable<T>`。

但是，使用`IQueryable<T>`接口时必须小心，因为每次枚举对象集合时，都会重新评估查询，这意味着会向数据库发送一个新的查询。这可能会削弱使用`IQueryable<T>`带来的效率提升。在这种情况下，你可以使用`ToList`或`ToArray`扩展方法将`IQueryable<T>`接口转换为更可预测的形式。

要创建仓库接口的实现，请在`Models`文件夹中添加一个名为`EFStoreRepository.cs`的类文件，并使用它来定义清单 7-19 中所示的类。

```csharp
namespace SportsStore.Models {

    public class EFStoreRepository : IStoreRepository {

        private StoreDbContext context;

        public EFStoreRepository(StoreDbContext ctx) {

            context = ctx;

        }

        public IQueryable Products => context.Products;

    }

}
```

*清单 7-19 SportsStore/Models 文件夹中 EFStoreRepository.cs 文件的内容*

随着我为应用程序添加功能，我会逐步增加额外的功能。但目前，仓库实现只是将`IStoreRepository`接口定义的`Products`属性映射到`StoreDbContext`类定义的`Products`属性上。上下文类中的`Products`属性返回一个`DbSet<Product>`对象，该对象实现了`IQueryable<T>`接口，使得在使用 Entity Framework Core 时能够轻松实现仓库接口。

在本章前面，我解释了 ASP.NET Core 支持服务，这些服务允许对象在整个应用程序中被访问。服务的一个好处是，它们允许类使用接口，而无需知道具体使用的是哪个实现类。我将在第 14 章详细解释这一点，但对于 SportsStore 的章节来说，这意味着应用程序组件可以访问实现了`IStoreRepository`接口的对象，而无需知道它们使用的是`EFStoreRepository`实现类。这使得更改应用程序使用的实现类变得容易，而无需修改各个组件。将清单 7-20 中所示的语句添加到`Program.cs`文件中，为`IStoreRepository`接口创建一个服务，该服务使用`EFStoreRepository`作为实现类。

**提示**

如果现在不理解，请不要担心。这是使用 ASP.NET Core 时最令人困惑的方面之一，可能需要一些时间才能理解。

```csharp
using Microsoft.EntityFrameworkCore;

using SportsStore.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

builder.Services.AddDbContext(opts => {

opts.UseSqlServer(

builder.Configuration["ConnectionStrings:SportsStoreConnection"]);

});

builder.Services.AddScoped<IStoreRepository, EFStoreRepository>();

var app = builder.Build();

app.UseStaticFiles();

app.MapDefaultControllerRoute();

app.Run();
```

*清单 7-20 在 SportsStore 文件夹的 Program.cs 文件中创建仓库服务*

`AddScoped`方法创建了一个服务，其中每个 HTTP 请求都会获得自己的仓库对象，这是 Entity Framework Core 的典型使用方式。

## 创建数据库迁移

Entity Framework Core 可以通过一个名为*迁移*的功能，使用数据模型类生成数据库的架构。当你准备迁移时，Entity Framework Core 会创建一个 C# 类，其中包含准备数据库所需的 SQL 命令。如果你需要修改模型类，那么你可以创建一个新的迁移，其中包含反映这些更改所需的 SQL 命令。这样，你就不必担心手动编写和测试 SQL 命令，只需专注于应用程序中的 C# 模型类即可。

Entity Framework Core 命令通过命令行执行。打开 PowerShell 命令提示符，在`SportsStore`文件夹中运行清单 7-21 中所示的命令，以创建将准备数据库以供首次使用的迁移类。

```
dotnet ef migrations add Initial
```

*清单 7-21 创建数据库迁移*

当此命令完成后，SportsStore 项目将包含一个`Migrations`文件夹。这是 Entity Framework Core 存储其迁移类的地方。其中一个文件名将是一个时间戳后跟`_Initial.cs`，这个类将用于创建数据库的初始架构。如果你检查此文件的内容，可以看到`Product`模型类是如何被用来创建架构的。

## 创建种子数据

为了填充数据库并提供一些示例数据，我在`Models`文件夹中添加了一个名为`SeedData.cs`的类文件，并定义了清单 7-22 中所示的类。

```csharp
using Microsoft.EntityFrameworkCore;

namespace SportsStore.Models {

public static class SeedData {

public static void EnsurePopulated(IApplicationBuilder app) {

StoreDbContext context = app.ApplicationServices
```

# 清单 7-22

SportsStore/Models 文件夹中 `SeedData.cs` 文件的内容

```csharp
.CreateScope().ServiceProvider.GetRequiredService<StoreDbContext>();

if (context.Database.GetPendingMigrations().Any()) {

context.Database.Migrate();

}

if (!context.Products.Any()) {

context.Products.AddRange(

new Product {

Name = "Kayak", Description = "A boat for one person",

Category = "Watersports", Price = 275

},

new Product {

Name = "Lifejacket",

Description = "Protective and fashionable",

Category = "Watersports", Price = 48.95m

},

new Product {

Name = "Soccer Ball",

Description = "FIFA-approved size and weight",

Category = "Soccer", Price = 19.50m

},

new Product {

Name = "Corner Flags",

Description = "Give your playing field a professional touch",

Category = "Soccer", Price = 34.95m

},

new Product {

Name = "Stadium",

Description = "Flat-packed 35,000-seat stadium",

Category = "Soccer", Price = 79500

},

new Product {

Name = "Thinking Cap",

Description = "Improve brain efficiency by 75%",

Category = "Chess", Price = 16

},

new Product {

Name = "Unsteady Chair",

Description = "Secretly give your opponent a disadvantage",

Category = "Chess", Price = 29.95m

},

new Product {

Name = "Human Chess Board",

Description = "A fun game for the family",

Category = "Chess", Price = 75

},

new Product {

Name = "Bling-Bling King",

Description = "Gold-plated, diamond-studded King",

Category = "Chess", Price = 1200

}

);

context.SaveChanges();

}

}

}

}
```

静态的 `EnsurePopulated` 方法接收一个 `IApplicationBuilder` 参数，这是在 `Program.cs` 文件中用于注册处理 HTTP 请求的中间件组件的接口。`IApplicationBuilder` 还提供对应用程序服务的访问，包括 Entity Framework Core 数据库上下文服务。`EnsurePopulated` 方法通过 `IApplicationBuilder` 接口获取一个 `StoreDbContext` 对象，如果存在任何待处理的迁移，则调用 `Database.Migrate` 方法，这意味着数据库将被创建并准备好，以便存储 `Product` 对象。接下来，检查数据库中 `Product` 对象的数量。如果数据库中没有对象，则使用 `AddRange` 方法通过一组 `Product` 对象填充数据库，然后使用 `SaveChanges` 方法写入数据库。

最后的更改是在应用程序启动时播种数据库，我通过在 `Program.cs` 文件中添加对 `EnsurePopulated` 方法的调用来实现，如清单 7-23 所示。

# 清单 7-23

在 SportsStore 文件夹的 `Program.cs` 文件中播种数据库

```csharp
using Microsoft.EntityFrameworkCore;

using SportsStore.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();

builder.Services.AddDbContext<StoreDbContext>(opts => {

opts.UseSqlServer(

builder.Configuration["ConnectionStrings:SportsStoreConnection"]);

});

builder.Services.AddScoped<IStoreRepository, EFStoreRepository>();

var app = builder.Build();

app.UseStaticFiles();

app.MapDefaultControllerRoute();

SeedData.EnsurePopulated(app);

app.Run();
```

## 重置数据库

如果你需要重置数据库，请在 `SportsStore` 文件夹中运行以下命令：

```
dotnet ef database drop --force --context StoreDbContext
```

启动 ASP.NET Core，数据库将被重新创建并用数据播种。

## 显示产品列表

正如你所看到的，ASP.NET Core 项目的初始准备工作可能需要一些时间。但好消息是，一旦基础打好，进度就会加快，功能也会更快地添加。在本节中，我将创建一个控制器和一个操作方法，用于显示仓库中产品的详细信息。

### 使用 Visual Studio 脚手架

正如我在第 4 章中指出的，Visual Studio 支持通过脚手架向项目添加条目。本书中我不会使用脚手架。脚手架生成的代码和标记过于通用，几乎毫无用处，而且其支持的场景非常狭窄，无法解决常见的开发问题。我写这本书的目的不仅是确保你了解如何创建 ASP.NET Core 应用程序，还要解释一切是如何在幕后运作的，而当创建组件的职责交给脚手架时，这一点就更难做到了。

如果你使用的是 Visual Studio，可以通过在解决方案资源管理器中右键单击文件夹，从弹出菜单中选择“添加 ➤ 新建项”，然后在“添加新项”窗口中选择一个项目模板来向项目添加条目。

你可能会发现自己的开发风格与我的不同，也可能会发现自己更喜欢在自己的项目中使用脚手架。这完全合理，不过我建议你花些时间了解脚手架的作用，这样在结果不符合预期时，你就知道该从哪里入手排查。

### 准备控制器

添加清单 7-24 中所示的语句，以准备控制器来显示产品列表。

```csharp
using Microsoft.AspNetCore.Mvc;

using SportsStore.Models;

namespace SportsStore.Controllers {

public class HomeController : Controller {

private IStoreRepository repository;

public HomeController(IStoreRepository repo) {

repository = repo;

}

public IActionResult Index() => View(repository.Products);

}

}
```

## 准备控制器

*清单 7-24：在 `SportsStore/Controllers` 文件夹的 `HomeController.cs` 文件中准备控制器*

当 ASP.NET Core 需要创建 `HomeController` 类的新实例来处理 HTTP 请求时，它会检查构造函数，发现需要一个实现 `IStoreRepository` 接口的对象。为了确定应使用哪个实现类，ASP.NET Core 会查阅在 `Program.cs` 文件中创建的配置，该配置指示应使用 `EFStoreRepository`，并且每次请求都应创建一个新实例。ASP.NET Core 会创建一个新的 `EFStoreRepository` 对象，并用它来调用 `HomeController` 构造函数，以创建将处理 HTTP 请求的控制器对象。

这被称为`依赖注入`，其方法允许 `HomeController` 对象通过 `IStoreRepository` 接口访问应用程序的存储库，而无需知道已配置了哪个实现类。我可以重新配置服务以使用不同的实现类——例如，一个不使用 Entity Framework Core 的类——而依赖注入意味着控制器无需更改即可继续工作。

> **注意**
> 有些开发者不喜欢依赖注入，认为它使应用程序变得更加复杂。这不是我的观点，但如果你对依赖注入不熟悉，我建议你等到读完第 14 章后再做判断。

## 单元测试：存储库访问

我可以通过创建一个模拟存储库，将其注入到 `HomeController` 类的构造函数中，然后调用 `Index` 方法来获取包含产品列表的响应，从而对控制器是否正确访问存储库进行单元测试。然后，我将获得的 `Product` 对象与模拟实现中的测试数据所预期的结果进行比较。有关如何设置单元测试的详细信息，请参阅第 6 章。以下是我为此目的创建的单元测试，位于我添加到 `SportsStore.Tests` 项目中的名为 `HomeControllerTests.cs` 的类文件中：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using Moq;
using SportsStore.Controllers;
using SportsStore.Models;
using Xunit;

namespace SportsStore.Tests {
    public class HomeControllerTests {
        [Fact]
        public void Can_Use_Repository() {
            // Arrange
            Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
            mock.Setup(m => m.Products).Returns((new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"}
            }).AsQueryable());
            HomeController controller = new HomeController(mock.Object);

            // Act
            IEnumerable<Product>? result =
                (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;

            // Assert
            Product[] prodArray = result?.ToArray()
                ?? Array.Empty<Product>();
            Assert.True(prodArray.Length == 2);
            Assert.Equal("P1", prodArray[0].Name);
            Assert.Equal("P2", prodArray[1].Name);
        }
    }
}
```

从操作方法获取返回的数据有点麻烦。结果是一个 `ViewResult` 对象，我必须将其 `ViewData.Model` 属性的值强制转换为预期的数据类型。我将在第 2 部分中解释操作方法可以返回的不同结果类型以及如何处理它们。

## 更新视图

清单 7-24 中的 `Index` 操作方法将来自存储库的 `Product` 对象集合传递给 `View` 方法，这意味着这些对象将成为 Razor 在根据视图生成 HTML 内容时使用的视图模型。对视图进行清单 7-25 中所示的更改，以使用 `Product` 视图模型对象生成内容。

```cshtml
@model IQueryable<Product>
@foreach (var p in Model ?? Enumerable.Empty<Product>()) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <span>@p.Price.ToString("c")</span>
    </div>
}
```

*清单 7-25：在 `SportsStore/Views/Home` 文件夹的 `Index.cshtml` 文件中使用产品数据*

文件顶部的 `@model` 表达式指定该视图期望从操作方法接收一系列 `Product` 对象作为其模型数据。我使用 `@foreach` 表达式遍历该序列，并为接收到的每个 `Product` 对象生成一组简单的 HTML 元素。

Razor 视图的工作方式有一个特性，即模型数据始终可为 null，即使 `@model` 表达式指定的类型不可为 null。因此，我在 `@foreach` 表达式中使用了空合并运算符，并附带一个空枚举。

视图不知道 `Product` 对象来自何处、如何获取，也不知道它们是否代表了应用程序已知的所有产品。相反，视图只处理如何使用 HTML 元素显示每个 `Product` 的详细信息。

> **提示**
> 我使用 `ToString("c")` 方法将 `Price` 属性转换为字符串，该方法会根据服务器上生效的区域设置将数值呈现为货币格式。例如，如果服务器设置为 `en-US`，那么 `(1002.3).ToString("c")` 将返回 `$1,002.30`；但如果服务器设置为 `en-GB`，则相同的方法将返回 `£1,002.30`。

## 运行应用程序

启动 ASP.NET Core 并请求 `http://localhost:5000` 以查看产品列表，如图 7-3 所示。这是 ASP.NET Core 的典型开发模式。最初需要投入时间进行设置，然后应用程序的基本功能就能快速组合在一起。

![图 7-3：显示产品列表](img/338050_9_En_7_Fig3_HTML.jpg)

## 添加分页

从图 7-3 中可以看到，`Index.cshtml` 视图将数据库中的产品显示在一个页面上。在本节中，我将添加对分页的支持，以便视图在每页上显示较少的产品，并且用户可以在页面之间移动以查看整个目录。为此，我将在 `Home` 控制器的 `Index` 方法中添加一个参数，如清单 7-26 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Controllers {
    public class HomeController : Controller {
        private IStoreRepository repository;
        public int PageSize = 4;

        public HomeController(IStoreRepository repo) {
            repository = repo;
        }

        public ViewResult Index(int productPage = 1)
            => View(repository.Products
                .OrderBy(p => p.ProductID)
                .Skip((productPage - 1) * PageSize)
                .Take(PageSize));
    }
}
```

**清单 7-26** 在 `SportsStore/Controllers` 文件夹的 `HomeController.cs` 文件中添加分页功能

`PageSize` 字段指定了每页显示四个产品。我为 `Index` 方法添加了一个可选参数，这意味着如果调用该方法时未提供参数，则视为已提供参数定义中指定的值，其效果是：当无参数调用该操作方法时，将显示第一页产品。在该操作方法内部，我获取 `Product` 对象，按主键排序，跳过当前页开始之前的产品，并获取 `PageSize` 字段指定数量的产品。

## 单元测试：分页

我可以通过模拟仓库、从控制器请求特定页面，并确保获得预期的数据子集来对分页功能进行单元测试。以下是我为此目的创建的单元测试，并将其添加到 `SportsStore.Tests` 项目的 `HomeControllerTests.cs` 文件中：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
```

# 显示页面链接

重启 ASP.NET Core 并请求 `http://localhost:5000`，您将看到页面上现在显示四个项目，如图 7-4 所示。如果您想查看其他页面，可以在 URL 末尾附加查询字符串参数，如下所示：

![图 7-4](img/338050_9_En_7_Fig4_HTML.jpg)

`图 7-4` 数据分页

```
http://localhost:5000/?productPage=2
```

使用这些查询字符串，您可以浏览产品目录。客户无法自行发现这些查询字符串参数的存在，即使发现了，他们也不会愿意以这种方式导航。因此，我需要在每个产品列表底部渲染一些页面链接，以便客户可以在页面之间导航。为此，我将创建一个*标签助手*，用于生成所需链接的 HTML 标记。

## 添加视图模型

为了支持标签助手，我将向视图传递关于可用页数、当前页以及仓库中产品总数的信息。最简单的方法是创建一个视图模型类，专门用于在控制器和视图之间传递数据。在 `SportsStore` 项目中创建一个 `Models/ViewModels` 文件夹，在其中添加一个名为 `PagingInfo.cs` 的类文件，并定义如清单 7-27 所示的类。

```csharp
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

`清单 7-27` `SportsStore/Models/ViewModels` 文件夹中 `PagingInfo.cs` 文件的内容

## 添加标签助手类

现在有了视图模型，是时候创建标签助手类了。在 SportsStore 项目中创建一个名为 `Infrastructure` 的文件夹，并向其中添加一个名为 `PageLinkTagHelper.cs` 的类文件，代码如清单 7-28 所示。标签助手是 ASP.NET Core 开发的重要组成部分，我将在第 25-27 章中解释它们的工作原理以及如何使用和创建它们。

> **提示**
> `Infrastructure` 文件夹用于存放实现应用程序基础架构但与应用程序主要功能无关的类。在您自己的项目中不必遵循此约定。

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
        public ViewContext? ViewContext { get; set; }
        public PagingInfo? PageModel { get; set; }
        public string? PageAction { get; set; }

        public override void Process(TagHelperContext context,
                TagHelperOutput output) {
            if (ViewContext != null && PageModel != null) {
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
}
```

`清单 7-28` `SportsStore/Infrastructure` 文件夹中 `PageLinkTagHelper.cs` 文件的内容

此标签助手用与产品页面相对应的 `a` 元素填充一个 `div` 元素。我现在不打算详细讨论标签助手；只需知道它们是将 C# 逻辑引入视图的最有用的方法之一就足够了。标签助手的代码可能看起来有些复杂，因为 C# 和 HTML 不容易混合。但使用标签助手比在视图中包含 C# 代码块更可取，因为标签助手可以轻松进行单元测试。

大多数 ASP.NET Core 组件（如控制器和视图）都是自动发现的，但标签助手必须注册。在清单 7-29 中，我在 `Views` 文件夹的 `_ViewImports.cshtml` 文件中添加了一条语句，告诉 ASP.NET Core 在 SportsStore 项目中查找标签助手类。我还添加了一个 `@using` 表达式，以便在视图中引用视图模型类时无需使用命名空间限定其名称。

```
@using SportsStore.Models
```

@using SportsStore.Models.ViewModels

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@addTagHelper *, SportsStore

清单 7-29

在 SportsStore/Views 文件夹的 `_ViewImports.cshtml` 文件中注册标签助手

## 单元测试：创建页面链接

为了测试 `PageLinkTagHelper` 标签助手类，我使用测试数据调用 `Process` 方法，并提供一个 `TagHelperOutput` 对象来检查生成的 HTML，如下所示，我在 `SportsStore.Tests` 项目中新建了一个 `PageLinkTagHelperTests.cs` 文件来定义这些内容：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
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
            // 准备
            var urlHelper = new Mock<IUrlHelper>();
            urlHelper.SetupSequence(x => x.Action(It.IsAny<UrlActionContext>()))
                .Returns("Test/Page1")
                .Returns("Test/Page2")
                .Returns("Test/Page3");

            var urlHelperFactory = new Mock<IUrlHelperFactory>();
            urlHelperFactory.Setup(f =>
                f.GetUrlHelper(It.IsAny<ActionContext>()))
                .Returns(urlHelper.Object);

            var viewContext = new Mock<ViewContext>();

            PageLinkTagHelper helper =
                new PageLinkTagHelper(urlHelperFactory.Object) {
                    PageModel = new PagingInfo {
                        CurrentPage = 2,
                        TotalItems = 28,
                        ItemsPerPage = 10
                    },
                    ViewContext = viewContext.Object,
                    PageAction = "Test"
                };

            TagHelperContext ctx = new TagHelperContext(
                new TagHelperAttributeList(),
                new Dictionary<object, object>(), "");

            var content = new Mock<TagHelperContent>();
            TagHelperOutput output = new TagHelperOutput("div",
                new TagHelperAttributeList(),
                (cache, encoder) => Task.FromResult(content.Object));

            // 执行
            helper.Process(ctx, output);

            // 断言
            Assert.Equal(@"<a href=""Test/Page1"">1</a>"
                + @"<a href=""Test/Page2"">2</a>"
                + @"<a href=""Test/Page3"">3</a>",
                output.Content.GetContent());
        }
    }
}
```

这个测试的复杂性在于创建使用标签助手所需的对象。标签助手使用 `IUrlHelperFactory` 对象生成指向应用程序不同部分的 URL，我使用 Moq 创建了该接口以及相关 `IUrlHelper` 接口的实现，以提供测试数据。测试的核心部分通过使用包含双引号的字符串字面量来验证标签助手的输出。C# 完全能够处理此类字符串，只要字符串以 `@` 为前缀，并使用两组双引号（`""`）代替一组双引号即可。请务必记住，不要将字符串字面量拆分成多行，除非你比较的字符串也进行了同样的拆分。例如，我在测试方法中使用的字符串字面量因为打印页面宽度较窄而换行显示。我并没有添加换行符；如果添加了，测试将会失败。

## 添加视图模型数据

我还没有完全准备好使用标签助手，因为我尚未向视图提供 `PagingInfo` 视图模型类的实例。为此，我在 SportsStore 项目的 `Models/ViewModels` 文件夹中添加了一个名为 `ProductsListViewModel.cs` 的类文件，其内容如清单 7-30 所示。

```csharp
namespace SportsStore.Models.ViewModels {
    public class ProductsListViewModel {
        public IEnumerable<Product> Products { get; set; }
            = Enumerable.Empty<Product>();
        public PagingInfo PagingInfo { get; set; } = new();
    }
}
```

清单 7-30

SportsStore/Models/ViewModels 文件夹中 `ProductsListViewModel.cs` 文件的内容

我可以更新 `HomeController` 类中的 `Index` 操作方法，使用 `ProductsListViewModel` 类向视图提供页面上要显示的产品详情以及分页详情，如清单 7-31 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using SportsStore.Models.ViewModels;

namespace SportsStore.Controllers {
    public class HomeController : Controller {
        private IStoreRepository repository;
        public int PageSize = 4;

        public HomeController(IStoreRepository repo) {
            repository = repo;
        }

        public ViewResult Index(int productPage = 1)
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

清单 7-31

更新 SportsStore/Controllers 文件夹中 `HomeController.cs` 文件的操作方法

这些更改将一个 `ProductsListViewModel` 对象作为模型数据传递给视图。

## 单元测试：页面模型视图数据

我需要确保控制器向视图发送了正确的分页数据。以下是我在测试项目的 `HomeControllerTests` 类中添加的单元测试，用于验证这一点：

```csharp
...

[Fact]
public void Can_Send_Pagination_View_Model() {
    // 准备
    Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
```

# ASP.NET Core 单元测试与视图更新

我还需要修改之前的单元测试，以反映 `Index` 操作方法的新结果。以下是修改后的测试：

```csharp
[Fact]
public void Can_Use_Repository() {
    // 准备
    Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"}
    }).AsQueryable<Product>());
    HomeController controller = new HomeController(mock.Object);
    // 执行
    ProductsListViewModel result =
        controller.Index()?.ViewData.Model as ProductsListViewModel ?? new();
    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.True(prodArray.Length == 2);
    Assert.Equal("P1", prodArray[0].Name);
    Assert.Equal("P2", prodArray[1].Name);
}

[Fact]
public void Can_Paginate() {
    // 准备
    Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }).AsQueryable<Product>());
    HomeController controller = new HomeController(mock.Object);
    controller.PageSize = 3;
    // 执行
    ProductsListViewModel result =
        controller.Index(2)?.ViewData.Model as ProductsListViewModel ?? new();
    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.True(prodArray.Length == 2);
    Assert.Equal("P4", prodArray[0].Name);
    Assert.Equal("P5", prodArray[1].Name);
}
```

鉴于这两个测试方法之间存在大量重复，我通常会创建一个通用的设置方法。但是，由于我是在像这样的独立侧边栏中提供单元测试，我将保持所有内容独立，以便你可以单独查看每个测试。

视图当前期望接收一个 `Product` 对象序列，因此我需要更新 `Index.cshtml` 文件，如清单 7-32 所示，以处理新的视图模型类型。

```razor
@model ProductsListViewModel
@foreach (var p in Model?.Products ?? Enumerable.Empty<Product>()) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

清单 7-32 更新 `SportsStore/Views/Home` 文件夹中的 `Index.cshtml` 文件

我已将 `@model` 指令更改为告诉 Razor 我正在使用不同的数据类型。我更新了 `foreach` 循环，使数据源成为模型数据的 `Products` 属性。

## 显示页面链接

我已准备好将页面链接添加到 `Index` 视图中。我创建了包含分页信息的视图模型，更新了控制器以将此信息传递给视图，并更改了 `@model` 指令以匹配新的模型视图类型。剩下的就是添加一个 HTML 元素，标签助手将处理该元素以创建页面链接，如清单 7-33 所示。

```razor
@model ProductsListViewModel
@foreach (var p in Model?.Products ?? Enumerable.Empty()) {
    @p.Name
    @p.Description
    @p.Price.ToString("c")
}
```

**清单 7-33** 在 `SportsStore/Views/Home` 文件夹的 `Index.cshtml` 文件中添加分页链接

重新启动 ASP.NET Core 并请求 `http://localhost:5000`，您将看到新的页面链接，如图 7-5 所示。样式仍然很基础，我将在本章后面进行修复。目前重要的是，这些链接允许用户在目录中逐页浏览，并探索待售产品。当 Razor 在 `div` 元素上找到 `page-model` 属性时，它会要求 `PageLinkTagHelper` 类转换该元素，从而生成图中所示的一组链接。

![图 7-5](img/338050_9_En_7_Fig5_HTML.jpg)

**图 7-5** 显示页面导航链接

## 改进 URL

页面链接已经可以工作，但它们仍然使用查询字符串将页面信息传递给服务器，如下所示：

```
http://localhost/?productPage=2
```

我可以通过创建一个遵循*可组合 URL*模式的方案来创建更具吸引力的 URL。可组合 URL 是对用户有意义的 URL，如下所示：

```
http://localhost/Page2
```

ASP.NET Core 的路由功能使得在应用程序中更改 URL 方案变得容易。我所需要做的就是在 `Program.cs` 文件中添加一个新路由，如清单 7-34 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext<StoreDbContext>(opts => {
    opts.UseSqlServer(
        builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});
builder.Services.AddScoped<IStoreRepository, EFStoreRepository>();

var app = builder.Build();
app.UseStaticFiles();
app.MapControllerRoute("pagination",
    "Products/Page{productPage}",
    new { Controller = "Home", action = "Index" });
```

app.MapDefaultControllerRoute();

SeedData.EnsurePopulated(app);

app.Run();

```

**清单 7-34** 在`SportsStore`文件夹的`Program.cs`文件中添加新路由

这是更改产品分页 URL 方案所需的唯一修改。ASP.NET Core 和路由功能紧密集成，因此应用程序会自动反映 URL 中的此类更改，包括由标签助手（如我用来生成页面导航链接的标签助手）生成的 URL。

重新启动 ASP.NET Core，请求`http://localhost:5000`，然后单击其中一个分页链接。浏览器将导航到使用新 URL 方案的 URL，如图 7-6 所示。

![图 7-6](img/338050_9_En_7_Fig6_HTML.jpg)

**图 7-6** 浏览器中显示的新 URL 方案

## 样式化内容

我已经构建了大量的基础设施，应用程序的基本功能开始成形，但我还没有关注外观。尽管本书不是关于设计或 CSS 的，但 SportsStore 应用程序的设计过于简陋，以至于削弱了其技术优势。在本节中，我将对此进行一些改进。我将实现一个带有标题的经典两列布局，如图 7-7 所示。

![图 7-7](img/338050_9_En_7_Fig7_HTML.jpg)

**图 7-7** SportsStore 应用程序的设计目标

### 安装 Bootstrap 包

我将使用 Bootstrap 包为应用程序提供 CSS 样式。如第 4 章所述，客户端包是使用 LibMan 安装的。如果您在按照第 4 章的示例操作时没有安装 LibMan 包，请使用 PowerShell 命令提示符运行清单 7-35 中所示的命令，这些命令将删除任何现有的 LibMan 包并安装本书所需的版本。

```
dotnet tool uninstall --global Microsoft.Web.LibraryManager.Cli
dotnet tool install --global Microsoft.Web.LibraryManager.Cli --version 2.1.113
```

**清单 7-35** 安装 LibMan 工具包

安装 LibMan 后，在`SportsStore`文件夹中运行清单 7-36 中所示的命令，以初始化示例项目并安装 Bootstrap 包。

```
libman init -p cdnjs
libman install bootstrap@5.1.3 -d wwwroot/lib/bootstrap
```

**清单 7-36** 初始化示例项目

### 应用 Bootstrap 样式

Razor 布局提供了公共内容，因此不必在多个视图中重复。将清单 7-37 中所示的元素添加到`Views/Shared`文件夹的`_Layout.cshtml`文件中，以在发送到浏览器的内容中包含 Bootstrap CSS 样式表，并定义一个将在整个 SportsStore 应用程序中使用的公共标题。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SportsStore</title>
    <link href="/lib/bootstrap/css/bootstrap.min.css" rel="stylesheet" />
</head>
<body>
    <div class="bg-dark text-white p-2">
        <span class="navbar-brand ml-2">SPORTS STORE</span>
    </div>
    <div class="row m-1 p-1">
        <div id="sidebar" class="col-3">
            Put something useful here later
        </div>
        <div class="col-9">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

**清单 7-37** 将 Bootstrap CSS 应用于`SportsStore/Views/Shared`文件夹的`_Layout.cshtml`文件

将 Bootstrap CSS 样式表添加到布局中意味着我可以在任何依赖该布局的视图中使用它定义的样式。清单 7-38 显示了我应用于`Index.cshtml`文件的样式。

```html
@model ProductsListViewModel

@foreach (var p in Model?.Products ?? Enumerable.Empty()) {
<div class="card card-outline-primary m-1 p-1">
    <div class="bg-faded p-1">
        <h4>
            @p.Name
            <span class="badge badge-pill badge-primary" style="float:right">
                <small>@p.Price.ToString("c")</small>
            </span>
        </h4>
    </div>
    <div class="card-text p-1">@p.Description</div>
</div>
}
```

**清单 7-38** 在`SportsStore/Views/Home`文件夹的`Index.cshtml`文件中样式化内容

我需要样式化由`PageLinkTagHelper`类生成的按钮，但我不想将 Bootstrap 类硬编码到 C#代码中，因为这会使标签助手在应用程序的其他地方重用或更改按钮外观变得更加困难。相反，我在`div`元素上定义了自定义属性，这些属性指定了我需要的类，这些类对应于我添加到标签助手类中的属性，然后这些属性用于样式化生成的`a`元素，如清单 7-39 所示。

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
        public ViewContext? ViewContext { get; set; }

        public PagingInfo? PageModel { get; set; }
        public string? PageAction { get; set; }
        public bool PageClassesEnabled { get; set; } = false;
        public string PageClass { get; set; } = String.Empty;
        public string PageClassNormal { get; set; } = String.Empty;
        public string PageClassSelected { get; set; } = String.Empty;

        public override void Process(TagHelperContext context,
            TagHelperOutput output) {
```

if (`ViewContext` != null && `PageModel` != null) {

    `IUrlHelper` `urlHelper` = `urlHelperFactory.GetUrlHelper(ViewContext)`;

    `TagBuilder` `result` = new `TagBuilder("div")`;

    for (int i = 1; i <= `PageModel.TotalPages`; i++) {

        `TagBuilder` `tag` = new `TagBuilder("a")`;

        `tag.Attributes["href"]` = `urlHelper.Action(PageAction, new { productPage = i })`;

        if (`PageClassesEnabled`) {

            `tag.AddCssClass(PageClass)`;

            `tag.AddCssClass(i == PageModel.CurrentPage ? PageClassSelected : PageClassNormal)`;

        }

        `tag.InnerHtml.Append(i.ToString())`;

        `result.InnerHtml.AppendHtml(tag)`;

    }

    `output.Content.AppendHtml(result.InnerHtml)`;

}

}

}

}

```

*清单 7-39* 在 `SportsStore/Infrastructure` 文件夹的 `PageLinkTagHelper.cs` 文件中为元素添加类

属性的值会自动用于设置标签帮助器的属性值，同时会考虑 HTML 属性名称格式（`page-class-normal`）与 C# 属性名称格式（`PageClassNormal`）之间的映射关系。这使得标签帮助器能够根据 HTML 元素的属性做出不同的响应，从而在 ASP.NET Core 应用程序中创建更灵活的内容生成方式。

重启 ASP.NET Core 并访问 `http://localhost:5000`，你会看到应用程序的外观得到了改善——至少是略有改善——如图 7-8 所示。

![图 7-8](img/338050_9_En_7_Fig8_HTML.jpg)

*图 7-8* 为 SportsStore 应用程序应用样式

# 创建分部视图

作为本章的收尾工作，我将重构应用程序以简化 `Index.cshtml` 视图。我将创建一个*分部视图*，它是一个可以嵌入到其他视图中的内容片段，类似于模板。我将在第 22 章中详细介绍分部视图，当需要在应用程序的不同位置显示相同内容时，它们有助于减少重复。无需将相同的 Razor 标记复制粘贴到多个视图中，只需在分部视图中定义一次即可。为了创建分部视图，我在 `Views/Shared` 文件夹中添加了一个名为 `ProductSummary.cshtml` 的 Razor 视图，并添加了清单 7-40 中所示的标记。

```html
@model Product

@Model?.Name

@Model?.Price.ToString("c")

@Model?.Description
```

*清单 7-40* `SportsStore/Views/Shared` 文件夹中 `ProductSummary.cshtml` 文件的内容

现在我需要更新 `Views/Home` 文件夹中的 `Index.cshtml` 文件，使其使用该分部视图，如清单 7-41 所示。

```html
@model ProductsListViewModel

@foreach (var p in Model?.Products ?? Enumerable.Empty<Product>()) {

    <partial name="ProductSummary" model="p" />

}
```

*清单 7-41* 在 `SportsStore/Views/Home` 文件夹的 `Index.cshtml` 文件中使用分部视图

我将之前位于 `Index.cshtml` 视图 `@foreach` 表达式中的标记移到了新的分部视图中。我使用 `partial` 元素调用分部视图，并使用 `name` 和 `model` 属性指定分部视图的名称及其视图模型。使用分部视图可以将相同的标记插入到任何需要显示产品摘要的视图中。重启 ASP.NET Core 并访问 `http://localhost:5000`，你会发现引入分部视图并不会改变应用程序的外观；它只是改变了 Razor 查找用于生成发送给浏览器响应的内容的位置。

## 本章小结

在本章中，我构建了 SportsStore 应用程序的核心基础设施。目前它还没有太多可以向客户展示的功能，但在幕后，已经有了一个领域模型的雏形，其中包含一个由 SQL Server 和 Entity Framework Core 支持的产品仓库。有一个名为 `HomeController` 的单一控制器，它可以生成分页的产品列表，并且我设置了一个简洁友好的 URL 方案。如果觉得本章做了大量设置工作却收效甚微，那么下一章将会平衡这种感受。既然基本结构已经就位，我们就可以继续前进，添加所有面向客户的功能：按类别导航以及购物车的初步实现。

# 8. SportsStore：导航与购物车

在本章中，我将继续构建 SportsStore 示例应用程序。我将添加对应用程序内导航的支持，并开始构建购物车。

> **提示** 你可以从 [`github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书其他所有章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

## 添加导航控件

如果客户能够按类别浏览产品，SportsStore 应用程序将更加实用。我将分三个阶段完成这项工作。

- 增强 `HomeController` 类中的 `Index` 操作方法，使其能够过滤仓库中的 `Product` 对象
- 重新审视并增强 URL 方案
- 创建一个类别列表，该列表将放置在网站的侧边栏中，突出显示当前类别并链接到其他类别

### 过滤产品列表

我首先从增强视图模型类 `ProductsListViewModel` 开始，该类是我在上一章中添加到 `SportsStore` 项目中的。我需要将当前类别信息传递给视图以渲染侧边栏，这是一个不错的起点。清单 8-1 显示了我对 `Models/ViewModels` 文件夹中 `ProductsListViewModel.cs` 文件所做的更改。

```csharp
namespace SportsStore.Models.ViewModels {

    public class ProductsListViewModel {

        public IEnumerable<Product> Products { get; set; }

            = Enumerable.Empty<Product>();

        public PagingInfo PagingInfo { get; set; } = new();

        public string? CurrentCategory { get; set; }

    }

}
```

*清单 8-1* 修改 `SportsStore/Models/ViewModels` 文件夹中的 `ProductsListViewModel.cs` 文件

我添加了一个名为 `CurrentCategory` 的属性。下一步是更新 `Home` 控制器，使 `Index` 操作方法能够按类别过滤 `Product` 对象，并使用我添加到视图模型中的属性来指示已选择了哪个类别，如清单 8-2 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using SportsStore.Models;

using SportsStore.Models.ViewModels;

namespace SportsStore.Controllers {

public class HomeController : Controller {
```

private `IStoreRepository` repository;

public int `PageSize` = 4;

public `HomeController`(`IStoreRepository` repo) {

repository = repo;

}

public `ViewResult` `Index`(string? category, int productPage = 1)

=> `View`(new `ProductsListViewModel` {

Products = repository.Products

.Where(p => category == null || p.Category == category)

.OrderBy(p => p.ProductID)

.Skip((productPage - 1) * `PageSize`)

.Take(`PageSize`),

PagingInfo = new `PagingInfo` {

CurrentPage = productPage,

ItemsPerPage = `PageSize`,

TotalItems = repository.Products.Count()

},

CurrentCategory = category

});

}

}

```

**清单 8-2** 在 `SportsStore/Controllers` 文件夹的 `HomeController.cs` 文件中添加类别支持

我对操作方法做了三处修改。首先，我添加了一个名为 `category` 的参数。这个 `category` 参数用于清单中的第二处修改，即对 LINQ 查询的增强：如果 `category` 不为 `null`，则只选择那些 `Category` 属性匹配的 `Product` 对象。最后一处修改是设置我添加到 `ProductsListViewModel` 类中的 `CurrentCategory` 属性的值。然而，这些修改意味着 `PagingInfo.TotalItems` 的值计算不正确，因为它没有考虑类别筛选器。稍后我会修复这个问题。

## 单元测试：更新现有单元测试

我更改了 `Index` 操作方法的签名，这会导致一些现有的单元测试方法无法编译。为了解决这个问题，我需要在那些与控制器配合使用的单元测试中，将 `null` 作为第一个参数传递给 `Index` 方法。例如，在 `HomeControllerTests.cs` 文件的 `Can_Use_Repository` 测试中，单元测试的操作部分变为如下所示：

```csharp
...

[Fact]
public void Can_Use_Repository() {
    // 准备
    Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"}
    }).AsQueryable());
    HomeController controller = new HomeController(mock.Object);

    // 操作
    ProductsListViewModel result =
        controller.Index(null)?.ViewData.Model
        as ProductsListViewModel ?? new();

    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.True(prodArray.Length == 2);
    Assert.Equal("P1", prodArray[0].Name);
    Assert.Equal("P2", prodArray[1].Name);
}
...
```

通过对 `category` 参数使用 `null`，我接收到了控制器从存储库中获取的所有 `Product` 对象，这与添加新参数之前的情况相同。我还需要对 `Can_Paginate` 和 `Can_Send_Pagination_View_Model` 测试进行同样的修改。

```csharp
...

[Fact]
public void Can_Paginate() {
    // 准备
    Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }).AsQueryable());
    HomeController controller = new HomeController(mock.Object);
    controller.PageSize = 3;

    // 操作
    ProductsListViewModel result =
        controller.Index(null, 2)?.ViewData.Model
        as ProductsListViewModel ?? new();

    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.True(prodArray.Length == 2);
    Assert.Equal("P4", prodArray[0].Name);
    Assert.Equal("P5", prodArray[1].Name);
}

[Fact]
public void Can_Send_Pagination_View_Model() {
    // 准备
    Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }).AsQueryable());

    // 准备
    HomeController controller =
        new HomeController(mock.Object) { PageSize = 3 };

    // 操作
    ProductsListViewModel result =
        controller.Index(null, 2)?.ViewData.Model as
        ProductsListViewModel ?? new();

    // 断言
    PagingInfo pageInfo = result.PagingInfo;
    Assert.Equal(2, pageInfo.CurrentPage);
    Assert.Equal(3, pageInfo.ItemsPerPage);
    Assert.Equal(5, pageInfo.TotalItems);
    Assert.Equal(2, pageInfo.TotalPages);
}
...
```

当你进入测试思维模式后，保持单元测试与代码更改同步很快就会成为习惯。

要查看类别筛选的效果，请启动 ASP.NET Core，并使用以下 URL 选择一个类别，注意 `Soccer` 中的 `S` 要大写：

```
```

http://localhost:5000/?category=Soccer

你将只看到 `Soccer` 类别中的产品，如图 8-1 所示。

![图 8-1](img/338050_9_En_8_Fig1_HTML.jpg)

**图 8-1** 使用查询字符串按类别筛选

用户不会想通过 URL 来导航类别，但你可以看到，一旦 ASP.NET Core 应用程序的基本结构就位，微小的改动就能产生巨大的影响。

## 单元测试：类别筛选

我需要一个单元测试来正确测试类别筛选功能，以确保筛选器能够正确生成指定类别的产品。以下是我添加到 `HomeControllerTests` 类中的测试方法：

```csharp
[Fact]
public void Can_Filter_Products() {
    // 准备
    // - 创建模拟存储库
    Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    }).AsQueryable());

    // 准备 - 创建一个控制器并将页面大小设为 3 项
    HomeController controller = new HomeController(mock.Object);
    controller.PageSize = 3;

    // 操作
    Product[] result = (controller.Index("Cat2", 1)?.ViewData.Model
        as ProductsListViewModel ?? new()).Products.ToArray();

    // 断言
    Assert.Equal(2, result.Length);
    Assert.True(result[0].Name == "P2" && result[0].Category == "Cat2");
    Assert.True(result[1].Name == "P4" && result[1].Category == "Cat2");
}
```

此测试创建了一个包含属于多个类别的 `Product` 对象的模拟存储库。使用操作方法请求一个特定类别，并检查结果以确保返回的对象正确且顺序正确。

## 优化 URL 方案