# 第 2 章：CMS 架构与开发

*“底层编程有益于程序员的灵魂。”*

——约翰·卡马克

我认为当 id Software 的编程领军人物发表这番评论时，他指的不是 N 层架构和基于组件的开发。话虽如此，对于在 Web 环境中工作的 .NET 开发者而言，这些概念已经足够底层，足以成为他所说的那碗“鸡汤”。

人们很容易陷入主要使用 .NET 提供的所见即所得编辑器和拖放组件来构建软件的陷阱。这种局限性体现在两个方面：首先，与这些预构建组件的易用性相比，大规模设计往往被搁置一旁。其次，应用程序的表示层中通常存在异常大量的代码和功能，而这些本应属于其他地方。

在本章中，我们将探讨 N 层架构和基于组件的开发概念，并开始构建应用程序的公共端。首先，我们需要讨论选择构建 CMS 的原因，以及为什么 .NET 是其开发的绝佳平台。

## 构建 CMS 的动机

市面上有大量的内容管理系统：Joomla!、Django、Umbraco、Drupal 和 DotNetNuke 只是我立刻想到的一部分。许多内容管理系统是免费的，有些则价格不菲。既然存在这么多现成的解决方案，为什么还要费心重新发明轮子呢？

问题的关键取决于两点：

- 首先，本书所述系统为之创建的组织有非常具体的业务需求，这些需求直接源于其先前运行系统所存在的局限性。

- 其次，作为教学或演示工具，内容管理系统涉及广泛的主题和技术。简而言之，它是一个非常有用的学习工具，并且解决了一些国际组织必须考虑的现实问题。

在基本层面上，基于 Web 的内容管理系统主要负责存储和交付基于 HTML 的网页。实际上，典型的 CMS 现在能够处理更多任务，包括工作流管理、插件系统等。因此，各个系统通常共享一些核心价值，并将其余精力集中在使其独具特色的特定功能上。有些系统侧重于以 XML 形式提供内容，并通过 XSLT 设置样式；有些则侧重于其可扩展性模型，并确保其插件功能强大。

就本书而言，重点在于构建一个可通过插件扩展、且几乎不需要修改核心框架的系统。例如，如果我想创建一个在页面右侧显示广告的新组件，我不希望必须修改 CMS 本身；系统应该对页面上具体运行什么内容保持相当程度的无感知，而应专注于交付内容这一主要任务。我们应该能够创建广告模块，将其放置在方便的位置，然后让系统自动识别其可用性，并在适当时使用它。

我们将共同构建的 CMS 并非旨在以某种方式取代 Drupal 或推翻 DotNetNuke。它仅仅是对一个真实组织日常生产环境中行之有效方案的演示，以及展示微软的新技术如何使这项工作比过去更加轻松。你可以根据自己的需要修改、使用和重新配置这些代码，我对此不加限制。

## 使用 .NET 的动机

另一个大问题是（除了我本身是一名 .NET 开发者之外）：为什么 .NET 是构建内容管理系统的有吸引力的技术平台？

从高层次来看，.NET Framework 提供了大量特性，使得开发此类系统相当直接。该框架内置了授权和身份验证、缓存、丰富的服务器控件以及数据库访问等机制。除了核心框架之外，还有像 C# 和 IronPython 这样强大的语言，像 MEF 这样的工具，以及一个关键事实：.NET 经过充分测试，并作为一些大型组织的生产系统而闻名稳定。拥有一个成熟、可靠、能够以必要性能水平处理海量流量的平台，对此类项目的成功至关重要，而 .NET 在每个领域都表现出色。显然，用任何其他语言构建相同类型的系统也是可行的，但 .NET Framework 使事情变得既方便又（在许多情况下）简单。

## 应用程序架构

我们知道为什么要构建 CMS，也知道为什么要使用 .NET 来构建。现在我们需要讨论应用程序的架构。我们在第 1 章讨论架构模式 Model-View-Controller 和 Model-View-Presenter 时，已经简要提到了 N 层开发的一般概念。从技术上讲，这些模式是三层架构；每个模式都包含三个具有独特职责的独立元素。

> **提示** 层（Tier）表示物理分离，而层（Layer）表示逻辑或抽象分离。

如果需要，可以实现单层架构或 100 层架构。最常见的分离通常是三层架构，事实上，当大多数人讨论 N 层架构时，最终结果往往是三层设计。这是一种常见模式，因为它以逻辑方式方便地分离了职责，从而产生更清晰、更易于调试和维护的代码；就本书而言，可以安全地假设，当我提到 N 层架构时，我指的是至少三层分离。图 2-1 展示了一个常见企业应用程序中各层的架构和用途；客户端不作为一个层包含在内，通常数据访问层和数据存储层被视为一个实体。

![图 2-1](img/index-40_1.jpg)

***图 2–1.** 典型 n 层架构的职责分离* 请注意各层之间的通信流向：表示层从不直接与数据存储层通信，反之亦然。所有通信都通过业务逻辑层进行路由。这种设计的好处多种多样。如果需要用完全不同的系统来支持（或替换）现有的数据存储（例如从 SQL Server 迁移到 Oracle，或从 MySQL 迁移到 CouchDB），那么工作量将减少；并且如果数据访问代码没有分散在网页各处，由此产生的错误也更容易追踪。

![Image 15](img/index-41_1.png)

第 2 章 ■ CMS 架构与开发

此外，如果从一开始就精心设计并考虑模块化，业务逻辑层中的代码理论上可以在其他地方复用。直接写在网页中的代码可访问性要低得多，也更难进行单元测试和回归测试。

■ **注意** 单元测试是一个过程，其中对代码的各个模块使用特定类型的输入进行测试，以确保它们以可重复且可靠的方式产生预期的输出；根据定义，单元是代码中可测试的最小组件。回归测试是一种测试代码的方法，旨在确保在修复错误和添加新功能时，之前已解决的错误不会再次出现。通常，这是通过创建能产生已知错误的测试并频繁运行这些测试来确保不会生成错误输出来实现的。结合使用，这些测试方法旨在降低代码的脆弱性。

## CMS 应用层

在 CMS 的上下文中，应用有三个不同的层，以及一些不完全属于核心三层的支持模块。该项目如图 2–2 所示。

- 表示层（Web 项目）

- 业务层（Business 类库）

- 数据层（Data 类库）

- 数据传输对象（`CommonLibrary` 类库）

- Http 模块（`GlobalModule` 类库）

***图 2–2.** CMS 项目的可视化表示*

第 2 章 ■ CMS 架构与开发

我们已经介绍了常见的三层：表示层、业务层和数据层。剩下的两个类库 `CommonLibrary` 和 `GlobalModule` 值得探讨，以理解它们在企业应用中的用途——它们并非作为层，而是作为核心三层的支持模块。

### CommonLibrary：数据传输对象

数据传输对象（DTO）本质上是那些内部没有实现任何特定行为的类；它们是用于在层之间传递对象的空容器（这也是它们被称为数据传输对象的原因）。包含 DTO 的项目也是存放多个层所依赖的公共接口的好地方。

一个合乎逻辑的问题是，为什么需要这样的结构？考虑依赖性问题：在本书后面，我们将创建一个名为 `IEmbeddable` 的接口，该接口将定义 CMS 所构建的插件的属性和方法。这个接口可能至少需要四个不同的实体：表示层、业务层、数据层以及我们构建的任何插件（这些插件需要实现该接口才能被其他层识别）。

■ **提示** Dino Esposito 在 2009 年 8 月发表于 MSDN 杂志的文章中，对 DTO 的优缺点进行了精彩论述，文章位于 `http://msdn.microsoft.com/en-us/magazine/ee236638.aspx`。

让我们看一个快速、具体的例子。清单 2–1 是构成 `IEmbeddable` 的代码，它将在本书后面定义。不必担心本节中代码的具体细节；重点在于关于其存放位置的概念。

***清单 2–1.** IEmbeddable 接口*

```
using System;
using CommonLibrary.Permissions;
namespace CommonLibrary.Interfaces
{
/// <summary>
/// 可嵌入组件需实现的接口。
/// </summary>
public interface IEmbeddable
{
Guid ContentID { get; set; }
string EmbeddableName { get; }
int EmbeddableID { get; }
EmbeddablePermissions Permissions { get; set; }
}
}
```

请注意命名空间；它已在 `CommonLibrary` 项目的 `Interfaces` 文件夹中定义。

现在，CMS 各层级及任何插件均可自由使用该接口，无需自行定义。清单 2-2 展示了管理编辑器中将插件限制在页面特定区域的部分代码，图 2-3 则展示了该代码的实际应用；为简洁起见，部分命名空间和代码已做删减。

**清单 2-2.** 在不同层级中使用 DTO 库

# 清单 2-2

```csharp
using Business;
using CommonLibrary.Interfaces;
using CommonLibrary.Permissions;

public partial class admin_masters_controls_AddEmbeddableRow : System.Web.UI.UserControl
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!Page.IsPostBack)
        {
            LoadEmbeddables();
        }
    }

    /// <summary>
    /// 加载此容器中合适的可嵌入组件。
    /// </summary>
    /// <param name="location">容器的字符串表示形式。</param>
    private void LoadEmbeddables()
    {
        Business.Plugins manager = new Business.Plugins();
        foreach (IEmbeddable e in manager.GetEmbeddablePlugins())
        {
            bool validForThisSlot = false;
            switch (this.Parent.ID)
            {
                case "pnlHeaderEmbeddables":
                    if (e.Permissions.HasFlag(EmbeddablePermissions.AllowedInHeader))
                    {
                        validForThisSlot = true;
                    }
                    break;
                /* 为简洁起见，其余代码已省略 */
            }
        }
    }
}
```

清单 2-2 清晰地展示了其优势：`Business.Plugins` 类依赖 `IEmbeddable` 生成通用插件列表，而表示层则依赖该接口根据其中设置的权限枚举标志来筛选插件。

DTO 允许我们在公共位置定义特定对象的结构，并允许任意数量的独立项目中的任意其他类依赖该单一定义。

如果不定义 DTO，我们就需要在多个 CMS 层级以及所有插件中定义该接口；一旦该接口发生变化，我们将面临大量工作来确保所有内容保持同步。

![图 16](img/index-44_1.png)

> **提示** 如果你发现自己在代码中反复执行相同任务（例如，打开数据库连接、在树中查找项目等），这明确表明需要进行重构；寻找机会编写更少的代码，而非更多。我们编写的每一行代码都需要测试、调试和维护。

**图 2-3.** 跨层级使用 `IEmbeddable` 接口

# GlobalModule：HttpModule

大多数现代内容管理系统的一项功能是提供友好 URL，使用户和搜索引擎无需了解晦涩的系统细节即可访问内容。

在第 9 章中，我们将深入探讨如何拦截传入的 HTTP 请求、解析它们，并将其映射到后台的特定数据，以便用户可以使用诸如 `http://oursite.com/contact-us/` 之类的 URL，而不是 `http://oursite.com/content.aspx?id=771a242e-19af-4dfc-a720-762491146acf`。

在不深入探讨内容映射细节的前提下，可以这样说：执行此类任务的可靠方法是通过 `global.asax` 文件，更具体地说，是在 `Application_BeginRequest()` 方法中编写代码。清单 2-3 展示了此过程的一个非常简化的版本。

> **警告** 请求映射涉及的内容远多于清单 2-3 所展示的。请随意快速跳转到第 9 章，了解为了正确交付页面而必须执行的任务类型。

## 清单 2-3. 在 `global.asax` 中拦截 HTTP 请求

```csharp
private void Application_BeginRequest(Object source, EventArgs e)
{
    var request = HttpContext.Current.Request.RawUrl.ToString().ToLower();
    string contentID = String.Empty;
    // ...code to hit the DB and fill contentID with the content GUID.
    if (!String.IsNullOrEmpty(contentID))
    {
        HttpContext.Current.RewritePath("/content.aspx?id=" + contentID, false);
    }
}
```

`HttpModules` 本质上是 `global.asax` 的可移植版本，封装在 DLL 中，如果需要，你可以在其他应用程序中重复使用它们。因此，它们通常比直接在 `global.asax` 中编写代码更可取。如果需要，你可以专门编写一个 `HttpModule` 用于将“丑陋”的 URL 重写为“友好”的 URL，再编写另一个用于合并资源请求，以此类推。这些模块不会与任何一个应用程序绑定，并且可以在多个应用程序中解决相同的问题。

另一个好处是减少了单个代码区域的规模；如果要执行大量复杂任务，单个 `global.asax` 文件很快就会变得非常臃肿。

`HttpModules` 允许你以清晰的方式分离代码并实现相同的结果。这些离散模块的可单元测试性也值得注意。简而言之，它们比单一文件方法提供了更灵活的解决方案。

`HttpModules` 继承自 `IHttpModule` 接口并实现了一些方法；清单 2–4 展示了将清单 2–3 中的代码放入一个 `HttpModule` 中的情况。

## 清单 2–4. 一个使用清单 2–3 中代码的简单 `HttpModule`

```csharp
namespace GlobalModule
{
    public class Global : IHttpModule
    {
        public Global() { }
        public string ModuleName
        {
            get { return "Global"; }
        }
        public void Init(HttpApplication application)
        {
            application.BeginRequest += (new EventHandler(this.Application_BeginRequest));
        }
        private void Application_BeginRequest(Object source, EventArgs e)
        {
            var request = HttpContext.Current.Request.RawUrl.ToString().ToLower();
            string contentID = String.Empty;
            // ...code to hit the DB and fill contentID with the content GUID.
            if (!String.IsNullOrEmpty(contentID))
            {
                HttpContext.Current.RewritePath("/content.aspx?id=" + contentID, false);
            }
        }
        public void Dispose() { }
    }
}
```

使用 `HttpModules` 还需要额外的一步：在调用应用程序的 `web.config` 文件中进行注册。清单 2–5 展示了 CMS 如何通过 `web.config` 使用 `GlobalModule`。

## 清单 2–5. 通过 `web.config` 文件从 CMS 中使用 `GlobalModule`

```
<system.web>
    <compilation debug="true" targetFramework="4"/>
    <httpModules>
        <!-- 注册 GlobalModule 项目以避免依赖 global.asax -->
        <add name="GlobalModule.Global" type="GlobalModule.Global"/>
    </httpModules>
    <!-- 为简洁起见，省略了其他元素 -->
</system.web>
```

# CMS 页面的组成部分

至此，我们对 CMS 作为 .NET 项目的物理性质有了一个高层次的概念性概述。现在我们可以讨论更低层次的方面，并探索系统内页面的构成。

每个 CMS 处理页面创建的方式都不同，有些在术语和意图上非常具体。例如，Drupal 用户可能熟悉模块、区块和分类法，而 Joomla 用户则使用类别、扩展、文章等工具。在某些情况下，这些是开发者的偏好，代表了概念性愿望的具体化实例。就本书中的 CMS 而言，只需要熟悉两个术语，它们是由于先前版本的限制和问题而产生的。

## 桶

`桶` 代表了构成大多数系统上典型页面的五个主要“区域”；它们*并不*表示任何形式的视觉显示或配置（尽管为了讨论方便，我们将使用大多数开发者熟悉的图形表示）。它们类似于 .NET 自带的 `WebPartZone` 控件，但专门针对系统将要提供的特定类型页面的性质进行了定制。