# 3. Application Insights

用于 Azure Functions 的 Application Insights 是一项功能，可为云中 Azure Function 的性能和错误提供监控功能。Application Insights 从函数收集所有数据，例如日志、指标、跟踪和事件。
该服务提供了分析和诊断与应用程序性能、可靠性和质量相关的问题所需的工具。例如，如果最终用户提交了与应用程序性能下降或用户体验不佳相关的工单，技术团队将能够使用 Application Insights 跟踪端到端事务日志、了解用户流程，并轻松进行故障排除和确定根本原因。Application Insights 具有许多功能，可以显示应用程序地图、实时指标、事务搜索、警报、日志、工作簿、用户流程、会话等。

## 部署 Application Insights

在继续将 Application Insights 与应用程序集成之前，我们必须将资源部署到 Azure。为此，我们可以使用清单 3-1 中的 Bicep 脚本。
```
param appName string = 'azure-function-2'
param location string = resourceGroup().location
var functionAppName = appName
var hostingPlanName = appName
resource hostingPlan 'Microsoft.Web/serverfarms@2022-09-01' = {
name: hostingPlanName
location: location
sku: {
name: 'Y1'
tier: 'Dynamic'
}
properties: {}
}
resource workspace 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
location: location
name: 'workspace-${appName}'
}
resource applicationInsights 'Microsoft.Insights/components@2020-02-02' = {
name: 'application-insights-${appName}'
location: location
kind: 'web'
properties: {
WorkspaceResourceId: workspace.id
Application_Type: 'web'
}
}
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
appSettings: [
{
name: 'APPINSIGHTS_INSTRUMENTATIONKEY'
value: applicationInsights.properties.InstrumentationKey
}
{
name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
value: 'InstrumentationKey=${applicationInsightsInstrumentationKey}'
{
name: 'ApplicationInsightsAgent_EXTENSION_VERSION'
value: '~2'
}
{
name: 'FUNCTIONS_EXTENSION_VERSION'
value: '~4'
}
{
name: 'FUNCTIONS_WORKER_RUNTIME'
value: 'dotnet-isolated'
}
]
ftpsState: 'FtpsOnly'
minTlsVersion: '1.2'
}
httpsOnly: true
}
}
```
清单 3-1
包含 Azure Function 和 Application Insights 的 Bicep 脚本
您可以将`appName`变量更改为您选择的名称，保存它，然后使用相同的命令进行部署。执行命令后，资源组中将提供以下资源：
*   Application Insights
*   工作区
变量`workspace`定义了一个新的工作区资源类型。它是一个容器，用于存储由不同 Application Insights 实例收集的数据。借助此解决方案，即使有多个 Application Insights，也可以在一个单一工作区中查看来自不同应用程序的所有数据。
下一步是创建 Application Insights 并将其分配给变量`applicationInsight`。在属性中，我们提供所需的参数，例如名称和位置。我们还提供了一个工作区标识符，所有应用程序日志最终将发送到该工作区。然后，您可以使用 Application Insights 标识符来识别来自特定应用程序的日志。

## Application Insights 概述

部署 Application Insights 后，请前往你的资源组。你应该会看到一个名称与 bicep 文件中输入的名称一致的新资源。屏幕左侧有许多部分。我们将介绍以下部分：
*   **日志** – 此部分可帮助你使用 Kusto 查询语言 (KQL) 查询和分析来自应用程序的遥测数据。
*   **事务** – 此部分显示应用程序流的端到端视图，包括调用新函数、跟踪、异常或依赖项。
*   **失败** – 此部分显示所有失败的请求及其详细信息。
*   **指标** – 在此部分中，你可以找到现成的、可直接使用的指标，用于指示函数性能。你也可以为特定的、重要的代码逻辑创建新的自定义指标进行衡量。
*   **警报** – 在此部分中，你可以针对异常或其他奇怪的应用程序行为创建警报。可以通过电子邮件、短信或 Teams 频道消息接收警报。
图 3-1 是 Azure 门户上一个 Application Insights 实例的示例截图。默认情况下，你会看到一个关于失败请求、平均响应时间、服务器请求计数和应用程序可用性的图表。你可以随时编辑此页面并根据你的需求和业务要求进行自定义。
![](img/616843_1_En_3_Fig1_HTML.jpg)
一张截图。它包含了资源组、位置、检测密钥、连接字符串和其他详细信息。它以图形方式展示了失败请求、服务器响应时间、服务器请求和可用性。
图 3-1
Application Insights 资源截图

## 与现有项目集成

如果你想继续之前的项目，可以安装 NuGet 包，对 Program 类进行修改，并添加配置变量。要将日志从 Azure 函数插入到新资源中，需要对其进行配置并与检测密钥连接。第一步是使用密钥配置变量：
*   登录 Azure 门户并搜索你的 Application Insights。
*   检测密钥应位于主视图（概述部分）上。
*   将其复制到配置变量中：
`APPINSIGHTS_INSTRUMENTATIONKEY` – 仅插入密钥
`APPLICATIONINSIGHTS_CONNECTION_STRING` – 以`InstrumentationKey={key}`格式复制检测密钥连接字符串
*   下一步是在项目中安装以下 NuGet 包：`Microsoft.ApplicationInsights.WorkerService`和`Microsoft.Azure.Functions.Worker.ApplicationInsights`。
*   修改 Program.cs 并添加用于 Application Insights 配置的方法，如清单 3-2 所示。
```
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
清单 3-2
包含 Application Insights 配置的 Program 类
现在，可以注入`ILogger`接口服务，并将其用作记录器，将信息输出到 Application Insights。例如，创建一个类和一个接口。

# 清单 3-3
包含日志记录的服务

```csharp
using Microsoft.Extensions.Logging;
namespace AzureAdventure.FirstFunction
{
    public class ResponseService : IResponseService
    {
        private readonly ILogger _logger;
        public string GetValue()
        {
            _logger.LogTrace("Trace");
            _logger.LogDebug("Debug");
            _logger.LogInformation("Information");
            _logger.LogWarning("Warning");
            _logger.LogError("Error");
            _logger.LogCritical("Critical");
            _logger.LogMetric("Custom Metric", 2.0);
            _logger.LogMetric("Custom Metric", 1.0, new Dictionary<string, object>()
            {
                {
                    "CustomProperty", "CustomValue"
                }
            });
            using (_logger.BeginScope("Scope"))
            {
                _logger.LogInformation("Information in scope");
                _logger.LogInformation("Second information in scope");
            }
            return "Hi!";
        }
    }
    public interface IResponseService
    {
        string GetValue();
    }
}
```

清单 3-3 中的类定义了一个接口 `IResponseService`，该接口只有一个公共方法 `GetValue`，返回一个字符串值。`ResponseService` 类实现了该接口。在构造函数中，我们注入了 `ILogger` 接口类型并将其赋值给一个私有变量。该记录器接口来自 `Microsoft.Extensions.Logging` 命名空间。`GetValue` 方法返回一个 "Hi!" 字符串值，并且还调用了几个日志记录方法，其结果应在 Application Insights 日志中可见。

记录器对象使用了几个方法，这些方法可用于向日志写入具有不同严重级别的消息。此代码中使用的方法如下：

*   `LogTrace` 和 `LogDebug` – 这些方法发送的消息在调试和测试时非常有用。它们有助于故障排除和跟踪应用程序流程。

*   `LogInformation` – 此方法应包含有关程序执行的消息，例如操作的开始或结束。它们可以在生产环境中用于监控程序的运行状况及其性能。

*   `LogWarning` – 此方法可用于指示程序执行期间发生了某些异常情况，但不会影响应用程序的流程。它可能需要在将来采取行动，并由软件工程师或管理员进行调查，并在可能的情况下提供修复方案。

*   `LogError` 和 `LogCritical` – 这些方法可用于指示应用程序的故障、异常或其他意外行为，并且应尽快进行调查。它们应由管理员监控，或者在出现时发送自动警报。

*   `LogMetric` – 此方法可用于监控应用程序的一些自定义指标，例如响应时间、内存使用情况或方法运行情况。在此代码示例中，我们使用了两种不同的执行方式。在第一次调用中，我们仅提供自定义指标的名称及其值；它可以是一个浮点变量。第二次调用还提供了第三个参数，即一个字典，我们可以在其中放入有关该指标的附加信息。然后，这些值可用于监控并创建显示变化趋势的图表。

日志记录器对象还使用 `BeginScope` 方法来为跟随该作用域的相关消息创建一个逻辑作用域，直到该作用域被释放。这样，我们可以将日志与应用程序中的特定上下文或逻辑关联起来。此方法接受一个参数；它可以是一个表示作用域的字符串。它将返回一个 `IDisposable` 对象，该对象在不再需要时需要被释放。此对象可以与 `using` 语句一起使用。所有消息都应与此作用域关联，并且以后在需要调查时应更容易过滤出来。

要注入此服务，请将以下内容添加到 `Program.cs` 文件的服务构建器方法中，如清单 3-4 所示。

```csharp
services.AddScoped<IResponseService, ResponseService>();
```

# 清单 3-4
添加 `ResponseService`

# 清单 3-5
将服务注入 Azure 函数类

```csharp
using System.Net;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;
namespace AzureAdventure.FirstFunction
{
    public class Function1
    {
        private readonly ILogger _logger;
        private readonly IResponseService _responseService;
        public Function1(ILoggerFactory loggerFactory, IResponseService responseService)
        {
            _logger = loggerFactory.CreateLogger<Function1>();
            _responseService = responseService;
        }
        [Function("Function1")]
        public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post", Route = "helloworld")] HttpRequestData req)
        {
            _logger.LogInformation("C# HTTP trigger function processed a request.");
            var response = req.CreateResponse(HttpStatusCode.OK);
            response.Headers.Add("Content-Type", "text/plain; charset=utf-8");
            response.WriteString(_responseService.GetValue());
            return response;
        }
    }
}
```

清单 3-5 在构造函数中注入了 `ResponseService` 类，并将其分配给名为 `_responseService` 的私有变量。然后执行 `GetValue` 方法以获取响应对象的值。最后，将响应对象返回给请求者。

## 从函数读取日志

在 Azure 门户中有几种方法可以读取应用程序日志。要在函数执行期间检查实时日志，请转到你的 Azure 函数资源。找到并单击你的函数名称。然后转到“监视”部分（如图 3-2 所示）。你将在“调用”选项卡中看到函数执行历史记录列表，并在“日志”选项卡中看到实时流。

![](img/616843_1_En_3_Fig2_HTML.jpg)
图 3-2
函数的监视部分

“日志”部分显示带有时间和严重性等附加数据的日志。示例消息如图 3-3 所示。在命令栏中，有一些有用的命令。例如日志源，默认设置为“应用程序见解日志”；你可以将其更改为“文件系统日志”。除了 Application Insights 之外，你将收到更多日志。然后，你可以使用“日志级别”过滤器来选择你想要查看的严重性日志，无论你是需要它们进行调试（可以选择信息严重性），还是查找异常（可以选择错误级别）。

![](img/616843_1_En_3_Fig3_HTML.jpg)
图 3-3
正在运行的函数的日志

当你从图 3-3 的截图中选择任何历史运行记录时，你将看到类似于图 3-4 的日志。这些日志将包含日期和消息。你可以使用顶部的链接查看日志详细信息。

![](img/616843_1_En_3_Fig4_HTML.jpg)
图 3-4
正在运行的函数的历史记录

## 在日志中搜索

在某些情况下，您需要搜索日志，无论这些日志是由多次执行中的一个或多个函数发送的。您可以使用 KQL 语言来筛选结果、投影结果或设置时间范围。

要使用它，请遵循以下步骤：

1.  转到资源组上的 Application Insights 资源。

2.  然后选择“日志”部分。

3.  您将看到一个包含一些示例查询的模态窗口。

4.  点击右上角的 X 按钮关闭它。

5.  在顶部，您应该看到一个文本字段，您可以在其中输入查询。

所有结果将显示在查询下方。

KQL 是 Kusto 查询语言的缩写。它是一种强大的查询语言，可以帮助您筛选、聚合或排序日志。将“traces”关键字输入文本字段，然后从命令栏中选择“运行”按钮。您应该会从 Application Insights 中获取所有跟踪信息。此操作的结果如图 3-5 所示。

![图 3-5：在日志部分中搜索](img/616843_1_En_3_Fig5_HTML.jpg)
*一张屏幕截图，显示了运行、保存、共享和添加新警报规则的选项。下方。表格有 3 列，标题分别为时间戳、消息和服务器。*

要筛选结果，我们可以使用“where”函数，然后提供逻辑语法。例如，我们可以使用图 3-6 中的查询来获取所有错误严重级别的日志。您还可以使用另外两个运算符：

![图 3-6：App Insights 中的 Where 查询](img/616843_1_En_3_Fig6_HTML.jpg)
*一张屏幕截图。它包括运行、保存和共享选项，以及查询。下方。结果表格有 3 列，标题分别为时间戳、消息和服务器。*

*   `Contains` – 示例语法：`traces | where message contains “not delivered”`。此运算符将搜索与后续字符串匹配的任何子字符串。
*   `Has` – 示例语法：`traces | where message has “not delivered”`。此运算符将搜索完全相同的字符串。

其他值得一提的运算符如下：
*   `Take` – 语法：`traces | take 10`。用于限制检索到的日志数量。
*   `Distinct` – 语法：`traces | distinct columnName`。此运算符将根据指定的列创建去重后的日志。

清单 3-6 中的查询展示了如何获取过去 48 小时内的所有跟踪信息。

```
traces
| where timestamp > ago(48hr)
| order by timestamp desc
```
*清单 3-6：查询过去 48 小时的跟踪信息*

清单 3-7 中的查询汇总了过去 48 小时内所有请求的平均时间。

```
requests
| where timestamp > ago(48hr)
| order by timestamp desc
| summarize avg(duration)
```
*清单 3-7：查询过去 48 小时请求的平均时间*

清单 3-8 中的查询显示了所有请求的平均响应时间，但它们是按用户分组的。

```
requests
| summarize avgDuration = sum(duration) / count() by user_AccountId
```
*清单 3-8：查询以汇总按用户分组的所有请求的平均响应时间*

## 在事务部分中搜索

Azure Application Insights 中的事务搜索是一项功能，允许您查找和探索应用程序中的所有跟踪信息、异常或其他日志。事务搜索帮助您跟踪和诊断事务，以识别问题并优化性能。

要使用事务搜索，您需要在 Azure 门户中打开 Web 应用程序的 `Application Insights` 资源。您可以选择要查看的事件类型，例如请求、依赖项、异常或自定义事件。您还可以按时间范围、操作名称或其他属性筛选结果。当您选择特定的遥测项时，您将被转发到一个页面，其中包含此项的详细信息以及与之相关的其他日志。

事务搜索对于调试和排查 Web 应用程序问题非常有用。您可以查看请求或页面视图的端到端事务详细信息，包括属于同一操作的依赖项调用、异常、跟踪日志和自定义事件。

图 3-7 中的屏幕截图显示了事务的外观。您可以在文本字段中输入任何字符串，所有项目将按这些字符串在所有列中进行筛选，然后显示出来。图 3-8 中的屏幕截图显示了当您输入一个特定事务时，该事务的所有日志及其详细信息。所有跟踪信息、异常、日志等都将在此处可见，以便轻松跟踪请求的流程。

![图 3-8：特定项目的详细信息截图](img/616843_1_En_3_Fig8_HTML.jpg)
*一张屏幕截图，显示了端到端事务 ID，以及跟踪信息和事件。有一个搜索栏用于筛选特定组件和调用。下方，一个表格有 3 列，标题分别为本地时间、类型和详细信息。*

![图 3-7：事务搜索](img/616843_1_En_3_Fig7_HTML.jpg)
*一张屏幕截图。顶部有刷新、重置、在日志中查看、复制链接、反馈和帮助这 6 个选项。下方，有一个搜索栏用于搜索项目。底部，是 2023 年 12 月 27 日至 2023 年 12 月 28 日期间结果的图形化表示。*

## 指标

指标是可测量的数据，用于指示应用程序的性能或使用情况。Azure `Application Insights` 从您的应用程序及其依赖的资源（例如 Azure 服务、Web 服务器、数据库等）收集不同类型的指标。指标可用于跟踪应用程序、其组件或特定代码逻辑（通过自定义指标）的功能、可用性和整体运行状况。

图 3-9 中的屏幕截图显示了用于 `ResponseService` 类的自定义指标的简单折线图。您可以更改图表以显示所提供指标的平均值、总和或计数。

![图 3-9：自定义指标的截图](img/616843_1_En_3_Fig9_HTML.jpg)
*一张屏幕截图。有新建图表、刷新、诊断、共享和反馈等选项，以及其他选项。下方，一个图形化表示描绘了一条大约在 1.50 处的水平虚线。*

以下是一些指标示例：
*   **可用性** – 这是成功的 Web 运行状况检查的百分比，显示您的应用程序从不同位置的可访问性。
*   **浏览器页面加载时间** – 这是用户浏览器加载网页所需的时间量。
*   **服务器响应时间** – 这是您的应用程序在处理请求后发送响应所用的时间。
*   **依赖项持续时间** – 这是您的应用程序调用外部服务或资源（例如数据库或 API）所花费的时间。
*   **性能计数器** – 系统级指标，显示您的应用程序的资源消耗，例如磁盘 I/O、内存使用率和 CPU 使用率。

## 失败请求

要搜索对 API 函数的失败请求，您可以进入“失败请求”部分。图 3-10 中的截图展示了一个名为 `Function1` 的 Azure 函数的失败示例。这里将显示所有失败函数及其失败次数。在图 3-11 的截图中，您将看到点击失败函数时，详细信息是如何显示的。

![图 3-11：失败函数详情截图](img/616843_1_En_3_Fig11_HTML.jpg)
*一张快照。左侧展示了前 3 个响应代码及其计数，以及前 3 个异常类型及其对应计数的数据。右侧提供了选择示例异常的选项，并附有建议和其他信息。*

![图 3-10：失败函数截图](img/616843_1_En_3_Fig10_HTML.jpg)
*一张截图。左侧展示了“调查”和“监控”选项卡及其对应的功能。右侧的“操作”选项卡包含失败请求计数、请求计数、选择操作和操作名称的输入部分。*

您可以滚动浏览失败函数或搜索它们。当您在窗格中选择一个示例异常时，您将被重定向到一个新站点，其外观类似于图 3-7。

## 工作簿

Azure 工作簿有助于在集中位置可视化和分析数据，从而更容易获得见解并做出明智的决策。您可以使用来自各种来源的输入数据，并创建自定义可视化以满足您的特定需求。您可以将以下内容作为数据源：请求、跟踪、失败请求等。您可以使用内置的工作簿模板，也可以从头开始创建自己的模板。在图 3-12 中，您可以看到一个使用跟踪数据创建的自定义可视化示例，该示例显示了其中有多少是信息性的或关键性的。

![图 3-12：编辑工作簿的查询](img/616843_1_En_3_Fig12_HTML.jpg)
*查询 2 的编辑项截图。“设置”选项卡突出了“运行查询”选项。它包括关于资源、时间范围、可视化、大小、数据源、样本和资源类型的数据。下方展示了应用程序见解日志查询和一个环形图。*

## 应用程序地图

您可以借助应用程序地图查看函数应用与其他服务或组件之间存在的依赖关系和关联。这些服务或组件可能包括存储帐户、数据库、其他应用程序编程接口 (API) 或密钥保管库。此外，您还可以查看每个依赖项的失败次数、请求时间和性能。

图 3-13 中的截图显示了一个示例 Azure 函数的依赖项，该函数正在调用存储帐户以获取 Blob 文件。您可以在箭头上看到调用次数和平均请求时间。

![图 3-13：Azure 函数的应用程序地图](img/616843_1_En_3_Fig13_HTML.jpg)
*一个流程图。具有 1 个实例、1.7 秒和 71 次调用的 azure-function-1 指向 Azure Blob 的存储帐户和 Azure 存储的 blob base C 下载，并附有相应的平均请求时间和调用次数。*

## 警报

规则和操作组是与 `Application Insights` 相关的两个概念，`Application Insights` 是一项监控应用程序可用性和性能的服务。规则是当应用程序出现问题时（例如失败、异常或请求缓慢）触发警报的条件。操作组是在触发警报时执行的一组相关操作，例如发送通知、调用 Webhook 或执行 Azure 函数。

# Azure Application Insights 警报与操作组管理

规则和操作组在 Azure Application Insights 中创建和管理。您可以为不同类型的智能检测模块创建规则，这些模块是自动检测应用程序中异常和问题的功能。您还可以为这些规则创建操作组，以便在检测到新问题时启用多种执行操作或触发通知的方法。

## 操作组与警报规则

您可以向一个警报规则添加多个操作组，并且多个警报规则可以使用同一个操作组。操作组是并发执行的，没有特定的顺序。您可以为操作组分配不同类型的操作，例如电子邮件、短信、语音呼叫、Webhook、Azure 函数、逻辑应用或自动化 Runbook。

## 创建操作组

以下说明将帮助您在程序执行期间发生异常时创建示例警报和通知：
- 转到 `Application Insights`。
- 转到“警报”部分。
- 单击命令栏中的“创建”按钮，然后选择“创建操作组”按钮。
- 填写所有必填字段、操作组显示名称和唯一名称，然后选择您的资源组、创建它们的订阅以及区域，如图 3-14 所示。

![](img/616843_1_En_3_Fig14_HTML.jpg)

图 3-14：`创建操作组`步骤的`基本信息`选项卡

- 转到“通知”选项卡；如果您选择“电子邮件/短信/推送/语音”选项（如图 3-15 所示），您可以在新窗格中勾选并填写所需的文本字段（如图 3-16 所示）。

![](img/616843_1_En_3_Fig16_HTML.jpg)

图 3-16：`创建操作组`的窗格通知设置

![](img/616843_1_En_3_Fig15_HTML.jpg)

图 3-15：`创建操作组`的`通知`选项卡

- 在“操作”选项卡中，您可以选择不同的操作；当前可用的选项有：`Azure` 函数、自动化 `Runbook`、事件中心、`ITSM`、逻辑应用、安全 `Webhook` 和 `Webhook`。

## 创建警报规则

然后，我们将创建一个规则来触发已创建的操作组：
- 返回“警报”部分。
- 单击命令栏中的“创建”按钮，然后选择“创建警报”按钮。
- 在“范围”选项卡中，为您的 `Azure` 函数选择 `Application Insights`。
- 在“条件”中，您可以选择各种不同的条件；所有列表如图 3-17 所示。我们选择“自定义日志搜索”；在文本字段中，输入此查询：`traces where severity >= 3`。当发生错误或更高级别的严重性时，它将触发警报。

![](img/616843_1_En_3_Fig17_HTML.jpg)

图 3-17：为警报选择条件

- 在“操作”部分，选择之前创建的操作组。
- 在“警报逻辑”部分，将阈值设置为 `1`，其余选项保持如图 3-18 所示。

![](img/616843_1_En_3_Fig18_HTML.jpg)

图 3-18：设置警报逻辑

- 进入下一个“详细信息”选项卡，设置警报的严重级别，并输入警报名称和简短描述。
- 最后，进入“查看 + 创建”选项卡。您将看到此警报的价格；在此示例中，仅为 0.10 美元/月，如图 3-19 所示。单击“创建”按钮完成操作。

![](img/616843_1_En_3_Fig19_HTML.jpg)

图 3-19：警报定价

## 总结

在本章中，我们了解了 `Application Insights` 服务。这是一项为 `Azure` 云中的性能和错误提供监控功能的服务。它收集指标、跟踪和事件等数据，使用户能够快速分析和诊断错误。`App Insights` 资源包括日志、事务、故障、指标和警报等部分。

对于 `C#` 项目，使用了 `ILogger` 接口。这是一个可用于将信息输出到 `Application Insights` 的服务。`logger` 对象可以使用 `LogTrace`、`LogDebug`、`LogInformation`、`LogWarning`、`LogError`、`LogCritical` 和 `LogMetric` 等方法，以不同的严重级别将消息写入日志。

`Azure Application Insights` 提供了多种读取应用程序日志的方法，包括在函数执行期间检查实时日志、搜索日志以及使用 `Kusto` 查询语言 (`KQL`) 来筛选、聚合或排序日志。“日志”部分显示运行函数的历史记录，包含日期和消息。`KQL` 可用于筛选、聚合或排序日志，例如 `traces`、`where`、`requests` 和 `exceptions`。事务搜索允许用户查找和探索应用程序中的所有跟踪、异常或其他日志，有助于跟踪和诊断事务。事务搜索对于调试和排查 `Web` 应用程序问题非常有用，可提供请求或页面视图的端到端事务详细信息。自定义指标可用于衡量应用程序的运行状况、可用性和性能。

可以在 `Azure Application Insights` 中创建和管理规则与操作组，使用户能够为智能检测模块创建规则，并为多种采取操作或触发通知的方法创建操作组。