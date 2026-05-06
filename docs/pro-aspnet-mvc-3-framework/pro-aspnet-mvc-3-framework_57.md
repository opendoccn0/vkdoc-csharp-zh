# 第 19 章

■ ■ ■

## 非侵入式 Ajax

*Ajax*（通常称为 AJAX）是*异步 JavaScript 和 XML*的缩写。正如我们将看到的，XML 部分已不像过去那样重要，但异步部分是使 Ajax 有用的关键；它是一种在后台从服务器请求数据而无需重新加载网页的模型。我们在第 18 章研究执行远程验证时看到了 Ajax 的一个专门示例，但它是一种我们可以更广泛应用的通用技术。

### 使用 MVC 非侵入式 Ajax

MVC 框架包含对*非侵入式 Ajax*的支持。这类似于第 18 章中介绍的非侵入式客户端验证，因为它不涉及在 HTML 文档的任意点插入额外的 JavaScript 代码块。与客户端验证支持一样，MVC 非侵入式 Ajax 基于 jQuery JavaScript 库，我们将在第 20 章对其进行介绍。

### 创建项目

为了演示非侵入式 Ajax 功能，我们将创建一个项目，并随着我们的进展向其添加异步功能。我们使用 ASP.NET MVC 3 Web 应用程序模板的**Empty**选项创建了一个新的 Visual Studio 项目；我们将项目命名为**MvcApp**。我们创建了一个名为**Appointment**的单一模型类，您可以在清单 19-1 中看到它。

*清单 19-1. Appointment 类*

```
public class Appointment {
    public string ClientName { get; set; }
    [DataType(DataType.Date)]
    public DateTime Date { get; set; }
    public bool TermsAccepted { get; set; }
}
```

这是我们最近几章中使用的同一个模型类，但没有模型验证属性或方法。我们的项目还包含一个名为**AppointmentController**的控制器类，如清单 19-2 所示。

*清单 19-2. AppointmentController 类*

```
public class AppointmentController : Controller {
    public ActionResult Index() {
        return View();
    }

    [HttpPost]
    public ActionResult Index(string id) {
        return View("Index", (object)id);
    }

    public ViewResult AppointmentData(string id) {
        IEnumerable<Appointment> data = new[] {
            new Appointment { ClientName = "Joe", Date = DateTime.Parse("1/1/2012")},
            new Appointment { ClientName = "Joe", Date = DateTime.Parse("2/1/2012")},
            new Appointment { ClientName = "Joe", Date = DateTime.Parse("3/1/2012")},
            new Appointment { ClientName = "Jane", Date = DateTime.Parse("1/20/2012")},
            new Appointment { ClientName = "Jane", Date = DateTime.Parse("1/22/2012")},
            new Appointment {ClientName = "Bob", Date = DateTime.Parse("2/25/2012")},
            new Appointment {ClientName = "Bob", Date = DateTime.Parse("2/25/2013")}
        };

        if (!string.IsNullOrEmpty(id) && id != "All") {
            data = data.Where(e => e.ClientName == id);
        }

        return View(data);
    }
}
```

不带参数的`Index`方法仅渲染`Index.cshtml`视图，如清单 19-3 所示。

*清单 19-3. Index.cshtml 视图*

```
@model string
@{
    ViewBag.Title = "Index";
}

<h4>Appointment List</h4>
@using (Html.BeginForm()) {
    <table>
        <thead>
            <th>Client Name</th>
            <th>Appointment Date</th>
        </thead>
        <tbody id="tabledata">
            @Html.Action("AppointmentData", new { id = Model })
        </tbody>
    </table>
    <p>
        @Html.DropDownList("id", new SelectList(
            new[] { "All", "Joe", "Jane", "Bob" }, (Model ?? "All")))
        <input type="submit" value = "Submit" />
    </p>
}
```

`Index`视图渲染一个包含表格、下拉列表和提交按钮的 HTML 表单。该表单提交回`Index`动作方法的另一个版本，该方法将下拉列表中的选定值作为视图模型传递给视图。

下拉列表填充了一组名称，外加一个`All`选项。为了保持示例简单，该列表是静态的，但我们可以想象该列表是基于存储在存储库中的`Appointment`对象集合动态生成的。

表格的内容通过调用`AppointmentData`动作方法填充，该方法创建一组`Appointment`对象，并且如果`id`参数有值，则使用 LINQ 过滤数据，以便仅包含指定人员的预约。清单 19-4 显示了`AppointmentData.cshtml`分部视图。

*清单 19-4. AppointmentData.cshtml 视图*

```
@model IEnumerable<MvcApp.Models.Appointment>
@{
    Layout = null;
}

@foreach (Appointment appt in Model) {
    <tr>
        <td>@Html.DisplayFor(m => appt.ClientName)</td>
        <td>@Html.DisplayFor(m => appt.Date)</td>
    </tr>
}
```

该分部视图为视图模型中的每个`Appointment`对象渲染一个表格行，其中包含`ClientName`和`Date`属性的单元格（我们将忽略`TermsAccepted`属性）。我们最终得到一个显示过滤后的`Appointment`对象集合的简单应用程序，如图 19-1 所示。

![Image 194](img/index-641_1.png)

*图 19-1. 非 Ajax 示例 Web 应用程序*



### 这是一个非 Ajax 应用程序；无需 JavaScript 即可运行

我们从下拉列表中选择一个名称并点击提交，浏览器会将表单发送到应用服务器。我们为筛选后的数据渲染视图，并将其发送到浏览器，由浏览器展示给用户。本书一直采用的就是这种方法。

### 启用和禁用非侵入式 Ajax

启用和禁用非侵入式 Ajax 的过程与启用和禁用非侵入式客户端验证类似。要启用该功能本身，我们在 `Web.config` 中将 `UnobtrusiveJavaScriptEnabled` 的值设置为 `true`，如清单 19-5 所示。

*清单 19-5\. 在 Web.config 中启用非侵入式 JavaScript 支持*

```
<configuration>
  <appSettings>
    <add key="ClientValidationEnabled" value="true"/>
    <add key="UnobtrusiveJavaScriptEnabled" value="true"/>
  </appSettings>
  ...
```

或者，我们也可以在控制器、视图或 `Global.asax` 中以编程方式控制该功能（有关这些替代方法的示例，请参见第 18 章）。非侵入式客户端验证支持同样依赖于 `UnobtrusiveJavaScriptEnabled` 设置。

除了设置配置选项外，我们还必须确保在要使用 Ajax 的视图中引用了所需的 JavaScript 库。最简单的方法是将脚本元素放置在布局中，如清单 19-6 所示。

*清单 19-6\. 添加脚本元素以引用所需的 JavaScript 库*

```
<!DOCTYPE html>
<html>
<head>
  <title>@ViewBag.Title</title>
  <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
  <script src="@Url.Content("~/Scripts/jquery-1.5.1.min.js")"
          type="text/javascript"></script>
  <script src="@Url.Content("~/Scripts/jquery.unobtrusive-ajax.js")"
          type="text/javascript"></script>
</head>
<body>
  @RenderBody()
</body>
</html>
```

这两个 JavaScript 库文件分别是 `jquery-1.5.1.min.js`（核心 jQuery 库）和 `jquery.unobtrusive-ajax.js`（MVC 特有的 jQuery 封装，提供非侵入式 Ajax 支持）。

> **提示** Microsoft CDN 托管了这两个 JavaScript 库；有关 CDN 服务的描述以及如何使用它的详细信息，请参见第 18 章的“使用 CDN 托管 JavaScript 库”边栏。

### 使用非侵入式 Ajax 表单

Ajax 最常见的用途是处理 HTML 表单。作为演示，我们将使用 Ajax 来异步处理示例应用程序中的筛选请求。

创建支持 Ajax 的表单分为两步。首先，我们创建一个 `AjaxOptions` 对象，通过它来指定 Ajax 请求的行为。其次，我们将 `Html.BeginForm` 辅助方法替换为 `Ajax.BeginForm`，如清单 19-7 所示。

*清单 19-7\. 创建支持 Ajax 的 HTML 表单*

```
@model string
@{
  ViewBag.Title = "Index";
  AjaxOptions ajaxOpts = new AjaxOptions {
    UpdateTargetId = "tabledata"
  };
}

<h4>预约列表</h4>

@using (Ajax.BeginForm("AppointmentData", ajaxOpts)) {
  <table>
    <thead>
      <th>客户名称</th>
      <th>预约日期</th>
    </thead>
    <tbody id="tabledata">
      @Html.Action("AppointmentData", new { id = Model })
    </tbody>
  </table>
  <p>
    @Html.DropDownList("id", new SelectList(
      new[] { "All", "Joe", "Jane", "Bob" }, (Model ?? "All")))
    <input type="submit" value = "提交" />
  </p>
}
```

`AjaxOptions` 类有一组属性，让我们可以配置如何向服务器发出异步请求以及如何处理返回的数据。表 19-1 描述了这些属性。

*表 19-1\. AjaxOptions 属性*

| 属性 | 描述 |
|----------|-------------|
| `Confirm` | 设置在发出 Ajax 请求之前，在确认窗口中向用户显示的消息。 |
| `HttpMethod` | 设置用于发出请求的 HTTP 方法；必须为 `Get` 或 `Post`。 |
| `InsertionMode` | 指定将从服务器检索到的内容插入 HTML 的方式。三种选择以 `InsertionMode` 枚举值的形式表示。 |



### `InsertionMode` 枚举：`InsertAfter`、`InsertBefore` 和 `Replace`（此为默认值）。

`LoadingElementId`

指定一个 HTML 元素的 ID，该元素将在 Ajax 请求执行期间显示。

`LoadingElementDuration` 指定一个毫秒数，用于控制由 `LoadingElementId` 指定的元素逐渐出现的过程。

`UpdateTargetId`

设置一个 HTML 元素的 ID，从服务器检索到的内容将被插入到该元素中。

`Url`

设置将向服务器请求的 URL。

## 第 19 章：非侵入式 Ajax

在代码清单中，我们将 `UpdateTargetId` 属性设置为 `tabledata`。这是我们分配给 `tbody` HTML 元素的 ID。当我们从应用服务器获取内容时，从 `AppointmentData` 操作方法中获取的表格行将被替换。稍后我们将向您展示其他一些选项。

> **提示** `AjaxOptions` 类还定义了一些属性，允许我们为请求生命周期的不同阶段指定回调；详情请参阅本章后面的“使用 Ajax 回调”部分。

在使用 `Ajax.BeginForm` 辅助方法时，我们传入了异步请求应发送到的操作方法名称，以及用于配置请求的 `AjaxOptions` 对象。

通过这两项更改，我们为表单启用了非侵入式 Ajax。当用户单击“提交”按钮时，浏览器会在后台向服务器发出请求，从 `AppointmentData` 操作方法请求内容。此方法会筛选 Appointment 数据，并渲染一个包含所需表格行 HTML 的局部视图。这个 HTML 片段会返回给浏览器，浏览器会从 `tbody` 元素中移除现有内容，并用新内容替换它，所有这一切都是异步完成的。

### 理解非侵入式 Ajax 的工作原理

MVC 框架对非侵入式 Ajax 的支持，其风格与第 18 章介绍的非侵入式客户端验证类似。我们使用 `AjaxOptions` 类指定的选项会被转换为 Ajax 辅助方法生成的 HTML 元素的属性。例如，以下是代码清单 19-7 中 `Ajax.BeginForm` 辅助方法生成的表单起始元素：

```
<form action="/Appointment/AppointmentData" data-ajax="true" data-ajax-mode="replace"
data-ajax-update="#tabledata" id="form0" method="post">
```

`jquery.unobtrusive-ajax.js` 库中的 JavaScript 会扫描 HTML DOM，并通过查找具有 `data-ajax` 属性且值为 `true` 的元素来识别 Ajax 表单。其他名称以 `data-ajax` 开头的属性则包含我们使用 `AjaxOptions` 类指定的值。

这些配置选项用于配置 jQuery，jQuery 内置了对管理 Ajax 请求的支持，并自行处理请求。

与验证一样，使用 MVC 的 Ajax 支持是可选的。您可以选择直接使用 jQuery 库、使用其他 JavaScript 库，或者完全不使用库而直接进行 JavaScript 调用。但是，我们建议您不要在同一个视图中混用 MVC 框架支持和其他技术，因为可能会出现一些不良的交互，例如重复或丢失的 Ajax 请求。

### 禁用非侵入式 Ajax 的效果

早期版本的 MVC 框架中的 Ajax 支持并非非侵入式的。它会在 HTML 中添加 JavaScript 代码和 JSON 数据，用于指定 Ajax 请求的执行细节。如果我们通过在 `Web.config` 中将 `UnobtrusiveJavaScriptEnabled` 参数设置为 `false` 来禁用非侵入式 Ajax 功能，那么对 Ajax 辅助方法的调用将使用这种较旧的方法。例如，以下是代码清单 19-7 中视图在禁用非侵入式支持后生成的表单元素：

```
<form action="/Appointment/AppointmentData" id="form0" method="post"
onclick="Sys.Mvc.AsyncForm.handleClick(this, new Sys.UI.DomEvent(event));"
```



```html
<p>在`onsubmit="Sys.Mvc.AsyncForm.handleSubmit(this, new Sys.UI.DomEvent(event), { insertionMode: Sys.Mvc.InsertionMode.replace, updateTargetId: &#39;tabledata&#39; });">`中，除了上述内容外，HTML 中还添加了以下`<script>`元素：</p>

<pre><code>&lt;script type="text/javascript"&gt;
//&lt;![CDATA[
if (!window.mvcClientValidationMetadata) { window.mvcClientValidationMetadata = []; }
window.mvcClientValidationMetadata.push({"Fields":[],"FormId":"form0","ReplaceValidation Summary":false});
//]]&gt;
&lt;/script&gt;
</code></pre>

<p>这些添加的内容不会产生任何效果，除非在视图中引用了`MicrosoftAjax.js`和`MicrosoftMvcAjax.js`库（可以从`~/Scripts`文件夹或通过 Microsoft CDN 引用）。如果这些文件存在，则将使用旧风格的 MVC Framework Ajax。如果不存在，则 HTML 表单将同步回发到服务器。</p>

<h2>设置 Ajax 选项</h2>
<p>我们可以通过为传递给`Ajax.BeginForm`辅助方法的`AjaxOptions`对象的属性设置值，来微调 Ajax 请求的行为。在以下各节中，我们将解释每个选项的作用以及它们为何有用。</p>

<h2>确保优雅降级</h2>
<p>当我们在清单 19-7 中设置 Ajax 表单时，我们传入了希望异步调用的操作方法名称。在我们的示例中，这是`AppointmentData`操作，它会生成一个包含 HTML 片段的局部视图。</p>
<p>这种方法的一个问题是，如果用户禁用了 JavaScript（或使用不支持 JavaScript 的浏览器），效果不佳。在这种情况下，当用户提交表单时，浏览器会丢弃当前 HTML 页面，并将其替换为目标操作方法返回的片段。图 19-2 显示了效果。</p>
<figure>
  <img src="index-646_1.png" alt="Image 195" />
  <figcaption>图 19-2. 在没有浏览器 JavaScript 支持的情况下使用`Ajax.BeginForm`辅助方法的效果</figcaption>
</figure>
<p>解决此问题的最简单方法是使用`AjaxOptions.Url`属性来指定异步请求的目标 URL，如清单 19-8 所示。</p>
<pre><code>*清单 19-8. 使用 AjaxOptions.Url 属性确保表单优雅降级*

@model string

@{
    ViewBag.Title = "Index";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tabledata",
        Url = Url.Action("AppointmentData")
    };
}

&lt;h4&gt;预约列表&lt;/h4&gt;

@using (Ajax.BeginForm(ajaxOpts)) {
    &lt;table&gt;
        &lt;thead&gt;
            &lt;th&gt;客户名称&lt;/th&gt;
            &lt;th&gt;预约日期&lt;/th&gt;
        &lt;/thead&gt;
        &lt;tbody id="tabledata"&gt;
            @Html.Action("AppointmentData", new { id = Model })
        &lt;/tbody&gt;
    &lt;/table&gt;
    &lt;p&gt;
        @Html.DropDownList("id", new SelectList(
            new[] { "全部", "Joe", "Jane", "Bob" }, (Model ?? "全部")))
        &lt;input type="submit" value = "提交" /&gt;
    &lt;/p&gt;
}
</code></pre>
<p>我们使用了`Url.Action`辅助方法来创建一个将调用`AppointmentData`操作的 URL，并且使用了仅接受`AjaxOptions`参数的`Ajax.BeginForm`方法版本。此版本创建一个表单，该表单会回发到呈现视图的操作方法（在本例中为`Index`）。</p>
<p>当浏览器能够使用 JavaScript 时，将使用我们通过`AjaxOptions.Url`属性指定的 URL 从服务器检索内容。此时，将生成 HTML 片段并用于异步替换表格行。当没有 JavaScript 支持时，`Index`操作将接收表单 POST 请求，并生成一个完整的 HTML 页面。</p>

<h2>在进行 Ajax 请求时向用户提供反馈</h2>
<p>使用 Ajax 的一个缺点是用户不容易察觉到正在发生某些事情。我们可以使用`AjaxOptions.LoadingElementId`属性来解决这个问题，如清单 19-9 所示。</p>
<pre><code>*清单 19-9. 使用 LoadingElementId 属性向用户提供反馈*

@model string

@{
    ViewBag.Title = "Index";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tabledata",
        Url = Url.Action("AppointmentData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 2000,
    };
}

&lt;h4&gt;预约列表&lt;/h4&gt;
</code></pre>
```



<div id="loading" style="display:none; color:Red; font-weight: bold">
    <p>正在加载数据...</p>
</div>

@using (Ajax.BeginForm(ajaxOpts)) {
    <table>
        <thead>
            <th>客户名称</th>
            <th>预约日期</th>
        </thead>
        <tbody id="tabledata">
            ![Image 196](img/index-648_1.png)
            @Html.Action("AppointmentData", new { id = Model })
        </tbody>
    </table>
    <p>
        @Html.DropDownList("id", new SelectList(
            new[] { "All", "Joe", "Jane", "Bob" }, (Model ?? "All")))
        <input type="submit" value = "提交" />
    </p>
}

`AjaxOptions.LoadingElementId` 属性指定了一个隐藏 HTML 元素的 `id` 属性值，该元素会在异步请求执行期间向用户显示。我们在视图中添加了一个 `div` 元素，并通过 `display:none` CSS 值将其隐藏。图 19-3 展示了这种反馈的效果。

*图 19-3. 在 Ajax 请求期间向用户提供反馈*

关联的设置 `AjaxOptions.LoadingElementDuration` 允许我们指定隐藏面板通过简单动画显示出来的毫秒数。一旦 Ajax 请求完成，由 `LoadingElementId` 属性指定的元素将再次被隐藏。

### 在发起请求前提示用户

`AjaxOptions.Confirm` 属性允许我们指定一条消息，该消息将在每次异步请求前用于提示用户。用户可以选择继续或取消请求。清单 19-10 提供了一个演示。

![Image 197](img/index-649_1.jpg)

*清单 19-10. 在发起异步请求前提示用户*

```csharp
@model string

@{
    ViewBag.Title = "首页";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tabledata",
        Url = Url.Action("AppointmentData"),
        LoadingElementId = "loading",
        LoadingElementDuration = 20000,
        Confirm = "您是否希望请求新数据？"
    };
}
```

添加此功能后，用户每次提交表单时都会收到提示，如图 19-4 所示。用户会在*每次*请求时都收到提示，这意味着应谨慎使用此功能，以免惹恼用户。通常，仅在执行重大且不可逆的操作（例如删除一系列记录）之前，才需要请求用户确认。

*图 19-4. 在发起请求前提示用户*

### 创建 Ajax 链接

Ajax 助手不仅能创建支持 Ajax 的表单，还能创建以异步方式跟随的锚点（`a`）元素。我们修改了 `Index.cshtml` 视图以使用此功能，如清单 19-11 所示。

*清单 19-11. 创建支持 Ajax 的链接*

```csharp
@model string

@{
    ViewBag.Title = "首页";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tabledata",
        Url = Url.Action("AppointmentData"),
        LoadingElementId = "loading"
    };
}

<h4>预约列表</h4>

<div id="loading" style="display:none; color:Red; font-weight: bold">
    <p>正在加载数据...</p>
</div>

@using (Ajax.BeginForm(ajaxOpts)) {
    <table>
        <thead>
            <th>客户名称</th>
            <th>预约日期</th>
        </thead>
        <tbody id="tabledata">
            @Html.Action("AppointmentData", new { id = Model })
        </tbody>
    </table>
    <p>
        @Html.DropDownList("id", new SelectList(
            new[] { "All", "Joe", "Jane", "Bob" }, (Model ?? "All")))
        <input type="submit" value = "提交" />
    </p>
}

@foreach (string str in new[] { "All", "Joe", "Jane", "Bob" }) {
    <div style="margin-right:5px; float:left">
        @Ajax.ActionLink(str, "AppointmentData", new { id = str },
            new AjaxOptions {
                UpdateTargetId = "tabledata",
                LoadingElementId = "loading",
            })
    </div>
}
```

我们使用了一个 `foreach` 循环，为之前放入下拉菜单的同一组项目创建了一个 `div` 元素。我们使用了 `Ajax.ActionLink` 辅助方法来创建支持 Ajax 的 `a` 元素。为每个项目生成的 HTML 如下所示：

![Image 198](img/index-651_1.png)

```html
<div style="margin-right:5px; float:left">
    <a data-ajax="true" data-ajax-loading="#loading" data-ajax-mode="replace"
       data-ajax-update="#tabledata" href="/Appointment/AppointmentData/Bob">Bob</a>
</div>
```



你可以看到生成这段 HTML 的常见方法。Ajax 设置通过元素属性表达，MVC 框架的非侵入式 Ajax 脚本会查找这些属性，并用它们来配置 jQuery。

> **提示** 在本例中，我们在 `foreach` 循环中创建了辅助方法所需的 `AjaxOptions` 对象。稍后我们将解释这样做的用处。

对视图进行这些添加后，页面底部会显示一组链接，如图 19-5 所示。

*图 19-5. 向视图添加支持 Ajax 的链接*

点击其中任意一个链接，效果等同于从下拉列表中选择对应项并点击提交按钮。我们在表 19-1 中列出的 `AjaxOptions` 属性具有相同的效果：内容会从后台服务器获取，并用于替换表格中的行，同时在请求进行时向用户显示一条简单的消息。

### 确保链接的优雅降级

与表单一样，支持 Ajax 的链接也存在同样的问题。当浏览器不支持 JavaScript 时，点击链接只会显示 `AppointmentData` 操作方法生成的 HTML 片段。为了解决这个问题，我们可以采用相同的技术。我们使用 `AjaxOptions.Url` 属性来指定 Ajax 请求的 URL，并将 `Index` 操作传递给 `Ajax.ActionLink` 辅助方法，如清单 19-12 所示。

*清单 19-12. 创建优雅降级的 Ajax 链接*

```
...
@foreach (string str in new[] { "All", "Joe", "Jane", "Bob" }) {

<div style="margin-right:5px; float:left">

@Ajax.ActionLink(str, "Index", new { id = str },

new AjaxOptions {

UpdateTargetId = "tabledata",

LoadingElementId = "loading",

Url = Url.Action("AppointmentData", new { id = str})

})

</div>

}
```

通过为每个链接创建独立的 `AjaxOptions` 对象，我们可以指定路由值，使每个链接发出不同的请求。这很有用，因为我们的 Ajax 链接并非 HTML 表单的一部分，因此我们无法利用浏览器将输入元素的值作为请求的一部分发送。

我们还需要对控制器进行修改。当 JavaScript 不可用时，点击某个链接会生成一个 GET 请求，该请求将指向无参数的 `Index` 操作。由于没有参数，我们无法将筛选条件传递给视图。清单 19-13 展示了我们如何修改控制器，使其只有一个 `Index` 操作方法。

*清单 19-13. 修改控制器以支持 Ajax 链接的优雅降级*

```
public class AppointmentController : Controller {

//public ActionResult Index() {

// return View();

//}

//[HttpPost]

public ActionResult Index(string id) {

return View("Index", (object)id);

}

public ViewResult AppointmentData(string id) {

IEnumerable<Appointment> data = new[] {

new Appointment { ClientName = "Joe", Date = DateTime.Parse("1/1/2012")},

new Appointment { ClientName = "Joe", Date = DateTime.Parse("2/1/2012")},

new Appointment { ClientName = "Joe", Date = DateTime.Parse("3/1/2012")},

new Appointment { ClientName = "Jane", Date = DateTime.Parse("1/20/2012")},

new Appointment { ClientName = "Jane", Date = DateTime.Parse("1/22/2012")},

new Appointment {ClientName = "Bob", Date = DateTime.Parse("2/25/2012")},

new Appointment {ClientName = "Bob", Date = DateTime.Parse("2/25/2013")}

};

if (!string.IsNullOrEmpty(id) && id != "All") {

data = data.Where(e => e.ClientName == id);

}

return View(data);

}

}
```

### 使用 Ajax 回调

`AjaxOptions` 类定义了一组属性，允许我们指定在 Ajax 请求生命周期的各个阶段调用的 JavaScript 函数。表 19-2 描述了这些属性。

*表 19-2. AjaxOptions 回调属性*

| 属性 | jQuery 事件 | 描述 |
|----------|--------------|-------------|
| `OnBegin` | `beforeSend` | 在请求发送前立即调用 |
| `OnComplete` | `complete` | 请求成功时调用 |
| `OnFailure` | `error` | 请求失败时调用 |



