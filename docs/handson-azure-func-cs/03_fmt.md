# 三、什么是触发器和绑定？

Azure 函数是无服务器组件。只要他们不做任何工作，他们就处于空闲状态。您需要调用 Azure 函数，以便它们能够唤醒并执行托管代码。触发器定义函数如何运行。您可以使用触发器调用 Azure 函数，它们为函数提供所有必要的输入数据或输入负载。你的 Azure 函数需要向 Azure 函数发送或接收来自其他资源的数据，比如队列存储、Blob 存储、RabbitMQ 等等。绑定使函数能够以声明方式与其他服务进行交互，而无需编写任何代码。

在前一章中，您探索了如何使用各种可用选项创建函数。在这一章中，你将探索什么是触发器和绑定，以及如何配置它们的功能。

## 本章的结构

在本章中，您将探索触发器和绑定的以下方面:

*   触发器和绑定简介
*   支持的触发器和绑定
*   触发器和绑定用例
*   实现函数的触发器和绑定

## 目标

学习完本章后，您将能够做到以下几点:

*   了解什么是触发器和绑定，以及在哪里使用它们
*   创建并在函数中使用它们

## 触发器和绑定简介

触发器定义函数如何执行。它们将函数从空闲状态唤醒，并让它们执行。可以从多种服务中调用函数。这些服务使用触发器调用函数，并将输入数据作为有效负载传递给函数。您可以为 Azure 函数配置一个触发器。

Azure 函数需要与 Blob Storage、Cosmos DB、Kafka 等其他服务进行交互，以实现业务功能。您可以使用绑定来促进这些服务和 Azure 函数之间的数据交换。函数可以根据需要向这些服务发送数据或从这些服务获取数据。

您不需要编写任何代码来实现触发器和绑定。您需要构建声明性配置来启用触发器和绑定，并促进与 Azure 函数和其他服务的交互。这个功能为您节省了大量编程工作。否则，您将不得不编写大量代码并处理复杂的问题来促进这些交互。如果您正在使用 Visual Studio IDE 或 Visual Studio 代码为 Azure 函数创建 C# 类库，您可以用属性来修饰您的函数方法，以启用触发器和绑定。如果使用 Azure 门户创建函数，可以修改`function.json`文件并添加所有必要的配置来启用触发器和绑定。

下面是一个`function.json`的例子，它向使用 Azure 门户创建的 Azure 函数添加了一个 Blob 触发器。此配置为函数启用了 Blob 触发器。Azure 函数可以接受来自 Azure Blob 的二进制数据作为输入。

```json
{
    "dataType": "binary",
    "type": "blobTrigger",
    "name": "blob",
    "direction": "in"
}
```

触发器是单向的。Azure 函数可以从触发器接收数据，但不能将任何数据发送回触发服务。绑定是双向的。函数可以向已配置的服务发送数据，也可以从已配置的服务接收数据。以下是您为绑定定义的可用方向:

*   `in`
*   `out`
*   `inout`

图 [3-1](#Fig1) 展示了带有 Azure 函数的触发器和绑定。每当消息被添加到 Azure 服务总线队列中时，该函数就会被触发。或者，您可以使用存储帐户队列来代替服务总线队列。服务总线队列中的消息作为触发器负载传递给 Azure 函数。Azure 队列存储和 Azure Cosmos DB 被配置为绑定。Azure Cosmos DB 支持双向绑定。函数可以从 Azure Cosmos DB 发送和接收数据。Azure 服务总线队列支持输出绑定。Azure 函数可以向函数发送数据。Azure Functions 处理负载消息，并将处理后的输出传递给 Azure 队列存储和 Azure Cosmos DB。如果需要，它还可以从 Azure Cosmos DB 获取数据。

![img/510166_1_En_3_Fig1_HTML.jpg](img/510166_1_En_3_Fig1_HTML.jpg)

图 3-1 Azure 函数的触发器和绑定

> **Note**
> 您可以为 Azure 函数配置一个触发器。触发器支持输入方向。一个 Azure 函数可以有多个绑定。在绑定的情况下，可以有输入、输出或两个方向。

## 支持的触发器和绑定

触发器和绑定对于 Azure 函数至关重要。实际的业务场景将需要 Azure 函数来与其他服务交换数据。Azure Functions 支持广泛的触发器和绑定。支持的触发器和绑定依赖于 Azure 函数的运行时版本。如果受支持的绑定都不符合您的要求，您可以使用.NET，并根据您的需要在任何地方使用它。

以下是 Azure Functions runtime 1.x 支持的触发器:

*   Blob 存储
*   蓝色宇宙 DB
*   事件网格
*   活动中心
*   HTTP 和 WebHooks
*   物联网中心
*   队列存储
*   服务总线
*   计时器

以下是 Azure Functions runtime 2.x 及更新版本支持的触发器:

*   Blob 存储
*   蓝色宇宙 DB
*   达普
*   事件网格
*   活动中心
*   HTTP 和 WebHooks
*   物联网中心
*   卡夫卡
*   队列存储
*   拉比特
*   服务总线
*   计时器

以下是 Azure Functions runtime 1.x 支持的绑定以及输入和输出方向:

*   Blob 存储(输入，输出)
*   Azure Cosmos DB(输入，输出)
*   事件网格(输出)
*   活动中心(输出)
*   HTTP 和 WebHooks(输出)
*   物联网中心(输出)
*   移动应用(输入、输出)
*   通知中心(输出)
*   队列存储(输出)
*   发送网格(输出)
*   服务总线(输出)
*   表格存储(输入、输出)
*   Twilio(输出)

以下是 Azure Functions runtime 2.x 及更新版本支持的绑定以及输入和输出方向:

*   Blob 存储(输入，输出)
*   Azure Cosmos DB(输入，输出)
*   事件网格(输出)
*   活动中心(输出)
*   HTTP 和 WebHooks(输出)
*   物联网中心(输出)
*   队列存储(输出)
*   发送网格(输出)
*   服务总线(输出)
*   表格存储(输入、输出)
*   Twilio(输出)
*   输入、输出
*   卡夫卡(输出)
*   兔子 MQ （输出）
*   信号装置(输入、输出)

> **Note**
> 不能使用消耗计划创建 Kafka 和 RabbitMQ 触发器。Dapper 触发器适用于 Azure Kubernetes 服务。

## 触发和绑定用例

让我们讨论一些触发器和绑定的用例。这些用例将让您进一步理解如何在实时生产场景中使用触发器和绑定。以下是一些使用案例:

*   当消息到达队列时，Azure 函数被触发，处理后的消息被放入另一个队列。
*   一个预定的作业拾取图像用于 Blob 存储。
*   一个 HTTP 调用调用一个 Azure 函数来执行一些业务逻辑。
*   事件网格可以调用 Azure 函数来发送包含事件数据的电子邮件。
*   RabbitMQ 触发一个 Azure 函数，处理 RabbitMQ 发送的消息，并将处理后的消息放入 Azure Cosmos DB。

### 用例:当消息到达一个队列时，Azure 函数被触发，处理后的消息被放入另一个队列

您可以为 Azure 函数配置队列存储触发器。每当消息到达队列时，它都会调用 Azure 函数。Azure Functions 一被调用就开始执行托管代码。队列中的消息作为输入负载传递给 Azure 函数。Azure 函数代码处理消息，并将处理后的消息传递给另一个队列存储。图 [3-2](#Fig2) 展示了使用案例。

![img/510166_1_En_3_Fig2_HTML.jpg](img/510166_1_En_3_Fig2_HTML.jpg)

图 3-2 由队列存储触发的 Azure 函数

这个用例最适合电子商务应用场景。每当客户下订单时，订单就会作为消息添加到队列存储中。一旦订单消息被添加到队列存储中，该函数就会被调用。Azure Functions 处理订单消息，并将处理后的消息发送到另一个队列存储。一些其他服务可以获取该消息以进行进一步处理。

### 用例:一个预定的作业以特定的时间间隔拾取用于 Blob 存储的图像，然后处理它们并将其存储回 Blob 存储中

你可以为你的 Azure 函数配置一个基于定时器的触发器。您可以设置计时器调用 Azure 函数的特定时间间隔。一旦 Azure 函数被计时器触发，它就可以从 Blob 存储中获取 Blob，处理 Blob，并将处理后的 Blob 放回 Azure Blob 存储中。图 [3-3](#Fig3) 展示了使用案例。

# Azure 函数用例与实现

![img/510166_1_En_3_Fig3_HTML.jpg](img/510166_1_En_3_Fig3_HTML.jpg)

图 3-3 计时器触发的 Azure 函数

当您需要执行一些后台活动时，这个用例是最好的。例如，您可以将此策略用于图像处理系统，在该系统中，用户将使用用户界面上传图像以在 Blob 存储中进行处理。在一天中的特定时间间隔，Azure 函数将运行。它将从 Blob 存储中提取图像，对其进行处理，并将处理后的图像放回 Azure Blob 存储中。

### 用例: 一个 HTTP 调用调用一个 Azure 函数来执行一些业务逻辑

您可以为 Azure 函数配置 HTTP 触发器。每当 GET、PUT、POST 或 DELETE 等 HTTP 请求调用 Azure 函数时，Azure 函数就会执行托管代码。HTTP 触发器的输入负载将由要处理的数据组成。Azure Functions 处理数据并将数据插入 Azure Cosmos DB。图 [3-4](#Fig4) 展示了使用案例。

![img/510166_1_En_3_Fig4_HTML.jpg](img/510166_1_En_3_Fig4_HTML.jpg)

图 3-4 由 HTTP 触发器触发的 Azure 函数

这种场景最适合需要在数据库之上构建数据访问层的情况。这个数据访问层将使用 REST APIs 公开底层数据库中的数据。

### 用例: 事件网格可以调用 Azure 函数来发送包含事件数据的电子邮件

你可以配置一个可以触发 Azure 函数的事件网格。Azure Service Bus Queue 等事件订阅者可以订阅事件网格。每当消息到达 Azure 服务总线队列时，它将引发一个事件，并将消息作为事件数据发送到 Azure 事件网格主题。事件网格将调用该函数，并将消息数据作为输入负载发送。Azure Functions 处理消息数据，并使用 Send Grid 发送的电子邮件将消息数据发送给相关的后端团队进行进一步处理。图 [3-5](#Fig5) 展示了使用案例。

![img/510166_1_En_3_Fig5_HTML.jpg](img/510166_1_En_3_Fig5_HTML.jpg)

图 3-5 由事件网格触发的 Azure 函数

### 用例: RabbitMQ 触发一个 Azure 函数，该函数处理 RabbitMQ 发送的消息，并将处理后的消息放入 Azure Cosmos DB 中

您可以为 Azure 函数配置 RabbitMQ 触发器。每当消息被添加到 RabbitMQ 队列中时，它将触发 Azure 函数，并将消息作为输入负载传递给 Azure 函数。Azure Functions 处理消息，并将处理后的消息放在 Azure Cosmos DB 中。图 [3-6](#Fig6) 展示了使用案例。您可以使用 Azure 函数和 RabbitMQ 轻松构建基于微服务的应用。

![img/510166_1_En_3_Fig6_HTML.jpg](img/510166_1_En_3_Fig6_HTML.jpg)

图 3-6 RabbitMQ 触发的 Azure 函数

## 为 Azure 函数实现触发器和绑定

让我们创建一个 Azure 函数，每当有消息插入队列存储时，都会调用这个函数。该函数将处理队列消息，然后将处理后的消息插入到 Blob 存储中。在这里，在这种情况下，您需要创建一个队列存储触发器，该触发器将调用 Azure 函数和一个 Blob 存储输出绑定，Azure 函数将使用该绑定将已处理的队列消息放入 Blob 存储中。

作为先决条件，您应该创建一个 Azure 存储帐户。存储帐户应该具有容器名为`processeddata`的 Blob 存储。Azure Functions 处理队列消息，并将其作为 Blob 放入`processeddata`容器中。存储帐户应该有一个名为`rawdata`的队列。每当您将消息放入`rawdata`队列时，它都会调用 Azure 函数。

图 [3-7](#Fig7) 显示了作为先决条件创建的 Blob 存储容器。

![img/510166_1_En_3_Fig7_HTML.jpg](img/510166_1_En_3_Fig7_HTML.jpg)

图 3-7 用于函数输出绑定的 Blob 存储容器

图 [3-8](#Fig8) 说明了作为先决条件，我们应该创建的队列存储。

![img/510166_1_En_3_Fig8_HTML.jpg](img/510166_1_En_3_Fig8_HTML.jpg)

图 3-8 函数触发器的队列存储

现在让我们创建一个 Azure 函数。在浏览器中转到 Azure 门户。点击“创建资源”，如图 [3-9](#Fig9) 所示。

![img/510166_1_En_3_Fig9_HTML.jpg](img/510166_1_En_3_Fig9_HTML.jpg)

图 3-9 单击“创建资源”

你会在计算选项卡上找到函数应用。点击计算，然后点击功能 App，如图 [3-10](#Fig10) 。

![img/510166_1_En_3_Fig10_HTML.jpg](img/510166_1_En_3_Fig10_HTML.jpg)

图 3-10 点击功能应用

提供订阅、资源组、函数应用名称、运行时堆栈、版本和区域。点击“审核+创建”，如图 [3-11](#Fig11) 所示。

![img/510166_1_En_3_Fig11_HTML.jpg](img/510166_1_En_3_Fig11_HTML.jpg)

图 3-11 点击“审核+创建”

点击创建(见图 [3-12](#Fig12) )。此操作将启动 Azure 函数。

![img/510166_1_En_3_Fig12_HTML.jpg](img/510166_1_En_3_Fig12_HTML.jpg)

图 3-12 单击创建

创建好函数后，进入函数应用，点击函数选项卡，如图 [3-13](#Fig13) 所示。

![img/510166_1_En_3_Fig13_HTML.jpg](img/510166_1_En_3_Fig13_HTML.jpg)

图 3-13 点击功能

现在让我们添加一个函数。点击【添加】，如图 [3-14](#Fig14) 所示。

![img/510166_1_En_3_Fig14_HTML.jpg](img/510166_1_En_3_Fig14_HTML.jpg)

图 3-14 单击添加

选择“Azure 队列存储触发器”，如图 [3-15](#Fig15) 所示。每当有消息添加到队列中时，都需要调用该函数。

![img/510166_1_En_3_Fig15_HTML.jpg](img/510166_1_En_3_Fig15_HTML.jpg)

图 3-15 选择“Azure 队列存储触发器”

向下滚动并提供触发器名称和存储帐户队列名称，您将在其中添加消息以触发该功能，如图 [3-16](#Fig16) 所示。单击“新建”,并提供您在其中创建队列的存储帐户。

![img/510166_1_En_3_Fig16_HTML.jpg](img/510166_1_En_3_Fig16_HTML.jpg)

图 3-16 单击添加

创建好函数后，点击【集成】，如图 [3-17](#Fig17) 所示。在这里，我们可以为 Blob 存储添加输出绑定。

![img/510166_1_En_3_Fig17_HTML.jpg](img/510166_1_En_3_Fig17_HTML.jpg)

图 3-17 点击集成

点击“添加输出”，如图 [3-18](#Fig18) 所示。在这里，您将添加输出绑定。

![img/510166_1_En_3_Fig18_HTML.jpg](img/510166_1_En_3_Fig18_HTML.jpg)

图 3-18 点击“添加输出”

为函数代码中用于访问 Blob 存储的输出参数提供一个名称。这里指定的参数名应该与`run.csx`文件中的`Run`方法中的`out`参数完全匹配。提供 Blob 容器的路径。这里将 Blob 文件命名为随机生成的 GUID。`{rand-guid}`表达式帮助您为 Blob 文件名生成一个随机 GUID。提供存储帐户连接名称。点击确定，如图 [3-19](#Fig19) 。

![img/510166_1_En_3_Fig19_HTML.jpg](img/510166_1_En_3_Fig19_HTML.jpg)

图 3-19 创建输出绑定

点击代码+测试，如图 [3-20](#Fig20) 。这里你可以在`run.csx`文件中添加功能逻辑。

![img/510166_1_En_3_Fig20_HTML.jpg](img/510166_1_En_3_Fig20_HTML.jpg)

图 3-20 单击代码+测试

将清单 [3-1](#PC2) 中所示的逻辑添加到`run.csx`文件中。您可以看到名为`outputBlob`的`out`参数与创建输出绑定时指定的输出 Blob 参数名称完全匹配，如图 [3-19](#Fig19) 所示。

## Azure 函数代码与测试

```cs
using System;

public static void Run(string myQueueItem, out string outputBlob, ILogger log)
{
    log.LogInformation($"C# Queue trigger function processed: {myQueueItem}");

    //Process Message. We are just adding a "Processed Text" to the message
    myQueueItem = myQueueItem + "-Processed !!!!";

    //Storing Queue Message to Blob Storage
    outputBlob = myQueueItem;
}
```

Listing 3-1Function Code

确保将该代码添加到如图 [3-21](#Fig21) 所示的`run.csx`文件中，并保存该文件。

![img/510166_1_En_3_Fig21_HTML.jpg](img/510166_1_En_3_Fig21_HTML.jpg)
图 3-21

将函数逻辑添加到代码+测试中

现在让我们测试 Azure 函数。导航到存储帐户中的队列，点击“添加消息”，如图 [3-22](#Fig22) 所示。

![img/510166_1_En_3_Fig22_HTML.jpg](img/510166_1_En_3_Fig22_HTML.jpg)
图 3-22

点击队列存储中的“添加消息”

在队列中添加一条消息，如图 [3-23](#Fig23) 所示。

![img/510166_1_En_3_Fig23_HTML.jpg](img/510166_1_En_3_Fig23_HTML.jpg)
图 3-23

提供消息文本，然后单击确定

转到存储帐户中的 Azure Blob 容器。在这里可以找到处理后的消息，如图 [3-24](#Fig24) 所示。您可以下载文件并验证文件中的文本。

![img/510166_1_En_3_Fig24_HTML.jpg](img/510166_1_En_3_Fig24_HTML.jpg)
图 3-24

Blob 容器中添加了 Blob

## 摘要

在本章中，您学习了触发器和绑定的基础知识。您探索了函数支持的不同触发器和绑定。然后，我们讨论了触发器和绑定的一些用例。您了解了如何使用 Azure 门户为 Azure 函数创建和启用触发器和绑定。

以下是本章的要点:

*   触发器定义函数如何执行。它们将函数从空闲状态唤醒，并让它们执行。
*   您可以为 Azure 函数配置一个触发器。
*   您可以使用绑定来促进这些服务和功能之间的数据交换。
*   您可以为一个 Azure 函数配置多个绑定。
*   您不需要显式编写任何代码来实现触发器和绑定。您需要编写声明性配置来启用触发器和绑定，并促进与函数和其他服务的交互。
*   支持的触发器和绑定取决于函数的运行时版本。如果受支持的绑定都不符合您的要求，您可以使用。NET，并根据您的需要在任何地方使用它。