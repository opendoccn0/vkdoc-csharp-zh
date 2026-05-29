# 现在你可以在 Docker 容器中进行开发，当准备将应用程序迁移到集成/测试环境时，只需将容器从一个环境移动到另一个环境即可。无需安装或复杂的部署！当准备投入生产时，你也可以直接将容器移动到生产服务器。开发人员曾自豪地宣称“在我机器上能跑！”的生产发布问题时代已经一去不复返了。

## 性能

`ASP.NET Core` 应用程序在基准测试中始终名列前茅。这是因为在设计目标中，性能被视为一等公民。完整的 `.NET Framework` 在过去 15 年中变得极其庞大，要从难以更改的代码中榨取性能，即便不是不可能，也是极其困难的。

由于 `.NET Core` 在很大程度上是对平台和框架的重写，`.NET Core` 的构建者能够在开发之前和开发过程中考虑优化，而不仅仅是在平台开发之后。这句话中最关键的部分是“之前”。性能现在已成为架构和开发决策中不可或缺的一部分。

## 使用 .NET Standard 的可移植类库

`.NET Standard` 库是所有 .NET 运行时上可用的 .NET API 的正式规范。其目的是在 .NET 生态系统中建立更高的一致性。通过 `.NET Standard` 可以实现以下关键场景：

*   为所有 .NET 实现定义一组统一的基类库 API，与工作负载无关
*   使开发人员能够生成可在不同 .NET 实现中使用的可移植库
*   减少（或消除）共享资源的条件编译

任何针对特定 `.NET Standard` 版本的程序集，都可以被任何其他针对相同 `.NET Standard` 版本的程序集访问。各种 .NET 实现都针对特定版本的 `.NET Standard`。有关 `.NET Standard Library` 以及跨平台、框架和版本的完整兼容性图表，请参阅 [`https://docs.microsoft.com/en-us/dotnet/standard/net-standard`](https://docs.microsoft.com/en-us/dotnet/standard/net-standard) 上的图表。

## 可移植或独立部署模型

与完整的 `.NET Framework` 不同，`.NET Core` 支持真正的平台并行安装。安装其他版本的 `.NET Core` 框架不会影响现有的安装或应用程序。这扩展了 `.NET Core` 应用程序的部署模型。

可移植应用程序配置为针对目标机器上安装的特定 `.NET Core` 版本，并且部署中仅包含特定于应用程序的包。这保持了较小的安装体积，但要求目标框架版本已安装在机器上。

独立部署包含所有应用程序文件以及目标平台所需的 `CoreFX` 和 `CoreCLR` 文件。这显然会使安装体积更大，但将应用程序与任何机器范围的问题（例如有人删除了所需版本的 `.NET Core`）隔离开来。

## 完整的命令行支持

考虑到并非所有人都会使用 Visual Studio 来开发 `.NET Core` 应用程序，团队决定在 Visual Studio 工具之前优先关注命令行支持。在 `.NET Core 2.0` 之前的每个版本中，工具支持都落后于使用文本编辑器和 `.NET Core CLI` 所能完成的工作。

自 `.NET Core 1.0` 发布以来（当时工具甚至还未达到 RTM 阶段），工具支持已取得长足进步，但它仍然落后于可用于 `.NET Framework` 应用程序的 Visual Studio 工具。

## 开源

如前所述，微软已将 `.NET Core` 及相关框架作为真正的开源项目发布。初始版本有超过 10,000 名成员提供意见和/或代码，并且这个数字还在持续增长。

## 与 .NET Framework 的互操作性

随着 Visual Studio 15.3 和 `.NET Core 2.0` 的发布，你现在可以从 `.NET Standard` 库中引用 `.NET Framework` 库。这一最新补充为将现有代码从现有应用程序迁移到 `.NET Core` 提供了更好的机制。

当然，也存在一些限制。你引用的程序集只能使用 `.NET Standard` 中支持的类型。虽然使用包含 `.NET Standard` 中不存在的 API 的程序集可能可以工作，但这并非受支持的场景，你需要进行广泛的测试。

## .NET Core 的组成

总的来说，`.NET Core` 由四个主要部分组成。

*   `.NET Core` 运行时
*   一组框架库
*   SDK 工具和 `dotnet` 应用程序主机
*   语言编译器

### .NET Core 运行时 (CoreCLR)

这是 `.NET Core` 的基础库。它包括垃圾回收器、JIT 编译器、基础 .NET 类型以及许多底层类。运行时提供了 `.NET Core` 框架库 (`CoreFX`) 与底层操作系统之间的桥梁。仅包含那些与运行时内部工作有强依赖关系的类型。大部分类库都是作为独立的 NuGet 包实现的。

`CoreCLR` 力求最小化实现的代码量，将许多框架类的具体实现留给 `CoreFX`。这提供了一个更小、更敏捷的代码库，可以快速修改和部署以修复错误或添加功能。`CoreCLR` 本身做的事情不多。此处定义的任何库代码都会编译到程序集 `System.Private.CoreLib.dll` 中，顾名思义，该程序集不打算在 `CoreCLR` 或 `CoreFX` 之外使用。

`CoreCLR` 提供的其他工具包括 `ILDASM` 和 `ILASM`（你在本书前面使用过的程序的 .NET Core 版本），以及一个测试主机，它是一个用于从命令行运行 IL DLL 的小型包装器。

### 框架库 (CoreFX)

这是一组 `.NET Core` 基础库，包括用于集合、文件系统、控制台、XML、`async` 以及许多其他基础项的类。这些库构建在 `CoreCLR` 之上，并为其他框架提供与运行时交互的接口点。除了 `CoreFX` 中包含的特定 `CoreCLR` 实现外，其余库都与运行时和平台无关。`CoreCLR` 包含 `mscorlib.dll`，它是 `CoreCLR` 的公共接口。`CoreCLR` 和 `CoreFX` 共同组成了 `.NET Core`。

### SDK 工具和 dotnet 应用程序主机

SDK 工具中包含 .NET 命令行界面 (CLI)，用于构建 `.NET Core` 应用程序和库。`dotnet` 应用程序主机是运行 CLI 命令（包括 `.NET Core` 应用程序）的通用驱动程序。

CLI 命令和 `.NET Core` 应用程序通过 `dotnet` 应用程序主机启动。要查看实际效果，请打开一个命令窗口（不必是 Visual Studio 开发人员命令提示符）并输入以下内容：

```
dotnet --version
```

这将执行 `dotnet` 应用程序主机，并显示当前安装且路径可访问的 `.NET Core` SDK 版本。CLI 附带了许多开箱即用的命令，最常用的命令列于表 31-1 中。

**表 31-1.** 常用 .NET Core CLI 命令

| 命令 | 用途说明 |
| --- | --- |
| `--help` | 显示帮助信息。 |
| `--version` | 列出 .NET Core SDK 的版本。 |
| `--info` | 列出 .NET Core 命令行工具和共享框架主机的版本。 |
| `new` | 初始化一个示例 .NET Core 控制台应用程序。 |
| `restore` | 恢复给定应用程序的依赖项。从 2.0 版本开始，该命令在 `build` 和 `run` 命令中隐式执行。 |
| `build` | 构建 .NET Core 应用程序。 |
| `clean` | 清理项目的输出。 |
| `publish` | 发布 .NET 可移植或自包含应用程序。 |
| `run` | 从源代码运行应用程序。 |
| `test` | 使用指定的测试运行器运行测试。 |
| `pack` | 从源代码创建 NuGet 包。 |

除了 CLI 的内置命令外，框架还可以添加额外的命令行选项。例如，Entity Framework Core 引入了一系列用于迁移和数据库更新的命令。你将在下一章中使用这些命令。

## 语言编译器

.NET 编译器平台（“Roslyn”）提供了开源的 C# 和 Visual Basic 编译器，并附带丰富的代码分析 API。虽然 .NET Core 2.0 版本增加了一些 Visual Basic 支持，但 C# 仍然是主要语言，并受所有 .NET Core 框架支持。

## .NET Core 支持生命周期

尽管 .NET Core 是开源的，但它由微软提供支持。每个版本都有定义的生命周期，并分为两类：长期支持（LTS）和当前版本（以前称为快速通道支持）。每个主要和次要版本通常会在补丁保持最新（例如 1.0.1）的情况下支持三年，但也有一些例外，如下所述。

LTS 版本包括：

*   主要版本（例如 1.0、2.0）
*   在 LTS 版本正式发布（GA）后支持三年

# .NET Core 版本支持与安装

## 版本支持策略

*   或者，在下一个 LTS 版本发布后支持一年（以时间较短者为准）

当前版本包括：

*   次要版本（例如 `1.1`、`1.2`）
*   在其父级 LTS 版本的同一三年窗口期内受支持
*   在后续当前版本正式发布后支持三个月
*   或者，在后续 LTS 版本正式发布后支持一年

如果这看起来有点复杂和令人困惑，你不会有任何异议。微软产品的许可从来都不简单，`.NET Core` 似乎也不例外。请务必让你的法律团队访问 [`https://www.microsoft.com/net/core/support`](https://www.microsoft.com/net/core/support) 以获取更多信息并确保合规。

> **注意**
>
> 在 `.NET Core 2.0` 的发行说明中提到，`.NET Core 1.1` 已加入 `.NET Core 1.0` 成为 LTS 支持产品，而非当前版本。

## 安装 .NET Core 2.0

如果你尚未安装 `Visual Studio 2017`，请确保按照第 2 章的说明，至少安装以下工作负载：

*   .NET 桌面开发
*   ASP.NET 和 Web 开发
*   .NET Core 跨平台开发

你必须运行至少 `15.3` 版本的 `Visual Studio 2017` 才能使用 `.NET Core 2.0`。此外，在撰写本文时，`.NET Core 2.0 SDK` 必须单独安装，可以从 [`https://dot.net/core`](https://dot.net/core) 下载。

安装 `Visual Studio 15.3` 和 `.NET Core 2.0 SDK` 后，打开命令提示符并执行以下命令：

```
dotnet –version
```

你应该会在控制台窗口中看到 `2.0.0`（如果版本更高，则取决于你阅读本书的时间）。接下来，执行以下命令：

```
dotnet --info
```

你应该会在控制台窗口中看到以下内容：

```
.NET Command Line Tools (2.0.0)
Product Information:
Version:            2.0.0
Commit SHA-1 hash:  cdcd1928c9
Runtime Environment:
OS Name:     Windows
OS Version:  10.0.16257
OS Platform: Windows
RID:         win10-x64
Base Path:   C:\Program Files\dotnet\sdk\2.0.0\
Microsoft .NET Core Shared Framework Host
Version  : 2.0.0
Build    : e8b8861ac7faf042c87a5c2f9f2d04c98b69f28d
```

这将确认你已安装了适用于本书最后章节的正确版本。

## 与完整 .NET Framework 的比较

虽然 `.NET Core` 使用 `C#` 和许多与完整 `.NET Framework` 相同的 API，但存在一些重要差异，如下所示：

*   扩展的平台支持
*   开源
*   支持的应用程序模型数量减少
*   实现的 API 和子系统更少

前两项已在本章中介绍过，因此以下部分将介绍其余项目。

### 支持的应用程序模型数量减少

如前所述，`.NET Core` 不支持所有 `.NET Framework` 应用程序模型，尤其是那些直接构建在 Windows 技术之上的模型。此外，所有 `.NET Core` 应用程序最终都归结为控制台应用程序或类库。即使是 `ASP.NET Core` 应用程序也只是创建 Web 主机的控制台应用程序，你将在第 33 章和第 34 章中看到这一点。

### 实现的 API 和子系统更少

完整的 `.NET Framework` 非常庞大，试图一次性更改所有 API 几乎是不可能完成的任务。遵循敏捷原则，`.NET Core` 的开发人员确定了支持 `.NET Core 1.0` 的最小可行产品是什么，并发布了刚好满足这些要求的内容。`.NET Core` 的每个后续版本都包含了更多来自完整 `.NET Framework` 的 API，其中 `2.0` 版本实现了超过 `32,000` 个 API。

`.NET Core` 仅实现了完整 `.NET Framework` 中的一部分子系统，目标是实现更简单的实现和编程模型。例如，虽然支持反射，但不支持代码访问安全性（CAS）。

### 总结

本章的目的是通过展示完整 `.NET Framework` 和 `.NET Core` 之间的异同，为接下来的三章奠定基础。正如你将在后续章节中看到的，开发 `.NET Core` 应用程序类似于开发 `.NET Framework` 应用程序。可用的框架更少，可用的原始 API 数量也更少，但除此之外，它只是 `C#` 代码。

`.NET Core` 有许多设计目标，团队（包括全球开源开发者社区）在短时间内完成了令人难以置信的工作，为 `.NET` 开发者提供了一套令人惊叹的工具，可用于跨平台开发和部署。

> **注意**
>
> 接下来的三章，涵盖 `EF Core 2.0`（第 32 章）和 `ASP.NET Core 2.0`（第 33 章和第 34 章），由于篇幅限制，所能涵盖的内容有限。为了更深入地探索这些主题，以及如何在 `.NET Core` 中使用 JavaScript UI 框架，我建议阅读我的另一本书《使用 Visual Studio 2017 构建 Web 应用程序》，该书可在 [`https://www.amazon.com/Building-Applications-Visual-Studio-2017/dp/1484224779/`](https://www.amazon.com/Building-Applications-Visual-Studio-2017/dp/1484224779/) 获取。