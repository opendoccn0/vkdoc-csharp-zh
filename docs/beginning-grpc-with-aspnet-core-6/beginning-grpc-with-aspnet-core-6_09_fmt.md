# 6. API 版本控制

开发 API 通常会导致您拥有不同版本的 API，尤其是在交付给多个消费者时。例如，有些人可能需要特定版本，有些人使用特定版本，而有些人可能想保持在最前沿。因此，API 开发人员需要维护同一 API 的不同版本。在本章中，我将向您解释如何：

*   对 gRPC 服务进行版本控制
*   使用最小 API 公开 Protobuf 文件的版本

## 版本化 gRPC 服务

回顾第 4 章中 Protobuf 文件里的 `package` 指令。该指令使我们能够管理 API 的版本。假设我们的 `CountryService` Protobuf 示例有两个版本。第一个版本控制国家旗帜和删除功能，而第二个版本没有，因为我们将把这些功能放在另一个专用服务中处理。清单 6-1 和 6-2 分别展示了如何声明 `CountryService` 版本 1 和 `CountryService` 版本 2。

```
syntax = "proto3";
package gRPCDemo.v2;
option csharp_namespace = "Apress.Sample.gRPC.v2";
import "google/protobuf/empty.proto";
import "google/protobuf/timestamp.proto";
service CountryService {
rpc GetAll(google.protobuf.Empty) returns (stream CountryReply) {}
rpc Get(CountryIdRequest) returns (CountryReply) {}
rpc Update(CountryUpdateRequest) returns (google.protobuf.Empty) {}
rpc Create(stream CountryCreationRequest) returns (stream CountryCreationReply) {}
}
message CountryReply {
int32 Id = 1;
string Name = 2;
string Description = 3;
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
google.protobuf.Timestamp CreateDate = 5;
}
message CountryCreationReply {
int32 Id = 1;
string Name = 2;
}
```

清单 6-2
`CountryService` v2 Protobuf

```
syntax = "proto3";
package gRPCDemo.v1;
option csharp_namespace = "Apress.Sample.gRPC.v1";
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

清单 6-1
`CountryService` v1 Protobuf

如你所见，由于你正在定义 `CountryService` 版本 1 和版本 2，因此像 `CountryService` 或 `CountryCreationService` 这样的同名实体之间不会发生冲突，因为每个命名空间都包含了 `Apress.Sample.gRPC.v1` 和 `Apress.Sample.gRPC.v2` 这些实体。结合使用 `package` 和 `csharp_namespace` 关键字，你可以编写同一服务的不同版本，并为 gRPC 端点提供不同的 URL。`package` 指令旨在定义不同的 gRPC URL，而不会与你的 C# 代码产生任何冲突，因为使用 `csharp_namespace` 指令可以将不同版本隔离到不同的 C# 命名空间中。

为了更好地组织，我建议将每个版本存储在其以相应版本命名的文件夹中，如图 6-1 所示。

![](img/506572_1_En_6_Fig1_HTML.jpg)
图 6-1
将 `country.proto` 文件组织到与其版本匹配的独立文件夹中

编译后，`Protoc` 将在其文件夹中生成 C# 存根，如图 6-2 所示。

![](img/506572_1_En_6_Fig2_HTML.jpg)
图 6-2
在与其版本匹配的各自文件夹中生成的 C# 存根

现在，对于编写 `CountryGrpcService` 类，你可以遵循上述相同模式，在与其版本匹配的独立文件夹中创建 `CountryGrpcService.cs` 文件，如图 6-3 所示。

![](img/506572_1_En_6_Fig3_HTML.jpg)
图 6-3
将 `CountryGrpcService.cs` 文件组织到与其版本匹配的独立文件夹中

编写 `CountryGrpcService` 类每个版本的实现也同样简单。你必须通过为你想要编写的版本导入正确的命名空间，来继承正确的 `CountryServiceBase` 类，如清单 6-3（v1 版本）和清单 6-4（v2 版本）所示（我特意简化了代码以聚焦于命名空间）。

```
using Apress.Sample.gRPC.v2;
namespace CountryService.Web.Services.v2;
public class CountryGrpcService : Apress.Sample.gRPC.v2.CountryService.CountryServiceBase
{
// 实现
}
```

清单 6-4
导入 `CountryServiceBase` 类的版本 2 并编写 `CountryGrpcService` 类的版本 2

```
using Apress.Sample.gRPC.v1;
namespace CountryService.Web.Services.v1;
public class CountryGrpcService : Apress.Sample.gRPC.v1.CountryService.CountryServiceBase
{
// 实现
}
```

清单 6-3
导入 `CountryServiceBase` 类的版本 1 并编写 `CountryGrpcService` 类的版本 1

最后要做的事情是在 `Program.cs` 文件中将 `CountryGrpcService` 类的每个版本注册为 gRPC 服务，如清单 6-5 所示（我特意简化了代码以聚焦于命名空间以及 C# `别名` 的使用）。

```csharp
using System.IO.Compression;
using ICompressionProvider = Grpc.Net.Compression.ICompressionProvider;
using BrotliCompressionProvider = CountryService.Web.Compression.BrotliCompressionProvider;
using CountryService.Web.Interceptors;
using CountryService.Web;
using Calzolari.Grpc.AspNetCore.Validation;
using CountryService.Web.Validator;
using v1 = CountryService.Web.Services.v1;
using v2 = CountryService.Web.Services.v2;
var builder = WebApplication.CreateBuilder(args);
// 向容器添加服务。
builder.Services.AddGrpc(options => {
    options.EnableDetailedErrors = true;
    options.MaxReceiveMessageSize = 6291456; // 6 MB
    options.MaxSendMessageSize = 6291456; // 6 MB
    options.CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider(CompressionLevel.Optimal) // br
    };
    options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
    options.ResponseCompressionLevel = CompressionLevel.Optimal; // 如果未在提供程序上设置，则使用此压缩级别
    options.Interceptors.Add<ExceptionInterceptor>(); // 注册自定义 ExceptionInterceptor 拦截器
    options.EnableMessageValidation();
});
builder.Services.AddGrpcValidation();
builder.Services.AddValidator();
builder.Services.AddGrpcReflection();
builder.Services.AddSingleton<ProtoService>();
var app = builder.Build();
app.MapGrpcReflectionService();
app.MapGrpcService<v1.CountryGrpcService>();
app.MapGrpcService<v2.CountryGrpcService>();
app.MapGet("/", () => "与 gRPC 端点的通信必须通过 gRPC 客户端进行。要了解如何创建客户端，请访问：https://go.microsoft.com/fwlink/?linkid=2086909");
app.Run();
```

清单 6-5 注册 `CountryGrpcService` gRPC 服务的版本 1 和版本 2

如果你现在使用 gRPCui 测试你的应用程序，你将看到可以访问这两个服务，如图 6-4 所示。

![](img/506572_1_En_6_Fig4_HTML.jpg)

图 6-4

调用 `GetAll` gRPC 端点的两个版本，你应该会看到它们通过检查 gRPCui 调用的 URL 来定位各自的版本，如图 6-5 所示。

![](img/506572_1_En_6_Fig5_HTML.jpg)

图 6-5 调用 `GetAll` gRPC 端点的版本 1 和版本 2

## 使用 ASP.NET Core 最小 API 公开 Protobuf 的版本

与客户端共享 Protobuf 文件并不总是那么容易，尤其是当你有多个文件且每个文件都有不同版本时。管理版本控制可能颇具挑战性，因此，如果你在未通知客户端的情况下升级或降级版本，可能会误导客户端。借助 ASP.NET Core，可以通过无需任何特定框架的端点来公开内容。这对于 ASP.NET Core gRPC 应用程序来说尤其有趣，它可以在提供 gRPC 端点的同时，通过 REST 端点公开内容。

此功能在第 2 章中介绍，称为 ASP.NET Core 最小 API。得益于这一功能，你将能够轻松地向客户端公开你的 Protobuf 文件及其每个版本，而无需在 gRPC 应用程序中添加任何额外的框架。

基于最小 API，我将展示如何实现三个 `GET` 端点来公开 Protobuf 文件：

- `/protos`：以 JSON 格式公开每个服务的所有版本。
- `/protos/v{version:int}/{protoName}`：允许下载指定服务指定版本的 Protobuf 文件。最小 API 的 URL 模式支持模板化路由（接受路由参数）。
- `/protos/v{version:int}/{protoName}/view`：允许服务以文本格式提供指定服务指定版本的 Protobuf 文件。

让我们实现一个新的 `ProtoService` 类。该类使用两种方法解析应用程序中的“Protos”文件夹。第一个方法返回一个字典的 JSON 字符串化表示形式。该字典以版本为键，以服务集合为值。第二个方法根据给定的服务名称和版本返回 proto 文件的内容，如代码清单 6-6 所示。

```csharp
namespace CountryService.gRPC.Services;
public class ProtoService
{
    private readonly string _baseDirectory;
    public ProtoService(IWebHostEnvironment webHost)
    {
        _baseDirectory = webHost.ContentRootPath;
    }
    public Dictionary<string, IEnumerable<string>> GetAll() =>
        Directory.GetDirectories($"{_baseDirectory}/protos")
            .Select(x => new { version = x, protos = Directory.GetFiles(x).Select(Path.GetFileName) })
            .ToDictionary(o => Path.GetRelativePath("protos", o.version), o => o.protos);
    public string Get(int version, string protoName)
    {
        var filePath = $"{_baseDirectory}/protos/v{version}/{protoName}";
        var exist = File.Exists(filePath);
        return exist ? filePath : null;
    }
    public async Task<string> ViewAsync(int version, string protoName)
    {
        var filePath = $"{_baseDirectory}/protos/v{version}/{protoName}";
        var exist = File.Exists(filePath);
        return exist ? await File.ReadAllTextAsync(filePath) : string.Empty;
    }
}
```

代码清单 6-6 创建 `ProtoService` 类，该类公开指定服务及其 Proto 文件内容的 Protobuf 文件版本

注册你的 `ProtoService` 类并编写端点，如代码清单 6-7 所示。

```markdown
## 注册 `ProtoService` 并编写最小端点以公开 Protobuf 文件版本和文件内容

```csharp
using System.IO.Compression;
using ICompressionProvider = Grpc.Net.Compression.ICompressionProvider;
using BrotliCompressionProvider = CountryService.Web.Compression.BrotliCompressionProvider;
using CountryService.Web.Interceptors;
using CountryService.Web;
using Calzolari.Grpc.AspNetCore.Validation;
using CountryService.Web.Validator;
using v1 = CountryService.Web.Services.v1;
using v2 = CountryService.Web.Services.v2;
using CountryService.gRPC.Services;

var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
builder.Services.AddGrpc(options => {
    options.EnableDetailedErrors = true;
    options.MaxReceiveMessageSize = 6291456; // 6 MB
    options.MaxSendMessageSize = 6291456; // 6 MB
    options.CompressionProviders = new List<ICompressionProvider>
    {
        new BrotliCompressionProvider(CompressionLevel.Optimal) // br
    };
    options.ResponseCompressionAlgorithm = "br"; // grpc-accept-encoding
    options.ResponseCompressionLevel = CompressionLevel.Optimal; // 如果未在提供程序上设置，则使用此压缩级别
    options.Interceptors.Add<ExceptionInterceptor>(); // 注册自定义 `ExceptionInterceptor` 拦截器
    options.EnableMessageValidation();
});

builder.Services.AddGrpcValidation();
builder.Services.AddSingleton<Validator<CountryCreationRequest>, CountryCreationRequestValidator>();
builder.Services.AddValidator<CountryCreationRequestValidator>();
builder.Services.AddGrpcReflection();
builder.Services.AddSingleton<ProtoService>();

var app = builder.Build();

app.MapGrpcReflectionService();
app.MapGrpcService<v1.CountryService>();
app.MapGrpcService<v2.CountryService>();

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

app.Run();
```

如果你打开浏览器并调用这些端点，你应该会得到 `country.proto` 文件的所有版本（如图 6-6 所示），以及 `country.proto` 的内容（如图 6-7 所示）。

![图 6-7](img/506572_1_En_6_Fig7_HTML.jpg)
图 6-7：通过 `/protos/v{version:int}/{protoName}/view` 端点获取 `country.proto` 文件内容

![图 6-6](img/506572_1_En_6_Fig6_HTML.jpg)
图 6-6：通过 `/protos` 端点获取 `country.proto` 的所有版本

## 本章小结

本章教你如何轻松地向客户公开你的 Protobuf 文件。这是一个简单、快速且高效的解决方案，但并非唯一选择。例如，你可以采用不同的方式，通过 FTP 自动将 Protobuf 文件发送给客户端，或者创建文件存储并将链接发送给客户端。我发现，无需特定框架即可创建 REST 端点并公开 Protobuf 文件的可能性是最好的示例。

你已经学习了如何创建服务端 gRPC 应用程序并分发你的 `proto` 文件。接下来，你将学习如何创建使用 gRPC 服务的 .NET 6 应用程序。我们第 7 章见！
```