# `Azure Functions`

当我们需要一个 API 时，传统上我们会创建一个包含控制器的 ASP.NET 服务。然而，即使是一个只有几个控制器的简单服务，最终也会变成一个庞大而复杂的解决方案，需要一台具有适当设置的专用服务器。因此，在本书中，我们不会描述这种方法，而是会介绍 `Azure Functions`，这是一种无服务器解决方案。

`Azure Functions` 是一种无服务器解决方案，它允许我们在无需专用服务器或复杂控制器的情况下创建 API。`Azure Functions` 的一些优点如下：

*   它们具有可伸缩性，可以处理可变的请求负载。
*   它们具有成本效益，仅按使用的时间和资源收费。
*   它们易于使用各种工具和语言进行开发和部署。
*   它们与第三方应用和其他 Azure 服务具有良好的集成性。

在本书中，我们将重点放在平台即服务（`PaaS`）级别上创建解决方案。`Azure Functions` 就是这种资源的绝佳示例，它被广泛使用并具有多种选项。得益于 `PaaS` 方法，我们可以从一开始就保持高效，因为它允许我们部署和执行代码，而无需担心服务器基础设施维护、Web 服务器配置、系统更新等问题。在本章中，我们将介绍 `Azure Functions` 的基本和更高级的功能。由于它正在不断改进，并且每年都会增加许多额外的功能，本章将帮助您开始使用 `Azure Functions`，并指导您构建第一个解决方案。

## 使用函数的场景

在开始实现应用程序之前，有必要了解 `Azure Function` 可能适用的场景。以下是在解决方案中使用 `Azure Functions` 的一些示例。

### 事件处理

场景：你有一个应用程序需要处理事件或消息以响应特定触发器。事件处理对于需要快速自动响应特定触发器的实时应用程序至关重要。通过高效分析和处理传入的事件或消息，应用程序可以执行诸如更新数据库、发送通知或触发其他进程等操作。实施事件处理可确保及时执行时效性任务，从而提升用户体验并实现系统无缝运行。

示例：使用 `Azure Functions` 处理来自服务总线队列、事件网格或存储账户队列事件的消息。这对于订单处理系统非常有用。它可以将任务添加到队列中，然后由 `Azure Functions` 异步处理，以处理通知、配送或付款。此外，事件处理还可用于分析实时数据流，使企业能够更快地做出更明智的决策。通过利用事件处理，组织可以自动化重复性任务，减少人工干预，并提高整体效率。此外，事件处理还允许集成不同的系统，实现不同应用程序和服务之间的无缝通信和数据传输。

![](img/616843_1_En_2_Fig1_HTML.jpg)

图表展示了事件网格将事件发送到 `Azure Function`，后者将实体保存到 SQL 数据库。

**图 2-1** 事件处理示意图

在图 2-1 中，图表展示了从外部来源的事件开始，该事件被事件网格捕获，然后触发一个 `Azure Function`。`Azure Function` 将一个实体保存到 SQL 数据库。

### 计划任务

![](img/616843_1_En_2_Fig2_HTML.jpg)

图表展示了 `Azure Function` 计时器触发器，用于创建和发送报告。

**图 2-2** 计划任务示意图

场景：你的应用程序需要定期执行计划任务。使用 `Azure Functions`，你可以通过在预定时间间隔触发特定事件来轻松自动化这些任务。这消除了人工干预的需要，并确保这些任务能够一致且准时地执行。

示例：实施计划性的 `Azure Functions` 来执行数据清理、发送定期报告或在指定时间间隔触发维护活动等任务。`Azure Functions` 允许你安排每日、每周或每月的任务。这可以在无需用户干预的情况下自动化数据保留、备份和系统更新。

在图 2-2 中，图表展示了一个自动化工作流，其中由计时器触发的 `Azure Function` 生成并发送一份报告。

### REST API 端点

![](img/616843_1_En_2_Fig3_HTML.jpg)

图表展示了单页应用程序如何触发 `Azure Function` HTTP 触发器并将数据保存到 SQL 服务器。

**图 2-3** REST API 示意图

场景：通过添加轻量级的 RESTful API 端点来扩展你的 C# 应用程序。其他应用程序或服务可以访问这些端点来检索或操作数据。使用 REST API 端点，可以轻松地将你的 C# 应用程序与前端单页应用程序（`SPA`）集成。

示例：创建 `Azure Functions` 来处理特定的 HTTP 请求，使你的应用程序能够为特定功能公开 API 端点。这对于微服务架构尤其有用。这可以实现更好的可伸缩性、可维护性以及应用程序不同部分的独立部署。

在图 2-3 中，图表展示了一个 `SPA` 触发了一个 HTTP `Azure Function` 触发器类型，然后它可以将数据保存到 SQL Server。

### 数据处理与转换

![](img/616843_1_En_2_Fig4_HTML.jpg)

图表展示了 SQL 服务器触发并将数据发送到 `Azure Function` SQL 触发器，后者将输出保存到 Cosmos 数据库。

**图 2-4** 数据处理与转换示意图

场景：你的应用程序需要处理和转换数据。可以使用 REST API 端点将数据发送到外部系统或从外部系统接收数据进行处理和转换。你可以利用 REST API 端点从数据库检索数据，对数据执行计算或转换，然后将处理后的数据发送到另一个系统或服务。这允许与各种数据处理工具或服务无缝集成，从而增强应用程序的能力和效率。

示例：使用 `Azure Functions` 处理来自 Azure 存储、`Cosmos DB` 或其他来源的数据。例如，你可能为了报告目的而转换和聚合数据，或者将数据转换为不同的格式。

在图 2-4 中，图表展示了一个 SQL Server 触发更改并将其发送到 `Azure Function`，然后 `Azure Function` 可能会将更改保存到另一个 `Cosmos DB` 以进行集成处理，或者在需要时发送关于更改的通知。

### 实时数据流处理

场景：处理实时数据流。`Azure Stream Analytics` 处理实时数据流。这项技术让你能够处理和分析流式数据，以便快速做出决策或采取快速行动。这对于需要快速准确数据处理的实时监控、欺诈检测和物联网应用非常重要。

![](img/616843_1_En_2_Fig5_HTML.jpg)

图表展示了物联网设备触发并将数据发送到 `Azure Function` HTTP 触发器，后者将输出转发到流分析。

**图 2-5** 实时数据流处理示意图

示例：利用 `Azure Functions` 处理和分析来自 Azure 事件中心或 `IoT` 中心的实时数据。这对于需要实时洞察的应用程序（如监控和分析）非常有益。利用 `Stream Analytics` 的另一种方法是将其与 `Power BI` 集成。这允许用户创建交互式仪表板和可视化，提供对流式数据的实时洞察。

在图 2-5 中，图表展示了向 `Azure Function` 发送数据的物联网设备。这些数据可以是遥测数据或通知。然后，它可以进一步将数据中继到数据库或 `Stream Analytics` 服务，以进行进一步调查和统计。

### 与外部服务集成

![](img/616843_1_En_2_Fig6_HTML.jpg)

图表展示了单页应用程序如何触发 `Azure Function` HTTP 触发器，并将输出发送到需要额外授权的外部源。

**图 2-6** 与外部服务集成示意图

场景：将你的应用程序与外部服务或 API 集成。

示例：使用 `Azure Functions` 处理与第三方 API 的交互，处理结果，并相应地更新你的应用程序。这对于与支付网关或社交媒体平台集成等场景非常有用。

在图 2-6 中，图表展示了系统可以轻松集成。在此示例中，`SPA` 应用程序正在触发一个 HTTP 函数。在完成其业务逻辑（如保存到数据库、发送通知等）后，它可以将数据发送到另一个外部系统进行进一步处理。

### 异步处理

![](img/616843_1_En_2_Fig7_HTML.jpg)

一张示意图展示了单页应用程序如何触发 `Azure Functions` 的 HTTP 触发器，将输出存储在 SQL 数据库中，并将数据转发到 `SharePoint` 库。

**图 2-7** 异步处理示意图

场景：异步执行任务以提高应用程序的响应能力。

示例：将耗时任务（如发送电子邮件或处理大型数据集）移至 `Azure Functions`。这样，当这些任务被卸载到无服务器函数时，您的主应用程序可以保持响应。如果应用程序需要在生成大数据报告并向其他用户或系统发送通知时快速高效地工作，这一点可能至关重要。这将增强单页应用程序或桌面程序中的用户体验。

在图2-7中，该图显示了另一个SPA应用程序向Azure Function发送请求。作为对调用的响应，它仅发送请求已被接受的信息；这可以是`202` HTTP状态码。用户不会立即看到结果。该函数可以将信息发送到Azure队列存储，然后另一个函数可以拾取并处理该信息，在此示例中，将其存储在SQL数据库和SharePoint库中。

## 第一个函数

可以通过Visual Studio（在Windows或Mac OS系统上）创建Azure Function。第一个项目将是一个HTTP触发器函数。它由来自浏览器或其他工具的请求触发。它们可以配置为在POST、GET、DELETE和其他类型的方法上触发。

按照以下步骤创建一个包含Azure Function示例的解决方案：

*   运行Visual Studio。

*   选择“云”类别。

*   搜索并选择“Azure Functions”模板，然后单击“下一步”。

*   输入您的项目名称和解决方案名称，如有必要，更改其他字段，然后单击“下一步”。

*   从“函数模板”中选择“HTTP触发器”。

*   从“授权级别”中选择“匿名”。图2-8显示了包含所选选项的最终页面。

*   选择新解决方案的位置，然后单击“创建”。

![图 2-8：Visual Studio 2022 – 选择 Azure Function 作为模板](img/616843_1_En_2_Fig8_HTML.jpg)

附加信息对话框的屏幕截图。它列出了Azure Functions下的选项，包括函数辅助角色、带有选定持久函数编排的函数以及选定的运行时存储帐户。底部突出显示了“创建”按钮。

Azure Functions有两种类型：隔离模型和进程内模型。隔离解决方案是自包含的，不依赖于其他组件或系统。进程内解决方案是较大项目的一部分，需要与其他元素集成。进程内模型将于2026年11月10日终止支持，建议将应用程序迁移到隔离模型。

隔离解决方案和进程内解决方案之间的主要区别在于所涉及的复杂性和风险级别。隔离解决方案通常更简单，更易于测试、调试和部署。进程内解决方案的部署可能更复杂，并且需要与其他开发人员和管理员进行更多的协调和沟通。它们遇到错误、冲突或兼容性问题的可能性也更高。

该解决方案将创建几个文件：

*   `host.json` – 此文件包含应用程序的设置，例如日志记录级别或路由前缀。

*   `local.settings.json` – 此文件包含从Visual Studio运行时加载的本地设置，例如，可以为本地Azurite模拟器设置Azure存储。

*   `Function.cs` – 此文件包含函数的代码。

```csharp
[Function("Function1")]
public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)
{
    _logger.LogInformation("C# HTTP trigger function processed a request.");
    var response = req.CreateResponse(HttpStatusCode.OK);
    response.Headers.Add("Content-Type",
        "text/plain; charset=utf-8");
    response.WriteString("Welcome to Azure Functions!");
    return response;
}
```
代码清单2-1 默认Azure Function HTTP触发器的Hello World

代码清单2-1描述了一个简单的`HttpTrigger`函数。在代码片段中，`Function`属性将该方法设置为函数执行的起点。在`Function`属性中传递的字符串定义了函数的名称，在本例中为`"Function1"`。

`Run`方法签名可以包含以下部分：触发器、绑定、执行上下文和取消令牌。触发器定义了函数的调用方式。它们具有关联的数据，称为函数的有效负载。`HttpTrigger`属性具有以下参数：`AuthLevel`、HTTP方法和`Route`。绑定用于定义方法、参数和返回类型。在我们的示例中，我们有`HttpRequestData`参数，它包含原始的HTTP请求。在函数体中，记录器记录了信息，表明HTTP触发器已被触发。然后，代码创建一个对象响应，HTTP状态码为OK。然后，将内容类型`text/plain`添加到响应的标头中。然后，将一个字符串写入响应并返回给浏览器。

要运行该项目，请按F5。将出现一个新的命令行窗口。此终端将包含诸如初始加载日志、已加载的Azure Function触发器（在本例中，只有默认的HTTP触发器及其请求地址）、程序的控制台输出以及异常或其他跟踪信息。

![图 2-9：终端 – Azure Function HTTP 触发器的执行](img/616843_1_En_2_Fig9_HTML.jpg)

命令行界面窗口的屏幕截图。它显示目录路径为`C:\Program Files\dotnet\dotnet.exe`，以及Azure Functions Core Tools版本和函数运行时。

当您从终端复制名为`Function1`的URL并将其粘贴到浏览器时，您应该会在浏览器中看到如图2-10所示的结果。

![图 2-10：浏览器中 Azure Function 结果的屏幕截图](img/616843_1_En_2_Fig10_HTML.jpg)

本地主机7196/api/function1的屏幕截图，显示文本“Welcome to Azure Functions!”。

在终端（如图2-9所示）中，您应该会看到有关触发Azure Function（消息以`C# HTTP trigger...`开头）及其执行结束（消息以`Executed...`开头）的日志。

## 程序类

默认情况下，项目会包含`Program.cs`文件。这个文件非常重要。你可以在此处添加服务以将其注入到类中、设置自定义中间件或添加自定义日志记录。

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var host = new HostBuilder()
    .ConfigureFunctionsWorkerDefaults()
    .ConfigureServices(services =>
    {
        services.AddApplicationInsightsTelemetryWorkerService();
        services.ConfigureFunctionsApplicationInsights();
    })
    .Build();

host.Run();
```
清单2-2 默认`Program.cs`文件中的代码

清单2-2中的代码是创建Azure Function时的默认设置。在`ConfigureFunctionsWorkerDefaults`程序中，设置了默认配置，例如将环境变量添加到`IConfiguration`接口、与Azure Function日志记录集成等。在`ConfigurationServices`中，你可以设置服务，以便使用Scope、Singleton或Transient生命周期将它们作为依赖项注入到不同的类中。也可以在此处添加HTTP客户端或其他托管服务。

服务可以通过以下方法进行注入：

*   `AddScope`/`TryAddScope` – 在同一个请求或计时器运行中共享单个实例。

*   `AddSingleton`/`TryAddSingleton` – 在不同类之间共享服务的单个实例。

*   `AddTransient`/`TryAddTransient` – 为每个请求或计时器运行创建一个新实例。

## 部署Azure资源

在将应用程序部署到Azure云之前，首先需要创建资源。为你的资源创建一个资源组；本书第一章对此进行了描述。然后使用脚本自动创建所有必需的资源，或者在Azure门户中手动创建它们。

以下来自清单2-3的bicep脚本将创建部署并在Azure平台上启动Azure Function所需的资源。将其保存为`function1.bicep`。将`appName`变量更改为你自己的唯一名称。此变量将成为URL的一部分。

## 部署 Azure Function

现在，你可以运行清单 2-4 中的命令来创建资源。

![](img/616843_1_En_2_Fig11_HTML.jpg)

Azure function 1 页面的屏幕截图。它列出了概览下的选项，包括基本信息和资源。资源包含一个三列表格，标题分别为名称、类型和位置。

图 2-11

已创建的 Azure 资源组的屏幕截图

```
az group create --name Azure-Function-1 --location westeurope
az deployment group create --resource-group Azure-Function-1 --template-file function1.bicep
```

清单 2-4 部署 bicep 文件的命令

在图 2-11 中，屏幕截图显示了一个新的资源组，其中预配了 bicep 文件中列出的资源。左侧有用于管理此资源安全性和权限、查看部署或更改历史记录的各个部分。

部署时，函数文件保存在存储帐户资源中。`AzureWebJobsStorage` 和 `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` 参数是部署目的以及加载和运行应用程序的权限所必需的。`WEBSITE_CONTENTSHARE` 参数指定部署期间文件存储的目标文件夹。这是 Azure Function 计划的标准层和高级层的默认设置。存储帐户将在第三章中详细说明。以下是使用文件流存储 Azure Functions 运行时文件的一些好处：

*   它允许函数应用具有更大的灵活性和可伸缩性，因为可以从不同的实例和区域访问运行时文件。

*   它降低了因函数主机上的硬件故障或意外删除而导致运行时文件丢失或损坏的风险。

*   它可以更快地部署和更新函数应用，因为运行时文件可以在多个实例和区域之间同步，而无需重启函数主机。

*   它简化了函数应用的管理和监控，因为可以从一个中心位置访问和修改多个应用程序的运行时文件。

免费层或开发层计划可以存储在 Azure Function 实例中。为此，你必须从 ARM 和应用程序配置中删除 `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` 和 `WEBSITE_CONTENTSHARE` 变量；你也可以从 ARM 模板中删除存储帐户。然后必须重新部署应用程序。这将降低应用程序的成本（无需存储帐户）并提高安全性，因为它将与其他资源隔离。

包含 `hostingPlan` 资源变量的代码指定了托管计划的名称、位置、sku 和属性。名称是一个可由用户设置的参数。Azure 资源的位置是函数和其他服务将要部署的地方。sku 是资源的定价层和大小。在此例中，代码选择了“Y1”sku，这是一个动态计划，可根据请求数量自动缩放。属性是可选的，可用于配置资源的其他设置。

## 部署到 Azure

在 Azure 平台上创建应用程序和资源后，你现在可以将应用程序部署到主机。为了在 Azure 上部署和测试函数，请按照以下步骤部署应用程序：

1.  右键单击项目，然后选择“发布”。
2.  选择“Azure”，然后单击“下一步”按钮。
3.  选择“Azure Function App (Windows)”，然后单击“下一步”按钮。
4.  登录到你的 Azure 订阅。
5.  选择之前创建的资源组和服务应用计划。
6.  单击“发布”按钮。
7.  测试它！

你的 URL 可以在函数资源“概览”部分的 URL 属性中找到。转到浏览器并输入 URL 以测试 Azure function（将主机名替换为你自己的）：

[`www.hostname.azurewebsites.com/api/Function1`](https://www.hostname.azurewebsites.com/api/Function1)

## 请求对象

请求对象（默认变量名为 `req` 的 `HttpRequestData` 类）包含请求者发送的信息，例如：

*   正文
*   标头
*   声明
*   请求的 URL
*   方法
*   参数
*   查询

## 读取参数

为了从请求中接收 JSON 对象，必须将正文作为字符串读取，然后可以将其转换为类并传递给另一个方法。要从请求的正文中读取字符串，可以使用 `ReadAsString` 方法（清单 2-5）。

```
var requestBody = req.ReadAsString();
```

清单 2-5 如何使用 `ReadAsString` 方法

安装 `Newtonsoft` NuGet 包后，可以通过 `DeserializeObject` 方法的示例用法将字符串转换为 C# 类。此方法的用法见清单 2-6。

```
var models = JsonConvert.DeserializeObject(req.ReadAsString());
```

清单 2-6 如何使用 `Newtonsoft` 包反序列化对象

从路径中读取参数可以通过在函数的 URL 的大括号中添加变量名称，然后将该变量添加到方法参数中来实现。清单 2-7 展示了如何实现。

# Azure Functions 开发指南与示例

```csharp
[Function("ReadingFromRequest")]
public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post", Route = "ReadingFromRequest/{name}")] HttpRequestData req, string name)
{
    _logger.LogInformation("C# HTTP trigger function processed a request.");
    _logger.LogInformation(name);
    var response = req.CreateResponse(HttpStatusCode.OK);
    response.Headers.Add("Content-Type",
        "text/plain; charset=utf-8");
    response.WriteString("Welcome to Azure Functions!");
    return response;
}
```

**清单 2-7** 带有读取名称参数的 HTTP 触发器方法

在浏览器中输入以下 URL（如果更改了路由，则输入不同的 URL）：`localhost:7196/api/ReadingFromRequest/Rhonin`。然后，您应该会在终端中看到输出，如图 2-12 所示。

![图 2-12](img/616843_1_En_2_Fig12_HTML.jpg)
一个命令行界面窗口的截图。它展示了在本地开发环境中初始化和执行多个 Azure Functions 的过程，其中包括函数 1、从请求中读取以及将对象作为字符串返回。

**图 2-12** 已执行并带有日志记录的 Azure Function 截图

要从查询中读取参数，可以在问号之后通过 `HttpRequestData` 类的 `Query` 属性进行访问。代码清单 2-8 是一个如何使用 'name' 索引从查询中读取值的示例。

```csharp
var name = req.Query["name"];
```

**清单 2-8** 从查询中读取参数

此属性还具有其他方法和属性：
*   `AllKeys`/`Keys` – 它们将返回查询中所有可用的键。
*   `GetValues` – 这将返回所请求键的所有值。

## 响应对象

`HttpResponseData` 类收集将发送回请求者的输出值。它具有以下属性：
*   标头
*   正文
*   状态码
*   Cookie

响应不仅可以包含字符串，还可以包含对象（序列化后）或文件。包含字符串或类对象可以使用清单 2-9 中的代码完成。

```csharp
[Function("ReturningObjectAsString")]
public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)
{
    var response = req.CreateResponse(HttpStatusCode.OK);
    response.Headers.Add("Content-Type", "application/json");
    var objectModel = new ObjectViewModel
    {
        Name = "New post"
    };
    response.WriteString(JsonConvert.SerializeObject (objectModel));
    return response;
}
```

**清单 2-9** 带有对象响应的代码

在清单 2-9 中，我们创建了一个带有 `Name` 属性的简单 `ObjectViewModel` 变量。在使用 `WriteString` 方法的代码行中，对象首先被序列化为字符串，然后被添加到响应对象中。然后，脚本或其他 API 可以从响应的 `content` 属性中读取它。

## 路由

如果需要更改函数的路由，可以通过 `HttpTrigger` 属性中的 `Route` 属性来实现。它接受一个字符串作为参数，该字符串将成为方法的新路由。清单 2-10 中的代码展示了如何使用它。

```csharp
public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post", Route = "anotherUrl")] HttpRequestData req)
```

**清单 2-10** 在 HttpTrigger 中带有路由的代码

清单 2-11 中的代码展示了如何指定不同的路由前缀。默认前缀是 "api" 字符串。要更改此设置，请转到 `host.json` 文件并添加一个 `http` 对象；在其中，您可以添加一个 `routePrefix` 属性并分配任何其他字符串，或者将其留空以删除前缀。

```json
{
  "version": "2.0",
  "http": {
    "routePrefix": ""
  }
}
```

**清单 2-11** 带有空 routePrefix 属性的 host.json 文件

## 计时器触发器

计时器触发的函数使您能够在指定的时间间隔运行代码。它们基于 CRON 表达式。此表达式在代码的计时器触发器属性中提供。清单 2-12 是此类函数的一个示例。

```csharp
[Function("TimerFunction")]
public void Run([TimerTrigger("0 0 7 * * 1")] MyInfo myTimer)
{
    _logger.LogInformation($"Timer trigger function");
}
```

**清单 2-12** 计时器触发器代码

CRON 是一种时间精度精确到秒的表达式。函数读取以下公式：秒 分钟 小时 日 月 星期几。

以下是一些常用的 Azure CRON 表达式示例：
*   每周一早上 7 点一次：`0 0 7 * * 1`
*   每天凌晨 3 点一次：`0 0 3 * * *`
*   每小时一次：`0 0 * * * *`
*   每周五晚上 10 点一次：`0 0 22 ? * FRI`

使用了特殊字符，例如星号代表所有可能的值。问号符号用于表示没有特定值。在这个特定示例中，它表示没有特定的月份中的某一天。

有时，您可能需要在不同环境中更改 CRON 表达式，或者只是为了测试某些内容，并希望提前运行它或其他情况。因此，与其再次部署所有应用程序，可以使用添加到配置变量中的特殊引用。

清单 2-13 中的代码是一个使用引用从配置变量中读取值的示例。

```csharp
public void Run([TimerTrigger("%TimerFunctionCRON%")] MyInfo myTimer)
```

**清单 2-13** 计时器触发器代码

`appsettings.json` 配置文件中的变量将如下所示：
*   `"TimerFunctionCRON": "0 0 7 * * 1"`

CRON 变量也可以插入到 Azure 门户的 Azure Function 配置部分中，如图 2-13 所示。

![图 2-13](img/616843_1_En_2_Fig13_HTML.jpg)
一个“添加或编辑应用程序设置”对话框的截图。它包含名称和值字段。名称显示为 `timer function C R O N`，并已高亮显示。

**图 2-13** Azure Function 配置中添加新变量的截图

1.  转到 Azure Function 资源。
2.  转到左侧的“配置”部分。
3.  单击“新建应用程序设置”。
4.  输入 `TimerFunctionCRON` 作为名称。
5.  输入 `0 0 7 * * 1` 作为值。
6.  单击“确定”按钮。
7.  单击“保存”并确认。

## 持久函数

在 Azure 云无服务器服务中编写有状态函数，是通过持久函数（Azure Functions 的扩展）实现的。此扩展允许你定义具有状态的工作流。这可以通过编写一个名为编排器（orchestrator）的函数和一个有状态实体（stateful entity）来实现。它们可用于在多个实体之间拆分任务，以实现多线程处理。如果某个任务需要前一个任务的参数，它们还可以将结果从一个实体传递给另一个实体。在处理复杂流程时，持久函数尤为出色。

要在 Visual Studio 2022 中创建 Azure 持久函数，请遵循以下步骤：
1.  打开 Visual Studio 2022 程序并创建一个新项目；搜索并选择 Azure Functions 类型。
2.  输入项目名称、解决方案名称以及其他必要信息，然后点击“下一步”按钮。
3.  在附加信息中，选择 .NET 8.0 独立版本，勾选使用 Azurite 的复选框，并为函数的触发器类型选择“持久函数编排”。
4.  点击“创建”按钮。

清单 2-14 是默认模板的一个示例类。

## 清单 2-14 持久函数默认代码示例

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.DurableTask;
using Microsoft.DurableTask.Client;
using Microsoft.Extensions.Logging;
namespace DurableFunctionApp
{
    public static class Function1
    {
        [Function(nameof(Function1))]
        public static async Task<List<string>> RunOrchestrator(
            [OrchestrationTrigger] TaskOrchestrationContext context)
        {
            ILogger logger = context.CreateReplaySafeLogger (nameof(Function1));
            logger.LogInformation("Saying hello.");
            var outputs = new List<string>();
            outputs.Add(await context.CallActivityAsync(nameof(SayHello), "Tokyo"));
            outputs.Add(await context.CallActivityAsync(nameof(SayHello), "Seattle"));
            outputs.Add(await context.CallActivityAsync(nameof(SayHello), "London"));
            return outputs;
        }
        [Function(nameof(SayHello))]
        public static string SayHello([ActivityTrigger] string name, FunctionContext executionContext)
        {
            ILogger logger = executionContext.GetLogger("SayHello");
            logger.LogInformation("Saying hello to {name}.", name);
            return $"Hello {name}!";
        }
        [Function("Function1_HttpStart")]
        public static async Task<HttpResponseData> HttpStart(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req,
            [DurableClient] DurableTaskClient client,
            FunctionContext executionContext)
        {
            ILogger logger = executionContext.GetLogger ("Function1_HttpStart");
            string instanceId = await client.ScheduleNewOrchestrationInstanceAsync(
                nameof(Function1));
            logger.LogInformation("Started orchestration with ID = '{instanceId}'.", instanceId);
            return client.CreateCheckStatusResponse(req, instanceId);
        }
    }
}
```

这是 `DurableFunctionApp` 类的默认代码，用于在 Azure Functions 中创建函数链。在这个类中，定义了三个方法：

* `HttpStart` – 这是一个由 HTTP 请求触发的方法，负责启动函数编排器。
* `RunOrchestrator` – 这是一个作为函数编排器的方法，协调链中其他函数的调用。
* `SayHello` – 这是一个由编排器触发的方法，返回一条问候消息。

`ActivityTrigger` 是一个绑定属性，使你能够在持久函数中编写活动函数。活动函数是在工作流中执行特定任务的方法，例如调用 API、发送电子邮件或处理数据。编排器函数可以使用 `TaskOrchestrationContext` 对象的 `CallActivityAsync` 方法来调用活动函数。`ActivityTrigger` 属性指定了活动函数的名称和输入参数的类型。输入参数可以从参数中检索。活动函数可以使用 `return` 语句向编排器函数提供响应。

`TaskOrchestrationContext` 是 `Microsoft.DurableTask` 命名空间中的一个类，编排器使用它来执行诸如调度任务、持久计时器、等待外部事件以及获取当前编排的基本信息等操作。它是一个抽象类，为编排器执行各种操作提供了上下文对象。`TaskOrchestrationContext` 类定义在 `Microsoft.DurableTask.Abstractions.dll` 程序集中。

`TaskOrchestrationContext` 类可用于获取当前的 UTC 编排时间、当前编排实例的唯一 ID，以及编排器当前是否正在重放之前的执行。它还可用于创建一个在设定日期和时间或指定延迟后过期的持久计时器。

`TaskOrchestrationContext` 类提供了多种方法，包括 `CallActivityAsync`，它通过名称（第一个参数）和指定的输入值（第二个参数）异步调用一个活动。它还提供了 `CallSubOrchestratorAsync`，用于执行一个命名的子编排器并返回结果。

使用此类的一个示例如下：

* 应用程序向 `HttpStart` 方法发送一个包含名称参数的 HTTP 请求，例如 `https://myfunctionapp.azurewebsites.net/api/Function1_HttpStart`。
* `HttpStart` 方法将启动函数编排器 `RunOrchestrator`，并返回一组属性，其中包括唯一的实例 ID 和用于监控编排状态的 URL。
* 函数编排器 `RunOrchestrator` 将使用字符串参数调用 `SayHello` 方法。
* `SayHello` 方法将返回一条包含给定名称的问候消息，例如“Hello, Tokyo!”。
* 函数编排器 `RunOrchestrator` 将结束编排，并将结果返回给 `HttpStart` 方法。
* `HttpStart` 方法将返回一个包含编排对象的 HTTP 响应。

返回的对象具有以下属性：

* `Id` – 正在运行的编排的唯一 GUID。
* `purgeHistoryDeleteUri` – 可用于删除编排历史的 URL。
* `sendEventPostUri` – 如果工作流需要，用于发送事件的 URL。
* `statusQueryGetUri` – 用于检查当前编排状态的 URL。
* `terminatePostUri` – 可用于取消正在运行的编排及其任务的 URL。

## 获取结果并检查状态

将 `statusQueryGetUri` 返回对象属性中的 URL 复制并粘贴到浏览器中（如图 2-14 所示），将显示一个包含以下属性的新对象：

* `name` – 编排器的名称。
* `instanceId` – 特定实例运行的 GUID。
* `runtimeStatus` – 编排器的状态。
* `input` – 包含传递给编排器的输入。
* `customStatus` – 如果提供了自定义状态，则包含该状态。例如，可以是当前正在进行的活动触发器的名称。
* `output` – 编排器完成时的输出。
* `createdTime` – 编排的开始时间。
* `lastUpdatedTime` – 历史记录的最后更新时间。

以下是 `runtimeStatus` 属性的可能值：

![图 2-14](img/616843_1_En_2_Fig14_HTML.jpg)
*本地主机网页的屏幕截图。它包含 14 行代码，包括名称、实例 ID、运行时状态、输入、自定义状态、输出、创建时间和最后更新时间。*
**图 2-14** 获取 Azure 函数的状态和结果

* `Pending` – 函数正在等待启动。
* `Running` – 函数正在积极执行。
* `Completed` – 函数已成功完成。
* `Failed` – 函数遇到错误或未处理的异常。
* `Canceled` – 函数已被用户或计时器过期取消。
* `Terminated` – 函数已被用户终止。

## 持久函数 – 链式模式

# 函数链式调用

函数链式调用是指一系列函数按照特定顺序执行，将前一个函数的结果作为后一个函数的输入。这创建了一个方法调用序列，可以根据前一个函数的结果应用不同的操作。这在某些场景下至关重要。

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.DurableTask;
using Microsoft.DurableTask.Client;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;
namespace FunctionAppChaining
{
    public static class Function1
    {
        [Function(nameof(Function1))]
        public static async Task<List<string>> RunOrchestrator(
            [OrchestrationTrigger] TaskOrchestrationContext context)
        {
            Ilogger logger = context.CreateReplaySafeLogger(nameof(Function1));
            logger.LogInformation("Starting Orchestrator...");
            var results = new List<string>();
            var inputEntity = context.GetInput();
            var entity = await context.CallActivityAsync(nameof(SavingDataToDb), inputEntity);
            results.Add(await context.CallActivityAsync(nameof(SendingNotification), entity));
            return results;
        }

        [Function(nameof(SavingDataToDb))]
        public static OrderEntity SavingDataToDb([ActivityTrigger] OrderEntity entity, FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger(nameof(SavingDataToDb));
            entity.Id = 1;
            return entity;
        }

        [Function(nameof(SendingNotification))]
        public static string SendingNotification([ActivityTrigger] OrderEntity dbEntity, FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger(nameof(SendingNotification));
            return dbEntity.Id.ToString();
        }

        [Function("Function1_HttpStart")]
        public static async Task<HttpResponseData> HttpStart(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req,
            [DurableClient] DurableTaskClient client,
            FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger("Function1_HttpStart");
            var data = await req.ReadFromJsonAsync();
            string instanceId = await client.ScheduleNewOrchestrationInstanceAsync(
                nameof(Function1), data);
            return client.CreateCheckStatusResponse(req, instanceId);
        }
    }

    public class OrderEntity
    {
        public int Id { get; set; }
        public int Quantity { get; set; }
        public string ProductName { get; set; }
        public string UserGuid { get; set; }
    }
}
```

清单 2-15 演示如何传递结果的代码

清单 2-15 中的代码是一个持久函数的示例，它模拟了一个工作流：先将数据添加到数据库，然后发送通知。首先，必须以 JSON 格式在请求体中包含 `Order` 实体来请求 `HttpStart` 方法。`Order` 类具有简单的属性，如 `Id`、`ProductName`、`Quantity` 和 `UserGuid`。使用 `ReadFromJsonAsync()` 方法解析请求中的 JSON 数据后，该函数使用 `ScheduleNewOrchestrationInstanceAsync()` 调度一个新的编排实例。

编排函数的名称为 `Function1`，传递给它的数据是反序列化后的订单实体。使用 `GetInput()` 方法，它读取参数并将其转换为正确的类。当使用 `CallActivityAsync()` 方法调用活动触发器时，它将模型作为第二个参数传递。提供的泛型类型将是该方法的输出。

`SavingDataToDb` 模拟了在数据库中保存模型并添加 `Id` 属性的过程。第一个参数是我们的输入；它可以是一个字符串、整数，或者在本例中是一个类。然后，模型被发送到 `SendingNotification` 活动方法，该方法模拟发送通知。最后，`HttpStart` 函数使用 `CreateCheckStatusResponse()` 方法，传入请求和实例 ID 来返回响应。

为了测试此函数，可以使用清单 2-16 中的 PowerShell 脚本来请求它。

```powershell
$uri = "http://localhost:7166/api/Function1_HttpStart"
$body = @{
    ProductName = "Book"
    Quantity = 1
    UserGuid = "dbcb2026-e6f4-461d-b329-fde3fa4fcfd6"
}
$response = Invoke-RestMethod -Method Post -Uri $uri-ContentType "application/json" -Body ($body | ConvertTo-Json)
$response
```

清单 2-16 用于在 Azure 函数上发起请求的 PowerShell 脚本

该脚本包含以下变量：

*   `$uri` – 应用程序的 URI
*   `$body` – JSON 格式的订单类
*   `$response` – 包含来自 `Invoke-RestMethod` 的响应。

此脚本准备数据和地址，然后使用 `Method` (Post)、`Content-Type` (application/json)、`Uri` (`$uri`) 和 `Body` (`$body`) 等参数调用服务器。在终端窗口（图 2-15）中，可以看到已执行方法的日志。它们显示了每个被调用的方法，并且可以追踪到这些方法按顺序被调用，并传递了正确的数据。

![](img/616843_1_En_2_Fig15_HTML.jpg)

一个命令行界面窗口的截图。它显示了包含函数执行的日志，包括编排启动、单个函数调用、将数据保存到数据库以及通知。每个日志都带有特定的时间戳和用于追踪的唯一标识符。

**图 2-15** 显示函数日志的终端截图

## 持久函数 – 扇出/扇入模式

当需要同时运行多个函数然后合并输出时，扇出/扇入模式就派上了用场。结果可以保存到存储帐户、通过电子邮件发送，或由函数通过 URL 结果返回。扇出/扇入模式允许并行执行多个函数，这可以显著提高性能并减少执行时间。通过将工作负载分配到多个函数，该模式最大限度地提高了资源利用率，并确保有效利用可用计算能力。此外，该模式通过将大量数据拆分成更小的块、同时处理它们，然后合并结果，从而高效地处理大量数据。

# 清单 2-17：扇出/扇入代码模式

以下是一个持久函数的 C# 代码实现，它模拟了将订单保存到数据库的工作流。

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.DurableTask;
using Microsoft.DurableTask.Client;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace AzureAdveture_2_DurableFanoutFanin
{
    public static class Function
    {
        [Function(nameof(Function))]
        public static async Task<List<string>> RunOrchestrator(
            [OrchestrationTrigger] TaskOrchestrationContext context)
        {
            Ilogger logger = context.CreateReplaySafeLogger(nameof(Function));
            var orderModels = context.GetInput<List<OrderEntity>>();
            var saveTasks = new List<Task<string>>();
            foreach (var order in orderModels)
            {
                saveTasks.Add(context.CallActivityAsync<string>(nameof(SaveMultipleOrders), order));
            }
            await Task.WhenAll(saveTasks);
            return saveTasks.Select(task => task.Result).ToList();
        }

        [Function(nameof(SaveMultipleOrders))]
        public static string SaveMultipleOrders([ActivityTrigger] OrderEntity model, FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger(nameof (SaveMultipleOrders));
            model.Id = Guid.NewGuid().ToString();
            logger.LogInformation($"Saving order number: {model.Id}");
            return model.Id;
        }

        [Function("Function_HttpStart")]
        public static async Task<HttpResponseData> HttpStart(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req,
            [DurableClient] DurableTaskClient client,
            FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger ("Function_HttpStart");
            var orders = req.ReadFromJsonAsync<List<OrderEntity>>();
            string instanceId = await client.ScheduleNewOrchestrationInstanceAsync(
                nameof(Function), orders);
            logger.LogInformation("Started orchestration with ID = '{instanceId}'.", instanceId);
            return client.CreateCheckStatusResponse(req, instanceId);
        }

        public class OrderEntity
        {
            public string Id { get; set; }
            public int Quantity { get; set; }
            public string ProductName { get; set; }
            public string UserGuid { get; set; }
        }
    }
}
```

与前面的示例一样，我们在 `HttpStart` 方法中从请求正文读取数据，然后启动编排。编排函数为每个订单运行 `SaveMultipleOrders` 方法，这是一个 `ActivityTrigger` 类型的函数。它们并行运行，其 promise 被添加到列表中。然后等待所有 promise 完成，直到它们将数据保存到数据库中。所有函数都将返回一个 GUID 字符串。然后它们都被读取并返回给主函数，并可由应用程序收集。

# 清单 2-18：用于调用 Azure 函数的 PowerShell 脚本

为了测试此函数，可以使用以下 PowerShell 脚本向其发送请求。

```powershell
$uri = "http://localhost:7166/api/Function1_HttpStart"
$body = @(
    @{
        ProductName = "Book"
        Quantity = 1
        UserGuid = "dbcb2026-e6f4-461d-b329-fde3fa4fcfd6"
    },
    @{
        ProductName = "Pen"
        Quantity = 13
        UserGuid = "2e98e4a2-42d4-45df-9c20-bea2aa5b2750"
    },
    @{
        ProductName = "Notebook"
        Quantity = 22
        UserGuid = "f3fd9053-eb2c-490a-8b13-bc27485c9f1e"
    }
)
$response = Invoke-RestMethod -Method Post -Uri $uri -ContentType "application/json" -Body ($body | ConvertTo-Json)
$response
```

## 持久函数 – 监控模式

当需要监控长时间运行的工作流的进度时，监控模式就派上了用场。它允许你跟踪工作流的不同阶段，并确保任务按时完成。此外，监控提供了关于工作流效率的宝贵反馈和见解，帮助你识别任何瓶颈或需要改进的领域。通过持续了解进度，你可以及时进行调整，以确保工作流成功完成。

# Azure 持久函数模式示例

## 监控模式

清单 2-19 展示了监控模式的代码。

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.DurableTask;
using Microsoft.DurableTask.Client;
using Microsoft.Extensions.Logging;
namespace AzureAdventure2_MonitoringPattern
{
    public static class Function1
    {
        [Function(nameof(Function1))]
        public static async Task<string> RunOrchestrator(
            [OrchestrationTrigger] TaskOrchestrationContext context)
        {
            Ilogger logger = context.CreateReplaySafeLogger(nameof(Function1));
            using var canncelationToken = new CancellationTokenSource();
            var expiryTime = TimeSpan.FromMinutes(20);
            var expiryTask = context.CreateTimer(context.CurrentUtcDateTime.Add(expiryTime), canncelationToken.Token);
            var resultTask = context.CallActivityAsync<string> (nameof(LongRunningTask), "Inputs");
            await Task.WhenAny(resultTask, expiryTask);
            if (resultTask.IsCompletedSuccessfully)
            {
                return "Task completed successfully";
            }
            return "Timeout!";
        }
        [Function(nameof(LongRunningTask))]
        public static string LongRunningTask([ActivityTrigger] string name, FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger(nameof (LongRunningTask));
            Task.Delay(TimeSpan.FromMinutes(1));
            return "Completed";
        }
        [Function("Function1_HttpStart")]
        public static async Task<HttpResponseData> HttpStart(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req,
            [DurableClient] DurableTaskClient client,
            FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger ("Function1_HttpStart");
            string instanceId = await client.ScheduleNew OrchestrationInstanceAsync(
                nameof(Function1));
            logger.LogInformation("Started orchestration with ID = '{instanceId}'.", instanceId);
            return client.CreateCheckStatusResponse(req, instanceId);
        }
    }
}
```

在清单 2-19 中，`LongRunningTask` 方法延迟一分钟以模拟工作负载。在 `Function1` 方法中，创建了 `Cancellation` token，然后创建了 `Timer`，最后调用了 `LongRunningTask`。`Task.WhenAny` 等待两个任务中哪一个先完成。然后，如果任务成功完成，则返回结果；否则，将返回“Timeout!”字符串。

## 人工交互模式

持久函数 – 人工交互模式。

当工作流依赖于与人类用户的交互时，人工交互模式就派上了用场。它允许程序暂停并等待用户输入，然后再进行下一步。这种模式可以通过结合使用计时器、事件和用户界面控件来实现。通过使用人工交互模式，程序可以有效地与用户交互，提供指令、收集输入并响应用户操作。

清单 2-20 展示了人工交互模式的代码。

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.DurableTask;
using Microsoft.DurableTask.Client;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;
namespace AzureAdventure2_HumanInteraction
{
    public static class Function1
    {
        [Function(nameof(Function1))]
        public static async Task RunOrchestrator(
            [OrchestrationTrigger] TaskOrchestrationContext context)
        {
            Ilogger logger = context.CreateReplaySafeLogger (nameof(Function1));
            var response = await context.WaitForExternalEvent ("Approve");
            logger.LogInformation($"User Response: {JsonConvert.SerializeObject(response)}");
            // do other required actions, like calling other Activity Trigger to save the data into the database
        }
        [Function("Function1_HttpStart")]
        public static async Task HttpStart(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req,
            [DurableClient] DurableTaskClient client,
            FunctionContext executionContext)
        {
            Ilogger logger = executionContext.GetLogger ("Function1_HttpStart");
            string instanceId = await client.ScheduleNew OrchestrationInstanceAsync(
                nameof(Function1));
            logger.LogInformation("Started orchestration with ID = '{instanceId}'.", instanceId);
            return client.CreateCheckStatusResponse(req, instanceId);
        }
    }
    public class EventResponse
    {
        public bool IsApproved { get; set; }
        public string Comments { get; set; }
    }
}
```

在清单 2-20 中，是一个如何使用 Azure 持久函数实现人工交互模式的示例。该代码由两个函数组成：一个是协调器函数，另一个是 HTTP 触发器函数。

名为 `Function1` 的协调器函数负责帮助组织流程的逻辑。它使用 `TaskOrchestrationContext` 参数来访问持久函数 API。它做的第一件事是等待一个名为“Approve”的外部事件，该事件代表人工输入或其他应用程序。该外部事件由一个允许用户批准或拒绝请求的 Web 应用程序或移动应用程序发送。协调器函数将事件数据作为 `EventResponse` 对象接收，该对象包含两个属性：`IsApproved` 和 `Comments`。然后，协调器函数记录用户响应，并可能执行其他操作，例如调用另一个活动函数将数据保存到数据库中。

此代码演示了如何在无服务器环境中使用 Azure 持久函数实现人工交互模式。它展示了如何使用协调器触发器和持久客户端属性、如何等待外部事件以及如何处理事件数据。

为了执行此示例，首先在 Visual Studio 中运行项目，然后运行清单 2-21 中的 PowerShell 脚本。

```
$uri = "http://localhost:7039/runtime/webhooks/durabletask/instances/873f3ac035b2472eb78a9680c09a41b4/raiseEvent/Approve?code=a_rrOi9qAbO8wk-BKXohgFCbl0SwE7RYmJhobr6Xgs3tAzFug7_96g=="
$body = @{
IsApproved = $true
Comments = "Some Comments"
}
$response = Invoke-RestMethod -Method Post -Uri $uri -ContentType "application/json" -Body ($body | ConvertTo-Json)
$response
```

清单 2-21

用于与 Azure 函数交互的 PowerShell 脚本

该代码使用 POST 方法调用包含特定对象的 URL。在图 2-16 的截图中，记录器显示了用户响应对象。该事件可以更改，可以是简单的字符串、整数或布尔值。

![](img/616843_1_En_2_Fig16_HTML.jpg)

一个命令行界面窗口的截图。它展示了函数的协调和执行过程，包括初始化、调度和编排、单个函数的执行以及用户响应。

图 2-16

显示运行 Azure 持久函数结果的终端截图

## 缩放

Azure Functions 的缩放是指根据函数应用接收的需求或负载，调整分配给它的资源量的过程。Azure Functions 的缩放可以是自动的，也可以是手动的，具体取决于函数应用的托管计划与配置。

自动缩放意味着 Azure Functions 基础架构会根据导致应用函数激活的事件数量，动态地增加或减少函数主机的实例。例如，如果某个 HTTP 请求触发了一项服务，缩放控制器会监控每秒的请求速率，并相应地横向扩展函数应用。同样，如果某个队列消息触发了一个函数，缩放控制器会监控队列长度，并横向扩展函数应用以更快地处理消息。

手动缩放意味着开发人员或管理员指定在任何给定时间运行的函数主机实例数量。此选项适用于使用专用托管计划或应用服务环境 (ASE) 的函数应用。手动缩放可以更可控、更可预测地管理函数应用的性能和成本，但需要更多的管理和监控工作。

一个基于 CPU 使用率的 Azure Functions 缩放示例如下：当函数应用使用消耗托管计划时，它会根据 CPU 和内存压力自动横向扩展。如果某个函数应用因密集计算而导致 CPU 使用率激增，缩放控制器将添加更多函数主机实例来分散负载并维持最佳性能。

一个基于每秒请求数进行 Azure Functions 缩放的示例如下：当函数应用因高流量而收到大量 HTTP 请求时，它会根据每秒事件数自动横向扩展。为了处理这些请求并防止延迟或超时，缩放控制器将创建更多函数主机实例。在图 2-17 中，图表展示了实施自动缩放配置后会发生什么；函数将添加更多实例来处理流量。

![](img/616843_1_En_2_Fig17_HTML.jpg)

一个图表，展示了 Azure 函数实例 1 如何向不同的 Azure 函数添加实例。

图 2-17

增加 Azure 函数实例示意图

要使用 Azure 门户添加规则，可以按照以下步骤操作：

![](img/616843_1_En_2_Fig19_HTML.jpg)

一个页面截图。其中包含选定的自定义自动缩放，包括自动缩放设置名称、资源组、实例计数、删除警告、缩放模式、规则、实例限制和计划。

图 2-19

自定义自动缩放

![](img/616843_1_En_2_Fig18_HTML.jpg)

一个缩放页面截图。其中包含横向扩展方法，包括手动和基于规则的选项。基于规则的选项被高亮显示。其中包含文本，内容为：应用服务提供了多种功能，帮助应用程序在缩放需求变化时发挥最佳性能。

图 2-18

基于规则的缩放选项

转到你的 Azure 函数，进入“横向扩展 (应用服务计划)”，并勾选“基于规则”选项，如图 2-18 所示。

在下一个站点上，选择“自定义自动缩放”，你应该会看到图 2-19 所示的内容。点击“添加规则”，你应该会看到一个带有配置选项的侧面板；你可以像图 2-20 那样设置值。选择“标准指标”作为指标命名空间，选择“CPU 百分比”作为指标名称；在“运算符”字段中，选择“大于”，并将阈值设置为 70，持续时间设置为 10 分钟，增加计数设置为 1，时间聚合统计信息设置为“平均值”。

![](img/616843_1_En_2_Fig20_HTML.jpg)

一个缩放规则窗口的截图。其中包括指标源、资源类型、资源、指标命名空间、指标名称、维度名称、运算符、维度值、CPU 百分比、运算符、持续时间、时间粒度以及操作。它有一个呈下降趋势的折线图。

图 2-20

用于增加实例的缩放规则

要减少实例数量，请添加另一条规则，但将“操作”字段设置为“减少计数”，如图 2-21 所示。

![](img/616843_1_En_2_Fig21_HTML.jpg)

一个操作对话框的截图。其中包括以下字段：操作、冷却时间（分钟）和实例计数。

图 2-21

将实例减少 1 个

如果你更喜欢使用命令行，可以通过 Azure CLI 设置自动缩放规则，如清单 2-22 所示。

```
az monitor autoscale create –-resource azure-function-1 -–resource-group Azure-Function-1 --name CPUAutoScale --count 1 --min-count 1 --max-count 10
az monitor autoscale rule create -g Azure-Function-1 --autoscale-name CPUAutoScale --scale out 1 --condition "Percentage CPU > 70 avg 5m"
az monitor autoscale rule create -g Azure-Function-1 --autoscale-name CPUAutoScale --scale in 1 --condition "Percentage CPU < 30 avg 1m"
```

清单 2-22

用于创建配置的 CLI 命令

这些命令为具有指定 ID 的资源创建了一个自动缩放设置。该设置的名称为 `CPUAutoScale`，并指定该资源默认应有一个实例。横向扩展或缩减的条件基于五分钟平均 CPU 使用率的百分比。`min-count` 参数用于设置最小值。`max-count` 参数用于设置资源可以拥有的最大实例数量。在此示例中，我们可以拥有 1 到 10 个实例。

同样的自动缩放规则也可以通过清单 2-23 中的 Bicep 来应用。

```
resource myFunction 'Microsoft.Web/sites@2022-09-01' = {
name: 'myFunction'
location: resourceGroup().location
kind: 'functionapp'
properties: {
serverFarmId: plan.id
siteConfig: {
appSettings: [
{
name: 'FUNCTIONS_WORKER_RUNTIME'
value: 'dotnet'
}
]
}
}
}
resource autoscalRule 'Microsoft.Insights/autoscalesettings@2022-10-01' = {
name: 'CPUAutoScale'
location: resourceGroup().location
properties: {
profiles: [
{
name: 'defaultProfile'
capacity: {
minimum: '1'
maximum: '10'
default: '10'
}
rules: [
{
metricTrigger: {
metricName: 'Percentage CPU'
metricResourceUri: myFunction.id
timeGrain: 'PT1M'
statistic: 'Average'
timeWindow: 'PT5M'
timeAggregation: 'Average'
operator: 'GreaterThan'
threshold: 70
}
scaleAction: {
direction: 'Increase'
type: 'ChangeCount'
value: '1'
cooldown: 'PT1M'
}
}
]
}
]
}
}
```

清单 2-23

包含自动缩放规则的 Bicep

清单 2-24 中的代码展示了一个使用 Azure CLI 为 Azure 函数创建自动缩放的示例命令。该命令创建了一条自动缩放规则，当过去五分钟内的请求总数超过 100 时，将实例数量横向扩展一个；当请求数低于 50 时，则横向缩减一个。该命令还将最大实例数设置为 10，最小实例数设置为 1。该命令假定资源组、函数应用和存储账户已经创建好。

```bash
az monitor autoscale create --resource-group Azure-Function-1 --name RequestsAutoscale --resource-type Microsoft.Web/sites --resource azure-function-1 --min-count 1 --max-count 10
az monitor autoscale rule create --resource-group Azure-Function-1 --autoscale-name RequestsAutoscale --scale out 1 --cooldown 1 --condition "requests > 100 avg 5m"
az monitor autoscale rule create --resource-group Azure-Function-1 --autoscale-name RequestsAutoscale --scale in 1 --cooldown 1 --condition "requests < 50 avg 5m"
```

清单 2-25 中的 bicep 文件创建了相同的规则。

```bicep
resource azureFunction 'Microsoft.Web/sites@2022-09-01' = {
  name: 'azureFunction'
  location: resourceGroup().location
  properties: {
    serverFarmId: plan.id
  }
}
resource RequestsAutoscale 'Microsoft.Insights/autoscalesettings@2022-10-01' = {
  name: 'RequestsAutoscale'
  location: resourceGroup().location
  properties: {
    profiles: [
      {
        name: 'Default'
        capacity: {
          minimum: '1'
          maximum: '10'
          default: '1'
        }
        rules: [
          {
            metricTrigger: {
              metricName: 'Requests'
              metricResourceUri: azureFunction.id
              timeGrain: 'PT1M'
              statistic: 'Average'
              timeWindow: 'PT5M'
              timeAggregation: 'Average'
              operator: 'GreaterThan'
              threshold: 100
            }
            scaleAction: {
              direction: 'Increase'
              type: 'ChangeCount'
              value: '1'
              cooldown: 'PT1M'
            }
          }
          {
            metricTrigger: {
              metricName: 'Requests'
              metricResourceUri: azureFunction.id
              timeGrain: 'PT1M'
              statistic: 'Average'
              timeWindow: 'PT5M'
              timeAggregation: 'Average'
              operator: 'LessThan'
              threshold: 50
            }
            scaleAction: {
              direction: 'Decrease'
              type: 'ChangeCount'
              value: '1'
              cooldown: 'PT1M'
            }
          }
        ]
      }
    ]
  }
}
```

## 始终开启功能

Azure Functions 中的“始终开启”功能在维持最佳性能方面起着至关重要的作用。Azure Function 应用程序资源将在 20 分钟后释放。它会 ping Azure Function 以使其保持活动状态。启用“始终开启”后，函数应用将持续运行，确保它始终准备好响应传入请求，即使在低流量期间也是如此。这消除了在需求突然增加时扩展实例的任何潜在延迟。通过保持函数应用处于热状态，“始终开启”功能显著减少了延迟，并确保了用户的无缝体验。

“始终开启”功能只能在专用应用服务计划（基本、标准和高级层）上启用。此功能在消耗计划上不可用。图 2-22 中的截图展示了如何更改应用服务计划。要在 Azure Function 资源上更改它，可以按照以下步骤操作：

![更改应用服务计划对话框的截图。它列出了应用服务计划和目标计划详细信息下的选项，包括计划类型、应用服务计划、资源组、区域和定价层。](img/616843_1_En_2_Fig22_HTML.jpg)

图 2-22：更改 Azure Function 的应用服务计划的截图

*   转到 Azure Function。
*   找到并单击“更改应用服务计划”。
*   从“计划类型”选项中选择“函数高级版”。
*   如有需要，更改名称；否则将是一个随机字符串。
*   根据应用程序的需求和要求更改“定价层”。

可以通过几种不同的方式在 Azure Function 上启用具有合适应用服务计划的功能。

可以通过清单 2-26 中的 Azure CLI 启用它。

```bash
az functionapp config set -g Function1ResourceGroup -n Function1 --always-on true
```

要通过 Bicep 文件启用它，请在 `siteConfig` 部分插入一个值为 `true` 的 `alwaysOn` 属性并将其设置为 `true`，如清单 2-27 中的代码片段所示。

```bicep
resource functionApp 'Microsoft.Web/sites@2022-09-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: hostingPlan.id
    siteConfig: {
      alwaysOn: true
    }
    // 为清晰起见，其余代码已省略
  }
}
```

要通过 Azure 门户函数配置启用“始终开启”，如图 2-23 所示，请按照以下步骤操作：

![页面截图。它列出了常规设置下的选项，包括堆栈和平台设置。堆栈包括堆栈和 .NET 版本。平台设置包括平台、管道版本、FTP 状态、HTTP 版本、WebSocket 和始终开启。](img/616843_1_En_2_Fig23_HTML.jpg)

图 2-23：在 Azure Function 上启用“始终开启”功能的截图

*   转到你的 Azure Function。
*   在左侧搜索并单击“配置”部分。
*   搜索“常规设置”选项卡并选择它。
*   在“始终开启”选项旁边的单选框中，选择“开启”选项，如图所示。

## 身份验证

你可以使用各种身份验证方法来保护你的函数并控制谁可以访问它们。Azure Functions 中一些内置的身份验证类型如下：

*   `匿名` – 无需身份验证。任何人都可以调用你的函数。
*   `管理员` – 在这种情况下，调用你的函数或同一函数应用中的任何其他函数都需要一个主密钥。你可以像查看函数密钥一样查看这些密钥。
*   `函数` – 此身份验证类型需要一个函数密钥才能访问该函数。函数密钥特定于单个函数，并且可以独立管理。

要使用内置密钥进行身份验证，请按照以下步骤操作：

![窗口截图。它列出了新主机密钥下的选项，包括名称和值对应的系统密钥，以及名称及其对应值的主机密钥。](img/616843_1_En_2_Fig24_HTML.jpg)

图 2-24：Azure Function 的主机密钥列表

*   通过门户转到你的 Azure Function 资源。
*   在左侧，选择“应用密钥”部分。
*   将你的密钥复制到你的请求中（如图 2-24 所示）。
*   在请求 URL 的末尾包含一个参数，`?code={key}`，其中 `{key}` 占位符被替换为密钥中的值。

### 通过 Azure 门户进行身份验证

为了通过 Azure 门户设置身份验证，你必须：

*   在门户中转到你的函数应用，然后在“设置”下选择“身份验证/授权”。

![通过 Azure 门户设置身份验证的界面截图](img/616843_1_En_2_Fig25_HTML.jpg)

窗口截图。其中包含一个类似人物的图标，以及文字“选择标识提供者来管理应用程序的用户标识和身份验证流程”，并且“添加标识提供者”选项被高亮显示。

图 2-25 Azure 函数的身份验证

![图 2-25](img/616843_1_En_2_Fig26_HTML.jpg)

“添加标识提供者”对话框的截图。它列出了“基本信息”下的选项，其中包括标识提供者，有 Microsoft、Apple 和 Facebook。

图 2-26 选择标识提供者

*   单击“添加标识提供者”，然后从列表中选择一个标识提供者，如图 2-25 和 2-26 所示。

![图 2-27](img/616843_1_En_2_Fig27_HTML.jpg)

“添加标识提供者”对话框的截图。它列出了“基本信息”下的选项，包括标识提供者、租户类型、应用注册（包含类型、名称和受支持的帐户类型），以及应用服务身份验证设置（包含限制访问和未经身份验证的请求）。

图 2-27 配置标识提供者设置

*   配置标识提供者设置，例如客户端 ID、客户端密码、允许的令牌受众等，如图 2-27 所示。

![图 2-28](img/616843_1_En_2_Fig28_HTML.jpg)

“Azure 函数 2 身份验证”对话框的截图。它列出了“身份验证”下的选项，包括应用服务身份验证、限制访问、未经授权的请求、令牌存储和标识提供者。标识提供者包括应用 ID、了解详细信息、编辑和删除选项。

图 2-28 已配置的 Azure 函数身份验证

*   （可选）启用其他设置，例如令牌存储、未经身份验证的请求处理等。
*   保存更改并重启你的函数应用。结果应在右上角显示一条通知，如图 2-28 所示。

要在 C# 代码中访问用户令牌，你可以使用 `HttpRequestData` 类的 `Identities` 属性。它将返回一个 `ClaimIdentity` 列表对象，其中包含有关已验证用户的信息，例如姓名、租户、电子邮件以及许多其他声明。清单 2-28 展示了如何使用内置属性和自定义属性从 `Identity` 类读取属性。需要注意的是，在 localhost 测试期间，声明可能为空。

```csharp
[Function("Function1")]
public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)
{
    var identityName = req.Identities.FirstOrDefault().Name;
    var email = req.Identities.FirstOrDefault().FindFirst("Email");
    return req.CreateResponse(HttpStatusCode.OK);
}
```
清单 2-28 在独立函数中读取标识

## 创建中间件

你可以创建一个中间件函数，作为其他函数的代理。中间件函数是一个普通的 HTTP 触发函数，它接收请求，执行一些逻辑，然后使用 HTTP 客户端将请求转发给另一个函数。

使用中间件的示例场景包括：

*   自定义身份验证
*   修改传入或传出的消息
*   验证数据
*   附加日志记录

清单 2-29 是一个用于 Azure Functions 的自定义中间件示例。该代码使用了 `Microsoft.Azure.Functions.Worker` 命名空间，其中包含 .NET 辅助角色的类型和接口。它还使用了 `Microsoft.Azure.Functions.Worker.Http` 命名空间，其中包含用于处理 HTTP 触发器和绑定的类型和接口。该代码定义了一个名为 `CustomMiddleware` 的类，该类引用了 `IFunctionsWorkerMiddleware` 接口。它要求该类实现一个名为 `Invoke` 的方法，该方法接受两个参数：一个 `FunctionContext` 对象和一个 `FunctionExecutionDelegate` 对象。`FunctionContext` 对象提供对函数应用配置、绑定、记录器和其他服务的访问。`FunctionExecutionDelegate` 对象表示管道中的下一个中间件或函数。

`Invoke` 方法执行多项任务来操作 HTTP 请求和响应。首先，它使用 `BindingContext` 对象的 `BindingData` 属性从请求路径中读取一个参数。该代码使用 `TryGetValue` 方法查找 `name` 参数的值并将其存储在名为 `name` 的变量中。然后，它使用 `FunctionContext` 对象上的 `GetHttpRequestDataAsync` 扩展方法获取 `HttpRequestData` 对象的实例。此对象表示 HTTP 请求和响应数据，例如标头、正文、查询、状态代码等。`HttpRequestData` 类与 HTTP 触发器 Azure 函数中使用的类相同。然后，该代码使用 `HttpRequestData` 对象的 `Headers` 属性从请求中获取特定标头。HTTP 标头在此属性中由一组键值对表示。该代码使用 `FirstOrDefault` 方法获取键为“Authorization”的标头，并将其存储在名为 `authorizationHeader` 的变量中。然后，它使用 `HttpRequestData` 对象上的 `ReadAsStringAsync` 方法获取请求的正文。此函数将请求正文的内容作为字符串返回。该代码将此字符串存储在名为 `body` 的变量中。

然后，该代码使用 `HttpRequestData` 对象的 `Query` 属性从请求的查询字符串中获取一些参数。此属性是 `QueryCollection` 的一个实例，它是一个表示查询参数的键值对集合。该代码使用 `GetValues` 方法获取与键 `id` 关联的所有值，并将其分配给名为 `id1` 的变量。接下来，它使用 `FunctionContext` 对象的 `Identities` 属性从请求的标识中获取一些声明。这是一个 `ClaimsIdentity` 类类型对象的集合，表示与请求关联的标识。该代码使用 `FirstOrDefault` 方法获取第一个标识，然后获取其 `NameClaimType` 属性，该属性返回一个表示名称声明的声明类型的字符串。该代码将此字符串存储在名为 `name2` 的变量中。最后，它使用 `FunctionExecutionDelegate` 对象的 `Invoke` 方法，并将 `FunctionContext` 对象作为参数传递，以调用管道中的中间件或函数。

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Azure.Functions.Worker.Middleware;

namespace AzureAdventure_Middleware
{
    public class CustomMiddleware : IFunctionsWorkerMiddleware
    {
        public async Task Invoke(FunctionContext context, FunctionExecutionDelegate next)
        {
            context.BindingContext.BindingData.TryGetValue("name", out var name);
            var data = await context.GetHttpRequestDataAsync();
            // 获取标头
            var header = data.Headers.FirstOrDefault(h => h.Key.Equals("Authorization"));
            // 获取正文
            var body = await data.ReadAsStringAsync();
            // 从查询中获取参数
            var id1 = data.Query.GetValues("id");
            // 获取声明
            var name2 = data.Identities.FirstOrDefault()?.NameClaimType;
            await next.Invoke(context);
        }
    }
}
```
清单 2-29 一个自定义中间件

## Azure Function 门户概述

部署 Bicep 文件后，会创建一些资源。现在我们将仔细查看 Azure Function 资源，了解有哪些选项以及可以通过 Azure 门户执行哪些操作。

图 2-29 是 Azure Function 管理视图的截图。其中包含一些有用的信息，例如状态（正在运行或已停止）、函数地址 URL（可通过该地址请求函数）、标签以及当前使用的应用服务计划。左侧有一个侧边菜单。本书将深入介绍以下部分内容：

![图 2-29](img/616843_1_En_2_Fig29_HTML.jpg)

Azure Function 2 对话框的截图。它列出了概览下的选项以及基本信息，包括`资源组`、`状态`、`运行中`、`位置`、`西欧`、`订阅`、`订阅 ID`、`标签`和`函数`。

图 2-29

Azure 站点上函数应用的截图

*   `访问控制 (IAM)` – 授予其他用户或资源对当前应用程序的访问权限。
*   `标签` – 用于对具有相同用途或属于同一部门的资源进行分组或查找。
*   `活动日志` – 资源变更的历史记录。
*   `部署槽位` – 当前应用程序所有相关槽位的列表。通常至少有两个槽位：`暂存槽位`和`生产槽位`。当应用程序准备就绪并部署后，可以将其与`暂存槽位`交换到`生产槽位`，并且不会出现服务不可用的情况。
*   `配置` – 在此部分，可以插入环境变量，并选择应用程序的语言和版本。
*   `身份验证` – 如果需要，可以使用内置的身份验证来保护应用程序。
*   `Application Insights` – 在此部分，可以配置额外的日志记录。
*   `网络` – 如果解决方案需要，所有资源都可以通过内部虚拟网络进行连接。
*   `标识` – 可以激活此功能，以允许其他应用程序仅使用托管标识（无需机密）连接到该资源。它将在 Azure Active Directory 中创建一个应用程序，其他资源可以使用它进行授权。
*   `高级工具` – 提供对`Kudu`的访问权限，`Kudu`是一个强大的工具，用于处理环境变量、命令控制台、访问应用程序文件以及许多其他选项。
*   `CORS` – 允许限制可以访问应用程序的地址。
*   `日志` – 所有日志都应在此处可用，并且可以配置为保存在存储帐户中。

## 标签

Azure 标签是一项功能，允许用户为其 Azure 资源（例如`资源组`、Azure Functions、`存储帐户`、`Web 应用`和`数据库`）分配元数据。更多支持的资源可以在 Microsoft 网站上找到。并非所有资源都能使用标签。标签可用于多种目的，例如按类别组织资源、跟踪成本、强制执行策略以及自动化任务。

业务用户可以使用 Azure 标签按业务部门、项目、环境或任何对其组织有意义的其他标准对资源进行分组。这样，他们可以轻松筛选和报告与其目标相关的资源。例如，业务用户可以使用其所属客户的名称、所处的开发生命周期阶段或分配到的预算来标记资源。通过使用标签，业务用户可以更好地了解和控制其 Azure 资源，并优化支出。

管理员可以使用 Azure 标签对其 Azure 资源强制执行策略和治理。例如，管理员可以创建一项策略，要求所有资源都包含一个带有所有者姓名和联系信息的标签。这样，他们可以确保资源的问责制和合规性。管理员还可以使用标签根据特定条件自动执行任务，例如备份、恢复或删除资源。例如，管理员可以创建一个带有资源过期日期的标签，并使用它来触发一个工作流，当日期到达时删除该资源。

开发人员可以使用 Azure 标签来简化其开发和测试流程。例如，开发人员可以使用其正在运行的代码版本或正在处理的功能来标记资源。这样，他们可以轻松识别和隔离其任务所需的资源。开发人员还可以使用标签将其 Azure 资源与其他工具和服务（例如源代码管理、持续集成或监控）集成。

要添加、编辑或删除任何类型资源的标签，请转到“标签”部分；标签是一个键值对集合。图 2-30 显示了资源组的标签。它们易于管理。标签本身不会自动应用于其下的资源。要强制为其他资源创建标签，可以使用策略来实现。

![](img/616843_1_En_2_Fig30_HTML.jpg)

Azure Function 1 对话框的截图。它列出了标签下的选项，包括部门名称及其对应的“我的 IT 部门”值。

图 2-30

Azure Function 的标签

## 资源组 – 资源可视化工具

Azure 资源可视化工具是一个允许您查看 Azure 虚拟网络中的资源及其之间关系的工具。

要使用 Azure 资源可视化工具，您需要转到要可视化的资源组。然后，您可以单击“监控”部分下的“资源可视化工具”。您将看到一个图表，其中显示了同一资源组中的所有资源。您还可以将图表下载为`svg`格式的可编辑图像文件，或将其导出为`png`文件。该图表可能有助于您更好地了解您的云资源及其配置方式，例如 IP 地址、网络安全规则和路由表。图 2-31 显示了资源组下此类可视化工具的示例。

![](img/616843_1_En_2_Fig31_HTML.jpg)

Azure Function 1 对话框的截图。它列出了资源可视化工具下的选项，包括`sa2azurefunction2`存储帐户、`azurefunction2`应用服务和`test123123123321312`应用服务，以及其对应的应用服务计划。

图 2-31

资源可视化工具截图

## 托管计划层级

要在 Azure 上运行无服务器代码函数，需要为函数应用选择一个托管计划，该计划需满足解决方案的需求。所有托管计划都具有不同的功能和配置。Azure Functions 提供三种不同的托管计划：`消耗计划`、`高级计划`和`专用计划`。

`消耗计划`是 Azure Functions 的默认托管计划。当函数具有不可预测或偶发性的需求，并且希望优化成本时，`消耗计划`是理想选择。`消耗计划`存在一些限制，例如每次函数调用的最长执行时间为十分钟，并且不支持虚拟网络连接。

`高级计划`是`消耗计划`的增强版本，可提供更好的性能和更多功能。它允许您在预热的实例上运行函数，从而消除空闲期后的冷启动延迟。它还支持更大、性能更强的实例、更长的执行时间（保证时间长达 60 分钟，且不受限制）以及虚拟网络连接。`高级计划`适用于函数持续或频繁运行、需要更多 CPU 或内存选项，或需要`消耗计划`中不可用的高级功能的场景。

`专用计划`类似于用于托管 Web 应用和其他`App Service`应用的`App Service 计划`。无论函数是否在运行，您都需要为分配给`App Service 计划`的计算资源付费。当函数具有无法使用`Durable Functions`实现的长时间运行或复杂工作流，或者需要完全控制函数应用的缩放和配置时，建议使用`专用计划`。

无论选择哪种计划层级，始终可以在单个`App Service`订阅上托管多个 Azure Functions。如果微服务有许多 Azure Functions，并且它们应连接到虚拟网络，那么将它们放在一个服务计划中是一个很好的做法。

## 总结

在本章中，您学习了什么是 Azure Function；如何编程简单的触发器，包括`HTTP`和计时器；如何从客户端`POST`和响应中读取属性；以及什么是自动缩放以及如何使用它来防止可用性丢失。出于各种原因（例如额外的身份验证），创建中间件也很重要。我们提到了身份验证主题、`Durable Functions`和模式以及如何使用它们。本章还展示了 Azure 中每个资源的一些功能，例如标签，或者对它们进行了简要描述（未提供示例）。在下一章中，我将介绍 `Application Insights` 以及如何使用它们来记录或搜索问题。