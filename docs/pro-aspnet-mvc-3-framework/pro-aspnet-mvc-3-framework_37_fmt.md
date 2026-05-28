# 控制器扩展性

在过去几年中，许多开发者选择使用表述性状态转移（REST）风格来实现 Web 服务，而非简单对象访问协议（SOAP）等更复杂的替代方案。

REST 操作由 URL 和 HTTP 方法的组合来指定。URL 具有特定于应用程序的含义。例如，你可能有一个像 `/Staff/1` 这样的 URL，它指向员工数据库中的第一条记录。不同的 HTTP 方法代表可对该记录执行的不同操作。`GET` 请求用于检索数据，`POST` 请求用于修改数据，`DELETE` 请求用于删除数据，以此类推。

你可以通过将 `ActionName` 特性与操作方法选择器结合来提供 REST 支持，如清单 14-18 所示。

*清单 14-18. 支持 REST Web 服务*

```csharp
public class StaffController : Controller {

    [HttpGet]
    [ActionName("Staff")]
    public ActionResult StaffGet(int id) {
        // ... 获取并返回数据项的逻辑
    }

    [HttpPost]
    [ActionName("Staff")]
    public ActionResult StaffModify(int id, StaffMember person) {
        // ... 修改或创建数据项的逻辑
    }

    [HttpDelete]
    [ActionName("Staff")]
    public ActionResult StaffDelete(int id) {
        // ... 删除数据项的逻辑
    }

}
```

假设我们在 `Global.asax` 中添加一条路由条目，如下所示：

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

    routes.MapRoute(null, "Staff/{id}",
        new { controller = "Staff", action = "Staff" },
        new { id = @"\d+" /* 要求 ID 为数字 */ });

    routes.MapRoute(
        "Default", // 路由名称
        "{controller}/{action}/{id}", // 带参数的 URL
        new { controller = "Home", action = "Index", id = UrlParameter.Optional }
    );
}
```

现在，我们应用程序中的每个 `StaffMember` 实体都可以使用形如 `Staff/123` 的 URL 进行唯一寻址，客户端可以使用 `GET`、`POST` 和 `DELETE` 这些 HTTP 方法对这些地址执行操作。这被称为*RESTful* API，但那些自称 REST 专家的人除外，他们会告诉你，除了他们自己的代码，没有什么是真正 RESTful 的。（我们开个玩笑——算是吧）。

### 重写 HTTP 方法

只要你的所有客户端都能使用全套 HTTP 方法，RESTful API 就非常棒。例如，用.NET 语言、Java 或 Ruby 编写的服务端客户端在消费你的服务时不会有任何问题。同样，从主流浏览器（如 Chrome、Firefox 和 Internet Explorer）的最新版本发出的 JavaScript AJAX 调用也不会遇到困难。不幸的是，一些主流 Web 技术只支持 `GET` 和 `POST` 方法。这包括 HTML 表单和 Flash 应用程序。此外，许多防火墙只允许 `GET` 和 `POST` 请求通过。

为了解决这个缺点，有一种约定，即你在请求中包含所需的 HTTP 方法，即使该请求并非使用该方法发出的。这是通过在请求中包含一个键/值对来实现的，其中键是 `X-HTTP-Method-Override`，值则是所需的方法。该键可以指定为 HTTP 头、HTML 表单中的隐藏输入，或作为查询字符串的一部分。例如，一个 `POST` 请求可以包含一个头，指定 MVC 应用程序应像收到 `DELETE` 请求一样运行。这背后的想法是，大多数 Web 技术允许设置任意的头或表单输入，即使它们不支持相同的 HTTP 方法。

### 在 MVC HTML 表单中重写 HTTP 方法

MVC 框架在视图和控制器中都提供了对重写 HTTP 方法的支持。视图支持意味着你可以从 HTML 表单中使用 RESTful API，而控制器支持意味着 MVC 框架会正确处理包含 `X-HTTP-Method-Override` 的请求。清单 14-19 展示了如何在视图中重写 HTTP 方法。

*清单 14-19. 在视图中重写 HTTP 方法*

```csharp
...
@using (Html.BeginForm()) {
    @Html.HttpMethodOverride(HttpVerbs.Delete)
    <input type="submit" value="删除" />
}
...
```

`Html.HttpMethodOverride` 辅助方法允许你指定希望请求被处理的 HTTP 方法。在示例中，我们指定了 `DELETE` 方法。该辅助方法会向我们的表单添加一个输入，如下所示：

```html
<input name="X-HTTP-Method-Override" type="hidden" value="DELETE" />
```

MVC 框架在处理表单时会查找这个 `input`，然后可以通过 `Request.GetHttpMethodOverride` 方法获取重写后的 HTTP 方法。

MVC 框架仅支持在 `POST` 请求上进行 HTTP 方法重写。这与 `GET` 请求始终是安全交互的理念一致，除了数据检索外没有副作用（更多详情请参见第 11 章）。

> **注意：** 当使用重写的 HTTP 方法时，`Request.HttpMethod` 返回的值不会改变。因此，如果表单提交时带有清单 14-19 中所示的隐藏输入，`HttpMethod` 属性将返回 `POST`，而 `GetHttpMethodOverride` 方法将返回 `DELETE`。

### 使用专用控制器提升性能

MVC 框架提供了两种特殊类型的控制器，可能有助于提升 MVC Web 应用程序的性能。与所有性能优化一样，这些控制器代表了某种权衡，要么在易用性上，要么在功能上有所减少。在以下小节中，我们将演示这两种控制器，并概述它们的优点和缺点。

### 使用无会话控制器

默认情况下，控制器支持*会话状态*，可用于跨请求存储数据值，这使 MVC 程序员的工作更轻松。创建和维护会话状态是一个复杂的过程。必须存储和检索数据，并且必须管理会话本身，以便它们能适时过期。会话数据会消耗服务器内存或其他存储位置的空间，并且需要在多个 Web 服务器之间同步数据，这使得在服务器场上运行应用程序变得更加困难。

为了简化会话状态，ASP.NET 在任意给定时间只会处理一个会话的一个查询。如果客户端发出多个重叠的请求，它们将被排队并由服务器顺序处理。这样做的好处是你无需担心多个请求修改同一数据。缺点是你可能无法获得期望的请求吞吐量。

并非所有控制器都使用会话状态功能。在这种情况下，你可以通过避免维护会话状态所涉及的工作来提升应用程序的性能。你可以通过使用*无会话控制器*来实现这一点。它们与常规控制器类似，但有两个例外：当它们用于处理请求时，MVC 框架不会加载或持久化会话状态，并且可以同时处理重叠的请求。

### 在自定义 IControllerFactory 中管理会话状态

在本章开头，我们向你展示了 `IControllerFactory` 接口包含一个名为 `GetControllerSessionBehavior` 的方法，该方法返回 `SessionStateBehavior` 枚举中的一个值。该枚举包含四个值，用于控制控制器的会话状态配置，如表 14-2 所述。

*表 14-2. SessionStateBehavior 枚举的值*

| 值 | 描述 |
|-------|-------------|
| `Default` | 使用默认的 ASP.NET 行为，即从 `HttpContext` 确定会话状态配置。 |
| `Required` | 启用完整的读写会话状态。 |
| `ReadOnly` | 已启用只读会话状态。 |
| `Disabled` | 会话状态被完全禁用。 |

一个直接实现 `IControllerFactory` 接口的控制器工厂，通过从 `GetControllerSessionBehavior` 方法返回 `SessionStateBehavior` 值来设置控制器的会话状态行为。该方法的参数是一个 `RequestContext` 对象和一个包含控制器名称的字符串。你可以返回表 14-2 中显示的四个值中的任意一个，并且可以为不同的控制器返回不同的值，如清单 14-20 所示。

*清单 14-20. 为控制器定义会话状态行为*

```csharp
public SessionStateBehavior GetControllerSessionBehavior(
    RequestContext requestContext, string controllerName) {
    switch (controllerName) {
        case "Home":
            return SessionStateBehavior.ReadOnly;
        case "Other":
            return SessionStateBehavior.Required;
        default:
            return SessionStateBehavior.Default;
    }
}
```

### 使用 DefaultControllerFactory 管理会话状态

当你使用内置的控制器工厂时，可以使用 `SessionState` 属性来控制控制器的会话状态，如清单 14-21 所示。

*清单 14-21. 使用 SessionState 属性*

```csharp
using System.Web.Mvc;
using System.Web.SessionState;

namespace SpecialControllers.Controllers {
    [SessionState(SessionStateBehavior.Disabled)]
    public class HomeController : Controller {
        public ActionResult Index() {
            return View();
        }
    }
}
```

`SessionState` 属性应用于控制器类，并影响该控制器中的所有操作。该属性的唯一参数是 `SessionStateBehavior` 枚举中的一个值（参见表 14-2）。在示例中，我们完全禁用了会话状态，这意味着如果我们尝试在控制器中设置会话值，如下所示：

```csharp
Session["Message"] = "Hello";
```

或者尝试在视图中从会话状态读取数据，如下所示：

```cshtml
Message: @Session["Message"]
```

那么当操作被调用或视图被渲染时，MVC 框架将抛出异常。此外，当会话状态为 `Disabled` 时，`HttpContext.Session` 属性返回 `null`。

如果你指定了 `ReadOnly` 行为，那么你可以读取由其他控制器设置的值，但如果你尝试设置或修改值，仍然会收到运行时异常。你可以通过 `HttpContext.Session` 对象获取会话的详细信息，但尝试更改任何值都会导致错误。

> 提示 如果你只是想将数据从控制器传递到视图，请考虑改用 View Bag 或 View Data 功能。这些功能不受 `SessionState` 属性的影响。有关这两个功能的演示，请参见第 12 章。

### 使用异步控制器

ASP.NET 核心平台维护一个用于处理客户端请求的 .NET 线程池。这个池被称为*工作线程池*，其中的线程被称为*工作线程*。当收到一个请求时，会从池中取出一个工作线程，并分配其处理该请求的任务。请求处理完毕后，工作线程会返回到池中，以便在后续请求到达时能够处理它们。

使用线程池对 ASP.NET 应用程序有两个主要好处：

- 通过重用工作线程，避免了每次处理请求时创建新线程的开销。

- 通过拥有固定数量的可用工作线程，避免了同时处理的请求数量超过服务器处理能力的情况。

当请求可以在短时间内处理完毕时，工作线程池的效果最佳。大多数 MVC 应用程序都是这种情况。然而，如果你的操作依赖于其他服务器并且需要很长时间才能完成，那么你可能会遇到所有工作线程都被占用，等待其他系统完成工作的情况。你的服务器有能力做更多的工作——毕竟，你只是在等待，这几乎不占用什么资源——但由于所有工作线程都被占用，传入的请求会被排队。你会陷入一种奇怪的状态：应用程序运行缓慢甚至停滞，而服务器却基本处于空闲状态。

> 警告 此时，一些读者可能会想，他们可以编写一个针对自己应用程序定制的工作线程池。*千万不要这样做*。编写并发代码很容易。编写*能正常工作的*并发代码却很难。如果你是并发编程新手，那么你缺乏所需的技能。如果你有并发编程经验，那么你已经知道，与编码和测试新线程池所付出的努力相比，其收益将是微乎其微的。我们的建议是坚持使用默认的线程池。

解决这个问题的方法是使用*异步控制器*。这可以提高应用程序的整体性能，但不会给异步操作的执行带来任何好处。

> 注意 异步控制器仅对 I/O 密集型或网络密集型操作有用，*而不是* CPU 密集型操作。你试图用异步控制器解决的问题是线程池模型与所处理请求类型之间的不匹配。线程池旨在确保每个请求都能获得合理的服务器资源份额，但最终你却得到了一组无所事事的工作线程。如果你为 CPU 密集型操作使用额外的后台线程，那么你将会在过多的并发请求之间稀释服务器资源。

### 创建异步控制器

为了开始探索异步控制器，我们将向你展示一个它们旨在解决的问题的示例。清单 14-22 显示了一个常规的同步控制器。

*清单 14-22. 一个有问题的同步控制器*

```csharp
using System.Web.Mvc;
using SpecialControllers.Models;

namespace SpecialControllers.Controllers {
    public class RemoteDataController : Controller {
        public ActionResult Data() {
            RemoteService service = new RemoteService();
            string data = service.GetRemoteData();
            return View((object)data);
        }
    }
}
```

这个控制器包含一个名为 `Data` 的操作方法，它创建了模型类 `RemoteService` 的一个实例，并调用了其上的 `GetRemoteData` 方法。这个方法是一个耗时、低 CPU 活动的示例。`RemoteService` 类如清单 14-23 所示。

*清单 14-23. 一个包含耗时、低 CPU 方法的模型实体*

```csharp
using System.Threading;

namespace SpecialControllers.Models {
    public class RemoteService {
        public string GetRemoteData() {
            Thread.Sleep(2000);
            return "Hello from the other side of the world";
        }
    }
}
```

好吧，我们承认——我们对 `GetRemoteData` 方法进行了模拟。在现实世界中，这个方法可能通过缓慢的网络连接检索复杂数据，但为了简单起见，我们使用了 `Thread.Sleep` 方法来模拟两秒钟的延迟。我们还创建了一个名为 `Data.cshtml` 的简单视图，内容如下：

```cshtml
@model string
@{
    ViewBag.Title = "Data";
}
Data: @Model
```

当你运行应用程序并导航到 `/RemoteData/Data` URL 时，操作方法被调用，`RemoteService` 对象被创建，并且 `GetRemoteData` 方法被调用。我们等待两秒钟（模拟一个真实操作），然后返回传递给视图并渲染的数据。

在向您展示了将要解决的问题之后，我们现在可以继续创建异步控制器。创建异步控制器有两种方法。一种是实现 `System.Web.Mvc.Async.IAsyncController` 接口，它是 `IController` 的异步等效接口。我们不打算演示这种方法，因为它需要对 .NET 并发编程机制进行大量解释。

## 第 14 章：控制器扩展性

> 提示 异步控制器中的并非所有操作都需要是异步的。您也可以包含同步方法，它们会按预期正常工作。

我们希望专注于 MVC 框架，因此我们将演示第二种方法：让您的控制器类派生自 `System.Web.Mvc.AsyncController`，该类已为您实现了 `IAsyncController`。清单 14-24 展示了我们控制器的一个异步版本。

`清单 14-24. 一个异步控制器`

```
using System.Web.Mvc;
using SpecialControllers.Models;
using System.Threading.Tasks;

namespace SpecialControllers.Controllers {
    public class RemoteDataController : AsyncController {
        public void DataAsync() {
            AsyncManager.OutstandingOperations.Increment();
            Task.Factory.StartNew(() => {
                // 创建模型对象
                RemoteService service = new RemoteService();
                // 调用 IO 密集型、耗时的函数
                string data = service.GetRemoteData();
                AsyncManager.Parameters["data"] = data;
                AsyncManager.OutstandingOperations.Decrement();
            });
        }

        public ActionResult DataCompleted(string data) {
            return View((object)data);
        }
    }
}
```

这个类中有很多内容，因此我们将逐步分解并解释正在发生的事情。

## 后台操作与阻塞线程

在本例及接下来的几个示例中，我们将演示如何使用 `Task.Factory.StartNew` 方法将耗时操作移至由任务并行库（TPL）控制的单独工作队列中。

一个好处是，ASP.NET 工作线程无需在操作进行期间等待，它可以立即返回工作池以服务其他请求。另一个好处是，TPL 允许您详细控制其工作负载的排队和执行方式。

在本章后面的“使用异步控制器”部分，我们将演示如何使用异步控制器来调用 I/O 操作，而完全不阻塞任何线程，这在某些情况下能带来更高的性能优势。这种额外优势仅在调用那些内部使用 Windows 内核特性（称为输入/输出完成端口，IOCP）来发出完成信号且不阻塞 .NET 线程的 API 时才能实现。

## 创建 Async 和 Completed 方法

异步操作方法成对出现。第一个方法名为 `<Action>Async`。

在 `<Action>Async` 中，您创建并启动异步操作。当对异步控制器的请求到达时，操作调用器知道该操作方法将分为两部分，并会调用 `<Action>Async` 方法。

在我们的示例中，当导航到 `/RemoteData/Data` URL 时，调用器会调用 `DataAsync`。（尽管操作被拆分成了两个方法，但您导航到的 URL 以及处理该 URL 的路由保持不变。在我们的示例中，URL 仍然是 `/RemoteData/Data`。）`Async` 方法始终返回 `void`。任何会传入同步操作方法的参数都将传入 `Async` 方法。对 `<Action>Async` 方法的调用是在工作线程上完成的，您稍后会看到这一点。

方法部分的另一半是 `<Action>Completed`。在我们的例子中，它是 `DataCompleted`。当所有异步操作完成并且您准备好向客户端返回结果时，将调用此方法。