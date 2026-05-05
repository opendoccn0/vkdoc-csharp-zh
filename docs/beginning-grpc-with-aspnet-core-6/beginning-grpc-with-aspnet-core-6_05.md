# 3. 理解 gRPC 规范

在深入探讨 gRPC 和 ASP.NET Core 的强大功能之前，学习 gRPC 规范及其工作原理至关重要。这一点很关键，因为 gRPC 与你可能习惯使用的其他技术（如 Web API 和*简单对象访问协议 (SOAP)* 服务）有很大不同。gRPC 规范与语言无关，这意味着该规范不仅可以用 ASP.NET Core 实现，还可以与 Java、PHP 和 Node.js 等其他技术栈集成。

本章将涵盖以下内容：

*   远程过程调用简介
*   gRPC 概念
*   HTTP/2 协议简介
*   优势、劣势及用例

## 远程过程调用简介

*远程过程调用 (RPC)* 是一种网络协议，用于通过应用服务器（也称为客户端/服务器模型）在远程计算机上建立过程调用。*远程过程调用*的首次描述可追溯到 1976 年的 RFC 707 标准（[`https://www.rfc-editor.org/info/rfc707`](https://www.rfc-editor.org/info/rfc707)）。理解 RPC 原理和 RFC 707 标准有助于我理解 gRPC。了解系统的基础总是好的。

使用 RPC，客户端调用一个*函数*，即一个带有参数的服务器过程。当服务器收到请求时，它会将所需的响应发送回客户端。客户端等待服务器响应，并且在服务器完成请求之前无法执行其他操作。图 3-1 展示了 RPC 模型原理。

![](img/506572_1_En_3_Fig1_HTML.jpg)

图 3-1
RPC 模型原理

你需要理解，gRPC 受到了这个早在 gRPC 之前就已建立的 RPC 模型的影响。然而，需要解决的一个重要问题是 RPC 调用与 REST API 调用有何不同。毕竟，如果你习惯于使用 REST API，这可能是你思维方式中的一个参考点。

*   在 RPC API 中，实体的特征（例如实体创建或删除）通过一个过程暴露出来，这是一个具有输入参数并返回结果的函数。它不严重依赖 HTTP 动词和 URL。
*   在 REST API 中，实体被视为资源，并使用 HTTP 动词和特定的 URL 来暴露对该资源的操作。RESTful 约定倾向于鼓励开发者在特定情况下使用特定的动词：`GET` 用于检索数据，`POST` 用于创建数据，`PUT` 用于替换数据，`PATCH` 用于更新数据，`DELETE` 用于删除数据。开发者通常使用这些动词对数据执行*创建、检索、更新、删除 (CRUD)* 操作。REST 依赖于 HTTP 状态码。例如，如果成功，`GET` 操作返回 HTTP 200 OK 状态；如果未找到资源，则返回 HTTP 404 (NotFound)。

尽管这两种协议存在差异，但它们都使用 HTTP！有了这些 RPC 的基础知识，让我们继续学习 gRPC 概念，了解 gRPC 是如何工作的。

## gRPC 概念

当我发现新技术时，我喜欢了解它们的历史，我将与你分享 gRPC 的历史。gRPC 是一个最初由 Google 开发的开源 RPC 框架。该项目始于 2000 年代，Google 于 2014 年将其开源。gRPC 使用 Protocol Buffers (Protobuf) 作为接口描述语言，消息的序列化和反序列化通过 HTTP/2 连接以*二进制*格式完成（我将在后续章节中深入探讨细节）。gRPC 允许开发者使用多种编程语言构建客户端/服务器应用程序，例如：

*   Java
*   C
*   C++
*   Node.js (JavaScript/TypeScript)
*   Python
*   Ruby
*   GO
*   Dart
*   PHP
*   C#

与任何远程过程调用一样，gRPC 定义了一个或多个可以通过其输入参数远程调用的过程。在服务器端，运行着一个 gRPC 服务器，它暴露函数来处理客户端调用。客户端使用上述支持与服务器相同 gRPC 方法（存根）的任何语言实现。

### Protocol Buffers

gRPC 客户端能够知道可用的 gRPC 过程（函数）及其输入/输出参数（消息），这是因为客户端和服务器之间共享了 Protocol Buffers，它们是语言描述符——很像 SOAP Web 服务（例如 *Windows Communication Foundation (WCF)*，这是微软的 SOAP 实现）的 *WSDL*。第 8 章将介绍 WCF 及其与 gRPC 的区别。

Protocol Buffers 存储在 `.proto` 文件中。清单 3-1 给出了一个 Protobuf 语法示例，用于构建一个名为 *CountryService* 的服务，该服务暴露了一个名为 `GetById()` 的过程，它本身接受一个名为 `CountrySearchRequest` 的消息参数，并返回一个名为 `CountryReply` 的消息。

```
syntax = "proto3";
service CountryService {
rpc GetById (CountrySearchRequest) returns (CountryReply) {}
}
message CountrySearchRequest {
int32 CountryId = 1;
}
message CountryReply {
int32 Id = 1;
string Name = 2;
string Description = 3;
}
清单 3-1
使用 Protobuf 语法描述的 CountryService
```

你使用 `syntax` 关键字定义语法，使用 `service` 和 `rpc` 关键字定义服务，并使用 `message` 关键字定义实体。下一章将详细介绍 Protobuf 语法以及如何创建存根（以特定语言生成的客户端）。



### gRPC 通道

任何客户端对 gRPC 服务器的请求都是通过一个*通道*进行的。gRPC 通道用于建立与服务器的连接，并允许进行远程过程调用。一个*通道*需要初始化以下信息：

*   远程主机的地址

*   端口

*   连接凭证

一个*通道*支持配置服务器的连接凭证以及每次向服务器发出的 RPC 请求的凭证。

支持三种连接类型：

*   **SSL/TLS**：*安全套接层 (SSL)* 和*传输层安全协议 (TLS)* 都是加密协议，可在互联网上传输数据时对数据进行加密并验证连接。要使用 SSL/TLS，你需要在你的 Web 服务器上安装 SSL/TLS 证书。它包含一个公钥和一个私钥，用于验证你的服务器并允许其加密和解密数据。

*   **ALTS**：*应用层传输安全协议 (ALTS)* 是 Google 设计的一种身份验证和加密协议，使用 Diffie-Hellman 密钥交换系统。它看起来像 TLS，但客户端和服务器都需要证书。

*   **基于令牌的身份验证**：用于通过名为 *JWT (JSON Web Token)* 的令牌来验证用户身份，该令牌包含由第三方身份管理器（而非应用程序本身）颁发的用户身份。请求的发起者会向服务器请求一个令牌，然后将其传递到 HTTP 请求的标头中。客户端通过读取为第三方身份服务器提供的元数据，并检查接收到的令牌的签名（确认令牌确实来自预期的颁发者）来验证其真实性。这是 Web 应用程序最常用的身份验证类型。

大多数情况下，每次向服务器发出的 RPC 请求的凭证都是在调用本身上配置的，尤其是在使用令牌时。在 gRPC 的 .NET 实现中，微软将其封装在自定义的 gRPC 客户端实现中。你只需在过程调用的请求标头中添加你的 JWT 即可。

最后，一个通道支持诸如发送或接收消息的最大大小等选项。如果你想了解所有可用选项，请访问 gRPC GitHub 仓库：[`https://grpc.github.io/grpc/core/group__grpc__arg__keys.html`](https://grpc.github.io/grpc/core/group__grpc__arg__keys.html)。

清单 3-2 展示了在 C# 中（无论使用何种 .NET 框架）创建一个带有自定义 SSL 证书（`myCertificate.pem`，包含公钥证书）以及一个限制接收消息大小为 5 MB 的选项的通道。然后，该通道被用于初始化一个由 Protocol Buffers 自动生成的客户端（存根）。

```
var channel = new Channel("https://localhost:5001", new SslCredentials("myCertificate.pem"), new [] {
new ChannelOption("grpc.max_receive_message_length","5242880") // 5 MB
});
var countryClient = new CountryServiceClient(channel);
清单 3-2
在 C# 中创建带消息大小限制的安全 gRPC 通道
```

清单 3-3 展示了没有任何加密或身份验证的相同通道（*不推荐这样做***——**始终使用 HTTPS）。

```
var channel = new Channel("https://localhost:5001", ChannelCredentials.Insecure, new [] {
new ChannelOption("grpc.max_receive_message_length","5242880") // 5 MB
});
var countryClient = new CountryServiceClient(channel);
清单 3-3
在 C# 中创建不安全的 gRPC 通道
```

在第 7 章中，我们将重新审视这段代码，我将向你展示在 .NET Framework 的 C# 中编写此*通道*所需的所有依赖项。对于 .NET 6 来说，情况会大不相同。

在使用创建的*通道*时，你可以检查其状态。它有一个名为 `State` 的属性，可以具有以下值：

*   `Idle`

*   `Connecting`（连接到远程服务器）

*   `Ready`（准备处理 RPC）

*   `TransientFailure`：发生了一个错误，但该错误不是致命的，并且*通道*可以在通过 C# 客户端的 `ConnectAsync` 方法返回到 `Ready` 状态后重新使用

*   `Shutdown`：发生了致命错误，或者*通道*已通过编程方式关闭

### gRPC 服务类型

gRPC 支持四种对服务器的调用类型：

*   一元

*   服务器流式

*   客户端流式

*   双向

与仅支持一元类型调用（客户端发送请求，服务器接收并返回响应及其状态给客户端）的 REST API 不同，gRPC 支持所有四种类型，如下所述。

#### 一元调用

客户端使用方法名称、元数据和请求消息发起远程过程调用。然后服务器返回带有 gRPC 状态、响应消息和元数据的响应。图 3-2 显示了一元 RPC 序列图。

![](img/506572_1_En_3_Fig2_HTML.jpg)

图 3-2

一元 RPC 序列

#### 服务器流式调用

客户端使用方法名称、元数据和请求消息发起远程过程调用。然后它从服务器接收流式响应。请求的状态在流式响应结束时（所有数据及其元数据已传输给客户端）发送给客户端。图 3-3 显示了服务器流式 RPC 序列图。

![](img/506572_1_En_3_Fig3_HTML.jpg)

图 3-3

服务器流式 RPC 序列

#### 客户端流式调用

客户端使用方法名称和元数据发起远程过程调用。然后客户端发送流式消息。但是，服务器可以在发送客户端的消息之前发送请求状态码和元数据。如果服务器出现问题并且已经发送了状态和元数据，则检测错误会很困难。图 3-4 显示了客户端流式 RPC 序列图。

![](img/506572_1_En_3_Fig4_HTML.jpg)

图 3-4

客户端流式 RPC 序列

#### 双向流式调用

每一方通过流式发送其消息，并且可以并行进行，这意味着客户端/服务器消息的发送和接收没有顺序。客户端使用方法名称和元数据发起远程过程调用。然后服务器可以立即通过返回状态及其元数据来响应（或者当客户端完成发送其所有消息时）。图 3-5 显示了双向流式 RPC 序列图。

![](img/506572_1_En_3_Fig5_HTML.jpg)

图 3-5

双向流式 RPC 序列

在本书的后面部分，你将了解如何在 C# 中实现这些序列。

### 尾部

gRPC 允许以尾部形式使用元数据。尾部是 HTTP 请求标头，但工作方式不同。在 gRPC 请求中，标头和尾部在数据（消息）之前的请求开始时发送。在 gRPC 响应中，标头在数据（消息）之前的响应开始时接收，而尾部在结束时与 gRPC 状态一起接收。这不是请求的 HTTP 状态，而是代表 gRPC 请求的状态，很像 HTTP 状态）。为了支持流式传输，元数据必须在流式响应完成后发送。尾部允许在客户端和任何数据类型之间进行传输，但始终包含 gRPC 状态。图 3-6 总结了标头、数据和尾部如何发送到服务器以及从服务器接收。

![](img/506572_1_En_3_Fig6_HTML.jpg)

图 3-6

gRPC 请求和响应序列图中的标头、数据、尾部



### gRPC 状态

我曾提到，尾随元数据是包含 gRPC 应用程序所需所有附加信息但并非强制性的元数据。然而，gRPC 请求响应中的 gRPC 状态是强制性的，它必须通过特定的状态码指示请求是否成功及其原因。表 3-1 描述了 gRPC 开源文档（[`https://grpc.github.io/grpc/core/md_doc_statuscodes.html`](https://grpc.github.io/grpc/core/md_doc_statuscodes.html)）中列出的所有可用 gRPC 状态。

表 3-1

gRPC 状态

| 代码 | 编号 | 描述 |
| --- | --- | --- |
| OK | 0 | 成功。 |
| CANCELLED | 1 | 操作已取消。 |
| UNKNOWN | 2 | 未知错误。 |
| INVALID_ARGUMENT | 3 | 客户端指定了无效参数。 |
| DEADLINE_EXCEEDED | 4 | 操作完成前已超时。 |
| NOT_FOUND | 5 | 未找到请求的实体。 |
| ALREADY_EXISTS | 6 | 实体已存在。 |
| PERMISSION_DENIED | 7 | 调用者没有所需权限。 |
| RESOURCE_EXHAUSTED | 8 | 请求的资源已耗尽。 |
| FAILED_PRECONDITION | 9 | 前置条件失败。 |
| ABORTED | 10 | 操作已中止。 |
| OUT_OF_RANGE | 11 | 无效参数在其转换过程中导致异常。 |
| UNIMPLEMENTED | 12 | 操作未实现。 |
| INTERNAL | 13 | 内部错误。 |
| UNAVAILABLE | 14 | 服务当前不可用。 |
| DATA_LOSS | 15 | 不可恢复的数据丢失或损坏。 |
| UNAUTHENTICATED | 16 | 请求没有用于该操作的有效身份验证凭据。 |

### 截止时间与取消

使用 gRPC，就像在 .NET 中使用 HttpClient 进行 REST 调用一样，可以指定超时时间。在 gRPC 规范中，这被称为*截止时间*（请求的最大执行时间）。如果超过了*截止时间*，客户端会抛出一个 `DEADLINE_EXCEED` gRPC 错误状态。然后，服务器将中止该请求。在 .NET 生态系统中，服务器端会生成一个*取消令牌*，允许将取消操作传播到底层服务。

如果在 .NET 存根中未指定*截止时间*，请求将持续执行直至完成。默认情况下不指定*截止时间*的时长。图 3-7 展示了在 .NET 上下文中，一个设置了 5 秒截止时间的 gRPC 请求的工作流程。

![](img/506572_1_En_3_Fig7_HTML.jpg)

图 3-7

.NET 实现中的截止时间超时工作流程

### 基于 HTTP/2 的 gRPC 请求与响应

了解了 gRPC 的基本概念后，让我们探讨 gRPC 如何通过 HTTP/2 帧结构工作。

我们已经知道 gRPC 的工作方式如下：

*   它使用 HTTP 请求的标准头部。
*   它使用称为尾随元数据的特定头部。
*   响应在尾随元数据中包含 gRPC 状态，告知客户端请求的结果。
*   响应以二进制格式编码。

然而，gRPC 向服务器发送 HTTP 请求的方式如下：

*   它使用 TLS（即 HTTPS）工作。它也可以在没有 TLS 的情况下工作，但不推荐这样做。在本书中，我将始终使用 HTTPS。
*   它专门使用 `POST` 方法。
*   `Content-Type` 为 `"application/grpc"`、`"application/grpc+proto"` 或 `"application/grpc+json"`。
*   它使用 Authority 头部，即服务器域名。
*   它使用 Path 头部，即 RPC URI。
*   只要服务器处理了请求，响应的 HTTP 状态始终是 200 OK。但是，如果服务器因不可用而未处理请求，则可能返回 Service Unavailable 503。

如果你好奇想了解更多，可以在 GitHub 上阅读 gRPC 与 HTTP/2 帧结构的完整操作说明：[`https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md`](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)。

如图 3-6 之前所示的序列，我们现在可以用 HTTP 帧来完善它。图 3-8 展示了托管在本地机器上、使用端口 5001、设置了 5 秒*截止时间*并使用 JWT 保护的 *CountryService*。启用了 GZIP 压缩，并且调用成功。

在请求中，设置在 DATA 帧上的*流结束 (EOS)* 标志 (`END_STREAM`) 表示不再期望有更多数据。在流式传输的情况下，此标志设置在发送给服务器的最后一个 DATA 帧上。*头部结束 (EOH)* 标志 (`END_OF_HEADERS`) 表示所有头部都已发送到服务器。

在响应中，EOH 与请求相同，但发送*尾随元数据*给客户端的最后一个帧意味着不再有头部，并且不再期望发送数据。

在请求和响应中，`<长度前缀消息>` 代表数据（消息），并带有一些相关的元数据（与尾随元数据不同）。

![](img/506572_1_En_3_Fig8_HTML.jpg)

图 3-8

带有相关 HTTP 帧的 gRPC 请求与响应

## HTTP/2 协议简介

gRPC 的优势可归功于 HTTP/2 的强大能力，这使其有别于 HTTP/1。

HTTP 诞生于 20 世纪 90 年代。自那时起，HTTP 不断发展，但并未发生革命性的变化。HTTP/1 的最新版本是 HTTP/1.1，它已经存在了 15 年，但已不再适应当今 Web 日益增长的需求。HTTP/2 的主要目标是通过采用新的客户端与服务器之间数据交付策略来减少 HTTP 请求的处理延迟，从而提高 HTTP 网络协议的性能和健壮性，这些策略包括：

*   多路复用
*   压缩与二进制数据传输
*   流量控制
*   服务器推送

### 多路复用

多路复用是一种服务器与客户端之间对话的新策略。在客户端和服务器之间使用同一连接的情况下，客户端可以向服务器发送多个请求。这比为每个请求打开一个连接（如 HTTP/1 所做）要高效得多。你肯定希望减轻服务器负载，所以这是 HTTP/2 的一个很棒的特性。gRPC 流式请求正是基于此。图 3-9 展示了 HTTP/2 与 HTTP/1 之间的这种差异。

![](img/506572_1_En_3_Fig9_HTML.jpg)

图 3-9

HTTP/2 与 HTTP/1 的多路复用对比

### 压缩与二进制数据传输

HTTP/2 允许以二进制形式传输数据，并因此实现了高效的压缩（重复的字节串提供了显著的压缩效率）。这体现在性能上：

*   由于数据量更小，网络延迟降低。
*   网络流量减少，从而更好地利用网络。

正如我们所见，gRPC 也基于这一原理。

在 HTTP/2 中，头部可以使用 *HPACK* 规范进行压缩。该规范在 RFC 7541 标准（[`https://tools.ietf.org/html/rfc7541`](https://tools.ietf.org/html/rfc7541)）中有描述。

### 流量控制

HTTP/2 允许你对客户端和服务器之间的数据流进行优先级排序。客户端决定赋予某个流的优先级。这使得服务器能够优化用于流处理和延迟的网络资源。gRPC 文档未说明是否使用了此策略。

### 服务器推送

HTTP/2 支持服务器推送，但其工作方式与 SignalR（在第 2 章中介绍）的推送（它是一个 RPC 框架并使用 WebSocket）不同，因为 HTTP/2 服务器推送（显然）依赖于 HTTP。gRPC 不支持这种通信策略。



## 优势、劣势与使用场景

通过本章的学习，你已经了解了 gRPC 如何利用 HTTP/2 的固有特性和性能优势来工作。如果我们退一步，更全面地观察 gRPC 是什么以及它能做什么，就能理解它与 SOAP Web 服务甚至 REST 相比的主要优势和劣势。

### 优势

SOAP 基于 XML，REST 通常使用 JSON，而 gRPC 使用二进制格式，这使得它的性能优于 SOAP 和 JSON（二进制序列化/反序列化比 JSON 序列化/反序列化占用更少内存，且相同负载的二进制序列化版本比 JSON 序列化版本轻 40%）。

在便利性方面，REST 无法提供双向流，而 gRPC 和 SOAP（例如 WCF）支持它，但 gRPC 通过 HTTP/2 提供此功能，这是一个不可否认的优势。请注意，与 REST 和 gRPC 不同，SOAP 支持不同类型的传输，例如 SMTP 和 FTP。

### 劣势

与 REST 不同，gRPC 由于 HTTP/2 的原因与浏览器不兼容。当今的浏览器并未完全支持 HTTP/2，因为它们无法解释二进制数据。gRPC 呈现的二进制数据也使得人类无法进行调试，但更安全，因为不了解模式就很难解码二进制数据。不过，在本书后面，我们将深入探讨 gRPC-web，这是 gRPC 的一种特殊实现，用于克服浏览器不兼容的问题。这种不兼容性是 gRPC 的主要劣势。

最后，gRPC 不像 SOAP 那样可缓存，但 REST 可以，这是 gRPC 的一个明显劣势。然而，还有另一种实现缓存的方法：使用内存缓存而不是 HTTP 缓存。微软在此处描述了这种替代方案：[`https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory?view=aspnetcore-6.0`](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory%253Fview%253Daspnetcore-6.0)。

表 3-2 总结了 gRPC、REST 和 SOAP 之间的比较。

表 3-2

gRPC、REST 和 SOAP 之间的比较

|   | gRPC | REST | SOAP |
| --- | --- | --- | --- |
| 浏览器支持 | 否 | 是 | 否 |
| HTTP/2 支持 | 是 | 是 | 是 |
| 人类可读性 | 否 | 是 | 是 |
| 交换格式 | 二进制 | JSON /XML | XML |
| 性能 | 高 | 中 | 低 |
| 缓存 | 否 | 是 | 否 |
| 双向流 | 是 | 否 | 是 |

### 使用场景

从表 3-2 的比较中，你可以更好地理解 gRPC 的优缺点。你可以想象 gRPC 与其他类型服务相比的常见场景。gRPC 服务可以替代服务模式和机器对机器微服务（后端到后端）中的架构。gRPC 可以在以下类型的应用程序中替代 REST 和 SOAP（如图 3-10 所示）：

![](img/506572_1_En_3_Fig10_HTML.jpg)

图 3-10

gRPC 使用场景

*   API 到 API，常用于需要许多服务相互通信的复杂架构。不需要浏览器，因此 gRPC 可能非常适合。

*   面向服务架构（SOA）中的单体应用程序，与前面的场景类似；如果浏览器不调用服务，gRPC 也可能非常适合。

*   连接到一个或多个 Web 服务的后台作业（Windows 服务、CRON 等），这纯粹是后端场景；gRPC 可以替代 REST 或 SOAP Web 服务。

*   通过充当代理的 REST API 连接到服务或微服务的浏览器 Web 应用。这个场景比你想象的更常见。例如，浏览器可能直接与单个 REST API 通信，但后者可能与许多后端服务通信。不需要浏览器，因此 gRPC 可能再次非常适合。

## 总结

在本章中，你了解了 gRPC 的工作原理、优点和缺点，从而能够理解哪些场景下使用 gRPC 替代 REST 或 SOAP 服务可能更有利。最后，你了解了 HTTP/2 的优势。如果你想了解更多关于 gRPC 和 REST API 的比较，微软在 [`https://docs.microsoft.com/en-us/aspnet/core/grpc/comparison?view=aspnetcore-6.0`](https://docs.microsoft.com/en-us/aspnet/core/grpc/comparison%253Fview%253Daspnetcore-6.0) 上做了很好的总结。

在下一章中，我们将通过探索这种接口定义语言的语法以及如何生成存根，更深入地研究 Protocol Buffers。

