# 1. Entity Framework Core 简介

ADO.NET 包含了 .NET 开发人员为应用程序创建数据访问层所需的一切，但几乎没有什么（如果有的话）是为开发人员自动完成的。例如，ADO.NET 要求开发人员首先创建连接、SQL 语句、命令和数据读取器，然后将数据库中的数据转换为应用程序中用于建模领域的 .NET 类。当用户完成对数据的更改后，开发人员基本上需要反向操作，以持久化对数据的任何添加、删除或更改。

编写 ADO.NET 数据访问代码需要时间，而且不同应用程序之间的代码大体相同，只是更换了 SQL 语句（或存储过程）和模型类。开发人员不应将时间花在数据访问的管道工程上，而应专注于添加功能，打造与竞争对手应用程序的差异化优势。这些功能可能意味着业务兴隆与初创公司失败之间的区别。

.NET 中对象关系映射框架（通常称为 ORM）的出现，通过管理大部分数据访问任务，极大地改善了数据访问的体验。开发人员只需在领域模型和数据库之间建立映射，绝大部分的创建、读取、更新和删除（CRUD）操作都由 ORM 处理。这使得开发人员可以专注于应用程序的业务需求。

> **注意**
> 如果这听起来好得令人难以置信，那确实如此。ORM 并非骑着彩虹而来的神奇独角兽。每个决策都涉及权衡取舍。ORM 减少了开发人员创建数据访问层的工作量，但如果使用不当，也可能引入性能和扩展性问题。与任何决策一样，在将某个框架单方面添加到你的开发技术栈之前，请确保你了解其优缺点。我发现 Entity Framework 6.x 和 Entity Framework Core 都是我工具箱中极其有价值的工具。我也只将 EF 用于 CRUD 操作，而使用 T-SQL 进行服务器端集合操作。

微软进入 ORM 领域的作品是 Entity Framework（或简称为 EF）。它随 .NET 3.5 Service Pack 1 一起推出，最初的版本饱受诟病，包括针对 EF 1.0 版本的一次（现在）臭名昭著的“不信任投票”。微软的 EF 团队一直致力于发布新版本，自第一个版本以来，EF 经历了渐进式以及革命性的变化。完整 .NET Framework 的当前版本是 EF 6.1.3，并在 .NET 开发社区中被广泛使用。

Entity Framework Core（通常称为 EF Core）是基于 .NET Core 对 Entity Framework 的完全重写，是 GitHub 上的一个开源项目（[`https://github.com/aspnet`](https://github.com/aspnet)）。这个新版本的 EF 旨在除 Windows 之外，还能在 MacOS 和 Linux 等多个平台上运行。除了支持不同平台外，这次重写还启用了无法合理添加到先前 EF 版本中的额外功能。这包括支持非关系型数据存储和内存数据库（对单元测试非常有帮助）、部署到手机和平板电脑，以及通过框架的模块化来减少 EF 的安装占用空间。

与先前版本的 EF 相比，一个重大变化（对你们中的一些人而言）是，将不再添加对实体设计器的支持——EF Core 仅支持 Code First 开发范式，无论是从现有数据库开始还是创建新数据库。如果你当前正在使用 Code First，可以安全地忽略前一句。

当 .NET Core 及相关框架（包括 ASP.NET Core 和 EF Core）于 2016 年 6 月达到 RTM 阶段时，EF 因其产品中缺失的功能列表（与 EF 6.x 相比）而受到了相当多的批评。已发布的功能是可靠的，并且性能显著优于其 EF 6.x 对应版本，但如果你的应用程序需要任何缺失的功能，EF 6.x 是唯一的选择。EF Core 1.1 版本于 2016 年 11 月 14 日发布，显著缩小了 EF 6.x 和 EF Core 之间的差距。EF Core 1.1 是本书使用的版本。

> **注意**
> EF 6 与 EF 当前生产版本的完整比较可在此处查看：[`https://docs.microsoft.com/en-us/ef/efcore-and-ef6/features`](https://docs.microsoft.com/en-us/ef/efcore-and-ef6/features)，EF Core 的路线图可在 GitHub 上查看：[`https://github.com/aspnet/EntityFramework/wiki/Roadmap`](https://github.com/aspnet/EntityFramework/wiki/Roadmap)。

两个章节远不足以涵盖 Entity Framework Core 的全部内容，这也不是为了成为 EF Core 的详尽参考。但它涵盖了大多数（如果不是全部）业务线应用程序所需的内容，并包含了你需要了解的、在项目中有效使用 EF Core 的知识。

> **注意**
> 如果你没有阅读引言，那么简而言之的版本是这样的：本书涵盖了构建一个名为 SpyStore 的虚构电子商务网站。它大致基于随 .NET 1.1 SDK 作为示例应用程序提供的 IBuySpy 数据库。前两章构建数据访问层，下一章构建一个公开数据访问层的 RESTful 服务，接着两章在 Core MVC 中构建用户界面。本书的其余部分侧重于前端技术，包括构建工具、TypeScript，以及不同的 JavaScript 框架，包括 Angular 2、React 和 Aurelia。

## SpyStore 数据库

在本章中，你将开始为 SpyStore 数据库构建数据访问库。该数据库非常简单：六个相关表、两个计算列、一个存储过程、一个用户定义函数、用于主键的 `Identity` 列以及用于并发检查的 `timestamps`。图 1-1 展示了 SpyStore 数据库的实体关系图（ERD）。

![A416920_1_En_1_Fig1_HTML.jpg](img/A416920_1_En_1_Fig1_HTML.jpg)

图 1-1. SpyStore 数据库

你将使用 Code First 模式构建此数据库。作为参考，完整的数据库创建脚本 `SpyStoreDatabase.sql` 包含在本章的可下载代码中。

> **注意**
> 本书中创建的数据库和网站并非功能齐全的电子商务网站，而仅仅是用于展示所涵盖框架和语言的技术与概念的演示代码。因此，我们忽略了诸如安全性、身份验证、授权以及很大程度上错误处理等重要主题。如果它看起来像一个存在缺陷的简单化设计，那是有意为之！

## 安装 Visual Studio 2017 和 .NET Core

.NET Core 及其相关框架目前与 Visual Studio 分开发布，因此你需要分别安装 Visual Studio 和 .NET Core。当工具完全成熟后，体验将得到显著改善。

### 安装 Visual Studio

如果你尚未安装 Visual Studio 2017，可以在 [`https://www.visualstudio.com/en-us/visual-studio-homepage-vs.aspx`](https://www.visualstudio.com/en-us/visual-studio-homepage-vs.aspx) 获取免费的社区版。本书中的所有 .NET 示例均可在免费社区版以及付费版本上运行。VS2017 的安装体验与之前的版本有很大不同。功能被划分为多个工作负载。请确保选中“ASP.NET 和 Web 开发”以及“.NET Core 跨平台开发”工作负载，以包含 .NET Core、ASP.NET Core 和 Entity Framework Core，如图 1-2 所示。

![A416920_1_En_1_Fig2_HTML.jpg](img/A416920_1_En_1_Fig2_HTML.jpg)

图 1-2. 安装 Visual Studio 2017

> **注意**
> 本书编写时使用的是 Visual Studio 2017 的 2017 年 1 月 28 日发布候选版（发行说明和下载地址在此：[`https://www.visualstudio.com/en-us/news/releasenotes/vs2017-relnotes`](https://www.visualstudio.com/en-us/news/releasenotes/vs2017-relnotes)）以及 .NET Core 工具集的预览版 4（随 Visual Studio 2017 安装）。最新的 .NET Core SDK（包括 x86 和 x64 版本）可在此处获取：[`https://github.com/dotnet/core/blob/master/release-notes/rc3-download.md`](https://github.com/dotnet/core/blob/master/release-notes/rc3-download.md)。从历史上看，RC 标签应用于产品准备完全发布（仅剩错误修复和安全修复）的阶段。但这并非绝对保证，如果你使用的是完全发布的版本，你的界面和工作流程在 Visual Studio 和 Visual Studio .NET Core 工具集方面可能会略有不同。

Visual Studio Code 是一个新工具（也是免费的），可在 Linux 和 Mac 上运行，并与 .NET Core 配合使用。此外，还有适用于 Mac 的 Visual Studio 2017 早期版本。虽然本书中未使用它来构建 .NET Core 应用程序，但本书中的所有工作都可以使用 Visual Studio Code 或适用于 Mac 的 Visual Studio 2017 来完成。

## 安装 .NET Core SDK

微软在 `http://www.dot.net` 为所有 .NET 相关内容设立了一个主页。从这里可以访问所有已发布的 .NET 版本（包括 .NET Core）。本书使用的是 .NET Core 版本 1.1，在撰写本文时，这是当前发布版本。

注意：对于 .NET Core，微软采用了不同的发布方式。长期支持（LTS）版本在下一个 LTS 版本发布后至少支持一年，并被区分为主版本（例如 1.0、2.0）。它们只会通过关键修复进行更新。版本 1.0.3 是生产环境中的 LTS 版本。当前版本是最新发布的次版本（例如 1.1、2.1），将在下一个次版本发布后支持三个月。关于支持生命周期的完整说明可在此处找到：`https://www.microsoft.com/net/core/support`。

要安装 .NET SDK（需要同时安装 x86 和 x64 版本），请从此处下载：`https://github.com/dotnet/core/blob/master/release-notes/rc3-download.md`。安装完成后，要确认当前安装的版本，请在命令提示符中输入以下命令：

```
dotnet
dotnet --info
```

`dotnet` 命令会显示你机器上 .NET Core 的版本（你的输出可能因安装的版本而异）：

```
C:\Users\skime>dotnet
Microsoft .NET Core Shared Framework Host
Version  : 1.1.0
Build    : 928f77c4bc3f49d892459992fb6e1d5542cb5e86
Usage: dotnet [common-options] [[options] path-to-application]
Common Options:
--help                    Display .NET Core Shared Framework Host help.
--version                 Display .NET Core Shared Framework Host version.
Options:
--fx-version    Version of the installed Shared Framework to use to run the application.
--additionalprobingpath    Path containing probing policy and assemblies to probe for.
Path to Application:
The path to a .NET Core managed application, dll or exe file to execute.
If you are debugging the Shared Framework Host, set 'COREHOST_TRACE' to '1' in your environment.
To get started on developing applications for .NET Core, install the SDK from:
http://go.microsoft.com/fwlink/?LinkID=798306&clcid=0x409
```

`dotnet –info` 命令会显示你机器上 .NET Core 工具集的版本（你的输出可能因安装的版本而异）：

```
C:\Users\skime>dotnet --info
.NET Command Line Tools (1.0.0-rc3-004530)
Product Information:
Version:            1.0.0-rc3-004530
Commit SHA-1 hash:  0de3338607
Runtime Environment:
OS Name:     Windows
OS Version:  10.0.14986
OS Platform: Windows
RID:         win10-x64
Base Path:   C:\Program Files\dotnet\sdk\1.0.0-rc3-004530
```

在撰写本文时，.NET Core 框架的当前版本是 1.1.0，.NET Core 工具集的版本是 1.0.0-rc3-004530。

## .NET Core 命令行界面 (CLI)

刚才使用的命令是 .NET Core 命令行界面（CLI）的一部分。.NET Core 强调命令行支持，并且在许多方面，命令行工具集比 Visual Studio 中的 GUI 工具集更好。所有命令都以调用程序 `dotnet` 开头，后跟特定命令。.NET Core 生态系统中的每个框架都有自己的命令，包括 EF Core。在本书的 .NET 相关章节中，你将使用 Core CLI。

# 创建和配置解决方案与项目

关注点分离（SoC）是软件开发中的一项设计原则，应用程序根据不同的职责进行划分。这有助于实现更易于维护的代码和更清晰的实现。在本书中，数据访问层、RESTful 服务以及每个 UI 都将遵循此原则进行开发。

数据访问层将在其自己的解决方案中按照仓储模式进行开发。仓储模式使调用代码无需了解数据访问的具体实现细节。该解决方案包含两个项目，一个用于保存应用程序模型，另一个用于保存所有 EF Core 代码。这种进一步的分离使得 Core MVC 应用程序能够引用强类型模型，而无需同时包含所有 EF Core 代码，并且随着测试项目的添加，解决方案中会加入更多项目。

## 创建解决方案和项目

首先创建一个新的解决方案和控制台应用程序项目。通常，数据访问层仅使用类库构建，但由于当前 .NET Core 版本中的一个问题，迁移只能在控制台应用程序项目上运行。在 Visual Studio 的“开始屏幕”中，点击“新建项目”下的“更多项目模板...”，如图 1-3 所示。

![A416920_1_En_1_Fig3_HTML.jpg](img/A416920_1_En_1_Fig3_HTML.jpg)

图 1-3.

创建 SpyStore.DAL 项目和解决方案

在“新建项目”对话框中，选择位于“已安装” ➤ “Visual C#” ➤ “.NET Core”下的 `Console App (.NET Core)` 模板。将项目命名为 `SpyStore.DAL`，如图 1-4 所示。点击“确定”创建项目。

![A416920_1_En_1_Fig4_HTML.jpg](img/A416920_1_En_1_Fig4_HTML.jpg)

图 1-4.

创建 SpyStore.DAL 项目和解决方案

打开 `Program.cs`，并从 `Main` 方法中删除以下代码行：

```
Console.WriteLine("Hello World!");
```

编辑后，文件应包含以下内容：

```
using System;
class Program
{
    static void Main(string[] args)
    {
    }
}
```

注意：旧版本的 .NET 允许将数据访问库作为类库项目。.NET Core 则不同。如果你无法对某个项目执行 `dotnet run`，那么也无法执行 `dotnet ef`。这是因为 .NET Core 没有全局安装的框架，而是基于每个项目进行安装。因此，为了运行数据访问库的迁移，项目类型必须是控制台应用程序。

接下来，向解决方案中添加一个类库来存放模型。右键点击解决方案名称，选择“添加” ➤ “新建项目...”，如图 1-5 所示。

![A416920_1_En_1_Fig5_HTML.jpg](img/A416920_1_En_1_Fig5_HTML.jpg)

图 1-5.

添加新项目

选择 `Class Library (.NET Standard)` 模板，并将项目命名为 `SpyStore.Models`，如图 1-6 所示。与旧版 Visual Studio 一样，新项目会自动添加到解决方案中。点击“确定”创建新项目并关闭向导。

![A416920_1_En_1_Fig6_HTML.jpg](img/A416920_1_En_1_Fig6_HTML.jpg)

图 1-6.

添加 SpyStore.Models 项目

最后，添加单元测试项目。尽管有两个不同的单元测试项目模板，但我们将从头开始构建一个。右键点击解决方案，选择“添加” ➤ “新建项目...”，然后选择 `Console App (.NET Core)` 模板，并将项目命名为 `SpyStore.DAL.Tests`。点击“确定”创建新项目并关闭向导。

### 项目文件的变更

如果你一直在关注 .NET Core 的发展，会发现它经历了无数变化。最初名为 ASP.NET5，后来发展为 .NET Core、ASP.NET Core 和 EF Core。命令行工具从 `DNX` 和 `DNU` 变为了 `DOTNET`。项目文件最初是 `project.json` 和 `*.xproj`，然后（随着 VS2017 的发布）又恢复为 `*.csproj`。好消息是，随着 VS2017 的发布，这些剧烈的变化正在逐渐平息，整体格局开始趋于稳定。`project.json` 的移除使 .NET Core 项目重新兼容 MSBuild，并在工具方面与 .NET 家族的其他成员保持一致。

Visual Studio 2017 的 `<项目名称>.csproj` 文件相比旧版 Visual Studio 有一些不错的更新。最大的变化之一是用项目目录（也称为文件通配）取代了单个文件列表。这延续了 `project.json` 文件和 .NET Core 项目文件夹结构范围界定的主要优势之一。此外，项目的所有 NuGet 包信息都包含在此文件中（而不是单独的包文件），最后，还为 .NET Core 命令行工具添加了额外的节点（取代了 `project.json` 中的“tools”节点）。

VS2017 支持通过 Visual Studio 直接编辑项目文件。与之前需要在外部文本编辑器中编辑文件然后重新加载项目的方法相比，这大大改进了工作流程。

### 更新目标框架

Visual Studio 中的默认模板以 .NET Core 的 LTS 版本为目标，目前是 1.0.3。所有项目都需要更新到 1.1。右键点击 `SpyStore.DAL` 项目，选择“属性”。在“应用程序”选项卡上，将“目标框架”更改为 NETCoreApp 1.1，如图 1-7 所示。对 `SpyStore.DAL.Tests` 项目也执行相同操作。

![A416920_1_En_1_Fig7_HTML.jpg](img/A416920_1_En_1_Fig7_HTML.jpg)

图 1-7.

将目标框架更新为 NETCoreApp 1.1

接下来，右键点击 `SpyStore.Models` 项目，选择“属性”。对于此项目，将目标框架更新为 NETStandard 1.6，如图 1-8 所示。

![A416920_1_En_1_Fig8_HTML.jpg](img/A416920_1_En_1_Fig8_HTML.jpg)

图 1-8.

将目标框架更新为 NETStandard 1.6

## 使用 NuGet 包

EF Core 和其他 .NET Core 框架以 NuGet 包的形式分发。使用 Visual Studio 创建新项目时，实际并不包含 NuGet 包，仅包含对这些包的引用，因此需要还原这些包。大多数源代码控制系统也不包含包文件，因此从源代码控制加载项目时需要进行还原。这是一件好事，因为它可以节省模板文件和源代码控制系统中的大量空间。这也意味着你必须能够访问互联网才能使用 .NET Core 项目。

Visual Studio 在创建新项目时会执行包还原。当新项目向导完成时，解决方案资源管理器窗口中会短暂显示一条相关消息。当检测到项目文件发生更改时，Visual Studio 也会执行还原。也可以按需还原包。

注意

NuGet 的更新节奏相当快。如果在还原、更新或添加包时遇到错误，请尝试通过从 [`https://www.nuget.org/`](https://www.nuget.org/) 下载最新版本来更新你的 NuGet 包管理器版本。

### 手动还原包

可以通过包管理器控制台、命令提示符或通过 Visual Studio 使用 NuGet 包管理器 GUI 手动还原包。

#### 从 CLI 还原包

你可以使用 .NET Core CLI，通过在标准命令提示符中输入 `dotnet restore` 来还原解决方案（或项目）中的 NuGet 包。该命令会还原执行命令的目录树中及以下所有 `*.csproj` 文件对应的包。换句话说，如果你在解决方案级别输入该命令，则解决方案中所有项目的包都将被还原（当然，前提是它们位于同一目录树中）。如果你在项目级别输入该命令，则仅还原该项目的包。

#### 使用包管理器控制台还原

你也可以通过 Visual Studio 中的包管理器控制台 (PMC) 强制刷新包。要使用 PMC 还原包，首先选择“视图” ➤ “其他窗口” ➤ “包管理器控制台”将其打开。默认情况下，控制台窗口会加载到 Visual Studio 工作区的底部。

在提示符下输入相同的命令 (`dotnet restore`)。适用相同的规则——执行命令的目录下所有项目都将被更新。在这种情况下，PMC 中的默认项目设置无关紧要——重要的是 PMC 当前使用的目录。你可以通过在 PMC 提示符下输入 `dir` 来检查当前目录，并使用 `cd` 命令更改当前目录。

## 添加 Entity Framework Core

可以通过手动更新 `*.csproj` 文件、使用 PMC 或 NuGet 包管理器，将所需的 EF Core 包添加到项目中。最简单的方法是使用 NuGet 包管理器。

### 向 SpyStore.DAL 项目添加 EF 包

使用 NuGet 包管理器添加包与刚刚完成的更新包版本一样简单。右键单击 `SpyStore.DAL` 项目并选择“管理 NuGet 包”，打开 NuGet 包管理器。确保选中“包括预发行版”复选框，然后单击左上角的“浏览”，在搜索框中输入 `Microsoft.EntityFrameworkCore`。安装表 1-1 中显示的所有 `Microsoft.EntityFrameworkCore` 包。将搜索词更改为 `System.Linq.Queryable`，并添加表中的最后一个包。

表 1-1.

Entity Framework Core 包

| 包 | 版本 |
| --- | --- |
| `Microsoft.EntityFrameworkCore` 框架的核心包 | 1.1.0 |
| `Microsoft.EntityFrameworkCore.Design` EF Core 工具的共享设计时组件 | 1.1.0 |
| `Microsoft.EntityFrameworkCore.Relational` 关系数据库提供程序的共享组件 | 1.1.0 |
| `Microsoft.EntityFrameworkCore.Relational.Design` 关系数据库提供程序的共享设计时组件 | 1.1.0 |
| `Microsoft.EntityFrameworkCore.SqlServer` 适用于 EF Core 的 Microsoft SQL Server 数据库提供程序 | 1.1.0 |
| `Microsoft.EntityFrameworkCore.SqlServer.Design` 适用于 MS SQL Server 的设计时 EF Core 功能 | 1.1.0 |
| `Microsoft.EntityFrameworkCore.Tools` 适用于 EF Core 的 Visual Studio 命令 | 1.0.0-msbuild3-final |
| `Microsoft.EntityFrameworkCore.Tools.DotNet`（参见注释）适用于 EF Core 的 .NET Core SDK 命令行工具 | 1.0.0-msbuild3-final |

注意

在撰写本文时，`Microsoft.EntityFrameworkCore.Tools.DotNet` 包无法通过 NuGet 包管理器正确安装。该包必须像你接下来将要操作的那样，通过手动更新项目文件来安装。根据你阅读本书的时间，表 1-1 中的版本很可能会更新。在选择包时，请密切关注 NuGet 包管理器，确保你选择了正确的版本，尤其是在处理预发行包时。

### 使用 SpyStore.DAL.csproj 文件安装/更新包

你也可以直接在 `SpyStore.DAL.csproj` 文件中更新和安装 NuGet 包。右键单击 `SpyStore.DAL` 项目，然后选择“编辑 SpyStore.DAL.csproj”，如图 1-10 所示。

![A416920_1_En_1_Fig10_HTML.jpg](img/A416920_1_En_1_Fig10_HTML.jpg)

图 1-10.

编辑项目文件

工具引用被放置在其自己的项组中。.NET Core CLI 工具通过 `DotNetCliToolReference` 标签添加。添加一个新的 `ItemGroup`，然后添加以下标记。这将启用稍后将使用的 `dotnet ef` 命令行功能。

```
1.0.0-msbuild3-final
```

未来版本的 VS2017 可能会提供用户界面来执行此操作，但目前，手动输入这些值是使用预发行软件乐趣的一部分！

### 向 SpyStore.Models 项目添加 EF 包

`SpyStore.Models` 项目只需要添加两个包：

*   `Microsoft.EntityFrameworkCore (v1.1.0)`
*   `Microsoft.EntityFrameworkCore.SqlServer (v1.1.0)`

要添加它们，请打开 NuGet 包管理器并重复之前的步骤来添加这两个包。

### 向 SpyStore.DAL.Tests 项目添加包

`SpyStore.DAL.Tests` 项目需要添加以下包：

*   `xUnit (至少 2.2.0-beta5-build3474)`
*   `xunit.runner.visualstudio (至少 2.2.0-beta5-build1225)`
*   `Microsoft.NET.Test.Sdk (v15.0.0-preview-20170125-04)`
*   `Microsoft.EntityFrameworkCore (v1.1.0)`
*   `Microsoft.EntityFrameworkCore.Design (v1.1.0)`
*   `Microsoft.EntityFrameworkCore.Relational (v1.1.0)`
*   `Microsoft.EntityFrameworkCore.SqlServer (v1.1.0)`

要添加它们，请打开 NuGet 包管理器并重复之前的步骤来添加所需的包。

## 构建基础

创建数据访问层所遵循的流程是相当标准的，也是我自采用 ORM 以来已经熟练掌握的流程。

1.  创建上下文类。
2.  创建基础实体类。
3.  创建并配置模型类。
4.  将模型作为 `DbSet<T>` 添加到上下文中。
5.  创建迁移并运行它以更新数据库。
6.  为模型添加强类型仓库。

创建基础实体类是可选的，但通常这样做是为了保存所有实体共有的属性。添加自定义仓库实现也是可选的，并且在很大程度上取决于项目的架构。`DbContext` 提供了一些工作单元和仓库的实现细节，因此从技术上讲，包含任何超出此范围的仓库功能都是不必要的。然而，开发人员通常会添加自己的仓库实现，以便更严格地控制 CRUD 过程并提高代码复用性。

### 理解 DbContext 类

MSDN 库将 `DbContext` 实例定义为工作单元和仓储模式的结合体。它提供对数据模型中模型集合的访问（在需要时从数据存储中填充集合），公开集合上的 CRUD 功能（除了通过 `DbSet<T>` 专用集合类公开的功能之外），并将更改分组为单个调用，作为一个工作单元。表 1-2 和 1-3 列出了本书中使用的 `DbContext` 的一些属性和方法。

**表 1-3. DbContext 公开的部分方法**

| DbContext 方法 | 定义 |
| --- | --- |
| `Add<TEntity>` | 开始跟踪实体。当调用 `SaveChanges` 时，该实体将被插入到数据存储中。如果未指定类型，`DbContext` 将确定该实体应添加到哪个 `DbSet` 中。异步版本也可用。注意：通常使用 `DbSet<T>` 版本。 |
| `AddRange` | 将实体列表添加到更改跟踪器中，而不是一次只添加一个。实体不必全部属于同一类型。异步版本也可用。注意：通常使用 `DbSet<T>` 版本。 |
| `Find<TEntity>` | 在更改跟踪器中搜索由主键指定的实体。如果未找到，则查询数据存储以获取该实体。异步版本也可用。注意：通常使用 `DbSet<T>` 版本。 |
| `Remove<TEntity>` | 准备从数据存储中删除的实体。当调用 `SaveChanges` 时，该实体将从数据存储中删除。如果未指定类型，`DbContext` 将确定该实体应从哪个 `DbSet` 中移除。异步版本也可用。注意：通常使用 `DbSet<T>` 版本。 |
| `RemoveRange` | 准备要从数据存储中删除的实体列表，而不是一次只删除一个。实体不必全部属于同一类型。异步版本也可用。注意：通常使用 `DbSet<T>` 版本。 |
| `Update<TEntity>` | 准备要在数据存储中更新的条目。当调用 `SaveChanges` 时，该条目将被更新。如果未指定类型，`DbContext` 将确定该实体属于哪个 `DbSet`。异步版本也可用。注意：通常使用 `DbSet<T>` 版本。 |
| `SaveChanges` / `SaveChangesAsync` | 将所有实体更改保存到数据库，并返回受影响的记录数。 |
| `Entry(T entity)` | 提供对实体的更改跟踪信息和操作（例如更改 `EntityState`）的访问。 |
| `OnConfiguring` | 用于创建或修改此上下文选项的生成器。每次创建 `DbContext` 实例时执行。 |
| `OnModelCreating` | 在模型已初始化但尚未最终确定时调用。Fluent API 的方法放置在此方法中，以最终确定模型的形状。 |

**表 1-2. DbContext 公开的部分属性**

| DbContext 属性 | 定义 |
| --- | --- |
| `Database` | 提供对数据库相关信息和功能的访问，包括执行 SQL 语句。 |
| `Model` | 关于实体形状、实体之间关系以及它们如何映射到数据库的元数据。 |
| `ChangeTracker` | 提供对此上下文正在跟踪的实体实例的信息和操作的访问。 |

EF Core 数据访问层需要一个派生自 `DbContext` 基类的自定义类。下一节将介绍如何构建 `StoreContext` 类。

#### 创建 StoreContext 类

首先，在 `SpyStore.DAL` 项目中创建一个名为 `EF` 的新文件夹。在此文件夹中，添加一个名为 `StoreContext.cs` 的新类。将以下命名空间添加到该类中：

```
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Infrastructure;
using SpyStore.Models.Entities;
```

继承自 `DbContext` 并添加以下两个构造函数，如下所示：

```
namespace SpyStore.DAL.EF
{
    public class StoreContext : DbContext
    {
        public StoreContext()
        {
        }
        public StoreContext(DbContextOptions options) : base(options)
        {
        }
    }
}
```

第二个构造函数接受 `DbContextOptions` 类的一个实例。可以传入的选项包括数据库提供程序设置、连接弹性以及特定于应用程序的任何其他选项。这些选项通常通过依赖注入（DI）框架传入，例如 ASP.NET Core 中使用的框架。这允许自动化测试注入不同的实例以进行测试（例如 `InMemory` 提供程序），并配置 EF Core 以使用开发或生产服务器，而无需更改任何数据访问代码。

如果使用无参构造函数创建 `StoreContext` 类，EF Core 有一个回退机制，即 `OnConfiguring` 事件处理程序。

```
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
}
```

该事件在构造新的上下文类之后但在可以对该类调用任何方法之前触发。`DbContextOptionsBuilder` 类有一个名为 `IsConfigured` 的属性，如果在构造函数中配置了上下文，则该属性设置为 true，否则为 false。通过在 `OnConfiguring` 事件处理程序中检查此属性值，开发人员可以确保上下文已配置。虽然依赖注入是创建 `DbContext` 类新实例的首选方式，但 `OnConfiguring` 处理程序对于单元测试等情况很有用。它还用于确定创建和应用迁移时要定位的默认数据库类型和连接字符串。将以下代码添加到 `StoreContext` 类中（更新连接字符串以匹配您机器的配置）：

```
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    if (!optionsBuilder.IsConfigured)
    {
        optionsBuilder.UseSqlServer(
            @"Server=(localdb)\mssqllocaldb;Database=SpyStore;Trusted_Connection=True;MultipleActiveResultSets=true;");
    }
}
```

与早期版本的 EF 不同，EF Core 的模块化要求应用程序添加数据库提供程序并配置它们以供使用。在此示例中，上下文配置为使用 SQL Server 数据库提供程序，使用 `LocalDB` 实例和数据库 `SpyStore`。

### 理解 `DbSet<T>` 集合类型

每个模型集合都由 `DbContext` 类中的一个 `DbSet<T>` 专用集合属性表示。每个 `DbSet<T>` 属性都包含上下文中跟踪的所有同类实体（例如 `Category` 记录）。表 1-4 列出了 `DbSet<T>` 上可用的、在此数据访问层中使用的方法。

**表 1-4. `DbSet<T>` 公开的部分方法**

| `DbSet<T>` 方法 | 定义 |
| --- | --- |
| `Add/AddRange` | 开始以 `Added` 状态跟踪实体。调用 `SaveChanges` 时将添加这些项。也提供异步版本。 |
| `Find` | 按主键在 `ChangeTracker` 中搜索实体。如果未找到，则查询数据存储以获取该对象。也提供异步版本。 |
| `Update/Update` | 开始以 `Modified` 状态跟踪实体。调用 `SaveChanges` 时将更新这些项。也提供异步版本。 |
| `Remove/Remove` | 开始以 `Deleted` 状态跟踪实体。调用 `SaveChanges` 时将移除这些项。也提供异步版本。 |
| `Attach/AttachRange` | 开始以 `Unchanged` 状态跟踪实体。调用 `SaveChanges` 时不执行任何操作。也提供异步版本。 |

> **注意**
> 本书仅介绍 EF 方法的同步版本，由读者自行决定是否应调用 `DbSet<T>` 和 `DbContext` 方法的异步版本。使用异步方法只是语法上的微小变化。请确保对所有内容进行彻底测试。

### 连接弹性

在处理任何数据库时，尤其是基于云的数据库（如 SQL Azure），应用程序受益于在连接出现问题时采用重试策略。这些问题通常被称为瞬时错误。EF Core 1.1 版本增加了定义连接策略的能力，该功能在 EF 6 中早已可用。连接策略定义了一组应触发重试操作的错误、重试次数以及重试之间的等待时间。

EF Core 的 SQL Server 提供程序提供了一个 `SqlServerRetryExecutionStrategy` 类。该类默认重试次数为 5 次，重试间隔为 30 秒。此连接策略使用 `SqlServerTransientExceptionDetector` 来确定是否应重试操作。`EnableRetryOnFailure` 方法是一个便捷的快捷方式，可将重试限制和重试等待时间配置为默认值，并且能够将错误添加到重试列表中。

将 `OnConfiguring` 更新为以下内容：

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    if (!optionsBuilder.IsConfigured)
    {
        optionsBuilder.UseSqlServer(
            @"Server=(localdb)\mssqllocaldb;Database=SpyStore;Trusted_Connection=True;MultipleActiveResultSets=true;",
            options => options.EnableRetryOnFailure());
    }
}
```

#### 自定义连接策略

也可以创建自定义连接策略。在 `SpyStore.DAL` 项目的 EF 目录中创建一个名为 `MyConnectionStragey.cs` 的新类。添加对 `Microsoft.EntityFrameworkCore.Storage` 的 `using` 引用，并使该类派生自 `ExecutionStrategy`。添加以下代码：

```csharp
using System;
using Microsoft.EntityFrameworkCore.Storage;

namespace SpyStore.DAL.EF
{
    public class MyExecutionStrategy : ExecutionStrategy
    {
        public MyExecutionStrategy(ExecutionStrategyContext context) :
            base(context, ExecutionStrategy.DefaultMaxRetryCount,
                ExecutionStrategy.DefaultMaxDelay)
        {
        }

        public MyExecutionStrategy(
            ExecutionStrategyContext context,
            int maxRetryCount,
            TimeSpan maxRetryDelay) : base(context, maxRetryCount, maxRetryDelay)
        {
        }

        protected override bool ShouldRetryOn(Exception exception)
        {
            return true;
        }
    }
}
```

两个构造函数都需要一个 `ExecutionStrategyContext`（来自 `DbContextOptionsBuilder`）。第一个构造函数分别将重试次数和重试延迟默认为 5 次和 30 秒，与默认的 `SqlServerRetryExecutionStrategy` 相同。如果 EF 应重试操作，则 `ShouldRetryOn` 方法返回 `true`，否则返回 `false`。在此示例中，它始终返回 `true`，因此只要还有剩余重试次数，它就会一直重试。这对于生产环境来说不是一个好的实现，但对于测试错误处理很有用。

将自定义策略添加到上下文非常简单，只需用以下代码替换 `EnableRetryOnFailure` 即可：

```csharp
contextOptionsBuilder.UseSqlServer(connectionString,
    options => options.ExecutionStrategy(c => new MyExecutionStrategy(c)));
```

## 构建基础实体类

数据库中的所有表都有一个名为 `Id` 的主键和一个名为 `TimeStamp` 的 `Timestamp` 字段。由于所有模型都具有这些属性，因此它们将被放在一个基类中。EF Core 在塑造数据库表时会将基类和派生类中的属性整合在一起。

> **注意**
> 在撰写本文时，EF Core 尚不支持复杂类型。这是 EF 6.x 的一个功能，其中类被用作模型的属性并适当地拉入数据库。这是一种在领域驱动设计中经常使用的技术。此功能已在 EF Core 的路线图中，但尚未公布交付时间。目前，EF Core 支持继承，但不支持复杂类型。

在 `SpyStore.Models` 项目中，删除模板自动生成的 `Class1.cs` 文件。右键单击 `SpyStore.Models` 项目，选择“添加”➤“新建文件夹”，在项目中添加一个名为 `Entities` 的新文件夹。在 `Entities` 文件夹下创建一个名为 `Base` 的新文件夹。在 `Base` 文件夹中，右键单击该文件夹，选择“添加”➤“类”，添加一个名为 `EntityBase.cs` 的新类。为类添加以下命名空间：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

将类设为抽象类（因为它只会被继承），并添加两个属性——`Id`（`int`）和 `TimeStamp`（`byte[]`），如下所示：

```csharp
namespace SpyStore.Models.Entities.Base
{
    public abstract class EntityBase
    {
        public int Id { get; set; }
        public byte[] TimeStamp { get; set; }
    }
}
```

如果这看起来很简单，那确实如此！EF 模型类只是普通的旧 CLR 对象（POCO）。数据库表和字段的塑造以及类到数据库的映射是通过 EF 内置约定、数据注解（来自 `System.ComponentModel`）和 EF Fluent API 完成的。本书将根据需要逐一介绍这些内容。

> **注意**
> 本书仅介绍 EF 方法的同步版本，由读者自行决定是否应调用 `DbSet<T>` 和 `DbContext` 方法的异步版本。使用异步方法只是语法上的微小变化。请确保对所有内容进行彻底测试。
```

本书没有足够的篇幅全面介绍 EF 约定、数据注解和 Fluent API。要探索塑造实体和底层数据库的所有可用选项，完整文档位于以下 URL：[`https://docs.microsoft.com/en-us/ef/core/modeling/`](https://docs.microsoft.com/en-us/ef/core/modeling/)。

## Entity Framework 约定

EF 内置了许多约定，如果你理解它们，这些约定对于减少正确塑造数据库所需的手动配置量非常有益。然而，需要了解的内容很多，这可能会引发问题。例如，当 EF 发现一个名为 `Id` 或 `<类型名>Id`（例如，在名为 `Customer` 的类上的 `CustomerId`）的字段时，主键约定会为表创建一个主键。对于 SQL Server，如果属性的数据类型是 `int` 或 `GUID`，则在添加新记录时，值将由服务器生成。任何其他数据类型都需要由开发人员配置。每个数据库提供程序对此约定也有其自身的变体。

如果应用程序仅依赖 EF 约定来塑造数据库，那么每个开发人员都需要了解并理解该约定。而这仅仅是一个约定！一个项目拥有的“秘方”越多，开发人员产生困惑和出错的可能性就越大。一种常见的做法（也是本书中使用的方法）不是仅仅依赖约定，而是在定义实体时尽可能明确地使用数据注解和/或 Fluent API。对于基类，将通过数据注解进行显式定义，这将在下一节中介绍。

## EF Core 中的数据注解支持

数据注解作为 .NET 属性应用，是塑造数据库的关键机制。与 EF 约定不同，数据注解是显式的，并且对开发人员更加友好。表 1-5 列出了 EF Core 中可用（并在本书中使用）的一些更常见的数据注解。

表 1-5. EF Core 支持的部分数据注解

| 数据注解 | 定义 |
| --- | --- |
| `Table` | 定义模型类的表名。也允许指定架构（只要数据存储支持架构）。 |
| `Column` | 定义模型属性的列名。 |
| `Key` | 定义模型的主键。如果键属性命名为 `Id` 或将类名与 `Id` 组合（例如 `OrderId`），则不是必需的。键字段隐式也是 `[Required]`。 |
| `Required` | 将属性声明为不可为 null。 |
| `ForeignKey` | 声明用作导航属性外键的属性。 |
| `InverseProperty` | 声明关系另一端的导航属性。 |
| `MaxLength` | 指定字符串属性的最大长度。 |
| `TimeStamp` | 将类型声明为 SQL Server 中的 `rowversion`，并向数据库操作添加并发检查。 |
| `DatabaseGenerated` | 指定字段是否由数据库生成。接受 `Computed`、`Identity` 或 `None` 的 `DatabaseGeneratedOption` 值。 |
| `NotMapped` | 指定 EF 需要忽略此属性与数据库字段相关的部分。 |
| `DataType` | 提供比内在数据类型更具体的字段定义。 |

## 向 EntityBase 类添加数据注解

对于主键字段，`Key` 和 `DatabaseGenerated` 属性取代了 EF 约定。它们不添加任何功能，但对其他开发人员来说是显式且显而易见的。如前表所述，`Key` 属性将属性标识为主键。带有 `Identity` 的 `DatabaseGeneratedOption` 的 `DatabaseGenerated` 属性指示 SQL Server 在添加新记录时生成该值。通过添加以下代码更新 `Id` 属性：

```csharp
[Key, DatabaseGenerated(DatabaseGeneratedOption.Identity)]
public int Id { get; set; }
```

下一个要添加的数据注解是 `Timestamp` 属性。在 SQL Server 中，每次添加或保存记录时，服务器都会更新 `rowversion` 字段。表示 `rowversion` 的 CLR 数据类型是一个长度为 8 的 `byte` 数组。将 `Timestamp` 属性更新为以下内容，基类就完成了：

```csharp
[Timestamp]
public byte[] TimeStamp { get; set; }
```

## 添加 Category 模型类

图 1-1 中列出的每个表都将由一个 .NET 类（EF 项目最简单的建模机制）表示，从 `Category` 表开始。

> **注意**
> 本章重点介绍 `Category` 表，并贯穿构建 `DbContext`、创建和运行 EF 迁移、单元测试以及创建存储库的整个过程。在下一章中，将介绍最终的 EF Core 概念，并添加其余的表和存储库，从而完成数据访问层。

在 `Entities` 文件夹中，添加一个新类并将其命名为 `Category.cs`。向该类添加以下命名空间：

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using SpyStore.Models.Entities.Base;
```

更新该类以继承自 `EntityBase`，并添加一个名为 `CategoryName` 的字符串属性，如下代码所示：

```csharp
namespace SpyStore.Models.Entities
{
    public class Category : EntityBase
    {
        public string CategoryName { get; set; }
    }
}
```

就像 `EntityBase` 类一样，数据注解将用于塑造由 EF 从 `Category` 类创建的表。对于 `CategoryName` 字段，添加 `DataType` 和 `MaxLength` 注解。`DataType` 注解将类型细化到高级字符串数据类型之上，而 `MaxLength` 注解设置 SQL Server 中文本字段的大小。`MaxLength` 属性也用于 Core MVC 验证，这将在本书后面介绍。将 `Category.cs` 类中的代码更新为以下内容：

```csharp
public class Category : EntityBase
{
    [DataType(DataType.Text), MaxLength(50)]
    public string CategoryName { get; set; }
}
```

EF Core 中表名的约定基于 `DbContext` 类中 `DbSet<T>` 属性的名称（将在下一节中介绍）。这可以通过使用 `Table` 属性进行更改（包括指定数据库架构）。将 `Category.cs` 类中的代码更新为以下内容：

```csharp
[Table("Categories", Schema = "Store")]
public class Category : EntityBase
{
    [DataType(DataType.Text), MaxLength(50)]
    public string CategoryName { get; set; }
}
```

至此，`Category` 类暂时完成。当向模型添加其他表时，`Product` 类的导航属性将被添加到 `Category` 类中。

## 添加 Categories DbSet

`DbContext` 是使用 EF Core 作为数据访问库的核心。每个模型类都需要作为 `DbSet<T>` 属性添加到上下文中。将以下内容添加到 `StoreContext.cs` 类的末尾：

```csharp
public DbSet<Category> Categories { get; set; }
```

`StoreContext` 和 EF 可以对 `DbSet<Category>` 集合属性中包含的 `Category` 类的任何实例执行 CRUD 操作。

> **注意**
> 从技术上讲，任何可以从 `DbContext` 的 `DbSet<T>` 中包含的类访问到的类，EF 都可以访问。这个 EF 约定可能会导致混淆和代码问题，因此此数据访问库中的所有类都作为 `DbSet<T>` 属性直接添加到 `StoreContext` 类中。

现在 `Category` 类、其基类以及 `StoreContext` 已经完成，是时候通过创建和执行第一次迁移来更新数据库了。

## 迁移

当应用程序模型被添加、删除或更改时，需要更新物理数据存储以匹配应用程序数据模型的形态。Entity Framework 迁移提供了一种便捷的机制来实现这一点。在真正的代码优先场景（即从 .NET 类创建数据库）中，该过程非常直接。

1.  创建、删除或更新模型类和/或上下文类。
2.  创建新的迁移。
3.  将该迁移应用到数据库。或
4.  为迁移创建脚本文件，以便在其他地方执行（例如 SQL Server Management Studio）。

虽然本书未涉及，但你也可以将 EF Core 与现有数据库一起使用。虽然仍被称为`代码优先`（可能不是最佳名称），但从现有数据库开始的代码优先工作方式与这里展示的代码优先步骤相反。首先对现有数据库进行更改，然后从该数据库搭建`DbContext`和模型类。这是学习 EF Core 中可用的数据注释和 EF Fluent API 的好方法——你可以在 SQL Server Management Studio 中构建一个数据库，然后将其反向工程为 EF 代码。如果你遇到其他人控制应用程序所用数据库的情况，这种方法也非常宝贵。要了解更多信息，请在命令提示符下输入`dotnet ef dbcontext scaffold -h`（如本节后面所示），以获取有关搭建数据库的帮助。

每个迁移都基于前一个迁移构建，一个项目可以根据需要拥有任意数量的迁移。创建的迁移越多，方法就越精细。为每个上下文类创建一系列迁移的情况并不少见，每个团队都会确定其首选的工作流程。

创建迁移时，EF 会检查可通过上下文的`DbSet<T>`属性访问的模型类（及其数据注释）、任何相关类（及其数据注释）以及任何 Fluent API 命令（本章后面会介绍）。根据所有这些信息，EF 构建出数据模型的当前形态。然后，EF 将此形态与现有数据库进行比较，并创建必要的变更集，以将数据库迁移到当前基于代码的模型。此变更集保存在一个迁移文件中，该文件使用时间戳和开发人员提供的友好名称命名。执行变更集即可更新数据库。以下各节将详细介绍所有这些内容。

### 执行 EF .NET CLI 命令

创建和执行迁移是由 EF 工具添加的 .NET Core CLI 命令。这些命令可以从包管理器控制台或命令行执行。无论哪种方式，都必须在包含上下文类所在项目的`.csproj`文件以及`Microsoft.EntityFrameworkCore.Tools.DotNet DotNetCliToolReference`的目录中运行该命令。

打开包管理器控制台，并通过在提示符下输入`dir`命令检查当前目录。当 PMC 打开时，默认目录是解决方案目录。通过在命令提示符下输入`cd SpyStore.DAL`导航到`SpyStore.DAL`目录。

设置好正确的目录后，通过在提示符下输入`dotnet ef`，后跟特定命令（例如`migrations`），包括任何必要的参数和选项，即可运行任何 EF 命令。通过在命令后添加`-h`（或`--help`）可以获取所有命令的帮助。例如，要获取可用顶级 EF 命令的列表，请键入：

```
dotnet ef -h
```

帮助信息显示了三个可用命令：

```
Commands:
database    Commands to manage your database
dbcontext   Commands to manage your DbContext types
migrations  Commands to manage your migrations
```

每个后续命令也提供帮助。要获取有关添加迁移的帮助，请输入：

```
dotnet ef migrations add -h
```

### 创建第一个迁移

创建迁移时，它们默认会放入名为`Migrations`的目录中。要更改此设置，请使用`-o`参数。通常，最好也使用`-c`参数和上下文的完全限定名称来指定上下文。如果未指定，则将使用默认上下文（或 EF 在当前项目目录中能找到的唯一上下文）。在此示例项目中，只有一个上下文，但实际的业务应用程序通常有多个上下文，养成指定上下文的习惯在这些较大的项目中可能是必需的。

要为`StoreContext`创建迁移，请在命令提示符下输入以下命令：

```
dotnet ef migrations add Initial -o EF\Migrations -c SpyStore.DAL.EF.StoreContext
```

执行第一个迁移会创建`EF\Migrations`目录（如果尚不存在），并向该目录添加三个文件：

*   `20161113015453_Initial.cs`（你的时间戳值会不同）
*   `20161113015453_Initial.Designer.cs`（你的时间戳值会不同）
*   `StoreContextModelSnapshot.cs`（如果已存在则更新）

描述所需更改的文件是名称中包含时间戳和迁移名称的两个文件。这种命名约定使 EF 能够以正确的顺序重放所有迁移，因为每个后续迁移的名称第一部分都会有一个更晚的时间戳。

打开`20161113015453_Initial.cs`类。此类有两个方法，名为`Up`和`Down`。`Up`方法用于将更改应用到数据库，`Down`方法用于回滚更改。该文件应如下所示（注意类名不包含时间戳值）：

```
public partial class Initial : Migration
{
protected override void Up(MigrationBuilder migrationBuilder)
{
migrationBuilder.EnsureSchema(name: "Store");
migrationBuilder.CreateTable(
name: "Categories",
schema: "Store",
columns: table => new
{
Id = table.Column(nullable: false)
.Annotation("SqlServer:ValueGenerationStrategy",
SqlServerValueGenerationStrategy.IdentityColumn),
CategoryName = table.Column(maxLength: 50, nullable: true),
TimeStamp = table.Column(rowVersion: true, nullable: true)
},
constraints: table =>
{
table.PrimaryKey("PK_Categories", x => x.Id);
});
}
protected override void Down(MigrationBuilder migrationBuilder)
{
migrationBuilder.DropTable(
name: "Categories",
schema: "Store");
}
}
```

`20161113015453_Initial.Designer.cs`类是数据库的累积形态，包括此迁移和所有之前的迁移。

`StoreContextModelSnapshot.cs`类是根据所有迁移得出的数据库当前形态。

**注意**

早期版本的 EF 会创建数据库的哈希并将其存储在`__MigrationHistory`表中。数据库形态的冲突通常是通过开发者相互踩踏这种艰难方式发现的。新方法极大地增强了团队开发工作流程，因为完整的数据库定义作为文本文件存储在项目中，而不是作为哈希存储在数据库中。这使得可以使用现代版本控制软件进行变更检测和合并。

#### 删除迁移

在早期版本的 EF 中，你可以删除任何特定的迁移（即使它位于迁移链的中间）。此选项已不再可用。`dotnet ef migrations remove`命令仅删除最后一个迁移，因此，如果你需要删除总共五个迁移中的第三个，则需要执行三次删除命令。这是有道理的，因为删除迁移时会更新`ModelSnapshot`。删除中间的迁移会使`ModelSnapshot`处于不一致的状态。

### 应用迁移

默认情况下，迁移不会自动应用（自动应用迁移将在后续介绍）。`dotnet ef database update`命令用于将更改应用到数据存储。如果在命令中指定了迁移名称，EF 将应用所有待处理的迁移，直到并包括该命名迁移。如果未指定名称，则将应用所有待处理的迁移。如果输入`0`而非名称，则将回滚所有迁移。要使用的上下文可以通过与创建迁移时相同的方式指定，如果未指定，则将使用默认上下文（或 EF 在当前项目目录中能找到的唯一上下文）。要应用刚刚创建的`Initial`迁移，请在包管理器控制台中输入以下命令：

```
dotnet ef database update Initial -c SpyStore.DAL.EF.StoreContext
```

`update`命令首先会根据上下文`DbContextOptions`中包含的连接字符串检查数据库是否存在。如果数据库不存在，EF 将创建它。然后 EF 会检查是否存在名为`__EFMigrationsHistory`的表。如果该表不存在，也会被创建。此表存储所有已应用迁移的迁移名称和 EF 版本。接下来，EF 会将已应用的迁移列表与输入命令中包含的待处理迁移列表进行比较，然后按顺序应用它们。当过程完成时，任何已应用的迁移都会被记录到`__EFMigrationsHistory`表中。

执行命令后，您将在 PMC（或命令窗口）中看到所有已执行的 SQL 命令。如果迁移成功应用，您将看到一个单词：

```
Done.
```

考虑到已完成的所有工作，这多少有些虎头蛇尾！

### 查看数据库

要查看已创建的数据库，请打开服务器资源管理器（如果不可见，请在 VS2017 的“视图”菜单下选择它）。使用连接字符串中的值创建一个新的数据库连接（类似于图 1-11）。

![A416920_1_En_1_Fig11_HTML.jpg](img/A416920_1_En_1_Fig11_HTML.jpg)

图 1-11.

为 SpyStore 数据库创建连接

连接创建后，您可以在服务器资源管理器中查看 `Customers` 表，以确认表已成功创建。

### 创建迁移 SQL 脚本

如果您处于无法由开发人员直接应用数据库更新的环境中，EF Core 提供了一种为迁移创建 SQL 脚本的流程。如果您想在将迁移实际应用到数据库之前检查其效果，这也很有价值。可以指定起始和结束迁移以限制脚本的范围。如果两者都未指定，脚本将从第一个迁移开始，一直运行到最后一个迁移。

要为 `Initial` 迁移创建 SQL 脚本，请输入以下命令：

```
dotnet ef migrations script 0 Initial -o migration.sql -c SpyStore.DAL.EF.StoreContext
```

输出是一个 SQL 脚本，可以针对您的数据库运行以反映模型中的更改。请注意，该脚本会创建 `__EFMigrationHistory` 表（如果不存在），但不会创建数据库。

### 使用 Entity Framework 理解 CRUD 操作

现在框架已就位且迁移已应用，是时候将所有内容整合起来，理解如何使用 Entity Framework 执行 CRUD 操作了。`StoreContext` 的 `DbSet<Category>` 属性是进出数据库中 `Category` 表的网关。您将在本章后面看到所有这些操作的实际应用。

#### 创建记录

通过 EF 在数据库中创建新的类别记录是一个三步过程：

1.  创建 `Category` 类的新实例并相应地设置属性。
2.  将其添加到 `StoreContext` 的 `Categories DbSet<Category>` 集合属性中。或将其添加到 `StoreContext`。
3.  在 `StoreContext` 上调用 `SaveChanges()`。

创建 `Category` 类的新实例时，不应填充 `Id` 和 `Timestamp` 属性，因为它们由 SQL Server 设置。

当类的新实例被添加到相应的 `DbSet<T>` 时，会发生两件主要事情。该类被添加到上下文的 `ChangeTracker` 中，并且该实例的 `EntityState` 被设置为 `EntityState.Added`。`ChangeTracker`（顾名思义）跟踪上下文中所有已添加、更新或标记为删除的实体。您也可以直接将实例添加到上下文中。如果使用此方法，上下文会确定实例的类型并将其添加到正确的 `DbSet<T>` 中。

最后一步是在上下文上调用 `SaveChanges`。调用时，上下文会从 `ChangeTracker` 获取所有已更改的实体，确定所需操作（基于实体状态），并在单个事务中针对数据库执行每个更改。如果任何更改失败，则所有更改作为一个整体失败。如果全部成功，则每个实例的 `EntityState` 将更改为 `EntityState.Unchanged`，并且 `Id` 和 `Timestamp` 属性（以及模型中任何其他由数据库生成的属性）将使用数据库中的值进行填充。

#### 读取记录

从数据库读取记录涉及对 `DbSet<T>` 执行 LINQ 语句。从数据库读取的数据用于创建类的新实例（在本例中为 `Category` 实例），并将它们添加到 `DbSet<T>`，默认情况下，使用 `ChangeTracker` 跟踪它们。

##### 非跟踪查询

记录可以仅为只读用途而读取。这可以提高性能，因为 `ChangeTracker` 不会监视这些记录。要读取未跟踪的记录，请在 LINQ 语句中添加 `AsNotTracking()`，如下所示：

```
context.Categories.AsNoTracking().ToList();
```

要使上下文实例的所有查询均为非跟踪，请按如下方式更改 `ChangeTracker` 的 `QueryTrackingBehavior` 属性：

```
context.ChangeTracker.QueryTrackingBehavior=QueryTrackingBehavior.NoTracking;
```

#### 更新记录

有两种方法可以更新数据库中的记录。第一种是使用跟踪实体，步骤如下：

1.  从数据库读取要更改的记录并进行任何所需的编辑。
2.  在 `Categories DbSet<Category>` 上调用 `Update`。或在 `StoreContext` 上调用 `Update`。
3.  在 `StoreContext` 上调用 `SaveChanges()`。

在没有并发检查的情况下，如果 `CategoryName` 已更新，则会执行类似于以下的查询来更新记录：

```
UPDATE Store.Categories SET CategoryName = "Foo" WHERE Id = 5
```

##### 并发检查

当类中的属性具有 `Timestamp` 特性时，`Updates` 和 `Deletes` 上的 `where` 子句会更新以包含此字段。在本例中，它是 `Timestamp` 字段。例如，之前的 `update` 语句更新为：

```
UPDATE Store.Categories SET [CategoryName] = 'Communications'
WHERE Id = 5 and Timestamp = 0x0000000000017076
```

SQL Server 中的 `Timestamp` 属性在每次添加或更新记录时都会更新。如果 `ChangeTracker` 引用的记录已被其他用户或进程在数据库中更改，则跟踪实体中的 `Timestamp` 值将与数据库中的值不匹配。`where` 子句无法定位该记录，因此该记录保持不变。这不会在 SQL Server 中引发异常，只是不会影响任何记录。这会导致 `ChangeTracker` 中预期的更改次数与实际执行的更改次数之间存在差异。

当预期的更改次数与实际更改次数不匹配时，EF 会抛出 `DbUpdateConcurrencyException`，并且整个事务会回滚。未更新或删除的实体包含在 `DbUpdateConcurrencyException` 的 `Entries` 属性中。

##### 使用实体状态进行更新

第二种方法涉及直接在模型实例上设置 `EntityState`。步骤如下：

1.  确保该实体尚未被上下文跟踪。
2.  创建 `Category` 类的新实例。
3.  将所有字段设置为正确的值。确保 `Id` 和 `Timestamp` 字段与要更新的记录的值匹配。
4.  将 `EntityState` 设置为 `EntityState.Modified`。
5.  在 `StoreContext` 上调用 `SaveChanges()`。

这样做的好处是，如果实体尚未被跟踪，则无需为了更新而先从数据库中读取它。此方法最适合所有属性都可用的无状态场景。注意：如果实体正在被跟踪，则此方法无效。

#### 删除记录

从数据库中删除记录主要有两种方法。第一种方法与更新记录非常相似。

1.  从数据库中读取要更改的记录。
2.  在 `Categories DbSet<Category>` 上调用 `Remove`，或者在 `StoreContext` 上调用 `Remove`。
3.  在 `StoreContext` 上调用 `SaveChanges()`。

与更新时类似，EF 会生成类似以下的查询（如果未删除任何内容，则会抛出 `DbUpdateConcurencyException`）：

```
DELETE FROM Store.Categories WHERE Id = 5 and timestamp = 0x0000000000017076
```

##### 使用实体状态进行删除

第二种方法涉及直接在模型实例上设置 `EntityState`。步骤如下：

1.  确保该实体尚未被上下文跟踪。
2.  创建 `Category` 类的新实例。
3.  将 `Id` 和 `Timestamp` 字段设置为要删除的记录的值。
4.  将 `EntityState` 设置为 `EntityState.Deleted`。
5.  在 `StoreContext` 上调用 `SaveChanges()`。

与使用 `EntityState` 进行更新类似，这样做的好处是，如果实体尚未被跟踪，则无需为了删除而先从数据库中读取它。此方法常用于无状态的 Web 场景。注意：如果实体正在被跟踪，则此方法无效。

### 单元测试 EF Core

# 单元测试与 EF Core CRUD 操作

现在是时候添加单元测试，以确保到目前为止您所做的所有工作确实符合预期。.NET 开发人员可以使用许多单元测试框架，选择在很大程度上取决于个人偏好。我最喜欢的单元测试框架是 xUnit（[`http://xunit.github.io`](http://xunit.github.io)），它也支持 .NET Core。

接下来的测试旨在测试 `StoreContext` 能否对数据库中的 `Categories` 表执行 CRUD 操作。从学术角度来看，这意味着它们实际上不是单元测试，而是集成测试。虽然从技术上讲是正确的，但在本书中我将简单地称它们为单元测试（或仅称为测试）。也有人可能会争辩说，没有必要仅仅为了测试 EF 是否按预期工作而添加单元（或集成）测试。这也是正确的。但这些测试真正做的是验证我们对 EF 的理解和实现，而不一定是测试 EF 本身。简而言之，关于测试的观点多种多样，不同并不意味着错误。

> **注意**
> 自动化测试是开发中极其重要的一部分。由于篇幅限制（在已经很长的一组关于 EF Core 的章节中），书中仅涵盖了一些针对 EF 的测试。可下载的代码中包含更多的测试，并且按照本节中展示的示例，我将剩余的测试留给您（读者）来实现。

## 创建 CategoryTests 类

对于单元测试，我遵循 xUnit 中的构造函数和 `Dispose` 模式，如这里所述：[`http://xunit.github.io/docs/shared-context.html#constructor`](http://xunit.github.io/docs/shared-context.html#constructor)，这要求每个测试类实现 `IDisposable`。如果您需要在每个测试之前和/或之后运行代码，此模式非常有用——类构造函数中的代码在每个测试之前运行，而 `Dispose` 方法中的代码在每个测试之后运行。

在 `SpyStore.DAL.Tests` 项目的根目录下添加一个名为 `ContextTests` 的新文件夹，并在该文件夹中添加一个名为 `CategoryTests.cs` 的新类。添加（或更新）`using` 语句以包含以下所有内容：

```csharp
using System;
using SpyStore.DAL.EF;
using SpyStore.Models.Entities;
using Xunit;
using Microsoft.EntityFrameworkCore;
using System.Linq;
```

接下来，实现 `IDisposable` 并创建一个构造函数。

```csharp
public class CategoryTests : IDisposable
{
    public CategoryTests()
    {
    }
    public void Dispose()
    {
    }
}
```

xUnit 的默认设置是按顺序运行一个类中的所有测试，并并行运行不同类中的测试。由于此项目中的所有测试都针对同一个数据库，因此按顺序运行它们可以使它们与所有其他测试隔离。为此，请添加类级别的 `Collection` 属性，并将文本 `"SpyStore.DAL"` 放入该属性的构造函数中。所有共享 `Collection` 属性和相同键的类，其测试将按顺序运行。像这样添加构造函数：

```csharp
[Collection("SpyStore.DAL")]
public class CategoryTests : IDisposable
{
    // 为简洁起见省略
}
```

添加一个私有只读变量来保存 `StoreContext` 的实例，并在构造函数中实例化它。在 `Dispose` 方法中释放它。这会导致每个测试都获得一个新实例化的 `StoreContext`，并且在每个测试之后，`StoreContext` 被释放。更新代码以匹配以下内容（注意新的 `using` 语句）：

```csharp
using SpyStore.DAL.EF;
public class CategoryTests : IDisposable
{
    private readonly StoreContext _db;
    public CategoryTests()
    {
        _db = new StoreContext();
    }
    public void Dispose()
    {
        _db.Dispose();
    }
}
```

> **注意**
> 在每次使用之前创建存储上下文的新实例应谨慎并经过深思熟虑。创建 `DbContext` 的新实例会产生相关成本。然而，出于测试目的，最好为每个测试提供一个干净的上下文，因此创建一个新的上下文是最佳方法。

最后的设置代码是确保清除所有添加到数据库中的记录并重置序列。将以下 `using` 语句添加到文件顶部：

```csharp
using Microsoft.EntityFrameworkCore;
```

接下来，创建一个名为 `CleanDatabase` 的方法，如下所示：

```csharp
private void CleanDatabase()
{
    _db.Database.ExecuteSqlCommand("Delete from Store.Categories");
    _db.Database.ExecuteSqlCommand($"DBCC CHECKIDENT (\"Store.Categories\", RESEED, -1);");
}
```

在构造函数和 `Dispose` 方法中添加对此方法的调用。在 `Dispose` 中调用会在每个测试之后执行。该方法被添加到构造函数中，以防另一个测试失败并使数据库处于不一致状态，如下所示：

```csharp
public CategoryTests()
{
    _db = new StoreContext();
    CleanDatabase();
}
public void Dispose()
{
    CleanDatabase();
    _db.Dispose();
}
```

### 创建并运行第一个测试

xUnit 使用 `[Fact]` 特性来标记测试。这类似于其他测试框架中使用的 `[Test]` 特性（还有一个用于数据驱动测试的 `[Theory]` 特性，但本章不涉及）。第一个测试将简单演示 xUnit 以及在 Visual Studio 中运行测试。将以下代码添加到 `CategoryTests.cs` 类中：

```csharp
[Fact]
public void FirstTest()
{
    Assert.True(true);
}
```

要执行测试，请选择 **测试** ➤ **窗口** ➤ **测试资源管理器** 以打开测试资源管理器窗口。重新生成解决方案后，解决方案中的单元测试将显示在测试资源管理器窗口中，如图 1-12 所示。

![A416920_1_En_1_Fig12_HTML.jpg](img/A416920_1_En_1_Fig12_HTML.jpg)

图 1-12. 测试资源管理器窗口

要运行测试，请单击 **全部运行**，或右键单击测试名称并选择 **运行选定的测试**。如果一切顺利，测试将显示为绿色。如果没有，可以双击测试名称，Visual Studio 将直接带你跳转到测试代码。

## 测试 EF 的 CRUD 操作

下一步是添加测试来演示 EF 的 CRUD 功能。以下各节将把上一节讨论的概念付诸实践。首先，将以下 `using` 语句添加到 `CategoryTests.cs` 文件中：

```csharp
using SpyStore.Models.Entities;
```

### 测试添加类别记录

此测试涵盖使用 `StoreContext` 上的 `DbSet<T>` 属性向数据库添加新记录。将以下代码添加到 `CategoryTests.cs` 类中：

```csharp
[Fact]
public void ShouldAddACategoryWithDbSet()
{
    var category = new Category { CategoryName = "Foo" };
    _db.Categories.Add(category);
    Assert.Equal(EntityState.Added, _db.Entry(category).State);
    Assert.True(category.Id < 0);
    Assert.Null(category.TimeStamp);
    _db.SaveChanges();
    Assert.Equal(EntityState.Unchanged, _db.Entry(category).State);
    Assert.Equal(0, category.Id);
    Assert.NotNull(category.TimeStamp);
    Assert.Equal(1, _db.Categories.Count());
}
```

# EF Core 测试指南

## 测试的第一部分

测试的第一部分创建一个新的 `Category` 实例，然后通过 `Add()` 方法将其添加到 `DbSet<Category>` 集合中。下一行确认 `EntityState` 被设置为 `EntityState.Added`。`Id` 获得一个临时值（小于零），因为它是由数据库分配的。`Id` 的临时值取决于已添加但尚未持久化的数量（每个实体获得一个唯一的负值）。`Timestamp` 属性为 null，因为它尚未被填充。

如前所述，在 `StoreContext` 上调用 `SaveChanges()` 会执行添加 SQL 语句，如果成功，会将所有已处理记录的 `EntityState` 设置为 `EntityState.Unchanged`，并填充数据库生成的字段。接下来的三个 `assert` 验证了这一点。最后一个 `assert` 验证 `Categories` 表中有一条记录。

### 注意

细心的测试者可能会注意到，我没有遵循单元测试的核心原则之一，即我基本上将两个操作（`Add` 和 `SaveChanges`）与一系列 `assert` 混合在一起。这通常不是一个好主意，但本章涵盖的测试目的是为了教授 EF Core，而不是用于生产开发。

对于下一个测试，不是通过 `DbSet<Category>` 属性添加新记录，而是直接通过 `StoreContext` 类添加新记录。这实际上是唯一的更改。将上一个测试复制到一个名为 `ShouldAddCategoryWithContext` 的新测试中，并将第二行更改为以下内容：

```
_db.Add(category);
```

完整的测试如下所示：

```
[Fact]
public void ShouldAddACategoryWithContext()
{
var category = new Category { CategoryName = "Foo" };
_db.Add(category);
Assert.Equal(EntityState.Added, _db.Entry(category).State);
Assert.True(category.Id < 0);
Assert.Null(category.TimeStamp);
_db.SaveChanges();
Assert.Equal(EntityState.Unchanged, _db.Entry(category).State);
Assert.Equal(0, category.Id);
Assert.NotNull(category.TimeStamp);
Assert.Equal(1, _db.Categories.Count());
}
```

运行测试并验证它也能正常工作。对于其余的测试，你将只使用 `DbSet<T>` 属性，而不会为了演示如何在上下文类上调用 CRUD 方法而复制测试。

### 测试检索所有类别记录

此测试是一个简单示例，展示了与以下 SQL 语句等效的操作：

```
SELECT * FROM STORE.Categories Order By CategoryName
```

添加一个新的 `Fact`，包含以下代码：

```
[Fact]
public void ShouldGetAllCategoriesOrderedByName()
{
_db.Categories.Add(new Category { CategoryName = "Foo" });
_db.Categories.Add(new Category { CategoryName = "Bar" });
_db.SaveChanges();
var categories = _db.Categories.OrderBy(c=>c.CategoryName).ToList();
Assert.Equal(2, _db.Categories.Count());
Assert.Equal("Bar", categories[0].CategoryName);
Assert.Equal("Foo", categories[1].CategoryName);
}
```

这个 `Fact` 首先向数据库添加两条 `Category` 记录。EF 中的 LINQ 语句从 `DbSet<T>` 开始，在这个例子中，没有 `where` 子句，但有一个 `OrderBy`。实际的查询直到遍历列表或调用 `ToList` 时才会执行。在这个测试中，当调用 `ToList` 时，查询被执行并检索数据。`assert` 检查以确保 `Category` 记录确实被检索出来，并且顺序正确。

### 测试更新类别记录

此测试演示了修改数据库中的记录。将以下代码添加到你的测试类中：

```
[Fact]
public void ShouldUpdateACategory()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
_db.SaveChanges();
category.CategoryName = "Bar";
_db.Categories.Update(category);
Assert.Equal(EntityState.Modified, _db.Entry(category).State);
_db.SaveChanges();
Assert.Equal(EntityState.Unchanged, _db.Entry(category).State);
StoreContext context;
using (context = new StoreContext())
{
Assert.Equal("Bar", context.Categories.First().CategoryName);
}
}
```

创建并保存一个新的 `Category` 记录后，更新该实例。测试确认 `EntityState` 被设置为 `EntityState.Modified`。调用 `SaveChanges` 后，测试确认状态恢复为 `EntityState.Unchanged`。测试的最后一部分创建一个新的 `StoreContext` 实例（以避免因缓存产生的任何副作用），并确认 `CategoryName` 已被更改。`assert` 使用了 `First` LINQ 方法，这相当于在 SQL 查询中添加 `Top 1`。`First` LINQ 方法也会立即执行查询，因此无需遍历结果或调用 `ToList`。这是完全合理的，因为根本没有列表！

需要注意的是，`Update()` 仅适用于已持久化且已被更改的记录。如果你尝试对新的实体调用 `Update()`，EF 将抛出 `InvalidOperationException`。为了演示这一点，添加另一个包含以下代码的 `Fact`：

```
[Fact]
public void ShouldNotUpdateANonAttachedCategory()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
category.CategoryName = "Bar";
Assert.Throws(() => _db.Categories.Update(category));
}
```

这使用了 xUnit 的 `Assert`，它确认抛出了指定类型的异常。如果抛出异常，测试通过。如果没有抛出异常，测试失败。

### 使用 Remove 方法测试删除类别记录

在测试类中创建一个新的 `Fact`，并输入以下代码：

```
[Fact]
public void ShouldDeleteACategory()
{
var category = new Category { CategoryName = "Foo" };
_db.Categories.Add(category);
_db.SaveChanges();
Assert.Equal(1, _db.Categories.Count());
_db.Categories.Remove(category);
Assert.Equal(EntityState.Deleted, _db.Entry(category).State);
_db.SaveChanges();
Assert.Equal(EntityState.Detached, _db.Entry(category).State);
Assert.Equal(0, _db.Categories.Count());
}
```

该测试向 `Categories` 表中添加一条记录，并断言该记录已保存。接着，对 `DbSet<T>` 调用 `Remove` 方法，然后通过调用 `SaveChanges` 执行删除操作。注意：`Remove` 仅适用于被跟踪的实体。如果该实例未被跟踪，则必须先从数据库将其加载到 `ChangeTracker` 中才能删除，或者可以使用 `EntityState` 进行删除（下一节将展示）。最后的 `asserts` 验证记录已被删除。

## 使用 EntityState 测试删除记录

为了演示如何使用 `EntityState` 删除记录，创建一个新的 `Fact` 并输入以下代码：

```
[Fact]
public void ShouldDeleteACategoryWithTimestampData()
{
    var category = new Category { CategoryName = "Foo" };
    _db.Categories.Add(category);
    _db.SaveChanges();
    var context = new StoreContext();
    var catToDelete = new Category { Id = category.Id, TimeStamp = category.TimeStamp };
    context.Entry(catToDelete).State = EntityState.Deleted;
    var affected = context.SaveChanges();
    Assert.Equal(1, affected);
}
```

该测试首先向数据库保存一条新的 `Category` 记录。然后创建一个新的 `StoreContext` 以避免任何缓存问题，创建一个新的 `Category` 实例，并从已保存的记录中分配 `Id` 和 `Timestamp` 值。该实体的 `EntityState` 被设置为 `EntityState.Deleted`，并调用 `SaveChanges` 来持久化更改。最后的 `Assert` 验证有一条记录受到影响。

## 测试并发检查

为了演示 EF 如何使用 `TimeStamp`，创建一个新的 `Fact` 并输入以下代码：

```
[Fact]
public void ShouldNotDeleteACategoryWithoutTimestampData()
{
    var category = new Category { CategoryName = "Foo" };
    _db.Categories.Add(category);
    _db.SaveChanges();
    var context = new StoreContext();
    var catToDelete = new Category { Id = category.Id };
    context.Categories.Remove(catToDelete);
    var ex = Assert.Throws(() => context.SaveChanges());
    Assert.Equal(1, ex.Entries.Count);
    Assert.Equal(category.Id, ((Category)ex.Entries[0].Entity).Id);
}
```

该测试与上一个测试几乎完全相同，唯一的区别是没有为新的 `Category` 实例分配 `TimeStamp` 值。当调用 `SaveChanges` 时，EF 会抛出 `DbUpdateConcurrencyException` 异常。该异常通过 `Entries` 属性暴露了出错的实体，从而允许根据应用程序需求正确处理并发问题。

## 添加核心仓储接口和基类

一种常见的数据访问设计模式是仓储模式。正如 Martin Fowler（[`http://www.martinfowler.com/eaaCatalog/repository.html`](http://www.martinfowler.com/eaaCatalog/repository.html)）所描述的，该模式的核心是在领域层和数据映射层之间进行协调。这有助于消除代码重复。拥有特定的仓储和接口在实现 ASP.NET Core MVC 时也会变得非常有用，这将在第 3 章和第 5 章中介绍。

> **注意**
> 本节展示的代码并非该模式官方实现的模型。它是我对该模式的理解，并结合了多年在生产环境中使用 EF 的经验。

### 添加 IRepo 接口

我的仓储模式版本从一个核心仓储开始，该仓储包含所有派生仓储都将使用的通用方法。这个核心接口（称为 `IRepo`）将由一个抽象类支持，该类封装了 `DBSet<T>` 和 `DbContext` 的方法，以及一些额外的便捷方法。

要创建 `IRepo` 接口，首先在 `SpyStore.DAL` 项目中添加一个名为 `Repos` 的新文件夹，然后在新的 `Repos` 文件夹下添加一个名为 `Base` 的新文件夹。右键单击 `Base` 文件夹，选择“添加” ➤ “新建项”。选择“接口”模板，如图 1-13 所示。

![A416920_1_En_1_Fig13_HTML.jpg](img/A416920_1_En_1_Fig13_HTML.jpg)

图 1-13. 添加 IRepo 接口

在新的接口文件中，添加以下命名空间：

```
using System.Collections.Generic;
using SpyStore.Models.Entities.Base;
```

将 `IRepo.cs` 接口更新为泛型接口，将参数类型限制为从 `EntityBase` 派生的类，如下所示：

```
public interface IRepo<T> where T : EntityBase
```

以下方法应该（大部分）看起来与表 1-3 和 1-4 中的内容相似。将 `IRepo.cs` 接口更新为以下代码：

```
public interface IRepo<T> where T : EntityBase
{
    int Count { get; }
    bool HasChanges { get; }
    T Find(int? id);
    T GetFirst();
    IEnumerable<T> GetAll();
    IEnumerable<T> GetRange(int skip, int take);
    int Add(T entity, bool persist = true);
    int AddRange(IEnumerable<T> entities, bool persist = true);
    int Update(T entity, bool persist = true);
    int UpdateRange(IEnumerable<T> entities, bool persist = true);
    int Delete(T entity, bool persist = true);
    int DeleteRange(IEnumerable<T> entities, bool persist = true);
    int Delete(int id, byte[] timeStamp, bool persist = true);
    int SaveChanges();
}
```

所有接口方法将在基仓储类中实现时详细说明。

### 添加基础仓库

接下来，在 `Repos\Base` 目录中添加一个名为 `RepoBase` 的类。该类将实现接口中定义的通用功能。将 `RepoBase` 类中的 `using` 语句更新为以下内容：

```
using System;
using System.Collections.Generic;
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
using SpyStore.Models.Entities.Base;
using System.Linq;
using Microsoft.EntityFrameworkCore.ChangeTracking;
using Microsoft.EntityFrameworkCore.Storage;
```

基础仓库需要实现 `IDisposable` 和 `IRepo<T>`，并再次将 `T` 的类型限制为 `EntityBase`。

```
public abstract class RepoBase<T> : IDisposable, IRepo<T> where T : EntityBase, new()
```

为 `StoreContext` 创建一个受保护的变量，在构造函数中实例化它，并在 `Dispose` 方法中释放它。将代码更新为以下内容：

# RepoBase 类实现

```csharp
public abstract class RepoBase : IDisposable, IRepo where T : EntityBase, new()
{
    protected readonly StoreContext Db;
    protected RepoBase()
    {
        Db = new StoreContext();
        Table = Db.Set<T>();
    }
    protected RepoBase(DbContextOptions options)
    {
        Db = new StoreContext(options);
        Table = Db.Set<T>();
    }
    bool _disposed = false;
    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }
    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;
        if (disposing)
        {
            // 在此处释放任何其他托管对象。
            //
        }
        Db.Dispose();
        _disposed = true;
    }
}
```

第二个构造函数接受一个 `DbContextOptions` 实例以支持依赖注入。这将在第 3 章中被 ASP.NET Core MVC 使用。接下来，添加一个属性来保存强类型的 `DbSet<T>`，以及另一个属性来向外部类公开 `StoreContext`。`Table` 属性是一个便捷属性，用于清理需要 `StoreContext` 上特定 `DbSet<T>` 属性的代码。添加以下代码：

```csharp
protected DbSet<T> Table;
public StoreContext Context => Db;
```

设置好 `StoreContext` 后，使用 `Set<T>` 函数将正确的 `DbSet<T>` 赋值给 `Table` 变量。将两个构造函数更新为以下代码：

```csharp
protected RepoBase()
{
    Db = new StoreContext();
    Table = Db.Set<T>();
}
protected RepoBase(DbContextOptions options)
{
    Db = new StoreContext(options);
    Table = Db.Set<T>();
}
```

## SaveChanges 方法

将 `DbSet<T>` 和 `DbContext` 操作封装在仓库类中的一个显著优势是包装了对 `SaveChanges` 的调用。这可以实现对数据库更改调用的集中错误处理。将以下代码添加到 `RepoBase` 类中：

```csharp
public int SaveChanges()
{
    try
    {
        return Db.SaveChanges();
    }
    catch (DbUpdateConcurrencyException ex)
    {
        // 发生并发错误
        // 应智能处理
        Console.WriteLine(ex);
        throw;
    }
    catch (RetryLimitExceededException ex)
    {
        // 超出数据库弹性重试限制
        // 应智能处理
        Console.WriteLine(ex);
        throw;
    }
    catch (Exception ex)
    {
        // 应智能处理
        Console.WriteLine(ex);
        throw;
    }
}
```

如前所述，当数据库中更新的记录数与 `ChangeTracker` 预期更新的记录数不匹配时，会抛出 `DbUpdateConcurrencyException`。当超出 `ConnectionStrategy` 中的最大重试次数时，会抛出 `RetryLimitExceededException`。最后一个异常处理程序是一个通用的捕获所有异常的处理程序。请注意，这些处理程序实际上都没有进行任何错误处理。它们只是用来演示捕获特定错误。

## CRUD 操作方法

接下来要添加的代码块包装了对特定 `DbSet<T>` 属性的匹配的 Create、Update 和 Delete 调用。默认实现会立即调用 `SaveChanges`，但也可以选择不立即调用 `SaveChanges`，以便在单个事务中批量更新数据库。所有方法都标记为 `virtual`，以允许下游重写。添加以下代码：

```csharp
public virtual int Add(T entity, bool persist = true)
{
    Table.Add(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int AddRange(IEnumerable<T> entities, bool persist = true)
{
    Table.AddRange(entities);
    return persist ? SaveChanges() : 0;
}
public virtual int Update(T entity, bool persist = true)
{
    Table.Update(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int UpdateRange(IEnumerable<T> entities, bool persist = true)
{
    Table.UpdateRange(entities);
    return persist ? SaveChanges() : 0;
}
public virtual int Delete(T entity, bool persist = true)
{
    Table.Remove(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int DeleteRange(IEnumerable<T> entities, bool persist = true)
{
    Table.RemoveRange(entities);
    return persist ? SaveChanges() : 0;
}
```

如前所述，此代码使用由 `ChangeTracker` 跟踪的实体的 `Id` 和 `Timestamp` 属性来删除记录。添加以下方法以查找要删除的实体是否正在被跟踪，如果是，则返回它：

```csharp
internal T GetEntryFromChangeTracker(int? id)
{
    return Db.ChangeTracker.Entries<T>().Select((EntityEntry<T> e) => e.Entity)
        .FirstOrDefault(x => x.Id == id);
}
```

`Delete` 方法首先使用该方法检查实体是否正在被跟踪。如果是，并且 `TimeStamps` 匹配，则移除该实体。如果实体正在被跟踪但 `TimeStamps` 不匹配，则抛出异常。如果实体未被跟踪，则创建一个新实体，并将其状态设置为 `EntityState.Deleted` 进行跟踪。

```csharp
public int Delete(int id, byte[] timeStamp, bool persist = true)
{
    var entry = GetEntryFromChangeTracker(id);
    if (entry != null)
    {
        if (entry.TimeStamp == timeStamp)
        {
            return Delete(entry, persist);
        }
        throw new Exception("Unable to delete due to concurrency violation.");
    }
    Db.Entry(new T { Id = id, TimeStamp = timeStamp }).State = EntityState.Deleted;
    return persist ? SaveChanges() : 0;
}
```

## 查询方法

接下来的一系列方法使用 LINQ 语句返回记录。`Find` 方法首先搜索 `ChangeTracker`。如果找到正在查找的实体，则返回该实例。如果没有，则从数据库中检索记录。

```csharp
public T Find(int? id) => Table.Find(id);
```

`GetFirst` 和 `GetAll` 方法非常直接。两者都使用表的默认排序顺序，如下所示：

```csharp
public T GetFirst() => Table.FirstOrDefault();
public virtual IEnumerable<T> GetAll() => Table;
```

`GetRange` 方法用于分块。基础的公共实现使用默认排序顺序。内部方法接受一个 `IQueryable<T>`，以允许下游实现在分块之前更改排序顺序或筛选器。这将在下一节中演示。

# 添加类别仓储

下一步是添加 `Category` 对 `RepoBase` 的具体实现。在 `Repos` 目录中新建一个类，并将其命名为 `CategoryRepo.cs`。继承 `BaseRepo<Category>`，并确保 `using` 语句与以下内容一致：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
using SpyStore.DAL.Repos.Base;
using SpyStore.Models.Entities;
```

添加两个构造函数以匹配基类构造函数，如下所示：

```csharp
namespace SpyStore.DAL.Repos
{
    public class CategoryRepo : RepoBase
    {
        public CategoryRepo(DbContextOptions options)
            : base(options)
        {
        }
        public CategoryRepo()
        {
        }
    }
}
```

`GetAll()` 和 `GetRange()` 方法重写了基类方法，以便按 `CategoryName` 排序。

```csharp
public override IEnumerable GetAll()
    => Table.OrderBy(x => x.CategoryName);
public override IEnumerable GetRange(int skip, int take)
    => GetRange(Table.OrderBy(x => x.CategoryName), skip, take);
```

这个仓储基本完成，只差一小部分额外功能，涉及将在下一类中添加的 `Product` 类。该类非常小，添加仓储将与创建 `CategoryRepo` 一样简单，因为大部分繁重工作都由 `RepoBase<T>` 类完成。这种代码复用展示了使用仓储的另一个优势。

源代码 包含额外单元测试的 `SpyStore.DAL` 解决方案可在下载文件的 `Chapter` `01` 子目录中找到。

## 总结

在本章中，你了解了实体框架（EF）和对象关系映射器，以及它们如何帮助应用程序开发。你学习了 .NET Core 和 Entity Framework Core（EF Core），这是流行的 .NET 和 EF 框架的新跨平台版本。开篇部分以对数据访问层所用数据库的回顾结束。

下一部分从安装 Visual Studio 2017 和 .NET Core 开始，然后创建了解决方案和项目。接着，你使用 NuGet 更新了默认包并添加了额外包，包括 EF Core 和 xUnit 的包。

在安装好工具并创建项目后，本章逐步指导你实现了在项目中使用 `Category` 模型所需的一切。这包括添加 `EntityBase` 和 `Category` 模型类，使用数据注解配置它们，以及添加 `DbContext` 的 `StoreContext` 实例。最后，你创建了一个迁移并执行它来创建数据库和数据库表。

下一部分讨论了 EF Core 和 CRUD 操作背后的理论。然后，添加了单元测试，不仅确认一切按预期工作，还验证了我们对 EF Core 的理解是准确的。

最后一部分构建了基础仓储，封装了 CRUD 代码的很大一部分，并包装了 `SaveChanges` 以实现集中式错误处理。最后，添加了 `CategoryRepo`，重写了 `GetAll` 和 `GetRange` 方法，以按 `CategoryName` 字段排序检索记录。

下一章将完成整个对象模型，添加其他仓储，并创建用于使用样本数据填充数据库的工具，以便进行测试。