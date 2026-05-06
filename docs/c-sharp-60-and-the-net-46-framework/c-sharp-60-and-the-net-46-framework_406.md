# 创建视图

检查此视图中的代码，你会看到另外两个 HTML 辅助方法：`Html.LabelFor()` 和 `Html.EditorFor()`。`EditorFor()` HTML 辅助方法会根据 lambda 表达式中引用的属性的数据类型创建一个输入字段。例如，下面这一行：

```
@Html.EditorFor(model => model.Make, new { htmlAttributes = new { @class = "form-control" } })
```

会生成以下内容：

```
<input name="Make" class="form-control text-box single-line" id="Make" type="text" value="" data-val-length-max="50" data-val-length="The field Make must be a string with a maximum length of 50." data-val="true">
```

在继续之前，我们先分析一下。HTML 元素的 `name` 和 `id` 来自属性的名称，`type` 来自属性的数据类型，而 class 赋值则来自 HTML 辅助方法以及通过辅助方法添加的额外 HTML 属性的组合。控件的 `value` 被设置为属性的值。在这种情况下，由于是 `Inventory` 的新实例，该值被设置为空字符串。

`LabelFor` 辅助方法会创建一个 `Label` 控件。例如，分析下面这一行：

```
@Html.LabelFor(model => model.Make, htmlAttributes: new { @class = "control-label col-md-2" })
```

这会生成以下标记，包括自动添加的 `for` 属性（使用属性名称）：

```
<label class="control-label col-md-2" for="Make">Make</label>
```

## `BeginForm()` HTML 辅助方法

`BeginForm()` HTML 辅助方法会在 HTML 输出中创建一个 `<form>` 标签。默认情况下，表单的 action 属性是当前 URL，表单的 method 属性是 `post`（每个属性都可以通过 `BeginForm()` 方法的不同重载进行自定义）。Razor 中的 `using` 块会将开始和结束花括号之间的所有内容封装在开始和结束 HTML 标签之间。例如，如果你在视图中输入以下 Razor 块：

```
@using (Html.BeginForm()) {
  <input name="foo" id="foo" type="text"/>
}
```

它会在 HTML 中创建一个 form 标签，其 action 设置为与将用户带到此视图的 URL 相同的 URL。例如，如果 `HttpGet` 请求的 URL 是 `Inventory`/`Create`，那么 `Html.BeginForm()` 辅助方法会生成以下标记：

```
<form action="/Inventory/Create" method="post">
  <input name="foo" id="foo" type="text"/>
</form>
```

## 防伪令牌

如果你还记得，`[ValidateAntiForgeryToken]` 属性被添加到了所有 `HttpPost` 版本的操作方法中。此属性会检查作为表单值一部分提交的防伪令牌，因此你需要在 `BeginForm()` Razor 代码块中添加一个防伪令牌。用于此目的的 HTML 辅助方法恰如其名，叫做 `AntiForgeryToken()`，它已经被添加到了需要它的脚手架表单中。如果你需要自己将其添加到表单块中，语法很简单。



`@Html.AntiForgeryToken()`

## 使用 Bootstrap 更新视图

首先，删除 `Create.cshtml` 中的 `<h2>Create</h2>` 和 `<h4>Inventory</h4>` 行，并在顶部用以下内容替换：

```
<div class="well well-sm"><h1>Add Inventory</h1></div>
```

接下来，更新 Create 按钮以包含加号图标，如下所示：

```
<button type="submit" class="btn btn-default">
  <span class="glyphicon glyphicon-plus"></span>&nbsp;Create
</button>
```

最后的更改是将“返回列表”链接移到 Create 按钮旁边（而不是像脚手架生成的那样放在下方的 `<div>` 中），并使用列表 GlyphIcon。更新后的标记如下所示：

```
&nbsp;|&nbsp;
<a href="@Url.Action("Index")">
  <span class="glyphicon glyphicon-list"></span>&nbsp;Back to list
</a>
```

`<div>` 部分的完整标记如下所示：

```
<div class="form-group">
  <div class="col-md-offset-2 col-md-10">
    <button type="submit" class="btn btn-default">
      <span class="glyphicon glyphicon-plus"></span>&nbsp;Create
    </button>
    &nbsp;|&nbsp;
    <a href="@Url.Action("Index")"><span class="glyphicon glyphicon-list"></span>&nbsp;Back to list</a>
    </div>
</div>
```

图 34-22 展示了视图的最终效果。

![9781484213339_Fig34-22.jpg](img/image02085.jpeg)

图 34-22. 添加库存视图

## 删除视图

脚手架生成的 Delete 视图显示了 Timestamp 字段，这对用户来说毫无意义（并且可能造成混淆）。删除 Timestamp 字段的 `<dt>` 和 `<dd>` 标签（稍后您将把 Timestamp 字段作为隐藏值添加回来）。

### 隐藏值

除了 `CarId` 值之外，`InventoryRepo` 对象上的 `Delete()`/`DeleteAsync()` 方法还需要将 `Timestamp` 值与 `CarId` 一起发送，或者发送一个填充了 `CarId` 和 `TimeStamp` 字段的 `Inventory` 对象。URL 设置为发送 `CarId`（例如，`/Inventory/Delete/46`），但发送这些值的最佳方式是通过 HTTP 请求体中的表单值，而不是 URL 中的查询字符串值。

为此，您将在 `BeginForm()` Razor 块内使用另一个 HTML 辅助方法：`HiddenFor()` 辅助方法。这会为 lambda 表达式中引用的属性创建一个隐藏的表单值。添加隐藏的表单值（在 `BeginForm()` Razor 块内），如下所示：

```
@Html.HiddenFor(x => x.CarId)
@Html.HiddenFor(x => x.Timestamp)
```

这将生成以下 HTML：

```
<input name="CarId" id="CarId" type="hidden" value="46" data-val-required="The CarId field is required." data-val-number="The field CarId must be a number." data-val="true">
<input name="Timestamp" id="Timestamp" type="hidden" value="AAAAAAABAdE=">
```

### 验证摘要

尽管我还没有介绍验证，但请在 `BeginForm()` Razor 块内添加另一个 HTML 辅助方法 `ValidationSummary()`。

```
@Html.ValidationSummary(true, "", new { @class = "text-danger" })
```

### 使用 Bootstrap 更新视图

首先，删除 `<h2>Delete</h2>` 和 `<h4>Inventory</h4>` 行，并在顶部用以下内容替换：

```
<div class="well well-sm"><h1>Delete</h1></div>
```

接下来，更新 Delete 按钮以包含垃圾桶图标，如下所示：

```
<button type="submit" class="btn btn-default">
  <span class="glyphicon glyphicon-trash"></span>&nbsp;Delete
</button>
```

最后的更改是更新“返回列表”链接以使用列表 GlyphIcon。更新后的标记如下所示：

```
&nbsp;|&nbsp;
<a href="@Url.Action("Index")">
  <span class="glyphicon glyphicon-list"></span>&nbsp;Back to list
</a>
```

`<div>` 部分的完整标记如下所示：

```
<div class="form-actions no-color">
    <button type="submit" class="btn btn-default">
      <span class="glyphicon glyphicon-trash"></span>&nbsp;Delete
    </button>
    &nbsp;|&nbsp;
    <a href="@Url.Action("Index")"><span class="glyphicon glyphicon-list"></span>&nbsp;Back to list</a>
</div>
```

图 34-23 展示了更新后的视图。

![9781484213339_Fig34-23.jpg](img/image02086.jpeg)

图 34-23. 更新后的删除视图

## 编辑视图

脚手架生成的 `Edit.cshtml` 视图显示了 Timestamp 字段，这对用户来说毫无意义（并且可能造成混淆）。删除 Timestamp 字段的 `<div class="form-group">`，并在 `HiddenFor(model => model.CarId)` 行之后立即添加一个 `HiddenFor()`，如下所示：

```
@Html.HiddenFor(model => model.Timestamp)
```

### 使用 Bootstrap 更新视图

首先，删除 `<h2>Edit</h2>` 和 `<h4>Inventory</h4>` 行，并在顶部用以下内容替换：

```
<div class="well well-sm"><h1>Edit</h1></div>
```

接下来，更新 Save 按钮以包含保存图标，如下所示：

```
<button type="submit" class="btn btn-default">
  <span class="glyphicon glyphicon-save"></span>&nbsp;Save
</button>
```

最后的更改是更新“返回列表”链接以使用列表 GlyphIcon，并将其移到 Save 按钮旁边。更新后的标记如下所示：

```
&nbsp;|&nbsp;
<a href="@Url.Action("Index")">
  <span class="glyphicon glyphicon-list"></span>&nbsp;Back to list
</a>
```

`<div>` 部分的完整标记如下所示：

```
<div class="form-group">
  <div class="col-md-offset-2 col-md-10">
    <button type="submit" class="btn btn-default">
      <span class="glyphicon glyphicon-save"></span>&nbsp;Save
    </button>
    &nbsp;|&nbsp;
    <a href="@Url.Action("Index")"><span class="glyphicon glyphicon-list"></span>&nbsp;Back to list</a>
    </div>
</div>
```

图 34-24 展示了最终的 UI。

![9781484213339_Fig34-24.jpg](img/image02087.jpeg)

图 34-24. 编辑视图

## 验证

MVC 应用程序有两层验证：服务器端和客户端。您在本章前面已经看到了服务器端验证，当时您除了模型绑定失败（由于数据类型转换、数据注释失败或其他原因）产生的错误之外，还向 `ModelState` 添加了错误。客户端检查通过 JavaScript 进行，您很快就会看到。

### 显示错误

`ModelState` 错误通过 HTML 辅助方法 `ValidationMessageFor()` 和 `ValidationSummary()` 显示在 UI 中。`ValidationSummary()` 将显示未附加到属性的 `ModelState` 错误以及属性错误（只要 `ExcludePropertyErrors` 设置为 `false`）。通常，您会将属性错误与属性一起显示，并仅在 `ValidationSummary()` 中显示非特定于属性的错误。例如，以下行（在 `Create`、`Update` 和 `Delete` 视图中）将以红色字体显示所有模型错误，而不显示任何属性错误：

```
@Html.ValidationSummary(true, "", new { @class = "text-danger" })
```

要显示单个属性错误，请在视图页面中特定属性旁边使用 `ValidationMessageFor()` 辅助方法，如下所示：

```
@Html.ValidationMessageFor(model => model.Make, "", new { @class = "text-danger" })
```

这将生成以下标记：

```
<span class="field-validation-valid text-danger" data-valmsg-replace="true" data-valmsg-for="Make"></span>
```

要查看实际效果，您首先必须禁用客户端验证，该验证作为默认脚手架的一部分已添加到页面中。为此，请打开 `Create.cshtml` 并注释掉代码末尾的 jQuery 验证捆绑包渲染。

```
@section Scripts {
    @*@Scripts.Render("~/bundles/jqueryval")*@
}
```

接下来，打开 `InventoryController.cs` 并将 `Create` HttpPost 操作方法的第一部分更新为以下内容：

```
if (!ModelState.IsValid) {
  ModelState.AddModelError(string.
```



```csharp
Empty, "数据发生错误，请检查所有值后重试。"); return View(inventory);
```

现在运行项目，导航到 Inventory ![image](img/image01665.jpeg) 的 Create 页面，并在 `Make` 字段中输入超过 50 个字符的内容。点击 Save 时，表单值会被回传到 `Create` 方法。模型在模型绑定时进行验证，由于 `Make` 属性带有 `[StringLength(50)]` 特性，验证会失败。结果应类似于图 34-25。

![9781484213339_Fig34-25.jpg](img/image02088.jpeg)

图 34-25. 显示服务器端验证

## 客户端验证

客户端验证通过 jQuery (`jquery-2.1.4.min.js`)、jQuery 验证 (`jquery.validate.min.js`) 和 jQuery 验证非侵入式 (`jquery.validate.unobtrusive.min.js`) 库来处理。jQuery 验证库添加了用于验证用户输入的 HTML5 data 属性。MVC 框架与 jQuery 协同工作，通过检查模型上的属性来确定要添加哪些验证。然后，`EditorFor` HTML 帮助器会为 `Make` 属性生成以下标记：

```html
<input name="Make" class="form-control text-box single-line input-validation-error" id="Make" aria-invalid="true" aria-describedby="Make-error" type="text" value="" data-val-length-max="50" data-val-length="字段 Make 必须是最大长度为 50 的字符串。" data-val="true">
```

data 属性也支持自定义错误消息。打开 AutoLotDAL 项目中的 `Inventory.cs` 类，更新 `Make` 属性上的 `StringLength` 特性，添加 `ErrorMessage` 赋值，如下所示：

```csharp
[StringLength(50, ErrorMessage = "请输入长度小于 50 个字符的值。")]
public string Make { get; set; }
```

现在运行应用，重复测试，错误消息将显示为图 34-26。

![9781484213339_Fig34-26.jpg](img/image02089.jpeg)

图 34-26. 数据注解中更新后的错误消息

## 完成 UI

接下来，你将通过清理 UI 上的剩余项来完成本章的 MVC 部分。

### 更新布局视图

首先打开 `Views/Shared` 下的 `_Layout.cshtml`。在页面顶部，添加一个 Razor 代码块来声明一个字符串变量，并赋值为 `Car Lot MVC`。这是为了替换所有硬编码的应用名称实例。代码如下：

```razor
@{
    var appName = "Car Lot MVC";
}
```

接下来，将硬编码的字符串 `"My ASP.NET Application"` 和 `"Application Name"` 替换为 `@appName`。你会在 `<title>` HTML 标签、导航栏的 `ActionLink()` 帮助器和页脚中找到三处需要修改的地方。更新后的代码如下所示：

```html
<!-- 在 <head> 部分 -->
<title>@ViewBag.Title - @appName</title>
<head>
    <title>@ViewBag.Title - @appName</title>
    <!-- 其余部分省略以保持简洁 -->
</head>

<!-- 在导航栏头部 <div> 中 -->
<div class="navbar navbar-inverse navbar-fixed-top">
    <div class="container">
        <div class="navbar-header">
            <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                <!-- 省略以保持简洁 -->
            </button>
            @Html.ActionLink(@appName, "Index", "Home", new { area = "" }, new { @class = "navbar-brand" })
        </div>
        <!-- 省略以保持简洁 -->
    </div>
</div>

<!-- 在 <footer> 部分 -->
<footer>
    <p>&copy; @DateTime.Now.Year - @appName</p>
</footer>
```

最后一项更改，是在菜单栏中放置甲壳虫虫子的图片。在实际网站中，你可能不会把广告放在这里；然而，这个示例展示了你可以在菜单栏中放置任何内容，并且当视口大小改变时，Bootstrap 的响应式特性会隐藏这些项目。

在 CarLotMVC 的 `Content` 文件夹下创建一个名为 `Images` 的文件夹。然后，向该文件夹添加一张图片；你可以在第 34 章的下载文件中找到示例图片。现在，将图片添加到导航栏中，就在加载 `_LoginPartial` 分部视图的调用之前。

```html
<img src="~/Content/Images/CAR.gif" />
@Html.Partial("_LoginPartial")
```

运行应用时，你会在菜单栏中看到图片，如图 34-27 所示。当你缩小浏览器视口时，你会看到图片与菜单一起消失。

![9781484213339_Fig34-27.jpg](img/image02090.jpeg)

图 34-27. 在菜单栏中添加图片

### 更新主页

最后一项更改是更新主页，也就是（你已经知道的）`Home` 控制器的 `Index` 视图。首先将 JumboTron 更新为以下内容：

```html
<div class="jumbotron">
    <h1>Car Lot MVC</h1>
    <p class="lead">一个用于查看和更新经销商车辆的网站。</p>
</div>
```

接下来，删除 JumboTron 块之后的所有内容，并添加以下内容：

```html
<h2>查看库存</h2>
<p>
    Autolot 有您正在寻找的汽车！请查看我们在 @Html.ActionLink("库存", "Index", "Inventory") 页面上的丰富库存。
</p>
```

图 34-28 显示了最终结果。

![9781484213339_Fig34-28.jpg](img/image02091.jpeg)

图 34-28. 主页的最终版本

## ASP.NET MVC 的最终总结

我经常被问到的问题是：“Web Forms 还是 MVC？”答案并不那么简单。如果你的开发团队更习惯于拖放式的 UI 创建方式，或者他们难以应对 HTTP 的无状态特性，那么 Web Forms 可能是更好的选择。如果你的团队更习惯于完全控制 UI（这也意味着为你做的“魔法”更少），并且开发利用 HTTP 动词（如 `HttpGet` 和 `HttpPost`）的无状态应用程序，那么 MVC 可能是更好的选择。当然，在决策时还有更多因素需要考虑。以上只是其中的一部分。

好消息是，你不必在 MVC 和 Web Forms 之间做出选择。正如本章开头提到的，两者都基于 `System.Web`（直到并包括 MVC5），并且它们一直可以一起使用。当微软在 Visual Studio 2013 中引入 One ASP.NET 时，将这两个框架混合到单个项目中变得更加容易。

诚然，本章只是触及了 ASP.NET MVC 的皮毛。一个章节的内容实在有限。要更深入地了解 MVC 所提供的全部功能，*Pro ASP.NET MVC 5*（Adam Freemen 著，可在 Apress 的 `www.apress.com/9781430265290?gtmf=s` 获取）是一本关于该主题的优秀书籍。

![Image](img/image01664.jpeg) **源代码** CarLotMVC 解决方案可以在第 34 章子文件夹中找到。

## 介绍 ASP.NET Web API

正如你在第 25 章中学到的，Windows Communication Foundation (WCF) 是一个功能完备的框架，用于创建基于 .NET 的服务，这些服务可以与广泛的客户端进行通信。虽然 WCF 非常强大，但如果你只需要简单的基于 HTTP 的服务，创建基于 WCF 的服务可能比你想要或需要的更复杂。接下来介绍 ASP.NET Web API，这是另一个用于在 .NET 中构建 Web API 的框架，可以从任何支持 HTTP 的客户端访问。作为 MVC 开发者，Web API 是你 .NET 工具箱中的一个合理补充。Web API 构建在 MVC 之上，并利用了许多相同的概念，如模型、控制器和路由。Web API 首次随 Visual Studio 2012 作为 MVC 4 的一部分发布，并在 Visual Studio 2013 Update 1 中更新到版本 2.2。

## 添加 Web API 项目

首先向你的解决方案添加一个 Web API 项目。右键单击你的解决方案，选择“添加”![image](img/image01665.jpeg)“新建项目”，然后选择 ASP。



NET Web 应用程序（如图 34-29 所示）。将项目命名为`CarLotWebAPI`。

![9781484213339_Fig34-29.jpg](img/image02092.jpeg)

图 34-29：添加新的 ASP.NET Web 应用程序

现在你应该对下一个屏幕很熟悉了。这次，选择“Empty”模板，并勾选“Add folders and core references for:”下的`Web API`（如图 34-30 所示）。如果你选择`Web API`模板，大量样板代码和示例代码（包括 MVC 控制器和视图）会被添加到项目中，而你只需要基础的 Web API 基础设施。下一个屏幕会呈现与创建 Web Forms 或 MVC 应用时相同的选项，这些选项统称为“One ASP.NET”。

![9781484213339_Fig34-30.jpg](img/image02093.jpeg)

图 34-30：添加带有 Web API 支持的 Empty 项目模板

点击“OK”，项目就会被添加到解决方案中。与 Web Forms 和 MVC 项目一样，创建新项目时，许多包含的 NuGet 包可能已过时。在解决方案资源管理器中右键点击项目，选择“Manage NuGet Packages”，然后将筛选器更改为“Upgrade Available”。升级所有可以升级的包。将筛选器改回“All”，并安装`Entity Framework`（就像你之前做的那样）。你还需要安装一个额外的包：`AutoMapper`（你将在本章后面用到它）。要找到这个包，请在搜索框中输入`AutoMapper`（如图 34-31 所示）。

![9781484213339_Fig34-31.jpg](img/image02094.jpeg)

图 34-31：从 NuGet 安装`AutoMapper`

最后，添加对`AutoLotDAL`项目的引用（在解决方案资源管理器中右键点击`CarLotWebAPI`的“References”节点，然后从“Projects/Solution”中选择`AutoLotDAL`）。将连接字符串添加到`Web.config`文件中（你的连接字符串可能因安装路径而异）。

```xml
<connectionStrings>
  <add name="AutoLotConnection" connectionString="data source=localhost\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
</connectionStrings>
```

## 检查 Web API 项目

这个项目比你本章开头创建的 MVC 项目要精简得多。让我们检查一下创建的文件。首先打开`App_Start`文件夹中的`WebApiConfig.cs`文件。下面的代码看起来应该很熟悉。第一行启用了属性路由（本书未涉及）。第二行定义了带有默认值的默认路由。默认路由与你之前在 MVC 中看到的略有不同。第一个主要区别是路由中缺少`action`。这是因为（正如你将在本章后面看到的）控制器之外的路由是基于请求中使用的 HTTP 动词的。最后，`id`被设置为`RouteParameter.Optional`，与 MVC 一样。

```csharp
public static void Register(HttpConfiguration config)
{
    // Web API configuration and services
    // Web API routes
    config.MapHttpAttributeRoutes();

    config.Routes.MapHttpRoute(
        name: "DefaultApi",
        routeTemplate: "api/{controller}/{id}",
        defaults: new { id = RouteParameter.Optional }
    );
}
```

接下来，打开`Global.asax.cs`文件（如下所示）。这是你在 MVC 中看到的精简版本。文件中只有一行代码，它添加了 Web 路由的路由规则。

```csharp
protected void Application_Start()
{
    GlobalConfiguration.Configure(WebApiConfig.Register);
}
```

## 配置项目

由于`CarLotWebAPI`项目是一个无头服务（即没有任何 UI），它需要配置为在启动时运行，并等待对某个已配置路由的调用。

为此，请在解决方案资源管理器中右键点击项目名称，选择“Properties”打开项目属性。点击左侧边栏中的“Web”项，然后选择“Don’t open a page. Wait for a request from an external application.”。同时，记下项目 URL（在我的示例中，它是`http://localhost:46024/`）。如图 34-32 所示。

![9781484213339_Fig34-32.jpg](img/image02095.jpeg)

图 34-32：配置`CarLotWebAPI`的项目启动

最后，在解决方案资源管理器中右键点击项目名称，点击“Set as StartUp Project”，将`CarLotWebAPI`设置为解决方案中的启动项目。

## 关于 JSON 的说明

JavaScript Object Notation（JSON）是在服务之间传输数据的一种方式。它是对象和类的简单键值文本表示。例如，考虑以下`Inventory`项的 JSON 表示：

```json
{"CarId":1,"Make":"VW","Color":"Black","PetName":"Zippy","Timestamp":"AAAAAAAAB9o=","Orders":[]}
```

每个 JSON 对象以花括号开始和结束，属性名称和字符串值都用引号括起来。JSON 对象也可以嵌套。如果`Make`属性不是一个字符串，而是一个对象（包含`Builder`和`Year`属性），JSON 可能类似于这样：

```json
{"CarId":1,"Make":{"Builder":"VW","Year":2015},"Color":"Black","PetName":"Zippy","Timestamp":"AAAAAAAAB9o=","Orders":[]}
```

从`Orders`属性可以看出，列表用方括号（`[`）表示。如果服务发送的是`Inventory`对象的列表，JSON 可能类似于这样：

```json
[{"CarId":1,"Make":"VW","Color":"Black","PetName":"Zippy","Timestamp":"AAAAAAAAB9o=","Orders":[]},{"CarId":2,"Make":"Ford","Color":"Rust","PetName":"Rusty","Timestamp":"AAAAAAAAB9s=","Orders":[]}]
```

![Image](img/image01664.jpeg) **注意**：Web API 项目模板包含一个名为`JSON.NET`的免费开源工具。它是一个强大的工具，用于从对象创建 JSON，以及从 JSON 创建对象。你将在本章后面使用`JSON.NET`，更多信息（包括文档和示例）可以在`www.newtonsoft.com/json`找到。

## 添加控制器

与 MVC 一样，Web API 代码以控制器和操作为中心。右键点击“Controllers”文件夹，选择“Add” ![image](img/image01665.jpeg) “Controller”。接下来，选择“Web API 2 Controller with actions, using Entity Framework”（如图 34-33 所示），然后点击“Add”。

![9781484213339_Fig34-33.jpg](img/image02096.jpeg)

图 34-33：添加新的 Web API 2 控制器

在“Add Controller”屏幕上，为模型选择`Inventory`类，为数据上下文选择`AutoLotEntities`。勾选使用`async`控制器操作的复选框，将名称更改为`InventoryController`（如图 34-34 所示），然后点击“Add”。

![9781484213339_Fig34-34.jpg](img/image02097.jpeg)

图 34-34：为控制器添加模型和上下文类

### 检查控制器方法

打开新创建的`InventoryController.cs`类，为`InventoryRepo`类添加一个类级变量，并实例化它。同时，在控制器的`Dispose()`方法中释放该仓库。两个代码片段如下所示：

```csharp
private readonly InventoryRepo _repo = new InventoryRepo();

protected override void Dispose(bool disposing)
{
    if (disposing)
    {
        db.Dispose();
        _repo.Dispose();
    }
    base.Dispose(disposing);
}
```

接下来，查看操作方法签名。虽然它们与 MVC `InventoryController.cs`类中的操作类似，但存在一些显著差异。许多操作并不基于 URL 内容进行路由，而是使用相同的 URL！



