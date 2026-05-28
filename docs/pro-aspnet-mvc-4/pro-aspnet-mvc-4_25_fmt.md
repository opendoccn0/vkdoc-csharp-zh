# 核心理念是什么？

ASP.NET MVC 是微软推出的一款 Web 开发框架，它结合了模型-视图-控制器（MVC）架构的高效与简洁、敏捷开发中最前沿的理念和技术，以及现有 ASP.NET 平台的精华部分。它是传统 ASP.NET Web Forms 的完整替代方案，除了最琐碎的 Web 开发项目外，它都能带来显著的优势。在本章中，你将了解微软最初为何创建 ASP.NET MVC，它与其前身和替代方案相比如何，以及最后，ASP.NET MVC 4 中有哪些新特性。

## Web 开发简史

要理解 ASP.NET MVC 的独特之处和设计目标，有必要回顾一下迄今为止的 Web 开发历史——尽管这段历史可能很短暂。多年来，微软的 Web 开发平台展现了日益强大的能力，但不幸的是，也日益复杂。如表 1-1 所示，每个新平台都解决了其前身的具体缺陷。

![图片](img/tab_1_1.jpg)

### 传统 ASP.NET Web Forms

ASP.NET 在 2002 年首次出现时是一次巨大的转变。图 1-1 展示了当时微软的技术栈。

![图片](img/9781430242369_Fig01-01.jpg)

*图 1-1. ASP.NET Web Forms 技术栈*

通过 Web Forms，微软试图通过将用户界面（UI）建模为服务器端控件对象的层次结构，来隐藏 HTTP（及其固有的无状态性）和 HTML（当时许多开发者对此并不熟悉）。每个控件跨请求跟踪自己的状态（使用 View State 机制），在需要时将其自身渲染为 HTML，并自动将客户端事件（例如，按钮点击）与相应的服务器端事件处理代码连接起来。实际上，Web Forms 是一个巨大的抽象层，旨在通过 Web 提供经典的、事件驱动的图形用户界面（GUI）。

其理念是让 Web 开发的感受与 Windows Forms 开发完全相同。开发者不再需要处理一系列独立的 HTTP 请求和响应；我们现在可以以有状态 UI 的方式来思考。我们可以忘记 Web 及其无状态特性，转而使用拖放设计器构建 UI，并想象——或者至少假装——所有事情都发生在服务器上。

#### ASP.NET Web Forms 有什么问题？

传统的 ASP.NET Web Forms 开发原则上很棒，但现实证明要复杂得多。随着时间的推移，Web Forms 在实际项目中的应用暴露了一些缺点：

> *   *View State 重量*：跨请求维护状态的实际机制（称为 View State）会导致大量数据在客户端和服务器之间传输。即使在中等规模的 Web 应用程序中，这些数据也可能达到数百千字节，并且它会随着*每个*请求来回传输，导致响应时间变慢，并增加服务器的带宽需求。

> *   *页面生命周期*：将客户端事件与服务器端事件处理代码连接起来的机制（页面生命周期的一部分）可能异常复杂和微妙。很少有开发者能够在运行时成功操作控件层次结构，而不会遇到 View State 错误或发现某些事件处理程序神秘地无法执行。

> *   *错误的关注点分离感*：ASP.NET 的*代码隐藏*模型提供了一种方法，将应用程序代码从 HTML 标记中取出，放入一个单独的代码隐藏类中。这种方法因分离逻辑和表示层而广受赞誉，但实际上，开发者被鼓励在这些庞大的代码隐藏类中混合表示代码（例如，操作服务器端控件树）和应用程序逻辑（例如，操作数据库数据）。最终结果可能脆弱且难以理解。

> *   *对 HTML 的控制有限*：服务器控件会将其自身渲染为 HTML，但不一定是你想要的 HTML。在 ASP.NET 4 的早期版本中，HTML 输出未能符合 Web 标准或很好地利用层叠样式表（CSS），并且服务器控件会生成难以预测且复杂的 ID 属性值，这些值很难使用 JavaScript 访问。这些问题在 ASP.NET 4 和 ASP.NET 4.5 中得到了很大改善，但获得你期望的 HTML 仍然可能很棘手。

> *   *泄漏的抽象*：Web Forms 试图尽可能隐藏 HTML 和 HTTP。当你尝试实现自定义行为时，你经常会脱离抽象层，这迫使你去逆向工程回发事件机制，或采取迂回的方式使其生成所需的 HTML。此外，所有这些抽象对于有能力的 Web 开发者来说，可能是一个令人沮丧的障碍。

> *   *低可测试性*：ASP.NET 的设计者不可能预见到自动化测试会成为软件开发的重要组成部分。毫不奇怪，他们设计的紧密耦合架构不适合单元测试。集成测试也可能是一个挑战。

ASP.NET 一直在发展。2.0 版本增加了一组标准应用程序组件，可以减少你需要自己编写的代码量。2007 年的 AJAX 版本是微软对当时 Web 2.0/AJAX 热潮的回应，它支持丰富的客户端交互性，同时简化了开发者的工作。随着 ASP.NET 4 的发布，情况有了很大改善，它首次认真拥抱了 Web 标准。最新的版本 ASP.NET 4.5 实际上借鉴了 ASP.NET MVC 的一些特性，并将其应用于 Web Forms 世界，这解决了一些更棘手的问题——但即便如此，许多固有的局限性仍然存在。

## 当今的 Web 开发

在微软之外，自 Web Forms 首次发布以来，Web 开发技术一直在快速发展，并朝着多个不同的方向前进。除了 AJAX，还有其他重大的发展。

### Web 标准与 REST

近年来，遵循 Web 标准的动力日益增强。网站如今在比以往更多样化的设备和浏览器上被访问，而 Web 标准（如 `HTML`、`CSS`、`JavaScript` 等）仍然是我们无论在何处——甚至是在联网冰箱上——都能享受良好浏览体验的最大希望。现代 Web 平台不能忽视遵循 Web 标准的商业价值以及开发者对此的巨大热情。

`HTML5` 正开始进入主流应用，它为 Web 开发者提供了丰富的功能，使得客户端能够执行以往完全由服务器负责的工作。这些新功能以及 `jQuery`、`jQuery UI` 和 `jQuery Mobile` 等 JavaScript 库的日益成熟，意味着标准变得比以往任何时候都更加重要，并构成了日益丰富的 Web 应用的关键基础。

![Image](img/square.jpg) **注意** 本书会涉及 `HTML5`、`jQuery` 及其相关技术，但不会深入探讨，因为这些本身就是独立的主题。如果你希望获得更全面的介绍，Apress 出版了 Adam 关于这些主题的书籍：*Pro jQuery*、*Pro JavaScript for Web Apps* 和 *The Definitive Guide to HTML5*。

与此同时，表述性状态转移（`REST`）已成为通过 `HTTP` 实现应用互操作性的主导架构，完全盖过了 `SOAP`（`ASP.NET` 最初 Web 服务方法背后的技术）的风头。`REST` 通过代表现实世界实体的资源（`URI`）和代表这些资源上可用操作的标准操作（`HTTP` 方法）来描述应用。例如，你可以 `PUT` 一个新的 `http://www.example.com/Products/Lawnmower`，或者 `DELETE` `http://www.example.com/Customers/Arnold-Smith`。

如今的 Web 应用不仅提供 `HTML`；它们通常还必须向各种客户端技术（包括 `AJAX`、`Silverlight` 和原生智能手机应用）提供 `JSON` 或 `XML` 数据。这在 `REST` 中自然发生，它消除了 Web 服务和 Web 应用之间历史上的区别——但需要一种处理 `HTTP` 和 `URL` 的方法，而 `ASP.NET Web Forms` 一直难以支持这种方法。

### 敏捷与测试驱动开发

过去十年中，不仅仅是 Web 开发在进步——整个软件开发领域都已转向*敏捷*方法论。这可能意味着许多不同的事情，但其核心在于将软件项目作为适应性探索过程来运行，并抵制过度前期规划所带来的负担和限制。对敏捷方法论的热情往往与一套特定的开发实践和工具（通常是开源的）相辅相成，这些工具促进并辅助了这些实践。

*测试驱动开发（TDD）*及其最新形式*行为驱动开发（BDD）*是两个明显的例子。其理念是通过首先描述期望行为的示例（称为*测试*或*规范*）来设计你的软件，这样你就可以随时通过针对实现执行你的规范套件来验证应用的稳定性和正确性。支持 `TDD`/`BDD` 的 `.NET` 工具并不缺乏，但这些工具往往与 `Web Forms` 配合不佳：

> *   *单元测试工具* 让你可以隔离地指定单个类或其他小代码单元的行为。这些工具只能有效地应用于被设计为一组独立模块的软件，以便每个测试可以隔离运行。不幸的是，很少有 `Web Forms` 应用能以这种方式进行测试。遵循框架的指导将逻辑放入事件处理程序，甚至使用直接查询数据库的服务器控件，开发者通常最终会将自己的应用逻辑紧密耦合到 `Web Forms` 运行时环境中。这对单元测试来说是致命的。

> *   *UI 自动化工具* 让你可以针对应用的完整运行实例模拟一系列用户交互。理论上，这些工具可以与 `Web Forms` 一起使用，但只要你稍微更改页面布局，它们就可能失效。如果不特别注意，`Web Forms` 会开始生成完全不同的 `HTML` 结构和元素 ID，从而使你现有的测试套件变得毫无用处。

`.NET` 开源和独立软件供应商（`ISV`）社区已经产生了大量顶级的单元测试框架（`NUnit` 和 `xUnit`）、模拟框架（`Moq` 和 `Rhino Mocks`）、控制反转容器（`Ninject` 和 `AutoFac`）、持续集成服务器（`Cruise Control` 和 `TeamCity`）、对象关系映射器（`NHibernate` 和 `Subsonic`）等等。这些工具和技术的支持者找到了共同的声音，在 `ALT.NET` 这个共享品牌下出版书籍并组织会议。传统的 `ASP.NET Web Forms` 由于其单体设计而不适合这些工具和技术，因此，在这个由专家和行业思想领袖组成的活跃群体中，`Web Forms` 几乎得不到尊重。

#### Ruby on Rails

2004 年，`Ruby on Rails` 还是一位无名小卒默默贡献的开源项目。突然间它声名鹊起，改变了 Web 开发的规则。这并不是因为 `Ruby on Rails` 包含了革命性的技术，而是因为它将现有的要素以一种极具说服力和吸引力的方式融合在一起，让现有的平台相形见绌。

`Ruby on Rails`（或通常简称为 `Rails`）采用了 `MVC` 架构（我们稍后会描述）。通过应用 `MVC` 并与 `HTTP` 协议协同工作而非对抗它，通过推广约定而非配置需求，以及通过将对象关系映射（`ORM`）工具集成到其核心中，`Rails` 应用几乎不费吹灰之力就能各就各位。仿佛 Web 开发本就该如此；仿佛我们突然意识到这些年来我们一直在与自己的工具作斗争，而现在战争结束了。

`Rails` 表明，遵循 Web 标准和实现 `RESTful` 并不需要那么困难。它还表明，当框架被设计为支持敏捷开发和 `TDD` 时，它们能发挥最佳效果。此后，Web 开发界的其他部分一直在追赶。

#### Sinatra

得益于 `Rails`，很快就有大量 Web 开发者使用 `Ruby` 作为他们的主要编程语言。但在这个创新极其活跃的社区中，出现 `Rails` 的替代品只是时间问题。最著名的替代品 `Sinatra` 于 2007 年出现。

`Sinatra` 摒弃了几乎所有标准的 `Rails` 风格基础设施（路由、控制器、视图等），仅仅将 `URL` 模式映射到 `Ruby` 代码块。访问者请求一个 `URL`，导致一个 `Ruby` 代码块被执行，然后数据被发送回浏览器——仅此而已。这是一种极其简单的 Web 开发方式，但它在两个主要领域找到了自己的定位。首先，对于构建 `RESTful` Web 服务的人来说，它能快速完成任务（我们在第 25 章中会涉及 `REST`）。其次，由于 `Sinatra` 可以连接到广泛的开源 `HTML` 模板和 `ORM` 技术，它常被用作一个基础，来组装一个定制的 Web 框架，以满足手头任何项目的架构需求。

`Sinatra` 尚未从像 `Rails`（或 `ASP.NET MVC`）这样的全栈 `MVC` 平台中夺取可观的市场份额。我们在此提及它，仅仅是为了说明 Web 开发行业持续走向简化的趋势，并且因为 `Sinatra` 作为一种反向力量，对抗着其他不断积累更多核心功能的框架。

### Node.js

另一个重要趋势是使用 `JavaScript` 作为主要编程语言。`AJAX` 首次向我们展示了 `JavaScript` 的重要性；`jQuery` 证明了它可以强大而优雅；而谷歌的开源 `V8` `JavaScript` 引擎则展示了它可以极其快速。如今，`JavaScript` 正成为一种严肃的服务器端编程语言。它为多个非关系型数据库（包括 `CouchDB` 和 `Mongo`）提供数据存储和查询语言，并在诸如 `Node.js` 这样的服务器端平台中用作通用语言。

`Node.js` 自 2009 年问世以来，迅速获得了广泛认可。在架构上，它类似于 `Sinatra`，不采用 `MVC` 模式。它是一种将 `HTTP` 请求连接到代码的更为底层的方式。其关键创新如下：

> *   *使用 `JavaScript`*：开发者只需使用一种语言，从客户端代码到服务器端逻辑，甚至通过 `CouchDB` 等实现数据查询逻辑。

> *   *完全异步*：`Node.js` 的核心 API 根本不提供任何在等待输入/输出（I/O）或其他操作时阻塞线程的方式。所有 I/O 都是通过启动操作，然后在 I/O 完成时接收回调来实现的。这意味着 `Node.js` 能够极其高效地利用系统资源，并且每个 CPU 可以处理数万个并发请求（其他平台通常每个 CPU 只能处理大约一百个并发请求）。

与 `Sinatra` 一样，`Node.js` 是一种小众技术。大多数在有限时间内构建实际应用的企业通常需要像 `Ruby on Rails` 和 `ASP.NET MVC` 这样的全栈框架提供的基础设施。此处提及 `Node.js` 只是为了将 `ASP.NET MVC` 的某些设计置于行业趋势的背景下。例如，`ASP.NET MVC` 包含*异步控制器*（我们将在第 17 章中描述）。这是一种通过非阻塞 I/O 处理 `HTTP` 请求并扩展以处理每个 CPU 更多请求的方式。正如你将学到的，`ASP.NET MVC` 与浏览器中运行的复杂 `JavaScript` 代码集成得非常好。

### ASP.NET MVC 的主要优势

`ASP.NET` 在商业上取得了巨大成功，但如前所述，Web 开发领域的其他部分已经向前发展，尽管微软一直在为 `Web Forms` 掸去灰尘，但其基本设计已开始显得相当过时。

2007 年 10 月，在德克萨斯州奥斯汀举行的首届 `ALT.NET` 会议上，微软副总裁 `Scott Guthrie` 宣布并演示了一个全新的 `MVC` Web 开发平台，该平台构建在核心 `ASP.NET` 平台之上，显然是为了直接回应 `Rails` 等技术的演进以及对 `Web Forms` 的批评而设计的。以下各节将描述这个新平台如何克服 `Web Forms` 的局限性，并使 `ASP.NET` 重回前沿。

#### MVC 架构

区分 `MVC` 架构模式和 `ASP.NET MVC` 框架非常重要。`MVC` 模式并非新事物——它可追溯到 1978 年 `Xerox PARC` 的 `Smalltalk` 项目——但如今它作为 Web 应用程序的一种模式获得了巨大 popularity，原因如下：

> *   用户与 `MVC` 应用程序的交互遵循一个自然循环：用户执行一个操作，应用程序作为响应更改其数据模型，并向用户提供更新的视图。然后循环重复。这对于作为一系列 `HTTP` 请求和响应交付的 Web 应用程序来说非常契合。

> *   Web 应用程序需要结合多种技术（例如数据库、`HTML` 和可执行代码），通常分为一组层级或层。这些组合产生的模式自然地映射到 `MVC` 的概念上。

`ASP.NET MVC` 框架实现了 `MVC` 模式，并在此过程中提供了极大改进的关注点分离。实际上，`ASP.NET MVC` 实现了一种特别适合 Web 应用程序的现代 `MVC` 模式变体。你将在第 3 章中了解更多关于此架构的理论和实践。

通过采用和调整 `MVC` 模式，`ASP.NET MVC` 框架为 `Ruby on Rails` 及类似平台提供了强有力的竞争，并将 `MVC` 模式带入了 `.NET` 世界的主流。通过利用其他平台开发者发现的经验和最佳实践，`ASP.NET MVC` 在许多方面甚至超越了 `Rails` 所能提供的。

#### 可扩展性

你台式电脑的内部组件是独立的部件，它们仅通过标准的、公开记录的接口进行交互。你可以轻松地取出显卡或硬盘，并用另一家制造商的产品替换它，确信它能插入插槽并正常工作。`MVC` 框架也是作为一系列独立组件构建的——满足 `.NET` 接口或构建在抽象基类之上——因此你可以轻松地用自己实现的不同组件替换路由系统、视图引擎、控制器工厂等组件。

`ASP.NET MVC` 设计者为你提供了每个 `MVC` 框架组件的三种选择：

> *   使用组件的*默认*实现（这对大多数应用程序来说应该足够了）。

> *   派生默认实现的*子类*来调整其行为。

> *   用接口或抽象基类的新实现*完全替换*该组件。

这类似于 `ASP.NET 2.0` 的提供程序模型，但走得更远——直接深入到 `MVC` 框架的核心。从第 12 章开始，你将了解所有各种组件，以及你可能想要调整或替换每个组件的方式和原因。

#### 对 HTML 和 HTTP 的严格控制

`ASP.NET MVC` 认识到生成干净、符合标准的标记的重要性。其内置的 `HTML` 辅助方法生成符合标准的输出，但与 `Web Forms` 相比，有一个更重要的哲学变化。`MVC` 框架不是喷出大量你几乎无法控制的 `HTML`，而是鼓励你制作简单、优雅、用 `CSS` 样式化的标记。

当然，如果你确实想为复杂的 UI 元素（如日期选择器或级联菜单）添加一些现成的小部件，ASP.NET MVC 的“无特殊要求”标记方法使得使用 jQuery UI 或 Yahoo YUI Library 等最佳 UI 库变得容易。JavaScript 开发者会很高兴地了解到，ASP.NET MVC 与流行的 jQuery 库配合得如此之好，以至于微软将 jQuery 作为默认 ASP.NET MVC 项目模板的内置部分提供，甚至允许你直接引用微软自己内容分发网络（CDN）服务器上的 jQuery `.js` 文件。

ASP.NET MVC 生成的页面不包含任何 View State 数据，因此它们可能比 ASP.NET Web Forms 的典型页面小数百 KB。尽管如今宽带连接速度很快，但这种带宽节省仍然极大地改善了最终用户体验。

与 Ruby on Rails 一样，ASP.NET MVC 与 HTTP 协同工作。你可以完全控制浏览器和服务器之间传递的请求，因此你可以随心所欲地微调用户体验。AJAX 变得简单，并且没有任何自动回发来干扰客户端状态。任何主要专注于 Web 的开发者几乎肯定会发现这极大地解放了生产力，并使工作日更加令人满意。

### 可测试性

MVC 架构为应用程序的可维护性和可测试性奠定了良好基础，因为它能让你自然地将不同的应用程序关注点分离到独立且互不依赖的软件模块中。然而，ASP.NET MVC 的设计者并未止步于此。为了支持单元测试，他们采用了框架的组件化设计，并确保每个独立模块的结构都符合单元测试和模拟工具的要求。

他们添加了 Visual Studio 向导，用于为你创建入门级单元测试项目，这些项目集成了诸如 `NUnit` 和 `xUnit` 等开源单元测试工具，以及微软自家的 `MSTest`。即使你从未编写过单元测试，也能轻松上手。

在本书中，你将看到如何为 ASP.NET MVC 控制器和操作编写简洁、清晰的单元测试示例，这些示例通过提供框架组件的虚假或模拟实现，并使用各种测试和模拟策略来模拟任何场景。

可测试性不仅仅是单元测试的问题。ASP.NET MVC 应用程序也能很好地与 UI 自动化测试工具配合使用。你可以编写模拟用户交互的测试脚本，而无需猜测框架会生成哪些 HTML 元素结构、CSS 类或 ID，也不必担心结构会意外改变。

### 强大的路由系统

随着 Web 应用程序技术的进步，URL 的风格也在不断演变。像下面这样的 URL：

```
/App_v2/User/Page.aspx?action=show%20prop&prop_id=82742
```

已越来越少见，取而代之的是更简单、更简洁的格式，例如：

```
/to-rent/chicago/2303-silver-street
```

关注 URL 的结构有几个充分的理由。首先，搜索引擎会给予 URL 中的关键词相当高的权重。搜索“芝加哥租房”更有可能找到那个更简洁的 URL。其次，现在许多 Web 用户已经足够了解 URL，并欣赏通过在浏览器地址栏中键入 URL 进行导航的选项。第三，当人们理解 URL 的结构时，他们更有可能链接到它、与朋友分享，甚至通过电话大声朗读出来。第四，它不会将应用程序的技术细节、文件夹和文件名结构暴露给整个公共互联网，因此你可以自由更改底层实现，而不会破坏所有传入的链接。

在早期的框架中，实现简洁的 URL 很困难，但 ASP.NET MVC 默认使用 `System.Web.Routing` 功能来提供简洁的 URL。这让你可以控制 URL 模式及其与应用程序的关系，使你能够自由创建对用户有意义且有用的 URL 模式，而无需遵循预定义的模式。当然，这也意味着如果你愿意，可以轻松定义现代的 REST 风格 URL 模式。你将在第 13 章和第 14 章中找到关于路由和 URL 最佳实践的全面论述。

### 构建于 ASP.NET 平台的最佳部分之上

微软现有的 ASP.NET 平台提供了一套成熟且久经考验的组件和功能，用于开发高效且有效的 Web 应用程序。

首先，也是最明显的一点，由于 ASP.NET MVC 基于 .NET 平台，你可以灵活地使用任何 .NET 语言编写代码，并访问相同的 API 功能——不仅限于 MVC 本身，还包括庞大的 .NET 类库和丰富的第三方 .NET 库生态系统。

其次，现成的 ASP.NET 平台功能——例如母版页、表单身份验证、成员资格、角色、配置文件和国际化的功能——可以减少你开发和维护任何 Web 应用程序所需的代码量，并且这些功能在 MVC 框架中的使用效果与在经典 Web Forms 项目中一样好。你可以在 ASP.NET MVC 应用程序中重用一些 Web Forms 内置服务器控件，以及早期 ASP.NET 项目中的自定义控件（只要它们不依赖于 Web Forms 特定的概念，例如视图状态）。

### 现代化的 API

自 2002 年问世以来，微软的 .NET 平台不断发展，支持甚至定义了现代编程的最前沿技术。

ASP.NET MVC 4 是为 .NET 4.5 构建的，因此其 API 可以充分利用最新的语言和运行时创新，包括 `await` 关键字、扩展方法、Lambda 表达式、匿名类型和动态类型，以及语言集成查询 (LINQ)。MVC 框架的许多 API 方法和编码模式遵循了比早期平台更简洁、更具表现力的组合方式。

### ASP.NET MVC 是开源的

与之前的微软 Web 开发平台不同，你可以自由下载 ASP.NET MVC 的原始源代码，甚至可以修改并编译自己的版本。当你的调试线索指向系统组件，并且你想深入其代码（甚至阅读原始程序员的注释）时，这非常宝贵。如果你正在构建一个高级组件，并想了解存在哪些开发可能性，或者内置组件是如何实际工作的，这也很有用。

此外，如果你不喜欢某些功能的工作方式、发现了一个 bug，或者只是想访问某些原本无法访问的内容，那么这种能力也非常棒，因为你可以自己直接修改它。但是，你需要跟踪自己的更改，并在升级到框架的更新版本时重新应用它们。ASP.NET MVC 采用微软公共许可证 (Ms-PL, [`http://www.opensource.org/licenses/ms-pl.html`](http://www.opensource.org/licenses/ms-pl.html)) 授权，这是一个经开放源代码促进会 (OSI) 批准的开源许可证。这意味着你可以修改源代码、部署它，甚至以衍生项目的形式公开重新分发你的更改。你可以从 [`http://aspnetwebstack.codeplex.com`](http://aspnetwebstack.codeplex.com) 下载 MVC 源代码。

## 谁应该使用 ASP.NET MVC？

与任何新技术一样，ASP.NET MVC 的存在本身并不是采用它的令人信服的理由。在这里，我们将给出我们对 MVC 框架与最明显的替代方案相比的看法。我们尽量做到像两个撰写 MVC 框架书籍的人所能做到的那样公正，但我们知道我们的客观性是有限的。以下部分是基于技术的比较。在选择 Web 应用程序框架时，你还应考虑团队的技术水平、移植任何现有项目所需的工作量，以及你与技术来源的关系和信心。

### 与 ASP.NET Web Forms 的比较

我们已经详细阐述了传统 ASP.NET Web Forms 的弱点和局限性，以及 ASP.NET MVC 如何克服其中的许多问题。但这并不意味着 Web Forms 已经过时。微软反复声明，这两种技术都在积极开发和支持中，并且没有计划淘汰 Web Forms。在某些方面，两者之间的选择关乎开发理念。请考虑以下几点：

> * Web Forms 认为 UI 应该是**有状态的**，为此，它在 HTTP 和 HTML 之上增加了一个复杂的抽象层，利用视图状态和回传来创建有状态的效果。这使得它适用于拖放式的 Windows Forms 风格开发，即你可以将 UI 控件拖到画布上，并为其事件处理程序编写代码。

> * MVC 拥抱 HTTP 真正的无状态特性，与之协作而非对抗。MVC 框架要求你理解 Web 应用程序的实际工作原理。基于这种理解，它提供了一种简单、强大、现代的方法来编写 Web 应用程序，代码整洁，更易于长期扩展和维护，并且没有奇怪的复杂性和令人头疼的限制。

当然，在某些情况下，Web Forms 至少与 MVC 一样好，甚至可能更好。一个明显的例子是小型内网类型的应用程序，这些应用主要涉及将网格直接绑定到数据库表，或引导用户完成向导。当你无需担心带宽消耗或搜索引擎优化时，Web Forms 的拖放式开发优势可以盖过其缺点。

另一方面，如果你正在编写面向互联网的应用程序或更大的内网应用程序，你将会被 MVC 所提供的带宽效率、更好的浏览器兼容性以及对自动化测试的更好支持所吸引。

### 从 Web Forms 迁移到 MVC

如果你有一个现有的 ASP.NET Web Forms 项目，并考虑迁移到 MVC，那么你会很高兴地发现这两种技术可以在同一个应用程序中共存。这为逐步迁移现有应用程序提供了机会，特别是当应用程序被分层，并且领域模型或业务逻辑与 Web Forms 页面分离时。在某些情况下，你甚至可以有意识地将应用程序设计为这两种技术的混合体。

## 与 Ruby on Rails 的比较

Rails 已成为其他 Web 平台比较的基准。在 Microsoft .NET 世界中的开发者和公司会发现 ASP.NET MVC 更容易采用和学习，而在 Linux 或 Mac OS X 上使用 Python 或 Ruby 的开发者和公司会发现通往 Rails 的道路更顺畅。你不太可能从 Rails 迁移到 ASP.NET MVC，反之亦然。这两种技术在范围上存在一些真正的差异。

Rails 是一个**整体式**的开发平台，这意味着它处理完整的堆栈，从数据库源代码控制，到 ORM，再到使用控制器和动作处理请求——所有这些都内置了自动化测试工具。

ASP.NET MVC 框架专注于使用控制器和动作以 MVC 模式处理 Web 请求。它没有内置的 ORM 工具、内置的自动化测试工具或用于管理数据库迁移的系统。这是因为 .NET 平台已经为这些功能提供了极其丰富的选择，你可以使用其中任何一个。例如，如果你在寻找 ORM 工具，你可以使用 NHibernate、Subsonic、微软的 Entity Framework，或许多其他可用的成熟解决方案。这就是 .NET 平台的奢侈之处，尽管这确实意味着这些组件不像 Rails 中的等效组件那样与 ASP.NET MVC 紧密集成。

## 与 MonoRail 的比较

MonoRail 是一个更早的基于 .NET 的 MVC Web 应用程序平台，作为开源 Castle 项目的一部分创建，自 2003 年开始开发。在许多方面，MonoRail 充当了 ASP.NET MVC 的原型。MonoRail 展示了如何将类似 Rails 的 MVC 架构构建在 ASP.NET 之上，并建立了微软实现中使用的模式、实践和术语。

我们不认为 MonoRail 是一个严重的竞争对手。它可能是 Redmond 之外创建的最流行的 .NET Web 应用程序平台，并且在当时确实获得了相当广泛的采用。然而，自 ASP.NET MVC 发布以来，很少再听到 MonoRail 项目的消息。.NET Web 开发世界中热情和创新的势头现在集中在 ASP.NET MVC 上。

### ASP.NET MVC 4 的新特性

MVC 框架的第 4 版在版本 3 的基础上提供了许多改进。有一些重要的新功能，例如对 **Web API** 应用程序的支持（我们在第 25 章中描述）、对移动设备的支持（第 24 章）以及一些用于向客户端发送内容的有用优化技术（第 24 章）。

此外，还有许多小的改进，例如 Razor 视图的简化语法、在 MVC 应用程序中提供核心配置信息的更好组织系统，以及 Visual Studio MVC 项目的一些新模板选项。

### 总结

在本章中，我们描述了 Web 开发如何从 CGI 可执行文件的原始沼泽以惊人的速度发展到最新的高性能、符合标准、敏捷的平台。我们回顾了 ASP.NET Web Forms（微软自 2002 年以来的主要 Web 平台）的优势、弱点和局限性，以及更广泛的 Web 开发行业的变化，这些变化迫使微软用新事物来回应。

你看到了 ASP.NET MVC 平台如何解决 ASP.NET Web Forms 的弱点，以及其现代设计如何为想要编写高质量、可维护代码的开发人员带来优势。

在下一章中，你将看到 MVC 框架的实际应用，学习产生所有这些好处的简单机制。到第 7 章时，你将准备好构建一个真实的电子商务应用程序，它具有清晰的架构、适当的关注点分离、自动化测试以及精美简约的标记。

## 第 2 章

![Image](img/3squ.jpg)

## 你的第一个 MVC 应用程序

欣赏一个软件开发框架的最佳方式就是直接上手使用它。在本章中，你将使用 ASP.NET MVC 框架创建一个简单的数据输入应用程序。我们将一步一步地进行，以便你可以看到 ASP.NET MVC 应用程序是如何构建的。为了保持简单，我们暂时会跳过一些技术细节；但别担心——如果你是 MVC 新手，你会发现有很多内容让你感兴趣。当我们使用某些东西而不解释时，我们会提供参考章节，你可以在其中找到所有细节。

### 准备工作

开发 MVC 4 应用程序所需的唯一准备工作就是安装 Visual Studio 2012，它包含了入门所需的一切，包括用于运行和调试 MVC 应用程序的内置应用服务器、用于开发数据库驱动应用程序的免费版 SQL Server、用于单元测试的工具，当然还有代码编辑器、编译器和调试器。

Visual Studio 2012 有多个不同的版本，但我们将使用微软免费提供的版本，名为 `Visual Studio Express 2012 for Web`。微软为付费版 Visual Studio 添加了一些不错的功能，但你在本书中并不需要它们，而且你在本书中看到的所有截图均使用 Express 版截取，你可以从 [`http://www.microsoft.com/visualstudio/eng/products/visual-studio-express-products`](http://www.microsoft.com/visualstudio/eng/products/visual-studio-express-products) 下载。Visual Studio 2012 Express 有多个不同版本，每个版本用于不同类型的开发——请确保你获取的是支持 MVC 应用程序的 Web 版本。

安装好 Visual Studio 后，你就可以开始工作了。微软确实大幅提升了 Visual Studio Express 的功能范围，你无需其他任何东西即可跟随本书学习。

![Image](img/square.jpg) **提示**    本书全程使用 Windows 8，但你也可以在早期版本的 Windows 上愉快地使用 Visual Studio 2012 开发 MVC 4 应用程序。有关支持的版本和补丁级别的详细信息，请参阅 Visual Studio 2012 的系统要求。

### 创建新的 ASP.NET MVC 项目

我们将从在 Visual Studio 中创建一个新的 MVC 项目开始。从 `File` 菜单中选择 `New` ![Image](img/U002.jpg)`Project`，打开 `New Project` 对话框。如果你在 Visual C# 部分选择了 Web 模板，你会看到可用的项目类型之一是 ASP.NET MVC 4 Web Application。选择此项目类型，如图 2-1 所示。

![Image](img/9781430242369_Fig02-01.jpg)

*图 2-1\. Visual Studio MVC 4 项目模板*

![Image](img/square.jpg) **警告**          Visual Studio 2012 同时支持 MVC 3 和 MVC 4，因此你也会看到旧模板与新模板并列。创建新项目时，请小心选择正确的模板。

将新项目名称设置为 `PartyInvites`，然后点击 `OK` 按钮继续。你会看到另一个对话框，如图 2-2 所示，它要求你在三种不同类型的 MVC 项目模板中进行选择。

![Image](img/9781430242369_Fig02-02.jpg)

*图 2-2\. 选择 MVC 4 项目类型*

不同的 MVC 项目模板会创建具有不同基本功能支持（如身份验证、导航和视觉样式）的项目。在本章中，我们将保持简单。选择 `Empty` 选项，它会创建一个具有基本文件夹结构但不包含任何创建 MVC 应用所需文件的项目。我们将在本章中逐步添加所需的文件，并解释每一步的操作。

点击 `OK` 按钮创建新项目。

![Image](img/square.jpg) **注意**   在图 2-2 中，你可以看到一个下拉菜单，用于指定项目的视图引擎。随着 MVC 3 的发布，微软引入了一种名为 Razor 的改进版*视图引擎*，我们将在本书中全程使用 Razor。我们建议你也这样做。但如果你想使用常规的 ASP.NET 视图引擎（称为 ASPX 引擎），可以在此处选择。我们将在第 5 章和第 18 章中详细解释 Razor 以及视图引擎的作用。

Visual Studio 创建项目后，你会在 `Solution Explorer` 窗口中看到许多文件和文件夹。这是 MVC 4 项目的默认结构。你现在可以尝试运行应用程序，方法是选择 `Debug` 菜单中的 `Start Debugging`（如果提示你启用调试，只需点击 `OK` 按钮）。你可以在图 2-3 中看到结果。由于我们从空项目模板开始，应用程序没有任何可运行的内容，因此我们看到一个 404 Not Found 错误。

![Image](img/9781430242369_Fig02-03.jpg)

*图 2-3\. 尝试运行空项目*

完成后，请务必关闭显示错误的浏览器窗口，或返回 Visual Studio 并从 `Debug` 菜单中选择 `Stop Debugging` 来停止调试。

Visual Studio 会打开浏览器来显示项目，你可以通过图 2-4 所示的工具栏菜单更改所使用的浏览器。你可以看到我们安装了 `Microsoft Internet Explorer` 和 `Google Chrome`。

![Image](img/9781430242369_Fig02-04.jpg)

*图 2-4. 更改 Visual Studio 用于运行项目的浏览器*

本书全程将使用 Internet Explorer 10。如今所有现代 Web 浏览器都相当不错，但我们坚持使用 IE，因为我们知道它被广泛安装。

### 添加第一个控制器

在 MVC 架构中，传入的请求由*控制器*处理。在 ASP.NET MVC 中，控制器只是简单的 C# 类（通常继承自框架内置的控制器基类 `System.Web.Mvc.Controller`）。控制器中的每个公共方法被称为*操作方法*，这意味着你可以通过某个 URL 从 Web 调用它来执行操作。MVC 的惯例是将控制器放在名为 `Controllers` 的文件夹中，Visual Studio 在创建项目时已经为我们创建了这个文件夹。你不必遵循这个惯例或大多数其他 MVC 惯例，但我们建议你这样做——至少因为这有助于你理解本书中的示例。

要向项目添加控制器，请在 Visual Studio 的 `解决方案资源管理器` 窗口中右键单击 `Controllers` 文件夹，然后从弹出菜单中选择 `添加`，再选择 `控制器`，如图 2-5 所示。

![图片](img/9781430242369_Fig02-05.jpg)

*图 2-5. 向 MVC 项目添加控制器*

当 `添加控制器` 对话框出现时，将名称设置为 `HomeController`，如图 2-6 所示。这是另一个惯例：我们给控制器起的名称应该具有描述性，并以 `Controller` 结尾。

![图片](img/9781430242369_Fig02-06.jpg)

*图 2-6. 设置控制器的名称*

对话框中的 `支架选项` 部分允许我们使用包含常用功能的模板创建控制器。我们不打算使用此功能，因此请确保在 `模板` 菜单中选择了 `空 MVC 控制器` 项，如图所示。

点击 `添加` 按钮创建控制器。Visual Studio 将在 `Controllers` 文件夹中创建一个名为 `HomeController.cs` 的新 C# 代码文件，并打开它进行编辑。我们在清单 2-1 中列出了 Visual Studio 放入类文件的默认内容。你可以看到该类名为 `HomeController`，它派生自 `System.Web.Mvc.Controller`。

*清单 2-1. `HomeController` 类的默认内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            return View();
        }
    }
}
```

开始使用 MVC 的一个好方法是对控制器类进行一些简单的更改。编辑 `HomeController.cs` 文件中的代码，使其与清单 2-2 匹配——我们已突出显示更改，以便更容易看到。

*清单 2-2. 修改 `HomeController` 类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

public string Index() {
return "Hello World";
        }
    }
}
```

我们没有创建什么令人兴奋的东西，但这可以作为一个很好的演示。我们更改了名为 `Index` 的操作方法，使其返回字符串 `"Hello, world"`。通过从 Visual Studio 的 `调试` 菜单中选择 `开始调试` 再次运行项目。浏览器将显示 `Index` 操作方法的结果，如图 2-7 所示。

![图片](img/9781430242369_Fig02-07.jpg)

*图 2-7. 控制器操作方法输出的结果*

### 理解路由

除了模型、视图和控制器之外，MVC 应用程序还使用 ASP.NET 的*路由系统*，该系统决定 URL 如何映射到特定的控制器和操作。当 Visual Studio 创建 MVC 项目时，它会添加一些默认路由以便我们开始使用。你可以请求以下任何 URL，它们将被定向到 `HomeController` 上的 `Index` 操作：

> *   `/`

> *   `/Home`

> *   `/Home/Index`

因此，当浏览器请求 `http://yoursite/` 或 `http://yoursite/Home` 时，它会返回 `HomeController` 的 `Index` 方法的输出。你可以通过更改浏览器中的 URL 来亲自尝试。目前，它将是 `http://localhost:61982/`，但端口部分可能不同。如果你在 URL 后附加 `/Home` 或 `/Home/Index` 并按回车键，你将看到 MVC 应用程序返回相同的 `Hello World` 结果。

这是一个遵循 MVC 惯例带来好处的很好例子。在这种情况下，惯例是我们将有一个名为 `HomeController` 的控制器，并且它将是 MVC 应用程序的起点。Visual Studio 为新项目创建的默认路由假设我们将遵循此惯例。由于我们*确实*遵循了惯例，我们获得了对上述 URL 的支持。

如果我们*没有*遵循惯例，我们将需要修改路由以指向我们创建的任何控制器。对于这个简单的示例，默认配置就足够了。

![图片](img/square.jpg) **提示** 你可以通过打开 `Global.asax.cs` 文件来查看和编辑路由配置。在第 7 章中，你将设置自定义路由条目，在第 13 章和第 14 章中，你将了解更多关于路由功能的内容。

#### 渲染网页

上一个示例的输出不是 HTML——它只是字符串 `"Hello World"`。要生成对浏览器请求的 HTML 响应，我们需要创建一个*视图*。

### 创建并渲染视图

我们需要做的第一件事是修改 `Index` 操作方法，如清单 2-3 所示。

*清单 2-3. 修改控制器以渲染视图*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

        public ViewResult Index() {
            return View();
        }
    }
}
```

清单 2-3 中的更改以粗体显示。当从操作方法返回 `ViewResult` 对象时，我们是在指示 MVC 渲染一个视图。我们通过调用不带参数的 `View` 方法来创建 `ViewResult`。这告诉 MVC 渲染该操作的*默认*视图。

如果此时运行应用程序，你会看到 MVC 框架试图找到一个默认视图来使用，如图 2-8 所示的错误消息。

![Image](img/9781430242369_Fig02-08.jpg)

*图 2-8. MVC 框架试图寻找默认视图*

这条错误消息非常有帮助。它不仅解释了 MVC 无法为我们的操作方法找到视图，还显示了它查找的位置。这是 MVC 约定的另一个很好的例证：视图通过命名约定与操作方法关联。我们的操作方法名为 `Index`，控制器名为 `Home`，从图 2-8 中可以看到，MVC 试图在 `Views` 文件夹中找到具有该名称的不同文件。

要创建视图，请停止调试器，然后在 `HomeController.cs` 代码文件中右键单击操作方法（方法名或方法体内部），从弹出菜单中选择 `添加视图`。这将打开 `添加视图` 对话框，如图 2-9 所示。

![Image](img/9781430242369_Fig02-09.jpg)

*图 2-9. 添加视图对话框*

取消选中`使用布局或母版页`。在此示例中我们不使用布局，但我们将在第 7 章中看到它们的使用。单击`添加`按钮，Visual Studio 将在`Views/Home`文件夹中创建一个名为`Index.cshtml`的新文件。如果你回头查看图 2-8 中的错误消息，你会看到这个新文件正是 MVC 试图查找的文件之一。

![Image](img/square.jpg) **提示** `.cshtml`文件扩展名表示将由 Razor 处理的 C# 视图。MVC 的早期版本依赖于 ASPX 视图引擎，其视图文件扩展名为`.aspx`。

Visual Studio 会打开`Index.cshtml`文件进行编辑。你会看到该文件主要包含 HTML。例外是看起来像这样的部分：

```
@{
    Layout = null;
}
```

这是一个将由 Razor 视图引擎解释的表达式。这是一个非常简单的示例。它只是告诉 Razor 我们选择不使用母版页。我们暂时忽略 Razor，稍后再回来讨论。对`Index.cshtml`文件进行添加，如清单 2-4 中以粗体显示的部分。

*清单 2-4. 向视图 HTML 添加内容*

```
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
    <div>
        Hello World (from the view)
    </div>
</body>
</html>
```

添加的内容显示了另一个简单的消息。从`调试`菜单中选择`开始调试`来运行应用程序并测试我们的视图。你应该会看到类似于图 2-10 的内容。

![Image](img/9781430242369_Fig02-10.jpg)

*图 2-10. 测试视图*

当我们第一次编辑`Index`操作方法时，它返回一个字符串值。这意味着 MVC 除了将字符串值原样传递给浏览器外，什么也没做。现在`Index`方法返回一个`ViewResult`，我们指示 MVC 渲染一个视图并返回 HTML。我们没有告诉 MVC 应该使用哪个视图，因此它使用命名约定自动找到一个。约定是视图具有操作方法的名称，并包含在以控制器命名的文件夹中——`~/Views/Home/Index.cshtml`。

除了字符串和`ViewResult`对象之外，我们还可以从操作方法返回其他结果。例如，如果我们返回一个`RedirectResult`，我们会导致浏览器重定向到另一个 URL。如果我们返回一个`HttpUnauthorizedResult`，我们会强制用户登录。这些对象统称为`操作结果`，它们都派生自`ActionResult`类。操作结果系统允许我们在操作中封装和重用常见的响应。随着本书的深入，我们将告诉你更多关于它们的信息，并展示一些复杂的用法。

### 添加动态输出

Web 应用程序平台的全部意义在于构建和显示*动态*输出。在 MVC 中，控制器的工作是构建一些数据并将其传递给视图，视图负责将其渲染为 HTML。

将数据从控制器传递到视图的一种方法是使用`ViewBag`对象，它是`Controller`基类的一个成员。`ViewBag`是一个动态对象，你可以为其分配任意属性，使这些值在随后渲染的任何视图中可用。清单 2-5 演示了在`HomeController.cs`文件中以这种方式传递一些简单的动态数据。

*清单 2-5. 设置一些视图数据*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View();
        }
    }
}
```

当我们为`ViewBag.Greeting`属性赋值时，我们为视图提供了数据。`ViewBag`是动态对象的一个示例，而`Greeting`属性在我们赋值之前并不存在——这使我们能够以自由流畅的方式将数据从控制器传递到视图，而无需提前定义类。

我们在视图中再次引用`ViewBag.Greeting`属性来获取数据值，如清单 2-6 所示，该清单显示了对`Index.cshtml`文件所做的更改。

*清单 2-6. 检索 ViewBag 数据值*

```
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
    <div>
        @ViewBag.Greeting World (from the view)
    </div>
</body>
</html>
```

清单 2-6 中添加的内容是一个 Razor 表达式。当我们在控制器的`Index`方法中调用`View`方法时，MVC 框架会定位`Index.cshtml`视图文件，并要求 Razor 视图引擎解析文件内容。Razor 会查找像我们在清单中添加的表达式并处理它们——在此示例中，处理表达式意味着将我们在操作方法中分配给`ViewBag.Greeting`属性的值插入到视图中。

属性名`Greeting`没有什么特别之处；你可以将其替换为任何属性名，效果相同，并且你可以通过为多个属性赋值，将多个数据值从控制器传递到视图。通过运行项目，我们可以看到第一个动态 MVC 输出，如图 2-11 所示。

![Image](img/9781430242369_Fig02-11.jpg)

*图 2-11. 来自 MVC 的动态响应*

### 创建简单的数据输入应用程序

在本章剩余部分，我们将通过构建一个简单的数据输入应用程序，来探索更多基本的 MVC 特性。本节我们会加快节奏，目标是演示 MVC 的实际应用，因此会跳过一些关于幕后工作原理的解释。但别担心——我们将在后续章节中深入探讨这些主题。

#### 场景设定

假设一位朋友决定举办新年除夕派对，并请我们创建一个网站，让受邀者能够在线回复（RSVP）。她提出了四个关键功能：

> * 显示派对信息的主页

> * 可用于回复的表单

> * 回复表单的验证功能，验证后显示感谢页面

> * 回复完成后，将结果通过电子邮件发送给派对主办方

在接下来的小节中，我们将基于本章开头创建的 MVC 项目进行扩展，并添加这些功能。首先，运用之前学过的知识，我们可以在现有视图中添加一些描述派对细节的 HTML，从而完成列表中的第一项。清单 2-7 展示了我们对`Views/Home/Index.cshtml`文件所做的修改。

*清单 2-7. 显示派对详情*

```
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
    <div>
        @ViewBag.Greeting World (from the view)
        <p>We're going to have an exciting party.<br />
        (To do: sell it better. Add pictures or something.)
        </p>
    </div>
</body>
</html>
```

我们已经迈出了第一步。运行应用程序，你会看到派对详情——好吧，目前只是占位符，但你应该能理解——如图图 2-12 所示。

![Image](img/9781430242369_Fig02-12.jpg)

*图 2-12. 向视图添加 HTML*

#### 设计数据模型

在 MVC 中，*M* 代表*模型*，它是应用程序最重要的部分。模型是对现实世界对象、过程和规则的表示，这些定义了应用程序的*领域*。模型通常被称为*领域模型*，包含构成应用程序世界的 C# 对象（称为*领域对象*）以及操作这些对象的方法。视图和控制器以一致的方式将领域暴露给客户端，一个设计良好的 MVC 应用程序始于一个精心设计的模型，然后以此为核心添加控制器和视图。

对于 `PartyInvites` 应用程序，我们不需要复杂的模型，但会创建一个名为 `GuestResponse` 的领域类。该对象将负责存储、验证和确认回复信息。

## 添加模型类

MVC 的惯例是将构成模型的类放在 `Models` 文件夹中。在 `解决方案资源管理器` 窗口中右键点击 `Models`，从弹出菜单中选择 `添加`，然后选择 `类`。将文件名设置为 `GuestResponse.cs`，点击 `添加` 按钮创建类。编辑类的内容，使其与清单 2-8 一致。

![Image](img/square.jpg) **提示** 如果菜单中没有 `类` 选项，可能是因为你还在运行 Visual Studio 调试器。Visual Studio 在运行应用程序时会限制对项目所做的修改。

*清单 2-8. GuestResponse 领域类*

```
namespace PartyInvites.Models {
    public class GuestResponse {
        public string Name { get; set; }
        public string Email { get; set; }
        public string Phone { get; set; }
        public bool? WillAttend { get; set; }
    }    
}
```

![Image](img/square.jpg) **提示** 你可能注意到 `WillAttend` 属性是一个*可为空*的 `bool` 类型，这意味着它可以为 `true`、`false` 或 `null`。我们将在本章后面的“添加验证”部分解释这样设计的原因。

### 链接操作方法

我们的应用程序目标之一是包含一个回复表单，因此需要在 `Index.cshtml` 视图中添加一个指向该表单的链接，如清单 2-9 所示。

*清单 2-9. 添加指向回复表单的链接*

```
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
    <div>
        @ViewBag.Greeting World (from the view)
       <p>We're going to have an exciting party.<br />
       (To do: sell it better. Add pictures or something.)
       </p>
       @Html.ActionLink("RSVP Now", "RsvpForm")
    </div>
</body>
</html>
```

`Html.ActionLink` 是一个 HTML *辅助方法*。MVC 框架内置了一系列辅助方法，方便渲染 HTML 链接、文本输入框、复选框、选择框甚至自定义控件。`ActionLink` 方法接受两个参数：第一个是链接中显示的文本，第二个是用户点击链接时要执行的操作。我们将在第 19 章到第 21 章中介绍其他 HTML 辅助方法。你可以在图 2-13 中看到我们添加的链接。

![Image](img/9781430242369_Fig02-13.jpg)

*图 2-13. 向视图添加链接*

如果将鼠标悬停在浏览器中的链接上，你会看到链接指向 `http://yourserver/Home/RsvpForm`。`Html.ActionLink` 方法检查了应用程序的 URL 路由配置，并确定 `/Home/RsvpForm` 是控制器 `HomeController` 上名为 `RsvpForm` 的操作对应的 URL。请注意，与传统的 ASP.NET 应用程序不同，MVC 的 URL 并不对应物理文件。每个操作方法都有自己的 URL，MVC 使用 ASP.NET 路由系统将这些 URL 转换为操作。

#### 创建操作方法

如果点击链接，你会看到 `404 Not Found` 错误。这是因为我们还没有创建与 `/Home/RsvpForm` URL 对应的操作方法。为此，我们需要在 `HomeController` 类中添加一个名为 `RsvpForm` 的方法，如清单 2-10 所示。

*清单 2-10. 向控制器添加新的操作方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View();
        }

        public ViewResult RsvpForm() {
            return View();
        }
    }
}
```

### 添加强类型视图

我们将为 `RsvpForm` 操作方法添加一个视图，但这次的做法会略有不同——我们将创建一个*强类型*视图。强类型视图旨在呈现特定的领域类型，如果我们指定要处理的类型（本例中为 `GuestResponse`），MVC 就能创建一些有用的快捷方式，让操作更简便。

![Image](img/square.jpg) **注意**   请确保在继续操作之前已编译 MVC 项目。如果你创建了 `GuestResponse` 类但尚未编译，MVC 将无法为此类型创建强类型视图。要编译应用程序，请从 Visual Studio 的 `生成` 菜单中选择 `生成解决方案`。

在 `RsvpForm` 操作方法内部右键单击，然后从弹出菜单中选择 `添加视图` 来创建视图。在 `添加视图` 对话框中，勾选 `创建强类型视图` 选项，并从下拉菜单中选择 `GuestResponse`。取消勾选 `使用布局或母版页`，并确保 `Razor` 被选为视图引擎，且 `支架模板` 选项设置为 `空`，如图 2-14 所示。

![Image](img/9781430242369_Fig02-14.jpg)

*图 2-14. 添加强类型视图*

点击 `添加` 按钮，Visual Studio 将创建一个名为 `RvspForm.cshtml` 的新文件并打开它进行编辑。你可以在清单 2-11 中看到其初始内容。你会注意到，这又是一个骨架 HTML 文件，但它包含一个 `@model` Razor 表达式。稍后你将看到，这正是强类型视图及其便利性的关键所在。

*清单 2-12. RsvpForm.cshtml 文件的初始内容*

```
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
    <div>

    </div>
</body>
</html>
```

### 构建表单

既然我们已经创建了强类型视图，就可以构建 `RsvpForm.cshtml` 的内容，使其成为一个用于编辑 `GuestResponse` 对象的 HTML 表单。请编辑视图，使其与清单 13 一致。

*清单 2-13. 创建表单视图*

# ASP.NET MVC HTML辅助方法详解

## 视图与模型绑定

```razor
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
    @using (Html.BeginForm()) {
        <p>你的姓名: @Html.TextBoxFor(x => x.Name) </p>
        <p>你的邮箱: @Html.TextBoxFor(x => x.Email)</p>
        <p>你的电话: @Html.TextBoxFor(x => x.Phone)</p>
        <p>
            你会参加吗？
            @Html.DropDownListFor(x => x.WillAttend, new[] {
                new SelectListItem() {Text = "是的，我会参加",
                    Value = bool.TrueString},
                new SelectListItem() {Text = "不，我来不了",
                    Value = bool.FalseString}
            }, "选择一个选项")
        </p>
        <input type="submit" value="提交 RSVP" />
    }
</body>
</html>
```

对于 `GuestResponse` 模型类的每个属性，我们使用一个 HTML 辅助方法来呈现合适的 HTML `input` 控件。这些方法允许你使用 lambda 表达式来选择 `input` 元素所关联的属性，如下所示：

```razor
@Html.TextBoxFor(x => x.Phone)
```

HTML `TextBoxFor` 辅助方法会生成一个 `input` 元素的 HTML，将 `type` 参数设置为 `text`，并将 `id` 和 `name` 属性设置为 `Phone`（所选领域类属性的名称），如下所示：

```html
<input id="Phone" name="Phone" type="text" value="" />
```

这个便捷功能之所以有效，是因为我们的 `RsvpForm` 视图是强类型的，并且我们已经告诉 MVC，`GuestResponse` 是我们希望用此视图呈现的类型，因此 HTML 辅助方法可以通过 `@model` 表达式推断出我们要从哪个数据类型读取属性。

如果你不熟悉 C# lambda 表达式，不必担心。我们在第 4 章中提供了概述——但使用 lambda 表达式的一种替代方法是将模型类型属性的名称作为字符串来引用，如下所示：

```razor
@Html.TextBox("Email")
```

我们发现 lambda 表达式技术可以防止我们输错模型类型属性的名称，因为 Visual Studio IntelliSense 会弹出并让我们自动选择属性，如图 2-15 所示。

![Image](img/9781430242369_Fig02-15.jpg)

*图 2-15. HTML 辅助方法中 lambda 表达式的 Visual Studio IntelliSense*

另一个便捷的辅助方法是 `Html.BeginForm`，它会生成一个配置为回发到操作方法的 HTML 表单元素。由于我们没有向该辅助方法传递任何参数，它假定我们希望回发到同一个 URL。一个巧妙的技巧是将其包裹在 C# 的 `using` 语句中，如下所示：

```csharp
@using (Html.BeginForm()) {
    ...表单内容放在这里...
}
```

通常，像这样使用时，`using` 语句确保对象在超出作用域时被释放。例如，它常用于数据库连接，以确保查询完成后立即关闭连接。（`using` 关键字的这种用法与将命名空间中的类引入类作用域的用法不同。）

`HtmlBeginForm` 辅助方法不是释放对象，而是在超出作用域时关闭 HTML `form` 元素。这意味着 `Html.BeginForm` 辅助方法会创建表单元素的两个部分，如下所示：

```html
<form action="/Home/RsvpForm" method="post">
    ...表单内容放在这里...
</form>
```

如果你不熟悉 C# 对象的释放，不必担心。这里的关键是演示如何使用 HTML 辅助方法创建表单。当你运行应用程序并点击 `RSVP Now` 链接时，可以在 `RsvpForm` 视图中看到该表单。图 2-16 显示了结果。

![Image](img/9781430242369_Fig02-16.jpg)

*图 2-16. RspvForm 视图*

![Image](img/square.jpg) **注意** 这不是一本关于 CSS 或 Web 设计的书。在大多数情况下，我们将创建外观可能被描述为过时的示例（尽管我们更喜欢用*经典*这个词，感觉不那么贬义）。MVC 视图生成非常干净和纯粹的 HTML，并且你可以完全控制元素的布局以及它们被分配到的类，因此使用设计工具或现成模板来美化你的 MVC 项目将毫无问题。

## 处理表单

我们尚未告知 MVC 在表单提交至服务器时应执行何种操作。目前，点击 `提交 RSVP` 按钮只会清空你在表单中输入的所有内容。这是因为表单会回发至 `Home` 控制器中的 `RsvpForm` 操作方法，而该方法仅指示 MVC 重新渲染视图。

![图片](img/square.jpg) **注意** 你可能会惊讶于视图重新渲染时输入数据会丢失。如果是这样，你可能一直使用 ASP.NET Web Forms 开发应用程序，它会在这种情况下自动保留数据。稍后我们将展示如何使用 MVC 实现相同的效果。

为了接收并处理提交的表单数据，我们将采取一个巧妙的方法。我们将添加第二个 `RsvpForm` 操作方法，以创建以下内容：

- **响应 HTTP `GET` 请求的方法**：`GET` 请求是浏览器在用户每次点击链接时通常发出的请求。此版本的操作方法将负责在用户首次访问 `/Home/RsvpForm` 时显示初始空白表单。

- **响应 HTTP `POST` 请求的方法**：默认情况下，使用 `Html.BeginForm()` 渲染的表单会由浏览器作为 `POST` 请求提交。此版本的操作方法将负责接收提交的数据并决定如何处理。

在独立的 C# 方法中处理 `GET` 和 `POST` 请求有助于保持代码整洁，因为这两种方法具有不同的职责。两个操作方法都由相同的 URL 调用，但 MVC 会根据我们处理的是 `GET` 还是 `POST` 请求来确保调用正确的方法。清单 2-14 展示了我们需要对 `HomeController` 类进行的修改。

*清单 2-14. 添加支持 POST 请求的操作方法*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using PartyInvites.Models;

namespace PartyInvites.Controllers {
    public class HomeController : Controller {

        public ViewResult Index() {
            int hour = DateTime.Now.Hour;
            ViewBag.Greeting = hour < 12 ? "Good Morning" : "Good Afternoon";
            return View();
        }

        [HttpGet]
        public ViewResult RsvpForm() {
            return View();
        }

        [HttpPost]
        public ViewResult RsvpForm(GuestResponse guestResponse) {
            // TODO: 将回复通过电子邮件发送给聚会组织者
            return View("Thanks", guestResponse);
        }
    }
}
```

我们为现有的`RsvpForm`操作方法添加了`HttpGet`特性。这告诉MVC此方法应仅用于`GET`请求。然后，我们添加了一个重载版本的`RsvpForm`，它接受一个`GuestResponse`参数并应用了`HttpPost`特性。该特性告诉MVC这个新方法将处理`POST`请求。请注意，我们还导入了`PartyInvites.Models`命名空间——这只是为了让我们能够引用`GuestResponse`模型类型，而无需限定类名。我们将在后续章节中解释清单中添加的内容是如何工作的。

### 使用模型绑定

`RsvpForm`操作方法的第一个重载渲染了与之前相同的视图。它生成了图2-16中所示的表单。第二个重载由于参数的存在而更有趣，但考虑到该操作方法将响应HTTP `POST`请求而被调用，并且`GuestResponse`类型是一个C#类，这两者是如何关联的呢？

答案是`模型绑定`，这是MVC一个极其有用的功能，它解析传入的数据，并使用HTTP请求中的键/值对来填充领域模型类型的属性。这个过程与使用HTML辅助方法的过程相反；也就是说，在创建要发送给客户端的表单数据时，我们生成了HTML `input`元素，其中`id`和`name`属性的值派生自模型类属性名称。

相比之下，通过模型绑定，`input`元素的名称被用来设置模型类实例中属性的值，然后该实例被传递给我们的支持`POST`的操作方法。

模型绑定是一个强大且可自定义的功能，它消除了直接处理HTTP请求的繁琐和辛劳，让我们能够使用C#对象，而不是处理`Request.Form[]`和`Request.QueryString[]`值。作为参数传递给我们的操作方法的`GuestResponse`对象会自动填充表单字段中的数据。我们将在第22章中深入探讨模型绑定的细节，包括如何自定义它。

#### 渲染其他视图

`RsvpForm`操作方法的第二个重载还演示了如何告诉MVC响应请求时渲染特定视图，而不是默认视图。以下是相关语句：

```
return View("Thanks", guestResponse);
```

对`View`方法的这个调用告诉MVC查找并渲染一个名为`Thanks`的视图，并将我们的`GuestResponse`对象传递给该视图。要创建我们指定的视图，请右键单击`HomeController`方法之一，然后从弹出菜单中选择`添加视图`。将视图名称设置为`Thanks`，如图2-17所示。

![图片](img/9781430242369_Fig02-17.jpg)

*图2-17. 添加Thanks视图*

我们将创建另一个强类型视图，因此在`添加视图`对话框中勾选该复选框。我们为视图选择的数据类必须与使用`View`方法传递给视图的类相对应，因此请确保从下拉列表中选择了`GuestResponse`。确保未勾选`使用布局或母版页`选项，`视图引擎`设置为`Razor`，并且`支架模板`选项设置为`空`。

点击`添加`创建新视图。由于该视图与`Home`控制器关联，MVC将视图创建为`~/Views/Home/Thanks.cshtml`。编辑新视图，使其与清单2-15匹配——我们已突出显示需要添加的标记。

*清单2-15. Thanks视图*

```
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
    <div>
        <h1>感谢您，@Model.Name！</h1>
        @if (Model.WillAttend == true) {
            @:很高兴您能来。饮料已经在冰箱里了！
        } else {
            @:很遗憾您不能来，但感谢您让我们知道。
        }            
    </div>
</body>
</html>
```

`Thanks`视图使用Razor根据传递给`RsvpForm`操作方法中`View`方法的`GuestResponse`属性的值来显示内容。Razor的`@model`运算符指定了视图强类型化的领域模型类型。要访问领域对象中属性的值，我们使用`Model.PropertyName`。例如，要获取`Name`属性的值，我们调用`Model.Name`。如果Razor语法看起来难以理解，请不要担心——我们将在第5章中详细解释。

现在我们已经创建了`Thanks`视图，就有了一个使用MVC处理表单的基本工作示例。

在Visual Studio中启动应用程序，点击`立即RSVP`链接，在表单中添加一些数据，然后点击`提交RSVP`按钮。你将看到如图2-18所示的结果（如果你的名字不是Joe并且你表示无法参加，结果可能会有所不同）。

![图片](img/9781430242369_Fig02-18.jpg)

*图2-18. 渲染后的Thanks视图*

### 添加验证

现在我们可以为应用程序添加验证功能了。如果不这样做，用户可能会输入无意义的数据，甚至提交空表单。

在MVC应用程序中，验证通常应用于领域模型，而非用户界面。这意味着我们在一个地方定义验证条件，该条件会在任何使用模型类的地方生效。ASP.NET MVC支持使用`System.ComponentModel.DataAnnotations`命名空间中的特性来声明验证规则。清单2-16展示了如何将这些特性应用于`GuestResponse`模型类。

*清单2-16. 为GuestResponse模型类应用验证*

```
using System.ComponentModel.DataAnnotations;

namespace PartyInvites.Models {
    public class GuestResponse {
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

验证规则以粗体显示。MVC会自动检测这些特性，并在模型绑定过程中使用它们来验证数据。请注意，我们已导入包含验证的命名空间，因此可以直接引用它们，无需限定名称。

![Image](img/square.jpg) **提示**   如前所述，我们对`WillAttend`属性使用了可为null的`bool`类型。这样做是为了能够应用`Required`验证特性。如果使用常规的`bool`类型，通过模型绑定接收的值只能是`true`或`false`，我们将无法判断用户是否选择了值。可为null的`bool`类型有三种可能的值：`true`、`false`和`null`。如果用户未选择值，则会使用`null`值，这将导致`Required`特性报告验证错误。

我们可以使用控制器类中的`ModelState.IsValid`属性来检查是否存在验证问题。清单2-17展示了如何在启用`POST`的`RsvpForm`操作方法中执行此操作。

*清单2-17. 检查表单验证错误*

```
...
[HttpPost]
public ViewResult RsvpForm(GuestResponse guestResponse) {
    if (ModelState.IsValid) {
        // TODO: 将回复通过电子邮件发送给聚会组织者
        return View("Thanks", guestResponse);
    } else {
        // 存在验证错误
        return View();
    }
}
...
```

如果没有验证错误，我们像之前一样告诉 MVC 渲染 `Thanks` 视图。如果存在验证错误，我们通过调用不带任何参数的 `View` 方法重新渲染 `RsvpForm` 视图。

当出现错误时，仅仅显示表单是不够的——我们需要向用户提供一些关于问题所在以及为何无法接受其表单提交的提示。为此，我们在 `RsvpForm` 视图中使用 `Html.ValidationSummary` 辅助方法，如清单 2-18 所示。

`清单 2-18. 使用 Html.ValidationSummary 辅助方法`

```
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
    @using (Html.BeginForm()) {
        @Html.ValidationSummary()
        <p>您的姓名：@Html.TextBoxFor(x => x.Name) </p>
        <p>您的电子邮件：@Html.TextBoxFor(x => x.Email)</p>
        <p>您的电话：@Html.TextBoxFor(x => x.Phone)</p>
        <p>
            您会参加吗？
            @Html.DropDownListFor(x => x.WillAttend, new[] {
                new SelectListItem() {Text = "是的，我会参加",
                    Value = bool.TrueString},
                new SelectListItem() {Text = "不，我来不了",
                    Value = bool.FalseString}
            }, "选择一个选项")
        </p>
        <input type="submit" value="提交 RSVP" />
    }
</body>
</html>
```

如果没有错误，`Html.ValidationSummary` 方法会在表单中创建一个隐藏的列表项作为占位符。MVC 会使该占位符可见，并添加验证特性定义的错误消息。您可以在图 2-19 中看到其显示效果。

![Image](img/9781430242369_Fig02-19.jpg)

`图 2-19. 验证摘要`

在满足应用于 `GuestResponse` 类的所有验证约束之前，用户不会看到 `Thanks` 视图。请注意，我们输入到表单中的数据被保留下来，并在渲染带有验证摘要的视图时再次显示。这是模型绑定带来的另一个好处。

![Image](img/square.jpg) `注意`   如果您使用过 ASP.NET Web Forms，您会知道 Web Forms 有一个“服务器控件”的概念，它通过将值序列化到名为 `__VIEWSTATE` 的隐藏表单字段中来保持状态。ASP.NET MVC 模型绑定与 Web Forms 的服务器控件、回发或视图状态概念无关。ASP.NET MVC 不会向渲染的 HTML 页面中注入隐藏的 `__VIEWSTATE` 字段。

### 高亮无效字段

用于创建文本框、下拉列表及其他元素的 HTML 辅助方法，具备一项非常实用的特性，可与模型绑定配合使用。该机制不仅能保留用户在表单中输入的数据，还能高亮显示未通过验证检查的特定字段。

当模型类属性验证失败时，HTML 辅助方法会生成略有不同的 HTML。例如，以下是在无验证错误时，调用 `Html.TextBoxFor(x => x.Name)` 所生成的 HTML：

```
<input data-val="true" data-val-required="Please enter your name" id="Name" name="Name"
    type="text" value="" />
```

而当用户未提供值（由于我们在 `GuestResponse` 模型类的 `Name` 属性上应用了 `Required` 特性，这属于验证错误）时，同一调用生成的 HTML 如下：

```
<input class="input-validation-error" data-val="true" data-val-required="Please enter your
name" id="Name" name="Name" type="text" value="" />
```

我们已用粗体标出了差异。该辅助方法添加了一个名为 `input-validation-error` 的类。我们可以利用此特性，创建一个包含此类及其他由不同 HTML 辅助方法应用的 CSS 样式的样式表。

MVC 项目的惯例是将 CSS 样式表等静态内容放入名为 `Content` 的文件夹中。我们通过在解决方案资源管理器中右键单击 `PartyInvites` 项目，然后从弹出菜单中选择 `添加` ![Image](img/U002.jpg) `新建文件夹` 来创建 `Content` 文件夹。接着，右键单击 `Content` 文件夹，选择 `添加` ![Image](img/U002.jpg) `新建项`，并在 `添加新项` 对话框中选择 `样式表` 项，从而创建了样式表。我们将样式表命名为 `Site.css`，这也是使用非 `空` 的 MVC 模板创建项目时 Visual Studio 使用的默认名称。你可以在清单 2-19 中查看 `Content/Site.css` 文件的内容。

`清单 2-19. Content/Site.css 文件的内容`

```
.field-validation-error    {color: #f00;}
.field-validation-valid    { display: none;}
.input-validation-error    { border: 1px solid #f00; background-color: #fee; }
.validation-summary-errors { font-weight: bold; color: #f00;}
.validation-summary-valid  { display: none;}
```

要使用此样式表，我们需要在 `RsvpForm` 视图的 `head` 部分添加一个新的引用，如清单 2-20 所示。向视图添加 `link` 元素的方式与向常规静态 HTML 文件添加的方式相同。

`清单 2-20. 向 RsvpForm 视图添加 link 元素`

# 第 3 章

## 完成示例

我们示例应用程序的最后一个要求是将已完成的 RSVP 通过电子邮件发送给我们的朋友，即派对组织者。我们可以通过添加一个操作方法，使用 .NET Framework 中的电子邮件类来创建和发送电子邮件。不过，我们将改用 `WebMail` 辅助方法。它并非 MVC 框架的一部分，但确实能让我们在不陷入设置其他发送电子邮件方式的细节中完成此示例。

![Image](img/square.jpg) **注意**    我们使用 `WebMail` 辅助方法是因为它能让我们以最小的努力演示发送电子邮件。然而，通常情况下，我们更倾向于将此功能放在操作方法中。我们将在第 3 章描述 MVC 架构模式时解释原因。

我们希望电子邮件在渲染 `Thanks` 视图时发送。清单 2-21 显示了我们需要应用的更改。

*清单 2-21\. 使用 WebMail 辅助方法*

```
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
    @{
        try {
            WebMail.SmtpServer = "smtp.example.com";
            WebMail.SmtpPort = 587;
            WebMail.EnableSsl = true;
            WebMail.UserName = "mySmtpUsername";
            WebMail.Password = "mySmtpPassword";
            WebMail.From = "rsvps@example.com";

            WebMail.Send("party-host@example.com", "RSVP Notification",
                Model.Name + " is " + ((Model.WillAttend ?? false) ? "" : "not")
                    + "attending");

        } catch (Exception) {
            @:<b>Sorry - we couldn't send the email to confirm your RSVP.</b>
        }
    }
    <div>
        <h1>Thank you, @Model.Name!</h1>
        @if (Model.WillAttend == true) {
            @:It's great that you're coming. The drinks are already in the fridge!
        } else {
            @:Sorry to hear that you can't make it, but thanks for letting us know.
        }            
    </div>
</body>
</html>
```

我们添加了一个 Razor 表达式，使用 `WebMail` 辅助方法来配置电子邮件服务器的详细信息，包括服务器名称、服务器是否需要 SSL 连接以及帐户详细信息。配置完所有详细信息后，我们使用 `WebMail.Send` 方法发送电子邮件。

我们将所有电子邮件代码都包含在 `try...catch` 块中，以便在电子邮件未发送时提醒用户。我们通过在 `Thanks` 视图的输出中添加一段文本来实现这一点。更好的做法是在无法发送电子邮件时显示一个单独的错误视图，但在我们的第一个 MVC 应用程序中，我们希望保持简单。

## 总结

在本章中，我们创建了一个新的 MVC 项目，并用它构建了一个简单的 MVC 数据输入应用程序，让您初步了解了 MVC 框架的架构和方法。我们跳过了一些关键特性（包括 Razor 语法、路由和自动化测试），但将在后续章节中深入探讨这些主题。

在下一章中，我们将探讨本书中会一直使用的 MVC 架构、设计模式和技术。

---

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link rel="stylesheet" type="text/css" href="~/Content/Site.css" />
    <title>RsvpForm</title>
</head>
<body>
    @using (Html.BeginForm()) {
        @Html.ValidationSummary()
        <p>Your name: @Html.TextBoxFor(x => x.Name) </p>
        <p>Your email: @Html.TextBoxFor(x => x.Email)</p>
        <p>Your phone: @Html.TextBoxFor(x => x.Phone)</p>
        <p>
            Will you attend?
            @Html.DropDownListFor(x => x.WillAttend, new[] {
                new SelectListItem() {Text = "Yes, I'll be there",
                    Value = bool.TrueString},
                new SelectListItem() {Text = "No, I can't come",
                    Value = bool.FalseString}
            }, "Choose an option")
        </p>
        <input type="submit" value="Submit RSVP" />
    }
</body>
</html>
```

![Image](img/square.jpg) **提示**    如果你曾使用过 MVC 3，可能会期望我们通过将 `href` 属性指定为 `@Href("~/Content/Site.css")` 或 `@Url.Content("~/Content/Site.css")` 来将 CSS 文件添加到视图中。在 MVC 4 中，Razor 会自动检测以 `~/` 开头的属性，并自动为你插入 `@Href` 或 `@Url` 调用。

现在，当提交的数据导致验证错误时，将显示更直观的验证错误，如图 2-20 所示。

![Image](img/9781430242369_Fig02-20.jpg)

*图 2-20\. 自动高亮显示的验证错误*