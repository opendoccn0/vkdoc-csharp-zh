# 7. 与微服务通信

在上一章中，你使用 ASP.NET Core 和 Entity Framework Core 构建了一个微服务，用于从服务器获取披萨菜单。在本章中，你将为 Blazor 客户端添加与该微服务通信的支持。你还将添加订单完成支持，从而完成项目。

## 使用 `HttpClient` 类

首先，像你在第一章中创建的那样，新建一个 Blazor WASM 项目（启用托管），命名为 `Blazor.Communication`。你将使用这个项目来检查为你生成的模板。你将先查看解决方案的服务端，然后是共享项目的代码，最后是客户端。

### 检查服务端项目

查看 `Blazor.Communication.Server` 项目，找到 `WeatherForecastController` 类，如清单 7-1 所示。

```csharp
using Blazor.Communication.Shared;
using Microsoft.AspNetCore.Mvc;

namespace Blazor.Communication.Server.Controllers;

[ApiController]
[Route("[controller]")]
public class WeatherForecastController : ControllerBase
{
    private static readonly string[] Summaries = new[]
    {
        "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm",
        "Balmy", "Hot", "Sweltering", "Scorching"
    };

    private readonly ILogger<WeatherForecastController> _logger;

    public WeatherForecastController(ILogger<WeatherForecastController> logger)
    {
        _logger = logger;
    }

    [HttpGet]
    public IEnumerable<WeatherForecast> Get()
    {
        return Enumerable.Range(1, 5)
            .Select(index => new WeatherForecast
            {
                Date = DateTime.Now.AddDays(index),
                TemperatureC = Random.Shared.Next(-20, 55),
                Summary = Summaries[Random.Shared.Next(Summaries.Length)]
            })
            .ToArray();
    }
}
```

**清单 7-1**
`WeatherForecastController` 类

这看起来有点熟悉吗？当然熟悉；这是一个 API 控制器，就像我们在上一章中看到的那样。你应该使用什么 URL 来访问 `WeatherForecast` 对象的列表？`WeatherForecastController` 类在 URI `/WeatherForecast` 上暴露了一个 REST 端点，用于检索 `WeatherForecast` 对象列表。这次，`WeatherForecastController` 使用 `[Route("[controller]")]` 属性将端点设置为通用地监听包含控制器名称（不带后缀 “Controller”）的 URI，然后使用 `[HttpGet]` 属性来期望 `GET` 方法。

要调用此方法，应在 `/weatherforecast` URI 上使用 `GET` 请求，你可以通过浏览器（或 Postman，如果更喜欢）进行尝试。运行解决方案并在浏览器中输入 URI（别忘了端口号可能不同），结果将如图 7-1 所示（天气是随机的，所以会有所不同）。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig1_HTML.jpg](img/469993_3_En_7_Fig1_HTML.jpg)

**图 7-1**
使用浏览器调用服务

清单 7-1 中的 `Get` 方法使用随机选择的温度和摘要来生成这些预报，非常适合演示。

### 使用共享项目。为什么？

现在打开 `Blazor.Communication.Shared` 项目中的 `WeatherForecast` 类，如清单 7-2 所示。

```csharp
namespace Blazor.Communication.Shared;
public class WeatherForecast
{
    public DateTime Date { get; set; }
    public int TemperatureC { get; set; }
    public string? Summary { get; set; }
    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

**清单 7-2**
`Shared` 项目中的 `WeatherForecast` 类

这个 `WeatherForecast` 类很直观，包含预报的 `Date`、摄氏度和华氏温度，以及一个 `Summary`，但我想提醒你注意：这个类位于 `Shared` 项目中。这个共享项目同时被服务器项目和客户端项目使用。如果你曾用 JavaScript 创建过 Web 应用，应该熟悉这样的体验：为服务器项目（例如用 C#）构建一个数据交换类，再为客户端用 JavaScript（或 TypeScript）构建另一个类。你必须确保这两个类序列化为相同的 JSON 格式，否则会出现运行时错误，甚至丢失数据！如果模型增长，你必须再次更新两个类。这类项目存在巨大的维护问题，因为在繁忙的工作日你可能只更新了其中一端。使用 Blazor 则不会受此困扰，因为服务器和客户端都使用 C#。这就是为什么有一个 `Shared` 项目。你把类放在这里，它们会在服务器和客户端之间共享，然后只需添加对 `Shared` 项目的引用即可使用它们。增加一个数据项意味着更新一个共享类，这很容易！不再需要更新两处代码。

### 查看客户端项目

现在来看 `Blazor.Communication.Client` 项目。在 `Pages` 文件夹中，你会找到 `FetchData` 组件，如清单 7-3 所示。

```razor
@page "/fetchdata"
@using Blazor.Communication.Shared
@inject HttpClient Http

<h3>Weather forecast</h3>

<p>This component demonstrates fetching data from the server.</p>

@if (forecasts == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Date</th>
                <th>Temp. (C)</th>
                <th>Temp. (F)</th>
                <th>Summary</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var forecast in forecasts)
            {
                <tr>
                    <td>@forecast.Date.ToShortDateString()</td>
                    <td>@forecast.TemperatureC</td>
                    <td>@forecast.TemperatureF</td>
                    <td>@forecast.Summary</td>
                </tr>
            }
        </tbody>
    </table>
}

@code {
    private WeatherForecast[]? forecasts;

    protected override async Task OnInitializedAsync()
    {
        forecasts = await Http.GetFromJsonAsync<WeatherForecast[]>("WeatherForecast");
    }
}
```

**清单 7-3**
`FetchData` 组件

让我们逐行分析。第一行添加了路由路径。你将在后续章节中学习路由。目前你只需知道，当 URI 为 `/fetchdata` 时，`FetchData` 组件将显示在浏览器中。清单 [7-3] 的第二行添加了一条 Razor `@using` 语句，用于引入共享项目的命名空间。这是必需的，因为你使用了共享项目中的 `WeatherForecast` 类。就像在 C# 中一样，你在 Razor 中使用 `using` 语句来引用其他命名空间中的类。第三行使用 Razor 的 `@inject` 语法注入了 `HttpClient` 实例。`HttpClient` 类将用于与服务器通信。你将在本章后面更详细地了解 `HttpClient` 类。不过我想指出，`永远不要`自己实例化 `HttpClient` 类的对象。Blazor 会以特殊方式设置 `HttpClient` 类，如果你自己创建实例，它将无法按预期工作！不自己创建实例的另一个原因是，这是 `FetchData` 组件的依赖项，而我们在第 5 章中学到，类和组件永远不应自行创建依赖项！在清单 [7-3] 稍下方，你会看到一个 `@if` 语句。由于你使用异步方式从服务器获取数据，`forecasts` 字段最初将保存 `null` 引用。因此，如果 `forecasts` 字段尚未设置，你需要告诉用户等待。如果网络较慢，你会看到这种情况。当你在自己的机器上测试 Blazor 应用时，网络很快，但你可以使用浏览器（此处以 Google Chrome 为例）模拟慢速网络。

### 在 Chrome 中模拟慢速网络

启动 Blazor 项目，让浏览器打开 Index 页面。现在打开浏览器的调试工具（在 Windows 上用 Chrome，按 `F12`），并选择 `Network` 选项卡，如图 [7-2] 所示。在右侧，你会看到一个下拉列表，允许你选择要模拟的网络类型。选择 `Slow 3G`。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig2_HTML.jpg](img/469993_3_En_7_Fig2_HTML.jpg)

**图 7-2**  

使用 Chrome 浏览器调试器模拟慢速网络

接下来，在 Blazor 站点上选择 `Fetch data` 选项卡（如果你已经在此选项卡上，请先切换到另一个选项卡，再切回 `Fetch data` 选项卡）。由于现在使用的是慢速网络，你会看到 `Loading…` 反馈，如图 [7-3] 所示。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig3_HTML.png](img/469993_3_En_7_Fig3_HTML.png)

**图 7-3**  

慢速网络下的 "正在加载…" 反馈