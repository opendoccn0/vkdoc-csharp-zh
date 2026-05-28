![](img/A978-1-4842-2478-6_CoverFigure.jpg)

![A978-1-4842-2478-6_CoverFigure.jpg](img/A978-1-4842-2478-6_CoverFigure.jpg)Philip Japikse、Kevin Grossnicklaus 和 Ben Dewey 著《使用 `Visual Studio 2017` 构建 Web 应用程序：运用 `.NET Core` 与现代 JavaScript 框架》

![A416920_1_En_BookFrontmatter_Figa_HTML.png](img/A416920_1_En_BookFrontmatter_Figa_HTML.png)

本书作者引用的任何源代码或其他补充材料，读者均可通过本书在 `GitHub` 上的产品页面获取，网址为 [`www.apress.com/9781484224779`](http://www.apress.com/9781484224779)。如需更详细信息，请访问 [`http://www.apress.com/source-code`](http://www.apress.com/source-code)。`ISBN 978-1-4842-2477-9` `e-ISBN 978-1-4842-2478-6` `DOI 10.1007/978-1-4842-2478-6` 美国国会图书馆控制号：`2017947048` © Philip Japikse、Kevin Grossnicklaus 和 Ben Dewey 2017 本作品受版权保护。出版商保留所有权利，涉及材料的全部或部分内容，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理形式、以及信息存储与检索、电子改编、计算机软件，或目前已知或未来开发的类似或不同方法的权利。本书中可能出现商标名称、标识和图像。我们不会在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，无意侵犯商标权。本出版物中使用的商品名称、商标、服务标记及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的立场表达。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书采用无酸纸印刷，通过 `Springer Science+Business Media New York` 向全球图书贸易发行，地址：`233 Spring Street, 6th Floor, New York, NY 10013`。电话：`1-800-SPRINGER`，传真：`(201) 348-4505`，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。`Apress Media, LLC` 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 `Springer Science + Business Media Finance Inc (SSBM Finance Inc)`。`SSBM Finance Inc` 是一家特拉华州公司。献给 Amy、Coner、Logan 和 Skylar。没有你们的支持和耐心，这部作品永远不会问世。爱你们。——Philip Japikse

# 引言

本书的构思源于一次会议演讲者之间的讨论，主题是关于如何跟上技术发展的难题。这不仅涉及 `.NET` 生态系统中快速且革命性的变化，还包括 JavaScript 框架的激增。我对大家说：

“需要有一本书，旨在帮助人们快速掌握 `ASP.NET 5`，并帮助他们就使用哪种 JavaScript 框架（如果有的话）做出明智的决定。问题在于，关于流行 JavaScript 框架的资料过于详尽。我们需要一本提供足够信息、能够做出明智决策的书，而无需花费数周时间去学习一个可能并不合适的框架。遵循精益思想中的‘快速失败’原则。”

现场一片寂静。他们都看着我说：“好主意！你打算什么时候写？”

于是，这本书诞生了，至少在概念上是如此。我知道仅凭一己之力难以完成，因此我联系了两位老朋友 Ben 和 Kevin，询问他们是否有兴趣。我知道他们深入钻研了许多 JavaScript 框架，是完善写作团队的绝佳人选。

## 本书的目标

经过多次讨论，我们为本书确定了两个主要目标。第一个目标是帮助 `.NET` 开发者快速掌握 `Visual Studio 2017` 和 `.NET Core`，包括 `Entity Framework Core`、`Core MVC Services`（原 `Web API`）和 `Core MVC Web` 应用程序。第二个目标是涵盖三种不同的 JavaScript 框架（`Angular2`、`Aurelia` 和 `React`），以及客户端构建工具和 `TypeScript`。每个 Web 应用程序都将具有相同的用户界面和功能，并且都将使用相同的 `RESTful` 服务和数据库作为后端。

### 介绍 SpyStore 数据库

为了使示例应用程序保持合理的规模，我们决定采用 `IBuySpy` 数据库的一个衍生版本。该数据库作为 `.NET Framework 1.1 SDK` 中的示例应用程序发布，此后我一直将其衍生版本用作测试模型。该数据库设计（在本书中更名为 `SpyStore`）足够简单，适合清晰教学，但又足够完整，可作为编写本书的坚实、可用的基础。图 1 展示了 `SpyStore` 数据库的 `ER` 图。

![A416920_1_En_BookFrontmatter_Fig1_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig1_HTML.jpg)

图 1

`SpyStore` 数据库

### 介绍 SpyStore 网站

基于 `SpyStore` 数据库以及我们想要为每个框架展示的功能列表，用户界面由我们的合著者之一 Ben Dewey 完全重新构思并创建。该网站非常简单，包含以下站点地图。

#### 首页

首页同时也是产品列表页面，展示特色产品。通过选择页面顶部动态创建的菜单项，还可以按类别显示产品。右上角有购物车和订单历史页面的链接，以及搜索框。图 2 展示了列出特色产品的首页。

![A416920_1_En_BookFrontmatter_Fig2_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig2_HTML.jpg)

图 2

显示特色产品的首页

该网站也是响应式的，会根据视口改变其用户界面。图 3 展示了在移动设备上查看的首页。

![A416920_1_En_BookFrontmatter_Fig3_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig3_HTML.jpg)

图 3

移动设备上的首页

#### 详情/添加到购物车页面

产品详情页面兼作添加到购物车页面。图 4 展示了其标准视图，图 5 展示了其在移动设备上的视图。

![A416920_1_En_BookFrontmatter_Fig5_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig5_HTML.jpg)

图 5

移动设备上的产品详情/添加到购物车页面

![A416920_1_En_BookFrontmatter_Fig4_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig4_HTML.jpg)

图 4

产品详情/添加到购物车页面

#### 购物车页面

购物车页面展示了应用程序中的大部分工作，包括添加、删除和更新购物车记录的方法。图 6 展示了购物车页面的标准视图。移动视图没有区别，只是尺寸更小。

![A416920_1_En_BookFrontmatter_Fig6_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig6_HTML.jpg)

图 6

购物车页面

#### 订单历史页面

订单历史页面显示了客户订单的所有顶层详细信息。全屏版本如图 7 所示，移动设备版本如图 8 所示。

![A416920_1_En_BookFrontmatter_Fig8_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig8_HTML.jpg)

图 8

移动设备上的订单历史页面

![A416920_1_En_BookFrontmatter_Fig7_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig7_HTML.jpg)

图 7

订单历史页面

#### 订单详情页面

订单详情页面显示了订单的所有详细信息，其标准视图如图 9 所示，移动设备视图如图 10 所示。

![A416920_1_En_BookFrontmatter_Fig10_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig10_HTML.jpg)

图 10

移动设备上的订单详情页面

![A416920_1_En_BookFrontmatter_Fig9_HTML.jpg](img/A416920_1_En_BookFrontmatter_Fig9_HTML.jpg)

# 图 9

订单详情页面

## 本书的组织结构

本书分为两部分，与本书的目标保持一致。第一部分重点介绍 `Visual Studio 2017` 和 `.NET Core`，使用 `Entity Framework Core` 构建数据访问层，使用 `Core MVC Services`（以前称为 `Web API`）构建 `RESTful` 服务，最后使用 `ASP.NET Core MVC` 构建 `SpyStore` 网站。

第二部分涵盖客户端构建工具（如 `Gulp`、`NPM` 和 `Web Pack`）、`TypeScript`，然后使用 `Angular2`、`Aurelia` 和 `React` 构建 `SpyStore` 站点。这些站点使用第一部分中构建的 `SpyStore.Service` `RESTful` 服务作为服务端点。

### 第一部分：Visual Studio 2017 和 .NET Core

第一部分介绍如何使用 `Visual Studio 2017` 构建一个端到端的 `.NET Core` 应用程序。

第 1 章“`Entity Framework Core` 简介”从安装 `Visual Studio 2017` 和 `.NET Core SDK` 并创建解决方案和项目开始。然后介绍 `Entity Framework Core`、`CRUD` 操作和迁移。接着为一个表创建完整的数据访问层，并附带存储库和单元测试。

第 2 章“使用 `Entity Framework Core` 构建数据访问层”涵盖了此应用程序所需的其余 `Entity Framework` 概念。`SpyStore` 数据库中的其余表被添加到数据访问层中，并附带存储库、迁移和视图模型。最后一节从数据访问层构建自定义 `NuGet` 包。

第 3 章“使用 `ASP.NET Core MVC Services` 构建 `RESTful` 服务”在构建 `RESTful` 服务的背景下介绍了 `Core MVC`，然后为 `SpyStore` 数据库构建了 `RESTful` 服务。本章构建的服务将作为本书其余部分构建的所有 `Web` 应用程序的服务端点。

第 4 章“`ASP.NET Core MVC Web` 应用程序简介”通过添加操作和视图、包管理以及捆绑和压缩，完成了 `Core MVC` 的介绍。最后几节为应用程序构建了核心基础设施。

第 5 章“使用 `ASP.NET Core MVC` 构建 `SpyStore` 应用程序”涵盖了 `Core MVC` 中的两个新特性——标签助手和视图组件。涵盖了服务器端和客户端验证（包括自定义验证），然后构建了视图、控制器和操作以完成 `Core MVC Web` 应用程序。最后一节介绍了运行应用程序的不同方式。

至此，本书的 `.NET` 部分结束。

### 第二部分：客户端工具和 JavaScript 框架

第二部分扩展了第一部分中学到的知识，并介绍了构建现代 `JavaScript` 应用程序所需的架构模式。

第 6 章“`JavaScript` 应用程序工具”为后续的 `JavaScript` 框架章节奠定了基础，并帮助您理解后续章节之间存在的共性。无论您的团队选择哪种框架，都需要掌握一套核心知识。本章涵盖 `Node.js`、`NPM`、`Bower`、`Gulp`、`SystemJS` 和 `WebPack`。

第 7 章“`TypeScript` 简介”向您介绍 `TypeScript` 语言的核心方面。`TypeScript` 将是后续章节中用于在 `Angular` 和 `React` 中构建 `SpyStore` 界面的语言。

第 8 章“`Angular 2`”提供了使用 `Angular 2` 和 `Visual Studio 2017` 构建 `SpyStore` 应用程序的分步指南。在引导读者在 `Visual Studio` 中设置一个基本的 `Angular 2` 应用程序之后，本章描述了 `Angular` 的核心架构组件。之后，本章的其余部分重点介绍如何将核心概念应用于应用程序的相关方面。

第 9 章“`React`”逐步介绍了如何使用 `React` 和 `Visual Studio 2017` 实现 `SpyStore` 应用程序。所建立的开发工作流将围绕 `WebPack` 构建，`React` 应用程序的核心结构在许多方面将与第 8 章中构建的 `Angular` 解决方案相似。这将使开发人员能够比较这两个框架，同时了解它们在实现相同界面时的不同之处。

## 源代码

本书中所有示例的源代码均可从 `Apress` 网站下载。

## 致谢

**Philip Japikse**：如果没有 `Apress` 才华横溢（且耐心十足）的团队，这本书不可能问世。这本书的构想始于 `.NET Core` 仍被称为 `ASP.NET 5` 的时候，而从 `ASP.NET 5` 到 `Visual Studio 2017` 的历程，至少可以说是非常有趣的。同样，如果没有我亲爱的妻子 `Amy` 以及她花费大量时间为我进行文案编辑（免费），让我的文字免于杂乱无章，这本书也不可能完成。我还要感谢我的合著者们付出的辛勤努力。这本书的目标是涵盖多种技术，如果没有他们对这项事业的奉献，这本书早就夭折了。最后，我必须感谢我的孩子们的耐心和理解。现在书完成了，我们可以去滑雪坡上滑几圈了！

**Kevin Grossnicklaus**：首先，我想对 `Phil` 和 `Ben` 给予我参与这本书的机会表示万分感谢。这非常有趣，我也很荣幸能参与其中。同样要感谢 `Apress` 团队的耐心和帮助，让一切得以整合。在技术的测试版周期内撰写相关文章总是充满挑战，能让三位作者（包括像我这样一贯慢吞吞的人）一起完成，这值得获得某种奖章。接下来，要感谢我在 `ArchitectNow` 的团队，他们推动我像职业生涯早期一样，始终紧跟技术前沿。我常常对我们每天能使用的各种酷炫技术和产品感到惊叹。话说回来，谁知道我们在 2017 年会写这么多 `JavaScript` 呢？最后，感谢我出色的妻子 `Lynda` 和三个美丽的女儿 `Alexis`、`Emily` 和 `Hanna`：感谢你们容忍我花那么多时间工作、写作或从事其他各种随机的爱好。我非常爱你们！

**Ben Dewey**：我要感谢许多为这本书付出努力的人。当 `Phil` 带着为 `.NET` 开发者和架构师创作一本书的梦想来找我，希望这本书能帮助应对团队需要面对的现实世界挑战和决策时，我完全赞同。他的远见和方向帮助我们塑造了在这本书中呈现的完整故事。我还要感谢 `Apress` 及其出色的团队，在我们追逐 `Visual Studio 2017` 的变更和发布（历经多个 `RC` 版本）的过程中给予的帮助和指导。我的雇主 `Tallan`（[`http://www.tallan.com`](http://www.tallan.com)）一直支持我成长并接触全国各地的社区。他们允许我全年参加各种会议并发表演讲，并与我合作营造了一个尊重知识和优秀软件的环境。最重要的是，感谢我的家人，他们容忍我和我为了交付这本书而付出的长时间工作，并支持我和我的热情。

## 目录

### 第一部分：Visual Studio 2017 和 .NET Core

#### 第 1 章：介绍 Entity Framework Core

- `SpyStore` 数据库
- 安装 `Visual Studio 2017` 和 `.NET Core`
  - 安装 `Visual Studio`
  - 安装 `.NET Core SDK`
- `.NET Core` 命令行界面 (`CLI`)
- 创建和配置解决方案与项目
  - 创建解决方案和项目
  - 对项目文件的更改
  - 更新目标框架
- 使用 `NuGet` 包
  - 手动还原包
  - 添加项目引用
- 添加 `Entity Framework Core`
  - 向 `SpyStore.DAL` 项目添加 `EF` 包
  - 使用 `SpyStore.DAL.csproj` 文件安装/更新包
  - 向 `SpyStore.Models` 项目添加 `EF` 包
  - 向 `SpyStore.DAL.Tests` 项目添加包
- 构建基础
  - 理解 `DbContext` 类
  - 构建基础实体类
  - 添加 `Category` 模型类
  - 添加 `Categories` `DbSet`
- 迁移
  - 执行 `EF .NET CLI` 命令
  - 创建第一个迁移
  - 应用迁移
  - 创建迁移 `SQL` 脚本
- 使用 `Entity Framework` 理解 `CRUD` 操作
  - 创建记录
  - 读取记录
  - 更新记录
  - 删除记录
- 单元测试 `EF Core`
  - 创建 `CategoryTests` 类
  - 测试 `EF CRUD` 操作
- 添加核心仓库接口和基类
  - 添加 `IRepo` 接口
  - 添加基础仓库
  - 添加 `Category` 仓库
- 总结

#### 第 2 章：使用 Entity Framework Core 构建数据访问层

- `SpyStore` 数据库
- 导航属性和外键
- 处理显示名称
- 将 `EF` 与存储过程和函数混合使用
- 完成模型类
  - 更新 `Category` 模型
  - 添加 `Product` 模型
  - 添加 `Shopping Cart Record` 模型
  - 添加 `Order` 模型
  - 添加 `Order Detail` 模型
  - 添加 `Customer` 模型
- 更新 `StoreContext`
- 更新数据库以匹配模型
  - 创建迁移
  - 部署迁移

# 添加存储过程和用户定义函数 58

添加新迁移 59

实现 `Up()` 方法 59

实现 `Down()` 方法 60

更新数据库 60

添加 `OrderTotal` 计算字段 60

更新 `Order` 类 60

使 `OrderTotal` 成为计算列 60

添加新迁移并更新数据库 61

自动化迁移 61

添加视图模型 62

带 `Category` 信息的 `Product` 视图模型 62

带 `Product` 信息的 `Order Detail` 视图模型 63

带 `OrderDetails` 的 `Order` 视图模型 63

带 `Product` 信息的 `Cart Record` 视图模型 64

完成仓库 64

扩展接口 64

添加/更新仓库 67

用数据初始化数据库 75

创建示例数据 76

使用示例数据 78

在测试中使用初始化器 80

为数据访问库创建 NuGet 包 81

设置 NuGet 属性 81

创建 NuGet 包 81

总结 82

# 第 3 章：使用 ASP.NET Core MVC 服务构建 RESTful 服务 83

## 介绍 MVC 模式 83

### 模型 83

### 视图 83

### 控制器 84

## 介绍 ASP.NET Core MVC Web API 84

ASP.NET Core 和 .NET Core 84

依赖注入 85

确定运行时环境 85

路由 86

## 创建解决方案和核心 MVC 项目 87

为数据访问层添加包源 90

更新和添加 NuGet 包 90

ASP.NET Core “超级”包 91

## MVC 项目和文件 92

`Program.cs` 文件 92

`appsettings.json` 文件 93

`runtimeconfig.template.json` 文件 94

`Startup.cs` 文件 94

`Controllers` 文件夹 100

`wwwroot` 文件夹 100

`web.config` 文件 101

`launchsettings.json` 文件 101

## 控制器和动作 102

### 控制器 102

### 动作 102

### 一个示例控制器 104

### 异常过滤器 108

创建 `SpyStoreExceptionFilter` 108

为所有动作添加异常过滤器 110

## 构建控制器 110

`Category` 控制器 111

`Customer` 控制器 112

`Search` 控制器 113

`Orders` 控制器 113

`Product` 控制器 114

`Shopping Cart` 控制器 115

## 使用组合解决方案 118

单元测试解决方案 118

总结 118

# 第 4 章：介绍 ASP.NET Core MVC Web 应用程序 119

## 介绍 ASP.NET Core MVC 中的“V” 119

## 创建解决方案和核心 MVC 项目 120

更新和添加 NuGet 包 122

## 再谈路由 123

### 路由表 123

### URL 模板和默认值 123

## MVC Web 应用程序项目和文件 124

`Program.cs` 文件 124

`appsettings.json` 文件 124

`Startup.cs` 文件 124

`Controllers` 文件夹 126

`Views` 文件夹 126

`wwwroot` 文件夹 126

## 控制器、动作和视图 129

### `ViewResult` 129

### 视图 130

### 布局 133

### 分部视图 134

### 向视图发送数据 134

## 使用 Bower 进行包管理 135

更新和添加 Bower 包 136

Bower 执行 136

## 捆绑和压缩 137

### BundlerMinifier 项目 137

### 配置捆绑和压缩 137

### Visual Studio 集成 139

### .NET Core CLI 集成 141

## 创建 Web 服务定位器 142

### 创建 `IWebServiceLocator` 接口 142

### 创建 `WebServiceLocator` 类 142

### 将 `WebServiceLocator` 类添加到 DI 容器 143

## 创建 `WebAPICalls` 类以调用 Web API 服务 143

### 创建 `IWebApiCalls` 接口 143

### 创建基类代码 144

### 创建 `WebApiCalls` 类 148

### 将 `WebApiCalls` 类添加到 DI 容器 151

## 添加伪造的身份验证 151

### 构建身份验证辅助类 151

### 将 `AuthHelper` 类添加到 DI 容器 152

### 为伪造的身份验证创建动作过滤器 152

### 为所有动作添加动作过滤器 154

## 添加视图模型 154

总结 156

# 第 5 章：使用 ASP.NET Core MVC 构建 SpyStore 应用程序 157

## 标签助手 157

启用标签助手 159

### Form 标签助手 160

### Anchor 标签助手 160

### Input 标签助手 160

### TextArea 标签助手 161

### Select 标签助手 161

### Validation 标签助手 162

### Link 和 Script 标签助手 163

### Image 标签助手 163

### Environment 标签助手 163

### 自定义标签助手 163

## 构建控制器 164

`Products` 控制器 165

`Orders` 控制器 168

`Shopping Cart` 控制器 170

## 验证 176

### 服务器端验证 176

### 客户端验证 180

### 更新视图模型 182

## 视图组件 183

### 构建服务器端代码 183

### 构建客户端代码 186

### 调用视图组件 186

### 将视图组件作为自定义标签助手调用 186

## 更新和添加视图 187

`ViewImports` 文件 187

### 共享视图 187

### 购物车视图 195

### 订单视图 200

### 产品视图 203

## 运行应用程序 205

### 使用 Visual Studio 2017 205

### 使用 .NET 命令行界面 (CLI) 206

### 使用组合解决方案 206

总结 207

# 第二部分：客户端工具和 JavaScript 框架

# 第 6 章：JavaScript 应用程序工具 211

## 我们将涵盖哪些工具？ 211

## Node.js 212

手动安装 Node.js 212

使用 Chocolatey 包管理器安装 Node 213

设置 Visual Studio 以使用最新版本的 Node 213

Node.js 入门 214

## NPM 简介 215

保存项目依赖项 217

可执行包 218

本地安装包与全局安装包 220

## Bower 220

Bower 和 Visual Studio 222

安装 Bower 先决条件 222

安装 Git 222

安装 Bower 222

使用 Bower 223

安装 Bower 包 223

使用 Visual Studio 安装 Bower 包 224

## Gulp 227

安装 Gulp 228

使用 Gulp 复制文件 229

Gulp 中的依赖项 230

Visual Studio 中的任务运行器资源管理器 231

Gulp 总结 232

## 模块加载器 233

什么是模块 234

SystemJS 235

WebPack 237

总结 240

# 第 7 章：TypeScript 简介 241

## 为什么选择 TypeScript？ 241

## TypeScript 基础 242

TypeScript 语法概述 242

## 实现一个基本的 TypeScript 应用程序 253

设置示例项目 254

使用 TypeScript 文件 257

NPM 包 259

添加 TypeScript 261

总结 279

# 第 8 章：Angular 2 281

## 创建新的 Visual Studio Core 项目 281

项目文件 284

设置 `Startup` 类 284

NPM 安装 286

Gulp 设置 287

TypeScript 设置 287

## 主 SpyStore 应用组件设置 288

创建根 `index.html` 页面 289

创建根 `App` 组件 291

创建 `App` 模块 292

创建 Angular 引导程序 292

## 核心概念 293

### 应用程序初始化 293

### 组件 294

### 服务 295

### 模板 297

### 路由 300

## 构建 SpyStore Angular 应用 303

添加路由 303

连接到服务 306

路由参数 311

搜索页面 313

产品详情页面 316

购物车页面 320

结账 326

总结 328

# 第 9 章：React 329

## 解决方案概述 329

## 创建新的 Visual Studio Core 项目 330

项目文件 332

设置 `Startup` 类 333

NPM 包 334

TypeScript 设置 337

## 初始项目文件夹 338

WebPack 342

## React 简介 351

### 组件 351

### 应用程序组织 355

### 模型 356

### 服务 357

### 初始组件 361

### 路由 362

### `App` 组件 365

### `CategoryLinks` 组件 369

### `Products` 组件 371

### `ProductDetail` 组件 376

# 第一部分：Visual Studio 2017 和 .NET Core

## 第 1 章：介绍 Entity Framework Core 3

## 第 2 章：使用 Entity Framework Core 构建数据访问层 49

## 第 3 章：使用 ASP.NET Core MVC 服务构建 RESTful 服务 83

## 第 4 章：介绍 ASP.NET Core MVC Web 应用程序 119

## 第 5 章：使用 ASP.NET Core MVC 构建 SpyStore 应用程序 157

# 第二部分：客户端工具和 JavaScript 框架

## 第 6 章：JavaScript 应用程序工具 211

## 第 7 章：TypeScript 简介 241

## 第 8 章：Angular 2 281

## 第 9 章：React 329

Cart 组件 380

CartRecord 组件 384

其他想法 387

总结 388

索引 389

内容一览

关于作者 xix

关于技术审阅者 xxi

致谢 xxiii

引言 xxv

索引 389

关于作者和关于技术审阅者

关于作者

关于技术审阅者