# 1. WebAssembly 与 Blazor 简介

在 2018 年微软最有价值专家和区域总监峰会上，我第一次接触到 Blazor，当时由 Steve Sanderson 和 Daniel Roth 向我们介绍。我必须承认，我对 Blazor 感到非常兴奋！Blazor 是一个框架，允许你使用 C#构建单页应用，并允许你在浏览器中运行任何标准的.NET 库。在 Blazor 之前，构建 SPA 的选择是使用 JavaScript 的 Angular、React、Vue.js（以及其他），或者使用 TypeScript 等其他更高级的语言（最终仍会被编译成 JavaScript）。在本引言中，我们将探讨浏览器现在如何通过 WebAssembly 和 Blazor 在浏览器中运行.NET 程序集。

## 两强之争

想想看。浏览器是你计算机上的主要应用程序之一。你每天都在使用它。构建浏览器的公司非常清楚这一点，并竞相争取你使用他们的浏览器。在主流互联网初期，每个人都在使用网景浏览器，微软希望分得一杯羹，于是在 1995 年，他们构建了 Internet Explorer 1.0，作为 Windows 95 Plus! 套件的一部分发布。

### 第一次浏览器大战

新版本快速发布，浏览器开始增加诸如 `<blink>` 和 `<marquee>` 元素之类的新特性。这便是第一次浏览器大战的开端，它让人们（尤其是设计师）头疼不已，因为有些开发者正在制作带有闪烁和滚动控件的页面 ![../images/469993_3_En_1_Chapter/469993_3_En_1_Figf_HTML.gif](img/469993_3_En_1_Figf_HTML.gif)。但开发者同样因浏览器间的兼容性问题而焦头烂额。第一次浏览器大战的焦点在于谁能拥有比对手更强大的 HTML 能力。

不过，随着 HTML5 以及 Google Chrome、Microsoft Edge、Firefox、Safari、Opera 等现代浏览器的问世，这一切都已成过去。HTML5 不仅定义了一系列标准的 HTML 元素，还规定了这些元素应如何渲染，从而大大简化了构建在所有现代浏览器中表现一致的网站的工作。之后，在 1995 年，布兰登·艾克用十天时间写出了一个名为 `ECMAScript`（最初叫 LiveScript）的小型编程语言（什么！？）。由于它的语法与 Java 非常相似，很快就被称为 JavaScript。这里我将使用 JavaScript 这个名称，因为大多数人都是这么叫的。

JavaScript 和 Java 并没有亲缘关系。Java 和 JavaScript 之间的共同点，就像火腿和仓鼠一样多（我不知道是谁最先这么说的，但我很喜欢这个说法）。

艾克先生当时并未预见到这门语言会对现代 Web 乃至桌面应用开发产生多大的影响。1995 年，杰西·詹姆斯·加勒特撰写了一篇名为 Ajax（异步 JavaScript 和 XML）的白皮书，描述了一组技术，其中利用 JavaScript 从服务器加载数据，然后用这些数据更新浏览器的 HTML。这避免了整页刷新，使得客户端 Web 应用成为可能——这些应用完全用 JavaScript 编写，并在浏览器中运行。最早应用 Ajax 的公司之一是微软，他们构建了 Outlook Web Access (OWA)。OWA 是一个与 Outlook 桌面应用几乎一模一样的 Web 应用，证明了 Ajax 的强大。很快其他 Ajax 应用也开始涌现，而谷歌地图作为另一个里程碑式的应用，至今仍深植于我的记忆中。谷歌地图会异步下载地图数据，只需简单的鼠标交互就能缩放和平移地图。在谷歌地图之前，是由服务器负责渲染地图，浏览器则像下载普通图像一样从服务器下载位图来显示地图。

构建 Ajax 网站是一项浩大的工程，只有像微软和谷歌这样的大公司才负担得起。这种情况很快随着 jQuery 和 knockout.js 等 JavaScript 库的出现而改变（knockout 也是 Blazor 的作者史蒂夫·桑德森编写的！）。如今，我们使用 Angular、React 和 Vue.js 来构建丰富的 Web 应用。它们都使用 JavaScript 或更高级的语言（如 TypeScript），后者会被转译成 JavaScript。

`转译` 会将一种语言转换成另一种语言。这在 TypeScript 中非常流行，它为你提供了一种现代的高级类型化语言。由于在浏览器中运行需要 JavaScript，因此 TypeScript 会被“转译”成 JavaScript。

### 第二次浏览器大战

这又让我们回到了 JavaScript 和第二次浏览器大战。JavaScript 性能在现代浏览器中至关重要。Chrome、Edge、Firefox、Safari 和 Opera 相互竞争，试图用 V8、Chakra 之类听起来很酷的 JavaScript 引擎名称来说服用户他们的浏览器是最快的。这些引擎采用了最新的优化技巧，例如即时 (JIT) 编译——JavaScript 会被转换为本地代码，如图 1-1 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig1_HTML.jpg](img/469993_3_En_1_Fig1_HTML.jpg)

图 1-1 JavaScript 执行过程

这个过程需要大量工作，因为 JavaScript 需要下载到浏览器中，然后被解析、编译成字节码，再即时转换成本地代码。那么，如何才能让这个过程更快呢？

第二次浏览器大战的核心就是 JavaScript 性能。

## WebAssembly 简介

`WebAssembly` 让你可以在用户打开浏览器之前，就将解析和编译工作放到服务器端完成。使用 WebAssembly，你可以将代码编译成一种名为 `WASM`（WebAssembly 的缩写）的格式，然后由浏览器下载并即时编译成本地代码，如图 1-2 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig2_HTML.jpg](img/469993_3_En_1_Fig2_HTML.jpg)

图 1-2 WebAssembly 执行过程

打开你的浏览器，访问 [`https://earth.google.com`](https://earth.google.com)。你会进入用 WebAssembly 编写的谷歌地球应用，如图 1-3 所示。可以稍微体验一下，你会发现这个应用性能极佳，但初始加载需要相当长的时间，因为它需要下载整个 WASM 应用的代码。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig3_HTML.png](img/469993_3_En_1_Fig3_HTML.png)

图 1-3 WebAssembly 版谷歌地球

什么是 WebAssembly？来自官方网站 webassembly.org 的解释：

`WebAssembly`（缩写为 Wasm）是一种基于堆栈的虚拟机的二进制指令格式。Wasm 被设计为 C/C++/Rust 等高级语言的编译目标，支持在 Web 上部署客户端和服务器应用。

可见，WebAssembly 是一种针对浏览器执行而优化的新型二进制格式，它不是 JavaScript。它使用基于堆栈的虚拟机，就像 .NET 那样。有 C++ 和 Rust 等语言的编译器可以编译成 WASM。有些人已经把 C++ 应用编译成了 WASM，从而可以在浏览器中运行它们。甚至还有一个编译成 WASM 的 Windows 2000 操作系统（`https://bellard.org/jslinux/vm.html?url=https://bellard.org/jslinux/win2k.cfg&mem=192&graphic=1&w=1024&h=768`），你可以像图 1-4 那样玩扫雷了！

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig4_HTML.png](img/469993_3_En_1_Fig4_HTML.png)

图 1-4 在浏览器中运行的 Windows 2000

### 哪些浏览器支持 WebAssembly？

所有主流浏览器都支持 WebAssembly：Chrome、Edge、Safari、Opera、Firefox 及其移动版本。你可以访问 [`https://caniuse.com/?search=WASM`](https://caniuse.com/%253Fsearch%253DWASM) 自行验证支持情况，如图 1-5 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig5_HTML.jpg](img/469993_3_En_1_Fig5_HTML.jpg)

图 1-5 WebAssembly 支持情况

随着 WebAssembly 变得越来越重要，预计其他浏览器也会跟进，但不要指望 Internet Explorer 支持 WASM。

## WebAssembly 与 Mono

# Mono 与 Blazor

Mono 是 .NET CLI 规范的一个开源实现，这意味着 Mono 是一个用于运行 .NET 程序集的平台。Mono 被用于 Xamarin（现在称为多平台应用 UI，简称 MAUI）构建可在 Windows、Android 和 iOS 移动操作系统上运行的移动应用。你也可以使用它为 macOS、Linux、Tizen 等构建应用。Mono 还允许你在 Linux 上运行 .NET（这是它最初的目的），并且它是用 C++ 编写的。最后这一点很重要，因为我们之前看到你可以将 C++ 编译成 WebAssembly。实际情况是，Mono 团队决定尝试将 Mono 编译成 WebAssembly，并且他们成功了。有两种方法。一种是将你的 .NET 代码与 Mono 运行时一起编译成一个大的 WASM 应用。然而，这种方法耗时很长，因为你需要多个步骤才能将所有内容编译成 WASM，对于日常开发来说不太实用。另一种方法是将 Mono 运行时编译成 WASM，然后在浏览器中运行，它会像普通的 .NET 一样执行 .NET 中间语言。其巨大优势在于，你可以直接运行 .NET 程序集，而无需先将它们编译成 WASM。

这正是 Blazor 目前采用的方法。起初，Blazor 使用 Mono 运行时，但现在他们已经为 WebAssembly 构建了自己的 .NET Core 运行时。但 Blazor 并不是唯一采用此方法的方案。例如，还有 Ooui 项目，它允许你在浏览器中运行 Xamarin.Forms 应用。这种方法的缺点是它需要下载大量的 .NET 程序集。这个问题可以通过使用树摇算法来解决，该算法会从程序集中移除所有未使用的代码。我们将在第 [15] 章讨论这一点。

## 使用 Blazor 与浏览器交互

带有 .NET 运行时的 WebAssembly 允许你在浏览器中运行 .NET 代码。Steve Sanderson 利用它构建了 Blazor。Blazor 使用流行的 ASP.NET MVC 方法来构建在浏览器中运行的应用。MVC 使用 Razor 语法在服务器端生成 HTML。使用 Blazor，你可以构建 Razor 文件（Blazor = Browser + Razor），这些文件在浏览器内部执行，以动态生成网页。有了 Blazor，你不需要 JavaScript 就能构建 Web 应用，这对成千上万希望继续使用 C#（或 F#）的 .NET 开发者来说是个好消息。要使用某些浏览器特性，你仍然需要 JavaScript，这一点我们将在第 [10] 章讨论。

### 它是如何工作的？

让我们从清单 [1-1] 中的一个简单 Razor 文件开始，当你创建一个新的 Blazor 项目时，就可以找到它（我们将在本章后面进行此操作，现在还不需要输入任何内容）。

> 注意
>
> 每个代码示例都经过了格式化以提高可读性，有时会拆分不必要的行并使用较少的缩进。如何格式化你的代码由你自行决定。

```
@page "/counter"
Counter
Current count: @currentCount

Click me

@code {
private int currentCount = 0;
private void IncrementCount()
{
currentCount++;
}
}
清单 1-1
Counter Razor 文件
```

该文件被编译成一个 .NET 类（你将在本书后面了解具体方法），然后由 Blazor 引擎执行。执行的结果是一种称为渲染树的树状结构。渲染树随后被发送给 JavaScript，JavaScript 更新 DOM 以反映渲染树（创建、更新和移除 HTML 元素及属性）。清单 [1-1] 将生成 `h1`、`p`（其内容设置为 `currentCount` 的值）和 `button` 这些 HTML 元素。当你与页面交互时，例如点击按钮，这会触发按钮的点击事件，进而调用清单 [1-1] 中的 `IncrementCount` 方法。然后重新生成渲染树，并将所有变更再次发送给 JavaScript，由 JavaScript 更新 DOM。图 [1-6] 展示了这一过程。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig6_HTML.jpg](img/469993_3_En_1_Fig6_HTML.jpg)

*图 1-6* Blazor WebAssembly DOM 生成过程

这种模型非常灵活。它允许你构建渐进式 Web 应用，并且你的应用可以嵌入到 Electron 桌面应用中，Visual Studio Code 就是 Electron 应用的一个典型例子。

### Blazor Server

在 2018 年 8 月 7 日的 ASP.NET 社区例会（[`www.youtube.com/watch?v=7Eh_l7jEcCo`](http://www.youtube.com/watch%253Fv%253D7Eh_l7jEcCo)）上，Daniel Roth 介绍了一种新的 Blazor 执行模型，现在称为 Blazor Server。在这种模型中，你的 Blazor 站点在服务器上运行，从而为浏览器带来更小的下载量。

我们刚刚看到，Blazor WebAssembly 利用在浏览器中运行的 .NET 运行时构建渲染树，然后将其发送给 JavaScript 以更新 DOM。对于 Blazor Server，渲染树是在服务器上使用常规 .NET 构建的，然后通过 SignalR 序列化到浏览器（我们将在后面的章节中介绍 SignalR）。浏览器中的 JavaScript 随后反序列化渲染树以更新 DOM。这与 Blazor WebAssembly 模型非常相似。当你与站点交互时，事件被序列化回服务器，服务器执行 .NET 代码，更新渲染树，然后变更被序列化回浏览器。我在图 [1-7] 中展示了这一过程。最大的区别在于，不需要向浏览器发送 .NET 运行时和你的 Blazor 程序集。而且编程模型保持不变！你只需对代码进行少量修改，就可以在 Blazor 服务器端和 Blazor WebAssembly 之间切换。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig7_HTML.jpg](img/469993_3_En_1_Fig7_HTML.jpg)

*图 1-7* Blazor Server 运行时模型

### Blazor Server 的优缺点

Blazor Server 模型有一些优点，但也存在一些缺点。下面我们来讨论这些内容，以便你判断哪种模型更适合你的应用程序需求。

*   **下载量更小**：使用 Blazor Server 时，应用程序无需下载 `dotnet.wasm`（.NET 运行时）以及所有 .NET 程序集。浏览器只需下载一个用于建立与服务器之间 SignalR 连接的小型 JavaScript 库。这意味着应用程序启动速度会快得多，尤其是在较慢的网络连接下，但代价是需要持续保持与服务器的连接以交换小消息。

*   **开发过程**：Blazor WebAssembly 不支持所有现代调试功能，导致需要增加日志记录。由于你的 .NET 代码运行在服务器上，你可以使用常规的 .NET 调试器及其所有高级功能。你可以先使用服务器端模型构建 Blazor 应用程序，完成后通过切换托管模型来切换到客户端模型。

*   **.NET API**：由于 .NET 代码运行在服务器上，你可以使用所有在常规 ASP.NET Core MVC 应用程序中会用到的 .NET API，例如直接访问数据库。但请注意，这样做会使你无法快速将其转换为客户端应用程序。你可以通过编写服务类并使用依赖注入，根据组件所托管的环境注入不同的实现来限制这种影响。

*   **仅限在线**：在服务器上运行 Blazor 应用程序意味着你的用户必须始终能够访问服务器。这将导致应用程序无法在 Electron 中运行，也无法作为渐进式 Web 应用程序（PWA）运行。而且，如果浏览器与服务器之间的连接中断，应用程序将停止工作，用户可能会丢失部分工作成果。Blazor 会尝试在不丢失任何数据的情况下重新连接到服务器，因此大多数情况下用户不会丢失已完成的工作。

*   **服务器可扩展性**：所有 .NET 代码都在服务器上运行，因此如果你有成千上万的客户端，你的服务器将需要处理所有工作。不仅如此，Blazor 使用有状态模型，需要在服务器上跟踪每个用户的状态。因此，与可以使用无状态模型的 Blazor WebAssembly 相比，你的服务器将需要更多资源。

## 第一个 Blazor 项目

动手实践是最好的学习方式。你首先需要安装 Blazor 开发所需的必备条件，然后创建第一个 Blazor 项目，运行项目以查看其效果，最后检查项目的不同方面，从而对 Blazor 应用程序的开发方式有个“全局了解”。

注意

我从本书的第一版中学到了重要的一课：永远不要低估微软创新的速度！`Blazor Revealed` 第一版中的所有代码示例很快就失效了。由于本版基于 Blazor 的 RTM（发布到制造）版本，我认为这种情况不会再次发生。如果某些内容无法正常运行，只需参考本书附带的源码即可。我会持续更新这些源码。承诺！

本书的源代码可通过 Apress 的产品页面在 GitHub 上获取，网址为 [`www.apress.com/ISBN`](http://www.apress.com/ISBN)。

### 安装 Blazor 必备条件

使用 Blazor 需要安装一些必备条件，因此在本节中，你将安装开始所需的内容。

Blazor 运行在 `.NET` 之上，可以选择为你的项目提供 Web 服务器，用于提供在浏览器中运行的客户端文件，以及运行 Blazor 项目所需的任何服务器端 API。.NET（以前称为 .NET Core）是微软的跨平台解决方案，可在 Windows、Linux 和 OSX 上使用 .NET。

你可以在 [`www.microsoft.com/net/download`](http://www.microsoft.com/net/download) 找到安装文件。查找最新版本的 .NET SDK（至少需要 6.0 版）。按照安装说明，在 Windows、OSX 或 Linux 上将其安装到你的计算机中。

安装完成后，打开一个新的命令提示符并输入以下命令来验证安装：

```
dotnet --version
```

输出应表明你已安装正确的版本。版本号应至少为 6.0。

如果命令输出显示的是较旧版本，你需要下载并安装更新版本的 .NET SDK。这些版本可以并存，因此不会破坏你其他的 .NET 项目。

### 使用 Visual Studio

对于使用 Windows 的用户，`Visual Studio`（从现在起，我将 Visual Studio 简称为 `VS`）是本书中将使用的集成开发环境（IDE）之一。如果你使用 OSX 或 Linux，可以使用 Visual Studio Code；而 OSX 用户可能更喜欢使用 Visual Studio for Mac。使用其中任何一个，你都可以在同一个应用程序中编辑代码、编译代码并运行代码。代码示例也是相同的。

如果你想使用 Visual Studio，请从 [`www.visualstudio.com/downloads/`](http://www.visualstudio.com/downloads/) 下载最新版本的 Visual Studio。Community 版是免费的，并且应该允许你完成本书中的所有操作。

运行安装程序，并确保安装了 ASP.NET 和 Web 开发工作负载，如图 [1-8]（#Fig8） 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig8_HTML.jpg](img/469993_3_En_1_Fig8_HTML.jpg)

图 1-8

Visual Studio 安装程序工作负载选择

安装完成后，从“开始”菜单运行 Visual Studio。然后打开“帮助”菜单并选择“关于 Microsoft Visual Studio”。“关于 Microsoft Visual Studio”对话框窗口应显示至少 17.0.0 版本，如图 [1-9]（#Fig9） 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig9_HTML.jpg](img/469993_3_En_1_Fig9_HTML.jpg)

图 1-9

关于 Microsoft Visual Studio

### 使用 Visual Studio Code

`Visual Studio Code`（`VSC`）是一个免费的、现代的、跨平台的开发环境，具有集成编辑器、git 源代码控制和调试器。该环境拥有大量的扩展，允许你直接从 VSC 使用各种语言和工具。因此，如果你无法使用 Visual Studio（因为你在运行非 Windows 操作系统，或者你不想使用 Visual Studio），请使用 VSC。

从 [`www.visualstudio.com/`](http://www.visualstudio.com/) 安装 VSC。使用默认设置安装。

安装后，你应该为 Code 安装几个扩展，特别是 C# 扩展。启动 Code，在左侧选择“扩展”选项卡，如图 [1-10]（#Fig10） 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig10_HTML.jpg](img/469993_3_En_1_Fig10_HTML.jpg)

图 1-10

Visual Studio Code 扩展选项卡

你可以搜索扩展，从 C# 开始，它是图 [1-11]（#Fig11） 中的第一个扩展。此扩展将为你提供 C# 编程语言和 .NET 程序集的 IntelliSense 和调试功能。你可能会看到列出的版本更新一些，请选择最新的。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig11_HTML.jpg](img/469993_3_En_1_Fig11_HTML.jpg)

图 1-11

Visual Studio Code 的 C# 扩展

单击“安装”。

### 了解适用于 VS/Code 的 Blazor 模板

在本书中，我们将创建多个不同的 Blazor 项目。借助 .NET Core，我们可以使用 `命令行界面`（`CLI`）来创建各种类型的项目，包括 Blazor WebAssembly 和 Blazor Server。

让我们从查看已安装的模板开始；你可以使用以下 CLI 命令列出所有已安装的模板。你可以在命令提示符或 VSC 终端中执行该命令。

```
dotnet new --list
```

你将看到四列。第一列显示模板的描述，第二列显示模板名称，第三列列出该模板可用的编程语言，最后一列显示标签（即模板的一种分组名称）。其中值得关注的有：

```
Template Name                                 Short Name
--------------------------------------------  -------------------
Blazor Server App                             blazorserver
Blazor WebAssembly App                        blazorwasm
Class Library                                 classlib
Razor Class Library                           razorclasslib
Razor Component                               razorcomponent
xUnit Test Project                            xunit
```

对于 Blazor 项目，你有多种选择。你可以创建一个不需要服务器端代码的独立 Blazor 项目（使用 `blazorwasm` 模板）。这类项目称为 Blazor WebAssembly，其优点是可以直接部署到任何充当文件服务器的 Web 服务器上，让浏览器像下载普通网站一样下载你的站点。我们将在后面的章节中讨论部署。

或者，你可以创建一个包含客户端、服务器和共享代码的托管项目（添加 `--hosted` 选项）。这种 Blazor WebAssembly 项目需要托管在支持 .NET Core 的环境中，因为你也需要在服务器上执行代码（例如从数据库检索数据）。

第三种选择是在服务器上运行所有 Blazor 代码（使用 `blazorserver` 模板）。在这种情况下，浏览器将使用 SignalR 连接从服务器接收 UI 更新，并将用户交互发送回服务器进行处理。

在本书中，我们大部分时间会使用第二种选项（托管在 ASP.NET MVC Core 上的 Blazor WebAssembly），但你在本书中学到的概念对于所有三种选项都是相同的。你甚至可以同时为 Blazor WebAssembly 和 Blazor Server 进行开发！为什么？因为 Blazor WebAssembly 的调试支持有限，所以你可以使用你所熟悉和喜爱的所有调试器功能，通过 Blazor Server 进行开发。但你也可以用 Blazor WebAssembly 测试所有内容，确保以后一切都能在浏览器中运行。这是我喜欢的工作方式。不过，要实现这一点，你需要先积累一些 Blazor 经验，所以请继续阅读。

### 使用 `Dotnet CLI` 生成项目

# 使用 dotnet CLI 生成项目

要使用 `dotnet` CLI 生成项目（该方法适用于任何机器），首先打开命令行，将当前目录切换到你想创建项目的位置。然后执行以下命令来创建一个新的 Blazor WebAssembly 项目。`dotnet` 是命令行工具，`new` 是指令，模板为 `blazorwasm`。`--hosted` 选项也会生成服务器项目。最后，我们指示它在 `MyFirstBlazor` 目录中生成所有内容。

```
dotnet new blazorwasm --hosted -o MyFirstBlazor
```

该命令会花费一些时间，因为它会从 Internet 下载一批 NuGet 包。命令完成后，你可以使用以下命令生成项目：

```
cd MyFirstBlazor
dotnet build
```

这应该能够成功生成，且没有错误。

现在，我们可以使用命令行运行项目：

```
cd MyFirstBlazor/Server
dotnet run
```

你将看到一些输出，包括 Blazor 应用程序的 URL：

```
Building...
info: Microsoft.Hosting.Lifetime[14]
Now listening on: https://localhost:5001
info: Microsoft.Hosting.Lifetime[14]
Now listening on: http://localhost:5000
info: Microsoft.Hosting.Lifetime[0]
Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
Content root path: C:\Code\GitHub\Microsoft.Blazor.3rd\Ch01\MyFirstBlazor
```

在浏览器中打开此地址（此处为 `https://localhost:5001`），你就可以开始体验了！

## 使用 Visual Studio 生成项目

启动 Visual Studio，然后选择“创建新项目”。

在搜索框中键入 Blazor，然后选择“Blazor WebAssembly 应用”项目模板，如图 [1-12] 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig12_HTML.jpg](img/469993_3_En_1_Fig12_HTML.jpg)

图 1-12 Visual Studio 新建项目对话框

单击“下一步”。

将项目命名为 `MyFirstBlazor`，选择项目生成的位置，然后单击“下一步”。

在下一个屏幕上，你可以选择要使用的框架。选择最新版本（撰写本文时为 .NET 6.0），将“身份验证类型”保留为“无”，勾选“ASP.NET Core 托管”复选框，然后单击“创建”。示例如图 [1-13] 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig13_HTML.jpg](img/469993_3_En_1_Fig13_HTML.jpg)

图 1-13 新建 ASP.NET Core Web 应用程序

等待 Visual Studio 完成操作。然后按 `F5` 生成并运行解决方案。稍等片刻，浏览器将打开并显示 Blazor 应用程序。

## 使用 Visual Studio Code 运行 Blazor

按照我们使用 CLI 的方式创建项目后，用 VSC 打开解决方案所在的文件夹（其中包含 `MyFirstBlazor.sln` 文件）。你可以通过命令提示符执行以下操作：

```
code .
```

或者，你可以打开 VSC，然后选择“文件”➤“打开文件夹…”。

当 Code 加载完所有内容后（请耐心等待），它会弹出一个问题，如图 [1-14] 所示。回答“是”。这将添加一个名为 `.vscode` 的文件夹，其中包含用于支持从 Code 中生成和运行项目的配置文件。如果你已经有一个 `.vscode` 文件夹（例如，因为你复制了一个现有项目），则不会出现此问题。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig14_HTML.jpg](img/469993_3_En_1_Fig14_HTML.jpg)

图 1-14 Code 询问是否添加生成和调试资产

得益于与 Visual Studio Code 的集成，你只需按 `F5` 即可生成并运行项目。

> **注意**
> VSC 现在使用工作区信任功能，可能会弹出一个对话框，询问你是否信任项目的作者。在打开提供的代码下载文件时，你很可能会遇到这种情况。

# 运行生成的项目

按 `F5` 或 `Ctrl-F5`（不启动调试器）运行（这适用于 VS 和 VSC）。你的默认浏览器会打开并显示主页，如图 1-15 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig15_HTML.jpg](img/469993_3_En_1_Fig15_HTML.jpg)

图 1-15 你的第一个应用——主页屏幕

这个生成的单页应用（SPA）左侧有一个导航菜单，允许你在不同页面之间跳转。右侧会显示选中的组件；在图 1-15 中，展示的是 `Index` 组件。右上角有一个关于链接，指向 [`https://blazor.net/`](https://blazor.net/%2520)，这是 Blazor 的官方文档网站。

`Index` 组件展示了经典的“Hello, world!”示例，其中还包含一个调查组件，你可以点击它来填写一份调查问卷（这是一个真实的调查，请让微软知道你喜爱 Blazor！）。`SurveyPrompt` 是自定义 Blazor 组件的第一个示例。我们将在第 3 章和第 4 章中讨论如何构建类似 `SurveyPrompt` 的组件。

在导航菜单中，点击 `Counter` 链接。这会打开一个简单的屏幕，上面有一个数字和一个按钮，如图 1-16 所示。点击按钮会使计数器递增。试试看！

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig16_HTML.jpg](img/469993_3_En_1_Fig16_HTML.jpg)

图 1-16 你的第一个应用——计数器屏幕

在导航菜单中，点击 `Fetch data` 链接。在这里你可以看到（随机且虚假的）天气预报，如图 1-17 所示。这份预报是在客户端请求时由服务器生成的。这一点非常重要，因为客户端（运行在浏览器中）无法直接访问数据库中的数据，所以很多时候你需要一个能够访问数据库和其他数据存储的服务器。当然，如果是 Blazor Server 应用程序，你可以直接访问数据库，因为你是运行在服务器上的。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig17_HTML.jpg](img/469993_3_En_1_Fig17_HTML.jpg)

图 1-17 你的第一个应用——获取数据屏幕

# 检查项目各部分

能够摆弄这些页面固然很好，但让我们来看看这一切是如何运作的。我们将从托管 Blazor 网站的服务器项目开始，然后查看包含服务器和客户端共用类的共享项目，最后检查作为实际 Blazor 实现的客户端项目。

Visual Studio、Visual Studio Code 和 Visual Studio for Mac 使用解决方案文件来对组成应用程序的项目进行分组。因此，一个典型的 Blazor WebAssembly 项目包含服务器、客户端和共享项目，它们被分组到一个解决方案中。这简化了构建过程，因为解决方案可以让工具确定编译顺序。嘿，你甚至可以在 Visual Studio、VS for Mac 和 VSC 之间切换，因为它们都使用相同的项目和解决方案文件！

## 服务器项目

Web 应用程序是一堆由浏览器从服务器下载的文件。服务器的职责就是根据请求向浏览器提供这些文件。有大量现成的服务器可供选择，例如 Windows 上的 *IIS* 或 Linux 上的 *Apache*。ASP.NET Core 有一个内置的服务器，称为 *Kestrel*，你使用 `--hosted` 选项生成的就是它，然后你可以在 Windows、Linux 或 OSX 上运行它。这是开发期间的首选方案。

本书的主题是 Blazor，因此我们不打算详细讨论生成的服务器项目的所有细节（微软在 [`https://docs.microsoft.com/aspnet/core`](https://docs.microsoft.com/aspnet/core) 提供了非常全面的 .NET Core 文档），但我想向你展示一个重要内容。在服务器项目（`MyFirstBlazor.Server`）中，找到 `Program.cs`。打开该文件并滚动到 `Configure` 部分（查找注释），如代码清单 1-2 所示。

```csharp
// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseWebAssemblyDebugging();
}
else
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}
app.UseHttpsRedirection();
app.UseBlazorFrameworkFiles();
app.UseStaticFiles();
app.UseRouting();
app.MapRazorPages();
app.MapControllers();
app.MapFallbackToFile("index.html");
```

代码清单 1-2 服务器项目的 `Program` 类

`Configure` 部分负责安装`中间件`。`中间件`是一些小的 .NET 组件，每个组件都有明确的职责。当你输入一个 URL 时，浏览器会向服务器发送 HTTP 请求，服务器再按列出的顺序将其传递给中间件组件。其中一些会接收请求并返回响应，另一些则会接收响应并对其进行处理。请看代码清单 1-3 中的第一行。

```csharp
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseWebAssemblyDebugging();
}
else
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}
```

代码清单 1-3 `UseDeveloperExceptionPage` 中间件

当服务器遇到未捕获的异常时，你希望看到详细的错误页面吗？`UseDeveloperExceptionPage` 方法会安装一些错误处理中间件来处理这件事。当然，在生产环境中你不需要它（你应该正确处理所有异常），因此该中间件仅在开发环境下运行。服务器如何知道你是运行在开发环境还是发布环境？你在这里看到的 `if` 语句检查一个名为 `ASPNETCORE_ENVIRONMENT` 的环境变量，如果该环境变量被设置为 `Development`，它就知道你正在开发模式下运行。

打开服务器项目 `Properties` 文件夹中的 `launchSettings.json` 文件，如代码清单 1-4 所示。查看 `MyFirstBlazor.Server` 配置文件。该配置文件中的一项设置将此环境变量设置为 `Development`，这是在编写 Blazor 应用程序时的正确选择。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:39361",
      "sslPort": 44358
    }
  },
  "profiles": {
    "MyFirstBlazor.Server": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}",
      "applicationUrl": "https://localhost:5001;http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

代码清单 1-4 `launchSettings.json` 文件

Blazor 引导过程需要一批特殊文件，尤其是 `dotnet.wasm`（`dotnet.wasm` 是编译为 WebAssembly 的 .NET 运行时）。这些文件由 Blazor 中间件提供，而该中间件通过 `UseBlazorFrameworkFiles` 指令安装。本章后面你会了解到原因。

再看代码清单 1-2 的末尾。这里安装了另一个重要的中间件。`MapFallbackToFile("index.html")` 会返回 `index.html` 文件，该文件负责加载你的 Blazor 应用程序所需的一切内容。

## 使用共享项目

`FetchData` 组件从服务器下载天气信息。这类请求将由 MVC 中间件（`MapControllers`）处理。我们将在第 [6] 章中更详细地讨论这一点。

需要详细描述天气数据的结构（计算机是挑剔的），在传统项目中，你需要描述两次该模型的结构：一次为客户端，一次为服务器，因为客户端和服务器使用不同的语言——服务器端用 C#，客户端用 JavaScript。但 Blazor 不一样！在 Blazor 中，客户端和服务器都使用 C#，因此我们可以只描述一次模型，并在客户端和服务器之间共享，如清单 [1-5] 所示。如你所见，这是一个简单的 C# 类，在其他类型的项目中也很常见。

```csharp
namespace MyFirstBlazor.Shared;
public class WeatherForecast
{
    public DateTime Date { get; set; }
    public int TemperatureC { get; set; }
    public string? Summary { get; set; }
    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

代码清单 1-5 共享的 `WeatherForecast` 类

### 了解客户端 Blazor 项目

打开客户端项目的 `wwwroot` 文件夹，找到 `index.html`。该文件的内容应如清单 [1-6] 所示。老实说，这看起来基本上就是一个普通的 HTML 页面。但仔细查看，你会发现一个带有 `id` 为 `app` 的 `div` 标签。这里将放置你的 Blazor 应用程序。

```html
<div id="app">Loading...</div>
```

在此之后，还有另一个 `div`；它用于在 Blazor 应用程序出现未捕获的异常时显示错误信息。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Figa_HTML.gif](img/469993_3_En_1_Figa_HTML.gif)

你还会在末尾附近找到一个 `<script>` 元素。该脚本将通过下载 `dotnet.wasm` 来安装 Blazor。稍后我们将更详细地介绍这一点。

代码清单 1-6 `index.html` 文件

![../images/469993_3_En_1_Chapter/469993_3_En_1_Figb_HTML.gif](img/469993_3_En_1_Figb_HTML.gif)

![../images/469993_3_En_1_Chapter/469993_3_En_1_Figc_HTML.gif](img/469993_3_En_1_Figc_HTML.gif)

从`MyFirstBlazor.Client`项目中打开`Program.cs`，如清单 [1-7] 所示。在这里，你看到`App`组件与`index.html`中的`app` `div`相关联。字符串`#app`是一个CSS选择器，用于找到那个`div`，Blazor运行时会将其替换为`App`组件的渲染树。

```csharp
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using MyFirstBlazor.Client;
var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add("#app");
builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });
await builder.Build().RunAsync();
```

**清单 1-7** Main 方法

```csharp
builder.RootComponents.Add("#app");
```

`App`组件的主要工作是安装`Router`组件，如清单 [1-8] 所示。你可以在客户端项目的`App.razor`文件中找到这段代码。路由器负责根据浏览器中的URL加载Blazor组件。当找不到路由时，它会显示`<NotFound>`内容，目前是一个简单的“未找到”消息。例如，如果你浏览到`/` URL，路由器将查找具有匹配`@page`指令的组件。

```html
<NotFound>
    <h2>Sorry, there's nothing at this address.</h2>
</NotFound>
```

**清单 1-8** App 组件

在我们当前的`MyFirstBlazor`项目中，这将匹配`Index`组件，你可以在`Pages`文件夹下的`Index.razor`文件中找到它。该组件具有匹配的`@page "/"`指令，因此路由器会为`/` URL显示它。该组件显示Hello World消息和调查链接，如清单 [1-9] 所示。

```html
@page "/"
<h1>Hello, world!</h1>
Welcome to your new app.
```

**清单 1-9** Index 组件

## 布局组件

查看图 [1-15]、[1-16] 和 [1-17]。它们都有相同的菜单。这个菜单在所有Blazor组件之间共享，被称为布局组件。我们将在第 [9] 章中讨论布局组件。但是Blazor如何知道哪个组件是布局组件？再看一下清单 [1-8]。当找到路由时，它会使用一个名为`MainLayout`的默认布局组件。在我们的项目中，布局组件可以在`Shared`文件夹下的`MainLayout.razor`中找到，我将其列在清单 [1-10] 中。

```html
@inherits LayoutComponentBase
<div>
    <h1>About</h1>
    @Body
</div>
```

**清单 1-10** MainLayout 组件

该组件包含一个`div` HTML元素，其中嵌套了两个`div`。第一个嵌套的`div`带有`sidebar`类，内含一个Blazor组件：`NavMenu`。导航菜单正是在这里定义的。侧边栏会显示一个菜单，允许你在“主页”、“计数器”和“获取数据”之间导航。我们将在第 9 章更详细地探讨导航和路由。下一个嵌套的`div`带有`main`类，它包含两个部分。第一部分是你每个页面上都能看到的“关于”链接。第二部分包含`@Body`；所选页面将显示在此处。例如，当你在导航菜单中单击“计数器”链接时，`@Body`将被替换为`Counter`组件。目前就介绍这么多，本书后续会逐一解释每个部分。

## 调试客户端 Blazor

当然，在构建Blazor应用的过程中，你会时不时遇到意外的行为。使用Visual Studio或VS Code调试Blazor Server项目，就像调试任何.NET项目一样。但对于Blazor WebAssembly，你的代码将在浏览器中运行。你会欣喜地发现，VS/VSC调试器虽然功能有限，但可以与Blazor配合使用。你可以在代码中设置断点、单步执行代码，并观察`bool`、`int`和`string`等简单类型的变量值。在撰写本文时，Blazor WebAssembly的调试仅适用于Chrome或Edge（两者都是基于Chromium的浏览器）。

### 使用 Visual Studio 调试

要启用Visual Studio调试，请打开你将用作启动项目的项目中的`launchSettings.json`文件。对于托管的Blazor WebAssembly应用，这通常是服务器项目。你需要在此文件中设置`inspectUri`属性，如清单 1-11 所示（模板通常会自动为你配置此属性）。此属性使IDE能够检测到这是一个Blazor WebAssembly应用，并指示脚本调试基础结构通过Blazor的调试代理连接到浏览器。

```
"MyFirstBlazor.Server": {
  "commandName": "Project",
  "dotnetRunMessages": true,
  "launchBrowser": true,
  "inspectUri": "{wsProtocol}://{url.hostname}:{url.port}/_framework/debug/ws-proxy?browser={browserInspectUri}",
  "applicationUrl": "https://localhost:5001;http://localhost:5000",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development"
  }
},
```

清单 1-11 – 用于调试的`launchSettings.json`文件（节选）

现在，在VS中按F5键，通过调试器运行你的应用程序。请耐心等待，你的Blazor站点将开始运行（在Edge或Chrome中！）。然后你可以在代码中设置断点，例如在Counter组件的`IncrementCount`方法上，如图 1-18 的第 17 行。只需单击代码左侧的灰色区域（也称为装订线），会出现一个红点，表示调试器将在此代码处停止。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig18_HTML.jpg](img/469993_3_En_1_Fig18_HTML.jpg)

图 1-18 – 在`IncrementCount`方法中设置断点

返回到你的Blazor应用程序，然后单击Counter的“Click Me”按钮。调试器应在`IncrementCount`方法处停止。现在你可以在“局部变量”窗口中检查简单变量的内容，如图 1-19 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig19_HTML.jpg](img/469993_3_En_1_Fig19_HTML.jpg)

图 1-19 – 使用局部变量调试窗口检查简单变量

### 使用 Visual Studio Code 调试

启动VSC。确保你已安装`Microsoft.AspNetCore.Razor.VSCode.BlazorWasmDebuggingExtension`调试扩展，如图 1-20 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig20_HTML.jpg](img/469993_3_En_1_Fig20_HTML.jpg)

图 1-20 – Blazor WASM 调试扩展

你还必须确保已启用JavaScript预览调试器（在你阅读本书时，它可能不再是预览功能）。你可以在VSC设置中找到此设置，如图 1-21 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig21_HTML.jpg](img/469993_3_En_1_Fig21_HTML.jpg)

图 1-21 – 启用 JavaScript 预览调试器

打开包含解决方案文件的文件夹。如果是第一次用VSC打开此文件夹，请耐心等待，稍后会弹出图 1-14 的提示。选择“是”。另外，请确保清单 1-11 的设置与Visual Studio一样正确（这实际上与你的IDE无关）。

现在，在 VSC 中按 F5 键，通过调试器运行你的应用程序。请耐心等待，你的 Blazor 站点将开始运行（在 Chrome 中！）。然后你可以在代码中设置断点，例如在 Counter 组件的 `IncrementCount` 方法上，如图 1-22 的第 16 行。只需单击代码左侧的区域（也称为装订线），会出现一个红点，表示调试器将在此代码处停止。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig22_HTML.jpg](img/469993_3_En_1_Fig22_HTML.jpg)

图 1-22 – 在 VSC 中添加断点

返回到你的 Blazor 应用程序，然后单击 Counter 的“Click Me”按钮。调试器应在 `IncrementCount` 方法处停止。现在你可以在“局部变量”窗口中检查简单变量的内容，如图 1-23 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig23_HTML.jpg](img/469993_3_En_1_Fig23_HTML.jpg)

图 1-23 – 在 VSC 中检查变量

## 使用热重载开发

.NET Core 6.0 引入了一个非常实用的功能，称为*热重载*。它允许你在应用程序运行时更改代码和标记。一旦你做出更改，你的应用程序就会更新（热重载），甚至会保留应用程序的现有状态。

### 使用 .NET CLI 进行热重载

让我们开始使用命令行界面进行热重载。打开命令提示符，将目录更改为 `MyFirstBlazor` 服务器项目，然后运行

```
dotnet watch
```

这将启动服务器项目（它托管着 Blazor WebAssembly 项目），浏览器也应随之打开你的应用程序。

```
watch : 热重载已启用。有关支持的编辑列表，请参阅 https://aka.ms/dotnet/hot-reload。按“Ctrl + Shift + R”重新启动。
```

打开 Counter 组件，然后递增计数器几次。现在对 Counter 组件进行更改，例如清单 1-12 所示。

```
My First Counter
```

清单 1-12 – 一个简单的更改

一旦你做出更改，浏览器将自行更新，并保留当前计数！

你还可以更改代码，例如清单 1-13 所示。

```
private void IncrementCount()
{
    currentCount += 3;
}
```

清单 1-13 – 另一个简单的更改

保存。单击“Increment”按钮将不再给计数器加 3。如果你希望重新启动，请返回命令行并按 `Ctrl-Shift-R`。

### 使用 Visual Studio 进行热重载

在撰写本章时，热重载尚不适用于 Visual Studio 中的 Blazor WebAssembly 应用程序。但当你阅读本章时，它应该已经可以工作了。

## Blazor WASM 引导过程

在代码清单 1-14 的底部，你会找到负责在浏览器中引导 Blazor 的 `<script>` 元素。下面我们来详细看看这个过程。

***代码清单 1-14.*** index.html 文件

![../images/469993_3_En_1_Chapter/469993_3_En_1_Figd_HTML.gif](img/469993_3_En_1_Figd_HTML.gif)![../images/469993_3_En_1_Chapter/469993_3_En_1_Fige_HTML.gif](img/469993_3_En_1_Fige_HTML.gif)

运行 Blazor 应用程序。打开浏览器的开发者工具（大多数浏览器在按下 `F12` 时会打开开发者工具）。我们来看一下网络层发生了什么。

> **注意**：在所有截图中，我将使用 Edge 浏览器，它与 Chrome 非常相似。如果你更喜欢使用其他浏览器，请随意，因为所有现代桌面浏览器都支持调试。

首先，打开浏览器调试器的“Application”选项卡，然后按图 1-24 所示点击“Clear site data”按钮。这将清除浏览器的缓存，让你更清楚地了解当用户首次访问 Blazor WebAssembly 应用程序时会发生什么。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig24_HTML.jpg](img/469993_3_En_1_Fig24_HTML.jpg)

*图 1-24 清除浏览器存储*

现在打开浏览器调试器的“Network”选项卡。刷新浏览器（清空缓存并强制刷新），查看如图 1-25 所示从服务器下载了哪些内容。首先，你会看到 `index.html`（显示为 localhost）被下载，它进而下载 `bootstrap.min.css` 和 `app.css`，然后是 `blazor.webassembly.js`。稍往下看，你会看到 `blazor.boot.js` 被下载，接着它会下载 `dotnet.wasm`。这就是编译后能在 WebAssembly 上运行的 .NET Core 运行时！

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig25_HTML.jpg](img/469993_3_En_1_Fig25_HTML.jpg)

*图 1-25 使用网络日志检查引导过程*

现在 .NET 运行时正在运行，你会看到（往下滚动？）`MyFirstBlazor.Client.dll` 被下载，随后是其所有依赖项，包括 `mscorlib.dll` 和 `system.dll`。这些文件包含 .NET 库，其中包含用于执行各种操作的类（如 `string`），它们与你在服务器端使用的库相同。这非常强大，因为你可以重用你自己或他人以前构建的现有 .NET 库！

在“Network”选项卡的底部，你会看到如图 1-26 所示的总下载大小。将近 10 MB！这是因为我们使用的是空缓存；下一次下载时，如图 1-27 所示，总下载量会小得多，因为现在 Blazor 可以从缓存中获取大部分文件。我们将在第 15 章中讨论如何减少生产应用程序的完整下载大小。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig27_HTML.jpg](img/469993_3_En_1_Fig27_HTML.jpg)

*图 1-27 缓存填充后的总下载大小*

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig26_HTML.jpg](img/469993_3_En_1_Fig26_HTML.jpg)

*图 1-26 空缓存时的总下载大小*

现在让我们将其与 Blazor Server 进行比较。

## Blazor Server 引导过程

让我们看一下 Blazor Server 项目的引导过程。

打开命令行并运行以下命令，该命令将创建一个新的 Blazor Server 项目和解决方案：

```
dotnet new blazorserver -o BlazorServerBootstrap
```

现在我们可以构建并运行此应用程序：

```
cd .\BlazorServerBootstrap\
dotnet run
```

如果你遇到如下错误行，则表示另一个项目仍在运行。请先停止该项目，然后重试。

```
Failed to bind to address https://127.0.0.1:5001: address already in use
```

打开浏览器，然后转到 `https://localhost:5001`。应该会显示 Blazor 应用程序。现在在“Network”选项卡中打开浏览器调试器，禁用缓存（在“Network”选项卡上，有一个用于禁用缓存的复选框），然后刷新页面。比较图 1-28 中下载的内容。如你所见，总下载大小要小得多，从而使页面加载更快。你还可以看到服务器和浏览器之间打开了一个 WebSocket，允许 Blazor 运行时交换 UI 更改和事件。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig28_HTML.jpg](img/469993_3_En_1_Fig28_HTML.jpg)

*图 1-28 查看服务端 Blazor 网络活动*

现在单击导航菜单中的“Counter”链接，并在网络调试器选项卡中选择 websocket 链接。每次单击时，你都会看到出现一些 SignalR 消息，如图 1-29 所示。这些二进制消息都很小，因为只有更改以这种方式传输。例如，当你单击“Counter”组件中的“Increment”按钮时，浏览器只需更新浏览器中的数字。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig29_HTML.png](img/469993_3_En_1_Fig29_HTML.png)

*图 1-29 SignalR 消息*

## 可为空的引用类型

在整本书中，我将使用带有一些最新功能的现代 C#。但有一个 C# 功能我现在想讨论一下。每个开发人员时不时都会遇到 `NullReferenceException`，这确实是一个错误，因为你总是可以避免它。如果编译器可以在这方面帮助你，并警告你可能的 `NullReferenceException` 呢？这就是“可为空的引用类型”这一节的内容。

### 致歉

空指针是谁发明的？是 Tony Hoare，他在 2009 年为此道歉，并将其称为他十亿美元的错误（[`www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/`](http://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/)）：

*我称它为我十亿美元的错误。那是在 1965 年，我发明了空引用。当时，我正在为面向对象语言（ALGOL W）设计第一个全面的引用类型系统。我的目标是确保所有引用的使用都是绝对安全的，并由编译器自动执行检查。但我无法抗拒加入空引用的诱惑，因为它实现起来太容易了。这导致了无数的错误、漏洞和系统崩溃，在过去的四十年里可能造成了十亿美元的损失和损害。*

许多面向对象编程语言仍然使用 `null` 指针，C# 也不例外。有些语言甚至以不同的方式处理 `null`。例如，在 Objective-C 中，当一个指针为 `null` 时，编译器不会调用它的方法。而且它会静默地这样做！当然，你不会得到 `NullReferenceException`，但它会跳过重要的功能。

### 在 C# 中使用 Null

让我们从基础开始。在 .NET 中，有两种不同类型：引用类型和值类型。引用类型使用引用指向对象，而值类型保存对象的值。因此，值类型不能为 null。但在数据库中，你可以有一个保存数字（值类型）的列，该列可以为空。那么如何在 C# 中表示这一点呢？为此，我们可以在类型后添加问号来表示可为空的值类型，如代码清单 1-15 所示。

```csharp
int? i = null;
```

*代码清单 1-15* 可为空的值类型

如今在 C# 中，我们可以指示编译器以相同方式处理引用类型，这意味着当我们将 `null` 值赋给引用类型（除非在该类型后添加问号）时会收到警告。清单 1-16 展示了这两种情况。

```csharp
// 无警告
string? canBeNull = null;

// 警告：
// 将 null 文本或可能的 null 值转换为不可为 null 的类型
string cannotBeNull = null;
```

*清单 1-16* 可为 null 的引用类型

当然，这会破坏所有现有的 C# 应用程序，因此我们需要在项目属性中启用此功能。你可以在 Visual Studio 中通过项目属性进行设置，如图 1-30 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig30_HTML.jpg](img/469993_3_En_1_Fig30_HTML.jpg)

图 1-30 设置可为 null 的编译器选项

你也可以直接在项目中操作，如清单 1-17 所示。

```xml
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <TargetFramework>net5.0</TargetFramework>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

*清单 1-17* 在项目文件中启用可为 null 的引用类型

这会让编译器为每个属于（或返回）引用类型的字段、属性和方法设置一个可为 null 的标志。你可以在 VS 中通过悬停鼠标来检查此标志，如图 1-31 所示。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig31_HTML.jpg](img/469993_3_En_1_Fig31_HTML.jpg)

图 1-31 检查可为 null 标志

然后，编译器会使用该标志在尝试使用可为 null 的引用类型（例如，获取字符串的长度）时发出警告。图 1-32 会显示警告，因为 `canBeNull` 引用可能为 `null`。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig32_HTML.jpg](img/469993_3_En_1_Fig32_HTML.jpg)

图 1-32 可能的 null 引用

然而，如果我们将其嵌套在检查 `null` 的条件中（如图 1-33），编译器将不再发出警告。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig33_HTML.jpg](img/469993_3_En_1_Fig33_HTML.jpg)

图 1-33 无可能的 null 引用

因此，可为 null 的引用类型的整体思路是让编译器进行分析，并在我们可能使用会导致 `NullReferenceException` 的 null 值时发出警告。

### 使用引用

在 C# 中，我们可以用清单 1-18 中的示例声明一个类。但是当你在启用可为 null 的引用类型后这样做时，会收到编译器警告。为什么呢？因为你可以创建一个 `FirstName` 和/或 `LastName` 为 `null` 的 `Person` 实例。因此，编译器会对此发出警告。

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

*清单 1-18* `Person` 类

有几种方法可以让编译器停止发出警告。我们可以使用构造函数，如清单 1-19 所示。现在无法创建带有 `null` 属性的 `Person` 实例。如果有人用 `null` 参数调用此构造函数，编译器将再次发出警告。

```csharp
public class Person
{
    public Person(string firstName, string lastName)
    {
        FirstName = firstName;
        LastName = lastName;
    }

    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

*清单 1-19* 使用构造函数

有时你根本无法使用构造函数来消除编译器警告。例如，你可能想要将此 `Person` 类与 Entity Framework Core 一起使用。在这种情况下，你可以将 `FirstName` 和 `LastName` 设为可为 null，如清单 1-20 所示。

```csharp
public class Person
{
    public string? FirstName { get; set; }
    public string? LastName { get; set; }
}
```

*清单 1-20* 具有可为 null 名称的 `Person` 类

然而，这并不符合实际情况。我们还可以使用另一种技术。

### null 包容运算符

有时你确切知道一个可为 null 的引用不是 `null`，并想将这一点告知编译器。为此，我们可以使用 *null 包容运算符*，在可为 null 的引用后加上感叹号，如图 1-34 所示。这将可为 null 标志设置为 `false`，编译器便会满意。

![../images/469993_3_En_1_Chapter/469993_3_En_1_Fig34_HTML.jpg](img/469993_3_En_1_Fig34_HTML.jpg)

图 1-34 null 包容运算符

我们甚至可以用它来实现一个 null 值同时将可为 null 标志设置为 false！什么？让我们再看看 `Person` 类。当我们希望将此类与 Entity Framework Core 等库一起使用，并且相信该库始终为我们提供非 null 值时，我们可以像清单 1-21 那样消除编译器警告。这看起来很奇怪。此处我们赋值了 `null!`，其可为 null 标志被设置为 `false`，因此编译器不会给我们警告。

```csharp
public class Person
{
    public string? FirstName { get; set; } = null!;
    public string? LastName { get; set; } = null!;
}
```

*清单 1-21* 在类型中使用 null 包容运算符

这正是我们将用于创建 Blazor 组件的技术——这些组件具有无法通过构造函数初始化的引用属性。

当然，对于字符串属性，我们也可以将其赋值为空字符串而不是 null，如清单 1-22 所示。但对于其他引用类型，这并不总是可行的。

```csharp
public class Person
{
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
}
```

# 1. 可为 null 的引用类型与 .NET 库

```csharp
public string? FirstName { get; set; } = string.Empty;

public string? LastName { get; set; } = string.Empty;

}
```

清单 1-22 使用空字符串的 Person 类

微软已经付出了巨大努力，使其所有库都支持可为 null 的引用类型。我想让你明白，这一切都是编译器元数据，因此你可以在旧项目中使用支持可为 null 引用类型的新库；编译器会直接忽略这些元数据。你也可以使用不支持此元数据的库，但需要在许多方法中使用 `null` 包容运算符。不过为了你自己好——请尝试使用可为 null 的引用类型，你的代码将会有更少的 bug！你可以在 `https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references` 上了解更多信息。

### 小结

在本章中，我们回顾了浏览器战争的历史以及它如何导致 WebAssembly 的诞生。.NET 运行时允许你运行 .NET 程序集，并且由于它现在也可以运行在 WebAssembly 上，我们便可以在浏览器中运行 .NET 程序集！所有这些催生了 Blazor 的诞生——你可以构建包含 .NET 代码的 razor 文件，这些代码更新浏览器的 DOM，使我们能够用 .NET 而不是 JavaScript 构建单页应用程序。

首先，我们安装了开发和运行 Blazor 应用程序所需的先决条件。然后我们创建了第一个 Blazor 项目。本书将通篇使用该项目来阐释你需要了解的所有 Blazor 概念。我们检查了该解决方案，查看了服务器端项目、共享项目和 Blazor 项目，并比较了 Blazor WebAssembly 和 Blazor Server 的引导过程。

最后，我们了解了如何使用可为 null 的引用类型，以及这如何帮助编写更少 bug 的更好代码。

# 2. 数据绑定