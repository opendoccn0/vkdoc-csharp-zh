# 九、使用 Azure 函数和 Azure Cosmos DB 的无服务器 API

Azure Cosmos DB 是一个流行的 NoSQL 数据库，广泛用于所有新一代应用。它高度可用，可快速扩展，存储的数据可以在全球范围内分发。您可能有这样的场景，Azure 函数必须处理存储在 Azure Cosmos DB 中的数据。您可以使用 Azure Cosmos DB 输入和输出绑定来实现这一功能。

在前一章中，你学习了 Azure SQL 数据库绑定的所有基本概念。您使用 Azure SQL 数据库的 Azure 函数绑定构建了无服务器 API。在本章中，你将探索如何使用 Azure 函数和 Azure Cosmos DB 实现无服务器 API。您将使用 Azure Cosmos DB 函数绑定和 Azure Cosmos DB SDK 方法。

## 本章的结构

在本章中，您将探索 Azure Cosmos DB 和 Azure 函数的以下方面:

*   Azure Cosmos DB 及其用例介绍
*   通过构建一个简单的应用开始使用 Azure 函数 Cosmos DB trigger
*   构建一个 HTTP 触发的 Azure 函数，使用绑定在 Azure Cosmos DB 中执行 CRUD 操作
*   利用 Azure Cosmos DB SDK 从 Azure 函数中与 Cosmos DB 进行交互

## 目标

学习完本章后，您将能够做到以下几点:

*   为 Azure 函数实现 Azure Cosmos DB 触发器和绑定
*   使用带有 Azure 函数的 Azure Cosmos DB SDK

### Azure Cosmos DB 及其用例介绍

现代应用要求数据库持续可用、可扩展、低延迟、高响应性。Azure Cosmos DB 解决了所有这些问题，非常适合所有现代应用场景。Azure Cosmos DB 通过 SLA 支持的可用性确保业务连续性，并提供企业级的安全性。它支持全球范围内的即时复制，最适合那些始终需要保持可用并响应用户的任务关键型应用。

Azure Cosmos DB 是一个多模型 NoSQL 数据库，支持以下数据模型:

*   键值
*   柱族
*   文件
*   图表

表 [9-1](#Tab1) 列出了可用于处理存储在这些数据模型中的数据的 API。

表 9-1 Azure Cosmos DB 数据模型和支持的 API

| 数据模型 | 应用接口 |
| --- | --- |
| 键值 | 表 API |
| 柱族 | 卡珊卓 |
| 文件 | 结构化查询语言 |
| 图表 | 格林林 |

Azure Cosmos DB 是来自 Azure 的完全托管的产品，你不需要担心管理托管这些数据库的底层基础设施。任何具有以下要求的应用，如 web、移动、游戏或基于物联网的应用，都可以使用 Azure Cosmos DB 作为数据存储:

*   全球范围内的大量读写
*   近乎实时的数据一致性
*   全局复制
*   保证高可用性
*   高流通量
*   低延迟

Azure 函数可以使用触发器和绑定与 Azure Cosmos DB 进行交互。使用 Azure Cosmos DB 不需要编写太多代码或声明性配置。

> **Note**
> Azure Cosmos DB 是一个高度可用的多模式数据库引擎。它支持 MongoDB、Gremlin、SQL Core 和 Casandra APIs。它可以快速扩展并在全球范围内快速复制数据。

### 通过构建一个简单的应用开始使用 Azure 函数 Cosmos DB 触发器

现在让我们实现一个 Azure 函数，每当您在 Cosmos DB 数据库中添加一个项目时，它就会被触发。让我们首先使用 Azure 门户提供一个 Cosmos DB 资源。转到 Azure 门户，点击“创建资源”见图 [9-1](#Fig1) 。

![img/510166_1_En_9_Fig1_HTML.jpg](img/510166_1_En_9_Fig1_HTML.jpg)
图 9-1 单击“创建资源”

单击数据库选项卡。这里将列出所有的数据库产品。点击 Azure Cosmos DB。参见图 [9-2](#Fig2) 。

![img/510166_1_En_9_Fig2_HTML.jpg](img/510166_1_En_9_Fig2_HTML.jpg)
图 9-2 点击 Azure Cosmos DB

提供创建 Cosmos DB 资源所需的订阅、Cosmos DB 帐户的名称和位置。提供核心(SQL)作为 API。点击“查看+创建”见图 [9-3](#Fig3) 。

![img/510166_1_En_9_Fig3_HTML.jpg](img/510166_1_En_9_Fig3_HTML.jpg)
图 9-3 点击“审核+创建”

单击创建。此操作将加速 Azure Cosmos DB 资源。参见图 [9-4](#Fig4) 。

![img/510166_1_En_9_Fig4_HTML.jpg](img/510166_1_En_9_Fig4_HTML.jpg)
图 9-4 单击创建

创建 Azure Cosmos DB 资源后，单击“转到资源”参见图 [9-5](#Fig5) 。

![img/510166_1_En_9_Fig5_HTML.jpg](img/510166_1_En_9_Fig5_HTML.jpg)
图 9-5 单击“转到资源”

您将被导航到您创建的 Azure Cosmos DB 资源。在概述选项卡上，单击+添加容器。参见图 [9-6](#Fig6) 。

![img/510166_1_En_9_Fig6_HTML.jpg](img/510166_1_En_9_Fig6_HTML.jpg)
图 9-6 单击+添加容器

您将被导航到数据浏览器选项卡。单击新建容器。参见图 [9-7](#Fig7) 。

![img/510166_1_En_9_Fig7_HTML.jpg](img/510166_1_En_9_Fig7_HTML.jpg)
图 9-7 单击新容器

提供数据库 ID 并向下滚动。参见图 [9-8](#Fig8) 。

![img/510166_1_En_9_Fig8_HTML.jpg](img/510166_1_En_9_Fig8_HTML.jpg)
图 9-8 提供数据库 ID

提供容器 ID 并向下滚动。参见图 [9-9](#Fig9) 。

![img/510166_1_En_9_Fig9_HTML.jpg](img/510166_1_En_9_Fig9_HTML.jpg)
图 9-9 提供容器 ID

提供分区密钥，然后单击确定。容器将被创建。Azure 函数准备就绪后，您将向容器添加一个项目。参见图 [9-10](#Fig10) 。

![img/510166_1_En_9_Fig10_HTML.jpg](img/510166_1_En_9_Fig10_HTML.jpg)
图 9-10 提供分区密钥

现在让我们构建 Azure 函数，每当您在 Cosmos DB 实例中添加一个项目时，它都会被触发。打开 Visual Studio 并单击“创建新项目”参见图 [9-11](#Fig11) 。

![img/510166_1_En_9_Fig11_HTML.jpg](img/510166_1_En_9_Fig11_HTML.jpg)
图 9-11 单击“创建新项目”

选择 Azure 函数，然后单击下一步。参见图 [9-12](#Fig12) 。

![img/510166_1_En_9_Fig12_HTML.jpg](img/510166_1_En_9_Fig12_HTML.jpg)
图 9-12 单击下一步

提供函数的名称，然后单击创建。参见图 [9-13](#Fig13)

![img/510166_1_En_9_Fig13_HTML.jpg](img/510166_1_En_9_Fig13_HTML.jpg)
图 9-13 提供项目详情

选择 Cosmos DB 触发器。提供您将添加到`local.settings.json`文件中的连接字符串的名称。为您之前创建的 Cosmos DB 实例提供数据库 ID 和容器 ID 值，分别作为数据库名和容器名。单击创建。见图 [9-14](#Fig14) 。将创建 Azure 函数解决方案。

![img/510166_1_En_9_Fig14_HTML.jpg](img/510166_1_En_9_Fig14_HTML.jpg)
图 9-14 选择 Cosmos DB 触发器

转到`local.settings.json`文件并添加连接字符串，如清单 [9-1](#PC1) 所示。您需要以与在 Visual Studio 中创建 Azure function 解决方案时相同的方式提供连接字符串的名称。

```markdown
在 Azure 门户中导航到 Cosmos DB 的 Keys 选项卡，并复制连接字符串的值。在`local.settings.json`文件中提供连接字符串的值。参见图 [9-15](#Fig15) 。

![img/510166_1_En_9_Fig15_HTML.jpg](img/510166_1_En_9_Fig15_HTML.jpg)

图 9-15 Cosmos DB 的连接字符串值

转到`Function1.cs`，用清单 [9-2](#PC2) 中所示的代码替换内容。`Run`方法的`input`参数将捕获 Azure Cosmos DB 中添加或修改的项目的细节，并触发 Azure 函数。添加代码来记录将在 Cosmos DB 中添加的项目的文档 ID 和 JSON 文档。

```cs
using System;
using System.Collections.Generic;
using Microsoft.Azure.Documents;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Host;
using Microsoft.Extensions.Logging;

namespace FuncCosmosDB
{
    public static class Function1
    {
        [FunctionName("Function1")]
        public static void Run([CosmosDBTrigger(
        databaseName: "sampledb",
        collectionName: "samplecontainer",
        ConnectionStringSetting = "cosmosDbConn",
        LeaseCollectionName = "leases",

        CreateLeaseCollectionIfNotExists = true)]
        IReadOnlyList<Document>  input, ILogger log)
        {
            if (input != null && input.Count > 0)
            {

                log.LogInformation("Documents modified " + input.Count);
                log.LogInformation("First document Id " + input[0].Id);
                log.LogInformation("Document " + input[0].ToString());
            }
        }
    }
}

Listing 9-2Function1.cs Code
```

> **Note**
> 您需要为触发器提供一个租用名称。Cosmos DB 触发器可以触发多个 Azure 函数。触发器的租约使得每个函数的调用都是唯一的。

现在运行 Azure 函数并导航回 Azure 门户中的 Cosmos DB 实例。转到数据浏览器，展开您创建的容器，然后单击 Items。参见图 [9-16](#Fig16) 。

![img/510166_1_En_9_Fig16_HTML.jpg](img/510166_1_En_9_Fig16_HTML.jpg)

图 9-16 转到数据浏览器

单击新建项目。参见图 [9-17](#Fig17) 。

![img/510166_1_En_9_Fig17_HTML.jpg](img/510166_1_En_9_Fig17_HTML.jpg)

图 9-17 单击新项目

为该项提供 JSON 文档，然后单击 Save。参见图 [9-18](#Fig18) 。

![img/510166_1_En_9_Fig18_HTML.jpg](img/510166_1_En_9_Fig18_HTML.jpg)

图 9-18 添加项目

你的 Azure 函数被触发。您可以看到文档 ID 和文档 JSON 在调试控制台中打印出来。参见图 [9-19](#Fig19) 。

![img/510166_1_En_9_Fig19_HTML.jpg](img/510166_1_En_9_Fig19_HTML.jpg)

图 9-19 功能执行输出

## 构建一个 HTTP 触发的 Azure 函数，使用绑定在 Azure Cosmos DB 上执行 CRUD 操作

现在让我们构建一个 Azure 函数，使用 HTTP 触发器调用该函数，使用输入绑定从 Cosmos DB 实例读取项目，处理这些项目，并使用输出绑定将处理后的项目写回 Cosmos DB 实例。

让我们在 Visual Studio 的同一个项目中创建新的 Azure 函数。右键单击项目，单击添加，然后单击新建 Azure 函数。参见图 [9-20](#Fig20) 。

![img/510166_1_En_9_Fig20_HTML.jpg](img/510166_1_En_9_Fig20_HTML.jpg)

图 9-20 添加新功能

提供 Azure 函数的名称`Function2.cs`，然后点击 Create。然后你会看到如图 [9-21](#Fig21) 所示的屏幕。选择“Http 触发器”并单击确定。见图 [9-21](#Fig21) 。

![img/510166_1_En_9_Fig21_HTML.jpg](img/510166_1_En_9_Fig21_HTML.jpg)

图 9-21 选择“Http 触发器”

作为先决条件，在前面创建的同一个容器中添加一些 Cosmos DB 中的项目。让我们转到`Function2.cs`代码，并使用清单 [9-3](#PC3) 中所示的代码。添加一个名为`SampleData`的类，表示存储在 Cosmos DB 中的项目。用于`Run`方法的项目的`input`参数由`CosmosDB`属性修饰。该属性接受数据库名称、容器名称和搜索查询。查询返回的项目被填充到`items`参数中。您可以在`Run`方法的`outputItems`输入参数中填充类型为`SampleData`的新数据，这些数据将被添加到 Cosmos DB 实例中。使用 HTTP 触发器调用这个函数，并将键作为`route`参数传递。将检索所有具有键的项目，这些键与您作为`route`参数传递的键相同。然后遍历这些项目，处理它们，并在 Cosmos DB 实例中添加一个新的处理过的项目。
```

# 利用 Azure Cosmos DB SDK 与 Azure 函数中的 Cosmos DB 进行交互

您可以在 Azure Cosmos DB 中创建存储过程、用户定义的函数和数据库触发器。触发器和绑定是与 Azure Cosmos DB 数据交互的优秀机制。但是，它们不支持调用 Azure Cosmos DB 存储过程、用户定义函数和数据库触发器。你需要使用 Azure Cosmos DB SDK 来实现这个功能。您可以使用 Azure Cosmos DB SDK 来执行 Azure Cosmos DB 实例的所有 CRUD 操作。

让我们为您之前创建的容器创建一个存储过程，并从 Azure 函数中调用该存储过程。转到 Azure 门户中 Azure 函数的数据浏览器选项卡。将鼠标悬停在您创建的容器上，并单击三个点（`...`）。见图 [9-23](#Fig23)。

![img/510166_1_En_9_Fig23_HTML.jpg](img/510166_1_En_9_Fig23_HTML.jpg)

图 9-23 单击三个点

单击新建存储过程。参见图 [9-24](#Fig24)。

![img/510166_1_En_9_Fig24_HTML.jpg](img/510166_1_En_9_Fig24_HTML.jpg)

图 9-24 单击新建存储过程

生成默认存储过程。清单 [9-4](#PC5) 显示了默认存储过程的代码。您可以使用分区键搜索项目，并使用此存储过程返回搜索结果中的第一个项目。

## Function2.cs 代码

```cs
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace FuncCosmosDB
{
    public static class Function2
    {
        [FunctionName("Function2")]
        public static async Task<IActionResult> Run(
            [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post",
                Route = "search/{key}")] HttpRequest req,
            [CosmosDB(
                databaseName: "sampledb",
                collectionName: "samplecontainer",
                ConnectionStringSetting = "cosmosDbConn",
                SqlQuery = "SELECT * FROM c where c.key={key} order by
                c.id")]IEnumerable<SampleData> items,
            [CosmosDB(
                databaseName: "sampledb",
                collectionName: "samplecontainer",
                ConnectionStringSetting =
                "cosmosDbConn")]IAsyncCollector<SampleData> outputItems,
            ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a
            request.");
            // Read and process each item
            foreach (SampleData item in items)
            {
                log.LogInformation("Processing {0}-{1}-{2}-{3}",item.Id,
                item.PartitionKey, item.Key,item.Value);
                //Process the item
                string newId = item.Id + " - Processed";
                SampleData data = new SampleData() { Id = newId, PartitionKey =
                item.PartitionKey, Key = item.Key, Value = item.Value };
                //Insert a the processed Item as a new Item in the
                //Azure Cosmos DB
                await outputItems.AddAsync(data);
            }

            // Write the processed item to the database
            return new OkResult();
        }
    }

    public class SampleData
    {
        [JsonProperty("id")]
        public string Id { get; set; }

        [JsonProperty("samplepartitionkey")]
        public string PartitionKey { get; set; }

        [JsonProperty("key")]
        public string Key { get; set; }

        [JsonProperty("value")]
        public string Value { get; set; }
    }
}
```

使用以下链接执行 Azure 函数解决方案并触发 Azure 函数：

```cs
http://localhost:7071/api/search/city
```

所有带有城市关键字的条目都将被检索、处理并添加回 Cosmos DB 实例。参见图 [9-22](#Fig22)。

![img/510166_1_En_9_Fig22_HTML.jpg](img/510166_1_En_9_Fig22_HTML.jpg)

图 9-22 Cosmos DB 中的已处理项目

## 操作步骤

为存储过程提供一个名称，然后单击保存。参见图 [9-25](#Fig25)

![img/510166_1_En_9_Fig25_HTML.jpg](img/510166_1_En_9_Fig25_HTML.jpg)

图 9-25 保存存储过程

现在让我们转到您之前创建的 Visual Studio Azure functions 项目，并添加一个名为`Function3`的新 HTTP 触发函数。将 NuGet 包`Microsoft.Azure.Cosmos`添加到项目中。将清单 [9-5](#PC6) 中所示的代码放到`Function3.cs`中。`ExecuteStoredProcedureAsync`方法调用存储过程并获取存储过程输出。

```cs
using System.IO;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Cosmos;
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.Http;
using Microsoft.Extensions.Logging;
using Newtonsoft.Json;

namespace FuncCosmosDB
{
    public static class Function3
    {
        [FunctionName("Function3")]
        public static async Task<IActionResult> Run(
            [HttpTrigger(AuthorizationLevel.Function, "get", "post", Route =
            null)] HttpRequest req,
            ILogger log)
        {
            log.LogInformation("C# HTTP trigger function processed a
            request.");

            string _endpointUri = "Endpoint URI from Azure Portal";
            string _primaryKey = "Primary Key from Azure Portal";

            // Create Cosmos DB Client
            CosmosClient _client = new CosmosClient(_endpointUri, _primaryKey);

            // Execute Stored Procedure. Pass the Partition Key value that you
            // need  to query
            var result = await _client.GetContainer("sampledb",
                         "samplecontainer").Scripts
                .ExecuteStoredProcedureAsync<string>("sp_ReadSampleContainer",
                 new PartitionKey("Partition1"),null);

            // Print the item returned by the Stored Procedure
            log.LogInformation("Returned Result : {0}",result.Resource);

            return new OkObjectResult("Success");
        }
    }
}
```

Listing 9-5 Function3.cs Code

您可以从 Azure 门户的 Cosmos DB 实例的 Keys 选项卡中获得主键和端点 URI 值。参见图 [9-26](#Fig26)

![img/510166_1_En_9_Fig26_HTML.jpg](img/510166_1_En_9_Fig26_HTML.jpg)

图 9-26 获取 Cosmos DB 实例的主键和 URI

当您执行 Azure 函数并调用函数 URL 时，存储过程结果将记录在调试控制台中。

## 摘要

在本章中，您学习了如何使用 Visual Studio 处理 Cosmos DB 触发器和 Cosmos DB 输入和输出绑定。您使用 Azure Cosmos DB 输入和输出绑定以及 Azure Cosmos DB SDK 开发了 Azure 函数来执行 CRUD 操作。您可以传递日期、时间以及您计划在此期间进行的活动。

以下是本章的要点:

*   Azure Cosmos DB 是一个高度可用的多模式数据库。它支持 SQL Core、Gremlin、Mongo DB 和 Casandra APIs。

*   Azure Cosmos DB 可以快速扩展，并可以在全球范围内快速复制数据。

*   您可以使用 Azure Cosmos DB 触发器来触发 Azure 函数。

*   您可以使用 Cosmos DB 输出绑定向 Azure Cosmos DB 实例添加项目。

*   您可以使用 Cosmos DB 输入绑定从 Azure Cosmos DB 读取项目。

*   您可以声明性地配置 CosmosDB 触发器和绑定，而无需编写太多代码。

*   Visual Studio 提供了一个模板来使用 Cosmos DB 触发器。

*   您可以在 Azure 函数中使用 Azure Cosmos DB SDK 来执行 CRUD 操作，并调用存储过程、用户定义的函数和数据库触发器。