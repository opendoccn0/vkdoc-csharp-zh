# 3. 使用 Material Design 设计主题

任何软件应用程序的成功都取决于许多关键因素。一个突出的因素是用户体验和呈现。最近，软件设计模式发生了重大转变：专业人士和组织正在寻求通过限制页面转换并使用异步服务器交互来交付解决方案。这种范式要求丰富的用户体验——如果没有它，任何应用程序都可能因无法满足期望而轻易失败。幸运的是，当今的浏览器，以及 CSS 和 JQuery 框架的持续创新，正在为最终用户提供前所未有的视觉呈现。

基于 jQuery 的 CSS 框架的相关性和重要性因多种原因而增长。以下是一些重要的原因：

*   支持不同设备的一站式解决方案
*   兼容多种浏览器和平台
*   设计单页应用程序
*   支持各种应用程序设计模型，例如 PhoneGap 和 Windows Store 应用

在本章中，我们将通过使用 Google 的 Material Design 语言来逐步创建良好的用户体验。在学习 Materialize CSS 的过程中，我们将为我们的汽车服务中心应用程序创建 CSS 模板。

## 响应式设计与新方法

近十年来，为满足各种需求而制造的智能设备经历了爆炸式增长。笔记本电脑、智能手机、平板电脑、可穿戴设备、游戏主机和虚拟现实设备的演进，给开发者带来了挑战，即如何提供支持大多数设备的一站式直观解决方案。响应式网页设计是一种设计网页解决方案的新方法，旨在确保用户无论使用何种设备都能获得良好的浏览体验。响应式设计主要利用 HTML 以及 CSS 和 JS 语言，为特定设备的浏览器提供优化的视觉体验。

响应式网页设计使 Web 应用能够在不同设备、屏幕尺寸、方向、浏览器、分辨率和操作系统上高效渲染。响应式设计可以通过媒体查询、流式网格和流式图像等技术来实现。

媒体查询允许我们针对同一网页，为屏幕、打印或手持设备等不同媒体类型设计不同的布局。根据媒体类型以及浏览器和设备的宽度与高度变化，我们可以配置页面的样式、字体和其他元素。使用流式网格设计，所有元素都与基础元素保持相对比例。高度和宽度不再以像素指定，而是以相对于其父容器的百分比来表示。图像默认是不可伸缩的，因此当屏幕尺寸改变时，它们会变形。流式图像技术可确保图像根据屏幕尺寸按比例调整大小；建议为较小的设备使用低分辨率图像。

幸运的是，大多数由 JavaScript 驱动的 CSS 框架都提供了所有这些技术。Bootstrap 是一个流行的开源前端 Web 框架，支持出色的响应式和移动优先设计。它通常被认为是该领域的先驱。其他框架，如 Foundation 和 Semantic UI，也提供了类似的功能。这些 CSS 框架大多使用 LESS 和 SASS 等动态样式表语言，这些语言会被处理成 CSS 样式表。动态样式表语言提供了巨大优势，包括用于响应式设计的可复用 CSS 方案、处理复杂和大型样式表的预处理能力、继承和特性导出，以及减少浏览器到服务器的 HTTP 请求次数。

响应式网页设计的趋势正在不断发展。一些关键趋势如下：

*   **精确简洁**：Web 应用的核心概念应该精确。它应该通过简洁明了的信息传达，并通过 Web 应用的主题清晰地表达出来。
*   **出色的排版和图标**：使用优秀的字体和图标来呈现内容总能吸引用户。
*   **充满活力的主题和独特的呈现**：大多数现代 Web 应用使用充满活力的新颖色彩组合，并将内容放置在合适的位置。
*   **优雅的输入控件设计**：所有 HTML 控件都应采用现代设计技术（例如 Material Design）提供的优雅设计。
*   **简化的导航**：易于使用的导航总能带来良好效果。
*   **无限滚动的内容**：用户更喜欢通过类似 Facebook 的信息流方式来获取信息。
*   **推送通知**：实时通知有助于用户与应用保持连接。

如今的 CSS 框架不仅能够提供这些特性，还支持各种应用模型。像 Adobe PhoneGap 和 Sencha Touch 这样的移动开发框架使用 HTML、JS 和 CSS 来创建典型的移动和平板应用。Windows 应用商店应用也可以使用 HTML、JS 和 CSS 框架进行开发。在任何开发模型中，响应式 CSS 框架都在整体设计和用户体验中扮演着关键角色。

Material Design 是 Google 开发的一种视觉设计语言，旨在更专注于视觉表现的基本构建块，并通过使用动画、过渡和阴影效果来增强它们。Material Design 的主要目标如下：

*   创建一种视觉语言，以创新的技术原则产生经典的设计标准。
*   开发一个统一的平台，提供一致的体验。

> **注意**
> 在 Material Design 问世之前，Web 应用是使用扁平化设计技术设计的。扁平化设计不是一种多维设计技术，不提供纹理、渐变或阴影。

Material Design 使用了诸如触感表面（多层堆叠）、像素密度和动画等特性。在 Material Design 中，排版、网格、空间、比例、颜色和图像在整个设计中起着至关重要的作用。元素被放置在具有清晰层次结构的定义空间中，并且设计大胆以在设计中脱颖而出。由于其多层结构，Material Design 元素易于交互；元素周围的动画给人一种与真实物体交互的感觉。新的开源 CSS 框架已使用 Material Design 构建，以提供响应式网页设计。这些框架为最终用户在与 Web 应用交互时提供了非常好的用户体验。

在本书中，我们将使用一个支持响应式网页设计并采用 Material Design 概念的最新 CSS 框架。

## 关于 Materialize CSS

Materialize CSS 是一个基于 Material Design 的现代、响应式前端框架。它由卡内基梅隆大学的一个学生团队于 2014 年开发。它是一个基于 MIT 许可证的开源框架。

> **注意**
> 有关 Materialize CSS 作者的更多信息，请访问 [`http://materializecss.com/about.html`](http://materializecss.com/about.html)。

与 Bootstrap 类似，Materialize 支持 12 列响应式布局以及偏移。Materialize 支持各种导航菜单，并通过其拖出式菜单对移动端导航提供了出色的支持。它默认使用 Roboto 字体，可以轻松更改为任何其他字体系列。Materialize 提供了一套良好的辅助工具，用于在各种设备上格式化、对齐和渲染文本。它默认还支持渲染图像和视频等媒体内容的响应式支持。

Materialize CSS 支持以下附加特性：

*   不同的表单样式、按钮和输入控件。内置支持轮播、可折叠面板、功能发现提示、对话框、选项卡和 Scrollspy 等元素。
*   面包屑导航显示用户的当前位置，进度指示器显示任务状态。
*   支持用于显示通知的徽章、用于固定消息位置的图钉，以及用于显示来自不同对象的不同内容的卡片。
*   集合和分页的不同样式。
*   对媒体内容的出色支持，以及广泛的图标集。
*   内置对模态弹出窗口的支持。
*   效果和过渡，例如图像视差、淡入/淡出和波纹效果。

Materialize 可以通过两种方式应用于 Web 应用：通过 CSS/JS 文件或 SASS 文件。

> **注意**
> 从 Material Design 创建样式表是一个漫长且困难的过程。Materialize CSS 通过提供出色的样式表实现填补了这一空白。在本书中，我们将使用 Materialize CSS 来设计我们的汽车服务中心应用。

## Materialize CSS 主题

到目前为止，你已经学习了 Material Design 和 Materialize CSS 的概念。本节将介绍使用 Materialize CSS 设计的 Materialize 主题。幸运的是，开源社区对 Material Design 和 Materialize CSS 的早期采用情况良好。因此，通过利用 Materialize CSS 开发出了多个免费和付费主题。对于汽车服务中心应用程序，我们将使用一些开源开发的主题，并根据我们的需求进行定制。

我们将使用图 3-1 所示的视差主题作为汽车服务中心应用程序的基础主题。视差模板是 Materialize CSS 团队提供的免费模板，是我们能上手的最简单的模板。我们将根据汽车服务中心应用程序的需求对其进行定制。

![A448765_1_En_3_Fig1_HTML.jpg](img/A448765_1_En_3_Fig1_HTML.jpg)

图 3-1. Materialize CSS 团队开发的视差主题

> **注意**
> 视差主题可以在 [`http://materializecss.com/templates/parallax-template/preview.html`](http://materializecss.com/templates/parallax-template/preview.html) 找到。

为了支持汽车服务中心应用程序的功能，我们将对该模板进行定制。

## 在汽车服务中心应用程序中使用 Materialize CSS

在本节中，我们将把 Materialize CSS 主题应用到我们的汽车服务中心应用程序中。根据我们应用程序的需求，所有页面分为两类：公共页面和安全页面。公共页面可供所有用户访问，无需登录（不需要身份验证）。安全页面仅对经过身份验证的用户（如管理员、服务工程师和注册客户）可用。

首先，我们将在公共页面中实现视差主题。从 [`http://materializecss.com/getting-started.html`](http://materializecss.com/getting-started.html) 下载视差主题。将压缩包内容解压到一个文件夹中，如图 3-2 所示。

![A448765_1_En_3_Fig2_HTML.jpg](img/A448765_1_En_3_Fig2_HTML.jpg)

图 3-2. 视差主题内容

将以下内容复制到 `ASC.Web` 项目中：

1.  将所有 CSS 文件复制到 `wwwroot/css` 目录。（删除解决方案中提供的默认 `site.css` 文件。）
2.  将字体文件复制到 `wwwroot/fonts` 目录。
3.  将所有 JS 文件复制到 `wwwroot/js` 目录。
4.  将背景图片复制到 `wwwroot/images` 目录。（删除默认的横幅 SVG 文件。）

**注意**

我从 [`www.pexels.com/search/car/`](http://www.pexels.com/search/car/) 下载了免费的背景图片。

Logo 是从 [`www.iconfinder.com/icons/285807/auto_automobile_car_convertible_vehicle_icon#size=128`](http://www.iconfinder.com/icons/285807/auto_automobile_car_convertible_vehicle_icon#size=128) 下载的。

解决方案结构应如图 3-3 所示。

![A448765_1_En_3_Fig3_HTML.jpg](img/A448765_1_En_3_Fig3_HTML.jpg)

图 3-3. Visual Studio 解决方案结构

公共页面遵循图 3-4 所示的设计。顶部标题以及视差容器位于布局文件的顶部区域。内容页面将在顶部区域之后立即渲染，使用标准的 ASP.NET MVC `RenderBody`。页脚部分将位于布局文件中。

![A448765_1_En_3_Fig4_HTML.jpg](img/A448765_1_En_3_Fig4_HTML.jpg)

图 3-4. 公共页面设计

**注意**

对于公共屏幕，我们将直接在布局中引用压缩后的 CSS 和 JS 文件。

作为 ASP.NET Core Web 应用程序模板的一部分，JQuery 已作为 Bower 依赖项添加到项目中。它可以在 `wwwroot/lib/jquery/dist/jquery.min.js` 找到。

ASP.NET Core 的另一个出色功能是能够为不同环境加载不同的脚本，如清单 3-1 所示。在公共页面设计中，我们将忽略此功能，因为我们已将所需的所有文件保存在目录中。

```
清单 3-1. 根据环境变量加载 JQuery 脚本
```

### 添加主布局

我们创建一个主布局文件 `_MasterLayout.cshtml`，如代码清单 3-2 所示，用于存放所有 CSS 和 JS 文件的引用。该清单提供了默认布局，包含 `html`、`head` 和 `body` 标签；此默认布局将作为本章后续创建的其他布局的基础版本。

```
@using Microsoft.Extensions.Options;
@using ASC.Web.Configuration;
@inject IOptions _configurationSettings

@_configurationSettings.Value.ApplicationTitle

@RenderBody()

@RenderSection("Scripts", required: false)

代码清单 3-2. 主布局
```

**注意**

我们可以通过使用区域来改进解决方案和布局文件的物理结构。我们将在后续章节中实现区域。

将 `_Layout.cshtml` 的标记替换为代码清单 3-3 中的代码，以体现 Parallax 主题。我们必须将 `_MasterLayout` 指定为此布局的父布局；通过这样做，`MasterLayout` 中的所有引用都将继承到 `Layout` 中。该布局将包含一个指向登录页面和联系页面的导航栏。接下来是 Parallax 模板的容器部分，它将显示第一张背景图片。

布局的中间部分将包含 ASP.NET 的 `RenderBody()`，用于渲染不同的内容页面。布局的最后一部分是页脚部分，它将显示三个子部分：关于我们、附加服务和联系我们。附加服务子部分将包含指向汽车服务中心应用程序中各个主题的链接，而联系我们则指向公司的社交媒体渠道。

```
@{
Layout = "_MasterLayout";
}

登录
联系我们

登录
联系我们

菜单

汽车服务中心

品质与安全并重

开始使用

@RenderBody()

关于我们

汽车服务中心已获得提供汽车服务的认证。我们的车间运营始于 2010 年 10 月。
我们主要专注于为客户提供更好的服务，由于我们的努力，我们被授予了“2008 年最佳服务”奖。

附加服务

服务
金融
二手车
保险
驾校

联系我们

Facebook
LinkedIn
Twitter
Youtube

由 Materialize 提供技术支持

代码清单 3-3. Layout.cshtml 设计
```

首页将是一个静态内容页面。将 `Views/Home/Index.cshtml` 的代码替换为代码清单 3-4 中所示的代码。此静态页面将作为汽车服务中心应用程序的主页。Index 页面的第一部分将有一个容器部分，该部分分为三个子部分。每个子部分将显示一个图标，后跟静态内容。这三个子部分主要用于展示汽车服务中心应用程序的核心价值观。

页面接下来的部分是依次排列的两个 Parallax 容器；每个容器将显示一张背景图片，后跟静态内容。这些部分可用于展示汽车服务中心的服务和成就。

```
group
我们是谁
我们相信为客户提供无缝且高质量的服务。我们以客户为先的方法将提供独特的个性化体验，通过更智能、更快捷的流程为您的爱车带来更多价值。我们致力于卓越品质。

flash_on
我们的能力
通过利用现代机械工程的元素和原理，我们能够通过创新解决方案解决复杂的技术挑战。此外，我们的服务工程师资质很高，接受过汽车工程方面的高级培训。

settings
易于合作
我们提供详细信息和预测分析，帮助客户了解他们的汽车。我们保持持续沟通，并始终乐于接受反馈。我们随时准备回答客户的咨询。

致力于为客户提供无与伦比的品质

客户价值
汽车服务中心一直是一家价值驱动的公司。我们的许多价值观都基于多年的研究和承诺。我们的价值观反映了我们经营业务的方式。我们为在与业务伙伴、投资者、员工和客户打交道时所秉持的专业道德感到自豪。我们提供以客户为导向的服务，这些服务建立在我们对责任、可持续性、信任、开放、多样性、可靠性、决心、信誉和主动性的承诺之上。我们提供优质服务的奉献精神基于我们卓越的工程合规模型以及行业标准的检验和质量控制程序。

谦逊、同理心、努力工作和科技是我们的核心驱动力。

代码清单 3-4. Index.cshtml 设计
```

将代码清单 3-5 中的样式追加到 `Style.css` 中，以支持 Logo 图片和小屏幕分辨率。

```
/* 移除内边距 */
.padding-0px {
padding: 0px !important;
}
/* 使 Logo 适应页眉 */
.nav-wrapper .brand-logo img {
height: 64px;
}
@media (max-width: 600px) {
.nav-wrapper .brand-logo img {
height: 56px;
}
}
代码清单 3-5. 样式
```

运行应用程序（在 Visual Studio 中按 F5，或在命令行提示符下键入 `dotnet run`）。应用程序将启动并在浏览器中显示，如图 3-5 所示。

![A448765_1_En_3_Fig5_HTML.jpg](img/A448765_1_En_3_Fig5_HTML.jpg)

图 3-5. 汽车服务中心主页

**注意**

Materialize CSS 也可以通过使用 Bower 包含在 ASP.NET Core Web 项目中。

本章主要关注主题设计。我们将在后续章节中设计应用程序的其余页面，届时会涉及相关主题。

### 设计安全页面布局

到目前为止，我们已经为公共页面设计了模板。现在，我们将为安全页面设计主题。我们将不会为此主题使用任何预构建或开源模板。相反，我们将使用 Materialize CSS 及其 JavaScript 组件来创建一个简单且响应式的主题。此主题背后的主要理念是保持简洁优雅，因为使用此主题的页面应突出显示数据和功能，而不是用大量动态组件和图片来迷惑用户。安全页面布局将如图 3-6 所示进行设计。

![A448765_1_En_3_Fig6_HTML.jpg](img/A448765_1_En_3_Fig6_HTML.jpg)

图 3-6. 安全页面设计

创建一个名为 `_SecureLayout.cshtml` 的新布局文件，它将作为所有安全页面的布局。如图 3-6 所示，我们按部分设计 HTML。与 `Layout` 一样，我们从 `MasterLayout` 继承 `SecureLayout`，如清单 3-6 所述。

第一部分是头部区域，将显示应用程序的标题。头部区域之后是左侧导航区域，该区域又分为两个子区域。第一个子区域将显示与已登录用户相关的信息。第二个子区域将显示导航菜单，帮助用户导航到应用程序中的不同安全页面。

流程中的下一个部分是 `RenderBody()` 区域，它将显示实际的内容页面。页脚区域是安全布局中的最后一个部分，与我们为公共页面设计的页脚区域类似。

```
@{
Layout = "_MasterLayout";
}

menu
Automobile Service Center

John Doe
jdandturk@gmail.com

dashboardDashboard

User Administrationsupervisor_account

Customersaccount_box
Provision Userperson_add
Deactivate Userremove_circle

perm_data_settingService Requests
messageService Notifications
inboxPromotions
settingsSettings
exit_to_appLogout

@RenderBody()

About Us

Automobile Service Center is certified Company to perform car services. Our Workshop operations started in the month of October, 2010.
We primarily focus on providing better services to our customers, and as a result of the hard work we were awarded as the "Best Service" for the year 2008 and that too within a short period of time.

Additional Services

Services
Finance
Used Cars
Insurance
Driving School

Connect

Facebook
LinkedIn
Twitter
Youtube

Powered by Materialize

清单 3-6. 安全布局设计
```

将清单 3-7 中的样式追加到 `Style.css` 中。

```
/* Adjusting padding to display Side Nav */
header.secureLayout, main.secureLayout, footer.secureLayout {
padding-left: 300px;
}
@media only screen and (max-width : 992px) {
header.secureLayout, main.secureLayout, footer.secureLayout {
padding-left: 0;
}
}
/* Selected Menu Item style*/
.side-nav li.active {
background-color: #f5f5f5;
}
.margin-bottom-0px {
margin-bottom: 0px;
}
清单 3-7. 样式
```

在 Home 控制器中创建一个 `Dashboard` 操作，如清单 3-8 所示。此操作用于显示一个使用所设计主题的示例屏幕。

```
public IActionResult Dashboard()
{
return View();
}
清单 3-8. Home 控制器中的 Dashboard 操作
```

Dashboard 视图是一个简单的视图。目前，它只显示一条消息。Dashboard 视图的重要之处在于它继承了 `SecureLayout`。

```
@{
Layout = "_SecureLayout";
}

Content Page will be displayed here.

清单 3-9. Dashboard 视图
```

注意

我已从 [`www.iconfinder.com`](https://www.iconfinder.com) 下载了免费的性别图片。

运行应用程序（在 Visual Studio 中按 F5，或在命令行提示符下键入 `dotnet run`）。应用程序将启动。导航到 `/Home/Dashboard`，您应该会看到如图 3-7 所示的屏幕。

![A448765_1_En_3_Fig7_HTML.jpg](img/A448765_1_En_3_Fig7_HTML.jpg)

图 3-7. 带有安全布局的 Dashboard 视图

在移动设备上，导航默认是隐藏的。单击菜单图标将从屏幕左侧滑出导航，如图 3-8 所示。

![A448765_1_En_3_Fig8_HTML.jpg](img/A448765_1_En_3_Fig8_HTML.jpg)

图 3-8. 移动设备中的 Dashboard 视图

注意

本章的主要目的是让您熟悉通过 Material Design 设计主题。市场上还有许多其他方法和框架，我们可以通过它们开发不同的用户体验。

我建议您对现代 CSS 框架和 JS 库做一些研究。作为本次学习练习的一部分，我建议您开发一些主题来满足业务需求，例如患者管理系统或航空货运系统。

要了解有关 Material Design 的更多信息，请访问 [`https://material.io/guidelines/#introduction-goals`](https://material.io/guidelines/#introduction-goals)。

有关 Materialize CSS 的概念，请访问 [`http://materializecss.com/`](http://materializecss.com/)。

我们将在 Automobile Service Center 应用程序中广泛使用 Materialize CSS。我们已经使用了 Materialize CSS 中的 Parallax 和 Navbar 组件。Materialize CSS 还提供了许多其他 CSS 和 JS 组件，这些组件将在后续章节中用于相关功能。

## 总结

在本章中，您首先了解了提供出色用户体验和视觉呈现的重要性和相关性。响应式网页设计概念可以赋能各种应用程序模型，尤其是那些需要在不同设备上高效渲染并呈现不同变体的 Web 应用程序。最新的基于 JavaScript 的 CSS 框架提供了出色的响应式网页设计解决方案。

您还了解了 Material Design，这是一种由 Google 开发的视觉设计语言，通过提供视觉呈现的基本构建块来增强用户体验。您还探索了 Materialize CSS，这是利用 Material Design 和响应式网页设计开发的最新 CSS 框架。

Material Design 已被开源社区广泛接受，并且已经使用 Materialize CSS 开发了免费的开源主题。对于我们的 Automobile Service Center 应用程序，我们为其公共页面定制了 Parallax 主题。对于安全页面，我们使用 Materialize CSS 垂直导航栏开发了一个主题，这将确保在不同设备上的响应式导航。

## 参考

1. [`https://www.elegantthemes.com/blog/resources/how-to-test-your-wordpress-website-for-responsive-design`](https://www.elegantthemes.com/blog/resources/how-to-test-your-wordpress-website-for-responsive-design)