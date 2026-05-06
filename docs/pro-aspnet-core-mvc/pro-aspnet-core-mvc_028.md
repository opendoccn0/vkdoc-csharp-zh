# 默认搜索顺序与模型绑定特性

默认搜索顺序并非总是有用，原因可能是你希望数据始终来自请求的特定部分，或者你想使用默认情况下不会被搜索的数据源。模型绑定功能包含一组特性，用于覆盖默认的搜索行为，如表 26-3 所述。

**表 26-3.** 模型绑定源特性

| 名称 | 描述 |
| --- | --- |
| `FromForm` | 此特性用于选择表单数据作为绑定数据的来源。默认情况下，参数名称用于定位表单值，但可以通过`Name`属性更改，从而指定不同的名称。 |
| `FromRoute` | 此特性用于选择路由系统作为绑定数据的来源。默认情况下，参数名称用于定位路由数据值，但可以通过`Name`属性更改，从而指定不同的名称。 |
| `FromQuery` | 此特性用于选择查询字符串作为绑定数据的来源。默认情况下，参数名称用于定位查询字符串值，但可以通过`Name`属性更改，从而指定不同的查询字符串键。 |
| `FromHeader` | 此特性用于选择请求头作为绑定数据的来源。默认情况下，参数名称用作请求头名称，但可以通过`Name`属性更改，从而指定不同的请求头名称。 |
| `FromBody` | 此特性用于指定请求正文应作为绑定数据的来源，当你希望从非表单编码的请求（例如 API 控制器中的请求）接收数据时，需要使用此特性。 |

## 选择标准绑定源

`FromForm`、`FromRoute`和`FromQuery`特性允许你指定模型绑定数据将从标准位置之一获取，而不遵循常规的搜索顺序。在本章前面，我使用了以下 URL：

```
/Home/Index/3?id=1
```

此 URL 包含两个可能的值，可用于`Home`控制器上`Index`操作方法的`id`参数。路由系统会将 URL 的最后一段分配给一个名为`id`的变量（该变量在`Startup`类的 URL 模式中定义），而查询字符串也包含一个`id`值。默认的搜索模式意味着模型绑定数据将从路由数据中获取，而查询字符串将被忽略。

为了改变这种行为，在清单 26-31 中，我将`FromQuery`特性应用于操作方法。为简化示例，我还删除了之前示例中定义的所有其他操作方法。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index([FromQuery] int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
}
}
```

**清单 26-31.** 在`HomeController.cs`文件中为模型绑定选择查询字符串

我已将`FromQuery`特性应用于`id`参数，这意味着当模型绑定过程查找`id`数据值时，将仅使用查询字符串。

> **提示：** 在指定模型绑定源（如查询字符串）时，你仍然可以绑定复杂类型。对于参数类型中的每个简单属性，模型绑定过程将查找具有相同名称的查询字符串键。

## 使用请求头作为绑定源

`FromHeader`特性允许将 HTTP 请求头用作绑定数据的来源。在清单 26-32 中，我向`Home`控制器添加了一个简单的操作方法，该方法接收一个参数，该参数绑定自标准 HTTP 请求头中的数据。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index([FromQuery] int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
public string Header([FromHeader]string accept) => $"Header: {accept}";
}
}
```

**清单 26-32.** 在`HomeController.cs`文件中从 HTTP 请求头进行模型绑定

`Header`操作方法定义了一个`accept`参数，其值将从当前请求的`Accept`请求头中获取，并作为方法结果返回。如果你运行应用程序并请求`/Home/Header` URL，你将看到类似如下的结果（尽管具体结果可能因你使用的浏览器而异）：

```
Header: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
```

并非所有 HTTP 请求头名称都能通过依赖操作方法参数的名称轻松选择，因为模型绑定系统不会将 C#命名约定转换为 HTTP 请求头所使用的命名约定。在这些情况下，你必须使用`Name`属性配置`FromHeader`特性，以指定请求头的名称，如清单 26-33 所示。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index([FromQuery] int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
public string Header([FromHeader(Name = "Accept-Language")] string accept)
=> $"Header: {accept}";
}
}
```

**清单 26-33.** 在`HomeController.cs`文件中指定请求头的名称

我不能将`Accept-Language`用作 C#参数的名称，并且模型绑定器不会自动将`AcceptLanguage`这样的名称转换为`Accept-Language`以匹配请求头。相反，我使用了`Name`属性来配置特性，使其匹配正确的请求头。如果你启动应用程序并请求`/Home/Header` URL，你将看到类似如下的响应，该响应将根据你的区域设置而变化：

```
Header: en-US,en;q=0.8
```

## 从请求头绑定复杂类型

尽管这是一个不常见的需求，但你可以通过将`FromHeader`特性应用于模型类的属性，使用请求头值绑定复杂类型。作为示例，我在`Models`文件夹中添加了一个名为`HeaderModel.cs`的文件，并定义了清单 26-34 中所示的类。

```
using Microsoft.AspNetCore.Mvc;
namespace MvcModels.Models {
public class HeaderModel {
[FromHeader]
public string Accept { get; set; }
[FromHeader(Name = "Accept-Language")]
public string AcceptLanguage { get; set; }
[FromHeader(Name = "Accept-Encoding")]
public string AcceptEncoding { get; set; }
}
}
```

**清单 26-34.** `Models`文件夹中`HeaderModel.cs`文件的内容

此类定义了三个属性，每个属性都使用了`FromHeader`特性进行修饰。我在其中两个特性上使用了`Name`属性，以指定无法表示为 C#参数名称的请求头名称。在清单 26-35 中，我更新了`Home`控制器中的`Header`操作方法，使其接收一个`HeaderModel`对象。



```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index([FromQuery] int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
public ViewResult Header(HeaderModel model) => View(model);
}
}
```
**清单 26-35** 在 `HomeController.cs` 文件中使用 `HeaderModel` 类

为了完成示例，我在 `Views/Home` 文件夹中添加了一个名为 `Header.cshtml` 的视图文件，并添加了如**清单 26-36** 所示的标记。

```html
@model HeaderModel
@{
ViewBag.Title = "Headers";
Layout = "_Layout";
}

Accept:@Model.Accept
Accept-Encoding:@Model.AcceptEncoding
Accept-Language:@Model.AcceptLanguage
```
**清单 26-36** `Views/Home` 文件夹中 `Header.cshtml` 文件的内容

模型绑定过程会检查复杂类型的属性，寻找**表 26-3** 中描述的属性。这使我能够使用 `FromHeader` 属性定义一个复杂类型，其属性通过请求头进行模型绑定。运行应用程序并请求 `/Home/Header` URL 即可看到效果，结果如图 26-10 所示。

![A338050_6_En_26_Fig10_HTML.jpg](img/A338050_6_En_26_Fig10_HTML.jpg)

**图 26-10** 从请求头进行复杂类型的模型绑定

## 使用请求体作为绑定源

并非所有客户端发送的数据都以表单数据形式发送，例如当 JavaScript 客户端向 API 控制器发送 JSON 数据时。`FromBody` 属性指定应对请求体进行解码，并将其用作模型绑定数据的来源。在**清单 26-37** 中，我添加了新的 `Body` 操作方法，演示了其工作原理。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index([FromQuery] int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
public ViewResult Header(HeaderModel model) => View(model);
public ViewResult Body() => View();
[HttpPost]
public Person Body([FromBody]Person model) => model;
}
}
```
**清单 26-37** 在 `HomeController.cs` 文件中添加操作方法

我为接受 `POST` 请求的 `Body` 方法的参数添加了 `FromBody` 属性，这意味着请求体内容将被解码并用于模型绑定。正如我在第 20 章中解释的，MVC 拥有一个可扩展的数据格式处理系统，但默认情况下仅配置为处理 JSON 数据。

接下来，我编辑了 `bower.json` 文件，向应用程序添加 jQuery，如**清单 26-38** 所示。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "3.3.6",
"jquery": "2.2.4"
}
}
```
**清单 26-38** 向 `bower.json` 文件添加 jQuery

为了向操作方法提供所需的数据，我在 `Views/Home` 文件夹中添加了一个名为 `Body.cshtml` 的文件，并添加了如**清单 26-39** 所示的内容。

```html
@{
ViewBag.Title = "Address";
Layout = "_Layout";
}
@section scripts {

$(document).ready(function () {
$("button").click(function (e) {
$.ajax("/Home/Body", {
method: "post",
contentType: "application/json",
data: JSON.stringify({
firstName: "Bob",
lastName: "Smith"
}),
success: function (data) {
$("#firstName").text(data.firstName);
$("#lastName").text(data.lastName);
}
});
});
});

}

First Name:
Last Name:

Submit
```
**清单 26-39** `Views/Home` 文件夹中 `Body.cshtml` 文件的内容



为简化起见，此视图包含一些内联 JavaScript 代码，这些代码使用 jQuery 在点击 `button` 元素时向 `/Home/Body` URL 发送包含 JSON 数据的 HTTP `POST` 请求。服务器对使用模型绑定创建的对象进行编码，并将其以 JSON 格式发送回客户端。你可以通过运行应用程序、请求 `/Home/Body` URL 并点击 Submit 按钮来查看效果，如图 26-11 所示。

![A338050_6_En_26_Fig11_HTML.jpg](img/A338050_6_En_26_Fig11_HTML.jpg)

图 26-11. 使用请求体进行模型绑定

**提示**

并非所有 JavaScript 客户端代码都需要使用 `FromBody` 属性。在此示例中，我必须避免使用 jQuery 的便捷方法来发送 Ajax `POST` 请求，因为它会将数据编码为表单数据。相反，我必须使用另一种允许我发送 JSON 数据的方法。

`FromBody` 属性只能用于对一个操作方法参数进行模型绑定，如果对单个方法多次使用该属性，则会抛出异常。如果需要从请求体创建多个模型对象，则必须创建一个包含所有所需属性的简单数据传输类，并使用它包含的数据在操作方法内部创建所需的对象。

