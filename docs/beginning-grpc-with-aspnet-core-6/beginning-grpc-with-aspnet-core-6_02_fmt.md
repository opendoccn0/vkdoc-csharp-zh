# 1. 欢迎来到现代.NET

.NET 已有 20 年历史，于 2002 年随`.NET Framework 1.0`（即`.NET 1`）的发布而诞生。此后，它随着计算行业的需求不断演进，变得更快、更轻量、更跨平台。在我撰写本书时，我们正处在一个十字路口——最初的`.NET Framework`与更新的`.NET Core`框架正融合为一个全新的`.NET`。微软于 2021 年 11 月发布了`.NET 5`和`.NET 6`，借助它们，你可以使用`ASP.NET Core 6`构建强大的 Web 应用程序。

如果你已经是`.NET`开发者，可以跳过本章。对于其他读者，本章旨在提供足够的历史和背景知识，为后续学习奠定基础。我们将涵盖以下主题：

*   `.NET` 简史
*   现代`.NET`：一个统一平台
*   `.NET`发布计划及其意义
*   如何探索`.NET 6`
*   `C# 9`回顾与`C# 10`简介

## .NET 简史

`.NET`应用程序是为一种或多种`.NET`实现而开发并运行的。这些实现包括`.NET Framework`、`.NET Core`、`Mono`、`.NET 5`以及现在的`.NET 6`。存在一个适用于多种`.NET`实现的通用 API 规范，称为`.NET Standard`。本节将介绍这些概念。

### .NET Framework

自微软发布`.NET 1`以来，`.NET Framework`共有九个版本，其中七个版本随新版本的`Visual Studio`一同发布。其中两个版本——`.NET Framework 2.0`和`.NET Framework 4.0`——升级了运行`.NET`应用程序的*公共语言运行时 (CLR)*。当`CLR`版本相同时，新版本的`.NET Framework`会替换旧版本。`.NET Framework 4.8`是`.NET Framework`的最新版本。表 1-1 展示了从`.NET 1`到`.NET 4.8`的`.NET Framework`版本发布情况。

表 1-1 所有已发布的`.NET Framework`版本

| 版本 | 发布日期 | `Visual Studio` 版本 |
| --- | --- | --- |
| `1.0`（主版本） | 2002 年 2 月 13 日 | `VS.NET` |
| `1.1`（次版本） | 2003 年 4 月 24 日 | `VS.NET 2003` |
| `2.0`（主版本） | 2005 年 11 月 7 日 | `VS 2005` |
| `3.0`（主版本） | 2006 年 11 月 6 日 | `VS 2005` |
| `3.5`（主版本） | 2007 年 11 月 19 日 | `VS 2008` |
| `4.0`（主版本） | 2010 年 4 月 12 日 | `VS 2010` |
| `4.5`（主版本） | 2012 年 8 月 15 日 | `VS 2012` |
| `4.5.1`（次版本） | 2013 年 10 月 17 日 | `VS 2013` |
| `4.5.2`（次版本） | 2014 年 5 月 5 日 | `VS 2015` |
| `4.6`（主版本） | 2015 年 7 月 20 日 | `VS 2015` |
| `4.6.1`（次版本） | 2015 年 11 月 30 日 | `VS 2015` |
| `4.6.2`（次版本） | 2016 年 8 月 2 日 | `VS 2017` |
| `4.7`（主版本） | 2017 年 4 月 5 日 | `VS 2017` |
| `4.7.1`（次版本） | 2017 年 10 月 17 日 | `VS 2017` |
| `4.7.2`（次版本） | 2018 年 4 月 30 日 | `VS 2017` |
| `4.8`（主版本） | 2019 年 4 月 18 日 | `VS 2019` |

`.NET Framework`旨在开发仅适用于 Windows 的应用程序，因为 Windows 严重依赖`.NET Framework`。其继任者`.NET Core`通过成为开源软件并提供跨平台支持，改变了这一局面。

### .NET Core

2016 年 6 月，微软宣布了`.NET Core`项目，这是一个开源、跨平台的继任者，兼容 Windows、macOS 和 Linux。此后，微软发布了两个重要版本：`.NET Core 2.0`和`.NET Core 3.0`，两者都有相关的次要版本。`.NET Core 3.1`是`.NET Core`的最新版本，并将支持到 2022 年 12 月。表 1-2 展示了自 2016 年以来发布的`.NET Core`版本。

表 1-2 所有已发布的`.NET Core`版本

| 版本 | 发布日期 | `Visual Studio` 版本 |
| --- | --- | --- |
| `.NET Core 1.0`（主版本） | 2016/6/27 | `VS 2015` |
| `.NET Core 1.1`（次版本） | 2016/11/16 | `VS 2017` |
| `.NET Core 2`（主版本） | 2017/8/14 | `VS 2017` |
| `.NET Core 2.1`（次版本） | 2018/5/30 | `VS 2017` |
| `.NET Core 2.2`（次版本） | 2018/12/4 | `VS 2019` |
| `.NET Core 3.0`（主版本） | 2019/9/23 | `VS 2019` |
| `.NET Core 3.1`（次版本） | 2019/12/3 | `VS 2019` |

除了`.NET Core`和`.NET Framework`，微软还维护着`Mono`项目，这是微软`.NET Framework`的一个开源实现。该项目于 2004 年启动，旨在让开发者轻松创建跨平台应用程序，它基于欧洲计算机制造商协会 (ECMA) 为`C#`和`CLR`制定的标准。

注意：ECMA 是一个欧洲非营利组织，负责定义硬件和软件（编程语言）的 IT 标准，ECMAScript 是该组织制定的最著名的标准。ECMA 还以制定了近场通信 (NFC) 标准而闻名。

就 API 表面积而言，`.NET Core 3`不如`.NET Framework 4.8`强大，后者是一个拥有 15 年领先优势的成熟平台。然而，迄今为止，微软已向`.NET Core`平台添加了大约 50,000 个`.NET` API。为了继续缩小这一差距，微软在`.NET Core`的基础上，结合了`Mono`的优势，创建了一个可用于所有`.NET`程序的统一平台：`.NET 5`以及随后的`.NET 6`。

微软将这个新版本简单地命名为`.NET 5`（然后是`.NET 6`），以免混淆开发者，因为它*不是*`.NET Framework 4.8`的继任者。

### .NET Standard

2011 年，微软发布了*可移植类库 (PCL)*，这是一种与多种框架兼容的二进制文件。`PCL`是一项重大改进，因为它们得到了`Mono`、通用 Windows 平台 (UWP)和`.NET`等多个运行时的支持。与此同时，很难找到关于哪些 API 可用或不可用的信息。为了消除这种困惑，`.NET Standard`应运而生。

`.NET Standard`是由基类库 (BCL)实现的一组 API。它是一个`.NET` API 规范，提出了一套统一的协定，你可以在兼容的项目中编译这些协定。这些协定在多个`.NET`实现中实现。不同的`.NET`实现针对特定版本的`.NET Standard`。表 1-3 显示了支持每个`.NET Standard`版本的最低实现版本。

表 1-3 `.NET`实现支持的所有`.NET Standard`版本

| `.NET Standard` 版本 | 1.0 | 1.1 | 1.2 | 1.3 | 1.4 | 1.5 | 1.6 | 2.0 | 2.1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `.NET Core` | `1.0` | `1.0` | `1.0` | `1.0` | `1.0` | `1.0` | `1.0` | `3.0` | `3.1` |
| `.NET Framework` | `4.5` | `4.5` | `4.5.1` | `4.6` | `4.6.1` | `4.6.1` | `4.6.1` | `4.6.1` | `N/A` |
| `Mono` | `4.6` | `4.6` | `4.6` | `4.6` | `4.6` | `4.6` | `4.6` | `5.4` | `6.4` |
| `Xamarin.iOS` | `10.0` | `10.0` | `10.0` | `10.0` | `10.0` | `10.0` | `10.0` | `10.14` | `12.16` |
| `Xamarin.Mac` | `3.0` | `3.0` | `3.0` | `3.0` | `3.0` | `3.0` | `3.0` | `3.8` | `5.16` |
| `Xamarin.Android` | `7.0` | `7.0` | `7.0` | `7.0` | `7.0` | `7.0` | `7.0` | `8.0` | `10.0` |
| `UWP` | `10.0` | `10.0` | `10.0` | `10.0` | `10.0` | `10.0.x` | `10.0.x` | `10.0.x` | `N/A` |

| Unity | 2018.1 | 2018.1 | 2018.1 | 2018.1 | 2018.1 | 2018.1 | 2018.1 | 2018.1 | N/A |

.NET 6 实现了 .NET Standard 2.1（及更早版本），这并未弃用，但 .NET 6（跨平台统一）是微软新的 .NET 实现，用于在 .NET 项目之间共享代码。

## 现代 .NET：一个统一的平台

.NET 5 于 2020 年 11 月发布，是 .NET Core 之后 .NET 的下一个重大演进。随后，.NET 6 于 2022 年 11 月发布。现在，你可以使用相同的运行时创建各种应用程序，从而统一 .NET 应用程序的执行行为，并带来同质的开发体验（单一代码库）。因此，无论项目类型如何，应用程序和项目文件中的代码看起来都会相似。为了实现这一切，.NET 5 和 .NET 6 结合了 .NET Core 和 Mono 的优势。图 1-1 展示了 .NET 5 的统一生态系统。2021 年 11 月，.NET 6 问世，它提供了 .NET 5 带来的所有功能，并增加了诸如*多平台应用 UI (MAUI)* 和*提前 (AOT)* 编译等强大特性。

![图 1-1](img/506572_1_En_1_Fig1_HTML.jpg)

图 1-1

.NET 5/6 统一生态系统（来源：微软）

注意

此图发布后，.NET 5 才发布。此后，微软将 Xamarin 在 .NET 统一平台中的发布推迟到了 .NET 6。

### Mono 和 CoreCLR

我们将讨论 .NET 的两种不同开发体验：使用 Mono 的 .NET 和使用 CoreCLR 的 .NET。

#### 差异与共性

Mono 是 .NET 的跨平台实现。它最初是 .NET Framework 的一个开源替代品，并使得向 iOS 和 Android 等移动设备的过渡变得更加容易。Mono 是用于运行 Xamarin 的运行时。Mono 允许开发者[跨平台](https://en.wikipedia.org/wiki/Cross-platform)运行 .NET 应用程序（甚至包括 PlayStation 3 和 Xbox 360 等较旧游戏机），并为 Linux 提供了强大的开发工具。*Core 公共语言运行时 (CoreCLR)* 是作为 .NET Core 一部分使用的运行时。

.NET Core 和 Mono 有很多相似之处，但也有很多不同之处。作为开发者，你可以选择所需的开发体验，同时尽可能直接地在两者之间切换。

##### JIT

自 .NET 诞生以来，.NET 一直基于*即时 (JIT)* 编译器将*中间语言 (IL)* 代码转换为优化代码。微软构建了一个高效、高性能的运行时，使编程变得简单高效。

大多数 .NET 6 应用程序的默认体验将使用基于 JIT 的 CoreCLR 运行时，但也有例外：Xamarin 和 Blazor WebAssembly。微软在 .NET 6 中为这两个项目提供了 *AOT* 编译。

注意

AOT 支持原计划在 .NET 5 中提供，但最终推迟到了 .NET 6。

##### AOT

Mono 编译器是一个 AOT 编译器，允许你编译可在任何地方执行的本机代码。自 .NET 6 起，Blazor 项目使用 Mono AOT 编译。然而，Xamarin（Android/iOS）和游戏机（Unity）需要 AOT 编译。AOT 编译主要适用于需要快速启动和占用空间小的应用程序。

#### 集两者之长

微软将致力于提高 CoreCLR 的吞吐量和可靠性，同时进一步利用 Mono AOT 编译器提高启动能力和减少内存消耗。

由于在这些方面的投入并不完全相同，但这并不意味着在其他方面的投入会有所不同。例如，.NET 6 上的诊断能力对于所有类型的诊断都必须相同。

最后，所有 .NET 6 应用程序也将使用 *.NET 命令行界面 (.NET CLI)* 构建，为开发者提供相同的命令行工具。

## .NET 计划及其意义

.NET 6 将获得*长期支持（LTS 版本）*，这与 .NET 5 不同，这也是许多公司等待 .NET 6 而非直接采用 .NET 5 的原因。只有偶数版本才会获得长期支持。最后，微软计划不发布（或很少发布）次要版本，而是打算每年发布一个 .NET 主要版本。图 1-2 展示了微软的 .NET 发布节奏。

![图 1-2](img/506572_1_En_1_Fig2_HTML.jpg)

图 1-2

.NET 发布节奏（来源：微软）

要了解即将发布的版本、支持信息以及 .NET 发布计划的最新动态，请访问微软页面“.NET 和 .NET Core 支持策略”：[`https://dotnet.microsoft.com/platform/support/policy/dotnet-core`](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)。

## 如何探索 .NET 6

虽然本章旨在向你介绍 .NET 6，但本书不会详细涵盖此框架。本书的主要重点是帮助你学习如何开始使用 gRPC 和 ASP.NET Core 6。不过，我将列出自 .NET Core 3.1 以来的一些显著改进，并解释它们为何如此出色，然后向你展示如何安装 .NET 6，以便你能充分利用其优势。由于 .NET 5 是 .NET 6 的轻量级版本，我将回顾 .NET 5 引入了哪些功能，以便你理解为什么 .NET 6 及其改进使其成为一个现代化的 .NET 平台。

### .NET 5 和 6 的改进

在 .NET 5 之前，微软负责维护 ASP.NET Core、.NET Core 和 Entity Framework Core 之间的大约 100 个仓库——这使得事情变得相当困难。微软通过提供三个整合的仓库大大简化了这一点；如果你想了解更多关于 .NET 6 的信息（甚至为这些开源项目做出贡献），可以访问以下仓库，这将使你更容易理解正在发生的事情以及如果你想贡献可以做什么：

*   运行时，它合并了之前的仓库 dotnet/corefx、dotnet/coreclr 和 dotnet/core-setup（[`https://github.com/dotnet/runtime`](https://github.com/dotnet/runtime)）

*   ASP.NET Core，它合并了 ASP.NET 组织中的几个仓库（[`https://github.com/dotnet/aspnetcore`](https://github.com/dotnet/aspnetcore)）

*   .NET SDK，它合并了之前的仓库 dotnet/sdk 和 dotnet/cli（[`https://github.com/dotnet/sdk`](https://github.com/dotnet/sdk)）

在性能方面，.NET 5 有多个巨大的改进，这使得 .NET 6（和 5）显著更快：

*   JIT 编译器生成的机器码效率更高。虽然我无法在此一一列举，但如果你想了解更多，以下是 GitHub 仓库地址：[`https://github.com/dotnet/runtime`](https://github.com/dotnet/runtime)

*   垃圾回收器（GC）的许多改进。

*   改进了 HTTP/1.1 和 HTTP/2 的性能。

*   改进了字符串扩展的性能（快了两到五倍）。

*   针对 ARM64 类型处理器的性能改进。

*   减小了容器镜像（如 Docker）的大小。

其他改进的列表过于庞大，无法在此一一列出。不过，你可以查看微软博客上关于预览版发布时宣布的有趣链接：[`https://devblogs.microsoft.com/dotnet/`](https://devblogs.microsoft.com/dotnet/)。

具体到 .NET 6，它提供了以下功能：

*   支持 HTTP/3，这为网络世界提供了开发机会

*   通过 MAUI 统一了 Xamarin，在多种设备上提供统一的 .NET 体验

*   MAUI 和 Blazor 中的 AOT 编译，使应用程序更快，因为代码不会在首次执行应用程序时编译（这可能导致速度变慢）

*   热重载，允许你在不重启应用的情况下修改代码，使开发体验更快

### .NET 6 入门

现在让我们快速浏览一下 .NET。在开始之前，你需要设置好环境。如果尚未完成，请从此处下载 Visual Studio 2022：[`https://visualstudio.microsoft.com/vs/`](https://visualstudio.microsoft.com/vs/)。后者包含了入门所需的一切，甚至包括 .NET 6 SDK。

现在环境已设置好，让我们开始查看可以在 Visual Studio 2022 中使用的模板。图 1-3 显示了包含所有可用项目类型的主要 Visual Studio 项目创建窗口。

![图 1-3](img/506572_1_En_1_Fig3_HTML.jpg)

图 1-3

# Visual Studio 2022 主项目创建窗口

Visual Studio 2022 引入了一个出色的上下文菜单，用于选择新项目的语言、项目类型和平台，如图 1-4 所示。

![](img/506572_1_En_1_Fig4_HTML.jpg)
图 1-4 Visual Studio 2022 的上下文菜单

如果你愿意，也可以使用 .NET CLI 获取相同信息，方法是打开终端窗口并输入以下内容：

```
dotnet new –-list
```

此命令的输出如图 1-5 所示。

![](img/506572_1_En_1_Fig5_HTML.jpg)
图 1-5 命令行中所有可用的项目类型和语言

就个人而言，我喜欢这两种创建项目的方式。两者都很简单。现在让我们创建一个名为 `MyMVCApp` 的新项目，其中 `-o` 允许指定项目名称（及其文件夹名称），该项目使用 ASP.NET MVC 模板，命令如下：

```
dotnet new mvc -o MyMVCApp
```

命令输出如图 1-6 所示。

![](img/506572_1_En_1_Fig6_HTML.jpg)
图 1-6 使用 .NET CLI 创建新项目后生成的输出

要确认你的项目已设置为使用 .NET 6，可以通过运行以下命令来构建它：

```
dotnet build
```

或者，如果你想构建并运行项目，可以使用以下命令：

```
dotnet run
```

你可以将新的 Windows 终端与 Visual Studio 集成。要在 Visual Studio 2022 中启用它，请单击“视图”菜单并选择“终端”，如图 1-7 所示。

![](img/506572_1_En_1_Fig7_HTML.jpg)
图 1-7 在 Visual Studio 2022 中启用新的 Windows 终端

完成后，终端窗口将出现在底部面板中。然后，你就可以运行任何想要的命令——例如 PowerShell、Git 和 CLI 命令，如图 1-8 所示。

![](img/506572_1_En_1_Fig8_HTML.jpg)
图 1-8 在终端窗口中运行命令

这是我最喜欢的功能，因为我无需在电脑上打开新窗口。我不知道你怎么想，但我发现处理多个窗口有点烦人。在 Visual Studio 上，没问题！终端已集成到现有菜单中，默认位于菜单底部，你可以轻松地将其拖放到其他地方！

## C# 9 回顾与 C# 10 简介

讨论 C# 语言时，不能不提到 C# 9 和 C# 10 的最新更新。虽然这不是一本 C# 编程书，但我会帮助你发现这些新特性，因为我的大多数示例都使用了 C# 9 和 C# 10 的特性。详细讨论每个 C# 版本超出了本书的范围，因此我强烈建议你访问这个网页，它描述了所有 C# 版本及其主要特性：[`https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history`](https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history)。

### C# 9 回顾

以下是 C# 9 中引入的最重要的改进：
* 仅初始化属性
* 记录
* 改进的模式匹配
* 改进的目标类型推断
* 协变返回类型
* 静态匿名函数

#### 仅初始化属性

C# 9 引入了 `init` 访问器，它是 `set` 访问器的一个变体。此访问器允许属性在对象初始化期间被赋值一次。如果你将此访问器应用于对象的所有属性，则会使该对象变为不可变。如果你尝试重新分配使用此访问器初始化的属性，编译器将提示错误。清单 1-1 展示了一个 `Product` 类的示例，该类具有不可变的 `CategoryId` 属性；此代码可以在任何 C# 项目中创建。

```csharp
using System;
namespace CSharp9Demo.Models
{
public class Product
{
public string Name { get; set; }
public int CategoryId { get; init; }
}
}
```
**清单 1-1** 具有 `CategoryId` 属性及其 `init` 访问器的 `Product` 类

#### 记录

C# 9 添加了一个新的 `record` 关键字。记录使得创建不可变的引用类型对象（使用 `init` 访问器或主构造函数）并为其赋予值类型对象的比较行为成为可能。清单 1-3 展示了一个具有主构造函数的不可变记录。

```csharp
using System;
namespace CSharp9Demo.Models
{
public record Product(string Name, int CategoryId);
}
```
**清单 1-3** 具有主构造函数的不可变 `Product` 记录

清单 1-2 展示了一个具有仅初始化属性的不可变记录。

```csharp
using System;
namespace CSharp9Demo.Models
{
public record Product
{
string Name { get; init; }
int CategoryId { get; init; }
}
}
```
**清单 1-2** 具有仅初始化属性的不可变 `Product` 记录

假设你想从另一个对象创建一个新对象，因为新对象需要除一个属性值之外的所有相同属性值。不幸的是，你现有的对象是不可变的。`with` 关键字解决了这个问题。它允许你从一个对象创建另一个对象，并指定要更改哪些属性；清单 1-4 展示了 `with` 关键字用法的示例。

```csharp
var product = new Product
{
Name = "VideoGame",
CategoryId = 1
};
var newProduct = product with { CategoryId = 2 };
```
**清单 1-4** `with` 关键字用法示例

有趣的是，`record` 关键字会重写虚拟的 `Equals` 方法，并允许在记录之间进行基于值的比较。在这一点上，它的行为类似于 *struct*，但它不是。记录可能会因其这种可能性而受到赞赏。清单 1-5 展示了一个两个记录之间比较的示例。

```csharp
var product = new Product
{
Name = "VideoGame",
CategoryId = 1
}
var anotherProduct = new Product
{
Name = "VideoGame",
CategoryId = 1
};
product.Equals(anotherProduct); // 返回 true
```
**清单 1-5** 记录比较

我喜欢这个特性，并且尽可能多地使用 `record` 关键字。我经常在*数据传输对象 (DTO)* 上使用它来在层之间传递数据，因为它们不能发生改变，而且我可以轻松地强制执行不可变性。

#### 改进的模式匹配

模式匹配首次引入于 C# 6，此后不断发展。2019 年发布的 C# 8 带来了许多模式匹配的改进。Miguel Bernard 有一篇关于 C# 8 改进的优秀文章：[`https://blog.miguelbernard.com/pattern-matching-in-csharp/`](https://blog.miguelbernard.com/pattern-matching-in-csharp/)。如果你想了解 C# 8 特性的入门知识，可以在这里查看他的精彩系列文章：[`https://blog.miguelbernard.com/csharp-8-0-new-features/`](https://blog.miguelbernard.com/csharp-8-0-new-features/)。

C# 9 允许你使用关系模式，从而可以使用 `<`、`>`、`<=` 和 `>=`，并允许你使用逻辑运算符，例如 `and`、`or` 和 `not`——最棒的是它们可以组合使用！

清单 1-6 展示了一个根据 `Product` 对象的 `CategoryId` 属性选择的税率选择器。

```markdown
```
using System;
namespace CSharp9Demo
{
class Program
{
static void Main(string[] args)
{
var product = new Product { Name = "Food", CategoryId = 4 };
GetTax(product); // 返回 5
}
// 关系模式与逻辑模式组合
private static int GetTax(Product p) => p.CategoryId switch
{
0 or 1 => 0,
> 1 and  5,
> 20 => 15,
_ => 10
};
}
public class Product
{
public string Name { get; set; }
public int CategoryId { get; set; }
}
}
清单 1-6
使用 C# 9 改进的模式匹配的税率选择器
```

`not` 模式也出现了——你会看到 `not` 逻辑运算符也可以在 `if` 语句中使用（它也适用于三元语句）。清单 1-7 展示了一个基于对象类型 `ElectronicProduct`（它是 `Product` 的子对象）的折扣选择器。

```
using System;
namespace CSharp9Demo
{
class Program
{
static void Main(string[] args)
{
var product = new Product { Name = "Food", CategoryId = 4 };
GetDiscount(product); // 返回 25
GetDiscountTernary(product); // 返回 25
}
// Not 模式
private static int GetDiscount (Product p)
{
if (p is not ElectronicProduct)
return 25;
return 0;
}
private static int GetDiscountTernary (Product p) => p is not ElectronicProduct ? 25 : 0;
}
public class Product
{
public string Name { get; set; }
public int CategoryId { get; set; }
}
public class ElectronicProduct : Product
{
}
}
清单 1-7
使用 not 模式的折扣选择器
```

#### 改进的目标类型推断

通过 C# 9，微软改进了目标类型推断：“在 C# 9.0 中，一些以前不是目标类型的表达式现在可以受其上下文指导” `(`[`https://devblogs.microsoft.com/dotnet/welcome-to-c-9-0/#improved-target-typing`](https://devblogs.microsoft.com/dotnet/welcome-to-c-9-0/%2523improved-target-typing)`).`

现在你可以推断正在实例化的对象类型，这意味着你不必在 `new` 关键字的右侧编写对象类型。你不能将其与 `var` 关键字结合使用，但可以将其与条件语句结合使用。换句话说，你不能在等号两侧都推断类型。

清单 1-8 展示了在实例化 `Book` 和 `Headset` 类时省略类型，并使用条件运算符进行比较（在 C# 9 之前不允许）。两个示例都使用 `Product` 作为基类型。

```
namespace CSharp9Demo
{
class Program
{
static void Main(string[] args)
{
Book aBook = new ("gRPC", 1);
Headset headset = new ("Logitech", 2);
Product anotherProduct = aBook ?? headset;
}
}
public class Product
{
private string _name;
private int _categoryId;
public Product(string name, int categoryId)
{
_name = name;
_categoryId = categoryId;
}
}
public class Book : Product
{
}
public class Headset : Product
{
}
}
清单 1-8
Book 和 Headset 对象上的省略类型和条件运算符用法
```

#### 协变返回类型

C# 9 中最被低估的特性之一就是协变返回类型。通常，在 C# 中，当你继承一个类时，如果该方法被声明为 `abstract` 或 `virtual`，你可以重写它，但不能更改该方法的返回类型。C# 9 允许你这样做。除了重写虚方法或抽象方法之外，你现在可以返回父类中声明的初始类型的协变类型。

清单 1-9 展示了 `Book` 类中协变返回类型的用法，该类继承自 `Product` 抽象类。返回 `ProductOrder` 对象的抽象 `Order` 方法可以在 `Book` 类中被重写，返回一个继承自 `ProductOrder` 类的 `BookOrder` 对象。

```
public abstract class Product
{
protected string Name { get; }
protected int Id { get; }
protected Product(string name, int id)
{
Name = name;
Id = id;
}
public abstract ProductOrder Order(int quantity);
}
public class Book : Product
{
public string ISBN { get; }
public Book(string name, int categoryId, string Isbn) : base(name, categoryId)
{
ISBN = Isbn;
}
public override BookOrder Order(int quantity) => new BookOrder { Quantity = quantity, Product = this };
}
public class ProductOrder
{
public int Quantity { get; set; }
}
public class BookOrder : ProductOrder
{
public Book Product { get; set; }
}
清单 1-9
Book 类的 Order 方法上的协变返回类型用法
```

#### 静态匿名函数

在 C# 9 中，微软对匿名函数引入了一项重要改进，允许在其上使用 `static` 修饰符，从而带来了静态匿名函数！为什么？因为内存分配很重要！微软 DevBlogs 文章《剖析 C# 7 中的局部函数》解释了为什么 lambda 表达式会带来开销（`[`devblogs.microsoft.com/premier-developer/dissecting-the-local-functions-in-c-7/``](https://devblogs.microsoft.com/premier-developer/dissecting-the-local-functions-in-c-7/)）：

“如果你曾经从事过性能关键的应用程序开发，那么你就会知道匿名方法并不廉价：

*   委托调用的开销（非常小，但确实存在）。

*   如果 lambda 捕获了封闭方法的局部变量或参数，则会产生 2 次堆分配（一次用于闭包实例，另一次用于委托本身）。

*   如果 lambda 捕获了封闭实例状态，则会产生 1 次堆分配（仅委托分配）。

*   只有当 lambda 不捕获任何内容或捕获静态状态时，才会产生 0 次堆分配。”

清单 1-10 展示了匿名函数捕获的上下文私有属性 `_text`，这可能导致意外的内存分配后果。

```
using System;
namespace CSharp9Demo
{
class Program
{
private string _text = "{0} is a beautiful product !";
static void Main()
{
PromoteProduct(product => string.Format(this._text, "Surface book 3"));
}
private void PromoteProduct(Func func)
{
Console.WriteLine(func(country));
}
}
}
清单 1-10
上下文 _text 变量上意外内存分配的示例
```
```

## C# 9 修复与顶级语句

C# 9 修复了这个问题。清单 1-11 展示了通过在 `_text` 变量上应用 `const` 关键字，并在 lambda 表达式中添加 `static` 关键字来实现的修复。

```
using System;
namespace CSharp9Demo
{
    class Program
    {
        private const string _text = "{0} is a beautiful product !";
        static void Main()
        {
            PromoteProduct(static product => string.Format(this._text, "Surface book 3"));
        }
        private void PromoteProduct(Func<string, string> func)
        {
            Console.WriteLine(func(country));
        }
    }
}
清单 1-11
上下文 _text 变量上意外内存分配修复的示例
```

### 顶级语句

C# 9 引入了一个有趣且实用的特性：顶级语句。顶级语句是在其顶层编写程序的最简单方式。具体来说，在你的 .NET 5+ 应用程序中，你将能够编写一个更轻量的 `Program.cs` 文件。此特性允许你移除所有封闭的声明（`namespace` 声明、`Program` 类声明、`Main` 方法声明）。

一切工作方式相同（访问参数、进行异步调用、声明局部函数等）。清单 1-12 展示了 ASP.NET Core 5 中一个更轻量的 `Program.cs` 文件，其中应用程序命名空间名为 `CountryService.Web`。

```
using CountryService.Web;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Hosting;
CreateHostBuilder(args).Build().Run();
static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
        .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseStartup<Startup>();
        });
清单 1-12
ASP.NET Core 5 中的顶级语句
```

在 ASP.NET Core 5 之前，你需要像清单 1-13 所示那样编写 `Program.cs` 文件。

```
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Hosting;
namespace CountryService.Web
{
    public class Program
    {
        public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }
        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                });
    }
}
清单 1-13
ASP.NET Core 5 之前的 Program.cs 文件
```

在 C# 10 中，此特性得到了改进，使得 `Startup.cs` 文件不再必要，因为 `Program.cs` 文件本身已足够，我将在下一节中向你展示这一点。

### C# 10 简介

C# 10 是与 .NET 6 一起发布的主要新版本 C#，继 C# 9 之后，它带来了显著的变化，甚至可以说是 .NET 应用程序编码的真正突破。C# 10 包含以下最重要的特性：

*   全局 using
*   文件范围的命名空间
*   记录结构体
*   改进的顶级语句

#### 全局 using

C# 10 带来了一个吸引人的特性，它将简化和减轻你的 C# 文件：全局 using。什么是全局 using？它只是一种在单个 C# 项目中声明一次 `using` 语句的方式。通过这种方式，你可以创建一个单独的文件，并为你的项目全局声明所有需要的 `using` 语句。这极大地简化了你的代码，你不再需要在多个文件中重复 `using` 语句。要将 `using` 语句声明为全局，你需要像这样编写：

```
global using AssemblyToImport;
```

例如，如果你决定在一个文件中声明所有 using，它可以像清单 1-14 所示那样。我更喜欢将其命名为 `GlobalUsings.cs`，这很有意义，你会在本书的多个章节中看到这个约定。

```
global using System;
global using System.Threading.Tasks;
global using System.IO;
global using System.IO.Compression;
global using System.Collections.Generic;
global using System.Linq;
global using Microsoft.Data.SqlClient;
global using Microsoft.EntityFrameworkCore;
global using Microsoft.Extensions.Logging;
global using Microsoft.AspNetCore.Hosting;
global using Microsoft.AspNetCore.Builder;
global using Microsoft.AspNetCore.Http;
global using Microsoft.Extensions.DependencyInjection;
global using Microsoft.Extensions.Configuration;
清单 1-14
在同一个文件中声明所有必要的 using
```

很方便，不是吗？

#### 文件范围的命名空间

不过，为了继续简化代码，我建议你了解 C# 10 的另一个特性，本书中会经常提到它：文件范围的命名空间。在文件中声明的命名空间（不带大括号，但指令以分号结尾）将应用于同一文件中声明的所有元素。这很实用，而且能精简代码。但有一个限制：一个文件中只能声明一个命名空间。我很喜欢 C# 10 的这个新特性，相信你也会爱上它。清单 1-15 展示了一个文件范围命名空间的示例。`CountryModel` 类在另一个文件中定义。

```
namespace CountryService.gRPC.Mappers;
public static class CountryReplyMapper
{
    public static CountryReply ToReply(this CountryModel country)
    {
        if (country is null)
            return null;
        var countryReply = new CountryReply
        {
            Id = country.Id,
            Name = country.Name,
            Description = country.Description,
            Anthem = country.Anthem,
            CapitalCity = country.CapitalCity,
            FlagUri = country.FlagUri
        };
        countryReply.Languages.AddRange(country.Languages);
        return countryReply;
    }
}
清单 1-15
文件范围命名空间示例
```

结合全局 using 功能，文件范围的命名空间使得 C# 文件更具可读性。

#### 记录结构体

在 .NET 5 和 C# 9 中，`record` 关键字仅应用于类。从 .NET 6 和 C# 10 开始，`record` 关键字可以应用于 `struct`。为了避免混淆，将应用于类的 `record` 声明为 `public record class MyClass`，将应用于结构体的 `record` 声明为 `public record struct MyStruct`。如果省略 `class` 或 `struct` 关键字，则默认行为与记录类相同。记录结构体的工作方式与记录类类似（支持 with 表达式、相等性比较），但区别在于它是 `struct` 而非类，并且位置记录的工作方式不同：结构体上的位置记录*不会像记录类那样使记录不可变*。因为它是 `struct`，所以必须设置 `readonly` 关键字才能使*记录结构体*不可变。记录结构体的主要优势在于其读写性能高于普通结构体。这同样很有趣！

### 总结

在本章中，你了解了现代 .NET 的基础知识。你学习了它的起源，以及微软为何做出某些开发者选择。你还快速了解了 C# 10，并回顾了 C# 9 的内容，这些特性在本书中经常出现。下一章将简要介绍运行在 .NET 6 上的 ASP.NET Core 6。