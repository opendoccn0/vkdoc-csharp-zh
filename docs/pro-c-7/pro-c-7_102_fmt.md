# ASP.NET Core 的重构与创新

重构 ASP.NET Core 并统一为一个框架（而非分离 MVC 和 Web API）的决定，为团队提供了创新和改进功能集的机会，同时也将性能作为首要关注点。与 EF Core 一样，ASP.NET Core 是完全开源的。

以下是一些额外的改进与创新：

- 构建 Web 应用程序和 RESTful 服务的统一方案
- 内置依赖注入
- 支持云环境、基于环境的配置系统
- 可在 .NET Core 或完整 .NET Framework 上运行
- 轻量级、高性能、模块化的 HTTP 请求管道
- 集成现代客户端框架和开发工作流
- 引入标签助手（Tag Helpers）
- 引入视图组件（View Components）

这些内容将在后续章节中介绍。

## Web 应用程序和服务的统一方案

与 MVC 5 和 Web API 2.2 不同，ASP.NET Core 只有单一的基础控制器类型。`Controller`、`ApiController` 和 `AsyncController` 类型全部合并为一个类 `Controller`。控制器操作返回 `IActionResult`（或用于异步操作的 `Task<IActionResult>`）或实现 `IActionResult` 的类。来自 Web API 2.2 的 `IHTTPActionResult` 已合并到 ASP.NET Core 的 `IActionResult` 中。

## 内置依赖注入

依赖注入（DI）是一种支持对象间松耦合的机制。类和方法不再直接创建依赖对象或将特定实现传递给方法，而是面向接口编程。这样，任何接口的实现都可以传递给方法和类，从而显著提高应用程序的灵活性。

DI 支持是 ASP.NET Core 重写的主要原则之一。不仅 `Startup` 类（本章稍后介绍）通过依赖注入接受所有配置和中间件服务，您的自定义类也可以（并且应该）添加到服务容器中，以便注入到应用程序的其他部分。

ASP.NET Core DI 容器通常在 `Startup` 类的 `ConfigureServices` 方法中配置，使用注入的 `IServiceCollection` 实例。当项目配置到 DI 容器时，有四种生命周期选项，如表 33-2 所示。

**表 33-2. 服务的生命周期选项**

| 生命周期选项 | 提供的功能 |
| --- | --- |
| `Transient` | 每次需要时创建。 |
| `Scoped` | 每个请求创建一次。推荐用于 Entity Framework `DbContext` 对象。 |
| `Singleton` | 首次请求时创建一次，然后在对象的生命周期内重用。这是推荐的方法，优于将类实现为 `Singleton`。 |
| `Instance` | 类似于 `Singleton`，但在调用 `Instance` 时创建，而非首次请求时。 |

您可以在 [`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) 的文档中找到有关 DI 和 ASP.NET Core 的更多信息。

## 支持云环境的基于环境的配置系统

这实际上包含两项改进。第一项是 ASP.NET Core 应用程序能够在配置过程中利用机器环境设置。第二项是大大简化的配置系统。

### 确定运行时环境

ASP.NET Core 应用程序会查找名为 `ASPNETCORE_ENVIRONMENT` 的环境变量，以确定当前运行环境。环境变量值通常从设置文件、开发工具（如果在调试模式下运行）或执行代码的机器的环境变量中读取。名称可以是任何内容，但约定将不同环境定义为 `Development`、`Staging` 和 `Production`。

一旦设置了环境，开发人员就可以使用许多便捷方法来利用该设置。例如，以下代码为开发环境启用日志记录，但不为暂存或生产环境启用：

```csharp
if (env.IsDevelopment())
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();
}
```

这种环境检查功能在 ASP.NET Core 中广泛使用。主要示例包括：确定要加载哪些配置文件；设置调试、错误和日志记录选项；以及加载特定于环境的 JavaScript 和 CSS 文件。在构建 AutoLotMVC_Core2 Web 应用程序时，您将看到这些功能的实际应用。

有关 ASP.NET 环境的更多信息，请参考 [`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments) 的帮助文档。

### 应用程序配置

早期版本的 ASP.NET 使用 `web.config` 文件来配置服务和应用程序，开发人员通过 `System.Configuration` 类访问配置设置。当然，站点的所有配置设置（不仅仅是应用程序特定的设置）都被塞入 `web.config` 文件中，使其成为一个（可能）复杂的混乱局面。

ASP.NET Core 引入了一个大大简化的配置系统。默认情况下，它基于简单的 JSON 文件，这些文件以名称-值对的形式保存配置设置。默认的配置文件是 `appsettings.json` 文件。Visual Studio 2017 模板创建的 `appsettings.json` 文件的初始版本仅包含日志记录的配置信息，如下所示：

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
```

该模板还创建了一个 `appsettings.Development.json` 文件。配置系统与运行时环境感知协同工作，根据运行时环境加载额外的配置文件。这是通过指示配置系统在 `appSettings.json` 文件之后加载名为 `appsettings.{environmentname}.json` 的文件来实现的。在开发环境下运行时，`appsettings.Development.json` 文件会在初始设置文件之后加载。如果环境是暂存环境，则会加载 `appsettings.Staging.json` 文件。需要注意的是，当加载多个文件时，两个文件中都出现的任何设置都会被最后加载的文件覆盖；它们不是累加的。

### 连接字符串

连接字符串通常因环境而异。基于环境的配置系统非常适合这种情况。按如下方式更新 `appsettings.Development.json` 文件以包含您的连接字符串（这应与第 32 章中使用的连接字符串匹配）：

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  },
  "ConnectionStrings": {
    "AutoLot": "server=(LocalDb)\\MSSQLLocalDB;database=AutoLotCore2;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework;"
  }
}
```

### 检索设置

配置构建完成后，可以使用传统的 `Get` 系列方法（如 `GetSection`、`GetValue` 等）访问设置。

```csharp
Configuration.GetSection("Logging")
```

还有一个获取应用程序连接字符串的快捷方式。

```csharp
Configuration.GetConnectionString("AutoLot")
```

## 在 .NET Core 或完整 .NET Framework 上运行

与 EF Core 一样，ASP.NET Core 可用于任何 .NET 应用程序，无论是完整的 .NET Framework 应用程序还是 .NET Core 应用程序，只要部署到 Windows 即可。如果部署到 macOS 或 Linux，则唯一的选择是在 .NET Core 应用程序中使用 ASP.NET Core。

# 在.NET Framework中使用ASP.NET Core

你可能想知道为什么要在完整的`.NET Framework`应用程序中使用`ASP.NET Core`。一个简单的答案是：你希望利用`ASP.NET Core`中所有的新功能和改进的性能。另一个原因是依赖于尚未移植到`.NET Core`的现有服务或中间层代码（甚至是第三方库）。

然而，与`EF Core`和`EF 6`不同，`ASP.NET Core`和`ASP.NET MVC`不能共存于同一个应用程序中。这意味着需要更多地考虑将现有的`MVC 5`或`Web API 2.2`应用程序迁移到`ASP.NET Core`。实际上，从`MVC 5`（或`Web API`）到`ASP.NET Core`并不存在一条“升级”路径。这更像是一次移植。虽然可以通过复制粘贴将大量相同的代码复用到新应用程序中，但并没有一个神奇的按钮可以让你一键拥有一个`ASP.NET Core`应用程序。

## 轻量级和模块化的HTTP请求管道

遵循`.NET Core`的核心原则，`ASP.NET Core`中的一切都是一个选择加入的过程。默认情况下，应用程序不会加载任何内容。正如你将在本章后面看到的，即使是静态文件的支持也必须显式添加。

这使得应用程序能够尽可能轻量，从而提高性能并最小化其攻击面。

## 客户端框架的集成

正如你在图 33-2 中所见，`ASP.NET Core`应用程序有使用`Angular`和`React`的开箱即用模板。客户端框架的普及意味着任何 Web 应用程序都必须能够使用他们选择的 JavaScript 框架，而不必被锁定在微软技术栈中。

> **注意**
>
> 虽然本书不涉及在`ASP.NET Core`中使用客户端 JavaScript 框架，但我另一本关于`.NET Core`的书涵盖了在`ASP.NET Core`中使用`Angular`和`React`。你可以在[`https://www.amazon.com/Building-Applications-Visual-Studio-2017/dp/1484224779/`](https://www.amazon.com/Building-Applications-Visual-Studio-2017/dp/1484224779/)找到这本书。

## 标签助手

`Tag helpers`是`ASP.NET Core`中的一个新特性，它极大地改善了`MVC`视图的开发体验和可读性。与作为`Razor`方法调用的`HTML helpers`不同，`tag helpers`是添加到`HTML`元素上的属性。`Tag helpers`封装了用于塑造附加元素的服务器端代码。虽然`HTML helpers`仍然受支持，但建议在`ASP.NET Core`应用程序中对输入控件使用`tag helpers`。如果你使用`Visual Studio`进行开发，那么内置的`tag helpers`还有`IntelliSense`的额外好处。

要查看`HTML helpers`和`tag helpers`之间的区别，请检查以下为视图模型的`FullName`属性创建标签的`HTML helper`：

```
@Html.Label("FullName","Full Name:",new {@class="customer"})
```

这会生成以下`HTML`：

```
<label class="customer" for="FullName">Full Name:</label>
```

你在第 29 章中看到了这个（以及更多`HTML helpers`）的实际应用。虽然对于一直使用`ASP.NET MVC`和`Razor`的`C#`开发人员来说，`HTML helpers`很熟悉，但`HTML helper`语法并不直观，尤其是对于那些使用`HTML/CSS/JavaScript`而非`C#`的人来说。问题在于添加`HTML`属性和路由信息（需要时），因为你需要创建匿名对象来传递这些信息，并且没有任何`IntelliSense`支持。

作为对比，以下`HTML`片段执行与之前`HTML helper`相同的操作：

```
<label asp-for="FullName" class="customer">Full Name:</label>
```

注意其简洁性。你像平常一样构建`HTML`标签，并添加了新的`asp-for`标签。这个标签就是`tag helper`。它引用了模型上相同的`FullName`属性，可以通过`IntelliSense`发现，并且支持`DisplayName`数据注解，就像`HTML helper`一样。额外的`HTML`属性不必通过匿名对象传递；它们只需直接添加到`label`的`HTML`标签中。