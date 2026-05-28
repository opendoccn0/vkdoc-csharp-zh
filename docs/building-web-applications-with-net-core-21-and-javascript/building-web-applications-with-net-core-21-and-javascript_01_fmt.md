# 地标

1. 封面
2. 目录
3. 正文

![封面图片](img/978-1-4842-5352-6_CoverFigure.jpg) ISBN `978-1-4842-5351-9` e-ISBN `978-1-4842-5352-6` [`doi.org/10.1007/978-1-4842-5352-6`](https://doi.org/10.1007/978-1-4842-5352-6) © Philip Japikse, Kevin Grossnicklaus, Ben Dewey 2020 本作品受版权保护。出版商保留所有权利，无论是整体还是部分材料，具体包括翻译、重印、重用插图、朗诵、广播、以缩微胶卷或任何其他物理方式复制，以及电子改编、计算机软件或现在已知或以后开发的类似或不同方法的传输或信息存储与检索。本书中可能出现商标名称、徽标和图像。我们并非在每次出现商标名称、徽标或图像时都使用商标符号，而是仅以编辑方式使用这些名称、徽标和图像，以利于商标所有者，且无意侵犯商标权。本出版物中对商品名称、商标、服务标志及类似术语的使用，即使未明确标识，也不应被视为对其是否受所有权保护的表达意见。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。本书通过 `Springer Science+Business Media New York` 在全球图书贸易中发行，地址：`233 Spring Street, 6th Floor, New York, NY 10013`。电话：`1-800-SPRINGER`，传真：`(201) 348-4505`，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。`Apress Media, LLC` 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 `Springer Science + Business Media Finance Inc` (`SSBM Finance Inc`)。`SSBM Finance Inc` 是一家特拉华州公司。

*献给 Amy、Coner、Logan 和 Skylar。没有你们的支持和耐心，这部作品永远不会问世。爱你们。*

*——Philip Japikse*

## 引言

本书的想法源于一次会议演讲者之间关于如何跟上技术发展步伐的讨论。这不仅涉及 .NET 生态系统中快速且革命性的变化，还包括 JavaScript 框架的激增。我对小组说：

“需要有一本书旨在让读者快速掌握 ASP.NET 5，并帮助他们就使用哪个 JavaScript 框架（如果有的话）做出明智的决定。问题在于，关于流行 JavaScript 框架的资料过于详尽。我们需要一本书，它提供足够的信息来做出明智的决定，而无需花费数周时间去学习一个可能并不合适的框架。遵循精益思想中的*快速失败*原则。”

小组陷入一片沉默。他们都看着我说：“好主意！你打算什么时候写？”

于是，本书的第一版诞生了，至少在概念上是如此。虽然我知道自己可以处理本书中关于 .NET Core 的部分，但对于本书的后半部分，我实际上是一个客户，因为（当时）我对现代 JavaScript 框架知之甚少。我联系了两位老朋友 Ben 和 Kevin，问他们是否有兴趣撰写本书的后半部分。我知道他们深入参与了众多 JavaScript 框架，是完善写作团队的绝佳人选。

本版涵盖 `(.NET Core 2.1)`，这是 .NET Core 的当前长期支持（LTS）版本。这也是仍能与 `.NET Framework` 配合使用的 `.NET Core` 版本。

## 本书的目标

经过多次讨论，我们为本书确定了两个主要目标。第一个目标是让 .NET 开发人员快速掌握 .NET Core，包括 `Entity Framework (EF) Core` 和 `ASP.NET Core`。第二个目标是涵盖不同的 JavaScript 框架、客户端构建工具和 TypeScript。每个 Web 应用程序都将包含相同的用户界面和功能，并且都将使用相同的 `ASP.NET Core` RESTful 服务和数据库作为后端。

### 介绍 SpyStore 数据库

为了使示例应用程序保持合理的规模，我们选择了 `IBuySpy` 数据库的一个衍生版本。该数据库作为示例应用程序随 `.NET Framework 1.1 SDK` 一起发布，此后我一直将其衍生版本用作测试模型。该数据库设计（在本书中重新命名为 *SpyStore*）足够简单，可用于清晰教学，但又足够完整，可作为编写本书的坚实、可行基础。图 1 显示了 `SpyStore` 数据库的 ERD 图。

![../images/416920_2_En_BookFrontmatter_Fig1_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig1_HTML.jpg)

图 1

`SpyStore` 数据库

### 介绍 SpyStore 网站

基于 `SpyStore` 数据库以及我们想要为每个框架展示的功能列表，用户界面由我们的合著者之一 Ben Dewey 完全重新构思和创建。该网站非常简单，包含以下页面。

#### 主页

主页同时也是产品列表页面，展示**特色产品**。也可以通过选择页面顶部动态创建的菜单项，为每个**类别**显示产品。右上角有购物车和订单历史页面的链接，以及搜索框。图 2 显示了列出特色产品的主页。

![../images/416920_2_En_BookFrontmatter_Fig2_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig2_HTML.jpg)

图 2

显示特色产品的主页

该网站也是响应式的，会根据视口改变其用户界面。图 3 显示了在移动设备上查看的主页。

![../images/416920_2_En_BookFrontmatter_Fig3_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig3_HTML.jpg)

图 3

移动设备上的主页

#### 详情/添加到购物车页面

产品详情页面兼作添加到购物车页面。它在标准视图下如图 4 所示，在移动设备上如图 5 所示。

![../images/416920_2_En_BookFrontmatter_Fig5_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig5_HTML.jpg)

图 5

移动设备上的产品详情/添加到购物车页面

![../images/416920_2_En_BookFrontmatter_Fig4_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig4_HTML.jpg)

图 4

产品详情/添加到购物车页面

#### 购物车页面

购物车页面展示了应用程序中的大部分工作，包括添加、删除和更新购物车记录的方法。购物车页面在标准视图下如图 6 所示。移动视图没有区别，只是尺寸更小。

![../images/416920_2_En_BookFrontmatter_Fig6_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig6_HTML.jpg)

图 6

购物车页面

#### 订单历史页面

订单历史页面显示客户订单的所有主要行详细信息。全屏版本如图 7 所示，移动设备版本如图 8 所示。

![../images/416920_2_En_BookFrontmatter_Fig8_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig8_HTML.jpg)

图 8

移动设备上的订单历史页面

![../images/416920_2_En_BookFrontmatter_Fig7_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig7_HTML.jpg)

图 7

订单历史页面

#### 订单详情页面

订单详情页面显示订单的所有详细信息，图 9 展示了标准视图，图 10 展示了移动设备上的视图。

![../images/416920_2_En_BookFrontmatter_Fig10_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig10_HTML.jpg)

图 10

移动设备上的订单详情页面

![../images/416920_2_En_BookFrontmatter_Fig9_HTML.jpg](img/416920_2_En_BookFrontmatter_Fig9_HTML.jpg)

图 9

订单详情页面

## 本书的组织结构

本书分为两部分，与本书的目标保持一致。第一部分侧重于 .NET Core，使用 `Entity Framework Core` 构建数据访问层，使用 `ASP.NET Core` 构建 RESTful 服务，最后，将 `SpyStore` 网站构建为 `ASP.NET Core` Web 应用程序。

第二部分涵盖客户端构建工具（如 `Gulp`、`NPM` 和 `Web Pack`）、`TypeScript`，然后使用 JavaScript 框架、`Angular` 和 `React` 构建 `SpyStore` 网站。JavaScript 应用程序使用第一部分中构建的 `ASP.Net Core RESTful` 服务作为服务端点。

# 第一部分：.NET Core 2.1

第一部分介绍如何构建一个端到端的 `.NET Core 2.1` 应用程序。要创建并运行本书此部分的代码，您可以使用任何支持 `ASP.NET Core` 和 `.NET Core` 的集成开发环境（IDE）：`Visual Studio 2019`、`Visual Studio for Mac`、`Visual Studio Code`，或商业 IDE，例如 `JetBrains` 的 `Rider`。

第 1 章“介绍 .NET Core”介绍了 `.NET Core` 及其相关框架 `ASP.NET Core` 和 `Entity Framework Core`。本章首先解释了 `.NET Core` 的一些目标、组成、支持生命周期以及 `NuGet` 与 `.NET Core` 之间的关系。本章涵盖了安装开发工具以及使用命令行和 `Visual Studio` 创建解决方案和项目。

第 2 章“介绍 Entity Framework Core”涵盖了 `Entity Framework` 的基础知识，从使用对象关系映射器的基本原理和 `EF Core` 的组件开始。在解释了查询执行的工作原理之后，介绍了用于 `EF Core` 的 `.NET Core CLI` 命令。在本书的最后部分，您将向 `SpyStore` 解决方案中的项目添加适当的 `NuGet` 包。

第 3 章“使用 Entity Framework Core 构建数据访问层，第 1 部分”首先构建继承的 `DbContext` 类和所有应用程序实体。在通过迁移更新数据库后，再次使用 `EF Core` 迁移将结构化查询语言（`SQL`）Server 对象（视图/存储过程/函数）添加到应用程序和数据库中。在 `SQL Server` 组件就位后，将计算列添加到实体中，并再次更新数据库以匹配应用程序模型。最后一部分为数据访问层构建所有视图模型。

第 4 章“完成数据访问层”首先深入介绍创建、读取、更新和删除（`CRUD`）操作如何与 `Entity Framework Core` 协同工作。在创建一组自定义异常后，创建应用程序的仓库。数据访问层的最后一个组件是创建一组工具来用数据初始化数据库。数据访问层完成后，本章的其余部分将探讨数据访问层的自动化测试。

第 5 章“介绍 ASP.NET Core”全面介绍了 `ASP.NET Core`，包括与 `ASP.NET MVC` 和 `ASP.NET WebAPI` 相比的变化。它还解释了 Web 应用程序和 `RESTful` 服务使用的常见功能，例如路由、模型绑定、过滤器以及项目配置和启动。然后，本章介绍了 `ASP.NET Core` 中新增的功能，例如内置的依赖注入、新的配置系统以及如何运行和调试 `ASP.NET Core` 应用程序的变化。

第 6 章“使用 ASP.NET Core MVC 服务构建 RESTful 服务”涵盖了使用 `ASP.NET Core` 构建 `RESTful` 服务的具体细节，然后逐步完成创建 `SpyStore.Service` 项目的所有代码。项目完成后，为服务和数据库添加 `Docker` 支持，并使用自动化测试对服务进行测试。

第 7 章“使用 ASP.NET Core 构建 Web 应用程序，第 1 部分”开始了使用 `ASP.NET Core` 构建 `SpyStore` Web 应用程序的过程。这包括创建自定义验证属性、特定于应用程序的视图模型和应用程序配置。创建一个 `HttpClientFactory` 来集中管理与 `ASP.NET` 服务的所有通信。最后一部分为应用程序添加所有控制器、操作方法（`Action Methods`）和路由。

第 8 章“使用 ASP.NET Core 完成 Web 应用程序”首先介绍了视图结果、`Razor` 和布局，然后深入完成 Web 应用程序。接下来，本章介绍了 `ASP.NET Core` 的两个新功能——标签助手（`Tag Helpers`）和视图组件（`View Components`）。引入了 `LibraryManager` 来管理项目中的客户端库，并使用 `WebOptimizer` 来捆绑和压缩这些库。最后一部分涵盖了为应用程序构建所有视图。

至此，本书的 `.NET` 部分结束。

# 第二部分：客户端工具和 JavaScript 框架

第二部分扩展了第一部分中学到的信息，并介绍了构建现代 JavaScript 应用程序所需的架构模式。

第 9 章“JavaScript 应用程序工具”为 JavaScript 框架章节奠定了基础，并帮助您理解这些框架背后的核心功能。本章涵盖了无论您的团队选择哪个框架都需要掌握的核心知识。本章将引导您开始使用 `Node.js` 和 `NPM`，以便您可以在本地机器上运行 JavaScript。它还涵盖了模块加载器和打包器，例如 `SystemJS`、`WebPack` 和 `ParcelJS`，以帮助打包您的应用程序，使其能够在本地运行并部署到生产环境。

第 10 章“TypeScript 简介”向您介绍 `TypeScript` 语言的核心方面。`TypeScript` 将是后续章节中用于在 `Angular` 和 `React` 中构建 `SpyStore` 界面的语言。

第 11 章“使用 Angular 构建 Spy Store Web 应用程序”提供了使用 `Angular` 构建 `SpyStore` 应用程序的分步指南。在引导读者使用 `Visual Studio` 和 `ASP.NET Core` 设置一个基本的 `Angular` 应用程序之后，本章描述了 `Angular` 的核心架构组件。之后，本章的其余部分重点介绍如何将核心概念应用于应用程序的相关方面。

第 12 章“React”逐步介绍了使用 `React` 框架实现 `SpyStore` 应用程序的过程。将建立一个完整的开发和部署流程，并且 `React` 应用程序的核心结构在许多方面将与第 8 章中构建的 `Angular` 解决方案相似。这将使开发人员能够比较这两个框架，同时了解它们在实现相同界面时的不同之处。

# 源代码

本书中所有示例的源代码均位于以下 GitHub 仓库中：[`http://github.com/Apress/building-web-apps`](http://github.com/Apress/building-web-apps)。

# 致谢

## 菲利普·贾皮克斯
如果没有 `Apress` 出版社才华横溢（且耐心十足）的团队，本书的第一版将无法问世。本书的构想始于 `.NET Core` 仍被称为 `ASP.NET 5` 之时，而从 `ASP.NET 5` 到 `Visual Studio 2017` 的历程，至少可以说是相当有趣的。此外，如果没有我亲爱的妻子艾米，以及她为我付出的所有编辑时间（无偿地），让我的文字免于杂乱无章，这本书也无法完成。我还要感谢我的合著者们付出的辛勤努力。本书的目标是涵盖多种技术，如果没有他们对这项事业的奉献，这本书早就夭折了。最后，我必须感谢我的孩子们，感谢他们的耐心和理解。现在书已写完，我们可以去滑雪道上驰骋几圈了！

## 凯文·格罗斯尼克劳斯
首先，我要对菲尔和本给予我参与本书写作的机会表示万分感激。这是一段非常愉快的经历，我深感荣幸。同样要感谢 `Apress` 出版社的团队，感谢他们的耐心以及帮助整合所有内容。在技术的测试版周期内撰写相关文章总是充满挑战，而能让三位作者（包括像我这样一贯慢吞吞的人）共同完成，这简直值得颁发一枚奖章。接下来，我要感谢我在 `ArchitectNow` 的团队，他们促使我像职业生涯早期一样，始终紧跟技术前沿。我时常惊叹于我们每天能使用的众多酷炫技术和产品。话说回来，谁能想到我们在 2017 年会写这么多 JavaScript 呢？最后，感谢我出色的妻子琳达，以及我三个美丽的女儿亚历克西斯、艾米丽和汉娜，感谢你们容忍我花大量时间工作、写作或从事其他各种业余爱好。我非常爱你们！

## 本·杜威
我要感谢许多为本书的出版做出贡献的人。当菲尔带着为 `.NET` 开发人员和架构师创作一本书的梦想来找我，希望这本书能帮助团队应对现实世界中的挑战和决策时，我毫不犹豫地加入了。他的远见和方向帮助我们塑造了本书所呈现的完整故事。我还要感谢 `Apress` 及其出色的团队，在我们追逐 `Visual Studio 2017` 历经多个 `RC` 版本的变更和发布过程中，他们提供了帮助和指导。我的雇主 `Tallan`（[`www.tallan.com`](http://www.tallan.com)）一直支持我成长，并让我接触到全国各地的社区。他们允许我全年参加各种会议并发表演讲，并与我一起营造了一个尊重知识和优秀软件的环境。最重要的是，感谢我的家人，他们容忍我为了完成这本书而长时间工作，并始终支持我和我的热情。

## 关于作者与技术审稿人

## 关于作者

## 关于技术审稿人