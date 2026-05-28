# 当 `OnInitializedAsync` 方法完成后，`forecasts` 字段中便存有数据，你的 razor 文件将遍历这些数据，显示一个包含预报信息的表格，如清单 7-3 的 `else` 部分所示。

接下来是 `FetchData` razor 文件的 `@code` 部分。首先，声明一个名为 `forecasts` 的字段，用于存放 `WeatherForecast` 实例的数组。然后重写 `OnInitializedAsync` 生命周期方法。由于使用异步 API 从服务器获取数据，你需要将代码放在 `OnInitializedAsync` 中。`OnInitializedAsync` 方法带有 C# 的 `async` 关键字前缀，这使得使用 `await` 关键字调用异步 API 变得轻而易举。

异步通信意味着客户端可能需要等待相当长的时间（对计算机而言）才能返回结果。异步调用可能会耗时较长，但我们不希望阻塞应用程序，因此使用异步调用。与其使用会阻止 Blazor 完成其他请求（冻结用户界面）的调用，不如使用 `OnInitializedAsync` 方法，它会在后台等待结果。

使用 `Http.GetFromJsonAsync<WeatherForecast[]>("WeatherForecast")` 调用服务器指定 URI 的 GET 端点，并通过泛型告知 `GetFromJsonAsync` 方法期望返回 `WeatherForecast` 对象的数组。当服务器返回结果后，将结果存入 `forecasts` 字段，Blazor 将负责用新数据重新渲染 UI，如图 7-4 所示。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig4_HTML.png](img/469993_3_En_7_Fig4_HTML.png)

`图 7-4` 显示 WeatherForecast 对象

## 理解 `HttpClient` 类

客户端与服务器之间的所有通信都通过 `HttpClient` 类进行。这也是 .NET 中其他应用程序所使用的类，它的作用是对服务器发起 HTTP 请求并展示服务器的返回结果。它还允许交换二进制或其他格式的数据，但在 Blazor 中我们通常使用 JSON。对于 Blazor WASM，`HttpClient` 类使用浏览器的网络栈进行网络通信。

## `HttpClientJsonExtensions` 方法

为了更轻松地与 JSON 微服务通信，.NET 提供了一系列方便的*扩展方法*，负责在 .NET 对象与 JSON 之间进行转换，你可以在 `HttpClientJsonExtensions` 类中找到它们。该类位于 `System.Net.Http.Json` 命名空间中。建议使用这些方法，这样你就不必担心 JSON 的序列化与反序列化。

`GetFromJsonAsync` 扩展方法向指定的 URI 发起异步 GET 请求。其签名如清单 7-4 所示。同时还提供了几个重载版本。

```
public static Task GetFromJsonAsync(this HttpClient client, string? requestUri, JsonSerializerOptions? options, CancellationToken cancellationToken = default);
```

*清单 7-4* `GetFromJsonAsync` 扩展方法签名

由于这是一个扩展方法，你可以像调用 `HttpClient` 类的普通实例方法一样调用它，如清单 7-5 所示。其他扩展方法也是如此。

```
forecasts = await Http.GetFromJsonAsync("WeatherForecast");
```

*清单 7-5* 使用 `GetJsonAsync` 扩展方法

`GetFromJsonAsync<T>` 期望响应中包含由泛型参数指定的 JSON 数据。例如，在清单 7-5 中，它期望得到一个 `WeatherForecast` 实例的数组。通常你会通过前缀 `await` 关键字来调用 `GetFromJsonAsync` 方法。别忘了，只能在标记为 `async` 的方法或 lambda 函数中使用 `await` 关键字。如清单 7-4 所示，还有额外的参数，我们将在本节后续讨论。

你始终可以使用浏览器的调试器来检查请求和响应。运行 Blazor 项目，打开浏览器的调试器并切换到“网络”选项卡。然后在 Blazor 网站中选择“Fetch data”选项卡以加载数据，并查看浏览器的“网络”选项卡，如图 7-5 所示。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig5_HTML.jpg](img/469993_3_En_7_Fig5_HTML.jpg)

`图 7-5` 使用浏览器调试器检查网络

看到图 7-5 中的 `WeatherForecasts` 条目了吗？现在可以点击该条目查看请求和响应。我们先来看图 7-6 所示的请求预览。使用“预览”选项卡可以看到服务器的响应。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig6_HTML.jpg](img/469993_3_En_7_Fig6_HTML.jpg)

`图 7-6` 使用“预览”选项卡查看响应

如果你想查看请求和响应标头，可以点击“标头”选项卡，如图 7-7 所示。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig7_HTML.jpg](img/469993_3_En_7_Fig7_HTML.jpg)

`图 7-7` 使用“标头”选项卡查看请求以及请求/响应标头

在这里，你可以看到请求的 URL 和 GET 动词（请求方法），同时还显示了 HTTP 状态码 200 OK。向下滚动查看标头。其中一个响应标头是 `Content-Type`，其值为 `application/json`，由服务器设置，告知客户端期望接收 JSON。

`PostAsJsonAsync` 扩展方法向指定的 URI 发起 POST 请求，请求体中将内容参数序列化为 JSON。其签名如清单 7-6 所示。

```
public static Task PostAsJsonAsync(this HttpClient client, string? requestUri, TValue value, JsonSerializerOptions? options = null, CancellationToken cancellationToken = default);
```

*清单 7-6* `PostAsJsonAsync` 方法签名

`PutAsJsonAsync` 扩展方法向指定的 URI 发起 PUT 请求，请求体中将内容参数序列化为 JSON。其签名如清单 7-7 所示。其用法与 `PostJsonAsync` 非常相似，唯一的区别是它使用 PUT 动词。

```
public static Task PutAsJsonAsync(this HttpClient client, string? requestUri, TValue value, JsonSerializerOptions? options = null, CancellationToken cancellationToken = default);
```

*清单 7-7* `PutAsJsonAsync` 方法签名

## 使用 `JsonSerializerOptions` 自定义序列化

以下方法均接受一个可选的 `JsonSerializerOptions` 参数，用于控制 JSON 序列化的行为。例如，默认选项会按照属性名的大小写形式序列化属性名，但有些服务要求属性的命名采用驼峰式大小写。下面我们通过代码清单 7-8 来演示如何控制这一点。若要更改大小写策略，可设置 `PropertyNamingPolicy` 属性，此处将其设为 `JsonNamingPolicy.CamelCase`。该示例还展示了如何控制枚举的序列化。通常情况下，枚举会以其整数值的形式序列化——例如 `Spiciness.Spicy` 会被序列化为 `1`。但如果你愿意，也可以使用枚举值的名称，这样 `Spiciness.Spicy` 就会序列化为 `"Spicy"`。如代码清单 7-8 所示，使用 `JsonStringEnumConverter` 即可实现。不要忘记，你需要通过 `GetFromJsonAsync` 等类似的扩展方法将 `JsonSerializerOptions` 作为额外参数传递进去。

```
protected readonly JsonSerializerOptions options =
new JsonSerializerOptions
{
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    Converters =
    {
        new JsonStringEnumConverter()
    }
};
```

`代码清单 7-8`
使用 `JsonSerializerOptions` 控制大小写

## 从服务器检索数据

现在，你可以实现之前引入的客户端 `IMenuService` 了。打开 `PizzaPlace` 解决方案，在 `PizzaPlace.Client` 项目中找到 `Program.cs` 文件，如代码清单 7-9 所示。

```csharp
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.DependencyInjection;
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
                BaseAddress =
                new Uri(builder.HostEnvironment.BaseAddress)
            });
            builder.Services
                .AddTransient();
            builder.Services
                .AddTransient();
            await builder.Build().RunAsync();
        }
    }
}
```

`代码清单 7-9`
Blazor 项目中的 `Program` 类

我想特别指出 `Main` 方法的第三行代码。之前我曾说过，永远不要自己创建 `HttpClient` 实例。但在这里我们确实这么做了！这种方法可以让你非常轻松地配置 `HttpClient` 实例，这样服务就不需要再去设置 `BaseAddress` 属性了。对于 `HttpClient` 的其他属性也同样适用。在 `Main` 方法中，我们添加了两个服务：`HardCodedMenuService` 和 `ConsoleOrderService`。接下来，让我们用能与服务器通信的真实服务来替换这些虚假的实现。

### 实现 MenuService

在 Visual Studio 中，右键单击 `PizzaPlace.Client` 项目，从下拉菜单中选择“添加”→“新建文件夹”。如果使用 Code，则右键单击 `PizzaPlace.Client` 项目，选择“新建文件夹”。将此文件夹命名为 `Services`。然后在此文件夹中新增一个名为 `MenuService` 的类，如代码清单 7-10 所示。

再次强调，你正在应用单一职责原则，将与服务器通信的逻辑封装到一个服务中。这样一来，当需要时，你可以轻松地用另一种实现替换当前的实现。

```csharp
using PizzaPlace.Shared;
using System.Linq;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;

namespace PizzaPlace.Client.Services
{
    public class MenuService : IMenuService
    {
        private readonly HttpClient httpClient;

        public MenuService(HttpClient httpClient)
        {
            this.httpClient = httpClient;
        }

        public async ValueTask GetMenu()
        {
            var pizzas = await httpClient
                .GetFromJsonAsync("/pizzas");
            return new Menu { Pizzas = pizzas!.ToList() };
        }
    }
}
```

`代码清单 7-10`
`MenuService` 类

首先，我们为这个类添加一个构造函数，该构造函数接收 `MenuService` 对 `HttpClient` 的依赖，并将其存储在名为 `httpClient` 的字段中。然后，我们实现了 `IMenuService` 接口中的 `GetMenu` 方法，在该方法中，我们通过调用服务器 `/pizza` 端点上的 `GetFromJsonAsync` 与服务器通信。请注意，`/pizza` 端点相对于站点的基址（可以在 `index.html` 文件中找到）。你可以在 `Program.cs` 中修改这个基址（见代码清单 7-11）。由于 `MenuService` 服务返回的是一个菜单对象而非披萨列表，因此我们将从服务器获得的披萨列表包装到一个 `Menu` 对象中。这样就完成了！

> **注意**
>
> 使用单一职责原则会产生许多小的类，这些类更容易理解、维护和测试。

服务已经写好，现在需要告诉依赖注入容器使用 `MenuService`。在 `Program` 类的 `Main` 方法中，按代码清单 7-11 所示进行替换。

```csharp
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
            builder.Services
                .AddTransient();
            builder.Services
                .AddTransient();
            await builder.Build().RunAsync();
        }
    }
}
```

`代码清单 7-11`
用 `MenuService` 替换 `HardCodedMenuService`

运行你的项目。应该会看到从数据库检索到的披萨列表，如图 7-8 所示！要在两种实现（虚假的和真实的）之间切换，我们只需要重新配置依赖注入即可！强大无比！！！

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig8_HTML.jpg](img/469993_3_En_7_Fig8_HTML.jpg)

**图 7-8** PizzaPlace 应用展示数据库中的披萨

### 显示加载中的 UI

你很可能会先看到一个空的菜单，尤其是在网络较慢的情况下。这可能会让一些顾客感到困惑，所以让我们添加一些 UI 来告知顾客稍等片刻。将 `Index.razor` 更新为代码清单 7-12 所示的样子。在这里，我们使用 `@if` 来检查菜单是否已加载完成；只要菜单中还没有披萨，就在 `else` 分支中使用一个 Bootstrap 旋转器。你可以根据自己的喜好将其替换成任何“加载中”的 UI 元素，例如可以使用 [`https://tobiasahlin.com/spinkit/`](https://tobiasahlin.com/spinkit/)。

```
@page "/"
@inject IMenuService MenuService
@inject IOrderService orderService

@if (State.Menu.Pizzas.Any())
{
    @State.ToJson()
}
else
{
    <div class="spinner-border" role="status">
        <span class="visually-hidden">Loading...</span>
    </div>
}

@code {
    private State State { get; } = new State();

    protected override async Task OnInitializedAsync()
    {
        Menu menu = await MenuService.GetMenu();
        foreach (Pizza pizza in menu.Pizzas)
        {
            State.Menu.Add(pizza);
        }
    }

    private void AddToBasket(Pizza pizza)
        => State.Basket.Add(pizza.Id);

    private void RemoveFromBasket(int pos)
        => State.Basket.RemoveAt(pos);

    private async Task PlaceOrder()
    {
        await orderService.PlaceOrder(State.Basket);
    }
}
```
代码清单 7-12
为 Index 组件添加加载中的 UI

如果菜单尚未加载完成，它会显示一个旋转器，如图 7-9 所示。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig9_HTML.jpg](img/469993_3_En_7_Fig9_HTML.jpg)

**图 7-9** 加载菜单时显示加载进度条

## 存储更改

接下来要处理的是存储顾客的订单。由于目前还没有用于存储订单的微服务，我们需要先构建它，然后再实现客户端服务，以便将订单发送到服务器。

### 使用订单更新数据库

## 什么是订单？

每个订单都有一个客户，并且一个订单包含一份或多份披萨。一份披萨可能属于多个订单，这会导致一个特定问题：你需要在披萨与订单之间建立多对多关系，如图 7-10 所示。不过使用 Entity Framework Core 就很容易了——这一切都会为你处理好。

![../images/469993_3_En_7_Chapter/469993_3_En_7_Fig10_HTML.jpg](img/469993_3_En_7_Fig10_HTML.jpg)

图 7-10 关系建模

在 `PizzaPlace.Shared` 项目中添加一个名为 `Order` 的新类，如清单 7-13 所示。如你所料，我们有一个用于存储 `Customer` 的属性，以及一个 `Pizza` 实例的集合。此外还有一个 `Id` 属性，因为数据库始终需要一个标识字段，即主键。

```
using System.Collections.Generic;
namespace PizzaPlace.Shared
{
public class Order
{
public int Id { get; set; }
public Customer Customer { get; set; } = default!;
public ICollection Pizzas { get; set; } = default!;
}
}
```
清单 7-13
PizzaOrder 类

接下来，更新 `Pizza` 类，如清单 7-14 所示。这里我们添加了一个用于保存订单的集合。不过，我们不需要从服务器检索订单，因此添加了 `[JsonIgnore]` 特性。这告诉 JSON 序列化在转换为 JSON 时忽略它。

```
using System.Collections.Generic;
using System.Text.Json.Serialization;
namespace PizzaPlace.Shared
{
public class Pizza
{
public Pizza(int id, string name, decimal price,
Spiciness spiciness)
{
this.Id = id;
this.Name = name;
this.Price = price;
this.Spiciness = spiciness;
}
public int Id { get; }
public string Name { get; }
public decimal Price { get; }
public Spiciness Spiciness { get; }
[JsonIgnore]
public ICollection? Orders { get; set; }
}
}
```
清单 7-14
Pizza 类

现在可以将这些表添加到 `PizzaPlaceDbContext` 类中，该类见清单 7-15。

```
using Microsoft.EntityFrameworkCore;
using PizzaPlace.Shared;
namespace PizzaPlace.Server
{
public class PizzaPlaceDbContext : DbContext
{
public PizzaPlaceDbContext(
DbContextOptions options)
: base(options) { }
public DbSet Pizzas { get; set; } = default!;
public DbSet Orders { get; set; } = default!;
public DbSet Customers { get; set; } = default!;
protected override void OnModelCreating(
ModelBuilder modelBuilder)
{
base.OnModelCreating(modelBuilder);
var pizzaEntity = modelBuilder.Entity();
pizzaEntity.HasKey(pizza => pizza.Id);
pizzaEntity.Property(pizza => pizza.Name)
.HasMaxLength(80);
pizzaEntity.Property(pizza => pizza.Price)
.HasColumnType("money");
pizzaEntity.Property(pizza => pizza.Spiciness)
.HasConversion();
var ordersEntity = modelBuilder.Entity();
ordersEntity.HasKey(order => order.Id);
ordersEntity.HasOne(order => order.Customer);
ordersEntity.HasMany(order => order.Pizzas)
.WithMany(pizza => pizza.Orders);
var customerEntity = modelBuilder.Entity();
customerEntity.HasKey(customer => customer.Id);
customerEntity.Property(customer => customer.Name)
.HasMaxLength(100);
customerEntity.Property(customer => customer.Street)
.HasMaxLength(50);
customerEntity.Property(customer => customer.City)
.HasMaxLength(50);
}
}
}
```
清单 7-15
更新后的 `PizzaPlaceDbContext` 类

这里你添加了 `Customers` 表和 `Orders` 表，并在 `OnModelCreating` 方法中向 Entity Framework Core 说明了如何映射。`Customer` 有一个主键 `Id`，并且它的字符串属性我们限制了长度。`Order` 有一个主键 `Id` 和一个单独的 `Customer`，并且它与 `Pizza` 之间是多对一关系（一个 `Order` 可以有多个 `Pizza`，每个 `Pizza` 也可以属于多个 `Order`）。生成你的项目并修复可能出现的任何编译错误。

现在该创建另一次迁移了。此次迁移将使用新表更新你的数据库。在 Visual Studio 中，打开“程序包管理器控制台”（可通过“视图”➤“其他窗口”➤“程序包管理器控制台”找到）。在 Code 中，打开集成终端。或者如果你愿意，也可以使用命令行（我非常喜欢 Windows 10 中的新终端）。将目录切换到 `PizzaPlace.Server` 项目。

然后键入以下命令：

```
dotnet-ef migrations add Orders
```

这将为你的新数据库架构创建一次迁移。通过键入以下命令将迁移应用到数据库：`dotnet-ef database update`。数据库部分至此完成。

## 构建订单微服务

现在来构建用于接收订单的微服务。在 Visual Studio 中，右键单击 `PizzaPlace.Server` 项目的 Controllers 文件夹，选择“新建”➤“控制器”。选择一个空的 API 控制器并将其命名为 `OrdersController`。在 Code 中，右键单击 `PizzaPlace.Shared` 项目的 Controllers 文件夹，选择“新建文件”，将其命名为 `OrdersController`。此类见清单 7-16。

```
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using PizzaPlace.Shared;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
namespace PizzaPlace.Server.Controllers
{
[Route("api/[controller]")]
[ApiController]
public class OrdersController : ControllerBase
{
private readonly PizzaPlaceDbContext db;
public OrdersController(PizzaPlaceDbContext db)
{
this.db = db;
}
[HttpPost("/orders")]
public IActionResult InsertOrder([FromBody] ShoppingBasket basket)
{
Order order = new Order();
order.Customer = basket.Customer;
order.Pizzas = new List();
foreach (int pizzaId in basket.Orders)
{
var pizza = db.Pizzas.Single(p => p.Id == pizzaId);
order.Pizzas.Add(pizza);
}
db.Orders.Add(order);
db.SaveChanges();
return Created("/orders", order.Id);
}
}
}
清单 7-16
OrdersController 类
```

`OrdersController` 需要一个 `PizzaPlaceDbContext`，因此你添加一个接受该实例的构造函数，并让依赖注入处理其余部分。要创建新订单，你使用 POST 谓词调用 `InsertOrder` 方法，该方法在请求正文中接受一个 `ShoppingBasket` 实例。收到购物篮实例后，你创建订单，然后设置订单的客户。接下来，你使用披萨填充订单的 `Pizzas` 集合。我们收到的是披萨的 `Id`，因此用它们来查找披萨。然后将新订单实例添加到 `PizzaPlaceDbContext.Orders` 集合。现在当我们调用 `SaveChanges` 时，Entity Framework 会将其 INSERT 到 `Orders` 表中。就这样。Entity Framework Core 完成了存储数据的所有工作！

## 与订单微服务通信

在 `PizzaPlace.Client` 项目的 Services 文件夹中添加一个名为 `OrderService` 的新类。该 `OrderService` 向服务器发送 POST 请求，如清单 7-17 所示。

```
using PizzaPlace.Shared;
using System.Net.Http;
using System.Net.Http.Json;
using System.Threading.Tasks;
namespace PizzaPlace.Client.Services
{
public class OrderService : IOrderService
{
private readonly HttpClient httpClient;
public OrderService(HttpClient httpClient)
{
this.httpClient = httpClient;
}
public async ValueTask PlaceOrder(ShoppingBasket basket)
{
await httpClient.PostAsJsonAsync("/orders", basket);
}
}
}
清单 7-17
OrderService 类
```

首先，向 `OrderService` 类添加一个构造函数，接收 `HttpClient` 依赖项，并将其存储在 `OrderService` 类的 `httpClient` 字段中。接着，通过添加 `PlaceOrder` 方法（接受 `ShoppingBasket` 作为参数）来实现 `IOrderService` 接口。最后，使用 `await` 关键字调用异步方法 `PostAsJsonAsync`。

现在打开 PizzaPlace.Client 项目中的 `Program` 类，用新的 `OrderService` 类替换原有的 `ConsoleOrderService` 类，如代码清单 7-18 所示。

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
await builder.Build().RunAsync();
}
}
}
代码清单 7-18
配置依赖注入以使用 OrderService 类
```

运行你的 PizzaPlace 应用程序，为几个披萨下订单。然后打开 Visual Studio 中的 SQL Server 对象资源管理器（或 SQL Operations Studio），检查 `Customers` 表和 `Orders` 表。它们应该包含你的新订单。你还会在数据库中看到另一个表 `OrderPizza`。该表由 Entity Framework 生成，用于存储 Orders 和 Pizzas 之间的多对多关系。

### 小结

在本章中，你了解到在 Blazor 中与服务器通信需要使用 `HttpClient` 类，并调用 `GetFromJsonAsync` 和 `PostAsJsonAsync` 扩展方法。你还了解到，应该使用客户端服务类封装对服务器的调用，这样通过依赖注入切换服务类型，就可以轻松更改实现。