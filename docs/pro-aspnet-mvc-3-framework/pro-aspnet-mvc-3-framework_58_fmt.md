# 第 19 章 非侵入式 Ajax

如果请求失败，则调用`OnFailure`。

`OnSuccess`成功

当请求完成时调用，无论请求成功还是失败。

每个`AjaxOptions`回调属性都与 jQuery 库支持的 Ajax 事件相关联。我们在表 19-2 中列出了 jQuery 事件，供之前使用过 jQuery 的读者参考。

您可以在以下网址获取每个事件的详细信息以及将传递给函数的参数：

[`api.jquery.com/jQuery.ajax.`](http://api.jquery.com/jQuery.ajax)

使用 Ajax 回调的第一步是创建要调用的 JavaScript 函数。

我们在`_Layout.cshtml`文件中创建了一个`script`元素，您可以在清单 19-14 中看到。

*清单 19-14. 定义用于回调的 JavaScript 函数*

```
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.4.4.min.js")" type="text/javascript"></script>
    <script src="@Url.Content("~/Scripts/jquery.unobtrusive-ajax.min.js")" type="text/javascript"></script>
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
</head>
<body>
    @RenderBody()
</body>
</html>
```

我们为每个回调定义了一个函数。在这个例子中，我们保持非常简单；在每个函数中向用户显示一条消息。要将这些函数连接到回调，我们将函数名称指定为相应`AjaxOptions`属性的值，如清单 19-15 所示。

*清单 19-15. 使用 AjaxOptions 回调属性*

```
@model string
@{
    ViewBag.Title = "Index";
    AjaxOptions ajaxOpts = new AjaxOptions {
        UpdateTargetId = "tabledata",
        Url = Url.Action("AppointmentData"),
        LoadingElementId = "loading"
    };
}
<h4>Appointment List</h4>
<div id="loading" style="display:none; color:Red; font-weight: bold">
    <p>Loading Data...</p>
</div>
@using (Ajax.BeginForm(ajaxOpts)) {
    <table>
        <thead>
            <th>Client Name</th>
            <th>Appointment Dates</th>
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
@foreach (string str in new[] { "All", "Joe", "Jane", "Bob" }) {
    <div style="margin-right:5px; float:left">
        @Ajax.ActionLink(str, "Index", new { id = str },
            new AjaxOptions {
                UpdateTargetId = "tabledata",
                LoadingElementId = "loading",
                Url = Url.Action("AppointmentData", new { id = str}),
                OnBegin = "OnBegin",
                OnFailure = "OnFailure",
                OnSuccess = "OnSuccess",
                OnComplete = "OnComplete"
            })
    </div>
}
```

![Image 199](img/index-656_1.png)

当我们点击其中一个链接时，会看到一系列反映 Ajax 查询服务器进度的对话框，如图 19-6 所示。

*图 19-6. 响应 Ajax 回调显示的一系列对话框*

为每个回调向用户显示对话框并不是使用 Ajax 回调最有用的方式，但它确实演示了它们被调用的顺序。我们可以在这些 JavaScript 函数中做任何我们想做的事情：操作 HTML DOM、触发额外的请求等等。回调最有用的用途之一是处理 JSON 数据，我们将在下一节中介绍。

## 使用 JSON

到目前为止，在我们的 Ajax 示例中，服务器已经渲染了 HTML 片段并将其发送到浏览器。

这是一种完全可以接受的技术，但如果我们想利用浏览器对从服务器获取的数据进行更高级的处理，就需要使用 JSON 数据格式。*JavaScript 对象表示法*（JSON）格式是一种与语言无关的数据表达方式。它源于 JavaScript 语言，但早已自成一体并被广泛使用。清单 19-16 展示了一个以 JSON 格式呈现的 `Appointment` 对象。

*清单 19-16. 一个 Appointment 对象的 JSON 表示*

```
{"ClientName":"Joe","Date":"1/1/2012","TermsAccepted":false}
```

可以看到，每个属性名称及其值都已包含在数据中。

JSON 使用花括号（`{` 和 `}` 字符）表示每个对象，并表达一组由逗号分隔的属性/值对。JSON 也可以用来表示对象数组，如清单 19-17 所示。

*清单 19-17. 一个 Appointment 对象数组的 JSON 表示*

```
[{"ClientName":"Joe","Date":"1/1/2012","TermsAccepted":false},{"ClientName":"Joe",
"Date":"2/1/2012","TermsAccepted":false},{"ClientName":"Joe","Date":"3/1/2012",
"TermsAccepted":false}]
```

Ajax 中的 *X* 代表 XML，这是另一种与平台无关的数据表达格式。

在过去几年中，JSON 已在 Ajax 请求中很大程度上取代了 XML。JSON 格式更紧凑、更易读、更易处理，并且由于其源于 JavaScript，特别适合在浏览器中使用。在接下来的章节中，我们将展示如何为你的 MVC 框架 Ajax 查询添加 JSON 支持。

### 为控制器添加 JSON 支持

MVC 框架使得创建生成 JSON 数据而非 HTML 的操作方法变得非常简单。清单 19-18 包含一个示例。

*清单 19-18. 一个返回 JSON 数据的操作方法*

```
...
public JsonResult JsonData(string id) {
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
    var formattedData = data.Select(m => new {
        ClientName = m.ClientName,
        Date = m.Date.ToShortDateString()
    });
    return Json(formattedData, JsonRequestBehavior.AllowGet);
}
...
```

我们添加了一个名为 `JsonData` 的新操作方法，它返回一个 `JsonResult` 对象（你可以在第 12 章了解更多关于不同类型的操作结果的信息）。我们通过调用控制器中的 `Json` 方法来创建 `JsonResult`，并将要转换为 JSON 格式的数据传递给它，如下所示：

```
return Json(formattedData, JsonRequestBehavior.AllowGet);
```

在这个例子中，我们还从 `JsonRequestBehavior` 枚举中传入了 `AllowGet` 值。默认情况下，JSON 数据仅会在响应 POST 请求时发送，但通过将此值作为参数传递给 `Json` 方法，我们告诉 MVC 框架也要响应 GET 请求。

> **警告** 仅当返回的数据不是私密信息时，才应使用 `JsonRequestBehavior.AllowGet`。由于许多 Web 浏览器存在安全问题，第三方站点有可能拦截你响应 GET 请求返回的 JSON 数据，这就是 `JsonResult` 默认不响应 GET 请求的原因。在大多数情况下，你可以改用 POST 请求来检索 JSON 数据，从而避免此问题。更多信息，请参见 [`haacked.com/archive/2009/06/25/json-hijacking.aspx`](http://haacked.com/archive/2009/06/25/json-hijacking.aspx)。

这个操作方法与生成 HTML 的操作方法之间还有一个区别：我们使用 LINQ 从要发送到浏览器的 `Appointment` 对象创建匿名类型，如下所示：

```
var formattedData = data.Select(m => new {
    ClientName = m.ClientName,
    Date = m.Date.ToShortDateString()
});
```

我们创建匿名对象有两个原因。第一，我们在客户端没有使用 `TermsAccepted` 属性，因此不想发送那些最终会被丢弃的数据。第二，是为了做一个小的调整，使处理 JSON 数据更简单。当 MVC 框架使用 JSON 编码 `DateTime` 值时，会产生一些有点奇怪的结果，正如你在 `Appointment` 对象的这个表示中所看到的：

```
{"ClientName":"Joe","Date":"/Date(1325376000000)/","TermsAccepted":false}
```

如果我们直接将 `Appointment` 对象的枚举传递给 `Json` 方法，我们会得到一个 JSON 数组，其中每个对象都使用这种日期格式。这种不寻常的日期格式使得客户端代码更容易将数据解析为 JavaScript `Date` 对象，然后操作该日期信息。然而，我们不需要在客户端操作日期；我们只是要将其作为字符串显示，而在服务器端将日期格式化为字符串会更简单。

我们可以通过在浏览器中请求 URL 来查看操作方法生成的 JSON。例如，要查看 `ClientName` 值为 `Joe` 的 `Appointment` 对象的 JSON 表示，我们可以请求一个类似 `http://localhost:12239/Appointment/JsonData/Joe` 的 URL。MVC 框架不区分对 JSON 的请求和对其他数据格式的请求，路由、控制器和操作方法特性均按我们在其他章节中描述的方式应用。查看 JSON 数据最实用的浏览器是 Google Chrome，它会在浏览器窗口中显示 JSON，如图 19-7 所示。大多数其他浏览器，包括 Internet Explorer 和 Firefox，会将 JSON 数据保存为文本文件。

![图 200](img/index-659_1.png)

*图 19-7. 使用 Google Chrome 查看 JSON 数据*

### 在浏览器中处理 JSON

为了处理我们从 MVC 框架应用程序服务器检索到的 JSON，我们使用 `AjaxOptions` 类中的 `OnSuccess` 回调属性指定一个 JavaScript 函数，如清单 19-19 所示。

*清单 19-19. 使用 AjaxOptions 回调*

```
@foreach (string str in new[] { "All", "Joe", "Jane", "Bob" }) {
    <div style="margin-right:5px; float:left">
        @Ajax.ActionLink(str, "Index", new { id = str },
            new AjaxOptions {
                LoadingElementId = "loading",
                Url = Url.Action("JsonData", new { id = str }),
                OnSuccess = "OnSuccess",
            })
    </div>
}
```

请注意，我们*没有*为 `UpdateTargetId` 设置值。我们不能依赖非侵入式 Ajax 脚本来处理从服务器获取的 JSON 数据，因为它不再是 HTML。相反，我们需要编写一个 JavaScript 函数来处理 JSON 并在浏览器中生成所需的 HTML。清单 19-20 展示了我们添加到视图中的脚本元素。

*清单 19-20. 在 JavaScript 函数中处理 JSON*

```
<script type="text/javascript">
    function OnSuccess(data) {
        var target = $('#tabledata');
        target.empty();
        for (var i = 0; i < data.length; i++) {
            target.append('<tr><td>' + data[i].ClientName + '</td><td>'
                + data[i].Date + '</td></tr>');
        }
    }
</script>
```

我们使用了一些基本的 JavaScript 来获取从服务器获得的 JSON 对象数组并枚举它们。我们使用 jQuery 的 DOM 操作功能删除表格中的现有行，为每个 JSON 对象生成一个 HTML 片段，并将其添加到页面上的表格中。我们不想在本章中深入探讨 jQuery；我们将在第 20 章更详细地介绍 DOM 操作。

我们尚未为这个简单示例添加任何额外功能，但加入 JSON 支持已经改进了我们的应用程序。首先，我们向浏览器发送的数据更少，并将部分处理职责转移到了客户端。这始终有助于降低我们必须承担的带宽和处理需求。其次，一个更微妙的改进是，我们从发送不透明的 HTML 块转变为发送透明的 JSON 数据，我们可以使用 JavaScript 处理这些数据，从而为创建更丰富的客户端体验创造了可能。

## 在操作方法中检测 Ajax 请求

我们不必创建单独的操作方法来生成 JSON 和 HTML 内容。我们可以检测请求是否由 Ajax 客户端发出，并发送 JSON，而对于其他请求则发送 HTML（或其他数据格式）。清单 19-21 演示了我们如何以这种方式调整 `AppointmentData` 操作方法。

*清单 19-21. 在单个操作方法中处理 JSON 和 HTML 请求*

```csharp
public ActionResult AppointmentData(string id) {

IEnumerable<Appointment> data = new[] {

new Appointment { ClientName = "Joe", Date = DateTime.Parse("1/1/2012")}, new Appointment { ClientName = "Joe", Date = DateTime.Parse("2/1/2012")}, new Appointment { ClientName = "Joe", Date = DateTime.Parse("3/1/2012")}, new Appointment { ClientName = "Jane", Date = DateTime.Parse("1/20/2012")}, new Appointment { ClientName = "Jane", Date = DateTime.Parse("1/22/2012")}, new Appointment {ClientName = "Bob", Date = DateTime.Parse("2/25/2012")}, new Appointment {ClientName = "Bob", Date = DateTime.Parse("2/25/2013")}

};

if (!string.IsNullOrEmpty(id) && id != "All") {

data = data.Where(e => e.ClientName == id);

}

if (Request.IsAjaxRequest()) {

return Json(data.Select(m => new {

ClientName = m.ClientName,

Date = m.Date.ToShortDateString()

}), JsonRequestBehavior.AllowGet);

} else {

return View(data);

}

}
```

`IsAjaxRequest` 方法允许我们确定请求是否来自 Ajax 客户端。这是一个应用于 `HttpRequestBase` 类的扩展方法，它会查找 HTTP 请求中的特定标头。

## 接收 JSON 数据

大多数情况下，我们希望将 JSON 数据从服务器发送到客户端，但我们也可以轻松处理相反的数据流。MVC 框架的模型绑定系统能够使用 JSON 数据绑定到模型类，使用的机制与我们在第 17 章中描述的相同。清单 19-22 显示了一个视图，其中包含一个将 JSON 对象发布到操作方法的 jQuery 脚本。

*清单 19-22. 向操作发送 JSON 对象*

```html
@model Appointment

<script type="text/javascript">

$(document).ready(function () {

$('form').submit(function (e) {

e.preventDefault();

var appointment = {

ClientName: $('#ClientName').val(),

Date: $('#Date').val(),

TermsAccepted: $('#TermsAccepted').is(':checked')

};

$.ajax({

url: '@Url.Action("Index")',

type: 'POST',

data: JSON.stringify(appointment),

dataType: 'json',

processData: false,

contentType: 'application/json; charset=utf-8',

success: function (data) {

$('#clienttarget').text(data.ClientName);

$('#datetarget').text(data.Date);

$('#termstarget').text(data.TermsAccepted);

$('#results').show();

},

});

});

});

</script>

<h4>创建预约</h4>

@using (Html.BeginForm()) {

@Html.EditorForModel()

<input type="submit" value="提交" />

}

<div id="results" style="display:none">

这是您创建的预约：

<p>客户名称：<span id="clienttarget"/></p>

<p>日期：<span id="datetarget" /></p>

<p>已接受条款：<span id="termstarget" /></p>

</div>
```

我们已经超出了 MVC 框架非侵入式 Ajax 功能的能力范围，因此在此示例中我们直接使用 jQuery。当用户在 HTML 表单中单击“提交”按钮时，我们会创建一个 JSON 对象，并将其作为 POST 请求的一部分异步发送到服务器。此脚本期望返回一个 JSON 对象，并使用其属性值来设置某些 HTML 元素的文本。

■ **提示** 本脚本依赖于 `JSON.stringify` 函数，该函数在大多数现代浏览器中可用，但在某些旧版浏览器中不支持。具体来说，Internet Explorer 7 及更早版本*不*原生支持 `JSON.stringify`，但你可以通过引用 [`github.com/douglascrockford/JSON-js`](http://github.com/douglascrockford/JSON-js) 中的 `json2.js` 库来使这些旧版浏览器支持它。

这个示例比较特殊，因为我们需要创建一个 20 行的 jQuery 脚本来证明，我们无需在控制器中做*任何*特殊处理来应对传入的 JSON 对象。模型绑定器系统能够识别 JSON 数据，并以与处理表单数据或查询字符串中包含的数据相同的方式对其进行绑定。清单 19-23 展示了 jQuery 脚本发送和接收 JSON 数据所使用的控制器。

## 第 19 章 ■ 非侵入式 Ajax

### 清单 19-23. 处理 JSON 对象的控制器

```csharp
public class HomeController : Controller {

    public ActionResult Index() {
        return View(new Appointment());
    }

    [HttpPost]
    public ActionResult Index(Appointment app) {
        if (Request.IsAjaxRequest()) {
            return Json(new {
                ClientName = app.ClientName,
                Date = app.Date.ToShortDateString(),
                TermsAccepted = app.TermsAccepted
            });
        } else {
            return View();
        }
    }
}
```

我们完全不需要为接收 JSON 对象做任何特殊准备。绑定器会创建 `Appointment` 对象，并使用 JSON 对象中的值来填充其属性。我们的操作方法只是将 `Appointment` 对象转换回 JSON 格式，并使用本章前面探讨过的 `Json` 方法将其返回给客户端。

## 总结

# 第 20 章 jQuery

在本章中，我们探讨了 MVC 框架的第二个非侵入式 JavaScript 特性：非侵入式 Ajax。与其对应的非侵入式客户端验证一样，MVC 框架的 Ajax 支持让我们能够利用 jQuery 库的功能，而无需编写任何 JavaScript 代码或了解 jQuery 的运行原理。

我们喜欢非侵入式 Ajax 支持，但通常发现自己会直接使用 jQuery。这是因为我们喜欢处理 JSON 数据，而这意味着我们至少需要编写一个简单的 JavaScript 函数来处理从服务器返回的数据。而且，既然我们已经编写了脚本，那么直接使用 jQuery 本身也不会增加太多额外的工作量。

*更少的代码，更多的功能*——这是 jQuery 的核心承诺，它是一个免费、开源的 JavaScript 库，于 2006 年首次发布。它因其消除了客户端编码的痛苦而赢得了所有平台 Web 开发人员的赞誉。它提供了一种优雅的基于 CSS 3 的语法来遍历 DOM，一个流畅的 API 来操作和动画化 DOM 元素，以及极其简洁的 Ajax 调用包装器——所有这些都经过精心抽象，以消除跨浏览器差异。

微软已经接纳了 jQuery 并将其集成到 MVC 框架中。当我们研究非侵入式客户端验证和 Ajax 时，正是 jQuery 在幕后完成了所有繁重的工作。

jQuery 是可扩展的，拥有丰富的免费插件生态系统，并鼓励一种在 JavaScript 不可用时仍能保留基本功能的编码风格。我们不会声称它让*所有*客户端编码都变得简单，但它通常比原生 JavaScript 容易得多，并且与 MVC 框架配合得很好。在本章中，我们将向你展示 jQuery 的基本理论，以及如何使用它为 MVC 框架应用程序增添一些亮点。

在一本关于 MVC 框架的书中，我们能够提供的关于 jQuery 的细节是有限的。如果你想超越我们在本章中提供的示例（我们建议你这样做），那么你可以在 [www.jquery.com](http://www.jquery.com) 找到大量关于 jQuery 的信息。我们推荐 Manning 出版社出版的、由 Bear Bibeault 和 Yehuda Katz 所著的 *jQuery in Action* 一书。

### 创建项目

为了演示关键的 jQuery 特性，我们创建了一个简单的 MVC 框架应用程序，用于列出山峰及其高度。鉴于 jQuery 是一种客户端技术，我们将重点放在此应用程序生成的 Razor 视图和 HTML 上。清单 20-1 展示了该视图。

### 清单 20-1. 示例应用程序 Index.cshtml 视图

```
@using MvcApp.Models;
@model IEnumerable<Summit>
@{
    ViewBag.Title = "List of Summits";
}

<h4>Summits</h4>
<table>
    <thead>
        <tr><th>Name</th><th>Height</th><th></th></tr>
    </thead>
    @foreach (Summit s in Model) {
        <tr>
            <td>@s.Name</td>
            <td>@s.Height</td>
            <td>
                @using (Html.BeginForm("DeleteSummit", "Home")) {
                    @Html.Hidden("name", @s.Name)
                    <input type="submit" value="Delete" />
                }
            </td>
        </tr>
    }
</table>
@Html.ActionLink("Add", "AddSummit")
@using (Html.BeginForm("ResetSummits", "Home")) {
    <input type="submit" value="Reset" />
}
```

此视图的视图模型是一个 `Summit` 对象序列，其中 `Summit` 类有两个属性：`Name` 和 `Height`。在控制器中，我们生成一些示例山峰并将它们传递给视图，生成如清单 20-2 所示的 HTML。

### 清单 20-2. 示例应用程序生成的 HTML

```
<!DOCTYPE html>
<html>
<head>
    <title>List of Summits</title>
    <link href="/Content/Site.css" rel="stylesheet" type="text/css" />
    <script src="/Scripts/jquery-1.5.1.min.js" type="text/javascript"></script>
</head>
<body>
    <h4>Summits</h4>
    <table>
        <thead>
            <tr><th>Name</th><th>Height</th><th></th></tr>
        </thead>
        <tr>
            <td>Everest</td>
            <td>8848</td>
            <td>
                <form action="/Home/DeleteSummit" method="post">
                    <input id="name" name="name" type="hidden" value="Everest" />
                    <input type="submit" value="Delete" />
                </form>
            </td>
        </tr>
        <tr>
            <td>Aconcagua</td>
            <td>6962</td>
            <td>
                <form action="/Home/DeleteSummit" method="post">
                    <input id="name" name="name" type="hidden" value="Aconcagua" />
                    <input type="submit" value="Delete" />
                </form>
            </td>
        </tr>
        <!-- ...省略了其他山峰的 tr 元素... -->
    </table>
    <a href="/Home/AddSummit">Add</a>
    <form action="/Home/ResetSummits" method="post">
        <input type="submit" value="Reset" />
    </form>
</body>
</html>
```

为了清晰起见，我们省略了一些表格行。图 20-1 展示了浏览器如何显示此 HTML。在本章中，我们切换到了 Visual Studio 内置浏览器之外，使用了 Internet Explorer 9。

**图 20-1.** 浏览器渲染的示例应用程序 HTML

我们知道这看起来相当不美观，但请耐心等待。我们将在探索 jQuery 特性时解决一些外观问题。

### 引用 jQuery

Visual Studio 创建的每个新 MVC 框架项目都包含 jQuery 库文件，这些文件可以在 `/Scripts` 文件夹中找到。有多个 jQuery 文件，了解每个文件的作用很重要，如表 20-1 所述。

### 表 20-1. Visual Studio MVC 框架项目中包含的 jQuery 文件

| 库文件 | 描述 |
| --- | --- |
| `jquery-1.5.1.js` | 核心 jQuery 库的常规版本和压缩版本。 |
| `jquery-1.5.1.min.js` | |
| `jquery-ui.js` | jQuery UI 库的常规版本和压缩版本。有关更多信息，请参阅本章的“使用 jQuery UI”部分。 |
| `jquery-ui.min.js` | |
| `jquery-unobtrusive-ajax.js` | 支持非侵入式 Ajax 的库的常规版本和压缩版本，在第 19 章中描述。 |
| `jquery-unobtrusive-ajax.min.js` | |

## jQuery 在 ASP.NET MVC 中的使用

### jQuery 文件说明

| 文件名 | 描述 |
| :--- | :--- |
| `jquery-validate.js` | 非侵入式客户端验证功能的常规版本和压缩版本，在第 18 章中描述。 |
| `jquery-validate.min.js` | |
| `jQuery-1.5.1-vsdoc.js` | 为核心库和验证库提供 IntelliSense 支持。有关详细信息，请参阅本章的“编写 jQuery 代码”部分。 |
| `jQuery-validate-vsdoc.js` | |

### jQuery 文件的两个版本

每个文件都有两个版本：*常规*版本和*压缩*版本。常规版本是人类可读的，在开发过程中非常有用。当遇到问题时，我们可以使用浏览器中的 JavaScript 调试器来查看发生了什么。它们对于一般性地学习 jQuery 和 JavaScript 也很有帮助。

> **提示** 在 `~/Scripts` 文件夹中还有一组文件名以 `Microsoft` 开头的文件，例如 `MicrosoftAjax.js`。这些文件来自 MVC Framework 版本 2，早于微软在 ASP.NET MVC 中全面拥抱 jQuery 的时期。我们不会讨论这些文件，因为它们已被取代，包含在 MVC Framework 中只是为了与早期版本兼容。

压缩版本包含相同的 JavaScript 代码，但经过处理以减小浏览器需要下载的文件大小。注释、长变量名和不必要的空白字符都被移除。这听起来可能没什么大不了的，但压缩后的文件可能比常规版本小得多。

### 管理 jQuery 版本

在我们撰写本文时，Visual Studio 使用 jQuery 1.5.1 创建 MVC Framework 项目。MVC Framework 的发布周期与 jQuery 不同。当前版本是 1.6.1，但当你阅读本书时，它几乎肯定已经再次更新了。如果你想更新 jQuery 版本，只需打开包管理器控制台（从 `工具 ➤ 库包管理器` 菜单），然后输入以下命令：

```
Update-Package jquery
```

这将移除你项目中现有的 jQuery 脚本文件，并用最新版本替换它们。然后你需要更新 `/Views/Shared/_Layout.cshtml`，使其引用新添加的文件，例如将以下内容：

```html
<script src="@Url.Content("~/Scripts/jquery-1.5.1.min.js")" ...
```

改为：

```html
<script src="@Url.Content("~/Scripts/jquery-1.6.1.min.js")" ...
```

我们稍后会提供关于如何引用 jQuery 库的更多细节。

新的 ASP.NET MVC 3 项目默认在默认布局文件 `~/Views/Shared/_Layout.cshtml` 中包含对 jQuery 库的引用，如清单 20-3 所示。

**清单 20-3.** `_Layout.cshtml` 中的 jQuery 引用

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.5.1.min.js")"
            type="text/javascript"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

如果我们想在不使用默认布局的视图中使用 jQuery，那么我们需要确保将 script 元素复制到该视图*确实*使用的布局中，或者直接复制到视图本身。

> **提示** 对于互联网应用程序，从内容分发网络（CDN）获取 jQuery 库是合理的。详情请参见第 18 章中的“为 JavaScript 库使用 CDN”边栏。

### 编写 jQuery 代码

有一些工具和技术可以使学习和使用 jQuery 变得更简单。首先是 Visual Studio 的 IntelliSense 支持，它为 jQuery 函数和变量添加了自动完成功能；然而，与 C# 的 IntelliSense 不同，我们需要做一些工作才能启用此功能。

在 `~/Scripts` 文件夹中，你会找到 `jquery-1.5.1-vsdoc.js` 文件。要启用 jQuery IntelliSense，我们必须向正在处理的布局或视图添加一个引用此文件的 script 元素，如清单 20-4 所示。

**清单 20-4.** 为布局添加 jQuery IntelliSense 支持

```html
...
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.5.1.min.js")"
            type="text/javascript"></script>
    @if (false) {
        <script src="../../Scripts/jquery-1.5.1-vsdoc.js" type="text/javascript"></script>
    }
</head>
...
```

我们不希望浏览器实际下载这个文件，因为它包含仅对 Visual Studio 有用的信息，所以我们使用 Razor 创建一个始终计算为 `false` 的 `if` 块。这看起来有点奇怪——我们猜也是——但它为 Visual Studio 提供了执行 jQuery IntelliSense 所需的信息，并阻止我们的用户下载一个本不需要的文件。一旦我们添加了 script 元素，我们就可以像编写 C# 时那样自动完成 jQuery 术语，如图 20-2 所示。

![图片 202](img/index-670_1.png)

**图 20-2.** Visual Studio 的 jQuery IntelliSense

不幸的是，我们必须将清单 20-4 中显示的 script 元素添加到每个我们希望获得 jQuery IntelliSense 的视图或布局中。例如，仅仅将引用放在布局中是不够的。我们还必须将其添加到各个视图中，这可能会有点令人沮丧。话虽如此，IntelliSense 的好处，尤其是在学习 jQuery 时，是值得这点不便的。

### 创建 jQuery 沙盒

完全可以使用 Visual Studio 来学习 jQuery。我们编辑一个视图，保存文件，重新加载浏览器，然后查看脚本的效果。如果你是 jQuery 新手，最好的实验方法之一是使用浏览器提供的开发者工具。这种方法让你可以即时试验 jQuery 并立即看到结果。在这方面最有用的浏览器是 Google Chrome 和 Mozilla Firefox。如果你是 Internet Explorer 的死忠用户，你可以使用 IE9 中的开发者工具，但它们不如 Chrome 或 Firefox 中的那么好。

### 使用 Firefox

编写 JavaScript 最流行的组合之一是 Firefox 搭配免费的 Firebug 插件。Firebug 是一个开源工具，完美地集成到 Firefox 中，并为 HTML、CSS 和 JavaScript 开发提供了一套出色的功能。

对我们来说特别重要的是 *JavaScript 命令行*，我们可以用它即时输入并执行 JavaScript 代码，并立即看到它对网页的影响。这听起来可能没什么，但在尝试掌握 jQuery 时，这是一个巨大的帮助。

如果你是 Firefox 用户，请安装 Firebug（可从 [`getfirebug.com`](http://getfirebug.com) 获取），然后加载你想要实验的 HTML 页面。这可以是任何页面，当然也包括 MVC Framework 应用程序生成的页面。页面加载后，单击浏览器窗口顶部的 Firebug 按钮，如图 20-3 所示。

![图片 203](img/index-671_1.jpg)

**图 20-3.** 在 Firefox 浏览器中使用 Firebug

切换到 **控制台** 选项卡，如果需要，单击 **启用** 链接以打开命令行功能。如果我们正在处理一个已经加载了 jQuery 库的网页，那么我们可以直接在控制台中输入 jQuery 语句并立即看到它们的效果。如果我们正在处理一个*没有*包含 jQuery 的页面，那么我们需要输入清单 20-5 中所示的 JavaScript 语句（作为单行输入）。

**清单 20-5.** 将 jQuery 加载到网页中

# jQuery入门与基础

```javascript
var s=document.createElement('script'); s.setAttribute('src','http://jquery.com/src/jquery-latest.js'); document.getElementsByTagName('body')[0].appendChild(s);
```

这些语句创建了一个引用 jQuery 库的新 script 元素。

> **提示** 你可以将这些语句保存为书签小工具，或者从 [www.learningjquery.com/2006/12/jquerify-bookmarklet](http://www.learningjquery.com/2006/12/jquerify-bookmarklet) 获取现成的。

![图片 204](img/index-672_1.jpg)

获取 jQuery 库的 URL 以粗体显示。我们从 [`jquery.com 网站`](http://jquery.com) 获取了最新版本的库，但你可以将 URL 更改为指向 Microsoft CDN 或 MVC Framework 项目中包含的 jQuery 文件。

## jQuery 基础

完成设置后，我们就可以在控制台中输入 jQuery 语句（或任何其他 JavaScript 语句）并立即查看其效果。在图中，我们加载了微软主页，导入了 jQuery，并输入了语句 `jQuery('a').hide()`。稍后我们将解释 jQuery 语法的基础知识，但当我们按下回车键时，jQuery 会找到网页中所有的 `a` 元素并将其隐藏，如图 20-4 所示。

*图 20-4. 隐藏微软网页中的 `a` 元素*

隐藏锚点元素是一个简单的例子，但它展示了如何使用 Firefox 和 Firebug 创建一个用于试验 jQuery 的沙盒。

## 使用 Chrome

如果你和我们一样是 Chrome 用户，那么你不需要像 Firebug 这样的附加组件。内置的开发者工具相当不错，并且包含一个 JavaScript 控制台。有一个名为 Firebug Lite 的 Firebug 版本，它增加了许多 Firefox 版本中可用的 Firebug 功能，但使用它并非强制要求。

在 Chrome 中加载网页后，点击“自定义及控制 Google Chrome”按钮（带有扳手图标的那个），然后选择“工具” ➤ “JavaScript 控制台”。或者，作为快捷方式，只需在任何网页上按下 `Ctrl+Shift+J`。图 20-5 显示了结果。

![Image 205](img/index-673_1.png)

*图 20-5. 使用 Chrome JavaScript 控制台*

然后，我们可以在控制台中输入 jQuery 语句并立即查看其效果。如果我们想试验未使用 jQuery 的网页，则必须使用清单 20-5 中所示的语句导入该库。

## 基本 jQuery 理论

jQuery 的核心是一个名为 `jQuery()` 的强大 JavaScript 函数。我们用它来查询 HTML 页面的文档对象模型（DOM），以查找所有匹配某个 CSS 选择器的元素。举个简单的例子，`jQuery("DIV.MyClass")` 会找到 DOM 中所有具有 CSS 类 `MyClass` 的 `div` 元素。

`jQuery()` 返回一个 *jQuery 包装集*：一个 jQuery 对象的实例，它列出了结果，*并且*有许多额外的方法可以调用来操作这些结果。jQuery API 的大部分内容都包含此类对包装集进行操作的方法。例如，`jQuery("DIV.MyClass").hide()` 会使所有匹配的 `div` 元素突然消失。为简洁起见，jQuery 提供了一种简写语法 `$()`，它与调用 `jQuery()` 完全相同。表 20-1 包含了一些进一步的示例。

*表 20-1. 简单的 jQuery 示例*

| 示例 | 描述 |
|---------|-------------|
| `$("P SPAN").addClass("SuperBig")` | 向所有包含在 `<p>` 节点内的 `<span>` 节点添加一个名为 `SuperBig` 的 CSS 类 |
| `$(".SuperBig").removeClass("SuperBig")` | 从所有拥有 `SuperBig` 类的节点中移除该 CSS 类 |
| `$("#options").toggle()` | 切换 ID 为 `options` 的元素的可见性（如果元素可见，则隐藏；如果已隐藏，则显示） |
| `$("DIV:has(INPUT[type='checkbox']:disabled)").prepend("<i>Hey!</i>")` | 在所有包含禁用复选框的 `div` 元素的顶部插入 HTML 标记 `<i>Hey!</i>` |
| `$("#options A").css("color", "red").fadeOut()` | 找到包含在 ID 为 `options` 的元素内的所有超链接标签（即 `<a>` 标签），将其文本颜色设置为红色，并通过缓慢调整其不透明度为零使其淡出视图 |

jQuery 极其简洁，要实现表中示例产生的相同效果，需要编写许多行 JavaScript 代码。我们选择表中的示例是为了说明 jQuery 的一些关键特性，我们将在以下各节中简要描述这些特性。

## 理解 jQuery 选择器

理解 jQuery 的一个关键概念是*选择器*。其中一种选择器是我们传递给 jQuery 函数的字符串，用于指定我们要操作的元素集合。清单 20-6 突出显示了 jQuery 语句中的一个选择器。

*清单 20-6. 一个 jQuery 选择器*

```
$("th").toggle()
```

此示例中的选择器是 `th`，它选择文档中所有的 `th` 元素。然后，我们将 `toggle` 方法应用于所选元素。正如我们在表 20-1 中所述，`toggle` 方法会改变元素的可见性。如果我们将此 jQuery 语句应用于示例项目生成的 HTML，表格标题将被隐藏（如果再次应用，它们将重新出现）。清单 20-6 中的示例演示了四种基本选择器之一，这些选择器在表 20-2 中进行了描述。

*表 20-2. 基本 jQuery 选择器*

| 选择器 | 描述 |
|----------|-------------|
| `$('*')` | 选择文档中的所有元素 |
| `$('.myclass')` | 选择所有被分配了 CSS 类 `myclass` 的元素 |
| `$('element')` | 选择所有类型为 `element` 的元素 |
| `$('#myid')` | 选择 ID 为 `myid` 的元素 |

jQuery 选择器是*贪婪的*，这意味着它们会尽可能多地选择 HTML DOM 中的元素。一个例外是 `$('#id')` 选择器，它选择具有指定 ID 的元素；元素 ID 应该是唯一的。我们可以通过提供*选择上下文*来缩小选择范围，如下所示：

```
$('td', myElement)
```

这将匹配作为 `myElement` 后代的 `td` 元素。你可以在清单 20-17 中看到选择上下文的使用示例。

## 关于元素 ID 的快速说明

如果你正在使用 jQuery，或者实际上正在编写任何与 MVC 框架应用程序配合使用的 JavaScript 代码，你应该了解 HTML 帮助器是如何渲染 ID 属性的。例如，如果我们像下面这样调用文本框帮助器：

```
@Html.TextBox("pledge.Amount")
```

它将渲染出以下内容：

```
<input id="pledge_Amount" name="pledge.Amount" type="text" value="" />
```

请注意，元素名称是 `pledge.Amount`（带点号），但其 ID 是 `pledge_Amount`（带下划线）。在渲染元素 ID 时，内置的帮助器方法会将点号字符替换为下划线。这使得可以使用诸如 `$("#pledge_Amount")` 之类的 jQuery 选择器来引用元素。请注意，编写 `$("#pledge.Amount")` 是无效的，因为在 jQuery（以及 CSS）中，这表示一个 ID 为 `pledge` 且 CSS 类为 `Amount` 的元素。

我们可以通过用逗号分隔每个项来组合多个选择器的结果，如清单 20-7 所示。

*清单 20-7. 组合选择*

```
$('td, th')
```

此语句选择 DOM 中所有的 `td` 和 `th` 元素。我们可以通过用空格分隔项来顺序应用选择，如清单 20-8 所示。

*清单 20-8. 顺序应用多个选择*

```
$('td input')
```

在这种情况下，我们选择了所有包含在 `td` 元素内的 `input` 元素。就我们的示例项目而言，这意味着我们选择了每个表格行末尾的“删除”按钮，而不是页面底部的“重置”按钮。

## 使用属性选择器

# 第 20 章 ■ jQuery

除了基本选择器之外，还有属性选择器。顾名思义，这些选择器对属性及其值进行操作。表 20-3 描述了属性选择器。

**表 20-3. jQuery 属性选择器**

| 选择器 | 描述 |
|----------|-------------|
| `$('[attr]')` | 选择具有名为 `attr` 的属性的元素，无论属性值如何 |
| `$('[attr]="val"')` | 选择具有 `attr` 属性且其值为 `val` 的元素 |
| `$('[attr]!="val"')` | 选择具有 `attr` 属性但其值不是 `val` 的元素 |
| `$('[attr]^="val"')` | 选择具有 `attr` 属性且其值以 `val` 开头的元素 |
| `$('[attr]~="val"')` | 选择具有 `attr` 属性且其值包含 `val` 的元素 |
| `$('[attr]$="val"')` | 选择具有 `attr` 属性且其值以 `val` 结尾的元素 |
| `$('[attr]\|="val"')` | 选择具有 `attr` 属性且其值为 `val` 或以 `val` 开头后跟连字符（`val-`）的元素 |

我们可以将多个属性选择器组合在一起，在这种情况下，我们只选择满足所有条件的元素。清单 20-9 包含一个示例。

**清单 20-9. 组合属性选择器**

`$('[type][value="Delete"]')`

此语句中的选择器会匹配那些同时拥有 `type` 属性（任意值）和 `value` 属性（值为 `Delete`）的元素。以示例应用的 HTML 为例，它会匹配每行末尾的“删除”按钮。

## 使用 jQuery 过滤器

除了选择器之外，jQuery 还支持过滤器，这是一种缩小所选元素范围的便捷方法。清单 20-10 展示了一个基本过滤器的示例。

**清单 20-10. 使用基本过滤器**

```
$('td:eq(8)')
```

此示例中的过滤器是 `:eq(8)`，它只选择由选择器匹配到的元素数组中的第九项（因为这些过滤器是基于零索引的）。表 20-4 描述了这些基本过滤器。

**表 20-4. jQuery 基本过滤器**

| 过滤器 | 描述 |
|--------|------|
| `:eq(n)` | 选择当前选中项中的第 n-1 项 |
| `:even` | 选择偶数或奇数索引的元素 |
| `:odd` | |
| `:first` | 选择第一个或最后一个元素 |
| `:last` | |
| `:gt(n)` | 选择所有索引大于或小于 n 的元素 |
| `:lt(n)` | |
| `:header` | 选择所有标题元素（如 `h1`、`h2` 等） |
| `:not(selector)` | 选择所有不匹配指定选择器的元素 |

过滤器可以像清单 20-10 所示那样与选择器结合使用，也可以像清单 20-11 所示那样单独使用。

**清单 20-11. 不使用选择器的过滤器**

```
$(':header')
```

在此示例中，我们使用了 `:header` 过滤器来选择所有标题元素。当我们这样做时，会隐含地使用通用选择器（`*`）。我们也可以通过使用组合了所有标题元素类型的选择器（`$('h1 h2 h3')`）来达到相同的结果，但使用过滤器更简单、更方便。我们可以通过将多个过滤器附加在一起来组合使用，如清单 20-12 所示。

**清单 20-12. 应用多个过滤器**

```
$('td:odd:eq(1)')
```

这会选择 `td` 元素，然后过滤它们，只保留奇数索引的项，最后选择其中的第二个元素。

## 使用内容过滤器

接下来我们要看的是内容过滤器，如表 20-5 所述。这些过滤器关注元素的内容，包括文本内容和其他子元素。

**表 20-5. jQuery 内容过滤器**

| 过滤器 | 描述 |
|--------|------|
| `:contains('text')` | 选择包含指定文本或其子元素包含指定文本的元素 |
| `:has('selector')` | 选择至少有一个子元素匹配指定选择器的元素 |
| `:empty` | 选择没有子元素的元素 |
| `:parent` | 选择至少有一个子元素的元素 |
| `:first-child` | 选择作为其父元素第一个子元素的元素 |
| `:last-child` | 选择作为其父元素最后一个子元素的元素 |
| `:nth-child(n)` | 选择作为其父元素第 n 个子元素的元素 |
| `:only-child` | 选择作为其父元素唯一子元素的元素 |

使用 `:contains` 过滤器时需要稍加注意，因为它会匹配包含指定文本的元素*以及*其子元素包含该文本的元素。这意味着，如果我们针对示例应用生成的 HTML 单独使用此过滤器，如下所示：

```
$(':contains("K2")')
```

那么我们会选中六个元素：包含该文本的 `td` 元素，以及该元素的所有父元素（`tr`、`tbody`、`table`、`body` 和 `html` 元素）。

> **注意** 为了保持与 CSS 约定兼容，`:nth-child` 过滤器是基于 1 索引的。换句话说，如果你想选择作为其父元素第一个子元素的元素，请使用 `:nth-child(1)`，而不是 `:nth-child(0)`。

## 使用表单过滤器

我们要介绍的最后一类过滤器是表单过滤器，它对于选择与 HTML 表单相关的元素非常方便。表 20-6 描述了这些元素。

**表 20-6. jQuery 表单过滤器**

| 过滤器 | 描述 |
|--------|------|
| `:button` | 选择 `button` 元素以及 `type` 为 `button` 的 `input` 元素 |
| `:checkbox` | 选择复选框 |
| `:checked` | 选择已选中的复选框和单选按钮元素 |
| `:disabled` | 分别选择已禁用或已启用的元素 |
| `:enabled` | |
| `:input` | 选择 `input` 元素 |
| `:password` | 选择密码输入元素 |
| `:radio` | 选择单选按钮 |
| `:reset` | 选择 `type` 属性为 `reset` 的 `input` 元素 |
| `:selected` | 选择被选中的 `option` 元素 |
| `:submit` | 选择 `type` 属性为 `submit` 的 `input` 元素 |
| `:text` | 选择 `type` 属性为 `text` 的 `input` 元素 |

## 理解 jQuery 方法

选择器和过滤器让我们告诉 jQuery 想要操作哪些元素。方法则是我们告诉 jQuery 要做什么的方式。到目前为止，我们已经展示了一些 jQuery 方法，例如 `toggle`，但 jQuery 是一个非常强大的库，提供了许多方法。在接下来的章节中，我们将向您展示一些最常用的方法并演示其效果。有关更多详细信息以及 jQuery 支持的方法的完整列表，请参见 `jquery.com`。

## 等待 DOM 加载

我们单独展示了选择器和过滤器，因为单独的选择器或过滤器本身不会执行任何操作。

现在我们已经准备好将选择与方法结合使用，可以开始将 jQuery 脚本添加到我们的 MVC 框架应用程序的视图中。清单 20-13 展示了一个骨架视图，我们将在此视图中添加 jQuery 语句。

**清单 20-13. 骨架视图**

# 第 20 章 ■ jQuery

```cshtml
@using MvcApp.Models;

@model IEnumerable<Summit>

@{
    ViewBag.Title = "List of Summits";
}

@if (false) {
    <script src="../../Scripts/jquery-1.5.1-vsdoc.js" type="text/javascript"></script>
}

<script type="text/javascript">
    $(document).ready(function () {
        // our jQuery code will go here
    });
</script>

<h4>Summits</h4>
<table>
    <thead>
        <tr><th>Name</th><th>Height</th></tr>
    </thead>
    @foreach (Summit s in Model) {
        <tr>
            <td>@s.Name</td>
            <td>@s.Height</td>
            <td>
                @using (Html.BeginForm("DeleteSummit", "Home")) {
                    @Html.Hidden("name", @s.Name)
                    <input type="submit" value="Delete" />
                }
            </td>
        </tr>
    }
</table>
@Html.ActionLink("Add", "AddSummit")
```

```cshtml
@using (Html.BeginForm("ResetSummits", "Home")) {
    <input type="submit" value="Reset" />
}
```

我们已经将 `script` 元素添加到了视图本身，这意味着我们添加的脚本只会在渲染此视图时生效。如果我们希望脚本在多个视图中执行，可以将其添加到布局中。

> **提示** 我们不需要在视图中引用 jQuery 库文件，因为它已经在布局中被引用了，如清单 20-3 所示。不过，我们添加了对 `vsdoc` 文件的引用，以便在 jQuery 中获得 IntelliSense 支持。

我们在 `script` 元素中添加了 `$(document).ready()` 函数。这是一个有用的特性，意味着我们的 jQuery 代码只有在 DOM 加载完成后、但在任何媒体（包括图片）可用之前才会执行。这是一个时机问题。我们不希望代码执行得太早，因为浏览器可能还不知道所有我们想要操作的元素。我们也不希望等待媒体加载完成，因为这可能需要一段时间，而用户可能已经开始与页面交互了。在本章的所有示例中，我们都将使用 `$(document).ready()` 函数。

### 使用 jQuery CSS 方法

在我们的示例应用程序中，应用 jQuery 的最佳起点是 CSS 领域。使用 jQuery 的 CSS 相关方法，我们可以显著改善内容的显示效果。清单 20-14 展示了一个将 jQuery 选择器和 CSS 方法结合应用于 HTML 表格的示例。

*清单 20-14. 使用一些 jQuery CSS 方法*

```cshtml
@using MvcApp.Models;

@model IEnumerable<Summit>

@{
    ViewBag.Title = "List of Summits";
}

@if (false) {
    <script src="../../Scripts/jquery-1.5.1-vsdoc.js" type="text/javascript"></script>
}

<script type="text/javascript">
    $(document).ready(function () {
        $('table').addClass('summitTable');
        $('tr:even').css('background-color', 'silver');
        $(':submit[value="Reset"], a:contains("Add")')
            .css('float', 'left')
            .css('margin', '5px');
    });
</script>

<h4>Summits</h4>
<table>
    <thead>
        <tr><th>Name</th><th>Height</th><th/></tr>
    </thead>
    @foreach (Summit s in Model) {
        <tr>
            <td>@s.Name</td>
            <td>@s.Height</td>
            <td>
                @using (Html.BeginForm("DeleteSummit", "Home")) {
                    @Html.Hidden("name", @s.Name)
                    <input type="submit" value="删除" />
                }
            </td>
        </tr>
    }
</table>
@Html.ActionLink("添加", "AddSummit")
@using (Html.BeginForm("重置峰会", "Home")) {
    <input type="submit" value="重置" />
}
```

这是我们最后一次展示整个视图。从现在开始，我们将只列出 jQuery 脚本，因为视图的其余部分在不同示例之间不会发生变化。

该列表包含三个与 CSS 相关的操作。第一个操作如下：

```javascript
$('table').addClass('summitTable');
```

`addClass` 方法向选中的元素添加一个 CSS 类，在本例中，是向 `table` 元素添加。我们在 `Site.css` 文件中定义了 `summitTable` 类，该文件在布局中被引用，具体如下：

```css
.summitTable
{
    border: thin solid black;
    margin: 5px;
}
```

`addClass` 方法不会检查 `summitTable` 类是否存在；它只是操作元素，以便添加 `class` 属性，如下所示：

```html
<table class="summitTable">
```

下一个语句执行的是所谓的“斑马纹”效果。这是一种流行的效果，可以提高网格的可读性：

```javascript
$('tr:even').css('background-color', 'silver');
```

`css` 方法修改选中元素的 `style` 属性，为指定的样式属性（`background-color`）设置值（`silver`）。此语句中的选择器选中了偶数行的 `tr` 元素。在基于零的计数系统中，零是偶数，这意味着索引为 0、2、4、6 等的表格行会被修改，如下所示：

```html
<tr style="background-color: silver; ">
```

### 使用 jQuery 方法重载

许多 jQuery 方法都有多个重载版本，这些版本接受不同数量的参数。例如，当 `css` 方法只使用一个参数时，如下所示：

```javascript
$('tr:first').css('background-color')
```

那么该方法仅返回指定样式元素的当前值，在本例中，是 `background-color` 的值。然后，这个值可以作为参数传递给其他方法，如下所示：

```javascript
$('tr').css('background-color', $('tr:first').css('background-color'))
```

这会将所有 `tr` 元素的 `background-color` 设置为与第一个 `tr` 元素相同。

最后一个语句演示了我们可以将 jQuery 方法链式调用，如下所示：

```javascript
$(':submit[value="重置"], a:contains("添加")')
    .css('float', 'left')
    .css('margin', '5px');
```

此示例中的选择器匹配页面底部的两个元素：`添加`链接和`重置`按钮。我们通过对前一次 `css` 方法调用的结果再次应用 `css` 方法，为两种不同的样式设置了值。方法链式调用是“流畅 API”的关键特征之一，它可以使编码更简单，代码更易读。大多数 jQuery 方法都会返回一个 jQuery 元素集合，可以在此基础上调用更多方法。我们的示例只展示了两个与 CSS 相关的方法。表 20-7 描述了 jQuery 支持的最有用的 CSS 相关方法。

![图片 206](img/index-684_1.png)

**表 20-7.** jQuery CSS 方法

| 方法 | 描述 |
|--------|-------------|
| `addClass('myClass')` | 将指定的类名添加到选中元素的 `class` 属性中 |
| `hasClass('myClass')` | 如果任何选中的元素已被分配了指定的类，则返回 `true` |

| `removeClass('myClass')` | 从选中元素的 `class` 属性中移除指定的类名 |

| `toggleClass('myClass')` | 如果指定的类不存在则添加，否则移除 |

| `css('property', 'value')` | 将指定的属性和值添加到选中元素的 `style` 属性中 |

虽然在文档加载时操作 CSS 可能很有用，但这些方法通常与 jQuery 事件结合使用，以响应事件的发生来改变 HTML 元素的外观；有关 jQuery 如何处理事件的更多详细信息，请参阅本章后面的“使用 jQuery 事件”部分。图 20-6 显示了清单 20-14 中的脚本执行 CSS 更改后的效果。

*图 20-6.* 使用 jQuery 操作 CSS