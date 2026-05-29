# 5. 使用 xUnit.net 的测试驱动方法

在过去十年中，测试驱动开发（TDD）已成为软件开发过程中广泛接受的关键领域。在传统的开发方法中，大多数设计和技术缺陷通常是在开发后期或测试阶段才被发现。这不仅会影响应用程序的质量，还会给项目时间表和业务目标带来严重的运营开销。TDD 技术有助于在设计和技术缺陷出现之前就提前发现它们，甚至在特定功能开发开始之前。TDD 由小型开发迭代组成，在这些迭代中，首先为应用程序功能编写单元测试用例，然后开始实际开发该功能，目标是使测试用例的通过率达到 100%。

TDD 方法有许多优点。以下是一些重要的亮点：

*   TDD 在开发早期阶段就能识别设计失误和边界情况，从而通过减少返工需求来缩短整体开发时间。

*   可以对单个组件进行测试，从而更好地控制代码质量。

*   由于单元测试促进了松耦合组件，技术设计的质量将得到提高。

*   有了单元测试，理解和维护遗留代码会容易得多。

*   将单元测试与构建定义一起自动化，可确保仓库中的代码是正确的。

*   单元测试可以被视为文档。

*   新的单元测试框架的出现使得编写测试变得容易。

一个良好的应用程序单元测试套件应包含以下标准：

*   单元测试应覆盖小而独立的代码块。

*   一个测试用例应只有一个断言，并且该断言应仅限于正在执行的测试。在极少数情况下，最多可以有两个断言。

*   单元测试应独立于基础设施，这意味着它们不应有任何物理依赖，例如数据库或文件系统。

*   我们在测试类中编写的代码不应包含在常规应用程序代码中。

*   单元测试应能够使用测试运行器独立运行，并应支持自动化。

*   应创建并使用适当的测试数据存根来测试参数化测试的各种场景。

*   单元测试应使用模拟框架来注入依赖项，例如 Web 服务或数据访问层。应为频繁使用且应在后续测试中持久化的 API（例如会话或缓存）创建虚假实现。

*   单元测试应作为构建过程的一部分集成，并应为代码覆盖率指标生成报告。

本章介绍使用 xUnit.net 框架进行测试驱动开发的基本概念。在此过程中，我们将为 Automobile Server Center 应用程序定义标准，并开发示例性的 xUnit 测试。我们将使用 MOQ 作为模拟框架，通过它来模拟实际的 Azure 存储服务调用。

## 测试驱动开发生命周期

测试驱动开发主要包括三个阶段，如图 5-1 所示。对于功能需求的每一次变更，这些阶段都会循环重复。这些阶段如下：

![A448765_1_En_5_Fig1_HTML.jpg](img/A448765_1_En_5_Fig1_HTML.jpg)

图 5-1.

测试驱动开发生命周期

1.  测试用例生成

2.  应用程序代码开发

3.  代码优化

在测试用例生成阶段，开发人员首先使用 xUnit 等框架，针对业务需求编写测试用例。这些测试用例不必覆盖全部功能，但应推动最终功能结果的某些目标达成。这些测试用例应在开始编写应用程序代码之前开发。测试用例完成后，执行它们，预期所有测试用例都会失败。此阶段的主要目的是确保功能需求以测试用例的形式被捕获。

应用程序代码开发是下一个阶段；开发人员开始编写应用程序代码，以满足上一阶段开发的测试用例的目标。此阶段确保开发人员只编写通过测试用例所需的代码，而不会编写不必要的代码。当应用程序代码准备就绪后，再次执行测试用例，预期所有测试用例都会通过。

在代码优化阶段，对应用程序代码进行重构，以满足编码标准并提高性能，以使其达到生产就绪状态。再次执行测试用例，如果任何测试用例失败，则应相应地修复应用程序代码。

在代码优化阶段之后，应开发一组新的测试用例，以实现任何缺失的功能。因此，整个过程会重复进行，直到所有功能都实现为止。

## 理解 xUnit.net

xUnit.net 是一个免费的、开源的、基于社区的、用于 .NET Framework 和 .NET Core 的单元测试工具。由 James Newkirk 和 Brad Wilson 开发，xUnit 是用于 C#、F#、VB.NET 和其他 .NET 语言进行单元测试的最新技术。它是 .NET 基金会的一部分，并遵循其行为准则运作。xUnit.net 提供了详尽的 API 用于编写单元测试用例，其测试运行器可以轻松地与 Visual Studio 以及包括 TFS 和 Travis 在内的自动化构建系统集成。

与 MSTest 和 NUnit 等同类框架相比，xUnit 具有许多优势：

*   可以通过为每个测试创建新实例来在隔离状态下运行测试

*   对 `Test` 类和 `Test` 方法的执行提供更多控制

*   具有出色的可扩展性支持，因为我们可以比其他框架更容易地扩展默认属性和断言

*   通过使用参数化测试，对向同一测试传递多个数据集有很好的支持

*   促进编写干净且可维护的测试

*   鼓励使用默认语言特性而非依赖框架来编写测试

*   对断言异常有很好的支持

*   性能比其他框架更快

*   不需要额外的文件（如 `vsmdi`）来跟踪测试

*   测试执行不依赖于文件系统

xUnit 可以通过 NuGet 安装到任何应用程序中使用。Visual Studio 与用于运行 xUnit 测试的 xUnit 运行器具有良好的兼容性。我们只需要从 NuGet 安装 xUnit 运行器即可。

注意

其他框架如 NUnit 和 MSTest 可作为 xUnit 的替代方案，但它们在前述的一些关键优势上有所欠缺。xUnit 当前的创新和新功能由其开源社区驱动，这显然使 xUnit 在竞争对手中脱颖而出。

## xUnit.net 与 MOQ 入门指南

在本节中，我们将为汽车服务中心应用程序编写简单的 xUnit 测试用例。首先，我们将重点为 Home 控制器编写单元测试。为了遵循将单元测试代码与应用程序代码分离的标准，我们将创建一个名为 `ASC.Tests` 的新 .NET Core 类库，如图 5-2 所示。

![A448765_1_En_5_Fig2_HTML.jpg](img/A448765_1_En_5_Fig2_HTML.jpg)

图 5-2.

在 ASC.Solution 中创建 ASC.Tests 项目

如图 5-3 所示安装 xUnit NuGet 包。

注意

我们将安装 xUnit 和 xUnit Visual Studio 测试运行器的最新版本。

![A448765_1_En_5_Fig3_HTML.jpg](img/A448765_1_En_5_Fig3_HTML.jpg)

图 5-3.

在 ASC.Tests 项目中安装 xUnit NuGet 包

要在 Visual Studio 中运行 xUnit 测试，我们需要 xUnit Visual Studio 测试运行器。从 NuGet 安装 `xUnit.Runner.VisualStudio`，如图 5-4 所示。

![A448765_1_En_5_Fig4_HTML.jpg](img/A448765_1_En_5_Fig4_HTML.jpg)

图 5-4.

在 ASC.Tests 项目上安装 xUnit 测试运行器

因为我们需要测试 Home 控制器，所以向 `ASC.Tests` 项目添加对 `ASC.Web` 项目的引用，如图 5-5 所示。

![A448765_1_En_5_Fig5_HTML.jpg](img/A448765_1_En_5_Fig5_HTML.jpg)

图 5-5.

在 ASC.Tests 项目上添加 ASC.Web 项目引用

创建一个名为 `HomeControllerTests` 的新类文件。该类将包含所有与 Home 控制器相关的测试。根据功能规格说明，我们知道主页应返回 `ViewResult` 类型，不应返回任何模型，并且不应包含验证错误。覆盖这些场景的基本模板可以编写如清单 5-1 所示。

```
using System;
using ASC.Web.Controllers;
using Xunit;
namespace ASC.Tests
{
public class HomeControllerTests
{
[Fact]
public void HomeController_Index_View_Test()
{
}
[Fact]
public void HomeController_Index_NoModel_Test()
{
}
[Fact]
public void HomeController_Index_Validation_Test()
{
}
}
}
清单 5-1.
HomeController 测试模板
```

注意

在 xUnit 中，`Fact` 属性用于测试不变条件，因为测试方法不接受参数。而 `Theory` 属性则通过向测试方法传递不同的数据作为参数，来测试同一测试方法在多种变化条件下的表现。

命名约定不言自明：`ControllerName_ActionName_TestCondition_Test`。为简单起见，我们将先完成视图测试，然后是模型和验证测试。要测试 `Home` 控制器中的操作方法，我们需要在单元测试中创建 `HomeController` 的实例。当我们尝试创建 `HomeController` 的实例时，会出现如图 5-6 所示的错误。

![A448765_1_En_5_Fig6_HTML.jpg](img/A448765_1_En_5_Fig6_HTML.jpg)

图 5-6. 创建 `HomeController` 实例时出现编译错误

它提示没有将 `IOptions` 类型的参数传递给 `HomeController` 构造函数。如果我们查看 `HomeController` 构造函数，会看到传递了 `IOptions` 参数，如清单 5-2 所示。

```
private IOptions _settings;
public HomeController(IOptions settings)
{
_settings = settings;
}
```

清单 5-2. `HomeController` 构造函数

> **注意**
>
> 请参考第 2 章中的“设置应用程序配置”。我们正在使用 ASP.NET Core 的依赖注入，通过 `IOptions` 模式注入 `appsettings.json` 配置。

对于这个问题，我们有很多可能的解决方案，包括：

*   从 Web 项目读取实际的 `appsettings.json` 配置文件，并将 `IOptions<ApplicationSettings>` 传递给 `HomeController` 实例。

*   为 `IOptions<ApplicationSettings>` 创建模拟数据，并将其传递给 `HomeController` 实例。

*   重构 `HomeController` 代码，使 `IOptions<ApplicationSettings>` 不再是构造函数注入，而是使用属性注入。在单元测试中，使用正确的示例数据解析 `IOptions<ApplicationSettings>` 并将其分配给该属性。

正如我们在本章中讨论的，单元测试应该独立于基础设施，并且应尽量减少对文件系统的依赖。因此我们可以排除第一个选项。此外，构造函数注入是解决依赖关系的公认做法，这排除了第三个选项。

模拟依赖关系将简化基础设施依赖关系，并避免强制重构应用程序代码。要在 .NET Core 中创建模拟对象，我们使用 MOQ，这是一个流行的 .NET 应用程序模拟框架。在 `ASC.Tests` 项目上安装 MOQ NuGet 包，如图 5-7 所示。

![A448765_1_En_5_Fig7_HTML.jpg](img/A448765_1_En_5_Fig7_HTML.jpg)

图 5-7. 在 `ASC.Tests` 项目上安装 MOQ 框架

安装完成后，可以通过导入 MOQ 命名空间来利用 MOQ API。我们需要导入 `Microsoft.Extensions.Options` 和 `ASC.Web.Configuration` 才能使用 `IOptions<>` 和 `ApplicationSettings` 类。

在构造函数中，我们创建一个 `Mock<IOptions<>>` 实例，并设置模拟对象以返回一个新的 `ApplicationSettings` 实例。然后在单元测试中，我们将模拟对象传递给 `HomeController` 实例，如清单 5-3 所示。

```
using System;
using ASC.Web.Controllers;
using Xunit;
using Moq;
using Microsoft.Extensions.Options;
using ASC.Web.Configuration;
namespace ASC.Tests
{
public class HomeControllerTests
{
private readonly Mock<IOptions<ApplicationSettings>> optionsMock;
public HomeControllerTests()
{
// 创建 Mock IOptions 的实例
optionsMock = new Mock<IOptions<ApplicationSettings>>();
// 设置 IOptions 的 Values 属性以返回 ApplicationSettings 对象
optionsMock.Setup(ap => ap.Value).Returns(new ApplicationSettings { ApplicationTitle = "ASC" });
}
[Fact]
public void HomeController_Index_View_Test()
{
// 使用 Mock IOptions 对象实例化 HomeController
var controller = new HomeController(optionsMock.Object);
}
[Fact]
public void HomeController_Index_NoModel_Test() { }
[Fact]
public void HomeController_Index_Validation_Test() { }
}
}
```

清单 5-3. 使用 MOQ 解析 `IOptions` 依赖关系

要运行我们的测试，我们需要安装 `Microsoft.TestPlatform.TestHost` 和 `Microsoft.NET.Test.Sdk` NuGet 包。

![A448765_1_En_5_Fig9_HTML.jpg](img/A448765_1_En_5_Fig9_HTML.jpg)

图 5-9. 在 `ASC.Tests` 项目上安装 `Microsoft.NET.Test.Sdk` NuGet 包

![A448765_1_En_5_Fig8_HTML.jpg](img/A448765_1_En_5_Fig8_HTML.jpg)

图 5-8. 在 `ASC.Tests` 项目上安装 `Microsoft.TestPlatform.TestHost` NuGet 包

打开 Visual Studio 的测试资源管理器以发现所有单元测试。然后运行所有测试，如图 5-10 和 5-11 所示。

![A448765_1_En_5_Fig11_HTML.jpg](img/A448765_1_En_5_Fig11_HTML.jpg)

图 5-11. 从测试资源管理器发现并运行所有 xUnit 测试用例

![A448765_1_En_5_Fig10_HTML.jpg](img/A448765_1_En_5_Fig10_HTML.jpg)

图 5-10. 在 Visual Studio 中打开测试资源管理器

为了演示测试失败的结果，期望返回 `JsonResult` 而不是 `ViewResult`，然后重新运行测试。测试应该会失败，如图 5-12 所示。

![A448765_1_En_5_Fig12_HTML.jpg](img/A448765_1_En_5_Fig12_HTML.jpg)

图 5-12. 测试断言失败

完成其他两个待处理的测试，如清单 5-4 所示。

```
[Fact]
public void HomeController_Index_NoModel_Test()
{
var controller = new HomeController(optionsMock.Object);
// Assert Model for Null
Assert.Null((controller.Index() as ViewResult).ViewData.Model);
}

[Fact]
public void HomeController_Index_Validation_Test()
{
var controller = new HomeController(optionsMock.Object);
// Assert ModelState Error Count to 0
Assert.Equal(0, (controller.Index() as ViewResult).ViewData.ModelState.ErrorCount);
}
```

代码清单 5-4. `HomeController` 测试

重新运行测试。所有测试均应通过，如图 5-13 所示。

![A448765_1_En_5_Fig13_HTML.jpg](img/A448765_1_En_5_Fig13_HTML.jpg)

图 5-13. 所有测试均已通过

我们也可以从命令行提示符运行单元测试用例。打开 CMD，导航到测试项目目录，然后执行`dotnet test`命令，如图 5-14 所示。

![A448765_1_En_5_Fig14_HTML.jpg](img/A448765_1_En_5_Fig14_HTML.jpg)

图 5-14. 从命令提示符执行 xUnit 测试用例

同样，如果有任何测试失败，它们也会在 CMD 中报告，如图 5-15 所示。

![A448765_1_En_5_Fig15_HTML.jpg](img/A448765_1_En_5_Fig15_HTML.jpg)

图 5-15. 命令提示符下显示失败的测试用例

注意：我们只编写了几个单元测试用例来演示如何开始使用 xUnit。始终建议编写多个单元测试用例以覆盖所有功能。推荐的流程包括以下步骤：

1.  完成待开发屏幕或组件的功能分析。
2.  编写功能测试用例文档，概述作为开发完成签收的一部分需要测试的所有场景。
3.  编写 xUnit 测试用例。
4.  开发应用程序代码，并遵循“测试驱动开发生命周期”部分中建议的迭代过程。
5.  屏幕或组件开发完成后，评估功能测试用例文档以及 xUnit 测试用例，并签收开发完成报告。

如第 1 章所述，不同的组织可能遵循不同的方法，但满足功能需求和实现代码质量的核心本质保持不变。

## 设置会话状态中间件及其单元测试伪造

到目前为止，在本章中，您已经了解了如何编写单元测试用例以及如何使用 MOQ 框架通过模拟数据解决依赖关系。MOQ 框架帮助我们实现独立于基础设施和典型系统依赖的单元测试用例。但在某些场景下，设置模拟数据可能过于繁琐，并且可能需要为所有依赖类型编写大量代码。例如，如果控制器操作严重依赖于会话和缓存提供程序，那么使用相关的模拟数据创建所有会话和缓存键既耗时又难以维护。在这些场景中，我们可以创建目标类型的伪造实现，以便单元测试将使用这些伪造实现而不是实际的提供程序。在汽车服务中心应用程序中，我们将使用会话状态来演示伪造实现。

会话状态是几乎所有现代 Web 应用程序都使用的最常见的 API，用于保存和检索特定于用户的信息，这些信息对多个页面是通用的，并在不同请求之间共享。以前，应用程序在每次发出新请求且同一用户访问新页面时，都会从其持久化介质（例如数据库）中检索此用户特定信息。由于需要不必要的数据库命中来获取相同的信息，这不是一种可扩展且推荐的方法。为了解决这个问题，使用会话状态来保存和检索给定用户在请求之间的数据。

在以前版本的 ASP.NET 中，通过使用`HttpSessionState`，会话管理很简单。但在 ASP.NET Core MVC 应用程序中，它并不简单。我们必须将`ISession`中间件包含并配置到`请求-响应`管道中。在 ASP.NET Core 中，`ISession`公开了一个新的 API 来支持从会话状态保存和检索对象。

在 ASC.Web 项目上安装`Microsoft.AspNetCore.Session` NuGet 包，如图 5-16 所示。

![A448765_1_En_5_Fig16_HTML.jpg](img/A448765_1_En_5_Fig16_HTML.jpg)

图 5-16. 在 ASC.Web 项目上安装 Microsoft.AspNetCore.Session NuGet 包

打开`Startup.cs`，并在`ConfigureServices`方法中添加分布式内存缓存和会话中间件，如代码清单 5-5 所示。`ISession`需要`IDistributedCache`来将项目存储到持久化介质并从其中检索。`AddDistributedMemoryCache`用于将项目存储在服务器内存中。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // 添加框架服务。
    services.AddDbContext(options =>
        options.UseSqlite(Configuration.GetConnectionString("DefaultConnection")));
    services.AddIdentity()
        .AddEntityFrameworkStores()
        .AddDefaultTokenProviders();
    services.AddOptions();
    services.Configure(Configuration.GetSection("AppSettings"));
    services.AddDistributedMemoryCache();
    services.AddSession();
    services.AddMvc();
    // 添加应用程序服务。
    services.AddTransient();
    services.AddTransient();
}
```

代码清单 5-5. 在 Startup 类中添加会话和分布式内存缓存服务

现在配置 HTTP 管道以使用会话，如代码清单 5-6 所示。

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseDatabaseErrorPage();
        app.UseBrowserLink();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
    }
    app.UseSession();
    app.UseStaticFiles();
    app.UseIdentity();
    // 在此下方添加外部身份验证中间件。要配置它们，请参阅 https://go.microsoft.com/fwlink/?LinkID=532715
    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
}
```

代码清单 5-6. 将会话添加到 HTTP 管道

在 ASP.NET Core 应用程序中，默认情况下，保存和检索复杂对象并不直接（`ISession` API 仅通过 `SetInt32`、`SetString`、`GetInt32` 和 `GetString` 支持 `Int32` 和 `String` 类型）。我们必须将复杂对象序列化后保存到会话中；在从会话中检索对象时，又必须进行反序列化。我们将使用 JSON 序列化（借助 `Newtonsoft.Json` NuGet 包），它轻量且易于使用。在 `ASC.Utilities` 中创建 `SessionExtensions` 辅助类，以帮助应用程序代码执行上述功能。

要在 `ASC.Utilities` 项目中获取 `ISession` API，我们需要添加 `Microsoft.AspNetCore.Session` NuGet 包引用，如图 5-17 所示。

![A448765_1_En_5_Fig17_HTML.jpg](img/A448765_1_En_5_Fig17_HTML.jpg)

图 5-17. 将 Microsoft.AspNetCore.Session NuGet 包添加到 ASC.Utilities 项目

添加会话引用后，更新 `SessionExtensions` 辅助类，如代码清单 5-7 所示。

```csharp
using Microsoft.AspNetCore.Http;
using Newtonsoft.Json;
using System.Text;

namespace ASC.Utilities
{
    public static class SessionExtensions
    {
        public static void SetSession(this ISession session, string key, object value)
        {
            session.Set(key, Encoding.ASCII.GetBytes(JsonConvert.SerializeObject(value)));
        }

        public static T GetSession<T>(this ISession session, string key)
        {
            byte[] value;
            // ... (代码片段在此处截断)
        }
    }
}
```

if (session.TryGetValue(key, out value))

{

return JsonConvert.DeserializeObject(Encoding.ASCII.GetString(value));

}

else

{

return default(T);

}

}

}

}

代码清单 5-7.

SessionExtensions 辅助类

要在 `ASC.Web` 项目中使用这些扩展方法，我们需要将 `ASC.Utilities` 项目引用添加到 `ASC.Web` 项目中，如图 5-18 所示。

![A448765_1_En_5_Fig18_HTML.jpg](img/A448765_1_En_5_Fig18_HTML.jpg)

图 5-18.

将 `ASC.Utilities` 项目引用添加到 `ASC.Web` 项目

我们将修改 `HomeController` 的 `Index` 操作，以使用会话并存储一个任意的键和值用于演示，如代码清单 5-8 所示。

```
public IActionResult Index()

{

// 设置会话

HttpContext.Session.SetSession("Test", _settings.Value);

// 获取会话

var settings = HttpContext.Session.GetSession("Test");

// 使用 IOptions

ViewBag.Title = _settings.Value.ApplicationTitle;

return View();

}
```

代码清单 5-8.

在 `HomeController` 的 `Index` 操作中使用会话

运行单元测试用例。所有测试都会在设置会话变量的同一行失败，如图 5-19 所示。

![A448765_1_En_5_Fig19_HTML.jpg](img/A448765_1_En_5_Fig19_HTML.jpg)

图 5-19.

由会话依赖导致的测试失败

测试失败是因为 `HttpContext` 为 null。单元测试像运行其他普通 C# 方法一样运行 `HomeController` 的 `Index` 操作，因此通常由 Web 服务器（如 IIS）填充的默认 Web 功能在测试执行期间将不可用。由于 `HttpContext` 本身为 null，显然 `Session` 也不可用。

为了解决这个问题，我们将在单元测试项目中创建一个 `ISession` 的虚假实现，并将其分配给一个模拟的 `HttpContext`。最后，我们将模拟的 `HttpContext` 关联到控制器实例并执行测试。在 `ASC.Tests` 项目中创建一个名为 `TestUtilities` 的新文件夹，并创建一个名为 `FakeSession` 的类，该类将实现 `ISession` 接口，如代码清单 5-9 所示。

```
public class FakeSession : ISession

{

public bool IsAvailable => throw new NotImplementedException();

public string Id => throw new NotImplementedException();

public IEnumerable Keys => throw new NotImplementedException();

private Dictionary sessionFactory = new Dictionary();

public void Clear()

{

throw new NotImplementedException();

}

public Task CommitAsync()

{

throw new NotImplementedException();

}

public Task LoadAsync()

{

throw new NotImplementedException();

}

public void Remove(string key)

{

throw new NotImplementedException();

}

public void Set(string key, byte[] value)

{

if (!sessionFactory.ContainsKey(key))

sessionFactory.Add(key, value);

else

sessionFactory[key] = value;

}

public bool TryGetValue(string key, out byte[] value)

{

if (sessionFactory.ContainsKey(key) && sessionFactory[key] != null)

{

value = sessionFactory[key];

return true;

}

else

{

value = null;

return false;

}

}

}
```

代码清单 5-9.

在 `ASC.Tests` 项目中的虚假会话实现

这里我们创建了一个简单的 `Dictionary<string, byte []>`，它将满足我们保存会话数据的目的。我们实现了两个方法：`Set` 和 `TryGetValue`，它们分别主要用于从会话中保存和检索值（在我们的实现中，即 Dictionary）。下一步是创建一个模拟的 `HttpContext`，并将 `FakeSession` 分配给模拟 `HttpContext` 的 `Session` 属性，如代码清单 5-10 所示。

```
private readonly Mock> optionsMock;

private readonly Mock mockHttpContext;

public HomeControllerTests()

{

// 创建 Mock IOptions 的实例

optionsMock = new Mock>();

mockHttpContext = new Mock();

// 将 FakeSession 设置到 HttpContext.Session

mockHttpContext.Setup(p => p.Session).Returns(new FakeSession());

// 设置 IOptions 的 Values 属性以返回 ApplicationSettings 对象

optionsMock.Setup(ap => ap.Value).Returns(new ApplicationSettings { ApplicationTitle = "ASC" });

}
```

代码清单 5-10.

将虚假会话设置到模拟的 `HttpContext`

要在单元测试中使用模拟的 `HttpContext`，我们必须使用模拟的 `HttpContext` 实例设置 `ControllerContext.HttpContext`，如代码清单 5-11 所示。

```
[Fact]

public void HomeController_Index_View_Test()

{

// 使用 Mock IOptions 对象实例化 HomeController

var controller = new HomeController(optionsMock.Object);

controller.ControllerContext.HttpContext = mockHttpContext.Object;

Assert.IsType(typeof(ViewResult), controller.Index());

}
```

代码清单 5-11.

将模拟的 `HttpContext` 实例设置到控制器上下文

类似地，在其他测试中也进行此设置，并运行所有测试用例。所有测试都应通过，不会出现任何异常。现在我们将编写一个新的测试用例，以检查会话是否至少包含一个值。为了重用 `ASC.Utilities` 项目中的会话扩展方法，请在 `ASC.Tests` 中添加对它的引用。

![A448765_1_En_5_Fig20_HTML.jpg](img/A448765_1_En_5_Fig20_HTML.jpg)

图 5-20.

将 `ASC.Utilities` 项目引用添加到 `ASC.Tests` 项目

编写一个新的测试用例，如代码清单 5-12 所示，以检查基于键 `Test` 的会话值。

```
[Fact]
public void HomeController_Index_Session_Test()
{
    var controller = new HomeController(optionsMock.Object);
    controller.ControllerContext.HttpContext = mockHttpContext.Object;
    controller.Index();
    // 键为 "Test" 的会话值不应为 null
    Assert.NotNull(controller.HttpContext.Session.GetSession("Test"));
}
```

代码清单 5-12.
测试会话值的测试用例

执行所有测试。所有测试都将通过，如图 5-21 所示。

![A448765_1_En_5_Fig21_HTML.jpg](img/A448765_1_En_5_Fig21_HTML.jpg)

图 5-21.
xUnit 测试用例成功执行

注意

代码覆盖率报告是通过分析单元测试所覆盖的所有代码块来实现干净稳定代码的另一个重要指标。Visual Studio 2017 Enterprise 版中提供了代码覆盖率结果。我们将把 xUnit 测试用例集成到持续集成和部署工作流中，这将在本书后面介绍。

## 总结

本章伊始，你学习了单元测试及其在软件开发生命周期中的重要性。为了实现系统功能的高度正确性，始终推荐采用测试驱动开发。它还有助于提升代码质量和可复用性。TDD 提倡软件编码标准，并确保设计与依赖项之间实现松耦合。

你熟悉了编写单元测试的最佳实践；例如，单元测试应具备模块化和独立性，并应实现高代码覆盖率。你还学习了 TDD 的生命周期，该周期包括测试用例生成、应用程序代码开发和代码优化阶段。

你探索了 xUnit.net 开源框架，该框架提供了用于开发单元测试用例的 API。你首先在“汽车服务中心”应用程序中编写了简单的 xUnit 测试用例，然后扩展了测试，以通过 MOQ 框架支持模拟依赖项。你为“汽车服务中心”应用程序增加了会话功能，并创建了 `ISession` 的假实现，以演示在针对常用 Web 服务器相关 API 的单元测试中，使用假对象的便捷性。

在后续章节中，我们将把单元测试作为构建自动化流程的一部分，作为确保构建质量的首要检查。

# 6. 使用 ASP.NET Core Identity 和 OAuth 2.0 协议保护应用程序安全

技术的复杂进步通过众多创新和数据分析为许多行业带来了丰硕成果。大数据分析、机器学习和物联网的逐渐兴起，改变了传统的数据采集、转换和分析方式，并为预测分析开辟了新的视野。数据在商业决策中日益增长的重要性，不仅带来了技术挑战，也带来了严峻的安全威胁。

可以通过整个系统各个层级（如网络、服务器、应用程序、物理存储和用户）的方法和工具来保护数据安全。这些层级的信息可以通过多种方式加以保护；例如，防火墙可用作网络层的防御策略，安全套接字层可用于服务器层，可以为用户准备并应用访问控制列表，在应用程序层实现身份验证和授权概念，而加密和数据屏蔽则可以使物理数据设备更加安全。

本章重点通过实现身份验证和授权来保护我们的“汽车服务中心”应用程序。身份验证是识别试图访问信息的个体的过程。授权则通过为用户分配访问角色，来验证经过身份验证的用户对受保护信息的访问权限。幸运的是，ASP.NET Core 拥有非常强大的 Identity 系统，通过它可以轻松实现注册、登录、更改/重置密码和注销等功能。ASP.NET Identity 内置了与包括 Gmail 在内的外部提供程序进行 OAuth 集成的兼容性。我们在“汽车服务中心”中使用外部提供程序来验证外部客户的身份。

ASP.NET Identity 的主要优势如下：

*   可用于所有 ASP.NET 框架，如 MVC 和 Web Forms，并且可以通过 NuGet 包轻松地被应用程序使用。
*   为开发者提供了对用户登录和持久化身份验证信息结构的更多控制。
*   内置支持与包括 Gmail、Facebook、Microsoft 和 Twitter 在内的外部身份提供程序集成。
*   可以轻松扩展到各种数据存储，如 NoSQL 数据库。
*   默认支持角色提供程序和基于声明的身份验证。
*   提供与基于 OWIN 的应用程序的兼容性。
*   为单元测试提供了出色的支持。

在后续章节中，你将学习 ASP.NET Identity 的关键概念，以及它在“汽车服务中心”应用程序中的实际实现。

## 创建并设置管理员账户

根据汽车服务中心应用程序的需求，需要为该应用创建并设置一个管理员账户。管理员应能访问整个站点，并管理整个应用程序中的数据。管理员还应能创建和管理服务工程师。在本节中，您将学习如何开始使用 ASP.NET Core Identity，评估所有必要的构件，并在应用程序首次运行时创建一个管理员账户。

汽车服务中心 Visual Studio 解决方案是在第 1 章中通过启用个人用户账户进行身份验证而创建的。此选项会生成针对 SQL Server 数据库（SQL Server 是默认选项）执行身份验证和授权所需的默认代码。对于我们的汽车服务中心应用程序，我们需要调整此实现，以便对 Microsoft Azure 表存储使用相同的代码库。

`AccountController` 是整个身份验证代码库的重要组成部分，由 Visual Studio 默认创建。它包含以下 API 和方法：

*   `UserManager`：这是 Microsoft 提供的 `Microsoft.AspNetCore.Identity` API 的一部分，它提供了在持久化存储中管理用户的 API。
*   `SigninManager`：这是 Microsoft 提供的 `Microsoft.AspNetCore.Identity` API 的一部分，它提供了管理来自不同来源的用户登录操作的 API。
*   `IEmailSender`、`ISmsSender` 和 `ILogger`：
    *   `IEmailSender` 由 `AccountController` 用于发送账户确认和密码重置的电子邮件。
    *   `ISmsSender` 用于双因素身份验证。
    *   `ILogger` 用于记录有关用户登录过程的消息和信息。
*   操作方法：`AccountController` 具有默认的控制器操作，用于执行各种与身份验证相关的活动。这些操作用于：注册、登录、注销、外部来源登录、忘记密码、重置密码、双因素身份验证以及发送和验证代码。

Visual Studio 创建的其他文件包括支持 `AccountController` 的模型。这些模型位于 `Models/AccountViewModels` 文件夹下。`AccountController` 对应的视图位于 `Views/Account` 文件夹中。

ASP.NET Identity 的默认实现适用于 SQL Server 实例。Microsoft 仍在努力为 Azure 表存储提供程序提供 Entity Framework Core 支持；它目前被列为 EF Core 路线图中的高优先级项目（参见 [`https://github.com/aspnet/EntityFramework/wiki/Roadmap`](https://github.com/aspnet/EntityFramework/wiki/Roadmap)）。对于我们的汽车服务中心实现，我们将使用由 GitHub 上的 David Melendez 开发的 `Identityazuretable` NuGet 包。

`Identityazuretable` 向开发人员抽象了用于身份验证的 Azure 表存储请求和响应。我们将在 `Startup.cs` 中配置 ASP.NET Identity 以使用 `Identityazuretable` 的 Azure 表存储（基本上，不是将 SQL Server 配置为 Identity，而是通过 Identityazuretable 实现为汽车服务中心应用程序配置 Azure 表存储），以便 `AccountController` 的 `UserManager` 和 `SigninManager` 能够无缝工作，无需任何更改。

打开 `ASC.Web` 项目并安装 `ElCamino.AspNetCore.Identity.AzureTable` NuGet 包，如图 6-1 所示。

![A448765_1_En_6_Fig1_HTML.jpg](img/A448765_1_En_6_Fig1_HTML.jpg)

图 6-1.
将 `ElCamino.AspNetCore.Identity.AzureTable` NuGet 包安装到 `ASC.Web` 项目

打开 `ApplicationUser` 类并移除 `Identity.EntityFrameworkCore` 引用，如代码清单 6-1 所示。

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
```

代码清单 6-1.

# Identity.EntityFrameworkCore 引用

添加对 `ElCamino.AspNetCore.Identity.AzureTable.Model` 的引用，如代码清单 6-2 所示。此更改是为了确保我们不使用从 Entity Framework Core 获得的 `IdentityUser` 实例，同时为 Azure 表实体生成正确的键。

```csharp
using ElCamino.AspNetCore.Identity.AzureTable.Model;

namespace ASC.Web.Models
{
    // 通过向 ApplicationUser 类添加属性来添加应用程序用户的个人资料数据
    public class ApplicationUser : IdentityUser
    {
    }
}
```

**代码清单 6-2.** `ElCamino.AspNetCore.Identity.AzureTable.Model` 引用

现在将 `ApplicationDbContext` 更改为继承自 `IdentityCloudContext`，如代码清单 6-3 所示。此更改是为了确保我们使用 `CloudTable` 和 `CloudTableClient` 实例。

```csharp
using ElCamino.AspNetCore.Identity.AzureTable;
using ElCamino.AspNetCore.Identity.AzureTable.Model;

namespace ASC.Web.Data
{
    public class ApplicationDbContext : IdentityCloudContext
    {
        public ApplicationDbContext() : base() { }
        public ApplicationDbContext(IdentityConfiguration config) : base(config) { }
    }
}
```

**代码清单 6-3.** 使 `ApplicationDbContext` 继承自 `IdentityCloudContext`

让我们修改 `Startup` 类，以配置 ASP.NET Core Identity 使用修改后的 `ApplicationDbContext` 和 Azure 存储。移除 `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 引用，并添加 `ElCamino.AspNetCore.Identity.AzureTable.Model` 引用，如代码清单 6-4 所示。

```csharp
using ElCamino.AspNetCore.Identity.AzureTable.Model;
```

**代码清单 6-4.** `ElCamino.AspNetCore.Identity.AzureTable.Model` 引用

更改 `Startup` 类的 `ConfigureServices` 方法，如代码清单 6-5 所示。我们为 ASP.NET Core Identity 配置 Azure 表存储，配置从 `appsettings.json` 文件中读取。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // 添加 Elcamino Azure 表 Identity 服务。
    services.AddIdentity((options) =>
    {
        options.User.RequireUniqueEmail = true;
    })
    .AddAzureTableStores(new Func(() =>
    {
        IdentityConfiguration idconfig = new IdentityConfiguration();
        idconfig.TablePrefix = Configuration.GetSection("IdentityAzureTable:IdentityConfiguration:TablePrefix").Value;
        idconfig.StorageConnectionString = Configuration.GetSection("IdentityAzureTable:IdentityConfiguration:StorageConnectionString").Value;
        idconfig.LocationMode = Configuration.GetSection("IdentityAzureTable:IdentityConfiguration:LocationMode").Value;
        return idconfig;
    }))
    .AddDefaultTokenProviders()
    .CreateAzureTablesIfNotExists();

    services.AddOptions();
    services.Configure(Configuration.GetSection("AppSettings"));
    services.AddSession();
    services.AddMvc();

    // 添加应用程序服务。
    services.AddTransient();
    services.AddTransient();
}
```

**代码清单 6-5.** 为 ASP.NET Core Identity 配置 Azure 表存储

将 Azure 表存储 `ConnectionString` 设置添加到 `appsettings.json` 文件中，如代码清单 6-6 所示。

```json
{
  "AppSettings": {
    "ApplicationTitle": "汽车服务中心应用程序"
  },
  "ConnectionStrings": {
    "DefaultConnection": "UseDevelopmentStorage=true;"
  },
  "IdentityAzureTable": {
    "IdentityConfiguration": {
      "TablePrefix": "ASC",
      "StorageConnectionString": "UseDevelopmentStorage=true;",
      "LocationMode": "PrimaryOnly"
    }
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
```

**代码清单 6-6.** Azure 表存储 `ConnectionString` 设置

现在我们已经将 `ASC.Web` 项目配置为使用 `Identityazuretable` 包，接下来将通过自定义中间件在应用程序运行时预配管理员用户。在 `ASC.Web` 项目的 `Data` 文件夹中创建一个 `StorageDataSeed.cs` 类。创建一个接口，作为向 Azure 存储进行数据种子设定的契约，如清单 6-7 所示。该接口需要 `UserManager`、`SigninManager` 和 `IOptions<>` 来设定数据种子。

```csharp
public interface IIdentitySeed
{
    Task Seed(UserManager userManager, RoleManager roleManager, IOptions options);
}
```

**清单 6-7.** `IIdentitySeed` 接口

在同一个类中实现 `IIdentitySeed` 接口，如清单 6-8 所示。`IdentitySeed` 类将实现 `IIdentitySeed` 接口。`Seed` 方法首先从 `IOptions<>` 实例中获取所有以逗号分隔的角色，并按逗号拆分角色字符串。然后遍历所有角色，确保这些角色已在 Azure 存储中创建（如果尚未存在）。接着检查管理员用户；如果管理员用户不存在，则使用指定的配置创建该用户，并将其关联到管理员角色。两个声明——`Email` 和 `IsActive`——会被附加到该用户。`Email` 用于读取用户的电子邮件，`IsActive` 将在未来用于停用系统中的用户。

```csharp
public class IdentitySeed : IIdentitySeed
{
    public async Task Seed(UserManager userManager, RoleManager roleManager, IOptions options)
    {
        // 获取所有以逗号分隔的角色
        var roles = options.Value.Roles.Split(new char[] { ',' });

        // 如果角色不存在则创建
        foreach (var role in roles)
        {
            if (!await roleManager.RoleExistsAsync(role))
            {
                IdentityRole storageRole = new IdentityRole
                {
```


Name = role

};

IdentityResult roleResult = await roleManager.CreateAsync(storageRole);

}

}

// 如果管理员不存在则创建

var admin = await userManager.FindByEmailAsync(options.Value.AdminEmail);

if (admin == null)

{

ApplicationUser user = new ApplicationUser

{

UserName = options.Value.AdminName,

Email = options.Value.AdminEmail,

EmailConfirmed = true

};

IdentityResult result = await userManager.CreateAsync(user, options.Value.AdminPassword);

await userManager.AddClaimAsync(user, new System.Security.Claims.Claim("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress", options.Value.AdminEmail));

await userManager.AddClaimAsync(user, new System.Security.Claims.Claim("IsActive", "True"));

// 将管理员添加到管理员角色

if (result.Succeeded)

{

await userManager.AddToRoleAsync(user, "Admin");

}

}

}

}

清单 6-8.

`IdentitySeed` 类

```

由于我们通过 `IOptions<>` 读取管理员信息，因此需要确保在 `appsettings.json` 文件中指定配置，如清单 6-9 所示。

```

"AppSettings": {

"ApplicationTitle": "汽车服务中心应用程序",

"AdminEmail": "asc.superuser@gmail.com",

"AdminName":  "Admin",

"AdminPassword": "P@ssw0rd",

"Roles":  "Admin,User"

},

清单 6-9.

`appsettings.json` 文件中的管理员用户配置

```

注意

此处使用 Gmail 电子邮件地址仅用于演示目的。在实际应用中，我们会使用组织账户进行注册和通信。

使用新属性更新 `ApplicationSettings` 类，以保存与管理员相关的配置，如清单 6-10 所示。

```

public class ApplicationSettings

{

public string ApplicationTitle { get; set; }

public string AdminEmail { get; set; }

public string AdminName { get; set; }

public string AdminPassword { get; set; }

public string Roles { get; set; }

}

清单 6-10.

更新后的 `ApplicationSettings` 类

```

在 `Startup` 类的 `Configure` 方法中解析 `IIdentitySeed` 的依赖关系，如清单 6-11 所示。

```

// 添加应用程序服务。

services.AddTransient();

services.AddTransient();

services.AddSingleton();

清单 6-11.

在 `Startup` 类中解析 `IIdentitySeed` 依赖关系

```

注意

有关 ASP.NET Core 应用程序中依赖注入的更多信息，请参阅第 2 章中的“在 ASP.NET Core 应用程序中使用依赖注入”。

最后，在 `Configure` 方法中调用 `IIdentitySeed` 的 `Seed` 方法，如清单 6-12 所示。我们将 `IIdentitySeed` 作为参数传递给 `Configure` 方法，并调用 `Seed` 方法。

```

public async void Configure(IApplicationBuilder app,

IHostingEnvironment env,

ILoggerFactory loggerFactory,

IIdentitySeed storageSeed)

{

loggerFactory.AddConsole(Configuration.GetSection("Logging"));

loggerFactory.AddDebug();

if (env.IsDevelopment())

{

app.UseDeveloperExceptionPage();

app.UseDatabaseErrorPage();

app.UseBrowserLink();

}

else

{

app.UseExceptionHandler("/Home/Error");

}

app.UseSession();

app.UseStaticFiles();

app.UseIdentity();

app.UseMvc(routes =>

{

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}/{id?}");

});

await storageSeed.Seed(app.ApplicationServices.GetService>(),

app.ApplicationServices.GetService>(),

app.ApplicationServices.GetService>());

}

清单 6-12.

调用 `IIdentitySeed` 的 `Seed` 方法

```

注意

`IApplicationBuilder.ApplicationServices` 是服务容器，它将保存应用程序范围内的所有服务。通过使用其 `GetService<T>` 方法，我们可以根据类型从服务容器中检索特定服务。

运行应用程序。您应该会看到，角色和管理员已按照 `appsettings.json` 文件中的指定在 Azure 存储模拟器中创建。应创建以下三个表：

![A448765_1_En_6_Fig4_HTML.jpg](img/A448765_1_En_6_Fig4_HTML.jpg)

图 6-4.

`ASCAspNetIndex` Azure 表

![A448765_1_En_6_Fig3_HTML.jpg](img/A448765_1_En_6_Fig3_HTML.jpg)

图 6-3.

`ASCAspNetUsers` Azure 表

![A448765_1_En_6_Fig2_HTML.jpg](img/A448765_1_En_6_Fig2_HTML.jpg)

图 6-2.

`ASCAspNetRoles` Azure 表

*   `ASCAspNetRoles`：存储所有角色。图 6-2 显示了 Visual Studio 的 Cloud Explorer 中的此表。
*   `ASCAspNetUsers`：存储所有用户及其声明和角色关联。图 6-3 显示了 Visual Studio 的 Cloud Explorer 中的此表。
*   `ASCAspNetIndex`：此表由 `Identityazuretable` 内部用于查询用户。当用户 ID 未知时，首先通过用户的电子邮件（`UserStore.FindByEmailAsync` 方法）或外部登录信息（`UserStore.FindAsync` 方法）查询 `AspNetIndex` 表以获取用户 ID。然后通过用户 ID 查询即可完成用户信息的获取。参见图 6-4。

## 创建登录和注销屏幕

现在系统中已创建了管理员，他应该能够登录系统并执行其活动。在本节中，我们将创建用于登录和注销功能的页面。但在创建登录页面之前，我们需要将控制器分为安全控制器和匿名控制器。在 `Controllers` 文件夹中创建两个控制器：`BaseController` 和 `AnonymousController`。使用 `Authorize` 特性装饰 `BaseController`，如代码清单 6-13 所示，以便此控制器内部或任何继承自 `BaseController` 的控制器中的任何操作都完全安全。`AnonymousController` 将不具有 `Authorize` 特性，如代码清单 6-14 所示。拥有这些控制器将有助于我们在未来的开发中跨页面共享通用功能。

```

BaseController:


using Microsoft.AspNetCore.Authorization;

using Microsoft.AspNetCore.Mvc;

namespace ASC.Web.Controllers

{

[Authorize]

public class BaseController : Controller

{

}

}

代码清单 6-13.

`BaseController`

```

```

`AnonymousController`:

using Microsoft.AspNetCore.Authorization;

using Microsoft.AspNetCore.Mvc;

namespace ASC.Web.Controllers

{

public class AnonymousController : Controller

{

}

}

代码清单 6-14.

`AnonymousController`

```

我们将让 `HomeController` 继承自 `AnonymousController`，因为我们不希望这些页面中的任何一个受到安全保护。创建一个名为 `DashboardController` 的新控制器，它继承自 `BaseController`。将 `Dashboard` 操作移至 `DashboardController`，如代码清单 6-15 所示。

```

using Microsoft.AspNetCore.Mvc;

using Microsoft.Extensions.Options;

using ASC.Web.Configuration;

namespace ASC.Web.Controllers

{

public class DashboardController : BaseController

{

private IOptions _settings;

public DashboardController(IOptions settings)

{

_settings = settings;

}

public IActionResult Dashboard()

{

return View();

}

}

}

代码清单 6-15.

`DashboardController`

```

因为我们将 `Dashboard` 操作移到了仪表板控制器，所以我们必须将 `Dashboard.cshtml` 移动到 `Views` 下的 `Dashboard` 文件夹。在 `Views` 文件夹下创建一个名为 `Dashboard` 的新文件夹，然后移动 `Dashboard.cshtml`。

`HomeController` 如代码清单 6-16 所示。

```

using Microsoft.AspNetCore.Mvc;

using Microsoft.Extensions.Options;

using ASC.Web.Configuration;

using ASC.Utilities;

namespace ASC.Web.Controllers

{

public class HomeController : AnonymousController

{

private IOptions _settings;

public HomeController(IOptions settings)

{

_settings = settings;

}

public IActionResult Index()

{

// 设置会话测试

HttpContext.Session.SetSession("Test", _settings.Value);

// 获取会话测试

var settings = HttpContext.Session.GetSession("Test");

// 使用 IOptions

ViewBag.Title = _settings.Value.ApplicationTitle;

return View();

}

public IActionResult About()

{

ViewData["Message"] = "您的应用程序描述页面。";

return View();

}

public IActionResult Contact()

{

ViewData["Message"] = "您的联系页面。";

return View();

}

public IActionResult Error()

{

return View();

}

}

}

代码清单 6-16.

更新后的 `HomeController`

```

注意

在 `_Layout.cshtml` 和 `_SecureLayout.cshtml` 的末尾添加以下 `RenderSection` 代码，以支持 JQuery 脚本部分，从而将脚本部分传播到母版布局。

```

@section Scripts{

@RenderSection("Scripts", required: false)

}

```

现在我们将设计一个登录页面，指明哪些用户可以登录系统。当匿名用户尝试访问应用程序中的任何安全页面时，该用户将被重定向到此登录页面。默认情况下，`AccountController` 自带 `LoginViewModel`、登录操作和登录视图。代码清单 `6-17` 所示的 `LoginViewModel` 用于将用户输入的用户名和密码发布到 POST 操作。

```

public class LoginViewModel

{

[Required]

[EmailAddress]

public string Email { get; set; }

[Required]

[DataType(DataType.Password)]

public string Password { get; set; }

[Display(Name = "记住我？")]

public bool RememberMe { get; set; }

}

代码清单 6-17.

`LoginViewModel`

```

登录视图的 GET 操作如代码清单 6-18 所示；这将注销用户（如果用户已登录）并返回登录视图。

```

[HttpGet]

[AllowAnonymous]

public async Task Login(string returnUrl = null)

{

// 清除现有的外部 cookie 以确保干净的登录过程

await HttpContext.Authentication.SignOutAsync(_externalCookieScheme);

ViewData["ReturnUrl"] = returnUrl;

return View();

}

代码清单 6-18.

登录视图的 GET 操作

```

我们将为汽车服务中心应用程序使用相同的操作和视图，但更改页面的外观和感觉。打开 `/Views/Account` 文件夹下的 `Login.cshtml`，并按代码清单 6-19 所示更改 HTML。

我们使用了 Materialize CSS 来设计登录视图。此视图从 GET 操作获取 `LoginViewModel`，并在输入元素上使用 `asp-for` 来获得强类型视图。使用传统的 HTML `form` 标签将信息发布回 POST 操作。页面上的所有验证都通过使用 JQuery 的非侵入式验证在客户端执行。错误消息使用 ASP.NET Core 的 `asp-validation-summary` 属性显示。除了在摘要中显示验证错误消息外，验证失败的控件将以红色突出显示。

注意

登录视图中放置了一个“忘记密码”链接，以帮助用户重置密码。此“忘记密码”功能将在下一节中解释。

```

@using System.Collections.Generic

@using Microsoft.AspNetCore.Http

@using Microsoft.AspNetCore.Http.Authentication

@model LoginViewModel

@inject SignInManager SignInManager

@{

ViewData["Title"] = "登录";

}

电子邮件

密码

@Html.DisplayNameFor(m => m.RememberMe)

提交

发送

忘记密码？

代码清单 6-19.

登录视图

```

将样式添加到 `style.css`，如代码清单 6-20 所示，以支持验证样式和登录页面。这些样式将确保所有验证失败的控件都以红色突出显示。

```

.padding-left-10px{

padding-left: 10px;

}

.input-field .input-validation-error {

border-bottom: 1px solid #FF4081;

box-shadow: 0 1px 0 0 #FF4081;

}

.input-field .valid {

border-bottom: 1px solid #00E676;

box-shadow: 0 1px 0 0 #00E676;

}

.validation-summary-errors {

color: #FF4081;

}

代码清单 6-20.

扩展的 Style.css

我们还需要包含 JQuery 的 Validate 和 Unobtrusive 脚本，以在页面上执行客户端验证。确保 `_MasterLayout.cshtml` 具有 JavaScript 引用，如代码清单 6-21 所示。

代码清单 6-21.

JQuery 的 Validate 和 Unobtrusive 脚本引用

注意

为了更方便地导航到登录页面，修改 `_Layout.cshtml`，将导航栏顶部的登录链接指向登录页面：

登录

为了更方便地从应用程序的任何位置导航到主页，更新 Logo 锚点标签的 URL：

运行应用程序并导航到登录页面。页面应显示如图 6-5 所示。

![A448765_1_En_6_Fig5_HTML.jpg](img/A448765_1_En_6_Fig5_HTML.jpg)

图 6-5.

登录页面

验证错误消息将显示，如图 6-6 所示。

![A448765_1_En_6_Fig6_HTML.jpg](img/A448765_1_En_6_Fig6_HTML.jpg)

图 6-6.

登录视图中的验证错误消息

当我们创建应用程序时，`Login` 的 POST 操作也是默认提供的。我们需要进行一些修改以支持正确重定向到仪表板，如代码清单 6-22 所示。

```csharp
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public async Task Login(LoginViewModel model, string returnUrl = null)
{
    ViewData["ReturnUrl"] = returnUrl;
    if (ModelState.IsValid)
    {
        // This doesn't count login failures toward account lockout
        // To enable password failures to trigger account lockout, set lockoutOnFailure: true
        var user = await _userManager.FindByEmailAsync(model.Email);
        if(user == null)
        {
            ModelState.AddModelError(string.Empty, "Invalid login attempt.");
            return View(model);
        }
        var isActive = Boolean.Parse(user.Claims.SingleOrDefault(p => p.ClaimType == "IsActive").ClaimValue);
        if (!isActive)
        {
            ModelState.AddModelError(string.Empty, "Account has been locked.");
            return View(model);
        }
        var result = await _signInManager.PasswordSignInAsync(user.UserName, model.Password, model.RememberMe, lockoutOnFailure: false);
        if (result.Succeeded)
        {
            _logger.LogInformation(1, "User logged in.");
            if(!String.IsNullOrWhiteSpace(returnUrl))
                return RedirectToLocal(returnUrl);
            else
                return RedirectToAction("Dashboard", "Dashboard");
        }
        if (result.RequiresTwoFactor)
        {
            return RedirectToAction(nameof(SendCode), new { ReturnUrl = returnUrl, RememberMe = model.RememberMe });
        }
        if (result.IsLockedOut)
        {
            _logger.LogWarning(2, "User account locked out.");
            return View("Lockout");
        }
        else
        {
            ModelState.AddModelError(string.Empty, "Invalid login attempt.");
            return View(model);
        }
    }
}
```

清单 6-22.

登录视图的 POST 操作

POST 操作首先验证模型。然后检查系统中是否存在具有指定电子邮件的用户，并检查 `IsActive` 声明的值为 `true` 还是 `false`。在模型状态有效时，`SigninManager` 将根据 Azure 表存储验证用户传递的电子邮件和密码。验证成功后，用户将被重定向到仪表板或请求的页面。POST 操作还会检查登录用户是否需要双重身份验证；如果需要，它将重定向到一个操作，该操作将向用户发送代码并启动双重身份验证工作流。POST 操作还会验证用户帐户是否因连续提供错误身份验证信息而被锁定。如果登录因任何其他原因失败，此操作将返回“无效登录尝试”消息。

如果我们在“电子邮件”或“密码”字段中输入任何错误详细信息，将会收到一条错误消息，如图 6-7 所示。

注意

我们将为 `ApplicationUser` 类使用 `IsActive` 声明标志来检查用户是否在系统中处于活动状态。在本书后续内容中，我们将实现服务工程师的登录，管理员可以通过激活和停用服务工程师来管理他们。

“记住我”字段可用于指示登录 Cookie 在浏览器关闭后是否应保留，以便用户可以在新的浏览器窗口中返回安全页面。

![A448765_1_En_6_Fig7_HTML.jpg](img/A448765_1_En_6_Fig7_HTML.jpg)

图 6-7.

无效的登录尝试

通过正确的凭据后，用户将登录并重定向到仪表板，如图 6-8 所示。

注意

仪表板页面目前显示静态内容。在后续章节中，我们将使该屏幕根据登录用户动态加载数据。

![A448765_1_En_6_Fig8_HTML.jpg](img/A448765_1_En_6_Fig8_HTML.jpg)

图 6-8.

成功登录重定向到仪表板视图

为了实现注销功能，我们必须对 `_SecureLayout.cshtml` 进行更改。为 `Logout` 锚点标签提供一个 ID，如清单 6-23 所示。

```html
exit_to_appLogout
```

清单 6-23.

注销锚点标签

注意

所有安全操作，如注销、重置密码、忘记密码和编辑个人资料，都应该是 POST 操作。如果这些操作基于 GET 请求，任何恶意用户或网站都可以代表经过身份验证的用户发送这些请求，因此为了更高的安全性，请始终使用 POST 请求。

在 `_SecureLayout.cshtml` 中放置一个隐藏的 `form` 标签，其 `asp-controller` 指向 `Account`，`asp-action` 指向 `Logout`。我们将在点击 `Logout` 锚点标签时触发此 `form` 标签的 `submit` 事件。在 `_SecureLayout.cshtml` 中使用 JQuery 处理 `Logout` 锚点标签的点击事件，如清单 6-24 所示。

```javascript
@section Scripts{
    $(function () {
        $('#ancrLogout').click(function () {
            $('#logout_form').submit();
        });
    });
}
```

清单 6-24.

注销时的 JQuery POST 事件

`Logout` 功能的 POST 操作位于帐户控制器中，如清单 6-25 所示。它使用 `SigninManager` 并调用其 `SignOutAsync` 方法来注销并将用户重定向到主页控制器的 `Index` 操作。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Logout()
{
    await _signInManager.SignOutAsync();
    _logger.LogInformation(4, "User logged out.");
    return RedirectToAction(nameof(HomeController.Index), "Home");
}
```

清单 6-25.

注销的 POST 操作

```
注意

`Logout` 功能存在一个问题。当用户注销并单击浏览器的“后退”按钮时，将显示网页的缓存版本。即使用户无法在网页上执行任何操作，显示缓存版本仍可能影响安全性。有多种解决方案可以解决此问题——例如，设置缓存过期标头以确保浏览器使网页的缓存版本失效。我采用了不同的方法来解决此问题，即使用 JQuery 阻止用户通过单击浏览器的“后退”按钮导航到上一页。此功能适用于整个汽车服务中心应用程序。

打开 `init.js` 文件并更改代码，如清单 6-26 所示。我们将操作 `window.history` 使其始终向前导航，而不是返回到之前的页面。

```javascript
(function ($) {

$(function () {

$('.button-collapse').sideNav();

$('.parallax').parallax();

//Prevent browser back and forward buttons.

if (window.history && window.history.pushState) {

window.history.pushState('forward', '', window.location.href);

$(window).on('popstate', function (e) {

window.history.pushState('forward', '', window.location.href);

e.preventDefault();

});

}

//Prevent right-click on entire window

$(document).ready(function () {

$(window).on("contextmenu", function () {

return false;

});

});

}); // end of document ready

})(jQuery); // end of jQuery name space
```

清单 6-26.

防止在单击浏览器后退按钮时导航的 JQuery 代码

## 从 `ClaimsPrincipal` 检索用户信息

在前一节中，我们构建了身份验证所需的所有页面。在本节中，我们将从 `ClaimsPrincipal` 中检索已登录用户的信息。这些信息可以从 `HttpContext.User` 中获取，其类型为 `ClaimsPrincipal`。在用户从系统注销之前，此属性将始终可用。这种方法唯一的问题是，任何使用已登录用户信息的组件都将依赖于 `Microsoft.AspNetCore.Mvc` 包中的 `HttpContext` API。通过使用一个简单的类和一个实用方法，可以解决所有组件中这种不必要的 MVC 包引用问题。在 `ASC.Utilities` 项目中创建一个名为 `ClaimsPrincipalExtensions` 的类，如清单 6-27 所示。

```csharp
public class CurrentUser

{

public string Name { get; set; }

public string Email { get; set; }

public bool IsActive { get; set; }

public string[] Roles { get; set; }

}
```

清单 6-27.

`CurrentUser` 类

为 `ClaimsPrincipal` 创建一个扩展方法，如清单 6-28 所示。该方法读取所有声明并返回 `CurrentUser` 对象。

```csharp
public static class ClaimsPrincipalExtensions

{

public static CurrentUser GetCurrentUserDetails(this ClaimsPrincipal principal)

{

if (!principal.Claims.Any())

return null;

return new CurrentUser

{

Name = principal.Claims.Where(c => c.Type == ClaimTypes.Name).Select(c => c.Value).SingleOrDefault(),

Email = principal.Claims.Where(c => c.Type == ClaimTypes.Email).Select(c => c.Value).SingleOrDefault(),

Roles = principal.Claims.Where(c => c.Type == ClaimTypes.Role).Select(c => c.Value).ToArray(),

IsActive = Boolean.Parse(principal.Claims.Where(c => c.Type == "IsActive").Select(c => c.Value).SingleOrDefault()),

};

}

}
```

清单 6-28.

`ClaimsPrincipalExtensions` 类

我们可以在 `ASC.Web` 项目中使用此扩展，将 `ClaimsPrincipal` 转换为 `CurrentUser` 对象，从而将 `CurrentUser` 对象传递给任何需要它的方法。我们将在 `_SecureLayout.cshtml` 中使用此扩展方法来显示已登录用户的详细信息。

要在视图中访问 `HttpContext`，我们需要在 `Startup` 类的 `ConfigureServices` 方法中解析 `HttpContextAccessor` 依赖项，如清单 6-29 所示。

```csharp
services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
```

清单 6-29.

解析 `HttpContextAccessor` 依赖项

我们将 `IHttpContextAccessor` 注入到 `_SecureLayout.cshtml` 中，如清单 6-30 所示。使用 `GetCurrentUserDetails` 扩展方法来获取当前用户的详细信息。

```csharp
@using Microsoft.AspNetCore.Http

@using ASC.Utilities

@inject IHttpContextAccessor UserHttpContext

@{

Layout = "_MasterLayout";

var currentUser = UserHttpContext.HttpContext.User.GetCurrentUserDetails();

}
```

清单 6-30.

在安全布局中检索用户详细信息

更改 `_SecureLayout.cshtml` 的 HTML 以显示用户详细信息，如清单 6-31 所示。

```html
@currentUser.Name

@currentUser.Email
```

清单 6-31.

显示用户详细信息

注意

我们将显示一个通用的已登录用户头像。此功能可以扩展以显示用户照片。

运行应用程序并以管理员身份登录。将显示管理员详细信息，如图 6-9 所示。

![A448765_1_En_6_Fig9_HTML.jpg](img/A448765_1_En_6_Fig9_HTML.jpg)

图 6-9.

显示已登录的管理员用户详细信息

## 通过 MailKit 电子邮件库集成重置密码

在本节中，我们将实现“重置密码”页面，已登录用户可以通过该页面重置其密码。每当用户想要重置密码时，一封包含嵌入在链接中的唯一用户特定代码的电子邮件将发送到用户的电子邮箱。点击该链接后，用户将能够在汽车服务中心应用程序中重置密码。ASP.NET Core 的帐户控制器已经包含了实现重置密码功能所需的默认代码，我们将稍微修改该代码以满足汽车服务中心应用程序的需求。我们首先在 `_SecureLayout.cshtml` 中为已登录用户添加左侧导航栏中的“重置密码”菜单项。在“设置”菜单下添加“重置密码”链接，如清单 6-32 所示。

```
perm_data_setting 服务请求

message 服务通知

inbox 促销

设置设置

重置密码 lock_outline

exit_to_app 注销
```

清单 6-32.

左侧菜单中的重置密码链接

注意

为了演示电子邮件功能，我们将使用 Gmail 的 SMTP 服务器发送电子邮件。我创建了一个示例电子邮件地址 `autoservicectrnew@gmail`。此帐户将用于在 Gmail 的 SMTP 服务器上进行身份验证，并从应用程序发送电子邮件。我们将使用 MailKit 客户端库及其丰富的 C# API 来发送电子邮件。

要使用 Gmail 的 SMTP 服务器，我们需要在开发时允许访问安全性较低的应用。导航至 [`https://myaccount.google.com/lesssecureapps?pli=1`](https://myaccount.google.com/lesssecureapps?pli=1) 并打开“允许安全性较低的应用”选项。

![A448765_1_En_6_Fig10_HTML.jpg](img/A448765_1_En_6_Fig10_HTML.jpg)

图 6-10. 在 Google 帐户中允许安全性较低的应用

将 MailKit 安装到 `ASC.Web` 项目中，如图 6-11 所示。

![A448765_1_En_6_Fig11_HTML.jpg](img/A448765_1_En_6_Fig11_HTML.jpg)

图 6-11. 将 MailKit NuGet 包安装到 `ASC.Web` 项目

更新 `Appsettings.json` 文件以保存 SMTP 服务器和端口配置，如清单 6-33 所示。

```json
"AppSettings": {
  "ApplicationTitle": "汽车服务中心应用程序",
  "AdminEmail": "ascadmin@mailinator.com",
  "AdminName": "管理员",
  "AdminPassword": "P@ssw0rd",
  "Roles": "管理员,用户",
  "SMTPServer": "smtp.gmail.com",
  "SMTPPort": "465",
  "SMTPAccount": "autoservicenternew@gmail.com",
  "SMTPPassword": "************"
}
```

清单 6-33. `appsettings.json` 文件中的 SMTP 配置

将 SMTP 配置属性添加到 `ApplicationSettings` 类中，如清单 6-34 所示，以便 SMTP 配置也可以像其他配置设置一样通过站点使用。

```csharp
public class ApplicationSettings
{
    public string ApplicationTitle { get; set; }
    public string AdminEmail { get; set; }
    public string AdminName { get; set; }
    public string AdminPassword { get; set; }
    public string Roles { get; set; }
    public string SMTPServer { get; set; }
    public int SMTPPort { get; set; }
    public string SMTPAccount { get; set; }
    public string SMTPPassword { get; set; }
}
```

清单 6-34. 更新后的 `ApplicationSettings` 类（包含 SMTP 配置）

ASP.NET Core 应用程序默认附带一个用于发送 Identity 操作电子邮件和文本的模板。`AuthMessageSender` 是位于 `ASC.Web` 项目下 `Service` 文件夹中的类。清单 6-35 显示了默认代码。

```csharp
public class AuthMessageSender : IEmailSender, ISmsSender
{
    public Task SendEmailAsync(string email, string subject, string message)
    {
        // 在此处插入你的电子邮件服务以发送电子邮件。
        return Task.FromResult(0);
    }

    public Task SendSmsAsync(string number, string message)
    {
        // 在此处插入你的短信服务以发送短信。
        return Task.FromResult(0);
    }
}
```

清单 6-35. `AuthMessageSender` 类

我们将修改 `SendEmailAsync` 方法，以使用 Gmail 的 SMTP 服务器发送电子邮件。清单 6-36 显示了更新后的代码。`SendEmailAsync` 方法首先使用已登录用户的电子邮件创建一个 `MimeMessage`。通过 MailKit 的 `SmtpClient`，打开一个到指定 SMTP 服务器的连接，并使用 `appsettings` 配置中提供的电子邮件和密码进行身份验证。`SmtpClient` 发送消息，然后断开与 SMTP 服务器的连接。

```csharp
using ASC.Web.Configuration;
using MailKit.Net.Smtp;
using Microsoft.Extensions.Options;
using MimeKit;
using System.Threading.Tasks;

namespace ASC.Web.Services
{
    public class AuthMessageSender : IEmailSender, ISmsSender
    {
        private IOptions<ApplicationSettings> _settings;

        public AuthMessageSender(IOptions<ApplicationSettings> settings)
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

        public Task SendSmsAsync(string number, string message)
        {
            // 在此处插入你的短信服务以发送短信。
            return Task.FromResult(0);
        }
    }
}
```

清单 6-36. 使用 MailKit API 更新后的 `AuthMessageSender` 类

现在，我们将修改账户控制器的 `ResetPassword` 操作，该操作将调用 `AuthMessageSender` 的 `SendEmailAsync` 方法，并向用户发送一封包含重置密码链接的电子邮件，如清单 6-37 所示。重置密码操作将根据 `HttpContext.User` 中的电子邮件查找已登录用户，并生成一个唯一代码作为密码重置令牌。该令牌被附加到由账户控制器和重置密码操作生成的 URL 上。最后，向用户发送一封电子邮件，并向用户显示一个确认视图。

```csharp
[HttpPost]
[AllowAnonymous]
public async Task InitiateResetPassword()
{
    // 查找用户
    var userEmail = HttpContext.User.GetCurrentUserDetails().Email;
    var user = await _userManager.FindByEmailAsync(userEmail);

    // 生成用户代码
    var code = await _userManager.GeneratePasswordResetTokenAsync(user);
```

var `callbackUrl` = `Url.Action(nameof(ResetPassword), "Account", new { userId = user.Id, code = code }, protocol: HttpContext.Request.Scheme)`;

// 发送电子邮件

await `_emailSender.SendEmailAsync(userEmail, "重置密码", $"请点击此处链接重置密码：link")`;

return View("ResetPasswordEmailConfirmation");

}

清单 6-37.

`InitiateResetPassword` 操作

重置密码操作由左侧导航菜单中的“重置密码”锚点点击触发。由于这是一个 POST 操作，我们需要在 `_SecureLayout.cshtml` 中包含一个隐藏表单，如清单 6-38 所示。该表单通过 JQuery 点击事件（类似于注销事件）提交到账户控制器。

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
    });
}
```

清单 6-38.

重置密码链接的 JQuery 事件

重置密码确认视图是一个简单的视图，显示清单 6-39 所示的消息。

注意

添加以下样式，这些样式被某些重置密码视图使用：

```
.margin-top-50px{
    margin-top: 50px;
}
.margin-bottom-50px{
    margin-bottom: 50px;
}
```

![A448765_1_En_6_Fig12_HTML.jpg](img/A448765_1_En_6_Fig12_HTML.jpg)

图 6-12.

重置密码确认页面

```
@{
    ViewData["Title"] = "重置密码确认";
    Layout = "_Layout";
}
请检查您的电子邮件以重置密码。
```

清单 6-39.

重置密码确认视图

执行上述操作后，用户会收到一封电子邮件，并点击邮件中包含的唯一 URL（见图 6-13）。

![A448765_1_En_6_Fig13_HTML.jpg](img/A448765_1_En_6_Fig13_HTML.jpg)

图 6-13.

用户收到的关于重置密码操作的电子邮件

用户将被重定向到账户控制器的重置密码操作，该操作将呈现一个视图，用户可以通过该视图更改密码。重置密码操作如清单 6-40 所示。

```
[HttpGet]
[AllowAnonymous]
public IActionResult ResetPassword(string code = null)
{
    return code == null ? View("Error") : View();
}
```

清单 6-40.

`ResetPassword` 操作

为了收集电子邮件和新密码，我们在 `AccountViewModels` 文件夹中定义了 `ResetPasswordViewModel`，如清单 6-41 所示。

```
public class ResetPasswordViewModel
{
    [Required]
    [EmailAddress]
    public string Email { get; set; }

    [Required]
    [StringLength(100, ErrorMessage = "{0} 的长度必须至少为 {2} 个字符，最多为 {1} 个字符。", MinimumLength = 6)]
    [DataType(DataType.Password)]
    public string Password { get; set; }

    [DataType(DataType.Password)]
    [Display(Name = "确认密码")]
    [Compare("Password", ErrorMessage = "密码和确认密码不匹配。")]
    public string ConfirmPassword { get; set; }

    public string Code { get; set; }
}
```

清单 6-41.

`ResetPasswordViewModel` 类

重置密码视图 `cshtml` 如清单 6-42 所示。重置密码视图收集用户的电子邮件和新密码信息，并将信息 POST 到账户控制器的重置密码 POST 操作。

在执行时，此视图如图 6-14 所示。

![A448765_1_En_6_Fig14_HTML.jpg](img/A448765_1_En_6_Fig14_HTML.jpg)

图 6-14.

重置密码视图

```
@model ResetPasswordViewModel
@{
    ViewData["Title"] = "重置密码";
    Layout = "_Layout";
}
电子邮件
密码
确认密码
提交
重置
忘记密码了？
```

清单 6-42.

重置密码视图

重置密码视图中的验证消息显示如图 6-15 所示。

![A448765_1_En_6_Fig15_HTML.jpg](img/A448765_1_En_6_Fig15_HTML.jpg)

图 6-15.

重置密码视图中的验证消息

`ResetPassword` 的 `POST` 操作如清单 6-43 所示。在此操作中，我们首先根据表单中提供的电子邮件地址查询用户。如果找到用户，我们将通过调用 `UserManager` 的 `ResetPasswordAsync` 方法来重置密码。密码重置后，我们将强制注销并将用户重定向到重置密码确认操作。

```
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public async Task ResetPassword(ResetPasswordViewModel model)
{
    if (!ModelState.IsValid)
    {
        return View(model);
    }

    var user = await _userManager.FindByEmailAsync(model.Email);
    if (user == null)
    {
        // 不要泄露用户不存在的信息
        return RedirectToAction(nameof(AccountController.ResetPasswordConfirmation), "Account");
    }

    var result = await _userManager.ResetPasswordAsync(user, model.Code, model.Password);
    if (result.Succeeded)
    {
        if(HttpContext.User.Identity.IsAuthenticated)
            await _signInManager.SignOutAsync();
        return RedirectToAction(nameof(AccountController.ResetPasswordConfirmation), "Account");
    }

    AddErrors(result);
    return View();
}
```

代码清单 6-43.

重置密码的 POST 操作

注意

在成功输入密码后强制注销用户，可确保旧密码的所有痕迹被清除。

重置密码确认操作如代码清单 6-44 所示。

```
[HttpGet]
[AllowAnonymous]
public IActionResult ResetPasswordConfirmation()
{
    return View();
}
```

代码清单 6-44.

重置密码确认操作

重置密码确认视图如代码清单 6-45 所示；该视图将向用户呈现“登录”链接。点击该链接后，用户将被重定向到登录页面，并可以使用新密码登录系统，如图 6-16 所示。

![A448765_1_En_6_Fig16_HTML.jpg](img/A448765_1_En_6_Fig16_HTML.jpg)

图 6-16.

重置密码确认视图

```
@{
    ViewData["Title"] = "重置密码确认";
}
您的密码已重置。请点击此处登录。
```

代码清单 6-45.

重置密码确认视图

```
注意

账户控制器的所有重置密码操作方法均设为匿名端点，以实现代码复用，从而支持“忘记密码”等其他功能。

## 开发“忘记密码”选项

在本节中，我们将为汽车服务中心应用程序开发“忘记密码”功能。我们将复用大部分重置密码功能的代码和工件。“忘记密码”页面与“重置密码”页面的主要区别在于：重置密码供已认证用户使用，而忘记密码则供拥有账户但忘记密码的用户使用。我们已在登录页面放置了“忘记密码”链接；该链接指向账户控制器的 `ForgotPassword` 操作。`ForgotPassword` 操作如代码清单 6-46 所示。

```csharp
[HttpGet]
[AllowAnonymous]
public IActionResult ForgotPassword()
{
    return View();
}
```

代码清单 6-46. `ForgotPassword` 操作

注意

与 `ResetPassword` 操作相比，`ForgotPassword` 操作是一个 `GET` 调用，因为“忘记密码”功能对所有匿名用户开放。

“忘记密码”的 `cshtml` 文件如代码清单 6-47 所示。它将收集用户的电子邮件地址，并通过 POST 操作将该信息发送到账户控制器的“忘记密码”POST 操作。

![A448765_1_En_6_Fig17_HTML.jpg](img/A448765_1_En_6_Fig17_HTML.jpg)

图 6-17. 忘记密码视图

```html
@model ForgotPasswordViewModel
@{
    ViewData["Title"] = "忘记密码？";
}
电子邮件
重置
发送
```

代码清单 6-47. 忘记密码视图

“忘记密码”的 POST 操作首先验证系统中是否存在与该电子邮件地址关联的用户，然后检查该电子邮件是否已通过用户验证。如果所有验证均通过，将向用户发送一封包含唯一用户特定链接的电子邮件，并显示电子邮件确认视图。“忘记密码”的 POST 操作如代码清单 6-48 所示。

```csharp
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public async Task ForgotPassword(ForgotPasswordViewModel model)
{
    if (ModelState.IsValid)
    {
        var user = await _userManager.FindByEmailAsync(model.Email);
        if (user == null || !(await _userManager.IsEmailConfirmedAsync(user)))
        {
            // 不要泄露用户不存在或未确认的信息
            return View("ResetPasswordEmailConfirmation");
        }

        // 发送包含此链接的电子邮件
        var code = await _userManager.GeneratePasswordResetTokenAsync(user);
        var callbackUrl = Url.Action(nameof(ResetPassword), "Account", new { userId = user.Id, code = code }, protocol: HttpContext.Request.Scheme);
        await _emailSender.SendEmailAsync(model.Email, "重置密码",
            $"请点击此链接重置密码：link");
        return View("ResetPasswordEmailConfirmation");
    }

    // 如果执行到这里，说明出现错误，重新显示表单
    return View(model);
}
```

代码清单 6-48. 忘记密码的 POST 操作

从此刻起，用户应遵循与重置密码完全相同的步骤。用户应点击电子邮件中的“重置密码”链接，该链接将提示用户输入电子邮件和新密码。提交新密码后，系统将提示用户使用该新密码登录系统。

注意

请参考本章前面“通过 MailKit 电子邮件库集成重置密码”部分中详述的步骤。

## 创建和管理服务工程师

汽车服务中心雇佣了具有不同能力的服务工程师，来对客户的汽车进行维护和修理。之前，我们设置了一个管理员用户，可以将其视为所有其他角色的超级用户。在本节中，我们将扩展管理员的能力，在工程师角色下设置服务工程师。简而言之，本节的功能需求如下：

1.  管理员在工程师角色下设置一个带有密码的服务工程师。
2.  服务工程师将通过电子邮件收到一个密码。
3.  服务工程师登录系统并更改其密码，然后继续其日常活动。
4.  对于不再与汽车服务中心关联的服务工程师，管理员可以将其标记为“非活跃”。

我们首先将工程师角色添加到系统中，并添加一个测试用的服务工程师账户，该账户将与工程师角色关联。为了在系统上设置工程师角色，我们将在 `appsettings.json` 文件中追加现有角色的配置设置，如代码清单 6-49 所示。我们还将在此 `appsettings.json` 文件中设置服务工程师测试账户的默认凭据。

```json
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
    "SMTPPassword": "********"
}
```

代码清单 6-49. `appsettings.json` 文件中的服务工程师测试账户配置

注意

服务工程师测试账户纯粹是为测试目的而创建的。此账户没有任何业务或技术相关性。

更新 `ApplicationSettings` 类以包含新的配置设置，如代码清单 6-50 所示。

```csharp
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
}
```

代码清单 6-50. 更新后的 `ApplicationSettings` 类，包含服务工程师测试账户属性

为了在 C# 编程层面支持不同的角色，我们将向系统添加一个 `Roles` 枚举。在 `ASC.Models` 项目的 `BaseTypes` 文件夹中创建一个 `Constants` 类文件。`Roles` 枚举如代码清单 6-51 所示。

```csharp
namespace ASC.Models.BaseTypes
{
    public static class Constants
    {
    }

    public enum Roles
    {
        Admin, Engineer, User
    }
}
```

代码清单 6-51. `Roles` 枚举
```

```
注意

拥有一个`Constants`类总是有助于应用程序开发，可以将常用的字符串和其他设置集中管理。开发人员应该意识到，所有与环境相关的设置都应放入`appsettings.json`，而与C#代码相关的任何设置都应放入`Constants`类。

将`ASC.Models`项目引用添加到`ASC.Web`项目。

现在，我们将扩展`IdentitySeed`类以支持新的工程师角色和服务工程师测试账户。由于我们已经遍历所有逗号分隔的角色并将它们逐一插入到存储中，因此无需额外的代码或修改来设置工程师角色。

代码清单6-52中高亮显示的代码描述了如何设置服务工程师账户。与配置管理员账户类似，我们首先验证是否存在具有指定电子邮件的用户；如果该用户不存在，则创建该用户并将电子邮件声明与该用户关联。最后，我们将该账户与工程师角色关联。

```csharp
public class IdentitySeed : IIdentitySeed
{
    public async Task Seed(UserManager userManager, RoleManager roleManager, IOptions options)
    {
        // 获取所有逗号分隔的角色
        var roles = options.Value.Roles.Split(new char[] { ',' });

        // 如果角色不存在则创建
        foreach (var role in roles)
        {
            if (!await roleManager.RoleExistsAsync(role))
            {
                IdentityRole storageRole = new IdentityRole
                {
                    Name = role
                };
                IdentityResult roleResult = await roleManager.CreateAsync(storageRole);
            }
        }

        // 如果管理员不存在则创建
        var admin = await userManager.FindByEmailAsync(options.Value.AdminEmail);
        if (admin == null)
        {
            ApplicationUser user = new ApplicationUser
            {
                UserName = options.Value.AdminName,
                Email = options.Value.AdminEmail,
                EmailConfirmed = true,
                LockoutEnabled = false
            };
            IdentityResult result = await userManager.CreateAsync(user, options.Value.AdminPassword);
            await userManager.AddClaimAsync(user, new System.Security.Claims.Claim("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress", options.Value.AdminEmail));
            await userManager.AddClaimAsync(user, new System.Security.Claims.Claim("IsActive", "True"));

            // 将管理员添加到 Admin 角色
            if (result.Succeeded)
            {
                await userManager.AddToRoleAsync(user, Roles.Admin.ToString());
            }
        }

        // 如果服务工程师不存在则创建
        var engineer = await userManager.FindByEmailAsync(options.Value.EngineerEmail);
        if (engineer == null)
        {
            ApplicationUser user = new ApplicationUser
            {
                UserName = options.Value.EngineerName,
                Email = options.Value.EngineerEmail,
                EmailConfirmed = true,
                LockoutEnabled = false
            };
            IdentityResult result = await userManager.CreateAsync(user, options.Value.EngineerPassword);
            await userManager.AddClaimAsync(user, new System.Security.Claims.Claim("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress", options.Value.EngineerEmail));
            await userManager.AddClaimAsync(user, new System.Security.Claims.Claim("IsActive", "True"));

            // 将服务工程师添加到 Engineer 角色
            if (result.Succeeded)
            {
                await userManager.AddToRoleAsync(user, Roles.Engineer.ToString());
            }
        }
    }
}
```

代码清单6-52. 更新后的`IdentitySeed`类，用于配置服务工程师测试账户

注意

要测试上述更改，我们需要清除之前创建的Azure开发存储表。

运行应用程序。您应该会看到设置好的用户，如图6-18所示。

![A448765_1_En_6_Fig18_HTML.jpg](img/A448765_1_En_6_Fig18_HTML.jpg)

图6-18. ASCAspNetUsers Azure表中的用户记录

接下来，我们快速检查一下应用程序中新创建的服务工程师登录。如图6-19所示，服务工程师用户将看到仪表板视图。

![A448765_1_En_6_Fig19_HTML.jpg](img/A448765_1_En_6_Fig19_HTML.jpg)

图6-19. 服务工程师仪表板视图

注意

到目前为止，设置服务工程师的过程仅在应用程序首次设置时有用。但在现实中，员工会离职，新员工会加入，因此我们仍然需要创建一个前端用户界面来设置和管理服务工程师。此功能应仅对管理员用户可用。

作为下一步，我们将为Admin添加新功能，使其能够通过前端用户界面（而非后端）来管理和设置服务工程师。修改`_SecureLayout.cshtml`以添加“服务工程师”菜单项，如代码清单6-53所示。该菜单项会将用户导航至账户控制器的`ServiceEngineers`操作，我们将在下一步中创建该操作。

```
User Administrationsupervisor_account
Customersaccount_box
Deactivate Customerremove_circle
Service Engineersperson_add
```

代码清单6-53. 左侧导航中的“服务工程师”菜单项

“服务工程师”视图应为Admin提供以下功能：

1.  列出系统中的所有服务工程师。
2.  添加新的服务工程师。
3.  编辑现有的服务工程师。

为支持这些功能，我们需要创建一个视图模型，该模型应包含一个服务工程师列表，以及一个用于添加/更新现有服务工程师的模型。我们将首先在`AccountViewModels`文件夹下创建`ServiceEngineerRegistrationViewModel`类，该类将支持添加或更新现有服务工程师，如代码清单6-54所示。`ServiceEngineerRegistrationViewModel`将继承自现有的`RegisterViewModel`，以便重用Email、Password和Confirm Password属性。

```csharp
namespace ASC.Web.Models.AccountViewModels
{
    public class ServiceEngineerRegistrationViewModel : RegisterViewModel
    {
        public string UserName { get; set; }
        public bool IsEdit { get; set; }
        public bool IsActive { get; set; }
    }
}
```

代码清单6-54. `ServiceEngineerRegistrationViewModel`类

现在，我们将在 `AccountViewModels` 文件夹下创建 `ServiceEngineerViewModel`，如代码清单 6-55 所示，该类将包装一个服务工程师列表以及 `ServiceEngineerRegistrationViewModel`。

```csharp
namespace ASC.Web.Models.AccountViewModels
{
    public class ServiceEngineerViewModel
    {
        public List<ServiceEngineer> ServiceEngineers { get; set; }
        public ServiceEngineerRegistrationViewModel Registration { get; set; }
    }
}
```

代码清单 6-55. `ServiceEngineerViewModel` 类

现在视图模型已准备就绪，我们将在账户控制器中添加 `ServiceEngineers` 操作，如代码清单 6-56 所示。我们根据工程师角色获取所有用户，并返回视图。

```csharp
[HttpGet]
public async Task<IActionResult> ServiceEngineers()
{
    var serviceEngineers = await _userManager.GetUsersInRoleAsync(Roles.Engineer.ToString());
    // 将所有服务工程师保存在会话中
    HttpContext.Session.SetSession("ServiceEngineers", serviceEngineers);
    return View(new ServiceEngineerViewModel
    {
        ServiceEngineers = serviceEngineers == null ? null : serviceEngineers.ToList(),
        Registration = new ServiceEngineerRegistrationViewModel() { IsEdit = false }
    });
}
```

代码清单 6-56. 服务工程师的 GET 操作

我们将视图构建为两个部分。顶部部分将显示服务工程师列表，每个工程师旁边都有一个“编辑”选项。底部部分是详细信息部分，显示处于编辑模式的服务工程师的详细信息。详细信息部分也可用于创建新的服务工程师。

我们将使用一个名为 DataTables 的 JQuery 插件，该插件在列表格式显示内容方面非常灵活，并且默认带有高级交互控件，如分页、排序和过滤，适用于任何 HTML 表格。

> **注意**
> 有关 JQuery DataTables 插件的更多详细信息，请访问 [`https://datatables.net/`](https://datatables.net/)。

要开始使用 DataTables，我们需要在解决方案中引用其 JQuery 和 CSS 文件。我们将从 DataTables 的内容分发网络添加这些脚本，如代码清单 6-57 所示。

```html
@using Microsoft.Extensions.Options;
@using ASC.Web.Configuration;
@inject IOptions<SmtpSettings> _configurationSettings
@_configurationSettings.Value.ApplicationTitle
@RenderBody()
@RenderSection("Scripts", required: false)
```

代码清单 6-57. JQuery DataTables 脚本和 CSS 引用

创建“服务工程师”视图，如代码清单 6-58 所示。定义了一个 HTML 表格，所有服务工程师都被迭代并渲染到该表格中。默认情况下，我们将在表格中显示 `Email`、`Username`、`IsActive` 和 `Edit` 操作列。如果没有可用的服务工程师，则不显示表格，而是渲染一条“无可用记录”的消息。视图的详细信息部分包含一个 `form` 标签，其中包含电子邮件、密码、活动标志等必需元素。默认情况下，我们不会为 Admin 提供更改用户电子邮件的选项。我们还在表单中维护隐藏字段，以标识操作类型和电子邮件等信息。

该视图还包含 JQuery 代码，主要用于通过初始化页面大小和长度选项来配置 DataTables。我们还为 DataTables 设置了所需的样式。在 JQuery 代码中，我们默认隐藏 `IsActive` 列，因为我们不会为 `IsActive` 列显示布尔标志；而是显示绿色勾号或红色叉号。

我们还将处理 JQuery 中的重置按钮功能，通过该功能，用户的更改将被丢弃。最后，处理编辑点击事件，在该事件中，我们将使用处于编辑模式的服务工程师的信息填充详细信息部分。JQuery 代码还用于在点击提交按钮时填充电子邮件隐藏字段（该字段在用户界面上默认是禁用的）。

```html
@model ServiceEngineerViewModel
@{
    Layout = "_SecureLayout";
}
用户
@if (Model.ServiceEngineers != null)
{
    @* 显示服务工程师列表 *@
    <table id="tblServiceEngineers" class="table table-striped table-hover">
        <thead>
            <tr>
                <th>电子邮件</th>
                <th>姓名</th>
                <th>是否活跃</th>
                <th>是否活跃</th>
                <th>编辑用户</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var user in Model.ServiceEngineers)
            {
                <tr>
                    <td>@user.Email</td>
                    <td>@user.UserName</td>
                    <td>@(Boolean.Parse(user.Claims.SingleOrDefault(p => p.ClaimType == "IsActive").ClaimValue))</td>
                    <td><img src="@(Boolean.Parse(user.Claims.SingleOrDefault(p => p.ClaimType == "IsActive").ClaimValue) ? "/images/green_tick.png" : "/images/red_cross.png")" /></td>
                    <td><a class="edit" href="#"><i class="material-icons">mode_edit</i></a></td>
                </tr>
            }
        </tbody>
    </table>
}
else
{
    @* 如果没有记录，则显示无记录消息 *@
    <div class="card-panel">
        <h5>没有服务工程师！！！</h5>
        <p>系统中未找到服务工程师，请向系统添加服务工程师。</p>
    </div>
}
@* 详细信息部分 *@
<div class="card-panel">
    <h5>服务工程师详情</h5>
    <form id="fromUser" asp-action="ServiceEngineers" method="post">
        <div class="row">
            <div class="input-field col s6">
                <input id="Input_Registration_Email" asp-for="Registration.Email" class="validate" />
                <label asp-for="Registration.Email">电子邮件</label>
            </div>
            <div class="input-field col s6">
                <input asp-for="Registration.UserName" class="validate" />
                <label asp-for="Registration.UserName">用户名</label>
            </div>
        </div>
        <div class="row">
            <div class="input-field col s6">
                <input asp-for="Registration.Password" class="validate" />
                <label asp-for="Registration.Password">密码</label>
            </div>
            <div class="input-field col s6">
                <input asp-for="Registration.ConfirmPassword" class="validate" />
                <label asp-for="Registration.ConfirmPassword">确认密码</label>
            </div>
        </div>
        <div class="row">
            <div class="input-field col s6">
                <div class="switch">
                    <label>
                        是否活跃
                        <input asp-for="Registration.IsActive" type="checkbox" />
                        <span class="lever"></span>
                    </label>
                </div>
            </div>
        </div>
        <input type="hidden" asp-for="Registration.IsEdit" />
        <input type="hidden" asp-for="Registration.Email" id="Registration_Email_Hidden" />
        <div class="row">
            <div class="input-field col s6">
                <button type="submit" class="btn waves-effect waves-light btnSubmit">创建</button>
                <button type="button" class="btn waves-effect waves-light reset">重置</button>
            </div>
        </div>
    </form>
</div>

@section Scripts{
<script>
    $(document).ready(function () {
        // 初始化 DataTable 以显示工程师列表
        var table = $('#tblServiceEngineers').DataTable({
            'pageLength': 3,
            // 每页显示的记录数
            'lengthMenu': [[3, 5, 10, -1], [3, 5, 10, '全部']]
        });

        // 设置 DataTable 样式及下拉菜单中显示的记录数
        $('#tblServiceEngineers').css("width", "100%");
        $('select[name="tblServiceEngineers_length"]').material_select();

        // 获取列 API 对象
        var isActiveColumn = table.column(2);
        isActiveColumn.visible(false);

        // 处理重置功能
        $(document).on("click", ".reset", function () {
            $('#fromUser')[0].reset();
            $('#Input_Registration_Email').removeAttr('disabled');
            $('.btnSubmit').text('创建');
            $('#Registration_IsEdit').val('False');
        });

        // 在服务器端模型验证失败时需要禁用电子邮件字段
        if ($('#Registration_IsEdit').val() === 'True') {
            $('#Input_Registration_Email').attr('disabled', 'disabled');
        }

        // 点击编辑图标时，用服务工程师的详细信息填充详情区域
        $(document).on('click', '.edit', function () {
            var user = $('#tblServiceEngineers').DataTable().row($(this).parents('tr')).data();
            $('#Registration_IsEdit').val('True');
            $('#Input_Registration_Email').val(user[0]);
            $('#Input_Registration_Email').attr('disabled', 'disabled');
            $('#Registration_UserName').val(user[1]);
            $('#Registration_UserName').addClass('valid');
        });
    });
</script>
}
```


清单 6-58. 包含 JQuery 代码的服务工程师视图

```javascript
$('#Registration_IsActive').prop('checked', user[2] === 'True' ? true : false);

$('.btnSubmit').text('保存');

Materialize.updateTextFields();

});

// 将隐藏的电子邮件字段设置为 UI 字段的正确值

// 这是必需的

$(document).on('click', '.btnSubmit', function () {

$('#Registration_Email').val($('#Input_Registration_Email').val());

Materialize.updateTextFields();

});

});

}
```

清单 6-59 中的样式已添加到 `style.css` 中，以支持服务工程师视图。

清单 6-59. 扩展的 Style.css

```css
.padding-bottom-15px{

padding-bottom : 15px !important;

}

.cursor-hand{

cursor: pointer

}
```

**注意**

将以下图片添加到 `wwwroot` 下的 `images` 文件夹中，以显示活跃和非活跃的服务工程师：

![A448765_1_En_6_Figa_HTML.jpg](img/A448765_1_En_6_Figa_HTML.jpg) ![A448765_1_En_6_Figb_HTML.jpg](img/A448765_1_En_6_Figb_HTML.jpg)

服务工程师的 POST 操作如清单 6-60 所示。它接受整个 `ServiceEngineerViewModel` 作为输入参数，但主要使用模型中的 `ServiceEngineerRegistrationViewModel` 来编辑或创建新的服务工程师。POST 操作非常简单；它首先检查模型验证。如果存在模型验证错误，POST 操作将返回相同的服务工程师视图，并附带所有验证错误消息。

如果没有验证错误，并且 `IsEdit` 标志为 `true`，则首先使用给定的用户名更新服务工程师。`IsActive` 状态会更新为 Azure 存储中用户的 `IsActive` 声明。

**注意**

`IsActive` 声明用于切换用户激活状态。在登录过程中，将检查此声明以确保尝试登录的用户是活跃用户。与此检查一起，登录时还会进行 `IsLockedOut` 检查，以防止账户被锁定的用户登录。

如果 `IsEdit` 标志为 `false`，则使用给定的详细信息和密码创建新用户，并将其添加到工程师角色。新用户的 `IsActive` 声明设置为管理员在用户界面上选择的值。

最后，向用户发送一封电子邮件，其中包含用于创建/修改账户的电子邮件和密码详细信息。

```csharp
[HttpPost]

[ValidateAntiForgeryToken]

public async Task ServiceEngineers(ServiceEngineerViewModel serviceEngineer)

{

serviceEngineer.ServiceEngineers = HttpContext.Session.GetSession>("ServiceEngineers");

if (!ModelState.IsValid)

{

return View(serviceEngineer);

}

if (serviceEngineer.Registration.IsEdit)

{

// 更新用户

var user = await _userManager.FindByEmailAsync(serviceEngineer.Registration.Email);

user.UserName = serviceEngineer.Registration.UserName;

IdentityResult result = await _userManager.UpdateAsync(user);

if (!result.Succeeded)

{

result.Errors.ToList().ForEach(p => ModelState.AddModelError("", p.Description));

return View(serviceEngineer);

}

// 更新密码

var token = await _userManager.GeneratePasswordResetTokenAsync(user);

IdentityResult passwordResult = await _userManager.ResetPasswordAsync(user, token, serviceEngineer.Registration.Password);

if (!passwordResult.Succeeded)

{

passwordResult.Errors.ToList().ForEach(p => ModelState.AddModelError("", p.Description));

return View(serviceEngineer);

}

// 更新声明

user = await _userManager.FindByEmailAsync(serviceEngineer.Registration.Email);

var isActiveClaim = user.Claims.SingleOrDefault(p => p.ClaimType == "IsActive");

var removeClaimResult = await _userManager.RemoveClaimAsync(user,

new System.Security.Claims.Claim(isActiveClaim.ClaimType, isActiveClaim.ClaimValue));

var addClaimResult = await _userManager.AddClaimAsync(user,

new System.Security.Claims.Claim(isActiveClaim.ClaimType, serviceEngineer.Registration.IsActive.ToString()));

}

else

{

// 创建用户

ApplicationUser user = new ApplicationUser

{

UserName = serviceEngineer.Registration.UserName,

Email = serviceEngineer.Registration.Email,

EmailConfirmed = true

};

IdentityResult result = await _userManager.CreateAsync(user, serviceEngineer.Registration.Password);

await _userManager.AddClaimAsync(user, new System.Security.Claims.Claim("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress", serviceEngineer.Registration.Email));

await _userManager.AddClaimAsync(user, new System.Security.Claims.Claim("IsActive", serviceEngineer.Registration.IsActive.ToString()));

if (!result.Succeeded)

{

result.Errors.ToList().ForEach(p => ModelState.AddModelError("", p.Description));

return View(serviceEngineer);

}

// 将用户分配到工程师角色

var roleResult = await _userManager.AddToRoleAsync(user, Roles.Engineer.ToString());

if (!roleResult.Succeeded)

{

roleResult.Errors.ToList().ForEach(p => ModelState.AddModelError("", p.Description));

return View(serviceEngineer);

}

}

if (serviceEngineer.Registration.IsActive)

{

await _emailSender.SendEmailAsync(serviceEngineer.Registration.Email,

"账户已创建/修改",
```



运行应用程序并以管理员身份登录。您应该在左侧导航栏中看到“服务工程师”导航菜单项，如图 6-20 所示。

![A448765_1_En_6_Fig20_HTML.jpg](img/A448765_1_En_6_Fig20_HTML.jpg)

图 6-20. 左侧导航栏中的服务工程师菜单选项

单击“服务工程师”菜单项。将显示服务工程师测试账户，如图 6-21 所示。

![A448765_1_En_6_Fig21_HTML.jpg](img/A448765_1_En_6_Fig21_HTML.jpg)

图 6-21. 服务工程师视图

单击“编辑用户”按钮。服务工程师的详细信息将填充到详情区域，如图 6-22 所示。

![A448765_1_En_6_Fig22_HTML.jpg](img/A448765_1_En_6_Fig22_HTML.jpg)

图 6-22. 基于编辑操作填充详细信息的服务工程师详情区域

更改密码并点击“保存”。现在，尝试在任何其他浏览器上使用新密码登录已编辑的服务工程师账户，登录应该会成功。同时，该服务工程师应收到一封包含新密码的电子邮件，如图 6-23 所示。

![A448765_1_En_6_Fig23_HTML.jpg](img/A448765_1_En_6_Fig23_HTML.jpg)

图 6-23. 发送给服务工程师的“账户已创建/修改”电子邮件

再次编辑同一个服务工程师，并关闭“Is Active”标志，如图 6-24 所示。点击“保存”。

![A448765_1_En_6_Fig24_HTML.jpg](img/A448765_1_En_6_Fig24_HTML.jpg)

图 6-24. 停用服务工程师

注意：在本书的上下文中，每次管理员尝试更新服务工程师时，都必须更改该服务工程师的密码。即使管理员试图停用该用户，此规则也同样适用。

被停用的用户将收到一封电子邮件，如图 6-25 所示。

![A448765_1_En_6_Fig25_HTML.jpg](img/A448765_1_En_6_Fig25_HTML.jpg)

图 6-25. 发送给服务工程师的停用电子邮件

如果被停用的服务工程师尝试登录系统，则会显示一条错误消息，提示该账户已被锁定，如图 6-26 所示。

![A448765_1_En_6_Fig26_HTML.jpg](img/A448765_1_En_6_Fig26_HTML.jpg)

图 6-26. 为服务工程师显示的停用消息

如果我们查看“服务工程师”表格，将会看到“Is Active”状态已更新，如图 6-27 所示。

![A448765_1_En_6_Fig27_HTML.jpg](img/A448765_1_En_6_Fig27_HTML.jpg)

图 6-27. 数据表中服务工程师的更新详情

类似地，被停用的服务工程师可以被重新激活。重新激活后，一封包含新密码的电子邮件将发送给该服务工程师，他可以使用该密码访问系统。

现在，我们将向系统添加一个新的服务工程师，如图 6-28 所示。点击“保存”。

![A448765_1_En_6_Fig28_HTML.jpg](img/A448765_1_En_6_Fig28_HTML.jpg)

图 6-28. 添加新服务工程师

新用户应收到一封包含电子邮件和密码凭据的电子邮件。他可以使用这些凭据访问系统。“服务工程师”表格将更新为新用户的详细信息，如图 6-29 所示。

![A448765_1_En_6_Fig29_HTML.jpg](img/A448765_1_En_6_Fig29_HTML.jpg)

图 6-29. “服务工程师”表格已更新，包含新的服务工程师详细信息

服务工程师管理仅对汽车服务中心的管理员可用。因此，我们需要限制其他角色在账户控制器中访问服务工程师的操作。在仅管理员可访问的操作上方添加`Authorize`属性，如代码清单 6-61 所示。

```csharp
[Authorize(Roles = "Admin")]
```

代码清单 6-61. 授予管理员角色授权


注意

用户管理是一个涉及多种可能技术实现的广泛主题。本章向您介绍了身份验证、授权和用户管理的概念。为了拓宽您对本章范围之外的理解，我建议您练习诸如生成一次性密码或使用短信执行双因素身份验证等主题。

## 理解 OAuth 2.0 协议

在早期 Web 开发时代，大多数解决方案都设计为遵循断开连接的接口；应用程序倾向于在其私有基础设施上的数据库中维护自己的用户和客户。这种设计的困难在于，每个用户都必须在不同的 Web 解决方案中维护多个安全印记。在这种情况下，由于不同 Web 应用程序遵循不同的安全协议和实践，在它们之间进行接口以创建自定义工作流始终是一个挑战。

如今，大多数应用程序倾向于不将自己的数据存储中存储用户信息，原因如下：

*   用户管理始终容易受到安全威胁和身份盗窃。为了减轻这些风险，组织需要花费大量资金聘请安全顾问。
*   维护与用户身份验证相关的凭据和其他信息需要安全保险库以及用于哈希和加密的安全证书。这些功能需要许可的软件产品。
*   需要额外的基础设施设置来保护数据和应用程序。
*   组织需要拥有额外的人力并构建技术能力，以随时解决任何安全问题、风险和审计问题。
*   与合作伙伴应用程序以及网络内的其他应用程序进行接口总是很繁琐。

现代软件的进步以及 OAuth 协议通过提供在平台和解决方案之间安全共享身份验证信息的能力，解决了大部分这些问题。OAuth 是一种开放的授权标准，应用程序通常使用它来为其他网站或应用程序提供对客户信息的安全、授权访问，而无需向这些网站或应用程序提供任何密码。Google、Facebook、Microsoft 和 Twitter 等公司使用这种机制，允许用户与第三方应用程序或网站共享其账户信息。

OAuth 1.0 的历程始于 2006 年，由 Blaine Cook 发起，后来 Chris Messina 和 Larry Halff 加入。OAuth 1.0 协议于 2010 年 4 月作为 RFC 5849 发布。OAuth 2.0 框架于 2012 年 10 月作为 RFC 6749 发布，Bearer Token 用法作为 RFC 6750 发布。OAuth 1.0 和 2.0 的主要区别如下：

*   更好地支持非基于浏览器的应用程序。
*   客户端应用程序不再需要使用加密技术。
*   更简单。
*   短生命周期的令牌配合长期有效的授权。
*   性能提升。

OAuth 2.0 有四个主要参与方：

*   资源所有者：通常是系统中的用户。
*   资源服务器：托管用户受保护数据的服务器。
*   客户端：请求访问资源服务器的应用程序。
*   授权服务器：向客户端颁发访问令牌的服务器。客户端将使用此令牌来请求资源服务器。

授权服务器向客户端应用程序颁发令牌。令牌有两种类型：访问令牌和刷新令牌。访问令牌是一个具有定义范围的短生命周期令牌，客户端应用程序使用它来访问资源服务器上的用户信息。每次向资源服务器发送请求时，都应通过授权请求标头发送访问令牌。另一方面，刷新令牌仅在访问令牌过期时发送给授权服务器以续订访问令牌。OAuth 2.0 授权流程如图 6-30 所示。

![A448765_1_En_6_Fig30_HTML.jpg](img/A448765_1_En_6_Fig30_HTML.jpg)

图 6-30.

OAuth 2.0 授权流程

注意

有关 OAuth 2.0 协议的更多详细信息，请访问 [`https://oauth.net/2/`](https://oauth.net/2/) 。

对于我们的汽车服务中心应用程序，我们将使用 OAuth 2.0 协议来实现来自 Google 的客户授权。

## 使用 Gmail 身份验证提供程序进行客户身份验证

在本节中，我们将通过 OAuth 2.0 协议，将汽车服务中心应用程序与 Google 身份提供程序集成。我们需要按照以下步骤将 Gmail 身份验证提供程序与 `ASC.Web` 集成：

1.  在 Google API 控制台创建一个应用程序。
2.  使用 Google 中间件配置汽车服务中心应用程序。
3.  使用 Google 凭据登录。

第一步，我们必须在 Google API 控制台配置应用程序，如图 6-31 所示。访问 [`https://console.developers.google.com/projectselector/apis/library`](https://console.developers.google.com/projectselector/apis/library) ，并使用我们之前创建用作 SMTP 账户的 `autoservicenternew@gmail.com` 账户登录。

![A448765_1_En_6_Fig31_HTML.jpg](img/A448765_1_En_6_Fig31_HTML.jpg)

图 6-31.

登录 Google API 库控制台

Google API 管理器库页面将打开，如图 6-32 所示。点击“创建”按钮。

![A448765_1_En_6_Fig32_HTML.jpg](img/A448765_1_En_6_Fig32_HTML.jpg)

图 6-32.

Google API 管理器

为应用程序输入一个名称，如图 6-33 所示，然后点击“创建”。

![A448765_1_En_6_Fig33_HTML.jpg](img/A448765_1_En_6_Fig33_HTML.jpg)

图 6-33.

在 Google 库控制台创建项目

项目创建完成后，在搜索栏中搜索 Google+ API 并选择相应的结果。Google+ API 用于通过 OAuth 2.0 协议访问用户数据。点击“启用”以获取 Google+ API 的访问权限，如图 6-34 所示。

![A448765_1_En_6_Fig34_HTML.jpg](img/A448765_1_En_6_Fig34_HTML.jpg)

图 6-34.

为汽车服务中心项目启用 Google+ API

我们必须为我们刚刚创建的应用程序创建凭据，以便访问 Google+ API。点击“创建凭据”按钮，如图 6-35 所示。

![A448765_1_En_6_Fig35_HTML.jpg](img/A448765_1_En_6_Fig35_HTML.jpg)

图 6-35.

创建凭据以使用 Google+ API

我们需要指定应用程序所需的凭据类型。如图 6-36 所示，我们将凭据配置为供 Web 服务器从 Google+ API 访问用户数据，然后点击“我需要什么凭据？”按钮。

![A448765_1_En_6_Fig36_HTML.jpg](img/A448765_1_En_6_Fig36_HTML.jpg)

图 6-36.

配置凭据以访问 Google+ API

如图 6-37 所示，为客户端命名，并输入应用程序的 URL，后跟 `signin-google`。

![A448765_1_En_6_Fig37_HTML.jpg](img/A448765_1_En_6_Fig37_HTML.jpg)

图 6-37.

使用 Google OAuth 2.0 配置汽车服务中心 URL

在创建凭据之前的最后一步，我们需要设置一个同意屏幕，用户在 Google 上接受同意时会看到该屏幕，如图 6-38 所示。

![A448765_1_En_6_Fig38_HTML.jpg](img/A448765_1_En_6_Fig38_HTML.jpg)

图 6-38.

为 Google+ OAuth 2.0 设置同意屏幕

Google 将创建一个客户端 ID，允许我们以 JSON 格式下载凭据，如图 6-39 所示。下载 JSON 文件并验证文件内容。您应该会找到带有值的 `client_id` 和 `client_secret` 属性。这些是配置 `ASC.Web` 项目所需的重要值。

![A448765_1_En_6_Fig39_HTML.jpg](img/A448765_1_En_6_Fig39_HTML.jpg)

图 6-39.

下载 JSON 凭据文件

最后，点击“完成”。所有凭据都会显示在“凭据”部分，如图 6-40 所示。

![A448765_1_En_6_Fig40_HTML.jpg](img/A448765_1_En_6_Fig40_HTML.jpg)

图 6-40.

在 Google 控制台创建的凭据

现在我们有了客户端 ID 和客户端密钥，应该使用 Google 身份验证中间件配置我们的汽车服务中心应用程序。在此之前，在 `appsettings.json` 文件中创建 Google 部分，并复制客户端 ID 和密钥值，如清单 6-62 所示。

```json
"Google" :{

"Identity": {

"ClientId": "**********************",

"ClientSecret": "***************"

}

},
```

清单 6-62.

`appsettings.json` 文件中的 Google 身份配置

注意

通常，我们不会将敏感信息存储在`appsettings.json`文件中，因为它会驻留在源代码版本控制存储库中，并且所有有权访问代码的人都可以访问它。我们可以使用 Azure Key Vault 来存储敏感信息并以安全的方式访问它。

为简单起见，我们将使用`ASC.Web`项目的`appsettings.json`文件来存储客户端 ID 和密钥信息。

将`Microsoft.AspNetCore.Authentication.Google` NuGet 包安装到支持 Google OAuth 2.0 身份验证工作流的`ASC.Web`项目中，如图 6-41 所示。

![A448765_1_En_6_Fig41_HTML.jpg](img/A448765_1_En_6_Fig41_HTML.jpg)

图 6-41.

将`Microsoft.AspNetCore.Authentication.Google` NuGet 包安装到`ASC.Web`项目

在`Startup`类的`Configure`方法中配置 Google 中间件，如清单 6-63 所示。确保在配置 Identity 服务之后配置 Google 中间件。

```csharp
public async void Configure(IApplicationBuilder app,
    IHostingEnvironment env,
    ILoggerFactory loggerFactory,
    IIdentitySeed storageSeed)
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();

    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseDatabaseErrorPage();
        app.UseBrowserLink();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
    }

    app.UseSession();
    app.UseStaticFiles();
    app.UseIdentity();

    app.UseGoogleAuthentication(new GoogleOptions()
    {
        ClientId = Configuration["Google:Identity:ClientId"],
        ClientSecret = Configuration["Google:Identity:ClientSecret"]
    });

    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });

    await storageSeed.Seed(app.ApplicationServices.GetService>(),
        app.ApplicationServices.GetService>(),
        app.ApplicationServices.GetService>());
}
```

清单 6-63.

在`Startup`类中配置 Google 身份验证

现在我们需要修改`Login.cshtml`，以包含一个将触发 Google 身份验证的按钮。修改`Login.cshtml`，如清单 6-64 所示。我们首先使用`SignInManager`的`GetExternalAuthenticationSchemes`方法获取所有外部身份验证提供程序，然后遍历它们并创建必要的按钮来触发外部身份验证。由于我们只为汽车服务中心应用程序配置了 Google 身份验证，因此我们只会得到一个 Google 登录按钮。该按钮包裹在一个表单中，该表单将发布到`AccountController`的`ExternalLogin`操作，该操作将启动与外部提供程序的身份验证请求。已进行必要的样式更改以使视图对用户更具吸引力。

```html
@using System.Collections.Generic
@using Microsoft.AspNetCore.Http
@using Microsoft.AspNetCore.Http.Authentication
@model LoginViewModel
@inject SignInManager SignInManager
@{
    ViewData["Title"] = "登录";
}

电子邮件

密码

@Html.DisplayNameFor(m => m.RememberMe)

提交
发送

忘记密码了？

使用外部提供程序登录。

@{
    var loginProviders = SignInManager.GetExternalAuthenticationSchemes().ToList();
    if (loginProviders.Count != 0)
    {

        @foreach (var provider in loginProviders)
        {
            @provider.AuthenticationScheme
        }

    }
}
```

清单 6-64.
登录页面上的外部身份验证提供程序按钮

运行应用程序并导航到登录视图。您应该会看到如图 6-42 所示的登录界面。

![A448765_1_En_6_Fig42_HTML.jpg](img/A448765_1_En_6_Fig42_HTML.jpg)

图 6-42.

带有 Google 身份验证按钮的登录视图

点击 Google 按钮。它会将表单提交到`AccountController`的`ExternalLogin` POST 操作，如代码清单 6-65 所示。该 POST 操作首先会获取外部身份验证提供程序的属性，然后重定向到该提供程序的登录页面，如图 6-43 所示。它还会保存一个回调操作，当在外部身份验证提供程序处成功登录后，重定向将指向该回调操作。

![A448765_1_En_6_Fig43_HTML.jpg](img/A448765_1_En_6_Fig43_HTML.jpg)

图 6-43.

Google 提供程序登录页面

```csharp
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public IActionResult ExternalLogin(string provider, string returnUrl = null)
{
    // Request a redirect to the external login provider.
    var redirectUrl = Url.Action(nameof(ExternalLoginCallback), "Account", new { ReturnUrl = returnUrl });
    var properties = _signInManager.ConfigureExternalAuthenticationProperties(provider, redirectUrl);
    return Challenge(properties, provider);
}
```

代码清单 6-65.
外部登录的 POST 操作

我用于登录的账户在 Gmail 中启用了双因素身份验证。因此，我收到了双因素身份验证提示，如图 6-44 所示。

![A448765_1_En_6_Fig44_HTML.jpg](img/A448765_1_En_6_Fig44_HTML.jpg)

图 6-44.

Google 双因素身份验证界面

在外部身份验证提供程序处成功登录后，浏览器将重定向到前一个操作中提到的回调 URL。回调操作的代码如代码清单 6-66 所示。代码首先从外部登录中获取用户的登录信息；如果该信息为空，则用户被重定向回登录操作。如果登录信息是一个有效对象，我们需要检查接收到的信息是否已存在于我们的表存储中。如果信息存在，则根据登录状态（例如，是否需要双因素身份验证），将用户重定向到安全 URL；否则，将用户重定向到注册确认视图。

```
[HttpGet]
[AllowAnonymous]
public async Task ExternalLoginCallback(string returnUrl = null, string remoteError = null)
{
    if (remoteError != null)
    {
        ModelState.AddModelError(string.Empty, $"Error from external provider: {remoteError}");
        return View(nameof(Login));
    }
    var info = await _signInManager.GetExternalLoginInfoAsync();
    if (info == null)
    {
        return RedirectToAction(nameof(Login));
    }
    // Sign in the user with this external login provider if the user already has a login.
    var result = await _signInManager.ExternalLoginSignInAsync(info.LoginProvider, info.ProviderKey, isPersistent: false);
    if (result.Succeeded)
    {
        _logger.LogInformation(5, "User logged in with {Name} provider.", info.LoginProvider);
        return RedirectToAction("Dashboard", "Dashboard");
    }
    if (result.RequiresTwoFactor)
    {
        return RedirectToAction(nameof(SendCode), new { ReturnUrl = returnUrl });
    }
    if (result.IsLockedOut)
    {
        return View("Lockout");
    }
    else
    {
        // If the user does not have an account, then ask the user to create an account.
        ViewData["ReturnUrl"] = returnUrl;
        ViewData["LoginProvider"] = info.LoginProvider;
        var email = info.Principal.FindFirstValue(ClaimTypes.Email);
        return View("ExternalLoginConfirmation", new ExternalLoginConfirmationViewModel { Email = email });
    }
}
```

代码清单 6-66. 外部登录回调

外部登录确认视图是一个非常简单的视图，只有一个输入字段，该字段会预先填充来自外部提供程序的已验证用户的电子邮件信息，如代码清单 6-67 所示。外部登录确认视图如图 6-45 所示。

![A448765_1_En_6_Fig45_HTML.jpg](img/A448765_1_En_6_Fig45_HTML.jpg)

图 6-45. 外部身份验证确认视图

> **注意**
> 大多数外部身份验证提供程序会以声明（claims）的形式将基本用户信息转发给请求的应用程序。因此，应用程序可以根据这些声明唯一地标识用户，并使用从外部提供程序接收到的信息创建一个本地用户账户。

```
@model ExternalLoginConfirmationViewModel
@{
    ViewData["Title"] = "Register";
}

You've successfully authenticated with @ViewData["LoginProvider"].
Please enter an email address for this site below and click the Register button to finish
logging in.

Email

Submit
send
```

代码清单 6-67. 外部登录确认视图

点击提交后，电子邮件将被发送到 `ExternalLoginConfirmation` POST 操作，如代码清单 6-68 所示。在该操作中，首先会验证模型，然后验证来自外部提供程序的登录信息。如果登录信息为空，我们将重定向到一个失败视图。在登录信息验证成功后，将在 Azure 表存储中创建用户，并且与服务工程师一样，将 Email 和 `IsActive` 声明添加到用户账户中。然后，该用户将被添加到 User 角色并保存到存储中。由于用户来自外部身份验证提供程序，其登录信息会附加到用户信息上，并通过 `SignInManager` 的 `SignInAync` 方法登录系统。最后，用户被重定向到仪表板控制器的 `Dashboard` 操作。

```
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public async Task ExternalLoginConfirmation(ExternalLoginConfirmationViewModel model, string returnUrl = null)
{
    if (ModelState.IsValid)
    {
        // Get the information about the user from the external login provider
        var info = await _signInManager.GetExternalLoginInfoAsync();
        if (info == null)
        {
            return View("ExternalLoginFailure");
        }
        var user = new ApplicationUser { UserName = model.Email, Email = model.Email, EmailConfirmed = true };
        var result = await _userManager.CreateAsync(user);
        await _userManager.AddClaimAsync(user, new System.Security.Claims.Claim("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress", user.Email));
        await _userManager.AddClaimAsync(user, new System.Security.Claims.Claim("IsActive", "True"));
        if (!result.Succeeded)
        {
            result.Errors.ToList().ForEach(p => ModelState.AddModelError("", p.Description));
            return View("ExternalLoginConfirmation", model);
        }
        // Assign user to Engineer Role
        var roleResult = await _userManager.AddToRoleAsync(user, Roles.User.ToString());
        if (!roleResult.Succeeded)
        {
            roleResult.Errors.ToList().ForEach(p => ModelState.AddModelError("", p.Description));
            return View("ExternalLoginConfirmation", model);
        }
        if (result.Succeeded)
        {
            result = await _userManager.AddLoginAsync(user, info);
            if (result.Succeeded)
            {
                await _signInManager.SignInAsync(user, isPersistent: false);
                _logger.LogInformation(6, "User created an account using {Name} provider.", info.LoginProvider);
                return RedirectToAction("Dashboard", "Dashboard");
            }
        }
        AddErrors(result);
    }
    ViewData["ReturnUrl"] = returnUrl;
    return View(model);
}
```

代码清单 6-68. 外部登录确认的 POST 操作

用户的仪表板视图如图 6-46 所示。

![A448765_1_En_6_Fig46_HTML.jpg](img/A448765_1_En_6_Fig46_HTML.jpg)

图 6-46. 客户仪表板视图

图 6-47 展示了为通过外部提供程序进行身份验证的用户在 Azure 表存储中创建的记录。其中一条额外记录用于存储从外部身份验证中检索到的登录信息。所有其他记录与面向服务工程师和管理员的记录类似。

![A448765_1_En_6_Fig47_HTML.jpg](img/A448765_1_En_6_Fig47_HTML.jpg)

图 6-47.

`ASCAspNetUser` 表中客户登录的记录

> **注意**
>
> 上述外部身份验证方法的一个优势在于，用户现在有两种方式登录系统：一种是使用 Google 身份验证提供程序，另一种是通过重置密码直接在汽车服务中心应用程序中登录。

## 练习 1

为已通过身份验证的用户创建一个页面，帮助其更改基本个人资料信息（例如用户名）。确保更新后的信息显示在页面的用户信息部分。应能从左侧导航栏的“设置”菜单项（添加一个名为“个人资料”的新子菜单项）导航到此屏幕。

> **注意**
>
> 此问题的解决方案可随本书附带的源代码找到。运行代码并以客户身份登录。从“设置”选项卡中点击“个人资料”导航项。将显示一个个人资料部分，其中包含一个可编辑的用户名字段。更新用户名并点击“保存”。用户名应在 Azure 存储中更新，并且同一屏幕将刷新。

![A448765_1_En_6_Fig48_HTML.jpg](img/A448765_1_En_6_Fig48_HTML.jpg)

图 6-48.

个人资料视图

## 练习 2

创建一个页面，以表格形式列出系统中的所有客户（就像服务工程师列表一样）。提供一个选项来停用/重新激活系统中的客户。确保已停用的客户无法登录系统（在登录时显示无效登录消息）。

> **注意**
>
> 此问题的解决方案可随本书附带的源代码找到。运行代码并以管理员身份登录。点击“用户管理”下的“客户”选项卡。将列出所有客户，现在管理员可以停用某个客户。在提供的解决方案中，“停用客户”链接已从左侧导航中移除，因为该功能冗余，已在客户列表的同一页面中实现。

![A448765_1_En_6_Fig49_HTML.jpg](img/A448765_1_En_6_Fig49_HTML.jpg)

图 6-49.

客户管理视图

## 练习 3

正如我们启用了将 Google 身份验证提供程序与汽车服务中心应用程序集成（用户能够使用其 Google 凭据登录系统），我们也应启用 Twitter 和 Facebook 提供程序。

> **注意**
>
> 有关如何完成此练习的更多信息，请访问 [`https://docs.microsoft.com/en-us/aspnet/core/security/authentication/social/`](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/social/) 。

## 总结

本章伊始，您学习了数据安全以及 `ASP.NET Identity` 的主要优势，通过它我们可以为 `ASP.NET` Web 应用程序实现强大的安全性。您探索了 `ASP.NET Core` 应用程序默认提供的工件和 API。您使用 `ElCamino.AspNetCore.Identity.AzureTable.Model`（一个支持将 Azure 表存储作为 `ASP.NET Core Identity` 后端的开源 NuGet 包）为汽车服务中心应用程序设置了管理员帐户。您还从 `appsettings` 配置中配置了默认的管理员帐户。

您自定义了 `ASP.NET Core` Visual Studio 模板默认提供的登录和注销屏幕。编写了一个自定义扩展类，用于从声明中检索已登录用户的信息并将其显示在安全布局上。您还完成了重置密码功能，并将其与 `MailKit` 电子邮件库集成，向用户发送包含密码重置链接的电子邮件，从而允许他们安全地重置密码。

您向系统引入了“工程师”角色，并开发了一个页面来支持管理服务工程师。使用此页面，管理员可以添加、修改和停用服务工程师帐户。所有这些功能都是通过附加到用户身份并存储在 Azure 表存储中的自定义声明实现的。每当管理员对服务工程师执行操作时，都会通过电子邮件通知他。登录页面代码已相应更改以支持服务工程师停用，以便已停用的用户无法登录系统。

我们熟悉了 `OAuth 2.0` 协议，并理解了不同方之间授权的概念和流程。我们配置了汽车服务中心以支持来自 Google `OAuth` 提供程序的身份验证。此功能主要用于客户登录系统，成功验证后，会创建一个本地帐户并与用户角色关联。客户可以为其新创建的本地帐户重置密码，并使用 Google 或本地帐户凭据访问汽车服务中心应用程序。