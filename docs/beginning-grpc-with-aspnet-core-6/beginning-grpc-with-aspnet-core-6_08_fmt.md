# 创建 ASP.NET Core gRPC 应用程序

现在我们来到了问题的核心。到目前为止，你已经通过探索 .NET 6、ASP.NET Core 6、gRPC 的基础知识以及 Protocol Buffers 语言（这对于任何 gRPC 服务的创建都至关重要，无论最终使用何种语言或框架），了解了使用 ASP.NET Core 构建 gRPC 服务的先决条件。是时候将你在前几章学到的所有知识付诸实践了。

在本章中，你将学习如何执行以下操作：

*   创建一个 ASP.NET Core gRPC 应用程序

*   创建并编译 Protobuf 文件

*   编写、配置和公开 gRPC 服务，并注册依赖项

*   使用 gRPCurl 和 gRPCui 工具进行测试

*   管理错误、处理响应并执行日志记录

*   执行消息验证

*   探索 Microsoft Azure 上对 ASP.NET Core gRPC 的支持

## 创建 ASP.NET Core gRPC 应用程序

在本节中，我将向你展示如何使用 Visual Studio 2022 创建一个服务器端 gRPC 应用程序。请注意，讨论 ASP.NET Core gRPC 应用程序指的是公开服务的服务器部分，而不是消费它的客户端。第 7 章将演示如何使用 .NET 6 中的控制台应用程序创建客户端。

首先，需要使用 Visual Studio 2022 来创建 ASP.NET Core 6 的 gRPC 应用程序。打开 Visual Studio 2022 并选择 `ASP.NET Core gRPC Service` 模板。你可以在搜索栏中输入 `grpc` 以更快地找到它，如图 5-1 所示。

![图 5-1：查找并选择 `ASP.NET Core gRPC Services` 模板](img/506572_1_En_5_Fig1_HTML.jpg)

选择后，单击“下一步”进入配置选项，如图 5-2 所示。为你的项目命名，选择创建应用程序的位置，为解决方案命名，然后单击“下一步”。

![图 5-2：设置项目名称、解决方案名称和磁盘上的应用程序位置](img/506572_1_En_5_Fig2_HTML.jpg)

最后一步是选择 .NET 6 运行时，如图 5-3 所示。我们这里不会使用 Docker，因此单击“创建”。

![图 5-3：选择 .NET 6 运行时](img/506572_1_En_5_Fig3_HTML.jpg)

Visual Studio 会生成包含默认文件的解决方案，例如第 2 章中介绍的标准 ASP.NET Core 文件（`lauchSettings.json`、`Program.cs` 和 `appsettings.json`）。还有一些你不需要的额外文件。你可以删除以下由 Visual Studio 创建的默认文件：

*   `greet.proto`

*   `GreeterService.cs`

我将向你展示如何创建 Protobuf 文件、编译它，并根据生成的代码编写相关的 gRPC 服务。

关于 NuGet 包，你无需安装任何内容。编写、编译和从生成的代码编写 gRPC 服务所需的一切都已就绪。模板中包含的三个主要包是：

*   `Google.Protobuf`：用于生成的代码（Google Protobuf 类型和 Well-Known Types）。

*   `Grpc.Asp.NetCore.Server.ClientFactory`：包含在 ASP.NET Core 中编写 gRPC 服务所需的一切，包括在 ASP.NET Core gRPC 应用程序中编写 gRPC 客户端（例如，你可能需要连接到另一个 gRPC 服务）的必要组件，这通过 `Grpc.Net.ClientFactory` 包实现。`Grpc.Net.ClientFactory` 是我们将在任何 .NET 应用程序中用于编写 gRPC 客户端的包。

*   `Grpc.Tools`：包含你可能想要在 proto 文件中导入的所有 proto 文件（引用）（例如，如你在前一章中看到的 Well-Known Types）。

图 5-4 显示了由 Visual Studio 生成的默认 ASP.NET Core gRPC 模板。

![图 5-4：默认的 ASP.NET Core gRPC 应用程序模板](img/506572_1_En_5_Fig4_HTML.jpg)

## 创建并编译 Protobuf 文件

本节将教你如何在 Visual Studio 中创建并编译一个 Protobuf 文件，以描述一组服务。我将沿用前几章中的同一个示例。我们将一起构建一个名为 `CountryService` 的服务（类），该服务允许用户创建、更新、删除和查找国家，并导入一个包含国家列表的文件以保存到数据库中。

我将使用所有可能的 gRPC 服务（在第 3 章中介绍）来创建 CRUD 操作：`一元`、`客户端流式`、`服务器流式` 和 `双向流式`。在传输大量数据时，无论是从客户端到服务器，还是从服务器到客户端（或双向），流式服务都能提供显著的性能提升。为此，我们将实现以下服务：

*   使用双向流式服务创建多个国家的列表（创建/创建确认发送给客户端）

*   使用客户端流式服务删除一个或多个国家

*   使用服务器流式服务检索所有国家

*   使用一元服务获取单个国家

*   使用一元服务更新单个国家

一个国家具有如下属性：

*   `ID`

*   名称

*   描述

*   旗帜（图片）

*   `创建日期`

*   `更新日期`

清单 5-1 展示了将要创建的 `country.proto` 文件。

```
syntax = "proto3";
package gRPCDemo.v1;
option csharp_namespace = "Apress.Sample.gRPC";
import "google/protobuf/empty.proto";
import "google/protobuf/timestamp.proto";
service CountryService {
rpc GetAll(google.protobuf.Empty) returns (stream CountryReply) {}
rpc Get(CountryIdRequest) returns (CountryReply) {}
rpc Delete(stream CountryIdRequest) returns (google.protobuf.Empty) {}
rpc Update(CountryUpdateRequest) returns (google.protobuf.Empty) {}
rpc Create(stream CountryCreationRequest) returns (stream CountryCreationReply) {}
}
message CountryReply {
int32 Id = 1;
string Name = 2;
string Description = 3;
bytes Flag = 4;
google.protobuf.Timestamp CreateDate = 5;
google.protobuf.Timestamp UpdateDate = 6;
}
message CountryIdRequest {
int32 Id = 1;
}
message CountryUpdateRequest {
int32 Id = 1;
string Description = 3;
google.protobuf.Timestamp UpdateDate = 6;
}
message CountryCreationRequest {
string Name = 2;
string Description = 3;
bytes Flag = 4;
google.protobuf.Timestamp CreateDate = 5;
}
message CountryCreationReply {
int32 Id = 1;
string Name = 2;
}
```

清单 5-1 `country.proto` 文件

现在，让我们进入 Visual Studio 并创建 `country.proto`。在解决方案资源管理器中右键单击 `Protos` 文件夹，选择“添加”，然后单击“新建项”，如图 5-5 所示。

![图 5-5：向解决方案添加新项](img/506572_1_En_5_Fig5_HTML.jpg)

“添加新项”窗口打开，如图 5-6 所示。向下滚动并选择“协议缓冲区文件”类型，将文件命名为 `country.proto`。然后单击“添加”按钮。

![图 5-6：添加协议缓冲区文件 (`country.proto`)](img/506572_1_En_5_Fig6_HTML.jpg)

将协议缓冲区代码（清单 5-1）添加到 `country.proto` 文件中（确保它已在 `CountryService.Web.csproj` 文件中注册），如下所示：

然后，通过在终端窗口中运行命令 `dotnet build` 来编译解决方案。编译应该成功，如图 5-7 所示。

![](img/506572_1_En_5_Fig7_HTML.jpg)

图 5-7

在终端窗口中运行 `dotnet build` 命令

Visual Studio 正在后台执行 `Protoc.exe` 可执行文件，该文件将 proto 文件编译为 C# 存根。我在前一章中没有提供太多细节的原因在于 Visual Studio 会处理其执行过程。你无需学习 `Protoc` 命令。你可以在“输出”窗口中查看详细的编译日志，以了解 Visual Studio 执行的操作，如图 5-8 所示。Protoc 命令需要在 Windows 上使用绝对路径才能执行，因此我截断了命令以便于阅读。

![](img/506572_1_En_5_Fig8_HTML.jpg)

图 5-8

由 Visual Studio 处理的 Protoc 命令执行

即使 Visual Studio 为你管理了一切，你仍然可以覆盖许多编译选项。如果你感兴趣，可以阅读 GitHub 上的以下教程：[`https://github.com/grpc/grpc/blob/master/src/csharp/BUILD-INTEGRATION.md`](https://github.com/grpc/grpc/blob/master/src/csharp/BUILD-INTEGRATION.md)。

编译完成后，转到 `obj/Debug/.NET6.0/Protos` 文件夹（在你的解决方案文件夹中），你应该会看到两个生成的文件，如第 4 章所述：

*   `Country.cs`：包含编译为 C# 的消息
*   `CountryGrpc.cs`：包含编译为 C# 的服务定义

图 5-9 显示了 `{SolutionPath}/obj/Debug/.net6.0/Protos` 文件夹中生成的文件。

![](img/506572_1_En_5_Fig9_HTML.jpg)

图 5-9

生成的文件

这两个文件的组合被称为 `gRPC 存根`，即协议缓冲区被编译成特定语言（此处为 C#）的产物。

现在，你已经准备好编写 `CountryService` 的具体实现了！

## 编写、配置和公开 gRPC 服务

正如您刚刚读到的，这些服务现在已被编译成 `gRPC 存根`（在 C# 中）。现在，您必须根据 Protoc 生成的 `abstract` 类（一个不能直接实例化的基类）来编写服务。清单 5-2 展示了在 `CountryGrpc.cs` 文件中生成的抽象 `CountryServiceBase` 类。

```
[grpc::BindServiceMethod(typeof(CountryService), "BindService")]
public abstract partial class CountryServiceBase
{
public virtual global::System.Threading.Tasks.Task GetAll(global::Google.Protobuf.WellKnownTypes.Empty request, grpc::IServerStreamWriter responseStream, grpc::ServerCallContext context)
{
throw new grpc::RpcException(new grpc::Status(grpc::StatusCode.Unimplemented, ""));
}
public virtual global::System.Threading.Tasks.Task Get(global::Apress.Sample.gRPC.CountryIdRequest request, grpc::ServerCallContext context)
{
throw new grpc::RpcException(new grpc::Status(grpc::StatusCode.Unimplemented, ""));
}
public virtual global::System.Threading.Tasks.Task Delete(grpc::IAsyncStreamReader requestStream, grpc::ServerCallContext context)
{
throw new grpc::RpcException(new grpc::Status(grpc::StatusCode.Unimplemented, ""));
}
public virtual global::System.Threading.Tasks.Task Update(global::Apress.Sample.gRPC.CountryUpdateRequest request, grpc::ServerCallContext context)
{
throw new grpc::RpcException(new grpc::Status(grpc::StatusCode.Unimplemented, ""));
}
public virtual global::System.Threading.Tasks.Task Create(grpc::IAsyncStreamReader requestStream, grpc::IServerStreamWriter responseStream, grpc::ServerCallContext context)
{
throw new grpc::RpcException(new grpc::Status(grpc::StatusCode.Unimplemented, ""));
}
}
```

清单 5-2 `CountryServiceBase` 类

要编写 gRPC 服务，请在您的 Services 文件夹中创建一个新类，如图 5-10 所示。

![](img/506572_1_En_5_Fig10_HTML.jpg)

图 5-10

创建一个新类

将新类命名为 `CountryGrpcService`，然后点击“创建”。创建完成后，它应该看起来像清单 5-3 所示。

```
namespace CountryService.Web.Services
{
public class CountryGrpcService
{
}
}
```

清单 5-3 新创建的 `CountryGrpcService` 类

请注意，默认情况下未应用文件范围的命名空间，因此您可以删除命名空间声明下方的大括号。下一步是实现 `CountryGrpcService` gRPC 服务，使其继承自 `CountryServiceBase` 类。此类嵌套在生成的 `CountryService` 中，而 `CountryService` 属于 `Apress.Sample.gRPC` 命名空间。为了使代码更清晰，我使用 `static` 语句来缩短声明 `Apress.Sample.gRPC.CountryService.CountryServiceBase`，如清单 5-4 所示。

```
using static Apress.Sample.gRPC.CountryService;
namespace CountryService.Web.Services;
public class CountryGrpcService : CountryServiceBase
{
}
```

清单 5-4 继承自 `CountryServiceBase` 类

接下来，复制并粘贴清单 5-2 中的 `CountryServiceBase` 虚方法，并进行以下修改：

*   将 `virtual` 关键字替换为 `override`，因为您正在重写方法
*   移除 `global::System.Threading.Tasks` 命名空间，因为它已作为 `using` 语句导入到文件顶部
*   从每个声明的 `Empty` 类型中移除 `global::Google.Protobuf.WellKnownTypes` 命名空间，并在文件顶部的 `using` 语句中添加一次
*   在所有地方移除 `global::Apress.Sample.gRPC`，并将其作为 `using` 语句添加
*   移除所有剩余的 `grpc::` 命名空间，并改为导入 `Grpc.Core` 命名空间作为 `using` 语句
*   在 `Task` 关键字之前添加 `async` 关键字

完成快速清理后，`CountryGrpcService` 类应看起来像清单 5-5 所示。

```
using Apress.Sample.gRPC;
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using static Apress.Sample.gRPC.CountryService;
namespace CountryService.Web.Services;
public class CountryGrpcService : CountryServiceBase
{
public override async Task GetAll(Empty request, IServerStreamWriter responseStream, ServerCallContext context)
{
throw new RpcException(new Status(StatusCode.Unimplemented, ""));
}
public override async Task Get(CountryIdRequest request, ServerCallContext context)
{
throw new RpcException(new Status(StatusCode.Unimplemented, ""));
}
public override async Task Delete(IAsyncStreamReader requestStream, ServerCallContext context)
{
throw new RpcException(new Status(StatusCode.Unimplemented, ""));
}
public override async Task Update(CountryUpdateRequest request, ServerCallContext context)
{
throw new RpcException(new Status(StatusCode.Unimplemented, ""));
}
public override async Task Create(IAsyncStreamReader requestStream, IServerStreamWriter responseStream, ServerCallContext context)
{
throw new RpcException(new Status(StatusCode.Unimplemented, ""));
}
}
```

清单 5-5
公开所需 gRPC 服务的 `CountryService`

这段代码已准备好运行，但它只会向客户端返回一个状态为 `UNIMPLEMENTED` 的 gRPC 状态。要返回错误状态（除 `OK` 之外的所有状态已在第 3 章中介绍），您必须抛出一个 `RpcException`，它接受一个 `StatusCode` 和一个字符串作为参数，您可以在其中添加详细信息。我们将在本章后面进一步深入探讨错误管理。

您可能会注意到，每个 gRPC 函数在输入时接收一条消息（`Empty` 或由您设计的消息），并在输出非流式传输时返回一条消息（`Empty` 或由您创建的消息）。输入和输出流式传输的消息不由 gRPC 函数返回，而是作为函数的参数。任何输入流式传输的消息的类型都是 `IAsyncStreamReader<TMessage>`，任何输出流式传输的消息的类型都是 `IServerStreamWriter<TMessage>`。

`ServerContext` 参数是 gRPC 的 `HttpContext`，包含当前请求的所有上下文信息，如果用户已通过身份验证，甚至包括用户数据。我们将在第 [14](https://doi.org/10.1007/978-1-4842-8008-9_14) 章中回到这个参数，届时我将解释 ASP.NET Core gRPC 中的身份验证。

这段代码已准备好运行，但尚未准备好向 Web 公开。要公开它，您必须转到 `Program.cs` 文件，并在 `UseEndpoints` 中间件中声明该服务，如清单 5-6 所示。

```
using CountryService.Web.Services;
var builder = WebApplication.CreateBuilder(args);
// 向容器添加服务。
builder.Services.AddGrpc();
var app = builder.Build();
app.MapGrpcService();
// 配置 HTTP 请求管道。
app.MapGet("/", () => "与 gRPC 端点的通信必须通过 gRPC 客户端进行。要了解如何创建客户端，请访问：https://go.microsoft.com/fwlink/?linkid=2086909");
app.Run();
```

清单 5-6
配置 `Program.cs` 文件以公开 `CountryGrpcService`

要完成您的 gRPC 服务，请添加一个服务层，用于管理 Country 实体上的 CRUD 操作，并使用该服务编写您的 gRPC 服务类。我们将其命名为 `CountryManagementService`。您需要将其注册到 ASP.NET Core 依赖注入系统中，并将其注入到需要添加的 `CountryGrpcService` 构造函数中。ASP.NET Core gRPC 像任何 ASP.NET Core 应用程序一样支持依赖注入，正如您在第 2 章中所见。为了尽可能顺利地指导您编写这些 gRPC 服务，我们将编写一个简单的 `CountryManagementService` 类，它公开一个硬编码的国家/地区集合。我们将在第 9 章中重新审视该服务，届时您将学习构建一个完全分层的应用程序，其中包含数据库、数据访问层、服务层和作为领域实体的 `数据传输对象 (DTO)`，并发现依赖注入的最佳实践。

清单 5-7 展示了包含基本 CRUD 操作的 `CountryManagementService` 类。我使用 `async` 和 `await` 关键字实现异步操作。

# 简单的 CountryManagementService 类

```csharp
using Google.Protobuf.WellKnownTypes;
using Apress.Sample.gRPC;

namespace CountryService.Web;

public class CountryManagementService
{
    private readonly List<CountryReply> _countries = new(); // C# 9 语法 “改进的目标类型推断”

    public CountryManagementService()
    {
        _countries.Add(new CountryReply { Id = 1, Name = "Canada", Description = "Canada has at least 32 000 lakes", CreateDate = Timestamp.FromDateTime(DateTime.SpecifyKind(new DateTime(2021, 1, 2), DateTimeKind.Utc)) });
        _countries.Add(new CountryReply { Id = 2, Name = "USA", Description = "Yellowstone has 300 to 500 geysers", CreateDate = Timestamp.FromDateTime(DateTime.SpecifyKind(new DateTime(2021, 1, 2), DateTimeKind.Utc)) });
        _countries.Add(new CountryReply { Id = 3, Name = "Mexico", Description = "Mexico is crossed by Sierra Madre Oriental and Sierra Madre Occidental mountains", CreateDate = Timestamp.FromDateTime(DateTime.SpecifyKind(new DateTime(2021, 1, 2), DateTimeKind.Utc)) });
    }

    public async Task<List<CountryReply>> GetAllAsync()
    {
        return await Task.FromResult(_countries.ToArray());
    }

    public async Task<CountryReply> GetAsync(CountryIdRequest country)
    {
        return await Task.FromResult(_countries.FirstOrDefault(x => x.Id == country.Id));
    }

    public async Task DeleteAsync(IEnumerable<CountryReply> countries)
    {
        var ids = countries.Select(x => x.Id).ToList();
        _countries.RemoveAll(x => ids.Contains(x.Id));
        await Task.CompletedTask;
    }

    public async Task UpdateAsync(CountryUpdateRequest country)
    {
        var countryToUpdate = _countries.FirstOrDefault(x => x.Id == country.Id);
        if (countryToUpdate != null)
        {
            countryToUpdate.Description = country.Description;
            countryToUpdate.UpdateDate = country.UpdateDate;
        }
        await Task.CompletedTask;
    }

    public async Task<List<CountryCreationReply>> CreateAsync(List<CountryRequest> countries)
    {
        var countryCreationReply = new CountryCreationReply();
        var newCountries = new List<CountryReply>();
        var count = _countries.Count;
        countries.ForEach(country => {
            var existingCountry = _countries.FirstOrDefault(x => x.Name == country.Name);
            if (existingCountry == null)
            {
                newCountries.Add(new CountryReply
                {
                    Id = ++count,
                    Name = country.Name,
                    Description = country.Description,
                    Flag = country.Flag,
                    CreateDate = Timestamp.FromDateTime(DateTime.SpecifyKind(new DateTime(2021, 1, 2), DateTimeKind.Utc))
                });
            }
        });
        _countries.AddRange(newCountries);
        return await Task.FromResult(newCountries.Select(x => new CountryCreationReply { Id = x.Id, Name = x.Name }).ToList());
    }
}
```

要使用`CountryManagementService`类，需在你之前创建的 gRPC 服务中消费它，并且必须在依赖注入系统中注册它，如清单 5-8 所示。请注意，该服务以单例生命周期注册，这意味着只会创建该服务的一个实例，因此对硬编码国家列表的任何操作都将保留在内存中，除非你停止并重新启动应用程序。

## 将 CountryManagementService 类注册为单例

```csharp
using CountryService.Web;
using CountryService.Web.Services;

var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务
builder.Services.AddGrpc();
builder.Services.AddSingleton<CountryManagementService>();

var app = builder.Build();

app.MapGrpcService<CountryGrpcService>();

// 配置 HTTP 请求管道
app.MapGet("/", () => "Communication with gRPC endpoints must be made through a gRPC client. To learn how to create a client, visit: https://go.microsoft.com/fwlink/?linkid=2086909");

app.Run();
```

接下来，如果尚未完成，你需要在`CountryGrpcService`类中添加一个构造函数，并在构造函数中注入`CountryManagementService`类。然后你就可以编写 gRPC 服务的最终实现了。如你所见，读取或写入流式消息非常直接。使用`IAsyncStreamReader<T>`参数上的`ReadAllAsync()`方法和`IAsyncStreamWriter<T>`参数上的`WriteAsync`方法，然后遍历项目。

*一元*服务是最容易实现的，如清单 5-9 所示。

# gRPC 服务配置与实现

## CountryGrpcService 实现

```csharp
using Apress.Sample.gRPC;
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using static Apress.Sample.gRPC.CountryService;

namespace CountryService.Web.Services;

public class CountryGrpcService : CountryServiceBase
{
    private readonly CountryManagementService _countryManagementService;

    public CountryGrpcService(CountryManagementService countryManagementService)
    {
        _countryManagementService = countryManagementService;
    }

    public override async Task GetAll(Empty request, IServerStreamWriter responseStream, ServerCallContext context)
    {
        // 将所有找到的国家流式传输到客户端
        var countries = await _countryManagementService.GetAllAsync();
        foreach (var country in countries)
        {
            await responseStream.WriteAsync(country);
        }
        await Task.CompletedTask;
    }

    public override async Task Get(CountryIdRequest request, ServerCallContext context)
    {
        // 在 gRPC 响应中向客户端发送单个国家
        return await _countryManagementService.GetAsync(request);
    }

    public override async Task Delete(IAsyncStreamReader requestStream, ServerCallContext context)
    {
        // 读取并存储所有流式输入消息
        var countryIdRequestList = new List();
        await foreach (var countryIdRequest in requestStream.ReadAllAsync())
        {
            countryIdRequestList.Add(countryIdRequest);
        }
        // 一次性删除所有流式传输的国家
        await _countryManagementService.DeleteAsync(countryIdRequestList);
        return new Empty();
    }

    public override async Task Update(CountryUpdateRequest request, ServerCallContext context)
    {
        // 从 gRPC 请求中读取输入消息
        await _countryManagementService.UpdateAsync(request);
        return new Empty();
    }

    public override async Task Create(IAsyncStreamReader requestStream, IServerStreamWriter responseStream, ServerCallContext context)
    {
        // 在执行任何操作之前，读取并存储所有流式输入消息
        var countryCreationRequestList = new List();
        await foreach (var countryCreationRequest in requestStream.ReadAllAsync())
        {
            countryCreationRequestList.Add(countryCreationRequest);
        }
        // 一次性调用 countryManagementService 执行创建操作
        var createdCountries = await _countryManagementService.CreateAsync(countryCreationRequestList);
        // 将所有创建的国家流式传输到客户端
        foreach (var country in createdCountries)
        {
            await responseStream.WriteAsync(country);
        }
    }
}
```

清单 5-9 使用多个 gRPC 服务实现的 `CountryGrpcService` 类

## 配置 gRPC 服务选项

以下任务是可选的，但可以添加一些选项来更改/改进 gRPC 服务的行为。第 3 章向你介绍了在用于构建 gRPC 客户端的 `gRPC Channel` 类中添加一些选项的过程，你可以在服务器端执行相同的操作。你可以全局应用以下选项（每个服务一次）或应用于特定服务：

*   `MaxSendMessageSize`：对应于服务器发送消息的最大字节大小。如果未设置值，则大小不受限制；如果设置了值且消息超过该限制，将引发`RpcException`。

*   `MaxReceivedMessageSize`：与上一个选项相同，但针对发送到服务器的消息。如果未设置值，则默认值为 4 MB。要将值设置为无限制，必须将其设置为 null。如果大小超过限制，将引发`RpcException`。

*   `CompressionProviders`：压缩提供程序集合。若未设置提供程序，默认使用的压缩算法为 Gzip*。你可以自定义 Gzip 压缩，和/或添加自己的压缩提供程序。

*   `ResponseCompressionAlgorithm`：应用于消息压缩的算法的字符串值。如果未设置，所选算法将是 `CompressionProviders` 集合中第一个与客户端通过 `grpc-accept-encoding` 标头匹配的算法。Gzip 是默认的压缩算法，无需将其添加到 `CompressionProviders` 集合中。

*   `ResponseCompressionLevel`：传递给压缩提供程序的压缩级别。如果未设置，压缩提供程序应实现一个默认的压缩级别。

清单 5-10 演示了基于 Brotli 压缩算法的自定义压缩提供程序。

```csharp
using Grpc.Net.Compression;
using System.IO;
using System.IO.Compression;

namespace CountryService.gRPC.Compression;

public class BrotliCompressionProvider : ICompressionProvider
{
    private readonly CompressionLevel? _compressionLevel;

    public BrotliCompressionProvider(CompressionLevel compressionLevel)
    {
        _compressionLevel = compressionLevel;
    }

    public BrotliCompressionProvider()
    {
    }

    public string EncodingName => "br"; // 必须与 grpc-accept-encoding 匹配

    public Stream CreateCompressionStream(Stream outputStream, CompressionLevel? compressionLevel)
    {
        if (_compressionLevel.HasValue)
            return new BrotliStream(outputStream, compressionLevel ?? _compressionLevel.Value, true);
        else if (!_compressionLevel.HasValue && compressionLevel.HasValue)
            return new BrotliStream(outputStream, compressionLevel.Value, true);

        return new BrotliStream(outputStream, CompressionLevel.Fastest, true);
    }

    public Stream CreateDecompressionStream(Stream stream)
    {
        return new BrotliStream(stream, CompressionMode.Decompress);
    }
}
```

清单 5-10 使用 Brotli 的自定义 gRPC 压缩提供程序

### 注意事项

Brotli 压缩算法提供了比 Gzip 更高的压缩效率。我强烈建议使用它。

清单 5-11 展示了 `Program.cs` 文件中的消息大小和压缩选项。

# 使用 gRPCurl 和 gRPCui 工具进行测试

`gRPCurl` 和 `gRPCui` 是类似的工具，允许开发者测试其 gRPC 服务。`gRPCurl` 是用于 gRPC 服务的 `curl` 工具，它是一个用于调用远程 URI 的命令行工具。您可以在此处了解更多关于 `curl` 工具的信息：[`https://curl.se/`](https://curl.se/)。`gRPCui` 基于 `gRPCurl`，它本质上是一个构建在 `gRPCurl` 之上的图形用户界面 (GUI)，`gRPCurl` 在后台运行。

在本节中，我们将继续使用本书开头一直在使用的 `gRPC.v1.CountryService`。

## gRPCurl

`gRPCurl` 是一个很棒的工具，它允许您像 Postman 一样调用 gRPC 端点，但它的功能不止于此：它还能让您列出可用服务并对其进行描述（显示服务定义）。为此，它需要知道服务定义（protos）。有两种方式可以向 `gRPCurl` 提供这些信息：

*   将 proto 文件作为参数传递给 `gRPCurl` 命令行

*   使用 gRPC 反射进行反射

在本书中，我只会介绍 `gRPCurl` 与 gRPC 反射结合使用的方法，因为这是最简单的方式。ASP.NET Core 原生支持它。

首先，您需要从包管理器窗口使用清单 5-12 中所示的命令安装 `Grpc.AspNetCore.Server.Reflection` NuGet 包。

```
Install-Package Grpc.AspNetCore.Server.Reflection
```

图 5-11 显示了在包管理器窗口中执行的命令。

![](img/506572_1_En_5_Fig11_HTML.jpg)

图 5-11

从包管理器窗口安装 `Grpc.AspNetCore.Server.Reflection`

安装 `Grpc.AspNetCore.Server.Reflection` 后，转到 `Program.cs` 文件，使用 `AddGrpcReflection` 方法注册 gRPC 反射，并使用 `MapGrpcReflectionService` 方法将其应用于端点，如清单 5-13 所示（为清晰起见，我移除了上一节添加的选项）。

```
using CountryService.Web;
using CountryService.Web.Services;
var builder = WebApplication.CreateBuilder(args);
// 向容器添加服务。
builder.Services.AddGrpc();
builder.Services.AddGrpcReflection();
builder.Services.AddSingleton();
var app = builder.Build();
app.MapGrpcReflectionService();
app.MapGrpcService();
// 配置 HTTP 请求管道。
app.MapGet("/", () => "与 gRPC 端点的通信必须通过 gRPC 客户端进行。要了解如何创建客户端，请访问：https://go.microsoft.com/fwlink/?linkid=2086909");
app.Run();
```

gRPC 服务器已准备好接收 `gRPCurl` 的请求，但 `gRPCurl` 尚未设置。由于它是一个使用 Go 编程语言实现的工具，您必须安装 Go 才能运行它。您可以从 [`https://golang.org/doc/install`](https://golang.org/doc/install) 下载 Go。

如果您使用的是 Windows，则必须运行刚刚下载的安装程序，如图 5-12 所示。

![](img/506572_1_En_5_Fig12_HTML.jpg)

图 5-12

在 Windows 上安装 Go

确保 Go 已安装在您的 Windows 环境变量中。如果您不知道如何操作，可以按照 [`https://www.geeksforgeeks.org/how-to-install-go-on-windows/`](https://www.geeksforgeeks.org/how-to-install-go-on-windows/) 上的完整教程进行操作。

现在，您可以在 PowerShell 命令窗口中使用两个命令下载并安装 `gRPCurl`，如清单 5-14 所示。

```
go get github.com/fullstorydev/grpcurl/...
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest
```

提示 我建议以管理员身份运行 PowerShell。在我的电脑上，如果不这样做，PowerShell 就无法正常工作。

如果一切顺利，不会出现错误消息，您应该能够运行 `grpcurl -help` 命令，如图 5-13 所示。

![](img/506572_1_En_5_Fig13_HTML.png)

图 5-13

使用 `grpcurl -help` 命令验证 `gRPCurl` 安装

现在您可以测试您的 gRPC ASP.NET Core 应用程序了。别忘了先使用 `dotnet run` 命令运行您的应用程序，如图 5-14 所示。

![](img/506572_1_En_5_Fig14_HTML.jpg)

图 5-14

运行 ASP.NET Core gRPC 应用程序

在另一个 PowerShell 窗口中，输入清单 5-15 所示的命令，列出你的应用正在公开的所有 gRPC 服务。

```
grpccurl localhost:{yourport} list
```

图 5-15 显示了输出结果。

![](img/506572_1_En_5_Fig15_HTML.jpg)

图 5-15

列出已公开的 gRPC 服务

正如预期，输出结果是 `gRPC.v1.CountryService`。回想一下，我们在 `country.proto` 文件中将 `package` 指令的值设置为 `gRPCDemo.v1`，正如你所见，它作为前缀加在了 gRPC 服务 `CountryService` 之前。

由此，你现在可以复用相同的命令，只需将服务名称作为参数添加，即可列出该服务的每个 RPC 函数，如清单 5-16 所示。

```
grpccurl localhost:{yourport} list gRPCDemo.v1.CountryService
```

图 5-16 显示了输出结果。

![](img/506572_1_En_5_Fig16_HTML.jpg)

图 5-16

使用 `gRPCurl` `list` 命令列出 RPC 函数的输出结果

同样如预期，我们之前定义的所有 RPC 函数都列在这里。如果你现在想获取某个 RPC 函数的描述，可以使用 `describe` 命令参数，该参数以 RPC 函数的完整名称作为参数，如清单 5-17 所示，以 `gRPCDemo.v1.CountryService.Create` RPC 函数为例。

# gRPCurl

`grpccurl localhost:{yourport} describe gRPCDemo.v1.CountryService.Create`  
清单 5-17  
使用 `describe` 命令参数获取 `gRPCDemo.v1.CountryService.Create` RPC 函数描述

图 5-17 显示了输出结果，即 `Create` 函数的 proto 定义。

![](img/506572_1_En_5_Fig17_HTML.jpg)

图 5-17 `gRPCDemo.v1.CountryService.Create` 函数定义输出

你甚至可以对 `gRPCDemo.v1.CountryService` 使用 `describe` 命令参数，它会提供比 `list` 命令参数更详细的服务信息，如清单 5-18 所示。

```
grpccurl localhost:{yourport} describe gRPCDemo.v1.CountryService
清单 5-18
描述 gRPCDemo.v1.CountryService
```

图 5-18 显示了输出结果。

![](img/506572_1_En_5_Fig18_HTML.jpg)

图 5-18 描述 `gRPCDemo.v1.CountryService` 的输出结果

那么，消息描述呢？同样可以使用相同的命令来获取。与 RPC 函数类似，你需要将消息的完整名称作为参数传递；例如，清单 5-19 展示了获取 `gRPCDemo.v1.CountryCreationRequest` 消息的描述。

```
grpccurl localhost:{yourport} describe gRPCDemo.v1.CountryCreationRequest
清单 5-19
获取 gRPCDemo.v1.CountryCreationRequest 消息描述
```

图 5-19 显示了 `gRPCDemo.v1.CountryCreationRequest` 消息的输出结果。

![](img/506572_1_En_5_Fig19_HTML.jpg)

图 5-19 `gRPCDemo.v1.CountryCreationRequest` 消息描述输出

是时候测试你的端点（endpoints）了！gRPCurl 支持空消息请求（无参数）、空消息响应、流式请求和流式响应。所有在参数中传递的数据都可以是 JSON 格式或文本格式。为了可读性，我将以 JSON 格式为例进行演示。Google 在 [`https://developers.google.com/protocol-buffers/docs/proto3#json`](https://developers.google.com/protocol-buffers/docs/proto3%2523json) 上详细记录了消息的 JSON 表示形式。

例如，让我们测试 `GetAll()` RPC 函数，它不接受参数，并流式返回 `CountryReply` 消息的集合。匹配所需 RPC 函数的参数应遵循以下模式：`{ServiceFullName}/{FunctionName}`。

清单 5-20 显示了调用 `GetAll` gRPC 端点的命令。

```
grpcurl localhost:{yourport} gRPCDemo.v1.CountryService/GetAll
清单 5-20
调用 GetAll gRPC 端点
```

图 5-20 显示了该命令的输出结果。请注意，结果已逐个流式输出。

![](img/506572_1_En_5_Fig20_HTML.jpg)

图 5-20 `GetAll` 调用输出结果

现在让我们尝试一个一元函数，比如 `Get` gRPC 端点。此 gRPC 端点将 `CountryIdRequest` 消息作为参数。当你尝试调用带参数的 gRPC 函数时，必须在 gRPC 端点的完整名称`之前`添加参数 `-d`，后跟消息的 JSON 表示形式。清单 5-21 显示了调用 `Get` gRPC 端点的参数化命令（请注意，反斜杠必须转义双引号）。

```
grpcurl localhost:{yourport} -d '{\"\Id" : 1}' gRPCDemo.v1.CountryService/Get
清单 5-21
使用 CountryIdRequest 消息调用 Get gRPC 端点
```

图 5-21 显示了调用 `Get` gRPC 端点后的输出结果。

![](img/506572_1_En_5_Fig21_HTML.jpg)

图 5-21 `Get` 调用输出结果

作为这里的最后一个测试，让我们尝试一个客户端流式函数，即 `Delete` gRPC 端点。此函数将流式 `CountryIdRequest` 消息作为参数。要传递流式传输到 gRPC 请求中的消息集合，你必须连接消息的 JSON 表示形式。不要将其与参数数组混淆，参数数组是在非流式请求中传递同一消息集合的方式。清单 5-22 显示了使用两条流式 `CountryIdRequest` 消息调用 `Delete` gRPC 端点的命令：

```
grpcurl localhost:{yourport} -d '{\"\Id" : 1}{\"\Id" : 2}' gRPCDemo.v1.CountryService/Delete
清单 5-22
使用两条流式 CountryIdRequest 消息调用 Delete gRPC 端点
```

图 5-22 显示了 `Delete` gRPC 端点调用的输出结果。

![](img/506572_1_En_5_Fig22_HTML.jpg)

图 5-22 `Delete` 调用输出结果

正如预期，返回的消息是一个空的 JSON 对象。

本教程向你介绍了 gRPCurl。我并未涵盖其所有功能。但是，如果你想了解更多关于 gRPCurl 的功能，可以在此处阅读 GitHub 文档：[`https://github.com/fullstorydev/grpcurl#installation`](https://github.com/fullstorydev/grpcurl%2523installation)。

我发现这个工具非常有用，但有些人可能不喜欢它，因为它是一个命令行工具。许多开发者（也许 Linux 开发者除外）可能更喜欢 gRPCui，这是下一节的重点。

# gRPCui

gRPCui 是另一个用于测试 ASP.NET Core gRPC 应用的优秀工具。在功能方面，它与 gRPCurl 相同，只是在其基础上构建了一个 UI，类似于 REST 服务的 Swagger。如果你更习惯使用图形界面而非命令行工具，那么 gRPCui 就是为你量身打造的！

要下载并安装 gRPCui，请以管理员身份运行清单 5-23 中所示的两个命令（与 gRPCurl 相同）。

```
go get github.com/fullstorydev/grpcui/...
go install github.com/fullstorydev/grpcui/cmd/grpcui@latest
清单 5-23
从命令行下载并安装 gRPCui
```

如果下载和安装成功，则不应显示任何错误，如图 5-23 所示。

![](img/506572_1_En_5_Fig23_HTML.jpg)

图 5-23 下载并安装 gRPCui

现在，你可以启动 gRPCui 并测试其是否已正确设置。你需要在命令行中设置 gRPC 服务器的 URL，以使 gRPCui 知道要连接到哪个 gRPC 服务器，如清单 5-24 所示。

```
grpcui localhost:{yourport}
清单 5-24
启动 gRPCui 并指定 gRPC 服务器 URL
```

该命令应收到一条成功消息的响应，并为你提供 GUI 的本地 URL。然后，你的默认浏览器应自动打开该 URL，如图 5-24 所示。

![](img/506572_1_En_5_Fig24_HTML.jpg)

图 5-24 从命令行启动 gRPCui

调用 gRPC 函数非常简单：首先在下拉列表中选择方法名称，填写请求元数据字段，然后设置请求超时字段。图 5-25 显示了 `GetAll()` 函数调用表单，该函数没有任何输入消息。

![](img/506572_1_En_5_Fig25_HTML.jpg)

图 5-25 通过 gRPCui 表单调用 `GetAll` gRPC 函数

点击“调用”按钮，结果将显示在“响应”面板中。显示的结果包括：

- 响应标头
- 响应数据
- 响应尾部

图 5-26 显示了在 gRPCui 中调用 `GetAll` gRPC 函数后的输出结果。

![](img/506572_1_En_5_Fig26_HTML.jpg)

图 5-26 在 gRPCui 中调用 `GetAll()` gRPC 函数的结果

设置流式请求消息也同样简单。如果你再次使用`gRPCui`测试`Delete()` gRPC函数，你会发现它非常直观。你需要填充一个`CountryIdRequest`集合，`gRPCui`会为你流式处理它们。图5-27显示了调用`Delete()` gRPC函数的请求表单。

![](img/506572_1_En_5_Fig27_HTML.jpg)

图5-27 通过`gRPCui`表单调用`Delete` gRPC函数

点击“调用”按钮后，你可以验证响应面板的响应状态。正如该函数所预期的，响应中没有数据（`Empty`消息），如图5-28所示。

![](img/506572_1_En_5_Fig28_HTML.jpg)

图5-28 在`gRPCui`中调用`Delete()` gRPC函数的结果

本教程向你介绍了`gRPCui`。我并未涵盖其所有功能。但是，如果你想了解更多关于`gRPCui`的功能，可以阅读GitHub文档：[`https://github.com/fullstorydev/grpcui#installation`](https://github.com/fullstorydev/grpcui%2523installation)。

### TLS证书

到目前为止，在`gRPCurl`和`gRPCui`的示例中，没有配置HTTPS证书，因为处于开发模式的ASP.NET Core默认拥有HTTPS证书。因此，你无需在Kestrel上配置任何证书。但是，一旦进入生产环境，你将需要在`appsettings.json`文件中为Kestrel配置一个证书，如清单5-25所示。

```
"Kestrel": {
  "Endpoints": {
    "HttpsInlineCertFile": {
      "Url": "https://localhost:5001",
      "Protocols": "Http2",
      "Certificate": {
        "Path": "{yourcertificatepath}/{yourcertificate}.pfx",
        "Password": "{yourcertificatepassword}"
      }
    }
  }
}
清单 5-25 在 Kestrel 上配置 HTTPS 证书
```

## 管理错误、处理响应和执行日志记录

假设你正在开发一个应用程序，但事情进展并不顺利。你的应用程序遇到了意外行为，导致崩溃。你面临着一个*异常*。在ASP.NET Core gRPC中，可以轻松处理异常，我将在本节中展示如何操作。

让我们考虑一个gRPC端点（如`GetAll`）抛出一个异常的情况，如清单5-26中的简单示例所示。

```
public override async Task GetAll(Empty request, IServerStreamWriter responseStream, ServerCallContext context)
{
    //////////////// 在此模拟一个异常 ////////////////
    throw new Exception("Something got really wrong here");
    // 将所有找到的国家/地区流式传输到客户端
    var countries = await _countryManagementService.GetAllAsync();
    foreach (var country in countries)
    {
        await responseStream.WriteAsync(country);
    }
    await Task.CompletedTask;
}
清单 5-26 GetAll 引发意外异常
```

如你所见，错误未被处理，这意味着没有采取任何措施来继续应用程序的正常运行。图5-29显示了gRPCui客户端从服务器接收错误的情况。

![](img/506572_1_En_5_Fig29_HTML.jpg)

图5-29 客户端从服务器接收错误

如你所见，服务器发送了一个`UNKNOWN (2)` gRPC状态，客户端不知道服务器端发生了什么。但是，在服务器端，默认情况下已正确记录该错误（我们稍后会回到日志记录），如图5-30所示。

![](img/506572_1_En_5_Fig30_HTML.jpg)

图5-30 服务器端记录的错误

客户端没有任何信息有助于与服务器端的错误建立联系，但我们绝对可以采取一些措施来解决这个问题。首先，我们可以启用一个选项，允许将错误详细信息发送到客户端。清单5-27显示了在`Program.cs`文件中启用的`EnableDetailedError`选项。

```
services.AddGrpc(options => {
    options.EnableDetailedErrors = true; // 启用错误详细信息
    options.MaxReceiveMessageSize = 6291456;
    options.MaxSendMessageSize = 6291456;
    options.CompressionProviders = new List<ICompressionProvider>
    {
        new GzipCompressionProvider(CompressionLevel.Optimal), // gzip
        new BrotliCompressionProvider(CompressionLevel.Optimal) // br
    };
    options.ResponseCompressionAlgorithm = "br";
    options.ResponseCompressionLevel = CompressionLevel.Optimal;
});
清单 5-27 在 Program.cs 文件中启用 EnableDetailedError
```

如果你现在重试，应该会看到更多关于从服务器发送的错误的信息，如图5-31所示。

![](img/506572_1_En_5_Fig31_HTML.jpg)

图5-31 启用了详细错误并在客户端显示

> **警告**
> 当发生错误时，从服务器获取更多信息总是有帮助的，但请记住，你必须小心谨慎，以免暴露客户端的敏感数据！

好的，获取更多细节确实有帮助。但这还不够。我们需要在服务器端正确处理错误，因为客户端收到了一个`UNKNOWN` gRPC状态码，这并不相关——它太通用了，服务器在发送状态码时应该更精确。让我们回到gRPC端点，通过使用`try`/`catch`语句和专为gRPC错误处理设计的`RpcException`来处理任何错误，从而改进这一点。`RpcException`应返回正确的gRPC状态码。响应应在Trailers中包含一个`correlationId`：想象一下，你可以将该ID（用于调试目的）发送给负责服务器应用程序的开发人员。通过关联客户端错误日志和服务器错误日志，你可以更轻松地识别和修复遇到的问题，从而真正实现出色的团队协作。在捕获真实错误并使用适当的`RpcException`进行处理时，你会丢失原始错误。在这种情况下，必须执行日志记录，以记录错误及其`correlationId`。

清单5-28展示了重新组织的`GetAll`端点，其中包含了日志记录（`ILogger`通过构造函数注入，允许在服务内执行日志记录）、使用`try`/`catch`语句的错误处理、使用设置为`INTERNAL` gRPC状态码的`RpcException`管理的响应、发送给客户端的错误消息、通过trailers发送的`correlationId`，以及专用于服务器日志记录（不发送给客户端）的另一条错误消息。

处理、记录 gRPC 错误，并使用 `RpcException` 和 INTERNAL gRPC 状态码管理响应
服务器日志现在应包含一个 `correlationId`，这将有助于关联服务器和客户端错误。服务器日志还包含原始错误（异常 + 错误消息）和我们设置的错误消息的 `RpcException`（记录为 `info` 而非 `fail`）。图 5-32 展示了通过这些改进后整理的服务器日志。

![](img/506572_1_En_5_Fig32_HTML.png)

图 5-32 使用自定义消息和 `correlationId` 处理的服务器端错误

同时，图 5-33 展示了客户端接收到的内容。

![](img/506572_1_En_5_Fig33_HTML.png)

图 5-33 使用自定义消息、`correlationId` 和适当的 gRPC 状态码处理的客户端错误

这样更好，不是吗？但我们还能做得更好。使用拦截器就可以实现！

拦截器是可以在 `Program.cs` 文件的 gRPC 配置中设置的另一种选项。什么是拦截器？它是一种中间件，可以在*一个地方*定义要在每个 gRPC 请求时执行的代码片段。它仅在 gRPC 请求执行期间运行，这与在整个 ASP.NET Core 请求生命周期中运行的 ASP.NET Core 中间件不同。这具体意味着什么？ASP.NET Core 中间件在任何 gRPC 拦截器之前运行。不过，主要区别在于，在拦截器中，消息尚未序列化为字节，而中间件可以访问字节消息内容。

拦截器是一个必须继承 `Interceptor` 抽象类的类，可以全局应用，也可以专门应用于特定服务。可以定义多个拦截器，它们按照声明的顺序执行。自定义拦截器允许你为每种 gRPC 服务定义特定行为。`Interceptor` 抽象类提供了四个可以重写的虚方法：

*   `UnaryServerHandler`

*   `ClientStreamingServerHandler`

*   `ServerStreamingServerHandler`

*   `DuplexStreamingServerHandler`

请注意，拦截器支持依赖注入，我们可以在其中使用 `ILogger` 接口。清单 5-29 展示了一个自定义拦截器，它处理错误并使用适当的 gRPC 状态码进行管理。

```csharp
using Grpc.Core;
using Grpc.Core.Interceptors;
using CountryService.Web.Interceptors.Helpers;
namespace CountryService.Web.Interceptors;
public class ExceptionInterceptor : Interceptor
{
    private readonly ILogger _logger;
    private readonly Guid _correlationId;
    public ExceptionInterceptor(ILogger logger)
    {
        _logger = logger;
        _correlationId = Guid.NewGuid();
    }
    public override async Task<TResponse> UnaryServerHandler<TRequest, TResponse>(
        TRequest request,
        ServerCallContext context,
        UnaryServerMethod<TRequest, TResponse> continuation)
    {
        try
        {
            return await continuation(request, context);
        }
        catch (Exception e)
        {
            throw e.Handle(context, _logger, _correlationId);
        }
    }
    public override async Task<TResponse> ClientStreamingServerHandler<TRequest, TResponse>(
        IAsyncStreamReader<TRequest> requestStream,
        ServerCallContext context,
        ClientStreamingServerMethod<TRequest, TResponse> continuation)
    {
        try
        {
            return await continuation(requestStream, context);
        }
        catch (Exception e)
        {
            throw e.Handle(context, _logger, _correlationId);
        }
    }
    public override async Task ServerStreamingServerHandler<TRequest, TResponse>(
        TRequest request,
        IServerStreamWriter<TResponse> responseStream,
        ServerCallContext context,
        ServerStreamingServerMethod<TRequest, TResponse> continuation)
    {
        try
        {
            await continuation(request, responseStream, context);
        }
        catch (Exception e)
        {
            throw e.Handle(context, _logger, _correlationId);
        }
    }
    public override async Task DuplexStreamingServerHandler<TRequest, TResponse>(
        IAsyncStreamReader<TRequest> requestStream,
        IServerStreamWriter<TResponse> responseStream,
        ServerCallContext context,
        DuplexStreamingServerMethod<TRequest, TResponse> continuation)
    {
        try
        {
            await continuation(requestStream, responseStream, context);
        }
        catch (Exception e)
        {
            throw e.Handle(context, _logger, _correlationId);
        }
    }
}
```

清单 5-29 自定义拦截器，用于处理错误并正确管理 gRPC 状态码

# gRPC 服务中的错误处理

错误管理完全在 `Handle` 扩展方法中处理，该方法返回一个带有适当 gRPC 状态码和发送给客户端的错误消息的 `RpcException`。此逻辑定义在一个名为 `ExceptionHelpers` 的自定义类中，并根据异常类型专门管理异常，例如 SQL 超时、通用 SQL 错误、通用超时异常，甚至是由其他代码抛出的 RPC 异常或默认异常，如清单 5-30 所示。

```csharp
using Grpc.Core;
using Microsoft.Data.SqlClient;
namespace CountryService.Web.Interceptors.Helpers;
public static class ExceptionHelpers
{
public static RpcException Handle(this Exception exception, ServerCallContext context, ILogger logger, Guid correlationId) =>
exception switch
{
TimeoutException => HandleTimeoutException((TimeoutException)exception, context, logger, correlationId),
SqlException => HandleSqlException((SqlException)exception, context, logger, correlationId),
RpcException => HandleRpcException((RpcException)exception, context, logger, correlationId),
_ => HandleDefault(exception, context, logger, correlationId)
};
private static RpcException HandleTimeoutException(TimeoutException exception, ServerCallContext context, ILogger logger, Guid correlationId)
{
logger.LogError(exception, $"CorrelationId: {correlationId} - 发生超时");
Status status;
status = new Status(StatusCode.Internal, "外部资源未在时限内响应");
return new RpcException(status, CreateTrailers(correlationId));
}
private static RpcException HandleSqlException(SqlException exception, ServerCallContext context, ILogger logger, Guid correlationId)
{
logger.LogError(exception, $"CorrelationId: {correlationId} - 发生 SQL 错误");
Status status;
if (exception.Number == -2)
{
status = new Status(StatusCode.DeadlineExceeded, "SQL 超时");
}
else
{
status = new Status(StatusCode.Internal, "SQL 错误");
}
return new RpcException(status, CreateTrailers(correlationId));
}
private static RpcException HandleDefault(Exception exception, ServerCallContext context, ILogger logger, Guid correlationId)
{
logger.LogError(exception, $"CorrelationId: {correlationId} - 发生错误");
return new RpcException(new Status(StatusCode.Internal, exception.Message), CreateTrailers(correlationId));
}
private static RpcException HandleRpcException(RpcException exception, ServerCallContext context, ILogger logger, Guid correlationId)
{
logger.LogError(exception, $"CorrelationId: {correlationId} - 发生错误");
var trailers = exception.Trailers;
trailers.Add(CreateTrailers(correlationId)[0]);
return new RpcException(new Status(exception.StatusCode, exception.Message), trailers);
}
/// 
///  将关联 ID 添加到响应尾部元数据
/// 
/// 
/// 
private static Metadata CreateTrailers(Guid correlationId)
{
var trailers = new Metadata();
trailers.Add("CorrelationId", correlationId.ToString());
return trailers;
}
}
清单 5-30
自定义 ExceptionHelpers 类提供的异常管理
```

我非常喜欢这种错误处理方式。假设您需要管理另一种类型的错误，只需在为此设计的扩展类中添加相应处理，就能轻松实现，同时保持`ExceptionInterceptor`类的可读性和可维护性。

请注意，此代码示例使用了 C# 9 中名为"简单模式匹配"的改进模式匹配功能，该功能允许您在类型匹配时省略`switch`语句中的丢弃参数。要了解更多信息，请查看我的博客文章：[`https://anthonygiretti.com/2020/06/23/introducing-c-9-improved-pattern-matching/`](https://anthonygiretti.com/2020/06/23/introducing-c-9-improved-pattern-matching/)。

清单 5-31 展示了在`Program.cs`文件的拦截器集合选项中注册`ExceptionInterceptor`的方法。

```csharp
builder.Services.AddGrpc(options => {
options.EnableDetailedErrors = true;
options.MaxReceiveMessageSize = 6291456; // 6 MB
options.MaxSendMessageSize = 6291456; // 6 MB
options.CompressionProviders = new List
{
new GzipCompressionProvider(CompressionLevel.Optimal), // gzip
new BrotliCompressionProvider(CompressionLevel.Optimal) // br
};
options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
options.ResponseCompressionLevel = CompressionLevel.Optimal; // 若提供程序未设置，则使用此压缩级别
options.Interceptors.Add(); // 注册自定义 ExceptionInterceptor 拦截器
});
清单 5-31
配置 ExceptionInterceptor 的注册
```

现在，您可以对 gRPC 服务进行清理。不再需要使用`try`/`catch`语句。但选择权在您手中。在 gRPC 服务中处理错误的两种方式都是有效的。清单 5-32 展示了清理后的`GetAll` gRPC 端点。

# gRPC 错误处理与消息验证

## 清理错误处理后的 `GetAll` 端点

代码清单 5-32 展示了清理了所有错误处理和响应管理的 `GetAll` gRPC 端点。

```csharp
public override async Task GetAll(Empty request, IServerStreamWriter responseStream, ServerCallContext context)
{
    //////////////// 这里出错了 ////////////////
    throw new TimeoutException("这里确实出了大问题");
    // 将所有找到的国家流式传输给客户端
    var countries = await _countryManagementService.GetAllAsync();
    foreach (var country in countries)
    {
        await responseStream.WriteAsync(country);
    }
    await Task.CompletedTask;
}
```

服务器日志仍然有效，如图 5-34 所示。

![图 5-34：在`ExceptionInterceptor`拦截器中执行错误处理后的服务器日志](img/506572_1_En_5_Fig34_HTML.jpg)

客户端日志也同样有效，如图 5-35 所示。

![图 5-35：在`ExceptionInterceptor`拦截器中执行错误处理后的客户端响应](img/506572_1_En_5_Fig35_HTML.png)

## 忽略未知服务

有时，客户端 Protobuf 定义与服务器 Protobuf 描述不匹配，因为两者之间存在版本差异。对未知服务的调用会导致响应中出现 `UNKNOWN` gRPC 状态。可以使用 ASP.NET Core 中间件来忽略此类错误并提供自定义响应。

启用 `IgnoreUnknownServices` 选项后，请求将能够通过 gRPC 端点中间件声明之后的下一个中间件。如果未将该选项设置为 `true`，当调用未知服务或方法时，服务器会立即返回带有 `UNIMPLEMENTED` gRPC 状态的响应，而不会进入下一个中间件。

代码清单 5-33 展示了启用 `IgnoreUnknownServices` 以及一个使用 `NOTFOUND` gRPC 状态处理 gRPC 响应的自定义中间件。

```csharp
using System.IO.Compression;
using ICompressionProvider = Grpc.Net.Compression.ICompressionProvider;
using GzipCompressionProvider = Grpc.Net.Compression.GzipCompressionProvider;
using BrotliCompressionProvider = CountryService.Web.Compression.BrotliCompressionProvider;
using CountryService.Web.Services;
using CountryService.Web.Interceptors;
using Grpc.Core;
using CountryService.Web;

var builder = WebApplication.CreateBuilder(args);
// 向容器中添加服务
builder.Services.AddGrpc(options => {
    options.EnableDetailedErrors = true;
    options.IgnoreUnknownServices = true;
    options.MaxReceiveMessageSize = 6291456; // 6 MB
    options.MaxSendMessageSize = 6291456; // 6 MB
    options.CompressionProviders = new List<ICompressionProvider>
    {
        new GzipCompressionProvider(CompressionLevel.Optimal), // gzip
        new BrotliCompressionProvider(CompressionLevel.Optimal) // br
    };
    options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
    options.ResponseCompressionLevel = CompressionLevel.Optimal; // 若提供程序未设置，则使用此压缩级别
    options.Interceptors.Add<ExceptionInterceptor>(); // 注册自定义 ExceptionInterceptor 拦截器
});
builder.Services.AddGrpcReflection();
builder.Services.AddSingleton<ICountryService, CountryService>();

var app = builder.Build();
app.MapGrpcReflectionService();
app.MapGrpcService<CountryGrpcService>();
// 配置 HTTP 请求管道
app.MapGet("/", () => "与 gRPC 端点的通信必须通过 gRPC 客户端进行。要了解如何创建客户端，请访问：https://go.microsoft.com/fwlink/?linkid=2086909");
app.Use(async (context, next) =>
{
    context.Response.ContentType = "application/grpc";
    context.Response.Headers.Add("grpc-status", ((int)StatusCode.NotFound).ToString());
    await next();
});
app.Run();
```

这里需要非常小心，因为此中间件会运行，你必须执行自己的规则，以免干扰 gRPC 响应。例如，在流式传输数据时，你会在服务器端接收流式数据，同时收到一个 `NOTFOUND` 的 gRPC 状态。

图 5-36 展示了未启用 `IgnoreUnknownServices` 时客户端的响应。

![图 5-36：未启用 `IgnoreUnknownServices` 时的客户端响应](img/506572_1_En_5_Fig36_HTML.jpg)

图 5-37 展示了启用 `IgnoreUnknownServices` 并将响应交由 ASP.NET Core 中间件处理时客户端的响应。

![图 5-37：启用 `IgnoreUnknownServices` 并将响应交由自定义 ASP.NET Core 中间件处理时的客户端响应](img/506572_1_En_5_Fig37_HTML.jpg)

如你所见，你有多种选项来处理未知服务。对于是否处理它们，我没有特别的偏好，只是如果不配置未知服务，我需要编写的代码会更少！

## 执行消息验证

验证用户输入非常重要，因为用户可能操作笨拙，甚至怀有恶意，从而绕过特定的应用程序业务规则。本节将展示如何在 ASP.NET Core gRPC 中验证用户输入的数据。

首先，请注意 ASP.NET Core gRPC 框架中并没有原生的验证功能。例如，如果你熟悉应用于 C# 对象属性的数据注解（如 `required` 特性），请注意这些在此处是无效的。那么该如何实现呢？别担心，我有解决方案！

我设计了一个 NuGet 包，你可以通过以下命令下载：

```
Install-Package Calzolari.Grpc.AspNetCore.Validation
```

在撰写本文时，该包已被下载 44,000 次，并且我收到的错误报告非常少，可以说它相当可靠，我建议你使用它。它的工作方式相对简单。该包基于 `FluentValidation` 库，通过识别对象的签名，甚至可以在对象被传入客户端调用的函数之前就对其进行识别。你可以在此处找到其语法的文档：[`https://fluentvalidation.net/`;](https://fluentvalidation.net/%3B) 你需要在 ASP.NET Core gRPC 中创建验证规则时用到它。

这个包最初是为 ASP.NET Core MVC、WebAPI 类型的应用程序开发的，我利用拦截器将相同的机制应用于 gRPC，允许在客户端发送的对象被任何 RPC 函数执行之前进行拦截和验证。如果验证成功，代码将按预期执行。否则，将抛出一个带有 `InvalidArgument` gRPC 状态的 `RpcException`。

让我们创建一个验证器来验证 `CountryCreationRequest` 消息，其中 `Name` 属性是必填的，`Description` 属性也是必填的，并且长度必须超过五个字符。代码清单 5-34 展示了执行验证的 `CountryCreateRequestValidator`。

# gRPC 输入验证的实现与 Azure 部署注意事项

如你所见，这非常简单。接下来，我们需要在 `Program.cs` 文件的依赖注入系统中注册该验证器。我们还需要通过 gRPC 选项中的 `EnableMessageValidation()` 扩展方法来启用验证功能，并通过依赖注入系统中的 `EnableMessageValidation()` 扩展方法来配置验证功能。代码清单 5-35 展示了在 ASP.NET Core gRPC 应用程序中启用的验证功能，以及在 `Program.cs` 文件中注册的 `CountryCreateRequestValidator` 类。

```csharp
using Apress.Sample.gRPC;
using FluentValidation;
namespace CountryService.Web.Validator;
public class CountryCreateRequestValidator : AbstractValidator
{
    public CountryCreateRequestValidator()
    {
        RuleFor(request => request.Name).NotEmpty().WithMessage("名称是必填项。");
        RuleFor(request => request.Description).MinimumLength(5).WithMessage("描述是必填项，且长度必须超过 5 个字符");
    }
}
```

代码清单 5-34 `CountryCreateRequestValidator` 类

```csharp
using System.IO.Compression;
using ICompressionProvider = Grpc.Net.Compression.ICompressionProvider;
using BrotliCompressionProvider = CountryService.Web.Compression.BrotliCompressionProvider;
using CountryService.Web.Services;
using CountryService.Web.Interceptors;
using CountryService.Web;
using Calzolari.Grpc.AspNetCore.Validation;
using CountryService.Web.Validator;
var builder = WebApplication.CreateBuilder(args);
// 向容器中添加服务
builder.Services.AddGrpc(options => {
    options.EnableDetailedErrors = true;
    options.MaxReceiveMessageSize = 6291456; // 6 MB
    options.MaxSendMessageSize = 6291456; // 6 MB
    options.CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider(CompressionLevel.Optimal) // br
    };
    options.ResponseCompressionAlgorithm = "gzip"; // grpc-accept-encoding
    options.ResponseCompressionLevel = CompressionLevel.Optimal; // 若提供程序未设置，则使用此压缩级别
    options.Interceptors.Add<ExceptionInterceptor>(); // 注册自定义 ExceptionInterceptor 拦截器
    options.EnableMessageValidation();
});
builder.Services.AddGrpcValidation();
builder.Services.AddValidators();
builder.Services.AddGrpcReflection();
builder.Services.AddSingleton<CountryRepository>();
var app = builder.Build();
app.MapGrpcReflectionService();
app.MapGrpcService<CountryService>();
// 配置 HTTP 请求管道
app.MapGet("/", () => "与 gRPC 端点的通信必须通过 gRPC 客户端进行。要了解如何创建客户端，请访问：https://go.microsoft.com/fwlink/?linkid=2086909");
app.Run();
```

清单 5-35 在 ASP.NET Core gRPC 上启用输入验证及 `CountryCreateRequestValidator` 类

让我们测试一下效果。使用 `gRPCui`，尝试创建一个国家，但不要遵守“国家描述必须超过五个字符”的规则；在此示例中，输入 **leaf**，如图 5-38 所示。

![图 5-38](img/506572_1_En_5_Fig38_HTML.jpg)

图 5-38 尝试创建国家时，未遵守“描述字段最少五个字符”的规则

您应该会收到来自服务器的错误，提示描述长度太短，实际情况也确实如此，如图 5-39 所示。

![图 5-39](img/506572_1_En_5_Fig39_HTML.jpg)

图 5-39 服务器返回的验证错误，原因是描述字段输入内容太短

如您所见，服务器返回了一个 `INVALIDARGUMENT` 错误，并附带了之前在 `CountryCreateRequestValidator` 类中定义的验证消息。

这非常棒，完美地实现了 gRPC 本身未原生提供的验证器功能。这种验证可以应用于所有类型的 gRPC 服务。如果您想了解这个库的工作原理，其源代码是公开的，可以在此处查阅：[https://github.com/AnthonyGiretti/grpc-aspnetcore-validator](https://github.com/AnthonyGiretti/grpc-aspnetcore-validator)。如果您愿意，甚至可以为此项目做出贡献！我们将在第 7 章再次讨论这个库；此外，还有一个客户端库可用。

## 在 Microsoft Azure 上支持 ASP.NET Core gRPC

虽然本书不涉及 Microsoft Azure（也不涉及 AWS 或 GCP）上的云托管，但我仍想在此提及，以便您了解一些可与 ASP.NET Core gRPC 配合使用的 Azure 服务。

在 Microsoft Azure 上托管 ASP.NET Core 应用程序主要有四种方式：

*   在 Windows 虚拟机或 Linux 虚拟机上托管

*   在 Windows 应用服务或 Linux 应用服务上托管

*   使用 Azure 容器实例 (ACI) 在 Windows Docker 容器中托管

*   在 Kubernetes 集群上托管

关于在 *AppService* 上托管 gRPC 应用程序，请注意，在撰写本文时，由于 `HTTP/2` 和响应尾随元数据的问题，Azure AppServices 与 gRPC 不兼容。著名的 Microsoft Web 服务器 Internet Information Services (`IIS`) 也因相同原因不兼容。如果您有兴趣关注此问题的进展，Microsoft 会定期更新其文档，地址为：[https://docs.microsoft.com/en-us/aspnet/core/grpc/aspnetcore?view=aspnetcore-5.0&tabs=visual-studio](https://docs.microsoft.com/en-us/aspnet/core/grpc/aspnetcore%253Fview%253Daspnetcore-5.0%2526tabs%253Dvisual-studio)。

关于 ACI，情况有点特殊：ACI 支持 gRPC 和 `HTTP/2`，但 ACI 不提供静态 IP 地址，每次容器部署或重启时 IP 地址都会改变。为了解决这个问题，ACI 需要一个名为 Azure Application Gateway 的组件，它是一个 Web 流量负载均衡器。在撰写本文时，后者不支持到后端的 `HTTP/2` 流量；仅支持从客户端到 AppGateway 的流量。如果您想了解更多关于 ACI 和 AppGateway 的信息，Microsoft 提供了优秀的文档，地址为：[https://docs.microsoft.com/en-us/azure/container-instances/](https://docs.microsoft.com/en-us/azure/container-instances/) 和 [https://docs.microsoft.com/en-us/azure/application-gateway/](https://docs.microsoft.com/en-us/azure/application-gateway/)。

关于`Azure 虚拟机`，托管 gRPC 应用程序没有限制。只要您在 Kestrel（ASP.NET Core 的跨平台 Web 服务器，与 IIS 不同，它是跨平台的）上自托管 ASP.NET Core gRPC 应用程序即可。如果您想了解更多关于 Azure 虚拟机的信息，可以在此处阅读完整文档：[`https://docs.microsoft.com/en-us/azure/virtual-machines/`](https://docs.microsoft.com/en-us/azure/virtual-machines/)。

最后，`Azure Kubernetes 服务 (AKS)` 是一种允许管理 Kubernetes 集群的服务，它支持 gRPC 和 HTTP/2。如果您想了解更多关于 AKS 的信息，Microsoft 也提供了优秀的文档，地址为：[`https://docs.microsoft.com/en-us/azure/aks/`](https://docs.microsoft.com/en-us/azure/aks/)。如果您不熟悉 Kubernetes（一个专为部署自动化、扩展和管理容器化应用程序而设计的开源系统），可以在此处了解其功能：[`https://kubernetes.io/`](https://kubernetes.io/)。

## 总结

从第 4 章开始，您已经学到了很多，但几乎涵盖了有效构建任何 gRPC 服务所需的关于 protobuf 的所有知识。

与此同时，第 5 章向您展示了如何构建服务。您还学习了如何根据需求配置它们，我认为，特别是关于序列化性能优化和要传输的数据量。

您看到了正确处理错误（包括验证输入）是多么重要，因为正如您所知，即使发生错误，gRPC 也总是返回 HTTP 200 OK 状态。因此，您必须对错误处理保持警惕，允许客户端尽可能在客户端侧管理错误。最后，您看到使用诸如 gRPCui 或 gRPCurl 之类的工具（无需用 C# 编写任何客户端代码）来测试服务，对于您的开发来说也非常有用和高效。

在下一章中，我将讨论 gRPC 服务的版本控制，然后您将准备好构建 Web 应用程序，同时实现 gRPC 客户端来访问数据。