# 二、Blazor 服务器与 Blazor WebAssembly

正如我经常说的，没有一个工具可以做所有的事情，而是不同的工具可以满足不同的需求。一个好的程序员完全根据需求来选择他的工具。您必须记住，需求可以是功能性的和非功能性的，对于应用的成功来说，非功能性需求通常比功能性需求更重要。

你可能会认为微软在 Blazor WebAssembly 之前发布 Blazor Server 只是因为后者还没准备好；然而，正如你将在本章看到的，Blazor Server 和 Blazor WebAssembly 用不同的方法解决了同样的问题。您必须根据您的需求选择最适合您的方案。

## 倒计时应用如何工作

在第 [1](1.html) 章中，我们用 Blazor Server 创建了一个示例应用，当用户点击开始按钮时，它从 10 倒数到 0。如果你知道，代码很简单。.NET，但是它是如何在幕后工作的呢？

让我们运行应用，并在您最喜欢的浏览器中打开它。我用谷歌 Chrome，但你可能知道，Edge 的新版本使用 Chrome，与 Chrome 相同的引擎，所以如果你喜欢，你可以使用 Edge。打开浏览器开发者工具，进入网络面板(图 [2-1](#Fig1) )。

![img/492761_1_En_2_Fig1_HTML.jpg](img/492761_1_En_2_Fig1_HTML.jpg)

图 2-1 Blazor 服务器应用客户端下载

HTML 在服务器端呈现，脚本`blazor.server.js`在浏览器中下载并执行。该脚本启动与 SignalR Hubs API 的连接，并打开一个从服务器到客户机的 WebSocket。

`SignalR` 是一个 Microsoft 库，它允许使用可用的最佳性能通道将数据从服务器推送到客户端。它在微软生态系统中很受欢迎，因为它解决了当服务器上发生变化时更新客户端的问题，而不必依赖于定期调用服务器来检查界面中显示的变化的经典 JavaScript 轮询。从开发人员的角度来看，定义一个扩展基类`Hub`的类就足够了，从这个类可以调用客户端页面中的 JavaScript 回调。图书馆为你选择实现交流的最佳技术。

当页面加载完成时，客户端库开始与服务器协商(图 [2-1](#Fig1) 中的`negotiate?negotiatedVersion=1`调用)以选择最佳的通信类型。如果可以的话，第一选择是使用 `WebSocket`，这是一种标准协议(RFC 6455，W3C 为 web 浏览器制定了标准),它通过单一 TCP 通信提供全双工通信通道。就性能而言，`WebSocket` 是最佳选择，但是需要浏览器和应用服务器的支持。通常，这不是问题，因为所有现代浏览器都支持 `WebSocket`，而纵观微软针对 web 托管的解决方案，从 Windows Server 2008 R2 和 Windows 7 开始支持 web socket；此外，它在所有用于 web 应用的 Windows Azure 托管服务上都可用。

如果客户机和服务器不能启动 `WebSocket` 连接，那么库就会降级到服务器发送事件技术。与 `WebSocket` 一样，服务器发送的事件通信将数据从服务器推送到客户端，而不进行轮询，但在这种情况下，通信是单向的。在第一个类型为`text/event-stream`的 HTTP 响应之后，服务器可以发送数据，客户端可以通过对`EventSource`对象的简单回调来接收数据(清单 [2-1](#PC1) )。

```javascript
const eventSource = new EventSource('url');
eventSource.onmessage = (e) => {
  [...]
};
```

*Listing 2-1 The JavaScript Callback to receive data in Server-Sent Events Communication*

如果服务器发送的事件也不可用，SignalR 将降级为`长轮询`通信，这是一种轮询类型的优化变体，客户端向服务器发送请求以检查更改。在简单类型的轮询中，如果您定期发送请求，例如每五秒钟发送一次，那么更新会有五秒钟的延迟，如果没有更改，您的请求会消耗资源而没有结果。相比之下，长轮询试图通过让请求挂起来缓解这些问题，直到发生变化。当客户端最终收到响应或由于网络错误而失去连接时，它会立即发出新的请求。

Blazor 服务器使用 `SignalR` 将用户界面的更新推送到客户端。在图 [2-1](#Fig1) 中，可以看到打开的 `WebSocket` ( `_blazor?id=tUNimLBwWGmBUSy3qHFgfQ`)。如果点击网络面板的 WS 选项卡，如图 [2-2](#Fig2) ，可以看到详细的交换数据。

![img/492761_1_En_2_Fig2_HTML.jpg](img/492761_1_En_2_Fig2_HTML.jpg)

图 2-2 倒计时应用 BlazorHub WebSocket

如图 [2-2](#Fig2) 所示，当用户点击按钮时，一条消息被发送到服务器(向上箭头),服务器执行请求并向浏览器发送要应用于浏览器 DOM 的更改(向下箭头)。接下来的消息是由每秒更新计数器的计时器引起的。倒计时定时器是一个更新`count`变量(列表 [1-8](1.html#PC8) )的服务器线程，当 Blazor 引擎检测到变化时，它通过 `SignalR` 更新客户端界面。

Note: 通常情况下，Blazor 引擎会自动检测这些变化。在清单 [1-8](1.html#PC8) 中，我们不得不显式调用`StateHasChanged()`方法，只是因为 Blazor 执行变更检测的线程中不会发生变更。

## 在浏览器中运行倒计时应用

使用 Blazor WebAssembly，所有应用用户界面代码都在浏览器中运行，无需与服务器交互。只有当您需要使用 web API 来检索或保存数据时，您才会调用服务器，但是演示将在客户端运行。让我们看看这是怎么可能的。

要使用 Blazor WebAssembly，只需安装。.NET Core 3.1.300 或更高版本。您可以使用微软提供的现成模板，而无需安装任何模板，但是如果系统没有找到它们，您可以运行清单 [2-2](#PC2) 中的命令，并使用命令`dotnet new blazorwasm`创建一个示例项目。

```bash
dotnet new -i Microsoft.AspNetCore.Components.WebAssembly.Templates::3.2.0
```

*Listing 2-2 .NET CLI Blazor Project Template Installation Command*

然而，为了理解 Blazor 服务器应用与 WebAssembly 版本有何不同，我更愿意从第 [1](1.html) 章中使用的相同起点开始，然后执行命令`dotnet new web -o countdown-wasm`。打开`countdown.csproj`文件，查看 web 应用的基本项目配置(清单 [2-3](#PC3) )。

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
<TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>
</Project>
```

*Listing 2-3 .NET Core Web Application Project File*

你需要理解的第一个关键概念是 Blazor WebAssembly 构建的结果不是经典的。.NET web 应用。相反，它是浏览器将下载并在本地执行的一组文件。web 服务器，在我们的例子中是 `Kestrel`，只是将这组文件暴露给浏览器的一种方式。必须如清单 [2-4](#PC4) 所示更改`countdown.csproj`文件。

## Blazor WebAssembly 项目配置

```cs
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netstandard2.1</TargetFramework>
    <RazorLangVersion>3.0</RazorLangVersion>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly" Version="3.2.0" />
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly.Build" Version="3.2.0" PrivateAssets="all" />
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly.DevServer" Version="3.2.0" PrivateAssets="all" />
  </ItemGroup>
</Project>

Listing 2-4.NET CLI Blazor Project Template Installation Command
```

您必须注意的第一个区别是`netstandard2.1`中`TargetFramework`值的变化；这允许构建具有正确依赖项的项目。我们还需要将 Razor 的语言版本(`RazorLangVersion`)设置为版本 3.0，以允许构建 Razor 组件。最后，使用`ItemGroup`元素，我们声明了 Blazor WebAssembly 引擎的构建和执行的所有依赖项。

现在打开`Program.cs`文件，删除静态的`CreateHostBuilder()`方法，因为框架为我们提供了一个简单的 API，直接在`Main`方法中启动 Kestrel，就像清单 [2-5](#PC5) 中一样。

```cs
public static async Task Main(string[] args)
{
    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    builder.RootComponents.Add<Countdown>("countdown");
    await builder.Build().RunAsync();
}

Listing 2-5Blazor WebAssembly Host Builder
```

正如您所看到的，您只需要三行代码来配置 WebAssembly 应用的宿主，用默认参数创建一个`WebAssemblyHostBuilder`，将`Countdown`组件设置为`Root`组件，并开始在应用中监听 HTTP 请求。您不需要`Configure`类，所以您可以删除它。

文件`Countdown.razor`与 Blazor 服务器版本相同，需要在根文件夹中输入副本。然而，我们还需要在客户端呈现 Blazor 组件，而不需要页面`_Host.cshtml`。

为此，我们可以向项目添加一个`wwwroot`文件夹，并创建一个`index.html`文件。索引文件(清单 [2-6](#PC6) )是一个经典的 HTML5 起始页，但是在正文块中，我们使用了`Countdown`组件作为 XML 元素。在页面解析过程中，浏览器会忽略`<countdown>`元素，因为它不是有效的 HTML5 元素，但是在加载`blazor.webassembly.js`脚本后，Blazor 组件会被识别并执行。

```cs
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>Countdown</title>
</head>
<body>
    <countdown>Loading...</countdown>
    <script src="_framework/blazor.webassembly.js"></script>
</body>
</html>

Listing 2-6The index.html File That Hosts Our Blazor Component
```

Blazor 组件元素被称为`countdown`，因为在`Main()`方法中，我们已经指定了“`countdown`”字符串作为`RootComponent.Add<T>()`方法的参数(清单 [2-4](#PC4) )。

我们已经准备好运行应用:在项目文件夹中执行命令`dotnet run`，在浏览器中打开地址`localhost:5000`，在网络选项卡上激活开发者工具(图 [2-3](#Fig3) )。

![img/492761_1_En_2_Fig3_HTML.jpg](img/492761_1_En_2_Fig3_HTML.jpg)

图 2-3

倒计时 Blazor WebAssembly 应用

第一个影响确实令人印象深刻，虽然在浏览器中看到下载的 dll 会很混乱，会勾起一些不好的回忆(你能说 Silverlight 吗？).在这种情况下，您没有安装任何插件，那么这是如何工作的呢？图 [2-3](#Fig3) 中高亮显示的文件是关键。由于它们，浏览器可以执行。使用 Mono 框架的 WebAssembly 移植的 dll 的. NET 代码。具体来说，`countdown-wasm.dll`文件包含我们用中间语言(IL)编译的代码，由 Mono 在浏览器中用`dotnet.wasm`和`dotnet.js`文件执行。该应用使用各种。NET DLLs 也可以在浏览器中下载，包括 Blazor，它通过`blazor.webassembly.js`脚本与环境交互。所有的 dll 库和运行时组件都缓存在浏览器中，因此在下次执行应用时不会下载它们。

## WebAssembly 革命

2015 年 4 月，一个 W3C 社区组织成立，致力于一个名为 WebAssembly 的新标准，目的是克服 JavaScript 的限制，并允许在浏览器中使用其他语言。2015 年 6 月，该标准首次公开发布，但在 2016 年 3 月定义核心功能后，我们不得不等待一年多的时间来进行首次预览(2016 年 10 月)。

该组织包括主要的浏览器供应商，他们需要开发具有高级性能的应用，如游戏、视频和音频编辑和流应用，以及虚拟和增强现实应用。2017 年 8 月，社区组成为 W3C WebAssembly 官方工作组，并于 2018 年 2 月发布了 WebAssembly 规范草案。

为了理解什么是 WebAssembly 以及为什么我们可以认为它是 web 开发中的一场革命，让我们来阐明 JavaScript 在浏览器中是如何工作的。JavaScript 代码在浏览器中由一种称为 JavaScript 运行时的虚拟机来解释，它可以通过特定的 API(DOM、WebSocket、Web Storage 等)与浏览器进行交互。).WebAssembly 被放在同一个 JavaScript 运行时中(图 [2-4](#Fig4) )，这使得它可以与相同的浏览器 API 甚至 JavaScript 进行交互。

![img/492761_1_En_2_Fig4_HTML.jpg](img/492761_1_En_2_Fig4_HTML.jpg)

图 2-4

浏览器中的 JavaScript 和 WebAssembly

主要区别在于 JavaScript 代码由 JavaScript 运行时解释，而 WebAssembly 代码直接以接近本机的速度执行，因为它是以接近运行时规范的 WASM 二进制格式编译的。此外，对于相同的代码，编译后的 WASM 代码的大小明显小于相应的 JavaScript。

您可以自己编写 WebAssembly 代码，或者使用 C++或 C # 等高级语言来生成 WASM 代码，但这一新标准旨在与 JavaScript 一起使用，因此您可以从 WebAssembly 函数调用 JavaScript 脚本，或者从 JavaScript 脚本调用 WebAssembly 函数。这种交互在混合场景中非常有用，并且是一个强大的工具，可以为您提供两个世界的优点。

使用 WebAssembly 不需要安装任何插件，因为浏览器本身就支持它。像所有 W3C 标准一样，对 WebAssembly 的支持在大多数最新的浏览器版本中都有保证(但不是所有版本)。

在图 [2-5](#Fig5) 中，可以看到市面上各大浏览器( [`www.caniuse.com`](http://www.caniuse.com) )对 WebAssembly 标准的支持。

![img/492761_1_En_2_Fig5_HTML.jpg](img/492761_1_En_2_Fig5_HTML.jpg)


图 2-5

## WebAssembly 浏览器支持

# 选择哪个 Blazor

现在的问题是，哪个版本的 Blazor 最适合你的应用？在 Blazor 服务器和 Blazor WebAssembly 之间选择时应该使用什么标准？

当我们比较加载时间时，`Blazor Server` 比 `WebAssembly` 更快，因为它运行在服务器端，因此下载大小更小。相比之下，`Blazor WebAssembly` 应用完全在浏览器中运行，它提供了完整的单页面应用用户体验，以应对较重的初始负载。

如果您的应用完全在客户端执行，您可以支持离线场景，因为没有必要为所有用户界面更新调用服务器。另一方面，如果您必须存储敏感信息，服务器应用允许您更安全地存储它，因为用户不能直接访问数据。

最后，浏览器对 `WebAssembly` 的支持可能是选择 `Blazor Server` 的一个原因：仍然有许多应用需要在 `Internet Explorer` 上运行，例如，在这些应用中不支持新标准。

我们必须现在选择吗？如您所见，在 `Blazor Server` 和 `Blazor WebAssembly` 之间，只有应用的配置部分发生了变化。在较大的应用中还有其他的差异，但是您可以使用一些设计模式来控制它们，这允许您以最小的影响从服务器版本切换到 `WASM` 版本。请继续阅读，找出方法。

# 摘要

在这一章中，我们分析了 `Blazor Server` 和 `Blazor WebAssembly` 之间的主要区别，这样你就有了所有的信息来根据你的需求选择正确的框架版本。在下一章，我们将进入框架的核心，发现 `Blazor` 提供的所有工具，这样我们就可以使用`.NET` 框架和 `C#`。
