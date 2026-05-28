# 1. Visual Studio 2015 简介

`Visual Studio 2015` 是 `Visual Studio` 的一个主要版本。它整合了微软一直在研究的几项重大进展，从 `Project Rosyln` 到 `.NET Core`。它不仅是 `Visual Studio` 的最新版本，还引入了一些重要的新功能、技术和能力。让我们简要了解一下 `Visual Studio 2015` 的新特性。

## IDE 简介

首先，我们简要介绍一下集成开发环境（IDE）的含义。IDE 提供了一个一站式环境，让你可以在一个用户体验中完成大部分开发/测试任务。IDE 通常提供编辑、重构和编译代码；编辑用户界面；绘制逻辑图；构建应用程序；以及执行一定程度的代码分析、测试和源代码控制集成的环境。

IDE 始于只有控制台终端的时代，因此它们最初是作为基于控制台的应用程序出现的。早期的 IDE 仅执行编辑、文件管理、编译和调试/执行。这些环境仅适用于基于控制台的应用程序，并且不需要可视化编辑用户界面。后来，随着图形用户界面的出现，IDE 开始支持编辑用户界面。尽管每个用户界面都基于本质上是文本的规范，但很少会以文本方式编辑用户界面。

直到很久以后，代码分析、重构、测试和图表绘制等功能才被添加到 IDE 中。显然，重构功能要等到 1999 年马丁·福勒的著作《重构：改善既有代码的设计》出版之后才会被加入，即便如此，像 `Eclipse` 这样的 IDE 直到 2002 年或 2003 年才具备原生重构功能。（`Visual Studio` 在 `Visual Studio 2005` 中获得了此功能。）

如今，我们无法想象一个没有重构、代码分析、UI 编辑和调试的环境。尽管 `Visual Studio` 本身具备所有这些功能，但许多人还是更喜欢使用像 `ReSharper` 或 `CodeRush` 这样的附加组件。凭借 `Visual Studio` 丰富的插件生态系统，几乎总能找到满足你需求的第三方扩展。

`Visual Studio 2015` 拥有多项与集成开发环境特别相关的技术。例如，`IntelliSense` 是 `Visual Studio 2015` 的“自动完成”组件。它具有多项功能，如 `Complete Word`、`Parameter Info`、`Quick Info` 和 `List Members`，这些功能能够智能地让开发者根据上下文完成他们正在输入的内容。`Complete Word` 提供选项来完成你正在输入的单词，这可能是变量或命令的名称。`Parameter Info` 提供有关你正在输入的参数的信息，例如方法调用的参数。它会显示每个参数的文档和名称。`Quick Info` 类似于 `Parameter Info`，但为代码中的任何标识符提供文档信息。`List Members` 是在输入时（输入 `.` 后）用于成员调用的自动完成功能；它允许你查看可以为给定标识符调用的成员，以及关于每个成员的简要文档。

`Visual Studio 2015` 拥有强大的调试能力，例如 `IntelliTrace` 功能。`IntelliTrace` 是一个用于托管代码的历史调试器，它记录调试器内执行期间的事件，例如方法调用、方法参数、异常、计时、内存使用情况等。这允许你在调试器中回退代码，以便在命中断点时分析更多所需信息。

本书并非专门介绍如何使用 IDE。提供这些信息是为了让读者了解 IDE 的功能，以便我们能够对比 `Visual Studio 2015` 的特性。

## Visual Studio 2015 版本

`Visual Studio 2015` 延续了 `Visual Studio` 的版本理念，提供了多个面向不同市场细分领域或组织中不同角色的版本。

### 与 2013 版本的区别

如果你熟悉 `Visual Studio 2013`，那么了解版本格局的变化将会很有帮助。2015 版与 2013 版最大的区别之一在于新增了 Community Edition（社区版）并淘汰了 Express Editions（快捷版）。

在 `Visual Studio 2015`（`Visual Studio 2013`）之前，`Visual Studio` 拥有 Express Editions。这不仅仅是一个版本，实际上是四个版本——`Visual Studio Express for Desktop`、`Visual Studio Express for Web` 和 `Visual Studio Express for Windows`。还有一个 `Team Foundation Server 2015 Express Edition`。

`Visual Studio Express for Desktop` 是 `Visual Studio 2013` 的一个版本，它使用熟悉的 `Visual Studio 2013` IDE，专注于并促进 Windows 桌面应用程序的开发。该版本支持所有典型的 Windows“原生”平台：Windows Presentation Framework (WPF)、Windows Forms 和 Win32。每个平台通常都有自己支持的编程语言，但 `Visual Studio Express for Desktop Edition` 支持 C#、Visual Basic 和 C++。虽然此版本允许你为 Windows 7 及更高版本创建应用程序，但它不受 Windows 10 支持。

`Visual Studio Express for Web` 是 `Visual Studio 2013` 的一个版本，它使用熟悉的 `Visual Studio 2013` IDE，促进网站、Web API 或 ASP.NET 的开发。`Visual Studio Express for Desktop` 版本支持用于 ASP.NET 和 Web API 的 C# 和 Visual Basic，以及用于网站的典型 Web 技术栈：JavaScript、HTML、CSS 等。此版本同样不受 Windows 10 支持。

`Visual Studio Express for Windows` 是 `Visual Studio 2013` 的一个版本，它使用熟悉的 `Visual Studio 2013` IDE，促进 Windows Phone 和 Windows 8.1+ 的 Windows 应用商店应用程序的开发。Windows 应用商店应用程序可以使用 C#、Visual Basic、HTML5/JavaScript 和 C++ 编写。虽然此版本允许你为 Windows 8.1 及更高版本创建应用程序，但它不受 Windows 10 支持。

Express 版本通常不支持扩展（某些版本仅支持微软自家的扩展）。这种情况在 2013 社区版中发生了变化，该版本允许使用扩展。使用社区版意味着可以免费使用 `Visual Studio` 创建应用程序/网站等，但仍然可以使用扩展（如 `TestDriven.NET`、`NUnit` 等）。

`Visual Studio Team Foundation Server 2015 Express` 是面向非程序员和非测试人员的 `Visual Studio` 版本。这些团队成员需要处理工作项、Bug、任务等。（否则，对于需要与开发人员和测试人员协作但不需要使用任何 `Visual Studio` IDE 功能，只需访问 TFS 的团队成员而言。）随着基于 Web 的 TFS UI 的创建，该版本变得越来越不重要，该 UI 与 `Visual Studio Team Foundation Server 2015 Express` 功能对等（在某些情况下，其功能要丰富得多）。

在 `Visual Studio 2013` 中，所有 Express 版本和社区版都被一个社区版所取代。用户下载插件、扩展、包、程序包等，然后就可以为他们选择的平台或多个平台进行开发。

`Visual Studio 2013` 的 Ultimate 和 Premium 版本并未延续到 `Visual Studio 2015`。取而代之的是一个 Enterprise 版本，它实际上融合了 `Visual Studio 2013` Premium 和 `Visual Studio 2013` Ultimate 版本的功能。

### 社区版

如前所述，微软历史上曾推出过 `Visual Studio` 的速成版（Express Editions），允许开发者免费使用微软技术创建应用程序/网站。速成版因未包含良好软件部署所需的所有基本工具而受到批评。某些速成版缺少单元测试和代码分析等功能，使得“集成”这个称号有些名不副实。`Visual Studio` 有数以千计的扩展，虽然速成版可能未包含良好软件开发所需的所有工具，但可以找到扩展来弥补。遗憾的是，速成版不支持扩展。

在 `Visual Studio 2013` 版本发布后，微软（或微软开发者部门 `DevDiv`）开始转向更组件化的 `Visual Studio` 模型。很快，`Visual Studio` 本身只是一个外壳，而使其成为 IDE 的各种功能都是扩展、包、插件等。这些功能可以带外更新（例如，每季度一次，因为微软也转向了更迭代的开发周期）。很明显，在这种可扩展模型下，缺乏扩展带来的弊端将大于其益处。社区版（Community Edition）应运而生，它允许开发者免费使用 `Visual Studio` 开发各种平台，但仍可使用扩展。这使得四个速成版（以及随之而来的不同 SKU 的高昂管理成本）得以淘汰，同时让整个社区更加满意。

总体而言，`Visual Studio 2015` 社区版是专业版（Professional Edition）的一个略微精简的版本。与速成版一样，社区版不支持“企业级”开发（指拥有超过 250 台 PC 或年收入超过 100 万美元，或超过五名 `Visual Studio` 用户编写软件的组织）。社区版不提供超出社区支持范围的技术支持：`StackOverflow`、`MSDN 论坛`等。

社区版提供调试、单元测试、代码编辑和重构、UI 设计、查看依赖关系图和代码图、代码分析以及团队协作等功能。

### 专业版

`Visual Studio 2015` 专业版与 `Visual Studio 2015` 社区版非常相似。最明显的区别可能是成本。成本因许可/订阅模式、数量以及是否包含 `MSDN` 而异。关于微软许可的课程和资料很多，因此我们在此不讨论定价问题。

`Visual Studio 2015` 专业版的重要之处在于，其使用的最低要求是“企业级开发”（五名或更多开发者，或拥有超过 250 台 PC 的组织，或年收入超过 100 万美元的组织）。

专业版还包含 `CodeLens`。`CodeLens` 在 `Visual Studio 2013` 中引入（尽管仅在旗舰版中可用），它允许开发者查看哪些代码引用了方法、有多少单元测试以及方法有多少测试通过、谁是最后编辑该方法的人、对该方法的过去和未来编辑，以及与该方法关联的任何工作项。开发者无需转到各自的工具（`TFS` 或 `GIT`）即可查看所有这些信息，从而提高生产力。

此外，`Visual Studio 2015` 专业版包含 `Team Foundation Server`（`TFS`）功能。`Visual Studio 2015` 专业版是支持 `TFS` 的最低版本，这似乎有点奇怪，因为存在 `TFS` 的速成版（免费），但这主要是因为 `Visual Studio 2015` 专业版包含 `TFS` 的许可证，而社区版则没有。`Visual Studio 2015` 专业版中的 `Team Foundation Server`“功能”似乎就是 `Team Foundation Server` 功能本身。

### 企业版

`Visual Studio 2015` 企业版是 `Visual Studio 2015` 专业版之上的一个级别。它是第一个包含创建和编辑架构与设计图（尽管较低版本可以查看它们）的版本。不幸的是，它也是支持架构验证的最低版本。架构验证根据设计图中的设计执行验证。像 `UML`、层等图可用于验证解决方案是否遵守了图的约束。在大多数情况下，这需要大量的前期设计，并且不是非企业版用户运行单元测试的一部分。事实上，它必须手动运行，并且与单元测试分开运行。可以假设有人会偶尔以这种方式验证架构，但这无法在相关工作完成后立即获得反馈，因此这存在问题。但是，如果使用封闭签入，可以在 `Team Foundation Server` 的构建中设置它，并在接近工作时进行验证。然而，如果你使用 `Git`，这完全是一个手动过程。

企业版中的测试功能得到了极大扩展。`Visual Studio 2015` 企业版包含实验室管理功能，可管理你可能用于自动化测试的虚拟机。这允许进行负载和性能测试、验证代码覆盖率、执行编码的 UI 测试、与手动和探索性测试集成以及管理测试用例。`Visual Studio 2015` 企业版还包含 `IntelliTest` 和 `Fakes`。如果你熟悉 `Pex`/`Moles`，你就知道 `IntelliTest` 和 `Fakes` 是什么。`IntelliTest` 是 `Pex` 的下一代演进，它使你能够自动为代码生成单元测试——实际上是自动化的白盒测试。而 `Fakes`（自 `Visual Studio 2012` 以来就已存在）是模拟集成，它允许使用“假”委托来模拟方法，以实现更彻底的单元测试。

`Code Clone` 也包含在企业版中。`Code Clone` 允许你在解决方案中找到相同或相似的代码，然后应用 `DRY` 原则并重构代码，使其不再重复。示例见图 1-1。

![A396032_1_En_1_Fig1_HTML.jpg](img/A396032_1_En_1_Fig1_HTML.jpg)

图 1-1. `Code Clone`

### 测试专业版

“下一个”版本是 `Visual Studio 2015` 测试专业版。`Visual Studio 2015` 企业版实际上是顶级版本，因此 `Visual Studio 2015` 测试专业版并非高于 `Visual Studio 2015` 企业版，它实际上只是一个旁支。`Visual Studio 2015` 测试专业版是面向测试专业人员的 `Visual Studio` 精简版。它不包含任何 IDE 功能，如 `Code Lens`，也不包含任何调试和诊断功能，也不包含任何架构功能。它只包含测试功能。

测试专业版提供测试专业功能，如实验室管理、`TFS` 功能、手动和探索性测试以及测试用例管理。它还包含与代码无关的协作工具，如 `Storyboarding` 和 `Team Explorer`。

此版本专为测试专业人员设计，用于进行测试并与团队协作。

## 2015 版本的新特性

### 安装程序

用户首先看到的新事物就是安装程序。安装程序的整体外观和体验已完全改变，呈现出“现代”风格。（由于 Visual Studio 是首个为 Windows 8/10 发布的产品，可以推测该团队肩负着推广“现代”用户界面的使命。）图 1-2 展示了安装程序启动后的界面。

![A396032_1_En_1_Fig2_HTML.jpg](img/A396032_1_En_1_Fig2_HTML.jpg)

图 1-2. Visual Studio 安装程序

从安装 Visual Studio 的角度来看，显然变化不大，但安装过程相比典型的 Windows 安装程序已得到简化。选项更加组件化，因此你可以安装“组件”，而无需选择单个产品。安装程序会自动判断需要安装哪些“产品”（如果适用），如图 1-3 所示。

![A396032_1_En_1_Fig3_HTML.jpg](img/A396032_1_En_1_Fig3_HTML.jpg)

图 1-3. 选择要安装的组件

### 实时代码分析

过去几年中，`DevDiv` 部门最大的项目之一就是 `Roslyn`。`Roslyn` 也被称为“编译器即服务”，它将编译代码涉及的许多功能解耦为可供开发人员（包括微软内部的 Visual Studio IDE 开发人员）使用的“服务”。Visual Studio 2015 的一项新功能就是利用编译器即服务来提供实时代码分析。现在，Visual Studio 2015 开箱即用，包含一组代码分析规则（与 `FxCop` 或静态代码分析规则非常相似）。令人兴奋的是，这套规则是可扩展的，这意味着任何开发人员都可以添加代码分析规则，并在你键入代码时进行检查。

实时代码分析最令人兴奋的功能之一是许多规则都包含修复方案。这意味着分析器不仅会警告你代码中的问题，还会提供可选的修复方案。示例如图 1-4 所示。

![A396032_1_En_1_Fig4_HTML.jpg](img/A396032_1_En_1_Fig4_HTML.jpg)

图 1-4. 带有建议修复方案的实时代码分析

事实上，目前已有大量可用的分析器，其中许多都汇集在 GitHub 上的 .NET Analyzers 项目中（ [`http://lynk.at/dotNETa`](http://lynk.at/dotNETa) ）。

### 调试

过去版本中的许多调试功能已整合到一个名为“诊断工具调试器”的窗口中。此窗口允许你在一个位置查看应用程序的诊断状态，如图 1-5 所示。

![A396032_1_En_1_Fig5_HTML.jpg](img/A396032_1_En_1_Fig5_HTML.jpg)

图 1-5. 诊断工具调试器窗口

### Apache Cordova

对 `Apache Cordova` 平台（原 `PhoneGap`）的支持已添加到 Visual Studio 中，并随 Visual Studio 2015 开箱即用。

Apache Cordova 使应用程序开发人员能够使用 JavaScript、HTML5 和 CSS3 为移动设备开发应用程序。类似于 Windows 8/10 中的 HTML 应用，Apache Cordova 通常允许在支持的平台（iOS、Android 和 Windows Phone）上完全重用代码。

## 新平台

从技术上讲，这里列出的所有平台在 Visual Studio 2015 之前的版本中都可以进行开发，但你需要自行寻找相应的扩展/插件/SDK/包等才能实现。现在，Visual Studio 2015 开箱即用，支持 iOS、Android 和通用 Windows 平台（超越典型的 Windows 应用程序）。

### iOS

Visual Studio 2015 支持使用 C# 为 iOS 开发应用程序。这些应用程序基于 XAML，并使用 Xamarin 工具、扩展和框架构建。

对 Apache Cordova 的支持也意味着应用程序开发人员可以使用 HTML、JavaScript 和 CSS 为 iOS 开发应用程序。

### Android

Visual Studio 2015 支持使用 C# 为 Android 开发应用程序。这些应用程序基于 XAML，并使用 Xamarin 工具、扩展和框架构建。

对 Apache Cordova 的支持也意味着应用程序开发人员可以使用 HTML、JavaScript 和 CSS 为 Android 开发应用程序。

### 通用 Windows

Visual Studio 2015 是通用 Windows 应用程序框架发布后的首个 Visual Studio 版本。因此，Visual Studio 2015 开箱即用，支持通用 Windows 应用程序。编写通用 Windows 应用程序意味着可能支持任何 Windows 10 设备。这包括支持 Windows Phone（或其他支持 Windows 10 的手机）、PC、Xbox、Surface Hub、HoloLens 以及物联网设备。

你不太可能编写一个通用的应用程序部署到所有这些设备上，但借助类库和可移植类库，在需要为部分 Windows 平台定制通用应用程序用户体验的情况下，许多代码可以在应用程序之间共享。

## 新增捆绑的第三方工具

### Xamarin

Visual Studio 2015 预装的最令人兴奋的第三方工具之一就是 Xamarin 工具套件。

Xamarin 允许你基于一个共享的代码库为 Windows Phone、Android 和 iOS 构建原生应用。每个用户界面都 100% 针对相应平台原生定制。这使你能够编写一个应用并将其部署到多个移动平台。

### Git

对 Git 的支持始于 Visual Studio 2013 的某个更新，当时是作为 Git 源代码控制提供程序加入的。在 Visual Studio 2015 中，Git 支持已开箱即用。

Visual Studio 通常对源代码控制的理解与 Git 不同。Git 有工作目录、暂存区和 Git 仓库的概念。Git 假设所有修改都在工作目录中，并且在提交到 Git 仓库时不会自动包含。用户必须手动将修改后的文件从工作目录添加到暂存区（并且可以轻松地一次性添加所有修改过的文件）。然后，暂存区的内容才能提交到 Git 仓库。这有点像一种“选择加入”的理念。这与 Visual Studio 的工作方式不同。Visual Studio 假设所有修改过的文件都已（或需要）“签出”，并且除非被排除，否则都会包含在“签入”中（Git 通过 `.gitignore` 文件也有类似的工作方式，但那是另一回事了）。因此，在 Git 中，如果你不希望提交所有文件，就不会在提交前将它们添加到暂存区。而在 Visual Studio 中，你需要在签入前将这些文件添加到排除列表。Visual Studio 更倾向于一种“选择退出”的理念。

Visual Studio 足够智能，能够识别正在处理的源代码控制仓库类型，并使用相应的术语。因此，如果你正在处理一个 Git 仓库，团队资源管理器中会显示“提交”。你只需使用“选择退出”类型的工作流程，点击“提交”即可提交所有修改过的文件。它会将这些文件添加到暂存区，然后提交，如图 1-6 所示。

![A396032_1_En_1_Fig6_HTML.jpg](img/A396032_1_En_1_Fig6_HTML.jpg)

图 1-6. 团队资源管理器中的源代码控制

Visual Studio 2015 的解决方案资源管理器也将 Git 仓库视为源代码控制仓库，因此它会显示文件的当前 Git 状态。修改过的文件带有红色对勾，未修改的文件带有挂锁图标，如图 1-7 所示。这源于 Visual Studio 中签出文件以进行修改的概念，否则文件在被签出之前是锁定的。

![A396032_1_En_1_Fig7_HTML.jpg](img/A396032_1_En_1_Fig7_HTML.jpg)

图 1-7. 解决方案资源管理器中显示的 Git 状态，修改过的文件用红色对勾标记

#### GitHub

第三方 GitHub 插件与 Git 扩展类似，但专为 GitHub 设计。如图 1-8 所示的 GitHub 扩展，允许你连接到 `github.com` 或 GitHub Enterprise，并支持双因素身份验证。你可以通过鼠标点击克隆 GitHub 仓库，也可以从 Visual Studio 2015 的 Team Explorer 创建 GitHub 仓库。

![A396032_1_En_1_Fig8_HTML.jpg](img/A396032_1_En_1_Fig8_HTML.jpg)

图 1-8. Team Explorer 中的 GitHub 扩展

它还提供了你在 Visual Studio 中期望的所有类似 Git 的集成功能，包括显示已修改文件（通过复选标记）和未修改文件（带锁图标），以及从远程仓库进行同步（推送和拉取）。图 1-9 展示了这一概念。

![A396032_1_En_1_Fig9_HTML.jpg](img/A396032_1_En_1_Fig9_HTML.jpg)

图 1-9. 解决方案资源管理器中的类似 Git 集成

#### Unity

Unity 是用于创建 2D 和 3D 游戏的广泛使用的平台（不要与 Microsoft Unity 混淆，后者是 Microsoft Enterprise Library 中包含的依赖注入容器）。Visual Studio 2015 通过 Unity Tools for Visual Studio 2.0 仍然支持 Unity。你可以使用 C# 编写游戏，并在 Android、iOS、Windows Phone 以及许多其他平台上原生运行。

Unity 支持与 Unity 集成，利用 Visual Studio 2015 的功能，在 Visual Studio 2015 中提供无缝的游戏开发体验。Unity 集成还包括对专为 Unity 开发者设计的生产力功能的支持。

### CodeLens

CodeLens 现在可用于 Visual Studio Professional，它使你能够在编写代码时轻松探索代码更改、代码历史和测试。这包括 C++、JavaScript 和 SQL。CodeLens 在方法上方添加指示器，以详细显示引用次数、历史记录、测试及通过/失败、编码活动和提交等信息，如图 1-10 所示。

![A396032_1_En_1_Fig10_HTML.jpg](img/A396032_1_En_1_Fig10_HTML.jpg)

图 1-10. CodeLens 中详细的代码更改和历史记录

CodeLens 允许你查看引用该成员的代码，并提供跳转到该代码的链接，如图 1-11 所示。

![A396032_1_En_1_Fig11_HTML.jpg](img/A396032_1_En_1_Fig11_HTML.jpg)

图 1-11. CodeLens 显示引用该成员的代码并提供跳转链接

CodeLens 以某种方式显示在此方法上运行的测试，并提供跳转到测试的链接，如图 1-12 所示。

![A396032_1_En_1_Fig12_HTML.jpg](img/A396032_1_En_1_Fig12_HTML.jpg)

图 1-12. CodeLens 显示方法上的测试及跳转到该测试的链接

图 1-13 展示了 CodeLens 如何列出对给定方法执行的提交，并提供查看更多详细信息的链接。

![A396032_1_En_1_Fig13_HTML.jpg](img/A396032_1_En_1_Fig13_HTML.jpg)

图 1-13. CodeLens 显示对给定方法执行的提交及查看更多详细信息的链接

CodeLens 显示与该方法相关的团队活动，展示随时间变化的更改数量。图 1-14 展示了团队活动。

![A396032_1_En_1_Fig14_HTML.jpg](img/A396032_1_En_1_Fig14_HTML.jpg)

图 1-14. CodeLens 中显示的团队活动

### .NET 4.6

.NET 4.6 是 .NET 的最新版本。事实上，在撰写本文时，已经有一个 .NET 4.6.1 更新。从某种角度来看，它只是 .NET 的下一个版本。但其中包含一些令人兴奋的新功能。例如，有一个新的 64 位 JIT 编译器（在运行时从程序集创建机器代码的编译器）。与基于 32 位 JIT 编译器的旧编译器相比，该编译器有显著改进。如果你的平台目标是 `x64` 或 `AnyCPU`，并且运行在 64 位操作系统上，则会使用此编译器。这是运行时的一部分，你无需做任何特殊操作（除了使用正确的目标平台）即可使用它。

此外，4.6 中还添加了许多有趣的新 API。接近 150 个，因此我们不会在此详述所有内容，但包括更多 `IReadOnlyCollection<T>` 实现，如 `Queue<T>` 和 `Stack<T>`，`GC` 类中新增的 `TryStartNoGCRegion` 和 `EndNoGCRegion` 方法，用于在关键代码期间指定不进行垃圾回收，以及新的支持 SIMD 的类型，允许对数据块而非单个值进行操作。

顺便提一下，当你阅读本文时，.NET 4.5.1 将不再受支持。这意味着什么？当然不意味着你的软件会停止工作（假设它之前能正常工作）。这意味着标准支持即将结束，因此如果你遇到与 .NET 相关的问题，将需要寻求付费支持选项来解决。这也意味着将不再发布安全更新，除非通过付费支持请求修复（并且仅会以修补程序的形式提供给你）。如果你正在使用 Visual Studio 2013（它开箱即支持最高 4.5.1），这是否意味着你被迫升级到 Visual Studio 2015？不，并非如此。在 Visual Studio 的早期版本中，他们添加了与未来 .NET 版本配合使用的能力。有一个开发包（[`http://lynk.at/452DevPack`](http://lynk.at/452DevPack)），它安装了必要的组件，使你能够在 Visual Studio 2013 中针对 .NET 4.5.2 进行开发。

### .NET Core

.NET Core 被创建为 .NET Framework 的一个子集。它的构建目标是实现与 .NET Framework 的功能对等（至少是其适用的子集），同时提供一个不依赖于特定操作系统的核心。虽然从技术上讲它是一个独立的框架，但它实现的 API 将镜像到其他 .NET Framework 中，从而从一组垂直框架转向具有共同核心的框架。

.NET Core 是开源的，其版本迭代速度将比 .NET Framework 更快（.NET Framework 通常每年一次，而 .NET Core 预计每季度一次）。.NET Core 采用不同的交付方式，将以 NuGet 包的形式交付。这意味着 .NET Core 是按应用程序本地部署的。这有助于 XCOPY 部署，因为你的应用程序不需要安装“.NET Framework”即可运行，“框架”就在应用程序目录中。另一个好处是你的应用程序与破坏性更改隔离。如果 .NET Framework 中引入了破坏性更改，它将影响所有使用它的应用程序，因为它是按计算机范围部署的，而不是应用程序部署的一部分。应用程序可能无法在事后（当客户抱怨你的应用程序停止工作时）之前看到破坏性更改或采取任何措施。使用 .NET Core，你必须通过 NuGet 更新接受更新并部署它们。在你完全验证之前，你的客户不会看到新版本的 .NET Core。

.NET Core 目前是 ASP.NET 5 应用程序和控制台应用程序的一个选项。未来，它很可能成为 Windows Store 和 Windows Phone 的一个选项。对于 Windows Forms 和 WPF 等桌面应用程序，很可能始终需要 .NET Framework。

### ASP.NET

ASP.NET 5（在 Visual Studio 2015 发布时，它处于预览版、CTP 或 RC 等阶段——整个带外、基于组件的交付方式……）在很大程度上是一次完全重写。ASP.NET 5 支持为 Mac 和 Linux 编写 Web 应用程序（同时继续支持 Windows）。这是一项巨大的进步，使行业比以往任何时候都更接近“一次编写，随处运行”的范式。

使 ASP.NET 实现“一次编写，随处运行”的概念之一是 .NET Framework 的重组。（我本想说“核心”，但这只会造成混淆；你稍后会看到。）

### 其他

在“Metro”时代的早期几个 Visual Studio 版本中，菜单项采用了**全大写**形式以遵循“现代”用户体验。至少可以说，这一改动引发了一些反馈。许多人会很高兴地知道，Visual Studio 2015 现在默认将菜单恢复为**首字母大写**（如果你愿意，也可以选择回到全大写），如图 1-15 所示。

![A396032_1_En_1_Fig15_HTML.jpg](img/A396032_1_En_1_Fig15_HTML.jpg)

图 1-15. 默认首字母大写的菜单项

关于 Windows 的最大抱怨之一是对高分辨率屏幕的支持不佳。一旦屏幕尺寸超过 2000 像素，字体大小就很难辨认。虽然可以轻松让 Windows 使用更大的字体，但在 Windows 中，控件布局显然依赖于这些尺寸。字体大小的改变通常会导致对话框和窗体布局混乱。另一个问题是，字体大小仅与基于文本的项（文本框、带文本的按钮等）相关。对话框和窗体上的图形不会缩放，它们会保持相同的尺寸，从而显得更小。Windows 提供了为应用程序等提供更大图标的能力，以便在 Windows 资源管理器和桌面上“缩放”应用程序图标，但对应用程序内部的图形（如工具栏等）本身并无作用。因此，虽然文本通常更易读，但工具栏按钮仍然很小且难以辨认，或者被放大到同样难以辨认的程度。幸运的是，Visual Studio 包含了更高分辨率的图像来解决这个问题。图 1-16 展示了 Visual Studio 在 3200x1800 屏幕上的示例。

![A396032_1_En_1_Fig16_HTML.jpg](img/A396032_1_En_1_Fig16_HTML.jpg)

图 1-16. 在 3200x1800 屏幕上的 Visual Studio

很明显，我们已经全面进入了触控技术时代。这是微软的一项重大举措，几乎在所有产品组中支持触控。Visual Studio 2015 也不例外。它现在对触控的支持比以前好得多。虽然整天触摸屏幕编程似乎会导致手臂酸痛，但它支持一些触控手势，尽管我大部分时间都在键盘上，但我还是尝试在许多产品上使用这些手势。像触控滚动和双指缩放这样的操作，尽管处于以文本为主的环境中，似乎是更好的交互方式。

### 比较 Community、Professional 和 Enterprise 版本

表 1-1 比较了 Visual Studio 2015 的 Community、Professional 和 Enterprise 版本提供的功能。

表 1-1. Community、Professional 和 Enterprise 版本比较

| 调试和诊断 | Community | Professional | Enterprise |
| --- | --- | --- | --- |
| 生产环境中的 IntelliTrace | | | ✓ |
| IntelliTrace（历史调试） | | | ✓ |
| IntelliTrace 性能指标 | | | ✓ |
| .NET 内存转储分析 | | | ✓ |
| 代码映射调试器集成 | | | ✓ |
| 调试器 | ✓ | ✓ | ✓ |
| 性能和诊断中心 | ✓ | ✓ | ✓+ |
| 测试工具 | | | |
| Web 负载和性能测试 | | | ✓ |
| IntelliTest | | | ✓ |
| Microsoft Fakes（单元测试隔离） | | | ✓ |
| 代码覆盖率 | | | ✓ |
| 编码的 UI 测试 | | | ✓ |
| 手动测试 | | | ✓ |
| 探索性测试 | | | ✓ |
| 测试用例管理 | | | ✓ |
| 手动测试快进 | | | ✓ |
| 集成开发环境 | | | |
| CodeLens | | ✓ | ✓ |
| 代码克隆 | | | ✓ |
| 开发平台支持 | | | |
| Office 365、Office 和 SharePoint | ✓- | ✓ | ✓ |
| Office 365 云业务应用 | ✓- | ✓ | ✓ |
| 业务应用程序 (LightSwitch) | ✓- | ✓ | ✓ |
| 体系结构和建模 | | | |
| 编辑体系结构层关系图 | | | ✓ |
| 编辑依赖项关系图 | | | ✓ |
| 体系结构验证 | | | ✓ |
| 符合 UML® 2.0 标准的关系图 | | | |
| （活动、用例、序列、类和组件） | | | ✓ |
| 实验室管理 | | | |
| 虚拟环境设置和拆除 | | | ✓ |
| 从模板预配环境 | | | ✓ |
| 环境检查点 | | | ✓ |

| Team Foundation Server 功能 | | | |
| --- | --- | --- | --- |
| 基于 Web 的测试执行 | | ✓ | ✓ |
| 基于 Web 的测试用例管理 | | | ✓ |
| 敏捷项目组合管理 | | ✓ | ✓ |
| 团队（聊天）室 | | ✓ | ✓ |
| 工作项图表 | | ✓- | ✓ |
| 请求和管理反馈 | | ✓ | ✓ |
| 发布管理 | | | ✓ |
| 积压工作管理 | | ✓ | ✓ |
| 冲刺规划 | | ✓ | ✓ |
| 看板面板 | | ✓ | ✓ |
| 敏捷任务面板 | | ✓ | ✓ |
| SharePoint 集成（团队项目门户）4 | | ✓ | ✓ |
| 报告和 BI | | ✓ | ✓ |
| Project 和 Project Server 集成 5 | | ✓ | ✓ |
| System Center 集成 6 | | ✓ | ✓ |
| 使用 TFVC 存储库进行版本控制 | | ✓ | ✓ |
| 使用基于 Git 的存储库进行版本控制 | | ✓ | ✓ |
| 对变更集或 Git 提交的代码注释 | | ✓ | ✓ |
| 工作项跟踪 | | ✓ | ✓ |
| 生成自动化 | | ✓ | ✓ |

## 选择版本

尽管版本数量有所减少，但为你的团队和团队成员选择使用哪个版本可能仍然令人望而生畏。幸运的是，使用排除法可以帮助你确定最佳选择。

### Community 版本

决定你是否可以使用 Community 版本很容易。如果你正在寻找一个免费选项，并且你的组织拥有少于五名开发者、少于 250 台 PC，且年收入低于 100 万美元，那么你可以选择 Community。如果你需要更多功能，或者根本无法使用 Community，那么 Professional 是下一个要考虑的选项。

### Professional 版本

Visual Studio 2015 Community 和 Visual Studio 2015 Professional 非常相似。如果你的组织拥有超过五名开发者、超过 250 台 PC，或者年收入超过 100 万美元，你通常需要选择 Visual Studio 2015 Professional。Visual Studio 2015 Professional 确实支持 TFS 功能和 CodeLens，因此，如果你希望团队成员通过 TFS 和 Visual Studio 2015 进行协作，Community 是一个选项，尽管你可能更愿意选择 Visual Studio 2015 Professional。如果 Visual Studio 2015 Community 不是一个选项，并且你正在寻找比 Visual Studio 2015 Professional 更多功能的产品，那么 Visual Studio 2015 Enterprise 是下一个要考虑的选项。

### 企业版

Visual Studio 2015 企业版独有的最大特性之一与调试有关。Visual Studio 2015 企业版拥有 `IntelliTrace` 和 `.NET 内存转储分析`。这意味着你可以更轻松地深入探究生产环境中的问题。借助 `.NET 内存转储分析`，你可以获取问题或崩溃时的内存转储，并从你的开发计算机上深入分析问题发生时的情况。如果这未能找到问题，你可以在生产环境中安装 `IntelliTrace` 代理来实时调试应用程序，并使用 `IntelliTrace 历史调试` 在调试会话中前后移动，以精确定位问题。如果你曾经需要调试生产环境中的问题，你会发现这大大简化了工作。

Visual Studio 2015 企业版在测试环境支持方面也实现了巨大飞跃。它是首个包含 `Lab Management` 的版本。`Lab Management` 是一组功能，用于管理虚拟机以执行各种测试，从 UI 测试到负载测试，再到手动和探索性测试。结合 `Team Foundation Server`，你还可以在构建过程中自动执行许多此类测试。此外，它还提供了管理测试用例和发布管理的工具。

如果“测试环境”、“生产环境”和“开发环境”是你们组织中经常使用的术语，那么 Visual Studio 2015 企业版很可能适合你。

尽管你完全可以选择 Visual Studio 2015 测试专业版搭配 Visual Studio 2015 社区版或 Visual Studio 2015 专业版（假设 Visual Studio 2015 社区版是可选项），但除非你团队中至少有一部分成员可以使用 Visual Studio 2015 企业版，否则这样做可能意义不大。如果没有其他团队成员需要或将要使用 Visual Studio 2015 企业版，那么 Visual Studio 2015 测试专业版可能无法发挥其最大潜力。Visual Studio 2015 测试专业版通常供团队中的测试成员使用，而他们的开发人员或架构师则使用 Visual Studio 2015 企业版。

### 有用的迁移路径

#### 小型初创公司

小型初创公司通常是指拥有少于五名开发者、远少于 250 台 PC、且年收入低于 100 万美元的组织。这类组织可以轻松地从 Visual Studio 2015 社区版开始。这假设他们不打算使用任何 `Team Foundation Server` 功能，而是使用托管的源代码控制提供商，如 `GitHub` 甚至 `Visual Studio Team Services`（两者对于私有仓库都不是免费的）。

随着团队技能和能力的提升，他们可能会发现升级到 Visual Studio 2015 专业版是必要的。

如果组织需要测试环境，`MSDN` 订阅可能是一个重要的产品，因为它包含许多微软产品的测试许可证，如 Windows、Windows Server、SQL Server 等，如果合法购买，这些许可证的成本将高达数万美元。

#### 初创公司

可以推测，不被视为“小型”的初创公司至少拥有五名开发者。在这种情况下，他们可能需要先为团队购买 Visual Studio 2015 专业版。如果组织中有测试人员和架构师的独立角色，组织可以购买少量 Visual Studio 2015 测试专业版和 Visual Studio 2015 企业版的许可证。这些版本通常比 Visual Studio 2015 专业版更昂贵，因此应仅在需要时购买。

#### 企业

可以预见，企业级应用程序开发非常复杂，涉及众多工程师。因此，这些组织可能会默认购买 Visual Studio 2015 企业版。为了节省一些成本，他们可以为初级开发者购买 Visual Studio 2015 专业版。

进行企业级开发的组织通常设有测试和架构角色，因此他们会为测试角色购买 Visual Studio 2015 测试专业版，并为工程师使用 Visual Studio 2015 企业版。

### 其他选项

#### Visual Studio Code

`Visual Studio Code`（目前处于 Beta 版）是一个跨平台 IDE（Windows、Mac 和 Linux），支持创建 ASP.NET 5/DNX、Node.js、Office 和 Unity 应用程序。

`Visual Studio Code` 是一个更轻量级的 IDE，它摒弃了 Visual Studio 使用的解决方案/项目文件结构，转而采用 JSON 文件和隐含的目录结构。

它目前是免费且开源的，允许 Windows、Mac 和 Linux 用户编写代码。典型场景是用于支持 Windows、Mac 和 Linux 的 ASP.NET 5/DNX 项目。

如果你的团队正在开发一个支持多个平台（不仅仅是 Windows）的 ASP.NET 5/DNX 应用程序，你可能需要考虑使用 `Visual Studio Code`。

图 1-17 是 UI 的一个示例。

![A396032_1_En_1_Fig17_HTML.jpg](img/A396032_1_En_1_Fig17_HTML.jpg)

图 1-17. Visual Studio Code IDE

#### Visual Studio Team Services

以前被称为 `Visual Studio Online`（它之前被称为 `Team Foundation Service`）的服务，现在叫做 `Visual Studio Team Services`。（是的，缩写是“VSTS”，微软之前还有一个同名的产品叫 `Visual Studio Team System`。）我在这里将其作为“其他选项”提及，是因为微软这样描述它：“它不是 IDE，而是其他一切”。`VSTS` 为团队协作开发各种平台上的各类应用程序提供了协作功能。Visual Studio 2015 支持它，但并非必需。

## VSTS

`VSTS` 提供诸如通过 `Git` 或 `TFVC`（也称为 `TFS`）进行版本控制（或源代码控制）、工作项跟踪、看板、持续集成和性能测试等功能。它还可以集成到 Visual Studio 和其他 IDE 及工具中（例如 `Eclipse`、`XCode` 等）。虽然你可以在本地部署所有这些类型的功能，但 `VSTS` 提供了一种基于云的替代方案，并附带特定的服务级别协议。

### OmniSharp

`OmniSharp` 是一个工具集，它允许在你选择的操作系统上，在你选择的编辑器中进行编辑和编辑集成。这使你能够在所选编辑器中拥有重构和 `IntelliSense` 等功能（前提是该编辑器有对应的插件）。目前，`Atom`、`Brackets`、`Emacs`、`Sublime` 和 `Vim` 都有受支持的插件。

需要明确的是，这不是一个仅限 Windows 的工具集。例如，在 Mac 上使用 `Sublime` 和 `OmniSharp`，你可以获得像 `IntelliSense` 这样的 IDE 功能，如图 1-18 所示。

![A396032_1_En_1_Fig18_HTML.jpg](img/A396032_1_En_1_Fig18_HTML.jpg)

图 1-18.

Mac 上的 OmniSharp 工具集

编译和构建任务通常被交给命令行处理，但通过每个编辑器中的巧妙扩展，这些任务可以很容易地被集成进来。

## 总结

在本章中，我们介绍了 Visual Studio 2015 的各种版本（社区版、专业版和企业版）以及每个版本的不同功能。我们还探讨了 Visual Studio 2015 与 Visual Studio 2013 的大部分差异。结合一些选择版本的建议，这些信息应该足以让你决定是否从 Visual Studio 2013 迁移到 Visual Studio 2015，以及选择哪个版本。

此外，我们还了解了 IDE 的功能以及一些替代方案，例如 `Visual Studio Code` 和 `OmniSharp`。

在下一章中，我们将探讨团队协作。第 2 章将介绍组织软件项目的一些原则和实践，以及一些软件开发方法论，如敏捷和 Scrum，最后介绍 Visual Studio 如何帮助你管理工作。