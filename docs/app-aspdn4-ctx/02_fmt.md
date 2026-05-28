# 二、做好准备

在开始与 ASP.NET 合作之前，我们必须做一些准备。在接下来的部分，我会告诉你你需要什么。

我把准备工作分成了两部分。当你读到这本书涉及到 ASP.NET 的 MVC 框架部分时，你需要安装一些额外的组件。ASP.NET 的其余部分作为 Visual Studio 和 .NET 4，但是你需要一个更新和一个额外的第三方库来从 MVC 框架中获得最好的东西。

## 安装 Visual Studio 2010

准备使用 ASP.NET 开发工作站的第一步是安装 Visual Studio 2010。`Visual Studio` 是微软的集成开发环境（IDE），如果您以前为微软平台做过任何开发，那么您很可能会使用这个工具。

微软生产了一系列不同的 `Visual Studio 2010` 版本，每个版本都有不同的功能集，吸引了不同的价格。对于这本书，您需要以下版本之一：

*   `Visual Studio 2010` 专业版
*   `Visual Studio 2010` 高级版
*   `Visual Studio 2010` 旗舰版

我们需要的功能在所有三个版本中都有，并且所有三个版本都同样适合我们的目的。像安装任何 Windows 应用一样安装 `Visual Studio`，并确保安装了最新的更新和服务包。

### 使用 VISUAL WEB DEVELOPER EXPRESS

微软生产了一套轻量级的 `Visual Studio` 版本，称为 *速成版*。web 应用开发的速成版叫做 `Visual Web Developer 2010 速成版`。Microsoft 通过删除一些功能来区分速成版，但是您仍然可以使用 `Visual Web Developer` 来创建 ASP.NET 应用。

使用 `Visual Web Developer`，您应该能够理解本书中的大部分示例，但是我在后面的章节中所依赖的一些特性并没有出现。简而言之，你 *可以* 在阅读本书时使用 `Visual Web Developer` 作为你的 IDE，但你会发现某些例子更具挑战性，如果你有问题，你只能靠自己了。

`Visual Studio 2010 Ultimate edition` 的完整安装为 7.8GB，包括您不需要的编程语言和功能。如果你不想放弃太多的空间，你可以选择我们需要的组件，如图 2-1 所示。

![images](img/0201.jpg)

**图 2-1。** 安装所需的 Visual Studio 功能

我们只需要 `Visual C#` 和 `Visual Web Developer` 功能。默认情况下，`Visual Studio` 安装过程包括 `SQL Server 2008 Express`，但我建议您取消选中此选项，并按照本章后面的说明安装数据库以获得最新版本。

可以安装的确切功能集将根据您使用的 `Visual Studio` 版本和操作系统而有所不同，但是只要您至少检查了图 2-1 中显示的那些选项，您就拥有了 ASP.NET 框架开发所需的关键组件：Visual Studio 版本 4、.NET 框架，以及我们将使用的一些幕后功能，如内置的开发应用服务器。

**注意** `Visual Web Developer` 特性将导致 `Visual Studio 2010` 安装程序在您的计算机上安装 MVC 框架的版本 2。别担心这个。在本章的后面，我将向你展示如何升级到 MVC 3。

## 安装基本软件

微软在不同的时间表发布了我们需要的一些组件。更新组件最简单的方法是使用 `Web 平台安装程序`（WebPI）。`WebPI` 是由微软提供的免费工具，用于下载和安装整个微软网络平台的组件和产品。有各种各样的软件可用，包括流行的第三方插件。

要获取 `WebPI`，进入`[http://microsoft.com/web/downloads](http://microsoft.com/web/downloads)`点击下载链接，如图[图 2-2](#fig_2_2) 所示。Microsoft 会不时更改此页面的布局，因此您访问时可能会看到一些不同的内容。

![images](img/0202.jpg)

**图 2-2。** 下载网络平台安装程序

下载并运行安装程序。名字有点混乱：这是 Web 平台安装程序的安装程序。下载是一个常规的 Windows installer，它安装 `WebPI` 工具，然后您可以使用下载和安装 web 应用组件。`WebPI` 将自动启动，您将看到选择窗口，如图[图 2-3](#fig_2_3) 所示。

![images](img/0203.jpg)

**图 2-3。** 网络平台安装程序

屏幕顶部有三个类别。我们感兴趣的组件可以在产品类别中找到。通过滚动列表（选择屏幕左侧的子类别）或使用搜索框找到以下组件：

*   `Visual Studio 2010 SP1`
*   `SQL Server Express 2008 R2` 版

对于每个组件，单击“添加”按钮。做出选择后，单击“安装”开始下载和安装过程。

**提示** 使用 `WebPI` 在工作站上安装 `SQL Server Express` 假设您希望您的开发环境和数据库在同一台计算机上运行。如果您喜欢它们在不同的机器上，就像我一样，只需在您的数据库机器上运行 `WebPI`。

## 安装可选组件

您可能会考虑使用几个附加组件。这本书并不需要它们，但是我发现它们在日常生活中很有用。

### IIS Express

`Visual Studio` 包括一个 web 服务器，您可以使用它来运行和调试 MVC 框架应用。在很大程度上，它做了我们需要的一切，我们将在本书中使用它。

尽管内置服务器 `ASP.NET 开发服务器` 很有用，但它并不支持 IIS 中所有可用的选项。举个简单的例子，内置服务器不支持 SSL。在开发应用时，可以使用完整的非速成版 IIS，但是您将失去与 `Visual Studio` 的紧密集成，而 `ASP.NET 开发服务器` 提供了这种集成。

另一种方法是使用 `IIS Express`，它包括内置服务器的紧密集成和 IIS 的全部功能。`IIS Express` 仍然是一个开发服务器，这意味着您不应该试图使用它来将您的应用交付给真正的用户，但是它使开发过程与应用部署后的操作更加一致。`IIS Express` 是作为 `Visual Studio 2010 Service Pack 1` 的一部分安装的。

### SQL Server 2008 R2 管理工作室速成版

我在本书中执行的所有数据库操作都可以通过 `Visual Studio` 完成，但是对于更广泛的数据库管理，我喜欢使用 `SQL Server 管理工具`。可以通过 `WebPI` 工具获得 `SQL Server Management Studio`。

**注意** `Visual Web Developer` 对管理数据库的支持有限。如果使用此版本的 Visual Studio，您将需要 Management Studio Express。

## 为 MVC 框架做准备

在本书的第四部分，我介绍了 ASP.NET 中被称为 MVC 框架的部分。这是一个相对较新的除了 ASP.NET，并遵循不同的发布周期。安装 MVC 框架最新版本（带有工具更新版本的版本 3）的最简单方法是再次使用 `WebPI` 工具。在产品部分，你会发现一个名为 `ASP.NET MVC 3` 的项目。点击添加按钮，然后点击安装按钮进行安装（参见[图 2-4](#fig_2_4)）。

![images](img/0204.jpg)

**图 2-4。** 使用 Web PI 工具安装 MVC 3

**注意** 你可以在到达本书第四部分之前安装 MVC 框架。你会遇到的唯一问题是我在第九章中使用的一些 JavaScript 库的版本不同。这是因为 MVC 安装程序的最新版本包含了更多的 jQuery 版本。

### 巢状物

在第 23 章中，我引入了一个叫做 *依赖注入* 的概念。这需要一个 *依赖注入容器*。我选择了开源和免费的 Ninject。我已经在本书的源代码下载中包含了所需的 `Ninject` 库（可从 `Apress.com` 获得），但是您可以从 `Ninject.org` 下载最新版本。

### MVC 框架源代码

微软将源代码发布到 MVC 框架，以便下载和检查。使用 MVC 框架不需要源代码，我也不会在这本书里引用源代码，但是当你碰到一个你就是想不出来的问题时，能够引用源代码可能是非常宝贵的。可以从 `http://aspnet.codeplex.com` 获取 MVC 框架源代码。

## 总结

您现在已经准备好开始开发 ASP.NET 应用了。在下一章，我将向你概述 ASP.NET 是如何组合在一起的，然后我们可以开始深入细节。