# 2. .NET Core 的新时代

在过去十年中，开源开发模式因其能够通过向公众提供免费许可来改变和改进软件产品的能力，获得了显著的采用和巨大的增长。由于世界各地的人们能够协作并从开源代码中创造新产品，软件开发中的构思和创新过程正处于顶峰。

微软向开源世界的迈进始于两年前。其在 2016 年底加入 Linux 基金会，展示了其对开源社区的坚定承诺。微软的努力——在 Azure 平台上适配 Linux、在 Windows 上运行 Bash、使 Visual Studio 和 VS Code 等开发者 IDE 可在多种操作系统上使用、以及实现与 Linux 上 SQL Server 的兼容性——对开源社区产生了非凡的影响，并为创建现代框架和工具提供了机会。到目前为止，微软将其 .NET Framework 开源的决策是软件行业的游戏规则改变者，而 .NET Core 则是其开源之旅的启动器。

在本章中，你将了解 .NET Core 和 ASP.NET Core 的关键特性，特别是这些框架与其前身相比所提供的优势。我们将创建一个 ASP.NET Core 项目，该项目将作为汽车服务中心应用程序的基线版本。你将了解重要的项目工件。你还将了解如何通过 `Appsettings.json` 文件设置汽车服务中心 Web 项目的配置。最后，我们将通过探索 ASP.NET Core 框架提供的新依赖注入系统来结束本章。

## .NET Core 简介

.NET Core 是一个由微软和 .NET 社区在 GitHub 上共同维护的开源开发平台，隶属于 .NET 基金会。（.NET 基金会是一个独立组织，支持围绕 .NET 生态系统的开源开发与协作。）

.NET Core 具备以下主要特性：

*   **跨平台**：可在 Windows、macOS 和 Linux 上运行。如果应用程序需要跨多个平台运行，.NET Core 是微软框架中的不二之选。

*   **兼容性**：.NET Core 通过 .NET Standard 库与 .NET Framework、Xamarin 和 Mono 兼容。

*   **开源**：.NET Core 平台采用 MIT 和 Apache 2 许可证开源。

*   **模块化设计**：在 .NET Core 中，一切都是包。与以往获取所有内容（即使应用程序不需要）不同，我们只需获取所需的包。所有包依赖项都可以从 NuGet 获取。

*   **命令行式开发**：.NET Core 专为命令行界面（CLI）设计。它提供了在所有受支持平台上均可使用的命令行工具，使开发者能够在开发和生产机器上通过最小化安装来构建和测试应用程序。

*   **容器支持**：.NET Core 默认支持 Docker 等容器技术。

*   **性能**：.NET Core 旨在为应用程序提供卓越的性能和高可扩展性。

*   **面向微服务的设计**：.NET Core 专为支持微服务而构建，并能轻松与使用 .NET Framework 或 Java 等其他技术构建的微服务协同工作。

*   **应用程序级别的并行支持**：.NET Core 支持在同一台机器上轻松并行安装不同版本。这使我们能够在同一台服务器上运行多个服务，并针对不同版本的 .NET Core。

*   **微软支持**：.NET Core 由微软提供支持。

注意

组织在选择使用 .NET Core 而非 .NET Framework 之前，应进行仔细的研究和分析。

截至目前，.NET Core 是 .NET Framework 的一个子集，并非所有 .NET Framework API 都已移植到 .NET CoreFX 库中。

.NET Core 不支持所有工作负载，例如 ASP.NET Web Forms 或 WPF。

.NET Core 相对较新，大多数第三方 NuGet 包和平台尚不支持 .NET Core。

图 2-1 展示了 .NET 生态系统。

![A448765_1_En_2_Fig1_HTML.jpg](img/A448765_1_En_2_Fig1_HTML.jpg)

图 2-1.

.NET 生态系统架构

在此架构图中，最底层对应的是语言及其编译器、运行时组件（例如 JIT 和垃圾回收器），以及构建任何 .NET 应用程序所需的构建和 CLI 工具。

在该层之上，是 .NET Standard 库，它是一套 .NET API 规范，为每个 .NET 运行时提供了统一的底层实现契约。在传统的 .NET 系统中，这一层包含了 `mscorlib.dll` 中的大部分 API。如果应用程序代码针对某个 .NET Standard 版本，则该应用程序保证能在任何实现该版本的 .NET 运行时上运行。

最顶层由 .NET 生态系统的各种运行时组成（例如 .NET Core、.NET Framework 和用于 Xamarin 的 Mono）。.NET Core 运行时支持 ASP.NET Core 和通用 Windows 平台（UWP）工作负载。类似地，传统的 .NET Framework 运行时支持 ASP.NET、WPF 和 Windows Forms。Mono 运行时被 Xamarin 用于构建面向 Android 和 iOS 平台的跨平台移动应用程序。

## ASP.NET Core 简介

ASP.NET Core 是一个用于构建现代 Web 应用程序的全新、开源、跨平台框架。它从头开始设计，旨在赋能 Web、物联网、云和移动服务应用程序。如图 2-2 所示，ASP.NET Core 应用程序的另一个主要优势是它能够运行在 .NET Core 或完整的 .NET Framework 上。ASP.NET Core 采用模块化设计，并通过 NuGet 包驱动，因此我们无需容纳所有不需要的引用，只需获取应用程序所需的包即可。

![A448765_1_En_2_Fig2_HTML.jpg](img/A448765_1_En_2_Fig2_HTML.jpg)

图 2-2.

ASP.NET Core 与 .NET Framework 和 .NET Core 的兼容性

与传统的基于 .NET Framework 的 ASP.NET 框架相比，ASP.NET Core 提供了以下基础性的改进和能力：

*   **开源**：ASP.NET Core 采用 Apache 2 许可证开源。

*   **跨平台支持**：ASP.NET Core 应用程序可以在 Windows、macOS 和 Linux 上开发和运行。

*   **统一的 MVC 和 Web API 方法**：在 ASP.NET Core 中，MVC 和 Web API 都通过统一的对象模型驱动。单个命名空间同时服务于 MVC 和 Web API，消除了旧版 ASP.NET 中的混淆。

*   **轻量级 HTTP 请求管道**：与之前版本的 ASP.NET 相比，ASP.NET Core 移除了大部分不必要的开销，从而形成了轻量级的 HTTP 管道。我们可以通过使用框架提供的默认中间件或自定义开发的中间件来构建 HTTP 管道。

*   **模块化设计**：从 ASP.NET Core 开始，无需在项目中管理任何不需要的包或引用（没有 `System.Web.dll`）。我们只需获取应用程序所需的那些引用。事实上，ASP.NET Core 本身就是一个 NuGet 包。

*   **与客户端框架集成**：ASP.NET Core 应用程序可以轻松与 AngularJS、KnockoutJS、Gulp、Grunt 和 Bower 等客户端框架集成。

*   **性能提升**：ASP.NET Core 的模块化设计和轻量级 HTTP 管道提供了卓越的性能。

*   **依赖注入**：ASP.NET Core 默认支持依赖注入。

*   **云就绪解决方案**：ASP.NET Core 解决方案通过简单的配置系统针对云兼容性进行了优化。

*   **可在 .NET Framework 和 .NET Core 上运行**：ASP.NET Core 应用程序可以在 .NET Framework 和 .NET Core 运行时上运行。我们可以灵活地使用 .NET Core 中尚不可用的传统 .NET Framework API。如果应用程序针对 .NET Core 运行时，它可以支持服务器上所有可用的 .NET Core 版本。

*   **托管**：易于自托管 ASP.NET Core 应用程序。它也支持 IIS 托管。

*   **工具支持**：ASP.NET Core 应用程序可以使用 Visual Studio Code、Visual Studio IDE 或 .NET Core CLI 构建。这些新工具在构建、发布和创建 Docker 容器方面提高了开发者的生产力。

从开发角度来看，ASP.NET Core 引入了许多新功能和突破性变化。其中一些功能如下。

*   ASP.NET Core Visual Studio 项目文件是以全新格式从头重写的。

*   ASP.NET Core 中没有 `Global.asax` 或应用程序启动事件。HTTP 管道的所有配置和精简工作均在 `Startup.cs` 类中完成。

# ASP.NET Core 应用程序特性

*   在 ASP.NET Core 应用程序中编写自定义中间件非常容易。
*   ASP.NET Core 应用程序是一个纯控制台应用程序。它在 `Program.cs` 文件中有一个应用程序主入口点。
*   ASP.NET Core 使用专为其设计的 Kestrel 服务器。
*   静态内容（例如 JavaScript、样式表和图像）现在放置在 ASP.NET Core 应用程序的 `wwwroot` 文件夹下。
*   捆绑和压缩通过 `bundleconfig.json` 文件实现。
*   Roslyn 编译器用于内存编译。
*   标签助手和视图组件促进了更健壮、可重用的服务器端 HTML 生成。
*   默认支持依赖注入，可以管理各种对象生命周期范围。
*   基于属性的路由支持新的控制器和操作令牌。
*   基于 `Appsettings.json` 的配置。
*   新的 `_ViewImports.cshtml` 文件，可以作为不同视图中所有命名空间的公共位置。
*   新的过滤器类型以及对过滤器执行的更好控制。
*   创建和管理单元测试更加容易。
*   使用用户机密管理开发机器上安全信息的新方法。
*   更好地支持不同的缓存提供程序。
*   使用 Entity Framework Core 进行数据访问。
*   使用 ASP.NET Core Identity 可以轻松配置身份验证和授权。
*   国际化、日志记录和异常处理的新改进。

> **注意**
> 我们将在后续章节中介绍这些 ASP.NET Core 特性中的大部分内容。

## .NET Core 和 ASP.NET Core 的版本与路线图

.NET Core 和 ASP.NET Core 的开发正在以严谨的步伐进行。这种快速开发的原因有很多；因为 .NET Core 是一个相对较新的市场产品，大量工作致力于稳定框架并添加新特性和 API。同时，.NET Core 是开源的，并且必须将其覆盖范围扩展到多个操作系统发行版。

> **注意**
> 我撰写本节的主要目的是帮助您理解 .NET Core 的快速发布节奏，并让您熟悉其未来版本的方向。.NET Core 的完整发布历史以及发布说明可以在 [`https://github.com/dotnet/core/blob/master/release-notes/README.md`](https://github.com/dotnet/core/blob/master/release-notes/README.md) 找到。

.NET Core 有三个主要版本：1.0、1.1 和 2.0。.NET Core 1.0 和 .NET Core 1.1 之间的主要区别在于支持新的操作系统发行版以及随新的 .NET Standard 添加的一组新 API。这两个版本的 .NET Core 都支持并行安装和采用。.NET Core 2.0 以 .NET Standard 2.0 为目标，后者拥有超过 32,000 个 API。.NET Core 2 引入了一种使用 Razor 开发页面的新开发模型，这消除了对 ASP.NET 控制器的依赖。.NET Core 2.0 还有许多其他性能改进。

发布 .NET Core 新版本的快速节奏不仅为开发人员提供了新 API 集的灵活性，还让他们经历了过山车般的体验，原因如下：

*   .NET Core 的初始版本并未涵盖 .NET Framework API 的详尽列表。
*   与常规的 .NET Framework 开发相比，VS 工具的功能并不完全丰富。
*   .NET 项目系统发生了重大变化，例如从基于 `Project.json` 的方法转向基于 `csproj` 的方法。
*   不同版本的 .NET Core 支持不同的操作系统发行版。

与 .NET Core 类似，ASP.NET Core 的版本也随着时间的推移显著改进。以下是 ASP.NET Core 2.0 中的一些主要变化：

*   支持 .NET Standard 2.0。
*   `Microsoft.AspNetCore.All` 元包，它将包含构建 ASP.NET Core 应用程序所需的所有包。
*   支持 .NET Core 2.0 运行时存储和发布期间的自动 Razor 视图预编译。
*   Kestrel 服务器的性能改进。
*   ASP.NET Core Identity 的新改进。
*   对配置、缓存、Razor、诊断和日志记录的增强。

开发人员应关注 .NET Core 和 ASP.NET Core 的 GitHub 仓库以了解新变化，并应提前规划开发策略。为即将发布的版本做规划的一种方法是熟悉 .NET Core SDK 的每日构建（它提供最新的 .NET Core 运行时）和 MyGet 包（同样，这些是包的每日构建，而 NuGet 托管稳定版本），并进行概念验证，以了解后续版本中将包含哪些内容。

> **注意**
> 每个开发人员都应该意识到，使用每日构建可能会导致应用程序出现意外行为。VS 工具或 .NET Core CLI 可能会出现瓶颈。开发环境中可能会出现偶发行为，这可能需要卸载并重新安装稳定的 SDK 版本和 VS 工具。

尽管有起有落，但 .NET Core 和 ASP.NET Core 的最新版本都非常稳定，支持众多操作系统发行版，并提供了详尽的 API 集。当前版本得到了 Visual Studio 2017 和 .NET Core CLI 的强大工具支持。

## 创建汽车服务中心应用程序

在本节中，我们将创建一个 ASP.NET Core Web 应用程序，它将作为我们汽车服务中心应用程序的基础解决方案。

要开始使用 ASP.NET Core 应用程序，我们需要在本地计算机上安装 .NET Core SDK。

默认情况下，.NET Core SDK 会随 VS 2017 一起安装。我们可以检查 .NET Core SDK 版本，如图 2-3 所示。

![A448765_1_En_2_Fig3_HTML.jpg](img/A448765_1_En_2_Fig3_HTML.jpg)

图 2-3. `dotnet` 版本

```
dotnet --version
```

> **注意**
> .NET Core SDK 的新版本会定期发布。通过从 [`www.microsoft.com/net/download/core`](https://www.microsoft.com/net/download/core) 下载来安装新版本。下载 x64 版本的 Windows Installer，如图 2-4 所示。

![A448765_1_En_2_Fig4_HTML.jpg](img/A448765_1_En_2_Fig4_HTML.jpg)

图 2-4. .NET Core 下载（撰写本文时）

检查图 2-5 和 2-6 中所示的 `dotnet new` 命令的示例用法。

```
dotnet new --help
```

> **注意**
> 首次运行将填充本地包缓存以提高性能。

![A448765_1_En_2_Fig5_HTML.jpg](img/A448765_1_En_2_Fig5_HTML.jpg)

图 2-5. `dotnet new` 命令用法

![A448765_1_En_2_Fig6_HTML.jpg](img/A448765_1_En_2_Fig6_HTML.jpg)

图 2-6. `dotnet new` 命令用法

打开 VS 2017。创建一个名为 `ASC.Solution` 的新解决方案，如图 2-7 所示。

![A448765_1_En_2_Fig7_HTML.jpg](img/A448765_1_En_2_Fig7_HTML.jpg)

图 2-7. 新的 Visual Studio 解决方案

在我们创建的解决方案中，创建一个名为 `ASC.Web` 的新 ASP.NET Core Web 应用程序项目（右键单击解决方案并选择添加新项目，如图 2-8 所示）。

![A448765_1_En_2_Fig8_HTML.jpg](img/A448765_1_En_2_Fig8_HTML.jpg)

图 2-8. 在 Visual Studio 中新建 ASP.NET Core 项目

单击确定。将出现一个弹出窗口，如图 2-9 所示，允许用户选择 ASP.NET Core 框架版本和 Web 模板。确保选择 ASP.NET Core 1.1 作为框架，并选择 Web 应用程序模板。

![A448765_1_En_2_Fig9_HTML.jpg](img/A448765_1_En_2_Fig9_HTML.jpg)

图 2-9. ASP.NET Core 框架版本和模板

单击更改身份验证按钮以访问更改身份验证对话框。将身份验证模式从“无”更改为“个人用户账户”，如图 2-10 所示。然后单击确定。

![A448765_1_En_2_Fig10_HTML.jpg](img/A448765_1_En_2_Fig10_HTML.jpg)

图 2-10. 更改 ASP.NET Core 项目的身份验证

确保所有设置正确后，单击确定，VS 2017 将创建如图 2-11 所示的 Web 项目。

![A448765_1_En_2_Fig11_HTML.jpg](img/A448765_1_En_2_Fig11_HTML.jpg)

图 2-11.

ASP.NET Core 项目

要运行 Web 应用程序，请从 VS 2017 标准菜单中单击 IIS Express，如图 2-12 所示。

![A448765_1_En_2_Fig12_HTML.jpg](img/A448765_1_En_2_Fig12_HTML.jpg)

图 2-12.

调试 ASP.NET Core 项目

应用程序将执行并在默认浏览器中打开，如图 2-13 所示。

![A448765_1_En_2_Fig13_HTML.jpg](img/A448765_1_En_2_Fig13_HTML.jpg)

图 2-13.

从 VS 运行的 ASP.NET Core 应用程序的索引页面

注意

也可以使用 .NET Core CLI 创建 Web 应用程序项目。

要使用 .NET Core CLI 创建项目，我们需要按顺序执行以下命令（确保以管理员身份运行 CMD）：

```
mkdir ASC.Solution
cd ASC.Solution
dotnet new sln --name ASC.Solution
dotnet new mvc --name ASC.Web --framework netcoreapp1.1 --auth Individual
dotnet sln add ASC.Web\ASC.Web.csproj
```

这里我们创建一个目录并将其设置为命令提示符的工作目录。然后，使用 .NET Core CLI，我们创建一个空白解决方案和一个 ASP.NET Core Web 项目，该项目使用 MVC 模板、ASP.NET Core 1.1 框架，并将身份验证模式设置为“个人”。最后，将 Web 项目添加到解决方案文件中，如图 2-14 所示。

![A448765_1_En_2_Fig14_HTML.jpg](img/A448765_1_En_2_Fig14_HTML.jpg)

图 2-14.

使用 .NET Core CLI 创建 ASP.NET Core 项目

要运行应用程序，我们需要执行以下命令：

```
cd ASC.Web
dotnet restore
dotnet build
dotnet run
```

首先，我们需要从 `nuget.org` 还原所有依赖项；这是一次性活动，用于解析所有依赖项。然后，我们构建应用程序以确保没有错误。最后，我们运行应用程序，如图 2-15 所示。

![A448765_1_En_2_Fig15_HTML.jpg](img/A448765_1_En_2_Fig15_HTML.jpg)

图 2-15.

还原、构建和运行 ASP.NET Core 应用程序

导航到 `http://localhost:5000`，您应该会看到我们的应用程序已启动并正在运行。

注意

默认情况下，.NET Core CLI 总是在端口 5000 上运行应用程序。要更改默认端口，请按照 [`www.intstrings.com/ramivemula/articles/jumpstart-40-change-default-5000-port-of-dotnet-run-command/`](http://www.intstrings.com/ramivemula/articles/jumpstart-40-change-default-5000-port-of-dotnet-run-command/) 上的教程进行操作。

## 理解 ASP.NET Core Web 项目工件

与以前版本的 .NET Framework 相比，.NET Core 项目系统是一次重写。在新的 .NET Core 项目系统中，尤其是在 ASP.NET Core 项目中，我们添加了许多新文件（例如 `bundleconfig.json` 和 `Program.cs`），并移除了旧文件（例如 `Global.asax`）。在本节中，我们将揭开 ASP.NET Core Web 应用程序项目结构的神秘面纱，以便您了解每个工件的重要性和相关性。

### 依赖项

`Dependencies` 节点显示项目的所有依赖项。这些依赖项分为客户端 Bower 依赖项、NuGet 包依赖项和实际的 .NET Core 框架。首次创建和加载项目时，所有依赖项都将被还原。每当 `csproj` 文件发生更改时，依赖项将自动还原。

### 属性和 launchSettings.json

此节点包含用于启动项目的配置文件。通常，对于 Web 项目，我们有基于 IIS Express 和 .NET Core CLI 的可执行配置文件。Properties 节点可用于维护 Web 服务器设置，例如启用身份验证。可以通过双击 Properties 节点来设置项目特定的环境变量。对项目设置的任何更改都将保存到 `launchSettings.json` 文件中。

### wwwroot

`wwwroot` 文件夹包含项目的所有静态文件。这些文件包括 HTML、图像、JavaScript 和 CSS 文件。这些文件将直接提供给用户。自定义 JQuery 文件将放入 `js` 文件夹，所有 JQuery 库文件将放入 `lib` 文件夹。

### Controllers

`Controllers` 文件夹将包含 ASP.NET Core 项目中的所有 MVC/Web API 控制器。这与传统的 ASP.NET MVC 4 项目相同。

### Data

`Data` 文件夹将包含与 Entity Framework 数据库上下文和迁移相关的所有代码文件。

注意

由于在创建项目时使用了个人身份验证模式，因此 Data 文件夹是使用所需的 ASP.NET Core Identity 表和迁移创建的。在本书的过程中，我们将把实现更改为 Azure 表存储。

### Models

所有 Web 应用程序视图模型都放置在此文件夹中。视图模型通常由视图用于显示数据和提交数据。

### 服务

默认情况下，所有自定义接口和业务逻辑都将在此文件夹中创建。

注意

我们不会使用 `Services` 文件夹来存放业务逻辑。相反，我们会为业务和数据存储操作创建单独的类库。

### 视图

`Views` 文件夹存放所有 `cshtml` 文件。它遵循与传统 ASP.NET MVC 4 项目相同的约定，即将与控制器对应的视图放在与该控制器同名的文件夹下。此外，此文件夹在 `Shared` 文件夹中存放共享视图（例如分部视图）。此文件夹包含一个名为 `_ViewImports.cshtml` 的新文件，该文件作为公共位置，用于添加所有视图使用的所有命名空间以及标记帮助程序。此文件夹还包含 `_ViewStart.cshtml`，用于在每个视图渲染开始时执行公共视图代码。

### appsettings.json

此文件可用于存储项目的配置键/值对（就像传统 ASP.NET 项目中 `web.config` 文件中的 `appsettings` 一样）。此文件也用于存放连接字符串、日志设置等。

### bower.json

客户端资源文件（例如，JavaScript、样式表、图像和 HTML）通过 `bower.json` 进行管理。默认情况下，会加载 Bootstrap 和 JQuery 文件。`.bowerrc` 文件存放 Bower 需要保存下载包的位置（通常是 `wwwroot/lib`）。

### bundleconfig.json

此文件用于 JQuery 和 CSS 文件的捆绑和压缩。在此文件中，我们指定不同的输入文件和相应的输出文件。我们需要引用 `BundlerMinifier.Core` NuGet 包，并使用 `dotnet bundle` 来触发捆绑和压缩操作。

### Program.cs

`Program.cs` 是 ASP.NET Core Web 应用程序的入口点。它包含程序入口点 `Static Void Main()`，这使得 ASP.NET Core Web 应用程序成为一个真正的控制台应用程序。ASP.NET Core 应用程序需要一个主机来启动应用程序并管理应用程序的生命周期。`Program.cs` 创建了一个新的 `WebHostBuilder` 实例，用于配置和启动主机。使用 Kestrel 服务器来托管应用程序。最后，调用 `WebHostBuilder` 的 `Build` 方法来创建主机，然后使用 `Run` 方法启动它。

### Startup.cs

`Startup.cs` 为 ASP.NET Core Web 应用程序配置环境。在其构造函数中，它配置了应用程序的配置。在其 `ConfigureServices` 方法中，框架服务（例如，EF、MVC 和身份验证）和自定义服务（业务特定）将被添加并通过依赖注入进行解析。还有一个 `Configure` 方法，用于使用中间件构建 ASP.NET HTTP 管道。

随着我们继续为汽车服务中心构建 Web 应用程序，我们将探索更多不同 .NET Core 项目类型的构件和新概念。我们还将自定义和修改大多数默认构件，以满足汽车服务中心应用程序的业务需求。

## 设置应用程序配置

在我们深入探讨汽车服务中心 Web 应用程序的设计和开发之前，您需要了解一些与 ASP.NET Core Web 项目相关的重要概念。这样，您将逐渐熟悉新的 .NET Core 项目系统，并对应用程序开发充满信心。

配置系统是 ASP.NET Core 项目中的重要变化之一。在 ASP.NET 的早期版本中，`web.config` 主要用于在其 `appsettings` 部分中存放配置。在新的 ASP.NET Core 系统中，`appsettings.json` 用于存放可配置的值。`appsettings.json` 是一个轻量级配置文件，它以 JSON 格式存储所有设置；就像在 `web.config` 中一样，我们可以为不同的环境使用不同的配置文件。可以通过 Options 模式访问此配置数据，ASP.NET Core 提供了默认的中间件来实现此功能。

> **注意**
>
> 在 ASP.NET 的早期版本中，`web.config` 支持针对不同环境和生成配置进行转换。类似地，在 ASP.NET Core 中，我们将为不同的环境和生成使用不同的 JSON 文件。

清单 2-1 是 ASP.NET Core 创建的默认 `appsettings.json` 文件。

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "默认连接字符串"
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
```

清单 2-1. 默认的 `appsettings.json` 文件

更新 `appsettings.json` 文件，如清单 2-2 所示。

```json
{
  "AppSettings": {
    "ApplicationTitle" : "汽车服务中心应用程序"
  },
  "ConnectionStrings": {
    "DefaultConnection": "默认连接字符串"
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
```

清单 2-2. 向 `appsettings.json` 添加新的 JSON 设置

要使用配置设置，我们必须确保 `appsettings.json` 文件已加载到 Configuration Builder 中，该构建器用于构建基于键/值的设置配置。转到 `Startup.cs` 文件，并确保我们拥有清单 2-3 中的代码行来加载和运行 Configuration Builder。

```csharp
public Startup(IHostingEnvironment env)
{
    var builder = new ConfigurationBuilder()
        .SetBasePath(env.ContentRootPath)
        .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
        .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true);
    if (env.IsDevelopment())
    {
        builder.AddUserSecrets();
    }
    builder.AddEnvironmentVariables();
    Configuration = builder.Build();
}

public IConfigurationRoot Configuration { get; }
```

清单 2-3. 使用 Configuration Builder 加载 `appsettings.json` 文件

我们可以以强类型对象的形式获取所有配置设置。在 Web 项目中创建一个 `Configuration` 文件夹，并放置 `ApplicationSettings` 类来存放配置值（清单 2-4）。

```csharp
namespace ASC.Web.Configuration
{
    public class ApplicationSettings
    {
        public string ApplicationTitle { get; set; }
    }
}
```

清单 2-4. `ApplicationSettings` 类

> **注意**
>
> 无论我们计划在何处使用 `ApplicationSettings` 类，都必须解析 `ASC.Web.Configuration` 的依赖关系。

现在，为了使 `ApplicationSettings` 类的实例能够存放实际的配置值，我们需要注入 `IOptions`（基本上，Options 模式被注入到每个控制器、视图等），并配置 `ApplicationSettings` 实例以从 `appsettings.json` 的 `AppSettings` 部分获取值。修改 `Startup` 类的 `ConfigureServices` 方法，如清单 2-5 所示。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // 添加框架服务。
    services.AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
    services.AddIdentity<ApplicationUser, IdentityRole>()
        .AddEntityFrameworkStores<ApplicationDbContext>()
        .AddDefaultTokenProviders();
    services.AddMvc();
    services.AddOptions();
    services.Configure<ApplicationSettings>(Configuration.GetSection("AppSettings"));
    // 添加应用程序服务。
    services.AddTransient<IEmailSender, AuthMessageSender>();
    services.AddTransient<ISmsSender, AuthMessageSender>();
}
```

清单 2-5. 为 `IOptions` 模式配置依赖注入

要在视图中使用配置，请按照清单 2-6 所述，将 `IOptions<ApplicationSettings>` 注入到视图中。我们将修改 `_Layout.cshtml`，在导航栏中显示“汽车服务中心”应用程序名称。

```csharp
@using Microsoft.Extensions.Options;
@using ASC.Web.Configuration;
@inject IOptions<ApplicationSettings> _configurationSettings
```

清单 2-6. 将 `IOptions` 注入视图

如清单 2-7 所示，对导航栏进行高亮显示的更改。

```html
<nav class="navbar navbar-inverse navbar-fixed-top">
    <div class="container">
        <div class="navbar-header">
            <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                <span class="sr-only">Toggle navigation</span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
                <span class="icon-bar"></span>
            </button>
            <a asp-area="" asp-controller="Home" asp-action="Index" class="navbar-brand">@_configurationSettings.Value.ApplicationTitle</a>
        </div>
        <div class="navbar-collapse collapse">
            <ul class="nav navbar-nav">
                <li><a asp-area="" asp-controller="Home" asp-action="Index">Home</a></li>
                <li><a asp-area="" asp-controller="Home" asp-action="About">About</a></li>
                <li><a asp-area="" asp-controller="Home" asp-action="Contact">Contact</a></li>
            </ul>
            @await Html.PartialAsync("_LoginPartial")
        </div>
    </div>
</nav>
```

清单 2-7. 更新后的导航栏

运行应用程序。您应该会看到应用程序名称为“汽车服务中心应用程序”，如图 2-16 所示。

![A448765_1_En_2_Fig16_HTML.jpg](img/A448765_1_En_2_Fig16_HTML.jpg)

图 2-16. 通过依赖注入显示应用程序标题的索引页面

要在任何控制器中使用配置，我们必须按照清单 2-8 所示注入 `IOptions<ApplicationSettings>`。

```csharp
private IOptions<ApplicationSettings> _settings;

public HomeController(IOptions<ApplicationSettings> settings)
{
    _settings = settings;
}

public IActionResult Index()
{
    // 使用 IOptions
    ViewBag.Title = _settings.Value.ApplicationTitle;
    return View();
}
```

清单 2-8. 控制器中的依赖注入

> **注意**
>
> 不要忘记添加 `Microsoft.Extensions.Options` 的 `using` 语句，以解析 `IOptions<>` 模式。

现在，让我们看看如何为不同环境维护不同的配置文件。在项目根目录下创建一个名为 `appsettings.Production.json` 的 `appsettings` JSON 文件（如清单 2-9 所示）。此设置文件将作为生产环境配置。

```
{
  "AppSettings": {
    "ApplicationTitle": "汽车服务中心生产应用程序"
  },
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```

清单 2-9. `appsettings.Production.json` 文件

将生产环境的 `appsettings` 文件添加到配置生成器中，如清单 2-10 所示。它将根据我们在项目属性中设置的环境变量加载 `appsettings` JSON 文件。配置生成器会同时加载两个 `appsettings` 文件（`appsettings.json` 和 `appsettings.Production.json`），对于两者都存在的属性，第二个文件的设置将覆盖第一个文件的设置；否则，将保留每个文件中相应的设置。

```csharp
var builder = new ConfigurationBuilder()
    .SetBasePath(env.ContentRootPath)
    .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
    .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true);
```

清单 2-10. 将 `appsettings.production.json` 文件添加到配置生成器

> **注意**
>
> 确保使用 `builder.AddEnvironmentVariables()` 将环境变量添加到配置生成器。这些环境变量在应用程序的多个位置使用，以获取特定环境所需的功能。一个例子是 JavaScript 文件的捆绑和压缩；我们通常只会在生产环境中进行捆绑和压缩。

要设置环境变量，请右键单击 Web 项目并选择“属性”。转到“调试”选项卡，将 `ASPNETCORE_ENVIRONMENT` 变量设置为 `Production`，如图 2-17 所示。同样，我们可以添加任何环境变量。

> **注意**
>
> 确保为所有将用于调试的配置文件添加环境变量。

![A448765_1_En_2_Fig17_HTML.jpg](img/A448765_1_En_2_Fig17_HTML.jpg)

图 2-17. 为 ASP.NET Core 项目设置环境变量

运行应用程序。您应该会看到标题已从 `Production` 配置文件中更新，如图 2-18 所示。

![A448765_1_En_2_Fig18_HTML.jpg](img/A448765_1_En_2_Fig18_HTML.jpg)

图 2-18. 应用程序已使用生产配置文件中的标题进行更新

## 在 ASP.NET Core 应用程序中使用依赖注入

依赖注入（DI）是一种软件模式，通过它，软件应用程序可以实现松散耦合的层。依赖注入不会在应用程序的不同层直接创建对象，而是以不同方式（例如，构造函数注入或属性注入）注入依赖对象。该模式使用抽象（通常是接口）和容器（本质上是一个负责提供类型实例的工厂）在运行时解析依赖关系。

在之前的 ASP.NET 版本中，没有对依赖注入的内置支持。我们过去常常通过第三方框架（如 Ninject 和 StructureMap）来获得 DI 功能。但从 ASP.NET Core 开始，我们有了对依赖注入的内置支持（通过 `IServiceProvider` 接口）。

在 ASP.NET Core 中，`Startup.cs` 中的 `ConfigureServices` 方法用于配置容器（如清单 2-11 所示）。默认情况下，ASP.NET Core 提供了扩展来配置诸如 Identity、Entity Framework、身份验证和缓存等服务。我们可以使用以下任一扩展来配置自定义业务服务：

*   **瞬态（Transient）**：每次对该类型进行调用时，都会创建一个新的对象实例。

*   **作用域（Scoped）**：只会创建一个对象实例，并且在同一个请求中，每次对该类型的调用都会使用该实例。

*   **单例（Singleton）**：只会创建一个对象实例，并且所有请求中对该类型的每次调用都会使用该实例。

```csharp
// 此方法由运行时调用。使用此方法向容器添加服务。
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
    services.AddMvc();
    // 添加应用程序服务。
    services.AddTransient<IEmailSender, EmailSender>();
    services.AddTransient<ISmsSender, SmsSender>();
}
```

清单 2-11. 依赖注入容器配置

在清单 2-11 中，Entity Framework Core 通过使用 `AddDbContext` 扩展进行配置，ASP.NET Core Identity 通过使用 `AddIdentity` 扩展进行配置，配置选项通过使用 `AddOptions` 扩展进行配置，MVC 通过使用 `AddMvc` 扩展进行配置。所有这些扩展方法都将服务配置并添加到 `IServiceCollection` 集合中。以类似的方式，我们可以添加自定义服务（在清单 2-11 中，我们配置了 `IEmailSender` 和 `ISmsSender` 服务）。`IServiceProvider` 是 ASP.NET Core 提供的默认容器，用于在运行时获取服务。

配置好的服务可以通过多种方式在整个应用程序中访问。我们可以通过构造函数注入传递依赖关系。我们应该将所有依赖关系定义为构造函数中的参数，然后像清单 2-12 所示那样使用它们。

```csharp
private IOptions<AppSettings> _settings;
public HomeController(IOptions<AppSettings> settings)
{
    _settings = settings;
}
public IActionResult Index()
{
    // 使用 IOptions
    ViewBag.Title = _settings.Value.ApplicationTitle;
    return View();
}
```

清单 2-12. 使用通过依赖注入配置的服务

另一种方法是将特定的依赖关系传递给 `Action` 方法。我们必须显式地使用 `FromServices` 来告诉 ASP.NET Core，这个参数应该从配置的服务中检索（参见清单 2-13）。

```csharp
public IActionResult Index([FromServices] IEmailSender emailSender)
{
    // 使用 IOptions
    ViewBag.Title = _settings.Value.ApplicationTitle;
    return View();
}
```

清单 2-13. 使用 `FromServices` 属性访问依赖关系

另一种检索服务的选项是使用 `HttpContext` 的 `RequestServices` 扩展，如清单 2-14 所示。不建议使用这种方法，因为它会使代码的可测试性降低且难以维护。

```csharp
var emailService = this.HttpContext.RequestServices
    .GetService(typeof(IEmailSender)) as IEmailSender;
```

清单 2-14. 使用 `HttpContext` 的 `RequestServices` 扩展

我们在设计为依赖注入配置的服务时必须小心。在汽车服务中心应用程序中，我们将广泛使用依赖注入来解析与业务和存储操作相关的所有依赖关系。

## 总结

在本章中，你了解了 .NET Core 平台及其优势。你简要了解了 .NET Core 平台架构以及在选择 .NET Core 而非 .NET Framework 之前需要考虑的关键因素。你还了解了 ASP.NET Core 框架及其优势。你了解了与之前版本的 ASP.NET 相比，ASP.NET Core 中的新概念和突破性变化。你简要了解了 .NET Core 和 ASP.NET Core 的历史，随后介绍了未来计划的变更和发布。

我们通过使用`VS 2017`和`.NET Core SDK`为汽车服务中心 Web 应用程序创建了基础项目。我们探索了`ASP.NET Core`项目系统的所有构件。你学习了如何在`ASP.NET Core`项目中设置基本配置，以及如何根据环境进行配置文件的转换。最后，你了解了依赖注入模式，以及`ASP.NET Core`如何利用其新的服务集合和服务提供程序在运行时配置服务和解析依赖关系。