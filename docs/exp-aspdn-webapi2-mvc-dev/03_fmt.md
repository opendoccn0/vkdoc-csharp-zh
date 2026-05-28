# 三、基本技术

正如我在第一章中解释的，这本书的目标读者是 MVC 框架开发人员，这意味着你已经知道 C# 和关键组件，比如 `Razor` 和 `action results`。在这一章中，我提供了三个你可能不太熟悉的主题的快速入门：使用 C# `async` 方法，使用 `jQuery` 发出 Ajax 请求，以及使用 `Knockout` 库。理解这三个将帮助你从本书中获得最大收益。

异步方法在 Web API 开发中非常重要，尤其是当您超越了创建动作方法的范畴，开始使用我在本书第 3 部分中描述的技术定制处理请求的方式时。

`jQuery` 和 `Knockout` 不是 Web API 的一部分，但是我在本书中使用它们来创建客户端应用，这些应用演示了我使用 Web API 创建的与 Web 服务的不同类型的交互。`jQuery` 和 `Knockout` 都是具有丰富功能的包，但是我只描述我在示例中使用的特性。

## 准备示例项目

对于这一章，我创建了一个新的 `Visual Studio` 项目，使用的过程与我在第 2 章中使用的过程相同，也是我在本书中使用的过程。从“文件”菜单中选择“新建项目”以打开“新建项目”对话框窗口，并在 `Visual C#` ➤ `Web` 节中找到“`ASP.NET web 应用`”模板。将项目名称设置为 `Primer`，如图 [3-1](#Fig1) 所示。

![A978-1-4842-0085-8_3_Fig1_HTML.jpg](img/A978-1-4842-0085-8_3_Fig1_HTML.jpg)

图 3-1。

Creating the Primer project

单击“确定”按钮，转到“新建 `ASP.NET` 项目”对话框窗口。确保选择了空选项，并检查 `MVC` 和 `Web API` 核心引用选项，如图 [3-2](#Fig2) 所示。单击“确定”按钮，`Visual Studio` 将创建该项目。

![A978-1-4842-0085-8_3_Fig2_HTML.jpg](img/A978-1-4842-0085-8_3_Fig2_HTML.jpg)

图 3-2。

Selecting the `ASP.NET` project type

### 添加和更新 `NuGet` 包

从 `Visual Studio` 工具 ➤ `NuGet` 包管理器菜单中选择包管理器控制台，然后输入以下命令来更新 `MVC` 和 `Web API` 包，并安装 `jQuery` 引导和敲除包：

```
Update-Package microsoft.aspnet.mvc -version 5.1.1
```

```
Update-Package microsoft.aspnet.webapi -version 5.1.1
```

```
Update-Package Newtonsoft.json -version 6.0.1
```

```
Install-Package jquery -version 2.1.0
```

```
Install-Package bootstrap -version 3.1.1
```

```
Install-Package knockoutjs –version 3.1.0
```

### 创建 Web API 控制器

这一章我需要一个简单的 web 服务，这意味着创建一个 `Web API` 控制器类。我在这一章中创建的控制器是基本的，有点像我在第 2 章中创建的控制器，它的存在只是为了让我能够演示基本的技术。你可以在[第 6 章](06.html)中看到一个更完整的例子，当我创建一个更真实的 `Web API` 应用时，我会在[第 2 章](02.html) 2 中解释控制器如何适应 `Web API`。

要创建控制器，请右键单击“控制器”文件夹，并从弹出菜单中选择“添加 ➤ 控制器”。在控制器类型列表中选择 `Web API 2 Controller-Empty`，如图 [3-3](#Fig3) 所示。

![A978-1-4842-0085-8_3_Fig3_HTML.jpg](img/A978-1-4842-0085-8_3_Fig3_HTML.jpg)

图 3-3。

Adding a `Web API` controller

选择类型后，单击 `Add` 按钮，将新控制器的名称设置为 `PageSizeController`，然后单击 `Add` 按钮创建 `Controllers/PageSizeController.cs` 文件。清单 3-1 显示了我添加到控制器中的动作方法。

清单 3-1。向 `PageSizeController.cs` 文件添加操作方法

```
using System.Net;
using System.Web.Http;
using System.Diagnostics;

namespace Primer.Controllers {
    public class PageSizeController : ApiController {
        private static string TargetUrl = "http://apress.com";

        public long GetPageSize() {
            WebClient wc = new WebClient();
            Stopwatch sw = Stopwatch.StartNew();
            byte[] apressData = wc.DownloadData(TargetUrl);
            Debug.WriteLine("Elapsed ms: {0}", sw.ElapsedMilliseconds);
            return apressData.LongLength;
        }
    }
}
```

action 方法被称为 `GetPageSize`，它向 Apress 主页发出 HTTP 请求，并返回返回的字节数。我使用来自 `System.Diagnostics` 名称空间的 `Stopwatch` 类来测量请求花费的时间，并使用 `Debug` 类将持续时间写到 `Visual Studio` 输出窗口中。

Tip

获取 URL 返回的字节数并不是您在实际项目中经常需要的，但它是一个有用的任务演示，可以同步和异步执行，不需要我编写 `Web API` 控制器之外的任何代码。如果你渴望看到一个更真实的例子，那么跳到第 5 章，在这里我开始开发 `SportsStore` 应用。

### 创建 MVC 框架控制器

我将使用 `MVC` 框架向浏览器交付 `HTML` 和 `JavaScript`，这样我就可以解释如何将 Ajax 请求发送回 web 服务，并使用 `Knockout` 来响应收到的数据。要创建 `MVC` 控制器，右键单击控制器文件夹并从弹出菜单中选择添加 ➤ 控制器。图 3-4 显示了 `Visual Studio` 为 `MVC` 和 `Web API` 创建控制器的选项。

![A978-1-4842-0085-8_3_Fig4_HTML.jpg](img/A978-1-4842-0085-8_3_Fig4_HTML.jpg)

图 3-4。

Selecting a controller type

在列表中选择 `MVC 5 Controller-Empty` 选项，点击 `Add` 按钮，将名称设置为 `HomeController`，如图 [3-5](#Fig5) 所示。

![A978-1-4842-0085-8_3_Fig5_HTML.jpg](img/A978-1-4842-0085-8_3_Fig5_HTML.jpg)

图 3-5。

Creating an `MVC` controller

单击 `Add` 按钮创建 `Controllers/HomeController.cs` 文件，其内容如清单 3-2 所示。

清单 3-2。`HomeController.cs` 文件的内容

```
using System.Web.Mvc;

namespace Primer.Controllers {
    public class HomeController : Controller {
        public ActionResult Index() {
            return View();
        }
    }
}
```

唯一的动作方法是 `Index`，呈现默认视图。要创建视图，请在代码编辑器中右键单击操作方法，并从弹出菜单中选择“添加视图”。确保 `View Name` 字段设置为 `Index`，并点击 `Add` 按钮创建 `Views/Home/Index.cshtml` 文件。替换文件的内容，使它们与清单 3-3 相匹配。

清单 3-3。`Index.cshtml` 文件的内容

```
@{ Layout = null;}
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Primer</title>
    <script src="∼/Scripts/jquery-2.1.0.min.js"></script>
    <script src="∼/Scripts/knockout-3.1.0.js"></script>
```

`<link href="∼/Content/bootstrap.css" rel="stylesheet" />`
`<link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />`
`</head>`
`<body>`
`<h2>Content will be added here</h2>`
`</body>`
`</html>`

该视图包含 `jQuery` 的 `script` 元素和引导文件的 `Knockout` 和 `link` 元素。我在 `body` 元素中留了一个占位符，我将在本章后面开始演示客户端特性时替换它。

## 设置端口和开始 URL

我需要做的最后准备工作是指定 TCP 端口，该端口将用于接收请求，以及项目启动时将传递给浏览器的初始 URL，就像我在第 2 章中所做的一样。从 `Visual Studio` 项目菜单中选择“底漆属性”，然后单击“Web”打开 `ASP.NET` 项目的设置。

启用特定页面选项，并在字段中输入 `Home/Index`。在同一个页面上，将 Project Url 字段中显示的值更改为 `http://localhost:38000/`，并单击 Create Virtual Directory 按钮。

第一项更改防止 `Visual Studio` 根据您最近编辑的文件，在应用首次启动时尝试确定应该显示什么 URL，第二项更改意味着将在 TCP 端口 38000 上接收请求。

## 测试 Web 服务

通过从 `Visual Studio` “调试”菜单中选择“启动调试”来启动应用。忽略打开的浏览器窗口；在“使用 jQuery 发出 Ajax 请求”一节之前，我不会向视图添加任何有用的内容。

取而代之的是，启动 `Postman` 客户端（我在第一章第一章第一节描述了它，并在第二章第三节 T2 中使用了它）并发送一个 GET 请求到下面的 URL：

`http://localhost:38000/api/pagesize`

`Web API` 控制器的默认行为是使用 HTTP 动词来选择动作方法，GET 请求将针对 `GetPageSize`。action 方法将向 `Apress.com` 请求内容并返回接收的字节数，如图 [3-6](#Fig6) 所示。

> **Note**
> `Apress` 网站经常更改，以反映新的版本和特别优惠。您收到的字节数可能与我在这里显示的结果不同。

![A978-1-4842-0085-8_3_Fig6_HTML.jpg](img/A978-1-4842-0085-8_3_Fig6_HTML.jpg)
图 3-6。Testing the Web API web service

## 理解异步方法

异步方法成为 `ASP.NET` 的一部分已经有一段时间了，但这是后来才想到的。`Web API` 在其整个 API 中采用异步方法。它们在控制器中是可选的，但是许多定制 `Web API` 处理请求方式的类只定义了异步方法。

异步方法是 web 应用开发中最容易被误解的方面之一。在接下来的几节中，我将解释它们提供的好处，消除一个普遍持有的误解，并演示在 `Web API` 中处理异步方法所需的模式。

### 理解异步方法解决的问题

当编写动作方法或 web 应用的任何部分时，自然倾向于考虑单个请求在代码中遵循的路径。在 `PageSize` 控制器中的 `GetPageSize` action 方法的情况下，路径很简单：一个请求到达 action 方法，我向远程 web 服务器发出请求，500 毫秒后，我得到我需要的数据并可以返回结果，如图 [3-7](#Fig7) 所示。（实际经过的时间会有所不同，但我将假设 500 毫秒为常数。）

![A978-1-4842-0085-8_3_Fig7_HTML.jpg](img/A978-1-4842-0085-8_3_Fig7_HTML.jpg)
图 3-7。The request path for the GetPageSize action

处理请求的处理程序除了在 action 方法向 `Apress.com` 发送 HTTP 请求并接收响应的 500 毫秒内等待之外，什么也不做。

当您只考虑一个请求时，这不是问题，但它会给整个应用带来问题。假设 `PageSize` 控制器正在一个 web 应用服务器上运行，该服务器一次只处理一个请求，并且所有的请求都指向 `GetPageSize` 动作方法。在这种情况下，服务器每秒可以处理两个传入的客户端请求，如图 [3-8](#Fig8) 所示。

![A978-1-4842-0085-8_3_Fig8_HTML.jpg](img/A978-1-4842-0085-8_3_Fig8_HTML.jpg)
图 3-8。The request sequence

> **Tip**
> 一个一次只处理一个请求的应用服务器并不像看起来那么不可能，`Node.js` 的成功已经证明了这一点。

只有在处理完前一个请求后，处理程序才能开始处理该请求，而且在大多数时间里，处理程序都处于空闲状态。问题不在于动作方法执行的工作，而在于处理程序和动作方法一起工作的方式。

解决方案是异步执行对 `Apress.com` 的请求，这释放了处理程序来处理其他传入的客户端请求，而不是等待 `Apress.com` 的响应。清单 3-4 显示了 `async` 和 `await` 关键字在 `GetPageSize` 动作方法中的应用。

**清单 3-4。在 `PageSizeController.cs` 文件中创建异步操作方法**

```csharp
using System.Net;
using System.Web.Http;
using System.Diagnostics;
using System.Threading.Tasks;

namespace Primer.Controllers {
    public class PageSizeController : ApiController {
        private static string TargetUrl = "http://apress.com";

        public async Task<long> GetPageSize() {
            WebClient wc = new WebClient();
            Stopwatch sw = Stopwatch.StartNew();
            byte[] apressData = await wc.DownloadDataTaskAsync(TargetUrl);
            Debug.WriteLine("Elapsed ms: {0}", sw.ElapsedMilliseconds);
            return apressData.LongLength;
        }
    }
}
```

`async` 关键字被应用于方法定义，结果被更改为一个 `Task<long>`，这意味着一个 `Task` 对象，当它完成时将 `yield` 一个长值。在 action 方法中，我使用了获取 HTTP 数据的方法的异步实现，并且我应用了 `await` 关键字来表明这是一个异步操作，并且编译器可以打包后面的语句来生成方法结果所需的 `Task<long>` 结果。

这种安排不会改变 action 方法执行的工作，但它确实意味着在 action 方法等待来自 `Apress.com` 的响应时，处理程序可以自由地处理其他客户端请求。图 [3-9](#Fig9) 说明了效果。

![A978-1-4842-0085-8_3_Fig9_HTML.jpg](img/A978-1-4842-0085-8_3_Fig9_HTML.jpg)
图 3-9。The effect of an asynchronous action method

当 `Apress.com` 响应时，处理程序可以处理下一个请求或处理结果，而不是像等待 `Apress.com` 那样等待 action 方法。

使用异步方法增加了 web 应用的总吞吐量，但是会降低每个请求的性能。这是因为只有一个处理程序，它现在负责管理几个并发请求。在同步模型中，处理程序能够立即处理来自 action 方法的结果，因为它一直在等待它的到来，但是在异步模型中，处理程序可能正在做其他事情，不能立即处理结果。换句话说，异步方法通过降低单个请求的性能来提高应用的整体性能。

> **Tip**
> 延迟时间的长短取决于应用服务器的配置和正在处理的请求的类型——当然，还有有多少处理器可以处理这些请求（因为单处理器服务器非常适合描述理论，但在 `ASP.NET` 项目中不常用）。

### 实现异步接口

您可以在 `Web API` 控制器中选择异步和同步操作方法，但是一旦您开始使用一些高级功能，您将需要实现为异步执行而显式编写的接口。例如，我创建了一个名为 `Infrastructure` 的文件夹，并在其中添加了一个名为 `ICustomController.cs` 的类文件，我用它来定义清单 3-5 所示的接口。

**清单 3-5。`ICustomController.cs` 文件的内容**

```csharp
using System.Threading;
using System.Threading.Tasks;
```

`namespace Primer.Infrastructure {`

`public interface ICustomController {`

`Task<long> GetPageSize(CancellationToken cToken);`

`}`

`}`

在本书的第 3 部分，当我描述端到端的分派过程时，你会经常看到这种接口方法模式：一个返回类型`Task`或`Task<T>`和一个`CancellationToken`参数。在接下来的几节中，我将向您展示如何处理您需要编写的一些常见的异步方法模式。

如果你要编写的方法调用另一个异步方法，那么你可以使用`async`和`await`关键字，就像我在清单 3-4 中做的那样，并接收`CancellationToken`参数，如清单 3-6 所示。

#### 清单 3-6。在 PageSizeController.cs 文件中实现接口

```csharp
using System.Net;
using System.Web.Http;
using System.Diagnostics;
using System.Threading.Tasks;
using Primer.Infrastructure;
using System.Threading;

namespace Primer.Controllers {
    public class PageSizeController : ApiController, ICustomController {
        private static string TargetUrl = "http://apress.com";

        public async Task<long> GetPageSize(CancellationToken cToken) {
            WebClient wc = new WebClient();
            Stopwatch sw = Stopwatch.StartNew();
            byte[] apressData = await wc.DownloadDataTaskAsync(TargetUrl);
            Debug.WriteLine("Elapsed ms: {0}", sw.ElapsedMilliseconds);
            return apressData.LongLength;
        }
    }
}
```

我将在下一节回到`CancellationToken`参数，但是当您依赖其他异步方法来完成工作时，实现 Web API 异步接口模式是简单的，这在访问实体框架和 ASP.NET 身份等服务的 action 方法中是常见的情况，当我准备更现实的 SportsStore 应用时，我将在[第 5 章](05.html)中使用这两种方法。

> **Tip**
> 如果您在一个动作方法上定义了一个`CancellationToken`参数，Web API 会为您提供一个在请求终止时触发的参数。

然而，并不是所有的方法都可以使用这种方法，要么是因为它们将直接执行工作，要么是因为方法的实现非常简单，以至于创建和管理`Task`对象的开销与释放处理程序来处理其他请求的好处不相称。在接下来的部分中，我将向您展示如何处理您可能会遇到的最常见的场景。

> **Note**
> 在这一章中，我不会详细讲述幕后发生的事情。如果你想知道更多关于 .NET 异步编程，然后看我的 Pro .NET 4 并行编程中的 C# 书或 Pro 异步编程用 .NET，由 Richard Blewett 和 Andrew Clymer 编写。这两本书都由出版社出版。

### 处理取消

`CancellationToken`参数用于在请求被取消时发出信号。您可以忽略异步方法中的取消，但是如果可以的话，最好停止正在执行的工作，尤其是因为您知道您生成的结果将被丢弃。在清单 3-7 中，我改变了`PageSize`控制器中的`GetPageSize`方法的实现，这样它可以做更多的工作并监控它的取消令牌。

#### 清单 3-7。在 PageSizeController.cs 文件中使用取消标记

```csharp
using System.Net;
using System.Web.Http;
using System.Diagnostics;
using System.Threading.Tasks;
using Primer.Infrastructure;
using System.Threading;
using System.Collections.Generic;
using System.Linq;

namespace Primer.Controllers {
    public class PageSizeController : ApiController, ICustomController {
        private static string TargetUrl = "http://apress.com";

        public async Task<long> GetPageSize(CancellationToken cToken) {
            WebClient wc = new WebClient();
            Stopwatch sw = Stopwatch.StartNew();
            List<long> results = new List<long>();
            for (int i = 0; i < 10; i++) {
                if (!cToken.IsCancellationRequested) {
                    Debug.WriteLine("Making Request: {0}", i);
                    byte[] apressData = await wc.DownloadDataTaskAsync(TargetUrl);
                    results.Add(apressData.LongLength);
                } else {
                    Debug.WriteLine("Cancelled");
                    return 0;
                }
            }
            Debug.WriteLine("Elapsed ms: {0}", sw.ElapsedMilliseconds);
            return (long)results.Average();
        }
    }
}
```

这个实现从 Apress 网站获取内容十次，然后对结果取平均值。（忽略请求之间不太可能有任何变化的事实。）在我向 Apress.com 发送每个请求之前，我检查了`CancellationToken.IsCancellationRequested`属性的值，以查看请求是否已被取消。如果它已被取消，我知道该请求已被终止，并且不执行任何进一步的工作。我从方法中返回零作为结果，尽管我可以从方法中返回任何值，因为它将被丢弃。

> **Tip**
> 使用浏览器通过请求 URL `http://localhost:38000/api/pagesize`然后点击 Cancel 按钮来测试请求取消。不要使用 Postman，因为在我写这篇文章的时候，当前的版本不能在点击取消按钮时终止 HTTP 请求——这意味着 Web API 应用不会触发取消令牌，所有十个对 Apress.com 的请求都将被执行。

### 创建自包含的异步方法体

Web API 开发中的一个常见场景是，您有一系列想要异步执行的同步语句。这是通过创建并启动一个`Task`来完成的，它包装了您需要执行的语句，并将`Task`作为方法的结果返回，如清单 3-8 所示。

#### 清单 3-8。在 PageSizeController.cs 文件中创建任务

```csharp
using System.Net;
using System.Web.Http;
using System.Diagnostics;
using System.Threading.Tasks;
using Primer.Infrastructure;
using System.Threading;
using System.Collections.Generic;
using System.Linq;

namespace Primer.Controllers {
    public class PageSizeController : ApiController, ICustomController {
        private static string TargetUrl = "http://apress.com";

        public Task<long> GetPageSize(CancellationToken cToken) {
            return Task<long>.Factory.StartNew(() => {
                WebClient wc = new WebClient();
                Stopwatch sw = Stopwatch.StartNew();
```

`List<long> results = new List<long>();`

`for (int i = 0; i < 10; i++) {`

`if (!cToken.IsCancellationRequested) {`

`Debug.WriteLine("Making Request: {0}", i);`

`results.Add(wc.DownloadData(TargetUrl).LongLength);`

`} else {`

`Debug.WriteLine("Cancelled");`

`return 0;`

`}`

`}`

`Debug.WriteLine("Elapsed ms: {0}", sw.ElapsedMilliseconds);`

`return (long)results.Average();`

`});`

`}`

`}`

`}`

在这个例子中，我已经返回到调用同步`WebClient.DownloadData`方法，这让我演示如何使用一组同步语句。我调用静态的`Task<long>.Factory.StartNew`方法来创建和启动`Task`，并通过 lambda 表达式传递我想要执行的语句。您必须在 action 方法中创建并启动`Task`；如果您只是创建并返回`Task`而没有启动它，那么工作将永远不会执行，最终客户端会超时等待响应。

Tip

注意，方法定义不包括关键字`async`。这仅在使用`await`关键字时需要。

### 从同步方法体返回任务

我在清单 3-5 中创建的方法定义并没有强迫您创建一个异步方法——只是一个创建的机会，如果它对您的应用有利的话。对于简单的方法，创建一个`Task`的开销比简单地同步执行方法语句要大。作为示范，我在`ICustomController`接口中添加了一个新方法，如清单 3-9 所示。

清单 3-9。在 ICustomController.cs 文件中添加新方法

```csharp
using System.Threading;
using System.Threading.Tasks;

namespace Primer.Infrastructure {
    public interface ICustomController {
        Task<long> GetPageSize(CancellationToken cToken);
        Task PostUrl(string newUrl, CancellationToken cToken);
    }
}
```

新方法被编写成可以异步实现，但是我在控制器中的实现，如清单 3-10 所示，可以在一条语句中完成。

清单 3-10。在 PageSizeController.cs 文件中实现一个简单方法

```csharp
using System.Net;
using System.Web.Http;
using System.Diagnostics;
using System.Threading.Tasks;
using Primer.Infrastructure;
using System.Threading;
using System.Collections.Generic;
using System.Linq;

namespace Primer.Controllers {
    public class PageSizeController : ApiController, ICustomController {
        private static string TargetUrl = "`[`http://apress.com`](http://apress.com/)T2】

        public Task<long> GetPageSize(CancellationToken cToken) {
            return Task<long>.Factory.StartNew(() => {
                WebClient wc = new WebClient();
                Stopwatch sw = Stopwatch.StartNew();
                List<long> results = new List<long>();
                for (int i = 0; i < 10; i++) {
                    if (!cToken.IsCancellationRequested) {
                        Debug.WriteLine("Making Request: {0}", i);
                        results.Add(wc.DownloadData(TargetUrl).LongLength);
                    } else {
                        Debug.WriteLine("Cancelled");
                        return 0;
                    }
                }
                Debug.WriteLine("Elapsed ms: {0}", sw.ElapsedMilliseconds);
                return (long)results.Average();
            });
        }

        public Task PostUrl(string newUrl, CancellationToken cToken) {
            TargetUrl = newUrl;
            return Task.FromResult<object>(null);
        }
    }
}
```

静态的`Task.FromResult<T>`方法用于创建一个`Task`，它是一个特定值的包装器。当方法不返回值时，我在清单中使用的版本很有帮助。例如，如果我有一个类似的方法返回一个`int`值，那么我可能会使用下面的语句:

```
...
int x = 100;
int y = 200;
return Task.FromResult<int>(x + y);
...
```

`Task.FromResult`允许您围绕您同步生成的结果生成`Task`包装器；在这种情况下，`x+y`的求值是同步发生的，并被包装在立即产生该值的`Task`中。当您使用`FromResult`方法时，不会执行异步工作。

## 用 jQuery 发出 Ajax 请求

jQuery 库是我最喜欢的软件之一。它使操作 HTML 和 CSS 变得简单、容易和一致，它有如此多的特性，以至于我在我的 Pro jQuery 2 书中花了 1000 多页来描述它们。

在本书中，我只使用 jQuery 来发出 Ajax 请求。这只是 jQuery 能力的一小部分，但是 Ajax 是贯穿本书的主题，jQuery Ajax 是健壮的、可靠的，并且具有一些有用的便利特性。在接下来的章节中，我将向您展示我在本书中用来发出 jQuery Ajax 请求的模式。

Note

您不需要能够发送 Ajax 请求来使用 Web API。事实上，对于涉及第三方开发者的项目，你可能根本不用写客户端。然而，大多数项目将涉及某种形式的客户端开发，如果您也使用 MVC 框架，这可能是一个基于浏览器的客户端。因此，虽然 Ajax 不是 Web API 的一部分，但它是大多数客户端访问 Web 服务的方式。

### 发出 Ajax 请求

jQuery 提供了一系列不同的方法来发出 Ajax 请求，但是我在本书中使用的方法是`$.ajax`方法(这是一个美元符号，后面跟一个句点，后面跟`ajax`)。有一些更高级的替代方法，但是`$.ajax`方法让我可以创建完整的 HTTP 请求类型，并控制请求的格式化、发送和处理方式。

在我开始使用 jQuery 之前，我将更改`PageSize`控制器中`GetPageSize`动作方法的实现。我在清单 3-8 中定义的实现向 Apress.com 发出了十个请求，并对响应进行了平均，这对于演示如何处理异步方法很有用，但对于等待响应来测试客户端特性却没有什么帮助。清单 3-11 显示了我是如何简化 action 方法的，这样它只发出一个请求。

清单 3-11。简化 PageSizeController.cs 文件中的操作方法

```csharp
using System.Net;
using System.Web.Http;
using System.Diagnostics;
using System.Threading.Tasks;
using Primer.Infrastructure;
using System.Threading;
using System.Collections.Generic;
using System.Linq;

namespace Primer.Controllers {
    public class PageSizeController : ApiController, ICustomController {
        private static string TargetUrl = "`[`http://apress.com`](http://apress.com/)T2】

        public async Task<long> GetPageSize(CancellationToken cToken) {
```

`WebClient wc = new WebClient();`

`Stopwatch sw = Stopwatch.StartNew();`

`byte[] apressData = await wc.DownloadDataTaskAsync(TargetUrl);`

`Debug.WriteLine("Elapsed ms: {0}", sw.ElapsedMilliseconds);`

`return apressData.LongLength;`

`}`

`public Task PostUrl(string newUrl, CancellationToken cToken) {`

`TargetUrl = newUrl;`

`return Task.FromResult<object>(null);`

`}`

`}`

`}`

为了开始使用 jQuery，我已经更新了`Index.cshtml`文件，这样我就可以向 web 服务发送一个基本请求。清单 3-12 显示了我所做的修改。

### 清单 3-12。在 Index.cshtml 文件中创建一个简单的 Ajax 请求

```html
@{ Layout = null;}
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Primer</title>
    <script src="∼/Scripts/jquery-2.1.0.min.js"></script>
    <script src="∼/Scripts/knockout-3.1.0.js"></script>
    <script src="∼/Scripts/primer.js"></script>
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
</head>
<body>
    <div class="alert alert-success">
        <span data-bind="text: modelData"></span>
    </div>
    <button class="btn btn-primary" data-bind="click: sendRequest">
        Send Request
    </button>
</body>
</html>
```

在`body`元素中，我添加了 HTML 元素并应用了敲除绑定。我在《T4》第二章中提到了敲除绑定，我会在本章的“使用敲除”一节中再回到它们。我在这一节的重点是如何使用 jQuery，所以我将跳过细节，简单总结一下:`text`数据绑定在`span`元素中显示一个名为`modelData`的 JavaScript 变量的值，如下所示:

```html
<span data-bind="text: modelData">
```

当`modelData`值改变时，`span`元素的文本内容会自动改变。我使用的另一个绑定是`click`，当点击应用它的`button`元素时，它调用一个 JavaScript 函数。

```html
<button class="btn btn-primary" data-bind="click: sendRequest">
```

这个函数叫做`sendRequest`，我在一个叫做`primer.js`的 JavaScript 文件中定义了它和`modelValue`变量，为此我在清单 3-12 中添加了`script`元素。我在`Scripts`文件夹中创建了`primer.js`文件，清单 3-13 显示了它的内容。

### 清单 3-13。primer.js 文件的内容

```javascript
var modelData = ko.observable("(Ready)");
var sendRequest = function () {
    $.ajax("/api/pagesize", {
        type: "GET",
        success: function (data) {
            modelData("Response: " + data + " bytes");
        }
    });
}
$(document).ready(function () {
    ko.applyBindings();
});
```

`primer.js`文件有趣的部分——至少对于本章的这一节来说——是对`$.ajax`方法的调用。为了测试这个例子，启动应用并点击 Send Request 按钮。短暂停顿后，浏览器窗口会显示服务器的响应，如图 [3-10](#Fig10) 所示。

![A978-1-4842-0085-8_3_Fig10_HTML.jpg](img/A978-1-4842-0085-8_3_Fig10_HTML.jpg)

图 3-10。Sending a Simple Ajax Request

### 理解美元。ajax 方法

`$.ajax`方法接受两个参数:请求将被发送到的 URL 和包含请求设置的 JavaScript 对象。URL 是相对于加载了 JavaScript 代码的文档的 URL 来表示的，这就是为什么我能够像这样指定 URL:

```javascript
$.ajax("/api/pagesize")
```

网页的 URL 是`http://localhost:38000/Home/Index`，通过指定一个以`/`字符开始的相对 URL，我指定请求被定向到`http://localhost:38000/api/pagesize`，这是我的 web 服务的 URL。

第二个参数控制如何发出请求。对象的属性对应于请求设置。我已经用`type`属性为请求指定了 HTTP 动词，并用`success`属性为成功的请求指定了一个回调函数。分配给`success`属性的函数的参数是一个对象，jQuery 从 web 服务在请求中发送的序列化数据中自动解码出这个对象。我在清单 3-13 中指定的`success`函数使用数据参数来设置`modelData`属性的值，Knockout 用它来更新`span` HTML 元素的内容。

### UNDERSTANDING JSON DATA

JavaScript 对象符号(JSON)已经成为 web 应用事实上的数据格式。JSON 在 JavaScript 代码中简单易用，这就是它如此受欢迎并取代 XML 的原因。(Ajax 中的 x 代表 XML，但这是一种使用越来越少的格式。)

JSON 支持一些基本的数据类型，这些数据类型与 JavaScript 的数据类型完全一致:`Number`、`String`、`Boolean`、`Array`、`Object`以及特殊类型`null`。在编写 Web API web 服务或使用 jQuery 处理 Ajax 请求时，不必直接使用 JSONWeb API 会自动把你的数据编码成 JSON，jQuery 会自动解码。我将在本书的第 2 部分解释 Web API 如何处理 JSON，并演示如何控制序列化和反序列化过程。

jQuery 有很多配置属性，在 [`http://api.jquery.com/jQuery.ajax`](http://api.jquery.com/jQuery.ajax) 都有详细介绍。表 [3-1](#Tab1) 描述了我在本书中最常用的属性，用来配置我发送给 web 服务的 Ajax 请求。

> **Tip**
>
> jQuery 还提供了配置所有后续 Ajax 请求的`$.ajaxSetup`方法。我在第 7 章的[中使用这个方法为 SportsStore 示例应用配置客户端认证。`$.ajaxSetup`方法使用与`$.ajax`方法相同的配置属性。](07.html)

### 表 3-1。The jQuery Ajax Properties Used in This Book

| 名字 | 描述 |
| --- | --- |
| `accepts` | 此属性设置客户端将告诉服务器它愿意接受的内容类型。这是称为内容协商的过程的一部分，我在第 2 部分对此进行了描述。 |
| `complete` | 该属性注册一个回调函数，当 Ajax 请求完成时，无论请求是成功还是失败，都会调用该函数。 |
| `contentType` | 这个属性设置了`Content-Type`头的值，它告诉服务器请求中的数据是如何格式化的。 |
| `data` | 此属性指定将发送到服务器的数据。jQuery 将自动序列化一个 JavaScript 对象以产生一个 JSON 字符串。 |
| `dataType` | 此属性指定客户端应该期望 web 服务返回的数据类型。 |

| `error` | 该属性指定一个回调函数，当 Ajax 请求失败时调用该函数。 |
| --- | --- |
| `headers` | 该属性被设置为一个 JavaScript 对象，用于定义请求的头。对象属性指定要设置的标题。 |
| `success` | 该属性注册一个回调函数，当 Ajax 请求成功时调用该函数。jQuery 对 web 服务发送的数据进行反序列化，并用一个 JavaScript 对象呈现回调函数。 |
| `type` | 该属性指定 Ajax 请求的 HTTP 谓词。 |

## 使用淘汰

我在本书中使用 Knockout 来创建自动响应 web 服务返回的数据的示例客户端。还有其他的库和框架执行同样的任务，包括 AngularJS，我用它来完成我最复杂的项目。然而，Knockout 对于更简单的项目来说是完美的，并且作为微软已经开始包括在 ASP.NET 示例应用和模板中的库之一，给了它一个半受祝福的状态。在接下来的章节中，我将向您展示我在本书中是如何使用 Knockout 的。

> **Tip**
>
> Knockout 的功能比我在这里描述的更多。更多细节请参见 [`http://knockoutjs.com`](http://knockoutjs.com/) 或我的《网络应用 JavaScript》一书。

有两个主要的淘汰组件:模型和绑定。该模型由一个或多个可观察的数据项组成。可观察的数据项由 Knockout 监控，当它发生变化时，新值用于更新已经用绑定进行了注释的 HTML 元素的内容。绑定还用于响应用户输入和更新模型值。你在清单 3-13 中看到了一个模型的简单例子，我定义了一个叫做`modelData`的可观察对象，就像这样:

```
var modelData = ko.observable("(Ready)");
```

我调用了`ko.observable`方法来设置一个新的可观察对象，并将初始值作为方法参数传递。我将结果赋给了一个名为`modelData`的 JavaScript 变量，这样，我创建了一个简单的剔除数据模型。

通过使用`ko.observableArray`方法，剔除也可以创建可观察的数组。这里有一个来自第七章的模型的例子，它混合了标准的可观测性和可观测阵列:

```
var customerModel = {
    productCategories: ko.observableArray([]),
    filteredProducts: ko.observableArray([]),
    selectedCategory: ko.observable(null),
    cart: ko.observableArray([]),
    cartTotal: ko.observable(0),
    cartCount: ko.observable(0),
    currentView: ko.observable("list")
}
```

### 应用绑定

挖空定义了一系列绑定。最简单的绑定是将模型值插入到 HTML 元素中，但是也有为数组中的每一项生成 HTML 元素甚至响应用户输入的绑定。下面是清单 3-12 中的一个绑定示例，它将一个绑定应用于一个`span`元素:

```
<span data-bind="text: modelData"></span>
```

使用`data-bind`属性将绑定应用于 HTML 元素，该属性的值设置为绑定名称，后跟一个逗号，再跟一个表达式，绑定使用该表达式来完成其工作。在这种情况下，属性的值是`text: modelData`，这意味着我已经用表达式`modelData`应用了一个名为`text`的绑定。绑定以不同的方式解释它们的表达式，但是这个绑定的效果是将`span`元素的文本内容设置为`modelData`变量的值。表 [3-2](#Tab2) 描述了我在本章中使用的绑定。

**表 3-2。The Knockout Bindings Used in This Book**

| 名字 | 描述 |
| --- | --- |
| `click` | 此绑定用于在单击元素(通常是按钮)时调用函数。如果只是想调用没有参数的函数，那么指定函数名:`data-bind="click: myFunction"`。如果您想为函数提供参数，那么您必须使用不同的方法，比如:`data-bind="click: myFunction.bind($data, "hello")`。这将产生用单个`hello`参数调用函数的效果，因为`$data`值没有传递给函数。在本书中，我使用了`click`绑定来调用发送 Ajax 请求的函数。 |
| `css` | 当表达式的计算结果为`true`时，该绑定用于将 CSS 类分配给元素。当表达式为`false`时，CSS 类从元素中移除。当 Ajax 请求失败时，我使用这个绑定来改变 HTML 元素的样式。 |
| `foreach` | 该绑定用于为数组中的每一项生成 HTML 元素。应用绑定的元素的内容被视为具有自己的数据绑定的模板。在模板中使用`$data`引用当前项目。我使用这个绑定来显示从 web 服务接收的数据，通常是以表格的形式。 |
| `text` | 这种绑定将元素的文本内容设置为表达式的值。我在整本书中使用这个绑定来显示从 web 服务获得的结果。 |
| `value` | 这个绑定与`input`和`select`元素一起使用，并将可观察值与元素的内容同步。我使用这个绑定来获取用户输入，这样我就可以将它发送给 web 服务。 |
| `visible` | 这种绑定改变了它所应用的元素的可见性。如果表达式的计算结果为`true`或`hidden`，则该元素可见。我使用这个绑定将 HTML 文档的各个部分视为视图，并且一次只向用户显示一个视图。 |

> **Tip**
>
> 您还可以定义 JavaScript 函数，当一个可观察的或可观察的数组改变时调用这些函数。我在第 7 章的[中使用该功能从模型中导出数据值，这样我只需执行一次复杂的计算，但会多次显示结果。](07.html)

并不总是有一个方便的 HTML 元素可以应用淘汰绑定。在第 7 章的[中，我在使用`foreach`绑定创建复杂的表格布局时遇到了这样的问题，并通过将绑定应用于特殊格式的注释解决了这个问题。](07.html)

#### 激活绑定

Knockout 必须处理文档中的 HTML 元素，以定位和激活其数据绑定。下面是清单 3-13 中执行初始化的语句:

```
$(document).ready(function () {
    ko.applyBindings();
});
```

初始化由`ko.applyBindings`方法执行。在浏览器加载完所有的 HTML 元素之前，我不想调用这个方法；否则，可能会有未激活的绑定。为了确保我的所有绑定都被激活，我从传递给 jQuery `ready`函数的函数中调用了`ko.applyBindings`方法，这是我在第 2 章的[中介绍的。](02.html)

## 摘要

在这一章中，我描述了从这本书中获得最大收益的基本技巧。我向您展示了处理异步方法的不同方式，并描述了我如何使用 jQuery 发出 Ajax 请求，使用 Knockout 创建动态更新的应用。在第 4 章中，我将 HTTP web 服务放在上下文中，并解释了 Web API 在 ASP.NET 世界中的作用。