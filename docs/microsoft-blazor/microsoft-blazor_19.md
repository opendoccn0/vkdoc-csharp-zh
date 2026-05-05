# 代码清单 9-14 的第一部分

代码清单 9-14 的第一部分包含一个**切换**按钮，用于隐藏和显示导航菜单。该按钮仅在窄屏设备（如手机）上可见。如果你想查看它，请运行应用程序并将浏览器宽度调小，直到右上角出现汉堡菜单按钮，如图 9-4 所示。点击该按钮即可显示导航菜单，再次点击则隐藏菜单。

![../images/469993_3_En_9_Chapter/469993_3_En_9_Fig4_HTML.jpg](img/469993_3_En_9_Fig4_HTML.jpg)

**图 9-4**  
窄屏设备上应用程序显示的切换按钮

其余标记代码包含导航菜单，该菜单由多个 `NavLink` 组件构成。下面我们来看看 `NavLink` 组件。

`NavLink` 组件是锚元素 `<a/>` 的一个特化版本，用于创建导航链接（也称超链接）。当浏览器的 URI 与 `NavLink` 的 `href` 属性匹配时，它会自动应用一个 CSS 样式（如果需要自定义，对应 `active` CSS 类），以标识当前路由。例如，请看代码清单 9-15。

```
Counter
```

**代码清单 9-15**  
计数器路由的 NavLink

当浏览器的 URI 以 `/counter` 结尾（忽略查询字符串等）时，此 `NavLink` 将应用激活样式。我们再来看代码清单 9-16 中的另一个例子。

```
Home
```

**代码清单 9-16**  
默认路由的 NavLink

当浏览器的 URI 为空（仅包含站点 URL）时，代码清单 9-16 中的 `NavLink` 将被激活。但这里有一个特殊情况。通常，`NavLink` 组件只匹配 URI 的结尾部分。例如，`/counter` 会匹配代码清单 9-15 中的 `NavLink`。但对于空 URI，它会匹配所有路由！这就是为什么在空 URI 这种特殊情况下，你需要告知 `NavLink` 匹配整个 URI。这是通过 `Match` 属性实现的，其默认值为 `NavLinkMatch.Prefix`。如果你希望匹配整个 URI，则使用 `NavLinkMatch.All`，如代码清单 9-16 所示。

## 设置路由模板

Blazor 中的路由组件会检查浏览器的 URI，并搜索匹配的组件路由模板。那么如何设置组件的路由模板呢？打开代码清单 9-8 中的 `Counter` 组件。该文件顶部包含 `@page "/counter"` 这个 Razor 指令，它定义了路由模板。路由模板是一个与 URI 匹配的字符串，可包含参数，随后你可以在组件中使用这些参数。

通过在路由中传递参数，可以改变组件显示的内容。例如，可以传递产品 ID，根据 ID 查找产品详情，并用它来展示产品信息。来看一个示例：修改 `Counter` 组件，添加另一个路由模板来设置 `CurrentCount` 参数，如代码清单 9-17 所示。这个例子说明了几个要点。首先，你可以拥有多个 `@page` Razor 指令，因此 `/counter` 和 `/counter/55` 都会路由到 `Counter` 组件。第二个 `@page` 指令会通过路由设置 `CurrentCount` 参数属性，并且在 `@page` 指令中参数名称不区分大小写。当然，参数需要放在花括号内，以便路由识别。

```
@page "/counter"
@page "/counter/{currentCount:int?}"
@layout MainLayoutRight
Counter
Current count: @CurrentCount
<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>
@code {
    [Parameter]
    public int CurrentCount { get; set; }
    private void IncrementCount()
    {
        CurrentCount++;
    }
}
```

**代码清单 9-17**  
定义带参数的路由模板

就像 ASP.NET MVC Core 中的路由一样，你可以使用**路由约束**来限制要匹配的参数类型。例如，如果使用 `/counter/Blazor` 这样的 URI，路由模板将不会匹配，因为该参数不是整数值，路由也就找不到任何可匹配的组件。如果你使用的参数不是字符串类型，约束甚至是强制性的；否则路由无法将参数转换为正确的类型。通过在参数后加冒号来指定约束，例如 `@page "/counter/{currentCount:int}"`。也可以像代码清单 9-17 那样，在约束后加上问号使参数变为可选。

其他路由约束的列表见表 9-1。每个约束都对应着相应的 .NET 类型。

**表 9-1**  
路由约束

| 约束       |
|------------|
| bool       |
| datetime   |
| decimal    |
| double     |
| float      |
| guid       |
| int        |
| long       |

如果你以纯 C# 组件的方式构建组件，则需在类上应用 `RouteAttribute`，并将路由模板作为参数传入。`@page` 指令最终也会被编译为此形式。

## 重定向到其他页面

如何使用路由导航到另一个组件？有三种方式：使用标准锚元素、使用 `NavLink` 组件、或者使用代码。我们先从普通的锚标签开始。

如果使用相对 `href`，锚标签（`<a/>` HTML 元素）的使用非常简单。例如，在代码清单 9-17 的按钮下方添加代码清单 9-18。

```
<a class="btn btn-primary" href="/">Home</a>
```

**代码清单 9-18**  
使用锚标签进行导航

该链接已通过 Bootstrap 4 样式化为按钮。运行应用程序并导航到 `Counter` 组件。点击“Home”按钮即可导航到路由模板匹配 `/` 的 `Index` 组件。`NavLink` 组件底层使用的也是锚点，因此用法类似。唯一的区别是 `NavLink` 组件在匹配路由时会应用 `active` 类。通常，你只在 `NavMenu` 组件中使用 `NavLink`，但也可以自由地用其替代普通锚点。

在代码中进行导航也是可行的，但需要通过依赖注入获取 `NavigationManager` 类的实例。该实例允许你检查页面的 URI，并提供了一个实用的 `NavigateTo` 方法。此方法接受一个字符串参数，该字符串将成为浏览器的新 URI。

我们尝试一个例子：修改 `Counter` 组件，如代码清单 9-19 所示。

```
@page "/counter"
@page "/counter/{currentCount:int?}"
@layout MainLayoutRight
@inject NavigationManager navigationManager
Counter
Current count: @CurrentCount
<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>
<button class="btn btn-primary" @onclick="StartFrom50">Start from 50</button>
<a class="btn btn-primary" href="/">Home</a>
@code {
    [Parameter]
    public int CurrentCount { get; set; }
    private void IncrementCount()
    {
        CurrentCount++;
    }
    private void StartFrom50()
    {
        navigationManager.NavigateTo("/counter/50");
    }
}
```

**代码清单 9-19**  
使用 NavigationManager

通过 `@inject` Razor 指令告知依赖注入系统，为你提供一个 `NavigationManager` 的实例，并将其放入 `navigationManager` 字段中。`NavigationManager` 是 Blazor 开箱即用、通过依赖注入提供的一种类型。然后添加一个按钮，点击时调用 `StartFrom50` 方法。该方法使用 `NavigationManager` 调用 `NavigateTo` 方法导航到另一个 URI。运行应用程序并点击“Start from 50”按钮，你应当会导航到 `/counter/50`。


## 理解基标签（Base Tag）

导航时请不要使用绝对 URI。为什么？因为当你在互联网上部署应用程序时，基 URI 会发生变化。Blazor 使用的是 `<base/>` HTML 元素，所有相对 URI 都会与这个 `<base/>` 标签结合。

`<base/>` 标签在哪里？对于 Blazor WebAssembly，打开 Blazor 项目的 `wwwroot` 文件夹，然后打开 `index.html`，如代码清单 9-20 所示。

代码清单 9-20. index.html

![../images/469993_3_En_9_Chapter/469993_3_En_9_Figa_HTML.gif](img/469993_3_En_9_Figa_HTML.gif)![../images/469993_3_En_9_Chapter/469993_3_En_9_Figb_HTML.gif](img/469993_3_En_9_Figb_HTML.gif)

如果你使用的是 Blazor Server，则可以在 `_Host.cshtml` 中找到基标签。

在生产环境部署时，你只需要更新基标签即可。例如，你可能将应用程序部署到 [`https://online.u2u.be/selfassessment`](https://online.u2u.be/selfassessment)。在这种情况下，你需要将 base 元素更新为 `<base href="/selfassessment" />`。为什么要这样做？如果你部署到 [`https://online.u2u.be/selfassement`](https://online.u2u.be/selfassement)，Counter 组件的 URI 就会变为 [`https://online.u2u.be/selfassessment/counter`](https://online.u2u.be/selfassessment/counter)。路由会忽略基 URI，因此它仍能按预期匹配到 counter。你只需指定一次基 URI，如代码清单 9-20 所示。

你还可以通过 `NavigationManager.BaseUri` 属性访问基 URI（带尾部斜杠）。这对于向某些 JavaScript 库传递绝对 URI 可能很有用。我们将在下一章讨论 JavaScript 互操作性。

## 使用路由实现懒加载

Blazor 应用中的某些组件可能不会频繁使用。但即便如此，Blazor 在运行应用程序之前也需要将这些组件加载到浏览器中。对于大型应用程序，这意味着你的应用加载时间会更长。不过，使用 Blazor 我们可以在需要时再加载组件。这称为懒加载。

### 懒加载组件库

懒加载的工作原理是将不常用的组件移动到一个或多个组件库中，然后在需要之前下载它们。我们在第 3 章和第 4 章中讨论了构建组件库。现在让我们从一个项目开始，将这些组件及其依赖项移动到库中，然后对它们进行懒加载。在本书的下载文件中，你应该能找到一个名为 lazy loading 的解决方案。打开它。这个项目看起来应该很熟悉。你应该能够生成并运行此应用程序。现在，为了示例的需要，假设 Counter 和 FetchData 是我们想要懒加载的组件。

我们从 Counter 组件开始。创建一个名为 `LazyLoading.Library` 的 Razor 类库项目。将 Counter 组件移动到该库中。然后在客户端项目中添加对该库的项目引用，并在 `_Imports.razor`（客户端项目中的那个）中添加一条 `@using` 指令。

生成并运行你的解决方案。点击 Counter 链接。嗯，没有找到 Counter。为什么？

当 Router 组件被初始化时，它会从自己的 `AppAssembly` 参数所指定的程序集中搜索带有 `@page` Razor 指令的组件。在我们把 Counter 组件移到 Razor 库之前，Counter 是该程序集的一部分。但现在我们把它移到了 Razor 库中。所以我们需要告诉 Router 组件也要搜索这个库中的可路由组件。这可以通过设置路由器的 `AdditionalAssemblies` 参数轻松完成。打开 `App.razor` 并按代码清单 9-21 所示更新。这里我们将 `AdditionalAssemblies` 参数设置为一个 `List<Assembly>`，其中包含 Counter 组件所在的程序集。现在应用程序应该能够显示 Counter 组件了。

```
@using System.Reflection

<Router AppAssembly="@typeof(Program).Assembly" AdditionalAssemblies="@additionalAssemblies">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
        <FocusOnNavigate RouteData="@routeData" Selector="h1" />
    </Found>
    <NotFound>
        <PageTitle>Not found</PageTitle>
        <LayoutView Layout="@typeof(MainLayout)">
            <p role="alert">Sorry, there's nothing at this address.</p>
        </LayoutView>
    </NotFound>
</Router>

@code {
    private List<Assembly> additionalAssemblies =
        new List<Assembly>
        {
            typeof(Counter).Assembly
        };
}
```

代码清单 9-21 使用 AdditionalAssemblies

我们把 Counter 组件移到了 Razor 库，但应用加载时仍然会加载 Counter 组件。现在该为这个 Razor 库启用懒加载了。首先，我们将指示运行时不要自动加载该程序集，然后在需要时再加载它。

### 标记程序集以进行懒加载

使用编辑器打开客户端项目文件，并按代码清单 9-22 所示添加 `BlazorWebAssemblyLazyLoad` 元素。这会告诉运行时不要自动加载 `LazyLoading.Library.dll`。

```
<Project Sdk="Microsoft.NET.Sdk.BlazorWebAssembly">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    ...
  </PropertyGroup>

  <ItemGroup>
    <BlazorWebAssemblyLazyLoad Include="LazyLoading.Library.dll" />
  </ItemGroup>

</Project>
```

代码清单 9-22 开启懒加载

如果你尝试运行应用程序，将会得到一个运行时错误：

```
Could not load file or assembly 'LazyLoading.Library, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null' or one of its dependencies.
```

### 动态加载程序集

现在我们需要在需要时加载这个程序集。什么时候加载？当我们导航到需要该程序集中某个组件的组件时。我们怎么知道正在导航？Router 组件有一个名为 `OnNavigateAsync` 的事件，我们将利用它来检测是否导航到了使用懒加载组件的组件。然后使用 `LazyAssemblyLoader` 下载该程序集，以便随时使用。

按代码清单 9-23 所示更新 `App.razor`。首先，使用依赖项注入获取 `LazyAssemblyLoader` 的实例。然后通过 `OnNavigate` 方法实现 `OnNavigateAsync` 事件。该方法接收一个 `NavigationContext` 实例，我们检查 `Path` 以判断是否正在导航到 Counter 组件。如果是，我们就加载 Counter 组件对应的程序集（`LazyLoading.Library.dll`），并将其添加到 `additionalAssemblies` 集合中，这样 Router 组件就能扫描其中的路由模板了。

```
@using System.Reflection
@using Microsoft.AspNetCore.Components.WebAssembly.Services
@inject LazyAssemblyLoader assemblyLoader

<Router AppAssembly="@typeof(Program).Assembly" AdditionalAssemblies="@additionalAssemblies" OnNavigateAsync="@OnNavigate">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
        <FocusOnNavigate RouteData="@routeData" Selector="h1" />
    </Found>
    <NotFound>
        <PageTitle>Not found</PageTitle>
        <LayoutView Layout="@typeof(MainLayout)">
            <p role="alert">Sorry, there's nothing at this address.</p>
        </LayoutView>
    </NotFound>
</Router>

@code {
    private List<Assembly> additionalAssemblies =
        new List<Assembly>
        {
        };
    private async Task OnNavigate(NavigationContext context)
    {
        if( context.Path == "counter")
        {
            var assembliesToLoad = new List<string>
            {
                "LazyLoading.Library.dll"
            };
            var assemblies = await assemblyLoader.LoadAssembliesAsync(assembliesToLoad);
            additionalAssemblies.AddRange(assemblies);
        }
    }
}
```

代码清单 9-23 在需要时加载程序集

在运行之前，我们需要配置依赖项注入：

```
builder.Services.AddScoped<LazyAssemblyLoader>();
```

生成并运行应用程序。它应该会启动，当我们点击 Counter 时，浏览器会下载该程序集然后渲染它。

如果网络较慢怎么办？也许我们想在下载程序集时显示一些加载中的 UI？路由器有一个 `Navigating` 的 `RenderFragment`，它会在加载时显示。因此再次更新 `App.razor` 文件，如代码清单 9-24 所示，添加 Navigating UI。

```
<Router AppAssembly="@typeof(Program).Assembly" AdditionalAssemblies="@additionalAssemblies" OnNavigateAsync="@OnNavigate">
    <Found Context="routeData">
        <RouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)" />
        <FocusOnNavigate RouteData="@routeData" Selector="h1" />
    </Found>
    <NotFound>
        <PageTitle>Not found</PageTitle>
        <LayoutView Layout="@typeof(MainLayout)">
            <p role="alert">Sorry, there's nothing at this address.</p>
        </LayoutView>
    </NotFound>
    <Navigating>
        <div>Loading additional components...</div>
    </Navigating>
</Router>
```

代码清单 9-24 显示导航中的 UI

## 懒加载与依赖项

现在让我们尝试懒加载 `FetchData` 组件。该组件使用了一个 `IWeatherService` 实例，该实例由 `WeatherService` 类（位于 Blazor 项目中）实现。我们将把这两者都移到组件库中。

开始将 `FetchData` 组件和 `WeatherService` 类移动到组件库。由于 `WeatherService` 使用了共享项目中的 `IWeatherService`，因此需要添加对共享项目的库项目引用。

现在你的库项目应该可以编译了。

更新 `App.razor` 中的 `OnNavigate` 方法，使其检查 `FetchData` URI，如代码清单 [9-25] 所示。

```
private async Task OnNavigate(NavigationContext context)
{
    if (context.Path == "counter" || context.Path == "fetchdata")
    {
        var assembliesToLoad = new List
        {
            "LazyLoading.Library.dll"
        };
        var assemblies = await assemblyLoader
            .LoadAssembliesAsync(assembliesToLoad);
        additionalAssemblies.AddRange(assemblies);
    }
}
```

代码清单 9-25 用于 FetchData 的 OnNavigate 方法

修正 C# 中的几个命名空间后，项目应该能够生成。但运行时会失败。为什么？在 `Program.cs` 中，你添加了来自懒加载库的 `WeatherService` 类，但该类尚未被加载（因为你告诉运行时不要加载它）。

或许我们可以推迟注册 `WeatherService`？抱歉，这行不通。初始化之后，依赖项注入变为不可变，因此你无法在之后添加依赖项。当然，我们可以将 `WeatherService` 保留在 Blazor 客户端项目中，但让我们假设懒加载它是值得的。是时候引入一个小层了。我们将使用工厂方法来创建依赖项，并使用依赖项注入来注入工厂方法。这需要做一些更改。

**注意**

*工厂* 是一个类，它包含一个创建某个类实例的方法，并隐藏创建过程。例如，工厂可以根据某些业务规则创建实例，其中实例的类取决于这些规则。当然，所有返回的实例都应具有某个公共基类或接口。实际上，依赖项注入使用的 `IServiceProvider` 也是一个工厂，但我们不能在这里使用它，因为它不知道 `WeatherService` 的存在。请使用你喜欢的搜索引擎搜索“C# 中的工厂模式”以了解更多信息。

组件库和 Blazor 客户端应用程序都需要共享工厂接口，因此请将 `IWeatherServiceFactory` 添加到共享项目中，如代码清单 [9-26] 所示。

```
namespace LazyLoading.Shared
{
    public interface IWeatherServiceFactory
    {
        IWeatherService Create();
    }
}
```

代码清单 9-26 IWeatherServiceFactory 接口

更新 `FetchData` 组件，使用 `IWeatherService` 工厂来创建 `IWeatherService` 实例，如代码清单 [9-27] 所示。

```
@page "/fetchdata"
@using LazyLoading.Shared
@inject IWeatherServiceFactory weatherServiceFactory
...
@code {
    private IEnumerable forecasts;
    protected override async Task OnInitializedAsync()
    {
        IWeatherService weatherService = weatherServiceFactory.Create();
        forecasts = await weatherService.GetForecasts();
    }
}
```

代码清单 9-27 更新 FetchData 组件

最后，我们将在客户端项目中实现 `IWeatherServiceFactory` 接口，如代码清单 [9-28] 所示，以创建实际的 `WeatherService`。因为我们只在需要使用工厂时才需要 `WeatherService` 实现，而包含 `WeatherService` 的库将通过懒加载加载，所以这可以正常工作。但是，`WeatherService` 有其自身的依赖项，因此我们需要在工厂中请求这些依赖项并将其传递给实际服务。工厂是一个很小的类，当带有依赖项的实际服务很大时，这种技术就会变得很有吸引力。

```
using LazyLoading.Library.Services;
using LazyLoading.Shared;
using System.Net.Http;
namespace LazyLoading.Client
{
    public class WeatherServiceFactory : IWeatherServiceFactory
    {
        private readonly HttpClient httpClient;
        public WeatherServiceFactory(HttpClient httpClient)
        {
            this.httpClient = httpClient;
        }
        public IWeatherService Create() => new WeatherService(httpClient);
    }
}
```

代码清单 9-28 实现 IWeatherServiceFactory

## 为 PizzaPlace 添加另一个页面

让我们为 PizzaPlace 应用程序添加一个详情页面。这将允许顾客查看披萨的配料和营养信息。

当你在具有路由的不同 Blazor 组件之间导航时，很可能会遇到需要将信息从一个组件传递到另一个组件的情况。一种实现方法是通过在 URI 中传递参数来设置目标组件中的参数。例如，你可以导航到 `/pizzadetail/5`，告诉目标组件显示 id 为 5 的披萨信息。然后，目标组件可以使用服务加载编号为 5 的披萨信息并显示它。但在 Blazor 中，还有其他的方法可以在组件之间传递信息。如果两个组件共享同一个父组件，我们可以使用数据绑定。否则，我们可以使用一个 `State` 类（大多数开发者称其为 `State`，但这仅仅是一种约定，你可以随意命名；`State` 只是比较合理），然后使用依赖项注入为每个组件提供该类的同一个实例。这个单一的 `State` 类包含了组件所需的信息。我们在第 [5] 章中已经见过：这就是所谓的 *单例模式*。我们的 PizzaPlace 应用程序已经在使用 `State` 类，因此使用这种模式应该不会太麻烦。

首先打开 PizzaPlace 解决方案。打开 Pages 文件夹（位于 PizzaPlace.Client 项目中）中的 `Index` 组件，找到私有的 `State` 字段。删除该字段（我已将其注释掉），并用 `@inject` 指令替换它，如代码清单 [9-29] 所示。

```
@page "/"
@inject IMenuService MenuService
@inject IOrderService orderService
@inject State State
...
@code {
    // private State State { get; } = new State();
    ...
}
```

代码清单 9-29 使用依赖项注入获取 State 单例实例

现在在 `Program.cs` 中配置依赖项注入，将 `State` 实例作为单例注入，如代码清单 [9-30] 所示。

```
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.DependencyInjection;
using PizzaPlace.Client.Services;
using PizzaPlace.Shared;
using System;
using System.Net.Http;
using System.Threading.Tasks;
namespace PizzaPlace.Client
{
    public class Program
    {
        public static async Task Main(string[] args)
        {
            var builder = WebAssemblyHostBuilder.CreateDefault(args);
            builder.RootComponents.Add("#app");
            builder.Services.AddScoped(sp => new HttpClient
            {
                BaseAddress = new Uri(builder.HostEnvironment
                    .BaseAddress)
            });
            builder.Services.AddTransient();
            builder.Services.AddTransient();
            builder.Services.AddSingleton();
            await builder.Build().RunAsync();
        }
    }
}
```

代码清单 9-30 为 State 单例配置依赖项注入

运行应用程序。一切应该仍然能正常工作！你所做的是使用 *单例模式* 将 `State` 单例注入到 `Index` 组件中。让我们再添加一个将使用同一个 `State` 实例的组件。

你想使用一个新组件来显示更多关于披萨的信息，但在此之前，你需要更新 `State` 类。向 `State` 类添加一个名为 `CurrentPizza` 的新属性，如代码清单 [9-31] 所示。

```csharp
using System.Linq;
namespace PizzaPlace.Shared
{
    public class State
    {
        public Menu Menu { get; } = new Menu();
        public ShoppingBasket Basket { get; } = new ShoppingBasket();
        public UI UI { get; set; } = new UI();
        public Pizza? CurrentPizza { get; set; }
        public decimal TotalPrice
            => Basket.Orders.Sum(id => Menu.GetPizza(id)!.Price);
    }
}
```

代码清单 9-31  
向 `State` 类添加 `CurrentPizza` 属性

现在，当有人点击菜单中的披萨时，它将显示披萨的详细信息。更新 `PizzaItem` 组件，将披萨名称包裹在一个锚点（anchor）中，如代码清单 9-32 所示。在代码清单 9-33 的 `PizzaItem` 类中，我们添加一个新的 `ShowPizzaInformation` 参数；如果该参数不为空，则将其包裹在锚点中，该锚点会调用 `ShowPizzaInformation` 动作。

```csharp
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
using System;
namespace PizzaPlace.Client.Pages
{
    public partial class PizzaItem
    {
        [Parameter]
        public Pizza Pizza { get; set; } = default!;
        [Parameter]
        public string ButtonTitle { get; set; } = default!;
        [Parameter]
        public string ButtonClass { get; set; } = default!;
        [Parameter]
        public EventCallback<MouseEventArgs> Selected { get; set; }
        [Parameter]
        public Action? ShowPizzaInformation { get; set; }
        private string SpicinessImage(Spiciness spiciness)
            => $"images/{spiciness.ToString().ToLower()}.png";
    }
}
```

代码清单 9-33  
添加 `ShowPizzaInformation` 参数

```razor
@if (ShowPizzaInformation is not null)
{
    <a href="#" @onclick:preventDefault="true" @onclick="() => ShowPizzaInformation?.Invoke(Pizza)">
        @Pizza.Name
    </a>
}
else
{
    @Pizza.Name
}
<span>@($"{Pizza.Price:0.00}")</span>
<button class="@ButtonClass" @onclick="() => Selected.InvokeAsync(Pizza)">
    @ButtonTitle
</button>
```

代码清单 9-32  
添加锚点以显示披萨的详细信息

更新 `PizzaList` 组件，设置 `PizzaItem` 组件的 `ShowPizzaInformation` 参数，如代码清单 9-34 和 9-35 所示。当有人点击此链接时，它应该设置 `State` 实例的 `CurrentPizza` 属性。但你无法直接访问 `State` 对象。一种解决方法是在 `PizzaItem` 组件中注入 `State` 实例。但你不希望让这个组件承担过多职责，因此你添加了一个 `ShowPizzaInformation` 回调委托，用来通知包含它的 `PizzaList` 组件：你想要显示关于该披萨的更多信息。点击披萨名称链接只是调用了这个回调，而无需知道具体会发生什么。

这里应用的模式称为“**哑组件与智能组件**”。哑组件对应用程序的整体状况一无所知。由于它对应用程序的其他部分不了解，因此更容易复用。智能组件了解应用程序的其他部分（例如，使用哪个服务来与数据库通信），并使用哑组件来展示信息。在我们的示例中，`PizzaList` 和 `PizzaItem` 是哑组件，因为它们的所有数据都是通过数据绑定接收的；而 `Index` 组件是一个智能组件，负责与服务进行交互。

```csharp
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
using System;
using System.Collections.Generic;
namespace PizzaPlace.Client.Pages
{
    public partial class PizzaList
    {
        [Parameter]
        public string Title { get; set; } = default!;
        [Parameter]
        public IEnumerable<Pizza> Items { get; set; } = default!;
        [Parameter]
        public string ButtonClass { get; set; } = default!;
        [Parameter]
        public string ButtonTitle { get; set; } = default!;
        [Parameter]
        public EventCallback<Pizza> Selected { get; set; }
        [Parameter]
        public Action<Pizza>? ShowPizzaInformation { get; set; }
    }
}
```

代码清单 9-35  
添加 `ShowPizzaInformation` 回调参数

```razor
<div class="row">
    @if (Items is not null)
    {
        <div class="col-12">
            <h3>@Title</h3>
        </div>
        @foreach (var pizza in Items)
        {
            <div class="col-4">
                <PizzaItem Pizza="pizza"
                           ButtonTitle="@ButtonTitle"
                           ButtonClass="@ButtonClass"
                           Selected="Selected"
                           ShowPizzaInformation="ShowPizzaInformation" />
            </div>
        }
    }
    else
    {
        <p>加载中...</p>
    }
</div>
```

代码清单 9-34  
向 `PizzaList` 组件添加 `PizzaInformation` 回调

你向 `PizzaList` 组件添加了一个 `ShowPizzaInformation` 回调，并将其直接传递给 `PizzaItem` 组件。`Index` 组件将设置此回调，然后 `PizzaList` 会将其传递给 `PizzaItem` 组件。更新 `Index` 组件，设置 `State` 实例的 `CurrentPizza` 并导航到 `PizzaInfo` 组件，如代码清单 9-36 所示。`Index` 组件告诉 `PizzaList` 组件：当有人从 `PizzaItem` 组件点击信息链接时，调用 `ShowPizzaInformation` 方法。然后，`ShowPizzaInformation` 方法会设置 `State` 的 `CurrentPizza` 属性（这个属性在 `PizzaInfo` 组件中需要用到），并使用 `NavigationManager` 的 `NavigateTo` 方法导航到 `/PizzaInfo` 路由。

如果在回调中调用 `NavigateTo`，Blazor 会返回到原始路由。这就是我使用后台 `Task` 的原因，这样 Blazor 会在回调执行后进行导航。

```razor
@page "/"
@inject IMenuService MenuService
@inject IOrderService orderService
@inject State State
@inject NavigationManager NavigationManager
@if (State.Menu.Pizzas.Any())
{
    <PizzaList Title="我们的披萨"
               Items="State.Menu.Pizzas"
               ButtonTitle="点餐"
               ButtonClass="btn btn-primary"
               Selected="AddPizzaToBasket"
               ShowPizzaInformation="ShowPizzaInformation" />
}
@code {
    ...
    private void ShowPizzaInformation(Pizza selected)
    {
        this.State.CurrentPizza = selected;
        Task.Run(() => this.NavigationManager.NavigateTo("/pizzainfo"));
    }
}
```

代码清单 9-36  
`Index` 组件导航到 `PizzaInfo` 组件

右键单击 `Pages` 文件夹，添加一个名为 `PizzaInfo` 的新 Razor 组件，如代码清单 9-37 和 9-38 所示（为节省时间并保持简单，你可以复制 `PizzaItem` 组件的大部分内容）。`PizzaInfo` 组件显示有关 `State` 中 `CurrentPizza` 的信息。之所以能这样工作，是因为这些组件共享同一个 `State` 实例。`Index` 组件会在 `State` 中设置 `CurrentPizza` 属性，然后由 `PizzaInfo` 组件显示。由于 `State` 的 `CurrentPizza` 属性可能为 null，我还向 `PizzaInfo` 组件添加了一个辅助属性，该属性始终返回一个非空 `CurrentPizza`（使用空包容运算符），以避免编译器警告。

```csharp
using Microsoft.AspNetCore.Components;
using PizzaPlace.Shared;
namespace PizzaPlace.Client.Pages
{
    public partial class PizzaInfo
    {
        [Inject]
        public State State { get; set; } = default!;
        public Pizza CurrentPizza
            => State.CurrentPizza!;
        private string SpicinessImage(Spiciness spiciness)
            => $"images/{spiciness.ToString().ToLower()}.png";
    }
}
```

代码清单 9-38  
`PizzaInfo` 类

```razor
@page "/PizzaInfo"
<div class="card">
    <div class="card-header">
        披萨 @CurrentPizza.Name 详细信息
    </div>
    <div class="card-body">
        <h5 class="card-title">@CurrentPizza.Name</h5>
        <p class="card-text">价格：@CurrentPizza.Price</p>
        <a class="btn btn-primary" href="/">返回菜单</a>
    </div>
</div>
```

代码清单 9-37  
添加 `PizzaInfo` 组件

在标记的底部，你添加了一个锚点（并使用 Bootstrap 样式使其看起来像按钮），用于返回菜单。这是一个通过锚点改变路由的例子。当然，在实际应用程序中，你会显示披萨的配料、漂亮的图片和营养信息。我将其留作你的练习。

## 摘要

本章我们探讨了单页应用、布局、路由和组件的懒加载。单页应用不会导航到其他 URL，因为浏览器在加载下一页之前会清空其内存。通过停留在同一页面，我们可以将数据保留在内存中，并通过代码替换页面部分内容来更新 UI。利用布局，你可以避免在应用中重复编写标记，并帮助保持应用外观的一致性。我们还看到布局是可以嵌套的。路由是构建单页应用的重要组成部分，负责根据浏览器的 URI 选择要显示的组件。你可以使用 `@page` 语法定义路由模板，其中可以包含路由参数和约束。在单页应用中导航可以使用锚定标签实现，也可以通过 `NavigationManager` 类在代码中完成。此外，我们还介绍了如何将组件移入组件库，并在需要时动态加载该库，从而实现组件的懒加载。最后，我们修改了 PizzaPlace 应用程序，展示了如何在 Blazor 应用的不同路由之间共享信息。

