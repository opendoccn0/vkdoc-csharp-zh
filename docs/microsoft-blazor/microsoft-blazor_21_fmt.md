# 11. Blazor 状态管理

Blazor 用于构建单页应用程序，并具有有状态的编程模型，这意味着只要用户不刷新浏览器，Blazor 应用就会将状态保留在内存中。刷新浏览器将重启 Blazor 应用，从而丢失内存中的所有状态。如何保留应用程序的状态？在本章中，我们将探讨应用程序如何管理其状态，并在页面、浏览器标签页甚至不同浏览器之间传递数据。其中一些技术我们之前已经使用过，我们还将研究如何使用 redux 模式构建复杂的 Blazor 应用。

## 检查组件状态

本章附带了一个准备好的演示，因为它回顾了我们之前见过的一些技术。启动 Visual Studio，打开 `StateManagement` 演示解决方案。然后启动 `StateManagementWASM` 项目。浏览器应打开。导航到应用的导航栏，点击 `Counter` 链接。一个熟悉的组件就会被渲染。

多次点击按钮，然后刷新浏览器。计数器回到了 0！导航菜单中点击其他链接也会发生同样的情况。想象一下，这是你的应用，用户刚刚花了几分钟输入数据。用户点击了另一个页面（也许是为了查看一些参考资料），当用户返回时，所有辛苦输入的数据都消失了！如果我遇到这样的应用，我很可能会发誓再也不用了！

在 Blazor WebAssembly 应用程序中，组件在浏览器中运行，数据存储在浏览器的内存中。而在 Blazor Server 中，所有工作都在服务器上完成，通过轻量级 SignalR 连接更新 DOM。应用程序的数据存储在一个回路（circuit）中，这是 Blazor Server 区分不同用户数据的方式。回路中的数据存储在服务器的内存中。但当浏览器刷新时，Blazor 运行时会创建一个新的回路，从而丢失原回路中存储的所有数据。

所有这些都意味着，你应该采取一些额外措施来保留用户的数据。

## Blazor 在浏览器内存/回路中存储了哪些数据？

- `渲染树`：每次 Blazor 渲染组件时，都会将其存储在渲染树中，这是所有 HTML 标记的内存表示。这使得 Blazor 能够计算与先前渲染树的差异，从而仅用更改部分更新 DOM。
- `组件的字段和属性`。
- `依赖注入实例`。
- `JavaScript 互操作数据`。

我们可以在哪里存储数据，使其即使浏览器刷新后也不会丢失？选项包括：不存储数据、使用本地存储、使用服务器或使用 URL。

## 不应存储的内容

首先，我想指出，你只需要保存用户创建的数据。所有其他数据都可以轻松重建；例如，自己存储渲染树是无用的。只要组件仍保留其状态，Blazor 总是可以重新创建渲染树。通过服务获取的数据（例如天气预报）也可以通过重新访问服务器来获取。你只需要存储应用程序用户所做的更改，例如购物车、新用户注册信息等。

## 本地存储

所有现代浏览器都允许你在浏览器中持久化数据。你可以在本地存储和会话存储之间进行选择，它们的使用方式类似。主要区别在于，即使关闭计算机，本地存储也会被保留，而关闭应用程序的浏览器标签页或浏览器时，会话存储将丢失。本地存储的另一个优点是，你可以轻松地在浏览器标签页之间共享数据。

在 `StateManagementWASM` 应用运行时，点击导航菜单中的 `LocalStorage` 链接。点击按钮增加计数器。然后导航到 `Counter` 页面，再返回到 `LocalStorage` 页面。你的计数器保持了它的值！刷新浏览器。计数器仍然保持值。你甚至可以重启浏览器。

这是如何实现的？在第 10 章中，我们构建了一个本地存储服务，它使用 JavaScript 互操作将值存储到本地存储中。让我们重新回顾一下。

从服务开始，你可以在代码清单 11-1 中找到它。在这里，我们使用 `IJSRuntime` 加载代码清单 11-2 中的 JavaScript 模块。该模块提供了将值存储到本地存储的方法。

```javascript
let get = key => key in localStorage ? JSON.parse(localStorage[key]) : null;
let set = (key, value) => { localStorage[key] = JSON.stringify(value); };
let watch = async (instance) => {
window.addEventListener('storage', (e) => {
instance.invokeMethodAsync('UpdateCounter');
});
};
export { get, set, watch };
```

清单 11-2
JavaScript `LocalStorage` 模块

```csharp
using Microsoft.JSInterop;
using System.Threading.Tasks;
namespace JSInterop.Services
{
public class LocalStorageWithModule : ILocalStorage
{
private readonly IJSRuntime js;
private IJSObjectReference? module;
public LocalStorageWithModule(IJSRuntime js)
=> this.js = js;
public async ValueTask Init()
=> this.module = this.module ?? await this.js.InvokeAsync<IJSRootObject>("import", "./scripts/localstorage.js");
public ValueTask<object> GetProperty(string propName)
=> this.module!.InvokeAsync<object>("get", propName);
public ValueTask SetProperty<T>(string propName, T value)
=> this.module!.InvokeVoidAsync("set", propName, value);
public ValueTask WatchAsync<T>(T instance) where T : class
=> this.module!.InvokeVoidAsync("watch",
DotNetObjectReference.Create(instance));
}
}
```

清单 11-1
`LocalStorage` 服务

清单 11-3 中的 `CounterLocalStorage` 组件使用本地存储服务，在初始化时获取值，并在用户每次通过单击按钮更改值时存储该值。

```razor
@page "/localStorage"
@inject JSInterop.Services.ILocalStorage localStorage
@using Microsoft.AspNetCore.Components
<h3>Counter With Local Storage</h3>
<p>Current count: @CurrentCount</p>
<button @onclick="IncrementCount">Click me</button>

@code {
public int CurrentCount { get; set; }
private void IncrementCount()
{
CurrentCount++;
localStorage.SetProperty(nameof(CurrentCount), CurrentCount);
}
protected override async Task OnInitializedAsync()
{
try
{
await localStorage.Init();
await localStorage.WatchAsync(this);
int c =
await localStorage.GetProperty<int>(nameof(CurrentCount));
CurrentCount = c;
}
catch { }
}
[JSInvokable]
public async Task UpdateCounter()
{
int c =
await localStorage.GetProperty<int>(nameof(CurrentCount));
CurrentCount = c;
this.StateHasChanged();
}
}
```

清单 11-3
`CounterLocalStorage` 组件

你需要谨慎对待从本地存储检索到的值。当该值损坏时，可能会导致组件崩溃，并且由于该值是持久化的，用户无法简单地重新启动应用程序来解决问题。这就是为什么在这段代码周围有一个 `try-catch` 块。最坏的情况下，计数器会从 0 重新开始。在某些情况下，使用会话存储是更好的选择，因为当用户关闭浏览器标签页时，会话存储会被清除。

你可以使用浏览器的调试器查看存储在本地存储和会话存储中的数据。打开浏览器的调试器，并打开调试器的“应用程序”选项卡。选择“本地存储”，然后点击应用程序的 URL（例如 `https://localhost:5001`）。这将显示所有本地存储的键和值，如图 11-1 所示。你可能在此处还有其他键，尤其是在开发过程中，因为你正在构建的其他应用程序可能在此处存储了数据。

![../images/469993_3_En_11_Chapter/469993_3_En_11_Fig1_HTML.jpg](img/469993_3_En_11_Fig1_HTML.jpg)

图 11-1 浏览器的本地存储

这种做法的一个缺点是，精通技术的用户可以打开浏览器调试器中的本地存储，查看或修改值。所以不要在此处存储机密！对于 Blazor Server，你可以使用受保护的存储，我们将在本章后面讨论。本地存储还可用于在浏览器的两个或多个标签页之间通信。打开本地存储页面，复制 URL 并在新标签页中打开。选择本地存储页面，然后增加计数器的值。你会看到另一个标签页中的计数器也会更新！每次修改本地存储中的值时，浏览器都会触发 `storage` 事件，你可以通过本地存储服务的 `WatchAsync` 方法来注册此事件。这将调用组件中的 `UpdateCounter` 方法，如清单 11-3 所示。

## 服务器端

如果用户决定切换到另一个浏览器怎么办？本地存储不能跨浏览器工作，因此在这种情况下，你需要将状态存储在服务器上。然后服务器可以决定将该数据持久化到哪里，例如数据库中。

演示解决方案中有一个 `StateService` 项目，你需要在运行 `StateManagementWASM` 项目之前运行它。使用命令行将当前文件夹设置为 `StateService` 项目的文件夹，然后输入 `dotnet run`。这应该会启动服务器（我已将该服务器保持得尽可能精简，因此它只将数据保存在内存中，但稍加修改，你就可以将数据存储在任何想要的地方）。这也意味着重启服务器将重置其所有数据。

启动 `StateManagementWASM` 项目，然后从导航菜单中选择“状态服务”页面。将计数器增加几次。现在从另一个浏览器（或使用另一个标签页）打开该页面。你会看到另一个应用程序将使用你在第一个浏览器中设置的计数器值！

那么这是如何工作的呢？打开 `StateService` 项目，在 `Services` 文件夹中找到 `StateService` 类，如清单 11-4 所示。这个泛型类允许你使用键（`user`）来存储和检索状态。为什么用 `user`？因为此状态服务可以被所有人使用，所以我们需要一个用户标识属性。由于我们将在第 16 章中讨论如何识别用户，我决定简单地在客户端应用程序中硬编码用户，但你可以轻松地将其替换为通过身份验证获得的一个标识用户的字符串。

```csharp
using System.Collections.Generic;
namespace StateService.Services
{
    public class StateService<T>
    {
        private readonly Dictionary<string, T> counters
            = new Dictionary<string, T>();
        public T? GetState(string user)
        {
            if (this.counters.TryGetValue(user, out T? state))
            {
                return state;
            }
            return default;
        }
        public void SetState(string user, T state)
            => this.counters[user] = state;
    }
}
```

清单 11-4 `StateService` 类

`StateService` 实例通过清单 11-5 中的 `StateController` 公开。这里除了 `[FromRoute]` 和 `[FromBody]` 特性之外，没有什么新内容。使用 Web API 时，控制器会尝试为其参数插入正确的值，并且会查看路由、查询字符串、正文以及其他位置。在参数上使用 `[FromRoute]` 和 `[FromBody]` 特性将限制数据的来源。例如，`user` 参数应始终来自路由，因此我们使用 `[FromRoute]`。我们将在请求的正文中发布新的状态值，因此我们告诉控制器仅接受来自请求正文的这个值。你可以在 [`docs.microsoft.com/aspnet/core/mvc/models/model-binding`](https://docs.microsoft.com/aspnet/core/mvc/models/model-binding) 找到更多信息。

```csharp
using Microsoft.AspNetCore.Mvc;
using StateService.Services;

namespace StateService.Controllers
{
    [ApiController]
    public class StateController : ControllerBase
    {
        private readonly StateService stateService;
        public StateController(StateService stateService)
            => this.stateService = stateService;

        [HttpGet("state/{user}")]
        public ActionResult Get([FromRoute] string user)
            => Ok(this.stateService.GetState(user));

        [HttpPost("state/{user}")]
        public void Post([FromRoute] string user, [FromBody] int state)
            => this.stateService.SetState(user, state);
    }
}
```

代码清单 11-5 `StateController` 类

还有一件事，我们的服务将运行在与应用程序不同的 URL 上（我们可以将状态服务和应用程序托管在同一个 ASP.NET 项目中，但我想向您展示一些重要的东西），在这种情况下，我们需要配置*跨域请求*（CORS）。浏览器不允许您在不进行额外工作的情况下访问运行在其他 URL（跨域）上的服务。这是一个安全特性，称为*同源策略*，可以防止恶意站点从另一个站点读取数据。服务器可以允许浏览器从其他源（即其他 URL）访问其数据，但此时我们需要在服务器上通过 CORS 显式启用此功能。您可以在 [`https://docs.microsoft.com/aspnet/core/security/cors`](https://docs.microsoft.com/aspnet/core/security/cors) 了解更多关于 CORS 的信息。

打开 `Startup` 类，查看 `ConfigureServices` 方法，如代码清单 11-6 所示。这里我们添加了一个 CORS 策略，允许 `localhost:5001`（我们的 Blazor 应用程序）访问此服务。我们还需要启用 `content-type` 标头（用于 REST）以及我们需要的 HTTP 方法。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddCors(options =>
    {
        options.AddPolicy(name: "CORS",
            builder =>
            {
                builder.WithOrigins("https://localhost:5001");
                builder.WithHeaders("content-type");
                builder.WithMethods("GET", "POST");
            });
    });
    services.AddControllers();
    services.AddSingleton<StateService>();
}
```

# 代码清单 11-6  
ConfigureServices 方法

最后，我们在 `Startup` 类的 `Configure` 方法中启用 CORS 中间件，如代码清单 11-7 所示，这将允许浏览器向我们的服务查询 CORS 相关信息。文档指出，我们需要将 `UseCors` 方法放在 `UseRouting` 和 `UseEndpoints` 方法之间。在调用 `UseCors` 时传入策略名称。

```csharp
app.UseRouting();

app.UseCors("CORS");

app.UseAuthorization();

app.UseEndpoints(endpoints =>
{
    endpoints.MapControllers();
});
```

# 代码清单 11-7  
Configure 方法

至此，我们关于状态服务的讨论就结束了。接下来看一下 Blazor 应用程序中的实现。

我们在 Blazor WASM 应用程序中使用一个服务与服务器通信，如代码清单 11-8 所示。该服务使用 `HttpClient` 与 `StateService` 服务器通信。

```csharp
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;

namespace StateManagementWASM.Services
{
    public class StateService
    {
        private readonly HttpClient httpClient;

        public StateService(HttpClient httpClient)
        {
            this.httpClient = httpClient;
        }

        public async Task GetState(string user)
            => await httpClient.GetFromJsonAsync($"state/{user}");

        public async Task SetState(string user, T state)
            => await httpClient.PostAsJsonAsync($"state/{user}", state);
    }
}
```

# 代码清单 11-8  
客户端的 `StateService` 类

代码清单 11-9 中的 `CounterState` 组件在其 `OnInitializedAsync` 方法中使用此服务来检索状态值，并在 `IncrementCount` 方法中更新状态。这与本地存储的情况几乎完全相同。

```csharp
using Microsoft.AspNetCore.Components;
using StateManagementWASM.Services;
using System.Threading.Tasks;

namespace StateManagementWASM.Pages
{
    public partial class CounterState
    {
        [Inject]
        public StateService counterStateService { get; set; } = default!;
        public int CurrentCount { get; set; }

        private async Task IncrementCount()
        {
            CurrentCount++;
            await counterStateService.SetState("peter", CurrentCount);
        }

        protected override async Task OnInitializedAsync()
        {
            int? state = await counterStateService.GetState("peter");
            if (state.HasValue)
            {
                CurrentCount = state.Value;
            }
        }
    }
}
```

# 代码清单 11-9  
`CounterState` 组件

## URL

在某些情况下，将导航数据（例如向导中的步骤计数或正在显示的产品 ID）存储在页面的 URL 中是非常有意义的。这样做的好处是用户可以将此页面添加到收藏夹，并且存储在 URL 中的数据将在浏览器刷新后仍然保留，并且可以在不同浏览器中正常工作。让我们看一个例子。使用 `StateManagementWASM` 演示，单击导航栏中的 URL 链接。这将显示 `counterURL` 组件。现在使用按钮增加计数器并观察 URL。这就是我们存储计数器当前值的地方。

查看代码清单 11-10 中的 `counterURL` 组件。这里我们使用路由将 `CurrentCount` 的值放入同名的参数中。我还使用了 `int?` 约束将这个参数设为可选的整数。当按钮被点击时，我们使用 `NavigationManager` 导航到相同的 URL，但传递增加后的值。就是这样。

```razor
@page "/counterURL/{CurrentCount:int?}"
@inject NavigationManager navigationManager

## URL 中的计数器

当前计数: @CurrentCount

点击我

@code {
    [Parameter]
    public int CurrentCount { get; set; }

    private void IncrementCount()
    {
        navigationManager.NavigateTo($"/counterURL/{CurrentCount + 1}");
    }
}
```

代码清单 11-10  
counterURL 组件

## 使用受保护的浏览器存储

您可以使用相同的技术在 Blazor Server 中存储状态，但还有一种可能性。我们可以将数据存储在本地存储或会话存储中，但现在使用加密。这使用了 ASP.NET Core 数据保护 API，它将在服务器上加密您的数据，然后将加密后的数据存储在浏览器的本地存储（或会话存储）中。这仅适用于 Blazor Server，因为数据保护 API 需要服务器提供加密。

在演示解决方案中，您可以找到 `StateManagementServer` 项目。运行该项目并单击“本地存储”导航链接。增加计数器，然后打开浏览器的调试器。选择“应用程序”选项卡，然后单击本地存储中应用程序的 URL。查看 `counter` 键（同样，其他键可能来自其他项目，因为每个项目默认使用 `localhost:5001`）。这里的 `counter` 键显然是加密的（包含某个整数值）。

让我们看一下代码清单 11-11 中的 `CounterProtectedStorage` 组件。要使用受保护的存储，您需要使用 `ProtectedLocalStorage`（或 `ProtectedSessionStorage`）实例，通过依赖注入请求它。该实例允许您异步获取、设置和删除键。

在 `OnInitializedAsync` 方法中，使用 `GetAsync` 方法检索值。这可能不会成功，因此该方法返回一个 `ProtectedBrowserStorageResult`，它有一个 `Success` 属性。当此属性为 `true` 时，您可以使用 `Value` 属性访问该值。

当按钮被点击时，使用 `SetAsync` 方法更新值。

## Redux 模式

使用 Blazor 构建复杂应用程序可能变得具有挑战性。单页应用需要管理比传统网页多得多的状态，因为部分状态会在不同页面之间共享。有时客户还可能需要撤销/重做等高级功能。*Redux* 是一种用于降低应用程序复杂性的模式。使用 Redux，我们将遵循若干原则，这些原则基于最小化 API，并借助不可变性为我们带来可预测的行为。通过 Redux，状态的可变性变得可预测。让我们从 Redux 的几个基本构建块开始。

### 整体概览

在 Redux 中，我们有一个应用存储（store），通过动作（action）和归约器（reducer）来修改它。当用户与应用交互时，我们会*派发*一个动作，该动作包含需要应用的变更。然后*归约器*将这些变更应用到*存储*，生成一个新的存储实例。我们的组件（即*视图*）随后会根据存储来更新自身。这个过程会不断重复，如图 11-2 所示。请注意其中的*单向变更流*。

![../images/469993_3_En_11_Chapter/469993_3_En_11_Fig2_HTML.png](img/469993_3_En_11_Fig2_HTML.png)

**图 11-2**
Redux 概览

### 应用存储

在 Redux 中，我们将所有状态存储在一个单一的对象层级结构中，称为应用存储。我们将这个存储视为“单一事实来源”。为了保持可管理性，该存储是不可变的，这意味着对存储的每一次更改都会产生一个新的实例。请注意，这并不意味着每次更改后我们都会深拷贝整个存储实例；不，只有当需要变更时，层级结构中的单个对象才会被替换为新实例。例如，在 PizzaPlace 应用中，存储会包含三部分数据：菜单、购物车和客户信息。当我们向购物车添加商品时，会得到一个新的存储实例，其中的菜单和客户信息保持不变，只有购物车被替换为新实例。请注意，这使我们能够跟踪每一次状态变更，并且可以轻松撤销，从而开启撤销/重做等功能。要撤销一项变更，我们只需从跟踪的状态中恢复之前的状态即可！应用存储允许视图（Blazor 组件）访问其数据，并使用归约器来修改数据（通过创建新的不可变片段）。
还有另一种称为 *Flux* 的模式；两者唯一的区别在于，Flux 拥有多个存储，而 Redux 选择将所有内容放在一个单一的存储中。

### 动作

每当应用想要触发状态变更时（例如，因为用户点击按钮、计时器到期等），我们就会派发一个动作。该动作包含所需的数据，以便派发器知道要做什么。例如，对于 Counter 组件，我们可以有一个 `IncrementCounterAction` 类，它不包含任何数据，因为其实例的 `Type` 足以让派发器处理。如果我们想将 Counter 设置为一个特定的值，可以使用 `UpdateCounterAction`，其中会包含所需的值。动作描述了应用中发生的事情，并被派发器用来应用所需的变更。

### 归约器

归约器的职责是将一个动作应用到存储。归约器必须是纯函数。*纯函数*是指对于其参数总是返回相同结果的函数。例如，两个数相加是一个纯函数，对 2 和 3 调用加法永远返回 5。获取时间则不是纯函数，因为在不同时间点调用该函数返回的值不同。

### 视图

视图（在我们的例子中是 Blazor 组件）访问存储以渲染数据，并订阅存储中的变更，以便在数据通过归约器发生变化时能够更新自身。

### 使用 Fluxor

现在来看一个使用 Redux 模式的实际实现。我们将使用 *Fluxor*，它由 Peter Morris 和 GitHub 社区编写，是 Flux 模式（Redux 是其特例）的一个出色实现。

首先创建一个新的托管 Blazor WebAssembly 项目，命名为 `UsingRedux`。在共享项目中启用 C# 可为空引用类型选项，如清单 11-12 所示。

```
net6.0

enable
```

**清单 11-12**
启用可为空引用类型

我们先使用 Fluxor 库来实现 Counter 组件，因此需要将 NuGet 包 `Fluxor` 添加到 `UsingRedux.Shared` 项目中。我喜欢将存储、动作和归约器放在共享库中，这样可以方便地与其他应用类型一起使用。

#### 创建存储

在共享项目中添加一个名为 `Stores` 的新文件夹。

添加一个新类 `AppStore`，如清单 11-13 所示。这里我使用了新的 C# `record` 类型，这是一种构建不可变引用类型的实用方式。借助其便捷的语法，我们可以创建 `AppStore` 类型并添加三个不可变属性。因此，`AppStore` 类型的参数使用 *Pascal 命名法*。这些参数会被编译成 `AppStore` 类型上的公共只读属性，所以我们应该遵循属性的命名约定。你可以在 [`docs.microsoft.com/dotnet/csharp/whats-new/tutorials/records`](https://docs.microsoft.com/dotnet/csharp/whats-new/tutorials/records) 了解更多关于 `record` 类型的信息。`ClickCounter` 属性保存 Counter 的数据，`IsLoading` 和 `Forecasts` 属性保存 FetchData 组件使用的数据。

```csharp
namespace UsingRedux.Shared.Stores
{
    // AppStore 是一个不可变引用类型！
    public record AppStore(
        int ClickCounter,
        bool IsLoading,
        WeatherForecast[]? Forecasts
    );
}
```

**清单 11-13**
我们的应用存储

`AppStore` 实例将使用 Fluxor 库自带的泛型 `Feature<T>` 类型进行初始化。在共享项目中添加一个名为 `Features` 的新文件夹，并添加 `AppFeature` 类，如清单 11-14 所示。`AppFeature` 将初始化我们的 `AppStore` 实例，因为 Fluxor 会调用 `GetInitialState` 方法并将其结果用作初始存储的值。

```csharp
using Fluxor;
using System;
using UsingRedux.Shared.Stores;

namespace UsingRedux.Shared.Features
{
    public class AppFeature : Feature<AppStore>
    {
        public override string GetName()
            => nameof(AppStore);

        protected override AppStore GetInitialState()
            => new AppStore(
                ClickCounter: 0,
                IsLoading: false,
                Forecasts: Array.Empty<WeatherForecast>()
            );
    }
}
```

## 清单 11-14
AppFeature 类

### 在 Blazor 应用中使用存储

现在在 `UsingRedux.Client` 项目中启用可为空引用类型，并向其添加 NuGet 包 `Fluxor.Blazor.Web`。我们还需要添加一些 JavaScript，因此打开你的 `index.html` 页面，将清单 11-15 中的 `<script>` 标签添加到 `<head>` 部分的末尾。

```html
<script src="_content/Fluxor.Blazor.Web/scripts/fluxor-store.js"></script>
```

**清单 11-15**
Fluxor 脚本

### 打开 `Program.cs`，并按代码清单 [11-16] 所示配置依赖注入，添加对 `Fluxor` 的支持。#469993_3_En_11_Chapter.xhtml#PC16 `Fluxor` 利用依赖注入来发现我们的 Redux 类（例如 reducer）。由于这些类定义在共享项目中，我们使用 `AppStore` 类来获取相应的程序集。

```csharp
using Fluxor;
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Net.Http;
using System.Reflection;
using System.Threading.Tasks;
using UsingRedux.Shared.Stores;

namespace UsingRedux.Client
{
    public class Program
    {
        public static async Task Main(string[] args)
        {
            var builder = WebAssemblyHostBuilder.CreateDefault(args);
            builder.RootComponents.Add("#app");
            builder.Services.AddScoped(sp => new HttpClient
            {
                BaseAddress =
            new Uri(builder.HostEnvironment.BaseAddress) });
            Assembly storeAssembly = typeof(AppStore).Assembly;
            builder.Services
                .AddFluxor(options =>
                options.ScanAssemblies(storeAssembly));
            await builder.Build().RunAsync();
        }
    }
}
```

代码清单 11-16 在 Blazor 中启用 Fluxor

打开 `App.razor` 类，并按代码清单 [11-17] 所示在顶部添加 `StoreInitializer` 组件。#469993_3_En_11_Chapter.xhtml#PC17 该组件将使用 `AppFeature` 类为当前用户初始化存储。

代码清单 11-17
添加存储初始化器

在客户端项目的 `Pages` 文件夹中新增一个名为 `Counter.razor.cs` 的文件，并按代码清单 [11-18] 实现该类。#469993_3_En_11_Chapter.xhtml#PC18 我们的计数器需要访问存储，因此我们使用依赖注入来获取 `IState<AppStore>` 的实例。该接口封装了 `AppState`，可通过 `Value` 属性获取。为简化访问，我还添加了一个辅助属性 `AppStore`。

```csharp
using Fluxor;
using Microsoft.AspNetCore.Components;
using UsingRedux.Shared.Stores;

namespace UsingRedux.Client.Pages
{
    public partial class Counter
    {
        [Inject]
        public IState<AppStore> State { get; set; } = default!;
        public AppStore AppStore => State.Value;
    }
}
```

代码清单 11-18 Counter 的代码

现在按代码清单 [11-19] 更新 `Counter.razor` 文件。#469993_3_En_11_Chapter.xhtml#PC19 每个使用存储的组件都应订阅存储中的变化。`FluxorComponent` 负责处理这一点，因此我们只需让组件继承自该基类即可。我们的计数器需要显示存储中的计数值，于是用 `@AppStore.ClickCounter` 来显示其值。

```razor
@inherits Fluxor.Blazor.Web.Components.FluxorComponent
@page "/counter"

<h3>Counter</h3>
<p>Current count: @AppStore.ClickCounter</p>
<button @onclick="() => { }">Click me</button>
```

代码清单 11-19 Counter 的标记

生成并运行应用程序。点击“Counter”链接。你会看到一个初始值为 0 的计数器，但按钮还没有任何作用。接下来该添加 action 和 reducer 了。

### 添加 Action

在共享项目中，添加一个名为 `Actions` 的文件夹，然后加入代码清单 [11-20] 中的 `IncrementCounterAction` 类。#469993_3_En_11_Chapter.xhtml#PC20 这里我再次使用了记录类型，因为 action 应该是不可变的（而且我喜欢它的简洁）。该 action 不需要任何数据，因为 action 的类型本身已足够让 reducer 完成其工作。

```csharp
namespace UsingRedux.Shared.Actions
{
    public record IncrementCounterAction;
}
```

代码清单 11-20 IncrementCounterAction

本章后面还会添加更多 action，现在我们先继续实现 reducer。

### 实现 Reducer

在共享项目中添加一个名为 `Reducers` 的文件夹，并按代码清单 [11-21] 将 `AppReducer` 类加入其中。#469993_3_En_11_Chapter.xhtml#PC21 Reducer 应为纯函数，因此使用相同参数调用同一个 reducer 应得到相同的结果。我知道我在重复自己，但这非常重要。由于 reducer 必须是纯函数，它们通常不需要除 `AppStore` 和 Action 类之外的任何数据。为了避免诱惑，我建议你将 reducer 方法设为 `static`，并将其放入一个 `static` 类中。这不应限制 reducer 的可测试性。`Fluxor` 还要求你在方法上添加 `[ReducerMethod]` 特性，以便通过反射来发现 reducer。通常反射较慢，但只要只在初始化应用时反射一次，就没有问题。所以不用担心。这个 reducer 应返回一个新的 `AppStore` 实例，其中 `ClickCounter` 递增 1。同样，C# 记录非常适合这种场景，因为我们可以使用 `with` 语法并列出需要更改的属性，来完整复制（浅克隆）`AppStore`。这种语法会返回存储的一个新实例，其中包含所列属性的新值。

```csharp
using Fluxor;
using UsingRedux.Shared.Actions;
using UsingRedux.Shared.Stores;

namespace UsingRedux.Shared.Reducers
{
    public static class AppReducer
    {
        [ReducerMethod]
        public static AppStore ReduceIncrementCounterAction(AppStore state, IncrementCounterAction action)
```

## 更新 Counter 组件

现在我们已经有了 action 和 reducer，接下来可以更新 Counter 组件，让按钮正常工作。

首先按代码清单 11-22 更新 Counter 的代码。我们需要一个分发器（dispatcher），因此请依赖注入提供一个。在 `IncrementCounter` 方法中，我们创建 `IncrementCounterAction`，然后用 `Dispatcher` 分发它。就这样！借助 Redux，你的组件只知道 action，却不知道它将如何实现，从而再次将逻辑排除在组件之外！

```csharp
using Fluxor;
using Microsoft.AspNetCore.Components;
using UsingRedux.Shared.Actions;
using UsingRedux.Shared.Stores;

namespace UsingRedux.Client.Pages
{
    public partial class Counter
    {
        [Inject]
        public IState<AppStore> State { get; set; } = default!;
        [Inject]
        public IDispatcher Dispatcher { get; set; } = default!;
        public AppStore AppStore => State.Value;

        public void IncrementCounter()
        {
            var action = new IncrementCounterAction();
            Dispatcher.Dispatch(action);
        }
    }
}
```

代码清单 11-22 带有 Action 和 Dispatch 的 Counter 代码

更新 Counter，使得点击按钮时调用 `IncrementCounter` 方法，如代码清单 11-23 所示。

```razor
@inherits Fluxor.Blazor.Web.Components.FluxorComponent
@page "/counter"

<h3>Counter</h3>
<p>Current count: @AppStore.ClickCounter</p>
<button @onclick="IncrementCounter">Click me</button>
```

代码清单 11-23 让 Counter 按钮生效

运行应用程序并点击 Counter 组件上的按钮。计数值应该会增加！

## Redux 副作用（Effects）

如果我们需要调用异步方法怎么办？可以在 reducer 中调用吗？不行！因为 reducer 是同步的，调用异步方法要么会阻塞 reducer，要么会在未获得所需结果时就直接返回。为解决这个问题，Redux 使用副作用（effects），它们是异步的，通过 action 和 reducer 来运作。使用副作用时，我们会用到两个 action：一个用于异步启动副作用，当副作用完成时，再用另一个 action 分发结果。理解副作用的最好方式是看一个例子，下面我们用 Redux 实现 `FetchData` 组件。

## 添加第一个 Action

首先添加另一个 action，用于发起异步调用以获取天气预报。在共享项目的 `Actions` 文件夹中，添加代码清单 11-24 中的 `FetchDataAction` 记录。

```csharp
namespace UsingRedux.Shared.Actions
{
    public record FetchDataAction;
}
```

代码清单 11-24 `FetchDataAction` 记录

在客户端项目的 `Pages` 文件夹中添加一个新的 `FetchData.razor.cs` 文件，以实现如代码清单 11-25 所示的 `FetchData` 组件。我们再次注入 store 和 dispatcher，并在 `OnInitialized` 生命周期方法中分发 `FetchDataAction`。不要忘记调用基类的 `OnInitialized` 方法！

```csharp
using Fluxor;
using Microsoft.AspNetCore.Components;
using UsingRedux.Shared.Actions;
using UsingRedux.Shared.Stores;

namespace UsingRedux.Client.Pages
{
    public partial class FetchData
    {
        [Inject]
        public IState<AppStore> State { get; set; } = default!;
        [Inject]
        public IDispatcher Dispatcher { get; set; } = default!;
        public AppStore AppStore => State.Value;

        protected override void OnInitialized()
        {
            Dispatcher.Dispatch(new FetchDataAction());
            base.OnInitialized();
        }
    }
}
```

代码清单 11-25 `FetchData` 组件的代码

更新 `FetchData.razor` 文件，使其继承自 `FluxorComponent` 并按代码清单 11-26 所示使用 store 实例。这里我们不再需要 `HttpClient`（或服务），请将其移除。我们还会检查 store 的 `IsLoading` 属性，在获取数据期间显示加载 UI。最后，我们将遍历 `Forecasts` 属性来显示天气预报。

```razor
@inherits Fluxor.Blazor.Web.Components.FluxorComponent
@page "/fetchdata"
@using UsingRedux.Shared

<h1>天气预报</h1>
<p>此组件演示了从服务器获取数据。</p>

@if (AppStore.IsLoading)
{
    <p><em>加载中...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>日期</th>
                <th>温度 (°C)</th>
                <th>温度 (°F)</th>
                <th>摘要</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var forecast in AppStore.Forecasts!)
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
```

# 11. 使用 Redux 进行状态管理

## 代码清单 11-26
`FetchData` 组件的标记

我们还需要为此动作添加一个 reducer，因此在静态类 `AppReducer` 中添加 `ReduceFetchDataAction` 方法，如代码清单 11-27 所示。这会将 store 的 `IsLoading` 属性设置为 `true`，从而让 `FetchData` 组件显示加载 UI。

```csharp
[ReducerMethod]
public static AppStore ReduceFetchDataAction(AppStore state, FetchDataAction action)
    => state with { IsLoading = true };
```

## 代码清单 11-27
`ReduceFetchDataAction` Reducer 方法

### 添加第二个动作和 Effect

在共享项目的 `Actions` 文件夹中添加另一个名为 `FetchDataResultAction` 的动作，如代码清单 11-28 所示。此类型包含一个属性，用于保存我们将在 reducer 中使用的天气预报数据。

```csharp
namespace UsingRedux.Shared.Actions
{
    public record FetchDataResultAction(WeatherForecast[]? Forecasts);
}
```

## 代码清单 11-28
`FetchDataResultAction` 记录

在 `Shared` 项目中添加一个新的 `Effects` 文件夹，并添加 `System.Net.Http.Json` 包。我们需要此包来访问 `HttpClient` 类及其扩展方法。

现在按代码清单 11-29 实现 effect。我们的 effect 需要继承自 `Effect<T>` 基类，其中 `T` 是触发该 effect 的动作。因此，当 `FetchData` 组件分发 `FetchDataAction` 时，此 effect 会被实例化，并且 `HandleAsync` 方法将由 Fluxor 调用。当你的 effect 需要某些依赖项时，只需通过 effect 的构造函数请求即可。依赖注入会提供！在 `HandleAsync` 方法内部，我们调用异步方法（此处为 `GetFromJsonAsync`），并在其返回后使用 `FetchDataResultAction` 分发结果。

```csharp
using Fluxor;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;
using UsingRedux.Shared.Actions;

namespace UsingRedux.Shared.Effects
{
    public class FetchDataActionEffect : Effect<FetchDataAction>
    {
        private readonly HttpClient httpClient;

        public FetchDataActionEffect(HttpClient http)
            => this.httpClient = http;

        public override async Task HandleAsync(FetchDataAction action, IDispatcher dispatcher)
        {
            WeatherForecast[]? forecasts = await this.httpClient.GetFromJsonAsync<WeatherForecast[]>("WeatherForecast");
            dispatcher.Dispatch(new FetchDataResultAction(forecasts));
        }
    }
}
```

## 代码清单 11-29
`FetchDataActionEffect` 类

现在我们还需要另一个 reducer，因此按代码清单 11-30 将方法添加到 `AppReducer` 类中。这会将 store 的 `IsLoading` 设置为 `false`，并将 store 的 `Forecasts` 属性设置为 effect 获取到的天气预报数据。

```csharp
[ReducerMethod]
public static AppStore ReduceFetchDataResultAction(AppStore state, FetchDataResultAction action)
    => state with { IsLoading = false, Forecasts = action.Forecasts };
```

## 代码清单 11-30
`ReduceFetchDataResultAction` Reducer

生成并运行。现在你应该能够获取天气预报了！
可以将 effect 视为一种拦截机制，它通过分发某个动作来触发。

### 小结

在本章中，我们探讨了状态管理——即即使用户刷新浏览器，我们如何保持状态？我们可以将应用程序状态存储在本地存储、服务器和 URL 中。然后我们了解了 redux 模式，该模式用于构建复杂应用程序。Redux 通过应用几个原则使这一过程更加容易。组件数据绑定到 `Store` 对象，你可以通过分发包含所需更改的动作来改变该对象。然后 reducer 将此更改应用到 store，这将触发组件的更新，完成循环。Redux 和 flux 的优势在于最终会得到许多小类，这些类遵循单一职责原则，更易于维护。

# 12. 使用 Blazor 和 SignalR 构建实时应用程序

如果你的应用程序需要在客户端与服务器之间，甚至客户端之间进行实时通信，该怎么办？在这种情况下，你可以使用 SignalR。在本章中，我们将探讨如何在 Blazor 中使用 SignalR 构建实时应用程序。

## 什么是 SignalR？

SignalR 是一个库，允许你构建实时应用程序，并使服务器和客户端能够相互发送消息。你可以在桌面应用程序、移动应用程序以及网站中使用 SignalR。它有 .NET 实现，也有 JavaScript 实现。一个典型的应该使用 SignalR 的应用程序是聊天应用程序，客户端通过服务器相互通信。当服务器从客户端收到聊天消息时，它可以将该消息发送回其他客户端。SignalR 尤其适用于需要高频更新的应用程序，例如多人游戏、社交网络、拍卖等。

## SignalR 是如何工作的？

SignalR 使用 WebSockets。与 HTTP 不同，WebSockets 在客户端和服务器之间使用全双工连接，这意味着客户端和服务器保持 TCP 连接打开，因此可以相互发送消息，而无需采用经典模型（即客户端必须发起对话）。为了实现这一点，WebSockets 通过现有的 HTTP 连接在客户端和服务器之间建立 TCP 连接，这对于发送小消息来说效率要高得多。所有现代浏览器都支持 WebSockets，如 [`caniuse.com/?search=websockets`](https://caniuse.com/?search=websockets) 和图 12-1 所示。

![../images/469993_3_En_12_Chapter/469993_3_En_12_Fig1_HTML.jpg](img/469993_3_En_12_Fig1_HTML.jpg)

图 12-1
支持的浏览器

SignalR 负责处理连接，并允许你同时向所有客户端、特定客户端组甚至单个特定客户端发送消息。

## 构建白板应用程序

让我们构建一个白板应用程序，其中你将拥有一个（如许多办公室里可见的）白板，可以在上面绘图。之后，我们将添加 SignalR，以便所有用户都能与白板交互，并实时看到其他人在绘制什么。

### 创建白板解决方案

首先创建一个新的服务端托管的 Blazor WebAssembly 解决方案，并将其命名为 `WhiteBoard`。从 `Pages` 和 `Shared` 文件夹中删除所有 Blazor 组件。我们不需要这些。同时删除 `App` 组件的所有内容。最后，从 `_Imports.razor` 中删除 `@using WhiteBoard.Client` 语句。

首先，按照清单 12-1 添加一个名为 `LineSegment` 的新 C# 结构体到共享项目中。我们将在服务器和客户端中使用这个结构体来表示绘图，逐段绘制。

```csharp
using System.Drawing;

namespace WhiteBoard.Shared
{
    public struct LineSegment
    {
        public LineSegment(PointF start, PointF end)
        {
            Start = start;
        }
    }
}
```

## 基础组件定义

### LineSegment 类

```csharp
public PointF Start { get; set; }
public PointF End { get; set; }
```

清单 12-1  
`LineSegment` 类

在 `Pages` 文件夹中添加一个新组件，命名为 `Board`。按照清单 12-2 完成标记。我们的 `Board` 组件将使用 HTML `<canvas>` 元素来显示绘图并处理用户与白板的交互。

```html
<!-- 清单 12-2 -->
```

清单 12-2  
`Board` 组件

按照清单 12-3 添加一个名为 `Board.razor.cs` 的新 C# 文件。目前这个类除了让项目能够编译之外，并没有做太多有用的事情，但我们接下来会逐步完善。

```csharp
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Web;
using Microsoft.JSInterop;
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Threading.Tasks;
using WhiteBoard.Shared;

namespace WhiteBoard.Client.Pages
{
    public partial class Board
    {
        [Parameter]
        public List<LineSegment> LineSegments { get; set; } = default!;
        [Parameter]
        public Func<LineSegment, Task> AddSegment { get; set; } = default!;
        public ElementReference board = default!;

        private void MouseDown(MouseEventArgs e) { }
        private void MouseUp(MouseEventArgs e) { }
        private void MouseMove(MouseEventArgs e) { }
    }
}
```

清单 12-3  
`Board` 组件的实现

现在用清单 12-4 更新 `App` 组件的标记，并用清单 12-5 的代码隐藏文件。`App` 组件将负责跟踪线段，因此它将线段作为参数传递，并将 `AddLineSegment` 回调传递给白板组件。

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using WhiteBoard.Shared;

namespace WhiteBoard.Client
{
    public partial class App
    {
        private readonly List<LineSegment> LineSegments = new List<LineSegment>();

        private Task AddLineSegment(LineSegment segment)
        {
            List<LineSegment> segments = new List<LineSegment>() { segment };
            this.LineSegments.Add(segment);
            return Task.CompletedTask;
        }
    }
}
```

清单 12-5  
`App` 组件的实现

```html
<!-- 清单 12-4 -->
```

清单 12-4  
`App` 组件

## 实现鼠标处理逻辑

现在我们可以实现 `Board` 组件的鼠标处理逻辑。当用户点击并拖动鼠标时，我们将添加一个新的线段。首先，在 `Board` 类旁边添加 `MouseButton` 枚举，如清单 12-6 所示。这将抽象鼠标事件中用于鼠标按钮的数字（我讨厌在代码中使用“魔法数字”）。

```csharp
public enum MouseButton
{
    Left, Middle, Right
}
```

清单 12-6  
`MouseButton` 枚举

现在按照清单 12-7 更新 `Board` 的鼠标处理方法。`trackMouse` 字段用于跟踪左键是否被按下。它在 `MouseDown` 事件处理方法中被设为 `true`，在 `MouseUp` 事件处理方法中被设回 `false`。

当 `trackMouse` 字段为 `true` 时，`MouseMove` 事件处理方法会调用 `AddSegment` 回调。但我们还需要做另一件事。鼠标事件每秒可能触发数十次，因此我们需要对这些事件进行节流。这就是为什么 `lastEvent` 字段会跟踪鼠标移动之间的时间差，并且只在两次调用之间至少间隔 200 毫秒时才调用 `AddSegment` 回调。当然，我们需要知道鼠标位置，为此该实现使用了 `lastPos` 字段。在 `MouseDown` 方法中，当按下鼠标左键时，我们将其初始化为当前鼠标位置。然后使用该字段，以 `lastPos` 和 `currentPos` 作为参数调用 `AddSegment` 回调。最后，我们将 `lastPos` 重置为当前鼠标位置，因为这将成为下一个线段的起点。

```csharp
private PointF lastPos = new PointF(0, 0);
private DateTime lastEvent;
private bool trackMouse = false;

private void MouseDown(MouseEventArgs e)
{
    if (e.Button == (int)MouseButton.Left)
    {
        this.trackMouse = true;
        this.lastPos = new PointF((float)e.ClientX, (float)e.ClientY);
    }
}

private void MouseUp(MouseEventArgs e) => this.trackMouse = false;

private void MouseMove(MouseEventArgs e)
{
    var currentPos = new PointF((float)e.ClientX, (float)e.ClientY);
    DateTime currentEvent = DateTime.Now;
    TimeSpan time = currentEvent - this.lastEvent;

    if (this.trackMouse && time.TotalMilliseconds > 200)
    {
        AddSegment.Invoke(new LineSegment(this.lastPos, currentPos));
        this.lastEvent = currentEvent;
        this.lastPos = currentPos;
    }
}
```

清单 12-7  
实现鼠标跟踪

## 在白板上绘制线段

运行应用程序不会得到正确的结果。我们需要绘制这些线段。而且由于我们使用了 `<canvas>` 元素，我们需要一些 JavaScript。

在 `wwwroot` 文件夹下新建一个 `scripts` 文件夹，然后按照清单 12-8 添加一个名为 `canvas.js` 的新 JavaScript 文件。这个 JavaScript 模块导出了一个 `drawLines` 函数，该函数负责在 canvas 上绘制每个线段。

要在 canvas 上绘图，我们需要一个对 canvas 的引用，因此我们将 `ElementReference` 作为第一个参数传递，将线段作为第二个参数传递。接下来，我们调用 `getContext` 方法让 canvas 元素提供一个 2D 上下文。然后遍历每个线段，调用 `drawLine` 方法。该方法接着使用 2D 上下文来绘制线条。

```javascript
let drawLine = (context, x1, y1, x2, y2, strokeStyle) => {
    context.beginPath();
    context.moveTo(x1, y1);
    context.lineTo(x2, y2);
    context.strokeStyle = strokeStyle || "black";
    context.stroke();
    context.closePath();
}

let drawLines = (board, segments) => {
    let context = board.getContext('2d');
    for (let i = 0; i < segments.length; i += 1) {
        let segment = segments[i];
        drawLine(context, segment.start.x, segment.start.y,
            segment.end.x, segment.end.y)
    }
}

export { drawLines };
```

清单 12-8  
`canvas.js` 模块

# 在 Canvas 上绘图的 JavaScript 代码

现在我们应该在 Blazor 组件中导入这个模块。使用依赖注入获取对 `IJSRuntime` 实例的引用，如清单 12-9 所示。

```csharp
public partial class Board
{
    [Inject]
    public IJSRuntime JSRuntime { get; set; } = default!;
}
```

## 清单 12-9 使用 Inject 特性注入 JSRuntime

重写 `OnInitializedAsync` 方法，如清单 12-10 所示。这段代码应该与第 10 章中的内容类似，它将一个 JavaScript 模块加载到 `IJSObjectReference` 中。

```csharp
private IJSObjectReference? canvas = default;

protected override async Task OnInitializedAsync()
{
    this.canvas =
        await JSRuntime.InvokeAsync<IJSObjectReference>(
            "import", "./scripts/canvas.js");
    await base.OnInitializedAsync();
}
```

## 清单 12-10 导入 JavaScript 模块

JavaScript 模块应该在哪里调用？只能在 Blazor 运行时更新浏览器 DOM 之后进行，因此我们需要像第 3 章所述的那样，重写清单 12-11 中的 `OnAfterRenderAsync` 方法。还有一个问题：我们在 `OnInitializedAsync` 中加载 JavaScript 模块，由于这是一个异步方法，模块在首次调用 `OnAfterRenderAsync` 时尚未加载完毕，因此需要检查 `canvas` 字段是否已被赋值。

```csharp
protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (this.canvas is not null)
    {
        await this.canvas
            .InvokeVoidAsync("drawLines", this.board, LineSegments);
    }
}
```

## 清单 12-11 调用 drawLines JavaScript 函数

构建并运行。现在你可以像我做的图 12-2 那样创作一些抽象艺术。

![运行中的白板应用程序](img/469993_3_En_12_Fig2_HTML.jpg)

图 12-2 运行中的白板应用程序

# 在服务器上添加 SignalR Hub

当前我们的白板应用程序是单用户的。现在让我们将其改造成一个大家都可以使用 SignalR 在同一块白板上绘图的应用程序。

使用 SignalR，我们需要在服务器上创建一个 Hub（中心），Hub 中会包含一些可由客户端调用的方法。在客户端，我们将实现一些由 Hub 调用的方法。Hub 位于 SignalR 的核心，运行在服务器上。客户端会向中央 Hub 发送消息，然后 Hub 可以通知其他客户端。因此，我们需要一个 Hub。

## 实现 BoardHub 类

在服务器项目中，新建一个 `Hubs` 文件夹，然后添加清单 12-12 中的 `BoardHub` 类。此类需要派生自 `Hub` 基类（或强类型的 `Hub<T>` 类）。目前，它包含一个 `allSegments` 列表，用于存放 `Board` 的线段。

```csharp
using Microsoft.AspNetCore.SignalR;
using Microsoft.Extensions.Logging;
using System.Collections.Generic;
using System.Threading.Tasks;
using WhiteBoard.Shared;

namespace WhiteBoard.Server.Hubs
{
    public class BoardHub : Hub
    {
        private static readonly List<LineSegment> allSegments
            = new List<LineSegment>();
        private readonly ILogger logger;

        public BoardHub(ILogger<BoardHub> logger)
            => this.logger = logger;
    }
}
```

## 清单 12-12 BoardHub 类

`BoardHub` 需要两个方法：`GetAllSegments` 和 `SendSegments`。清单 12-13 中的 `GetAllSegments` 方法供新客户端调用，用于获取其他客户端已绘制的线段。那么服务器如何知道客户端是谁？`Hub` 基类有一个类型为 `IHubCallerClients` 的 `Clients` 属性。该接口包含三个属性：`All`、`Caller` 和 `Others`。`All` 属性可访问连接到 Hub 的所有客户端，`Caller` 属性返回正在调用 `BoardHub` 的客户端，`Others` 返回除调用者外的所有客户端。由于 `GetAllSegments` 方法需要将其 `allSegments` 集合返回给客户端，我们使用 `Clients.Caller` 并调用客户端的 `InitSegments` 方法。该方法还使用 `ILogger` 进行一些服务器端日志记录。

```csharp
public async Task GetAllSegments()
{
    this.logger.LogInformation(
        $"{nameof(GetAllSegments)} - {allSegments.Count}");
    await Clients.Caller.SendAsync("InitSegments", allSegments);
}
```

## 清单 12-13 BoardHub 的 GetAllSegments 方法

清单 12-14 中的 `SendSegments` 方法由客户端调用，用于通知其他客户端。此时，服务器会将客户端发送的线段添加到自己的集合中，并通过调用其他客户端的 `AddSegments` 方法来通知它们。

```csharp
public async Task SendSegments(IEnumerable<LineSegment> segments)
{
    this.logger.LogInformation(nameof(SendSegments));
    allSegments.AddRange(segments);
    await Clients.Others.SendAsync("AddSegments", segments);
}
```

## 清单 12-14 SendSegments 方法

## 配置服务器

在服务器项目中打开 `Startup.cs`，并按清单 12-15 更新 `ConfigureServices` 方法，以配置 SignalR 的依赖注入。为了尽可能减小 SignalR 消息的大小，我们还添加了响应压缩中间件。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();
    services.AddRazorPages();
    services.AddSignalR();
    services.AddResponseCompression(opts =>
    {
        opts.MimeTypes = ResponseCompressionDefaults.MimeTypes
            .Concat(new[] { "application/octet-stream" });
    });
}
```

## 清单 12-15 添加所需的 SignalR 依赖项

按照清单 12-16 更新 `Startup` 的 `Configure` 方法。响应压缩中间件应放在最前面，并且需要将我们的 `BoardHub` 添加到服务器端点。现在，`BoardHub` 可以通过 `/board` URL 接收来自客户端的消息。

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    app.UseResponseCompression();
    // ...
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapRazorPages();
        endpoints.MapControllers();
        endpoints.MapHub<BoardHub>("/board");
        endpoints.MapFallbackToFile("index.html");
    });
}
```

## 清单 12-16 添加 SignalR 中间件

# 实现 SignalR 客户端

首先，将 `Microsoft.AspNetCore.SignalR.Client` 包添加到客户端项目。我们的 `Board` 组件不需要知道我们在使用 SignalR，因此我们将 SignalR 逻辑添加到 `App` 组件中。

## 建立 SignalR Hub 连接

首先，通过依赖注入添加 `NavigationManager`，并添加一个 `HubConnection` 字段，如清单 12-17 所示。

```csharp
public partial class App
{
    [Inject]
    public NavigationManager navigationManager { get; set; } = default!;
    private HubConnection hubConnection = default!;
}
```

**清单 12-17 添加一些依赖项**

我们需要在 `OnInitializedAsync` 方法中创建 `HubConnection`，如清单 12-18 所示。首先，使用 `HubConnectionBuilder` 创建 `HubConnection`，并传入服务器 SignalR 端点的 URL。为了获取 SignalR 服务器的 URL，我们使用 `navigationManager.ToAbsoluteUri` 方法。然后定义 `AddSegments` 方法（由服务器调用），该方法只是将线段添加到 `App` 组件的线段集合中。由于此调用是异步的，我们需要调用 `StateHasChanged`，以便 `App` 组件执行变更检测并重新渲染。我们还添加了 `InitSegments` 方法，巧合的是，该方法与 `AddSegments` 方法做的是同样的事情（但将来可能会改变）。

现在 `hubConnection` 已准备就绪，我们调用 `StartAsync`，当该方法返回时，连接已建立，然后我们使用 `GetAllSegments` 方法请求服务器发送其线段（这些线段可能已被其他客户端修改）。

```csharp
protected override async Task OnInitializedAsync()
{
    this.hubConnection = new HubConnectionBuilder()
        .WithUrl(navigationManager.ToAbsoluteUri("/board"))
        .Build();

    this.hubConnection.On<List<LineSegment>>("AddSegments",
        segments =>
        {
            this.LineSegments.AddRange(segments);
            StateHasChanged();
        });

    this.hubConnection.On<List<LineSegment>>("InitSegments",
        allSegments =>
        {
            this.LineSegments.AddRange(allSegments);
            StateHasChanged();
        });

    await this.hubConnection.StartAsync();
    await this.hubConnection.SendAsync("GetAllSegments");
}
```

**清单 12-18 创建 HubConnection**

## 从客户端通知 Hub

我们的 `App` 组件应在用户添加线段时通知服务器，因此我们调用 `hubConnection` 的 `SendSegments` 方法，并传递新增的线段。这会更新所有其他客户端。按照清单 12-19 添加 `AddLineSegment` 方法。

```csharp
private async Task AddLineSegment(LineSegment segment)
{
    List<LineSegment> segments =
        new List<LineSegment>() { segment };
    await this.hubConnection.SendAsync("SendSegments", segments);
    this.LineSegments.Add(segment);
}
```

**Listing 12-19 Updated AddLineSegment Method**

## 清理中心连接

最后，我们不应忘记通知服务器我们不再对其他消息感兴趣。

首先在 `App` 组件上声明 `IAsyncDisposable` 接口，如清单 12-20 所示。

```csharp
public partial class App : IAsyncDisposable
```

**Listing 12-20 Declaring the IAsyncDisposable Interface**

在 `App` 组件中实现 `DisposeAsync` 方法，如清单 12-21 所示。这里我们在 `hubConnection` 上调用 `DisposeAsync`，这将把当前客户端从服务器的中心注销。

```csharp
public async ValueTask DisposeAsync()
{
    if (this.hubConnection is not null)
    {
        await this.hubConnection.DisposeAsync();
    }
}
```

**Listing 12-21 Implementing IAsyncDisposable**

生成并运行。在同一个 URL 上打开另一个浏览器标签页（或另一个浏览器）。在一个标签页中绘图将自动在另一个标签页中同步绘制。再打开另一个标签页或浏览器，当前绘图应如图 12-3 所示。

![../images/469993_3_En_12_Chapter/469993_3_En_12_Fig3_HTML.jpg](img/469993_3_En_12_Fig3_HTML.jpg)

图 12-3  
运行中的白板应用程序

### 小结

本章我们了解了使用 `SignalR` 构建实时应用程序的方法。哪些地方在用 `SignalR`？首先，`Blazor Server` 使用 `SignalR` 建立服务器与浏览器之间的双向通信。微软 Azure 也使用 `SignalR`。还有许多公司也在使用。任何时候你需要实时通信，`SignalR` 都是不二之选。我们可以将 `SignalR` 集成到 `PizzaPlace` 应用程序中，在客户的披萨进入烤箱、放入披萨盒、以及预计送达时间时通知他们。他们甚至可以看到送餐路上的实时交通状况！  
首先在服务器添加一个 `Hub`，然后让客户端通过 `HubConnection` 连接到该中心。一旦连接建立，客户端和服务器就可以相互发送消息。本章只是触及了 `SignalR` 能力的表面，但正如所见，使用 `SignalR` 非常容易！

# 13. 使用 gRPC 实现高效通信

对于需要交换大量数据的 Blazor WebAssembly 应用程序，使用 REST 可能会产生通信开销。而使用 `gRPC` 可以采用更高效的方式与后端交换数据。

## 什么是 gRPC？

在 SOAP 和 REST 之前，开发者使用 *远程过程调用*（`RPC`）来调用另一个进程中的方法。我们已经看到如何在两个应用程序之间通过 REST API 进行通信，但 JSON 的序列化与反序列化会带来一些开销。这主要是为了使消息对人类可读。如果通信只在应用程序之间进行，并且不需要人类可读的形式，我们可以使用 `gRPC`。由于序列化后的数据不必对人类可读，因此可以更紧凑、更高效，从而性能更佳。

## RPC 的优缺点

使用 `RPC`，你可以像调用普通方法一样，使用相同的语法，在另一个进程中公开一个方法并调用它。在底层，客户端方法将方法调用本身及其参数序列化，并发送到另一个进程（例如通过网络栈）。另一个进程随后调用实际的服务器方法，并将返回值通过网络传回，然后客户端方法反序列化返回值并返回。使用 `RPC` 时，客户端的开发者看不出普通方法调用与远程调用之间的区别。这当然非常方便，但也是有代价的。想象一下你直接与某个人交谈，或者你不得不通过传真机（还记得吗？）或传统邮件与某人通信。直接与人交谈允许使用 **聊天式接口**，交换简短的消息，比如“你好吗？”和“挺好的，你呢？”，而通过邮件或传真发送信件则需要使用 **大块式接口**，你会一次性写下所有内容，因为你知道回复要等很久。问问你的父母就知道了 ![../images/469993_3_En_13_Chapter/469993_3_En_13_Figa_HTML.gif](img/469993_3_En_13_Figa_HTML.gif)。  
`RPC` 的理想是你无法察觉其中的差别。但通过网络进行调用对于计算机而言，效率上等同于我们使用传真机或邮件。因此设计 `RPC` 调用需要一些思考，并且应当使用大块式接口。

## 理解 gRPC

什么是 `gRPC`？这个框架为我们提供了一种现代化且高效的通信方式，遵循 `RPC` 的相同原则。它适用于多种语言，如 C#、Java、JavaScript、Go、Swift、C++、Python、Node.js 等。通过使用在 `.proto` 文件中描述的 *接口定义语言*（`IDL`），它提供了不同语言之间的互操作性。这些文件随后用于生成服务器和客户端所需的代码。使用 `gRPC` 性能极高且非常轻量。一次 `gRPC` 调用比等效的 REST 调用快多达八倍。由于它使用二进制序列化，消息体积比 JSON 小 60% 到 80%。有些人可能熟悉 *Windows Communication Foundation*（`WCF`）。在这种情况下，可以把 `gRPC` 看作 `WCF` 中使用 `NetTcpBinding` 的等效方案。

## Protocol Buffers

`gRPC` 框架使用一种由 Google 创建的开源技术，称为 *Protocol Buffers*。通过 Protocol Buffers，我们使用基于文本的 `.proto` 文件指定的 `IDL`，以便与其他语言通信。利用这个 `IDL`，你可以创建服务契约，每个契约包含一个或多个 `RPC` 方法，每个方法接受一个请求消息和一个响应消息。

## 使用 Proto 文件描述网络交换

让我们将一个当前使用 REST 的现有应用程序改为使用 `gRPC`。本书附带的源代码中包含一个名为 `BlazorWithgRPC.Starter` 的初学者解决方案。打开此解决方案。你可以运行它（如果愿意），但为了保持简单和熟悉，它使用了前面相同的组件。在这里，`FetchData` 组件使用 `WeatherService` 通过 REST 请求 `WeatherForecast` 实例列表。现在我们将使其使用 `gRPC`。  
现在让我们在服务器和客户端之间描述契约。由于我们使用的是 Blazor，我们可以使用 Shared 项目为两者生成代码。

## 安装 gRPC 工具

使用 `gRPC` 的第一步是向 Shared 项目添加几个包（请使用每个包的最新稳定版）：

*   `Google.Protobuf`
*   `Grpc.Net.Client`
*   `Grpc.Net.Client.Web`
*   `Grpc.Tools`

现在添加一个名为 `WeatherForecast.proto` 的新文本文件。如果你使用 Visual Studio，应将生成操作设置为 Protobuf compiler，如图 13-1 所示。

![../images/469993_3_En_13_Chapter/469993_3_En_13_Fig1_HTML.jpg](img/469993_3_En_13_Fig1_HTML.jpg)

图 13-1  
Proto 文件设置

当你使用其他工具（如 Visual Studio Code）时，可以直接在项目文件中设置生成操作，如代码清单 13-1 所示。

```xml
<PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>all</Nullable>
</PropertyGroup>
<ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly" Version="6.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly.DevServer" Version="6.0.0" PrivateAssets="all" />
    <PackageReference Include="Google.Protobuf" Version="3.21.9" />
    <PackageReference Include="Grpc.Net.Client" Version="2.50.0" />
    <PackageReference Include="Grpc.Net.Client.Web" Version="2.50.0" />
    <PackageReference Include="Grpc.Tools" Version="2.50.0">
        <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
        <PrivateAssets>all</PrivateAssets>
    </PackageReference>
</ItemGroup>
<ItemGroup>
    <Protobuf Include="Protos\WeatherForecast.proto" GrpcServices="Both" />
</ItemGroup>
```

代码清单 13-1  
在项目文件中设置生成操作

生成时，`.proto` 文件会为服务协定生成 C# 代码。

### 添加服务协定

更新 `.proto` 文件，如代码清单 13-2 所示。首先，我们选择语法为 `proto3`。然后告诉它生成的代码要使用哪个 C# 命名空间。

```protobuf
syntax = "proto3";

option csharp_namespace = "BlazorWithgRPC.Shared.Protos";
```

代码清单 13-2  
初始 Proto 文件

那么服务协定应该是什么样子？一个服务协定至少包含一个方法、一个必需的请求消息和一个必需的响应消息。声明协定时，应首先关注消息，所以让我们考虑请求消息。`getForecasts` 方法没有任何参数，但我们仍然需要声明一个零字段的请求消息，如代码清单 13-3 所示。如果以后决定需要额外参数，可以轻松地将其添加到该消息中。

```protobuf
message getForecastsRequest {
}
```

代码清单 13-3  
声明请求消息

响应消息包含数据：一组 `weatherForecast` 实例。首先，我们声明 `weatherForecast` 消息，如代码清单 13-4 所示。该消息包含四个字段：使用 `google.protobuf.Timestamp` 类型（类似于 `DateTime`）的 `date`、使用 `int32` 类型的 `temperatureC`、`string` 类型的 `summary`，以及最后 `bytes` 类型的 `image`，表示一个 `byte` 集合。如您所见，proto `IDL` 中使用的类型与 .NET 类型大致匹配（但也存在到其他语言如 Java 的映射）。

```protobuf
message weatherForecast {
    google.protobuf.Timestamp date = 1;
    int32 temperatureC = 2;
    string summary = 3;
    bytes image = 4;
}
```

代码清单 13-4  
`WeatherForecast` 消息 `IDL`

要使用 `google.protobuf.Timestamp` 类型，我们需要按代码清单 13-5 所示导入它。

```protobuf
import "google/protobuf/timestamp.proto";
```

代码清单 13-5  
使用 `Timestamp` 类型

## 在服务器上实现gRPC

准备好 Shared 项目后，我们可以实现 gRPC 服务的服务器端。首先，将以下包添加到 `BlazorWithgRPC.Server` 项目中（每个包都使用最新的稳定版本）：

*   `Grpc.AspNetCore`
*   `Grpc.AspNetCore.Web`

### 实现服务

在 `Services` 文件夹中，添加一个新的 `WeatherForecastProtoService` 类，如代码清单 13-9 所示，该类继承自生成的 `protoWeatherForecasts.protoWeatherForecastsBase` 类。

```csharp
using BlazorWithgRPC.Shared.Protos;

namespace BlazorWithgRPC.Server.Services
{
    public class WeatherForecastProtoService
        : protoWeatherForecasts.protoWeatherForecastsBase
    {
    }
}
```

代码清单 13-9 `WeatherForecastProtoService` 类

我们的服务需要通过依赖注入获得 `ImageService`，因此添加一个构造函数，如代码清单 13-10 所示。我们还需要一些 `Summaries`。

```csharp
public class WeatherForecastProtoService
    : protoWeatherForecasts.protoWeatherForecastsBase
{
    private static readonly string[] Summaries = new[]
    {
        "Freezing", "Cool", "Warm", "Hot", "Sweltering", "Scorching"
    };

    private readonly ImageService imageService;

    public WeatherForecastProtoService(ImageService imageService)
        => this.imageService = imageService;
```

代码清单 13-10 添加依赖项

我们还需要实现服务；这是通过重写基类中的 `getForecasts` 方法完成的，如代码清单 13-11 所示。此实现将生成一些随机预测数据。

```csharp
public override Task getForecasts(
    getForecastsRequest request, ServerCallContext context)
{
    IEnumerable? forecasts =
        Enumerable.Range(1, 5).Select(index => new weatherForecast
        {
            Date = Timestamp.FromDateTime(
                DateTime.UtcNow.AddDays(index)),
            TemperatureC = Random.Shared.Next(-20, 55),
            Summary = Summaries[Random.Shared.Next(Summaries.Length)],
            Image = ByteString.CopyFrom(this.imageService.RandomImage())
        });

    var response = new getForecastsResponse();
    response.Forecasts.AddRange(forecasts);
    return Task.FromResult(response);
}
```

代码清单 13-11 实现 `getForecasts` 服务方法

如代码清单 13-4 所示，每个字段还有一个唯一编号，用于在序列化和反序列化时标识字段。在 JSON 和 REST 中，每个字段通过其名称标识；而在 Protobuf 中，使用唯一编号，这可以实现更快、更紧凑的序列化。

代码清单 13-6 中的 `getForecastResponse` 消息通过使用 `repeated` 关键字声明为 `weatherForecast` 实例的列表。在 C# 中，这将生成一个 `Google.Protobuf.Collections.RepeatedField<T>` 类型，它实现了 `IList<T>`。

```protobuf
message getForecastsResponse {
    repeated weatherForecast forecasts = 1;
}
```

代码清单 13-6 `getForecastResponse` 消息

现在我们有了请求和响应消息，就可以创建服务协定了，如代码清单 13-7 所示。这里，我们定义了一个包含单个 `getForecasts` 方法的 `protoWeatherForecasts` 服务。当然，您也可以在此添加多个 RPC 方法。

```protobuf
service protoWeatherForecasts {
    rpc getForecasts(getForecastsRequest) returns (getForecastsResponse);
}
```

代码清单 13-7 服务协定

代码清单 13-8 包含了完整的 `.proto` 文件，以便您检查每条语句的顺序。

```protobuf
syntax = "proto3";
option csharp_namespace = "BlazorWithgRPC.Shared.Protos";
import "google/protobuf/timestamp.proto";

service protoWeatherForecasts {
    rpc getForecasts(getForecastsRequest) returns (getForecastsResponse);
}

message getForecastsRequest {
}

message getForecastsResponse {
    repeated weatherForecast forecasts = 1;
}

message weatherForecast {
    google.protobuf.Timestamp date = 1;
    int32 temperatureC = 2;
    string summary = 3;
    bytes image = 4;
}
```

代码清单 13-8 完整的 Proto 文件

生成 Shared 项目；这应该能顺利编译。如果感兴趣，可以查看 `obj/Debug/net6.0` 文件夹中生成的 C# 代码。在 `WeatherForecastGrpc.cs` 文件中查找 `protoWeatherForecastsBase` 和 `protoWeatherForecastsClient` 类。

关于此实现有几点说明。Protobuf 使用 `Timestamp` 类型，因此我们需要使用 `FromDateTime` 方法将 `DateTime` 转换过去。`Timestamp` 类型是通过 `Google.Protobuf.WellKnownTypes` 命名空间（来自 `Google.Protobuf` NuGet 包）提供的。`Image` 属性的类型是 `ByteString`，我们可以使用 `ByteString.CopyFrom` 方法从 `byte[]` 转换。基类的 `getForecasts` 方法是异步的，因此我们需要使用 `Task.FromResult` 方法将结果作为 `Task` 返回。在实际应用中，该服务会从数据库读取数据，因此该方法采用异步方式是完全合理的。

## 添加 gRPC 支持

实现服务后，剩下的就是为服务器添加 gRPC 支持。首先配置依赖注入，如代码清单 13-12 所示。

## 在 Blazor 中构建 gRPC 客户端

现在我们可以为客户端项目添加 gRPC 支持。首先，需要安装以下包（每个包请使用最新的稳定版本）：

*   `Google.Protobuf`
*   `Grpc.Net.Client`
*   `Grpc.Net.Client.Web`
*   `Grpc.Tools`

### 创建 ForecastGrpcService 类

现在，在 `Services` 文件夹中添加一个名为 `ForecastGrpcService` 的新类，如代码清单 13-14 所示。要使用 gRPC，我们首先需要一个 `GrpcChannel`，通过依赖注入来获取。在 `getForecasts` 方法内部，我们创建 gRPC 客户端 `protoWeatherForecastsClient`（由 `.proto` 文件生成），并将 `GrpcChannel` 实例传递给它。然后创建请求消息并调用 `getForecastsAsync` 方法。该方法返回一个 `getForecastsResponse` 实例，其中包含一个 `RepeatedField<weatherForecast>`。现在我们需要使用 LINQ 的 `Select` 方法将这些对象转换为 `FetchData` 组件使用的常规 `WeatherForecast` 实例。

```csharp
using BlazorWithgRPC.Shared;
using BlazorWithgRPC.Shared.Protos;
using Grpc.Net.Client;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace BlazorWithgRPC.Client.Services
{
    public class ForecastGrpcService
    {
        private readonly GrpcChannel grpcChannel;

        public ForecastGrpcService(GrpcChannel grpcChannel)
            => this.grpcChannel = grpcChannel;

        public async Task?> GetForecasts()
        {
            var client =
                new protoWeatherForecasts
                .protoWeatherForecastsClient(this.grpcChannel);

            var request = new getForecastsRequest();
            getForecastsResponse? response =
                await client.getForecastsAsync(request);

            return response.Forecasts.Select(f =>
                new WeatherForecast
                {
                    Date = f.Date.ToDateTime(),
                    TemperatureC = f.TemperatureC,
                    Summary = f.Summary,
                    Image = f.Image.ToByteArray()
                });
        }
    }
}
```

代码清单 13-14
`ForecastGrpcService` 类

### 在客户端启用 gRPC

现在我们需要为 `GrpcChannel` 实例配置依赖注入。该实例需要服务器的 URL 来进行通信，我们将把这个 URL 放在配置文件中。在客户端项目的 `wwwroot` 文件夹中添加一个新的 `appsettings.json` 文件，并按代码清单 13-15 完成配置。

```json
{
    "gRPC": {
        "weatherServices": "https://localhost:5001"
    }
}
```

代码清单 13-15
`GrpcChannel` 配置

现在，我们可以读取配置，并指示依赖注入如何创建有效的 `GrpcChannel`，如代码清单 13-16 所示。首先，添加一个作用域内的 `ForecastGrpcService`。然后，使用 lambda 函数添加一个作用域内的 `GrpcChannel`，该 lambda 函数读取配置并使用 `ForAddress` 方法创建 `GrpcChannel`。由于我们使用了 gRPC Web，需要告诉 `GrpcChannel` 使用 `GrpcWebHandler`。

```csharp
builder.Services.AddScoped();
builder.Services
    .AddScoped(services =>
    {
        IConfiguration config =
            services.GetRequiredService();
        string backEndUrl = config["gRPC:weatherServices"];
        var httpHandler =
            new GrpcWebHandler(GrpcWebMode.GrpcWebText,
                new HttpClientHandler());
        return GrpcChannel.ForAddress(backEndUrl,
            new GrpcChannelOptions { HttpHandler = httpHandler });
    });
```

代码清单 13-16
配置依赖注入

### 更新 FetchData 组件

在尝试运行之前还有一件事。按代码清单 13-17 更新 `FetchData` 组件，使其使用 `ForecastGrpcService`。

```razor
@page "/fetchdata"
@inject ForecastGrpcService forecastService
```

代码清单 13-17
更新 `FetchData` 组件

生成并运行。选择“Fetch data”链接。您应该会看到如图 13-2 所示的天气预报。

![../images/469993_3_En_13_Chapter/469993_3_En_13_Fig2_HTML.png](img/469993_3_En_13_Fig2_HTML.png)

图 13-2
显示天气预报

## REST 与 gRPC 对比

让我们看看 REST 与 gRPC 相比如何。首先尝试 REST，因此请按代码清单 13-18 恢复 `FetchData` 组件中的 `WeatherService`。

```razor
@page "/fetchdata"
@inject ForecastService forecastService
```

代码清单 13-18
更新 `FetchData` 组件

在服务器项目中，按代码清单 13-19 更新 `WeatherForecastController`，使其返回 250 行数据而不是 5 行。

```csharp
[HttpGet]
public IEnumerable Get()
    => Enumerable.Range(1, 250)
        .Select(index => new WeatherForecast
        {
```

# 13. 在文本编码下使用 gRPC

```csharp
Date = DateTime.Now.AddDays(index),
TemperatureC = Random.Shared.Next(-20, 55),
Summary = Summaries[Random.Shared.Next(Summaries.Length)],
Image = this.imageService.RandomImage()
})
.ToArray();
```

代码清单 13-19
返回 250 条天气预报数据

运行应用程序，并打开浏览器的开发者工具，切换到“网络”选项卡。然后选择“Fetch data”链接。这将发起 REST 调用，网络选项卡应显示发送的数据量及所花费的时间。图 13-3 显示了我得到的结果。

![图 13-3](img/469993_3_En_13_Fig3_HTML.jpg)

图 13-3
使用 REST 调用

您可以点击请求行查看序列化后的数据是什么样子，例如图 13-4 所示。

![图 13-4](img/469993_3_En_13_Fig4_HTML.png)

图 13-4
使用 JSON 的 REST

恢复代码清单 13-17，并按代码清单 13-20 更新 `WeatherForecastProtoService`，使其也返回 250 行数据。

```csharp
public override Task getForecasts(
    getForecastsRequest request, ServerCallContext context)
{
    IEnumerable? forecasts =
        Enumerable.Range(1, 250)
        .Select(index => new weatherForecast
        {
            Date = Timestamp.FromDateTime(
                DateTime.UtcNow.AddDays(index)),
            TemperatureC = Random.Shared.Next(-20, 55),
            Summary = Summaries[Random.Shared.Next(Summaries.Length)],
            Image = ByteString.CopyFrom(this.imageService.RandomImage())
        });

    var response = new getForecastsResponse();
    response.Forecasts.AddRange(forecasts);
    return Task.FromResult(response);
}
```

代码清单 13-20
使用 gRPC 返回 250 行数据

再次运行，并在访问“Fetch data”链接时使用浏览器的调试器捕获网络流量。图 13-5 显示了我得到的结果。

![图 13-5](img/469993_3_En_13_Fig5_HTML.jpg)

并非预期结果。速度反而更慢了！？为什么？我们来看一下 `getForecasts` 请求的响应，如图 13-6 所示。这明显没有使用二进制编码。

![图 13-6](img/469993_3_En_13_Fig6_HTML.jpg)

好了，是时候修复这个问题了。我们需要使用带有二进制编码的 gRPC Web。修改客户端程序，使用 `GrpcWebMode.GrpcWeb`，如代码清单 13-21 所示。

```csharp
builder.Services
    .AddSingleton(services =>
    {
        IConfiguration config =
            services.GetRequiredService<IConfiguration>();
        string backEndUrl = config["gRPC:weatherServices"];
        var httpHandler =
            new GrpcWebHandler(GrpcWebMode.GrpcWeb,
                new HttpClientHandler());
        return GrpcChannel.ForAddress(backEndUrl,
            new GrpcChannelOptions
            {
                HttpHandler = httpHandler,
                MaxReceiveMessageSize = null
            });
    });
```

代码清单 13-21
使用二进制编码

再次运行应用程序。现在我们可以看到网络流量大小和时间显著减少，如图 13-7 所示。与图 13-3 对比一下。

![图 13-7](img/469993_3_En_13_Fig7_HTML.jpg)

我们还可以看到，我们正在使用二进制编码，如图 13-8 所示。

![图 13-8](img/469993_3_En_13_Fig8_HTML.jpg)

## 小结

本章我们探讨了在 Blazor 中使用 gRPC。首先讨论了 RPC 的含义，以及 gRPC 是 RPC 的一种现代实现。然后我们使用 `.proto` 文件创建了服务契约，并为消息和服务契约生成了代码。服务端的实现很简单，因为我们可以从生成的服务器基类派生并重写服务契约方法。客户端方面，我们同样使用生成的代码来调用服务器；只需提供配置好的 `GrpcChannel` 即可。接着我们验证了性能是否确实更好，并改用二进制编码，从而获得了预期的性能提升。

# 14. 在 Blazor 应用中支持多语言

Web 是一个广阔的世界。因此，你的 Blazor 应用可能会被使用不同语言的人访问。我住在比利时，那里的人说荷兰语、法语和德语，即使你所在的国家只有一种官方语言，Web 上也没有国界。所以，如果你想扩大应用的覆盖面并更具包容性，就应该考虑支持多语言。那么该怎么做呢？

## 理解国际化、全球化与本地化

首先明确几个定义。*国际化*（Internationalization）是指让应用程序支持多种语言的过程。这意味着修改你的应用程序以支持不同的语言，同时还要考虑小数点、日期格式等事项。当用户输入数字和日期时，你需要提供特殊支持，例如给用户一个日期选择器。国际化常被缩写为 *I18n*。预计国际化需要投入一定的时间和精力，实际上最好尽早实现。

完成应用的国际化之后，就可以开始本地化了。*本地化*（Localization）是指让应用程序支持特定语言或区域的过程（可能重复多次）。本地化常被缩写为 *L10n*。语言与*区域*（locale）的区别在于某种语言被使用的国家。例如，法国法语中人们用 “petit déjeuner” 表示早餐，而在比利时法语中则使用 “déjeuner”。你必须考虑到这一点，因为有些词的含义完全不同。说荷兰语的人可能明白我在说什么！

*全球化*（Globalization），缩写为 *g11n*，是国际化和本地化的结合。

> **注意**
> 如果你有 ASP.NET Core 中全球化的经验，你会发现其概念和实现非常相似。

### 表示用户的区域

在 .NET 程序中，用户的区域存储在 `CultureInfo` 类的实例中。你可以通过在构造函数中传入区域字符串来创建 `CultureInfo` 实例。区域字符串使用两个小写字母表示语言，一个连字符，再加两个/三个大写字母表示国家/地区。例如，美国英语使用 `"en-US"`，而加拿大英语使用 `"en-CA"`。你也可以只传入两个字符的语言字符串来创建 `CultureInfo` 实例。`CultureInfo` 具有多种功能；例如，你可以询问在当前区域中 “Monday” 的含义，或者小数点分隔符是什么。

创建一个名为 `UserLocales` 的控制台应用程序，并完成代码清单 14-1 所示的代码。这里我们创建了两个 `CultureInfo` 实例，一个用于美国英语，一个用于比利时荷兰语（你可以根据自己的区域进行修改）。然后我们打印出 “Monday” 的本地化名称以及小数点分隔符。

```csharp
using System;
using System.Globalization;

namespace UserLocales
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            var enUS = new CultureInfo("en-US");
            Console.WriteLine(enUS.DateTimeFormat
```

# 使用 `CultureInfo`

```csharp
Console.WriteLine(enUS.DateTimeFormat
    .GetDayName(DayOfWeek.Monday));

Console.WriteLine(enUS.NumberFormat
    .NumberDecimalSeparator);

var nlBE = new CultureInfo("nl-BE");

Console.WriteLine(nlBE.DateTimeFormat
    .GetDayName(DayOfWeek.Monday));

Console.WriteLine(nlBE.NumberFormat
    .NumberDecimalSeparator);
```

代码清单 14-1：使用 `CultureInfo`

程序的输出大致如下。它打印出 `"Monday"` 作为英文 Monday 的名称，以及 `"."` 作为小数点分隔符。对于比利时荷兰语，它打印出 `"maandag"` 和 `","` 作为小数点分隔符。

```
Monday
.
maandag
,
```

某些 .NET 方法允许你传入 `CultureInfo`，尤其是 `DateTime` 类的 `ToString` 方法。在 `UserLocales` 应用程序末尾添加代码清单 14-2 中的代码。这将使用比利时荷兰语打印出今天的日期。

```csharp
Console.WriteLine(DateTime.Now.ToString("D", nlBE));
```

代码清单 14-2：打印本地化日期

很多人喜欢使用 C# 的字符串插值。如果你希望插值使用特定的区域，需要将 `CultureInfo.CurrentCulture` 设置为相应的 `CultureInfo`，如代码清单 14-3 所示。

```csharp
CultureInfo.CurrentCulture = nlBE;
Console.WriteLine($"{DateTime.Now:D}");
```

代码清单 14-3：使用带区域的字符串插值

## `CurrentCulture` 与 `CurrentUICulture` 对比

```csharp
CultureInfo.CurrentCulture = nlBE;
Console.WriteLine($"{DateTime.Now:D}");
```

列表 14-3：使用带有另一个 `CultureInfo` 的字符串插值

```
zaterdag 17 juli 2021
```

这将再次以本地化字符串的形式打印出今天的日期：

你可以显式设置当前的 `CultureInfo`，但也可以让 Blazor 应用自动检测用户的语言，我们稍后会看到。

## `CurrentCulture` 与 `CurrentUICulture` 对比

你会看到 `CultureInfo` 类有两个静态属性 `CurrentCulture` 和 `CurrentUICulture`，用于表示当前的 `CultureInfo`。这两者有什么区别？正如我们在列表 14-3 中看到的，`CurrentCulture` 属性用作格式化值的默认设置。而运行时则使用 `CurrentUICulture` 从资源文件中查找值，我们将在讨论本地化时深入探讨。大多数情况下，你会将这两个属性设置为相同的 `CultureInfo`。但当你希望以与 UI 不同的语言显示数字和日期时，可以将它们设置为不同的区域性。

## 启用多语言

对 Blazor 应用进行国际化在 Blazor WebAssembly 和 Blazor Server 上有所不同。幸运的是，大多数概念是相同的，因此我们将从 Blazor Server 开始，然后通过对 PizzaPlace 应用进行国际化来继续讲解 Blazor WebAssembly。

### 使用请求本地化

新建一个 Blazor Server 应用并将其命名为 `L10nBlazorServer`。

打开 `appsettings.json` 并添加“Cultures”配置，如列表 14-4 所示。这些是我们的应用将要支持的语言。当然，你可以选择在应用中硬编码支持的语言，但我更喜欢将支持的语言放入配置中的灵活性。我在这个配置中放入了一系列区域性（其中一些与区域无关），因为某些浏览器不允许我为特定语言设置区域，荷兰语就是其中之一。你可以随意将这些区域性替换为你自己的，如果你不懂荷兰语或法语，这样会更有意义。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "Cultures": {
    "en-US": "English",
    "nl-BE": "Nederlands (BE)",
    "nl": "Nederlands",
    "fr-BE": "Français (BE)",
    "fr": "Francais"
  }
}
```

列表 14-4：配置支持的语言

在项目中（`Pages` 文件夹旁边）添加一个名为 `Globalization` 的新文件夹，然后从列表 14-5 中将 `ConfigurationExtensions` 类添加到该文件夹中。这个类包含一个名为 `GetCulturesSection` 的扩展方法，它会通过创建一个 `Dictionary<string,string>` 来隐藏配置的具体形态。

```csharp
using Microsoft.Extensions.Configuration;
using System.Collections.Generic;
using System.Linq;

namespace L10nBlazorServer.Globalization
{
    public static class ConfigurationExtensions
    {
        public static Dictionary<string,string> GetCulturesSection(this IConfiguration configuration)
            => configuration.GetSection("Cultures")
                .GetChildren()
                .ToDictionary(k => k.Key, v => v.Value);
    }
}
```

列表 14-5：`ConfigurationExtensions` 类

我们将在 `Startup` 类中使用此方法来获取配置并将其转换为 `RequestLocalizationOptions`。我们需要此方法来配置请求本地化中间件，该中间件会设置当前区域性。将列表 14-6 中的新方法 `GetLocalizationOptions` 添加到 `Startup` 类中。在这里，我们做了几件事：需要设置支持的区域性，还需要设置当有人使用不受支持的区域性访问时所有内容将默认使用的区域性。

```csharp
private RequestLocalizationOptions GetLocalizationOptions()
{
    // This site gets the list of supported languages
    // from configuration. Open appsettings.json to add more...
    Dictionary<string,string> cultures = Configuration.GetCulturesSection();
    string[] supportedCultures = cultures.Keys.ToArray();
    RequestLocalizationOptions localizationOptions = new RequestLocalizationOptions()
        .SetDefaultCulture(supportedCultures[0])
        .AddSupportedCultures(supportedCultures)
        .AddSupportedUICultures(supportedCultures);
    localizationOptions.RequestCultureProviders.Clear();
    localizationOptions.RequestCultureProviders.Add(new AcceptLanguageHeaderRequestCultureProvider());
```

# 配置请求本地化

```csharp
return localizationOptions;
}
```

列表 14-6：检索`RequestLocalizationOptions`

我们的 Blazor Server 应用如何确定用户使用哪种语言？我们可以询问用户首次使用时的偏好语言，使用 cookie，使用查询字符串，或者使用 IP 地址来判断用户从哪个国家访问我们的站点。依我拙见，有一个更好的选择。大多数人使用的是本地化版本的 Windows。我无法想象我的父母使用英文版 Windows；不，他们使用的是荷兰语版 Windows。浏览器也是如此。浏览器实际上通过`Accept-Language`头将浏览器的语言发送给服务器。例如，当我启动 Blazor Server 应用并且浏览器打开页面时，我可以使用浏览器的调试器查看这个头，在我机器上显示为：

```
accept-language: en-US,en;q=0.9,nl-BE;q=0.8,nl;q=0.7,fr-BE;q=0.6,fr;q=0.5
```

我偏好英语（我是一名开发者），并且因为我是比利时人，我将浏览器配置为也支持荷兰语和法语，所以这个头按偏好顺序列出了这些区域设置。这意味着我们可以简单地查看这个头来确定用户的偏好语言。而在.NET 中，正好有一个请求本地化中间件来完成这个任务！

为了选择`Accept-Language`头进行本地化，我们需要配置`RequestCultureProviders`。初始时会配置三个提供程序：一个使用 URL 中的查询字符串，一个使用 cookie，一个使用`Accept-Language`头。如列表 14-6 末尾所示，既然我们只想使用最后一个，我们清空提供程序列表并添加所需的`AcceptLanguageHeaderRequestCultureProvider`提供程序。

打开`Startup`类，并通过添加`services.AddLocalization`方法调用来更新`ConfigureServices`方法，如列表 14-7 所示。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddRazorPages();
    services.AddServerSideBlazor();
    services.AddSingleton<WeatherForecastService>();
    services.AddLocalization();
}
```

列表 14-7：启用请求本地化

现在，通过像列表 14-8 那样在`Configure`方法中调用`UseRequestLocalization`方法，将请求本地化中间件添加到 ASP.NET 管道中。此方法需要一个`RequestLocalizationOptions`实例，我们从配置中获取该实例（其中包含支持的区域性列表）。

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    else
    {
        app.UseExceptionHandler("/Error");
        app.UseHsts();
    }

    app.UseHttpsRedirection();
    app.UseStaticFiles();

    // This middleware uses a couple of approaches to determine
    // the language used. More in documentation.
    app.UseRequestLocalization(GetLocalizationOptions());

    app.UseRouting();

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapBlazorHub();
        endpoints.MapFallbackToPage("/_Host");
    });
}
```

列表 14-8：启用请求本地化中间件

是时候看看这些是否都起作用了。打开`Index.razor`页面并按照列表 14-9 所示更新它，以显示当前区域性。

```razor
@page "/"

你好，世界！

欢迎使用你的新应用。

当前区域性：@CultureInfo.CurrentCulture.Name
```

**清单 14-9**
显示当前区域性

运行这段代码应显示当前的区域性，如图 14-1 所示。当然，根据你浏览器的设置，区域性可能有所不同。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig1_HTML.jpg](img/469993_3_En_14_Fig1_HTML.jpg)

**图 14-1**
测试请求本地化

当我想要测试应用程序的本地化时，我会在浏览器中更改 `Accept-Language` 标头。我想向你展示如何使用 Edge 进行此操作；Chrome 和 Firefox 等其他浏览器也有类似的设置。

打开设置并搜索“语言”选项卡。你可以通过单击“添加语言”按钮来添加其他语言，也可以使用省略号 (…) 按钮对语言进行重新排序，如图 14-2 所示。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig2_HTML.jpg](img/469993_3_En_14_Fig2_HTML.jpg)

**图 14-2**
在 Edge 中更改首选语言

## 国际化你的应用程序

现在我们已经设置了正确的 `CultureInfo`，就可以开始对应用程序进行国际化了。你应该逐一检查每个 Blazor 组件，确定哪些输出可能因语言而异，这包括字符串、数字和日期。通常，当你使用 `CurrentCulture` 的字符串插值等 API 时，数字和日期会自动正确格式化。但字符串呢？在这种情况下，我们需要将这些字符串替换为对 `IStringLocalizer<T>` 接口的 `GetString` 方法的调用。

首先，将 `Microsoft.Extensions.Localization` 命名空间添加到你的 `_Imports.razor` 文件中，如清单 14-10 所示。

```razor
@using System.Net.Http
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Components.Authorization
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.JSInterop
@using L10nBlazorServer
@using L10nBlazorServer.Shared
@using System.Globalization
@using Microsoft.Extensions.Localization
```

**清单 14-10**
启用 `Microsoft.Extensions.Localization` 命名空间

现在更新 `Index.razor` 文件，如清单 14-11 所示。如你所见，我们使用依赖注入获取 `IStringLocalizer<Index>` 接口的实例，然后调用 `localizer.GetString` 方法，传入要本地化的字符串。你也可以使用该接口的索引器属性来代替 `GetString`。两者工作方式相同，选择哪种取决于个人喜好。

```razor
@page "/"
@inject IStringLocalizer localizer

@localizer.GetString("你好，世界！")
@localizer["欢迎使用你的新应用。"]
@localizer["当前区域性："] @CultureInfo.CurrentCulture.Name

圆周率 π = @Math.PI
@localizer["今天的日期是"] @DateTime.Now.ToLongDateString()
```

**清单 14-11**
使用 `IStringLocalizer` 接口

`IStringLocalizer<T>` 接口允许你在不进行任何翻译工作的情况下对应用程序进行国际化。嘿，你还在忙着开发功能，所以投入精力做翻译还为时过早。当没有可用翻译时，该接口会直接返回作为参数传入的字符串！

运行应用程序将呈现如图 14-3 所示的效果。同样，这可能会根据你使用的区域性而有所不同。圆周率 π 和今天的日期都根据 `CultureInfo.CurrentCulture` 进行渲染，而返回的字符串正是我们传递给本地化器的原始字符串，因为我们尚未对这些字符串进行本地化。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig3_HTML.jpg](img/469993_3_En_14_Fig3_HTML.jpg)

图 14-3 使用 `nl-BE` 区域性的 Index 组件

## 本地化您的应用

`IStringLocalizer<T>` 接口会通过搜索组件的资源来尝试查找每个字符串的本地化版本。资源存储在 `.resx` 文件中，如果您曾本地化过其他应用程序，那么您会感到熟悉，因为 Blazor 使用了与 .NET 相同的机制。

## 添加第一个资源文件

右键单击 `Pages` 文件夹，选择“添加”➤“新建项…”。如图 14-4 所示，搜索“资源文件”项。输入 `Index.nl-BE.resx` 作为名称（您可能需要将 `nl-BE` 替换为您自己的区域设置），然后点击“添加”。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig4_HTML.jpg](img/469993_3_En_14_Fig4_HTML.jpg)

图 14-4 添加新资源

这将打开资源编辑器。现在，将本地化工具中的每个字符串作为键复制，并根据区域设置进行翻译，如图 14-5 所示。注释用于向翻译人员提供更多含义（在实际工作中，翻译人员可能不是您）。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig5_HTML.jpg](img/469993_3_En_14_Fig5_HTML.jpg)

图 14-5 `nl-BE` 的本地化资源

**提示**

现代 Windows 允许您复制一系列字符串，并将其放入剪贴板环中。然后，您可以使用 Windows 键 + V（而不是 Ctrl + V）从该剪贴板环中粘贴项目。

运行应用程序（即使这不起作用也请继续，后面还有更多内容），现在应该呈现为图 14-6 所示。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig6_HTML.jpg](img/469993_3_En_14_Fig6_HTML.jpg)

图 14-6 本地化后的 Index 页面

## 本地化 SurveyPrompt

为什么图 14-6 中的调查仍然包含英文？因为那当然是另一个组件！您也应该对该组件进行国际化，然后再本地化！然而，`SurveyPrompt` 带来了一些挑战：它使用了几个字符串来构建提示。切勿尝试单独国际化每个字符串，因为不同语言的句子结构（语法）不同，您可不想最终使用尤达（假设您了解《星球大战》）式的句子！

首先，我们需要更新 `SurveyPrompt` 组件，如列表 14-12 所示。不应该使用中间带锚点的两个字符串片段，而应该使用一个带锚点占位符的字符串。这就是我们使用 `Prompt` 属性的原因，它将根据翻译的需要使用 `string.Format` 将锚点放置在某个位置。而且锚点也包含一些文本，因此我们也应该使用相同的技术对锚点进行国际化。

另一个重要事项。`Prompt` 属性不能返回字符串，因为 Blazor 会对该字符串进行 HTML 编码，将类似“<”的字符替换为“&lt;”。在 ASP.NET 中，您可以使用 `Html.Raw`，但 Blazor 使用 `MarkupString` 类型来表示不需要 HTML 编码。绕过 HTML 编码是危险的，因此只有在您确定输出内容的情况下才使用它；否则，您的网站可能会遭受跨站脚本等攻击！

```csharp
@inject IStringLocalizer localizer

@Title

@Prompt

@code {

    // Demonstrates how a parent component can supply parameters

    [Parameter]

    public string Title { get; set; }

    private const string anchor =

        "{0}";

    private string Anchor

        => string.Format(anchor, localizer["brief survey"]);

    private MarkupString Prompt

        => (MarkupString)string.Format(

            localizer["Please take our {0} and tell us what you think."],

            Anchor

        );

}
```

列表 14-12 国际化的 SurveyPrompt

将 `SurveyPrompt.nl-BE.resx` 资源文件（或使用您自己的区域设置）添加到 `Shared` 文件夹，并如图 14-7 所示完成它。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig7_HTML.jpg](img/469993_3_En_14_Fig7_HTML.jpg)

图 14-7 本地化 SurveyPrompt 组件

现在运行应用程序，您将获得一个完全本地化的 `Index` 组件。其他组件留给您作为练习，因为这只是在重复我们学过的内容。

## 理解资源查找

当我在 Edge 中运行应用程序时，一切正常，但当我用 Firefox 打开时，仍然显示英文！为什么？因为 Firefox 不支持我的区域设置——它只支持荷兰语，不支持比利时荷兰语。因此 `Accept-Language` 标头包含以下内容：

```
Accept-Language nl,en-US;q=0.7,en;q=0.3
```

这意味着该浏览器将安装荷兰语 `CultureInfo` 实例，而 Blazor 找不到我的 `nl-BE` 资源。当 `IStringLocalizer<Index>` 搜索本地化内容时会发生什么？它会从 `CurrentUICulture` 开始，查找对应资源，因此当当前区域性为 `nl-BE` 时，它会找到 `Index.nl-BE.resx` 资源。但现在区域性只是 `nl`，而我却没有对应的资源文件！让我们来解决这个问题。复制 `Index.nl-BE.resx` 文件并将其重命名为 `Index.nl.resx`。当我运行应用程序时，它再次显示荷兰语。那么我们解决了吗？是的，但这是有代价的。现在我们的应用程序中有每个字符串的两个副本；多么浪费！维护量翻倍……有没有办法为 `nl-BE` 区域设置重用 `nl.resx` 文件？当然有！`IStringLocalizer<Index>` 使用资源查找机制，该机制将首先搜索 `nl-BE.resx` 文件，如果找不到，则会查找语言资源文件，即 `nl.resx`。如果仍然找不到，则会查找 `.resx` 文件。这意味着我们可以从更具体的 `nl-BE` 资源文件中删除任何重复项。除“Hello World!”键之外的所有字符串都删除，如图 14-8 所示。为什么？事实证明，对于居住在荷兰的人来说，这种问候语是不同的，而这是针对比利时的荷兰语本地化。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig8_HTML.jpg](img/469993_3_En_14_Fig8_HTML.jpg)

图 14-8 `nl-BE` 资源文件

更新 `nl` 资源文件，如图 14-9 所示（“Hello World!”键）。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig9_HTML.jpg](img/469993_3_En_14_Fig9_HTML.jpg)

图 14-9 `nl` 资源文件

现在在 Edge 中运行应用程序将显示比利时的问候语，而在 Firefox 中运行将显示荷兰的问候语。任务完成！

## 在 Blazor Server 中添加语言选择器

许多专业应用程序允许用户在 `Accept-Language` 标头错误时选择 UI 语言，那么我们也来实现这个功能。当然，我们还需要一种让浏览器记住该选择的方法，并且由于我们所有的逻辑都在服务器上运行（我们仍在讨论 Blazor Server），我们将使用 cookie 来存储区域性。这要求我们添加另一个本地化提供程序：`CookieRequestCultureProvider`。

打开 `Startup` 类，并使用列表 14-13 中的代码添加此提供程序。

```csharp
```

# 列表 14-13 添加 `CookieRequestCultureProvider`

现在向 `Shared` 文件夹中添加一个名为 `LanguagePicker` 的新 Blazor 组件，其标记如代码清单 14-14 所示。该组件将显示一个下拉列表，其中包含从配置中读取的可用语言区域。

```razor
@if (cultures != null)
{
    @Localizer.GetString("Select...")
    @foreach(var culture in cultures)
    {
        <option value="@culture.Key">@culture.Value</option>
    }
    <button @onclick="RequestCultureChange">@Localizer.GetString("Change")</button>
}
```

## 代码清单 14-14 LanguagePicker 组件的标记

同时，如代码清单 14-15 所示，添加一个新的 `LanguagePicker` 类作为代码隐藏文件。该类将在 `OnInitialized` 方法中从 `Configuration` 读取语言区域列表，并在用户单击按钮时重定向到 `CultureController`，同时将组件当前的 URI 传递给它。

```csharp
using L10nBlazorServer.Globalization;
using Microsoft.AspNetCore.Components;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Localization;
using System;
using System.Collections.Generic;
using System.Globalization;

namespace L10nBlazorServer.Shared
{
    public partial class LanguagePicker
    {
        [Inject]
        public IConfiguration Configuration { get; set; }

        [Inject]
        public IStringLocalizer Localizer { get; set; }

        [Inject]
        public NavigationManager NavigationManager { get; set; }

        private string selectedCulture = CultureInfo.CurrentUICulture.Name;
        private Dictionary<string, string> cultures;

        protected override void OnInitialized()
            => this.cultures = Configuration.GetCulturesSection();

        // 导航到 CultureController，
        // 传递新的语言区域以及返回到此页面的重定向 URI
        private void RequestCultureChange()
        {
            if (string.IsNullOrWhiteSpace(this.selectedCulture))
            {
                return;
            }

            string uri = new Uri(NavigationManager.Uri)
                .GetComponents(UriComponents.PathAndQuery,
                    UriFormat.Unescaped);

            string query = $"?culture={Uri.EscapeDataString(this.selectedCulture)}" +
                $"&redirectUri={Uri.EscapeDataString(uri)}";

            NavigationManager
                .NavigateTo($"/Culture/SetCulture/{query}",
                    forceLoad: true);
        }
    }
}
```

## 代码清单 14-15 `LanguagePicker` 类

现在，在项目中添加一个新的 `Controllers` 文件夹，并在其中加入代码清单 14-16 所示的 `CultureController` 类。该控制器将设置保存所选语言区域的 Cookie，该 Cookie 随后会被 `CookieRequestCultureProvider` 重新读取，并据此设置 `CurrentCulture` 和 `CurrentUICulture`。

```csharp
using Microsoft.AspNetCore.Localization;
using Microsoft.AspNetCore.Mvc;

namespace L10nBlazorServer.Controllers
{
    public class CultureController : Controller
    {
        // 此操作用于设置 UseRequestLocalization 中间件所使用的语言区域 Cookie
        [HttpGet("/Culture/SetCulture")]
        public IActionResult SetCulture(string culture, string redirectUri)
        {
            if (culture != null)
            {
                HttpContext
                    .Response
                    .Cookies
                    .Append(CookieRequestCultureProvider.DefaultCookieName,
                        CookieRequestCultureProvider.MakeCookieValue(
                            new RequestCulture(culture)));
            }

            return LocalRedirect(redirectUri);
        }
    }
}
```

## 代码清单 14-16 `CultureController` 类

```csharp
private RequestLocalizationOptions GetLocalizationOptions()
{
    // This site gets the list of supported languages
    // from configuration. Open appsettings.json to add more...
    Dictionary<string, string> cultures =
        Configuration.GetCulturesSection();
    string[] supportedCultures =
        cultures.Keys.ToArray();
    RequestLocalizationOptions localizationOptions =
        new RequestLocalizationOptions()
            .SetDefaultCulture(supportedCultures[0])
            .AddSupportedCultures(supportedCultures)
            .AddSupportedUICultures(supportedCultures);
    localizationOptions.RequestCultureProviders.Clear();
    localizationOptions.RequestCultureProviders
        .Add(new CookieRequestCultureProvider());
    localizationOptions.RequestCultureProviders
        .Add(new AcceptLanguageHeaderRequestCultureProvider());
    return localizationOptions;
}
```

# CultureController 类

我们的 Blazor 项目目前尚不支持控制器，因此需要按照代码清单 [14-17] 和 [14-18] 分别更新 `Startup` 类的 `ConfigureServices` 方法和 `Configure` 方法。

## 代码清单 14-17 启用对控制器的支持

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddRazorPages();
    services.AddServerSideBlazor();
    services.AddSingleton();
    services.AddLocalization();
    services.AddControllers();
}
```

## 代码清单 14-18 为控制器添加终结点路由

```csharp
public void Configure(IApplicationBuilder app,
    IWebHostEnvironment env)
{
    ...
    app.UseRouting();
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllers();
        endpoints.MapBlazorHub();
        endpoints.MapFallbackToPage("/_Host");
    });
}
```

为了完成应用程序，我们需要将 `LanguagePicker` 添加到布局页面中。因此，请按照代码清单 [14-19] 更新 `MainLayout`。

## 代码清单 14-19 将 LanguagePicker 添加到布局页面

```razor
@inherits LayoutComponentBase
@inject IStringLocalizer Localizer

@Localizer.GetString("SiteLanguage")

关于

@Body
```

`LanguagePicker` 和 `MainLayout` 都使用了 `IStringLocalizer`，因此我们需要为它们添加资源文件。添加一个名为 `MainLayout.nl.resx` 的新资源文件，其内容与图 14-10 匹配。或者更好的是，使用您自己的语言（除非您讲英语 ![../images/469993_3_En_14_Chapter/469993_3_En_14_Figa_HTML.gif](img/469993_3_En_14_Figa_HTML.gif)）。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig10_HTML.jpg](img/469993_3_En_14_Fig10_HTML.jpg)

**图 14-10** MainLayout 资源

再添加另一个名为 `LanguagePicker.nl.resx` 的资源文件，如图 14-11 所示。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig11_HTML.jpg](img/469993_3_En_14_Fig11_HTML.jpg)

**图 14-11** LanguagePicker 资源

运行应用程序。现在用户可以从下拉列表中选择首选语言，如图 14-12 所示。当用户单击更改按钮时，页面将重新加载并应用新语言。并且当用户再次访问页面时，只要用户不清除 cookie，此选择将保持不变。我们的应用程序现在支持英语和荷兰语，要支持法语，我们需要提供额外的资源文件，例如 `Index.fr.resx` 和 `Index.fr-BE.resx`。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig12_HTML.jpg](img/469993_3_En_14_Fig12_HTML.jpg)

**图 14-12** 运行中的 LanguagePicker

# 让 PizzaPlace 全球化

现在来看看 Blazor WebAssembly。我们之前看到的大部分内容仍然有效，但确实需要改变方法。例如，我们可以直接从浏览器读取 `CultureInfo`，这实际上是由 Blazor 运行时自动完成的。本章的配套代码包含一个入门解决方案，但如果您愿意，也可以继续使用您在第 10 章末尾获得的解决方案。

## 启用全球化数据

为了在应用程序初始加载时保持较小的体积，Blazor 并不完全支持全球化。但对于全球化的应用程序，我们需要这些额外的资源。请将清单 14-20 中的 `BlazorWebAssemblyLoadAllGlobalizationData` 元素添加到客户端项目中。

**注意** 请确保 `BlazorWebAssemblyLoadAllGlobalizationData` 元素中的所有内容都放在一行内；否则，你会遇到编译错误（亲身经历）。

```xml
True
```

**清单 14-20 启用全球化数据**

你还需要将 `Microsoft.Extensions.Localization` 包添加到客户端项目。这会使初始下载增加约 0.2 MB。

## 全球化你的组件

让我们检查每个 PizzaPlace 组件，看看是否需要全球化。从 `PizzaItem` 组件开始，如清单 14-21 所示。该组件没有字符串，因此我们不需要添加 `IStringLocalizer<T>` 接口。披萨的价格将由运行时自动进行本地化。

```razor
@if (ShowPizzaInformation is not null)
{
    ShowPizzaInformation?.Invoke(Pizza))">
    @Pizza.Name
}
else
{
    @Pizza.Name
}
@($"{Pizza.Price:0.00}")
Selected.InvokeAsync(Pizza))">
@ButtonTitle
```

**清单 14-21 The PizzaItem Component**

清单 14-22 中的 `ItemList` 模板化组件也没有任何本地化需求。

```razor
@typeparam TItem
@if (Header is not null)
{
    @Header
}
@foreach (TItem item in Items)
{
    @RowTemplate(item)
}
@if (Footer is not null)
{
    @Footer
}
```

**清单 14-22 The ItemList Component**

清单 14-23 中的 `ItemList` 组件确实显示了一个可以本地化的加载 UI。

```razor
Loading...
@Title
```

**清单 14-23 The PizzaList Component**

首先，将 `Microsoft.Extensions.Localization` 命名空间添加到 `_Imports.razor` 文件中，如清单 14-24 所示。这样，我们就不必为每个需要本地化的组件都放置 `@using` 语句。

```razor
@using Microsoft.Extensions.Localization
```

**清单 14-24 Updating _Imports.razor**

添加一个 `IStringLocalizer<PizzaList>` 并在加载 UI 中使用它，如清单 14-25 所示。

```razor
@inject IStringLocalizer localizer
@localizer["Loading..."]
```

**清单 14-25 Internationalizing the PizzaList Component**

在 `PizzaList` 组件所在的同一文件夹中，添加一个新的资源文件 `PizzaList.nl.resx`，内容如图 14-13 所示。此处的资源文件仅作示例，欢迎替换为您熟悉语言的对应文件。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig13_HTML.jpg](img/469993_3_En_14_Fig13_HTML.jpg)

**图 14-13 PizzaList 资源**

我们需要配置依赖注入以提供 `IStringLocalizer<T>` 实例，因此请将清单 14-26 的最后一行添加到 `Program.cs` 中。

# 在 Blazor WebAssembly 中添加语言选择器

如“启用全球化数据”一节所述，我们将添加一个语言选择器，以便用户选择他们偏好的语言。不同的地方在于，我们不再使用 Cookie 来存储用户的选择，而是将其存储在本地存储中。

让我们从配置开始。对于 Blazor WebAssembly，我们需要将客户端配置存储在 `wwwroot` 文件夹中，因此请在 `wwwroot` 文件夹中添加一个新的 App Settings 文件，并按清单 14-28 完成配置。

```json
{
  "Cultures": {
    "en-US": "English",
    "nl-BE": "Nederlands (BE)",
    "nl": "Nederlands",
    "fr-BE": "Francais (BE)",
    "fr": "Francais"
  }
}
```

**清单 14-28** The `appsettings.json` File

在客户端项目中添加一个名为 `ConfigurationExtensions` 的新类，如清单 14-29 所示。没错，这与我们在 Blazor Server 项目中所用的类相同！

```csharp
using Microsoft.Extensions.Configuration;
using System.Collections.Generic;
using System.Linq;

namespace PizzaPlace.Client
{
  public static class ConfigurationExtensions
  {
    public static Dictionary<string, string> GetCulturesSection(
      this IConfiguration configuration)
      => configuration.GetSection("Cultures")
        .GetChildren()
        .ToDictionary(k => k.Key, v => v.Value);
  }
}
```

**清单 14-29** The `ConfigurationExtensions` Class

我们将把用户的选择存储在本地存储中，因此请将清单 14-30 中的脚本元素添加到 `index.html` 的底部。

```javascript
window.blazorCulture = {
  get: () => localStorage['BlazorCulture'],
  set: (value) => localStorage['BlazorCulture'] = value
};
```

**清单 14-30** Storing the `CultureInfo` in `localStorage`

当 PizzaPlace 应用程序启动时，我们会尝试从本地存储中读取区域性信息，因此请添加一个名为 `WebAssemblyHostExtension` 的新类，如清单 14-31 所示。

```csharp
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.JSInterop;
using System.Globalization;
using System.Threading.Tasks;

namespace PizzaPlace.Client
{
  public static class WebAssemblyHostExtension
  {
    public static async Task SetDefaultCulture(this WebAssemblyHost host)
    {
      IJSRuntime? jsInterop =
        host.Services.GetRequiredService<IJSRuntime>();
      string? result =
        await jsInterop.InvokeAsync<string>("blazorCulture.get");
      CultureInfo culture;
      if (result != null)
      {
        culture = new CultureInfo(result);
        CultureInfo.DefaultThreadCurrentCulture = culture;
        CultureInfo.DefaultThreadCurrentUICulture = culture;
      }
    }
  }
}
```

**清单 14-31** Reading the Culture from Local Storage

现在需要更新 `Program` 类，使其在应用程序启动时使用此扩展方法，因此请将 `Program.cs` 中的最后一行替换为清单 14-32 的内容。

```csharp
WebAssemblyHost? host = builder.Build();
await host.SetDefaultCulture();
await host.RunAsync();
```

**清单 14-32** Modifying `Program`

现在可以创建 `LanguagePicker` 组件了。添加一个名为 `LanguagePicker` 的新组件，其标记如清单 14-33 所示，代码隐藏类如清单 14-34 所示。该组件将显示一个语言下拉列表，当用户更改所选语言时，我们会更新本地存储并安装正确的区域性。然后使用 `NavigationManager` 重新加载页面，这对于使用正确的资源更新页面是必需的。

### 使用全局资源

你可能已经注意到一个问题：我们能复用资源吗？`Index` 和 `PizzaList` 组件都需要一个用于加载界面的资源。我们可以把它放在某个地方作为公共资源吗？是的，可以！

`IStringLocalizer<T>` 接口会查找特定类型的资源；无论这个类型是组件还是普通类，其行为都没有区别。因此，在 `PizzaPlace` 客户端项目中添加一个名为 `Resources` 的新文件夹，然后添加一个名为 `CommonResources` 的新类。保持该类不变，再添加一个名为 `CommonResources.nl.resx` 的资源文件。把公共资源放入这个文件，然后按照清单 14-36 所示，更新 `PizzaList` 组件以使用另一个 `IStringLocalizer<CommonResources>`。现在，你可以在其他需要公共资源的组件中使用相同的类型。

```
@inject IStringLocalizer localizer

@inject IStringLocalizer commonLocalizer

@commonLocalizer["Loading"]

@Title
```

为了完成应用程序，我们需要在 `MainLayout` 组件中使用 `LanguagePicker`。因此，请按清单 14-35 更新 `MainLayout` 组件。

```
@inherits LayoutComponentBase
@inject IStringLocalizer<MainLayout> Localizer

<div>
  @Localizer["Language"]
  <LanguagePicker />
  @Localizer["About"]
</div>

@Body
```

最后，我们需要添加一个 `MainLayout.nl.resx` 文件，如图 14-15 所示。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig15_HTML.jpg](img/469993_3_En_14_Fig15_HTML.jpg)

图 14-15 MainLayout 资源

现在你应该可以运行 `PizzaPlace` 应用程序，并从 `LanguagePicker` 中选择语言了。在美式英语和你提供资源的语言之间切换。在图 14-16 中，我切换到了比利时荷兰语（Nederlands）。下拉菜单也允许你选择法语，但在我们为该语言提供相应资源之前，它将显示默认语言，即英语。

![../images/469993_3_En_14_Chapter/469993_3_En_14_Fig16_HTML.png](img/469993_3_En_14_Fig16_HTML.png)

图 14-16 以荷兰语运行 PizzaPlace 应用程序

```
using Microsoft.AspNetCore.Components;
using Microsoft.Extensions.Configuration;
using Microsoft.JSInterop;
using System.Collections.Generic;
using System.Globalization;
namespace PizzaPlace.Client.Shared
{
  public partial class LanguagePicker
  {
    [Inject]
    public NavigationManager NavManager { get; set; } = default!;
    [Inject]
    public IJSRuntime JSRuntime { get; set; } = default!;
    [Inject]
    public IConfiguration Configuration { get; set; } = default!;
    private Dictionary<string, string>? cultures;
    protected override void OnInitialized()
      => this.cultures = Configuration.GetCulturesSection();
    private string Culture
    {
      get => CultureInfo.CurrentCulture.Name;
      set
      {
        if (Culture != value)
        {
          var js = (IJSInProcessRuntime)JSRuntime;
          js.InvokeVoid("blazorCulture.set", value);
          var culture = new CultureInfo(value);
          CultureInfo.DefaultThreadCurrentCulture = culture;
          CultureInfo.DefaultThreadCurrentUICulture = culture;
          // 强制重新加载页面
          NavManager.NavigateTo(NavManager.Uri, forceLoad: true);
        }
      }
    }
  }
}
```

```
@if (cultures != null)
{
  <select @bind="Culture">
    @foreach (var culture in cultures)
    {
      <option value="@culture.Key">@culture.Value</option>
    }
  </select>
}
```

清单 14-36 使用公共资源的 PizzaList 组件

### 小结

在本章中，我们回顾了国际化（I18n）和本地化（L10n）等术语。然后我们了解了如何使用 `IStringLocalizer<T>` 接口对 Blazor Server 应用程序进行国际化，并添加了相应的资源文件（.resx）以将应用程序本地化为另一种语言。之后，我们继续为 `PizzaPlace` 应用程序支持多语言，并构建了一个 `LanguagePicker`，让用户可以从菜单中选择语言。我们还研究了如何在多个组件中使用相同的资源。

# 15. 部署 Blazor 应用程序

在某个时刻，你的 Blazor 应用程序将准备好与广大用户见面。太好了！但工作尚未完成。我们需要获取应用程序并将其复制到连接到网络的服务器上，这样其他人就可以使用他们的浏览器来欣赏你的成果！让我们看看如何部署 Blazor 应用程序。

## 部署独立的 Blazor WebAssembly

当你的 Blazor 应用程序不需要任何服务器支持时，你可以像托管其他任何静态网站一样托管该应用程序。在这种情况下，主机只需将文件提供给浏览器，因为所有内容都在浏览器中执行。

## 在 GitHub 上托管

`GitHub` 是一项免费服务，允许你在开发项目中与他人协作。它支持 `git` 源代码控制、构建自动化，并允许你托管静态网站，所有这些都免费。

> **注意**
> 如果你不熟悉 `git` 源代码控制，可以在 [`https://git-scm.com/book/en/v2`](https://git-scm.com/book/en/v2) 免费获取一本优秀的电子书。

在这里，我们将把 Blazor 应用程序托管在 GitHub 上，其他静态托管平台的过程类似。还有许多其他优秀的托管解决方案，但我必须选择一个，而 GitHub 在开发者社区中广为人知。使用 GitHub 需要一些关于 `git` 的知识。如果这些都熟悉，那太好了。如果不熟悉，下面的演练会提供你需要执行的 `git` 命令。如果你还没有 GitHub 帐户，则需要在 [`https://github.com/`](https://github.com/) 上创建一个。由于现代网站倾向于改变其外观，我不会在此处使用屏幕截图，但过程应该不言自明。一旦拥有帐户，你应该在 [`https://github.com/settings/organizations`](https://github.com/settings/organizations) 创建一个组织。GitHub 允许你拥有多个组织，每个组织都可以托管一个静态网站。为你的组织选择一个唯一的名称；这里我将使用 `MicrosoftBlazorBook` 组织。创建组织后，选择它。你的浏览器将显示该组织的页面，例如 [`https://github.com/MicrosoftBlazorBook`](https://github.com/MicrosoftBlazorBook)。在这里，你可以找到仓库列表。当你使用 `git` 源代码控制对文件进行更改时，仓库将托管你的所有源代码及其历史记录。由于你刚刚创建了组织，你需要创建一个新的仓库。单击“新建”按钮；为你的仓库起一个好名字并添加描述。你还应该选择仓库是公开（任何人都可以看到你的代码）还是私有。部署过程两者相同，任选其一。完成仓库创建，但不要添加任何像 `README` 这样的文件。完成后，GitHub 将向你显示一个页面，其中列出了可用于在本地创建仓库的命令行命令。

> **注意**
> 这里我将使用 Windows Terminal，它内置支持 PowerShell 命令。所有命令在 Linux 和 OSX 命令行下也应能正常工作。

在你的本地机器上，创建一个用于存放项目的文件夹，在该文件夹上打开命令行，然后执行 GitHub 中显示的命令（直接复制粘贴即可）。例如，我的组织名为 `MicrosoftBlazorBook`，仓库名为 `StandAloneWASM`：

```
echo "# StandAloneWASM" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/MicrosoftBlazorBook/StandAloneWASM.git
git push -u origin main
```

首先，这将在当前文件夹中创建一个 `README.md` 文件，然后在当前文件夹中创建一个 `git` 仓库。接着，将 `README.md` 文件添加到仓库中，创建一个带有注释的新提交，最后将仓库推送到 GitHub 服务器。现在我们已经准备好部署一个静态网站。

### 创建一个简单的网站

在你的文件夹中新建一个 `index.html` 文件，内容如清单 15-1 所示。

```
<!DOCTYPE html>
<html>
<head>
    <title>Document</title>
</head>
<body>
    Hello world!
</body>
</html>
```

清单 15-1 一个基本的 HTML 文件

由于我们对网站进行了更改，我们将使用命令行中的 `git` 将这些更改上传到 GitHub。

首先，通过执行 `git add .` 命令将修改添加到 `git` 中。不要忘记末尾的 `.`，它会让 `git` 在创建提交时将当前文件夹和子文件夹中的所有更改都添加到提交中，因此请确保你位于 `README.md` 文件所在的项目文件夹中。

```
git add .
```

现在，我们需要将所有更改分组到一个提交中，使用

```
git commit -m "Step 1"
```

`git` 提交是将所有更改与元数据分组在一起，其中包括一个使用 `-m` 参数设置的强制性消息。最后，我们可以使用

```
git push
```

将更改发送到 GitHub 仓库。

刷新 GitHub 仓库页面时，你应该会看到 `index.html`。

### 在 GitHub 中部署一个简单的网站

要在 GitHub 上托管你的简易网站，我们需要选一个特定的分支来托管它。可以把分支理解为文件的一个独立副本，且带有自己的历史记录。分支通常用于让开发者在不干扰其他开发者的前提下开发新功能。当功能完成后，我们可以将修改合并到主分支，所有人都将在此合并各自的变更。你可以通过 [`https://github.com/MicrosoftBlazorBook/StandAloneWASM/settings/pages`](https://github.com/MicrosoftBlazorBook/StandAloneWASM/settings/pages) 页面选择分支，但还有另一种方法。如果分支名为 `gh-pages`，GitHub 会自动选择该分支。运行以下命令在本地创建 `gh-pages` 分支，用 `checkout` 命令将其设为当前分支，然后推送到服务器上的 GitHub 仓库：

```
git branch gh-pages
git checkout gh-pages
git push --set-upstream origin gh-pages
```

执行这些命令后，部署过程就会启动，刷新页面设置页（上述 URL）即可看到状态。不断刷新直到 GitHub 提示就绪。点击链接（例如 [`https://microsoftblazorbook.github.io/StandAloneWASM/`](https://microsoftblazorbook.github.io/StandAloneWASM/)），就能看到你的静态网站正在运行！

## 部署 Blazor WASM 项目

现在我们来创建并部署一个独立的 Blazor WASM 项目。首先，我们需要使用主分支：

```
git checkout main
```

使用命令行创建一个新的 Blazor WASM 项目：

```
dotnet new blazorwasm
```

当我们编译 Blazor 项目时，会创建两个新文件夹：`obj` 和 `bin`。我们不需要将这些文件夹纳入版本控制，一个简单的方法是告诉 `git` 忽略它们。由于这是常见场景，我们可以使用 `dotnet new gitignore`。

最后，我们不需要上一部分中的 `index.html` 文件：

```
rm index.html
```

现在我们可以将所有变更提交到 GitHub：

```
git add .
git commit -m "Step 2"
git push
```

现在我们准备好发布项目了。我们将告诉 `dotnet` 使用 `-c` 选项创建发布版本，并使用 `-o` 选项将其放入 release 文件夹。发布将通过移除所有不需要的代码和程序集来优化 Blazor WASM 项目，使初始下载更小。这会延长构建时间，但可以缩短在浏览器中加载 Blazor 站点的时间。

```
dotnet publish -c Release -o release
```

下一步，我们将 `release` 文件夹复制到 `gh-pages` 分支中。首先将 `release` 文件夹移动到本地仓库外的一个临时文件夹：

```
mv release ../temp
```

现在检出 `gh-pages` 分支：

```
git checkout gh-pages
```

## 查看与清理分支文件

让我们查看 `gh-pages` 分支中的文件：

```
ls
```

你会看到有 `bin` 和 `obj` 文件夹，我们不需要它们：

```
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         8/21/2021  12:03 PM                bin
d-----         8/21/2021  12:03 PM                obj
-a----         8/21/2021  12:11 PM            285 index.html
-a----         8/21/2021  11:13 AM             38 README.md
```

删除这些文件夹：

```
rm -r bin
rm -r obj
```

## 查看发布文件夹结构

现在我们可以使用 `tree` 命令查看发布文件夹：

```
tree ../temp /F
```

这将展示构成我们应用程序的所有文件：

```
Folder PATH listing for volume Local Disk
Volume serial number is 1044-BB65
C:\CODE\GITHUB\MICROSOFT.BLAZOR.3RD\CH15\TEMP
│   web.config
│
└───wwwroot
    │   favicon.ico
    │   icon-192.png
    │   index.html
    │   StandAlone.styles.css
    │
    ├───css
    │   │   app.css
    │   │
    │   ├───bootstrap
    │   │       bootstrap.min.css
    │   │       bootstrap.min.css.map
    │   │
    │   └───open-iconic
    │       │   FONT-LICENSE
    │       │   ICON-LICENSE
    │       │   README.md
    │       │
    │       └───font
    │           ├───css
    │           │       open-iconic-bootstrap.min.css
    │           │
    │           └───fonts
    │                   open-iconic.eot
    │                   open-iconic.otf
    │                   open-iconic.svg
    │                   open-iconic.ttf
    │                   open-iconic.woff
    │
    ├───sample-data
    │       weather.json
    │
    └───_framework
            blazor.boot.json
            blazor.boot.json.br
            blazor.boot.json.gz
            blazor.webassembly.js
            blazor.webassembly.js.br
            blazor.webassembly.js.gz
            dotnet.6.0.0-preview.7.21377.19.js
            dotnet.6.0.0-preview.7.21377.19.js.br
            dotnet.6.0.0-preview.7.21377.19.js.gz
            dotnet.timezones.blat
            dotnet.timezones.blat.br
            dotnet.timezones.blat.gz
            dotnet.wasm
            dotnet.wasm.br
            dotnet.wasm.gz
            icudt.dat
            icudt.dat.br
            icudt.dat.gz
            icudt_CJK.dat
            icudt_CJK.dat.br
            icudt_CJK.dat.gz
            icudt_EFIGS.dat
            icudt_EFIGS.dat.br
            icudt_EFIGS.dat.gz
            icudt_no_CJK.dat
            icudt_no_CJK.dat.br
            icudt_no_CJK.dat.gz
            Microsoft.AspNetCore.Components.dll
            Microsoft.AspNetCore.Components.dll.br
            Microsoft.AspNetCore.Components.dll.gz
            Microsoft.AspNetCore.Components.Web.dll
            Microsoft.AspNetCore.Components.Web.dll.br
            Microsoft.AspNetCore.Components.Web.dll.gz
            Microsoft.AspNetCore.Components.WebAssembly.dll
            Microsoft.AspNetCore.Components.WebAssembly.dll.br
            Microsoft.AspNetCore.Components.WebAssembly.dll.gz
            Microsoft.Extensions.Configuration.Abstractions.dll
            Microsoft.Extensions.Configuration.Abstractions.dll.br
            Microsoft.Extensions.Configuration.Abstractions.dll.gz
            Microsoft.Extensions.Configuration.dll
            Microsoft.Extensions.Configuration.dll.br
            Microsoft.Extensions.Configuration.dll.gz
            Microsoft.Extensions.Configuration.Json.dll
            Microsoft.Extensions.Configuration.Json.dll.br
            Microsoft.Extensions.Configuration.Json.dll.gz
            Microsoft.Extensions.DependencyInjection.Abstractions.dll
            Microsoft.Extensions.DependencyInjection.Abstractions.dll.br
            Microsoft.Extensions.DependencyInjection.Abstractions.dll.gz
            Microsoft.Extensions.DependencyInjection.dll
            Microsoft.Extensions.DependencyInjection.dll.br
            Microsoft.Extensions.DependencyInjection.dll.gz
            Microsoft.Extensions.Logging.Abstractions.dll
            Microsoft.Extensions.Logging.Abstractions.dll.br
            Microsoft.Extensions.Logging.Abstractions.dll.gz
            Microsoft.Extensions.Logging.dll
            Microsoft.Extensions.Logging.dll.br
            Microsoft.Extensions.Logging.dll.gz
            Microsoft.Extensions.Options.dll
            Microsoft.Extensions.Options.dll.br
            Microsoft.Extensions.Options.dll.gz
            Microsoft.Extensions.Primitives.dll
            Microsoft.Extensions.Primitives.dll.br
            Microsoft.Extensions.Primitives.dll.gz
            Microsoft.JSInterop.dll
            Microsoft.JSInterop.dll.br
            Microsoft.JSInterop.dll.gz
            Microsoft.JSInterop.WebAssembly.dll
            Microsoft.JSInterop.WebAssembly.dll.br
            Microsoft.JSInterop.WebAssembly.dll.gz
            StandAlone.dll
```

# 将 Blazor WebAssembly 部署到 GitHub Pages

`web.config` 文件用于 Internet Information Services (IIS) 部署，但我们在 GitHub 上不需要它。我们只需要 `wwwroot` 文件夹中的文件，因此将此文件夹复制到我们的 `gh-pages` 分支中：

```
mv ..\temp\wwwroot\*
```

Git 适用于基于 Windows 和 Unix 的操作系统。然而，它们使用不同的文件行尾格式，我们不希望 git 更改这些格式。为什么？因为 Blazor 运行时将在部署后检查我们的文件是否被更改，如果被更改，它将拒绝加载这些文件。我们可以使用 `.gitattributes` 文件告诉 git 不要进行更改，因此使用以下命令添加一个：

```
"* binary" >> .gitattributes
```

这告诉 git 将所有文件视为二进制文件，这样它就不会尝试修复文件行尾。提交这些文件并将其推送到 GitHub 上的 git 仓库：

```
git add .
git commit -m "Step 3"
git push
```

现在你可以重新加载网站（暂时还不能正常工作）；例如，在我的例子中，网址是 [`https://microsoftblazorbook.github.io/StandAloneWASM/`](https://microsoftblazorbook.github.io/StandAloneWASM/)。

这将显示图 15-1。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig1_HTML.jpg](img/469993_3_En_15_Fig1_HTML.jpg)

**图 15-1** 我们的 Blazor 网站无法正确加载（目前如此）

## 修复 base 标签

为什么无法正确加载？打开浏览器调试器的控制台，如图 15-2 所示。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig2_HTML.png](img/469993_3_En_15_Fig2_HTML.png)

**图 15-2** 浏览器调试器的控制台

如你所见，浏览器尝试从 [`https://microsoftblazorbook.github.io`](https://microsoftblazorbook.github.io) 的根目录加载 JavaScript 和 CSS 文件，但我们的文件托管在 [`https://microsoftblazorbook.github.io/StandAloneWASM/`](https://microsoftblazorbook.github.io/StandAloneWASM/)。我们需要做的是指示浏览器在每个文件的 URL 前加上 `StandAloneWASM` 前缀。这可以通过 `index.html` 中的 `base` 标签来实现。如果你还记得第 9 章的内容，路由也使用这个 `base` 标签来确定显示哪个组件！因此，使用你喜欢的编辑器更新 `index.html` 中的 `base` 标签，将其设置为你的仓库名称，如清单 15-2 所示。

**清单 15-2.** 更新 `index.html` 的 base 标签

![../images/469993_3_En_15_Chapter/469993_3_En_15_Figa_HTML.gif](img/469993_3_En_15_Figa_HTML.gif)![../images/469993_3_En_15_Chapter/469993_3_En_15_Figb_HTML.gif](img/469993_3_En_15_Figb_HTML.gif)

现在我们可以使用以下命令将更改推送到 GitHub：

```
git add .
git commit -m "Fix base tag"
git push
```

等待部署完成，然后刷新你的网站页面。你可以在 [`https://github.com/MicrosoftBlazorBook/StandAloneWASM/deployments/activity_log?environment=github-pages`](https://github.com/MicrosoftBlazorBook/StandAloneWASM/deployments/activity_log%253Fenvironments%253Dgithub-pages) 查看部署过程，将 URL 中的组织和仓库名称替换为你自己的。

## 禁用 Jekyll

仍然无法工作。再次查看浏览器调试器的控制台，如图 15-3 所示。它正在加载 JavaScript 和 CSS 文件，但找不到 `_framework` 文件。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig3_HTML.png](img/469993_3_En_15_Fig3_HTML.png)

**图 15-3** Blazor 找不到 `_framework` 文件

为什么？GitHub 使用 Jekyll（[`https://github.com/jekyll`](https://github.com/jekyll)），这是一个静态网站生成器。Jekyll 将其文件存储在以 underscore（下划线）开头的文件夹中，而 GitHub 不会托管以下划线开头的文件夹内的文件。我们可以通过在根文件夹中添加一个空的 `.nojekyll` 文件来禁用 Jekyll。因此再次使用你喜欢的编辑器添加此文件，并使用以下命令将其发送到 GitHub：

```
git add .
git commit -m "Fix Jekyll"
git push
```

---

`StandAlone.dll.br`
`StandAlone.dll.gz`
`StandAlone.pdb.gz`
`System.Collections.Concurrent.dll`
`System.Collections.Concurrent.dll.br`
`System.Collections.Concurrent.dll.gz`
`System.Collections.dll`
`System.Collections.dll.br`
`System.Collections.dll.gz`
`System.ComponentModel.dll`
`System.ComponentModel.dll.br`
`System.ComponentModel.dll.gz`
`System.Linq.dll`
`System.Linq.dll.br`
`System.Linq.dll.gz`
`System.Memory.dll`
`System.Memory.dll.br`
`System.Memory.dll.gz`
`System.Net.Http.dll`
`System.Net.Http.dll.br`
`System.Net.Http.dll.gz`
`System.Net.Http.Json.dll`
`System.Net.Http.Json.dll.br`
`System.Net.Http.Json.dll.gz`
`System.Net.Primitives.dll`
`System.Net.Primitives.dll.br`
`System.Net.Primitives.dll.gz`
`System.Private.CoreLib.dll`
`System.Private.CoreLib.dll.br`
`System.Private.CoreLib.dll.gz`
`System.Private.Runtime.InteropServices.JavaScript.dll`
`System.Private.Runtime.InteropServices.JavaScript.dll.br`
`System.Private.Runtime.InteropServices.JavaScript.dll.gz`
`System.Private.Uri.dll`
`System.Private.Uri.dll.br`
`System.Private.Uri.dll.gz`
`System.Runtime.CompilerServices.Unsafe.dll`
`System.Runtime.CompilerServices.Unsafe.dll.br`
`System.Runtime.CompilerServices.Unsafe.dll.gz`
`System.Runtime.dll`
`System.Runtime.dll.br`
`System.Runtime.dll.gz`
`System.Text.Encodings.Web.dll`
`System.Text.Encodings.Web.dll.br`
`System.Text.Encodings.Web.dll.gz`
`System.Text.Json.dll`
`System.Text.Json.dll.br`
`System.Text.Json.dll.gz`

等待部署完成，然后刷新你的网站页面。你的 Blazor 网站应该可以工作了！太棒了！

## 修复 GitHub 404 错误

还有一个问题需要修复。在你的 Blazor 网站中导航到 `Counter` 路由，然后按 F5 刷新浏览器。它会显示 404 页面！这是因为 GitHub 会尝试从 URL 加载 `Counter` 文件。我们可以通过将根目录下的 `index.html` 文件复制到 `404.html` 文件来解决此问题，然后 GitHub 会将其发送回浏览器。

首先，使用以下命令将 `index.html` 复制到 `404.html`：

```
cp index.html 404.html
```

现在我们需要使用以下命令将更改推送回 GitHub：

```
git add .
git commit -m "Fix 404 page"
git push
```

现在刷新 `Counter` 路由就可以正常工作了。

**注意：** 在此，我们通过将源代码管理中的更改推送到 GitHub 来部署独立的 Blazor WebAssembly 应用程序。一些其他主机也允许你这样做；例如，你可以使用 Azure DevOps 部署应用程序。如果你希望将 Blazor 应用程序托管在没有源代码管理集成的主机上，则必须使用主机自己的工具（甚至可能是 FTP！）上传发布文件夹。

## GitHub 的替代方案

有许多替代方案可以部署你的 Blazor 独立 WebAssembly 项目；每个方案都有各自需要注意的小细节才能使其正常工作，但每个方案都要求你正确设置 `index.html` 中的 `base` 标签。例如，你也可以将项目部署为 *Azure 静态网站*。有关将项目部署为 Azure 静态网站的更多信息，请访问 [`https://docs.microsoft.com/azure/static-web-apps/deploy-blazor`](https://docs.microsoft.com/azure/static-web-apps/deploy-blazor)。

## 将网站部署为 WebAssembly

使用 .NET 6，我们现在可以将整个解决方案编译为 WASM 文件，并将所有内容作为 WebAssembly 运行。默认情况下，你将在浏览器中运行 .NET 程序集，其中 WASM .NET 运行时会解释 IL 指令。通过将所有内容编译为 WASM，可以获得显著的性能提升！然而，WASM 文件比等效的 .NET 程序集更大，因此将所有内容编译为 WASM 的代价是初始下载时间更长。这也称为 *预先*（*AOT*）*编译*。AOT 主要受益于 CPU 密集型应用，因此你的应用程序可能甚至不需要它。

要启用 AOT 编译，你应该在项目中添加 `RunAOTCompilation` 标志，如清单 15-3 所示。

```xml
<PropertyGroup>
  <RunAOTCompilation>true</RunAOTCompilation>
</PropertyGroup>
```

**清单 15-3** 启用 AOT 编译

现在你可以像之前一样使用发布命令来发布应用程序：

```
dotnet publish -c Release -o release
```

这需要一些时间，所以去喝点东西吧。在你开发过程中，不会使用 AOT，因为编译时间要长得多。部署完成后，查看 `release/_framework` 文件夹，并搜索 `dotnet.wasm`。我的机器上这个文件大约 12 MB！没有 AOT 时，这个文件大约 2 MB。请注意，由于 Blazor 使用的压缩，实际下载量要小得多。你还会在 `release` 文件夹中找到原始的 `.dll` 文件。有时你的应用程序可能使用反射；在这种情况下，仍然会下载必要的 `.dll` 文件。因此我们仍然需要部署这些文件。现在我们可以像之前一样部署 AOT 编译的发布版本。

## 部署托管应用程序

无论是托管的 Blazor WebAssembly 应用程序还是 Blazor Server 应用程序，都需要部署到支持在服务器上执行 .NET 的主机上。你可以将其部署到 Windows Internet Information Services (IIS) 或 Linux Apache 上。

### 了解部署模型

对于 ASP.NET Core 托管应用程序，我们有多种部署方式可供选择。一种选择是使用*框架依赖部署*。在这种情况下，部署文件仅包含你的应用程序文件及其依赖项。由于未部署运行时，因此这种方式仅适用于已预先部署 .NET 运行时的服务器。使用框架依赖部署的一个优势是，由于使用的是可移植的 .NET 程序集，因此你的部署几乎可以随处运行。

另一种选择是使用*独立部署*。在这种情况下，部署包含运行应用程序所需的所有文件，包括运行时。因此，你需要指定目标平台（例如 64 位 Windows），并且部署将仅针对该平台。这种方式的主要优势是，除了平台本身之外，不依赖于服务器上已安装的任何内容。另一个优势是，你可以使用任意版本的 .NET，甚至是预览版。大多数商业主机仅提供长期支持版本的 .NET 运行时。

要创建部署，可以使用 `dotnet publish` 命令。例如，要为 64 位 Linux 创建独立部署，可以使用：

```
dotnet publish -c Release -o release --self-contained --runtime linux-x64
```

如果要创建可移植的框架依赖部署：

```
dotnet publish -c Release -o release –no-self-contained
```

## 部署到 Microsoft Azure

我们大多数人并没有现成的服务器可以部署，因此这里我们将部署到 Azure Web 应用。如果你没有 Azure 帐户，可以免费创建一个。打开浏览器并访问 [`https://azure.microsoft.com/`](https://azure.microsoft.com/)。在这里，你可以创建一个免费帐户，甚至还能获得 200 美元的信用额度。Azure Web 应用是一种托管服务，可以非常轻松地部署和运行你的 Blazor 应用程序。

我们将使用 Visual Studio 创建发布版本并将其部署到 Azure。创建一个新的托管 Blazor WebAssembly 项目（或 Blazor Server 项目，随你选择）。在部署到 Azure 之前，我们需要将 Azure 帐户添加到 Visual Studio 中。因此，打开“文件” ➤ “帐户设置…”。如图 [15-4] 所示，单击“添加”以添加你的 Azure 帐户。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig4_HTML.jpg](img/469993_3_En_15_Fig4_HTML.jpg)

*图 15-4 添加你的 Azure 帐户*

### 创建发布配置文件

右键单击服务器项目，然后从下拉菜单中选择“发布…”。此时将打开发布向导，其中提供了部署目标选项。如图 [15-5] 所示，选择 Azure。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig5_HTML.jpg](img/469993_3_En_15_Fig5_HTML.jpg)

*图 15-5 部署到 Azure*

单击“下一步”。现在，你将看到部署到 Azure Web 应用、容器或虚拟机的选项，如图 [15-6] 所示。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig6_HTML.jpg](img/469993_3_En_15_Fig6_HTML.jpg)

*图 15-6 Azure 部署选项*

选择“Azure App Service (Windows)”，然后单击“下一步”。随后将显示如图 [15-7] 所示的“选择现有或新建 Azure App Service”对话框。你可以选择现有的 App Service，也可以创建一个新的。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig7_HTML.jpg](img/469993_3_En_15_Fig7_HTML.jpg)

*图 15-7 选择 Azure App Service*

单击“+”按钮以添加新的 Azure App Service。将显示图 [15-8]。输入一个唯一的名称，如果你有多个 Azure 订阅，请选择你的 Azure 订阅，然后创建新的资源组和托管计划。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig8_HTML.jpg](img/469993_3_En_15_Fig8_HTML.jpg)

*图 15-8 创建 App Service 对话框*

资源组将一组 Azure 资源（例如 Web 应用及其数据库）组合在一起，并允许你将它们作为一个整体进行管理和删除。要创建新的资源组，请单击“新建…”并输入新的资源组名称。

托管计划将选择你的站点运行在何种硬件上，以及硬件所在的数据中心。单击“新建…”并输入名称，选择靠近你的数据中心，然后选择免费大小（如图 [15-8] 中所示的 F1），如图 [15-9] 所示。对于你的订阅，每个区域最多可以拥有十个免费托管计划。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig9_HTML.jpg](img/469993_3_En_15_Fig9_HTML.jpg)

*图 15-9 创建托管计划*

再次单击“下一步”，然后选择“发布”选项，如图 [15-10] 所示。另一个选项将使用 `GitHub Actions` 为你设置持续集成和部署，这实际上是一个更好的选择。使用 `GitHub Actions`，每次将新功能推送到仓库时，站点都会自动部署。如果你想了解有关 `GitHub Actions` 的更多信息，请访问 [`https://github.com/features/actions`](https://github.com/features/actions)；如果你更喜欢书籍，可以阅读 [`www.apress.com/gp/book/9781484264638`](http://www.apress.com/gp/book/9781484264638)。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig10_HTML.jpg](img/469993_3_En_15_Fig10_HTML.jpg)

*图 15-10 发布或使用 CI/CD*

选择“完成”。

### 选择发布选项

现在，Visual Studio 将显示发布配置文件，如图 [15-11] 所示，你可以在继续之前更改一些部署选项。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig11_HTML.jpg](img/469993_3_En_15_Fig11_HTML.jpg)

*图 15-11 发布配置文件*

单击“显示所有设置”链接，这将显示发布选项，如图 [15-12] 所示。通过“部署模式”下拉列表，你可以选择本章前面讨论的“框架依赖”或“独立”。请选择“独立”并保存。

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig12_HTML.jpg](img/469993_3_En_15_Fig12_HTML.jpg)

*图 15-12 发布选项*

### 发布应用程序

现在，你可以单击“发布”按钮（如图 [15-11] 右上角所示）。Visual Studio 将生成发布版本并将其部署到 Azure。

发布完成后，将显示如图 [15-13] 所示的提示。单击链接查看发布结果。现在，任何有互联网连接的人都可以欣赏你的作品！

![../images/469993_3_En_15_Chapter/469993_3_En_15_Fig13_HTML.jpg](img/469993_3_En_15_Fig13_HTML.jpg)

*图 15-13 发布完成*

## 摘要

在本章中，我们探讨了如何部署 Blazor 应用程序。对于独立的 Blazor WebAssembly 应用程序，我们只需要一个文件服务器，以便浏览器可以下载 HTML、CSS、JavaScript 和 DLL 文件。作为示例，我们使用了 GitHub 进行部署。请记住设置 HTML 页面中的 `base` 标签，使其与文件下载的位置相匹配。部署 Blazor Server 或 Blazor WebAssembly 托管项目就像部署 ASP.NET Core 站点一样。作为示例，我们将应用程序以 Web 应用的形式部署到了 Azure 上。Visual Studio 处理了大部分工作。即使没有 Visual Studio，我们仍然可以通过命令行创建部署，然后需要将文件上传到服务器。每个托管服务提供商都有自己特定的操作方式。

# 16. 使用 OpenId Connect 保障安全

许多 Web 应用程序需要某种方式来识别用户，即所谓的 *身份验证*。有时这只是为了向用户显示他们之前浏览过的内容，因此我们需要一个身份标识来从服务器获取用户的状态。有时我们需要保护某些资源，即所谓的 *授权*，这些资源可能是个人信息、用户已付费的内容，或者是出于法律要求。在本章中，我们将了解 *OpenId Connect*，以及如何使用它来识别用户并决定当前用户可以执行哪些操作。

## 表示用户

我们先讨论如何表示用户。你可能会认为我们只需要知道用户名，但事实并非如此。我们将用户表示为一组与用户相关的属性集合，其中可以包括用户名，也可以包括年龄、所属部门等信息。我们称之为 *基于声明的安全性*。有些声明可以表示用户能做什么，这些被称为角色。例如，一条声明可以表明该用户拥有管理员角色，这样我们的软件只需检查角色而不是用户名。用户可以在组织内调动，届时你只需更改角色声明，就能增减用户在软件中的操作权限。

## 使用基于声明的安全性

*基于声明的安全性* 使用 *令牌* 来表示用户，该令牌是与用户相关的一系列 *声明* 的集合。声明代表关于用户的陈述，例如，一条声明可能是用户的名字叫 Peter。在现实生活中，我们也有令牌；例如，你的护照就是令牌的一个很好的例子，其中包含国籍、姓名、出生日期等声明。如果令牌只有这些内容，那它们将毫无价值，因为任何人都可以伪造令牌。为什么机场安检人员会信任你的护照？因为它是由 *可信方*（也称为 *身份提供者*）签发的。就我而言，机场安检人员信任我护照上的声明，因为它是由比利时政府签发的。护照使用各种巧妙的防伪措施（如全息图）来增加伪造通行护照的难度。计算机使用的令牌也以同样的方式运作：它们由可信方签发，可信方使用数字签名，以便 *依赖方*（应用程序）可以验证该令牌是否由应用程序所知晓的可信方签发。当然，身份提供者需要某种方式来验证用户的真实身份。他们可以使用任何他们想要的方式，比如用户名和密码组合，或者需要插入读卡器的智能卡。整个过程见图 16-1。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig1_HTML.png](img/469993_3_En_16_Fig1_HTML.png)

**图 16-1**  
身份验证过程

关于令牌的另一个方面是，一旦用户收到令牌，就可以反复使用它，而无需返回身份提供者。当然，这需要有一个限制，这就是为什么令牌有一个有效期，超过有效期后，用户将需要获取新令牌。我的护照是几年前签发的，但在到期之前我仍然可以使用它。之后我将不得不回到市政厅办理新护照。当然，软件令牌不会持续那么久，因为通过网络获取新令牌很容易。

## 理解令牌序列化

令牌在网络上是如何序列化的？使用 REST 的现代应用程序采用 *JSON Web 令牌*（*JWT*）开放标准。这使我们能够以 JSON 对象的形式安全地传输令牌。

JWT 令牌被序列化为一个 base-64 编码的字符串，每个令牌由三部分组成：一个头部、一个包含声明的负载，以及一个签名。清单 16-1 显示了一个序列化后的令牌示例。

```
```

# JWT 令牌解析

eyJhbGciOiJSUzI1NiIsImtpZCI6InVibTdLa1BjQXZ5Z0NXYlR1djRVQWciLCJ0eXAiOiJKV1QifQ.eyJuYmYiOjE2MjY5NTIzMDAsImV4cCI6MTYyNjk1MjYwMCwiaXNzIjoiaHR0cHM6Ly9sb2NhbGhvc3Q6NTAwMCIsImF1ZCI6ImJsYXpvciIsImlhdCI6MTYyNjk1MjMwMCwiYXRfaGFzaCI6Ik9oMFRJdXExZVh6S2pDaXExdVpKdGciLCJzX2hhc2giOiJOaWwwcmllZzUwdlBTdU45TVNnTzl3Iiwic2lkIjoibXBqODROWkdNa0lORGtXUWgwR0FNQSIsInN1YiI6IjZkOTY4NjIxLTI3ZTAtNDZkYS1iNzNiLTlkNWNjODc4ZGIwYSIsImF1dGhfdGltZSI6MTYyNjk1MjI5OSwiaWRwIjoibG9jYWwiLCJhbXIiOlsicHdkIl19.f0Rm_sVFlwc2PnJwFmufrDLY9h1HJ6VnejdouMKhMYOwfyKLukUa6D3Zum5gRw-4jJQvevaBQe5dGFmZzN24nS8bzTOC3UxSLUTtdNIajiQ5SpHOdkuM5HDO9A0mdKygy5MizAsXTiClOymXFXun-gS1YfM2mezrvjJbhgY-gRAxCyOnnPaIDs1M6gQ_zMuyblwznj5ovo-Hh_tWD3qHE_ttEsDJe6KR9aM1-Qyz87sKn-wL_oo6DKiyCimG_y6qe27hjmuSg-B5BDOeOUEaHEpSHXwrdJCTuYAY88Jx2k5W_fDnqwWPFx9Yvtkycp-nrBoOlbs0EzByj8QHOCoTBg

**清单 16-1**
一个序列化后的令牌

这个令牌不可直接阅读，但使用类似 [`https://jwt.io`](https://jwt.io) 的工具，你可以轻松查看令牌的内容。通过查看可以发现，该令牌包含以下头部信息，包括令牌类型（`JWT`）和签名算法：

```json
{
  "alg": "RS256",
  "kid": "ubm7KkPcAvygCWbTuv4UAg",
  "typ": "JWT"
}
```

通常，你应该忽略头部，但负载中包含以下声明：

```json
{
  "nbf": 1626952300,
  "exp": 1626952600,
  "iss": "https://localhost:5000",
  "aud": "blazor",
  "iat": 1626952300,
  "at_hash": "Oh0TIuq1eXzKjCiq1uZJtg",
  "s_hash": "Nil0rieg50vPSuN9MSgO9w",
  "sid": "mpj84NZGMkINDkWQh0GAMA",
  "sub": "6d968621-27e0-46da-b73b-9d5cc878db0a",
  "auth_time": 1626952299,
  "idp": "local",
  "amr": [
    "pwd"
  ]
}
```

**颁发者**声明（`iss`）表明该令牌是由我的开发身份提供者签发的，其 URL 为 `https://localhost:5000`；**生效时间**声明（`nbf`）与**过期时间**声明（`exp`）共同限定了该令牌的有效期。**受众**声明（`aud`）表明此令牌是面向名为 Blazor 的应用程序的。最后，**主体**声明（`sub`）包含当前用户的唯一标识符。令牌中还有许多其他官方声明，你可以在 IANA JSON Web 令牌注册表网站 [`www.iana.org/assignments/jwt/jwt.xhtml`](http://www.iana.org/assignments/jwt/jwt.xhtml) 上找到它们的含义。令牌的负载部分未加密，因此绝对不要在此处包含敏感信息！签名允许我们的软件检查令牌是否被修改过，同样，你应该忽略签名部分（但我们的软件不会忽略！）。

# .NET 中的声明表示

那么，在 .NET 中声明是如何表示的呢？从一开始，微软就为我们提供了两个用于表示用户的接口：`IPrincipal` 和 `IIdentity`。

`IPrincipal` 接口表示当前用户的安全上下文，包括用户标识（`IIdentity` 接口）和角色。它由 `ClaimsPrincipal` 类实现，该类在其 `Claims` 属性中包含一组 `Claim` 实例。我们的代码将使用 `ClaimsPrincipal` 实例来检查用户是否持有某个声明。例如，我们可以使用清单 16-2 中的实现来检索用户的名称。这里，我们使用 `AuthenticationState` 类（后面会详细介绍）及其 `User` 属性（类型为 `ClaimsPrincipal`）。`ClaimsPrincipal` 类具有 `FindFirst` 方法，该方法将搜索 `Claims` 集合并返回具有给定键的声明，如果没有具有给定键的声明则返回 `null`。这里，我使用 `ClaimTypes` 类，它包含大多数标准声明的名称。

```csharp
Claim givenNameClaim =
    authState.User.FindFirst(ClaimTypes.GivenName);
```

**清单 16-2**
从 `ClaimsPrincipal` 检索用户的名称

# OpenId Connect

OpenId Connect 是一种标准协议，允许我们保护应用程序，包括网站、移动应用程序、服务器和桌面应用程序。由于应用程序类型的差异，OpenId Connect 描述了多种流程，例如资源所有者密码凭证、客户端凭证、隐式、授权码和混合流程。对于 Blazor，我们将使用混合流程和授权码流程。

## 理解 OpenId Connect 混合流程

在 Blazor Server 中，我们将使用混合流程，因此让我们回顾一下该流程的工作原理，如图 16-2 所示。图 16-2 显示了身份提供者、我们的 Blazor Server 应用程序以及使用浏览器的用户。当我们查看 Blazor WebAssembly 时，我们将回顾授权码流程。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig2_HTML.jpg](img/469993_3_En_16_Fig2_HTML.jpg)

Figure 16-2
The OpenId Connect Hybrid Flow

当尚未经过身份验证的用户访问受保护资源（步骤 1）时，Blazor Server 将返回 HTTP 重定向结果（步骤 2），这将使浏览器访问身份提供者（也称为授权服务器）。该 URL 包含有关客户端（`ClientId` 和 `ClientSecret`）的凭证信息以及重定向 URI。身份提供者通过其 `ClientId` 识别客户端应用程序，并验证重定向 URI 是否与其注册的客户端重定向 URI 列表匹配。然后，身份提供者将向用户显示某种登录界面（步骤 3），例如输入用户名和密码。身份提供者可以自由决定此登录过程的工作方式，成功登录后，身份提供者将向浏览器返回 HTTP 重定向（步骤 4），使浏览器访问重定向 URI（Blazor Server 应用程序），请求中包含代码和身份令牌。然后 Blazor 应用程序处理重定向 URI，身份令牌被转换为 `ClaimsPrincipal`，用户即通过身份验证。Blazor 应用程序还负责存储 `ClaimsPrincipal`，对于 Blazor Server，这通过将 `ClaimsPrincipal` 存储在 cookie 中来完成，以便下一个包含该 cookie 的请求可以再次反序列化它。目前我们不需要代码，但稍后会用到。

几点说明：身份提供者只会将令牌发送到已知的重定向 URI，因此这些 URI 必须在身份提供者处注册。这可以防止未知方（黑客！）劫持请求。当你部署应用程序时，不要忘记在身份提供者中注册新的重定向 URI。可以注册多个重定向 URI，因此你可以在本地继续开发，并使用相同的身份提供者在生产环境中运行应用程序。

## 身份提供者

有许多身份提供者。例如，Microsoft Azure Active Directory、Google、Facebook 等。每个身份提供者都有自己的 UI，但只要它们使用 OpenID Connect，实现就遵循相同的原则。这里，我想使用 IdentityServer4（[www.identityserver.com/](http://www.identityserver.com/)），它允许你免费构建自己的身份提供者（但 IdentityServer4 用于商业用途不是免费的）。这些人也需要吃饭！

## 使用 IdentityServer4 实现身份提供者

让我们首先创建将用作身份提供者的项目，使用 IdentityServer4。创建一个新的 AspNet .NET Core Web App 项目，并将其命名为 `IdentityProvider`。

修改 `launchSettings.json` 中的端口，如清单 16-3 所示。我们的身份提供者需要在另一个 URI 上运行，更改端口是最简单的方法。这里，我们将使用 HTTPS 端口 5011。

```json
{
  ...
  "profiles": {
    "IdentityProvider": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "https://localhost:5011;http://localhost:5010",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    ...
  }
}
```

Listing 16-3
Changing the Port

使用 NuGet 添加最新稳定版本的 IdentityServer4，或者如清单 16-4 所示直接修改项目文件。

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="IdentityServer4" Version="4.1.2" />
  </ItemGroup>
</Project>
```

Listing 16-4
Use NuGet to Add IdentityServer4

通过修改 `Startup` 类的 `ConfigureServices` 方法来配置 IdentityServer 的依赖注入，如清单 16-5 所示。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddIdentityServer();
}
```

Listing 16-5
Configuring Dependency Injection

并在 ASP.NET 管道中使用 IdentityServer，通过 `Configure` 方法，如清单 16-6 所示。

```csharp
public void Configure(IApplicationBuilder app,
    IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    app.UseIdentityServer();
}
```

Listing 16-6
Adding IdentityServer to the Pipeline

IdentityServer4 可以使用数据库或内存配置进行配置。我们将使用后者，因为它更适合学习和实验。在项目中的 `Program.cs` 旁边添加一个名为 `Config` 的新类。这个 `Config` 类将包含 IdentityServer4 的配置。

首先，我们需要几个用户，因此添加清单 16-7 中的 `GetUsers` 方法。我们使用 IdentityServer 的 `TestUser` 类，它允许我们设置 `SubjectId` 唯一键、`Username`、`Password` 和 `Claims`。我们还添加了几个属于“Profile”范围的标准化标识声明。范围用于将一组声明分组，并可以在身份验证过程中请求。

```csharp
public static List<TestUser> GetUsers()
    => new List<TestUser>
    {
        new TestUser
        {
            SubjectId = "{223C9865-03BE-4951-8911-740A438FCF9D}",
            Username = "peter@u2u.be",
            Password = "u2u-secret",
            Claims = new List<Claim>
            {
                new Claim("given_name", "Peter"),
                new Claim(JwtClaimTypes.Name, "Peter Himschoot"),
                new Claim("family_name", "Himschoot"),
            }
        },
        new TestUser
        {
            SubjectId = "{34119795-78A6-44C2-B128-30BFBC29139D}",
            Username = "student@u2u.be",
            Password = "u2u-secret",
            Claims = new List<Claim>
            {
```

## Listing 16-7: Adding Users to IdentityServer

```csharp
new Claim("given_name", "Student"),
new Claim(JwtClaimTypes.Name, "Student Blazor"),
new Claim("family_name", "Blazor"),
```

下一步，我们需要通过 `GetIdentityResources` 方法添加几个身份资源（参见代码清单 16-8）。这些资源将映射到一些作用域（`scope`），让我们能够从配置中获取特定的声明（`claim`）。作用域用于对声明进行分组，并提供一种便捷的方式来请求声明。`OpenId` 方法让我们能够获取主体 ID（`sid`），即当前用户的唯一标识；`Profile` 方法则让我们能够获取与用户相关的声明，例如 `given_name` 和 `family_name`。

## 代码清单 16-8：添加身份资源

```csharp
public static IEnumerable GetIdentityResources()
    => new List
    {
        new IdentityResources.OpenId(),
        new IdentityResources.Profile(),
    };
```

我们还需要添加身份提供程序将支持的客户端应用程序。目前我们只有一个客户端，因此按照代码清单 16-9 实现 `GetClients` 方法。在这里，我们添加了 `ClientId` 和 `ClientSecrets`，客户端将使用它们进行身份验证。我们将使用之前描述的 `Hybrid` 流程，并将 `RedirectUris` 设置为包含客户端的 URI。我们还需要配置客户端应用程序将获得哪些作用域。默认会提供 `Profile` 和 `OpenId` 作用域，但后续我们会添加更多作用域，显式列出它们并无坏处。

## 代码清单 16-9：添加客户端

```csharp
public static IEnumerable GetClients()
    => new List
    {
        new Client
        {
            ClientName = "Blazor Server",
            ClientId = "BlazorServer",
            AllowedGrantTypes = GrantTypes.Hybrid,
            RedirectUris = new List{
                "https://localhost:5001/signin-oidc"
            },
            RequirePkce = false,
            AllowedScopes = {
                IdentityServerConstants.StandardScopes.OpenId,
                IdentityServerConstants.StandardScopes.Profile
            },
            ClientSecrets = { new Secret("u2u-secret".Sha512()) },
            RequireConsent = true
        }
    };
```

现在我们可以像代码清单 16-10 那样完成配置。在这里，我们添加了用户、身份资源和客户端。此外，我们还需要一个有效的证书用于签名。在开发阶段，可以使用 `AddDeveloperSigningCredentials`。进入生产环境后，你需要获得有效的证书并使用 `AddSigningCredentials` 方法。

## 代码清单 16-10：添加用户、身份资源和客户端

```csharp
public void ConfigureServices(IServiceCollection services)
    => services.AddIdentityServer()
        .AddInMemoryIdentityResources(
            Config.GetIdentityResources())
        .AddTestUsers(Config.GetUsers())
        .AddInMemoryClients(Config.GetClients())
        .AddDeveloperSigningCredential();
```

如果你愿意，现在就可以运行身份提供程序。但只有完成下一步之后，你才会看到任何用户界面。`IdentityServer4` 会在控制台中输出日志，例如：

```
info: IdentityServer4.Startup[0]
      Starting IdentityServer4 version 4.1.2+997a6cdd643e46cd5762b710c4ddc43574cbec2e
info: IdentityServer4.Startup[0]
      You are using the in-memory version of the persisted grant store. This will store consent decisions, authorization codes, refresh and reference tokens in memory only. If you are using any of those features in production, you want to switch to a different store implementation.
info: IdentityServer4.Startup[0]
      Using the default authentication scheme idsrv for IdentityServer
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:5011
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5010
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: C:\Code\GitHub\Microsoft.Blazor.3rd\Ch16\Blazor.OpenIdConnect\src\IdentityProvider
```

## 向身份提供程序添加登录 UI

当用户希望登录到身份提供程序时，身份提供程序会向用户展示一个登录界面。`IdentityServer4` 自带内置 UI，因此我们将它添加到 `IdentityProvider` 项目中。使用 `dotnet` CLI 可以非常轻松地完成所有安装。

从项目文件夹中执行以下命令，即可通过 `dotnet` CLI 安装所有文件：

```bash
dotnet new -i identityserver4.templates
dotnet new is4ui
```

这将安装两个新文件夹（`QuickStart` 和 `Views`），同时还会在 `wwwroot` 文件夹中安装一些 CSS 和脚本文件。

当然，我们需要在 `IdentityProvider` 项目中添加对 MVC 的支持，以便它能渲染登录和同意页面。在 `ConfigureServices` 方法中添加对控制器和视图的支持，如代码清单 16-11 所示。

## 代码清单 16-11：为 MVC 配置服务

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddIdentityServer()
        .AddInMemoryIdentityResources(
            Config.GetIdentityResources())
        .AddTestUsers(Config.GetUsers())
        .AddInMemoryClients(Config.GetClients())
        .AddDeveloperSigningCredential();

    services.AddControllersWithViews();
}
```

然后在管道中使用代码清单 16-12 中的中间件。

## 代码清单 16-12：配置管道

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.UseStaticFiles();
    app.UseRouting();
    app.UseIdentityServer();
    app.UseAuthorization();
```

app.UseEndpoints(endpoints =>
{
    endpoints.MapDefaultControllerRoute();
});
```

代码清单 16-12：添加 MVC 中间件

运行应用程序将显示如图 16-3 所示的用户界面。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig3_HTML.jpg](img/469993_3_En_16_Fig3_HTML.jpg)

图 16-3：身份服务器主页

点击第二个链接（查看声明）；系统会要求你登录（使用代码清单 [16-7] 中的某个用户），之后会显示声明，如图 16-4 所示。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig4_HTML.png](img/469993_3_En_16_Fig4_HTML.png)

图 16-4：显示用户的声明

## 理解用户同意

OpenID Connect 用于对用户进行身份验证，也用于允许一个应用程序访问另一个应用程序的资源。例如，Facebook 利用它来允许第三方应用程序将 Facebook 的身份提供程序用作身份验证机制，然后在你的 Facebook 页面上发布内容。当用户首次登录时，身份提供程序应告知用户应用程序将使用哪些声明，用户随后可以决定允许哪些声明。IdentityServer4 的默认 UI 如图 16-5 所示。它列出应用程序能够访问的个人信息，以及应用程序可以代表用户访问的任何 API。用户可以选择取消勾选任何不愿共享的声明，然后点击“是的，允许”按钮。下次身份提供程序不会再询问这个问题，因为这些信息已由身份提供程序存储。由于我们是在内存中运行 IdentityServer4，每次重新运行 IdentityProvider 项目时，我们都会被询问同意。代码清单 [16-9] 已启用了用户同意功能；在开发过程中，你可以通过取消勾选某些声明来临时测试，观察应用程序在缺少这些声明时的反应。如果你觉得开发期间的用户同意功能令人厌烦，可以随意禁用它。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig5_HTML.jpg](img/469993_3_En_16_Fig5_HTML.jpg)

图 16-5：用户同意界面

## 使用混合流保护 Blazor Server 应用程序

现在我们有了自己的身份提供程序，就可以构建一个 Blazor Server 应用程序并对其进行安全保护。后续我们也会对 Blazor WebAssembly 做同样的操作。

在现有解决方案中添加一个新的 Blazor Server 应用程序，并将其命名为 `Blazor.Server.OpenIdConnect`。如果你使用的是 Visual Studio，请将“身份验证类型”保留为 `None`。这将生成一个不含任何身份验证组件的项目。在下一章关于将 OpenId Connect 与 Blazor WebAssembly 结合使用的内容中，你将采用一种更实用的方法，通过将“身份验证类型”设置为 `Individual Accounts` 来为你生成身份验证组件。

### 向 Blazor Server 添加 OpenId Connect

将 `Microsoft.AspNetCore.Authentication.OpenIdConnect` 包添加到 `Blazor.Server.OpenIdConnect` 项目中。

现在，将清单 16-13 添加到 Blazor Server 项目的 `Startup` 类的 `ConfigureServices` 方法中。这会指示身份验证中间件检索 `ClaimsPrincipal` 并将其存储在 Cookie 中，同时将其用作 `DefaultScheme`。你还可以在此处配置 Cookie 的名称和有效期，但我们使用默认值。我们还要告诉中间件：当用户尚未通过身份验证时，应通过 `DefaultChallengeScheme` 属性使用 OpenId Connect。

```csharp
services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie(CookieAuthenticationDefaults.AuthenticationScheme);
```

清单 16-13 配置身份验证

接下来，我们应该在 `Configure` 方法中添加身份验证/授权中间件，如清单 16-14 所示。

```csharp
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
```

清单 16-14 添加身份验证中间件

我们还需要告诉 OpenId Connect 中间件：当没有包含 `ClaimsPrincipal` 的有效 Cookie 时，它应该去哪里。因此，在 `AddCookie` 方法之后，立即将清单 16-15 添加到 `ConfigureServices` 方法中。在这里，我们将 `Authority` 属性设置为身份提供程序的 URL（运行在 5011 端口），并传入我们在清单 16-9 中配置的客户端的 `ClientId` 和 `ClientSecret`。我们还告诉它使用混合流（`code id_token`），并且它应该从 UserInfo 端点获取配置文件声明（例如 `given_name`），这将使初始 ID 令牌更小。

```csharp
.AddOpenIdConnect(OpenIdConnectDefaults.AuthenticationScheme,
options =>
{
    options.SignInScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.Authority = "https://localhost:5011";
    options.ClientId = "BlazorServer";
    options.ClientSecret = "u2u-secret";
    // 当设置为 code 时，中间件将使用 PKCE 保护
    options.ResponseType = "code id_token";
    // 建议始终在流程中从 UserInfoEndpoint 获取声明
    options.GetClaimsFromUserInfoEndpoint = true;
});
```

清单 16-15 配置 OpenId Connect

### 在 Blazor Server 中实现授权

在运行应用程序之前，我们还应该保护其中一个资源；否则就没有必要使用身份提供程序进行身份验证。但首先我们需要了解 Blazor 中如何使用 `AuthenticationState` 和 `AuthenticationStateProvider` 类来进行身份验证。`AuthenticationState` 类允许通过类型为 `ClaimsPrincipal` 的 `User` 属性访问当前用户的声明，而 `AuthenticationStateProvider` 抽象了检索当前 `AuthenticationState` 的方式，因为该过程在 Blazor Server 和 Blazor WebAssembly 中有所不同。因此，如果你希望 Blazor 组件同时适用于 Blazor Server 和 Blazor WebAssembly，则应该始终在这些组件中使用 `AuthenticationStateProvider`。清单 16-16 包含了一个很好的示例，说明了如何做到这一点。在 Blazor Server 中，用户的 `ClaimsPrincipal` 存储在 `HttpContext.User` 属性中，因此 `AuthenticationStateProvider` 会从那里检索它。

让我们更新 `Index` 组件以显示当前用户的声明列表。添加一个名为 `Index` 的新类作为代码隐藏类（即使用 `Index.razor.cs` 文件名），并按照清单 16-16 中的方式实现它。在这里，我们使用通过依赖注入接收的 `AuthenticationStateProvider`，并调用其异步方法 `GetAuthenticationStateAsync`。当我们收到非空的 `AuthenticationState` 实例时，我们会设置 `Claims` 和 `UserName` 属性，以便在组件中使用。

```csharp
using Microsoft.AspNetCore.Components;
```

## 在组件中使用 AuthenticationState

```csharp
using Microsoft.AspNetCore.Components.Authorization;
using System.Collections.Generic;
using System.Linq;
using System.Security.Claims;
using System.Threading.Tasks;

namespace Blazor.Server.OpenIdConnect.Pages
{
    public partial class Index
    {
        [Inject]
        public AuthenticationStateProvider AuthenticationStateProvider { get; set; }

        private IEnumerable<Claim> Claims { get; set; }

        public string UserName { get; set; } = "Unknown";

        protected override async Task OnInitializedAsync()
        {
            AuthenticationState authState = await AuthenticationStateProvider.GetAuthenticationStateAsync();
            if (authState is not null)
            {
                Claims = authState.User.Claims;
                Claim givenNameClaim = authState.User.FindFirst("given_name");
                if (givenNameClaim is not null)
                {
                    UserName = givenNameClaim.Value;
                }
            }
        }
    }
}
```

清单 16-16

按清单 16-17 更新 `Index` 组件的标记。在这里，我们显示 `UserName` 属性，并遍历每个 `Claim` 进行显示。我们还使用 `Authorize` 特性保护了 `Index` 组件，因此只有经过身份验证的用户才能看到它。

```razor
@page "/"
@attribute [Authorize]

Hello, world!
Welcome @UserName

@if (Claims is not null)
{
    foreach (Claim claim in Claims)
    {
        @claim.Type - @claim.Value
    }
}
```

清单 16-17

## 更新 App 组件

但等等，还有更多内容。我们需要路由来检查 `Authorize` 特性，因此还需要对路由进行同样的修改。在我们的应用程序中，`App` 组件包含了路由器。当我们想要将用户重定向到身份提供者以便其登录时，需要使用 `AuthorizeRouteView` 这个模板化组件。它有一个 `NotAuthorized` 属性，允许我们在用户未被授权查看受保护组件时显示一些用户界面。按照代码清单 16-18 所示更新 `App` 组件。首先，将 `Router` 组件包裹在一个 `CascadingAuthenticationState` 组件中，该组件会以级联参数的形式提供当前的 `AuthenticationState`。`AuthorizeRouteView` 需要这个组件。在 `AuthorizeRouteView` 的 `NotAuthorized` 属性中，首先检查用户是否已经通过身份验证。如果尚未通过验证，则使用 `RedirectToLogin` 组件（稍后添加）将用户重定向到身份提供者以便登录。否则，表示用户试图访问一个自身无权使用的受保护资源，因此显示一个未授权的用户界面。

```razor
@if (!context.User.Identity.IsAuthenticated)
{
    <RedirectToLogin />
}
else
{
    <p>您无权访问此资源。</p>
}
```

代码清单 16-18

## 添加 RedirectToLogin 组件

接下来，我们看看如何将用户重定向到身份提供者并再重定向回来。添加一个名为 `RedirectToLogin` 的新组件，内容如代码清单 16-19 所示。这个 Blazor 组件会指示浏览器导航到登录页面。我们当前运行的是 Blazor Server 应用程序，因此需要指示 ASP.NET 应用程序执行登录操作，这需要绕一些弯路。

```razor
@inject NavigationManager Navigation

@code {
    protected override void OnInitialized()
    {
        Navigation.NavigateTo(
            $"/login?returnUrl={Uri.EscapeDataString(Navigation.Uri)}");
    }
}
```

代码清单 16-19

## 创建登录页面

添加一个新的 Razor 页面（**不是** Razor 组件！），命名为 `Login.cshtml`。按照代码清单 16-20 补全其标记，按代码清单 16-21 补全其模型。它的主要目的是使用 OpenId Connect 中间件将浏览器重定向到身份提供者。实现方式是返回一个 `Challenge` `ActionResult`，并传递 OpenId Connect 选项和重定向 URI，这样在用户成功通过身份验证后，就能回到受保护的组件。如果用户已经通过身份验证，则会立即重定向回 `redirectUri`。

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using System.Threading.Tasks;

namespace Blazor.Server.OpenIdConnect
{
    public class LoginModel : PageModel
    {
        public async Task OnGetAsync(string redirectUri)
        {
            // 仅用于消除编译器警告
            await Task.CompletedTask;

            if (string.IsNullOrWhiteSpace(redirectUri))
            {
                redirectUri = Url.Content("~/");
            }

            // 如果用户已登录，可直接重定向...
            if (HttpContext.User.Identity.IsAuthenticated)
            {
                Response.Redirect(redirectUri);
            }

            return Challenge(
                new AuthenticationProperties
                {
                    RedirectUri = redirectUri
                },
                OpenIdConnectDefaults.AuthenticationScheme);
        }
    }
}
```

代码清单 16-21

```razor
@page
@model Blazor.Server.OpenIdConnect.LoginModel
@{
}
```

# Blazor Server 身份验证流程与组件使用

代码清单 16-20  
添加 `Login.cshtml` Razor 页面

让我们一步步梳理身份验证过程。首先，启动 `IdentityProvider` 项目；接着，启动 `Blazor.Server.OpenIdConnect` 项目。

**注意**  
请务必始终启动 `IdentityProvider` 项目；在 Visual Studio 中最简单的方法是设置多个启动项目。

在浏览器中打开 `localhost:5001` URL 的标签页，打开浏览器调试器的“网络”选项卡，再次导航到 `https://localhost:5001` 以获取全新的网络日志。您应该会看到图 16-6。这显示了访问 Index 页面（第一行）会重定向到登录页面（第二行），然后中间件会重定向到身份提供者（第三行），身份提供者再显示其登录页面（第四行）。如果您的浏览器直接显示了 Index 组件，请清除 Cookie 后重试。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig6_HTML.jpg](img/469993_3_En_16_Fig6_HTML.jpg)

图 16-6  
重定向到身份提供者

完成登录过程后，您会被重定向到 Blazor Server 的 `signin-oidc` URL，该 URL 由 OpenId Connect 中间件处理。这个中间件会将身份令牌转换为 `ClaimsPrincipal`，然后重定向到最初发起登录过程的原始 URI。Cookie 中间件会将 `ClaimsPrincipal` 序列化为一个 Cookie（实际上由于 Cookie 长度限制，可能会使用多个 Cookie）。然后浏览器会处理原始 URI，并将 Cookie 转换回 `ClaimsPrincipal`，因为此时用户已经通过身份验证，所以能够访问 Index 组件。

在浏览器的调试器中选择 `signin-oidc` URL 并向下滚动。您会看到它返回了代码和身份令牌，如图 16-7 所示。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig7_HTML.jpg](img/469993_3_En_16_Fig7_HTML.jpg)

图 16-7  
接收代码和 ID 令牌

可以通过复制该值来检查 id 令牌，然后在另一个浏览器标签页中打开 [`https://jwt.io`](https://jwt.io)，粘贴该值，如图 16-8 所示。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig8_HTML.png](img/469993_3_En_16_Fig8_HTML.png)

图 16-8  
使用 jwt.io 检查令牌

恭喜！您已经成功地为 Blazor Server 应用程序添加了身份验证。

## 使用 AuthorizeView

我们来添加一些用户界面，以便用户能够显式地登录和注销。当然，当用户尚未通过身份验证时，只应显示“登录”链接；否则只显示“注销”链接。为此，Blazor 提供了 `AuthorizeView` 模板化组件，它有三个属性：`Authorized`、`NotAuthorized` 和 `Authorizing`，分别用于在用户已授权、未授权和授权过程中呈现用户界面。我们可以使用它来修改导航菜单，在用户未授权时显示“登录”链接，在已授权时显示正常的页面链接以及一个额外的“注销”链接，如代码清单 16-22 所示。请注意，`AuthorizeView` 需要一个 `CascadingAuthenticationState`，我们在 `App` 组件中已经添加了。

```razor
<AuthorizeView>
    <Authorized>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="logout">
                <span class="oi oi-account-logout" aria-hidden="true"></span> 注销
            </NavLink>
        </li>
        <!-- 其他正常链接 -->
    </Authorized>
    <NotAuthorized>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="login">
                <span class="oi oi-account-login" aria-hidden="true"></span> 登录
            </NavLink>
        </li>
    </NotAuthorized>
</AuthorizeView>
```

代码清单 16-22  
修改 `NavMenu` 组件

我们已经有了一个登录 Razor 页面，但还需要一个注销页面。再次添加一个新的 Razor 页面（**不是** Razor 组件），命名为 `Logout.cshtml`。按照代码清单 16-23 更新 `LogoutModel`。这里返回一个 `SignOutResult`，它将导致中间件执行注销操作。涉及两个中间件（Cookie 和 OpenIdConnect），因此需要将两者都作为 `authenticationSchemes` 参数传递。

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

namespace Blazor.Server.OpenIdConnect
{
    public class LogoutModel : PageModel
    {
        public async Task OnGetAsync()
        {
            await Task.CompletedTask;
            var authenticationProperties = new AuthenticationProperties
            {
                RedirectUri = Url.Content("~/")
            };
            await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme, authenticationProperties);
            await HttpContext.SignOutAsync(OpenIdConnectDefaults.AuthenticationScheme, authenticationProperties);
        }
    }
}
```

代码清单 16-23  
注销页面的模型

## 添加和删除声明

让我们为用户添加另一个声明；假设我们需要知道用户的地址。首先，我们需要在身份提供者中添加一个作用域（scope），然后在客户端中请求该作用域。首先，如清单 16-27 所示，为每个用户添加地址声明。

```csharp
public static List<TestUser> GetUsers()
=> new List<TestUser>
{
    new TestUser
    {
        SubjectId = "{223C9865-03BE-4951-8911-740A438FCF9D}",
        Username = "peter@u2u.be",
        Password = "u2u-secret",
        Claims = new List<Claim>
        {
            new Claim("given_name", "Peter"),
            new Claim(JwtClaimTypes.Name, "Peter Himschoot"),
            new Claim("family_name", "Himschoot"),
            new Claim("address", "Melle"),
        }
    },
    new TestUser
    {
```

# 清单 16-27 为用户添加额外声明

```csharp
SubjectId = "{34119795-78A6-44C2-B128-30BFBC29139D}",
Username = "student@u2u.be",
Password = "u2u-secret",
Claims = new List<Claim>
{
    new Claim("given_name", "Student"),
    new Claim(JwtClaimTypes.Name, "Student Blazor"),
    new Claim("family_name", "Blazor"),
    new Claim("address", "Zellik"),
}
```

现在，我们需要在 `GetIdentityResources` 方法中添加一个用于地址的新作用域（使用 `IdentityResource`），如清单 16-28 所示。

```csharp
public static IEnumerable<IdentityResource> GetIdentityResources()
=> new List<IdentityResource>
{
    new IdentityResources.OpenId(),
    new IdentityResources.Profile(),
    new IdentityResources.Address(),
};
```

# 清单 16-28 为地址添加 IdentityResource

并且我们应该为客户端应用程序允许该作用域，如清单 16-29 所示。

```csharp
public static IEnumerable<Client> GetClients()
=> new List<Client>
{
    ...
    AllowedScopes = {
        IdentityServerConstants.StandardScopes.OpenId,
        IdentityServerConstants.StandardScopes.Profile,
        IdentityServerConstants.StandardScopes.Address
    },
    ...
};
```

# 清单 16-29 为客户端允许地址作用域

现在，我们可以通过在客户端应用程序中添加地址作用域来请求该声明，如清单 16-30 所示。

```csharp
.AddOpenIdConnect(OpenIdConnectDefaults.AuthenticationScheme,
    options =>
    {
        ...
        // We should add mappings for additional claims
        // (not openid and profile)
        options.Scope.Add("address");
    });
```

# 清单 16-30 请求地址作用域

运行应用程序会显示该声明已返回给客户端。我们可以在 IdentityServer4 的日志中看到这一点（应该在 IdentityProvider 应用程序的控制台中很容易找到）：

```
info: IdentityServer4.ResponseHandling.UserInfoResponseGenerator[0]
Profile service returned the following claim types: given_name name family_name address
```

但是，我们不会在 Index 组件中找到地址声明。为什么？因为我们需要使用 `ClaimActions` 显式映射这个额外声明。

将清单 16-31 添加到 Blazor Server 的 `Startup` 类的 `ConfigureServices` 方法中。`MapUniqueJsonKey` 将从 JWT 中检索地址并创建地址声明。`DeleteClaims` 方法将删除 `sid` 和 `s_hash` 声明。

```csharp
options.Scope.Add("address");
options.ClaimActions
    .MapUniqueJsonKey("address", "address");
options.ClaimActions
    .DeleteClaims("sid", "s_hash");
```

# 清单 16-31 使用 ClaimActions 添加和删除声明

运行应用程序并再次登录（！）将显示地址声明。

## 启用基于角色的安全性

目前，我们拥有一些声明可以识别用户。我们有用户的姓名和地址。但是，如果我们希望保护应用程序的某些部分，只允许特定用户访问，该怎么办？是否应该检查一长串用户名？不，在这种情况下，我们将定义多个角色，为部分用户分配这些角色，并且仅当用户拥有特定角色时才允许访问。这就是所谓的*基于角色的访问控制*（*RBAC*）。

首先，如清单 16-32 所示，为每个用户添加一些角色声明。这里，Peter 将拥有 admin 角色，而 Student 将拥有 tester 角色。

```csharp
new TestUser
{
    ...
    Claims = new List<Claim>
    {
        new Claim("given_name", "Peter"),
        new Claim(JwtClaimTypes.Name, "Peter Himschoot"),
        new Claim("family_name", "Himschoot"),
        new Claim("address", "Melle"),
        new Claim("role", "admin"),
    }
},
new TestUser
{
    ...
    Claims = new List<Claim>
    {
        new Claim("given_name", "Student"),
        new Claim(JwtClaimTypes.Name, "Student Blazor"),
        new Claim("family_name", "Blazor"),
        new Claim("address", "Zellik"),
        new Claim("role", "tester"),
    }
}
```

# 清单 16-32 添加用户角色

这也意味着我们需要添加一个 roles 作用域，因此更新 `GetIdentityResources` 方法，如清单 16-33 所示。这也说明了如何添加自定义的 `IdentityResource`。`displayName` 属性用于用户同意界面。

```csharp
public static IEnumerable<IdentityResource> GetIdentityResources()
=> new List<IdentityResource>
{
    new IdentityResources.OpenId(),
    new IdentityResources.Profile(),
    new IdentityResources.Address(),
    new IdentityResource(name: "roles",
        displayName: "User role(s)",
        userClaims: new List<string> { "role" }),
};
```

# 清单 16-33 添加 roles 作用域

在我们的客户端配置中，添加 `roles` 作用域，如清单 16-34 所示。

```csharp
new Client
{
    ClientName = "Blazor Server",
    ...
    AllowedScopes = {
        IdentityServerConstants.StandardScopes.OpenId,
        IdentityServerConstants.StandardScopes.Profile,
        IdentityServerConstants.StandardScopes.Address,
        "roles"
    },
    ...
}
```

清单 16-34 添加 Roles 作用域

与添加 `address` 作用域类似。猜猜我们在 Blazor 应用中需要做什么？与 `address` 相同的步骤，但多了一段声明用于 RBAC 的 `"role"` 声明的代码，如清单 16-35 所示。

```csharp
options.Scope.Add("roles");

options.ClaimActions.MapUniqueJsonKey("role", "role");

options.TokenValidationParameters = new TokenValidationParameters
{
    RoleClaimType = "role"
};
```

清单 16-35 声明 Roles 作用域和 Role 声明

运行应用，重新登录；用户的角色应该会显示出来。

现在我们可以保护其中一个路由。如下面的清单 16-36 所示，将 `Authorize` 特性添加到 `Counter` 组件上。使用 `Authorize` 特性，我们可以验证用户是否拥有某个角色。

```csharp
@page "/counter"

@attribute [Authorize(Roles = "admin")]

<h1>Counter</h1>

<p>Current count: @currentCount</p>

<button @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    private void IncrementCount()
    {
        currentCount++;
    }
}
```

清单 16-36 使用 Authorize 特性实现 RBAC

我们还可以使用 `AuthorizeView` 组件，基于用户的角色来显示特定内容；例如，将清单 16-37 添加到 `Index` 组件中。

```csharp
<AuthorizeView Roles="admin">
    <Authorized>
        <p>Hey, you're an admin!</p>
    </Authorized>
</AuthorizeView>
```

清单 16-37 使用 AuthorizeView 显示额外内容

我们可以在 `NavMenu` 组件中做同样的操作，如清单 16-38 所示，当用户没有相应角色时隐藏 `Counter` 组件。

```csharp
<AuthorizeView Roles="admin">
    <Authorized>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="counter">
                <span class="oi oi-plus" aria-hidden="true"></span> Counter
            </NavLink>
        </li>
    </Authorized>
</AuthorizeView>
```

清单 16-38 在 NavMenu 中隐藏导航链接

运行并以拥有 `admin` 角色的用户登录；你应该会在导航栏中看到 `Counter` 链接，点击它应该能正常显示。对没有 `admin` 角色的用户执行同样的操作；此时导航栏中不应出现 `Counter` 链接，即使手动将浏览器 URL 修改为 `/counter` 也会显示未授权屏幕。

## 访问受保护的 API

我们进展到哪一步了？我们可以使用 OpenId Connect 为 Blazor Server 站点实现身份验证，并且可以使用角色来保护应用程序的特定部分——要么通过 `AuthenticationState` 编写代码，要么声明性地使用 `Authorize` 和 `AuthorizeView` 类。当你的 Blazor Server 自行访问数据时，这已经足够了。但还有一件事：你的 Blazor 应用程序可能需要访问运行在另一个应用程序中的受保护 API。我们该怎么做？答案当然是使用更多的声明！

## 使用访问令牌

访问令牌只是普通的令牌，但它们不包含用户的信息；它们包含关于客户端应用程序以及当前用户可以对 API 执行哪些操作的信息。因为 API 是另一个应用程序，两者应该使用相同的身份提供者。客户端应用程序（Blazor）随后可以使用 OpenId Connect 流程从身份提供者请求访问令牌，并用它来访问 API。让我们使用 OpenId Connect 混合流来查看这个过程，如图 16-11 所示。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig11_HTML.jpg](img/469993_3_En_16_Fig11_HTML.jpg)

图 16-11 使用 OpenId Connect 混合流进行 API 授权

步骤 1–4 与之前相同，我们的 Blazor Server 应用程序收到一个身份令牌和一个代码（此前我们忽略了它）。然后，该代码可以与 Blazor Server 应用程序的标识信息一起使用，从身份提供者处检索访问令牌（步骤 5）。身份提供者随后会使用该代码来验证它应该授予 Blazor Server 应用程序哪些声明（步骤 6）。一旦我们的应用程序拥有了访问令牌，它就可以在 API 请求中通过标头将令牌发送给 API 应用程序，API 应用程序随后可以使用访问令牌中的声明来决定其行为方式。

我们来创建一个 API 应用程序并将其注册到身份提供者中。新建一个 ASP.NET Core Web API 项目，命名为 `WeatherServices`。将其 `launchSettings` 修改为在端口 `5005` 上运行 HTTPS，如清单 16-39 所示。

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:7628",
      "sslPort": 44310
    }
  },
  "profiles": {
    "WeatherServices": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "swagger",
      "applicationUrl": "https://localhost:5005;http://localhost:5004",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "launchUrl": "swagger",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

清单 16-39 修改 API 项目的端口

运行 API 项目。默认情况下，它会打开浏览器并显示 Swagger 界面，如图 16-12 所示。这将允许你测试 API（目前是未受保护的）。

![../images/469993_3_En_16_Chapter/469993_3_En_16_Fig12_HTML.jpg](img/469993_3_En_16_Fig12_HTML.jpg)

图 16-12 Swagger 界面

点击 `GET` 按钮，然后点击 `Try It Out`，再点击 `Execute`。你应该会看到一些天气预报数据。

由于我们的客户端来自另一个源，我们还需要启用 CORS。将清单 16-40 添加到 API 的 `Startup.ConfigureServices` 方法中。在这里，我们允许任何源，因为我们使用访问令牌来保护我们的服务。

```csharp
public void ConfigureServices(IServiceCollection services)
{
```

## 创建 CORS 策略

```csharp
services.AddControllers();

services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "WeatherServices",
        Version = "v1"
    });
});

services.AddCors(options =>
{
    options.AddPolicy("CorsPolicy",
        builder =>
            builder.AllowAnyOrigin()
                   .AllowAnyMethod()
                   .AllowAnyHeader());
});
```

清单 16-40

现在，将 CORS 中间件添加到 API 项目的中间件管道中，如清单 [16-41] 所示。

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseSwagger();
        app.UseSwaggerUI(c => c.SwaggerEndpoint("/swagger/v1/swagger.json", "WeatherServices v1"));
    }

    app.UseHttpsRedirection();
    app.UseCors("CorsPolicy");
    app.UseRouting();
    app.UseAuthorization();
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllers();
    });
}
```

清单 16-41

## 将 API 项目注册到身份提供者

现在我们准备将 `WeatherService` API 客户端注册到我们的身份提供者。为此，我们创建一个 `ApiScope`，在身份提供者的 `Config` 类中的 `GetClients` 方法之后添加清单 [16-42]。这个 `ApiScope` 将被包含在 `scope` 声明中，用于验证客户端是否有访问权限。

```csharp
public static IEnumerable<ApiScope> GetApiScopes()
    => new List<ApiScope>
    {
        new ApiScope("u2uApi", "U2U API")
    };
```

清单 16-42

我们还需要创建一个 `ApiResource`，因此在 `GetApiScopes` 方法下方添加清单 [16-43]。

## 添加 JWT 持有者令牌中间件

客户端应用程序会使用 HTTP Authorization `Bearer` 头部发送访问令牌，我们的 API 项目需要查找这个头部，并从访问令牌中安装 `ClaimsPrincipal`。使用 NuGet 在 `WeatherServices` 项目中安装 `Microsoft.AspNetCore.Authentication.JwtBearer` 包。

现在我们可以通过依赖注入来注册这个 JWT 处理逻辑，因此将代码清单 16-46 添加到 API 项目的 `ConfigureServices` 方法中。身份验证会查找 `Bearer` 头部，将 JWT 访问令牌转换为 `ClaimsPrincipal`，然后处理请求。我们需要将 `Authority` 属性设置为受信任的身份提供程序 URL（在我们的示例中使用端口 5011），并且使用 `Audience` 属性，因此设置要使用的 `u2uApi` 范围。请注意，这里所有内容都是硬编码的；对于真正的生产应用程序，我们应该从配置中读取这些值。

```csharp
services
.AddAuthentication("Bearer")
.AddJwtBearer("Bearer", opt =>
{
    opt.RequireHttpsMetadata = false; // 仅用于开发环境，生产环境请禁用！
    opt.Authority = "https://localhost:5011";
    opt.Audience = "u2uApi";
});
```

代码清单 16-46

并且不要忘记像代码清单 16-47 那样添加身份验证和授权中间件。

```csharp
public void Configure(IApplicationBuilder app,
    IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseSwagger();
        app.UseSwaggerUI(
            c =>
                c.SwaggerEndpoint("/swagger/v1/swagger.json",
                    "WeatherServices v1"));
    }

    app.UseHttpsRedirection();
    app.UseCors("CorsPolicy");
    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllers();
    });
}
```

代码清单 16-47

我们的 API 目前就这些。

## 在客户端中启用持有者令牌

现在，我们的客户端应用程序应该使用收到的代码向身份提供程序请求访问令牌，并在其 API 请求中使用该令牌。

按照代码清单 16-48 更新 Blazor Server 的 `WeatherForecastService`。这个类使用 `IHttpClientFactory` 接口来创建 `HttpClient` 实例。我们这样做是为了配置它自动使用访问令牌。

```csharp
using System;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;

namespace Blazor.Server.OpenIdConnect.Data
{
    public class WeatherForecastService
    {
        private readonly IHttpClientFactory httpClientFactory;

        public WeatherForecastService(
            IHttpClientFactory httpClientFactory)
            => this.httpClientFactory = httpClientFactory;

        public async ValueTask GetForecastAsync(
            DateTime startDate)
        {
            HttpClient httpClient =
                this.httpClientFactory
                    .CreateClient(nameof(WeatherForecastService));

            var result =
                await httpClient
                    .GetFromJsonAsync("weatherforecast");

            return result;
        }
    }
}
```

代码清单 16-48

我们还需要在 Blazor Server 项目中配置依赖注入，以便获得 `IHttpClientFactory` 的实例。`IHttpClientFactory` 会为我们提供一个 `HttpClient`，该 `HttpClient` 将被配置为包含访问令牌，并将其作为 `Bearer` 令牌发送到 API。

接下来，按照代码清单 16-49 将新的 API 范围添加到我们的范围列表中。

```csharp
options.Scope.Add("u2uApi");
```

代码清单 16-49

# 将 `IdentityModel.AspNetCore` 包添加到客户端项目

将 `IdentityModel.AspNetCore` 包添加到客户端项目。这个包将负责处理诸如将代码交换为访问令牌并将其附加到 `HttpClient` 请求等事宜。现在我们可以将其添加到依赖注入中，因此将代码清单 16-50 添加到客户端项目的 `ConfigureServices` 方法的末尾。现在，当 `WeatherForecastService` 通过 `IHttpClientFactory` 为 `WeatherForecastService` 创建 `HttpClient` 实例时，该实例将配置好访问令牌。

```csharp
services.AddAccessTokenManagement();

services.AddUserAccessTokenHttpClient(
    nameof(WeatherForecastService), null, client =>
    {
        client.BaseAddress = new Uri("https://localhost:5005");
    });
```

代码清单 16-50 添加令牌管理

## 启动项目并验证

启动 `IdentityProvider` 项目，然后启动 `WeatherServices` 项目，最后启动 `Blazor.Server.OpenIdConnect` 项目。注销（如果仍处于登录状态）并重新登录。这将刷新我们的令牌。

现在我们可以使用调试器检查 `WeatherServices` 项目中的 `ClaimsPrincipal`。在 `GetForecastAsync` 方法上设置断点，然后使用客户端获取天气预报。调试器应当会中断，此时我们可以使用监视窗口检查 `this.User` 属性，如图 16-13 所示。

![图 16-13 WeatherServices 的 ClaimsPrincipal](img/469993_3_En_16_Fig13_HTML.jpg)

如果结果视图为空，则需要检查代码，因为您遗漏了某些内容。您应该会看到 `scope: u2uApi` 声明。

## 保护 `WeatherForecastController`

现在我们可以通过添加 `Authorize` 特性来保护 `WeatherForecastController` 的 `Get` 方法，如代码清单 16-51 所示。

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;
using System;
using System.Collections.Generic;
using System.Linq;

namespace WeatherServices.Controllers
{
    [ApiController]
    [Route("[controller]")]
    public class WeatherForecastController : ControllerBase
    {
        ...
        public WeatherForecastController(
            ILogger logger)
            => this._logger = logger;

        [HttpGet]
        [Authorize]
        public IEnumerable Get()
        {
            ...
        }
    }
}
```

代码清单 16-51 保护 `WeatherForecastController`

再次运行所有项目；您应该能够检索天气预报，但是当您使用 Swagger UI 时，会得到 `401 Undocumented` 错误，如图 16-14 所示。

![图 16-14 使用 Swagger 访问受保护的 API](img/469993_3_En_16_Fig14_HTML.jpg)

# 使用基于策略的访问控制

如果我们想使用一个或多个声明来确定用户是否可以访问某个资源，该怎么办？例如，我们可能只允许居住在比利时且通过身份验证的用户访问天气预报。此时，可以使用*基于策略的访问控制*（*PBAC*）。

策略允许我们组合多个声明，以判断用户是否可以访问某个组件或 API 资源。你甚至可以构建复杂的策略，例如利用 `birthdate` 声明来检查用户的年龄。仅使用角色也能实现同样的效果，但这需要维护用户角色的更多工作。而我们都不喜欢维护工作，对吗？采用 PBAC，我们需要创建一个策略实例，然后使用 `Authorize` 特性将此策略应用到受保护的资源上。下面以一个示例来增强我们的应用程序。首先，我们需要为每个用户添加一个“country”声明，如清单 16-52 所示。

```csharp
public class Config
{
    public static List GetUsers()
        => new List
        {
            new TestUser
            {
                SubjectId = "{223C9865-03BE-4951-8911-740A438FCF9D}",
                Username = "peter@u2u.be",
                Password = "u2u-secret",
                Claims = new List
                {
                    new Claim("given_name", "Peter"),
                    new Claim(JwtClaimTypes.Name, "Peter Himschoot"),
                    new Claim("family_name", "Himschoot"),
                    new Claim("address", "Melle"),
                    new Claim("role", "admin"),
                    new Claim("country", "Belgium"),
                }
            },
            new TestUser
            {
                SubjectId = "{34119795-78A6-44C2-B128-30BFBC29139D}",
                Username = "student@u2u.be",
                Password = "u2u-secret",
                Claims = new List
                {
                    new Claim("given_name", "Student"),
                    new Claim(JwtClaimTypes.Name, "Student Blazor"),
                    new Claim("family_name", "Blazor"),
                    new Claim("address", "Zellik"),
                    new Claim("role", "tester"),
                    new Claim("country", "France"),
                }
            }
        };
}
```

清单 16-52 添加 Country 声明

## 添加 `IdentityResource` 和作用域

当然，我们还需要为此使用一个 `IdentityResource` 来定义作用域（scope），如清单 16-53 所示。

```csharp
public static IEnumerable GetIdentityResources()
    => new List
    {
        new IdentityResources.OpenId(),
        new IdentityResources.Profile(),
        new IdentityResources.Address(),
        new IdentityResource(name: "roles",
            displayName: "User role(s)",
            userClaims: new List { "role" }),
        new IdentityResource(name: "country",
            displayName: "User country",
            userClaims: new List { "country" })
    };
```

清单 16-53 添加 Country `IdentityResource`

最后，我们将此作用域提供给客户端应用程序，如清单 16-54 所示。

```csharp
public static IEnumerable GetClients()
    => new List
    {
        new Client
        {
            ...
            AllowedScopes = {
                IdentityServerConstants.StandardScopes.OpenId,
                IdentityServerConstants.StandardScopes.Profile,
                IdentityServerConstants.StandardScopes.Address,
                "roles",
                "u2uApi",
                "country"
            },
            ...
        }
    };
```

清单 16-54 允许 Country 作用域

## 在客户端检索作用域

至此，身份提供程序部分完成。现在我们需要在客户端应用程序中检索 `country` 作用域，因此将清单 16-55 添加到 `AddOpenIdConnect` 方法中。

```csharp
options.Scope.Add("country");
```

### 清单 16-55
在客户端中请求 `Country` 作用域

接下来，我们应在客户端的 `ConfigureServices` 方法末尾添加策略配置，如清单 [16-56] 所示。这里我们添加了一个名为 `FromBelgium` 的策略，要求用户通过身份验证且 `country` 声明设置为 `Belgium`（这正是 `peter@u2u.be` 用户拥有的）。

```csharp
services.AddAuthorization(options =>
{
    options.AddPolicy("FromBelgium", policyBuilder =>
    {
        policyBuilder.RequireAuthenticatedUser();
        policyBuilder.RequireClaim("country", "Belgium");
    });
});
```

### 清单 16-56
添加 `FromBelgium` 策略

我们还需要隐藏导航菜单，使其不显示 `Fetch` 链接。该怎么做？我们已经了解了 `AuthorizeView` 组件，它允许我们在用户通过身份验证或拥有特定角色时显示内容。我们同样可以用它来在用户通过某个策略时显示内容。修改 `NavMenu` 组件，如清单 [16-57] 所示（只需将 `Fetch data NavLink` 移至底部，并用 `AuthorizeView` 包裹起来）。

```razor
Blazor.Server.OpenIdConnect

Home

Logout

Login

Counter

Fetch data

@code {
    private bool collapseNavMenu = true;

    private string NavMenuCssClass
        => collapseNavMenu ? "collapse" : null;

    private void ToggleNavMenu()
    {
        collapseNavMenu = !collapseNavMenu;
    }
}
```

### 清单 16-57
在 `AuthorizeView` 中使用策略

运行应用程序，并以 `student@u2u.be` 登录，由于该用户来自法国，链接将不会显示；而以 `peter@u2u.be` 登录，则因 `FromBelgium` 策略通过，链接会显示出来。至此，客户端部分完成。

我们也想将此策略用于 API 项目，因此可以复制这段代码。更恰当的做法是将策略移到一个库项目中，这样我们就可以在 Blazor 和 API 项目中共享同一个策略。

首先，在解决方案中添加一个名为 `Blazor.Shared.OpenIdConnect` 的新库项目。添加 `Microsoft.AspNetCore.Authorization` 包。然后添加清单 [16-58] 中的 `Policies` 类。该类将创建一个新的 `AuthorizationPolicy`，用于检查用户是否已通过身份验证并来自比利时。

```csharp
using Microsoft.AspNetCore.Authorization;

namespace Blazor.Shared.OpenIdConnect
{
    public static class Policies
    {
        public const string FromBelgium = "FromBelgium";

        public static AuthorizationPolicy FromBelgiumPolicy()
            => new AuthorizationPolicyBuilder()
                .RequireAuthenticatedUser()
                .RequireClaim("country", "Belgium")
                .Build();
    }
}
```

### 清单 16-58
`Policies` 类

将共享项目作为项目引用添加到 API 项目。现在，我们可以在 API 项目的 `ConfigureServices` 方法中将其添加为授权策略，如清单 [16-59] 所示。然后对客户端项目执行同样的操作，替代清单 [16-56]。

```csharp
services.AddAuthorization(options =>
{
    options.AddPolicy(Policies.FromBelgium,
        Policies.FromBelgiumPolicy());
});
```

### 清单 16-59
在 API 项目中启用 `FromBelgium` 策略

在 API 项目中，修改 `WeatherForecastController` 的 `Get` 方法上的 `Authorize` 特性，以使用此策略，如清单 [16-60] 所示。

```csharp
[HttpGet]
[Authorize(Policy = Policies.FromBelgium)]
public IEnumerable Get()
```

### 清单 16-60
使用策略保护 API

然而，还有一件事需要处理。默认情况下，访问令牌不会包含用户的 `country` 声明，因此我们需要更新 `ApiResource` 以包含此声明，如清单 [16-61] 所示。

```csharp
public static IEnumerable GetApiResources()
    => new List
    {
        new ApiResource("u2uApi", "U2U API")
        {
            // 要使用用户的 country 声明，需要在此添加
            Scopes = { "u2uApi" }, UserClaims = new [] { "country"}
        },
    };
```

清单 16-61
在访问令牌中包含 Country 声明

运行全部三个项目，并以 `peter@u2u.be` 用户登录；`Fetch data` 链接应显示出来，点击链接后，你会看到天气预报列表。

恭喜！你已经完成了 `Blazor Server` 应用程序的身份验证和授权！下一章让我们看看 `Blazor WebAssembly`。

## 总结

在本章中，我们探讨了如何使用 `OpenId Connect` 保护 `Blazor Server` 应用程序。在现代应用开发中，我们利用声明（claims）让应用程序能够识别当前用户并保护资源。随后，我们学习了 `OpenId Connect` 混合流（Hybrid flow），并用它进行身份验证，获取包含用户声明的身份令牌。接着，我们使用 `AuthenticationState` 类来访问这些声明。我们更新了路由以检查 `Authorize` 特性，并利用 `AuthorizeView` 组件根据用户的声明有条件地渲染 UI。之后，我们研究了如何获取访问令牌并用它来保护 API。这使得我们可以在同一个 Web API 上使用不同的应用程序，每个应用程序对 API 拥有不同级别的访问权限。以上所有操作均以 `IdentityServer4` 作为身份提供程序。

# 17. 保护 Blazor WebAssembly

在上一章中，我们讨论了如何使用 `OpenId Connect` 以及身份令牌和访问令牌来保护 `Blazor Server` 应用程序。本章我们将针对 `Blazor WebAssembly` 做同样的操作。这次我们将使用另一种 `OpenId Connect` 流：授权码流（Authorization Code flow）搭配 `PKCE`（读作 pixie）。我建议你在阅读本章之前先阅读上一章，因为本章基于上一章的部分主题，并延续了该章的代码示例。

## 授权码流搭配 PKCE

比较图 17-1 中的授权码流与混合流，你会发现很多相似之处。最大的区别在于，身份令牌仅在客户端应用程序将授权码发送给身份提供程序后才返回。由于授权码通过浏览器发送，存在被恶意用户利用“授权码拦截攻击”截获的风险，因此为了保护授权码，我们将使用用于代码交换的证明密钥（`PKCE`）。这可以防止其他方利用该授权码获取访问令牌。

![../images/469993_3_En_17_Chapter/469993_3_En_17_Fig1_HTML.jpg](img/469993_3_En_17_Fig1_HTML.jpg)

**图 17-1** 授权码流搭配 `PKCE`

## 理解 PKCE

`PKCE` 是如何工作的？其核心在于证明所有权。假设用户想要登录。浏览器会生成一个加密随机的代码验证器（code verifier），然后使用代码挑战方法（code challenge method）将代码验证器转换为代码挑战值（code challenge，步骤 1）。代码挑战值连同代码挑战方法一起发送给身份提供程序（步骤 2）。身份提供程序随后让用户登录（可能还需要同意授权），保存代码挑战值和代码挑战方法，并返回允许获取令牌的授权码给应用程序（步骤 3）。应用程序接着可以将授权码与代码验证器一起使用（步骤 4），以证明它是请求该授权码的客户端（假设第三方无法从代码挑战值反推出代码验证器——这就是为什么通常使用加密哈希方法，因为哈希值实际上无法逆向还原）。身份提供程序将代码挑战方法应用于代码验证器，并将结果与保存的代码挑战值进行比较，确认匹配后，返回所请求的令牌。当然，这一切仅在 `HTTPS` 下安全；否则，破解代码验证器将轻而易举。

## 注册 WASM 客户端应用程序

首先，我们为 `Blazor WebAssembly` 应用程序添加身份验证。从上一章的解决方案开始（如果你需要，可以在提供的源代码中找到它）。

### 创建并检查应用程序

新建一个名为 `Blazor.Wasm.OpenIdConnect` 的 `Blazor WebAssembly` 项目。此处不需要选择 **Hosted** 选项，但需要选择**个人帐户**选项，如图 17-2 所示。

![../images/469993_3_En_17_Chapter/469993_3_En_17_Fig2_HTML.jpg](img/469993_3_En_17_Fig2_HTML.jpg)

**图 17-2** 创建 `Blazor WebAssembly` 项目

使用 `dotnet` CLI，你可以执行以下命令：

```
dotnet new blazorwasm -au Individual -o Blazor.Wasm.OpenIdConnect
```

**个人帐户**选项会自动将 `Microsoft.AspNetCore.Components.WebAssembly.Authentication` 包添加到你的项目，并会在 `index.html` 中注册一个 JavaScript 库，如清单 17-1 所示。该库由 `Blazor` 用于处理与身份提供程序的通信。

清单 17-1
身份验证 JavaScript 库

在 `Pages` 文件夹中，你还会找到 `Authentication` 组件，如清单 17-2 所示。该组件处理 `/authentication/{action}` URL，并将操作委托给 `RemoteAuthenticatorView`，后者负责处理 `OpenId Connect` 身份验证流程。

```
@page "/authentication/{action}"

@using Microsoft.AspNetCore.Components.WebAssembly.Authentication

@code{
    [Parameter] public string Action { get; set; }
}
```

清单 17-2
`Authentication` 组件

为了允许用户登录，还有如清单 17-3 所示的 `LoginDisplay` 组件。当用户已授权时，该组件会显示“注销”按钮，点击后会重定向到 `Authentication` 组件的注销操作。当用户未授权时，该组件显示“登录”链接，点击后会进入登录操作。使用 `AuthorizeView` 组件使得这一切变得简单。

```
@using Microsoft.AspNetCore.Components.Authorization
@using Microsoft.AspNetCore.Components.WebAssembly.Authentication
@inject NavigationManager Navigation
@inject SignOutSessionStateManager SignOutManager

Hello, @context.User.Identity.Name!

<button class="nav-link btn btn-link" @onclick="BeginSignOut">[Log out]</button>

<a href="authentication/login">Log in</a>

@code{
    private async Task BeginSignOut(MouseEventArgs args)
    {
        await SignOutManager.SetSignOutState();
        Navigation.NavigateTo("authentication/logout");
    }
}
```

清单 17-3
`LoginDisplay` 组件

`App` 组件与 `Blazor Server` 组件中的相同，当用户尚未通过身份验证时，它会将我们重定向到登录页面。

更新 `launchSettings.json` 文件中的 `applicationUrl`，如清单 17-4 所示，将 `HTTPS` 的端口号改为 `5003`。

```
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:38381",
      "sslPort": 44357
    }
  },
  "profiles": {
    "Blazor.Wasm.OpenIdConnect": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}",
      "applicationUrl": "https://localhost:5003;http://localhost:5002",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
```

## 实现身份验证

在 Blazor Server 应用程序中，我们硬编码了 OpenID Connect 的所有选项；这里我们将使用配置。在 `wwwroot` 中查找 `appsettings.json` 并将其替换为清单 [17-6] 所示。这里我们在 `Authority` 属性中指定身份提供程序的 URL，并将其余属性设置为与清单 [17-5] 相同的值。

### 注册客户端应用程序

在 `IdentityProvider` 项目的 `Config` 类中新增一个名为 `BlazorWasm` 的客户端，如清单 17-5 所示。在此，我们指定客户端的名称和 Id，选择授权码流搭配 PKCE，并为其传递客户端应用程序的 `redirectUris`。最后，我们还列出所需的作用域。由于我们首先将实现身份验证，因此只需要 `OpenId` 和 `Profile` 作用域。你也可以选择启用客户端同意，但为了实用，我略过了这一项。

```json
{
  "commandName": "IISExpress",
  "launchBrowser": true,
  "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development"
  }
}
```

清单 17-4 `Blazor.Wasm.OpenIdConnect` 的 `launchSettings`

现在，我们准备将此 Blazor WASM 应用程序注册到身份提供程序中。

```csharp
new Client
{
    ClientName = "BlazorWasm",
    ClientId = "BlazorWasm",
    AllowedGrantTypes = GrantTypes.Code,
    RequirePkce = true,
    RequireClientSecret = false,
    RedirectUris = new List<string> {
        "https://localhost:5003/authentication/login-callback"
    },
    PostLogoutRedirectUris = new List<string> {
        "https://localhost:5003/authentication/logout-callback"
    },
    AllowedCorsOrigins = {
        "https://localhost:5003"
    },
    AllowedScopes = {
        IdentityServerConstants.StandardScopes.OpenId,
        IdentityServerConstants.StandardScopes.Profile,
    }
    // RequireConsent = true
}
```

清单 17-5 注册 Blazor WASM 客户端

```json
{
    "oidc": {
        "Authority": "https://localhost:5011/",
        "ClientId": "BlazorWasm",
        "ResponseType": "code",
        "DefaultScopes": [
            "openid",
            "profile"
        ],
        "PostLogoutRedirectUri": "authentication/logout-callback",
        "RedirectUri": "authentication/login-callback"
    }
}
```

清单 17-6 应用程序设置

打开 `Blazor.Wasm.OpenIdConnect` 项目的 `Startup` 类，并按清单 [17-7] 所示替换配置节名称。这将从配置中读取所有选项。

```csharp
builder.Configuration.Bind("oidc", options.ProviderOptions);
```

清单 17-7 绑定到 OIDC 配置

现在我们准备测试解决方案。启动 `IdentityProvider` 项目，然后启动你的 Blazor WASM 应用程序。稍等片刻，浏览器应显示如图 17-3 所示的 Blazor 应用程序，右上角有一个**登录**链接。

![../images/469993_3_En_17_Chapter/469993_3_En_17_Fig3_HTML.jpg](img/469993_3_En_17_Fig3_HTML.jpg)

图 17-3 登录前的 Blazor 应用程序

点击**登录**链接，然后使用已注册用户（例如 **peter@u2u.be** 和密码 **u2u-secret**）完成登录过程。之后，Blazor 应用程序将显示用户名，如图 17-4 所示。

![../images/469993_3_En_17_Chapter/469993_3_En_17_Fig4_HTML.jpg](img/469993_3_En_17_Fig4_HTML.jpg)

图 17-4 登录后的 Blazor 应用程序

## 自定义登录体验

我们还可以做几件事。首先，从 `Index` 组件中删除清单 [17-8] 中提醒我们需要配置提供程序详细信息的警告。由于身份验证已生效，我们不再需要它。

```
Before authentication will function correctly, you must configure your provider details in Program.cs
```

清单 17-8 删除提供程序详细信息警告

接下来，我们可以自定义 `RemoteAuthenticatorView`。它有一系列 `RenderFragment` 属性，允许你在登录和注销过程中显示 UI。清单 [17-9] 展示了一些简单示例。

```razor
@page "/authentication/{action}"
@using Microsoft.AspNetCore.Components.WebAssembly.Authentication

<LoggingIn>Logging in...</LoggingIn>
<LoginFailed>Login failed.</LoginFailed>
<LogOutSucceeded>You have successfully logged out.</LogOutSucceeded>

@code {
    [Parameter] public string Action { get; set; }
}
```

清单 17-9 自定义登录和注销过程

恭喜！你刚刚完成了 Blazor WASM 的身份验证过程。这里的大部分代码都是由应用程序模板生成的，所以工作量不大！

## 访问受保护的 API

是时候实现**获取数据**链接了。目前它使用一些示例数据，当然，我们希望像上一章一样从 `WeatherService` API 访问这些数据。

### 从 WeatherService API 获取数据

首先安装 `Microsoft.Extensions.Http` 包。在 `Blazor.Wasm.OpenIdConnect` 项目中添加一个名为 `Services` 的新文件夹，并在其中添加一个如清单 [17-10] 所示的 `WeatherForecastService` 类。与 Blazor Server 一样，它使用 `IHttpClientFactory` 实例来创建配置好的 `HttpClient`。

```csharp
using System;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;
using static Blazor.Wasm.OpenIdConnect.Pages.FetchData;

namespace Blazor.Wasm.OpenIdConnect.Services
{
    public class WeatherForecastService
    {
        private readonly IHttpClientFactory httpClientFactory;

        public WeatherForecastService(
            IHttpClientFactory httpClientFactory)
            => this.httpClientFactory = httpClientFactory;
```

## 使用 `AuthorizationMessageHandler`

再次添加 `Authorize` 属性，这次不使用策略，如清单 [17-14] 所示。稍后我们将启用策略。

```csharp
[HttpGet]
[Authorize()]
// [Authorize(Policy = Policies.FromBelgium)]
public IEnumerable<WeatherForecast> Get()
```

清单 17-14 保护 `WeatherService` API

然而，点击`获取数据`链接将无法工作！我们需要检索访问令牌，并使用 `Bearer` 标头将其传递给需要 `u2uApi` 作用域的 `WeatherService` API。因此，我们首先需要告诉 IdentityService4 授予对此作用域的访问权限，将其添加到 `AllowedScopes` 列表中，如清单 [17-15] 所示。

```csharp
AllowedScopes = {
    IdentityServerConstants.StandardScopes.OpenId,
    IdentityServerConstants.StandardScopes.Profile,
    "u2uApi",
}
```

清单 17-15 将作用域添加到客户端配置

我们还应该将其添加到客户端配置中，如清单 [17-16] 所示。

```json
{
    "oidc": {
        "Authority": "https://localhost:5011/",
        "ClientId": "BlazorWasm",
        "ResponseType": "code",
        "DefaultScopes": [
            "openid",
            "profile",
            "u2uApi"
        ],
        "PostLogoutRedirectUri": "authentication/logout-callback",
        "RedirectUri": "authentication/login-callback"
    }
}
```

清单 17-16 在配置中请求 `u2uApi` 作用域

当调用 API 时，我们需要附加正确的访问令牌。为此，我们需要使用 `AuthorizationMessageHandler`。通过 `HttpMessageHandler`，你可以配置请求，因此这里我们获取 `AuthorizationMessageHandler`，并使其为 `u2uApi` 作用域附加访问令牌。如清单 [17-17] 所示，通过添加一个 `HttpMessageHandler` 来更新依赖注入，该处理程序将完成这一任务。我们需要通过设置 `authorizedUrls` 属性来传递需要附加访问令牌的基础 URI。

```csharp
builder.Services
    .AddHttpClient(client => client.BaseAddress = new Uri("https://localhost:5005"))
    .AddHttpMessageHandler(handlerConfig =>
    {
        AuthorizationMessageHandler handler = handlerConfig.GetService()
            .ConfigureHandler(
                authorizedUrls: new[] { "https://localhost:5005" },
                scopes: new[] { "u2uApi" }
            );
        return handler;
    });
```

清单 17-17 添加 `AuthorizationMessageHandler`

再次运行解决方案。现在你应该能够访问 `WeatherService` API 了。太棒了！

## 添加客户端授权

当用户未授权时，他们应该能够点击`获取数据`链接吗？当然不应该。首先，我们应该保护 `FetchData` 组件。将 `Microsoft.AspNetCore.Authorization` 命名空间添加到你的 `_Imports.razor` 文件中，如清单 [17-18] 所示。

```csharp
@using Microsoft.AspNetCore.Authorization
```

清单 17-18 使用 `Microsoft.AspNetCore.Authorization`

现在，将 `Authorize` 特性应用到 `FetchData` 组件上，如清单 [17-19] 所示。

```csharp
@page "/fetchdata"
@inject WeatherForecastService weatherService
@attribute [Authorize]
```

清单 17-19 保护 `FetchData` 组件

任何未经授权的用户，当他们在导航菜单中点击`获取数据`链接时，将被重定向到登录页面。我认为更好的做法是使用 `AuthorizeView` 在 `NavMenu` 组件中隐藏该链接，如清单 [17-20] 所示。

```markdown
# 使用基于角色的安全性

是时候添加一些基于角色的访问控制了。我们可以为用户分配角色声明，然后使用角色来允许某些用户访问组件和资源，而其他用户即使通过了身份验证也会被拒绝访问。这里，我们将添加一个组件来查看用户的声明，然后使用用户角色来保护它。

## 创建 Claims 组件

让我们首先添加一个路由来查看用户的声明。将清单 [17-21] 添加到 `_Imports.razor` 文件中。这将使我们可以访问 `Claim` 类型。

```csharp
@using System.Security.Claims
```

清单 17-21 使用 `System.Security.Claims`

现在添加一个名为 `Claims` 的新 Blazor 组件，并修改它以匹配清单 [17-22]。在这里，我们注入 `AuthenticationStateProvider`，它允许我们访问 `AuthenticationState`。在 `OnInitializedAsync` 方法中，我们调用 `GetAuthenticationStateAsync` 方法并使用它来填充 `UserName` 和 `UserClaims` 属性（就像上一章一样）。

```csharp
@page "/claims"
@inject AuthenticationStateProvider AuthenticationStateProvider
@attribute [Authorize]

<h3>Claims</h3>
<p>Hi @UserName</p>
<ul>
    @foreach(var claim in UserClaims)
    {
        <li>@claim.Type - @claim.Value</li>
    }
</ul>

@code {
    private IEnumerable<Claim> UserClaims { get; set; }
    private string UserName { get; set; } = "Unknown";

    protected override async Task OnInitializedAsync()
    {
        AuthenticationState authState = await AuthenticationStateProvider.GetAuthenticationStateAsync();
        if (authState is not null)
        {
            UserName = authState.User.Identity.Name;
            UserClaims = authState.User.Claims;
        }
    }
}
```

清单 17-22 列出用户的声明

现在向 `NavMenu` 组件添加一个新的导航链接，如清单 [17-23] 所示。我们只允许已通过身份验证的用户访问，因此我们将其包裹在之前添加的用于保护`获取数据`链接的 `AuthorizeView` 中。

```html
<AuthorizeView>
    <Authorized>
        <li class="nav-item px-3">
            <NavLink class="nav-link" href="claims">
                <span class="oi oi-list-rich" aria-hidden="true"></span> Claims
            </NavLink>
        </li>
    </Authorized>
</AuthorizeView>
```

清单 17-23 将`Claims`链接添加到 `NavMenu`

运行您的解决方案（`IdentityProvider`、`WeatherServices` 和 `Blazor.Wasm.OpenIdConnect`）。使用 `peter@u2u.be` 登录后，您应该能看到用户的声明，如图 17-5 所示。

![图 17-5 用户的声明](img/469993_3_En_17_Fig5_HTML.jpg)

嗯。没有角色声明。让我们来解决这个问题。

## 启用 RBAC

首先查看 `IdentityProvider` 项目中的 `Config.GetClients` 方法。如您所见，该客户端的 `AllowedScopes` 属性中没有包含 roles 作用域。按清单 [17-24] 添加它。

```csharp
new Client
{
    ClientName = "BlazorWasm",
    ...
    AllowedScopes = {
        IdentityServerConstants.StandardScopes.OpenId,
        IdentityServerConstants.StandardScopes.Profile,
        "u2uApi",
        "roles",
    }
    // RequireConsent = true
}
```

清单 17-24 向客户端添加 Roles 作用域

我们的客户端也应该需要 roles 作用域，因此更新 `Blazor.Wasm.OpenIdConnect` 项目中的 `appsettings.json` 文件，如清单 [17-25] 所示。

```json
{
    "oidc": {
        "Authority": "https://localhost:5011/",
        "ClientId": "BlazorWasm",
        "ResponseType": "code",
        "DefaultScopes": [
            "openid",
            "profile",
            "u2uApi",
            "roles"
        ],
        "PostLogoutRedirectUri": "authentication/logout-callback",
        "RedirectUri": "authentication/login-callback"
    }
}
```

清单 17-25 更新 `appsettings.json` 文件

再次运行。现在您应该能看到角色声明（如果没有，请尝试注销后重新登录，因为声明存储在 cookie 中，您需要刷新该 cookie）。

查看用户的声明应该只允许拥有足够权限的人访问，因此我们保护 `Claims` 路由，只有具有 admin 角色的用户才能看到它。这非常简单：更新 `Authorize` 特性以包含 admin 角色，如清单 [17-26] 所示。

```csharp
@attribute [Authorize(Roles = "admin")]
```

清单 17-26 要求 Admin 角色

再次运行。但是，您将无法访问 `Claims` 组件，如图 17-6 所示。为什么呢？

![图 17-6 未经授权的用户](img/469993_3_En_17_Fig6_HTML.jpg)

## 提升角色声明

哪个声明表示用户的角色？使用声明非常灵活，因此您可以使用任何声明。这就是为什么我们需要告诉 OIDC 中间件哪个声明代表角色，所以在 Blazor 项目中，我们需要设置 `userOptions.RoleClaim` 属性，如清单 [17-27] 所示。

```csharp
builder.Services.AddOidcAuthentication(options =>
{
    builder.Configuration.Bind("oidc", options.ProviderOptions);
    // 指明哪个声明包含用户的角色
    options.UserOptions.RoleClaim = "role";
});
```

清单 17-27 指定角色声明
```

## 使用基于策略的访问控制

再次运行。使用拥有管理员角色的 `peter@u2u.be` 登录。你应该能看到 `Claims` 路由。再用 `student@u2u.be` 登录，你会看到未授权消息。也许当用户不是管理员时，我们应该隐藏 `Claims` 链接？通过用 `<AuthorizeView Roles="admin">` 包裹 `claims` 的 `NavLink` 来更新 `NavMenu` 组件，如清单 [17-28] 所示，这应该能解决问题。

```
Home
Counter
Fetch data
Claims
```

**清单 17-28** 使用带 `Roles` 的 `AuthorizeView`

我们稍微改变主意，决定只有 `country` 声明设为 `Belgium` 的用户才能看到天气预报。为此，我们将重用上一章创建的 `FromBelgium` 策略。首先，我们需要在身份提供者项目和 Blazor 项目中都启用 `country` 作用域。

### 更新作用域

更新 `IdentityProvider` 项目中的 `GetClients` 方法，向 `AllowedScopes` 属性添加一个额外的作用域，如清单 [17-29] 所示。

```
AllowedScopes = {
    IdentityServerConstants.StandardScopes.OpenId,
    IdentityServerConstants.StandardScopes.Profile,
    "u2uApi",
    "roles",
    "country"
}
```

**清单 17-29** 向身份提供者添加 `Country` 作用域

按清单 [17-30] 更新 Blazor 项目的 `appsettings.json`。

```
{
  "oidc": {
    "Authority": "https://localhost:5011/",
    "ClientId": "BlazorWasm",
    "ResponseType": "code",
    "DefaultScopes": [
      "openid",
      "profile",
      "u2uApi",
      "roles",
      "country"
    ],
    "PostLogoutRedirectUri": "authentication/logout-callback",
    "RedirectUri": "authentication/login-callback",
  }
}
```

**清单 17-30** 向 Blazor 客户端添加 `Country` 作用域

如果你愿意，可以再次运行解决方案以验证你已获得 `country` 声明。

### 添加策略

是时候将 `FromBelgium` 策略添加到你的 Blazor WASM 项目中了。将 `Blazor.Shared.OpenIdConnect` 项目作为项目引用添加到 `Blazor.Wasm.OpenIdConnect` 项目中。然后在 `Program.Main` 的末尾，但在 `await builder.Build().RunAsync();` 之前，添加清单 [17-31]。这将在我们的客户端项目中启用 `FromBelgium` 策略。

```
builder.Services.AddAuthorizationCore(options =>
{
    options.AddPolicy(Policies.FromBelgium,
        Policies.FromBelgiumPolicy());
});
```

**清单 17-31** 启用策略授权

现在在 `WeatherService` API 中启用此策略。我们在上一章已经完成了大部分工作，因此只需使用 `FromBelgium` 策略保护 `WeatherForecastController.Get` 方法，如清单 [17-32] 所示。

```
[Authorize(Policy = Policies.FromBelgium)]
public IEnumerable Get()
```

**清单 17-32** 使用策略保护 API

运行你的项目，并使用 `peter@u2u.be` 登录。你应该能够访问天气预报，因为该用户的 `country` 声明值为 `Belgium`。现在再用 `student@u2u.be` 尝试，该用户的 `country` 声明值不同。你会得到一个错误。打开浏览器的调试器，在控制台选项卡中查看此错误，如图 [17-7] 所示，你应该会看到状态码 `403`（禁止访问）。

![../images/469993_3_En_17_Chapter/469993_3_En_17_Fig7_HTML.jpg](img/469993_3_En_17_Fig7_HTML.jpg)

**图 17-7** 使用错误声明访问 API

同样，我们可以通过隐藏 `NavMenu` 中的 `Fetch data` 链接来阻止用户访问此资源，如清单 [17-33] 所示。

```
Fetch data
```

**清单 17-33** 隐藏 `NavLink`

# 摘要

在本章中，我们使用 OpenId Connect 来保护一个 Blazor WebAssembly 项目。我们为此应用程序配置了身份提供程序，然后继续使用身份验证。接着，我们使用 `AuthorizationMessageHandler` 附加访问令牌，以便调用受保护的 API。此外，我们还使用了基于角色的访问控制和基于策略的访问控制来保护部分组件和资源。

# 索引

## A

- `Access tokens`
- `AccountOptions` 类
- `Actions`
- `AddCookie` 方法
- `AddLineSegment` 方法
- `AddOpenIdConnect` 方法
- `AddSegments` 方法
- `AddSigningCredentials` 方法
- `AddSingleton`
- `AddTransient`
- 预先编译 (AOT)
- AngleSharp Diffing 库
- `AnimalSelected` 方法
- `AnimalSelector` 组件
- `AppFeature` 类
- ASP.NET 应用程序
- ASP.NET Core
  - `PizzasController`
  - 服务
  - URI
- ASP.NET Core MVC
- 异步通信
- 异步 JavaScript 和 XML (Ajax)
- 异步方法
- 异步重新渲染
- `async` 模式
- 身份验证
- `AuthenticationStateProvider` 类
- 授权
- 授权码流程 (Authorization Code flow)
- `AuthorizationMessageHandler`
- `AuthorizeView`
- `AuthorizeView` 模板化组件
- Azure Data Studio

## B

- `Blazor`
  - 浏览器的内存/回路 (circuit)
  - 浏览器存储
  - 定义
  - 本地存储
  - Razor 效果
  - Redux
  - 服务器
  - URL
- `Blazor 应用程序`
  - 托管应用程序
  - 部署模型
  - Microsoft Azure
  - 发布应用程序
  - 发布配置文件
  - WebAssembly
  - base 标签
  - 创建网站
  - 修复 GitHub 404 错误
  - GitHub
  - 禁用 Jekyll
  - GitHub 上的简单网站
  - 网站
  - WASM 项目
- `Blazor 引导过程`
- `Blazor.Communication.Client` 项目
- `Blazor.Communication.Shared` 项目
- `Blazor 组件`
  - 在 VS 中添加项
  - `Alert` 组件
  - `@ChildContent`
  - `@if`
  - `Index.razor`
  - `<div>` 元素
  - `RenderFragment`
  - `ToggleAlert` 方法
  - VS IntelliSense
  - `@code`
  - `ComponentBase` 类
  - 扩展
  - 索引页
  - 简单警告框
  - `SurveyPrompt`
- `Blazor 错误边界`
- `Blazor 项目`
  - 客户端项目
    - `App` 组件
    - `div` 标签
    - `Index` 组件
    - `index.html`
    - `<script>` 元素
    - `main` 方法
  - `Counter` 屏幕
  - 创建项目
  - `dotnet` CLI
  - `Fetch data` 屏幕
  - 主页
  - `Index` 组件
  - 布局组件
  - 先决条件
  - 在 VSC 中运行
  - 服务器项目
    - `ASPNETCORE_ENVIRONMENT`
    - `Configure` 节
    - `launchSettings.json` 文件
    - 中间件
    - `Program.cs`
    - `UseDeveloperExceptionPage` 中间件
  - 共享项目
  - 单页应用 (SPA)
  - `SurveyPrompt`
  - 模板
  - VS
  - VSC
- `Blazor 路由`
  - base 标签
  - 汉堡按钮
  - 导航
  - `NavLink` 组件
  - `NavMenu` 组件
  - `Router` 安装
  - 路由模板
  - 切换按钮
- `Blazor Server`
  - 优点/缺点
  - 渲染树
  - 运行时模型
- `Blazor Server 应用程序`
  - API
  - 登录
- `Blazor Server 组件`
- `Blazor Server 实验`
- `BlazorWasm`
- `Blazor WebAssembly`
- Bootstrap
- Bootstrap 4
- 浏览器
- 缺陷 (Bugs)
  - 编码
  - 修复
  - 集成
  - 发布后
  - 需求
  - 测试
- `bUnit` 测试
  - `Blazor 组件`
  - 级联参数
  - 组件交互
    - Act 阶段
    - Assert 阶段
  - `Counter` 组件
  - 库
  - `MouseTracker` 组件
    - `MouseTrackerShould` 类
  - `Counter` 组件
    - `CounterShould` 类
  - 定义
  - `Find` 方法
  - `MarkupMatches` 方法
  - 传递参数
    - 编译器
    - IntelliSense
    - 消息
    - 使用 `nameof` 传递属性名
    - 基于字符串的编程
    - 使用 Theory 测试不同用例
  - `TwoWayCounter` 组件
    - `TwoWayCounterShould` 测试类
  - `razor`
    - `ChildContent`
    - `_Imports.razor` 文件
  - `MarkupMatches` 方法
  - 传递参数
  - `RCounterShould` 组件
  - 需求
  - `RTemplatedListShould` 组件
  - 编写测试
    - `RenderFragment`
    - 多次调用 `AddChildContent`
    - `Add<ListItem, string>`
    - `Alert` 组件
    - `AlertShould` 类
    - `ChildContent`
    - `Enumerable.Repeat` 方法
    - `ItemContent` 参数
    - lambda 函数
    - `ListItem` 组件
    - `RenderFragment<TItem>`
    - `RenderItemsCorrectly` 方法
    - `TemplatedList` 组件
    - `TemplatedListShould` 类
    - `TwoWayCounter`
    - `RenderParagraphCorrectlyWithInitialZero` 方法
    - 语义比较
    - 测试输出
    - 双向数据绑定/事件
    - `FluentAssertions`
    - `Increment` 属性
    - `SetParametersAndRender` 方法
    - 测试
    - 与 xUnit 配合使用
- `ByteString.CopyFrom` 方法

## C

- `Caller` 属性
- `CascadingAuthenticationState` 组件
- 级联属性
  - 更改
  - `CustomerEntry` 组件
    - `customer` 参数
    - `EditContext` 属性
    - `EditContext.NotifyFieldChanged` 方法
    - `InputWatcher` 类
  - 双向数据绑定
- 级联值和参数
  - 歧义
  - `CascadingParameter` 特性
  - `CascadingValue` 组件
  - `CounterData` 类
  - `GrandChild` 组件
  - `GrandMother` 组件
  - `INotifyPropertyChanged`
- C# 泛型
- 更改检测
  - 添加按钮
  - 自动递增
  - `Blazor` 运行时
- `currentCount`
- `discards`
- `lambda function`
- `re-render`
- `StateHasChanged method`
- `.NET Timer`
- `Child component`
- `Circuit`
- `Claims based security`
- `ClaimsPrincipal instance`
- `Code challenge method`
- `Code First`
- `Code-first migration`
- `Command Line Interface (CLI)`
- `Component library`
  - `add components`
  - `create`
  - `refer`
  - `static resources`
  - `using`
- `ComponentMetaData class`
- `Component under test`
- `ConfigurationExtensions class`
- `Configure method`
- `ConfigureServices method`
- `ConsoleOrderService class`
- `Content negotiation`
- `Context argument`
- `Context parameter`
- `CORS middleware`
- `CounterLocalStorage component`
- `Cross-Origin Requests`
- `CRUD operations`
- `CultureController class`
- `CultureInfo class`
- `CultureInfo instances`
- `CurrentCount property`
- `CurrentCulture property`

## D

- `Database`
- `Database-First`
- `Data binding`
  - `one-way`
  - `SeeOne-way data binding`
  - `two-way`
  - `SeeTwo-way data binding`
- `Data Transfer Objects (DTO)`
- `Debugging client-side Blazor`
  - `VS`
  - `IncrementCount method`
  - `launchSettings.json File`
  - `Locals debugger window`
  - `VSC`
  - `breakepoint`
  - `inspecting variables`
  - `JavaScript Preview Debugger`
  - `WASM Debugging Extension`
- `DeleteClaims method`
- `Dependency injection`
  - `adding`
  - `constructor`
  - `property`
- `Dependency Inversion`
  - `configure`
  - `using`
- `Document Object Model (DOM)`
- `Don’t Repeat Yourself (DRY)`
- `Dotnet-ef tool`
- `DotNet.invokeMethod`
- `DotNet.invokeMethodAsync function`
- `DotNetObjectRef`
- `drawLine method`
- `Dumb and Smart Components`
- `DynamicComponent component`
- `Dynamic page`

## E

- `EcmaScript`
- `Eich, B.`
- `ElementReference`
- `Entities`
- `Entity Framework Core (EF)`
  - `code-first migration`
  - `database connection`
  - `generate database`
- `Event handling`
  - `arguments`
  - `data binding`
  - `IncrementCount() method`
- `Extension methods`

## F

- `Factory`
- `Fake implementations`
  - `dependencies`
  - `fake objects`
- `FetchData component`
  - `FetchDataShould class`
  - `output`
  - `runtime`
  - `mock`
  - `Assert phase`
  - `definition`
  - `dummies`
- `FetchData component`
  - `FetchDataShould class`
  - `ILogger`
  - `IWeatherService`
  - `MOQ`
  - `testing`
  - `UseWeatherService`
  - `stubs`
  - `definition`
- `FetchData component`
  - `IWeatherService`
  - `MOQ`
  - `testing`
  - `UseWeatherService`
- `FetchData component`
- `FetchDataResultAction`
- `FindFirst method`
- `Flux`
- `Fluxor`
  - `adding action`
  - `Blazor`
  - `creating store`
  - `definition`
  - `implementing reducer`
- `FocusAsync method`
- `ForAddress method`
- `ForecastGrpcService`
- `Forecasts property`
- `Framework-dependent deployment`
- `FromDateTime method`
- `FromRoute/FromBody attribute`

## G

- `Generic type`
- `GetAllSegments method`
- `GetAsync method`
- `GetAuthenticationStateAsync method`
- `GetClients method`
- `getContext method`
- `GetForecastAsync method`
- `getForecasts method`
- `GetFromJsonAsync method`
- `GetIdentityResources method`
- `GetLocalizationOptions method`
- `GetMeasurementsPage method`
- `GetMenu method`
- `GetPizzas method`
- `GetRequiredService method`
- `GetUsers method`
- `Git`
- `GitHub`
- `Globalization`
- `Global scope`
- `Google Maps`
- `Grid templated component`
- `gRPC`
  - `client project`
  - `enabling client`
  - `ForecastGrpcService`
  - `packages`
  - `updating FetchData component`
  - `definition`
  - `IDL`
  - `pros/cons`
  - `protocol buffers`
  - `proto files, network interchange`
  - `installing`
  - `service contract`
  - `REST`
  - `server implementation`

## H

- `HandleAsync method`
- `HardCodedMenuService class`
- `HasConversion<string>() method`
- `Hello World`
- `Hot reload`
  - `NET CLI`
  - `VS`
- `HttpClient class`
- `HttpClientJsonExtensions class`
- `HTTP headers`
- `HTTP Status Codes`
- `hubConnection’s SendSegments method`
- `Hybrid flow`
- `Hypertext Transfer Protocol (HTTP)`

## I

- `IAsyncDisposable interface`
- `Identity provider`
  - `access token`
  - `adding clients`
  - `adding login`
  - `API`
  - `JWT`
- `IdentityServer4`
- `IDisposable`
- `IIS`
- `IJSInProcessRuntime`
- `IJSRuntime instance`
- `Image property`
- `IncrementCounter method`
- `Init method`
- `InitSegments method`
- `@inject`
- `InsertOrder method`
- `InsertPizza method`
- `Integrated development environments (IDE)`
- `Integration tests`
- `Interface Definition Language (IDL)`
- `Internationalization`
- `Internet Information Services (IIS)`
- `Inversion-of-Control Container (IoCC)`
- `InvokeAsync<T> method`
- `invokeMethodAsync function`
- `IPrincipal interface`
- `IsLoading property`
- `Isolation frameworks`
- `ItemList component`

## J

- `JavaScript`
  - `C#`
  - `glue functions`
  - `Interop`
  - `.NET IJSRuntime`
  - `passing reference`
- `Interop, local storage service`
  - `modules`
  - `.NET methods, calling`
- `JavaScript Object Notation (JSON)`
- `jQuery`
- `JSInterop Blazor application`
- `JSInvokable attribute`
- `JSON serialization`
- `JsonSerializerOptions`
- `JSON Web Token (JWT)`
- `JSRuntime`
- `Just-In-Time (JIT)`

## K

- `Kestrel`

## L

- `Lambda Functions`
- `Language picker`
  - `adding users`
- `MainLayout`
  - `markup`
- `Layout components`
  - `configuration`
  - `App.razor`
  - `ErrorLayout`
  - `ErrorLayout.razor.css`
  - `RouteView`
  - `LayoutComponentBase`
  - `MainLayout`
  - `MainLayout.razor`
  - `setting`
  - `_Imports.razor`
  - `@layout`
  - `MainLayoutRight`
  - `reverse`
- `懒加载`
  - `程序集`
  - `App.razor`
  - `BlazorWebAssemblyLazyLoad`
  - `依赖注入`
  - `加载中`
  - `导航 UI`
  - `OnNavigate 方法`
  - `OnNavigateAsync`
  - `运行时错误`
  - `依赖项`
  - `FetchData 组件`
  - `IWeatherServiceFactory`
  - `OnNavigate 方法`
  - `WeatherService 类`
- `库`
- `生命周期钩子`
  - `异步方法`
  - `清理`
  - `IDisposable`
- `LifeCycle 组件`
  - `Blazor 运行时`
  - `代码`
  - `FetchData 组件`
  - `@implements 语法`
  - `Index 组件`
  - `标记`
  - `OnParametersSet 方法`
  - `输出`
  - `进程`
  - `SetParametersAsync 方法`
  - `ShouldRender 方法`
- `LifeCycle 组件`
  - `代码`
  - `OnAfterRender 方法`
  - `OnAfterRenderAsync 方法`
  - `OnInitialized`
  - `OnInitializedAsync`
  - `OnParametersSet`
  - `OnParametersSetAsync`
  - `SetParametersAsync 方法`
  - `ShouldRender 方法`
- `生命周期依赖`
- `ListView2 组件`
- `加载 UI`
- `区域设置`
- `本地化`
  - `本地化版本`
  - `第一个资源文件`
  - `资源查找`
  - `SurveyPrompt`
  - `localizer.GetString 方法`
- `localStorage 服务`
- `LocalStorage 服务`
- `<base/> 元素`

## M

- `MapBox`
- `MapControllers 方法`
- `火星气候轨道器`
- `MenuService 服务`
- `MenuService 类`
- `MicrosoftBlazorBook`
- `Microsoft.Extensions.Localization 命名空间`
- `模拟`
- `Mono`
- `MOQ`
- `MSSQLLocalDB 数据库服务器`
- `多平台应用 UI (MAUI)`
- `MVVM`

## N

- `导航`
- `NavigationManager`
- `navigationManager.ToAbsoluteUri 方法`
- `NavLink`
- `NavLinkMatch.All`
- `NavLinkMatch.Prefix`
- `NavMenu`
- `嵌套布局`
  - `_Imports.razor`
  - `Index 组件`
  - `NestedLayout.razor`
  - `样式`
- `.NET 方法`
- `NonVirtualMeasurements 组件`
- `NuGet 包`
- `可为空引用类型`
  - `C#`
  - `标志`
  - `可为空编译器选项`
  - `项目文件`
  - `引用`
  - `构造函数`
  - `库`
  - `.NET`
  - `可为空名称`
  - `空包容运算符`
  - `空指针`
  - `person 类`
  - `可为空值类型`
  - `空包容运算符`

## O

- `对象交互测试`
- `对象关系映射器`
- `OnAfterRender`
- `OnAfterRenderAsync 方法`
- `单向数据绑定`
  - `特性绑定`
  - `条件特性`
  - `Counter 页面`
  - `Counter.razor`
  - `@currentCount razor`
  - `OnInitializedAsync`
  - `OnInitialized 方法`
  - `OnInitialized`
  - `OnInitializedAsync 方法`
  - `OnModelCreating 方法`
  - `OnParametersSet`
  - `OnParametersSetAsync`
- `OpenId 方法`
- `OpenId Connect`
  - `访问令牌`
  - `API`
  - `应用组件`
  - `Blazor 服务端`
  - `声明`
  - `配置`
  - `ID 令牌`
  - `索引组件`
  - `URI`
  - `URL`
  - `用户同意`
- `OrderService 类`
- `Outlook Web Access (OWA)`
- `Outlook Web 应用程序`
- `输出缓存`
- `OwningComponentBase 类`

## P, Q

- `父子通信`
  - `Blazor 运行时`
  - `ComponentBase`
  - `Dismissible`
  - `EventCallback<T>`
  - `InvokeAsync 方法`
  - `ShowAlert 属性`
  - `ShowChanged`
  - `Timer 组件`
  - `StateHasChanged 方法`
  - `Timer 类`
  - `Timer 组件`
  - `ToggleAlert 方法`
- `双向数据绑定`
  - `Alert`
  - `Dismissible 类`
  - `Dismissible Show 属性`
  - `Index 页面`
  - `消息`
  - `属性`
  - `ShowAlert 属性`
  - `ShowChanged 委托属性`
  - `更新 UI`
- `路由中传递参数`
- `持久性忽略`
- `Pig-Wig 语法`
- `PizzaController 类`
- `PizzaItem 组件`
- `PizzaList 组件`
- `Pizza 微服务`
- `POST`
- `测试`
- `PizzaPlace`
  - `锚点`
  - `CurrentPizza 属性`
  - `依赖注入`
  - `哑组件`
  - `Index 组件`
  - `导航`
  - `PizzaInfo 类`
  - `PizzaInfo 组件`
  - `PizzaInformation`
  - `PizzaItem 组件`
  - `PizzaList 组件`
  - `ShowPizzaInformation`
  - `智能组件`
  - `状态类`
  - `状态单例实例`
- `PizzaPlace 应用程序`
  - `leaflet 库`
  - `地图组件`
  - `地图 JavaScript 库`
  - `地图提供者，注册`
  - `地图 Razor 库`
  - `标记`
- `PizzaPlace.Client 项目`
  - `PizzaPlace 组件`
  - `PizzaPlaceDbContext 类`
- `将 PizzaPlace 拆分为组件`
  - `CustomerEntry 组件`
  - `代码`
  - `Index 组件`
  - `标记`
  - `禁用提交按钮`
  - `菜单`
  - `PizzaItem 组件`
  - `代码`
  - `Index 组件`
  - `参数`
  - `PizzaList 组件`
  - `Index.razor`
  - `标记`
  - `PizzaItem 组件`
  - `PizzaList.razor`
  - `ShoppingBasket 组件`
  - `代码`
  - `Index`
  - `标记`
  - `对比 PizzaList 组件`
  - `元组`
- `PizzaPlace.Server 项目`
- `PizzaPlace 单页应用程序`
  - `AddToBasket 方法`
  - `Add 方法`
  - `断点`
  - `调试器`
  - `lambda 函数`
  - `@onclick 事件处理程序`
  - `订购披萨`
  - `PizzaPlace 的菜单`
  - `AddToBasket 方法`
  - `订购披萨`
  - `Basket 类`
  - `转换值`
  - `Customer 类`
  - `客户信息`
  - `添加元素`
  - `输入详情`
  - `PlaceOrder 方法`
  - `调试`
  - `DebuggingExtensions 类`
  - `显示状态`
  - `状态更改`
  - `Menu 类`
  - `open-iconic`
  - `Pizza 类`
- `PizzaPlace 项目`
  - `共享项目`
  - `购物篮`
  - `当前订单`
  - `显示`
  - `GetPizza 方法`
  - `RemoveAt 方法`
  - `RemoveFromBasket 方法`
  - `LINQ Select 方法`
  - `State 类`
  - `元组`
  - `Spiciness 类`
  - `State 类`
  - `UI 选项类`
- `用户界面 (UI)`
  - `HTML`
  - `迭代`
  - `菜单`
- `PizzaPlace` 菜单
- `using` 语句
- 基于策略的访问控制 (`PBAC`)
  - 添加策略
  - 更新作用域
- `PostAsJsonAsync` 扩展方法
- `PostLogoutRedirectUris` 属性
- `POST` 方法
- `ProductList` 组件
- 用于代码交换的证明密钥 (`PKCE`)
- `Protocol Buffers`
- `pure function`
- `PutAsJsonAsync` 扩展方法
- `PUT` 方法

## R

- `Razor`
  - `@code` 节
  - 定义
  - `SurveyPrompt.razor`
  - `Title` 属性
- `Razor` 页面
- `Razor` 模板
- 实时应用程序
- `RedirectToLogin` 组件
- `ReduceFetchDataAction` 方法
- `Redux` 模式
  - `actions`
  - `application`
  - `definition`
  - `reducers`
  - `views`
- `@ref` 特性
- `@ref`
- 正则表达式
- 生产发布 (`RTM`)
- 远程过程调用 (`RPC`)
- `RenderFragment`
- `RenderFragment<TItem>`
- `Render tree`
- `repeated` 关键字
- 表述性状态转移 (`REST`)
- `Role-based access control`
  - `claims`
  - `RBAC`
  - `role claim`
- 基于角色的访问控制 (`RBAC`)
- `Route constraints`
- `Route templates`

## S

- `Same-origin policy`
- `Scoped` 依赖项
- `Scoped` 生命周期
- `Scopes`
- `Self-contained deployment`
- `Semantic comparison`
  - 自定义
  - 忽略大小写/使用
  - 忽略元素
  - Razor 测试
  - 正则表达式
  - 简单的 Card 组件
  - 单元测试
  - 用于比较标记的字符串
- `SendSegments` 方法
- 服务器引导过程
- `Service` 对象
- `Services`
- `IMenuService`
- 订购披萨
- 设置/获取/删除胶水函数
- `SetAsync` 方法
- `SetParametersAsync`
- `ShoppingBasket` 组件
- `ShouldRender`
- `SignalR`
  - 浏览器
  - 客户端
  - 清理中心连接
  - 实现
  - 通知中心
  - 定义
  - 中心
  - `BoardHub` 类
  - 配置服务器
  - 方法
  - `WhiteBoard` 应用程序
  - 操作
  - 鼠标处理逻辑
  - 绘画片段
- 单页应用程序 (`SPA`)
- `Single Responsibility Principle`
- `Singleton`
- `Singleton` 生命周期
- `Singleton` 模式
- 慢速网络
- `SQLite` 连接
- `SQL Server`
- `Stack-based virtual machine`
- `Startup` 的 `Configure` 方法
- `State`
- `Stateful programming`
- `StateHasChanged`
- `StateManagementWASM` 应用程序
- `State verification tests`
- `Static page`
- `StoreInitializer` 组件
- `Stub`
- 被测系统 (`SUT`)
- `SubResource Integrity Checking`
- `Success` 属性
- `Swagger`

## T

- `Task.FromResult` 方法
- `Templated components`
- `Tight-coupling`
- `TItem`
- `Token`
- `Transient`
- `Transient` 生命周期
- `Transpiling`
- 单元测试的三 A (`Triple A`)
- `Tuples`
- `Two-way data binding`
  - 添加增量
  - `@bind:event` 语法
  - 绑定到事件
  - `@bind` 语法
  - 双向
  - 事件传播
  - 事件处理程序
  - `mousemove` 事件
  - 停止
  - 格式化日期
  - `IncrementCount` 方法
  - 阻止默认操作
- `@typeparam`

## U

- `Unit testing`
  - 自动化/可重复
  - `Blazor` 组件
  - `bUnit`
  - `xUnit`
  - 一致性
  - 生命周期，开发
  - 运行/审查
  - `.NET Core Test Explorer` 扩展
  - 结果
  - 设置
  - `Test Explorer`
  - 测试失败
  - `VSC`
  - 合理性检查
  - 慢速资源
  - 测试方法
  - 测试通过
  - 理论
- 统一资源标识符 (`URI`)
- `UpdateCounter` 方法
- `UseCors` 方法
- `UseRequestLocalization` 方法
- `UseRouting` 和 `UseEndpoints` 方法
- `@using` 语句
- `@using WhiteBoard.Client` 语句

## V

- `Validation`
  - 添加注解
  - `CSS` 规则
  - `CSS` 样式
  - `DataAnnotationsValidator` 组件
  - `EditForm`
  - 错误
  - 反馈
  - 自定义的
  - 无效类
  - 修改类
  - 有效类
  - 验证消息类
  - `InputText`
  - `System.ComponentModel.Annotations`
  - `ValidationMessage`
  - `ValidationSummary` 组件
  - `Value` 属性
- 视图和视图模型
  - `DismissibleAlert` 组件
  - 代码
  - 标记
  - 分部类
  - 分部类
- `Virtualization`
  - 添加分页
  - 显示行
  - `Virtualize` 组件
  - `Virtualize` 组件
  - `VirtualMeasurements` 组件
- `Visual Studio Code`
- `Visual Studio Code` (`VSC`)
- `Visual Studio` (`VS`)

## W

- 战争
  - 第一个浏览器
  - 第二个浏览器
- `WASM` 引导过程
  - 浏览器的开发者工具
  - 浏览器的存储
  - 下载大小
  - `index.html` 文件
  - `.NET` 运行时
  - 网络日志
  - `Network` 选项卡
- `WeatherForecast` 类
- `WeatherForecastController` 类
- `WeatherForecastController.Get` 方法
- `WeatherForecastService`
- Web 应用程序
- WebAssembly (`WASM`)
  - `Blazor`
  - `DOM` 生成过程
  - `IncrementCount` 方法
  - Razor 文件
  - 渲染树
  - 浏览器
  - 编译器
  - 定义
  - 执行过程
  - `Google Earth`
  - `Mono`
  - `Windows 2000`
- `WebSockets`
- `Window`
- Windows Communication Foundation (`WFC`)
- Windows Presentation Foundation (`WPF`)

## X, Y, Z

- `xUnit`