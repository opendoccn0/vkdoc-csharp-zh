# 第 23 章

![image](img/frontdot.jpg)

## URL 和 Ajax 辅助方法



### 生成链接和 URL

在本章中，我将完成对 MVC 框架辅助方法的介绍，展示那些能够生成 URL、链接和 Ajax 功能元素的方法。Ajax 是任何富 Web 应用程序的关键特性，MVC 框架包含了一些基于 jQuery 库的有用功能。我将向你展示其工作原理，并演示如何使用它来创建支持 Ajax 的表单和链接。表 23-1 提供了本章的概要。

表 23-1. 章节概要

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 生成链接和 URL | 使用`Url.Content`、`Url.Action`、`Url.RouteUrl`、`Html.ActionLink`、`Html.RouteLink`辅助方法 | 1–3 |
| 通过 Ajax 提交表单数据 | 使用非侵入式 Ajax 包和`Ajax.BeginForm`辅助方法 | 4–10 |
| 确保非 JavaScript 浏览器不显示 HTML 片段 | 设置`Url` Ajax 选项 | 11 |
| 在 Ajax 请求期间向用户提供反馈 | 使用`LoadingElementId`和`LoadingElementDuration` Ajax 选项 | 12 |
| 在发起 Ajax 请求前提示用户 | 使用`Confirm` Ajax 选项 | 13 |
| 创建支持 Ajax 的链接 | 使用`Ajax.ActionLink`辅助方法 | 14, 15 |
| 接收关于 Ajax 请求进度和结果的通知 | 使用 Ajax 回调选项 | 16 |
| 在 Ajax 请求中使用 JSON 数据 | 使用`JsonResult`操作结果 | 17–19 |
| 在控制器中检测 Ajax 请求 | 使用`Request.IsAjaxRequest`方法 | 20, 21 |

![image](img/sq.jpg) **注意** 在从一个示例转到本章下一个示例时，你需要清除浏览器历史记录。这只是因为我逐步构建功能，而在实际项目中你无需担心这一点。我在本章的关键点添加了注释以提醒你，但如果你没有从示例中获得预期结果，首先要尝试的就是清除历史记录。

## 准备示例项目

我将继续使用我在第 21 章中创建并在第 22 章中扩展的`HelperMethods`项目。在本章中，我创建了一个名为`People`的新控制器，如列表 23-1 所示。该控制器定义了一个`Person`模型对象集合，我将用它来演示不同的辅助功能。

***列表 23-1***. `PeopleController.cs`文件的内容

```
using System;
using System.Linq;
using System.Web.Mvc;
using HelperMethods.Models;

namespace HelperMethods.Controllers {
    public class PeopleController : Controller {
        private Person[] personData = {
            new Person {FirstName = "Adam", LastName = "Freeman", Role = Role.Admin},
            new Person {FirstName = "Jacqui", LastName = "Griffyth", Role = Role.User},
            new Person {FirstName = "John", LastName = "Smith", Role = Role.User},
            new Person {FirstName = "Anne", LastName = "Jones", Role = Role.Guest}
        };

        public ActionResult Index() {
            return View();
        }

        public ActionResult GetPeople() {
            return View(personData);
        }

        [HttpPost]
        public ActionResult GetPeople(string selectedRole) {
            if (selectedRole == null || selectedRole == "All") {
                return View(personData);
            } else {
                Role selected = (Role)Enum.Parse(typeof(Role), selectedRole);
                return View(personData.Where(p => p.Role == selected));
            }
        }
    }
}
```

我在这个控制器中没有使用任何新技术。`Index`操作方法返回默认视图。我将使用两个`GetPeople`操作方法处理一个简单表单。本章的新功能出现在视图中，我将在演示不同辅助方法时创建这些视图。

## 定义额外的 CSS 样式

我还需要向项目添加一些新的 CSS 样式，我已经在`Views/Shared/_Layout.cshtml`文件中完成了这项工作，如列表 23-2 所示。我将在本章中逐步定义新样式所应用的元素。

***列表 23-2***. 向`_Layout.cshtml`文件添加样式

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style type="text/css">
        label { display: inline-block; width: 100px; }
        div.dataElem { margin: 5px; }
        h2 > label { width: inherit; }
        .editor-label, .editor-field { float: left; margin-top: 10px; }
        .editor-field input { height: 20px; }
        .editor-label { clear: left; }
        .editor-field { margin-left: 10px; }
        input[type=submit] { float: left; clear: both; margin-top: 10px; }
        .column { float: left; margin: 10px; }
        table, td, th { border: thin solid black; border-collapse: collapse;
            padding: 5px; background-color: lemonchiffon;
            text-align: left; margin: 10px 0; }
        div.load { color: red; margin: 10px 0; font-weight: bold; }
        div.ajaxLink { margin-top: 10px; margin-right: 5px; float: left; }
    </style>
</head>
<body>
    @RenderBody()
</body>
</html>
```

## 安装 NuGet 包

MVC 框架依赖于 Microsoft *Unobtrusive Ajax*包来发起和处理 Ajax 请求。要安装此包，请从 Visual Studio 的`Tools` ![image](img/arrow.jpg) `Library Package Manager`菜单中选择`Package Manager Console`，然后输入以下命令：

```
Install-Package jQuery –version 1.10.2
Install-Package Microsoft.jQuery.Unobtrusive.Ajax –version 3.0.0
```

`NuGet`将把该包及其依赖的 jQuery 库安装到项目中，并创建一个包含多个 JavaScript 文件的`Scripts`文件夹。

## 创建基本链接和 URL

视图中最基本的任务之一是创建用户可点击以导航到应用程序其他部分的链接或 URL。在前面的章节中，你已经看到了大多数可用于创建链接和 URL 的辅助方法，但在介绍一些更高级的辅助方法之前，我想花点时间回顾一下。表 23-2 描述了可用的 HTML 辅助方法，并展示了每个方法的示例。

表 23-2. 渲染 URL 的 HTML 辅助方法

| 描述 | 示例 |
| --- | --- |
| 应用程序相对 URL | `Url.Content("~/Content/Site.css")` 
输出：
`/Content/Site.css` |
| 链接到指定操作/控制器 | `Html.ActionLink("My Link", "Index", "Home")` 
输出：
`<a href="/">My Link</a>` |
| 操作的 URL | `Url.Action("GetPeople", "People")` 
输出：
`/People/GetPeople` |
| 使用路由数据的 URL | `Url.RouteUrl(new {controller = "People", action="GetPeople"})` 
输出：
`/People/GetPeople` |
| 使用路由数据的链接 | `Html.RouteLink("My Link", new {controller = "People", action="GetPeople"})` 
输出：
`<a href="/People/GetPeople">My Link</a>` |
| 链接到命名路由 | `Html.RouteLink("My Link", "FormRoute", new {controller = "People", action="GetPeople"})` 
输出：
`<a href="/app/forms/People/GetPeople">My Link</a>` |

![image](img/sq.jpg) **提示** 提醒一下，使用这些辅助方法生成链接和 URL 的好处在于，输出结果源自路由配置，这意味着路由的更改会自动反映在链接和 URL 中。

为了演示这些辅助方法的实际应用，我向`Views/People`文件夹添加了一个`Index.cshtml`视图文件，其内容如列表 23-3 所示。

***列表 23-3***. `Index.cshtml`文件的内容



```cshtml
@{
    ViewBag.Title = "Index";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>基本链接与 URL</h2>
<table>
    <thead><tr><th>辅助方法</th><th>输出</th></tr></thead>
    <tbody>
        <tr>
            <td>Url.Content("∼/Content/Site.css")</td>
            <td>@Url.Content("∼/Content/Site.css")</td>
        </tr>
        <tr>
            <td>Html.ActionLink("My Link", "Index", "Home")</td>
            <td>@Html.ActionLink("My Link", "Index", "Home")</td>
        </tr>
        <tr>
            <td>Url.Action("GetPeople", "People")</td>
            <td>@Url.Action("GetPeople", "People")</td>
        </tr>
        <tr>
            <td>Url.RouteUrl(new {controller = "People", action="GetPeople"})</td>
            <td>@Url.RouteUrl(new {controller = "People", action="GetPeople"})</td>
        </tr>
        <tr>
            <td>Html.RouteLink("My Link", new {controller = "People",
                action="GetPeople"})</td>
            <td>@Html.RouteLink("My Link", new {controller = "People",
                action="GetPeople"})</td>
        </tr>
        <tr>
            <td>Html.RouteLink("My Link", "FormRoute", new {controller = "People",
                action="GetPeople"})</td>
            <td>@Html.RouteLink("My Link", "FormRoute", new {controller = "People",
                action="GetPeople"})</td>
        </tr>
    </tbody>
</table>
```

此视图包含与表 23-2 中列出的相同的一组辅助方法调用，并以 HTML 表格形式呈现结果。启动应用程序并导航至`/People/Index` URL 即可查看效果，如图 23-1 所示。我加入此示例是为了方便您试验路由更改并立即看到效果。

![9781430265290_Fig23-01.jpg](img/9781430265290_Fig23-01.jpg)

图 23-1. 使用辅助方法创建链接和 URL

## 使用 MVC 非侵入式 Ajax

`Ajax`（或更习惯的写法 AJAX）是`Asynchronous JavaScript and XML`（异步 JavaScript 和 XML）的缩写。XML 部分已不如以往重要，但异步部分正是 Ajax 的实用之处。它是一种在后台从服务器请求数据而无需重新加载网页的模型。MVC 框架内置了对*非侵入式*Ajax 的支持，这意味着您可以使用辅助方法来定义 Ajax 功能，而无需在视图中添加大量代码块。

![image](img/sq.jpg) **提示** MVC 框架的非侵入式 Ajax 功能基于 jQuery。如果您熟悉 jQuery 处理 Ajax 的方式，那么您将能理解 MVC 的 Ajax 功能。

### 创建同步表单视图

本部分首先为控制器中的`GetPeople`操作创建视图，该视图文件为`/Views/People/GetPeople.cshtml`。您可以在清单 23-4 中查看此文件的内容。

***清单 23-4***. `GetPeople.cshtml`视图文件的内容

```cshtml
@using HelperMethods.Models
@model IEnumerable<Person>
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>获取人员信息</h2>
<table>
    <thead><tr><th>名</th><th>姓</th><th>角色</th></tr></thead>
    <tbody>
        @foreach (Person p in Model) {
            <tr>
                <td>@p.FirstName</td>
                <td>@p.LastName</td>
                <td>@p.Role</td>
            </tr>
        }
    </tbody>
</table>

@using (Html.BeginForm()) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">提交</button>
    </div>
}
```

这是一个强类型视图，其模型类型为`IEnumerable<Person>`。我枚举模型中的`Person`对象以创建 HTML 表格的行，并使用`Html.BeginForm`辅助方法创建一个表单，该表单会回发到生成此视图的操作和控制器。表单中包含对`Html.DropDownList`辅助方法的调用，我用它来创建一个`select`元素，其中包含`Role`枚举定义的每个值对应的`option`元素，以及值`All`。（我使用 LINQ 通过将枚举中的值与包含单个`All`字符串的数组连接起来，创建了`option`元素的值列表。）

表单包含一个提交按钮。其效果是，您可以使用该表单来过滤我在清单 23-1 的控制器中定义的`Person`对象，如图 23-2 所示。要测试，请启动应用程序并导航至`/People/GetPeople` URL。

![9781430265290_Fig23-02.jpg](img/9781430265290_Fig23-02.jpg)

图 23-2. 一个简单的同步表单

这是一个简单的演示，展示了 HTML 表单的一个基本限制：提交表单时整个页面会重新加载。这意味着必须从服务器重新生成并加载整个网页内容（对于复杂视图来说，这可能是一项昂贵的操作），并且在此过程中，用户无法使用应用程序执行任何其他任务。他们必须等待新页面生成、加载并由浏览器显示。

对于像这样浏览器和服务器运行在同一台机器上的简单应用程序，延迟几乎难以察觉。但对于通过真实互联网连接的真实应用程序，同步表单可能会让用户对使用 Web 应用程序感到沮丧，并且在服务器带宽和处理能力方面成本高昂。

### 为非侵入式 Ajax 准备项目

非侵入式 Ajax 功能在应用程序的两个位置进行设置。首先，在`Web.config`文件（项目根文件夹中的那个）中，`configuration/appSettings`元素包含一个`UnobtrusiveJavaScriptEnabled`属性的条目，该属性必须设置为`true`，如清单 23-5 所示。（当 Visual Studio 创建项目时，此属性默认设置为`true`。）

***清单 23-5***. 在`Web.config`文件中启用非侵入式 Ajax 功能

```xml
<?xml version="1.0" encoding="utf-8"?>

<configuration>
  <appSettings>
    <add key="webpages:Version" value="3.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  </appSettings>
  <system.web>
    <compilation debug="true" targetFramework="4.5.1" />
    <httpRuntime targetFramework="4.5.1" />
  </system.web>
</configuration>
```

除了检查`Web.config`设置外，我还需要添加对 jQuery JavaScript 库的引用，这些库实现了本章开头添加的 NuGet 包中的非侵入式 Ajax 功能。您可以在单个视图中引用这些库，但更常见的做法是在布局文件中进行引用，以便影响使用该布局的所有视图。在清单 23-6 中，您可以看到我如何将两个 JavaScript 库的引用添加到`/Views/Shared/_Layout.cshtml`文件中。

***清单 23-6***. 将非侵入式 Ajax JavaScript 库的引用添加到`_Layout.cshtml`文件



```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style type="text/css">
        label { display: inline-block; width: 100px; }
        div.dataElem { margin: 5px; }
        h2 > label { width: inherit; }
        .editor-label, .editor-field { float: left; margin-top: 10px; }
        .editor-field input { height: 20px; }
        .editor-label { clear: left; }
        .editor-field { margin-left: 10px; }
        input[type=submit] { float: left; clear: both; margin-top: 10px; }
        .column { float: left; margin: 10px; }
        table, td, th { border: thin solid black; border-collapse: collapse;
            padding: 5px; background-color: lemonchiffon;
            text-align: left; margin: 10px 0; }
        div.load { color: red; margin: 10px 0; font-weight: bold; }
        div.ajaxLink { margin-top: 10px; margin-right: 5px; float: left; }
    </style>
    <script src="∼/Scripts/jquery-1.10.2.js"></script>
    <script src="∼/Scripts/jquery.unobtrusive-ajax.js"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

我通过 `script` 元素引用的文件是由 NuGet 包添加到 `Scripts` 文件夹中的。`jquery-1.10.2.js` 文件包含核心 jQuery 库，而 `jquery.unobtrusive-ajax.js` 文件包含 Ajax 功能（该功能依赖于核心 jQuery 库）。

## 创建非侵入式 Ajax 表单

现在，我已经准备好开始将非侵入式 Ajax 功能应用到示例应用程序中，首先从非侵入式 Ajax 表单开始。在接下来的章节中，我将逐步介绍如何用 Ajax 表单替换常规的同步表单，并解释非侵入式 Ajax 功能的工作原理。

### 准备控制器

目标是，当用户在示例应用程序中点击提交按钮时，仅替换 HTML `table` 元素中的数据。这意味着我需要做的第一件事是重构 `People` 控制器中的操作方法，以便通过子操作获取所需的数据。你可以在清单 23-7 中看到我对 `People` 控制器所做的更改。

**清单 23-7**：重构 `PeopleController.cs` 文件中的操作方法

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using HelperMethods.Models;

namespace HelperMethods.Controllers {
    public class PeopleController : Controller {
        private Person[] personData = {
            new Person {FirstName = "Adam", LastName = "Freeman", Role = Role.Admin},
            new Person {FirstName = "Jacqui", LastName = "Griffyth", Role = Role.User},
            new Person {FirstName = "John", LastName = "Smith", Role = Role.User},
            new Person {FirstName = "Anne", LastName = "Jones", Role = Role.Guest}
        };

        public ActionResult Index() {
            return View();
        }

        public PartialViewResult GetPeopleData(string selectedRole = "All") {
            IEnumerable<Person> data = personData;
            if (selectedRole != "All") {
                Role selected = (Role)Enum.Parse(typeof(Role), selectedRole);
                data = personData.Where(p => p.Role == selected);
            }
            return PartialView(data);
        }

        public ActionResult GetPeople(string selectedRole = "All") {
            return View((object)selectedRole);
        }
    }
}
```

我添加了一个 `GetPeopleData` 操作，用于选择需要显示的 `Person` 对象，并将它们传递给 `PartialView` 方法，以生成所需的表格行。由于数据的选择是在 `GetPeopleData` 操作方法中处理的，因此我能够简化 `GetPeople` 操作方法，并完全移除 `HttpPost` 版本。此方法的目的是将选定的角色作为字符串传递给其视图。

我为新的 `GetPeopleData` 操作方法创建了一个新的分部视图文件 `/Views/People/GetPeopleData.cshtml`。你可以在清单 23-8 中看到该视图的内容。此视图负责生成 `tr` 元素，这些元素将使用从操作方法传递的 `Person` 对象枚举来填充表格。

**清单 23-8**：`GetPeopleData.cshtml` 文件的内容

```html
@using HelperMethods.Models
@model IEnumerable<Person>

@foreach (Person p in Model) {
    <tr>
        <td>@p.FirstName</td>
        <td>@p.LastName</td>
        <td>@p.Role</td>
    </tr>
}
```

我还必须更新 `/Views/People/GetPeople.cshtml` 视图，你可以在清单 23-9 中看到它。

**清单 23-9**：更新 `GetPeople.cshtml` 文件

```html
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>获取人员信息</h2>
<table>
    <thead><tr><th>名</th><th>姓</th><th>角色</th></tr></thead>
    <tbody>
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Html.BeginForm()) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">提交</button>
    </div>
}
```

我将视图模型类型更改为 `string`，并将其传递给 `Html.Action` 辅助方法，以调用 `GetPeopleData` 子操作。这会渲染分部视图并生成表格行。

### 创建 Ajax 表单

经过这些更改后，应用程序中仍然有一个同步表单，但我已经将控制器中的功能分离出来，以便可以通过 `GetPeopleData` 操作仅请求表格行。这个新的操作方法将成为 Ajax 请求的目标，下一步是更新 `GetPeople.cshtml` 视图，以便通过 Ajax 处理表单的提交，如清单 23-10 所示。

**清单 23-10**：在 `GetPeople.cshtml` 文件中创建非侵入式 Ajax 表单

```html
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody"
    };
}
<h2>获取人员信息</h2>
<table>
    <thead><tr><th>名</th><th>姓</th><th>角色</th></tr></thead>
    <tbody id="tableBody" >
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm("GetPeopleData", ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">提交</button>
    </div>
}
```

MVC 框架对 Ajax 表单支持的核心是 `Ajax.BeginForm` 辅助方法，它接受一个 `AjaxOptions` 对象作为参数。我喜欢在视图开头的 Razor 代码块中创建 `AjaxOptions` 对象，但如果你愿意，也可以在调用 `Ajax.BeginForm` 时内联创建它们。

`AjaxOptions` 类位于 `System.Web.Mvc.Ajax` 命名空间中，它定义的属性让我可以配置如何向服务器发出异步请求以及如何处理返回的数据。这些属性在表 23-3 中进行了描述。

**表 23-3**：`AjaxOptions` 属性



| 属性 | 描述 |
| --- | --- |
| `Confirm` | 设置在发起 Ajax 请求前，在确认窗口中向用户显示的消息 |
| `HttpMethod` | 设置用于发起请求的 HTTP 方法——必须为 `Get` 或 `Post` |
| `InsertionMode` | 指定从服务器检索到的内容插入 HTML 的方式。三种选择通过 `InsertionMode` 枚举的值表示：`InsertAfter`、`InsertBefore` 和 `Replace`（默认值）。 |
| `LoadingElementId` | 指定在执行 Ajax 请求期间将显示的 HTML 元素的 ID |
| `LoadingElementDuration` | 指定用于显示 `LoadingElementId` 所指定元素的动画持续时间 |
| `UpdateTargetId` | 设置将插入从服务器检索到的内容的 HTML 元素的 ID |
| `Url` | 设置将向服务器请求的 URL |

在清单中，我将 `UpdateTargetId` 属性设置为 `tableBody`。这是我在清单 23-10 的视图中分配给 `tbody` HTML 元素的 ID。当用户单击“提交”按钮时，将向 `GetPeopleData` 操作方法发起异步请求，返回的 HTML 片段将用于替换 `tbody` 中的现有元素。

![image](img/sq.jpg) **提示** `AjaxOptions` 类还定义了指定请求生命周期不同阶段回调的属性。详情请参阅本章后面的“使用 Ajax 回调”部分。

仅此而已：我将 `Html.BeginForm` 方法替换为 `Ajax.BeginForm`，并确保新内容有目标元素。其他一切都会自动发生，结果就是一个异步表单。

当你在同一台机器上使用浏览器和服务器进行测试时，可能很难察觉，但你可以通过浏览器的 F12 工具来判断浏览器是否正在为 HTML 片段发起 Ajax 请求。这些工具允许你监控浏览器发出的网络请求，在图 23-3 中，你可以看到 Internet Explorer 工具显示了对 `GetPeopleData` 操作方法的调用。

![9781430265290_Fig23-03.jpg](img/9781430265290_Fig23-03.jpg)

图 23-3. 确认正在发起 Ajax 请求

## 理解非侵入式 Ajax 的工作原理

当我调用 `Ajax.BeginForm` 辅助方法时，我使用 `AjaxOptions` 对象指定的选项会被转换为应用于表单元素的属性。清单 23-10 中的视图会生成以下表单元素：

```
...
<form action="/People/GetPeopleData"data-ajax="true" data-ajax-mode="replace"
    data-ajax-update="#tableBody" id="form0" method="post">
...
```

当浏览器加载从 `GetPeople.cshtml` 视图渲染的 HTML 页面时，`jquery.unobtrusive-ajax.js` 库中的 JavaScript 会扫描 HTML 元素，并通过查找具有值为 `true` 的 `data-ajax` 属性的元素来识别 Ajax 表单。

其他名称以 `data-ajax` 开头的属性包含了我使用 `AjaxOptions` 类指定的值。这些配置选项用于配置 jQuery，jQuery 内置了对管理 Ajax 请求的支持。

![image](img/sq.jpg) **提示** 你不必使用 MVC 框架对非侵入式 Ajax 的支持。有很多替代方案可用，包括直接使用 jQuery。话虽如此，请选择一种技术并坚持使用。我建议不要在同一个视图中混合使用 MVC 框架的非侵入式 Ajax 支持与其他技术和库，因为可能会出现一些不良的交互，例如重复或丢失的 Ajax 请求。

## 设置 Ajax 选项

通过为传递给 `Ajax.BeginForm` 辅助方法的 `AjaxOptions` 对象的属性设置值，我可以微调 Ajax 请求的行为。在以下各节中，我将解释每个选项的作用以及它们为何有用。

### 确保优雅降级

当我在清单 23-10 中设置启用 Ajax 的表单时，我传入了希望异步调用的操作方法的名称。在示例中，这是 `GetPeopleData` 操作，它会生成一个包含 HTML 片段的局部视图。

这种方法的一个问题是，如果用户禁用了 JavaScript（或使用不支持 JavaScript 的浏览器），它就无法很好地工作。在这种情况下，当用户提交表单时，浏览器显示会丢弃当前的 HTML 页面，并用目标操作方法返回的片段替换它。其效果可以在图 23-4 中看到。

![9781430265290_Fig23-04.jpg](img/9781430265290_Fig23-04.jpg)

图 23-4. 在没有浏览器 JavaScript 支持的情况下使用 `Ajax.BeginForm` 辅助方法的效果

![image](img/sq.jpg) **注意** 我为此图使用了 Google Chrome，因为它可以轻松切换 JavaScript。

解决此问题的最简单方法是使用 `AjaxOptions.Url` 属性来指定异步请求的目标 URL，而不是将操作名称作为参数传递给 `Ajax.BeginForm` 方法，如清单 23-11 所示。

**清单 23-11.** 在 `GetPeople.cshtml` 文件中确保表单优雅降级

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData")
    };

}
<h2>Get People</h2>
<table>
    <thead><tr><th>First</th><th>Last</th><th>Role</th></tr></thead>
    <tbody id="tableBody">
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm(ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">Submit</button>
    </div>
}
```

我使用了 `Url.Action` 辅助方法来创建一个将调用 `GetPeopleData` 操作的 URL，并使用了仅接受 `AjaxOptions` 参数的 `Ajax.BeginForm` 方法版本。这样做的效果是，如果未启用 JavaScript，则会创建一个回发到原始操作方法的表单元素，如下所示：

```
...
<form action="/People/GetPeople" data-ajax="true" data-ajax-mode="replace"
    data-ajax-update="#tableBody"data-ajax-url="/People/GetPeopleData" id="form0"
    method="post">
...
```

如果启用了 JavaScript，那么非侵入式 Ajax 库将从 `data-ajax-url` 属性中获取目标 URL，该属性指向子操作。如果禁用了 JavaScript，那么浏览器将使用常规的表单提交技术，从 `action` 属性中获取目标 URL，该属性指向将生成完整 HTML 页面的操作方法。



![image](img/sq.jpg) **注意** 你可能会疑惑，为什么我要如此大费周章地讨论那些禁用了 JavaScript 的用户。毕竟，谁会这么做呢？实际上，这类用户主要分为两个群体。第一类用户非常重视 IT 安全，会禁用任何可能被用作攻击基础的功能，而 JavaScript 多年来一直背负着这样的名声。第二类用户来自大型企业，这些企业以 IT 安全为名，实施了极其严格的策略（不过，根据我的经验，企业电脑的设置往往非常糟糕，安全性形同虚设，这些限制只会让用户感到烦恼）。如果你觉得可以忽略 IT 安全专家和大型企业的员工，那么你也可以忽略优雅降级。但是，由于这些用户可能是富有且精通技术的人，我总会花时间确保为他们提供支持。

## 在发出 Ajax 请求时向用户提供反馈

使用 Ajax 的一个缺点是，用户无法直观地感知到正在发生的事情，因为对服务器的请求是在后台进行的。我可以使用 `AjaxOptions.LoadingElementId` 和 `AjaxOptions.LoadingElementDuration` 属性来告知用户正在执行请求。清单 23-12 展示了我在 `GetPeople.cshtml` 视图文件中如何应用这些属性。

**清单 23-12.** 在 `GetPeople.cshtml` 文件中向用户提供反馈

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000
    };

}
<h2>获取人员</h2>

<div id="loading" class="load" style="display:none">
    <p>正在加载数据...</p>
</div>

<table>
    <thead><tr><th>名</th><th>姓</th><th>角色</th></tr></thead>
    <tbody id="tableBody">
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm(ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">提交</button>
    </div>
}
```

`AjaxOptions.LoadingElementId` 属性指定了一个隐藏 HTML 元素的 `id` 属性值，该元素会在执行 Ajax 请求时向用户显示。为了演示此功能，我在视图中添加了一个 `div` 元素，并通过将 CSS `display` 属性设置为 `none` 来将其隐藏。我给了这个 `div` 元素一个 `id` 属性 `loading`，并将其用作 `LoadingElementId` 属性的值。非侵入式 Ajax 功能会在请求期间向用户显示该元素，如图 23-5 所示。`LoadingElementDuration` 属性指定了用于向用户显示加载元素的动画持续时间。我指定了值 `1000`，表示一秒钟。

![9781430265290_Fig23-05.jpg](img/9781430265290_Fig23-05.jpg)

图 23-5. 在 Ajax 请求期间向用户提供反馈

## 在发出请求前提示用户

`AjaxOptions.Confirm` 属性允许我指定一条消息，该消息将在每次异步请求之前用于提示用户。用户可以选择继续或取消请求。清单 23-13 展示了我在 `GetPeople.cshtml` 文件中如何应用此属性。

**清单 23-13.** 在 `GetPeople.cshtml` 文件中发出异步请求前提示用户

```
...
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "您是否希望请求新数据？"
    };
}
...
```

添加此功能后，用户每次提交表单时都会收到提示，如图 23-6 所示。用户会在*每次*请求时都收到提示，这意味着应谨慎使用此功能，以免惹恼用户。

![9781430265290_Fig23-06.jpg](img/9781430265290_Fig23-06.jpg)

图 23-6. 在发出请求前提示用户

## 创建 Ajax 链接

除了表单之外，非侵入式 Ajax 还可用于创建将被异步跟踪的 `a` 元素。其机制与 Ajax 表单的工作方式类似。你可以在 清单 23-14 中看到我如何将 Ajax 链接添加到 `GetPeople.cshtml` 视图。

**清单 23-14.** 在 `GetPeople.cshtml` 文件中创建支持 Ajax 的链接

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "您是否希望请求新数据？"
    };
}
<h2>获取人员</h2>

<div id="loading" class="load" style="display:none">
    <p>正在加载数据...</p>
</div>

<table>
    <thead><tr><th>名</th><th>姓</th><th>角色</th></tr></thead>
    <tbody id="tableBody">
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm(ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">提交</button>
    </div>
}

<div>
    @foreach (string role in Enum.GetNames(typeof(Role))) {
        <div class="ajaxLink">
            @Ajax.ActionLink(role, "GetPeopleData",
                new {selectedRole = role},
                new AjaxOptions {UpdateTargetId = "tableBody"})
        </div>
    }
</div>
```

我使用了一个 `foreach` 循环，为 `Role` 枚举定义的每个值调用 `Ajax.ActionLink` 辅助方法，从而创建了一组支持 Ajax 的 `a` 元素。生成的 `a` 元素具有与处理表单时看到的相同类型的数据属性，如下所示：

```
...
<a data-ajax="true" data-ajax-mode="replace" data-ajax-update="#tableBody"
    href="/People/GetPeopleData?selectedRole=Guest">Guest</a>
...
```

项目中的路由配置没有为 `selectedRole` 变量设置条目，因此为 `href` 属性生成的 URL 使用 URL 的查询字符串部分来指定链接所代表的角色。

你可以在 图 23-7 中看到我添加到视图中的链接。单击其中一个链接将调用 `GetPeopleData` 操作方法，并用返回的 HTML 片段替换 `tbody` 元素的内容。这产生了与本章前面使用支持 Ajax 的表单实现的数据过滤相同的效果。

![9781430265290_Fig23-07.jpg](img/9781430265290_Fig23-07.jpg)

图 23-7. 向视图添加支持 Ajax 的链接

![image](img/sq.jpg) **提示** 你可能需要清除浏览器历史记录才能看到此示例的更改。

## 确保链接的优雅降级

对于支持 Ajax 的链接，我面临着与表单相同的问题。当浏览器不支持 JavaScript 时，单击其中一个链接只会显示 `GetPeopleData` 操作方法生成的 HTML 片段。



我可以使用 `AjaxOptions.Url` 属性来指定 Ajax 请求的 URL，从而解决这个问题。在本例中，我向 `Ajax.ActionLink` 辅助方法指定了 `GetPeople` 操作，如清单 23-15 所示。

**清单 23-15**。在 `GetPeople.cshtml` 文件中创建优雅的 Ajax 启用链接

```
...
<div>
    @foreach (string role in Enum.GetNames(typeof(Role))) {
        <div class="ajaxLink">
            @Ajax.ActionLink(role, "GetPeople",
                new {selectedRole = role},
                new AjaxOptions {
                    UpdateTargetId = "tableBody",
                    Url = Url.Action("GetPeopleData", new {selectedRole = role})
                })
        </div>
    }
</div>
...
```

这就是我为每个链接创建新的 `AjaxOptions` 对象，而不是使用在 Razor 代码块中为表单元素创建的那个对象的原因。独立的 `AjaxOptions` 允许我为每个链接指定不同的 `Url` 属性值，并支持对非 JavaScript 浏览器进行优雅降级。

## 使用 Ajax 回调

`AjaxOptions` 类定义了一组属性，用于指定在 Ajax 请求生命周期的各个阶段调用的 JavaScript 函数。这些属性在表 23-4 中进行了描述。

**表 23-4**。`AjaxOptions` 回调属性

| 属性 | jQuery 事件 | 描述 |
| --- | --- | --- |
| `OnBegin` | `beforeSend` | 在请求即将发送之前立即调用 |
| `OnComplete` | `complete` | 在请求完成时调用，无论请求成功还是失败 |
| `OnFailure` | `error` | 在请求失败时调用 |
| `OnSuccess` | `success` | 在请求成功时调用 |

每个 `AjaxOptions` 回调属性都与 jQuery 库支持的 Ajax 事件相关联。我在表 23-4 中列出了这些 jQuery 事件，供之前使用过 jQuery 的读者参考。你可以在 [`api.jquery.com/jQuery.ajax`](http://api.jquery.com/jQuery.ajax) 或我的另一本由 Apress 出版的书籍 *Pro jQuery 2.0* 中获取关于每个事件及其传递给函数的参数的详细信息。

在清单 23-16 中，你可以看到我如何使用 `script` 元素定义一些基本的 JavaScript 函数，这些函数将报告 Ajax 请求的进度，并使用表 23-4 中所示的属性将这些函数指定为 Ajax 事件的处理程序。

**清单 23-16**。在 `GetPeople.cshtml` 文件中使用 Ajax 回调

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "Do you wish to request new data?"
    };
}

<script type="text/javascript">
    function OnBegin() {
        alert("This is the OnBegin Callback");
    }

function OnSuccess(data) {
        alert("This is the OnSuccessCallback: " + data);
    }

function OnFailure(request, error) {
        alert("This is the OnFailure Callback:" + error);
    }

function OnComplete(request, status) {
        alert("This is the OnComplete Callback: " + status);
    }
</script>

<h2>Get People</h2>

<div id="loading" class="load" style="display:none">
    <p>Loading Data...</p>
</div>

<table>
    <thead><tr><th>First</th><th>Last</th><th>Role</th></tr></thead>
    <tbody id="tableBody">
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm(ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">Submit</button>
    </div>
}

<div>
    @foreach (string role in Enum.GetNames(typeof(Role))) {
        <div class="ajaxLink">
            @Ajax.ActionLink(role, "GetPeople",
                new {selectedRole = role},
                new AjaxOptions {
                    UpdateTargetId = "tableBody",
                    Url = Url.Action("GetPeopleData", new {selectedRole = role}),
                    OnBegin = "OnBegin",
                    OnFailure = "OnFailure",
                    OnSuccess = "OnSuccess",
                    OnComplete = "OnComplete"
                })
        </div>
    }
</div>
```

我定义了四个函数，每个回调对应一个。在本例中，我保持简单，每个函数仅向用户显示一条消息。通过这些更改，单击其中一个链接将显示一系列警报，报告 Ajax 请求的进度，如图 23-8 所示。

![9781430265290_Fig23-08.jpg](img/9781430265290_Fig23-08.jpg)

**图 23-8**。响应 Ajax 回调而显示的一系列对话框

为每个回调向用户显示对话框并不是利用 Ajax 回调最有用的方式，但它演示了回调被调用的顺序。这些 JavaScript 函数可用于任何目的：操作 HTML DOM、触发额外的请求等。回调最有用的用途之一是处理 JSON 数据，我将在下一节中对此进行描述。

## 使用 JSON

到目前为止，在 Ajax 示例中，服务器渲染了 HTML 片段并将其发送到浏览器。这是一种完全可以接受的技术，但它比较冗长（因为服务器会随数据一起发送 HTML 元素），并且限制了在浏览器端对数据进行操作的能力。

解决这两个问题的一种方法是使用 *JavaScript 对象表示法*（JSON）格式，这是一种与语言无关的数据表达方式。它源于 JavaScript 语言，但早已独立发展并被广泛使用。在本节中，我将向你展示如何创建返回 JSON 数据的操作方法，以及如何在浏览器中处理这些数据。

![image](img/sq.jpg) **提示** 在第 27 章中，我将描述 Web API 功能，这是一种创建 Web 服务的替代方法。

### 向控制器添加 JSON 支持

MVC 框架使得创建生成 JSON 数据的操作方法变得非常简单。你可以在清单 23-17 中看到我如何向 `People` 控制器添加这样一个操作方法。

**清单 23-17**。在 `PeopleController.cs` 文件中返回 JSON 数据的操作方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using HelperMethods.Models;

namespace HelperMethods.Controllers {
    public class PeopleController : Controller {
        private Person[] personData = {
            new Person {FirstName = "Adam", LastName = "Freeman", Role = Role.Admin},
            new Person {FirstName = "Jacqui", LastName = "Griffyth", Role = Role.User},
            new Person {FirstName = "John", LastName = "Smith", Role = Role.User},
            new Person {FirstName = "Anne", LastName = "Jones", Role = Role.Guest}
        };

public ActionResult Index() {
            return View();
        }
```



```csharp
private IEnumerable<Person> GetData(string selectedRole) {
    IEnumerable<Person> data = personData;
    if (selectedRole != "All") {
        Role selected = (Role)Enum.Parse(typeof(Role), selectedRole);
        data = personData.Where(p => p.Role == selected);
    }
    return data;
}

public JsonResult GetPeopleDataJson(string selectedRole = "All") {
    IEnumerable<Person> data = GetData(selectedRole);
    return Json(data, JsonRequestBehavior.AllowGet);
}

public PartialViewResult GetPeopleData(string selectedRole = "All") {
    return PartialView(GetData(selectedRole));
}

public ActionResult GetPeople(string selectedRole = "All") {
    return View((object)selectedRole);
}
```

由于我希望以两种不同格式（HTML 和 JSON）呈现相同的数据，因此我对控制器进行了重构，添加了一个公共（且私有）的 `GetData` 方法，专门负责执行筛选操作。

我新增了一个名为 `GetPeopleDataJson` 的操作方法，它返回一个 `JsonResult` 对象。这是一种特殊的 `ActionResult`，用于告知视图引擎：我希望向客户端返回 JSON 数据，而非 HTML。（你可以在第 17 章中了解更多关于 `ActionResult` 类及其在 MVC 框架中作用的信息。）

我通过在操作方法中调用 `Json` 方法来创建 `JsonResult`，并将需要转换为 JSON 格式的数据传入，如下所示：

```
...
return Json(data, JsonRequestBehavior.AllowGet);
...
```

在此例中，我还传入了 `JsonRequestBehavior` 枚举中的 `AllowGet` 值。默认情况下，JSON 数据仅会在响应 POST 请求时发送，但通过将此值作为参数传递给 `Json` 方法，我告知 MVC 框架也要响应 GET 请求。

![image](img/sq.jpg) **警告** 仅当返回的数据非私密数据时，才应使用 `JsonRequestBehavior.AllowGet`。由于许多 Web 浏览器存在安全问题，第三方站点有可能拦截你响应 GET 请求返回的 JSON 数据，这就是 `JsonResult` 默认不响应 GET 请求的原因。在大多数情况下，你可以改用 POST 请求来检索 JSON 数据，从而避免此问题。更多信息，请参见 [`haacked.com/archive/2009/06/25/json-hijacking.aspx`](http://haacked.com/archive/2009/06/25/json-hijacking.aspx)。

## 在浏览器中处理 JSON

为了处理从 MVC 框架应用服务器检索到的 JSON 数据，我在 `AjaxOptions` 类中使用 `OnSuccess` 回调属性指定了一个 JavaScript 函数。在清单 23-18 中，你可以看到我如何更新 `GetPeople.cshtml` 视图文件，移除上一节中定义的处理函数，并使用 `OnSuccess` 回调来处理 JSON 数据。

**清单 23-18.** 在 `GetPeople.cshtml` 文件中处理 JSON 数据

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "你希望请求新数据吗？"
    };
}

<script type="text/javascript">
    function processData(data) {
        var target = $("#tableBody");
        target.empty();
        for (var i = 0; i < data.length; i++) {
            var person = data[i];
            target.append("<tr><td>" + person.FirstName + "</td><td>"
                + person.LastName + "</td><td>" + person.Role + "</td></tr>");
        }
    }
</script>

<h2>获取人员信息</h2>

<div id="loading" class="load" style="display:none">
    <p>正在加载数据...</p>
</div>

<table>
    <thead><tr><th>名</th><th>姓</th><th>角色</th></tr></thead>
    <tbody id="tableBody">
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm(ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">提交</button>
    </div>
}

<div>
    @foreach (string role in Enum.GetNames(typeof(Role))) {
        <div class="ajaxLink">
            @Ajax.ActionLink(role, "GetPeople",
                new {selectedRole = role},
                new AjaxOptions {
                    Url = Url.Action("GetPeopleDataJson", new {selectedRole = role}),
                    OnSuccess = "processData"
                })
        </div>
    }
</div>
```

我定义了一个名为 `processData` 的新函数，其中包含一些基本的 jQuery 代码，用于处理 JSON 对象，并利用它们创建填充表格所需的 `tr` 和 `td` 元素。

![image](img/sq.jpg) **提示** 本书不深入讲解 jQuery，因为它本身就是一个庞大的主题。不过，我非常喜欢 jQuery，如果你想了解更多，可以参考我编写的 *Pro jQuery* 2.0（Apress, 2013）。

请注意，我已从为链接创建的 `AjaxOptions` 对象中移除了 `UpdateTargetId` 属性的值。如果你忘记这样做，非侵入式 Ajax 功能会尝试将从服务器检索到的 JSON 数据当作 HTML 处理。通常，你可以通过目标元素的内容被移除但未替换为新数据来判断这种情况的发生。

要查看切换到 JSON 后的结果，请启动应用程序，导航至 `/People/GetPeople` URL，并点击其中一个链接。如图 23-9 所示，结果并不完全正确。特别是表格中“角色”列显示的信息不正确。我将在下一节解释原因，并展示如何修正。

![9781430265290_Fig23-09.jpg](img/9781430265290_Fig23-09.jpg)

图 23-9. 使用 JSON 数据而非 HTML 片段

## 准备编码数据

当我在 `GetPeopleDataJson` 操作方法中调用 `Json` 方法时，我让 MVC 框架自行决定如何将 `Person` 对象编码为 JSON 格式。MVC 框架对应用程序中的模型类型并无特殊洞察，因此它会尽力猜测需要做什么。以下是 MVC 框架在 JSON 中表示单个 `Person` 对象的方式：

```
...
{"PersonId":0,"FirstName":"Adam","LastName":"Freeman",
  "BirthDate":"\/Date(62135596800000)\/","HomeAddress":null,"IsApproved":false,"Role":0}
...
```

看起来有点混乱，但结果实际上相当巧妙——只是并非我所需。首先，`Person` 类定义的所有属性都出现在了 JSON 中，尽管我在 `People` 控制器中并未为其中一些属性赋值。在某些情况下，使用了类型的默认值（例如，`IsApproved` 使用了 `false`），而在其他情况下，则使用了 `null`（例如 `HomeAddress`）。某些值被转换为 JavaScript 易于解释的形式，例如 `BirthDate` 属性，但其他属性处理得并不理想，例如使用 `0` 表示 `Role` 属性，而非 `Admin`。

### 查看 JSON 数据

查看操作方法返回的 JSON 数据非常有用，最简单的方法是在浏览器中输入指向该操作方法的 URL，如下所示：

[`localhost:13949/People/GetPeopleDataJson?selectedRole=Guest`](http://localhost:13949/People/GetPeopleDataJson?selectedRole=Guest)



你几乎可以在任何浏览器中完成此操作，但大多数浏览器会强制你先保存并打开一个文本文件，然后才能查看 JSON 内容。我更喜欢使用 Google Chrome 浏览器来完成此操作，因为它会在主浏览器窗口中方便地显示 JSON 数据，这使过程更快，并且意味着你不会最终打开几十个文本文件窗口。我还推荐 Fiddler（[www.fiddler2.com](http://www.fiddler2.com)），这是一个出色的 Web 调试代理，允许你深入查看浏览器和服务器之间发送的数据的详细信息。

MVC 框架已经做出了不错的尝试，但我最终向浏览器发送了一些后续未使用的属性，并且 `Role` 值的表示方式也不够实用。这是依赖默认 JSON 编码时的典型情况，通常需要对要发送给客户端的数据进行一些准备。在清单 23-19 中，你可以看到我如何修改了 `People` 控制器中的 `GetPeopleDataJson` 操作方法，以准备传递给 `Json` 方法的数据。

**清单 23-19. 在 PeopleController.cs 文件中准备用于 JSON 编码的数据对象**

```
...
public JsonResult GetPeopleDataJson(string selectedRole = "All") {
    var data = GetData(selectedRole).Select(p => new {
        FirstName = p.FirstName,
        LastName = p.LastName,
        Role = Enum.GetName(typeof(Role), p.Role)
    });
    return Json(data, JsonRequestBehavior.AllowGet);
}
...
```

我使用了 LINQ 来创建一个新对象序列，这些对象仅包含 `Person` 对象中的 `FirstName` 和 `LastName` 属性，以及 `Role` 值的字符串表示形式。此更改的效果是，我得到的 JSON 数据只包含我想要的属性，并且以一种对 jQuery 代码更有用的方式表示，如下所示：

```
...
{"FirstName":"Adam","LastName":"Freeman","Role":"Admin"}
...
```

图 23-10 显示了浏览器中显示输出的变化。当然，你无法判断未使用的属性是否未被发送，但你可以看到 `Role` 列包含了正确的值。

![9781430265290_Fig23-10.jpg](img/9781430265290_Fig23-10.jpg)

**图 23-10.** 准备用于 JSON 编码的数据对象的效果

![image](img/sq.jpg) **提示** 你可能需要清除浏览器历史记录才能看到此示例的更改。

## 在操作方法中检测 Ajax 请求

`People` 控制器目前包含两个操作方法，以便我可以支持对 HTML 和 JSON 数据的请求。这通常是我构建控制器的方式，因为我喜欢大量简短且简单的操作，但你不必以这种方式工作。MVC 框架提供了一种检测 Ajax 请求的简单方法，这意味着你可以创建一个处理多种数据格式的单一操作方法。在清单 23-20 中，你可以看到我如何重构了 `Person` 控制器，使其包含一个同时处理 JSON 和 HTML 的单一操作方法。

**清单 23-20. 在 PersonController.cs 文件中创建单一操作方法**

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using HelperMethods.Models;

namespace HelperMethods.Controllers {
    public class PeopleController : Controller {
        private Person[] personData = {
            new Person {FirstName = "Adam", LastName = "Freeman", Role = Role.Admin},
            new Person {FirstName = "Jacqui", LastName = "Griffyth", Role = Role.User},
            new Person {FirstName = "John", LastName = "Smith", Role = Role.User},
            new Person {FirstName = "Anne", LastName = "Jones", Role = Role.Guest}
        };

public ActionResult Index() {
            return View();
        }

public ActionResult GetPeopleData(string selectedRole = "All") {
            IEnumerable<Person> data = personData;
            if (selectedRole != "All") {
                Role selected = (Role)Enum.Parse(typeof(Role), selectedRole);
                data = personData.Where(p => p.Role == selected);
            }
            if (Request.IsAjaxRequest()) {
                var formattedData = data.Select(p => new {
                    FirstName = p.FirstName,
                    LastName = p.LastName,
                    Role = Enum.GetName(typeof(Role), p.Role)
                });
                return Json(formattedData, JsonRequestBehavior.AllowGet);
            } else {
                return PartialView(data);
            }
        }

public ActionResult GetPeople(string selectedRole = "All") {
            return View((object)selectedRole);
        }
    }
}
```

我使用了 `Request.IsAjaxRequest` 方法来检测 Ajax 请求，如果结果为 `true`，则提供 JSON 格式。在采用此方法之前，你应该注意几个限制。首先，如果浏览器在其请求中包含 `X-Requested-With` 标头并将其值设置为 `XMLHttpRequest`，则 `IsAjaxRequest` 方法返回 `true`。这是一个广泛使用的约定，但并非通用，因此你应该考虑你的用户是否可能在不设置此标头的情况下发出需要 JSON 数据的请求。

第二个限制是，它假设所有 Ajax 请求都需要 JSON 数据。将请求的发起方式与客户端寻求的数据格式分开，可能对你的应用程序更有利。这是我偏好的方法，也是我倾向于为不同数据格式定义单独操作方法的原因。

我还需要对 `GetPeople.cshtml` 视图进行两项更改，以支持单一操作方法，如清单 23-21 所示。

**清单 23-21. 在 GetPeople.cshtml 文件中支持单一数据操作方法**

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    Layout = "/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        OnSuccess = "processData"
    };
}

<script type="text/javascript">
    function processData(data) {
        var target = $("#tableBody");
        target.empty();
        for (var i = 0; i < data.length; i++) {
            var person = data[i];
            target.append("<tr><td>" + person.FirstName + "</td><td>"
                + person.LastName + "</td><td>" + person.Role
                + "</td></tr>");
        }
    }
</script>

<h2>获取人员信息</h2>

<div id="loading" class="load" style="display:none">
    <p>正在加载数据...</p>
</div>

<table>
    <thead><tr><th>名</th><th>姓</th><th>角色</th></tr></thead>
    <tbody id="tableBody">
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm(ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">提交</button>
    </div>
}

<div>
    @foreach (string role in Enum.GetNames(typeof(Role))) {
        <div class="ajaxLink">
            @Ajax.ActionLink(role, "GetPeople",
                new {selectedRole = role},
                new AjaxOptions {
                    Url = Url.Action("GetPeopleData", new {selectedRole = role}),
                    OnSuccess = "processData"
                })
        </div>
    }
</div>
```



第一个变化是针对我用于支持 Ajax 表单的 `AjaxOptions` 对象。由于我无法再通过 Ajax 请求接收 HTML 片段，因此不得不使用我为 Ajax 链接创建的同一个 `processData` 函数来处理 JSON 服务器响应。第二个变化是针对为链接创建的 `AjaxOptions` 对象的 `Url` 属性值。`GetPeopleDataJson` 操作不再存在，我转而以 `GetPeopleData` 操作为目标。

## 总结

在本章中，我研究了 MVC 框架的非侵入式 Ajax 功能，以一种简单而优雅的方式利用了 jQuery 库的功能，并且无需向视图添加大量代码。如果你能够处理 HTML 片段，那么你根本不需要向视图添加任何 JavaScript 代码。但我更喜欢使用 JSON，这意味着我倾向于需要一些小的 JavaScript 函数，这些函数使用 jQuery 来处理数据并生成我需要的 HTML 元素。在下一章中，我将介绍 MVC 框架中最有趣和最有用的方面之一：模型绑定。

