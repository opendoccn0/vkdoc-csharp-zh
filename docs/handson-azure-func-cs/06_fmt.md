# 六、带有 HTTP 触发器和表存储绑定的待办 API

在某些时候，您可能需要使用 HTTP 调用来调用 Azure 函数。当您从应用代码中调用 Azure 函数并将数据传递给该函数进行处理时，这将非常方便。应用代码可以使用 HTTP 触发器来调用 Azure 函数，并将数据作为触发器负载传递给函数。您可能还会遇到这样的场景，该函数将处理业务逻辑并将处理后的数据保存在表存储中。您可以使用表存储绑定来实现这一功能。

在前一章中，您已经了解了定时器触发器和 Blob 存储绑定的所有基本概念。您使用计时器触发器和 Blob 存储绑定构建了一个报告生成器应用。在这一章中，你将探索如何为 Azure Functions 服务实现 HTTP 触发器和表存储绑定，并构建一个待办事项 API 来填充你当天的待办事项列表。

## 本章的结构

在本章中，您将探索 HTTP 触发器和表存储绑定的以下方面:

*   HTTP 触发器和用例入门
*   使用 HTTP 触发器构建示例应用
*   路由 HTTP 触发的 Azure 函数
*   表存储绑定和用例入门
*   使用表存储绑定构建示例应用
*   使用 HTTP 触发器和表存储绑定创建待办 API

## 目标

学习完本章后，您将能够做到以下几点:

*   为 Azure 函数实现 HTTP 触发器
*   为 Azure 函数实现表存储绑定

## HTTP 触发器和用例入门

HTTP 触发器帮助您使用 HTTP 动词或方法执行 Azure 函数。您可以将您的业务逻辑或数据访问逻辑添加到 Azure 函数中，并为 Azure 函数启用 HTTP 触发器。然后从您的应用代码或用户界面，您可以使用 HTTP 触发器调用 Azure 函数。作为最佳实践，您需要将业务逻辑或数据访问逻辑分解成短期运行的代码片段，以便您的 Azure 函数不会超时，并且您遵守无服务器原则。HTTP 触发器帮助您构建无服务器 API，并让您将 Azure 函数作为 web 挂钩公开。您可以使用查询字符串或 POST 参数值将数据作为触发器负载传递给 Azure 函数。

以下是一些可以使用 HTTP 触发器的示例场景:

*   您可以在 Azure 函数中托管通用的实用程序逻辑，该函数可以跨所有应用模块使用。Azure 函数可以启用 HTTP 触发器，并且可以使用 HTTP GET 或 POST 方法调用。
*   您可以在 Azure function 上托管执行业务功能的代码，如报告生成或数据更新或任何其他按需活动。您可以在任何需要的时候使用 HTTP 触发器调用 Azure 函数。
*   您可以构建一个数据访问层，从底层数据库获取数据并提供给您。您的应用可以使用 HTTP 调用来调用 Azure 函数，以在数据库上执行 CRUD 操作。

## 使用 HTTP 触发器构建一个示例应用

现在让我们使用 Visual Studio 构建一个 Azure 函数，并为 Azure 函数启用一个 HTTP 触发器。打开 Visual Studio 并单击“创建新项目”见图 [6-1](#Fig1) 。

![img/510166_1_En_6_Fig1_HTML.jpg](img/510166_1_En_6_Fig1_HTML.jpg)

图 6-1 创建新项目

选择 Azure Functions 模板。单击下一步。见图 [6-2](#Fig2) 。

![img/510166_1_En_6_Fig2_HTML.jpg](img/510166_1_En_6_Fig2_HTML.jpg)

图 6-2 选择 Azure 函数模板

为项目提供一个名称，然后单击创建。见图 [6-3](#Fig3) 。

![img/510166_1_En_6_Fig3_HTML.jpg](img/510166_1_En_6_Fig3_HTML.jpg)

图 6-3 提供项目详情

选择“Http 触发器”模板，并将认证方法设置为匿名。此操作将帮助您在不使用任何访问键的情况下调用该函数。但是，您应该只在开发和测试场景中选择匿名认证类型。在其他环境中，如登台和生产，您应该使用功能作为访问级别。见图 [6-4](#Fig4) 。

![img/510166_1_En_6_Fig4_HTML.jpg](img/510166_1_En_6_Fig4_HTML.jpg)

图 6-4 选择 HTTP 触发器模板

带有 HTTP 触发的 Azure 函数的 Visual Studio 解决方案被创建。清单 [6-1](#PC1) 显示了`Function1.cs`的代码。代码获取在 HTTP 请求查询字符串或正文中传递的`name`参数值，将其附加到 Hello 消息中，并将消息返回给调用者。

```cs
using System;
using System.IO;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace HTTPTriggeredFunction
{
    public static class Function1
    {
        [FunctionName("Function1")]
        public static async Task<IActionResult> Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post", Route =
            null)] HttpRequest req,
            ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a
            request.");

            string name = req.Query["name"];

            string requestBody = await new
            StreamReader(req.Body).ReadToEndAsync();
            dynamic data = JsonConvert.DeserializeObject(requestBody);
            name = name ?? data?.name;

            string responseMessage = string.IsNullOrEmpty(name)
                ? "This HTTP triggered function executed successfully. Pass a
 name in the query string or in the request body for a personalized
 response."
                : $"Hello, {name}. This HTTP triggered function executed
                successfully.";

            return new OkObjectResult(responseMessage);
        }
    }
}
```

现在运行解决方案。等到控制台在执行控制台中显示函数 URL。见图 [6-5](#Fig5) 。

![img/510166_1_En_6_Fig5_HTML.jpg](img/510166_1_En_6_Fig5_HTML.jpg)

图 6-5 功能执行

从控制台窗口复制 URL。将查询字符串`?name=Abhishek`附加到 URL，然后浏览到该 URL。见图 [6-6](#Fig6) 。

![img/510166_1_En_6_Fig6_HTML.jpg](img/510166_1_En_6_Fig6_HTML.jpg)

图 6-6 浏览到函数 URL 以及查询字符串

## HTTP 触发的 Azure 函数中的路由

您可以轻松地为 Azure 函数定义一个路由。默认情况下，无论何时创建 Azure 函数，都会为 Azure 函数创建以下路由，您可以使用该路由导航到该函数:

```
http://{FunctionAppName}.azurewebsites.net/api/{FunctionName>}
```

这里，`{FunctionAppName}`是 Azure Functions app 服务的名称，`{FunctionName}`是函数的名称。

但是，在某些情况下，您可能需要自定义默认路由。您可能需要用更有意义的值替换函数路径中的`api`和`{FunctionName}`。例如，您可能需要根据路由进行的业务处理来定义路由，如下所示：

```cs
http://<FunctionAppName>.azurewebsites.net/Maths/Add/{param1}/{param2}
http://<FunctionAppName>.azurewebsites.net/Maths/Subtract/{param1}/{param2}
http://<FunctionAppName>.azurewebsites.net/StringOps/Concat/{param1}/{param2}
http://<FunctionAppName>.azurewebsites.net/StringOps/Replace/{param1}/{param2}
```

这里，`{param1}`和`{param2}`是 Azure 函数的输入参数。

让我们修改您之前开发的 Azure function 解决方案，以启用自定义路由。打开之前使用 Visual Studio 构建的 Azure function 解决方案。我们先修改 URL 中的`api`值。打开`host.json`文件。添加`extensions`部分，并提供`routePrefix`参数的值为`Maths`，如清单 [6-2](#PC4) 所示。

```cs
{
  "version": "2.0",
  "logging": {
    "applicationInsights": {
      "samplingExcludedTypes": "Request",
      "samplingSettings": {
        "isEnabled": true
      }
    }
  },
  "extensions": {
    "http": {
      "routePrefix": "Maths"
    }
  }
}
```

**Listing 6-2** `host.json` with a Custom Route Prefix

现在让我们修改`Function1.cs`代码，为 Azure 函数添加一个自定义路由(参见清单 [6-3](#PC5) )。在`HttpTrigger`属性的`Route`参数中添加路径值为`Maths/{param1}/{param2}`，并添加两个输入参数`param1`和`param2`，匹配定义的路径参数。

```cs
using System;
using System.IO;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace HTTPTriggeredFunction
{
    public static class Function1
    {
        [FunctionName("Function1")]
        public static async Task<IActionResult> Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post",
            Route = "Add/{param1}/{param2}")] HttpRequest req,
            int param1, int param2,
            ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a
            request.");

            string responseMessage = "The computed addtition value is"+(param1  + param2).ToString();
            return new OkObjectResult(responseMessage);
        }
    }
}
```

**Listing 6-3** `Function1.cs` with a Custom Route

现在让我们在 Visual Studio 中执行 Azure 函数。可以看到 Azure 函数带有自定义路由。见图 [6-7](#Fig7) 。

![img/510166_1_En_6_Fig7_HTML.jpg](img/510166_1_En_6_Fig7_HTML.jpg)

**图 6-7** 功能执行

现在让我们使用以下 URL 浏览 Azure 函数(参见图 [6-8](#Fig8) ):

![img/510166_1_En_6_Fig8_HTML.jpg](img/510166_1_En_6_Fig8_HTML.jpg)

**图 6-8** 浏览至函数 URL

```cs
http://localhost:7071/Maths/Add/22/23
```

## 表存储绑定和用例入门

有时，Azure 函数会处理业务逻辑，并将输出数据保存在 Azure 表存储中。您也可能有这样的场景，Azure 函数将从表存储中读取数据并对其进行处理。您可以使用表存储输入绑定或表存储输出绑定，轻松实现这一功能。您需要添加一个声明性的配置来将表存储绑定添加到 Azure 函数，并且您可以使用几行代码与 Azure 表存储数据进行交互。

以下是您可以使用 Azure 表存储绑定的几个用例:

*   对于在 Azure 表存储中存储数据的应用，您可以使用 Azure 函数编写 CRUD 操作，并使用表存储输入或输出绑定来访问数据。
*   您可以构建一个待办事项列表应用来使用 Azure 函数将您的日常任务列表存储在 Azure 表存储中。您需要为 Azure 函数启用 Azure 表存储绑定。
*   您可以选择将应用日志或审计数据保存在表存储中。您可以使用 Azure 函数在 Azure 表存储中存储错误、异常、日志和审计细节。您需要为 Azure 函数启用 Azure 表存储绑定。

## 使用表存储绑定构建一个示例应用

现在让我们使用表存储绑定构建一个示例应用。作为先决条件，我们先创建一个存储帐户，然后在存储帐户中创建一个存储表。

转到 Azure 门户，点击“创建资源”参见图 [6-9](#Fig9) 。

![img/510166_1_En_6_Fig9_HTML.jpg](img/510166_1_En_6_Fig9_HTML.jpg)

**图 6-9** 创建资源

搜索*存储帐户*，点击搜索结果“存储帐户”见图 [6-10](#Fig10) 。

![img/510166_1_En_6_Fig10_HTML.jpg](img/510166_1_En_6_Fig10_HTML.jpg)

**图 6-10** 选择“存储帐户”

单击创建。见图 [6-11](#Fig11) 。

![img/510166_1_En_6_Fig11_HTML.jpg](img/510166_1_En_6_Fig11_HTML.jpg)

**图 6-11** 单击创建

选择您的 Azure 订阅、您的资源组以及您需要创建存储帐户的位置。提供存储帐户的名称。点击“查看+创建”见图 [6-12](#Fig12) 。

![img/510166_1_En_6_Fig12_HTML.jpg](img/510166_1_En_6_Fig12_HTML.jpg)

**图 6-12** 点击“审核+创建”

单击创建。此操作将创建存储帐户。见图 [6-13](#Fig13)

![img/510166_1_En_6_Fig13_HTML.jpg](img/510166_1_En_6_Fig13_HTML.jpg)

**图 6-13** 单击创建

创建存储帐户后，复制存储帐户的连接字符串。转到“访问密钥”并单击“显示密钥”将显示连接字符串。见图 [6-14](#Fig14)

![img/510166_1_En_6_Fig14_HTML.jpg](img/510166_1_En_6_Fig14_HTML.jpg)

**图 6-14** 复制连接字符串

现在让我们回到你之前创建的 Azure function 解决方案，打开`local.settings.json`(见清单 [6-4](#PC7) )。为名为`ConnectToTable`的连接字符串添加一个键，并提供您之前从 Azure 门户复制的 Azure 存储帐户连接字符串。

```cs
{
    "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet",
    "ConnectToTable": "[Replace with connection string copied from Azure Portal]"
  }
}
```

**Listing 6-4** `local.settings.json`

现在让我们为项目添加 NuGet 包`Microsoft.Azure.WebJobs.Extensions.Storage`。此操作将帮助 Azure 函数与 Azure 存储进行交互。打开`Function1.cs`并用清单 [6-5](#PC8) 替换内容。`MathResult`类中的属性引用 Azure 表存储中的列。指定`return: Table`属性，并提供您在`local.settings.json`文件中指定的连接字符串的名称。`ResultTable`属性中提到的是将在 Azure 表存储中创建的表的名称。

```cs
using System;
using System.IO;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace HTTPTriggeredFunction
{
    public static class Function1
    {
        [FunctionName("Function1")]
        [return: Table("ResultTable", Connection = "ConnectToTable")]
        public static MathResult Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post",
            Route = "Add/{param1}/{param2}")] HttpRequest req,
            int param1, int param2,
            ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a
            request.");

            int result = param1 + param2;
            return new MathResult { PartitionKey = "Math",
                RowKey = Guid.NewGuid().ToString(),
                Operation="Add", Result = result };
        }
    }
    public class MathResult
    {

        public string PartitionKey { get; set; }
        public string RowKey { get; set; }
        public string Operation { get; set; }
        public int Result { get; set; }
    }
}
```

**Listing 6-5** `Function1.cs`

执行 Azure 函数并浏览到以下函数 URL:

```
http://localhost:7071/Maths/Add/2/3
```

转到 Azure 门户中存储帐户的存储资源管理器，您可以找到带有字段的表，如在`MathResult`类中。见图 [6-15](#Fig15) 。

![img/510166_1_En_6_Fig15_HTML.jpg](img/510166_1_En_6_Fig15_HTML.jpg)

**图 6-15** Azure 存储资源管理器中的结果表

## 创建一个带有 HTTP 触发器和表存储绑定的待办事项 API

现在让我们构建一个待办事项 API。修改`Function1.cs`文件，如清单 [6-6](#PC10) 所示。在函数的`Route`参数中，您将日期、时间和待办事项发送给 Azure 函数。`ToDo`类中的属性引用 Azure 表存储中的列。指定`return: Table`属性，并提供您在`local.settings.json`文件中指定的连接字符串的名称。属性中提到的是将在 Azure 表存储中创建的表的名称。

```cs
using System;
using System.IO;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace HTTPTriggeredFunction
{
    public static class Function1
    {
        [FunctionName("Function1")]
        [return: Table("ToDoList", Connection = "ConnectToTable")]
        public static ToDo Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post",
            Route = "ToDo/{date}/{time}/{activity}")] HttpRequest req,
            string date, string time, string activity,
            ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a
            request.");

            return new ToDo { PartitionKey = date,
                RowKey = Guid.NewGuid().ToString(),
                Time=time,
                Activity=activity };
        }
    }
    public class ToDo
    {
        public string PartitionKey { get; set; }
        public string RowKey { get; set; }
        public string Time { get; set; }
        public string Activity { get; set; }
    }
}
```

**Listing 6-6** `Function1.cs`

执行 Azure 函数并浏览到以下函数 URL:

```
http://localhost:7071/Maths/ToDo/10-Feb-2021/4 20PM/Get vegetables from market
```

转到 Azure 门户中存储帐户的存储资源管理器，您可以找到表`ToDoList`，其中的字段与`ToDo`类中的字段相同。

现在让我们创建另一个 Azure 函数，您可以使用它来读取 Azure 表存储中的待办事项列表。右键单击 Azure function 项目，添加一个名为`Function2.cs`的新 Azure function。确保对该函数使用 HTTP 触发器模板。见图 [6-16](#Fig16) 。

![img/510166_1_En_6_Fig16_HTML.jpg](img/510166_1_En_6_Fig16_HTML.jpg)

**图 6-16** 添加新功能

将`ToDoRead`类添加到 Azure 函数中（参见清单 [6-7](#PC12)）。它应该继承自`TableEntity`类。您使用`CloudTable`从表存储中获取结果，使用`TableQuery`查询表存储中的记录。您需要获取用户作为查询字符串传递的日期和时间记录。

```csharp
using System;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Cosmos.Table;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace HTTPTriggeredFunction
{
    public static class Function2
    {
        [FunctionName("Function2")]
        public async static void Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post",
            Route = "ToDo/{date}/{time}")] HttpRequest req,
            [Table("ToDoList", Connection = "ConnectToTable")] CloudTable
            cloudTable, string date, string time, ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a
            request.");

            //Create query to get items from the Table Storage selectively only
            //for the date and time that user passes in the route parameter.

            TableQuery<ToDoRead> rangeQuery = new TableQuery<ToDoRead>().Where(
                TableQuery.CombineFilters(
                    TableQuery.GenerateFilterCondition("PartitionKey",
                    QueryComparisons.Equal, date),
                    TableOperators.And,
                    TableQuery.GenerateFilterCondition("Time",
                    QueryComparisons.Equal, time)));
            foreach (ToDoRead entity in
               await cloudTable.ExecuteQuerySegmentedAsync(rangeQuery, null))
            {
                log.LogInformation(
                    "Your TO DO : "+entity.Activity);
            }
        }
    }

    public class ToDoRead:TableEntity
    {
        public string Time { get; set; }
        public string Activity { get; set; }
    }
}
```

清单 6-7 `ToDoRead` 类

运行 Azure function 项目并浏览到以下 URL。传递日期和时间。该函数将获取您为该日期和时间添加的活动。见图 [6-17](#Fig17)。

![img/510166_1_En_6_Fig17_HTML.jpg](img/510166_1_En_6_Fig17_HTML.jpg)

图 6-17 触发功能结果

```
http://localhost:7071/Maths/ToDo/10-Feb-2021/4 20PM
```

**Note**

为了简化说明，日期和时间字段在表存储中作为字符串处理。在实际的生产场景中，这些字段应该是相应的日期和时间类型。

## 摘要

在本章中，您学习了如何使用 Visual Studio 处理 HTTP 触发器和存储表输入和输出绑定。然后，您使用这些概念构建了一个可以用 HTTP GET 请求触发的待办事项 API。您可以传递日期、时间以及您计划在此期间进行的活动。待办事项 API 会将活动添加到待办事项列表中，并提取待办事项列表活动。

以下是本章的要点。

*   您可以使用 HTTP 触发器来触发 Azure 函数。使用 GET、POST、PUT 等 HTTP 动词调用该函数。

*   您可以使用表存储输出绑定向表存储添加记录。

*   您可以使用表存储输入绑定从表存储中读取记录。

*   您可以声明性地配置 HTTP 触发器和表存储绑定，而不必编写太多代码。

*   Visual Studio 提供了一个使用 HTTP 触发器的模板。