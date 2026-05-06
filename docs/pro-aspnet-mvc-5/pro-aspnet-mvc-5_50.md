# 第 26 章

![image](img/frontdot.jpg)

## 捆绑

在本章中，我将介绍 MVC 框架提供的*捆绑*功能，该功能用于组织和优化视图及布局要求浏览器从服务器请求的 CSS 和 JavaScript 文件。表 26-1 提供了本章的概要。

表 26-1. 章节概要

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 定义捆绑 | 创建 `StyleBundle` 和 `ScriptBundle` 类的实例，并将它们添加到捆绑表中。 | 1–6 |
| 为应用程序准备捆绑 | 确保 `Views/web.config` 文件包含对 `System.Web.Optimization` 命名空间的引用。 | 7 |
| 将捆绑添加到视图或布局 | 使用 `Styles.Render` 和 `Scripts.Render` 辅助方法。 | 8 |
| 启用捆绑的合并与压缩 | 将 `Web.config` 文件中 `compilation` 属性的 `debug` 属性设置为 `false`。 | 9 |

## 准备示例应用程序

在本章中，我使用空模板选项创建了一个名为 `ClientFeatures` 的新 MVC 项目，并勾选了添加核心 MVC 文件夹和引用的选项。

## 添加 NuGet 包

我在本章中描述的捆绑功能使得管理 JavaScript 和 CSS 文件更加容易。为此，我将安装一些常用于客户端开发的 NuGet 包。从 Visual Studio 的“工具”菜单中选择“库包管理器”![image](img/arrow.jpg) “程序包管理器控制台”，然后输入以下命令：

```
Install-Package jQuery –version 1.10.2
Install-Package jQuery.Validation –version 1.11.1
Install-Package Microsoft.jQuery.Unobtrusive.Validation –version 3.0.0
Install-Package Bootstrap -version 3.0.0
Install-Package Microsoft.jQuery.Unobtrusive.Ajax –version 3.0.0
```

### 创建模型和控制器

我将创建上一章所用应用程序的一个变体，因此首先在 `Models` 文件夹中创建了一个名为 `Appointment.cs` 的新类文件。您可以在清单 26-1 中看到此文件的内容。

***清单 26-1***. `Appointment.cs` 文件的内容

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ClientFeatures.Models {
    public class Appointment {
```



[Required]
public string ClientName { get; set; }

public bool TermsAccepted { get; set; }
}
```

我创建了一个操作`Appointment`模型类的`Home`控制器，如清单 26-2 所示。

**清单 26-2.** `HomeController.cs`文件的内容

```
using System;
using System.Web.Mvc;
using ClientFeatures.Models;

namespace ClientFeatures.Controllers {
    public class HomeController : Controller {

public ViewResult MakeBooking() {
            return View(new Appointment {
                ClientName = "Adam",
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

该控制器中包含两个版本的`MakeBooking`方法。无参数版本会创建一个`Appointment`对象，并将其传递给`View`方法以渲染默认视图。带有`HttpPost`属性的`MakeBooking`方法则依赖模型绑定器创建`Appointment`对象，并使用`Json`方法将`Appointment`编码后以 JSON 格式发送回客户端。

本章我将重点介绍 MVC 框架中支持客户端开发的功能，因此在控制器中采取了一些简化措施，这些措施在实际项目中既不合理也无实际用途。最重要的是，当收到 POST 请求时，我未执行任何验证，仅将模型绑定器创建的对象详细信息以 JSON 格式发送回浏览器（不提供 HTML 响应支持）。

## 创建布局和视图

我创建了`Views/Shared`文件夹，并在其中添加了一个名为`_Layout.cshtml`的视图文件，其内容如清单 26-3 所示。该布局的主要目的是导入通过 NuGet 添加的 JavaScript 和 CSS 文件，以便在视图中使用。

**清单 26-3.** `_Layout.cshtml`文件的内容

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style>
        .field-validation-error { color: #f00; }
        .validation-summary-errors { color: #f00; font-weight: bold; }
        .input-validation-error { border: 2px solid #f00; background-color: #fee; }
        input[type="checkbox"].input-validation-error { outline: 2px solid #f00; }
        div.hidden { display: none; }
        div.visible { display: block; }
    </style>
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <script src="∼/Scripts/jquery-1.10.2.js"></script>
    <script src="∼/Scripts/jquery.validate.js"></script>
    <script src="∼/Scripts/jquery.validate.unobtrusive.js"></script>
    <script src="∼/Scripts/jquery.unobtrusive-ajax.js"></script>
    @RenderSection("Scripts", false)
</head>
<body>
    @RenderSection("Body")
</body>
</html>
```

我在视图中定义了两个 Razor 节。`Scripts`节允许视图向 HTML 响应的 head 元素部分添加 JavaScript 代码，而`Body`节则允许视图向 body 元素添加内容。（我在第 20 章中解释了 Razor 节的工作原理。）我在`Home/Views`文件夹中添加了一个名为`MakeBooking.cshtml`的视图文件，如清单 26-4 所示。

**清单 26-4.** `MakeBooking.cshtml`文件的内容

```
@model ClientFeatures.Models.Appointment

@{
    ViewBag.Title = "Make Appointment";
    Layout = "∼/Views/Shared/_Layout.cshtml";
    AjaxOptions ajaxOpts = new AjaxOptions {
        OnSuccess = "processResponse"
    };
}

@section Scripts {



```html
<script type="text/javascript">

function switchViews() {
    $(".hidden, .visible").toggleClass("hidden visible");
}

function processResponse(appt) {
    $('#successClientName').text(appt.ClientName);
    switchViews();
}

$(document).ready(function () {
    $('#backButton').click(function (e) {
        switchViews();
    });
});
</script>

@section Body {

<div id="formDiv" class="visible well">
    @using (Ajax.BeginForm(ajaxOpts)) {
        @Html.ValidationSummary(true)
        <div class="form-group">
            <label for="ClientName">您的姓名：</label>
            <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
            @Html.TextBoxFor(m => m.ClientName, new  {@class = "form-control" })
        </div>
        <div class="checkbox">
            <label>
                @Html.CheckBoxFor(m => m.TermsAccepted)
                我接受条款与条件
            </label>
        </div>
        <input type="submit" value="进行预订" class="btn btn-primary"/>
    }
</div>

<div id="successDiv" class="hidden well">
    <h4 class="lead">您的预约已确认</h4>
    <p>您的姓名是：<b id="successClientName"></b></p>
    <button id="backButton" class="btn btn-primary">返回</button>
</div>

}
```

在这个视图中，我的目标仅仅是使用我在布局中定义的所有 JavaScript 和 CSS 文件。为此，我定义了一个 Ajax 表单，它使用了非侵入式 Ajax 库（在第 23 章中描述），并且依赖于非侵入式客户端验证库（在第 25 章中描述）。这两个库都依赖于 jQuery，并且我使用了 Bootstrap CSS 类来设置内容的样式。

我利用在布局中定义的 `Scripts` 部分，包含了一些 JavaScript 代码，这些代码响应来自控制器的 JSON 响应，并通过一些简单的 jQuery 操作标记来显示结果。这让我能够为这个示例使用单个视图。

我想为一个复杂的视图文件创建一个典型场景，而无需创建一个复杂的应用程序，这就是为什么我为这样一个简单的示例添加了大量 JavaScript 和 CSS 文件。关键思想在于，有大量文件需要管理。当你编写真实应用程序时，你会惊讶于在视图中需要处理如此多的脚本和样式文件。

你可以通过启动应用程序并导航到 `/Home/MakeBooking` URL 来查看示例应用程序的工作方式。表单中已预填了数据，因此你只需点击 `进行预订` 按钮，即可使用 Ajax 将表单数据提交到服务器。当收到响应时，你将看到模型绑定器根据表单数据创建的 `Appointment` 对象的摘要，以及一个将你带回表单的按钮元素，如图 26-1 所示。

![9781430265290_Fig26-01.jpg](img/9781430265290_Fig26-01.jpg)

图 26-1. 使用示例应用程序

该项目包含多个 JavaScript 和 CSS 文件，这些文件与内联 JavaScript 代码和 CSS 样式相结合，为浏览器生成 HTML。这是你在大多数 MVC 框架项目中会遇到的一种典型组合。

开发人员倾向于像编写 HTML 页面一样编写视图文件，这本身没问题，但并非最有效的方法。正如我将在后续章节中展示的那样，`MakeBooking.cshtml` 视图文件中存在一些隐藏问题，我将向你展示在脚本和样式表管理方面的一些改进方法。

## 分析脚本和样式表加载

在考虑任何类型项目中的任何优化时，你都需要从测量开始。我完全支持高效和优化的应用程序，但根据我的经验，人们往往急于优化那些影响不大的问题，并在此过程中做出导致后续问题的设计决策。

对于我将在本章中讨论的问题，我将使用 Internet Explorer 的 *F12 工具*（之所以这样称呼，是因为你可以通过按 `F12` 键来访问它们）进行测量。

我只想关注应用程序正常执行过程中发出的 HTTP 请求，这意味着要禁用 Visual Studio 的浏览器链接功能，该功能通过向发送到浏览器的 HTML 中添加 JavaScript 代码来工作，从而导致额外的 HTTP 请求。

点击 Visual Studio 工具栏上 `浏览器链接` 按钮旁边的小向下箭头，并取消选中 `启用浏览器链接` 菜单项，如图 26-2 所示。

![9781430265290_Fig26-02.jpg](img/9781430265290_Fig26-02.jpg)

图 26-2. 在 Visual Studio 中禁用浏览器链接功能

加载应用程序，导航到 `/Home/MakeBooking` URL，然后按 `F12` 键。当工具窗口打开时，导航到 `网络` 选项卡，点击绿色箭头按钮开始捕获浏览器发出的 HTTP 请求。然后点击 `清除浏览器缓存` 按钮，这将确保浏览器请求布局中引用的所有 JavaScript 和 CSS 文件的内容。重新加载浏览器选项卡的内容（在浏览器窗口中右键单击并选择 `刷新`），你将看到如图 26-3 所示的结果。

![9781430265290_Fig26-03.jpg](img/9781430265290_Fig26-03.jpg)

图 26-3. 分析示例应用程序的脚本和样式表加载

`F12` 工具允许你分析应用程序发出的网络请求。（所有主流浏览器都提供类似的开发者工具，还有其他替代方案。我最喜欢的是 Fiddler，你可以从 [www.fiddler2.com](http://www.fiddler2.com) 获取它）。

为了评估我在本章中进行的优化，我将使用图 26-3 中显示的数据作为基准。以下是关键数据：

*   浏览器对 `/Home/MakeBooking` URL 发出了七个请求。
*   有两个 CSS 文件请求。
*   有四个 JavaScript 文件请求。
*   从浏览器向服务器发送了总共 2,278 字节。
*   从服务器向浏览器发送了总共 477,733 字节。

这是示例应用程序的最坏情况分析，因为我在重新加载视图之前清除了浏览器的缓存。我这样做是因为它让我能够轻松创建一个可测量的起点，尽管我知道在实际使用中，浏览器缓存先前请求的文件会改善情况。

如果我在不清除缓存的情况下重新加载 `/Home/MakeBooking` URL，则会得到以下结果：

*   浏览器对 `/Home/MakeBooking` URL 发出了七个请求。
*   有两个 CSS 文件请求。
*   有四个 JavaScript 文件请求。
*   从浏览器向服务器发送了总共 2,086 字节。
*   从服务器向浏览器发送了总共 5,214 字节。

这是最佳情况，其中所有 CSS 和 JavaScript 文件的请求都可以使用先前缓存的文件来满足。
```


![image](img/sq.jpg) **注意** 在实际项目中，我会在此处停下来，问自己是否有需要解决的问题，或者当前的应用状态是否可接受。对于一个简单的网页来说，473K 的带宽可能看起来很大，但上下文决定一切。我可能正在开发一个用于内网的应用，那里带宽充足且廉价，任何形式的优化都比不上开发者的成本，而开发者本可以从事更重要的项目。同样，我也可能正在编写一个通过互联网运行的应用，其高价值客户位于网速较慢的国家，在这种情况下，花时间优化应用的每个方面都是值得的。关键在于，你不应自动假设必须在每个应用中都进行所有优化。通常会有更重要的事情值得你去做。（如果你在未告知任何人的情况下偷偷优化应用，那么情况*总是*如此。隐形优化是个坏主意，最终会给你带来麻烦。）

## 使用脚本和样式包

我的目标是将 JavaScript 和 CSS 文件转换为*包*，这样我就可以将多个相关文件视为一个整体。在接下来的章节中，我将逐步介绍设置和应用包所需的步骤。

## 添加 NuGet 包

包功能需要一个 NuGet 包，该包未包含在 Visual Studio 空模板中。从 Visual Studio 工具 ![image](img/arrow.jpg) 库包管理器菜单中选择“包管理器控制台”，然后输入以下命令：

```
Install-Package Microsoft.AspNet.Web.Optimization -version 1.1.1
```

### 定义包

惯例是在名为 `BundleConfig.cs` 的文件中定义包，该文件放置在 `App_Start` 文件夹中。在清单 26-5 中，你可以看到我添加到示例项目中的 `BundleConfig.cs` 文件的内容。（如果你使用的是其他 Visual Studio 项目模板，则无需自己创建此文件，因为它会自动添加。）

***清单 26-5***。`BundleConfig.cs` 文件的内容

```
using System.Web.Optimization;

namespace ClientFeatures {

public class BundleConfig {

public static void RegisterBundles(BundleCollection bundles) {

bundles.Add(new StyleBundle("∼/Content/css").Include(
                "∼/Content/*.css"));

bundles.Add(new ScriptBundle("∼/bundles/clientfeaturesscripts")
                .Include("∼/Scripts/jquery-{version}.js",
                    "∼/Scripts/jquery.validate.js",
                    "∼/Scripts/jquery.validate.unobtrusive.js",
                    "∼/Scripts/jquery.unobtrusive-ajax.js"));
        }
    }
}
```

![image](img/sq.jpg) **提示** 请注意，我更改了此文件中类定义的命名空间。惯例是，`App_Start` 文件夹中文件定义的类位于应用程序的顶级命名空间中，对于此项目，该命名空间是 `ClientFeatures`。

当 MVC 框架应用程序首次启动时，静态的 `RegisterBundles` 方法会从 `Global.asax` 中的 `Application_Start` 方法调用——我将在下一节中设置该方法。`RegisterBundles` 方法接受一个 `BundleCollection` 对象，我通过 `Add` 方法使用该对象注册新的文件包。

![image](img/sq.jpg) **提示** 用于创建包的类包含在 `System.Web.Optimization` 命名空间中，在我撰写本文时，该命名空间的 MSDN API 文档不太容易找到。如果你想了解更多关于此命名空间中类的信息，可以直接导航到 [`msdn.microsoft.com/en-us/library/system.web.optimization.aspx`](http://msdn.microsoft.com/en-us/library/system.web.optimization.aspx)。

我可以为脚本文件和样式表创建包，并且必须将这些类型的文件分开，因为 MVC 框架对它们的优化方式不同。样式由 `StyleBundle` 类表示，脚本由 `ScriptBundle` 类表示。

当你创建新包时，需要创建 `StyleBundle` 或 `ScriptBundle` 的实例，两者都接受一个构造函数参数，即包将被引用的路径。该路径用作浏览器请求包内容的 URL，因此使用一种不会与你应用支持的路由冲突的路径方案非常重要。最安全的方式是以 `∼/bundles` 或 `∼/Content` 开头。（当我解释包的工作原理时，这一点的重要性会变得显而易见。）

创建 `StyleBundle` 或 `ScriptBundle` 对象后，使用 `Include` 方法添加包将包含的样式表或脚本文件的详细信息。有一些很好的功能可以使你的包更加灵活。

我首先创建了一个路径为 `∼/Content/css` 的 `StyleBundle`。我希望此包包含应用中所有的 CSS 文件，因此我将值 `∼/Content/*.css` 作为参数传递给 `Include` 方法。星号（`*`）字符是通配符，这意味着该包引用了项目中 `/Content` 文件夹中的所有 CSS 文件。这是确保目录中的文件自动包含在包中且文件加载顺序不重要的一种极好方式。

![image](img/sq.jpg) **提示** 浏览器加载 Bootstrap CSS 文件的顺序并不重要，因此使用通配符完全没问题。但如果你依赖 CSS 样式优先级规则，则需要逐个列出文件以确保特定顺序，这正是我对 JavaScript 文件所做的。

`BundleConfig.cs` 文件中的另一个包是一个 `ScriptBundle`，其路径设置为 `∼/bundles/clientfeaturesscripts`。稍后当我将这两个包应用到应用时，你将再次看到它们的路径。我对此包使用了 `Include` 方法来指定单个 JavaScript 文件，用逗号分隔。我本可以使用另一个通配符，但 JavaScript 文件的处理顺序通常很重要，因此我逐个列出了文件。请注意我是如何指定 jQuery 库文件的：

```
...
∼/Scripts/jquery-{version}.js
...
```

文件名中的 `{version}` 部分非常方便，因为它匹配指定文件的任何版本，并使用应用的配置来选择文件的常规版本或压缩版本（我稍后会解释）。我安装的 jQuery 库版本是 1.10.2，这意味着该包将包含 `/Scripts/jquery-1.10.2.js` 文件。

使用 `{version}` 的好处是，你可以将使用的库更新到新版本，而无需重新定义包。缺点是 `{version}` 标记无法区分同一目录中同一库的两个版本。例如，如果我将 `jquery-2.0.2.js` 文件添加到 `Scripts` 文件夹，那么最终会将 1.10.2 和 2.0.2 两个文件都发送给客户端。由于这会破坏优化的目标，我必须确保 `/Scripts` 文件夹中只存在一个版本的库。

![image](img/sq.jpg) **注意** jQuery 团队在版本编号上做了一些不寻常的事情，并维护着两个不同的开发分支。从 jQuery 1.9 开始，jQuery 1.x 和 2.x 分支具有相同的 API，但 jQuery 2.x 版本不支持较旧的 Microsoft 浏览器。你应该在项目中使用 1.x 版本，除非你确定没有用户仍在使用 Internet Explorer 6、7 或 8。更多详情，请参阅我由 Apress 出版的 *Pro jQuery 2.0* 一书。



由于我使用 `Empty` 模板创建了示例项目，因此需要在 `Global.asax` 文件中添加一条语句，以调用 `BundleConfig` 类中的 `RegisterBundles` 方法，如清单 26-6 所示。

**清单 26-6.** 在 `Global.asax` 文件中设置捆绑包

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using System.Web.Optimization;

namespace ClientFeatures {

public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```

## 应用捆绑包

在应用捆绑包之前，我首先要确保包含捆绑相关类的命名空间可在视图中使用。为此，我在 `Views/web.config` 文件的 `pages/namespaces` 元素中添加了一个条目，如清单 26-7 所示。

**清单 26-7.** 将捆绑包命名空间添加到 `Web.config` 文件

```
...
<pages pageBaseType="System.Web.Mvc.WebViewPage">
  <namespaces>
    <add namespace="System.Web.Mvc" />
    <add namespace="System.Web.Mvc.Ajax" />
    <add namespace="System.Web.Mvc.Html" />
    <add namespace="System.Web.Routing" />
    <add namespace="System.Web.Optimization"/>
    <add namespace="ClientFeatures" />
  </namespaces>
</pages>
...
```

如果你使用的是更复杂的 Visual Studio 项目模板，则无需执行此操作，但 Visual Studio 在使用 `Empty` 模板时不会自动设置此项。

下一步是将捆绑包应用于布局。你可以在清单 26-8 中看到我对 `_Layout.cshtml` 文件所做的更改。

**清单 26-8** 将捆绑包应用于 `_Layout.cshtml` 文件

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style>
        .field-validation-error { color: #f00; }
        .validation-summary-errors { color: #f00; font-weight: bold; }
        .input-validation-error { border: 2px solid #f00; background-color: #fee; }
        input[type="checkbox"].input-validation-error { outline: 2px solid #f00; }
        div.hidden { display: none; }
        div.visible { display: block; }
    </style>
    @Styles.Render("∼/Content/css")
    @Scripts.Render("∼/bundles/clientfeaturesscripts")
    @RenderSection("Scripts", false)
</head>
<body>
    @RenderSection("Body")
</body>
</html>
```

捆绑包通过 `@Scripts.Render` 和 `@Styles.Render` 辅助方法添加，你可以看到我如何使用这些辅助方法，用合并后的文件捆绑包替换了 `link` 和 `script` 元素。

![image](img/sq.jpg) **提示** 请注意，我在布局中保留了 `Scripts` 部分，以便视图可以定义其内联代码。你可以自由混合搭配捆绑包和常规的 `script` 及 `link` 元素，不过应考虑将内联代码和样式移至外部文件，以最大化 MVC 框架可执行的优化，我稍后会对此进行描述。

你可以通过启动应用程序、导航到 `/Home/MakeBooking` URL 并查看页面源代码，来查看这些辅助方法生成的 HTML。以下是 `Styles.Render` 方法为 `∼/Content/css` 捆绑包生成的输出：

```
...
<link href="/Content/bootstrap-theme.css" rel="stylesheet"/>
<link href="/Content/bootstrap.css" rel="stylesheet"/>
...
```

以下是 `Scripts.Render` 方法生成的输出：

```
...
<script src="/Scripts/jquery-1.10.2.js"></script>
<script src="/Scripts/jquery.unobtrusive-ajax.js"></script>
<script src="/Scripts/jquery.validate.js"></script>
<script src="/Scripts/jquery.validate.unobtrusive.js"></script>
...
```

## 优化 JavaScript 和 CSS 文件

将 JavaScript 和 CSS 文件组织到相关组中，是确保你不会忘记包含某个文件，并且你的布局包含项目中包含的文件的任何版本的有效方法。但捆绑包真正的魔力在于，它们可用于优化向浏览器交付 JavaScript 和 CSS 内容。

其关键在于 `Web.config` 文件（这次是根文件夹中的那个）和 `compilation` 元素的 `debug` 属性。打开 `Web.config` 文件并将属性值设置为 `false`，如清单 26-9 所示。

**清单 26-9.** 在 `Web.config` 文件中禁用调试模式

```
...
<system.web>
    <compilation debug="false" targetFramework="4.5.1" />
    <httpRuntime targetFramework="4.5.1" />
</system.web>
...
```

当 `debug` 属性设置为 `true` 时，发送到浏览器的 HTML 包含各个文件的 `link` 和 `script` 元素。当该属性为 `false` 时，会选择文件的压缩版本并将其连接在一起，以便它们可以作为单个数据块交付给客户端。

![image](img/sq.jpg) **注意** 压缩过程会处理 JavaScript 或 CSS 文件，以删除空白字符，对于 JavaScript 文件，还会缩短变量和函数名称，从而使文件需要更少的带宽进行传输。大多数库都提供其文件的调试版本（即人类可读版本）和压缩版本，这就是为什么 `Scripts` 文件夹中同时包含 `jquery-validate.js` 和 `jquery-validate.min.js` 文件的原因。文件名中的额外 `.min` 表示压缩文件。文件之间的选择是自动的，并且在大多数情况下，压缩是一个简单且成功的过程。然而，一些高级库（例如我最喜欢的 AngularJS 之一）需要特殊的压缩过程。建议谨慎操作。

从 Visual Studio 的 `Debug` 菜单中选择 `Start Without Debugging`。（当 `debug` 属性设置为 `false` 时，你无法运行调试器。）导航到 `/Home/MakeBooking` URL，然后按 `F12` 键打开开发者工具。切换到网络选项卡，清除浏览器缓存，然后单击绿色箭头按钮开始记录浏览器发出的请求。重新加载页面以查看将 `debug` 属性设置为 `false` 的效果，如图 26-4 所示。

![9781430265290_Fig26-04.jpg](img/9781430265290_Fig26-04.jpg)

图 26-4. 使用捆绑包进行性能分析

以下是性能分析信息的摘要：

*   浏览器对 `/Home/MakeBooking` URL 发出了三个请求。
*   有一个 CSS 文件的请求。
*   有一个 JavaScript 文件的请求。
*   从浏览器向服务器发送了总共 1,018 字节。
*   从服务器向浏览器发送了总共 236,578 字节。

这还不错。仅仅通过让 ASP.NET 和 MVC 框架优化我的 JavaScript 和 CSS 文件，我就将发送到浏览器的数据量削减了大约 50%。如果你查看应用程序呈现的 HTML，就可以了解其工作原理。以下是 `Styles.Render` 方法生成的 HTML：

```
...
<link href="/Content/css?v=PrAOvG9OQ_V435deTDX5p8RzKE4Gs8_LEeYxl29skhc1"
    rel="stylesheet"/>
...
```

以下是 `Scripts.Render` 方法生成的 HTML：

```
...
<script
    src="/bundles/clientfeaturesscripts?v=Buhg68FkCPk3xjXtPsE87M94MTb7DCZx3zKAYD0xRIA1">
</script>
...
```



这些长 URL 用于以单个数据块的形式请求捆绑包的内容。MVC 框架对 CSS 数据的压缩方式与 JavaScript 文件不同，这就是为什么我必须将样式表和脚本放在不同的捆绑包中。

优化的影响是显著的。我大大减少了来自浏览器的请求数量（这减少了发送到客户端的数据量），并且返回的数据也更少——所有这些都有助于降低运行 Web 应用程序的成本。

通常我到此就停止优化请求了。我本可以更进一步：例如，将内联脚本移动到单独的文件中，以便它们可以被压缩。但除非有切实的问题需要解决，否则我不喜欢过度优化。每一次优化都会使应用程序更难调试和维护。

**总结**

在本章中，我向你展示了捆绑包功能，它可以帮助管理应用程序中的 JavaScript 和 CSS 文件，并优化它们向客户端的交付。在下一章中，我将向你介绍 Web API（它使得创建客户端可以使用的 Web 服务变得容易），这是*单页应用程序*的基础。

## 第 27 章

![image](img/frontdot.jpg)

# Web API 与单页应用程序

在本章中，我将介绍 Web API 功能，它是 ASP.NET 平台相对较新的一个补充，允许你快速轻松地创建为 HTTP 客户端提供 API 的 Web 服务，这些服务被称为 *Web API*。

Web API 功能基于与 MVC 框架应用程序相同的基础，但它不是 MVC 框架的一部分。相反，微软提取了一些与 `System.Web.Mvc` 命名空间相关的关键类和特性，并将它们复制到了 `System.Web.Http` 命名空间中。这样做的理念是，Web API 是核心 ASP.NET 平台的一部分，可以在其他类型的 Web 应用程序中使用，或者作为独立的 Web 服务引擎使用。我将 Web API 包含在本书中，因为它主要用途之一是通过将 Web API 与你之前章节中看到的 MVC 框架功能相结合，来创建*单页应用程序*（SPA）。我将在本章后面解释什么是 SPA 以及它们是如何工作的。

这并不是要贬低 Web API 简化创建 Web 服务的方式。与过去十多年间出现的其他微软 Web 服务技术相比，它是一个巨大的改进。我喜欢 Web API，你应该在你的项目中使用它，不仅仅因为它简单，还因为它建立在 MVC 框架所使用的相同设计之上。

在本章开始时，我将创建一个常规的 MVC 框架应用程序，然后使用 Web API 将其转换为一个单页应用程序。这是一个非常简单的示例，所以我将这个处理过程视为一个扩展示例，并应用了前面章节中的一些相关技术，因为你永远不会有足够的示例。表 27-1 提供了本章的总结。

**表 27-1** 章节总结

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 创建一个 RESTful Web 服务 | 向 MVC 框架应用程序添加一个 Web API 控制器。 | 1–10 |
| 在 Web API 控制器中映射 HTTP 方法与动作名称 | 对方法应用诸如 `HttpPut` 和 `HttpPost` 之类的特性。 | 11 |
| 创建一个单页应用程序 | 使用 `Knockout` 和 `jQuery` 通过 Ajax 获取数据并将其绑定到 HTML 元素。 | 12–17 |

## 理解单页应用程序

*单页应用程序*（SPA）这个术语是一个应用广泛的术语。最一致的定义是：一个 Web 应用程序，其初始内容以 HTML 和 JavaScript 的组合形式交付，后续操作则使用 RESTful Web 服务执行，该服务通过 JSON 响应 Ajax 请求来交付数据。

这与我在本书大多数章节中构建的应用程序类型不同，在那些应用程序中，用户执行的操作会导致生成新的 HTML 文档以响应同步 HTTP 请求，我将这种应用程序称为往返应用程序（RTA）。

SPA 的优点是所需带宽更少，并且用户能获得更流畅的体验。缺点是这种流畅的体验可能难以实现，并且 SPA 所需的 JavaScript 代码的复杂性要求精心的设计和测试。

大多数应用程序混合使用 SPA 和 RTA 技术，其中应用程序的每个主要功能区域都作为 SPA 交付，而功能区域之间的导航则使用创建新 HTML 文档的标准 HTTP 请求来管理。

## 准备示例应用程序

对于本章，我使用空模板创建了一个名为 `WebServices` 的新 ASP.NET 项目。我勾选了为 MVC 和 Web API 应用程序添加文件夹和引用的选项，如图 27-1 所示。

![9781430265290_Fig27-01.jpg](img/9781430265290_Fig27-01.jpg)

**图 27-1** 使用 MVC 和 Web API 引用创建项目

我将使用这个项目创建一个常规的 MVC 框架应用程序，然后使用 Web API 创建一个 Web 服务。一旦 Web 服务完成，我将回到 MVC 框架应用程序，并将其变成一个单页应用程序。

### 创建模型

这个应用程序将创建并维护一系列预订。我想保持应用程序简单，以便专注于我所描述功能的机制，因此这些预订将只包含一个名称和一个位置。我在 `Models` 文件夹中添加了一个名为 `Reservation.cs` 的类文件，其内容如代码清单 27-1 所示。

***代码清单 27-1*** `Reservation.cs` 文件的内容

```
namespace WebServices.Models {
    public class Reservation {
        public int ReservationId { get; set; }
        public string ClientName { get; set; }
        public string Location { get; set; }
    }
}
```

我将创建一个简单的 `Reservation` 对象的内存集合作为模型仓库。我不想费心去设置数据库，但我确实需要能够对模型对象集合执行 CRUD 操作，以便演示 Web API 的一些重要方面。我在 `Models` 文件夹中添加了一个名为 `ReservationRepository.cs` 的类文件，新文件的内容如代码清单 27-2 所示。

***代码清单 27-2*** `ReservationRespository.cs` 文件的内容

```
using System.Collections.Generic;
using System.Linq;

namespace WebServices.Models {
    public class ReservationRespository {
        private static ReservationRespository repo = new ReservationRespository();

        public static ReservationRespository Current {
            get {
                return repo;
            }
        }

        private List<Reservation> data = new List<Reservation> {
            new Reservation {
                ReservationId = 1, ClientName = "Adam", Location = "Board Room"},
            new Reservation {
                ReservationId = 2, ClientName = "Jacqui", Location = "Lecture Hall"},
            new Reservation {
                ReservationId = 3, ClientName = "Russell", Location = "Meeting Room 1"},
        };

        public IEnumerable<Reservation> GetAll() {
            return data;
        }

        public Reservation Get(int id) {
            return data.Where(r => r.ReservationId == id).FirstOrDefault();
        }

        public Reservation Add(Reservation item) {
            item.ReservationId = data.Count + 1;
            data.Add(item);
            return item;
        }
```


`public void Remove(int id)` {
    `Reservation item = Get(id)`;
    if (`item != null`) {
        `data.Remove(item)`;
    }
}

`public bool Update(Reservation item)` {
    `Reservation storedItem = Get(item.ReservationId)`;
    if (`storedItem != null`) {
        `storedItem.ClientName = item.ClientName`;
        `storedItem.Location = item.Location`;
        return `true`;
    } else {
        return `false`;
    }
}

![image](img/sq.jpg) **提示** 在实际项目中，我会关注类之间的紧耦合问题，并引入接口和依赖注入到应用程序中。本章的重点仅在于 Web API 和 SPA 应用程序，因此在涉及其他标准技术时，我会采取一些捷径。

该仓库类初始化了一个包含三个 `Reservation` 对象的列表，并定义了一些方法，用于查看、添加、删除和更新集合。由于没有持久化存储，当应用程序停止或重启时，对仓库所做的任何更改都将丢失，但此示例的重点在于内容的交付方式，而非服务器端的存储方式。为了确保请求之间具有一定的持久性，我创建了一个 `ReservationRespository` 类的静态实例，可通过 `Current` 属性访问。

## 添加 NuGet 包

本章我将依赖三个 NuGet 包：`jQuery`、`Bootstrap` 和 `Knockout`。在前面的章节中，我已经介绍并使用了 `jQuery` 和 `Bootstrap`。`Knockout` 是微软为单页应用程序采用的库。它由 Steve Sanderson 创建，我曾与他合作编写过本书的早期版本，他现在供职于微软 ASP.NET 团队。尽管 Steve 为微软工作，但 `Knockout` 包是开源的，并被广泛使用，你可以在 [`knockoutjs.com`](http://knockoutjs.com) 了解更多信息。我将在本章后面解释 `Knockout` 的工作原理，但目前我只需要安装这些 NuGet 包。从 `Visual Studio Tools` ![image](img/arrow.jpg) `Library Package Manager` 菜单中选择 `Package Manager Console`，然后输入以下命令：

```
Install-Package jquery –version 1.10.2
Install-Package bootstrap –version 3.0.0
Install-Package knockoutjs –version 3.0.0
```

## 添加控制器

我向示例项目添加了一个名为 `Home` 的控制器，其定义见清单 27-3。

***清单 27-3***。`HomeController.cs` 文件的内容

```
using System.Web.Mvc;
using WebServices.Models;

namespace WebServices.Controllers {

public class HomeController : Controller {
        private ReservationRespository repo = ReservationRespository.Current;

public ViewResult Index() {
            return View(repo.GetAll());
        }

public ActionResult Add(Reservation item) {
            if (ModelState.IsValid) {
                repo.Add(item);
                return RedirectToAction("Index");
            } else {
                return View("Index");
            }
        }

public ActionResult Remove(int id) {
            repo.Remove(id);
            return RedirectToAction("Index");
        }

public ActionResult Update(Reservation item) {
            if (ModelState.IsValid && repo.Update(item)) {
                return RedirectToAction("Index");
            } else {
                return View("Index");
            }
        }
    }
}
```

对于这样一个简单的应用程序来说，这是一个相当典型的控制器。每个操作方法都直接对应仓库中的一个方法，控制器唯一增加的价值是执行模型验证、选择视图以及执行重定向。当然，在实际项目中，会有更多的业务领域逻辑，但由于我使用的示例应用程序非常基础，控制器最终不过是仓库的一个简单包装器。

## 添加布局和视图

为了生成应用程序的内容，我首先创建了 `Views/Shared` 文件夹，并向其中添加了一个名为 `_Layout.cshtml` 的视图文件，其内容如清单 27-4 所示。

***清单 27-4***。`_Layout.cshtml` 文件的内容

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap.min.css" rel="stylesheet" />
    @RenderSection("Scripts")
</head>
<body>
    @RenderSection("Body")
</body>
</html>
```

这是一个基本的布局，包含了 Bootstrap CSS 文件的链接元素。我定义了两个布局节，`Scripts` 和 `Body`，用于将内容插入布局中。下一步是创建应用程序的顶级视图。尽管我正在按照常规 MVC 框架应用程序的流程进行创建，但我知道最终会得到一个单页应用程序，如果我创建一个包含应用程序所需所有 HTML 的单一视图，即使最初看起来有些奇怪，也会使转换过程更容易。我向 `Views/Home` 文件夹添加了一个名为 `Index.cshtml` 的视图文件，其内容见清单 27-5。

***清单 27-5***。`Index.cshtml` 文件的内容

```
@using WebServices.Models

@model IEnumerable<Reservation>
@{
    ViewBag.Title = "Reservations";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}

@section Scripts {

}

@section Body {
    <div id="summary" class="section panel panel-primary">
        @Html.Partial("Summary", Model)
    </div>

<div id="editor" class="section panel panel-primary">
        @Html.Partial("Editor", new Reservation())
    </div>
}
```

此视图的视图模型是 `Reservation` 对象的枚举，我依赖两个分部视图来提供用户将看到的功能构建块。第一个分部视图文件名为 `Summary.cshtml`。我在 `Views/Home` 文件夹中创建了该文件，文件内容见清单 27-6。

***清单 27-6***。`Summary.cshtml` 文件的内容

```
@model IEnumerable<WebServices.Models.Reservation>

<div class="panel-heading">Reservation Summary</div>
<div class="panel-body">
    <table class="table table-striped table-condensed">
        <thead>
            <tr><th>ID</th><th>Name</th><th>Location</th><th></th></tr>
        </thead>
        <tbody>
            @foreach (var item in Model) {
                <tr>
                    <td>@item.ReservationId</td>
                    <td>@item.ClientName</td>
                    <td>@item.Location</td>
                    <td>
                        @Html.ActionLink("Remove", "Remove",
                                new { id = item.ReservationId },
                                new { @class = "btn btn-xs btn-primary" })
                    </td>
                </tr>
            }
        </tbody>
    </table>
</div>
```



# 排版后的文档

局部视图的视图模型是相同的`Reservation`对象枚举，我使用它来生成一个 Bootstrap 样式的表格元素，用于显示对象属性值。我使用`Html.ActionLink`辅助方法生成一个链接，该链接将调用`Home`控制器上的`Remove`操作，并使用 Bootstrap 将其样式化为按钮。

另一个局部视图名为`Editor.cshtml`，我也将其放在`Views/Home`文件夹中。清单 27-7 展示了该文件的内容。此局部视图包含一个可用于创建新预订的表单。提交表单将调用`Home`控制器上的`Add`操作。

**清单 27-7**。`Editor.cshtml`文件的内容

```
@model WebServices.Models.Reservation

<div class="panel-heading">
    Create Reservation
</div>
<div class="panel-body">
   @using(Html.BeginForm("Add", "Home")) {
        <div class="form-group">
            <label>Client Name</label>
            @Html.TextBoxFor(m => m.ClientName, new {@class = "form-control"})
        </div>
        <div class="form-group">
            <label>Location</label>
            @Html.TextBoxFor(m => m.Location, new { @class = "form-control" })
        </div>
        <button type="submit" class="btn btn-primary">Save</button>
   }
</div>
```

## 设置起始位置并测试示例应用程序

最后一步准备工作是设置 Visual Studio 在应用程序启动时导航到的位置。从 Visual Studio 项目菜单中选择`WebServices Properties`，切换到`Web`选项卡，然后在`Start Action`部分勾选`Specific Page`选项。你无需提供值，只需勾选该选项即可。要以经典的 MVC 框架形式测试应用程序，请从 Visual Studio 调试菜单中选择`Start Debugging`。你将看到（略显奇特）的一体化布局，该布局为用户提供当前预订列表以及创建和删除项目的功能，如图 27-2 所示。

![9781430265290_Fig27-02.jpg](img/9781430265290_Fig27-02.jpg)

图 27-2。测试示例应用程序

## 使用 Web API

Web API 功能基于向 MVC 框架应用程序添加一种特殊类型的控制器。这种控制器称为*API 控制器*，具有两个显著特征：

1. 操作方法返回模型对象，而不是`ActionResult`对象。
2. 操作方法根据请求中使用的 HTTP 方法进行选择。

从 API 控制器操作方法返回的模型对象会被编码为 JSON 并发送给客户端。API 控制器旨在提供 Web 数据服务，因此它们不支持视图、布局或我在示例应用程序中用于生成 HTML 的任何其他功能。

![image](img/sq.jpg) **提示** API 控制器无法从视图生成 HTML，这正是单页应用程序将标准 MVC 框架技术与 Web API 结合使用的原因。MVC 框架执行向用户提供 HTML 内容所需的步骤（包括身份验证、授权以及选择和渲染视图）。一旦 HTML 被传递到浏览器，其中包含的 JavaScript 生成的 Ajax 请求将由 Web API 控制器处理。

正如我在第 23 章中演示的那样，你可以在常规控制器中创建返回 JSON 数据以支持 Ajax 的操作方法，但 API 控制器提供了一种替代方法，将应用程序中与数据相关的操作与视图相关的操作分离开来，并使创建通用 Web API 变得快速而简单。

### 创建 Web API 控制器

向应用程序添加 Web API 非常简单。部分原因是我正在创建一个基本的 Web 服务，但也因为与 MVC 框架底层的集成意味着几乎不需要做太多工作。我在项目的`Controllers`文件夹中创建了`WebController.cs`类文件，并用它来定义清单 27-8 中所示的控制器。

**清单 27-8**。`WebController.cs`文件的内容

```
using System.Collections.Generic;
using System.Web.Http;
using WebServices.Models;

namespace WebServices.Controllers {

public class WebController : ApiController {
        private ReservationRespository repo = ReservationRespository.Current;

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

这就是创建 Web API 所需的全部内容。API 控制器包含一组五个操作方法，这些方法映射到存储库的功能，并提供对`Reservation`对象的 Web 服务访问。

### 测试 API 控制器

稍后我将解释 API 控制器的工作原理，但首先我要执行一个简单的测试。启动应用程序。一旦浏览器加载了项目的根 URL，导航到`/api/web` URL。你看到的结果将取决于你使用的浏览器。如果你使用的是 Internet Explorer，系统将提示你保存或打开一个包含以下 JSON 数据的文件：

```
[{"ReservationId":1,"ClientName":"Adam","Location":"Board Room"},
 {"ReservationId":2,"ClientName":"Jacqui","Location":"Lecture Hall"},
 {"ReservationId":3,"ClientName":"Russell","Location":"Meeting Room 1"}]
```

如果你使用其他浏览器（例如 Google Chrome）导航到相同的 URL，浏览器将显示以下 XML 数据：

```
<ArrayOfReservation>
    <Reservation>
        <ClientName>Adam</ClientName>
        <Location>Board Room</Location>
        <ReservationId>1</ReservationId>
    </Reservation>
    <Reservation>
        <ClientName>Jacqui</ClientName>
        <Location>Lecture Hall</Location>
        <ReservationId>2</ReservationId>
    </Reservation>
    <Reservation>
        <ClientName>Russell</ClientName>
        <Location>Meeting Room 1</Location>
        <ReservationId>3</ReservationId>
    </Reservation>
</ArrayOfReservation>
```

这里有几件有趣的事情值得注意。首先，对`/api/web` URL 的请求生成了所有模型对象及其属性的列表，由此我们可以推断出`Reservation`控制器中的`GetAllReservations`操作方法被调用了。

第二点需要注意的是，不同的浏览器接收到了不同的数据格式。如果你自己尝试，可能会得到不同的结果，因为较新版本的浏览器可能会改变它们发出请求的方式，但你可以看到其中一个请求生成了 JSON，而另一个生成了 XML。（你也可以理解为什么在 Web 服务中 JSON 在很大程度上取代了 XML。XML 更冗长且更难处理，尤其是在使用 JavaScript 时。）

之所以使用不同的数据格式，是因为 Web API 使用请求中包含的 HTTP `Accept`头来确定客户端更倾向于使用哪种数据类型。Internet Explorer 获得了 JSON，因为它发送的`Accept`头如下：

```
...
Accept: text/html, application/xhtml+xml, */*
...
```



浏览器指定它最希望接收`text/html`内容，其次是`application/xhtml+xml`。`Accept`头部的最后一部分是`*/*`，这意味着如果前两种类型不可用，浏览器将接受任何数据类型。

Web API 支持 JSON 和 XML，但优先选择 JSON，并使用 JSON 来响应 IE 浏览器`Accept`头部中的`*/*`部分。以下是 Google Chrome 浏览器发送的`Accept`头部：

```
...
Accept:text/html,application/xhtml+xml, application/xml;q=0.9,*/*;q=0.8
...
```

我已突出显示了重要部分：Chrome 表示它更倾向于接收`application/xml`数据，而不是通配符`*/*`。Web API 控制器遵循了这一偏好，并提供了 XML 数据。我提到这一点是因为 Web API 的一个常见问题是获取了不期望的数据格式。这通常是因为`Accept`头部意外地偏好某种格式，或者请求中完全缺少该头部。

## 理解 API 控制器的工作原理

通过访问`/api/web/3`URL，你将更深入地了解 API 控制器的工作原理。你将看到以下 JSON（如果你使用其他浏览器，则可能是等效的 XML）：

```
{"ReservationId":3,"ClientName":"Russell","Location":"Meeting Room 1"}
```

这次，Web API 控制器返回了`Reservation`对象的详细信息，其`ReservationId`值与所请求 URL 的最后一段相对应。URL 的格式以及 URL 段的使用应该让你想起第 15 章，我在其中解释了 MVC 框架路由的工作原理。

API 控制器有自己的路由配置，该配置与应用程序的其他部分完全分离。你可以通过查看`/App_Start/WebApiConfig.cs`文件来了解 Visual Studio 为新项目创建的默认配置，该文件如清单 27-9 所示。这是你在创建项目时勾选 Web API 复选框后，Visual Studio 添加到项目中的文件之一。

***清单 27-9***. `WebApiConfig.cs`文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Http;

namespace WebServices {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {

config.MapHttpAttributeRoutes();

config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

`WebApiConfig.cs`文件包含了用于 API 控制器的路由，但使用了与`RouteConfig.cs`文件中定义的常规 MVC 路由不同的类。Web API 功能是作为独立的 ASP.NET 功能实现的，并且可以在 MVC 框架之外使用，这意味着微软在`System.Web.Http`命名空间中复制了一些关键的 MVC 框架功能，以保持 MVC 和 Web API 功能的分离。（在编写 MVC 框架应用程序时，这似乎有些重复，但考虑到微软也试图通过 Web API 面向非 MVC 开发者，这样做是合理的。）Visual Studio 还会在`Global.asax`类的`Application_Start`方法中添加一个调用，以便将 Web API 路由添加到应用程序配置中，如清单 27-10 所示。

***清单 27-10***. `Global.asax`文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using System.Web.Security;
using System.Web.SessionState;
using System.Web.Http;

namespace WebServices {
    public class Global : HttpApplication {
        void Application_Start(object sender, EventArgs e) {
            AreaRegistration.RegisterAllAreas();
            GlobalConfiguration.Configure(WebApiConfig.Register);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

结果是应用程序有两组路由：一组用于 MVC 框架控制器，另一组用于 Web API 控制器。

## 理解 API 控制器动作选择

默认的 Web API 路由（你可以在清单 27-9 中看到）包含一个静态的`api`段，以及`controller`和`id`段变量，其中后者是可选的。与常规 MVC 路由的关键区别在于没有`action`段变量，这正是 API 控制器行为形成的地方。

当请求到达应用程序并匹配 Web API 路由时，动作由发起请求所使用的 HTTP 方法决定。当我通过浏览器请求`/api/reservation`来测试 API 控制器时，浏览器指定了`GET`方法。

`ApiController`类是 API 控制器的基类，它从路由中知道需要定位哪个控制器，并使用 HTTP 方法来查找合适的动作方法。

命名 API 控制器动作方法的惯例是，以该方法支持的 HTTP 动作名称作为前缀，并包含一些关于其操作的模型类型的引用。但这只是一个惯例，因为 Web API 会匹配任何名称中包含发起请求所使用的 HTTP 方法的动作方法。

例如，这意味着一个`GET`请求会导致在`GetAllReservations`和`GetReservation`之间进行选择，但像`DoGetReservation`或仅仅是`ThisIsTheGetAction`这样的方法名也会被匹配。

为了在两个动作方法之间做出决定，控制器会查看候选方法接受的参数，并使用路由变量来做出最佳匹配。当请求`/api/reservation`API 时，除了`controller`之外没有其他路由变量，因此选择了`GetAllReservations`方法，因为它没有参数。当请求`/api/reservation/3`URL 时，我为可选的`id`段变量提供了一个值，这使得`GetReservation`成为更匹配的选择，因为它接受一个`id`参数。

Web API 控制器中的其他动作使用其他 HTTP 方法：`POST`、`DELETE`和`PUT`。这是*表述性状态转移*（REST）风格 Web API 的基础，通常被称为*RESTful*服务，其中操作由 URL 和用于请求它的 HTTP 方法的组合来指定。

![image](img/sq.jpg) **注意** REST 是一种 API 风格，而非明确定义的规范，关于什么才真正构成 RESTful Web 服务存在分歧。一个争议点是，纯粹主义者认为返回 JSON 的 Web 服务不是 RESTful 的。就像任何关于架构模式的争论一样，争论的原因既随意又乏味。我尽量以务实的态度看待模式的应用，就我而言，JSON 服务也是 RESTful 的。

## 将 HTTP 方法映射到动作方法

我解释了`ApiController`基类如何使用 HTTP 方法来确定要定位的动作方法。这是一种不错的方法，但它确实意味着你最终会得到一些不自然的、与你可能在其他地方使用的约定不一致的方法名。例如，`PutReservation`方法可能更自然地命名为`UpdateReservation`。`UpdateReservation`不仅会使方法的目的更明显，而且可能允许控制器中的动作与仓库中的方法之间进行更直接的映射。



![image](img/sq.jpg) **提示** 你可能会想从 `ApiController` 派生你的仓储类，并将仓储方法直接作为 Web API 公开。我建议不要这样做，并强烈建议你创建一个单独的控制器，即使像我示例中创建的那样简单。在某个阶段，你希望通过 API 提供的方法与仓储的功能会逐渐分化，拥有一个独立的 API 控制器类将使管理变得更加容易。

`System.Web.Http` 命名空间包含一组特性，你可以用它们来指定某个操作应处理哪些 HTTP 方法。在清单 27-11 中，你可以看到我如何应用了其中两个特性，从而创建了一组更自然的方法名。

**清单 27-11.** 在 `WebController.cs` 文件中应用特性

```
using System.Collections.Generic;
using System.Web.Http;
using WebServices.Models;

namespace WebServices.Controllers {

public class WebController : ApiController {
        private ReservationRespository repo = ReservationRespository.Current;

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

你可以看到 MVC Framework 功能与 Web API 之间存在重复。我在清单 27-11 中使用的 `HttpPost` 和 `HttpPut` 特性，与我在第 19 章中使用的同名特性目的完全相同，但它们定义在 `System.Web.Http` 命名空间中，而非 `System.Web.Mvc`。除了命名空间不同，这些特性的工作方式相同，最终我得到了更有用的方法名，这些方法名仍然适用于 POST 和 PUT HTTP 方法。（当然，所有 HTTP 方法都有对应的特性，包括 GET、DELETE 等。）

## 使用 Knockout 构建单页应用程序

创建 Web API Web 服务的目的是重构示例应用程序，以便可以通过 Ajax 请求对应用程序数据执行操作，这些请求的 JSON 结果将用于更新浏览器中的 HTML。应用程序的整体功能保持不变，但我不会为客户端和服务器之间的每次交互生成完整的 HTML 文档。

向单页应用程序的转变给浏览器带来了更大的负担，因为我需要在客户端维护应用程序状态。我需要一个可以更新的数据模型、一系列可以执行以转换数据的逻辑操作，以及一组允许用户触发这些操作的 UI 元素。简而言之，我需要在浏览器中重新创建一个 MVC 模式的精简版本。

微软为单页应用程序采用的库是 Knockout，它创建了 MVC 模式（更准确地说，是我在第 3 章中描述的 MVVM 模式，它与 MVC 模式非常接近，我将它们视为同一事物）的 JavaScript 实现。在接下来的章节中，我将回到示例应用程序的 MVC Framework 部分，并应用 Knockout 库来创建一个简单的 SPA。

![image](img/sq.jpg) **注意** Knockout 的功能远比我这里演示的要多，我建议你更深入地探索这个库，看看它还能做什么。你可以在 [`knockoutjs.com`](http://knockoutjs.com) 上了解更多信息，或者阅读我的《Pro JavaScript for Web Apps》一书，该书由 Apress 出版。我喜欢 Knockout，但对于更复杂的应用程序，我更喜欢 AngularJS。它的学习曲线更陡峭，但投入是值得的。你可以在 [`angularjs.org`](http://angularjs.org) 上了解更多信息，或者阅读我的《Pro AngularJS》一书——正如你现在可能已经猜到的——该书也由 Apress 出版。

### 将 JavaScript 库添加到布局中

第一步是将 Knockout 和 jQuery 文件添加到布局中，以便它们在视图中可用。你可以在清单 27-12 中看到我添加的 script 元素。

**清单 27-12.** 将 Knockout JavaScript 文件添加到 `_Layout.cshtml` 文件中

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap.min.css" rel="stylesheet" />
    <script src="∼/Scripts/jquery-1.10.2.js"></script>
    <script src="∼/Scripts/knockout-3.0.0.js"></script>
    @RenderSection("Scripts")
</head>
<body>
    @RenderSection("Body")
</body>
</html>
```

我将使用 Knockout 创建 MVC 实现，并使用 jQuery 处理 Ajax 请求。

### 实现摘要部分

我要做的第一个重大更改是用一些内联的 Knockout 和 jQuery 代码替换摘要部分视图。你不必在单个文件中使用 Knockout，但我希望保留部分视图的完整性，以便你可以看到标准 MVC Framework 工作方式与 SPA 技术之间的区别。在清单 27-13 中，你可以看到我对 `Index.cstml` 视图文件所做的更改。

**清单 27-13.** 在 `Index.cshtml` 文件中使用 Knockout 和 jQuery 实现摘要部分

```
@using WebServices.Models
@{
    ViewBag.Title = "Reservations";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}

@section Scripts {
    <script>
        var model = {
            reservations: ko.observableArray()
        };

function sendAjaxRequest(httpMethod, callback, url) {
            $.ajax("/api/web" + (url ? "/" + url : ""), {
                type: httpMethod, success: callback
            });
        }

function getAllItems() {
            sendAjaxRequest("GET", function(data) {
                model.reservations.removeAll();
                for (var i = 0; i < data.length; i++) {
                    model.reservations.push(data[i]);
                }
            });
        }

function removeItem(item) {
            sendAjaxRequest("DELETE", function () {
                getAllItems();
            }, item.ReservationId);
        }

$(document).ready(function () {
            getAllItems();
            ko.applyBindings(model);
        });
    </script>
}
```



```html
<section class="body">
  <div id="summary" class="section panel panel-primary">
    <div class="panel-heading">预订摘要</div>
    <div class="panel-body">
      <table class="table table-striped table-condensed">
        <thead>
          <tr><th>ID</th><th>姓名</th><th>地点</th><th></th></tr>
        </thead>
        <tbody data-bind="foreach: model.reservations">
          <tr>
            <td data-bind="text: ReservationId"></td>
            <td data-bind="text: ClientName"></td>
            <td data-bind="text: Location"></td>
            <td>
              <button class="btn btn-xs btn-primary"
                      data-bind="click: removeItem">移除</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
  <div id="editor" class="section panel panel-primary">
    @Html.Partial("Editor", new Reservation())
  </div>
</section>
```

这里涉及的内容很多，因此我将逐一分解这些变更并进行说明。不过，这些变更的总体效果是：浏览器通过 Web API 控制器获取当前预订的详细信息。

![image](img/sq.jpg) **注意** 请注意，我已从清单 27-13 的 `Index` 视图中移除了 `@model` 表达式。我不再使用视图模型对象来生成视图内容，这意味着不再需要视图模型。控制器仍然从存储库中获取 `Reservation` 对象并将其传递给视图，但我将在本章后续部分修复这个问题。

## 定义 Ajax 函数

jQuery 对 Ajax 请求提供了出色的支持。为此，我定义了一个名为 `sendAjaxRequest` 的函数，用于定位 Web API 控制器上的方法，如下所示：

```
...
function sendAjaxRequest(httpMethod, callback, url) {
    $.ajax("/api/web" + (url ? "/" + url : ""), {
        type: httpMethod, success: callback
    });
}
...
```

`$.ajax` 函数提供了对 jQuery Ajax 功能的访问。其参数是您要请求的 URL 以及一个包含配置参数的对象。`sendAjaxRequest` 函数是对 jQuery 功能的封装，其参数包括：请求应使用的 HTTP 方法（这会影响控制器选择的动作方法）、Ajax 请求成功时将调用的回调函数，以及一个可选的 URL 后缀。以 `sendAjaxRequest` 函数为基础，我定义了获取所有可用数据和删除预订的函数，如下所示：

```
...
function getAllItems() {
    sendAjaxRequest("GET", function(data) {
        model.reservations.removeAll();
        for (var i = 0; i < data.length; i++) {
            model.reservations.push(data[i]);
        }
    });
}

function removeItem(item) {
    sendAjaxRequest("DELETE", function () {
        getAllItems();
    }, item.ReservationId);
}
...
```

`getAllItems` 函数定位 `GetAllReservations` 控制器动作方法，并从服务器检索所有预订。`removeItem` 函数定位 `DeleteReservation` 动作方法，并在删除后调用 `getAllItems` 函数刷新数据。

## 定义模型

支撑 Ajax 函数的是模型，我将其定义如下：

```
...
var model = {
    reservations: ko.observableArray()
};
...
```

Knockout 通过创建*可观察对象*来工作，它会监视这些对象的变化，并用于更新浏览器显示的 HTML。我的模型很简单，包含一个可观察数组，它类似于常规的 JavaScript 数组，但经过配置后，我所做的任何更改都会被 Knockout 检测到。您可以在 Ajax 函数中看到我如何使用模型，如下所示：

```
...
function getAllItems() {
    sendAjaxRequest("GET", function(data) {
        model.reservations.removeAll();
        for (var i = 0; i < data.length; i++) {
            model.reservations.push(data[i]);
        }
    });
}
...
```

我高亮显示的两个语句是我将数据从服务器获取到模型中的方式。我调用 `removeAll` 方法移除可观察数组中的任何现有数据，然后使用 `push` 方法遍历从服务器获取的结果，用新数据填充数组。

## 定义绑定

Knockout 通过*数据绑定*将数据模型中的更改应用到 HTML 元素。以下是 `Index` 视图中最重要的数据绑定：

```
...
<tbody data-bind="foreach: model.reservations" >
    <tr>
        <td data-bind="text: ReservationId" ></td>
        <td data-bind="text: ClientName" ></td>
        <td data-bind="text: Location" ></td>
        <td>
            <button class="btn btn-xs btn-primary"
                    data-bind="click: removeItem" >移除</button>
        </td>
    </tr>
</tbody>
...
```

Knockout 通过 `data-bind` 属性表达，并且有大量可用的绑定类型，我在视图中使用了其中三种。`data-bind` 属性的基本格式是：

```
data-bind="类型: 表达式"
```

列表中三种绑定的类型分别是 `foreach`、`text` 和 `click`。我选择这三种是因为它们代表了 Knockout 的不同使用方式。

前两种绑定，即 `foreach` 和 `text` 绑定，从数据模型生成 HTML 元素和内容。当 `foreach` 绑定应用于某个元素时，Knockout 会为表达式中的每个对象生成子元素，就像我在分部视图中使用的 Razor `@foreach` 一样。

`text` 绑定将表达式的值作为文本插入到它所应用的元素中。这意味着当我使用此绑定时，例如：

```
...
<td data-bind="text: ClientName"></td>
...
```

Knockout 会插入当前由 `foreach` 绑定处理的对象中 `ClientName` 属性的值，其效果与我之前使用的 Razor `@Model.ClientName` 表达式相同。

`click` 指令则不同：它为应用该指令的元素上的 `click` 事件设置事件处理程序。当然，您不必使用 Knockout 来设置事件，但 `click` 绑定与其他绑定集成在一起，并且当事件触发时，您指定要调用的函数会接收到应用绑定时由 `foreach` 绑定正在处理的数据对象。这就是 `removeItem` 函数能够定义一个接收 `Reservation` 对象（或其 JavaScript 表示形式）的参数的原因。

## 处理绑定

Knockout 绑定不会自动处理，这就是为什么我在 `script` 元素中包含了以下代码：

```
...
$(document).ready(function () {
    getAllItems();
    ko.applyBindings(model);
});
...
```

`$(document).ready` 调用是一种标准的 jQuery 技术，用于将函数的执行延迟到文档中的所有 HTML 元素被浏览器加载并处理之后。一旦完成，我调用 `getAllItems` 函数从服务器加载数据，然后调用 `ko.applyBindings` 函数使用数据模型处理 `data-bind` 属性。这最后一步将数据对象连接到 HTML 元素，生成所需的内容，并设置事件处理程序。

## 测试摘要绑定

您可能想知道，既然我基本上用等效的 Knockout 绑定替换了 Razor 表达式，为什么还要费这么大劲。这里有三个重要的区别，为了充分展示它们，我将使用浏览器的 F12 工具。



第一个区别是模型数据不再包含在发送到浏览器的 HTML 中。相反，一旦 HTML 被处理，浏览器就会向 Web API 控制器发出 Ajax 请求，并获取以 JSON 表示的预订列表。您可以通过启动应用程序并使用 F12 工具监视浏览器发出的请求来看到这一点（如第 26 章所述）。图 27-3 显示了结果。

![9781430265290_Fig27-03.jpg](img/9781430265290_Fig27-03.jpg)

图 27-3. 监控浏览器发起的连接

第二个区别是数据由浏览器处理，而不是在服务器端渲染视图时处理。要测试这一点，您可以编辑`getAllItems`函数，使其不发出 Ajax 请求或处理接收到的数据，如下所示：

```
...
function getAllItems() {
    return;
    sendAjaxRequest("GET", function(data) {
        model.reservations.removeAll();
        for (var i = 0; i < data.length; i++) {
            model.reservations.push(data[i]);
        }
    });
}
...
```

该函数将在发出 Ajax 请求之前返回，您可以通过重新启动应用程序来查看效果，如图 图 27-4 所示。这似乎显而易见，但这是 SPA 的一个重要特性：浏览器承担了更多工作，包括处理数据和生成 HTML 内容。

![9781430265290_Fig27-04.jpg](img/9781430265290_Fig27-04.jpg)

图 27-4. 演示数据由浏览器检索和处理

最后一个区别是数据绑定是*实时的*，这意味着数据模型中的更改会反映在`foreach`和`text`绑定生成的内容中。要测试这一点，请确保将`getAllItems`函数恢复到其工作状态并重新加载应用程序。一旦浏览器请求、接收并处理了数据，打开 F12 工具并切换到控制台部分。在控制台中输入以下命令并按回车键：

```
model.reservations.pop()
```

此表达式从模型中的数据对象数组中移除最后一项，一旦您输入命令，HTML 页面的布局将反映此更改，如图 图 27-5 所示。总体效果是，我将生成 HTML 的部分复杂性从服务器转移到了客户端。

![9781430265290_Fig27-05.jpg](img/9781430265290_Fig27-05.jpg)

图 27-5. 通过 JavaScript 控制台操作模型

## 改进删除功能

现在您已经了解了应用 Knockout 如何改变了客户端的性质，我将快速回顾并移除我在为应用程序定义 Ajax 方法时采用的一个捷径。`removeItem`函数编写得很糟糕：

```
...
function removeItem(item) {
    sendAjaxRequest("DELETE", function () {
        getAllItems();
    }, item.ReservationId);
}
...
```

我已经指出了问题所在：该函数向服务器发出了两个 Ajax 请求——第一个用于执行删除操作，第二个用于请求存储库的内容以更新数据模型。既然我已经演示了客户端维护自己的模型，并且实时绑定将模型更改反映在 HTML 中，我可以改进这个函数，如清单 27-14 所示。

***清单 27-14***.  改进 Index.cshtml 文件中的 RemoveItem 函数

```
...
function removeItem(item) {
    sendAjaxRequest("DELETE", function () {
        for (var i = 0; i < model.reservations().length; i++) {
            if (model.reservations()[i].ReservationId == item.ReservationId) {
                model.reservations.remove(model.reservations()[i]);
                break;
            }
        }
    }, item.ReservationId);
}
...
```

当对服务器的请求成功时，我从模型中移除相应的数据对象，这意味着不再需要第二个 Ajax 请求。

### 熟悉 Knockout 语法

使用 Knockout 可观察数组时存在一些语法怪癖，其中两个可以在清单 27-14 中看到。要从数组中获取一个项目，我必须将`model.reservations`视为一个函数，如下所示：

```
...
model.reservations() [i].ReservationId
...
```

当涉及到从数组中移除项目时，我使用了一个非标准 JavaScript 的函数：

```
...
model.reservations. remove (model.reservations()[i]);
...
```

Knockout 试图保持标准的 JavaScript 语法，但为了跟踪数据对象的更改，需要做出一些妥协，例如这些怪癖。当您刚开始使用 Knockout 时，它们可能会令人困惑，但您很快就会习惯。并且您会了解到，当您没有得到所需的效果时，可能的原因是标准 JavaScript 语法与 Knockout 可观察对象或数组所需的语法不匹配。您可以在 [`knockoutjs.com`](http://knockoutjs.com) 获取有关 Knockout API 的更多信息。

## 实现创建功能

下一步是使用 Knockout 替换编辑器分部视图。同样，我本可以更新分部视图以包含 Knockout 功能，但我选择将所有内容都包含在 `Index.cshtml` 文件中，如清单 27-15 所示。

***清单 27-15***.  在 Index.cshtml 文件中实现创建功能

```
@using WebServices.Models
@{
    ViewBag.Title = "Reservations";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}

@section Scripts {
    <script>
        var model = {
            reservations: ko.observableArray(),
            editor: {
                name: ko.observable(""),
                location: ko.observable("")
            }
        };

function sendAjaxRequest(httpMethod, callback, url, reqData) {
            $.ajax("/api/web" + (url ? "/" + url : ""), {
                type: httpMethod,
                success: callback,
                data: reqData
            });
        }

// ... 其他函数已省略以保持简洁 ...

function handleEditorClick() {
            sendAjaxRequest("POST", function (newItem) {
                model.reservations.push(newItem);
            }, null, {
                ClientName: model.editor.name,
                Location: model.editor.location
            });
        }

$(document).ready(function () {
            getAllItems();
            ko.applyBindings(model);
        });
    </script>
}

@section Body {
    <div id="summary" class="section panel panel-primary">
        <!-- 元素已省略以保持简洁 -->
    </div>
    <div id="editor" class="section panel panel-primary">
        <div class="panel-heading">
            创建预订
        </div>
        <div class="panel-body">
            <div class="form-group">
                <label>客户名称</label>
                <input class="form-control" data-bind="value: model.editor.name" />
            </div>
            <div class="form-group">
                <label>位置</label>
                <input class="form-control" data-bind="value: model.editor.location" />
            </div>
            <button class="btn btn-primary"
                data-bind="click: handleEditorClick">保存</button>
        </div>
    </div>
}
```



### 使用 Knockout 创建编辑器

为了创建编辑器，我以不同的方式使用了 Knockout，接下来我将逐步解释。

## 扩展模型

为了在仓库中创建新的 Reservation，我需要从用户那里收集两条信息：客户名称（对应 `ClientName` 属性）和位置（对应 `Location` 属性）。第一步是扩展模型，定义用于捕获这些值的变量，如下所示：

```
...
var model = {
    reservations: ko.observableArray(),
    editor: {
        name: ko.observable(""),
        location: ko.observable("")
    }
};
...
```

`ko.observable` 函数创建了一个可观察值，我将在本章后面依赖它。对这些值的更改将反映在使用 `name` 和 `location` 属性的任何绑定中。

## 实现输入元素

下一步是创建输入元素，用户将通过这些元素为新的模型属性提供值。我使用了 Knockout 的 `value` 绑定，它会设置元素的 `value` 属性，如下所示：

```
...
<input class="form-control" data-bind="value: model.editor.name" />
...
```

`value` 绑定确保用户输入到输入元素中的值将用于设置模型属性。

![image](img/sq.jpg) **提示** 注意，我不再需要 `form` 元素。我将使用 Ajax 请求在按钮点击时将数据值发送到服务器，这完全不依赖于浏览器对表单的标准支持。

## 创建事件处理器

我使用 `click` 绑定来处理输入元素下方按钮元素的点击事件，如下所示：

```
...
<button class="btn btn-primary" data-bind="click: handleEditorClick">保存</button>
...
```

该绑定指定当按钮被点击时应调用 `handleEditorClick` 函数，我在 `script` 元素中定义了此函数，如下所示：

```
...
function handleEditorClick() {
    sendAjaxRequest("POST", function (newItem) {
            model.reservations.push(newItem);
        }, null, {
            ClientName: model.editor.name,
            Location: model.editor.location
        });
}
...
```

事件处理器函数调用 `sendAjaxRequest` 函数。回调函数将从服务器返回的新创建的数据对象添加到模型中。我将包含新模型属性的对象发送给 `sendAjaxRequest` 函数，该函数已扩展，以便使用 `data` 选项属性将它们作为 Ajax 请求的一部分发送到服务器。

## 测试创建功能

您可以通过启动应用程序、在输入元素中输入名称和位置并点击“保存”按钮来查看 Knockout 创建功能的工作原理，如图 27-6 所示。

![9781430265290_Fig27-06.jpg](img/9781430265290_Fig27-06.jpg)

**图 27-6** 创建新预订

## 完成应用程序

现在您已经了解了如何应用 Knockout 和 Web API 创建单页应用程序，我将通过添加一些缺失的功能并消除一些怪癖来完成本章。

### 简化 Home 控制器

Home 控制器仍然设置了操作方法，用于操作仓库以检索和管理 `Reservation` 对象，尽管客户端显示的所有数据都是通过 Ajax 请求到 Web API 控制器获取的。在清单 27-16 中，您可以看到我如何更新控制器以移除已被 Web API 控制器替换的操作方法。我还更新了 `Index` 操作方法，使其不再传递视图模型对象。

**清单 27-16** 从 HomeController.cs 文件中移除数据选择

```
using System.Web.Mvc;
using WebServices.Models;

namespace WebServices.Controllers {

public class HomeController : Controller {

public ViewResult Index() {
            return View();
        }
    }
}
```

### 管理内容可见性

我要做的最后一项更改是管理 HTML 文档中元素的可见性，以便只显示摘要或编辑器。您可以在清单 27-17 中看到我是如何实现这一点的。

**清单 27-17** 在 Index.cshtml 文件中管理元素可见性

```
@using WebServices.Models
@{
    ViewBag.Title = "Reservations";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}

@section Scripts {
    <script>
        var model = {
            reservations: ko.observableArray(),
            editor: {
                name: ko.observable(""),
                location: ko.observable("")
            },
            displaySummary: ko.observable(true)
        };

function sendAjaxRequest(httpMethod, callback, url, reqData) {
            $.ajax("/api/web" + (url ? "/" + url : ""), {
                type: httpMethod,
                success: callback,
                data: reqData
            });
        }

function getAllItems() {
            sendAjaxRequest("GET", function(data) {
                model.reservations.removeAll();
                for (var i = 0; i < data.length; i++) {
                    model.reservations.push(data[i]);
                }
            });
        }

function removeItem(item) {
            sendAjaxRequest("DELETE", function () {
                for (var i = 0; i < model.reservations().length; i++) {
                    if (model.reservations()[i].ReservationId == item.ReservationId) {
                        model.reservations.remove(model.reservations()[i]);
                        break;
                    }
                }
            }, item.ReservationId);
        }

function handleCreateClick() {
            model.displaySummary(false);
        }

function handleEditorClick() {
            sendAjaxRequest("POST", function (newItem) {
                model.reservations.push(newItem);
                model.displaySummary(true);
            }, null, {
                ClientName: model.editor.name,
                Location: model.editor.location
            });
        }

$(document).ready(function () {
            getAllItems();
            ko.applyBindings(model);
        });
    </script>
}
```



```html
@section Body {
    <div id="summary" class="section panel panel-primary"
            data-bind="if: model.displaySummary">
        <div class="panel-heading">预订摘要</div>
        <div class="panel-body">
            <table class="table table-striped table-condensed">
                <thead>
                    <tr><th>ID</th><th>姓名</th><th>地点</th><th></th></tr>
                </thead>
                <tbody data-bind="foreach: model.reservations">
                    <tr>
                        <td data-bind="text: ReservationId"></td>
                        <td data-bind="text: ClientName"></td>
                        <td data-bind="text: Location"></td>
                        <td>
                            <button class="btn btn-xs btn-primary"
                                    data-bind="click: removeItem">移除</button>
                        </td>
                    </tr>
                </tbody>
            </table>
            <button class="btn btn-primary"
                data-bind="click: handleCreateClick">创建</button>
        </div>
    </div>
    <div id="editor" class="section panel panel-primary"
        data-bind="ifnot: model.displaySummary">
    <div class="panel-heading">
        创建预订
    </div>
    <div class="panel-body">
        <div class="form-group">
            <label>客户姓名</label>
            <input class="form-control" data-bind="value: model.editor.name" />
        </div>
        <div class="form-group">
            <label>地点</label>
            <input class="form-control" data-bind="value: model.editor.location" />
        </div>
        <button class="btn btn-primary"
            data-bind="click: handleEditorClick">保存</button>
    </div>
</div>
}
```

我在模型中添加了一个属性，用于指定是否显示摘要。我通过 `if` 和 `ifnot` 绑定来使用该属性，这两个绑定会根据其表达式在 DOM 中添加或移除元素。如果 `displaySummary` 属性为 `true`，则会显示数据摘要；如果为 `false`，则会显示编辑器。我做的最后修改是添加了一个“创建”按钮，该按钮会调用一个函数来更改 `displaySummary` 属性，并在处理新项目的回调函数中添加了一个操作，将其改回原值。你可以在图 27-7 中看到最终结果。

![9781430265290_Fig27-07.jpg](img/9781430265290_Fig27-07.jpg)

图 27-7. 使用最终应用程序添加预订

## 总结

在本章中，我向你展示了如何使用 Web API 和 Knockout 创建一个单页应用程序，该程序通过 RESTful Web 服务执行数据操作。虽然 Web API 不属于 MVC 框架的一部分，但它的建模方式与 MVC 的性质和结构非常相似，因此对 MVC 开发者来说并不陌生。正如我所演示的，Web API 控制器可以与常规的 MVC 控制器一起添加到应用程序中。

这就是我要教给你的关于 MVC 框架的全部内容。我从创建一个简单的应用程序开始，然后带你全面了解了框架中的不同组件，向你展示了如何配置、自定义或完全替换它们。我祝愿你在 MVC 框架项目中取得圆满成功，并且只希望你能像我享受写作过程一样享受阅读本书的乐趣。

## 索引

![images](img/square1.jpg)  A

Account 控制器

AccountController.cs 文件内容

LoginViewModel.cs 文件内容

操作过滤器

ActionExecutingContext 属性

CustomActionAttribute.cs 文件

效果

HomeController.cs 文件

IActionFilter 接口



OnActionExecuted 方法

OnActionExecuting 方法

Action 方法

C# 可选参数特性

参数

传递数据

重定向

选择

值提供程序和模型绑定器

Action 结果

DerivedController.cs 文件中的内置 RedirectResult 对象

内置类型

DerivedController.cs 文件中的控制器便捷方法

DerivedController.cs 文件中的 CustomRedirectResult 类

CustomRedirectResult.cs 文件

ExecuteResult 方法

AdminController.ChangeLoginName

AdminController.cs 文件

action 方法

内容

编辑 action 方法

处理 POST 请求的编辑 action 方法

AdminLayout.cshtml 文件

客户端验证

内容

ViewBag 消息

Ajax 函数

getAllItems 函数

sendAjaxRequest

ArgumentNullException

数组和集合

ASP.NET MVC 框架

架构

组件和设施

可扩展性

特性

*Glyphicons Halflings*

HTML 和 HTTP

现代 API

新特性

OSI

路由系统

服务器端事件处理代码

可测试性

*Visual Studio Express 2013 for Web*

Web 开发

敏捷方法论

.NET 开源

Node.js

Ruby on Rails

TDD

Web 标准和 REST

Web Forms

虚假的安全感，关注点分离

泄漏的抽象

对 HTML 的有限控制

低可测试性

页面生命周期

视图状态负担

Web Forms 技术栈

ASP.NET MVC 框架

Async 和 Await 关键字

异步方法

Async 和 Await 关键字

ContentLength 标头

GetPageLength

MyAsyncMethods

MyAsyncMethods.cs.

任务延续



属性路由

组合约束

启用与应用

路由约束

路由前缀

段变量

属性值

身份验证筛选器

与授权筛选器

检查

HomeController.cs 文件

HttpUnauthorizedResult

OnAuthentication 方法

最终质询请求

IAuthenticationFilter 接口

AuthenticationChallengeContext 类

GoogleAccountController.cs 文件

GoogleAuthAttribute.cs 文件

OnAuthenticationChallenge 方法

授权筛选器

与身份验证

AuthorizeCore 方法

内置

CustomAuthAttribute.cs 文件

自定义授权筛选器

IAuthorizationFilter 接口

![images](img/square1.jpg)  B

BDD。*参见* 行为驱动开发 (BDD)

BeginForm 方法

复杂重载，CreatePerson.cs 文件中的 BeginForm 方法

CreatePerson.cshtml 文件

重载

BeginRouteForm 辅助方法

行为驱动开发 (BDD)

Bootstrap CSS，_Layout.cshtml 文件

Bootstrap 包

断点

定义

Index 操作方法

浏览器链接

“用以下方式浏览”对话框窗口

多浏览器选择

刷新链接的浏览器

内置授权筛选器

AuthorizeAttribute 属性

保护操作方法

内置异常筛选器

自定义错误，Web.config 文件

HandleErrorAttribute

HandleErrorAttribute 筛选器，HomeController.cs 文件

HandleErrorInfo 模型对象，RangeError.cshtml 文件

HandleErrorInfo 属性

内置表单辅助方法

BeginForm 和 BeginRouteForm 方法

CreatePerson.cshtml 文件

表单元素

操作方法，HomeController.cs 文件

创建

HTML 表单

_Layout.cshtml 文件

Person.cs 模型

捆绑包

布局与视图

/Home/MakeBooking URL

_Layout.cshtml 文件



`MakeBooking.cshtml` 文件

`模型与控制器创建`

`Appointment.cs` 文件内容

`HomeController.cs` 文件

`MakeBooking` 方法

NuGet 包

`脚本和样式包`（*参见* 脚本和样式包）

`脚本和样式表加载`

![images](img/square1.jpg) C

`CanChangeLoginName` 方法

`通配段变量`

- 位于 `RouteConfig.cs` 文件中
- 匹配 URL

结账流程，SportsStore

- `操作方法`，`CartController.cs` 文件
- `Checkout.cshtml` 文件内容
- `立即结账` 按钮
- `DisplayName` 属性
- `效果`，`Display` 特性
- `生成标签`，属性名称
- `Index.cshtml` 文件
- `减少重复`，`Checkout.cshtml` 文件
- `配送详情表单`
- `ShippingDetails` 对象

子操作

- `操作方法`
- `创建`
- `Html.Action` 辅助方法
- `List.cshtml` 文件

客户端验证

- `特性`，`Appointment.cs` 文件
- HTML 特性
- `即时反馈`
- `导入 JavaScript 文件`
- NuGet 包
- `Web.config` 文件

代码优先

约束路由

- `自定义约束`
- HTTP 方法
- `正则表达式`
- `特定值`
- `类型和值约束`

控制器激活器

- `CustomControllerActivator.cs` 文件
- `IControllerActivator` 接口
- 位于 `Global.asax` 文件中
- `实例化`

控制器扩展性

- `操作方法`
- `内置操作调用器`
  - `操作方法选择`
  - `自定义操作方法选择器`
  - `自定义操作名称`
  - `处理未知操作`
- `内置控制器工厂`
  - `控制器激活器`
  - `DefaultControllerFactory`
  - `依赖解析器`
  - `命名空间`
- `自定义操作调用器`
  - `内容`，`ActionInvokerController.cs` 文件
  - `CustomActionInvoker.cs` 文件
  - `效果`
  - `IActionInvoker` 接口



自定义控制器工厂（*参见* 自定义控制器工厂）

`CustomerController.cs` 文件

`Product Controller.cs` 文件

`Result.cs` 文件

`Result.cshtml` 文件

专用控制器

异步控制器

异步方法，控制器

`Data.cshtml` 文件

`RemoteDataController.cs` 文件

`RemoteService.cs` 文件

无会话控制器

会话状态管理

起始 URL

控制器

管理员控制器

创建视图

创建，控制器类

`DerivedController.cs` 文件

`MyView.cshtml` 文件

`System.Web.Mvc.Controller`

创建，`IController`

`BasicController.cs` 文件

`Execute` 方法

`HttpContextBase` 对象

`RequestContext` 类

`System.Web.Mvc.IController` 接口

`CustomerController.cs` 文件

`HomeController.cs` 文件

命名空间

`additionalControllers/HomeController`

禁用回退命名空间

多条路由，解析控制

解析顺序，`RouteConfig.cs` 文件

生成输出

401 结果

404 结果

操作结果（*参见* 操作结果）

`BasicController.cs` 文件

`DerivedController.cs` 文件

HTML

HTTP 结果代码

传递数据，从操作方法到视图

`ProduceOutput` 方法

重定向（*参见* 重定向）

视图包（*参见* 视图包功能）

视图模型对象

CRUD 控制器

自定义约束

在 `RouteConfig.cs` 文件中

导航

Google Chrome 浏览器

Internet Explorer

`UserAgentConstraint.cs` 文件

自定义控制器工厂

`CustomControllerFactory.cs` 文件

回退控制器

`IControllerFactory` 接口

实例化控制器类

`ProductController` 类

注册

`RequestContext` 属性

自定义依赖解析器

内容

`GetAll` 方法

MVC 框架



重构，Home 控制器

RegisterServices 方法

TryGet 方法

自定义模型绑定器

AddressSummaryBinder.cs 文件

属性

注册

自定义段变量

操作方法参数

默认值

在 HomeController.cs 文件中

URL 模式，RouteConfig.cs 文件

自定义视图引擎

自定义 IView

内容，DebugDataView.cs

实现

HomeController.cs 文件

IViewEngine 接口

IView 接口

注册

Render 方法

ViewContext 属性

ViewDataDictionary 属性

ViewEngineResult 类

![images](img/square1.jpg) D

数据录入应用程序

操作方法

Bootstrap

CSS 样式表

默认起始 URL

领域模型

GuestResponse 对象

处理表单

高亮显示的验证错误

Html.BeginForm 辅助方法

HTML 辅助方法

HTTP POST 和 GET 请求

input-validation-error

模型绑定

NuGet

RSVP 表单

RsvpForm 视图

设置

强类型视图

样式，内容

Thanks 视图

验证

Visual Studio IntelliSense

Visual Studio 项目模板

WebMail 辅助方法

调试 MVC

应用程序状态，调试器窗口

调用堆栈窗口

局部变量窗口

断点（*参见* 断点）

控制器创建

数据值，代码编辑器

Index 操作方法

变量的值

值，Visual Studio 代码编辑器

ViewBag.Message 属性

DebuggingDemo

编辑并继续

错误修正

启用编辑链接

选项对话框

项目属性

添加内容的影响

停止调试

未处理的异常

异常帮助器



HomeController.cs 文件

ViewBag 调用

视图创建

添加样式，/Content/Site.css 文件

Index.cshtml 文件

Visual Studio 调试器

调试属性，Web.config 文件

调试配置

对话框，Web.config 文件

运行

DefaultModelBinder

绑定

数组

集合

属性

复杂类型绑定

操作方法，HomeController.cs 文件

CreatePerson 操作方法

CreatePerson.cshtml 文件内容

嵌套模型类，Person.cs 文件

区分区域性的解析

自定义前缀

操作方法，HomeController.cs 文件

AddressSummary.cs 文件内容

内容，DisplaySummary.cshtml 文件

CreatePerson.cshtml 文件

属性，AddressSummary 对象

数据匹配

易于绑定的 HTML

简单类型绑定

默认参数值，操作方法

错误处理，模型属性

可为空类型，操作方法参数

参数值，HomeController.cs 文件

请求，空值

值，id 参数

默认值

操作和控制器

在 RouteConfig.cs 文件中

匹配 URL

删除产品

依赖注入容器

应用程序

链式解析

构造函数参数值

定义

IEmailSender 接口

对象生命周期管理

PasswordResetHelper 对象

依赖注入 (DI)。*另请参阅* Ninject

部署，Windows Azure

Azure 平台

更改

调试设置

详细信息，Azure 服务

门户

预览部分，发布 Web 对话框

创建 Products 表

发布 Web 对话框

远程管理

架构命令，服务器资源管理器窗口

架构创建

设置

SportsStore 应用程序

表数据

脚本按钮



SQL 语句，添加数据

Web.config 文件

网站和数据库创建

配置

效果

mvc5sportsstore_db

SportsStore 应用程序

设计增强版 SportsStore 应用程序

DI。*参见* 依赖注入（DI）

磁盘文件路由

应用服务器

定义路由

路由评估

StaticContent.html 文件

领域模型

点表示法

![images](img/square1.jpg) E

编辑 .cshtml 文件

操作方法

内容

更新

验证消息

EditorForModel 辅助方法

EFProductRepository.cs 文件

元素可见性管理

EndForm 辅助方法

EssentialTools 项目

ASP.NET MVC Web 应用程序模板

控制器，HomeController

LinqValueCalculator.cs

Product.cs

ShoppingCart.cs

视图，Index

异常过滤器

操作，HomeController.cs 文件

内置

创建

ControllerContext 属性

ExceptionContext 属性

IExceptionFilter 接口

OnException 方法

RangeExceptionAttribute.cs 文件

默认异常处理响应

错误消息

RangeError.cshtml 视图文件

RangeErrorPage.html 文件

RangeExceptionAttribute.cs 文件

ViewResult 对象

外部辅助方法

C#扩展方法

自定义

子操作

@Html.<helper>

Index.cshtml 文件

CustomHelpers.cs 文件

属性，ViewContext 类

TagBuilder 类

TagBuilder.ToString 方法

ViewContext 属性

![images](img/square1.jpg) F

FakeMembersRepository

FastController

过滤器

操作过滤器（*参见* 操作过滤器）

身份验证过滤器（*参见* 身份验证过滤器）

授权，操作方法

授权过滤器（*参见* 授权过滤器）



授权属性，AdminController.cs 文件

内容，AccountController.cs 文件

内容，HomeController.cs 文件

控制器和操作方法

默认授权过滤器

效果，Authorize 过滤器

异常过滤器（*参见* 异常过滤器）

执行

多个过滤器，CustomerController.cs 文件

order 属性

Order 值

SimpleMessageAttribute.cs 文件

全局

CustomerController.cs 文件

效果

FilterConfig.cs 文件

Global.asax 文件

RegisterGlobalFilters

Login.cshtml 文件内容

重写

结果过滤器（*参见* 结果过滤器）

起始 URL 设置

类型

ActionFilterAttribute 类

MVC 框架

用户凭据，Web.config 文件

![images](img/square1.jpg)  G

GetControllerSessionBehavior

GetImage 操作方法

ImageTests.cs

ProductController.cs 文件

产品列表

GetPeople.cshtml 文件

Ajax 回调

支持 Ajax 的链接

内容

降级表单

向用户反馈

优雅的支持 Ajax 的链接

JSON 数据

单一数据操作方法

非侵入式 Ajax 表单

更新

发出异步请求前的用户

GET 请求方法

GetRouteData 方法

GetVirtualPath 方法

*Glyphicons Halflings*

Google Web Accelerator

图形用户界面 (GUI)

GuestResponse 对象

领域类

HTML 辅助方法

RsvpForm 方法

Thanks 视图

验证

GUI. *参见* 图形用户界面 (GUI)

![images](img/square1.jpg)  H

辅助方法

内置表单（*参见* 内置表单辅助方法）

内容，Index.cshtml 文件

自定义

外部

内联

CustomHelpers.cs 文件

数据值编码

Displaymessage 辅助方法，Index.cshtml 文件

编码



CustomHelpers.cs 文件

HtmlHelper 类

Razor，CustomHelpers.cs 文件

选择性编码内容

视图引擎

HomeController.cs 文件

输入元素，模型属性

CreatePerson.cshtml 文件

DataValue.First.Name

字符串参数

输入辅助方法

复选框辅助方法

CreatePerson.cshtml 文件

元素，基本输入辅助方法

HTML 辅助方法

选择元素

起始 URL 设置

字符串编码

String.Format 方法

强类型输入辅助方法

Home 控制器

操作方法

数据选择移除

HTML 辅助方法

Html.ValidationSummary

![images](img/square1.jpg) I

IgnoreRoute 方法

图片上传

数据库扩展

领域模型

产品图片

产品描述

ProductSummary.cshtml 文件

将图片保存到数据库

GetImage 操作方法

处理图片数据，AdminController.cs 文件

值，EFProductRepository.cs 文件

上传用户界面元素

enctype 属性

支持，Edit.cshtml 文件

入站 URL 匹配

Index.cshtml 文件

INetworkTransport 接口

内联辅助方法

更改内容，Index.cshtml 文件

创建，Index.cshtml 文件

ListArrayItems

标记，更改

集成测试

IProductRepository.cs 文件

IProductRespository.cs 文件

IValueProvider

![images](img/square1.jpg) J

JavaScript 对象表示法 (JSON)

操作方法

浏览器

控制器

描述

编码

![images](img/square1.jpg) K

Knockout，SPA

Ajax 函数（*参见* Ajax 函数）

与 jQuery

绑定

定义

处理

测试

创建功能

删除功能

事件处理程序



扩展模型

输入元素

JavaScript 库

模型定义

语法

测试创建功能

![images](img/square1.jpg) L

Lambda 表达式

扩展方法，委托

筛选表达式

筛选扩展方法

HomeController.cs 文件

替换委托定义

语言特性

匿名类型

程序集

异步方法（*参见* 异步方法）

自动实现的属性

AutoProperty

定义

名称

Product.cs 文件

转换为常规属性

自动类型推断

定义

扩展方法

定义

筛选

ShoppingCart 类

转换为接口

TotalPrices

HomeController

Lambda 表达式

LINQ（*参见* 语言集成查询）

对象和集合初始化器

集合和数组

构造

在 HomeController 中

结果

语言集成查询 (LINQ)

API

延迟执行

扩展方法

FindProducts 操作方法

OrderByDescending 方法

查询数据

布局

应用

创建

Razor 表达式

共享

视图起始文件

LINQ。*参见* 语言集成查询 (LINQ)

LiveReload

LocalDB 功能

松散耦合

![images](img/square1.jpg) M

移动端特定内容

显示模式

效果

jQuery Mobile 库

布局创建

jQuery Mobile

_Layout.Mobile.cshtml 文件

SportsStore 应用程序

视图

data-transition 属性

效果

FlexMenu.Mobile.html 文件

jQuery Mobile

List 操作方法

ProductSummary.Mobile.cshtml 文件



Razor foreach 表达式

移动端网页开发

browserstack.com

移动端专属内容

显示模式

jQuery Mobile 库

布局创建

视图

响应式设计（*参见* 响应式设计）

SportsStore 应用程序，平板电脑

模拟工具

模型绑定

ControllerActionInvoker

自定义

自定义模型绑定器（*参见* 自定义模型绑定器）

自定义值提供程序

DefaultModelBinder（*参见* DefaultModelBinder）

定义

演示

HomeController.cs 文件内容

IModelBinder 接口

_Layout.cshtml 文件内容

手动调用

内置 IValueProvider 实现

错误

HomeController.cs 文件

限制绑定器数据源

UpdateModel 方法

Person.cs 文件内容

RouteConfig.cs 文件内容

/Views/Home/Index.cshtml 文件内容

模型绑定，SportsStore

CartController 类

C# 类型

自定义模型绑定器

CartController.cs 文件

CartModelBinder 类，Global.asax.cs 文件

CartModelBinder.cs 文件内容

CartTests.cs 文件，SportsStore.UnitTests 项目

GetCart 方法

IModelBinder 接口

模型元数据

应用

伙伴类

控制编辑与可见性

数据值

显示模板

标签

模型类

脚手架

模型验证

Appointment.cs 文件内容

特性

内置验证特性

客户端验证

特性，Appointment.cs 文件

data-val-<name> 特性

HTML 特性

即时反馈

NuGet 包

服务器端验证

StringLength 验证特性

非侵入式

Web.config 文件

自定义属性验证特性

定义



错误

输入验证错误

“进行预订”按钮

复选框样式设置

显式验证，模型

HomeController.cs 文件

IsValid 属性

ModelState.IsValidField 属性

HomeController.cs 文件内容

布局创建

消息

Html.ValidationSummary 辅助方法

MakeBooking.cshtml 文件

模型级错误

ModelState.IsValidField 方法

验证摘要信息

ValidationSummary 方法

元数据

模型绑定器

MVC 客户端验证 *vs.* jQuery 验证

属性级验证消息

远程验证（*参见* 远程验证）

自验证模型

视图创建

Appointment 对象

Completed.cshtml 文件内容

MakeBooking.cshtml 文件

模型-视图架构

模型-视图-控制器 (MVC) 架构。*参见* ASP.NET MVC 框架

模型-视图-展示器 (MVP)

模型-视图-视图模型 (MVVM)

Moq

添加，单元测试

添加，Visual Studio 项目

行为，MinimumDiscountHelper 类

创建

定义，It 类

描述

IsInRange 方法

LinqValueCalculator.cs 文件

MinimumDiscountHelper 类

Object 属性

Returns 方法

Setup 方法

ShoppingCart 类，UnitTest2.cs 文件

特定值和异常

MVC 应用程序

ASP.NET MVC 项目

控制器

空项目模板

PartyInvites

路由系统

解决方案资源管理器

模板

数据输入应用程序（*参见* 数据输入应用程序）

Visual Studio

网页

动态输出

视图方法

MVC 框架路由系统

区域

控制器歧义问题

创建

链接生成

填充

使用特性

绕过



自定义，路由系统（*参见* 路由系统自定义）

磁盘文件（*参见* 磁盘文件路由）

优化包

传出 URL（*参见* 传出 URL）

简化路由

单元测试项目

URL 模式

简洁且人性化

GET 和 POST 请求

MVC 模式

AdminController.ChangeLoginName

与依赖注入

应用程序

ASP.NET 实现

打破并声明依赖关系

ChangeLoginName 方法

控制器

依赖注入

领域模型

FakeMembersRepository

虚构应用程序

集成测试

IUserRepository 接口

模型

模型-视图架构

MVP

MVVM

MyEmailSender

PasswordResetHelper

智能 UI 应用程序

软件架构模式

TDD 与红-绿-重构工作流

测试驱动开发（TDD）

测试夹具

三层架构

单元测试

视图

视觉反馈

Web 应用程序

MVC 项目

浏览器链接（*参见* 浏览器链接）

调试 MVC（*参见* 调试 MVC）

Visual Studio MVC 项目（*参见* Visual Studio MVC 项目）

MVC 非侵入式 Ajax

描述

同步表单视图

非侵入式 Ajax

MVP。*参见* 模型-视图-展示器（MVP）

MVVM。*参见* 模型-视图-视图模型（MVVM）

MyEmailSender

![images](img/square1.jpg) N

命名空间

导航控件

类别列表生成

字母顺序

菜单方法，NavController.cs 文件

类别导航菜单

创建，控制器

菜单操作方法，NavController.cs 文件

输出，菜单操作方法

RenderAction 调用，_Layout.cshtml 文件

筛选产品列表

Can_Paginate 测试

Can_Send_Pagination_View_Model 测试

类别筛选功能

类别支持，List 操作方法



当前类别

ProductsListView.cs 文件

用于筛选的查询字符串

高亮显示

列表操作方法

菜单操作方法

页面计数

选定的类别

视图包功能，NavController.cs 文件

购物车（*参见* 购物车）

URL 方案

ASP.NET 路由系统

分页链接，List.cshtml 文件

RouteConfig.cs 文件

路由摘要

视图创建

Ninject

Bind 方法

计算器类，HomeController.cs 文件

依赖链

C# 接口

条件绑定

构造函数，LinqValueCalculator.cs 文件

构造函数参数，WithConstructorArgument 方法

自定义依赖解析器（*参见* 自定义依赖解析器）

依赖注入（DI）

功能特性

功能，Index 操作方法

Get 方法

HomeController.cs 文件

接口，ShoppingCart.cs 文件

IValueCalculator.cs 文件

内核

LinqValueCalculator.cs 文件

请求作用域，NinjectDependencyResolver.cs 文件

System.Diagnostics.Debug 类

紧耦合类

To 方法

Visual Studio 项目

WithPropertyValue 方法

Node.js

NUnit

安排/执行/断言（A/A/A）模式

内容，MinumumDiscountHelper.cs 文件

创建，项目

getTestObject 方法

IDiscountHelper 接口

实现

添加引用，MVC 项目

剩余测试，UnitTest1.cs 文件

运行与失败

静态 Assert 方法

测试与修复，代码

UnitTest1.cs 文件

![images](img/square1.jpg) O

OnActionExecuted 方法

操作过滤器，HomeController.cs 文件

上下文属性

性能测量

ProFileActionAttribute.cs 文件

开源促进会（OSI）

可选的 URL 段

定义

在 HomeController.cs 文件中

在 RouteConfig.cs 文件中

匹配 URL



关注点分离

订单处理器

应用程序设置，Web.config 文件

EmailOrderProcessor.cs 文件内容

EmailSettings 对象

IOrderProcessor.cs 文件内容

ninject 绑定，IOrderProcessor

Ninject WithConstructorArgument 方法

OSI。*参见* 开源促进会 (OSI)

出站 URL

完全限定 URL，链接

生成

ActionName.cshtml 文件

Html.ActionLink 辅助方法

在操作方法中

特定路由

HTML 属性

传递值

路由，RouteConfig.cs 文件

段变量

路由系统

ActionLink 方法

点击链接

匹配路由，条件

RouteConfig.cs 文件

定位控制器

ActionName.cshtml 文件

不同控制器

![images](img/square1.jpg) P

分页

添加，视图模型

描述

显示，页面链接

HTML 辅助方法

页面链接显示

支持，List 操作方法

UnitTest1.cs 文件，SportsStore.UnitTests 项目

URL

视图模型数据

分部视图

创建

List.cshtml 文件

强类型

PasswordResetHelper 类

PeopleController.cs 文件

操作方法

内容

JSON 编码

返回 JSON 数据

PersonController.cs 文件

Post/Redirect/Get 模式

POST 请求方法

ProductController

Product.cs 文件

自动实现的属性

自动属性转换为常规属性

定义

模型元数据

验证特性

详细属性定义

![images](img/square1.jpg) Q

查询语法

![images](img/square1.jpg) R

Razor。*另请参阅* Razor 视图引擎

操作方法和视图

数组和集合

ASP.NET MVC Web 应用程序

条件语句



内容，Index.cshtml 文件

控制器

已定义，模型

插入，数据值

布局（*参见* 布局）

@model Razor.Models.Product

命名空间

设置，属性值

Razor 视图引擎

内容，HomeController.cs 文件

动态内容

子操作（*参见* 子操作）

布局节

可选节

分部视图（*参见* 分部视图）

测试，节

Execute 方法

生成的 C# 类

Index 操作方法，Home 控制器

Index.cshtml 文件

视图搜索位置

操作方法，HomeController.cs 文件

自定义位置

CustomLocationViewEngine.cs 文件

Index 视图

属性

注册，Global.asax 文件

/Views/Common/List.cshtml 文件

Write 和 WriteLiteral 方法

红-绿-重构

重定向

错误与 HTTP 状态码

向浏览器发送 HTTP 状态码

重定向到操作方法

重定向到文本 URL

ExampleController.cs 文件

RedirectResult 类

重定向到路由系统 URL

回归测试

ReleaseController 方法

远程验证

操作方法

操作方法，HomeController.cs 文件

Ajax 请求

Appointment.cs 文件

DateTime 对象

Json 方法

JsonRequestBehavior.AllowGet 值

表述性状态转移 (REST)

请求数据

访问方式

上下文对象

操作方法，信息

操作方法参数

与属性

默认参数值

可选参数与必需参数

值提供程序与模型绑定器

响应式设计

控制器选择视图

Html.Action 方法

_Layout.cshtml 文件，水平按钮

菜单操作方法，NavController.cs 文件

Menu.cshtml 布局

MenuHorizontal.cshtml 文件

修订后的产品列表，小屏幕



定义

页眉

Bootstrap

品牌化

_Layout.cshtml 文件

移动优先 *vs.* 桌面优先

修改后的 SportsStore 页眉，在 iPhone 模拟器上

summary.cshtml 文件

visible-xs 和 hidden-xs 类

局限性

产品列表

div 元素

网格，产品布局

hidden-* 和 visible-* 类

_Layout.cshtml 文件

RenderBody 方法

SportsStore 应用程序，智能手机

视图重复消除

条件属性

FlexMenu.cshtml 文件

局部变量

菜单操作，NavController.cs 文件

空值

Razor 视图

ViewContext 属性

wrapperClasses 变量

REST。*参见* 表述性状态转移 (REST)

结果过滤器

actionFilterAttribute 类

ActionFilterAttribute.cs 文件

效果

HomeController.cs 文件

IResultFilter 接口

ProFileAll 过滤器

ProFileResultAttribute.cs 文件

无属性

路由前缀

路由。*另请参阅* 约束路由

Application_Start 方法

约束类

默认内容

Global.asax.cs 文件

RouteConfig.cs 文件

定义

导航到 /Admin/Index

注册

路由系统自定义

自定义 RouteBase 实现

自定义路由处理程序

CustomRouteHandler.cs 文件

IRouteHandler 接口

RouteConfig.cs 文件

传入 URL

传出 URL

RsvpForm 操作方法

Home 控制器

HTTP GET 和 POST 请求

![images](img/square1.jpg)  S

脚本和样式包

BundleConfig.cs 文件

Global.asax 文件

JavaScript 和 CSS 文件

_Layout.cshtml 文件

命名空间，Web.config 文件

NuGet 包

RegisterBundles 方法

Scripts.Render 方法

静态 RegisterBundles 方法



Styles.Render 方法

脚本和样式表加载

安全性

账户控制器（*参见* 账户控制器）

身份验证提供程序

Authenticate 方法

FormsAuthentication 类

FormsAuthProvider.cs 文件

IAuthProvider.cs 文件内容

NinjectDependencyResolver.cs 文件

SetAuthCookie 方法

筛选器

授权属性，AdminController.cs 文件

默认授权筛选器

定义

授权筛选器的作用

图片上传（*参见* 图片上传）

策略

表单身份验证，Web.config 文件

loginUrl 属性

用户名和密码，Web.config 文件

Web.config 文件

视图

_AdminLayout.cshtml 布局

AdminSecurityTests.cs

客户端数据验证

FormsAuthentication.Authenticate 方法

Html.ValidationSummary

Login.cshtml 文件内容

登录视图

Selenium RC

自验证模型

Appointment.cs 文件

作用

IValidatableObject 接口

SessionStateBehavior 枚举

Setter 注入

共享布局

购物车

添加到购物车按钮

BeginForm 辅助方法

Html.BeginForm 辅助方法

Product Summary.cshtml 文件视图

购物车控制器

AddToCart 和 RemoveFromCart 方法

CartController.cs 文件内容

GetCart 方法

会话状态对象

类

内容

添加到购物车按钮

CartIndexViewModel.cs 文件

继续购物按钮

Index 操作方法，CartController.cs 文件

Index.cshtml 文件

购物车摘要

定义

Cart 和 CartLine 类，Cart.cs 文件

CartTests.cs

购物车内容

产品

数量，CartLine

RemoveLine 方法

流程

单页应用程序 (SPA)

优势

控制器



定义

Knockout（*参见* Knockout, SPA）

布局与视图

Editor.cshtml

Index.cshtml 文件内容

_Layout.cshtml 文件内容

summary.cshtml 文件

模型

Reservation.cs 文件内容

ReservationRespository.cs 文件内容

MVC 与 Web API 参考

NuGet 包

启动位置与

开始调试

测试示例应用程序

WebServices 属性

智能 UI 模式

SPA。*参见* 单页应用程序 (SPA)

SportsStore。*另请参阅*，SportsStore 应用程序

购物车控制器完成

CartController.cs 文件

结账方法

空购物车/无效详情

ModelState 属性

测试方法

有效性，配送详情

客户端验证

确认消息

CRUD 控制器

删除产品

编辑操作方法

编辑与列表页面

编辑产品

编辑视图

列表视图

移动端（*参见* 移动 Web 开发）

模型绑定（*参见* 模型绑定, SportsStore）

模型验证

新布局

新产品

POST 请求

产品目录

产品仓库

从购物车中移除商品

Html.HiddenFor 辅助方法

移除按钮，Index.cshtml 文件

移除按钮

提交订单

结账流程

领域模型

订单处理器

摘要页面

Completed.cshtml 文件

感谢页面

摘要屏幕

CartController.cs 文件

Html.Action 辅助方法

分部视图，_Layout.cshtml 文件

summary.cshtml 文件

验证错误

Checkout.cshtml 文件

ErrorStyles.css 文件

link 元素，_Layout.cshtml 文件

验证消息

SportsStore 应用程序

添加，分页（*参见* 分页）

基本应用程序功能



Bootstrap 包

Bootstrap 样式与布局

调试

默认路由，`RouteConfig.cs` 文件

定义，`Product` 类

设计目标

开发，ASP.NET MVC 框架

编辑，`_Layout.cshtml` 文件

编辑，`List.cshtml` 文件

错误页面

安装，工具包

`IProductsRepository.cs`

`NinjectDependencyResolver.cs` 文件

`NinjectWebCommon.cs` 文件

分部视图创建

准备，数据库

添加数据

添加新表

效果，SQL 语句

Entity Framework

Entity Framework 上下文

`IproductRepository`

LocalDB 功能

MVC 框架开发流程

产品仓库

选择数据源

服务器资源管理器窗口

设置 SportsStore 数据库

SQL 语句，创建表

`ProductController.cs`

添加操作方法

初始内容

所需项目依赖项

解决方案资源管理器窗口

`Views/Product/List.cshtml` 视图

Visual Studio 解决方案与项目

静态 URL 段

别名

与默认值，`RouteConfig.cs` 文件

混合段，`RouteConfig.cs` 文件

`RouteConfig.cs` 文件

字符串编码，辅助方法

`System.Web.Mvc.Controller` 类

![images](img/square1.jpg) T

TDD。*参见* 测试驱动开发 (TDD)

`TempData` 消息

模板化辅助方法

内置模板

复杂属性

`CreatePerson.cshtml` 文件

自定义编辑器模板

`Editor` 和 `EditorFor`

泛型模板

`HomeController.cs` 文件

HTML

标签与显示元素

模型元数据 (*参见* 模型元数据)

MVC 模板化 HTML

`Person.cs` 文件

摘要

全模型模板化辅助方法

测试驱动开发 (TDD)

`TestingDemo`

三层架构

`TotalPrices`

`TryUpdateModel` 方法



类型与值约束

位于 RouteConfig.cs 文件中

路由约束类

![images](img/square1.jpg) U

统一资源定位符 (URL)。*另请参阅* URL 与 Ajax 辅助方法；URL 路由

默认启动项目

HomeController 的 Index 方法

Html.ActionLink

单元测试，Visual Studio。*参见* NUnit

非侵入式 Ajax 表单

AjaxOptions 对象

Controller

GetPeople.cshtml 文件

UpdateModel 方法

URL。*参见* 统一资源定位符 (URL)

URL 与 Ajax 辅助方法

创建 Ajax 链接

CSS 样式

优雅降级

JSON (*参见* JavaScript 对象表示法 (JSON))

链接与 URL

MVC 非侵入式 Ajax (*参见* MVC 非侵入式 Ajax)

NuGet 包

peopleController.cs 文件

摘要

非侵入式 Ajax 表单 (*参见* 非侵入式 Ajax 表单)

操作前的用户

操作中向用户提供反馈

使用 Ajax 回调

URL 路由

属性路由 (*参见* 属性路由)

控制器 (*参见* 控制器)

自定义段变量 (*参见* 自定义段变量)

默认值

可选 URL 段 (*参见* 可选 URL 段)

模式

行为

匹配 URL

段

段变量

URL 模式/方案

路由 (*参见* 路由)

设置起始 URL

静态 URL 段

![images](img/square1.jpg) V

可变长度路由

View Bag 功能

ExampleController.cs 文件

读取数据，Index.cshtml 文件

ViewResult.ViewBag 属性

视图引擎

自定义视图引擎 (*参见* 自定义视图引擎)

Razor 视图引擎 (*参见* Razor 视图引擎)

测试

清除方法，Global.asax 文件

DebugData 视图

请求不支持的视图

视图模型对象

Assert.IsInstanceOfType 方法

ExampleController.cs 文件

Index.cshtml 文件

强类型视图

Visual Studio MVC 项目

约定

控制器类

布局

视图

创建

默认内容，空项目与 MVC 模板

空项目选项

项目项摘要

NuGet 包

项目类型，文件夹与程序集选择

MVC 约定

约定优于配置

脚本文件夹

Visual Studio 测试

![images](img/square1.jpg) W, X, Y, Z

WatiN

Web API

操作选择

特性

创建

创建

Global.asax 文件

映射 HTTP 方法

测试

Google Chrome 浏览器

HTTP Accept 标头

JSON 数据

WebApiConfig.cs 文件内容

WebMail 辅助方法

Web 标准

工作线程池
