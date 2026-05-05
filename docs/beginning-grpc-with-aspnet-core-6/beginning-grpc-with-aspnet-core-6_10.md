# 7. 创建 gRPC 客户端

在前面的章节中，你已经学习了构建 ASP.NET Core gRPC 服务器应用程序所需的所有知识。现在，我们将处理客户端部分：在更具体地着手构建完整 Web 应用程序之前，我们将通过一个 .NET 6 控制台应用程序，学习如何创建客户端、消费来自 gRPC 服务器的数据、处理错误以及更多内容（实际上，涵盖了客户端 gRPC 的整个基础）。在本章中，你将学习如何：

*   创建控制台应用程序

*   编译 Protobuf 文件并生成 gRPC 客户端

*   使用 .NET 6 消费 gRPC 服务

*   优化性能

*   从服务器获取消息验证错误



## 创建控制台应用程序

我们将从创建一个带有控制台应用程序的 gRPC 客户端开始。我总是先通过控制台应用程序快速测试功能。这既快速又简单，让我们开始吧！图 7-1 展示了用于创建控制台应用程序的 Visual Studio 模板。

![](img/506572_1_En_7_Fig1_HTML.jpg)

图 7-1

选择控制台应用程序模板

点击“下一步”，然后将项目名称配置为 **CountryService.Client** 并选择项目位置，如图 7-2 所示。

![](img/506572_1_En_7_Fig2_HTML.jpg)

图 7-2

配置项目名称和项目位置

点击“下一步”，Visual Studio 2022 将显示一个名为“附加信息”的窗口，允许您选择要使用的运行时，此处为 .NET 6.0，如图 7-3 所示。

![](img/506572_1_En_7_Fig3_HTML.jpg)

图 7-3

选择 .NET 6.0 运行时

点击“创建”，Visual Studio 将创建您的 .NET 6 控制台应用程序。

为了准备好创建 .NET 6 gRPC 客户端，您需要下载以下 NuGet 包：

*   `Google.Protobuf`：提供所有 Google Protobuf 类，例如 Well-Known Types
*   `Grpc.Net.ClientFactory`：提供 .NET 6 HTTP 客户端工厂以创建 gRPC 客户端（例如，封装了 gRPC `Channel` 类）
*   `Grpc.Tools`：允许编译 Protobuf

要下载这些包，请使用清单 7-1 中所示的命令。

```
Install-Package Google.Protobuf
Install-Package Grpc.Net.ClientFactory
Install-Package Grpc.Tools
清单 7-1
下载 Google.Protobuf、Grpc.Net.ClientFactory 和 Grpc.Tools NuGet 包
```

如果您已正确完成所有前面的步骤，您的 `CountryServiceClient.csproj` 文件应类似于图 7-4 所示的内容，这意味着您已准备好创建 .NET 6 的 gRPC 客户端。

![](img/506572_1_En_7_Fig4_HTML.jpg)

图 7-4

配置为与 .NET 6 gRPC 客户端一起运行的 `CountryServiceClient.csproj` 文件

## 编译 Protobuf 文件并生成 gRPC 客户端

与服务器端项目类似，您必须手动或自动地将 Protobuf 文件添加到您的 .NET 6 客户端应用程序中。为了清晰起见，我建议创建一个 `Protos` 目录以及可能的子目录用于版本管理，如图 7-5 所示，其中包含 `country.proto` 文件的版本 1 和版本 2。

![](img/506572_1_En_7_Fig5_HTML.jpg)

图 7-5

在 `Protos` 文件夹中添加 `country.proto` 文件的版本 1 和版本 2

在客户端，除了手动添加之外，您还可以选择其他方式添加 Protobuf 文件。回想一下，第 6 章向您展示了如何通过 REST 端点公开 Protobuf 文件。现在，我们将通过 Visual Studio 服务引用向导导入它们，我相信您会喜欢这种导入 Protobuf 文件的简便方法。右键单击 `CountryService.Client` 项目，选择“添加”，然后单击“服务引用”，如图 7-6 所示。

![](img/506572_1_En_7_Fig6_HTML.jpg)

图 7-6

在 .NET 6 控制台应用程序上添加服务引用

然后出现“添加服务引用”窗口，如图 7-7 所示。对于 gRPC 客户端上下文，请选择 gRPC。请注意，您可以通过 OpenAPI 项添加 WCF 服务和 REST 服务。

![](img/506572_1_En_7_Fig7_HTML.jpg)

图 7-7

在“添加服务引用”窗口中选择 gRPC

点击“下一步”按钮，然后提供 Protobuf 文件在您计算机上存储的路径，如图 7-8 所示。确保要生成的类类型设置为“客户端”。

![](img/506572_1_En_7_Fig8_HTML.jpg)

图 7-8

从文件添加新的 gRPC 服务引用

点击“下一步”按钮，gRPC 服务引用应成功添加，如图 7-9 所示。

![](img/506572_1_En_7_Fig9_HTML.jpg)

图 7-9

gRPC 服务引用已成功添加

最后，对您要添加的每个 Protobuf 文件重复此操作。如前所述，您可以从 URL 添加新的 gRPC 服务引用，例如使用 ASP.NET Core 最小 API 功能公开的 REST 端点，如图 7-10 所示。

![](img/506572_1_En_7_Fig10_HTML.jpg)

图 7-10

从 URL 添加新的 gRPC 服务引用

不要忘记根据需要修改 C# 命名空间的名称。您可能需要这样做。例如，保留服务器端 C# 命名空间很容易，但这可能不适合您的客户端项目。我相信您不想为了适应并非自己设计的命名空间而修改它们的名称。在我的示例中，我将根据版本在 Protobuf 文件中保留以下命名空间：

```
option csharp_namespace = "Apress.Sample.gRPC.v1";
```

或

```
option csharp_namespace = "Apress.Sample.gRPC.v2";
```

完成 gRPC 服务引用后，您将在“已连接的服务”窗口中看到所有引用的服务，如图 7-11 所示。如您所见，`country.proto` 版本 1 是从文件引用的，而 `country.proto` 版本 2 是从 URL 引用的。对于通过 URL 导入的 Protobuf 文件，您需要将其移动到正确的版本文件夹，如本节开头所示。通过 URL 导入会将其放置在 `Protos` 根文件夹中。

![](img/506572_1_En_7_Fig11_HTML.jpg)

图 7-11

所有引用的 gRPC 服务在“已连接的服务”窗口中可见

请注意，为了能够从 Visual Studio 2022 下载 proto 文件，您需要通过在 `appsettings.json` 文件中添加清单 7-2 所示的配置来确保启用服务器端 HTTP/1（以及 HTTP/2）。



```
{
"AllowedHosts": "*",
"Kestrel": {
"EndpointDefaults": {
"Protocols": "Http1AndHttp2"
}
}
}
清单 7-2
在 appsettings.json 的 Kestrel 配置中启用 HTTP/1 和 HTTP/2
```

假设您已完成 Protobuf 的引用，就可以构建项目了。例如，服务器应用程序应生成（如果您使用了版本控制）一个文件夹，每个版本包含两个文件：一个用于消息定义，另一个用于 gRPC 客户端。图 7-12 展示了包含消息定义的 `Country.cs` 文件和包含 gRPC 客户端定义的 `CountryGrpc.cs` 文件。它们都位于 `v1`（版本 1）文件夹中。

![](img/506572_1_En_7_Fig12_HTML.jpg)

图 7-12

在 `v1` 文件夹中生成的 `Country.cs` 和 `CountryGrpc.cs` 文件

这些文件与其服务器版本类似，区别在于 `CountryGrpc.cs` 包含了 gRPC 客户端。清单 7-3 展示了生成的 `CountryServiceClient` 类。

```
/// CountryService 的客户端
public partial class CountryServiceClient : grpc::ClientBase
{
/// 为 CountryService 创建一个新客户端
/// 用于进行远程调用的通道。
public CountryServiceClient(grpc::ChannelBase channel) : base(channel)
{
}
/// 为 CountryService 创建一个使用自定义 CallInvoker 的新客户端
/// 用于进行远程调用的 callInvoker。
public CountryServiceClient(grpc::CallInvoker callInvoker) : base(callInvoker)
{
}
/// 受保护的无参构造函数，允许创建测试替身。
protected CountryServiceClient() : base()
{
}
// 其他生成的代码片段
}
清单 7-3
生成的 CountryServiceClient 类
```

这里有三个不同的构造函数。您可以根据构建 gRPC 客户端的方式选择使用它们：

*   无参构造函数是受保护的，因此您可以直接使用它。

*   第二个构造函数接受一个 `CallInvoker` 类作为参数，该类允许调用单个 gRPC 函数。

*   第三个构造函数接受一个 `Channel` 类作为参数，这是最常用的方式，正如我们在第 4 章中所见。

在下一节中，我将向您展示如何使用 `Channel` 类创建 gRPC 客户端。对于更高级的 gRPC 开发者，更推荐使用 `CallInvoker` 类，因此本书不会涉及这部分内容。

## 使用 .NET 6 消费 gRPC 服务

我们将一起构建一个简单的 gRPC 客户端，在本节中，我将向您展示基础知识，之后我们将在第 9 章中创建一个完整的 Web 应用程序。因此，我们将逐步进行。

清单 7-4 展示了创建 `CountryServiceClient` 类的过程，该类以 `Channel` 类作为参数。请注意，此代码示例使用了 C# 9 的*顶级语句*功能来构建更轻量的 `Program.cs` 文件。

```
using Grpc.Net.Client;
using static Apress.Sample.gRPC.v1.CountryService;
var channel = GrpcChannel.ForAddress("https://localhost:5001");
var countryClient = new CountryServiceClient(channel);
清单 7-4
使用 Channel 类实例化 CountryServiceClient 类
```

以这种方式创建 gRPC 客户端是最简单的方法。您可以通过重写 `ForAddress()` 方法为 `Channel` 类添加一些选项。例如，您可以添加一个日志记录器（我将在下面的代码示例中展示如何操作），它允许您在 gRPC 调用期间记录某些信息。我不会在此处描述所有可能的选项，但会在本章中展示其中一些（例如用于管理消息大小或压缩的选项），并在第 [14](https://doi.org/10.1007/978-1-4842-8008-9_14) 章中介绍其他选项，例如安全相关的选项。清单 7-5 展示了下载 NuGet 包的命令，该包可在控制台应用程序中启用日志记录。

```
Install-Package Microsoft.Extensions.Logging.Console
清单 7-5
安装 Microsoft.Extensions.Logging.Console 包，该包可在控制台应用程序中启用日志记录
```

清单 7-6 展示了使用 `GrpcChannelOptions` 类创建的 `Channel`，允许向该 `Channel` 传递选项，此处传递了一个 `LoggerFactory`，用于实现和配置日志记录器。`AddConsole()` 方法启用了控制台日志记录，日志记录的最低级别设置为 `Trace`，从而允许显示任何日志。

```
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
LoggerFactory = loggerFactory
});
var countryClient = new CountryServiceClient(channel);
清单 7-6
向 Channel 类添加 LoggerFactory
```

如果您现在调用一个 gRPC 端点——例如 `GetAll` 函数，这是一个服务器流式 RPC 函数——您应该会看到所有日志（跟踪、调试等），如图 7-13 所示。

![](img/506572_1_En_7_Fig13_HTML.jpg)

图 7-13

在控制台应用程序中启用的日志记录

现在您已经准备好使用 `CountryServiceClient` 类了。我将向您展示如何通过以下 gRPC 端点调用并消费返回的数据：

*   `GetAll`：一个服务器流式函数
*   `Get`：一个一元函数
*   `Create`：一个双向流式函数
*   `Delete`：一个客户端流式函数

关于流式方法（客户端、服务器和双向），其原理与服务器端相同。要读取或写入的流式数据必须进行迭代：

*   流式响应必须使用 `ReadAllAsync()` 方法进行迭代。
*   流式请求必须使用 `WriteAsync()` 方法进行迭代。

流式方法也有一些特殊性：

*   gRPC 函数调用是一个实现 `IDisposable` 接口的对象。因此，在读取响应后，您必须释放该调用对象。
*   流式 gRPC 函数调用是可等待的（async / await），但其方法名称上没有 *async* 后缀。流式响应的读取/写入是异步的，调用的完成也是异步的。



*   当你向 gRPC 服务器完成流式消息的发送后，必须使用 `CompleteAsync()` 方法告知服务器流式数据传输已完成。

*   如果你期望在客户端流式调用执行结束时获得一个非流式响应，则必须在调用对象上使用 `await` 关键字来获取最终的响应消息。如果它不返回任何非流式响应消息，你仍然需要使用 `await` 关键字，但不会获取任何数据。最后，在调用对象上使用 `await` 会完成此次调用（告知服务器请求已发出）。

清单 7-7 展示了 `GetAll` RPC 方法的调用、待读取的异步流式响应，以及分别从 `ResponseHeadersAsync` 属性（异步）和 `GetTrailers()` 方法（同步）访问的标头和尾部。尾部必须在完成流式响应消息的读取后才能读取。标头则可以在此之前读取。

```
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
LoggerFactory = loggerFactory
});
var countryClient = new CountryServiceClient(channel);
using var serverStreamingCall = countryClient.GetAll(new Empty());
await foreach (var response in serverStreamingCall.ResponseStream.ReadAllAsync())
{
Console.WriteLine($"{response.Name}: {response.Description}");
}
// 读取标头和尾部
var serverStreamingCallHeaders = await serverStreamingCall.ResponseHeadersAsync;
var serverStreamingCallTrailers = serverStreamingCall.GetTrailers();
var myHeaderValue = serverStreamingCallHeaders.GetValue("myHeaderName");
var myTrailerValue = serverStreamingCallTrailers.GetValue("myTrailerName");
清单 7-7
GetAll 函数调用、异步读取流式响应以及读取标头和尾部
```

请注意，我没有使用显式的 `Dispose()` 方法。相反，我使用了 `using` 关键字，它会在语句结束时自动释放 `serverStreamingCall` 对象。

清单 7-8 展示了 `Delete()` gRPC 函数的调用。请求消息是流式的。完成后，需要调用 `CompleteAsync()` 方法，并通过等待此处名为 `clientStreamingCall` 的调用对象来结束此次调用。请注意，尾部可以在 `ResponseAsync` 属性之前读取，这与尾部不同，尾部只能在 `ResponseAsync` 属性*之后*读取。

```
using Apress.Sample.gRPC.v1;
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using System.Collections.Generic;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
LoggerFactory = loggerFactory
});
var countryClient = new CountryServiceClient(channel);
using var clientStreamingCall = countryClient.Delete();
var countriesToDelete = new List
{
new CountryIdRequest {
Id = 1
},
new CountryIdRequest {
Id = 2
}
};
// 写入
foreach (var countryToDelete in countriesToDelete)
{
await clientStreamingCall.RequestStream.WriteAsync(countryToDelete);
Console.WriteLine($"Country with Id {countryToDelete.Id} set for deletion");
}
// 告知服务器请求流式传输已完成
await clientStreamingCall.RequestStream.CompleteAsync();
// 通过获取响应来完成调用
var emptyResponse = await clientStreamingCall.ResponseAsync;
// 读取标头和尾部
var clientStreamingCallHeaders = await clientStreamingCall.ResponseHeadersAsync;
var clientStreamingCallTrailers = clientStreamingCall.GetTrailers();
var myHeaderValue = clientStreamingCallHeaders.GetValue("myHeaderName");
var myTrailerValue = clientStreamingCallTrailers.GetValue("myTrailerName");
// var emptyResponse = await clientStreamingCall; // 同样有效，但无法读取标头和尾部
清单 7-8
Delete gRPC 函数调用、读取流式响应、完成消息读取、结束调用以及读取标头和尾部
```

清单 7-9 展示了 `Create` RPC 方法，这是一个双向流式函数。双向 RPC 方法结合了服务器流式读取功能和客户端流式写入功能。双向 RPC 方法还需要调用 `CompleteAsync()` 方法来告知服务器客户端已完成流式请求消息的发送，然后读取服务器的流式响应。标头可以在完成流式响应消息读取之前读取，而尾部*只能*在之后读取。请注意，我（为简单起见）选择在读取任何响应之前将所有消息流式传输到服务器，但请记住，也可以在发送完所有请求消息之前开始读取服务器响应。



```
using Apress.Sample.gRPC.v1;
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using System.Collections.Generic;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
LoggerFactory = loggerFactory
});
var countryClient = new CountryServiceClient(channel);
using var bidirectionnalStreamingCall = countryClient.Create();
var countriesToCreate = new List
{
new CountryCreationRequest {
Name = "France",
Description = "Western european country",
CreateDate = Timestamp.FromDateTime(DateTime.SpecifyKind(DateTime.UtcNow, DateTimeKind.Utc))
},
new CountryCreationRequest {
Name = "Poland",
Description = "Eastern european country",
CreateDate = Timestamp.FromDateTime(DateTime.SpecifyKind(DateTime.UtcNow, DateTimeKind.Utc))
}
};
// 写入
foreach (var countryToCreate in countriesToCreate)
{
await bidirectionnalStreamingCall.RequestStream.WriteAsync(countryToCreate);
Console.WriteLine($"国家 {countryToCreate.Name} 已设置为待创建");
}
// 告知服务器请求流已结束
await bidirectionnalStreamingCall.RequestStream.CompleteAsync();
// 读取
await foreach (var createdCountry in bidirectionnalStreamingCall.ResponseStream.ReadAllAsync())
{
Console.WriteLine($"{createdCountry.Name} 已创建，Id: {createdCountry.Id}");
}
// 读取标头和尾部
var bidirectionnalStreamingCallHeaders = await bidirectionnalStreamingCall.ResponseHeadersAsync;
var bidirectionnalStreamingCallTrailers = bidirectionnalStreamingCall.GetTrailers();
var myHeaderValue = bidirectionnalStreamingCallHeaders.GetValue("myHeaderName");
var myTrailerValue = bidirectionnalStreamingCallTrailers.GetValue("myTrailerName");
清单 7-9
调用 Create gRPC 函数，将流式消息写入请求，完成流式请求，读取流式响应，以及读取标头和尾部
```

清单 7-10 展示了 `Get RPC` 方法。此函数可以通过 `Get` 方法同步调用，或通过 `GetAsync` 方法异步调用。只有*一元*方法具有此特性。在 gRPC 函数调用后，响应会直接返回。*标头*可以在 `ResponseAsync` 属性之前读取，而*尾部*则*仅*能在之后读取。

```
using Apress.Sample.gRPC.v1;
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
LoggerFactory = loggerFactory
});
var countryClient = new CountryServiceClient(channel);
var countryCall = countryClient.GetAsync(new CountryIdRequest { Id = 1 });
var country = await countryCall.ResponseAsync;
Console.WriteLine($"{country.Id}: {country.Name}");
// 读取标头和尾部
var countryCallHeaders = await countryCall.ResponseHeadersAsync;
var countryCallTrailers = countryCall.GetTrailers();
var myHeaderValue = countryCallHeaders.GetValue("myHeaderName");
var myTrailerValue = countryCallTrailers.GetValue("myTrailerName");
// var country = await countryClient.GetAsync(new CountryIdRequest { Id = 1 }); // 同样有效，但无法访问标头和尾部
清单 7-10
调用 Get gRPC 函数（同步和异步），直接从服务器响应消息中读取，以及读取标头和尾部
```

你可能还记得第 3 章中介绍的*截止时间*，它是在客户端配置的超时设置。清单 7-11 展示了如何在任何 RPC 方法（一元、客户端流式、服务器流式、双向流式）中配置截止时间。如果超过截止时间，将抛出类型为 `RpcException` 的异常。请注意，也可以在 `RpcException` 中访问尾部，如清单 7-11 所示。

```
using Apress.Sample.gRPC.v1;
using Grpc.Core;
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
LoggerFactory = loggerFactory
});
var countryClient = new CountryServiceClient(channel);
var countryIdRequest = new CountryIdRequest { Id = 1 };
try
{
var countryCall = countryClient.GetAsync(countryIdRequest, deadline: DateTime.UtcNow.AddSeconds(30));
var country = await countryCall.ResponseAsync;
Console.WriteLine($"{country.Id}: {country.Name}");
// 读取标头和尾部
var countryCallHeaders = await countryCall.ResponseHeadersAsync;
var countryCallTrailers = countryCall.GetTrailers();
var myHeaderValue = countryCallHeaders.GetValue("myHeaderName");
var myTrailerValue = countryCallTrailers.GetValue("myTrailerName");
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.DeadlineExceeded)
{
Console.WriteLine($"获取 Id 为 {countryIdRequest.Id} 的国家已超时");
var trailers = ex.Trailers;
var correlationId = trailers.GetValue("correlationId");
}
catch (RpcException ex)
{
Console.WriteLine($"获取 Id 为 {countryIdRequest.Id} 的国家时发生错误");
var trailers = ex.Trailers;
var correlationId = trailers.GetValue("correlationId");
}
清单 7-11
设置 30 秒的截止时间，捕获截止时间异常和其他异常，并从 RpcException 的尾部获取自定义的 correlationId
```

gRPC 客户端允许开发者像 gRPC 服务端一样使用*拦截器*。这是一件很棒的事情，因为例如，你可以自定义日志消息，而不是使用作为参数传递给 gRPC `Channel` 的 `LoggerFactory`。gRPC 客户端*拦截器*的工作方式与 gRPC 服务端*拦截器*基本相同，只是需要实现的方法不同：

*   `AsyncClientStreamingCall`：用于客户端流式函数的调用*拦截器*
*   `AsyncDuplexStreamingCall`：用于双向流式函数的调用*拦截器*
*   `AsyncServerStreamingCall`：用于服务器流式函数的调用*拦截器*
*   `AsyncUnaryCall`：用于一元函数的调用*拦截器*

与服务端拦截器一样，你需要继承 `Interceptor` 类。例如，清单 7-12 展示了执行自定义日志记录的 `TracerInterceptor`。



```
using Grpc.Core;
using Grpc.Core.Interceptors;
using Microsoft.Extensions.Logging;
namespace CountryService.Client
{
public class TracerInterceptor : Interceptor
{
private readonly ILogger _logger;
public TracerInterceptor(ILogger logger)
{
_logger = logger;
}
public override AsyncClientStreamingCall AsyncClientStreamingCall(ClientInterceptorContext context, AsyncClientStreamingCallContinuation continuation)
where TRequest : class
where TResponse : class
{
_logger.LogDebug($"Executing {context.Method.Name} {context.Method.Type} method on server {context.Host}");
return continuation(context);
}
public override AsyncDuplexStreamingCall AsyncDuplexStreamingCall(ClientInterceptorContext context, AsyncDuplexStreamingCallContinuation continuation)
where TRequest : class
where TResponse : class
{
_logger.LogDebug($"Executing {context.Method.Name} {context.Method.Type} method on service {context.Method.ServiceName}");
return continuation(context);
}
public override AsyncServerStreamingCall AsyncServerStreamingCall(TRequest request, ClientInterceptorContext context, AsyncServerStreamingCallContinuation continuation)
where TRequest : class
where TResponse : class
{
_logger.LogDebug($"Executing {context.Method.Name} {context.Method.Type} method on service {context.Method.ServiceName}");
return continuation(request, context);
}
public override AsyncUnaryCall AsyncUnaryCall(TRequest request, ClientInterceptorContext context, AsyncUnaryCallContinuation continuation)
where TRequest : class
where TResponse : class
{
_logger.LogDebug($"Executing {context.Method.Name} {context.Method.Type} method on service {context.Method.ServiceName}");
return continuation(request, context);
}
}
}
清单 7-12
执行简单追踪的 TracerInterceptor
```

要使用清单 7-12 中的 `TracerInterceptor`，需要从 `LoggerFactory` 类创建一个日志记录器，将其从 gRPC *Channel* 中移除，并使用 `Intercept()` 方法（在同一个 *Channel* 实例上），该方法接受一个 `TracerInterceptor` 实例作为参数，而该实例本身又接受一个日志记录器实例，并将其传递给 `CountryServiceClient` 类构造函数。清单 7-13 展示了如何在 `GetAll()` RPC 方法上使用 `TracerInterceptor`。

```
using CountryService.Client;
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using Grpc.Core.Interceptors;
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var logger = loggerFactory.CreateLogger();
var channel = GrpcChannel.ForAddress("https://localhost:5001");
var countryClient = new CountryServiceClient(channel.Intercept(new TracerInterceptor(logger)));
using var serverStreamingCall = countryClient.GetAll(new Empty());
await foreach (var response in serverStreamingCall.ResponseStream.ReadAllAsync())
{
Console.WriteLine($"{response.Name}: {response.Description}");
}
logger.LogDebug("Call to GetAll function ended");
清单 7-13
将 TracerInterceptor 添加到 CountryServiceClient 类构造函数
```

如果你现在执行对 `GetAll` 函数的调用，应该会在控制台中看到如图 7-14 所示的日志。

![](img/506572_1_En_7_Fig14_HTML.jpg)

图 7-14

`TracerInterceptor` 在 `GetAll` 函数调用中的实际效果

最后需要了解的是，与用于 REST 调用的 `HttpClient` 类不同，gRPC 客户端是不可释放的，这意味着它不继承自 `IDisposable` 接口。gRPC *Channel* 是**可释放的**。一旦不再需要 gRPC *Channel*，应调用 `Dispose()` 来关闭所有活动调用（然后通过等待所有调用完成来确保没有活动调用），并释放执行 HTTP 调用的 `HttpMessageInvoker`。还应使用 `ShutDownAsync()` 方法，该方法会注销 gRPC *Channel*。清单 7-14 展示了如何释放和注销 gRPC *Channel*。

```
var channel = GrpcChannel.ForAddress("https://localhost:5001");
var countryClient = new CountryServiceClient(channel);
// 执行调用
channel.Dispose();
await channel.ShutdownAsync();
清单 7-14
释放和注销 gRPC Channel
```

为所有客户端重用同一个 gRPC *Channel* 有助于保持良好的性能。客户端无需在打开新套接字、协商 TLS（安全连接）以及打开新 HTTP/2 连接后重新建立 TCP 连接。必须通过避免调用 `ShutDownAsync()` 或 `Dispose()` 方法来确保 *Channel* 不被释放。

这并不是提升性能的唯一方法。请继续阅读，了解更多优化性能的方法。

## 优化性能

在本章的最后一节中，我将向你展示如何提升 gRPC 客户端的性能。我们可以调整不同的选项来优化性能，例如：

*   配置压缩（我们之前在服务器端配置过，所以现在我将展示如何在客户端启用并受益于压缩）

*   定义最大消息大小

*   保持 HTTP/2 连接打开，以避免连接的打开/关闭循环，从而防止一定的延迟

*   当达到限制时增加 HTTP/2 连接的数量，以避免调用被排队



### 利用压缩

第 5 章展示了如何在服务端配置压缩，具体使用了自定义压缩器提供程序：Brotli。压缩已配置好，但直到客户端发送 `accept-encoding` 请求头 `HeaderGrpcAcceptEncoding` 时才会启用。清单 7-15 展示了如何在服务端借助 `ServerCallContext` 类的 `GetHttpContext()` 方法（该方法返回当前 gRPC 请求的 `HttpContext`）检查请求头。

```
var headers = context.GetHttpContext().Request.Headers;
清单 7-15
从当前 gRPC 请求中获取请求头
```

当客户端传入包含值为 **“br”** 的 `accept-encoding` 请求头时，你应该能在服务端看到它，如图 7-15 所示。

![](img/506572_1_En_7_Fig15_HTML.jpg)

图 7-15

在服务端获取 `HeaderGrpcAcceptEncoding`

要实现压缩，你必须在客户端通过将 Brotli 压缩添加到 *Channel* 配置中来设置压缩，如清单 7-16 所示。（仅供参考，Brotli 在压缩效率上比 Gzip 高 20%。）

```
using CountryService.Client.Compression;
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using Grpc.Net.Client;
using Grpc.Net.Compression;
using Microsoft.Extensions.Logging;
using System;
using System.Collections.Generic;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
LoggerFactory = loggerFactory,
CompressionProviders = new List
{
new BrotliCompressionProvider()
}
});
// var countryClient = new CountryServiceClient(channel.Intercept(new TracerInterceptor(logger)));
var countryClient = new CountryServiceClient(channel);
using var serverStreamingCall = countryClient.GetAll(new Empty());
await foreach (var response in serverStreamingCall.ResponseStream.ReadAllAsync())
{
Console.WriteLine($"{response.Name}: {response.Description}");
}
channel.Dispose();
await channel.ShutdownAsync();
清单 7-16
在 gRPC Channel 上启用 Brotli 压缩
```

如果你运行客户端（`GetAll` RPC 方法），服务端应收到 `HeaderGrpcAcceptEncoding` 请求头，你可以在服务端日志中看到它，如图 7-16 所示。

![](img/506572_1_En_7_Fig16_HTML.jpg)

图 7-16

在客户端启用 Brotli 压缩提供程序并在服务端配置后，调用 `GetAll` 端点时的消息压缩效果

请注意，*只有响应消息被压缩*，请求消息不会被压缩。

自然，客户端会解压缩消息，你也可以在日志中看到这一点，如图 7-17 所示。

![](img/506572_1_En_7_Fig17_HTML.jpg)

图 7-17

客户端消息解压缩

### 定义消息大小限制

与服务端应用程序一样，gRPC 客户端也可以限制传入和传出消息的大小。这可以通过 `GrpcChannelOptions` 类进行配置，如清单 7-17 所示。

```
using CountryService.Client.Compression;
using Grpc.Net.Client;
using Grpc.Net.Compression;
using Microsoft.Extensions.Logging;
using System;
using System.Collections.Generic;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
LoggerFactory = loggerFactory,
CompressionProviders = new List
{
new BrotliCompressionProvider()
},
MaxReceiveMessageSize = 6291456, // 6 MB,
MaxSendMessageSize = 6291456 // 6 MB
});
var countryClient = new CountryServiceClient(channel);
清单 7-17
将传入和传出消息的最大大小设置为 6 MB
```

如果超过最大大小，将引发 `RpcException`。



### 保持 HTTP/2 连接活跃

定期发送 Ping 可以保持 HTTP/2 连接活跃。为了防止连接过早关闭，以便在后续调用中复用，这是一个好主意，因为建立新连接可能需要一些时间。清单 7-18 展示了如何配置一个 `SocketHttpHandler`，并将其绑定到 *GrpcChannelOptions* 类的 HttpHandler 属性上，从而在 *Channel* 上启用定期向服务器发送 Ping 的功能，例如每 15 秒发送一次：

```
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using System.Net.Http;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var handler = new SocketsHttpHandler
{
KeepAlivePingDelay = TimeSpan.FromSeconds(15)
};
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
LoggerFactory = loggerFactory,
HttpHandler = handler
});
// var countryClient = new CountryServiceClient(channel.Intercept(new TracerInterceptor(logger)));
var countryClient = new CountryServiceClient(channel);
清单 7-18
启用每 15 秒向服务器发送 Ping 以保持 HTTP/2 连接活跃
```

注意

你*必须*至少调用一次 RPC 方法才能启用 Ping；如果你只创建了一个 *Channel* 和/或只创建了一个客户端而没有进行任何调用，则不会向服务器发送任何 Ping。

可以设置 HTTP/2 连接的可复用次数限制。清单 7-19 展示了如何设置连接可复用的最大空闲时间为 5 分钟；超过 5 分钟后，空闲连接将被关闭，并且不再向服务器发送 Ping。也可以设置无限空闲时间。

```
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using System.Net.Http;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var handler = new SocketsHttpHandler
{
KeepAlivePingDelay = TimeSpan.FromSeconds(15),
PooledConnectionIdleTimeout = TimeSpan.FromMinutes(5), // Timeout.InfiniteTimeSpan 用于无限空闲连接
};
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
LoggerFactory = loggerFactory,
HttpHandler = handler
});
// var countryClient = new CountryServiceClient(channel.Intercept(new TracerInterceptor(logger)));
var countryClient = new CountryServiceClient(channel);
清单 7-19
为 HTTP/2 连接设置最大空闲时间为 5 分钟
```

最后，我建议确保 Ping 在指定时间后超时，因为有时服务器响应可能很慢，在这种情况下，如果 Ping 没有设置超时，可能会淹没服务器。清单 7-20 展示了如何将 Ping 的超时时间配置为 5 秒。

```
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using System.Net.Http;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var handler = new SocketsHttpHandler
{
KeepAlivePingDelay = TimeSpan.FromSeconds(15),
PooledConnectionIdleTimeout = TimeSpan.FromMinutes(5), // Timeout.InfiniteTimeSpan 用于无限空闲连接
KeepAlivePingTimeout = TimeSpan.FromSeconds(5)
};
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
LoggerFactory = loggerFactory,
HttpHandler = handler
});
// var countryClient = new CountryServiceClient(channel.Intercept(new TracerInterceptor(logger)));
var countryClient = new CountryServiceClient(channel);
清单 7-20
配置 Ping 的超时时间为 5 秒
```

你可以通过日志查看定期 Ping 的情况，如图 7-18 所示。

![](img/506572_1_En_7_Fig18_HTML.jpg)

图 7-18

记录设置为每 15 秒触发一次的 Ping

### 增加 HTTP/2 最大连接数

与 Kestrel 类似，默认服务器默认允许单个 HTTP/2 连接同时处理 100 个活跃请求。一个 gRPC 通道使用单个 HTTP/2 连接，有时工作负载可能需要超过 100 个并发请求。如果单个 HTTP/2 连接接收到超过 100 个调用会发生什么？它们会被排队，等待活跃请求处理结束。可以绕过这个限制，并指示 gRPC 通道在需要时打开额外的 HTTP/2 连接。清单 7-21 展示了如何通过 `SocketsHttpHandler` 类为同一个 Channel 启用多个 HTTP/2 连接。请注意，它可以与其他 SocketsHttpHandler 选项结合使用。

```
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using System;
using System.Net.Http;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.AddConsole();
logging.SetMinimumLevel(LogLevel.Trace);
});
var handler = new SocketsHttpHandler
{
KeepAlivePingDelay = TimeSpan.FromSeconds(15),
PooledConnectionIdleTimeout = TimeSpan.FromMinutes(5),
KeepAlivePingTimeout = TimeSpan.FromSeconds(5),
EnableMultipleHttp2Connections = true
};
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions {
LoggerFactory = loggerFactory,
HttpHandler = handler
});
// var countryClient = new CountryServiceClient(channel.Intercept(new TracerInterceptor(logger)));
var countryClient = new CountryServiceClient(channel);
清单 7-21
在 gRPC 通道上启用多个 HTTP/2 连接
```



## 从服务器获取消息验证错误

第 5 章向您介绍了一种解决方案，用于克服 ASP.NET Core gRPC 中缺乏原生消息验证的问题。如您所见，服务器会抛出一个状态为 `INVALIDARGUMENT` 的 `RpcException`，并将错误信息拼接在一起。在本节中，我提出了一种解决方案，允许您在客户端以更详细的方式获取错误——即以结构化方式接收以下内容：

*   引发验证错误的属性名称

*   导致验证错误的属性值

*   错误消息

我想您会同意，检索这些信息非常有用。与来自 `RpcException` 的 gRPC 错误消息相比，您将更容易解读这些错误。为此，请使用以下命令下载所需的包：

```
Install-Package Calzolari.Grpc.Net.Client.Validation
```

该包公开了一个名为 `GetValidationErrors()` 的扩展方法。如果使用该方法，当没有验证错误时，它将返回 null 结果。但我建议您在精确捕获 `INVALIDARGUMENT` 的 when 语句中使用它。这样您将拥有一个专门处理验证错误的 catch 块，使代码更清晰，如清单 7-22 所示。

```
using Apress.Sample.gRPC.v1;
using Calzolari.Grpc.Net.Client.Validation;
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using Grpc.Net.Client;
using Microsoft.Extensions.Logging;
using static Apress.Sample.gRPC.v1.CountryService;
var loggerFactory = LoggerFactory.Create(logging =>
{
logging.SetMinimumLevel(LogLevel.Trace);
});
var channel = GrpcChannel.ForAddress("https://localhost:5001", new GrpcChannelOptions
{
LoggerFactory = loggerFactory
});
var countryClient = new CountryServiceClient(channel);
using var bidirectionnalStreamingCall = countryClient.Create();
try
{
var countriesToCreate = new List
{
new CountryCreationRequest
{
Name = "Japan",
Description = "",
CreateDate =   Timestamp.FromDateTime(DateTime.SpecifyKind(DateTime.UtcNow, DateTimeKind.Utc))
}
};
// 写入
foreach (var countryToCreate in countriesToCreate)
{
await bidirectionnalStreamingCall.RequestStream.WriteAsync(countryToCreate);
Console.WriteLine($"国家 {countryToCreate.Name} 已设置为创建");
}
// 告知服务器请求流已结束
await bidirectionnalStreamingCall.RequestStream.CompleteAsync();
// 读取
await foreach (var createdCountry in bidirectionnalStreamingCall.ResponseStream.ReadAllAsync())
{
Console.WriteLine($"{createdCountry.Name} 已创建，Id: {createdCountry.Id}");
}
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.InvalidArgument)
{
var errors = ex.GetValidationErrors();
Console.WriteLine(ex.Message);
}
catch (RpcException ex)
{
Console.WriteLine(ex.Message);
}
清单 7-22
在 catch 块上使用 GetValidationErrors
```

更清晰了，不是吗？

执行此代码后，您将得到如图 7-19 所示的结果。

![](img/506572_1_En_7_Fig19_HTML.jpg)

图 7-19

使用 `GetValidationErrors` 扩展方法获取详细的验证错误

如果您正在使用我的服务器端包，我强烈建议您也使用客户端包。它确实帮助我调试了服务器返回的验证错误。尽情享用吧！

## 总结

在本章中，您学习了从本地和远程 proto 文件生成 C# 存根的基础知识、配置*通道*、创建 gRPC 客户端以及使用任何 gRPC 函数类型执行调用。您还学习了如何利用客户端拦截器以及如何为高负载场景提升性能。我并未涵盖 .NET 6 中所有 gRPC 客户端特性。例如，我展示了一个简单的控制台应用程序。在第 9 章（一个完整的 ASP.NET Core 6 项目）中，您将了解更多关于 ASP.NET Core 6 中 gRPC 客户端的内容，特别是如何将它们与依赖注入和 gRPC 客户端工厂一起使用。您还学习了如何设置截止时间（一个重要的特性）以及如何取消请求。最后，我分享了我的验证包，希望它也能对您有所帮助。在您开始创建 gRPC 应用程序之前，下一章中，我们将一起了解（对于感兴趣的人）如何通过一些基本技巧将遗留的 WCF 应用程序迁移到 gRPC。

