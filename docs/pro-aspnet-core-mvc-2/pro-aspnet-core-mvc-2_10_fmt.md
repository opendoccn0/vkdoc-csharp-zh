# 使用 ASP.NET Core MVC 与 Visual Studio Code

在本章及前几章中，我演示了如何使用 ASP.NET Core MVC 创建一个真实的电子商务应用程序。这个扩展示例介绍了许多关键的 MVC 特性：控制器、操作方法、路由、视图、元数据、验证、布局、身份验证等。你还了解了如何使用与 MVC 相关的一些关键技术，包括 `Entity Framework Core`、依赖注入和单元测试。最终成果是一个具有清晰、面向组件架构的应用程序，该架构分离了各种关注点，并且代码库易于扩展和维护。至此，`SportsStore` 应用程序的讲解就结束了。在下一章中，我将向你展示如何使用 `Visual Studio Code` 创建 ASP.NET Core MVC 应用程序。

## 13. 使用 Visual Studio Code

在本章中，我将向你展示如何使用 `Visual Studio Code` 创建 ASP.NET Core MVC 应用程序。`Visual Studio Code` 是微软出品的一款开源、跨平台编辑器。尽管名称相似，但 `Visual Studio Code` 与 `Visual Studio` 并无关联，它基于 `Electron` 框架，该框架也被 `Atom` 编辑器所使用，而 `Atom` 编辑器深受 `Angular` 等其他 Web 应用框架开发者的欢迎。

`Visual Studio Code` 支持 `Windows`、`macOS` 以及最流行的 `Linux` 发行版。即使它缺少 `Visual Studio` 提供的所有花哨功能，但它已经发展成为一个实用且功能齐全的开发环境。我发现自己越来越频繁地使用 `Visual Studio Code`，因为它操作简单、运行快速，并且对 `JavaScript` 和 `TypeScript` 等其他语言有良好的支持。

### 设置开发环境

设置 `Visual Studio Code` 的过程需要一些准备工作，因为 `Visual Studio` 中包含的部分功能是由外部工具处理的。其中一些工具与 `Visual Studio` 在后台使用的工具相同，但另一些对于 `.NET` 开发领域来说是新的，可能不太熟悉。好消息是，这些工具被其他 Web 应用框架的开发者广泛使用，并且质量和功能都很好。在接下来的章节中，我将带你逐步完成安装 `Visual Studio Code` 以及 MVC 开发所需的基本工具和插件的流程。

#### 安装 Node.js

在客户端开发领域，`Node.js`（也称为 `Node`）已成为许多流行开发工具所依赖的运行时环境。`Node` 创建于 2009 年，是一个用于运行用 `JavaScript` 编写的服务器端应用程序的简单高效的运行时环境。它基于 `Chrome` 浏览器中使用的 `JavaScript` 引擎，并提供了在浏览器环境之外执行 `JavaScript` 代码的 API。

`Node.js` 作为应用服务器取得了一定的成功，但就本章而言，它的重要性在于它为新一代跨平台构建工具和包管理器奠定了基础。`Node` 团队一些明智的设计决策以及 `Chrome JavaScript` 运行时提供的跨平台支持，创造了一个被热情的工具开发者（尤其是那些希望支持 Web 应用程序开发的开发者）所抓住的机会。

> **注意**：`Node.js` 有两个版本可用。长期支持版（LTS）为部署到需要最小化变更的生产环境提供了稳定的基础。LTS 更新每 6 个月发布一次，并维护 18 个月。当前版本（Current）是一个变化更快的版本，更注重新功能而非稳定性。在本章中，我使用了当前版本。

##### 在 Windows 上安装 Node.js

从 [`http://nodejs.org`](http://nodejs.org) 下载并运行适用于 `Windows` 的 `Node.js` 安装程序。安装 `Node.js` 时，请确保将其添加到路径中。图 13-1 显示了 `Windows` 安装程序，它提供了修改 `PATH` 环境变量作为安装选项。

![A338050_7_En_13_Fig1_HTML.jpg](img/A338050_7_En_13_Fig1_HTML.jpg)

**图 13-1.** 将 `Node` 添加到路径

##### 在 macOS 上安装 Node.js

你可以从 [`http://nodejs.org`](http://nodejs.org) 下载适用于 `macOS` 的安装程序。运行安装程序并接受默认设置。安装完成后，确保 `/usr/local/bin` 在你的 `$PATH` 中。

##### 在 Linux 上安装 Node.js

在 `Linux` 上安装 `Node.js` 最简单的方法是使用包管理器；`Node` 团队在 [`http://nodejs.org/en/download/package-manager`](http://nodejs.org/en/download/package-manager) 提供了主要发行版的安装说明。对于 `Ubuntu`，我使用了清单 13-1 中的命令来下载和安装 `Node.js`。

```
sudo curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**清单 13-1.** 安装 `Node.js`

##### 检查 Node 安装

完成安装后，打开一个新的命令提示符并运行清单 13-2 中所示的命令，以检查 `Node` 是否正常工作并显示已安装的版本。

```
node -v
```

**清单 13-2.** 检查 `Node` 安装

如果安装成功并且 `Node` 已添加到路径中，你将看到版本号。在撰写本文时，`Node` 的当前版本是 6.11.2。如果在按照本章示例操作时得到意外结果，请尝试使用此特定版本。

#### 安装 Git

`Visual Studio Code` 包含集成的 `Git` 支持，但需要单独安装以支持用于管理客户端包的 `Bower` 工具。

##### 在 Windows 或 macOS 上安装 Git

从 [`https://git-scm.com/downloads`](https://git-scm.com/downloads) 下载并运行安装程序。

##### 在 Linux 上安装 Git

大多数 `Linux` 发行版已预装 `Git`。如果你仍想安装它，请查阅你发行版在 [`https://git-scm.com/download/linux`](https://git-scm.com/download/linux) 上的安装说明。对于 `Ubuntu`，我使用了清单 13-3 中所示的命令。

```
sudo apt-get install git
```

**清单 13-3.** 在 `Ubuntu` 上安装 `Git`

##### 检查 Git 安装

完成安装后，在新的命令提示符/终端中运行清单 13-4 中所示的命令，以检查 `Git` 是否已安装并可用。

```
git --version
```

**清单 13-4.** 检查 `Git` 安装

此命令会打印出已安装的 `Git` 包的版本。在撰写本文时，适用于 `Windows` 和 `macOS` 的最新 `Git` 版本是 2.14.1，适用于 `Linux` 的最新 `Git` 版本是 2.7.4。

#### 安装 Bower

`Node.js` 自带 `Node` 包管理器（`NPM`），用于下载和安装用 `JavaScript` 编写的开发包。本章唯一需要的包是 `Bower`，它用于管理客户端包，我在第 6 章中介绍过。运行清单 13-5 中所示的命令，在 `Windows` 上下载并安装 `Bower`。

```
npm install -g bower@1.8.0
```

**清单 13-5.** 在 `Windows` 上安装 `Bower` 包

对于 `Linux` 和 `macOS`，使用相同的命令，但需要 `sudo`，如清单 13-6 所示。

```
sudo npm install -g bower@1.8.0
```

**清单 13-6.** 在 `Linux` 或 `macOS` 上安装 `Bower` 包

#### 安装 .NET Core

ASP.NET Core MVC 开发需要 `.NET Core` 运行时。每个支持的平台都有自己的安装过程，详见 [`www.microsoft.com/net/core`](http://www.microsoft.com/net/core)。微软为 `Windows` 和 `macOS` 提供了安装程序，并为 `Linux` 提供了使用 `tar` 归档文件的安装说明。

##### 在 Windows 和 macOS 上安装 .NET Core

要在 `Windows` 或 `macOS` 上安装 `.NET Core`，只需下载并运行 `.NET Core SDK` 安装程序即可。

##### 在 Linux 上安装 .NET Core

Microsoft 提供了在主流 Linux 发行版上安装 .NET Core 的说明，详见 [`www.microsoft.com/net/core`](http://www.microsoft.com/net/core)。本章使用 Ubuntu，安装过程首先需要为 `apt-get` 设置一个新的源，命令如列表 13-7 所示。

```
sudo sh -c 'echo "deb [arch=amd64] https://apt-mo.trafficmanager.net/repos/dotnet-release/ xenial main" > /etc/apt/sources.list.d/dotnetdev.list'
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 417A0893
sudo apt-get update
```

列表 13-7. 在 Ubuntu Linux 上准备安装 .NET Core

下一步是安装 .NET Core，如列表 13-8 所示。

```
sudo apt-get install dotnet-sdk-2.0.0
```

列表 13-8. 在 Ubuntu Linux 上安装 .NET Core

## 检查 .NET Core 安装

无论使用何种平台，都可以检查 .NET Core 是否已安装并准备就绪。打开一个新的命令提示符或终端，运行列表 13-9 中的命令。

```
dotnet --version
```

列表 13-9. 检查 .NET Core 版本

`dotnet` 命令启动 .NET 运行时，将显示已安装的 .NET 包的版本号。在撰写本文时，当前版本是 `2.0.0`，但当你阅读本书时，这个版本可能已被取代。

## 安装 Visual Studio Code

最重要的步骤是下载并安装 Visual Studio Code，可从 [`http://code.visualstudio.com`](http://code.visualstudio.com) 获取。安装包适用于 Windows、macOS 和主流 Linux 发行版。请下载并安装适合你平台的包。

> **注意**：微软每月发布一次 Visual Studio Code 的新版本，这意味着你安装的版本将与我撰写本文时的当前版本不同。因此，完成本章中的某些示例可能需要进行一些尝试，但基本原理应保持不变。

### 在 Windows 上安装 Visual Studio Code

要在 Windows 上安装 Visual Studio Code，只需运行安装程序。安装完成后，Visual Studio Code 将启动，你将看到编辑器窗口，如图 13-2 所示。

### 在 macOS 上安装 Visual Studio Code

Visual Studio Code 为 Mac 提供了一个 zip 存档，可从 [`https://go.microsoft.com/fwlink/?LinkID=620882`](https://go.microsoft.com/fwlink/?LinkID=620882) 下载。解压存档并双击其中的 `Visual Studio Code.app` 文件以启动 Visual Studio Code，将显示如图 13-2 所示的编辑器窗口。

### 在 Linux 上安装 Visual Studio Code

微软为 Debian 和 Ubuntu 提供了 `.deb` 文件，为 Red Hat、Fedora 和 CentOS 提供了 `.rpm` 文件。请下载并安装适合你 Linux 发行版的文件。由于本章使用 Ubuntu，我下载了 `.deb` 文件并使用 Ubuntu 软件工具进行安装。

安装完成后，运行列表 13-10 中的命令以启动 Visual Studio Code，将显示如图 13-2 所示的编辑器窗口。

```
/usr/share/code/code
```

列表 13-10. 在 Linux 上启动 Visual Studio Code

### 检查 Visual Studio Code 安装

Visual Studio Code 安装成功的测试就是能够启动应用程序并看到编辑器，如图 13-2 所示。（我更改了配色方案，因为深色默认颜色不适合为本书创建截图。）

![A338050_7_En_13_Fig2_HTML.jpg](img/A338050_7_En_13_Fig2_HTML.jpg)

图 13-2. 在 Windows、macOS 和 Ubuntu Linux 上运行 Visual Studio Code

## 安装 Visual Studio Code C# 扩展

Visual Studio Code 通过扩展支持特定语言的功能，尽管这些扩展与 Visual Studio 2015 支持的扩展不同。ASP.NET Core MVC 开发最重要的扩展是添加对 C# 的支持，这似乎是基本安装中的一个奇怪遗漏，但反映了微软将 Visual Studio Code 定位为通用跨平台编辑器的事实，该编辑器支持尽可能广泛的语言和框架。

要安装 C# 扩展，请单击 Visual Studio Code 窗口左侧的扩展图标。在搜索框中输入 `csharp`，并在列表中定位 C# for Visual Studio Code 扩展，如图 13-3 所示。

![A338050_7_En_13_Fig3_HTML.jpg](img/A338050_7_En_13_Fig3_HTML.jpg)

图 13-3. 定位 C# 扩展

单击“安装”按钮，Visual Studio Code 将下载并安装该扩展。单击“重新加载”按钮以重启 Visual Studio Code 并激活扩展，如图 13-4 所示。

![A338050_7_En_13_Fig4_HTML.jpg](img/A338050_7_En_13_Fig4_HTML.jpg)

图 13-4. 启用 C# 扩展

## 创建 ASP.NET Core 项目

Visual Studio Code 没有集成创建 ASP.NET Core 项目的支持，但你可以使用 `dotnet` 命令行创建新项目。

正确设置文件夹结构对于正确配置项目非常重要，尤其是在处理单元测试时。在方便的位置创建一个名为 `InvitesProjects` 的项目。该文件夹将包含 ASP.NET Core MVC 和单元测试项目。

接下来，在 `InvitesProjects` 文件夹内创建一个名为 `PartyInvites` 的文件夹，使用命令提示符导航到该文件夹，并运行列表 13-11 中所示的命令。

```
dotnet new web --language C# --framework netcoreapp2.0
```

列表 13-11. 在 PartyInvites 文件夹中创建新项目

`dotnet new` 命令提供对项目模板的命令行访问，列表 13-11 中指定的 `web` 模板对应于我在前面章节中使用的 Visual Studio 空模板。表 13-1 描述了可用于 ASP.NET Core 开发的项目模板集。（还有其他模板可用，但它们不用于 ASP.NET Core。运行 `dotnet new --help` 命令可查看完整列表。）

表 13-1. 用于 ASP.NET Core 开发的 dotnet new 模板

| 名称 | 描述 |
| --- | --- |
| `web` | 这是前面章节中使用的空模板，它创建一个 ASP.NET Core 项目，但不启用 MVC 框架。 |
| `mvc` | 这是第 2 章中使用的 Web 应用程序（模型-视图-控制器）模板，它创建一个包含 MVC 框架以及占位控制器和视图的 ASP.NET Core 项目。 |
| `xunit` | 这是 xUnit 测试项目（.NET Core）模板，它使用 xUnit 包设置单元测试，如第 7 章所述。 |

## 使用 Visual Studio Code 准备项目

要在 Visual Studio Code 中打开项目，请从“文件”菜单中选择“打开文件夹”，导航到 `InvitesProjects` 文件夹，然后单击“选择文件夹”按钮。Visual Studio Code 将打开项目并自动安装一些编辑和调试 C# 应用程序所需的包。在首次开始编辑文件几秒钟后，你将看到一条消息，提示向项目添加项，如图 13-5 所示。

![A338050_7_En_13_Fig5_HTML.jpg](img/A338050_7_En_13_Fig5_HTML.jpg)

图 13-5. 提示向项目添加资产

点击“是”按钮。Visual Studio Code 将创建一个 `.vscode` 文件夹，并添加一些用于配置构建过程的文件。Visual Studio Code 默认采用三栏式布局。侧边栏（如图 13-6 高亮所示）提供了对主要功能区域的访问。

![A338050_7_En_13_Fig6_HTML.jpg](img/A338050_7_En_13_Fig6_HTML.jpg)

图 13-6. Visual Studio Code 侧边栏

最顶部的按钮用于打开资源管理器窗格，其中显示已打开文件夹的内容。其他按钮则提供对搜索功能、集成源代码管理、调试器以及已安装扩展集的访问。

在资源管理器窗格中点击一个文件即可打开进行编辑。可以同时编辑多个文件，并且可以通过点击窗口右上角的`拆分编辑器`按钮来创建新的编辑器窗格。Visual Studio Code 编辑器非常出色，提供了良好的 IntelliSense 支持，并能辅助完成 NuGet 和 Bower 包名称及版本的补全。

除了项目文件夹的内容外，资源管理器窗格还会显示当前正在编辑的文件，这有助于你专注于正在处理的文件子集，在处理大型项目中的相关文件子集时，这是一个很有帮助的补充。

## 管理客户端包

在 Visual Studio Code 项目中，使用 Bower 来管理客户端包，这与在 Visual Studio 中的做法相同，尽管需要额外做一些工作。

第一步是添加一个名为 `.bowerrc` 的文件，该文件用于告诉 Bower 将其包安装到何处。右键点击 `PartyInvites` 文件夹，然后从弹出菜单中选择`新建文件`，如图 13-7 所示。

![A338050_7_En_13_Fig7_HTML.jpg](img/A338050_7_En_13_Fig7_HTML.jpg)

图 13-7. 创建新文件

将文件名设置为 `.bowerrc`（注意文件名中有两个 `r`），并添加清单 13-12 所示的内容。

```json
{
"directory": "wwwroot/lib"
}
```

清单 13-12. `.bowerrc` 文件的内容

接下来，创建一个名为 `bower.json` 的文件，并添加清单 13-13 所示的内容。

```json
{
"name": "PartyInvites",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
```

清单 13-13. `bower.json` 文件的内容

使用命令提示符/终端在 `PartyInvites` 文件夹中运行清单 13-14 所示的命令。此命令使用 Bower 工具下载并安装 `bower.json` 文件中指定的客户端包。

```bash
bower install
```

清单 13-14. 安装客户端包

## 配置应用程序

项目初始化过程创建了一个空项目，没有对 MVC 的支持。清单 13-15 显示了对 `Startup.cs` 文件的更改，以使用最基本的配置设置 MVC，相关语句在第 14 章中描述。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace PartyInvites {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 13-15. 在 `Startup.cs` 文件中添加对 MVC 的支持

## 构建并运行项目

要构建并运行项目，请在 `PartyInvites` 目录中运行清单 13-16 所示的命令。

```bash
dotnet run
```

清单 13-16. 运行应用程序

Visual Studio Code 将编译项目中的代码，并使用第 14 章中描述的 Kestrel 应用服务器来运行应用程序，等待端口 5000 上的 HTTP 请求。

Visual Studio Code 不提供检测 C# 类文件更改的支持，这意味着当你进行更改时，必须停止应用程序并重新启动。

要测试应用程序，请使用浏览器导航到 `http://localhost:5000`。你将看到如图 13-8 所示的响应。显示 404 错误是因为项目中目前没有控制器来处理请求。

![A338050_7_En_13_Fig8_HTML.jpg](img/A338050_7_En_13_Fig8_HTML.jpg)

图 13-8. 测试示例应用程序

## 重新创建 PartyInvites 应用程序

所有准备工作都已完成，这意味着我可以将重点转移到创建 MVC 应用程序上。我将从第 2 章重新创建简单的 `PartyInvites` 应用程序，但会进行一些更改和补充，以突出在 Visual Studio Code 中的工作方式。

### 创建模型和仓库

首先，右键点击 `PartyInvites` 文件夹，然后从弹出菜单中选择`新建文件夹`，如图 13-9 所示。将文件夹名称设置为 `Models`。

![A338050_7_En_13_Fig9_HTML.jpg](img/A338050_7_En_13_Fig9_HTML.jpg)

图 13-9. 创建新文件夹

在资源管理器窗格中右键点击 `Models` 文件夹，从弹出菜单中选择`新建文件`，将文件名设置为 `GuestResponse.cs`，并添加清单 13-17 中所示的 C# 代码。

### 使用 Visual Studio Code 编辑器

Visual Studio Code（以及本章前面安装的 C# 扩展）为 C# 文件以及常见的 Web 格式（如 JavaScript、CSS 和纯 HTML 文件）提供了完整的编辑体验。在许多方面，在 Visual Studio Code 中编写 MVC 应用程序与在 Visual Studio 编辑器中有很多共同点：都有 IntelliSense 支持、颜色编码和错误高亮显示（并附带修复建议）。

Visual Studio Code 的主要不足在于缺乏自定义功能，尤其是在代码格式化方面。在我撰写本文时，其他语言已有可用的配置选项，但 C# 扩展不允许自定义，如果你偏好的编码风格不是它默认支持的，这可能会让工作变得有点困难。但总体而言，编辑器响应迅速且易于使用，在 macOS 或 Linux 上编写 MVC 应用程序并不会让人感觉是二等体验。

```csharp
using System.ComponentModel.DataAnnotations;
namespace PartyInvites.Models {
public class GuestResponse {
public int id {get; set; }
[Required(ErrorMessage = "Please enter your name")]
public string Name { get; set; }
[Required(ErrorMessage = "Please enter your email address")]
[RegularExpression(".+\\@.+\\..+",
ErrorMessage = "Please enter a valid email address")]
public string Email { get; set; }
[Required(ErrorMessage = "Please enter your phone number")]
public string Phone { get; set; }
[Required(ErrorMessage = "Please specify whether you'll attend")]
public bool? WillAttend { get; set; }
}
}
```

清单 13-17. `PartyInvites/Models` 文件夹中 `GuestResponse.cs` 文件的内容

接下来，在 `Models` 文件夹中添加一个名为 `IRepository.cs` 的文件，并使用它来定义清单 13-18 中所示的接口。本章中的应用程序与第 2 章中的应用程序之间最重要的区别在于，我将把模型数据存储在持久化数据库中。`IRepository` 接口描述了应用程序将如何访问模型数据，而无需指定其实现。

```markdown
# 创建数据库

在本书的其余部分，每当我需要演示需要数据持久化的功能时，我都会使用 LocalDB 功能，它是 Microsoft SQL Server 的简化版本。但 LocalDB 功能仅在 Windows 上可用，这意味着在其他平台上创建 ASP.NET Core MVC 应用程序时需要替代方案。LocalDB 的最佳替代方案是 SQLite，它是一个跨平台、零配置的数据库，可以嵌入到应用程序中，并且 Microsoft 已在 Entity Framework Core 中为其提供了支持，Entity Framework Core 是 ASP.NET Core MVC 应用程序通常使用的数据访问层。在接下来的章节中，我将逐步介绍将 SQLite 添加到项目并将其用作聚会回复数据存储的过程。

## 使用 Sqlite 进行开发

LocalDB 如此有用的原因之一是因为它允许使用 SQL Server 数据库引擎进行开发，这使得过渡到生产 SQL Server 环境变得简单且基本无风险。SQLite 是一个优秀的数据库，但它不太适合大规模 Web 应用程序，这意味着在部署 MVC 应用程序时需要过渡到另一个数据库。可以使用我在第 14 章中描述的项目配置功能简化配置更改，但您需要在暂存环境中彻底测试应用程序，以发现生产数据库引入的任何差异。

如果您不确定是否在生产环境中使用 SQLite，请参阅 [`https://www.sqlite.org/whentouse.html`](https://www.sqlite.org/whentouse.html)。此页面很好地总结了 SQLite 的优势和不足。

需要注意的一个问题是，SQLite 不支持 Entity Framework Core 可以为其他数据库生成的完整架构更改集。在开发中使用 SQLite 时，这通常不是问题，因为您可以删除数据库文件并生成一个具有干净架构的新文件。但是，如果您考虑使用 SQLite 部署应用程序，这会使事情变得复杂。

如果您想在开发和生产中使用相同的数据库，请查阅 [`http://ef.readthedocs.io/en/latest/providers/index.html`](http://ef.readthedocs.io/en/latest/providers/index.html) 上受支持的 Entity Framework Core 数据库列表。在我撰写本文时，该列表很短，但 Microsoft 已宣布支持比 SQLite 更适合部署并且也可以在非 Windows 平台上运行的数据库。

## 添加数据库包

包含用于创建和应用数据库迁移的命令行工具的 NuGet 包必须手动添加到项目中。打开 `PartyInvites.csproj` 文件并添加列表 13-22 中所示的元素。

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="2.0.0" />
    <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.0" />
  </ItemGroup>
</Project>
```

*列表 13-22. 将 NuGet 包添加到 `PartyInvites` 文件夹的 `PartyInvites.csproj` 文件中*

保存更改并在 `PartyInvites` 文件夹中运行列表 13-23 中所示的命令，以确保下载并安装新包。

```
dotnet restore
```

```csharp
using System.Collections.Generic;
namespace PartyInvites.Models {
public interface IRepository {
IEnumerable Responses {get; }
void AddResponse(GuestResponse response);
}
}
```

*列表 13-18. `PartyInvites/Models` 文件夹中 `IRepository.cs` 文件的内容*

在 `Models` 文件夹中添加一个名为 `ApplicationDbContext.cs` 的文件，并使用它来定义列表 13-19 中所示的数据库上下文类。

```csharp
using Microsoft.EntityFrameworkCore;
namespace PartyInvites.Models {
public class ApplicationDbContext : DbContext {
public ApplicationDbContext() {}
protected override void OnConfiguring(DbContextOptionsBuilder builder) {
builder.UseSqlite("Filename=./PartyInvites.db");
}
public DbSet Invites {get; set;}
}
}
```

*列表 13-19. `PartyInvites/Models` 文件夹中 `ApplicationDbContext.cs` 文件的内容*

SQLite 将其数据存储在一个文件中，该文件由上下文类指定。对于示例应用程序，数据将存储在一个名为 `PartyInvites.db` 的文件中，该文件在 `OnConfiguring` 方法中定义。

为了完成存储和访问模型数据所需的类集，需要一个使用数据库上下文类的 `IRepository` 接口实现。在 `Models` 文件夹中添加一个名为 `EFRepository.cs` 的新文件，并添加列表 13-20 中所示的代码。

```csharp
using System.Collections.Generic;
namespace PartyInvites.Models {
public class EFRepository : IRepository {
private ApplicationDbContext context = new ApplicationDbContext();
public IEnumerable Responses => context.Invites;
public void AddResponse(GuestResponse response) {
context.Invites.Add(response);
context.SaveChanges();
}
}
}
```

*列表 13-20. `PartyInvites/Models` 文件夹中 `EFRepository.cs` 文件的内容*

`EFRepository` 类遵循与我在第 8 章中设置 SportsStore 数据库时使用的类似模式。在列表 13-21 中，我在 `Startup` 类的 `ConfigureServices` 方法中添加了一条配置语句，告诉 ASP.NET 在依赖注入功能（在第 18 章中描述）需要 `IRepository` 接口的实现时创建 `EFRepository` 类。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using PartyInvites.Models;
namespace PartyInvites {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

*列表 13-21. 在 `PartyInvites` 文件夹的 `Startup.cs` 文件中配置仓库*
```

### 创建并应用数据库迁移

创建数据库遵循与 Visual Studio 相同的过程。要创建初始数据库迁移，请在 `PartyInvites` 文件夹中运行列表 13-24 中的命令。

```
dotnet ef migrations add Initial
```

`列表 13-24. 创建数据库迁移`

Entity Framework Core 将创建一个名为 `Migrations` 的文件夹，其中包含将用于设置数据库架构的 C# 类。要应用数据库迁移，请在 `PartyInvites` 文件夹中运行列表 13-25 中所示的命令，该命令将在 `PartyInvites` 文件夹中创建数据库。

```
dotnet ef database update
```

`列表 13-25. 应用数据库迁移`

Visual Studio Code 不包含检查 SQLite 数据库的支持，但您可以在 [`http://sqlitebrowser.org`](http://sqlitebrowser.org) 上找到适用于 Windows、macOS 和 Linux 的优秀开源工具。

### 创建控制器和视图

在本节中，我将控制器和视图添加到应用程序中。我首先创建了一个 `PartyInvites/Controllers` 文件夹，并向其中添加了一个名为 `HomeController.cs` 的文件，我用它来创建列表 13-26 中所示的控制器。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;
using System.Linq;
namespace PartyInvites.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) =>
this.repository = repo;
public ViewResult Index() {
int hour = DateTime.Now.Hour;
ViewBag.Greeting = hour  View();
[HttpPost]
public ViewResult RsvpForm(GuestResponse guestResponse) {
if (ModelState.IsValid) {
repository.AddResponse(guestResponse);
return View("Thanks", guestResponse);
} else {
// there is a validation error
return View();
}
}
public ViewResult ListResponses() =>
View(repository.Responses.Where(r => r.WillAttend == true));
}
}
```

`列表 13-26. PartyInvites/Controllers 文件夹中 HomeController.cs 文件的内容`

为了设置内置的标签助手，我创建了一个 `PartyInvites/Views` 文件夹，并添加了一个名为 `_ViewImports.cshtml` 的文件，其中包含列表 13-27 所示的表达式。

```csharp
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

`列表 13-27. PartyInvites/Views 文件夹中 _ViewImports.cshtml 文件的内容`

接下来，我创建了一个 `Views/Home` 文件夹，并添加了一个名为 `MyView.cshtml` 的文件，该文件是列表 13-26 中 `Index` 操作方法选择的视图。我添加了列表 13-28 所示的标记。

```html
@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <h1>We're going to have an exciting party!</h1>
    <h2>And you are invited</h2>
    <a asp-action="RsvpForm">RSVP Now</a>
</body>
</html>
```

`列表 13-28. PartyInvites/Views/Home 文件夹中 MyView.cshtml 文件的内容`

我向 `Views/Home` 文件夹添加了一个名为 `RsvpForm.cshtml` 的文件，并添加了列表 13-29 所示的内容。此视图提供了受邀者填写以接受或拒绝派对邀请的 HTML 表单。

```html
@model PartyInvites.Models.GuestResponse
@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>RsvpForm</title>
</head>
<body>
    <h2>RSVP</h2>
    <form asp-action="RsvpForm" method="post">
        <p>
            <label asp-for="Name">Your name:</label>
            <input asp-for="Name" />
        </p>
        <p>
            <label asp-for="Email">Your email:</label>
            <input asp-for="Email" />
        </p>
        <p>
            <label asp-for="Phone">Your phone:</label>
            <input asp-for="Phone" />
        </p>
        <p>
            <label>Will you attend?</label>
            <select asp-for="WillAttend">
                <option value="">Choose an option</option>
                <option value="true">Yes, I'll be there</option>
                <option value="false">No, I can't come</option>
            </select>
        </p>
        <button type="submit">Submit RSVP</button>
    </form>
</body>
</html>
```

`列表 13-29. PartyInvites/Views/Home 文件夹中 RsvpForm.cshtml 文件的内容`

下一个视图文件名为 `Thanks.cshtml`，同样创建于 `Views/Home` 文件夹中，其内容如列表 13-30 所示，当客人提交回复后显示。

```html
@model PartyInvites.Models.GuestResponse
@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Thanks</title>
</head>
<body>
    <h2>Thank you, @Model.Name!</h2>
    @if (Model.WillAttend == true) {
        @:It's great that you're coming. The drinks are already in the fridge!
    } else {
        @:Sorry to hear that you can't make it, but thanks for letting us know.
    }
    <p><a asp-action="ListResponses">Click here</a> to see who is coming.</p>
</body>
</html>
```

## 列表 13-30. `PartyInvites/Views/Home` 文件夹中 `Thanks.cshtml` 文件的内容

最后一个视图名为 `ListResponses.cshtml`，与本示例中的其他视图一样，被添加到 `Views/Home` 文件夹。此视图使用列表 13-31 所示的标记显示客人回复列表。

```html
@model IEnumerable<PartyInvites.Models.GuestResponse>
@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Responses</title>
</head>
<body>
    <h2>Here is the list of people attending the party</h2>
    <table>
        <thead>
            <tr><th>Name</th><th>Email</th><th>Phone</th></tr>
        </thead>
        <tbody>
            @foreach (PartyInvites.Models.GuestResponse r in Model) {
                <tr><td>@r.Name</td><td>@r.Email</td><td>@r.Phone</td></tr>
            }
        </tbody>
    </table>
</body>
</html>
```

## 列表 13-31. `PartyInvites/Views/Home` 文件夹中 `ListResponses.cshtml` 文件的内容

在 `PartyInvites` 项目中运行 `dotnet run` 命令，以编译项目并启动 ASP.NET Core 运行时。应用程序启动后，您可以通过导航到 `http://localhost:5000` 查看完成的应用程序，如图 13-10 所示。

![A338050_7_En_13_Fig10_HTML.jpg](img/A338050_7_En_13_Fig10_HTML.jpg)

## 图 13-10. 运行完成的应用程序

## 在 Visual Studio Code 中进行单元测试

使用 Visual Studio Code 进行单元测试的过程与 Visual Studio 类似。第一步是创建一个单独的单元测试项目。在 `InvitesProject` 文件夹中创建一个名为 `Tests` 的文件夹，并在新文件夹中运行列表 13-32 所示的命令来创建单元测试项目。

```
dotnet new xunit --language C# --framework netcoreapp2.0
```

## 列表 13-32. 创建单元测试项目

在 `Tests` 文件夹中运行列表 13-33 所示的命令，以添加对应用程序项目的引用，从而使其包含的类可用于测试。

```
dotnet add reference ../PartyInvites/PartyInvites.csproj
```

## 列表 13-33. 添加对应用程序项目的引用

### 创建单元测试

单元测试的创建方法如第 7 章所述。我向 `Tests` 文件夹添加了一个名为 `HomeControllerTests.cs` 的新类文件，其内容如列表 13-34 所示。

```csharp
using System;
using System.Collections.Generic;
using PartyInvites.Controllers;
using PartyInvites.Models;
using Xunit;
using Microsoft.AspNetCore.Mvc;
using System.Linq;
namespace Tests {
public class HomeControllerTests {
[Fact]
public void ListActionFiltersNonAttendees() {
//Arrange
HomeController controller = new HomeController(new FakeRepository());
// Act
ViewResult result = controller.ListResponses();
// Assert
Assert.Equal(2, (result.Model as IEnumerable<GuestResponse>).Count());
}
}
class FakeRepository : IRepository {
public IEnumerable<GuestResponse> Responses =>
new List<GuestResponse> {
new GuestResponse { Name = "Bob", WillAttend = true },
new GuestResponse { Name = "Alice", WillAttend = true },
new GuestResponse { Name = "Joe", WillAttend = false }
};
public void AddResponse(GuestResponse response) {
throw new NotImplementedException();
}
}
}
```

## 列表 13-34. `Tests` 文件夹中 `HomeControllerTests.cs` 文件的内容

这是一个标准的 xUnit 测试，它检查 `Home` 控制器中的 `ListResponses` 操作，并正确过滤掉存储库中 `WillAttend` 属性为 false 的 `GuestResponse` 对象。

### 运行测试

要执行项目中的单元测试，请在 `Tests` 文件夹中运行列表 13-35 所示的命令。

```
dotnet test
```

## 列表 13-35. 运行单元测试

项目中的所有测试都将运行并显示结果，产生如下输出：

```
Starting test execution, please wait...
[xUnit.net 00:00:00.6731479]   Discovering: Tests
[xUnit.net 00:00:00.7900132]   Discovered:  Tests
[xUnit.net 00:00:00.8432715]   Starting:    Tests
[xUnit.net 00:00:00.9967614]   Finished:    Tests
Total tests: 2. Passed: 2. Failed: 0. Skipped: 0.
Test Run Successful.
Test execution time: 1.6974 Seconds
```

结果中显示了两个测试，因为项目模板包含一个名为 `UnitTest1.cs` 的文件，其中包含一个空的单元测试。您可以删除此文件，如第 7 章所示。

## 总结

在本章中，我简要概述了如何使用 Visual Studio Code，这是一个轻量级的开发工具，支持在 Windows、macOS 和 Linux 上进行 ASP.NET Core MVC 开发。Visual Studio Code 还不能完全替代完整的 Visual Studio 产品，但它提供了创建 MVC 应用程序所需的核心功能，并且微软正在通过每月发布来增强它。

本书的这一部分到此结束。在第二部分中，我将开始深入探讨细节，并向您展示我用于创建应用程序的功能是如何深入工作的。