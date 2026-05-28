# 8. 从 WCF 到 gRPC

恭喜！至此，您已经学习了 gRPC 的基础知识。如果您对将 Windows Communication Foundation (WCF) 应用程序迁移到 gRPC 不感兴趣，可以直接跳到第 9 章。否则，本章就是为您准备的，因为您需要识别从 WCF 迁移到 gRPC 的内容和方式。虽然我不会在本章中教授 WCF，但我会为您提供一些基本知识和资源，帮助您从 WCF 迁移到 gRPC，正如您将看到的，这很简单！在本章中，您将学习：
*   WCF 和 gRPC 之间的异同
*   从 WCF 迁移到 gRPC 时，哪些内容需要迁移，哪些不需要

## WCF 与 gRPC 的异同

与 REST 不同，WCF 和 gRPC 都采用代码生成的方式。WCF 更偏向于代码优先（而 gRPC 由于使用 Protobuf 文件，是模式优先），因为你需要先编写数据协定和服务代码。当你启动 WCF 应用程序时，它会在互联网上打开一个 *Web 服务描述语言 (WSDL)* 文件来创建客户端代理。但这还不是全部。与 gRPC 不同，WCF 终结点的配置相当繁琐。终结点 XML 配置位于配置文件中（例如终结点 URL、绑定类型和服务行为）。gRPC 中没有与之完全对应的配置，除了 `appsetting.json` 文件中的 Kestrel 配置或 *Channel* 选项配置中的代码。（下一节将提供一个从 WCF 迁移到 gRPC 的代码示例，以便让这个过程不那么模糊。）

与 gRPC 不同，WCF 实现了 *简单对象访问协议 (SOAP)*，该协议使用 XML 交换数据，并在通常所说的 WCF REST（开发者普遍对其理解不足）中实现了 *表述性状态转移 (REST)* 架构。因此，gRPC 只能通过 HTTP/2 传输数据，而 WCF 提供了多种传输协议，例如：
*   HTTP/1.1
*   带 TLS 的 HTTP/1.1
*   传输控制协议 (TCP)
*   命名管道
*   消息队列 (MSMQ)

表 8-1 展示了 WCF 提供的每种传输协议以及相关的 WCF 绑定。

**表 8-1：WCF 支持的所有传输协议和绑定**

| 传输协议 | 编码 | WCF 绑定 |
| --- | --- | --- |
| HTTP 1.1/HTTPS 1.1 | XML, 文本 (REST) | `BasicHttpBinding` `WSHttpBinding` `WSDualHttpBinding` `WSFederationHttpBinding` |
| TCP | 二进制 | `NetTcpBinding` |
| 命名管道 | 二进制 | `NetNamedPipeBinding` |
| MSMQ | 二进制 | `NetMsmqBinding` `MsmqIntegrationBinding` |

WCF 绑定是一种通过网络传输数据的方式。如果你想了解更多关于 WCF 绑定和每种传输协议的信息，可以阅读这篇精彩的文章：[`https://www.dotnettricks.com/learn/wcf/understanding-various-types-of-wcf-bindings`](https://www.dotnettricks.com/learn/wcf/understanding-various-types-of-wcf-bindings)。

表 8-1 未包含 `CustomBinding`，如果列出的绑定都不满足你的需求，你可以使用它来创建自己的绑定规则。例如，你可以在 HTTP/1.1 中实现二进制数据传输。我不会深入探讨这个话题，因为对于 gRPC 来说无需了解这些，但你需要明白，你无法在 gRPC 中自定义数据传输，而在 WCF 中则可以。

WCF 多样化的传输选项与 gRPC 仅使用 HTTP/2 进行单一传输形成了鲜明对比，但这并非劣势。这甚至是一个优势，因为 gRPC 通过单一协议*标准化*了数据传输，因此在享受 HTTP/2 结合二进制数据传输带来的*最佳性能*的同时，也提供了更高的简洁性。

在互操作性方面，WCF 和 gRPC 都支持多种语言。不过，如果我们比较 gRPC 和 SOAP Web 服务，可以看到许多语言都支持 SOAP：
*   PHP
*   Java
*   Ruby
*   Python
*   JavaScript/TypeScript (Node.js)
*   .NET
*   C/C++
*   Go (仅客户端)

第 5 章介绍的 Go 支持 gRPC，但不支持 SOAP 服务端。.NET 6 不支持 WCF，但支持 SOAP 客户端。

gRPC 和 WCF 都用于构建后端到后端的 Web 服务（和微服务）。两者也都不兼容浏览器。

在安全性方面，WCF 兼容 Windows 身份验证，而 gRPC 由于 HTTP/2 的原因不兼容 Windows 身份验证。两者都支持 JWT（JSON Web 令牌）身份验证。

## 从 WCF 迁移到 gRPC 的内容与不迁移的内容

为了帮助你理解如何从 WCF 迁移到 gRPC，我将使用我们一直在使用的 `CountryService` 示例。我将通过展示 `CountryService` 在其 WCF 版本中的样子，以一种原始的方式演示如何从 WCF 迁移。

如果你是 WCF 开发者，你应该已经熟悉 `DataContract`、`DataMember`、`ServiceContract`、`OperationContract` 和 `FaultContract` 这些特性。如果你是 gRPC 开发者，你需要知道它们是类特性，其含义等同于 Protobuf 关键字 `messages`、`services`、`rpc` 和 `oneof`。你可以在 `Oneof` 属性中定义错误消息，而 `FaultContract`（一种特殊的 `DataContract`）可以像 `Oneof` 一样接受任何类型。表 8-2 展示了这种对比。

**表 8-2：WCF C# 特性和类与 Protobuf 关键字的对比**

| WCF | Protobuf |
| --- | --- |
| `DataContract`/`DataMember` | `message` |
| `ServiceContract` | `service` |
| `OperationContract` | `rpc` |
| `FaultContract` | `oneof` |

在 C# 代码中，你可以将某些功能转换为 gRPC。你可以将 WCF 的标头 `IncomingMessageHeader` 类和 `OutgoingMessageHeader` 类视为 *Trailers*（`Metadata` 类），而 `FaultContract` 可以在 C# 代码中作为 `RpcException` 处理，如表 8-3 所示。

**表 8-3：WCF C# 类与其 gRPC 等效项的对比**

| WCF | gRPC |
| --- | --- |
| `MessageHeader`/`OutgoingMessageHeader` | `Metadata` |
| `MessageHeader`/`IncomingMessageHeader` | `Metadata` |
| `FaultContract` | `RpcException` |
| `IServiceBehavior`, `IErrorHandler`, `IParameterInspector`, `IOperationBehavior` | `Interceptor` |

表 8-3 最后一行中四个 WCF 接口的用途描述如下：
*   `IServiceBehavior`：允许拦截给定服务操作上的调用
*   `IErrorHandler`：允许在调用操作时捕获错误
*   `IParameterInspector`：允许在调用操作期间拦截参数
*   `IOperationBehavior`：允许拦截服务操作上的特定调用

为了在 gRPC 中执行这些相同的操作，WCF 中的这四个接口可以替换为 gRPC 拦截器，这在第 5 章中已有详细描述。你已经知道 gRPC 拦截器非常容易实现和使用。你可以轻松地弄清楚如何将这四个接口的实现迁移到一个或多个拦截器中。

WCF 像 gRPC 一样支持四种服务类型。你可以将每种 WCF 服务类型转换为其等效的 gRPC 类型，如表 8-4 所示。

**表 8-4：WCF 服务类型与 gRPC 等效类型的对比**

| WCF | gRPC |
| --- | --- |
| 请求/回复 | 一元 |
| 双工（带会话和客户端回调接口） | 服务端流式 |
| 全双工（带会话） | 双向流式 |
| 单向 | 无预期响应的一元 |

WCF 中没有与 gRPC 客户端流式等效的类型，因此对于 WCF 开发者来说，这是一个转向 gRPC 的好理由。

现在让我们看看`CountryService`作为WCF Web服务的样子。清单 8-1展示了直接在C#中为WCF实现的`CountryService`消息，作为`DataContract`，其中包含用作`FaultContract`的`ErrorContract`。

```csharp
using System;
using System.Runtime.Serialization;

namespace Contracts
{
    [DataContract]
    public class CountryReply
    {
        [DataMember]
        public int Id { get; set; }
        [DataMember]
        public string Name { get; set; }
        [DataMember]
        public string Description { get; set; }
        [DataMember]
        public byte[] Flag { get; set; }
        [DataMember]
        public DateTime CreateDate { get; set; }
        [DataMember]
        public DateTime UpdateDate { get; set; }
    }

    [DataContract]
    public class CountryIdRequest
    {
        [DataMember]
        public int Id { get; set; }
    }

    [DataContract]
    public class CountryUpdateRequest
    {
        [DataMember]
        public int Id { get; set; }
        [DataMember]
        public string Description { get; set; }
        [DataMember]
        public DateTime UpdateDate { get; set; }
    }

    [DataContract]
    public class CountryCreationRequest
    {
        [DataMember]
        public string Name { get; set; }
        [DataMember]
        public string Description { get; set; }
        [DataMember]
        public byte[] Flag { get; set; }
        [DataMember]
        public DateTime CreateDate { get; set; }
    }

    [DataContract]
    public class CountryCreationReply
    {
        [DataMember]
        public int Id { get; set; }
        [DataMember]
        public string Name { get; set; }
    }

    [DataContract]
    public class ErrorContract
    {
        [DataMember]
        public string CorrelationId { get; set; }
        [DataMember]
        public string Message { get; set; }
    }
}
```

## 清单 8-1
作为 `DataContract` 实现的 `CountryService` 消息，包括用于处理错误的 `ErrorContract`（作为 `FaultContract`）

`DataContract` 属性必须位于每个消息类之前，而 `DataMember` 必须修饰消息类的每个字段。`DataMember` 表示该字段是 `DataContract` 的一部分，并且是可序列化的。请注意，Protobuf语言没有类似的关键字。只需要 `message` 属性来声明一个字段为消息的一部分。然而，使用WCF时，无需像在Protobuf语言中那样为序列化对字段进行排序。

清单 8-2展示了使用 `ServicesContract` 和 `OperationContract` 属性定义的 `CountryService` 类。此示例包含一个类型为 `ErrorContract` 的 `FaultContract`，该类型是在发生错误时返回给客户端的 `FaultContract` 的类型。此示例是在WCF中实现的最简单方式。不需要流式处理。

```csharp
[ServiceContract]
public interface ICountryService
{
    [OperationContract]
    [FaultContract(typeof(ErrorContract))]
    Task<CountryReply> Get(CountryIdRequest request);

    [OperationContract(IsOneWay = true)]
    [FaultContract(typeof(ErrorContract))]
    Task Update(CountryUpdateRequest request);

    [OperationContract]
    [FaultContract(typeof(ErrorContract))]
    Task<List<CountryReply>> GetAll();

    [OperationContract(IsOneWay = true)]
    [FaultContract(typeof(ErrorContract))]
    Task Delete(List<CountryIdRequest> requestList);

    [OperationContract]
    [FaultContract(typeof(ErrorContract))]
    Task<List<CountryCreationReply>> Create(List<CountryCreationRequest> requestList);
}
```

## 清单 8-2
包含类型为 `ErrorContract` 的 `FaultContract` 的 WCF `CountryService` 定义

与gRPC不同，WCF不要求你在期望响应时发送空消息。使用WCF，添加 `IsOneWay = true` 就足以告知客户端服务器不会响应。此示例未使用WCF的任何流式处理功能，也不需要复杂的操作。但使用gRPC，可以实现流式处理，以便在客户端和服务器之间传递数据集合以获得更好的性能，本节的目标正是推广gRPC的流式处理功能。

查看服务的配置，我们在第7章中看到，使用选项配置gRPC很容易。而使用WCF，配置则很复杂。你必须在XML配置文件中配置服务。在此文件中，你在名为 `services` 的部分声明服务。你在 `behaviors` 部分定义行为，例如超时或错误详细信息。最后，你在 `bindings` 部分传输数据，例如使用压缩和绑定。

清单 8-3展示了 `CountryService` 的WCF配置。它将消息大小限制为6 MB，并启用了Brotli压缩。它还将请求执行时间限制为30秒。为了限制执行时间，配置通过自定义绑定授权元数据和错误传输。此方法允许使用HTTP协议传输压缩数据。

```
清单 8-3
CountryService 的 WCF 版本的服务端 XML 配置
```

在客户端，WCF也需要通过代码或像服务端那样的XML进行配置，配置需要定义服务URL，以及定义压缩提供程序所需的绑定，如清单8-4所示。

```
清单 8-4
CountryService 的 WCF 版本的客户端 XML 配置
```

如你所见，配置很繁重，我实在不喜欢。gRPC简化了配置。除了压缩和消息大小限制之外，你不需要迁移那部分。

对于标头，我之前向你展示了如何读取和写入 *Trailers*，其在WCF中的等价物是 `MessageHeader`。我还向你展示了可以使用 `IncomingMessageHeader` 类读取传入标头，并使用 `OutgoingMessageHeader` 类写入传出标头。清单 8-5展示了如何通过WCF的 `OperationContext` 类在服务端读取和写入标头中的 `correlationId`，类似于gRPC的 `ServerCallContext`。我还借此机会向你展示如何像我们使用 `CountryGrpcService` 类那样公开你的端点。

## 清单 8-5
在服务端读取和写入标头中的 correlationId，并使用 WCF 公开端点

```csharp
using System.Collections.Generic;
using System.ServiceModel;
using System.ServiceModel.Activation;
using System.ServiceModel.Channels;
using System.Threading.Tasks;
using Apress.Sample.WCF.v1;
namespace CountryService.Web.Services.V1
{
    [ServiceBehavior(InstanceContextMode = InstanceContextMode.PerCall)]
    [AspNetCompatibilityRequirements(RequirementsMode = AspNetCompatibilityRequirementsMode.Allowed)]
    public class CountryService : ICountryService
    {
        private CountryManagementService _countryManagementService;
        public InvoiceServices(CountryManagementService countryManagementService)
        {
            _countryManagementService = countryManagementService;
        }
        public async Task> GetAllAsync()
        {
            // 读取传入标头
            HttpRequestMessageProperty requestProperty = (HttpRequestMessageProperty)OperationContext.Current.IncomingMessageProperties[HttpRequestMessageProperty.Name];
            string correlationId = requestProperty.Headers["correlationId"];
            // 写入传出标头
            MessageHeader outGoingHeader = MessageHeader.CreateHeader("correlationId", "http://Microsoft.WCF.Documentation", correlationId);
            OperationContext.Current.OutgoingMessageHeaders.Add(outGoingHeader);
            return _countryManagementService.GetAllAsync();
        }
    }
}
```

你会注意到 WCF 有相当多的属性在 gRPC 中不存在。你不需要将它们迁移到 gRPC，例如 `ServiceBehavior` 和 `AspNetCompatibilityRequirements` 属性。其余部分保持不变，例如 `GetAllAsync()` 方法的主体和 `CountryManagementService` 服务的依赖注入。

在客户端，代码几乎相同。在 `OperationContextScope` 内，你可以通过与服务端相同的 `OperationContext` 对象读取标头，如清单 8-6 所示。

## 清单 8-6
通过 OperationContextScope 在客户端读写标头

```csharp
using System.Collections.Generic;
using System.ServiceModel;
using System.ServiceModel.Channels;
using System.Threading.Tasks;
using Apress.Sample.WCF.v1;
namespace TIO.Automation
{
    class Program
    {
        static async Task Main(string[] args)
        {
            using (CountryServiceClient service = new CountryServiceClient("customBinding_ICountryService"))
            {
                using (OperationContextScope scope = new OperationContextScope(service.InnerChannel))
                {
                    // 读取传入标头
                    HttpRequestMessageProperty requestProperty = (HttpRequestMessageProperty)OperationContext.Current.IncomingMessageProperties[HttpRequestMessageProperty.Name];
                    string correlationId = requestProperty.Headers["correlationId"];
                    // 写入传出标头
                    MessageHeader outGoingHeader = MessageHeader.CreateHeader("correlationId", "http://Microsoft.WCF.Documentation", correlationId);
                    OperationContext.Current.OutgoingMessageHeaders.Add(outGoingHeader);
                    IEnumerable listClient = await service.GetAllAsync();
                }
            }
        }
    }
}
```

如您所见，对于这一部分（标头），无需进行重大更改（仅读写类有所不同）。

迁移双工或全双工 WCF 服务并不复杂，但无法以相同方式使用 gRPC 实现。与 WCF 不同，如果您还记得上一章，gRPC 没有回调的概念。回调是在特定事件发生时由另一个函数执行的函数。流式传输无需任何回调即可工作，但让我们看看 `Create()`（一种双向流式传输服务）RPC 方法会是什么样子，该方法接受流式传输的 `CountryCreationRequest` 对象集合作为请求参数，并返回流式传输的 `CountryCreationReply` 对象集合。

清单 8-7 显示了客户端调用的 `CreateAsync()` 方法，服务器通过回调回复，通知客户端创建状态。`CreateAsync()` 的具体实现定义在服务器端，而 `ReplyAsync()` 回调方法的具体实现定义在客户端。此过程对于双工服务（服务器流式传输）是相同的。需要回调来通知客户端。

## 清单 8-7
在全双工服务上定义的 Create 函数的 WCF 版本

```csharp
using System.ServiceModel;
using System.Threading.Tasks;
using Apress.Sample.WCF.v1;
namespace TIO.WebServices.Services.Interfaces
{
    [ServiceContract(SessionMode = SessionMode.Required, CallbackContract = typeof(ICountryServiceCallback))]
    public interface ICountryService
    {
        [OperationContract(IsOneWay = true)]
        Task CreateAsync(CountryCreationRequest request);
    }
    [ServiceContract]
    public interface ICountryServiceCallback
    {
        [OperationContract(IsOneWay = true)]
        Task ReplyAsync(CountryCreationReply reply);
    }
}
```

# 使用 ASP.NET Core Razor Pages、托管服务和 gRPC 导入和显示数据

与 WCF 相比，gRPC 流式传输使代码更简单，我非常喜欢这一点。您需要理解，这里无需实现回调。您可以使用 `IServerStreamWriter` 和 `IAsyncStreamReader` 接口轻松地将 WCF 应用程序的服务器端和客户端部分迁移到 gRPC，正如我在第 5 章中向您展示的那样。

有关从 WCF 迁移到 gRPC 的更多指导，以下优秀的 GitHub 存储库提供了迁移到 gRPC 的 WCF 服务的完整代码示例：[`https://github.com/dotnet-architecture/grpc-for-wcf-developers`](https://github.com/dotnet-architecture/grpc-for-wcf-developers)。

还有一点：如果您是 WCF 开发人员，并且希望在不学习 Protobuf 语法的情况下学习 gRPC，那么有一个名为 `protobuf-net.Grpc` 的强大工具，它允许您从 WCF 的 `DataContract` 和 `ServiceContract` 创建 gRPC 服务。我个人不使用它，因为我喜欢 Protobuf。如果您感兴趣，可以阅读 `protobuf-net.Grpc` 网站上的教程：[`https://protobuf-net.github.io/protobuf-net.Grpc/`](https://protobuf-net.github.io/protobuf-net.Grpc/)。

## 总结

在这简短的一章中，我向您展示了 WCF 和 gRPC 之间的异同。您学习了如何从 WCF 的代码优先导向切换到 Protobuf 的架构优先导向，如何从 WCF 标头切换到尾部，如何摆脱繁重的 XML 配置，以及如何摒弃双工服务回调以使用 gRPC 流式传输服务。从那里开始，您将能够轻松迁移到 gRPC！现在您已准备好构建一个完整的 gRPC 应用程序，这正是下一章的目标！

您终于来到了将创建一个完整但简单的应用程序的章节。我将教您如何开发一个用于管理国家列表的 Web 界面。想象一个维基，例如一个维基国家，它将使用 ASP.NET Core Razor Pages 设计 Web 界面，一个在后台运行的托管服务，gRPC 作为允许您在数据库和 Web 界面之间操作数据的 API，SQL Server 用于存储数据，以及 Entity Framework Core 用于数据访问。在这些步骤中，我还将教您一些概念，例如如何正确分层（架构）应用程序。本章涵盖以下内容：

*   场景说明

*   创建并分层 ASP.NET Core gRPC 应用程序

*   设置 SQL Server 数据库并使用 Entity Framework Core 访问数据

*   编写业务逻辑并公开 Country gRPC 服务

*   创建并分层 ASP.NET Core Razor 应用程序

*   使用表单上传数据文件，并在 Razor Pages 上显示和管理数据

## 场景说明

为了帮助您充分理解我将在本章中展示的内容，我将描述实现我们目标的整体解决方案。我们将包含以下组件：

1. 一个使用 Razor Pages 的网页，用于从 JSON 文件上传我们维基中的国家列表。

2. 第二个使用 Razor Pages 的网页，用于显示国家列表并通过复选框删除它们。

3. 第三个用于更新国家描述的网页。

4. 一个后台任务（托管服务），允许您管理上传的 JSON 文件，以将国家数据填充到数据库中。此步骤至关重要，因为它确保在将国家信息存储到数据库时，网站不会阻塞。

5. 一个用于管理国家数据的 gRPC 服务。

6. 一个 Azure 上的 SQL Server 数据库，以及 Entity Framework Core，这是一种对象关系映射 (ORM) 工具，允许开发人员将 SQL 查询抽象为 LINQ 查询，并从代码创建数据库。

图 9-1 显示了解决方案架构。

![图 9-1](img/506572_1_En_9_Fig1_HTML.jpg)

图 9-1

国家维基架构图

不要被图的复杂性吓到！我们将逐步详细讲解应用程序开发的每一步，并且我会向您解释为什么我以这种方式为您提供此解决方案，相信您会喜欢的！

## 创建并分层构建 ASP.NET Core gRPC 应用程序

在本节中，我们将创建包含以下各层的国家（Country）gRPC 服务：

*   `CountryService.gRPC`

*   `CountryService.DAL`

*   `CountryService.BLL`

*   `CountryService.Domain`

第 2 章向你展示了如何从 ASP.NET Core gRPC 模板创建 gRPC 服务，但现在我想向你展示一种良好的编程实践：以分离代码职责的方式向解决方案中添加 C# 项目，这种方式将适用于我们在此设计的整个解决方案。

`CountryService.gRPC` 层是包含 gRPC 服务的 C# 项目。`CountryService.DAL` 项目将包含所有与数据访问相关的代码，通常被称为数据访问层 (DAL)。`CountryService.BLL` 层将包含所有业务服务，通常也被称为业务逻辑层 (BLL)。第四层名为 `CountryService.Domain`，将仅包含领域对象，即整个应用程序共享的所有类，无论其属于哪一层。该层还将包含所有抽象，例如接口，这些接口通过依赖注入有助于解耦各层。

这四个层构成了所谓的 N 层应用程序。除了包含抽象的领域层外，每个层（C# 项目）都可以彼此独立地重用。如果你熟悉领域驱动设计 (DDD) 架构概念，请注意，尽管我使用了“领域”概念，但我的代码示例不会实现 DDD；我通过分层应用程序来教你良好实践的方法更为直接。目前，这是使代码整洁的一个良好开端。然而，如果你想更深入地了解 DDD 架构，以下链接中的教程清晰地讲解了 DDD：[`https://dzone.com/articles/ddd-part-i-introduction`](https://dzone.com/articles/ddd-part-i-introduction)。

要创建并添加 DAL、BLL 和领域层，请在 Visual Studio 中右键单击解决方案名称（此处为 CountryService），然后选择“添加”并单击“新建项目”，如图 9-2 所示。

![图 9-2](img/506572_1_En_9_Fig2_HTML.jpg)

图 9-2

向解决方案添加新项目

如图 9-3 所示，使用下拉菜单筛选列表并找到“类库”模板。按照前面章节（例如第 2 章）的演示，使用该模板创建第一个项目（层），然后为其他应用程序层重复此操作。

![图 9-3](img/506572_1_En_9_Fig3_HTML.jpg)

图 9-3

筛选以显示“类库”模板

完成后，解决方案应如图 9-4 所示。

![图 9-4](img/506572_1_En_9_Fig4_HTML.jpg)

图 9-4

包含所有层的国家 gRPC 服务

最后，我们将定义各层之间的关系（依赖关系）。领域层位于层次结构的顶部（意味着所有其他层都依赖于它），其次是 DAL 和 BLL 层；它们彼此不依赖，因为领域层引用了各层的抽象。BLL 层只需要知道 DAL 层的抽象。最后，ASP.NET Core gRPC 应用程序层依赖于 DAL 和 BLL 层来配置后者的依赖注入。图 9-5 显示了依赖关系图。

![图 9-5](img/506572_1_En_9_Fig5_HTML.jpg)

图 9-5

国家 gRPC 服务依赖关系图

添加依赖关系只需几次点击即可完成。打开要添加依赖关系的项目的“依赖项”子菜单，然后选择“添加项目引用”并选择要添加为依赖项的项目，分别如图 9-6 和图 9-7 所示。

![图 9-7](img/506572_1_En_9_Fig7_HTML.jpg)

图 9-7

选择并向层添加依赖关系

![图 9-6](img/506572_1_En_9_Fig6_HTML.jpg)

图 9-6

从上下文菜单中选择“添加项目引用”选项

如果你已根据图 9-5 所示的依赖关系图正确引用了依赖关系，那么 `CountryService.gRPC` 的依赖关系树应如图 9-8 所示。

![图 9-8](img/506572_1_En_9_Fig8_HTML.jpg)

图 9-8

`CountryService.gRPC` 依赖关系树

现在解决方案已正确设置。下一步是设置 SQL Server 数据库，并使用 Entity Framework Core 实现数据访问层 (DAL)。

## 设置 SQL Server 数据库并使用 Entity Framework Core 访问数据

### 设置 SQL Server 数据库

让我们从使用著名的 Microsoft SQL Server 数据库为我们的应用程序构建基础开始。SQL Server 是一个基于结构化查询语言 (SQL) 的关系型数据库管理系统 (RDBMS)。SQL Server 支持管理用户发出的查询，通常通过应用程序进行，正如我们在此将要做的。然而，为了简化我们应用程序的开发，我们将使用对象关系映射器 (O/RM) Entity Framework Core，它将允许我们通过语言集成查询 (LINQ) 来抽象化 SQL 查询，因此你无需编写任何 SQL 查询。此处选择 Microsoft SQL Server 是很自然的，因为 .NET 与其有着天然且长期的亲和力，而且好处是，在安装 Visual Studio 的同时，你也会获得 SQL Server 的 Express 版本——这是一个用于开发目的的免费 SQL Server 版本。不过，尽管 Visual Studio 已经具备了查看 SQL Server 数据库的必要工具，但我建议你安装并使用 Microsoft SQL Server Management Studio (SSMS)。这个工具将允许你在之后做更多事情——查看和设计数据库，因为它在功能上非常完整。以下链接允许你查阅其完整文档并进行下载：[`https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15`](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms%253Fview%253Dsql-server-ver15)。

安装 SSMS 后，请使用以下服务器名称连接到 SQL Server Express 数据库：`(LocalDB)\MSSQLLocalDB`。图 9-9 显示了如何连接到 SQL Server Express 数据库。

![图 9-9](img/506572_1_En_9_Fig9_HTML.jpg)

图 9-9

连接到 SQL Server Express 数据库

我们稍后将回到 SQL Server Management Studio，待数据库创建完成之后。

### 使用 Entity Framework Core 访问数据

Entity Framework Core 允许你：

*   通过代码设计数据库

*   通过代码为数据库填充种子数据

*   使用 LINQ 查询查询数据库

我将引导你完成这些步骤。Entity Framework Core 的卓越之处在于其文档易于理解和使用，可用于开发你的应用程序，我相信你会和我一样欣赏这一点。

#### 通过代码设计数据库

要构建我们的数据库，首先需要设计其模型。图 9-10 展示了代表三个关联 SQL 表及其各自属性的模型。

![图 9-10](img/506572_1_En_9_Fig10_HTML.jpg)

图 9-10

国家服务数据库模型

以下列表描述了图 9-10 中展示的表：

*   `Countries`：包含所有国家的属性，包括名称、描述、首都、国歌名称、在数据库中的创建日期以及后续的更新日期。如 `FlagUri` 属性所示，我选择存储用于定位国旗图像的统一资源标识符（URI）[而非 URL]，而不是存储实际的国旗图像，以节省数据库空间。国旗照片存储在内容分发网络（CDN）中，这是一种仅提供静态项目（如图像）的服务器，旨在提升性能。

*   `Languages`：存储一个语言列表，用于参考目的。

*   `CountryLanguage`：存储特定国家/地区所使用的语言。有些国家/地区有几种官方语言或常用语言。在 SQL 中，此表是一个多对多关系表。

让我们在 C# 实体中设计这些表，这些实体用于生成 SQL 数据库，并在查询数据库时映射到生成的 SQL 表。代码清单 9-1 展示了 C# 实体模型。

```

### 代码清单 9-1

C# 实体模型

```csharp
namespace CountryService.DAL.Database.Entities;

public class Country
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public string FlagUri { get; set; }
    public string CapitalCity { get; set; }
    public string Anthem { get; set; }
    public DateTime CreateDate { get; set; }
    public DateTime? UpdateDate { get; set; }
    public ICollection<Language> Languages { get; set; }
}

public class Language
{
    public int Id { get; set; }
    public string Name { get; set; }
    public ICollection<Country> Countries { get; }
}

public class CountryLanguage
{
    public int CountryId { get; set; }
    public Country Country { get; set; }
    public int LanguageId { get; set; }
    public Language Language { get; set; }
}
```

要使用 `Entity Framework Core` 的所有功能，我们必须在 `CountryService.DAL` 项目中通过 Visual Studio 包管理器窗口下载以下 Nuget 包：

```cmd
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
Install-Package Microsoft.EntityFrameworkCore.Design
```

**注意**

需要在 `CountryService.gRPC` 项目中安装 `Microsoft.EntityFramework.Tools` 包，以便进行初始数据库创建和更新。

安装完这些包后，我们必须定义一个类（数据库上下文类），该类将 C# 实体描述为可被 SQL Server 数据库查询的实体，并描述要从这些实体生成的 SQL 模型。这些实体通常被称为“代理”类，在 `Entity Framework Core` 术语中称为 `DbSet`，是应用程序和数据库之间的一种接口。

我们将这个数据库上下文类命名为 `CountryContext`，并让它继承自 `Entity Framework` 基类 `DbContext`。多对多关系需要在名为 `OnModelCreating()` 的方法中进行一些配置。多对多关系相当棘手，因为在创建国家时，我们需要向多个表中插入数据。稍后我会展示这一点。要了解有关 `Entity Framework Core` 中多对多关系的更多信息，您可以阅读此处的教程：[`https://docs.microsoft.com/en-us/ef/core/modeling/relationships?tabs=fluent-api%2Cfluent-api-simple-key%2Csimple-key#indirect-many-to-many-relationships`](https://docs.microsoft.com/en-us/ef/core/modeling/relationships%253Ftabs%253Dfluent-api%25252Cfluent-api-simple-key%25252Csimple-key%2523indirect-many-to-many-relationships)。

### 代码清单 9-2

`CountryContext` 类

请注意，我将 `Microsoft.EntityFrameworkCore` `using` 语句放在了 `GlobalUsings.cs` 文件中。您可以在本节末尾的代码清单 9-8 中找到其内容。

**注意**

在本章的每一节中，我都会将 `using` 语句放在一个 `GlobalUsings.cs` 文件中，您可以在该节末尾查阅。每个 C# 项目都有一个 `GlobalUsings.cs` 文件。

```csharp
namespace CountryService.DAL.Database;

public class CountryContext : DbContext
{
    public CountryContext(DbContextOptions options) : base(options)
    {
    }

    protected override void OnConfiguring(DbContextOptionsBuilder opBuilder)
    {
        opBuilder.UseSqlServer(@"Data Source=(LocalDB)\MSSQLLocalDB;Initial Catalog=CountryService;");
    }

    public DbSet<Country> Countries { get; set; }
    public DbSet<Language> Languages { get; set; }
    public DbSet<CountryLanguage> CountryLanguages { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<CountryLanguage>()
            .HasKey(t => new { t.CountryId, t.LanguageId });

        modelBuilder.Entity<CountryLanguage>()
            .HasOne(cl => cl.Country)
            .WithMany(c => c.CountryLanguages)
            .HasForeignKey(cl => cl.CountryId);

        modelBuilder.Entity<CountryLanguage>()
            .HasOne(cl => cl.Language)
            .WithMany(c => c.CountryLanguages)
            .HasForeignKey(cl => cl.LanguageId);
    }
}
```

请注意，我在这里使用了 LocalDB 的连接字符串，如上一节所示。如果您使用的是远程 SQL Server 数据库，请将此连接字符串替换为远程服务器的连接字符串。

`OnConfiguring()` 方法允许您设置 SQL Server 连接字符串，以便在本地开发机器上根据实体模型创建数据库。要执行此操作，请打开包管理器控制台窗口（从 Visual Studio 顶部屏幕的“视图”面板中选择），选择 `CountryService.DAL` 项目，然后键入命令 `Add-Migration Initial`，如图 9-11 所示。

![](img/506572_1_En_9_Fig11_HTML.jpg)

图 9-11

数据库初始创建

如果操作成功，控制台将输出 `Build succeed`，并且 Visual Studio 将在名为 `Migrations` 的文件夹中打开用于创建数据库的 C# 脚本，该脚本后缀为 `_Initial.cs`，如图 9-12 所示。

![](img/506572_1_En_9_Fig12_HTML.jpg)

图 9-12

数据库初始创建文件

`CountryContextModelSnapshot.cs` 文件是当前 `CountryServiceContext` 类的快照，用于备份目的。

最后一步是在 SQL Server 上根据该文件创建数据库。以下命令可实现此目的：`Update-Database`。图 9-13 显示操作成功，并且输出提到了已应用的初始创建文件。

![](img/506572_1_En_9_Fig13_HTML.jpg)

图 9-13

已应用的初始迁移文件

通过 SQL Server Management Studio 查看数据库，如图 9-14 所示，我们现在可以欣赏自己的杰作了。我们使用一些 C# 代码和命令创建了一个 SQL 数据库。这展示了 Entity Framework Core 的简洁性，也正是我钟爱它的原因！请注意图 9-14 中，Entity Framework Core 创建了一个名为 `_EFMigrationsHistory` 的表，该表用于记录架构变更的历史。这对于后续的数据库模型更新是必需的。

![](img/506572_1_En_9_Fig14_HTML.png)

图 9-14

已创建的 `CountryService` 数据库

如果你觉得 Entity Framework Core 像是在施展魔法，这是很正常的反应。它实现了许多约定，使得只需极少的代码就能推断出大量信息，例如，无需显式定义主键和外键（例如，两个表之间同名字段会自动关联）。我不会在此介绍所有约定。不过，如果你想了解更多，可以查阅以下博客：[`https://www.learnentityframeworkcore.com/conventions`](https://www.learnentityframeworkcore.com/conventions)。

### 通过代码为数据库填充种子数据

`CountryService` 数据库的数据将从一个包含所有国家数据的文件中读取。但该国家数据文件不包含语言名称，只包含其 ID。因此，我们需要专门向 `Languages` 表中填充语言参考数据（语言名称）。这样，我们就能识别出每个 ID 对应的具体语言。这看起来有些别扭，但这种情况非常常见：从一个不包含关键数据的数据源中获取某个特定事物的 ID，然后再去识别该 ID 所指代的内容。在我们的示例中，我们将再次使用 Entity Framework Core 通过代码填充 `Languages` 表，你会发现这既方便又简单。

让我们回到 `CountryContext` 类，并在 `OnModelCreating()` 方法中为 `Languages` 表添加初始数据，如代码清单 9-3 所示。

```csharp
namespace CountryService.DAL.Database;

public class CountryContext : DbContext
{
    public CountryContext(DbContextOptions options) : base(options)
    {
    }

    protected override void OnConfiguring(DbContextOptionsBuilder opBuilder)
    {
        opBuilder.UseSqlServer(@"Data Source=(LocalDB)\MSSQLLocalDB;Initial Catalog=CountryService;");
    }

    public DbSet<Country> Countries { get; set; }
    public DbSet<Language> Languages { get; set; }
    public DbSet<CountryLanguage> CountryLanguages { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<CountryLanguage>()
            .HasKey(t => new { t.CountryId, t.LanguageId });

        modelBuilder.Entity<CountryLanguage>()
            .HasOne(cl => cl.Country)
            .WithMany(c => c.CountryLanguages)
            .HasForeignKey(cl => cl.CountryId);

        modelBuilder.Entity<CountryLanguage>()
            .HasOne(cl => cl.Language)
            .WithMany(c => c.CountryLanguages)
            .HasForeignKey(cl => cl.LanguageId);

        modelBuilder.Entity<Language>()
            .HasData(
                new Language { Id = 1, Name = "English" },
                new Language { Id = 2, Name = "French" },
                new Language { Id = 3, Name = "Spanish" }
            );
    }
}
```

代码清单 9-3

通过代码为 `Languages` SQL 表填充种子数据

接下来，我们需要使用之前创建数据库时用过的命令来创建一个新的迁移，但这次，我们将为迁移命名以使其更清晰：`Add-Migration SeedInitialData`。

这与上一节中的操作相同；会创建一个以 `_SeedInitialData` 为后缀的文件，现在我们需要像之前使用 `Update-Database` 命令那样，将其应用到数据库。

查询数据库后，我们应该会看到 `Languages` 表已被填充，如图 9-15 所示。

![](img/506572_1_En_9_Fig15_HTML.jpg)

图 9-15

已填充数据的 `Languages` 表

### 使用 LINQ 查询数据库

我们已经创建了数据库并填充了参考数据。现在，我们需要使用 LINQ 进行查询，以执行以下 CRUD 操作：

*   创建国家
*   更新国家
*   删除国家
*   检索单个国家
*   检索所有国家

在 `CountryService.DAL` 项目中，让我们创建一个名为 Repositories 的文件夹，该文件夹将仅包含数据访问层的具体实现。在那里，我们将创建一个名为 `CountryRepository` 的类，它将使用 `CountryContext` 类。我建议你从 `CountryRepository` 类将在 `CountryService.Domain` 层中实现的接口开始。这样，你将养成在实现之前定义契约的习惯。因为最佳实践是从存储库返回领域对象，所以我们需要为我们的契约（`CountryRepository` 接口）创建这些领域对象。提醒一下，领域对象不一定与映射到数据库表的实体完全相同。领域对象与数据访问层的实体会有细微差别，它们通常被称为数据传输对象 (DTO)。在我们的示例中，我们只有一个领域对象 `CountryModel`，它将包含定义一个国家所需的所有信息。这就是从一个或多个原始实体创建领域对象是良好实践的原因。别担心，很快就会变得更清晰！

在 `Models` 文件夹中，创建 `CountryModel` 类，如代码清单 9-4 所示。

```csharp
namespace CountryService.Domain.Models;

public record class CountryModel
{
    public int Id { get; init; }
    public string Name { get; init; }
    public string Description { get; init; }
    public string FlagUri { get; init; }
    public string CapitalCity { get; init; }
    public string Anthem { get; init; }
```

### 代码清单 9-4 CountryModel 领域对象

```csharp
public IEnumerable<string> Languages { get; init; }
}
```

如你所见，我使用的是 `record class` 而不是常规 `class`。我希望它保持不可变且为引用类型；否则，我们本可以使用 `record struct`。这是它与数据访问层 `Country` 实体的第一个区别，第二个区别是，在我们的业务逻辑中，我们不需要任何日期，也不需要将这些日期发送给客户端。最后，我们不需要在领域对象中保留语言 ID。保留语言名称（`List<string> Languages`）就足够了。

### 代码清单 9-5 CreateCountryModel 领域对象

`代码清单 9-5` 展示了 `CreateCountryModel` 类，我们稍后将用它来创建一个国家。我在这里构建它，是因为我需要知道它的类型来定义 `CountryRepository` 接口。

```csharp
namespace CountryService.Domain.Models;

public record class CreateCountryModel
{
    public string Name { get; set; }
    public string Description { get; set; }
    public string FlagUri { get; set; }
    public string CapitalCity { get; set; }
    public string Anthem { get; set; }
    public DateTime CreatedDate { get; set; }
    public IEnumerable<string> Languages { get; set; }
}
```

### 代码清单 9-6 UpdateCountryModel 领域对象

`代码清单 9-6` 展示了 `UpdateCountryModel` 类，它将在稍后使用，但出于与 `CreateCountryModel` 相同的原因，现在需要定义它。

```csharp
namespace CountryService.Domain.Models;

public record class UpdateCountryModel
{
    public int Id { get; set; }
    public string Description { get; set; }
    public DateTime UpdateDate { get; set; }
}
```

### 代码清单 9-7 ICountryRepository 接口

现在是时候创建定义 `Country` 存储库的契约了。`代码清单 9-7` 展示了 `ICountryRepository` 接口。

```csharp
namespace CountryService.Domain.Repositories;

public interface ICountryRepository
{
    Task<int> CreateAsync(CreateCountryModel countryToCreate);
    Task UpdateAsync(UpdateCountryModel countryToUpdate);
    Task DeleteAsync(int id);
    Task<CountryModel> GetAsync(int id);
    Task<IEnumerable<CountryModel>> GetAllAsync();
}
```

在大多数情况下，数据访问是在外部资源上完成的，最佳实践是让这些访问异步执行（`Task`），因为我们要防止当同一资源响应缓慢时线程被阻塞。

如果你正确遵循了之前的说明，你的 `CountryService.Domain` 项目中应该包含与图 9-16 相同的元素。

![](img/506572_1_En_9_Fig16_HTML.jpg)

**图 9-16** `CountryService.Domain` 层及其内容

正确遵循说明后，`GlobalUsings.cs` 文件应如 `代码清单 9-8` 所示。

### 代码清单 9-8 CountryService.Domain 的 GlobalUsings.cs 文件

```csharp
global using CountryService.Domain.Models;
```

现在，我们可以使用 LINQ 创建 `CountryRepository` 类的具体实现，如 `代码清单 9-9` 所示。

### 代码清单 9-9 CountryRepository 的具体实现

```csharp
namespace CountryService.DAL.Repositories;

public class CountryRepository : ICountryRepository
{
    private CountryContext _countryContext { get; set; }

    public CountryRepository(CountryContext countryContext)
    {
        _countryContext = countryContext;
    }

    public async Task<int> CreateAsync(CreateCountryModel countryToCreate)
    {
        var country = new Country
        {
            Name = countryToCreate.Name,
            Description = countryToCreate.Description,
            CapitalCity = countryToCreate.CapitalCity,
            Anthem = countryToCreate.Anthem,
            FlagUri = countryToCreate.FlagUri,
            CreateDate = countryToCreate.CreatedDate,
            CountryLanguages = countryToCreate.Languages.Select(x => new CountryLanguage { LanguageId = x }).ToList()
        };
        await _countryContext.Countries.AddAsync(country);
        await _countryContext.SaveChangesAsync();
        return country.Id;
    }

    public async Task UpdateAsync(UpdateCountryModel countryToUpdate)
    {
        var country = new Country
        {
            Id = countryToUpdate.Id,
            Description = countryToUpdate.Description,
            UpdateDate = countryToUpdate.UpdateDate
        };
        _countryContext.Entry(country).Property(p => p.Description).IsModified = true;
        _countryContext.Entry(country).Property(p => p.UpdateDate).IsModified = true;
        return await _countryContext.SaveChangesAsync();
    }

    public async Task DeleteAsync(int id)
    {
        var country = new Country
        {
            Id = id
        };
        _countryContext.Entry(country).State = EntityState.Deleted;
        return await _countryContext.SaveChangesAsync();
    }

    public async Task<CountryModel> GetAsync(int id) =>
        await _countryContext.Countries
            .AsNoTracking()
            .ToDomain()
            .FirstOrDefaultAsync(x => x.Id == id);

    public async Task<IEnumerable<CountryModel>> GetAllAsync() =>
        await _countryContext.Countries
            .AsNoTracking()
            .ToDomain()
            .ToListAsync();
}
```

接下来，我们对上述代码进行解释。

`CreateAsync()` 方法相当简单。它涉及领域对象 `CreateCountryModel` 与 `Country` 实体之间的映射。然而，得益于 Entity Framework Core 的魔力，你可以看到添加 `CountryLanguage` 元素（即建立国家与语言的关联）是以最简单的方式完成的。在此步骤中，我只需要设置 `LanguageId` 属性，因为我不知道 `CountryId` 的值。当 `Country` 实体在数据库中创建时，Entity Framework Core 会自动设置 `CountryId`。很神奇，不是吗？然后我调用了 `AddAsync()` 方法，该方法被添加到 Entity Framework Core 上下文中，并通过 `SaveChangesAsync()` 方法实现与数据库的同步。返回值是 `CountryId`。

`UpdateAsync()` 方法有点特殊。在这里，我需要实例化一个带有 Id 的 `Country` 实体。这是为了标识需要更新的国家以及要更新的属性：`Description` 和 `UpdateDate`。为了告诉 Entity Framework Core 这些字段需要更新，我在调用 `SaveChangesAsync()` 方法之前使用了 `Property(p => p.{PropertyToUpdate}).IsModified = true` 方法。返回值是 SQL 受影响的行数*。

`DeleteAsync()` 方法的原理类似，但不是更新某些属性，而是通过以下指令从 Entity Framework Core 上下文中删除整个实体：`{EntityToDelete}.State = EntityState.Deleted`。`SaveChangesAsync()` 再次负责将指令发送到数据库。返回值是 SQL 受影响的行数。

`GetAsync()` 和 `GetAllAsync()` 非常相似。第一个方法使用 `FirstOrDefault()` LINQ 方法返回单个 `CountryModel` 对象，第二个方法使用 `ToListAsync()` LINQ 方法返回 `CountryModel` 对象的集合。我对这两个方法都应用了 `AsNoTracking()` 方法，该方法用于告诉 Entity Framework Core 不需要跟踪请求的实体，从而节省性能，因为我们要将其返回给客户端。在同一个 HTTP 请求中，它不会被进一步更新。如果你想了解更多关于 `跟踪` 的信息，可以阅读以下教程：[`https://docs.microsoft.com/en-us/ef/core/change-tracking/`](https://docs.microsoft.com/en-us/ef/core/change-tracking/)。我还应用了一个自定义扩展方法 `ToDomain()`，以避免重复从 `Country` 实体到 `CountryModel` 领域对象的映射操作。代码清单 9-10 展示了 `CountryLanguageMapper` 类。

```csharp
namespace CountryService.DAL.Mappers;

public static class CountryLanguageMapper

{

    public static IQueryable ToDomain(this IQueryable countries) =>

        countries.Select(x => new CountryModel

        {

            Id = x.Id,

            Name = x.Name,

            Description = x.Description,

            CapitalCity = x.CapitalCity,

            Anthem = x.Anthem,

            FlagUri = x.FlagUri,

            Languages = x.CountryLanguages.Select(y => y.Language.Name)

        });

}
```
代码清单 9-10 CountryLanguageMapper 类

就是这样！我们的仓库已经准备就绪，并按照最佳实践实现了。得益于 Entity Framework Core，这变得很容易。接下来，我们将继续开发服务层和 ASP.NET Core gRPC 层。如果你正确遵循了所有步骤（我相信你做到了），`CountryService.DAL` 项目应该如图 9-17 所示。

![img/506572_1_En_9_Fig17_HTML.jpg](img/506572_1_En_9_Fig17_HTML.jpg)
图 9-17 `CountryService.DAL` 项目及其内容

`GlobalUsings.cs` 文件应如代码清单 9-11 所示。

```csharp
global using Microsoft.EntityFrameworkCore;

global using CountryService.Domain.Repositories;

global using CountryService.DAL.Mappers;

global using CountryService.DAL.Database;

global using CountryService.Domain.Models;

global using CountryService.DAL.Database.Entities;
```
代码清单 9-11 CountryService.DAL 的 GlobalUsings.cs 文件

## 编写业务逻辑并公开 Country gRPC 微服务

我们的 Country gRPC 服务已经进展顺利。在编写 ASP.NET Core gRPC 层之前，我们将在服务层（更确切地说，是在 `CountryService.BLL` 项目中）编写应用程序的业务逻辑。

### 将业务逻辑写入 CountryService.BLL 层

现在，让我们进入服务层编写 `CountryServices` 类。该服务将通过已定义领域中的对象公开 CRUD 操作。除了这些 CRUD 操作之外，此处需要实现的特定业务逻辑正是这一层存在的原因：它在向客户端公开的 ASP.NET Core 层与从数据源接收的原始数据之间提供中介。通过其 `ICountryRepository` 接口以依赖注入方式使用 `CountryRepository`，我们能够在服务层抽象对数据的访问，从而获得更大的灵活性。例如，在实现单元测试时，服务层不会感知到 Entity Framework Core 的存在（也不需要它），测试也会更加直接。具体来说，在我们的服务层中，我们可以添加逻辑来处理 `DeleteAsync()` 和 `UpdateAsync()` 操作返回的整数；请记住，这些是 SQL 影响的行数，客户端不需要知道影响了多少行，而只需要知道这些操作是成功（影响行数 > 0）还是失败（影响行数 <= 0）。因此，要理解服务层对于某些操作会返回一个布尔值，该值将用于在 ASP.NET Core gRPC 层中设置 gRPC 状态。很简单，不是吗？清单 9-12 显示了 `CountryService.Domain` 层中 `ICountryServices` 协定的定义。

```csharp
namespace CountryService.Domain.Services;

public interface ICountryServices

{

    Task CreateAsync(CreateCountryModel countryToCreate);

    Task UpdateAsync(UpdateCountryModel countryToUpdate);

    Task DeleteAsync(int id);

    Task GetAsync(int id);

    Task> GetAllAsync();

}
```
清单 9-12 ICountryServices 接口定义

清单 9-13 显示了 `CountryServices` 类的具体实现。

```csharp
namespace CountryService.BLL.Services;

public class CountryServices : ICountryServices

{

    private readonly ICountryRepository _countryRepository;

    public CountryServices(ICountryRepository countryRepository)

    {

        _countryRepository = countryRepository;

    }

    public async Task CreateAsync(CreateCountryModel countryToCreate) =>

        await _countryRepository.CreateAsync(countryToCreate);

    public async Task UpdateAsync(UpdateCountryModel countryToUpdate) =>
```

进入 `/path.to/xxx` 目录，找到 `xxx.json`。

在表达式 `cvar = avar + bvar` 中，加法运算符（`+`）将 `avar` 与 `bvar` 相加，得到它们的和 `cvar`

在 `List.of(arg0, arg1, arg2)` 中，`List` 接口的工厂方法 `of()` 接受一系列的元素，返回包含它们的只读列表。

之后我们这样调用 `cmd` 命令：`cmd arg0 arg1 arg2`。

```
if (condVar > someVal) {console.log("xxx")}
```

清单 9-13

CountryServices 具体实现

我在这里希望保持逻辑简单，以展示将业务逻辑封装在单独层中的原则，但如果你愿意，例如，你可以使用 `ILogger` 接口添加日志记录，或使用 `IMemoryCache` 接口添加缓存。如果你对缓存的更多信息感兴趣，可以阅读以下教程：[https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory?view=aspnetcore-6.0](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory%253Fview%253Daspnetcore-6.0)。

此时，你的 `CountryService.BLL` 项目应如图 9-18 所示。

![](img/506572_1_En_9_Fig18_HTML.jpg)

图 9-18

`CountryService.BLL` 及其内容

`GlobalUsings.cs` 文件应如清单 9-14 所示。

```
global using CountryService.Domain.Models;
global using CountryService.Domain.Services;
global using CountryService.Domain.Repositories;
```

清单 9-14

CountryService.BLL 的 `GlobalUsings.cs` 文件

## 编写 Country gRPC 服务

现在我们可以编写 ASP.NET Core gRPC 层了。首先，让我们获取 `country.proto` 文件并使其适应我们的新需求。例如，我添加了 `Anthem`、`CapitalCity`，并更改了 `FlagUri`，使其不再是字节数组，而是一个 URL。我将从 proto 文件中移除所有日期。服务本身可以管理它们，它们不需要在有效负载中发送。我还重命名了 `package` 和 `csharp_namespace` 指令。让我们从服务的版本 1 开始，将此 proto 文件添加到 `Protos` 目录的 `v1` 子目录中。

为了便于讨论，我假设你仍然记得如何执行我在前几章教你的基本步骤，例如在 `csproj` 文件中添加 Protobuf 文件、生成 gRPC 存根、配置依赖注入、管理 gRPC 服务中的错误等，因此我将不再赘述。

清单 9-15 显示了调整后的 `country.proto` 文件。

```protobuf
syntax = "proto3";
option csharp_namespace = "CountryService.gRPC.v1";
package CountryService.v1;

import "google/protobuf/empty.proto";
import "google/protobuf/timestamp.proto";

service CountryService {
  rpc GetAll(google.protobuf.Empty) returns (stream CountryReply) {}
  rpc Get(CountryIdRequest) returns (CountryReply) {}
  rpc Update(CountryUpdateRequest) returns (google.protobuf.Empty) {}
  rpc Delete(CountryIdRequest) returns (google.protobuf.Empty) {}
  rpc Create(stream CountryCreationRequest) returns (stream CountryCreationReply) {}
}

message CountryReply {
  int32 Id = 1;
  string Name = 2;
  string Description = 3;
  string FlagUri = 4;
  string Anthem = 5;
  string CapitalCity = 6;
  repeated string Languages = 7;
}

message CountryIdRequest {
  int32 Id = 1;
}

message CountryUpdateRequest {
  int32 Id = 1;
  string Description = 2;
}

message CountryCreationRequest {
  string Name = 1;
  string Description = 2;
  string FlagUri = 3;
  string Anthem = 4;
  string CapitalCity = 5;
  repeated int32 Languages = 7;
}

message CountryCreationReply {
  int32 Id = 1;
  string Name = 2;
}
```

清单 9-15

`country.proto` 文件

清单 9-16 显示了 `CountryGrpcService` 类的实现。此类依赖于 `CountryReplyMapper` 静态类，该类将在本清单之后进行描述。

# 已实现的 gRPC 服务 (CountryGrpcService 类)

```
namespace CountryService.gRPC.Services;
public class CountryGrpcService : CountryServiceBase
{
    private readonly ICountryServices _countryService;
    public CountryGrpcService(ICountryServices countryService)
    {
        _countryService = countryService;
    }
    public override async Task GetAll(Empty request, IServerStreamWriter responseStream, ServerCallContext context)
    {
        var lst = await _countryService.GetAllAsync();
        foreach (var country in lst)
        {
            await responseStream.WriteAsync(country.ToReply()); // CountryReplyMapper 静态类
        }
        await Task.CompletedTask;
    }
    public override async Task Get(CountryIdRequest request, ServerCallContext context)
    {
        var country = await _countryService.GetAsync(request.Id);
        if (country == null)
            throw new RpcException(new Status(StatusCode.NotFound, $"未找到 ID 为 {request.Id} 的国家"));
        return (await _countryService.GetAsync(request.Id)).ToReply(); // CountryReplyMapper 静态类
    }
    public override async Task Update(CountryUpdateRequest request, ServerCallContext context)
    {
        var updateSucceed = await _countryService.UpdateAsync(new UpdateCountryModel {
            Id = request.Id,
            Description = request.Description,
            UpdateDate = DateTime.UtcNow
        });
        if (!updateSucceed)
            throw new RpcException(new Status(StatusCode.NotFound, $"ID 为 {request.Id} 的国家未能更新，可能已被删除"));
        return new Empty();
    }
    public override async Task Delete(CountryUpdateRequest request, ServerCallContext context)
    {
        var deleteSucceed = await _countryService.DeleteAsync(request.Id);
        if (!deleteSucceed)
            throw new RpcException(new Status(StatusCode.NotFound, $"ID 为 {request.Id} 的国家未能更新，可能已被删除"));
        return new Empty();
    }
    public override async Task Create(IAsyncStreamReader requestStream, IServerStreamWriter responseStream, ServerCallContext context)
    {
        await foreach (var countryToCreate in requestStream.ReadAllAsync())
        {
            var createdCountryId = await _countryService.CreateAsync(new CreateCountryModel
            {
                Name = countryToCreate.Name,
                Description = countryToCreate.Description,
                Anthem = countryToCreate.Anthem,
                CapitalCity = countryToCreate.CapitalCity,
                FlagUri = countryToCreate.FlagUri,
                Languages = countryToCreate.Languages
            });
            await responseStream.WriteAsync(new CountryCreationReply {
                Id = createdCountryId,
                Name = countryToCreate.Name,
            });
        };
        await Task.CompletedTask;
    }
}
```
清单 9-16 已实现的 gRPC 服务 (`CountryGrpcService` 类)

为了避免 `Get()` 和 `GetAll()` 方法中的重复代码，我创建了一个映射器，将 `CountryModel` 类型映射到 `CountryReply` 类型，如清单 9-17 所示。

```
namespace CountryService.gRPC.Mappers;
public static class CountryReplyMapper
{
    public static CountryReply ToReply(this CountryModel country)
    {
        if (country is null)
            return null;
        var countryReply = new CountryReply
        {
            Id = country.Id,
            Name = country.Name,
            Description = country.Description,
            Anthem = country.Anthem,
            CapitalCity = country.CapitalCity,
            FlagUri = country.FlagUri
        };
        countryReply.Languages.AddRange(country.Languages);
        return countryReply;
    }
}
```
清单 9-17 `CountryReplyMapper` 静态类

如果你想知道为什么我在设置整个对象后才设置 `Languages` 属性，那是因为不幸的是，`Repeated<T>` 属性是只读的。填充此类属性的唯一方法是使用 `IEnumerable<T> Add()` 或 `AddRange()` 方法向其中添加项。

我们不会在应用程序中使用硬编码的 SQL 连接字符串，而是将其放在 `appsettings.json` 文件中，这是最佳实践，如下所示：

```
"ConnectionStrings": {
    "CountryService":  "Server=(LocalDB)\\MSSQLLocalDB;Database=CountryService;Integrated Security=True; MultipleActiveResultSets=True"
}
```

然后，要在 `Program.cs` 文件中获取连接字符串，请使用以下代码行：

```
builder.Configuration.GetConnectionString("CountryService");
```

在 `appsettings.json` 文件中配置好 SQL Server 连接字符串、完成服务注册以运行应用程序、添加压缩、gRPC 反射、异常拦截器（在第 5 章中介绍）以及用于展示 Protobuf 版本的 REST 端点（第 6 章）之后，`Program.cs` 文件应如清单 9-18 所示。

# 最终的 Program.cs 文件实现

```csharp
var builder = WebApplication.CreateBuilder(args);
// 向容器添加服务。
builder.Services.AddGrpc(options => {
options.EnableDetailedErrors = true;
options.IgnoreUnknownServices = true;
options.MaxReceiveMessageSize = 6291456; // 6 MB
options.MaxSendMessageSize = 6291456; // 6 MB
options.CompressionProviders = new List
{
new BrotliCompressionProvider() // br
};
options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
options.ResponseCompressionLevel = CompressionLevel.Optimal; // 如果未在提供程序上设置，则使用此压缩级别
options.Interceptors.Add(); // 注册自定义 ExceptionInterceptor 拦截器
});
builder.Services.AddGrpcReflection();
builder.Services.AddScoped();
builder.Services.AddScoped();
builder.Services.AddSingleton();
builder.Services.AddDbContext(options => options.UseSqlServer(builder.Configuration.GetConnectionString("CountryService")));
var app = builder.Build();
app.MapGrpcReflectionService();
app.MapGrpcService();
app.MapGet("/protos", (ProtoService protoService) =>
{
return Results.Ok(protoService.GetAll());
});
app.MapGet("/protos/v{version:int}/{protoName}", (ProtoService, int version, string protoName) =>
{
var filePath = protoService.Get(version, protoName);
if (filePath != null)
return Results.File(filePath);
return Results.NotFound();
});
app.MapGet("/protos/v{version:int}/{protoName}/view", async (ProtoService protoService, int version, string protoName) =>
{
var text = await protoService.ViewAsync(version, protoName);
if (!string.IsNullOrEmpty(text))
return Results.Text(text);
return Results.NotFound();
});
// 运行应用程序
app.Run();
```

清单 9-18

![图 9-19](img/506572_1_En_9_Fig19_HTML.jpg)

图 9-19 展示了添加了迄今为止讨论的所有内容后的`CountryService.gRPC`项目。

`CountryService.gRPC`项目的`GlobalUsings.cs`文件应如清单 9-19 所示。

```csharp
global using System.IO;
global using System.IO.Compression;
global using Google.Protobuf.WellKnownTypes;
global using Grpc.Core;
global using Grpc.Core.Interceptors;
global using Grpc.Net.Compression;
global using Microsoft.Data.SqlClient;
global using Microsoft.EntityFrameworkCore;
global using CountryService.DAL.Database;
global using CountryService.DAL.Repositories;
global using CountryService.Domain.Repositories;
global using CountryService.gRPC.Services;
global using CountryService.BLL.Services;
global using CountryService.Domain.Models;
global using CountryService.gRPC.Interceptors.Helpers;
global using CountryService.gRPC.v1;
global using CountryService.gRPC.Mappers;
global using CountryService.Domain.Services;
global using CountryService.gRPC.Compression;
global using CountryService.gRPC.Interceptors;
global using static CountryService.gRPC.v1.CountryService;
```

清单 9-19
`CountryService.gRPC`的`GlobalUsings.cs`文件

## 创建并分层 ASP.NET Core Razor 应用程序

现在我们的 gRPC 服务已经完成，我们将创建 Web 应用程序，允许我们在应用程序中下载初始国家文件，然后显示这些国家以进行更新和删除。让我们从创建 ASP.NET Core Razor Pages 应用的骨架开始。

### 创建应用程序骨架

首先，让我们来组织解决方案。我们将在同一个 Visual Studio 解决方案中创建一个新的 Web 应用程序。我建议创建两个解决方案文件夹，一个用于存放所有与 gRPC 相关的内容，另一个用于存放所有与 Web 应用程序相关的内容。图 9-20 展示了容纳所有 gRPC 代码的`gRPC`解决方案文件夹，以及为 Country Wiki Web 应用程序准备的`Web`解决方案文件夹。

![图 9-20](img/506572_1_En_9_Fig20_HTML.jpg)

图 9-20
`gRPC`和`Web`文件夹

在创建了 ASP.NET Core Razor Pages 应用程序，并像 gRPC 应用程序那样添加了各层之后，解决方案应如图 9-21 所示。

![图 9-21](img/506572_1_En_9_Fig21_HTML.jpg)

图 9-21
`Country Wiki` Web 应用程序

此时，我将在`CountryWiki.DAL`层中生成 gRPC 存根（客户端相关代码），因为我的目标是将 gRPC 作为一种数据访问技术隔离到该层中，就像我在 gRPC 应用程序中对 Entity Framework Core 所做的那样。

### 定义契约和领域对象

正如我们对 ASP.NET Core gRPC 项目所做的那样，我们将定义作为数据访问层和服务层之间接口的契约，以及作为服务层和 Razor Pages 之间接口的契约。

让我们从定义与`CountryWiki.DAL`层交互的契约开始。清单 9-20、9-21、9-22 和 9-23 分别展示了`CountryModel`（从数据访问层获取的国家/地区的投影，即 DTO）、`CreateCountryModel`（需要发送到数据访问层以与数据源同步的国家/地区定义）、`CreatedCountryModel`（数据源上已创建国家/地区的投影，仅包含国家/地区名称及其 ID）以及`UpdateCountryModel`（表示数据访问层要更新的国家/地区元数据）。

```csharp
namespace CountryWiki.Domain.Models;

public record class UpdateCountryModel
{
    public int Id { get; init; }
    public string Description { get; init; }
}
```

清单 9-23
`UpdateCountryModel`记录类定义

# 领域层定义

## 记录类定义

`CreatedCountryModel` 记录类定义（清单 9-22）如下：

```csharp
namespace CountryWiki.Domain.Models;

public record class CreatedCountryModel
{
    public int Id { get; init; }
    public string Name { get; init; }
}
```

`CreateCountryModel` 记录类定义（清单 9-21）如下：

```csharp
namespace CountryWiki.Domain.Models;

public record class CreateCountryModel
{
    public string Name { get; init; }
    public string Description { get; init; }
    public string FlagUri { get; init; }
    public string CapitalCity { get; init; }
    public string Anthem { get; init; }
    public IEnumerable<string> Languages { get; init; }
}
```

`CountryModel` 记录类定义（清单 9-20）如下：

```csharp
namespace CountryWiki.Domain.Models;

public record class CountryModel
{
    public int Id { get; init; }
    public string Name { get; init; }
    public string Description { get; init; }
    public string FlagUri { get; init; }
    public string CapitalCity { get; init; }
    public string Anthem { get; init; }
    public IEnumerable<string> Languages { get; init; }
}
```

## 仓储接口定义

数据访问层（`ICountryRepository`）的定义（清单 9-24）如下：

```csharp
namespace CountryWiki.Domain.Repositories;

public interface ICountryRepository
{
    IAsyncEnumerable<CreatedCountryModel> CreateAsync(IEnumerable<CreateCountryModel> countryToCreate);
    Task UpdateAsync(UpdateCountryModel countryToUpdate);
    Task DeleteAsync(int id);
    Task<CountryModel> GetAsync(int id);
    IAsyncEnumerable<CountryModel> GetAllAsync();
}
```

## 设计决策说明

我选择为 `CreateAsync()` 和 `GetAllAsync()` 方法公开 `IAsyncEnumerable<T>` 而不是 `IEnumerable<T>`，以便利用 gRPC 提供的流式传输功能进入我的业务逻辑层（保留流式传输功能）。稍后我将演示 `IAsyncEnumerable` 集合类型的好处。

请注意，`CreateAllAsync()` 方法的输入参数是 `IEnumerable<CreateCountryModel>`，我倾向于在此处保留同步的 `Enumerable` 源。数据访问层将获取该集合，并可以同步或异步地管理它。

`UpdateAsync()` 和 `DeleteAsync()` 方法不返回任何值，只返回 `Task`。它们不需要在那里返回任何值。它们只需要执行其设计要执行的特定操作。业务层不需要通过返回值（如布尔值）来了解操作是否成功，就像我在 gRPC 应用程序中所做的那样。相反，如果数据源（此处为 gRPC）出现问题，数据访问层将引发异常。

## 服务接口定义

为了完成领域层，我们将查看定义与 `CountryWiki.BLL` 层交互的契约。

`CountryUploadFileModel`（清单 9-25）包含用户上传的元数据文件。此文件包含要导入数据源以填充 Wiki 的国家/地区数据。我将在本章后面更详细地介绍这一点。

```csharp
namespace CountryWiki.Domain.Models;

public record class CountryUploadedFileModel
{
    public string FileName { get; init; }
    public string ContentType { get; init; }
}
```

清单 9-26 和 9-27 分别展示了 `ICountryFileUploadValidatorService` 接口（负责验证上传的文件，出于安全性和数据一致性考虑，强烈建议验证输入文件）和 `ICountryServices` 接口（定义了针对国家/地区进行 CRUD 操作的业务契约）。

`ICountryServices` 接口（清单 9-27）如下：

```csharp
namespace CountryWiki.Domain.Services;

public interface ICountryServices
{
    Task CreateAsync(IEnumerable<CreateCountryModel> countryToCreate);
    Task UpdateAsync(UpdateCountryModel countryToUpdate);
    Task DeleteAsync(int id);
    Task<CountryModel> GetAsync(int id);
    Task<IEnumerable<CountryModel>> GetAllAsync();
}
```

`ICountryFileUploadValidatorService` 接口（清单 9-26）如下：

```csharp
namespace CountryWiki.Domain.Services;

public interface ICountryFileUploadValidatorService
{
    bool ValidateFile(CountryUploadedFileModel countryUploadedFile);
    Task<IEnumerable<CountryModel>> ParseFile(Stream content);
}
```

由于这里的业务层不知道（也不应该知道）数据访问层将如何与数据源同步数据，因此无需使用 `IAsyncEnumerable` 集合。使用 `IEnumerable<T>` 集合是处理集合的一种通用方式，在此处已经足够。这里的 `CreatedAsync()` 方法与 `ICountryRepository` 不同，不会返回任何值。此接口的具体实现将自行管理已创建的国家/地区，而不会影响前端层，前端层不需要知道这一点，而这正是业务逻辑层的目标。同样的推理也适用于此处仅返回 `Task` 的所有其他方法。前端层（`CountryWiki.Web` 项目）只需要显示请求的数据。如果发生错误，前端将自动显示错误页面（并且错误将被记录），仅此而已。

`GlobalUsing.cs` 文件（清单 9-28）应如所示：

```csharp
global using CountryWiki.Domain.Models;
```

图 9-22 展示了 `CountryWiki.Domain` 项目应有的样子。

![图 9-22: `CountryWiki.Domain` 项目](img/506572_1_En_9_Fig22_HTML.jpg)

## 使用 gRPC 客户端实现数据访问层

根据之前设计 gRPC 应用程序时提到的相同原则，在定义领域层之后，我们可以编写数据访问层和业务逻辑层的实现。这里我们重点关注数据访问层。

首先，我们将在此处导入 `country.proto` 文件以生成客户端存根，正如我在第 7 章中通过 Visual Studio 连接服务窗口（参见图 7-11）所展示的那样；编译 `CountryWiki.DAL` 项目后，将生成以下类（gRPC 客户端）：`CountryServiceClient`。别忘了将 Protobuf 文件中的 `csharp_namespace` 重命名为适合你项目的命名空间（`CountryWiki.DAL.v1`）。

继续 gRPC 客户端实现，我们将根据在领域层创建的 `ICountryRepository` 接口实现具体的 `CountryRepository` 类。清单 9-29 展示了此实现。

```csharp
namespace CountryWiki.DAL.Repositories;

public class CountryRepository : ICountryRepository
{
    private readonly CountryServiceClient _countryServiceClient;
    // ... 实现代码
}
```

# CountryRepository 实现

`CountryRepository` 的构造函数接受一个 `CountryServiceClient` 作为依赖注入。

```csharp
public CountryRepository(CountryServiceClient countryServiceClient)
{
    _countryServiceClient = countryServiceClient;
}
```

## CreateAsync 方法

`CreateAsync` 方法使用双向流式 gRPC 调用将多个国家批量创建到服务器。

```csharp
public async IAsyncEnumerable<CreatedCountryModel> CreateAsync(IEnumerable<Country> countriesToCreate)
{
    using var bidirectionnalStreamingCall = _countryServiceClient.Create();

    foreach (var countryToCreate in countriesToCreate)
    {
        var countryToCreateRequest = new CountryCreationRequest
        {
            Name = countryToCreate.Name,
            Description = countryToCreate.Description,
            Anthem = countryToCreate.Anthem,
            CapitalCity = countryToCreate.CapitalCity,
            FlagUri = countryToCreate.FlagUri
        };
        countryToCreateRequest.Languages.AddRange(countryToCreate.Languages);
        await bidirectionnalStreamingCall.RequestStream.WriteAsync(countryToCreateRequest);
    }

    // 告知服务器请求流已结束
    await bidirectionnalStreamingCall.RequestStream.CompleteAsync();

    // 读取
    while (await bidirectionnalStreamingCall.ResponseStream.MoveNext())
    {
        var country = bidirectionnalStreamingCall.ResponseStream.Current;
        yield return new CreatedCountryModel
        {
            Id = country.Id,
            Name = country.Name
        };
    }
}
```

## DeleteAsync 方法

`DeleteAsync` 方法通过调用 `_countryServiceClient.DeleteAsync` 来删除指定 ID 的国家。

```csharp
public async Task DeleteAsync(int id) =>
    await _countryServiceClient.DeleteAsync(new CountryIdRequest
    {
        Id = id
    });
```

## GetAllAsync 方法

`GetAllAsync` 方法使用服务端流式 gRPC 调用获取所有国家，并将其映射为领域模型。

```csharp
public async IAsyncEnumerable<CountryModel> GetAllAsync()
{
    using var serverStreamingCall = _countryServiceClient.GetAll(new Empty());

    while (await serverStreamingCall.ResponseStream.MoveNext())
    {
        yield return serverStreamingCall.ResponseStream.Current.ToDomain();
    }
}
```

## GetAsync 方法

`GetAsync` 方法获取指定 ID 的国家详情。

```csharp
public async Task<CountryModel> GetAsync(int id) =>
    (await _countryServiceClient.GetAsync(new CountryIdRequest {
        Id = id
    })).ToDomain();
```

## UpdateAsync 方法

`UpdateAsync` 方法更新国家信息。

```csharp
public async Task UpdateAsync(UpdateCountryModel countryToUpdate) =>
    await _countryServiceClient.UpdateAsync(new CountryUpdateRequest
    {
        Id = countryToUpdate.Id,
        Description = countryToUpdate.Description
    });
```

> **清单 9-29: `CountryRepository` 实现**

请注意，我使用 `CountryServiceClient` 作为注入的依赖项。稍后当我展示如何配置 ASP.NET Core Razor Pages 应用程序的 `Program.cs` 文件时，我将向你展示如何进一步配置它。

正如我之前提到的，由于 `CreateAsync()` 和 `GetAllAsync()` 方法与流式 gRPC 端点通信，我希望保留利用 `IAsyncEnumerable<T>` 集合的机会，通过异步生成结果。为什么？因为我想在业务逻辑层迭代生成的结果时应用一些逻辑（日志记录）。与常规集合（如 `Array` 或 `List`）不同，我不会在记录从数据访问层接收到的内容时再次循环结果集。如果你想了解更多关于 `IAsyncEnumerable<T>` 的信息，我强烈建议你阅读这篇文章：[`https://anthonychu.ca/post/async-streams-dotnet-core-3-iasyncenumerable/`](https://anthonychu.ca/post/async-streams-dotnet-core-3-iasyncenumerable/)。

# CountryModelMappers 类

清单 9-30 展示了我设计的 `CountryModelMappers` 类，以避免重复多次相同的映射逻辑。

```csharp
namespace CountryWiki.DAL.Mappers;

public static class CountryModelMappers
{
    public static CountryModel ToDomain(this CountryReply countryReply) =>
        (countryReply == null) ? null :
        new CountryModel
        {
            Id = countryReply.Id,
            Name = countryReply.Name,
            Description = countryReply.Description,
            Anthem = countryReply.Anthem,
            FlagUri = countryReply.FlagUri,
            CapitalCity = countryReply.CapitalCity,
            Languages = countryReply.Languages
        };
}
```

> **清单 9-30: `CountryModelMappers` 类实现**

# GlobalUsings.cs 文件

相关的 `GlobalUsings.cs` 文件应如清单 9-31 所示。

```csharp
global using CountryWiki.Domain.Models;
global using CountryWiki.Domain.Repositories;
global using Google.Protobuf.WellKnownTypes;
global using Grpc.Core;
global using static CountryWiki.DAL.v1.CountryService;
global using CountryWiki.DAL.v1;
global using CountryWiki.DAL.Mappers;
```

> **清单 9-31: `CountryWiki.DAL` 项目的 `GlobalUsings.cs` 文件**

图 9-23 展示了 `CountryWiki.DAL` 项目应有的结构。

![图 9-23: `CountryWiki.DAL` 项目](img/506572_1_En_9_Fig23_HTML.jpg)

## 实现业务逻辑层

现在我们来到了管理业务逻辑的层级。我之所以要实现一个业务层，纯粹是希望能够在应用程序日志中追踪流式数据的结果（提醒一下，业务层并不知道数据是否以流式传输，只有你我知道）。正如我在上一节所说，我不需要对集合进行第二次迭代，因为每次通过 gRPC 流式传输一个项目时，这些项目就会被逐个生成。之后，我就不再需要 `IAsyncEnumerable` 了。实际上，我本可以返回一个 `IAsyncEnumerable<CountryModel>`，但我不想让它暴露到业务逻辑层之外。我们永远不知道，它的实现可能会改变，并且可能永远不会处理来自仓库的任何 `IAsyncEnumerable` 内容。清单 9-32 展示了 `CountryServices` 类的实现。

```csharp
namespace CountryWiki.BLL.Services;

public class CountryServices : ICountryServices
{
    private readonly ICountryRepository _countryRepository;
    private readonly ILogger _logger;

    public CountryServices(ICountryRepository countryRepository, ILogger<CountryServices> logger)
    {
        _countryRepository = countryRepository;
        _logger = logger;
    }

    // ... 方法实现继续
}
```

_countryRepository = countryRepository;
_logger = logger;
}

public async Task CreateAsync(IEnumerable countriesToCreate)
{
    await foreach (var createdCountry in _countryRepository.CreateAsync(countriesToCreate))
    {
        _logger.LogDebug($"Country {createdCountry.Name} has been created successfully with Id {createdCountry.Id}");
    }
}

public async Task DeleteAsync(int id)
{
    await _countryRepository.DeleteAsync(id);
    _logger.LogDebug($"Country with Id {id} has been successfully deleted");
}

public async Task> GetAllAsync()
{
    var countries = new List();
    await foreach (var country in _countryRepository.GetAllAsync())
    {
        countries.Add(country);
    }
    return countries;
}

public async Task GetAsync(int id)
{
    return await _countryRepository.GetAsync(id);
}

public async Task UpdateAsync(UpdateCountryModel countryToUpdate)
{
    await _countryRepository.UpdateAsync(countryToUpdate);
    _logger.LogDebug($"Country with Id {countryToUpdate.Id} has been successfully updated");
}
}

清单 9-32 `CountryServices` 的实现

清单 9-33 展示了 `CountryFileUploadValidatorService` 类的实现，该类用于验证上传的文件。

```
namespace CountryWiki.BLL.Services;

public class CountryFileUploadValidatorService : ICountryFileUploadValidatorService
{
    public CountryFileUploadValidatorService() { }

    public bool ValidateFile(CountryUploadedFileModel countryUploadedFile)
    {
        if (!countryUploadedFile.FileName.ToLower().EndsWith(".json") || countryUploadedFile.ContentType != "application/json")
            return false;
        return true;
    }

    public async Task> ParseFile(Stream content)
    {
        try
        {
            var parsedCountries = await JsonSerializer.DeserializeAsync>(content, new JsonSerializerOptions {
                PropertyNameCaseInsensitive = true
            });
            return parsedCountries.Any(x => string.IsNullOrEmpty(x.Name) ||
                                           string.IsNullOrEmpty(x.Anthem) ||
                                           string.IsNullOrEmpty(x.Description) ||
                                           string.IsNullOrEmpty(x.FlagUri) ||
                                           string.IsNullOrEmpty(x.CapitalCity) ||
                                           x.Languages == null ||
                                           !x.Languages.Any()) ? null : parsedCountries;
        }
        catch
        {
            return null;
        }
    }
}
```

清单 9-33 `CountryFileUploadValidatorService` 的实现

`ValidateFile()` 方法验证文件扩展名及其 `contentType`。因此，此实现期望验证一个 JSON 文件，但 `ICountryFileUploadValidatorService` 接口并不知道要验证的文件的性质，这正是抽象的美妙之处。它是通用的！

`ParseFile()` 方法确保文件中的 JSON 数据符合由 `CreateCountryModel` 领域对象定义的预期格式。如果格式不符合，`DeserializeAsync()` 方法将抛出异常或返回一个空对象，但这里我倾向于捕获异常并返回 `null`。我不想让应用程序因为这类错误而崩溃，而是希望向用户返回一条消息，告知其文件内容无效。请注意，这里我使用的是 `System.Text.Json` 来操作 JSON。如果你熟悉功能相同的 `NewtonSoft.Json`，请注意，我强烈推荐使用 `System.Text.Json`，因为它的性能更好。最后解释一下，唯一的容错（通过 `JsonSerializerOptions` 类设置的序列化/反序列化选项）是 JSON 文件中属性名称不区分大小写，因此可以是大写或小写。在我看来，只要属性名称相对于预期是有效的，大小写无关紧要，我建议你也这样做。

清单 9-34 展示了 `CountryWiki.BLL` 项目的 `GlobalUsings.cs` 文件。

```
global using CountryWiki.Domain.Models;
global using CountryWiki.Domain.Repositories;
global using CountryWiki.Domain.Services;
global using Microsoft.Extensions.Logging;
global using System.Text.Json;
```

清单 9-34 `CountryWiki.BLL` 项目的 `GlobalUsings.cs` 文件

图 9-24 展示了 `CountryWiki.BLL` 项目应有的结构。

![img/506572_1_En_9_Fig24_HTML.jpg](img/506572_1_En_9_Fig24_HTML.jpg)

图 9-24 `CountryWiki.BLL` 项目

### 配置 ASP.NET Core Razor Pages 应用程序

在开始使用 ASP.NET Core Razor Pages 开发用户 Web 界面之前，我们需要完成以下工作：

1.  创建一个后台任务（托管服务），用于处理上传的文件数据，并创建一个通道（这与 gRPC 通道不同），该通道将使得数据能够在后台任务和 ASP.NET Core Razor Pages 应用程序之间传输（就像两个运行在同一主机上的应用程序）。一个存储在应用程序选项对象中的全局变量将用于指示文件是否正在同步。

2.  使用 `IHttpClientFactory` 创建并配置 gRPC 客户端，并在 `Program.cs` 文件中注册所有依赖项。

#### 创建用于处理上传文件数据的后台任务，并创建存储数据的通道

ASP.NET Core 允许将后台任务作为托管服务运行，这些服务会随着 ASP.NET Core 应用程序的运行而持续运行。这非常有用，因为开发者可以在后台处理长时间运行的操作，而不会阻塞应用程序的其他部分。在我们的场景中，包含国家数据的上传文件将通过 gRPC 同步到远程数据源，这可能是一个长时间运行的操作。因此，在上传完成（且文件内容通过验证）后，用户无需等待数据同步完成即可浏览应用程序。

清单 9-35 展示了 `SyncCountriesChannel` 类的实现，该类代表一个通道及其接口 `ISyncCountriesChannel`。我将它们创建在 ASP.NET Core Razor Pages 应用程序中，因为它们完全依赖于后台任务（从功能上讲，我不会在其他服务或应用程序中重用它们）。我将它们放在同一个文件中，无需将它们分离到其他层。

```
namespace CountryWiki.Web.Channels;

public interface ISyncCountriesChannel
{
    IAsyncEnumerable> ReadAllAsync(CancellationToken cancellationToken);
```


```csharp
Task SyncAsync(IEnumerable countriesToCreate, CancellationToken cancellationToken);

}

public class SyncCountriesChannel : ISyncCountriesChannel

{

private readonly Channel> _channel;

private readonly ILogger _logger;

public SyncCountriesChannel(ILogger logger)

{

var options = new UnboundedChannelOptions

{

SingleWriter = false,

SingleReader = true

};

_channel = Channel.CreateUnbounded>(options);

_logger = logger;

}

public async Task SyncAsync(IEnumerable countriesToCreate, CancellationToken cancellationToken)

{

while (await _channel.Writer.WaitToWriteAsync(cancellationToken) && !cancellationToken.IsCancellationRequested)

{

if (_channel.Writer.TryWrite(countriesToCreate))

{

_logger.LogDebug("Sending parsed countries to the background task");

return true;

}

}

return false;

}

public IAsyncEnumerable> ReadAllAsync(CancellationToken cancellationToken) => _channel.Reader.ReadAllAsync(cancellationToken);

}
```

## 清单 9-35

SyncCountriesChannel 类和 ISyncCountriesChannel 接口

```
```

类的构造函数实例化了一个通道（注意，这不是 gRPC 的 `Channel`），该通道允许为需要这些数据的消费者存储数据。“生产者”和消费者之间的同步是安全进行的。它就像一个并发队列，每次只将一个项目（即数据）传递给 `Channel`，并在另一端读取（同样一次一个）。这个通道定义在 `System.Thread.Channels` 程序集中，该程序集是在 .NET Core 3 中引入的。

我使用了一个无界 `Channel`（即不限制存储项目数量的 `Channel`），通过 `Channel.CreateUnbounded<T>()` 方法创建，该方法接受一个 `UnboundedChannelOptions` 类作为参数。我无需在此设置限制，原因很简单：文件很少被上传，这种情况并不频繁。我将 `UnboundedChannelOptions` 类的 `SingleWriter` 属性设置为 `false`，这意味着多个生产者可以写入队列。不过，每个生产者必须等待前一个生产者完成在 `Channel` 中的写入操作。`WaitToWriteAsync()` 方法会检查 `Channel` 是否可用，如果不可用，则让生产者等待。相反，我将 `SingleReader` 属性设置为 `true`，因为我希望（并且需要）只有一个读取者：即持续运行的后台任务。一旦 `Channel` 创建完成，我就可以实现 `SyncAsync()` 方法，该方法会验证 `Channel` 是否可用，以及请求是否已通过从 Razor Pages 传入的 `CancellationToken` 参数被取消（我将在本章后面向你展示）。

`ReadAllAsync()` 方法返回一个 `IAsyncEnumerable<IEnumerable<CreateCountryModel>>`，其中每个项目都是一组国家（每组来自单个文件）。你可能已经明白，可以处理来自各自文件的多个国家集合，但正如我之前所说，它们会以队列形式逐个处理；如果你想了解更多关于 `System.Threading.Channels` 的信息，可以阅读微软的这篇优秀博客文章：[`https://devblogs.microsoft.com/dotnet/an-introduction-to-system-threading-channels/`](https://devblogs.microsoft.com/dotnet/an-introduction-to-system-threading-channels/)。

现在，让我们创建一个全局变量来处理文件的上传状态。清单 9-36 展示了 `GlobalOptions` 类，它公开了 `ProcessingUpload` 属性。

```
namespace CountryWiki.Web.Options;

public class GlobalOptions

{

public bool ProcessingUpload { get; set; }

}
```

## 清单 9-36

GlobalOptions 类

```
```

为了使该对象成为全局对象——我的意思是 *Singleton*——我需要在 `Program.cs` 文件中以 *Singleton* 生命周期将其注册到依赖注入系统中。

这个单例对象将在后台任务中切换状态（`ProcessingUpload = true` 或 `false`）。当数据正在处理时，`ProcessingUpload` 将被设置为 `true`，处理完成或抛出异常时则设置为 `false`。

为了创建这个后台任务，我需要创建一个继承自名为 `BackgroundService` 的抽象类的类，并实现一个 `ExecuteAsync()` 方法。这个抽象类来自 `Microsoft.Extensions.Hosting` 程序集。

清单 9-37 展示了 `SyncUploadedCountriesBackgroundService` 类，它代表了要实现的后台任务。

```
namespace CountryWiki.Web.Background;

public class SyncUploadedCountriesBackgroundService : BackgroundService

{

private readonly ILogger _logger;

private readonly ISyncCountriesChannel _syncCountriesChannel;

private readonly IServiceProvider _serviceProvider;

private readonly GlobalOptions _globalOptions;

public SyncUploadedCountriesBackgroundService(ILogger logger,

ISyncCountriesChannel syncCountriesChannel,

IServiceProvider serviceProvider,

GlobalOptions globalOptions)

{

_logger = logger;

_syncCountriesChannel = syncCountriesChannel;

_serviceProvider = serviceProvider;

_globalOptions = globalOptions;

}

protected override async Task ExecuteAsync(CancellationToken cancellationToken)

{

await foreach (var uploadedCountries in _syncCountriesChannel.ReadAllAsync(cancellationToken))

{

try

{

_logger.LogInformation("Received uploaded countries from the channel for sync");

using var scope = _serviceProvider.CreateScope();

var countryServices = scope.ServiceProvider.GetRequiredService();

try

{

// Processing sync

_globalOptions.ProcessingUpload = true;

await countryServices.CreateAsync(uploadedCountries);

}

catch (RpcException e)

{

var correlationId = e.Trailers.GetValue("correlationId");
```

如你所见，我需要通过依赖注入注入 `IServiceProvider`，以便在需要时能够创建任何服务实例，并具体实例化 `ICountryServices` 服务，以便在每次上传文件时处理一组国家，代码如下：

```csharp
await foreach (var uploadedCountries in _syncCountriesChannel.ReadAllAsync(cancellationToken))
{
    try
    {
        ..... code .....
        using var scope = _serviceProvider.CreateScope();
        var countryServices = scope.ServiceProvider.GetRequiredService<ICountryServices>();
        ..... code .....
    }
    ..... code .....
}
```

我为什么要这样做？后台服务是*单例*，但我需要 `ICountryServices` 的作用域实例（有限生命周期），以避免在每个数据集处理过程中共享 `ICountryServices` 服务的相同状态。

另一方面，其他实例（例如 `GlobalOptions` 和 `ISyncCountriesChannel`）必须是*单例*，以便在整个应用程序中共享同一个实例。`ILogger<T>` 默认是*单例*，我注入它来记录每个国家的数据摄取操作，记录处理开始和成功结束的时间。如果处理失败，则会使用来自 `RpcException` 类型异常的 `CorrelationId` 进行丰富。

#### 使用 `IHttpClientFactory` 创建和配置 gRPC 客户端，并在 `Program.cs` 文件中注册所有依赖项

第 7 章教你如何使用 .NET 6 控制台应用程序创建 gRPC 客户端，并从 Visual Studio 的“已连接服务”窗口导入 proto 文件。这次，我们将使用 `HttpClientFactory` 创建 gRPC 客户端，这略有不同，但仍然允许创建 `HttpClient` 实例并发出 HTTP 调用。`IHttpClientFactory` 是 .NET 6 的内置功能，我将向你展示如何正确使用它。

在 `CountryWiki.Web` 项目中导入 `country.proto` 文件后，让我们转到 `Program.cs` 文件，配置 gRPC 客户端，设置压缩，定义最大消息大小，并添加第 7 章中介绍的 `TraceInterceptor`。

ASP.NET Core 公开了返回 `IHttpClientBuilder` 的扩展方法，这些方法允许配置由 `IHttpClientFactory` 管理（重用或释放）的 `HttpClient` 实例。适用于 gRPC 客户端的扩展方法是 `AddGrpcClient()`。清单 9-38 展示了 `CountryServiceClient`（gRPC 客户端）的配置，包括 gRPC 服务器的基 URL、用于配置拦截器的 `AddInterceptor()`（在第 7 章中介绍）、用于配置通道的 `ConfigureChannel()`，以及使应用程序运行所需的所有内容（包括后台任务）。

```csharp
var builder = WebApplication.CreateBuilder(args);
// 向容器添加服务。
builder.Services.AddRazorPages();
builder.Services.AddScoped<ICountryServices, CountryServices>();
builder.Services.AddScoped<ISyncCountriesChannel, SyncCountriesChannel>();
builder.Services.AddScoped<ICountriesRepository, CountriesRepository>();
builder.Services.AddSingleton<ISyncCountriesChannel, SyncCountriesChannel>();
builder.Services.AddHostedService<SyncUploadedCountriesBackgroundService>();
builder.Services.AddSingleton(new GlobalOptions
{
    ProcessingUpload = false
});
var loggerFactory = LoggerFactory.Create(logging =>
{
    logging.AddConsole();
    logging.SetMinimumLevel(LogLevel.Trace);
});
builder.Services.AddGrpcClient<CountryServiceClient>(o =>
{
    o.Address = new Uri(builder.Configuration.GetSection("CountryServiceUri").Value);
})
.AddInterceptor(() => new TracerInterceptor(loggerFactory.CreateLogger<TracerInterceptor>()))
.ConfigureChannel(o =>
{
    o.CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider()
    };
    o.MaxReceiveMessageSize = 6291456; // 6 MB,
    o.MaxSendMessageSize = 6291456; // 6 MB
});
var app = builder.Build();
// 配置 HTTP 请求管道。
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Error");
    // 默认 HSTS 值为 30 天。你可能需要为生产场景更改此值，请参阅 https://aka.ms/aspnetcore-hsts。
    app.UseHsts();
}
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
```

请注意，我将 `CountryService` 服务器 `Uri` 放在了 `appsettings.json` 文件中：

```json
{
  ...
  "CountryServiceUri": "https://localhost:5001",
  ...
}
```

### 使用表单上传数据文件，在 Razor Pages 上显示和管理数据

接下来，我们来看看如何查看国家数据和上传国家数据。

**注意**

本书的主要目的是向你展示如何使用 gRPC 结合 ASP.NET Core 和 .NET 6 开发应用程序。因此，我将省略一些关于 ASP.NET Core Razor Pages 的解释性细节。如果你想深入学习，可以在此处阅读微软的文档：[https://docs.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-6.0](https://docs.microsoft.com/en-us/aspnet/core/razor-pages/%253Fview%253Daspnetcore-6.0)。

首先，我们转到 Razor `Index.cshtml` 页面，实现文件表单上传和显示国家列表的 HTML 表格。

清单 9-39 展示了一个简单的文件上传表单和一个由 `Countries` 属性模型提供数据的简单 HTML 表格。

```html
@page
@model IndexModel
@{
    ViewData["Title"] = "国家维基主页";
}

<h1>国家维基主页</h1>

<p>上传国家数据（仅限 JSON）：</p>

<form asp-page-handler="Upload" method="post" enctype="multipart/form-data">
    <input type="file" name="file" />
    <button type="submit">上传</button>
</form>

<p style="color: red;">@Model.UploadErrorMessage</p>

@if (Model.GlobalOptions.ProcessingUpload) {
    <p style="color: blue;">文件上传正在进行中...</p>
}

<table class="table">
    <thead>
        <tr>
            <th>ID</th>
            <th>名称</th>
            <th>描述</th>
            <th>首都</th>
            <th>国歌</th>
            <th>官方语言</th>
            <th>旗帜</th>
            <th>编辑</th>
            <th>删除</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var country in Model.Countries)
        {
            <tr>
                <td>@country.Id</td>
                <td>@country.Name</td>
                <td>@country.Description</td>
                <td>@country.Capital</td>
                <td>@country.NationalAnthem</td>
                <td>@country.OfficialLanguage</td>
                <td><img src="@country.Flag" style="max-height: 30px;" /></td>
                <td><a asp-page="./Edit" asp-route-id="@country.Id">编辑</a></td>
                <td><a asp-page="./Delete" asp-route-id="@country.Id">删除</a></td>
            </tr>
        }
    </tbody>
</table>
```

清单 9-39 `Index.cshtml`，包含一个简单的文件上传表单和一个由 `Countries` 属性模型提供数据的简单 HTML 表格。

## 清单 9-39

`Index.cshtml` 文件实现了文件上传表单和用于显示国家列表的 HTML 表格。

请注意，使用了 `GlobalOptions` 对象的 `ProcessingUpload` 属性来显示（或不显示）文件正在处理中的消息。

我在 HTML 表格中添加了一个指向编辑页面的链接和一个删除国家的按钮。这两个操作都需要国家的 `Id`。

`Index` 页面的代码隐藏文件（处理 Index HTML 页面的 C# 代码）`Index.cshtml.cs` 实现了以下操作：

- `Index` 页面加载时显示国家列表，由 `OnGetAsync()` 方法执行，该方法调用 `ICountryServices` 服务的 `GetAllAsync()` 方法。

- 文件上传，由 `OnPostUploadAsync()` 方法执行。此方法使用 `ICountryFileUploadValidatorService` 服务的方法验证文件，在 `Index` 文件中显示验证错误，或者将验证并解析后的数据从上传的文件发送到 `ISyncCountriesChannel` 通道。如果文件正确发送到通道，则会重定向到 `Index` 页面并使用最新数据刷新。

- 国家删除，由 `OnPostDeleteAsync()` 方法执行，该方法调用 `ICountryServices` 服务的 `OnDeleteAsync()` 方法。

## 清单 9-40

`Index.cshtml.cs` 文件的实现：

```csharp
namespace CountryWiki.Web.Pages;

public class IndexModel : PageModel
{
    private readonly ICountryServices _countryServices;
    private readonly ICountryFileUploadValidatorService _countryFileUploadValidatorService;
    private readonly ISyncCountriesChannel _syncCountriesChannel;

    public GlobalOptions { get; set; }
    public IEnumerable<CountryModel> Countries { get; set; } = new List<CountryModel>();
    public string UploadErrorMessage { get; set; } = string.Empty;

    [BindProperty]
    public IFormFile Upload { get; set; }

    public IndexModel(ICountryServices countryServices,
                      ICountryFileUploadValidatorService countryFileUploadValidatorService,
                      ISyncCountriesChannel syncCountriesChannel,
                      GlobalOptions globalOptions)
    {
        _countryServices = countryServices;
        _countryFileUploadValidatorService = countryFileUploadValidatorService;
        _syncCountriesChannel = syncCountriesChannel;
        GlobalOptions = globalOptions;
    }

    public async Task OnGetAsync()
    {
        Countries = await _countryServices.GetAllAsync();
    }

    public async Task OnPostUploadAsync(CancellationToken cancellationToken)
    {
        if (Upload == null)
        {
            return await HandleFileValidation("文件缺失");
        }

        var uploadedFile = new CountryUploadedFileModel
        {
            FileName = Upload.FileName,
            ContentType = Upload.ContentType
        };

        if (!_countryFileUploadValidatorService.ValidateFile(uploadedFile))
        {
            return await HandleFileValidation("仅允许上传 JSON 文件");
        }

        var parsedCountries = await _countryFileUploadValidatorService.ParseFile(Upload.OpenReadStream());
        if (parsedCountries == null || !parsedCountries.Any())
        {
            return await HandleFileValidation("无法解析文件或文件为空");
        }

        await _syncCountriesChannel.SyncAsync(parsedCountries, cancellationToken);
        return RedirectToPage("./Index");
    }

    public async Task OnPostDeleteAsync(int id)
    {
        await _countryServices.DeleteAsync(id);
        return RedirectToPage("./Index");
    }

    private async Task HandleFileValidation(string errorMessage)
    {
        UploadErrorMessage = errorMessage;
        Countries = await _countryServices.GetAllAsync();
        return Page();
    }
}
```

请注意，通过依赖注入以 `单例` 方式注入的 `GlobalOptions` 对象，被赋值给了 Razor Pages 上的公共 `GlobalOptions`。通过这种方式，我保持了对同一对象的引用，并且我相信你明白，`ProcessingUpload` 属性的值与应用程序的其他部分保持同步。

## 图 9-25

让我们测试一下 `Index` 页面，看看如果上传的文件不是 JSON 文件会发生什么。图 9-25 显示了当上传的是文本文件而非 JSON 文件时显示的错误信息。

![](img/506572_1_En_9_Fig25_HTML.jpg)

当上传的文件不是 JSON 文件时，会显示一条特定的错误信息。

## 图 9-26

图 9-26 显示了当 JSON 文件中的数据无效时显示的错误信息。

![](img/506572_1_En_9_Fig26_HTML.jpg)

当数据无效时，会显示一条特定的错误信息。

## 注意

第 7 章向你展示了如何验证服务器端消息。如你所见，我在这里没有使用服务器端验证，原因很简单，我想展示如何在客户端执行验证。作为一般规则，最好同时在客户端和服务器端执行验证。由于我已经向你展示了如何在服务器端进行操作，因此我决定在这里只展示客户端的验证。

## 清单 9-41

现在，让我们考虑一个有效 JSON 文件中的有效数据，如清单 9-41 所示。

```json
[
    {
        "name": "Canada",
        "description": "Maple leaf country",
        "capitalCity": "Ottawa",
        "anthem": "O Canada !",
        "flagUri": "https://anthonygiretti.blob.core.windows.net/countryflags/ca.png",
        "languages": [1, 2]
    },
    {
        "name": "Canada",
        "description": "Maple leaf country. Imported twice from file, delete me",
        "capitalCity": "Ottawa",
        "anthem": "O Canada !",
        "flagUri": "https://anthonygiretti.blob.core.windows.net/countryflags/ca.png",
        "languages": [1, 2]
    },
    {
        "name": "USA"
```

（注意：JSON 数据在原文本中未完整，但已保留提供的部分。）

### 国家数据上传与编辑

清单 9-41 展示了待上传的有效数据：

```json
[
    {
        "name": "United States",
        "description": "Uncle Sam country",
        "capitalCity": "Washington",
        "anthem": "The Star-Spangled Banner",
        "flagUri": "https://anthonygiretti.blob.core.windows.net/countryflags/us.png",
        "languages": [2, 3]
    },
    {
        "name": "United Kingdom",
        "description": "Sovereign country of North-western Europe",
        "capitalCity": "London",
        "anthem": "God save the Queen",
        "flagUri": "https://anthonygiretti.blob.core.windows.net/countryflags/uk.png",
        "languages": [1]
    },
    {
        "name": "France",
        "description": "Human rights country",
        "capitalCity": "Paris",
        "anthem": "La marseillaise",
        "flagUri": "https://anthonygiretti.blob.core.windows.net/countryflags/fr.png",
        "languages": [2]
    },
    {
        "name": "Mexico",
        "description": "Cradle of civilization country",
        "capitalCity": "Mexico City",
        "anthem": "Himno Nacional Mexicano",
        "flagUri": "https://anthonygiretti.blob.core.windows.net/countryflags/mx.png",
        "languages": [3]
    }
]
```

如果我们尝试上传这些数据，奇迹就会发生！文件上传完成后，`Index` 页面会重新加载，并显示一条消息，通知用户文件正在按预期处理中。重新加载页面后，我们终于可以看到我们的国家了。图 9-27 显示了“文件上传正在进行中...”这条消息。

![文件上传正在进行中...](img/506572_1_En_9_Fig27_HTML.jpg)
*图 9-27：文件上传完成后显示的消息“文件上传正在进行中...”*

图 9-28 显示了显示国家列表的 `Index` 页面。

![显示国家列表](img/506572_1_En_9_Fig28_HTML.jpg)
*图 9-28：显示国家列表*

如果我们删除第二行（它是第一行的重复项），`Index` 页面应该会按预期正确刷新，如图 9-29 所示。

![删除一个国家后刷新](img/506572_1_En_9_Fig29_HTML.jpg)
*图 9-29：删除一个国家后 `Index` 页面刷新*

转到 `Edit` 页面，清单 9-42 显示了允许编辑国家描述的表单实现。

```html
@page
@model EditModel
@{
}

<h2>编辑国家 - @Model.CountryName</h2>

<div>
    <form method="post">
        <textarea asp-for="CountryToUpdate.Description">@Model.CountryToUpdate.Description</textarea>
        <button type="submit">保存</button>
    </form>
</div>
```
*清单 9-42：在 `Edit.cshtml` 文件中实现编辑国家描述的表单*

在 `Edit.cshtml.cs` 文件中处理国家描述编辑的代码如清单 9-43 所示。

```csharp
namespace CountryWiki.Web.Pages;

public class EditModel : PageModel
{
    private readonly ICountryServices _countryServices;

    public string CountryName {  get; set; }

    [BindProperty]
    public UpdateCountry CountryToUpdate { get; set; }

    public EditModel(ICountryServices countryServices)
    {
        _countryServices = countryServices;
    }

    public async Task OnGetAsync(int id)
    {
        await RetrieveCountry(id);
    }

    public async Task OnPostAsync()
    {
        if (!ModelState.IsValid)
        {
            await RetrieveCountry(CountryToUpdate.Id);
            return Page();
        }

        await _countryServices.UpdateAsync(new UpdateCountryModel {
            Id = CountryToUpdate.Id,
            Description = CountryToUpdate.Description
        });

        return RedirectToPage("./Index");
    }

    private async Task RetrieveCountry(int id)
    {
        var country = await _countryServices.GetAsync(id);
        CountryName = country.Name;
        CountryToUpdate = new UpdateCountry
        {
            Id = country.Id,
            Description = country.Description
        };
    }
}
```
*清单 9-43：`Edit.cshtml.cs` 的实现*

清单 9-44 展示了 `UpdateCountry` 类及其对 `Description` 属性的验证要求（必填，最大长度 200 个字符，最小长度 10 个字符）。

```csharp
namespace CountryWiki.Web.Models;

public class UpdateCountry
{
    public int Id { get; set; }

    [Required, StringLength(200, MinimumLength = 10)]
    public string Description { get; set; }
}
```
*清单 9-44：`UpdateCountry` 类定义*

如果我们在 HTML 表格（位于 `Index` 页面）中点击“编辑”链接，应被重定向到 `Edit` 页面，如图 9-30 所示。

![Edit 页面](img/506572_1_En_9_Fig30_HTML.jpg)
*图 9-30：`Edit` 页面*

如果 `Description` 字段不满足要求，则会显示错误消息，如图 9-31 所示。

![验证错误消息](img/506572_1_En_9_Fig31_HTML.png)
*图 9-31：当 `Description` 字段不满足要求时显示的错误消息*

如果满足要求，更新操作应能成功执行，并重定向到 `Index` 页面，同时数据已正确更新，如图 9-32 所示。

![更新后重新加载](img/506572_1_En_9_Fig32_HTML.jpg)
*图 9-32：使用更新后的数据重新加载的 `Index` 页面*

完成编码后，`GlobalUsings.cs` 文件应如清单 9-45 所示。

```csharp
global using System.IO.Compression;
global using System.ComponentModel.DataAnnotations;
global using System.Threading.Channels;
global using Microsoft.AspNetCore.Mvc;
global using Microsoft.AspNetCore.Mvc.RazorPages;
global using Grpc.Net.Compression;
global using Grpc.Core;
global using Grpc.Core.Interceptors;
global using CountryWiki.Web.Compression;
global using CountryWiki.Web.Interceptors;
global using CountryWiki.BLL.Services;
global using CountryWiki.DAL.Repositories;
global using CountryWiki.Domain.Repositories;
global using CountryWiki.Domain.Services;
global using CountryWiki.Web.Options;
global using CountryWiki.Web.Channels;
```
*清单 9-45：`GlobalUsings.cs` 的内容*

## 清单 9-45

`global using` `CountryWiki.Web.Background`;

`global using` `CountryWiki.Web.Models`;

`global using` `CountryWiki.Domain.Models`;

`global using static` `CountryWiki.DAL.v1.CountryService`;

CountryWiki.Web 的 `GlobalUsings.cs` 文件

```
你的 `CountryWiki.Web` 项目应如图 9-33 所示。

![图 9-33 CountryWiki.Web 项目](img/506572_1_En_9_Fig33_HTML.png)

## 总结

你已经完成了本书中的一个重要阶段。通过开发一个简单但完整的 Web 应用程序，从数据访问的设计，到使用 ASP.NET Core gRPC 暴露数据，最后在 ASP.NET Core Web 应用程序中消费这些数据，你成功地将前几章学到的知识付诸实践，并且全程遵循了当前的最佳开发实践。

本章并未介绍 gRPC 提供的所有功能，那样会过于冗长。我专注于 .NET 6 中 gRPC 的基础开发，这足以让你开始构建自己的应用程序。无论如何，我希望我已经激发了你深入探索 gRPC 所有功能的渴望。此 Web 应用程序（ASP.NET Core Razor Pages 应用程序和 ASP.NET Core gRPC 应用程序）的源代码可在 Apress 网站 [`www.apress.com/9781484280072`](http://www.apress.com/9781484280072) 下载。你可以通过开发新服务来获得乐趣，例如，用更复杂的消息来丰富 protobuf。但请注意，我们对 gRPC 和 ASP.NET Core 的探索尚未结束。在接下来的章节中，你将了解 gRPC 面向浏览器的演进版本：gRPC-web。

# 第四部分 gRPC-web 与 ASP.NET Core

# 10. gRPC-web 规范

我们已经一起了解了 gRPC 的许多功能。然而，如第 3 章所述，gRPC 并未被浏览器完全支持，因为它依赖于 HTTP/2。幸运的是，一种兼容浏览器的 gRPC 版本已经出现：gRPC-web。在本章中，你将学习：

*   gRPC-web 的历史和规范
*   gRPC-web JavaScript 库
*   gRPC-web 与 REST API 的对比

## gRPC-web 的历史与规范

### gRPC-web 的历史

如你所知，gRPC 和 Protobuf 源于 Google 领导的一个开源项目，该项目始于 2000 年代初，并于 2014 年正式开源。随后，Google 开始研究以下问题：“我们如何在浏览器中运行 gRPC？”与此同时，一家英国仿真软件开发公司 Improbable 也独立研究了同样的问题。2016 年夏天，两家公司联手定义了一个标准规范，从而促成了 gRPC-web 规范的制定。

另一方面，在 2016 年之前，有一种方法可以在浏览器中使用 gRPC，但既不实用也不高效：使用 REST API 将 RPC 调用转换为 REST 端点。图 10-1 展示了从 gRPC 服务器到浏览器应用程序的流程，两者之间使用了 REST API。

![图 10-1 从 gRPC 服务器到浏览器应用程序的流程，两者之间使用了 REST API](img/506572_1_En_10_Fig1_HTML.jpg)

你肯定明白为什么这个解决方案既不实用也不高效，因此长期来看不可行。在浏览器和 gRPC 应用程序之间开发一个 REST API 会带来一些问题：

*   你必须构建一个额外的应用程序，这很繁琐（并且需要管理 REST 世界中不存在的 gRPC 尾部信息和状态，REST 使用 HTTP 头部和 HTTP 状态码代替）。
*   这带来了新应用程序可能包含错误并危及应用程序稳定性的风险，这是一个潜在的单一故障点。
*   它带来了潜在的网络问题（也是应用程序的一个潜在单一故障点）。
*   如果客户端（浏览器）和/或服务器端（gRPC）的应用程序发生变化，则需要维护此应用程序。
*   你会失去 HTTP/2 带来的性能优势，因为需要回退到 HTTP/1 并将二进制负载转换为 JSON，反之亦然，这会拖慢应用程序。REST API 不支持流式数据传输，除非是视频或音频文件等流式文件。

gRPC-web 部分解决了这些问题，我将在下一小节中解释其原理。

### gRPC-web 规范

如前所述，谷歌与 Improbable 公司联手定义了通用的 gRPC-web 标准，该标准支持以下特性：

*   一元调用和服务器端流式调用
*   与 gRPC 不同，gRPC-web 的尾部信息位于响应体中
*   HTTP/2（没错，gRPC-web 支持 HTTP/2！），并将在浏览器支持时准备就绪
*   两种不同的 `Content-type` 标头值：
    *   `application/grpc-web+proto`，处理二进制负载，但*仅*支持一元调用
    *   `application/grpc-web-text`，处理经过 Base64 编码的文本负载。

其原理与使用 REST API 类似。不过，一个强制性的代理会将 HTTP/2 请求转换为 HTTP/1，反之亦然，并且如果使用 `application/grpc-web-test` 传输方式，还会将二进制负载转换为文本。但最重要的是，该代理消除了 REST API 潜在的单一故障点，因为它并非你开发的应用程序，因此无需维护，也不会出现回归问题。一个可用的代理示例是 *Envoy*，它是一个非常高效且可靠的代理，能够处理 gRPC-web 流量。要了解更多关于 Envoy 以及如何配置它以使用 gRPC-web 的信息，请阅读以下文档：[`https://grpc.io/docs/platforms/web/basics/`](https://grpc.io/docs/platforms/web/basics/)。无论如何，在 ASP.NET Core 中使用 gRPC-web 并不需要代理，我将在第 11 章解释原因。图 10-2 展示了从 gRPC 服务器到浏览器应用程序，中间通过 gRPC-web 代理的流程。

![图 10-2 从 gRPC 服务器到浏览器应用程序，中间通过 gRPC-web 代理的流程](img/506572_1_En_10_Fig2_HTML.jpg)

然而，谷歌与 Improbable 的合作止步于这个共同标准，因为各自开发了自己的 JavaScript 库，我将在下一节中向你介绍这些库。

## gRPC-web JavaScript 库

Improbable 和谷歌各自开发了自己的 gRPC-web JavaScript 库，虽然它们相似，但仍有两个主要区别，这也是我偏爱其中一个的原因。

第一个区别是，与谷歌的库不同，Improbable 的库支持 `XmlHttpRequest` (XHR) 和 *Fetch* API 来处理*异步 JavaScript 和 XML (AJAX)* 调用。如果你不确定使用 XHR 或 Fetch API 进行 AJAX 调用的区别，以下链接解释得非常清楚：[`https://www.sitepoint.com/xmlhttprequest-vs-the-fetch-api-whats-best-for-ajax-in-2019/`](https://www.sitepoint.com/xmlhttprequest-vs-the-fetch-api-whats-best-for-ajax-in-2019/)。

第二个区别是，只有 Improbable 的库能自行管理（基于浏览器能力）要使用的传输类型（XHR 或 Fetch）以及要使用的 gRPC-web 模式（base-64 编码或二进制）。这个特性很好，因为服务器端流式调用不支持二进制，所以如果你让 Improbable 为你管理，你永远不会出错。

基于以上解释，我显然更偏爱 Improbable 的库，因此我将使用这个库在第 12 章向你展示如何将 gRPC-web 与 Angular 12 结合使用。如果你对谷歌的库感兴趣，可以阅读其 GitHub 页面上的教程：[`https://github.com/grpc/grpc-web`](https://github.com/grpc/grpc-web)。至于 Improbable 的库，可以在这里找到：[`https://github.com/improbable-eng/grpc-web`](https://github.com/improbable-eng/grpc-web)。

尽管 Improbable 的实现不支持截止时间（但支持取消）和拦截器，我仍然觉得它比谷歌的实现更方便（谷歌的实现本身在文本或二进制数据传输方面有两种不同的行为）。如果你需要在 JavaScript 中实现拦截器，你应该使用谷歌的实现，并按照其教程在此处实现拦截器：[`https://grpc.io/blog/grpc-web-interceptor/`](https://grpc.io/blog/grpc-web-interceptor/)。就个人而言，我不经常使用这些特性，所以 Improbable 的实现不支持它们并不是什么大问题。

我也没有忘记 Protoc 以及在 JavaScript/TypeScript 中生成存根。我们也会在第 12 章中看到这一点。

最后，表 10-1 总结了 Improbable 和谷歌在 gRPC-web 实现方面，就特性支持而言的异同点。

表 10-1 Improbable 和谷歌在 gRPC-web 实现方面就特性支持而言的异同点

| 库 | XHR | Fetch | 一元调用 | 服务器端流式调用 | 客户端和双向流式调用 |
| --- | --- | --- | --- | --- | --- |
| Improbable | 是 | 是 | 是 | 是 | 否 |
| 谷歌文本 | 是 | 否 | 是 | 是 | 否 |
| 谷歌二进制 | 是 | 否 | 是 | 否 | 否 |

了解了关于 gRPC-web 的所有这些信息后，你一定会像我最初一样想知道，是否可以用 gRPC-web 取代 REST API 和 JSON。我将在下一节回答这个问题。

## gRPC-web 与 REST API 对比

由于 gRPC 与浏览器不兼容，因此在浏览器上运行的应用程序中比较 gRPC 和 REST API 并不容易。gRPC-web 解决了兼容性问题，但这是否是取代 REST 的理由呢？没有绝对的对错，但思考 gRPC-web 是否能成为 REST API 的绝佳替代品或完全取代它们，是合情合理的。第 12 章可能会通过 gRPC-web/Angular 组合的示例，为你提供正在寻找的答案。例如，你是否希望在 JavaScript/TypeScript 中生成你的 gRPC 存根？

然而，在现阶段，我可以告诉你，gRPC-web 在性能方面优于 JSON（无论传输使用的是二进制还是 base-64）。微软首席软件工程师 James Newton-King 确认，负载大小减少了约 50%，因此序列化/反序列化速度更快，所以你会明白，即使使用 HTTP/1，整体性能也非常出色，因为浏览器尚未完全支持 HTTP/2。如果你对 James Newton-King 这篇精彩的文章感兴趣，可以在这里阅读：[`https://devblogs.microsoft.com/dotnet/grpc-web-for-net-now-available/`](https://devblogs.microsoft.com/dotnet/grpc-web-for-net-now-available/)。

最后，以下是 gRPC-web 与 REST API 对比的关键要点：

*   gRPC-web 提供了更高的性能。
*   gRPC-web 的 Web 存根是强类型的（类似于 gRPC）。
*   不再需要 Swagger 类型的文档。Protobuf 文件就是为此而存在的。
*   REST API 已被业界广泛采用。在未来很长一段时间内，它都将是一个难以被超越的标准。

> **注意**
>
> 现代浏览器支持 HTTP/2，但并非完全支持。这就是为什么建议在 HTML/JavaScript 应用程序中为 gRPC-web 使用 HTTP/1。如果你想了解 HTTP/2 在浏览器上的发展情况，请查看以下网站：[`https://caniuse.com/http2`](https://caniuse.com/http2)。

## 总结

在这简短的一章中，你了解了什么是 gRPC-web、它的历史以及它是如何工作的。我在这里没有深入细节，因为第 12 章会解释客户端部分（JavaScript/TypeScript）并提供清晰的示例。至于用 gRPC-web 取代 REST API，选择权在你手中。没有最佳选择。出于性能考虑，你可能会选择 gRPC-web，但仍希望使用经过验证且成熟的 REST 技术。我也没有详细说明如何为 gRPC-web 配置代理，因为使用 ASP.NET Core 时，我们不需要它：ASP.NET Core 原生支持它。在下一章中，我将向你展示如何在 ASP.NET Core 中配置 gRPC 以支持 gRPC-web，并重新设计我们的 gRPC 服务，以克服浏览器与客户端流式调用和双向流式调用的不兼容性……以及更多内容！

# 11. 使用 ASP.NET Core 从 gRPC 服务创建 gRPC-web 服务

ASP.NET Core 提供了 gRPC-web 规范的一种特定实现。首先，从 gRPC 应用程序创建 gRPC-web 应用程序非常简单，无需更改应用程序的运行方式，也无需使用任何代理。此外，ASP.NET Core 中的 gRPC-web 实现支持客户端流式传输和双向流式传输，但仅适用于不使用浏览器运行的应用程序。因此，对于在浏览器中运行的应用程序（仅基于 HTML/JavaScript 的应用程序），需要创建另一个版本的 Protobuf。最后，与 gRPC 相比，gRPC-web 在 Microsoft Azure 上受支持。

在本章中，你将探讨以下内容：

*   使用 gRPC-web 和 .NET 生态系统
*   改造 `CountryService` gRPC 服务以使其适用于浏览器应用程序
*   Microsoft Azure 上对 ASP.NET Core gRPC-web 的支持

## 使用 gRPC-web 和 .NET 生态系统

本节并非仅针对 .NET 6，因为它还讨论了 ASP.NET Core 6 服务器应用程序和所有其他 .NET 客户端（不仅仅是 .NET 6）。

> **注意**
>
> 本章从第 9 章获取代码，并添加了一些内容以使其与 gRPC-web 兼容。因此，在阅读本章之前，务必先阅读第 9 章。

### gRPC-web 和 ASP.NET Core 6

如果你已经了解 ASP.NET Core 6 的 gRPC，那么在 ASP.NET Core 6 中实现 gRPC-web 会出奇地简单。为什么？因为 ASP.NET Core 6 支持*与 gRPC 相同的功能*，因此如果（且仅当）你的客户端不是浏览器，则无需更改任何实现。请记住，浏览器*不支持*客户端和双向流式传输服务。要在浏览器的 gRPC-web 版本中使用你的 ASP.NET Core gRPC 应用程序，你将不得不重新设计 protobuf，使其仅实现服务器流式传输或一元服务。这将是下一主要部分“为浏览器应用程序改造 Country gRPC-web 服务”的主题。

回到 ASP.NET Core 6，如果客户端应用程序不是在浏览器中运行的 Web 应用程序，那么使用 gRPC-web 的意义何在？嗯，这是因为 .NET 生态系统中有大量客户端应用程序不支持基于 HTTP/2 的 gRPC。因此，对于以下类型的客户端，需要一种基于 HTTP/1 的 gRPC 替代方案（gRPC-web）：

*   .NET Core 2
*   .NET Framework
*   Blazor WebAssembly
*   Mono
*   Xamarin.IOS 和 Android
*   UWP
*   Unity

请记住，gRPC-web 可能是 gRPC 的自然替代方案，因为托管（例如 Microsoft Azure）可能因其对 HTTP/2 的支持有限而面临挑战。

任何运行至少 .NET Core 3 的应用程序都可以使用 gRPC 和 gRPC-web 服务。

所以，我重复一遍，因为这非常重要：如果你的客户端不是在浏览器中运行的 HTML/JavaScript 应用程序（我也包括诸如 ElectronJS 之类的 JavaScript 桌面应用程序），你可以配置之前的 `CountryService` gRPC 服务以在 gRPC-web 模式下运行。

> **注意**
>
> 在浏览器或 ElectronJS 中运行的 HTML/JavaScript 应用程序是 Web 应用程序，就像我们在第 9 章中开发的 CountryWiki 一样。CountryWiki 是一个单体服务器端应用程序，其工作方式与 HTML/JavaScript 应用程序不同。本章将描述基于浏览器的或 HTML/JavaScript 的应用程序（通常称为单页应用程序），这与 ASP.NET Core Razor Pages 等单体应用程序不同，后者的渲染在服务器端计算。

首先，你需要使用以下命令从 Visual Studio 包管理器安装所需的 NuGet `Grpc.Asp.NetCore.Web` 包：

```

# 安装与配置 gRPC-web

首先，安装必要的 NuGet 包：

```
Install-Package Grpc.AspNetCore.Web
```

## 启用中间件

接下来，将以下启用 gRPC-web 的中间件添加到 ASP.NET Core 管道中：

```csharp
app.UseGrpcWeb(new GrpcWebOptions { DefaultEnabled = true });
```

`GrpcWebOptions` 设置默认对任何已设置的 gRPC 服务启用 gRPC-web。如果你不想默认对 gRPC 服务启用 gRPC-web，可以按如下方式进行：

```csharp
app.UseGrpcWeb();

app.MapGrpcService<CountryService>().EnableGrpcWeb();
```

我更喜欢使用第一种方式。我喜欢默认启用 gRPC-web，因为我认为这样更直接。

## 为非基于浏览器的应用程序配置 gRPC-web

就是这样！清单 11-1 展示了 `Country` gRPC 服务已准备好供非基于浏览器的应用程序使用 gRPC-web。

```csharp
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
builder.Services.AddGrpc(options =>
{
    options.EnableDetailedErrors = true;
    options.IgnoreUnknownServices = true;
    options.MaxReceiveMessageSize = 6291456; // 6 MB
    options.MaxSendMessageSize = 6291456; // 6 MB
    options.CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider() // br
    };
    options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
    options.ResponseCompressionLevel = CompressionLevel.Optimal; // 如果未在提供程序上设置，则使用此压缩级别
    options.Interceptors.Add<ExceptionInterceptor>(); // 注册自定义 ExceptionInterceptor 拦截器
});

builder.Services.AddGrpcReflection();
builder.Services.AddScoped<ICountryRepository, CountryRepository>();
builder.Services.AddScoped<IProtoService, ProtoService>();
builder.Services.AddSingleton<ExceptionInterceptor>();
builder.Services.AddDbContext<CountryServiceDbContext>(options => options.UseSqlServer(builder.Configuration.GetConnectionString("CountryService")));

var app = builder.Build();

app.UseGrpcWeb(new GrpcWebOptions { DefaultEnabled = true });
app.MapGrpcReflectionService();
app.MapGrpcService<CountryService>();

app.MapGet("/protos", (ProtoService protoService) =>
{
    return Results.Ok(protoService.GetAll());
});

app.MapGet("/protos/v{version:int}/{protoName}", (ProtoService protoService, int version, string protoName) =>
{
    var filePath = protoService.Get(version, protoName);
    if (filePath != null)
        return Results.File(filePath);
    return Results.NotFound();
});

app.MapGet("/protos/v{version:int}/{protoName}/view", async (ProtoService protoService, int version, string protoName) =>
{
    var text = await protoService.ViewAsync(version, protoName);
    if (!string.IsNullOrEmpty(text))
        return Results.Text(text);
    return Results.NotFound();
});

// 运行应用程序
app.Run();
```

**清单 11-1** 为非基于浏览器的应用程序配置 gRPC-web

## gRPC-web 与所有 .NET 客户端

本节旨在展示非 ASP.NET Core 或更低版本 ASP.NET Core 3.0 客户端（因为最好使用我们在第 9 章开发的 gRPC 客户端工厂集成）的形态。这些 .NET 客户端通过下载以下 Nuget 包来使用相同的客户端，不加区分：`Grpc.Net.Client`。后者面向 .NET Standard 2.0、.NET Standard 2.1、.NET 5 和 .NET 6。因此，gRPC-web 客户端的实现与所有 .NET 客户端的实现完全相同。清单 11-2 展示了在 .NET Core 3.1 gRPC-web 客户端上的实现示例。

```csharp
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using System.Collections.Generic;
using System.Net.Http;
using CountryService.Client.Compression;
using Grpc.Net.Compression;
using static Apress.Sample.gRPC.v1.CountryService;
using Grpc.Net.Client.Web;

var loggerFactory = LoggerFactory.Create(logging =>
{
    logging.AddConsole();
    logging.SetMinimumLevel(LogLevel.Trace);
});

var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
    LoggerFactory = loggerFactory,
    CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider() // br
    },
    MaxReceiveMessageSize = 6291456, // 6 MB
    MaxSendMessageSize = 6291456, // 6 MB
    HttpHandler = new GrpcWebHandler(new HttpClientHandler())
});

// var countryClient = new CountryServiceClient(channel.Intercept(new TracerInterceptor(loggerFactory.CreateLogger())));
var countryClient = new CountryServiceClient(channel);
```

**清单 11-2** 一个 .NET Core 3.1 gRPC-web 客户端

传递 `HttpClientHandler` 类的实例是必要的，因为它负责发起 HTTP 请求并处理 HTTP 响应。

请注意，必须实例化 `GrpcWebHandler` 类，因为后者提供了一些 `HttpClientHandler` 类不具备的选项，其中包括：

*   `InnerHandler`，即之前在清单 11-2 的构造函数中传入的 `HttpClientHandler`。
*   `GrpcWebMode`，用于定义 `Content-Type` 标头。如果要使用服务器流式服务，请使用 `GrpcWebMode.GrpcWebText` 值。默认情况下，如果未设置值，则使用此值。如果仅使用一元调用，则可以将其设置为 `GrpcWebMode.GrpcWeb` 值。
*   `HttpVersion`，告知客户端要使用的 HTTP 版本；默认使用 HTTP/1。此对象的类型为 `version`，它接受一个字符串作为参数，用于定义 HTTP 版本：HTTP/1 使用“`1.1`”，HTTP/2 使用“`2.0`”。默认情况下，将优先使用客户端的 HTTP/2 能力，如果客户端不兼容，则会回退到 HTTP/1。例如，`Xamarin.Android` 的 `HttpClient` 依赖于 `AndroidClientHandler`，而后者不支持 HTTP/2。（HTTP 处理程序是 `HttpClient` 中负责发起 HTTP 请求的部分。）

清单 11-3 展示了之前清单 11-2 中的客户端，但手动设置了 `GrpcWebHandler` 选项。

```csharp
var gRPCHandler = new GrpcWebHandler()
{
    HttpVersion = new Version("1.1"),
    GrpcWebMode = GrpcWebMode.GrpcWebText,
    InnerHandler = new HttpClientHandler()
};

var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
    LoggerFactory = loggerFactory,
    CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider() // br
    },
    MaxReceiveMessageSize = 6291456, // 6 MB,
    MaxSendMessageSize = 6291456, // 6 MB,
    HttpHandler = gRPCHandler
});
```
清单 11-3 手动设置 `GrpcWebHandler` 选项

## gRPC-web 与 ASP.NET Core 3+ 客户端

现在让我们转向至少是版本 3 的 ASP.NET Core 客户端。这些客户端的配置同样毫不费力。与上一节一样，您需要使用 `GrpcWebHandler` 的实例来配置客户端。这里的语法略有不同。我们使用 gRPC 客户端工厂。不要忘记下载 Nuget 包 `Grpc.Net.Client.Web`。清单 11-4 展示了使用 ASP.NET Core Razor Pages 开发的 CountryWiki 应用的 gRPC-web 客户端配置。

```csharp
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
builder.Services.AddRazorPages();
builder.Services.AddScoped<ICountryRepository, CountryRepository>();
builder.Services.AddScoped<ISecurityService, SecurityService>();
builder.Services.AddScoped<CountryService, CountryService>();
builder.Services.AddSingleton<GlobalOptions>();
builder.Services.AddHostedService<ProcessingHostedService>();
builder.Services.AddSingleton(new GlobalOptions
{
    ProcessingUpload = false
});

var loggerFactory = LoggerFactory.Create(logging =>
{
    logging.AddConsole();
    logging.SetMinimumLevel(LogLevel.Trace);
});

builder.Services.AddGrpcClient<CountryService.CountryServiceClient>(o =>
{
    o.Address = new Uri("https://localhost:5001");
})
.ConfigurePrimaryHttpMessageHandler(() => new GrpcWebHandler(new HttpClientHandler()))
.AddInterceptor(() => new TracerInterceptor(loggerFactory.CreateLogger()))
.ConfigureChannel(o =>
{
    o.CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider()
    };
    o.MaxReceiveMessageSize = 6291456; // 6 MB,
    o.MaxSendMessageSize = 6291456; // 6 MB
});

var app = builder.Build();

// 配置 HTTP 请求管道。
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Error");
    // 默认 HSTS 值为 30 天。您可能需要针对生产场景更改此值，请参阅 https://aka.ms/aspnetcore-hsts。
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
```
清单 11-4 配置了 gRPC-web 客户端的 Country Wiki 应用

如您所见，这里的语法不同。我们必须使用 `ConfigurePrimaryHttpMessageHandler()` 扩展方法来实现我们的目标。后者返回一个 `IHttpClientBuilder`，允许我们链式调用其他扩展方法 `AddInterceptor()` 和 `ConfigureChannel()`。

这个 Country gRPC 和 gRPC-web 服务现在已准备好为非基于浏览器的应用提供服务!

## 为浏览器应用重构 CountryService gRPC 服务

如你所知，浏览器不支持客户端和双向流式服务。因此，无论客户端是否在浏览器中使用 gRPC-web，都需要向它们提供相同的数据。让我们先回顾一下客户端与 gRPC 服务器之间的交互场景。图 11-1 展示了集成 gRPC-web 服务的 Countries Wiki 应用架构图。

![](img/506572_1_En_11_Fig1_HTML.jpg)

图 11-1 集成 gRPC-web 的 Countries Wiki 架构图

我们可以注意到两个显著变化：

*   文件上传：在前端进行解析和验证，HTML/JavaScript 应用使用 JavaScript，Blazor WebAssembly 应用使用 C#。
*   后台任务的缺失：原本允许流式传输国家数据以与数据库同步的功能已不存在。不过，HTML/JavaScript 应用存在一种替代方案，其运行方式与后台任务类似：Web Workers。我们将在第 12 章详细讨论。至于不支持后台任务的 Blazor WebAssembly，它也有自己的替代方案，即简单的 .NET Tasks。

我希望将验证和解析上传文件的职责保留在客户端，而不是将文件上传到 gRPC 服务器。gRPC 服务将仅根据提供给客户端的严格契约执行 CRUD 操作，这样服务端负载较轻。通过这种方式，主要负载落在客户端而非服务器端，有助于保持性能稳定。

现在，考虑到我们不能再使用双向流式服务，让我们重写 Protobuf 文件。因此，我们将拥有两个截然不同的 Protobuf 文件：

*   `country.proto`：我们已经创建好的 Protobuf 文件，用于服务端应用或其他非浏览器客户端。
*   `country.browser.proto`：一个新的 Protobuf 文件，用于服务 HTML/JavaScript Web 应用。这个命名非常直观，以便使用者不会误解由此生成的服务意图。

我们将在每个文件中使用相同的消息。因此，我们将创建一个包含两个文件共享消息的 Protobuf 文件，然后将它们导入到每个文件中。（如前几章所述，Protobuf 语言支持可重用性，为何不加以利用呢？）我们将此文件命名为 `country.shared.proto`。它包含我们之前创建的 `country.proto` 文件中的所有消息，以及 `CountriesCreationRequest` 消息（它是 `CountryCreationRequest` 消息的重复列表）。我们无法再从客户端进行流式传输，因此我们将向 `Create()` RPC 方法发送一个 `CountryCreationRequest` 列表。代码清单 11-5 展示了 `country.shared.proto` 文件。

```
syntax = "proto3";

option csharp_namespace = "CountryService.gRPC.Protos.v1";

message CountryReply {
    int32 Id = 1;
    string Name = 2;
    string Description = 3;
    string FlagUri = 4;
    string Anthem = 5;
    string CapitalCity = 6;
    repeated string Languages = 7;
}

message CountryIdRequest {
    int32 Id = 1;
}

message CountryUpdateRequest {
    int32 Id = 1;
    string Description = 2;
}

message CountriesCreationRequest {
    repeated CountryCreationRequest Countries = 1;
}

message CountryCreationRequest {
    string Name = 1;
    string Description = 2;
    string FlagUri = 3;
    string Anthem = 4;
    string CapitalCity = 5;
    repeated int32 Languages = 6;
}

message CountryCreationReply {
    int32 Id = 1;
    string Name = 2;
}
```

代码清单 11-5 `country.shared.proto` 文件

现在我们可以编写 `country.browser.proto` 文件，描述 `CountryServiceBrowser` 服务，如代码清单 11-6 所示。

```
syntax = "proto3";

option csharp_namespace = "CountryService.gRPC.Browser.v1";

package CountryService.Browser.v1;

import "google/protobuf/empty.proto";
import "Protos/v1/country.shared.proto";

service CountryServiceBrowser {
    rpc GetAll(google.protobuf.Empty) returns (stream CountryReply) {}
    rpc Get(CountryIdRequest) returns (CountryReply) {}
    rpc Update(CountryUpdateRequest) returns (google.protobuf.Empty) {}
    rpc Delete(CountryIdRequest) returns (google.protobuf.Empty) {}
    rpc Create(CountriesCreationRequest) returns (stream CountryCreationReply) {}
}
```

代码清单 11-6 `country.browser.proto` 文件

`import` 指令需要指定从 `Protos` 目录开始的 Protobuf 文件完整路径，该目录包含所有 Protobuf 文件。否则，Visual Studio 将生成错误，指示未找到该文件。

`country.proto` 文件也是如此，如代码清单 11-7 所示。

```
syntax = "proto3";

option csharp_namespace = "CountryService.gRPC.v1";

package CountryService.v1;

import "google/protobuf/empty.proto";
import "Protos/v1/country.shared.proto";

service CountryService {
    rpc GetAll(google.protobuf.Empty) returns (stream CountryReply) {}
    rpc Get(CountryIdRequest) returns (CountryReply) {}
    rpc Update(CountryUpdateRequest) returns (google.protobuf.Empty) {}
    rpc Delete(CountryIdRequest) returns (google.protobuf.Empty) {}
    rpc Create(stream CountryCreationRequest) returns (stream CountryCreationReply) {}
}
```

代码清单 11-7 `country.proto` 文件

你可能会疑惑，为什么当只有`Create` RPC方法发生变化时，我要在另一个Protobuf文件中为浏览器重新创建所有gRPC-web服务。原因有二：

*   `CountryServiceBrowser`服务可能与`CountryService`服务有不同的演进方向（这种情况比你想象的更常见）。
*   我不希望告诉客户端她需要导入两个Protobuf文件：第一个是`country.proto`，第二个是仅向其暴露`Create()`方法的非双向版本。

在设计和公开专用于浏览器的新版gRPC-web服务之前，还有一个步骤：编译Protobuf文件，如前面章节所述，但需要添加一个特殊功能以允许导入Protobuf文件。

Protoc允许在编译期间声明要导入到其他文件中的Protobuf文件，这得益于一个名为`proto_path`的指令，该指令需要指定要导入的Protobuf文件所在的路径。

执行以下命令将在C#中生成存根；`OUT_DIR`是生成存根的目录，`PROTO_DIR`是要编译以生成存根的Protobuf文件所在的目录，`IMPORT_PROTO_PATH`是包含所有需要通过`import`指令解析的Protobuf文件的目录路径。

```
protoc --plugin=protoc-gen-grpc=grpc_csharp_plugin \
--csharp_out=OUT_DIR \
--grpc_out=OUT_DIR \
--grpc_opt=lite_client,no_server PROTO_DIR\country.proto \
--proto_path=IMPORT_PROTO_PATH
```

如你所见，Visual Studio会处理所有事情，你无需亲自运行此命令。但是，为了让Protobuf文件能够通过`import`指令被导入，你需要帮助Visual Studio生成正确的命令。你需要在客户端和服务器应用的`.csproj`文件中修改Protobuf XML标签，为其添加`Link`属性。其值是该Protobuf文件的名称，无论它是被导入的还是导入其他文件的。

代码清单11-8展示了`CountryService.gRPC`项目的`.csproj`文件。

```
net6.0
enable
all
runtime; build; native; contentfiles; analyzers; buildtransitive

代码清单11-8
更新后的 CountryService.gRPC 文件，用于将 Protobuf 文件导入到另一个文件
```

`Country.Wiki.DAL`项目也需要进行相同的更新，如代码清单11-9所示。

```
net6.0
enable
all
runtime; build; native; contentfiles; analyzers; buildtransitive

清单 11-9
更新后的 CountryWiki.DAL 文件，用于将 Protobuf 文件导入到另一个位置
```

现在我们可以编译并编写专用于浏览器的gRPC-web服务：`CountryGrpcServiceBrowser`。

唯一发生变化的实现是`Create`方法。由于缺少来自客户端的流式传输，我们不再使用`IAsyncEnumerable`，而是使用经典的`IEnumerable`。

我承认，该服务中存在重复代码，但同样，代码未来可能以不同的方式演变，因此我不打算将冗余代码封装到函数中。不过，如果你希望这样做，请随意！清单11-10展示了`CountryGrpcServiceBrowser`类的实现。

```
namespace CountryService.gRPC.Services;

public class CountryGrpcServiceBrowser : CountryServiceBrowserBase
{
    private readonly ICountryServices _countryService;

    public CountryGrpcServiceBrowser(ICountryServices countryService)
    {
        _countryService = countryService;
    }

    public override async Task GetAll(Empty request, IServerStreamWriter responseStream, ServerCallContext context)
    {
        var lst = await _countryService.GetAllAsync();
        foreach (var country in lst)
        {
            await responseStream.WriteAsync(country.ToReply());
        }
        await Task.CompletedTask;
    }

    public override async Task Get(CountryIdRequest request, ServerCallContext context)
    {
        var country = await _countryService.GetAsync(request.Id);
        if (country == null)
            throw new RpcException(new Status(StatusCode.NotFound, $"Country with Id {request.Id} hasn't been found"));
        return (await _countryService.GetAsync(request.Id)).ToReply();
    }

    public override async Task Update(CountryUpdateRequest request, ServerCallContext context)
    {
        var updateSucceed = await _countryService.UpdateAsync(new UpdateCountryModel
        {
            Id = request.Id,
            Description = request.Description,
            UpdateDate = DateTime.UtcNow
        });
        if (!updateSucceed)
            throw new RpcException(new Status(StatusCode.NotFound, $"Country with Id {request.Id} hasn't been updated, it has probably been deleted"));
        return new Empty();
    }

    public override async Task Delete(CountryIdRequest request, ServerCallContext context)
    {
        var deleteSucceed = await _countryService.DeleteAsync(request.Id);
        if (!deleteSucceed)
            throw new RpcException(new Status(StatusCode.NotFound, $"Country with Id {request.Id} hasn't been updated, it have probably been deleted"));
        return new Empty();
    }

    public override async Task Create(CountriesCreationRequest request, IServerStreamWriter responseStream, ServerCallContext context)
    {
        foreach (var countryToCreate in request.Countries)
        {
            var createdCountryId = await _countryService.CreateAsync(new CreateCountryModel
            {
                Name = countryToCreate.Name,
                Description = countryToCreate.Description,
                Anthem = countryToCreate.Anthem,
                CapitalCity = countryToCreate.CapitalCity,
                FlagUri = countryToCreate.FlagUri,
                Languages = countryToCreate.Languages
            });
            await responseStream.WriteAsync(new CountryCreationReply
            {
                Id = createdCountryId,
                Name = countryToCreate.Name,
            });
        }
    }
}
```

## 清单 11-10 `CountryGrpcServiceBrowser` 类的实现

```
};

await Task.CompletedTask;

}

}
```

我们快完成了！只需像为 `CountryGrpcService` 类所做的那样，在依赖注入系统中将 `CountryGrpcServiceBrowser` 类注册为 gRPC 服务，还有一件事：启用跨域资源共享（CORS）。如果你不熟悉 CORS，它是一种机制，允许浏览器（或 ElectronJS 应用）出于安全原因向服务器指示 HTTP 请求的来源，以限制其通过各种 HTTP 动词和标头从不同来源进行访问。为了使 gRPC-web 能在浏览器中工作，因此有必要启用 CORS。这里我们将保持简单。我们将授权所有动词、所有来源和所有标头，以方便应用程序开发。

为了使 gRPC-web 正常工作，需要以下额外的标头：

*   `Grpc-Status`

*   `Grpc-Message`

*   `Grpc-Encoding`

*   `Grpc-Accept-Encoding`

要将 CORS 配置保存到依赖注入系统中，你必须使用 `AddCors()` 扩展方法，通过应用于 CORS 选项的 `AddPolicy()` 扩展来创建 `AllowAll` 策略。该策略将通过 `UseCors()` 扩展应用于整个应用程序端点（gRPC-web 和任何 REST 端点），该扩展接受 `AllowAll` CORS 策略参数。要正确激活 CORS，你必须在 `UseGrpcWeb()` 中间件*之前*声明 `UseCors()` 中间件。清单 11-11 展示了 `Program.cs` 文件中的 CORS 配置和激活。

```
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
builder.Services.AddGrpc(options => {
    options.EnableDetailedErrors = true;
    options.IgnoreUnknownServices = true;
    options.MaxReceiveMessageSize = 6291456; // 6 MB
    options.MaxSendMessageSize = 6291456; // 6 MB
    options.CompressionProviders = new List
    {
        new BrotliCompressionProvider() // br
    };
    options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
    options.ResponseCompressionLevel = CompressionLevel.Optimal; // 如果未在提供程序上设置，则使用此压缩级别
    options.Interceptors.Add(); // 注册自定义 ExceptionInterceptor 拦截器
});

builder.Services.AddGrpcReflection();
builder.Services.AddScoped();
builder.Services.AddScoped();
builder.Services.AddSingleton();
builder.Services.AddDbContext(options => options.UseSqlServer(builder.Configuration.GetConnectionString("CountryService")));

builder.Services.AddCors(o => o.AddPolicy("AllowAll", builder =>
{
    builder.AllowAnyOrigin()
        .AllowAnyMethod()
        .AllowAnyHeader()
        .WithExposedHeaders("Grpc-Status", "Grpc-Message", "Grpc-Encoding", "Grpc-Accept-Encoding");
}));

var app = builder.Build();

app.UseCors("AllowAll");
app.UseGrpcWeb(new GrpcWebOptions { DefaultEnabled = true });
app.MapGrpcReflectionService();
app.MapGrpcService();
app.MapGrpcService();

app.MapGet("/protos", (ProtoService protoService) =>
{
    return Results.Ok(protoService.GetAll());
});

app.MapGet("/protos/v{version:int}/{protoName}", (ProtoService protoService, int version, string protoName) =>
{
    var filePath = protoService.Get(version, protoName);
    if (filePath != null)
        return Results.File(filePath);
    return Results.NotFound();
});

app.MapGet("/protos/v{version:int}/{protoName}/view", async (ProtoService protoService, int version, string protoName) =>
{
    var text = await protoService.ViewAsync(version, protoName);
    if (!string.IsNullOrEmpty(text))
        return Results.Text(text);
    return Results.NotFound();
});

// 运行应用
app.Run();
```

我们的 ASP.NET Core CountryService.gRPC 应用现已准备就绪，可以应对任何情况！

## 清单 11-11 在 `Program.cs` 文件中配置和激活 CORS

## 在 Microsoft Azure 上对 ASP.NET Core gRPC-web 的支持

关于 Microsoft Azure 对 ASP.NET Core gRPC-web 的支持，嗯，这非常简单。只要在 `appsettings.json` 中为 Kestrel 启用了 HTTP/1，就可以托管在以下环境中：

*   一台 Windows 虚拟机或 Linux 虚拟机
*   一个 Windows 应用服务或 Linux 应用服务
*   一个带有 Azure 容器实例 (ACI) 的 Windows Docker 容器
*   一个 Kubernetes 集群

关于 Azure 应用服务的一个小细节：即使你没有在 Kestrel 上配置 HTTP/1，Windows 应用服务也能正常工作，因为应用服务有一个名为 `ASPNetCoreModuleV2` 的模块，它会将 HTTP/2 请求转换为 HTTP/1，这与 Linux 应用服务不同。因此，为了避免出错，并确保无论你是将服务用作 gRPC（后者需要 HTTP/2）还是 gRPC-web（后者不需要 HTTP/2）服务，我都建议你按照清单 11-12 所示，为 Kestrel 同时配置 HTTP/1 和 HTTP/2。

### 清单 11-12 配置 Kestrel 以在 HTTP/1 和 HTTP/2 上运行

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "Kestrel": {
    "EndpointDefaults": {
      "Protocols": "Http1AndHttp2"
    }
  }
}
```

总结

你现在了解了 gRPC-web 与 ASP.NET Core 6 结合使用的优势和局限性，以及如何为任何类型的客户端（无论是基于浏览器的还是非基于浏览器的）公开 gRPC-web 服务。对于后者，你已经看到可以使用客户端和双向流。关于 gRPC-web 与 gRPC 相比的局限性，这并非大问题，因为我们已经调整了服务，使得 gRPC-web 的工作方式几乎与 gRPC 相同。这也让你能够重用 Protobuf 消息，这得益于该语言的实用性。

如果你已经掌握了到目前为止的所有内容，那么你就知道你已经实现了整洁的代码，并学会了在必要时重用现有代码，我指的是那些为了支持 gRPC-web 而无需重写的应用程序层（`BLL`、`DAL`）。当然，还可以做更多，比如封装冗余代码（例如在 gRPC 服务中实现的代码），但出于我已经提到的原因，我不想走得太远。

现在，你已经拥有了使用 gRPC-web 创建各种应用程序的所有工具！在下一章中，我们将通过使用 Angular 创建一个 HTML/JavaScript 应用程序来实践这一点，这是一个有趣的前景！

# 12. 使用 Angular 12 和 gRPC-web 导入和显示数据

本章我们将继续实践 gRPC-web，但方式有所不同。这里我们将稍微跳出 ASP.NET Core 的上下文，站在 Web 浏览器的角度：如何在纯 HTML/JavaScript 应用程序中使用 gRPC-web。在业界，这些应用程序被称为*单页应用程序 (SPA)*。它们的使用颠覆了 Web 行业。在本章中，我们将使用 Angular 12（一个 HTML/JavaScript 开发框架，更准确地说是 TypeScript）与 gRPC-web 结合，你将学习如何执行以下操作：

*   认识使用像 Angular 这样的 SPA 的优势
*   使用 Protoc 生成 TypeScript 存根
*   使用 Improbable 的 gRPC-web 客户端编写数据访问
*   使用 TypeScript、Web Worker 和 gRPC-web 上传数据文件并显示数据
*   使用 TypeScript 和 gRPC-web 管理数据

## SPA 简介

SPA 通过与单体服务器应用程序竞争，彻底改变了 Web 行业。（然而，单体应用程序仍然被广泛使用，并且仍有几年的好日子。）因此，我觉得有必要专门写一章关于使用 gRPC-web 的 SPA。在进一步深入本章之前，我想提醒你 SPA 的工作原理。SPA 是一种可通过单个 HTML 页面访问的 Web 应用程序。其目标是避免为每个用户操作加载新页面，从而简化用户体验。你可能已经明白，浏览器和服务器之间的关系与浏览器和单体服务器应用程序之间的关系有些不同。请求被发送到服务器以检索随后要显示的信息，并且不会从服务器下载其他 HTML 页面。SPA 具有以下优点：

*   HTML/JavaScript/CSS 内容仅加载一次。
*   UI 和要显示的数据之间的分离是清晰的，允许开发人员更好地分配任务，此外，这还极大地便利了后续的维护。
*   在 HTML 页面上执行操作避免了从服务器重新加载整个页面，如果显示大量信息，这可能会很繁琐。显示的责任被转移到客户端，这仍然相当令人愉快（服务器不会计算渲染，从而节省了处理时间）。

然而，SPA 也有缺点：

*   有多少种要显示的信息类型，就有多少对服务器的请求（通过 AJAX 请求），当页面首次加载时，这可能会给服务器带来沉重负担。
*   整个应用程序都是用 JavaScript 编码的，这在出现问题时有时可能难以调试。
*   *搜索引擎优化 (SEO)* 引用很困难，因为同样，整个应用程序都是用 JavaScript 编写的，这无助于 SEO 机器人从其 HTML 内容中解析引用内容。

作为前端开发人员，你可能喜欢也可能不喜欢使用 SPA；我的目标是展示 gRPC-web 可用的所有选项，并让你决定你喜欢哪一个！

SPA 框架相当多，但最流行的是以下几种：

*   Angular
*   ReactJS
*   VueJS

我意识到我可能会让 ReactJS 和 VueJS 的粉丝感到失望，因为我选择使用我最喜欢的框架 Angular 来进行 gRPC-web 演示，但我喜欢 Angular 胜过其他框架有几个原因。首先，它的架构是*模型-视图-视图模型 (MVVM)* 模式，它支持视图和 ViewModel 之间的双向数据绑定，从而在视图和数据之间提供更改传播。我喜欢 Angular 的第二点是它支持依赖注入原则，正如之前在第二章 ASP.NET Core 的上下文中介绍的那样，这是一种将对象和服务类与其依赖项弱耦合的技术。依赖注入非常方便，它使测试你的应用程序变得容易。

我不会进一步详细说明我为什么热爱并选择 Angular。这不是本书的目标。然而，我确实希望本章能让你想要去发现 Angular（如果你还不熟悉它的话），或者至少将我将用 gRPC-web 演示的原则应用到你最喜欢的 SPA 框架上。请注意，如果你已经使用 Angular 或其他类型的 SPA 框架，你将很快理解本章。否则，我强烈建议你在继续阅读本章之前先学习 Angular（特别是 12 版本，即发布的最新版本）的基础知识，以便从中获得最大收益。Google 的官方教程在 `https://angular.io/guide/what-is-angular` 上做得很好，我认为你会喜欢在那里开始你的 Angular 第一步。

在本章中，我将全程使用 Visual Studio Code。虽然我们可以使用 Visual Studio 2022 来开发 Angular 项目，但对于纯 HTML/JavaScript/TypeScript 应用程序，最好使用 Visual Studio Code。Visual Studio 2022 可能非常适合 .NET 应用程序，但对于简单的 HTML/JavaScript/TypeScript 应用程序来说，它显得有些笨重。如果你不熟悉 Visual Studio Code，它非常适合开发 HTML/JavaScript/TypeScript 应用程序，因为它不包含任何不必要的功能。我特别想到的是 Visual Studio 的所有菜单，对我来说，这些菜单在这里是不必要的。Visual Studio Code 也是可定制的。它允许你安装大量插件，以丰富你的开发体验，并支持精确的语言。

## 使用 Protoc 生成 TypeScript 存根

Protoc 又回来了！在第 11 章中，我告诉过你，你不需要学习使用 Protoc 的命令来生成 gRPC 存根。嗯，只要你使用 Visual Studio 生成 C# 存根，这确实是正确的。在这种情况下，我们将用 TypeScript 生成存根（提醒一下，Angular 使用 TypeScript 作为编程语言，所以让我们利用这一点），而唯一的方法是在命令提示符下手动运行命令。

### 下载正确版本的 Protoc 和 Protobuf 已知类型

在此处下载最新版本的 Protoc：`https://github.com/protocolbuffers/protobuf/releases`。在撰写本文时，最新版本是 `3.19.3`。根据你的操作系统（Linux、Windows 或 macOS）选择相应的下载文件。就我而言，我使用的是 64 位 Windows，因此我下载了 `win64.zip` 的 Protoc 文件。你还需要根据你的操作系统下载 `protobufs-all.zip` 或 `.gz` 文件。然后找到 `google/protobuf` 文件夹，将其复制并粘贴到硬盘上的某个位置；我选择直接粘贴到 C 盘根目录下一个名为 `Protobufs` 的文件夹中。此文件夹包含 Protobuf *已知类型*（之前在第 4 章中介绍过）。在将我们的 Protobuf 编译为 TypeScript 时，我们必须通知 Protoc 这些类型的位置，这与在 Visual Studio 中使用 C# 不同；对于后者（使用 Protoc 和所使用的 C# 插件），无需指定这些文件的位置。Protoc 知道在哪里找到它们。回顾第 4 章，这些文件包括：

*   `any.proto`
*   `duration.proto`
*   `empty.proto`
*   `struct.proto`
*   `timestamp.proto`
*   `wrappers.proto`

图 12-1 显示了需要下载的 `.zip` 或 `.gz` 文件。如果你使用 TypeScript，则无需下载红色箭头指向的 JavaScript 版本，但如果你想使用 JavaScript，则需要下载。

![图 12-1](img/506572_1_En_12_Fig1_HTML.jpg)

*图 12-1*

如果你使用的是 64 位 Windows，请下载 `win64` 版本的 Protoc

例如，图 12-2 显示了存储在 `C:\Protobufs\google\protobuf` 文件夹中的 `any.proto` 文件。

![图 12-2](img/506572_1_En_12_Fig2_HTML.jpg)

*图 12-2*

存储在 `C:\Protobufs\google\protobuf` 文件夹中的 `any.proto` 文件

在图 12-1 中，你可能还注意到了指向 Protoc (`protobuf.js`) 的 Linux 和 Windows 版本的两个箭头，它们允许你生成 JavaScript 存根。如果你计划在项目中仅使用 JavaScript，我建议你下载其中一个；否则，请为我们的 Angular 项目下载通用版本的 Protoc，因为 JavaScript 版本无法生成 TypeScript 存根。要创建 TypeScript 存根，我们必须使用通用版本的 Protoc，并向其添加一个插件来实现我们的目标。我建议将 Protoc 注册到 Windows 的 `Path` 变量（环境变量）中，以简化操作。这样你就可以通过名称而不是绝对路径来调用 Protoc。图 12-3 显示了从系统属性面板到 Windows `Path` 变量的流程。

![图 12-3](img/506572_1_En_12_Fig3_HTML.jpg)

*图 12-3*

将 Protoc 注册到 Windows `Path` 变量中

> **注意**
> 
> 像这样注册 Protoc，不会干扰 Visual Studio 在编译 gRPC 项目时使用的 Protoc 版本。Visual Studio 使用其自己的版本。

### 下载 ts-protoc-gen 插件

Protoc 需要 `ts-protoc-gen` 插件才能生成 TypeScript 存根。在你自行创建名为 `CountryWiki.Angular` 的 Angular 应用骨架后，请下载以下 NPM 包：

```
npm install ts-protoc-gen --save-dev
```

npm install ts-protoc-gen

如果你想阅读此包的完整文档，请访问 GitHub 仓库：[`https://github.com/improbable-eng/ts-protoc-gen`](https://github.com/improbable-eng/ts-protoc-gen)。

别担心，我将在本章稍后向你展示如何正确使用它。

## 下载 Improbable 的 gRPC-web 库和 Google Protobufs 库

为了准备好使用你生成的存根，请下载以下 NPM 包：

```
npm install @improbable-eng/grpc-web

npm install @types/google-protobuf

npm install google-protobuf
```

你猜对了，`@improbable-eng/grpc-web` 是 Improbable 的 gRPC-web 客户端，我在第 10 章中建议你选择它。至于 `google-protobuf` 包，它允许你序列化/反序列化消息。如果你不下载它，gRPC-web 客户端将无法工作。最后，`@types/google-protobuf` 包含了 `google-protobuf` 包中类的 TypeScript 类型定义。

## 执行 Protoc 命令

在本项目中，我们将复用第 11 章中用于浏览器的相同 Protobuf 文件（即 `country.browser.proto` 和 `country.shared.proto` 文件），建议你将它们放入 `protos` 目录下的 `v1` 子目录中；尽管这是一个简单的 Angular/TypeScript 项目，但我喜欢将目录和文件结构组织得井井有条。图 12-4 展示了 `protos/v1` 文件夹中的文件排列情况。

![](img/506572_1_En_12_Fig4_HTML.jpg)

图 12-4

将 Protobuf 文件存储在 `protos/v1` 文件夹中

如图 12-4 所示，我还创建了其他文件夹来存放代码。随着项目的推进，我会逐一解释它们。

现在，我们先关注 `generated` 文件夹。该文件夹将包含由 Protoc 生成的所有存根。要在此文件夹中生成存根，请在终端（例如 Visual Studio Code 终端）中，从 `src` 项目文件夹执行以下命令：

```
protoc --plugin=protoc-gen-ts="{ABSOLUTE_PATH}/node_modules/.bin/protoc-gen-ts.cmd"

--js_out="import_style=commonjs,binary:./app/generated"

--ts_out="service=grpc-web:./app/generated" country.browser.proto country.shared.proto

--proto_path="{ABSOLUTE_PATH}/src/protos/v1"

--proto_path="C:/Protobufs"
```

`ABSOLUTE_PATH` 是 `node_modules` 和 Protobuf 文件的绝对路径。在 Windows 上，此路径必须是绝对路径。在 Linux 上，可以是相对路径。包含 `protoc-gen-ts` 文件插件的路径在 Windows 上必须包含 `.cmd` 扩展名，因为在此操作系统上 `protoc-gen-ts` 是一个 CMD 文件。在 Linux 上，则无需扩展名。`./app/generated` 是生成存根的文件夹。请确保在执行命令之前，该 `generated` 文件夹*已经存在*，因为如果它不存在，Protoc *不会自动创建它*。然后，用空格分隔所有你想要编译的 Protobuf 文件（即使是被其他文件包含的文件也要列出）。例如，我们需要 Protoc 编译 `country.shared.proto` 文件，即使它已被包含在 `country.browser.proto` 文件中。这是*强制性的*，因为如果你没有将 `country.shared.proto` 文件添加到编译命令中，生成的存根将*无法编译*。它们需要引用该文件。

最后，有两个 `--proto_path` 指令：第一个（`src/protos/v1`）告诉 Protoc 在哪里找到要编译的 Protobuf 文件，第二个（`C:/Protobufs`）告诉 Protoc 在哪里找到 Well-Known Type 的 Protobuf 文件。如果你没有使用任何 Well-Known Types，则无需在命令中添加它们的路径。该命令应能正确生成存根，如图 12-5 所示。

![](img/506572_1_En_12_Fig5_HTML.jpg)

图 12-5

生成的存根

添加到编译中的每个 Protobuf 文件都会生成以下文件：

*   `{ProtobufName}_pb_services.d.ts`：`{ProtobufName}` 客户端的 TypeScript 定义
*   `{ProtobufName}_pb_services.js`：`{ProtobufName}` 客户端的 JavaScript 实现
*   `{ProtobufName}_pb.d.ts`：`{ProtobufName}` 消息的 TypeScript 定义
*   `{ProtobufName}_pb.js`：`{ProtobufName}` 消息的 JavaScript 实现

对于仅包含消息的 `country.shared.proto` 文件，生成的 `country.shared_pb.d.ts` 和 `country.shared_pb_service.d.ts` 文件将为空。

一旦文件生成完毕，我可以向你保证，最复杂的任务已经完成。使用 Improbable 库来消费生成的客户端将非常简单，我将在下一节中向你展示。

## 使用 Improbable 的 gRPC-web 客户端编写数据访问

编写 gRPC-web 客户端很容易。Improbable 提供了一个通用函数来管理一元调用和服务器流式调用，即 `grpc.invoke` 方法。该方法以静态方式调用（它会负责在内部实例化一个 gRPC-web 客户端），并接受以下参数：

```typescript
grpc.invoke(methodDescriptor: MethodDescriptor, props: InvokeRpcOptions)
```

`MethodDescriptor` 是你想要调用的方法的 TypeScript 定义。该方法定义在生成的 `{ProtobufName}_pb_services.d.ts` 文件中。它是 gRPC-web 服务定义的一个属性。图 12-6 展示了 `CountryServiceBrowser`、其 RPC 函数定义，并以 `CountryServiceBrowserCreate` RPC 定义为例进行了高亮显示。

![](img/506572_1_En_12_Fig6_HTML.jpg)

图 12-6

`CountryServiceBrowser` 及其定义，以及 `CountryServiceBrowserCreate` RPC 函数定义示例

如果你想调用 `CountryServiceBrowserCreate` RPC 函数，`MethodDescriptor` 参数的值将是 `CountryServiceBrowser.Create`。

第二个参数 `InvokeRpcOptions` 具有以下属性：

*   `host`，一个表示服务器 URI 的字符串；例如，`https://localhost:5001`。
*   `request`，要发送到服务器的 Protobuf 消息；例如，`new Empty()`。
*   `metadata`，要发送到服务器的 Trailers；例如，`new grpc.Metadata({"TrailerKey": "TrailerValue"})`。
*   `onHeaders`，一个处理从服务器接收到的 Headers 的回调函数；例如，`(headers: grpc.Metadata) => { const headersValue = headers.get("HeaderKey"); }`。
*   `onMessage`，一个处理从服务器接收到的消息的回调函数；例如，`(countryReply: CountryReply) => { const country = countryReply.toObject(); }`。请注意，从服务器接收到的任何消息都需要使用 `ToObject` 方法进行反序列化，该方法在每个消息定义中都有定义。此回调函数在一元调用中只被调用一次，而在服务器流式调用中，每次收到消息时都会被调用。
*   `onEnd`，一个在调用结束时被调用的回调函数，允许处理来自服务器的响应，例如 gRPC 状态、Trailers 以及任何字符串消息；例如，`(code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata, endMessage: String) => { if (code !== grpc.Code.OK) { ... } else { ... } }`。
*   `transport`，可选参数，允许将浏览器 cookie 与跨域请求一起发送到服务器；例如，`grpc.CrossBrowserHttpTransport({ withCredentials: true });`。本章不会使用 `transport` 属性，如果你想了解更多信息，可以阅读以下文档：[`https://github.com/improbable-eng/grpc-web/blob/master/client/grpc-web/docs/transport.md`](https://github.com/improbable-eng/grpc-web/blob/master/client/grpc-web/docs/transport.md)。
*   `debug`，可选参数，允许客户端在浏览器的调试控制台中打印调试信息。

请注意，`grpc.invoke()` 方法返回一个名为 `Request` 的对象，该对象包含一个名为 `close` 的方法。调用该方法（如下所示）将关闭与服务器的连接并取消请求：

```javascript
const request = grpc.invoke(…, …);

request.close()
```

清单 12-1 展示了实现 `CountryService` 的 `CountryService.ts` 文件，该服务可通过依赖注入在任何 Angular 组件中使用。

```typescript
import { grpc } from "@improbable-eng/grpc-web";

import { Empty } from "google-protobuf/google/protobuf/empty_pb";

import { CountryServiceBrowser } from "../generated/country.browser_pb_service";

import { CountriesCreationRequest, CountryCreationReply, CountryIdRequest, CountryReply, CountryUpdateRequest } from "../generated/country.shared_pb";

import { CountryCreationModelMapper } from "../mappers/countryCreationModelMapper";

import { CountryReplyMapper } from "../mappers/countryReplyMapper";

import { CountryCreationModel } from "../models/countryCreationModel";

import { CountryModel } from "../models/countryModel";

import { environment } from '../../environments/environment';

import { Injectable } from "@angular/core";

import { CountryUpdateModel } from "../models/countryUpdateModel";

import { UploadResultModel } from "../models/uploadResultModel";

@Injectable()

export class CountryService {

public GetAll(countries: CountryModel[]): void {

grpc.invoke(CountryServiceBrowser.GetAll, {

request: new Empty(),

host: environment.host,

onMessage: (countryReply: CountryReply) => {

let country = new CountryModel();

CountryReplyMapper.Map(country, countryReply.toObject())

countries.push(country);

},

onEnd: (code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata) => this.onEnd(code, msg, trailers, "所有国家/地区已下载完成")

});

}

public Create(countriesToCreate: CountryCreationModel[], uploadResult: UploadResultModel, callback: Function): void {

let countriesCreationRequest = new CountriesCreationRequest();

CountryCreationModelMapper.Maps(countriesCreationRequest, countriesToCreate);

grpc.invoke(CountryServiceBrowser.Create, {

request: countriesCreationRequest,

host: environment.host,

onEnd: (code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata) => {

uploadResult.isProcessing = false;

callback();

this.onEnd(code, msg, trailers, "所有国家/地区已创建完成")

}

});

}

public Delete(id: number): void {

let request = new CountryIdRequest();

request.setId(id);

grpc.invoke(CountryServiceBrowser.Delete, {

request: request,

host: environment.host,
```

# CountryService 的实现

```
onEnd: (code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata) => this.onEnd(code, msg, trailers, 'ID 为 ${id} 的国家/地区已删除')

});

}

public Get(id: number, country: CountryModel): void {

let request = new CountryIdRequest();

request.setId(id);

grpc.invoke(CountryServiceBrowser.Get, {

request: request,

host: environment.host,

onMessage: (countryReply: CountryReply) => {

CountryReplyMapper.Map(country, countryReply.toObject());

},

onEnd: (code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata) => this.onEnd(code, msg, trailers, 'ID 为 ${id} 的国家/地区已成功找到')

});

}

public Update(countryUpdateModel: CountryUpdateModel): void {

let request = new CountryUpdateRequest();

request.setId(countryUpdateModel.id);

request.setDescription(countryUpdateModel.description);

grpc.invoke(CountryServiceBrowser.Update, {

request: request,

host: environment.host,

onEnd: (code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata) => this.onEnd(code, msg, trailers, 'ID 为 ${countryUpdateModel.id} 的国家/地区已成功更新')

});

}

private onEnd(code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata, endMessage: String): void  {

if (code == grpc.Code.OK) {

console.log(endMessage)

} else {

console.log('遇到错误状态: ${grpc.Code[code]}');

if (msg) {

console.log('消息: ${msg}');

}

trailers.forEach(trailer => {

console.log('包含尾部信息 ${trailer}: ${trailers.get(trailer)}');

});

}

}
```

这段代码相当直观，但我将逐一解释每个函数。首先，我实现了一个通用的 `onEnd` 方法，用于执行日志记录，并接收日志消息、gRPC 状态、Trailers 以及从服务器接收到的字符串消息作为参数。这个 `onEnd` 方法在每个服务方法中的行为都相同。这就是为什么我创建了一个通用方法，并在下面的每个服务中重复使用它。

*   `GetAll()` 接收一个 `CountryModel` 数组作为参数。由于 `grpc.invoke` 方法不返回任何消息，我们必须通过引用传递一个数组，并在 `onMessage` 方法中填充它。请记住，数组是引用类型。我在这里使用了一个静态映射器 `CountryReplyMapper.Map`，它将 `CountryReply` 消息映射到 `CountryModel`。稍后我会向你展示它的签名。

*   `Create()` 接收一个 `CountryCreationModel` 数组作为参数，该数组表示要发送到服务器的国家/地区。它还接收一个 `UploadResultModel`，该模型在 `onEnd` 方法中通过引用填充，并将指示上传是否完成。第三个参数是一个 `Function`，它将在 `onEnd` 方法中执行，并作为上传完成后的回调函数。稍后我会提供更多细节。静态方法 `CountryCreationModelMapper.Maps` 会将 `CountryCreationModel` 数组映射到 `CountriesCreationRequest` 的实例。

*   `Delete()` 接收一个 Id 作为参数，即要发送到服务器的国家/地区 ID。根据此 Id 将实例化一个 `CountryIdRequest` 对象。你可能已经注意到，后者是一个 Protobuf 消息，并为消息中需要设置的每个属性公开了 `set{property}` 方法。这里的 `setId` 用于设置 `CountryIdRequest` 的 `Id` 属性。

*   `Get()` 接收要检索的国家/地区 ID 和一个通过引用填充的 `CountryModel` 作为参数。设置 `CountryIdRequest` 消息的原理与之前相同。静态方法 `CountryReplyMapper.Map` 将 `CountryReplyModel` 对象映射到通过引用传递的 `CountryModel` 对象。

*   `Update()` 接收一个 `CountryUpdateModel` 对象作为参数，该对象将按照前面描述的方式映射到 `CountryUpdateRequest` 消息。

让我们看看此 `CountryService` 中使用的模型。清单 12-2 显示了 `Create()` 方法使用的 `UploadResultModel` 类。后者继承自 `ActionResultModel`，其中包含报告用户在应用内执行操作状态所需的数据（布尔值 `success` 和字符串 `errorMessage` 属性）。`UploadResultModel` 更加具体，它添加了 `payload` 属性（将包含从文件上传的数据，即 `CountryCreationModel` 对象数组）和布尔值 `isProcessing` 属性（将指示数据上传是否正在进行）。请注意，像 `CountryCreationModel` 和 `ActionResultModel` 这样的依赖项将在清单 12-2 之后进一步描述。

```typescript
import { ActionResultModel } from "./actionResultModel";
import { CountryCreationModel } from "./countryCreationModel";

export class UploadResultModel extends ActionResultModel {
  payload: CountryCreationModel[];
  isProcessing: boolean;
}
```

清单 12-2 `UploadResultModel` 类

清单 12-3 显示了 `UploadResultModel` 类继承的 `ActionResultModel` 类。

```typescript
export class ActionResultModel {
  success: boolean;
  errorMessage: String;
}
```

清单 12-3 `ActionResultModel` 类

清单 12-4 和清单 12-5 分别显示了 `CountryService` 类使用的 `CountryModel` 类和 `UpdateCountryModel` 类。

```typescript
export class CountryModel {
  id: number;
  name: String;
  description: String;
  capitalCity: String;
  anthem: String;
  languages: String[];
  flagUri: String;
}
```

代码清单 12-4 `CountryModel` 类

```typescript
export class CountryUpdateModel {
  id: number;
  description: string
}
```

清单 12-5 `UpdateCountryModel` 类

## 使用 TypeScript、Web Worker 和 gRPC-web 上传数据文件并显示数据

现在，让我们来看一个非常“热门”的内容。请记住，我在 `CountryService` 类中使用了 `CountryCreationService` 类，该类用于表示从 JSON 文件创建的国家对象。这个类有一个特殊的行为。在编写本章时，我发现了一个优秀的 TypeScript 库，它允许通过数据验证来填充 `CountryCreationModel` 对象。我决定在本章中介绍这个库，因为我觉得它用起来很有趣（而且非常实用）。这个库名为 `ts-json-object`，可以通过以下命令下载：

```
npm install ts-json-object
```

这个库使用起来非常简单。`ts-json-object` 库允许你在属性声明上添加注解，例如，指示某个属性是必填的。否则，你想要填充的对象的实例化将会失败。为了让这一切正常工作，`CountryCreationModel` 类必须继承自 `JSONObject` 类。后者会为 `CountryCreationModel` 类创建一个特殊的构造函数，该构造函数接受一个匿名对象作为参数，这个匿名对象将被映射到你想要填充的属性上。代码清单 12-6 展示了带有必填类型注解的 `CountryCreationModel` 类。

```typescript
import {JSONObject} from 'ts-json-object'

export class CountryCreationModel extends JSONObject {

@JSONObject.required

name: string;

@JSONObject.required

description: string;

@JSONObject.required

capitalCity: string;

@JSONObject.required

anthem: string;

@JSONObject.required

flagUri: string;

@JSONObject.required

languages: number[];

}
```

代码清单 12-6 `CountryCreationModel` 类及其注解

例如，如果 `description` 和/或任何其他属性缺失，将会引发异常。这意味着验证将在 `CountryCreationModel` 类实例化时执行。代码清单 12-7 展示了在实例化 `CountryCreationModel` 类时缺少属性的情况。

```javascript
var countryCreationModel = new CountryCreationModel({"name":"Canada", capitalCity:"Ottawa", "anthem":"Oh Canada !"}); // 引发异常
```

代码清单 12-7 实例化一个缺少属性的 `CountryCreationModel` 对象

最后，关于数据访问，代码清单 12-8 和代码清单 12-9 分别展示了静态映射器类 `CountryCreationMapper` 和 `CountryReplyMapper`。它们非常直观，因此我在这里不再赘述。

```typescript
import { CountriesCreationRequest, CountryCreationRequest } from "../generated/country.shared_pb";

import { CountryCreationModel } from "../models/countryCreationModel";

export class CountryCreationModelMapper {

public static Map(countryCreationRequest: CountryCreationRequest, countryCreationModel: CountryCreationModel) {

if(!countryCreationModel)

return;

countryCreationRequest.setName(countryCreationModel.name);

countryCreationRequest.setDescription(countryCreationModel.description);    countryCreationRequest.setAnthem(countryCreationModel.anthem);    countryCreationRequest.setCapitalcity(countryCreationModel.capitalCity);    countryCreationRequest.setFlaguri(countryCreationModel.flagUri);

countryCreationRequest.setLanguagesList(countryCreationModel.languages);

}

public static Maps(countriesCreationRequest: CountriesCreationRequest, countriesCreationModel: CountryCreationModel[]) {

if(!countriesCreationModel)

return;

countriesCreationModel.map(x => {

let countryCreationRequest = new CountryCreationRequest();

CountryCreationModelMapper.Map(countryCreationRequest, x)

countriesCreationrequest.addCountries(countryCreationRequest);

});

}

}
```

代码清单 12-8 `CountryCreationMapper` 类

```typescript
import { CountryReply } from "../generated/country.shared_pb";

import { CountryModel } from "../models/countryModel";

export class CountryReplyMapper {

public static Map(country: CountryModel, countryReply: CountryReply.AsObject) {

if (country === null || countryReply === null)

return;

country.id = countryReply.id;

country.name = countryReply.name;

country.description = countryReply.description;

country.capitalCity = countryReply.capitalcity;

country.flagUri = countryReply.flaguri;

country.anthem = countryReply.anthem;

country.languages = countryReply.languagesList;

}

}
```

代码清单 12-9 `CountryReplyMapper` 类

现在，我们已经准备好通过 `gRPC-web` 服务管理数据，并专注于上传文件表单以及用于验证上传数据的 `Web Worker`。

首先，我们来编写 HTML 表单和 HTML 表格，用于显示我们维基百科中的国家列表。*app* 组件（`app.component.html` 和 `app.component.ts`）是应用的入口点，我们将在此处编写 HTML 代码。请注意，我展示的代码将保持基础水平，因为本书并非专门介绍 Angular。这样，即使你不是 Angular 的资深开发者，也能轻松理解这些代码。

HTML 组件的第一部分是一个简单的表单，允许用户上传 JSON 类型的文件。对文件的验证将在管理此 HTML 表单的 TypeScript 代码中完成。`onChange()` 方法将检测上传的文件，当用户点击“上传”按钮时，TypeScript 代码中的 `onUpload()` 函数将处理文件上传。接着，我们有两种类型的消息需要显示给用户。第一种指示上传是否成功，第二种显示上传的文件是否仍在处理中。

组件的第二部分以表格形式显示国家列表，包含所有属性以及两个按钮：一个用于修改国家信息，另一个用于删除。

清单 12-10 展示了用于显示国家列表并上传文件以填充该列表的 app 组件的 HTML 部分。

```html
CountryWiki.Angular

上传国家数据（仅限 JSON）：

上传

{{uploadResult.errorMessage}}

文件上传正在进行中...

ID

名称

描述

首都

国歌

官方语言

国旗

编辑

删除
```

### 清单 12-10

`app.component.html` 文件

```
{{country.id}}

{{country.name}}

{{country.description}}

{{country.capitalCity}}

{{country.anthem}}

{{country.languages.join(', ')}}

更新
删除
```

`app` 组件中的 `TypeScript` 代码同样相当简单。

`ngOnInit()` 方法在组件加载时填充国家列表（回想一下，`countries` 属性是通过引用填充的），而 `onChange()` 方法则获取上传的文件。`onUpdate` 方法简单地重定向到 `edit` 组件，而 `onDelete()` 方法则删除一个国家并自动刷新（得益于 Angular 的数据绑定）。国家列表的更新无需重新调用 RPC `GetAll` 端点，从而节省了一次服务器调用，因此服务器端的性能提升显著。`onUpload()` 方法检索上传的文件，并通过 `postMessage()` 方法将其发送给 `Web Worker`，`Web Worker` 将验证并解析该文件（稍后我们会回到这一点），然后通过 `onmessage` 事件接收验证状态（即 `UploadResultModel` 的实例）以及从文件中解析出的国家列表，这些数据已准备好通过 `gRPC-web` 发送到服务器。如果上传成功，将通过传递给 `CountryService` 服务的 `Create()` 方法的回调函数刷新国家列表（我之前已经向你介绍过这个服务）。这个回调最终只是简单地调用 `CountryService` 服务的 `GetAll()` 方法。最后，`isProcessing`（发送到服务器）和 `isUploading`（上传文件）的操作状态会被更新。请注意，`CountryService` 服务是通过依赖注入的方式注入的，这是 Angular 框架所允许的。清单 12-11 展示了 `app.component.ts` 文件的实现。请注意，本节末尾的项目结构将向你展示文件的存放位置。我按照类的职责创建了文件夹：`services`、`models` 等。

### 清单 12-11

`app.component.ts` 文件实现

```typescript
import { Component, OnChanges, OnInit, SimpleChanges } from '@angular/core';

import { UploadResultModel } from './models/uploadResultModel';

import { CountryModel } from './models/countryModel';

import { CountryService } from './services/countryService';

import { Router } from '@angular/router';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  public title = 'CountryWiki.Angular';
  public countries: CountryModel[] = [];
  public errorMessage: string = null;
  public uploadResult: UploadResultModel = null;
  public isUploading: boolean = false;
  private _file: File = null;

  constructor(private _countryService: CountryService, private _router: Router) {
  }

  public ngOnInit() {
    this._countryService.GetAll(this.countries);
  }

  public onChange(event: Event): void {
    const target = event.target as HTMLInputElement;
    this._file = (target.files as FileList)[0];
  }

  public onUpload(): void {
    this.isUploading = this._file != null;
    const worker = new Worker(new URL('./workers/upload-file.worker', import.meta.url));
    worker.onmessage = ({ data }) => {
      this.uploadResult = data;
      if (this.uploadResult.success) {
        this._countryService.Create(this.uploadResult.payload, this.uploadResult, () => {
          this.countries = [];
          this._countryService.GetAll(this.countries);
        });
      } else {
        this.uploadResult.isProcessing = false;
      }
      this.isUploading = false;
      this._router.navigate(['']);
    };
    worker.postMessage(this._file);
  }

  public onUpdate(id: number): void {
    this._router.navigate(['edit', id]);
  }

  public onDelete(country: CountryModel): void {
    this._countryService.Delete(country.id);
    this.countries = this.countries.filter(c => c !== country);
  }
}
```

现在，让我们来实现 `Web Worker`。我们将其命名为 `upload-file.worker`。

提醒一下，`Web Worker` 会异步读取上传的文件（`onloadend` 事件在文件完全读取后触发），验证其格式，并解析其内容，如果成功，则返回一个 `CountryCreationModel` 对象列表。由于根据文件大小，此任务可能耗时较长，因此对于这类在后台运行且不会阻塞 UI 的任务，最好使用 `Web Worker`。此 `Web Worker` 还会在验证文件内容和格式时返回正确的错误消息。正如我之前指出的，使用 `ts-json-object` 需要进行错误处理，这就是为什么我将 `CountryCreationModel` 对象的实例化封装在 `try`/`catch` 块中，如果验证失败，可能会生成异常。最后，你是否想知道为什么我们不在此处调用 `gRPC-web` 客户端？遗憾的是，`gRPC-web` 客户端需要使用 `Window` 对象才能运行，而 `Web Worker` 无法访问该对象。这很遗憾，但我们已经将大部分任务（文件的读取和解析）转移到了 `Web Worker` 中，这已经很不错了。清单 12-12 展示了 `Web Worker` 的实现。

### 清单 12-12

`upload-file.worker.ts` 文件实现

```typescript
import { CountryCreationModel } from "../models/countryCreationModel";
import { UploadResultModel } from "../models/uploadResultModel";

addEventListener('message', ({ data }) => {
  const file = data as File;
  const reader = new FileReader();
  let result:UploadResultModel = {
    success:false,
    errorMessage: "",
    payload: null,
    isProcessing: true
  };
  let ext = file.name.substr(file.name.lastIndexOf('.') + 1);

  if (ext === "json" && file.type === "application/json") {
    // 读取文件
    reader.onloadend = e => {
      try{
        let content = JSON.parse(reader.result.toString());
        result.success = true;
        result.payload = (content as any[]).map(x => new CountryCreationModel(x));
```

## 清单 12-12

`upload-file.worker.ts` 的实现

```
catch {
    result.errorMessage = "无法解析文件或文件为空";
} finally {
    postMessage(result);
}
reader.readAsText(file);
} else {
    result.errorMessage = "仅允许上传 JSON 文件";
    postMessage(result);
});
```

如果按原样执行此代码，并尝试上传非 JSON 文件，则会显示相应的错误消息，如图 12-7 所示。

![img/506572_1_En_12_Fig7_HTML.jpg](img/506572_1_En_12_Fig7_HTML.jpg)

**图 12-7** 尝试上传非 JSON 文件时显示的正确错误消息

如果上传了 JSON 文件，但 JSON 文件架构不符合预期，则会显示相应的错误消息，如图 12-8 所示。

![img/506572_1_En_12_Fig8_HTML.jpg](img/506572_1_En_12_Fig8_HTML.jpg)

**图 12-8** JSON 文件不符合预期时显示的正确错误消息

> **注意**
>
> 出于我在第 9 章中解释的原因，我将仅向您展示如何在 TypeScript 的客户端验证数据。但是，正如我之前提到的，在客户端和服务器端都验证数据始终是一个好习惯。

如果文件满足要求，其数据将通过 gRPC-web 上传，并显示正确的消息，如图 12-9 所示。

![img/506572_1_En_12_Fig9_HTML.png](img/506572_1_En_12_Fig9_HTML.png)

**图 12-9** JSON 文件正确上传时显示的正确信息消息

然后，如果服务器端没有发生错误，国家列表应如图 12-10 所示显示。

![img/506572_1_En_12_Fig10_HTML.jpg](img/506572_1_En_12_Fig10_HTML.jpg)

**图 12-10** 上传成功，国家列表正确显示

我们通过 gRPC-web 实现了向服务器发送和检索数据。删除数据很简单，工作方式相同：向服务器发送删除国家的请求，然后刷新列表。我们剩下的唯一任务是创建编辑国家的功能。

## 使用 TypeScript 和 gRPC-web 管理数据

基于上一节中的相同原理，即我们将通过 JavaScript 事件检测编辑组件上修改的元素。此编辑组件将允许修改国家的描述。一旦检测到修改后的描述，它将被验证，如果成功则发送到服务器。让我们更详细地了解一下。

`ngOnInit()` 方法拦截路由参数 `Id`，该参数对应于要修改的国家的 `Id`。然后调用 `CountryService` 类的 `Get()` 方法来检索要更改的国家的描述，并将其显示在 HTML 的文本区域中。`onChange()` 方法将检测在文本区域上所做的修改。当用户单击“更新”按钮时，将使用 `onUpdate()` 方法进行修改验证。此方法验证描述是否至少 20 个字符且最多 200 个字符。如果验证失败，将向用户指示错误消息。否则，将使用 `CountryService` 类的 `Update()` 方法将修改发送到服务器。最后，页面将使用最近更新的国家列表进行刷新。

这个例子很基础，但有效地演示了如何使用 gRPC-web 执行 CRUD 操作，清单 12-13 展示了这一点。

## 清单 12-13

`edit.component.html` 的实现

```html
编辑国家 - {{country.name}}

{{country.description}}

{{actionResult.errorMessage}}

更新
```

清单 12-14 显示了 `edit.component.ts` 文件中的 TypeScript，它管理清单 12-13 中的 HTML 代码。

## 清单 12-14

`edit.component.ts` 文件的实现

```typescript
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from "@angular/router";
import { ActionResultModel } from '../models/actionResultModel';
import { CountryModel } from '../models/countryModel';
import { CountryUpdateModel } from '../models/countryUpdateModel';
import { CountryService } from '../services/countryService';

@Component({
    selector: 'app-edit',
    templateUrl: './edit.component.html',
    styleUrls: ['./edit.component.css']
})
export class EditComponent implements OnInit {
    public country: CountryModel = new CountryModel();
    public actionResult: ActionResultModel = null;
    private static readonly _errorValidationMessage = "描述必须在 20 到 200 个字符之间";

    constructor(private _countryService: CountryService,
        private _route: ActivatedRoute,
        private _router: Router) {
    }

    ngOnInit(): void {
        this._route.params.subscribe(p => {
            let id = p["id"] as number;
            this._countryService.Get(id, this.country);
        });
    }

    public onChange(event: Event): void {
        let description = event as unknown as string;
        this.country.description = description;
    }

    public onUpdate(): void {
        if (this.country.description.length > 200 || this.country.description.length < 20) {
            this.actionResult = ({
                success: false,
                errorMessage: EditComponent._errorValidationMessage
            });
        } else {
            this.actionResult = ({
                success: true,
                errorMessage: ""
            });
            this._countryService.Update(({
                id: this.country.id,
                description: this.country.description
            }));
            this._router.navigate(['']).then(() => {
                window.location.reload();
            });
        }
    }
}
```

### 总结

在本章中，我仅提供了基本的 CRUD 操作以保持内容简洁，确保每位读者都能理解 gRPC-web 和 Angular。我尝试教会你如何用 TypeScript 生成存根并使用 gRPC-web 库。这是本章的主要挑战，坦白说，由于缺乏使用 Protoc 生成 TypeScript 存根的清晰文档，这一章是全书最难写的部分。不过，我非常享受撰写本章的过程，希望你也同样享受阅读。我们一起走出了一条不同寻常的道路，本章内容与本书其他章节略有不同，希望这能激发你使用 gRPC-web 与 TypeScript 及 SPA 框架的兴趣。我们下一章再见，届时将讨论 ASP.NET Core gRPC 中基于 OpenId Connect 的身份验证管理。

# 第五部分 安全

## 13. 使用 OpenId Connect 保护你的应用程序

在结束本书之前，我必须和你谈谈安全性。安全在应用程序中至关重要，我的意思是几乎所有应用都需要一种机制来识别试图在应用中执行操作的用户。这被称为身份验证（authentication），不应与授权（authorization）混淆。授权是一种允许向已认证用户授予权限的机制，即允许用户执行未授权用户无法执行的特定操作。在本章中，你将学习以下内容：

*   描述 OpenId Connect
*   配置 ASP.NET Core
*   使用带 JWT 的 gRPCurl 和 gRPCui
*   使用带 JWT 的 C# 客户端
*   使用带 JWT 的 gRPC-web 客户端
*   在服务端获取用户身份

### OpenId Connect 简介

OpenId Connect 是一种构建在 OAuth 2.0 协议之上的身份识别标准，而 OAuth 2.0 本身是一种授权协议。OpenId Connect 基于委托用户身份验证的原则工作：使用 OpenId Connect 时，这一责任被委托给第三方服务。该服务通过协议确保用户已通过身份验证，因此受 OpenId Connect 保护的应用程序并不知道身份验证是如何执行的。

由于完全独立于应用程序，这种身份验证系统可以横向扩展并跨多个应用复用，从而实现单一身份验证。这正是单点登录（SSO）原则的定义。最终我们得到三个参与者之间的交互：

1.  客户端，例如一个 Web 应用
2.  身份提供者
3.  受保护资源

图 13-1 展示了这三个参与者之间的关系。

![图 13-1 OpenId Connect 中三个参与者之间的关系](img/506572_1_En_13_Fig1_HTML.jpg)

客户端向服务提供者进行身份验证，服务提供者会签发一个 JSON Web 令牌（JWT），用于访问受保护资源。该资源通过从身份提供者检索元数据来验证收到的令牌，以确认身份提供者是该 JWT 的签发者。元数据仅检索一次，之后应用程序即可自主验证 JWT。JWT 是一个 JSON 对象，附带签名和密钥引用，用于验证签名。整个内容经过 Base64 编码，三个部分由点号分隔。它们按以下方式组合：密钥引用、JSON 对象，然后是签名。下一节我将展示一个示例。RFC 标准将 JSON Web Token 描述为互联网工程任务组（IETF）提出的标准（RFC 7519），可在此地址查阅：[https://datatracker.ietf.org/doc/html/rfc7519](https://datatracker.ietf.org/doc/html/rfc7519)。

这个介绍很简短。目标不是深入教授 OpenId Connect，而是帮助你理解基本原理——最低限度的知识，以便你能在 ASP.NET Core 中使用 OpenId Connect 作为身份验证手段。如果你想了解更多关于 OpenId Connect 的内容，可以查阅该协议的官方文档：[https://openid.net/connect/](https://openid.net/connect/)。

要使用 OpenId Connect 配置 ASP.NET Core，我们必须有一个身份提供者来实现目标。你可能不知道，很多应用都在使用 OpenId Connect，我想你已经知道最常用的身份提供者：

*   Facebook
*   Google
*   Apple
*   Microsoft（较少使用）

图 13-2 展示了 [https://www.canva.com](https://www.canva.com) 网站提供的不同提供者身份验证选项。

![图 13-2 Canva.com 使用 Google、Facebook 和 Apple 作为 OpenId Connect 提供者](img/506572_1_En_13_Fig2_HTML.jpg)

在本章的代码示例中，我将使用基于 Azure Active Directory 的 Microsoft 身份验证平台。不过，我不会深入其配置细节。我将展示如何配置 ASP.NET Core，身份验证部分将由你自行完成。Azure Active Directory 和 OpenId Connect 都是庞大的主题。为了避免偏离主要焦点，我建议你在此处了解更多关于 Microsoft 身份平台的信息：[https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-protocols](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-protocols)。如果你想快速上手，可以按照我的教程在 Microsoft Azure 上设置 OpenId Connect：[https://anthonygiretti.com/2018/02/28/using-openidconnect-with-azure-ad-angular5-and-webapi-core-introduction/](https://anthonygiretti.com/2018/02/28/using-openidconnect-with-azure-ad-angular5-and-webapi-core-introduction/)。

**注意**
在本章中，我假设你能从提供者处获取到作为 Bearer 令牌使用的 `access_token` JWT。我的所有示例都将展示如何将其传递给各自的客户端。我也不会在此讨论 `id_token` 和 `refresh_token`。这些内容已在之前的教程中解释过。

### 配置 ASP.NET Core

在 ASP.NET Core 中配置 gRPC 应用程序的方式，与任何其他 ASP.NET Core 配置完全相同，无论使用何种框架进行令牌验证。例如，以下配置同样适用于 Web API 或其他场景。首先，使用以下命令安装所需的 NuGet 包：

```
Install-Package Microsoft.AspNetCore.Authentication.JwtBearer
```

然后，在你的 `GlobalUsings.cs` 文件中添加以下 `using` 语句：

```
global using Microsoft.AspNetCore.Authentication.JwtBearer;
```

## 配置并激活身份验证和授权

完成后，转到`Program.cs`文件，配置并激活身份验证和授权。

配置需要几行代码：

### 添加身份验证
*   `AddAuthentication()`扩展方法：允许通过使用`JwtBearerDefaults.AuthenticationScheme`值来定义基于JWT的身份验证。
*   `AddJwtBearer()`扩展方法：允许设置`Authority`（即身份验证服务器地址）和`Audience`（即JWT所针对的目标应用程序）。这两个值都由你选择的身份提供者提供。然后，我们将配置用于验证JWT的参数：`ValidateLifetime`和`ValidateIssuer`，两者都设置为`True`；以及`Clockskew`，用于管理JWT颁发者与应用程序之间的时间差，将设置为5分钟。换句话说，后者允许JWT过期时间戳与应用程序之间存在5分钟的时间差，令牌的生命周期在此时间差内仍被视为有效。

### 添加授权
*   `AddAuthorization()`扩展方法：允许通过使用`Authorize`属性在ASP.NET Core中配置授权。

### 激活中间件
激活仅涉及在管道中添加两个中间件：
*   `UseAuthentication()`扩展方法：在管道中注册*身份验证*中间件。
*   `UseAuthorization()`扩展方法：在管道中激活*授权*中间件。

两者都需要放置在`UseCors()`和`UseGrpcWeb()`中间件之后。

清单 13-1 展示了正确配置后的`Program.cs`文件。`Authority`和`Audience`被部分隐藏。它们特定于我在Microsoft Azure上的Azure Active Directory租户。请注意，为了演示目的，我将参数添加到了代码中，但请记住，最佳实践是将所有配置添加到`appsettings.json`文件中，就像我们在第9章中对gRPC服务器URI所做的那样。

```csharp
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。

builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
}).AddJwtBearer(options =>
{
    options.Authority = "https://login.microsoftonline.com/136544d9-xxxx-xxxx-xxxx-10accb370679/v2.0";
    options.Audience = "257b6c36-xxxx-xxxx-xxxx-6f2cd81cec43";
    options.TokenValidationParameters.ValidateLifetime = true;
    options.TokenValidationParameters.ValidateIssuer = true;
    options.TokenValidationParameters.ClockSkew = TimeSpan.FromMinutes(5);
});

builder.Services.AddAuthorization();

builder.Services.AddGrpc(options => {
    options.EnableDetailedErrors = true;
    options.MaxReceiveMessageSize = 6291456; // 6 MB
    options.MaxSendMessageSize = 6291456; // 6 MB
    options.CompressionProviders = new List
    {
        new BrotliCompressionProvider() // br
    };
    options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
    options.ResponseCompressionLevel = CompressionLevel.Optimal; // 如果提供程序未设置，则使用此压缩级别
    options.Interceptors.Add(); // 注册自定义 ExceptionInterceptor 拦截器
});

builder.Services.AddGrpcReflection();
builder.Services.AddScoped();
builder.Services.AddScoped();
builder.Services.AddSingleton();
builder.Services.AddDbContext(options => options.UseSqlServer(builder.Configuration.GetConnectionString("CountryService")));
builder.Services.AddCors(o => o.AddPolicy("AllowAll", builder =>
{
    builder.AllowAnyOrigin()
    .AllowAnyMethod()
    .AllowAnyHeader()
    .WithExposedHeaders("Grpc-Status", "Grpc-Message", "Grpc-Encoding", "Grpc-Accept-Encoding");
}));
builder.Services.AddHttpContextAccessor();

var app = builder.Build();

app.UseCors("AllowAll");
app.UseGrpcWeb(new GrpcWebOptions { DefaultEnabled = true });
app.MapGrpcReflectionService();
app.MapGrpcService();
app.MapGrpcService();
app.UseAuthentication();
app.UseAuthorization();
app.MapGet("/protos", (ProtoService protoService) =>
{
    return Results.Ok(protoService.GetAll());
});
app.MapGet("/protos/v{version:int}/{protoName}", (ProtoService protoService, int version, string protoName) =>
{
    var filePath = protoService.Get(version, protoName);
    if (filePath != null)
        return Results.File(filePath);
    return Results.NotFound();
});
app.MapGet("/protos/v{version:int}/{protoName}/view", async (ProtoService protoService, int version, string protoName) =>
{
    var text = await protoService.ViewAsync(version, protoName);
    if (!string.IsNullOrEmpty(text))
        return Results.Text(text);
    return Results.NotFound();
});

// 运行应用程序
app.Run();
```

清单 13-1 在ASP.NET Core上配置并激活OpenId Connect身份验证和授权

## 应用 gRPC 服务授权

要在 gRPC 服务上应用授权，你需要将 `Authorize` 特性添加到 gRPC 服务类 `或` 所有/部分方法上。在类上使用该特性将为所有方法启用授权。请注意，如果你在类上应用了该特性，仍然可以通过在方法上添加 `AllowAnonymous` 特性，将其定义为匿名方法（访问此代码无需身份验证）。如果你打算对每个方法使用相同的授权规则，建议将特性添加到类上。也可以同时在类和一个或多个方法上添加 `Authorize` 特性。在这种情况下，方法的特性将覆盖该方法的类特性。清单 13-2 展示了 `Authorize` 特性应用于类，并特别应用于 `GetAll` 方法，但带有一个额外参数 `Roles = "SuperAdmin"`，这告诉 ASP.NET Core 只允许在 JWT 中定义了 *SuperAdmin* 角色的已认证用户访问。未认证用户访问这些方法的任何尝试都将被拒绝，并收到 `UNAUTHENTICATED` 的 gRPC 状态。如果用户已认证但令牌中没有 `SuperAdmin` 角色，该用户将被拒绝并收到 `PERMISSIONDENIED` 的 gRPC 状态。

清单 13-2 展示了 `CountryGrpcService` 类受到保护，禁止任何未认证用户访问，其 `GetAll` 端点仅允许具有 `SuperAdmin` 角色的授权用户访问。

```csharp
namespace CountryService.gRPC.Services;

[Authorize]

public class CountryGrpcService : CountryServiceBase

{

    private readonly ICountryServices _countryService;

    public CountryGrpcService(ICountryServices countryService)

    {

        _countryService = countryService;

    }

    [Authorize(Roles = "SuperAdmin")]

    public override async Task GetAll(Empty request, IServerStreamWriter responseStream, ServerCallContext context)

    {

        ...

    }

    public override async Task Get(CountryIdRequest request, ServerCallContext context)

    {

        ...

    }

    public override async Task Update(CountryUpdateRequest request, ServerCallContext context)

    {

        ...

    }

    public override async Task Delete(CountryIdRequest request, ServerCallContext context)

    {

        ...

    }

    public override async Task Create(IAsyncStreamReader requestStream, IServerStreamWriter responseStream, ServerCallContext context)

    {

        ...

    }

}
```

清单 13-2

使用 `Authorize` 特性保护的 `CountryGrpcService`

这个例子很简单，但能让你在 gRPC 应用中完成必要的身份验证和授权。更常见的情况是，写入操作需要具有特定角色的更高权限。我已经向你展示了如何操作。你只需遵循组织的业务规则，应用适当的标准来保护你的应用程序。

在结束对 ASP.NET Core 中 OpenId Connect 的介绍之前，我想向你展示一个为用户 Anthony Giretti 分配了角色的 JWT 是什么样的。首先，生成一个令牌，然后前往 [jwt.io](https://jwt.io) 网站查看你的 JWT 内容。

![图 13-3](img/506572_1_En_13_Fig3_HTML.jpg)

**图 13-3** 在 [jwt.io](https://jwt.io) 网站上解码的 JWT

如你所见，我们在第一个框内找到了与提供者相关的信息以及 JWT 的过期日期，在第二个框内找到了 JWT 所签发用户的信息，接着是用户拥有的角色。所以你可能已经明白了，如果你在 JWT 过期日期上遇到问题，或者使用了错误的受众，或者在应用程序中没有正确使用角色（或者没有使用身份提供者正确设置 JWT），解码你的 JWT 将帮助你调试应用程序。

在下一节中，我将向你展示如何使用各种客户端将令牌传递到 gRPC 请求的标头中。

## 将 gRPCurl 和 gRPCui 与 JWT 结合使用

如果你还记得第 5 章，我曾向你介绍过两个 gRPC 客户端，`gRPCui` 和 `gRPCurl`，它们能让你运行函数，但我只展示了匿名调用的示例。当时不需要身份验证。在本节中，我将向你展示如何在请求中传递 JWT。

### gRPCurl

让我们从 `gRPCurl` 开始。

![图 13-4](img/506572_1_En_13_Fig4_HTML.jpg)

**图 13-4** 在没有 JWT 的情况下调用 `GetAll` 函数

如你所见，我确实收到了 `UNAUTHENTICATED` 的 gRPC 状态。ASP.NET Core 框架无论如何都会警告我这是一个 `Unauthorized (401)` 错误。我猜想这里的 ASP.NET Core gRPC 没有遵循 gRPC 规范，因为无论结果如何，它都应该始终返回 HTTP 200 OK 状态。

现在，让我们在请求中添加一个 JWT，命令如下：`-H "authorization: bearer {TOKEN}"`。这应该会产生一个 `Unauthorized` 响应，因为如前所述，这个 JWT 不包含预期的 `"SuperAdmin"` 角色。

![图 13-5](img/506572_1_En_13_Fig5_HTML.jpg)

**图 13-5** 使用 JWT 调用 `GetAll` 端点，但缺少正确的角色 `"SuperAdmin"`

正如预期的那样，我们从服务器收到了一个 `PERMISSIONDENIED` 的 `grpc-status`，并附带一条错误消息，提到访问被 `Forbidden (403)`。

如果你的 JWT 现在包含正确的角色，该命令应该输出服务的预期结果：一个国家列表，如图 13-6 所示。

![图 13-6](img/506572_1_En_13_Fig6_HTML.jpg)

**图 13-6** 使用包含正确角色的 JWT 调用 `GetAll` 端点

通过使用本教程在 `gRPCurl` 命令中添加 JWT，你现在可以做任何想做的事情；如果你的 gRPC 服务受 JWT 保护，你的操作将不再受限。

### gRPCui

`gRPCui` 比 `gRPCurl` 更容易使用，因为它是一个图形用户界面，并且它也使得传递 JWT 变得简单。但首先，让我们看看当缺少 JWT 或者请求中传递了 JWT 但没有正确角色时会发生什么。

![图 13-7](img/506572_1_En_13_Fig7_HTML.jpg)

**图 13-7** 在没有 JWT 的情况下调用 `GetAll` 端点

![图 13-8](img/506572_1_En_13_Fig8_HTML.jpg)

**图 13-8** 使用 JWT 调用 `GetAll` 端点，但没有正确的角色

逻辑上，我们遇到了与使用 `gRPCurl` 时相同的错误，这不会让你感到惊讶。

现在让我们看看如何在“请求元数据”部分为此提供的表单中传递 JWT。图 13-9 显示了用于定义 `"authorization"` 元数据名称及其 `"bearer {TOKEN}"` 值的第一个输入框。

![图 13-9](img/506572_1_En_13_Fig9_HTML.jpg)

**图 13-9** 使用授权标头（元数据）填写请求元数据表单

如果 JWT 有效且包含正确的角色，则不应出现错误，并且应显示预期的数据，如图 13-10 所示。

![图 13-10](img/506572_1_En_13_Fig10_HTML.jpg)

**图 13-10** 使用具有正确角色的 JWT 调用 `GetAll` 端点

## 在 C# 客户端中使用 JWT

让我们回到 C#，这次看看如何从 C# gRPC 客户端将 JWT 传递到请求中。

首先，我建议你管理身份验证错误；即处理 `UNAUTHENTICATED` 和 `PERMISSIONDENIED` 状态。这对于在客户端正确调试身份验证问题总是很有价值的。清单 13-3 展示了如何使用令牌，并通过实例化一个 `Metadata` 对象，使用 `Add` 方法添加键为 `"authorization"`、值为 `"bearer {TOKEN}"` 的令牌，将其传递到 gRPC 请求中。清单 13-3 还展示了如何使用 `try`/`catch` 块处理错误，其中包含多个 `catch` 语句，每个语句都包含一个 `when` 语句，允许对异常应用特定的过滤器。例如，我们将根据 `grpc-status` 进行区分；否则，如果错误不是身份验证或授权错误，则更通用地处理该错误。

```csharp
public async IAsyncEnumerable<Country> GetAllAsync(string token)

{

    var list = new List<Country>();

    try

    {

        var metadata = new Metadata();

        metadata.Add("authorization", $"bearer {token}");

        using var serverStreamingCall = _countryServiceClient.GetAll(new Empty(), metadata);

        while (await serverStreamingCall.ResponseStream.MoveNext())

        {

            list.Add(serverStreamingCall.ResponseStream.Current.ToDomain());

        }

    }

    catch (RpcException ex) when (ex.StatusCode == StatusCode.Unauthenticated)

    {

        _logger.LogError(ex, "Token was missing or invalid");

    }

    catch (RpcException ex) when (ex.StatusCode == StatusCode.PermissionDenied)

    {

        _logger.LogError(ex, "Token was valid but missed particular role");

    }

    catch (RpcException ex)

    {

        _logger.LogError(ex, "an error occurred");

    }

    foreach (var country in list)

    {

        yield return country;

    }

}
```

**清单 13-3** 通过请求传递 JWT 并管理错误

图 13-11 和 13-12 分别展示了当令牌缺失时发出 `UNAUTHENTICATED` 错误，以及当令牌缺少特定角色时发出 `PERMISSIONDENIED` 错误。

![](img/506572_1_En_13_Fig12_HTML.jpg)
图 13-12
使用 JWT 调用 `GetAll` 方法，但缺少正确的角色

![](img/506572_1_En_13_Fig11_HTML.jpg)
图 13-11
不使用 JWT 调用 `GetAll()` 方法

至于 C# 客户端，你也准备好了！我们还需要介绍 gRPC-web TypeScript 客户端，这将在下一节进行！

## 在 gRPC-web 客户端中使用 JWT

我们已经尝试了几乎所有类型的客户端来传递令牌。唯一缺少的是使用 TypeScript 的 gRPC-web。那么这是如何工作的呢？Improbable 暴露了一个 `grpc.Metadata` 类型的类，我们将实例化它，然后使用它的 `set` 方法创建相同的 `"authorization"` 头部名称，并一致地设置其值为 `"bearer {TOKEN}"`，是的，它总是相同的——太棒了，不是吗？清单 13-4 展示了如何创建头部并通过设置元数据参数将其作为查询参数传递。

```typescript
public GetAll(countries: CountryModel[], token: String): void {
    const metadata = new grpc.Metadata();
    metadata.set("authorization", `bearer ${token}`);
    grpc.invoke(CountryServiceBrowser.GetAll, {
        request: new Empty(),
        host: environment.host,
        metadata: metadata,
        onMessage: (countryReply: CountryReply) => {
            let country = new CountryModel();
            CountryReplyMapper.Map(country, countryReply.toObject())
            countries.push(country);
        },
        onEnd: (code: grpc.Code, msg: string | undefined, trailers: grpc.Metadata) => this.onEnd(code, msg, trailers, "All countries have been downloaded")
    });
}
```
清单 13-4
在 gRPC-web TypeScript 客户端中传递 JWT

与前面章节显示的结果类似，图 13-13 和 13-14 分别展示了当 JWT 缺失、无效或过期时，以及当传递了有效的 JWT 但缺少所需角色时，浏览器控制台中出现的错误。

![](img/506572_1_En_13_Fig14_HTML.jpg)
图 13-14
使用 JWT 调用 `GetAll` 方法，但缺少正确的角色

![](img/506572_1_En_13_Fig13_HTML.jpg)
图 13-13
不使用 JWT 调用 `GetAll` 方法

就是这样！我们已经使用了相当多的客户端，并分别处理了每个客户端的身份验证和授权。我们还有最后一点要介绍：通过访问当前 gRPC 请求的 HTTP 上下文来识别当前用户。

## 在服务端获取用户身份

为了完成整个流程，我将向你展示如何提取 gRPC 请求的 HTTP 上下文（即从其 `ServerCallContext` 中提取，如果你还记得第 5 章的内容）。HTTP 上下文包含所有当前请求信息、头部等，但尤其重要的是包含已认证用户的信息！

从请求中提取当前用户的代码行如下：

```csharp
var user = context.GetHttpContext().User;
```

```
图 13-15 通过`User`对象的`Identity`属性展示了认证用户的身份。

![](img/506572_1_En_13_Fig15_HTML.jpg)

图 13-15
访问用户身份

循环终于闭合了！

## 总结

我们完成了。本书的最后一章使我们能够快速有效地回顾本书中探讨过的概念。我们添加了与用户更紧密交互的上下文；即在用户访问`gRPC`服务时识别他们。因此，你已经学到了保护应用程序所需的一切知识，从这里开始，你可以根据已认证的用户，随心所欲地将所有业务规则应用到应用程序中。我特别想到的是，当用户拥有比其他人更高的权限时（如我们所见到的角色），实现更精细的日志记录；即记录用户在应用程序上的所有操作，甚至是该用户因拥有更高权限而执行的关键操作。现在，你可以将所学付诸实践，围绕`gRPC`构建应用程序！感谢你阅读本书直至最后！

## 索引 A

- `ActionResultModel` 类
- `AddAuthentication` 扩展方法
- `AddAuthorization` 扩展方法
- `AddJwtBearer` 扩展方法
- 提前编译（AOT）
- API 版本控制
- `CountryGrpcService` 类
- `CountryService v1` Protobuf
- `CountryService v2` Protobuf
- `GetAll` RPC 方法
- 组织 Protobuf 文件
- 应用层传输安全（ALTS）
- 应用程序编程接口（API）
- ASP.NET Core
- ASP.NET Core 6
- 浏览器架构图变更
- CORS
- `country.browser.proto` 文件
- `CountryGrpcServiceBrowser` 类
- `country.proto` 文件
- `CountryService.gRPC` 项目
- `country.shared.proto` 文件
- `Country.Wiki.DAL` 项目
- Protobuf 文件
- Microsoft Azure
- .NET 客户端
- ASP.NET Core 3+ 客户端
- `GrpcWebHandler` 选项
- `HttpClientHandler` 类实现
- .NET Core 3.1
- ASP.NET Core 3.1
- ASP.NET Core 6
- Blazor 基础
- 最小 API
- MVC 模式
- Razor Pages
- SignalR
- WebAPI
- 配置端点
- 探索、导航和执行
- HTTP 功能
- `HttpRepl`
- MVC 模式
- Postman 界面
- 项目创建
- 项目类型
- Swagger UI
- `WeatherForecast` 模型和控制器
- ASP.NET Core `gRPC` 应用程序
- 添加新项目
- 添加项目偏好菜单（包含所有层）
- `Brotli` 压缩算法
- 类库模板
- `CompressionProviders` 配置
- `CountryFileUploadValidatorService` 类
- `CountryGrpcService` 类
- 配置`CountryGrpcServiceClient`
- `CountryManagementService` 类
- `CountryModel` 记录类定义
- `CountryModelMappers` 类
- `CountryServiceBase` 类
- `CountryService.DAL`
- `CountryService.gRPC`
- 依赖树
- `CountryServices` 类实现
- `CountryWiki.BLL` 项目
- `CountryWiki Web` 应用程序
- 创建骨架应用程序
- `CreateCountryModel` 记录类
- 定义契约
- 开发用户 Web 界面
- 错误、处理响应和执行日志记录
- 客户端错误
- `EnableDetailedError` 选项
- `ExceptionInterceptor` 拦截器
- `ExceptionInterceptor` 注册
- `GetAll gRPC` 端点
- `GetAll` 引发意外异常
- `Handle` 扩展方法
- `IgnoreUnknownServices` 拦截器
- `RpcException` 设置
- 服务器端错误
- `GlobalOptions` 类
- `GlobalUsing.cs` 文件
- `gRPC` 和 Web 文件夹
- `gRPCurl`
- `CountryIdRequest` 消息
- 删除`gRPC`函数
- 下载和安装
- `dotnet run` 命令
- `GetAll gRPC` 端点
- `GetAll` 函数
- `GetAll` 调用输出
- Go 编程语言
- `Grpc.AspNetCore.Server.Reflection`
- `gRPCDemo.v1.CountryCreationRequest` 消息
- `grpcurl-help` 命令
- `gRPCurl list` 命令
- 启动和规范
- `MapGrpcReflectionService` 方法
- PowerShell 命令窗口
- PowerShell 窗口
- `HttpClientFactory`
- `ICountryFileUploadValidatorService` 接口
- `ICountryRepository` 接口
- 实现业务逻辑层
- 实现数据访问层
- `MaxReceivedMessageSize`
- `MaxSendMessageSize`
- 消息大小和压缩选项
- 消息验证
- Microsoft Azure
- .NET 6 运行时
- N 层应用程序
- NuGet 包
- `Program.cs` 文件
- Protobuf 文件
- `country.proto` 文件
- `dotnet build` 命令
- 生成的文件
- `Protoc` 命令
- Protocol Buffer 文件类型
- `ReadAllAsync` 方法
- `ResponseCompressionAlgorithm`
- `ResponseCompressionLevel`
- `ServerContext` 参数
- 流式服务
- `SyncCountriesChannel` 类的实现
- `SyncUploadedCountriesBackgroundService` 类
- 模板
- TLS 证书
- 上传数据文件
- 文件上传正在进行中
- `CountryWiki.Web` 项目
- 显示国家
- `Edit.cshtml` 文件
- 错误消息
- `GlobalUsings.cs` 文件
- 索引页面已刷新
- `Index.cshtml` 文件
- JSON 文件
- `UpdateCountry` 类定义
- Visual Studio
- ASP.NET Core `gRPC` 应用程序
- `CountryGrpcService` 类
- `CountryServiceBase` 类
- 错误、处理响应和执行日志记录
- `ExceptionInterceptor` 注册
- `ExceptionInterceptor` 拦截器
- `Handle` 扩展方法
- 拦截器
- `gRPCurl Delete` 调用输出
- `gRPCDemo.v1.CountryService`
- `gRPCDemo.v1.CountryService.Create` RPC 函数
- `CountryIdRequest` 消息
- 消息大小和压缩选项
- ASP.NET Core Razor Pages 应用程序
- 异步 JavaScript 和 XML（AJAX）

## B

- 基类库（`BCL`）
- Blazor
- Blazor Server 托管模型
- Blazor WebAssembly 托管模型
- `Brotli` 压缩算法
- 业务逻辑
- `CountryGrpcService` 类
- `country.proto` 文件
- `CountryReplyMapper` 静态类
- `CountryService.gRPC` 项目
- `CountryServices` 具体实现
- `GlobalUsings.cs` 文件
- `gRPC` 服务
- `ICountryServices` 接口定义
- `Program.cs` 文件
- 业务逻辑层（BLL）

## C

- 公共语言运行时（`CLR`）
- `CompressionProviders`
- `ConcurrentDictionary`
- 核心公共语言运行时（`CoreCLR`）
- `CountryCreateRequestValidator` 类
- `CountryCreationMapper` 类
- `CountryCreationModel` 类
- `CountryGrpcServiceBrowser` 类
- `CountryGrpcService` 类
- `CountryManagementService` 类
- `CountryModel` 类
- `CountryReplyMapper` 类
- `CountryServiceBase` 类
- `Country.Wiki.DAL` 项目
- `CreateAsync` 方法
- 跨域资源共享（CORS）

## D

- 数据访问层（DAL）
- 依赖注入
- 领域驱动设计（DDD）

## E, F

- `ExceptionInterceptor` 注册
- 可扩展标记语言（XML）

## G

- `Google.Protobuf`
- `gRPC` 客户端
  - 创建控制台应用程序
  - 配置项目
  - `CountryServiceClient.csproj` 文件
  - NET 6
  - .NET 6
  - `CountryServiceClient` 类
  - `Create` RPC 方法
  - Deadline
  - 异常
  - 删除`gRPC`函数
  - 获取`gRPC`函数
  - 调用`GetAll`函数
  - `gRPC`通道
  - `gRPC`服务器
  - 拦截器
  - 向通道类添加`LoggerFactory`
  - NuGet 包
  - 流式方法
  - `TracerInterceptor`
  - 向`CountryServiceClient`添加`TracerInterceptor`
  - 优化性能
  - 启用`Brotli`压缩
  - 错误消息
  - 获取标头
  - `GetValidationErrors`扩展方法
  - 在`catch`块上使用`GetValidationErrors`
  - 获取`HeaderGrpcAcceptEncoding`
  - 服务器
    - HTTP/2连接
    - 保持HTTP/2连接
    - 限制消息大小
    - 客户端消息解压缩
    - 设置最大空闲时间
    - Ping 超时 5 秒
  - Protobuf 文件
    - 添加新的`gRPC`服务引用
    - 添加服务引用
    - `Country.cs`文件
    - `country.proto`文件
    - 来自 URL 的`gRPC`服务引用
    - 可见的`gRPC`服务
    - `gRPCDemo.v1.CountryService.Create` RPC 函数
  - `gRPC` 规范
    - 双向流式调用
    - 取消
    - 通道
    - 客户端调用
    - 处理客户端流式调用
    - 截止时间
    - HTTP/2协议优势
      - 二进制数据传输
      - 压缩
    - 缺点
    - 流量控制
    - 多路复用延迟
    - 服务器推送
    - 用例
    - 编程语言
    - Protocol Buffers
    - 请求和响应
    - RPC
    - 服务器流式调用
    - 状态
    - Trailers
    - 一元类型调用
  - `gRPCui`工具
    - 删除`gRPC`函数
    - 下载和安装
    - `GetAll`函数
  - JWT
  - 启动和规范
- `gRPCurl`工具
  - `CountryIdRequest`消息
  - `dotnet run`命令
  - `GetAll gRPC`端点
  - `GetAll`调用输出
  - Go编程语言
  - `Grpc.AspNetCore.Server.Reflection`
  - `gRPCDemo.v1.CountryCreationRequest`消息
  - `gRPCDemo.v1.CountryService`
  - `gRPCDemo.v1.CountryService.Create` RPC函数
  - `grpcurl-help`命令
  - `gRPCurl list`命令
  - JWT
  - `MapGrpcReflectionService`方法
  - PowerShell命令窗口
  - PowerShell窗口
- `gRPCurl`工具
  - Delete调用输出
  - `gRPCDemo.v1.CountryService`
  - `gRPCDemo.v1.CountryService.Create` RPC函数
  - `CountryIdRequest`消息
- `GrpcWebHandler`选项
- `gRPC-web`
  - JavaScript库
  - `GrpcWebMode`
  - `gRPC-web`规范定义
  - `gRPC-web` JavaScript库
  - `gRPC-web`代理
- REST API历史

## H

- `HttpClientHandler`类
- 超文本传输协议（HTTP）

## I

- 拦截器
- 中间语言（IL）代码

## J, K

- JavaScript对象表示法（JSON）
- JSON Web令牌（JWT）
  - C#客户端
  - `gRPCui`
  - `gRPCurl`
  - `gRPC-web`客户端
- 即时（JIT）编译器

## L

- 语言集成查询（LINQ）

## M

- `MapGrpcReflectionService`方法
- `MaxReceivedMessageSize`
- `MaxSendMessageSize`
- 消息声明
  - 集合
    - 字典
    - 属性
    - 列表
  - 洲消息
  - 国家或洲消息
  - 错误消息
  - `Oneof`
  - 国家消息
  - 国家或洲回复消息
- 中间件管道
- 模型-视图-控制器（MVC）模式
- 模型-视图-视图模型（MVVM）模型
- 多平台应用 UI（MAUI）编译
- MVC 控制器

## N

- .NET
  - C# 9
    - 协变返回
    - 仅初始化属性
    - 模式匹配
    - 记录
    - 静态匿名函数
    - 目标类型推断
    - 顶级程序
  - C# 10
    - 文件范围的命名空间
    - 全局`using`
    - 记录结构体
  - 与`CoreCLR`的历史
  - 与`Mono`的历史
  - .NET 5 改进
    - 统一生态系统
  - .NET 6 改进
    - 统一生态系统
  - Visual Studio项目创建
  - 发布节奏
- .NET Core
- .NET Framework
- .NET Standard
- `ngOnInit`方法

## O

- `onEnd`方法
- `OnGet()`方法
- OpenId Connect
- 参与者
  - ASP.NET Core配置
  - 激活
  - 身份验证和授权
    - `CountryGrpcService`类
    - `GlobalUsings.cs`文件
    - JWT定义
  - 身份提供商
  - JWT
    - C#客户端
    - `gRPCui`
    - `gRPCurl`
    - `gRPC-web`客户端
  - 用户身份

## P, Q

- 渐进式 Web 应用程序（PWA）开发
- Protobuf文件
  - `country.proto`文件
  - `dotnet build`命令
  - 生成的文件
  - `Protoc`命令
  - Protocol Buffer文件类型
  - 流式服务
- Protobuf已知类型
- `Protoc`命令
- Protocol Buffers
  - 单个声明
    - `Apress.Sample.gRPC`命名空间
    - 设计器生成的代码
    - 全局命名空间
    - 命名空间和服务名称
    - `package gRPCDemo.v1`
    - `Proto3`语法
    - `service CountryService`
  - 消息声明
    - `Any`字段
    - `bytes`
    - `ByteString`类
    - 集合
    - 注释
    - 洲消息
    - `CountryImageUpload` proto文件
    - 国家消息
    - 国家或洲消息
    - `CountryReply`消息
    - 日期和时间
      - `Duration`类
    - 空消息
    - 枚举语法
    - 错误消息
    - `FlightBooking`消息
    - `FlightDuration`和`DepartureTime`
    - 字段
    - 导入类型
    - 嵌套类型
    - `Oneof`
    - 读取属性
    - 标量类型变量
    - `Struct`属性
    - `Timestamp`类
    - 类型包装器
    - 值
    - 写入静态函数
  - 服务声明
    - 命名约定
    - RPC函数
    - RPC类型

## R

- 远程过程调用（RPC）
- `ResponseCompressionAlgorithm`
- `ResponseCompressionLevel`

## S

- 搜索引擎优化（SEO）
- 安全套接字层（SSL）
- SignalR
- 单页应用程序（SPA）
  - 优势
    - Angular
  - 定义
  - 缺点
  - `gRPC-web`客户端
    - `ActionResultModel`类
    - `CountryCreationMapper`类
    - `CountryCreationModel`类
    - `CountryModel`类
    - `CountryReplyMapper`类
    - `CountryService`实现
    - `InvokeRpcOptions`
    - `onEnd`方法
  - `CountryServiceBrowserCreate` RPC函数
  - `UpdateCountryModel`类
  - `UploadResultModel`类
  - `Protoc`执行
    - `Improbable`的`gRPC-web`库和`Google Protobufs`库
    - `Protobuf`已知类型
    - `ts-protoc-gen`插件
  - ReactJS和VueJS
  - TypeScript代码
    - 应用组件
      - `app.component.ts`文件实现
      - 国家列表
      - `Country Wiki`应用
      - `edit.component.html`实现
      - `edit.component.ts`文件
    - JSON文件
      - `ngOnInit`方法
    - 非JSON文件
      - `onUpload`方法
      - `upload-file.worker.ts`实现
      - 验证错误消息
  - 单例服务
- SQL Server数据库
  - 连接实体框架
    - `CountryContext`类
    - `CountryLanguageMapper`类
    - `CountryModel`类
    - `CountryRepository`具体实现
    - `CountryService`数据库
    - `CountryService.Domain`层
    - `CreateAsync`方法
    - 数据库初始创建
    - `DeleteAsync`方法
    - 通过代码设计实体
    - 模型
    - `GetAsync`和`GetAllAsync`方法
    - `GlobalUsings.cs`文件
    - `ICountryRepository`接口
    - 初始迁移文件
    - `Languages`表
    - 通过代码为表填充种子数据
    - `UpdateAsync`方法
    - `UpdateCountryModel`类
- 结构化查询语言（SQL）

## T

- 瞬态服务
- 传输层安全（TLS）

## U, V

- 统一资源标识符（URI）
- `UpdateCountryModel`类
- `UploadResultModel`类

## W

- `WebAPI`
- `WebApplicationBuilder`
- `WebAssembly`
- `Web`服务描述语言（`WSDL`）文件
- Windows Communication Foundation（`WCF`）
  - C#属性和类与Protobuf关键字对比
  - C#类与`gRPC`等效项对比
  - 客户端XML配置
  - `CreateAsync`方法
  - `FaultContract`
  - `FaultContract`类型化`ErrorContract`与`gRPC`标头对比
  - 服务器端和公开端点
  - 接口
  - `OperationContextScope`
  - 服务器端XML配置
  - 类型

## X, Y, Z

- `XmlHttpRequest（XHR）
```