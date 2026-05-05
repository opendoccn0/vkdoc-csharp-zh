# 11. 使用 SignalR 进行实时通信

现代技术提供的软件解决方案的进步不仅彻底改变了业务流程和协作方式，还改善了企业与客户之间的沟通。提供一个复杂的通信平台，通过及时向所有业务利益相关者传递正确的信息，并建立与客户的互动沟通渠道以提供更好的支持和服务，从而提升软件解决方案的成功率。有效的沟通有助于提高员工的效率和生产力，以及他们的决策能力，使他们能够交换关键信息。

实时通信包括多种渠道，例如电话、即时消息、VoIP 和实时聊天。作为满足汽车服务中心业务需求的一部分，我们将定义一个范围项，以提供一个可靠且有效的沟通渠道，供客户和服务工程师用来交换有关进行中服务请求的信息。对于汽车服务中心来说，经济且成本优化的通信解决方案是在汽车服务中心应用程序内建立一个基于 Web 的即时消息系统。

可以使用 SignalR 开发基于 Web 的实时即时消息系统。SignalR 是一个开源（隶属于 .NET 基金会）库，它使服务器能够在数据可用时立即将内容推送到所有连接的客户端，而不是由客户端请求新数据。SignalR 维护服务器和客户端之间的持久连接，随后通过使用远程过程调用 (RPC) 将通知推送到所有或特定的客户端。

在本章中，我们将使用 SignalR 库在汽车服务中心应用程序中构建客户和服务工程师之间的实时通信系统。

注意

由于 .NET Core 应用程序模型的重大变化，传统的 ASP.NET 的 SignalR 将无法与 ASP.NET Core 应用程序一起使用。在撰写本书时，用于 ASP.NET Core 的 SignalR 仍处于开发阶段。用于 ASP.NET Core 的 SignalR 稳定版本预计将在 ASP.NET Core 2.0 发布之后推出，这意味着距离获得稳定版本还有很长的路要走。

对于汽车服务中心应用程序，我们将从 ASP.NET Core 团队的 MyGet 源中使用 `Microsoft.AspNetCore.SignalR.Server` 的 `0.2.0-preview2-22683` 版本。ASP.NET Core 团队使用 MyGet 存储库来推送他们的每日构建版本（来自最新源代码的位，可能不稳定）。我们还将使用 Microsoft 的 SignalR JavaScript 库（`jquery.signalr-2.2.0`），该库主要用于为汽车服务中心应用程序构建 JQuery 客户端。

因为我们使用的是预览版本，某些功能可能会失效，并且在没有适当测试的情况下，不建议将此解决方案用于生产发布。尽管知道预览版本的缺点，我们仍将在汽车服务中心应用程序中构建一个双向通信通道，以展示 SignalR 的潜力。此外，预计 SignalR Core 版本将发生重大变化（例如，使用双工通信实现传输通道，与 ASP.NET Core 的依赖注入协同工作，以及拥有用 TypeScript 重写的 JavaScript 客户端）。



## 介绍 SignalR

SignalR 是微软提供的一个库，用于为 ASP.NET 应用程序实现实时 Web 开发。SignalR 主要被需要从服务器向客户端推送通知的应用程序所使用；例如，聊天、股票市场、游戏和仪表盘等应用。在 SignalR 出现之前，应用程序开发者通常使用轮询方法（如长轮询/短轮询）来实现实时 Web 功能，即客户端根据时间间隔轮询服务器以获取新信息。这种方法通常性能开销大、网络负担重，并且需要更多硬件支持。SignalR 通过在客户端和服务器之间建立持久连接来解决这个问题。它使用 Hubs API 从服务器向客户端推送通知，并支持多种通道，如 WebSocket、服务器发送事件和长轮询。SignalR 支持多种客户端，从 C#/C++ 到 JavaScript。SignalR 支持 SQL Server、Redis、Azure Service Bus 等以实现可扩展性。

随着开发范式向 ASP.NET Core 转变，微软正在重新设计和构建其传统的 SignalR，以支持新的 ASP.NET Core 框架。新的 SignalR 是完全从头重写的，因为 ASP.NET Core 具有许多新特性，例如新的 HttpContext、依赖注入和配置。同时，.NET Core 的 SignalR 版本应与 .NET Standard 兼容。最新的 .NET Core 版 SignalR 的一些新变化如下 [1]。

*   不再依赖 JQuery。这将使新的 SignalR 在客户端运行而无需 JQuery 引用。ASP.NET Core 团队计划利用最新浏览器的大部分默认功能。
*   Hubs 被映射到路由，从而移除了单一连接依赖。不同的客户端可以通过不同的 URL 连接到它们选择的 Hubs。
*   与传统 SignalR 一样，新版本也支持 WebSocket、服务器发送事件和长轮询传输类型。
*   对二进制数据的广泛支持。
*   新的 SignalR 将实现一种新的横向扩展设计，比现有设计更灵活。
*   用户在线状态支持，可用于跟踪用户的断开或空闲连接。
*   由于内存泄漏以及 SignalR 内部为确保消息持久性而存在的复杂且不必要的逻辑，传统 SignalR 中的重连功能已被移除。
*   传统 SignalR 允许客户端在重连之间更换服务器，但在新的 SignalR 中，除了 WebSocket，所有其他连接都需要粘性会话。

ASP.NET Core SignalR 的高层架构如图 11-1 所示。在高层面上，SignalR 与主机无关，并支持多种传输方式。微软用 Hub 端点（服务器上的通用端点）取代了传统的连接 API。这些端点非常灵活，因为同一个端点可以在多种传输方式和主机上使用。ASP.NET Core 应用程序使用 HTTP 传输与不同的 Hub 端点进行通信。

![A448765_1_En_11_Fig1_HTML.gif](img/A448765_1_En_11_Fig1_HTML.gif)

图 11-1.

SignalR 的高层架构 注意

正如我们在介绍中已经讨论过的，大多数新的 SignalR 变更仍在开发中。我们不会为汽车服务中心应用程序实现所有这些概念。

## 在客户与服务工程师之间启用双向通信

在本节中，我们将在服务请求的上下文中实现客户与服务工程师之间的基本双向通信。我们将使用 SignalR 和 WebSocket 来实现此功能。

### 使用 SignalR 配置汽车服务中心

我们将从添加 SignalR 和 WebSocket MyGet 包开始。打开包管理器控制台，如图 11-2 所示。

![A448765_1_En_11_Fig2_HTML.jpg](img/A448765_1_En_11_Fig2_HTML.jpg)

图 11-2.

包管理器控制台

要添加 `Microsoft.AspNetCore.SignalR.Server` MyGet 包，请执行如图 11-3 所示的命令。

![A448765_1_En_11_Fig3_HTML.jpg](img/A448765_1_En_11_Fig3_HTML.jpg)

图 11-3.

从 MyGet 源在 ASC.Web 项目上安装 Microsoft.AspNetCore.SignalR.Server 包

类似地，通过执行图 11-4 所示的命令来安装 `Microsoft.AspNetCore.WebSockets` MyGet 包。

![A448765_1_En_11_Fig4_HTML.jpg](img/A448765_1_En_11_Fig4_HTML.jpg)

图 11-4.

从 MyGet 源在 ASC.Web 项目上安装 Microsoft.AspNetCore.WebSockets 包 注意

相同的 MyGet 包也可以使用 `dotnet restore` 命令进行还原。要还原 MyGet 包，我们需要在 `Nuget.Config` 中配置 MyGet 存储库。添加 `Nuget.Config`，如清单 11-1 所示。此配置在构建和持续集成时非常有用。

```

清单 11-1.
配置了 ASP.NET Core MyGet 源的 Nuget.config
```

现在，我们将在 ASC.Web 项目中配置 SignalR 和 WebSocket。在 `Startup` 类的 `ConfigureServices` 方法中将 SignalR 服务添加到 `IServiceCollection`，如清单 11-2 所示。

```
services.AddLocalization(options => options.ResourcesPath = "Resources");
services.AddSignalR(options =>
{
options.Hubs.EnableDetailedErrors = true;
});
services
.AddMvc(o => { o.Filters.Add(typeof(CustomExceptionFilter)); })
.AddJsonOptions(options => options.SerializerSettings.ContractResolver = new DefaultContractResolver())
.AddViewLocalization(LanguageViewLocationExpanderFormat.Suffix, options => { options.ResourcesPath = "Resources"; })
.AddDataAnnotationsLocalization(options => { options.DataAnnotationLocalizerProvider = (type, factory) =>
factory.Create(typeof(SharedResources));
});
清单 11-2.
在 Startup 类中配置 SignalR
```

我们将通过 `Startup` 类的 `Configure` 方法将 SignalR 和 WebSocket 添加到 HTTP 管道，如清单 11-3 所示。

```
app.UseMvc(routes =>
{
routes.MapRoute(name: "areaRoute",
template: "{area:exists}/{controller=Home}/{action=Index}");
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
app.UseWebSockets();
app.UseSignalR();
await storageSeed.Seed(app.ApplicationServices.GetService>(),
app.ApplicationServices.GetService>(),
app.ApplicationServices.GetService>());
清单 11-3.
使用 WebSockets 和 SignalR 配置 HTTP 管道
```



### 使用 JQuery 创建 SignalR Hub 以实现双向通信

要创建 SignalR Hub，我们首先必须专注于创建后端数据模型。我们在 `ASC.Models` 项目的 `Models` 文件夹中创建一个 `ServiceRequestMessage` 模型。该类将用于将所有通信消息持久化到 Azure 表存储中。`ServiceRequestMessage` 模型如代码清单 11-4 所示。它包含的属性将保存有关消息发送者、内容和日期的信息。

```
using ASC.Models.BaseTypes;
using System;
namespace ASC.Models.Models
{
public class ServiceRequestMessage : BaseEntity
{
public ServiceRequestMessage() { }
public ServiceRequestMessage(string serviceRequestId)
{
this.RowKey = Guid.NewGuid().ToString();
this.PartitionKey = serviceRequestId;
}
public string FromDisplayName { get; set; }
public string FromEmail { get; set; }
public string Message { get; set; }
public DateTime? MessageDate { get; set; }
}
}
代码清单 11-4.
ServiceRequestMessage 实体
```

注意

我们不打算存储消息发送给谁，因为所有消息都将在服务请求的上下文中运行。如果客户在服务请求上发送消息，该消息将被推送给管理员和处理该服务请求的服务工程师。同样，管理员和服务工程师的消息也将广播给客户。

我们将在 `ASC.Business` 项目的 `Interfaces` 文件夹中创建 `IServiceRequestMessageOperations` 接口，以处理所有与 Azure 表存储相关的服务请求消息操作。`IServiceRequestMessageOperations` 如代码清单 11-5 所示。

```
using ASC.Models.Models;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
namespace ASC.Business.Interfaces
{
public interface IServiceRequestMessageOperations
{
Task CreateServiceRequestMessageAsync(ServiceRequestMessage message);
Task> GetServiceRequestMessageAsync(string serviceRequestId);
}
}
代码清单 11-5.
IServiceRequestMessageOperations 接口
```

在 `ASC.Business` 项目中创建一个名为 `ServiceRequestMessageOperations` 的类。我们将在 `ServiceRequestMessageOperations` 类上实现 `IServiceRequestMessageOperations`，如代码清单 11-6 所示。

```
using ASC.Business.Interfaces;
using ASC.DataAccess.Interfaces;
using ASC.Models.Models;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Linq;
namespace ASC.Business
{
public class ServiceRequestMessageOperations : IServiceRequestMessageOperations
{
private readonly IUnitOfWork _unitOfWork;
public ServiceRequestMessageOperations(IUnitOfWork unitOfWork)
{
_unitOfWork = unitOfWork;
}
public async Task CreateServiceRequestMessageAsync(ServiceRequestMessage message)
{
using (_unitOfWork)
{
await _unitOfWork.Repository().AddAsync(message);
_unitOfWork.CommitTransaction();
}
}
public async Task> GetServiceRequestMessageAsync(string serviceRequestId)
{
var serviceRequestMessages = await _unitOfWork.Repository()
.FindAllByPartitionKeyAsync(serviceRequestId);
return serviceRequestMessages.ToList();
}
}
}
代码清单 11-6.
ServiceRequestMessageOperations 类
```

在 `ASC.Web` 项目的 `Startup` 类的 `ConfigureServices` 方法中解析 `IServiceRequestMessageOperations` 的依赖关系，如代码清单 11-7 所示。

```
services.AddScoped();
代码清单 11-7.
解析 IServiceRequestMessageOperations 的依赖关系
```

现在我们将专注于构建视图及其相关的 JQuery 代码。实时通信将在服务请求详细信息视图上启用，它支持两个基本操作：

*   提供一个聊天区域，用户可以在其中进行实时通信
*   显示用户的在线/离线状态

注意

使用 SignalR，我们可以实现更多功能和实时特性。在汽车服务中心应用程序中，我们将范围限制为支持基本功能。

由于我们将使用服务请求详细信息视图来显示实时通信，因此我们可以从左侧导航窗格（`Navigation.json`）中删除服务通知菜单项：

```
{
"DisplayName": "服务通知",
"MaterialIcon": "message",
"Link": "/ServiceRequest/Dashboard/Dashboard",
"IsNested": false,
"Sequence": 4,
"UserRoles": ["User", "Engineer", "Admin"],
"NestedItems": []
},
```

首先，我们将更新 `ServiceRequestController`，在构造函数中获取 `IServiceRequestMessageOperations` 和 `IConnectionManager` 依赖项，如代码清单 11-8 所示。`IConnectionManager` 是 SignalR API 的一部分，用于管理连接。

```
private readonly IServiceRequestOperations _serviceRequestOperations;
private readonly IServiceRequestMessageOperations _serviceRequestMessageOperations;
private readonly IConnectionManager _signalRConnectionManager;
private readonly IOptions _options;
private readonly IMapper _mapper;
private readonly IMasterDataCacheOperations _masterData;
private readonly UserManager _userManager;
private readonly IEmailSender _emailSender;
public ServiceRequestController(IServiceRequestOperations operations,
IServiceRequestMessageOperations messageOperations,
IConnectionManager signalRConnectionManager,
IMapper mapper,
IMasterDataCacheOperations masterData,
UserManager userManager,
IEmailSender emailSender,
IOptions options)
{
_serviceRequestOperations = operations;
_serviceRequestMessageOperations = messageOperations;
_signalRConnectionManager = signalRConnectionManager;
_mapper = mapper;
_masterData = masterData;
_userManager = userManager;
_emailSender = emailSender;
_options = options;
}
代码清单 11-8.
将依赖项注入 ServiceRequestController 类
```

创建一个名为 `ServiceRequestMessages` 的操作，该操作将检索该服务请求的所有消息，如代码清单 11-9 所示。此操作方法将由服务请求详细信息视图调用，使用 JQuery Ajax 调用来显示所有消息。

```
[HttpGet]
public async Task ServiceRequestMessages(string serviceRequestId)
{
return Json((await _serviceRequestMessageOperations.GetServiceRequestMessageAsync(serviceRequestId)).OrderByDescending(p => p.MessageDate));
}
代码清单 11-9.
ServiceRequestMessages 操作
```

现在我们将更新 `ServiceRequestDetails.cshtml` 以显示与服务请求关联的消息。将代码清单 11-10 中显示的 HTML 附加到 `ServiceRequestDetails.cshtml`。我们将当前客户的电子邮件保存在隐藏字段中，稍后将在 JQuery 中使用该字段来为客户、管理员或服务工程师发送的消息显示不同的颜色主题。我们固定消息 div 的高度，并使用 `overflow-y` 在交换更多消息时显示滚动条。所有消息将使用标准的 `li` HTML 标签以列表格式显示。当没有消息时，将显示“无消息”文本（默认情况下在 UI 中隐藏，并将根据消息计数进行切换）。

要发布消息，我们有一个简单的 HTML 输入文本标签。当用户输入消息并按键盘上的 Enter 键时，消息（使用 JQuery Keypress 事件）将传输给其他用户。

```
@* 消息部分 *@

服务请求消息

无消息。

在此输入消息并按 Enter 键。

代码清单 11-10.
服务请求消息 HTML 代码
```

注意

以下样式应添加到 `Style.css` 中，并用于服务请求消息部分。

```
.padding-10px{
padding: 10px;
}
.font-size-12px{
font-size : 12px;
}
.padding-top-10px{
padding-top: 10px !important;
}
.padding-left-50px{
padding-left: 50px;
}
```



要在客户端获得 SignalR 功能，我们需要引用 `jquery.signalr-2.2.0.min.js` 和 `/signalr/hubs`（这是一个自动生成的 SignalR 脚本）。我们将在 `_SecureLayout.cshtml` 中引用这些脚本，如代码清单 11-11 所示。我们必须使用 `$.connection.hub.start()` 方法来启动 SignalR 连接。

```
@section Scripts{
@RenderSection("Scripts", required: false)

$(function () {
$('#ancrLogout').click(function () {
$('#logout_form').submit();
});
$('#ancrResetPassword').click(function () {
$('#resetPassword_form').submit();
});
@* 启动客户端 HUB *@
$.connection.hub.start();
});

}
代码清单 11-11.
SignalR JQuery 库引用
```

现在，使用代码清单 11-12 中所示的 JQuery 代码更新 `ServiceRequestDetails.cshtml`。这段代码用于广播和显示消息。

在这里，我们对 `ServiceRequestMessages` 操作进行 Ajax 调用，该操作将传递系统中截至当前日期针对该特定服务请求的所有消息。消息的响应在客户端进行处理，并通过 `displayMessage` 函数显示在列表中。`displayMessage` 函数将根据发送消息的用户（为客户和服务工程师/管理员应用不同的样式）构建动态 HTML，并将其追加到 `messsageList` 无序列表中。

如果没有可用消息，将通过移除 `noMessages` div 的 `hide` CSS 类来显示“无消息”文本。

客户端 JQuery SignalR 集线器代理可以从 `$.connection.serviceMessagesHub` 获取，然后我们将关联 `addMessage` 函数，当服务器向此客户端广播新消息时，将调用该函数。`addMessage` 函数将检查消息中返回的 `PartitionKey` 是否等于服务请求的 `RowKey`。如果匹配，则仅显示该消息；否则，忽略该消息。一个通用函数 `scrollToLatestMessages` 用于将焦点设置到客户端的最新消息上。每当添加新消息时，以及在页面加载时加载所有先前消息时，都会调用此函数。

```
@section Scripts{

$(document).ready(function () {
// 初始化 DataTable 以显示服务请求列表
var table = $('.tblServiceRequests').DataTable({
'pageLength': 3,
// 每页显示的记录数
'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, 'All']],
// 移除默认排序
'sorting': [],
'columns': [{ "visible": false }, { "visible": false }, null, { "width": "20%" }, null, null, null, { "visible": false }]
});
// 设置 DataTable 样式和下拉菜单中显示的记录数
$('.tblServiceRequests').css("width", "100%");
$('select[name$="ServiceRequests_length"]').material_select();
// 初始化 DatePicker
$('.datepicker').pickadate({
selectMonths: true,
selectYears: 15
});
// 初始化 Material Select
$('select').material_select();
$("select[required]").css({ display: "block", position: 'absolute', visibility: 'hidden' })
@* 需要传递验证令牌以验证请求防伪造 *@
var token = $('input[type=hidden][name=__RequestVerificationToken]', document).val();
$.ajaxSetup({
// 禁用 AJAX 响应的缓存
cache: false,
headers: { 'RequestVerificationToken': token, 'ServiceRequestId': $('#ServiceRequest_RowKey').val() }
});
@* 获取服务请求的所有先前消息 *@
$.get('/ServiceRequests/ServiceRequest/ServiceRequestMessages?serviceRequestId=' + $('#ServiceRequest_RowKey').val(),
function (data, status) {
addMessagesToList(data);
});
@* 将消息面板滚动到最新消息的函数 *@
function scrollToLatestMessages() {
$('.messages').animate({ scrollTop: 10000 }, 'normal');
};
@* 用于将消息列表显示到 UI 的函数 *@
function addMessagesToList(messages) {
if (messages.length === 0) {
$('.noMessages').removeClass('hide');
}
$.each(messages, function (index) {
var message = messages[index];
displayMessage(message);
});
scrollToLatestMessages();
};
@* 当广播新消息时由 SignalR Hub 调用的函数 *@
function addMessage(message) {
if (message.PartitionKey !== $('#ServiceRequest_RowKey').val()) {
return;
}
if (message !== null) {
$('.noMessages').addClass('hide');
}
displayMessage(message);
scrollToLatestMessages();
};
@* 用于在 UI 上显示消息的函数 *@
function displayMessage(message) {
var isCustomer = $("#hdnCustomerEmail").val() === message.FromEmail ? 'blue lighten-1' : 'teal lighten- 2';
$('#messagesList').append(
'' +
'' +
'' + message.FromDisplayName + '' +
'' + (new Date(message.MessageDate)).toLocaleString() + '' +
'' + message.Message + ''
);
};
@* 获取 SignalR Hub 的代理并关联客户端函数。 *@
$.connection.serviceMessagesHub.client.publishMessage = addMessage;
@* 用于在按键时将消息发布到服务器的函数 *@
$('#txtMessage').keypress(function (e) {
var key = e.which;
if (key == 13) {
var message = new Object();
message.Message = $('#txtMessage').val();
message.PartitionKey = $('#ServiceRequest_RowKey').val();
$.post('/ServiceRequests/ServiceRequest/CreateServiceRequestMessage',
{ message: message },
function (data, status, xhr) {
if (data) {
$('.noMessages').addClass('hide');
$('#txtMessage').val('');
}
});
scrollToLatestMessages();
}
});
});

}
代码清单 11-12.
处理服务请求消息的 JQuery 代码
```

现在，我们需要创建一个服务器端 SignalR 集线器，用于向不同的已连接客户端广播消息。在 `ASC.Web` 项目中创建一个名为 `ServiceHub` 的文件夹，并在 `ServiceHub` 文件夹内创建一个名为 `ServiceMessagesHub` 的类，如代码清单 11-13 所示。`ServiceMessagesHub` 派生自 SignalR Hub 类，我们可以在其中创建任意数量的方法，这些方法可以从客户端访问以发送信息。

```
using Microsoft.AspNetCore.SignalR;
namespace ASC.Web.ServiceHub
{
public class ServiceMessagesHub : Hub
{
}
}
代码清单 11-13.
ServiceMessagesHub 类
```



我们最终需要创建一个名为 `CreateServiceRequestMessage` 的 HTTP POST 操作，当用户创建新消息时，该操作将从客户端被调用。`CreateServiceRequestMessage` 会验证消息、检索服务请求详情，并通过填充创建消息的用户详情和消息日期，将消息与服务请求关联起来。然后，通过 `IServiceRequestMessageOperations` 契约的 `CreateServiceRequestMessageAsync` 方法，将消息保存到 Azure 表存储中。

最后，通过获取类型为 `ServiceMessagesHub` 的集线器上下文，并调用关联的 `publishMessage` 方法（该方法与客户端 JQuery 上的 `addMessage` 函数相关联），将消息广播给客户端。SignalR 可以将消息推送到连接到该集线器的所有客户端，但特定服务请求上的消息应仅在该服务请求的上下文中发送，因此我们通过将客户、服务工程师和管理员名称指定为用户来过滤客户端。消息广播后，该操作方法会向客户端返回一个 `true` 值。

```
[HttpPost]
public async Task CreateServiceRequestMessage(ServiceRequestMessage message)
{
// 消息和服务请求 ID（服务请求 ID 是消息的分区键）
if (string.IsNullOrWhiteSpace(message.Message) || string.IsNullOrWhiteSpace(message.PartitionKey))
return Json(false);
// 获取服务请求详情
var serviceRequesrDetails = await _serviceRequestOperations.GetServiceRequestByRowKey(message.PartitionKey);
// 填充消息详情
message.FromEmail = HttpContext.User.GetCurrentUserDetails().Email;
message.FromDisplayName = HttpContext.User.GetCurrentUserDetails().Name;
message.MessageDate = DateTime.UtcNow;
message.RowKey = Guid.NewGuid().ToString();
// 获取客户和服务工程师名称
var customerName = (await _userManager.FindByEmailAsync(serviceRequesrDetails.PartitionKey)).UserName;
var serviceEngineerName = string.Empty;
if (!string.IsNullOrWhiteSpace(serviceRequesrDetails.ServiceEngineer))
{
serviceEngineerName = (await _userManager.FindByEmailAsync(serviceRequesrDetails.ServiceEngineer)).UserName;
}
var adminName = (await _userManager.FindByEmailAsync(_options.Value.AdminEmail)).UserName;
// 将消息保存到 Azure 存储
await _serviceRequestMessageOperations.CreateServiceRequestMessageAsync(message);
var users = new List { customerName, adminName };
if (!string.IsNullOrWhiteSpace(serviceEngineerName))
{
users.Add(serviceEngineerName);
}
// 将消息广播给所有与服务请求关联的客户端
_signalRConnectionManager.GetHubContext()
.Clients
.Users(users)
.publishMessage(message);
// 返回 true
return Json(true);
}
清单 11-14.
CreateServiceRequestMessage 操作
```

运行应用程序。打开三个浏览器，在每个浏览器中分别以管理员、客户和服务工程师的身份登录。导航到特定的“服务请求详情”屏幕。在详情屏幕上，对于所有用户，我们应该会看到一个没有消息的消息面板，如图 11-5 所示。

![A448765_1_En_11_Fig5_HTML.jpg](img/A448765_1_En_11_Fig5_HTML.jpg)

图 11-5.

服务请求消息部分中的“无消息”文本

现在，客户可以向服务工程师输入一条消息，如图 11-6 所示，然后按键盘上的 Enter 键。

![A448765_1_En_11_Fig6_HTML.jpg](img/A448765_1_En_11_Fig6_HTML.jpg)

图 11-6.

客户向服务工程师输入消息

该消息将发布给与该服务请求关联的服务工程师，如图 11-7 所示。同时，该消息也会发布给管理员以供其参考。消息发送成功后，客户的消息面板将刷新并显示最新消息。

![A448765_1_En_11_Fig7_HTML.jpg](img/A448765_1_En_11_Fig7_HTML.jpg)

图 11-7.

客户发布的消息

现在，服务工程师或管理员可以发布他们的消息，这些消息将发布给客户。同时，服务工程师和管理员的消息面板将刷新并显示最新消息，如图 11-8 和 11-9 所示。

![A448765_1_En_11_Fig9_HTML.jpg](img/A448765_1_En_11_Fig9_HTML.jpg)

图 11-9.

管理员向客户发送消息

![A448765_1_En_11_Fig8_HTML.jpg](img/A448765_1_En_11_Fig8_HTML.jpg)

图 11-8.

服务工程师与客户沟通

整体屏幕将如图 11-10 所示。

![A448765_1_En_11_Fig10_HTML.jpg](img/A448765_1_En_11_Fig10_HTML.jpg)

图 11-10.

包含消息部分的“服务请求详情”视图



### 使用 SignalR 启用用户在线/离线通知

在本节中，我们将实现在特定服务请求详情页面上显示管理员、服务工程师和客户的在线/离线状态。向各种 SignalR 客户端推送在线/离线通知有多种方法；例如，向连接到集线器的所有客户端发送通知、创建持久连接以及向所有客户端广播消息。对于汽车服务中心应用程序，我们将采用以下方法。

当用户导航到服务请求详情视图时，我们将通过 SignalR Hub 的 `OnConnected` 事件捕获用户详细信息，并将上线用户（可以是管理员、服务工程师或客户）的详细信息存储到 Azure 表存储中。最后，我们将向其他用户（管理员、服务工程师和客户）发送推送通知，其中包含与该服务请求关联的每个用户的状态。收到通知后，客户端 JQuery 将根据通知数据将相应用户的状态切换为在线/离线。

为了通知用户离线状态，我们将处理 SignalR Hub 的 `OnDisconnected` 事件，在该事件中，我们将相应 `OnlineUser` 实体的 `IsDeleted` 标志设置为 `true`，并向与该服务请求关联的其他用户发送推送通知。

注意

在线/离线状态通知可以做得更详尽，覆盖汽车服务中心应用程序的每一个屏幕。本书将范围限定为仅在用户导航到服务请求详情视图时显示在线/离线状态，并向与该特定服务请求关联的所有其他用户发送推送通知。

在 `ASC.Models` 项目的 `Models` 文件夹中创建 `OnlineUser` 实体，如清单 11-15 所示。它用于持久化已上线的用户到 Azure 表存储。该实体仅包含访问服务请求详情屏幕的用户名称，并映射到实体的 `PartitionKey`。`RowKey` 被分配一个自动生成的 GUID 值。

```
using ASC.Models.BaseTypes;
using System;
namespace ASC.Models.Models
{
public class OnlineUser : BaseEntity
{
public OnlineUser() { }
public OnlineUser(string name)
{
this.RowKey = Guid.NewGuid().ToString();
this.PartitionKey = name;
}
}
}
清单 11-15.
OnlineUser 实体
```

为了对 `OnlineUser` 实体执行 Azure 存储操作，在 `ASC.Business` 项目的 `Interfaces` 文件夹中创建一个名为 `IOnlineUsersOperations` 的接口，如清单 11-16 所示。该接口包含基于名称创建、删除和获取在线用户的基本方法。

```
using System.Threading.Tasks;
namespace ASC.Business.Interfaces
{
public interface IOnlineUsersOperations
{
Task CreateOnlineUserAsync(string name);
Task DeleteOnlineUserAsync(string name);
Task GetOnlineUserAsync(string name);
}
}
清单 11-16.
IOnlineUsersOperations 接口
```

在 `ASC.Business` 项目中创建一个名为 `OnlineUsersOperations` 的类，并实现 `IOnlineUsersOperations`，如清单 11-17 所示。`CreateOnlineUserAsync` 方法将在 Azure 存储中创建 `IsDeleted` 标志设置为 `false` 的用户。如果用户已存在，它会将 `IsDeleted` 标志翻转为 `false`。`DeleteOnlineUserAsync` 方法将通过将 `IsDeleted` 标志设置为 `true` 来软删除 `OnlineUser` 实体。`GetOnlineUserEntity` 方法将在 Azure 表存储中存在该用户且 `IsDeleted` 标志状态为 `false` 时返回 `true`；否则返回 `false`。

```
using ASC.Business.Interfaces;
using ASC.DataAccess.Interfaces;
using ASC.Models.Models;
using System.Linq;
using System.Threading.Tasks;
namespace ASC.Business
{
public class OnlineUsersOperations : IOnlineUsersOperations
{
private readonly IUnitOfWork _unitOfWork;
public OnlineUsersOperations(IUnitOfWork unitOfWork)
{
_unitOfWork = unitOfWork;
}
public async Task CreateOnlineUserAsync(string name)
{
using (_unitOfWork)
{
var user = await _unitOfWork.Repository().FindAllByPartitionKeyAsync(name);
if (user.Any())
{
var updateUser = user.FirstOrDefault();
updateUser.IsDeleted = false;
await _unitOfWork.Repository().UpdateAsync(updateUser);
}
else
{
await _unitOfWork.Repository().AddAsync(new OnlineUser(name) { IsDeleted = false });
}
_unitOfWork.CommitTransaction();
}
}
public async Task DeleteOnlineUserAsync(string name)
{
using (_unitOfWork)
{
var user = await _unitOfWork.Repository().FindAllByPartitionKeyAsync(name);
if (user.Any())
{
await _unitOfWork.Repository().DeleteAsync(user.ToList().FirstOrDefault());
}
_unitOfWork.CommitTransaction();
}
}
public async Task GetOnlineUserAsync(string name)
{
var user = await _unitOfWork.Repository().FindAllByPartitionKeyAsync(name);
return user.Any() && user.FirstOrDefault().IsDeleted != true;
}
}
}
清单 11-17.
OnlineUsersOperations 类
```

注意

我们将用户状态存储在 Azure 表存储中，以支持在多服务器环境中推送在线/离线状态通知。

用户在同一个浏览器窗口的多个浏览器标签页中连接的情况超出了本书的讨论范围。

在 `ASC.Web` 项目的 `Startup` 类的 `ConfigureServices` 方法中解析 `IOnlineUsersOperations` 的依赖关系，如清单 11-18 所示。

```
services.AddScoped();
清单 11-18.
解析 IOnlineUsersOperations 的依赖关系
```

现在，我们将更新 `ServiceMessagesHub` 以处理连接和断开连接事件，如清单 11-20 所示。`ServiceMessagesHub` 将通过 ASP.NET Core 的依赖注入系统从其构造函数中获取所有依赖项。构造函数还会从 HTTP 请求头中获取 `ServiceRequestId`。

注意

为了演示如何在每个请求中传递与服务相关的信息，我将 `ServiceRequestId` 作为 HTTP 请求的一个头包含在内。在服务请求详情屏幕上，我们将此头作为 Ajax 设置的一部分包含在内，如清单 11-19 所示。这确保了在每次向服务器发送 Ajax 调用时，都会传递 `ServiceRequestId`，并且我们可以通过 `HttpContext.Request.Headers["ServiceRequestId"]` 从服务器检索此信息。

```
@* 需要传递验证令牌以使请求通过防伪验证 *@
var token = $('input[type=hidden][name=__RequestVerificationToken]', document).val();
$.ajaxSetup({
// 禁用 AJAX 响应的缓存
cache: false,
headers: { 'RequestVerificationToken': token, 'ServiceRequestId': $('#ServiceRequest_RowKey').val() }
});
清单 11-19.
在 HTTP 头中传递 ServiceRequestId
```

`ServiceMessagesHub` 将包含 `OnConnected` 和 `OnDisconnected` 事件，这些事件将从 Azure 表存储中创建和删除用户，并调用 `UpdateServiceRequestClients` 方法，该方法将向所有与该服务请求关联的用户发送通知。`UpdateServiceRequestClients` 将检查与该服务请求关联的客户、服务工程师和管理员的详细信息，并在 OnlineUser Azure 表中检查他们的状态。根据状态，它将通过调用客户端 JQuery 的 online 方法（我们将在本节后面部分看到此方法）向已连接的用户发送通知。推送通知中的数据将分别包含用于管理员、服务工程师和客户的布尔标志 `isAd`、`isSe` 和 `isCu`，这些标志将反映用户的当前状态。



```
using ASC.Business.Interfaces;
using ASC.Utilities;
using ASC.Web.Configuration;
using ASC.Web.Models;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.SignalR;
using Microsoft.AspNetCore.SignalR.Infrastructure;
using Microsoft.Extensions.Options;
using System.Collections.Generic;
using System.Threading.Tasks;
namespace ASC.Web.ServiceHub
{
public class ServiceMessagesHub : Hub
{
private readonly IConnectionManager _signalRConnectionManager;
private readonly IHttpContextAccessor _userHttpContext;
private readonly IServiceRequestOperations _serviceRequestOperations;
private readonly UserManager _userManager;
private readonly IOnlineUsersOperations _onlineUserOperations;
private readonly IOptions _options;
private readonly string _serviceRequestId;
public ServiceMessagesHub(IConnectionManager signalRConnectionManager,
IHttpContextAccessor userHttpContext,
IServiceRequestOperations serviceRequestOperations,
UserManager userManager,
IOnlineUsersOperations onlineUserOperations,
IOptions options)
{
_signalRConnectionManager = signalRConnectionManager;
_userHttpContext = userHttpContext;
_serviceRequestOperations = serviceRequestOperations;
_userManager = userManager;
_onlineUserOperations = onlineUserOperations;
_options = options;
_serviceRequestId = _userHttpContext.HttpContext.Request.Headers["ServiceRequestId"];
}
public override async Task OnConnected()
{
if (!string.IsNullOrWhiteSpace(_serviceRequestId))
{
await _onlineUserOperations.CreateOnlineUserAsync(_userHttpContext.HttpContext.User.GetCurrentUserDetails().Email);
await UpdateServiceRequestClients();
}
await base.OnConnected();
}
public override async Task OnDisconnected(bool stopCalled)
{
if (!string.IsNullOrWhiteSpace(_serviceRequestId))
{
await _onlineUserOperations.DeleteOnlineUserAsync(_userHttpContext.HttpContext.User.GetCurrentUserDetails().Email);
await UpdateServiceRequestClients();
}
await base.OnDisconnected(stopCalled);
}
private async Task UpdateServiceRequestClients()
{
// 获取 Hub 上下文
var hubContext = _signalRConnectionManager.GetHubContext();
// 获取服务请求详情
var serviceRequest = await _serviceRequestOperations.GetServiceRequestByRowKey(_serviceRequestId);
// 获取客户和服务工程师名称
var customerName = (await _userManager.FindByEmailAsync(serviceRequest.PartitionKey)).UserName;
var serviceEngineerName = string.Empty;
if (!string.IsNullOrWhiteSpace(serviceRequest.ServiceEngineer))
{
serviceEngineerName = (await _userManager.FindByEmailAsync(serviceRequest.ServiceEngineer)).UserName;
}
var adminName = (await _userManager.FindByEmailAsync(_options.Value.AdminEmail)).UserName;
// 检查管理员、服务工程师和客户是否在线
var isAdminOnline = await _onlineUserOperations.GetOnlineUserAsync(_options.Value.AdminEmail);
var isServiceEngineerOnline = false;
if (!string.IsNullOrWhiteSpace(serviceRequest.ServiceEngineer))
{
isServiceEngineerOnline = await _onlineUserOperations.GetOnlineUserAsync(serviceRequest.ServiceEngineer);
}
var isCustomerOnline = await _onlineUserOperations.GetOnlineUserAsync(serviceRequest.PartitionKey);
List users = new List();
if (isAdminOnline) users.Add(adminName);
if (!string.IsNullOrWhiteSpace(serviceEngineerName))
{
if (isServiceEngineerOnline) users.Add(serviceEngineerName);
}
if (isCustomerOnline) users.Add(customerName);
// 发送通知
hubContext
.Clients
.Users(users)
.online(new
{
isAd = isAdminOnline,
isSe = isServiceEngineerOnline,
isCu = isCustomerOnline
});
}
}
}
清单 11-20.
更新后的 ServiceMessagesHub 类，包含 OnConnected 和 OnDisconnected 事件
```

使用消息部分更新 `ServiceRequestDetails.cshtml`，如清单 11-21 所示。我们添加了额外的 div 标签，这些标签使用 Materialize CSS 芯片进行装饰，用于显示客户、管理员和服务工程师的在线/离线状态。每个 div 内部的图像标签初始化为红点，表示默认情况下所有用户都处于离线状态。根据从 SignalR 推送通知接收到的数据，我们将红点切换为绿点。图像标签使用了自定义的 `data-id` 属性，通过该属性我们可以识别哪个图像标签对应哪个用户。

注意

将绿点和红点的图像添加到 `ASC.Web` 项目中 `wwwroot` 文件夹的 `images` 文件夹中。这些图像用于显示在线/离线状态。

![A448765_1_En_11_Figa_HTML.jpg](img/A448765_1_En_11_Figa_HTML.jpg) ![A448765_1_En_11_Figb_HTML.jpg](img/A448765_1_En_11_Figb_HTML.jpg)

```
@* 消息部分 *@

服务请求消息

用户

管理员

工程师

暂无消息。

在此输入消息并按回车键。

清单 11-21.
用户在线/离线状态 HTML 代码
```

最后，`ServiceRequestDetails.cshtml` 中的 JQuery 代码应更新为清单 11-22 所示。首先，将 SignalR Hub 的 `online` 方法映射到 JQuery 中的 `updateUserStatus` 函数。在 `updateUserStatus` 方法中，我们将简单地获取对应人员的图像标签，并根据 SignalR 通知数据切换 `src` 属性。

```
$.connection.serviceMessagesHub.client.online = updateUserStatus;
@* 用于切换用户在线/离线状态的函数。 *@
function updateUserStatus(data) {
$('div.chip img[data-id="isAd"]').attr('src', data.isAd ?
'/images/green_dot.png' : '/images/red_dot.png');
$('div.chip img[data-id="isCu"]').attr('src', data.isCu ?
'/images/green_dot.png' : '/images/red_dot.png');
$('div.chip img[data-id="isSe"]').attr('src', data.isSe ?
'/images/green_dot.png' : '/images/red_dot.png');
}
@* 卸载函数，确保用户被标记为离线。 *@
$(window).unload(function () {
$.get('/ServiceRequests/ServiceRequest/MarkOfflineUser',
function (data, status) {
});
});
清单 11-22.
用于切换用户在线/离线状态的 JQuery 代码
```

注意

有时在此 SignalR 实现中（尤其是在服务请求屏幕的初始加载时），当用户离开页面或关闭浏览器时，断开连接事件不会立即被调用。为了提供一个可靠的解决方案，我处理了窗口的 `unload` JQuery 事件，向服务请求控制器的 `MarkOfflineUser` 操作发起 Ajax 调用，该操作通常执行与 `OnDisconnected` 事件相同的代码。

`ServiceRequest` 控制器的 `MarkOfflineUser` 操作如清单 11-23 所示。`MarkOfflineUser` 操作中的代码与 SignalR Hub 的 `OnDisconnected` 事件类似，我们检查 Azure 在线存储中与用户状态关联的服务请求，然后向在线用户发送包含与该服务请求关联的用户状态数据的推送通知。



```
[HttpGet]
public async Task MarkOfflineUser()
{
// 从 OnlineUsers 实体中删除当前登录用户
await _onlineUsersOperations.DeleteOnlineUserAsync(HttpContext.User.GetCurrentUserDetails().Email);
string serviceRequestId = HttpContext.Request.Headers["ServiceRequestId"];
// 获取服务请求详情
var serviceRequest = await _serviceRequestOperations.GetServiceRequestByRowKey(serviceRequestId);
// 获取客户和服务工程师名称
var customerName = (await _userManager.FindByEmailAsync(serviceRequest.PartitionKey)).UserName;
var serviceEngineerName = string.Empty;
if (!string.IsNullOrWhiteSpace(serviceRequest.ServiceEngineer))
{
serviceEngineerName = (await _userManager.FindByEmailAsync(serviceRequest.ServiceEngineer)).UserName;
}
var adminName = (await _userManager.FindByEmailAsync(_options.Value.AdminEmail)).UserName;
// 检查管理员、服务工程师和客户是否在线
var isAdminOnline = await _onlineUsersOperations.GetOnlineUserAsync(_options.Value.AdminEmail);
var isServiceEngineerOnline = false;
if (!string.IsNullOrWhiteSpace(serviceRequest.ServiceEngineer))
{
isServiceEngineerOnline = await _onlineUsersOperations.GetOnlineUserAsync(serviceRequest.ServiceEngineer);
}
var isCustomerOnline = await _onlineUsersOperations.GetOnlineUserAsync(serviceRequest.PartitionKey);
List users = new List();
if (isAdminOnline) users.Add(adminName);
if (!string.IsNullOrWhiteSpace(serviceEngineerName))
{
if (isServiceEngineerOnline) users.Add(serviceEngineerName);
}
if (isCustomerOnline) users.Add(customerName);
// 发送通知
await _signalRConnectionManager.GetHubContext()
.Clients
.Users(users)
.online(new
{
isAd = isAdminOnline,
isSe = isServiceEngineerOnline,
isCu = isCustomerOnline
});
return Json(true);
}
清单 11-23.
MarkOfflineUser 操作
```

运行应用程序并以客户身份登录。导航到特定的服务请求详情屏幕。您应该会看到一个绿色圆点，表示用户的在线状态，如图 11-11 所示。

![A448765_1_En_11_Fig11_HTML.jpg](img/A448765_1_En_11_Fig11_HTML.jpg)

图 11-11.

客户在线状态

现在，在不同的浏览器中以管理员和服务工程师身份登录。您应该会看到所有用户的在线状态，如图 11-12 所示。

![A448765_1_En_11_Fig12_HTML.jpg](img/A448765_1_En_11_Fig12_HTML.jpg)

图 11-12.

管理员、服务工程师和客户在线时的状态

类似地，如果任何用户从服务请求详情视图导航到其他视图，那么该用户在此服务请求详情视图中的在线状态将切换为离线。

## 通过文本和 Web 通知提供服务更新

本节介绍如何向客户发送短信和 Web 通知，让他们随时了解服务请求的进度。ASP.NET Core 内置的可配置 HTTP 管道和依赖注入系统提供了一种配置和发送通知的简便方法。ASP.NET Core 默认不支持发送短信，但通过使用第三方通信提供商 Twilio，我们可以更轻松地使用短信通知。

注意

Twilio 是一家基于云的通信公司，允许软件开发人员通过其 Web 服务 API 拨打和接听电话以及发送和接收短信。Twilio 提供按需付费的定价模式，这使得在合适的时间轻松获得所需的服务。Twilio 还为高容量需求提供批量定价。

### 使用 Twilio API 向客户发送短信通知

为了实现短信通知，我们需要获取用户的电话号码。我们将使用已创建的 Profile 视图来获取电话号码。更新 Profile 视图模型，如清单 11-24 所示。

```
public class ProfileViewModel
{
[Required]
[Display(Name = "用户名")]
public string Username { get; set; }
[Required]
[Display(Name = "手机号")]
public string Phone { get; set; }
public bool IsEditSuccess { get; set; }
}
清单 11-24.
ProfileViewModel 中的 Phone 属性
```

现在，更新 `Accounts` 区域下 `AccountController` 中 `Profile` 的 GET 和 POST 操作，如清单 11-25 所示。我们在 GET 操作调用中包含了要发送到屏幕的电话信息，并在 POST 操作调用中更新了相同的信息。

```
[HttpGet]
public async Task Profile()
{
var user = await _userManager.FindByEmailAsync(HttpContext.User.GetCurrentUserDetails().Email);
return View(new ProfileViewModel { Username = user.UserName, Phone = user.PhoneNumber, IsEditSuccess = false });
}
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Profile(ProfileViewModel profile)
{
var user = await _userManager.FindByEmailAsync(HttpContext.User.GetCurrentUserDetails().Email);
user.UserName = profile.Username;
user.PhoneNumber = profile.Phone;
var result = await _userManager.UpdateAsync(user);
await _signInManager.SignOutAsync();
await _signInManager.SignInAsync(user, false);
profile.IsEditSuccess = result.Succeeded;
AddErrors(result);
if(ModelState.ErrorCount > 0)
{
return View(profile);
}
return RedirectToAction("Profile");
}
清单 11-25.
更新后的 Profile 操作
```

最后，更新 `Profile.cshtml` 以获取电话号码，如清单 11-26 所示。

```
@* 详情部分 *@

个人资料

保存
发送

重置

清单 11-26.
更新后的 Profile 视图
```

运行应用程序并以客户身份登录。导航到 Profile 视图。您应该会看到一个电话字段，如图 11-13 所示。输入电话号码并单击“保存”。更新后的详细信息应持久化到 `ASCAspNetUsers` Azure 表中。

![A448765_1_En_11_Fig13_HTML.jpg](img/A448765_1_En_11_Fig13_HTML.jpg)

图 11-13.

获取用户的电话号码

现在，我们将在 Twilio 创建一个帐户。访问 Twilio.com 并单击“注册”。然后填写详细信息并单击“提交”，如图 11-14 所示。

![A448765_1_En_11_Fig14_HTML.jpg](img/A448765_1_En_11_Fig14_HTML.jpg)

图 11-14.

在 Twilio 注册

我们必须通过提供有效的电话号码来验证帐户，如图 11-15 和 11-16 所示。

![A448765_1_En_11_Fig16_HTML.jpg](img/A448765_1_En_11_Fig16_HTML.jpg)

图 11-16.

通过输入验证码验证 Twilio 帐户

![A448765_1_En_11_Fig15_HTML.jpg](img/A448765_1_En_11_Fig15_HTML.jpg)

图 11-15.

为 Twilio 帐户提供电话号码

成功验证后，我们应该在仪表板上找到帐户详细信息，如图 11-17 所示。

![A448765_1_En_11_Fig17_HTML.jpg](img/A448765_1_En_11_Fig17_HTML.jpg)

图 11-17.

Twilio 仪表板上的帐户详细信息

注意

出于安全原因，我已对屏幕截图中的安全信息进行了遮盖。

导航到 [`www.twilio.com/console/phone-numbers/incoming`](https://www.twilio.com/console/phone-numbers/incoming) 创建一个 Twilio 帐户并将其与电话号码关联，如图 11-18 所示。

![A448765_1_En_11_Fig18_HTML.jpg](img/A448765_1_En_11_Fig18_HTML.jpg)

图 11-18.

Twilio 电话号码仪表板

单击“开始使用”按钮以访问图 11-19 中的屏幕。

![A448765_1_En_11_Fig19_HTML.jpg](img/A448765_1_En_11_Fig19_HTML.jpg)

图 11-19.

Twilio 电话号码入门



点击“获取你的第一个 Twilio 电话号码”选项，这将创建一个 Twilio 电话号码，如图 11-20 所示。

![A448765_1_En_11_Fig20_HTML.jpg](img/A448765_1_En_11_Fig20_HTML.jpg)

图 11-20.

已分配的 Twilio 电话号码

点击“选择此号码”选项，将出现一个确认对话框，如图 11-21 所示。

![A448765_1_En_11_Fig21_HTML.jpg](img/A448765_1_En_11_Fig21_HTML.jpg)

图 11-21.

Twilio 电话号码确认

现在，将账户 SID、身份验证令牌和电话号码存储在 `appsettings.json` 文件中，如代码清单 11-27 所示。

```
"AppSettings": {
"ApplicationTitle": "Automobile Service Center Application",
"AdminEmail": "asc.superuser@gmail.com",
"AdminName": "Admin",
"AdminPassword": "P@ssw0rd",
"EngineerEmail": "asc.superengineer@gmail.com",
"EngineerName": "Engineer",
"EngineerPassword": "P@ssw0rd",
"Roles": "Admin,User,Engineer",
"SMTPServer": "smtp.gmail.com",
"SMTPPort": "587",
"SMTPAccount": "autoservicenternew@gmail.com",
"SMTPPassword": "P@ssw0rd!@#",
"TwilioAccountSID": "XXXXXXXXXXXXXXXXXXXXXXXXX",
"TwilioAuthToken": "e3XXXXXXXXXXXXXXXXXXXXXXXXX",
"TwilioPhoneNumber": "+12108019873"
},
代码清单 11-27.
appsettings.json 文件中的 Twilio 配置
```

注意

为了保护本书的完整性，我已对代码中的安全信息进行了脱敏处理。在实际应用中，这些信息应为实际值。

修改 `ApplicationSettings` 类，使其包含来自 `appsettings.json` 的 Twilio 属性，如代码清单 11-28 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
namespace ASC.Web.Configuration
{
public class ApplicationSettings
{
public string ApplicationTitle { get; set; }
public string AdminEmail { get; set; }
public string AdminName { get; set; }
public string AdminPassword { get; set; }
public string EngineerEmail { get; set; }
public string EngineerName { get; set; }
public string EngineerPassword { get; set; }
public string Roles { get; set; }
public string SMTPServer { get; set; }
public int SMTPPort { get; set; }
public string SMTPAccount { get; set; }
public string SMTPPassword { get; set; }
public string TwilioAccountSID { get; set; }
public string TwilioAuthToken { get; set; }
public string TwilioPhoneNumber { get; set; }
}
}
代码清单 11-28.
包含 Twilio 配置属性的更新后 ApplicationSettings 类
```

下一步，在 `ASC.Web` 项目上安装 Twilio NuGet 包，如图 11-22 所示。

![A448765_1_En_11_Fig22_HTML.jpg](img/A448765_1_En_11_Fig22_HTML.jpg)

图 11-22.

向 ASC.Web 项目安装 Twilio NuGet 包

现在，更新 `ASC.Web` 项目 `Service` 文件夹中的 `AuthMessageSender` 类，以包含 `SendSmsAsync` 方法，如代码清单 11-29 所示。`SendSmsAsync` 将接受两个参数：需要发送短信的号码以及短信内容本身。然后，该方法将创建一个 `TwilioClient`，并使用 `appsettings.json` 文件中的 `AccountSID` 和 `AuthToken` 配置值调用其 `Init` 方法。最后，它将调用 Twilio 的 `MessageResource.CreateAsync` 方法来发送消息。发件人电话号码通过配置值传递给 `CreateAsync` 方法。

```
using ASC.Web.Configuration;
using MailKit.Net.Smtp;
using Microsoft.Extensions.Options;
using MimeKit;
using System.Threading.Tasks;
using Twilio;
using Twilio.Rest.Api.V2010.Account;
using Twilio.Types;
namespace ASC.Web.Services
{
public class AuthMessageSender : IEmailSender, ISmsSender
{
private IOptions _settings;
public AuthMessageSender(IOptions settings)
{
_settings = settings;
}
public async Task SendEmailAsync(string email, string subject, string message)
{
var emailMessage = new MimeMessage();
emailMessage.From.Add(new MailboxAddress(_settings.Value.SMTPAccount));
emailMessage.To.Add(new MailboxAddress(email));
emailMessage.Subject = subject;
emailMessage.Body = new TextPart("plain") { Text = message };
using (var client = new SmtpClient())
{
await client.ConnectAsync(_settings.Value.SMTPServer, _settings.Value.SMTPPort, false);
await client.AuthenticateAsync(_settings.Value.SMTPAccount, _settings.Value.SMTPPassword);
await client.SendAsync(emailMessage);
await client.DisconnectAsync(true);
}
}
public async Task SendSmsAsync(string number, string message)
{
TwilioClient.Init(_settings.Value.TwilioAccountSID, _settings.Value.TwilioAuthToken);
var smsMessage = await MessageResource.CreateAsync(
to: new PhoneNumber(number),
from: new PhoneNumber(_settings.Value.TwilioPhoneNumber),
body: message);
}
}
}
代码清单 11-29.
SendSmsAsync 方法
```

确保在 `Startup` 类的 `ConfigureServices` 方法中解析 `ISmsSender` 依赖项，如代码清单 11-30 所示。

```
services.AddTransient();
代码清单 11-30.
解析 ISmsSender 的依赖项
```

我们将更新 `ServiceRequestController`，使其构造函数中注入 `ISmsSender` 依赖项，如代码清单 11-31 所示。

```
private readonly IServiceRequestOperations _serviceRequestOperations;
private readonly IServiceRequestMessageOperations _serviceRequestMessageOperations;
private readonly IConnectionManager _signalRConnectionManager;
private readonly IMapper _mapper;
private readonly IMasterDataCacheOperations _masterData;
private readonly UserManager _userManager;
private readonly IEmailSender _emailSender;
private readonly IOptions _options;
private readonly IOnlineUsersOperations _onlineUsersOperations;
private readonly ISmsSender _smsSender;
public ServiceRequestController(IServiceRequestOperations operations,
IServiceRequestMessageOperations messageOperations,
IConnectionManager signalRConnectionManager,
IMapper mapper,
IMasterDataCacheOperations masterData,
UserManager userManager,
IEmailSender emailSender,
IOptions options,
IOnlineUsersOperations onlineUsersOperations,
ISmsSender smsSender)
{
_serviceRequestOperations = operations;
_serviceRequestMessageOperations = messageOperations;
_signalRConnectionManager = signalRConnectionManager;
_mapper = mapper;
_masterData = masterData;
_userManager = userManager;
_emailSender = emailSender;
_onlineUsersOperations = onlineUsersOperations;
_options = options;
_smsSender = smsSender;
}
代码清单 11-31.
将 ISmsSender 依赖项注入 ServiceRequestController 类
```

在 `ServiceRequestController` 中创建一个名为 `SendSmsAndWebNotifications` 的私有方法，如代码清单 11-32 所示。此方法向客户发送实际通知。要发送短信通知，我们将使用客户的电话号码和状态变更消息调用 `SendSmsAsync` 方法。

```
private async Task SendSmsAndWebNotifications(ServiceRequest serviceRequest)
{
// 发送短信通知
var phoneNumber = (await _userManager.FindByEmailAsync(serviceRequest.PartitionKey)).PhoneNumber;
if (!string.IsNullOrWhiteSpace(phoneNumber)) {
await _smsSender.SendSmsAsync(string.Format("+91{0}", phoneNumber),
string.Format("服务请求状态已更新为 {0}", serviceRequest.Status));
}
}
代码清单 11-32.
SendSmsAndWebNotifications 方法
```



最后，更新 `UpdateServiceRequestDetails` POST 操作，使其包含对 `SendSmsAndWebNotifications` 方法的调用，如清单 11-33 所示。我们将使用 `isServiceRequestStatusUpdated` 标志来跟踪服务请求状态的变化。根据该标志，我们将通过传递上下文中的 `ServiceRequest` 对象来调用 `SendSmsAndWebNotifications` 方法。

```
[HttpPost]
public async Task UpdateServiceRequestDetails(UpdateServiceRequestViewModel serviceRequest)
{
var originalServiceRequest = await _serviceRequestOperations.GetServiceRequestByRowKey(serviceRequest.RowKey);
originalServiceRequest.RequestedServices = serviceRequest.RequestedServices;
var isServiceRequestStatusUpdated = false;
// 仅当用户角色为管理员或工程师时才更新状态
// 或者，如果状态仅为“待客户审批”，客户也可以更新状态
if (HttpContext.User.IsInRole(Roles.Admin.ToString()) ||
HttpContext.User.IsInRole(Roles.Engineer.ToString()) ||
(HttpContext.User.IsInRole(Roles.User.ToString()) && originalServiceRequest.Status == Status.PendingCustomerApproval.ToString()))
{
if (originalServiceRequest.Status != serviceRequest.Status)
{
isServiceRequestStatusUpdated = true;
}
originalServiceRequest.Status = serviceRequest.Status;
}
// 仅当用户角色为管理员时才更新服务工程师字段
if (HttpContext.User.IsInRole(Roles.Admin.ToString()))
{
originalServiceRequest.ServiceEngineer = serviceRequest.ServiceEngineer;
}
await _serviceRequestOperations.UpdateServiceRequestAsync(originalServiceRequest);
if(HttpContext.User.IsInRole(Roles.Admin.ToString()) ||
HttpContext.User.IsInRole(Roles.Engineer.ToString()) || originalServiceRequest.Status == Status.PendingCustomerApproval.ToString())
{
await _emailSender.SendEmailAsync(originalServiceRequest.PartitionKey,
"您的服务请求即将完成！！！",
"请访问 ASC 应用程序并查看您的服务请求。");
}
if (isServiceRequestStatusUpdated)
{
await SendSmsAndWebNotifications(originalServiceRequest);
}
return RedirectToAction("ServiceRequestDetails", "ServiceRequest",
new { Area = "ServiceRequests", Id = serviceRequest.RowKey });
}
清单 11-33.
更新后的 UpdateServiceRequestDetails 操作
```

运行应用程序并以管理员身份登录。导航到任意服务请求详细信息视图并更改状态。客户应收到一条短信，如图 11-23 所示。

![A448765_1_En_11_Fig23_HTML.jpg](img/A448765_1_En_11_Fig23_HTML.jpg)

图 11-23.

手机上收到的短信 注意

我已在所有电话号码前添加了 +91，因为我正在使用印度移动运营商发行的手机号码测试此功能。对于美国手机号码，我们必须使用 +1。

我们在整个演示中使用了 Twilio 的免费账户。对于实际生产环境，建议从 Twilio 获取订阅并相应使用。

### 使用 SignalR 为客户启用 Web 通知

现在我们将致力于为服务请求状态更改启用 Web 通知。主要地，如果客户在事件发生时处于汽车服务中心应用程序中（在应用程序的任何屏幕上），我们将向其发送通知（我们不会将通知消息存储在 Azure 存储中）。更新 `ServiceRequestController` 中的 `SendSmsAndWebNotifications` 私有方法，如清单 11-34 所示。

```
private async Task SendSmsAndWebNotifications(ServiceRequest serviceRequest)
{
// 发送短信通知
var phoneNumber = (await _userManager.FindByEmailAsync(serviceRequest.PartitionKey)).PhoneNumber;
if (!string.IsNullOrWhiteSpace(phoneNumber)) {
await _smsSender.SendSmsAsync(string.Format("+91{0}", phoneNumber),
string.Format("服务请求状态已更新为 {0}", serviceRequest.Status));
}
// 获取客户名称
var customerName = (await _userManager.FindByEmailAsync(serviceRequest.PartitionKey)).UserName;
// 发送 Web 通知
_signalRConnectionManager.GetHubContext()
.Clients
.User(customerName)
.publishNotification(new
{
status = serviceRequest.Status
});
}
清单 11-34.
更新后的 SendSmsAndWebNotifications 方法
```

我们将使用 Materialize CSS 的功能发现概念来向最终用户显示气泡通知。（尽管功能发现用于向用户展示新功能，但我们将使用相同的概念来显示通知。）我们必须在 `_SecureLayout.cshtml` 中包含点击目标 HTML，如清单 11-35 所示，该 HTML 默认是隐藏的。该 HTML 包含带有 `{$}` 占位符的静态文本，该占位符将由来自服务器的推送通知数据填充。

```

状态已更新！！！
您的服务请求状态已更改为 {$}。

清单 11-35.
点击目标 HTML 代码
```

最后，我们必须创建一个客户端 JQuery 函数，该函数将在向客户端广播消息时由 SignalR 集线器调用。在 `_SecureLayout.cshtml` 中创建 `showNotification` JQuery 函数，如清单 11-36 所示，并通过将其分配给 `publishNotification` 代理来将其与集线器关联。`showNotification` 方法从推送通知中获取数据，将 `{$}` 占位符替换为数据，移除 `hide` 类，最后调用 Materialize CSS 的 `tapTarget` JQuery 扩展，并将 `open` 作为参数来显示通知气泡。通知将显示 5 秒；之后将通过使用相同的 `tapTarget` 方法执行关闭操作来关闭它。最后，点击目标在 HTML 中被隐藏。

```
$.connection.serviceMessagesHub.client.publishNotification = showNotification;
function showNotification(data) {
var notificationText = $('.divNotification').html();
$('.divNotification').html(notificationText.replace('{$}', data.status));
$('.tap-target').removeClass('hide');
$('.tap-target').tapTarget('open');
setTimeout(function () {
$('.tap-target').tapTarget('close');
$('.tap-target').addClass('hide');;
}, 5000);
};
清单 11-36.
用于显示点击目标通知的 JQuery 代码
```

运行应用程序，并在两个不同的浏览器中分别以管理员和客户身份登录。让管理员将服务请求状态更改为任意值。客户应看到如图 11-24 所示的通知。

![A448765_1_En_11_Fig24_HTML.jpg](img/A448765_1_En_11_Fig24_HTML.jpg)

图 11-24.

服务请求状态更改的 Web 通知

## 向客户通知促销活动

汽车服务中心在其传统营销策略中面临的一个重要挑战是，无法有效地向客户推广折扣和优惠。我们将通过提供一种直观的方式，通过汽车服务中心应用程序展示所有折扣、优惠和促销活动来解决这一挑战。在本节中，我们将为应用程序构建一个促销功能。管理员用户将能够不时输入促销优惠，客户将收到这些优惠的 Web 通知。将为管理员和客户开发一个通用视图，以便他们可以浏览所有促销优惠。



### 构建促销活动功能

我们将首先在 `ASC.Models` 项目的 Models 文件夹中创建一个 `Promotion` 实体类，它将作为一个 Azure 存储实体，如清单 11-37 所示。它包含 `Header` 和 `Content` 属性，这些属性将保存显示为促销活动标题和正文内容的文本。`Promotion` 实体将 `type` 作为参数，并将其用作 PartitionKey；该类型可以表示各种促销活动类型，例如折扣或优惠券。

```
using ASC.Models.BaseTypes;
using System;
namespace ASC.Models.Models
{
public class Promotion : BaseEntity
{
public Promotion() { }
public Promotion(string type)
{
this.RowKey = Guid.NewGuid().ToString();
this.PartitionKey = type;
}
public string Header { get; set; }
public string Content { get; set; }
}
}
清单 11-37.
Promotion 实体
```

现在，我们将在 `ASC.Business` 项目的 `Interfaces` 文件夹中创建 `IPromotionOperations`，如清单 11-38 所示。此接口将用于 `Promotion` 实体上所有与 Azure 存储相关的操作。

```
using ASC.Models.Models;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
namespace ASC.Business.Interfaces
{
public interface IPromotionOperations
{
Task CreatePromotionAsync(Promotion promotion);
Task UpdatePromotionAsync(string rowKey, Promotion promotion);
Task> GetAllPromotionsAsync();
}
}
清单 11-38.
IPromotionOperations 接口
```

在 `ASC.Business` 项目中创建一个名为 `PromotionOperations` 的类，如清单 11-39 所示。我们将在 `PromotionOperations` 类上实现 `IPromotionOperations`。`CreatePromotionAsync` 方法用于创建促销活动，`UpdatePromotionAsync` 方法根据 `RowKey` 更新促销活动。`GetAllPromotionsAsync` 方法将返回所有促销活动。

```
using ASC.Business.Interfaces;
using ASC.DataAccess.Interfaces;
using ASC.Models.Models;
using System.Linq;
using System.Threading.Tasks;
using System;
using System.Collections.Generic;
namespace ASC.Business
{
public class PromotionOperations : IPromotionOperations
{
private readonly IUnitOfWork _unitOfWork;
public PromotionOperations(IUnitOfWork unitOfWork)
{
_unitOfWork = unitOfWork;
}
public async Task CreatePromotionAsync(Promotion promotion)
{
using (_unitOfWork)
{
await _unitOfWork.Repository().AddAsync(promotion);
_unitOfWork.CommitTransaction();
}
}
public async Task> GetAllPromotionsAsync()
{
var promotions = await _unitOfWork.Repository().FindAllAsync();
return promotions.ToList();
}
public async Task UpdatePromotionAsync(string rowKey, Promotion promotion)
{
var originalPromotion = await _unitOfWork.Repository().FindAsync(promotion.PartitionKey, rowKey);
if(originalPromotion != null)
{
originalPromotion.Header = promotion.Header;
originalPromotion.Content = promotion.Content;
originalPromotion.IsDeleted = promotion.IsDeleted;
}
using (_unitOfWork)
{
await _unitOfWork.Repository().UpdateAsync(originalPromotion);
_unitOfWork.CommitTransaction();
}
return originalPromotion;
}
}
}
清单 11-39.
PromotionOperations 类
```

通过在 `Startup` 类的方法中将 `PromotionOperations` 添加到 `IServiceCollection` 来解析 `ASC.Web` 项目中的依赖关系，如清单 11-40 所示。

```
services.AddScoped();
清单 11-40.
解析 IPromotionOperations 的依赖关系
```

在继续创建控制器操作和视图之前，我们将更新 `ASC.Web` 项目中的 `Navigation.json` 文件，以包含促销活动左侧导航菜单项，如清单 11-41 所示。此促销活动菜单项将包含创建新促销活动和查看所有活动促销活动的选项。

```
{
"DisplayName": "促销活动",
"MaterialIcon": "inbox",
"Link": "",
"IsNested": true,
"Sequence": 4,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": [
{
"DisplayName": "新建促销活动",
"MaterialIcon": "insert_invitation",
"Link": "/Promotions/Promotions/Promotion",
"IsNested": false,
"Sequence": 1,
"UserRoles": [ "Admin" ],
"NestedItems": []
},
{
"DisplayName": "所有促销活动",
"MaterialIcon": "search",
"Link": "/Promotions/Promotions/Promotions",
"IsNested": false,
"Sequence": 2,
"UserRoles": [ "User", "Engineer", "Admin" ],
"NestedItems": []
}
]
},
清单 11-41.
促销活动左侧导航菜单项

我们将在 `ASC.Web` 项目中创建一个名为 `Promotions` 的新区域，并创建相应的 Controllers、Views 和 `Models` 文件夹，如图 11-25 所示。

![A448765_1_En_11_Fig25_HTML.jpg](img/A448765_1_En_11_Fig25_HTML.jpg)

图 11-25.
Promotions 区域文件夹结构 注意

确保将 `_ViewImports.cshtml` 放置在 `Promotions` 区域的根目录下（就像在其他区域中一样）。

我们将创建名为 `PromotionsViewModel` 和 `PromotionViewModel` 的新视图模型，控制器和视图将使用它们来显示促销活动列表以及添加/更新新的/现有的促销活动。在 `ASC.Web` 项目的 `Promotions` 区域的 `Models` 文件夹下创建一个 `PromotionsViewModel` 类，如清单 11-42 所示。

```
using System.Collections.Generic;
namespace ASC.Web.Areas.Promotions.Models
{
public class PromotionsViewModel
{
public List Promotions { get; set; }
public PromotionViewModel PromotionInContext { get; set; }
public bool IsEdit { get; set; }
}
}
清单 11-42.
PromotionsViewModel 类
```

在 `ASC.Web` 项目的 `Promotions` 区域的 `Models` 文件夹下创建一个 `PromotionViewModel` 类，如清单 11-43 所示。

```
using System.ComponentModel.DataAnnotations;
namespace ASC.Web.Areas.Promotions.Models
{
public class PromotionViewModel
{
public string RowKey { get; set; }
public bool IsDeleted { get; set; }
[Required]
[Display(Name = "类型")]
public string PartitionKey { get; set; }
[Required]
[Display(Name = "标题")]
public string Header { get; set; }
[Required]
[Display(Name = "内容")]
public string Content { get; set; }
}
}
清单 11-43.
PromotionViewModel 类
```

注意

我们使用 `AutoMapper` 将业务模型映射到我们的 Web 视图模型。`AutoMapper` 是一个对象到对象的映射器，它使用流畅的配置 API 来定义对象到对象的映射策略。

在 `ASC.Web` 项目的 `Promotions` 区域的 `Models` 文件夹下创建一个名为 `MappingProfile` 的类，如清单 11-44 所示。它将包含 `Promotion` 实体和 `PromotionViewModel` 的 `AutoMapper` 映射。

```
using ASC.Models.Models;
using AutoMapper;
namespace ASC.Web.Areas.Promotions.Models
{
public class MappingProfile : Profile
{
public MappingProfile()
{
CreateMap();
CreateMap();
}
}
}
清单 11-44.
MappingProfile 类中的 AutoMapper 促销活动映射
```

注意

在 `MasterKeys` 枚举中添加 `PromotionType`，如清单 11-45 所示。这将用于预填充促销活动类型组合框。使用 `MasterKeys` 和 `MasterValues` 屏幕为 PromotionType 创建值（例如，折扣和优惠券）。

```
public enum MasterKeys
{
VehicleName, VehicleType, PromotionType
}
清单 11-45.
MasterKeys 枚举中的 PromotionType
```

现在，我们将在 `ASC.Web` 项目的 `Promotions` 区域中创建 `PromotionsController`，如清单 11-46 所示。所有依赖项都注入到 `PromotionsController` 的构造函数中，特别是用于对 `Promotion` 实体执行 Azure 存储操作的 `IPromotionOperations`，以及用于检索促销活动类型的 `IMasterDataCacheOperations`。



GET 操作从 Azure 存储中获取所有促销活动，并将促销列表映射到 `PromotionViewModel`。它还会从主数据缓存中获取 `PromotionType` 引用数据并将其保存，以便在视图中使用。最后，视图模型存储在会话中，并返回包含整合模型的 `Promotion.cshtml`。

POST 操作将首先检查 `ModelState`，如果存在任何错误，则将相同的模型连同错误信息返回给视图。如果 `ModelState` 验证通过，则根据操作模式，插入或更新 `Promotion` 实体。最后，控制权重定向到 GET 操作。

```
using Microsoft.AspNetCore.Mvc;
using ASC.Web.Controllers;
using ASC.Business.Interfaces;
using ASC.Web.Data;
using System.Linq;
using System.Threading.Tasks;
using AutoMapper;
using System.Collections.Generic;
using ASC.Utilities;
using ASC.Models.Models;
using System;
using ASC.Models.BaseTypes;
using ASC.Web.Areas.Promotions.Models;
namespace ASC.Web.Areas.Promotions.Controllers
{
[Area("Promotions")]
public class PromotionsController : BaseController
{
private readonly IPromotionOperations _promotionOperations;
private readonly IMapper _mapper;
private readonly IMasterDataCacheOperations _masterData;
public PromotionsController(IPromotionOperations promotionOperations,
IMapper mapper,
IMasterDataCacheOperations masterData)
{
_promotionOperations = promotionOperations;
_mapper = mapper;
_masterData = masterData;
}
[HttpGet]
public async Task Promotion()
{
var promotions = await _promotionOperations.GetAllPromotionsAsync();
var promotionsViewModel = _mapper.Map, List>(promotions);
// 获取所有主键并保存在 ViewBag 中，供 Select 标签使用
var masterData = await _masterData.GetMasterDataCacheAsync();
ViewBag.PromotionTypes = masterData.Values.Where(p => p.PartitionKey == MasterKeys.PromotionType.ToString()).ToList();
// 将所有促销活动保存在会话中
HttpContext.Session.SetSession("Promotions", promotionsViewModel);
return View(new PromotionsViewModel
{
Promotions = promotionsViewModel == null ? null : promotionsViewModel.ToList(),
IsEdit = false,
PromotionInContext = new PromotionViewModel()
});
}
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Promotion(PromotionsViewModel promotions)
{
promotions.Promotions = HttpContext.Session.GetSession>("Promotions");
if (!ModelState.IsValid)
{
return View(promotions);
}
var promotion = _mapper.Map(promotions.PromotionInContext);
if (promotions.IsEdit)
{
// 更新促销活动
await _promotionOperations.UpdatePromotionAsync(promotions.PromotionInContext.RowKey, promotion);
}
else
{
// 插入促销活动
promotion.RowKey = Guid.NewGuid().ToString();
await _promotionOperations.CreatePromotionAsync(promotion);
}
return RedirectToAction("Promotion");
}
}
}
清单 11-46.
PromotionsController 的 GET 和 POST 操作
```

`Promotion.cshtml` 视图将包含两个部分：一部分用于显示促销活动列表，另一部分用于显示特定促销活动的详细信息，如清单 11-47 所示。定义了一个 HTML 表格，所有促销活动都会在该表格中迭代并渲染。默认情况下，我们会在表格中显示类型、标题、是否已删除和编辑操作列。如果没有可用的促销活动，则会在表格中显示“无记录”消息。

视图的详细信息部分包含一个 `form` 标签，其中包含 `PartitionKey`（促销类型）、`Header`、Content 和 `IsDeleted` 标志等必需元素。我们还在表单内维护一个隐藏字段，用于在 POST 操作中标识 `RowKey`。

```
@model ASC.Web.Areas.Promotions.Models.PromotionsViewModel
@{
Layout = "_SecureLayout";
}

促销活动

@if (Model.Promotions != null)
{
@* 显示促销活动列表 *@

行键
类型
标题
内容
是否已删除
是否已删除
编辑

@foreach (var promotion in Model.Promotions)
{

@promotion.RowKey
@promotion.PartitionKey
@promotion.Header
@promotion.Content
@promotion.IsDeleted

mode_edit

}



}
else
{
@* 若无记录，则显示无记录消息 *@

无促销活动！！！

未找到促销活动，请向系统添加促销活动。

}

@* 详情部分 *@

促销详情

--请选择--

类型

是否已删除

创建
发送

重置

列表 11-47.
促销视图
```

`Promotion.cshtml` 视图还包含 JQuery 代码，如列表 11-48 所示，主要用于通过初始化 DataTables 并设置页面大小和长度选项来配置它。在 JQuery 代码中，我们还设置了 `DataTable` 所需的样式，并隐藏了 RowKey、Content 和 IsDeleted 列。我们将显示绿色勾选或红色叉号，而不是显示 `IsDeleted` 布尔标志。

我们还将处理 JQuery 中的重置按钮功能，通过该功能，用户的更改将被丢弃。最后，处理编辑点击事件，在该事件中，我们将使用处于编辑模式的促销信息填充详情部分。JQuery 代码还用于填充 RowKey 隐藏字段，该字段由 POST 操作用于标识正在编辑的实体。

```
@section Scripts{

$(document).ready(function () {
// 初始化 DataTable 以显示促销列表
var table = $('#tblPromotions').DataTable({
'pageLength': 3,
// 每页显示的记录数
'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, '全部']]
});
// 设置 DataTable 样式和下拉菜单中显示的记录数
$('#tblPromotions').css("width", "100%");
$('select[name="tblPromotions_length"]').material_select();
$("select[required]").css({ display: "block", position: 'absolute', visibility: 'hidden' });
// 初始化 Select
$('select').material_select();
// 获取列 API 对象
var rowKeyColumn = table.column(0);
rowKeyColumn.visible(false);
var contentColumn = table.column(3);
contentColumn.visible(false);
var isActiveColumn = table.column(4);
isActiveColumn.visible(false);
// 处理重置功能
$(document).on('click', '.reset', function () {
$('#formPromotion')[0].reset();
$('.btnSubmit').text('创建');
$('#IsEdit').val('False');
// 移除分区键禁用属性
$('#PromotionInContext_PartitionKey').material_select('destroy');
$('#PromotionInContext_PartitionKey').removeAttr('disabled');
$('#PromotionInContext_PartitionKey').material_select();
// 移除验证错误消息。
$('.validation-summary-valid').find("ul").html('');
});
// 点击编辑图标时，用服务工程师的详细信息填充详情部分
$(document).on('click', '.edit', function () {
var promotion = $('#tblPromotions').DataTable().row($(this).parents('tr')).data();
$('#IsEdit').val('True');
// 映射行键
$('#PromotionInContext_RowKey').val(promotion[0]);
// 设置分区键下拉菜单并重新初始化 Material Select
$('#PromotionInContext_PartitionKey').material_select('destroy');
$('#PromotionInContext_PartitionKey option:contains(' + promotion[1] + ')').prop('selected', true);
$('#PromotionInContext_PartitionKey').material_select();
// 映射标题
$('#PromotionInContext_Header').val(promotion[2]);
$('#PromotionInContext_Header').addClass('valid');
// 映射内容
$('#PromotionInContext_Content').val(promotion[3]);
$('#PromotionInContext_Content').addClass('valid');
// 映射 IsActive
$('#PromotionInContext_IsDeleted').prop('checked', promotion[4] === 'True' ? true : false);
$('.btnSubmit').text('保存');
Materialize.updateTextFields();
});
});

}
列表 11-48.
促销视图上的 JQuery 代码
```

运行应用程序并以管理员身份登录。您应该在左侧导航菜单中看到“新建促销”，如图 11-26 所示。

![A448765_1_En_11_Fig26_HTML.jpg](img/A448765_1_En_11_Fig26_HTML.jpg)

图 11-26.
左侧导航窗格中的促销菜单项

单击“新建促销”菜单项。您应该会看到所有现有促销，如图 11-27 所示。

![A448765_1_En_11_Fig27_HTML.jpg](img/A448765_1_En_11_Fig27_HTML.jpg)

图 11-27.
促销视图

在底部部分输入新促销并单击“创建”，如图 11-28 所示。

![A448765_1_En_11_Fig28_HTML.jpg](img/A448765_1_En_11_Fig28_HTML.jpg)

图 11-28.
创建新促销

我们应该在促销列表的顶部部分看到新创建的促销，如图 11-29 所示。

![A448765_1_En_11_Fig29_HTML.jpg](img/A448765_1_En_11_Fig29_HTML.jpg)

图 11-29.
促销列表中新增的促销

现在我们将编辑一个现有促销，详细信息将显示在详情部分，如图 11-30 所示。

![A448765_1_En_11_Fig30_HTML.jpg](img/A448765_1_En_11_Fig30_HTML.jpg)

图 11-30.
更新现有促销

编辑记录并单击“保存”。更新后的记录将显示在促销列表中，如图 11-31 所示。

![A448765_1_En_11_Fig31_HTML.jpg](img/A448765_1_En_11_Fig31_HTML.jpg)

图 11-31.
促销列表中更新后的促销

如果我们查看 Promotion Azure 表，创建的实体将被持久化，如图 11-32 所示。

![A448765_1_En_11_Fig32_HTML.jpg](img/A448765_1_En_11_Fig32_HTML.jpg)

图 11-32.
Promotion Azure 存储表

### 向客户显示促销优惠

在本节中，我们将为客户创建一个视图，以便他们可以查看所有促销。在 `PromotionsController` 中创建 `Promotions` 操作，如列表 11-49 所示。此操作获取所有促销，根据 `IsDeleted` 标志进行过滤，并根据实体的 `Timestamp` 属性对结果进行排序。最后，`action` 方法将结果返回给 `Promotions.cshtml` 视图。

```
[HttpGet]
public async Task Promotions()
{
var promotions = await _promotionOperations.GetAllPromotionsAsync();
var filteredPromotions = new List();
if(promotions != null)
{
filteredPromotions = promotions.Where(p => !p.IsDeleted).OrderByDescending(p => p.Timestamp).ToList();
}
return View(filteredPromotions);
}
列表 11-49.
Promotions 操作
```

我们将创建 `Promotions.cshtml`，它将显示所有促销，如列表 11-50 所示。如果有任何促销，我们将使用 Materialize CSS 卡片样式按时间顺序显示它们。如果没有样式，将显示无促销消息。

```
@model IEnumerable
@{
Layout = "_SecureLayout";
}

促销活动

@if (Model != null && Model.Any())
{
foreach (var promotion in Model)
{
@* 显示促销列表 *@

@promotion.Header

@promotion.Content

}
}
else
{
@* 若无记录，则显示无记录消息 *@

无促销活动！！！

未找到促销活动。

}

@section Scripts{
}
列表 11-50.
促销视图
```

运行应用程序，以客户身份登录，然后导航到“所有促销”导航菜单项。应显示促销，如图 11-33 所示。

![A448765_1_En_11_Fig33_HTML.jpg](img/A448765_1_En_11_Fig33_HTML.jpg)

图 11-33.
促销视图



### 向客户启用新促销活动的 Web 通知

现在，我们将着手实现当管理员添加新促销活动时，向客户显示 Web 通知。每当添加新促销活动时，我们会在左侧导航菜单的“促销活动”菜单项上显示一个通知数字，并且该促销活动也会被追加到促销活动列表中。

注意

左侧导航菜单中显示的通知数字在屏幕刷新或导航到其他屏幕时不会持久保存。

第一步，我们需要将 SignalR 的 `IConnectionManager` 注入到 `PromotionsController` 中，如代码清单 11-51 所示。

```
private readonly IPromotionOperations _promotionOperations;
private readonly IMapper _mapper;
private readonly IMasterDataCacheOperations _masterData;
private readonly IConnectionManager _signalRConnectionManager;
public PromotionsController(IPromotionOperations promotionOperations,
IMapper mapper,
IMasterDataCacheOperations masterData,
IConnectionManager signalRConnectionManager)
{
_promotionOperations = promotionOperations;
_mapper = mapper;
_masterData = masterData;
_signalRConnectionManager = signalRConnectionManager;
}
代码清单 11-51.
将 IConnectionManager 依赖项注入到 PromotionsController 中
```

为了向所有 SignalR 客户端发送推送通知，我们需要更新 `Promotion` 的 POST 操作，如代码清单 11-52 所示。我们将获取 SignalR 集线器上下文，然后通过使用 `publishPromotion` 代理方法，并传入新添加的促销活动数据，向所有客户端发送推送通知。

```
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Promotion(PromotionsViewModel promotions)
{
promotions.Promotions = HttpContext.Session.GetSession>("Promotions");
if (!ModelState.IsValid)
{
return View(promotions);
}
var promotion = _mapper.Map(promotions.PromotionInContext);
if (promotions.IsEdit)
{
// 更新促销活动
await _promotionOperations.UpdatePromotionAsync(promotions.PromotionInContext.RowKey, promotion);
}
else
{
// 插入促销活动
promotion.RowKey = Guid.NewGuid().ToString();
await _promotionOperations.CreatePromotionAsync(promotion);
if (!promotion.IsDeleted)
{
// 向所有与新促销活动关联的客户端广播消息
_signalRConnectionManager.GetHubContext()
.Clients
.All
.publishPromotion(promotion);
}
}
return RedirectToAction("Promotion");
}
代码清单 11-52.
更新后的 Promotion 操作
```

现在，更新 `_SecureLayout.cshtml` 以包含一个默认隐藏的促销活动 HTML 模板，如代码清单 11-53 所示。该促销活动模板包含标题、内容和样式信息的占位符。每当从服务器收到推送通知时，我们使用 JQuery 代码检索促销活动模板，克隆它，然后用实际信息替换占位符信息。最后，我们将更新后的促销活动 div 前置到促销活动屏幕上。

```

{Header}

{Content}

代码清单 11-53.
新促销活动 HTML 模板
```

最后，我们将更新 `_SecureLayout.cshtml` 中的 JQuery 代码，将 `publishPromotion` 与 `showPromotion` JQuery 函数挂钩，如代码清单 11-54 所示。我们声明了 `counter` 变量，用于跟踪发布到客户端的促销活动更新次数。这个 `counter` 变量在 `showPromotion` 函数中递增。该函数还会获取我们之前定义的促销活动模板，并将 Header 和 Content 占位符替换为新添加的促销活动数据。该函数还会替换不同类型促销活动的样式，最后将其前置到促销活动 div 标签中。

```
$.connection.serviceMessagesHub.client.publishPromotion = showPromotion;
var counter = 0
function showPromotion(data) {
counter++;
var promotionTemplate = $('.promotionTemplate').clone().html();
promotionTemplate = promotionTemplate.replace('{Header}', data.Header);
promotionTemplate = promotionTemplate.replace('{Content}', data.Content);
promotionTemplate = promotionTemplate.replace('{Style}', data.PartitionKey == 'Discount' ? 'light-green darken-2' : 'light-blue darken-2');
// 将新添加的促销活动前置到促销活动视图中的 divPromotions 中。
$('.divPromotions').prepend(promotionTemplate);
// 在左侧导航菜单项上显示通知计数。
$('#ancrPromotions .badge').remove();
$('#ancrPromotions').prepend('' + counter + '');
};
代码清单 11-54.
showPromotion JQuery 函数
```

运行应用程序，并在不同的浏览器上分别以管理员和客户身份登录。让管理员使用“新建促销活动”屏幕添加一个促销活动。客户应在左侧导航的“促销活动”菜单项中看到通知，如图 11-34 所示。

![A448765_1_En_11_Fig34_HTML.jpg](img/A448765_1_En_11_Fig34_HTML.jpg)

图 11-34.

向客户显示的促销活动通知

如果客户位于促销活动屏幕上，他应该会看到左侧导航计数通知，以及与其他促销活动一起列出的新促销活动，如图 11-35 所示。

![A448765_1_En_11_Fig35_HTML.jpg](img/A448765_1_En_11_Fig35_HTML.jpg)

图 11-35.

包含新添加促销活动的促销活动视图



## 总结

本章伊始，您了解了企业与客户之间实时通信的重要性。实时通信使企业能够在正确的时间向客户传递正确的信息。它还有助于企业获得更深入的洞察，并进行强大的分析，从而为客户构建下一代功能。对于汽车服务中心应用而言，实时通信帮助服务工程师和客户交换服务请求信息。关于服务请求进度的实时通知，将帮助客户更了解其汽车的维修需求，并增强他们对汽车服务中心工作能力的信心。另一方面，实时通信帮助管理员和服务工程师及时联系客户，分享有关正在进行的服务请求的关键更新。

SignalR 是微软的一个开源库，为 ASP.NET 应用程序提供实时 Web 开发功能。您使用 SignalR 为我们的汽车服务中心应用构建了实时通信。SignalR 使用 Hubs API 将通知从服务器推送到客户端，并支持多种通道，例如 WebSocket、服务器发送事件和长轮询。旧版本的 SignalR 与 ASP.NET Core 平台不兼容，因此微软正在从头开始开发和交付一个版本，以支持 .NET Core 和 .NET Standard 的新功能。由于新版 SignalR 的稳定版本即将推出，您使用了预览版本（0.2.0-preview2-22683）来为我们的应用开发实时通信。

您为汽车服务中心应用安装并配置了 SignalR，并创建了相关的 Azure 实体、契约和操作类。服务请求详情视图及相应的控制器操作方法已更新，用于存储通知并将其推送到与特定服务请求关联的所有其他用户。服务请求详情视图的 HTML 已更新，以显示消息区域，用户可以在其中输入并向其他用户发送消息。相应的 JQuery 代码已更新，用于从 SignalR Hub 接收推送通知数据，进行处理，并在消息区域中显示。类似地，您实现了用户在线/离线状态显示功能；如果任何用户离开服务请求详情屏幕，其在该特定服务请求中的状态将变为离线，否则将被标记为在线用户。

来自 Twilio（一家基于云通信的公司）的 Twilio API，允许软件开发人员通过其 Web 服务 API 拨打和接听电话以及发送和接收短信。您使用 Twilio 在正在进行的服务请求状态发生变化时，从我们的汽车服务中心应用向客户发送短信通知。您更新了个人资料视图以捕获客户的电话号码，并将其保存到 Azure 表存储中。同样，您更新了服务请求详情视图，以便在服务请求状态发生变化时发送 Web 通知。您使用了 Materialize CSS 的功能发现，通过 Materialize CSS 的 tap target 样式来突出显示 Web 通知。

最后，您使汽车服务中心应用能够展示其促销优惠和折扣。您创建了一个 Azure 存储实体来存储所有促销优惠，并开发了相应的业务组件契约和实现。您还开发了一个新的促销屏幕，管理员可以使用它在系统中添加或管理促销活动。开发了一个通用视图，用于显示系统中所有有效的促销活动。当系统中添加新的促销活动时，会通过 SignalR Hub 发出 Web 通知，该通知会通过在促销左侧导航菜单上显示新的促销徽章来通知客户；促销屏幕也会更新为最新的促销详情。

## 参考

1.  [`www.youtube.com/watch?v=1TrttIkbs6c&t=96s`](https://www.youtube.com/watch%3Fv=1TrttIkbs6c%26t=96s)

# 12. 使用 GitHub 平台进行代码版本控制

随着我们进入软件开发的新时代，由于探索新业务机会的本质需要不同系统之间的协作与集成，业务需求的复杂性呈指数级增长。随着业务系统之间对连接性和潜在自动化的需求增加，管理和维护源代码变得日益复杂。版本控制系统在管理和跟踪源代码工件方面扮演着至关重要的角色。代码版本控制系统和工具的技术进步，不仅使软件开发更具弹性和效率，也为世界各地的人们开辟了新的全球协作机会，而无需担心源代码依赖关系。

版本控制系统（VCS）可以通过以下方式使项目自给自足：

*   它有助于有效地管理和维护大型团队间的代码仓库。
*   版本变更历史可用于比较和回退代码更改。
*   源代码的分支与合并有助于为不同的环境和发布维护不同版本的代码。
*   将代码工件和版本与特定的业务需求和缺陷关联起来，有助于轻松识别和追踪代码。

市场上有许多代码版本控制系统。一些流行的 VCS 包括 Git、Team Foundation Server 和 Subversion。Git 是最强大、最流行的版本控制系统之一，由 Linus Torvalds 于 2005 年创建。Git 的强大之处在于处理去中心化仓库：开发者可以在本地仓库上工作，当代码在该仓库中稳定后，开发者可以将代码推送到远程仓库。任何组织都可以拥有自己的基础设施并在内部管理 Git 仓库，或者订阅提供 Git 服务的在线提供商。

GitHub 是 Git 仓库的托管服务。除了提供源代码管理之外，GitHub 还提供协作功能，例如错误跟踪、功能请求、任务管理、Wiki 以及所有项目的访问控制。GitHub 对公共和开源项目免费使用。它还提供付费计划，以支持拥有无限私有仓库的开发者、团队和企业。GitHub 允许开发者复刻（fork）一个项目仓库，并从复刻项目的源代码创建自己的集中式仓库。从复刻的项目中，开发者可以修改代码，并向主项目发送包含更新代码的拉取请求（pull request），主项目所有者可以根据其决定将这些代码合并到主项目中。

在本章中，我们将使用 GitHub 平台对汽车服务中心的源代码进行版本控制。您将了解如何使用 Windows 中的 Git 命令来管理和对源代码进行版本控制。



## GitHub 入门

在本节中，我们将为汽车服务中心应用程序创建一个 GitHub 账户。账户创建完成后，我们将安装 GitHub for Windows 并对其进行配置，以便从命令行管理代码版本。

访问 GitHub.com 并注册一个新账户，如图 12-1 所示。

![A448765_1_En_12_Fig1_HTML.jpg](img/A448765_1_En_12_Fig1_HTML.jpg)

图 12-1.

在 GitHub.com 注册

GitHub 会提示您选择一个计划。目前，请保留为“无限公共仓库（免费）”。点击“继续”按钮，如图 12-2 所示。

![A448765_1_En_12_Fig2_HTML.jpg](img/A448765_1_En_12_Fig2_HTML.jpg)

图 12-2.

选择 GitHub 计划

下一步是输入关于开发者体验的初步信息，但这不是强制性的。点击“跳过此步骤”选项，如图 12-3 所示。

![A448765_1_En_12_Fig3_HTML.jpg](img/A448765_1_En_12_Fig3_HTML.jpg)

图 12-3.

GitHub.com 收集开发者体验信息

现在我们已经有了一个 GitHub 账户，可以通过下拉菜单选择“你的个人资料”来导航到我们的 GitHub 个人资料页面，如图 12-4 所示。

![A448765_1_En_12_Fig4_HTML.jpg](img/A448765_1_En_12_Fig4_HTML.jpg)

图 12-4.

在 GitHub.com 导航个人资料

由于我们还没有任何仓库，我们将看到一个空视图，如图 12-5 所示。

![A448765_1_En_12_Fig5_HTML.jpg](img/A448765_1_En_12_Fig5_HTML.jpg)

图 12-5.

GitHub 个人资料说明

我们需要验证用于创建账户的电子邮件地址。应该会收到一封来自 GitHub 的邮件，其中包含验证我们电子邮件地址的链接。点击该链接并验证电子邮件。

在个人资料视图中，导航到“仓库”选项卡。您应该会看到一条“无公共仓库”的消息，如图 12-6 所示。

![A448765_1_En_12_Fig6_HTML.jpg](img/A448765_1_En_12_Fig6_HTML.jpg)

图 12-6.

GitHub 仓库

点击“新建”按钮创建一个新的公共仓库。我们将使用此仓库来存储汽车服务中心应用程序的源代码。输入名称 `AutomobileServiceCenter.Core` 和仓库描述，然后点击“创建仓库”，如图 12-7 所示。

![A448765_1_En_12_Fig7_HTML.jpg](img/A448765_1_En_12_Fig7_HTML.jpg)

图 12-7.

为汽车服务中心源代码创建新仓库

仓库创建成功后，我们会找到 Git HTTPS 路径（ [`https://github.com/AutomobileServiceCenter/AutomobileServiceCenter.Core.git`](https://github.com/AutomobileServiceCenter/AutomobileServiceCenter.Core.git) ），我们将在本章后面使用它将代码从本地机器推送到这个远程仓库。我们还可以看到快速代码设置指南，如图 12-8 所示。

![A448765_1_En_12_Fig8_HTML.jpg](img/A448765_1_En_12_Fig8_HTML.jpg)

图 12-8.

GitHub 快速设置指南

现在，我们将在本地机器（Windows 环境）上设置 Git Bash。从 [`https://desktop.github.com/`](https://desktop.github.com/) 下载 GitHub for Windows 可执行文件。下载完成后，运行该可执行文件。

注意

成功安装后可能没有确认信息，但 Windows 桌面上会创建一个 GitHub 桌面图标。重新启动机器，一切应该就绪。

通过点击 Windows 桌面图标打开 GitHub Desktop。您应该会看到 GitHub Desktop 应用程序，如图 12-9 所示。

![A448765_1_En_12_Fig9_HTML.jpg](img/A448765_1_En_12_Fig9_HTML.jpg)

图 12-9.

GitHub Desktop 应用程序说明

我们不会使用 GitHub Desktop GUI 来管理汽车服务中心应用程序的源代码。我们将使用 Git 命令来执行所有必要的代码版本控制任务。本章的最后部分展示了如何使用 Visual Studio 执行相同的代码版本控制。这样，我们可以同时探索 Git 命令和 Visual Studio 与 GitHub 的交互。

## 管理本地 GitHub 凭据并向 GitHub 仓库添加协作者

在我们继续使用 Git Bash 并开始向 GitHub 仓库提交代码之前，请确保从 Windows 凭据管理器中删除缓存的 GitHub 凭据（如果有的话），如图 12-10 所示。这将确保我们在首次提交时显示登录提示（在登录提示中输入凭据后，它们将再次被凭据管理器缓存）。

![A448765_1_En_12_Fig10_HTML.jpg](img/A448765_1_En_12_Fig10_HTML.jpg)

图 12-10.

Windows 凭据管理器中缓存的 GitHub 凭据说明

我创建了一个名为 `AutomobileServiceCenterDev` 的新 GitHub 账户，它将用于模拟一个进行代码提交的开发用户。

我们需要将 `AutomobileServiceCenterDev` 账户添加为 `AutomobileServiceCenter.Core` 仓库的协作者之一。导航到“设置”选项卡，然后点击左侧导航菜单中的“协作者”，如图 12-11 所示。

![A448765_1_En_12_Fig11_HTML.jpg](img/A448765_1_En_12_Fig11_HTML.jpg)

图 12-11.

项目协作者

在搜索框中输入 `AutomobileServiceCenterDev` 并点击“添加协作者”，如图 12-12 所示。

![A448765_1_En_12_Fig12_HTML.jpg](img/A448765_1_En_12_Fig12_HTML.jpg)

图 12-12.

添加 AutomobileServiceCenterDev 为协作者

添加协作者后，一封电子邮件将发送到 `AutomobileServiceCenterDev` 的邮箱，他需要接受该邀请才能为仓库做出贡献。在他接受邀请之前，他无法在远程仓库上执行任何操作，并且他在协作者部分的状态将保持为“等待响应”，如图 12-13 所示。

![A448765_1_En_12_Fig13_HTML.jpg](img/A448765_1_En_12_Fig13_HTML.jpg)

图 12-13.

等待协作者响应

GitHub 发送给协作者的电子邮件将如图 12-14 所示。

![A448765_1_En_12_Fig14_HTML.jpg](img/A448765_1_En_12_Fig14_HTML.jpg)

图 12-14.

协作者电子邮件邀请

点击“查看邀请”按钮。然后继续接受邀请，如图 12-15 所示。

![A448765_1_En_12_Fig15_HTML.jpg](img/A448765_1_En_12_Fig15_HTML.jpg)

图 12-15.

接受协作者邀请

如果我们现在查看 `AutomobileServiceCenter.Core` 仓库中的“协作者”选项卡，应该会看到新添加的协作者处于活动状态，如图 12-16 所示。

![A448765_1_En_12_Fig16_HTML.jpg](img/A448765_1_En_12_Fig16_HTML.jpg)

图 12-16.

已激活的协作者说明

在我们开始将更改提交到公共仓库（在本例中为 AutomobileServiceCenter.Core）之前，我们必须确保 `appsettings.json` 配置文件中不存在安全信息（例如密码或密钥）。将安全设置替换为占位符（例如 ##########）。

## 使用 Git Bash 管理汽车服务中心源代码



### 创建源代码并提交到本地 Git 仓库

在 Windows 搜索中搜索 Git Bash 以打开 Git Bash，如图 12-17 所示。

![A448765_1_En_12_Fig17_HTML.jpg](img/A448765_1_En_12_Fig17_HTML.jpg)

图 12-17.

Git Bash

点击 Git Bash 选项打开一个 Bash shell，如图 12-18 所示。

![A448765_1_En_12_Fig18_HTML.jpg](img/A448765_1_En_12_Fig18_HTML.jpg)

图 12-18.

Git Bash shell

在 Bash shell 中导航到汽车服务中心项目位置，如图 12-19 所示。

![A448765_1_En_12_Fig19_HTML.jpg](img/A448765_1_En_12_Fig19_HTML.jpg)

图 12-19.

设置汽车服务中心项目位置

我们将创建一个本地 Git 仓库，如图 12-20 所示。

![A448765_1_En_12_Fig20_HTML.jpg](img/A448765_1_En_12_Fig20_HTML.jpg)

图 12-20.

创建本地 Git 仓库

为仓库设置 Git 用户本地配置，如图 12-21 所示。

![A448765_1_En_12_Fig21_HTML.jpg](img/A448765_1_En_12_Fig21_HTML.jpg)

图 12-21.

Git 用户配置

现在我们将添加一个 `.gitignore` 文件，我们可以配置该文件以排除某些文件夹和文件，使其不被提交到远程仓库。此功能在忽略 `bin`、`obj` 和 `packages` 文件夹时非常有用。运行 `touch` 命令，如图 12-22 所示，在 `ASC.Solution` 的根目录下创建一个 `.gitignore` 文件。

![A448765_1_En_12_Fig22_HTML.jpg](img/A448765_1_En_12_Fig22_HTML.jpg)

图 12-22.

创建 .gitignore 文件

使用任意文本编辑器（例如 Notepad++）将清单 12-1 所示的内容添加到 `.gitignore` 文件中。这些条目将忽略 `bin`、`obj` 和 `packages` 文件夹以及任何其他解决方案和用户文件。

```
*.suo
*.user
bin
obj
packages
清单 12-1.
gitignore 文件
```

现在我们可以添加所有代码工件，以便暂存后续提交到远程 Git 仓库的 master 分支，如图 12-23 所示。

![A448765_1_En_12_Fig23_HTML.jpg](img/A448765_1_En_12_Fig23_HTML.jpg)

图 12-23.

添加所有文件以暂存 Git 提交

我们可以检查 master 分支上所有文件的状态，如图 12-24 所示。

![A448765_1_En_12_Fig24_HTML.jpg](img/A448765_1_En_12_Fig24_HTML.jpg)

图 12-24.

Git 状态

现在我们将更改提交到本地仓库的 master 分支，如图 12-25 所示。

![A448765_1_En_12_Fig25_HTML.jpg](img/A448765_1_En_12_Fig25_HTML.jpg)

图 12-25.

将更改提交到 Git 本地仓库

### 创建源代码并推送到远程 Git 仓库

我们将创建一个名为 `origin` 的远程句柄，指向 [`https://github.com/AutomobileServiceCenter/AutomobileServiceCenter.Core.git`](https://github.com/AutomobileServiceCenter/AutomobileServiceCenter.Core.git)，如图 12-26 所示，这样从现在起，我们始终可以使用 `origin` 这个名称来引用该远程仓库。

![A448765_1_En_12_Fig26_HTML.jpg](img/A448765_1_En_12_Fig26_HTML.jpg)

图 12-26.

添加名为 origin 的远程仓库

最后，我们将提交从本地 master 分支推送到名为 `origin` 的远程仓库，如图 12-27 所示。

注意

由于我们移除了凭据缓存，在首次推送到远程仓库时，系统会提示我们登录 GitHub。

![A448765_1_En_12_Fig27_HTML.jpg](img/A448765_1_En_12_Fig27_HTML.jpg)

图 12-27.

将更改推送到远程仓库

成功登录后，所有更改都会被推送到远程仓库，如图 12-28 所示。

注意

如果登录不成功或用户未获得授权，bash 上将显示“无法访问 403”错误消息。

![A448765_1_En_12_Fig28_HTML.jpg](img/A448765_1_En_12_Fig28_HTML.jpg)

图 12-28.

成功将 Git 推送到远程仓库

如果我们转到 GitHub 上的 `AutomobileServiceCenter.Core` 仓库，应该会看到所有代码都已在该仓库中可用。同时还会显示用户 `AutomobileServiceCenterDev` 使用注释“Initial Commit”进行了提交。

![A448765_1_En_12_Fig29_HTML.jpg](img/A448765_1_En_12_Fig29_HTML.jpg)

图 12-29.

GitHub 仓库中的最新代码



### 源代码的分支与合并

我们在 `AutomobileServiceCenter.Core` 仓库的 master 分支中拥有最新代码。在大型项目中，我们无法将所有代码库都维护在一个分支中。例如，假设代码的版本 1（v1）已从 master 分支部署到生产环境，而开发人员开始着手开发应用程序的版本 2（v2）。再假设生产环境突然出现问题，我们必须立即提供热修复。在这种情况下，我们无法从 master 分支推送构建版本到生产环境，因为它包含了 V2 的未完成工作，因此我们会遇到障碍。所以，始终建议设置一个 master 分支和多个其他分支，以支持发布和持续开发，并根据发布计划进行相应的合并。

对于汽车服务中心应用程序，我们将创建一个 Dev 分支，所有开发人员都将在此分支上工作。当我们决定推送生产构建版本时，必须将 dev 分支合并到 master 分支，并从 master 分支获取构建版本。

我们将从现有的 master 分支创建一个 dev 分支，如图 12-30 所示。

![A448765_1_En_12_Fig30_HTML.jpg](img/A448765_1_En_12_Fig30_HTML.jpg)

图 12-30.

本地 Dev 分支

现在，我们将新创建的 dev 分支推送到远程仓库，如图 12-31 所示。

![A448765_1_En_12_Fig31_HTML.jpg](img/A448765_1_En_12_Fig31_HTML.jpg)

图 12-31.

将 dev 分支推送到远程仓库

我们可以检查 GitHub 仓库并查看 dev 分支，如图 12-32 所示。

![A448765_1_En_12_Fig32_HTML.jpg](img/A448765_1_En_12_Fig32_HTML.jpg)

图 12-32.

GitHub 仓库中的 Dev 分支

master 和 dev 分支都指向相同版本的代码，如图 12-33 所示。

![A448765_1_En_12_Fig33_HTML.gif](img/A448765_1_En_12_Fig33_HTML.gif)

图 12-33.

master 和 dev 分支的状态

现在，假设其他开发人员向 dev 分支添加了一个 `README` 文件，如图 12-34 和 12-35 所示。在 dev 分支的上下文中，我们可以单击“添加 README”按钮，向现有代码添加一个 README 文档。

![A448765_1_En_12_Fig35_HTML.jpg](img/A448765_1_En_12_Fig35_HTML.jpg)

图 12-35.

在 GitHub 仓库中向 README 文件添加内容

![A448765_1_En_12_Fig34_HTML.jpg](img/A448765_1_En_12_Fig34_HTML.jpg)

图 12-34.

在 GitHub 仓库中添加 README 文件

更新 `README` 文本后，输入提交的标题和描述，然后单击“提交新文件”。由于选择了“直接提交到 Dev 分支”选项，新文件将仅添加到 dev 分支，而不会添加到 master 分支，如图 12-36 所示。

![A448765_1_En_12_Fig36_HTML.jpg](img/A448765_1_En_12_Fig36_HTML.jpg)

图 12-36.

已提交到 dev 分支的 README 文件

分支的当前状态如图 12-37 所示。

![A448765_1_En_12_Fig37_HTML.gif](img/A448765_1_En_12_Fig37_HTML.gif)

图 12-37.

master 和 dev 分支的状态

现在，我们将把 dev 分支的最新代码（包含 README 文件）拉取到开发人员的机器上，如图 12-38 所示。首先，我们使用 `git fetch` 命令从远程仓库获取所有更改，并将其放入本地仓库的对象数据库中。在我们的例子中，dev 分支的所有更改都位于 `origin/dev` 远程跟踪分支中。然后，我们使用 `git merge` 命令将远程更改合并到本地。我们将 `origin/dev` 远程跟踪分支（从远程仓库获取的分支）与我们的本地 dev 分支合并。

![A448765_1_En_12_Fig38_HTML.jpg](img/A448765_1_En_12_Fig38_HTML.jpg)

图 12-38.

获取远程更改并将其合并到本地仓库

现在，假设开发人员在其本地机器上的 dev 分支中进行了代码更改。开发人员修改了 `appsettings.json` 文件中的 `ApplicationTitle` 条目，将其值从“Automobile Service Center Application”更改为“Automobile Service Center App”，如代码清单 12-2 所示。

```
"AppSettings": {
"ApplicationTitle": "Automobile Service Center App",
"AdminEmail": "#########################",
"AdminName": "Admin",
"AdminPassword": "###########",
"EngineerEmail": "#########################",
"EngineerName": "Engineer",
"EngineerPassword": "#########################",
"Roles": "Admin,User,Engineer",
"SMTPServer": "smtp.gmail.com",
"SMTPPort": "587",
"SMTPAccount": "#########################",
"SMTPPassword": "#########################",
"TwilioAccountSID": "#########################",
"TwilioAuthToken": "#########################",
"TwilioPhoneNumber": "#########################"
},
代码清单 12-2.
appsettings.json 文件
```

我们将把这个更改推送到远程仓库的 dev 分支，如图 12-39 所示。首先，我们将查看本地仓库的状态，然后将所有已修改/删除的文件添加到提交中。我们将再进行一次状态检查，以确认所有文件都已正确暂存以进行提交。最后，我们将执行提交，然后推送到远程 dev 分支。

![A448765_1_En_12_Fig39_HTML.jpg](img/A448765_1_En_12_Fig39_HTML.jpg)

图 12-39.

将更改从本地 dev 分支推送到远程 dev 分支

如果我们查看 GitHub 上 `AutomobileServiceCenter.Core` 仓库的提交历史，我们会找到最新的提交，如图 12-40 所示。

![A448765_1_En_12_Fig40_HTML.jpg](img/A448765_1_En_12_Fig40_HTML.jpg)

图 12-40.

GitHub 仓库中的 Dev 分支提交历史

所有分支的当前状态如图 12-41 所示。

![A448765_1_En_12_Fig41_HTML.gif](img/A448765_1_En_12_Fig41_HTML.gif)

图 12-41.

master 和 dev 分支的状态

现在，master 和 dev 分支处于不同版本，我们将把 dev 分支合并到 master 分支，以便 master 分支能够使用 dev 分支的所有更改进行更新。我们必须先检出 master 分支，然后将其与 dev 分支合并。最后，将 master 分支推送到 `origin`，如图 12-42 所示。

![A448765_1_En_12_Fig42_HTML.jpg](img/A448765_1_En_12_Fig42_HTML.jpg)

图 12-42.

将 dev 分支合并到 master 分支

如果我们转到 GitHub 上的 `AutomobileServiceCenter.Core` 仓库并浏览 master 分支，我们应该会看到最新的提交，如图 12-43 所示。

![A448765_1_En_12_Fig43_HTML.jpg](img/A448765_1_En_12_Fig43_HTML.jpg)

图 12-43.

GitHub 上的 Master 分支提交历史

所有分支的当前状态如图 12-44 所示。

![A448765_1_En_12_Fig44_HTML.gif](img/A448765_1_En_12_Fig44_HTML.gif)

图 12-44.

master 和 dev 分支的状态



### 从本地仓库撤销不需要的提交

现在假设开发者在某个文件中犯了错误，并意外地将更改提交到了本地分支（但从未将更改推送到远程仓库）。我们将了解如何将更改恢复到之前的版本。假设开发者在 `appsettings.json` 文件中犯了一个错误，如清单 12-3 所示。

```
"ApplicationTitle": "Automobile Service Center Appp",
清单 12-3.
应用程序标题错误
```

要找出自上次提交以来哪些文件被更改过，我们可以使用 `git diff` 命令，如图 12-45 所示。

![A448765_1_En_12_Fig45_HTML.jpg](img/A448765_1_En_12_Fig45_HTML.jpg)

图 12-45.

查找被修改的文件

开发者意外地提交了代码，如图 12-46 所示。

![A448765_1_En_12_Fig46_HTML.jpg](img/A448765_1_En_12_Fig46_HTML.jpg)

图 12-46.

向主仓库提交了一个不需要的更改

要找出提交中包含哪些文件，我们可以使用 `git show` 命令，如图 12-47 所示。

![A448765_1_En_12_Fig47_HTML.jpg](img/A448765_1_En_12_Fig47_HTML.jpg)

图 12-47.

查找提交中包含的文件

要将提交中的更改恢复到之前的状态，我们需要使用 `git reset` 命令，如图 12-48 所示。`--hard` 告诉 Git 丢弃这些更改。如果我们不想丢弃更改，应该使用 `--soft`。`HEAD∼1` 告诉 Git 移动到当前修订版本的前一个版本，这意味着撤销当前的提交。

![A448765_1_En_12_Fig48_HTML.jpg](img/A448765_1_En_12_Fig48_HTML.jpg)

图 12-48.

从本地分支撤销最新的提交

### 从远程仓库撤销不需要的提交

现在假设我们将一个错误的提交推送到了 GitHub 远程仓库，如图 12-49 所示。Settings Change 提交就是那个被错误推送到 master 分支的提交。

![A448765_1_En_12_Fig49_HTML.jpg](img/A448765_1_En_12_Fig49_HTML.jpg)

图 12-49.

远程仓库中不需要的提交

如果我们想从远程仓库撤销那个提交，可以使用 `git reset` 和 `push` 命令。

![A448765_1_En_12_Fig50_HTML.jpg](img/A448765_1_En_12_Fig50_HTML.jpg)

图 12-50.

在远程仓库撤销提交

如果我们现在检查 GitHub 上的 `AutomobileServiceCenter.Core` 仓库，会发现那个错误的提交已被撤销，如图 12-51 所示。

![A448765_1_En_12_Fig51_HTML.jpg](img/A448765_1_En_12_Fig51_HTML.jpg)

图 12-51.

GitHub 仓库中不需要的提交已被撤销

### 解决源代码中的合并冲突

现在我们将了解如何解决合并冲突。当一个开发者在本地仓库中更改了一个代码文件，而该文件也被另一个开发者更改并推送到了远程分支，那么在代码合并时就会发生冲突。当第一个开发者从同一分支获取最新代码时，系统会提示存在冲突。然后，开发者应决定要在代码库中保留哪些更改。

假设一个开发者将 `appsettings.json` 文件（其中应用程序标题设置为 ASC App）提交到了远程仓库的 dev 分支，如图 12-52 所示。

![A448765_1_En_12_Fig52_HTML.jpg](img/A448765_1_En_12_Fig52_HTML.jpg)

图 12-52.

第一位开发者提交了应用程序标题

与此同时，另一位开发者将 `appsettings.json` 文件的同一设置更改为 Automobile Service Center Application，如清单 12-4 所示。

```
"AppSettings": {
"ApplicationTitle": "Automobile Service Center Application",
"AdminEmail": "#########################",
"AdminName": "Admin",
"AdminPassword": "###########",
"EngineerEmail": "#########################",
"EngineerName": "Engineer",
"EngineerPassword": "#########################",
"Roles": "Admin,User,Engineer",
"SMTPServer": "smtp.gmail.com",
"SMTPPort": "587",
"SMTPAccount": "#########################",
"SMTPPassword": "#########################",
"TwilioAccountSID": "#########################",
"TwilioAuthToken": "#########################",
"TwilioPhoneNumber": "#########################"
},
清单 12-4.
appsettings.json 文件
```

当在 dev 分支上有本地更改的开发者尝试从远程源获取更改并将其与本地代码合并时，他会收到一个“操作已中止”的消息，如图 12-53 所示。

![A448765_1_En_12_Fig53_HTML.jpg](img/A448765_1_En_12_Fig53_HTML.jpg)

图 12-53.

由于冲突而中止合并

因此，在 dev 分支上有本地更改的开发者应首先暂存所有本地更改，然后从 dev 分支获取所有最新源代码，如图 12-54 所示。然后，开发者应解决所有冲突，最后将更改提交/推送到远程仓库。

注意

暂存会将工作目录中的进行中更改和已暂存更改保存到未完成更改的堆栈中。存储在堆栈中的更改可以在以后随时检索和应用。

![A448765_1_En_12_Fig54_HTML.jpg](img/A448765_1_En_12_Fig54_HTML.jpg)

图 12-54.

暂存本地更改并检索暂存的更改

我们需要通过查看源代码文件并选择要保留的适当内容来管理冲突。暂存的更改和上游更改如清单 12-5 所示。

```
"AppSettings": {
>>>>>> 暂存的更改
"AdminEmail": "#########################",
"AdminName": "Admin",
清单 12-5.
源代码文件中的冲突

通过更新冲突代码来提供解决方案，如清单 12-6 所示。

```
"AppSettings": {
"ApplicationTitle": "Automobile Service Center App",
"AdminEmail": "#########################",
"AdminName": "Admin",
清单 12-6.
解决源代码中的冲突

现在，我们可以将文件添加到提交中，并将更改推送到远程 `origin` 上的 dev 分支，如图 12-55 所示。

![A448765_1_En_12_Fig55_HTML.jpg](img/A448765_1_En_12_Fig55_HTML.jpg)

图 12-55.

将合并后的代码提交并推送到远程仓库

我们可以在 GitHub 上检查提交历史，应该会看到两个提交，如图 12-56 所示。

![A448765_1_En_12_Fig56_HTML.jpg](img/A448765_1_En_12_Fig56_HTML.jpg)

图 12-56.

GitHub 上的 dev 分支提交历史



现在我们将设置一个基于图形界面的工具来解决冲突。我们将使用 KDiff3 工具，这是一个开源的差异比较工具。从 [`https://sourceforge.net/projects/kdiff3/files/`](https://sourceforge.net/projects/kdiff3/files/) 下载并安装最新版本的 KDiff3。安装完成后，我们可以从 Windows 开始菜单打开 KDiff3 工具，其界面应如图 12-57 所示。

![A448765_1_En_12_Fig57_HTML.jpg](img/A448765_1_En_12_Fig57_HTML.jpg)

图 12-57.

KDiff3 工具

我们需要配置 Git，将 KDiff3 工具设为默认的差异比较工具。运行 `git config` 命令，如图 12-58 所示。

![A448765_1_En_12_Fig58_HTML.jpg](img/A448765_1_En_12_Fig58_HTML.jpg)

图 12-58.

使用 Git 配置 KDiff3 工具

让我们模拟之前处理过的合并冲突场景。这次我们将在 KDiff3 工具中合并冲突。使用 `git stash pop` 拉取本地更改后，我们需要使用 `git mergetool` 命令来打开 KDiff3，如图 12-59 所示。KDiff3 将打开文件比较视图，并显示相关文件，如图 12-60 所示。

![A448765_1_En_12_Fig60_HTML.jpg](img/A448765_1_En_12_Fig60_HTML.jpg)

图 12-60.

使用 KDiff3 工具解决冲突

![A448765_1_En_12_Fig59_HTML.jpg](img/A448765_1_En_12_Fig59_HTML.jpg)

图 12-59.

打开 KDiff3 工具解决冲突

现在我们可以使用快捷键，例如 Ctrl+1、Ctrl+2 或 Ctrl+3 来合并相应的更改，这些更改将立即反映在输出窗格中，如图 12-61 所示。

![A448765_1_En_12_Fig61_HTML.jpg](img/A448765_1_En_12_Fig61_HTML.jpg)

图 12-61.

在 KDiff3 中解决冲突

KDiff3 支持其他选项，如图 12-62 所示，这些选项可用于以不同的组合方式合并文件。

![A448765_1_En_12_Fig62_HTML.jpg](img/A448765_1_En_12_Fig62_HTML.jpg)

图 12-62.

KDiff3 提供的合并选项

合并完成后，保存文件并关闭 KDiff3 窗口。如果我们再次使用 `mergetool`，将会收到一条消息，提示没有待合并的文件，如图 12-63 所示。现在我们可以继续在 dev 分支上执行推送操作。

![A448765_1_En_12_Fig63_HTML.jpg](img/A448765_1_En_12_Fig63_HTML.jpg)

图 12-63.

检查待合并的文件

图 12-64 显示了 GitHub 上 `AutomobileServiceCenter.Core` 仓库中所有分支的状态。

![A448765_1_En_12_Fig64_HTML.gif](img/A448765_1_En_12_Fig64_HTML.gif)

图 12-64.

GitHub 上 master 和 dev 分支的状态

作为本节的最后一部分，当 master 和 dev 分支都有新的提交时，我们将合并这两个分支。让我们在 master 分支上更新并提交 `appsettings` 标题设置，如图 12-65 所示。

![A448765_1_En_12_Fig65_HTML.jpg](img/A448765_1_En_12_Fig65_HTML.jpg)

图 12-65.

更新 appsettings.json 并提交到 master 分支

现在 `AutomobileServiceCenter.Core` 仓库中分支的状态如图 12-66 所示。

![A448765_1_En_12_Fig66_HTML.gif](img/A448765_1_En_12_Fig66_HTML.gif)

图 12-66.

GitHub 上 master 和 dev 分支的状态

我们将尝试从 dev 分支获取所有更改，并将其合并到 master 分支。首先，我们检出 master 分支，然后使用 `git merge` 命令将其与 dev 分支合并，这将确保本地分支中的所有更改都被合并。接着，我们执行 `git fetch` 并与远程 `origin` 合并（这可能需要 KDiff3 来解决冲突），以确保我们获取所有远程提交并将其合并到本地 master 仓库中。最后，我们将更改提交并推送到远程 master 分支，如图 12-67 所示。

![A448765_1_En_12_Fig67_HTML.jpg](img/A448765_1_En_12_Fig67_HTML.jpg)

图 12-67.

master 和 dev 分支之间的高级合并 注意

在此演示中，dev 分支中只有一个文件（`appsettings.json`）需要与 master 分支合并。但在实际中，你可能会有不同的文件。

除了使用 `merge` 命令，我们还可以使用 `rebase` 命令，它执行相同的合并操作，但方式不同。使用 `rebase`，我们将修补其中一个分支的提交，然后将该修补程序重新应用到另一个分支的提交之上。此命令超出了本书的范围；你可以在 Git SCM 网站 [`https://git-scm.com`](https://git-scm.com) 上找到更多信息。

如果我们查看 GitHub 上的 `AutomobileServiceCenter.Core` 仓库，将会看到合并后的提交历史，如图 12-68 所示。

![A448765_1_En_12_Fig68_HTML.jpg](img/A448765_1_En_12_Fig68_HTML.jpg)

图 12-68.

GitHub 上 master 分支的提交历史

如果我们想查看特定文件的历史记录，可以使用 `git log` 命令，如图 12-69 所示。

![A448765_1_En_12_Fig69_HTML.jpg](img/A448765_1_En_12_Fig69_HTML.jpg)

图 12-69.

特定文件的版本历史 注意

如果我们想从系统中删除一个分支，可以使用 `git branch –d <分支名>` 命令。

默认情况下，`.gitignore` 文件不会检入到远程仓库。请使用 `git add .gitignore`，然后提交/推送更改到远程 origin。



## 在 Visual Studio 中使用 GitHub

上一节展示了如何借助 GitHub 仓库，使用 Git Bash 和 Git 命令来管理代码。在开发环境中，当我们没有提供图形用户界面来与 GitHub 仓库交互的复杂 IDE 时，Git Bash 是一个不错的选择。幸运的是，Visual Studio 与 GitHub 工具和命令具有良好的兼容性。本节将演示如何使用 Visual Studio IDE 执行 GitHub 操作。

打开 Visual Studio 并展开团队资源管理器，如图 12-70 所示。

![A448765_1_En_12_Fig70_HTML.jpg](img/A448765_1_En_12_Fig70_HTML.jpg)

图 12-70.

Visual Studio 团队资源管理器

在“本地 Git 仓库”部分点击“克隆”选项，并输入 `AutomobileServiceCenter.Core` 的 GIT URL（我们在设置 GitHub 仓库时获取的），如图 12-71 所示。

![A448765_1_En_12_Fig71_HTML.jpg](img/A448765_1_En_12_Fig71_HTML.jpg)

图 12-71.

克隆汽车服务中心 GitHub 仓库

解决方案克隆完成后，我们在 Git 仓库中可以看到 `ASC.Solution` 列表，如图 12-72 所示。

![A448765_1_En_12_Fig72_HTML.jpg](img/A448765_1_En_12_Fig72_HTML.jpg)

图 12-72.

本地 Git 仓库中的汽车服务中心解决方案

双击 `ASC.Solution`。你应该会看到项目的主屏幕，如图 12-73 所示。

![A448765_1_En_12_Fig73_HTML.jpg](img/A448765_1_En_12_Fig73_HTML.jpg)

图 12-73.

团队资源管理器中的 Git 项目主屏幕

在项目主屏幕上，我们可以执行多种操作，例如 `git push` 和 `fetch`、维护分支以及管理设置。首先，我们将通过导航到“设置”选项卡来设置用户设置，如图 12-74 所示。

![A448765_1_En_12_Fig74_HTML.jpg](img/A448765_1_En_12_Fig74_HTML.jpg)

图 12-74.

设置 Git 用户设置

导航到“全局设置”，并输入 `AutomobileServiceCenterDev` 的凭据，如图 12-75 所示。点击“更新”按钮。

![A448765_1_En_12_Fig75_HTML.jpg](img/A448765_1_En_12_Fig75_HTML.jpg)

图 12-75.

更新用户配置

我们可以在 Visual Studio 中打开 `ASC.Solution` 并浏览代码。我们可以通过使用“分支”选项卡来切换分支，如图 12-76 所示。我们需要双击分支以将焦点设置到该分支。

![A448765_1_En_12_Fig76_HTML.jpg](img/A448765_1_En_12_Fig76_HTML.jpg)

图 12-76.

团队资源管理器中的本地和远程分支

所有 Git 远程仓库操作均通过“同步”选项卡执行，如图 12-77 所示。

![A448765_1_En_12_Fig77_HTML.jpg](img/A448765_1_En_12_Fig77_HTML.jpg)

图 12-77.

团队资源管理器中的“同步”选项卡

现在，我们将了解如何在 Visual Studio 中进行代码更改并提交到 dev 分支。在 Visual Studio 中打开 `ASC.Solution`，并通过删除 `HomeController` 中的 `about` 操作以及从 `Views` 文件夹中删除 `About.cshtml` 来进行更改。所有更改都会显示在“更改”选项卡中，如图 12-78 所示。

![A448765_1_En_12_Fig78_HTML.jpg](img/A448765_1_En_12_Fig78_HTML.jpg)

图 12-78.

团队资源管理器中的“更改”选项卡

我们可以通过右键单击 `.vs` 文件夹中的文件并选择“忽略这些本地项”选项，来在提交时忽略这些文件，如图 12-79 所示。忽略 `.vs` 文件夹后，Visual Studio 将自动更新 `.gitignore` 文件。

![A448765_1_En_12_Fig79_HTML.jpg](img/A448765_1_En_12_Fig79_HTML.jpg)

图 12-79.

在提交时忽略不需要的文件

我们也可以手动修改 `.gitignore` 文件以忽略 `.vs` 文件夹，如代码清单 12-7 所示。

```
*.suo
*.user
bin
obj
packages
.vs
代码清单 12-7.
```



输入提交注释，然后点击“全部提交”按钮，如图 12-80 所示。

![A448765_1_En_12_Fig80_HTML.jpg](img/A448765_1_En_12_Fig80_HTML.jpg)

图 12-80.

提交待处理的更改

代码已提交到本地仓库，如图 12-81 所示。

![A448765_1_En_12_Fig81_HTML.jpg](img/A448765_1_En_12_Fig81_HTML.jpg)

图 12-81.

成功提交到本地仓库

如果我们转到“同步”选项卡，应该会看到该提交已暂存，并且我们可以将更改推送到远程仓库，如图 12-82 所示。

![A448765_1_En_12_Fig82_HTML.jpg](img/A448765_1_En_12_Fig82_HTML.jpg)

图 12-82.

在“同步”选项卡中暂存的提交，用于推送到远程仓库

点击“推送”选项，更改将被推送到远程 `origin`。我们可以查看 GitHub 上的 `AutomobileServiceCenter.Core` 仓库，以查看最新的提交，如图 12-83 所示。

![A448765_1_En_12_Fig83_HTML.jpg](img/A448765_1_En_12_Fig83_HTML.jpg)

图 12-83.

GitHub 上的主分支提交历史

现在，我们将了解如何从 Visual Studio 将代码从主分支合并到开发分支。导航到“分支”选项卡，并点击开发分支使其成为焦点。在“从分支合并”选项中，选择主分支以指示应将主分支合并到开发分支，如图 12-84 所示。

![A448765_1_En_12_Fig84_HTML.jpg](img/A448765_1_En_12_Fig84_HTML.jpg)

图 12-84.

将主分支合并到开发分支

点击“合并”按钮，合并完成后我们将收到确认信息，如图 12-85 所示。

![A448765_1_En_12_Fig85_HTML.jpg](img/A448765_1_En_12_Fig85_HTML.jpg)

图 12-85.

成功将主分支合并到开发分支

更改已在本地合并，我们需要将这些更改推送到开发分支。导航到“同步”选项卡，我们应该会看到所有待提交到开发分支的更改（由于合并所致），如图 12-86 所示。

![A448765_1_En_12_Fig86_HTML.jpg](img/A448765_1_En_12_Fig86_HTML.jpg)

图 12-86.

待提交到远程仓库的推送操作

点击“推送”选项，所有更改将被推送到远程仓库。开发分支的所有提交如图 12-87 所示。

![A448765_1_En_12_Fig87_HTML.jpg](img/A448765_1_En_12_Fig87_HTML.jpg)

图 12-87.

GitHub 上的开发分支提交历史

现在，我们将了解如何使用 Visual Studio 解决合并冲突。假设另一位开发人员在开发分支的 `HomeController` 的 `contact` 操作中更改了文本，如图 12-88 所示。

![A448765_1_En_12_Fig88_HTML.jpg](img/A448765_1_En_12_Fig88_HTML.jpg)

图 12-88.

GitHub 开发分支上的 Contact 操作更改

与此同时，另一位开发人员在其本地仓库中对 `HomeController` 中 `contact` 操作的同一文本进行了不同的更改，如代码清单 12-8 所示。

```
public IActionResult Contact()
{
ViewData["Message"] = "ASC contact page.";
return View();
}
代码清单 12-8.
Contact 操作
```

现在导航到“同步”选项卡，并点击“获取”选项。这将获取远程提交，如图 12-89 所示。

![A448765_1_En_12_Fig89_HTML.jpg](img/A448765_1_En_12_Fig89_HTML.jpg)

图 12-89.

从开发分支获取远程提交

我们需要为本地 Visual Studio 实例中的更改创建一个提交。导航到“更改”选项卡，并像之前一样创建一个提交。现在回到“同步”选项卡，点击“拉取”。我们应该会看到如图 12-90 所示的冲突。

![A448765_1_En_12_Fig90_HTML.jpg](img/A448765_1_En_12_Fig90_HTML.jpg)

图 12-90.

传出提交与传入提交之间的合并冲突



点击“冲突”选项，应会打开“解决冲突”部分，其中在“冲突”部分列出了`HomeController`，如图 12-91 所示。

![A448765_1_En_12_Fig91_HTML.jpg](img/A448765_1_En_12_Fig91_HTML.jpg)

图 12-91.

解决 HomeController 上的冲突

选择`HomeController`并点击“合并”按钮，打开 KDiff3（我们已在 Git Bash 中为 Git 配置了该工具），如图 12-92 所示。

![A448765_1_En_12_Fig92_HTML.jpg](img/A448765_1_En_12_Fig92_HTML.jpg)

图 12-92.

在 KDiff3 工具中合并冲突

在 KDiff3 中完成合并，保存文件，然后关闭该工具。合并将在 Visual Studio 中完成，“解决冲突”部分会显示“无剩余冲突”消息，如图 12-93 所示。

![A448765_1_En_12_Fig93_HTML.jpg](img/A448765_1_En_12_Fig93_HTML.jpg)

图 12-93.

“解决冲突”部分中显示“无待处理冲突”消息

点击“提交合并”按钮，这将带我们进入“更改”部分。输入注释并点击“全部提交”按钮，如图 12-94 所示。

![A448765_1_En_12_Fig94_HTML.jpg](img/A448765_1_En_12_Fig94_HTML.jpg)

图 12-94.

提交合并的更改

所有合并更改都已暂存到一次提交中。现在我们可以转到“同步”选项卡，查看所有待处理的提交，如图 12-95 所示。

![A448765_1_En_12_Fig95_HTML.jpg](img/A448765_1_En_12_Fig95_HTML.jpg)

图 12-95.

将合并的提交推送到远程仓库

点击“推送”选项。所有提交都被推送到远程源，我们可以验证这些提交，如图 12-96 所示。

![A448765_1_En_12_Fig96_HTML.jpg](img/A448765_1_En_12_Fig96_HTML.jpg)

图 12-96.

GitHub 上的 Dev 分支提交历史

如果我们需要查看某个特定代码文件的历史记录，可以在 Visual Studio 中右键单击该文件，然后选择“查看历史记录”，如图 12-97 所示。

![A448765_1_En_12_Fig97_HTML.jpg](img/A448765_1_En_12_Fig97_HTML.jpg)

图 12-97.

特定文件的版本历史记录

将显示“历史记录”视图，如图 12-98 所示。

![A448765_1_En_12_Fig98_HTML.jpg](img/A448765_1_En_12_Fig98_HTML.jpg)

图 12-98.

显示历史记录视图

现在，假设远程仓库有一些更改，我们想要将这些最新更改拉取到本地分支。远程仓库的 dev 分支在`appsettings.json`文件上有一个提交，如图 12-99 所示。

![A448765_1_En_12_Fig99_HTML.jpg](img/A448765_1_En_12_Fig99_HTML.jpg)

图 12-99.

dev 分支上的 appsettings.json 文件更改

要将此更改拉取到本地仓库，请导航到“同步”选项卡，然后在“传入提交”部分点击“拉取”选项。更改将从远程仓库检索并合并到本地仓库，如图 12-100 所示。

![A448765_1_En_12_Fig100_HTML.jpg](img/A448765_1_En_12_Fig100_HTML.jpg)

图 12-100.

从远程仓库将最新更改拉取到本地仓库

现在，我们将了解如何撤销已推送到远程仓库的提交中的更改。导航到“更改”部分，然后从“操作”菜单中选择“查看历史记录”选项，如图 12-101 和 12-102 所示。

![A448765_1_En_12_Fig102_HTML.jpg](img/A448765_1_En_12_Fig102_HTML.jpg)

图 12-102.

所有提交的历史记录

![A448765_1_En_12_Fig101_HTML.jpg](img/A448765_1_En_12_Fig101_HTML.jpg)

图 12-101.

查看更改历史记录

在历史记录模式下，右键单击我们想要撤销的特定提交，然后选择“撤销”选项。将出现一个确认对话框。选择“是”，如图 12-103 所示。

![A448765_1_En_12_Fig103_HTML.jpg](img/A448765_1_En_12_Fig103_HTML.jpg)

图 12-103.

确认撤销提交

撤销操作将完成，并执行相应的提交。现在，如果我们导航到“同步”选项卡，应该在“传出提交”部分看到撤销的提交，如图 12-104 所示。

![A448765_1_En_12_Fig104_HTML.jpg](img/A448765_1_En_12_Fig104_HTML.jpg)

图 12-104.

因撤销操作而创建的提交

点击“推送”选项，提交将在远程`origin`上被撤销。

注意

GitHub 也支持复刻仓库；GitHub 会复制原始仓库，并将该副本与复刻该仓库的个人账户所有者关联。

仓库复刻概念超出了本书的范围。有关更多信息，请访问[`https://help.github.com/articles/fork-a-repo/`](https://help.github.com/articles/fork-a-repo/)。

同样，Git Bash 和 Visual Studio Git 工具都支持许多其他特性和功能。本书分享了每个开发人员为执行日常代码维护和管理活动所应具备的基本操作知识。有关 Git 操作的更多详细信息和高级概念，我建议您阅读以下文档：

Git 与 Visual Studio：[`www.visualstudio.com/en-us/docs/git/gitquickstart`](https://www.visualstudio.com/en-us/docs/git/gitquickstart)

Git 与 Git Bash：[`https://git-scm.com/book/en/v2`](https://git-scm.com/book/en/v2)



## 总结

在本章中，你了解了拥有一个成熟可靠的版本控制系统来管理和维护源代码的重要性。当今的代码版本系统提供了强大且有效的解决方案，以应对高度复杂的业务需求和集成。版本控制系统提供了关键任务功能，例如分支与合并、修订与回滚到历史版本，以及与项目管理工具协作，将业务需求与代码产物关联起来。

Git 是最流行的版本控制系统之一，它能够提供去中心化的仓库，开发者可以在其中维护多个本地和远程仓库。GitHub 是 Git 仓库的托管服务，对公共和开源项目免费。除了提供源代码管理，GitHub 还提供了其他功能，例如缺陷跟踪、功能请求、任务管理、Wiki 以及项目的访问控制。

对于我们的汽车服务中心应用程序，你创建了一个新的 GitHub 账户和一个新的公共仓库。你安装了适用于 Windows 的 GitHub，它提供了 Git Bash 和图形用户界面来管理源代码。你专注于使用 Git Bash 终端来执行 Git 操作。你为 `AutomobileServiceCenter.Core` 仓库添加了一个开发者账户作为协作者，并遵循了开发者邀请的接受流程。

你通过使用 Git Bash 执行了以下操作：

*   使用开发者详细信息配置了 Git Bash。
*   配置了一个 `gitignore` 文件以忽略诸如 `bin` 和 `obj` 之类的文件夹。
*   初始化了 Git，提交了所有更改，并推送到了远程仓库。
*   创建了 dev 和 master 分支。
*   从远程 `origin` 获取并合并了最新的更改到本地分支。
*   在 master 和 dev 分支处于不同提交状态时合并了它们。
*   在本地和远程仓库中重置了提交。
*   配置了 KDiff3 合并工具，你通过暂存本地更改来解决合并冲突。
*   在所有分支都通过提交实现快进时合并了分支。
*   查看了版本日志并删除了一个分支。

在本章的最后一节，你在 Visual Studio 2017 中配置了 Git。你了解了 Visual Studio 提供的各个部分，例如同步、更改和设置。你执行了诸如从远程获取、提交到分支、在有/无合并冲突的情况下合并分支、归档历史版本、在远程 `origin` 上还原提交等操作。

使用 Git 进行代码版本管理是一个庞大的主题，无法在任何一本书的一个章节中完全涵盖。我建议你阅读特定的 Git 相关书籍以获得更多专业知识。Scott Chacon 和 Ben Straub 合著的《Pro Git》（Apress，2014）提供了使用 Git 执行高级操作的深入知识。

# 13. 使用 Travis CI 配置持续构建

业务需求日益复杂，不仅增加了代码的复杂性，也给交付卓越的代码质量和稳定性带来了诸多挑战。正如你在前一章所见，源代码版本控制系统通过本地和远程仓库，为项目提供了良好的代码版本管理控制，有助于代码维护。但仅拥有源代码版本控制系统并不足以实现代码稳定性。面对不断变化的业务需求和开发团队动态，在版本系统中管理代码稳定性是一项艰巨的任务。

许多现代工具和平台提供了与各种版本控制仓库集成的持续集成（CI）功能，通过它我们可以配置自动构建和测试来对源代码运行。构建是将源代码编译成可执行包的过程，该包随后可用于在服务器或客户端上运行应用程序。测试是作为构建的一部分运行自动化单元测试用例（例如 xUnit 测试）的过程，以确保源代码与其业务和技术目标正确对齐。

如果没有用于构建和测试的持续集成，我们可能会将糟糕的代码提交到仓库——这会对整个开发团队构成严重威胁，因为任何人都可能获取已提交的代码并假定其为稳定版本。借助新的持续集成平台，我们可以使用 CI 提供商配置仓库，以验证每次提交，并在构建或测试失败时通知所有相关人员。持续集成可确保良好的代码质量，最大限度地减少代码中构建错误的影响，并自动化重复性任务。

许多第三方提供商提供用于构建和测试源代码的在线服务。Travis CI 是面向 GitHub 项目的托管式分布式持续集成提供商。

Travis CI 的主要特点如下：

*   易于上手。由于 Travis 是一项托管服务，因此无需安装和配置任何其他工具或组件。
*   构建、测试和部署源代码。
*   在构建或测试失败时提供通知。
*   提供静态代码分析。
*   对基于 .NET Core 的应用程序提供良好支持。
*   为多种语言提供开箱即用的支持。

在本章中，我们将使用 Travis CI 平台来构建和测试 `AutomobileServiceCenter.Core GitHub` 仓库的源代码。



## 介绍 Travis CI

Travis CI 是一个分布式托管的持续集成服务，用于构建和测试托管在 GitHub 上的软件项目的源代码。Travis CI 构建可以免费在 GitHub 公共仓库上启用。对于私有仓库，Travis CI 提供付费订阅。除了支持构建和测试功能外，Travis CI 还能够将构建产物部署到 GitHub 不同分支的多种环境中。Travis CI 支持多种部署提供商，包括 AWS、Azure、Heroku 和 npm。

Travis CI 能够并发运行构建（这可以通过设置进行限制）。它还能在新提交到达时自动取消构建，并支持多种语言。

Travis CI 的构建过程如图 13-1 所示。当提交被推送到 GitHub 分支时，GitHub 会触发 Travis CI 构建过程。然后，Travis CI 将检出相关分支，并运行 `.travis.yml` 中指定的命令来执行自动化构建和测试。

![A448765_1_En_13_Fig1_HTML.gif](img/A448765_1_En_13_Fig1_HTML.gif)

图 13-1.

Travis CI 工作流程

`.travis.yml` 是一个 YAML 文本文件，应配置在 GitHub 仓库的根目录下。此配置文件指定了项目中使用的编程语言、在构建过程开始前需要在源代码上安装的依赖项、构建应发生的期望环境规范，以及应使用哪些分支的源代码来执行构建。

通常，一个 Travis YAML 文件包含以下步骤：

1.  安装前（Before Install）
2.  安装（Install）
3.  脚本前（Before Script）
4.  脚本（Script）
5.  成功/失败后（After Success/Failure）
6.  部署前（Before Deploy）
7.  部署（Deploy）
8.  部署后（After Deploy）
9.  脚本后（After Script）

Travis 使用“安装前”和“安装”步骤来获取所有依赖项。“脚本前”和“脚本”步骤用于设置环境并运行构建脚本。如果你想执行任何操作（例如，为成功或失败的构建创建日志文件），“成功/失败后”步骤会很有用。“部署前”、“部署”和“部署后”步骤用于准备并将生成的构建包部署到 Travis 支持的部署提供商。“脚本后”步骤是最后一步，在整个脚本执行完毕后运行。

注意

有关自定义 `.travis.yml` 文件的更多信息，请访问 [`https://docs.travis-ci.com/user/customizing-the-build/`](https://docs.travis-ci.com/user/customizing-the-build/) 。

如果在 YAML 文件中配置了部署，Travis CI 会将生成的构建包部署到指定环境。最后，Travis CI 会通知所有利益相关者（主要是开发人员和项目经理）构建/测试执行的状态（成功或失败）。

注意

我们将仅使用 Travis CI 来构建和测试 `AutomobileServiceCenter.Core` 仓库的 Dev 分支的源代码。尽管 Travis CI 支持持续部署，但我们不会使用其部署功能。我们将使用 Docker 容器（将在后续章节中描述）通过容器化来实现持续部署。

## 创建 Travis CI 账户并将其与 GitHub 仓库关联

在本节中，我们将把 `AutomobileServiceCenter.Core` 仓库与 Travis CI 构建集成。让我们首先在 Travis CI 上创建一个账户。访问 [`https://travis-ci.org/`](https://travis-ci.org/) ，如图 13-2 所示。

![A448765_1_En_13_Fig2_HTML.jpg](img/A448765_1_En_13_Fig2_HTML.jpg)

图 13-2.

Travis CI 注册

点击“使用 GitHub 登录”按钮，并输入你创建 GitHub 账户时使用的相同凭据。然后点击“登录”按钮，如图 13-3 所示。

![A448765_1_En_13_Fig3_HTML.jpg](img/A448765_1_En_13_Fig3_HTML.jpg)

图 13-3.

使用 GitHub 凭据登录 Travis CI

GitHub 将显示一个授权提示，允许 Travis CI 从 GitHub 访问账户信息，如图 13-4 所示。点击“授权 travis-ci”按钮。

![A448765_1_En_13_Fig4_HTML.jpg](img/A448765_1_En_13_Fig4_HTML.jpg)

图 13-4.

授权 Travis CI 访问 GitHub 账户信息

授权成功后，将显示一条成功消息，如图 13-5 所示。

![A448765_1_En_13_Fig5_HTML.jpg](img/A448765_1_En_13_Fig5_HTML.jpg)

图 13-5.

账户详情从 GitHub 成功同步到 Travis CI

将鼠标悬停在右上角的 `AutomobileServiceCenter` 账户名称上，然后点击“账户”选项，如图 13-6 所示。

![A448765_1_En_13_Fig6_HTML.jpg](img/A448765_1_En_13_Fig6_HTML.jpg)

图 13-6.

账户弹出菜单选项

你将看到 GitHub 账户的所有公共仓库，包括 `AutomobileServiceCenter.Core`，如图 13-7 所示。

注意

如果你看不到公共仓库，请点击“同步账户”按钮，这将从 GitHub 账户获取所有公共仓库。

![A448765_1_En_13_Fig7_HTML.jpg](img/A448765_1_En_13_Fig7_HTML.jpg)

图 13-7.

Travis CI 平台上列出的 GitHub 公共仓库

你可以通过切换状态来激活 `AutomobileServiceCenter.Core` 仓库的 Travis CI 构建，如图 13-8 所示。

![A448765_1_En_13_Fig8_HTML.jpg](img/A448765_1_En_13_Fig8_HTML.jpg)

图 13-8.

为 AutomobileServiceCenter.Core GitHub 仓库激活 Travis CI 构建



## 使用 Travis.yml 配置 GitHub 仓库

在本节中，我们将在 GitHub 仓库 `AutomobileServiceCenter.Core` 的 Dev 分支根目录下创建一个 `.travis.yml` 文件，如代码清单 13-1 所示。

首先，我们将语言设置为 C#，并将 Linux 发行版设置为 `trusty`。然后，我们授予 sudo 访问权限并关闭 mono，因为我们运行在 .NET Core 上。我们需要将 Dotnet Core 版本指定为 1.0.3，这样构建将在指定版本上进行。

重要的部分是 `script` 部分，我们在此指定将在构建过程中运行的命令。首先，我们执行 `dotnet restore`（我们需要同时指定 NuGet 和 MyGet 源，因为我们需要从 MyGet 仓库获取 SignalR 依赖项），接着执行 `dotnet test`，它将在特定项目（即 `ASC.Tests`）中运行所有 xUnit 测试用例。最后，我们将运行 `dotnet build`，它将构建整个解决方案。

```
language: csharp
dist: trusty
sudo: required
mono: none
dotnet: 1.0.3
script:
- dotnet restore -s https://dotnet.myget.org/F/aspnetcore-dev/api/v3/index.json -s https://api.nuget.org/v3/index.json
- dotnet test ./ASC.Tests/ASC.Tests.csproj
- dotnet build
代码清单 13-1.
.travis.yml 文件
```

注意

我们需要将发行版设置为 `trusty`，以便构建在 Ubuntu 14.04 上运行，因为 .NET Core 在 Ubuntu 12.04（这是 Travis 当前的默认 Linux 构建环境）上无法正常工作。

提交 `.travis.yml` 文件，如图 13-9 所示。

![A448765_1_En_13_Fig9_HTML.jpg](img/A448765_1_En_13_Fig9_HTML.jpg)

图 13-9.

将 Travis CI 提交到 GitHub 仓库

从 Visual Studio 将更改推送到远程源，如图 13-10 所示。

![A448765_1_En_13_Fig10_HTML.jpg](img/A448765_1_En_13_Fig10_HTML.jpg)

图 13-10.

将提交推送到 GitHub 仓库

推送操作完成后，Travis CI 将立即触发构建，如图 13-11 所示。

![A448765_1_En_13_Fig11_HTML.jpg](img/A448765_1_En_13_Fig11_HTML.jpg)

图 13-11.

Travis CI 构建进行中

一段时间后，我们可以检查 Travis 构建的进度。检查时，您会发现构建失败，如图 13-12 所示。

![A448765_1_En_13_Fig12_HTML.jpg](img/A448765_1_En_13_Fig12_HTML.jpg)

图 13-12.

Travis CI 构建失败

我们可以查看页面底部的作业日志，在其中找到构建失败的详细信息，如图 13-13 所示。

![A448765_1_En_13_Fig13_HTML.jpg](img/A448765_1_En_13_Fig13_HTML.jpg)

图 13-13.

Travis CI 构建的作业日志

如错误信息所示，存在重复的“Content items”。.NET SDK 默认包含项目目录中的 Content items。您可以从项目文件中移除这些项，或者如果您想显式包含它们，可以将 `EnableDefaultContentItems` 属性设置为 `false`。我们需要在 `ASC.Web.csproj` 中将 `EnableDefaultContentItems` 属性设置为 `false`，如代码清单 13-2 所示。

注意

通过在 Visual Studio 中右键单击 `ASC.Web` 项目并选择“编辑 ASC.Web.csproj”选项来编辑 `CSPROJ` 文件。

```
netcoreapp1.1
aspnet-ASC.Web-9D645DBB-9112-4508-9007-84D07A1B38F0
portable-net45+win8
false

代码清单 13-2.
将 EnableDefaultContentItems 设置为 false
```

将 `CSPROJ` 的更改提交并推送到 Dev 分支。您应该会看到 Travis 构建被触发，如图 13-14 所示。

![A448765_1_En_13_Fig14_HTML.jpg](img/A448765_1_En_13_Fig14_HTML.jpg)

图 13-14.

Travis CI 构建进行中 注意

为了模拟其他类型的构建失败，特别是因运行 xUnit 测试用例而导致的构建失败，请显式注释掉 `HomeController` 的 `Index` 操作中与会话相关的代码。

一段时间后，我们可以看到构建仍然失败，如图 13-15 所示。如果我们分析作业详情，可以看到 `dotnet test` 命令以退出代码 1 结束。根本原因是四个 xUnit 测试用例中有一个失败，失败的测试用例是 `HomeController_Index_Session_Test`。

![A448765_1_En_13_Fig15_HTML.jpg](img/A448765_1_En_13_Fig15_HTML.jpg)

图 13-15.

由于 xUnit 测试用例失败导致 Travis CI 构建失败

`HomeController_Index_Session_Test` 测试方法如代码清单 13-3 所示。它检查会话变量 `Test` 是否为非空断言，但实际上我们获取到的 `Test` 会话变量是 null。

```
[Fact]
public void HomeController_Index_Session_Test()
{
var controller = new HomeController(optionsMock.Object);
controller.ControllerContext.HttpContext = mockHttpContext.Object;
controller.Index();
// 键为 "Test" 的会话值不应为 null。
Assert.NotNull(controller.HttpContext.Session.GetSession("Test"));
}
代码清单 13-3.
HomeController Index 操作的 Session 测试
```

现在让我们检查实际被测试的方法（`HomeController` 的 `Index` 操作），如代码清单 13-4 所示。与会话相关的代码处于注释状态，这就是为什么 `Test` 会话变量未被设置，从而导致测试失败。

```
public IActionResult Index()
{
// 设置 Session Test
// HttpContext.Session.SetSession("Test", _settings.Value);
// 获取 Session Test
// var settings = HttpContext.Session.GetSession("Test");
// 使用 IOptions
ViewBag.Title = _settings.Value.ApplicationTitle;
return View();
}
代码清单 13-4.
HomeController 的 Index 操作
```

取消注释代码，如代码清单 13-5 所示。然后提交并将代码推送到 Dev 分支。

```
public IActionResult Index()
{
// 设置 Session Test
HttpContext.Session.SetSession("Test", _settings.Value);
// 获取 Session Test
var settings = HttpContext.Session.GetSession("Test");
// 使用 IOptions
ViewBag.Title = _settings.Value.ApplicationTitle;
return View();
}
代码清单 13-5.
更新后的 HomeController Index 操作
```

现在构建将通过，如图 13-16 所示。

![A448765_1_En_13_Fig16_HTML.jpg](img/A448765_1_En_13_Fig16_HTML.jpg)

图 13-16.

Travis CI 构建成功

如果您查看作业日志，应该会看到 `dotnet build` 已完成，如图 13-17 所示。

![A448765_1_En_13_Fig17_HTML.jpg](img/A448765_1_En_13_Fig17_HTML.jpg)

图 13-17.

Travis CI 构建成功的作业日志



## 在 GitHub 仓库首页显示 Travis 构建状态

在本节中，你将了解如何在 GitHub 的 `AutomobileServiceCenter.Core` 仓库首页（即 `README.md`）上显示构建状态。点击 Travis 仓库页面上的构建图标，如图 13-18 所示。

注意

有时构建状态无法在 `Travis-CI.org` 上正确反映。此问题正在 [`https://github.com/travis-ci/travis-ci/issues/3996`](https://github.com/travis-ci/travis-ci/issues/3996) 处跟踪。

![A448765_1_En_13_Fig18_HTML.jpg](img/A448765_1_En_13_Fig18_HTML.jpg)

图 13-18.

AutomobileServiceCenter.Core 仓库在 Travis CI 门户上的构建图标

它将打开一个弹出窗口，我们可以在其中选择构建图标的标记文本，如图 13-19 所示。在组合框中选择 Markdown，然后选择其下方显示的文本。

![A448765_1_En_13_Fig19_HTML.jpg](img/A448765_1_En_13_Fig19_HTML.jpg)

图 13-19.

构建图标标记文本

将分支名称从 `master` 更改为 `dev`，如代码清单 13-6 所示。

```
[![Build Status](https://travis-ci.org/AutomobileServiceCenter/AutomobileServiceCenter.Core.svg?branch=dev)](https://travis-ci.org/AutomobileServiceCenter/AutomobileServiceCenter.Core)
代码清单 13-6.
在 Markdown 中更改源代码分支名称
```

现在，转到 GitHub 中 `AutomobileServiceCenter.Core` 仓库的 Dev 分支，并在 Web 浏览器中直接编辑 `README.md` 文件，如图 13-20 所示。

![A448765_1_En_13_Fig20_HTML.jpg](img/A448765_1_En_13_Fig20_HTML.jpg)

图 13-20.

使用构建图标标记文本更新 README.md 文件

输入提交注释，然后单击 Commit Changes 按钮。

![A448765_1_En_13_Fig21_HTML.jpg](img/A448765_1_En_13_Fig21_HTML.jpg)

图 13-21.

将 README.md 的更改提交到 GitHub 仓库

将更改提交到 Dev 分支将再次触发 Travis 构建，并且构建将完成，如图 13-22 所示。

![A448765_1_En_13_Fig22_HTML.jpg](img/A448765_1_En_13_Fig22_HTML.jpg)

图 13-22.

Travis CI 构建成功

Travis 构建状态已更新到 GitHub 的 `AutomobileServiceCenter.Core` 仓库的 Dev 分支中，如图 13-23 所示。

![A448765_1_En_13_Fig23_HTML.jpg](img/A448765_1_En_13_Fig23_HTML.jpg)

图 13-23.

AutomobileServiceCenter.Core GitHub 仓库中的构建状态

注意

GitHub 仓库上可能需要一些时间才能正确反映构建状态。

通过显式使一个 xUnit 测试用例失败来模拟构建失败。然后，失败的构建状态将如图 13-24 所示。

![A448765_1_En_13_Fig24_HTML.jpg](img/A448765_1_En_13_Fig24_HTML.jpg)

图 13-24.

AutomobileServiceCenter.Core GitHub 仓库中的构建失败状态

## 启用 Travis 构建通知给用户

本节演示如何在构建成功和失败的事件中向特定用户发送通知。默认情况下，构建电子邮件会发送给提交者和作者，但前提是他们有权访问提交推送到的仓库，并且他们必须在 Travis CI 系统上注册。要向不同的用户发送电子邮件，无论他们是否拥有注册帐户，我们都可以更新 `.travis.yml`，如代码清单 13-7 所示。在 `notifications` 部分，我们需要指定所有电子邮件收件人的地址。我们还可以配置 Travis，使其始终在通知事件（例如 `on_success` 和 `on_failure`）上发送电子邮件通知。

```
language: csharp
dist: trusty
sudo: required
mono: none
dotnet: 1.0.3
script:
- dotnet restore -s https://dotnet.myget.org/F/aspnetcore-dev/api/v3/index.json -s https://api.nuget.org/v3/index.json
- dotnet test ./ASC.Tests/ASC.Tests.csproj
- dotnet build
notifications:
email:
recipients:
- autoservicenternew@gmail.com
- automobileservicecenterdev@gmail.com
on_success: always
on_failure: always
代码清单 13-7.
.travis.yml 文件中的电子邮件通知配置
```

提交并将 `.travis.yml` 文件推送到 Dev 分支。将触发 Travis 构建，并且状态将通过电子邮件发送，如图 13-25 所示。

![A448765_1_En_13_Fig25_HTML.jpg](img/A448765_1_En_13_Fig25_HTML.jpg)

图 13-25.

失败的 Travis CI 构建电子邮件通知

注意

Travis 构建失败是因为为了测试构建状态，我们模拟了一个失败的构建场景。

现在我们将修复构建问题并推送到远程仓库。我们应该会收到一封成功电子邮件，如图 13-26 所示。

![A448765_1_En_13_Fig26_HTML.jpg](img/A448765_1_En_13_Fig26_HTML.jpg)

图 13-26.

成功的 Travis CI 构建电子邮件通知

## 总结

本章开始时，你了解了持续集成工具和平台在维护复杂应用程序代码质量方面的重要性。尽管版本控制系统有助于应用程序维护和解决大型代码库的问题，但管理代码稳定性始终是一个挑战。这个挑战可以通过利用 Travis CI 等平台来克服，Travis CI 是 GitHub 的一个在线托管和分布式持续集成提供商。Travis CI 可以构建、测试和部署源代码，并在构建成功和失败事件时发送通知。

Travis CI 主要基于 `.travis.yml` 配置文件，通过该文件可以为各种编程语言、依赖项和环境规范配置整个构建脚本。Travis 配置文件包含诸如 Before Script、After Success 和 After Failure 等事件，通过这些事件你可以执行特定操作。

你使用与创建 GitHub 帐户相同的凭据在 Travis 平台上为 Automobile Service Center 创建了一个帐户。成功创建帐户后，Travis 会拉取可以激活用于持续集成的公共仓库的详细信息。然后，你继续在 Travis 平台上为 `AutomobileServiceCenter.Core` 仓库激活 CI。之后，你使用 `dotnet` 命令为 Automobile Service Center 应用程序创建了 `.travis.yml` 文件，并将代码提交到远程仓库。提交推送后，Travis 自动启动了构建过程，其中包括还原依赖项、运行 xUnit 测试和构建源代码。在实现成功构建的过程中，你配置了 `ASC.Solution` 以不包含默认内容项，并修复了损坏的 xUnit 测试。

你更新了 GitHub 的 `AutomobileServiceCenter.Core` 仓库 Dev 分支上的 `README.md` 文件，以包含将显示来自 Travis 的最新构建状态的 Markdown。最后，你更新了 `.travis.yml`，以包含所有需要在构建成功或失败时接收通知的相关人员的电子邮件地址。



# 14. 准备生产环境应用并创建 Docker 镜像

构建和部署是软件开发生命周期中的两个关键阶段。在这些阶段中，产品不仅会发布给不同的利益相关者进行评估，还会推向市场，供客户采用和使用。尽管“构建”和“部署”这两个术语经常互换使用，但它们实际上截然不同。构建是编译源代码及相关工件的过程，从而生成可供部署的软件包。部署则是将构建生成的软件包复制到服务器（或任何目标机器）上，并使其可供客户或利益相关者使用的过程。

在前一章中，我们通过 Travis CI 集成探索了构建概念，并熟悉了如何为我们的汽车服务中心应用触发自动化构建。在本章中，我们将重点讨论应用的部署策略。将应用部署到服务器的方法有很多种；例如，我们可以使用来自托管服务提供商（如 Travis CI）的现代持续集成服务，或者将源代码版本控制仓库（如 GitHub）直接与 Azure 云集成。

大多数部署过程中面临的典型问题是如何将应用和环境依赖项打包在一起，并确保它们在目标服务器上可用。一个成功的部署策略应确保目标服务器配备了所有必要的依赖项和工件，从而使应用能够像在开发者机器上一样无缝运行。在这种情况下，我们可以使用容器技术来规划部署策略，确保所有必需的环境依赖项（如运行时和工具）与编译后的代码一起打包，并以称为“容器”的小型可执行单元的形式发送到服务器。在服务器上，容器通过容器技术与其他软件隔离并独立运行。

从某种意义上说，容器将应用与操作系统和基础设施进行了抽象。尽管容器与虚拟机类似，但它们之间存在显著差异。主要区别在于容器共享宿主机的同一个内核，而虚拟机则拥有自己的内核。容器技术的关键优势如下：

*   容器是隔离单元，因此一个容器的崩溃不会影响同一服务器上的其他容器。
*   与虚拟机相比，容器更轻量。
*   创建和部署新容器速度很快，从而在更高负载下提供更好的水平扩展能力。
*   容器的资源消耗比虚拟机更少，因此可以在同一台服务器上配置更多容器。
*   容器在交付稳定应用方面更可靠，因为它们可以打包应用的所有依赖项。
*   它们具有成本效益。
*   容器提高了开发团队的生产力，因为它们消除了环境不一致带来的运维开销。

在本章中，我们将使用 Docker 容器平台在服务器上构建、交付和运行汽车服务中心应用。您将首先了解 Docker 及其相关概念（包括 Docker 镜像和 Docker Hub）。然后，我们将为汽车服务中心的源代码构建并测试一个 Docker 镜像。

## 探索 Docker

Docker 是由 Docker 公司推广的一种开源容器技术平台。它通过在 Linux 和 Windows 操作系统上使用虚拟化概念，为软件应用提供隔离、抽象和自动化功能。简而言之，Docker 将应用与基础设施和宿主机操作系统隔离开来。当一个应用被“Docker 化”后，所有必需的库、依赖项、环境运行时和配置文件都被打包到一个容器中。Docker 容器可以被带到任何 Docker 化的环境中，并能够无缝运行，用户无需担心安装任何先决条件。由于容器轻量且不需要虚拟机监控程序（虚拟机需要），我们可以在给定的宿主机上运行更多容器。

Docker 采用客户端/服务器架构，如图 14-1 所示。Docker 客户端是用户通过命令与 Docker 交互的主要系统。Docker 客户端与 Docker 守护进程通信，后者负责构建、运行和分发 Docker 容器等繁重工作。Docker 客户端和守护进程可以在同一系统上运行，或者 Docker 客户端可以连接到远程的 Docker 守护进程。当 Docker 客户端向守护进程发送 `docker pull` 命令时，Docker 守护进程会与 Docker 注册表交互以获取所需的 Docker 镜像。类似地，当我们使用 `docker push` 命令时，Docker 守护进程会将镜像保存到 Docker 注册表。Docker Hub 是一个公开可用的 Docker 注册表，也是 Docker 镜像配置的默认选项。Docker Cloud 是另一个类似的注册表。

![A448765_1_En_14_Fig1_HTML.gif](img/A448765_1_En_14_Fig1_HTML.gif)

图 14-1.

Docker 架构

Docker 镜像是一个只读模板，其中包含创建 Docker 容器的指令。我们可以使用现有的 Docker 镜像，或者通过 Dockerfile 从已有的 Docker 镜像创建新镜像。当我们更改 Dockerfile 并重建镜像时，只有那些发生变化的层会被重建，这使得镜像与其他虚拟化技术相比更轻量、更小巧、构建速度更快。

Docker 容器是镜像的一个可运行实例。可以使用 Docker 命令来管理容器。一个 Docker 容器可以连接到一个或多个网络，可以附加存储，并且可以根据容器的状态创建新的 Docker 镜像。

Docker Swarm 提供了集群管理和编排功能，这些功能是在集群中管理多个 Docker 引擎所必需的。该功能用于通过 Docker 集成提供高可扩展性和可靠的服务。

注意

Docker Swarm 不在本书的讨论范围之内。



## 安装 Docker 并检查先决条件

在本节中，我们将安装 Docker for Windows。应在 Windows 10 和 Windows Server 2016 上安装 Docker for Windows，以配置 Docker 开发环境（在撰写本章时，Docker 仅支持这两种 Windows 操作系统变体）。通过使用 Docker for Windows，我们可以开发 Linux 和 Windows 容器。

注意

在继续安装之前，请阅读 [`https://docs.docker.com/docker-for-windows/install/#what-to-know-before-you-install`](https://docs.docker.com/docker-for-windows/install/#what-to-know-before-you-install) 上的安装要求。（我的机器满足要求；我使用的是 Windows 10 企业版，64 位，内部版本 10586）。

从 [`https://docs.docker.com/docker-for-windows/install/`](https://docs.docker.com/docker-for-windows/install/) 下载 Docker for Windows 的稳定版本，如图 14-2 所示。

![A448765_1_En_14_Fig2_HTML.jpg](img/A448765_1_En_14_Fig2_HTML.jpg)

图 14-2.

下载 Windows 版 Docker 安装程序

安装前，请确保您的机器上已启用 Hyper-V，如图 14-3 所示。

![A448765_1_En_14_Fig3_HTML.jpg](img/A448765_1_En_14_Fig3_HTML.jpg)

图 14-3.

在 Windows 上启用 Hyper-V 注意

如果您在 Azure 上拥有开发环境，则需要在虚拟机上启用嵌套虚拟化才能安装 Docker。Azure 从 Dv3 或 Ev3 虚拟机开始支持嵌套虚拟化（ [`https://azure.microsoft.com/en-in/blog/nested-virtualization-in-azure/`](https://azure.microsoft.com/en-in/blog/nested-virtualization-in-azure/) ）。

双击 Docker 安装文件并进行安装，如图 14-4 所示。

![A448765_1_En_14_Fig4_HTML.jpg](img/A448765_1_En_14_Fig4_HTML.jpg)

图 14-4.

安装 Docker

安装完成后，您将看到如图 14-5 所示的确认信息。

![A448765_1_En_14_Fig5_HTML.jpg](img/A448765_1_En_14_Fig5_HTML.jpg)

图 14-5.

Docker 安装确认

重新启动机器，然后点击安装过程中在桌面上创建的 Docker 快捷方式。Docker 启动可能需要一些时间。启动后，将出现一个稳定的 Docker 托盘图标，如图 14-6 所示。

![A448765_1_En_14_Fig6_HTML.jpg](img/A448765_1_En_14_Fig6_HTML.jpg)

图 14-6.

Windows 托盘中的 Docker 图标

为确保 Docker 已安装，请打开命令行提示符并执行 `docker version`，如图 14-7 所示。

![A448765_1_En_14_Fig7_HTML.jpg](img/A448765_1_En_14_Fig7_HTML.jpg)

图 14-7.

Docker 版本命令

## 使用 Azure Key Vault 配置准备应用程序

在本节中，我们将准备汽车服务中心应用程序，使其所有配置详细信息都保存在 Azure Key Vault 中。这项 Azure 托管服务有助于保护密码和密钥等配置数据。汽车服务中心应用程序依赖于许多来自 `appsettings.json` 文件的配置设置。将生产配置定义在物理 `appsettings.json` 文件中存在安全威胁，原因如下：

*   `appsettings.json` 文件的版本通过 GitHub 进行控制；将生产设置放在源代码版本控制中，意味着它们对所有人开放，并且可能被误更新。
*   应用程序的生产配置应安全可靠地存储在具有有限用户访问权限的集中式保管库中。
*   生产配置应易于更新和失效。
*   某些配置（例如密码）不应以纯文本形式存储。

注意

要创建免费的 Azure 订阅，请访问 [`https://azure.microsoft.com/en-us/`](https://azure.microsoft.com/en-us/) 。



### 设置 Azure Key Vault 并配置访问策略

我们首先在 Azure 门户中创建一个 Azure Key Vault 实例，如图 14-8 所示。

![A448765_1_En_14_Fig8_HTML.jpg](img/A448765_1_En_14_Fig8_HTML.jpg)

图 14-8.

Azure Key Vault 服务

选择 Key Vault 以打开“创建密钥保管库”对话框，如图 14-9 所示。通过指定名称为 `ASCVault`、位置为“美国东部”、资源组名称为 `ASC` 来创建一个新实例。

注意

`ASC` 资源组将用于对所有汽车服务中心 Azure 资源进行分组。在本章后面，我们将创建 Azure 存储和 Azure Redis 缓存实例，它们都与 `ASC` 资源组绑定。

![A448765_1_En_14_Fig9_HTML.jpg](img/A448765_1_En_14_Fig9_HTML.jpg)

图 14-9.

创建新的 Azure Key Vault 服务

我们可以从“资源组”选项卡导航到 `ASCVault`。选择 `ASC` 资源组，最后选择 `ASCVault`，如图 14-10 所示。

![A448765_1_En_14_Fig10_HTML.jpg](img/A448765_1_En_14_Fig10_HTML.jpg)

图 14-10.

浏览新创建的 Azure Key Vault 实例

要从汽车服务中心应用程序代码访问 Azure Key Vault，我们需要首先注册托管的 ASC 应用程序。在 Azure Active Directory 中，单击“应用注册”，然后单击“新建应用程序注册”，如图 14-11 所示。

![A448765_1_En_14_Fig11_HTML.jpg](img/A448765_1_En_14_Fig11_HTML.jpg)

图 14-11.

在 Azure 门户中进行应用程序注册

在打开的“创建”对话框中，输入应用程序详细信息，如图 14-12 所示。然后单击“创建”。

![A448765_1_En_14_Fig12_HTML.jpg](img/A448765_1_En_14_Fig12_HTML.jpg)

图 14-12.

为汽车服务中心应用程序创建新的应用程序注册

注意

由于我们从未托管过该应用程序，因此我们提供一个随机的登录 URL。

现在我们需要为已注册的应用程序生成安全密钥。使用这些密钥，我们的应用程序代码可以连接到 Azure Key Vault 并解析应用程序设置。导航到已注册的应用程序，然后单击“密钥”，如图 14-13 所示。

![A448765_1_En_14_Fig13_HTML.jpg](img/A448765_1_En_14_Fig13_HTML.jpg)

图 14-13.

我们已注册应用程序的“密钥”部分

输入描述为 `ASCKey`，并选择一年有效期，如图 14-14 所示。单击“保存”。密钥将被生成。复制该密钥，以便我们可以在应用程序代码中使用它。

![A448765_1_En_14_Fig14_HTML.jpg](img/A448765_1_En_14_Fig14_HTML.jpg)

图 14-14.

为已注册的应用程序创建新密钥

注意

不要忘记复制密钥，因为离开此页面后，您将无法再次检索该密钥。如果您丢失了密钥或忘记复制，可以删除该密钥并通过重复上述步骤创建一个全新的密钥。

我们创建的安全密钥会列在“密钥”部分，如图 14-15 所示。

![A448765_1_En_14_Fig15_HTML.jpg](img/A448765_1_En_14_Fig15_HTML.jpg)

图 14-15.

安全密钥列表

除了安全密钥之外，我们还需要一个应用程序 ID。我们可以从已注册应用程序的“概述”部分检索应用程序 ID，如图 14-16 所示。

![A448765_1_En_14_Fig16_HTML.jpg](img/A448765_1_En_14_Fig16_HTML.jpg)

图 14-16.

已注册应用程序的概述部分

现在我们有了一个已注册的应用程序，我们需要将 `ASCVault` 配置为以已注册的 `ASCWeb` 应用程序作为主体进行身份验证。此步骤是必要的，以便授予安全密钥和应用程序 ID（属于已注册的应用程序）对 `ASCVault` 的访问权限。

导航到 `ASCVault` 并转到“访问策略”选项卡，如图 14-17 所示。

![A448765_1_En_14_Fig17_HTML.jpg](img/A448765_1_En_14_Fig17_HTML.jpg)

图 14-17.

`ASCVault` 的访问策略

单击“添加新策略”。从选项中选择 `ASCWeb` 已注册的应用程序，然后单击“选择”按钮，如图 14-18 所示。

![A448765_1_En_14_Fig18_HTML.jpg](img/A448765_1_En_14_Fig18_HTML.jpg)

图 14-18.

将 `ASCWeb` 已注册的应用程序作为主体添加到 `ASCVault`

从可用模板中选择“密钥和机密管理”，如图 14-19 所示。这将为已配置的应用程序提供对 Azure Vault 中密钥和机密的访问权限。单击“确定”。

![A448765_1_En_14_Fig19_HTML.jpg](img/A448765_1_En_14_Fig19_HTML.jpg)

图 14-19.

为 `ASCWeb` 主体设置密钥和机密权限

添加访问策略后，单击“保存”。

### 设置 Azure 表存储和 Azure Redis 缓存服务

现在我们已经创建了 Azure Key Vault 实例，我们需要在 Azure Key Vault 中配置以下服务和凭据，而不是在 `appsettings.json` 文件中配置。

*   Azure 表存储
*   Azure Redis 缓存
*   Google Identity——客户端 ID 和机密
*   Twilio 账户
*   SMTP 凭据

注意

我们将分别使用在第 6 章和第 11 章中创建的 SMTP 凭据和 Twilio 账户详细信息。

对于 Google Identity，我们将遵循第 6 章中列出的说明，并为生产主机的 IP 地址创建不同的客户端 ID 和客户端机密。（目前，使用 `localhost` 作为重定向 URI 之一，因为我们还不知道生产环境的详细信息。当我们在第 15 章中将应用程序托管到 Linux Ubuntu Azure 虚拟机时，我们将获取该 IP 并回到 Google Identity 中进行配置。）

我们还可以将其他应用程序设置（例如管理员凭据）作为 Azure Key Vault 配置的一部分。

让我们首先创建一个新的 Azure 表存储服务，如图 14-20 所示。

![A448765_1_En_14_Fig20_HTML.jpg](img/A448765_1_En_14_Fig20_HTML.jpg)

图 14-20.

预配新的 Azure 存储

输入名称和其他详细信息，如图 14-21 所示，然后单击“创建”以创建新的存储服务。

![A448765_1_En_14_Fig21_HTML.jpg](img/A448765_1_En_14_Fig21_HTML.jpg)

图 14-21.

输入新 Azure 存储的详细信息

创建新服务后，我们可以转到所创建存储的“访问密钥”选项卡，找到连接字符串。

现在我们将创建一个 Azure Redis 缓存实例，如图 14-22 所示。

![A448765_1_En_14_Fig22_HTML.jpg](img/A448765_1_En_14_Fig22_HTML.jpg)

图 14-22.

预配新的 Azure Redis 缓存实例

选择 Redis 缓存。然后输入名称为 `ASCCache`，资源组为 `ASC`，并选择取消阻止端口 6379，如图 14-23 所示。单击“创建”。

![A448765_1_En_14_Fig23_HTML.jpg](img/A448765_1_En_14_Fig23_HTML.jpg)

图 14-23.

输入新 Azure Redis 缓存实例的详细信息

创建实例后，我们可以转到所创建 Redis 缓存的“访问密钥”选项卡，找到连接字符串。

注意

从 Linux 环境尝试连接到 Azure Redis 缓存时，存在一个已知的 DNS 解析异常问题。解决方法包括配置 Azure Redis 服务以取消阻止端口 6379（非 SSL 加密）。

`ConnectionString` 应包含 `resolveDns=true`，如下所示：

`sample.redis.cache.windows.net:6379,password=[加密密码],ssl=False,abortConnect=False,resolveDns=true`



### 在 Azure Key Vault 中创建机密

作为保护应用程序设置的最后一步，我们将在 Azure Key Vault 中创建所有机密，如图 14-24 所示。

![A448765_1_En_14_Fig24_HTML.jpg](img/A448765_1_En_14_Fig24_HTML.jpg)

图 14-24.

在 Azure Key Vault 中添加新机密

创建的机密会列在“机密”选项卡中，如图 14-25 所示。

![A448765_1_En_14_Fig25_HTML.jpg](img/A448765_1_En_14_Fig25_HTML.jpg)

图 14-25.

在 Azure Key Vault 中创建的机密列表 注意

嵌套部分设置的键应使用 `--` 分隔符创建。

### 将应用程序代码与 Azure Key Vault 集成

现在，我们必须对汽车服务中心应用程序代码进行更改，以便从 Azure Key Vault 读取配置。首先，我们需要在 `ASC.Web` 项目中添加对 `Microsoft.Extensions.Configuration.AzureKeyVault` NuGet 包的引用。

注意

我们需要将 `NewtonsoftJson` NuGet 包添加到 `ASC.Web` 项目中，以使 Azure Key Vault 能在 ASP.NET Core 应用程序中正常工作。

将 NuGet 包添加到 `ASC.Web.csproj` 文件中，如清单 14-1 所示。

```

清单 14-1.
NuGet 包引用
```

更新 `Startup` 类的构造函数，如清单 14-2 所示。我们将从环境变量中读取 Azure Key Vault 的保管库 URL、客户端 ID 和客户端机密。

```
public Startup(IHostingEnvironment env)
{
var builder = new ConfigurationBuilder()
.SetBasePath(env.ContentRootPath)
.AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
.AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true);
if (env.IsDevelopment())
{
// 有关使用用户机密存储的更多详细信息，请参阅 https://go.microsoft.com/fwlink/?LinkID=532709
builder.AddUserSecrets();
}
builder.AddEnvironmentVariables();
Configuration = builder.Build();
if (env.IsProduction())
{
builder.AddAzureKeyVault(Environment.GetEnvironmentVariable("VaultUrl"),
Environment.GetEnvironmentVariable("ClientId"),
Environment.GetEnvironmentVariable("ClientSecret"));
Configuration = builder.Build();
}
}
清单 14-2.
在 Startup 类中配置 Azure Key Vault
```

我们将在 Visual Studio 项目属性的“调试”选项卡中添加环境变量，如图 14-26 所示。

![A448765_1_En_14_Fig26_HTML.jpg](img/A448765_1_En_14_Fig26_HTML.jpg)

图 14-26.

在 ASC.Web 项目的调试配置中添加环境变量 注意

我们在 Visual Studio 项目的调试模式下维护环境变量，以便在本地机器上运行项目时模拟生产环境。在生产环境中，我们将通过部署配置来设置这些值。

在本地运行应用程序。应用程序应能基于 Azure Key Vault 配置顺利运行。

## 创建 Docker 文件

在本节中，我们将为汽车服务中心应用程序创建一个 Docker 文件。Dockerfile 是一个文本文档，包含一组用于构建 Docker 镜像的命令。要构建 Docker 镜像，我们需要一个 Dockerfile 以及一个上下文。上下文不过是一组文件，用于从 Docker 容器中获取所需功能。我们使用 `docker build` 命令从 Dockerfile 构建镜像；镜像的实际构建由 Docker 守护进程完成。一个典型的 `docker build` 命令如清单 14-3 所示。句点 (`.`) 将当前目录作为上下文，`–t ascapp` 为镜像指定一个名称。

```
docker build -t ascapp .
清单 14-3.
Docker 构建命令
```

Docker 守护进程按顺序从上到下执行 Dockerfile 中的指令。在每一步，如果需要，会在创建最终镜像之前创建一个新镜像。Docker 守护进程会在创建新镜像结束时自动清理上下文。

在 `ASC.Solution` 文件夹的根目录下创建一个名为 `Dockerfile`（无扩展名）的文件。Dockerfile 包含 13 个步骤（每行对应一个步骤），如清单 14-4 所示。

```
FROM microsoft/dotnet:1.0.5-sdk
COPY . /app
WORKDIR /app
RUN dotnet restore -s https://dotnet.myget.org/F/aspnetcore-dev/api/v3/index.json -s https://api.nuget.org/v3/index.json
WORKDIR /app/ASC.Tests
RUN dotnet test
WORKDIR /app
RUN dotnet build
EXPOSE 5000/tcp
ENV ASPNETCORE_URLS http://*:5000
ENV ASPNETCORE_ENVIRONMENT Production
WORKDIR /app/ASC.Web
ENTRYPOINT dotnet run
清单 14-4.
Dockerfile
```

步骤如下：

1.  Docker 守护进程从 Docker 仓库中获取 `microsoft/dotnet:1.0.5-sdk`，作为汽车服务中心应用程序 Docker 镜像的基础镜像。微软在 Docker Hub（[`https://hub.docker.com/r/microsoft/dotnet/`](https://hub.docker.com/r/microsoft/dotnet/)）上管理公共镜像，这些镜像可以作为各种需求的基础镜像。我们将使用的基础镜像（microsoft/dotnet:1.0.5-sdk）预装了 dotnet 1.0.5 SDK（微软最新的稳定版 .NET Core SDK）。
2.  将当前目录的所有文件夹和文件递归地从主机复制到 Docker 容器。在我们的案例中，这会将所有代码工件复制到 `/app` 目录。
3.  `WORKDIR` 为后续命令设置工作目录。我们将 `/app` 设置为工作目录，因为所有代码工件都在该位置。
4.  运行 `dotnet restore` 以恢复汽车服务中心解决方案中所有项目的 NuGet 和 MyGet 包依赖项。
5.  将工作目录更改为 `/app/ASC.Tests`。这是运行 xUnit 测试用例所必需的。
6.  执行 `dotnet test` 命令，运行在 `ASC.Tests` 项目中找到的所有 xUnit 测试用例。
7.  将工作目录更改为 `/app`。这是构建整个解决方案所必需的。
8.  执行 `dotnet build` 命令，该命令将构建整个解决方案。
9.  `EXPOSE` 指令用于配置 Docker 容器监听特定端口。我们指定端口 5000。
10. 我们将环境变量 `ASPNETCORE_URLS` 设置为 `http://*:5000`，这是 Kestrel 服务器用于在 Docker 容器内托管汽车服务中心应用程序的端口。
11. 将 `ASPNETCORE_ENVIRONMENT` 环境变量设置为 `Production`。
12. 将工作目录更改为 `/app/ASC.Web`。这是运行应用程序所必需的。
13. 通过将入口点指向 `dotnet run` 命令来配置应用程序运行。



要构建 Docker 镜像，请打开命令行提示符并导航到项目的根目录。执行 `docker build` 命令，如图 14-27 所示。该命令将处理所有步骤，如图 14-28 至 14-33 所示。

![A448765_1_En_14_Fig33_HTML.jpg](img/A448765_1_En_14_Fig33_HTML.jpg)

图 14-33.

步骤 12 到 13 的输出状态

![A448765_1_En_14_Fig32_HTML.jpg](img/A448765_1_En_14_Fig32_HTML.jpg)

图 14-32.

步骤 8 到 11 的输出状态

![A448765_1_En_14_Fig31_HTML.jpg](img/A448765_1_En_14_Fig31_HTML.jpg)

图 14-31.

步骤 5 到 7 的输出状态

![A448765_1_En_14_Fig30_HTML.jpg](img/A448765_1_En_14_Fig30_HTML.jpg)

图 14-30.

步骤 4 的完成状态

![A448765_1_En_14_Fig29_HTML.jpg](img/A448765_1_En_14_Fig29_HTML.jpg)

图 14-29.

步骤 2 到 4 的输出状态

![A448765_1_En_14_Fig28_HTML.jpg](img/A448765_1_En_14_Fig28_HTML.jpg)

图 14-28.

步骤 1 的输出状态

![A448765_1_En_14_Fig27_HTML.jpg](img/A448765_1_En_14_Fig27_HTML.jpg)

图 14-27.

执行 docker build 命令

我们可以通过运行 `docker images` 命令来检查已创建的 Docker 镜像，如图 14-34 所示。

![A448765_1_En_14_Fig34_HTML.jpg](img/A448765_1_En_14_Fig34_HTML.jpg)

图 14-34.

已创建的 Docker 镜像

为了从 Docker 镜像创建容器（在本地机器上并测试 Docker 镜像）并运行应用程序，我们应该执行 `docker run` 命令，如代码清单 14-5 所示。`–p 55641:5000` 用于将宿主机的 55641 端口绑定到 Docker 容器暴露的 5000 端口。`–e` 用于设置环境变量。我们需要为 Automobile Service Center 应用程序设置 Azure Key Vault URL、客户端 ID 和客户端密钥，以便从 Azure Key Vault 检索所有机密（例如连接字符串和 Redis 配置）。`docker run` 命令的最后一个参数是用于创建容器的 Docker 镜像名称。按图 14-35 所示运行该命令。

![A448765_1_En_14_Fig35_HTML.jpg](img/A448765_1_En_14_Fig35_HTML.jpg)

图 14-35.

docker run 命令

```
docker run -p 55641:5000 -e "ClientSecret=[Your app Secret]" -e "ClientId=[Your app Id]" -e "ASPNETCORE_ENVIRONMENT=Production" -e "VaultUrl=https://[Vault Name].vault.azure.net/" ascapp
代码清单 14-5.
Docker run 命令
```

现在我们可以通过 `http://locallhost:55641` 访问该应用程序，如图 14-36 所示。

![A448765_1_En_14_Fig36_HTML.jpg](img/A448765_1_En_14_Fig36_HTML.jpg)

图 14-36.

在 Docker 容器内运行的 Automobile Service Center 应用程序

要检查已创建的容器列表，我们可以运行 `docker ps -a` 命令，如图 14-37 所示。

![A448765_1_En_14_Fig37_HTML.jpg](img/A448765_1_En_14_Fig37_HTML.jpg)

图 14-37.

Docker 容器列表

要找出运行 Docker 容器的 Linux 发行版和版本，我们需要运行 `docker exec container_name cat /etc/os-release` 命令，如图 14-38 所示。

![A448765_1_En_14_Fig38_HTML.jpg](img/A448765_1_En_14_Fig38_HTML.jpg)

图 14-38.

检查 Docker 容器的操作系统版本

现在我们正在运行一个基于 Debian GNU/Linux 8 发行版的 Docker 容器，并托管一个基于 ASP.NET Core 的 Automobile Service Center 应用程序，该应用程序配置了 Azure Key Vault 机密，用于连接 Azure Table 存储和 Azure Redis 缓存。

## 总结

在本章开始时，您学习了软件开发生命周期中构建和部署的基本概念。构建是编译源代码并生成包的过程，而部署则是将构建包复制到托管环境。您探讨了传统上不同机器之间环境不一致的问题，这可能导致应用程序不稳定。现代的容器技术通过将所有必需的环境依赖项与编译后的代码打包成小的容器单元，并将其运送到目标机器进行部署，从而解决了这个问题。您评估了容器相对于传统虚拟机的潜在优势。

Docker 是一个开源容器技术平台，它为软件应用程序提供与基础设施和宿主操作系统的隔离、抽象和自动化。您学习了 Docker 的客户端/服务器架构，其中 Docker 客户端与 Docker 守护进程交互，后者负责构建、运行和分发 Docker 容器的繁重工作。Docker 守护进程与 Docker 注册表（例如 Docker Hub）交互，以拉取和推送各种 Docker 镜像。Docker 镜像是一个只读模板，包含创建 Docker 容器的指令。Docker 容器是环境的一个可运行实例，其上运行着应用程序（基于 Docker 镜像中指定的配置）。您在本地机器上安装了 Docker，以开始 Automobile Service Center 应用程序的容器化过程。

作为准备将 Automobile Service Center 应用程序部署到生产环境的第一步，我们将所有配置移到了 Azure Key Vault。否则，如果配置详细信息存储在诸如 `appsettings.json` 之类的物理配置文件中，就容易受到安全威胁。Azure Key Vault 是 Microsoft Azure 托管的、用于保护所有配置数据（包括密码和连接字符串）的安全服务。然后，您创建了 Azure Table 存储、Azure Redis 缓存实例和 Google Identity 配置，并将所有设置存储在 Azure Key Vault 中。随后，Automobile Service Center 应用程序代码被升级，通过安装 `Microsoft.Extensions.Configuration.AzureKeyVault` NuGet 包并在 `Startup` 类的构造函数中对 `ConfigurationBuilder` 调用其 `AddAzureVault` 扩展方法，来从 Azure Key Vault 读取配置。

您创建了一个 Dockerfile，它使用 `microsoft:dotnet:1.0.5-sdk` 作为基础镜像，并为 Automobile Service Center 应用程序创建了一个 Docker 镜像。该 Dockerfile 将还原、测试、构建和运行 Automobile Service Center 应用程序。您使用 `docker build` 命令构建了 Docker 镜像。最后，您使用 `docker run` 命令运行了 Docker 镜像，并将 Azure Key Vault 的 URL、客户端 ID 和客户端密钥作为环境变量传递。您能够访问 Automobile Service Center 应用程序，该应用程序托管在基于 Debian GNU/Linux 8 发行版的 Docker 容器中，并配置了 Azure Key Vault 机密，用于连接 Azure Table 存储和 Azure Redis 缓存。

## 参考

1. [`https://docs.docker.com/`](https://docs.docker.com/)



# 15. 使用 Docker Cloud 持续部署到 Azure Linux 虚拟机

部署是软件开发生命周期中的关键阶段，几乎被视为将软件交付给最终客户和利益相关者的最后一步。在过去十年中，随着复杂自动化工具和平台的发明，部署流程不断演进和成熟。当今的部署技术不仅提供了可靠的自动化技术，还能通过以最少的资源消耗缩短构建/部署时间来提升整体系统性能。自动化构建系统的一些主要优势如下：

*   由于人工干预减少，可靠性更高，出错概率更低。
*   一键部署易于项目中的任何利益相关者轻松管理。
*   冗余任务极少。
*   准确且省时。
*   易于管理多环境部署。
*   轻松管理环境依赖项和先决条件。
*   提供版本历史和日志以实现可追溯性。
*   快速开发构建和部署，以及自动化的单元测试流程。

持续集成是指在源代码版本控制系统（如 GitHub）中发生提交时，构建和测试源代码的过程。持续部署是指将成功的构建输出传播到不同环境（如测试、预发布和生产环境）的过程。许多持续部署平台可用于将构建自动部署到与源代码版本控制系统持续集成的主机。Travis CI、Circle CI 和 Docker Cloud 是一些持续部署提供商。汽车服务中心应用程序的部署策略包括从 GitHub 构建最新源代码，并创建随后部署到基于 Azure 的 Linux 虚拟机的 Docker 容器。

在前一章中，我们准备了汽车服务中心应用程序以轻松适应生产部署，并探讨了 Docker 容器化的基本概念。我们创建了一个 Dockerfile，通过它生成了一个 Docker 镜像，并在本地环境中运行它以创建一个 Docker 容器。我们成功地在连接到 Azure 存储的基于 Debian Linux 的容器中运行了该应用程序。

在本章中，我们将使用 Docker Cloud，基于与 GitHub 提交的持续集成，即时构建 Docker 镜像和容器。生成的容器将通过 Docker Cloud 的持续部署部署到基于 Linux 的 Azure 虚拟机。

注意

本章是前一章的延续。我建议您阅读第 14 章，以了解汽车服务中心应用程序 Docker 容器化过程的基本概念。

## Docker Cloud 简介

Docker Cloud 是 Docker 平台提供的一项服务，主要帮助编排构建和部署管道。Docker Cloud 提供创建 Docker 镜像、生成 Docker 容器、将容器部署到不同节点、将安全性集成到自动化管道等服务。其主要服务如下：

*   持续集成：从各种源代码版本控制系统（如 GitHub）的最新源代码构建 Docker 镜像。配置带有通知的自动化测试以监控构建质量。
*   云注册表：创建镜像的公共或私有仓库，并为镜像配置自动构建。
*   持续部署：通过创建容器，设置到主机节点的自动部署。在部署成功或失败时发送通知。
*   团队和组织：创建具有不同角色和职责的团队。向不同用户授予权限。为不同团队维护独立项目。
*   应用程序部署：链接到云服务（如 AWS 和 Azure）作为部署基础设施。我们也可以自带主机。

汽车服务中心应用程序的 Docker 编排如图 15-1 所示。开发者将代码提交到 GitHub，这会触发编排过程。Docker Cloud 将从 GitHub 分支检出代码，自动构建镜像并将其存储在 Docker 仓库中。Docker 服务立即启动并生成容器，最后将容器自动部署到在 Docker Cloud 配置的各个节点。

![A448765_1_En_15_Fig1_HTML.jpg](img/A448765_1_En_15_Fig1_HTML.jpg)

图 15-1.

汽车服务中心应用程序的 Docker 编排

让我们从创建 Docker Cloud 帐户开始。访问 [`https://cloud.docker.com/`](https://cloud.docker.com/) ，如图 15-2 所示。

![A448765_1_En_15_Fig2_HTML.jpg](img/A448765_1_En_15_Fig2_HTML.jpg)

图 15-2.

Docker Cloud 主页

成功注册后，一封激活链接将发送到注册的电子邮件帐户，如图 15-3 所示。

![A448765_1_En_15_Fig3_HTML.jpg](img/A448765_1_En_15_Fig3_HTML.jpg)

图 15-3.

Docker Cloud 激活邮件

点击“确认您的电子邮件”链接，并通过登录 Docker Cloud 激活帐户，如图 15-4 所示。

![A448765_1_En_15_Fig4_HTML.jpg](img/A448765_1_En_15_Fig4_HTML.jpg)

图 15-4.

成功登录 Docker Cloud

通过切换 Swarm 模式选项（位于 Docker Cloud 徽标左侧，如图 15-5 所示）关闭 Swarm 模式。本书中我们不会使用 Docker Swarm。

![A448765_1_En_15_Fig5_HTML.jpg](img/A448765_1_En_15_Fig5_HTML.jpg)

图 15-5.

Docker Swarm 模式已关闭



## 为持续部署创建 Azure 节点

在本节中，我们将创建一个 Azure 虚拟机，作为汽车服务中心应用程序的主机。首先，我们需要在 Docker Cloud 中激活一个 Azure 账户。转到“云设置”选项卡，如图 15-6 所示。

![A448765_1_En_15_Fig6_HTML.jpg](img/A448765_1_En_15_Fig6_HTML.jpg)

图 15-6.

Docker Cloud 设置

点击 Microsoft Azure 的“连接提供商”选项，如图 15-7 所示。

![A448765_1_En_15_Fig7_HTML.jpg](img/A448765_1_En_15_Fig7_HTML.jpg)

图 15-7.

连接 Microsoft Azure 提供商

“添加 Azure 凭据”弹出窗口打开，如图 15-8 所示。

![A448765_1_En_15_Fig8_HTML.jpg](img/A448765_1_En_15_Fig8_HTML.jpg)

图 15-8.

“添加 Azure 凭据”弹出窗口

点击“下载管理证书”，这将下载一个证书文件。登录 Azure 门户，并在“订阅”选项卡下上传下载的证书，如图 15-9 所示。

![A448765_1_En_15_Fig9_HTML.jpg](img/A448765_1_En_15_Fig9_HTML.jpg)

图 15-9.

将证书上传到 Azure 订阅管理证书

上传完成后，复制 Azure 订阅 ID，并将其粘贴到 Docker 门户弹出窗口的“订阅 ID”字段中，如图 15-10 所示。

![A448765_1_En_15_Fig10_HTML.jpg](img/A448765_1_En_15_Fig10_HTML.jpg)

图 15-10.

在 Docker Cloud 配置 Azure 订阅 ID

点击“保存”。保存成功后，Azure 订阅将在 Docker 门户中启用，如图 15-11 所示。

![A448765_1_En_15_Fig11_HTML.jpg](img/A448765_1_En_15_Fig11_HTML.jpg)

图 15-11.

在 Docker Cloud 启用 Azure 连接

现在，我们将创建 Azure VM 节点，该节点可用作汽车服务中心应用程序的主机。导航到“节点集群”选项卡，如图 15-12 所示。

![A448765_1_En_15_Fig12_HTML.jpg](img/A448765_1_En_15_Fig12_HTML.jpg)

图 15-12.

Docker Cloud 中的“节点集群”选项卡

点击“创建”按钮进入“节点集群/向导”页面，如图 15-13 所示，并开始在 Azure 云中创建节点。输入集群名称，将提供商设置为 Microsoft Azure，并将区域设置为东亚（或选择任何其他区域）。我们将创建一个 Basic A0 虚拟机。选择默认的 60GB 大小，并将节点数设置为 1。

![A448765_1_En_15_Fig13_HTML.jpg](img/A448765_1_En_15_Fig13_HTML.jpg)

图 15-13.

在 Docker Cloud 中以 Azure 为基础架构提供商创建新的节点集群

注意

Docker Cloud 会提示为额外节点提供付款信息。在免费计划中，我们只能设置一个托管节点。目前，仅配置一个节点。

点击“启动节点集群”按钮。Docker 将开始配置 Azure 节点，如图 15-14 所示。

![A448765_1_En_15_Fig14_HTML.jpg](img/A448765_1_En_15_Fig14_HTML.jpg)

图 15-14.

在 Azure 中设置新节点集群的状态

设置节点需要一些时间。完成后，我们将看到“已部署”消息，如图 15-15 所示。如果我们想终止此节点，请点击“终止”。

![A448765_1_En_15_Fig15_HTML.jpg](img/A448765_1_En_15_Fig15_HTML.jpg)

图 15-15.

在 Azure 中成功配置新节点集群

如果我们访问 Azure 门户，应该会看到已创建的虚拟机及其云服务和存储，如图 15-16 所示。

![A448765_1_En_15_Fig16_HTML.jpg](img/A448765_1_En_15_Fig16_HTML.jpg)

图 15-16.

在 Azure 门户中创建的虚拟机

注意

默认情况下，通过 Docker Cloud 创建的虚拟机没有任何可通过 SSH 访问的凭据，因此我们将无法通过 SSH 登录到虚拟机。

## 与 GitHub 仓库集成的 Docker Cloud 持续集成

在本节中，我们将配置 Docker Cloud 以连接到在 GitHub 上进行版本管理的汽车服务中心源代码。转到 Docker Cloud 中的“云设置”选项卡，并查看“源代码提供商”部分，如图 15-17 所示。

![A448765_1_En_15_Fig17_HTML.jpg](img/A448765_1_En_15_Fig17_HTML.jpg)

图 15-17.

Docker Cloud 设置中的源代码提供商

点击“连接提供商”选项。GitHub 登录屏幕打开，如图 15-18 所示。输入汽车服务中心仓库所有者的凭据并登录。

![A448765_1_En_15_Fig18_HTML.jpg](img/A448765_1_En_15_Fig18_HTML.jpg)

图 15-18.

将 GitHub 与 Docker Cloud 关联的 GitHub 登录提示

登录成功后，将显示“授权同意”页面。点击“授权 Docker”按钮，如图 15-19 所示。

![A448765_1_En_15_Fig19_HTML.jpg](img/A448765_1_En_15_Fig19_HTML.jpg)

图 15-19.

授权 GitHub 允许 Docker Cloud 访问

授权成功后，我们将看到 GitHub 已连接到 Docker Cloud，如图 15-20 所示。

![A448765_1_En_15_Fig20_HTML.jpg](img/A448765_1_En_15_Fig20_HTML.jpg)

图 15-20.

GitHub 与 Docker Cloud 关联



## 从 Docker Cloud 持续部署到 Azure 节点

在前面的章节中，我们创建了一个 Azure 节点作为主机，并将 Docker Cloud 与 GitHub 集成，以获取 Automobile Service Center 应用程序的最新源代码。在本节中，我们将根据 GitHub 源代码构建一个镜像，并将其保存在 Docker 仓库中。我们还将根据创建的镜像构建一个 Docker 容器，并将其推送到 Azure 节点。

首先，我们来创建一个 Docker 仓库。导航到 **Repositories** 选项卡，然后点击 **Create**，如图 15-21 所示。

![A448765_1_En_15_Fig21_HTML.jpg](img/A448765_1_En_15_Fig21_HTML.jpg)

**图 15-21.** Docker Cloud 的 Repositories 选项卡

输入镜像的名称、描述和可见性，如图 15-22 所示。选择 `AutomobileServiceCenter.Core` GitHub 仓库作为构建此镜像的源仓库。点击 **Create** 按钮。

![A448765_1_En_15_Fig22_HTML.jpg](img/A448765_1_En_15_Fig22_HTML.jpg)

**图 15-22.** 新 Docker 仓库的详细信息

现在，我们将配置在每次 GitHub 仓库提交或推送时自动构建镜像。导航到已创建的 `ascimage` Docker 仓库的 **Builds** 选项卡，如图 15-23 所示。

![A448765_1_En_15_Fig23_HTML.jpg](img/A448765_1_En_15_Fig23_HTML.jpg)

**图 15-23.** Docker 仓库的 Build 选项卡

点击 **Configure Automated Builds** 按钮。选择 **Build On My Own Nodes** 选项。确保选择 `master` 分支作为源，将 **Build Context** 设置为句点 (`.`)，并打开 **Autobuild**。关闭默认启用的 **Build Caching**。输入 Automobile Service Center 应用程序所依赖的所有环境变量——`ClientSecret`、`ClientId`、`ASPNETCORE_ENVIRONMENT` 和 `VaultUrl`，如图 15-24 所示。应用程序需要配置这些环境变量，才能从 Azure Key Vault 获取所有配置信息。点击 **Save**。

![A448765_1_En_15_Fig24_HTML.jpg](img/A448765_1_En_15_Fig24_HTML.jpg)

**图 15-24.** Docker 仓库的自动构建

至此，我们可以测试构建过程。将 `AutomobileServiceCenter.Core` 仓库的 `dev` 分支与 GitHub 上的 `master` 分支合并，这应该会触发一次 Docker 构建，如图 15-25 所示。

![A448765_1_En_15_Fig25_HTML.jpg](img/A448765_1_En_15_Fig25_HTML.jpg)

**图 15-25.** 由 GitHub 提交触发的 Docker Cloud 构建过程

构建开始后，我们将看到中间状态，如图 15-26 所示。

![A448765_1_En_15_Fig26_HTML.jpg](img/A448765_1_En_15_Fig26_HTML.jpg)

**图 15-26.** Docker 仓库构建的中间状态

构建完成后，我们将看到如图 15-27 所示的状态。

![A448765_1_En_15_Fig27_HTML.jpg](img/A448765_1_En_15_Fig27_HTML.jpg)

**图 15-27.** Docker 仓库构建成功状态

整体构建状态如图 15-28 所示。标记为红色的构建是我之前尝试失败的构建。

![A448765_1_En_15_Fig28_HTML.jpg](img/A448765_1_En_15_Fig28_HTML.jpg)

**图 15-28.** Docker 仓库的构建活动

构建成功后，我们应该能在 Docker Hub 中找到该 Docker 镜像，如图 15-29 所示。Docker Hub 是基于云的注册表，用于保存所有 Docker 镜像并将其链接到代码仓库。

![A448765_1_En_15_Fig29_HTML.jpg](img/A448765_1_En_15_Fig29_HTML.jpg)

**图 15-29.** Docker Hub 中列出的 Docker 镜像

现在，我们将部署使用该 Docker 镜像构建的容器。要部署容器，我们需要创建一个服务。导航到 **Services** 选项卡，如图 15-30 所示。

![A448765_1_En_15_Fig30_HTML.jpg](img/A448765_1_En_15_Fig30_HTML.jpg)

**图 15-30.** Docker Cloud 的 Services 选项卡

点击 **Create** 按钮，然后导航到 **My Repositories** 选项卡。选择 `ascimage`，如图 15-31 所示。

![A448765_1_En_15_Fig31_HTML.jpg](img/A448765_1_En_15_Fig31_HTML.jpg)

**图 15-31.** 使用 ascimage 创建 Docker 服务

将 **Deployment Strategy** 设置为 **Every Node**，并将 **Deployment Constraints** 设置为 `nodecluster-name=asc1`，如图 15-32 所示。

![A448765_1_En_15_Fig32_HTML.jpg](img/A448765_1_En_15_Fig32_HTML.jpg)

**图 15-32.** Docker 服务的部署策略和约束

打开 **Autoredeploy** 选项，如图 15-33 所示。

![A448765_1_En_15_Fig33_HTML.jpg](img/A448765_1_En_15_Fig33_HTML.jpg)

**图 15-33.** 为 Docker 服务打开 Autoredeploy 选项

输入端口 80 作为已发布端口，如图 15-34 所示。容器的端口 5000 映射到节点的端口 80。

![A448765_1_En_15_Fig34_HTML.jpg](img/A448765_1_En_15_Fig34_HTML.jpg)

**图 15-34.** 配置 80 作为节点端口

输入 Automobile Service Center 应用程序的环境变量，如图 15-35 所示。

![A448765_1_En_15_Fig35_HTML.jpg](img/A448765_1_En_15_Fig35_HTML.jpg)

**图 15-35.** Docker 服务中的环境变量配置

点击 **Create and Deploy** 选项。导航到 **Containers** 选项卡，您应该会看到正在创建的容器，如图 15-36 所示。

![A448765_1_En_15_Fig36_HTML.jpg](img/A448765_1_En_15_Fig36_HTML.jpg)

**图 15-36.** 创建和部署 Docker 容器

一段时间后，容器将启动并运行，如图 15-37 所示。

![A448765_1_En_15_Fig37_HTML.jpg](img/A448765_1_En_15_Fig37_HTML.jpg)

**图 15-37.** 在 Docker Cloud 中创建的容器

在节点的 **General settings** 中找到虚拟机 IP 地址，如图 15-38 所示。

![A448765_1_En_15_Fig38_HTML.jpg](img/A448765_1_En_15_Fig38_HTML.jpg)

**图 15-38.** Docker Cloud 中的节点详细信息

导航到该 IP 地址。您应该会看到托管的应用程序，如图 15-39 所示。

![A448765_1_En_15_Fig39_HTML.jpg](img/A448765_1_En_15_Fig39_HTML.jpg)

**图 15-39.** 托管在 Azure 节点上的 Automobile Service Center 应用程序

同时，我们也可以使用 DNS 名称访问该应用程序，该名称可以从 Azure 门户的虚拟机概览中获取，如图 15-40 所示。

![A448765_1_En_15_Fig40_HTML.jpg](img/A448765_1_En_15_Fig40_HTML.jpg)

**图 15-40.** Azure 门户中的虚拟机详细信息

现在我们已经知道了域名，可以使用 DNS 名称更新 Google Identity 设置，如图 15-41 所示。

![A448765_1_En_15_Fig41_HTML.jpg](img/A448765_1_En_15_Fig41_HTML.jpg)

**图 15-41.** 更新 Google Identity 重定向 URI

现在，我们可以使用 DNS 名称访问该应用程序，并使用 Google Identity 登录，如图 15-42 所示。

![A448765_1_En_15_Fig42_HTML.jpg](img/A448765_1_En_15_Fig42_HTML.jpg)

**图 15-42.** 通过 Google 单点登录访问 Automobile Service Center 应用程序

现在，我们可以对 GitHub 上 `AutomobileServiceCenter.Core` 仓库的 `master` 分支进行提交。整个持续集成和持续部署编排将立即启动。很快，最新的代码将被部署到 Azure 节点，并可供客户使用。



## 自带节点集成 Docker

在上一节中，我们通过 Docker Cloud 创建了一台 Azure 虚拟机，并编排了整个持续集成与持续部署工作流。在本节中，我们将使用自己的宿主机（任意网络上的任意机器）。为了模拟我们自己的机器，我们将创建一个基于 Azure 的 Ubuntu 虚拟机，如图 15-43 所示。

![A448765_1_En_15_Fig43_HTML.jpg](img/A448765_1_En_15_Fig43_HTML.jpg)

图 15-43.

在 Azure 平台上创建 Ubuntu 服务器

输入基本信息，如图 15-44 所示。我们正在使用用户名和密码配置虚拟机。选择 **DS1_V2 标准 1 核 3.5GB 内存** 虚拟机模板作为大小。保留所有其他默认设置以创建虚拟机。

![A448765_1_En_15_Fig44_HTML.jpg](img/A448765_1_En_15_Fig44_HTML.jpg)

图 15-44.

Ubuntu 虚拟机配置

虚拟机设置完成后，我们将在 Azure 门户中创建如图 15-45 所示的服务。

![A448765_1_En_15_Fig45_HTML.jpg](img/A448765_1_En_15_Fig45_HTML.jpg)

图 15-45.

在 Azure 门户中创建的虚拟机

现在我们已经创建了 Azure 虚拟机，可以将其作为节点引入 Docker Cloud。导航到“节点”部分，如图 15-46 所示。

![A448765_1_En_15_Fig46_HTML.jpg](img/A448765_1_En_15_Fig46_HTML.jpg)

图 15-46.

Docker Cloud 中的“节点”部分

注意：我删除了上一节中创建的 Azure 节点，以演示如何将自己的节点引入 Docker Cloud。

点击“引入你的节点”按钮。一个包含 `curl` 命令的弹出窗口将打开，如图 15-47 所示。它还建议在虚拟机上打开端口 2375、6783/tcp 和 6783/udp。除了这些端口，我们还要添加端口 80，用于处理 HTTP 流量。

![A448765_1_En_15_Fig47_HTML.jpg](img/A448765_1_En_15_Fig47_HTML.jpg)

图 15-47.

在 Docker Cloud 中生成的 curl 命令

要为 Azure 虚拟机添加端口，请导航到“网络安全组”（与我们的新虚拟机关联），如图 15-48 所示。

![A448765_1_En_15_Fig48_HTML.jpg](img/A448765_1_En_15_Fig48_HTML.jpg)

图 15-48.

Ubuntu 虚拟机的网络安全组

选择“入站安全规则”。点击“添加”以添加新的入站规则。添加端口 2375、6783/tcp、6783/udp 和 80，如图 15-49 至 15-52 所示；然后点击“确定”。

![A448765_1_En_15_Fig52_HTML.jpg](img/A448765_1_En_15_Fig52_HTML.jpg)

图 15-52.

为 Ubuntu 虚拟机创建 HTTP 端口 80 的入站规则

![A448765_1_En_15_Fig51_HTML.jpg](img/A448765_1_En_15_Fig51_HTML.jpg)

图 15-51.

为 Ubuntu 虚拟机创建端口 6783/TCP 的入站规则

![A448765_1_En_15_Fig50_HTML.jpg](img/A448765_1_En_15_Fig50_HTML.jpg)

图 15-50.

为 Ubuntu 虚拟机创建端口 6783/UDP 的入站规则

![A448765_1_En_15_Fig49_HTML.jpg](img/A448765_1_En_15_Fig49_HTML.jpg)

图 15-49.

为 Ubuntu 虚拟机创建端口 2375 的入站规则

所有添加的端口都会显示出来，如图 15-53 所示。

![A448765_1_En_15_Fig53_HTML.jpg](img/A448765_1_En_15_Fig53_HTML.jpg)

图 15-53.

为 Ubuntu 虚拟机创建的入站端口规则

要运行从 Docker 获取的 `curl` 命令，我们需要访问虚拟机终端。要访问终端，请下载并安装 Putty SSH 和 Telnet 客户端（[`www.putty.org`](http://www.putty.org)）到本地环境。

运行 Putty 客户端并输入虚拟机 IP 地址（可在虚拟机的“概述”选项卡中找到），如图 15-54 所示。然后点击“连接”。

![A448765_1_En_15_Fig54_HTML.jpg](img/A448765_1_En_15_Fig54_HTML.jpg)

图 15-54.

使用 Putty 客户端连接到 Ubuntu 虚拟机终端

我们会收到一个缓存虚拟机主机密钥的警报，如图 15-55 所示。点击“否”。

![A448765_1_En_15_Fig55_HTML.jpg](img/A448765_1_En_15_Fig55_HTML.jpg)

图 15-55.

显示缓存虚拟机主机密钥的警报

通过提供用户名和密码（我们在创建虚拟机时提供的）登录控制台，如图 15-56 所示。

![A448765_1_En_15_Fig56_HTML.jpg](img/A448765_1_En_15_Fig56_HTML.jpg)

图 15-56.

成功登录后的 Ubuntu 虚拟机终端

要成为虚拟机上的 root 用户，请运行 `sudo –s` 命令，如图 15-57 所示。

![A448765_1_En_15_Fig57_HTML.jpg](img/A448765_1_En_15_Fig57_HTML.jpg)

图 15-57.

在终端成为 root 用户

现在运行我们从 Docker Cloud 获取的 `curl` 命令，如图 15-58 所示。它将在虚拟机上下载并安装 Docker Cloud 代理。

![A448765_1_En_15_Fig58_HTML.jpg](img/A448765_1_En_15_Fig58_HTML.jpg)

图 15-58.

在 Ubuntu 虚拟机终端执行 curl 命令

Docker Cloud 门户中的弹出窗口将检测到 `curl` 命令的执行，如图 15-59 所示。

![A448765_1_En_15_Fig59_HTML.jpg](img/A448765_1_En_15_Fig59_HTML.jpg)

图 15-59.

Docker Cloud 检测到节点连接

新创建的节点显示在“节点”选项卡中，如图 15-60 所示。

![A448765_1_En_15_Fig60_HTML.jpg](img/A448765_1_En_15_Fig60_HTML.jpg)

图 15-60.

已载入的节点列在 Docker Cloud 的“节点”部分

点击“标签”图标并添加 `asc1` 作为标签，如图 15-61 所示。

![A448765_1_En_15_Fig61_HTML.jpg](img/A448765_1_En_15_Fig61_HTML.jpg)

图 15-61.

在 Docker Cloud 中为节点添加标签

现在我们将新添加的节点关联到 Docker 服务。编辑 Docker 服务并添加 `asc1` 标签作为部署约束，如图 15-62 所示。

![A448765_1_En_15_Fig62_HTML.jpg](img/A448765_1_En_15_Fig62_HTML.jpg)

图 15-62.

使用 `asc1` 标签作为部署约束配置 Docker 服务

保存更改。从“操作”菜单中，选择“重新部署”选项，如图 15-63 所示。

![A448765_1_En_15_Fig63_HTML.jpg](img/A448765_1_En_15_Fig63_HTML.jpg)

图 15-63.

重新部署 Docker 服务中的容器

出现确认弹出窗口，如图 15-64 所示。点击“重新部署”按钮。

![A448765_1_En_15_Fig64_HTML.jpg](img/A448765_1_En_15_Fig64_HTML.jpg)

图 15-64.

确认重新部署 Docker 服务中的容器

现有容器将被终止，并创建新容器。当新容器可用时，Docker 会将它们部署到 `asc1` 标签中指定的节点上，如图 15-65 所示。

![A448765_1_En_15_Fig65_HTML.jpg](img/A448765_1_En_15_Fig65_HTML.jpg)

图 15-65.

部署到节点的新容器

使用虚拟机 IP 地址访问“汽车服务中心”应用程序。您应该能够看到该应用程序，如图 15-66 所示。

![A448765_1_En_15_Fig66_HTML.jpg](img/A448765_1_En_15_Fig66_HTML.jpg)

图 15-66.

使用 Ubuntu 服务器虚拟机的 IP 地址访问汽车服务中心应用程序



## 汽车服务中心与 .NET Core 2.0

技术领域日新月异的变化是不可避免的，这一过程旨在为开发者提供新的工具和平台，以解决复杂问题。我们以 .NET Core 1.0.3 作为基础版本开启本章，而现在，1.1.2 已成为长期支持版本。微软还发布了 .NET Core 的下一个主要版本，即 2.0。

将汽车服务中心应用程序升级到 .NET Core 2.0 面临以下主要障碍：

*   ASP.NET Core SignalR 尚未发布。根据 GitHub 上的最新信息，它将在未来几周内发布（ [`https://github.com/aspnet/SignalR/issues/429#issuecomment-323562878`](https://github.com/aspnet/SignalR/issues/429#issuecomment-323562878) ）。
*   我们使用了 ElCamino NuGet 包来将 ASP.NET Core Identity 与 Azure 云存储集成。此 NuGet 包与 ASP.NET Core Identity 2.0 不兼容（ [`https://github.com/dlmelendez/identityazuretable/issues/23`](https://github.com/dlmelendez/identityazuretable/issues/23) ）。
*   Entity Framework Core 团队仍在努力为 Azure 表存储等非关系型数据库提供支持（ [`https://github.com/aspnet/EntityFrameworkCore/wiki/Roadmap`](https://github.com/aspnet/EntityFrameworkCore/wiki/Roadmap) ）。

注意

在升级到最新的 .NET Core 2.0 版本之前，应评估包依赖项的兼容性。

由于上述障碍，我们不打算将汽车服务中心应用程序升级到 .NET Core 2.0。

ASP.NET Core 2.0 包含许多新功能，包括：

*   支持 .NET Standard 2.0，从而可以访问更广泛的 API。
*   ASP.NET Core 元包将包含所有必需的 ASP.NET 和 EF Core 包。
*   可以使用 ASP.NET Core Razor 页面来创建无需控制器的页面。
*   可选择将 Razor 和视图编译为程序集，而非 CSHTML 文件。
*   对 Kestrel 服务器进行了改进，使其更适合基于 Internet 的应用程序。
*   `IConfiguration`、`ILogger` 和 `IHostingEnvironment` 可在 Web 主机层进行配置。
*   扩展了操作系统支持。一个操作系统下的所有发行版（例如 Linux 发行版）将被视为一个版本。例如，所有 Linux 变体都将被视为 Linux。
*   对 `TempData`、`IHostedServices`、`IHostingStartup` 和 `Logging` API 进行了改进。
*   支持 Visual Basic 语言。
*   对应用程序洞察提供了极佳支持，甚至无需在应用程序中编写一行代码。

我们计划在 2018 年第一季度或更晚，只有在获得对 SignalR 和其他必要依赖项的支持后，才将汽车服务中心代码升级到 .NET Core 2.0。在此之前，我们可以探索 .NET 和 ASP.NET Core 的新功能。

## 推荐练习

我建议进行以下练习来扩展汽车服务中心应用程序，这将使您获得更多技术经验：

1.  开发一个管理备件库存的模块。这些页面可以类似于主数据管理模块。将创建的备件与特定的服务请求关联起来。
2.  创建一个屏幕，根据备件和人工成本显示为服务请求生成的发票。将包含详细信息的完整发票通知给客户。
3.  为服务工程师账户集成双因素身份验证。
4.  探索 Azure 容器服务，并转变汽车服务中心应用程序的部署策略以支持 Docker Swarm。
5.  完成 xUnit 测试用例以覆盖整个代码库。
6.  集成使用 Facebook 和 Twitter 身份验证提供程序的单点登录。

注意

上述推荐练习的解决方案超出了本书的范围。

## 总结

在本章中，您了解了自动化部署系统在软件开发生命周期中的相关性和重要性。新的自动化部署系统提供了简单、可靠且准确的部署策略，支持多种环境，同时最大限度地减少冗余的手动任务，从而最大化整体系统生产力。许多持续部署平台可用于在持续集成和源代码版本控制系统的支持下，自动触发向主机部署。我们将使用 Docker 平台为汽车服务中心应用程序从 GitHub 构建最新源代码，并将其部署到基于 Azure 的 Linux 虚拟机。

Docker Cloud 是 Docker 平台提供的一项服务，主要帮助编排构建和部署管道。您了解了 Docker 编排，该过程首先从源代码版本控制系统获取最新源代码，然后根据 Dockerfile 中指定的规范从源代码自动构建 Docker 镜像。镜像构建成功后，Docker 服务将启动并生成 Docker 容器，这些容器最终部署到配置了 Docker 引擎的主机。接着，您在 Docker Cloud 创建了一个免费订阅账户。

您将 Docker 与 Azure 订阅连接起来，这有助于在 Docker 平台上设置新节点或接入现有节点。随后，您在东亚 Azure 数据中心创建了一个包含单个节点的节点集群。该节点可以在 Azure 门户中进行维护，同时也可以从 Docker 门户终止该节点。然后，您将 Docker 与 GitHub 连接，并使用 GitHub 的 `AutomobileServiceCenter.Core` 作为源代码仓库创建了一个 Docker 仓库。Docker 仓库配置为使用 GitHub 仓库的主分支，并开启了自动构建。汽车服务中心应用程序所需的环境变量作为带值的参数进行了指定。您通过将开发分支与 GitHub 上的主分支合并来触发 Docker 构建。Docker 构建成功后，生成的镜像将可在 Docker Hub 上使用。

您从 Docker 镜像创建了一个 Docker 服务，并将该服务配置为在具有特定标签的每个节点上部署容器。您还配置了其他选项，包括自动重新部署、HTTP 端口和环境变量。配置完成后，容器被部署到虚拟机节点。您能够通过虚拟机的 IP 地址访问汽车服务中心应用程序。

在本章的最后一节，您学习了如何将自己的节点接入 Docker Cloud。为了模拟您自己的主机，您创建了一个基于 Azure 的 Ubuntu 服务器，并为其配置了 Docker 集成所需的端口。使用 Putty，您在虚拟机的终端上运行了 Docker 提供的 `curl` 命令，该命令安装了 Docker Cloud 代理。然后，您触发了 Docker 服务的重新部署，该操作重新生成并将汽车服务中心应用程序的容器部署到了虚拟机。通过使用虚拟机的 IP 地址，您能够访问该应用程序。



## 结语

任何企业成功的关键要诀在于以客户为中心，为正确的问题提供正确的解决方案。软件行业也不例外。软件行业非凡的进步速度不仅开辟了不同的商业机遇，也为技术挑战提供了卓越的解决方案。理解并实施正确的技术以丰富业务解决方案，并围绕现有技术建立卓越能力，是近年来大多数组织面临的最常见问题。本书展示了一种软件开发方法，用于提供端到端的应用程序开发，从而围绕一些现代技术建立卓越能力。

在本书的旅程中，你看到了为满足整体业务工作流而用于不同目的的各种技术：使用 Google 平台进行身份验证并将用户信息存储在 Azure 存储中，通过使用 Docker 容器运行 ASP.NET Core 应用程序，使用 Twilio 发送短信通知以及使用 SignalR 发送 Web 通知，并在 Azure Redis 缓存中维护主数据缓存。这些集成得益于强大的开源技术和社区的发展而成为现实。

我衷心感谢微软和开源社区的开发者们，他们提供了本书中持续使用的优秀平台和工具包。希望你喜欢本书的内容，并学到了一些有趣的新知识。期待在另一段有趣的旅程中与你再次相见。

## 参考

1.  [`https://docs.docker.com/`](https://docs.docker.com/)



索引 A AccountController 管理员账户，设置 AccountController API 和方法 ApplicationDbContext ApplicationSettings 类 ASCAspNetIndex 表 ASCAspNetRoles 表 ASCAspNetUsers 表 ASC.Web 项目 Azure 表存储 Configure 方法 ConnectionString 设置 Entity Framework Core IIdentitySeed 接口 Seed 方法 应用程序代码开发 ApplicationSettings 类 ASP.NET Core 框架 ASP.NET Identity 优势 实现 原子性、一致性、隔离性和持久性 (ACID) 属性 身份验证 授权 自动化构建系统 优势 汽车服务中心应用 动态 JSON 驱动的导航菜单 ASC.Utilities 项目 ASC.Web 项目 CreateNavigationCacheAsync 方法 特性 INavigationCacheOperations 接口 NavigationMenuItem 实例 属性 _SecureLayout.cshtml 服务工程师 实现区域 账户模块 配置 配置区域 Configure 方法 Dashboard 操作 文件夹结构 注销和重置密码表单 MasterData 控制器 服务请求 ServiceRequests 模块 用户账户管理 和 .NET Core 2.0 Azure Key Vault 配置 访问策略 应用程序注册 ASC 资源组 ASCVault ASCWeb 已注册应用程序 密钥和机密 权限 安全密钥 应用程序代码，集成 Azure 表存储和 Azure Redis 缓存 创建机密 Azure 存储 优势 通过快照审计数据 汽车服务中心解决方案 自动分区系统 Azure 表存储 工作单元模式 BaseEntity 的属性 CommitTransaction 方法 CreateRollbackAction 方法 CreateTableAsync 方法 自定义回滚逻辑 数据库 ExecuteAsync 方法 IRepository 接口 IUnitOfWork 接口 Repository<T> 类 事务 UnitOfWork 类 Blob 存储 CRUD 操作 定义 多样化的操作系统 实体 文件存储 PartitionKey 和 RowKey 性能层级 队列存储 复制选项 可扩展性 SDK 和存储模拟器 Book 实体 CloudStorageAcccount 实例 实体 .NET Core 控制台应用 WindowsAzure.Storage NuGet 包 存储服务 表存储 Timestamp 属性 B Blob 存储 构建过程 捆绑和压缩技术 bundleconfig.json 文件 BundlerMinifier.Core 包 开发模式 编辑 ASC.Web.csproj 选项 改进 Material Icons 引用 PreBuildScript 部分 生产模式 Visual Studio 解决方案 商业智能 (BI) 工具 C ClaimsPrincipal，用户信息 管理员详细信息 ClaimsPrincipalExtensions CurrentUser 对象 GetCurrentUserDetails HttpContextAccessor 依赖 用户详细信息，显示 代码优化阶段 命令行界面 (CLI) 商用现成产品 (COTS) ConfigureServices 方法 容器 容器技术 优势 Docker 参见 Docker 持续部署 (CD) Azure 节点 自动构建按钮 自动重新部署选项 Azure 门户 构建选项卡 构建状态 容器 凭据弹出窗口 部署选项 Docker 镜像 下载管理认证 环境变量 Google 身份设置 托管应用 节点集群选项卡 端口 80 作为已发布端口 仓库选项卡 服务选项卡 使用 ascimage 的服务 策略和约束 订阅 ID 虚拟机 持续集成 (CI) 使用 GitHub 仓库构建 授权 源代码提供商 测试 第三方提供商 另请参见 Travis CI 创建、读取、更新和删除 (CRUD) 操作 客户管理视图 D Dashboard 视图 活跃服务工程师 管理员和服务工程师角色 审计表 客户登录 Dashboard.cshtml DashboardViewModel DataTable 扩展 IRepository 类 FindAllByQuery 方法 GetActiveServiceRequests 方法 GetDashboardServiceEngineersQuery 方法 GetServiceRequestsByRequestedDateAndStatus 方法 GetServiceRequestsFromAudit 方法 目标 无活跃服务请求消息 无服务请求 可重用视图 服务请求审计信息 _ServiceRequestGrid 部分视图 静态类 依赖注入 (DI) 部署技术 Docker 架构 容器文件 参见 Dockerfile 镜像 安装 Swarm 版本命令 Docker Cloud 激活 电子邮件 应用部署 云仓库 持续部署 持续集成 警报 asc1 作为标签 容器 curl 命令 部署约束 使用 GitHub 仓库 入站安全规则 网络安全组 节点连接 节点部分 Putty 客户端 重新部署选项 根用户 虚拟机 主页 登录 Swarm 模式已关闭 团队和组织 Dockerfile 完成状态 docker build 命令 Docker 容器 Docker 镜像 docker run 命令 输出状态 领域驱动开发 (DDD) E 异常处理框架 优势 实现 Configure 方法 ConfigureServices 方法 CustomError 视图 CustomExceptionFilter ExceptionFilterAttribute ExceptionLog 表 TestException 操作 F 流体图像技术 忘记密码功能 POST 操作 表单 G, H 异地冗余存储 Git Bash，汽车服务中心源代码 ApplicationTitle 条目 AutomobileServiceCenterDev 的电子邮件 在 dev 分支上的更改 协作者邀请 提交历史 冲突代码 dev 分支 git diff 命令 git fetch 命令 GitHub 凭据 .gitignore 文件 Git 本地仓库，更改 git log 命令 gitmerge 命令 git reset 命令 git show 命令 Git 用户配置 KDiff3 工具 本地 Git 仓库 操作已中止消息 将 master 分支推送到 origin 项目协作者 项目位置 README 文件 远程仓库 shell 暂存和上游更改 状态 GitHub Desktop 应用 开发者体验 个人资料导航 快速设置指南 仓库 选择计划 使用 Visual Studio 注册 分支选项卡 更改选项卡 克隆选项 提交评论 提交合并更改 确认对话框 冲突选项 HomeController 的 Contact 操作 dev 分支提交 获取选项 历史视图 忽略这些本地项目选项 KDiff3 工具 从分支合并选项 待处理提交 项目主页 还原操作 同步选项卡 团队资源管理器 用户配置 用户设置 Gmail 身份验证提供程序 汽车服务中心应用 Azure 表存储 客户端 ID 和机密 创建凭据按钮 Dashboard 视图 ExternalLogin POST 操作 ExternalLoginConfirmation POST 操作 外部登录确认视图 Google+ API Google 控制台 Google 中间件 JSON 凭据文件 Login.cshtml 登录屏幕 注册确认视图 双因素身份验证屏幕 Google 的 Material Design 参见 Material Design I IEmailSender 和 ISmsSender 服务 国际化 ConfigureServices 方法 _Layout.cshtml 本地化字符串 Material 样式 RequestLocalization 中间件 资源文件 _SecureLayout.cshtml _SelectCutlure.cshtml SetCulture 操作 SharedResources 验证错误消息 物联网 (IoT) J, K JQuery 验证器框架 L Linux 本地冗余存储 日志记录框架 优势 汽车服务中心应用 创建账户控制器代码 AddAzureTableStorageLog 方法 ASC.Web 项目 BeginScope 方法 CreateLogger 方法 扩展方法 ILogDataOperations 接口 ILoggingProvider 日志记录 正常信息 登录和注销屏幕 控制器 GET 操作 JavaScript 引用 LoginViewModel 注销锚点标签 注销功能 POST 操作 SignOutAsync 方法 样式 验证错误消息 M 从 Excel 到 Azure 表的主数据 EPPlus.Core NuGet 包 错误消息 Excel 文件处理 MasterDataController MasterDataKey 和 MasterDataValue 表 MasterValues.cshtml POST 操作 UploadBulkMasterData 方法 UploadExcel POST 操作 在 Azure 表中，管理 基于 AJAX 的 JSON 数据 防伪请求验证 appsettings 配置 ASC.Business 项目 AutoMapper 映射 AutoMapper NuGet 包 ConfigureServices 方法 CreateTableAsync 方法 编辑 待处理值的编辑图标 主键页面上的编辑操作 GET 和 POST 操作 HTML 表 IMasterDataOperations 接口 初始化 DataTable JQuery 代码 MasterDataKeyAudit 记录 MasterDataKey 实体 主数据部分 MasterDataViewModels 主键菜单项 主键页面 主键选择更改 MasterKeys 视图 主值 主值屏幕 导航菜单选项 .NET Core 类库 重置样式 提交 定义可扩展性和性能 另请参见 Redis 内存缓存 Material Design 元素 特性 目标 Materialize CSS 参见 Materialize CSS 响应式设计和新方法 样式表 Materialize CSS 汽车服务中心应用 ASC.Web 项目 ASP.NET Core 主页 安全页面布局 主布局 Parallax 主题 公共页面 解决方案结构 特性 主题 媒体查询 Microsoft Azure 存储 移动开发框架 现代真实世界 Web 应用 ASP.NET MVC 汽车服务中心 辅助系统 CI 和 CD 部署 开发 数字创新 逻辑架构 维护和运营 规划 需求 应用范围 软件开发生命周期 软件行业 软件先决条件 系统设计 技术开发 测试 N .NET Core 应用配置 ApplicationSettings 类 appsettings.json 文件 appsettings.Production.json 文件 配置构建器 依赖注入 IOptions 模式 导航栏更新 生产配置设置 环境变量 ASP.NET Core 汽车服务中心应用 bower.json bundleconfig.json 控制器 数据文件夹 依赖项 依赖注入 生态系统 架构 特性 Program.cs Properties 和 launchSettings.json 服务 SQL Server Startup.cs 版本和路线图 Views 文件夹 Web 应用 视图模型 wwwroot 文件夹 .NET Core 2.0 NuGet 包 O OAuth 2.0 协议 访问令牌 应用 授权流程 OAuth 1.0 和刷新令牌 P, Q 促销，客户操作方法 AutoMapper 的映射 Azure 表 显示 IPromotionOperations 接口 JQuery 代码 Models 文件夹 导航菜单项 POST 操作 Promotion 实体类 PromotionOperations Web 通知 R 读取访问异地冗余存储 实时通信 RPC SignalR 库 参见 SignalR 库 Redis 内存缓存 管理员模式 appsettings.json 文件 ASC.Web 项目 Azure 存储模拟器 CreateMasterDataCacheAsync 方法 GetMasterDataCacheAsync 方法 IMasterDataCacheOperations 接口 安装 MasterDataCache API MasterDataCacheOperations redis-cli 命令 Redis 服务器 Startup 类 远程过程调用 (RPC) 重置密码功能 账户控制器 ApplicationSettings 类 appsettings.json 文件 AuthMessageSender 类 确认视图 重置密码视图 cshtml JQuery 点击事件 MailKit POST 操作 重置密码确认操作 重置密码确认视图 重置密码链接 重置密码视图 cshtml ResetPasswordViewModel SendEmailAsync 方法 验证消息 响应式 Web 设计 应用 Bootstrap 定义 流体网格设计 流体图像技术 框架 媒体查询 趋势 S 搜索服务请求视图 服务工程师 AccountViewModels 文件夹 应用 ApplicationSettings 类 appsettings.json 文件 管理员能力 在数据表中创建/修改账户 DataTables 停用 电子邮件消息 功能需求 高亮代码 JQuery 代码 菜单项 新用户详细信息 POST 操作 Roles 枚举 ServiceEngineers 操作 服务工程师导航菜单项 样式 服务请求详细信息视图 AutoMapper 的映射 业务方法 客户调用方法 DataTable，选择器和日期选择器控件 disabled 属性 GET 操作 GetServiceRequestDetailsQuery 方法 新视图模型 POST 操作 服务工程师 ServiceRequestDetails.cshtml ServiceRequestDetailViewModel 类 服务请求表单 Azure 表存储 实体模型 枚举类型 错误消息 IServiceRequestOperations 接口 JQuery 代码 导航 NewServiceRequestViewModel ServiceRequestController ServiceRequestMappingProfile ServiceRequestOperations 服务请求工作流 服务更新 向客户发送短信通知 向客户发送 Web 通知 共享访问签名 (SAS) 密钥 SignalR 库 定义 启用 Web 通知 高级架构 用于 .NET Core 双向通信 汽车服务中心 创建 Hub 使用 JQuery 用户在线/离线通知 软件开发生命周期 (SDLC) SQL Server SQL Server 数据库 状态码页面 拒绝访问视图 Configure 方法 Configure 方法 Error 操作 未找到视图 T 测试驱动开发 (TDD) 优势 生命周期 会话状态中间件 AddDistributedMemoryCache ASC.Utilities 项目 ASP.NET Core 应用 失败的测试 FakeSession HttpContext HttpSessionState HomeController 的 Index 操作 SessionExtensions 辅助类 测试用例 xUnit 测试用例 单元测试套件 xUnit.net 参见 xUnit.net 事务数据 Travis CI 特性 GitHub 仓库 账户信息 AutomobileServiceCenter 账户 AutomobileServiceCenter.Core 仓库 构建失败 构建状态 凭据 注册 账户详细信息同步 .travis.yml 文件 集成 向用户发送通知 电子邮件通知 .travis.yml YAML 文件 U 用户活动 操作过滤器 ASC.Models 项目 授权过滤器 Azure 存储 CreateUserActivityAsync 方法 异常过滤器 过滤器执行流程 ILogDataOperations 接口 LogDataOperations 资源过滤器 结果过滤器 UserActivityFilter 属性 来自 ClaimsPrincipal 的用户信息 参见 ClaimsPrincipal，用户信息 V, W 验证，自定义 AddValidation 方法 DataAnnotation 属性 错误消息 FutureDate 属性 init.js 文件 模型验证 RequestedDate 属性 ServiceRequest 控制器 ValidationAttribute 版本控制系统 (VCS) X, Y xUnit.net 优势 和 MOQ ASC.Tests 项目 dotnet test 命令 失败的测试结果 HomeController 构造函数 HomeController 实例 HomeControllerTests 模拟框架 NuGet 打开 Visual Studio 的测试资源管理器 解决方案 Visual Studio Z 零冗余存储
