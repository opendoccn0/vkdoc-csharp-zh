# 30. ASP.NET Web API 简介

上一章介绍了 ASP.NET MVC、该模式及其 .NET 实现。本章将向你介绍 ASP.NET Web API，这是一个主要构建在 MVC 框架之上的服务框架，它共享了许多概念，包括路由、控制器和操作。ASP.NET Web API 允许你利用 MVC 知识来构建 RESTful 服务，而无需 WCF（第 23 章）所需的配置和管道代码。你将创建一个名为 `CarLotWebAPI` 的 RESTful 服务，该服务公开库存记录上的所有创建、读取、更新和删除（CRUD）功能。最后，你将通过更新 `CarLotMVC` 以使用 `CarLotWebAPI` 作为数据源（而不是直接调用数据访问层）来结束本章。

**注意**

本章不会重复上一章的内容，而是专注于使用 ASP.NET Web API 项目创建 RESTful 服务的具体细节。如果你是 ASP.NET MVC 的新手，我建议你在继续本章之前先阅读第 29 章。

## ASP.NET Web API 简介

正如你在第 23 章中学到的，Windows Communication Foundation (WCF) 是一个用于创建基于 .NET 服务的完整框架，可以与广泛的客户端进行通信。虽然 WCF 非常强大，但如果你只需要简单的基于 HTTP 的服务，创建基于 WCF 的服务可能比你想要或需要的更复杂。这时 ASP.NET Web API 应运而生，它是另一个用于在 .NET 中构建 Web API 的框架，可以从任何支持 HTTP 的客户端访问。作为 MVC 开发者，Web API 是你 .NET 工具箱中一个合乎逻辑的补充。Web API 构建在 MVC 之上，并利用了许多相同的概念，如模型、控制器和路由。Web API 最初随 Visual Studio 2012 作为 MVC 4 的一部分发布，并在 Visual Studio 2013 Update 1 中更新到版本 2.2。

## 创建 Web API 项目

首先创建一个名为 `CarLotWebAPI` 的 Web API 项目。在“新建项目”对话框中，选择窗口左侧的 Web 分组，然后选择 ASP.NET Web 应用程序 (.NET Framework) 模板，如图 30-1 所示。

![A340876_8_En_30_Fig1_HTML.jpg](img/A340876_8_En_30_Fig1_HTML.jpg)

**图 30-1.** 创建一个新的 ASP.NET Web 应用程序

现在你应该对下一个屏幕很熟悉了。但是，这次请选择“空”模板，并在“添加文件夹和核心引用用于”下选中“Web API”复选框（如图 30-2 所示）。如果你选择 Web API 模板，则会向项目中添加大量样板和示例代码（包括 MVC 控制器和视图），而你只需要基本的 Web API 管道代码。

![A340876_8_En_30_Fig2_HTML.jpg](img/A340876_8_En_30_Fig2_HTML.jpg)

**图 30-2.** 添加支持 Web API 的空项目模板

点击 `OK`，该项目即被添加到解决方案中。

## 管理 NuGet 包

与 Web Forms 和 MVC 项目一样，创建新项目时，许多包含的 NuGet 包都已过时。在解决方案资源管理器中右键单击项目，选择 `管理 NuGet 包`，并将筛选器更改为 `有可用升级`。升级所有可升级的包。

将筛选器改回 `浏览`，并安装 `AutoMapper` 和 `EntityFramework` (6.1.3) 包。

## 添加 AutoLotDAL 和 AutoLotDAL.Models

将第 29 章中的 `AutoLotDAL` 和 `AutoLotDAL.Models` 项目复制到 `CarLotWebAPI` 文件夹中（与 `CarLotWebAPI` 解决方案文件同级）。通过右键单击解决方案，选择 `添加 ➤ 现有项目`，并导航到正确的文件夹，将这些项目添加到你的解决方案中。从 `CarLotWebAPI` 添加对 `AutoLotDAL` 和 `AutoLotDAL.Models` 的引用。同时确认 `AutoLotDAL` 对 `AutoLotDAL.Models` 的引用仍然存在。如果你先添加 `AutoLotDAL.Models` 项目，它应该会保留该引用。

最后，将连接字符串添加到 `Web.config` 文件中（你的连接字符串可能因安装路径而异）。

## 创建 InventoryController 类

虽然 Visual Studio 支持在 Web API 项目中进行脚手架搭建（就像 MVC 项目一样），但我们将手动构建该类。在 `Controllers` 文件夹中添加一个名为 `InventoryController.cs` 的类。在文件顶部添加以下 `using` 语句：

```csharp
using System;
using System.Collections.Generic;
using System.Net;
using System.Threading.Tasks;
using System.Web.Http;
using System.Web.Http.Description;
using AutoLotDAL.Models;
using AutoLotDAL.Repos;
using AutoMapper;
```

将该类设为公共类，并继承自 `ApiController`。

```csharp
public class InventoryController : ApiController
{
}
```

## 路由

`WebApiConfig.cs` 文件用于配置项目。它由 `Global.asax.cs` 文件调用。打开 `App_Start` 文件夹中的 `WebApiConfig.cs` 文件。代码以一行启用属性路由的代码开头（将在下一节介绍）。接下来的代码将默认路由添加到路由表中，就像 ASP.NET MVC 一样。不同之处在于，默认路由以 `api/` 字符串开头。

```csharp
public static class WebApiConfig
{
    public static void Register(HttpConfiguration config)
    {
        // Web API 配置和服务
        // Web API 路由
        config.MapHttpAttributeRoutes();

        config.Routes.MapHttpRoute(
            name: "DefaultApi",
            routeTemplate: "api/{controller}/{id}",
            defaults: new { id = RouteParameter.Optional }
        );
    }
}
```

继续操作，删除（或注释掉）配置默认路由的代码，因为在此项目中你将使用属性路由。

## 属性路由

在属性路由中，路由是通过在控制器及其操作方法上使用 C# 属性来定义的。这可以实现更精确的路由，但也可能增加配置量，因为所有控制器和操作都需要指定路由信息。

为了演示这一点，将以下路由定义添加到控制器的顶部：

```csharp
[Route("api/Inventory/{id?}")]
public class InventoryController : ApiController
```

这与作为默认路由创建的路由定义相同，但有一个主要区别——缺少 `{controller}` 变量。使用属性路由时，控制器是推断出来的。在 Web API 2.2 中，属性路由通常保留用于操作方法，但在控制器上使用它也没有问题。事实上，你可以将前面的代码更改为以下内容，将 URL 从 `/Inventory` 改为 `/Cars`：

```csharp
[Route("api/Cars/{id?}")]
public class InventoryController : ApiController
```

现在，添加两个操作方法，如下所示：

```csharp
public IEnumerable<string> Get()
{
    return new string[] { "value1", "value2" };
}

// GET api/values/5
public string Get(int id)
{
    return id.ToString();
}
```

你可能已经注意到，默认路由和属性路由都没有定义操作。这是因为路由引擎使用 HTTP 动词（GET、PUT、POST、DELETE）来代替指定操作名称。在 Web API 2.2 中，操作方法的名称直接对应这些方法。在此示例中，由于两个方法名称都以 `Get` 开头，它们将使用 `HTTPGet` 进行请求。

虽然这是一个不错的功能，但它在 ASP.NET Core 中已被弃用，因此最好习惯指定正确的动词。将方法和控制器属性更新为以下内容：

```
[RoutePrefix("api/Inventory")]
public class InventoryController : ApiController
{
    [HttpGet, Route("")]
    public IEnumerable Get()
    {
        return new string[] {"value1", "value2"};
    }
    // GET api/values/5
    [HttpGet, Route("{id}")]
    public string Get(int id)
    {
        return id.ToString();
    }
}
```

有几点需要讨论。首先，控制器属性已从 `Route` 更改为 `RoutePrefix`。如果你保留为 `Route`，操作方法上的任何 `Route` 属性都会覆盖控制器属性。`Get` 属性将路由定义为响应 HTTP Get 请求，因此你可以随意命名操作方法。`Get()` 操作方法上的空 `Route` 属性是完成路由所必需的，因为 `RoutePrefix` 属性仅表示路由的开始，而不是完整路由。

## 更改起始页

Web API 应用程序是无头服务，这意味着没有用户界面。因此，默认的项目设置（启动解决方案资源管理器中当前选定的页面）意义不大。

你可以将应用程序配置为在启动时不执行任何操作（“不打开页面。等待来自外部应用程序的请求。”选项），或者将其配置为启动特定路由。在这种情况下，选择 `特定页面` 选项并输入 `api/Inventory`，如图 30-3 所示。执行此操作后，它将为 `Inventory` 控制器运行默认的 HTTP GET 请求。

![A340876_8_En_30_Fig3_HTML.jpg](img/A340876_8_En_30_Fig3_HTML.jpg)

**图 30-3.** 为 CarLotWebAPI 配置项目启动

现在，当你运行项目时，应该会在浏览器中看到 `Get()` 方法返回的值。根据你选择的浏览器，它可能只是字符串，也可能是更正式的数据表示形式。

## JavaScript 对象表示法

JavaScript 对象表示法（JSON）是在服务之间传输数据的一种方式，并且已在很大程度上取代了 XML 作为数据传输机制。它是对象和类的简单键值文本表示形式。例如，考虑以下 `Inventory` 项的 JSON 表示形式：

```json
{"CarId":1,"Make":"VW","Color":"Black","PetName":"Zippy","Timestamp":"AAAAAAAAB9o=","Orders":[]}
```

每个 JSON 对象都以大括号开始和结束，属性名称和字符串值都用引号括起来。JSON 对象也可以嵌套。如果 `Make` 属性不是字符串而是一个对象（具有 `Builder` 和 `Year` 属性），则 JSON 可能类似于以下内容：

```json
{"CarId":1,"Make":{"Builder":"VW","Year":2015},"Color":"Black","PetName":"Zippy","Timestamp":"AAAAAAAAB9o=","Orders":[]}
```

从 `Orders` 属性可以看出，列表由方括号（`[]`）表示。如果服务发送的是 `Inventory` 对象列表，则 JSON 可能类似于以下内容：

```json
[{"CarId":1,"Make":"VW","Color":"Black","PetName":"Zippy","Timestamp":"AAAAAAAAB9o=","Orders":[]},{"CarId":2,"Make":"Ford","Color":"Rust","PetName":"Rusty","Timestamp":"AAAAAAAAB9s=","Orders":[]}]
```

Web API 项目模板包含一个名为 Newtonsoft 的 Json.NET 的免费开源工具。它是一个强大的工具，可用于从对象创建 JSON，以及从 JSON 创建对象。你将在本章后面用到 `Json.NET`，更多信息（包括文档和示例）请访问 [`www.newtonsoft.com/json`](http://www.newtonsoft.com/json)。

## Web API 操作结果

Web API 操作方法可以返回以下四种类型之一。

- `Void`：返回 HTTP 204（无内容）
- `HttpResponseMessage`：直接转换为标准 HTTP 响应
- `IHttpActionResult`：创建 HTTP 响应以供返回
- 其他类型：写入序列化的返回值以及 HTTP OK（200）

`void` 选项不言自明，因此我不会花时间讨论它。`HttpResponseMessage` 响应要求你构建一条消息用于返回，如下例所示：

```csharp
public HttpResponseMessage Get()
{
    HttpResponseMessage response = Request.CreateResponse(HttpStatusCode.OK, "value");
    response.Content = new StringContent("hello", Encoding.Unicode);
    response.Headers.CacheControl = new CacheControlHeaderValue()
    {
        MaxAge = TimeSpan.FromMinutes(20)
    };
    return response;
}
```

`IHttpActionResult` 是在 Web API 2 中引入的，本质上是一个 `HttpResponseMessage` 工厂。最常见的情况是，返回的是 `System.Web.Http.Results` 命名空间中定义的实现之一，该命名空间在此处有完整文档：[`https://msdn.microsoft.com/en-us/library/system.web.http.results.aspx`](https://msdn.microsoft.com/en-us/library/system.web.http.results.aspx)。`ApiController` 基类提供了许多辅助方法以方便你使用，你将在本章后面看到。为方便参考，表 30-1 列出了一些较常用的方法。

**表 30-1.** 典型的 `IHttpActionResult` 派生类

| 操作结果 | 用途 |
| --- | --- |
| `OkResult` | 返回 HTTP 200（OK） |
| `RedirectResult` / `RedirectToRouteResult` | 重定向到另一个操作或路由 |
| `JsonResult` | 向客户端返回序列化的 JSON 结果 |
| `BadRequestResult` | 返回空的错误请求结果 |
| `NotFoundResult` | 指示未找到请求的项目 |
| `FormattedContentResult` | 向客户端返回格式化的用户定义内容类型 |
| `StatusCodeResult` | 返回特定的 HTTP 状态码 |

对于所有其他响应类型，Web API 使用媒体格式化程序来序列化返回值，将值写入消息正文，并返回 HTTP OK（200）。这是用于将 `Inventory` 记录返回给客户端的格式。

## EntityFramework 的序列化问题

当你添加对另一个项目（或程序集）的引用时，可以自由地传递 .NET 类的实例。Web 的工作方式不同，所有内容都会被序列化为另一种格式，例如 JSON。

第 20 章介绍了序列化技术，但好消息是 Web API 框架为你完成了大部分繁重的工作。然而，使用 EF 模型时存在一个问题：导航属性。序列化会遍历整个对象模型，试图序列化其路径上的所有内容。这意味着所有依赖对象也会被序列化。你的数据可能会变得非常大，返回的内容远超预期。或者，如果启用了延迟加载，则可能会失败。

当从 RESTful 服务以 JSON（或 XML）格式发送数据时，只发送你需要的数据非常重要。在这种情况下，只需要 `Inventory` 类本身，而不需要相关对象。幸运的是，有一个很棒的开源工具可以用来解决这个问题。

## AutoMapper

`AutoMapper`（你已在本节前面安装）是一个免费的开源工具，用于从一个类型的实例创建另一个类型的新实例。它使用反射来确定匹配的属性，但也可以针对特殊情况配置。
```