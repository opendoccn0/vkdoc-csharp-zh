# 排版后的文档

使用内置控制器工厂时，可以通过将 `SessionState` 特性应用于单个控制器类来控制会话状态，如清单 19-24 所示，其中我创建了一个名为 `FastController` 的新控制器。

**清单 19-24**. 在 `FastController.cs` 文件中使用 `SessionState` 特性

```
using System.Web.Mvc;
using System.Web.SessionState;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {

[SessionState(SessionStateBehavior.Disabled)]
    public class FastController : Controller {

public ActionResult Index() {
            return View("Result", new Result {
                ControllerName = "Fast ",ActionName = "Index"
            });
        }
    }
}
```

`SessionState` 特性应用于控制器类，并影响该控制器中的所有操作。该特性的唯一参数是 `SessionStateBehavior` 枚举中的一个值。在示例中，我完全禁用了会话状态，这意味着如果我尝试在控制器中设置会话值，如下所示：

```
...
Session["Message"] = "Hello";
...
```

或者尝试在视图中从会话状态读取数据，如下所示：

```
...
Message: @Session["Message"]
...
```

那么当调用操作或渲染视图时，MVC 框架将抛出异常。

![image](img/sq.jpg) **提示** 当会话状态为 `Disabled` 时，`HttpContext.Session` 属性返回 `null`。

如果你指定了 `ReadOnly` 行为，则可以读取其他控制器设置的值，但如果你尝试设置或修改值，仍然会收到运行时异常。你可以通过 `HttpContext.Session` 对象获取会话的详细信息，但尝试更改任何值都会导致错误。

![image](img/sq.jpg) **提示** 如果你只是想将数据从控制器传递到视图，请考虑改用 `View Bag` 功能，该功能不受 `SessionState` 特性的影响。

## 使用异步控制器

底层 ASP.NET 平台维护一个用于处理客户端请求的 .NET 线程池。这个池被称为*工作线程池*，其中的线程被称为*工作线程*。当收到请求时，会从池中取出一个工作线程，并分配其处理该请求的任务。请求处理完毕后，工作线程会返回到池中，以便在后续请求到达时可用于处理新请求。使用线程池为 ASP.NET 应用程序带来两个主要好处：

* 通过重用工作线程，避免了每次处理请求时创建新线程的开销。
* 通过拥有固定数量的可用工作线程，避免了同时处理的请求数量超过服务器处理能力的情况。

当请求能在短时间内处理完毕时，工作线程池的效果最佳。大多数 MVC 应用程序都属于这种情况。但是，如果你的某些操作依赖于其他服务器并且需要很长时间才能完成，那么你可能会遇到所有工作线程都被占用，等待其他系统完成工作的情况。

![image](img/sq.jpg) **注意** 在本节中，我假设你熟悉任务并行库（TPL）。如果你想了解 TPL，请参阅我关于此主题的书籍，书名为 *Pro .NET Parallel Programming in C#*，由 Apress 出版。

你的服务器有能力做更多的工作（毕竟你只是在等待，这几乎不占用资源），但由于所有工作线程都被占用，传入的请求会被排队。你会陷入一种奇怪的状态：应用程序运行缓慢甚至停滞，而服务器却基本处于空闲状态。

![image](img/sq.jpg) **警告** 此时，有些读者会认为他们可以编写一个针对自己应用程序定制的工作线程池。*千万不要这样做*。编写并发代码很容易。编写*能正常工作*的并发代码却很难。如果你是并发编程新手，那么你缺乏所需的技能。我的建议是坚持使用默认的线程池。如果你有并发编程经验，那么你已经知道，与编写和测试新线程池所付出的努力相比，其收益将是微乎其微的。

解决这个问题的方法是使用*异步控制器*。这可以提高应用程序的整体性能，但不会给异步操作的执行带来任何好处。

![image](img/sq.jpg) **注意** 异步控制器仅对 I/O 密集型或网络密集型（而非 CPU 密集型）的操作有用。你试图用异步控制器解决的问题是线程池模型与你正在处理的请求类型之间的不匹配。线程池旨在确保每个请求都能获得合理的服务器资源份额，但最终却导致一组工作线程无所事事。如果你为 CPU 密集型操作使用额外的后台线程，那么你将把服务器资源分散到过多的并发请求中。

### 创建示例

为了开始探索异步控制器，我将向你展示一个它们旨在解决的问题类型的示例。清单 19-25 展示了一个名为 `RemoteData` 的常规同步控制器，我将其添加到了示例项目中。

**清单 19-25**. `RemoteDataController.cs` 文件的内容

```
using System.Web.Mvc;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class RemoteDataController : Controller {

public ActionResult Data() {
            RemoteService service = new RemoteService();
            string data = service.GetRemoteData();
            return View((object)data);
        }
    }
}
```

此控制器包含一个名为 `Data` 的操作方法，该方法创建模型类 `RemoteService` 的实例并调用其 `GetRemoteData` 方法。此方法是一个耗时、低 CPU 活动的示例。`RemoteService` 类定义在 `Models` 文件夹中的 `RemoteService.cs` 类文件中，如清单 19-26 所示。

**清单 19-26**. `RemoteService.cs` 文件的内容

```
using System.Threading;

namespace ControllerExtensibility.Models {
    public class RemoteService {

public string GetRemoteData() {
            Thread.Sleep(2000);
            return "Hello from the other side of the world";
        }
    }
}
```

好吧，我承认：我伪造了 `GetRemoteData` 方法。在现实世界中，此方法可能通过缓慢的网络连接检索复杂数据，但为了简单起见，我使用了 `Thread.Sleep` 方法来模拟两秒钟的延迟。我需要的最后一个添加项是一个新视图。我创建了 `Views/RemoteData` 文件夹，并将 `Data.cshtml` 视图文件添加到其中，其内容如清单 19-27 所示。

**清单 19-27**. `Data.cshtml` 文件的内容

```
@model string

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Data</title>
</head>
<body>
    <div>
        Data: @Model
    </div>
</body>
</html>
```

当你运行应用程序并导航到 `/RemoteData/Data` URL 时，将调用操作方法，创建 `RemoteService` 对象，并调用 `GetRemoteData` 方法。两秒钟后（模拟真实操作），数据从 `GetRemoteData` 方法返回，传递给视图并渲染为图 19-11。



![9781430265290_Fig19-11.jpg](img/9781430265290_Fig19-11.jpg)

图 19-11. 导航至 `/RemoteData/Data` URL

这里的问题是，处理请求的工作线程空闲了两秒钟。它没有执行任何有用的操作，并且在等待期间无法处理其他请求。

![image](img/sq.jpg) **注意** 使用异步控制器可以释放工作线程，使其能够处理其他查询。但这并不能避免用户经历两秒钟的等待。毕竟，那些模拟数据仍然需要获取和处理。你可以使用一些客户端技术在浏览器中异步发起此类请求，这样至少能让用户了解获取数据的进度，并允许他们继续使用应用程序的其他部分。详情请参阅我于 2014 年由 Apress 出版的 *Pro ASP.NET MVC 5 Client* 一书。

## 创建异步控制器

在向您展示了我要解决的问题之后，现在可以着手创建异步控制器了。创建异步控制器有两种方法。一种是实现 `System.Web.Mvc.Async.IAsyncController` 接口，该接口是 `IController` 的异步等效接口。我不打算演示这种方法，因为它需要对 .NET 并发编程机制进行大量解释。

![image](img/sq.jpg) **提示** 并非异步控制器中的所有操作都需要是异步的。你也可以包含同步方法，它们会按预期方式运行。

我想专注于 MVC 框架，因此我将演示第二种方法：在常规控制器中使用新的 `await` 和 `async` 关键字。

在 .NET Framework 的早期版本中，创建异步控制器是一个复杂的过程，需要从特殊类派生控制器，并将操作拆分为两个方法。我在第 4 章中描述的新 `await` 和 `async` 关键字极大地简化了这一过程：你创建一个新的 `Task` 对象并等待其响应，如清单 19-28 所示。

![image](img/sq.jpg) **提示** 创建异步操作方法的旧方法仍然受支持，尽管我在此描述的方法更加优雅，也是我推荐的方法。旧方法的一个遗留问题是，你不能使用以 `Async`（例如 `IndexAsync`）或 `Completed`（例如 `IndexCompleted`）结尾的操作方法名称。

***清单 19-28***. 在 `RemoteDataController.cs` 文件中创建异步控制器

```
using System.Web.Mvc;
using ControllerExtensibility.Models;
using System.Threading.Tasks;

namespace ControllerExtensibility.Controllers {
    public class RemoteDataController : Controller {

        public async Task<ActionResult> Data() {
            string data = await Task<string>.Factory.StartNew(() => {
                return new RemoteService().GetRemoteData();
            });

            return View((object)data);
        }
    }
}
```

我重构了操作方法，使其返回 `Task<ActionResult>`，应用了 `async` 和 `await` 关键字，并创建了一个 `Task<string>`，负责调用 `GetRemoteData` 方法。

## 在控制器中使用异步方法

你也可以使用异步控制器来使用应用程序中其他地方的异步方法。为了演示这一点，我在 `RemoteService` 类中添加了一个异步方法，如清单 19-29 所示。

***清单 19-29***. 在 `RemoteService.cs` 文件中添加异步方法

```
using System.Threading;
using System.Threading.Tasks;

namespace ControllerExtensibility.Models {
    public class RemoteService {

        public string GetRemoteData() {
            Thread.Sleep(2000);
            return "Hello from the other side of the world";
        }

        public async Task<string> GetRemoteDataAsync() {
            return await Task<string>.Factory.StartNew(() => {
                Thread.Sleep(2000);
                return "Hello from the other side of the world";
            });
        }
    }
}
```

`GetRemoteDataAsync` 方法返回一个 `Task<string>`，当它完成时，会生成与同步方法相同的消息。在清单 19-30 中，你可以看到我如何在添加到 `RemoteData` 控制器的新操作方法中使用这个异步方法。

***清单 19-30***. 在 `RemoteData` 控制器中使用异步方法

```
using System.Web.Mvc;
using ControllerExtensibility.Models;
using System.Threading.Tasks;

namespace ControllerExtensibility.Controllers {
    public class RemoteDataController : Controller {

        public async Task<ActionResult> Data() {
            string data = await Task<string>.Factory.StartNew(() => {
                return new RemoteService().GetRemoteData();
            });

            return View((object)data);
        }

        public async Task<ActionResult> ConsumeAsyncMethod() {
            string data = await new RemoteService().GetRemoteDataAsync();
            return View("Data", (object)data);
        }
    }
}
```

你可以看到，这两个操作方法都遵循相同的基本模式，区别在于 `Task` 对象的创建位置。调用任一操作方法的结果是，在等待 `GetRemoteData` 调用完成期间，工作线程不会被占用，这意味着该线程可用于处理其他请求，这可以显著提高 MVC 框架应用程序的性能。

## 总结

在本章中，你了解了 MVC 框架如何创建控制器和调用方法。我探索并自定义了关键接口的内置实现，并创建了自定义版本来演示它们的工作原理。你学习了如何使用操作方法选择器来区分不同的操作方法，并了解了一些可用于提高应用程序请求处理能力的专用控制器类型。

本章的主旨是可扩展性。MVC 框架的几乎每个方面都可以被修改或完全替换。对于大多数项目而言，默认行为完全足够。但是，了解 MVC 框架如何协同工作的实用知识，有助于你做出明智的设计和编码决策（而且这本身就很有趣）。

在下一章中，我将转向视图。我将解释它们的工作原理，并且正如你现在所期望的那样，还会介绍如何配置和自定义默认行为。

