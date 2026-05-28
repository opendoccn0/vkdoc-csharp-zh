# 十四、了解参数和模型绑定

在 MVC 框架中，模型绑定是用于从 HTTP 请求中提取值的过程，以便为调用动作方法所需的参数提供值。在 Web API 中，有两个过程完成这项工作：参数绑定和模型绑定。它们的工作方式与 MVC 框架中模型绑定的工作方式大致相同，但是它们被优化以提高 web 服务请求处理的性能——这意味着与您习惯使用的方法有一些重要的不同。

在任何复杂的 Web API 项目中，您将花费大量时间处理参数和模型绑定过程。关于这些如何工作有很多细节，这是一系列章节中的第一章，深入研究这些细节，解释所有内容如何组合在一起，并演示如何解决常见的绑定问题。

在这一章中，我将解释参数和模型绑定过程之间的区别，并演示它们在默认情况下是如何工作的。在《T2》第 15 章中，我深入探讨了简单类型——比如`int`和`string`值——是如何处理的细节。在[第 16 章](16.html)和[第 17 章](17.html)中，我对复杂类型做了同样的处理。在这个过程中，我描述了定制参数和模型绑定过程的不同方法，在第 17 章的结尾，我演示了如何用你自己设计的方法完全替换它们（尽管，正如我解释的，没有什么理由这样做）。表 [14-1](#Tab1) 总结了本章内容。

表 14-1。Chapter Summary

<colgroup><col> <col> <col></colgroup>

| 问题 | 解决办法 | 列表 |
| --- | --- | --- |
| 使用参数或模型绑定来查找请求中的数据值。 | 用简单或复杂类型参数定义一个操作方法。 | 1–5, 8–13 |
| 在 POST 请求中查找简单数据类型的值。 | 确保客户端在 URL 中包括参数值，或者在 URL 中，以便可以通过查询字符串访问这些值，或者在路由数据中。 | 6–7 |
| 从请求 URL 读取复杂类型值。 | 将`FromUri`属性应用于参数。 | 14, 15 |
| 从请求体中读取简单类型值。 | 将`FromBody`属性应用于参数。 | 16–17 |
| 对给定类型的所有参数应用`FromUri`或`FromBody`属性的效果。 | 用`BindWithAttribute`扩展方法创建一个参数绑定规则。 | 18–20 |
| 直接从 HTTP 请求中获取数据值，而不使用参数和模型绑定功能。 | 使用属性和扩展方法来访问 URL 和请求正文。 | 21–25 |

## 准备示例项目

我将继续使用我在前面章节中开发的`ExampleApp`项目。我正在使用这个项目从我定义的一些现有功能中获益，比如引用我需要的所有 JavaScript 和 CSS 文件的 shared Razor 布局，但是我暂时不会使用应用中处理`Product`模型和 Web API `Products`控制器的部分。

### 创建控制器

我需要定义一个不遵循 RESTful 约定的新 web 服务，这样我就可以将参数和模型绑定过程与其他 Web API 特性分开。我在`Controllers`文件夹中添加了一个名为`BindingsController.cs`的类文件，并用它来定义如清单 14-1 所示的 Web API 控制器。

清单 14-1。`BindingsController.cs` 文件的内容

```csharp
using System.Web.Http;
using ExampleApp.Models;

namespace ExampleApp.Controllers {
    public class BindingsController : ApiController {
        private IRepository repo;
        public BindingsController(IRepository repoArg) {
            repo = repoArg;
        }
        [HttpGet]
        [HttpPost]
        public int SumNumbers(int first, int second) {
            return first + second;
        }
    }
}
```

`Bindings`控制器定义了一个名为`SumNumbers`的动作方法，该方法采用两个`int`参数，这两个参数相加后得到结果。因为这是一个简单的——而不是 RESTful 的——web 服务，所以我必须应用`HttpGet`和`HttpPost`属性，以便 HTTP GET 和 POST 请求可以将 action 方法作为目标。（我在第 22 章中解释了这些属性在 Web API 中是如何工作的，以及为什么 RESTful web 服务不需要使用这些属性。）

### 创建客户端

我需要一个客户端来使用新的 web 服务。我从给`Home`控制器添加一个动作方法开始，如清单 14-2 所示。

清单 14-2。在 `HomeController.cs` 文件中添加操作方法

```csharp
using System.Web.Mvc;
using ExampleApp.Models;

namespace ExampleApp.Controllers {
    public class HomeController : Controller {
        IRepository repo;
        public HomeController(IRepository repoImpl) {
            repo = repoImpl;
        }
        // ...other action methods omitted for brevity...
        public ActionResult Bindings() {
            return View();
        }
    }
}
```

`Bindings`动作方法呈现默认的 Razor 视图。清单 14-3 显示了我在`Views/Home`文件夹中创建的`Bindings.cshtml`视图文件的内容。

清单 14-3。`Views/Home` 文件夹中 `Bindings.cshtml` 文件的内容

```html
@{ ViewBag.Title = "Bindings"; }
@section Scripts { <script src="∼/Scripts/bindings.js"></script> }
<div class="alert alert-success" data-bind="css: { 'alert-danger': gotError }">
    <span data-bind="text: response()"></span>
</div>
<div class="form-group">
    <label>First Number</label>
    <input class="form-control" data-bind="value: viewModel().first" />
</div>
<div class="form-group">
    <label>Second Number</label>
    <input class="form-control" data-bind="value: viewModel().second" />
</div>
<button class="btn btn-primary" data-bind="click: sendRequest">Send Request</button>
```

该视图包含 HTML 表单元素，用于收集要发送给 web 服务的值，还包含一个按钮，用于通过 Knockout `click`绑定触发一个名为`sendRequest`的函数。

我已经包含了一个用 Bootstrap `alert`类设计的`div`元素，它将显示请求的结果，使用一个敲除`css`绑定来改变错误发生时的颜色。我在添加到`Scripts`文件夹的`bindings.js` JavaScript 文件中定义了绑定（以及它们所应用的视图模型）。清单 14-4 显示了 JavaScript 文件的内容。

清单 14-4。`Scripts` 文件夹中 `bindings.js` 文件的内容

```javascript
var viewModel = ko.observable({ first: 2, second: 5 });
var response = ko.observable("Ready");
var gotError = ko.observable(false);
var sendRequest = function () {
    $.ajax("/api/bindings/sumnumbers", {
        type: "GET",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
```

`}`

`});`

`};`

`$(document).ready(function () {`

`ko.applyBindings();`

`});`

> **Tip**
>
> 为了多样化，我在 jQuery `ready`函数中只包含了对 Knockout `applyBindings`方法的调用。出于习惯，我通常将所有 jQuery 代码放在`ready`函数中，但是当使用 Knockout 时，只有`applyBindings`方法不能被调用，直到浏览器处理完 HTML 文档。

JavaScript 文件定义了清单 14-3 所示的剔除绑定所需的可观察项，以及将由`button`元素上的`click`绑定调用的`sendRequest`函数。

> **Tip**
>
> 我必须将动作方法指定为 URL 的一部分，因为我没有遵循`Bindings`控制器中的 RESTful 约定。我在[的第 20 章](20.html)和[的第 21 章](21.html)中解释了如何通过 Web API 路由系统来管理这个约定，但是对于本章的目的，知道我必须使用`/api/bindings/sumnumbers`作为 Ajax 请求的 URL 就足够了。

### 添加新路线

对于本章中的一些例子，我需要定义一个新的 URL 路由，让我用这样的 URL 指向`Bindings`控制器中的`SumNumbers`动作方法:

`http://localhost:29844/api/bindings/sumnumbers/10/12`

为了实现这一点，我在`WebApiConfig.cs`文件中添加了一条新的路径，如清单 14-5 所示。我在第 20 章和第 21 章中解释了 Web API URL 路由是如何工作的，但是现在你可以从清单中看到从段变量中获取值的工作方式就像在 MVC 框架中一样。除了定义新的 URL 路由，我还删除了前一章中配置媒体类型格式化器的代码。

**清单 14-5。整理 WebApiConfig.cs 文件并定义新的 URL 路由**

```csharp
using System.Web.Http;
using ExampleApp.Infrastructure;

namespace ExampleApp {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.DependencyResolver = new NinjectResolver();
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "Api with extension",
                routeTemplate: "api/{controller}.{ext}/{id}",
                defaults: new {
                    id = RouteParameter.Optional,
                    ext = RouteParameter.Optional
                }
            );
            config.Routes.MapHttpRoute(
                name: "Binding Example Route",
                routeTemplate: "api/{controller}/{action}/{first}/{second}"
            );
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

### 测试示例应用

为了测试新的 web 服务，启动应用并导航到`/Home/Bindings` URL。在`input`元素中输入两个数字，然后单击 Send Request 按钮。jQuery 将发送一个 Ajax 请求，目标是`Bindings`控制器中的`SumNumbers`动作方法，并在到达时显示结果，如图 [14-1](#Fig1) 所示。

![A978-1-4842-0085-8_14_Fig1_HTML.jpg](img/A978-1-4842-0085-8_14_Fig1_HTML.jpg)

**图 14-1。Testing the example application**

## 了解默认绑定行为

参数绑定和模型绑定都从请求中提取数据，以便它可以用作调用操作方法的参数。结果是您可以定义接受。NET 类型作为参数，让 Web API 在幕后操心如何为它们获取值。

使用参数和模型绑定可以确保一致地从请求中提取动作方法参数的值，使用可以在整个应用中应用的代码，但是 Web API 不会让您在 Web 服务中使用任何一种绑定。另一种方法是直接从`HttpRequestMessage`对象中获得你需要的数据值，但是这可能是笨拙的、重复的、容易出错的，并且阻止你从模型验证等特性中受益，我在第 18 章中描述了这些特性。我将在本章后面的“手动获取请求值”一节中向您展示如何在不使用绑定的情况下从请求中获取数据值。

> **Note**
>
> 严格来说，术语参数描述了方法或函数接受的变量的定义，而实参是调用方法或函数时该变量的值。实际上，这些术语可以互换使用。

在接下来的小节中，我将描述参数和模型绑定的默认行为。我解释了这两个绑定过程之间的关系，解释了各自的使用时间，并向您展示了绑定问题的最常见原因。表 [14-2](#Tab2) 将默认绑定行为放在上下文中。

> **Note**
>
> 我详细解释了默认的绑定行为，并把重点放在您将会遇到的两个最常见的陷阱上。我对常见问题的关注可能会让您觉得参数和模型绑定的用途有限，但事实并非如此。事实上，您可以控制和定制这两个进程的工作方式，以解决几乎任何情况，但有效地做到这一点需要对绑定进程在默认情况下的工作方式以及改变行为有助于避免的陷阱有一个坚实的理解。我在第 15、16 和 17 章中深入探讨了这两个过程是如何工作的细节。

**表 14-2。Putting the Default Binding Behavior in Context**

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | 参数和模型绑定从请求中定位动作方法参数的值，简化了处理客户端发送的数据的过程。 |
| 你应该什么时候使用它？ | 当您定义具有参数的操作方法时，会自动使用绑定。 |
| 你需要知道什么？ | 参数绑定用于定位简单。NET 类型，但将只使用请求 URL 这样做。模型绑定用于创建复杂的。NET 类型，但将只使用请求体来这样做。这是默认行为—有关如何更改用于绑定的数据源的详细信息，请参见“执行绑定定制”一节。 |

### 了解参数绑定

当参数是简单类型时，使用参数绑定，这意味着它是一个`TimeSpan`、`DateTime`或`Guid`对象或。网络原语类型:`string`、`char`、`bool`、`int`、`uint`、`byte`、`sbyte`、`short`、`ushort`、`long`、`ulong`、`float`、`double`、`decimal`。

默认情况下，参数绑定仅从请求 URL 获取值，这意味着有两个数据值来源:被请求的 URL 中的路由段和查询字符串。考虑一下`BindingsController`类中的`SumNumbers`方法。

```csharp
...
[HttpGet]
public int SumNumbers(int first, int second) {
    return first + second;
}
...
```

action 方法的两个参数都是`int`值，因此 Web API 将使用参数绑定从响应中提取值。有两种不同风格的 URL 可用于定位`SumNumbers`方法并为`first`和`second`参数指定一个值，如表 [14-3](#Tab3) 所示。

**表 14-3。The URLs That Will Target the Action Method**

| 统一资源定位器 | 描述 |
| --- | --- |
| `/api/bindings/sumnumbers/10/12` | 参数的值从 URL 路由信息中获得(我在[第 20 章](20.html)和[第 21 章](21.html)中描述了这些信息)。 |
| `/api/bindings/sumnumbers?first=10&second=12` | 参数的值从查询字符串中获得。 |

表 [14-3](#Tab3) 中的第一个 URL 需要我在清单 14-5 中定义的 URL 路由，测试它最简单的方法是使用 Postman。向`/api/bindings/sumnumbers/10/12` URL 发送一个 GET 请求，参数绑定过程将分配`10`和`12`作为动作方法参数的值，返回结果 22。

OF SIMPLE VALUES

如果使用 Postman 向`/api/bindings/sumnumbers/10/12` URL 发送 GET 请求，会看到 web 服务返回的结果只是`22`。这个结果经过了我在[第 13 章](13.html)中描述的标准媒体类型格式化过程，并被格式化为 JSON。它看起来就像来自 action 方法的未改变的结果，因为 JSON 简洁地表达了简单的值，不需要额外的打包。

如果您使用 `Google Chrome` 请求相同的 URL，将使用 `XML` 媒体类型格式化器，因为 `Chrome` 更喜欢通过 `JSON` 接收 `XML`。以下是您将收到的结果:

```xml
<int xmlns="http://schemas.microsoft.com/2003/10/Serialization/">
22
</int>
```

使用 `JSON` 越多，就会越明白为什么它已经取代了 web 应用中冗长的 `XML`:`JSON` 更简单、更简洁、更容易使用。

第一个 URL 是您在 `MVC` 应用中熟悉的格式，在 `MVC` 应用中，创建一个易于用户理解和直接操作的 URL 模式是一个很好的实践。并非所有用户都想直接输入 URL，但那些想直接输入的用户可以从这样的 URL 开始:

`/api/bindings/sumnumbers/10/12`

通过一点实验，我们发现改变最后两个 URL 段可以直接进行计算。

支持简单和可编辑的 URL 在 `Web API` 中也很重要，因为它允许用户直接使用 `Web` 服务，但是当您实现基于浏览器的客户端时，您通常会依赖表 [14-3](#Tab3) 中的第二种 URL，因为 `jQuery` 使得将 `JavaScript` 对象和剔除观察值转换为查询字符串变得简单。考虑我在`bindings.js`文件中定义的`sendRequest`方法。

```javascript
var sendRequest = function () {
    $.ajax("/api/bindings/sumnumbers", {
        type: "GET",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
```

`jQuery` 获取分配给`data`设置属性的对象，并生成一个包含它定义的每个属性的名称和值的字符串。我在`bindings.js`文件中使用的`viewModel`物体是一个可观察的击昏物体。为了获得 `jQuery` 可以通过`data`设置处理的对象，我调用带括号的可观察名称:`viewModel()`。这将返回一个具有`first`和`second`属性的对象，然后由 `jQuery` 对其进行编码，以生成如下所示的字符串:

`first=10&second=20`

`jQuery` 使用请求中使用的 `HTTP` 动词来决定如何使用编码的字符串。对于 `GET` 请求，编码字符串用作 URL 查询字符串，创建如下请求 URL:

`/api/bindings/sumnumbers?first=10&second=20`

### 了解参数绑定陷阱

默认情况下，参数绑定将只从 URL 中提取值，这导致了最常见的绑定问题:试图从请求体绑定简单类型。出现这个问题通常是因为 `jQuery` 根据 `HTTP` 动词调整了使用从`data`设置生成的字符串的方式。对于 `GET` 请求，字符串作为查询字符串附加到 URL，这与参数绑定的工作方式相匹配。对于其他 `HTTP` 动词，`jQuery` 将数据字符串放在请求体中。为了演示这个问题，我改变了客户端在`sendRequest`函数中使用的 `HTTP` 动词，如清单 14-6 所示。

**清单 14-6。在 `bindings.js` 文件中使用不同的 `HTTP` 谓词**

```javascript
var sendRequest = function () {
    $.ajax("/api/bindings/sumnumbers", {
        type: "POST",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
```

当您使用清单中显示的代码提交请求时，`jQuery` 会将请求发送到没有任何查询字符串的`/api/bindings/sumnumbers` URL，并在请求体中包含编码字符串。下面是 `jQuery` 发送的请求的快照:

```
POST http://localhost:29844/api/bindings/sumnumbers
Host: localhost:29844
Connection: keep-alive
Content-Length: 16
Accept: */*
Origin: http://localhost:29844
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64) ...(truncated)
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Referer: http://localhost:29844/Home/Bindings
Accept-Encoding: gzip,deflate,sdch
Accept-Language: en-GB,en-US;q=0.8,en;q=0.6
Cookie: __RequestVerificationToken=XuxQqvAa36- ...(truncated)
first=2&second=20
```

我突出显示了数据字符串，其格式与查询字符串相同。但是，由于参数绑定只对 URL 中包含的数据起作用，所以`SumNumbers`操作方法所需的`first`和`second`参数的值将不会被定位，从而产生如图 [14-2](#Fig2) 所示的响应。

![A978-1-4842-0085-8_14_Fig2_HTML.jpg](img/A978-1-4842-0085-8_14_Fig2_HTML.jpg)

**图 14-2。**

Parameter binding works only on the request URL Tip

我使用 `Fiddler` 捕获了请求的细节，这是一个优秀的 web 调试代理，可以从 [`www.telerik.com/fiddler`](http://www.telerik.com/fiddler) 免费获得。`Google Chrome` `F12` 工具提供了请求的细节，但不会让您看到原始内容。

web 服务返回 `404`(未找到)响应，因为由`Bindings`控制器定义的唯一动作方法有一个无法与请求匹配的签名。我在第 19 章的[中提到了 `Web API` 动作方法选择的过程，并在第 22 章](19.html)的[中对其进行了深入描述，但是对于本章来说，只要知道如果参数绑定过程所需的数据在请求体中，请求就不会以动作方法为目标就足够了。](22.html)

在大多数复杂的 `Web API` 项目中，这个问题会在某个时候出现，要么是因为您需要更改用于特定类型请求的动词，要么是因为您想要发出针对接收简单数据类型的操作方法的 `POST` 或 `DELETE` 请求。有两种方法可以解决这个问题。第一种方法是将对应于简单数据类型操作方法参数的值显式添加到查询字符串中，而不是让 `jQuery` 为您处理数据。清单 14-7 显示了在`sendRequest`函数中使用这项技术所需的改变。

**清单 14-7。在 `bindings.js` 文件中显式设置查询字符串**

```javascript
var sendRequest = function () {
    $.ajax("/api/bindings/sumnumbers?" + $.param(viewModel()), {
        type: "POST",
        //data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
```

`gotError(true);`

`response(jqXHR.status + " (" + jqXHR.statusText + ")");`

`}`

`});`

`};`

`...`

我已经注释掉了`data`设置，并更改了请求将被发送到的 URL，以包含一个问号和编码字符串。我必须使用 jQuery `$.param`方法对字符串进行显式编码，该方法将一个对象作为其参数，并返回一个适合在查询字符串中使用的字符串(这与 jQuery 用于`data`设置的方法相同)。

第二种技术是让 jQuery 将数据放在主体中，并使用模型绑定来提取动作方法参数的值，覆盖默认行为。我在“执行绑定定制”一节中描述了这是如何工作的。

### 了解模型绑定

模型绑定是参数绑定的对应物，用于复杂类型——这意味着它用于我在上一节给出的列表之外的任何类型。默认情况下，参数绑定只对 URL 有效，而模型绑定只对请求体有效。

由于模型绑定只对复杂类型有效，所以我需要向示例应用添加一个模型类。清单 14-8 显示了我添加到`Models`文件夹中的`BindingModels.cs`类文件的内容。

清单 14-8。BindingModels.cs 文件的内容

```
namespace ExampleApp.Models {

public class Numbers {

public int First { get; set; }

public int Second { get; set; }

}

}
```

我定义的`Numbers`类有`First`和`Second`属性，它们对应于上一节中的简单类型参数。清单 14-9 显示了我是如何更新`SumNumbers`动作方法来使用`Numbers`类的。

清单 14-9。在 BindingsController.cs 文件中使用模型类

```
using System.Web.Http;

using ExampleApp.Models;

namespace ExampleApp.Controllers {

public class BindingsController : ApiController {

private IRepository repo;

public BindingsController(IRepository repoArg) {

repo = repoArg;

}

[HttpGet]

[HttpPost]

public int SumNumbers(Numbers calc) {

return calc.First + calc.Second;

}

}

}
```

我还更新了`bindings.js`文件中的`sendRequest`方法，以便客户端发送一个可以被模型绑定处理的请求，如清单 14-10 所示。

清单 14-10。在 bindings.js 文件中发送复杂类型

```
...

var sendRequest = function () {

$.ajax("/api/bindings/sumnumbers", {

type: "POST",

data: viewModel(),

success: function (data) {

gotError(false);

response("Total: " + data);

},

error: function (jqXHR) {

gotError(true);

response(jqXHR.status + " (" + jqXHR.statusText + ")");

}

});

};

...
```

Tip

请注意，这与清单 14-6 中导致参数绑定问题的请求配置是相同的，如果您查看 jQuery 发送给 web 服务的请求，您会发现它与我在上一节中展示的请求是相同的。在整个 web 服务开发过程中，您会看到一些基本的 HTTP 请求模式。

模型绑定不要求客户端了解动作方法所需的数据类型。相反，创建 action 方法所需类型的对象的所有工作都在 web 服务上执行。在这种情况下，客户端发送一个包含`first`和`second`属性值的请求，如下所示:

`first=2&second=5`

Web API 查看 URL 路由信息，并确定请求的目标是`SumNumbers`动作方法，这需要一个`Numbers`对象。因为`Numbers`是一个复杂类型，所以应用模型绑定过程将`first`和`second`值转换成一个`Numbers`实例。对于这样一个简单的对象，转换过程很简单。你创建了一个`Numbers`类的新实例，并给它定义的属性赋值，但是模型绑定过程可以用来处理更复杂的情况，正如我在第 16 章和 17 章[中描述的。](16.html)

#### 了解模型绑定陷阱

模型绑定的明显缺陷是它只能从请求体中的数据创建对象，这是最常见的参数绑定问题的反映。这意味着，默认情况下，您不能使用复杂类型参数从 GET 请求接收数据，但是我将在“执行绑定定制”一节中向您展示如何解决这个问题，尽管有一些限制。

第二个缺陷是模型绑定只能从请求体中提取一个对象。在 MVC 框架中，在请求处理开始之前，整个请求体被处理并存储在内存中。请求中的数据可以作为名称-值对的集合使用，可以根据需要创建任意多的对象，甚至可以从相同的数据项创建不同的对象。

在模型绑定过程之前，Web API 请求的主体不会被读入内存。相反，数据是以流的形式提供的，一旦模型绑定器从流中读取了数据，就不能再使用了。在本章和后面的章节中，我将向您展示许多不同的定制和控制模型绑定过程的方法，但是没有简单的方法可以绕过每个请求一个对象的限制。

当您需要扩展操作方法的功能时，通常会出现这个问题。为了演示，我在`BindingModels.cs`文件中定义了一个新的模型类，如清单 14-11 所示。

清单 14-11。向 BindingModels.cs 文件添加新类

```
namespace ExampleApp.Models {

public class Numbers {

public int First { get; set; }

public int Second { get; set; }

}

public class Operation {

public bool Add { get; set; }

public bool Double { get; set; }

}

}
```

在清单 14-12 中，我使用了新的`Operation`类来扩展`SumNumbers`动作方法。

清单 14-12。在 BindingsController.cs 文件中添加操作方法参数

```
using System.Web.Http;

using ExampleApp.Models;

namespace ExampleApp.Controllers {

public class BindingsController : ApiController {

private IRepository repo;

public BindingsController(IRepository repoArg) {

repo = repoArg;

}

[HttpGet]

[HttpPost]

public int SumNumbers(Numbers calc, Operation op) {

int result = op.Add ? calc.First + calc.Second :

calc.First - calc.Second;

return op.Double ? result * 2 : result;

}

}

}
```

我定义了一个新的`Operation`类，并更改了`SumNumbers`动作方法的签名，这样它就定义了`Numbers`和`Operation`参数。我使用`Operation`类属性在 action 方法中执行不同的计算，但是这个变化的重要部分是调用 action 方法现在需要两个复杂的类型参数。

在清单 14-13 中，您可以看到我对`bindings.js`文件所做的相应更改。`Operation`属性的值不会影响模型绑定过程，所以我已经为挖空可观察对象赋值，而没有给用户任何方法来更改这些值。

清单 14-13。在 bindings.js 文件中添加数据

```
var viewModel = ko.observable({ first: 2, second: 5, add: true, double: false });

var response = ko.observable("Ready");

var gotError = ko.observable(false);

var sendRequest = function () {

$.ajax("/api/bindings/sumnumbers", {

type: "POST",

data: viewModel(),
```

`success: function (data) {`
`gotError(false);`
`response("Total: " + data);`
`},`
`error: function (jqXHR) {`
`gotError(true);`
`response(jqXHR.status + " (" + jqXHR.statusText + ")");`
`}`
`});`
`};`
`$(document).ready(function () {`
`ko.applyBindings();`
`});`

尽管客户机现在将发送创建一个`Numbers`对象和一个`Operation`对象所需的所有数据值，但是限制每个请求体只能有一个对象将阻止这种情况发生。启动应用，导航到`/Home/Bindings`网址，点击发送请求按钮；您将看到如图 [14-3](#Fig3) 所示的响应。

![A978-1-4842-0085-8_14_Fig3_HTML.jpg](img/A978-1-4842-0085-8_14_Fig3_HTML.jpg)

图 14-3。Sending a request to an action method with two complex type arguments

我为`Operation`对象添加的值无关紧要，因为 Web API 会在调用`SumNumbers`方法之前抛出一个异常。我在[第 25 章](25.html)中解释了 Web API 如何处理异常，但如果你使用 Chrome F12 工具查看 Web 服务发回的响应，你会看到以下消息:

`Can't bind multiple parameters ('calc' and 'op') to the request's content.`

使用默认绑定行为解决此问题的唯一方法是创建一个包含操作方法所需的所有数据值的复杂类型，在这种情况下，是数值和应该对它们执行的操作细节的组合。这是一个糟糕的解决方案，因为它通过采用只是名称-值对的桶的类，破坏了能够在 action 方法中处理复杂类型的好处；你也可以直接从`HttpRequestMessage`对象开始工作。

也就是说，大多数 Web API 操作方法不采用多个复杂类型参数，Web 服务越 RESTful，就越有可能需要一个复杂参数。参数是要创建或修改的数据对象，处理请求所需的所有其他信息(例如用户的身份)通过请求头进行处理，这些请求头通过 Web API 的不同部分公开，而不是作为操作方法参数接收。(我在[第 23 章](23.html)和[第 24 章](24.html)中解释了用户认证和授权是如何执行的。)

## 执行绑定自定义

现在您已经看到了参数和模型绑定是如何工作的，我可以向您展示如何定制绑定过程，并解决我在上一节中描述的限制。在 Web API 中，将数据值绑定到动作方法参数是灵活的，并且功能齐全，但是它需要比 MVC 框架更多的工作来控制这个过程。在接下来的小节中，我将向您展示用于改变参数和模型绑定工作方式的日常定制。这些是调整现有行为的简单定制。在第 16 章和第 17 章[中，我将向您展示如何执行高级定制，以更深刻的方式改变绑定过程。表](17.html) [14-4](#Tab4) 将简单的绑定定制放在上下文中。

表 14-4。Putting the Simple Binding Customizations in Context

| 问题 | 回答 |
| --- | --- |
| 它们是什么？ | `FromUri`和`FromBody`属性可用于覆盖默认参数和模型绑定行为，并指定绑定数据的位置。可以使用绑定规则为应用中的所有 Web API 控制器创建相同的效果。 |
| 你应该什么时候使用它们？ | 当默认行为与您从客户端收到的请求中的数据位置不匹配时，请使用这些属性。 |
| 你需要知道什么？ | 这两种属性都有局限性。特别是，`FromBody`属性要求请求体采用只包含一个数据值的特定格式。`FromUri`属性更有用，但是应该谨慎使用，因为它会在客户端和 web 服务之间产生紧密耦合。 |

### 从请求 URL 绑定复杂类型

第一种定制是覆盖模型绑定的默认行为，以便从请求 URL 而不是主体中获取值。这种定制是通过将在`System.Web.Http`名称空间中定义的`FromUri`属性应用于从 URL 中的数据创建的参数来执行的。清单 14-14 显示了我如何将`FromUri`属性应用到由`Bindings`控制器中的`SumNumbers`动作方法定义的参数中。

清单 14-14。从 BindingsController.cs 文件中的请求 URL 获取复杂类型的值

```
[HttpGet]
[HttpPost]
public int SumNumbers([FromUri] Numbers calc, [FromUri] Operation op) {
    int result = op.Add ? calc.First + calc.Second :
        calc.First - calc.Second;
    return op.Double ? result * 2 : result;
}
```

我已经将`FromUri`属性应用于这两个参数，这意味着路由配置从 URL 段或查询字符串中提取的数据将用于设置将被传递给`SumNumbers`方法的`Numbers`和`Operation`对象的属性。清单 14-15 显示了在 POST 请求的查询字符串中包含数据的客户端代码。

清单 14-15。使用 bindings.js 文件中的查询字符串数据发出 POST 请求

```
var viewModel = ko.observable({ first: 2, second: 5, add: true, double: false });
var response = ko.observable("Ready");
var gotError = ko.observable(false);
var sendRequest = function () {
    $.ajax("/api/bindings/sumnumbers", {
        type: "GET",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
$(document).ready(function () {
    ko.applyBindings();
});
```

**Tip**

你可能注意到微软在属性的名称中使用了术语 URI，但是我使用的是 URL。根据 RFC 3986 的定义，所有的 URL 都是 URIs，当谈到 web 应用和 web 服务时，这两个术语都是正确的，但是 URL 被更广泛地使用和理解。微软坚持使用更通用的术语，有点迂腐。

您不需要在一个动作方法定义的所有复杂类型参数上使用`FromUri`属性，但是如果您混合和匹配用于不同参数的数据的位置，这通常是一个问题的迹象。有关详细信息，请参见“使用 FromUri 属性”侧栏。

**USING THE FROMURI ATTRIBUTE**

对于 GET 请求，`FromUri`属性应该应用于所有复杂数据类型参数，因为客户端希望将其数据放入查询字符串，正如您所看到的，这是 jQuery 将自动执行的操作。

对于其他 HTTP 动词，根本不应该使用`FromUri`属性。默认情况下，客户端会将其数据放入请求体，将`FromUri`属性应用于一些参数而不是其他参数意味着客户端必须知道 web 服务将在哪里寻找不同的信息，这导致了我在[第 4 章](04.html)中描述的紧耦合问题。

对非 GET 请求使用`FromUri`属性的一个常见原因是从 URL 创建可以使用模型绑定过程验证的对象，我在第 18 章的[中对此进行了描述。这种方法的问题是，客户端需要区分与主体中包含的数据项相关的模型错误和与 URL 的某些不透明方面相关的模型错误。](18.html)

我在 PUT 请求中最常看到这种情况，在这种情况下，修改后的对象包含在主体中，但从 URL 路由数据中提取一个复杂类型，用于验证 URL 的格式，并确保请求与存在的数据对象相关。最终的结果是，客户机需要 web 服务实现的详细知识，或者向用户显示关于 URL 结构的验证错误，这只是令人困惑。

使用 URL 路由(如[第 20 章](20.html)和[第 21 章](21.html)中所述)来加强 URL 结构，并使用标准 HTTP 状态代码来告知客户端请求何时无法处理(如[第 11 章](11.html)中所述)。

### 从请求体绑定简单类型

`FromBody`属性允许从请求体而不是 URL 获得简单类型。`FromBody`属性不能满足每个请求一个对象的限制，这意味着您可以从请求体中获得一个简单类型或一个复杂类型——这意味着您只能将该属性应用于单个 action 方法参数。如果您不止一次地应用了`FromBody`属性，或者在也有复杂类型参数的方法中使用了该属性，那么您将会收到一个`Can't bind multiple parameters`错误。

`FromBody`属性对于读取简单类型几乎没有用处，因为它从请求体读取值的方式非常有限。主体必须只包含一个值，并且必须以特定的方式编码。该属性在用于复杂类型时更有用，正如我在第十六章的[和第十七章](16.html)的[中所描述的。在清单 14-16 中，你可以看到我修改了`SumNumbers`动作方法，这样它定义了一个简单的类型参数，用`FromBody`属性修饰。](17.html)

清单 14-16。使用 BindingsController.cs 文件中的 FromBody 属性

```
[HttpGet]
[HttpPost]
public int SumNumbers([FromBody] int number) {
    return number * 2;
}
```

`SumNumbers`方法有一个名为`number`的`int`参数，用`FromBody`属性修饰。清单 14-17 显示了我对`bindings.js`文件中的`sendRequest`函数所做的修改，以创建一个针对`SumNumbers`方法新版本的请求。

清单 14-17。将 bindings.js 文件中的 FromBody 属性作为操作方法的目标

```
var sendRequest = function () {
    $.ajax("/api/bindings/sumnumbers", {
        type: "POST",
        data: {'': viewModel().first },
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
```

我使用`data`设置来编码具有单一属性和值的对象。我将属性的名称设置为空字符串(`''`)，该值是从视图模型的`first`属性中获得的(在这个例子中，我将忽略其他视图模型属性)。

假设`first`属性的值为 50:

```
=50
```

这是`FromBody`属性要求的格式。只能有一个值，不能赋值，必须以等号(`=`)为前缀。为了测试属性的使用，启动应用并在浏览器中导航到`/Home/Bindings`。输入 50—或您喜欢的任何其他数值—并单击 SendRequest 按钮。

当调用`SumNumbers`动作方法时，`FromBody`属性将导致从主体中获取`number`属性的值，产生如图 [14-4](#Fig4) 所示的结果。

![A978-1-4842-0085-8_14_Fig4_HTML.jpg](img/A978-1-4842-0085-8_14_Fig4_HTML.jpg)

图 14-4。Using the FromBody attribute to get a simple type value from a request body

属性并不像看起来那么无用。问题是支持该属性的默认 Web API 类不擅长处理这种请求。我将在[第 17 章](17.html)中向你展示如何增加`FromBody`属性的灵活性。

### 定义绑定规则

`FromUri`和`FromBody`属性让您指定绑定的数据源，但是它们需要应用于每个动作方法参数，这是您很容易忘记在整个应用中一致执行的事情。另一种方法是定义一个绑定规则，告诉 Web API 如何在整个应用中绑定特定类型的参数。

绑定规则系统允许大量的配置，在本章中，我将描述两个简单的规则，你可以创建它们，它们与使用`FromUri`和`FromBody`属性具有相同的效果，但是适用于应用中 Web API 控制器的所有特定类型的参数。

属性返回参数绑定规则的集合。绑定规则是在配置阶段添加到集合中的，然后用于确定如何获得参数值。(我在简化这个过程；我会在第 15 章中详细解释。)

当您定义一个新规则时，您需要定义一个方法，该方法接收一个动作方法参数的描述，并返回一个能够为其绑定值的对象。描述由一个`HttpParameterDescriptor`对象提供，绑定由一个`HttpParameterBinding`对象执行。我在[第 16 章](16.html)中详细描述了`HttpParameterDescriptor`和`HttpParameterBinding`，但是对于简单的规则，您可以使用在`System.Web.Http.Controllers`名称空间中定义的扩展方法，该方法对`HttpParameterDescriptor`类的实例进行操作，并创建一个`HttpParameterBinding`对象，该对象在整个应用中应用`FromUri`或`FromBody`属性。

清单 14-18 显示了使用扩展方法在`WebApiConfig.cs`文件中定义绑定规则。

清单 14-18。在 WebApiConfig.cs 文件中定义绑定规则

```
using System.Web.Http;
using ExampleApp.Infrastructure;
using System.Web.Http.Controllers;
using ExampleApp.Models;

namespace ExampleApp {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.DependencyResolver = new NinjectResolver();
            // ...other configuration statements omitted for brevity...
            config.ParameterBindingRules.Insert(0, typeof(Numbers),
                x => x.BindWithAttribute(new FromUriAttribute()));
        }
    }
}
```

清单中的新语句创建了一个绑定规则，告诉 Web API 所有的`Numbers`参数都应该被视为直接应用了`FromUri`属性。要创建一个简单的绑定规则，对由`HtppConfiguration.ParameterBindingRules`属性返回的集合使用`Insert`方法，如下所示:

```
config.ParameterBindingRules.Insert(0, typeof(Numbers),
    x => x.BindWithAttribute(new FromUriAttribute()));
```

集合中的规则是按顺序计算的，使用`Insert`方法可以控制如何执行绑定。复杂的绑定规则可以使用关于动作方法和包含它们的控制器的细粒度细节来匹配参数，但是对于简单的规则，最好将它们插入零位置，以确保没有其他规则优先。

`Insert`方法有三个参数:集合中新规则应该插入的位置、规则将应用的类型(在本例中为`Numbers`)以及一个接受`HttpParameterDescriptor`对象并返回`HttpParameterBinding`对象的函数。`BindWithAttribute`扩展方法回避了编写函数的需要。它获取您想要在规则中应用的属性的实例，并使用它为您创建一个`HttpParameterBinding`对象。

```
config.ParameterBindingRules.Insert(0, typeof(Numbers),
    x => x.BindWithAttribute(new FromUriAttribute()));
```

在这个例子中，我使用了一个`FromUriAttribute`类的实例。C# 中的约定是属性由类实现，这些类的名称结合了属性的名称和`Attribute`，因此`FromUri`属性由`FromUriAttribute`类实现，而`FromBody`属性由`FromBodyAttribute`类实现。

#### 更新控制器和客户端

定义了绑定规则后，我不再需要将属性直接应用于由`SumNumbers`动作方法定义的参数，如清单 14-19 所示。

清单 14-19。移除 BindingsController.cs 文件中的绑定属性

```
using System.Web.Http;
```

# Web API 参数绑定与手动请求处理

## 绑定规则与属性

将`FromUri`或`FromBody`属性应用于参数会覆盖绑定规则。您可以使用绑定规则来定义默认行为，然后针对特定参数对其进行更改。

因为我的绑定规则使用了`FromUri`属性，所以我更新了`bindings.js`文件中的`sendRequest`函数来发出 GET 请求，这样 jQuery 将使用数据对象值来创建查询字符串，如清单 14-20 所示。我还更改了`data`属性，以便包含`viewModel`对象的所有属性，而不仅仅是我在上一节中发送的满足`FromBody`属性的单个值。

### 清单 14-20。在 bindings.js 文件中使用 GET 请求

```javascript
var sendRequest = function () {
    $.ajax("/api/bindings/sumnumbers", {
        type: "GET",
        data: viewModel(),
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
```

结果是由`SumNumbers`动作方法定义的`Numbers`参数——以及由 Web API 控制器中的动作方法定义的任何其他`Numbers`参数——将从 URL 中获得，或者从查询字符串中获得，或者从路由数据中获得。

## 手动获取请求值

现在，您已经看到了基本的参数和模式绑定功能是如何工作的，我将通过演示如何绕过这两个过程并直接从请求数据中获得您需要的数据来结束本章。

我的建议是尽可能地使用绑定特性，但是如果多代客户机使用不同的数据处理相同的操作方法，并且对 web 服务将如何处理这些数据有不同的预期，那么直接处理请求可能会很有用。

这不是您经常需要做的事情，尤其是因为很容易创建一个得不到所需数据的 web 服务，或者当请求的某个方面发生变化时会中断。但是我想证明将值绑定到参数是完全可选的，并且仅仅是为了使 web 服务开发更加简单和自然。如果您发现自己被绑定特性的怪异之处所困扰，知道有一种替代方法是很有帮助的。

为了准备这个例子，我将修改我在本章中使用的客户机，使它向同一个动作方法发送不同的请求，这样我就可以演示如何在 Web API 动作方法中直接处理请求数据，以确定收到了什么类型的请求，并适当地处理它。

在清单 14-21 中，您可以看到我对`Views/Home`文件夹中的`Bindings.cshtml`文件所做的更改。

### 清单 14-21。在 Bindings.cshtm 文件中扩展客户端

```html
@{ ViewBag.Title = "Bindings"; }
@section Scripts { <script src="∼/Scripts/bindings.js"></script> }
<div class="alert alert-success" data-bind="css: { 'alert-danger': gotError }">
    <span data-bind="text: response()"></span>
</div>
<button class="btn btn-primary" data-bind="click: sendRequest.bind($data, 'sum')">
    Send Sum Request
</button>
<button class="btn btn-primary" data-bind="click: sendRequest.bind($data, 'difference')">
    Send Difference Request
</button>
```

我删除了允许用户更改视图模型值的`input`元素，并定义了两个按钮，这两个按钮调用带有参数的`sendRequest`方法，该参数指示所需的请求类型，可以是`sum`或`difference`。在清单 14-22 中，您可以看到我如何使用参数来修改请求中发送的数据，这显示了我对`bindings.js`文件所做的修改。

### 清单 14-22。在 bindings.js 文件中发送不同的请求数据

```javascript
var viewModel = ko.observable({ first: 2, second: 5});
var response = ko.observable("Ready");
var gotError = ko.observable(false);

var sendRequest = function (requestType) {
    $.ajax("/api/bindings/sumnumbers", {
        type: "GET",
        data: requestType == "sum"
            ? viewModel() : {value1: viewModel().first, value2: viewModel().second },
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};

$(document).ready(function () {
    ko.applyBindings();
});
```

如果`sendRequest`函数收到的参数是`sum`，那么我发送一个包含属性`first`和`second`的请求。否则，我发送一个包含`value1`和`value2`属性的请求。分配给这些属性的值并不重要，重要的是将发送不同的数据属性。在清单 14-23 中，您可以看到我是如何更新了`SumNumbers` action 方法来接收这些请求的。

### 清单 14-23。直接在 BindingsController.cs 文件中获取请求数据

```csharp
using System.Web.Http;
using ExampleApp.Models;
using System.Linq;
using System.Net.Http;
using System.Collections.Generic;
using System.Net;

namespace ExampleApp.Controllers {
    public class BindingsController : ApiController {
        private IRepository repo;

        public BindingsController(IRepository repoArg) {
            repo = repoArg;
        }

        [HttpGet]
        [HttpPost]
        public IHttpActionResult SumNumbers() {
            Dictionary<string, string> jqData
                = Request.GetQueryNameValuePairs().ToDictionary(x => x.Key,
                    x => x.Value);

            int firstValue, secondValue;
            if (TryGetValues(jqData, "first", "second", out firstValue,
                out secondValue)) {
                return Ok(firstValue + secondValue);
            } else if (TryGetValues(jqData, "value1", "value2", out firstValue,
                out secondValue)) {
                return Ok(firstValue - secondValue);
            } else {
```

# 处理请求数据

在这个例子中，我正在处理一个 GET 请求，它包含了我在查询字符串中需要的数据（我将在下一节向您展示如何处理 POST 请求）。获取查询字符串数据的最简单方法是使用 Web API 添加到 `System.Net` 名称空间的扩展方法之一，该方法对表示请求的 `HttpRequestMessage` 对象进行操作，如下所示：

```csharp
Dictionary<string, string> jqData
    = Request.GetQueryNameValuePairs();
```

`Request` 属性由 `ApiController` 类定义，并返回 `HttpRequestMessage` 对象。`GetQueryNameValuePairs` 方法是一个扩展，它返回一个 `IEnumerable<KeyValuePair<string, string>>` 对象，这是一个完全无用的数据呈现方式，除非你想用一个 `foreach` 循环来枚举它。我使用 LINQ `ToDictionary` 方法处理数据并创建一个 `Dictionary<string, string>`，它将查询字符串属性映射到它们的值。这给了我一个更有用的数据集合。

> **Tip**
> 您可能会担心，出于性能原因，查询字符串应该被枚举，而不是像请求体那样（我将在下一节中演示）。事实上，使用 `IEnumerable` 只是一个糟糕的设计，因为数据对象已经被读入内存，并存储在 `GetQueryNameValuePairs` 方法的数组中。

当直接处理请求数据时，您负责确保您需要的值是请求的一部分，并且可以被解析为所需的数据类型。我定义了 `TryGetValues` 方法来检查属性对是否包含在请求中，是否可以解析成 `int` 值。（这依赖于 `out` 关键字的使用，我总是把它视为 web 服务中粗糙、扭曲代码的指示器，并在接管项目时保持警惕。）

在 `SumNumbers` 方法本身中，我试图获得定义不同请求的数据属性对，并对它们执行操作。我已经将结果更改为 `IHttpActionResult`，我在[第 11 章](11.html)中对此进行了描述，它允许我使用 `Ok` 方法向客户端返回成功请求的数据，并在请求不包含我期望的数据时使用 `StatusCode` 方法返回 400（错误请求）响应。

要测试更改，请启动应用，将浏览器导航到 `/Home/Bindings`，并依次单击每个按钮。如图 [14-5](#Fig5) 所示，点击发送和请求按钮将生成响应 7（将 2 和 5 相加），而点击发送差请求按钮将生成请求 -3（从 2 减去 5）。

![A978-1-4842-0085-8_14_Fig5_HTML.jpg](img/A978-1-4842-0085-8_14_Fig5_HTML.jpg)

图 14-5。直接从请求获取数据

### 处理发布请求

处理请求体的关键是在 `System.Net.Http` 名称空间中定义的 `HttpContent` 类。`HttpContent` 类的一个实例由 `HttpRequestMessage.Content` 属性返回，可以用来确定内容的性质并访问它。Web API 扩展方法补充了 `HttpContent` 类的方法和属性，使得处理不同类型的请求更加容易。表 [14-5](#Tab5) 描述了属性和方法，这些属性和方法提供了关于代表 `HttpContent` 类实例的内容的信息。（我没有区分扩展方法和那些由 `HttpContent` 直接定义的方法，因为在编写 Web API 应用时没有理由不使用扩展方法。）

表 14-5。`HttpContent` 定义的描述性成员

| 名字 | 描述 |
| --- | --- |
| `Headers` | 返回一个包含请求标头的 `HttpContentHeaders` 对象 |
| `IsFormData()` | 如果 `Content-Type` 头是 `application/x-www-form-urlencoded`，则返回 `true` |
| `IsMimeMultipartContent()` | 如果 `Content-Type` 头指示 MIME 多部分编码已用于请求正文，则返回 `true` |

表 [14-5](#Tab5) 中描述的方法对请求头进行操作。请求体直到需要时才会被读取——这就是为什么在使用绑定特性时只有一个值的原因。表 [14-6](#Tab6) 列出了阅读消息正文最有用的方法。

表 14-6。`HttpContent` 定义的用于读取请求体的方法

| 名字 | 描述 |
| --- | --- |
| `ReadAsStreamAsync()` | 返回一个可以用来读取请求体原始内容的 `Stream` |
| `ReadAsStringAsync()` | 以字符串形式返回请求正文的内容 |
| `ReadAsFormDataAsync()` | 返回包含从 `x-www-form-urlencoded` 数据解析的名称-值对的 `NameValueCollection` |
| `ReadAsMultipartAsync()` | 返回一个解析 MIME 多部分编码正文内容的 `MultipartMemoryStreamProvider` |

`HttpContent` 类定义了额外的方法，包括一些提供对参数和模型绑定特性访问的方法。对于这个例子，我知道 jQuery 会将 `Content-Type` 头设置为 `application/x-www-form-encoded`，这对于发送表单数据的 web 应用来说是正常的，这意味着我对检查请求内容的 `IsFormData` 方法和解析请求体中包含的数据的 `ReadAsFormDataAsync` 方法感兴趣。清单 14-24 显示了我对 `BindingsController` 所做的修改，以便从请求体中读取数据。

清单 14-24。从 `BindingsController.cs` 文件中的请求正文读取数据

```csharp
using System.Web.Http;
using ExampleApp.Models;
using System.Linq;
using System.Net.Http;
using System.Collections.Generic;
using System.Net;
using System.Collections.Specialized;
using System.Threading.Tasks;

namespace ExampleApp.Controllers {
    public class BindingsController : ApiController {
        private IRepository repo;

        public BindingsController(IRepository repoArg) {
            repo = repoArg;
        }

        [HttpGet]
        [HttpPost]
        public async Task<IHttpActionResult> SumNumbers() {
            if (Request.Content.IsFormData()) {
                NameValueCollection jqData = await Request.Content.ReadAsFormDataAsync();
                int firstValue, secondValue;
                if (TryGetValues(jqData, "first", "second", out firstValue,
                    out secondValue)) {
                    return Ok(firstValue + secondValue);
                } else if (TryGetValues(jqData, "value1", "value2", out firstValue,
                    out secondValue)) {
                    return Ok(firstValue - secondValue);
                }
            }
            return StatusCode(HttpStatusCode.BadRequest);
        }

        private bool TryGetValues(NameValueCollection data, string key1,
            string key2, out int val1, out int val2) {
            val1 = val2 = 0;
            return data.AllKeys.Contains(key1)
                && int.TryParse(data[key1], out val1)
                && data.AllKeys.Contains(key2)
                && int.TryParse(data[key2], out val2);
        }
    }
}
```

大多数更改都与从保存解析后的请求数据的集合中获取值有关。`ReadAsFormDataAsync`方法返回了`System.Collections.Specialized.NameValueCollection`类的一个实例，它提供了一个不同于我在前一个例子中使用的`Dictionary`的API。

Tip

注意，读取请求体的方法是异步的。我在`SumNumbers`方法上使用了`async`关键字，并将结果改为`Task<IHttpActionResult>`。在方法体中，我在调用`ReadAsFormDataAsync`方法时使用了`await`关键字。

我需要修改客户端代码来发送一个 POST 请求，请求体中包含数据，以测试`SumNumbers`方法的新实现。清单 14-25 显示了我对`bindings.js`文件所做的修改。

清单 14-25。在 bindings.js 文件中发送 POST 请求

```javascript
var sendRequest = function (requestType) {
    $.ajax("/api/bindings/sumnumbers", {
        type: "POST",
        data: requestType == "sum"
            ? viewModel() : {value1: viewModel().first, value2: viewModel().second },
        success: function (data) {
            gotError(false);
            response("Total: " + data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};
```

客户端的工作方式没有明显的变化，但是您可以使用浏览器 F12 工具来检查 web 服务是否正在发送和处理 POST 请求。这个例子演示了直接从请求中获取数据是可能的，但是代价是必须检查所需的值是否存在以及是否可以被解析为所需的类型。

## 摘要

在本章中，我向您介绍了 Web API 参数和模型绑定特性，并解释了它们在默认情况下是如何工作的。我演示了如何通过使用`FromUri`和`FromBody`属性来改变行为，以及如何定义一个简单的绑定规则，该规则在整个 Web API 应用中具有相同的效果。我已经向你展示了如何避开参数和模型绑定过程，直接使用`HttpRequestMessage`对象，从而结束了这一章。有时这可能是有用的，但是您应该尽可能使用绑定功能，因为它可以将您从查找和解析数据值的繁琐且容易出错的任务中解放出来。在第 15 章中，我深入探讨了参数绑定的细节，并解释了幕后发生的事情——以及如何控制这个过程。