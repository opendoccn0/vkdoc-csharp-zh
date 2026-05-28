# `CommandParameter="{Binding ElementName=cboCars, Path=SelectedItem}"/>`

## 总结视图模型

信不信由你，你已经完成了第一个 MVVM WPF 应用程序。你可能会想：“这不算真正的应用程序。数据呢？这个例子中的数据是硬编码的。”你说得没错。

这不是真正的应用程序，只是演示软件。然而，这正是 MVVM 模式的美妙之处。视图完全不知道数据来自哪里；它只是绑定到视图模型上的一个属性。你可以替换视图模型的实现，比如在测试时使用硬编码数据的版本，而在生产环境中使用连接数据库的版本。

还有很多其他要点可以讨论，包括各种开源框架、视图模型定位器模式，以及关于如何最佳实现该模式的各种不同观点。

这正是软件设计模式的美妙之处——通常有多种正确的实现方式，你只需根据业务和技术需求找到最佳方法。

## 为 MVVM 更新 `AutoLot.Dal`

如果你想为 MVVM 更新 `AutoLot.Dal`，你需要将我们对 `Car` 类所做的更改应用到 `AutoLot.Dal.Models` 项目中的所有实体上，包括 `BaseEntity`。

## 本章小结

本章探讨了支持模型-视图-视图模型模式的 WPF 主题。你首先学习了如何将模型类和集合绑定到绑定管理器中的通知系统。你实现了 `INotifyPropertyChanged`，并使用 `ObservableCollections` 类来保持 UI 与绑定数据的同步。

接下来，你使用 `IDataErrorInfo` 和 `INotifyDataErrorInfo` 为模型添加了验证代码，并检查了数据注释错误。然后，你在 UI 中显示了所有验证错误，以便用户了解问题所在及如何修复，并创建了样式和自定义控件模板，以有意义的方式呈现错误。

最后，你通过添加视图模型将所有内容整合在一起，并清理了 UI 标记和代码隐藏文件，以增强关注点分离。

# 第 30 章：ASP.NET Core 入门

本书的最后一节介绍 ASP.NET Core、C# 和 .NET Web 开发框架。本章首先介绍 ASP.NET MVC 以及 ASP.NET Core 中实现的 MVC 模式基础。接下来，你将创建解决方案和三个 ASP.NET Core 项目，这些项目将在本书剩余部分中逐步开发。第一个应用程序 `AutoLot.Api` 是一个 ASP.NET Core RESTful 服务，第二个是使用模型-视图-控制器模式的 ASP.NET Core Web 应用程序，最后一个则是使用 Razor 页面的 ASP.NET Core Web 应用程序。RESTful 服务作为 MVC 和 Razor 页面应用程序的可选后端，而你在本书前面构建的 `AutoLot.Dal` 和 `AutoLot.Models` 项目将作为所有应用程序的数据访问层。

在构建项目和解决方案之后，下一节将演示使用 Visual Studio 或 Visual Studio Code 运行和调试 ASP.NET Core 项目的多种方法。本章其余部分将探讨从 ASP.NET 延续到 ASP.NET Core 的许多功能，包括控制器和操作、路由、模型绑定和验证，以及过滤器。

## 回顾 ASP.NET MVC

ASP.NET MVC 框架基于模型-视图-控制器模式，为那些对 WebForms 感到沮丧的开发者提供了解决方案，WebForms 本质上是对 HTTP 的一种有漏洞的抽象。WebForms 旨在帮助客户端-服务器开发者转向 Web 开发，并且在这方面相当成功。然而，随着开发者对 Web 开发越来越熟悉，许多人希望更精确地控制渲染输出、消除视图状态，并遵循经过验证的 Web 应用程序设计模式。基于这些目标，ASP.NET MVC 应运而生。

## 介绍 MVC 模式

模型-视图-控制器（MVC）模式自 20 世纪 70 年代就已存在，最初是为 Smalltalk 语言创建的一种模式。该模式近年来重新兴起，在多种不同语言中都有实现，包括 Java（Spring 框架）、Ruby（Ruby on Rails）和 .NET（ASP.NET MVC）。

### 模型

*模型*是应用程序的数据。数据通常由普通的 CLR 对象（POCO）表示。视图模型由一个或多个模型组成，并针对数据的使用者进行专门塑造。理解模型和视图模型的一种方式是将它们与数据库表和数据库视图联系起来。

从学术角度讲，模型应该非常简洁，不包含验证或任何其他业务规则。从实用角度讲，模型是否包含验证逻辑或其他业务规则完全取决于所使用的语言和框架，以及具体的应用程序需求。例如，EF Core 包含许多数据注释，这些注释既可作为塑造数据库表的机制，也可作为 ASP.NET Core Web 应用程序中的验证手段。在本书（以及我的专业工作中），示例侧重于减少代码重复，将数据注释和验证放在最合理的位置。

### 视图

*视图*是应用程序的用户界面。视图接收命令并将这些命令的结果呈现给用户。视图应尽可能轻量，不实际处理任何工作，而是将所有工作交给控制器处理。视图通常强类型绑定到模型，尽管这不是必需的。

### 控制器

*控制器*是应用程序的大脑。控制器通过操作方法接收来自用户（通过视图）或客户端（通过 API 调用）的命令/请求，并进行适当处理。操作的结果随后返回给用户或客户端。控制器应保持轻量，并利用其他组件或服务来处理请求的细节。这有助于促进关注点分离，并提高可测试性和可维护性。

## ASP.NET Core 与 MVC 模式

ASP.NET Core 能够创建多种类型的 Web 应用程序和服务。其中两种选项是使用 MVC 模式的 Web 应用程序和 RESTful 服务。如果你使用过“经典”ASP.NET，那么它们分别类似于 ASP.NET MVC 和 ASP.NET Web API。MVC Web 应用程序和 API 应用程序类型共享模式中的“模型”和“控制器”部分，而 MVC Web 应用程序还实现了“视图”以完成 MVC 模式。

## ASP.NET Core 与 .NET Core

正如 Entity Framework Core 是对 Entity Framework 6 的完全重写，ASP.NET Core 也是对流行的 ASP.NET 框架的重写。重写 ASP.NET 并非易事，但为了消除对 `System.Web` 的依赖，这是必要的。消除这一依赖使得 ASP.NET 应用程序能够在 Windows 以外的操作系统以及 Internet 信息服务（IIS）以外的 Web 服务器上运行，包括自托管。这为 ASP.NET Core 应用程序使用一个跨平台、轻量、快速且开源的 Web 服务器 Kestrel 打开了大门。Kestrel 在所有平台上提供了统一的开发体验。

> **注意** Kestrel 最初基于 LibUV，但从 ASP.NET Core 2.1 开始，它现在基于托管套接字。

与 EF Core 一样，ASP.NET Core 作为一个完全开源的项目在 GitHub 上开发。

ASP.NET Core 是一个跨平台、开源的框架，用于构建现代云应用程序。它基于 [`github.com/aspnet`](https://github.com/aspnet) 开发。它也被设计为一个模块化的 NuGet 包系统。开发者只安装特定应用程序所需的功能，从而最小化应用程序的占用空间，减少开销，并降低安全风险。其他改进包括简化的启动、内置依赖注入、更清晰的配置系统以及可插拔的中间件。

## 第 30 章 ■ 介绍 ASP.NET Core

### 一个框架，多种用途

正如你将在本节后续章节中看到的，ASP.NET Core 有许多变化和改进。除了跨平台能力之外，另一个重要的变化是 Web 应用程序框架的统一。ASP.NET Core 将 ASP.NET MVC、ASP.NET Web API 和 Razor Pages 整合到一个开发框架中。

使用 ASP.NET（非 ASP.NET Core）框架开发 Web 应用程序和服务时，有几种选择，包括 WebForms、MVC、Web API、Windows Communication Foundation（WCF）和 WebMatrix。它们各有优缺点；有些密切相关，有些则完全不同。所有可用的选择意味着开发者必须了解每一种，以便为手头的任务选择合适的一个，或者只选择一个并希望得到最好的结果。

使用 ASP.NET Core，你可以构建使用 Razor Pages、Model-View-Controller 模式、RESTful 服务以及使用 Blazor WebAssembly 或 JavaScript 框架（如 Angular 和 React）的 SPA 应用程序。虽然 UI 渲染因 MVC、Razor Pages 和 JavaScript 框架之间的选择而异，但底层的服务器端开发框架在所有选择中都是相同的。Blazor WebAssembly 是一个客户端开发框架，不像其他 ASP.NET Core 应用程序类型那样具有服务器端组件。两个未延续到 ASP.NET Core 的先前选择是 WebForms 和 WCF。

> **注意** 随着所有独立的框架被整合到同一个屋檐下，ASP.NET MVC 和 ASP.NET Web API 的旧名称已正式退役。在本书中，我仍然将使用 Model-View-Controller 模式的 ASP.NET Core Web 应用程序称为 MVC 或基于 MVC 的应用程序，并将 ASP.NET RESTful 服务简称为 API 或 RESTful 服务。

### 创建和配置解决方案与项目

在深入探讨 ASP.NET Core 的一些主要概念之前，让我们构建将在后续章节中使用的解决方案和项目。ASP.NET Core 项目可以使用 Visual Studio 或命令行创建。接下来的两节将介绍这两种选项。

#### 使用 Visual Studio 2022

Visual Studio 的优势在于拥有 GUI，可以引导你完成创建解决方案和项目、添加 NuGet 包以及创建项目之间引用的过程。

##### 创建解决方案和项目

首先在 Visual Studio 中创建一个新项目。从“创建新项目”对话框中选择 C# 模板 `ASP.NET Core Web API`。在“配置你的新项目”对话框中，输入 `AutoLot.Api` 作为项目名称，输入 `AutoLot` 作为解决方案名称，如图 30-1 所示。

![图 30-1](img/index-1350_1.jpg)

![图 30-1](img/index-1350_2.jpg)

**图 30-1.** 创建 `AutoLot.Api` 项目和 `AutoLot` 解决方案

在附加信息屏幕上，选择 `.NET 6.0（长期支持）` 作为框架，并保持选中“配置为 HTTPS”和“启用 OpenAPI”复选框，如图 30-2 所示。然后点击创建。

> **注意** 最小 API 是 .NET 6 中的一个新特性，用于无需传统控制器和操作方法即可创建。本书将不涉及这些内容。

**图 30-2.** 选择 ASP.NET Core Web API 模板

![图 30-2](img/index-1351_1.png)

■ **注意** 热重载是 .NET 6 中的一项新功能，当进行非破坏性更改时，它会在应用运行时重新加载应用，从而减少开发过程中为查看更改而重启应用的次数。这取代了 .NET 5 中用于实现相同目标的 Razor 运行时编译。

现在，向解决方案中添加另一个 ASP.NET Core Web 应用程序。选择“ASP.NET Core Web 应用（模型-视图-控制器）”模板。将项目命名为 `AutoLot.Mvc`，然后确保选中 .NET Core 6.0，并勾选“为 HTTPS 配置”选项，如图 30-3 所示。

**图 30-3.** 配置基于 ASP.NET Core MVC 的 Web 应用程序模板

接下来，向解决方案中添加最后一个 ASP.NET Core Web 应用程序。选择“ASP.NET Core Web 应用”模板。将项目命名为 `AutoLot.Web`，然后确保选中 .NET Core 6.0（长期支持），并勾选“为 HTTPS 配置”选项，如图 30-4 所示。

![](img/index-1352_1.jpg)

第 30 章 ■ 介绍 ASP.NET Core

**图 30-4.** 配置基于 ASP.NET Core Razor 页面的 MVC Web 应用程序模板

最后，向项目中添加一个 C# 类库，并将其命名为 `AutoLot.Services`。

##### 添加 `AutoLot.Models` 和 `AutoLot.Dal`

该解决方案需要第 [23](https://doi.org/10.1007/978-1-4842-7869-7_23) 章中完成的完整数据访问层。你也可以使用第 [24](https://doi.org/10.1007/978-1-4842-7869-7_24) 章中的版本，但那一章完全是关于测试完成的数据访问层，并未对数据访问层项目进行任何更改。你可以将文件复制到当前解决方案目录中，也可以将它们保留在构建它们的位置。无论哪种方式，你都需要在解决方案资源管理器中右键单击解决方案名称，选择“添加” ➤ “现有项目”，然后导航到 `AutoLot.Models.csproj` 文件并选中它。对 `AutoLot.Dal` 项目重复此操作，选择 `AutoLot.Dal.csproj` 文件。

##### 添加项目引用

通过在解决方案资源管理器中右键单击项目名称，然后为每个项目选择“添加” ➤ “项目引用”，来添加以下项目引用。

`AutoLot.Api`、`AutoLot.Web` 和 `AutoLot.Mvc` 引用以下项目：

- `AutoLot.Models`

- `AutoLot.Dal`

- `AutoLot.Services`

`AutoLot.Services` 引用以下项目：

- `AutoLot.Models`

- `AutoLot.Dal`

第 30 章 ■ 介绍 ASP.NET Core

##### 添加 NuGet 包

需要额外的 NuGet 包来完成这些应用程序。

向 `AutoLot.Api` 项目添加以下包：

- `AutoMapper`

- `Microsoft.AspNetCore.Mvc.Versioning`

- `Microsoft.AspNetCore.Mvc.Versioning.ApiExplorer`

- `Microsoft.EntityFrameworkCore.Design`

- `Microsoft.EntityFrameworkCore.SqlServer`

- `Microsoft.VisualStudio.Web.CodeGeneration.Design`

- `Microsoft.VisualStudio.Threading.Analyzers`

- `System.Text.Json`

- `Swashbuckle.AspNetCore`

- `Swashbuckle.AspNetCore.Annotations`

- `Swashbuckle.AspNetCore.Swagger`

- `Swashbuckle.AspNetCore.SwaggerGen`

- `Swashbuckle.AspNetCore.SwaggerUI`

■ **注意** 在 ASP.NET Core 6.0 API 模板中，`Swashbuckle.AspNetCore` 已被引用。额外的 Swashbuckle 包提供了超越基本实现的功能。

向 `AutoLot.Mvc` 项目添加以下包：

- `AutoMapper`

- `System.Text.Json`

- `LigerShark.WebOptimizer.Core`

- `Microsoft.Web.LibraryManager.Build`

- `Microsoft.VisualStudio.Web.CodeGeneration.Design`

- `Microsoft.EntityFrameworkCore.Design`

- `Microsoft.EntityFrameworkCore.SqlServer`

- `Microsoft.VisualStudio.Threading.Analyzers`

向 `AutoLot.Web` 项目添加以下包：

- `AutoMapper`

- `System.Text.Json`

- `LigerShark.WebOptimizer.Core`

- `Microsoft.Web.LibraryManager.Build`

- `Microsoft.VisualStudio.Web.CodeGeneration.Design`

- `Microsoft.EntityFrameworkCore.Design`

- `Microsoft.EntityFrameworkCore.SqlServer`

- `Microsoft.VisualStudio.Threading.Analyzers`

向 `AutoLot.Services` 项目添加以下包：

- `Microsoft.Extensions.Hosting.Abstractions`

- `Microsoft.Extensions.Options`

• `Serilog.AspNetCore`

• `Serilog.Enrichers.Environment`

• `Serilog.Settings.Configuration`

• `Serilog.Sinks.Console`

• `Serilog.Sinks.File`

• `Serilog.Sinks.MSSqlServer`

• `System.Text.Json`

• `Microsoft.VisualStudio.Threading.Analyzers`

#### 使用命令行

如本书前面所示，可以使用命令行创建 .NET Core 项目和解决方案。

打开命令提示符，导航到希望放置解决方案的目录。

# 第 30 章 ■ ASP.NET Core 入门

> **注意** 列出的命令使用了 Windows 目录分隔符。如果你使用的是非 Windows 操作系统，请根据需要调整分隔符。此外，在将 `AutoLot.Dal` 和 `AutoLot.Models` 项目添加到解决方案时，这些命令使用了特定的目录路径，你需要根据项目的实际位置进行更新。

## 创建解决方案和添加现有项目

以下命令创建 `AutoLot` 解决方案，并使用与 Visual Studio 2022 中相同的选项，将现有的 `AutoLot.Models` 和 `AutoLot.Dal` 项目添加到解决方案中：

```
rem 创建解决方案
dotnet new sln -n AutoLot

rem 将 autolot dal 添加到解决方案，根据需要更新路径引用
dotnet sln AutoLot.sln add ..\Chapter_23\AutoLot.Models
dotnet sln AutoLot.sln add ..\Chapter_23\AutoLot.Dal
```

## 创建 AutoLot.Services 项目

创建 `AutoLot.Services` 项目，将其添加到解决方案，并添加 NuGet 包和项目引用。

```
rem 为应用程序服务创建类库并将其添加到解决方案
dotnet new classlib -lang c# -n AutoLot.Services -o .\AutoLot.Services -f net6.0
dotnet sln AutoLot.sln add AutoLot.Services

dotnet add AutoLot.Services package Microsoft.Extensions.Hosting.Abstractions
dotnet add AutoLot.Services package Microsoft.Extensions.Options
dotnet add AutoLot.Services package Serilog.AspNetCore
dotnet add AutoLot.Services package Serilog.Enrichers.Environment
dotnet add AutoLot.Services package Serilog.Settings.Configuration
dotnet add AutoLot.Services package Serilog.Sinks.Console
dotnet add AutoLot.Services package Serilog.Sinks.File
dotnet add AutoLot.Services package Serilog.Sinks.MSSqlServer
dotnet add AutoLot.Services package System.Text.Json
dotnet add AutoLot.Services package Microsoft.VisualStudio.Threading.Analyzers

rem 根据需要更新路径引用
dotnet add AutoLot.Services reference ..\Chapter_23\AutoLot.Models
dotnet add AutoLot.Services reference ..\Chapter_23\AutoLot.Dal
```

## 创建 AutoLot.Api 项目

创建 `AutoLot.Api` 项目，将其添加到解决方案，并添加 NuGet 包和项目引用。

```
dotnet new webapi -lang c# -n AutoLot.Api -au none -o .\AutoLot.Api -f net6.0
dotnet sln AutoLot.sln add AutoLot.Api

dotnet add AutoLot.Api package AutoMapper
dotnet add AutoLot.Api package Swashbuckle.AspNetCore
dotnet add AutoLot.Api package Swashbuckle.AspNetCore.Annotations
dotnet add AutoLot.Api package Swashbuckle.AspNetCore.Swagger
dotnet add AutoLot.Api package Swashbuckle.AspNetCore.SwaggerGen
dotnet add AutoLot.Api package Swashbuckle.AspNetCore.SwaggerUI
dotnet add AutoLot.Api package Microsoft.VisualStudio.Web.CodeGeneration.Design
dotnet add AutoLot.Api package Microsoft.EntityFrameworkCore.Design
dotnet add AutoLot.Api package Microsoft.EntityFrameworkCore.SqlServer
dotnet add AutoLot.Api package Microsoft.VisualStudio.Threading.Analyzers
dotnet add AutoLot.Api package System.Text.Json
dotnet add AutoLot.Api package Microsoft.AspNetCore.Mvc.Versioning
dotnet add AutoLot.Api package Microsoft.AspNetCore.Mvc.Versioning.ApiExplorer

rem 添加项目引用
rem 根据需要更新路径引用
dotnet add AutoLot.Api reference ..\Chapter_23\AutoLot.Dal
dotnet add AutoLot.Api reference ..\Chapter_23\AutoLot.Models
dotnet add AutoLot.Api reference AutoLot.Services
```

## 创建 AutoLot.Mvc 项目

创建 `AutoLot.Mvc` 项目，将其添加到解决方案，并添加 NuGet 包和项目引用。

```
dotnet new mvc -lang c# -n AutoLot.Mvc -au none -o .\AutoLot.Mvc -f net6.0
dotnet sln AutoLot.sln add AutoLot.Mvc

rem 添加包
dotnet add AutoLot.Mvc package AutoMapper
dotnet add AutoLot.Mvc package System.Text.Json
dotnet add AutoLot.Mvc package LigerShark.WebOptimizer.Core
dotnet add AutoLot.Mvc package Microsoft.Web.LibraryManager.Build
dotnet add AutoLot.Mvc package Microsoft.EntityFrameworkCore.Design
dotnet add AutoLot.Mvc package Microsoft.EntityFrameworkCore.SqlServer
dotnet add AutoLot.Mvc package Microsoft.VisualStudio.Threading.Analyzers
dotnet add AutoLot.Mvc package Microsoft.VisualStudio.Web.CodeGeneration.Design

rem 添加项目引用
rem 根据需要更新路径引用
dotnet add AutoLot.Mvc reference ..\Chapter_23\AutoLot.Models
dotnet add AutoLot.Mvc reference ..\Chapter_23\AutoLot.Dal
dotnet add AutoLot.Mvc reference AutoLot.Services
```

## 创建 AutoLot.Web 项目

最后，创建 `AutoLot.Web` 项目，将其添加到解决方案中，添加 NuGet 包，并添加项目引用。

```
dotnet new webapp -lang c# -n AutoLot.Web -au none -o .\AutoLot.Web -f net6.0
dotnet sln AutoLot.sln add AutoLot.Web

rem 添加包
dotnet add AutoLot.Web package AutoMapper
dotnet add AutoLot.Web package System.Text.Json
dotnet add AutoLot.Web package LigerShark.WebOptimizer.Core
```

`dotnet add AutoLot.Web package Microsoft.Web.LibraryManager.Build`

`dotnet add AutoLot.Web package Microsoft.EntityFrameworkCore.SqlServer`

`dotnet add AutoLot.Web package Microsoft.EntityFrameworkCore.SqlServer.Design`

`dotnet add AutoLot.Web package Microsoft.VisualStudio.Web.CodeGeneration.Design`

`dotnet add AutoLot.Web package Microsoft.VisualStudio.Threading.Analyzers`

`rem 添加项目引用`

`rem 根据需要更新路径引用`

`dotnet add AutoLot.Web reference ..\Chapter_23\AutoLot.Models`

`dotnet add AutoLot.Web reference ..\Chapter_23\AutoLot.Dal`

`dotnet add AutoLot.Web reference AutoLot.Services`

至此，使用命令行的设置就完成了。你可能已经注意到，只要不需要借助 Visual Studio 的图形界面，这种方式效率要高得多。

> `注意` 在撰写本文时，Visual Studio 创建的项目文件使用嵌套命名空间，而 CLI 工具创建的文件则使用文件范围命名空间。

### 更新 Entity Framework Core 包引用

回顾 EF Core 章节的内容，为了清除临时表，必须修改 `Microsoft.EntityFrameworkCore.Design` 包引用。将 `AutoLot.Api`、`AutoLot.Mvc` 和 `AutoLot.Web` 项目文件中的引用更新为以下内容：

```
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="6.0.0">
  <PrivateAssets>all</PrivateAssets>
  <!--<IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>-->
</PackageReference>
```

### 为所有项目禁用可为空引用类型

现在，通过将每个项目文件的 `PropertyGroup` 更新为以下内容来禁用可为空引用类型：

```
<PropertyGroup>
  <TargetFramework>net6.0</TargetFramework>
  <Nullable>disable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

### 在每个项目中创建 `GlobalUsing.cs` 类

最后的设置步骤是，在每个项目的根文件夹中添加一个名为 `GlobalUsings.cs` 的文件，并清除所有自动生成的代码。这些文件将用于存放每个项目的 `using` 语句。

## 运行 ASP.NET Core 应用程序

早期版本的 ASP.NET Web 应用程序始终使用 IIS（或 IIS Express）运行。而在 ASP.NET Core 中，应用程序通常使用 Kestrel Web 服务器运行，并可通过 Kestrel 与其他 Web 服务器（如 IIS、Apache、Nginx 等）之间的反向代理来使用这些服务器。这种从必须使用 IIS 到允许使用其他 Web 服务器的转变，不仅改变了部署模型，也改变了开发的可能性。

在开发过程中，你现在可以通过以下方式运行应用程序：

- 从 Visual Studio 中，使用 Kestrel 或 IIS Express

- 从命令提示符中使用 .NET CLI，通过 Kestrel 运行

- 从 Visual Studio Code 的“运行”菜单中，使用 Kestrel

- 从 Visual Studio Code 的终端窗口中使用 .NET CLI 和 Kestrel

使用上述任一选项时，应用程序的端口和环境都通过一个文件进行配置。

##### 排版后的文本

位于 `Properties` 文件夹下的 `named launchsettings.json`。此处列出 `AutoLot.Mvc` 项目的 `launchsettings.json` 文件以供参考（`IIS Express` 和 `AutoLot.Mvc` 配置文件的端口会有所不同）：

```
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:42788",
      "sslPort": 44375
    }
  },
  "profiles": {
    "AutoLot.Mvc": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "https://localhost:5001;http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

## 使用 Visual Studio

第一个配置文件定义了使用 Kestrel 作为 Web 服务器时的设置。Kestrel 配置文件在创建时始终以项目名称命名（例如 `AutoLot.Mvc`），但可以更改为其他任何名称。`iisSettings` 部分和 `IIS Express` 配置文件共同定义了使用 IIS Express 作为 Web 服务器运行应用程序时的设置。需要注意的最重要的设置是 `applicationUrl`（它也定义了端口）和 `environmentVariables` 块（它定义了调试时要使用的环境变量）。此部分中定义的任何环境变量都会覆盖同名的用户或计算机环境设置。

Visual Studio 中的 `Run` 命令允许选择 Kestrel 或 IIS Express 配置文件，如图 30-5 所示。选择配置文件后，你可以通过按 `F5`（调试模式）、按 `Ctrl+F5`（与“调试”菜单中的“开始执行(不调试)”相同）或单击绿色运行箭头（与“调试”菜单中的“开始调试”相同）来运行项目。在 .NET 6 和 Visual Studio 2022 中，Kestrel 配置文件被设置为默认配置文件。

**图 30-5.** 可用的 Visual Studio 调试配置文件

> `注意：` 还可以选择创建其他配置文件，例如使用 WSL（适用于 Linux 的 Windows 子系统）运行。本书不涉及此功能，但如果你有兴趣了解更多，有一本关于此主题的书，名为 *Pro Windows Subsystem for Linux* (https://link.springer.com/book/10.1007/978-1-4842-6873-5z)。

## 使用 Visual Studio Code

要从 Visual Studio Code 运行项目，请打开解决方案所在的文件夹。当你按 `F5`（或单击“运行”）时，VS Code 会提示你选择要使用的运行时（选择 .NET 6+ 和 .NET Core）以及要运行的项目（`AutoLot.Api`、`AutoLot.Web` 或 `AutoLot.Mvc`）。然后，它将创建一个运行配置并将其放置在名为 `launch.json` 的文件中。启动设置只需在第一次配置。一旦文件存在，你就可以自由地运行/调试应用程序，而无需再次进行选择。Visual Studio Code 在运行应用程序时使用 Kestrel 配置文件。

## 使用命令行或终端窗口

从命令行运行 ASP.NET Core 应用程序与你在这本书中看到的任何其他 .NET 应用程序相同。只需导航到应用程序的`.csproj`文件所在的目录，然后输入以下命令：

```
dotnet run
```

这将使用 Kestrel 配置文件启动你的应用程序。要结束该进程，请按`Ctrl+C`。

## 调试时更改代码

当使用`dotnet run`从命令行运行时，可以更改应用程序项目中的代码，但这些更改不会反映在正在运行的应用程序中。要使更改反映在正在运行的应用程序中，请输入以下命令：

```
dotnet watch
```

此命令在启用热重载的情况下运行。热重载是 .NET 6 中的一个新功能，它尝试...

当文件发生更改时，实时重新加载你的应用程序。这比 .NET 5 的`dotnet watch run`命令有了巨大改进，后者在文件监视器检测到更改时会重启整个应用程序。

并非所有更改都能实时重新加载，有些更改确实需要重启应用程序。如果需要重启，系统会提示你重启应用程序。如果提示未出现，你可以通过在终端窗口中按`Ctrl+R`强制重新加载。要取消应用程序，请按`Ctrl+C`。

使用 Visual Studio 2022 或 Visual Studio Code 进行调试时，热重载功能同样可用。

## 调试 ASP.NET Core 应用程序

从 Visual Studio 或 Visual Studio Code 运行应用程序时，调试功能按预期工作。

从命令行运行时，必须先附加到正在运行的进程，然后才能调试应用程序。

![](img/index-1360_1.jpg)

### 使用 Visual Studio 附加

启动应用程序（使用`dotnet run`或`dotnet watch run`）后，在 Visual Studio 中选择`调试 ➤ 附加到进程`。当`附加到进程`对话框出现时，按应用程序名称筛选进程，如图 30-6 所示。

`图 30-6.` 在 Visual Studio 中附加到正在运行的应用程序以进行调试

一旦附加到正在运行的进程，你就可以在 Visual Studio 中设置断点，调试功能按预期工作。当你附加到正在运行的进程时，热重载功能已启用，因此编辑并继续的体验正在改善，尽管尚未达到 .NET 框架先前版本的水平。

### 使用 Visual Studio Code 附加

启动应用程序（使用`dotnet run`或`dotnet watch run`）后，通过单击 VS Code 中的绿色运行箭头，选择`.NET Core Attach`而不是`.NET Core Launch (web)`，如图 30-7 所示。

![](img/index-1361_1.jpg)

`图 30-7.` 在 Visual Studio Code 中附加到正在运行的应用程序以进行调试

单击`运行`按钮后，系统会提示你选择要附加的进程。选择你的应用程序。现在你可以按预期设置断点。

## 更新 AutoLot.Api 和 AutoLot.Web 的 Kestrel 端口

你可能已经注意到，`AutoLot.Api`、`AutoLot.Web`和`AutoLot.Mvc`为 IIS Express 和 Kestrel 配置文件指定了不同的端口。无需记住每个随机分配的端口，请按如下方式更新所有项目设置：

```json
//AutoLot.Mvc launchSettins.json
"AutoLot.Mvc": {
    "commandName": "Project",
    "launchBrowser": true,
    "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
    },
    "applicationUrl": "https://localhost:5001;http://localhost:5000",
    "dotnetRunMessages": true
},
```

```json
//AutoLot.Api launchSettins.json
"AutoLot.API": {
    "commandName": "Project",
    "dotnetRunMessages": true,
    "launchBrowser": true,
    "launchUrl": "swagger",
    "applicationUrl": "https://localhost:5011;http://localhost:5010",
    "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
    }
},
```

```json
//AutoLot.Web launchSettins.json
"AutoLot.Web": {
    "commandName": "Project",
    "dotnetRunMessages": true,
    "launchBrowser": true,
    "applicationUrl": "https://localhost:5021;http://localhost:5020",
    "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
    }
},
```

## ASP.NET Core 中的 MVC/Web API 概念

许多促使开发者使用 ASP.NET MVC 和 ASP.NET Web API 的设计目标和功能在 ASP.NET Core 中仍然得到支持（并有所改进）。以下列出其中一部分（并非全部）：

- 约定优于配置

- 控制器和操作

- 更清晰的目录结构

- 模型绑定

- 模型验证

- 路由

- 过滤器

- 布局和 Razor 视图

这些内容将在接下来的章节中介绍，布局和 Razor 视图除外，它们将在后面的章节中介绍。

> **注意：** 基于 Razor 页面的应用程序是 ASP.NET Core 中的新特性，但本节介绍的许多概念也适用于这种新的应用程序类型。基于 Razor 页面的应用程序将在下一章正式介绍。