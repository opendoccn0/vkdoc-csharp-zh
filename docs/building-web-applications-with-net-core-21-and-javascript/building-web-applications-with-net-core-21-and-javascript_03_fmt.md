# 1. 介绍 .NET Core

2016 年 6 月 27 日，微软宣布发布 `.NET Core 1.0` 版本，这是一个面向 .NET 开发者的革命性新平台。这个新平台可以在 Windows、OS X 和 Linux 上运行（和开发），并且基于 C# 和 .NET 框架。`.NET Core 1.x` 和 `2.x` 的发布包含了 .NET Core 运行时和命令行工具、`ASP.NET Core` 以及 `Entity Framework Core`。.NET Core 项目（`.NET Core SDK`、`ASP.NET Core`、`Entity Framework Core`）及其相关文档也完全开源。曾经由相对较小的微软开发者团队构建 .NET 及相关框架的局面，现已转变为更广泛的开发者社区。任何人都可以为 .NET Core 提供额外的功能、性能改进和错误修复。

在 Windows 生态系统之外构建和运行 .NET 应用程序的能力并非全新事物，因为 Mono 项目早在 2004 年就开始发布了。Mono 是 .NET 框架的一个开源、跨平台的社区克隆。这两个项目都是 .NET 基金会项目，并使用 MIT 许可证。这两个项目的主要区别在于，Mono 现在几乎完全专注于移动端（并被 Xamarin 使用），而 .NET Core 则专注于云和桌面工作负载。

## 从 Project K 到 .NET Core

微软收到了大量关于让 `ASP.NET` 在非 Windows 平台上运行的请求。^(¹) 基于这些请求以及与 Windows 团队关于 Windows Nano 的并行讨论，Project K 应运而生，旨在支持更多平台。

最初的工作完全集中在 `ASP.NET` 上。为了在其他操作系统上运行，必须移除对 `System.Web` 的依赖。这最终变得相当复杂，而 `ASP.NET 5`（最初如此称呼）基本上变成了对框架的重写。需要决定新框架中包含哪些内容，在审视不同的 `ASP.NET` 平台（WebForms、ASP.NET MVC 和 ASP.NET Web API）后，确定最佳方法是创建一个可用于 Web 应用程序和 RESTful 服务的统一平台。MVC 和 Web API 最终被完全合并到一个框架中（而不是像它们在完整 .NET Framework 中那样是紧密相关的兄弟）。

新的 Web 平台需要一个数据访问层，而 `Entity Framework` 是显而易见的选择。这同样是一次重写，因为 `EF 6` 依赖于 Windows，最初选择的名称是 `Entity Framework 7`。这两个平台选择的名称都不是最佳，因为这两个项目都是从零开始重写的，而不仅仅是产品线的下一个版本。

其范围也扩展到了 `ASP.NET` 和 `EF` 之外，.NET Framework 团队也加入进来，共同创建一个跨平台版本的 `.NET Framework`。

在首次发布之前，名称从 `ASP.NET 5` 和 `Entity Framework 7` 更改为 `ASP.NET Core` 和 `Entity Framework Core`。这一区分有助于澄清围绕不同框架及其在开发者生态系统中定位的许多困惑。

## .NET Core 的目标

能够在 Windows 之外的其他操作系统上运行本身就是一个足够宏大的目标，但这并非这个新平台和框架的唯一目标。完整的 .NET 框架自 2002 年起就已投入生产，自开发之初以来，情况已发生了巨大变化。开发者变得更聪明，计算机变得更快，用户的需求增加了，移动端已成为主导力量（仅举几例）。以下是 .NET Core 的一些目标：

*   **跨平台支持**：.NET Core 可在 Windows、Linux 和 OS X 上运行。.NET Core 应用程序还可以使用 Visual Studio Code 或其他第三方开发 IDE（例如 JetBrains 的 Rider 或 Visual Studio for Mac）在不同的平台上构建。
*   **性能**：性能已成为团队“完成”定义的一部分，而不是以后才需要考虑的事情。
*   **可在所有 .NET 运行时上使用的可移植类库**：.NET Core 引入了 `.NET Standard`，这是一项正式规范，旨在为 .NET Core 应用程序以及在完整 .NET 框架（有一些限制）上运行的应用程序之间建立统一的 .NET 运行时行为。
*   **可移植或独立部署**：.NET Core 应用程序可以部署为包含相关框架组件的独立应用程序，也可以使用计算机范围的 .NET Core 安装。
*   **完整的命令行支持**：由于 .NET Core 开发者不会被强制使用 Visual Studio，因此 .NET Core 必须具有完整的命令行支持。
*   **开源**：如前所述，.NET Core 及其文档是完全开源的，并接受来自全球开发者社区的拉取请求。
*   **与完整 .NET Framework 的互操作性**：尽管与完整 .NET Framework 的互操作是在 .NET Core 2.0 版本中实现的，但利用数十亿行现有代码是必须的。

微软一直非常努力地防止未来版本中出现重大变更，并且在考虑既定目标时，意识到既要更改完整的 .NET Framework，又要保持所有生产应用程序继续运行是不可能的。结果就是一套全新的框架，它们与完整的 .NET Framework 不向后兼容。

现在，让我们更详细地看看这些目标。

### 跨平台支持

如前所述，.NET Core 应用程序不限于在基于 Windows 的操作系统上运行。这为使用 .NET 和 C# 部署（和开发）应用程序提供了广泛的选择。.NET Core 的初始版本支持 Windows、Mac OS X、多个 Linux 发行版，以及通过 Xamarin 支持 iOS 和 Android。每个后续版本都包含了新的发行版并扩展了对 Linux 的版本支持。要查看最新的受支持操作系统列表，请参考：[`https://github.com/dotnet/core/blob/master/os-lifecycle-policy.md`](https://github.com/dotnet/core/blob/master/os-lifecycle-policy.md)。

#### 在任何地方开发 .NET Core 应用

使用 .NET Core，您可以在任何地方构建 Web 和移动应用程序。Windows 版 Visual Studio 仍然是 Windows 上的主要工具，但现在有了 Mac 版 Visual Studio，因此您可以在 Mac 上开发 .NET Core 应用程序。Visual Studio Code 可在 Windows、Mac 和 Linux 上运行，此外还有像 JetBrains 的 Rider 这样的第三方商业产品进入 .NET Core 领域。

#### 额外的部署选项

虽然经验丰富的 .NET 开发者已经让他们的应用程序在 Windows 上运行，但 .NET Core 带来了额外的部署选项。Linux 服务器通常比 Windows 服务器维护成本更低，尤其是在云端，因此能够将您的 Web 应用程序和服务部署到 Linux 可以显著节省成本。这对于初创公司以及希望减少 Windows 服务器数量的公司尤其有利。Windows 仍然得到完全支持，因此如果您是一家基于 Windows 的公司，您仍然可以放心。

#### 容器化

除了支持 Linux 发行版之外，.NET Core 应用程序还支持容器化。像 Docker 这样的流行容器供应商显著降低了将应用程序发布到不同环境（例如开发、测试和生产）的复杂性。应用程序和必要的运行时文件（包括操作系统）都捆绑在一个（请原谅这个循环引用）容器中。然后，这个容器从一个环境复制到另一个环境，无需担心安装问题。随着 Windows 和 Azure 增加对 Docker 的支持，支持范围已显著扩大。

您现在可以在 Docker 容器中进行开发，当您准备将应用程序迁移到集成/测试环境时，只需将容器从一个环境移动到另一个环境即可。无需安装或复杂的部署！当您准备投入生产时，只需将容器移动到您的生产服务器即可。开发者自豪地宣称“在我的机器上能运行！”而生产发布却出现问题日子已经一去不复返了。

### 性能

`ASP.NET Core` 应用程序在基准测试中始终名列前茅。这是因为在设计目标中，性能被视为一等公民。由于 .NET Core 在很大程度上是对平台和框架的重写，.NET Core 的构建者能够在平台开发之前、期间和之后考虑优化问题。这句话中最重要的部分是*之前*。性能现在已成为架构和开发决策中不可或缺的一部分。

### 使用 .NET Standard 的可移植类库

`.NET Standard` 库是所有 .NET 运行时上可用的 .NET API 的正式规范。这旨在为 .NET 生态系统建立更大的统一性。通过 `.NET Standard` 可以实现以下关键场景：

*   为所有 .NET 实现定义一组统一的基类库 API，与工作负载无关
*   使开发者能够生成可在不同 .NET 实现中使用的可移植库
*   减少（或消除）共享资源的条件编译

# .NET Core 技术概览

任何针对特定 .NET Standard 版本的程序集都可以被任何其他针对相同 .NET Standard 版本的程序集访问。有关 .NET Standard 库以及跨平台、框架和版本的完整兼容性图表，请参阅 [`https://docs.microsoft.com/en-us/dotnet/standard/net-standard`](https://docs.microsoft.com/en-us/dotnet/standard/net-standard) 上的图表。

## 可移植或独立部署模型

与完整的 .NET Framework 不同，.NET Core 支持真正的平台并行安装。安装其他版本的 .NET Core 框架不会影响现有的安装或应用程序。这扩展了 .NET Core 应用程序的部署模型。

可移植应用程序被配置为针对目标机器上安装的特定 .NET Core 版本，并且部署中仅包含特定于应用程序的包。这保持了较小的安装体积，但需要在机器上安装目标框架版本。

独立部署包含所有应用程序文件以及目标平台所需的 .NET Core 框架 (`CoreFX`) 和公共语言运行时 (`CLR`) 文件。这使得安装体积更大，但将应用程序与任何计算机范围的问题（例如有人删除了所需版本的 .NET Core）隔离开来。

## 完整的命令行支持

考虑到并非所有开发者都会使用 Visual Studio 来开发 .NET Core 应用程序，团队决定优先关注命令行支持。通过聚焦命令行，所有平台的开发者都能获得相同的能力，但工具（例如 Visual Studio）往往滞后。因此，了解如何通过命令行（而非依赖 IDE）完成任务（例如创建解决方案和项目、执行 `Entity Framework Core` 迁移等）至关重要。

## 开源

如前所述，微软已将 .NET Core 及相关框架作为真正的开源项目发布。如果您有兴趣参与贡献，请访问以下页面获取更多信息：[`https://github.com/dotnet/coreclr/blob/master/Documentation/project-docs/contributing.md`](https://github.com/dotnet/coreclr/blob/master/Documentation/project-docs/contributing.md)。

## 与 .NET Framework 的互操作性

随着 Visual Studio 15.3 和 .NET Core 2.0 的发布，您现在可以从 .NET Standard 库中引用 .NET Framework 库。这一新增功能为将现有代码从现有应用程序迁移到 .NET Core 提供了更好的机制。

当然，也存在一些限制。您引用的程序集只能使用 .NET Standard 中支持的类型。虽然使用包含 .NET Standard 之外 API 的程序集可能可以工作，但这并非受支持的场景，您需要进行广泛的测试。

## .NET Core 的组成

总体而言，.NET Core 由四个主要部分组成：
*   .NET Core 运行时
*   一组框架库
*   `SDK` 工具和 `dotnet` 应用主机
*   语言编译器

### .NET Core 运行时 (CoreCLR)

这是 .NET Core 的基础库。它包含垃圾回收器、即时 (`JIT`) 编译器、基础 .NET 类型以及许多底层类。运行时提供了 .NET Core 框架库 (`CoreFX`) 与底层操作系统之间的桥梁。仅包含与运行时内部工作有强依赖关系的类型。运行时的大部分功能都以独立的 `NuGet` 包形式实现。这使得能够针对特定组件发布有针对性的修复，而无需发布整个运行时。

`CoreCLR` 力求最小化实现的代码量，将许多框架类的具体实现留给 `CoreFX`。这提供了一个更小、更灵活的代码库，可以快速修改和部署以修复错误或添加功能。`CoreCLR` 本身并不做太多事情——此处定义的任何库代码都会编译到程序集 `System.Private.CoreLib.dll` 中，顾名思义，该程序集不打算在 `CoreCLR` 或 `CoreFX` 之外使用。`CoreCLR` 提供的其他工具包括 `ILDASM` 和 `ILASM`，以及一个测试主机，这是一个用于从命令行运行 IL DLL 的小型包装器。

### 框架库 (CoreFX)

这是一组 .NET Core 基础库，包含用于集合、文件系统、控制台、`XML`、异步以及许多其他基础项的类。这些库构建在 `CoreCLR` 之上，并为其他框架提供进入运行时的接口点。除了 `CoreFX` 中包含的特定 `CoreCLR` 实现外，`CoreFX` 中的大多数库都与运行时和平台无关。`CoreCLR` 和 `CoreFX` 共同构成了 .NET Core 运行时。

### SDK 工具和 dotnet 应用主机

`SDK` 工具中包含 .NET 命令行界面 (`CLI`)，用于构建 .NET Core 应用程序和库。`dotnet` 应用主机是运行 `CLI` 命令（包括 .NET Core 应用程序）的通用驱动程序。

`CLI` 命令和 .NET Core 应用程序通过 `dotnet` 应用主机启动。要查看实际效果，请打开一个命令窗口（不必是 Visual Studio 开发者命令提示符）并输入以下内容：

```
dotnet --version
```

这将显示已安装的最高版本的 .NET Core SDK。`CLI` 附带了许多开箱即用的命令——要查看完整列表，请输入：

```
dotnet --help
```

其他工具可以挂接到 .NET Core `CLI` 中，例如 `Entity Framework` 和 `ASP.NET`。这些将在本书后面进行探讨。

### 语言编译器

.NET 编译器平台（“Roslyn”）提供了开源的 `C#` 和 `Visual Basic` 编译器，并带有丰富的代码分析 API。虽然 .NET Core 2.0 版本中添加了*一些* `Visual Basic` 支持，但 `C#` 仍然是主要语言，并受到所有 .NET Core 框架的支持。

## .NET Core 支持生命周期

.NET Core 团队频繁发布框架的新版本。面对所有这些可用版本，尤其是在企业开发环境中，跟上节奏可能很困难。为了更好地定义版本的支持生命周期，微软采用了现代开源框架常用的长期支持 (`LTS`) 模型的一个变体^(²)。

长期支持 (`LTS`) 版本是将在较长时间内获得支持的主要版本。在生命周期结束之前，`LTS` 版本将被指定为维护状态。.NET Core 的 `LTS` 版本将在以下时间范围内获得支持，以较长者为准：
*   初始发布后三年
*   后续 `LTS` 版本发布后一年

微软决定将短期支持版本命名为 Current，这些版本是主要 `LTS` 版本之间的间隔版本。它们在后续 Current 或 `LTS` 版本发布后的三 (3) 个月内获得支持。

一般来说，主要版本（例如 **1**.x、**2**.x）是 `LTS` 版本，而次要版本（例如 x.**1**、x.**2**）是 Current 版本。话虽如此，表 1-1 中列出了一些值得注意的例外情况。

表 1-1 撰写本文时的 .NET Core 版本状态和支持级别

| .NET Core 版本 | 发布日期 | 当前补丁 | 支持级别 | 支持结束日期 |
| :--- | :--- | :--- | :--- | :--- |
| 1.0 | 2016 年 6 月 27 日 | 1.0.12 | 维护 | 2019 年 6 月 27 日 |
| 1.1 | 2016 年 11 月 16 日 | 1.1.9 | 维护 | 2019 年 6 月 27 日 |
| 2.1 | 2018 年 5 月 30 日 | 2.1.6 | LTS | > 2018 年 8 月 21 日 |
| 2.2 | 2018 年 12 月 4 日 | 2.2.0 | Current |   |

版本 1.1 与 1.0 一起被添加到 `LTS` 周期中，而 2.0 **不在** `LTS` 支持窗口内。当 .NET Core 2.1 发布时，它被宣布为 `LTS`，而 2.0 被宣布为 Current。如果这看起来有点复杂和令人困惑，您不会从我这里听到任何反驳。微软产品的许可从来都不简单，.NET Core 似乎也不例外。请务必让您的法务团队访问 [`https://dotnet.microsoft.com/platform/support-policy/dotnet-core`](https://dotnet.microsoft.com/platform/support-policy/dotnet-core) 以获取更多信息，并确保您使用的是受支持的版本。

### 注意

尽管 .NET Core 2.2 是撰写本文时的当前版本，但我们决定使用版本 2.1 以确保代码示例的长期有效性。在阅读本书时，您可以随意使用版本 2.2，因为我们已经测试过代码在两者上都能工作。如果您决定在生产中使用版本 2.2，请理解您需要不断更新您的版本，并在新的 Current 和/或 `LTS` 版本可用时重新部署，以确保您部署的框架得到支持。

### .NET Core SDK 版本控制方案

查看运行时版本 2.1.12（该版本在撰写本文后可能已变更）对应的可用 SDK 版本时，您会看到四个不同的版本：2.1.801、2.1.701、2.1.605 和 2.1.508。为什么会有四个不同的版本？请阅读 2.1.12 版本每行下方的说明：表 1-2 显示了精简版本（版本信息在撰写本文时准确无误）。

表 1-2

.NET Core 发布版本与 SDK 交叉引用

| 发布版本 | SDK 版本 | 支持的 VS 版本 | 运行时 |
| --- | --- | --- | --- |
| 2.1.12 | 2.1.801 | VS 2019 Update 2 (16.2.x) | 2.1.12 |
| 2.1.12 | 2.1.701 | VS 2019 Update 1 (16.1.x) | 2.1.12 |
| 2.1.12 | 2.1.605 | VS 2019 RTM (16.0.x) | 2.1.12 |
| 2.1.12 | 2.1.508 | VS 2017 (15.9.x) | 2.1.12 |

翻译过来，这意味着根据您使用的 Visual Studio 版本，您需要安装不同版本的 SDK。其根本原因在于，每个 SDK 都与特定版本的工具集（包括 MSBuild）绑定，而 MSBuild 又与每个特定版本的 Visual Studio 绑定。

### 注意

如果您使用的是 Visual Studio Code（或 Visual Studio 之外的其他 IDE），则可以安全地安装最新的 SDK。

更复杂的是，三位数的 SDK 次版本号（例如表 1-2 中 2.1.508 的 508）具有双重含义。构建（功能带）版本是第一位数字。最后两位数字是修补程序编号。进一步分解表 1-2，可以将 SDK 版本理解为表 1-3 所示。

表 1-3

.NET Core SDK 版本分解

| SDK 版本 | 主版本 | 次版本 | 运行时 | 构建（功能带） | 修补程序 |
| --- | --- | --- | --- | --- | --- |
| 2.1.801 | 2 | 1 | 2.1.x | 8 | 01 |
| 2.1.701 | 2 | 1 | 2.1.x | 7 | 01 |
| 2.1.605 | 2 | 1 | 2.1.x | 6 | 05 |
| 2.1.508 | 2 | 1 | 2.1.x | 5 | 08 |

主版本和次版本组合在一起，构成了 SDK 将支持的最高运行时版本。选择过程如下：如果您固定了版本（使用 `global.json`）并且该版本已安装，则框架将使用该版本。如果该版本未安装，它将使用它能找到的下一个更高版本。例如，如果您使用的是 Visual Studio 2019 Update 1，并通过 `global.json` 文件将 SDK 版本固定为 2.1.600，但 2.1.600 未安装，而 2.1.603 已安装，则 .NET Core 将使用该版本。换句话说，框架将向前滚动到最高的修补程序版本。非常清楚，对吧？

总而言之，如果您使用的是 Visual Studio，请找到要安装的正确 SDK 版本；如果您正在固定解决方案（请参阅本章后面的内容），则在 `global.json` 文件中选择向前滚动的版本。

## 安装 .NET Core 2.1

如果您已安装适用于 Windows 的 Visual Studio 2017（版本 15.9 或更高版本）或 Visual Studio 2019，则您已安装了 .NET Core 运行时和 .NET Core SDK（尽管安装的版本由 Visual Studio 安装程序控制）。如果您未使用 Visual Studio，或者您正在使用 VS 并希望安装特定版本，则可以从以下链接下载 .NET Core SDK 和 .NET Core 运行时的当前版本和 LTS 版本（以及其他存档版本）：

```
https://dotnet.microsoft.com/download/archives
```

安装 Visual Studio 和/或 .NET Core 2.0 SDK（它也会安装运行时）后，打开命令提示符并执行以下命令：

```
dotnet --list-sdks
```

您将看到计算机上安装的所有 .NET Core SDK 版本的列表。如果您安装了 LTS 版本 (2.1)，您应该会看到 2.1.508/2.1.605/2.1.701/2.1.801（在撰写本文时，基于安装的 Visual Studio 版本 – 您的版本可能更高）。

要检查已安装的运行时，请执行以下命令：

```
dotnet --list-runtimes
```

您将看到计算机上安装的所有 .NET Core 运行时版本的列表。如果您安装了 LTS 版本 (2.1)，您应该会看到 2.1.12（或更高版本）。如果您安装了当前版本 (2.2)，您应该会看到 2.2.6（或更高版本）。

## .NET Core 和 NuGet

.NET Core 框架以 NuGet 包的形式分发。这使得可以对特定库进行有针对性的更新，并且由于项目的部署中只包含所需的包，因此可以实现更小的分发。当使用项目模板（通过命令行界面或 Visual Studio）创建新的 .NET Core 项目时，NuGet 包不会被包含，项目文件中仅包含对包的引用。这保持了模板的小巧，并将 NuGet 包与项目分离。

### 注意

.NET Core 项目将所有包引用保存在项目文件中，这与完整的 .NET 框架项目不同，后者将包引用列表保存在 `packages.config` 文件中。

### 添加/删除 NuGet 包

可以通过使用 CLI、Visual Studio 2017/2019 中的 NuGet 包管理器以及直接编辑项目文件来向项目添加包或从项目中删除包。本书稍后将对此进行详细说明。

### 还原 NuGet 包

由于模板仅添加对 NuGet 包的引用，因此需要先将包下载到项目缓存中，然后项目才能运行。这称为还原包。使用命令行通过 `dotnet restore` 命令还原包。此命令会在其运行的目录中查找解决方案或项目文件。如果找到解决方案文件，它将还原解决方案中所有项目的包。如果找到项目文件，它将还原该项目及其引用的任何项目的包。

### 注意

`restore` 命令还有其他可用选项。有关这些选项的更多信息，请参阅此处的文档：[`https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-restore?tabs=netcore2x`](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-restore%253Ftabs%253Dnetcore2x)。

在 .NET Core 2.0 及更高版本中，包会随着许多其他 `dotnet` 命令（例如 `new`、`build`、`run`、`test`、`publish` 和 `pack`）自动还原。

### 发布 .NET Core 应用程序

与完整的 .NET Framework 应用程序（构建应用程序通常会产生在另一台机器上运行该应用程序所需的所有输出）不同，构建 .NET Core 应用程序不足以在另一台机器上运行该应用程序。这是因为 NuGet 包仅被引用，而不会被复制到构建输出目录。要生成可在另一台机器上运行的输出，请使用 `publish` 命令。

### 注意

将应用程序发布和部署到生产环境超出了本书的范围。有关 `publish` 命令的更多信息，请参阅此处的文档：[`https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish?tabs=netcore21`](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish%253Ftabs%253Dnetcore21)。

## 安装开发人员工具

本书中的 .NET Core 示例（第 1 部分的所有内容）将适用于 Visual Studio 2017（版本 15.9+）、Visual Studio 2019（版本 16.0）和 Visual Studio Code。以下各节详细介绍了如何安装这些环境。如果您已经拥有自己选择的 IDE，请继续阅读下一节：“创建解决方案和项目。”

### 安装 Visual Studio 2017

Visual Studio 2017 Community Edition 对家庭、学生和开源用途免费（具体细节请参阅 EULA）。你可以从 [`https://visualstudio.microsoft.com/`](https://visualstudio.microsoft.com/) 下载免费安装程序。如果你使用过旧版本的 Visual Studio，你会注意到安装体验发生了巨大变化。可用功能被划分为工作负载，让你可以更精细地控制安装内容。

在使用 `.NET Core` 时，你至少需要选择“ASP.NET 和 Web 开发”以及“.NET Core 跨平台开发”工作负载，才能包含 .NET Core、ASP.NET Core 和 Entity Framework Core，如图 1-1（适用于 Windows 的 Visual Studio）所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig1_HTML.jpg](img/416920_2_En_1_Fig1_HTML.jpg)

图 1-1 在适用于 Windows 的 Visual Studio 2017 中选择工作负载

### 安装 Visual Studio 2019

可以从 [`https://visualstudio.microsoft.com/`](https://visualstudio.microsoft.com/) 下载 Visual Studio 2019 的免费版本。与 VS 2017 一样，其功能被划分为工作负载。为 2019 选择与图 1-1 相同的工作负载：“ASP.NET 和 Web 开发”以及“.NET Core 跨平台开发”。

### 安装 Visual Studio Code

Visual Studio Code 是一款免费的 IDE，适用于 Windows、Mac 和 Linux，可以从 [`https://visualstudio.microsoft.com/`](https://visualstudio.microsoft.com/) 下载。使用 Visual Studio Code 时，你必须手动安装 .NET Core 运行时和 SDK。

Visual Studio 的组件和功能基于工作负载，而 Visual Studio Code 的功能则基于扩展。安装 Visual Studio Code 后，请安装“Microsoft C# 扩展（由 OmniSharp 提供支持）”扩展，以便与 .NET Core 配合使用。

## 创建解决方案和项目

本书的示例应用程序包含一个 .NET Core 解决方案文件和七个项目。如你所料，Visual Studio 2017/2019 可用于创建 .NET Core 解决方案和项目。.NET Core 还有另一个选项，即使用 .NET Core CLI 来创建解决方案和项目，以及配置引用、NuGet 包等。

### 使用 CLI 创建解决方案和项目

使用命令行时，CLI 将使用目标机器上安装的最新版本的 .NET Core。例如，我安装了 .NET Core 3.0 的预览版，因此命令行选项将尝试使用该版本。

#### 固定 .NET Core SDK 版本

幸运的是，你可以使用 `global.json` 文件将 .NET Core 固定到先前的版本。这使你可以研究和试用新版本的 .NET Core，同时确保你的生产应用程序使用的是已获批准的版本。以下示例 `global.json` 文件将 `global.json` 文件所在目录及其所有子目录的 .NET Core SDK 版本设置为 2.1。该清单将 SDK 版本设置为 2.1.801，这是使用 Visual Studio 2019 Update 1 (16.1) 或除 Visual Studio 之外的任何其他 IDE 时的滚动前进版本。如果你使用的是较早版本的 Visual Studio，请为你的版本设置正确的 SDK 版本。

```
{
  "sdk": {
    "version": "2.1.801"
  }
}
```

清单 1-1 .NET Core 2.1 的 `Global.json` 文件

为解决方案和项目创建一个新目录，并在该目录中打开命令提示符。要检查默认的 .NET Core 版本，请输入命令 `dotnet --version` 并查看结果。在我的机器上，结果是 `3.0.100-preview5-011568`。将 SDK 版本固定到特定版本是一个好习惯，可以防止在机器上安装其他版本的 .NET Core 时出现意外。

在你刚刚创建的目录中，添加一个名为 `global.json` 的文本文件。将清单 1-1 中的 JSON 复制到文件中，然后保存并关闭文件。再次运行 `dotnet --version`，结果将是 2.1.503。现在，此目录及其子目录的版本已固定为 2.1。

**注意**

如果你使用的是更新版本的 .NET Core 2.1，请确保在 `global.json` 文件中放入正确的 SDK 版本号。如果你想使用 .NET Core 2.2，请将 SDK 版本设置为 2.2.100/2.2.200/2.2.300（取决于你安装的 Visual Studio 版本）。如果你没有使用 Visual Studio，请将 SDK 设置为 2.2.300。

#### 创建解决方案和项目

`dotnet new` 命令用于创建解决方案文件和项目，以及将项目添加到解决方案、创建项目之间的引用、向项目添加 NuGet 包。

**注意**

不必在命令提示符中逐个输入所有命令，可以将它们组合成一个批处理文件。此解决方案的所有命令都包含在清单 1-2 中。

要创建一个名为 `SpyStore` 的新解决方案，请输入以下命令：

```
dotnet new sln -n SpyStore
```

.NET Core SDK 提供了大量用于创建解决方案和项目的项目模板。许多模板都有额外的命令行选项用于配置项目。例如，`classlib` 模板选项包括项目名称、输出目录和框架版本。

要创建两个名为 `SpyStore.Dal` 和 `SpyStore.Models` 的新类库项目，请使用 `classlib` 模板执行 `dotnet new`，设置项目名称、项目目录和目标框架（每条命令占一行）：

```
dotnet new classlib -n SpyStore.Dal -o .\SpyStore.Dal -f netcoreapp2.1
dotnet new classlib -n SpyStore.Models -o .\SpyStore.Models -f netcoreapp2.1
```

**注意**

创建解决方案和项目时，解决方案、项目和目录名称的大小写很重要。创建引用或将项目添加到解决方案时，如果你使用的是 Windows，则忽略大小写。如果你使用的是区分大小写的操作系统（如 MacOS 或 Linux），则在创建引用时大小写很重要。

要将项目添加到解决方案，请使用 `add` 命令并指定要添加的项目目录。使用以下命令将新创建的项目添加到解决方案：

```
dotnet sln SpyStore.sln add SpyStore.Dal
dotnet sln SpyStore.sln add SpyStore.Models
```

#### 向项目添加 NuGet 包

.NET Core CLI 还支持向你的项目添加 NuGet 包。例如，要将 Entity Framework Core 添加到 `SpyStore.Dal` 项目，请在项目目录中打开命令窗口。调用 `dotnet add package` 并指定包名称，如下所示：

```
dotnet add package Microsoft.EntityFrameworkCore
```

**注意**

暂时不要执行上述命令——将适当的包添加到你的项目将在后续章节中介绍。

**注意**

`dotnet` 命令行选项的详细说明请参见此处：[`https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-new?tabs=netcore21`](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-new%253Ftabs%253Dnetcore21)。

### 使用 Visual Studio 创建解决方案和项目

在 Visual Studio 中创建解决方案和项目的过程与在完整 .NET Framework 中相同。与运行上述批处理文件相比，在 Visual Studio 中复制该过程要慢得多，而且需要更多手动操作。

**注意**

如果你已经创建了解决方案和项目，请跳过本节。

#### 创建空白解决方案

在创建多项目解决方案时，我倾向于从一个空白解决方案开始。当然，如果你愿意，也可以先创建一个新项目，然后重命名解决方案。首先，打开 Visual Studio 2019，选择“创建新项目”，如图 1-2 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig2_HTML.jpg](img/416920_2_En_1_Fig2_HTML.jpg)

图 1-2 使用 Visual Studio 创建新解决方案

**注意**

所有这些截图均使用 Visual Studio 2019 创建。如果你使用的是 Visual Studio 2017，操作流程相同，只是界面会略有不同。

在“创建新项目”对话框中，在搜索框中输入“Solution”，选择“空白解决方案”模板，然后点击“下一步”，如图 1-3 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig3_HTML.jpg](img/416920_2_En_1_Fig3_HTML.jpg)
图 1-3 使用 Visual Studio 创建新的空白解决方案

在“配置新项目”对话框中，将项目名称改为 `SpyStore`，并根据需要更新位置，如图 1-4 所示。然后点击“创建”。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig4_HTML.jpg](img/416920_2_En_1_Fig4_HTML.jpg)
图 1-4 配置空白解决方案

## 添加类库

在 Visual Studio 中打开解决方案后，即可添加项目。在解决方案资源管理器中，右键单击解决方案名称，选择“添加” ➤ “新建项目…”。在“添加新项目”对话框中，选择左侧的“.NET Core”模板菜单项，然后在中间区域选择“类库 (.NET Core)”。将名称改为 `SpyStore.Dal`，然后点击“确定”。如图 1-5 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig5_HTML.jpg](img/416920_2_En_1_Fig5_HTML.jpg)
图 1-5 添加类库 (.NET Core)

### Visual Studio 的怪癖

通过 Visual Studio 添加类库时，项目的 .NET Core 目标框架版本将设置为开发机器上安装的最高版本。即使在解决方案目录中创建了 `global.json` 文件，情况也是如此。

#### 注意

通过命令行创建项目时，可以像上一节那样指定目标框架，因此下一步并非必需。

要修正此问题，请右键单击项目名称，选择“属性”。在“应用程序”选项卡中，将目标框架更改为 .NET Core 2.1，如图 1-6 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig6_HTML.jpg](img/416920_2_En_1_Fig6_HTML.jpg)
图 1-6 更新目标框架

你也可以通过更新项目文件来更改目标框架。现在可以直接在 Visual Studio 2017 和 2019 中编辑 .NET Core 项目文件。在解决方案资源管理器中右键单击项目，选择“编辑 `SpyStore.Dal.csproj`”。更新项目文件以匹配清单 1-3。

```xml
<TargetFramework>netcoreapp2.1</TargetFramework>
```

清单 1-3 更新后的项目文件

重复此过程，创建另一个名为 `SpyStore.Models` 的类库。

## 添加单元测试库

添加 xUnit 测试库的过程与此相同。右键单击解决方案，选择“添加新项目”，然后选择“xUnit 测试项目 (.NET Core)”。将名称改为 `SpyStore.Dal.Tests`，如图 1-7 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig7_HTML.jpg](img/416920_2_En_1_Fig7_HTML.jpg)
图 1-7 添加 `SpyStore.Dal.Test` 项目

像处理类库一样，将目标框架更新为 `netcoreapp2.1`。然后，重复此过程，添加另一个 xUnit 测试项目，命名为 `SpyStore.Service.Tests`。

## 添加 API 服务项目

要添加 ASP.NET Core 项目，首先从一个大型模板开始，然后从中细化选项。右键单击解决方案，选择“添加新项目”，然后点击“ASP.NET Core Web 应用程序”模板。将名称改为 `SpyStore.Service`，然后点击“确定”，如图 1-8 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig8_HTML.jpg](img/416920_2_En_1_Fig8_HTML.jpg)
图 1-8 添加 ASP.NET Core Web 服务项目

首先，在“新建 ASP.NET Core Web 应用程序”对话框顶部附近选择正确的 ASP.NET Core 目标框架版本。选择 ASP.NET Core 2.1 后，该版本的所有可用模板都会显示出来。项目将使用正确的目标框架创建，因此无需像类库那样进行修正。

选择名为“API”的模板。这将创建一个针对构建 RESTful 服务进行优化的 ASP.NET Core 应用程序。为简化本文内容，请务必取消选中“为 HTTPS 配置”。如果选中，应用程序将设置为重定向到 HTTPS，并在生产环境中使用 HSTS。在实际应用中，应保持该复选框选中。配置好的选项如图 1-9 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig9_HTML.jpg](img/416920_2_En_1_Fig9_HTML.jpg)
图 1-9 配置 Web 服务项目

## 添加 Web 应用程序项目

在解决方案资源管理器中右键单击解决方案名称，选择“添加新项目”，然后点击“ASP.NET Core Web 应用程序”模板。将名称改为 `SpyStore.Mvc`，然后点击“确定”，如图 1-10 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig10_HTML.jpg](img/416920_2_En_1_Fig10_HTML.jpg)
图 1-10 添加 ASP.NET Core Web 应用程序项目

再次确保设置了正确的 ASP.NET Core 目标框架。选择名为“Web 应用程序 (模型-视图-控制器)”的模板。这将创建一个基于 MVC 模式的 ASP.NET Core Web 应用程序。务必取消选中“为 HTTPS 配置”，如图 1-11 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig11_HTML.jpg](img/416920_2_En_1_Fig11_HTML.jpg)
图 1-11 配置 ASP.NET Core Web 应用程序

#### 注意

随着所有 ASP.NET 框架合并为一个框架，MVC 和 WebAPI 的区分名称在技术上已不复存在。ASP.NET Core 将 WebAPI 风格的应用称为 ASP.NET Core Web 服务，将基于模型-视图-控制器模式的应用称为 ASP.NET Core Web 应用程序。在本文中，为简单起见，我仍将分别称它们为 Web API 和 MVC 应用程序。

## 使用 Visual Studio Code 创建解决方案和项目

Visual Studio Code 没有内置创建解决方案或项目的功能。相反，你需要使用 .NET Core 命令行界面。本章前面描述的用于创建解决方案、项目和项目引用的同一批处理文件，可以在 Visual Studio Code 的终端窗口中使用。

## 将 C# 版本设置为最新

无论你是使用 Visual Studio 还是 .NET Core CLI 创建项目，它们都配置为使用 C# 的最新主要生产版本。项目可以配置为使用特定版本的 C#，或编译器支持的最新版本。

对于本书，所有项目都需要将版本设置为最新版本。通过编辑项目属性或直接编辑项目文件来设置版本。

### 使用项目属性图形界面

右键单击项目名称，选择“属性”，然后导航到“生成”选项卡。确保配置设置为“所有配置”，然后单击“高级”按钮，如图 1-13 所示。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig13_HTML.jpg](img/416920_2_En_1_Fig13_HTML.jpg)
图 1-13 访问高级生成选项

在下一个对话框中，为“语言版本”选项选择“C# 最新次要版本 (`latest`)”，如图 1-14 所示。虽然对话框窗口在描述中使用了“次要”一词，但添加到项目文件中的值是 `latest`，这会将项目设置为使用编译器支持的最新版本。

![../images/416920_2_En_1_Chapter/416920_2_En_1_Fig14_HTML.jpg](img/416920_2_En_1_Fig14_HTML.jpg)
图 1-14 选择 C# 的最新版本

### 直接编辑项目文件

Visual Studio（2017 和 2019）允许通过 Visual Studio 直接编辑 .NET Core 项目文件。与之前需要在外部文本编辑器中编辑文件然后重新加载项目的方法相比，这大大改进了工作流程。为此，请在解决方案资源管理器中右键单击项目，然后选择“编辑 `<项目名称>.csproj`”。通过添加 `LangVersion` 节点来更新包含 `TargetFramework` 节点的 `PropertyGroup`，如清单 1-4 所示。

```
netcoreapp2.1
latest
```
#### 清单 1-4
为 `C# 7.3`（最新次要版本）更新的项目版本

### 注意
如果使用 `Visual Studio Code`，项目文件会直接显示在文件夹中，并且可以就地编辑。
更新所有项目以使用 `C#` 的最新版本。

## 总结
在本章中，您了解了 `.NET` 的演进以及 `.NET Core`、`ASP.NET Core` 和 `Entity Framework Core` 的创建过程。我介绍了创建这些新框架的原因、一些主要的设计目标，以及为什么 `.NET Core` 不与完整的 `.NET Framework` 向后兼容。您还了解了 `.NET Core` 的跨平台能力以及作为开发人员现在可以使用的部署选项。

您安装了 `.NET Core` 运行时和 `.NET Core SDK`，以及您选择的开发工具。然后，您使用 `.NET Core` 命令行界面 (`CLI`) 创建了本书中将使用的解决方案和项目。您还了解了如何使用 `Visual Studio` 创建解决方案和项目。

下一章将向您介绍 `Entity Framework Core`，您将开始为 `SpyStore` 示例应用程序构建数据访问层。

```
脚注 1   2
```