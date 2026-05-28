# 13. 使用 Visual Studio Code

在本章中，我将向你展示如何使用 Visual Studio Code 创建 ASP.NET Core MVC 应用程序，Visual Studio Code 是微软出品的一款开源、跨平台的编辑器。尽管名称相似，但 Visual Studio Code 与 Visual Studio 无关，它基于 Electron 框架，该框架也被其他 Web 应用程序框架（如 Angular）开发者所喜爱的 Atom 编辑器所使用。

Visual Studio Code 支持 Windows、OS X/macOS 以及最流行的 Linux 发行版。Visual Studio Code 仍处于早期阶段，并非所有功能都能按预期工作；不过，微软每月都会进行更新，进展非常迅速。一些当前的限制，例如对 ASP.NET Core 应用程序没有调试支持，在你阅读本书时可能已经得到解决，但要完成本书中的所有示例，仍然需要 Visual Studio 和 Windows。

Visual Studio Code 的开发过程不如完整版 Visual Studio 那样自动化，但它是可行的，并且为在其他操作系统上开发 ASP.NET Core MVC 应用程序，或作为 Windows 上 Visual Studio 2015 的轻量级替代方案，提供了一个不错的起点。

**注意：** 微软已宣布用于创建 ASP.NET Core MVC 应用程序的工具将在未来发生变化。有关新工具发布时的更新，请参阅本书在 Apress.com 上的页面。

## 设置开发环境

## 为 ASP.NET Core MVC 开发配置 Visual Studio Code

配置 Visual Studio Code 的过程需要一些额外工作，因为 Visual Studio 中内置的部分功能需要借助外部工具来实现。其中一些工具与 Visual Studio 在后台使用的工具相同，但另一些则是 .NET 开发领域的新工具，可能不太为人所熟悉。好消息是，这些工具被其他 Web 应用框架的开发者广泛使用，质量和功能都很出色。在接下来的章节中，我将引导你完成安装 Visual Studio Code 以及 MVC 开发所需的基本工具和插件的全过程。

## 安装 Node.js

在客户端开发领域，`Node.js`（也称为 Node）已成为许多流行开发工具所依赖的运行时环境。Node 于 2009 年诞生，最初是为用 JavaScript 编写的服务器端应用提供的一个简单高效的运行时。它基于 Chrome 浏览器中使用的 JavaScript 引擎，并提供了在浏览器环境之外执行 JavaScript 代码的 API。

`Node.js` 作为应用服务器取得了一定的成功，但本章之所以关注它，是因为它为新一代跨平台构建工具和包管理器奠定了基础。Node 团队一些明智的设计决策，加上 Chrome JavaScript 运行时提供的跨平台支持，创造了一个被热情的开发者（尤其是那些希望支持 Web 应用开发的开发者）所抓住的机遇。

> **注意**
> `Node.js` 有两个版本可供选择。长期支持（LTS）版本为部署到需要最小化变更的生产环境提供了稳定的基础。LTS 更新每 6 个月发布一次，并维护 18 个月。当前版本（Current）更新更频繁，更注重新功能而非稳定性。本章使用的是当前版本。

### 在 Windows 上安装 Node.js

从 [`nodejs.org`](http://nodejs.org) 下载并运行适用于 Windows 的 `Node.js` 安装程序。安装 `Node.js` 时，请确保将其添加到系统路径中。图 13-1 显示了 Windows 安装程序，其中提供了修改 `PATH` 环境变量作为安装选项。

![A338050_6_En_13_Fig1_HTML.jpg](img/A338050_6_En_13_Fig1_HTML.jpg)

**图 13-1.** 将 Node 添加到系统路径

### 在 OS X/macOS 上安装 Node.js

可以从 [`nodejs.org`](http://nodejs.org) 下载适用于 OS X/macOS 的安装程序。运行安装程序并接受默认设置。安装完成后，请确保 `/usr/local/bin` 已包含在你的 `$PATH` 中。

### 在 Linux 上安装 Node.js

在 Linux 上安装 `Node.js` 最简单的方法是使用包管理器；Node 团队已在 [`nodejs.org/en/download/package-manager`](http://nodejs.org/en/download/package-manager) 上为主要发行版提供了安装说明。对于 Ubuntu，我使用了以下命令来下载并安装 `Node.js`：

```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 检查 Node 安装

完成安装后，打开一个新的命令提示符并运行以下命令：

```
node -v
```

如果安装成功且 Node 已添加到系统路径，你将看到版本号。在撰写本文时，Node 的当前版本是 6.3.0。如果在按照本章示例操作时得到意外结果，请尝试使用此特定版本。

## 安装 Git

Visual Studio Code 包含集成的 Git 支持，但需要单独安装 Git 以支持用于管理客户端包的 Bower 工具。

### 在 Windows 或 OS X/macOS 上安装 Git

从 [`git-scm.com/downloads`](https://git-scm.com/downloads) 下载并运行安装程序。

### 在 Linux 上安装 Git

大多数 Linux 发行版已预装 Git。如果你仍想安装，请查阅 [`git-scm.com/download/linux`](https://git-scm.com/download/linux) 上针对你发行版的安装说明。对于 Ubuntu，我使用了以下命令：

```
sudo apt-get install git
```

### 检查 Git 安装

完成安装后，在新的命令提示符/终端中运行以下命令，以检查 Git 是否已安装并可用：

```
git --version
```

此命令会打印已安装的 Git 包的版本号。在撰写本文时，适用于 Windows 的最新 Git 版本是 2.9.0，适用于 OS X/macOS/Linux 的最新 Git 版本是 2.8.1。

## 安装 Yeoman、Bower 和 Gulp

`Node.js` 附带了 Node 包管理器（NPM），用于下载和安装用 JavaScript 编写的开发包。有几个包对 ASP.NET Core MVC 开发很有用，如表 13-1 所述。

**表 13-1.** 用于 ASP.NET Core 开发的有用 NPM 包

| 名称 | 描述 |
|------|------|
| `yo` | Yeoman（称为 `yo`）是一个工具，通过设置初始内容来简化新开发项目的启动，如“创建 ASP.NET Core 项目”部分所示。 |
| `bower` | 这与我在第 6 章中描述的 Bower 工具相同，用于管理客户端包。 |
| `generator-aspnet` | 此包为 Yeoman 提供创建新 ASP.NET Core MVC 项目所需的信息，如“创建 ASP.NET Core 项目”部分所述。 |

对于 Windows，使用以下命令安装这些包：

```
npm install -g yo@1.8.4 bower@1.7.9 generator-aspnet@0.2.1
```

当你阅读本章时，这些包可能有更新的版本，但安装命令中的版本是我用于创建示例的版本。对于 Linux 和 OS X/macOS，使用相同的命令，但需要加上 `sudo`。

```
sudo npm install -g yo@1.8.4 bower@1.7.9 generator-aspnet@0.2.1
```

## 安装 .NET Core

ASP.NET Core MVC 开发需要 .NET Core 运行时。每个支持的平台都有其自己的安装过程，详见 [www.microsoft.com/net/core](http://www.microsoft.com/net/core)。微软为 Windows 和 OS X/macOS 提供了安装程序，并为 Linux 提供了使用 tar 归档文件的安装说明。

### 在 Windows 上安装 .NET Core

要在 Windows 上安装 .NET Core，只需下载并运行 .NET Core SDK 安装程序（该程序与第 2 章中所需的 Visual Studio 版 .NET Core 安装程序是分开的）。

### 在 OS X/macOS 上安装 .NET Core

在运行 .NET Core 安装程序之前，你必须在 macOS 上安装最新版本的 OpenSSL 包；微软建议使用 Homebrew 包管理器来完成此操作。打开一个新的终端并运行以下命令来安装 Homebrew：

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

要升级 OpenSSL，请运行以下命令：

```
brew update
brew install openssl
brew link --force openssl
```

接下来，从 [`go.microsoft.com/fwlink/?LinkID=809124`](https://go.microsoft.com/fwlink/?LinkID=809124) 下载 .NET Core 安装程序。运行安装程序以将 .NET Core 添加到你的系统中。

### 在 Linux 上安装 .NET Core

微软在 [www.microsoft.com/net/core](http://www.microsoft.com/net/core) 上提供了在最流行的 Linux 发行版上安装 .NET Core 的说明。本章我使用了 Ubuntu，该过程首先需要使用以下命令为 `apt-get` 设置一个新的源：

```bash
sudo sh -c 'echo "deb [arch=amd64] https://apt-mo.trafficmanager.net/repos/dotnet/ trusty main" > /etc/apt/sources.list.d/dotnetdev.list'
sudo apt-key adv --keyserver apt-mo.trafficmanager.net --recv-keys 417A0893
sudo apt-get update
```

下一步是安装 .NET Core。

```bash
sudo apt-get install dotnet-dev-1.0.0-preview2-003121
```

## 检查 .NET Core 安装

无论你使用哪个平台，都可以检查 .NET Core 是否已安装并准备就绪。打开一个新的命令提示符或终端，运行以下命令：

```bash
dotnet --version
```

`dotnet` 命令启动 .NET 运行时，并显示你安装的 .NET 包的版本号。在撰写本文时，当前版本是 `1.0.0-preview2-003121`，但当你阅读本书时，这个版本可能已被取代。

## 安装 Visual Studio Code

最重要的步骤是下载并安装 Visual Studio Code，可从 [`http://code.visualstudio.com`](http://code.visualstudio.com) 获取。安装包适用于 Windows、OS X/macOS 和主流 Linux 发行版。请下载并安装适合你平台的包。

> **注意**：微软每月发布一次 Visual Studio Code 的新版本，这意味着你安装的版本将与我撰写本文时的当前版本（1.3 版）不同。因此，在完成本章部分示例时可能需要进行一些尝试，尽管基本原理应保持不变。

### 在 Windows 上安装 Visual Studio Code

要在 Windows 上安装 Visual Studio Code，只需运行安装程序。安装完成后，Visual Studio Code 将启动，你会看到编辑器窗口，如图 13-2 所示。

![A338050_6_En_13_Fig2_HTML.jpg](img/A338050_6_En_13_Fig2_HTML.jpg)

**图 13-2.** 在 Windows、OS X/macOS 和 Ubuntu Linux 上运行 Visual Studio Code

### 在 OS X/macOS 上安装 Visual Studio Code

Visual Studio Code 为 Mac 提供了一个 zip 存档，可从 [`https://go.microsoft.com/fwlink/?LinkID=620882`](https://go.microsoft.com/fwlink/?LinkID=620882) 下载。解压存档，双击其中的 `Visual Studio Code.app` 文件启动 Visual Studio Code，将显示如图 13-2 所示的编辑器窗口。

### 在 Linux 上安装 Visual Studio Code

微软为 Debian 和 Ubuntu 提供了 `.deb` 文件，为 Red Hat、Fedora 和 CentOS 提供了 `.rpm` 文件。下载并安装适合你 Linux 发行版的文件。由于本章使用 Ubuntu，我下载了 `.deb` 文件并使用以下命令安装：

```bash
sudo dpkg -i code_1.3.0-1467909982_amd64.deb
```

安装完成后，运行以下命令启动 Visual Studio Code，将显示如图 13-2 所示的编辑器窗口：

```bash
/usr/share/code/code
```

### 检查 Visual Studio Code 安装

Visual Studio Code 安装成功的测试就是能够启动应用程序并看到编辑器，如图 13-2 所示。（我更改了配色方案，因为深色默认颜色不适合为书籍创建截图。）

## 安装 Visual Studio Code C# 扩展

Visual Studio Code 通过扩展支持特定语言的功能，但这些扩展与 Visual Studio 2015 支持的扩展不同。对 ASP.NET Core MVC 开发最重要的扩展是添加对 C# 的支持，这看起来像是基础安装中的一个奇怪遗漏，但反映了微软将 Visual Studio Code 定位为通用跨平台编辑器的事实，它支持尽可能广泛的语言和框架。

要安装 C# 扩展，请从 Visual Studio Code 的“视图”菜单中选择“命令面板”。命令面板提供对 Visual Studio Code 所有命令的访问。输入 `ext` 并按回车，Visual Studio Code 将打开扩展窗口。输入 `csharp` 并在列表中定位“C# for Visual Studio Code”扩展，如图 13-3 所示。

![A338050_6_En_13_Fig3_HTML.jpg](img/A338050_6_En_13_Fig3_HTML.jpg)

**图 13-3.** 定位 C# 扩展

点击“安装”按钮，Visual Studio Code 将下载并安装该扩展。点击“启用”按钮激活扩展，如图 13-4 所示。

![A338050_6_En_13_Fig4_HTML.jpg](img/A338050_6_En_13_Fig4_HTML.jpg)

**图 13-4.** 启用 C# 扩展

## 创建 ASP.NET Core 项目

Visual Studio Code 没有集成创建 ASP.NET Core 项目的支持，它依赖 Yeoman 包来设置初始文件夹和文件结构，使用 `generator-aspnet` 包提供的模板。打开一个新的命令提示符或终端，导航到要创建 ASP.NET 项目的目录，并运行以下命令：

```bash
yo aspnet
```

此命令运行 Yeoman 并指示它创建一个新的 ASP.NET Core 项目。整个项目设置过程通过命令行完成，使用箭头键导航选项，使用回车键进行选择。表 13-2 描述了可用于 ASP.NET Core 开发的项目模板集。（还列出了一些其他模板，但它们不用于 ASP.NET Core。）

**表 13-2.** 用于 ASP.NET Core 开发的 Yeoman ASP.NET 项目模板

| 名称 | 描述 |
| --- | --- |
| Empty Web Application | 此模板创建一个初始内容最少的 ASP.NET Core 项目，类似于 Visual Studio 2015 的“空”模板。 |
| Web Application | 此模板创建一个包含控制器、视图和身份验证的初始内容的 ASP.NET Core 项目。这类似于启用了身份验证的 Visual Studio 2015“Web 应用程序”模板。 |
| Web Application Basic | 此模板创建一个包含控制器和视图但不包含身份验证的初始内容的 ASP.NET Core 项目。 |
| Web API Application | 此模板创建一个包含 API 控制器的 ASP.NET Core 项目（我将在第 20 章中描述）。这相当于 Visual Studio 2015 的“Web API”模板。 |

选择“Empty Web Application”模板并按回车。当提示输入项目名称时，输入 `PartyInvites`。以下是创建项目时看到的输出：

```
? What type of application do you want to create? Empty Web Application

? What's the name of your ASP.NET application? (EmptyWebApplication) PartyInvites
```

按回车，Yeoman 将创建一个 `PartyInvites` 文件夹，并用 ASP.NET Core 项目所需的最小文件集填充它。

## 使用 Visual Studio Code 准备项目

要在 Visual Studio Code 中打开项目，请从“文件”菜单中选择“打开文件夹”，导航到 `PartyInvites` 文件夹，然后点击“选择文件夹”按钮。Visual Studio Code 将打开项目，几秒钟后，你会看到一条消息，提示向项目添加项，如图 13-5 所示。

![A338050_6_En_13_Fig5_HTML.jpg](img/A338050_6_En_13_Fig5_HTML.jpg)

**图 13-5.** 向项目添加资产的提示

点击“是”按钮。Visual Studio Code 将创建一个 `.vscode` 文件夹，并添加一些配置构建过程的文件。Visual Studio Code 默认使用三栏布局。侧边栏（在图 13-6 中突出显示）提供了对主要功能区域的访问。

![A338050_6_En_13_Fig6_HTML.jpg](img/A338050_6_En_13_Fig6_HTML.jpg)

**图 13-6.** Visual Studio Code 侧边栏

最顶部的按钮用于打开资源管理器窗格，其中显示已打开文件夹的内容。其他按钮则提供对搜索功能、集成源代码管理、调试器以及已安装扩展集的访问。在资源管理器窗格中点击文件即可打开进行编辑。可以同时编辑多个文件，通过点击窗口右上角的“拆分编辑器”按钮即可创建新的编辑器窗格。Visual Studio Code 编辑器功能强大，对 C# 文件和 Razor 视图提供了良好的 IntelliSense 支持，并能辅助完成 NuGet 和 Bower 包名称及版本的补全。

除了项目文件夹的内容外，资源管理器窗格还会显示当前正在编辑的文件，这有助于你专注于正在处理的文件子集，在处理大型项目中的相关文件子集时，这是一个非常有用的功能。

## 向项目添加 NuGet 包

第一步是添加包含 MVC 应用程序所需的 .NET 程序集的 NuGet 包。使用 Visual Studio Code 的资源管理器窗格，点击 `project.json` 文件，然后使用代码编辑器对清单 13-1 中所示的 `dependencies` 和 `tools` 部分进行修改。Visual Studio Code 会为包名称和版本提供建议。

```
...
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.Extensions.Configuration.EnvironmentVariables": "1.0.0",
    "Microsoft.Extensions.Configuration.FileExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.Extensions.Configuration.CommandLine": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0"
  },
  "tools": {
    "Microsoft.DotNet.Watcher.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
  },
  ...
```

清单 13-1. 向 `project.json` 文件添加 NuGet 包

`dependencies` 部分中的包添加了对 MVC 和提供静态内容（如 JavaScript 和 CSS 文件）的支持。`tools` 部分中的包则为 Visual Studio Code 启用了迭代开发功能，我将在“生成和运行项目”部分进行设置。

保存对 `project.json` 文件的更改，然后在 `PartyInvites` 文件夹中使用命令提示符/终端运行以下命令：

```
dotnet restore
```

此命令会处理 `project.json` 文件并下载其中指定的 NuGet 包。（Visual Studio Code 有时会检测到有待下载的包，并主动为你运行此命令，但在撰写本文时，此功能并不可靠，并非所有更改都能被检测到。显式运行此命令可确保应用程序能够编译。在运行 `restore` 命令之前，你可能需要在 Visual Studio Code 中关闭 `project.json` 文件。）

## 向项目添加客户端包

在 Visual Studio Code 项目中，Bower 用于管理客户端包，这与在 Visual Studio 2015 中的用法相同，尽管需要额外进行一些操作。

第一步是添加一个名为 `.bowerrc` 的文件，该文件用于告知 Bower 将其包安装到何处。将鼠标指针移到资源管理器页面中的 `PARTYINVITES` 项上，然后点击“新建文件”图标，如图 13-7 所示。

![A338050_6_En_13_Fig7_HTML.jpg](img/A338050_6_En_13_Fig7_HTML.jpg)

**图 13-7.** 创建新文件

将文件名设置为 `.bowerrc`（注意文件名中有两个 `r`），并添加清单 13-2 中所示的内容。

```
{
  "directory": "wwwroot/lib"
}
```

清单 13-2. `.bowerrc` 文件的内容

接下来，创建一个名为 `bower.json` 的文件，并添加清单 13-3 所示的内容。

```
{
  "name": "PartyInvites",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6",
    "jquery": "2.2.3",
    "jquery-validation": "1.15.0",
    "jquery-validation-unobtrusive": "3.2.6"
  }
}
```

清单 13-3. `.bower.json` 文件的内容

在向`project.json`文件或`bower.json`文件添加包时，Visual Studio Code 会提供 IntelliSense 支持，从而更轻松地选择所需的包并指定要使用的版本。

在`PartyInvites`文件夹中使用命令提示符/终端运行以下命令，该命令使用 Bower 工具下载并安装`bower.json`文件中指定的客户端包：

```
bower install
```

## 配置应用程序

项目初始化过程创建了一个空项目，不支持 MVC。清单 13-4 显示了对`Startup.cs`文件的更改，以使用最基本的配置设置 MVC。该清单中的语句应用了清单 13-1 中添加到项目的包，并在第 14 章中进行了描述。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace PartyInvites {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app,
            IHostingEnvironment env, ILoggerFactory loggerFactory) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 13-4. 在 Startup.cs 文件中添加对 MVC 的支持

## 构建并运行项目

要构建并运行项目，请使用命令提示符或终端导航到`PartyInvites`目录，然后运行以下命令：

```
dotnet watch run
```

Visual Studio Code 将编译项目中的代码，并使用第 14 章中描述的 Kestrel 应用服务器运行应用程序，等待端口 5000 上的 HTTP 请求。对 C# 文件的任何更改都将触发自动重新编译。（如果希望运行项目并忽略任何更改，请使用`dotnet run`命令。）

Visual Studio Code 不提供 Browser Link 的替代方案，也不会自动打开浏览器窗口。要测试应用程序，请启动一个新浏览器并导航到`http://localhost:5000`。您将看到如图 13-8 所示的响应。显示 404 错误是因为项目中目前没有控制器来处理请求。

![A338050_6_En_13_Fig8_HTML.jpg](img/A338050_6_En_13_Fig8_HTML.jpg)

图 13-8. 测试示例应用程序

## 重新创建 PartyInvites 应用程序

所有准备工作都已完成，这意味着我可以将重点转移到创建 MVC 应用程序上。我将从第 2 章重新创建简单的 PartyInvites 应用程序，但会进行一些更改和补充，以突出与 Visual Studio Code 的配合使用。

### 创建模型和存储库

首先，将鼠标指针移到资源管理器窗格中的`PARTYINVITES`项上，然后单击“新建文件夹”按钮，如图 13-9 所示。将文件夹名称设置为`Models`。

![A338050_6_En_13_Fig9_HTML.jpg](img/A338050_6_En_13_Fig9_HTML.jpg)

图 13-9. 创建新文件夹

右键单击资源管理器窗格中的`Models`文件夹，从弹出菜单中选择“新建文件”，将文件名设置为`GuestResponse.cs`，并添加清单 13-5 中所示的 C# 代码。

### 使用 Visual Studio Code 编辑器

Visual Studio Code（以及本章前面安装的 C# 扩展）为 C# 和 Razor 文件以及常见的 Web 格式（如 JavaScript、CSS 和纯 HTML 文件）提供了完整的编辑体验。在许多方面，在 Visual Studio Code 中编写 MVC 应用程序与 Visual Studio 2015 编辑器有很多共同之处：具有 IntelliSense 支持、颜色编码和错误高亮显示（并附带修复建议）。

Visual Studio Code 的主要不足是缺乏自定义功能，尤其是在格式化代码方面。在我撰写本文时，其他语言已有可用的配置选项，但 C# 扩展不允许自定义，如果您偏好的编码风格不是其默认支持的风格，这可能会使工作变得有些困难。但总体而言，该编辑器响应迅速且易于使用，在 OS X/macOS 或 Linux 上编写 MVC 应用程序并不会让人感觉是二等体验。

```csharp
using System.ComponentModel.DataAnnotations;

namespace PartyInvites.Models {
    public class GuestResponse {
        public int id {get; set; }

        [Required(ErrorMessage = "请输入您的姓名")]
        public string Name { get; set; }

        [Required(ErrorMessage = "请输入您的电子邮件地址")]
        [RegularExpression(".+\\@.+\\..+",
            ErrorMessage = "请输入有效的电子邮件地址")]
        public string Email { get; set; }

        [Required(ErrorMessage = "请输入您的电话号码")]
        public string Phone { get; set; }

        [Required(ErrorMessage = "请指定您是否参加")]
        public bool? WillAttend { get; set; }
    }
}
```

清单 13-5. Models 文件夹中 GuestResponse.cs 文件的内容

接下来，向`Models`文件夹添加一个名为`IRepository.cs`的文件，并使用它来定义清单 13-6 中所示的接口。本章中的应用程序与第 2 章中的应用程序之间最重要的区别在于，我将把模型数据存储在持久化数据库中。`IRepository`接口描述了应用程序将如何访问模型数据，而无需指定其实现。

```csharp
using System.Collections.Generic;

namespace PartyInvites.Models {
    public interface IRepository {
        IEnumerable<GuestResponse> Responses {get; }
        void AddResponse(GuestResponse response);
    }
}
```

清单 13-6. Models 文件夹中 IRepository.cs 文件的内容

向`Models`文件夹添加一个名为`ApplicationDbContext.cs`的文件，并使用它来定义清单 13-7 中所示的数据库上下文类。

```csharp
using Microsoft.EntityFrameworkCore;

namespace PartyInvites.Models {
    public class ApplicationDbContext : DbContext {
        public ApplicationDbContext() {}

        protected override void OnConfiguring(DbContextOptionsBuilder builder) {
            builder.UseSqlite("Filename=./PartyInvites.db");
        }

        public DbSet<GuestResponse> Invites {get; set;}
    }
}
```

清单 13-7. Models 文件夹中 ApplicationDbContext.cs 文件的内容

SQLite 将其数据存储在一个文件中，该文件由上下文类指定。对于示例应用程序，数据将存储在一个名为 `PartyInvites.db` 的文件中，该文件在 `OnConfiguring` 方法中定义。

为了完成存储和访问模型数据所需的类集，需要一个使用数据库上下文类的 `IRepository` 接口实现。向 `Models` 文件夹添加一个名为 `EFRepository.cs` 的新文件，并添加清单 13-8 中所示的代码。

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

清单 13-8. `Models` 文件夹中 `EFRepository.cs` 文件的内容

# `EFRepository` 类

`EFRepository` 类遵循了我在第 8 章中用于设置 SportsStore 数据库的类似模式。在清单 13-9 中，我在 `Startup` 类的 `ConfigureServices` 方法中添加了一个配置语句，告诉 ASP.NET 在依赖注入功能（在第 18 章中描述）要求 `IRepository` 接口的实现时创建 `EFRepository` 类。

```csharp
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.Extensions.Logging;

using PartyInvites.Models;

namespace PartyInvites {

    public class Startup {

        public void ConfigureServices(IServiceCollection services) {

            services.AddTransient<IRepository, EFRepository>();

            services.AddMvc();

        }

        public void Configure(IApplicationBuilder app,

                IHostingEnvironment env, ILoggerFactory loggerFactory) {

            app.UseStatusCodePages();

            app.UseDeveloperExceptionPage();

            app.UseStaticFiles();

            app.UseMvcWithDefaultRoute();

        }

    }

}
```

清单 13-9. 在 `Startup.cs` 文件中配置 Repository

# 创建数据库

在本书的其余部分，每当需要演示需要数据持久化的功能时，我都会使用 LocalDB 功能，它是 Microsoft SQL Server 的简化版本。但 LocalDB 功能仅在 Windows 上可用，这意味着在其他平台上创建 ASP.NET Core MVC 应用程序时需要替代方案。LocalDB 的最佳替代方案是 SQLite，它是一个跨平台的零配置数据库，可以嵌入到应用程序中，并且 Microsoft 已在 Entity Framework Core 中提供了对它的支持。在接下来的章节中，我将逐步介绍将 SQLite 添加到项目并将其用作派对回复数据存储的过程。

## 使用 SQLite 进行开发

LocalDB 如此有用的原因之一是它允许使用 SQL Server 数据库引擎进行开发，这使得过渡到生产 SQL Server 环境变得简单且基本无风险。SQLite 是一个优秀的数据库，但它不太适合大规模 Web 应用程序，这意味着在部署 MVC 应用程序时需要过渡到另一个数据库。可以使用我在第 14 章中描述的项目配置功能简化配置更改，但您需要在暂存环境中彻底测试应用程序，以发现生产数据库引入的任何差异。

如果您不确定是否在生产环境中使用 SQLite，请参阅 [SQLite 使用建议](https://www.sqlite.org/whentouse.html)。此页面很好地总结了 SQLite 的优势和不足。

需要注意的一个问题是，SQLite 不支持 Entity Framework Core 可以为其他数据库生成的完整架构更改集。在开发中使用 SQLite 时，这通常不是问题，因为您可以删除数据库文件并生成一个具有干净架构的新文件。但是，如果您考虑使用 SQLite 部署应用程序，这会使事情变得复杂。

如果您希望在开发和生产中使用相同的数据库，请查阅 [Entity Framework Core 支持的数据库列表](http://ef.readthedocs.io/en/latest/providers/index.html)。在我撰写本文时，列表很短，但 Microsoft 已宣布支持比 SQLite 更适合部署且也可以在非 Windows 平台上运行的数据库。

## 添加数据库包

在 ASP.NET Core 项目中添加任何新功能的第一步是将所需的包添加到 `project.json` 文件中，使用 Visual Studio Code 时也不例外。清单 13-10 显示了为 Entity Framework Core 及其对 SQLite 的支持而添加到 `project.json` 文件的内容。

```json
...

"dependencies": {

    "Microsoft.NETCore.App": {

        "version": "1.0.0",

        "type": "platform"

    },

    "Microsoft.AspNetCore.Diagnostics": "1.0.0",

    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",

    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",

    "Microsoft.Extensions.Logging.Console": "1.0.0",

    "Microsoft.Extensions.Configuration.EnvironmentVariables": "1.0.0",

    "Microsoft.Extensions.Configuration.FileExtensions": "1.0.0",

    "Microsoft.Extensions.Configuration.Json": "1.0.0",

    "Microsoft.Extensions.Configuration.CommandLine": "1.0.0",

    "Microsoft.AspNetCore.Mvc": "1.0.0",

    "Microsoft.AspNetCore.StaticFiles": "1.0.0",

    "Microsoft.EntityFrameworkCore.Sqlite": "1.0.0",

    "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final"

},

"tools": {

    "Microsoft.DotNet.Watcher.Tools": "1.0.0-preview2-final",

    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",

    "Microsoft.EntityFrameworkCore.Tools": {
```

## 创建和应用数据库迁移

创建数据库的过程与 Visual Studio 2015 使用的命令类似，但使用`dotnet`工具执行。要创建初始数据库迁移，请在`PartyInvites`文件夹中运行以下命令：

```
dotnet ef migrations add Initial
```

Entity Framework Core 将创建一个名为`Migrations`的文件夹，其中包含用于设置数据库架构的 C# 类。要应用数据库迁移，请在`PartyInvites`文件夹中运行以下命令，该命令将在`bin/Debug/netcoreapp1.0`文件夹中创建数据库：

```
dotnet ef database update
```

Visual Studio Code 不支持检查 SQLite 数据库，但您可以在[`http://sqlitebrowser.org`](http://sqlitebrowser.org)上找到适用于 Windows、OS X/macOS 和 Linux 的优秀开源工具。

### 创建控制器和视图

在本节中，我将控制器和视图添加到应用程序中。我首先创建了一个`Controllers`文件夹，并向其中添加了一个名为`HomeController.cs`的文件，用于创建清单 13-11 中所示的控制器。

**提示**

在 Visual Studio Code 中创建文件夹可能很困难，因为单击资源管理器窗格中的`PARTYINVITES`项会隐藏文件夹内容，而不是选择根文件夹。单击根文件夹中的某个文件（例如`project.json`），然后将鼠标指针移到`PARTYINVITES`项上以选择“新建文件夹”按钮。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using PartyInvites.Models;
using System.Linq;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            this.repository = repo;
        }

        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View("MyView");
        }

        public ViewResult RsvpForm() {
            return View();
        }

        public ViewResult ListResponses() {
            return View(repository.Responses.Where(r => r.WillAttend == true));
        }
    }
}
```

*清单 13-11. Controllers 文件夹中 HomeController.cs 文件的内容*

为了设置内置的标签助手，我创建了一个`Views`文件夹，并添加了一个名为`_ViewImports.cshtml`的文件，其中包含清单 13-12 中所示的表达式。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

*清单 13-12. Views 文件夹中 _ViewImports.cshtml 文件的内容*

接下来，我创建了一个`Views/Home`文件夹，并添加了一个名为`MyView.cshtml`的文件，该文件是清单 13-11 中`Index`操作方法选择的视图。我添加了清单 13-13 中所示的标记。

```
@{
    Layout = null;
}
Index
We're going to have an exciting party!
And you are invited
RSVP Now
```

*清单 13-13. Views/Home 文件夹中 MyView.cshtml 文件的内容*

我向`Views/Home`文件夹添加了一个名为`RsvpForm.cshtml`的文件，并添加了清单 13-14 中所示的内容。此视图提供了受邀者填写以接受或拒绝派对邀请的 HTML 表单。

```
@model PartyInvites.Models.GuestResponse
@{
    Layout = null;
}
RsvpForm
RSVP
Your name:
Your email:
Your phone:
Will you attend?
Choose an option
Yes, I'll be there
No, I can't come
Submit RSVP
```

*清单 13-14. Views/Home 文件夹中 RsvpForm.cshtml 文件的内容*

下一个视图文件名为`Thanks.cshtml`，也创建在`Views/Home`文件夹中，其内容如清单 13-15 所示，当访客提交回复后显示。

```
@model PartyInvites.Models.GuestResponse
@{
    Layout = null;
}
Thanks
Thank you, @Model.Name!
@if (Model.WillAttend == true) {
    @:It's great that you're coming. The drinks are already in the fridge!
} else {
    @:Sorry to hear that you can't make it, but thanks for letting us know.
}
Click here
to see who is coming.
```

*清单 13-15. Views/Home 文件夹中 Thanks.cshtml 文件的内容*

最后一个视图名为`ListResponses.cshtml`，与本示例中的其他视图一样，被添加到`Views/Home`文件夹。此视图使用清单 13-16 中所示的标记显示访客回复列表。

```
@model IEnumerable<PartyInvites.Models.GuestResponse>
@{
    Layout = null;
}
Responses
Here is the list of people attending the party
NameEmailPhone
@foreach (PartyInvites.Models.GuestResponse r in Model) {
    @r.Name@r.Email@r.Phone
}
```

*清单 13-16. Views/Home 文件夹中 ListResponses.cshtml 文件的内容*

本章早些时候启动的`dotnet watch`命令确保每次编辑 C#类时应用程序都已编译，您可以通过导航到`http://localhost:5000`查看完成的应用程序，如图 13-10 所示。

![A338050_6_En_13_Fig10_HTML.jpg](img/A338050_6_En_13_Fig10_HTML.jpg)

Figure 13-10. Running the completed application

## 在 Visual Studio Code 中进行单元测试

Visual Studio Code 不支持独立的单元测试项目，这意味着单元测试必须与 MVC 应用程序类混合在一起，并使用与设置 ASP.NET 包和工具相同的`project.json`文件进行配置。在接下来的部分中，我将 xUnit 测试包添加到应用程序中，创建一个简单的单元测试，并向您展示如何运行它。

## 配置应用程序

第一步是将包添加到`project.json`文件，并提供正在使用的测试包的详细信息，如清单 13-17 所示。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.Extensions.Configuration.EnvironmentVariables": "1.0.0",
    "Microsoft.Extensions.Configuration.FileExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.Extensions.Configuration.CommandLine": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.EntityFrameworkCore.Sqlite": "1.0.0",
    "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final" ,
    "xunit": "2.1.0",
    "dotnet-test-xunit": "2.2.0-preview2-build1029"
  },
  "testRunner": "xunit",
  "tools": {
    "Microsoft.DotNet.Watcher.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.EntityFrameworkCore.Tools": {
      "version": "1.0.0-preview2-final",
      "imports": [ "portable-net45+win8+dnxcore50", "portable-net45+win8" ]
    }
  },
  // ...为简洁起见，省略了其他部分...
}
```

Listing 13-17. Configuring Unit Testing in the project.json File

在`PartyInvites`目录中运行以下命令以安装测试包：

```
dotnet restore
```

### 创建单元测试

单元测试的创建如第 7 章所述，但测试类必须是应用程序项目的一部分。我创建了一个名为`Tests`的文件夹，并添加了一个名为`HomeControllerTests.cs`的类，其内容如清单 13-18 所示。

```csharp
using System;
using System.Collections.Generic;
using PartyInvites.Controllers;
using PartyInvites.Models;
using Xunit;
using Microsoft.AspNetCore.Mvc;
using System.Linq;

namespace PartyInvites.Tests {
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

Listing 13-18. The Contents of the HomeControllerTests.cs File in the Tests Folder

这是一个标准的 xUnit 测试，它检查`Home`控制器中的`ListResponses`操作，并正确过滤掉存储库中`WillAttend`属性为`false`的`GuestResponse`对象。

### 运行测试

Visual Studio Code 编辑器会检测测试并添加一个内联链接来运行它们，如图 13-11 所示。点击`run test`将打开一个输出窗口并显示结果。（在撰写本文时，调试测试链接不起作用，并且在某些情况下，您可能根本看不到任何输出。）

![A338050_6_En_13_Fig11_HTML.jpg](img/A338050_6_En_13_Fig11_HTML.jpg)

Figure 13-11. Running a test within the code editor

更可靠的方法是运行项目中的所有测试。在项目文件夹中执行以下命令：

```
dotnet test
```

项目中的所有测试都将运行并显示结果，产生如下输出：

```
xUnit.net .NET CLI test runner (64-bit .NET Core win10-x64)
Discovering: PartyInvites
Discovered:  PartyInvites
Starting:    PartyInvites
Finished:    PartyInvites
=== TEST EXECUTION SUMMARY ===
PartyInvites  Total: 1, Errors: 0, Failed: 0, Skipped: 0, Time: 0.196s
SUMMARY: Total: 1 targets, Passed: 1, Failed: 0.
```

您还可以使用以下命令，在每次 C#类更改时运行项目中的所有单元测试：

```
dotnet watch test
```

此命令不能与 `dotnet watch run` 命令同时使用，因为这两个命令都会在发生更改时编译项目，并尝试创建相同的输出文件。

## 摘要

在本章中，我简要介绍了如何使用 Visual Studio Code，这是一个轻量级开发工具，支持在 Windows、OS X/macOS 和 Linux 上进行 ASP.NET Core MVC 开发。Visual Studio Code 目前还不能完全替代完整的 Visual Studio 产品，但它提供了创建 MVC 应用程序所需的核心功能，并且微软正在通过每月发布来增强它。

本书这一部分到此结束。在第二部分中，我将开始深入探讨细节，并向你展示我用来创建应用程序的功能是如何深入工作的。

## 第二部分

### ASP.NET Core MVC 详解

到目前为止，你已经了解了 ASP.NET Core MVC 存在的原因，并对其架构和底层设计目标有了理解。通过构建一个真实的电子商务应用程序，你已经对它进行了充分且长期的测试。现在是时候打开引擎盖，揭示框架机制的完整细节了。

在本书的第二部分，我将深入探讨细节。我首先探索 ASP.NET Core MVC 应用程序的结构以及请求的处理方式。然后，我将重点关注各个功能，例如路由、控制器和操作、MVC 视图和标签助手系统，以及 MVC 与领域模型的工作方式。

## 14. 配置应用程序

配置这个话题可能看起来没什么意思，但它揭示了很多关于 MVC 应用程序如何工作以及 HTTP 请求如何处理的信息。请抵制跳过本章的诱惑，花时间理解配置系统如何塑造 MVC Web 应用程序。这值得你花时间，并将为你理解后续章节打下坚实的基础。

如果你使用过早期版本的 ASP.NET，那么 ASP.NET Core 最显著的变化之一就是应用程序的配置方式。一整套文件——`Global.asax`、`FilterConfig.cs` 和 `RouteConfig.cs`——已经消失，取而代之的是名为 `Startup` 和 `Program` 的类以及一组 JSON 文件。在本章中，我将解释如何使用这些来配置 MVC 应用程序，并展示 MVC 如何构建在 ASP.NET Core 平台提供的功能之上。表 14-1 将配置应用程序置于上下文中。

**表 14-1.** 将配置置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | `Program` 和 `Startup` 类以及 JSON 文件用于配置应用程序的工作方式及其依赖的包。 |
| 它有什么用？ | 配置系统允许应用程序适应其环境并管理其包依赖关系。 |
| 如何使用？ | 最重要的组件是 `Startup` 类，它用于创建服务（即在应用程序中提供通用功能的对象）和中间件组件（用于处理 HTTP 请求）。 |
| 是否有任何陷阱或限制？ | 在复杂的应用程序中，配置可能变得难以管理。请参阅“处理复杂配置”部分，了解旨在解决此问题的 ASP.NET 功能。 |
| 是否有替代方案？ | 没有。配置系统是 ASP.NET 不可或缺的一部分，也是设置 MVC 应用程序的方式。 |
| 自 MVC 5 以来是否有变化？ | 自 MVC 5 以来，配置系统已完全改变，采用了一种全新的方法，旨在使应用程序能够在传统的 IIS 平台之外运行。 |

> **注意：** 微软已宣布将在未来版本中更改 ASP.NET Core 应用程序的配置方式，改变 `project.json` 文件的角色并引入 XML 配置文件。有关新工具发布时的更新，请参阅 Apress.com 上本书的页面。

表 14-2 总结了本章内容。

**表 14-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 向应用程序添加功能 | 将 NuGet 包添加到 `project.json` 文件的依赖项和工具部分 | 1–6 |
| 管理 ASP.NET 应用程序的初始化 | 使用 `Program` 类 | |
| 配置应用程序 | 使用 `Startup` 类的 `ConfigureServices` 和 `Configure` 方法 | 8, 9 |
| 创建通用功能 | 使用 `ConfigureServices` 方法创建服务 | 10–12 |
| 生成内容响应 | 创建生成内容的中间件 | 13–15 |
| 阻止请求遍历请求管道 | 创建短路中间件 | 16–17 |
| 在其他中间件组件处理请求之前编辑请求 | 创建请求编辑中间件 | 18–20 |
| 编辑已被其他中间件组件处理的响应 | 创建响应编辑中间件 | 21, 22 |
| 设置 MVC 功能 | 使用 `UseMvc` 或 `UseMvcWithDefaultRoute` 方法 | |
| 为不同环境更改应用程序配置 | 使用托管环境服务 | |
| 记录应用程序数据 | 使用日志记录中间件 | 25–27 |
| 处理应用程序错误 | 使用开发或生产错误处理中间件 | 28, 29 |
| 在开发期间管理多个浏览器 | 使用浏览器链接 | |
| 启用图像、JavaScript 和 CSS 文件 | 启用静态内容中间件 | |
| 将配置数据与 C# 代码分离 | 创建外部配置源，例如 JSON 文件 | 32–37 |
| 配置 MVC 服务 | 使用选项功能 | |
| 配置复杂应用程序 | 使用多个外部文件或类 | 39–43 |

## 准备示例项目

对于本章，我使用空模板创建了一个名为 `ConfiguringApps` 的新项目。我将在本章后面配置该应用程序，但需要先做一些基础工作，为我将要进行的更改做准备。

我将在本章中使用 Bootstrap 来设置 HTML 内容的样式，因此我使用 Bower 配置文件项模板创建了 `bower.json` 文件，并添加了清单 14-1 中所示的包。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6"
  }
}
```

**清单 14-1.** 在 `bower.json` 文件中添加 Bootstrap

接下来，我创建了 `Controllers` 文件夹并添加了一个名为 `HomeController.cs` 的类文件，我用它来定义清单 14-2 中所示的控制器。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;

namespace ConfiguringApps.Controllers {
    public class HomeController : Controller {
        public ViewResult Index()
            => View(new Dictionary<string, string> {
                ["Message"] = "This is the Index action"
            });
    }
}
```

**清单 14-2.** `Controllers` 文件夹中 `HomeController.cs` 文件的内容

我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的视图文件，其内容如清单 14-3 所示。

```html
@model Dictionary<string, string>
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Result</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body>
    <table class="table table-bordered table-striped">
        @foreach (var kvp in Model) {
            <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
        }
    </table>
</body>
</html>
```

**清单 14-3.** `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

视图中的 `link` 元素依赖于内置的标签助手来选择 Bootstrap CSS 文件。为了启用内置的标签助手，我使用 MVC 视图导入页面项模板在 `Views` 文件夹中创建了 `_ViewImports.cshtml` 文件，并添加了清单 14-4 中所示的表达式。

```cshtml
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 14-4.** `_ViewImports.cshtml` 文件的内容

Views 文件夹中 `_ViewImports.cshtml` 文件的内容

**注意**

目前应用程序无法构建或运行，因为控制器和视图依赖于项目中尚未存在的功能。我将在后续章节中介绍如何配置 ASP.NET Core MVC 应用程序时解决这些问题。

## 理解 JSON 配置文件

在 ASP.NET Core 开发中，JavaScript 对象表示法（JSON）格式扮演着两种不同的角色。第一种是作为 MVC 应用程序与其客户端之间的首选数据交换格式。在第 20 章中，我将解释如何创建向客户端返回 JSON 数据而非 HTML 的控制器，这允许异步 HTTP 请求仅检索客户端所需的数据，通常称为 Ajax 请求，尽管 JSON 已基本取代了 Ajax 中 X 所代表的 XML 格式。

在本章中，我关注的是 JSON 扮演的另一个角色，即作为配置文件的格式。表 14-3 描述了可以添加到 ASP.NET Core MVC 应用程序中的不同 JSON 配置文件。

**表 14-3.** ASP.NET Core MVC 项目中的 JSON 配置文件

| 名称 | 描述 |
| --- | --- |
| `global.json` | 该文件位于解决方案项文件夹中，负责告诉 Visual Studio 在解决方案中何处查找项目，以及应使用哪个版本的 .NET 执行环境来运行应用程序。详见`“配置解决方案”`一节。 |
| `launchSettings.json` | 该文件通过展开 MVC 应用程序项目中的 Properties 项显示，用于指定应用程序的启动方式。 |
| `appsettings.json` | 该文件用于定义应用程序特定的设置，如本章后面`“使用配置数据”`一节所述。 |
| `bower.json` | 该文件由 Bower 用于列出安装到项目中的客户端包，如第 6 章所述。 |
| `bundleconfig.json` | 该文件用于打包和压缩 JavaScript 及 CSS 文件，如第 6 章所述。 |
| `project.json` | 该文件用于指定安装到应用程序中的 NuGet 包，如第 6 章所述。该文件也用于其他项目设置，如`“配置项目”`一节所述。 |
| `project.lock.json` | 该文件通过展开解决方案资源管理器中的 `project.json` 项显示，包含项目中安装的包之间的详细依赖关系。它是自动生成的，不应手动编辑。 |

**提示**

JSON 是一种用于描述序列化对象的格式，不支持任何程序逻辑。相比之下，扩展名为 `.js` 的文件包含可执行的 JavaScript 代码。JSON 文件不能包含 JavaScript 代码，但 JavaScript 文件可以包含 JSON 数据（因为 JSON 基于 JavaScript 字面量对象的定义方式）。

## 配置解决方案

`global.json` 文件用于配置整个解决方案。以下是 Visual Studio 为 ASP.NET Core 项目默认添加的内容：

```json
{
  "projects": [ "src", "test" ],
  "sdk": {
    "version": "1.0.0-preview2-003121"
  }
}
```

`projects` 设置指定了包含项目或源代码的文件夹集合。惯例是将解决方案中可部署的部分（例如 MVC 应用程序）放在 `src` 文件夹中，而测试项目则放在 `test` 文件夹中。这只是一个惯例，你可以使用 `global.json` 文件列出任意你喜欢的文件夹集合，并将其用于任何适合你的目的。`sdk` 设置告诉 Visual Studio 将使用哪个版本的 .NET 来运行项目。此设置指定的版本用于解决方案中的所有项目。

### JSON：引号和逗号

如果你不熟悉 JSON，那么值得花些时间阅读 [`www.json.org`](http://www.json.org) 上的规范。这种格式使用起来很简单，并且在大多数平台上都有良好的 JSON 数据生成和解析支持，包括在 MVC 应用程序内部（参见第 20 章和第 21 章的示例）以及使用简单 JavaScript API 的客户端。事实上，大多数 MVC 开发者根本不会直接处理 JSON，只有在配置文件中才需要手动编写 JSON。

有两个新手开发者常犯的 JSON 陷阱，虽然你仍应花时间阅读规范，但了解最常见的问题能让你在 Visual Studio 或 ASP.NET Core 无法解析你的 JSON 文件时有个着手点。以下是对 `global.json` 文件默认内容的补充，其中包含了这两个最常见的问题（这仅用于演示目的，因为如果你实际向 `global.json` 文件添加新条目，Visual Studio 会报错）：

```json
{
  "projects": [ "src", "test" ],
  "sdk": {
    "version": "1.0.0-preview2-003121"
  }
  mysetting : [ fast, slow ]
}
```

首先，JSON 中几乎所有内容都需要加引号。很容易忘记你正在编写 C# 代码，并期望属性名称和值不加引号也能被接受。在 JSON 中，除了布尔值和数字之外，其他所有内容都必须加引号，如下所示：

```json
{
  "projects": [ "src", "test" ],
  "sdk": {
    "version": "1.0.0-preview2-003121"
  }
  "mysetting" : [ "fast", "slow"]
}
```

其次，当你向 JSON 对象描述中添加新属性时，必须记得在前一个花括号字符后添加逗号，如下所示：

```json
{
  "projects": [ "src", "test" ],
  "sdk": {
    "version": "1.0.0-preview2-003121"
  },
  "mysetting" : [ "fast", "slow"]
}
```

即使高亮显示，也很难看出区别——这就是为什么这是一个如此常见的错误——但我在关闭 `sdk` 部分的 `}` 字符后添加了一个逗号。不过要小心，因为后面没有内容的尾随逗号也是非法的。如果你的 JSON 更改导致问题，可以首先检查这两个错误。

## 配置项目

`project.json` 文件用于配置解决方案中的单个项目。以下是使用 `Empty` 模板创建的 MVC 应用程序的 `project.json` 文件的默认内容：

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0"
  },
  "tools": {
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": { "emitEntryPoint": true, "preserveCompilationContext": true },
  "runtimeOptions": {
    "configProperties": {
      "System.GC.Server": true
    }
  },
  "publishOptions": {
    "include": ["wwwroot", "web.config"]
  },
  "scripts": {
    "postpublish": [ "dotnet publish-iis --publish-folder %publish:OutputPath% --framework %publish:FullTargetFramework%" ]
  }
}
```

表 14-4 描述了 `project.json` 文件中的各个配置节。`project.json` 文件中最重要的两个部分是 `dependencies` 和 `tools`，我将在后续章节中对它们进行配置。

表 14-4. `project.json` 配置节

| 名称 | 描述 |
| --- | --- |
| `dependencies` | 此节指定项目所依赖的 NuGet 包，详见“向 `project.json` 文件添加依赖项”一节。 |
| `tools` | 此节设置用作开发工具的包，详见“在 `project.json` 文件中注册开发工具”一节。 |
| `frameworks` | 此节指定项目所针对的 .NET 框架及其所需的依赖项。 |
| `buildOptions` | 此节用于配置项目的构建方式。 |
| `runtimeOptions` | 此节用于配置应用程序的运行方式。 |
| `publishOptions` | 此节用于配置项目的发布方式。 |
| `scripts` | 此节指定在构建生命周期关键节点（例如应用程序部署前）运行的命令。 |

## 向 `project.json` 文件添加依赖项

`dependencies` 节是您最常编辑的部分，因为您需要添加提供项目所需功能的包。在清单 14-5 中，我添加了一组提供 MVC 开发核心功能的包。

```
"dependencies": {
    "Microsoft.NETCore.App": {
        "version": "1.0.0",
        "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.VisualStudio.Web.BrowserLink.Loader": "14.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
        "version": "1.0.0-preview2-final",
        "type": "build"
    }
},
```

清单 14-5. 向 `project.json` 文件添加有用的 MVC 包

对于大多数包，您可以使用简单的语法，像这样列出包名和所需版本：

```
"Microsoft.AspNetCore.Mvc": "1.0.0",
```

扩展语法允许您指定依赖项的类型，这将影响其使用方式。`project.json` 文件中有两个扩展语法的示例，包括这个：

```
"Microsoft.NETCore.App": {
    "version": "1.0.0",
    "type": "platform"
},
```

`version` 属性指定包的发行版本，与简单语法相同。`type` 属性提供关于包角色的附加信息。可以指定三种不同的值，如表 14-5 所述。

表 14-5. 扩展 `project.json` 依赖项语法中的类型值

| 名称 | 描述 |
| --- | --- |
| `default` | 此值指定常规的开发依赖项，即应用程序依赖包中的程序集来执行其工作。这是简单语法中使用的值。 |
| `platform` | 此值指定包提供平台级别的功能。必须为 `Microsoft.NETCore.App` 包指定此值。 |
| `build` | 此值指定包中的程序集用于构建过程，不提供应用程序在运行时所需的功能。这是 Visual Studio 脚手架使用的值，我在第 8 章中解释了如何配置它。 |

## 在 `project.json` 文件中注册开发工具

您添加到 `dependencies` 节中的某些包将提供开发期间使用的工具，并且必须在 `project.json` 文件的 `tools` 节中注册才能工作。在清单 14-6 中，我在 `tools` 节中添加了一个新条目，用于注册 `Microsoft.AspNetCore.Razor.Tools` 包提供的功能，该功能为 Visual Studio 编辑器中的 Razor 视图文件添加了对内置标记帮助程序的 IntelliSense 支持。

```
"tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
},
```

清单 14-6. 在 `project.json` 文件中注册工具

当您向项目添加工具时，该包通常会附带说明，描述 `project.json` 文件 `tools` 节的条目。您在项目中最常遇到的工具是清单 14-6 中显示的用于标记帮助程序的工具，以及添加用于管理数据库的 Entity Framework Core 命令的包，如第 8 章所述。

## 理解 `Program` 类

`Program` 类定义在名为 `Program.cs` 的文件中，它提供了运行应用程序的入口点，为 .NET 提供了一个可执行的 `Main` 方法，用于配置托管环境并选择配置应用程序的类。清单 14-7 显示了 Visual Studio 添加到项目中的默认 `Program` 类。

对于大多数项目，您不需要更改 `Program` 类，除非您要部署到不常见或高度定制的托管环境中。我在“处理复杂配置”一节中演示了这样一种更改，但对于部署到 IIS 或 Azure 等标准平台的大多数项目，可以使用默认类。

```
using System.IO;
using Microsoft.AspNetCore.Hosting;

namespace ConfiguringApps {
    public class Program {
        public static void Main(string[] args) {
            var host = new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                .UseIISIntegration()
                .UseStartup()
                .Build();

            host.Run();
        }
    }
}
```

清单 14-7. `Program.cs` 文件的默认内容

`Main` 方法中的第一条语句通过创建 `WebHostBuilder` 对象，然后在其上调用一系列配置方法来设置托管环境，如表 14-6 所述。

表 14-6. `Program` 类中的配置方法

| 名称 | 描述 |
| --- | --- |
| `UseKestrel` | 此方法配置 Kestrel Web 服务器，详见“直接使用 Kestrel”边栏。 |
| `UseContentRoot` | 此方法配置应用程序的根目录，用于加载配置文件以及提供静态内容（如图像、JavaScript 和 CSS）。 |
| `UseIISIntegration` | 此方法启用与 IIS 和 IIS Express 的集成。 |
| `UseStartup` | 此方法指定将用于配置 ASP.NET 的类，详见“理解 Startup 类”一节。 |
| `Build` | 此方法组合所有其他方法提供的配置设置，并准备使用它们。 |

配置准备就绪后，`Main` 方法中的第二个表达式通过调用 `Run` 方法启动应用程序。此时，托管平台能够接收 HTTP 请求并将其转发给应用程序进行处理。

### 直接使用 Kestrel

当您向 `project.json` 添加包时，您会注意到 `dependencies` 节中的默认条目之一（即使是从 `Empty` 模板创建的项目）是用于 Kestrel 的。

```
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
```

# Kestrel 是一款专为运行 ASP.NET Core 应用程序而设计的新型跨平台 Web 服务器。当你使用 IIS Express（即 Visual Studio 在开发期间提供的服务器）或完整版 IIS（传统上一直是 .NET 应用程序的 Web 平台）运行 ASP.NET Core 应用程序时，系统会自动使用它。

你也可以根据需要直接运行 Kestrel，这意味着你可以在任何受支持的平台上运行 ASP.NET Core MVC 应用程序，从而摆脱 IIS 仅限 Windows 的限制。使用 Kestrel 运行应用程序有两种方式。第一种是点击 Visual Studio 工具栏上 IIS Express 按钮右侧的箭头，然后选择与项目名称匹配的条目。这将打开一个新的命令提示符窗口，并使用 Kestrel 运行应用程序。

你也可以通过自行打开命令提示符，导航到包含应用程序配置文件的文件夹（即包含 `project.json` 文件的文件夹），然后运行以下命令来实现相同的效果：

```
dotnet run
```

默认情况下，Kestrel 服务器会在端口 5000 上开始监听 HTTP 请求。

## 理解 Startup 类

ASP.NET Core 使用一个名为 `Startup` 的 C# 类来配置应用程序功能。这个配置类定义在 `Startup.cs` 文件中，Visual Studio 会将该文件添加到 Web 应用程序项目的根文件夹中。研究 `Startup` 类的工作原理，可以让我们深入了解 HTTP 请求的处理方式以及 MVC 如何集成到 ASP.NET 平台的其余部分。

> **提示**
> `Startup` 类的名称作为类型参数提供给 `Program` 类中调用的 `UseStartup` 方法，这意味着如果你愿意，可以指定一个不同的类名。

在本节中，我将从最简单的 `Startup` 类开始，并逐步添加功能以演示不同配置选项的效果，最终得到一个适用于大多数 MVC 项目的配置。作为起点，清单 14-8 展示了 Visual Studio 添加到“空”项目中的 `Startup` 类，它设置了足够的功能来让 ASP.NET 处理 HTTP 请求。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            loggerFactory.AddConsole();
            if (env.IsDevelopment()) {
                app.UseDeveloperExceptionPage();
            }
            app.Run(async (context) => {
                await context.Response.WriteAsync("Hello World!");
            });
        }
    }
}
```

清单 14-8. `Startup.cs` 文件的初始内容

`Startup` 类定义了两个方法：`ConfigureServices` 和 `Configure`，它们用于设置应用程序所需的共享功能，并告诉 ASP.NET 应如何使用这些功能。我将在后续章节中解释这些方法的工作原理。默认的 `Startup` 类仅包含足够的功能，可以用一条简单的消息来响应 HTTP 请求，你可以通过启动应用程序来查看，如图 14-1 所示。

![A338050_6_En_14_Fig1_HTML.jpg](img/A338050_6_En_14_Fig1_HTML.jpg)

图 14-1. 使用默认的 `Startup` 类启动应用程序

## 理解 Startup 类的使用方式

当应用程序启动时，ASP.NET 会创建一个新的 `Startup` 类实例，并调用其 `ConfigureServices` 方法，以便应用程序可以创建其服务。正如我在“理解 ASP.NET 服务”一节中解释的那样，服务是为应用程序其他部分提供功能的对象。这是一个模糊的描述，但这是因为服务可以用来提供几乎任何功能。

一旦服务创建完毕，ASP.NET 就会调用 `Configure` 方法。`Configure` 方法的目的是设置请求管道，这是一组组件——称为中间件——用于处理传入的 HTTP 请求并为其生成响应。我将在“理解 ASP.NET 中间件”一节中解释请求管道的工作原理，并演示如何创建中间件组件。图 14-2 展示了 ASP.NET 使用 `Startup` 类的方式。

![A338050_6_En_14_Fig2_HTML.jpg](img/A338050_6_En_14_Fig2_HTML.jpg)

图 14-2. ASP.NET 如何使用 `Startup` 类配置应用程序

一个仅对所有请求返回相同“Hello, World”消息的 `Startup` 类并不是特别有用，因此在我详细解释该类中方法的作用之前，我需要先稍微超前一点，启用 MVC，如清单 14-9 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 14-9. 在 `Startup.cs` 文件中启用 MVC

有了这些新增内容（我将在后续章节中解释），就有了足够的基础设施来使用控制器和视图处理 HTTP 请求并生成响应。如果你运行应用程序，将会看到如图 14-3 所示的输出。

![A338050_6_En_14_Fig3_HTML.jpg](img/A338050_6_En_14_Fig3_HTML.jpg)

图 14-3. 启用 MVC 的效果

请注意，内容没有样式。清单 14-9 中的最小配置没有提供任何对提供静态内容（如 CSS 样式表和 JavaScript 文件）的支持，因此由 `Index.cshtml` 视图渲染的 HTML 中的 `link` 元素会生成一个对 Bootstrap CSS 样式表的请求，而应用程序无法处理该请求，这阻止了浏览器获取所需的样式信息。我将在“添加剩余的中间件”一节中解决这个问题。

## 理解 ASP.NET 服务

ASP.NET 会调用 `Startup.ConfigureServices` 方法，以便应用程序可以设置其所需的服务。术语`服务`指的是为应用程序其他部分提供功能的任何对象。如前所述，这是一个模糊的描述，因为服务可以执行应用程序所需的任何操作。例如，我向项目添加了一个 `Infrastructure` 文件夹，并在其中添加了一个名为 `UptimeService.cs` 的类文件，用于定义清单 14-10 中所示的类。

```csharp
using System.Diagnostics;

namespace ConfiguringApps.Infrastructure {
    public class UptimeService {
        private Stopwatch timer;

        public UptimeService() {
            timer = Stopwatch.StartNew();
        }

        public long Uptime => timer.ElapsedMilliseconds;
    }
}
```

清单 14-10. `Infrastructure` 文件夹中 `UptimeService.cs` 文件的内容

当创建此类实例时，其构造函数会启动一个计时器，用于跟踪应用程序已运行的时间。这是一个很好的服务示例，因为它提供了可在应用程序其余部分使用的功能，并且受益于在应用程序启动时创建。

ASP.NET 服务通过 `Startup` 类的 `ConfigureServices` 方法进行注册，在清单 14-11 中，你可以看到我如何注册了 `UptimeService` 类。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<UptimeService>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 14-11. 在 Startup.cs 文件中注册自定义服务**

`ConfigureServices` 方法接收一个实现了 `IServiceCollection` 接口的对象作为其参数。服务是通过调用 `IServiceCollection` 上的扩展方法来注册的，这些扩展方法指定了不同的配置选项。我将在第 18 章中介绍可用于创建服务的选项，但目前我使用了 `AddSingleton` 方法，这意味着整个应用程序将共享一个 `UptimeService` 对象。

服务与一个名为依赖注入的功能密切相关，该功能允许控制器等组件轻松获取服务，我将在第 18 章中深入介绍。在 `Startup.ConfigureServices` 方法中注册的服务，可以通过创建一个接受所需服务类型参数的构造函数来访问。清单 14-12 展示了我添加到 `Home` 控制器中的构造函数，用于访问我在清单 14-11 中创建的共享 `UptimeService` 对象。我还更新了控制器的 `Index` 操作方法，使其在生成的视图数据中包含服务 `Update` 属性的值。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps.Controllers {
    public class HomeController : Controller {
        private UptimeService uptime;

        public HomeController(UptimeService up) {
            uptime = up;
        }

        public ViewResult Index()
            => View(new Dictionary<string, object> {
                ["Message"] = "This is the Index action",
                ["Uptime"] = $"{uptime.Uptime}ms"
            });
    }
}
```

**清单 14-12. 在 HomeController.cs 文件中访问服务**

当 MVC 需要一个 `Home` 控制器类的实例来处理 HTTP 请求时，它会检查 `HomeController` 的构造函数，并发现它需要一个 `UptimeService` 对象。然后，MVC 会检查已在 `Startup` 类中配置的服务集合，发现 `UptimeService` 已被配置为所有请求使用同一个 `UptimeService` 对象，并在创建 `HomeController` 时将该对象作为构造函数参数传入。

服务可以通过更复杂的方式进行注册和使用，但这个示例展示了服务背后的核心思想，并说明了在 `Startup` 类中定义服务如何允许你定义可在整个应用程序中使用的功能或数据。

如果你运行应用程序并请求默认 URL，你将看到一个包含自应用程序启动以来毫秒数的响应，该数据是从 `Startup` 类中创建的 `UptimeService` 对象获取的，如图 14-4 所示。

![A338050_6_En_14_Fig4_HTML.jpg](img/A338050_6_En_14_Fig4_HTML.jpg)

**图 14-4. 使用一个简单的服务**

每次收到对默认 URL 的请求时，MVC 都会创建一个新的 `HomeController` 对象，并将共享的 `UptimeService` 对象作为构造函数参数提供给它。这使得 `Home` 控制器能够访问应用程序的运行时间，而无需关心这些信息是如何提供或实现的。

## 理解 MVC 服务

像 MVC 这样复杂的包会使用许多服务；有些供其内部使用，有些则为开发者提供功能。包定义了扩展方法，这些方法通过一次方法调用即可设置它们所需的所有服务。对于 MVC 来说，这个方法叫做 `AddMvc`，它是我添加到 `Startup` 类中以使 MVC 正常工作的两个方法之一。

```csharp
...
public void ConfigureServices(IServiceCollection services) {
    services.AddSingleton<UptimeService>();
    services.AddMvc();
}
...
```

这个方法设置了 MVC 所需的每一项服务，而无需用一长串单个服务来填满 `ConfigureServices` 方法。

**注意**

Visual Studio 的 IntelliSense 功能会显示一长串其他扩展方法，你可以在 `ConfigureServices` 方法中对 `IServiceCollection` 对象调用这些方法。其中一些方法，如 `AddSingleton` 和 `AddScoped`，用于以不同方式注册服务。其他方法，如 `AddRouting` 或 `AddCors`，则添加 `AddMvc` 方法已经应用过的单个服务。结果是，对于大多数应用程序来说，`ConfigureServices` 方法只包含少量自定义服务、对 `AddMvc` 方法的调用，以及（可选）一些用于配置内置服务的语句，我将在“配置 MVC 服务”部分对此进行描述。

## 理解 ASP.NET 中间件

在 ASP.NET Core 中，中间件是指组合起来形成请求管道的组件。请求管道像链条一样排列，当新请求到达时，它会被传递给链条中的第一个中间件组件。该组件检查请求，并决定是处理它并生成响应，还是将其传递给链条中的下一个组件。一旦请求被处理，将返回给客户端的响应会沿着链条传回，这使得所有前面的组件都可以检查或修改它。

中间件组件的工作方式可能看起来有点奇怪，但它为应用程序的组装方式提供了很大的灵活性。理解中间件的使用如何塑造应用程序可能很重要，尤其是当你没有得到预期的响应时。为了解释中间件系统的工作原理，我将创建一些自定义组件，以演示你将遇到的四种中间件类型。

### 创建生成内容的中间件

最重要的中间件类型是为客户端生成内容的中间件，MVC 就属于这一类。为了在不引入 MVC 复杂性的情况下创建一个生成内容的中间件组件，我在 `Infrastructure` 文件夹中添加了一个名为 `ContentMiddleware.cs` 的类，并用它来定义清单 14-13 中所示的类。

```csharp
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;

namespace ConfiguringApps.Infrastructure {
    public class ContentMiddleware {
        private RequestDelegate nextDelegate;

        public ContentMiddleware(RequestDelegate next) {
            nextDelegate = next;
        }

        public async Task Invoke(HttpContext httpContext) {
            if (httpContext.Request.Path.ToString().ToLower() == "/middleware") {
                await httpContext.Response.WriteAsync(
```

### 中间件组件不实现接口，也不从公共基类派生。相反，它们定义一个接受 `RequestDelegate` 对象的构造函数，并定义一个 `Invoke` 方法。`RequestDelegate` 对象代表链条中的下一个中间件组件，当 ASP.NET 收到 HTTP 请求时，会调用 `Invoke` 方法。

关于 HTTP 请求和将返回给客户端的响应的信息，通过`Invoke`方法的`HttpContext`参数提供。我在第 17 章中描述了`HttpContext`类及其属性，但对于本章，只需知道清单 14-13 中的`Invoke`方法检查 HTTP 请求，并查看请求是否已发送到`/middleware` URL。如果是，则向客户端发送一个简单的文本响应；如果使用了不同的 URL，则请求将转发到链中的下一个组件。

请求管道在`Startup`类的`Configure`方法中设置。在清单 14-14 中，我从示例应用程序中移除了 MVC 方法，并使用`ContentMiddleware`类作为管道中的唯一组件。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<UptimeService>();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            app.UseMiddleware<ContentMiddleware>();
        }
    }
}
```

*清单 14-14. 在 Startup.cs 文件中使用自定义内容生成中间件组件*

自定义中间件组件通过`Configure`方法中的`UseMiddleware`扩展方法注册。`UseMiddleware`方法使用类型参数来指定中间件类。这样 ASP.NET Core 可以构建一个将要使用的所有中间件组件的列表，然后实例化它们以创建链。如果你运行应用程序并请求`/middleware` URL，你将看到如图 14-5 所示的结果。

![A338050_6_En_14_Fig5_HTML.jpg](img/A338050_6_En_14_Fig5_HTML.jpg)

*图 14-5. 从自定义中间件组件生成内容*

图 14-6 说明了使用`ContentMiddleware`类创建的中间件管道。当 ASP.NET Core 收到 HTTP 请求时，它会将其传递给在`Startup`类中注册的唯一中间件组件。如果 URL 是`/middleware`，则该组件会生成一个结果，该结果返回给 ASP.NET Core 并发送给客户端。

![A338050_6_En_14_Fig6_HTML.jpg](img/A338050_6_En_14_Fig6_HTML.jpg)

*图 14-6. 示例中间件管道*

如果 URL 不是`/middleware`，则`ContentMiddleware`类将请求传递给链中的下一个组件。由于没有其他组件，请求会到达 ASP.NET Core 在创建管道时提供的后备处理程序，该处理程序将请求沿管道反向发送（一旦你了解其他类型的中间件如何工作，这个过程将更有意义）。

### 在中间件中使用服务

并非只有控制器才能使用已在`ConfigureServices`方法中设置的服务。ASP.NET 会检查中间件类的构造函数，并使用服务为已定义的任何参数提供值。在清单 14-15 中，我向`ContentMiddleware`类的构造函数添加了一个参数，告诉 ASP.NET 它需要一个`UptimeService`对象。

```
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;

namespace ConfiguringApps.Infrastructure {
    public class ContentMiddleware {
        private RequestDelegate nextDelegate;
        private UptimeService uptime;

        public ContentMiddleware(RequestDelegate next, UptimeService up) {
            nextDelegate = next;
            uptime = up;
        }

        public async Task Invoke(HttpContext httpContext) {
            if (httpContext.Request.Path.ToString().ToLower() == "/middleware") {
                await httpContext.Response.WriteAsync(
                    "This is from the content middleware " +
                    $"(uptime: {uptime.Uptime}ms)", Encoding.UTF8);
            } else {
                await nextDelegate.Invoke(httpContext);
            }
        }
    }
}
```

*清单 14-15. 在 ContentMiddleware.cs 文件中使用服务*

能够使用服务意味着中间件组件可以共享通用功能并避免代码重复。

### 创建短路中间件

下一种类型的中间件在请求到达内容生成组件之前拦截它们，以便短路管道处理过程，通常是为了性能目的。清单 14-16 显示了我添加到`Infrastructure`文件夹中名为`ShortCircuitMiddleware.cs`的类文件的内容。

```
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;

namespace ConfiguringApps.Infrastructure {
    public class ShortCircuitMiddleware {
        private RequestDelegate nextDelegate;

        public ShortCircuitMiddleware(RequestDelegate next) {
            nextDelegate = next;
        }

        public async Task Invoke(HttpContext httpContext) {
            if (httpContext.Request.Headers["User-Agent"]
                .Any(h => h.ToLower().Contains("edge"))) {
                httpContext.Response.StatusCode = 403;
            } else {
                await nextDelegate.Invoke(httpContext);
            }
        }
    }
}
```

*清单 14-16. Infrastructure 文件夹中 ShortCircuitMiddleware.cs 文件的内容*

这个中间件组件检查请求的`User-Agent`标头，浏览器使用该标头来标识自身。使用`User-Agent`标头来识别特定浏览器在真实应用程序中不够可靠，但对于此示例来说已经足够了。

术语“短路”之所以被使用，是因为这种类型的中间件并不总是将请求转发给链中的下一个组件。在这种情况下，如果`User-Agent`标头包含术语`edge`，该组件会将状态码设置为`403 – Forbidden`，并且不将请求转发给下一个组件。由于请求被拒绝，允许请求被其他组件处理是没有意义的，这会不必要地消耗系统资源。相反，请求处理会提前终止，并将 403 响应发送给客户端。

中间件组件按照它们在`Startup`类中设置的顺序接收请求，这意味着短路中间件必须在内容生成中间件之前设置，如清单 14-17 所示。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
```

# 短路中间件

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {

    public class Startup {

        public void ConfigureServices(IServiceCollection services) {

            services.AddSingleton<ShortCircuitMiddleware>();

        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {

            app.UseMiddleware<ShortCircuitMiddleware>();
            app.UseMiddleware<ErrorMiddleware>();

        }

    }

}
```

*清单 14-17. 在 `Startup.cs` 文件中注册短路中间件*

如果你运行应用程序并使用 Microsoft Edge 浏览器请求任何 URL，你将看到 403 错误。来自其他浏览器的请求会被`ShortCircuitMiddleware`组件忽略，并传递给链中的下一个组件，这意味着当请求的 URL 是`/middleware`时，将生成一个响应。图 14-7 显示了将短路组件添加到中间件管道的情况。

![A338050_6_En_14_Fig7_HTML.jpg](img/A338050_6_En_14_Fig7_HTML.jpg)

图 14-7：向中间件管道添加短路组件

## 创建请求编辑中间件

下一类中间件组件不会生成响应。相反，它会在请求到达管道中后续其他组件之前修改请求。这类中间件主要用于平台集成，通过特定于平台的功能来丰富 ASP.NET Core 对 HTTP 请求的表示。它也可用于准备请求，以便后续组件更容易处理。作为演示，我将 `BrowserTypeMiddleware.cs` 文件添加到 `Infrastructure` 文件夹，并用它来定义清单 14-18 所示的中间件组件。

```csharp
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;

namespace ConfiguringApps.Infrastructure {

    public class BrowserTypeMiddleware {

        private RequestDelegate nextDelegate;

        public BrowserTypeMiddleware(RequestDelegate next) {

            nextDelegate = next;

        }

        public async Task Invoke(HttpContext httpContext) {

            httpContext.Items["EdgeBrowser"]
                = httpContext.Request.Headers["User-Agent"]
                    .Any(v => v.ToLower().Contains("edge"));

            await nextDelegate.Invoke(httpContext);

        }

    }

}
```

清单 14-18：`Infrastructure` 文件夹中 `BrowserTypeMiddleware.cs` 文件的内容

该组件检查请求的 `User-Agent` 标头，并查找 `edge` 这个词，这表明该请求可能是使用 Edge 浏览器发出的。`HttpContext` 对象通过 `Items` 属性提供了一个字典，用于在组件之间传递数据，标头搜索的结果以键 `EdgeBrowser` 存储。为了演示中间件组件如何协作，清单 14-19 展示了 `ShortCircuitMiddleware` 类，当请求来自 Edge 浏览器时，它会拒绝该请求，其决策基于 `BrowserTypeMiddleware` 组件生成的数据。

```csharp
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;

namespace ConfiguringApps.Infrastructure {

    public class ShortCircuitMiddleware {

        private RequestDelegate nextDelegate;

        public ShortCircuitMiddleware(RequestDelegate next) {

            nextDelegate = next;

        }

        public async Task Invoke(HttpContext httpContext) {

            if (httpContext.Items["EdgeBrowser"] as bool? == true) {

                httpContext.Response.StatusCode = 403;

            } else {

                await nextDelegate.Invoke(httpContext);

            }

        }

    }

}
```

清单 14-19：在 `ShortCircuitMiddleware.cs` 文件中与另一个组件协作

就其性质而言，编辑请求的中间件组件需要放置在其协作的组件或依赖其所作更改的组件之前。在清单 14-20 中，我将 `BrowserTypeMiddleware` 类注册为管道中的第一个组件。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {

    public class Startup {

        public void ConfigureServices(IServiceCollection services) {

            services.AddSingleton<BrowserTypeMiddleware>();

        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {

            app.UseMiddleware<BrowserTypeMiddleware>();
            app.UseMiddleware<ShortCircuitMiddleware>();
            app.UseMiddleware<ErrorMiddleware>();

        }

    }

}
```

清单 14-20：在 `Startup.cs` 文件中注册请求编辑中间件组件

将该组件放在管道的开头，确保请求在被其他组件接收之前已被修改，如图 14-8 所示。

![A338050_6_En_14_Fig8_HTML.jpg](img/A338050_6_En_14_Fig8_HTML.jpg)

图 14-8：向中间件管道添加响应编辑组件

## 创建响应编辑中间件

最后一类中间件对管道中其他组件生成的响应进行操作。这对于记录请求及其响应的详细信息或处理错误非常有用。清单 14-21 展示了 `ErrorMiddleware.cs` 文件的内容，我将其添加到 `Infrastructure` 文件夹以演示此类中间件组件。

```csharp
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;

namespace ConfiguringApps.Infrastructure {

    public class ErrorMiddleware {

        private RequestDelegate nextDelegate;

        public ErrorMiddleware(RequestDelegate next) {

            nextDelegate = next;

        }

        public async Task Invoke(HttpContext httpContext) {

            await nextDelegate.Invoke(httpContext);

            if (httpContext.Response.StatusCode == 403) {

                await httpContext.Response
                    .WriteAsync("Edge not supported", Encoding.UTF8);

            } else if (httpContext.Response.StatusCode == 404) {

                await httpContext.Response
                    .WriteAsync("Sorry, that URL was not found", Encoding.UTF8);

            }

        }

    }

}
```

清单 14-21：`Infrastructure` 文件夹中 `ErrorMiddleware.cs` 文件的内容

该组件在调用链中的下一个组件后检查响应状态码。如果状态码为 403，则会向响应体写入一条消息，说明不支持 Edge 浏览器。如果状态码为 404，则会写入一条标准的“未找到”消息。图 14-9 显示了添加此组件后的中间件管道。

![A338050_6_En_14_Fig9_HTML.jpg](img/A338050_6_En_14_Fig9_HTML.jpg)

图 14-9：向中间件管道添加响应编辑组件

# 理解 Configure 方法如何被调用

ASP.NET Core 平台在调用 `Configure` 方法之前会检查该方法，并获取其参数列表，然后使用在 `ConfigureServices` 方法中设置的服务或使用表 14-7 中所示的特殊服务来提供这些参数。

**表 14-7：** 可作为 `Configure` 方法参数的特殊服务

| 类型 | 描述 |
| --- | --- |
| `IApplicationBuilder` | 此接口定义了设置应用程序中间件管道所需的功能。 |
| `IHostingEnvironment` | 此接口定义了区分不同类型环境（如开发环境和生产环境）所需的功能。 |
| `ILoggerFactory` | 此接口定义了设置请求日志记录所需的功能。 |

## 使用应用程序生成器

虽然你完全不必为 `Configure` 方法定义任何参数，但大多数 `Startup` 类至少会使用 `IApplicationBuilder` 接口，因为它允许创建中间件管道，正如本章前面所演示的那样。对于自定义中间件组件，使用 `UseMiddleware` 扩展方法来注册类。复杂的生成内容的中间件包提供了一个单一方法，可以一步设置其所有中间件组件，就像它们提供一个单一方法来定义其使用的服务一样。就 MVC 而言，有两个可用的扩展方法，如表 14-8 所述。

**表 14-8.** MVC `IApplicationBuilder` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `UseMvcWithDefaultRoute` | 此方法使用默认路由设置 MVC 中间件组件。 |
| `UseMvc` | 此方法使用通过 lambda 表达式指定的自定义路由配置来设置 MVC 中间件组件。 |

路由是将请求 URL 映射到控制器和应用程序定义的操作的过程；我将在第 15 章和第 16 章中详细描述路由。`UseMvcWithDefaultRoute` 方法对于开始 MVC 开发很有用，但大多数应用程序会调用 `UseMvc` 方法，即使结果只是显式定义与 `UseMvcWithDefaultRoute` 方法会创建的相同的路由配置，如清单 14-23 所示。这使得应用程序使用的路由配置对其他开发人员一目了然，并且便于以后添加新路由（几乎所有应用程序在某个时候都需要这样做）。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<ErrorMiddleware>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            app.UseMiddleware<ErrorMiddleware>();
            app.UseMiddleware<StatusCodeMiddleware>();
            app.UseMiddleware<ContentMiddleware>();
            app.UseMiddleware<QueryMiddleware>();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

清单 14-23：在 `Startup.cs` 文件中设置 MVC 中间件组件

---

清单 14-21：`Infrastructure` 文件夹中 `ErrorMiddleware.cs` 文件的内容

该组件在请求经过中间件管道并生成响应之前，对请求不感兴趣。如果响应状态码是 403 或 404，则该组件会向响应添加一条描述性消息。所有其他响应都会被忽略。清单 14-22 展示了在 `Startup` 类中注册该组件类的情况。

> **提示**
> 您可能想知道 `404 – Not Found` 状态码从何而来，因为它不是我创建的三个中间件组件中的任何一个设置的。答案是，当请求进入管道时，ASP.NET 会以这种方式配置响应，并且如果没有中间件组件更改响应，这就是返回给客户端的结果。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<ErrorMiddleware>();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            app.UseMiddleware<ErrorMiddleware>();
            app.UseMiddleware<StatusCodeMiddleware>();
            app.UseMiddleware<ContentMiddleware>();
            app.UseMiddleware<QueryMiddleware>();
        }
    }
}
```

清单 14-22：在 `Startup.cs` 文件中注册响应编辑中间件组件

我将 `ErrorMiddleware` 类注册在管道的第一个位置。对于一个只对响应感兴趣的组件来说，这似乎有些奇怪，但将组件注册在链的开头可以确保它能够检查任何其他组件生成的响应，如图 14-9 所示。如果将此组件放在管道的后面，则它只能检查部分其他组件生成的响应。

![A338050_6_En_14_Fig9_HTML.jpg](img/A338050_6_En_14_Fig9_HTML.jpg)

图 14-9：向中间件管道添加响应编辑组件

您可以通过启动应用程序并请求除 `/middleware` 之外的任何 URL 来查看新中间件的效果。结果将显示如图 14-10 所示的错误消息。

![A338050_6_En_14_Fig10_HTML.jpg](img/A338050_6_En_14_Fig10_HTML.jpg)

图 14-10：编辑其他中间件组件的响应

由于 MVC 设置了生成内容的中间件组件，因此 `UseMvc` 方法在所有其他中间件组件注册之后调用。为了准备 MVC 所依赖的服务，必须在 `ConfigureServices` 方法中调用 `AddMvc` 方法。

## 使用托管环境

`IHostingEnvironment` 接口使用表 14-9 中描述的属性，提供有关应用程序运行所在的托管环境的一些基本但重要的信息。

### 表 14-9. `IHostingEnvironment` 属性

| 名称 | 描述 |
| --- | --- |
| `ApplicationName` | 此属性返回应用程序的名称，该名称由托管平台设置。 |
| `EnvironmentName` | 此属性返回一个描述当前环境的 `string`，如下表所述。 |
| `ContentRootPath` | 此属性返回包含应用程序内容文件和配置文件的路径。 |
| `WebRootPath` | 此属性返回一个字符串，指定包含应用程序静态内容的目录。这通常是 `wwwroot` 文件夹。 |
| `ContentRootFileProvider` | 此属性返回一个实现 `Microsoft.AspNetCore.FileProviders.IFileProvider` 接口的对象，可用于从 `ContentRootPath` 属性指定的文件夹中读取文件。 |
| `WebRootFileProvider` | 此属性返回一个实现 `Microsoft.AspNetCore.FileProviders.IFileProvider` 接口的对象，可用于从 `WebRootPath` 属性指定的文件夹中读取文件。 |

`ContentRootPath` 和 `WebRootPath` 属性很有趣，但在大多数应用程序中并不需要，因为有一个内置的中间件组件可用于提供静态内容，如本章后面的“启用静态内容”部分所述。

重要的属性是 `EnvironmentName`，它允许根据应用程序运行的环境来修改其配置。有三个常规环境（开发、暂存和生产），每个环境代表一个常用的环境。

当前托管环境通过一个名为 `ASPNETCORE_ENVIRONMENT` 的环境变量来设置。要设置环境变量，请从 Visual Studio 的“项目”菜单中选择“ConfiguringApps 选项”，然后切换到“调试”选项卡。双击环境变量的“值”字段（默认设置为 Development），并将其更改为 Staging，如图 14-11 所示。保存更改以使新的环境名称生效。

![A338050_6_En_14_Fig11_HTML.jpg](img/A338050_6_En_14_Fig11_HTML.jpg)

### 图 14-11. 设置托管环境的名称

### 提示

环境名称不区分大小写，因此 `Staging` 和 `staging` 被视为相同的环境。尽管 `development`、`staging` 和 `production` 是常规环境，但你可以使用任何你喜欢的名称。例如，如果项目中有多个开发人员，并且每个人需要不同的配置设置，这会很有用。有关如何处理环境配置之间复杂差异的详细信息，请参阅本章后面的“处理复杂配置”部分。

在 `Configure` 方法中，你可以通过读取 `IHostingEnvironment.EnvironmentName` 属性或使用表 14-10 中描述的操作 `IHostingEnvironment` 对象的扩展方法之一来确定正在使用哪个托管环境。

### 表 14-10. `IHostingEnvironment` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `IsDevelopment()` | 如果托管环境名称为 `Development`，则此方法返回 `true`。 |
| `IsStaging()` | 如果托管环境名称为 `Staging`，则此方法返回 `true`。 |
| `IsProduction()` | 如果托管环境名称为 `Production`，则此方法返回 `true`。 |
| `IsEnvironment(env)` | 如果托管环境名称与 `env` 参数匹配，则此方法返回 `true`。 |

这些扩展方法用于更改管道中的中间件组件集，以使应用程序的行为适应不同的托管环境。在清单 14-24 中，我使用其中一个扩展方法来确保本章前面创建的自定义中间件组件仅在 `Development` 托管环境中存在于管道中。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<ICounter, Counter>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            if (env.IsDevelopment()) {
                app.UseMiddleware<ErrorPageMiddleware>();
                app.UseMiddleware<PopulationMiddleware>();
                app.UseMiddleware<ShortCircuitMiddleware>();
                app.UseMiddleware<ContentMiddleware>();
            }
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

**清单 14-24.** 在 Startup.cs 文件中使用托管环境

在当前配置下（托管环境设置为 `Staging`），这三个自定义中间件组件不会被添加到管道中。如果你运行应用程序并请求 `/middleware` URL，将会收到 `404 – Not Found` 错误，因为唯一可用的中间件组件是由 `UseMvc` 方法设置的，而该方法没有可用的控制器来处理此 URL。

### 注意

测试完更改托管环境的效果后，请务必将其改回 `Development`；否则，本章其余部分的示例将无法正常运行。

## 使用日志工厂

`ILoggerFactory` 接口用于配置应用程序中的日志记录，以便各个组件能够提供诊断信息。在 `Startup` 类中，`Configure` 方法用于指定日志信息的发送位置以及所需的日志记录详细程度。为了提供对日志记录功能的访问，我向项目中添加了一个新包，如清单 14-25 所示。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.Extensions.Logging.Debug": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.VisualStudio.Web.BrowserLink.Loader": "14.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    }
  }
}
```

**清单 14-25.** 在 project.json 文件中添加日志记录包

清单 14-26 展示了一个适用于开发项目的基本日志记录配置。（此示例中缺少的是由外部配置文件提供的微调功能，我将在本章后面演示。）

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
```

# 配置日志记录

## 清单 14-26. 在 Startup.cs 文件中配置日志记录

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {

    public class Startup {

        public void ConfigureServices(IServiceCollection services) {

            services.AddSingleton<ICitiesService, CitiesService>();
            services.AddMvc();

        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {

            loggerFactory.AddConsole(LogLevel.Debug);
            loggerFactory.AddDebug(LogLevel.Debug);

            if (env.IsDevelopment()) {
                app.UseMiddleware<ErrorPageMiddleware>();
                app.UseMiddleware<ErrorPageApiMiddleware>();
                app.UseMiddleware<BrowserToolsMiddleware>();
                app.UseMiddleware<StatusCodeMiddleware>();
            }

            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

`Configure` 方法的 `ILoggerFactory` 参数提供了配置日志记录系统所需的对象。设置日志记录的主要任务是指定日志消息的发送位置，这正是 `AddConsole` 和 `AddDebug` 方法的作用。`AddConsole` 方法将日志消息发送到控制台，如果你像本章前面所述那样使用 Kestrel 从命令行运行应用程序，这将非常有用。`AddDebug` 方法在应用程序在调试器下运行时，将日志消息发送到 Visual Studio 输出窗口。这两个语句对于在开发期间获取日志信息非常有用。

### 提示

将调试消息发送到控制台或输出窗口并非唯一选项。还可以使用事件日志以及第三方日志记录包（如 NLog）。将 `Microsoft.Extensions.Logging.EventLog` 或 `Microsoft.Extensions.Logging.NLog` 包添加到应用程序，并分别在 `Configure` 方法中的 `ILoggerFactory` 对象上调用 `AddEventLog` 或 `AddNLog` 方法。

ASP.NET Core 日志记录系统定义了六个级别的调试信息，按重要性顺序描述如下表 14-11。

### 表 14-11. ASP.NET 调试级别

| 级别 | 描述 |
| --- | --- |
| `Trace` | 此级别用于开发期间有用但生产环境中不需要的消息。 |
| `Debug` | 此级别用于开发人员调试问题所需的详细消息。 |
| `Information` | 此级别用于描述应用程序常规操作的消息。 |
| `Warning` | 此级别用于描述意外但不会中断应用程序的事件消息。 |
| `Error` | 此级别用于描述中断应用程序的错误消息。 |
| `Critical` | 此级别用于描述灾难性故障的消息。 |
| `None` | 此级别用于禁用日志消息。 |

为了启用所有消息，我指定了 `LogLevel.Debug` 值作为 `AddConsole` 和 `AddDebug` 方法的参数。要查看启用日志记录的效果，请使用 Visual Studio 调试器启动应用程序，并查看 Visual Studio 输出窗口，你将看到描述每个 HTTP 请求处理方式的日志消息，如下所示：

```log
Microsoft.AspNetCore.Hosting.Internal.WebHost:Information: Request starting HTTP/1.1 GET http://localhost:5000/
Microsoft.AspNetCore.Routing.RouteBase:Debug: Request successfully matched the route with name 'default' and template '{controller=Home}/{action=Index}/{id?}'.
Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker:Debug: Executing action ConfiguringApps.Controllers.HomeController.Index (ConfiguringApps)
Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker:Information: Executing action method ConfiguringApps.Controllers.HomeController.Index (ConfiguringApps) with arguments () - ModelState is Valid
Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker:Debug: Executed action method ConfiguringApps.Controllers.HomeController.Index (ConfiguringApps), returned result Microsoft.AspNetCore.Mvc.ViewResult.
Microsoft.AspNetCore.Mvc.Razor.RazorViewEngine:Debug: View lookup cache hit for view 'Index' in controller 'Home'.
Microsoft.AspNetCore.Mvc.ViewFeatures.Internal.ViewResultExecutor:Debug: The view 'Index' was found.
Microsoft.AspNetCore.Mvc.ViewFeatures.Internal.ViewResultExecutor:Information: Executing ViewResult, running view at path /Views/Home/Index.cshtml.
Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker:Information: Executed action ConfiguringApps.Controllers.HomeController.Index (ConfiguringApps) in 8.9685ms
Microsoft.AspNetCore.Hosting.Internal.WebHost:Information: Request finished in 16.886ms 200 text/html; charset=utf-8
Microsoft.AspNetCore.Server.Kestrel:Debug: Connection id "0HKT5D0EU8D4U" completed keep alive response.
Microsoft.AspNetCore.Hosting.Internal.WebHost:Information: Request starting HTTP/1.1 GET http://localhost:5000/lib/bootstrap/dist/css/bootstrap-theme.min.css
Microsoft.AspNetCore.Builder.RouterMiddleware:Debug: Request did not match any routes.
Microsoft.AspNetCore.Hosting.Internal.WebHost:Information: Request starting HTTP/1.1 GET http://localhost:5000/lib/bootstrap/dist/css/bootstrap.min.css
Microsoft.AspNetCore.Hosting.Internal.WebHost:Information: Request finished in 48.4602ms 404
Microsoft.AspNetCore.Builder.RouterMiddleware:Debug: Request did not match any routes.
```

Microsoft.AspNetCore.Server.Kestrel:Debug: Connection id "0HKT5D0EU8D4V" completed keep alive response.

Microsoft.AspNetCore.Hosting.Internal.WebHost:Information: Request finished in 85.0848ms 404

Microsoft.AspNetCore.Server.Kestrel:Debug: Connection id "0HKT5D0EU8D50" completed keep alive response.

## 创建自定义日志条目

由内置的 ASP.NET Core 和 MVC 组件生成的日志消息很有用，但你可以通过创建自己的日志条目，更深入地了解应用程序的运行方式。编写日志消息分为两步：获取日志记录器对象和编写消息。清单 14-27 展示了支持日志记录的 `Home` 控制器。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ConfiguringApps.Infrastructure;
using Microsoft.Extensions.Logging;

namespace ConfiguringApps.Controllers {
    public class HomeController : Controller {
        private UptimeService uptime;
        private ILogger logger;

        public HomeController(UptimeService up, ILogger log) {
            uptime = up;
            logger = log;
        }

        public ViewResult Index() {
            logger.LogDebug($"Handled {Request.Path} at uptime {uptime.Uptime}");
            return View(new Dictionary {
                ["Message"] = "This is the Index action",
                ["Uptime"] = $"{uptime.Uptime}ms"
            });
        }
    }
}
```

`ILogger` 接口定义了创建日志条目所需的功能，以及获取实现该接口的对象的方法。`HomeController` 类有一个构造函数参数，其类型为 `ILogger<HomeController>`。类型参数允许日志系统在日志消息中使用类名，而构造函数参数的值则通过我在第 18 章中描述的依赖注入功能自动提供。

一旦你拥有了 `ILogger`，就可以使用 `Microsoft.Extensions.Logging` 命名空间中定义的扩展方法来创建日志消息。表 14-11 中描述的每个日志级别都有对应的方法。`HomeController` 类使用 `LogDebug` 方法在 `Debug` 级别创建一条消息。要查看效果，请使用 Visual Studio 调试器运行应用程序，并在输出窗口中查看日志消息，如下所示：

```
ConfiguringApps.Controllers.HomeController:Debug: Handled / at uptime 19326
```

应用程序启动时会显示大量消息，这可能会使查找特定消息变得困难。如果单击输出窗口顶部的“全部清除”按钮，然后重新加载浏览器，则更容易看到单条消息——这将确保只显示与单个请求相关的日志消息。

## 添加剩余的中间件组件

有一组常用的中间件组件，它们在大多数 MVC 项目中都很有用，并且我在本书的示例中使用了它们。在接下来的章节中，我将把这些组件添加到请求管道中，并解释它们的工作原理。

### 启用异常处理

即使是最精心编写的应用程序也会遇到异常，因此妥善处理异常非常重要。在清单 14-28 中，我将处理异常的中间件组件添加到了 `Startup` 类的请求管道中。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<UptimeService>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env,
            ILoggerFactory loggerFactory) {
            loggerFactory.AddConsole(LogLevel.Debug);
            loggerFactory.AddDebug(LogLevel.Debug);

            if (env.IsDevelopment()) {
                app.UseDeveloperExceptionPage();
                app.UseStatusCodePages();
            } else {
                app.UseExceptionHandler("/Home/Error");
            }

            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

`UseStatusCodePages` 方法会向不包含内容的响应（例如 `404 - Not Found` 响应）添加描述性消息，这很有用，因为并非所有浏览器都会向用户显示自己的消息。

`UseDeveloperExceptionPage` 方法设置了一个错误处理中间件组件，该组件会在响应中显示异常的详细信息，包括异常跟踪。这些信息不应显示给用户，因此仅在开发托管环境中调用 `UseDeveloperExceptionPage`，该环境通过 `IHostingEnvironmment` 对象检测。

对于暂存或生产环境，则改用 `UseExceptionHandler` 方法。此方法设置了一个错误处理机制，允许显示自定义错误消息，而不会泄露应用程序的内部工作原理。`UseExceptionHandler` 方法的参数是客户端应重定向到的 URL，以便接收错误消息。这可以是应用程序提供的任何 URL，但惯例是使用 `/Home/Error`。

在清单 14-29 中，我为 `Home` 控制器的 `Index` 操作添加了按需生成异常的能力，并添加了一个 `Error` 操作，以便处理由 `UseExceptionHandler` 组件生成的请求。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ConfiguringApps.Infrastructure;
using Microsoft.Extensions.Logging;

namespace ConfiguringApps.Controllers {
    public class HomeController : Controller {
        private UptimeService uptime;
        private ILogger logger;

        public HomeController(UptimeService up, ILogger log) {
            uptime = up;
            logger = log;
        }

        public ViewResult Index(bool throwException = false) {
            if (throwException) {
                throw new System.NullReferenceException();
            }
            logger.LogDebug($"Handled {Request.Path} at uptime {uptime.Uptime}");
            return View(new Dictionary {
                ["Message"] = "This is the Index action",
                ["Uptime"] = $"{uptime.Uptime}ms"
            });
        }

        public ViewResult Error() {
            return View("Index", new Dictionary {
                ["Message"] = "This is the Error action"
            });
        }
    }
}
```

## 异常处理

["Message"] = "This is the Error action"

});

}

}

}

Listing 14-29.

Generating and Handling Exceptions in the HomeController.cs File

```

对`Index`操作的更改依赖于模型绑定功能（我在第 26 章中描述过），以从请求中获取`throwException`值。如果`throwException`为`true`，该操作会抛出`NullReferenceException`；如果为`false`，则正常执行。

`Error`操作使用`Index`视图显示一条简单的消息。你可以通过运行应用程序并请求`/Home/Index?throwException=true` URL 来查看不同异常处理中间件组件的效果。查询字符串为`Index`操作参数提供值，你看到的响应将取决于托管环境名称。图 14-12 显示了由`UseDeveloperExceptionPage`（针对`Development`托管环境）和`UseExceptionHandler`中间件（针对所有其他托管环境）生成的输出。

![A338050_6_En_14_Fig12_HTML.jpg](img/A338050_6_En_14_Fig12_HTML.jpg)

Figure 14-12.

Handling exceptions in development and staging/production

开发者异常页面提供异常的详细信息，并允许探索其堆栈跟踪和导致异常的请求。相比之下，用户异常页面应仅用于指示出现了问题。

## 启用 Browser Link

我在第 6 章中描述了 Browser Link 功能，并演示了如何在开发期间使用它来管理浏览器。Browser Link 的服务器端部分实现为一个中间件组件，必须作为应用程序配置的一部分添加到`Startup`类中，否则 Visual Studio 集成将无法工作。Browser Link 仅在开发期间有用，不应在预发布或生产环境中使用，因为它会编辑其他中间件组件生成的响应，插入 JavaScript 代码，这些代码会打开回连到服务器端的 HTTP 连接，以便接收重新加载通知。在清单 14-30 中，你可以看到注册该中间件组件的`UseBrowserLink`方法是如何仅针对`Development`托管环境调用的。

```

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.Extensions.Logging;

using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddSingleton();

services.AddMvc();

}

public void Configure(IApplicationBuilder app, IHostingEnvironment env,

ILoggerFactory loggerFactory) {

loggerFactory.AddConsole(LogLevel.Debug);

loggerFactory.AddDebug(LogLevel.Debug);

if (env.IsDevelopment()) {

app.UseDeveloperExceptionPage();

app.UseStatusCodePages();

app.UseBrowserLink();

} else {

app.UseExceptionHandler("/Home/Error");

}

app.UseMvc(routes => {

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}/{id?}");

});

}

}

}

Listing 14-30.

Enabling Browser Link in the Startup.cs File

```

## 启用静态内容

对大多数项目有用的最后一个中间件组件提供对`wwwroot`文件夹中文件的访问，以便应用程序可以包含图像、JavaScript 文件和 CSS 样式表。`UseStaticFiles`方法添加了一个组件，该组件会短路静态文件的请求管道，如清单 14-31 所示。

```

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.Extensions.Logging;

using ConfiguringApps.Infrastructure;

namespace ConfiguringApps {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddSingleton();

services.AddMvc();

}

public void Configure(IApplicationBuilder app, IHostingEnvironment env,

ILoggerFactory loggerFactory) {

loggerFactory.AddConsole(LogLevel.Debug);

loggerFactory.AddDebug(LogLevel.Debug);

if (env.IsDevelopment()) {

app.UseDeveloperExceptionPage();

app.UseStatusCodePages();

app.UseBrowserLink();

} else {

app.UseExceptionHandler("/Home/Error");

}

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}/{id?}");

});

}

}

}

Listing 14-31.

Enabling Static Content in the Startup.cs File

```

无论托管环境如何，通常都需要静态内容，这就是我为所有环境调用`UseStaticFiles`部分的原因。这一添加意味着`Index`视图中的`link`元素将正常工作，并允许浏览器加载 Bootstrap CSS 样式表。你可以通过启动应用程序来查看效果，如图 14-13 所示。

![A338050_6_En_14_Fig13_HTML.jpg](img/A338050_6_En_14_Fig13_HTML.jpg)

Figure 14-13.

Enabling static content

## 使用配置数据

你可以使用外部配置数据补充`Startup`类中的配置，这样可以在不更改`Startup`类代码的情况下更改配置。惯例是使用`Startup`类构造函数加载配置数据，以便在调用`ConfigureServices`和`Configure`方法时可以访问它。

配置数据可以存储在 JSON 或 XML 文件中，从命令行读取，或通过环境变量提供。JSON 是新的 ASP.NET Core 项目的首选格式，惯例是从一个名为`appsettings.json`的文件开始。为了演示，我使用 ASP.NET 配置文件项模板向项目添加了一个`appsettings.json`文件，并添加了清单 14-32 中所示的设置。

> 提示：惯例是将配置数据添加到`appsettings.json`文件中，但如果你有足够的数据，将所有数据放在一个文件中难以管理，你也可以创建并使用新的配置文件。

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

"ShortCircuitMiddleware": {

"EnableBrowserShortCircuit": true

}

}

```
*清单 14-32. `appsettings.json` 文件的内容*

ASP.NET Core 配置数据由键/值对组成，这些键/值对可以分组到各个节中。在清单所示的 `appsettings.json` 文件中，有一个 `Logging` 节，它包含一个键/值对（`IncludeScopes` 是键，`false` 是值）和一个子节 `LogLevel`。而 `LogLevel` 节又包含三个键/值对，其键分别为 `Default`、`System` 和 `Microsoft`。此外还有一个名为 `ShortCircuitMiddleware` 的节，其中包含一个键：`EnableBrowserShortCircuit`。

## 读取配置数据

ASP.NET Core 提供了一组 NuGet 包，用于从不同来源读取配置数据，如表 14-12 所述。每个包都提供了一个扩展方法，我使用这些方法来读取配置数据。

**表 14-12. 用于读取配置数据的 NuGet 包**

| 名称 | 描述 |
| --- | --- |
| `Microsoft.Extensions.Configuration` | 此包提供核心配置数据支持，并可通过 `AddInMemoryCollection` 方法以编程方式定义设置。 |
| `Microsoft.Extensions.Configuration.Json` | 此包用于通过 `AddJsonFile` 方法从 JSON 文件读取配置数据。 |
| `Microsoft.Extensions.Configuration.CommandLine` | 此包用于通过 `AddCommandLine` 方法从命令行读取配置数据。 |
| `Microsoft.Extensions.Configuration.EnvironmentVariables` | 此包用于通过 `AddEnvironmentVariables` 方法从环境变量读取配置数据。 |
| `Microsoft.Extensions.Configuration.Ini` | 此包用于通过 `AddIniFile` 方法从 INI 文件读取配置数据。 |
| `Microsoft.Extensions.Configuration.Xml` | 此包用于通过 `AddXmlFile` 方法从 XML 文件读取配置数据。 |

为了从 `appsetting.json` 文件加载配置数据，我需要将核心配置包和 JSON 包添加到 `project.json` 文件中，如清单 14-33 所示。

```
...

"dependencies": {

"Microsoft.NETCore.App": {

"version": "1.0.0",

"type": "platform"

},

"Microsoft.AspNetCore.Diagnostics": "1.0.0",

"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",

"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",

"Microsoft.Extensions.Logging.Console": "1.0.0",

"Microsoft.Extensions.Logging.Debug": "1.0.0",

"Microsoft.AspNetCore.StaticFiles": "1.0.0",

"Microsoft.AspNetCore.Mvc": "1.0.0",

"Microsoft.VisualStudio.Web.BrowserLink.Loader": "14.0.0",

"Microsoft.AspNetCore.Razor.Tools": {

"version": "1.0.0-preview2-final",

"type": "build"

},

"Microsoft.Extensions.Configuration": "1.0.0",

"Microsoft.Extensions.Configuration.Json": "1.0.0"

},

...

```
*清单 14-33. 在 `package.json` 文件中添加包*

为了读取 `appsettings.json` 文件的内容，我在 `Startup` 类中添加了一个构造函数，如清单 14-34 所示，并使用 `AddJsonFile` 方法加载 `appsettings.json` 文件的内容。

```
using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.Extensions.Logging;

using ConfiguringApps.Infrastructure;

using Microsoft.Extensions.Configuration;

namespace ConfiguringApps {

public class Startup {

public Startup(IHostingEnvironment env) {

Configuration = new ConfigurationBuilder()

.SetBasePath(env.ContentRootPath)

.AddJsonFile("appsettings.json")

.Build();

}

public IConfigurationRoot Configuration { get; set; }

public void ConfigureServices(IServiceCollection services) {

services.AddSingleton();

services.AddMvc();

}

public void Configure(IApplicationBuilder app, IHostingEnvironment env,

ILoggerFactory loggerFactory) {

// ...为简洁起见，省略了语句...

}

}

}
```

# 清单 14-34. 在 `Startup.cs` 文件中读取配置数据

构造函数的目标是设置 `Configuration` 属性的值，该属性返回一个实现 `IConfigurationRoot` 接口的对象，通过该接口可以访问配置数据。`IConfigurationRoot` 接口代表配置数据的入口点，它派生自 `IConfiguration` 接口，该接口也用于表示单个配置节。

`Startup` 构造函数可以接受表 14-7 中描述的特殊服务。加载配置数据时需要 `IHostingEnvironment` 服务，因为 `ContentRootPath` 属性提供了对包含 `appsettings.json` 文件的目录的访问。

加载配置数据的过程需要三个步骤。第一步是创建一个新的 `ConfigurationBuilder` 对象。第二步是使用扩展方法（例如 `AddJsonFile`）从各个源加载数据。最后一步是在 `ConfigurationBuilder` 对象上调用 `Build` 方法，该方法创建键/值对和节的结构，并将结果分配给 `Configuration` 属性。

`AddJsonFile` 方法有多个版本可用，如表 14-13 所述。我使用了 `AddJsonFile` 方法的最简单版本，如果文件不存在，它会抛出异常，并且会忽略对文件的任何更改。

**表 14-13. `AddJsonFile` 方法的不同版本**

| 方法 | 描述 |
| --- | --- |
| `AddJsonFile(name, optional, reload)` | 此方法从指定文件加载数据。如果指定文件不存在且 `optional` 参数为 `false`，则会抛出异常。如果 `reload` 参数为 `true`，则当 JSON 文件更改时，配置数据将更新。 |
| `AddJsonFile(name, optional)` | 这等同于调用 `AddJsonFile(name, optional, false)`。 |
| `AddJsonFile(name)` | 这等同于调用 `AddJsonFile(name, false, false)`。 |

## 重新加载配置数据

ASP.NET Core 配置系统支持在配置文件更改时重新加载数据。一些内置的中间件组件（例如日志记录系统）支持此功能，这意味着可以在运行时更改日志记录级别，而无需重新启动应用程序。你也可以在自定义中间件组件中加入类似的功能。

但是，某个功能使某事成为可能，并不意味着它就是明智的。在生产系统上更改配置文件是导致停机的根源。你很容易输错想要进行的更改，从而创建出有故障的配置。即使你成功进行了更改，也可能产生不可预见的后果，例如日志数据填满磁盘或导致性能严重下降。

我的建议是避免实时编辑，并确保所有更改在部署到生产环境之前，都经过标准的开发和暂存测试。在生产系统上直接操作来诊断问题可能很诱人，但这很少有好结果。如果你发现自己正在编辑生产配置文件，那么你应该问问自己，是否即将把小问题变成大问题。

## 使用配置数据

来自 `appsettings.json` 文件的数据可通过添加到 `Startup` 类的 `Configuration` 属性获得，该属性返回一个实现 `IConfigurationRoot` 接口的对象。数据值通过接口定义的成员和扩展方法的组合来访问，如表 14-14 所述。

**表 14-14.** `IConfigurationRoot` 接口的成员和扩展方法

| 名称 | 描述 |
| --- | --- |
| `[key]` | 索引器用于获取特定键的 `string` 值。 |
| `GetSection(name)` | 此方法返回一个 `IConfiguration` 对象，该对象代表配置数据的一个节。 |
| `GetChildren()` | 此方法返回一个 `IConfiguration` 对象的枚举，这些对象代表当前配置对象的子节。 |
| `GetReloadToken()` | 此方法返回一个 `IChangeToken` 对象，可用于在配置数据发生更改时接收通知。 |
| `Reload()` | 此方法强制重新加载配置数据。 |
| `GetConnectionString(name)` | 此方法等同于调用 `GetSection("ConnectionStrings")[name]`。 |

要获取一个值，你需要遍历数据结构到你需要的配置节，该节由一个实现 `IConfiguration` 接口的对象表示，该接口提供了 `IConfigurationRoot` 可用成员的一个子集，如表 14-15 所示。

**表 14-15.** `IConfiguration` 接口定义的成员

| 名称 | 描述 |
| --- | --- |
| `[key]` | 索引器用于获取特定键的 `string` 值。 |
| `GetSection(name)` | 此方法返回一个 `IConfiguration` 对象，该对象代表配置数据的一个节。 |
| `GetChildren()` | 此方法返回一个 `IConfiguration` 对象的枚举，这些对象代表当前配置对象的子节。 |

在清单 14-35 中，我遍历数据以找到 `ShortCircuitMiddleware` 配置节，并获取 `EnableBrowserShortCircuit` 设置的值，以便决定是否向请求管道添加自定义中间件组件。

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
    ILoggerFactory loggerFactory) {
    if (Configuration.GetSection("ShortCircuitMiddleware")
        ?["EnableBrowserShortCircuit"] == "True") {
        app.UseMiddleware();
        app.UseMiddleware();
    }
    loggerFactory.AddConsole(LogLevel.Debug);
    loggerFactory.AddDebug(LogLevel.Debug);
    if (env.IsDevelopment()) {
        app.UseDeveloperExceptionPage();
        app.UseStatusCodePages();
        app.UseBrowserLink();
    } else {
        app.UseExceptionHandler("/Home/Error");
    }
    app.UseStaticFiles();
    app.UseMvc(routes => {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
}
```

**清单 14-35.** 在 `Startup.cs` 文件中使用配置数据

## 为内置中间件组件使用配置数据

一些内置的中间件组件可以使用配置数据进行设置。最常见的例子是日志记录包，它允许通过一个配置节为不同的组件提供日志记录级别。我在清单 14-32 中 `appsettings.json` 文件里包含的 `logging` 节，可以与设置日志消息目标的扩展方法一起使用，如清单 14-36 所示。

```csharp
loggerFactory.AddConsole(Configuration.GetSection("Logging"));
loggerFactory.AddDebug(LogLevel.Debug);
```

**清单 14-36.** 在 `Startup.cs` 文件中使用配置数据配置日志记录

`AddConsole` 方法已被重载，以接受一个 `IConfiguration` 对象，该对象配置哪些输出应发送到控制台。`appsettings.json` 文件的 `Logging/LogLevel` 节用于过滤发送到控制台的日志消息。例如，清单 14-37 展示了如何过滤由 `HomeController` 类记录的日志消息，以便只显示 `Critical` 级别的消息。

> **注意**
> 此过滤仅在直接使用 Kestrel 从命令行运行应用程序时生效，如“直接使用 Kestrel”边栏所述。

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information",
      "ConfiguringApps.Controllers.HomeController": "Critical"
    }
  },
  "ShortCircuitMiddleware": {
    "EnableBrowserShortCircuit": true
  }
}
```

```
**清单 14-37.** 在`appsettings.json`文件中过滤控制台日志消息

## 配置 MVC 服务

当你在`ConfigureServices`方法中调用`AddMvc`时，它会设置 MVC 应用程序所需的所有服务。这具有便利性的优势，因为它一步就注册了所有 MVC 服务，但确实意味着需要一些额外的工作来重新配置服务以更改默认行为。

`AddMvc`方法返回一个实现`IMvcBuilder`接口的对象，MVC 提供了一组可用于高级配置的扩展方法，其中最有用的一些方法在表 14-16 中描述。其中许多配置选项与我将在后续章节中详细描述的功能相关。

**表 14-16.** 有用的`IMvcBuilder`扩展方法

| 名称 | 描述 |
| --- | --- |
| `AddMvcOptions` | 此方法配置 MVC 使用的服务，如下表所述。 |
| `AddFormatterMappings` | 此方法用于配置允许客户端指定他们接收的数据格式的功能，如第 20 章所述。 |
| `AddJsonOptions` | 此方法用于配置 JSON 数据的创建方式，如第 20 章所述。 |
| `AddRazorOptions` | 此方法用于配置 Razor 视图引擎，如第 21 章所述。 |
| `AddViewOptions` | 此方法用于配置 MVC 如何处理视图，包括使用哪些视图引擎。详情请参见第 21 章。 |

`AddMvcOptions`方法配置最重要的 MVC 服务。它接受一个函数，该函数接收一个`MvcOptions`对象，该对象提供一组配置属性，其中最有用的一些属性在表 14-17 中描述。

**表 14-17.** 选定的`MvcOptions`属性

| 名称 | 描述 |
| --- | --- |
| `Conventions` | 此属性返回用于自定义 MVC 如何创建控制器和操作的模型约定列表，如第 31 章所述。 |
| `Filters` | 此属性返回全局过滤器列表，如第 19 章所述。 |
| `FormatterMappings` | 此属性返回用于允许客户端指定其接收数据格式的映射，如第 20 章所述。 |
| `InputFormatters` | 此属性返回用于解析请求数据的对象列表，如第 20 章所述。 |
| `ModelBinders` | 此属性返回用于解析请求的模型绑定器列表，如第 26 章所述。 |
| `ModelValidatorProviders` | 此属性返回用于验证数据的对象列表，如第 27 章所述。 |
| `OutputFormatters` | 此属性返回用于格式化 API 控制器发送数据的类列表，如第 20 章所述。 |
| `RespectBrowserAcceptHeader` | 此属性指定在决定响应使用何种数据格式时是否考虑 `Accept` 标头，如第 20 章所述。 |

这些配置选项用于微调 MVC 的运行方式，您可以在表格中指定的章节找到它们所涉及功能的详细描述。然而，作为快速演示，清单 14-38 展示了如何使用 `AddMvcOptions` 方法来更改配置选项。

```csharp
...

public void ConfigureServices(IServiceCollection services) {

    services.AddSingleton();

    services.AddMvc().AddMvcOptions(options => {

        options.RespectBrowserAcceptHeader = true;

    });

}

...

// Listing 14-38.
// Changing a Configuration Option in the Startup.cs File
```

传递给 `AddMvcOptions` 方法的 lambda 表达式接收一个 `MvcOptions` 对象，我使用该对象将 `RespectBrowserAcceptHeader` 属性设置为 `true`。此更改允许客户端对内容协商过程选择的数据格式产生更大影响，如第 20 章所述。

## 处理复杂配置

如果您需要支持大量托管环境，或者您的托管环境之间存在许多差异，那么在 `Startup` 类中使用 `if` 语句来分支配置可能会导致配置难以阅读，并且难以在不引起意外更改的情况下进行编辑。在接下来的章节中，我将描述可用于复杂配置的 `Startup` 类的不同方式。

### 创建不同的外部配置文件

当您从外部源（如 JSON 文件）加载配置数据时，配置设置和值会覆盖任何同名的现有数据。这意味着您可以组合多个文件来覆盖不同托管环境的配置数据部分。例如，我使用 ASP.NET 配置文件项模板创建了一个名为 `appsettings.development.json` 的文件，其配置数据如清单 14-39 所示。此文件中的配置数据将 `EnableBrowserShortCircuit` 值设置为 `false`。

> **提示**
>
> `appsettings.development.json` 文件在创建后可能看起来消失了。如果您展开解决方案资源管理器窗口中 `appsettings.json` 条目左侧的箭头，您会看到 Visual Studio 将名称相似的项目分组在一起。

```json
{
    "ShortCircuitMiddleware": {
        "EnableBrowserShortCircuit": false
    }
}

// Listing 14-39.
// The Contents of the appsettings.development.json File
```

为了加载此数据，我在 `Startup` 构造函数中添加了一个对 `AddJsonFile` 方法的新调用，在文件名中包含了托管环境的名称，并确保 `optional` 参数设置为 `true`，这样当没有特定于环境的配置文件可用时，不会抛出异常。清单 14-40 显示了所需的更改。

```csharp
...

public Startup(IHostingEnvironment env) {

    Configuration = new ConfigurationBuilder()

        .SetBasePath(env.ContentRootPath)

        .AddJsonFile("appsettings.json")

        .AddJsonFile($"appsettings.{env.EnvironmentName}.json", true)

        .Build();

}

...

// Listing 14-40.
// Loading an Environment-Specific Configuration File in the Startup.cs File
```

配置文件按指定的顺序加载，后面文件中的设置会覆盖前面的文件。结果是，当应用程序处于 `development` 环境时，`EnableBrowserShortCircuit` 值将为 `false`，而在 `staging` 和 `production` 环境中则为 `true`。

> **警告**
>
> 您必须确保在部署应用程序时包含额外的配置文件。有关部署到 Azure 时包含配置文件的示例，请参见第 12 章。

### 创建不同的配置方法

选择不同的配置文件可能很有用，但这并不能为复杂配置提供完整的解决方案，因为数据文件不包含 C# 语句。如果您想改变用于创建服务或注册中间件组件的配置语句，那么您可以使用不同的方法，其中方法的名称包含托管环境，如清单 14-41 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using ConfiguringApps.Infrastructure;
using Microsoft.Extensions.Configuration;

namespace ConfiguringApps {

    public class Startup {

        public Startup(IHostingEnvironment env) {

            Configuration = new ConfigurationBuilder()

                .SetBasePath(env.ContentRootPath)

                .AddJsonFile("appsettings.json")

                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", true)

                .Build();

        }

        public IConfigurationRoot Configuration { get; set; }

        public void ConfigureServices(IServiceCollection services) {

            services.AddSingleton();
```

services.AddMvc().AddMvcOptions(options => {
    options.RespectBrowserAcceptHeader = true;
});

public void ConfigureDevelopmentServices(IServiceCollection services) {
    services.AddSingleton();
    services.AddMvc();
}

public void Configure(IApplicationBuilder app) {
    app.UseExceptionHandler("/Home/Error");
    app.UseStaticFiles();
    app.UseMvc(routes => {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
}

public void ConfigureDevelopment(IApplicationBuilder app,
    ILoggerFactory loggerFactory) {
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug(LogLevel.Debug);
    app.UseDeveloperExceptionPage();
    app.UseStatusCodePages();
    app.UseBrowserLink();
    app.UseStaticFiles();
    app.UseMvc(routes => {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
}
```

**Listing 14-41.** Using Different Method Names in the `Startup.cs` File

当 ASP.NET Core 在 `Startup` 类中查找 `ConfigureServices` 和 `Configure` 方法时，它首先检查是否存在包含托管环境名称的方法。在清单中，我添加了一个 `ConfigureDevelopmentServices` 方法，该方法将在 `Development` 环境中替代 `ConfigureServices` 方法使用，以及一个 `ConfigureDevelopment` 方法，该方法将替代 `Configure` 方法使用。您可以为需要支持的每个环境定义单独的方法，如果没有可用的特定于环境的方法，则依赖默认方法被调用。在此示例中，这意味着 `ConfigureServices` 和 `Configure` 方法将用于 `staging` 和 `production` 环境。

> **警告**
>
> 如果定义了特定于环境的方法，则不会调用默认方法。例如，在清单 14-41 中，ASP.NET Core 在 `Development` 环境中不会调用 `Configure` 方法，因为存在 `ConfigureDevelopment` 方法。这意味着每个方法都负责为其所在环境完成完整的配置。

## 创建不同的配置类

使用不同的方法意味着你无需使用 `if` 语句来检查托管环境名称，但这可能导致类变得庞大，这本身就是一个问题。对于特别复杂的配置，最终的演进是为每个托管环境创建一个不同的配置类。当 ASP.NET 查找 `Startup` 类时，它首先会检查是否存在名称中包含当前托管环境的类。为此，我向项目添加了一个名为 `StartupDevelopment.cs` 的类文件，并用它来定义清单 14-42 中所示的类。

```csharp
using ConfiguringApps.Infrastructure;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace ConfiguringApps {
    public class StartupDevelopment {
        public StartupDevelopment(IHostingEnvironment env) {
            Configuration = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json")
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", true)
                .Build();
        }

        public IConfigurationRoot Configuration { get; set; }

        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app,
            ILoggerFactory loggerFactory) {
            loggerFactory.AddConsole(Configuration.GetSection("Logging"));
            loggerFactory.AddDebug(LogLevel.Debug);
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseBrowserLink();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

**清单 14-42.** `StartupDevelopment.cs` 文件的内容

这个类包含了特定于开发托管环境的 `ConfigureServices` 和 `Configure` 方法。为了让 ASP.NET 能够找到特定于环境的 `Startup` 类，需要对 `Program` 类进行修改，如清单 14-43 所示。

```csharp
using System.IO;
using Microsoft.AspNetCore.Hosting;

namespace ConfiguringApps {
    public class Program {
        public static void Main(string[] args) {
            var host = new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                .UseIISIntegration()
                .UseStartup("ConfiguringApps")
                .Build();

            host.Run();
        }
    }
}
```

**清单 14-43.** 在 `Program.cs` 文件中启用特定于环境的 `Startup` 类

`UseStartup` 方法接收的是程序集的名称，而不是指定一个具体的类。当应用程序启动时，ASP.NET 会查找名称中包含托管环境的类，例如 `StartupDevelopment` 或 `StartupProduction`，如果不存在这样的类，则会回退使用常规的 `Startup` 类。

# 总结

在本章中，我解释了如何配置 MVC 应用程序。我描述了 JSON 配置文件，解释了 `Startup` 类的用法，并向你介绍了服务和中间件。我向你展示了如何使用管道处理请求，以及如何使用不同类型的中间件来控制请求流及其引发的响应。在下一章中，我将介绍路由系统，这是 MVC 处理请求 URL 到控制器和操作映射的方式。

# 15. URL 路由

早期版本的 ASP.NET 假设请求的 URL 与服务器硬盘上的文件之间存在直接关系。服务器的工作是接收来自浏览器的请求，并交付相应文件的输出。这种方法对于 Web Forms 来说效果很好，因为每个 ASPX 页面既是一个文件，也是对请求的独立响应。

但对于 MVC 应用程序来说，这就不合理了，因为请求是由控制器类中的操作方法处理的，并且与磁盘上的文件没有一对一的对应关系。

为了处理 MVC URL，ASP.NET 平台使用了路由系统，该系统在 ASP.NET Core 中已经过彻底改造。在本章中，我将向你展示如何使用路由系统为你的项目创建强大且灵活的 URL 处理。正如你将看到的，路由系统允许你创建任何你想要的 URL 模式，并以清晰简洁的方式表达它们。路由系统有两个功能。

*   检查传入的 URL 并选择处理请求的控制器和操作。
*   生成出站 URL。这些 URL 出现在视图渲染的 HTML 中，以便用户在点击链接时调用特定的操作（此时，它再次成为传入的 URL）。

在本章中，我将重点介绍如何定义路由并使用它们来处理传入的 URL，以便用户能够访问控制器和操作。在 MVC 应用程序中创建路由有两种方式：基于约定的路由和属性路由。我将在本章中解释这两种方法。

然后，在下一章中，我将向你展示如何使用这些相同的路由来生成你需要包含在视图中的出站 URL，并展示如何自定义路由系统以及使用一个名为区域的相关功能。表 15-1 将路由置于上下文中。

**表 15-1. 路由的上下文**

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 路由系统负责处理传入的请求，并选择控制器和操作方法来处理它们。路由系统还用于在视图中生成路由，称为出站 URL。 |
| 为什么它有用？ | 路由系统允许灵活地处理请求，而无需将 URL 与 Visual Studio 项目中的类结构绑定。 |
| 如何使用它？ | URL 与控制器和操作方法之间的映射在 `Startup.cs` 文件中定义，或者通过将 `Route` 属性应用于控制器来定义。 |
| 是否有任何陷阱或限制？ | 复杂应用程序的路由配置可能变得难以管理。 |
| 是否有替代方案？ | 没有。路由系统是 ASP.NET Core 不可或缺的一部分。 |
| 自 MVC 5 以来是否有变化？ | 路由系统的工作方式与先前版本大致相同，但有一些变化以反映与 ASP.NET Core 平台的更紧密集成。 <br> • 基于约定的路由在 `Startup.cs` 文件中定义，而不是在现已过时的 `RouteConfig.cs` 文件中定义。 <br> • 路由类现在定义在 `Microsoft.AspNetCore.Routing` 命名空间中。 <br> • 如果应用程序中没有对应的控制器和操作方法，路由将不再匹配 URL（在 MVC 的先前版本中，路由可以匹配 URL，但仍然返回 `404 – Not Found` 错误）。 <br> • 基于约定的默认值、可选段和路由约束现在可以作为 URL 模式的一部分来表达，使用与基于属性的路由相同的语法。 <br> • 对静态文件（如图像、CSS 和 JavaScript）的请求现在由专用的中间件处理（如第 14 章所述）。 <br> 最后，路由系统实现方式的变化使得对路由进行单元测试变得困难。这一趋势始于 MVC 5 中引入基于属性的路由，但现在已无法将路由系统隔离出来进行单元测试。 |

表 15-2 总结了本章内容。

**表 15-2. 本章总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 在 URL 和操作方法之间建立映射 | 定义路由 | 1–10 |
| 允许省略 URL 段 | 为路由段定义默认值 | 11–13 |
| 匹配没有对应路由变量的 URL 段 | 定义静态段 | 14–17 |
| 将 URL 段传递给操作方法 | 定义自定义段变量 | 18–20 |
| 允许省略没有默认值的 URL 段 | 定义可选段 | 21–22 |
| 定义匹配任意数量 URL 段的路由 | 使用通配段 | 23–24 |
| 限制路由可以匹配的 URL | 应用路由约束 | 25–34 |
| 在控制器内定义路由 | 使用属性路由 | 35–39 |

## 准备示例项目

在本章中，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `UrlsAndRoutes` 的新 `Empty` 项目。我将所需的 NuGet 包添加到了 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 15-1 所示。我移除了本章不需要的部分。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    }
  },
  "tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  }
}
```

清单 15-1. 在 `project.json` 文件中添加包

清单 15-2 展示了 `Startup` 类，它配置了 NuGet 包提供的功能。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc();
        }
    }
}
```

清单 15-2. `Startup.cs` 文件的内容

## 创建模型类

本章的所有工作都围绕将请求 URL 匹配到操作方法展开。我需要的唯一模型类用于传递有关已选择处理请求的控制器和操作方法的详细信息。我创建了 `Models` 文件夹，并添加了一个名为 `Result.cs` 的类文件，用于定义清单 15-3 中所示的类。

```csharp
using System.Collections.Generic;

namespace UrlsAndRoutes.Models {
    public class Result {
        public string Controller { get; set; }
```

# 路由系统的工作原理

路由系统通过一组路由（routes）来实现其功能。这些路由共同构成了应用程序的 URL 模式（URL schema），即应用程序能够识别并响应的 URL 集合。

我们无需手动输入应用程序中所有需要支持的单个 URL。相反，每条路由都包含一个 URL 模式（URL pattern），该模式会与传入的 URL 进行比较。如果某个 URL 与模式匹配，路由系统就会使用该模式来处理这个 URL。以下是一个简单的入门 URL：

[`http://mysite.com/Admin/Index`](http://mysite.com/Admin/Index)

URL 可以分解为多个段（segments）。这些段是 URL 中除主机名和查询字符串之外的部分，由`/`字符分隔。在示例 URL 中，有两个段，如图 15-2 所示。

![A338050_6_En_15_Fig2_HTML.jpg](img/A338050_6_En_15_Fig2_HTML.jpg)

**图 15-2.** 示例 URL 中的段

第一个段包含单词`Admin`，第二个段包含单词`Index`。对人类而言，很明显第一个段与控制器（controller）相关，第二个段与操作（action）相关。但当然，我们需要使用路由系统能够理解的 URL 模式来表达这种关系。以下是一个匹配示例 URL 的 URL 模式：

```
{controller}/{action}
```

## 创建示例控制器

我需要一些简单的控制器来演示路由的工作原理。我创建了`Controllers`文件夹，并添加了一个名为`HomeController.cs`的类文件，其内容如清单 15-4 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(HomeController),
                Action = nameof(Index)
            });
    }
}
```

清单 15-4. Controllers 文件夹中 HomeController.cs 文件的内容

`Home`控制器定义的`Index`操作方法调用`View`方法来渲染一个名为`Result`的视图（我将在下一节中定义），并提供一个`Result`对象作为模型对象。模型对象的属性使用`nameof`函数设置，并将用于指示哪个控制器和操作方法已用于处理请求。

我遵循相同的模式，向`Controllers`文件夹添加了一个`CustomerController.cs`文件，并用它来定义清单 15-5 中所示的`Customer`控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });
        public ViewResult List() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(List)
            });
    }
}
```

清单 15-5. Controllers 文件夹中 CustomerController.cs 文件的内容

第三个也是最后一个控制器定义在一个名为`AdminController.cs`的文件中，我将其添加到了`Controllers`文件夹，如清单 15-6 所示。它遵循与其他控制器相同的模式。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class AdminController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(AdminController),
                Action = nameof(Index)
            });
    }
}
```

清单 15-6. Controllers 文件夹中 AdminController.cs 文件的内容

## 创建视图

我在上一节定义的所有操作方法中都指定了`Result`视图，这使我能够创建一个由所有控制器共享的视图。我创建了`Views/Shared`文件夹，并向其中添加了一个名为`Result.cshtml`的新视图，其内容如清单 15-7 所示。

```html
@model Result
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <title>Routing</title>
</head>
<body>
    <table>
        <tr><td>Controller:</td><td>@Model.Controller</td></tr>
        <tr><td>Action:</td><td>@Model.Action</td></tr>
        @foreach (string key in Model.Data.Keys) {
            <tr><td>@key :</td><td>@Model.Data[key]</td></tr>
        }
    </table>
</body>
</html>
```

清单 15-7. Result.cshtml 文件的内容

该视图包含一个表格，用于显示模型对象中的属性，该表格使用 Bootstrap 进行样式设置。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了`bower.json`文件，并将 Bootstrap 包添加到了`dependencies`部分，如清单 15-8 所示。

```json
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "3.3.6"
    }
}
```

清单 15-8. 在 bower.json 文件中添加 Bootstrap 包

最后的准备工作是在`Views`文件夹中创建`_ViewImports.cshtml`文件，该文件设置了内置的标签助手以便在 Razor 视图中使用，并导入了模型命名空间，如清单 15-9 所示。

```csharp
@using UrlsAndRoutes.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 15-9. Views 文件夹中 _ViewImports.cshtml 文件的内容

`Startup`类中的配置不包含任何关于 MVC 应如何将 HTTP 请求映射到控制器和操作方法的指令。当你启动应用程序时，你请求的任何 URL 都将导致`404 - Not Found`响应，如图 15-1 所示。

![A338050_6_En_15_Fig1_HTML.jpg](img/A338050_6_En_15_Fig1_HTML.jpg)

图 15-1. 运行示例应用程序

## 介绍 URL 模式

public string Action { get; set; }
public IDictionary Data { get; } = new Dictionary();
}
}

清单 15-3. Models 文件夹中 Result.cs 文件的内容

`Controller`和`Action`属性将用于指示请求是如何被处理的，而`Data`字典将用于存储路由系统生成的关于请求的其他详细信息。

在处理传入的 HTTP 请求时，路由系统的工作是将请求的 URL 与某个模式进行匹配，并从 URL 中提取模式中定义的段变量（segment variables）的值。

段变量使用花括号（`{`和`}`字符）表示。示例模式有两个段变量，名称分别为`controller`和`action`，因此`controller`段变量的值将是`Admin`，`action`段变量的值将是`Index`。

一个 MVC 应用程序通常会有多条路由，路由系统会将传入的 URL 与每条路由的 URL 模式进行比较，直到找到匹配项。默认情况下，一个模式会匹配任何具有正确段数量的 URL。例如，模式`{controller}/{action}`将匹配任何具有两个段的 URL，如表 15-3 所述。

表 15-3. 匹配 URL

| 请求 URL | 段变量 |
| --- | --- |
| [`http://mysite.com/Admin/Index`](http://mysite.com/Admin/Index) | `controller` = `Admin`, `action` = `Index` |
| [`http://mysite.com/Admin`](http://mysite.com/Admin) | 不匹配——段太少 |
| [`http://mysite.com/Admin/Index/Soccer`](http://mysite.com/Admin/Index/Soccer) | 不匹配——段太多 |

表 15-3 突出了 URL 模式的两个关键行为：

- **URL 模式对匹配的段数量是保守的。** 它们只匹配与模式具有相同段数量的 URL。你可以在表中的第二个和第三个示例中看到这一点。
- **URL 模式对匹配的段内容是宽松的。** 如果 URL 具有正确数量的段，无论段的内容是什么，模式都会为段变量提取每个段的值。

这些是默认行为，是理解 URL 模式如何工作的关键。我将在本章后面向你展示如何更改这些默认值。

## 创建并注册简单路由

一旦你心中有了 URL 模式，就可以用它来定义路由。路由在`Startup.cs`文件中定义，并作为参数传递给`UseMvc`方法，该方法用于在`Configure`方法中设置 MVC。清单 15-10 展示了一条基本路由，它将请求映射到示例应用程序中的控制器。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(name: "default", template: "{controller}/{action}");
            });
        }
    }
}
```

清单 15-10. 在`Startup.cs`文件中定义基本路由

路由是通过作为参数传递给`UseMvc`配置方法的 lambda 表达式创建的。该表达式接收一个实现了`IRouteBuilder`接口的对象（该接口位于`Microsoft.AspNetCore.Routing`命名空间中），路由通过`MapRoute`扩展方法定义。为了使路由更易于理解，约定在调用`MapRoute`方法时指定参数名称，这就是为什么我在清单中明确命名了`name`和`template`参数。`name`参数指定路由的名称，`template`参数用于定义模式。

> **提示：** 为路由命名是可选的，并且存在一种哲学观点认为，这样做会牺牲路由本应带来的清晰关注点分离。我将在第 16 章的“从特定路由生成 URL”一节中解释为什么这可能成为一个问题。

你可以通过启动示例应用程序来查看我对路由所做更改的效果。应用程序首次启动时没有变化——你仍然会看到 404 错误——但如果你导航到与`{controller}/{action}`模式匹配的 URL，你将看到如图 15-3 所示的结果，该图展示了导航到`/Admin/Index`的效果。

![A338050_6_En_15_Fig3_HTML.jpg](img/A338050_6_En_15_Fig3_HTML.jpg)

图 15-3. 使用简单路由进行导航

应用程序的根 URL 不起作用的原因是我添加到`Startup.cs`文件中的路由没有告诉 MVC 如何在请求的 URL 没有段时选择控制器类和操作方法。我将在下一节中修复这个问题。

## 定义默认值

当请求默认 URL 时，示例应用程序返回 404 消息，因为它与`Startup`类中定义的路由模式不匹配。由于默认 URL 中没有可以匹配路由模式定义的`controller`和`action`变量的段，因此路由系统不会进行匹配。

我之前解释过，URL 模式只会匹配具有指定段数量的 URL。更改此行为的一种方法是使用默认值（default values）。当 URL 不包含路由模式可以匹配的段时，就会应用默认值。清单 15-11 定义了一条使用默认值的路由。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller}/{action}",
                    defaults: new { action = "Index" });
            });
        }
    }
}
```

清单 15-11. 在`Startup.cs`文件中提供默认值

默认值作为匿名类型的属性提供，并作为`defaults`参数传递给`MapRoute`方法。在清单中，我为`action`变量提供了默认值`Index`。

这条路由将像以前一样匹配所有两个段的 URL。例如，如果请求 URL [`http://mydomain.com/Home/Index`](http://mydomain.com/Home/Index)，路由将提取`Home`作为`controller`的值，`Index`作为`action`的值。

但现在由于 `action` 段有了默认值，路由也会匹配单段 URL。处理单段 URL 时，路由系统会从 URL 中提取 `controller` 值，并使用 `action` 变量的默认值。这样一来，用户请求 `/Home` 时，MVC 将调用 `Home` 控制器的 `Index` 操作方法，如图 15-4 所示。

![A338050_6_En_15_Fig4_HTML.jpg](img/A338050_6_En_15_Fig4_HTML.jpg)

图 15-4. 使用默认操作

## 定义内联默认值

默认值也可以作为 URL 模式的一部分来表达，这是一种更简洁的路由定义方式，如清单 15-12 所示。内联语法只能用于为 URL 模式中的变量提供默认值，但正如你将学到的，能够在该模式之外提供默认值通常也很有用。因此，理解这两种表达默认值的方式都很有帮助。

```csharp
using Microsoft.AspNetCore.Builder;
```

# ASP.NET Core 路由配置详解

## 默认值配置

在 `Startup.cs` 文件中，我们可以定义内联默认值。

```csharp
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(

name: "default",

template: "{controller}/{action=Index}");

});

}

}

}
```

**清单 15-12. 在 `Startup.cs` 文件中定义内联默认值**

我可以更进一步，匹配完全不包含任何段变量的 URL，仅依靠默认值来标识操作和控制器。例如，清单 15-13 展示了如何通过为两个段提供默认值来映射应用程序的根 URL。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}");

});

}

}

}
```

**清单 15-13. 在 `Startup.cs` 文件中提供操作和控制器默认值**

通过为 `controller` 和 `action` 变量都提供默认值，该路由将匹配包含零个、一个或两个段的 URL，如表 15-4 所示。

**表 15-4. 匹配 URL**

| 段数 | 示例 | 映射结果 |
| --- | --- | --- |
| / | `controller` = `Home`, `action` = `Index` |
| /Customer | `controller` = `Customer`, `action` = `Index` |
| /Customer/List | `controller` = `Customer`, `action` = `List` |
| /Customer/List/All | 不匹配——段数过多 |

传入 URL 中包含的段越少，路由就越依赖默认值，直到完全不包含段的 URL 仅使用默认值进行匹配。

启动示例应用程序即可看到默认值的效果。当浏览器请求应用程序的根 URL 时，将使用 `controller` 和 `action` 段变量的默认值，这将使 MVC 调用 `Home` 控制器的 `Index` 操作方法，如图 15-5 所示。

![A338050_6_En_15_Fig5_HTML.jpg](img/A338050_6_En_15_Fig5_HTML.jpg)

**图 15-5. 使用默认值扩大路由范围**

## 使用静态 URL 段

URL 模式中的段并非都必须是变量。你也可以创建包含静态段的模式。假设应用程序需要匹配以 `Public` 为前缀的 URL，如下所示：

[`http://mydomain.com/Public/Home/Index`](http://mydomain.com/Public/Home/Index)

可以通过使用如清单 15-14 所示的 URL 模式来实现这一点。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}");

routes.MapRoute(name: "",

template: "Public/{controller=Home}/{action=Index}");

});

}

}

}
```

**清单 15-14. `Startup.cs` 文件中的静态段 URL 模式**

这个新模式只会匹配包含三个段的 URL，其中第一个段必须是 `Public`。另外两个段可以包含任意值，并用于 `controller` 和 `action` 变量。如果省略最后两个段，则会使用默认值。

你还可以创建包含同时具有静态和可变元素的段的 URL 模式，例如清单 15-15 中所示的模式。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute("", "X{controller}/{action}");

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}");

routes.MapRoute(name: "",

template: "Public/{controller=Home}/{action=Index}");

});

}

}

}
```

**清单 15-15. `Startup.cs` 文件中的混合段 URL 模式**

此路由中的模式匹配任何两段 URL，其中第一个段以字母 `X` 开头。`controller` 的值取自第一个段（不包括 `X`）。`action` 的值取自第二个段。如果你启动应用程序并导航到 `/XHome/Index`，就可以看到此路由的效果，结果如图 15-6 所示。

![A338050_6_En_15_Fig6_HTML.jpg](img/A338050_6_En_15_Fig6_HTML.jpg)

**图 15-6. 在单个段中混合静态和可变元素**

## 路由排序

在清单 15-15 中，我定义了一个新路由，并将其放在所有其他路由之前。我这样做是因为路由是按照定义的顺序应用的。`MapRoute` 方法会将路由添加到路由配置的末尾，这意味着路由通常按照定义的顺序应用。我说“通常”是因为有些方法可以在特定位置插入路由。我倾向于不使用这些方法，因为按照定义顺序应用路由可以使应用程序的路由理解起来更简单。

路由系统会尝试将传入的 URL 与最先定义的路由的 URL 模式进行匹配，只有在不匹配时才会继续匹配下一个路由。路由会按顺序依次尝试，直到找到匹配项或所有路由都已尝试完毕。因此，最具体的路由必须首先定义。我在清单 15-15 中添加的路由比其后面的路由更具体。假设我反转了路由的顺序，如下所示：

```csharp
...

routes.MapRoute("MyRoute", "{controller=Home}/{action=Index}");

routes.MapRoute("", "X{controller}/{action}");

...
```

那么第一个路由（匹配任何具有零个、一个或两个段的 URL）将始终被使用。而更具体的路由（现在排在第二位）将永远不会被匹配到。新路由会排除 URL 开头的`X`，但旧路由不会这样做。因此，像这样的 URL：

[`http://mydomain.com/XHome/Index`](http://mydomain.com/XHome/Index)

将被定向到一个名为`XHome`的控制器，假设应用程序中存在一个`XHomeController`类，并且它有一个名为`Index`的动作方法。

静态 URL 段和默认值可以组合使用，为特定 URL 创建别名。部署应用程序时，所使用的 URL 模式会与用户形成一种约定。如果后续重构应用程序，需要保留之前的 URL 格式，以便用户创建的任何 URL 收藏、宏或脚本能够继续工作。

假设之前有一个名为`Shop`的控制器，现在已被`Home`控制器取代。清单 15-16 展示了如何创建一条路由来保留旧的 URL 模式。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(name: "ShopSchema",
                                template: "Shop/{action}",
                                defaults: new { controller = "Home" });
                routes.MapRoute("", "X{controller}/{action}");
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}");
                routes.MapRoute(name: "",
                                template: "Public/{controller=Home}/{action=Index}");
            });
        }
    }
}
```

清单 15-16. 在 Startup.cs 文件中混合使用静态 URL 段和默认值

该路由匹配任何第一个段为`Shop`的两段式 URL。`action`值取自第二个 URL 段。URL 模式不包含`controller`的变量段，因此使用默认值。`defaults`参数提供了`controller`值，因为 URL 模式中没有可以应用该值的段。

结果是，对`Shop`控制器上某个动作的请求被转换为对`Home`控制器的请求。启动应用程序并导航到`/Shop/Index`URL，可以查看此路由的效果。如图 15-7 所示，新路由使 MVC 定位到`Home`控制器中的`Index`动作方法。

![A338050_6_En_15_Fig7_HTML.jpg](img/A338050_6_En_15_Fig7_HTML.jpg)

图 15-7. 创建别名以保留 URL 模式

我可以更进一步，为那些已被重构且不再存在于控制器中的动作方法创建别名。为此，我创建一个静态 URL，并提供`controller`和`action`值作为默认值，如清单 15-17 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(name: "ShopSchema2",
                                template: "Shop/OldAction",
                                defaults: new { controller = "Home", action = "Index" });
                routes.MapRoute(name: "ShopSchema",
                                template: "Shop/{action}",
                                defaults: new { controller = "Home" });
                routes.MapRoute("", "X{controller}/{action}");
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}");
                routes.MapRoute(name: "",
                                template: "Public/{controller=Home}/{action=Index}");
            });
        }
    }
}
```

清单 15-17. 在 Startup.cs 文件中为控制器和动作创建别名

请注意，新路由被首先定义，因为它比后续的路由更具体。例如，如果对`Shop/OldAction`的请求由下一个定义的路由处理，并且存在一个具有`OldAction`动作方法的控制器，那么得到的结果可能与我想要的不同。

### 定义自定义段变量

`controller`和`action`段变量在 MVC 应用程序中具有特殊含义，对应于将用于处理请求的控制器和操作方法。这些只是内置的段变量，也可以定义自定义段变量，如清单 15-18 所示。（我已从上一节中删除了现有路由，以便重新开始。）

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(name: "MyRoute",
                                template: "{controller=Home}/{action=Index}/{id=DefaultId}");
            });
        }
    }
}
```

清单 15-18. 在`Startup.cs`文件中定义 URL 模式中的附加变量

URL 模式定义了标准的`controller`和`action`变量，以及一个名为`id`的自定义变量。此路由将匹配任何零到三段 URL。第三段的内容将分配给`id`变量，如果没有第三段，则将使用默认值。

#### 注意

某些名称是保留的，不能用于自定义段变量名称。这些名称是`controller`、`action`和`area`。前两个的含义显而易见，我将在下一章中解释`area`。

`Controller`类（作为控制器的基类）定义了一个`RouteData`属性，该属性返回一个`Microsoft.AspNetCore.Routing.RouteData`对象，该对象提供有关路由系统以及当前请求如何被路由的详细信息。在控制器中，我可以通过使用`RouteData.Values`属性访问操作方法中的任何段变量，该属性返回一个包含段变量的字典。为了演示，我向`Home`控制器添加了一个名为`CustomVariable`的操作方法，如清单 15-19 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
```

# 使用自定义变量作为操作方法参数

使用`RouteData.Values`集合只是访问自定义路由变量的一种方式，另一种方式则更为优雅。如果操作方法定义的参数名称与 URL 模式变量匹配，MVC 会自动将从 URL 获取的值作为参数传递给操作方法。

在清单 15-18 中定义的路由中，自定义变量名为`id`。我可以修改`Home`控制器中的`CustomVariable`操作方法，使其包含一个同名参数，如清单 15-20 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(HomeController),
                Action = nameof(Index)
            });

        public ViewResult CustomVariable(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(CustomVariable),
            };
            r.Data["id"] = id;
            return View("Result", r);
        }
    }
}
```

当路由系统将 URL 与清单 15-18 中定义的路由匹配时，URL 中第三个段的值会被赋值给自定义变量`id`。MVC 会将段变量列表与操作方法参数列表进行比较，如果名称匹配，则将 URL 中的值传递给方法。

`id`参数的类型是`string`，但 MVC 会尝试将 URL 值转换为所使用的任何参数类型。如果操作方法将`id`参数声明为`int`或`DateTime`，那么它将接收从 URL 解析并转换为该类型实例的值。这是一个优雅且有用的特性，无需我自行处理转换。您可以通过启动应用程序并请求`/Home/CustomVariable/Hello`来查看操作方法参数的效果，结果如图 15-10 所示。如果省略第三个段，则操作方法将使用默认段值，该值也显示在图中。

![A338050_6_En_15_Fig10_HTML.jpg](img/A338050_6_En_15_Fig10_HTML.jpg)

**注意**

MVC 使用模型绑定功能将 URL 中包含的值转换为.NET 类型，并且模型绑定可以处理比本例中更复杂的情况。我将在第 26 章中描述模型绑定。

# 定义可选 URL 段

可选 URL 段是用户无需指定且未指定默认值的段。可选段通过在段名称后添加问号（`?`字符）来表示，如清单 15-21 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();

            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "MyRoute",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

无论是否提供了`id`段，此路由都会匹配 URL。表 15-5 展示了不同 URL 的匹配方式。

**表 15-5：使用可选段变量匹配 URL**

| 段 | 示例 URL | 映射到 |
| --- | --- | --- |
| `/` | | `controller` = `Home` `action` = `Index` |
| `/Customer` | | `controller` = `Customer` `action` = `Index` |
| `/Customer/List` | | `controller` = `Customer` `action` = `List` |
| `/Customer/List/All` | | `controller` = `Customer`，`action` = `List`，`id` = `All` |
| `/Customer/List/All/Delete` | | 无匹配——段数过多 |

从表中可以看出，只有当传入的 URL 中存在对应的段时，`id` 变量才会被添加到变量集合中。如果你需要知道用户是否为某个段变量提供了值，这个特性会非常有用。当可选段变量没有提供值时，对应参数的值将为 `null`。我已更新了 `Home` 控制器，使其在清单 15-22 中 `id` 段变量未提供值时能够做出响应。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(HomeController),
                Action = nameof(Index)
            });

        public ViewResult CustomVariable(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(CustomVariable),
            };
            r.Data["id"] = id ?? "";
            return View("Result", r);
        }
    }
}
```

清单 15-22. 在`HomeController.cs`文件中检查可选段变量

图 15-11 展示了启动应用程序并导航至 `/Home/CustomVariable` URL 的结果，该 URL 不包含 `id` 段变量的值。

![A338050_6_En_15_Fig11_HTML.jpg](img/A338050_6_En_15_Fig11_HTML.jpg)

图 15-11. 检测 URL 未包含可选段变量的值

## 理解默认路由配置

当你将 MVC 添加到 `Startup` 类时，可以使用 `UseMvcWithDefaultRoute` 方法。这只是一个用于设置最常见路由配置的便捷方法，等同于以下代码：

```csharp
...

app.UseMvc(routes => {

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}/{id?}");

});

...
```

此默认配置会匹配那些通过名称定位控制器类和动作方法的 URL，并带有一个可选的 `id` 段。如果缺少 `controller` 或 `action` 段，则会分别使用默认值来定位 `Home` 控制器和 `Index` 动作方法。

## 定义可变长度路由

另一种改变 URL 模式默认保守性的方法是接受可变数量的 URL 段。这允许你在单个路由中路由任意长度的 URL。你可以通过将其中一个段变量指定为通配符（catchall）来支持可变段，方法是在其前面加上星号（`*` 字符），如清单 15-23 所示。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(name: "MyRoute",

template: "{controller=Home}/{action=Index}/{id?}/{*catchall}");

});

}

}

}
```

清单 15-23. 在 `Startup.cs` 文件中指定通配符变量

我已扩展了上一个示例中的路由，添加了一个通配符段变量，我富有想象力地将其命名为 `catchall`。此路由现在将匹配任何 URL，无论它包含多少个段，也无论这些段的值是什么。前三个段分别用于设置 `controller`、`action` 和 `id` 变量的值。如果 URL 包含额外的段，它们将全部被分配给 `catchall` 变量，如表 15-6 所示。

表 15-6. 使用通配符段变量匹配 URL

| 段 | 示例 URL | 映射结果 |
| --- | --- | --- |
| `/` | `controller` = `Home`，`action` = `Index` |
| `/Customer` | `controller` = `Customer`，`action` = `Index` |
| `/Customer/List` | `controller` = `Customer`，`action` = `List` |
| `/Customer/List/All` | `controller` = `Customer`，`action` = `List`，`id` = `All` |
| `/Customer/List/All/Delete` | `controller` = `Customer`，`action` = `List`，`id` = `All`，`catchall` = `Delete` |
| `/Customer/List/All/Delete/Perm` | `controller` = `Customer`，`action` = `List`，`id` = `All`，`catchall` = `Delete/Perm` |

在清单 15-24 中，我更新了 `Customer` 控制器，使得 `List` 操作通过模型对象将 `catchall` 变量的值传递给视图。

```csharp
using Microsoft.AspNetCore.Mvc;

using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {

public class CustomerController : Controller {

public ViewResult Index() => View("Result",

new Result {

Controller = nameof(CustomerController),

Action = nameof(Index)

});

public ViewResult List(string id) {

Result r = new Result {

Controller = nameof(HomeController),

Action = nameof(List),

};

r.Data["id"] = id ?? "";

r.Data["catchall"] = RouteData.Values["catchall"];

return View("Result", r);

}

}

}
```

清单 15-24. 更新 `CustomerController.cs` 文件中的操作方法

要测试 `catchall` 段，请运行应用程序并请求以下 URL：

```
/Customer/List/Hello/1/2/3
```

此路由中的 URL 模式可以匹配的段数没有上限。图 15-12 展示了 `catchall` 段的效果。请注意，`catchall` 捕获的段以 `segment` `/` `segment` `/` `segment` 的形式呈现，并且由我负责处理该字符串以分解出各个段。

![A338050_6_En_15_Fig12_HTML.jpg](img/A338050_6_En_15_Fig12_HTML.jpg)

图 15-12. 使用 `catchall` 段

## 约束路由

在本章开头，我描述了 URL 模式在匹配 URL 段数量时是保守的，而在匹配段内容时则是宽松的。前面几节解释了控制保守程度的不同技术：使用默认值、可选变量等使路由匹配更多或更少的段。

现在，我们来看看如何控制匹配 URL 段内容时的宽松程度，即如何限制路由能够匹配的 URL 集合。清单 15-25 演示了如何使用一个简单的约束来限制路由匹配的 URL。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(name: "MyRoute",

template: "{controller=Home}/{action=Index}/{id:int?}");

});

}

}

}
```

清单 15-25. 在 `Startup.cs` 文件中约束路由

约束与段变量名之间用冒号（`:` 字符）分隔。清单中的约束是 `int`，它被应用于 `id` 段。这是一个内联约束的示例，它被定义为应用于单个段的 URL 模式的一部分：

```csharp
...

template: "{controller}/{action}/{id:int?}",
...
```

# 路由约束

## 使用约束匹配URL

`int` 约束仅允许 URL 模式匹配其值可以解析为 `integer` 类型的段。`id` 段是可选的，因此路由会匹配省略了 `id` 段的 URL，但如果该段存在，则其值必须为整数，如表 15-7 所总结。

表 15-7. 使用约束匹配 URL

| 示例 URL | 映射目标 |
| --- | --- |
| `/` | `controller` = `Home`，`action` = `Index`，`id` = `null` |
| `/Home/CustomVariable/Hello` | 无匹配——`id` 段无法解析为 `int` 值。 |
| `/Home/CustomVariable/1` | `controller` = `Home`，`action` = `CustomVariable`，`id` = `1` |
| `/Home/CustomVariable/1/2` | 无匹配——段过多 |

## 在URL模式外部指定约束

除了在 URL 模式中指定约束外，还可以在定义路由时，通过 `MapRoute` 方法的 `constraints` 参数在 URL 模式外部指定约束。如果你希望将 URL 模式与其约束分开，或者希望遵循早期 MVC 版本（不支持内联约束）的路由风格，这种技术会很有用。清单 15-26 展示了在 `id` 段变量上使用相同 `integer` 约束，但通过单独约束来表达的方式。使用此格式时，默认值也在外部表达。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "MyRoute",
                    template: "{controller}/{action}/{id?}",
                    defaults: new { controller = "Home", action = "Index" },
                    constraints: new { id = new IntRouteConstraint() });
            });
        }
    }
}
```

清单 15-26. 在 Startup.cs 文件中于 URL 模式外部表达约束

`MapRoute` 方法的 `constraints` 参数使用匿名类型定义，其属性名称对应于被约束的段变量。`Microsoft.AspNetCore.Routing.Constraints` 命名空间包含一组可用于定义单个约束的类。在清单 15-26 中，`constraints` 参数被配置为对 `id` 段使用 `IntRouteConstraint` 对象，产生了与清单 15-25 中所示内联约束相同的效果。

表 15-8 描述了 `Microsoft.AspNetCore.Routing.Constraints` 命名空间中的完整约束类集合，以及它们可应用于 URL 模式中单个段的内联等效项，其中一些将在后续章节中介绍。

表 15-8. 段级路由约束

| 内联约束 | 描述 | 类名 |
| --- | --- | --- |
| `alpha` | 匹配字母字符，不区分大小写（A–Z, a–z） | `AlphaRouteConstraint()` |
| `bool` | 匹配可解析为 `bool` 的值 | `BoolRouteConstraint()` |
| `datetime` | 匹配可解析为 `DateTime` 的值 | `DateTimeRouteConstraint()` |
| `decimal` | 匹配可解析为 `decimal` 的值 | `DecimalRouteConstraint()` |
| `double` | 匹配可解析为 `double` 的值 | `DoubleRouteConstraint()` |
| `float` | 匹配可解析为 `float` 的值 | `FloatRouteConstraint()` |
| `guid` | 匹配全局唯一标识符的值 | `GuidRouteConstraint()` |
| `int` | 匹配可解析为 `int` 的值 | `IntRouteConstraint()` |
| `length(len)` `length(min, max)` | 匹配具有指定字符数的值，或长度在 `min` 和 `max` 字符之间（含）的值 | `LengthRouteConstraint(len)` `LengthRouteConstraint(min, max)` |
| `long` | 匹配可解析为 `long` 的值 | `LongRouteConstraint()` |
| `maxlength(len)` | 匹配不超过 `len` 个字符的字符串 | `MaxLengthRouteConstraint(len)` |
| `max(val)` | 如果 `int` 值小于 `val`，则匹配该值 | `MaxRouteConstraint(val)` |
| `minlength(len)` | 匹配至少 `len` 个字符的字符串 | `MinLengthRouteConstraint(len)` |
| `min(val)` | 如果 `int` 值大于 `val`，则匹配该值 | `MinRouteConstraint(val)` |
| `range(min, max)` | 如果 `int` 值介于 `min` 和 `max` 之间（含），则匹配该值 | `RangeRouteConstraint(min, max)` |
| `regex(expr)` | 匹配正则表达式 | `RegexRouteConstraint(expr)` |

提示：你可以使用 MVC 提供的一组特性（例如 `HttpGet` 和 `HttpPost` 特性）来限制对操作方法（action method）的访问，仅允许使用特定 HTTP 动词（如 `GET` 或 `POST`）的请求。有关在控制器中使用这些特性处理表单的详细信息，请参见第 17 章，有关可用特性的完整列表，请参见第 20 章。

## 使用正则表达式约束路由

提供最大灵活性的约束是 `regex`，它使用正则表达式匹配段。在清单 15-27 中，我约束了控制器段，以限制其将匹配的 URL 范围。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "MyRoute",
                    template: "{controller:regex(^H.*)=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

清单 15-27. 在 Startup.cs 文件中使用正则表达式约束路由

我使用的约束限制了路由，使其仅匹配 `controller` 段以字母 `H` 开头的 URL。

注意

默认值在检查约束之前应用。因此，例如，如果我请求 URL `/`，则会应用 `controller` 的默认值 `Home`。然后检查约束，由于 `controller` 值以 `H` 开头，默认 URL 将匹配该路由。

正则表达式可以约束路由，使得只有 URL 段的特定值才会导致匹配。这是通过使用竖线（`|`）字符实现的，如清单 15-28 所示。（我将 URL 模式分成两行以便在页面上显示，在实际项目中你无需担心这一点。）

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "MyRoute",
                    template: "{controller:regex(^H.*)=Home}/"
                        + "{action:regex(^Index$|^About$)=Index}/{id?}");
            });
        }
    }
}
```

清单 15-28. 在 `Startup.cs` 文件中将路由约束到特定的段变量值集合

此约束将允许路由仅匹配 `action` 段值为 `Index` 或 `About` 的 URL。约束是共同应用的，因此对 `action` 变量值的限制与对 `controller` 变量值的限制相结合。这意味着清单 15-28 中的路由仅在 `controller` 变量以字母 `H` 开头且 `action` 变量为 `Index` 或 `About` 时匹配 URL。

## 使用类型和值约束

# 路由约束

大多数约束用于限制路由，使其仅匹配包含可转换为指定类型或具有特定格式的段的 URL。我在本节开头使用的 `int` 约束就是一个很好的例子：它仅在受约束段的值可以解析为 .NET `int` 值时匹配路由。

清单 15-29 演示了 `range` 约束的使用，该约束限制路由，使其仅在段值可以转换为 `int` 且介于指定值之间时匹配 URL。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "MyRoute",
                    template: "{controller=Home}/{action=Index}/{id:range(10,20)?}");
            });
        }
    }
}
```

清单 15-29. 在 `Startup.cs` 文件中基于类型和值约束段

此示例中的约束已应用于可选的 `id` 段。如果请求 URL 没有至少三个段，则忽略该约束。如果存在 `id` 段，则仅当段值可以转换为 `int` 且值介于 10 和 20 之间时，路由才会匹配 URL。`range` 约束是包含性的，这意味着值 10 和 20 被视为在范围内。

## 组合约束

如果需要对单个段应用多个约束，则可以将它们链接在一起，每个约束之间用冒号分隔，如清单 15-30 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "MyRoute",
                    template: "{controller=Home}/{action=Index}"
                        + "/{id:alpha:minlength(6)?}");
            });
        }
    }
}
```

清单 15-30. 在 `Startup.cs` 文件中组合内联约束

在此清单中，我将 `alpha` 和 `minlength` 约束都应用于 `id` 段。表示可选段的问号在所有约束之后应用。组合这些约束的效果是，路由仅在省略 `id` 段（因为它是可选的）或存在且包含至少六个字母字符时匹配 URL。

如果不使用内联约束，则必须使用 `Microsoft.AspNetCore.Routing.CompositeRouteConstraint` 类，该类允许将多个约束与匿名类型对象中的单个属性关联。清单 15-31 展示了我在清单 15-30 中使用的约束组合。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "MyRoute",
                    template: "{controller}/{action}/{id?}",
                    defaults: new { controller = "Home", action = "Index" },
                    constraints: new {
                        id = new CompositeRouteConstraint(
                            new IRouteConstraint[] {
                                new AlphaRouteConstraint(),
                                new MinLengthRouteConstraint(6)
                            })
                    });
            });
        }
    }
}
```

*清单 15-31. 在 Startup.cs 文件中组合独立约束*

`CompositeRouteConstraint`类的构造函数接受一个实现`IRouteConstraint`接口的对象枚举，该接口是定义路由约束的接口。路由系统仅在所有约束都满足时才允许路由匹配 URL。

## 定义自定义约束

如果标准约束不能满足需求，可以通过实现`IRouteConstraint`接口来定义自己的自定义约束，该接口定义在`Microsoft.AspNetCore.Routing`命名空间中。为了演示此功能，我向示例项目添加了一个`Infrastructure`文件夹，并创建了一个名为`WeekDayConstraint.cs`的新类文件，其内容如清单 15-32 所示。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System.Linq;

namespace UrlsAndRoutes.Infrastructure {
    public class WeekDayConstraint : IRouteConstraint {
        private static string[] Days = new[] { "mon", "tue", "wed", "thu",
            "fri", "sat", "sun" };

        public bool Match(HttpContext httpContext, IRouter route,
            string routeKey, RouteValueDictionary values,
            RouteDirection routeDirection) {
            return Days.Contains(values[routeKey]?.ToString().ToLowerInvariant());
        }
    }
}
```

*清单 15-32. Infrastructure 文件夹中 WeekDayConstraint.cs 文件的内容*

`IRouteConstraint`接口定义了`Match`方法，该方法被调用以允许约束决定请求是否应由路由匹配。`Match`方法的参数提供对来自客户端的请求、路由、被约束段的名称、从 URL 提取的段变量以及请求是检查传入还是传出 URL 的访问（我在第 16 章中解释传出 URL）。

在示例中，我使用`routeKey`参数从`values`参数中获取已应用约束的段变量的值，将其转换为小写字符串，并查看它是否与静态`Days`字段中定义的某一天匹配。清单 15-33 使用独立技术将新约束应用于示例路由。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(name: "MyRoute",
                    template: "{controller}/{action}/{id?}",
                    defaults: new { controller = "Home", action = "Index" },
                    constraints: new { id = new WeekDayConstraint() });
            });
        }
    }
}
```

*清单 15-33. 在 Startup.cs 文件中应用自定义约束*

此路由仅在 `id` 段缺失（例如 `/Customer/List`）或与约束类中定义的某一天匹配（例如 `/Customer/List/Fri`）时，才会匹配 URL。

## 定义内联自定义约束

设置一个可在内联中使用的自定义约束需要额外的配置步骤，如清单 15-34 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure(options =>
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(name: "MyRoute",
                    template: "{controller=Home}/{action=Index}/{id:weekday?}");
            });
        }
    }
}
```

在 `ConfigureService` 方法中，我配置了 `RouteOptions` 对象，该对象控制路由系统的某些行为。`ConstraintMap` 属性返回一个字典，用于将内联约束的名称转换为提供约束逻辑的 `IRouteConstraint` 实现类。我向该字典添加了一个新映射，以便可以在内联中将 `WeekDayConstraint` 类引用为 `weekday`，如下所示：

```csharp
...
template: "{controller=Home}/{action=Index}/{id:weekday?}",
...
```

约束的效果相同，但设置映射允许在内联中使用自定义类。

## 使用属性路由

本章到目前为止的所有示例都是使用一种称为基于约定的路由技术定义的。MVC 还支持一种称为属性路由的技术，其中路由通过直接应用于控制器类的 C# 属性来定义。在接下来的部分中，我将向您展示如何使用属性创建和配置路由，这些属性可以与前面示例中显示的基于约定的路由自由混合使用。

### 准备属性路由

当您在 `Startup.cs` 文件中调用 `UseMvc` 方法时，属性路由即被启用。MVC 会检查应用程序中的控制器类，找到任何具有路由属性的类，并为它们创建路由。

对于本章的这一部分，我已将示例应用程序恢复为“了解默认路由配置”侧边栏中描述的默认路由配置，如清单 15-35 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure(options =>
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
```

# 应用属性路由

`Route` 属性用于为单个控制器和操作指定路由。在清单 15-36 中，我将 `Route` 属性应用于 `CustomerController` 类。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {
        [Route("myroute")]
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });

        public ViewResult List(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(List),
            };
            r.Data["id"] = id ?? "";
            r.Data["catchall"] = RouteData.Values["catchall"];
            return View("Result", r);
        }
    }
}
```

`Route` 属性的工作原理是为其应用到的操作方法或控制器定义一条路由。在清单中，我将该属性应用于 `Index` 操作方法，并指定 `myroute` 作为应使用的路由。其效果是更改用于访问 `Customer` 控制器定义的操作方法的路由集合，如表 15-9 所述。

**表 15-9.** Customer 控制器的路由

| 路由 | 描述 |
| --- | --- |
| `/Customer/List` | 此 URL 目标为 `List` 操作方法，依赖于 `Startup.cs` 文件中的默认路由。 |
| `/myroute` | 此 URL 目标为 `Index` 操作方法。 |

有两点需要注意。第一点是，当您使用 `Route` 属性时，您提供的用于配置该属性的值用于定义一条完整路由，因此 `myroute` 成为到达 `Index` 操作方法的完整 URL。第二点需要注意的是，使用 `Route` 属性会阻止使用默认路由配置，因此无法再通过 `/Customer/Index` URL 到达 `Index` 操作方法。

# 更改操作方法的名称

为单个操作方法定义唯一路由在大多数应用程序中并不实用，但 `Route` 属性也可以更灵活地使用。在清单 15-37 中，我在路由中使用了特殊的 `[controller]` 标记来引用控制器，并设置了路由的基本部分。

**提示：** 您也可以使用 `ActionName` 属性更改操作的名称，我将在第 31 章中介绍。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {
        [Route("[controller]/MyAction")]
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });

        public ViewResult List(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(List),
            };
            r.Data["id"] = id ?? "";
            r.Data["catchall"] = RouteData.Values["catchall"];
            return View("Result", r);
        }
    }
}
```

在 `Route` 属性的参数中使用 `[controller]` 标记类似于使用 `nameof` 表达式，允许在不硬编码类名的情况下指定到控制器的路由。表 15-10 描述了清单 15-37 中属性的效果。

**表 15-10.** Customer 控制器的路由

| 路由 | 描述 |
| --- | --- |
| `/Customer/List` | 此 URL 目标为 `List` 操作方法。 |
| `/Customer/MyAction` | 此 URL 目标为 `Index` 操作方法。 |

# 创建更复杂的路由

`Route` 属性也可以应用于控制器类，从而定义路由的结构，如清单 15-38 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    [Route("app/[controller]/actions/[action]/{id?}")]
    public class CustomerController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });

        public ViewResult List(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(List),
            };
            r.Data["id"] = id ?? "";
            r.Data["catchall"] = RouteData.Values["catchall"];
            return View("Result", r);
        }
    }
}
```

**清单 15-38.** 在 `CustomerController.cs` 文件中将 Route 特性应用于控制器

此路由定义了静态段和变量段的混合，并使用 `[controller]` 和 `[action]` 标记来引用控制器类和操作方法名称。表 15-11 展示了该路由的效果。

**表 15-11.** Customer 控制器的路由

| 路由 | 描述 |
| --- | --- |
| `app/customer/actions/index` | 此 URL 定位到 `Index` 操作方法。 |
| `app/customer/actions/index/myid` | 此 URL 定位到 `Index` 操作方法，并将可选的 `id` 段设置为 `myid`。 |
| `app/customer/actions/list` | 此 URL 定位到 `List` 操作方法。 |
| `app/customer/actions/list/myid` | 此 URL 定位到 `List` 操作方法，并将可选的 `id` 段设置为 `myid`。 |

# 应用路由约束

使用特性定义的路由可以像在 `Startup.cs` 文件中定义的路由一样进行约束，使用与基于约定的路由相同的内联技术。在清单 15-39 中，我将本章前面创建的自定义约束应用于使用 `Route` 特性定义的可选 `id` 段。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {
    [Route("app/[controller]/actions/[action]/{id:weekday?}")]
    public class CustomerController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });

        public ViewResult List(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(List),
            };
            r.Data["id"] = id ?? "";
            r.Data["catchall"] = RouteData.Values["catchall"];
            return View("Result", r);
        }
    }
}
```

# 16. 高级路由特性

在上一章中，我向你展示了如何使用路由系统处理传入的 URL，但这只是故事的一部分。你还需要能够使用你的 URL 模式生成可以嵌入到视图中的传出 URL，以便用户可以点击链接并提交表单回你的应用程序，从而定位到正确的控制器和操作。

在本章中，我将向你展示生成传出 URL 的不同技术，如何通过替换标准 MVC 路由实现类来自定义路由系统，以及如何使用 MVC 区域功能，该功能允许你将大型和复杂的 MVC 应用程序分解为可管理的模块。在本章的最后，我将提供一些关于 MVC 应用程序中 URL 模式的最佳实践建议。表 16-1 将高级路由特性置于上下文中。

**表 16-1.** 高级路由特性上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 路由系统提供的功能不仅仅是匹配 HTTP 请求的 URL。它还支持在视图中生成 URL，用自定义类替换内置的路由功能，以及将应用程序结构化为独立的区域。 |
| 为什么它有用？ | 每个功能都有不同的用途。能够生成 URL 使得更改 URL 模式变得容易，而无需更新所有视图；能够使用自定义类使得路由系统可以根据你的需求进行定制；能够结构化应用程序使得构建复杂项目更加容易。 |
| 如何使用它？ | 详见本章各节。 |
| 是否有任何陷阱或限制？ | 复杂应用程序的路由配置可能变得难以管理。 |
| 是否有任何替代方案？ | 没有。路由系统是 ASP.NET 不可或缺的一部分。 |
| 自 MVC 5 以来是否有变化？ | 除了第 15 章描述的基本变化外，更高级的功能也发生了以下变化：<br> • 自定义路由类实现 `IRouter` 接口，而不是派生自早期 MVC 版本中使用的 `RouteBase` 类。<br> • 实现路由的类现在负责提供用于处理请求以生成响应的委托，而不仅仅是匹配 URL。<br> • 使用区域时，除非控制器已使用 `Area` 特性进行装饰，否则假定控制器位于应用程序的主部分，即使类文件是在区域的 `Controllers` 文件夹中创建的。 |

表 16-2 总结了本章内容。

**表 16-2.** 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 生成带有 URL 的锚点元素 | 使用 `asp-action` 和 `asp-controller` 特性 | 1–5 |
| 为路由段提供值 | 使用带有 `asp-route-` 前缀的特性 | 6–7 |
| 生成完全限定的 URL | 使用 `asp-procotol`、`asp-host` 和 `asp-fragment` 特性 | 8 |
| 选择路由以生成 URL | 使用 `asp-route` 特性 | 9–10 |
| 生成不带 HTML 元素的 URL | 在视图或操作方法中使用 `Url.Action` 辅助方法 | 11–12 |
| 自定义路由系统 | 使用 `Startup` 类中的 `Configure` 方法 | 13 |
| 创建自定义路由类 | 实现 `IRouter` 接口 | 14–21 |
| 将应用程序分解为功能区域 | 创建区域并使用 `Area` 特性 | 22–28 |

## 准备示例项目

我将继续使用上一章中的 `UrlsAndRoutes` 项目。唯一需要的更改是在 `Startup` 类中，我将 `UseMvcWithDefaultRoute` 方法替换为具有相同效果的显式路由，如清单 16-1 所示。

> **提示：** 如果你不想重新创建示例，可以从 Apress.com 下载每章的 Visual Studio 项目。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure(options =>
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

**列表 16-1.** 修改 `Startup.cs` 文件中的路由配置

启动应用程序后，浏览器将请求默认 URL，该 URL 会被发送到 `Home` 控制器的 `Index` 操作，如图 16-1 所示。

![A338050_6_En_16_Fig1_HTML.jpg](img/A338050_6_En_16_Fig1_HTML.jpg)

**图 16-1.** 运行示例应用程序

## 在视图中生成出站 URL

在几乎每个 MVC 应用程序中，你都需要允许用户从一个视图导航到另一个视图，这通常依赖于在第一个视图中包含一个链接，该链接指向生成第二个视图的操作方法。很容易想到直接添加一个静态的 `a` 元素（称为锚点元素），并将其 `href` 属性指向操作方法，如下所示：

```html
<a href="/Home/CustomVariable">这是一个出站 URL</a>
```

假设应用程序使用默认的路由配置，这个 HTML 元素将创建一个指向 `Home` 控制器上 `CustomVariable` 操作方法的链接。像这样手动定义的 URL 创建起来快速简单，但也极其危险——当你更改应用程序的 URL 方案时，所有硬编码的 URL 都会失效。随后你必须在应用程序的所有视图中逐一查找并更新所有对控制器和操作方法的引用，这个过程既繁琐又容易出错，且难以测试。更好的替代方案是使用路由系统生成出站 URL，这能确保 URL 方案被动态地用于生成 URL，并且能够保证反映应用程序的 URL 方案。

### 生成出站链接

在视图中生成出站 URL 的最简单方法是使用锚点标记帮助器，它会为 HTML 的 `a` 元素生成 `href` 属性，如列表 16-2 所示，该列表展示了我对 `/Views/Shared/Result.cshtml` 视图所做的添加。

> **提示：** 我将在第 23 章详细解释标记帮助器的工作原理。

```html
@model Result
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
```

Action = nameof(List),
};

r.Data["id"] = id ?? "";
r.Data["catchall"] = RouteData.Values["catchall"];
return View("Result", r);
}
}
}
```

**清单 15-39.** 在 `CustomerController.cs` 文件中约束路由

你可以使用表 15-8 中描述的所有约束，或者如清单所示，使用已向 `RouteOptions` 服务注册的自定义约束。可以通过将多个约束链接在一起并用冒号分隔来应用它们。

## 本章小结

在本章中，我深入探讨了路由系统。你已经了解了如何通过约定或特性来定义路由。你已经了解了传入的 URL 是如何被匹配和处理的，以及如何通过更改 URL 段的匹配方式、使用默认值和可选段来自定义路由。我还向你展示了如何使用内置约束和自定义约束类来约束路由，以缩小它们匹配的请求范围。

在下一章中，我将向你展示如何在视图中从路由生成传出 URL，以及如何使用区域功能，该功能依赖于路由系统，可用于管理大型和复杂的 MVC 应用程序。

# 路由

```html
<title>路由</title>

</head>

<body>

    <table>

        <tr><th>控制器：</th><td>@Model.Controller</td></tr>

        <tr><th>操作：</th><td>@Model.Action</td></tr>

        @foreach (string key in Model.Data.Keys) {

            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>

        }

    </table>

    <a asp-action="CustomVariable">这是一个出站 URL</a>

</body>

</html>
```

### 列表 16-2. 在 `Result.cshtml` 文件中使用锚点标记帮助器

`asp-action` 属性用于指定 `href` 属性中的 URL 应指向的操作方法名称。启动应用程序即可看到结果，如图 16-2 所示。

![A338050_6_En_16_Fig2_HTML.jpg](img/A338050_6_En_16_Fig2_HTML.jpg)

### 图 16-2. 使用标记帮助器生成链接

标记帮助器使用当前的路由配置来设置 `a` 元素的 `href` 属性。如果你检查发送到浏览器的 HTML，会发现它包含以下元素：

```html
<a href="/Home/CustomVariable">这是一个出站 URL</a>
```

这看起来似乎费了很大劲才重新创建了我之前展示的手动定义的 URL，但这种方法的好处在于它能自动响应路由配置的变化。为了演示这一点，我在 `Startup.cs` 文件中添加了一条新路由，如列表 16-3 所示。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.AspNetCore.Routing.Constraints;

using Microsoft.AspNetCore.Routing;

using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {

    public class Startup {

        public void ConfigureServices(IServiceCollection services) {

            services.Configure(options =>

                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));

            services.AddMvc();

        }

        public void Configure(IApplicationBuilder app) {

            app.UseStatusCodePages();

            app.UseDeveloperExceptionPage();

            app.UseStaticFiles();

            app.UseMvc(routes => {

                routes.MapRoute(

                    name: "NewRoute",

                    template: "App/Do{action}",

                    defaults: new { controller = "Home" });

                routes.MapRoute(

                    name: "default",

                    template: "{controller=Home}/{action=Index}/{id?}");

            });

        }

    }

}
```

### 列表 16-3. 向 `Startup.cs` 文件添加路由

新路由更改了针对 `Home` 控制器的请求的 URL 方案。启动应用程序后，你会看到这一变化反映在 `ActionLink` HTML 帮助器方法生成的 HTML 中，如下所示：

```html
<a href="/App/DoCustomVariable">这是一个出站 URL</a>
```

使用标记帮助器生成链接解决了一个重要的维护问题。我可以更改路由方案，而视图中的出站链接会自动反映这一变化，无需手动编辑应用程序中的视图。

当你点击链接时，出站 URL 会被用来创建一个入站 HTTP 请求，然后相同的路由会被用来定位处理该请求的操作方法和控制器，如图 16-3 所示。

![A338050_6_En_16_Fig3_HTML.jpg](img/A338050_6_En_16_Fig3_HTML.jpg)

### 图 16-3. 点击链接的效果是将出站 URL 变为入站请求

## 理解出站 URL 路由匹配

你已经看到，更改定义 URL 方案的路由会如何改变出站 URL 的生成方式。应用程序通常会定义多条路由，理解它们如何被选中用于 URL 生成非常重要。路由系统按照路由定义的顺序进行处理，依次检查每条路由是否匹配，这需要满足以下三个条件：

*   URL 模式中定义的每个段变量都必须有可用的值。为了找到每个段变量的值，路由系统首先查看你提供的值（使用匿名类型的属性），然后查看当前请求的变量值，最后查看路由中定义的默认值。（我将在本章后面部分回到这些值的第二个来源。）
*   为段变量提供的任何值都不能与路由中定义的仅默认变量冲突。这些变量是已提供默认值但未出现在 URL 模式中的变量。例如，在以下路由定义中，`myVar` 是一个仅默认变量：

```csharp
routes.MapRoute("MyRoute", "{controller}/{action}",

    new { myVar = "true" });
```

要使此路由匹配，我必须注意不要为 `myVar` 提供值，或者确保提供的值与默认值一致。

*   所有段变量的值必须满足路由约束。有关不同类型约束的示例，请参阅上一章中的“约束路由”部分。

需要明确的是，路由系统不会试图找到提供最佳匹配的路由。它只找到第一个匹配的路由，然后使用该路由生成 URL；后续的所有路由都会被忽略。因此，你应该首先定义最具体的路由。检查出站 URL 的生成非常重要。如果你尝试生成一个找不到匹配路由的 URL，将会创建一个包含空 `href` 属性的链接，如下所示：

```html
<a href="">这是一个出站 URL</a>
```

链接在视图中会正常渲染，但用户点击时无法按预期工作。如果你只生成 URL（本章稍后会介绍具体方法），结果将是 `null`，在视图中会渲染为空字符串。你可以通过使用命名路由来对路由匹配进行一定程度的控制。详情请参阅本章后面的“从特定路由生成 URL”一节。

## 定位其他控制器

当你在 `a` 元素上指定 `asp-action` 属性时，标签助手会假定你要定位到与渲染当前视图的控制器相同的控制器中的某个操作。要创建指向不同控制器的出站 URL，你可以使用 `asp-controller` 属性，如清单 16-4 所示。

```html
@model Result

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Routing</title>

</head>

<body>

    <table>

        <tr><th>Controller:</th><td>@Model.Controller</td></tr>

        <tr><th>Action:</th><td>@Model.Action</td></tr>

        @foreach (string key in Model.Data.Keys) {

            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>

        }

    </table>

    <a asp-controller="Admin" asp-action="Index">This is an outgoing URL</a>

</body>

</html>
```

### 清单 16-4. 在 `Result.cshtml` 文件中定位不同的控制器

当你渲染视图时，会看到生成了以下 HTML：

```html
<a href="/Admin/Index">This is an outgoing URL</a>
```

## 标签助手与路由系统

<a href="/Admin">This targets another controller</a>

针对 `Admin` 控制器上 `Index` 操作方法的 URL 请求，已被标签助手表示为 `/Admin`。路由系统知道应用程序中定义的路由会默认使用 `Index` 操作方法，因此可以省略不必要的段。

路由系统在确定如何定位给定操作方法时，会包含那些使用 `Route` 属性定义的路由。在清单 16-5 中，`asp-controller` 属性定位到了 `Customer` 控制器中的 `Index` 操作，而该控制器在第 15 章中应用了 `Route` 属性。

```cshtml
@model Result

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Routing</title>

</head>

<body>

    <table>

        <tr><th>Controller:</th><td>@Model.Controller</td></tr>

        <tr><th>Action:</th><td>@Model.Action</td></tr>

        @foreach (string key in Model.Data.Keys) {

            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>

        }

    </table>

    <a asp-controller="Customer" asp-action="Index">This is an outgoing URL</a>

</body>

</html>
```

清单 16-5. 在 `Result.cshtml` 文件中定位使用了 `Route` 属性的操作

生成的链接如下：

```html
<a href="/app/Customer/actions/Index">This is an outgoing URL</a>
```

这对应于我在第 15 章中应用于 `Customer` 控制器的 `Route` 属性：

```csharp
...

[Route("app/[controller]/actions/[action]/{id:weekday?}")]

public class CustomerController : Controller {

...

}
```

## 传递额外值

你可以通过定义名称以 `asp-route-` 开头、后跟段名称的属性，来向路由系统传递段变量的值。例如，`asp-route-id` 用于设置 `id` 段的值，如清单 16-6 所示。

```cshtml
@model Result

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Routing</title>

</head>

<body>

    <table>

        <tr><th>Controller:</th><td>@Model.Controller</td></tr>

        <tr><th>Action:</th><td>@Model.Action</td></tr>

        @foreach (string key in Model.Data.Keys) {

            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>

        }

    </table>

    <a asp-controller="Home" asp-action="Index" asp-route-id="Hello">This is an outgoing URL</a>

</body>

</html>
```

清单 16-6. 在 `Result.cshtml` 文件中为段变量提供值

我为名为 `id` 的段变量提供了一个值。如果应用程序使用清单 16-3 中所示的路由，则视图中将渲染出以下 HTML：

```html
<a href="/Home/Index?Id=Hello">This is an outgoing URL</a>
```

请注意，段值已作为查询字符串的一部分添加，以适配路由描述的 URL 模式。这是因为该路由中没有与 `id` 对应的段变量。为了解决这个问题，我编辑了 `Startup.cs` 文件中的路由，只保留了一个确实包含 `id` 段的路由，如清单 16-7 所示。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.AspNetCore.Routing.Constraints;

using Microsoft.AspNetCore.Routing;

using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {

    public class Startup {

        public void ConfigureServices(IServiceCollection services) {

            services.Configure<RouteOptions>(options =>

                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));

            services.AddMvc();

        }

        public void Configure(IApplicationBuilder app) {

            app.UseStatusCodePages();

            app.UseDeveloperExceptionPage();

            app.UseStaticFiles();

            app.UseMvc(routes => {

                //routes.MapRoute(

                //    name: "NewRoute",

                //    template: "App/Do{action}",

                //    defaults: new { controller = "Home" });

                routes.MapRoute(

                    name: "default",

                    template: "{controller=Home}/{action=Index}/{id?}");

            });

        }

    }

}
```

清单 16-7. 编辑 `Startup.cs` 文件中的路由

再次运行应用程序，你会看到标签助手生成了以下 HTML 元素，其中 `id` 属性的值作为 URL 段包含在内：

```html
<a href="/Home/Index/Hello">This is an outgoing URL</a>
```

## 理解段变量重用

当我描述出站 URL 的路由匹配方式时，我解释过，在尝试为路由 URL 模式中的每个段变量查找值时，路由系统会查看当前请求中的值。这种行为让许多程序员感到困惑，并可能导致长时间的调试。

假设应用程序只有一条路由，如下所示：

```csharp
...

app.UseMvc(routes => {

    routes.MapRoute(name: "MyRoute",

        template: "{controller}/{action}/{color}/{page}");

});

...
```

现在假设用户当前位于 URL `/Home/Index/Red/100`，并且我渲染了一个如下所示的链接：

```cshtml
...

<a asp-controller="Home" asp-action="Index" asp-route-page="5">This is an outgoing URL</a>

...
```

你可能认为路由系统无法匹配该路由，因为我没有为 `color` 段变量提供值，并且也没有定义默认值。然而，你错了。路由系统会匹配我定义的路由。它将生成以下 HTML：

```html
...
```

<a href="/Home/Index/Red/5">This is an outgoing URL</a>

...

路由系统非常渴望匹配到一条路由，以至于在生成出站 URL 时，它会重用来自入站 URL 的段变量值。在这个例子中，由于我假设的用户起始 URL，`color` 变量最终得到了值 `Red`。

这并不是最后的手段。路由系统会将其作为常规路由评估的一部分来应用此技术，即使后续存在一条无需重用当前请求中的值即可匹配的路由。

我强烈建议你不要依赖这种行为，而应该为 URL 模式中的所有段变量提供值。依赖这种行为不仅会使你的代码更难阅读，而且你最终会假设用户发出请求的顺序，这在你的应用程序进入维护阶段时最终会给你带来麻烦。

## 生成完全限定的 URL

到目前为止生成的所有链接都包含相对 URL，但锚元素标签助手也可以生成完全限定的 URL，如清单 16-8 所示。

```
@model Result

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Routing</title>

</head>

<body>

    <table>

        <tr><th>Controller:</th><td>@Model.Controller</td></tr>

        <tr><th>Action:</th><td>@Model.Action</td></tr>

        @foreach (string key in Model.Data.Keys) {

            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>

        }

    </table>

    <a asp-controller="Home" asp-action="Index" asp-protocol="https" asp-host="myserver.mydomain.com" asp-fragment="myFragment">This is an outgoing URL</a>

</body>

</html>
```

清单 16-8. 在 `Result.cshtml` 文件中生成完全限定的 URL

`asp-protocol`、`asp-host` 和 `asp-fragment` 属性用于指定协议（清单中的 `https`）、服务器名称（`myserver.mydomain.com`）和 URL 片段（`myFragment`）。这些值与路由系统的输出相结合，生成一个完全限定的 URL，你可以通过运行应用程序并检查发送到浏览器的 HTML 来看到它。

```
<a href="https://myserver.mydomain.com/Home/Index#myFragment">This is an outgoing URL</a>
```

使用完全限定的 URL 时请务必小心，因为它们会与应用程序基础结构产生依赖关系；当基础结构发生变化时，您必须记得对 MVC 视图进行相应的修改。

## 从特定路由生成 URL

在前面的示例中，路由系统会选择用于生成 URL 的路由。如果必须以特定格式生成 URL，那么您可以指定用于生成传出 URL 的路由。为了演示其工作原理，我在 `Startup.cs` 文件中添加了一条新路由，使得示例应用程序中有两条路由，如清单 16-9 所示。

```
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.AspNetCore.Routing.Constraints;

using Microsoft.AspNetCore.Routing;

using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.Configure(options =>

options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}/{id?}");

routes.MapRoute(

name: "out",

template: "outbound/{controller=Home}/{action=Index}");

});

}

}

}
```

清单 16-10 所示的视图包含两个锚点元素，每个元素都指定了相同的控制器和操作。不同之处在于，第二个元素使用了 `asp-route` 标签助手属性来指定应使用 `out` 路由生成 `href` 属性的 URL。

```
@model Result

@{ Layout = null; }

Routing

Controller:@Model.Controller

Action:@Model.Action

@foreach (string key in Model.Data.Keys) {

@key :@Model.Data[key]

}

This is an outgoing URL

This is an outgoing URL
```

`asp-route` 属性只能在缺少 `asp-controller` 和 `asp-action` 属性时使用，这意味着您只能为导致视图被渲染的控制器和操作选择特定路由。如果您运行示例并请求 `/Home/CustomVariable` URL，您将看到路由生成的两个不同 URL。

```
This is an outgoing URL

This is an outgoing URL
```

## 反对使用命名路由的理由

依赖路由名称来生成传出 URL 的问题在于，这样做打破了关注点分离，而关注点分离是 MVC 设计模式的核心。在视图或操作方法中生成链接或 URL 时，我希望专注于用户将被导向的操作和控制器，而不是将要使用的 URL 格式。将不同路由的知识引入视图或控制器，会创建本可避免的依赖关系。在我自己的项目中，我倾向于避免为路由命名（通过为 `name` 参数指定 `null`），并更喜欢使用代码注释来提醒自己每条路由的用途。

## 生成 URL（而非链接）

标签助手的局限性在于它们转换 HTML 元素，如果您需要为应用程序生成不带周围 HTML 的 URL，则无法轻易地重新利用它们。

MVC 提供了一个辅助类，可用于直接创建 URL，可通过 `Url.Action` 方法访问，如清单 16-11 所示。

```
@model Result

@{ Layout = null; }

Routing

Controller:@Model.Controller

Action:@Model.Action

@foreach (string key in Model.Data.Keys) {

@key :@Model.Data[key]

}

URL: @Url.Action("CustomVariable", "Home", new { id = 100 })
```

`Url.Action` 方法的参数指定了操作方法、控制器以及任何段变量的值。清单 16-11 中添加的内容会生成以下输出：

```
URL: /Home/CustomVariable/100
```

## 在操作方法中生成 URL

`Url.Action` 方法也可以在操作方法中使用，以在 C# 代码中创建 URL。在清单 16-12 中，我修改了 `Home` 控制器的一个操作方法，以使用 `Url.Action` 生成 URL。

```
using Microsoft.AspNetCore.Mvc;

using UrlsAndRoutes.Models;

namespace UrlsAndRoutes.Controllers {

public class HomeController : Controller {

public ViewResult Index() => View("Result",

new Result {

# 配置路由系统

## 自定义路由系统

您已经看到了路由系统是多么灵活和可配置，但如果它不能满足您的需求，您可以自定义其行为。在本节中，我将向您展示实现此目的的不同方法。

### 更改路由系统配置

在第 15 章中，我向您展示了如何在 `Startup.cs` 文件中配置 `RouteOptions` 对象以设置自定义路由约束。`RouteOptions` 对象也用于配置一些路由功能，使用表 16-3 中描述的属性。

| 名称 | 描述 |
| --- | --- |
| `AppendTrailingSlash` | 当此 `bool` 属性为 `true` 时，它会在路由系统生成的 URL 后追加一个尾部斜杠。默认值为 `false`。 |
| `LowercaseUrls` | 当此 `bool` 属性为 `true` 时，如果控制器、操作或段值包含大写字符，它会将 URL 转换为小写。默认值为 `false`。 |

在清单 16-13 中，我在 `Startup.cs` 文件中添加了语句，以设置表 16-3 中描述的两个配置属性。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure<RouteOptions>(options => {
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint));
                options.LowercaseUrls = true;
                options.AppendTrailingSlash = true;
            });
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
                routes.MapRoute(
                    name: "out",
                    template: "outbound/{controller=Home}/{action=Index}");
            });
        }
    }
}
```

如果您运行应用程序并检查路由系统生成的 URL，您将看到更改配置属性后，URL 全部变为小写并追加了尾部斜杠，如图 16-5 所示。

## 创建自定义路由类

如果你不喜欢路由系统匹配 URL 的方式，或者需要为应用程序实现特定功能，你可以创建自己的路由类并使用它们来处理 URL。ASP.NET 提供了 `Microsoft.AspNetCore.Routing.IRouter` 接口，你可以通过实现该接口来创建自定义路由。以下是 `IRouter` 接口的定义：

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Routing {
    public interface IRouter {
        Task RouteAsync(RouteContext context);
        VirtualPathData GetVirtualPath(VirtualPathContext context);
    }
}
```

要创建自定义路由，你需要实现 `RouteAsync` 方法来处理传入请求，并在需要生成传出 URL 时实现 `GetVirtualPath` 方法。

为了演示，我将创建一个自定义路由类来处理旧版 URL 请求。假设我已将现有应用程序迁移到 MVC，但有些用户已将迁移前的 URL 添加为书签，或将其硬编码到脚本中。我仍然希望支持这些旧 URL。虽然可以使用常规路由系统来处理，但这个问题为本节提供了一个很好的示例。

## 路由传入 URL

为了理解自定义路由的工作原理，我将首先创建一个完全自行处理请求所有方面的路由，而不使用控制器和视图。我在 `Infrastructure` 文件夹中创建了一个名为 `LegacyRoute.cs` 的类文件，并用它实现了 `IRouter` 接口，如清单 16-14 所示。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace UrlsAndRoutes.Infrastructure {
    public class LegacyRoute : IRouter {
        private string[] urls;

        public LegacyRoute(params string[] targetUrls) {
            this.urls = targetUrls;
        }

        public Task RouteAsync(RouteContext context) {
            string requestedUrl = context.HttpContext.Request.Path
                .Value.TrimEnd('/');
            if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {
                context.Handler = async ctx => {
                    byte[] bytes = Encoding.ASCII.GetBytes($"URL: {requestedUrl}");
                    HttpResponse response = ctx.Response;
                    await response.Body.WriteAsync(bytes, 0, bytes.Length);
                };
            }
            return Task.CompletedTask;
        }

        public VirtualPathData GetVirtualPath(VirtualPathContext context) {
            return null;
        }
    }
}
```

`LegacyRoute` 类实现了 `IRouter` 接口，但仅定义了 `RouteAsync` 方法的代码，该方法用于处理传入请求；我稍后会添加对传出 URL 的支持。

`RouteAsync` 方法中只有几条语句，但它们依赖许多重要的 ASP.NET 类型来完成工作。最好从方法签名开始理解。

```csharp
...
public async Task RouteAsync(RouteContext context) {
    ...
}
```

如果您运行示例并请求 `/Home/CustomVariable` URL，您将看到表格中有一行显示了该 URL，如图 16-4 所示。

![A338050_6_En_16_Fig4_HTML.jpg](img/A338050_6_En_16_Fig4_HTML.jpg)

# `RouteAsync` 方法与自定义路由

`RouteAsync` 方法负责评估请求是否可以被处理，如果可以，则管理从生成响应到发送回客户端的整个过程。此过程是异步执行的，这就是 `RouteAsync` 方法返回 `Task` 的原因。

`RouteAsync` 方法被调用时带有一个 `RouteContext` 参数，该参数提供了对请求已知的所有信息的访问，并提供了将响应发送回客户端所需的功能。`RouteContext` 类定义在 `Microsoft.AspNetCore.Routing` 命名空间中，并定义了表 16-4 中所示的三个属性。

**表 16-4.** `RouteContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `RouteData` | 此属性返回一个 `Microsoft.AspNetCore.Routing.RouteData` 对象。在编写依赖 MVC 功能的自定义路由时（如下一节所述），此对象用于定义将处理请求的控制器、操作方法以及参数。 |
| `HttpContext` | 此属性返回一个 `Microsoft.AspNetCore.Http.HttpContext` 对象，该对象提供对 HTTP 请求详细信息的访问以及生成 HTTP 响应的方法。 |
| `Handler` | 此属性用于向路由系统提供一个将处理请求的 `RequestDelegate`。如果 `RouteAsync` 方法未设置此属性，则路由系统将继续遍历应用程序配置中的路由集合。 |

路由系统会调用应用程序中每个路由的 `RouteAsync` 方法，并在每次调用后检查 `Handler` 属性的值。如果该属性已设置为 `RequestDelegate`，则路由已向路由系统提供了一个可以处理请求的委托，并且该委托会被调用来生成响应。以下是 `RequestDelegate` 的签名，它定义在 `Microsoft.AspNetCore.Http` 命名空间中：

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Http {

public delegate Task RequestDelegate(HttpContext context);

}
```

该委托接受一个 `HttpContext` 对象，并返回一个将生成响应的 `Task`。如果没有路由设置 `Handler` 属性，则路由系统知道应用程序无法处理该请求，并将生成 `404 - Not Found` 响应。

考虑到这一点，`RouteAsync` 方法的实现必须确定它是否可以处理该请求，这通常需要用到 `HttpContext`。在示例中，我使用了 `HttpContext.Request` 属性，该属性返回一个描述请求的 `Microsoft.AspNetCore.Http.HttpRequest` 对象。`HttpRequest` 对象提供了对请求所有可用信息的访问，包括标头、正文以及请求来源的详细信息，但我感兴趣的是 `Path` 属性，因为它提供了客户端请求的 URL 的详细信息。`Path` 属性返回一个 `PathString` 对象，该对象提供了用于组合和比较 URL 路径的有用方法，但我使用了 `Value` 属性，因为它将 URL 的整个路径部分作为字符串返回，我可以将其与 `LegacyRoute` 构造函数接收的支持 URL 集合进行比较。

```csharp
...

string requestedUrl = context.HttpContext.Request.Path.Value.TrimEnd('/');

if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {

...

}
```

我对 URL 使用了 `TrimEnd` 方法来删除尾随斜杠（如果存在），该斜杠可能是由用户添加的，也可能是由“更改路由系统”配置部分中描述的 `AppendTrailingSlash` 配置选项添加的。

如果请求的路径是 `LegacyRoute` 已配置为支持的路径之一，那么我将使用一个 lambda 函数来设置 `Handler` 属性，该函数将生成响应，如下所示：

```csharp
...

context.Handler = async ctx => {

HttpResponse response = ctx.Response;

byte[] bytes = Encoding.ASCII.GetBytes($"URL: {requestedUrl}");

await response.Body.WriteAsync(bytes, 0, bytes.Length);

};

...
```

`HttpContext.Response` 属性返回一个 `HttpResponse` 对象，该对象可用于创建发送给客户端的响应，并提供对将发送给客户端的标头和内容的访问。我使用 `HttpResponse.Body.WriteAsync` 方法异步写入一个简单的 ASCII 字符串作为响应。在实际项目中你不会这样做，但它允许我在无需选择和渲染视图的情况下生成响应（尽管我将在下一节中向你展示如何让 MVC 为你完成此操作）。

当 `Handler` 属性被设置后，路由系统就知道其对路由的搜索已完成，并且可以调用委托来生成对客户端的响应。

## 应用自定义路由类

到目前为止，我用来创建路由的 `MapRoute` 扩展方法不支持使用自定义路由类。要应用我的 `LegacyRoute` 类，我必须采用不同的方法，如清单 16-15 所示。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.AspNetCore.Routing.Constraints;

using Microsoft.AspNetCore.Routing;

using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.Configure(options => {

options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint));

options.LowercaseUrls = true;

options.AppendTrailingSlash = true;

});

services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.Routes.Add(new LegacyRoute(

"/articles/Windows_3.1_Overview.html",

"/old/.NET_1.0_Class_Library"));

routes.MapRoute(

name: "default",

template: "{controller=Home}/{action=Index}/{id?}");

routes.MapRoute(

name: "out",

template: "outbound/{controller=Home}/{action=Index}");

});

}

}

}
```

*清单 16-15. 在 Startup.cs 文件中应用自定义路由类*

使用自定义类时，必须使用路由集合上的 `Add` 方法来注册 `IRouter` 实现类。在示例中，`LegacyRoute` 构造函数的参数是希望自定义路由支持的旧版 URL。启动应用程序并请求 `/articles/Windows_3.1_Overview.html` 即可看到效果。自定义路由会显示请求的 URL，如图 16-6 所示。

![A338050_6_En_16_Fig6_HTML.jpg](img/A338050_6_En_16_Fig6_HTML.jpg)

*图 16-6. 使用自定义路由*

## 路由到 MVC 控制器

匹配简单的 URL 字符串与使用 MVC 的控制器、操作和 Razor 视图系统之间存在巨大差距。幸运的是，在创建自定义路由时，您不必自己实现此功能，因为 MVC 在幕后使用的类可以完成所有繁重的工作。为了准备使用 MVC 基础设施，我在 `Controllers` 文件夹中添加了一个名为 `LegacyController.cs` 的类文件，并用它来定义清单 16-16 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
```

# `MvcRouteHandler`

```csharp
namespace UrlsAndRoutes.Controllers {

public class LegacyController : Controller {

public ViewResult GetLegacyUrl(string legacyUrl)

=> View((object)legacyUrl);

}

}
```

*清单 16-16. Controllers 文件夹中 LegacyController.cs 文件的内容*

在此控制器中，`GetLegacyUrl`操作方法接受一个包含客户端请求的旧版 URL 的参数。如果我在实际项目中实现此控制器，我会使用此方法来检索所请求的文件。但就目前而言，我只是在视图中显示该 URL。

**提示**

请注意，在清单 16-16 中，我将传递给`View`方法的参数强制转换为`object`。`View`方法的重载版本之一接受一个`string`来指定要渲染的视图名称，如果没有强制转换，C#编译器会认为我想要调用这个重载。为了避免这种情况，我将其强制转换为`object`，以便明确地调用传递视图模型并使用默认视图的重载。我也可以通过使用同时接受视图名称和视图模型的重载来解决这个问题，但我更倾向于尽可能不显式关联操作方法名称和视图。更多详情请参见第 17 章。

我创建了`Views/Legacy`文件夹，并添加了一个名为`GetLegacyUrl.cshtml`的视图，如清单 16-17 所示。该视图显示模型值，该值将显示客户端请求的 URL。

```html
@model string

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Routing</title>

</head>

<body>

    <h2>GetLegacyURL</h2>

    The URL requested was: @Model

</body>

</html>
```

*清单 16-17. Views/Legacy 文件夹中 GetLegacyUrl.cshtml 文件的内容*

在清单 16-18 中，我更新了`LegacyRoute`类，使其处理的 URL 被路由到`Legacy`控制器上的`GetLegacyUrl`操作。

```csharp
using Microsoft.AspNetCore.Http;

using Microsoft.AspNetCore.Routing;

using System;

using System.Linq;

using System.Text;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Mvc.Internal;

using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes.Infrastructure {

public class LegacyRoute : IRouter {

private string[] urls;

private IRouter mvcRoute;

public LegacyRoute(IServiceProvider services, params string[] targetUrls) {

this.urls = targetUrls;

mvcRoute = services.GetRequiredService<MvcRouteHandler>();

}

public async Task RouteAsync(RouteContext context) {

string requestedUrl = context.HttpContext.Request.Path

.Value.TrimEnd('/');

if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {

context.RouteData.Values["controller"] = "Legacy";

context.RouteData.Values["action"] = "GetLegacyUrl";

context.RouteData.Values["legacyUrl"] = requestedUrl;

await mvcRoute.RouteAsync(context);

}

}

public VirtualPathData GetVirtualPath(VirtualPathContext context) {

return null;

}

}

}
```

*清单 16-18. 在 LegacyRoute.cs 文件中路由到控制器*

`Microsoft.AspNetCore.Mvc.Internal.MvcRouteHandler`类提供了这样一种机制：通过它，`controller`和`action`段变量被用来定位控制器类、执行操作方法并将结果返回给客户端。这个类的设计使其可以被自定义的`IRouter`实现调用，该实现提供`controller`和`action`值，以及任何其他所需的值（例如操作方法参数的值）。

在清单 16-18 中，我创建了一个新的`MvcRouteHandler`类实例，将定位控制器类的任务委托给它。为此，我需要提供路由数据，如下所示：

```csharp
...

context.RouteData.Values["controller"] = "Legacy";

context.RouteData.Values["action"] = "GetLegacyUrl";

context.RouteData.Values["legacyUrl"] = requestedUrl;

...
```

`RouteContext.RouteData.Values`属性返回一个字典，用于向`MvcRouteHandler`类提供数据值。在默认路由系统中，数据值是通过将 URL 模式应用于请求来创建的，但在我的自定义路由类中，我硬编码了这些值，以便始终定位到`Legacy`控制器上的`GetLegacyUrl`操作。不同请求之间唯一变化的是`legacyUrl`数据值，它被设置为请求 URL，并将作为操作方法接收的同名参数。

清单 16-18 中的最终更改是将查找和使用控制器类来处理请求的责任委托出去。

```csharp
...

await mvcRoute.RouteAsync(context);

...
```

现在包含`controller`、`action`和`legacyUrl`值的`RouteContext`对象被传递给`MvcRouteHandler`对象的`RouteAsync`方法，该方法负责对请求进行任何进一步的处理，包括设置`Handler`属性。结果是，`LegacyRoute`类可以专注于决定它将处理哪些 URL，而无需陷入直接处理控制器的细节中。

在此示例中执行工作的`MvcRouteHandler`对象必须作为服务请求，我在第 18 章中对此进行了说明。为了向`LegacyRoute`构造函数提供创建`MvcRouteHandler`所需的`IServiceProvider`对象，我更新了定义路由的语句，使其能够访问`Startup`类中的应用程序服务，如清单 16-19 所示。

```csharp
...

public void Configure(IApplicationBuilder app) {

    app.UseStatusCodePages();

    app.UseDeveloperExceptionPage();

    app.UseStaticFiles();

    app.UseMvc(routes => {

        routes.Routes.Add(new LegacyRoute(

            app.ApplicationServices,

            "/articles/Windows_3.1_Overview.html",

            "/old/.NET_1.0_Class_Library"));

        routes.MapRoute(

            name: "default",

            template: "{controller=Home}/{action=Index}/{id?}");

        routes.MapRoute(

            name: "out",

            template: "outbound/{controller=Home}/{action=Index}");

    });

}
```

*清单 16-19. 在 Startup 类中提供对应用程序服务的访问*

如果启动应用程序并再次请求`/articles/Windows_3.1_Overview.html`，您将看到简单的文本响应现在被视图的输出所取代，如图 16-7 所示。

![A338050_6_En_16_Fig7_HTML.jpg](img/A338050_6_En_16_Fig7_HTML.jpg)

图 16-7. 委托处理控制器和操作

## 生成传出 URL

为了支持传出 URL 生成，我需要在`LegacyRoute`类中实现`GetVirtualPath`方法，如清单 16-20 所示。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Internal;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes.Infrastructure {
    public class LegacyRoute : IRouter {
        private string[] urls;
        private IRouter mvcRoute;

        public LegacyRoute(IServiceProvider services, params string[] targetUrls) {
            this.urls = targetUrls;
            mvcRoute = services.GetRequiredService<MvcRouteHandler>();
        }

        public async Task RouteAsync(RouteContext context) {
            string requestedUrl = context.HttpContext.Request.Path
                .Value.TrimEnd('/');
            if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {
                context.RouteData.Values["controller"] = "Legacy";
                context.RouteData.Values["action"] = "GetLegacyUrl";
                context.RouteData.Values["legacyUrl"] = requestedUrl;
                await mvcRoute.RouteAsync(context);
            }
        }

        public VirtualPathData GetVirtualPath(VirtualPathContext context) {
            if (context.Values.ContainsKey("legacyUrl")) {
                string url = context.Values["legacyUrl"] as string;
                if (urls.Contains(url)) {
                    return new VirtualPathData(this, url);
                }
            }
            return null;
        }
    }
}
```

清单 16-20. 在`LegacyRoute.cs`文件中生成传出 URL

路由系统会调用已在`Startup`类中定义的每个路由的`GetVirtualPath`方法，让每个路由都有机会生成应用程序所需的传出 URL。`GetVirtualPath`方法的参数是一个`VirtualPathContext`对象，它提供了有关所需 URL 的信息。表 16-5 描述了`VirtualPathContext`类的属性。

表 16-5. `VirtualPathContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `RouteName` | 此属性返回路由的名称。 |
| `Values` | 此属性返回一个字典，其中包含所有可用于段变量的值，按名称索引。 |
| `AmbientValues` | 此属性返回一个字典，其中包含有助于生成 URL 但不会合并到结果中的值。当您实现自己的路由类时，此字典通常为空。 |
| `HttpContext` | 此属性返回一个`HttpContext`对象，该对象提供有关请求以及正在为其准备的响应的信息。 |

在示例中，我使用`Values`属性获取一个名为`legacyUrl`的值，如果该值与路由已配置支持的某个 URL 匹配，则返回一个`VirtualPathData`对象，该对象向路由系统提供 URL 的详细信息。`VirtualPathData`类的构造函数参数是生成 URL 的`IRouter`以及 URL 本身。

```csharp
...
return new VirtualPathData(this, url);
...
```

在清单 16-21 中，我修改了`Result.cshtml`视图，使其需要指向自定义视图的出站 URL。

```cshtml
@model Result
@{ Layout = null; }

Routing
Controller:@Model.Controller
Action:@Model.Action
@foreach (string key in Model.Data.Keys) {
    @key :@Model.Data[key]
}

This is an outgoing URL
URL: @Url.Action(null, null,
    new { legacyurl = "/articles/Windows_3.1_Overview.html"})
```

清单 16-21. 在`Result.cshtml`文件中从自定义路由类生成传出 URL

在此示例中，我不需要为标签助手的出站路由指定控制器和操作，因为它们不用于 URL 生成。考虑到这一点，我从`a`元素中省略了`asp-controller`和`asp-action`标签助手属性。仅生成 URL 时，出于相同原因，我将`Url.Action`助手的前两个参数设置为`null`。

如果运行应用程序并检查默认 URL 响应的 HTML，您将看到自定义路由类已用于创建 URL，如下所示：

```
This is an outgoing URL
URL: /articles/windows_3.1_overview.html/
```

附加到 URL 的尾部斜杠是在`Startup.cs`文件中将`AppendTrailingSlash`配置选项设置为`true`的结果，并且重要的是，传入路由匹配能够匹配已添加斜杠字符的 URL。

**提示**

如果您在 HTML 响应中看到的 URL 具有不同的格式，例如`/?legacyurl=%2Farticles%2FWindows_3.1_Overview.html`，则说明您的自定义路由未用于生成 URL，而是调用了应用程序中的其他路由。由于未指定控制器或操作，因此将定位`Home`控制器上的`Index`操作，并将`legacyUrl`值添加到 URL 查询字符串中。如果发生这种情况，请确保您已记得在`GetVirtualPath`方法中将`IsBound`属性设置为`true`，并检查`Startup.cs`文件中的配置是否为`LegacyRoute`构造函数指定了正确的 URL，以及自定义路由是否在任何其他路由之前定义。

# 使用区域

ASP.NET Core MVC 支持将 Web 应用程序组织成区域，每个区域代表应用程序的一个功能部分，例如管理、计费、客户支持等。这在大型项目中非常有用，因为为所有控制器、视图和模型设置单个文件夹集可能变得难以管理。

每个 MVC 区域都有自己的文件夹结构，允许您将所有内容分开。这使得哪些项目元素与应用程序的每个功能区域相关更加明显，有助于多个开发人员在项目上工作而不会相互冲突。区域主要通过路由系统支持，这就是我在此功能旁边描述 URL 和路由的原因。在本节中，我将向您展示如何在 MVC 项目中设置和使用区域。

## 创建区域

创建区域需要向项目添加文件夹。顶级文件夹称为`Areas`，其中包含您需要的每个区域的文件夹，每个文件夹都包含自己的`Controllers`、`Views`和`Models`文件夹。对于本章，我将创建一个名为`Admin`的区域，这意味着创建表 16-6 中描述的文件夹集。要准备示例项目，请创建表中显示的所有文件夹。

**表 16-6.** 准备区域所需的文件夹

| 名称 | 描述 |
| --- | --- |
| `Areas` | 此文件夹将包含 MVC 应用程序中的所有区域。 |
| `Areas/Admin` | 此文件夹将包含 `Admin` 区域的类和视图。 |
| `Areas/Admin/Controllers` | 此文件夹将包含 `Admin` 区域的控制器。 |
| `Areas/Admin/Views` | 此文件夹将包含 `Admin` 区域的视图。 |
| `Areas/Admin/Views/Home` | 此文件夹将包含 `Admin` 区域中 `Home` 控制器的视图。 |
| `Areas/Admin/Models` | 此文件夹将包含 `Admin` 区域的模型。 |

尽管每个区域是分开使用的，但许多 MVC 功能依赖于标准的 C# 或 .NET 功能，例如命名空间。为了使区域更易于使用，我首先添加了一个视图导入文件，该文件允许我在视图中使用区域中的模型，而无需包含命名空间，并且可以利用标签助手。我在 `Areas/Admin/Views` 文件夹中创建了一个名为 `_ViewImports.cshtml` 的视图导入文件，并添加了清单 16-22 中所示的语句。

```
@using UrlsAndRoutes.Areas.Admin.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**Listing 16-22.** The Contents of the `_ViewImports.cshtml` File in the `Areas/Admin/Views` Folder

## 创建区域路由

要利用区域，您必须向 `Startup.cs` 文件添加一个包含 `area` 段变量的路由，如清单 16-23 所示。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure(options => {
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint));
                options.LowercaseUrls = true;
                options.AppendTrailingSlash = true;
            });
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "areas",
                    template: "{area:exists}/{controller=Home}/{action=Index}");
                routes.Routes.Add(new LegacyRoute(
                    app.ApplicationServices,
                    "/articles/Windows_3.1_Overview.html",
                    "/old/.NET_1.0_Class_Library"));
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
                routes.MapRoute(
                    name: "out",
                    template: "outbound/{controller=Home}/{action=Index}");
            });
        }
    }
}
```

**Listing 16-23.** Adding a Route for Areas in the `Startup.cs` File

`area` 段变量用于匹配针对特定区域中控制器的 URL。我在清单中遵循了标准的 URL 模式，但您可以将 `area` 段添加到任何您需要的模式中。添加区域支持的路由应出现在不太具体的路由之前，以确保 URL 被正确匹配。`exists` 约束用于确保请求仅匹配已在应用程序中定义的区域。

## 填充区域

您可以像在 MVC 应用程序的主部分中一样，在区域中创建控制器、视图和模型。为了创建模型，我右键单击了 `Areas/Admin/Models` 文件夹，从弹出菜单中选择“添加”>“类”，并创建了一个名为 `Person.cs` 的类文件，其内容如清单 16-24 所示。

```
namespace UrlsAndRoutes.Areas.Admin.Models {
    public class Person {
        public string Name { get; set; }
        public string City { get; set; }
    }
}
```

**Listing 16-24.** The Contents of the `Person.cs` File in the `Areas/Admin/Models` Folder

为了创建控制器，我右键单击了 `Areas/Admin/Controllers` 文件夹，从弹出菜单中选择“添加”>“类”，并创建了一个名为 `HomeController.cs` 的类文件，我用它来定义清单 16-25 中所示的控制器。

```
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Areas.Admin.Models;

namespace UrlsAndRoutes.Areas.Admin.Controllers {
    [Area("Admin")]
    public class HomeController : Controller {
        private Person[] data = new Person[] {
            new Person { Name = "Alice", City = "London" },
            new Person { Name = "Bob", City = "Paris" },
            new Person { Name = "Joe", City = "New York" }
        };

        public ViewResult Index() => View(data);
    }
}
```

**Listing 16-25.**

# The Contents of the HomeController.cs File in the Areas/Admin/Controllers Folder

新的控制器完全是标准的，除了一方面。要将控制器与区域关联，必须将 `Area` 属性应用于该类。

```csharp
[Area("Admin")]

public class HomeController : Controller {

...
```

如果没有 `Area` 属性，即使控制器在应用程序的主部分中定义，它们也不是区域的一部分。省略 `Area` 属性可能会导致奇怪的结果。这是在使用区域时如果未获得预期结果时首先要检查的事项。

> **提示**
> 如果您使用属性来设置路由（如第 15 章所述），则可以在 `Route` 属性的参数中使用 `[area]` 标记来引用由 `Area` 属性指定的区域：`[Route("[area]/app/[controller]/actions/[action]/{id:weekday?}")]`。

我添加的最后一项是在 `Areas/Admin/Views/Home` 文件夹中名为 `Index.cshtml` 的 Razor 视图。我使用此文件定义了清单 16-26 中所示的视图。

```cshtml
@model Person[]

@{ Layout = null; }

Areas

NameCity

@foreach (Person p in Model) {

@p.Name@p.City

}
```

**Listing 16-26.** The Contents of the Index.cshtml File in the Areas/Admin/Views/Home Folder

此视图的模型是一个 `Person` 对象数组。由于我在清单 16-21 中创建的视图导入文件，我能够引用 `Person` 类型而无需命名空间。运行应用程序并请求 `/Admin` URL 以测试该区域，将产生如图 16-8 所示的结果。

![A338050_6_En_16_Fig8_HTML.jpg](img/A338050_6_En_16_Fig8_HTML.jpg)

**图 16-8.** 使用区域

## 理解区域对 MVC 应用程序的影响

理解区域对应用程序其余部分的影响非常重要。我创建了一个名为 `Admin` 的区域，但在应用程序的主部分也存在一个 `Admin` 控制器。在创建区域之前，对 `/Admin` 的请求将定位到应用程序主部分中 `Admin` 控制器的 `Index` 操作；现在它将定位到 `Admin` 区域中 `Home` 控制器的 `Index` 操作（区域根为 `controller` 和 `action` 段变量提供默认值）。这种变化可能导致意外行为，使用区域的最佳方式是将它们的使用纳入项目的初始控制器命名方案中。如果您必须回头向已建立的应用程序添加区域，那么您必须仔细考虑对路由的影响。

## 生成指向区域中操作的链接

您无需采取任何特殊步骤来创建指向当前请求所涉及的同一 MVC 区域中操作的链接。MVC 检测到请求与特定区域相关，并确保出站 URL 生成仅在该区域定义的路由中找到匹配项。例如，清单 16-27 显示了向 `Areas/Admin/Views/Home` 文件夹中的 `Index.cshtml` 文件添加一个 `a` 元素。

```cshtml
@model Person[]

@{ Layout = null; }

Areas

NameCity

@foreach (Person p in Model) {

@p.Name@p.City

}

Link
```

**Listing 16-27.** Adding an Anchor in the Index.cshtml File in the Areas/Admin/Views/Home Folder

如果您运行应用程序并请求 `/admin` URL，您将看到响应包含以下元素：

```html
Link
```

路由系统已选择区域路由来生成出站链接，并考虑了`controller`和`action`段变量的可用默认值。

你必须为路由系统提供`area`段的值，才能创建指向不同区域或应用程序主部分的链接，如清单 16-28 所示。

```cshtml
@model Person[]

@{ Layout = null; }

Areas

NameCity

@foreach (Person p in Model) {

@p.Name@p.City

}

Link

Link
```

**Listing 16-28.** Targetting a Different Area in the Index.cshtml File in the Areas/Admin/Views/Home Folder

`asp-route-area`属性设置了区域段变量的值。在此例中，该属性被设置为空字符串，指定了应用程序的主部分，并生成以下 HTML 元素：

```html
Link
```

如果你的控制器中有多个区域，并希望路由到它们，请使用区域名称代替空字符串。

## URL 架构最佳实践

经过以上所有内容，你可能仍不知从何入手设计自己的 URL 架构。你可以只接受默认架构，但仔细考虑架构设计是有好处的。近年来，应用程序 URL 的设计越来越受到重视，并出现了一些重要的设计原则。遵循这些设计模式，将提高应用程序的可用性、兼容性和搜索引擎排名。

### 使你的 URL 简洁且人性化

用户会注意到你应用程序中的 URL。回想一下你上次试图通过电子邮件发送亚马逊 URL 的情景。以下是本书早期版本的 URL：

```
http://www.amazon.com/Pro-ASP-NET-Experts-Voice-ASP-Net/dp/1430265299
```

通过电子邮件发送这样的 URL 已经够糟糕了，但试着在电话里念出来。当我最近需要这样做时，我最终报出了 ISBN 号，并让来电者自己去查找。如果能用这样的 URL 访问这本书就好了：

```
http://www.amazon.com/books/pro-aspnet-mvc6-framework
```

这种 URL 我可以在电话里念出来，而且看起来不像是在写邮件时不小心碰到了键盘。

> **注意**
> 需要说明的是，我对亚马逊怀有最高的敬意，它销售的我的书比其他所有渠道加起来都多。我确信亚马逊团队的每一位成员都是极其聪明和优秀的人。他们中没有人会小气到因为对其 URL 格式的批评而停止销售我的书。我爱亚马逊。我崇拜亚马逊。我只是希望他们能修复他们的 URL。

以下是一些创建友好 URL 的简单指南：

*   设计 URL 来描述其内容，而不是应用程序的实现细节。使用`/Articles/AnnualReport`而不是`/Website_v2/CachedContentServer/FromCache/AnnualReport`。
*   优先使用内容标题而非 ID 编号。使用`/Articles/AnnualReport`而不是`/Articles/2392`。如果必须使用 ID 编号（以区分具有相同标题的项目，或避免通过标题查找项目所需的额外数据库查询），则同时使用两者（`/Articles/2392/AnnualReport`）。虽然输入时间更长，但对人类来说更有意义，并能提高搜索引擎排名。你的应用程序可以忽略标题，直接显示与该 ID 匹配的项目。
*   不要为 HTML 页面使用文件扩展名（例如`.aspx`或`.mvc`），但可以为特定文件类型（如`.jpg`、`.pdf`和`.zip`）使用它们。如果你正确设置了 MIME 类型，Web 浏览器并不关心文件扩展名，但用户仍然期望 PDF 文件以`.pdf`结尾。
*   创建层次结构感（例如`/Products/Menswear/Shirts/Red`），以便访问者可以猜测父类别的 URL。
*   不区分大小写（用户可能想从打印页面输入 URL）。ASP.NET Core 路由系统默认不区分大小写。
*   避免使用符号、代码和字符序列。如果需要单词分隔符，请使用连字符（如`/my-great-article`）。下划线不友好，URL 编码的空格则显得怪异（`/my+great+article`）或令人反感（`/my%20great%20article`）。
*   不要更改 URL。断开的链接等于失去业务。当你确实需要更改 URL 时，应尽可能长时间地通过重定向支持旧的 URL 架构。
*   保持一致性。在整个应用程序中采用一种 URL 格式。

URL 应该简短、易于输入、可破解（人类可编辑）、持久，并能可视化站点结构。可用性专家 Jakob Nielsen 在[`www.useit.com/alertbox/990321.html`](http://www.useit.com/alertbox/990321.html)上对此主题进行了详细阐述。万维网发明者 Tim Berners-Lee 也提供了类似建议（参见[`www.w3.org/Provider/Style/URI`](http://www.w3.org/Provider/Style/URI)）。

## GET 和 POST：选择正确的方法

经验法则是，`GET`请求应用于所有只读信息检索，而`POST`请求应用于任何改变应用程序状态的操作。在标准合规性方面，`GET`请求用于安全交互（除了信息检索外没有副作用），而`POST`请求用于不安全交互（做出决定或更改某些内容）。这些约定由万维网联盟（W3C）制定，详见[`www.w3.org/Protocols/rfc2616/rfc2616-sec9.html`](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)。

`GET`请求是可寻址的：所有信息都包含在 URL 中，因此可以对这些地址添加书签和链接。

不要使用`GET`请求来执行改变状态的操作。许多 Web 开发者在 2005 年 Google Web Accelerator 向公众发布时，通过惨痛教训学到了这一点。该应用程序会预取每个页面链接的所有内容，这在 HTTP 中是合法的，因为`GET`请求应该是安全的。不幸的是，许多 Web 开发者忽略了 HTTP 约定，在应用程序中放置了指向“删除项目”或“添加到购物车”的简单链接。混乱随之而来。

有一家公司认为其内容管理系统遭到了重复的恶意攻击，因为他们所有的内容不断被删除。该公司后来发现，一个搜索引擎爬虫找到了一个管理页面的 URL，并爬取了所有删除链接。身份验证可能保护你免受此影响，但它无法保护你免受网络加速器的影响。

## 总结

在本章中，我向你展示了路由系统的高级功能，演示了如何生成出站链接和 URL，以及如何自定义路由系统。在此过程中，我介绍了区域的概念，并阐述了我对如何创建有用且有意义的 URL 架构的看法。在下一章中，我将转向控制器和动作，它们是 ASP.NET Core MVC 的核心。我将详细解释它们的工作原理，并向你展示如何使用它们来在你的应用程序中获得最佳效果。

# 17. 控制器和动作

每个到达应用程序的请求都由一个控制器处理。在 ASP.NET Core MVC 中，控制器是包含处理请求所需逻辑的.NET 类。在第 3 章中，我解释了控制器的角色是封装你的应用程序逻辑。这意味着控制器负责处理传入请求，对领域模型执行操作，并选择要渲染给用户的视图。

只要不越界进入属于模型和视图的责任区域，控制器可以以任何它认为合适的方式处理请求。这意味着控制器不包含或存储数据，也不生成用户界面。

## 控制器与操作

本章将展示控制器的实现方式，以及使用控制器接收和生成输出的不同方法。表 17-1 对控制器进行了定位说明。

**表 17-1.** 控制器定位说明

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 控制器包含接收请求、更新应用状态或模型、以及选择发送给客户端的响应的逻辑。 |
| 它们有何用途？ | 控制器是 MVC 项目的核心，包含 Web 应用的领域逻辑。 |
| 如何使用？ | 控制器是 C# 类，其公共方法被调用来处理 HTTP 请求。方法可以直接负责生成对客户端的响应，但更常见的做法是返回一个操作结果，告知 MVC 应如何准备响应。 |
| 是否存在陷阱或限制？ | 当您初次接触 MVC 开发时，很容易创建包含更适合模型或视图的功能的控制器。一个更具体的问题是，任何名称以 `Controller` 结尾的公共类都会被 MVC 视为控制器；这意味着可能会在非预期作为控制器的类中意外处理 HTTP 请求。 |
| 是否有替代方案？ | 没有，控制器是 MVC 应用的核心部分。 |
| 自 MVC 5 以来有何变化？ | 控制器的定义和使用方式已简化，Web API 和常规控制器已统一（API 控制器的详细信息请参见第 20 章）。此外，任何名称以 `Controller` 结尾的公共类都被视为控制器，除非它使用了 `NonController` 特性进行修饰。 |

表 17-2 总结了本章内容。

**表 17-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 定义控制器 | 创建一个名称以 Controller 结尾的公共类，或从 Controller 类派生 | 1–10 |
| 获取 HTTP 请求的详细信息 | 使用上下文对象或定义操作方法参数 | 11–14 |
| 从操作方法生成结果 | 直接操作结果上下文对象或创建操作结果对象 | 15–17 |
| 生成 HTML 结果 | 创建视图结果 | 18–25 |
| 重定向客户端 | 创建重定向结果 | 26–31 |
| 向客户端返回内容 | 创建内容结果 | 32–36 |
| 返回 HTTP 状态码 | 创建 HTTP 结果 | 37–38 |

## 准备示例项目

在本章中，我使用 ASP.NET Core Web 应用程序 (.NET Core) 模板创建了一个名为 `ControllersAndActions` 的新空项目。我将所需的 NuGet 包添加到了 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 17-1 所示。我移除了本章不需要的部分。

**注意：** 本章包含关键功能的单元测试。为简洁起见，我在创建示例项目的说明中未包含单元测试项目。您可以按照第 7 章中描述的过程创建测试项目，或从本书的 Apress.com 页面下载该项目。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0"
  }
}
```

## 配置项目依赖

```json
"Microsoft.AspNetCore.StaticFiles": "1.0.0",
"Microsoft.AspNetCore.Session": "1.0.0",
"Microsoft.Extensions.Caching.Memory": "1.0.0",
"Microsoft.AspNetCore.Razor.Tools": {
  "version": "1.0.0-preview2-final",
  "type": "build"
},
"tools": {
  "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
  "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
},
"frameworks": {
  "netcoreapp1.0": {
    "imports": [ "dotnet5.6", "portable-net45+win8" ]
  }
},
"buildOptions": {
  "emitEntryPoint": true,
  "preserveCompilationContext": true
}
}
```

**清单 17-1.** 在 `project.json` 文件中添加包

除了基本的 MVC 包之外，我还添加了会话存储所需的包。清单 17-2 显示了 `Startup` 类，该类配置了由 NuGet 包提供的应用程序。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace ControllersAndActions {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
            services.AddMemoryCache();
            services.AddSession();
        }
        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseSession();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 17-2.** `Startup.cs` 文件的内容

`AddMemoryCache` 和 `AddSession` 方法创建了会话管理所需的服务。`UseSession` 方法向管道添加了一个中间件组件，该组件将会话数据与请求关联，并向响应添加 Cookie，以确保未来的请求可以被识别。`UseSession` 方法必须在 `UseMvc` 方法之前调用，以便会话组件能够在请求到达 MVC 中间件之前拦截请求，并在响应生成后修改响应。其他方法设置了我第 14 章中描述的标准包。

## 准备视图

本章的重点是控制器及其操作方法，我将在本章中定义多个控制器类。为此，我将定义一些视图来帮助演示它们的工作原理。我在本节中创建的视图定义在 `Views/Shared` 文件夹中，以便我可以在本章后面创建的任何控制器中使用它们。我创建了 `Views/Shared` 文件夹，在其中添加了一个名为 `Result.cshtml` 的 Razor 视图文件，并应用了清单 17-3 中所示的标记。

```html
@model string
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>控制器与操作</title>
</head>
<body>
    <h1>控制器与操作</h1>
    <div>模型数据: @Model</div>
</body>
</html>
```

**清单 17-3.** `Views/Shared` 文件夹中 `Result.cshtml` 文件的内容

此视图的模型是一个 `string`，这将允许我显示简单的消息。接下来，我还在 `Views/Shared` 文件夹中创建了一个名为 `DictionaryResult.cshtml` 的文件，并添加了清单 17-4 中所示的标记。此视图的模型是一个字典，它显示比前一个视图更复杂的数据。

```html
@model IDictionary<string, string>
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>控制器与操作</title>
</head>
<body>
    <h1>控制器与操作</h1>
    <table>
        <tr><th>名称</th><th>值</th></tr>
        @foreach (string key in Model.Keys) {
            <tr><td>@key</td><td>@Model[key]</td></tr>
        }
    </table>
</body>
</html>
```

**清单 17-4.** `Views/Shared` 文件夹中 `DictionaryResult.cshtml` 文件的内容

接下来，我还在 `Views/Shared` 文件夹中创建了一个名为 `SimpleForm.cshtml` 的文件，并用它来定义清单 17-5 中所示的视图。顾名思义，此视图包含一个简单的 HTML 表单，用于从用户处收集数据。

```html
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>控制器与操作</title>
</head>
<body>
    <h1>控制器与操作</h1>
    <form method="post">
        <p>姓名: <input name="name" /></p>
        <p>城市: <input name="city" /></p>
        <button type="submit">提交</button>
    </form>
</body>
</html>
```

**清单 17-5.** `Views/Shared` 文件夹中 `SimpleForm.cshtml` 文件的内容

视图使用内置的标签助手从路由系统生成 URL。为了启用标签助手，我在 `Views` 文件夹中创建了一个名为 `_ViewImports.cshtml` 的视图导入文件，并添加了清单 17-6 中所示的表达式。

```razor
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 17-6.** `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

我在 `Views/Shared` 文件夹中创建的视图都依赖于 Bootstrap CSS 包。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件模板创建了 `bower.json` 文件，并添加了清单 17-7 中所示的包。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6"
  }
}
```

### 清单 17-7
在 `bower.json` 文件中添加包

## 理解控制器

控制器是 C# 类，其公共方法（称为动作或动作方法）负责处理 HTTP 请求并准备返回给客户端的响应。MVC 使用第 15 章和第 16 章中描述的路由系统来确定需要处理请求的控制器类和动作方法。然后，它会创建控制器类的新实例，调用动作方法，并使用该方法的结果生成对客户端的响应。

MVC 为动作方法提供上下文数据，以便它们能够确定如何处理请求。可用的上下文数据范围很广，描述了关于当前请求、正在准备的响应、路由系统提取的数据以及用户身份详细信息的所有内容。

当 MVC 调用动作方法时，该方法的响应描述了应发送给客户端的响应。最常见的响应类型是通过渲染 Razor 视图创建的，因此动作方法使用其响应来告诉 MVC 使用哪个视图以及应提供哪些视图模型数据。但还有其他类型的响应可用，动作方法可以执行从要求 MVC 向客户端发送 HTTP 重定向到发送复杂数据对象等各种操作。

这意味着理解控制器需要掌握三个重要的功能领域。首先是理解如何定义控制器，以便 MVC 能够使用它们来处理请求。控制器只是 C# 类，但有多种创建方式，理解它们之间的差异很重要。我将在“创建控制器”部分解释如何定义控制器。

其次，理解 MVC 如何为动作方法提供上下文数据很重要。获取所需的上下文数据对于有效的 Web 应用程序开发至关重要，但 MVC 通过定义一组用于描述动作方法所需所有内容的类，使这一过程变得简单。我将在“接收上下文数据”部分解释 MVC 如何描述请求和响应。

最后，理解动作方法如何生成响应也很重要。动作方法很少需要自己生成 HTTP 响应，你需要知道如何指示 MVC 生成你需要的响应，我将在“生成响应”部分对此进行解释。

## 创建控制器

到目前为止，你几乎在所有章节中都看到了控制器的使用。现在是时候退一步，看看幕后它们是如何定义的。在接下来的章节中，我将描述创建控制器的不同方式，并解释它们之间的差异。

### 创建 POCO 控制器

MVC 倾向于约定优于配置，这意味着 MVC 应用程序中的控制器是自动发现的，而不是在配置文件中定义的。基本的发现过程很简单：任何名称以 `Controller` 结尾的 `public` 类都是一个控制器，它定义的任何 `public` 方法都是一个动作。为了演示这是如何工作的，我向项目添加了一个 `Controllers` 文件夹，并在其中添加了一个名为 `PocoController.cs` 的类文件，用于定义清单 17-8 中所示的类。

`提示`

虽然约定是将控制器放在 `Controllers` 文件夹中，但你可以将它们放在项目中的任何位置，MVC 仍然会找到它们。

```csharp
namespace ControllersAndActions.Controllers {

public class PocoController {

public string Index() => "This is a POCO controller";

}

}
```

### 清单 17-8
`Controllers` 文件夹中 `PocoController.cs` 文件的内容

`PocoController` 类满足 MVC 在控制器中寻找的简单标准。它定义了一个名为 `Index` 的 `public` 方法，该方法将用作动作方法并返回一个 `string`。

`PocoController` 类是 POCO 控制器的一个示例，其中 POCO 代表“普通旧 CLR 对象”，指的是该控制器是使用标准 .NET 功能实现的，没有直接依赖 ASP.NET Core MVC 提供的 API。

要测试 POCO 控制器，请启动应用程序并请求 URL `/Poco/Index/`。路由系统将使用默认 URL 模式匹配请求，并将请求定向到 `PocoController` 类的 `Index` 方法，产生如图 17-1 所示的结果。

![A338050_6_En_17_Fig1_HTML.jpg](img/A338050_6_En_17_Fig1_HTML.jpg)

`图 17-1.` 使用 POCO 控制器

### 使用属性调整控制器识别

对 POCO 控制器的支持并不总是按你想要的方式工作。一个常见的问题是 MVC 会将为单元测试创建的假类识别为控制器。避免此问题的最简单方法是注意类的名称，并避免使用像 `FakeController` 这样的名称。如果这不可能，那么你可以将 `Microsoft.AspNetCore.Mvc` 命名空间中定义的 `NonController` 属性应用于一个类，以告诉 MVC 它不是控制器。还有一个 `NonAction` 属性可以应用于方法，以阻止它们被用作动作方法。

在某些项目中，你可能无法对应该用作 POCO 控制器的类遵循命名约定。你可以通过应用 `Controller` 属性（也在 `Microsoft.AspNetCore.Mvc` 命名空间中定义）来告诉 MVC 一个类是控制器，即使它不满足 POCO 选择标准。

### 使用 MVC 控制器 API

`PocoController` 类很好地演示了 MVC 识别控制器的方式以及控制器可以有多简单。但是，纯粹的 POCO 控制器（不依赖 `Microsoft.AspnetCore` 命名空间）并不是特别有用，因为它们无法访问 MVC 提供的用于处理请求的功能。

可以通过创建 `Microsoft.AspnetCore` 命名空间中类的新实例来访问 MVC API 的某些部分。作为一个简单的例子，POCO 类可以通过从其动作方法返回一个 `ViewResult` 对象来要求 MVC 渲染 Razor 视图，如清单 17-9 所示。（我将在“生成结果”部分回到 `ViewResult` 类。）

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace ControllersAndActions.Controllers {

public class PocoController {

public ViewResult Index() => new ViewResult() {

ViewName = "Result",

ViewData = new ViewDataDictionary(

new EmptyModelMetadataProvider(),

new ModelStateDictionary()) {

Model = $"This is a POCO controller"

}

};

}

}
```

`代码清单 17-9：在 PocoController.cs 文件中使用 ASP.NET API`

这不再是一个纯粹的 POCO 控制器，因为它直接依赖于 MVC API。但抛开纯粹性不谈，它比之前的示例有用得多，因为它让 MVC 渲染一个 Razor 视图。不幸的是，代码很复杂。为了创建一个 `ViewResult` 对象，我需要创建 `ViewDataDictionary`、`EmptyModelMetadataProvider` 和 `ModelStateDictionary` 对象，这需要访问三个不同的命名空间。（我将在后续章节中描述这些类型所涉及的功能。）这个示例的重点在于演示，即使结果有些混乱，MVC 提供的功能仍然可以直接访问。

代码清单中的更改使用一个 `string` 作为视图模型来渲染 `Result.cshtml` 视图。如果你运行应用程序并请求 `/Poco/Index` URL，你将看到如图 17-2 所示的响应。

![A338050_6_En_17_Fig2_HTML.jpg](img/A338050_6_En_17_Fig2_HTML.jpg)

`图 17-2：直接使用 MVC API`

## 使用 Controller 基类

前面的示例展示了如何从一个 POCO 控制器开始，并在此基础上构建以访问 MVC 功能。这种方法揭示了 MVC 的工作原理，如果你发现自己无意中创建了控制器，这些知识会很有用，但 POCO 控制器编写、阅读和维护起来都很麻烦。

创建控制器的一种更简单的方法是从 `Microsoft.AspNetCore.Mvc.Controller` 类派生类，该类定义的方法和属性能够以更简洁、更有用的方式提供对 MVC 功能的访问。为了演示，我在 `Controllers` 文件夹中添加了一个名为 `DerivedController.cs` 的类文件，并用它来定义代码清单 17-10 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ControllersAndActions.Controllers {
```

public class DerivedController : Controller {

public ViewResult Index() =>

View("Result", $"This is a derived controller");

}

}

```
*代码清单 17-10：在 Controllers 文件夹的 DerivedController.cs 文件中从 Controller 类派生*

如果你运行应用程序并请求 `/Derived/Index` URL，你将看到如图 17-3 所示的结果。

![A338050_6_En_17_Fig3_HTML.jpg](img/A338050_6_En_17_Fig3_HTML.jpg)

*图 17-3：使用 Controller 基类*

代码清单 17-10 中的控制器执行的操作与代码清单 17-9 中的相同（它让 MVC 使用一个 `string` 视图模型渲染视图），但使用 `Controller` 基类意味着可以更简单地实现结果。

关键的变化在于，我可以使用 `View` 方法创建渲染 Razor 视图所需的 `ViewResult` 对象，而不必在操作方法中直接实例化它（以及它所需的其他类型）。`View` 方法继承自 `Controller` 基类，`ViewResult` 对象仍然以相同的方式创建，只是代码不再杂乱地堆砌在我的操作方法中。从 `Controller` 类派生不会改变控制器的工作方式；它只是简化了你为完成常见任务而编写的代码。

> **注意：** MVC 会为每个需要处理的请求创建一个新的控制器类实例。这意味着你不需要同步对操作方法或实例属性和字段的访问。共享对象（包括数据库和单例服务，我将在第 18 章中描述）可以并发使用，并且必须相应地编写代码。

### 接收上下文数据

无论你如何定义控制器，它们很少孤立存在，通常需要访问来自传入请求的数据，例如查询字符串值、表单值以及路由系统从 URL 解析的参数，这些统称为*上下文数据*。有三种主要方式可以访问上下文数据。

- 从一组上下文对象中提取数据
- 将数据作为操作方法的参数接收
- 显式调用框架的模型绑定功能

在这里，我将探讨为操作方法获取输入的方法，重点介绍使用上下文对象和操作方法参数。我将在第 26 章中介绍模型绑定。

### 从上下文对象获取数据

使用 `Controller` 基类创建控制器的主要优势之一是方便地访问一组上下文对象，这些对象描述了当前请求、正在准备的响应以及应用程序的状态。在表 17-3 中，我描述了最有用的 `Controller` 上下文属性。

**表 17-3：用于上下文数据的有用 Controller 类属性**

| 名称 | 描述 |
| --- | --- |
| `Request` | 此属性返回一个 `HttpRequest` 对象，描述从客户端接收到的请求，如表 17-4 所述。 |
| `Response` | 此属性返回一个 `HttpResponse` 对象，用于创建对客户端的响应，如表 17-7 所述。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，它是其他属性（如 `Request` 和 `Response`）返回的许多对象的来源。它还提供有关可用 HTTP 功能的信息，并允许访问 Web 套接字等底层功能。 |
| `RouteData` | 此属性返回路由系统在匹配请求时产生的 `RouteData` 对象，如第 15 章和第 16 章所述。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary` 对象，用于验证客户端发送的数据，如第 27 章所述。 |
| `User` | 此属性返回一个 `ClaimsPrincipal` 对象，描述发出请求的用户，如第 29 章和第 30 章所述。 |

许多控制器的编写无需使用表 17-3 中所示的属性，因为上下文数据也可以通过我在后续章节中描述的功能获得，这些功能更符合 MVC 开发风格。例如，大多数控制器不需要使用 `Request` 属性来获取正在处理的 HTTP 请求的详细信息，因为相同的信息可以通过我在第 26 章中描述的模型绑定过程获得。

但是，理解和使用上下文对象仍然很有用，并且它们对于调试也很有帮助。在代码清单 17-11 中，我使用了 `Request` 属性来访问 HTTP 请求中的标头。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Linq;

namespace ControllersAndActions.Controllers {
    public class DerivedController : Controller {
        public ViewResult Index() =>
            View("Result", $"这是一个派生控制器");

        public ViewResult Headers() => View("DictionaryResult",
            Request.Headers.ToDictionary(kvp => kvp.Key,
                kvp => kvp.Value.First()));
    }
}
```

清单 17-11. 在 `DerivedController.cs` 文件中使用上下文数据

使用上下文对象意味着需要遍历一系列不同的类型和命名空间。我在清单中用于获取 HTTP 请求上下文数据的 `Controller.Request` 属性返回一个 `HttpRequest` 对象。表 17-4 描述了编写控制器时最常用的 `HttpRequest` 属性。

**表 17-4. 常用的 HttpRequest 属性**

| 名称 | 描述 |
| --- | --- |
| `Path` | 此属性返回请求 URL 的路径部分。 |
| `QueryString` | 此属性返回请求 URL 的查询字符串部分。 |
| `Headers` | 此属性返回请求标头的字典，按名称索引。 |
| `Body` | 此属性返回一个可用于读取请求正文的流。 |
| `Form` | 此属性返回请求中表单数据的字典，按名称索引。 |
| `Cookies` | 此属性返回请求 Cookie 的字典，按名称索引。 |

我使用了 `Request.Headers` 属性来获取标头字典，并使用 LINQ 对其进行了处理。

```csharp
...
View("DictionaryResult", Request.Headers.ToDictionary(kvp => kvp.Key,
    kvp => kvp.Value.First()));
...
```

`Request.Headers` 属性返回的字典使用 `StringValues` 结构存储每个标头的值，该结构在 ASP.NET 中用于表示字符串值序列。HTTP 客户端可以为 HTTP 标头发送多个值，但我只想显示第一个值。我使用 LINQ 的 `ToDictionary` 方法为每个标头接收一个 `KeyValuePair<string, StringValues>` 对象，并选择了第一个值。结果是一个包含 `string` 值的字典，可以由 `DictionaryResult` 视图显示。如果你运行应用程序并请求 `/Derived/Headers` URL，你将看到类似于图 17-4 所示的输出。（标头集及其值将根据你使用的浏览器而有所不同。）

![A338050_6_En_17_Fig4_HTML.jpg](img/A338050_6_En_17_Fig4_HTML.jpg)

**图 17-4. 显示上下文数据**

## 在 POCO 控制器中获取上下文数据

即使在常规项目中不是特别有用，POCO 控制器也让我们得以窥探幕后，了解 MVC 是如何工作的。在 POCO 控制器中获取上下文数据是一个问题，因为你不能直接实例化自己的 `HttpRequest` 或 `HttpResponse` 对象；你需要的是那些由 ASP.NET 创建，并由所有中间件组件在请求处理过程中更新了其数据字段的对象。

为了获取上下文数据，POCO 控制器必须请求 MVC 提供它。在清单 17-12 中，我更新了 `PocoController` 类，添加了一个显示 HTTP 请求标头的操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using System.Linq;

namespace ControllersAndActions.Controllers {
    public class PocoController {
        [ControllerContext]
        public ControllerContext ControllerContext { get; set; }

        public ViewResult Index() => new ViewResult() {
```

# 控制器上下文数据与操作方法参数

## 获取上下文数据

为了获取上下文数据，我定义了一个名为 `ControllerContext` 的属性，其类型为 `ControllerContext`，并用一个同样名为 `ControllerContext` 的特性进行了修饰。

有必要解析一下 `ControllerContext` 这个术语的三种不同用法。首先，`ControllerContext` 类（定义在 `Microsoft.AspNetCore.Mvc` 命名空间中）是一个类，它使用表 17-5 中描述的属性，将控制器操作方法所需的所有上下文对象汇集在一起。

### ControllerContext 属性

**表 17-5. 最重要的 `ControllerContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 此属性返回一个 `ActionDescriptor` 对象，该对象描述了操作方法。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，该对象提供了 HTTP 请求和将要返回的 HTTP 响应的详细信息。详情请参见表 17-6。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary` 对象，用于验证客户端发送的数据，如第 27 章所述。 |
| `RouteData` | 此属性返回一个 `RouteData` 对象，该对象描述了路由系统处理请求的方式，如第 15 章所述。 |

与 HTTP 相关的数据通过 `ControllerContext.HttpContext` 属性访问，该属性返回一个 `Microsoft.AspNetCore.Http.HttpContext` 对象。`HttpContext` 类整合了多个描述请求不同方面的对象，通过表 17-6 中所示的属性进行访问。

### HttpContext 属性

**表 17-6. 常用的 `HttpContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Connection` | 此属性返回一个 `ConnectionInfo` 对象，该对象描述了与客户端的底层连接。 |
| `Request` | 此属性返回一个 `HttpRequest` 对象，该对象描述了从客户端接收到的 HTTP 请求，如本章前面所述。 |
| `Response` | 此属性返回一个 `HttpResponse` 对象，用于创建将返回给客户端的响应，如“生成响应”部分所述。 |
| `Session` | 此属性返回一个 `ISession` 对象，该对象描述了请求关联的会话。 |
| `User` | 此属性返回一个 `ClaimsPrincipal` 对象，该对象描述了与请求关联的用户，如第 28 章所述。 |

`ControllerContext` 特性用于修饰清单 17-12 中的属性，并告知 MVC 使用一个描述当前请求的 `ControllerContext` 对象来设置该属性的值。这使用了一种称为依赖注入的技术，我将在第 18 章中描述，MVC 将在使用操作方法处理请求之前，使用此属性为控制器提供上下文数据。

最后，术语 `ControllerContext` 的第三种用途是作为属性名称。你可以在自己的 POCO 控制器中使用任何合法的 C# 属性名，但我选择这个名称是因为它是 `Controller` 类所使用的名称。

在幕后，`Controller` 类依赖同一个 `ControllerContext` 类来获取其上下文数据，该类使用了相同的 `ControllerContext` 特性进行修饰。我在表 17-3 中描述的所有 `Controller` 属性，都只是直接使用 `ControllerContext` 属性的更便捷、更简洁的替代方案，而这正是 `Controller` 类提供的属性所实际发生的情况。例如，以下是 `Controller` 类中 `HttpContext` 属性的定义：

```csharp
public HttpContext HttpContext {
    get {
        return ControllerContext.HttpContext;
    }
}
```

`HttpContext` 属性只是获取 `ControllerContext.HttpContext` 属性值的一种更便捷的方式。`Controller` 基类中并没有什么魔法：它之所以能产生更简单、更清晰的控制器，是因为它将常见任务整合到了便捷方法和属性中，如果你需要，完全可以在 POCO 控制器中自行重新创建所有这些功能。当你深入细节时，会发现 ASP.NET Core MVC 中的许多功能都出奇地简单，并没有什么特殊秘诀——只是一些经过精心设计的 NuGet 包中提供的、深思熟虑的功能。如果你有时间，我建议你通过从 [`http://github.com/aspnet`](http://github.com/aspnet) 下载 MVC 源代码并自行探索来确认这一点。

## 使用操作方法参数

某些上下文数据也可以通过操作方法参数来接收，这可以产生更自然、更优雅的代码。一个常见的例子是当操作方法需要接收用户提交的表单数据值时。为了进行比较，我将演示如何通过上下文对象获取表单数据，然后再通过操作方法参数获取。

表单数据值通过 `Controller` 类的 `Request.Form` 属性访问。为了演示，我添加了一个名为 `HomeController.cs` 的类文件，并用它来定义清单 17-13 中所示的派生控制器。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ControllersAndActions.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("SimpleForm");

        public ViewResult ReceiveForm() {
            var name = Request.Form["name"];
            var city = Request.Form["city"];
            return View("Result", $"{name} lives in {city}");
        }
    }
}
```

清单 17-13. `Controllers` 文件夹中 `HomeController.cs` 文件的内容

此控制器中的 `Index` 操作方法会渲染 `SimpleForm` 视图，该视图是我在本章开头在 `Views/Shared` 文件夹中创建的。值得关注的是 `ReceiveForm` 方法，因为它使用 `HttpRequest` 上下文对象从请求中获取表单数据值。

如表 17-4 所述，`HttpRequest` 类定义的 `Form` 属性返回一个包含表单数据值的集合，该集合按关联 HTML 元素的名称进行索引。`SimpleForm` 视图中有两个 `input` 元素，`name` 和 `city`，我从上下文对象中提取它们的值，并用它们创建一个字符串，作为模型传递给 `Result` 视图。

如果你运行应用程序并请求 `/Home` URL，将会看到一个表单。如果你填写字段并单击“提交”按钮，浏览器会将表单数据作为 HTTP `POST` 请求的一部分发送，该请求将由 `ReceiveForm` 方法处理，产生如图 17-5 所示的结果。

![A338050_6_En_17_Fig5_HTML.jpg](img/A338050_6_En_17_Fig5_HTML.jpg)

图 17-5. 从上下文对象获取表单数据

清单 17-13 中展示的方法运行得非常好，但还有一种更优雅的替代方案。操作方法可以定义参数，MVC 使用这些参数将上下文数据（包括 HTTP 请求的详细信息）传递给控制器。这比直接从上下文对象中提取数据更简洁，并且产生的操作方法更易于阅读。要接收表单数据，请在操作方法上声明参数，其名称与表单数据值相对应，如清单 17-14 所示。

# 生成响应

操作方法完成请求处理后，需要生成一个响应。有许多可用于从操作方法生成输出的功能，我将在以下各节中介绍。

## 使用上下文对象生成响应

生成输出的最低级别方式是使用 `HttpResponse` 上下文对象，这是 ASP.NET Core 提供对将发送给客户端的 HTTP 响应进行访问的方式。表 17-7 描述了 `HttpResponse` 类提供的基本功能，该类定义在 `Microsoft.AspNetCore.Http` 命名空间中。

**表 17-7.** 常用的 `HttpResponse` 属性

| 名称 | 描述 |
| --- | --- |
| `StatusCode` | 此属性用于设置响应的 HTTP 状态码。 |
| `ContentType` | 此属性用于设置响应的 `Content-Type` 标头。 |
| `Headers` | 此属性返回一个字典，包含将包含在响应中的 HTTP 标头。 |
| `Cookies` | 此属性返回一个集合，用于向响应添加 Cookie。 |
| `Body` | 此属性返回一个 `System.IO.Stream` 对象，用于写入响应的正文数据。 |

在清单 17-15 中，我更新了 `Home` 控制器，使其 `ReceivedForm` 操作使用 `Controller.Request` 属性返回的 `HttpResponse` 对象生成响应。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Text;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("SimpleForm");
public void ReceiveForm(string name, string city) {
Response.StatusCode = 200;
Response.ContentType = "text/html";
byte[] content = Encoding.ASCII
.GetBytes($"{name} lives in {city}");
Response.Body.WriteAsync(content, 0, content.Length);
}
}
}
```

清单 17-15. 在 `HomeController.cs` 文件中生成响应

这是一种糟糕的生成响应方式，因为它使用 C# 字符串在操作方法中硬编码了 HTML，这容易出错且难以进行单元测试。但它确实为理解响应是如何在幕后创建的提供了一个起点。

直接使用 `HttpResponse` 对象并非最佳方案。MVC 在底层响应之上构建了一个更实用的特性，该特性是控制器工作方式的核心：**操作结果**。

## 理解操作结果

MVC 使用操作结果来将意图声明与意图执行分离开来。一旦掌握，这个概念其实很简单，但一开始可能需要花些时间才能理解这种方法，因为它涉及一点间接性。

操作方法不再直接使用 `HttpResponse` 对象，而是返回一个实现了 `Microsoft.AspNetCore.Mvc` 命名空间中 `IActionResult` 接口的对象。这个 `IActionResult` 对象（称为操作结果）描述了控制器应返回的响应内容，例如渲染视图或将客户端重定向到另一个 URL。但是——这就是间接性的体现——你并不直接生成响应。相反，MVC 会处理操作结果来为你生成响应。

> **注意**
> 操作结果系统是命令模式的一个示例。该模式描述了存储和传递描述要执行操作的对象的情景。更多详情请参见 [`http://en.wikipedia.org/wiki/Command_pattern`](http://en.wikipedia.org/wiki/Command_pattern)。

以下是 MVC 源代码中 `IActionResult` 接口的定义：

```csharp
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Mvc {
public interface IActionResult {
Task ExecuteResultAsync(ActionContext context);
}
}
```

这个接口看起来可能很简单，但这是因为 MVC 并未规定操作结果可以产生哪种类型的响应。当操作方法返回一个操作结果时，MVC 会调用其 `ExecuteResultAsync` 方法，该方法负责代表操作方法生成响应。`ActionContext` 参数为生成响应提供了上下文数据，包括 `HttpResponse` 对象。（`ActionContext` 类是 `ControllerContext` 的超类，并定义了表 17-5 中描述的所有属性。）

为了演示操作结果如何工作，我在项目中添加了一个 `Infrastructure` 文件夹，并在其中添加了一个名为 `CustomHtmlResult.cs` 的类文件，用于定义清单 17-16 中所示的操作结果。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Text;
using System.Threading.Tasks;
namespace ControllersAndActions.Infrastructure {
public class CustomHtmlResult : IActionResult {
public string Content { get; set; }
public Task ExecuteResultAsync(ActionContext context) {
context.HttpContext.Response.StatusCode = 200;
context.HttpContext.Response.ContentType = "text/html";
byte[] content = Encoding.ASCII.GetBytes(Content);
return context.HttpContext.Response.Body.WriteAsync(content,
0, content.Length);
}
}
}
```

清单 17-16. `Infrastructure` 文件夹中 `CustomHtmlResult.cs` 文件的内容

`CustomHtmlResult` 类实现了 `IActionResult` 接口，其 `ExecuteResultAsync` 方法使用 `HttpResponse` 对象来编写一个包含名为 `Content` 的属性值的 HTML 响应。`ExecuteResultAsync` 方法必须返回一个 `Task`，以便可以异步生成响应；这与 `CustomHtmlResult` 类中的实现非常契合，该类依赖于表示响应正文的 `Stream` 对象的 `WriteAsync` 方法，该方法返回一个 `Task`，我可以将其用作方法结果。

在清单 17-17 中，我将操作结果类应用于 `Home` 控制器，简化了 `Home` 控制器的 `ReceiveForm` 操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Text;
using ControllersAndActions.Infrastructure;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
```

# 清单 17-17. 在 `HomeController.cs` 文件中使用操作结果

```csharp
public ViewResult Index() => View("SimpleForm");

public IActionResult ReceiveForm(string name, string city)
    => new CustomHtmlResult {
        Content = $"{name} lives in {city}"
    };
}
}
```

发送响应的代码现在与响应包含的数据分开定义，这简化了操作方法，并允许在其他操作方法中生成相同类型的响应，而无需重复相同的代码。

## 单元测试控制器和操作

ASP.NET Core MVC 的许多部分都旨在方便单元测试，操作和控制器尤其如此。这种支持有几个原因。

- 你可以在 Web 服务器之外测试操作和控制器。
- 你无需解析任何 HTML 即可测试操作方法的结果。你可以检查返回的 `IActionResult` 对象，以确保获得了预期结果。
- 你无需模拟客户端请求。MVC 模型绑定系统允许你编写将输入作为方法参数接收的操作方法。要测试操作方法，你只需直接调用操作方法并提供你感兴趣的参数值即可。

在本章中，我将向你展示如何为不同类型的操作结果创建单元测试。有关设置单元测试项目的说明，请参见第 7 章，或者从 Apress.com 本书页面下载示例项目。

## 生成 HTML 响应

在上一节中，我能够使用操作结果将生成响应的代码从控制器类中提取出来。ASP.NET Core MVC 附带了一种更灵活的生成响应的方法：`ViewResult` 类。

`ViewResult` 类是一种操作结果，它提供了对 Razor 视图引擎的访问，该引擎处理 `.cshtml` 文件以合并模型数据，并通过 `HttpResponse` 上下文引擎将结果发送给客户端。我将在第 21 章解释视图引擎的工作原理，但在本章中，我的重点是使用 `ViewResult` 类作为操作结果。

在清单 17-18 中，我用 `ViewResult` 替换了自定义操作结果类，该 `ViewResult` 是通过 `Controller` 基类提供的 `View` 方法创建的。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Text;
using ControllersAndActions.Infrastructure;

namespace ControllersAndActions.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("SimpleForm");

        public ViewResult ReceiveForm(string name, string city)
            => View("Result", $"{name} lives in {city}");
    }
}
```

# 清单 17-18. 在 `HomeController.cs` 文件中使用 `ViewResult` 类

你可以直接创建 `ViewResult` 对象，就像我在本章开头的 POCO 控制器中演示的那样，但使用 `View` 方法更简单、更简洁。`Controller` 类提供了几个不同版本的 `View` 方法，允许选择要渲染的视图并提供模型数据，如表 17-8 所述。

**表 17-8.** `Controller` 的 `View` 方法

| 方法 | 描述 |
| --- | --- |
| `View()` | 此方法为与操作方法关联的默认视图创建一个 `ViewResult` 对象，例如，在名为 `MyAction` 的方法中调用 `View()` 将渲染一个名为 `MyAction.cshtml` 的视图。不使用模型数据。 |
| `View(view)` | 此方法创建一个 `ViewResult`，它将渲染指定的视图，例如，调用 `View("MyView")` 将渲染一个名为 `MyView.cshtml` 的视图。不使用模型数据。 |
| `View(model)` | 此方法为与操作方法关联的默认视图创建一个 `ViewResult` 对象，并使用指定对象作为模型数据。 |
| `View(view, model)` | 此方法为指定视图创建一个 `ViewResult` 对象，并使用指定对象作为模型数据。 |

如果你运行应用程序并提交表单，你将看到如图 17-6 所示的熟悉结果。

![A338050_6_En_17_Fig6_HTML.jpg](img/A338050_6_En_17_Fig6_HTML.jpg)

图 17-6. 使用 `ViewResult` 生成 HTML 响应

### 理解视图文件的搜索过程

当 MVC 调用 `ViewResult` 对象的 `ExecuteResultAsync` 方法时，将开始搜索你指定的视图。MVC 搜索视图的目录序列是“约定优于配置”的一个示例。你无需向框架注册视图文件，只需将它们放在一组已知位置之一，框架便会找到它们。默认情况下，MVC 会在以下位置查找视图：

```
/Views/<ControllerName>/<ViewName>.cshtml
/Views/Shared/<ViewName>.cshtml
```

搜索从包含专属于当前控制器的视图的文件夹开始。该文件夹的名称省略了类名中的 `Controller` 部分，因此 `HomeController` 类的文件夹是 `Views/Home`。

如果 `ViewResult` 对象中未指定视图名称，则将使用路由数据中的 `action` 变量值。对于大多数控制器而言，这意味着将使用方法名，因此与 `Index` 方法关联的默认视图文件是 `Index.cshtml`。但是，如果你使用了 `Route` 属性，则与操作方法关联的视图名称可能会不同。

如果你的控制器属于某个区域（如第 16 章所述），则搜索位置会有所不同。

```
/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.cshtml
/Areas/<AreaName>/Views/Shared/<ViewName>.cshtml
/Views/Shared/<ViewName>.cshtml
```

MVC 会依次检查这些文件是否存在。一旦找到匹配项，就会使用该视图来渲染操作方法的结果。示例项目中未使用区域，因此清单 17-18 中的操作方法会使 MVC 开始搜索 `Views/Home/Result.cshtml` 文件。由于不存在该文件，搜索会继续，MVC 会查找 `Views/Shared/Result.cshtml`，该文件确实存在，因此将用于渲染 HTML 响应。

### 单元测试：渲染视图

要测试操作方法渲染的视图，你可以检查其返回的 `ViewResult` 对象。这并不完全等同于实际渲染过程（毕竟，你没有跟踪整个过程来检查最终生成的 HTML），但只要你对 MVC 视图系统能正常工作有合理信心，这就足够接近了。我在测试项目中添加了一个名为 `ActionTests.cs` 的新单元测试文件，用于存放本章的单元测试。

我想测试的第一种情况是操作方法选择特定视图时，如下所示：

```csharp
public ViewResult ReceiveForm(string name, string city)
    => View("Result", $"{name} lives in {city}");
```

你可以通过读取 `ViewResult` 对象的 `ViewName` 属性来确定已选择的视图，如下面的测试方法所示：

```csharp
using ControllersAndActions.Controllers;
using Microsoft.AspNetCore.Mvc;
using Xunit;

namespace ControllersAndActions.Tests {
    public class ActionTests {
        [Fact]
        public void ViewSelected() {
            // Arrange
            HomeController controller = new HomeController();

            // Act
            ViewResult result = controller.ReceiveForm("Adam", "London");

            // Assert
            Assert.Equal("Result", result.ViewName);
        }
    }
}
```

另一种情况出现在测试选择默认视图的操作方法时，如下所示：

```csharp
...
public ViewResult Result() => View();
...
```

在这种情况下，你需要确保视图名称为 `null`，如下所示：

```csharp
...
```

`null`值是如何让`ViewResult`对象向 MVC 发出信号，表明已选择了与操作方法关联的默认视图。

## 按路径指定视图

视图的命名约定方法虽然方便且简单，但它确实限制了可以渲染的视图。如果你想渲染特定视图，可以通过提供显式路径并绕过搜索阶段来实现。示例如下：

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ControllersAndActions.Controllers {

public class ExampleController : Controller {

public ViewResult Index() {

return View("/Views/Admin/Index");

}

}

}
```

当你像这样指定视图时，路径必须以`/`或`∼/`开头，并且可以包含文件扩展名（如果未指定，则默认为`.cshtml`）。

如果你发现自己使用了此功能，我建议你花点时间思考一下想要实现什么目标。如果你试图渲染属于另一个控制器的视图，那么更好的做法是将用户重定向到该控制器中的操作方法（参见本章后面的“重定向到操作方法”部分中的示例）。如果你试图绕过视图文件命名方案，因为它不适合你组织项目的方式，请参阅第 21 章，其中解释了如何实现自定义搜索顺序。

## 从操作方法向视图传递数据

当你使用`ViewResult`选择视图时，可以传递来自操作方法的数据，以便在生成 HTML 内容时使用。MVC 提供了多种让操作方法向视图传递数据的方式，我将在以下部分中描述。这些功能自然涉及视图的主题，我将在第 21 章中深入描述。在本章中，我只讨论足以演示控制器功能的视图功能。

### 使用视图模型对象

你可以通过将对象作为参数传递给`View`方法来将其发送到视图，这会将所创建的`ViewResult`对象的`ViewData.Model`属性设置为该对象。我在清单 17-9 中直接设置了此属性，以解释 POCO 控制器的工作原理，但`View`方法更简洁地处理了这一点。清单 17-19 显示了一个新的`ExampleController`类，我将其添加到`Controllers`文件夹中，并将视图模型对象传递给`View`方法。

```csharp
using Microsoft.AspNetCore.Mvc;

using System;

namespace ControllersAndActions.Controllers {

public class ExampleController : Controller {

public ViewResult Index() => View(DateTime.Now);

}

}
```

清单 17-19. Controllers 文件夹中 ExampleController.cs 文件的内容

我将一个`DateTime`对象传递给`View`方法作为视图模型。要从视图中访问该对象，我使用 Razor 的`Model`关键字。我创建了`Views/Example`文件夹，并添加了一个名为`Index.cshtml`的视图，如清单 17-20 所示。

```cshtml
@{ Layout = null; }

Controllers and Actions

Model: @(((DateTime)Model).DayOfWeek)
```

清单 17-20. Views/Example 文件夹中 Index.cshtml 文件的内容

这是一个无类型或弱类型视图。视图对视图模型对象一无所知，并将其视为`object`的实例。要获取`DayOfWeek`属性的值，我需要将对象强制转换为`DateTime`的实例，如下所示：

```cshtml
...

Model: @(((DateTime)Model).DayOfWeek)

...
```

这虽然可行，但会产生混乱的视图。我可以通过创建强类型视图来整理它，其中视图包含视图模型对象类型的详细信息，如清单 17-21 所示。

```cshtml
@model DateTime

@{ Layout = null; }

Controllers and Actions

Model: @Model.DayOfWeek
```

清单 17-21. 向 Views/Example 文件夹中的 Index.cshtml 文件添加强类型

我使用 Razor 的 `model` 关键字指定了视图模型类型。请注意，在指定模型类型时我使用的是小写 `m`，而在读取值时使用的是大写 `M`。

强类型不仅有助于整理视图，而且 Visual Studio 还为强类型视图提供了 IntelliSense 支持，如图 17-7 所示。

![A338050_6_En_17_Fig7_HTML.jpg](img/A338050_6_En_17_Fig7_HTML.jpg)

图 17-7. 强类型视图的 IntelliSense 支持

### 单元测试：视图模型对象

视图模型对象被赋值给 `ViewResult.ViewData.Model` 属性，这意味着你可以测试当使用 `View` 方法时，操作方法是否发送了预期的数据。下面是一个测试方法，用于检查清单 17-20 中操作方法的模型类型：

```csharp
...

[Fact]

public void ModelObjectType() {

    // 准备

    ExampleController controller = new ExampleController();

    // 执行

    ViewResult result = controller.Index();

    // 断言

    Assert.IsType(result.ViewData.Model);

}

...
```

`Assert.IsType` 方法用于检查视图模型对象是否是 `DateTime` 的实例。

使用 `View` 方法时有一个需要注意的小问题，即当你想要使用与某个操作关联的默认视图，并向该视图提供一个 `string` 模型对象时，如清单 17-22 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using System;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() => View(DateTime.Now);

        public ViewResult Result() => View("Hello World");

    }

}
```

清单 17-22. 在 ExampleController.cs 文件中使用 View 方法

在新的 `Result` 操作方法中，我想使用 `View` 方法来渲染该操作的默认视图，并指定模型数据，这是表 17-8 中该方法的第三个版本。但是，如果你运行应用程序并请求 `/Example/Result` URL，你会看到类似这样的错误：

```
InvalidOperationException: 未找到视图 'Hello, World'。

已搜索以下位置：

/Views/Example/Hello, World.cshtml

/Views/Shared/Hello, World.cshtml
```

问题在于，我对带有 `string` 参数的 `View` 方法的调用与表 17-8 中 `View` 方法的第二个版本匹配，这意味着 `string` 参数被解释为要渲染的视图名称，因此 MVC 会尝试查找名为 `Hello, World.cshtml` 的视图文件，而不是 `Result.cshtml`。这是一个常见问题，但通过将模型数据强制转换为 `object` 即可轻松解决，如清单 17-23 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using System;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() => View(DateTime.Now);

        public ViewResult Result() => View((object)"Hello World");

    }

}
```

清单 17-23. 在 ExampleController.cs 文件中选择正确的 View 方法

将模型数据显式强制转换为 `object` 可确保调用匹配到正确的 `View` 方法版本，并渲染 `Result.cshtml` 文件。

## 使用 View Bag 传递数据

我在第 2 章中介绍了视图包（view bag）功能。此功能允许你在动态对象上定义属性，并在视图中访问它们。动态对象通过 `Controller` 类提供的 `ViewBag` 属性进行访问，如清单 17-24 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public ViewResult Index() {
            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;
            return View();
        }

        public ViewResult Result() => View((object)"Hello World");
    }
}
```

清单 17-24. 在 `ExampleController.cs` 文件中使用 View Bag 功能

我通过赋值定义了名为 `Message` 和 `Date` 的视图包属性。在此之前，这些属性并不存在，我也未做任何创建它们的准备。要在视图中读取数据，我获取了在操作方法中设置的相同属性，如清单 17-25 所示。

```cshtml
@model DateTime
@{ Layout = null; }

控制器与操作

今天是：@ViewBag.Date.DayOfWeek
消息是：@ViewBag.Message
```

清单 17-25. 在 `Views/Example` 文件夹的 `Index.cshtml` 文件中从 `ViewBag` 读取数据

与使用视图模型对象相比，`ViewBag` 的一个优势在于可以轻松地向视图发送多个对象。如果 MVC 只支持视图模型，那么我需要创建一个具有 `string` 和 `DateTime` 成员的新类型才能达到同样的效果。

## 注意

Visual Studio 无法为任何动态对象（包括 `ViewBag`）提供 IntelliSense 支持，并且错误只有在视图渲染时才会暴露出来。

## 单元测试：ViewBag

`ViewResult.ViewData` 属性返回一个字典，其键是操作方法定义的视图包属性的名称。以下是针对清单 17-24 中操作方法的测试方法：

```csharp
[Fact]
public void ModelObjectType() {
    // 准备
    ExampleController controller = new ExampleController();
    // 执行
    ViewResult result = controller.Index();
    // 断言
    Assert.IsType(result.ViewData["Message"]);
    Assert.Equal("Hello", result.ViewData["Message"]);
    Assert.IsType(result.ViewData["Date"]);
}
```

此测试方法使用 `Assert.IsType` 方法检查 `Message` 和 `Date` 属性的类型，并使用 `Assert.Equal` 方法检查 `Message` 属性的值。

## 执行重定向

操作方法的一个常见结果不是直接产生任何输出，而是将客户端重定向到另一个 URL。大多数情况下，这个 URL 是应用程序中生成你希望用户看到的输出的另一个操作方法。当你执行重定向时，你会向浏览器发送两个 HTTP 代码之一。

*   HTTP 代码 302，表示临时重定向。这是最常用的重定向类型，当使用 Post/Redirect/Get 模式时，这是你想要发送的代码。
*   HTTP 代码 301，表示永久重定向。应谨慎使用此代码，因为它指示 HTTP 代码的接收者不再请求原始 URL，而应使用随重定向代码一起提供的新 URL。如有疑问，请使用临时重定向；即发送代码 302。

有几种不同的操作结果可用于执行重定向，如表 17-9 所述。

表 17-9. 重定向操作结果

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `RedirectResult` | `Redirect` `RedirectPermanent` | 此操作结果发送带有 HTTP 301 或 302 状态码的响应，将客户端重定向到新的 URL。 |
| `LocalRedirectResult` | `LocalRedirect` `LocalRedirectPermanent` | 此操作结果将客户端重定向到本地 URL。 |
| `RedirectToActionResult` | `RedirectToAction` `RedirectionToActionPermanent` | 此操作结果将客户端重定向到特定的操作和控制器。 |
| `RedirectToRouteResult` | `RedirectToRoute` `RedirectToRoutePermanent` | 此操作结果将客户端重定向到从特定路由生成的 URL。 |

### 重定向到字面 URL

重定向浏览器最基本的方法是调用 `Controller` 类提供的 `Redirect` 方法，该方法返回 `RedirectResult` 类的实例，如清单 17-26 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public ViewResult Index() {
            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;
            return View();
        }

        public ViewResult Result() => View((object)"Hello World");

        public RedirectResult Redirect() => Redirect("/Example/Index");
    }
}
```

清单 17-26：在 `ExampleController.cs` 文件中重定向到字面 URL

重定向 URL 以 `string` 参数的形式传递给 `Redirect` 方法，该方法会生成一个临时重定向。你可以使用 `RedirectPermanent` 方法执行永久重定向，如清单 17-27 所示。

> **提示**
> `LocalRedirectionResult` 是一种备选的操作结果，如果控制器尝试重定向到任何非本地 URL，则会抛出异常。当你重定向到用户提供的 URL 时，这非常有用，因为此时可能有人试图通过开放重定向攻击将其他用户重定向到不受信任的站点。这种操作结果可以通过从 `Controller` 类继承的 `LocalRedirect` 方法创建。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public ViewResult Index() {
            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;
            return View();
        }

        public ViewResult Result() => View((object)"Hello World");

        public RedirectResult Redirect() => RedirectPermanent("/Example/Index");
    }
}
```

清单 17-27：在 `ExampleController.cs` 文件中永久重定向到字面 URL

## 单元测试：字面重定向

字面重定向很容易测试。你可以读取 URL，并使用 `RedirectResult` 类的 `Url` 和 `Permanent` 属性来测试重定向是临时的还是永久的。以下是对清单 17-27 中永久重定向的测试方法：

```csharp
[Fact]
public void Redirection() {
    // 安排
    ExampleController controller = new ExampleController();
    // 执行
    RedirectResult result = controller.Redirect();
    // 断言
    Assert.Equal("/Example/Index", result.Url);
    Assert.True(result.Permanent);
}
```

# 使用 Post/Redirect/Get 模式

重定向最常用于处理 HTTP `POST` 请求的操作方法中。正如我在前一章中解释的，当你想要更改应用程序的状态时，会使用 POST 请求。如果在处理 POST 请求后仅返回 HTML 响应，则用户可能会点击浏览器重新加载按钮并再次重新提交表单，这可能会导致意外和不良的结果。

在`Home`控制器中可以看到这个问题。`ReceiveForm`方法接受从表单数据中获取的参数，并使用`View`方法返回`ViewResult`。

```csharp
public ViewResult ReceiveForm(string name, string city)
    => View("Result", $"{name} lives in {city}");
```

要查看这个问题，请运行应用程序并请求`/Home` URL。提交表单，然后点击浏览器重新加载按钮。使用 F12 工具研究浏览器发出的 HTTP 请求，您将看到一个新的`POST`请求被发送到服务器。在这样一个简单的应用程序中，这没有影响，但如果`POST`请求最终重复删除数据、提交订单或执行用户未预期的其他重要任务，这个问题可能会造成严重破坏。

为了避免这个问题，您可以遵循称为 Post/Redirect/Get 的模式。在此模式中，您接收`POST`请求，处理它，然后重定向浏览器，以便浏览器为另一个 URL 发出`GET`请求。`GET`请求不应修改应用程序的状态，因此任何对该请求的无意重新提交都不会造成问题。在清单 17-30 中，我添加了一个重定向，以便浏览器通过`GET`请求重定向到不同的 URL。

## 重定向到路由系统 URL

如果你要将用户重定向到应用程序的其他部分，需要确保发送的 URL 在你的 URL 架构中是有效的。使用字面 URL 进行重定向的问题在于，路由架构的任何变更都意味着你需要遍历代码并更新 URL。幸运的是，你可以使用路由系统通过 `RedirectToRoute` 方法生成有效的 URL，该方法会创建 `RedirectToRouteResult` 的实例，如清单 17-28 所示。

> **提示**
> 如果你按顺序学习本章中的示例，可能需要清除浏览器的历史记录，才能使清单 17-28 中的代码正常工作。这是因为浏览器会记住清单 17-27 中的永久重定向，并将对 `/Example/Redirect` URL 的请求转换为对 `/Example/Index` 的请求，而无需联系服务器。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public ViewResult Index() {
            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;
            return View();
        }

        public ViewResult Result() => View((object)"Hello World");

        public RedirectToRouteResult Redirect() =>
            RedirectToRoute(new { controller = "Example",
                                  action = "Index",
                                  ID = "MyID" });
    }
}
```
清单 17-28：在 `ExampleController.cs` 文件中重定向到路由系统 URL

`RedirectToRoute` 方法会发出一个临时重定向。对于永久重定向，请使用 `RedirectToRoutePermanent` 方法。这两个方法都接受一个匿名类型，其属性随后会被传递给路由系统以生成 URL，如第 16 章所述。

## 单元测试：路由重定向

以下是对清单 17-28 中操作方法的单元测试：

```csharp
[Fact]
public void Redirection() {
    // 安排
    ExampleController controller = new ExampleController();

    // 执行
    RedirectToRouteResult result = controller.Redirect();

    // 断言
    Assert.False(result.Permanent);
    Assert.Equal("Example", result.RouteValues["controller"]);
    Assert.Equal("Index", result.RouteValues["action"]);
    Assert.Equal("MyID", result.RouteValues["ID"]);
}
```

我通过查看 `RedirectToRouteResult` 对象提供的路由信息间接测试了结果，这意味着我不必解析 URL，而解析 URL 会要求单元测试对应用程序使用的 URL 架构做出假设。

## 重定向到操作方法

你可以使用 `RedirectToAction` 方法（用于临时重定向）或 `RedirectToActionPermanent` 方法（用于永久重定向）更优雅地重定向到操作方法。这些方法只是 `RedirectToRoute` 方法的包装器，允许你为操作方法和控制器指定值，而无需创建匿名类型，如清单 17-29 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public ViewResult Index() {
            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;
            return View();
        }

        public RedirectToActionResult Redirect() => RedirectToAction("Index");
    }
}
```
清单 17-29：在 `ExampleController.cs` 文件中使用 `RedirectToAction` 方法进行重定向

如果你只指定一个操作方法，则假定你引用的是当前控制器中的操作方法。如果你想重定向到另一个控制器，则需要将控制器名称作为参数提供，如下所示：

```csharp
public RedirectToActionResult Redirect() => RedirectToAction("Index", "Home");
```

还有其他重载版本可用于为 URL 生成提供附加值。这些值使用匿名类型表示，这虽然在一定程度上削弱了便捷方法的目的，但仍能使你的代码更易于阅读。

> **注意**
> 你为操作方法和控制器提供的值在传递给路由系统之前不会被验证。你需要自行确保指定的目标确实存在。

## 单元测试：操作方法重定向

以下是对清单 17-29 中操作方法的单元测试：

```csharp
[Fact]
public void Redirection() {
    // 安排
    ExampleController controller = new ExampleController();

    // 执行
    RedirectToActionResult result = controller.Redirect();

    // 断言
    Assert.False(result.Permanent);
    Assert.Equal("Index", result.ActionName);
}
```

`RedirectToActionResult` 类提供了 `ControllerName` 和 `ActionName` 属性，使得无需解析 URL 即可轻松检查控制器创建的重定向。

# 使用临时数据

重定向会导致浏览器发送一个全新的 HTTP 请求，这意味着无法访问原始请求中的表单数据。这意味着`Data`方法不知道应该显示给用户的`name`和`city`值。

如果您需要从一个请求保留数据到另一个请求，那么您可以使用临时数据功能。临时数据与会话数据类似（我在第 9 章中使用过），不同之处在于临时数据值在读取时被标记为删除，并在请求处理完成后从数据存储中移除。这是 Post/Redirect/Get 模式中使重定向工作所需的短期数据的理想安排。临时数据功能通过`Controller`类的一个名为`TempData`的属性提供，如清单 17-31 所示。

> **注意**：临时数据依赖于会话中间件。请参阅本章开头部分，了解`project.json`文件中所需的 NuGet 包列表以及`Startup`类的配置语句。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Text;
using ControllersAndActions.Infrastructure;

namespace ControllersAndActions.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            return View("SimpleForm");
        }

        [HttpPost]
        public RedirectToActionResult ReceiveForm(string name, string city) {
            TempData["name"] = name;
            TempData["city"] = city;
            return RedirectToAction(nameof(Data));
        }

        public ViewResult Data() {
            string name = TempData["name"] as string;
            string city = TempData["city"] as string;
            return View("Result", $"{name} lives in {city}");
        }
    }
}
```

清单 17-31. 在 HomeController.cs 文件中使用临时数据

`ReceiveForm`方法使用`TempData`属性（该属性返回一个字典）在将客户端重定向到`Data`操作之前存储`name`和`city`值。`Data`方法使用相同的`TempData`属性检索数据值，并使用它们创建将由视图显示的模型数据。

> **提示**：`TempData`字典还提供了一个`Peek`方法，允许您获取数据值而不将其标记为删除；以及一个`Keep`方法，可用于防止先前读取的值被删除。`Keep`方法不会永久保护一个值。如果再次读取该值，它将再次被标记为删除。如果您希望存储项目以便在请求处理完成后不会被删除，请使用会话数据。

# 返回不同类型的内容

HTML 不是您的操作方法可以生成的唯一响应类型，表 17-10 显示了可用于不同类型数据的内置操作结果。

**表 17-10. 内容操作结果**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `JsonResult` | `Json` | 此操作结果将对象序列化为 JSON 并返回给客户端。 |
| `ContentResult` | `Content` | 此操作结果发送一个响应，其主体包含指定的对象。 |
| `ObjectResult` | 不可用 | 此操作结果将使用内容协商将对象发送给客户端。 |
| `OkObjectResult` | `Ok` | 此操作结果将使用内容协商将对象发送给客户端，如果内容协商成功，则返回 HTTP 200 状态码。 |
| `NotFoundObjectResult` | `NotFound` | 此操作结果将使用内容协商将对象发送给客户端，如果内容协商成功，则返回 HTTP 404 状态码。 |

## 生成 JSON 响应

JavaScript 对象表示法（JSON）格式已成为在 Web 应用程序及其客户端之间传输数据的标准方式。JSON 在很大程度上取代了 XML 作为数据交换格式，因为它更易于使用，尤其是在编写客户端 JavaScript 时，因为 JSON 与 JavaScript 用于定义字面量数据值的语法密切相关。我将在第 20 章中回到 JSON 及其在 Web 应用程序中的角色，清单 17-32 展示了使用`Json`方法创建`JsonResult`对象。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public JsonResult Index() => Json(new[] { "Alice", "Bob", "Joe" });
    }
}
```

清单 17-32. 在 ExampleController.cs 文件中生成 JSON 响应

运行示例并请求`/Example` URL，您将看到一个响应，该响应以 JSON 格式表达了操作方法中的 C# `string`数组，如下所示：

```json
["Alice","Bob","Joe"]
```

某些浏览器会内联显示 JSON 结果，但其他浏览器（包括 Microsoft Explorer）要求您先将数据保存到文件中，然后才能检查它。

## 单元测试：非 HTML 操作结果

重要的是要记住，对操作方法进行单元测试时，应关注返回给格式化程序的数据本身，而非格式化过程本身——格式化由 MVC 处理，通常不在大多数测试项目的范围内。例如，以下是对清单 17-32 中操作方法的单元测试：

```csharp
...

[Fact]
public void JsonActionMethod() {
    // 准备
    ExampleController controller = new ExampleController();

    // 执行
    JsonResult result = controller.GetJson();

    // 断言
    Assert.Equal(new[] { "Alice", "Bob", "Joe" }, result.Value);
}

...
```

`JsonResult` 类提供了一个 `Value` 属性，该属性返回将被转换为 JSON 并发送给客户端的数据。在单元测试中，我将 `Value` 属性与期望的数据进行比较。

## 使用对象生成响应

许多应用程序只需要控制器返回 HTML 和 JSON 响应，并依赖静态文件支持来提供其他类型的内容，例如图片、JavaScript 文件和 CSS 样式表。但有时，您可能需要在响应中返回特定的内容类型，有一些操作结果可以帮助实现这一点。最简单的是 `ContentResult` 类，通过 `Content` 方法创建，用于发送一个 `string` 值，并可附带 MIME 内容类型。在清单 17-33 中，我使用了 `Content` 方法手动重新创建了上一节的 JSON 结果。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public ContentResult Index()
```

=> `Content("[\"Alice\",\"Bob\",\"Joe\"]", "application/json");`

}

}

清单 17-33.

在 `ExampleController.cs` 文件中手动创建 JSON 结果

```

当您的内容恰好是 `string` 格式，并且您知道客户端能够接受您指定的 MIME 类型时，这种操作结果非常有用。这种方法的风险在于，您可能会以客户端无法处理的格式发送响应。更稳健的方法是依赖内容协商，由 `ObjectResult` 执行，如清单 17-34 所示。

```

using Microsoft.AspNetCore.Mvc;

namespace ControllersAndActions.Controllers {

public class ExampleController : Controller {

public ObjectResult Index() => Ok(new string[] { "Alice", "Bob", "Joe" });

}

}

清单 17-34.

在 `ExampleController.cs` 文件中使用内容协商

```

“内容协商”这个术语听起来像是一个复杂的系统，用于在浏览器和应用程序之间找出通用格式，但实际上过程很简单。当浏览器发出 HTTP 请求时，它会包含 `Accept` 标头，指明它可以处理的格式。以下是我用于测试示例的 Google Chrome 浏览器版本中的标头：

```

Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8

```

支持的格式以 MIME 类型表示。MVC 有一组可用于数据值的格式，并将这些格式与浏览器支持的格式进行比较。MVC 首选的格式是 JSON，大多数情况下都会使用它，除非操作返回 `string` 值，此时会使用纯文本。有关内容协商过程及其实现方式的更多详细信息，请参阅第 20 章。

## 以文件内容响应

大多数应用程序依赖静态文件中间件来提供文件内容，但也有一组操作结果可用于向客户端发送文件，如表 17-11 所述。

**表 17-11. 文件操作结果**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `FileContentResult` | `File` | 此操作结果向客户端发送一个字节数组，并指定 MIME 类型。 |
| `FileStreamResult` | `File` | 此操作结果读取一个流并将内容发送给客户端。 |
| `VirtualFileResult` | `File` | 此操作结果从虚拟路径（相对于主机上的应用程序）读取流。 |
| `PhysicalFileResult` | `PhysicalFile` | 此操作结果从指定路径读取文件内容并将内容发送给客户端。 |

**警告**

使用这些操作结果时要小心，确保不会创建允许请求任意文件内容的应用程序。尤其不要从请求的任何部分或用户可以通过请求修改的任何数据存储中获取要发送文件的路径。

在清单 17-35 中，我使用了从 `Controller` 类继承的 `File` 方法，将 Bootstrap CSS 文件作为 `Example` 控制器上 `Index` 操作方法的结果返回。

```

using Microsoft.AspNetCore.Mvc;

namespace ControllersAndActions.Controllers {

public class ExampleController : Controller {

public VirtualFileResult Index()

=> File("/lib/bootstrap/dist/css/bootstrap.css", "text/css");

}

}

清单 17-35.

在 `ExampleController.cs` 文件中使用文件作为响应

```

为了使用此操作方法，我修改了 `SimpleForm.cshtml` 文件中的 `link` 元素，使其使用 `Url` 帮助器，如清单 17-36 所示。

```

@{ Layout = null; }

<!DOCTYPE html>

<html>

<head>

    <meta name="viewport" content="width=device-width" />

    <title>Controllers and Actions</title>

    <link rel="stylesheet" href="@Url.Action("Index", "Example")" />

</head>

<body>

    <form method="post">

        <table>

            <tr><td>Name:</td><td><input name="name" /></td></tr>

            <tr><td>City:</td><td><input name="city" /></td></tr>

            <tr><td colspan="2"><button type="submit">Submit</button></td></tr>

        </table>

    </form>

</body>

</html>

清单 17-36.

在 `SimplerForm.cshtml` 文件中定位操作方法

```

如果您运行示例并请求 `/Home` URL，发送到浏览器的 HTML 响应将包含以下元素：

```html

<link rel="stylesheet" href="/Example/Index" />

```

这将导致浏览器发送一个 HTTP 请求，目标指向清单 17-35 中的操作方法，该方法将发送对视图内容进行样式化所需的 CSS 文件。

**注意**

标签帮助器是提供 CSS 的更有用的工具，我将在第 25 章中介绍。

## 返回错误和 HTTP 代码

最后一组内置的 `ActionResult` 类可用于向客户端发送特定的错误消息和 HTTP 结果代码，如表 17-12 所述。大多数应用程序不需要这些功能，因为 ASP.NET Core 和 MVC 会自动生成这类结果。但是，如果您需要对发送给客户端的响应进行更直接的控制，它们会很有用。

**表 17-12. 状态码操作结果**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `StatusCodeResult` | `StatusCode` | 此操作结果向客户端发送指定的 HTTP 状态码。 |
| `OkResult` | `Ok` | 此操作结果向客户端发送 HTTP 200 状态码。 |
| `CreatedResult` | `Created` | 此操作结果向客户端发送 HTTP 201 状态码。 |
| `CreatedAtActionResult` | `CreatedAtAction` | 此操作结果向客户端发送 HTTP 201 状态码，并在 Location 标头中附带一个指向某个操作和控制器的 URL。 |
| `CreatedAtRouteResult` | `CreatedAtRoute` | 此操作结果向客户端发送 HTTP 201 状态码，并在 Location 标头中附带一个由特定路由生成的 URL。 |
| `BadRequestResult` | `BadRequest` | 此操作结果向客户端发送 HTTP 400 状态码。 |
| `UnauthorizedResult` | `Unauthorized` | 此操作结果向客户端发送 HTTP 401 状态码。 |
| `NotFoundResult` | `NotFound` | 此操作结果向客户端发送 HTTP 404 状态码。 |
| `UnsupportedMediaTypeResult` | `None` | 此操作结果向客户端发送 HTTP 415 状态码。 |

### 发送特定的 HTTP 结果代码

您可以通过 `StatusCode` 方法向浏览器发送特定的 HTTP 状态码，该方法会创建一个 `StatusCodeResult` 对象，如代码清单 17-37 所示。

```csharp

using Microsoft.AspNetCore.Mvc;

using Microsoft.AspNetCore.Http;

namespace ControllersAndActions.Controllers {

public class ExampleController : Controller {

public StatusCodeResult Index()

=> StatusCode(StatusCodes.Status404NotFound);

}

}
```

`StatusCode`方法接受一个`int`值，您可以直接使用它来指定状态码。`Microsoft.AspNetCore.Http`命名空间中的`StatusCodes`类定义了HTTP支持的所有状态码的字段。在代码清单中，我使用了`Status404NotFound`字段来返回404状态码，表示请求的资源不存在。

## 使用便捷类发送404结果

表17-12中列出的其他操作结果扩展或依赖于`StatusCodeResult`类，它们提供了一种更便捷的方式来发送特定状态码。我可以使用更便捷的`NotFoundResult`类实现与代码清单17-37相同的效果，该类派生自`StatusCodeResult`，并可以通过控制器的`NotFound`便捷方法创建，如代码清单17-38所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public StatusCodeResult Index() => NotFound();
    }
}
```

## 单元测试：HTTP状态码

`StatusCodeResult`类遵循您在其他结果类型中看到的模式，并通过一组属性公开其状态。在本例中，`StatusCode`属性返回数字形式的HTTP状态码，而`StatusDescription`属性返回关联的描述性字符串。以下测试方法针对代码清单17-38中的操作方法：

```csharp
...
[Fact]
public void NotFoundActionMethod() {
    // Arrange
    ExampleController controller = new ExampleController();
    // Act
    StatusCodeResult result = controller.Index();
    // Assert
    Assert.Equal(404, result.StatusCode);
}
...
```

## 理解其他操作结果类

一些额外的操作结果类与我将在其他章节中描述的MVC功能密切相关。表17-13列出了这些类以及描述它们所关联功能的章节。

**表17-13. 其他操作结果类**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `PartialViewResult` | `PartialView` | 此操作结果用于选择分部视图，如第21章所述。 |
| `ViewComponentResult` | `ViewComponent` | 此操作结果用于选择视图组件，如第22章所述。 |
| `EmptyResult` | 无 | 此操作结果类不执行任何操作，并向客户端生成空响应。 |
| `ChallengeResult` | 无 | 此操作结果用于强制执行请求中的安全策略。详情请参见第30章。 |

# 总结

控制器是MVC设计模式中的关键构建块之一，也是MVC开发的核心。在本章中，您了解了如何使用基本的C#类创建POCO控制器，以及如何从`Controller`基类提供的便利中受益。您看到了操作结果在MVC控制器中的作用，以及它们如何简化单元测试。我向您展示了从操作方法接收输入和生成输出的不同方式，并演示了使这一过程简单灵活的内置操作结果。在下一章中，我将描述一个最让ASP.NET开发人员感到困惑，但对有效的MVC开发至关重要的功能：依赖注入。

# 18. 依赖注入

在本章中，我将描述依赖注入（DI），这是一种有助于创建灵活应用程序并简化单元测试的技术。依赖注入可能是一个难以理解的主题，无论是关于它为什么有用，还是如何执行。为此，我将循序渐进，从构建应用程序组件的传统方式开始，逐步解释依赖注入的工作原理及其重要性。表18-1将依赖注入置于上下文中。

**表18-1. 将依赖注入置于上下文中**

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 依赖注入使得创建松散耦合的组件变得容易，这通常意味着组件消费由接口定义的功能，而无需直接了解正在使用哪些实现类。 |
| 它为什么有用？ | 依赖注入通过更改实现接口（这些接口定义了应用程序功能）的组件，使得更改应用程序的行为变得更加容易。它还使得组件更容易被隔离以进行单元测试。 |
| 如何使用它？ | `Startup`类用于指定哪些实现类用于交付应用程序使用的接口所指定的功能。当创建新对象（如控制器）来处理请求时，它们会自动获得所需的实现类实例。 |
| 是否有任何陷阱或限制？ | 主要限制是类将其对服务的使用声明为构造函数参数，这可能导致构造函数的唯一作用是接收依赖项并将其分配给实例字段。 |
| 是否有替代方案？ | 您不必在自己的代码中使用依赖注入，但了解它的工作原理是有帮助的，因为MVC使用它来为开发人员提供功能。 |
| 自MVC 5以来是否有变化？ | 以前版本的ASP.NET MVC旨在支持依赖注入，但您必须选择并安装第三方工具才能使其工作。在ASP.NET Core MVC中，一个完整的DI实现作为ASP.NET的一部分包含在内，并被MVC内部广泛使用，尽管它可以用第三方包替换。 |

表18-2总结了本章内容。

**表18-2. 章节总结**

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 创建松散耦合的组件 | 通过接口隔离类，并使用外部映射将它们连接起来 | 1–18 |
| 在组件（如控制器）中声明依赖项 | 定义组件所需类型的构造函数参数 | |
| 配置服务映射 | 将映射添加到`Startup`类 | 20, 22–28 |
| 对具有依赖项的组件进行单元测试 | 创建服务接口的模拟实现，并在单元测试中创建组件时将其作为构造函数参数传递 | |
| 指定实现对象的创建方式 | 使用适合所管理服务的生命周期方法创建服务映射 | 29, 30, 32, 33 |
| 在运行时更改实现类 | 使用接受工厂函数的生命周期方法。 | |
| 在控制器中为单个操作方法接收依赖项 | 使用操作注入。 | |
| 在控制器中手动请求实现对象 | 使用`HttpContext.RequestServices`属性。 | |

## 准备示例项目

在本章中，我使用ASP.NET Core Web应用程序（.NET Core）模板创建了一个名为`DependencyInjection`的新空项目。我将所需的NuGet包添加到了`project.json`文件的`dependencies`部分，并在`tools`部分设置了Razor工具，如清单18-1所示。我删除了本章不需要的部分。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    }
  },
  "tools": {
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": { "emitEntryPoint": true, "preserveCompilationContext": true }
}
```

# 依赖注入

```json
"runtimeOptions": {
    "configProperties": { "System.GC.Server": true }
}
```

**清单 18-1. 在 `project.json` 文件中添加包**

清单 18-2 展示了 `Startup` 类，它配置了 NuGet 包提供的功能。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace DependencyInjection {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }
        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 18-2. `Startup.cs` 文件的内容**

### 创建模型和仓库

本章的示例需要一个简单的模型，我通过创建 `Models` 文件夹并添加一个名为 `Product.cs` 的类文件来创建该模型，并用它来定义清单 18-3 中所示的类。

```csharp
namespace DependencyInjection.Models {
    public class Product {
        public string Name { get; set; }
        public decimal Price { get; set; }
    }
}
```

**清单 18-3. `Models` 文件夹中 `Product.cs` 文件的内容**

为了管理模型，我向 `Models` 文件夹添加了一个名为 `IRepository.cs` 的类，并用它来定义清单 18-4 中所示的接口。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public interface IRepository {
        IEnumerable<Product> Products { get; }
        Product this[string name] { get; }
        void AddProduct(Product product);
        void DeleteProduct(Product product);
    }
}
```

**清单 18-4. `Models` 文件夹中 `IRepository.cs` 文件的内容**

该接口定义了对 `Product` 对象集合可以执行的操作。为了提供该接口的实现，我向 `Models` 文件夹添加了一个名为 `MemoryRepository.cs` 的类文件，并定义了清单 18-5 中所示的类。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public class MemoryRepository : IRepository {
        private Dictionary<string, Product> products;
        public MemoryRepository() {
            products = new Dictionary<string, Product>();
            new List<Product> {
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M },
                new Product { Name = "Soccer ball", Price = 19.50M }
            }.ForEach(p => AddProduct(p));
        }
        public IEnumerable<Product> Products => products.Values;
        public Product this[string name] => products[name];
        public void AddProduct(Product product) => products[product.Name] = product;
        public void DeleteProduct(Product product) => products.Remove(product.Name);
    }
}
```

**清单 18-5. `MemoryRepository.cs` 文件的内容**

`MemoryRepository` 类使用字典将其模型对象存储在内存中。这意味着没有持久化存储，停止或重启应用程序会将模型重置为构造函数中创建的示例数据对象。对于真实项目来说，这不是一种明智的方法，但对于本章来说已经足够了，本章的重点是应用程序工作的另一个方面。

### 创建控制器和视图

我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它来定义清单 18-6 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View();
    }
}
```

**清单 18-6. `Controllers` 文件夹中 `HomeController.cs` 文件的内容**

该控制器只有一个操作方法，它使用 `View` 方法创建一个将呈现默认视图的 `ViewResult`。为了创建与该操作方法关联的视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的 Razor 文件。清单 18-7 显示了我添加到视图中的标记。

```html
@model IEnumerable<Product>
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head>
    <title>Dependency Injection</title>
</head>
<body>
    <h2>ViewData</h2>
    @if (ViewData.Count > 0) {
        <table>
            @foreach (var kvp in ViewData) {
                <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
            }
        </table>
    }
    <h2>Products</h2>
    <table>
        <thead><tr><th>Name</th><th>Price</th></tr></thead>
        <tbody>
            @if (Model == null) {
                <tr><td colspan="2">No Model Data</td></tr>
            } else {
                @foreach (var p in Model) {
                    <tr>
                        <td>@p.Name</td>
                        <td>@string.Format("{0:C2}", p.Price)</td>
                    </tr>
                }
            }
        </tbody>
    </table>
</body>
</html>
```

**清单 18-7. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容**

该视图使用 `Product` 对象的枚举进行强类型化，视图的主要内容是一个 HTML 表格。如果控制器没有提供任何模型数据，则表格中仅显示一条消息。如果有模型数据，则为枚举中的每个 `Product` 对象向表格添加一行。还有一个表格，如果视图包中有任何键和值，则会枚举它们，否则隐藏。我将在本章后面使用这个表格。

该视图依赖于 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了 `bower.json` 文件，并将 Bootstrap 包添加到了 `dependencies` 部分，如清单 18-8 所示。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6"
  }
}
```

# 依赖注入

**清单 18-8. 在 `bower.json` 文件中添加 Bootstrap 包**

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置内置的标签助手以供 Razor 视图使用，并导入模型命名空间，如清单 18-9 所示。

```csharp
@using DependencyInjection.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 18-9. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容**

## 创建单元测试项目

我使用了 `Class Library (.NET Core)` 模板创建了一个名为 `DependencyInjection.Tests` 的项目，放在我添加到 Visual Studio 解决方案的 `test` 文件夹中，遵循第 7 章所述的过程。我将 `project.json` 文件的默认内容替换为清单 18-10 所示的配置。

```json
{
  "version": "1.0.0-*",
  "testRunner": "xunit",
  "dependencies": {
    "Microsoft.NETCore.App": {
      "type": "platform",
      "version": "1.0.0"
    },
    "xunit": "2.1.0",
    "dotnet-test-xunit": "2.2.0-preview2-build1029",
    "DependencyInjection": "1.0.0",
    "moq.netcore": "4.4.0-beta8",
    "System.Diagnostics.TraceSource": "4.0.0"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  }
}
```

*清单 18-10. `DependencyInjection.Tests` 项目中 `project.json` 文件的内容*

如果你运行该应用程序，你将看到如图 18-1 所示的结果。

![A338050_6_En_18_Fig1_HTML.jpg](img/A338050_6_En_18_Fig1_HTML.jpg)

*图 18-1. 运行示例应用程序*

## 创建松散耦合的组件

图 18-1 没有显示模型数据的原因，是因为需要将模型数据传递给其视图的 `HomeController` 类与包含模型数据的 `MemoryRepository` 类之间没有关系。在 MVC 应用程序中连接组件时，目标是能够轻松地用同一功能的替代实现来替换组件。

能够替换组件可以实现有效的单元测试，使得在不同托管环境（如开发和生产服务器）中轻松更改应用程序行为成为可能，并简化了长期应用程序维护。

在接下来的章节中，我将首先解释替代方法及其带来的问题。这看起来可能是一种解释依赖注入特性的间接方式，但 DI 面临的挑战之一是，它解决的问题在编写代码时并不总是显而易见，并且只在开发周期的后期才会出现。

## 审视依赖注入

依赖注入是读者最常联系我讨论的话题之一。大约一半的邮件抱怨我“强迫”他们使用 DI。奇怪的是，另一半则抱怨我没有足够强调 DI 的好处，其他读者可能没有意识到它有多有用。

依赖注入可能是一个难以理解的话题，其价值也存在争议。DI 可以是一个有用的工具，但并非每个人都喜欢它——或需要它。

如果你不进行单元测试，或者你正在一个小型、自包含且稳定的项目上工作，DI 提供的好处有限。理解 DI 的工作原理仍然有帮助，因为 DI 用于访问一些重要的 MVC 特性，但你并不总是需要在编写的控制器和其他类中全面采用 DI。

我在自己的项目中使用 DI，主要是因为我发现项目常常会走向意想不到的方向，能够轻松地用新实现替换组件可以为我节省大量繁琐且容易出错的更改。我宁愿在项目开始时付出一些努力，也不愿以后进行复杂的编辑。我对依赖注入并不教条——它解决的问题并非在每个项目中都会出现。只有你自己能确定你的项目是否需要 DI，也只有你自己能评估其收益和成本。

## 检查紧密耦合的组件

对于大多数开发者来说，自然的倾向是采取最直接的方式解决问题。对于示例应用程序，这意味着使用 `new` 关键字来创建控制器为了获取模型数据所需的仓库对象，如清单 18-11 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View(new MemoryRepository().Products);
    }
}
```

*清单 18-11. 在 `HomeController.cs` 文件中实例化仓库*

这段代码的好处是它能工作。如果你运行应用程序，你将在浏览器中看到模型对象的详细信息，如图 18-2 所示。

![A338050_6_En_18_Fig2_HTML.jpg](img/A338050_6_En_18_Fig2_HTML.jpg)

*图 18-2. 显示模型数据*

坏消息是 `Home` 控制器和 `MemoryRepository` 类现在紧密耦合，这意味着我无法在不修改 `HomeController` 类的情况下替换仓库。正如我在第 7 章中解释的，执行有效的单元测试意味着能够隔离单个组件，但我无法在不隐式测试仓库类的情况下测试清单 18-11 中的 `Index` 操作方法。如果我的单元测试失败，我将不知道问题是出在控制器、仓库还是仓库所依赖的其他组件。实际上，`Home` 控制器和 `MemoryRepository` 形成了一个单一的个体单元，如图 18-3 所示。

![A338050_6_En_18_Fig3_HTML.jpg](img/A338050_6_En_18_Fig3_HTML.jpg)

*图 18-3. 紧密耦合组件的影响*

## 为单元测试解耦组件

在第 7 章中，我使用一个属性通过仓库类实现的接口来存储对它的引用，这允许我为单元测试创建一个模拟仓库。清单 18-12 展示了将此方法应用于本章示例应用程序中的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        public IRepository Repository { get; set; } = new MemoryRepository();
        public ViewResult Index() => View(Repository.Products);
    }
}
```

*清单 18-12. 在 `HomeController.cs` 文件中为仓库使用属性*

如果你想要进行单元测试，这种技术是完全可行的，因为它允许你通过在单元测试中调用操作方法之前设置 `Repository` 属性来隔离控制器类。

我向 `DependencyInjection.Tests` 项目添加了一个名为 `DITests.cs` 的类文件，并用它来定义清单 18-13 中所示的单元测试，该测试在操作控制器之前使用 `Repository` 属性设置一个假仓库。

```csharp
using DependencyInjection.Controllers;
using DependencyInjection.Models;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;

namespace Tests {
    public class DITests {
        [Fact]
        public void ControllerTest() {
            // Arrange
            var data = new[] { new Product { Name = "Test", Price = 100 } };
            var mock = new Mock<IRepository>();
            mock.SetupGet(m => m.Products).Returns(data);
            HomeController controller = new HomeController {
                Repository = mock.Object
            };

            // Act
            ViewResult result = controller.Index();

            // Assert
            Assert.Equal(data, result.ViewData.Model);
        }
    }
}
```

# 清单 18-13. 在单元测试项目的 DITests.cs 文件中测试控制器

`Repository`属性允许我隔离控制器，并为在操作方法创建的`ViewResult`中检查提供测试数据。这仅部分解决了紧密耦合组件的问题，因为当应用程序运行时，你无法设置`Repository`属性。正如我在第 17 章中解释的，MVC 负责实例化控制器以处理请求，并且它对`Repository`属性的特殊重要性一无所知。这种技术产生的效果是，控制器和存储库在单元测试时是松散耦合的，但在应用程序运行时是紧密耦合的，如图 18-4 所示。

![A338050_6_En_18_Fig4_HTML.jpg](img/A338050_6_En_18_Fig4_HTML.jpg)

图 18-4. 添加存储库属性的效果

### 使用类型代理

下一个逻辑步骤是将关于使用哪个存储库接口实现的决定从控制器类中移出，并放到应用程序的其他地方。为了演示这是如何工作的，我在示例应用程序中添加了一个`Infrastructure`文件夹，并在其中添加了一个名为`TypeBroker.cs`的类文件，其内容如清单 18-14 所示。

```csharp
using DependencyInjection.Models;
using System;

namespace DependencyInjection.Infrastructure {
    public static class TypeBroker {
        private static Type repoType = typeof(MemoryRepository);
        private static IRepository testRepo;

        public static IRepository Repository =>
            testRepo ?? Activator.CreateInstance(repoType) as IRepository;

        public static void SetRepositoryType<T>() where T : IRepository =>
            repoType = typeof(T);

        public static void SetTestObject(IRepository repo) {
            testRepo = repo;
        }
    }
}
```

清单 18-14. Infrastructure 文件夹中 TypeBroker.cs 文件的内容

`TypeBroker`类定义了一个`Repository`属性，该属性返回实现`IRepository`接口的新对象。`Repository`属性使用的实现类由`repoType`字段的值决定，该字段默认为`MemoryRepository`，但可以通过调用`SetRepositoryType`方法来更改。

为了支持单元测试，`SetTestObject`方法允许使用特定的对象。在清单 18-15 中，我更新了`Home`控制器，使其从代理获取存储库对象。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        public IRepository Repository { get; } = TypeBroker.Repository;
        public ViewResult Index() => View(Repository.Products);
    }
}
```

清单 18-15. 在 HomeController.cs 文件中使用类型代理

现在示例应用程序中有一组更复杂的关系，如图 18-5 所示。需要注意的关键点是，控制器类和存储库类之间没有直接关系——一切都通过接口和代理进行中介。这意味着可以在不更改控制器的情况下更改存储库类。

![A338050_6_En_18_Fig5_HTML.jpg](img/A338050_6_En_18_Fig5_HTML.jpg)

图 18-5. 添加类型代理的效果

为了演示类型代理的使用，我在`Models`文件夹中添加了一个名为`AlternateRepository.cs`的类文件，并用它定义了`IRepository`接口的另一个实现，如清单 18-16 所示。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public class AlternateRepository : IRepository {
        private Dictionary<string, Product> products;

        public AlternateRepository() {
            products = new Dictionary<string, Product>();
            new List<Product> {
                new Product { Name = "Corner Flags", Price = 34.95 M },
                new Product { Name = "Stadium", Price = 79500 M }
            }.ForEach(p => AddProduct(p));
        }

        public IEnumerable<Product> Products => products.Values;
        public Product this[string name] => products[name];
        public void AddProduct(Product product) =>
            products[product.Name] = product;
        public void DeleteProduct(Product product) =>
            products.Remove(product.Name);
    }
}
```

清单 18-16. Models 文件夹中 AlternateRepository.cs 文件的内容

在真实的应用程序中，替代存储库可能以不同的格式存储数据，或使用不同类型的持久化。在此示例中，`AlternateRepository`类和`MemoryRepository`类之间的区别在于它们实例化时创建的模型数据。为了使用`AlternateRepository`类，我在`Startup`类的`ConfigureServices`方法中配置了类型代理，如清单 18-17 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;

namespace DependencyInjection {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            TypeBroker.SetRepositoryType<AlternateRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 18-17. 在 Startup.cs 文件中配置类型代理

你可以通过启动应用程序来查看更改的效果，它将显示新存储库类提供的数据，如图 18-6 所示。

![A338050_6_En_18_Fig6_HTML.jpg](img/A338050_6_En_18_Fig6_HTML.jpg)

图 18-6. 更改存储库类

类型代理允许使用特定的对象作为存储库，这使得可以编写如清单 18-18 所示的单元测试。

```csharp
using DependencyInjection.Controllers;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;

namespace Tests {
    public class DITests {
        [Fact]
        public void ControllerTest() {
            // Arrange
```

# 依赖注入

## 引入 ASP.NET 依赖注入

在上一节中，我逐步介绍了将控制器类与其提供模型数据的存储库分离的过程。`HomeController`类现在可以获取`IRepository`接口的实现，而无需知道正在使用哪个类或如何实例化它。关于哪个`IRepository`类的知识包含在`TypeBroker`类中，任何其他需要访问存储库的控制器都可以使用它，并且它可以用于应用测试对象。

总体效果是应用程序更加灵活，但仍有一些粗糙之处。最大的缺点是我必须为想要通过代理管理的每个新类型添加新的方法和属性。我可以重写`TypeBroker`类使其更通用，但没有必要，因为 ASP.NET Core 提供了相同功能的更流畅版本，其打包方式使其更易于使用，并且不需要任何特殊的类。

## 准备依赖注入

## 依赖注入

依赖注入（DI）这个术语描述了一种创建松散耦合组件的替代方法，它已集成到 ASP.NET Core 平台中，并由 MVC 自动使用，这意味着控制器和其他组件无需了解它们所需类型的创建方式。清单 18-19 展示了我如何为 DI 准备 `Home` 控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Products);
    }
}
```

清单 18-19. 在 `HomeController.cs` 文件中为依赖注入做准备

控制器将其依赖项声明为构造函数参数。这解释了该术语的第一部分：“依赖注入”中的依赖项是创建类的新实例所需的对象。在此例中，控制器类声明了对 `IRepository` 接口的依赖。

在 ASP.NET Core 中，一个称为服务提供者的组件负责将接口映射到用于满足依赖关系的实现类型。

当需要新控制器时，MVC 会要求服务提供者创建 `HomeController` 类的新实例。服务提供者检查 `HomeController` 构造函数以确定其依赖项，创建所需的服务对象，并将它们注入到 `HomeController` 构造函数中，以创建可用于处理请求的新控制器。这是依赖注入的核心过程，因此为了清晰起见，我将重申一遍：

1.  MVC 收到对 `Home` 控制器上某个操作方法的新请求。
2.  MVC 向 ASP.NET 服务提供者组件请求 `HomeController` 类的新实例。
3.  服务提供者检查 `HomeController` 构造函数，发现它依赖于 `IRepository` 接口。
4.  服务提供者查阅其映射，找到被告知用于处理 `IRepository` 接口依赖关系的实现类。
5.  服务提供者创建实现类的新实例。
6.  服务提供者使用实现对象作为构造函数参数，创建一个新的 `HomeController` 对象。
7.  服务提供者将新创建的 `HomeController` 对象返回给 MVC，MVC 使用它来处理传入的 HTTP 请求。

总体效果与自定义类型代理类相同，但一个重要的优势是依赖注入过程已集成到 MVC 中，这意味着每当创建控制器类时都会使用服务提供者组件。这使得控制器类可以声明依赖项，而无需了解它们将如何被解析。你只需编写将依赖项声明为构造函数参数的控制器类，然后让 MVC 和服务提供者组件处理其余部分。

> **注意**：本章中的所有示例都使用 ASP.NET Core 自带的內建依赖注入系统。有一些第三方包可以作为內建功能的即插即用替代品，并提供增强功能和附加特性。流行的包包括 Autofac 和 StructureMap，尽管在撰写本文时，需要额外的包才能将它们集成到 ASP.NET Core 中。你可以在 [`http://github.com/aspnet/DependencyInjection/blob/dev/README.md`](http://github.com/aspnet/DependencyInjection/blob/dev/README.md) 找到详细信息，不过随着对 ASP.NET Core 的支持被集成到主要的 DI 包中，所列出的包可能会过时。

## 配置服务提供者

通过 `HomeController` 构造函数声明依赖项破坏了应用程序，运行项目即可看到。当 MVC 尝试创建 `HomeController` 类的实例来处理请求时，会遇到如图 18-7 所示的错误。

![A338050_6_En_18_Fig7_HTML.jpg](img/A338050_6_En_18_Fig7_HTML.jpg)

图 18-7. 运行示例项目

要解析依赖项，必须配置服务提供者，使其知道如何解析服务依赖项。目前，服务提供者没有该信息，因此在被要求创建 `HomeController` 对象时抛出了异常，因为它不知道如何解析对 `IRepository` 接口的依赖。

服务提供者的配置在 `Startup` 类中定义，以便在应用程序开始接收请求之前服务就已就位。在清单 18-20 中，我配置了服务提供者，使其知道如何处理对 `IRepository` 接口的依赖。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;

namespace DependencyInjection {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IRepository, MemoryRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 18-20. 在 `Startup.cs` 文件中配置服务提供者

依赖注入是通过在 `ConfigureServices` 方法接收的 `IServiceCollection` 对象上调用的扩展方法来配置的。我在清单中使用的 `AddTransient` 扩展方法告诉服务提供者如何处理依赖项（我将在本章后面更详细地描述）。映射使用类型参数表示，第一个类型是接口，第二个类型是实现类。

```csharp
...
services.AddTransient<IRepository, MemoryRepository>();
...
```

此语句告诉服务提供者通过创建 `MemoryRepository` 对象来解析对 `IRepository` 接口的依赖。如果运行应用程序，你将看到 `HomeController` 构造函数声明的依赖项被解析，并且控制器可以访问模型数据，如图 18-8 所示。

![A338050_6_En_18_Fig8_HTML.jpg](img/A338050_6_En_18_Fig8_HTML.jpg)

图 18-8. 配置依赖注入

## 对具有依赖项的控制器进行单元测试

使用构造函数接收依赖项使得对控制器进行单元测试变得容易。清单 18-21 展示了针对清单 18-20 中控制器的单元测试。

```csharp
using DependencyInjection.Controllers;
```

## 清单 18-21. 在单元测试项目的 DITests.cs 文件中测试控制器

```csharp
using DependencyInjection.Models;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Xunit;

namespace Tests {
    public class DITests {
        [Fact]
        public void ControllerTest() {
            // 准备
            var data = new[] { new Product { Name = "Test", Price = 100 } };
            var mock = new Mock<IRepository>();
            mock.SetupGet(m => m.Products).Returns(data);
            HomeController controller = new HomeController(mock.Object);

            // 执行
            ViewResult result = controller.Index();

            // 断言
            Assert.Equal(data, result.ViewData.Model);
        }
    }
}
```

只要传递给构造函数的对象实现了正确的接口，控制器就不知道也不关心它是什么类型的对象。这使我能够使用模拟仓库，而无需依赖任何可能影响测试结果的外部类（例如类型代理）。

## 使用依赖链

当服务提供者需要解析依赖时，它会检查已配置使用的类型，看该类型是否也有需要解析的依赖。这样，你可以创建一条依赖链，所有依赖都在运行时解析，并且都可以通过`Startup`类中的配置进行管理。为了演示依赖链，我在`Models`文件夹中添加了一个名为`IModelStorage.cs`的类文件，并用它定义了清单 18-22 中所示的接口。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public interface IModelStorage {
        IEnumerable<Product> Items { get; }
        Product this[string key] { get; set; }
        bool ContainsKey(string key);
        void RemoveItem(string key);
    }
}
```

该接口定义了`Product`对象的简单存储机制的行为。为了实现这个接口，我在`Models`文件夹中添加了一个名为`DictionaryStorage.cs`的类文件，并用它定义了清单 18-23 中所示的类。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public class DictionaryStorage : IModelStorage {
        private Dictionary<string, Product> items
            = new Dictionary<string, Product>();

        public Product this[string key] {
            get { return items[key]; }
            set { items[key] = value; }
        }

        public IEnumerable<Product> Items => items.Values;
        public bool ContainsKey(string key) => items.ContainsKey(key);
        public void RemoveItem(string key) => items.Remove(key);
    }
}
```

`DictionaryStorage`类通过使用强类型字典来存储模型对象，从而实现了`IModelStorage`接口。这个功能目前包含在`MemoryRepository`类中，在真实项目中使用接口将其分离出来价值不大，但它是一个有用的示例，展示了如何在不给示例应用程序增加过多额外复杂性的情况下使用依赖注入。

在清单 18-24 中，我更新了`MemoryRepository`类，使其声明对`IModelStorage`接口的依赖，但不知道运行时将使用的实现类。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public class MemoryRepository : IRepository {
        private IModelStorage storage;

        public MemoryRepository(IModelStorage modelStore) {
            storage = modelStore;
            new List<Product> {
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M },
                new Product { Name = "Soccer ball", Price = 19.50M }
            }.ForEach(p => AddProduct(p));
        }

        public IEnumerable<Product> Products => storage.Items;
        public Product this[string name] => storage[name];

        public void AddProduct(Product product) =>
            storage[product.Name] = product;

        public void DeleteProduct(Product product) =>
            storage.RemoveItem(product.Name);
    }
}
```

如果你运行应用程序，你会看到服务提供者抛出异常，并显示以下消息：

```
InvalidOperationException: Unable to resolve service for type 'DependencyInjection.Models.IModelStorage' while attempting to activate 'DependencyInjection.Models.MemoryRepository'.
```

这表明服务提供者正在沿着依赖链工作。当被要求创建一个新的控制器时，它检查了`HomeController`构造函数，发现对`IRepository`接口的依赖，该接口知道应该用`MemoryRepository`对象来解析。然后，服务提供者检查了`MemoryRepository`构造函数，该构造函数依赖于`IModelStorage`接口。配置没有指定如何解析`IModelStorage`依赖，这意味着无法创建`MemoryRepository`对象，进而也无法创建`HomeController`对象。服务提供者无法向 MVC 提供处理请求所需的对象，因此抛出异常。

我需要一个类型映射，告诉服务提供者如何解析对`IModelStorage`的依赖，我已在清单 18-25 中将其添加到应用程序配置中。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;

namespace DependencyInjection {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IRepository, MemoryRepository>();
            services.AddTransient<IModelStorage, DictionaryStorage>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

通过这一添加，服务提供者可以满足链中的两个依赖，并能够创建处理请求所需的一组对象：一个`DictionaryStorage`对象被注入到`MemoryRepository`构造函数中，而`MemoryRepository`又被注入到`HomeController`构造函数中。依赖链不仅仅是一个巧妙的技巧；它允许通过组合易于隔离测试且易于更改的组件来构建复杂功能，以适应项目不断变化的需求。

## 对具体类型使用依赖注入

依赖注入也可以用于具体类型，这些类型不通过接口访问。虽然这没有提供使用接口的松耦合优势，但它本身是一种有用的技术，因为它允许在应用程序中的任何位置访问对象，并将具体类型置于生命周期管理之下，我将在本章后面描述这一点。

为了演示，我在`Models`文件夹中添加了一个名为`ProductTotalizer.cs`的类文件，并用它定义了清单 18-26 中所示的类。

```csharp
using System.Linq;

namespace DependencyInjection.Models {

    public class ProductTotalizer {

        public ProductTotalizer(IRepository repo) {

            Repository = repo;

        }

        public IRepository Repository { get; set; }

        public decimal Total => Repository.Products.Sum(p => p.Price);

    }

}
```

这个类并没有做什么特别有用的事情，但它确实依赖于`IRepository`接口，这意味着使用依赖注入将使用适用于应用程序其余部分的配置来解析此依赖。在清单 18-27 中，我将`ProductTotalizer`类声明为`HomeController`类的依赖。

```csharp
using Microsoft.AspNetCore.Mvc;

using DependencyInjection.Models;

using DependencyInjection.Infrastructure;

namespace DependencyInjection.Controllers {

    public class HomeController : Controller {

        private IRepository repository;

        private ProductTotalizer totalizer;

        public HomeController(IRepository repo, ProductTotalizer total) {

            repository = repo;

            totalizer = total;

        }

        public ViewResult Index() {

            ViewBag.Total = totalizer.Total;

            return View(repository.Products);

        }

    }

}
```

**清单 18-27.** 在 `HomeController.cs` 文件中添加依赖项

`Index` 操作添加了一个视图包属性，其中包含 `ProductTotalizer` 类生成的总计值，该值将显示在我于本章开头添加到 `Index.cshtml` 视图的视图包值表格中。最后一步是告知服务提供者如何处理 `ProductTotalizer` 请求，如清单 18-28 所示。

```csharp
...

public void ConfigureServices(IServiceCollection services) {

    services.AddTransient<IRepository, MemoryRepository>();

    services.AddTransient<IModelStorage, MemoryStorage>();

    services.AddTransient<ProductTotalizer>();

    services.AddMvc();

}

...
```

**清单 18-28.** 在 `Startup.cs` 文件中配置服务提供者

在这种情况下，服务类型与实现类型之间没有映射关系，因此存在一个 `AddTransient` 扩展方法的重载，它接受一个单一类型参数，告知服务提供者应实例化 `ProductTotalizer` 类来解析对此类型的依赖。

这种方法（与在控制器中直接实例化具体类相反）的优势在于：服务提供者将解析具体类声明的所有依赖项，并且你可以更改配置，以便使用更专门的子类来解析具体类的依赖项。具体类由服务提供者管理，并且也受我将在下一章描述的生命周期特性约束。如果你运行应用程序，将看到模型中 `Product` 对象的总计值被显示出来，如图 18-9 所示。

![A338050_6_En_18_Fig9_HTML.jpg](img/A338050_6_En_18_Fig9_HTML.jpg)

**图 18-9.** 为类使用依赖注入

## 理解服务生命周期

在上一节中，我使用了 `AddTransient` 扩展方法来告知服务提供者应如何处理对 `IRepository` 和 `IModelStorage` 接口的依赖。`AddTransient` 方法是定义类型映射的四种不同方式之一。表 18-3 描述了告知服务提供者如何解析依赖项的扩展方法。表 18-3 中显示的方法都使用类型参数，但也有可用的扩展方法接受 `Type` 对象作为参数，这在需要在运行时生成映射时非常有用。

**表 18-3.** 服务提供者依赖注入扩展方法

| 名称 | 描述 |
| --- | --- |
| `AddTransient<service, implType>()` | 此方法告知服务提供者为服务类型的每个依赖项创建实现类型的新实例。请参阅“使用瞬态生命周期”部分。 |
| `AddTransient<service>()` | 此方法用于注册单一类型，该类型将为每个依赖项实例化，如“为具体类型使用依赖注入”部分所述。 |
| `AddTransient<service>(factoryFunc)` | 此方法用于注册一个工厂函数，该函数将被调用来为服务类型的每个依赖项创建实现对象，如“使用工厂函数”部分所述。 |
| `AddScoped<service, implType>()` `AddScoped<service>()` `AddScoped<service>(factoryFunc)` | 这些方法告知服务提供者重用实现类型的实例，以便与共同作用域（通常是单个 HTTP 请求）关联的组件发出的所有服务请求共享同一个对象。这些方法遵循与相应 `AddTransient` 方法相同的模式。请参阅“使用作用域生命周期”部分。 |
| `AddSingleton<service, implType>()` `AddSingleton<service>()` `AddSingleton<service>(factoryFunc)` | 这些方法告知服务提供者为第一个服务请求创建实现类型的新实例，然后为每个后续服务请求重用该实例。请参阅“使用单例生命周期”部分。 |
| `AddSingleton<service>(instance)` | 此方法向服务提供者提供一个对象，该对象应用于服务所有服务请求。服务提供者不会创建任何新对象。 |

### 使用瞬态生命周期

开始使用依赖注入的最简单方法是使用 `AddTransient` 方法，该方法告知服务提供者在需要解析依赖项时创建实现类型的新实例。这是 `Startup` 类中已有的配置，如下所示：

```csharp
...

public void ConfigureServices(IServiceCollection services) {

    services.AddTransient<IRepository, MemoryRepository>();

    services.AddTransient<IModelStorage, MemoryStorage>();

    services.AddTransient<ProductTotalizer>();

    services.AddMvc();

}

...
```

表 18-3 中描述的所有生命周期都涉及权衡。瞬态生命周期会在每次解析依赖项时产生创建实现类新实例的成本，但其优势在于你无需担心管理并发访问或确保对象可以安全地用于多个请求。

为了演示瞬态生命周期，我在 `MemoryRepository` 类中重写了 `ToString` 方法，使其生成一个全局唯一标识符（GUID），如清单 18-29 所示。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {

    public class MemoryRepository : IRepository {

        private IModelStorage storage;

        private string guid = System.Guid.NewGuid().ToString();

        public MemoryRepository(IModelStorage modelStore) {

            storage = modelStore;

            new List<Product> {

                new Product { Name = "Kayak", Price = 275M },
```

# 使用工厂函数

**清单 18-29.** 在 `MemoryRepository.cs` 文件中重写 `ToString` 方法

```csharp
new Product { Name = "Lifejacket", Price = 48.95 M },
new Product { Name = "Soccer ball", Price = 19.50 M }
}.ForEach(p => AddProduct(p));
}

public IEnumerable Products => storage.Items;
public Product this[string name] => storage[name];
public void AddProduct(Product product) =>
storage[product.Name] = product;
public void DeleteProduct(Product product) =>
storage.RemoveItem(product.Name);
public override string ToString() {
return guid;
}
}
}
```

GUID 将便于识别 `MemoryRepository` 类的特定实例，并观察不同生命周期方法如何改变服务提供者的行为。在清单 18-30 中，我更新了 `Home` 控制器上的 `Index` 操作方法，使其创建一个 `Controller` 属性，该属性被设置为来自存储库的 GUID 并传递给视图包。

**清单 18-30.** 在 `HomeController.cs` 文件中使用视图包

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;

namespace DependencyInjection.Controllers {
public class HomeController : Controller {
private IRepository repository;
private ProductTotalizer totalizer;
public HomeController(IRepository repo, ProductTotalizer total) {
repository = repo;
totalizer = total;
}
public ViewResult Index() {
ViewBag.HomeController = repository.ToString();
ViewBag.Totalizer = totalizer.Repository.ToString();
return View(repository.Products);
}
}
}
```

`Index` 操作方法向视图包中添加了值，这些值包含直接传递给构造函数以及通过 `ProductTotalizer` 类构造函数接收到的仓库对象的 GUID。运行应用程序即可看到这两个 GUID 是不同的。之所以不同，是因为服务提供者已使用 `AddTransient` 方法进行了配置，这意味着它会创建一个新的 `MemoryRepository` 对象来解析 `HomeController` 的依赖项，并为 `ProductTotalizer` 创建另一个新的 `MemoryRepository` 对象，如图 18-10 所示。

![A338050_6_En_18_Fig10_HTML.jpg](img/A338050_6_En_18_Fig10_HTML.jpg)

**图 18-10.** 瞬态生命周期的影响

每次重新加载网页时，新的 HTTP 请求都会导致 MVC 创建一个新的 `HomeController`，进而创建两个新的 `MemoryRepository` 对象，每个对象都有各自的 GUID。

> **提示** GUID 是唯一的——或者说几乎唯一，实际上没有区别——因此在您的机器上运行应用程序时，您会看到不同的值。

`AddTransient` 方法的一个版本接受一个工厂函数，每次对服务类型存在依赖时都会调用该函数。这允许创建的对象有所变化，从而使不同的依赖项接收不同类型的实例或配置不同的实例。在清单 18-31 中，我使用了一个工厂函数，根据应用程序运行的主机环境来选择 `IRepository` 接口的不同实现。

**清单 18-31.** 在 `Startup.cs` 文件中使用工厂函数

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
using Microsoft.AspNetCore.Hosting;

namespace DependencyInjection {
public class Startup {
private IHostingEnvironment env;
public Startup(IHostingEnvironment hostEnv) {
env = hostEnv;
}
public void ConfigureServices(IServiceCollection services) {
services.AddTransient(provider => {
if (env.IsDevelopment()) {
var x = provider.GetService();
return x;
} else {
return new AlternateRepository();
}
});
services.AddTransient();
services.AddTransient();
services.AddTransient();
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

在第 14 章中，我描述了 ASP.NET 如何向 `Startup` 类提供服务以帮助设置应用程序，其中包括用于确定主机环境的 `IHostingEnvironment` 接口的实现。您可以将这些服务作为 `Configure` 方法的参数接收，但不能作为 `ConfigureServices` 方法的参数接收，因此我为 `Startup` 类添加了一个构造函数，该构造函数确实提供了对 `IHostingEnvironment` 对象的访问，并将其分配给一个名为 `env` 的字段。

在 `ConfigureServices` 方法中，我使用 `AddTransient` 方法通过 lambda 表达式定义一个工厂函数。该表达式接收一个 `System.IServiceProvider` 对象，该对象可用于创建已使用表 18-4 所示方法向服务提供者注册的其他类型的实例。

**表 18-4.** `IServiceProvider` 方法及扩展方法

| 名称 | 描述 |
| --- | --- |
| `GetService<service>()` | 此方法使用服务提供者创建服务类型的新实例。如果请求的类型没有映射，则返回 `null`。 |
| `GetRequiredService<service>()` | 此方法使用服务提供者创建服务类型的新实例。如果请求的类型没有映射，则抛出异常。 |

在工厂函数内部，我使用 `IHostingEnvironment` 来确定应用程序是否在开发环境中运行。如果是，我使用 `GetService` 方法创建 `MemoryRepository` 类的实例，并将其从工厂函数返回，作为用于 `IRepository` 依赖项的对象。我使用 `GetService` 创建对象，因为 `MemoryRepository` 自身依赖于 `IModelStorage` 接口，而使用服务提供者创建对象意味着检测和解析依赖项将自动管理——但这确实意味着我必须指定 `MemoryRepository` 对象应使用的生命周期，如下所示：

```csharp
...
services.AddTransient();
...
```

如果没有这条语句，服务提供者将没有创建和管理 `MemoryRepository` 对象所需的信息。

如果应用程序不在开发环境中运行，则工厂函数返回 `AlternateRepository` 类的新实例。此类可以直接使用 `new` 关键字创建，因为它的构造函数中没有声明任何依赖项。

## 使用作用域生命周期

此生命周期从实现类创建一个单一对象，用于解析与单个作用域相关的所有依赖项，这通常意味着单个 HTTP 请求。（您可以创建自己的作用域，但这在大多数应用程序中并不实用。）

由于默认作用域是 HTTP 请求，此生命周期允许处理请求的所有组件共享一个单一对象，并且在编写自定义类（例如路由）时，对于共享通用上下文数据最为有用。作用域生命周期通过使用 `AddScoped` 扩展方法配置服务提供者来创建，如清单 18-32 所示。

> **提示** 如表 18-4 所述，`AddScoped` 方法也有接受工厂函数并可用来注册具体类型的版本。这些方法的工作方式与上一节演示的 `AddTransient` 方法相同，唯一的区别在于它们创建的对象的生命周期不同。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using DependencyInjection.Infrastructure;
using DependencyInjection.Models;
using Microsoft.AspNetCore.Hosting;

namespace DependencyInjection {
    public class Startup {
        private IHostingEnvironment env;
        public Startup(IHostingEnvironment hostEnv) {
            env = hostEnv;
        }
        public void ConfigureServices(IServiceCollection services) {
            services.AddScoped();
            services.AddTransient();
            services.AddTransient();
            services.AddMvc();
        }
        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 18-32.** 在 `Startup.cs` 文件中使用作用域生命周期

在示例应用程序中，`HomeController` 和 `ProductTotalizer` 被一起实例化以处理请求，并且两者都需要服务仓库来解析对 `IRepository` 接口的依赖。使用 `AddScoped` 方法可确保两个对象的依赖关系通过单个 `MemoryRepository` 对象解析。您可以通过运行示例来观察效果；浏览器显示的两个 GUID 是相同的，如图 18-11 所示。重新加载页面会创建一个新的 HTTP 请求，这意味着会创建一个新的 `MemoryRepository` 对象。

![A338050_6_En_18_Fig11_HTML.jpg](img/A338050_6_En_18_Fig11_HTML.jpg)

图 18-11. 作用域生命周期的影响

## 使用单例生命周期

单例生命周期确保使用单个对象来解析给定服务类型的所有依赖关系。使用此生命周期时，必须确保用于解析依赖关系的实现类对于并发访问是安全的。在清单 18-33 中，我更改了 `IRepository` 配置的作用域。

```csharp
...
public void ConfigureServices(IServiceCollection services) {
    services.AddSingleton<IRepository, MemoryRepository>();
    services.AddTransient<IRepository, MemoryRepository>();
    services.AddTransient<IRepository, MemoryRepository>();
    services.AddMvc();
}
...
```

**清单 18-33.** 在 `Startup.cs` 文件中使用单例生命周期

`AddSingleton` 方法在首次需要解析对 `IRepository` 接口的依赖时创建 `MemoryRepository` 类的新实例，然后为任何后续依赖重用该实例，即使它们与不同的 HTTP 请求相关联，如图 18-12 所示。

![A338050_6_En_18_Fig12_HTML.jpg](img/A338050_6_En_18_Fig12_HTML.jpg)

图 18-12. 单例生命周期的影响

## 使用操作注入

声明依赖关系的标准方式是通过构造函数，这是一种可以在任何类中使用的技术，并且依赖于作为核心 ASP.NET 平台一部分的依赖注入功能。

MVC 通过一种称为操作注入的替代方法补充了标准功能，该方法允许通过操作方法的参数来声明依赖关系。严格来说，操作注入由我在第 26 章中描述的模型绑定系统提供，但我将其放在本章中描述，因为它允许以不同的方式使用服务。操作注入使用 `FromServices` 属性执行，该属性应用于操作方法参数，如清单 18-34 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        private IRepository repository;
        public HomeController(IRepository repo) {
            repository = repo;
        }
        public ViewResult Index([FromServices]ProductTotalizer totalizer) {
            ViewBag.HomeController = repository.ToString();
            ViewBag.Totalizer = totalizer.Repository.ToString();
            return View(repository.Products);
        }
    }
}
```

**清单 18-34.** 在 `HomeController.cs` 文件中使用操作注入

MVC 使用服务提供程序获取`ProductTotalizer`类的实例，并在调用`Index`操作方法时将其作为参数提供。使用操作注入不如标准构造函数注入常见，但当您依赖的对象创建成本高昂且仅由控制器定义的一个操作方法需要时，它会非常有用。使用构造函数注入会为所有操作方法解析依赖关系，即使用于处理请求的那个方法并未使用实现对象。使用`FromServices`属性装饰操作方法可以缩小依赖关系的范围，并确保仅在需要时才实例化实现类型。

## 使用属性注入特性

在第 17 章中，我解释了如何通过声明属性并使用`ControllerContext`特性装饰它来在 POCO 控制器中接收上下文数据。现在您已经阅读了本章，您将理解这是依赖注入的一种特殊形式。它被称为属性注入。

MVC 提供了一组专门的特性，可用于在控制器和视图组件（我在第 22 章中描述）中通过属性注入接收特定类型。如果您从`Controller`基类派生控制器，则无需使用这些特性，因为上下文信息通过便捷属性公开，但表 18-5 列出了用于 POCO 控制器的特性。

表 18-5. 专门的属性注入特性

| 名称 | 描述 |
| --- | --- |
| `ControllerContext` | 此特性设置一个`ControllerContext`属性，它提供了`ActionContext`类功能的超集，如第 31 章所述。 |
| `ActionContext` | 此特性设置一个`ActionContext`属性，为操作方法提供上下文信息。`Controller`类通过`ActionContext`属性以及第 31 章中描述的一组便捷属性公开上下文信息。 |
| `ViewContext` | 此特性设置一个`ViewContext`属性，为视图操作（包括标记帮助程序，如第 23 章所述）提供上下文数据。 |
| `ViewComponentContext` | 此特性为视图组件设置一个`ViewComponentContext`属性，我在第 22 章中对此进行了描述。 |
| `ViewDataDictionary` | 此特性设置一个`ViewDataDictionary`属性，以提供对模型绑定数据的访问，如第 26 章所述。 |

## 手动请求实现对象

主要的 ASP.NET 依赖注入功能以及 MVC 为属性和操作注入提供的附加特性，为大多数应用程序创建松散耦合组件提供了所需的所有支持。然而，有时在不依赖注入的情况下获取接口的实现可能会很有用。在这些情况下，您可以直接使用服务提供程序，如清单 18-35 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
using DependencyInjection.Infrastructure;
using Microsoft.Extensions.DependencyInjection;

namespace DependencyInjection.Controllers {
    public class HomeController : Controller {
        public ViewResult Index([FromServices]ProductTotalizer totalizer) {
            IRepository repository =
                HttpContext.RequestServices.GetService<IRepository>();
            ViewBag.HomeController = repository.ToString();
            ViewBag.Totalizer = totalizer.Repository.ToString();
            return View(repository.Products);
        }
    }
}
```

清单 18-35. 在 HomeController.cs 文件中直接使用服务提供程序

由同名属性返回的`HttpContext`对象定义了一个`RequestServices`方法，该方法返回一个`IServiceProvider`对象，可以调用表 18-4 中描述的方法。在清单中，我移除了通过属性注入设置的`Repository`属性，并使用`HttpContext.RequestServices`属性来获取`IRepository`接口的实现。

这被称为服务定位器模式，一些开发者认为应避免使用。Mark Seemann 在 [`http://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern`](http://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern) 中对其可能引发的问题进行了精彩描述。我的看法则更为宽松：当由于某些原因无法通过构造函数正常接收依赖时，以这种方式获取服务是完全合理的。

**提示**

如果你需要在 `Startup` 类的 `Configure` 方法中访问服务，可以使用 `IApplicationBuilder` 接口提供的 `ApplicationServices` 属性。

### 总结

在本章中，我解释了依赖注入在 MVC 应用程序中的作用——它有助于创建松散耦合的组件，这些组件易于替换，也易于隔离以进行测试。我演示了 ASP.NET 依赖注入功能，以及 MVC 提供的用于将依赖注入属性和操作方法的特性。我描述了配置服务提供程序时可用的不同生命周期选项，并解释了它们如何影响对象的创建方式。在下一章中，我将介绍过滤器，它为请求处理过程添加了额外的逻辑。

# 19. 过滤器

过滤器将额外逻辑注入 MVC 请求处理过程。它们提供了一种简单而优雅的方式来实现横切关注点——这个术语指的是在整个应用程序中都会用到、但又无法整齐地归入某一特定位置（否则会破坏关注点分离）的功能。横切关注点的典型示例包括日志记录、授权和缓存。在本章中，我将向你展示 MVC 支持的不同类别的过滤器、如何创建和使用自定义过滤器，以及如何控制它们的执行。表 19-1 将过滤器置于上下文中。

**表 19-1.** 将过滤器置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 过滤器用于向操作方法应用逻辑，而无需向控制器类添加代码。 |
| 它们为什么有用？ | 过滤器允许应用不属于经典 MVC 模式中操作定义的代码。其结果是控制器类更简洁，并且可以在整个应用程序中应用可重用的功能。 |
| 如何使用它们？ | MVC 以不同方式使用不同类型的过滤器。创建过滤器最常见的方法是创建一个类，该类继承 MVC 为你所需的过滤器类型提供的特性。 |
| 是否存在陷阱或限制？ | 不同类型过滤器提供的功能存在重叠，可能难以确定需要哪种类型。 |
| 是否有替代方案？ | 没有，过滤器是 MVC 的核心功能，用于实现诸如授权等常用功能。 |
| 自 MVC 5 以来它们有变化吗？ | 过滤器的行为与早期 MVC 版本大致相同。存在一些细微变化：<br>• 以前由身份验证过滤器提供的功能已合并到授权过滤器中。<br>• `Authorize` 特性不再是一个过滤器（有关使用此特性的详细信息，请参见第 29 章）。<br>• 所有过滤器类型都可以使用单独的同步或异步接口来定义。 |

**表 19-2.** 章节总结

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 向请求处理过程注入额外逻辑 | 将过滤器应用于控制器或其操作方法 | 1–11 |
| 限制对操作的访问 | 使用授权过滤器 | 12, 13 |
| 向请求处理过程注入通用逻辑 | 使用操作过滤器 | 14–16 |
| 检查或修改操作方法产生的结果 | 使用结果过滤器 | 17–21 |
| 处理错误 | 使用异常过滤器 | 22, 23 |
| 在过滤器中使用服务 | 在过滤器构造函数中声明依赖项，在 `Startup` 类中注册服务，并使用 `TypeFilter` 特性应用过滤器 | 24–28 |
| 将过滤器置于生命周期管理之下 | 使用依赖注入生命周期在 `Startup` 类中注册过滤器，并使用 `ServiceFilter` 特性应用过滤器 | 29–31 |
| 将过滤器应用于应用程序中的每个操作方法 | 使用全局过滤器 | 32–34 |
| 更改过滤器的执行顺序 | 使用 `Order` 参数 | 35–37 |

## 准备示例项目

在本章中，我采用了与最近几章相同的方法来创建示例应用程序。我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `Filters` 的新空项目。我将所需的 NuGet 包添加到 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 19-1 所示。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
```

# ASP.NET Core 过滤器

## 启用 SSL

本章中的一些示例需要使用 SSL，而 SSL 默认是禁用的。要启用 SSL，请从 Visual Studio 的“项目”菜单中选择“筛选器属性”，然后在“调试”选项卡中勾选“启用 SSL”选项，如图 19-1 所示。记下分配的端口，每个项目的端口都会不同。

![A338050_6_En_19_Fig1_HTML.jpg](img/A338050_6_En_19_Fig1_HTML.jpg)

## 创建控制器和视图

本章中的控制器很简单，因为重点是将逻辑放在应用程序的其他位置。我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它来定义清单 19-3 中所示的控制器。

### 清单 19-3 `Startup` 类配置

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    }
  },
  "tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": {
      "System.GC.Server": true
    }
  }
}
```

清单 19-2 展示了 `Startup` 类，它配置了 NuGet 包提供的功能。

### 清单 19-3 `HomeController` 控制器

```csharp
using Microsoft.AspNetCore.Mvc;

namespace Filters.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("Message",
            "This is the Index action on the Home controller");
    }
}
```

操作方法渲染一个名为 `Message` 的视图，并将一个字符串作为视图数据传递。我创建了 `Views/Shared` 文件夹，并添加了一个名为 `Message.cshtml` 的 Razor 视图文件，其标记如清单 19-4 所示。

### 清单 19-4 `Message.cshtml` 视图

```html
@{ Layout = null; }

Filters

@if (Model is string) {
    @Model
} else if (Model is IDictionary) {
    var dict = Model as IDictionary;
    <table>
        <tr><th>Name</th><th>Value</th></tr>
        @foreach (var kvp in dict) {
            <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
        }
    </table>
}
```

此视图是弱类型的，将显示一个 `string` 或一个 `Dictionary<string, string>`，如果是后者，则会显示一个表格。

该视图依赖于 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板，在项目根文件夹中创建了 `bower.json` 文件，并将 Bootstrap 包添加到 `dependencies` 部分，如清单 19-5 所示。

### 清单 19-5 `bower.json` 文件

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6"
  }
}
```

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置了内置的标签助手，以便在 Razor 视图中使用，如清单 19-6 所示。

### 清单 19-6 `_ViewImports.cshtml` 文件

```html
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

如果你运行该应用程序，你将看到如图 19-2 所示的输出。

![A338050_6_En_19_Fig2_HTML.jpg](img/A338050_6_En_19_Fig2_HTML.jpg)

## 使用过滤器

过滤器允许将原本在操作方法中应用的逻辑从控制器中移除，并在一个可重用的类中定义。例如，假设我想确保操作方法只能通过 HTTPS 访问，而不能通过常规的非加密 HTTP 访问。`HttpRequest` 上下文对象提供了判断是否使用 HTTPS 所需的信息，如清单 19-7 所示。

### 清单 19-7 在操作方法中检查 HTTPS

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;

namespace Filters.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() {
            if (!Request.IsHttps) {
                return new StatusCodeResult(StatusCodes.Status403Forbidden);
            } else {
                return View("Message",
                    "This is the Index action on the Home controller");
            }
        }
    }
}
```

这就是在没有过滤器的情况下处理 HTTPS 问题的方法。如果你运行该应用程序，你的浏览器将请求项目的非 HTTPS 默认 URL，`Index` 操作方法通过返回一个 `StatusCodeResult` 来处理该请求，该结果会在响应中发送 HTTP 403 状态码（如第 17 章所述）。如果你请求 HTTPS 默认 URL（对我来说是 `https://localhost:44318`），`Index` 操作方法将通过渲染 `Message` 视图来响应（在浏览器显示结果之前，你可能需要确认一个安全警告）。图 19-3 显示了两种结果。

![A338050_6_En_19_Fig3_HTML.jpg](img/A338050_6_En_19_Fig3_HTML.jpg)

> **提示：** 如果你没有得到本节示例所期望的结果，请清除浏览器的历史记录。浏览器通常会拒绝向生成 SSL 错误的服务器发送请求，这是一个良好的安全实践，但在开发过程中可能会令人沮丧。

清单 19-7 中的代码可以工作，但存在问题。第一个问题是，操作方法中包含的代码更多是关于实施安全策略，而不是处理请求、更新模型和选择响应。一个更严重的问题是，在操作方法中包含 HTTP 检测代码的可扩展性不好，并且必须在控制器中的每个操作方法中重复，如清单 19-8 所示。

### 清单 19-8 在多个操作方法中重复 HTTPS 检查

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;

namespace Filters.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() {
            if (!Request.IsHttps) {
                return new StatusCodeResult(StatusCodes.Status403Forbidden);
            } else {
                return View("Message",
                    "This is the Index action on the Home controller");
            }
        }

        public IActionResult OtherAction() {
            if (!Request.IsHttps) {
                return new StatusCodeResult(StatusCodes.Status403Forbidden);
            } else {
                return View("Message",
                    "This is the OtherAction on the Home controller");
            }
        }
    }
}
```

# 在 `HomeController.cs` 文件中添加操作方法

```csharp
public class HomeController : Controller {

    public IActionResult Index() {

        if (!Request.IsHttps) {

            return new StatusCodeResult(StatusCodes.Status403Forbidden);

        } else {

            return View("Message",

            "这是 Home 控制器上的 Index 操作");

        }

    }

    public IActionResult SecondAction() {

        if (!Request.IsHttps) {

            return new StatusCodeResult(StatusCodes.Status403Forbidden);

        } else {

            return View("Message",

            "这是 Home 控制器上的 SecondAction 操作");

        }

    }

}
```

我必须记得在我想要要求 HTTPS 的每个控制器的每个操作方法中实现相同的检查。实现安全策略的代码占据了控制器（诚然很简单）的很大一部分，这使得控制器更难理解，而且我忘记将其添加到新的操作方法中只是时间问题，这会在我的安全策略中造成漏洞。这正是过滤器可以解决的问题，如清单 19-9 所示。

# 在 `HomeController.cs` 文件中应用过滤器

```csharp
using Microsoft.AspNetCore.Http;

using Microsoft.AspNetCore.Mvc;

namespace Filters.Controllers {

    public class HomeController : Controller {

        [RequireHttps]

        public ViewResult Index() => View("Message",

        "这是 Home 控制器上的 Index 操作");

        [RequireHttps]

        public ViewResult SecondAction() => View("Message",

        "这是 Home 控制器上的 SecondAction 操作");

    }

}
```

`RequireHttps` 特性将其中一个内置过滤器应用于 `HomeController` 类。它限制对操作方法的访问，以便仅支持 HTTPS 请求，并允许我从每个方法中移除安全代码，专注于处理成功的请求。

> **注意**
>
> `RequireHttps` 过滤器的工作方式与我在清单 19-7 中的自定义代码并不完全相同。对于 `GET` 请求，`RequireHttps` 特性会将客户端重定向到最初请求的 URL，但它是通过使用 `https` 方案来实现的，因此对 `http://localhost/Home/Index` 的请求将被重定向到 `https://localhost/Home/Index`。这对于大多数已部署的应用程序来说是有意义的，但在开发期间则不然，因为 HTTP 和 HTTPS 位于不同的本地端口上。`RequireHttpsAttribute` 类定义了一个名为 `HandleNonHttpsRequest` 的受保护方法，你可以重写该方法来更改行为。或者，我在“`使用授权过滤器`”部分从头重新创建了原始功能。

当然，我仍然需要记得将 `RequireHttps` 特性应用于每个操作方法，这意味着我可能会忘记。但过滤器有一个有用的技巧：将特性应用于控制器类与将其应用于每个单独的操作方法具有相同的效果，如清单 19-10 所示。

# 在 `HomeController.cs` 文件中将过滤器应用于所有操作方法

```csharp
using Microsoft.AspNetCore.Http;

using Microsoft.AspNetCore.Mvc;

namespace Filters.Controllers {

    [RequireHttps]

    public class HomeController : Controller {

        public ViewResult Index() => View("Message",

        "这是 Home 控制器上的 Index 操作");

        public ViewResult SecondAction() => View("Message",

        "这是 Home 控制器上的 SecondAction 操作");

    }

}
```

过滤器可以以不同的粒度级别应用。如果你想限制对某些操作而不是其他操作的访问，那么你可以仅将 `RequireHttps` 特性应用于那些方法。如果你想保护所有操作方法，包括将来添加到控制器中的任何方法，那么可以将 `RequireHttps` 特性应用于该类。如果你想将过滤器应用于应用程序中的每个操作，那么可以使用全局过滤器，我将在本章后面介绍。

## 理解过滤器

现在你已经了解了如何使用过滤器，是时候解释幕后发生的事情了。过滤器实现 `IFilterMetadata` 接口，该接口位于 `Microsoft.AspNetCore.Mvc.Filters` 命名空间中。以下是其定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

    public interface IFilterMetadata { }

}
```

该接口是空的，不要求过滤器类实现任何特定行为。这是因为有几种不同类型的过滤器，每种都以不同的方式工作并用于不同的目的。

表 19-3 列出了每种类型的过滤器、定义它们的接口以及它们的作用。（MVC 还支持其他一些类型的过滤器，但它们不直接使用。相反，它们被集成到我将在其他章节描述的功能中，并通过特定特性应用，包括我在第 20 章中描述的 `Produces` 和 `Consumes` 特性。）

**表 19-3. 不同类型的过滤器**

| 过滤器 | 接口 | 描述 |
| --- | --- | --- |
| 授权 | `IAuthorizationFilter` `IAsyncAuthorizationFilter` | 此类型过滤器用于应用应用程序的安全策略，包括用户授权。 |
| 操作 | `IActionFilter` `IAsyncActionFilter` | 此类型过滤器用于在操作方法执行之前或之后立即执行工作。 |
| 结果 | `IResultFilter` `IAsyncResultFilter` | 此类型过滤器用于在处理操作方法的结果之前或之后立即执行工作。 |
| 异常 | `IExceptionFilter` `IAsyncExceptionFilter` | 此类型过滤器用于处理异常。 |

表中的描述比较模糊，因为你可以将过滤器用于广泛的任务，仅受你的想象力和需要解决的问题的限制。随着我深入介绍过滤器的工作原理，这一点将变得更加清晰，但目前有两个重要的点需要理解。

首先，表 19-3 中每种类型的过滤器都有两个不同的接口。过滤器可以同步或异步地执行其工作，例如，同步结果过滤器实现 `IResultFilter` 接口，而异步结果过滤器则实现 `IAsyncResultFilter` 接口。

其次，过滤器按特定顺序执行。授权过滤器首先执行，然后是操作过滤器，最后是结果过滤器。异常过滤器仅在抛出异常时执行，这会中断正常的执行顺序。

## 获取上下文数据

过滤器以 `FilterContext` 对象的形式获取上下文数据。`FilterContext` 类派生自 `ActionContext`，而 `ActionContext` 也是我在第 17 章中描述的 `ControllerContext` 类的基类。为方便起见，表 19-4 列出了从 `ActionContext` 类继承的属性，以及 `FilterContext` 定义的附加属性。

**表 19-4. `FilterContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 此属性返回一个 `ActionDescriptor` 对象，该对象描述了操作方法。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，该对象提供了 HTTP 请求以及将作为响应发送的 HTTP 响应的详细信息。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary` 对象，用于验证客户端发送的数据，如第 27 章所述。 |
| `RouteData` | 此属性返回一个 `RouteData` 对象，该对象描述了路由系统处理请求的方式，如第 15 章所述。 |
| `Filters` | 该属性返回已应用于操作方法的一系列筛选器，表示为 `IList<IFilterMetadata>`。 |

## 使用授权筛选器

授权筛选器用于实现应用程序的安全策略。授权筛选器在其他类型的筛选器之前执行，并且在操作方法执行之前执行。以下是 `IAuthorizationFilter` 接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IAuthorizationFilter : IFilterMetadata {
        void OnAuthorization(AuthorizationFilterContext context);
    }
}
```

调用 `OnAuthorization` 方法为筛选器提供授权请求的机会。对于异步授权筛选器，以下是 `IAsyncAuthorizationFilter` 接口的定义：

```csharp
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IAsyncAuthorizationFilter : IFilterMetadata {
        Task OnAuthorizationAsync(AuthorizationFilterContext context);
    }
}
```

调用 `OnAuthorizationAsync` 方法以便筛选器可以授权请求。无论使用哪个接口，筛选器都会通过 `AuthorizationFilterContext` 对象接收描述请求的上下文数据，该对象派生自 `FilterContext` 类，并添加了一个重要属性，如表 19-5 所述。

**表 19-5. `AuthorizationFilterContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Result` | 当请求不符合应用程序的授权策略时，授权筛选器会设置此 `IActionResult` 属性。如果设置了此属性，则 MVC 会渲染 `IActionResult` 而不是调用操作方法。 |

### 创建授权筛选器

为了演示授权筛选器的工作原理，我在示例项目中创建了一个 `Infrastructure` 文件夹，添加了一个名为 `HttpsOnlyAttribute.cs` 的类文件，并使用它来定义清单 19-11 中所示的筛选器。

```csharp
using System;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {
    public class HttpsOnlyAttribute : Attribute, IAuthorizationFilter {
        public void OnAuthorization(AuthorizationFilterContext context) {
            if (!context.HttpContext.Request.IsHttps) {
                context.Result =
                    new StatusCodeResult(StatusCodes.Status403Forbidden);
            }
        }
    }
}
```

清单 19-11. `Infrastructure` 文件夹中 `HttpsOnlyAttribute.cs` 文件的内容

如果请求符合授权策略，授权筛选器不执行任何操作，这种不操作允许 MVC 继续执行下一个筛选器，并最终执行操作方法。

**注意**

`Authorize` 属性（可用于限制对特定用户和组的访问）以前是作为筛选器实现的，但在 ASP.NET Core MVC 中已不再如此。`Authorize` 属性仍在使用，但工作方式不同。在幕后，使用全局筛选器（我将在本章后面介绍全局筛选器）来检测 `Authorize` 属性并强制执行 ASP.NET Core Identity 系统定义的策略，但 `Authorize` 属性不是筛选器，也不实现 `IAuthorizationFilter` 接口。我将在第 29 章中介绍如何使用 ASP.NET Core Identity 和 `Authorize` 属性。

如果出现问题，筛选器会设置传递给 `OnAuthorization` 方法的 `AuthorizationFilterContext` 对象的 `Result` 属性。这会阻止进一步执行，并为 MVC 提供要返回给客户端的结果。在清单中，我的 `HttpsOnlyAttribute` 类检查 `HttpRequest` 上下文对象的 `IsHttps` 属性，并在请求未通过 HTTPS 发出时设置 `Result` 属性以中断执行。清单 19-12 显示了应用于 `Home` 控制器的新筛选器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    [HttpsOnly]
    public class HomeController : Controller {
        public ViewResult Index() => View("Message",
            "This is the Index action on the Home controller");
        public ViewResult SecondAction() => View("Message",
            "This is the SecondAction action on the Home controller");
    }
}
```

清单 19-12. 在 `HomeController.cs` 文件中应用自定义筛选器

```csharp
// 此处为代码示例，具体内容未提供
```

此筛选器重现了我在清单 19-8 的操作方法中包含的功能。在实际项目中，这不如像内置的 `RequireHttps` 筛选器那样进行重定向有用，因为用户不会理解 403 状态码的含义，但它确实提供了一个关于授权筛选器如何工作的有用示例。

## 单元测试筛选器

单元测试筛选器的大部分工作是设置传递给筛选器方法的上下文对象。所需的模拟量取决于筛选器使用的上下文信息。例如，以下是针对清单 19-11 中 `HttpsOnly` 筛选器的单元测试。

```csharp
using System.Linq;
using Filters.Infrastructure;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Abstractions;
using Microsoft.AspNetCore.Mvc.Filters;
using Moq;
using Xunit;

namespace Tests {
    public class FilterTests {
        [Fact]
        public void TestHttpsFilter() {
            // Arrange
            var httpRequest = new Mock<HttpRequest>();
            httpRequest.SetupSequence(m => m.IsHttps).Returns(true)
                .Returns(false);
            var httpContext = new Mock<HttpContext>();
            httpContext.SetupGet(m => m.Request).Returns(httpRequest.Object);
            var actionContext = new ActionContext(httpContext.Object,
                new Microsoft.AspNetCore.Routing.RouteData(),
                new ActionDescriptor());
            var authContext = new AuthorizationFilterContext(actionContext,
                Enumerable.Empty<IFilterMetadata>().ToList());
            HttpsOnlyAttribute filter = new HttpsOnlyAttribute();

            // Act and Assert
            filter.OnAuthorization(authContext);
            Assert.Null(authContext.Result);
            filter.OnAuthorization(authContext);
            Assert.IsType(typeof(StatusCodeResult), authContext.Result);
            Assert.Equal(StatusCodes.Status403Forbidden,
                (authContext.Result as StatusCodeResult).StatusCode);
        }
    }
}
```

我首先模拟 `HttpRequest` 和 `HttpContext` 上下文对象，这使我能够呈现带或不带 HTTPS 的请求。我想测试这两种情况，具体操作如下：

```csharp
// ...
httpRequest.SetupSequence(m => m.IsHttps).Returns(true).Returns(false);
// ...
```

此语句设置 `HttpRequest.IsHttps` 属性，使其返回一个值序列：该属性第一次读取时返回 `true`，第二次读取时返回 `false`。一旦我有了 `HttpContext` 对象，就可以用它来创建 `ActionContext` 对象，这使我能够创建进行单元测试所需的 `AuthorizationContext` 对象。通过检查 `AuthorizationFilterContext` 对象的 `Result` 属性，我测试了筛选器如何响应非 HTTPS 请求，然后测试了 HTTP 请求时发生的情况。设置 `AuthorizationFilterContext` 对象需要很多类型，并且它们依赖于许多 ASP.NET Core 和 MVC 命名空间，但是一旦你有了上下文对象，编写测试的其余部分就相对简单了。

## 使用操作筛选器

理解操作筛选器的最佳方式是查看定义它们的接口。以下是 `IActionFilter` 接口：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IActionFilter : IFilterMetadata {
        void OnActionExecuting(ActionExecutingContext context);
        void OnActionExecuted(ActionExecutedContext context);
    }
}
```

当动作过滤器应用于动作方法时，`OnActionExecuting` 方法恰好在动作方法被调用之前被调用，而 `OnActionExecuted` 方法则在之后被调用。动作过滤器通过两个不同的上下文类提供上下文数据：用于 `OnActionExecuting` 方法的 `ActionExecutingContext` 和用于 `OnActionExecuted` 方法的 `ActionExecutedContext`。这两个上下文类都继承自 `FilterContext` 类，我在表 19-4 中对此进行了描述。

`ActionExecutingContext` 类用于描述即将被调用的动作，它定义了表 19-6 中描述的附加属性。

**表 19-6. `ActionExecutingContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回其动作方法即将被调用的控制器。（动作方法的详细信息可通过从基类继承的 `ActionDescriptor` 属性获取。） |
| `ActionArguments` | 此属性返回一个按名称索引的字典，其中包含将传递给动作方法的参数。过滤器可以插入、移除或更改这些参数。 |
| `Result` | 如果过滤器将一个 `IActionResult` 赋值给此属性，则请求处理过程将被短路，并且将使用该动作结果来生成对客户端的响应，而无需调用动作方法。 |

`ActionExecutedContext` 类用于表示已执行的动作，并定义了表 19-7 中描述的属性。

**表 19-7. `ActionExecutedContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回其动作方法将被调用的 `Controller` 对象。 |
| `Canceled` | 如果另一个动作过滤器通过将动作结果赋值给 `ActionExecutingContext` 对象的 `Result` 属性而短路了请求处理过程，则此 `bool` 属性被设置为 `true`。 |
| `Exception` | 此属性包含动作方法抛出的任何 `Exception`。 |
| `ExceptionDispatchInfo` | 此方法返回一个 `ExceptionDispatchInfo` 对象，其中包含动作方法抛出的任何异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 将此属性设置为 `true` 表示过滤器已处理该异常，该异常将不再进一步传播。 |
| `Result` | 此属性返回动作方法返回的 `IActionResult`。如果需要，过滤器可以更改或替换该动作结果。 |

## 创建动作过滤器

动作过滤器是一种通用工具，可用于实现应用程序中的任何横切关注点。动作过滤器可用于在调用动作之前中断请求过程，以及在执行动作之后更改结果。创建动作过滤器的最简单方法是从 `ActionFilterAttribute` 类派生一个类，该类实现了 `IActionFilter` 接口。为了演示，我在 `Infrastructure` 文件夹中添加了一个名为 `ProfileAttribute.cs` 的类文件，并使用它来定义清单 19-13 中所示的过滤器。

```csharp
using System.Diagnostics;
using System.Text;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {
    public class ProfileAttribute : ActionFilterAttribute {
        private Stopwatch timer;

        public override void OnActionExecuting(ActionExecutingContext context) {
            timer = Stopwatch.StartNew();
        }
        // ... 后续代码未提供
    }
}
```

# 操作过滤器

```csharp
public override void OnActionExecuted(ActionExecutedContext context) {

timer.Stop();

string result = "Elapsed time: "

+ $"{timer.Elapsed.TotalMilliseconds} ms";

byte[] bytes = Encoding.ASCII.GetBytes(result);

context.HttpContext.Response.Body.Write(bytes, 0, bytes.Length);

}

}

}
```

**清单 19-13. `Infrastructure` 文件夹中 `ProfileAttribute.cs` 文件的内容**

在清单中，我使用一个`Stopwatch`对象来测量执行操作方法所需的毫秒数，方法是在`OnActionExecuting`方法中启动计时器，并在`OnActionExecuted`方法中停止计时器。为了记录结果，我使用上下文对象获取`HttpResponse`，并在响应中包含一个简单的 HTML 片段。

清单 19-14 展示了应用于`Home`控制器的`Profile`特性。（我还移除了之前的过滤器，以便标准 HTTP 请求能够被接受。）

> **提示**
>
> 一个奇怪的特性是，控制器本身也是操作过滤器。`Controller`基类实现了`IActionFilter`和`IAsyncActionFilter`接口，这意味着你可以重写这些接口定义的方法来创建操作过滤器功能。对于 POCO 控制器，MVC 会检查类是否实现了任一操作过滤器接口，并自动将它们用作操作过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;

using Filters.Infrastructure;

namespace Filters.Controllers {

[Profile]

public class HomeController : Controller {

public ViewResult Index() => View("Message",

"This is the Index action on the Home controller");

public ViewResult SecondAction() => View("Message",

"This is the SecondAction action on the Home controller");

}

}
```

*清单 19-14. 在 `HomeController.cs` 文件中应用过滤器*

如果你运行应用程序，你将看到如图 19-4 所示的消息。你看到的毫秒数会根据开发机器的速度而变化。

![A338050_6_En_19_Fig4_HTML.jpg](img/A338050_6_En_19_Fig4_HTML.jpg)

*图 19-4. 使用操作过滤器*

> **注意**
>
> 直接将 HTML 片段写入响应依赖于浏览器对格式错误的 HTML 文档的容忍度：我在过滤器中生成的`div`元素出现在响应体的开头，位于指示 Razor 视图生成的 HTML 文档开始的`DOCTYPE`和`html`元素之前。这种技术是可行的，并且对于生成诊断信息很有用，但你不应该在生产功能中依赖它。

### 创建异步操作过滤器

`IAsyncActionFilter`接口用于定义异步操作的操作过滤器。以下是该接口的定义：

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IAsyncActionFilter : IFilterMetadata {

Task OnActionExecutionAsync(ActionExecutingContext context,

ActionExecutionDelegate next);

}

}
```

有一个单一的方法依赖于任务延续，允许过滤器在操作方法执行前后运行。清单 19-15 展示了在`Profile`过滤器中使用`OnActionExecutionAsync`方法。

```csharp
using System.Diagnostics;

using System.Text;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {

public class ProfileAttribute : ActionFilterAttribute {

public override async Task OnActionExecutionAsync(

ActionExecutingContext context,

ActionExecutionDelegate next) {

Stopwatch timer = Stopwatch.StartNew();

await next();

timer.Stop();

string result = "Elapsed time: "

+ $"{timer.Elapsed.TotalMilliseconds} ms";

byte[] bytes = Encoding.ASCII.GetBytes(result);

await context.HttpContext.Response.Body.WriteAsync(bytes,

0, bytes.Length);

}

}

}
```

*清单 19-15. 在 `ProfileAttribute.cs` 文件中创建异步操作过滤器*

`ActionExecutingContext`对象为过滤器提供上下文数据，`ActionExecutionDelegate`对象表示要执行的操作方法（或下一个过滤器）。过滤器在调用委托之前进行准备工作，并在委托完成时完成其工作。委托返回一个`Task`，这就是为什么我在清单中使用了`await`关键字。

### 使用结果过滤器

结果过滤器在 MVC 处理操作方法返回的操作结果之前和之后应用。结果过滤器能够更改或替换操作结果，或者完全取消请求（即使操作方法已被调用）。以下是定义结果过滤器的`IResultFilter`接口：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IResultFilter : IFilterMetadata {

void OnResultExecuting(ResultExecutingContext context);

void OnResultExecuted(ResultExecutedContext context);

}

}
```

# 结果过滤器

结果过滤器遵循与操作过滤器相同的模式。`OnResultExecuting`方法在处理操作方法产生的操作结果之前被调用，并通过`ResultExecutingContext`对象提供上下文信息。`ResultExecutingContext`类派生自`FilterContext`，并定义了表 19-8 中描述的附加属性。

*表 19-8. `ResultExecutingContext` 属性*

| 名称 | 描述 |
| :--- | :--- |
| `Controller` | 此属性返回其操作方法已执行的控制器。 |
| `Cancel` | 将此`bool`属性设置为`true`将阻止处理操作结果以生成响应。 |
| `Result` | 此属性返回操作方法返回的`IActionResult`对象。 |

`OnResultExecuted`方法在 MVC 处理完操作结果后被调用，并通过`ResultExecutedContext`类的实例提供上下文数据，该类除了从`FilterContext`继承的属性外，还定义了表 19-9 中所示的属性。

*表 19-9. `ResultExecutedContext` 属性*

| 名称 | 描述 |
| :--- | :--- |
| `Controller` | 此属性返回其操作方法已执行的控制器。 |
| `Canceled` | 此`bool`属性指示请求是否被取消。 |
| `Exception` | 此属性包含操作方法抛出的任何`Exception`。 |
| `ExceptionDispatchInfo` | 此方法返回一个`ExceptionDispatchInfo`对象，其中包含操作方法抛出的任何异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 将此属性设置为`true`表示过滤器已处理该异常，该异常将不会进一步传播。 |
| `Result` | 此属性返回用于生成客户端响应的`IActionResult`对象。 |

## 创建结果过滤器

`ResultFilterAttribute`类实现了结果过滤器接口，并提供了创建可作为特性应用的结果过滤器的最简单方法。为了演示结果过滤器的工作原理，我在`Infrastructure`文件夹中添加了一个名为`ViewResultDetailsAttribute.cs`的类文件，并使用它来定义清单 19-16 中所示的过滤器。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace Filters.Infrastructure {
    public class ViewResultDetailsAttribute : ResultFilterAttribute {
        public override void OnResultExecuting(ResultExecutingContext context) {
            Dictionary<string, string> dict = new Dictionary<string, string> {
                ["Result Type"] = context.Result.GetType().Name,
            };
            ViewResult vr;
            if ((vr = context.Result as ViewResult) != null) {
                dict["View Name"] = vr.ViewName;
                dict["Model Type"] = vr.ViewData.Model.GetType().Name;
                dict["Model Data"] = vr.ViewData.Model.ToString();
            }
            context.Result = new ViewResult {
                ViewName = "Message",
                ViewData = new ViewDataDictionary(
                    new EmptyModelMetadataProvider(),
                    new ModelStateDictionary()) { Model = dict }
            };
        }
    }
}
```

*清单 19-16. `Infrastructure` 文件夹中 `ViewResultDetailsAttribute.cs` 文件的内容*

该类仅重写了 `OnResultExecuting` 方法，并利用上下文对象更改用于生成客户端响应的操作结果。该过滤器创建了一个 `ViewResult` 对象，该对象使用包含简单诊断信息的字典作为视图模型来渲染 `Message` 视图。

`OnResultExecuting` 方法在操作方法生成操作结果之后、但在处理该结果以生成最终结果之前被调用。通过更改上下文对象的 `Result` 属性值，我可以为应用了该过滤器的操作方法提供不同类型的结果。清单 19-17 展示了应用于 `Home` 控制器的结果过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    [ViewResultDetails]
    public class HomeController : Controller {
        public ViewResult Index() => View("Message",
            "This is the Index action on the Home controller");
        public ViewResult SecondAction() => View("Message",
            "This is the SecondAction action on the Home controller");
    }
}
```

*清单 19-17. 在 `HomeController.cs` 文件中应用结果过滤器*

如果运行应用程序，你将看到结果过滤器的效果，如图 19-5 所示。

![A338050_6_En_19_Fig5_HTML.jpg](img/A338050_6_En_19_Fig5_HTML.jpg)

*图 19-5. 结果过滤器的效果*

## 创建异步结果过滤器

`IAsyncResultFilter` 接口可用于创建异步结果过滤器。以下是该接口的定义：

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IAsyncResultFilter : IFilterMetadata {
        Task OnResultExecutionAsync(ResultExecutingContext context,
            ResultExecutionDelegate next);
    }
}
```

该接口与异步操作过滤器的接口类似。在清单 19-18 中，我重写了 `ViewResultDetailsAttribute` 类以实现 `IAsyncResultFilter` 接口。

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace Filters.Infrastructure {
    public class ViewResultDetailsAttribute : ResultFilterAttribute {
        public override async Task OnResultExecutionAsync(
                ResultExecutingContext context,
                ResultExecutionDelegate next) {
            Dictionary<string, string> dict = new Dictionary<string, string> {
                ["Result Type"] = context.Result.GetType().Name,
            };
            ViewResult vr;
            if ((vr = context.Result as ViewResult) != null) {
                dict["View Name"] = vr.ViewName;
                dict["Model Type"] = vr.ViewData.Model.GetType().Name;
                dict["Model Data"] = vr.ViewData.Model.ToString();
            }
            // ... 后续代码
        }
    }
}
```

context.Result = new ViewResult {

ViewName = "Message",

ViewData = new ViewDataDictionary(

new EmptyModelMetadataProvider(),

new ModelStateDictionary()) {

Model = dict

}

};

await next();

}

}

}

清单 19-18. 在 `ViewResultDetailsAttribute.cs` 文件中创建异步结果过滤器

```

请注意，我有责任调用作为参数传递给 `OnResultExecutionAsync` 方法的委托。如果不调用该委托，请求处理管道将无法完成，操作结果也不会被渲染。

## 创建混合操作/结果过滤器

区分请求处理的操作阶段和结果阶段并不总是有帮助的。这可能是因为你想将两个阶段视为一个整体步骤，或者因为你的过滤器响应操作的执行方式，但却是通过干预结果来实现的。能够创建一个既是操作过滤器又是结果过滤器，并且能在每个阶段执行工作的过滤器会非常有用。

这是一个非常常见的需求，因此 `ActionFilterAttribute` 类实现了这两种过滤器的接口，这意味着你可以在单个属性中混合搭配过滤器类型。为了演示其工作原理，我在清单 19-19 中修改了 `ProfileAttribute` 类，使其将操作过滤器与结果过滤器结合起来。

```

using System.Diagnostics;

using System.Text;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {

public class ProfileAttribute : ActionFilterAttribute {

private Stopwatch timer;

private double actionTime;

public override async Task OnActionExecutionAsync(

ActionExecutingContext context,

ActionExecutionDelegate next) {

timer = Stopwatch.StartNew();

await next();

actionTime = timer.Elapsed.TotalMilliseconds;

}

public override async Task OnResultExecutionAsync(

ResultExecutingContext context,

ResultExecutionDelegate next) {

await next();

timer.Stop();

string result = "Action time: "

+ $"{actionTime} msTotal time: "

+ $"{timer.Elapsed.TotalMilliseconds} ms";

byte[] bytes = Encoding.ASCII.GetBytes(result);

await context.HttpContext.Response.Body.WriteAsync(bytes,

0, bytes.Length);

}

}

}

清单 19-19. 在 `ProfileAttribute.cs` 文件中创建混合过滤器

```

我对两种类型的过滤器都使用了异步方法，但你可以根据所需功能进行混合搭配，因为这些方法的默认实现会调用它们的同步对应方法。在过滤器内部，我使用 `Stopwatch` 来测量处理操作所花费的时间以及总耗时，并将结果写入响应。在清单 19-20 中，我将组合过滤器应用到了 `Home` 控制器上。

```

using Microsoft.AspNetCore.Mvc;

using Filters.Infrastructure;

namespace Filters.Controllers {

[Profile]

[ViewResultDetails]

public class HomeController : Controller {

public ViewResult Index() => View("Message",

"This is the Index action on the Home controller");

public ViewResult SecondAction() => View("Message",

"This is the SecondAction action on the Home controller");

}

}

清单 19-20. 在 `HomeController.cs` 文件中应用混合过滤器

```

如果运行应用程序，你将看到类似于图 19-6 所示的输出。该输出出现在 `ViewResultDetails` 提供的内容之后，因为它是在结果过滤器的后处理阶段写入的，而不是像之前版本那样来自操作过滤器方法。

![A338050_6_En_19_Fig6_HTML.jpg](img/A338050_6_En_19_Fig6_HTML.jpg)

图 19-6. 混合操作/结果过滤器的输出

## 使用异常过滤器

异常过滤器允许你响应异常，而无需在每个操作方法中编写 `try...catch` 块。异常过滤器可以应用于控制器类或操作方法。当操作方法、或应用于该操作方法的操作过滤器或结果过滤器未处理异常时，会调用异常过滤器。（操作过滤器和结果过滤器可以通过将其上下文对象的 `ExceptionHandled` 属性设置为 `true` 来处理未处理的异常。）异常过滤器实现了 `IExceptionFilter` 接口，其定义如下：

```

namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IExceptionFilter : IFilterMetadata {

void OnException(ExceptionContext context);

}

}

```

如果遇到未处理的异常，则会调用 `OnException` 方法。`IAsyncExceptionFilter` 接口可用于创建异步异常过滤器，这在需要使用异步 API 响应异常时非常有用。以下是异步接口的定义：

```

using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IAsyncExceptionFilter : IFilterMetadata {

Task OnExceptionAsync(ExceptionContext context);

}

}

```

`OnExceptionAsync` 方法是 `IExceptionFilter` 接口中 `OnException` 方法的异步版本，当存在未处理的异常时会被调用。

对于这两个接口，上下文数据通过 `ExceptionContext` 类提供，该类派生自 `FilterContext`，并定义了表 19-10 中所示的附加属性。

**表 19-10. `ExceptionContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Exception` | 此属性包含抛出的任何 `Exception`。 |
| `ExceptionDispatchInfo` | 此方法返回一个 `ExceptionDispatchInfo` 对象，其中包含异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 此 `bool` 属性用于指示异常是否已被处理。 |
| `Result` | 此属性设置用于生成响应的 `IActionResult`。 |

## 创建异常过滤器

`ExceptionFilterAttribute` 类实现了两个异常过滤器接口，是创建过滤器以便将其作为属性应用的最简单方法。异常过滤器最常见的用途是为特定的异常类型呈现自定义错误页面，以便向用户提供比标准错误处理功能更有用的信息。作为演示，我在 `Infrastructure` 文件夹中添加了一个名为 `RangeExceptionAttribute.cs` 的类文件，并用它来定义清单 19-21 中所示的过滤器。

```csharp

using System;

using Microsoft.AspNetCore.Mvc;

using Microsoft.AspNetCore.Mvc.Filters;

using Microsoft.AspNetCore.Mvc.ModelBinding;

using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace Filters.Infrastructure {

public class RangeExceptionAttribute : ExceptionFilterAttribute {

public override void OnException(ExceptionContext context) {

if (context.Exception is ArgumentOutOfRangeException) {

context.Result = new ViewResult() {

ViewName = "Message",

ViewData = new ViewDataDictionary(

new EmptyModelMetadataProvider(),

new ModelStateDictionary()) {

Model = @"The data received by the

application cannot be processed"

}

};

}

}

}

}

```

*清单 19-21. Infrastructure 文件夹中 RangeExceptionAttribute.cs 文件的内容*

此过滤器使用`ExceptionContext`对象获取未处理异常的类型，如果类型是`ArgumentOutOfRangeException`，则创建一个向用户显示消息的操作结果。在清单 19-22 中，我向`Home`控制器添加了一个操作方法，并将异常过滤器应用于它。

```csharp
using Filters.Infrastructure;
using Microsoft.AspNetCore.Mvc;
using System;

namespace Filters.Controllers {

[Profile]
[ViewResultDetails]
[RangeException]
public class HomeController : Controller {

public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");

public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");

public ViewResult GenerateException(int? id) {
if (id == null) {
throw new ArgumentNullException(nameof(id));
} else if (id > 10) {
throw new ArgumentOutOfRangeException(nameof(id));
} else {
return View("Message", $"The value is {id}");
}
}

}

}
```

*清单 19-22. 在 HomeController.cs 文件中应用异常过滤器*

`GenerateException`操作方法依赖默认路由模式从请求 URL 接收一个可为空的`int`值。如果没有匹配的 URL 段，该方法会抛出`ArgumentNullException`；如果其值大于 50，则抛出`ArgumentOutOfRangeException`。如果存在值且在范围内，则操作方法返回一个`ViewResult`。

您可以通过运行应用程序并请求`/Home/GenerateException/100`URL 来测试异常过滤器。最后一个段将超出操作方法预期的范围，这将抛出由过滤器处理的异常类型，产生如图 19-7 所示的结果。如果您请求`/Home/GenerateException`，则操作方法抛出的异常将不会被过滤器处理，并将使用默认的错误处理。

![A338050_6_En_19_Fig7_HTML.jpg](img/A338050_6_En_19_Fig7_HTML.jpg)

*图 19-7. 使用异常过滤器*

## 为过滤器使用依赖注入

当您从便利的属性类（如`ExceptionFilterAttribute`）派生过滤器时，MVC 会创建过滤器类的新实例来处理每个请求。这是一种合理的方法，因为它避免了任何可能的重用或并发问题，并且适合大多数开发人员所需的过滤器类的需求。

另一种方法是使用依赖注入系统为过滤器选择不同的生命周期。有两种不同的方法可以在过滤器中使用依赖注入，我将在以下部分中描述。

### 解析过滤器依赖项

第一种方法是使用依赖注入来管理过滤器的上下文数据，这允许不同类型的过滤器共享数据，或者允许单个过滤器与用于处理其他请求的自身实例共享数据。为了演示这是如何工作的，我在`Infrastructure`文件夹中添加了一个名为`FilterDiagnostics.cs`的类文件，并用它来定义清单 19-23 中所示的接口和实现类。

```csharp
using System.Collections.Generic;

namespace Filters.Infrastructure {

public interface IFilterDiagnostics {

IEnumerable Messages { get; }

void AddMessage(string message);

}

public class DefaultFilterDiagnostics : IFilterDiagnostics {

private List messages = new List();

public IEnumerable Messages => messages;

public void AddMessage(string message) =>

messages.Add(message);

}

}
```

*清单 19-23. Infrastructure 文件夹中 FilterDiagnostics.cs 文件的内容*

`IFilterDiagnostics`接口定义了一个在过滤器执行期间收集诊断消息的简单模型。`DefaultFilterDiagnostics`类是我将要使用的实现。在清单 19-24 中，我更新了`Startup`类，以使用新接口及其实现配置服务提供程序。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Filters.Infrastructure;

namespace Filters {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddScoped();
services.AddMvc();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();

}

}

}
```

*清单 19-24. 在 Startup.cs 文件中配置服务提供程序*

我使用了`AddScoped`扩展方法来配置服务提供程序，这意味着为处理单个请求而实例化的所有过滤器都将接收相同的`DefaultFilterDiagnostics`对象。这是在过滤器之间共享自定义上下文数据的基础。

### 创建具有依赖项的过滤器

下一步是创建声明对`IFilterDiagnostics`接口有依赖项的过滤器。我在`Infrastructure`文件夹中创建了一个名为`TimeFilter.cs`的类文件，并用它来定义清单 19-25 中所示的类。

```csharp
using System.Diagnostics;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {

public class TimeFilter : IAsyncActionFilter, IAsyncResultFilter {

private Stopwatch timer;
private IFilterDiagnostics diagnostics;

public TimeFilter(IFilterDiagnostics diags) {

diagnostics = diags;

}

public async Task OnActionExecutionAsync(

ActionExecutingContext context,

ActionExecutionDelegate next) {
```

timer = Stopwatch.StartNew();

await next();

diagnostics.AddMessage($@"Action time:

{timer.Elapsed.TotalMilliseconds}");

}

public async Task OnResultExecutionAsync(

ResultExecutingContext context,

ResultExecutionDelegate next) {

await next();

timer.Stop();

diagnostics.AddMessage($@"Result time:

{timer.Elapsed.TotalMilliseconds}");

}

}

}

```
清单 19-25：`Infrastructure` 文件夹中 `TimeFilter.cs` 文件的内容

`TimeFilter` 是一个混合型操作/结果过滤器，它复用了之前示例中的计时器功能，但通过实现 `IFilterDiagnostics` 接口来存储计时信息。该接口被声明为构造函数参数，并在创建过滤器时由依赖注入系统提供。

请注意，`TimeFilter` 类直接实现了过滤器接口，而不是从便捷特性类派生。正如你将看到的，依赖注入的过滤器通过不同的特性来应用，并且不直接用于装饰控制器或操作。

为了演示过滤器如何利用依赖注入共享上下文数据，我在 `Infrastructure` 文件夹中添加了一个名为 `DiagnosticsFilter.cs` 的类文件，并用它创建了清单 19-26 所示的过滤器。

```csharp
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {
    public class DiagnosticsFilter : IAsyncResultFilter {
        private IFilterDiagnostics diagnostics;

        public DiagnosticsFilter(IFilterDiagnostics diags) {
            diagnostics = diags;
        }

        public async Task OnResultExecutionAsync(
            ResultExecutingContext context,
            ResultExecutionDelegate next) {
            await next();
            foreach (string message in diagnostics?.Messages) {
                byte[] bytes = Encoding.ASCII
                    .GetBytes($"{message}");
                await context.HttpContext.Response.Body
                    .WriteAsync(bytes, 0, bytes.Length);
            }
        }
    }
}
```
清单 19-26：`Infrastructure` 文件夹中 `DiagnosticsFilter.cs` 文件的内容

`DiagnosticsFilter` 类是一个结果过滤器，它接收 `IFilterDiagnostics` 接口的实现作为构造函数参数，并将其包含的消息写入响应。

## 应用过滤器

最后一步是将过滤器应用到控制器类。标准的 C# 特性并不原生支持解析构造函数依赖，这就是为什么前面章节中的过滤器不是特性的原因。取而代之的是，应用 `TypeFilter` 特性，并配置所需的过滤器类型，如清单 19-27 所示。

> **提示**
> 我在清单 19-27 中应用过滤器的顺序很重要，我将在本章后面的“理解并更改过滤器顺序”部分进行解释。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;
using System;

namespace Filters.Controllers {
    [TypeFilter(typeof(DiagnosticsFilter))]
    [TypeFilter(typeof(TimeFilter))]
    public class HomeController : Controller {
        public ViewResult Index() => View("Message",
            "This is the Index action on the Home controller");

        public ViewResult SecondAction() => View("Message",
            "This is the SecondAction action on the Home controller");

        public ViewResult GenerateException(int? id) {
            if (id == null) {
                throw new ArgumentNullException(nameof(id));
            } else if (id > 10) {
                throw new ArgumentOutOfRangeException(nameof(id));
            } else {
                return View("Message", $"The value is {id}");
            }
        }
    }
}
```
清单 19-27：在 `HomeController.cs` 文件中应用具有依赖关系的过滤器

`TypeFilter` 特性会为每个请求创建过滤器类的新实例，但这是通过依赖注入功能实现的，该功能允许创建松散耦合的组件，并将用于解析依赖的对象置于生命周期管理之下。

在本例中，这意味着清单 19-27 中应用的两个过滤器都将接收到相同的 `IFilterDiagnostics` 实现对象，因此 `TimeFilter` 类写入的消息将由 `DiagnosticsFilter` 类写入响应。图 19-8 展示了效果，你可以启动应用程序并请求默认 URL 来查看。

![A338050_6_En_19_Fig8_HTML.jpg](img/A338050_6_En_19_Fig8_HTML.jpg)

图 19-8：使用具有依赖关系的过滤器

## 管理过滤器生命周期

使用 `TypeFilter` 特性时，每个请求都会创建过滤器类的新实例。这与直接将过滤器作为特性应用的行为相同，区别在于 `TypeFilter` 特性允许过滤器类声明通过服务提供者解析的依赖关系。

`ServiceFilter` 特性更进一步，它使用服务提供者来创建过滤器对象。这也使得过滤器对象可以置于生命周期管理之下。作为演示，在清单 19-28 中，我修改了 `TimeFilter` 类，使其记录所记录时间的简单平均值。

```csharp
using System.Collections.Concurrent;
using System.Diagnostics;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {
    public class TimeFilter : IAsyncActionFilter, IAsyncResultFilter {
        private ConcurrentQueue actionTimes = new ConcurrentQueue();
        private ConcurrentQueue resultTimes = new ConcurrentQueue();
        private IFilterDiagnostics diagnostics;

        public TimeFilter(IFilterDiagnostics diags) {
            diagnostics = diags;
        }

        public async Task OnActionExecutionAsync(
            ActionExecutingContext context, ActionExecutionDelegate next) {
            Stopwatch timer = Stopwatch.StartNew();
            await next();
            timer.Stop();
            actionTimes.Enqueue(timer.Elapsed.TotalMilliseconds);
            diagnostics.AddMessage($@"Action time:
{timer.Elapsed.TotalMilliseconds}
Average: {actionTimes.Average():F2}");
        }

        public async Task OnResultExecutionAsync(
            ResultExecutingContext context, ResultExecutionDelegate next) {

## 应用过滤器

最后一步是使用 `ServiceType` 属性将过滤器应用于控制器，如清单 19-30 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;
using System;

namespace Filters.Controllers {
    [TypeFilter(typeof(DiagnosticsFilter))]
    [ServiceFilter(typeof(TimeFilter))]
    public class HomeController : Controller {
        public ViewResult Index() => View("Message",
            "This is the Index action on the Home controller");
        public ViewResult SecondAction() => View("Message",
            "This is the SecondAction action on the Home controller");
        public ViewResult GenerateException(int? id) {
            if (id == null) {
                throw new ArgumentNullException(nameof(id));
            } else if (id > 10) {
                throw new ArgumentOutOfRangeException(nameof(id));
            } else {
                return View("Message", $"The value is {id}");
            }
        }
    }
}
```
清单 19-30：在 `HomeController.cs` 文件中应用过滤器

你可以通过运行应用程序并请求默认 URL 来查看效果。由于使用 `IFilterDiagnostics` 接口的单个实现对象来解析所有依赖项，因此显示的消息集会在每次请求时累积，如图 19-9 所示。

![A338050_6_En_19_Fig9_HTML.jpg](img/A338050_6_En_19_Fig9_HTML.jpg)

图 19-9：使用服务提供程序管理过滤器生命周期

## 创建全局过滤器

在本章开头，我解释了可以将过滤器应用于控制器类，这样就不必将其应用于单个操作方法。全局过滤器更进一步，在 `Startup` 类中应用一次，并且顾名思义，它们会自动应用于应用程序中每个控制器的每个操作方法。任何过滤器都可以用作全局过滤器，为了演示，我在 `Infrastructure` 文件夹中创建了一个名为 `ViewResultDiagnostics.cs` 的类文件，并用它来定义清单 19-31 中所示的过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {
    public class ViewResultDiagnostics : IActionFilter {
        private IFilterDiagnostics diagnostics;
        public ViewResultDiagnostics(IFilterDiagnostics diags) {
            diagnostics = diags;
        }
        public void OnActionExecuting(ActionExecutingContext context) {
            // 不执行任何操作 - 此过滤器中未使用
        }
        public void OnActionExecuted(ActionExecutedContext context) {
            ViewResult vr;
            if ((vr = context.Result as ViewResult) != null) {
                diagnostics.AddMessage($"视图名称: {vr.ViewName}");
                diagnostics.AddMessage($@"模型类型:
                    {vr.ViewData.Model.GetType().Name}");
            }
        }
    }
}
```
清单 19-31：`Infrastructure` 文件夹中 `ViewResultDiagnostics.cs` 文件的内容

该过滤器使用 `IFilterDiagnostics` 对象来存储有关 `ViewResult` 操作结果的视图名称和模型类型的消息。在清单 19-32 中，我将此过滤器全局应用，同时应用了它依赖的 `DiagnosticsFilter` 类来写出诊断消息。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Filters.Infrastructure;

namespace Filters {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddScoped<IFilterDiagnostics, DiagnosticsFilter>();
            services.AddScoped<IFilterDiagnostics, TimeFilter>();
            services.AddScoped<IFilterDiagnostics, ViewResultDiagnostics>();
            services.AddScoped<IFilterDiagnostics, DiagnosticsFilter>();
            services.AddMvc().AddMvcOptions(options => {
                options.Filters.AddService(typeof(ViewResultDiagnostics));
                options.Filters.AddService(typeof(DiagnosticsFilter));
            });
        }
        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

# 清单 19-32：在 `Startup.cs` 文件中注册全局过滤器

全局过滤器是通过配置 MVC 服务包来设置的。在示例中，我使用了 `MvcOptions.Filters.AddService` 方法来全局注册过滤器。`AddService` 方法接受一个 .NET 类型，该类型将使用 `ConfigureServices` 方法中其他地方指定的生命周期规则进行实例化。我将其他过滤器类型的生命周期更改为作用域，以便为每个请求创建新实例。结果是，将为每个控制器的每个请求创建并应用 `ViewResultDiagnostics` 和 `DiagnosticsFilter` 过滤器的新实例。

**提示：** 你也可以使用 `Add` 方法而不是 `AddService` 方法来添加全局过滤器，这允许将过滤器对象注册为全局过滤器，而无需依赖依赖注入和服务提供程序。我将在下一节中使用 `Add` 方法。

我在 `Controllers` 文件夹中添加了一个名为 `GlobalController.cs` 的类文件，并用它来定义清单 19-33 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace Filters.Controllers {

public class GlobalController : Controller {

public ViewResult Index() => View("Message",

"This is the global controller");

}

}
```

清单 19-33：`Controllers` 文件夹中 `GlobalController.cs` 文件的内容

没有将任何过滤器应用于 `Global` 控制器，但如果你启动应用程序并请求 `/global` URL，你将看到两个全局过滤器的输出，如图 19-10 所示。

![A338050_6_En_19_Fig10_HTML.jpg](img/A338050_6_En_19_Fig10_HTML.jpg)

图 19-10：使用全局过滤器

## 理解并更改过滤器顺序

过滤器按特定顺序运行：授权、操作，然后是结果。但如果存在多个给定类型的过滤器，则它们的应用顺序由应用过滤器的范围决定。为了演示其工作原理，我在 `Infrastructure` 文件夹中添加了一个名为 `MessageAttribute.cs` 的类文件，并用它来定义清单 19-34 中所示的过滤器。

```csharp
using System.Text;

using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {

public class MessageAttribute : ResultFilterAttribute {

private string message;

public MessageAttribute(string msg) {

message = msg;

}

public override void OnResultExecuting(ResultExecutingContext context) {

WriteMessage(context, $"结果之前:{message}");

}

public override void OnResultExecuted(ResultExecutedContext context) {

WriteMessage(context, $"结果之后:{message}");

}

private void WriteMessage(FilterContext context, string msg) {

byte[] bytes = Encoding.ASCII

.GetBytes($"{msg}");

context.HttpContext.Response

.Body.Write(bytes, 0, bytes.Length);

}

}

}
```

清单 19-34：`Infrastructure` 文件夹中 `MessageAttribute.cs` 文件的内容

这是一个结果过滤器，它会在操作结果处理前后向响应中写入 HTML 片段。过滤器写入的消息通过构造函数参数进行配置，该参数可在作为特性应用时使用。在清单 19-35 中，我简化了 `Home` 控制器，并用 `Message` 过滤器的多个实例替换了之前示例中的过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;

using Filters.Infrastructure;

namespace Filters.Controllers {

[Message("This is the Controller-Scoped Filter")]

public class HomeController : Controller {

[Message("This is the First Action-Scoped Filter")]

[Message("This is the Second Action-Scoped Filter")]

public ViewResult Index() => View("Message",

"This is the Index action on the Home controller");

}

}
```

清单 19-35. 在 `HomeController.cs` 文件中应用过滤器

我更改了全局过滤器的集合，以便也使用 `Message` 过滤器，如清单 19-36 所示。

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

using Filters.Infrastructure;

namespace Filters {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddScoped();

services.AddScoped();

services.AddScoped();

services.AddScoped();

services.AddMvc().AddMvcOptions(options => {

options.Filters.Add(new

MessageAttribute("This is the Globally-Scoped Filter"));

});

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvcWithDefaultRoute();

}

}

}
```

清单 19-36. 在 `Startup.cs` 文件中创建全局过滤器

当 `Index` 方法响应请求时，将使用四个过滤器实例。如果你运行应用程序并请求默认 URL，你将在浏览器中看到以下输出：

```
Before Result:This is the Globally-Scoped Filter

Before Result:This is the Controller-Scoped Filter

Before Result:This is the First Action-Scoped Filter

Before Result:This is the Second Action-Scoped Filter

After Result:This is the Second Action-Scoped Filter

After Result:This is the First Action-Scoped Filter

After Result:This is the Controller-Scoped Filter

After Result:This is the Globally-Scoped Filter
```

默认情况下，MVC 会先运行全局过滤器，然后是应用于控制器过滤器的过滤器，最后是应用于操作方法的过滤器。一旦操作方法被调用或操作结果被处理，过滤器堆栈就会展开，这就是为什么输出中的 `After Result` 消息以相反顺序显示的原因。

## 更改过滤器顺序

可以通过实现 `IOrderedFilter` 接口来更改默认顺序，MVC 在确定如何按顺序堆叠过滤器时会查找该接口。以下是该接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IOrderedFilter : IFilterMetadata {

int Order { get; }

}

}
```

`Order` 属性返回一个 `int` 值；较低的值告诉 MVC 在具有较高 `Order` 值的过滤器之前应用该过滤器。便捷特性已经实现了 `IOrder` 值，在清单 19-37 中，我为应用于 `Home` 控制器的过滤器设置了 `Order` 属性。

**提示**

`TypeFilter` 和 `ServiceFilter` 特性也实现了 `IOrderedFilter` 接口，这意味着在使用依赖注入时，你也可以更改过滤器顺序。

```csharp
using Filters.Infrastructure;
using Microsoft.AspNetCore.Mvc;

namespace Filters.Controllers {
    [Message("This is the Controller-Scoped Filter", Order = 10)]
    public class HomeController : Controller {
        [Message("This is the First Action-Scoped Filter", Order = 1)]
        [Message("This is the Second Action-Scoped Filter", Order = -1)]
        public ViewResult Index() => View("Message",
            "This is the Index action on the Home controller");
    }
}
```

清单 19-37. 在 `HomeController.cs` 文件中设置过滤器顺序

`Order` 值也可以是负数，这是一种确保过滤器在具有默认顺序的任何全局过滤器之前应用的有用方法（尽管你也可以在创建全局过滤器时设置顺序）。如果你运行该示例，你将看到输出消息的顺序已更改，以反映新的优先级。

```
Before Result:This is the Second Action-Scoped Filter
Before Result:This is the Globally-Scoped Filter
Before Result:This is the First Action-Scoped Filter
Before Result:This is the Controller-Scoped Filter
After Result:This is the Controller-Scoped Filter
After Result:This is the First Action-Scoped Filter
After Result:This is the Globally-Scoped Filter
After Result:This is the Second Action-Scoped Filter
```

# 总结

在本章中，你了解了如何将处理横切关注点的逻辑封装为过滤器。我向你展示了可用的不同种类的过滤器以及如何实现它们。你了解了如何将过滤器作为特性应用于控制器和操作方法，以及如何将它们作为全局过滤器应用。在下一章中，我将向你展示如何使用控制器创建 Web 服务。

# 20. API 控制器

并非所有控制器都用于向客户端发送 HTML 文档。还有 API 控制器，用于提供对应用程序数据的访问。这是一个以前通过单独的 Web API 框架提供的功能，但现在已集成到 ASP.NET Core MVC 中。在本章中，我将解释 API 控制器在 Web 应用程序中的作用，描述它们解决的问题，并演示如何创建、测试和使用它们。表 20-1 将 API 控制器置于上下文中。

**表 20-1.** 将 API 控制器置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | API 控制器与常规控制器类似，不同之处在于其操作方法产生的响应是数据对象，这些对象在发送给客户端时不包含 HTML 标记。 |
| 它们为什么有用？ | API 控制器允许客户端访问应用程序中的数据，而无需同时接收向用户呈现该内容所需的 HTML 标记。并非所有客户端都是浏览器，也并非所有客户端都向用户呈现数据。API 控制器使应用程序开放，以支持新型客户端或由第三方开发的客户端。 |
| 如何使用它们？ | API 控制器的使用方式与常规 HTML 控制器相同。 |
| 是否有任何陷阱或限制？ | 最常见的问题与数据对象的序列化方式有关，以便它们可以发送给客户端。有关详细信息，请参阅“了解内容格式化”部分。 |
| 是否有任何替代方案？ | 你不必在项目中使用 API 控制器，但这样做可以增加平台对客户的价值。 |
| 自 MVC 5 以来它们是否发生了变化？ | API 控制器以前是通过 Web API 框架提供的，但现在已集成到 ASP.NET Core MVC 中，并且创建方式与常规控制器相同。 |

表 20-2 总结了本章内容。

**表 20-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 提供对应用程序中数据的访问 | 创建一个 API 控制器 | 1–11 |
| 从 API 控制器请求数据 | 使用 Ajax 查询，可以直接使用浏览器的 API，也可以通过像 jQuery 这样的库 | 12–14 |
| 向客户端提供多种不同数据格式 | 向 MVC 项目添加额外的序列化包 | 16–17 |
| 重写内容协商过程 | 使用 `Produces` 特性 | 18 |
| 允许客户端通过在 URL 中指定数据格式来覆盖 `Accept` 头 | 在 `Startup` 类中添加格式化器映射，添加一个捕获数据格式的段变量，并可选择应用 `FormatFilter` 特性 | 19–20 |
| 为内容协商过程提供完整支持 | 启用 `HttpNotAcceptableOutputFormatter` 格式化器，并设置 `RespectBrowserAcceptHeader` 配置属性 | 21–22 |
| 使用不同的操作方法接收不同格式的数据 | 应用 `Consumes` 特性 | 23 |

## 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `ApiControllers` 的空项目。

### 创建模型和仓库

我首先创建了 `Models` 文件夹，添加了一个名为 `Reservation.cs` 的类文件，并用它定义了清单 20-1 所示的模型类。

```csharp
namespace ApiControllers.Models {
    public class Reservation {
        public int ReservationId { get; set; }
        public string ClientName { get; set; }
        public string Location { get; set; }
    }
}
```

我还在 `Models` 文件夹中添加了一个名为 `IRepository.cs` 的文件，并用它定义了模型仓库的接口，如清单 20-2 所示。

```csharp
using System.Collections.Generic;
namespace ApiControllers.Models {
    public interface IRepository {
        IEnumerable<Reservation> Reservations { get; }
        Reservation this[int id] { get; }
        Reservation AddReservation(Reservation reservation);
        Reservation UpdateReservation(Reservation reservation);
        void DeleteReservation(int id);
    }
}
```

我在 `Models` 文件夹中添加了一个名为 `MemoryRepository.cs` 的类文件，并用它定义了 `IRepository` 接口的非持久化实现，如清单 20-3 所示。

```csharp
using System.Collections.Generic;
namespace ApiControllers.Models {
    public class MemoryRepository : IRepository {
        private Dictionary<int, Reservation> items;
        public MemoryRepository() {
            items = new Dictionary<int, Reservation>();
            new List<Reservation> {
                new Reservation { ClientName = "Alice", Location = "Board Room" },
                new Reservation { ClientName = "Bob", Location = "Lecture Hall" },
                new Reservation { ClientName = "Joe", Location = "Meeting Room 1" }
            }.ForEach(r => AddReservation(r));
        }
        // ... 其他方法实现
    }
}
```

## 创建RESTful API

```csharp
public Reservation this[int id] => items.ContainsKey(id) ? items[id] : null;

public IEnumerable<Reservation> Reservations => items.Values;

public Reservation AddReservation(Reservation reservation) {
    if (reservation.ReservationId == 0) {
        int key = items.Count;
        while (items.ContainsKey(key)) { key++; };
        reservation.ReservationId = key;
    }
    items[reservation.ReservationId] = reservation;
    return reservation;
}

public void DeleteReservation(int id) => items.Remove(id);

public Reservation UpdateReservation(Reservation reservation)
    => AddReservation(reservation);
}
```

该仓库在实例化时会创建一组简单的模型对象，由于没有持久化存储，任何更改在应用程序停止或重启后都会丢失。（关于如何创建持久化仓库的示例，请参见第 8 章中 SportsStore 示例应用程序的部分内容。）

### 创建控制器和视图

在本章后面，我将创建 RESTful 控制器，但作为准备工作，我需要创建一个常规控制器，为后续示例提供基础。我创建了`Controllers`文件夹，添加了一个名为`HomeController.cs`的文件，并用它定义了清单 20-4 所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    public class HomeController : Controller {
        private IRepository repository { get; set; }

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Reservations);

        [HttpPost]
        public IActionResult AddReservation(Reservation reservation) {
            repository.AddReservation(reservation);
            return RedirectToAction("Index");
        }
    }
}
```

该控制器定义了`Index`操作，这是应用程序的默认操作，用于渲染数据模型。它还定义了一个`AddReservation`操作，该操作仅可通过 HTTP `POST`请求访问，用于接收用户提交的表单数据。这些操作遵循第 17 章描述的 Post/Redirect/Get 模式，这样重新加载网页就不会产生重复的表单提交。

我创建了一个布局，以便将 HTML 内容与文档头部分离，这将简化本章后面的一些修改。我创建了`Views/Shared`文件夹，添加了一个名为`_Layout.cshtml`的布局文件，并添加了清单 20-5 所示的标记。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css" />
    <title>RESTful Controllers</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

接下来，我创建了`Views/Home`文件夹，添加了一个名为`Index.cshtml`的视图文件，并添加了清单 20-6 所示的内容。

```html
@model IEnumerable<Reservation>
@{  Layout = "_Layout"; }

<h4>Reservations</h4>
<form asp-action="AddReservation" method="post">
    <p>
        <label>Name:</label>
        <input name="ClientName" />
    </p>
    <p>
        <label>Location:</label>
        <input name="Location" />
    </p>
    <p><button type="submit">Add</button></p>
</form>

<table class="table table-condensed table-striped">
    <thead>
        <tr><th>ID</th><th>Client</th><th>Location</th></tr>
    </thead>
    <tbody>
        @foreach (var r in Model) {
            <tr>
                <td>@r.ReservationId</td>
                <td>@r.ClientName</td>
                <td>@r.Location</td>
            </tr>
        }
    </tbody>
</table>
```

这个强类型视图接收一个`Reservation`对象序列作为其模型，并使用 Razor `foreach`循环将它们填充到表格中。还有一个`form`表单，已配置为向`AddReservation`操作发送`POST`请求。

本章的示例依赖于 Bootstrap CSS 包。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板，在项目根目录创建了`bower.json`文件，并将该包添加到`dependencies`部分，如清单 20-7 所示。

```json
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "3.3.6"
    }
}
```

接下来，我在`Views`文件夹中创建了一个`_ViewImports.cshtml`文件，并用它来设置内置的标签助手，以便在 Razor 视图中使用，并导入模型命名空间，如清单 20-8 所示。

```csharp
@using ApiControllers.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

## 配置应用程序

我将所需的 NuGet 包添加到了`project.json`文件的`dependencies`部分，并在`tools`部分设置了 Razor 工具，如清单 20-9 所示。我删除了本章不需要的部分。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    }
  },
  "tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final"
  }
}
```

# RESTful Web Service 模式

从应用程序传递数据的最常见方法是使用表述性状态转移（Representational State Transfer）模式，即 REST。REST 没有详细的规范，这导致了许多不同的方法都归入 RESTful 的范畴。然而，有一些统一的理念对于客户端 Web 应用程序开发非常有用。

RESTful Web 服务的核心前提是拥抱 HTTP 的特性，使得请求方法（也称为动词）指定服务器要执行的操作，而请求 URL 指定一个或多个将要应用该操作的数据对象。

例如，以下是一个可能指向示例应用程序中特定 `Reservation` 的 URL：

```
/api/reservations/1
```

## 理解 RESTful 控制器的作用

示例应用程序是一个经典 Web 应用程序的示例。应用程序中的所有逻辑都存在于服务器端，包含在 C# 类中，这使得它们易于管理、测试和维护。但是，以这种方式设计的应用程序在速度、效率和开放性方面可能存在严重缺陷。

### 理解速度问题

目前，示例应用程序是一个同步 Web 应用程序。当用户单击“添加”按钮时，浏览器向服务器发送 POST 请求，等待响应，然后渲染接收到的 HTML。在此期间，用户除了等待之外什么也做不了。在开发过程中，当浏览器和服务器位于同一台机器上时，等待时间可能微乎其微；然而，已部署的应用程序会受到现实世界容量限制和延迟的影响，同步应用程序要求用户等待响应的时间可能会很长。

同步应用程序并不总是存在速度问题。例如，如果您正在为单个地点编写业务线应用程序，所有客户端都通过快速可靠的局域网连接，那么您可能没有问题需要解决。另一方面，如果您正在为基础架构较差的地区的移动客户端编写应用程序，那么速度问题可能会很严重。

> **提示**
> 某些浏览器允许您模拟不同类型的网络，这对于查看用户是否可能接受在多种场景下使用同步应用程序来说是一个有用的工具。例如，Google Chrome 提供了一个称为网络节流的功能，该功能在 F12 开发者工具的“网络”部分中可用。有一系列预定义的网络可供选择，或者您也可以通过指定上传和下载速率以及延迟来创建自己的网络。

### 理解效率问题

效率问题源于同步 Web 应用程序将浏览器视为仅用于显示服务器发送的 HTML 文档的 HTML 渲染引擎的方式。

例如，当用户首次请求示例应用程序的默认 URL 时，发回的 HTML 文档包含浏览器显示应用程序内容所需的一切，包括以下信息：

* 内容依赖于 Bootstrap CSS 文件，如果没有缓存的副本，则应下载该文件。
* 内容包含一个表单，该表单配置为向 `AddReservation` 操作发送 `POST` 请求。
* 内容包含一个表格，其主体包含三行已填充的数据。

示例应用程序很简单，初始请求导致服务器向客户端发送大约 1.3 KB 的数据。但是，当用户提交表单时，客户端再次重定向到 `Index` 操作，这会导致另外 1.3 KB 的数据来反映添加单行表格的情况。浏览器已经渲染了表单和表格，但这些都被丢弃，并替换为基本上相同内容的全新表示。

您可能认为 1.3 KB 的数据不算多，当然，您是对的。但是，如果您考虑有用内容与重复内容的比率，您会发现发送到浏览器的大部分数据都被浪费了。而且示例应用程序故意设计得很简单；很少有实际应用程序需要这么少的 HTML，并且随着应用程序复杂性的增加，重复内容的数量将大幅增加。

### 理解开放性问题

传统 Web 应用程序的最后一个问题是设计是封闭的，这意味着模型中的数据只能通过 `Home` 控制器提供的操作来访问。当需要在另一个应用程序中使用底层数据时，封闭的应用程序就会成为问题，尤其是当该应用程序由不同的团队甚至不同的组织开发时。开发人员通常认为应用程序的价值在于它为用户提供的用户交互，很大程度上是因为这些是我们花时间思考和编写的部分。但是，一旦应用程序建立起来并拥有活跃的用户群，应用程序包含的数据往往会变得重要。

## 介绍 REST 和 API 控制器

API 控制器是一种 MVC 控制器，负责提供对应用程序中数据的访问，而无需将其封装在 HTML 中。这允许检索或修改模型中的数据，而无需使用常规控制器（例如示例应用程序中的 `Home` 控制器）提供的操作。

## 设置 HTTP 端口

本章中的一些示例通过手动输入 URL 进行测试。为了便于描述，我将设置用于接收 HTTP 请求的端口。从 Visual Studio 的“项目”菜单中选择 `ApiControllers 属性`，显示“调试”选项卡，并将“应用 URL”字段的值更改为 `http://localhost:7000/`，如图 20-1 所示。设置端口号后，请务必保存更改。

![A338050_6_En_20_Fig1_HTML.jpg](img/A338050_6_En_20_Fig1_HTML.jpg)

图 20-1. 设置应用程序 URL

启动应用程序，填写表单，然后单击“添加”按钮；应用程序将向模型添加一个新的 `Reservation`，如图 20-2 所示。您对仓库所做的更改不会持久保存，当应用程序停止或重新启动时，这些更改将丢失。

![A338050_6_En_20_Fig2_HTML.jpg](img/A338050_6_En_20_Fig2_HTML.jpg)

图 20-2. 使用示例应用程序

清单 20-9. 在 `project.json` 文件中添加包

```json
{
  "dependencies": {
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": { "System.GC.Server": true }
  }
}
```

清单 20-10 展示了 `Startup` 类，该类配置了 NuGet 包提供的功能，并使用 `AddSingleton` 方法为模型仓库设置服务映射。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using ApiControllers.Models;

namespace ApiControllers {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton();
            services.AddMvc();
        }
        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 20-10. `Startup.cs` 文件的内容

# URL 的第一部分——`api`——用于将应用程序的数据部分与生成 HTML 的标准控制器分开。下一部分——`reservations`——指示将要被操作的对象集合。最后一部分——`1`——指定 `reservations` 集合中的单个对象。在示例应用程序中，它是唯一标识对象的 `ReservationId` 属性的值，该值将用于 URL。

标识对象的 URL 与 HTTP 方法结合以指定操作。在表 20-3 中，我列出了最常见的 HTTP 方法以及它们与示例 URL 结合时所代表的含义。我还包含了每个方法和 URL 组合的请求和响应中包含的数据（即负载）的详细信息。处理这些请求的 API 控制器使用响应状态码来报告请求的结果。

## 表 20-3. 将 HTTP 方法与 URL 结合以指定 RESTful Web 服务

| 动词 | URL | 描述 | 负载 |
|------|-----|------|------|
| `GET` | `/api/reservations` | 此组合检索所有对象。 | 响应包含完整的 `Reservation` 对象集合。 |
| `GET` | `/api/reservations/1` | 此组合检索 `ReservationId` 为 1 的预订对象。 | 响应包含指定的 `Reservation` 对象。 |
| `POST` | `/api/reservation` | 此组合创建一个新的 `Reservation`。 | 请求包含创建 `Reservation` 对象所需的其他属性的值。响应包含已存储的对象，确保客户端接收到保存的数据。 |
| `PUT` | `/api/reservation` | 此组合更新一个现有的 `Reservation`。 | 请求包含更改指定 `Reservation` 属性所需的值。响应包含已存储的对象，确保客户端接收到保存的数据。 |
| `DELETE` | `/api/reservation/1` | 此组合删除 `ReservationId` 为 1 的 `Reservation` 对象。 | 请求或响应中没有负载。 |

遵循 RESTful 约定并非强制要求，但它确实有助于使您的应用程序更易于使用，因为许多成熟的 Web 应用程序都采用了相同的通用方法。

## 创建 API 控制器

创建 API 控制器的过程建立在标准控制器的方法之上，并增加了一些附加功能来帮助指定呈现给客户端的 API。为了演示，我在 `Controllers` 文件夹中添加了一个名为 `ReservationController.cs` 的类文件，并用它来定义清单 20-11 中所示的类。我将在后续章节中分解此控制器提供的功能。

### 提示

请记住，控制器类可以定义在项目中的任何位置，而不仅仅是在 `Controllers` 文件夹中。对于大型复杂项目，将 API 控制器与常规 HTML 控制器分开定义，并将它们放在子文件夹甚至完全独立的文件夹中会很有帮助。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ReservationController : Controller {
        private IRepository repository;

        public ReservationController(IRepository repo) {
            repository = repo;
        }

        [HttpGet]
        public IEnumerable<Reservation> Get() => repository.Reservations;

        [HttpGet("{id}")]
        public Reservation Get(int id) => repository[id];

        [HttpPost]
        public Reservation Post([FromBody] Reservation res) =>
            repository.AddReservation(new Reservation {
                ClientName = res.ClientName,
                Location = res.Location
            });

        [HttpPut]
        public Reservation Put([FromBody] Reservation res) =>
            repository.UpdateReservation(res);

        [HttpDelete("{id}")]
        public void Delete(int id) => repository.DeleteReservation(id);
    }
}
```

*清单 20-11. Controllers 文件夹中 ReservationController.cs 文件的内容*

API 控制器的工作方式与常规控制器基本相同，这意味着您可以创建一个 POCO 控制器，或者从 `Controller` 基类派生一个类，后者可以更方便地访问请求上下文数据。

## 调整 RESTful 模式

REST 引发了一定程度的教条主义，关于 Web 应用程序 API 应如何呈现给客户端。REST 既不是标准，甚至也不是一个定义明确的模式，并且有一些有用的方法可以使 REST 更容易与 ASP.NET Core MVC 应用程序一起采用，但这些方法往往会激怒那些对什么是 RESTful 有固定看法的程序员。

在表 20-3 中，我为 `POST` 和 `PUT` 操作列出的 URL 并没有唯一标识一个资源，有些人认为这是 REST 的基本特征。对于 `POST` 操作，`Reservation` 对象的唯一标识符由模型分配，这意味着客户端无法将其作为 URL 的一部分提供。对于 `PUT` 操作，MVC 模型绑定特性（我将在第 26 章中描述，这也是我在清单 20-11 中应用 `FromBody` 属性的原因）使得从请求正文中接收要修改的 `Reservation` 对象的详细信息变得更加容易。因此，`Reservation` 控制器期望在那里找到标识要修改的模型对象的 `ReservationId` 值。

与所有模式一样，REST 是一个包含有用和实用想法的起点。它不是一个必须不惜一切代价遵循的严格标准，唯一重要的是编写能够被理解、测试和维护的代码。适应 MVC 应用程序的性质和存储库的设计可以使应用程序更简单，同时仍然为客户端提供有用的 API。我的建议是将模式视为指导原则，并根据自己的需求进行调整——这对于 REST 和 MVC 本身都是如此。

## 定义路由

API 控制器的路由只能使用 `Route` 属性定义，而不能在 `Startup` 类的应用程序配置中定义。API 控制器的约定是使用以 `api` 为前缀的路由，后跟控制器名称，以便通过 URL `/api/reservation` 访问清单 20-11 中所示的 `ReservationController` 控制器，如下所示：

```csharp
[Route("api/[controller]")]
public class ReservationController : Controller {
    ...
}
```

## 声明依赖项

API 控制器的实例化方式与常规控制器相同，这意味着它们可以声明将使用服务提供程序解析的依赖项。`ReservationController` 类声明了对 `IRepository` 接口的构造函数依赖项，该依赖项将被解析以提供对模型中数据的访问。

```csharp
public ReservationController(IRepository repo) {
    repository = repo;
}
```

## 定义操作方法

每个操作方法都带有一个属性，该属性指定其接受的 HTTP 方法，如下所示：

```csharp
[HttpGet]
public IEnumerable<Reservation> Get() => repository.Reservations;
```

`HttpGet` 属性是一组用于将操作方法访问权限限制为具有特定 HTTP 方法或谓词的请求的属性之一。完整的属性集在表 20-4 中描述。

**表 20-4.** HTTP 方法属性

| 名称 | 描述 |
| --- | --- |
| `HttpGet` | 此属性指定该操作只能由使用 `GET` 谓词的 HTTP 请求调用。 |
| `HttpPost` | 此属性指定该操作只能由使用 `POST` 谓词的 HTTP 请求调用。 |
| `HttpDelete` | 此属性指定该操作只能由使用 `DELETE` 谓词的 HTTP 请求调用。 |
| `HttpPut` | 此属性指定该操作只能由使用 `PUT` 谓词的 HTTP 请求调用。 |
| `HttpPatch` | 此属性指定该操作只能由使用 `PATCH` 谓词的 HTTP 请求调用。 |
| `HttpHead` | 此属性指定该操作只能由使用 `HEAD` 谓词的 HTTP 请求调用。 |
| `AcceptVerbs` | 此属性用于指定多个 HTTP 动词。 |

通过将路由片段作为 HTTP 方法属性的参数，可以进一步细化路由，如下所示：

```csharp
[HttpGet("{id}")]
public Reservation Get(int id) => repository[id];
```

路由片段 `{id}` 与应用于控制器的 `Route` 属性定义的路由以及基于 HTTP 方法的约束相结合。在这种情况下，这意味着可以通过发送一个 `GET` 请求来访问此操作，该请求的 URL 匹配 `/api/reservations/{id}` 路由模式，其中 `id` 段用于标识应检索的预订对象。

请注意，为 API 控制器生成的路由不包含 `{action}` 段变量，这意味着操作方法的名称不是定位特定方法所需的 URL 的一部分。API 控制器中的所有操作都通过相同的基 URL（例如 `/api/reservation`）访问，并通过 HTTP 方法和可选段来区分它们。

## 定义操作结果

API 控制器的操作方法不依赖 `ViewResult` 对象来呈现其结果，因为在传递数据时不需要视图。相反，API 控制器操作方法返回数据对象，如下所示：

```csharp
[HttpGet]
public IEnumerable Get() => repository.Reservations;
```

此操作返回一个 `Reservation` 对象序列，并让 MVC 负责将它们序列化为客户端可以处理的格式。我将在“了解内容格式化”部分更详细地解释此过程。

## 自定义 API 结果

API 控制器最吸引人的方面之一是，你可以直接从操作方法返回 C# 对象，然后让 MVC 自行处理。MVC 非常擅长处理这些工作。例如，如果你从 API 控制器操作方法返回 `null`，则客户端将收到 `204 – No Content` 响应。

但是 API 控制器也能够使用普通控制器可用的功能，这意味着你可以通过从操作方法返回一个 `IActionResult` 来覆盖默认行为，从而指定你想要发送的结果类型。例如，以下是示例控制器中一个操作方法的实现，该方法针对不对应模型中任何对象的查询发送 `404 – Not Found` 响应：

```csharp
[HttpGet("{id}")]
public IActionResult Get(int id) {
    Reservation result = repository[id];
    if (result == null) {
        return NotFound();
    } else {
        return Ok(result);
    }
}
```

如果存储库中没有指定 ID 的对象，则调用 `NotFound` 方法，该方法会创建一个 `NotFoundResult` 对象，进而向客户端发送 `404 – Not Found` 响应。如果存储库中存在对象，则调用 `Ok` 方法来创建一个 `ObjectResult` 对象。`Ok` 方法允许我在返回 `IActionResult` 的操作中将对象发送给客户端，如第 17 章所述。你通常不需要覆盖默认的 API 控制器响应，但如果确实需要，可以使用所有可用的操作结果。

## 测试 API 控制器

有许多工具可用于帮助测试 Web 应用程序 API。很好的例子包括 Fiddler ([www.telerik.com/fiddler](http://www.telerik.com/fiddler))，它是一个独立的 HTTP 调试工具，以及 Swashbuckle ([`github.com/domaindrivendev/Swashbuckle`](http://github.com/domaindrivendev/Swashbuckle))，它是一个 NuGet 包，可为应用程序添加一个描述其 API 操作并允许测试这些操作的摘要页面。

但确保 API 控制器正常工作的最简单方法是使用 PowerShell，它可以轻松地从 Windows 命令行创建 HTTP 请求，并让你专注于 API 操作的结果，而无需深入研究细节。在接下来的部分中，我将向你展示如何使用 PowerShell 测试 `Reservation` 控制器提供的每个操作。你可以打开一个新的 PowerShell 窗口来运行测试命令，或者使用 Visual Studio 的包管理器控制台窗口，该窗口也使用 PowerShell。

### 测试 GET 操作

要测试 `Reservation` API 控制器提供的 `GET` 操作，请打开一个 PowerShell 窗口并键入以下命令：

```powershell
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

此命令使用 `Invoke-RestMethod` PowerShell cmdlet 向 `/api/reservation` URL 发送一个 `GET` 请求。结果会被解析并格式化，使数据易于阅读，如下所示：

```
reservationId clientName location
------------- ---------- --------
0             Alice      Board Room
1             Bob        Lecture Hall
2             Joe        Meeting Room 1
```

服务器以 JSON 格式响应 GET 请求，返回模型中包含的 `Reservation` 对象，`Invoke-RestMethod` cmdlet 以表格形式呈现这些对象。

### 了解 JSON

JavaScript 对象表示法 (JSON) 已成为 Web 应用程序的标准数据格式。JSON 之所以流行，是因为它简单、简洁且易于使用。在 JavaScript 代码中处理 JSON 数据尤其容易，因为 JSON 格式类似于 JavaScript 代码中表达字面量对象的方式。现代浏览器包含对生成和解析 JSON 数据的内置支持，而流行的 JavaScript 库（如 jQuery）会自动进行 JSON 转换。

尽管 JSON 是从 JavaScript 发展而来的，但其结构对于 C# 开发人员来说也很容易阅读和理解。例如，以下是示例应用程序中 API 控制器的响应：

```json
[{"reservationId":0,"clientName":"Alice","location":"Board Room"},
{"reservationId":1,"clientName":"Bob","location":"Lecture Hall"},
{"reservationId":2,"clientName":"Joe","location":"Meeting Room 1"}]
```

此 JSON 字符串描述了一个对象数组。数组由 `[` 和 `]` 字符表示，每个对象由 `{` 和 `}` 字符表示。对象是键/值对的集合，其中每个键与其值之间用冒号（`:` 字符）分隔，对之间用逗号（`,` 字符）分隔。这大致类似于我在 `MemoryRepository` 类中用于定义清单 20-3 中数据的 C# 字面量语法。

```csharp
new List {
new Reservation { ClientName = "Alice", Location = "Board Room" },
new Reservation { ClientName = "Bob", Location = "Lecture Hall" },
new Reservation { ClientName = "Joe", Location = "Meeting Room 1" }
```

但请注意，MVC 会将属性名称的字母大小写从 C# 惯例（`ClientName`，首字母大写）转换为 JavaScript 惯例（`clientName`，首字母小写）。

尽管格式并不完全相同，但两者有足够的相似性，使得 C# 开发者无需费力就能阅读和理解 JSON 数据。对于大多数 Web 应用程序，你无需深入了解 JSON 的细节，因为 MVC 已经完成了所有繁重的工作。不过，你可以在 [`www.json.org`](http://www.json.org) 上了解更多关于 JSON 的信息。

`Reservation` 控制器提供了两个 `GET` 操作。当向 `/api/reservation` 发送 `GET` 请求时，会返回一个包含所有对象的模型响应。要检索单个对象，需要将其 `ReservationId` 值指定为 URL 的最后一段，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation/1 -Method GET
```

此命令请求 `ReservationId` 值为 1 的 `Reservation` 对象，并产生以下结果：

```
reservationId clientName location
------------- ---------- --------
1 Bob        Lecture Hall
```

## 测试 POST 操作

API 控制器提供的所有操作都可以使用 PowerShell 进行测试，尽管命令的格式可能有些繁琐。以下是一个向 API 控制器发送 `POST` 请求以在存储库中创建新 `Reservation` 对象，并写出响应中返回数据的命令：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method POST -Body (@{clientName = "Anne"; location = "Meeting Room 4"} | ConvertTo-Json) -ContentType "application/json"
```

此命令使用 `-Body` 参数指定请求的主体，该主体被编码为 JSON。`-ContentType` 参数用于设置请求的 `Content-Type` 标头。该命令将产生以下结果：

```
reservationId clientName location
------------- ---------- --------
3 Anne       Meeting Room 4
```

`POST` 操作使用 `clientName` 和 `location` 值创建一个 `Reservation` 对象，并将新对象的 JSON 表示返回给客户端，其中包含分配给新对象的 `ReservationId` 值。这看起来可能像是客户端仅仅接收了它在请求中发送给服务器的数据值，但这种方法确保了客户端使用的是与服务器相同的数据，并处理了服务器对从客户端接收的数据进行的任何格式化或转换。要查看 `POST` 请求的效果，请向 `/api/reservation` API 发送另一个 GET 请求，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

客户端返回的数据反映了新 `Reservation` 对象的添加。

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Lecture Hall
2 Joe        Meeting Room 1
3 Anne       Meeting Room 4
```

## 测试 PUT 操作

`PUT` 方法用于更改模型中已有的对象。对象的 `ReservationId` 作为请求 URL 的一部分指定，而 `clientName` 和 `location` 值则在请求主体中提供。以下是一个发送 `PUT` 请求以修改 `Reservation` 对象的 PowerShell 命令：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method PUT -Body (@{reservationId = "1"; clientName = "Bob"; location = "Media Room"} | ConvertTo-Json) -ContentType "application/json"
```

此请求更改了 `ReservationId` 值为 1 的 `Reservation` 对象，并为 `Location` 属性指定了一个新值。如果你运行该命令，将看到以下响应，表明更改已生效：

```
reservationId clientName location
------------- ---------- --------
1 Bob        Media Room
```

要查看 `PUT` 请求的效果，请向 `/api/reservation` API 发送另一个 GET 请求，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

客户端返回的数据反映了新 `Reservation` 对象的添加。

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Media Room
2 Joe        Meeting Room 1
3 Anne       Meeting Room 4
```

## 测试 DELETE 操作

最后的测试是发送一个 `DELETE` 请求，该请求将从存储库中移除一个 `Reservation`，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation/2 -Method DELETE
```

`Reservation` 控制器中接受 `DELETE` 请求的操作不返回结果，因此命令完成后不会显示任何数据。要查看删除的效果，请使用以下命令请求存储库的内容：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

`ReservationId` 值为 `2` 的 `Reservation` 已从存储库中移除。

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Media Room
3 Anne       Meeting Room 4
```

## 在浏览器中使用 API 控制器

定义 API 控制器解决了我的应用程序的开放性问题，但并未解决速度或效率问题。为此，我需要更新应用程序的 HTML 部分，使其依赖 JavaScript 向 API 控制器发送 HTTP 请求来执行数据操作。

在浏览器中，异步 HTTP 请求通常被称为 Ajax 请求，其中 Ajax 曾是 Asynchronous JavaScript and XML（异步 JavaScript 和 XML）的缩写。XML 数据格式近年来已不再流行，但 Ajax 这个名称仍用于指代异步 HTTP 请求，即使它们返回的是 JSON 数据。更广泛地说，本节描述的技术是单页应用程序的基础，其中单个 HTML 页面中的 JavaScript 用于拉取应用程序多个部分的数据，并动态生成要显示的内容。

> **注意**
> 客户端开发本身就是一个主题，超出了本书的范围。在本节中，我仅创建一个基本的异步 HTTP 请求，不做详细解释，只是为了让你了解其实现方式。有关如何使用 JavaScript 和 jQuery 创建使用 API 控制器服务的单页应用程序的详细内容，请参阅我同样由 Apress 出版的 *Pro ASP.NET Core MVC Client Development* 一书。

浏览器提供了一个用于发出 Ajax 请求的 JavaScript API，但使用起来有些不便，并且浏览器在实现某些可选功能时存在差异。发出 Ajax 请求的最简单方法是使用 jQuery 库，这是一个在客户端开发中非常实用的工具。在清单 20-12 中，我将 jQuery 包添加到了 `bower.json` 文件中。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6",
    "jquery": "2.2.4"
  }
}
```

实际上，由于某些 Bootstrap 功能依赖于 jQuery，Bower 已经将包安装到了 `wwwroot/lib` 文件夹中。清单 20-12 中的添加操作使该依赖关系变得明确。

# 理解包管理与内容格式化

使用 `Bower` 向项目添加包时，你得到的版本号可能并非预期。`NPM` 会下载多个版本的包并并行管理，以确保一切正常运行，但 `Bower` 无法做到这一点，因为浏览器在运行时无法处理同一代码的不同版本。在撰写本文时，`jQuery` 库的最新版本是 `3.0.0`，但我在清单 20-12 中指定了版本 `2.2.4`，因为这是 `Bootstrap 3.3.6` 兼容的版本。在 `bower.json` 文件中指定 `jQuery 3.0.0` 不会导致 `Bower` 升级 `jQuery`，因为这样做会导致指定版本与 `Bootstrap` 所需的版本不匹配。

为了使用 `jQuery` 提供的功能，我创建了 `wwwroot/js` 文件夹，并添加了一个名为 `client.js` 的 JavaScript 文件，其内容如清单 20-13 所示。

```javascript
$(document).ready(function () {
    $("form").submit(function (e) {
        e.preventDefault();
        $.ajax({
            url: "api/reservation",
            contentType: "application/json",
            method: "POST",
            data: JSON.stringify({
                clientName: this.elements["ClientName"].value,
                location: this.elements["Location"].value
            }),
            success: function(data) {
                addTableRow(data);
            }
        })
    });
});

var addTableRow = function (reservation) {
    $("table tbody").append("<tr><td>" + reservation.reservationId + "</td><td>"
        + reservation.clientName + "</td><td>"
        + reservation.location + "</td></tr>");
}
```

该 JavaScript 文件在用户于浏览器中提交表单时做出响应，将表单数据编码为 JSON，并通过 HTTP `POST` 请求发送到服务器。服务器返回的 JSON 数据由 `jQuery` 自动解析，然后用于向 HTML 表格添加一行。在清单 20-14 中，我更新了布局，为 `client.js` 文件添加了 `jQuery` 库的脚本元素。

```html
<!DOCTYPE html>
<html>
<head>
    <title>RESTful 控制器</title>
    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/js/client.js"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

第一个 `script` 元素告诉浏览器加载 `jQuery` 库，第二个元素指定包含自定义代码的文件。

如果你运行应用程序并使用 HTML 表单在应用程序仓库中创建一个 `Reservation`，不会看到明显的视觉差异，但如果你检查浏览器发送的 HTTP 请求，会发现它所需的数据量远少于同步版本的应用程序。在我的简单测试中，异步请求需要 `480` 字节的数据，约为同步请求所需数据的 `40%`。在实际应用中，这种改进更为显著，因为数据的大小通常远小于用于显示数据的 HTML 文档的大小。

## 理解内容格式化

当操作方法返回一个 C# 对象作为结果时，MVC 必须确定使用哪种数据格式来编码该对象并将其发送给客户端。在本节中，我将解释默认流程是什么，以及它如何受到客户端发送的请求和应用程序配置的影响。为了帮助解释该流程的工作原理，我在 `Controllers` 文件夹中添加了一个名为 `ContentController.cs` 的类文件，并用它定义了清单 20-15 中所示的 API 控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ContentController : Controller {
        [HttpGet("string")]
        public string GetString() => "这是一个字符串响应";

        [HttpGet("object")]
        public Reservation GetObject() => new Reservation {
            ReservationId = 100,
            ClientName = "Joe",
            Location = "Board Room"
        };
    }
}
```

我为该控制器中的两个操作指定了静态段变量作为 `HttpGet` 属性的参数，这意味着可以通过 `/api/controller/string` 和 `/api/controller/object` URL 访问它们。`Content` 控制器甚至没有松散地遵循 REST 模式，但这将有助于轻松理解内容协商的工作原理。

MVC 选择的内容格式取决于四个因素：客户端可接受的格式、MVC 可生成的格式、操作指定的内容策略以及操作方法返回的类型。弄清楚所有这些如何协同工作可能令人望而生畏，但好消息是，默认策略对大多数应用程序来说都运行良好，你只需要在需要做出更改或未获得预期格式的结果时，了解幕后发生的事情即可。

### 理解默认内容策略

起点是标准应用程序配置，当客户端和操作方法均未对可用格式施加任何限制时使用。在这种情况下，结果是简单且可预测的。

1. 如果操作方法返回一个 `string`，则该字符串会原封不动地发送给客户端，响应的 `Content-Type` 标头设置为 `text/plain`。
2. 对于所有其他数据类型，包括 `int` 等其他简单类型，数据会被格式化为 JSON，响应的 `Content-Type` 标头设置为 `application/json`。

字符串受到特殊处理的原因是，当它们被编码为 JSON 时会引起问题。当你编码其他简单类型（例如 C# `int` 值 `2`）时，结果是一个带引号的字符串，例如 `"2"`。当你编码一个字符串时，最终会得到两组引号，因此 `"Hello"` 会变成 `""Hello""`。并非所有客户端都能很好地处理这种双重编码，因此使用 `text/plain` 格式并完全避开该问题更为可靠。这很少成为问题，因为很少有应用程序发送 `string` 值；更常见的是以 JSON 格式发送对象。你可以通过使用 PowerShell 看到这两种结果。以下是调用 `GetString` 方法（返回一个 `string`）的命令：

```powershell
Invoke-WebRequest http://localhost:7000/api/content/string | select @{n = 'Content-Type';e = { $_.Headers."Content-Type" }}, Content
```

此命令向 `/api/content/string` URL 发送一个 `GET` 请求，并处理响应以显示 `Content-Type` 标头和响应内容。

**提示：** 如果你尚未完成 Internet Explorer 的初始设置，使用 `Invoke-WebRequest` cmdlet 时可能会收到错误。在 Windows 10 机器上尤其可能发生，因为 Edge 已取代 IE。可以通过运行 IE 并选择所需的初始配置来解决此问题。

该命令产生以下输出：

```
Content-Type              Content
------------              -------
text/plain; charset=utf-8 这是一个字符串响应
```

同样的命令也可以通过仅更改请求的 URL 来显示 JSON 格式，如下所示：

```powershell
Invoke-WebRequest http://localhost:7000/api/content/object | select @{n = 'Content-Type';e = { $_.Headers."Content-Type" }}, Content
```


## 理解内容协商

大多数客户端会在请求中包含一个 `Accept` 标头，该标头指定它们愿意在响应中接收的格式集合，以一组 MIME 类型表示。以下是 Google Chrome 在请求中发送的 `Accept` 标头：

```
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
```

这个标头表明 Chrome 可以处理 HTML 和 XHTML 格式（XHTML 是符合 XML 规范的 HTML 方言）、XML 以及 WEBP 图像格式。标头中的 `q` 值指定了相对偏好，默认值为 1.0。为 `application/xml` 指定 `q` 值为 0.9，是告诉服务器 Chrome 可以接受 XML 数据，但更倾向于处理 HTML 或 XHTML。最后一项 `*/*` 告诉服务器 Chrome 可以接受任何格式，但其 `q` 值表明这是指定类型中优先级最低的。综合来看，Chrome 发送的 `Accept` 标头向服务器提供了以下信息：

1. Chrome 更倾向于接收 HTML 或 XHTML 数据，或 WEBP 图像。
2. 如果这些格式不可用，那么次优选的格式是 XML。
3. 如果所有首选格式都不可用，那么 Chrome 将接受任何格式。

你可能会由此认为，可以通过设置 `Accept` 标头来更改 MVC 应用程序请求所接收的格式，但事实并非如此——或者说，目前还不能这样工作，因为还需要做一些准备工作。首先，这里有一个 PowerShell 命令，它向 `GetObject` 方法发送一个 `GET` 请求，并附带一个 `Accept` 标头，指定客户端只接受 XML 数据：

```
Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept="application/xml"} | select @{n = 'Content-Type';e = { $_.Headers."Content-Type" }}, Content
```

以下是结果，显示服务器发送了一个 `application/json` 响应：

```
Content-Type                    Content

------------                    -------

application/json; charset = utf-8 {"reservationId":100,

"clientName":"Joe",

"location":"Board Room"}
```

包含 `Accept` 标头对格式没有影响，即使服务器向客户端发送了其未指定的格式。问题在于，默认情况下，MVC 被配置为仅支持 JSON，因此它没有其他可用的格式。MVC 不会返回错误，而是发送 JSON 数据，希望客户端能够处理它，即使这不是请求的 `Accept` 标头指定的格式之一。

## 配置 JSON 序列化器

ASP.NET Core MVC 使用一个名为 `Json.Net` 的流行第三方 JSON 包来将对象序列化为 JSON。默认配置适用于大多数项目，但如果需要以特定方式创建 JSON，则可以更改配置。在 `Startup` 类中使用 `AddMvc().AddJsonOptions` 扩展方法，该方法提供对 `MvcJsonOptions` 对象的访问，通过该对象配置 `Json.Net` 包。有关可用配置选项的详细信息，请参阅 [www.newtonsoft.com/json](http://www.newtonsoft.com/json)。

## 启用 XML 格式化

要查看内容协商的实际效果，你必须让 MVC 在用于编码响应数据的格式上有一些选择。尽管 JSON 已成为 Web 应用程序的默认格式，但 MVC 也可以支持将数据编码为 XML。我将包含 XML 支持的 NuGet 包添加到了 `project.json` 文件的 `dependencies` 部分，如清单 20-16 所示。

```
...

"dependencies": {

"Microsoft.NETCore.App": {

"version": "1.0.0",

"type": "platform"

},

"Microsoft.AspNetCore.Diagnostics": "1.0.0",

"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",

"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",

"Microsoft.Extensions.Logging.Console": "1.0.0",

"Microsoft.AspNetCore.Mvc": "1.0.0",

"Microsoft.AspNetCore.StaticFiles": "1.0.0",

"Microsoft.AspNetCore.Razor.Tools": {

"version": "1.0.0-preview2-final",

"type": "build"

},

"Microsoft.AspNetCore.Mvc.Formatters.Xml": "1.0.0"

},

...

清单 20-16.

在 project.json 文件中添加 XML 格式化包
```

添加 `Microsoft.AspNetCore.Mvc.Formatters.Xml` 包后，会提供一些扩展方法，可用于在 `Startup.cs` 文件中启用 XML 格式化，如清单 20-17 所示。

`提示`

你可以通过从 `Microsoft.AspNetCore.Mvc.Formatters.OutputFormatter` 类派生来创建自己的内容格式。这通常没什么用，因为创建自定义数据格式并不是公开应用程序数据的有用方式，而且最常见的格式——JSON 和 XML——已经实现了。

```
using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

using ApiControllers.Models;

namespace ApiControllers {

public class Startup {

public void ConfigureServices(IServiceCollection services) {

services.AddSingleton();

services.AddMvc().AddXmlDataContractSerializerFormatters();

}

public void Configure(IApplicationBuilder app) {

app.UseStatusCodePages();

app.UseDeveloperExceptionPage();

app.UseStaticFiles();

app.UseMvcWithDefaultRoute();

}

}

}

清单 20-17.

在 Startup.cs 文件中启用 XML 格式化
```

当 MVC 只有 JSON 格式可用时，它别无选择，只能将响应编码为 JSON。现在有了选择，你可以更充分地看到内容协商过程的工作情况。

`提示`

我在清单 20-17 中使用了 `AddXmlDataContractSerializerFormatters` 扩展方法，但你也可以使用 `AddXmlSerializerFormatters` 扩展方法，它提供了对较旧序列化类的访问。如果你正在为较旧的 .NET 客户端生成 XML 内容，这种差异可能会有所帮助。

以下是再次请求 XML 数据的 PowerShell 命令：

```
Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept="application/xml"} | select @{n = 'Content-Type';e = { $_.Headers."Content-Type" }}, Content
```


# 内容协商与格式处理

## 指定操作数据格式

你可以通过应用 `Produces` 属性来覆盖内容协商系统，并直接在操作方法上指定数据格式，如清单 20-18 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ContentController : Controller {
        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object")]
        [Produces("application/json")]
        public Reservation GetObject() => new Reservation {
            ReservationId = 100,
            ClientName = "Joe",
            Location = "Board Room"
        };
    }
}
```

清单 20-18. 在 `ContentController.cs` 文件中指定数据格式

`Produces` 属性是一个过滤器，用于更改 `ObjectResult` 对象的内容类型，MVC 在后台使用这些对象来表示 API 控制器中的操作结果。该属性的参数指定了将用于操作结果的格式，也可以指定其他允许的类型。`Produces` 属性强制使用响应的格式，可以通过运行以下 PowerShell 命令来查看：

```powershell
(Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept = "application/xml"}).Headers."Content-Type"
```

此命令显示对 `/api/content/object` URL 的 `GET` 请求的响应中 `Content-Type` 标头的值。运行该命令显示使用了 JSON，正如 `Produces` 属性所指定的那样，即使请求的 `Accept` 标头指定了应使用 XML。

运行此命令，你将看到现在服务器返回的是 XML 数据，而不是 JSON，如下所示（为简洁起见，我省略了 XML 命名空间属性）：

```
Content-Type                   Content
------------                   -------
application/xml; charset = utf-8 
 Joe
 Board Room
```

## 从路由或查询字符串获取数据格式

`Accept` 头并不总是由编写客户端的程序员控制，尤其是在使用旧浏览器或工具包进行开发时。对于这种情况，允许通过用于定位操作方法的路由或请求 URL 的查询字符串部分来请求响应的数据格式会很有帮助。第一步是在 `Startup` 类中定义简写值，这些值可用于在路由或查询字符串中引用格式。默认情况下有一个映射，其中 `json` 用作 `application/json` 的简写。在清单 20-19 中，我为 XML 添加了一个额外的映射。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using ApiControllers.Models;
using Microsoft.Net.Http.Headers;

namespace ApiControllers {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton();
            services.AddMvc()
                .AddXmlDataContractSerializerFormatters()
                .AddMvcOptions(opts => {
                    opts.FormatterMappings.SetMediaTypeMappingForFormat("xml",
                        new MediaTypeHeaderValue("application/xml"));
                });
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

`MvcOptions.FormatterMappings` 属性用于设置和管理映射。在清单中，我使用了 `SetMediaTypeMappingForFormat` 方法创建一个新映射，以便简写 `xml` 将引用 `application/xml` 格式。下一步是将 `FormatFilter` 属性应用于操作方法，并可选择调整操作的路由，使其包含 `format` 段变量，如清单 20-20 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ContentController : Controller {
        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        [Produces("application/json", "application/xml")]
        public Reservation GetObject() => new Reservation {
            ReservationId = 100,
            ClientName = "Joe",
            Location = "Board Room"
        };
    }
}
```

我已将 `FormatFilter` 属性应用于 `GetObject` 方法，并修改了操作的路由，使其包含可选的 `format` 段。你不必在 `FormatFilter` 属性中使用 `Produces` 属性，但如果使用，只有指定了 `Produces` 属性已配置格式的请求才会生效。指定了 `Produces` 属性未配置格式的请求将收到 `404 – Not Found` 响应。如果不应用 `Produces` 属性，则请求可以指定 MVC 已配置使用的任何格式。

我还将 `application/xml` 格式添加到了 `Produces` 属性中，以便操作方法支持 JSON 和 XML 两种请求。

以下 PowerShell 命令在请求 URL 中指定了 `xml` 格式：

```powershell
(Invoke-WebRequest http://localhost:7000/api/content/object/xml).Headers."Content-Type"
```

运行此命令将显示响应的内容类型，如下所示：

```
application/xml; charset = utf-8
```

`FormatFilter` 属性查找名为 `format` 的路由段变量，获取其中包含的简写值，并从应用程序配置中检索关联的数据格式。然后使用此格式进行响应。如果没有可用的路由数据，则也会检查查询字符串。以下是使用查询字符串请求 XML 的 PowerShell 命令：

```powershell
(Invoke-WebRequest http://localhost:7000/api/content/object?format=xml).Headers."Content-Type"
```

## 格式覆盖与内容协商

`FormatFilter`属性找到的格式会覆盖`Accept`头指定的任何格式，这使格式选择权掌握在客户端开发人员手中，即使在使用不允许设置`Accept`头的工具包和浏览器时也是如此。

## 启用完整内容协商

对于大多数应用程序，在没有其他可用格式时发送 JSON 数据是一种合理的策略，因为 Web 应用程序客户端更可能错误地设置了其`Accept`头，而不是无法处理 JSON。也就是说，如果无论`Accept`头如何设置都返回 JSON，某些应用程序将不得不处理导致问题的客户端。实现内容协商需要在`Startup`类中进行两项配置更改，如清单`20-21`所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using ApiControllers.Models;
using Microsoft.Net.Http.Headers;
using Microsoft.AspNetCore.Mvc.Formatters;

namespace ApiControllers {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton();
            services.AddMvc()
                .AddXmlDataContractSerializerFormatters()
                .AddMvcOptions(opts => {
                    opts.FormatterMappings.SetMediaTypeMappingForFormat("xml",
                        new MediaTypeHeaderValue("application/xml"));
                    opts.RespectBrowserAcceptHeader = true;
                    opts.ReturnHttpNotAcceptable = true;
                });
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

`RespectBrowserAcceptHeader`选项用于控制是否完全尊重`Accept`头。`ReturnHttpNotAcceptable`选项用于控制在没有合适格式可用时是否向客户端发送 406 - Not Acceptable 响应。

我还必须从操作方法中移除`Produces`属性，以便内容协商过程不会被覆盖，如清单`20-22`所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ContentController : Controller {
        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        //[Produces("application/json", "application/xml")]
        public Reservation GetObject() => new Reservation {
            ReservationId = 100,
            ClientName = "Joe",
            Location = "Board Room"
        };
    }
}
```

以下 PowerShell 命令向`/api/content/object`URL 发送一个`GET`请求，并带有指定应用程序无法提供的内容类型的`Accept`头：

```powershell
Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept = "application/custom"}
```

如果运行此命令，你将看到显示 406 错误消息，向客户端指示服务器无法提供请求的格式。

## 接收不同数据格式

当客户端向控制器发送数据时（例如在`POST`请求中），你可以使用`Consumes`属性指定不同的操作方法来处理特定的数据格式，如清单`20-23`所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ContentController : Controller {
        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        //[Produces("application/json", "application/xml")]
        public Reservation GetObject() => new Reservation {
            ReservationId = 100,
            ClientName = "Joe",
            Location = "Board Room"
        };

        [HttpPost]
        [Consumes("application/json")]
        public Reservation ReceiveJson([FromBody] Reservation reservation) {
            reservation.ClientName = "Json";
            return reservation;
        }

        [HttpPost]
        [Consumes("application/xml")]
        public Reservation ReceiveXml([FromBody] Reservation reservation) {
            reservation.ClientName = "Xml";
            return reservation;
        }
    }
}
```

清单`20-23`. 在`ContentController.cs`文件中处理不同数据格式

`ReceiveJson`和`ReceiveXml`操作都接受`POST`请求，它们之间的区别在于通过`Consumes`属性指定的数据格式，该属性检查`Content-Type`标头以确定操作方法是否可以处理该请求。结果是，当请求的`Content-Type`设置为`application/json`时，将使用`ReceiveJson`方法；但如果`Content-Type`标头设置为`application/xml`，则将使用`ReceiveXml`方法。

# 总结

在本章中，我解释了 API 控制器在 MVC 应用程序中所扮演的角色。我演示了如何创建和测试 API 控制器，简要演示了如何使用 jQuery 发出异步 HTTP 请求，并解释了内容格式化过程。在下一章中，我将更详细地解释视图和视图引擎的工作原理。

## 21. 视图

在第 17 章中，你看到了操作方法如何返回`ViewResult`对象，这告诉 MVC 渲染一个视图并向客户端返回 HTML 响应。

在本书中，你已经看到许多示例中使用了视图，因此你大致了解它们的作用，但本章我将深入探讨细节。

我首先向你展示 MVC 如何使用视图引擎处理`ViewResult`对象，包括演示如何创建自定义视图引擎。我还描述了有效使用内置 Razor 视图引擎的技术，包括使用部分视图和布局部分，这些是有效 MVC 开发的基本主题。表 21-1 将视图置于上下文中。

**表 21-1. 将视图置于上下文中**

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 视图是 MVC 模式的一部分，用于向用户显示内容。在 ASP.NET Core MVC 应用程序中，视图是一个包含 HTML 元素和 C#代码的文件，经过处理以生成响应。 |
| 它们为什么有用？ | 视图允许将数据的呈现与处理请求的逻辑分离。视图还允许在整个应用程序中应用相同的呈现，因为许多控制器可以使用相同的视图。 |
| 如何使用它们？ | 大多数 MVC 应用程序使用 Razor 视图引擎，这使得混合 HTML 和 C#内容变得容易。通过从操作方法返回`ViewResult`对象来选择视图，如第 17 章所述。 |
| 是否有任何陷阱或限制？ | 可能需要一段时间才能习惯使用 Razor 及其 HTML 和 C#的混合。在本章中，我将解释 Razor 的工作原理，这有助于揭开其某些操作的神秘面纱。 |
| 是否有替代方案？ | MVC 有许多第三方视图引擎可用，但它们的用途有限。 |
| 自 MVC 5 以来它们是否发生了变化？ | Razor 仍然是 MVC 中的默认视图引擎，但在幕后，API 发生了一些变化。最重要的变化是视图、部分视图和部分都异步渲染以提高性能。最大的变化是子操作不再受支持，已被视图组件取代（我将在第 22 章中描述）。 |

表 21-2 总结了本章。

**表 21-2. 本章总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建自定义视图引擎 | 实现`IViewEngine`和`IView`接口 | 1–6 |
| 定义要在布局中使用的内容区域 | 使用 Razor 部分 | 7–19 |
| 创建可重用的标记片段 | 使用部分视图 | 20–23 |
| 向视图添加 JSON 内容 | 使用`@Json.Serialze`表达式 | 24–26 |
| 更改 Razor 搜索视图的位置 | 创建视图位置扩展器 | 27–31 |

## 准备示例项目

对于本章的这一部分，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为`Views`的新空项目。我将 MVC 包添加到`project.json`文件的依赖项部分，如清单 21-1 所示。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    }
  },
  "tools": {
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": { "System.GC.Server": true }
  }
}
```

清单 21-1. 将包添加到 `project.json` 文件

清单 21-2 显示了`Startup`类，它配置了 NuGet 包提供的功能。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace Views {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 21-2. `Startup.cs` 文件的内容

我创建了`Controllers`文件夹，添加了一个名为`HomeController.cs`的类文件，并用它来定义清单 21-3 中所示的控制器。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;

namespace Views.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            ViewBag.Message = "Hello, World";
            ViewBag.Time = DateTime.Now.ToString("HH:mm:ss");
            return View("DebugData");
        }

        public ViewResult List() => View();
    }
}
```

清单 21-3. `Controllers` 文件夹中 `HomeController.cs` 文件的内容

### 创建自定义视图引擎

我将深入探讨并创建一个自定义视图引擎。对于大多数项目，你不需要这样做，因为 MVC 包含了 Razor 视图引擎，其语法我在第 5 章中描述过，并且到目前为止我在本书的所有示例中都使用了它（并且很快将继续使用）。

创建自定义视图引擎的价值在于了解其幕后工作原理，并扩展你对 MVC 工作方式的理解，包括了解视图引擎在将`ViewResult`转换为客户端响应时拥有多大的自由度。

视图引擎是实现了`IViewEngine`接口的类，该接口定义在`Microsoft.AspNetCore.Mvc.ViewEngines`命名空间中。以下是`IViewEngine`接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.ViewEngines {
    ViewEngineResult GetView(string executingFilePath, string viewPath,
        bool isMainPage);
```

# 视图引擎

视图引擎的作用是将对视图的请求转换为`ViewEngineResult`对象。当 MVC 需要视图时，它首先调用`GetView`方法，该方法让视图引擎有机会仅通过视图名称来提供视图。

如果`GetView`方法无法提供视图，则会调用`FindView`方法，以便视图引擎有机会使用`ActionContext`对象来搜索视图，该对象提供了有关创建`ViewResult`对象的操作方法的信息。

视图引擎的工作是为 MVC 提供可用于生成响应的`ViewEngineResult`对象。`ViewEngineResult`类不能直接实例化，但提供了用于创建实例的静态方法，如表 21-3 所述。

## 表 21-3. ViewEngineResult 类的静态方法

| 名称 | 描述 |
| --- | --- |
| `Found(name, view)` | 调用此方法向 MVC 提供请求的视图，该视图通过`view`参数设置。视图实现`IView`接口。 |
| `NotFound(name, locations)` | 调用此方法创建一个`ViewEngineResult`对象，告知 MVC 找不到请求的视图。`locations`参数是一个`string`值的枚举，描述了视图引擎查找视图的位置。 |

编写视图引擎时，你选择表 21-3 中描述的方法之一来指示视图请求的结果。`Found`方法创建一个`ViewEngineResult`，表示请求成功，并向 MVC 提供一个待处理的视图。`NotFound`方法创建一个`ViewEngineResult`，表示请求失败，并向 MVC 提供一个视图引擎在查找视图时搜索过的位置列表（这些位置将作为错误消息的一部分显示给开发者）。

视图引擎系统的另一个构建块是`IView`接口，它用于描述视图提供的功能，无论创建它们的视图引擎是什么。以下是`IView`接口：

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Mvc.ViewEngines {
    public interface IView {
        string Path { get; }
        Task RenderAsync(ViewContext context);
    }
}
```

`Path`属性返回视图的路径，这假设视图被定义为磁盘上的文件。MVC 调用`RenderAsync`方法来生成对客户端的响应。上下文数据通过`ViewContext`类的实例提供给视图，该类派生自`ActionContext`。除了从其父类继承的上下文属性（提供对请求、路由数据、控制器等的访问）之外，`ViewContext`类还提供了对渲染响应有用的属性，其中最有用的属性我在表 21-4 中进行了描述。

## 表 21-4. 有用的 ViewContext 属性

| 名称 | 描述 |
| --- | --- |
| `ViewData` | 此属性返回一个`ViewDataDictionary`对象，其中包含控制器提供的视图数据。 |
| `TempData` | 此属性返回一个包含临时数据的字典（如第 17 章所述）。 |
| `Writer` | 此属性返回一个`TextWriter`，应用于写入视图的输出。 |

这些属性中最有趣的是`ViewData`，它返回一个`ViewDataDictionary`对象。`ViewDataDictionary`类定义了许多有用的属性，这些属性允许访问视图模型、视图包和视图模型元数据。我在表 21-5 中描述了其中最有用的属性。

## 表 21-5. 有用的 ViewDataDictionary 属性

| 名称 | 描述 |
| --- | --- |
| `Model` | 此`object`属性返回控制器提供的模型数据。 |
| `ModelMetadata` | 此属性返回一个`ModelMetadata`对象，可用于反射模型数据的类型。 |
| `ModelState` | 此属性返回模型的状态，我将在第 27 章中描述。 |
| `Keys` | 此属性返回一个键值的枚举，可用于访问视图包数据。 |

了解这一切如何运作——`IViewEngine`、`ViewEngineResult`和`IView`如何协同工作——最简单的方法是创建一个视图引擎。我将创建一个简单的视图引擎，它返回一种视图。此视图将渲染一个结果，其中包含有关请求和操作方法生成的视图数据的信息。这种方法让我能够演示视图引擎的运行方式，而无需陷入解析视图模板和重新创建 Razor 提供的其他功能的困境。

### 创建自定义 IView

我将从创建`IView`接口的实现开始。我在示例项目中添加了一个`Infrastructure`文件夹，并创建了一个名为`DebugDataView.cs`的新类文件，如清单 21-4 所示。

```csharp
using System;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewEngines;

namespace Views.Infrastructure {
    public class DebugDataView : IView {
        public string Path => String.Empty;
        public async Task RenderAsync(ViewContext context) {
            context.HttpContext.Response.ContentType = "text/plain";
            StringBuilder sb = new StringBuilder();
            sb.AppendLine("---Routing Data---");
            foreach (var kvp in context.RouteData.Values) {
                sb.AppendLine($"Key: {kvp.Key}, Value: {kvp.Value}");
            }
            sb.AppendLine("---View Data---");
            foreach (var kvp in context.ViewData) {
                sb.AppendLine($"Key: {kvp.Key}, Value: {kvp.Value}");
            }
            await context.Writer.WriteAsync(sb.ToString());
        }
    }
}
```

**清单 21-4. Infrastructure 文件夹中 DebugDataView.cs 文件的内容**

当此视图被渲染时，它会写出路由数据和视图数据的详细信息，这些信息是通过`RenderAsync`方法的`ViewContext`参数获得的。响应是纯文本，因此我使用了上下文对象将响应的`Content-Type`头设置为`text/plain`。如果不这样做，ASP.NET 默认使用`text/html`，这将导致浏览器将数据显示为单个不间断的字符行。

### 创建 IViewEngine 实现

视图引擎的目的是生成一个`ViewEngineResult`对象，该对象包含一个`IView`或一个搜索过合适视图的位置列表。既然我已经有了一个可用的`IView`实现，就可以创建视图引擎了。我在`Infrastructure`文件夹中添加了一个名为`DebugDataViewEngine.cs`的类文件，其内容如清单 21-5 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ViewEngines;

namespace Views.Infrastructure {
    public class DebugDataViewEngine : IViewEngine {
        public ViewEngineResult GetView(string executingFilePath, string viewPath,
            bool isMainPage) {
            return ViewEngineResult.NotFound(viewPath,
                new string[] { "(Debug View Engine - GetView)" });
        }

        public ViewEngineResult FindView(ActionContext context, string viewName,
            bool isMainPage) {
            if (viewName == "DebugData") {
                return ViewEngineResult.Found(viewName, new DebugDataView());
            }
            return ViewEngineResult.NotFound(viewName,
                new string[] { "(Debug View Engine - FindView)" });
        }
    }
}
```

## 注册自定义视图引擎

视图引擎通过在 `Startup` 类中配置 `MvcViewOptions` 对象来注册，如清单 21-6 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;

namespace Views {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
            services.Configure<MvcViewOptions>(options => {
                options.ViewEngines.Insert(0, new DebugDataViewEngine());
            });
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 21-6：在 `Startup.cs` 文件中注册自定义视图引擎

`MvcViewOptions` 类定义了一个 `ViewEngines` 属性，该属性是 `IViewEngine` 对象的集合。Razor 由 `AddMvc` 方法添加到 `ViewEngine` 集合中，我用自己的自定义类补充了默认视图引擎。

当 MVC 从操作方法收到 `ViewResult` 时，它会调用 `MvcViewOptions.ViewEngines` 集合中包含的每个视图引擎的 `FindView` 方法，直到收到一个使用 `Found` 方法创建的 `ViewEngineResult`。

如果两个或多个引擎能够处理对同一视图名称的请求，则引擎添加到 `ViewEngines.Engines` 集合的顺序非常重要。如果你希望你的视图优先，那么它应该插入到视图引擎集合的开头，如清单 21-6 所示。

## 测试视图引擎

当应用程序启动时，浏览器将自动导航到项目的根 URL，该 URL 将映射到 `Home` 控制器中的 `Index` 操作。该方法使用 `View` 方法返回一个指定了 `DebugData` 视图的 `ViewResult`。

MVC 将转向视图引擎集合，并开始调用它们的 `FindView` 方法。由于请求的视图是自定义视图引擎设置要处理的视图，因此它为 MVC 提供了一个视图，该视图产生的结果如图 21-1 所示。

![A338050_6_En_21_Fig1_HTML.jpg](img/A338050_6_En_21_Fig1_HTML.jpg)

图 21-1：使用自定义视图引擎

要查看当没有视图引擎可以提供视图时会发生什么，请请求 `/Home/List` URL。这将创建一个指定名为 `List` 的视图的 `ViewResult`，而 Razor 和自定义视图引擎都无法提供该视图。你将看到如图 21-2 所示的错误。

![A338050_6_En_21_Fig2_HTML.jpg](img/A338050_6_En_21_Fig2_HTML.jpg)

图 21-2：请求无法提供的视图

你可以看到，自定义视图引擎生成的消息会与 Razor 检查过的位置一起，在已搜索 `List` 视图的位置列表中报告。

如果我想确保只使用我的视图引擎，那么我必须对视图引擎集合调用 `Clear` 方法来移除 Razor，如清单 21-7 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;

namespace Views {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
            services.Configure<MvcViewOptions>(options => {
                options.ViewEngines.Clear();
                options.ViewEngines.Insert(0, new DebugDataViewEngine());
            });
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 21-7：在 `Startup.cs` 文件中移除其他视图引擎

如果你启动应用程序并再次导航到 `/Home/List`，则只会使用自定义视图引擎，如图 21-3 所示。

![A338050_6_En_21_Fig3_HTML.jpg](img/A338050_6_En_21_Fig3_HTML.jpg)

图 21-3：在示例应用程序中仅使用自定义视图引擎

## 使用 Razor 引擎

在上一节中，我仅通过实现两个接口就创建了一个自定义视图引擎。诚然，我最终得到的是一个生成丑陋内容的简单东西，但你看到了 MVC 使得添加或替换核心功能变得多么容易。

视图引擎的复杂性来自于视图模板系统，该系统包括代码片段、支持布局和性能优化。在简单的自定义视图引擎中，我没有做任何这些事情——而且也没有太大必要——因为内置的 Razor 引擎提供了所有这些功能以及更多。事实上，几乎所有 MVC 应用程序所需的功能在 Razor 中都是可用的。只有极少数项目需要费心创建自定义视图引擎。

我在第 5 章中向你介绍了 Razor 语法的基础知识，在本节中，我将向你展示如何使用其他功能来创建和呈现 Razor 视图。你还将学习如何自定义 Razor 引擎。

## 准备示例项目

需要对示例项目进行一些更改才能利用 Razor。首先，我更改了 `Home` 控制器的 `Index` 操作，使其选择默认视图并提供一些模型数据，如清单 21-8 所示。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;

namespace Views.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() =>
```

# 揭秘 Razor 视图

稍微了解 Razor 的工作原理，有助于将大量功能置于上下文中理解，并揭开 CSHTML 文件处理过程的神秘面纱。

那么，Razor 是如何将 HTML 元素和 C# 语句混合在一起，并为 HTTP 响应生成内容的呢？答案既简单又巧妙，它建立在你在前几章已经学过的 MVC 功能之上。Razor 将 CSHTML 文件转换为 C# 类，编译它们，然后在每次需要视图生成结果时创建新的实例。

## 准备工作

首先，我们需要为 `Index` 操作方法提供一个视图。为此，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的视图文件，其内容如清单 21-9 所示。

```cshtml
@model string[]

@{ Layout = null; }

Razor

This is a list of fruit names:

@foreach (string name in Model) {

@name

}
```

**清单 21-9：`Views/Home` 文件夹中 `Index.cshtml` 文件的内容**

该视图依赖于 Bootstrap CSS 库。为了将 Bootstrap 添加到示例项目中，我使用了 Bower 配置文件模板，在项目的根文件夹中创建了 `bower.json` 文件，并添加了清单 21-10 所示的内容。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "3.3.6"
}
}
```

**清单 21-10：`bower.json` 文件的内容**

我在 `Views` 文件夹中创建了一个名为 `_ViewImports.cshtml` 的视图导入文件，其中包含清单 21-11 所示的表达式，以启用内置的标签助手。

```cshtml
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 21-11：`Views` 文件夹中 `_ViewImports.cshtml` 文件的内容**

最后的准备步骤是在 `Startup` 类中重置视图引擎，以移除自定义引擎，并删除禁用 Razor 的 `Clear` 方法调用，如清单 21-12 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;

namespace Views {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
            //services.Configure(options => {
            //    options.ViewEngines.Clear();
            //    options.ViewEngines.Insert(0, new DebugDataViewEngine());
            //});
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 21-12：在 `Startup.cs` 文件中重置视图引擎**

如果运行该项目，你将看到如图 21-4 所示的结果。

![A338050_6_En_21_Fig4_HTML.jpg](img/A338050_6_En_21_Fig4_HTML.jpg)

**图 21-4：运行示例应用程序**

## Razor 的工作原理

以下是 Razor 为清单 21-12 中所示的 `Index.cshtml` 视图创建的 C# 类：

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Razor;
using Microsoft.AspNetCore.Mvc.Razor.Internal;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace Asp {
    public class ASPV_Views_Home_Index_cshtml : RazorPage {
        public IUrlHelper Url { get; private set; }
        public IViewComponentHelper Component { get; private set; }
        public IJsonHelper Json { get; private set; }
        public IHtmlHelper Html { get; private set; }

        public override async Task ExecuteAsync() {
            Layout = null;
            WriteLiteral(@"
Razor

This is a list of fruit names:");
            foreach (string name in Model) {
                WriteLiteral("");
                Write(name);
                WriteLiteral("");
            }
            WriteLiteral("");
        }
    }
}
```

我已经整理了类中的代码，使其更易于阅读，并移除了 Razor 在生成类时为检测而添加的一些 C# 语句。我将在接下来的章节中分解这个类，并解释编译后的视图是如何工作的。

> **注意**
> 过去很容易查看早期版本 Razor 创建的类，因为每个视图都会在磁盘上生成一个 C# 文件，然后编译以供应用程序使用。检查类只需找到正确的文件即可。当前版本的 Razor 依赖于 C# 编译器的进步，允许在内存中生成和编译代码，这提高了性能，但也使得查看具体过程变得更加困难。为了得到前面展示的类，我不得不重新利用 ASP.NET Core MVC 源代码中包含的一些单元测试，这些测试为我提供了 Razor 定位和处理视图文件所依赖的类的模拟实现。在日常开发中你不需要这样做，但这个过程能揭示很多关于视图工作原理的信息。

### 理解类名

最好从 Razor 创建的类名开始：

```csharp
...
public class ASPV_Views_Home_Index_cshtml : RazorPage {
...
```

Razor 需要某种方式将 CSHTML 文件的名称和路径转换为其在解析文件时创建的类，它通过将信息编码到类名中来实现这一点。Razor 在类名前加上 `ASPV`，然后是项目名称、控制器名称，最后是视图文件名；这种组合使得当 MVC 通过本章前面描述的 `IViewEngine` 请求视图时，可以轻松检查类是否可用。

### 理解基类

Razor 的许多核心功能（例如能够将视图模型引用为 `@Model`）之所以成为可能，是因为生成的类所继承的基类：

```csharp
...
public class ASPV_Views_Home_Index_cshtml : RazorPage {
...
```

视图类继承自 `RazorPage` 类，如果使用了 `@model` 指令指定模型类型，则继承自 `RazorPage<T>` 类。`RazorPage` 类提供了可在 CSHTML 文件中使用的方法和属性，以访问 MVC 功能，其中最常用的在表 21-6 中进行了描述。

**表 21-6.** 视图开发中常用的 `RazorPage<T>` 属性

| 名称 | 描述 |
| --- | --- |
| `Model` | 此属性返回由操作方法提供的模型数据。 |
| `ViewData` | 此属性返回一个 `ViewDataDictionary` 对象，该对象提供对其他视图数据功能的访问。 |
| `ViewContext` | 此属性返回一个 `ViewContext` 对象，该对象在表 21-4 中进行了描述。 |
| `Layout` | 此属性用于指定布局，如第 5 章所述，并在本章的“使用布局节”部分中重新讨论。 |
| `ViewBag` | 此属性提供对视图包对象的访问，如第 17 章所述。 |
| `TempData` | 此属性提供对临时数据的访问，如第 17 章所述。 |
| `Context` | 此属性返回一个 `HttpContext` 对象，该对象描述当前请求和正在准备的响应。 |
| `User` | 此属性返回与此请求关联的用户配置文件。有关用户身份验证和授权的详细信息，请参见第 28 章。 |
| `RenderSection()` | 此方法用于将视图中的内容节插入到布局中，如本章的“使用布局节”部分所述。 |
| `RenderBody()` | 此方法将视图中未包含在节中的所有内容插入到布局中。有关详细信息，请参见“使用布局节”。 |
| `IsSectionDefined()` | 此方法用于确定视图是否定义了节。 |

Razor 还提供了一些可在视图中用于生成内容的辅助属性，如表 21-7 所述。

**表 21-7.** Razor 辅助属性

| 名称 | 描述 |
| --- | --- |
| `HtmlEncoder` | 此属性返回一个 `HtmlEncoder` 对象，可用于在视图中安全地编码 HTML 内容。 |
| `Component` | 此属性返回一个视图组件帮助器，如第 22 章所述。 |
| `Json` | 此属性返回一个 JSON 帮助器，如“向视图添加 JSON 内容”部分所述。 |
| `Url` | 此属性返回一个 URL 帮助器，可用于使用路由配置生成 URL，如第 16 章所述。 |
| `Html` | 此属性返回一个 HTML 帮助器，可用于生成动态内容。此功能在很大程度上已被标签帮助器取代，但仍用于部分视图，如本章“使用部分视图”部分所述。 |

表 21-6 和表 21-7 中描述的属性是你在日常 MVC 开发中用于访问模型数据、配置视图和执行其他重要任务的属性。这些属性消除了使用 Razor 的神秘感，并将其牢固地置于广为人知的 C# 世界中。例如，当你使用 `@Model` 指令访问视图模型对象或使用 `@TempData` 检索临时数据值时，你引用的正是 `RazorPage` 类定义的属性。

## 理解视图渲染

除了为开发者提供属性和方法之外，`RazorPage` 类还负责通过其 `ExecuteAsync` 方法生成响应内容。此方法展示了 Razor 如何将 `Index.cshtml` 文件处理为一组 C# 语句：

```csharp
...

public override async Task ExecuteAsync() {

    Layout = null;

    WriteLiteral(@"

    Razor

    This is a list of fruit names:");

    foreach (string name in Model) {

        WriteLiteral("");

        Write(name);

        WriteLiteral("");

    }

    WriteLiteral("");

}

...
```

来自 `Model` 属性的数据值通过 `Write` 方法发送给客户端，该方法会转义字符串，使其不会被浏览器解释为 HTML 元素。这一点很重要，因为它可以防止恶意数据值向应用程序的输出中添加内容。`WriteLiteral` 方法不会转义字符串，用于 `Index.cshtml` 文件中的静态内容，浏览器当然应该将这些内容解释为 HTML 元素。结果是，CSHTML 文件的静态和动态内容都包含在一个常规的 C# 类中，并通过一个简单的方法调用来发出。

## 向 Razor 视图添加动态内容

视图的全部目的是允许你将领域模型的部分内容渲染给用户。为此，你需要能够向视图添加动态内容。动态内容在运行时生成，并且对于每个请求可能不同。这与静态内容（如 HTML）相反，静态内容是在编写应用程序时创建的，并且对于每个请求都是相同的。你可以通过表 21-8 中描述的不同方式向视图添加动态内容。

**表 21-8. 向视图添加动态内容**

| 技术 | 使用时机 |
| :--- | :--- |
| 内联代码 | 用于小型、自包含的视图逻辑片段，例如 `if` 和 `foreach` 语句。这是在视图中创建动态内容的基本工具，其他一些方法都构建在此之上。我在第 5 章介绍了此技术，并且在之后的章节中你已经看到了无数示例。 |
| 标签帮助器 | 用于在 HTML 元素上生成属性。我在第 23–25 章中描述了标签帮助器。 |
| 节 | 用于创建将插入到布局中特定位置的内容节，如本节后面所述。 |
| 部分视图 | 用于在视图之间共享视图标记的子部分。部分视图可以包含内联代码、HTML 帮助器方法以及对其他部分视图的引用。部分视图不调用操作方法，因此不能用于执行业务逻辑。部分视图将在本节后面描述。 |
| 视图组件 | 用于创建需要包含业务逻辑的可重用 UI 控件或小部件。我在第 22 章中描述了视图组件。 |

### 使用布局节

Razor 视图引擎支持节的概念，它允许你在布局内提供内容区域。Razor 节可以更好地控制视图的哪些部分插入到布局中以及它们放置的位置。为了演示节的功能，我编辑了 `/Views/Home/Index.cshtml` 文件，如清单 21-13 所示。

```html
@model string[]

@{ Layout = "_Layout"; }

@section Header {

@foreach (string str in new [] {"Home", "List", "Edit"}) {

@str

}

}

This is a list of fruit names:

@foreach (string name in Model) {

@name

}

@section Footer {

This is the footer

}
```

**清单 21-13. 在 Index.cshtml 文件中定义节**

我从视图中移除了一些 HTML 元素，并设置了 `Layout` 属性，以指定应使用名为 `_Layout.cshtml` 的布局文件来渲染内容。

我还向视图添加了一些节。节是使用 Razor `@section` 表达式定义的，后跟节的名称。我创建了名为 `Header` 和 `Footer` 的节。节的内容包含 HTML 标记和 Razor 表达式的常规混合，就像你在其他示例中在节外看到的那样。

节在视图中定义，但在布局中使用 `@RenderSection` 表达式应用。为了演示其工作原理，我创建了 `Views/Shared` 文件夹，并添加了一个名为 `_Layout.cshtml` 的布局文件，其内容如清单 21-14 所示。

```html
@ViewBag.Title

@RenderSection("Header")

This is part of the layout

@RenderBody()

This is part of the layout

@RenderSection("Footer")

This is part of the layout
```

# 使用 Razor 区域定义视图

**清单 21-14. Views/Shared 文件夹中 `_Layout.cshtml` 文件的内容**

当 Razor 解析布局时，`RenderSection` 帮助器方法会被视图中具有指定名称的节的内容替换。视图中未包含在节内的部分会使用 `RenderBody` 帮助器插入到布局中。

你可以通过启动应用程序来查看节的效果，如图 21-5 所示。我使用了一些 Bootstrap 样式来帮助清晰地显示输出的哪些部分来自视图，哪些部分来自布局。这个结果并不美观，但它清晰地演示了如何将视图中的内容区域放置到布局中的特定位置。

![A338050_6_En_21_Fig5_HTML.jpg](img/A338050_6_En_21_Fig5_HTML.jpg)

**图 21-5. 在视图中使用节将内容定位到布局中**

> **注意**
>
> 视图只能定义布局中引用的节。如果你尝试在视图中定义布局中没有对应 `@RenderSection` 表达式的节，MVC 将抛出异常。

将节与视图的其余部分混合在一起是不常见的。惯例是在视图的开头或结尾定义节，以便更容易看出哪些内容区域将被视为节，哪些将被 `RenderBody` 帮助器捕获。另一种方法是完全根据节来定义视图，包括一个用于正文的节，如清单 21-15 所示。

```html
@model string[]

@{ Layout = "_Layout"; }

@section Header {

@foreach (string str in new [] {"Home", "List", "Edit"}) {

@str

}

}

@section Body {

This is a list of fruit names:

@foreach (string name in Model) {

@name

}

}

@section Footer {

This is the footer

}
```

清单 21-15 展示了如何在 `Index.cshtml` 文件中使用 Razor 区域来定义视图。

```html
@ViewBag.Title

@RenderSection("Header")

This is part of the layout

@RenderSection("Body")

This is part of the layout

@RenderSection("Footer")

This is part of the layout
```

我发现这种方法能让视图更清晰，并减少 `RenderBody` 捕获无关内容的可能性。要使用这种方法，我需要将对 `RenderBody` 辅助方法的调用替换为 `RenderSection("Body")`，如清单 21-16 所示。

## 将主体渲染为区域

清单 21-16 展示了 `_Layout.cshtml` 文件将主体渲染为一个区域。

```html
@ViewBag.Title

@RenderSection("Header")

This is part of the layout

@RenderSection("Body")

This is part of the layout

@RenderSection("Footer")

This is part of the layout
```

## 检测区域

你可以从布局中检查视图是否定义了特定区域。这是一种为区域提供默认内容的有用方式，适用于视图不需要或不想提供特定内容的情况。我修改了 `_Layout.cshtml` 文件，以检查是否定义了 `Footer` 区域，如清单 21-17 所示。

```html
@ViewBag.Title

@RenderSection("Header")

This is part of the layout

@RenderSection("Body")

This is part of the layout

@if (IsSectionDefined("Footer")) {

@RenderSection("Footer")

} else {

This is the default footer

}

This is part of the layout
```

`IsSectionDefined` 辅助方法接受你想要检查的区域名称，如果正在渲染的视图定义了该区域，则返回 `true`。在示例中，我使用这个辅助方法来判断当视图未定义 `Footer` 区域时，是否应渲染一些默认内容。

## 渲染可选区域

默认情况下，视图必须包含布局中所有存在 `RenderSection` 调用的区域。如果缺少区域，MVC 会向用户报告异常。为了演示，我在 `_Layout.cshtml` 文件中为名为 `scripts` 的区域添加了一个新的 `RenderSection` 调用，如清单 21-18 所示。

```html
@ViewBag.Title

@RenderSection("Header")

This is part of the layout

@RenderSection("Body")

This is part of the layout

@if (IsSectionDefined("Footer")) {

@RenderSection("Footer")

} else {

This is the default footer

}

@RenderSection("scripts")

This is part of the layout
```

当你启动应用程序，Razor 引擎尝试渲染布局和视图时，你会看到图 21-6 所示的错误。

![A338050_6_En_21_Fig6_HTML.jpg](img/A338050_6_En_21_Fig6_HTML.jpg)

**图 21-6.** 缺少区域时显示的错误

你可以使用 `IsSectionDefined` 方法来避免对视图未定义的区域进行 `RenderSection` 调用，但更优雅的方法是使用可选区域，即向 `RenderSection` 方法传递一个额外的 `false` 参数，如清单 21-19 所示。

```html
...

@RenderSection("scripts", false)

...
```

这会创建一个可选区域，如果视图定义了该区域，其内容将被插入到结果中；否则不会抛出异常。

# 使用分部视图

你经常需要在应用程序的不同位置使用相同的 Razor 标签和 HTML 标记片段。与其重复内容，不如使用分部视图，它们是独立的视图文件，包含可被其他视图包含的标签和标记片段。在本节中，我将展示如何创建和使用分部视图，解释它们的工作原理，并演示向分部视图传递视图数据的可用技术。

## 创建分部视图

分部视图只是普通的 CSHTML 文件，是它们的使用方式使其区别于常规的 Razor 视图。Visual Studio 提供了一些工具支持来创建预填充的分部视图，但创建分部视图最简单的方法是使用 MVC 视图页面项模板创建一个常规视图。为了演示，我在 `Views/Home` 文件夹中添加了一个名为 `MyPartial.cshtml` 的文件，并添加了清单 21-20 所示的内容。

```html
This is the message from the partial view.

This is a link to the Index action
```

我想演示可以在分部视图中混合静态和动态内容，因此我定义了一条简单的消息，并添加了一个使用标签辅助方法的锚点元素。

## 应用分部视图

分部视图通过从另一个视图中调用 `@Html.Partial` 表达式来使用。为了演示，我在 `Views/Home` 文件夹中创建了一个名为 `List.cshtml` 的新文件，并添加了清单 21-21 所示的内容。

```html
@{ Layout = null; }

Razor

This is the List View

@Html.Partial("MyPartial")
```

`Partial` 方法是一个扩展方法，应用于添加到 Razor 从视图文件生成的类中的 `Html` 属性。这是一个 HTML 辅助方法的例子，在早期版本的 MVC 中，它曾是视图中生成动态内容的方式，但如今已基本被标签辅助方法取代。传递给 `Partial` 方法的参数是分部视图的名称，其内容会被插入到发送给客户端的输出中。

> **提示：** Razor 查找分部视图的方式与查找常规视图相同（在 `Views/<controller>` 和 `Views/Shared` 文件夹中）。这意味着你可以创建特定于控制器的分部视图专用版本，并覆盖 `Shared` 文件夹中同名的分部视图。

你可以通过启动应用程序并导航到 `/Home/List` URL 来查看使用分部视图的效果，如图 21-7 所示。

![A338050_6_En_21_Fig7_HTML.jpg](img/A338050_6_En_21_Fig7_HTML.jpg)

**图 21-7.** 使用分部视图

## 使用强类型分部视图

你可以创建强类型分部视图，并为它们提供视图模型对象，以便在渲染分部视图时使用。为了演示此功能，我在 `Views/Home` 文件夹中创建了一个名为 `MyStronglyTypedPartial.cshtml` 的新视图文件，并添加了清单 21-22 所示的内容。

```
@model IEnumerable<string>

This is the message from the partial view.

@foreach (string str in Model) {

@str

}
```

视图模型类型使用标准的 `@model` 表达式定义，我使用 `@foreach` 循环将视图模型对象的内容显示为 HTML 列表中的项。为了演示此分部视图的使用，我更新了 `/Views/Common/List.cshtml` 文件，如清单 21-23 所示。

```
@{ Layout = null; }

Razor

This is the List View

@Html.Partial("MyStronglyTypedPartial",

new string[] { "Apple", "Orange", "Pear" })
```

与上一个示例的不同之处在于，我向 `Partial` 辅助方法传递了一个额外的参数来提供视图模型。你可以通过启动应用程序并导航到 `/Home/List` URL 来查看强类型分部视图的使用情况，如图 21-8 所示。

![A338050_6_En_21_Fig8_HTML.jpg](img/A338050_6_En_21_Fig8_HTML.jpg)

**图 21-8.** 使用强类型分部视图

## 向视图添加 JSON 内容

### 视图中的 JSON

JSON 常被包含在视图中，为客户端 JavaScript 代码提供可用于动态生成内容的数据。为准备此示例，我通过编辑 `bower.json` 文件将 jQuery 包添加到应用程序中，如清单 21-24 所示。这将使浏览器在接收作为 HTML 文档一部分的 JSON 数据时，能够轻松处理这些数据。

```
{

"name": "asp.net",

"private": true,

"dependencies": {

"bootstrap": "3.3.6",

"jquery": "2.2.4"

}

}
```

清单 21-24. 在 `bower.json` 文件中添加 jQuery

清单 21-25 展示了向 `List.cshtml` 视图添加的内容，该视图使用 Razor 将 JSON 数据包含在发送给浏览器的响应中。

```
@{ Layout = null; }

Razor

@Json.Serialize(new string[] { "Apple", "Orange", "Pear" })

This is the List View
```

清单 21-25. 在 `List.cshtml` 文件中处理 JSON 数据

`@Json.Serialize` 表达式接受一个对象并将其序列化为 JSON 格式。在清单中，我向视图添加了一个包含 JSON 数据的 `script` 元素。当视图被渲染并发送到浏览器时，它会包含一个如下所示的元素：

```
...

["Apple","Orange","Pear"]

...
```

为了利用 JSON 数据，清单 21-26 展示了添加 jQuery 库和一些内联 JavaScript 代码，这些代码使用 jQuery 解析 JSON 数据并动态创建一些 HTML 元素。

```
@{ Layout = null; }

Razor

@Json.Serialize(new string[] { "Apple", "Orange", "Pear" })

$(document).ready(function () {

var list = $("#list")

JSON.parse($("#jsonData").text()).forEach(function (val) {

console.log("Val: " + val);

list.append($("").text(val));

});

});

This is the List View
```

清单 21-26. 在 `List.cshtml` 文件中使用 JSON 数据

如果你运行示例应用程序并请求 `/Home/List` URL，你将看到如图 21-9 所示的内容。这并不是 JSON 数据最激动人心的用法，但它确实演示了如何将 JSON 数据包含在视图中。

![A338050_6_En_21_Fig9_HTML.jpg](img/A338050_6_En_21_Fig9_HTML.jpg)

图 21-9. 在视图中使用 JSON 数据

## 配置 Razor

Razor 可以使用 `RazorViewEngineOptions` 类进行配置，该类定义在 `Microsoft.AspNetCore.Mvc.Razor` 命名空间中。此类定义了两个配置属性，如表 21-9 所述。

**表 21-9.** `RazorViewEngineOptions` 属性

| 名称 | 描述 |
| --- | --- |
| `FileProvider` | 此属性用于设置向 Razor 提供文件和目录内容的对象。该功能由 `Microsoft.AspNetCore.FileProviders.IFileProvider` 接口定义，默认实现是 `PhysicalFileProvider`，它从磁盘读取文件。 |
| `ViewLocationExpanders` | 此属性用于配置视图扩展器，这些扩展器用于改变 Razor 定位视图的方式。 |

**提示**

如果你真的想深入研究，可以通过创建实现 `Microsoft.AspNetCore.Mvc.Razor` 命名空间中接口的类，并在 `Startup` 类中将其注册到服务提供程序，来替换内部的 Razor 组件。这是大多数开发者永远不需要做的事情，也不应轻易尝试。从 [`http://github.com/aspnet`](http://github.com/aspnet) 下载 Razor 源代码即可开始。

`FileProvider` 属性并不是许多应用程序需要更改的属性，因为从磁盘读取视图文件正是大多数项目所需要的，并且 Razor 仅使用提供程序来加载视图，以便在应用程序首次运行时编译它们。然而，`ViewLocationExpanders` 属性更有用，因为它允许应用程序对 Razor 定位视图的方式应用自定义逻辑。

### 理解视图位置扩展器

Razor 使用视图位置扩展器来构建应搜索视图的位置列表。视图位置扩展器实现了 `IViewLocationExpander` 接口，该接口定义如下：

```
using System.Collections.Generic;

namespace Microsoft.AspNetCore.Mvc.Razor {

public interface IViewLocationExpander {

void PopulateValues(ViewLocationExpanderContext context);

IEnumerable ExpandViewLocations(ViewLocationExpanderContext context,

IEnumerable viewLocations);

}

}
```

在接下来的章节中，我将解释视图位置扩展器的工作原理，并创建 `IViewLocationExpander` 接口的自定义实现。为了准备创建视图位置扩展器，在清单 21-27 中，我更改了 `Home` 控制器的 `Index` 操作方法，使其请求一个不存在的视图。由此产生的错误消息将显示 Razor 搜索视图的位置以及视图位置扩展器对它们的影响。

```
using System;

using Microsoft.AspNetCore.Mvc;
```

# ASP.NET Core 视图位置扩展器

namespace `Views.Controllers` {

public class `HomeController` : `Controller` {

public `ViewResult` Index() =>

View("MyView", new string[] { "Apple", "Orange", "Pear" });

public `ViewResult` List() => View();

}

}

清单 21-27. 在 `HomeController.cs` 文件中请求不存在的视图

如果你启动应用程序并请求默认 URL，你将在错误消息中看到默认的视图搜索位置，如下所示：

```
/Views/Home/MyView.cshtml
/Views/Shared/MyView.cshtml
```

## 创建简单的视图位置扩展器

最简单的视图位置扩展器只是更改 Razor 查找所有视图的位置集合。这是通过实现 `ExpandViewLocations` 方法并返回你想要支持的位置列表来完成的。为了演示，我在 `Infrastructure` 文件夹中添加了一个类文件 `SimpleExpander.cs`，并创建了清单 21-28 中所示的类。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.Razor;

namespace Views.Infrastructure {
    public class SimpleExpander : IViewLocationExpander {
        public void PopulateValues(ViewLocationExpanderContext context) {
            // 不做任何事 - 不需要
        }

        public IEnumerable<string> ExpandViewLocations(
            ViewLocationExpanderContext context,
            IEnumerable<string> viewLocations) {
            foreach (string location in viewLocations) {
                yield return location.Replace("Shared", "Common");
            }
            yield return "/Views/Legacy/{1}/{0}/View.cshtml";
        }
    }
}
```

清单 21-28. `Infrastructure` 文件夹中 `SimpleExpander.cs` 文件的内容

当 Razor 需要搜索位置列表时，它会调用 `ExpandViewLocations` 方法，并将默认位置作为字符串序列通过 `viewLocations` 参数提供。位置以模板形式表示，其中包含操作名称和控制器的占位符。以下是在不使用路由区域的应用程序中默认使用的位置模板：

```
"/Views/{1}/{0}.cshtml"
"/Views/Shared/{0}.cshtml"
```

占位符 `{0}` 用于引用操作方法的名称，`{1}` 是控制器名称的占位符。视图位置扩展器的工作是返回应搜索的位置集合，在清单中，我使用 `string.Replace` 方法将默认位置中的 `Shared` 更改为 `Common`，并添加了我自己的遵循不同文件和文件夹结构的位置。

## 应用视图位置扩展器

在清单 21-29 中，我通过在 `Startup` 类中配置 Razor 来设置我的视图位置扩展器。`ViewLocationExpanders` 属性返回一个 `List<IViewLocationExpander>` 对象，我对其调用了 `Add` 方法。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;
using Microsoft.AspNetCore.Mvc.Razor;

namespace Views {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
            services.Configure<RazorViewEngineOptions>(options => {
                options.ViewLocationExpanders.Add(new SimpleExpander());
            });
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 21-29. 在 `Startup.cs` 文件中配置 Razor

如果运行该示例，错误消息将显示自定义视图位置扩展器提供给 Razor 的位置集合。

```
/Views/Home/MyView.cshtml
/Views/Common/MyView.cshtml
/Views/Legacy/Home/MyView/View.cshtml
```

## 为特定请求选择视图

视图位置扩展器可以轻松更改所有请求的搜索位置，也可以更改单个请求的搜索位置。在前面的示例中，我只实现了 `ExpandViewLocations` 方法，但真正的强大之处在于 `PopulateValues` 方法，它是 `IViewLocationExpander` 接口中的另一个方法。

每当 Razor 需要一个视图时，它都会调用其视图位置扩展器的 `PopulateValues` 方法，并提供一个 `ViewLocationExpanderContext` 对象作为上下文数据。`ViewLocationExpanderContext` 类定义了表 21-10 中所示的属性。

**表 21-10.** `ViewLocationExpanderContext` 属性

| 名称 | 描述 |
| --- | --- |
| `ActionContext` | 此属性返回一个 `ActionContext` 对象，该对象描述了请求视图的操作方法，并包含有关请求和响应的详细信息。 |
| `ViewName` | 此属性返回操作方法所请求的视图名称。 |
| `ControllerName` | 此属性返回包含该操作方法的控制器名称。 |
| `AreaName` | 此属性返回包含该控制器的区域名称（如果已定义区域）。 |
| `IsMainPage` | 如果 Razor 正在查找分部视图，此属性返回 `false`；否则返回 `true`。 |
| `Values` | 此属性返回一个 `IDictionary<string, string>`，视图位置扩展器会向其中添加唯一标识请求类别的键/值对，具体说明见下文。 |

`PopulateValues` 方法的目的是通过向上下文对象的 `Values` 属性返回的字典中添加键/值对来对请求进行分类。Razor 不关心请求如何分类，填充字典的方法完全由视图位置扩展器决定。通过一个示例最容易解释这一点，因此我在 `Infrastructure` 文件夹中添加了一个名为 `ColorExpander.cs` 的类文件，并用它来定义清单 21-30 中所示的类。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.Razor;

namespace Views.Infrastructure {
    public class ColorExpander : IViewLocationExpander {
        private static Dictionary<string, string> Colors
            = new Dictionary<string, string> {
                ["red"] = "Red", ["green"] = "Green", ["blue"] = "Blue"
            };

        public void PopulateValues(ViewLocationExpanderContext context) {
            var routeValues = context.ActionContext.RouteData.Values;
            string color;
            if (routeValues.ContainsKey("id")
                && Colors.TryGetValue(routeValues["id"] as string, out color)
                && !string.IsNullOrEmpty(color)) {
                context.Values["color"] = color;
            }
        }
    }
}
```

# ASP.NET Core MVC 中的视图组件

本章我将介绍视图组件，这是 ASP.NET Core MVC 中的新增功能，取代了之前版本中的子操作功能。视图组件是提供类似操作逻辑以支持分部视图的类，这意味着可以将复杂内容嵌入到视图中，同时使支持它的 C# 代码易于维护和进行单元测试。表 22-1 展示了视图组件的背景。

**表 22-1.** 视图组件背景

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 视图组件是提供应用程序逻辑以支持分部视图，或将 HTML 或 JSON 数据的小片段注入父视图的类。 |
| 它们为什么有用？ | 没有视图组件，就很难创建易于维护和进行单元测试的嵌入式功能，例如购物篮或登录面板。 |
| 如何使用它们？ | 视图组件通常派生自 `ViewComponent` 类，并在父视图中使用 `@await Component.InvokeAsync` 表达式进行调用。 |
| 是否有任何陷阱或限制？ | 没有，视图组件是一个简单且可预测的功能。主要的陷阱是不使用它们，而试图在难以测试和维护的视图中包含应用程序逻辑。 |
| 是否有替代方案？ | 你可以将数据访问和处理逻辑直接放在分部视图中，但结果难以处理且难以有效测试。 |
| 自 MVC 5 以来它们有变化吗？ | 视图组件是 ASP.NET Core MVC 中的新功能，取代了之前版本中的子操作功能。 |

表 22-2 总结了本章内容。

**表 22-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 为分部视图提供其自身的逻辑和数据 | 使用视图组件 | 1–13 |
| 调用视图组件 | 在视图中使用 `@await Component.InvokeAsync` 表达式 | |
| 简化对上下文数据和结果的访问 | 从 `ViewComponent` 类派生 | 15, 16 |
| 选择分部视图 | 使用 `View` 方法创建并返回一个 `ViewViewComponentResult` 对象 | 17–19 |
| 创建 HTML 片段 | 返回 `Content` 方法以创建 `ContentViewComponentResult`，或者如果你不希望片段被编码，则显式创建一个 `HtmlContentViewComponentResult`。 | 20, 21 |
| 使用请求的详细信息生成结果 | 使用视图组件上下文数据 | |
| 在调用视图组件时提供上下文数据 | 为 `InvokeAsync` 方法提供参数 | 23–25 |
| 创建异步视图组件 | 实现 `InvokeAsync` 方法并返回一个生成所需结果的 `Task` | 26–29 |
| 创建混合控制器/视图组件 | 将 `ViewComponent` 属性应用于控制器类 | 30–33 |

## 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序 (.NET Core) 模板创建了一个名为 `UsingViewComponents` 的新空项目。我将所需的 NuGet 包添加到了 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 22-1 所示。我移除了本章不需要的部分。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    }
  },
  "tools": {
```

`PopulateValues` 方法使用 `ActionContext` 获取路由数据，并查找 `id` URL 段的值。如果存在 `id` 段且其值为 `red`、`green` 或 `blue`，则视图位置扩展器会向 `Values` 字典添加一个 `color` 属性。这就是分类过程：`id` 段匹配某种颜色的请求会被归类，其 `color` 键的值源自该段的值。

接下来，Razor 调用 `ExpandViewLocations` 方法，并提供与 `PopulateValues` 方法相同的上下文对象。这使得视图位置扩展器能够查看先前执行的分类，并生成 Razor 应查找视图的位置集合。在示例中，我使用 `string.Replace` 方法将 `{0}` 占位符替换为颜色名称。

**提示** Razor 会为每个视图请求调用 `PopulateValues` 方法，但会缓存 `ExpandViewLocations` 方法返回的搜索位置集合。这意味着，对于后续请求，如果 `PopulateValues` 方法生成相同的分类键和值集合，则无需调用 `ExpandViewLocations` 方法。

在清单 21-31 中，我配置了 Razor 以使用 `ColorExpander` 类。

```csharp
...

public void ConfigureServices(IServiceCollection services) {

    services.AddMvc();

    services.Configure<RazorViewEngineOptions>(options => {

        options.ViewLocationExpanders.Add(new SimpleExpander());

        options.ViewLocationExpanders.Add(new ColorExpander());

    });

}

...
```

`清单 21-31.` 在 `Startup.cs` 文件中添加视图位置扩展器

您可以通过启动应用程序并请求 `/Home/Index/red` URL 来查看新视图位置扩展器的效果，这将导致 Razor 在以下位置进行搜索：

```
/Views/Home/Red.cshtml
/Views/Common/Red.cshtml
/Views/Legacy/Home/Red/View.cshtml
```

类似地，请求 `/Home/Index/green` URL 将导致 Razor 在以下位置进行搜索：

```
/Views/Home/Green.cshtml
/Views/Common/Green.cshtml
/Views/Legacy/Home/Green/View.cshtml
```

视图位置扩展器的注册顺序很重要，因为一个扩展器的 `ExpandViewLocations` 方法生成的位置集合将用作列表中下一个扩展器的 `viewLocations` 参数。您可以在前面显示的位置中看到这一点，其中 `Views/Common` 和 `Views/Legacy` 位置由 `SimpleExpander` 类生成，该类在 `Startup` 类中出现在 `ColorExpander` 之前。

`清单 21-30.` `Infrastructure` 文件夹中 `ColorExpander.cs` 文件的内容

```csharp
public IEnumerable<string> ExpandViewLocations(
    ViewLocationExpanderContext context,
    IEnumerable<string> viewLocations) {

    string color;
    context.Values.TryGetValue("color", out color);

    foreach (string location in viewLocations) {
        if (!string.IsNullOrEmpty(color)) {
            yield return location.Replace("{0}", color);
        } else {
            yield return location;
        }
    }
}
```

# 总结

在本章中，我演示了如何创建自定义视图引擎，并通过将 CSHTML 文件转换为 C# 类来解释 Razor 的工作原理。我向您展示了如何使用布局节和分部视图，并演示了如何更改 Razor 用于定位视图文件的位置。在下一章中，我将介绍视图组件，这些组件用于提供逻辑以支持分部视图。

# ASP.NET Core 视图组件示例

## 项目配置

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0"
    },
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": { "System.GC.Server": true }
  }
}
```

**清单 22-1.** 在 `project.json` 文件中添加包

## 创建模型和仓库

我需要两个不同的数据源来演示视图组件如何工作。应用程序的一部分将操作一组产品描述；为此，我创建了 `Models` 文件夹并添加了一个名为 `Product.cs` 的文件，我用它来定义清单 22-2 中所示的类。

```csharp
namespace UsingViewComponents.Models {
    public class Product {
        public string Name { get; set; }
        public decimal Price { get; set; }
    }
}
```

**清单 22-2.** `Models` 文件夹中 `Product.cs` 文件的内容

为了为 `Product` 对象创建一个仓库，我向 `Models` 文件夹添加了一个名为 `ProductRepository.cs` 的文件，并定义了清单 22-3 中所示的接口和实现类。

```csharp
using System.Collections.Generic;
namespace UsingViewComponents.Models {
    public interface IProductRepository {
        IEnumerable<Product> Products { get; }
        void AddProduct(Product newProduct);
    }
    public class MemoryProductRepository : IProductRepository {
        private List<Product> products = new List<Product> {
            new Product { Name = "Kayak", Price = 275M },
            new Product { Name = "Lifejacket", Price = 48.95M },
            new Product { Name = "Soccer ball", Price = 19.50M }
        };
        public IEnumerable<Product> Products => products;
        public void AddProduct(Product newProduct) {
            products.Add(newProduct);
        }
    }
}
```

**清单 22-3.** `Models` 文件夹中 `ProductRepository.cs` 文件的内容

`IProductRepository` 接口定义了一组有限的仓库功能，`MemoryProductRepository` 类使用内存中的 `List` 实现了该接口。

应用程序的另一部分将操作城市描述。为此，我向 `Models` 文件夹添加了一个名为 `City.cs` 的类文件，并用它来定义清单 22-4 中所示的类。

```csharp
namespace UsingViewComponents.Models {
    public class City {
        public string Name { get; set; }
        public string Country { get; set; }
        public int Population { get; set; }
    }
}
```

**清单 22-4.** `Models` 文件夹中 `City.cs` 文件的内容

对于 `City` 对象的仓库，我创建了一个名为 `CityRepository.cs` 的类文件，并用它来定义清单 22-5 中所示的接口和实现类。

```csharp
using System.Collections.Generic;
namespace UsingViewComponents.Models {
    public interface ICityRepository {
        IEnumerable<City> Cities { get; }
        void AddCity(City newCity);
    }
    public class MemoryCityRepository : ICityRepository {
        private List<City> cities = new List<City> {
            new City { Name = "London", Country = "UK", Population = 8539000 },
            new City { Name = "New York", Country = "USA", Population = 8406000 },
            new City { Name = "San Jose", Country = "USA", Population = 998537 },
            new City { Name = "Paris", Country = "France", Population = 2244000 }
        };
        public IEnumerable<City> Cities => cities;
        public void AddCity(City newCity) {
            cities.Add(newCity);
        }
    }
}
```

**清单 22-5.** `Models` 文件夹中 `CityRepository.cs` 文件的内容

`ICityRepository` 接口提供了一组有限的仓库功能，`MemoryCityRepository` 类使用内存列表实现了该接口。

## 创建控制器和视图

我只需要一个控制器来启动，因此创建了 `Controllers` 文件夹，在其中添加了一个名为 `HomeController.cs` 的文件，并使用它定义了清单 22-6 所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
namespace UsingViewComponents.Controllers {
    public class HomeController : Controller {
        private IProductRepository repository;
        public HomeController(IProductRepository repo) {
            repository = repo;
        }
        public ViewResult Index() => View(repository.Products);
        public ViewResult Create() => View();
        [HttpPost]
        public IActionResult Create(Product newProduct) {
            repository.AddProduct(newProduct);
            return RedirectToAction("Index");
        }
    }
}
```

`Home` 控制器在其构造函数中声明了对 `IProductRepository` 接口的依赖，当控制器用于处理请求时，服务提供者将解析该依赖。`Index` 操作从仓库中检索所有 `Product` 对象，并使用默认视图渲染它们。两个 `Create` 方法使用 Post/Redirect/Get 模式，通过客户端提供的表单数据向仓库添加新对象。

此示例的视图将共享一个通用布局。我创建了 `Views/Shared` 文件夹，并添加了一个名为 `_Layout.cshtml` 的文件，其中包含清单 22-7 所示的标记。

@ViewBag.Title

Products

City Placeholder

@RenderBody()

该布局定义了一个头部，其中包含一个占位符，用于稍后在本章中使用城市仓库创建的内容。接下来，我创建了`Views/Home`文件夹，并添加了一个名为`Index.cshtml`的文件，其中包含清单 22-8 所示的标记，该文件以表格形式列出了`Product`对象的详细信息。

```csharp
@model IEnumerable<Product>

@{
    ViewData["Title"] = "Products";
    Layout = "_Layout";
}

<h2>Name</h2>
<h2>Price</h2>

@foreach (var product in Model) {
    <div>@product.Name</div>
    <div>@product.Price</div>
}

<a asp-action="Create">Create</a>
```

`Index`视图中的最后一个元素是一个`a`元素，我将其样式设置为按钮，并指向`Create`操作，以便用户可以在仓库中创建新的`Product`对象。为了提供用户填写的表单，我向`Views/Home`文件夹添加了一个`Create.cshtml`文件，并添加了清单 22-9 所示的标记。

```csharp
@model Product

@{
    ViewData["Title"] = "Create Product";
    Layout = "_Layout";
}

<label>Name:</label>
<input asp-for="Name" />

<label>Price:</label>
<input asp-for="Price" />

<button type="submit">Create</button>
<a asp-action="Index">Cancel</a>
```

这些视图使用了内置的标签助手，我通过在`Views`文件夹中创建`_ViewImports.cshtml`文件并添加清单 22-10 所示的表达式来启用它们，这些表达式还使得`Models`文件夹中的类无需命名空间即可使用。

```csharp
@using UsingViewComponents.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

这些视图还依赖 Bootstrap CSS 包来设置内容样式。我使用 Bower 配置文件项模板在项目的根文件夹中创建了`bower.json`文件，并将 Bootstrap 包添加到`dependencies`部分，如清单 22-11 所示。

```json
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "3.3.6"
    }
}
```

## 配置应用程序

最后的准备步骤是配置应用程序，如清单 22-12 所示。除了设置 MVC 服务和中间件之外，我还为两个数据仓库创建了单例服务。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using UsingViewComponents.Models;

namespace UsingViewComponents {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<IProductRepository, ProductRepository>();
            services.AddSingleton<ICityRepository, CityRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

如果运行应用程序，您将看到产品仓库中的`Product`对象列表。您可以通过单击“Create”按钮、填写表单并提交到服务器来添加新产品，服务器随后会将浏览器重定向回列表，如图 22-1 所示。由于应用程序中的视图共享一个通用布局，因此在此过程中会显示一个城市数据的占位符。

![A338050_6_En_22_Fig1_HTML.jpg](img/A338050_6_En_22_Fig1_HTML.jpg)

图 22-1. 运行示例应用程序

## 理解视图组件

应用程序通常需要在视图中嵌入与应用程序主要目的无关的内容。常见的例子包括站点导航工具、标签云和允许用户无需访问单独页面即可登录的身份验证面板。

所有这些例子的共同点是，显示嵌入内容所需的数据不是从操作传递到视图的模型数据的一部分。正是出于这个原因，我在示例应用程序中创建了两个仓库：我将显示一些使用`City`仓库生成的内容，这在接收来自`Product`仓库数据的视图中不容易做到。

在第 21 章中，我描述了如何使用分部视图来创建视图中需要的可重用标记，从而避免在应用程序的多个位置重复相同的内容。分部视图是一个有用的功能，但它们只包含 HTML 和 Razor 指令的片段，并且它们操作的数据是从父视图接收的。如果您需要显示不同的数据，那么就会遇到问题。您可以直接从分部视图访问所需的数据，但这打破了支撑 MVC 模式的关注点分离，导致数据检索和处理逻辑被放置在无法进行单元测试的视图文件中。或者，您可以扩展应用程序使用的视图模型，使其包含所需的数据，但这意味着您必须更改每个操作方法，并且难以隔离操作方法的功能以进行有效测试。

这就是视图组件的用武之地。视图组件是一个 C#类，它为分部视图提供所需的数据，独立于父视图和渲染它的操作。在这方面，视图组件可以被视为一个专门的操作，但仅用于为分部视图提供数据；它不能接收 HTTP 请求，并且它提供的内容将始终包含在父视图中。

## 创建视图组件

视图组件可以通过三种不同的方式创建：定义 POCO 视图组件、派生自`ViewComponent`基类以及使用`ViewComponent`属性。我将在以下各节中描述 POCO 和基类技术，并在本章后面的“创建混合控制器/视图组件类”一节中解释属性的使用。

### 创建 POCO 视图组件

POCO 视图组件是一种不依赖任何 MVC API 即可提供视图组件功能的类。与 POCO 控制器类似，这种视图组件使用起来不太方便，但有助于理解其工作原理。POCO 视图组件是名称以 `ViewComponent` 结尾，并定义了 `Invoke` 方法的任意类。视图组件类可以定义在应用程序的任何位置，但惯例是将它们集中放在项目根级别的 `Components` 文件夹中。我创建了这个文件夹，并添加了一个名为 `PocoViewComponent.cs` 的类文件，用于定义清单 22-13 所示的类。

```csharp
using System.Linq;
using UsingViewComponents.Models;

namespace UsingViewComponents.ViewComponents {
    public class PocoViewComponent {
        private ICityRepository repository;

        public PocoViewComponent(ICityRepository repo) {
            repository = repo;
        }

        public string Invoke() {
            return $"{repository.Cities.Count()} cities, "
                + $"{repository.Cities.Sum(c => c.Population)} people";
        }
    }
}
```

**清单 22-13.** `Components` 文件夹中 `PocoViewComponent.cs` 文件的内容

视图组件可以利用依赖注入来获取所需的服务。在此示例中，POCO 视图组件声明了对 `ICityRepository` 接口的依赖，然后在 `Invoke` 方法中使用该接口创建一个描述城市数量和人口总数的 `string`。

要使用视图组件，需要使用 Razor 的 `@await Component.InvokeAsync` 表达式。通过提供类名（不带 `ViewComponent` 结尾）作为参数来选择视图组件。在清单 22-14 中，我移除了共享布局中的占位符，并替换为 POCO 视图组件。

```csharp
@ViewBag.Title

Products

@await Component.InvokeAsync("Poco")

@RenderBody()
```

# 清单 22-14. 在 `_Layout.cshtml` 文件中应用视图组件

为了应用该视图组件，我指定了 `Poco` 作为 `Invoke` 方法的参数。当视图使用此布局时，它会定位到 `PocoViewController` 类，调用其 `Invoke` 方法，并将结果插入到父视图的输出中，如图 22-2 所示。

![A338050_6_En_22_Fig2_HTML.jpg](img/A338050_6_En_22_Fig2_HTML.jpg)

## 图 22-2. 使用一个简单的视图组件

这是一个简单的示例，但它展示了视图组件的一些重要特性。首先，`PocoViewComponent` 类能够获取所需的数据，而无需依赖处理 HTTP 请求的操作或其父视图。其次，在 C# 类中定义获取和处理 `City` 摘要所需的逻辑，意味着它可以方便地进行单元测试（有关示例，请参阅本章后面的“单元测试视图组件”边栏）。第三，应用程序无需为了将 `City` 对象包含在专注于 `Product` 对象的视图模型中而扭曲自身结构。简而言之，视图组件是一个自包含的可重用功能块，可以在整个应用程序中应用，并且可以独立开发和测试。

> **注意**
>
> 在视图中应用视图组件时，必须包含 `await` 关键字。如果仅调用 `@Component.Invoke`，你不会看到错误，但会显示一个 `Task` 的字符串表示形式，类似于：`System.Threading.Tasks.Task`1[Microsoft.AspNetCore.Html.IHtmlContent]。`

# 从 `ViewComponent` 基类派生

POCO 视图组件的功能有限，除非它们利用 MVC API，这是可能的，但比更常见的方法（即从 `ViewComponent` 类派生）需要更多的努力。`ViewComponent` 类定义在 `Microsoft.AspNetCore.Mvc` 命名空间中，它提供了对上下文数据的便捷访问，并使生成结果更加容易。清单 22-15 显示了我添加到 `Components` 文件夹中的 `CitySummary.cs` 文件的内容。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;

namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;

        public CitySummary(ICityRepository repo) {
            repository = repo;
        }

        public string Invoke() {
            return $"{repository.Cities.Count()} cities, "
                + $"{repository.Cities.Sum(c => c.Population)} people";
        }
    }
}
```

## 清单 22-15. `Components` 文件夹中 `CitySummary.cs` 文件的内容

当从基类派生时，你不需要在类名中包含 `ViewComponent`。除了使用基类之外，此视图组件在功能上与 POCO 视图组件完全相同。在接下来的章节中，我将向你展示如何使用基类提供的便捷功能来使用不同的视图组件特性。

> **提示**
>
> 请注意，在清单 22-15 中并未重写 `Invoke` 方法。`ViewComponent` 类没有提供 `Invoke` 方法的默认实现，该方法必须显式定义。

为了演示视图组件的特性，我更改了共享布局中使用的组件，如清单 22-16 所示。我没有使用字面字符串来指定视图组件名称，而是使用了 `nameof`，如第 4 章所述，这减少了类名拼写错误的可能性。

```html
@ViewBag.Title
Products
@await Component.InvokeAsync("CitySummary")
@RenderBody()
```

## 清单 22-16. 在 `_Layout.cshtml` 文件中更改视图组件

# 理解视图组件结果

将简单的字符串值插入父视图的能力并不是特别有用，但幸运的是，视图组件能够做得更多。通过让 `Invoke` 方法返回一个实现 `IViewComponentResult` 接口的对象，可以实现更复杂的效果。有三个内置类实现了 `IViewComponentResult` 接口，它们在表 22-3 中进行了描述，同时还包括 `ViewComponent` 基类提供的用于创建它们的便捷方法。我将在接下来的章节中描述每种结果类型的使用。

## 表 22-3. 内置的 `IViewComponentResult` 实现类

| 名称 | 描述 |
| --- | --- |
| `ViewViewComponentResult` | 此类用于指定一个 Razor 视图，并可附带视图模型数据。此类的实例通过 `View` 方法创建。 |
| `ContentViewComponentResult` | 此类用于指定一个文本结果，该结果将被安全编码以包含在 HTML 文档中。此类的实例通过 `Content` 方法创建。 |
| `HtmlContentViewComponentResult` | 此类用于指定一段 HTML 片段，该片段将直接包含在 HTML 文档中，无需进一步编码。没有用于创建此类结果的 `ViewComponent` 方法。 |

> **注意**
>
> 如果你使用的是 POCO 视图组件，可以直接创建这些类的实例，尽管使用起来可能不太方便，因为它们的构造函数参数很复杂，而 `ViewComponent` 类提供的便捷方法则简化了这些操作。

有两种结果类型需要特殊处理。如果视图组件返回一个 `string`，则会用它创建一个 `ContentViewComponentResult` 对象，这正是我在之前的示例中所依赖的方式。如果视图组件返回一个 `IHtmlContent` 对象，则会用它创建一个 `HtmlContentViewComponentResult` 对象。

# 返回分部视图

最有用的响应是名称略显笨拙的 `ViewViewComponentResult` 对象，它告诉 Razor 渲染一个分部视图，并将结果包含在父视图中。`ViewComponent` 基类提供了用于创建 `ViewViewComponentResult` 对象的 `View` 方法，该方法有四个可用版本，如表 22-4 所述。

## 表 22-4. `ViewComponent.View` 方法

| 名称 | 描述 |
| --- | --- |
| `View()` | 使用此方法会选择视图组件的默认视图，并且不提供视图模型。 |
| `View(model)` | 使用此方法会选择默认视图，并使用指定对象作为视图模型。 |
| `View(viewName)` | 使用此方法会选择指定的视图，并且不提供视图模型。 |
| `View(viewName, model)` | 使用此方法会选择指定的视图，并使用指定对象作为视图模型。 |

这些方法与 `Controller` 基类提供的方法相对应，并且使用方式大致相同。我在 `Models` 文件夹中添加了一个名为 `CityViewModel.cs` 的类文件，并用它来定义清单 22-17 中所示的视图模型。

```csharp
namespace UsingViewComponents.Models {
    public class CityViewModel {
        public int Cities { get; set; }
        public int Population { get; set; }
    }
}
```

## 清单 22-17. `Models` 文件夹中 `CityViewModel.cs` 文件的内容

在清单 22-18 中，我修改了 `CitySummary` 视图组件的 `Invoke` 方法，使其使用 `View` 方法来选择一个分部视图，并通过 `CityViewModel` 对象提供视图数据。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;

namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;

        public CitySummary(ICityRepository repo) {
            repository = repo;
        }

        public IViewComponentResult Invoke() {
            return View(new CityViewModel{
```

## 在视图组件中选择分部视图

在视图组件中选择分部视图与在控制器中选择视图类似，但有两个重要区别：Razor 会在不同的位置查找视图，并且如果未指定视图名称，则会使用不同的默认视图名称。

由于我尚未为视图组件创建分部视图，当你运行应用程序时，将会看到一个错误消息，其中会显示 Razor 正在查找的文件。

- `/Views/Home/Components/CitySummary/Default.cshtml`
- `/Views/Shared/Components/CitySummary/Default.cshtml`

如果未指定名称，Razor 会查找名为 `Default.cshtml` 的文件。Razor 会在两个位置查找分部视图。第一个位置会考虑处理 HTTP 请求的控制器名称，这允许每个控制器拥有自己的自定义视图。第二个位置在所有控制器之间共享。

**提示**

请注意，共享的分部视图仍然按视图组件进行区分，这意味着视图组件之间不共享分部视图。你可以通过在调用 `View` 方法时在视图名称中包含路径来覆盖此行为，例如，调用 `View("Views/Shared/Components/Common/Default.html")` 将覆盖正常的搜索位置。

为了完成示例，我创建了 `Views/Home/Components/CitySummary` 文件夹，并在其中添加了一个名为 `Default.cshtml` 的新文件，然后添加了清单 22-19 中所示的标记。

```csharp
@model CityViewModel

Cities:
@Model.Cities

Population:
@Model.Population.ToString("#,###")
```

视图组件的分部视图的工作方式与控制器中的分部视图相同。在此示例中，我创建了一个强类型视图，它期望一个 `CityViewModel` 对象，并在表格中显示其 `Cities` 和 `Population` 值，如图 22-3 所示。

![A338050_6_En_22_Fig3_HTML.jpg](img/A338050_6_En_22_Fig3_HTML.jpg)

**图 22-3.** 使用视图组件渲染视图

## 返回 HTML 片段

`ContentViewComponentResult` 类用于在父视图中包含 HTML 片段，而无需使用视图。`ContentViewComponentResult` 类的实例是通过 `ViewComponent` 基类继承的 `Content` 方法创建的，该方法接受一个 `string` 值。清单 22-20 演示了 `Content` 方法的使用。除了 `Content` 方法之外，`Invoke` 方法也可以返回一个 `string`，MVC 会自动将其转换为 `ContentViewComponentResult`。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;

namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;

        public CitySummary(ICityRepository repo) {
            repository = repo;
        }

        public IViewComponentResult Invoke() {
            return Content("This is a string");
        }
    }
}
```

`Content` 方法接收的字符串会被编码，以确保其可以安全地包含在 HTML 文档中。这在处理由用户或外部系统提供的内容时尤其重要，因为它可以防止 JavaScript 内容被嵌入到应用程序生成的 HTML 中。在此示例中，我传递给 `Content` 方法的 `string` 包含一些基本的 HTML 标签，如果你运行应用程序，你会看到它们已被安全地编码，如图 22-4 所示。

![A338050_6_En_22_Fig4_HTML.jpg](img/A338050_6_En_22_Fig4_HTML.jpg)

**图 22-4.** 使用视图组件返回编码后的 HTML 片段

如果你查看视图组件生成的 HTML，你会看到尖括号已被替换，这样浏览器就不会将内容解释为 HTML 元素，如下所示：

```html
...
This is a &lt;h3&gt;&lt;i&gt;string&lt;/i&gt;&lt;/h3&gt;
...
```

如果你信任内容的来源，并希望将其解释为 HTML，则无需对内容进行编码。`Content` 方法总是对其参数进行编码，因此你必须直接创建 `HtmlContentViewComponentResult` 对象，并为其构造函数提供一个 `HtmlString` 对象，该对象表示一个你确信可以安全显示的字符串，无论是因为它来自你信任的源，还是因为你确信它已经被编码，如清单 22-21 所示。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Html;

namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;

        public CitySummary(ICityRepository repo) {
            repository = repo;
        }

        public IViewComponentResult Invoke() {
            return new HtmlContentViewComponentResult(
                new HtmlString("This is a string"));
        }
    }
}
```

# 视图组件的上下文数据

此技术应谨慎使用，且仅适用于内容无法被篡改并能自行编码的源。如果运行应用程序，您会看到尖括号未经修改就被包含在父视图中，这使得浏览器能够将视图组件的输出解释为 HTML 元素，如图 22-5 所示。

![A338050_6_En_22_Fig5_HTML.jpg](img/A338050_6_En_22_Fig5_HTML.jpg)

图 22-5. 使用视图组件返回未编码的 HTML 片段

## 获取上下文数据

关于当前请求和父视图的详细信息通过 `ViewComponentContext` 类的属性提供给视图组件；表 22-5 描述了它提供的最有用的属性。

表 22-5. `ViewComponentContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Arguments` | 此属性返回视图提供的参数字典，这些参数也可以通过 `Invoke` 方法接收。 |
| `HtmlEncoder` | 此属性返回一个 `HtmlEncoder` 对象，可用于安全地编码 HTML 片段。 |
| `ViewComponentDescriptor` | 此属性返回一个 `ViewComponentDescriptor`，它提供了视图组件的描述。 |
| `ViewContext` | 此属性返回来自父视图的 `ViewContext` 对象。有关此类提供的功能的详细信息，请参见第 21 章。 |
| `ViewData` | 此属性返回一个 `ViewDataDictionary`，它提供了对为视图组件提供的视图数据的访问。 |

`ViewComponent` 基类提供了一组便捷属性，使得访问特定上下文信息更加容易，如表 22-6 所述。

表 22-6. `ViewComponent` 便捷属性

| 名称 | 描述 |
| --- | --- |
| `ViewComponentContext` | 此属性返回 `ViewComponentContext` 对象。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，描述了当前请求和正在准备的响应。 |
| `Request` | 此属性返回一个 `HttpRequest` 对象，描述了当前的 HTTP 请求。 |
| `User` | 此属性返回一个 `IPrincipal` 对象，描述了当前用户，如第 28 章所述。 |
| `RouteData` | 此属性返回一个 `RouteData` 对象，描述了当前请求的路由数据，如第 15 章所述。 |
| `ViewBag` | 此属性返回 `dynamic` 视图包对象，可用于在视图组件和视图之间传递数据。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary`，提供了模型绑定过程的详细信息，如第 26 章所述。 |
| `ViewContext` | 此属性返回提供给父视图的 `ViewContext` 对象，如第 21 章所述。 |
| `ViewData` | 此属性返回一个 `ViewDataDictionary`，提供了对为视图组件提供的视图数据的访问。 |
| `Url` | 此属性返回一个 `IUrlHelper` 对象，可用于生成 URL，如第 15 章所述。 |

上下文数据可以以任何有助于视图组件完成其工作的方式使用，包括改变数据选择的方式或渲染不同的内容或视图。在清单 22-22 中，我使用了路由数据来缩小 `City` 对象的选择范围。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;

        public CitySummary(ICityRepository repo) {
            repository = repo;
        }

        public IViewComponentResult Invoke() {
            string target = RouteData.Values["id"] as string;
            var cities = repository.Cities
                .Where(city => target == null ||
                    string.Compare(city.Country, target, true) == 0);

            return View(new CityViewModel{
                Cities = cities.Count(),
                Population = cities.Sum(c => c.Population)
            });
        }
    }
}
```

清单 22-22. 在 `CitySummary.cs` 文件中使用上下文数据

浏览器使用路由中的 `id` 段来指定国家，LINQ 使用该国家来过滤存储库中的对象。如果启动应用程序并请求默认 URL，则会显示所有城市。您可以通过请求诸如 `/Home/Index/USA` 之类的 URL 来缩小选择范围，这将把选择范围缩小到美国的城市，如图 22-6 所示。

![A338050_6_En_22_Fig6_HTML.jpg](img/A338050_6_En_22_Fig6_HTML.jpg)

图 22-6. 在视图组件中使用上下文数据

## 使用参数从父视图提供上下文

父视图可以通过 `@await Component.Invoke` 表达式的参数向视图组件提供额外的上下文数据。此功能可用于从父视图模型提供数据，或为视图组件应生成的内容类型提供指导。为了演示此功能，我在 `Views/Home/Component/CitySummary` 文件夹中创建了一个名为 `CityList.cshtml` 的视图文件，并添加了清单 22-23 中所示的标记。

```cshtml
@model IEnumerable<City>

@foreach (var city in Model) {
    <tr>
        <td>@city.Name</td>
        <td>@city.Population.ToString("#,###")</td>
    </tr>
}
<tr>
    <td colspan="2">Total:</td>
    <td>@Model.Sum(p => p.Population).ToString("#,###")</td>
</tr>
```

清单 22-23. `Views/Home/Component/CitySummary` 文件夹中 `CityList.cshtml` 文件的内容

添加第二个视图允许视图组件在它们之间进行选择，这是基于添加到 `Invoke` 方法的参数来完成的，如清单 22-24 所示。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;

        public CitySummary(ICityRepository repo) {
            repository = repo;
        }

        public IViewComponentResult Invoke(bool showList) {
            if (showList) {
                return View("CityList", repository.Cities);
            } else {
                return View(new CityViewModel {
                    Cities = repository.Cities.Count(),
                    Population = repository.Cities.Sum(c => c.Population)
                });
            }
        }
    }
}
```

清单 22-24. 在 `CitySummary.cs` 文件中选择视图

如果 `Invoke` 方法的 `showList` 参数为 `true`，则视图组件选择 `CityList` 并将存储库中的所有 `City` 对象作为视图模型传递。如果 `showList` 参数为 `false`，则选择默认视图，并为视图模型提供一个 `CitySummary` 对象。

最后一步是在父视图中应用视图组件时提供上下文数据，这是通过向 `Invoke` 方法传递一个匿名对象来完成的，如清单 22-25 所示。

```cshtml
@{
    ViewBag.Title = "Products";
}
```

# 视图组件的使用示例

```csharp
@await Component.InvokeAsync("CitySummary",
    new { showList = true })

@RenderBody()
```

清单 22-25. 在 `_Layout.cshtml` 文件中应用视图组件时提供上下文数据

如果运行应用程序，视图组件将接收父视图指定的值并做出相应响应，如图 22-7 所示。

![A338050_6_En_22_Fig7_HTML.jpg](img/A338050_6_En_22_Fig7_HTML.jpg)

图 22-7. 向视图组件提供上下文数据

# 视图组件的单元测试

视图组件遵循通用的 MVC 方法，将选择和处理模型数据的逻辑与格式化并呈现数据的视图标记分离开来，这使得执行单元测试变得容易。以下是为示例应用程序中的 `CitySummary` 编写的单元测试示例：

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Moq;
using UsingViewComponents.Models;
using UsingViewComponents.Components;
using Xunit;

namespace UsingViewComponents.Tests {
    public class SummaryViewComponentTests {
        [Fact]
        public void TestSummary() {
            // 准备
            var mockRepository = new Mock<ICityRepository>();
            mockRepository.SetupGet(m => m.Cities).Returns(new List<City> {
                new City { Population = 100 },
                new City { Population = 20000 },
                new City { Population = 1000000 },
                new City { Population = 500000 }
            });
            var viewComponent
                = new CitySummary(mockRepository.Object);

            // 执行
            ViewViewComponentResult result
                = viewComponent.Invoke(false) as ViewViewComponentResult;

            // 断言
            Assert.IsType(typeof(CityViewModel), result.ViewData.Model);
            Assert.Equal(4, ((CityViewModel)result.ViewData.Model).Cities);
            Assert.Equal(1520100,
                ((CityViewModel)result.ViewData.Model).Population);
        }
    }
}
```

为了准备测试，我创建了一个模拟仓库，并将其传递给 `CitySummary` 类的构造函数，以创建视图组件的新实例。在测试的执行部分，我调用了 `Invoke` 方法，该方法返回了一个结果对象。视图组件选择了一个 Razor 视图，因此我将结果转换为 `ViewViewComponentResult`，并通过其提供的 `ViewData.Model` 属性访问视图模型对象。在测试的断言部分，我检查了视图模型数据的类型及其包含的值。

# 创建异步视图组件

本章到目前为止的所有示例都是同步视图组件，可以通过它们定义了 `Invoke` 方法来识别。如果你的视图组件依赖于异步 API，那么你可以通过定义一个返回 `Task` 的 `InvokeAsync` 方法来创建异步视图组件。当 Razor 从 `InvokeAsync` 方法接收到 `Task` 时，它会等待其完成，然后将结果插入到主视图中。为了准备这个示例，我向示例项目添加了一个包，如清单 22-26 所示。

```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    },
    "System.Net.Http": "4.1.0"
  }
}
```

清单 22-26. 在 `project.json` 文件中添加包

`System.Net.Http` 包提供了用于发出异步 HTTP 请求的 API，我将用它来查询 Apress.com 网站。清单 22-27 显示了一个名为 `PageSize.cs` 的类文件的内容，我将其添加到了 `Components` 文件夹中，并用于创建异步视图组件。

```csharp
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;

namespace UsingViewComponents.Components {
    public class PageSize : ViewComponent {
        public async Task<IViewComponentResult> InvokeAsync() {
            HttpClient client = new HttpClient();
            HttpResponseMessage response
                = await client.GetAsync("http://apress.com");
            return View(response.Content.Headers.ContentLength);
        }
    }
}
```

清单 22-27. `Components` 文件夹中 `PageSize.cs` 文件的内容

`InvokeAsync` 方法使用了第 4 章中描述的 `async` 和 `await` 关键字，来使用 `HttpClient` 类提供的异步 API，并获取通过向 Apress.com 发送 `GET` 请求所返回内容的长度。该长度被传递给 `View` 方法，该方法会选择与视图组件关联的默认分部视图。

为了创建视图，我将 `Views/Home/Components/PageSize` 文件夹添加到项目中，并添加了一个名为 `Default.cshtml` 的视图文件，其内容如清单 22-28 所示。

```razor
@model long
Page size: @Model
```

清单 22-28. `Views/Home/Components/PageSize` 文件夹中 `Default.cshtml` 文件的内容

最后一步是使用该组件，我已在 `_Layout.cshtml` 文件中完成了此操作，如清单 22-29 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    <h1>Products</h1>
    @await Component.InvokeAsync("CitySummary", new { showList = true })
    @RenderBody()
    @await Component.InvokeAsync("PageSize")
</body>
</html>
```

清单 22-29. 在 `_Layout.cshtml` 文件中使用异步视图组件

如果你启动应用程序，将会在浏览器呈现的内容中看到新增的部分，如图 22-8 所示。当你运行示例时，显示的数字可能会发生变化，因为 Apress 经常更新其网站。

![A338050_6_En_22_Fig8_HTML.jpg](img/A338050_6_En_22_Fig8_HTML.jpg)

图 22-8. 创建异步视图组件