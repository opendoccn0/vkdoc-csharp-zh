# 5. 服务与依赖注入

`依赖倒置`是优秀`面向对象设计`的基本原则之一。其重要实现手段便是`依赖注入`。在本章中，我们将讨论依赖倒置与依赖注入，以及它们为何成为 Blazor 的基础组成部分。我们将通过构建一个封装数据检索和存储位置的`服务`来说明这一点。


## 什么是依赖倒置？

目前，我们的 Blazor PizzaPlace 应用从硬编码的示例数据中检索数据。但在实际场景中，这些数据很可能存储在服务器上的*数据库*里。虽然可以在组件内部完成数据的检索和存储，但这是一个糟糕的想法。为什么呢？因为技术变化相当频繁，而且应用的不同客户可能希望使用他们特定的技术，这将迫使你为每个客户更新应用。

相反，我们将把这些逻辑放入一个*服务对象*中。服务对象的作用是封装特定的业务规则，或者客户端与服务器之间数据通信的方式。服务对象也更容易测试，因为我们可以编写独立运行的*单元测试*，无需用户与应用程序交互即可完成测试。

但首先，让我们讨论一下依赖倒置原则，以及依赖注入如何让我们应用这一原则。

## 理解依赖倒置

想象一个 `ProductList` 组件，它使用了一个服务类，并且该组件通过 `new` 操作符来创建服务，如代码清单 [5-1] 所示。

```
@using Dependency.Inversion.Shared
@foreach (var product in productsService.GetProducts())
{
    @product.Name
    @product.Description
    @product.Price
}
@code {
    private ProductsService productsService =
        new ProductsService();
}
代码清单 5-1
使用 ProductsService 的组件
```

现在，这个组件完全依赖于 `ProductsService`！这被称为*紧耦合*，见图 [5-1]。

![../images/469993_3_En_5_Chapter/469993_3_En_5_Fig1_HTML.jpg](img/469993_3_En_5_Fig1_HTML.jpg)

图 5-1 紧耦合

现在你想测试 `ProductList` 组件，而 `ProductsService` 需要与网络上的某个服务器通信。在这种情况下，你需要搭建一个服务器仅仅为了运行测试。如果服务器还没准备好（负责服务器的开发人员还没搞定），你就无法测试你的组件！或者你在多个地方使用了 `ProductsService`，并且需要将其替换为另一个类。那么你将需要找到每一个使用 `ProductsService` 的地方并替换掉这个类。这简直就是维护噩梦！

## 使用依赖倒置原则

*依赖倒置*原则指出：

A. 高层模块不应依赖低层模块。两者都应依赖抽象。
B. 抽象不应依赖细节。细节应依赖抽象。

这意味着 `ProductsList` 组件（高层模块）不应直接依赖 `ProductsService`（低层模块）。相反，它应该依赖一个*抽象*。用 C# 的术语来说：它应该依赖一个描述 `ProductsService` 应具备何种能力的*接口*，而不是描述其具体工作方式的类。

`IProductsService` 接口看起来如代码清单 [5-2] 所示。

```
public interface IProductsService
{
    IEnumerable GetProducts();
}
代码清单 5-2
用接口描述的抽象
```

然后我们将 `ProductsList` 组件改为依赖这个抽象，如代码清单 [5-3] 所示。请注意，我们仍然需要为 `productService` 变量赋值一个实例。

```
@using Dependency.Inversion.Shared
@foreach (var product in productsService.GetProducts())
{
    @product.Name
    @product.Description
    @product.Price
}
@code
{
    private IProductsService productsService;
}
代码清单 5-3
使用 IProductsService 接口的 ProductList 组件
```

现在，`ProductList` 组件（前面提到的高层模块）仅依赖于 `IProductsService` 接口，这是一个抽象。并且该抽象没有暴露我们将如何实现 `GetProducts` 方法。

当然，现在我们让 `ProductsService`（低层模块）实现 `IProductsService` 接口，如代码清单 [5-4] 所示。

```
public class ProductsService : IProductsService
{
    public IEnumerable GetProducts()
        => ...
}
代码清单 5-4
实现 IProductsService 接口的 ProductsService
```

如果你想测试使用依赖倒置实现的 `ProductList` 组件，你可以构建一个硬编码版本的 `IProductsService`，并在无需服务器的情况下运行测试，例如代码清单 [5-5] 所示。我们将在后面的章节中讨论一些测试技术。

```
public class HardCodedProductsService : IProductsService
{
    public IEnumerable GetProducts()
    {
        yield return new Product
        {
            Name = "Isabelle's Homemade Marmelade",
            Description = "...",
            Price = 1.99M
        };
        yield return new Product
        {
            Name = "Liesbeth's Applecake",
            Description = "...",
            Price = 3.99M
        };
    }
}
代码清单 5-5
用于测试的硬编码 IProductsService
```

如果你在应用程序的不同地方使用的是 `IProductsService` 接口（而不是 `ProductsService` 类），那么要替换其实现，你只需要构建另一个实现了 `IProductsService` 接口的类，然后告诉应用程序使用这个新类即可！

通过应用*依赖倒置原则*（见图 [5-2]），我们获得了更大的灵活性。

![../images/469993_3_En_5_Chapter/469993_3_En_5_Fig2_HTML.jpg](img/469993_3_En_5_Fig2_HTML.jpg)

图 5-2 通过依赖倒置实现松耦合对象

## 添加依赖注入

如果你运行这个应用程序，将会得到一个 `NullReferenceException`。为什么呢？因为来自代码清单 [5-3] 的 `ProductList` 组件仍然需要一个实现了 `IProductsService` 的类的实例！我们可以在 `ProductList` 组件的构造函数中传入 `ProductsService`，例如代码清单 [5-6] 所示。

```
new ProductList(new ProductsService())
代码清单 5-6
在构造函数中传入 ProductsService
```

但如果 `ProductsService` 本身又依赖于另一个类，很快就会变成代码清单 [5-7] 的样子。这显然不是一种实用的工作方式！正因为如此，我们将使用一个控制反转容器（这个名字可不是我发明的！）。

```
new ProductList(new ProductsService(new Dependency()))
代码清单 5-7
手动创建深层依赖链
```

## 使用控制反转容器

*控制反转容器*（Inversion-of-Control Container，简称 IoCC）本质上就是另一个对象，它专门负责为你创建对象。你只需请求它为你创建一个类型的实例，它就会处理该实例所需的所有依赖项的创建。

这有点像电影中的场景：一位外科医生在手术过程中需要一把手术刀。电影里的医生伸出手说：“5 号手术刀！”而旁边的护士（也就是控制反转容器）就会直接把手术刀递给他。医生并不关心手术刀从哪儿来，或者它是怎么制造出来的。

那么，控制反转容器如何知道你的组件需要哪些依赖项呢？有几种方法，这很大程度上取决于具体的 IoCC 实现。

## 构造函数依赖注入


## 需要依赖的类只需在其构造函数中声明依赖项即可。`IoCC` 会检查构造函数，并在调用构造函数之前实例化这些依赖项。如果这些依赖项本身还有自己的依赖项，`IoCC` 也会一并构建它们！例如，若 `ProductsService` 的构造函数接受一个类型为 `Dependency` 的参数（如清单 5-8 所示），则 `IoCC` 会创建一个 `Dependency` 类型的实例，然后用该实例调用 `ProductsService` 的构造函数。`ProductsService` 的构造函数随后会将依赖项的引用存储到某个字段中（如清单 5-8 所示）。如果 `ProductsService` 的构造函数接受多个参数，`IoCC` 会为每个参数传入一个实例。构造函数注入通常用于必需的依赖项。

```
public class ProductsService
{
    private readonly Dependency dep;
    public ProductsService(Dependency dep)
    {
        this.dep = dep;
    }
}
```

清单 5-8  
带参数的 ProductsService 构造函数

## 属性依赖注入

如果 `IoCC` 需要构建的类具有指示依赖项的属性，那么这些属性将由 `IoCC` 填充。属性指示依赖项的方式取决于 `IoCC`（在 .NET 中有几种不同的 `IoCC` 框架；有些使用属性上的特性），但在 Blazor 中，你可以使用 razor 文件中的 `@inject` 指令让 `IoCC` 注入一个实例，例如清单 5-9 中的第二行代码。

```
@using Dependency.Inversion.Shared
@inject IProductsService productsService
@foreach (var product in productsService.GetProducts())
{
    @product.Name
    @product.Description
    @product.Price
}
@code
{
}
```

清单 5-9  
使用 @inject 指令注入依赖项

如果你使用代码分离，可以向类中添加一个属性并应用 `[Inject]` 特性，如清单 5-10 所示。由于此清单使用了可空引用类型，我们需要分配一个 `default!` 来消除编译器警告。

```
public partial class ProductList
{
    [Inject]
    public IProductsService ProductsService { get; set; }
    = default!;
}
```

清单 5-10  
使用 Inject 特性进行属性注入

然后你可以直接在 razor 文件中使用这个属性，如清单 5-11 所示。

```
@foreach (var product in productsService.GetProducts())
{
    @product.Name
    @product.Description
    @product.Price
}
```

清单 5-11  
使用已依赖注入的 ProductsService 属性

## 配置依赖注入

还有一点需要讨论。当你的依赖项是一个类时，`IoCC` 可以轻易地知道它需要通过该类的构造函数来创建实例。但如果你的依赖项是一个接口（当你在应用依赖倒置原则时通常如此），那么它应该使用哪个类来创建实例？没有你的帮助，它无法知道。

`IoCC` 拥有接口与类之间的映射关系，配置这个映射是你的任务。你需要在 Blazor WebAssembly 项目的 `Program` 类中（以及 Blazor Server 项目的 `Startup` 类中）配置这个映射。因此，打开 `Program.cs`，如清单 5-12 所示。

```
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Net.Http;
using System.Threading.Tasks;

namespace Dependency.Inversion.Client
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
            await builder.Build().RunAsync();
        }
    }
}
```

清单 5-12  
Program 类

`Program` 类创建了一个 builder 实例，该实例有一个类型为 `IServiceCollection` 的属性 `Services`。我们需要配置的就是这个 `IServiceCollection`。如果你熟悉 ASP.NET Core，它和 `Startup` 类中 `ConfigureServices` 方法使用的类型相同。要为 `IoCC` 配置映射，可以使用 `IServiceCollection` 实例上的扩展方法。调用哪个扩展方法取决于你希望赋予依赖项的生命周期。实例的生命周期有三个选项，我们接下来将讨论。

**注意**

Blazor WebAssembly 和 Blazor Server 的实例生命周期不同。甚至与你所了解的 ASP.NET Core 的生命周期也不同！

## 单例依赖

*单例*类是指只有一个实例（在应用程序范围内）的类。它们通常用于管理某些全局状态。例如，你可以有一个类来跟踪人们点击某个产品的次数。让这个类存在多个实例会使事情复杂化，因为它们将需要开始相互通信以跟踪点击次数。单例类也可以是没有任何状态、仅包含行为的类（实用工具类，例如在英制和公制单位之间进行转换的类）。这种情况下，你可以有多个实例，但这只是浪费资源，并且会让垃圾回收器更费力。

通过 `AddSingleton` 扩展方法配置依赖注入以始终重用同一个实例，例如清单 5-13 所示。每次 `IoCC` 需要 `IProductsService` 接口的实例时，它都会使用 `ProductService` 类的一个实例。

```
builder.Services
    .AddSingleton<IProductsService, ProductService>();
```

清单 5-13  
向依赖注入添加单例

还有一个可用的重载（清单 5-14），允许你自己创建单例实例，然后告诉 `IoCC` 使用该实例。

```
ProductsService productsService = new ProductsService();
builder.Services
    .AddSingleton<IProductsService>(productsService);
```

清单 5-14  
自行创建单例

如果你的类没有接口，也可以使用清单 5-15。

```
builder.Services
    .AddSingleton<ProductService>();
```

清单 5-15  
向依赖注入添加单例

你可能会问，为什么不用静态方法而用单例？静态方法和属性在测试时很难用假实现替换（你是否尝试过测试一个使用 `DateTime.Now` 日期的方法，并且想用某个闰年的 2 月 29 日来测试？）。而在测试期间，你可以轻松地用假类替换真实类，因为它实现了接口！
现在谈谈 Blazor WebAssembly 和 Blazor Server 之间的区别。在 Blazor WebAssembly 中，你的应用程序运行在浏览器的标签页中。你甚至可以在浏览器的不同标签页（甚至是不同的浏览器）中运行同一个 Blazor 应用程序的多个副本。每个标签页在自身内存中都有自己独立的单例实例。因此，你不能使用单例在 Blazor WASM 的不同标签页之间共享状态。而且当你刷新标签页时，应用程序将重新初始化，单例会获得一个新实例。
对于 Blazor Server，应用程序运行在服务器上。因此，这里的单例实际上由同一台服务器上运行 Blazor 应用程序的所有用户共享！但即便如此，你的应用程序也可以托管在多台服务器上，每台服务器都有自己的单例！



## 瞬态依赖

*瞬态*意味着短暂存活。在 .NET 中，有许多对象是短暂存活的，甚至可能不会存活超过单个方法调用。例如，当你拼接几个字符串时，中间生成的字符串在创建后几乎立即被丢弃。当你不想受对象先前状态影响时，使用瞬态对象非常有意义。相反，你通过创建新实例来从一个全新的起点开始。

当你配置依赖注入为某个类使用瞬态生命周期时，每次 IoC 容器需要实例时，它都会创建一个全新的实例。

你可以通过 `AddTransient` 扩展方法配置依赖注入使用瞬态实例，如清单 [5-16] 所示。

```
builder.Services
.AddTransient();
Listing 5-16
Adding a Transient Class to Dependency Injection
```

然而，在 Blazor 中我们处理的是客户端，在这种情况下，UI 在整个交互过程中保持不变。这意味着你的组件只会有一个已创建的实例，并且只有一个依赖项的实例。你可能会认为在这种情况下瞬态和单例的行为是一样的。但可能存在另一个需要相同类型依赖项的组件。如果你使用的是单例，那么两个组件将共享依赖项的同一个实例；而瞬态则每个组件获得一个独有的实例！你应该意识到这一点。

## 作用域依赖

当你配置依赖注入使用*作用域*依赖时，IoC 容器会在每个作用域内复用同一个实例，但在不同作用域之间使用新实例。但是作用域是什么意思呢？

再次强调，Blazor WASM 和 Blazor Server 之间存在差异。在 Blazor WASM 中，作用域就是应用程序本身（运行在浏览器中）。对于 Blazor WASM，作用域实例与单例具有相同的生命周期。

Blazor Server 使用一个*线路*（circuit），即 SignalR 连接，来跟踪单个用户的应用程序（有点类似于会话）。这个线路跨越多个 HTTP 请求，但不会跨越 Blazor Server 使用的 SignalR 连接。

你可以通过 `AddScoped` 扩展方法配置依赖使用作用域生命周期，如清单 [5-17] 所示。

```
builder.Services
.AddScoped();
builder.Services
.AddScoped();
Listing 5-17
Registering a Class to Use Scoped Lifetime
```

## 理解 Blazor 依赖生命周期

让我们看看 Blazor 中注入依赖的生命周期。为此，我编写了一个演示应用程序，你可以在本书附带的源代码中找到它。

本书的源代码可通过图书产品页面在 GitHub 上获取，地址为 [`www.apress.com/ISBN`](http://www.apress.com/ISBN)。

我首先构建了三个服务，每个服务具有不同的生命周期（通过依赖注入配置确定）。例如，参见清单 [5-18]。每次创建实例时，都会为其分配一个 GUID。通过显示实例的 GUID，可以轻松看出哪个实例被新实例替换。这些类还实现了 `IDisposable`，因此我们可以通过浏览器的调试器控制台查看它们何时被释放。

```
using System;
namespace Blazor.LifeTime.Shared
{
public class SingletonService : IDisposable
{
public Guid Guid { get; set; } = Guid.NewGuid();
public void Dispose()
=> Console.WriteLine("ScopedService Disposed");
}
}
Listing 5-18
One of the Dependencies Used for the Experiment
```

然后，我将这三个服务添加到服务集合中，如清单 [5-19]（Blazor WASM）和清单 [5-20]（Blazor Server）所示。

```
public void ConfigureServices(IServiceCollection services)
{
services.AddRazorPages();
services.AddServerSideBlazor();
services.AddSingleton();
services.AddSingleton();
services.AddTransient();
services.AddScoped();
}
Listing 5-20
Adding the Dependencies for Blazor Server (Excerpt)
```

```
using Blazor.LifeTime.Shared;
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Net.Http;
using System.Threading.Tasks;
namespace Blazor.Wasm.LifeTime
{
public class Program
{
public static async Task Main(string[] args)
{
var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add("#app");
builder.Services.AddScoped(sp => new HttpClient
{
BaseAddress = new Uri(builder.HostEnvironment.BaseAddress)
});
builder.Services.AddSingleton();
builder.Services.AddTransient();
builder.Services.AddScoped();
await builder.Build().RunAsync();
}
}
}
Listing 5-19
Adding the Dependencies for Blazor WASM
```

最后，我在清单 [5-21] 的 `Index` 组件中使用这些服务。这将显示每个依赖项的 GUID（别忘了在 `_Imports.razor` 中添加正确的 `@using`）。

```
@page "/"
@inject SingletonService  singletonService
@inject TransientService transientService
@inject ScopedService scopedService

Singleton
Guid: @singletonService.Guid
Transient
Guid: @transientService.Guid
Scoped
Guid: @scopedService.Guid

Listing 5-21
The Component Consuming the Dependencies
```

### Blazor WebAssembly 实验

运行 `Blazor.Wasm.Lifetime` 项目，它将启动 Blazor WebAssembly。我们在第一页得到图 [5-3]（你的 GUID 会不同）。切换到 Counter 页面再切换回来，显示图 [5-4]。

![../images/469993_3_En_5_Chapter/469993_3_En_5_Fig4_HTML.jpg](img/469993_3_En_5_Fig4_HTML.jpg)

**图 5-4**  
另一页面的依赖项

![../images/469993_3_En_5_Chapter/469993_3_En_5_Fig3_HTML.jpg](img/469993_3_En_5_Fig3_HTML.jpg)

**图 5-3**  
显示客户端 Blazor 依赖项

每次创建 `Index` 组件时，它都会向依赖注入请求 `SingletonService`、`TransientService` 和 `ScopedService` 的实例。`SingletonService` 实例一直被复用，因为我们看到相同的 GUID。`TransientService` 实例每次都被替换（因为每次得到不同的 GUID）。我们还看到 `ScopedService` 的同一个实例。在 Blazor WebAssembly 中，作用域实例默认限定在浏览器的标签页（应用程序）范围内；它们的行为与单例相同，因此没有区别。

如果我们打开另一个标签页呢？由于另一个标签页中运行着全新副本的 Blazor 应用程序，我们会得到一个新的单例实例，并且因为作用域是连接，我们会得到另一个作用域实例。如果你期望在两个标签页中看到单例的同一个实例，请记住，这里每个标签页都持有 Blazor 应用程序的另一个副本。

我们的实例何时会被释放？单例和作用域实例都会在应用程序运行期间一直存活，因此它们不会被释放。但瞬态实例呢？如果你确实需要在组件被释放时也释放瞬态实例，你需要在组件上实现 `IDisposable` 接口（如清单 [5-22] 所示），并自己调用瞬态实例的 `Dispose` 方法！或者使用 `OwningComponentBase`（后文介绍）。

```
@page "/"
@inject SingletonService  singletonService
@inject TransientService transientService
@inject ScopedService scopedService
@implements IDisposable

Singleton
Guid: @singletonService.Guid
Transient
Guid: @transientService.Guid
Scoped
Guid: @scopedService.Guid
```



## `@code` 块

```
@code {
public void Dispose()
=> transientService.Dispose();
}
```

清单 5-22  
在组件上实现 IDisposable

## Blazor Server 实验

现在运行 `Blazor.Server.LifeTime` 项目；确保你使用的是 Kestrel 而非 IIS 来运行服务器。浏览器应该会打开到索引页，如图 5-5 所示。选择 Counter 页面再返回到索引页，你将看到图 5-6（同样，你会看到不同的 GUID）。

![../images/469993_3_En_5_Chapter/469993_3_En_5_Fig6_HTML.jpg](img/469993_3_En_5_Fig6_HTML.jpg)

图 5-6 点击其他链接后

![../images/469993_3_En_5_Chapter/469993_3_En_5_Fig5_HTML.jpg](img/469993_3_En_5_Fig5_HTML.jpg)

图 5-5 显示服务端依赖项

这里，我们看到了与 Blazor WASM 类似的行为。但不要被迷惑。这并不相同，我们可以通过打开另一个选项卡来发现差异。对于单例实例，你应该看到与图 5-7 中相同的 GUID。现在我们运行在服务器端，服务器将为所有用户保留一个单例实例。在另一个浏览器中打开页面，你会再次看到相同的 GUID。

![../images/469993_3_En_5_Chapter/469993_3_En_5_Fig7_HTML.jpg](img/469993_3_En_5_Fig7_HTML.jpg)

图 5-7 在主页上用服务器端打开另一个选项卡

## 使用 OwningComponentBase

如果你想要一个属于组件自身的服务实例，并且希望该实例在组件被释放时自动释放，该怎么做？你可以让组件从 `OwningComponentBase` 类派生，从而创建自己的作用域。请看清单 5-23，这是提供的项目中的 `OwningComponent` 组件。这里，我们继承自 `OwningComponentBase`。与常规依赖注入不同，`OwningComponentBase` 类具有 `ScopedServices` 属性，它是一个 `IServiceProvider`。任何作用域实例都应通过 `ScopedServices` 的 `GetService` 或 `GetRequiredService` 方法来创建。这些实例现在属于组件的作用域，并会在组件被释放时自动释放。

```
@using Microsoft.Extensions.DependencyInjection
@inherits OwningComponentBase
OwningComponent
Guid: @scopedService.Guid
@code {
private ScopedService scopedService;
protected override void OnInitialized()
=> scopedService = ScopedServices.GetRequiredService();
}
```

清单 5-23  
从 OwningComponentBase 派生的组件

如果你只需要一个作用域实例，也可以使用泛型基类 `OwningComponentBase<T>`，它有一个 `Service` 属性，类型为 `T`，该属性将持有类型 `T` 的作用域实例。清单 5-24 展示了示例。如果你需要创建额外的作用域实例，仍然可以使用 `ScopedServices` 属性。

```
@inherits OwningComponentBase
OwningComponent2
Guid: @Service.Guid
```

清单 5-24  
使用 OwningComponentBase\<T\>

现在，将这两个组件都添加到 Index 组件中，如清单 5-25 所示。你可以在 Blazor Server 和 Blazor WebAssembly 之间进行选择。

```
@page "/"
@inject SingletonService  singletonService
@inject TransientService transientService
@inject ScopedService scopedService

Singleton
Guid: @singletonService.Guid
Transient
Guid: @transientService.Guid
Scoped
Guid: @scopedService.Guid
```

清单 5-25  
使用从 OwningComponentBase 派生的组件

运行你的项目，并确保打开控制台。现在点击 Counter 组件。控制台应显示 `ScopedService` 实例被释放。另外请注意，每次实例化 `OwningComponent` 和 `OwningComponent2` 时，它们都会收到一个新的 `ScopedService` 实例。

**注意**  
不要在从 `OwningComponentBase` 派生的组件上实现 `IDisposable`，因为这会阻止作用域实例的自动释放！

## 实验结论

现在实验完成了，让我们对注入依赖项的生命周期得出一些结论。每次创建实例时，它都会获得一个新的 GUID。这让我们很容易看出是新创建了实例还是复用了同一个实例。

*瞬时生命周期*很简单。瞬时生命周期意味着每次都会获得一个新实例。这对于 Blazor WASM 和 Blazor Server 都是一样的。

*单例生命周期*意味着在 Blazor WASM 中，整个应用程序生命周期内只会获得一个实例。如果你真的需要在所有使用场景和选项卡之间共享一个实例，你需要把它放在服务器端，并通过调用服务器来访问它。但在 Blazor Server 中，所有用户都使用同一个实例。请确保不要在单例中存放任何用户信息，因为这会导致信息泄露给其他用户（很糟糕！）。

*作用域生命周期*在 Blazor WASM 中与单例生命周期相同。但在 Blazor Server 中，我们需要小心。Blazor Server 使用浏览器和服务器之间的 SignalR 连接（称为 circuit），作用域实例与该 circuit 相关联。如果你需要为特定组件提供作用域行为，可以从 `OwningComponentBase` 类派生。

对于 Blazor WebAssembly 和 Blazor Server，如果你需要在用户无论使用哪个选项卡时都拥有同一个实例，则不能依赖依赖注入来为你完成这项工作。你需要自己进行一些状态处理！更多内容请参见第 11 章。

## 构建 Pizza 服务

让我们回到 `PizzaPlace` 项目，并为其引入一些服务。我至少能想到两个服务：一个用于获取菜单，另一个用于在用户点击 Order 按钮时下订单。目前这些服务将非常简单，但之后我们将用它们来建立与服务器的通信。

首先查看 Index 组件，即清单 5-26（为简洁起见，省略了标记）。

```
@code {
private State State { get; } = new State();
protected override void OnInitialized()
{
State.Menu.Add(
new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy));
State.Menu.Add(
new Pizza(2, "Margarita", 7.99M, Spiciness.None));
State.Menu.Add(
new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot));
}
private void AddToBasket(Pizza pizza)
=> State.Basket.Add(pizza.Id);
private void RemoveFromBasket(int pos)
=> State.Basket.RemoveAt(pos);
private void PlaceOrder()
{
Console.WriteLine("Placing order");
}
}
```

清单 5-26  
Index 组件

请特别注意 `State` 属性。我们将从 `MenuService` 服务（接下来构建）初始化 `State.Menu` 属性，并使用依赖注入来传递该服务。

### 添加 MenuService 和 IMenuService 抽象

如果你使用的是 Visual Studio，请右键单击 `PizzaPlace.Shared` 项目，选择“添加”➤“新建项”。如果你使用的是 Code，请右键单击 `PizzaPlace.Shared` 项目，选择“添加文件”。添加一个新的接口类 `IMenuService` 并按清单 5-27 完成它。

```
using System.Threading.Tasks;
namespace PizzaPlace.Shared
{
public interface IMenuService
{
ValueTask GetMenu();
}
}
```

清单 5-27  
IMenuService 接口



## 使用服务订购披萨

该接口允许我们获取菜单。注意 `GetMenu` 方法返回的是 `ValueTask<Menu>`；这是因为我们希望服务从服务器获取菜单（我们将在后续章节中构建这一功能），并且希望该方法支持异步调用。

让我们详细说明一下。首先，更新 Index 组件的 `OnInitializedAsync` 方法（不要忘记顶部的 `@inject`），如清单 [5-28] 所示。这是一个在其声明中使用了 `async` 关键字的异步方法。

**切勿**在 Blazor 组件的构造函数中调用异步服务；请始终使用 `OnInitializedAsync` 或 `OnParametersSetAsync`。

在 `OnInitializedAsync` 方法内部，我们使用 `await` 关键字调用 `GetMenu` 方法，这要求 `GetMenu` 返回一个 `Task<Menu>` 或 `ValueTask<T>`。

但为什么是 `ValueTask<T>` 而不是 `Task<T>`？因为我不知道别人会如何实现 `GetMenu` 方法。他们可能会同步执行，例如从缓存中获取，此时使用 `Task<T>` 比 `ValueTask<T>` 的开销更大。

此外，`ValueTask<T>` 是值类型，意味着在同步情况下它不会进入堆。如果你想了解更多，Apress 出版过一本关于此主题的优秀书籍，名为 *Pro .NET 内存管理：为了更好的代码、性能和可扩展性*。

```
@page "/"
@inject IMenuService MenuService

@State.ToJson()
@code {
private State State { get; } = new State();
protected override async Task OnInitializedAsync()
{
Menu menu = await MenuService.GetMenu();
foreach(Pizza pizza in menu.Pizzas)
{
State.Menu.Add(pizza);
}
}
private void AddToBasket(Pizza pizza)
=> State.Basket.Add(pizza.Id);
private void RemoveFromBasket(int pos)
=> State.Basket.RemoveAt(pos);
private void PlaceOrder()
{
Console.WriteLine("Placing order");
}
}
清单 5-28：使用 IMenuService
```

我们还没有准备好运行此应用程序，因为我们尚未配置依赖注入。但不管怎样，先运行它！当出现错误时，查看浏览器的调试器控制台。你应该会看到以下错误：

```
Unhandled exception rendering component: Cannot provide a value for property 'MenuService' on type 'PizzaPlace.Client.Pages.Index'. There is no registered service of type 'PizzaPlace.Shared.IMenuService'.
```

依赖注入无法为 `IMenuService` 提供实例。当然不能！我们并没有实现这个接口。

在 PizzaPlace.Shared 项目中添加一个新的 `HardCodedMenuService` 类，如清单 [5-29] 所示。`GetMenu` 方法返回一个新的 `ValueTask<Menu>`，其中包含三种不同的披萨。

```
using System.Collections.Generic;
using System.Threading.Tasks;
namespace PizzaPlace.Shared
{
public class HardCodedMenuService : IMenuService
{
public ValueTask<Menu> GetMenu()
=> new ValueTask<Menu>(
new Menu
{
Pizzas = new List<Pizza> {
new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy),
new Pizza(2, "Margarita", 7.99M, Spiciness.None),
new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot)
}
});
}
}
}
清单 5-29：HardCodedMenuService 类
```

现在我们可以在 Index 组件中使用 `IMenuService` 了。

打开客户端项目中的 `Program.cs`。我们将使用一个瞬态对象，如清单 [5-30] 所示。

```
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
builder.RootComponents.Add<App>("#app");
builder.Services.AddScoped(sp => new HttpClient
{
BaseAddress = new Uri(
builder.HostEnvironment.BaseAddress)
});
builder.Services
.AddTransient<IMenuService, HardCodedMenuService>();
await builder.Build().RunAsync();
}
}
}
清单 5-30：为 MenuService 配置依赖注入
```

运行你的 Blazor 项目。一切应该仍然正常工作！在接下来的章节中，我们将用一个能从服务器数据库检索所有数据的服务来替换它。

## 使用服务订购披萨

当用户选择了披萨并填写了客户信息后，我们希望将订单发送到服务器，这样他们就可以预热烤箱并将美味的披萨送到客户地址。首先，在 PizzaPlace.Shared 项目中添加一个 `IOrderService` 接口，如清单 [5-31] 所示。

```
using System.Threading.Tasks;
namespace PizzaPlace.Shared
{
public interface IOrderService
{
ValueTask PlaceOrder(ShoppingBasket basket);
}
}
清单 5-31：作为 C# 接口的 IOrderService 抽象
```

要下单，我们只需将购物篮发送到服务器。在下一章中，我们将构建实际的下订单服务器端代码；目前，我们将使用一个假的实现，仅将订单写入浏览器的控制台。在 PizzaPlace.Shared 项目中添加一个名为 `ConsoleOrderService` 的类，如清单 [5-32] 所示。

```
using System;
using System.Threading.Tasks;
namespace PizzaPlace.Shared
{
public class ConsoleOrderService : IOrderService
{
public ValueTask PlaceOrder(ShoppingBasket basket)
{
Console.WriteLine($"Placing order for {basket.Customer.Name}");
return new ValueTask();
}
}
}
清单 5-32：ConsoleOrderService
```

`PlaceOrder` 方法仅仅将购物篮写入控制台。不过，该方法实现了 .NET 的异步模式，因此我们需要返回一个新的 `ValueTask` 实例。

将 `IOrderService` 注入到 Index 组件中，如清单 [5-33] 所示。

```
@page "/"
@inject IMenuService MenuService
@inject IOrderService orderService
清单 5-33：注入 IOrderService
```

并在用户点击“Order”按钮时使用订单服务，替换 Index 组件中 `PlaceOrder` 方法的实现。由于 `orderService` 返回一个 `ValueTask`（与 `Task` 类似），我们需要使用 `await` 语法来调用它，如清单 [5-34] 所示。

```
private async Task PlaceOrder()
{
await orderService.PlaceOrder(State.Basket);
}
清单 5-34：异步的 PlaceOrder 方法
```

最后一步是配置依赖注入。同样，我们将 `IOrderService` 设置为瞬态，如清单 [5-35] 所示。

```
builder.Services
.AddTransient<IMenuService, HardCodedMenuService>();
builder.Services
.AddTransient<IOrderService, ConsoleOrderService>();
清单 5-35：为 OrderService 配置依赖注入
```

思考一下：替换其中一个服务的实现需要多大的工作量？只有一个地方指明了我们将使用哪个类，那就是 `Program`（或 Blazor Server 中的 `Startup`）。在后面的章节中，我们将构建存储菜单和订单所需的服务器端代码，再之后的一章，我们将用真正的服务替换掉这些服务！

再次生成并运行你的项目，打开浏览器的调试器，然后打开控制台选项卡。订购一些披萨并点击“Order”按钮。你应该会看到控制台输出了反馈信息。



### 小结

本章讨论了依赖倒置，这是构建易于维护和可测试的面向对象应用程序的最佳实践。我们还看到，依赖注入使得创建带有依赖关系的对象变得非常容易，尤其是那些使用了依赖倒置的对象。接着，我们了解了 Blazor 自带的依赖注入。在配置依赖注入时，需要特别注意实例的生命周期，因此让我们再来回顾一下。

*瞬时对象*总是不同的：每个组件和每个服务都会获得一个新实例。

*作用域对象*在同一用户的连接中是相同的，但在不同用户和不同连接之间则不同。如果某个特定组件需要作用域行为，可以从 `OwningComponentBase` 类派生。

*单例对象*对于每个对象和每个请求都是相同的，但在 Blazor WebAssembly 和 Blazor Server 之间仍然有不同的生命周期。

