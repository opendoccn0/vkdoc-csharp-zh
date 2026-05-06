# URL 和 Ajax 辅助方法

在本章中，我们将通过展示能够生成 URL、链接和启用 Ajax 元素的方法，来完成对 MVC 框架辅助方法的介绍。Ajax 是任何富 Web 应用程序的关键特性，MVC 框架包含一些基于 jQuery 库的有用功能。我们将向你展示其工作原理，并演示如何使用它来创建启用 Ajax 的表单和链接。

![Image](img/square.jpg) **注意** 当你从一个示例转到本章的下一个示例时，需要清除浏览器历史记录——这是因为我们是逐步构建功能的，在实际项目中你无需担心这一点。我们在本章的关键位置添加了注释以提醒你，但如果你没有从示例中获得预期结果，那么首先要尝试的就是清除历史记录。



### 审查并准备示例项目

我们将继续使用在第 19 章中创建并在第 20 章中扩展的`HelperMethods`项目。本章的部分示例将使用项目中定义的路由信息，为方便查阅，该路由信息如代码清单 21-1 所示。

*代码清单 21-1\. `/App_Start/RouteConfig.cs` 文件内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace HelperMethods {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional }
            );

            routes.MapRoute(
                name: "FormRoute",
                url: "app/forms/{controller}/{action}"
            );
        }
    }
}
```

我们的路由配置相当简单，包含项目创建时 Visual Studio 添加的默认路由，以及一个名为`FormRoute`的附加路由，该路由包含两个静态段。

在本章中，我们创建了一个名为`People`的新控制器，如代码清单 21-2 所示。该控制器定义了一个`Person`模型对象集合，我们将用它来演示不同的辅助功能。

*代码清单 21-2\. People 控制器*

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
            new Person {FirstName = "Steven", LastName = "Sanderson", Role = Role.Admin},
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

该控制器中未使用任何新技术。`Index`操作方法返回默认视图。我们将使用两个`GetPeople`操作方法处理一个简单表单。本章的新功能将出现在视图中，我们将在演示不同辅助方法时创建这些视图。

我们还需要向项目中添加一些新的 CSS 样式。在前面的章节中，我们演示了可以在单个视图或布局中定义样式，但这里我们将把所需样式定义在`/Content/Site.css`文件中，该文件在`/Views/Shared/_Layout.cshtml`文件中有一个`link`元素。你可以在代码清单 21-3 中看到我们添加到`Site.css`中的样式。我们将在本章中逐步说明这些样式所应用的元素。

*代码清单 21-3\. 向`Site.css`文件添加样式*

```
...
table, td, th {
    border: thin solid black; border-collapse: collapse; padding: 5px;
    background-color: lemonchiffon; text-align: left; margin: 10px 0;
}
div.load {color: red; margin: 10px 0; font-weight: bold;}
div.ajaxLink {margin-top: 10px;margin-right: 5px;float: left;}
...
```

### 创建基本链接和 URL

视图中最基本的任务之一是创建用户可点击以跳转到应用程序其他部分的链接或 URL。在前面的章节中，你已经了解了可用于创建链接和 URL 的大部分辅助方法，但在介绍更高级的辅助方法之前，我们想先回顾一下。表 21-1 描述了可用的 HTML 辅助方法，并展示了每个方法的示例。

![图片](img/square.jpg) **提示** 需要提醒的是，使用这些辅助方法生成链接和 URL 的好处在于，输出结果源自路由配置，这意味着路由的更改会自动反映在链接和 URL 中。

![图片](img/tab_21_1.jpg)
![图片](img/tab_21_1a.jpg)

为了演示这些辅助方法的实际应用，我们创建了`/People/Index.cshtml`视图文件，其内容如代码清单 21-4 所示。

*代码清单 21-4\. `/People/Index.cshtml` 文件内容*

```
@{
    ViewBag.Title = "Index";
}
<h2>基本链接与 URL</h2>
<table>
    <thead><tr><th>辅助方法</th><th>输出结果</th></tr></thead>
    <tbody>
        <tr>
            <td>Url.Content("~/Content/Site.css")</td>
            <td>@Url.Content("~/Content/Site.css")</td>
        </tr>
        <tr>
            <td>Html.ActionLink("我的链接", "Index", "Home")</td>
            <td>@Html.ActionLink("我的链接", "Index", "Home")</td>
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
            <td>Html.RouteLink("我的链接", new {controller = "People",
                action="GetPeople"})</td>
            <td>@Html.RouteLink("我的链接", new {controller = "People",
                action="GetPeople"})</td>
        </tr>
        <tr>
            <td>Html.RouteLink("我的链接", "FormRoute", new {controller = "People",
                action="GetPeople"})</td>
            <td>@Html.RouteLink("我的链接", "FormRoute", new {controller = "People",
                action="GetPeople"})</td>
        </tr>
    </tbody>
<//table>
```

该视图包含了表 21-1 中列出的相同辅助方法调用，并将结果呈现在 HTML 表格中，如图 21-1 所示。我们包含此示例是因为它便于你试验路由更改并立即查看效果。

![图片](img/9781430242369_Fig21-01.jpg)

*图 21-1\. 使用辅助方法创建链接和 URL*

### 使用 MVC 非侵入式 Ajax

*Ajax*（常称为 AJAX）是*异步 JavaScript 和 XML* 的缩写。我们将看到，XML 部分已不像过去那样重要，但异步部分才是 Ajax 的实用之处——它是一种在后台从服务器请求数据而无需重新加载网页的模型。

MVC 框架内置了对*非侵入式* Ajax 的支持，这意味着你可以使用辅助方法来定义 Ajax 功能，而无需在视图中到处添加代码块。

![图片](img/square.jpg) **提示** MVC 框架的非侵入式 Ajax 功能基于 jQuery。如果你熟悉 jQuery 处理 Ajax 的方式，那么你将很快理解 MVC 的这一功能。



### 创建同步表单视图

首先，我们将为控制器中的 `GetPeople` 操作创建视图，该视图文件位于 `/Views/People/GetPeople.cshtml`。你可以在清单 21-5 中查看此文件的内容。

*清单 21-5\. GetPeople.cshtml 视图文件的内容*

```
@using HelperMethods.Models
@model IEnumerable<Person>
@{
    ViewBag.Title = "GetPeople";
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

这是一个强类型视图，其模型类型为 `IEnumerable<Person>`。我们枚举模型中的 `Person` 对象来创建 HTML 表格的行，并使用 `Html.BeginForm` 辅助方法创建一个简单的表单，该表单会回发到生成此视图的操作和控制器。表单中包含对 `Html.DropDownList` 辅助方法的调用，我们用它来创建一个 `select` 元素，该元素包含 `Role` 枚举定义的每个值对应的 `option` 元素，以及 `All` 值。（我们使用 LINQ 将枚举中的值与包含单个 `All` 字符串的数组连接起来，从而创建 `option` 元素的值列表）。

表单包含一个提交按钮。其效果是，你可以使用该表单来筛选我们在清单 21-2 的控制器中定义的 `Person` 对象，如图 21-2 所示。

![图片](img/9781430242369_Fig21-02.jpg)

*图 21-2\. 一个简单的同步表单*

这是一个简单的演示，展示了 HTML 表单的一个基本限制：提交表单时整个页面会重新加载。这意味着必须从服务器重新生成并加载整个网页内容（对于复杂视图来说，这可能是一项昂贵的操作），并且在此过程中，用户无法使用应用程序执行任何其他任务。他们必须等待新页面生成、加载，然后由浏览器显示。

对于像这样浏览器和服务器运行在同一台机器上的简单应用程序，延迟几乎难以察觉——但对于通过真实互联网连接运行的应用程序来说，同步表单可能会让用户在使用 Web 应用程序时感到沮丧，并且在服务器带宽和处理能力方面成本高昂。

### 为非侵入式 Ajax 准备项目

非侵入式 Ajax 功能在应用程序的两个位置进行设置。首先，在 `/Web.config` 文件（项目根文件夹中的那个）中，`configuration/appSettings` 元素包含一个 `UnobtrusiveJavaScriptEnabled` 属性的条目，该属性必须设置为 `true`，如清单 21-6 所示。（当 Visual Studio 创建项目时，此属性默认设置为 `true`）。

*清单 21-6\. 在 Web.config 文件中启用非侵入式 Ajax 功能*

```
...
<configuration>
  <!-- 为简洁起见，省略了其他元素 -->
  <appSettings>
    <add key="webpages:Version" value="2.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="PreserveLoginUrl" value="true" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  </appSettings>
  <!-- 为简洁起见，省略了其他元素 -->
</configuration>
...
```

除了检查 `Web.config` 设置外，我们还需要添加对实现非侵入式 Ajax 功能的 jQuery JavaScript 库的引用。你可以从单个视图中引用这些库，但更常见的做法是在布局文件中进行引用，这样会影响所有使用该布局的视图。在清单 21-7 中，你可以看到我们如何将两个 JavaScript 库的引用添加到 `/Views/Shared/_Layout.cshtml` 文件中。

*清单 21-7\. 将非侵入式 Ajax JavaScript 库的引用添加到 _Layout.cshtml 文件*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="~/Content/Site.css" rel="stylesheet"/>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        h2 > label {
            width: inherit;
        }
        .dataElem { margin: 5px;}
        .editor-label, .editor-field {float: left;}
        .editor-label, .editor-label label, .editor-field input {height: 20px;}
        .editor-label {clear: left;}
        .editor-field { margin-left: 10px; margin-top: 10px;}
        input[type=submit] { float: left; clear: both; margin-top: 10px;}
        .column {
            float: left;
            margin: 10px;
        }
    </style>
    <script src="~/Scripts/jquery-1.7.1.min.js" type="text/javascript"></script>
    <script src="~/Scripts/jquery.unobtrusive-ajax.min.js"
    type="text/javascript"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

当你使用 `Basic` 模板选项创建新的 MVC 项目时，Visual Studio 会将带有 `script` 元素引用的文件添加到项目的 `Scripts` 文件夹中。`jquery-1.7.1.min.js` 文件包含核心 jQuery 库，而 `jquery.unobtrusive-ajax.min.js` 文件包含 Ajax 功能（它依赖于主 jQuery 库）。`.min` 扩展名意味着这些是库的*压缩*版本，它们比不带 `.min` 扩展名的版本更小，但无法进行调试。我们倾向于使用非 `.min` 版本进行开发，然后在项目最终发布时切换。

![图片](img/square.jpg) **提示** jQuery 是一个维护良好的库，并且经常发布新版本。建议定期检查以确保你使用的是最新版本。我们将使用 Visual Studio 2012 初始版本附带的版本，但在撰写本文时，jQuery 1.8.2 版本已可从 [`http://jquery.com`](http://jquery.com) 获取。

### 创建非侵入式 Ajax 表单

我们现在准备开始为示例应用程序应用非侵入式 Ajax 功能，首先从非侵入式 Ajax 表单开始。在接下来的章节中，我们将逐步介绍如何用 Ajax 等效表单替换常规的同步表单，并解释非侵入式 Ajax 功能的工作原理。



#### 准备控制器

我们的目标是，当用户在示例应用中点击`Submit`按钮时，仅替换 HTML `table`元素中的数据。这意味着我们首先要重构`People`控制器中的操作方法，以便通过子操作获取所需数据。你可以在清单 21-8 中看到我们对`People`控制器所做的修改。

*清单 21-8\. 重构 People 控制器中的操作方法*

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
            new Person {FirstName = "Steven", LastName = "Sanderson", Role = Role.Admin},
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

我们添加了一个`GetPeopleData`操作，用于选择需要显示的`Person`对象，并将其传递给`PartialView`方法以生成所需的表格行。由于数据选择已在`GetPeopleData`操作方法中处理，我们得以大幅简化`GetPeople`操作方法，并完全移除了`HttpPost`版本。该方法的作用是将选中的角色作为`string`传递给其视图。

我们为新的`GetPeopleData`操作方法创建了一个新的分部视图文件`/Views/People/GetPeopleData.cshtml`。你可以在清单 21-9 中看到该视图的内容。该视图负责生成`tr`元素，这些元素将使用从操作方法传递过来的`Person`对象枚举来填充表格。

*清单 21-9\. GetPeopleData.cshtml 视图的内容*

```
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

我们还必须更新`/Views/People/GetPeople.cshtml`视图，你可以在清单 21-10 中看到。

*清单 21-10\. 更新 GetPeople.cshtml 视图*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
}
<h2>Get People</h2>
<table>
    <thead><tr><th>First</th><th>Last</th><th>Role</th></tr></thead>
    <tbody>
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Html.BeginForm()) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">Submit</button>
    </div>
}
```

我们将视图模型类型改为`string`，并将其传递给`Html.Action`辅助方法，以调用`GetPeopleData`子操作。这会渲染分部视图并为我们提供表格行。

#### 创建 Ajax 表单

经过这些修改后，我们的应用中仍然有一个同步表单，但我们已将控制器中的功能分离出来，以便可以通过`GetPeopleData`操作仅请求表格行。这个新的操作方法将成为我们 Ajax 请求的目标。下一步是更新`GetPeople.cshtml`视图，使表单的提交通过 Ajax 处理，如清单 21-11 所示。

*清单 21-11\. 在 GetPeople.cshtml 视图中创建非侵入式 Ajax 表单*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody"
    };
}
<h2>Get People</h2>
<table>
    <thead><tr><th>First</th><th>Last</th><th>Role</th></tr></thead>
    <tbody id="tableBody">
        @Html.Action("GetPeopleData", new {selectedRole = Model })
    </tbody>
</table>

@using (Ajax.BeginForm("GetPeopleData", ajaxOpts)) {
    <div>
        @Html.DropDownList("selectedRole", new SelectList(
            new [] {"All"}.Concat(Enum.GetNames(typeof(Role)))))
        <button type="submit">Submit</button>
    </div>
}
```

如你所见，改动相对较小，我们无需在视图中插入大段代码即可使一切正常运行。

MVC 框架对 Ajax 表单支持的核心是`Ajax.BeginForm`辅助方法，它接受一个`AjaxOptions`对象作为参数。我们喜欢在视图开头的 Razor 代码块中创建`AjaxOptions`对象，但如果你愿意，也可以在调用`Ajax.BeginForm`时内联创建它们。

`AjaxOptions`类位于`System.Web.Mvc.Ajax`命名空间中，它定义的属性让我们能够配置如何向服务器发出异步请求以及如何处理返回的数据——这些属性在表 21-2 中进行了描述。

![Image](img/tab_21_2.jpg)
![Image](img/tab_21_2a.jpg)

在清单中，我们将`UpdateTargetId`属性设置为`tableBody`。这是我们在清单 21-11 的视图中分配给 HTML 元素`tbody`的`id`。当用户点击`Submit`按钮时，将向`GetPeopleData`操作方法发出异步请求，返回的 HTML 片段将用于替换`tbody`中的现有元素。

![Image](img/square.jpg) **提示** `AjaxOptions`类还定义了允许我们为请求生命周期的不同阶段指定回调的属性——详情请参阅本章后面的“使用 Ajax 回调”部分。

仅此而已：我们将`Html.BeginForm`方法替换为`Ajax.BeginForm`，并确保为新内容指定了目标。其他一切都会自动完成，我们就得到了一个异步表单。



#### 理解非侵入式 Ajax 的工作原理

当我们调用 `Ajax.BeginForm` 辅助方法时，通过 `AjaxOptions` 对象指定的选项会被转换为应用于 `form` 元素的属性。我们在清单 21-11 中的视图生成了以下 `form` 元素：

```
<form action="/People/GetPeopleData" data-ajax="true" data-ajax-mode="replace"
data-ajax-update="#tableBody" id="form0" method="post">
```

当浏览器加载从 `GetPeople.cshtml` 视图渲染出的 HTML 页面时，`jquery.unobtrusive-ajax.js` 库中的 JavaScript 会扫描 HTML 元素，并通过查找具有值为 `true` 的 `data-ajax` 属性的元素来识别 Ajax 表单。

其他名称以 `data-ajax` 开头的属性包含我们使用 `AjaxOptions` 类指定的值。这些配置选项用于配置 jQuery，而 jQuery 内置了对管理 Ajax 请求的支持。

![Image](img/square.jpg) **提示** 你不必使用 MVC 框架对非侵入式 Ajax 的支持。有很多替代方案可用，包括直接使用 jQuery。话虽如此，请选择一种技术并坚持使用——我们建议不要在同一视图中将 MVC 框架的非侵入式 Ajax 支持与其他技术和库混合使用，因为可能会出现一些不良的交互，例如重复或丢失的 Ajax 请求。

### 设置 Ajax 选项

我们可以通过为传递给 `Ajax.BeginForm` 辅助方法的 `AjaxOptions` 对象的属性设置值，来微调 Ajax 请求的行为。在以下各节中，我们将解释每个选项的作用以及它们为何有用。

#### 确保优雅降级

当我们在清单 21-11 中设置启用 Ajax 的表单时，我们传入了希望异步调用的操作方法名称。在我们的示例中，这是 `GetPeopleData` 操作，它会生成一个包含 HTML 片段的局部视图。

这种方法的一个问题是，如果用户禁用了 JavaScript（或使用不支持 JavaScript 的浏览器），它就无法正常工作。在这种情况下，当用户提交表单时，浏览器显示会丢弃当前的 HTML 页面，并用目标操作方法返回的片段替换它。其效果可以在图 21-3 中看到。

![Image](img/9781430242369_Fig21-03.jpg)

*图 21-3\. 在没有浏览器 JavaScript 支持的情况下使用 `Ajax.BeginForm` 辅助方法的效果*

解决此问题的最简单方法是使用 `AjaxOptions.Url` 属性来指定异步请求的目标 URL，而不是将操作名称作为参数传递给 `Ajax.BeginForm` 方法，如清单 21-12 所示。

*清单 21-12\. 使用 `AjaxOptions.Url` 属性确保表单优雅降级*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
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

我们使用了 `Url.Action` 辅助方法来创建一个将调用 `GetPeopleData` 操作的 URL，并使用了仅接受 `AjaxOptions` 参数的 `Ajax.BeginForm` 方法版本。这样做的效果是，如果 JavaScript 未启用，则会创建一个回发到原始操作方法的 `form` 元素，如下所示：

```
<form action="/People/GetPeople" data-ajax="true" data-ajax-mode="replace"
data-ajax-update="#tableBody" data-ajax-url="/People/GetPeopleData" id="form0"
    method="post">
```

如果启用了 JavaScript，那么非侵入式 Ajax 库将从 `data-ajax-url` 属性中获取目标 URL，该属性指向我们的子操作。如果禁用了 JavaScript，那么浏览器将使用常规的表单提交技术，从 `action` 属性中获取目标 URL，该属性指向将生成完整 HTML 页面的操作方法。

![Image](img/square.jpg) **警告** 你可能想知道为什么我们要如此重视那些禁用 JavaScript 的用户。毕竟，谁会这么做呢？事实上，这在两类用户中出奇地普遍。第一类用户是那些非常重视 IT 安全并禁用任何可能被用作攻击基础的用户——JavaScript 多年来一直以这种方式为人所知。第二类用户是大型企业的用户，这些企业以 IT 安全的名义实施极其严格的政策（不过，根据我们的经验，企业 PC 的设置非常糟糕，安全性形同虚设，这些限制只会让用户感到烦恼）。如果你觉得可以忽略 IT 安全专家和为大公司工作的人，那么你可以忽略优雅降级——但是，由于这些用户可能是富有且精通技术的用户，我们总是花时间确保为他们提供支持。

#### 在发出 Ajax 请求时向用户提供反馈

使用 Ajax 的一个缺点是用户无法明显感知到正在发生的事情，因为对服务器的请求是在后台进行的。我们可以通过使用 `AjaxOptions.LoadingElementId` 和 `AjaxOptions.LoadingElementDuration` 属性来告知用户正在执行请求。清单 21-13 展示了我们如何在 `GetPerson.cshtml` 视图文件中应用这些属性。

*清单 21-13\. 使用 `LoadingElementId` 属性向用户提供反馈*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
    };
}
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
```

`AjaxOptions.LoadingElementId` 属性指定了一个隐藏 HTML 元素的 `id` 属性值，该元素将在执行 Ajax 请求时向用户显示。为了演示此功能，我们在视图中添加了一个 `div` 元素，并通过将 CSS `display` 属性设置为 `none` 来将其对用户隐藏。我们给这个 `div` 元素一个值为 `loading` 的 `id` 属性，并将此 `id` 用作 `LoadingElementId` 属性的值，非侵入式 Ajax 功能将在请求期间向用户显示该元素，如图 21-4 所示。`LoadingElementDuration` 属性指定用于向用户显示 `loading` 元素的动画持续时间。我们指定了值 `1000`，表示一秒钟。

![Image](img/9781430242369_Fig21-04.jpg)

*图 21-4\. 在 Ajax 请求期间向用户提供反馈*



#### 在发起请求前提示用户

`AjaxOptions.Confirm` 属性允许我们指定一条消息，用于在每次异步请求前提示用户。用户可以选择继续或取消请求。清单 21-14 展示了我们如何将此属性应用于 `GetPerson.cshtml` 文件。

*清单 21-14. 在发起异步请求前提示用户*

```
...
@{
    ViewBag.Title = "GetPeople";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "Do you wish to request new data?"
    };
}
...
```

添加此代码后，用户每次提交表单时都会收到提示，如图 图 21-5 所示。用户会在*每次*请求时都收到提示，这意味着应谨慎使用此功能，以免惹恼用户。

![Image](img/9781430242369_Fig21-05.jpg)

*图 21-5. 在发起请求前提示用户*

### 创建 Ajax 链接

除了表单，我们还可以使用非侵入式 Ajax 创建 `a` 元素，这些元素将以异步方式被跟踪。其机制与 Ajax 表单的工作方式非常相似。你可以在 清单 21-15 中看到我们如何向 `GetPeople.cshtml` 视图添加 Ajax 链接。

*清单 21-15. 创建支持 Ajax 的链接*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "Do you wish to request new data?"
    };
}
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
@Ajax.ActionLink(role, "GetPeopleData",
new {selectedRole = role},
new AjaxOptions {UpdateTargetId = "tableBody"})
</div>
}
</div>
```

我们使用 `foreach` 循环为 `Role` 枚举定义的每个值调用 `Ajax.ActionLink` 辅助方法，从而创建一组支持 Ajax 的 `a` 元素。生成的 `a` 元素具有与处理表单时看到的相同类型的 `data` 属性，如下所示：

```
...
<a data-ajax="true" data-ajax-mode="replace" data-ajax-update="#tableBody"
    href="/People/GetPeopleData?selectedRole=Guest">Guest</a>
...
```

我们的路由配置没有为 `selectedRole` 变量设置条目，因此为 `href` 属性生成的 URL 使用 URL 的查询字符串部分来指定链接所代表的角色。

你可以在 图 21-6 中看到我们添加到视图中的链接。单击其中一个链接将调用 `GetPersonData` 操作方法，并用返回的 HTML 片段替换 `tbody` 元素的内容。这产生了与本章前面使用支持 Ajax 的表单实现的数据筛选相同的效果。

![Image](img/9781430242369_Fig21-06.jpg)

*图 21-6. 向视图添加支持 Ajax 的链接*

![Image](img/square.jpg)**提示** 你可能需要清除浏览器历史记录才能看到此示例的更改。

#### 确保链接的优雅降级

我们面临与表单相同的支持 Ajax 的链接问题——当浏览器不支持 JavaScript 时，单击其中一个链接只会显示 `GetPeopleData` 操作方法生成的 HTML 片段。

我们通过使用 `AjaxOptions.Url` 属性为 Ajax 请求指定 URL，并将 `GetPeople` 操作指定给 `Ajax.ActionLink` 辅助方法来解决此问题，如 清单 21-16 所示。

*清单 21-16. 创建优雅降级的支持 Ajax 的链接*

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

这就是为什么我们要为每个需要的链接创建一个新的 `AjaxOptions` 对象，而不是使用我们在 Razor 代码块中为 `form` 元素创建的那个。独立的 `AjaxOptions` 允许我们为每个链接指定不同的 `Url` 属性值，并支持非 JavaScript 浏览器的优雅降级。



### 使用 Ajax 回调

`AjaxOptions` 类定义了一组属性，允许我们指定在 Ajax 请求生命周期的各个阶段调用的 JavaScript 函数——这些属性在表 21-3 中进行了描述。

![图片](img/tab_21_3.jpg)

`AjaxOptions` 的每个回调属性都与 jQuery 库支持的 Ajax 事件相对应。我们在表 21-3 中列出了这些 jQuery 事件，供之前使用过 jQuery 的读者参考。你可以通过 [`http://api.jquery.com/jQuery.ajax`](http://api.jquery.com/jQuery.ajax) 了解每个事件及其传递给函数的参数的详细信息。

在清单 21-17 中，你可以看到我们如何使用 `script` 元素定义一些基本的 JavaScript 函数，这些函数将报告 Ajax 请求的进度，并使用表 21-3 中所示的属性将我们的函数指定为 Ajax 事件的处理程序。

*清单 21-17. 使用 Ajax 回调*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "Do you wish to request new data?"
    };
}
```

```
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
```

```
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

我们定义了四个函数，每个回调对应一个。在这个例子中，我们保持事情非常简单，在每个函数中仅向用户显示一条消息。通过这些更改，点击其中一个链接将显示一系列对话框，报告 Ajax 请求的进度，如图 21-7 所示。

![图片](img/9781430242369_Fig21-07.jpg)

*图 21-7. 响应 Ajax 回调而显示的一系列对话框*

为每个回调向用户显示对话框并不是 Ajax 回调最有用的做法，但它确实演示了它们被调用的顺序。我们可以在这些 JavaScript 函数中做任何我们想做的事情——操作 HTML DOM、触发额外的请求等等。回调最有用的用途之一是处理 JSON 数据，我们将在下一节中介绍。

### 使用 JSON

到目前为止，在我们的 Ajax 示例中，服务器渲染了 HTML 片段并将其发送到浏览器。这是一种完全可以接受的技术，但它很冗长（因为我们将 HTML 元素与数据一起发送），并且限制了我们在浏览器中对数据的处理能力。

解决这两个问题的一种方法是使用 *JavaScript 对象表示法*（JSON）格式，这是一种与语言无关的数据表达方式。它源于 JavaScript 语言，但早已独立发展并被广泛使用。在本节中，我们将向你展示如何创建返回 JSON 数据的操作方法，以及如何在浏览器中处理这些数据。

![图片](img/square.jpg)**提示** 在第 25 章中，我们描述了 Web API 功能，这是一种创建 Web 服务的替代方法。



#### 为控制器添加 JSON 支持

MVC 框架使得创建生成 JSON 数据而非 HTML 的操作方法变得非常简单。你可以在清单 21-18 中看到我们是如何在 `People` 控制器中添加这样一个操作方法的。

*清单 21-18\. 返回 JSON 数据的操作方法*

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
            new Person {FirstName = "Steven", LastName = "Sanderson", Role = Role.Admin},
            new Person {FirstName = "Jacqui", LastName = "Griffyth", Role = Role.User},
            new Person {FirstName = "John", LastName = "Smith", Role = Role.User},
            new Person {FirstName = "Anne", LastName = "Jones", Role = Role.Guest}
        };

        public ActionResult Index() {
            return View();
        }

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
    }
}
```

由于我们希望以两种不同格式（HTML 和 JSON）呈现相同的数据，我们对控制器进行了重构，使其包含一个公共的（且为 `private` 的）`GetData` 方法，该方法负责执行过滤操作。

我们添加了一个名为 `GetPeopleDataJson` 的新操作方法，它返回一个 `JsonResult` 对象。这是一种特殊的 `ActionResult`，它告诉视图引擎我们希望向客户端返回 JSON 数据，而不是 HTML。（你可以在第 15 章中了解更多关于 `ActionResult` 类及其在 MVC 框架中所扮演角色的信息）。

我们通过在操作方法中调用 `Json` 方法来创建 `JsonResult`，并将我们希望转换为 JSON 格式的数据传递给它，如下所示：

```
...
return Json(data, JsonRequestBehavior.AllowGet);
...
```

在本例中，我们还传入了 `JsonRequestBehavior` 枚举中的 `AllowGet` 值。默认情况下，JSON 数据仅会响应 `POST` 请求发送，但通过将此值作为参数传递给 `Json` 方法，我们告诉 MVC 框架也要响应 `GET` 请求。

![Image](img/square.jpg) **警告**     仅当返回的数据不是私密数据时，才应使用 `JsonRequestBehavior.AllowGet`。由于许多 Web 浏览器存在安全问题，第三方站点有可能拦截你响应 GET 请求返回的 JSON 数据，这就是 `JsonResult` 默认不响应 GET 请求的原因。在大多数情况下，你可以改用 POST 请求来检索 JSON 数据，从而避免此问题。更多信息，请参阅 [`http://haacked.com/archive/2009/06/25/json-hijacking.aspx`](http://haacked.com/archive/2009/06/25/json-hijacking.aspx)。

#### 在浏览器中处理 JSON

为了处理从 MVC 框架应用服务器检索到的 JSON，我们使用 `AjaxOptions` 类中的 `OnSuccess` 回调属性指定了一个 JavaScript 函数。在清单 21-19 中，你可以看到我们如何更新了 `GetPerson.cshtml` 视图文件，移除了上一节中定义的处理函数，并使用 `OnSuccess` 回调来处理 JSON 数据。

*清单 21-19\. 在 GetPerson 视图中处理 JSON 数据*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tableBody",
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        Confirm = "Do you wish to request new data?"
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
                    Url = Url.Action("GetPeopleDataJson", new {selectedRole = role}),
                    OnSuccess = "processData"
                })
        </div>
    }
</div>
```

我们定义了一个名为 `processData` 的新函数，其中包含一些基本的 jQuery 代码，用于处理 JSON 对象，并利用它们创建填充表格所需的 `tr` 和 `td` 元素。

![Image](img/square.jpg)**提示** 本书不深入介绍 jQuery，因为它本身就是一个庞大的主题。不过我们非常喜欢 jQuery，如果你想了解更多，Adam 撰写了 *Pro jQuery*（Apress，2012 年）。

请注意，我们已经从为链接创建的 `AjaxOptions` 对象中移除了 `UpdateTargetId` 属性的值。如果你忘记这样做，非侵入式 Ajax 功能将尝试将从服务器检索到的 JSON 数据视为 HTML 进行处理。你通常可以通过目标元素的内容被移除但未被新数据替换这一现象来判断是否发生了这种情况。

你可以通过启动应用程序，导航到 `/People/GetPerson` URL，并点击其中一个链接来查看切换到 JSON 后的结果。如图 21-8 所示，我们并没有得到完全正确的结果——特别是表格的 `Role` 列中显示的信息不正确。我们将在下一节解释为什么会发生这种情况，并向你展示如何修正它。

![Image](img/9781430242369_Fig21-08.jpg)

*图 21-8\. 使用 JSON 数据而非 HTML 片段*



#### 准备编码数据

当我们在 `GetPeopleDataJson` 操作方法中调用 `Json` 方法时，我们让 MVC 框架自行决定如何将 `People` 对象编码为 JSON 格式。MVC 框架对我们的模型没有特殊的洞察力，因此它会尽力猜测需要做什么。以下是 MVC 框架在 JSON 中表示单个 `Person` 对象的方式：

```
{"PersonId":0,"FirstName":"Adam","LastName":"Freeman",
   "BirthDate":"\/Date(62135596800000)\/","HomeAddress":null,"IsApproved":false,"Role":0}
```

看起来有点混乱，但结果实际上相当巧妙——只是不完全符合我们的要求。首先，`Person` 类定义的所有属性都出现在 JSON 中，即使我们在 `People` 控制器中没有为其中一些属性赋值。在某些情况下，使用了该类型的默认值（例如，`IsApproved` 使用了 `false`），而在其他情况下则使用了 `null`（例如 `HomeAddress`）。某些值被转换为 JavaScript 易于解释的形式，例如 `BirthDate` 属性，但其他值处理得并不理想——例如，`Role` 属性使用了 `0` 而不是 `Admin`。

**查看 JSON 数据**

查看操作方法返回的 JSON 数据会很有用，最简单的方法是在浏览器中输入指向该操作方法的 URL，如下所示：

`http://localhost:57520/People/GetPeopleJson?selectedRole=Admin`

你几乎可以在任何浏览器中执行此操作，但大多数浏览器会强制你先保存并打开一个文本文件，然后才能看到 JSON 内容。我们喜欢使用 Google Chrome 浏览器来执行此操作，因为它会在主浏览器窗口中直接显示 JSON 数据，这使过程稍微快一些，并且意味着你不会最终打开几十个文本文件窗口。我们还推荐 Fiddler (`www.fiddler2.com`)，它是一个出色的 Web 调试代理，允许你深入查看浏览器和服务器之间发送的数据细节。

MVC 框架已经做出了不错的尝试，但我们最终向浏览器发送了后续不会使用的属性，并且 `Role` 值对我们没有用处。这是依赖默认 JSON 编码时的典型情况，通常需要对要发送给客户端的数据进行一些准备。

在清单 21-20 中，你可以看到我们如何修改了 `People` 控制器中的 `GetPersonDataJson` 操作方法，以准备传递给 `Json` 方法的数据。

*清单 21-20. 准备用于 JSON 编码的数据对象*

```
public JsonResult GetPeopleDataJson(string selectedRole = "All") {
    var data = GetData(selectedRole).Select(p => new {
        FirstName = p.FirstName,
        LastName = p.LastName,
        Role = Enum.GetName(typeof(Role), p.Role)
    });
    return Json(data, JsonRequestBehavior.AllowGet);
}
```

我们使用 LINQ 创建了一个新对象序列，这些对象仅包含 `Person` 对象中的 `FirstName` 和 `LastName` 属性，以及 `Role` 值的字符串表示形式。此更改的效果是，我们得到的 JSON 数据只包含我们想要的属性，并且以对我们的 jQuery 代码更有用的方式表示，如下所示：

```
{"FirstName":"Adam","LastName":"Freeman","Role":"Admin"}
```

图 21-9 显示了浏览器中输出的变化。当然，你无法判断未使用的属性是否未被发送，但你可以看到 `Role` 列包含了正确的值。

![图片](img/9781430242369_Fig21-09.jpg)

*图 21-9. 准备用于 JSON 编码的数据对象的效果*

![图片](img/square.jpg) **提示** 你可能需要清除浏览器历史记录才能看到此示例的更改。

#### 在操作方法中检测 Ajax 请求

我们的控制器目前包含两个操作方法，以便支持对 HTML 和 JSON 数据的请求。这通常是我们构建控制器的方式，因为我们喜欢大量简短且简单的操作，但你不必以这种方式工作。MVC 框架提供了一种检测 Ajax 请求的简单方法，这意味着你可以创建一个处理多种数据格式的单一操作方法。在清单 21-21 中，你可以看到我们如何重构了 `Person` 控制器，使其包含一个同时处理 JSON 和 HTML 的单一操作。

*清单 21-21. 创建处理 JSON 和 HTML 请求的单一操作方法*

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
            new Person {FirstName = "Steven", LastName = "Sanderson", Role = Role.Admin},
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

我们使用了 `Request.IsAjaxRequest` 方法来检测 Ajax 请求，如果结果为 `true`，则提供 JSON 格式。在采用此方法之前，你应该了解几个限制。

首先，如果浏览器在其请求中包含了 `X-Requested-With` 标头并将其值设置为 `XMLHttpRequest`，则 `IsAjaxRequest` 方法返回 `true`。这是一个广泛使用的约定，但并非通用，因此你应该考虑用户是否可能在不设置此标头的情况下发出需要 JSON 数据的请求。

第二个限制是，它假设所有 Ajax 请求都需要 JSON 数据。将请求的发出方式与客户端寻求的数据格式分开，可能对你的应用程序更有利。这是我们偏好的方法，也是我们倾向于为不同数据格式定义单独操作方法的原因。

我们还需要对 `GetPerson.cshtml` 视图进行两项更改，以支持单一操作方法，如清单 21-22 所示。

*清单 21-22. 更改 GetPerson.cshtml 视图以支持单一数据操作方法*

```
@using HelperMethods.Models
@model string
@{
    ViewBag.Title = "GetPeople";
    AjaxOptions ajaxOpts = new AjaxOptions {
        Url = Url.Action("GetPeopleData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 1000,
        OnSuccess = "processData"
    };
}
```



```html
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
            new [] {"全部"}.Concat(Enum.GetNames(typeof(Role)))))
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

第一个改动是针对我们用于启用 Ajax 的 `form` 的 `AjaxOptions` 对象。由于我们无法再通过 Ajax 请求接收 HTML 片段，因此不得不使用为 Ajax 链接创建的同一个 `processData` 函数来处理 JSON 服务器响应。第二个改动是针对我们为链接创建的 `AjaxOptions` 对象的 `Url` 属性值。`GetPeopleDataJson` 操作已不复存在，我们转而使用 `GetPeopleData` 操作。

### 总结

在本章中，我们探讨了 MVC 框架的非侵入式 Ajax 功能，它让我们能够以简单优雅的方式利用 jQuery 库的功能，而无需在视图中添加大量代码。如果你能处理 HTML 片段，那么完全不需要在视图中添加任何 JavaScript 代码——但我们喜欢使用 JSON，这意味着我们往往需要编写一些小型 JavaScript 函数，利用 jQuery 处理数据并生成所需的 HTML 元素。在下一章中，我们将介绍 MVC 框架中最有趣且最有用的方面之一：模型绑定。

## 第 22 章

![图片](img/3squ.jpg)

## 模型绑定

*模型绑定*是利用浏览器在 HTTP 请求中发送的数据创建 .NET 对象的过程。每当我们定义带有参数的操作方法时，我们都在依赖模型绑定过程——参数对象就是由模型绑定创建的。在本章中，我们将向你展示模型绑定系统的工作原理，并演示为高级用途对其进行自定义所需的技术。

### 准备示例项目

在本章中，我们使用`基本`模板选项创建了一个名为 `MvcModels` 的新 Visual Studio MVC 项目。我们将使用与前几章相同的模型类，因此在 `Models` 文件夹中创建一个名为 `Person.cs` 的新类文件，并确保其内容与清单 22-1 所示一致。

*清单 22-1. /Models/Person.cs 类文件的内容*

```csharp
using System;

namespace MvcModels.Models {

    public class Person {
        public int PersonId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public DateTime BirthDate { get; set; }
        public Address HomeAddress { get; set; }
        public bool IsApproved { get; set; }
        public Role Role { get; set; }
    }

    public class Address {
        public string Line1 { get; set; }
        public string Line2 { get; set; }
        public string City { get; set; }
        public string PostalCode { get; set; }
        public string Country { get; set; }
    }

    public enum Role {
        Admin,
        User,
        Guest
    }
}
```

我们还定义了一个 `Home` 控制器，如清单 22-2 所示。该控制器定义了一些示例 `Person` 对象，并定义了 `Index` 操作，允许我们通过 `PersonId` 属性的值选择单个 `Person`。

*清单 22-2. Home 控制器*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private Person[] personData = {
            new Person {PersonId = 1, FirstName = "Adam", LastName = "Freeman",
                Role = Role.Admin},
            new Person {PersonId = 2, FirstName = "Steven", LastName = "Sanderson",
                Role = Role.Admin},
            new Person {PersonId = 3, FirstName = "Jacqui", LastName = "Griffyth",
                Role = Role.User},
            new Person {PersonId = 4, FirstName = "John", LastName = "Smith",
                Role = Role.User},
            new Person {PersonId = 5, FirstName = "Anne", LastName = "Jones",
                Role = Role.Guest}
        };

        public ActionResult Index(int id) {
            Person dataItem = personData.Where(p => p.PersonId == id).First();
            return View(dataItem);
        }
    }
}
```

我们创建了一个名为 `/Views/Home/Index.cshtml` 的视图文件来支持该操作方法。你可以在清单 22-3 中看到该文件的内容。我们使用了模板化显示辅助器来展示 `Person` 视图模型的部分属性值。

*清单 22-3. /Views/Home/Index.cshtml 文件的内容*

```html
@model MvcModels.Models.Person
@{
    ViewBag.Title = "Index";
}
<h2>人员</h2>
<div><label>ID:</label>@Html.DisplayFor(m => m.PersonId)</div>
<div><label>名:</label>@Html.DisplayFor(m => m.FirstName)</div>
<div><label>姓:</label>@Html.DisplayFor(m => m.LastName)</div>
<div><label>角色:</label>@Html.DisplayFor(m => m.Role)</div>
```

最后，我们在 `/Content/Site.css` 文件中添加了一些 CSS 样式，如清单 22-4 所示。

*清单 22-4. 为 Site.css 文件添加的额外样式*

```css
...
label { display: inline-block; width: 100px; font-weight:bold; margin: 5px;}
form  label { float: left;}
input.text-box { float: left; margin: 5px;}
button[type=submit] { margin-top: 5px; float: left; clear: left;}
form  div {clear: both;}
...
```



### 理解模型绑定

模型绑定是 HTTP 请求与定义操作方法（action methods）的 C#方法之间的一座优雅桥梁。大多数 MVC 框架应用程序都在一定程度上依赖模型绑定，包括我们在上一节中创建的简单示例应用程序。要查看模型绑定的工作过程，请启动应用程序并导航至`/Home/Index/1`。结果如图 22-1 所示。

![图片](img/9781430242369_Fig22-01.jpg)

*图 22-1. 模型绑定的简单演示*

我们的 URL 包含了我们想要查看的`Person`对象的`PersonId`属性值，如下所示：

`/Home/Index/`**`1`**

MVC 框架将该 URL 部分进行转换，并在调用`Home`控制器类中的`Index`方法来处理请求时，将其用作参数：

```
...
public ActionResult Index(int id) {
...
```

URL 段被转换为`int`方法参数的过程就是模型绑定的一个示例。在接下来的章节中，我们将展示这个简单演示所启动的过程，然后继续解释一些更复杂的模型绑定特性。导致模型绑定的过程始于路由引擎接收并处理请求。我们没有更改示例应用程序的路由配置，Visual Studio 添加到`/App_Start/RouteConfig.cs`文件中的默认路由被用于处理该请求。提醒一下，您可以在清单 22-5 中看到默认路由。

*清单 22-5. Visual Studio 添加到 MVC 应用程序的默认路由*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace MvcModels {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional }
            );
        }
    }
}
```

我们在第 13 章中详细描述了路由是如何定义和工作的，因此这里不再重复。对于模型绑定过程而言，重要的部分是`id`可选段变量。当我们导航到`/Home/Index/1` URL 时，URL 的最后一段（指定了我们感兴趣的`Person`对象）被分配给`id`路由变量。

我们在第 15 章中介绍的操作调用器（action invoker）利用路由信息确定需要`Index`操作方法（action method）来处理请求，但在为方法参数提供有用的值之前，它无法调用`Index`方法。

默认的操作调用器`ControllerActionInvoker`（我们在第 15 章中介绍过）依赖于*模型绑定器（model binders）*来生成调用操作所需的数据对象。模型绑定器由`IModelBinder`接口定义，如清单 22-6 所示。我们将在本章后面回到这个接口，届时将向您展示如何创建自定义模型绑定器。

*清单 22-6. IModelBinder 接口*

```
namespace System.Web.Mvc {

    public interface IModelBinder {
        object BindModel(ControllerContext controllerContext,
            ModelBindingContext bindingContext);
    }
}
```

一个 MVC 应用程序中可以有多个模型绑定器，每个绑定器可以负责绑定一种或多种模型类型。当操作调用器需要调用操作方法时，它会查看该方法定义的参数，并为每个参数的类型找到负责的模型绑定器。

对于我们的简单示例，操作调用器会检查`Index`方法，发现它有一个`int`参数。然后它会定位负责`int`值的绑定器，并调用其`BindModel`方法。

模型绑定器负责提供一个可用于调用`Index`方法的`int`值。这通常意味着转换请求数据的某些元素（例如表单或查询字符串值），但 MVC 框架对数据获取方式没有任何限制。

我们将在本章后面向您展示一些自定义绑定器的示例。我们还将向您展示传递给`IModelBinder.BindModel`方法的`ModelBindingContext`类的一些特性。

### 使用默认模型绑定器

尽管应用程序可以定义自定义模型绑定器，但大多数应用程序仅依赖内置的绑定器类`DefaultModelBinder`。当操作调用器找不到用于绑定类型的自定义绑定器时，就会使用这个绑定器。默认情况下，此模型绑定器会搜索四个位置（如表 22-1 所示）以查找与正在绑定的参数名称匹配的数据。

![图片](img/tab_22_1.jpg)

这些位置按顺序搜索。例如，在我们的简单示例中，`DefaultModelBinder`按如下方式查找`id`参数的值：

1.  `Request.Form["id"]`
2.  `RouteData.Values["id"]`
3.  `Request.QueryString["id"]`
4.  `Request.Files["id"]`

一旦找到值，搜索就会停止。在我们的示例中，表单数据搜索未成功，但找到了一个名称正确的路由变量。这意味着查询字符串和上传文件的名称将根本不会被搜索。

![图片](img/square.jpg) **提示**   当依赖默认模型绑定器时，确保操作方法的参数与您要查找的数据属性相匹配非常重要。我们的示例应用程序之所以能工作，是因为操作方法参数的名称与路由变量的名称相对应。例如，如果我们把操作方法参数命名为`personId`，默认模型绑定器将无法找到匹配的数据值，我们的请求就会失败。



#### 绑定到简单类型

在处理简单参数类型时，`DefaultModelBinder` 会尝试使用 `System.ComponentModel.TypeDescriptor` 类将从请求数据中获取的字符串值转换为参数类型。如果该值无法转换——例如，我们为需要 `int` 值的参数提供了 `apple` 这个值，那么 `DefaultModelBinder` 将无法绑定到该模型。

你可以通过启动示例应用程序并导航到 URL `/Home/Index/apple` 来查看由此产生的问题。图 22-2 展示了服务器的响应。

![Image](img/9781430242369_Fig22-02.jpg)

*图 22-2\. 处理模型属性时出错*

默认模型绑定器有点固执——它发现需要一个 `int` 值，于是尝试将我们提供的值 `apple` 转换为 `int`，这导致了图中所示的错误。

我们可以通过使用可为 `null` 的类型来简化模型绑定器的工作，这种类型提供了一个回退方案。可空 `int` 参数不要求必须提供数值，而是允许模型绑定器在调用操作时选择将操作方法参数设置为 `null`。你可以在清单 22-7 中看到我们如何将可为 null 的类型应用于 `Index` 操作。

*清单 22-7\. 为操作方法参数使用可为 null 的类型*

```
...
public ActionResult Index(int? id) {
    Person dataItem = personData.Where(p => p.PersonId == id).First();
    return View(dataItem);
}
...
```

如果你运行应用程序并导航到 `/Home/Index/apple`，你会发现我们只解决了部分问题，如图 22-3 所示。

![Image](img/9781430242369_Fig22-03.jpg)

*图 22-3\. 请求 null 值*

我们改变了问题的性质——模型绑定器能够使用 `null` 作为 `Index` 方法的 `id` 参数值，但操作方法内部的代码并未检查 `null` 值。

我们可以通过显式检查 `null` 值来解决这个问题，但也可以为参数设置一个默认值，用于替代 null。你可以在清单 22-8 中看到我们如何为 `Index` 操作方法应用默认参数值。

*清单 22-8\. 为 Index 操作方法应用默认参数值*

```
...
public ActionResult Index(int id = 1) {
    Person dataItem = personData.Where(p => p.PersonId == id).First();
    return View(dataItem);
}
...
```

每当模型绑定器无法找到 `id` 参数的值时，就会使用默认值 `1`，这会产生选择 `PersonId` 属性值为 1 的 `Person` 对象的效果，如图 22-4 所示。

![Image](img/9781430242369_Fig22-04.jpg)

*图 22-4\. 在操作方法中使用默认参数值的效果*

![Image](img/square.jpg) **提示**   请记住，我们解决了模型绑定器的非数值问题，但仍然可能获得一些 `int` 值，而 `Home` 控制器并未为这些值定义有效的 `Person` 对象。例如，模型绑定器会顺利地将 URL `/Home/Index/-1` 和 `/Home/Index/500` 的最后一段转换为 `int` 值。这将允许操作方法使用真实值调用 `Index` 方法，但由于我们在示例代码中未执行任何额外检查，仍然会导致错误。我们建议你关注操作方法可能接收的参数值范围，并进行相应测试。

**区分区域性的解析**

`DefaultModelBinder` 类使用不同的区域性设置来转换来自请求数据不同区域的类型。从 URL（路由和查询字符串数据）获取的值使用不区分区域性的解析进行转换，而从表单数据获取的值则考虑区域性进行转换。

这导致的最常见问题与 `DateTime` 值有关。不区分区域性的日期预期采用通用格式 `yyyy-mm-dd`。表单日期值预期采用服务器指定的格式。这意味着，设置为英国区域性的服务器预期日期格式为 `dd-mm-yyyy`，而设置为美国区域性的服务器则预期格式为 `mm-dd-yyyy`，不过在这两种情况下，`yyyy-mm-dd` 格式也是可以接受的。

如果日期值格式不正确，则无法转换。这意味着我们必须确保 URL 中包含的所有日期都以通用格式表示。在处理用户提供的日期值时，我们也必须小心——默认绑定器假定用户将使用服务器区域性的格式来表达日期，这在拥有国际用户的 MVC 应用程序中并不总是成立。



### 绑定到复杂类型

当操作方法参数是复杂类型（即任何无法使用 `TypeConverter` 类进行转换的类型）时，`DefaultModelBinder` 类会使用反射来获取其公共属性集，然后依次绑定到每个属性。

为了演示其工作原理，我们在 `Home` 控制器中添加了两个新的操作方法，如清单 22-9 所示。

*清单 22-9. 向 Home 控制器添加新的操作方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private Person[] personData = {
            new Person {PersonId = 1, FirstName = "Adam", LastName = "Freeman",
                Role = Role.Admin},
            new Person {PersonId = 2, FirstName = "Steven", LastName = "Sanderson",
                Role = Role.Admin},
            new Person {PersonId = 3, FirstName = "Jacqui", LastName = "Griffyth",
                Role = Role.User},
            new Person {PersonId = 4, FirstName = "John", LastName = "Smith",
                Role = Role.User},
            new Person {PersonId = 5, FirstName = "Anne", LastName = "Jones",
                Role = Role.Guest}
        };

        public ActionResult Index(int id = 1) {
            Person dataItem = personData.Where(p => p.PersonId == id).First();
            return View(dataItem);
        }

        public ActionResult CreatePerson() {
            return View(new Person());
        }

        [HttpPost]
        public ActionResult CreatePerson(Person model) {
            return View("Index", model);
        }
    }
}
```

不带任何参数的 `CreatePerson` 重载会创建一个新的 `Person` 对象并将其传递给视图方法，这会导致渲染 `/Views/Home/CreatePerson.cshtml` 视图，你可以在清单 22-10 中看到该视图。

*清单 22-10. CreatePerson.cshtml 视图文件*

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "CreatePerson";
}
<h2>Create Person</h2>
@using(Html.BeginForm()) {
    <div>@Html.LabelFor(m => m.PersonId)@Html.EditorFor(m=>m.PersonId)</div>
    <div>@Html.LabelFor(m => m.FirstName)@Html.EditorFor(m=>m.FirstName)</div>
    <div>@Html.LabelFor(m => m.LastName)@Html.EditorFor(m=>m.LastName)</div>
    <div>@Html.LabelFor(m => m.Role)@Html.EditorFor(m=>m.Role)</div>
    <button type="submit">Submit</button>
}
```

此视图为我们正在处理的 `Person` 对象中的属性渲染了一组简单的标签和编辑器，并包含一个表单元素，该元素将编辑器数据回发到带有 `HttpPost` 属性的 `CreatePerson` 操作方法。这会重用 `/Views/Home/Index.cshtml` 视图来显示表单包含的数据。你可以通过启动应用程序并导航到 `/Home/CreatePerson` 来查看新操作方法的工作方式，如图 22-5 所示。

![Image](img/9781430242369_Fig22-05.jpg)

*图 22-5. 使用 CreatePerson 操作方法*

当我们把表单回发到 `CreatePerson` 方法时，就创建了一种不同类型的模型绑定情况。默认模型绑定器发现我们的操作方法需要一个 `Person` 对象，并依次处理每个属性。对于每个简单类型属性，绑定器会尝试定位一个请求值，就像上一个示例中那样。因此，例如，当遇到 `PersonId` 属性时，绑定器会查找 `PersonId` 数据值，它会在请求的表单数据中找到该值。

如果某个属性需要另一个复杂类型，则会对新类型重复此过程——获取其公共属性集，然后绑定器尝试为所有这些属性查找值。区别在于属性名称是嵌套的。例如，`Person` 类的 `HomeAddress` 属性是 `Address` 类型，如清单 22-11 所示。

*清单 22-11. 嵌套模型类*

```
...
public class Address {
    public string Line1 { get; set; }
    public string Line2 { get; set; }
    public string City { get; set; }
    public string PostalCode { get; set; }
    public string Country { get; set; }
}
...
```

当查找 `Line1` 属性的值时，模型绑定器会查找 `HomeAddress.Line1` 的值——即模型对象中的属性名称与属性类型中的属性名称的组合。

#### 创建易于绑定的 HTML

使用前缀意味着我们必须设计考虑到这些前缀的视图——尽管辅助方法使这变得相对容易。在清单 22-12 中，你可以看到我们如何更新了 `CreatePerson.cshtml` 视图文件，以便捕获 `Address` 类型的一些属性。

*清单 22-12. 更新 CreatePerson.cshtml 视图以捕获地址详细信息*

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "CreatePerson";
}
<h2>Create Person</h2>
@using(Html.BeginForm()) {
    <div>@Html.LabelFor(m => m.PersonId)@Html.EditorFor(m=>m.PersonId)</div>
    <div>@Html.LabelFor(m => m.FirstName)@Html.EditorFor(m=>m.FirstName)</div>
    <div>@Html.LabelFor(m => m.LastName)@Html.EditorFor(m=>m.LastName)</div>
    <div>@Html.LabelFor(m => m.Role)@Html.EditorFor(m=>m.Role)</div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.City)
        @Html.EditorFor(m=> m.HomeAddress.City)
    </div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.Country)
        @Html.EditorFor(m=> m.HomeAddress.Country)
    </div>
    <button type="submit">Submit</button>
}
```

我们使用了强类型的 `EditorFor` 辅助方法，并指定了要从 `HomeAddress` 属性编辑的属性。该辅助方法会自动将 `input` 元素的 `name` 属性设置为与默认模型绑定器使用的格式相匹配，如下所示：

```
...
<input class="text-box single-line" id="HomeAddress_Country" name="HomeAddress.Country"
    type="text" value="" />
...
```

由于这个巧妙的功能，我们无需采取任何特殊操作来确保模型绑定器能够为 `HomeAddress` 属性创建我们的 `Address` 对象。我们可以通过编辑 `/Views/Home/Index.cshtml` 视图，在从表单提交时显示 `HomeAddress` 属性来演示这一点，如清单 22-13 所示。

*清单 22-13. 显示 HomeAddress.City 和 HomeAddress.Country 属性*

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "Index";
}
<h2>Person</h2>
<div><label>ID:</label>@Html.DisplayFor(m => m.PersonId)</div>
<div><label>First Name:</label>@Html.DisplayFor(m => m.FirstName)</div>
<div><label>Last Name:</label>@Html.DisplayFor(m => m.LastName)</div>
<div><label>Role:</label>@Html.DisplayFor(m => m.Role)</div>
<div><label>City:</label>@Html.DisplayFor(m => m.HomeAddress.City)</div>
<div><label>Country:</label>@Html.DisplayFor(m => m.HomeAddress.Country)</div>
```

如果你启动应用程序并导航到 `/Home/CreatePerson` URL，你可以为 `City` 和 `Country` 属性输入值，并通过提交表单来检查它们是否已绑定到模型对象，如图 22-6 所示。

![Image](img/9781430242369_Fig22-06.jpg)

*图 22-6. 绑定到复杂对象中的属性*



#### 指定自定义前缀

有时，你生成的 HTML 与某一类对象相关，但希望将其绑定到另一类对象。这意味着包含视图的前缀将与模型绑定器期望的结构不匹配，从而导致数据无法被正确处理。

为了演示这种情况，我们在 `Models` 文件夹中创建了一个名为 `AddressSummary.cs` 的新类文件。你可以在清单 22-14 中查看该文件的内容。

*清单 22-14\. AddressSummary.cs 类文件的内容*

```
namespace MvcModels.Models {
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

我们在 `Home` 控制器中添加了一个使用 `AddressSummary` 类的新操作方法，如清单 22-15 所示。

*清单 22-15\. 向 Home 控制器添加新的操作方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

        // ...为简洁起见，清单中省略了其他语句...

        public ActionResult DisplaySummary(AddressSummary summary) {
            return View(summary);
        }
    }
}
```

我们的新操作方法名为 `DisplaySummary`。它有一个 `AddressSummary` 参数，并将其传递给 `View` 方法。该方法的视图名为 `DisplaySummary.cshtml`。我们在 `/Views/Home` 文件夹中创建了它。你可以在清单 22-16 中查看该视图的内容。

*清单 22-16\. DisplaySummary.cshtml 视图*

```
@model MvcModels.Models.AddressSummary
@{
    ViewBag.Title = "DisplaySummary";
}
<h2>Address Summary</h2>
<div><label>City:</label>@Html.DisplayFor(m => m.City)</div>
<div><label>Country:</label>@Html.DisplayFor(m => m.Country)</div>
```

这是一个非常简单的视图，仅显示 `AddressSummary` 类定义的两个属性的值。为了演示绑定到不同模型类型时前缀的问题，我们将修改 `/Views/Home/CreatePerson.cshtml` 文件中 `BeginForm` 辅助方法的调用，使表单提交到新的 `DisplaySummary` 操作方法，如清单 22-17 所示。

*清单 22-17\. 更改 CreatePerson.cshtml 视图中表单的目标*

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "CreatePerson";
}
<h2>Create Person</h2>
@using(Html.BeginForm("DisplaySummary", "Home")) {
    <div>@Html.LabelFor(m => m.PersonId)@Html.EditorFor(m=>m.PersonId)</div>
    <div>@Html.LabelFor(m => m.FirstName)@Html.EditorFor(m=>m.FirstName)</div>
    <div>@Html.LabelFor(m => m.LastName)@Html.EditorFor(m=>m.LastName)</div>
    <div>@Html.LabelFor(m => m.Role)@Html.EditorFor(m=>m.Role)</div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.City)
        @Html.EditorFor(m=> m.HomeAddress.City)
    </div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.Country)
        @Html.EditorFor(m=> m.HomeAddress.Country)
    </div>    
    <button type="submit">Submit</button>
}
```

启动应用程序并导航到 `/Home/CreatePerson` URL 时，你会看到问题所在。提交表单后，你为 `City` 和 `Country` 属性输入的值不会显示在 `DisplaySummary` 视图生成的 HTML 中。

问题在于表单中的 `name` 属性带有 `HomeAddress` 前缀，而模型绑定器在尝试绑定 `AddressSummary` 类型时并不会查找这个前缀。我们可以通过将 `Bind` 属性应用于操作方法参数来解决此问题，该属性用于告知绑定器应查找哪个前缀，如清单 22-18 所示。

*清单 22-18\. 将 Bind 属性应用于操作方法参数*

```
...
public ActionResult DisplaySummary([Bind(Prefix="HomeAddress")]AddressSummary summary) {
    return View(summary);
}
...
```

语法有点繁琐，但效果非常实用。在填充 `AddressSummary` 对象的属性时，模型绑定器会在请求中查找 `HomeAddress.City` 和 `HomeAddress.Country` 数据值。在此示例中，我们为 `Person` 对象的属性显示了编辑器，但在提交表单数据时，使用了模型绑定器来创建 `AddressSummary` 类的实例，如图 22-7 所示。对于一个简单问题来说，这似乎需要很长的设置过程，但绑定到不同类型对象的需求实际上非常常见，你在项目中很可能会用到这种技术。

![Image](img/9781430242369_Fig22-07.jpg)

*图 22-7\. 绑定到不同对象类型的属性*

#### 选择性绑定属性

假设 `AddressSummary` 类的 `Country` 属性特别敏感，我们不希望用户能够为其指定值。我们首先可以阻止用户看到该属性，甚至可以使用第 20 章中展示的属性，或者干脆不在视图中为该属性添加编辑器，从而阻止该属性包含在发送到浏览器的 HTML 中。

然而，恶意用户可以在提交表单数据时简单地编辑发送到服务器的表单数据，并选择他们想要的 `Country` 属性值。我们真正想做的是告诉模型绑定器不要从请求中绑定 `Country` 属性的值，这可以通过在操作方法参数上使用 `Bind` 属性来实现。在清单 22-19 中，你可以看到我们如何使用该属性来阻止用户在 `Home` 控制器的 `DisplaySummary` 操作方法中为 `Country` 属性提供值。

*清单 22-19\. 从模型绑定中排除属性*

```
...
public ActionResult DisplaySummary(
[Bind(Prefix="HomeAddress", Exclude="Country")]AddressSummary summary) {
    return View(summary);
}
...
```

`Bind` 属性的 `Exclude` 属性允许你从模型绑定过程中排除属性。你可以通过导航到 `/Home/CreatePerson` URL，输入一些数据并提交表单来查看效果。你会看到 `Country` 属性没有显示数据。（作为替代方案，你可以使用 `Include` 属性来指定模型中应绑定的属性；所有其他属性将被忽略）。

当 `Bind` 属性应用于操作方法参数时，它仅影响为该操作方法绑定的该类实例；所有其他操作方法将继续尝试绑定参数类型定义的所有属性。如果你想产生更广泛的效果，可以将 `Bind` 属性应用于模型类本身，如清单 22-20 所示，我们将 `Bind` 方法应用于 `AddressSummary` 类，以便仅将 `City` 属性包含在绑定过程中。

*清单 22-20\. 将 Bind 属性应用于模型类*

```
using System.Web.Mvc;

namespace MvcModels.Models {
    [Bind(Include="City")]
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

当 `Bind` 属性同时应用于模型类*和*操作方法参数时，仅当两个应用都不排除该属性时，该属性才会被包含在绑定过程中。这意味着，通过向操作方法参数应用限制较少的策略，无法覆盖应用于模型类的策略。



### 绑定到数组和集合

默认模型绑定器包含一些出色的支持，可将请求数据绑定到数组和集合。在接下来的章节中，我们将演示这些功能，然后继续向您展示如何自定义模型绑定过程。

#### 绑定到数组

默认模型绑定器的一个优雅特性是它如何支持作为数组的操作方法参数。为了演示这一点，我们在`Home`控制器中添加了一个名为`Names`的新方法，您可以在清单 22-21 中看到它。

*清单 22-21. 向 Home 控制器添加 Names 操作方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

        // ...为简洁起见，清单中省略了其他语句

        public ActionResult Names(string[] names) {
            names = names ?? new string[0];
            return View(names);
        }
    }
}
```

`Names`操作方法接受一个名为`names`的`string`数组参数。模型绑定器会查找任何名为`names`的数据项，并创建一个包含这些值的数组。

![图片](img/square.jpg) **提示** 请注意，在此示例中，我们必须在操作方法中检查参数是否为 null。您只能使用常量或字面值作为参数的默认值。

在清单 22-22 中，您可以看到我们创建的`/Views/Home/Names.cshtml`视图文件，用于展示数组绑定。

*清单 22-22. Names.cshtml 文件的内容*

```
@model string[]
@{
    ViewBag.Title = "Names";
}
<h2>Names</h2>
@if (Model.Length == 0) {
    using(Html.BeginForm()) {
        for (int i = 0; i < 3; i++) {
            <div><label>@(i + 1):</label>@Html.TextBox("names")</div>
        }
        <button type="submit">Submit</button>
    }
} else {
    foreach (string str in Model) {
        <p>@str</p>
    }
    @Html.ActionLink("Back", "Names");
}
```

此视图根据视图模型中项目的数量显示不同的内容。如果没有项目，则显示一个包含三个相同`input`元素的表单，如下所示：

```
...
<form action="/Home/Names" method="post">            
<div><label>1:</label><input id="names" name="names" type="text" value="" /></div>
<div><label>2:</label><input id="names" name="names" type="text" value="" /></div>
<div><label>3:</label><input id="names" name="names" type="text" value="" /></div>
    <button type="submit">Submit</button>
</form>
...
```

当我们提交表单时，默认模型绑定器发现我们的操作方法需要一个字符串数组，并查找与参数同名的数据项。在我们的示例中，这意味着所有`input`元素的内容会被收集在一起。您可以在图 22-8 中看到操作方法和视图的运行方式。

![图片](img/9781430242369_Fig22-08.jpg)

*图 22-8. 数组的模型绑定*

#### 绑定到集合

我们不仅可以绑定到数组，还可以使用.NET 集合类。在清单 22-23 中，您可以看到我们将`Names`操作方法参数的类型更改为强类型列表。

*清单 22-23. 使用强类型集合作为操作方法参数*

```
...
public ActionResult Names(IList<string> names) {
    names = names ?? new List<string>();
    return View(names);
}
...
```

请注意，我们使用了`IList`接口。我们甚至不需要指定具体的实现类（尽管如果需要，也可以指定）。在清单 22-24 中，您可以看到我们如何修改`Names.cshtml`视图文件以使用新的模型类型。

*清单 22-24. 在 Names.cshtml 视图中使用集合作为模型类型*

```
@model IList<string>
@{
    ViewBag.Title = "Names";
}
<h2>Names</h2>
@if (Model.Count == 0) {
    using(Html.BeginForm()) {
        for (int i = 0; i < 3; i++) {
            <div><label>@(i + 1):</label>@Html.TextBox("names")</div>
        }
        <button type="submit">Submit</button>
    }
} else {
    foreach (string str in Model) {
        <p>@str</p>
    }
    @Html.ActionLink("Back", "Names");
}
```

`Names`操作的功能没有改变，但现在我们可以使用集合类而不是数组来工作。



#### 绑定到自定义模型类型的集合

我们还可以将单个数据属性绑定到自定义类型的数组，例如我们的 `AddressSummary` 模型类。在清单 22-25 中，您可以看到我们添加了一个名为 `Address` 的新操作方法，该方法有一个强类型的集合参数，该参数依赖于一个自定义模型类。

*清单 22-25. 定义包含自定义模型类型集合的操作方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

        // ...为简洁起见，清单中省略了其他语句...

        public ActionResult Address(IList<AddressSummary> addresses) {
            addresses = addresses ?? new List<AddressSummary>();
            return View(addresses);
        }
    }
}
```

我们为此操作方法创建的视图是 `/Views/Home/Address.cshtml` 文件，您可以在清单 22-26 中看到它。

*清单 22-26. Address.cshtml 视图文件的内容*

```
@using MvcModels.Models
@model IList<AddressSummary>
@{
    ViewBag.Title = "Address";
}
<h2>Addresses</h2>
@if (Model.Count() == 0) {
    using (Html.BeginForm()) {
        for (int i = 0; i < 3; i++) {
            <fieldset>
                <legend>Address @(i + 1)</legend>
                <div><label>City:</label>@Html.Editor("[" + i + "].City")</div>
                <div><label>Country:</label>@Html.Editor("[" + i + "].Country")</div>
            </fieldset>
        }
        <button type="submit">Submit</button>
    }
} else {
    foreach (AddressSummary str in Model) {
        <p>@str.City, @str.Country</p>
    }
    @Html.ActionLink("Back", "Address");
}
```

如果模型集合中没有项目，此视图会渲染一个 `form` 元素。该 `form` 由多对 `input` 元素组成，这些元素的 `name` 属性以数组索引为前缀，如下所示：

```
...
<fieldset>
    <legend>Address 1</legend>
    <div>
        <label>City:</label>
        <input class="text-box single-line" name="[0].City" type="text" value="" />
    </div>
    <div>
        <label>Country:</label>
        <input class="text-box single-line" name="[0].Country" type="text" value="" />
    </div>
</fieldset>
<fieldset>
    <legend>Address 2</legend>
    <div>
        <label>City:</label>
        <input class="text-box single-line" name="[1].City" type="text" value="" />
    </div>
    <div>
        <label>Country:</label>
        <input class="text-box single-line" name="[1].Country" type="text" value="" />
    </div>
</fieldset>
...
```

当 `form` 被提交时，默认模型绑定器会意识到它需要创建一个 `AddressSummary` 对象的集合，并使用 `name` 属性中的数组索引前缀来获取对象属性的值。前缀为 `[0]` 的属性用于第一个 `AddressSummary` 对象；前缀为 `[1]` 的属性用于第二个对象，依此类推。

我们的 `Address.cshtml` 视图为三个这样的索引对象定义了 `input` 元素，并在模型集合包含项目时显示它们。在演示之前，我们需要从 `AddressSummary` 模型类中移除 `Bind` 属性，如清单 22-27 所示；否则，模型绑定器将忽略 `Country` 属性。

*清单 22-27. 从 AddressSummary 模型类中移除 Bind 属性*

```
using System.Web.Mvc;

namespace MvcModels.Models {
    // 此属性已被注释掉
    //[Bind(Include="City")]
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

您可以通过启动应用程序并导航到 `/Home/Address` URL 来了解自定义对象集合的绑定过程是如何工作的。输入一些城市和国家，然后点击 `Submit` 按钮将表单提交到服务器。模型绑定器将查找并处理索引数据值，并使用它们创建 `AddressSummary` 对象的集合，然后将这些对象传递回视图并显示给您，如图 22-9 所示。

![Image](img/9781430242369_Fig22-09.jpg)

*图 22-9. 绑定自定义对象的集合*

### 手动调用模型绑定

当操作方法定义参数时，模型绑定过程会自动执行，但如果我们愿意，可以直接控制该过程。这让我们能够更明确地控制模型对象的实例化方式、数据值的获取位置以及数据解析错误的处理方式。清单 22-28 演示了我们如何更改 `Home` 控制器中的 `Address` 操作方法，以手动调用绑定过程。

*清单 22-28. 在 Address 操作方法中手动调用模型绑定过程*

```
...
public ActionResult Address() {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    UpdateModel(addresses);
    return View(addresses);
}
...
```

`UpdateModel` 方法接受一个我们之前定义为参数的模型对象，并尝试使用标准绑定过程为其公共属性获取值。

当我们手动调用绑定过程时，可以将绑定过程限制为单一数据源。默认情况下，绑定器会在四个位置查找——表单数据、路由数据、查询字符串以及任何上传的文件。清单 22-29 展示了如何将绑定器限制为仅在单个位置搜索数据——在本例中为表单数据。

*清单 22-29. 将绑定器限制为仅使用表单数据*

```
...
public ActionResult Address() {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    UpdateModel(addresses, new FormValueProvider(ControllerContext));
    return View(addresses);
}
...
```

此版本的 `UpdateModel` 方法接受一个 `IValueProvider` 接口的实现，该实现成为绑定过程的唯一数据值来源。四个默认数据位置中的每一个都由一个 `IValueProvider` 实现表示，如表 22-2 所示。

![Image](img/tab_22_2.jpg)

表 22-2 中列出的每个类都接受一个 `ControllerContext` 构造函数参数，我们通过 `Controller` 类定义的名为 `ControllerContext` 的属性来获取该参数，如清单所示。

限制数据源最常见的方式是仅查看表单值。我们可以使用一个巧妙的绑定技巧，这样就不必创建 `FormValueProvider` 的实例，如清单 22-30 所示。

*清单 22-30. 限制绑定器数据源*

```
...
public ActionResult Address(FormCollection formData) {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    UpdateModel(addresses, formData);
    return View(addresses);
}
...
```

`FormCollection` 类实现了 `IValueProvider` 接口，如果我们定义操作方法接受此类型的参数，模型绑定器将为我们提供一个对象，我们可以直接将其传递给 `UpdateModel` 方法。

**提示** `UpdateModel` 方法还有其他重载版本，允许我们指定要搜索的前缀以及绑定过程中应包含哪些模型属性。



### 处理绑定错误

用户难免会提供无法绑定到相应模型属性的值——例如，为数值字段输入无效日期或文本。当我们显式调用模型绑定时，需要自行处理此类错误。模型绑定器通过抛出 `InvalidOperationException` 来表示绑定错误。错误的详细信息可通过 `ModelState` 功能获取（我们将在第 23 章中介绍），但在使用 `UpdateModel` 方法时，我们必须准备好捕获异常，并利用 `ModelState` 向用户显示错误消息，如清单 22-31 所示。

*清单 22-31. 处理模型绑定错误*

```
...
public ActionResult Address(FormCollection formData) {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    try {
        UpdateModel(addresses, formData);
    } catch (InvalidOperationException ex) {
        // 向用户提供反馈
    }
    return View(addresses);
}
...
```

另一种方法是使用 `TryUpdateModel` 方法，该方法在模型绑定过程成功时返回 `true`，出现错误时返回 `false`，如清单 22-32 所示。

*清单 22-32. 使用 TryUpdateModel 方法*

```
...
public ActionResult Address(FormCollection formData) {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    if (TryUpdateModel(addresses, formData)) {
        // 正常处理
    } else {
        // 向用户提供反馈
    }
    return View(addresses);
}
...
```

选择 `TryUpdateModel` 而非 `UpdateModel` 的唯一理由是你不想捕获和处理异常。在模型绑定过程中，两者在功能上没有区别。

![图片](img/square.jpg) **提示** 当自动调用模型绑定时，绑定错误不会通过异常来指示。相反，我们必须通过 `ModelState.IsValid` 属性来检查结果。我们将在第 23 章中解释 `ModelState`。

### 自定义模型绑定系统

我们已经向你展示了默认的模型绑定过程。正如你所料，有几种不同的方式可以自定义绑定系统。在接下来的章节中，我们将展示一些示例。

#### 创建自定义值提供程序

通过定义自定义值提供程序，我们可以将自己的数据源添加到模型绑定过程中。值提供程序实现 `IValueProvider` 接口，如清单 22-33 所示。

*清单 22-33. IValueProvider 接口*

```
namespace System.Web.Mvc {
    public interface IValueProvider {

        bool ContainsPrefix(string prefix);

        ValueProviderResult GetValue(string key);
    }
}
```

模型绑定器调用 `ContainsPrefix` 方法来确定值提供程序能否解析给定前缀的数据。`GetValue` 方法返回给定数据键的值，如果提供程序没有合适的数据，则返回 `null`。

我们在示例项目中添加了一个 `Infrastructure` 文件夹，并创建了一个名为 `CountryValueProvider.cs` 的新类文件，用于为 `Country` 属性提供值。你可以在清单 22-34 中看到该文件的内容。

*清单 22-34. CountryValueProvider.cs 文件的内容*

```
using System.Globalization;
using System.Web.Mvc;

namespace MvcModels.Infrastructure {
    public class CountryValueProvider : IValueProvider {

        public bool ContainsPrefix(string prefix) {
            return prefix.ToLower().IndexOf("country") > -1;
        }

        public ValueProviderResult GetValue(string key) {
            if (ContainsPrefix(key)) {
                return new ValueProviderResult("USA", "USA",
                    CultureInfo.InvariantCulture);
            } else {
                return null;
            }
        }
    }
}
```

此值提供程序仅响应针对 `Country` 属性的值请求，并且始终返回值 `USA`。对于所有其他请求，我们返回 `null`，表示无法提供数据。

我们必须以 `ValueProviderResult` 类的形式返回数据值。该类有三个构造函数参数。第一个参数是我们希望与请求键关联的数据项。第二个参数是数据值的一个安全显示版本。最后一个参数是与该值相关的区域设置信息；我们指定了 `InvariantCulture`。

要向应用程序注册我们的值提供程序，我们需要创建一个工厂类来生成提供程序的实例。该类必须派生自抽象类 `ValueProviderFactory`。在清单 22-35 中，你可以看到我们在 `Infrastructure` 文件夹中创建的 `CustomValueProviderFactory.cs` 类文件的内容。

*清单 22-35. CustomValueProviderFactory.cs 文件的内容*

```
using System.Web.Mvc;

namespace MvcModels.Infrastructure {
    public class CustomValueProviderFactory : ValueProviderFactory {

        public override IValueProvider GetValueProvider(ControllerContext
                controllerContext) {
            return new CountryValueProvider();
        }
    }
}
```

当模型绑定器想要获取绑定过程的值时，会调用 `GetValueProvider` 方法。我们的实现只是简单地创建并返回一个 `CountryValueProvider` 类的实例，但你可以利用通过 `ControllerContext` 参数提供的数据，通过创建不同的值提供程序来响应不同类型的请求。

我们需要向应用程序注册工厂类，这可以在 `Global.asax` 的 `Application_Start` 方法中完成，如清单 22-36 所示。

*清单 22-36. 注册值提供程序工厂*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Optimization;
using System.Web.Routing;
using MvcModels.Infrastructure;

namespace MvcModels {
```



```csharp
public class MvcApplication : System.Web.HttpApplication {
    protected void Application_Start() {
        AreaRegistration.RegisterAllAreas();

        ValueProviderFactories.Factories.Insert(0, new CustomValueProviderFactory());

        WebApiConfig.Register(GlobalConfiguration.Configuration);
        FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
        RouteConfig.RegisterRoutes(RouteTable.Routes);
        BundleConfig.RegisterBundles(BundleTable.Bundles);
    }
}
```

我们通过向静态的 `ValueProviderFactories.Factories` 集合中添加一个实例来注册工厂类。模型绑定器会按顺序检查值提供程序，这意味着如果我们希望优先于内置提供程序，就必须使用 `Insert` 方法将我们的工厂放置在应用程序维护的值提供程序集合的第一个位置。

如果我们希望自己的提供程序作为备用方案，在其他提供程序无法提供数据值时使用，那么可以使用 `Add` 方法将工厂类追加到集合的末尾，如下所示：

```csharp
...
ValueProviderFactories.Factories.Add(new CustomValueProviderFactory());
...
```

我们希望自己的值提供程序在任何其他提供程序之前被使用，因此在示例中使用了 `Insert` 方法。在测试值提供程序之前，我们需要修改 `Address` 操作方法，这样模型绑定器就不会仅从表单数据中查找模型属性值。在清单 22-37 中，你可以看到我们移除了对 `TryUpdateModel` 方法调用中值来源的限制。

*清单 22-37. 移除对模型属性值来源的限制*

```csharp
...
public ActionResult Address() {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    UpdateModel(addresses);
    return View(addresses);
}
...
```

启动应用程序并导航到 `/Home/Address` URL，你就可以看到自定义值提供程序的工作效果。输入城市和国家数据，然后点击 `Submit` 按钮。你会看到，我们的自定义值提供程序（优先级高于内置提供程序）已被用于为模型绑定器创建的每个 `AddressSummary` 对象中的 `Country` 属性生成值，如图 22-10 所示。

![Image](img/9781430242369_Fig22-10.jpg)

*图 22-10. 自定义值提供程序的效果*

#### 创建自定义模型绑定器

我们可以通过为特定类型创建自定义模型绑定器来覆盖默认绑定器的行为。自定义模型绑定器实现了 `IModelBinder` 接口，我们在本章前面已经介绍过该接口。为了演示如何创建自定义绑定器，我们在 `Infrastructure` 文件夹中添加了 `AddressSummaryBinder.cs` 文件，其内容见清单 22-38。

*清单 22-38. AddressSummaryBinder.cs 类文件的内容*

```csharp
using MvcModels.Models;
using System.Web.Mvc;

namespace MvcModels.Infrastructure {
    public class AddressSummaryBinder : IModelBinder {

        public object BindModel(ControllerContext controllerContext,
                ModelBindingContext bindingContext) {

            AddressSummary model = (AddressSummary)bindingContext.Model
                ?? new AddressSummary();           
            model.City = GetValue(bindingContext, "City");
            model.Country = GetValue(bindingContext, "Country");
            return model;
        }

        private string GetValue(ModelBindingContext context, string name) {
            name = (context.ModelName == "" ? "" : context.ModelName + ".") + name;

            ValueProviderResult result = context.ValueProvider.GetValue(name);
            if (result == null || result.AttemptedValue == "") {
                return "<Not Specified>";
            } else {
                return (string)result.AttemptedValue;
            }
        }
    }
}
```

当 MVC 框架需要获取绑定器所支持的模型类型的实例时，会调用 `BindModel` 方法。我们稍后将展示如何注册模型绑定器，但我们的 `AddressSummaryBinder` 类仅用于创建 `AddressSummary` 类的实例，这使得代码简单得多（你可以创建支持多种类型的自定义绑定器，但我们更倾向于每种类型对应一个绑定器）。

![Image](img/square.jpg) **提示** 我们在这个模型绑定器中不执行任何输入验证——这意味着我们盲目地假设用户已经为所有 `Person` 属性提供了有效值。我们将在第 23 章中讨论验证，但目前我们只关注基本的模型绑定过程。

`BindModel` 方法的参数包括一个 `ControllerContext` 对象（可用于获取当前请求的详细信息）和一个 `ModelBindingContext` 对象（提供所请求模型对象的详细信息，以及访问 MVC 应用程序中其他模型绑定功能的方式）。在表 22-3 中，我们描述了 `ModelBindingContext` 类定义的最有用的属性。

![Image](img/tab_22_3.jpg)

我们的自定义模型绑定器非常简单。当调用 `BindModel` 方法时，我们检查 `ModelBindingContext` 对象的 `Model` 属性是否已设置。如果已设置，这就是我们要为其生成数据值的对象；如果没有设置，则创建一个新的 `AddressSummary` 类实例。我们通过调用定义的 `GetValue` 方法获取 `City` 和 `Country` 属性的值，然后返回填充好的 `AddressSummary` 对象。

在 `GetValue` 方法中，我们使用从 `ModelBindingContext.ValueProvider` 属性获取的 `IValueProvider` 实现来获取模型对象属性的值。

`ModelName` 属性告诉我们是否需要为正在查找的属性名称添加前缀。你可能还记得，我们的操作方法正在尝试创建 `AddressSummary` 对象的集合，这意味着各个 `input` 元素的 `name` 属性值会带有 `[0]` 和 `[1]` 前缀。我们在请求中查找的值将是 `[0].City`、`[0].Country` 等。最后一步，如果找不到某个属性的值，或者该属性是空字符串（当用户在表单的 `input` 元素中未输入值时发送到服务器的内容），我们将提供默认值 `<Not Specified>`。



#### 注册自定义模型绑定器

我们必须注册模型绑定器，以便 MVC 应用程序知道它可以支持哪些类型。我们在 `Global.asax` 的 `Application_Start` 方法中执行此操作，如清单 22-39 所示。

*清单 22-39\. 注册自定义模型绑定器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Optimization;
using System.Web.Routing;
using MvcModels.Infrastructure;
using MvcModels.Models;

namespace MvcModels {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

// 此语句已被注释掉
//ValueProviderFactories.Factories.Insert(0,
//      new CustomValueProviderFactory());

ModelBinders.Binders.Add(typeof(AddressSummary), new AddressSummaryBinder());

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```

我们通过 `ModelBinders.Binders.Add` 方法注册绑定器，传入绑定器支持的类型以及绑定器类的一个实例。请注意，我们已移除了注册自定义值提供程序的语句。你可以通过启动应用程序、导航到 `/Home/Address` URL 并仅填写部分表单元素来测试自定义模型绑定器。提交表单时，我们的自定义模型绑定器会为所有未输入值的属性使用 `<Not Specifed>`，如图 22-11 所示。

![Image](img/9781430242369_Fig22-11.jpg)

*图 22-11\. 使用自定义模型绑定器的效果*

![Image](img/square.jpg) **提示** 另一种方法是，你可以通过使用 `ModelBinder` 特性修饰模型类来指定自定义模型绑定器。

### 本章小结

在本章中，我们向你介绍了模型绑定过程的工作原理，展示了默认模型绑定器的运作方式以及该过程可被自定义的不同方式。许多 MVC 框架应用程序仅需默认模型绑定器即可，它能很好地处理辅助方法生成的 HTML，但对于更高级的应用程序，使用能以更高效或更特定方式创建模型对象的自定义绑定器会非常有用。在下一章中，我们将向你展示如何验证模型对象，以及在接收到无效数据时如何向用户呈现有意义的错误信息。

## 第 23 章

![Image](img/3squ.jpg)

## 模型验证

在上一章中，我们展示了 MVC 框架如何通过模型绑定过程从 HTTP 请求创建模型对象。在该章中，我们始终基于用户提供的数据是有效的这一前提。但现实情况是，用户经常会输入我们无法处理的数据，这便引出了本章的主题——*模型验证*。

模型验证是确保我们接收的数据适合绑定到模型的过程，并且当数据不适合时，向用户提供有助于解释问题的有用信息。

该过程的第一部分——检查我们接收的数据——是维护领域模型完整性的方式之一。通过拒绝在领域上下文中无意义的数据，我们防止应用程序中出现奇怪且不期望的状态。第二部分——帮助用户纠正问题——同样重要。如果我们不向用户提供他们与我们应用程序交互所需的信息和工具，他们就会感到沮丧和困惑。在面向公众的应用程序中，这意味着用户会直接停止使用该应用程序。在企业级应用程序中，这意味着我们将阻碍用户的工作流程。这两种结果都是不可取的。幸运的是，MVC 框架为模型验证提供了广泛的支持。我们将向你展示如何使用基本功能，然后演示一些高级技术来微调验证过程。



### 创建示例项目

在开始之前，我们需要创建一个简单的 MVC 应用程序，以便对其应用不同的模型验证技术。我们使用`Basic`模板选项创建了一个名为`ModelValidation`的新 MVC 项目。我们还创建了一个名为`Appointment.cs`的新模型类文件，如清单 23-1 所示。

*清单 23-1\. Appointment 模型类*

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {

        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        public DateTime Date { get; set; }

        public bool TermsAccepted { get; set; }
    }
}
```

我们的`Appointment`模型类定义了三个属性，并且我们使用了`DataType`特性来指示`Date`属性应表示为不含时间部分的日期。

我们为示例项目创建了一个`Home`控制器，并定义了操作`Appointment`模型类的操作方法，如清单 23-2 所示。

*清单 23-2\. ModelValidation 项目中的 Home 控制器*

```
using System;
using System.Web.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {

        public ViewResult MakeBooking() {
            return View(new Appointment { Date = DateTime.Now });
        }

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt) {

            // 在实际项目中，此处应放置将新 Appointment 存储到
            // 仓库的语句

            return View("Completed", appt);
        }
    }
}
```

正如你在前几章中所见，我们定义了`MakeBooking`操作方法的两个版本。本章中我们感兴趣的是应用了`HttpPost`特性的版本，因为此版本将使用模型绑定来构造`Appointment`参数对象。

请注意，我们添加了一些注释，以指示在实际应用程序中，应放置哪些语句来存储模型绑定器将创建的`Appointment`对象的详细信息。我们不会在示例中创建仓库，因为我们希望专注于模型绑定和验证过程；但务必牢记，我们验证模型是为了防止错误或无意义的数据被存入仓库并引发问题（无论是在尝试存储数据时，还是在之后尝试处理数据时）。

为了完善我们的示例应用程序，我们需要创建几个视图来支持这些操作方法，这两个视图都位于`/Views/Home`文件夹中。在清单 23-3 中，你可以看到`MakeBooking.cshtml`文件的内容，其中包含一个允许用户创建新预约的表单。

*清单 23-3\. MakeBooking.cshtml 文件的内容*

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
}
<h4>Book an Appointment</h4>

@using (Html.BeginForm()) {
    <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>    
    <input type="submit" value="Make Booking" />
}
```

当表单回发到应用程序时，`MakeBooking`操作方法会使用`Completed.cshtml`视图显示用户创建的预约详情，如清单 23-4 所示。

*清单 23-4\. Completed.cshtml 文件的内容*

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Completed";
}
<h4>Your appointment is confirmed</h4>
<p>Your name is: <b>@Html.DisplayFor(m => m.ClientName)</b></p>
<p>The date of your appointment is: <b>@Html.DisplayFor(m => m.Date)</b></p>
```

你可能已经猜到，本章的示例基于创建预约。你可以通过启动应用程序并导航到`/Home/MakeBooking` URL 来了解其工作原理。在表单中输入详细信息并点击`Submit`按钮，数据将被发送到服务器，服务器执行模型绑定过程以创建`Appointment`对象，然后使用`Completed.cshtml`视图渲染该对象的详细信息，如图 23-1 所示。

![图片](img/9781430242369_Fig23-01.jpg)

*图 23-1\. 使用示例应用程序*

目前，我们的应用程序会接受用户提交的任何数据，但为了维护应用程序和领域模型的完整性，在接收用户提交的`Appointment`之前，我们需要满足三个条件：

*   用户必须提供姓名。
*   用户必须提供一个未来的日期（格式为`mm/dd/yyyy`）。
*   用户必须已勾选复选框以接受条款和条件。

模型验证就是强制执行这些要求的过程。在接下来的章节中，我们将向你展示可用于检查用户提供数据的不同技术，以及当我们无法使用用户提交的数据时，如何向用户提供反馈。


### 显式验证模型

最直接的模型验证方式是在操作方法中执行。清单 23-5 展示了我们如何在 `MakeBooking` 操作方法的 `HttpPost` 版本中，为 `Appointment` 类定义的每个属性添加显式检查。

*清单 23-5. 显式验证模型*

```
...
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {

    if (string.IsNullOrEmpty(appt.ClientName)) {
        ModelState.AddModelError("ClientName", "请输入您的姓名");
    }

    if (ModelState.IsValidField("Date") && DateTime.Now > appt.Date) {
        ModelState.AddModelError("Date", "请输入一个未来的日期");
    }

    if (!appt.TermsAccepted) {
        ModelState.AddModelError("TermsAccepted", "您必须接受条款");
    }

    if (ModelState.IsValid) {
        // 在实际项目中，此处应包含将新 Appointment 存储到
        // 仓库的语句
        return View("Completed", appt);
    } else {
        return View();
    }
}
...
```

我们检查模型绑定器分配给参数对象属性的值，并将发现的任何错误注册到 `ModelState` 属性中，该属性由我们的控制器从其基类继承。例如，考虑我们如何检查 `ClientName` 属性：

```
...
if (string.IsNullOrEmpty(appt.ClientName)) {
    ModelState.AddModelError("ClientName", "请输入您的姓名");
}
...
```

我们希望用户为此属性提供一个值，因此我们使用静态方法 `string.IsNullOrEmpty` 来检查该属性。如果未收到值，我们使用 `ModelState.AddModelError` 方法来指定存在问题的属性名称（`ClientName`）以及应向用户显示以帮助他们纠正问题的消息（`请输入您的姓名`）。

我们可以通过使用 `ModelState.IsValidField` 属性来检查模型绑定器是否能够为某个属性赋值。我们对 `Date` 属性执行此操作，以确保模型绑定器能够解析用户提交的值；如果无法从请求数据中解析出任何值，则无需执行额外的检查或报告额外的错误。

在验证完模型对象中的所有属性后，我们读取 `ModelState.IsValid` 属性以查看是否存在错误。如果我们在检查期间调用了 `Model.State.AddModelError` 方法，或者模型绑定器在创建 `Appointment` 对象时遇到任何问题，此方法将返回 `true`。

```
...
if (ModelState.IsValid) {
    // 在实际项目中，此处应包含将新 Appointment 存储到
    // 仓库的语句
    return View("Completed", appt);
} else {
    return View();
}
...
```

如果 `IsValid` 属性未报告任何问题，我们就知道拥有一个有效的 `Appointment` 对象，并且可以渲染 `Completed.cshtml` 视图（在实际项目中，还会将 `Appointment` 对象存储到仓库）。如果 `IsValid` 属性返回 `false`，则表明存在问题，我们通过调用 `View` 方法来渲染默认视图来处理此问题。

#### 向用户显示验证错误

通过调用 `View` 方法来处理验证错误可能看起来很奇怪，但我们在 `MakeBooking.cshtml` 视图中用于生成输入元素的模板化视图助手会检查视图模型是否存在验证错误。

如果某个属性报告了错误，该助手会向对应的 `input` 元素添加一个名为 `input-validation-error` 的 CSS 类。`~/Content/Site.css` 文件包含此样式的默认定义，如下所示：

```
...
.input-validation-error {
    border: 1px solid #f00;
    background-color: #fee;
}
...
```

这会使存在错误的任何元素显示红色边框和粉色背景。我们可以通过启动应用程序，导航到 `/Home/MakeBooking` URL，然后在不输入任何表单数据的情况下单击 `Make Booking` 按钮来测试我们的显式验证方法。您可以在图 23-2 中看到结果。

![Image](img/square.jpg) **提示**   如果您想编写支持验证的自定义助手方法，则应查看 `System.Mvc.Web.Html.InputExtensions` 类的源代码以了解其实现方式。简而言之，`System.Web.Mvc.HtmlHelper` 类定义了一个 `GetModelStateValue` 方法，该方法允许您查看特定属性是否存在验证错误。还有其他方法可以让您轻松获取所需的 CSS 和错误消息，以便在需要向用户显示警告时使用。

![Image](img/9781430242369_Fig23-02.jpg)

*图 23-2. 错误导致元素高亮显示*

**样式化复选框**

某些浏览器（包括 Chrome 和 Firefox）会忽略应用于复选框的样式，这会导致视觉反馈不一致。解决方案是在 `~/Views/Shared/EditorTemplates/Boolean.cshtml` 中创建自定义模板来替换布尔编辑器模板，并将复选框包裹在一个 `div` 元素中。以下是我们使用的一个模板，您可以根据自己的应用程序进行调整：

```
@model bool?

@if (ViewData.ModelMetadata.IsNullableValueType) {
    @Html.DropDownListFor(m => m, new SelectList(new [] {"未设置", "真", "假"}, Model))
} else {
    ModelState state = ViewData.ModelState[ViewData.ModelMetadata.PropertyName];
    bool value = Model ?? false;

    if (state != null && state.Errors.Count > 0) {
        <div class="input-validation-error" style="float:left">
            @Html.CheckBox("", value)
        </div>
    } else {
        @Html.CheckBox("", value)        
    }
}
```

如果应用了该模板的属性存在任何模型错误，此模板会将复选框包裹在一个应用了 `input-validation-error` 样式的 `div` 元素中。您可以在第 20 章中了解有关替换编辑器模板的更多信息。

当您不输入任何数据提交表单时，`ClientName` 和 `TermsAccepted` 属性的错误会被高亮显示。我们为 `Date` 属性显示的默认值是一个有效日期，因此没有验证错误。

在用户提交的数据能够被模型浏览器解析并通过我们在 `MakeBooking` 操作方法中的显式验证检查之前，用户将不会看到 `Completed.cshtml` 视图。在此之前，提交表单将导致 `MakeBooking.cshtml` 视图连同当前的验证错误一起被渲染。



### 显示验证消息

模板化辅助方法应用于 `input` 元素的 CSS 样式可以指示字段存在问题，但不会告知用户具体问题是什么。幸运的是，有一些便捷的辅助方法可以帮助我们实现这一点。清单 23-6 展示了其中一种辅助方法，我们已将其应用于 `MakeBooking` 视图（因为这是向用户显示验证错误的地方）。

*清单 23-6. 使用验证摘要辅助方法*

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
}
<h4>Book an Appointment</h4>

@using (Html.BeginForm()) {
    @Html.ValidationSummary()
    <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>
    <input type="submit" value="Make Booking" />
}
```

`Html.ValidationSummary` 辅助方法会向用户显示的页面中添加我们已注册的验证错误摘要。如果没有错误，则该辅助方法不会生成任何 HTML。图 23-3 演示了验证摘要的使用效果。我们通过清空数据字段并提交表单来产生此效果。

![Image](img/9781430242369_Fig23-03.jpg)

*图 23-3. 显示验证摘要*

![Image](img/square.jpg) **注意** 本章中为 `Date` 属性显示的值遵循美式日期格式（月/日/年）。如果您所在区域不同，则可以使用本地格式输入有效日期（例如欧洲广泛使用的日/月/年格式），或者为示例项目的 `Web.config` 文件中的 `system.web` 元素添加 `<globalization culture="en-US" uiCulture="en-US"/>`，以强制 MVC 应用程序使用美式日期格式。

验证摘要显示我们在 `MakeBooking` 操作方法中使用 `ModelState` 注册的错误消息。以下是辅助方法生成的 HTML：

```
...
<div class="validation-summary-errors" data-valmsg-summary="true">
    <ul>
        <li>Please enter your name</li>
        <li>Please enter a date in the future</li>
        <li>You must accept the terms</li>
    </ul>
</div>
...
```

错误以列表形式包含在 `div` 元素中，并应用了 `validation-summary-errors` 样式。此样式定义在 `~/Content/Site.css` 中，可根据需要更改。默认样式使错误文本变为粗体和红色：

```
...
.validation-summary-errors {
    font-weight: bold;
    color: #f00;
}
...
```

`ValidationSummary` 方法有多个重载版本；表 23-1 展示了最常用的几个。`ValidationSummary` 辅助方法的一些重载允许我们指定仅显示*模型级错误*。到目前为止，我们使用 `ModelState` 注册的错误都是*属性级错误*，这意味着给定属性提供的值存在问题，更改该值即可解决问题。

![Image](img/tab_23_1.jpg)

相比之下，当两个或多个属性值之间的交互产生问题时，可以使用模型级错误。举一个简单的例子，假设名为 Joe 的客户不能在星期一预约。清单 23-7 展示了如何在 `MakeBooking` 操作方法中通过显式验证检查来强制执行此规则，并将问题报告为模型级验证错误。

*清单 23-7. 模型级验证错误*

```
...
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {

    if (string.IsNullOrEmpty(appt.ClientName)) {
        ModelState.AddModelError("ClientName", "Please enter your name");
    }

    if (ModelState.IsValidField("Date") && DateTime.Now > appt.Date) {
        ModelState.AddModelError("Date", "Please enter a date in the future");
    }

    if (!appt.TermsAccepted) {
        ModelState.AddModelError("TermsAccepted", "You must accept the terms");
    }

    if (ModelState.IsValidField("ClientName") && ModelState.IsValidField("Date")
        && appt.ClientName == "Joe" && appt.Date.DayOfWeek == DayOfWeek.Monday) {
        ModelState.AddModelError("", "Joe cannot book appointments on Mondays");
    }

    if (ModelState.IsValid) {
        // statements to store new Appointment in a
        // repository would go here in a real project
        return View("Completed", appt);
    } else {
        return View();
    }
}
...
```

在检查 Joe 是否试图在星期一预约之前，我们使用 `ModelState.IsValidField` 方法来确保我们拥有有效的 `ClientName` 和 `Date` 值可供使用。这意味着，除非之前的属性检查已成功，否则我们不会生成模型级错误。我们通过将空字符串 (`""`) 作为第一个参数传递给 `ModelState.AddModelError` 方法来注册模型级错误，如下所示：

```
...
ModelState.AddModelError("", "Joe cannot book appointments on Mondays");
...
```

然后，我们可以更新 `MakeBooking.cshtml` 视图文件，使用接受 `bool` 参数的 `ValidationSummary` 辅助方法版本来仅显示模型级错误，如清单 23-8 所示。

*清单 23-8. 更新 MakeBooking.cshtml 视图以仅显示模型级错误*

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
}
<h4>Book an Appointment</h4>

@using (Html.BeginForm()) {
    @Html.ValidationSummary(true)
    <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>
    <input type="submit" value="Make Booking" />
}
```

您可以在图 23-4 中看到这些更改的结果，我们在其中输入了名称 `Joe` 并指定了一个日期（星期一）。

![Image](img/9781430242369_Fig23-04.jpg)

*图 23-4. 显示模型级错误的验证摘要信息*

从图中可以看到有两个验证错误。第一个是 Joe 试图预约星期一而产生的模型级错误。第二个是条款和条件复选框未被选中。由于我们仅在验证摘要中显示模型级错误，因此用户不会在摘要中看到有关此问题的任何信息。



### 显示属性级验证消息

我们可能希望将验证摘要限制为模型级错误的原因在于，可以将属性级错误与字段本身一同显示。如果这样做，就不需要重复显示特定属性的消息。清单 23-9 展示了我们如何更新 `MakeBooking.cshtml` 视图，使其在摘要中显示模型级错误，并在相应输入字段旁显示属性级错误。

*清单 23-9. 使用属性特定的验证错误消息*

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
}
<h4>Book an Appointment</h4>

@using (Html.BeginForm()) {
    @Html.ValidationSummary(true)
    <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
    <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
    <p>@Html.ValidationMessageFor(m => m.Date)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
    <p>@Html.ValidationMessageFor(m => m.TermsAccepted)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>
    <input type="submit" value="Make Booking" />
}
```

`Html.ValidationMessageFor` 帮助器用于显示单个模型属性的验证错误。你可以在图 23-5 中看到它对 `MakeBooking` 视图产生的影响。

![Image](img/9781430242369_Fig23-05.jpg)

*图 23-5. 使用每个属性的验证消息帮助器*

### 使用替代验证技术

在操作方法中执行模型验证只是 MVC 框架中可用的验证技术之一。在以下小节中，我们将展示如何使用一些不同的方法。

#### 在模型绑定器中执行验证

默认模型绑定器会在绑定过程中执行验证。例如，图 23-6 展示了如果我们清空 `Date` 字段并提交表单会发生什么。

![Image](img/9781430242369_Fig23-06.jpg)

*图 23-6. 来自模型绑定器的验证消息*

`Date` 字段显示的错误是由模型绑定器添加的，因为它无法根据我们在表单中提交的空字段创建 `DateTime` 对象。模型绑定器会对模型对象中的每个属性执行一些基本验证。如果未提供值，则会显示图 23-6 中所示的消息。如果我们提供的值无法解析为模型属性类型，则会显示不同的消息，如图 23-7 所示。

![Image](img/9781430242369_Fig23-07.jpg)

*图 23-7. 模型绑定器显示的格式验证错误*

内置的默认模型绑定器类 `DefaultModelBinder` 为我们提供了一些有用的方法，我们可以重写这些方法以向绑定器添加验证。表 23-2 描述了这些方法。

![Image](img/tab_23_2.jpg)

我们可以重写表 23-2 中所示的方法，以便在创建自定义模型绑定器时将验证逻辑推入绑定过程，我们在第 22 章中演示了这一点。然而，这并不是我们喜欢的技术，因为感觉在 MVC 模式中，将验证逻辑放在这里并不合适——尽管与 MVC 应用程序中的许多事情一样，这取决于个人品味和偏好。我们更倾向于使用应用于模型类的元数据来处理验证，这将在下一节中演示。

#### 使用元数据指定验证规则

MVC 框架支持使用元数据来表达模型验证规则。使用元数据的优势在于，我们的验证规则会在整个应用程序中应用绑定过程的任何地方强制执行，而不仅仅是在单个操作方法中。验证属性由内置的默认模型绑定器类 `DefaultModelBinder` 检测并强制执行，我们在第 22 章中对此进行了描述。在清单 23-10 中，你可以看到我们如何将一些验证属性应用于 `Appointment` 模型类。

*清单 23-10. 使用属性为 Appointment 模型类定义验证规则*

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {

        [Required]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        [Required(ErrorMessage="Please enter a date")]
        public DateTime Date { get; set; }

        [Range(typeof(bool), "true", "true", ErrorMessage = "You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

我们在清单中使用了两个验证属性——`Required` 和 `Range`。`Required` 属性指定如果用户未为属性提交值，则视为验证错误。`Range` 属性指定仅接受值的子集。表 23-3 显示了 MVC 应用程序中可用的内置验证属性集。

![Image](img/tab_23_3.jpg)

所有验证属性都允许我们通过设置 `ErrorMessage` 属性的值来指定自定义错误消息，如下所示：

```
...
[Required(ErrorMessage="Please enter a date")]
...
```

如果我们不提供自定义错误消息，则将使用默认消息，例如我们在图 23-6 和 23-7 中看到的那些。内置验证属性相当基础，只允许我们进行属性级验证。即便如此，我们仍然需要使用一些技巧来使事情一致地工作。例如，考虑我们应用于 `TermsAccepted` 属性的验证属性：

```
...
[Range(typeof(bool), "true", "true", ErrorMessage="You must accept the terms")]
...
```

我们希望确保用户勾选复选框以接受条款。我们不能使用 `Required` 属性，因为 `bool` 值的模板化帮助器会生成一个隐藏的 HTML 元素，以确保即使未勾选复选框也能获得值。为了解决这个问题，我们使用了 `Range` 属性的一个功能，该功能允许我们提供一个 `Type`，并将上下限指定为字符串值。通过将两个边界都设置为 `true`，我们为使用复选框编辑的 `bool` 属性创建了等效于 `Required` 属性的功能。

![Image](img/square.jpg) **提示** `DataType` 属性不能用于验证用户输入——仅用于为使用模板化帮助器（在第 20 章中描述）渲染值提供提示。因此，例如，不要期望 `DataType(DataType.EmailAddress)` 属性会强制执行特定格式。



### 创建自定义属性验证特性

使用 `Range` 特性来重现 `Required` 特性的行为这一技巧略显笨拙。幸运的是，我们并不局限于使用内置特性；我们还可以通过从 `ValidationAttribute` 类派生并实现自己的验证逻辑来创建自定义特性。这种方法更为实用，为了演示其工作原理，我们在示例项目中添加了一个 `Infrastructure` 文件夹，并在其中创建了一个名为 `MustBeTrueAttribute.cs` 的类文件。清单 23-11 展示了这个新类文件的内容。

*清单 23-11. 自定义属性验证特性*

```
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Infrastructure {
    public class MustBeTrueAttribute : ValidationAttribute {

        public override bool IsValid(object value) {
            return value is bool && (bool)value;
        }
    }
}
```

我们的类文件定义了一个名为 `MustBeTrueAttribute` 的新特性，它重写了基类的 `IsValid` 方法。模型绑定器会调用此方法来验证应用了该特性的属性，并将用户提供的值作为参数传入。

我们的验证逻辑很简单：如果值是值为 `true` 的 `bool` 类型，则该值有效。我们通过从 `IsValid` 方法返回 `true` 来表示值有效。在清单 23-12 中，你可以看到我们如何在 `Appointment` 类中用自定义的 `MustBeTrue` 特性替换了 `Range` 特性。

*清单 23-12. 将自定义验证特性应用于模型类*

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;

namespace ModelValidation.Models {
    public class Appointment {

        [Required]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        [Required(ErrorMessage="请输入日期")]
        public DateTime Date { get; set; }

        [MustBeTrue(ErrorMessage="你必须接受条款")]
        public bool TermsAccepted { get; set; }
    }
}
```

这比滥用 `Range` 特性更简洁，也更容易理解。你可以在图 23-8 中看到自定义模型验证特性的效果。

![图片](img/9781430242369_Fig23-08.jpg)

*图 23-8. 来自自定义验证特性的错误消息*

#### 从内置验证特性派生

在前面的示例中，我们从头构建了一个简单的验证特性，但我们也可以从内置特性派生新类，从而扩展它们的行为。在清单 23-13 中，你可以看到我们添加到 `Infrastructure` 文件夹中的一个名为 `FutureDateAttribute.cs` 的新类文件的内容。

*清单 23-13. FutureDateAttribute.cs 类文件的内容*

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Infrastructure {
    public class FutureDateAttribute : RequiredAttribute {

        public override bool IsValid(object value) {
            return base.IsValid(value) && ((DateTime)value) > DateTime.Now;
        }
    }
}
```

我们从 `RequiredAttribute` 派生出了新的 `FutureDateAttribute` 类，并重写了 `IsValid` 方法，以验证日期是否在未来。由于我们调用了 `IsValid` 方法的基类实现，因此自定义特性将执行 `Required` 特性中包含的所有基本验证步骤。在清单 23-14 中，你可以看到我们如何将新特性应用于 `Appointment` 模型类。

*清单 23-14. 将自定义模型验证特性应用于 Appointment 类*

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;
using System.Web.Mvc;

namespace ModelValidation.Models {
    public class Appointment {

        [Required]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        [FutureDate(ErrorMessage="请输入一个未来的日期")]
        public DateTime Date { get; set; }

        [MustBeTrue(ErrorMessage="你必须接受条款")]
        public bool TermsAccepted { get; set; }
    }
}
```



#### 创建模型验证特性

到目前为止，我们创建的自定义验证特性都是应用于单个模型属性的。这意味着它们只能引发属性级别的验证错误。我们也可以使用特性来验证整个模型，从而引发模型级别的错误。作为演示，我们在 `Infrastructure` 文件夹中创建了 `NoJoeOnMondaysAttribute.cs` 类文件。新文件的内容如清单 23-15 所示。

*清单 23-15. 创建自定义模型验证特性*

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Models;

namespace ModelValidation.Infrastructure {
    public class NoJoeOnMondaysAttribute : ValidationAttribute {

        public NoJoeOnMondaysAttribute() {
            ErrorMessage = "Joe cannot book appointments on Mondays";
        }

        public override bool IsValid(object value) {
            Appointment app = value as Appointment;
            if (app == null || string.IsNullOrEmpty(app.ClientName) ||
                    app.Date == null) {
                // 我们没有要验证的正确类型的模型，或者没有
                // 所需的 ClientName 和 Date 属性的值
                return true;
            } else {
                return !(app.ClientName == "Joe" &&
                    app.Date.DayOfWeek == DayOfWeek.Monday);
            }
        }
    }
}
```

当我们将验证特性应用于模型类（而非单个属性）时，模型绑定器传递给 `IsValid` 方法的 `object` 参数将是模型对象——在此示例中是一个 `Appointment` 对象。我们的验证特性会检查是否确实有一个 `Appointment` 对象，如果有，则检查我们是否拥有可以使用的 `ClientName` 和 `Date` 属性的值。如果满足条件，我们会确保 Joe 不会试图在周一预约。在清单 23-16 中，你可以看到我们如何将自定义特性应用于 `Appointment` 类。

*清单 23-16. 将模型级别的自定义验证特性应用于模型类*

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;

namespace ModelValidation.Models {
[NoJoeOnMondays]
    public class Appointment {

        [Required]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        [FutureDate(ErrorMessage="Please enter a date in the future")]
        public DateTime Date { get; set; }

        [MustBeTrue(ErrorMessage="You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

此时，我们在操作方法中执行了相同类型的验证，并且使用了验证特性，这意味着用户会看到针对同一验证问题的两条相似错误消息。为了解决这个问题，我们从 `Home` 控制器的 `MakeBooking` 操作方法中移除了显式验证检查，如清单 23-17 所示，这使得验证特性完全负责执行我们的自定义验证检查。

*清单 23-17. 从 MakeBooking 操作方法中移除显式验证检查*

```
using System;
using System.Web.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {

        public ViewResult MakeBooking() {
            return View(new Appointment { Date = DateTime.Now });
        }

[HttpPost]
public ViewResult MakeBooking(Appointment appt) {
if (ModelState.IsValid) {
// 在实际项目中，此处会添加将新 Appointment 存储到
// 存储库的语句
return View("Completed", appt);
} else {
return View();
}
}
    }
}
```

需要注意的一个重要点是，当检测到属性级别的问题时，模型级别的验证特性将不会被使用。要了解其工作原理，请启动应用程序并导航到 `/Home/MakeBooking` URL。输入 **Joe** 作为姓名，输入 `2/17/2014` 作为日期，并保持复选框未选中。提交表单后，你只会看到关于复选框的警告。选中复选框并再次提交。此时你才会看到模型级别的错误，如图 23-9 所示。

![图片](img/9781430242369_Fig23-09.jpg)

*图 23-9. 属性级别错误在模型级别错误之前显示*

从用户的角度来看，问题在于我们在第一个面板中没有为姓名和日期值标记错误，从而隐含地接受了它们。这看起来可能是一个小问题，但值得仔细关注任何可能让用户感到沮丧的情况。

### 定义自验证模型

另一种验证技术是创建*自验证模型*，其中验证逻辑是模型类的一部分。我们通过实现 `IValidatableObject` 接口来表示自验证模型类，如清单 23-18 所示。

*清单 23-18. 自验证模型类*

```
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;

namespace ModelValidation.Models {
    public class Appointment : IValidatableObject {

        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        public DateTime Date { get; set; }

        public bool TermsAccepted { get; set; }

public IEnumerable<ValidationResult> Validate(ValidationContext
validationContext) {
List<ValidationResult> errors = new List<ValidationResult>();

if (string.IsNullOrEmpty(ClientName)) {
errors.Add(new ValidationResult("Please enter your name"));
}

if (DateTime.Now > Date) {
errors.Add(new ValidationResult("Please enter a date in the future"));
}

if (errors.Count == 0 && ClientName == "Joe"
&& Date.DayOfWeek == DayOfWeek.Monday) {

errors.Add(
new ValidationResult("Joe cannot book appointments on Mondays"));
}

if (!TermsAccepted) {
errors.Add(new ValidationResult("You must accept the terms"));
}

return errors;
}

    }
}
```

`IValidatableObject` 接口定义了一个方法 `Validate`。该方法接受一个 `ValidationContext` 参数，尽管此类型并非 MVC 特有，而且用处不大。`Validate` 方法的结果是一个 `ValidationResult` 对象的枚举，每个对象代表一个验证错误。

如果我们的模型类实现了 `IValidatableObject` 接口，那么 `Validate` 方法将在模型绑定器为每个模型属性赋值后被调用。这种方法的好处是，它结合了将验证逻辑放在操作方法中的灵活性，以及每次模型绑定过程创建模型类型实例时都会应用验证的一致性。我们还受益于将模型级别和属性级别的验证集中在一处，这意味着所有错误会一起显示，如图 23-10 所示。有些程序员不喜欢将验证逻辑放在模型类中，但我们认为它很好地契合了 MVC 设计模式——当然，我们也喜欢它的灵活性和一致性。

![图片](img/9781430242369_Fig23-10.jpg)

*图 23-10. 自验证模型类的效果*



### 执行客户端验证

到目前为止，我们所演示的验证技术都是*服务器端验证*的示例。这意味着用户将数据提交到服务器，服务器验证数据并返回验证结果（要么是数据处理成功，要么是需要更正的错误列表）。

在 Web 应用中，用户通常期望获得即时验证反馈——无需向服务器提交任何内容。这被称为*客户端验证*，通常使用 JavaScript 实现。用户输入的数据在发送到服务器之前会进行验证，从而为用户提供即时反馈和更正问题的机会。

MVC 框架支持*非侵入式客户端验证*。术语*非侵入式*意味着验证规则是通过添加到我们生成的 HTML 元素上的属性来表达的。这些属性由作为 MVC 框架一部分的 JavaScript 库解释，该库反过来依赖并配置了 jQuery Validation 库，而 jQuery Validation 库负责执行实际的验证工作。在接下来的章节中，我们将向你展示内置验证支持的工作原理，并演示如何扩展功能以提供自定义客户端验证。

![图片](img/square.jpg) **提示** 客户端验证侧重于验证单个属性。实际上，使用 MVC 框架内置的支持很难设置模型级别的客户端验证。为此，大多数 MVC 应用对属性级别的问题使用客户端验证，而对整个模型则依赖服务器端验证。

#### 启用和禁用客户端验证

客户端验证由 `Web.config` 文件中的两个设置控制，如清单 23-19 所示。

*清单 23-19. 控制客户端验证*

```
...
  <appSettings>
    <add key="ClientValidationEnabled" value="true"/>
    <add key="UnobtrusiveJavaScriptEnabled" value="true"/>
  </appSettings>
...
```

这两个设置都必须为 `true`，客户端验证才能工作。当你首次创建 MVC 项目时，Visual Studio 会创建这些条目并将其设置为 `true`。

![图片](img/square.jpg) **提示** 你也可以通过在 Razor 代码块中设置 `HtmlHelper.ClientValidationEnabled` 和 `HtmlHelper.UnobtrusiveJavaScriptEnabled` 来按视图配置客户端验证。

我们还必须确保发送到浏览器的 HTML 中引用了三个 JavaScript 库，客户端验证才能工作：

- `/Scripts/jquery-1.7.1.min.js`
- `/Scripts/jquery.validate.min.js`
- `/Scripts/jquery.validate.unobtrusive.min.js`

将这些 JavaScript 文件添加到视图的最简单方法是使用新的*脚本包*功能。这是 MVC 4 的新增功能，我们在第 24 章中进行了描述。本章不会解释这个新功能的工作原理，但你可以看到我们对 `/Views/Shared/_Layout.cshtml` 文件所做的更改，如清单 23-20 所示，该更改使我们所需的脚本可用。（我们本可以对 `MakeBooking` 视图进行相同的更改，但我们更喜欢在布局中导入脚本文件，这样就不必记得对所有视图进行更改）。

*清单 23-20. 将客户端验证所需的 JavaScript 库添加到布局中*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    @Styles.Render("~/Content/css")
    @Scripts.Render("~/bundles/modernizr")
</head>
<body>
    @RenderBody()

    @Scripts.Render("~/bundles/jquery")
    @Scripts.Render("~/bundles/jqueryval")
    @RenderSection("scripts", required: false)
</body>
</html>
```

#### 使用客户端验证

一旦我们启用了客户端验证并确保在布局中引用了 JavaScript 库，就可以开始执行客户端验证了。最简单的方法是应用我们之前用于服务器端验证的元数据属性，例如 `Required`、`Range` 和 `StringLength`。清单 23-21 展示了应用了这些注解的 `Appointment` 模型类（我们移除了 `IValidatableObject` 接口的实现，该接口对客户端验证没有影响）。

*清单 23-21. 应用于 Appointment 模型对象的验证属性*

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {

        [Required]
        [StringLength(10, MinimumLength = 3)]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        public DateTime Date { get; set; }

        public bool TermsAccepted { get; set; }
    }
}
```

要让基本的客户端验证工作，我们只需做到这些。我们应用了略有不同的内置验证属性组合，以便演示一些客户端验证功能，但一旦你将 JavaScript 库包含在发送给客户端的 HTML 中，一切就会自动开始工作。

你可以通过启动应用程序，导航到 `/Home/MakeBooking` URL，并在名称字段中输入字母 `X` 来查看客户端验证的效果。按 Tab 键或单击其他输入元素之一，你将立即看到由在浏览器中运行的 JavaScript 生成的验证消息，如图 23-11 所示。

![图片](img/9781430242369_Fig23-11.jpg)

*图 23-11. 客户端验证功能的即时反馈*

我们在清单 23-21 中将 `StringLength` 验证属性应用于 `Appointment` 类，你在图中看到的正是该属性的错误消息。浏览器中呈现的反馈是即时的，并且没有向服务器发出任何请求。实际上，执行验证的 JavaScript 代码会阻止表单提交，直到没有未解决的验证错误为止。

当用户更正错误时，反馈同样即时。如果你返回到名称属性并继续输入，当你输入的名称长度达到三个或更多字符时，验证错误将被移除。但如果你继续输入直到达到第十一个字符，你会看到错误再次出现。这是因为我们使用 `StringLength` 属性为 `ClientName` 属性指定了最小长度为三个字符，最大长度为十个字符。



#### 理解客户端验证的工作原理

使用 MVC 框架客户端验证功能的好处之一是我们无需编写任何 JavaScript 代码。相反，验证规则通过 HTML 属性来表达。以下是当客户端验证禁用时，`Html.EditorFor`辅助器为`ClientName`属性生成的 HTML：

```
...
<input class="text-box single-line" id="ClientName" name="ClientName" type="text"
    value="" />
...
```

以下是启用客户端验证时，同一属性生成的 HTML：

```
...
<input class="text-box single-line" data-val="true"
    data-val-length="字段 ClientName 必须是字符串，最小长度为 3，最大长度为 10。"
    data-val-length-max="10" data-val-length-min="3"
    data-val-required="ClientName 字段是必填项。" id="ClientName"
    name="ClientName" type="text" value="" />
...
```

MVC 客户端验证支持不会生成任何 JavaScript 或 JSON 数据来指导验证过程；与 MVC 框架的许多其他部分一样，我们依赖约定。添加的第一个属性是`data-val`。jQuery Validation 库通过查找此属性来识别需要验证的字段。

各个验证规则使用`data-val-<name>`形式的属性指定，其中`name`是要应用的规则。例如，我们应用于模型类的`Required`属性在 HTML 中生成了`data-val-required`属性。与该属性关联的值是规则对应的错误消息。某些规则需要额外的属性；你可以在长度规则中看到这一点，它包含`data-val-length-min`和`data-val-length-max`属性，用于指定允许的最小和最大字符串长度。

所需验证和长度验证规则的解释由 jQuery Validation 库提供，MVC 客户端验证功能正是构建在该库之上。

MVC 客户端验证的一个优秀特性是，我们用于指定验证规则的相同属性既应用于客户端*也*应用于服务器。这意味着来自不支持 JavaScript 的浏览器的数据与支持 JavaScript 的浏览器受到相同的验证，无需我们付出额外努力。

**MVC 客户端验证与 jQuery 验证**

MVC 客户端验证功能构建在 jQuery Validation 库之上。如果你愿意，可以直接使用 Validation 库而忽略 MVC 功能。Validation 库非常灵活且功能丰富；即使只是为了了解如何自定义 MVC 功能以充分利用可用的验证选项，也值得深入研究。Adam 在他的*Pro jQuery*一书（Apress, 2012）中深入介绍了 jQuery Validation 库。

### 执行远程验证

本章我们将介绍的最后一个验证功能是*远程验证*。这是一种客户端验证技术，它调用服务器上的操作方法执行验证。

远程验证的一个常见示例是检查用户名在需要唯一性的应用程序中是否可用；用户提交数据后，执行客户端验证。在此过程中，会向服务器发送一个 Ajax 请求，以验证所请求的用户名。如果用户名已被占用，则会显示验证错误，以便用户输入其他值。

这看起来可能像常规的服务器端验证，但这种方法有一些好处。首先，只有某些属性会进行远程验证；客户端验证的好处仍然适用于用户输入的所有其他数据值。其次，请求相对轻量，专注于验证，而不是处理整个模型对象。这意味着我们可以最小化请求带来的性能影响。

第三个区别是远程验证在后台执行。用户无需点击提交按钮然后等待新视图渲染并返回。这提供了更灵敏的用户体验，尤其是在浏览器和服务器之间存在慢速网络时。

话虽如此，远程验证是一种折衷方案；它允许我们在客户端验证和服务器端验证之间取得平衡，但它确实需要向应用程序服务器发送请求，并且验证速度不如常规客户端验证快。

使用远程验证的第一步是创建一个能够验证我们模型属性的操作方法。我们将验证`Appointment`模型的`Date`属性，以确保请求的预约时间在未来（这是本章开头使用的原始验证规则之一，但无法使用标准客户端验证功能进行验证）。在清单 23-22 中，你可以看到我们添加到`Home`控制器的`ValidateDate`操作方法。

*清单 23-22. 在 Home 控制器中添加验证操作方法*

```
using System;
using System.Web.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {

        public ViewResult MakeBooking() {
            return View(new Appointment { Date = DateTime.Now });
        }

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt) {
            if (ModelState.IsValid) {
                // 在实际项目中，此处会包含将新 Appointment 存储到
                // 仓库的语句
                return View("Completed", appt);
            } else {
                return View();
            }
        }

        public JsonResult ValidateDate(string Date) {
            DateTime parsedDate;

            if (!DateTime.TryParse(Date, out parsedDate)) {
                return Json("请输入有效日期（mm/dd/yyyy）",
                    JsonRequestBehavior.AllowGet);
            } else if (DateTime.Now > parsedDate) {
                return Json("请输入未来的日期",
                    JsonRequestBehavior.AllowGet);
            } else {
                return Json(true, JsonRequestBehavior.AllowGet);
            }
        }
    }
}
```

支持远程验证的操作方法必须返回`JsonResult`类型，这告诉 MVC 框架我们正在处理 JSON 数据。除了结果之外，验证操作方法必须定义一个参数，其名称与正在验证的数据字段名称相同。在我们的示例中，这是`Date`。我们确保能够从用户提交的值中解析出`DateTime`对象，如果能够解析，则检查日期是否在未来。



![Image](img/square.jpg) **提示** 我们本可以利用模型绑定，使动作方法的参数成为 `DateTime` 对象，但这样做意味着如果用户输入了像 `apple` 这样的无意义值，我们的验证方法将不会被调用。这是因为模型绑定器无法从 `apple` 创建 `DateTime` 对象，并在尝试时抛出异常。远程验证功能无法表达这种异常，因此它会被静默丢弃。这会产生一个不幸的后果：*不会*高亮显示数据字段，从而给用户造成其输入值有效的印象。作为一般规则，远程验证的最佳方法是在动作方法中接受 `string` 参数，并显式执行任何类型转换、解析或模型绑定。

我们使用 `Json` 方法表达验证结果，该方法会创建一个 JSON 格式的结果，供客户端远程验证脚本解析和处理。如果正在处理的值满足我们的要求，则将 `true` 作为参数传递给 `Json` 方法，如下所示：

```
return Json(true, JsonRequestBehavior.AllowGet);
```

如果我们对该值不满意，则将用户应看到的验证错误消息作为参数传递，如下所示：

```
return Json("请输入一个未来的日期", JsonRequestBehavior.AllowGet);
```

在这两种情况下，我们还必须将 `JsonRequestBehavior.AllowGet` 值作为参数传递。这是因为 MVC 框架默认禁止产生 JSON 的 `GET` 请求，我们必须覆盖此行为。如果没有这个额外的参数，验证请求将静默失败，并且不会向客户端显示任何验证错误。

要使用远程验证方法，我们在模型类中要验证的属性上应用 `Remote` 特性。在清单 23-23 中，你可以看到我们如何将特性应用于 `Date` 属性。

*清单 23-23. 在模型类上使用 Remote 特性*

```
using System;
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace ModelValidation.Models {
    public class Appointment {

        [Required]
        [StringLength(10, MinimumLength = 3)]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        [Remote("ValidateDate", "Home")]
        public DateTime Date { get; set; }

        public bool TermsAccepted { get; set; }
    }
}
```

该特性的参数是动作的名称和控制器，用于生成 JavaScript 验证库将调用的 URL 以执行验证；在我们的例子中，是 `Home` 控制器上的 `ValidateDate` 动作。

你可以通过启动应用程序，导航到 `/Home/MakeBooking` URL，并输入一个过去的日期来查看远程验证的工作方式。当你输入时，你将看到验证消息出现，如图 23-12 所示。

![Image](img/9781430242369_Fig23-12.jpg)

*图 23-12. 执行远程验证*

![Image](img/square.jpg) **警告** 当用户首次提交表单时，验证动作方法将被调用，之后每次用户编辑数据时也会再次调用。本质上，每次按键都会导致对我们的服务器进行一次调用。对于某些应用程序，这可能是大量的请求，在指定应用程序在生产环境中所需的服务器容量和带宽时必须考虑到这一点。此外，对于验证成本较高的属性（例如，如果必须查询一个缓慢的 Web 服务来确定用户名是否唯一），你可能选择*不*使用远程验证。

### 总结

在本章中，我们研究了执行模型验证的各种可用技术，确保用户提供的数据与我们施加在数据模型上的约束一致。

模型验证是一个重要的主题，为我们的应用程序设置正确的验证对于确保用户获得良好且无挫败感的体验至关重要。同样重要的是，我们维护了领域模型的完整性，并且不会在系统中最终得到低质量或有问题的数据。

## 第 24 章

![Image](img/3squ.jpg)

## 捆绑包与显示模式

在本章中，我们将介绍 MVC 框架提供的两个功能，它们使开发 Web 应用程序的客户端部分变得更简单、更容易。第一个功能称为*捆绑包*，它允许我们组织和优化视图和布局导致浏览器从服务器请求的 CSS 和 JavaScript 文件。第二个功能称为*显示模式*，它允许我们针对不同类型的设备使用不同的视图。



### 理解默认脚本库

本章中向你展示的一些功能与 JavaScript 文件的管理有关。当你使用除 `Empty` 之外的任何模板选项创建 MVC 项目时，Visual Studio 会向 `Scripts` 文件夹添加一组 JavaScript 库。这些库是开发客户端应用程序的丰富客户端功能时最广泛使用的一些库，我们在表 24-1 中对此进行了描述。

![图片](img/tab_24_1.jpg)

我们不打算在本书中向你展示如何使用这些库，部分原因在于这是一本关于服务器端框架的书，另一部分原因在于这些库本身都是值得单独成篇的严肃库。我们强烈建议你了解这些库，因为我们认为它们非常出色，能让 Web 应用程序开发更简单、更健壮。

![图片](img/square.jpg) **注意** 我们必须承认我们带有偏见。Steve 创建了 Knockout 库，Adam 在他的著作 *Pro jQuery*（Apress，2012）和 *Pro JavaScript for Web App Development*（Apress，2012）中广泛撰写了关于这些库（以及一般的客户端 Web 开发）的内容。所有这些 JavaScript 库都有替代方案，尽管我们偏爱微软在新 MVC 项目中包含的那些库，但我们确信，如果你无法与表中所示的某个库相处融洽，你也能找到适合你的替代方案。

除了表 24-1 中所示的流行库之外，`Scripts` 文件夹还包含一些包含 Visual Studio 或 MVC 特定功能的附加库。我们在表 24-2 中对此进行了描述。

![图片](img/tab_24_2.jpg)

对于支持 Visual Studio 代码补全的脚本文件，你无需进行任何特殊操作。当它们位于应用程序项目中时，Visual Studio 会自动找到并使用它们。我们在第 21 章和第 23 章中描述了非侵入式 Ajax 和验证库。它们在 MVC 框架及其所依赖的 jQuery 功能之间起到了很好的桥梁作用。

我们在表 24-1 和表 24-2 中描述的许多文件在 `Scripts` 文件夹中都有两个版本——常规版本和压缩版本。常规版本包含带有注释、空白以及有意义的函数和变量名的 JavaScript 代码。这些版本非常适合调试，因为你可以通读源代码并找出问题所在（JavaScript 的一个优点是其源代码易于阅读，因为 JavaScript 文件直到到达浏览器才会被编译）。

常规 JavaScript 文件的问题在于它们体积庞大。那些有用的注释以及有意义的变量和函数名都需要占用文件空间，这意味着更长的下载时间以及服务器在提供 JavaScript 代码时需要更多的带宽。

压缩文件包含相应常规文件中定义的相同功能，但所有人类可读的名称、注释和空白都被剥离，以使文件更小。为了让你了解其效果，Visual Studio 添加到新项目中的常规 jQuery 库大小为 252KB，而压缩版本为 92KB。你可能会想，为什么有人会在意 160KB 的差异，但如果你每天处理数百万次请求，这种差异就会开始累积——无论是用户等待获取 JavaScript 代码的时间，还是你需要为服务器购买的带宽量。

![图片](img/square.jpg) **提示** 压缩后的 JavaScript 文件仍然包含文本，但非常难以阅读。要了解我们的意思，只需打开一个压缩库并查看其内容，Visual Studio 会很乐意显示这些内容。

压缩文件的缺点是它们使得调试问题变得困难，这就是为什么开发通常使用常规文件进行，然后在部署应用程序时替换为压缩版本。

文件的压缩版本通常用 `.min` 表示；例如，`jQuery-1.7.1.js` 文件的压缩版本是 `jQuery-1.7.1.min.js`。然而，并非所有库都遵循此约定；例如，`knockout-2.1.0.js` 文件是压缩文件，而 `knockout-2.1.0.debug.js` 包含人类可读的代码。

MVC 框架包含一些有用的功能，可帮助你管理应用程序使用的 JavaScript 文件。既然你已经了解了这些文件是什么以及它们的作用，我们可以继续创建示例应用程序，这将使我们能够演示这些管理功能。



### 准备示例应用程序

在本章中，我们使用`Basic`模板选项创建了一个名为`ClientFeatures`的新 MVC 项目。我们将基于上一章使用的应用程序创建一个变体，因此首先在`Models`文件夹中创建了一个名为`Appointment.cs`的新类文件。

你可以在清单 24-1 中查看此文件的内容。

*清单 24-1\. Appointment 模型类*

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ClientFeatures.Models {
    public class Appointment {

        [Required]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        public DateTime Date { get; set; }

        public bool TermsAccepted { get; set; }
    }
}
```

我们创建了一个操作`Appointment`模型类的`Home`控制器，如清单 24-2 所示。

*清单 24-2\. ClientFeatures 应用程序中的 Home 控制器*

```
using System;
using System.Web.Mvc;
using ClientFeatures.Models;

namespace ClientFeatures.Controllers {
    public class HomeController : Controller {

        public ViewResult MakeBooking() {
            return View(new Appointment {
                ClientName = "Adam",
                Date = DateTime.Now.AddDays(2),
                TermsAccepted = true
            });
        }

        [HttpPost]
        public JsonResult MakeBooking(Appointment appt) {
            // 在实际项目中，此处应包含将新 Appointment 存储到
            // 仓库的语句
            return Json(appt, JsonRequestBehavior.AllowGet);
        }
    }
}
```

该控制器中有两个版本的`MakeBooking`方法。无参数版本创建一个`Appointment`对象并将其传递给`View`方法以渲染默认视图。`HttpPost`版本的`MakeBooking`方法依赖模型绑定器创建`Appointment`对象，并使用`Json`方法将`Appointment`编码并以 JSON 格式发送回客户端。

本章我们专注于支持客户端开发的 MVC 框架特性，因此在控制器中采取了一些捷径，这些做法在实际项目中既不理智也无用处。最重要的是，当收到 HTTP POST 请求时，我们不执行任何验证，只是将模型绑定器创建的对象详细信息以 JSON 格式发送回浏览器（不支持对 POST 请求的 HTML 响应）。

我们希望尽可能简化使用我们在`/Views/Home/MakeBooking.cshtml`文件中定义的启用 Ajax 的`form`元素，你可以在清单 24-3 中看到它。我们关注的是视图中的`script`和`link`元素，与应用程序的交互则次要得多。

*清单 24-3\. MakeBooking 视图*

```
@model ClientFeatures.Models.Appointment

@{
    ViewBag.Title = "进行预约";
    AjaxOptions ajaxOpts = new AjaxOptions {
        OnSuccess = "processResponse"
    };
}
<h4>预约</h4>

<link rel="stylesheet" href="~/Content/CustomStyles.css" />
<script src="~/Scripts/jquery-1.7.1.min.js"></script>
<script src="~/Scripts/jquery.validate.js"></script>
<script src="~/Scripts/jquery.validate.unobtrusive.js"></script>
<script src="~/Scripts/jquery.unobtrusive-ajax.js"></script>

<script type="text/javascript">
    function processResponse(appt) {
        $('#successClientName').text(appt.ClientName);
        $('#successDate').text(processDate(appt.Date));
        switchViews();
    }

    function processDate(dateString) {
        return new Date(parseInt(dateString.substr(6,
            dateString.length - 8))).toDateString();
    }

    function switchViews() {
        var hidden = $('.hidden');
        var visible = $('.visible');
        hidden.removeClass("hidden").addClass("visible");
        visible.removeClass("visible").addClass("hidden");
    }

    $(document).ready(function () {
        $('#backButton').click(function (e) {
            switchViews();
        });
    });
</script>

<div id="formDiv" class="visible">
    @using (Ajax.BeginForm(ajaxOpts)) {
        @Html.ValidationSummary(true)    
        <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
        <p>您的姓名: @Html.EditorFor(m => m.ClientName)</p>
        <p>@Html.ValidationMessageFor(m => m.Date)</p>
        <p>预约日期: @Html.EditorFor(m => m.Date)</p>
        <p>@Html.ValidationMessageFor(m => m.TermsAccepted)</p>
        <p>@Html.EditorFor(m => m.TermsAccepted) 我接受条款与条件</p>    
        <input type="submit" value="进行预约" />
    }
</div>
<div id="successDiv" class="hidden">
    <h4>您的预约已确认</h4>
    <p>您的姓名是: <b id="successClientName"></b></p>
    <p>您的预约日期是: <b id="successDate"></b></p>
    <button id="backButton">返回</button>
</div>
```

在此视图中，有两个`div`元素。第一个在视图首次渲染时显示给用户，包含一个启用 Ajax 的表单。提交表单时，我们通过隐藏表单并显示另一个`div`元素来响应服务器对 Ajax 请求的响应，该元素用于显示预约确认的详细信息。

我们包含了`Scripts`文件夹中的多个标准 JavaScript 库，并定义了一个包含特定于此视图的简单 jQuery 代码的本地`script`元素。我们还添加了一个`link`元素，用于加载`/Content`文件夹中名为`CustomStyles.css`的 CSS 文件，你可以在清单 24-4 中看到它。

*清单 24-4\. CustomStyles.css 文件的内容*

```
div.hidden { display: none;}
div.visible { display: block;}
```

我们希望在无需创建复杂应用程序的情况下，为复杂的视图文件创建一个典型场景，这就是为什么我们添加了一个仅包含两种样式的 CSS 文件，以及为什么我们为一个非常简单的视图使用了一堆 jQuery 库。关键点在于需要管理大量文件。当你编写实际应用程序时，你会惊讶于视图中需要处理的脚本和样式文件数量之多。

你可以通过启动应用程序并导航到`/Home/MakeBooking` URL 来查看示例应用程序的工作方式。表单已预填充数据，因此你只需点击`进行预约`按钮即可使用 Ajax 将表单数据提交到服务器。收到响应后，你将看到模型绑定器根据表单数据创建的`Appointment`对象的摘要，以及一个`button`元素，该元素将带你返回表单，如图图 24-1 所示。

![图片](img/9781430242369_Fig24-01.jpg)

*图 24-1\. 使用示例应用程序*

### 管理脚本和样式表

我们在清单 24-3 中创建的视图是我们在实际项目中常见的 MVC 项目典型。其中混合了`Scripts`文件夹中的库、`Content`文件夹中的 CSS 样式表、本地脚本元素，当然还有 HTML 和 Razor 标记。

开发人员倾向于像编写 HTML 页面一样编写视图文件，这虽然没问题，但并非最有效的方法。正如我们将在后续章节中展示的那样，我们的`MakeBooking.cshtml`视图文件中存在一些隐藏问题。我们可以在管理脚本和样式表的方式上进行多项改进。



#### 分析脚本和样式表加载

在考虑对任何项目进行任何形式的优化时，你都需要从测量数据开始。我们都追求高效且优化的应用程序，但经验告诉我们，人们常常急于优化那些影响不大的问题，并在此过程中做出日后会引发问题的设计决策。

针对本章将要探讨的问题，我们将使用 Internet Explorer 10 的 `F12 工具`（之所以这么叫，是因为你可以通过按 F12 键来访问它）进行测量。加载应用程序，导航到 `/Home/MakeBooking` URL，然后按 F12 键。当工具窗口打开时，导航到 `Network` 选项卡并点击 `Start Capturing` 按钮。重新加载浏览器选项卡的内容（在浏览器窗口中右键单击并选择 `Refresh`），你将看到如图 Figure 24-2 所示的结果。

![Image](img/9781430242369_Fig24-02.jpg)

*图 24-2\. 分析示例应用程序的脚本和样式表加载*

IE10 中的 F12 工具允许你分析应用程序发出的网络请求。（如果你没有使用 Internet Explorer，还有其他工具可用。我们最喜欢的是 Fiddler，你可以从 [`www.fiddler2.com`](http://www.fiddler2.com) 免费获取）。

为了能够比较我们在本章中进行的优化，我们将使用 Figure 24-2 中显示的数据作为基准。以下是关键数据：

*   浏览器为 `/Home/MakeBooking` URL 发出了九个请求。
*   有两个 CSS 文件请求。
*   有六个 JavaScript 文件请求。
*   从浏览器发送到服务器的总字节数为 2,978 字节。
*   从服务器发送到浏览器的总字节数为 470,417 字节。

这是我们应用程序的最差情况分析，因为我们在重新加载视图之前清除了浏览器的缓存。我们这样做是因为它允许我们轻松创建一个可测量的起点，尽管我们知道在实际使用中，浏览器会缓存先前请求的文件，从而改善性能。

如果我们不清除缓存就重新加载 `/Home/MakeBooking` URL，则会得到以下结果：

*   浏览器为 `/Home/MakeBooking` URL 发出了九个请求。
*   有两个 CSS 文件请求。
*   有六个 JavaScript 文件请求。
*   从浏览器发送到服务器的总字节数为 2,722 字节。
*   从服务器发送到浏览器的总字节数为 6,302 字节。

这是我们最佳情况下的场景，其中所有 CSS 和 JavaScript 文件的请求都可以通过使用先前缓存的文件来满足。

![Image](img/square.jpg)**注意** 在实际项目中，我们会在此处停下来，尝试判断是否存在需要解决的问题。对于一个简单的网页来说，470K 的带宽似乎很大，但具体情况要具体分析。我们可能正在开发一个用于内网的应用程序，那里带宽充足且廉价，任何形式的优化都比不上开发人员的成本，而开发人员本可以从事更重要的项目。同样，我们可能正在编写一个通过互联网运行的应用程序，其高价值客户位于网速较慢的国家——在这种情况下，花时间优化应用程序的每个方面是值得的。我们的观点是，你不应自动假设必须将每一项优化都塞进每一个应用程序中——通常会有更重要的事情值得你去做。（如果你在未告知任何人的情况下偷偷优化你的应用程序，*总是*这种情况。隐形优化是个坏主意，最终会给你带来麻烦）。

如果你查看为视图下载的 JavaScript 文件列表，你会注意到我们重现了两个非常常见的问题。第一个问题是，我们混合使用了压缩版和常规版的 JavaScript 文件。这虽然不是什么大问题，但确实意味着在开发过程中，我们将无法轻松调试所有库代码。

第二个问题是，我们同时下载了 jQuery 库的压缩版和常规版。发生这种情况是因为布局也在加载一些 JavaScript 和 CSS 文件，而我们缺乏协调意味着我们正在强制浏览器下载它已经拥有的代码。

我们经常看到这两个问题。我们将向你展示 MVC 框架中帮助你控制脚本和 CSS 文件的功能。更广泛地说，我们还将向你展示如何减少浏览器必须向服务器发出的请求数量以及需要下载的数据量。



### 使用脚本和样式包

我们的第一步是将 JavaScript 和 CSS 文件组织成*包*，这样我们就可以将它们视为一个整体。包在 `/App_Start/BundleConfig.cs` 文件中定义。我们在清单 24-5 中列出了该文件的默认内容（由 Visual Studio 创建）。

*清单 24-5\. BundleConfig.cs 文件的默认内容*

```
using System.Web;
using System.Web.Optimization;

namespace ClientFeatures {
    public class BundleConfig {
        public static void RegisterBundles(BundleCollection bundles) {

            bundles.Add(new ScriptBundle("~/bundles/jquery").Include(
                        "~/Scripts/jquery-{version}.js"));

            bundles.Add(new ScriptBundle("~/bundles/jqueryui").Include(
                        "~/Scripts/jquery-ui-{version}.js"));

            bundles.Add(new ScriptBundle("~/bundles/jqueryval").Include(
                        "~/Scripts/jquery.unobtrusive*",
                        "~/Scripts/jquery.validate*"));

            bundles.Add(new ScriptBundle("~/bundles/modernizr").Include(
                        "~/Scripts/modernizr-*"));
            bundles.Add(new StyleBundle("~/Content/css").Include("~/Content/site.css"));

            bundles.Add(new StyleBundle("~/Content/themes/base/css").Include(
                        "~/Content/themes/base/jquery.ui.core.css",
                        "~/Content/themes/base/jquery.ui.resizable.css",
                        "~/Content/themes/base/jquery.ui.selectable.css",
                        "~/Content/themes/base/jquery.ui.accordion.css",
                        "~/Content/themes/base/jquery.ui.autocomplete.css",
                        "~/Content/themes/base/jquery.ui.button.css",
                        "~/Content/themes/base/jquery.ui.dialog.css",
                        "~/Content/themes/base/jquery.ui.slider.css",
                        "~/Content/themes/base/jquery.ui.tabs.css",
                        "~/Content/themes/base/jquery.ui.datepicker.css",
                        "~/Content/themes/base/jquery.ui.progressbar.css",
                        "~/Content/themes/base/jquery.ui.theme.css"));
        }
    }
}
```

当 MVC 框架应用程序首次启动时，`Global.asax` 中的 `Application_Start` 方法会调用静态的 `RegisterBundles` 方法。`RegisterBundles` 方法接收一个 `BundleCollection` 对象，我们通过该对象的 `Add` 方法来注册新的文件包。

![Image](img/square.jpg) **提示** 用于创建包的类位于 `System.Web.Optimization` 命名空间中，在我们撰写本文时，该命名空间的 MSDN API 文档并不容易找到。如果你想了解更多关于此命名空间中类的信息，可以直接访问 [`msdn.microsoft.com/en-us/library/system.web.optimization.aspx`](http://msdn.microsoft.com/en-us/library/system.web.optimization.aspx)。

我们可以为脚本文件和样式表创建包，并且务必将这两种类型的文件分开，因为 MVC 框架对它们的优化方式不同。样式由 `StyleBundle` 类表示，脚本由 `ScriptBundle` 类表示。

当你创建一个新包时，需要实例化 `StyleBundle` 或 `ScriptBundle`，这两个类的构造函数都接收一个参数，即该包被引用时使用的路径。该路径将作为浏览器请求包内容的 URL，因此务必使用一种不会与你应用程序支持的路由冲突的路径方案。最安全的方式是以 `~/bundles` 或 `~/Content` 开头。（随着我们解释包的工作原理，这一点的重要性将变得显而易见）。

创建 `StyleBundle` 或 `ScriptBundle` 对象后，使用 `Include` 方法添加该包将包含的样式表或脚本文件的详细信息。有一些很棒的功能可以让你的包更加灵活。为了演示这一点，我们在 `BundleConfig.cs` 文件中编辑并简化了示例应用程序支持的包，如清单 24-6 所示。我们添加了一个新包，编辑了一个现有包，并移除了所有不需要的包。

*清单 24-6\. 自定义包配置*

```
using System.Web;
using System.Web.Optimization;

namespace ClientFeatures {
    public class BundleConfig {
        public static void RegisterBundles(BundleCollection bundles) {
            bundles.Add(new StyleBundle("~/Content/css").Include("~/Content/*.css"));

            bundles.Add(new ScriptBundle("~/bundles/clientfeaturesscripts")
            .Include("~/Scripts/jquery-{version}.js",
            "~/Scripts/jquery.validate.js",
            "~/Scripts/jquery.validate.unobtrusive.js",
            "~/Scripts/jquery.unobtrusive-ajax.js"));

        }
    }
}
```

我们首先修改了路径为 `~/Content/css` 的 `StyleBundle`。我们希望这个包包含应用程序中所有的 CSS 文件，因此我们将传递给 `Include` 方法的参数从 `~/Content/site.css`（指向单个文件）改为 `~/Content/*.css`。星号（`*`）是一个通配符，这意味着我们的包现在引用了项目中 `/Content` 文件夹下的所有 CSS 文件。这是一种确保目录中的文件自动包含在包中的绝佳方式，并且文件加载的顺序并不重要。浏览器加载 CSS 文件的顺序并不重要，因此使用通配符完全没问题；但如果你依赖 CSS 样式优先级规则，则需要逐个列出文件以确保特定的顺序。

对 `BundleConfig.cs` 文件的添加是一个 `ScriptBundle`，我们将其路径设置为 `~/bundles/clientfeaturesscripts`。稍后我们在应用程序中应用这两个包时，会再次看到它们的路径。对于这个包，我们使用 `Include` 方法指定了各个 JavaScript 文件，并用逗号分隔，因为我们只需要 `Scripts` 文件夹中的部分文件，并且我们关心浏览器加载和执行代码的顺序。

请注意我们是如何指定 jQuery 库文件的：

```
...
~/Scripts/jquery-{version}.js
...
```

文件名中的 `{version}` 部分非常方便，因为它可以匹配指定文件的任何版本，并根据应用程序的配置选择常规版本或压缩版本。MVC 4 自带 jQuery 库的 1.7.1 版本，这意味着在开发过程中，我们的包将包含 `/Scripts/jquery-1.7.1.js`，而在部署时则包含 `/Scripts/jquery-1.7.1.min.js`。

![Image](img/square.jpg) **提示** 选择常规版本还是压缩版本取决于 `Web.config` 文件中的 `compilation` 元素。当 `debug` 属性设置为 `true` 时使用常规版本，当 debug 为 `false` 时使用压缩版本。我们将在本章后面将应用程序从调试模式切换到部署模式，以便你了解具体操作。

使用 `{version}` 的好处是，你可以将使用的库更新到新版本，而无需重新定义包。缺点是 `{version}` 标记无法区分同一目录中同一库的两个版本。例如，如果我们在 `Scripts` 文件夹中添加 `jquery-1.7.2.js` 文件，那么 1.7.1 和 1.7.2 两个版本的文件都会被发送到客户端。由于这会破坏我们的优化，我们必须确保 `/Scripts` 文件夹中只存在该库的一个版本。



![Image](img/square.jpg) **提示** MVC 框架足够智能，在处理捆绑包中的 `{version}` 时会忽略 IntelliSense 文件，但我们始终会检查浏览器请求的内容，因为很容易包含不需要的文件。稍后你将看到我们是如何做到这一点的。

#### 应用捆绑包

应用捆绑包时，我们首先需要准备视图。第一步是可选的，但它能让 MVC 框架为我们的应用程序执行最大程度的优化。我们创建了一个新的 `/Scripts/Home` 文件夹，并在其中添加了一个名为 `MakeBooking.js` 的 JavaScript 文件。这是我们遵循的约定，用于按控制器组织每个页面的 JavaScript 文件。你可以在清单 24-7 中查看 `MakeBooking.js` 文件的内容。

*清单 24-7\. MakeBooking.js 文件的内容*

```
function processResponse(appt) {
    $('#successClientName').text(appt.ClientName);
    $('#successDate').text(processDate(appt.Date));
    switchViews();
}

function processDate(dateString) {
    return new Date(parseInt(dateString.substr(6,
        dateString.length - 8))).toDateString();
}

function switchViews() {
    var hidden = $('.hidden');
    var visible = $('.visible');
    hidden.removeClass("hidden").addClass("visible");
    visible.removeClass("visible").addClass("hidden");
}

$(document).ready(function () {
    $('#backButton').click(function (e) {
        switchViews();
    });
});
```

这与我们之前使用的代码相同——只是将其移到了一个单独的文件中。下一步是修改 `/Views/Home/MakeBooking.cshtml` 视图文件，移除我们已为其创建捆绑包的 `link` 和 `script` 元素，如清单 24-8 所示。我们只希望浏览器请求它需要的文件；保留这些元素会导致重复请求。唯一保留的 `script` 元素是引用我们在清单 24-7 中创建的视图特定 `MakeBooking.js` 文件的元素。

*清单 24-8\. 从 MakeBooking.cshtml 视图文件中移除 Script 和 Link 元素*

```
@model ClientFeatures.Models.Appointment

@{
    ViewBag.Title = "Make A Booking";
    AjaxOptions ajaxOpts = new AjaxOptions {
        OnSuccess = "processResponse"
    };
}
<h4>Book an Appointment</h4>

<script src="~/Scripts/Home/MakeBooking.js" type="text/javascript"></script>

<div id="formDiv" class="visible">
    @using (Ajax.BeginForm(ajaxOpts)) {
        @Html.ValidationSummary(true)    
        <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
        <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
        <p>@Html.ValidationMessageFor(m => m.Date)</p>
        <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
        <p>@Html.ValidationMessageFor(m => m.TermsAccepted)</p>
        <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>    
        <input type="submit" value="Make Booking" />
    }
</div>
<div id="successDiv" class="hidden">
    <h4>Your appointment is confirmed</h4>
    <p>Your name is: <b id="successClientName"></b></p>
    <p>The date of your appointment is: <b id="successDate"></b></p>
    <button id="backButton">Back</button>
</div>
```

你可以在视图文件中引用捆绑包，但我们倾向于仅为跨多个视图共享的内容创建捆绑包，这意味着我们在布局文件中应用捆绑包。在清单 24-9 中，你可以看到 Visual Studio 添加到项目中的 `/Views/Shared/_Layout.cshtml` 文件。

*清单 24-9\. Visual Studio 添加到项目中的布局文件*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>

    @Styles.Render("~/Content/css")
    @Scripts.Render("~/bundles/modernizr")
</head>
<body>
    @RenderBody()

    @Scripts.Render("~/bundles/jquery")

    @RenderSection("scripts", required: false)
</body>
</html>
```

捆绑包通过 `@Scripts.Render` 和 `@Styles.Render` 辅助方法添加。你可以看到布局中已经包含了三个捆绑包，我们已将其加粗标记。两次对 `@Scripts.Render` 的调用解释了部分初始配置文件数据。`~/bundles/jquery` 捆绑包是导致浏览器请求两个 jQuery 库副本的原因。`~/bundles/modernizr` 捆绑包使浏览器请求一个我们在简单应用程序中未使用的库。

实际上，只有 `~/Content/css` 捆绑包对我们有所帮助，因为它加载了原始捆绑包定义中的 `/Content/Site.css` 文件，并且在我们在清单 24-9 中进行更改后，现在将加载 `/Content` 文件夹中的所有 CSS 文件。为了获得我们想要的行为，我们编辑了 `_Layout.cshtml` 文件，以使用我们新定义的捆绑包并移除不需要的引用，如清单 24-10 所示。

*清单 24-10\. 确保正确的捆绑包正在使用 _Layout.cshtml 文件*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    @Styles.Render("~/Content/css")
</head>
<body>
    @RenderBody()

    @Scripts.Render("~/bundles/clientfeaturesscripts")

    @RenderSection("scripts", required: false)
</body>
</html>
```

你可以通过启动应用程序、导航到 `/Home/MakeBooking` URL 并查看页面源代码，来查看这些辅助方法生成的 HTML。以下是 `Styles.Render` 方法为 `~/Content/css` 捆绑包生成的输出：

```
...
<link href="/Content/CustomStyles.css" rel="stylesheet"/>
<link href="/Content/Site.css" rel="stylesheet"/>
...
```

以下是 `Scripts.Render` 方法生成的输出：

```
...
<script src="/Scripts/jquery-1.7.1.js"></script>
<script src="/Scripts/jquery.unobtrusive-ajax.js"></script>
<script src="/Scripts/jquery.validate.js"></script>
<script src="/Scripts/jquery.validate.unobtrusive.js"></script>
...
```



#### 使用脚本节

我们还有一件事要做。视图专属的 JavaScript 代码位于 `/Scripts/Home/MakeBooking.js` 文件中，它依赖 `jQuery` 来为按钮设置事件处理程序。这意味着我们必须确保 `jQuery` 文件在 `MakeBooking.js` 文件之前加载。如果你查看清单 24-10 中的布局，会发现对 `RenderBody` 方法的调用位于对 `Scripts.Render` 的调用之前，这意味着视图中的 `script` 元素出现在布局中的 `script` 元素之前，因此我们的按钮代码将无法正常工作。（它要么静默失败，要么报告 JavaScript 错误，具体取决于所使用的浏览器。）

我们可以通过将 `Scripts.Render` 调用移动到视图的 `head` 元素中来修复此问题；事实上，这通常是我们采取的做法。不过，我们也可以利用 `_Layout.cshtml` 文件中定义的可选 `scripts` 节，你可以在清单 24-10 中看到它。在清单 24-11 中，你可以看到我们如何更新了 `MakeBooking.cshtml` 视图来使用此节。

*清单 24-11\. 在视图中使用可选脚本节*

```
@model ClientFeatures.Models.Appointment

@{
    ViewBag.Title = "Make A Booking";
    AjaxOptions ajaxOpts = new AjaxOptions {
        OnSuccess = "processResponse"
    };
}
<h4>Book an Appointment</h4>
@section scripts {
<script src="~/Scripts/Home/MakeBooking.js" type="text/javascript"></script>
}
<div id="formDiv" class="visible">
    @using (Ajax.BeginForm(ajaxOpts)) {
        @Html.ValidationSummary(true)    
        <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
        <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
        <p>@Html.ValidationMessageFor(m => m.Date)</p>
        <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
        <p>@Html.ValidationMessageFor(m => m.TermsAccepted)</p>
        <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>    
        <input type="submit" value="Make Booking" />
    }
</div>
<div id="successDiv" class="hidden">
    <h4>Your appointment is confirmed</h4>
    <p>Your name is: <b id="successClientName"></b></p>
    <p>The date of your appointment is: <b id="successDate"></b></p>
    <button id="backButton">Back</button>
</div>
```

`scripts` 节出现在布局中对 `Scripts.Render` 的调用之后，这意味着我们的视图专属脚本将在 `jQuery` 之后才加载，因此我们的按钮元素将按预期工作。这是使用捆绑包时极其常见的错误，因此我们特意演示了这一点。

#### 分析变更效果

我们已经定义了自己的捆绑包，移除了不需要的 JavaScript 引用，并总体上整理了对脚本和样式表的使用。现在是时候分析我们的变更效果，并了解其中的差异了。

为此，我们清除了浏览器缓存，导航到 `/Home/MakeBooking` URL，并使用 F12 工具监控浏览器发出的请求。你可以在图 24-3 中看到结果。

![Image](img/9781430242369_Fig24-03.jpg)

*图 24-3\. 使用捆绑包进行分析*

以下是分析信息的摘要：

*   浏览器对 `/Home/MakeBooking` URL 发出了 8 个请求。
*   有 2 个 CSS 文件请求。
*   有 5 个 JavaScript 文件请求。
*   从浏览器发送到服务器的数据总量为 2,638 字节。
*   从服务器发送到浏览器的数据总量为 326,549 字节。

这还不错。我们已将发送到浏览器的数据量削减了约 30%。但是，当我们将应用程序从调试配置切换到部署配置时，应该会获得更大的收益。我们通过将 `Web.config` 文件中 `compilation` 元素的 `debug` 属性设置为 `false` 来实现这一点，如清单 24-12 所示。

*清单 24-12\. 在 Web.config 文件中禁用调试模式*

```
...
<system.web>
    <httpRuntime targetFramework="4.5" />
    <compilation debug="true" targetFramework="4.5" />
...
```

完成此更改后，我们重新启动应用程序，清除浏览器缓存，并再次分析网络请求。你可以在图 24-4 中看到结果。

![Image](img/9781430242369_Fig24-04.jpg)

*图 24-4\. 在部署配置中使用捆绑包进行分析*

以下是分析信息的摘要：

*   浏览器对 `/Home/MakeBooking` URL 发出了 4 个请求。
*   有 1 个 CSS 请求。
*   有 2 个 JavaScript 文件请求。
*   从浏览器发送到服务器的数据总量为 1,372 字节。
*   从服务器发送到浏览器的数据总量为 126,340 字节。

你可能想知道为什么 CSS 和 JavaScript 文件的请求变少了。原因是 MVC 框架在部署模式下会连接并压缩样式表和 JavaScript 文件，这样捆绑包中的所有内容都可以通过单个请求加载。如果你查看应用程序渲染的 HTML，就能了解其工作原理。以下是 `Styles.Render` 方法生成的 HTML：

```
...
<link href="/Content/css?v=6jdfBoUlZKSHjUZCe_rkkh4S8jotNCGFD09DYm7kBWE1"
    rel="stylesheet"/>
...
```

以下是 `Scripts.Render` 方法生成的 HTML：

```
...
<script   src="/bundles/clientfeaturesscripts?v=SOAJUpvGwNr0XsILBsLrEwEpdyIziIN9frqxIjgTyWE1">
</script>
...
```

这些长 URL 用于以单个数据块的形式请求捆绑包的内容。MVC 框架对 CSS 数据和 JavaScript 文件的压缩方式不同，这就是为什么我们必须将样式表和脚本放在不同的捆绑包中。

我们所应用的优化效果显著。浏览器的请求数量大大减少，从而减少了发送到客户端的数据量。同时，返回的数据也更少；事实上，我们发送的数据量仅占本章开头分析应用程序时记录的数据量的约 27%。

至此，我们停止对请求的优化。我们可以将 `MakeBooking.js` 文件添加到一个捆绑包中，以消除另一个请求，并让 MVC 框架压缩代码，但我们已经达到了收益递减的点，并且开始将视图专属的内容与布局中的代码混合在一起，这是我们不希望做的。如果我们有一个更复杂的应用程序，我们很可能会创建第二个包含更多自定义代码的脚本捆绑包，但我们的应用程序很简单，我们最终的优化规则是知道何时停止。对于这个应用程序，我们已经达到了那个点。



### 针对移动设备

你通常需要让 MVC 框架应用程序适配移动设备，这意味着要根据设备的功能和限制来调整呈现给用户的内容。移动设备与桌面设备之间存在诸多差异，但最令人头疼的两个问题是触摸交互和受限的屏幕尺寸。你为移动客户端渲染的每个视图都必须支持触摸交互，这需要更大的元素和足够的空间，以便用户能够精确地进行指尖选择。同样，你还需要确保呈现的内容能够在物理小屏幕上被阅读或理解。

我们不会深入探讨移动设备开发的细节，但会向你展示 MVC 框架如何帮助你在一个应用程序中同时支持传统客户端和移动客户端。

![Image](img/square.jpg) **提示** 当你创建新的 MVC 框架项目时，有一个`Mobile`模板选项可用，但它只是 Internet 模板的一个变体，增加了对 jQuery Mobile 库的支持。我们非常喜欢 jQuery Mobile，而且你可能已经猜到，Adam 在他的其他书中已经深入介绍过它。然而，我们并不喜欢 Mobile 模板，因为它添加了一些用于身份验证的默认视图和控制器，我们认为这些内容并不理想。相反，我们建议你使用 NuGet 安装 jQuery Mobile 以及你需要的任何其他 JavaScript 库。

#### 评估应用程序现状

针对移动设备的最佳方法是从开发项目的一开始就着手。我们在这里将反其道而行之，即为我们现有的示例`ClientFeatures`应用程序添加支持，这个应用程序是我们为了向你展示如何使用捆绑包而创建的。

我们首先了解应用程序在一系列移动设备上的显示效果。为此，我们喜欢使用 Opera Mobile 模拟器，它可以从[`www.opera.com/developer/tools/mobile`](http://www.opera.com/developer/tools/mobile)免费获取。在具有代表性的真实移动硬件上测试移动应用程序是无可替代的，但为了快速评估现状，Opera Mobile 模拟器是一个不错的起点。它是免费的，提供了许多移动设备上使用的 Opera Mobile 浏览器的忠实模拟器，并且允许你测试不同的硬件配置和功能。

![Image](img/square.jpg) **提示** 还有其他模拟器可用，包括 Windows Phone、Android 和 Blackberry 的模拟器。这些模拟器往往使用起来相当缓慢且痛苦，因为它们模拟的是整个移动操作系统，而不仅仅是浏览器。我们尚未找到任何能够在 Windows PC 上合理模拟 iPhone 的工具。有很多产品声称可以做到，但它们通常使用 Windows 版本的 Safari，这与 iOS 版本不同，而且看起来已经被苹果公司弃用了。

在图 24-5 中，你可以看到我们的`/Home/MakeBooking`视图在移动浏览器中的显示效果。我们为模拟器使用了 HTC Hero 配置文件，它模拟了一款典型但并非卓越的移动设备，配备 320 × 480 像素的触摸显示屏，像素密度为 180 ppi。

![Image](img/9781430242369_Fig24-05.jpg)

*图 24-5. 在移动浏览器中显示应用程序*

这是一个非常简单的应用程序，我们没有任何真正棘手的问题需要解决。我们能说的最糟糕的情况是，我们没有以一种便于在触摸屏上使用的方式来呈现内容。一个为桌面浏览器开发和测试过的真实应用程序，在移动浏览器上通常看起来非常糟糕。

#### 使用移动专用布局和视图

在接下来的章节中，我们将向你展示如何创建视图和布局的移动专用版本，以便你可以针对一系列设备定制内容。这是一个相当简单的过程，要获得基本支持，你只需创建名称中包含`.Mobile`的视图和布局版本即可。这利用了内置的显示模式支持。

例如，我们创建了一个名为`/Views/Home/MakeBooking.Mobile.cshtml`的新视图文件。请注意，在文件扩展名之前添加了`.Mobile`。你可以在清单 24-13 中看到新视图的内容。

*清单 24-13. `/Views/Home/MakeBooking.Mobile.cshtml` 的内容*

```
@model ClientFeatures.Models.Appointment

@{
    ViewBag.Title = "Make A Booking";
    AjaxOptions ajaxOpts = new AjaxOptions {
        OnSuccess = "processResponse"
    };
}
<h4>这是移动视图</h4>
@section scripts {
    <script src="~/Scripts/Home/MakeBooking.js" type="text/javascript"></script>
}

<div id="formDiv" class="visible">
    @using (Ajax.BeginForm(ajaxOpts)) {
        @Html.ValidationSummary(true)    
        <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
        <p>姓名：</p><p>@Html.EditorFor(m => m.ClientName)</p>
        <p>@Html.ValidationMessageFor(m => m.Date)</p>
        <p>日期：</p><p>@Html.EditorFor(m => m.Date)</p>
        <p>@Html.ValidationMessageFor(m => m.TermsAccepted)</p>
        <p>@Html.EditorFor(m => m.TermsAccepted) 条款与条件</p>    
        <input type="submit" value="进行预订" />
    }
</div>
<div id="successDiv" class="hidden">
    <h4>您的预约已确认</h4>
    <p>您的姓名是：<b id="successClientName"></b></p>
    <p>您的预约日期是：<b id="successDate"></b></p>
    <button id="backButton">返回</button>
</div>
```

我们对视图做了一些小调整，使`input`元素的标签单独显示，并且为了明确显示哪个视图正在被渲染，我们更改了`h4`标题元素的内容。

MVC 框架会自动应用我们的移动视图。如果你启动应用程序并在桌面浏览器中导航到`/Home/MakeBooking` URL，你将看到由`/Views/Home/MakeBooking.cshtml`视图渲染的 HTML。但是，如果你使用移动浏览器模拟器访问相同的 URL，你将看到由`/Views/Home/MakeBooking.Mobile.cshtml`视图渲染的 HTML，如图 24-6 所示。

![Image](img/9781430242369_Fig24-06.jpg)

*图 24-6. 在桌面浏览器和移动浏览器中查看相同的 URL*

移动浏览器的检测方式有点奇怪，它依赖于 .NET Framework 附带的一组文本文件。在我们的系统上，我们在`C:\Windows\Microsoft.NET\Framework\v4.0.30319\Config\Browsers`中找到了这些文本文件，但具体位置在你的系统上可能有所不同。在这个目录中，有一系列文件，每个文件标识一个移动浏览器——包括 Opera Mobile。当 MVC 框架收到来自移动模拟器的请求时，它使用所有浏览器都会发送的用户代理字符串，并确定该请求来自移动设备，从而导致使用了`MakeBooking.Mobile.cshtml`视图。



#### 创建自定义显示模式

默认情况下，MVC 框架仅检测移动设备，并将其他所有设备视为单一类别。如果你希望针对不同类型的设备做出非常具体的响应，则可以创建自己的显示模式。

为了演示这一点，我们将使用亚马逊 Kindle Fire 配置文件，该配置文件随 Opera Mobile 模拟器一起提供。当 Opera Mobile 安装在平板设备上时，其发送的用户代理字符串与 .NET 框架对 Opera Mobile 的预期不匹配，因此设备会呈现标准的 `MakeBooking.cshtml` 视图。

在清单 24-14 中，你可以看到我们如何修改了 `Global.asax` 文件，为 Opera Tablet 浏览器创建了一个新的显示模式。

*清单 24-14. 在 Global.asax 文件中创建新的显示模式*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Optimization;
using System.Web.Routing;
using System.Web.WebPages;

namespace ClientFeatures {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {

            DisplayModeProvider.Instance.Modes.Insert(0,
                new DefaultDisplayMode("OperaTablet") {
                    ContextCondition = (context => context.Request.UserAgent.IndexOf
                        ("Opera Tablet", StringComparison.OrdinalIgnoreCase) >= 0)
                });

            AreaRegistration.RegisterAllAreas();

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```

静态属性 `DisplayModeProvider.Instance.Modes` 返回一个集合，我们可以用它来定义自定义显示模式。这些模式通过实例化 `DefaultDisplayMode` 对象，并将 `ContextCondition` 属性设置为一个接收 `HttpContextBase` 对象并返回 `boolean` 值的 lambda 表达式来创建。`DefaultDisplayMode` 类的构造函数参数是显示模式的名称，该名称将用于查找为特定类型设备定制的视图和布局。我们指定了 `OperaTablet`，这意味着 MVC 框架将查找诸如 `/Views/Home/MakeBooking.OperaTable.cshtml` 之类的视图。

![Image](img/square.jpg) **提示** 请注意，我们使用了 `Insert` 方法将 `DefaultDisplayMode` 对象放置在 `DisplayModeProvider.Instance.Modes` 属性返回的集合的索引零位置。MVC 框架会依次检查每个显示模式，并在找到其 `ContextCondition` 表达式返回 `true` 的模式时停止查找。有一个默认的回退显示模式，它会匹配任何请求并使用默认视图（即没有 `OperaTable` 或 `Mobile` 后缀的视图）。我们需要确保我们的显示模式在回退模式之前被查询。

我们使用 `HttpContextBase` 对象来判断接收到的请求是否匹配我们正在寻找的显示模式。我们读取了 `Request.UserAgent` 属性，并检查它是否包含短语 `Opera Tablet`，如果包含则返回 `true`。

为了利用这个显示模式，我们创建了一个名为 `/Views/Home/MakeBooking.OperaTablet.cshtml` 的新视图文件，你可以在清单 24-15 中看到它。

*清单 24-15. MakeBooking.OperaTablet.cshtml 文件的内容*

```
@model ClientFeatures.Models.Appointment

@{
    ViewBag.Title = "Make A Booking";
    AjaxOptions ajaxOpts = new AjaxOptions {
        OnSuccess = "processResponse"
    };
}
<h4>这是 OPERA TABLET 视图</h4>
@section scripts {
    <script src="~/Scripts/Home/MakeBooking.js" type="text/javascript"></script>
}

<div id="formDiv" class="visible">
    @using (Ajax.BeginForm(ajaxOpts)) {
        @Html.ValidationSummary(true)    
        <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
        <p>姓名：</p><p>@Html.EditorFor(m => m.ClientName)</p>
        <p>@Html.ValidationMessageFor(m => m.Date)</p>
        <p>日期：</p><p>@Html.EditorFor(m => m.Date)</p>
        <p>@Html.ValidationMessageFor(m => m.TermsAccepted)</p>
        <p>@Html.EditorFor(m => m.TermsAccepted) 条款与条件</p>    
        <input type="submit" value="进行预订" />
    }
</div>
<div id="successDiv" class="hidden">
    <h4>您的预约已确认</h4>
    <p>您的姓名是：<b id="successClientName"></b></p>
    <p>您的预约日期是：<b id="successDate"></b></p>
    <button id="backButton">返回</button>
</div>
```

我们唯一所做的更改是 `h4` 元素中的文本，这让我们能够看到正在使用哪个视图。如果我们使用 Kindle File 配置文件启动 Opera Mobile 模拟器窗口，并导航到 `/Home/MakeBooking` URL，就可以看到我们的新视图正在被使用，如图 24-7 所示。

![Image](img/9781430242369_Fig24-07.jpg)

*图 24-7. 创建自定义显示模式的结果*

显然，在一个真实项目中，我们可能希望做更多工作来利用平板的屏幕尺寸和触摸功能；但对于本章来说，这足以演示如何使用自定义显示模式来精细控制哪些视图用于满足来自客户端的请求。

![Image](img/square.jpg) **警告** 创建自定义显示模式时要小心。很容易捕获来自错误客户端的请求，或者遗漏在特定客户端类型上运行的浏览器不同版本之间的一些细微差异。我们建议使用一系列设备进行彻底测试。

### 总结

在本章中，我们向你展示了捆绑包和显示模式功能，这些功能在开发 Web 应用程序的客户端部分时非常有用。在下一章中，我们将向你展示 Web API，它使得创建客户端可以使用的 Web 服务变得容易。

# 第 25 章

![Image](img/3squ.jpg)

# Web API

在本章中，我们将介绍 Web API 功能，这是 ASP.NET 平台的新增功能，允许你快速轻松地创建为 HTTP 客户端提供 API 的 Web 服务，即所谓的 *Web API*。

Web API 功能基于与常规 MVC 框架应用程序相同的基础，但它不是 MVC 框架的一部分。相反，微软提取了与 `System.Web.Mvc` 命名空间相关的一些关键类和特性，并将它们复制到了 `System.Web.Http` 命名空间中。其理念是 Web API 是核心 ASP.NET 平台的一部分，可以在其他类型的 Web 应用程序中使用，或作为独立的 Web 服务引擎使用。

好消息是，我们已经理解了 Web API 的基础，因为我们在前面的章节中已经描述过它们。在本章中，我们将向你展示如何将 Web API 添加到常规的 MVC 框架应用程序项目中。这个过程非常简单，以至于我们最终大部分时间都在列出我们编写的用于使用所创建 API 的 JavaScript 代码。

这并不是要贬低 Web API 简化 Web 服务创建的方式（与过去十多年间出现的其他微软 Web 服务技术相比，这是一个巨大的进步）。我们喜欢 Web API，并且认为你应该在你的项目中使用它，但这主要是因为它的简单性以及它建立在 MVC 框架所使用的相同设计之上。



### 理解 Web API

Web API 功能基于向 MVC 框架应用程序添加一种特殊类型的控制器。这种控制器被称为 *API 控制器*，具有两个显著特征：

1.  操作方法返回模型对象，而不是 `ActionResult` 对象。
2.  操作方法的选取基于请求中使用的 HTTP 方法。

从 API 控制器操作方法返回的模型对象会被编码为 JSON 并发送给客户端。API 控制器旨在提供 Web 数据服务，因此它们不支持视图、布局或我们一直用于生成供浏览器显示的 HTML 的任何其他功能。

API 控制器可以支持任何支持 Web 的客户端，但最常见的用途是处理来自 Web 应用程序的 Ajax 请求，这也是我们将在本章中演示的内容。

正如我们在第 21 章中演示的那样，你可以在常规控制器中创建返回 JSON 数据以支持 Ajax 的操作方法，但 API 控制器提供了一种替代方法，它将应用程序中与数据相关的操作与视图相关的操作分离开来，并使创建通用 Web API 变得快速而简单。

![图片](img/square.jpg) **提示** 与 MVC 框架的几乎所有功能一样，你不必非得使用 API 控制器。我们在项目中混合使用了第 21 章中的技术和 API 控制器。当我们创建大量返回 JSON 的操作，或者正在处理一个没有 HTML 组件、仅提供数据服务的项目时，我们往往会发现 API 控制器非常有用。

解释 API 控制器工作原理的最简单方法是创建一个使用它的 MVC 框架应用程序，这也是我们将在本章中要做的事情。然而，Web API 功能非常简单，并且它依赖于我们在前面章节中详细探讨过的许多相同的 MVC 功能，因此我们将花更多时间来设置应用程序的其余部分，然后在最后直接引入 API 控制器。

从某种意义上说，这是一件好事。这意味着你已经了解了 API 控制器所依赖的所有基础功能。但这确实构成了一个奇怪的示例，因为在我们接触到 API 控制器之前，需要创建大量标准的 MVC 管道代码。这也意味着我们需要编写一些发出 Ajax 请求的 JavaScript 代码。我们将使用 jQuery 来完成此任务，虽然不会详细解释 jQuery，但我们会解释每段代码的作用以及它如何与我们即将创建的 Web 服务进行交互。

### 创建 Web API 应用程序

正如我们所解释的，Web API 应用程序只是一个常规的 MVC 框架应用程序，并添加了一种特殊类型的控制器。对于我们的示例应用程序，我们使用 `Basic` 模板选项创建了一个名为 `WebServices` 的新 MVC 框架项目。在接下来的章节中，我们将添加 MVC 框架应用程序的所有常规组件——模型对象、存储库、控制器和视图——然后再添加 API 控制器。

![图片](img/square.jpg) **提示** 有一个可用的 `WebAPI` 模板选项，但它只是创建一个普通的 MVC 框架项目并添加几个示例控制器。到现在为止，你可能已经了解到，我们倾向于使用 `Empty` 和 `Basic` 模板选项，并认为其他选项只是添加了一些你最好不使用的通用代码。

#### 创建模型和存储库

对于这个示例应用程序，我们创建了一个特别简单的模型类，名为 `Reservation`，我们在 `Models` 文件夹中一个名为 `Reservation.cs` 的类文件中定义了它。你可以在清单 25-1 中看到模型类的定义。

*清单 25-1. Reservation 模型类*

```
using System.ComponentModel.DataAnnotations;

namespace WebServices.Models {
    public class Reservation {
        public int ReservationId { get; set; }
        public string ClientName { get; set; }
        public string Location { get; set; }    
    }
}
```

`ReservationId` 属性唯一标识每个模型对象。`ClientName` 和 `Location` 属性包含模型数据值。在本章中，我们并不真正关心这些属性的含义，因为我们专注于将要创建的 Web API，所以我们选择了一些简单且通用的属性。

在最后几章中，我们创建了模型数据在控制器内部生成的示例应用程序。我们这样做是因为我们专注于 MVC 框架中与存储模型数据无关的不同方面。在本章中，我们将创建一个存储库接口和一个简单的实现。我们花时间这样做是因为 API 控制器最引人注目的方面之一就是它的简单性——我们不想削弱这种效果。

我们在 `Models` 文件夹中的 `IReservationRepository.cs` 文件中创建了一个名为 `IReservationRepository` 的新接口，如清单 25-2 所示。

*清单 25-2. IReservationRepository 接口*

```
using System.Collections.Generic;

namespace WebServices.Models {

    public interface IReservationRepository {

        IEnumerable<Reservation> GetAll();

        Reservation Get(int id);

        Reservation Add(Reservation item);

        void Remove(int id);

        bool Update(Reservation item);
    }
}
```

这是一个非常标准的存储库接口，它定义了允许检索（按 `ReservationId` 单独检索或作为集合检索）、添加、更新和删除模型对象的方法。

我们还创建了 `ReservationRepository` 类，它在 `Models` 文件夹中的 `ReservationRepository.cs` 文件中定义。这个类实现了 `IReservationRepository` 接口，并定义了一些示例性的内存模型对象。这不是你在实际应用程序中会采用的方法，但它适用于我们本章的目的。你可以在清单 25-3 中看到存储库类。

*清单 25-3. ReservationRepository 类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace WebServices.Models {
    public class ReservationRepository : IReservationRepository {
        private List<Reservation> data = new List<Reservation> {
            new Reservation {ReservationId = 1,  ClientName = "Adam",
                Location = "London"},
            new Reservation {ReservationId = 2,  ClientName = "Steve",
                Location = "New York"},
            new Reservation {ReservationId = 3,  ClientName = "Jacqui",
                Location = "Paris"},
        };

        private static ReservationRepository repo = new ReservationRepository();
        public static IReservationRepository getRepository() {
            return repo;
        }

        public IEnumerable<Reservation> GetAll() {
            return data;
        }

        public Reservation Get(int id) {
            var matches = data.Where(r => r.ReservationId == id);
            return matches.Count() > 0 ? matches.First() : null;
        }

        public Reservation Add(Reservation item) {
            item.ReservationId = data.Count + 1;
            data.Add(item);
            return item;
        }
```



`public void Remove(int id) {
    Reservation item = Get(id);
    if (item != null) {
        data.Remove(item);
    }
}`

`public bool Update(Reservation item) {
    Reservation storedItem = Get(item.ReservationId);
    if (storedItem != null) {
        storedItem.ClientName = item.ClientName;
        storedItem.Location = item.Location;
        return true;
    } else {
        return false;
    }
}`

此存储库中的更改不会持久化，因此每次应用程序重启时，模型数据都会重置为三个示例对象。

### 创建 Home 控制器

你可以在一个项目中自由混合使用常规控制器和 API 控制器。事实上，如果你需要支持 HTML 客户端，通常必须这样做，因为 API 控制器只会返回对象数据，而不会渲染视图。为了让我们能够开始使用应用程序，我们创建了一个 `Home` 控制器，其 `Index` 操作方法将渲染默认视图。我们没有向视图传递任何模型对象，因为我们希望采用完全 Web 服务的方式来从 API 控制器获取所需数据。你可以在清单 25-4 中看到 `Home` 控制器。

*清单 25-4\. WebServices 项目中的 Home 控制器*

```
using System.Web.Mvc;

namespace WebServices.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            return View();
        }
    }
}
```

### 创建视图和 CSS

我们在 `/Content/Site.css` 文件中添加了一些 CSS 样式，以支持在调用 `Index` 操作时将呈现的 HTML 元素。你可以在清单 25-5 中看到这些新增内容。

*清单 25-5\. 为示例应用程序添加到 Site.css 文件的内容*

```
table { margin: 10px 0;}
th { text-align: left;}

.nameCol {width: 100px;}
.locationCol {width: 100px;}
.selectCol {width: 30px;}
.display { float: left; border: thin solid black; margin: 10px; padding: 10px;}
.display label {display: inline-block;width: 100px;}
```

当调用 `Home` 控制器上的 `Index` 操作时，我们渲染的视图是 `/Views/Home/Index.cshtml` 文件，你可以在清单 25-6 中看到它。我们没有在视图中为 `Layout` 属性设置值，这意味着将使用默认布局。这意味着当视图被渲染时，我们的 CSS 样式和 jQuery 库（稍后将依赖它）将由浏览器自动加载。我们在脚本部分为不引人注目的 Ajax 库添加了一个 `script` 元素，稍后将使用它。

*清单 25-6\. Index.cshtml*

```
@{ ViewBag.Title = "Index";}
@section scripts {
    <script src="~/Scripts/jquery.unobtrusive-ajax.js"></script>
}
<div id="summaryDisplay" class="display">
    <h4>预订</h4>
    <table>
        <thead>
            <tr>
                <th class="selectCol"></th>
                <th class="nameCol">姓名</th>
                <th class="locationCol">地点</th>
            </tr>
        </thead>
        <tbody id="tableBody">
            <tr><td colspan="3">数据加载中</td></tr>
        </tbody>
    </table>
    <div id="buttonContainer">
        <button id="refresh">刷新</button>
        <button id="add">添加</button>
        <button id="edit">编辑</button>
        <button id="delete">删除</button>
    </div>
</div>

<div id="addDisplay" class="display">
    <h4>添加新预订</h4>
    @{
        AjaxOptions addAjaxOpts = new AjaxOptions {
            // 选项将在此处设置
        };
    }
    @using (Ajax.BeginForm(addAjaxOpts)) {
        @Html.Hidden("ReservationId", 0)
        <p><label>姓名:</label>@Html.Editor("ClientName")</p>
        <p><label>地点:</label>@Html.Editor("Location")</p>
        <button type="submit">提交</button>
    }
</div>

<div id="editDisplay" class="display">
    <h4>编辑预订</h4>
    <form id="editForm">
        <input id="editReservationId" type="hidden" name="ReservationId"/>
        <p><label>姓名:</label><input id="editClientName" name="ClientName" /></p>
        <p><label>地点:</label><input id="editLocation" name="Location" /></p>
    </form>
    <button id="submitEdit" type="submit">保存</button>
</div>
```

此视图生成的 HTML 包含三个部分。每个部分都在一个 `display` 类的 `div` 元素中定义，并且至少目前，这三个部分都显示给用户（我们将在本章后面编写 JavaScript 代码时更改这些元素的可见性）。

如果你启动应用程序，可以看到 HTML 在浏览器中的显示效果。所有按钮都无法工作，也不会显示任何数据，但你可以了解其结构和布局，如图 25-1 所示。

![图片](img/9781430242369_Fig25-01.jpg)

*图 25-1\. Index.cshtml 视图渲染的 HTML 初始外观*

当我们完成此应用程序时，只有 `预订` 部分会显示给用户。我们将从服务器加载模型数据，并用它来填充 `table` 元素。

`添加新预订` 部分包含一个不引人注目的、支持 Ajax 的 `form`，它会将数据回发到服务器，以在存储库中创建新的 `Reservation` 对象。我们用来配置 Ajax 请求的 `AjaxOptions` 对象目前没有定义任何选项，但一旦我们完成应用程序的其余部分，我们会回来处理它。

`编辑预订` 部分将允许用户更改存储库中现有的 `Reservation` 对象。我们在此部分应用程序中没有使用不引人注目的 Ajax `form`，因为为了多样化，我们打算直接使用 jQuery Ajax 支持（这也是不引人注目的 Ajax 库所使用的）。



### 创建 API 控制器

在我们的示例应用程序中，现在已经到了定义 Web API 的阶段，我们将使用 JavaScript 代码通过该 API 与仓库内容进行交互。在本节中，我们将向项目添加一个新的 API 控制器，并解释其工作原理。

要创建控制器，请在解决方案资源管理器中右键单击 `Controllers` 文件夹，然后从弹出菜单中选择 `添加` ![Image](img/U002.jpg) `控制器`。将 `控制器名称` 字段更改为 `ReservationController`，并从 `模板` 下拉菜单中选择 `空 API 控制器`，如图 25-2 所示。

![Image](img/9781430242369_Fig25-02.jpg)

*图 25-2. 向示例项目添加新的 API 控制器*

`空 API 控制器` 选项会创建一个没有任何操作方法的 API 控制器。下拉列表中还有其他几个选项，可以创建带有模板操作方法的 API 控制器，你可以填充这些方法，但我们更倾向于从一个空类开始，然后定义我们需要的功能。你可以在 清单 25-7 中看到 Visual Studio 创建的初始控制器类。

*清单 25-7. 选择空 API 控制器选项时 Visual Studio 创建的控制器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Web.Http;

namespace WebServices.Controllers {
    public class ReservationController : ApiController {

    }
}
```

我们高亮显示了 `Reservation` 的基类，因为它标志着与常规控制器的区别。`System.Web.Http.ApiController` 实现了我们在 第 15 章 中描述的 `IController` 接口，但在处理请求方面采用了与常规 `System.Web.Mvc.Controller` 类完全不同的方法，后者是本书中所有其他示例的基类（除了我们创建自定义 `IController` 实现的情况）。在 清单 25-8 中，你可以看到我们如何向 `Reservation` 控制器添加了一个仓库，并定义了访问 `Reservation` 对象所需的 Web API 操作方法。

*清单 25-8. 完成 Reservation API 控制器*

```
using System.Collections.Generic;
using System.Web.Http;
using WebServices.Models;

namespace WebServices.Controllers {
    public class ReservationController : ApiController {
        IReservationRepository repo = ReservationRepository.getRepository();

        public IEnumerable<Reservation> GetAllReservations() {
            return repo.GetAll();
        }

        public Reservation GetReservation(int id) {
            return repo.Get(id);
        }

        public Reservation PostReservation(Reservation item) {
            return repo.Add(item);
        }

        public bool PutReservation(Reservation item) {
            return repo.Update(item);
        }

        public void DeleteReservation(int id) {
            repo.Remove(id);
        }
    }
}
```

这就是创建 Web API 所需的全部内容。我们创建了一个演示仓库类的实例，以及一组五个操作方法，用于访问仓库中包含的 `Reservation` 模型对象。

![Image](img/square.jpg) **提示** 请注意，我们通过调用静态方法 `ReservationRepository.getRepository` 来获取 `IReservationRepository`。每次 API 请求都会创建新的控制器实例，如果我们在控制器本身中创建新的 `ReservationRepository` 对象，那么我们的更改将不会反映在发送给客户端的数据中。这是内存仓库的一个特点，当你使用具有持久数据存储的真实仓库时，不会出现这种情况。

### 测试 API 控制器

我们稍后将解释 API 控制器的工作原理，但首先我们要执行一个简单的测试。启动应用程序。浏览器加载项目的根 URL 后，导航到 `/api/reservation` URL。你看到的结果将取决于你使用的浏览器。如果你使用的是 Internet Explorer 10，系统会提示你保存或打开一个包含以下 JSON 数据的文件：

```
[{"ReservationId":1,"ClientName":"Adam","Location":"London"},
 {"ReservationId":2,"ClientName":"Steve","Location":"New York"},
 {"ReservationId":3,"ClientName":"Jacqui","Location":"Paris"}]
```

如果你使用其他浏览器（如 Google Chrome 或 Mozilla Firefox）导航到相同的 URL，浏览器将显示以下 XML 数据：

```
<ArrayOfReservation>
    <Reservation>
        <ClientName>Adam</ClientName>
        <Location>London</Location>
        <ReservationId>1</ReservationId>
    </Reservation>
    <Reservation>
        <ClientName>Steve</ClientName>
        <Location>New York</Location>
        <ReservationId>2</ReservationId>
    </Reservation>
    <Reservation>
        <ClientName>Jacqui</ClientName>
        <Location>Paris</Location>
        <ReservationId>3</ReservationId>
    </Reservation>
</ArrayOfReservation>
```

这里有几件有趣的事情需要注意。首先，我们对 `/api/reservation` URL 的请求生成了所有模型对象及其属性的列表，由此我们可以推断出 `Reservation` 控制器中的 `GetAllReservations` 操作方法被调用了。

第二点需要注意的是，不同的浏览器接收到了不同的数据格式。如果你自己尝试，可能会得到不同的结果，因为浏览器的后续版本可能会改变它们发出请求的方式，但你可以看到其中一个请求产生了 JSON，另一个产生了 XML。（你也可以理解为什么在 Web 服务中 JSON 在很大程度上取代了 XML。XML 更加冗长且难以处理，尤其是在使用 JavaScript 时）。

之所以使用不同的数据格式，是因为 Web API 使用请求中包含的 HTTP `Accept` 头来确定客户端更倾向于使用哪种数据类型。Internet Explorer 获得了 JSON，因为它发送的 `Accept` 头是这样的：

```
...
Accept: text/html, application/xhtml+xml, */*
...
```

浏览器指定它最希望获得 `text/html` 内容，然后是 `application/xhtml+xml`。`Accept` 头的最后一部分是 `*/*`，这意味着如果前两种类型不可用，浏览器将接受任何数据类型。

Web API 支持 JSON 和 XML，但它优先考虑 JSON，这就是它用来响应 IE 的 `Accept` 头中 `*/*` 部分的内容。以下是 Google Chrome 发送的 `Accept` 头：

```
...
Accept:text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
...
```

我们高亮显示了重要部分：Chrome 表示它更倾向于接收 `application/xml` 数据，而不是 `*/*` 通配符。Web API 尊重了这一偏好，并提供了 XML 数据。

我们提到这一点，是因为 Web API 的一个常见问题是获得不期望的数据格式。发生这种情况是因为 `Accept` 头对某种格式给出了意外的偏好——或者请求中完全缺少该头。



### 理解 API 控制器的工作原理

通过访问 `/api/reservation/3` 这个 URL，你将更深入地理解 API 控制器的工作原理。你会看到以下 JSON（如果你使用其他浏览器，可能会看到等效的 XML）：

`{"ReservationId":3,"ClientName":"Jacqui","Location":"Paris"}`

这一次，我们的请求返回了 `Reservation` 对象的详细信息，该对象的 `ReservationId` 值与我们请求的 URL 的最后一段相对应。URL 的格式以及 URL 段的使用应该会让你想起第 13 章，我们在那里解释了 MVC 框架路由的工作原理。

API 控制器拥有自己的路由配置，这与应用程序的其他部分完全分离。你可以通过查看 `/App_Start/WebApiConfig.cs` 文件来了解 Visual Studio 为新项目创建的默认配置，我们在清单 25-9 中展示了该文件。

*清单 25-9. 默认 WebApiConfig.cs 文件的内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Http;

namespace WebServices {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

`WebApiConfig.cs` 文件包含了用于 API 控制器的路由，但它使用的类与我们在 `RouteConfig.cs` 文件中定义的常规 MVC 路由不同。Web API 功能是作为独立的 ASP.NET 功能实现的，并且可以在 MVC 框架之外使用，这意味着微软在 `System.Web.Http` 命名空间中复制了一些关键的 MVC 框架功能，以保持 MVC 和 Web API 功能的分离。（在编写 MVC 框架应用程序时，这看起来有些重复，但这样做是有道理的，因为微软也试图将 Web API 面向非 MVC 开发者。）

当应用程序启动时，`Config.asax` 中的 `Application_Start` 方法会调用静态的 `Register` 方法，该方法用于注册 Web API 路由。`Register` 方法接收一个 `HtttpConfiguration` 对象，该对象通过其 `Routes` 属性提供对路由的访问。路由是通过 `MapHttpRoute` 方法创建的。

### 理解 API 控制器操作的选择

默认的 Web API 路由（你可以在清单 25-9 中看到）包含一个静态的 `api` 段，以及 `controller` 和 `id` 段变量，其中 `id` 是可选的。与常规 MVC 路由的关键区别在于，这里没有 `action` 段变量——这正是我们开始看到 API 控制器行为成形的地方。

当应用程序接收到一个匹配 Web API 路由的请求时，操作是根据发起请求所使用的 HTTP 方法来确定的。当我们通过浏览器请求 `/api/reservation` 来测试 API 控制器时，浏览器指定了 `GET` 方法。

`ApiController` 类（API 控制器的基类）知道它需要从路由中定位哪个控制器，并使用 HTTP 方法来查找合适的操作方法。

命名 API 控制器操作方法时的惯例是，在方法名前加上它所支持的 HTTP 方法前缀，并包含一些它所操作的模型类型的引用。但这仅仅是一个惯例，因为 Web API 会匹配任何名称中包含发起请求所使用的 HTTP 方法的操作方法。

在我们的示例中，这意味着一个 `GET` 请求会在 `GetAllReservations` 和 `GetReservation` 方法之间进行选择，但像 `DoGetReservation` 或仅仅是 `ThisIsTheGetAction` 这样的方法名也会被匹配。

为了在这两个操作方法之间做出决定，控制器会查看候选方法所接受的参数，并使用路由变量来做出最佳匹配。当请求 `/api/reservation` API 时，除了 `controller` 之外没有其他路由变量，因此选择了 `GetAllReservations` 方法，因为它没有参数。当我们请求 `/api/reservation/3` URL 时，我们为可选的 `id` 段变量提供了一个值，这使得 `GetReservation` 成为更匹配的方法，因为它接受一个 `id` 参数。

我们使用其他 HTTP 方法（`POST`、`DELETE` 和 `PUT`）来定位 `Reservation` API 控制器中的其他操作。这是 Web API 的*表述性状态转移*（REST）风格的基础，通常被称为 *RESTful* 服务，在这种服务中，操作由 URL 和用于请求它的 HTTP 方法的组合来指定。

![图片](img/square.jpg) **注意** REST 是一种 API 风格，而非明确定义的规范，关于什么才算是真正的 RESTful Web 服务存在争议。一个争议点是，纯粹主义者认为返回 JSON 的 Web 服务不是 RESTful 的。就像任何关于架构模式的争议一样，争议的原因既随意又乏味。我们尽量以务实的态度看待模式的应用，就我们而言，JSON 服务就是 RESTful 的。



#### 将 HTTP 方法映射到操作方法

我们之前解释过，`ApiController` 基类会利用 HTTP 方法来确定要调用哪些操作方法。这是一种不错的方法，但它确实会导致一些不自然的命名，与你可能在其他地方使用的约定不一致。例如，`PutReservation` 方法如果命名为 `UpdateReservation` 可能会更自然。`UpdateReservation` 不仅能让方法的目的更明确，还可能让控制器中的操作与存储库中的方法之间建立更直接的映射关系。

![Image](img/square.jpg) **提示** 你可能会想直接从 `ApiController` 派生你的存储库类，并将存储库方法直接作为 Web API 暴露出来。我们不建议这样做，并强烈建议你创建一个单独的控制器，即使它像我们在示例中创建的那样简单。在某个时候，你希望通过 API 提供的方法与存储库的功能会分道扬镳，拥有一个独立的 API 控制器类将使管理变得更加容易。

`System.Web.Http` 命名空间包含一组特性，你可以用它们来指定某个操作方法应服务于哪些 HTTP 方法。你可以在清单 25-10 中看到我们如何应用了其中的两个特性，从而创建了一组更自然的方法名。

*清单 25-10\. 应用特性来指定操作方法支持的 HTTP 方法*

```
using System.Collections.Generic;
using System.Web.Http;
using WebServices.Models;

namespace WebServices.Controllers {
    public class ReservationController : ApiController {
        IReservationRepository repo = ReservationRepository.getRepository();

        public IEnumerable<Reservation> GetAllReservations() {
            return repo.GetAll();
        }

        public Reservation GetReservation(int id) {
            return repo.Get(id);
        }

        [HttpPost]
        public Reservation CreateReservation(Reservation item) {
            return repo.Add(item);
        }

        [HttpPut]
        public bool UpdateReservation(Reservation item) {
            return repo.Update(item);
        }

        public void DeleteReservation(int id) {
            repo.Remove(id);
        }
    }
}
```

你可以看到我们在第 17 章中展示的 MVC Framework 特性与 Web API 之间的重复。我们在清单 25-10 中使用的 `HttpPost` 和 `HttpPut` 特性，与我们在第 17 章中使用的同名特性目的完全相同，但它们定义在 `System.Web.Http` 命名空间中，而不是 `System.Web.Mvc`。除了命名空间不同，这些特性的工作方式相同，我们最终得到了更有用的方法名，这些方法名仍然可以用于 `POST` 和 `PUT` HTTP 方法。（当然，所有 HTTP 方法都有对应的特性，包括 `GET`、`DELETE` 等）。

### 编写使用 Web API 的 JavaScript 代码

我们已经创建了 API 控制器，并解释了像 `/api/reservation/3` 这样的 URL 是如何根据 HTTP 方法映射到操作方法的。现在，我们来编写 JavaScript 代码，以便使用我们创建的 Web API。我们将使用 jQuery 来操作 `/Views/Home/Index.cshtml` 视图渲染的 HTML 元素，并处理我们将发往 `Reservation` 控制器中目标操作的 Ajax 请求。

jQuery 是一个出色且功能丰富的 JavaScript 库，我们在自己的项目中广泛使用它，并且也推荐你这样做。但由于本书篇幅有限，无法提供 jQuery 教程，因此我们将通过解释每个代码块的功能来构建我们的 JavaScript 功能，但不会深入介绍 jQuery 函数的工作原理。有关 jQuery 的更多信息，请参阅 `jquery.com` 网站或 Adam 的《Pro jQuery》一书。

#### 创建基本功能

我们首先创建了一个 `/Scripts/Home` 文件夹，并向其中添加了一个名为 `Index.js` 的新 JavaScript 文件（正如我们在第 24 章中提到的，这是我们遵循的约定，用于保持每个视图的脚本文件井井有条）。在开始其他操作之前，我们在 `/Views/Home/Index.cshtml` 视图文件的 `scripts` 节定义中添加了一个 `script` 元素，用于加载我们的 JavaScript 代码，如清单 25-11 所示。

*清单 25-11\. 在 Index.cshtml 视图中为 Index.js 文件添加 Script 元素*

```
...
@{ ViewBag.Title = "Index";}
@section scripts {
    <script src="~/Scripts/jquery.unobtrusive-ajax.js"></script>
    <script src="~/Scripts/Home/Index.js"></script>
}
...
```

接下来，我们将所需的基本功能添加到 `Index.js` 文件中，如清单 25-12 所示。

*清单 25-12\. 向 Index.js 文件添加基本功能*

```
function selectView(view) {
    $('.display').not('#' + view + "Display").hide();
    $('#' + view + "Display").show();
}

function getData() {
    $.ajax({
        type: "GET",
        url: "/api/reservation",
        success: function (data) {
            $('#tableBody').empty();
            for (var i = 0; i < data.length; i++) {
                $('#tableBody').append('<tr><td><input id="id" name="id" type="radio"'
                    + 'value="' + data[i].ReservationId + '" /></td>'
                    + '<td>' + data[i].ClientName + '</td>'
                    + '<td>' + data[i].Location + '</td></tr>');
            }
            $('input:radio')[0].checked = "checked";
            selectView("summary");
        }
    });
}

$(document).ready(function () {
    selectView("summary");
    getData();
    $("button").click(function (e) {
        var selectedRadio = $('input:radio:checked')
        switch (e.target.id) {
            case "refresh":
                getData();
                break;
            case "delete":
                break;
            case "add":
                selectView("add");
                break;
            case "edit":
                selectView("edit");
                break;
            case "submitEdit":
                break;

        }
    });
});
```

我们定义了三个函数。第一个函数 `selectView` 会更改 `display` 类中 `div` 元素的可见性，以便只显示一组元素。第二个函数 `getData` 使用 jQuery 的 Ajax 支持向 `/api/reservation` URL 发起一个 `GET` 请求。返回的 JSON 对象数组用于向视图中的 `table` 元素添加行，替换掉图 25-1 中可见的 `The data is loading` 占位符。表格中的每一行都包含一个单选按钮，用户可以通过它选择要编辑或删除的 `Reservation`。

最后一个函数被传递给 jQuery 的 `ready` 函数，这意味着它只有在页面内容被浏览器加载并处理完成后才会执行。我们调用 `selectView` 函数来仅显示 `summaryDisplay` 元素的内容，并调用 `getData` 函数从 `/api/reservation` URL 加载数据，正如我们之前演示的那样，这将导致调用 `Reservation` 控制器中的 `GetAllReservations` 方法。

我们还设置了一个事件处理函数，当页面中的任何按钮被点击时，该函数将被执行。我们使用 `switch` 语句根据 `id` 属性的值来区分不同的 `button` 元素。我们将在 `switch` 的 `case` 语句中构建我们将向服务器发出的不同请求。



目前，我们通过调用`getData`函数来响应`Refresh`按钮，以从服务器重新加载数据；并通过调用`selectView`函数来响应`Edit`和`Add`按钮，以显示创建和编辑模型对象所需的元素。

如果启动应用程序并导航到根 URL，您可以看到基本 JavaScript 代码所创建的变化，如图 Figure 25-3 所示。

![Image](img/9781430242369_Fig25-03.jpg)

*Figure 25-3\. 基础 JavaScript 功能的效果*

#### 添加对新预订编辑的支持

我们希望针对`Reservation`控制器中的所有操作方法，因此我们将采用一种略显特殊的方法来编辑`Reservation`记录。HTML 文档中已经包含了编辑`Reservation`所需的数据，但我们将首先向服务器请求单个`Reservation`对象，以便能够定位`GetReservation`对象。在 Listing 25-13 中，您可以看到我们如何在`Index.js`文件中添加语句，以在点击`Edit`按钮时做出响应。

*Listing 25-13\. 响应编辑按钮*

```
...
$(document).ready(function () {
    selectView("summary");
    getData();
    $("button").click(function (e) {
        var selectedRadio = $('input:radio:checked')
        switch (e.target.id) {
            case "refresh":
                getData();
                break;
            case "delete":
                break;
            case "add":
                selectView("add");
                break;
            case "edit":
                $.ajax({
                    type: "GET",
                    url: "/api/reservation/" + selectedRadio.attr('value'),
                    success: function (data) {
                        $('#editReservationId').val(data.ReservationId);
                        $('#editClientName').val(data.ClientName);
                        $('#editLocation').val(data.Location);
                        selectView("edit");
                    }
                });
                break;
            case "submitEdit":
                break;
        }
    });
});
...
```

在`getData`函数中创建`table`行时，我们使用了每个`Reservation`对象的`ReservationId`属性值来设置单选按钮元素的值，如下所示：

```
...
<input name="id" id="id" type="radio" value="3"/>
...
```

当用户点击`Edit`按钮时，我们找到选中的单选按钮，并使用`value`属性构建向服务器请求的 URL。如果用户选中了上面显示的单选按钮，那么我们将请求 URL`/api/reservation/3`。我们告诉 jQuery 我们需要一个`GET`请求，该 URL 与 HTTP 方法的组合将定位到`Reservation`控制器中的`GetReservation`操作方法。

我们使用返回的 JSON 数据来设置页面`editDisplay`部分中`input`元素的值，然后调用`selectView`函数将其显示给用户，如图 Figure 25-4 所示。

![Image](img/9781430242369_Fig25-04.jpg)

*Figure 25-4\. 选择要编辑的预订*

为了允许用户保存更改，我们需要填写处理`submitEdit`按钮`id`的`case`块，如 Listing 25-14 所示。

*Listing 25-14\. 将更改保存到服务器*

```
$(document).ready(function () {
    selectView("summary");
    getData();
    $("button").click(function (e) {
        var selectedRadio = $('input:radio:checked')
        switch (e.target.id) {
            case "refresh":
                getData();
                break;
            case "delete":
                break;
            case "add":
                selectView("add");
                break;
            case "edit":
                $.ajax({
                    type: "GET",
                    url: "/api/reservation/" + selectedRadio.attr('value'),
                    success: function (data) {
                        $('#editReservationId').val(data.ReservationId);
                        $('#editClientName').val(data.ClientName);
                        $('#editLocation').val(data.Location);
                        selectView("edit");
                    }
                });
                break;
            case "submitEdit":
                $.ajax({
                    type: "PUT",
                    url: "/api/reservation/" + selectedRadio.attr('value'),
                    data: $('#editForm').serialize(),
                    success: function (result) {
                        if (result) {
                            var cells = selectedRadio.closest('tr').children();
                            cells[1].innerText = $('#editClientName').val();
                            cells[2].innerText = $('#editLocation').val();
                            selectView("summary");
                        }
                    }
                });
                break;
        }
    });
});
```

我们使用与获取`Reservation`对象相同的 URL（`/api/reservation/3`），但使用 HTTP `PUT`方法，这意味着`Reservation`控制器中的`PutReservation`操作方法将用于处理该请求。提醒一下，这是我们定义的操作方法：

```
...
public bool PutReservation(Reservation item) {
    return repo.Update(item);
}
...
```

请注意，此操作方法的参数是一个`Reservation`对象。API 控制器受益于我们在 Chapter 22 中描述的相同类型的模型绑定，这意味着我们无需负责将请求数据转换为模型对象。

#### 添加对删除预订的支持

您可以看到我们已建立的模式，以及即使使用相同的 URL，HTTP 方法如何改变请求所定位的操作方法。在 Listing 25-15 中，您可以看到我们如何添加对删除预订的支持，这是通过使用 HTTP `DELETE`方法实现的。

*Listing 25-15\. 添加对删除预订的支持*

```
...
case "delete":
    $.ajax({
        type: "DELETE",
        url: "/api/reservation/" + selectedRadio.attr('value'),
        success: function (data) {
            selectedRadio.closest('tr').remove();
        }
    });
    break;
...
```

我们删除`table`元素中包含已删除预订数据的行。无论从服务器获得的结果如何，我们都会执行此操作，这在真实项目中是不明智的。



#### 新增创建预订的支持

我们在创建新预订时采用了一种略有不同的方法。在执行 `PUT` 或 `DELETE` 请求时，直接使用 jQuery Ajax 支持会更简单，但 MVC 框架的非侵入式 Ajax 表单功能同样可以毫无问题地用于 `POST` 和 `GET` 请求。要添加对新数据对象的创建支持，我们只需配置 `Index.cshtml` 列表中与 `Ajax.BeginForm` 辅助方法配合使用的 `AjaxOptions` 对象，如清单 25-16 所示。

![图片](img/square.jpg) **提示** 如果你希望在所有请求中都使用 Ajax 表单，或者需要从仅支持 `GET` 和 `POST` 方法的浏览器中消费 RESTful 服务，可以使用 `Html.HttpMethodOverride` 辅助方法向表单添加一个隐藏元素。该元素会被 API 控制器解析，并用于定位操作方法。你只能覆盖 `POST` 请求，但这可以作为一种有用的回退技术，尤其适用于旧版浏览器。

*清单 25-16\. 配置 Ajax 选项以创建新的模型对象*

```
...
<div id="addDisplay" class="display">
    <h4>添加新预订</h4>
    @{
        AjaxOptions addAjaxOpts = new AjaxOptions {
            OnSuccess = "getData",
            Url = "/api/reservation"
        };
    }
    @using (Ajax.BeginForm(addAjaxOpts)) {
        @Html.Hidden("ReservationId", 0)
        <p><label>名称：</label>@Html.Editor("ClientName")</p>
        <p><label>位置：</label>@Html.Editor("Location")</p>
        <button type="submit">提交</button>
    }
</div>
...
```

该 `form` 默认会通过 `POST` 方法提交，我们无需动态构建 URL，因为 `PostReservation` 操作方法不依赖段变量来获取参数（它接受一个 `Reservation` 对象，该对象由模型绑定器负责创建）。当用户将表单提交到服务器时，`PostReservation` 操作方法会被调用，并在存储库中创建一个新的 `Reservation`。请求完成后，我们会调用 `getData` 方法来刷新客户端数据并切换至摘要视图。我们这样做是为了尽可能保持 JavaScript 代码的简洁，尽管服务器会返回新创建的 `Reservation` 的 JSON 表示，我们本可以用它来向 `table` 元素追加新行。你可以在图 25-5 中看到创建新 `Reservation` 的效果。

![图片](img/9781430242369_Fig25-05.jpg)

*图 25-5\. 添加新预订*

以上就是完成 Web API 及其简单应用程序所需的全部代码。正如本章前面所述，Web API 功能相当简单，主要时间花在创建和测试使用该 API 的客户端上。仅创建 API 的过程包括：创建一个派生自 `ApiController` 的新控制器，并创建名称与你希望定位的 HTTP 方法相对应的操作方法。

### 本章小结

在本章中，我们展示了如何使用 Web API 功能创建可供 HTTP 客户端消费的 RESTful Web 服务。虽然 Web API 并非 MVC 框架的核心组成部分，但其本质和结构与 MVC 高度相似，因此对 MVC 开发者来说非常熟悉。正如我们所演示的，Web API 控制器可以与常规 MVC 控制器一起添加到应用程序中。在第 26 章中，我们将通过展示如何部署 MVC 应用程序来结束本书。

## 第 26 章

![图片](img/3squ.jpg)

## 部署

在本章中，我们将展示如何准备应用程序进行部署，并执行一个示例部署。

MVC 框架应用程序有多种部署方式，部署目标也多种多样。你可以部署到本地运行和管理的、运行 Internet 信息服务 (IIS) 的 Windows Server 机器上；可以部署到为你管理服务器的远程托管服务上；或者，越来越多地，可以部署到云基础设施平台上，该平台会根据需求自动配置和扩展你的应用程序。

我们花了一些时间讨论如何在本章中创建一个有用的部署示例。我们排除了直接展示如何部署到 IIS 的方式，因为服务器配置过程既漫长又复杂，而且大多数针对本地服务器的 MVC 框架开发者都依赖 IT 运维团队来执行配置和部署任务。我们也排除了演示部署到托管公司的做法，因为每家托管公司都有自己独特的部署流程，没有哪家公司能成为托管的标准。

因此，某种程度上是默认地，我们决定演示部署到 Windows Azure（微软的云平台），该平台对 MVC 应用程序提供了良好的支持。我们并非暗示 Azure 适用于所有部署场景，但我们欣赏其工作方式，并且在本章中使用它使我们能够专注于部署过程本身，而不是陷入配置问题的泥潭。在撰写本文时，Azure 提供 90 天免费试用（部分 MSDN 订阅也包含 Azure），这意味着即使你不打算使用 Azure 托管应用程序，也应该能够跟随本章的示例进行操作。本章首先展示如何准备应用程序进行部署，然后逐步完成部署过程。

![图片](img/square.jpg) **警告** 我们建议在尝试将真实应用程序部署到生产环境之前，先使用测试应用程序和服务器练习部署。与软件开发生命周期的其他方面一样，部署过程也能从测试中获益。我们都有过项目团队因过于仓促且测试不足的部署流程而破坏运行中应用程序的惨痛经历。这并不是说 ASP.NET 的部署功能特别危险——它们并不危险——而是任何涉及正在运行且包含真实用户数据的应用程序的操作都值得仔细思考和规划。

过去，部署 Web 应用程序是一个繁琐且容易出错的过程，但微软在改进 Visual Studio 的部署工具方面投入了大量精力；因此，即使你需要部署到不同类型的基础设施上，你也会发现 Visual Studio 能够为你完成大量繁重的工作。

### 准备应用程序进行部署

我们将部署本书第一部分中创建的 `SportsStore` 应用程序。我们选择 `SportsStore` 是因为它包含一个数据库，而确保数据库正确设置并正常运行是任何部署过程中的重要组成部分。

![图片](img/square.jpg) **提示** 当我们谈论部署 `SportsStore` 应用程序时，指的是 `SportsStore.WebUI` 项目。我们不需要单独部署我们创建的其他两个项目。`SportsStore.Domain` 项目的输出已包含在 `WebUI` 项目中，而 `SportsStore.UnitTests` 项目中的单元测试在生产环境中是不需要的。



#### 检测视图错误

正如我们在第 18 章中解释的，Razor 视图是在应用程序启动时由服务器编译的，而不是在 Visual Studio 中执行项目构建时。通常，检测编译器错误的唯一方法是系统地访问每个操作，以触发每个视图的渲染。这是一种繁琐且并非总能成功的技术，尤其是当根据不同的模型状态渲染不同的视图时。

我们可以启用一个特殊的项目选项，该选项将编译我们的视图并报告任何编译器错误。这不是一个可以在 Visual Studio 内部启用的功能，因此请使用记事本打开 `SportsStore/WebUI/SportsStore.WebUI.csproj` 文件。搜索 `MvcBuildViews` 元素并将其内容更改为 `true`，如清单 26-1 所示。

*清单 26-1. 启用 MvcBuildViews 选项*

```
...
  <PropertyGroup>
    ... 其他设置已省略 ...
    <MvcBuildViews>true</MvcBuildViews>
    ... 其他设置已省略 ...
  </PropertyGroup>
...
```

保存更改并返回 Visual Studio，系统将提示您重新加载项目。现在，当您编译项目时，视图文件将被编译，并且任何错误都会被报告。为了演示其工作原理，我们在 `/Views/Product/List.cshtml` 视图文件中添加了一个错误，如清单 26-2 所示。

*清单 26-2. 在视图文件中引入错误*

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";    
}
@Model.NotARealProperty

@foreach (var p in Model.Products) {
    Html.RenderPartial("ProductSummary", p);
}

<div class="pager">
      @Html.PageLinks(Model.PagingInfo, x => Url.Action("List",
        new {page = x, category = Model.CurrentCategory}))
</div>
```

通常，我们尝试渲染一个属性的操作不会立即显现，直到我们运行应用程序并导航到渲染 `List.cshtml` 视图的 URL。但是，启用了 `MvcBuildViews` 选项后，我们在构建项目时就会看到一个错误，如图 26-1 所示。

![图片](img/9781430242369_Fig26-01.jpg)

*图 26-1. 视图中的问题导致的编译器错误*

此技术仅检测编译器错误。它不检测逻辑错误，也不能替代严格的测试方案，但它是我们在部署应用程序之前始终采取的一项有用的预防措施。由于视图中存在错误，我们无法部署该应用程序，因此我们将视图恢复到了无错误状态，如清单 26-3 所示。

*清单 26-3. 从 List.cshtml 视图中移除错误*

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";    
}

@foreach (var p in Model.Products) {
    Html.RenderPartial("ProductSummary", p);
}

<div class="pager">
      @Html.PageLinks(Model.PagingInfo, x => Url.Action("List",
        new {page = x, category = Model.CurrentCategory}))
</div>
```

![图片](img/square.jpg) **提示** 您可能会看到一条错误消息，提示“在应用程序级别之外使用注册为 `allowDefinition='MachineToApplication'` 的节是错误的”。这是部署应用程序后出现的一个 bug。我们发现的唯一可靠的清除方法是，先在 `Debug` 模式下清理项目，然后在 `Release` 模式下清理项目，最后在 `Debug` 模式下构建应用程序。

#### 禁用调试模式

部署应用程序时，您应该关注的最重要的 `Web.config` 设置之一是 `compilation`，如清单 26-4 所示。

*清单 26-4. Web.config 中的编译设置*

```
...
<system.web>
  <httpRuntime targetFramework="4.5" />
  <compilation debug="true" targetFramework="4.5" />
  <authentication mode="Forms">
    <forms loginUrl="~/Account/Login" timeout="2880">
...
```

当 `debug` 属性设置为 `true` 时，编译器和应用程序的行为旨在支持开发过程。例如，编译器会执行以下操作：

- 省略某些代码优化，以便编译器可以逐行单步执行代码。
- 在请求时编译每个视图，而不是一次性编译所有视图。
- 禁用请求超时，以便我们可以在调试器中花费较长时间。
- 限制浏览器缓存内容的方式。

此外，如果您使用捆绑包将 CSS 和 JavaScript 文件组合在一起，浏览器将被指示单独获取每个文件，并且不会收到这些文件的压缩版本。（我们在第 24 章中解释了捆绑包）。

这些在开发应用程序时都是有用的功能，但在部署时会妨碍性能。正如您可能想到的，解决方案是将 `debug` 设置的值更改为 `false`，如下所示：

```
...
<compilation debug="false" targetFramework="4.5" />
...
```

您通常不需要为了执行部署而进行此更改，因为 Visual Studio 部署工具允许您为应用程序选择配置，或者 `Web.config` 文件中的值将被 IIS 应用程序服务器的配置覆盖。

然而，由于当 `debug` 属性设置为 `false` 时应用程序的行为会有所不同，因此在执行部署之前，务必在禁用调试模式的情况下运行测试程序。您应该检查视图是否按预期渲染，以及应用程序中定义的、使用 `{version}` 令牌的任何捆绑包所指定的文件是否存在于服务器上并且可用。



#### 移除未使用的连接字符串

部署过程中最容易出错的部分之一就是让数据库连接正常工作。根据我们的经验，大多数问题都是由 `Web.config` 文件中包含未使用数据库的详细信息引起的。由于知道数据库容易出问题，部署工具的开发人员试图自动化数据库设置过程，但他们似乎总是被 Visual Studio 添加到项目中的默认配置信息所困扰。我们可以通过编辑 `Web.config` 文件来避免这些问题。在清单 26-5 中，你可以看到 `SportsStore.WebUI` 项目的 `Web.config` 文件中存在的两组数据连接信息。其中 `name` 属性为 `DefaultConnection` 的条目是由 Visual Studio 创建的，用于帮助启动新项目，我们在 `SportsStore` 应用程序中并未使用它。另一个条目 `EFDbContext` 是我们创建、使用并需要在部署项目中保留的。

*清单 26-5. Web.config 文件中的连接字符串*

```
...
<configuration>
  <configSections>
    <section name="entityFramework"
        type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection,
            EntityFramework, Version=5.0.0.0, Culture=neutral,
            PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <connectionStrings>
    <add name="DefaultConnection" providerName="System.Data.SqlClient"
connectionString="Data Source=(LocalDb)\v11.0;Initial Catalog=aspnet-
SportsStore.WebUI-20121003232522;Integrated
Security=SSPI;AttachDBFilename=|DataDirectory|\aspnet-SportsStore.WebUI-
20121003232522.mdf" />

<add name="EFDbContext" connectionString="Data Source=(localdb)\v11.0;Initial
Catalog=SportsStore;Integrated Security=True"
providerName="System.Data.SqlClient"/>
  </connectionStrings>
...
```

你可以直接注释掉不需要的连接，但我们倾向于明确地处理这个问题，因为我们花了大量时间调试由未使用的连接详细信息引起的部署问题。在清单 26-6 中，你可以看到我们所做的编辑，只保留了 `Web.config` 文件中的 `EFDbContext` 条目。

*清单 26-6. 从 Web.config 文件中移除未使用的连接详细信息*

```
...
<configuration>
  <configSections>
    <section name="entityFramework"
        type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection,
            EntityFramework, Version=5.0.0.0, Culture=neutral,
            PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <connectionStrings>
    <add name="EFDbContext" connectionString="Data Source=(localdb)\v11.0;Initial
Catalog=SportsStore;Integrated Security=True"
providerName="System.Data.SqlClient"/>
  </connectionStrings>
...
```

### 准备 Windows Azure

在准备并测试好应用程序后，我们就可以准备托管环境了。在使用 Azure 之前，你需要创建一个账户，可以通过访问 [`www.windowsazure.com`](http://www.windowsazure.com) 来完成。在撰写本文时，微软提供免费试用账户，并且一些 MSDN 套餐包含 Azure 服务。创建账户后，你可以通过访问 [`http://manage.windowsazure.com`](http://manage.windowsazure.com) 并提供凭据来管理 Azure 服务。开始时，你会看到如图 26-2 所示的概览视图。

![图片](img/9781430242369_Fig26-02.jpg)

*图 26-2. Azure 门户*

![图片](img/square.jpg) **警告**    在撰写本文时，Azure 门户仅适用于 Internet Explorer。其他浏览器无法显示所有弹出窗口或配置数据库所需的 Silverlight 应用程序。

#### 创建网站和数据库

我们首先创建一个新的网站和数据库服务。点击门户窗口左下角的大加号，然后依次选择 `Compute` ![图片](img/U002.jpg) `Web Site` ![图片](img/U002.jpg) `Create With Database`。你将看到如图 26-3 所示的表单。

![图片](img/square.jpg) **提示**   在撰写本文时，网站功能作为预览版提供。你可以通过点击 `Compute` 选项时显示的链接来启用该功能。

![图片](img/9781430242369_Fig26-03.jpg)

*图 26-3. 创建新的网站和数据库*

我们需要为应用程序选择一个 URL。对于免费和基本的 Azure 服务，我们只能使用 `azurewebsites.net` 域名下的名称。我们选择了 `mvc4sportsstore` 这个名称，但你必须选择自己的名称，因为每个 Azure 网站都需要一个唯一的名称。

选择你希望部署应用程序的区域，并确保在 `Database` 字段中选择了 `Create a new SQL database` 选项（Azure 可以使用 MySql，但我们的应用程序并未配置使用它，因此我们需要一个能提供 SQL Server 数据库的选项）。

将数据库的 `Connection String Name` 字段设置为 `EFDbContext`。这是 `SportsStore` 应用程序用于获取数据库连接的名称，通过在 Azure 服务中使用此名称，我们确保应用程序代码在部署时无需修改即可正常工作。

填写完表单后，点击箭头按钮进入如图 26-4 所示的表单。

![图片](img/9781430242369_Fig26-04.jpg)

*图 26-4. 配置数据库*

在 `Server` 字段中选择 `New SQL Data Server` 选项，并输入登录名和密码。我们指定了名称 `sportsstore`，并按照表单的指导选择了包含大小写字母和数字的密码。请记下你使用的用户名和密码，因为在下一节中会用到它们。点击复选标记按钮完成设置过程。Azure 将创建新的网站和数据库服务，这可能需要几分钟时间。设置完成后，你将返回到概览页面，并看到 `Web Sites` 和 `SQL Databases` 类别各显示一个项目，如图 26-5 所示。

![图片](img/9781430242369_Fig26-05.jpg)

*图 26-5. 创建带数据库的网站的效果*



#### 为远程管理准备数据库

下一步是配置 Azure 数据库，使其包含我们在第 7 章中使用的相同架构和数据。点击 Azure 摘要页面中的 `SQL Databases` 链接，然后点击 `SQL Databases` 表中出现的条目（如果你接受了默认值，数据库将命名为 `mvc4sportsstore_db`）。

门户网站将显示数据库的详细信息及其性能，由于没有内容且未收到任何查询，这些信息将为空。点击 `Quick Glance` 部分中的 `Manage allowed IP addresses` 链接，你将看到图 26-6 所示的表单。

![Image](img/9781430242369_Fig26-06.jpg)

*图 26-6\. 启用防火墙访问以进行配置*

Azure 限制对数据库的访问，使其只能被其他 Azure 服务访问。我们需要授予开发机器的访问权限，方法是点击 `Add to Allowed IP Addresses`，然后点击浏览器窗口底部出现的 `Save` 按钮。

![Image](img/square.jpg) **提示** 你需要添加所有希望能够管理 Azure 数据库的客户端机器的 IP 地址。

点击页面顶部的 `Dashboard` 链接，然后点击 `Manage URL` 下显示的链接。这将打开一个新的浏览器窗口，并加载一个 Silverlight 数据库管理工具。

![Image](img/square.jpg) **提示** 如果你尚未安装 Silverlight，此时需要安装。浏览器会提示你执行安装，并自动引导你完成整个过程。

将 `Database` 字段留空，并输入你在上一节中创建的凭据来管理数据库。如果你看到一条消息，提示连接服务器时出错，请等待几分钟后重试。这是因为授予机器访问权限的防火墙规则可能需要几分钟才能在 Azure 基础设施中传播。

#### 创建架构

下一步是为我们的数据库创建架构。点击 `Administration` 按钮，你将在浏览器窗口的主要部分看到一个代表我们之前创建的数据库的项（如果你接受了默认名称，它将命名为 `mvc4sportsstore.db`）。

数据库项底部有一些小按钮。找到并点击 `Query` 按钮，这将显示一个空的文本区域。我们将在此处提供用于创建所需数据库表的 SQL 命令。

##### 获取架构命令

我们可以从 Visual Studio 获取所需的 SQL 命令。打开 `Database Explorer` 窗口，展开其中的项，直到找到 `Products` 表的条目。右键点击该表，选择 `Open Table Definition`，如图 26-7 所示。

![Image](img/9781430242369_Fig26-07.jpg)

*图 26-7\. 在数据资源管理器窗口中获取表定义*

表架构编辑器将打开。在 T-SQL 表中，你将看到清单 26-7 中显示的 SQL。

*清单 26-7\. 创建 Products 表的语句*

```
CREATE TABLE [dbo].[Products] (
    [ProductID]     INT             IDENTITY (1, 1) NOT NULL,
    [Name]          NVARCHAR (100)  NOT NULL,
    [Description]   NVARCHAR (500)  NOT NULL,
    [Category]      NVARCHAR (50)   NOT NULL,
    [Price]         DECIMAL (16, 2) NOT NULL,
    [ImageData]     VARBINARY (MAX) NULL,
    [ImageMimeType] VARCHAR (50)    NULL,
    PRIMARY KEY CLUSTERED ([ProductID] ASC)
);
```

从 Visual Studio 复制 SQL，粘贴到浏览器中的文本区域，然后点击浏览器窗口顶部的 `Run` 按钮。片刻之后，你将看到消息 `Command(s) completed successfully`，这表明我们的 Azure 数据库包含一个 `Product` 数据库，其架构与我们在 `SportsStore` 应用程序中定义的相同。

##### 添加表数据

既然我们已经创建了表，就可以用第 7 章中使用的产品数据来填充它。返回 `Database Explorer` 窗口中的 `Products` 条目，右键点击，从弹出菜单中选择 `Show Table Data`。你会在打开的窗口顶部找到一个 `Script` 按钮，如图 26-8 所示。

![Image](img/9781430242369_Fig26-08.jpg)

*图 26-8\. 表数据显示中的脚本按钮*

将打开一个新窗口，其中包含另一条 SQL 语句，我们在清单 26-8 中展示了该语句。

*清单 26-8\. 向 Products 表添加数据的 SQL 语句*

```
SET IDENTITY_INSERT [dbo].[Products] ON
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (1, N'Kayak', N'A boat for one person', N'Watersports', CAST(275.00 AS
Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (2, N'Lifejacket', N'Protective and fashionable', N'Watersports',
CAST(48.95 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (3, N'Soccer Ball', N'FIFA-approved size and weight', N'Soccer',
CAST(19.50 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (4, N'Corner Flags', N'Give your playing field a professional touch',
N'Soccer', CAST(34.95 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (5, N'Stadium', N'Flat-packed 35,000-seat stadium', N'Soccer',
CAST(79500.00 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (6, N'Thinking Cap', N'Improve your brain efficiency by 75%', N'Chess',
CAST(16.00 AS Decimal(16, 2)), N'image/jpeg')
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (7, N'Unsteady Chair', N'Secretly give your opponent a disadvantage',
N'Chess', CAST(29.95 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (9, N'Human Chess Board', N'A fun game for the family', N'Chess',
CAST(75.00 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price],
[ImageMimeType]) VALUES (10, N'Bling-Bling King', N'Gold-plated, diamond-studded King',
N'Chess', CAST(1200.00 AS Decimal(16, 2)), NULL)
SET IDENTITY_INSERT [dbo].[Products] OFF
```

清除 Azure 浏览器窗口中的文本区域，并将清单中显示的 SQL 粘贴到该位置。点击 `Run` 按钮。脚本将被执行，并将数据添加到表中。



### 部署应用程序

现在设置已经完成，部署应用程序就相对简单了。返回 Azure 主门户，点击 `Web Sites` 按钮。点击 `mvc4sportsstore` 网站以打开仪表盘页面，然后在 `Quick Glance` 部分点击 `Download publish profile` 链接。将此文件保存在一个显眼的位置。

对于我们的 Azure 服务，该文件名为 `mvc4sportsstore.azurewebsites.net.PublishSettings`。我们将其保存在桌面上。此文件包含 Visual Studio 将应用发布到 Azure 基础设施所需的详细信息。

在解决方案资源管理器中右键点击 `SportsStore.WebUI` 项目，然后从弹出菜单中选择 `Publish`。您将看到“发布 Web”对话框窗口，如图 Figure 26-9 所示。

![Image](img/9781430242369_Fig26-09.jpg)

*图 26-9. “发布 Web”对话框*

点击 `Import` 按钮，找到您从 Azure 门户下载的文件。Visual Studio 将处理该文件并显示您的 Azure 服务配置的详细信息，如图 Figure 26-10 所示。您的详细信息将反映您为网站选择的名称。

![Image](img/9781430242369_Fig26-10.jpg)

*图 26-10. 应用程序将部署到的 Azure 服务的详细信息*

无需更改显示的任何值。点击 `Next` 按钮进入部署过程的下一阶段，您可以在 Figure 26-11 中看到该阶段。

![Image](img/9781430242369_Fig26-11.jpg)

*图 26-11. 已部署应用程序的设置*

您可以选择部署时将使用的配置。这通常是 `Release`，但如果您打算在 Azure 基础设施上测试应用程序并希望使用编译器和应用程序包的调试设置，则可以选择 `Debug`。

此过程的另一部分是配置数据库连接。Visual Studio 让您有机会在项目中定义的数据库连接与 Azure 网站关联的数据库之间创建映射。我们确保 `Web.config` 文件只包含一组详细信息——而且由于我们只创建了一个 Azure 数据库，默认映射就可以了。如果您的应用程序中有多个数据库，则应小心确保每个应用程序连接都关联了正确的 Azure 数据库。

点击 `Next` 按钮预览部署效果，如图 Figure 26-12 所示。当您点击 `Start Preview` 按钮时，Visual Studio 会遍历部署过程，但不会实际将文件发送到服务器。如果您正在升级已部署的应用程序，这可以作为一个有用的检查，确保您只替换了预期的文件。

![Image](img/9781430242369_Fig26-12.jpg)

*图 26-12. “发布 Web”对话框的“预览”部分*

这是我们第一次部署应用程序，因此项目中的所有文件都会出现在预览窗口中，如图 Figure 26-13 所示。请注意，每个文件旁边都有一个复选框。您可以阻止部署单个文件，但这样做时应小心。在这方面我们相当保守，我们宁愿部署不需要的文件，也不愿忘记部署需要的文件。

![Image](img/9781430242369_Fig26-13.jpg)

*图 26-13. 预览部署更改*

点击 `Publish` 按钮将您的应用程序部署到 Azure 平台。`Publish Web` 对话框窗口将关闭，您将能够在 Visual Studio 的 `Output` 窗口中看到部署进度的详细信息，如图 Figure 26-14 所示。

![Image](img/9781430242369_Fig26-14.jpg)

*图 26-14. 将应用程序部署到 Azure 平台*

![Image](img/square.jpg) **提示**   您可能会看到一条错误消息，提示 `error to use a section registered as allowDefinition='MachineToApplication' beyond application level`。这是部署应用程序后出现的一个错误。我们发现清除此问题的唯一可靠方法是在 `Debug` 模式下清理项目，在 `Release` 模式下清理项目，然后在 `Debug` 模式下生成应用程序。重新生成项目后，您可以重复部署。“发布 Web”对话框会记住您的部署设置，并会直接跳转到过程的预览部分。

部署应用程序可能需要几分钟时间，但之后过程就完成了。Visual Studio 将打开一个浏览器窗口，导航到您的 Azure 网站的 URL。对我们来说，这个 URL 是 [`http://mvc4sportsstore.azurewebsites.net`](http://mvc4sportsstore.azurewebsites.net)，如图 Figure 26-15 所示。

![Image](img/9781430242369_Fig26-15.jpg)

*图 26-15. 在 Windows Azure 平台上运行的 SportsStore 应用程序*

### 总结

在本章中，我们向您展示了如何准备应用程序进行部署，以及如何创建一个简单的 Windows Azure 服务并将应用程序部署到其中。有许多不同的部署应用程序的方法和许多不同的目标平台，但我们在本章中向您展示的过程代表了您可以预期的内容，即使您不使用 Azure。

这就是我们要教给您的关于 MVC 框架的全部内容。我们从创建一个简单的应用程序开始，然后带您全面了解了框架中的不同组件，并向您展示了如何配置、自定义或完全替换它们。

我们祝愿您在 MVC 框架项目中取得圆满成功，并且我们只希望您和我们一样享受阅读本书的乐趣。

![Image](img/3squ.jpg)

#### 索引



### A

#### 操作过滤器

`IActionFilter` 接口，437

`OnActionExecuted` 方法

`ActionExecutedContext` 属性，440，441

`Home` 控制器，439，440

性能测量，440

`ProfileActionAttribute`，439

`OnActionExecuting` 方法，437

`ActionExecutingContext` 属性，437

取消请求，437

效果，438

`Home` 控制器，438

##### 操作调用器

操作方法选择

创建，472，473，474

`HandleUnknownAction` 方法，475，476

`HttpPost` 属性，470，471

含义，470

`NonAction` 选择器，471，472

条件，468

自定义操作名称

`ActionName` 属性，469，470

要点，470

使用方式，468，469

`IActionInvoker` 接口，466

输出，467

使用方式，467

#### 操作方法

参数

上下文对象，396

默认参数值，397，398

可选参数与必选参数，397

*值提供程序*和*模型绑定器*，397

结果

内置操作结果类型，402，403

控制器便捷方法，402

`CustomRedirectResult` 类，400

派生控制器，401

`RedirectResult` 对象，402

单元测试，401

#### 操作方法

过滤器，421，422

Ajax 辅助方法。*参见* 统一资源定位符 (URL)

异步请求，584

回调

对话框，589

属性，587，588

使用方式，588，589

降级处理

`Ajax.BeginForm` 方法，581，582

表单元素，582

目标操作方法，581

特性，573

反馈，583

IT 安全，582

链接

启用，585，586

确保优雅降级，587

同步表单视图，574，575

非侵入式

控制器，577，578

表单创建，579，580

引用，576

`Web.config` 文件，575

工作原理，580

#### API 控制器

操作选择，689，690

特性，679

空 API 控制器选项，686

HTTP 方法，690

属性，691

项目，685

`Reservation` 对象，686，687

测试

`Accept` 标头，688

JSON 数据，687

XML 数据，688

`WebApiConfig.cs` 文件，689

`WebApiConfig.cs` 文件，689

#### ASP.NET

架构，51

浏览器，18

控制器，19，20，21

错误消息，18

知情且审慎，49

交互，49

项目模板，16

路由，21

智能用户界面，50

三层模式，51

类型选择，16，17

变体

MVP，52

MVVM，52

视图引擎，17

#### ASP.NET MVC。*参见* Web 开发

架构模式，9

比较

MonoRail，13

Ruby on Rails，13

可扩展性，9，10

特性，13

*整体性*开发平台，13

HTML 和 HTTP，10

主要优势，9

现代 API，11

平台，11

强大的路由系统，10

源代码，11

可测试性，10

Web Forms

局限性，12

迁移，12

#### 异步 JavaScript 和 XML。*参见* Ajax 辅助方法

#### 自动化测试

集成测试，70，71

概述，62

红-绿-重构工作流

`AddBid` 方法，65，67

初始实现，67，68

关键概念，64

结果，69

`Stub` 方法，65

测试夹具，65，66

运行单元测试，67

*回归测试*，62

单元测试

`AdminContoller.ChangeLoginName` 方法，62

*模拟工具*，64

信仰，70

测试夹具，62

可视化反馈，64

#### Azure

门户，704

远程管理，707

架构创建，708

命令，708，709

表数据，709，710

网站和数据库服务

配置，705，706

创建，705

效果，706



### B

内置过滤器，449

`OutputCache` 过滤器，450，452，454

`RequireHttps` 过滤器，450

捆绑包，657，*参见* 目标移动设备

默认脚本库

客户端开发，657，658

缺点，659

`Visual Studio` 和 MVC 专用库，658

部署配置，672

示例应用程序

`Appointment.cs`，659

`CustomStyles.css`，661

`Home` 控制器，659，660

`MakeBooking` 视图，660，661

窗口，662

脚本和样式表

应用，667，668，669

优势，666

`BundleConfig.cs` 文件，664，665

变更，670，671，672

配置，665

`jQuery` 库文件，666

配置文件加载，662，663，664

脚本部分，669，670

### C

C# 语言特性，73

匿名类型

数组，90，91

创建，90

异步方法

`async` 和 `await` 关键字，99

*背景*，98

*延续*，98

含义，97

`return` 关键字，98

简单代码，97，98

*任务延续*，98

示例项目

初始内容，73，74

结果视图文件，74

扩展方法

应用，81

定义，80

筛选创建，84，85

接口，82，83，84

`ShoppingCart` 类，80

Lambda 表达式

委托，86

筛选表达式，88，89

`Func`，86，87

方法调用，89

`return` 语句，89

替代委托，87，88

不使用 `Func`，88

LINQ

数据查询，92

延迟查询，95，96

点标记语法/点表示法，92，93

`IQueryable<T>` 接口，97

方法，93，95

查询语法，92

不使用查询，91，92

对象和集合初始化器

数组，79，80

特性，79

属性，78

属性

自动属性，76，77

类定义，74

使用，75

常规属性，77，78

冗长定义，76

`View` 方法，75

*类型推断/隐式类型*，89

`Cart` 模型，231，*参见* SportsStore 应用程序，*参见* 模型绑定

按钮

`BeginForm` 辅助方法，224

HTML 表单，224

分部视图，223

样式，224

内容显示

添加视图，227，228

按钮，229，230

`CartIndexViewModel` 类，226

继续购物按钮，230

`Index` 操作方法，226，227

`Index` 视图，228，229

`Site.css` 文件，229

控制器实现，224，225

实体定义

`CartLine` 类，219，220

测试文件，220，222，223

流程图，219

移除项目

`RemoveFromCart` 操作方法，236

结果，236，237

摘要屏幕

添加视图，237

布局，239

方法，237

分部视图，238

样式，239

小部件，239



#### 目录管理

创建操作方法，277，278

##### CRUD 控制器

对话框，255

索引操作方法，256，257

删除项目，279，280，281

##### 编辑产品

操作方法，264，265

*客户端验证*，276，277

确认消息，273，274

编辑视图，265，266，267，268，269

处理 POST 请求，271，272

模型验证，275，276

组成部分，263

产品仓库，269，270

单元测试方法，272

##### 布局

`_AdminLayout.cshtml` 文件，258

`admin.css` 文件，259

CSS 样式，259

Razor，258

*列表*页面和*编辑*页面，255

##### 列表视图实现

添加视图，260

`Index.cshtml` 文件，262，263

修改，263

渲染，261

支架视图，260

#### 客户端验证

启用和禁用，649，650

特性，652

反馈，652

MVC 客户端验证 *vs.* JQuery 验证，653

脚本包，650

非侵入式，649

使用方式，651，652

## 内容分发网络（CDN）服务器，10

## 控制器，391，455

##### 操作调用器

操作方法选择，470，471，472，473，474，475

条件，468

自定义操作名称，468，469，470

`IActionInvoker` 接口，466

输出，467

使用方式，467

##### 异步控制器

消费，482，483

创建，481

示例项目，479，480，481

操作，479

线程池，478

##### 内置工厂

条件，461

`DefaultControllerFactory` 类，463，464，465，466

命名空间，462，463

类，393，394

便捷属性，395

##### 自定义工厂

`ControllerFactory.cs` 文件，458

回退控制器，459

`IControllerFactory` 接口，457

实例，460

接口方法，460

注册，460，461

`RequestContext` 属性，458，459

`DerviedController` 类，394

##### 错误与 HTTP 状态码

401 结果，416

404 结果，416

结果，416

单元测试，417

示例项目，391

Customer 控制器，456，457

模型对象，455

Product 控制器，456

`Result.cshtml` 文件，456

### 过滤器，421，422

### 流程控制，455

##### HTML 视图

位置，404

路径与绕过，407

单元测试，405

视图方法，406

`ViewResult`，403

`ViewResult` 对象，406

`IController` 接口，391，392

##### 输入接收器

操作方法参数，396，397，398

上下文对象，395，396

数据访问，394

##### 输出生成

操作结果，399，400，401，402

方法，399

HTML 视图，403，404，406，407

`IController` 实现，398，399

传递数据 - `ViewBag`，409，410

响应属性，399

单元测试 - `ViewBag`，410

视图模型对象，407，408，409

##### 重定向

操作方法，414，415

HTTP 状态码，411

字面 URL，411，412

模式，411

POST 请求，411

路由系统，412，413

##### 无会话控制器

`DefaultControllerFactory`，477，478

特性，476

`IControllerFactory` 接口，476，477

会话状态，476

##### 视图模型对象

Razor 模型关键字，408

强类型视图，408

强类型视图，408

单元测试，409

无类型/弱类型视图，408

视图方法，407



### D

`DefaultControllerFactory` 控制器实例化

控制器激活器，464，465

依赖解析器，463

重写方法，465，466

依赖注入（DI），58

部署，699，*参见* Azure

应用程序

变更，713，714

详细信息视图，710，711

输出窗口，714

预览部分，712，713

发布 Web 对话框窗口，710

运行，715

设置，711，712

Azure，699

SportsStore 应用程序

调试模式，702，703

`SportsStore.WebUI` 项目，700

未使用的连接字符串，703

视图错误，700，701

显示模式。*参见* 捆绑包

领域驱动开发（DDD）

聚合与简化，54，55，56

草稿模型，53，54

特性，53

仓储，56，57

通用语言，54

### E

实体框架（EF），175

必备工具。*参见* Ninject

示例项目

控制器，127

Models 项目文件夹，126

视图，128

Moq

伪造对象，150

模拟对象，150，153，154，155，156，157，158，159

问题，150，152

VS 项目，152，153

概述，125

Visual Studio，单元测试

代码测试与修复，148，149，150

创建，143，144，146，147

特性，148

`MinumumDiscountHelper.cs` 文件，141

项目，142，143

运行，147

TDD，142

异常过滤器

应用，430，431

内置实现

`HandleErrorAttribute` 过滤器，435，436

`HandleErrorAttribute` 属性，434

`HandleErrorInfo` 属性，436

`RangeError` 视图，436

`Web.config` 文件，435

`ControllerContext` 属性，427，428

默认响应，430

效果，431

`ExceptionContext` 属性，428

Home 控制器，429

`IExceptionFilter` 接口，427

实现，428

位置，427

`RangeErrorPage.html` 文件，429

用于响应的视图

错误消息，433

`RangeError.cshtml` 视图文件，432

`RangeExceptionAttribute` 类，431，432

错误的异常捕获，433，434

### F

过滤器，419，*参见* 异常过滤器

.NET 特性，420

操作过滤器

`IActionFilter` 接口，437

`OnActionExecuted` 方法，439，440，441

`OnActionExecuting` 方法，437，438

应用，420

特性

控制器方法，444，445

实现，445

授权

应用，425

特性，425

内置方法，426，427

自定义类，424

`IAuthorizationFilter` 接口，423

安全代码，423

基本类型，421

内置过滤器，449

`OutputCache`，450，452，454

`RequireHttps`，450

检查授权，419，420

控制器和操作方法，421，422

示例项目，422，423

全局过滤器

客户控制器，446

效果，447

`FilterConfig.cs` 文件，446

排序过滤器执行

操作方法，447，448

执行，449

多个过滤器，448

顺序属性，448

结果，448

结果过滤器

内置操作，442，443，444

效果，442

Home 控制器，442

`IResultFilter` 接口，441

简单结果，441，442

### G

全局过滤器

客户控制器，446

效果，447

`FilterConfig.cs` 文件，446



### H

辅助方法，511

`example project`

主页控制器，511

`Index.cshtml` 文件，512

运行，512

`外部辅助方法`

`CustomerHelpers.cs` 文件，515

特性，518

`HtmlHelper` 类，515

`Index.cshtml` 视图文件，517，518

`TagBuilder` 类，516

`类型转发`，516

`ViewContext` 类，516

`表单元素`

`BeginForm` 和 `EndForm`，527，528

浏览器，526

主页控制器，524

HTML 表单，525

布局文件，525，526

重载，529，530

`Person` 模型类，523，524

自闭合表单，528，529

`内联辅助方法`

变更，514

内容，514

创建，513

`输入辅助方法`

基本输入，533

数据属性，533

HTML，532，533

模型属性，534，535

强类型输入，535，536，537

`路由配置`

表单标签，532

`RouteConfig.cs` 文件，530，531

URL，531

`选择元素`

HTML，537，538

`Person.CreatePerson` 视图，539

`Person.Role` 属性，538

`字符串编码`

内容，521，522，523

演示，519，521

主页控制器，518

HTML 元素，519

### I

`图片上传`

`数据库扩展`

添加列，292，293

预览更新，293

显示产品图片，299，300

领域模型，294

`GetImage` 操作方法，297

产品列表，299

检索图片 - 单元测试，297，298，299

保存图片，296，297

用户界面元素，295

`隐式类型`。*参见* 类型推断

独立软件供应商 (ISV)，7

集成测试，70，71

`控制反转` (IoC)，58

### J, K

JavaScript 对象表示法 (JSON)

Ajax 请求 - 操作方法，595，596，597

浏览器，591，592，593

控制器

操作方法，590，591

`GetData` 方法，591

`Json` 方法，591

数据编码，593，594，595

片段，593

HTML，590

### L

链接。*参见* 统一资源定位符 (URL)



### M

模型绑定，599

`custom model binder`

`Application_Start` 方法，232

优势，234

`CartController` 类，233，234

`CartModelBinder` 类，231

控制器单元测试，234，235

`GetCart` 方法，234

`custom model binders`

`AddressSummaryBinder.cs` 文件，625

`ModelBindingContext` 类，626

注册，627，628

`custom value provider`

`CountryValueProvider.cs` 文件，622

`CustomValueProviderFactory.cs` 文件，623

效果，624

`IValueProvider` 接口，622

`TryUpdateModel` 方法，624

值提供器工厂，623

默认路由，601，602

`DefaultModelBinder`

数组，614，615，616

集合，616

复杂类型，607，608

区域敏感解析，606

自定义模型集合，617，618，619

自定义前缀，610，611，612

HTML，609，610

空值，604

参数数据，603

搜索，603

选择属性，613，614

简单参数类型，603，604，605，606

演示，601

示例项目，599，600

特性，231

`IModelBinder` 接口，602

`Index` 方法，601，602

调用方法

地址操作方法，619

绑定器数据源，620

错误，621

表单数据，620

`IValueProvider` 实现，620

模型验证，629，*参见* 客户端验证

绑定过程

`DefaultModelBinder` 方法，640

格式错误，640

消息，639

`ClientName` 属性，632

显示验证消息

默认样式，636

显示属性级错误，638，639

辅助方法，634，635

`MakeBooking` 操作方法，635

模型级错误，636，637

属性级错误，636

结果，637，638

摘要，635

`ValidationSummary` 辅助方法，636

示例项目

应用程序，631

预约，631

预约模型类，629，630

`Completed.cshtml` 文件，631

`MakeBooking.cshtml` 文件，630

`ModelValidation` 项目，630

`MakeBooking` 操作方法，631

元数据



`Appointment` 模型类，641

属性，645，646，647

内置属性，641，642，644

自定义属性，643，644

`ErrorMessage` 属性，642

`TermsAccepted` 属性，642

`Model.State.AddModelError` 方法，632

远程验证

优势，653

`Date` 属性，655

`DateTime` 对象，654

`Home` 控制器，653

`Json` 方法，654

执行，655，656

自验证模型，647，648，649

样式，634

验证错误，633

`Model–View–Controller`（`MVC`），15，47，*参见* 必备工具，*参见* 自动化测试

操作方法

控制器，30

辅助方法，30

强类型视图，31，32

添加验证

`GuestResponse` 模型类，38，39

`Html.ValidationSummary` 辅助方法，40

无效字段，41，42，43

`RsvpForm` 操作方法，39，40

验证摘要，41

`ASP.NET`

架构，51

浏览器，18

控制器，19，20，21

错误消息，18

交互，49

项目模板，16

路由，21

智能用户界面，50

三层模式，51

类型选择，16，17

变体，52

视图引擎，17

`ASP.NET` 路由系统

知情且审慎，49

交互，49

数据输入应用程序

操作方法，29，30，31，32

添加验证，38，39，40，41，43

数据模型，28

示例完成，44，45

表单视图，32，33，34

处理表单，35，36，37，38

模型类，28，29

`RspvForm` 视图，34

场景设置，27，28

设计模式，47

领域驱动开发，53

聚合与简化，54，55，56

草稿模型，53，54

特性，53

仓储，56，57

通用语言，54

处理表单

`GET` 和 `POST`，35，36



Home 控制器，35

模型绑定，36

`RsvpForm` 操作方法，35

视图渲染，36，37，38

#### 历史

领域模型与控制器逻辑，47

屏幕与工具，47

#### 松散耦合

依赖注入，58，59

`DI` 容器，60，61

接口解耦组件，57

特定 `DI`，59，60

#### 模式

架构，48

领域模型，48

模型，48

持久化模型，48

组成部分，47

类型与对象，48

*视图*与*控制器*，48

#### 渲染网页

添加视图对话框，23，24

默认视图，22，23

动态输出，25，26，27

`Index.cshtml` 文件，24

测试，25

视图创建，22

`Visual Studio 2012`，15

`模型-视图-展示器 (MVP)`，52

`模型-视图-视图模型 (MVVM)`，52

#### Moq

伪造对象，150

模拟对象，150

创建，154

库，154

方法选择，154，155

`MinimumDiscountHelper` 类，156，157

结果，155

抛出异常，158

单元测试，153

用法，156

值范围，158

问题，150，152

`VS` 项目，152，153

## MVC 项目，303

##### 约定

控制器类，308

布局，309，310

脚本文件夹，308

视图，309

##### 调试应用程序

断点，314，315，316

代码编辑器，316，317

编辑并继续，319，320

异常，318，319

功能-编辑并继续，322

修改，320，321

项目创建，310，311，312

`Visual Studio`，312，313，314

窗口，317

##### 编辑并继续

启用，319，320

功能，322

修改，321

项目属性，320

变量，322

##### Visual Studio

配置，303

调试配置，313

禁用调试，313，314

空、Internet 和 Intranet 应用程序模板，304，305

项，306，307

可选项目，307

运行，314

`Web.config` 文件，312，313

### N

#### 命名空间，路由系统

控制器，351

错误，350

回退，352

`HomeController`，349

多个，351，352

解析顺序，350

### 导航控件，201，*参见* Cart 模型

类别，201

##### 类别菜单

*子操作*，207

`Controllers` 文件夹，208，209

当前类别，213，214，215，216

列表生成，209，210，211

分部视图，211，212，213

##### 页面计数

类别选择，216

类别-产品计数，单元测试，217，218

分页数据，217

窗口，218

##### 产品列表

类别过滤功能-单元测试，204，205

`List` 操作方法，202

`ProductsListViewModel` 类，201，202

足球类别，203，204

单元测试，203

##### URL 方案

代码，205，206

分页链接，207

路由系统，206

#### Ninject

基本功能，131，132

C# 接口，129，130

依赖链，136，137，138

条件绑定，140，141

DI 包，129

##### MVC 依赖注入

自定义依赖解析器，133，134

特性，133

Home 控制器，135，136

注册依赖解析器，134

`NuGet`，130，131

问题，129

属性和构造函数参数值，138，139

`Visual Studio` 项目，130



### O, P, Q

对象关系映射（ORM），7

开源促进会（OSI），11

排序过滤器执行

- 操作方法，447，448
- 执行，449
- 多个过滤器，448
- 排序属性，448
- 结果，448

出站 URL 视图

- 操作方法，373，374
- 反对命名路由的情况，375
- `href` 属性，364
- HTML 属性，371
- 链接，371，372
- 非链接，372，373
- 传递值，369
- 路由系统
  - `ActionLink` 方法，365
  - `Html.ActionLink` 辅助方法，364
  - 链接生成，365
  - 出站 URL，366，367
  - `RouteConfig.cs` 文件，365
  - 单元测试，367，368
  - 段变量重用，370
  - 特定路由，374
  - 目标控制器，368，369
- `OutputCache` 过滤器，450，452，454

### R

Razor 引擎，101

- C# 类，494，495
- 子操作
  - 创建，508，509
  - 渲染，509，510
- 动态内容
  - 可选节，502，504
  - 分部视图，505，506
  - 节，498，499，500，501，502
  - 强类型分部视图，506，507，508
  - 技术，498
  - 测试节，502
- 示例项目
  - 控制器，102，103
  - 空选项，101
  - 模型定义，101
  - 视图，103，104
- 表达式
  - 数组集合，121，122，123
  - 属性，117，118
  - 条件语句，118，119，120，121
  - 数据值，115，116
  - 命名空间，123，124
  - `Product` 对象，114
  - 角色，114
- 索引操作方法输出，493
- 布局
  - 应用，108，109
  - 创建，107，108
  - 演示，110，111，112，114
  - `Index.cshtml` 视图文件，106
  - 视图起始文件，109，110
- 模型对象
  - 效果，105
  - 索引视图，105
  - 报告问题，106
  - Visual Studio 提供建议，106
- MVC 应用程序，492
- 视图引擎，101
- 视图搜索位置
  - `/Views/Common/List.cshtml` 文件，497
  - 更改，496
  - 列表，495
  - 输出，497
  - 参数，496
  - 属性，495
  - 注册，496，497
- `View.cshtml` 文件，493
- `WorkingWithRazor` 项目，493

真实应用程序，161

- 添加引用
  - NuGet，164
  - 项目依赖项，165
- 内容样式
  - CSS 样式，194，196，197
  - 页眉，195
  - 布局，195，196
  - 分部视图，197，198，199
- 数据库准备
  - 添加数据，179
  - 代码优先，179
  - 创建，175
  - EF，175
  - 实体框架上下文，179，180，181
  - LocalDB 功能，175，176，177
  - 产品仓库，181，182，183



`schema definition`（模式定义），177，178

`debugging`（调试），167，168

`DI container`（依赖注入容器）

`custom controller factory`（自定义控制器工厂），165

`MVC framework`（MVC 框架），166

`NinjectControllerFactory class`（NinjectControllerFactory 类），165

`domain model`（领域模型）

`mock implementation`（模拟实现），169，170

`product class`（产品类），168

`repository pattern`（仓储模式），169

`error page`（错误页面），167

`installation`（安装），162

`MVC features`（MVC 特性），162

`pagination`（分页）

`GridView control`（GridView 控件），193

`HTML helper method`（HTML 辅助方法），186，188

`List.cshtml view`（List.cshtml 视图），191

`navigation links`（导航链接），192

`optional parameter`（可选参数），184

`page links`（页面链接），185，191

`Product Controller list method`（Product 控制器列表方法），183

`unit test`（单元测试），184，185，187，188，190，191

`URLs`（URL），193，194

`view model`（视图模型），185

`view model data`（视图模型数据），188，189

`product list`（产品列表）

`application running`（应用程序运行），174，175

`controller`（控制器），170，172

`default route`（默认路由），173，174

`List.cshtml view`（List.cshtml 视图），173

`routing configuration`（路由配置），170

`view`（视图），172

`solid and realistic application`（坚实且真实的应用程序），161

`unit testing`（单元测试），161

`Visual Studio solution`（Visual Studio 解决方案）

`Adam`（Adam），163

`creation`（创建），162，163

`Solution Explorer window`（解决方案资源管理器窗口），163，164

`SportsStore projects`（SportsStore 项目），163

`Red-green-refactor workflow`（红-绿-重构工作流）

`AddBid method`（AddBid 方法），65，67

`initial implementation`（初始实现），67，68

`key concept`（关键概念），64

`results`（结果），69

`test fixtures`（测试夹具），65，66

`unit test-running`（运行单元测试），67

`Representational State Transfer (REST)`（表述性状态转移），6

`RequireHttps filter`（RequireHttps 过滤器），450

`Result filters`（结果过滤器）

`built-in action`（内置操作）

`ActionFilterAttribute class`（ActionFilterAttribute 类），442，443

`Home controller`（Home 控制器），443

`ProfileAll filter`（ProfileAll 过滤器），443，444

`effect`（效果），442

`Home controller`（Home 控制器），442

`IResultFilter interface`（IResultFilter 接口），441

`simple result`（简单结果），441，442

`Routing system`（路由系统），323，363，*参见* `Outgoing URLs views`（出站 URL 视图）

`areas`（区域）

`ambiguous controller error`（控制器歧义错误），385，386，387

`creation`（创建），381，382，383

`links-actions`（链接-操作），387

`population`（填充），383，384，385

`bypassing`（绕过），361，362

`constraining routes`（约束路由）

`HTTP methods`（HTTP 方法），354

`regular expression`（正则表达式），353

`specific values`（特定值），353



#### 索引

- `unit test`, 355
- `corresponding file`, 323

##### 创建与注册

- `Global.asax.cs`文件, 328
- `MapRoute`方法, 329, 330
- `RegisterRoutes`方法, 329
- `RouteConfig.cs`文件, 327
- `simple route`, 330
- `unit test`, 330, 331, 332, 333

##### 自定义约束

- 应用路由, 356
- 创建, 355
- `Internet Explorer`, 357
- 导航, 357

##### 自定义`RouteBase`实现

- `GetLegacyURL.cshtml`, 376
- 传入 URL, 376, 377, 378
- `LegacyController`类, 375, 376
- 方法, 375
- 传出 URL, 378, 379
- `View`方法, 376

##### 自定义段变量

- `action`方法, 341
- 默认值, 342
- 映射`action`方法参数, 343, 344
- 命名空间, 349, 350, 351, 352
- 可选 URL 段, 344, 346
- 结果, 342
- `unit test`, 343
- `unit test`-可选 URL 段, 347
- URL 模式, 340
- 值显示, 342
- 可变长度路由, 347, 348

##### 默认值

- `controller`和`action`变量, 334, 335
- 匹配 URL, 335
- 作用域值, 335
- `unit test`, 336

##### 磁盘文件

- 应用服务器, 358, 359, 360
- 启用评估, 358
- 路由定义, 360, 361
- 静态内容文件, 358
- `StaticContent.html`文件, 357

##### 示例项目

- `ActionName.cshtml`视图, 325
- `Admin`, 325
- `Customer`控制器, 324
- 错误, 325
- `Home`控制器, 324
- `UrlsAndRoutes`, 323
- 函数, 323

##### 可选 URL 段

- 强制分离, 346
- `id`段变量, 345
- 匹配段, 344
- 结果, 345
- `unit test`, 346, 347
- `UrlParameter.Optional`, 344

##### 路由处理器

- 379, 381
- `RouteConfig.cs`文件, 363

##### 静态段

- 别名到`perverse`, 339
- `controller`和`action`值, 339, 340
- 混合段, 337
- 模式, 336
- 路由排序, 337, 338
- `unit test`, 340
- URL 和默认值, 338, 339
- URL 语句, 336
- 变量和静态元素, 337

##### URL 模式

- 示例应用, 326
- 键, 327
- 匹配, 327
- 段, 326
- 变量, 326

##### URL

- 简洁且人性化, 388, 389
- `GET`和`POST`, 389

### S

- `Security`, 283, *参见* 图片上传

#### 管理控制器

- `account`控制器, 288, 289
- ASP.NET *membership*功能, 284
- 认证提供者, 286, 287
- 过滤器, 284, 285, 286
- `unit test`, 291, 292
- 用户名和密码, 284
- 视图创建, 289, 290
- `Web.config`文件, 283
- Windows 认证, 283

#### 智能用户界面（Smart UI）

- 反模式, 50
- 组件或控件, 50
- 设计模式, 50
- 缺点, 50
- 事件处理器, 50

## SportsStore 应用. *参见* 目录管理

##### 购物车控制器

- `CartController`类, 248, 249
- 验证约束, 249

##### 结账流程

- `.cshtml`视图, 242
- `action`方法, 241
- `Now`按钮, 241
- 配送详情, 243
- *templated helper method*, 243

##### 内容样式

- CSS 样式, 196, 197
- 设计目标, 195
- 布局, 195, 196
- 部分视图, 197, 198, 199

##### 领域模型

- 240

##### 实现

- `IOrderProcessor`接口, 247, 248
- `Web.config`文件, 248

##### 导航控件

- 201-30

##### 订单处理器

- `EmailOrderProcessor`类, 245, 246
- `IOrderProcessor`接口, 244
- `unit test`, 250, 251

##### 真实应用

- 161

##### 安全

- 283-300

##### 摘要页面

- 完成视图, 253
- `Completed.cshtml`视图, 253
- 感谢页面, 254

##### 验证错误

- 错误消息, 252
- 摘要, 252



### T

定位移动设备

优势，673

自定义显示模式，676，677，678

布局与视图，674，675

标准设备

浏览器，673，674

Opera Mobile 模拟器，673

模板辅助方法。参见 辅助方法

内置模板，566，567

显示，544，545

`Editor` 和 `EditorFor` 方法，543，544

编辑器模板

枚举，564

`Role.cshtml` 文件，564

搜索顺序，565

示例项目

`CreatePerson` 视图，542

`HomeController` 类，542

`Person` 模型类，541，542

泛型模板

`Enum.cshml`，565

`UIHint` 特性，566

HTML 输入元素，545，546

标签与显示元素

`DisplayPerson` 对象，548

`DisplayPerson` 视图，549

`DisplayPerson.cshtml` 文件，548

Home 控制器，547

元数据，553

伙伴类，561

复杂类型属性，562，563，564

控制编辑与可见性，553，554，555

数据值，557，558

显示模板选择，559，560，561

标签，555，556，557

MVC 辅助方法，546

脚手架过程，555

全模型

`_Layout.cshtml` 文件，551

`CreatePerson` 视图，550

Person 模型对象，550，551

脚手架，550

样式元素，552

测试驱动开发（TDD），142

测试驱动开发（TDD）。*参见* 红-绿-重构工作流

类型推断，89

### U

统一资源定位符（URL），569，*参见* JavaScript 对象表示法（JSON），*参见* 路由系统

演示，572，573

示例项目

控制器，570，571

`HelperMethods` 项目，569，570

`Site.css` 文件，571

辅助方法设置，573

HTML，571，572

单元测试

`AdminContoller.ChangeLoginName` 方法，62

*模拟工具*，64

原则，70

测试夹具，62

视觉反馈，64

单元测试包。*参见* Visual Studio，单元测试

非侵入式 Ajax。*参见* Ajax 辅助方法

### V

视图引擎，485，*参见* Razor 引擎

自定义 `IView` 创建，488

示例项目，487，488

功能完备且经过充分测试的因素，485

`IView` 方法，487

`IViewEngine` 实现，489，490

`IViewEngine` 接口，485，486

注册，490

`ReleaseView` 方法，487

测试，491，492

`ViewEngineResult` 类，486

Visual Studio，单元测试

代码测试与修复，148，149，150

创建，143，144，146，147

功能，148

`MinumumDiscountHelper.cs` 文件，141

项目，142，143

运行，147

TDD，142

### W, X, Y, Z

Web API，679，*参见* API 控制器

功能，679

Home 控制器，682，683

JavaScript 代码

基本功能，692，693

删除预订，696，697

HTTP 方法，691

POST 和 GET 请求，697，698

Reservation 控制器，694，695，696

`selectView`、`getData` 和 `ready`，693

模型与仓库创建，680，681，682

MVC 框架应用程序，680

视图与 CSS，683，684，685

Web 开发

图形用户界面与用户界面，5

技术栈，4，5

技术，3，4

Web 表单

实际项目，5

Web 标准与 REST

*敏捷* 方法论，7

ISV，7

jQuery，6

Node.js，8

Ruby on Rails，7

Sinatra，8

TDD/BDD，7

URI，6

Windows Azure。*参见* Azure
