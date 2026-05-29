# 6. 旅行代表问题

在撰写本文时，我住在英国——在这里，抱怨宽带连接是一种常见的消遣（甚至比抱怨天气还要多）；尤其是如果你像我一样住在远离城镇中心的地方。你可能在孟买、明尼阿波利斯、悉尼或伦敦阅读本文；如果是这样，你的宽带可能也相对较好。然而，世界上并非每个地方都如此，它们的电话信号接收也可能不好。

因为我住在城外，当我通勤上班时，我会经过几个信号接收极差的区域，因此我会失去互联网连接。有时，在这些旅程中，我会尝试在手机或笔记本电脑上使用某个应用程序。我希望发生的情况是，我可以离线使用该应用程序，就像旅行代表（或度假代表）可能做的那样，然后，当我进入连接更好的区域时，该应用程序只需同步状态即可。

![](img/495492_1_En_6_Figa_HTML.jpg)

在本章中，我们将讨论如何设计一个能够抵御互联网连接变化的系统，即使所设计的应用程序的全部目的是在远程服务器上检索和更新信息。

## 背景

我们的客户，**Lunar Polly Travel**（你可能还记得第 3 章），对我们为其太空旅行系统所做的工作印象深刻，因此他们要求我们研究他们遇到的另一个问题：这次是关于他们的旅行代表。

他们的月球太空旅行发射场分布在全球各地，尽管出于显而易见的原因，它们往往远离人口稠密地区。结果是，移动信号接收通常充其量只是不稳定。旅行代表需要在航班取消时（通常是由于天气原因）、客人有问题或投诉时与总部沟通，并且需要简单地签到发射场（以便总部知道代表们在哪里——因为他们经常在其分配区域内各站点之间旅行）。

## 需求

尽管**Lunar Polly Travel**已是现有客户，但需求是全新的。你再次与总经理会面，他提出了以下系统需求：

旅行代表需要一款能够实现以下功能的应用程序：

*   提供当前所在位置的“签到”功能。

*   创建并发布航班取消报告。

*   创建并提交投诉表单。

然而，这里的核心需求是系统必须能够处理互联网连接不存在或时断时续的情况。

我们需要明确总经理对此的期望。如果应用程序无法连接互联网并传输这些详细信息，那么它应该能够在设备下次联网时进行传输；但必须记录下具体的时间和日期。

例如，假设我们的旅行代表在澳大利亚；他从西澳大利亚州的卡那封出发，但由于某种原因，直到抵达西澳大利亚州的兰斯林才恢复信号接收。即使没有信号，中央日志也应按照正确的时间顺序显示每个地点：

*   2021 年 5 月 3 日 - 15:20：西澳大利亚州，卡那封

*   2021 年 5 月 5 日 - 12:09：西澳大利亚州，兰斯林

即使这两次更新可能都是在后一个日期上传的。

## 可选方案

虽然功能需求很重要，但本章我们将重点关注的非功能需求是：系统必须能够在联网和离线两种模式下运行。这不仅仅是服务于虚构太空旅行公司的旅行代表才需要面对的问题：世界上仍有大片地区的互联网连接非常不稳定。

毫无疑问，我们现在已经熟悉了，处理这个问题的第一步是思考：如果不借助技术手段，我们会如何解决这个问题。

### 人工流程

这里的功能需求相对基础。如果我们想想象一个人工版本，可能会联想到阿尔弗雷德·希区柯克电影中的推销员：当他到达一个新地点时，会“发一封电报”。我们的代表可以做类似的事情：通过邮件或电话，通知总部他已到达并说明自己的位置。

对于航班取消报告，我们可以想象这会是一份紧急报告，通过电话通知总部；总部会确保所有预订该航班的旅客都收到通知并获得退款。

投诉表单的处理流程可能略有不同。虽然投诉表单可以通过电话提交，但我们可以想象，这份表单以及航班取消的相关文件会一直放在旅行代表的手提箱里，直到他们返回总部并亲自提交。

以上解释了人工流程，但让我们进一步沿用这个类比。由于他们访问的地区信号很差，我们的旅行代表很难获得电话信号，同样也难以获得互联网信号。因此，他们必须前往地区办事处打电话，或者等到有信号的地方。这意味着他们要么需要离开去地区办事处跑一趟，要么必须记住不断尝试联系总部。

我们可以想象，为我们的代表配备一名助理可能有助于解决此类问题。旅行代表的助理可以扮演两种角色之一：旅行代表可以传递信息并要求助理处理；例如，将投诉表单交给助理，并明确要求他们开车送到总部。这样做的好处是，旅行代表可以继续当前的工作，而助理则负责跑腿。然而，我们可以想象一种略有不同的关系：旅行代表将助理视为总部的代理，而不是要求助理做具体的事情，只是简单地将助理*当作*总部，向他们汇报最新情况、递交文件等。然后，由助理自行决定如何与总部对接。

让我们看看如何将其转化为技术解决方案。

### 缓存

从架构角度来看，最简单的解决方案是让旅行代表使用的应用程序缓存数据。从我们的人工方法来看，这非常类似于他们将投诉表单放入手提箱的行为。本质上，应用程序会维护一个本地数据存储，当他们到达总部时可以进行传输。

这种方法的主要优点是极其简单。你在本地维护应用程序的状态——也许是在一个文本文件或小型数据库中。

一个缺点是，我们的应用程序需要维护和更新这个缓存——这实际上不应该是应用程序该做的事情；例如，如果文件损坏或丢失了该怎么办？这些都不应该是应用程序需要关心的事情。

另一个缺点是同步这个文件的方法论：何时同步以及如何同步。如果我们决定只在总部更新，那么会存在时间延迟；如果我们决定在此之前更新，那么我们需要在应用程序中构建某种轮询逻辑。

让我们看看几种可能有助于解决我们困境的模式：边车模式和代理模式。

### 边车模式

边车模式，本质上是指你拥有一个与主进程共存但位于本地的独立进程（图 6-1）。这个第二个（或边车）进程负责执行那些与应用程序主要功能不直接相关的任务。

![](img/495492_1_En_6_Fig1_HTML.jpg)

图 6-1

边车模式

让我们考虑一下日志记录的概念：这对任何特定的业务流程都不是核心；如果写入日志时出现问题，主应用程序因此失败的可能性非常小。引入一个**边车**来处理日志记录，意味着所有日志都在进程外写入。

这种模式在容器中非常常用：本质上允许容器执行其主要功能，然后将任何次要功能传递给**边车**。在实践中，通过向 **localhost** 发起 HTTP 调用来访问边车。

既然我们已经讨论了什么是边车，它如何帮助我们解决问题呢？嗯，我们可以考虑，例如，投诉报告的归档可以交给边车处理。这样做的好处是，我们不再需要让主应用程序操心投诉的传输问题——我们只需将其传递给边车，然后继续工作。然而，投诉是应用程序主要功能的一部分；它不像日志记录那样是外围功能。

边车似乎是一个可能的解决方案，但让我们研究一下这种模式的一个变体，即**代理模式**。

### 大使模式

**大使模式**（有时也称为**代理模式**）与**边车模式**非常相似，它允许主进程将部分工作卸载到单独的进程中。然而，两者的区别在于，在**大使模式**中，辅助进程充当了面向外部世界的大使角色。

我们可以想象现实生活中的大使：比如挪威驻丹麦大使。如果挪威想与丹麦沟通，他们会通过大使进行；我们的服务也是如此：当我们的服务希望与外部世界通信时，它会通过大使进行（图 6-2）。

![](img/495492_1_En_6_Fig2_HTML.jpg)

图 6-2

大使模式

我们可能会好奇这种模式的优势何在，尤其是考虑到边车模式似乎已经解决了大部分问题。那么，让我们考虑一下我们的用例：我们希望将数据发送到中央枢纽；但是，我们不确定何时能够建立连接。我们已经提到，让主服务关心这类事情似乎是一种糟糕的设计，因此它可以将其卸载到边车上；然而，我们也可以选择将其卸载到大使上。

像这样改变我们的思维方式意味着，我们的服务无需考虑通信的具体内容：我们只需调用大使（或代理）并将信息传递给它；然后我们可以确信，在适当的时机，信息会被传输，但由于我们是通过代理进行通信，我们可以将其视为直接通信。

边车模式和大使模式在微服务架构中都很常见。由于我们使用它们的目的并非此类架构，因此其细节并不直接相关，但花点时间讨论一下它们为何可能被使用，或许有助于理解上下文。

#### 微服务与容器

**边车模式**特别地已成为基于容器的微服务架构中非常流行的设计模式。这有多种原因，我们已经提到了该模式可以解决的一些问题。它与容器的概念非常契合，因为它意味着单个容器可以卸载其非必要的工作负载。例如，`Kubernetes` 允许一个 `Pod` 拥有多个容器——这正是此类功能的主要用途。`Pod`（主进程和边车）共同存在、消亡和扩展。

注意

详细讨论容器或容器编排器超出了本书的范围；本节仅提供一些背景信息，因为这些模式（至少在撰写本文时）最常与 `Kubernetes` 和容器技术结合使用。

**大使模式**的理念完全相同；唯一的区别在于概念层面——两者的物理架构是相同的；也就是说，虽然两者可能提供不同的服务并以不同的方式被调用，但它们都会位于同一个 `Pod` 内的第二个容器中。

现在我们已经介绍了可用的选项，接下来让我们讨论一下我们的目标架构。

## 目标架构

我们已经讨论过使用大使模式的想法：其一个非常基础的版本可能是，我们只需在目标机器上部署一个桌面应用程序，然后让一个运行在同一台机器上的服务来处理所有通信。虽然这是一个非常简单直接的实现，但它并没有带来特别简单的部署模型。

由于我们试图使用的模式与容器配合良好，我们可以直接使用该机制来部署我们的软件。正如我们现在所习惯的，天下没有免费的午餐，但我们稍后会讨论其中的权衡。

### 容器

如果你在网上搜索容器，你会看到许多卡通集装箱的图片，以及大量关于一个名为 Docker 的工具的讨论。

在解释容器是什么之前，让我带你回到大约 20 年前，我作为程序员的第一份工作（我保证很快就会说明其相关性）。当时我被要求创建一个应用程序（我记得当时用的语言要么是 Visual Basic 5，要么是 Visual Basic 6）。程序在我的机器上运行良好；然而，当我把可执行文件发给客户时，却显示了一个错误。我不记得具体的错误了，但后来我确定，导致错误的原因是目标机器没有安装 VB 运行时库。

现在，让我们快进几年，来到我参与创建的一个早期 CI/CD 流水线。这个流水线本质上是一个在代码签入后运行的 DOS 批处理文件。它会设置并配置一个虚拟机，以便对正在运行的代码进行一些测试。整个过程运行良好；然而，每次从头开始设置一个虚拟机需要整整 20 分钟。20 分钟的问题在于，这段时间足够长，以至于你可能会开始另一项任务：如果其中一个测试失败了，你就需要切换回来修复那个失败的测试。

这两个看似无关的故事揭示了对一种类似于虚拟机（以便封装程序可能拥有的所有依赖项）但占用空间更小（这样从头开始设置就不需要 20 分钟）的东西的需求。答案很可能就是容器。我们可以将容器想象成一个迷你虚拟机，但它省略了操作系统（或者至少是完整版本的操作系统）。

考虑到这一点，让我们看看这个系统的目标架构可能是什么样子。

![](img/495492_1_En_6_Fig3_HTML.png)

图 6-3 目标架构

图 6-3 展示了我们的目标架构。当我们查看此图时，有一个明显的问题我们必须解决；假设在尝试更新数据存储时，中央系统发生故障。在传统系统中，用户只会被告知他们的更新失败，或许还会得到一个支持电话号码。然而，在我们的案例中，用户不会收到此通知，因为大使已经告知主应用它将处理该请求。

## 示例

当然，实现这种设计的方法有几十种；但我们这里要采用的一种特定方法是使用一个名为 Hangfire 的开源应用程序：

[`https://github.com/HangfireIO/Hangfire`](https://github.com/HangfireIO/Hangfire)

Hangfire 是一个库，允许你在 ASP.NET 中配置延迟和重复任务。

此示例以及本书中所有代码的源代码都可以在这里找到：

[`https://github.com/Apress/software-architecture-by-example`](https://github.com/Apress/software-architecture-by-example)

### 项目结构

在我们的示例解决方案中，我们将有三个项目。

图 6-4 展示了我们解决方案中的三个项目。实际上，`TravelRep.CentralApi` 在这里是格格不入的。另外两个项目共存并构成了我们的解决方案，但 Central API 模拟了我们试图与之通信的 API。让我们从它开始。

![](img/495492_1_En_6_Fig4_HTML.jpg)

图 6-4 项目结构

### TravelRep.CentralApi

如前所述，中央 API 代表了我们试图与之通信的中央系统。实际上，其代码（尤其是采用 .Net 6 最小 API 结构时）非常简洁。清单 6-1 展示了在 .Net 6 中创建 API 所需的全部代码。

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
var app = builder.Build();
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
app.UseHttpsRedirection();
app.MapPost("/checkin", async (double longitude, double latitude) =>
{
    Console.Write($"\n\n/checkin called: {DateTime.Now}\n\n\n");
    await ChaosMonkey();
    return Results.Ok();
});
app.MapPost("/cancellation", async (string report, int flightNumber) =>
{
    await ChaosMonkey();
    return Results.Ok();
});
app.MapPost("/complaint", async (string complaint) =>
{
    await ChaosMonkey();
    return Results.Ok();
});
app.Run();
```

清单 6-1 `CentralApi`

这种最小 API 语法并非适用于所有场景，但在像这样代码量极少的情况下，它能将我们所需的样板代码精简到极致。在这些代码行中，我们使用 `MapPost` 来指定要暴露的 HTTP 动词及其路由；例如，我们暴露了一个名为 `/checkin` 的端点，其 HTTP 方法为 `Post`。

在代码内部，你会注意到我们调用了一个名为 `ChaosMonkey` 的函数，然后返回 OK（即 HTTP 状态码 200）。

接下来，我们来聊聊 `ChaosMonkey` 函数的作用，以及混沌工程（Chaos Monkey）的总体概念。

#### 混沌工程（Chaos Monkey）

混沌工程的概念由 Netflix 于 2011 年提出。通常，这类混沌工程工具背后的理念是，有意将故障引入系统。

假设你创建了一个系统，一个复杂的系统，但它能正常工作。这个系统应该能够容忍故障：虽然你的系统今天可能运行良好，但明天可能会发生断电，导致主服务器宕机。混沌工程通过迫使这些故障变得司空见惯，来帮助我们防范此类问题。如果我们知道故障最终会发生，那么坐等它在凌晨 3 点自然发生，似乎错失了良机；如果你将故障内建到系统中，你的工程师就会构建出容错系统；否则，系统最终*将会*失败；只是你无法控制失败的时间和方式。

在我们的案例中，混沌工程是一个小工具，它迫使我们的 `CentralApi` 以三种不同的方式随机失败。

```csharp
Random _random = new Random();
async Task ChaosMonkey()
{
    Console.WriteLine($"\n\nChaosMonkey Invoked: {DateTime.Now}");
    int result = _random.Next(5);
    switch (result)
    {
        case 0:
            Console.WriteLine($"Throw exception immediately");
            throw new Exception("Failure");
        case 1:
            Console.WriteLine($"Wait, then throw exception");
            await Task.Delay(3000);
            throw new Exception("Failure");
        case 2:
            Console.WriteLine($"Wait, then work");
            await Task.Delay(3000);
            break;
    }
    Console.WriteLine("Call succeeded");
}
```

清单 6-2 `ChaosMonkey`

在清单 6-2 中，我们看到我们正在选择一个介于 0 到 4 之间的随机数。对于其中三个数字，我们引入了不同程度的故障：这意味着在五次调用中，有两次调用会顺利完成，没有意外。

我们的故障模式包括：调用延迟、调用失败，以及延迟后失败。这个故障率看起来非常高，可能比我们的目标系统糟糕得多；然而，最佳实践始终是假设你的软件运行在一个比实际环境恶劣得多的环境中。

现在我们已经介绍了中央系统 API，接下来讨论主应用程序。

### TravelRep.App

`TravelRep.App` 是客户端的用户界面。它构建在一个容器内。我们将在“容器”部分详细探讨这一点；但在这里，我们先快速浏览一下此应用程序中的代码；我们不会涵盖整个应用程序，因为其中一部分是为了测试目的而存在的。

让我们看看 `Program.cs` 文件中的一个客户端方法。

```
var httpFactory = serviceProvider.GetRequiredService<IHttpClientFactory>();
var httpClient = httpFactory.CreateClient();
httpClient.BaseAddress = new Uri(systemConfiguration.AmbassadorBaseUrl);
var location = new TravelRep.App.Location()
{
Latitude = 12,
Longitude = 256
};
Console.WriteLine("\n\nCalling checkin API...");
var content = new StringContent(JsonSerializer.Serialize(location), Encoding.UTF32, "application/json");
var result = await httpClient.PostAsync("checkin", content);
result.EnsureSuccessStatusCode();
Console.WriteLine("Reading results...");
var results = await result.Content.ReadAsStringAsync();
Console.WriteLine(results);
```

清单 6-3 中的代码，本质上是我们之前见过的代码。除了 `HttpClient` 的 `Base Address` 之外，它并不特别值得注意。我们并没有尝试与外部系统通信，而是向大使（Ambassador）发起调用；清单 6-4 展示了提供此设置的 `appsettings.json` 文件。

```json
{
"Logging": {
"LogLevel": {
"Default": "Information",
"Microsoft.AspNetCore": "Warning"
}
},
"AllowedHosts": "*",
"AmbassadorBaseUrl": "http://ambassador-api"
}
```

清单 6-4 中重要的设置是 `AmbassadorBaseUrl`；它被设置为一个内部的 Docker Compose 引用。我们将在下一节关于容器的内容中更详细地查看 Docker Compose 文件。我们已经涵盖了从应用程序本身需要了解的所有内容：我们发起了一个 HTTP 调用，但不是尝试联系外部世界，而是简单地调用大使并继续执行。就我们的应用程序而言，它已经完成了调用，用户可以继续使用该应用程序。

接下来，我们讨论大使（Ambassador）项目。

### TravelRep.Ambassador

正如我们之前讨论的，Ambassador 项目本质上是我们应用程序与外部世界之间的代理；然而，它确实需要相当多的功能；例如，如果应用程序调用 ambassador 而 ambassador 无法传递该调用，它应该怎么做？在我们的示例中，正如我们讨论过的，我们将使用一个名为 Hangfire 的第三方开源工具来处理这种复杂性。

GitHub 仓库地址如下：

[`https://github.com/HangfireIO/Hangfire`](https://github.com/HangfireIO/Hangfire)

我们将在下一节更详细地讨论 Hangfire 及其工作原理，但让我们先看看我们如何处理来自客户端应用程序的一个调用。

```csharp
app.MapPost("/checkin", async ([FromBody]Location location, ICentralSystemProxyService centralSystemProxyService, IHttpClientFactory httpClientFactory) =>
{
var result = await centralSystemProxyService.CallCheckin(location.Longitude, location.Latitude);
if (result) return Results.Ok();
return Results.Accepted();
});
```

清单 6-5 Ambassador 端点

在清单 6-5 中，我们可以看到我们如何处理单个调用；如果你想查看其他调用，我建议你下载代码，但为了简单起见，我们只看一个（因为所有调用的架构原则都是相同的）。在这个端点中，我们使用一个抽象的内部代理来处理调用的实际逻辑。

```csharp
// 成功调用返回 true，
// 返回 false 表示将继续尝试
public async Task CallCheckin(double longitude, double latitude)
{
Console.WriteLine($"CallCheckin({longitude}, {latitude})");
var result = await CallCentralSystemCheckin(longitude, latitude);
if (result) return true;
BackgroundJob.Enqueue(() =>
CallCentralSystemCheckinFireAndForget(longitude, latitude));
return false;
}
```

清单 6-6 `CentralSystemProxyService`

我们在之前的章节中已经讨论过在代码中使用代理的优势：它们有助于单元测试，并且可以使代码更具可扩展性和可读性。在清单 6-6 所示的方法中，我们正在调用 `CallCentralSystemCheckin`——这个方法（如清单 6-7 所示）只是向中央系统发出调用，如果调用成功则返回 true。然而，如果此调用的结果显示调用无法进行（即中央系统不可用），那么我们会将一个项目添加到 Hangfire 队列中（我们将在下一节关于 Hangfire 本身的内容中回到这一点）。

```csharp
public async Task CallCentralSystemCheckin(double longitude, double latitude)
{
try
{
var client = _httpClientFactory.CreateClient();
var content = new StringContent("");
string query = $"?longitude={longitude}&latitude={latitude}";
var result = await client.PostAsJsonAsync($"{_systemConfiguration.CentralSystem}/checkin{query}", content);
if (result.IsSuccessStatusCode) return true;
var results = await result.Content.ReadAsStringAsync();
_logger.LogWarning("调用失败:");
_logger.LogWarning(results);
return false;
} ,
catch (Exception ex)
{
_logger.LogError(ex, ex.Message);
return false;
}
}
```

清单 6-7 `CallCentralSystemCheckin`

现在我们已经了解了基本逻辑，让我们进一步探讨 Hangfire 为我们做了什么，以及它是如何做到的。

#### Hangfire

如果我们对中央系统的调用失败，我们需要重试；然而，如果我们直接将其构建到客户端系统中，我们只会让它背负管理这些未来调用的负担，同样，如果我们试图将其直接构建到 API 中也是如此。我们还应该考虑我们*何时*想要进行这些调用；反复尝试做同一件事意义不大——如果调用失败，立即重试很可能再次失败。我们需要的是一个退避机制。

Hangfire 是一个允许我们在自己选择的时间执行离线任务的工具。由于我们正在做的是尝试在未来某个时间执行一个任务，并且如果失败，则以递增的时间间隔重试相同的调用——Hangfire 非常符合要求。

Hangfire 本身的设置非常简单，我们在此不会过多赘述。为了在我们的项目中使用 Hangfire，我们导入了四个包——如清单 6-8 所示。

```
清单 6-8 Ambassador 项目文件
```

从清单 6-8 来看，最初我们只对前三个 Hangfire 包感兴趣；它们允许我们使用 Hangfire 并为我们提供要使用的存储引擎。`LiteDB` 是一个与 `SQLite` 非常相似的引擎，它允许我们将 Hangfire 状态存储在一个单独的存储文件中，无需考虑安装问题。

就此类过程的必要性而言，我们现在已经*设置好*了 Hangfire。现在我们将回到上一节中正在检查的代码。

```
// 成功调用返回 true，
// 返回 false 表示将继续尝试
public async Task CallCheckin(double longitude, double latitude)
{
Console.WriteLine($"CallCheckin({longitude}, {latitude})");
var result = await CallCentralSystemCheckin(longitude, latitude);
if (result) return true;
BackgroundJob.Enqueue(() =>
CallCentralSystemCheckinFireAndForget(longitude, latitude));
return false;
}
[AutomaticRetry(Attempts = 5, OnAttemptsExceeded = AttemptsExceededAction.Fail,
DelaysInSeconds = new[] { 1, 3, 20, 60, 3600 })]
public async Task CallCentralSystemCheckinFireAndForget(double longitude, double latitude)
{
Console.WriteLine($"CallCentralSystemCheckinFireAndForget({longitude}, {latitude})");
var result = await CallCentralSystemCheckin(longitude, latitude);
if (result) throw new Exception("无法联系中央系统进行签到");
}
```

清单 6-9 `CentralSystemProxyService`

在清单 6-9 中，我们再次看到了 `CallCheckin` 方法，但这里我们进一步检查了 `CallCentralSystemCheckinFireAndForget` 方法（有关 `CallCentralSystemCheckin` 方法，请参见清单 6-7）。

即发即弃方法包装了主方法，但在失败时抛出异常。Hangfire 将此视为失败的任务，并将重新尝试。方法顶部的装饰器——`AutomaticRetry`——告诉 Hangfire 何时以及多久重试一次；出于演示目的，我将其限制为五次重试：前两次几乎是立即重试，然后呈指数级增加，直到最后一次重试等待整整一个小时。如果这是一个真实的系统，我们可能会设定为一小时，然后简单地每小时重试一次，直到成功。

##### 入队与调度

为了向 Hangfire 发出应启动任务的信号，提供了两种方法：`Enqueue`，它简单地告诉 Hangfire 在准备好后立即执行任务；以及 `Schedule`，它允许指定时间延迟或特定的计划时间（例如，在十分钟后执行此任务，或在下午 3 点执行此任务）。

##### 持久化与配置

由于 Hangfire 离线管理你的任务，它必须保留这些任务的记录。它通过一个持久化层来实现这一点，你可以为其指定该持久化层；在我们的案例中，我们使用的是 `LiteDB`（正如我们之前所说）。

```csharp
var builder = WebApplication.CreateBuilder(args);
// 向容器添加服务。
// 了解有关配置 Swagger/OpenAPI 的更多信息，请访问 https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
builder.Services.AddHttpClient();
builder.Services.AddLogging();
builder.Services.AddHangfire(configuration =>
{
configuration.UseLiteDbStorage("./hf.db");
});
builder.Services.AddHangfireServer();
```

清单 6-10 `Program.cs` - 将 Hangfire 添加到中间件管道

在清单 6-10 中，我们看到当我们将 Hangfire 功能添加到中间件管道时，可以指定持久化引擎。`UseLiteDbStorage` 是 `Hangfire.LiteDB` 包提供的一个方法，并且对于 SQL Server、MySQL、Oracle、Mongo、Cosmos 以及许多其他数据库引擎，都有类似的方法。正如我们所说，我们将在这里使用 `LiteDB` 选项，因为它几乎不需要任何配置。

我们现在已经介绍了 Hangfire 的基本功能；像大多数有用的工具一样，它并不复杂；它只做一件事，并且做得很好。Hangfire 还提供了一个可视化仪表板，以便你可以查看它在做什么，而无需深入数据库（你也可以这样做，但我认为这对于本章来说过于深入了）。

#### Hangfire 仪表板

Hangfire 仪表板让我们能够精确地查看正在发生的事情、有多少作业正在执行、已失败以及计划重试。图 6-5 展示了 Hangfire 仪表板的一个示例。

![Hangfire 图表](img/495492_1_En_6_Fig5_HTML.jpg)

图 6-5 Hangfire 图表

我们稍后将讨论如何从容器中公开此功能，但添加此功能相对简单，正如我们从清单 6-11 中看到的那样。

```csharp
var options = new DashboardOptions()
{
Authorization = new[] { new AuthorizationFilter() }
};
app.UseHangfireDashboard("/hangfire", options);
```

清单 6-11 `Program.cs` – 添加 Hangfire 仪表板

从清单 6-11 中需要注意的一点是 `AuthorizationFilter` 的使用；实际上，这是由于在容器内部使用 Hangfire 的一个特性所必需的。你可以使用它来限制对仪表板的访问，但在我们的示例中，我们简单地允许任何人访问仪表板（参见清单 6-12）。

```csharp
public class AuthorizationFilter : IDashboardAuthorizationFilter
{
public bool Authorize(DashboardContext context) => true;
}
```

清单 6-12 `Program.cs` – `AuthorizationFilter`

我们已经介绍了中央 API、大使和客户端应用程序。剩下的就是讨论在此上下文中使用容器的技术考量。

### 容器

在本节中，我们将讨论 Docker 和 Docker Compose 的一些我们已利用或规避的特性和怪癖。

#### Docker Compose

Docker Compose 是 Docker 附带的一个工具，允许配置和部署多个容器。想象一下，你有一个需要运行一个数据库和三个 API 的开发环境；你可以配置 Docker Compose 通过单个命令运行所有这些容器。然而，我们在这里讨论 Docker Compose 的原因是，通过在一个单一的 compose 文件中构建我们的容器，我们会获得一个为我们设置的内部网络；也就是说，我们的客户端应用程序可以直接与大使通信。

```yaml
version: '3'
services:
ambassador-api:
build: .\TravelRep.Ambassador
ports:
- "5010:80"
logging:
driver: "json-file"
main-app:
build: .\TravelRep.App
stdin_open: true
tty: true
depends_on:
- "ambassador-api"
```

清单 6-13 `docker-compose.yml`

我们可以在 compose 文件中使用别名配置我们的服务；例如，在清单 6-13 中，我们将大使 API 引用为 `ambassador-api`，将客户端应用程序引用为 `main-app`。正如你之前所见，这意味着在 `main-app` 内部，我们可以调用 `http://ambassador-api` 的 URL，并且我们的调用将被路由到正确的服务。

我们还应该注意 `depends_on` 部分，它强制首先创建我们所依赖的服务。

为了构建我们的 docker 配置，我们将发出以下命令：

`docker compose build --no-cache`

这基本上会构建 docker 文件中的所有服务。`--no-cache` 子句是可选的，如果使用它，构建时间会更长；但是，如果你正在进行更改，它将确保你的更改被捕获。

> **注意**
> 我们将使用 PowerShell 来运行 Docker Compose 命令。PowerShell 命令与你使用 Linux 终端运行时的命令略有不同。

为了运行 `docker compose` 文件，我们可以使用以下命令：

```
docker compose run main-app
```

实际上，运行 Docker Compose 文件的一个更传统的方法是调用：

```
docker compose up
```

在下一节中，我们将讨论为什么在我们的情况下这是不可能的。

#### 显示用户界面

在我们的应用程序中，我们显示了一个交互式用户界面；诚然，它并不是特别复杂，但它确实要求用户能够与 docker 容器进行交互。在清单 6-13 中，我们可以看到以下开关：

```
stdin_open: true
tty: true
```

这些允许我们的 docker 容器具有交互性；然而，仅凭它们是不够的。仅仅发出 `docker compose up` 命令会失败，因为 docker compose 无法允许任何带有此标志的容器具有交互性，因为可能存在多个容器。相反，我们将发出以下命令：

```
docker compose run main-app
```

在这种情况下，我们明确告诉 `docker compose` 运行一个特定的容器，因此它现在可以遵循我们的交互式命令。因为我们也告诉它这个容器依赖于 `ambassador-api`，Docker 引擎将确保两者都正确运行，并允许我们按照意愿与容器通信。

由于我们在同一台机器上从 Docker 内部调用到 Docker 外部（即，大使正在调用中央服务），还有一些额外的考量。

#### 从容器联系宿主机

如果我们不在容器内部，从该机器上的另一个进程联系一个 API 只需引用 `localhost` 即可。然而，在我们的案例中，我们有一个问题，即在容器内部，`localhost` 指的是容器本身的 `localhost`。

##### host.docker.internal

图 6-6 说明了这在实践中是如何呈现的。

![](img/495492_1_En_6_Fig6_HTML.jpg)

图 6-6

Docker 托管

因此，如图 6-6 所示，如果你希望引用宿主机，你需要使用 `host.docker.internal` 这个引用。

##### 配置 SSL/TLS

在讨论证书之前，我们先回顾一下当前 Docker 容器的具体配置。

![](img/495492_1_En_6_Fig7_HTML.jpg)

图 6-7

Docker 架构

图 6-7 展示了通信通道；图中的分隔框对于理解我们面临的问题至关重要。

注意

虽然理解证书以及我们打算如何在本地使其生效很重要，但同样重要的是要认识到这仅仅是本地环境的问题；在生产环境中，我们需要基于受信任的证书颁发机构生成或购买有效的证书。

实际上，你可以在本地创建一个 .Net API，并从另一个 .Net 应用程序调用它，然后让该 API 再调用另一个 .Net 应用程序，如此循环往复；你不会遇到证书错误，因为所有这些实例都将使用开发证书运行。事实上，你可以通过执行以下命令强制在 .Net 中创建开发证书：

```
dotnet dev-certs https --trust
```

这将生成一个自签名证书；详情请参阅以下链接：

[`docs.microsoft.com/en-us/dotnet/core/additional-tools/self-signed-certificates-guide`](https://docs.microsoft.com/en-us/dotnet/core/additional-tools/self-signed-certificates-guide%253FWT.mc_id%253DDT-MVP-5004601)

当你像这样生成开发证书时，它会被放置在你的个人证书存储中；你可以通过运行 `certmgr`（在 Windows 机器上）查看它。图 6-8 显示了这些证书。

![](img/495492_1_En_6_Fig8_HTML.jpg)

图 6-8

CertMgr

从图 6-8 中值得注意的最后一点是，开发证书颁发给了 `localhost`；这一点稍后会用到。

我们可以通过打开证书详情（在撰写本文时，在 Windows 中，双击证书即可）来进一步深入查看生成的证书。图 6-9 显示了证书详情。

![](img/495492_1_En_6_Fig9_HTML.jpg)

图 6-9

证书详情

图 6-9 中最有趣的部分可能是指纹；它决定了证书的唯一标识符；为了获得信任，证书需要匹配此指纹（或受信任证书中的任何指纹），或者需要源自受信任的证书颁发机构。

让我们重新审视我们的架构：我们为**中央系统 API** 准备了一个开发证书；然而，我们正试图从一个实际上不同的机器访问此端点；我们的容器是 Linux 系统，因此它不会信任**中央系统 API** 的开发证书，就像它不会信任来自外部服务器的证书一样。

此外，我们的开发证书是针对 `localhost` 的（图 6-8），这意味着即使我们拥有相同的开发证书，它也不适用于 `host.docker.internal`。

为了解决这个问题，我们需要颁发我们自己的证书。为此，我们可以使用一个名为 `OpenSSL` 的开源工具；你可以在此处找到该工具的详细信息：

[`www.openssl.org`](http://www.openssl.org)

这是一个出色的工具；然而，就我们的目的而言，它可能会引入不必要的复杂性。

###### mkcert

相反，我们将使用一个名为 `mkcert` 的工具；以下链接是一篇由作者撰写的博客文章，说明了该工具的用法：

[`blog.filippo.io/mkcert-valid-https-certificates-for-localhost`](https://blog.filippo.io/mkcert-valid-https-certificates-for-localhost)

该软件是开源的，其仓库位于：

[`https://github.com/FiloSottile/mkcert`](https://github.com/FiloSottile/mkcert)

让我们快速过一遍如何设置证书，以便你可以在测试环境中运行项目（这假设你正在运行 Windows 主机和 Linux 容器）。

步骤 1. 安装 mkcert

在主机上安装 mkcert；你可以使用 chocolatey 通过以下命令进行安装：

```
choco install mkcert
```

注意

还有其他安装方式，我鼓励读者查阅上面列出的博客文章和仓库以获取更多信息。

步骤 2. 安装受信任的根证书

现在 mkcert 已安装，运行以下命令将创建一个受信任的根证书：

```
mkcert -install
```

这将生成一个受信任的根证书。图 6-10 显示了它的样子。

![](img/495492_1_En_6_Fig10_HTML.jpg)

图 6-10

mkcert 根证书

除了创建证书外，这还会在目录 `%localappdata%\mkcert` 中创建以下文件：

```
rootCA.pem
rootCA-key.pem
```

这意味着，现在 mkcert 创建的任何证书都将在此机器上被隐式信任，因为它拥有一个根证书颁发机构。事实上，我们的下一步就是创建这样一个证书。

步骤 3. 创建证书

使用 `mkcert` 命令，我们可以传递一个域名列表，让它为这些域名生成证书，例如：

```
mkcert localhost host.docker.internal
```

这将创建一个同时适用于 `localhost` 和 `host.docker.internal` 域名的证书。请参见图 6-11 了解此命令的预期输出。

![](img/495492_1_En_6_Fig11_HTML.jpg)

图 6-11

mkcert

这些证书基于 `mkcert` 在步骤 1 中安装的根证书颁发机构，这意味着它们将被主机信任。图 6-12 显示了新创建的证书链；从中我们可以看到，新证书链接到了受信任的根证书颁发机构，因此将被信任。

![](img/495492_1_En_6_Fig12_HTML.jpg)

图 6-12

证书链

现在我们已经创建了证书，需要将其复制到正确的位置。

步骤 4. 将证书复制到中央服务 API

现在我们可以获取这些证书并将其安装到我们的中央服务 API 中。为此，请获取步骤 3 中生成的文件，并将它们添加到中央服务 API 项目的根目录中，如图 6-13 所示。

![](img/495492_1_En_6_Fig13_HTML.jpg)

图 6-13

将证书复制到中央系统 API

放置好后，我们可以更改配置，以便 Kestrel（假设我们使用自托管）信任该证书。清单 6-14 展示了对 `appsettings.json` 的更改。

```
{
"Logging": {
"LogLevel": {
"Default": "Information",
"Microsoft.AspNetCore": "Warning"
}
},
"AllowedHosts": "*",
"Kestrel": {
"Certificates": {
"Default": {
"Path": "localhost-host.docker.internal.pem",
"KeyPath": "localhost-host.docker.internal-key.pem"
}
}
}
}
```

清单 6-14 `appsettings.json`

## 步骤 5. 将证书复制到 Ambassador API

在最后一步中，我们需要将根证书复制到 Ambassador 项目，然后更改 Docker 文件，以便在该容器上将 `mkcert` 添加为受信任的根证书颁发机构。

解决这个问题有多种方法，但最简单的是下载 `mkcert` 可执行文件，并将其与根证书颁发机构一起复制到 Ambassador 项目中。示例请参见图 6-14。

![图 6-14 将证书文件和 `mkcert` 复制到 Ambassador 项目中](img/495492_1_En_6_Fig14_HTML.jpg)

`mkcert` 文件可从以下位置下载：

[`https://github.com/FiloSottile/mkcert/releases`](https://github.com/FiloSottile/mkcert/releases)

最后一步是修改 Ambassador 的 `dockerfile`。清单 6-15 展示了新的 `dockerfile`。

```
FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443
FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src
COPY ["TravelRep.Ambassador.csproj", "TravelRep.Ambassador/"]
RUN dotnet restore "TravelRep.Ambassador/TravelRep.Ambassador.csproj"
WORKDIR /src/TravelRep.Ambassador/
COPY . .
RUN dotnet build "TravelRep.Ambassador.csproj" -c Release -o /app/build
FROM build AS publish
RUN dotnet publish "TravelRep.Ambassador.csproj" -c Release -o /app/publish
FROM base AS final
WORKDIR /app
COPY mkcert /usr/local/bin
COPY rootCA*.pem /root/.local/share/mkcert/
RUN chmod +x /usr/local/bin/mkcert \
&& mkcert -install \
&& rm -rf /usr/local/bin/mkcert
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "TravelRep.Ambassador.dll"]
```

清单 6-15 `Ambassador dockerfile`

清单 6-15 的相关部分将 `mkcert` 可执行文件复制到 `/usr/local/bin`，并将根 CA 复制到 `/root/.local/share/mkcert/`。当我们调用 `mkcert -install` 时，它会安装我们提供的根证书颁发机构，这意味着中央系统 API 中的证书现在将被视为有效证书，因为它是由该 CA 颁发的。

### 持久性

关于这些示例，我想指出的最后一点是持久性。当容器运行时，系统将保持可靠；也就是说，如果旅行代理尝试向中央系统发送消息，容器将继续运行并重试。然而，一旦容器停止，这将取消未完成的任务（实际上就像关闭运行此任务的服务器一样）。同样值得记住的是，容器是（或应该被视为）短暂的：这意味着你不能依赖容器状态的持久性。

## 总结

我们探讨了创建能够应对网络中断和连接问题的应用程序的概念。为此，我们使用了一个名为 Hangfire 的开源软件；然而，在本地存储调用状态的概念并非该工具所独有。

在本章中，我们还探讨了混沌工程的概念，以及如何通过有意引入故障，利用这一概念使我们的软件能够抵御故障。我们还讨论了 `Sidecar` 和 `Ambassador` 模式，这两种模式都非常适合我们的特定问题，同时也适用于某些类型的云架构。

最后，我们介绍了一些特定的 `docker` 和 `docker compose` 问题，尤其是在本地使用证书的问题。

在本书中，我试图展示一些（尽管有些牵强，但）真实的场景。本书中的所有问题都基于全球软件工程师和架构师每天面临的实际问题。

如果说我想传达一个信息，那就是没有绝对的标准；这不是数学，我这么说当然不是指我们所做的事情不复杂、不困难或不重要；我的意思是，对于数学家来说，存在一个正确答案：`5 + 3 = 8`——这一直是且将永远是真理，没有灰色地带。但在软件工程中，情况并非如此。

在我职业生涯的早期，我学习了关系型数据库。我了解了什么是数据库规范化以及为什么要这样做。这是存储数据的*正确*方式吗？绝对不是！然而，在当时它是正确的；硬盘的容量以兆字节而非千兆字节计量，更不用说太字节了；如果你在当时提出现在所谓的 NoSQL 数据库，争论点会是存储那么多数据成本过高。

随着硬盘空间变得便宜，人们现在开始进行数据库反规范化。仍然没有绝对的标准；每当你做出涉及软件的决策时，你都是在决定某件事比另一件事更重要。情况总是如此；例如，如果你决定使用事件溯源（正如我们在第 2 章中探讨的那样），你是在用硬盘空间换取数据的上下文和准确性。在第 1 章中，我们讨论了使用消息代理——我们决定更倾向于松耦合系统，但牺牲了通信速度。

在第 3 章中，我们决定数据完整性是更重要的因素，再次牺牲了速度。第 4 章中，我们为了数据一致性，用数据库读写速度进行了交换。

我们在第 5 章中创建了一个模块化且可扩展的管理系统，但代价是开发时间。最后，在本章中，我们选择了部署的可靠性和速度，而非系统速度和完全一致性。

我们所做的所有决策同时既是正确的也是错误的；这取决于用例——取决于客户。在设计系统时，你应该与系统的用户沟通，讨论他们将如何使用它。显然，这些对话必须精心设计；例如，如果你给用户一份非功能性需求清单（安全性、开发速度、系统速度、可靠性、可测试性、成本、可扩展性等），并让他们勾选想要的内容，他们会全部勾选！

围绕该主题的问题应聚焦于其用法。以第 2 章为例，显然，如果你问用户是否希望数据准确，他们会给出肯定的回答；但这个问题本身就会让他们对你的能力失去信心。然而，如果你询问他们关于预算以及存储一定量数据可能带来的潜在影响，你就可以解释存储这种量级的数据会带来相应的后果。最终，你们双方可能会认为，与收益相比，成本微不足道，或者项目成本可能是客户的主要考量因素。

最后，我建议，在做出这样的决定后，你应该记录下你的决策过程；你可以通过电子邮件、文档，甚至以**架构决策记录**的形式将其记录在代码本身中。

感谢您阅读本书，祝您在未来的项目中取得圆满成功。

索引

A
- 管理应用程序问题示例
- CRUD 功能
- 自定义功能
- 可扩展性
- 手动流程
- MVP 软件
- 钩子
- 注入
- 消息
- 目标架构
- 大使模式
- API 输出
- 架构决策记录 (ADR)

B
- 公告板系统 (BBS)

C
- `CallCentralSystemCheckinFireAndForget` 方法
- `CallCentralSystemCheckin` 方法
- `CallCheckin` 方法
- 收银台
- CQRS
- 事件溯源
- 聚合
- 不可变事件
- 不可变事件
- 投影/快照
- 手动流程
- 选项
- 将事件持久化到磁盘
- 加载
- 保存
- 写入文件
- 将事件持久化到内存
- 目标架构
- 审计图
- ChaosMonkey 函数
- 命令查询职责分离 (CQRS)
- 优势
- 一致性模型
- 缺点
- `CreateComment` 方法
- `CreatePost` 方法
- `CreateSinglePost` 方法
- 客户关系管理 (CRM)

D
- 依赖注入
- 依赖反转原则 (DIP)
- 分布式事务

E, F, G, H
- 最终一致性模型
- EZ Bolts

I
- 接口隔离原则
- 控制反转 (IoC)

J, K
- JavaScript 注入

L
- 里氏替换原则 (LSP)
- Lunar Polly Travel

M, N
- 最小可行产品 (MVP)
- Mock API
- MongoDB

O
- 开闭原则

P, Q
- 代理模式

R
- `ReadPosts` 方法

S
- `Send` 方法
- 边车模式
- 社交媒体 BBS
- CQRS
- 定义
- 示例
- 检查数据
- 客户端应用程序
- 数据库，更新 MongoDB
- `ProcessData` 服务
- 模式创建 Web 服务
- 需求
- CQRS 手动流程
- 选项
- 软件
- 目标架构
- SOLID
- 定义
- DIP
- 接口隔离原则
- LSP
- 开闭原则
- 单一职责原则
- 代码变动
- 定义
- 软件类
- 软件
- 弹性
- 可测试性
- SQL Server Management Studio (SSMS)
- 系统使用图

T, U, V
- 目标架构
- 选择云供应商
- 图
- 分布式服务
- 分布式事务
- 外部 API
- 获取票务可用性
- 逻辑流程
- 消息代理
- 消息队列
- 多个漏斗
- 订票
- 关联 ID
- 消息到队列
- 响应到队列
- 原则
- 私有云
- 代理
- 代理模式
- 关注点分离
- 有状态服务
- 拓宽漏斗
- 服务器
- 服务
- 票务订购系统
- 现有系统
- 现有系统考量
- 手动流程
- 最小可行产品
- 选项
- 旅行社
- 提前购买
- 机场
- 预订/取消
- 业务决策
- 定义
- 分布式事务
- 分布式事务，超时
- 示例
- 协调器
- 项目结构
- 服务总线
- 配置
- 保留预订
- 调查系统
- Lunar Polly Travel
- 需求
- 高级别
- 手动流程
- 软件设计
- 目标架构
- 事务
- 账户 ACID
- 分布式事务
- 旅行社代表问题
- 应用程序
- 中央 API
- 容器
- 显示 UI
- Docker Compose
- 持久性
- 功能需求
- 大使模式
- 缓存
- 手动流程
- 边车模式
- 宿主机
- 项目结构
- 目标架构
- `TravelRep.Ambassador`
- `TravelRep.App`

W, X, Y, Z
- 天气预报 API
- 包装器/代理