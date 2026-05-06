# 提示

为什么我们重写了 `Render()` 方法而不是 `RenderContents()`？两者都是有效的选择，但 `Render()` 方法不会将输出包裹在任何标签中；通常，重写 `RenderContents()` 会触发对 `RenderBeginTag()` 和 `RenderEndTag()` 的调用，这会导致标记被包裹在 `<span>` 标签中。

请注意，控件必须使用 `Export` 属性向 MEF 表明它使用了 `IEmbeddable`；正是这个属性将控件暴露给 MEF。如第 2 章所述，CMS 中的可嵌入控件应通过 `ContentID` GUID 自行处理版本控制和数据管理，该 GUID 代表要加载的内容的特定版本。

选择服务器控件作为提供此功能的方式有很多好处。它们易于版本控制，可以在 Visual Studio 工具箱中重复使用，并且能够分发到其他应用程序中使用。此外，可嵌入控件的开发者负责控件的精确 HTML 输出。图 4-7 展示了一个使用清单 4-24 中可嵌入代码的页面。

![图 54](img/index-133_1.png)

**图 4-7.** *在页面上使用可嵌入控件*

## 显示可嵌入控件

可嵌入控件通过加载到存储桶中进入页面，而存储桶本身则加载到 `content.aspx` 页面的 `PlaceHolder` 控件中。清单 4-25 展示了该页面的标记。

**清单 4-25.** *content.aspx 的标记*

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="content.aspx.cs" Inherits="content"
    ClientIDMode="Static" %>
<!doctype html>
<html>
<head id="Head1" runat="server">
    <title>CMS 内容页面</title>
    <!-- 客户端库 -->
    <script src="/js/jquery-1.3.2.min.js" type="text/javascript"></script>
</head>
<body>
    <form id="form1" runat="server">
        <div id="nav" runat="server" visible="false">
            <p><a href="/admin/home.aspx">&laquo; 返回管理站点</a></p>
        </div>
        <div id="page">
            <asp:PlaceHolder ID="cmsControls" runat="server"></asp:PlaceHolder>
        </div>
    </form>
</body>
</html>
```

**提示** ID 为 `nav` 的 `<div>` 用于为已登录并预览页面的用户显示返回 CMS 管理端的链接。

`content.aspx` 页面将管理可嵌入控件的职责交给业务层，如清单 4-26 所示。`PageAssembler` 类处理页面的实际创建，包括哪些存储桶存在以及哪些可嵌入控件位于其中。

**清单 4-26.** *调用业务层的 PageAssembler 类以获取最终页面*

```
if (Request.QueryString["id"] != null)
{
    // 设置表单操作很重要 - 如果 URL 不同，回发会失败
    Guid id = new Guid(Request.QueryString["id"]);
    form1.Action = HttpContext.Current.Request.RawUrl.ToString().ToLower();

    // PageAssembler 是所有操作和精彩内容所在
    PageAssembler pa = new PageAssembler(this);
    this.Page = pa.GetAssembledPage(id);
}
else
{
    return;
}
```

**注意** 你可能已经注意到 `content.aspx` 页面期望一个 GUID；尽管系统依赖 GUID 来处理数据检索和内容版本创建，但用户将通过友好的 URL 访问。我们将在第 9 章讨论如何创建自定义 URL 映射系统。目前只需注意，虽然用户将使用友好且易记的 URL（例如 `/about-us/`）导航系统，但系统将在后台使用 GUID。

## PageAssembler

清单 4-27 展示了业务层中 `PageAssembler` 类与 MEF 相关的部分。它强制执行业务规则，例如 CMS 页面上存储桶的单例性质以及将可嵌入控件实际添加到存储桶中。

**清单 4-27.** *PageAssembler 类，负责创建 CMS 页面*

```
using CommonLibrary.Entities;
using CommonLibrary.Interfaces;
using Business;

namespace Business
{
```


```csharp
public class PageAssembler
{
    private List<Control> _embeddables;
    private Page _page;
    private PlaceHolder _cmsControls;

    /// <summary>
    /// 加载页面的内容。
    /// </summary>
    /// <param name="id">页面的 ID</param>
    private void LoadContent(Guid id)
    {
        Business.Content business = new Business.Content();
        List<ContentRow> content = business.LoadContent(id);
        foreach (var c in content)
        {
            LoadBuckets(c.bucketControl, c.embeddableID);
        }
    }

    /// <summary>
    /// 加载页面的顶级容器
    /// </summary>
    /// <param name="bucketName">容器控件的名称</param>
    /// <param name="embeddableID">需要加载的可嵌入组件的 ID</param>
    private void LoadBuckets(string bucketName, int embeddableID)
    {
        var bucket = _page.LoadControl("~/core/buckets/" + bucketName);
        bucket.ID = bucketName.Replace(".ascx", "");
        if (_cmsControls.FindControl(bucket.ID) == null)
        {
            _cmsControls.Controls.Add(bucket);
        }
        if (embeddableID > 0)
        {
            LoadEmbeddables(bucketName, embeddableID);
        }
    }

    /// <summary>
    /// 加载当前容器中的可嵌入组件。
    /// </summary>
    /// <param name="bucketName">容器控件的名称</param>
    /// <param name="embeddableID">需要加载的可嵌入组件的 ID</param>
    private void LoadEmbeddables(string bucketName, int embeddableID)
    {
        var parentBucket = _cmsControls.FindControl(bucketName.Replace(".ascx", ""));
        var embeddables = parentBucket.FindControl("embeddables");
        foreach (var e in _embeddables)
        {
            if (((IEmbeddable)e).EmbeddableID == embeddableID)
            {
                embeddables.Controls.Add(e);
            }
        }
    }

    /// <summary>
    /// 执行特定页面的可嵌入组件
    /// </summary>
    private void ExecuteEmbeddables()
    {
        var business = new Business.Plugins();
        _embeddables = business.ExecuteEmbeddablePlugins(_page);
    }
}
```

从开发角度来看，CMS 中的页面仅仅是包含一个或多个服务器控件的一个或多个用户控件的集合；图 4-8 展示了这一概念。此断点的监视值显示，`LoadBuckets()` 方法会将 `content.ascx` 容器添加到页面中（如果尚不存在，则向其中添加一个可嵌入组件的实例，本例中为 ID 为 4 的可嵌入组件）。此过程会重复进行，直到页面构建完成。

**图 4-8.** 一个包含单个容器和单个可嵌入组件的示例页面

图 4-9 展示了 MEF 加载多个可嵌入组件时幕后的数据结构。CMS 传入相关信息（正在检索的内容的 GUID），并仅接收最相关的信息作为返回（可嵌入组件的 ID、其名称以及允许其在页面上显示位置的权限）。

**图 4-9.** 一个包含多个可嵌入组件的示例页面

这是一种简洁的架构，强调简单性、清晰性以及灵活性。所有操作都透明可见，CMS 力求尽可能减少组件之间的通信频率，并尽可能依赖单个 GUID。

## 附加方法论优势

至此，应该显而易见的是，CMS 的许多行为完全得益于 MEF 的强大功能。除了作为一种轻量级且易于创建复杂系统行为的方法之外，MEF 还提供了其他几个好处，尤其是在我们处理问题情况方面。

### 缺少 DLL

CMS 中可嵌入组件的本质在于，从发现和使用的角度来看，它们都是 100% 可选的。这意味着，即使数据库中的某个页面条目指示应将某个特定的可嵌入组件添加到该页面，完全缺少该库也不会在页面加载和执行过程中造成问题。可以添加和删除插件，而无需触发应用程序池回收或中断客户端的页面加载。
```


# 第 4 章 ■ 托管可扩展性框架与动态语言运行时

例如，如果我们删除之前创建的可嵌入服务器控件并重新加载该页面，将会看到清单 4-28 所示的标记。其中 ID 为`page`的`<div>`已被高亮显示，以指示正常情况下标记应添加的位置。

**清单 4-28.** *当可嵌入控件缺失时，页面仍会正常加载*

```html
<!doctype html>
<html >
<head id="Head1" runat="server">
<title>CMS 内容页面</title>
<!-- 客户端库 -->
<script src="/js/jquery-1.3.2.min.js" type="text/javascript"></script>
</head>
<body>
<form id="form1" runat="server">
<div id="nav" runat="server" visible="false">
<p><a href="/admin/home.aspx">&laquo; 返回管理站点</a></p>
</div>
<div id="page">
</div>
</form>
</body>
</html>
```

例如，如果我们删除之前创建的可嵌入服务器控件并重新加载该页面，将会看到清单 4-28 所示的标记。其中 ID 为`page`的`<div>`已被高亮显示，以指示正常情况下标记应添加的位置。

## 可嵌入控件中的异常处理

MEF 对于插件库中抛出的异常也相当宽容。虽然我们希望鼓励开发 CMS 控件的开发者采用恰当的异常处理行为，但同样重要的是，一个行为异常的控件不应导致特定页面崩溃。通常来说，与其显示未处理的异常，不如干脆不显示任何内容。

如果我们采用清单 4-24 中的代码，并按照清单 4-29 所示修改为包含会抛出异常的代码，页面仍会正常加载，客户端不会遇到明显问题。生成的标记将与清单 4-28 相同，其中 ID 为`page`的`<div>`内不会包含可嵌入控件的输出内容。

**清单 4-29.** *尝试除以零时应触发异常*

```csharp
protected override void Render(HtmlTextWriter writer)
{
    int zero = 0;
    int test = 0 / zero;
    StringBuilder sb = new StringBuilder();
    sb.AppendLine("<div id=\"content\">");
    sb.AppendLine("[页面内容在此]");
    sb.AppendLine("</div>");
    writer.Write(sb.ToString());
}
```

> **注意** 这是系统开发过程中有意做出的决策。我们认为，与其进一步中断处理流程，不如直接忽略失败的可嵌入控件并在页面上留出空白区域。

## 更复杂的可嵌入控件

虽然 CMS 内容的树形结构将在第 6 章详细讨论，但目前只需了解页面是按层级存储的：一个 CMS 页面可以有单个直接父页面，也可以没有父页面。这些信息通常对用户展示非常有用，因此本书示例代码中提供的可嵌入控件之一就是面包屑导航控件。

### 面包屑导航

面包屑导航是一组链接，通常位于网页顶部，用于显示从当前位置返回首页的路径。创建面包屑导航可嵌入控件将使我们能够向上回溯 CMS 结构，并创建一个实际可用的控件。

清单 4-30 展示了面包屑导航可嵌入控件的骨架。此时它可以加载到 CMS 页面上，但不会显示任何内容；根据其权限设置，它仅适用于内容存储桶。

**清单 4-30.** *CMS 面包屑导航可嵌入控件的骨架*

```csharp
using System;
using System.ComponentModel;
using System.ComponentModel.Composition;
using System.Text;
using System.Web.UI;
using System.Web.UI.WebControls;
using CommonLibrary.Interfaces;
using CommonLibrary.Permissions;

namespace Breadcrumbs
{
    [Export(typeof (IEmbeddable))]
    [DefaultProperty("Text")]
    [ToolboxData("<{0}:Breadcrumbs runat=server></{0}:Breadcrumbs>")]
    public class Breadcrumbs : WebControl, IEmbeddable
    {
        #region IEmbeddable 成员
        public Guid ContentID { get; set; }
        public EmbeddablePermissions Permissions
        {
            get { return (EmbeddablePermissions.AllowedInContent); }
        }
        public string EmbeddableName
        {
            get { return "面包屑导航"; }
        }
        public int EmbeddableID
        {
            get { return 7; }
        }
        #endregion

        protected override void Render(HtmlTextWriter writer)
        {
            writer.Write();
        }
    }
}
```

> **提示** 可下载代码中该可嵌入控件的 ID 为 7；如果你从头开始创建此控件，编号可能因已创建内容而有所不同。

### 导航 CMS 树结构

CMS 提供了多种功能，既可以公开包含页面信息的原始树结构，也提供了映射工具，可将这些数据转换为.NET 控件（如站点树）可用的形式。清单 4-31 展示了这些方法的使用方式，其中构建了树结构并创建了面包屑 HTML 的基本结构。

**清单 4-31.** *获取站点树访问权限并开始构建链接*

```csharp
private string GetLinks()
{
    var mapper = new Mapper();
    Tree tree = mapper.GetTree();
    Node parent = tree.FindPage(ContentID);
    var sb = new StringBuilder();
    sb.Append("<ul class=\"crumbs\">");
    string output = String.Empty;
    GetPreviousParent(ref output, tree, parent, true)
    sb.Append(output);
    sb.Append("</ul>");
    return sb.ToString();
}
```

清单 4-32 所示的`GetPreviousParent`方法采用递归方式，只要页面指定了父页面的 GUID，就会从当前页面向上回溯至父页面。输出字符串通过引用传递，以在迭代过程中保持指针，每个新页面都会被插入到该字符串的开头。

**清单 4-32.** *组装要发送给客户端的标记*

```csharp
private void GetPreviousParent(ref string output, Tree tree, Node node, bool isCurrentPage)
{
    var content = new StringBuilder();
    if (isCurrentPage)
    {
        content.Append("<li class=\"active\">");
        content.Append(node.Title);
        content.Append("</li>");
    }
    else
    {
        content.Append("<li><a href=\"");
        content.Append(node.FriendlyUrl);
        content.Append("\">");
        content.Append(node.Title);
        content.Append("</a></li>");
    }
    var innerLinks = new StringBuilder(output);
    innerLinks.Insert(0, content.ToString());
    output = innerLinks.ToString();

    if (node.ParentID.HasValue)
    {
        Node parent = tree.FindPage(node.ParentID.Value);
        GetPreviousParent(ref output, tree, parent, false);
    }
}
```

注意对`isCurrentPage`的条件检查，该标记仅在第一次迭代时为`true`；预期效果是当前页面显示为文本而非可点击的链接。

一旦`Render`方法更新为调用`GetLinks`方法（如清单 4-33 所示），该可嵌入控件即可完全正常工作。

**清单 4-33.**

```csharp
protected override void Render(HtmlTextWriter writer)
{
    writer.Write(GetLinks());
}
```

图 4-10 展示了在示例站点上应用少量 CSS 美化后的面包屑导航可嵌入控件的输出效果。

![图 57](img/index-142_1.png)

**图 4-10.** *功能完善的面包屑导航*

如您所见，可嵌入控件的骨架设计轻量且不显突兀；CMS 与可嵌入控件之间无需过多了解彼此，但如有需要，也可以通过 CMS 库直接访问更高级的功能。

## 本章小结



# 我们首先讨论了托管可扩展性框架及其设计要解决的问题。我们探讨了如何为控制台应用程序创建简单的插件，以及如何在同一物理位置容纳多个插件。随后，我们将讨论扩展到动态语言运行时和 .NET 4 中新增的 `dynamic` 关键字。接着，我们转向实际创建 CMS 可用于组装面向公众页面的服务器控件，并讨论了管理该组装的 `PageAssembler` 类。这段代码是 CMS 真正的核心；除此之外的所有功能都构建在此基础功能之上。最后，我们创建了一个功能完整的可嵌入组件，当用户在网站中导航时，它会向最终用户显示面包屑导航。进入第 5 章后，我们将开始使用 jQuery，并探讨如何轻松增强 CMS 用户体验的方法。

# 第 5 章：表示层中的 jQuery 与 Ajax

*“用代码行数来衡量编程进度，就像用重量来衡量飞机制造进度一样。”*
——比尔·盖茨

过去几年间，互联网的面貌发生了巨大变化。用户期望 Web 应用程序提供更多功能，以至于 Web 与桌面之间的界限变得有些模糊。Web 浏览器本身的特性使问题更加复杂：不同制造商实现了不同标准的不同部分，添加了其他浏览器不支持的自定义功能，等等。Web 开发人员不得不尝试在众多可能支持或不支持各种功能的浏览器上创建相同的功能和外观。这看起来确实令人望而生畏。幸运的是，存在一个名为 jQuery 的优秀 JavaScript 框架，旨在弥合开发者和用户期望与浏览器实际表现之间的差距。我们将从讨论问题领域开始，探索 jQuery，并研究一些向 CMS 添加 Ajax 功能的巧妙方法。我们还将改进面向公众网站的风格和设计。

> **注意** jQuery 拥有一个围绕它建立的充满活力的社区，通过插件、创新应用等方式不断推动框架发展。本章并非旨在详尽介绍 jQuery 库所能做的一切（任何人都会告诉你“相当多”），而是侧重于让你快速掌握该库在 CMS 上下文中的一些核心实践和应用。如需深入了解 jQuery 的细微差别，我推荐 Brennan Stehling 和 Cindi Thomas 合著的 *《拥抱 jQuery：用户体验设计》*（Apress，2010 年）。

## jQuery 简介

jQuery 是由 John Resig 创建的一个极其流行的 JavaScript 框架。jQuery 的目标是为开发者提供一种方式，使其能够在各种浏览器中利用 JavaScript，而无需关心编写跨浏览器一致运行的 JavaScript 所涉及的底层细节。该框架的真正力量在于其简洁的语法和高度可扩展的特性。

### `$()` 工厂函数

可以说，jQuery 中最常见的操作是选择页面上需要以某种方式修改的特定元素；这通过 `$()` 工厂函数实现。`$()` 工厂函数是 jQuery 选择能力的窗口，能够接受 CSS 类、元素 ID、元素类型、XPath 查询等，使其成为一种极其灵活且通用的方法来影响页面标记的更改。这是 jQuery 的一个关键原则：简洁使代码更易于理解和维护。

例如，清单 5-1 展示了一段使用 jQuery 向页面元素添加一些类信息的 JavaScript 代码片段。在几乎所有情况下，涉及事件处理或操作页面元素的 jQuery 代码都放在 `$(document).ready()` 函数中。这确保了整个文档已加载完毕，但在页面内容本身显示之前触发。如果文档尚未就绪，则可能对当前不存在的元素触发操作，从而导致不可预测的行为（或直接停止脚本执行）。

**清单 5-1.** 修改几个样式元素并显示传统警告框的 jQuery 代码

```html
<script type="text/javascript">
$(document).ready(function () {
    $('h1').addClass('underlined');
    $('h4').addClass('italicized');
    alert('Hello via jQuery!');
});
</script>
```

> **提示** 在 CSS 中，类以句点（.）为前缀，而 ID 以井号（#）为前缀。例如，`<div class="foo"></div>` 将通过 `.foo { attribute: value; }` 访问，而 `<div id="bar"></div>` 将通过 `#bar { attribute: value; }` 访问。区别是什么？ID 在页面上应该是唯一的，而类可以多次出现；我们只能有一个 ID 为“bar”的 `<div>`，但可以有多个类为“foo”的 `<div>`。

#### jQuery 对象

`$()` 工厂函数只是 `jQuery` 对象的简写包装器。之前的代码可以写成这样：

```html
<script type="text/javascript">
jQuery(document).ready(function () {
    jQuery('h1').addClass('underlined');
    jQuery('h4').addClass('italicized');
    alert('Hello via jQuery!');
});
</script>
```

为什么这很重要？如果第三方库或框架也使用 `$()` 工厂函数作为其代码，你可能会遇到冲突。如果确实出现问题，你需要使用完全限定的 `jQuery` 调用。

清单 5-2 定义了清单 5-1 中 jQuery 代码片段所期望的 CSS 类。如果在示例页面上使用，`<h1>` 元素将带有下划线，`<h4>` 元素将变为斜体。

**清单 5-2.** jQuery 将应用于页面的两个 CSS 类

```html
<style type="text/css">
.underlined { text-decoration: underline; }
.italicized { font-style: italic; }
</style>
```

你可以在图 5-1 中看到，jQuery 已成功修改了文档对象模型（DOM）并向客户端显示了我们的警告框。

**图 5-1.** jQuery 已修改 DOM 并显示我们的警告框。

### 隐式迭代

乍一看可能不明显的是，我们迄今为止编写的 jQuery 代码中缺少了什么；这并不是说我们没有执行必要的步骤。更准确地说，是 jQuery 把事情变得如此简单，以至于我们*不必*执行某些步骤。如果我们修改代码以选择 `<h2>` 元素而不是 `<h1>`，如清单 5-3 所示，事情可能会变得更清晰一些。图 5-2 显示了结果。

**清单 5-3.** 修改 `<h2>` 而不是 `<h1>`

```html
<script type="text/javascript">
$(document).ready(function () {
    $('h4').addClass('italicized');
    alert('Hello via jQuery!');
});
</script>
```

**图 5-2.** 隐式迭代的实际效果

jQuery 方法通常使用所谓的*隐式迭代*。这意味着它们默认设计为对元素集合而不是单个元素进行操作；你无需遍历结果并逐个应用更改。隐式迭代假定更改应应用于 DOM 中所有匹配的元素，并相应地执行。当我们指定 `<h2>` 元素时，jQuery 自动将 `underlined` 样式应用于每个 `<h2>` 元素。了解 jQuery 的选择器具有某种包罗万象的特性，意味着精心（读作：整洁）的构造至关重要。



# 表示层中的 jQuery 与 Ajax

理解 HTML 和 CSS 对于确保页面按预期方式运行至关重要。随着我们深入学习，我们将看到如何让选择器更加精确，以定位特定元素或元素组，而不是宽泛地、笼统地抓取 DOM 元素。基于此，jQuery 使用的隐式迭代使得代码通常更简单、更短且更易于维护。

## 通过 jQuery 实现 Ajax

开发强大且交互式网站的热门选择之一是 Ajax，它源自“异步 JavaScript 和 XML”。Jesse James Garrett 撰写了一篇著名的文章，题为“Ajax：一种 Web 应用程序的新方法”，该文章普及了这些概念，并向许多开发者介绍了一种有效利用各种浏览器和服务器技术来创建能够以异步方式运行和更新的网页的方法。构成典型 Ajax 设计的各项技术并非新事物，但它们组合的方式为 Web 领域带来了新的能力（以及复杂性）。

> **注意** 从技术上讲，如今“Ajax”这个术语有些名不副实；你可以在不使用 JavaScript 或 XML 的情况下实现相同的效果。JavaScript 仍然是开发者创建客户端代码最流行的选择，而 XML 仍广泛用于服务器和客户端之间的数据传输。如果需要，你也可以选择 VBScript 和 JavaScript 对象表示法（JSON）的组合。重要的是要理解，这个术语涵盖了所需的应用程序功能，而不再特指所使用的技术。

在现代浏览器环境中，Ajax 功能的关键是 `XMLHttpRequest` 对象。该对象允许客户端以异步方式与服务器通信；这使得浏览器能够在不刷新父页面的情况下更新页面内容（或页面的一部分）。这种体验通常“更流畅”，导致客户端和服务器之间的请求更小，而不是整个页面刷新。然而，与 Web 开发的许多其他方面一样，在相当长的一段时间内，各种浏览器制造商并没有一致的异步功能实现方法。例如，Mozilla 和 Microsoft 浏览器访问 `XMLHttpRequest` 对象的方式就不同。

手动使用 `XMLHttpRequest` 对象（没有经过良好测试的框架带来的好处和便利）并不困难，但需要开发者适应各种浏览器实现此功能的方式。清单 5-4 展示了一个异步 JavaScript 的简要框架，它使用 `GET` 动词从服务器获取一个 XML 文件。

**清单 5-4.** 使用底层 `XMLHttpRequest` 对象请求 XML 文件

```html
<script type="text/javascript">
var xhr = null;
if (window.XMLHttpRequest)
{
    xhr = new XMLHttpRequest();
}
else if (window.ActiveXObject)
{
    xhr = new ActiveXObject("Microsoft.XMLHTTP");
}
if (xhr != null)
{
    xhr.Open("GET", "http://domain.com/some_file.xml", true);
}
</script>
```

注意条件检查 `if (window.XMLHttpRequest)`。这部分条件试图使用浏览器的原生 `XMLHttpRequest` 对象，而 `else if (window.ActiveXObject)` 检查则试图打开 Internet Explorer 的实现（显然是一个 ActiveX 对象）。这是一个宽泛且通用的检查；不同的 Internet Explorer 版本有特定的 ActiveX 版本，这使得编写健壮的 `XMLHttpRequest` 对象代码变得更为复杂。这段代码还省略了必要的错误处理和状态检查，例如在获取 XML 文件时的响应码（200、404、500 等）。编写稳定可靠的手写 Ajax 代码的要求可能相当高。

jQuery 简化了异步通信的任务，也简化了在不同浏览器系列之间正确实现此类通信的处理方式。清单 5-5 展示了 jQuery 中 Ajax 操作的一般模式。调用 `$.ajax()` 方法至少需要一个有效的 `url` 参数和一个在客户端与服务器成功通信后执行的函数。

**清单 5-5.** 通过 jQuery 实现异步通信

```html
<script type="text/javascript">
$.ajax({
    url: "http://domain.com/some_file.xml",
    success: function(html) {
        // 在此处处理响应…
    }
});
</script>
```

`$.ajax()` 方法为你隐藏了 `XMLHttpRequest` 对象的底层实现细节，并提供了用于提供数据、设置要使用的 HTTP 动词类型以及处理成功和失败状态的参数。jQuery 优雅地抽象了这些底层细节，让你专注于手头的项目，由于跨浏览器开发可能非常复杂，这可以节省大量时间。

> **提示** 请记住，`$()` 工厂方法是 `jQuery()` 对象的便捷包装器。`$.ajax()` 调用也可以理解为 `jQuery.ajax()`。

## 缓存与 Ajax

异步页面通信的目的通常是更新网页的一部分或几部分，而无需执行请求、生成和检索完整页面更新这种更重的操作。此功能与缓存技术形成对比，缓存技术已成为可扩展网站设计的关键组成部分。

> **注意** 我们将在第 6 章讨论分布式缓存和可扩展性选项。

浏览器和服务器对于被视为静态或不变的内容可能非常热衷于缓存。因此，Ajax 请求服务器返回缓存内容的情况并不少见，这抵消了用新内容更新页面某部分的效果。

我们可以通过几种方式避免这个特定问题。第一种依赖于对 HTTP 动词的解释。可以使用 `POST` 动词而不是 `GET` 动词向服务器发出内容请求。根据设计，`POST` 请求*不应该*被缓存（尽管它们*可以*被缓存）；原因是 `POST` 请求预期会在服务器上产生某种副作用。例如，当你在网页上填写表单时，内容通常通过 `POST` 消息发送到服务器，并触发服务器上的其他行为或操作。`GET` 动词旨在无副作用，因此在可能的情况下会被缓存。

你可以通过在适用时提供 `type` 和 `data` 参数来指定通过 jQuery 发出的请求类型。默认情况下，jQuery 在使用 `$.ajax()` 方法时会使用 `GET` 动词。清单 5-6 展示了如何配置该方法以改用 `POST` 动词。注意包含了 `data` 参数，它接受 `key=value` 形式的输入，并用与号（`&`）分隔。这些数据将自动插入到 `POST` 消息的正文中。

**清单 5-6.** 通过提供动词类型和数据参数实现异步 `POST`

```html
<script type="text/javascript">
$.ajax({
    type: "POST",
    url: "http://domain.com/some_page.aspx",
    data: "foo=1&bar=2&foobar=3",
    success: function(html) {
        // 在此处处理响应...
    }
});
</script>
```

### 避免 GET 请求的缓存

虽然使用 `POST` 动词在技术上是可行的，但更直接、更合适的方法是在特定请求 URL 的末尾提供随机化参数，以触发服务器返回所请求资源的最新版本。如果我们提供一个 `cache` 参数来指示我们希望如何创建请求，jQuery 将自动处理此行为，如清单 5-7 所示。

**清单 5-7.** 将 `Cache` 参数设置为 `False` 的异步 `GET` 请求

```html
<script type="text/javascript">
$.ajax({
    type: "GET",
    url: "http://domain.com/some_page.aspx",
    cache: false,
    success: function(html) {
        // 在此处处理响应...
    }
});
</script>
```



```javascript
***cache: false***,

success: function(html) {

// 在此处处理响应…

}

});

</script>
```

当`cache`参数设置为`false`时，jQuery 生成的 URL 会附加一个随机数作为下划线参数的值；使用示例中提供的虚拟 URL，它将变成类似`http://domain.com/some_page.aspx?_=1259397606799`的形式。服务器会将其解释为对资源的唯一请求，并确保向客户端传递非缓存副本。

## 使用 Ajax 和 HTTP 处理程序进行轻量级内容交付

如前所述，创建完整页面对于服务器来说是一项繁重的操作。HTTP 处理程序为开发者提供了一种便捷方式，可以向客户端返回不需要完整页面开销的内容。例如，你可能需要一个处理程序从远程源加载图像并将其渲染给客户端；清单 5–8 展示了对这样一个处理程序的典型请求。

**清单 5–8.** 理论图像处理程序的使用

```html
<img src="remoteImage.ashx?imgID=12345" alt="远程图像" />
```

它们比典型页面更轻量，文件扩展名为`.ashx`。它们也是更复杂的`.aspx`页面的构建块。通过 Ajax 可以非常有效地使用处理程序，在页面其余部分被缓存在一个或多个级别的情况下提供非缓存内容。

假设你正在寻找一种方法，在一个使用 .NET 的 OutputCaching 的网站上向客户端提供少量非缓存内容；为了示例的目的，它只是页面请求的当前日期和时间。由于原始开发者选择让他们的控件和模板继承自不同级别的自定义基类，因此无法调用`PartialPageCaching`，并且在多个项目中进行适当的修改在时间或成本上不可行。一个相当快速的解决方案是创建一个 HTTP 处理程序来交付内容，并使用 jQuery 以异步（且非缓存）的方式调用该处理程序。

实际执行起来很简单。Visual Studio 将 HTTP 处理程序称为*通用处理程序*。创建一个新项目并向其中添加一个名为`TimeHandler.ashx`的通用处理程序，如图 5–3 所示。

![图 60](img/index-151_1.jpg)

**图 5–3.** 添加通用处理程序

默认情况下，处理程序会包含一些我们不需要的多余代码和程序集。精简后，`.ashx`文件现在应如清单 5–9 所示。

**清单 5–9.** 简化后的处理程序代码

```csharp
using System;
using System.Web;

public class TimeHandler : IHttpHandler
{
    public void ProcessRequest(HttpContext context)
    {
        context.Response.ContentType = "text/plain";
        context.Response.Write("Hello World");
    }

    public bool IsReusable
    {
        get
        {
            return false;
        }
    }
}
```

现在，只需创建一个方法，将包含当前时间戳的一小段 HTML 附加到传出的`Response`对象中。请注意，我们在清单 5–10 中将`Response.ContentType`参数更改为`text/html`；此 MIME 类型对于确保浏览器正确渲染我们的输出至关重要。

**清单 5–10.** 将当前时间附加到传出响应中返回

```csharp
private HttpContext _context;

public void ProcessRequest(HttpContext context)
{
    _context = context;
    _context.Response.ContentType = "text/html";
    DisplayTime();
}

public void DisplayTime()
{
    _context.Response.Write("<p>当前时间是 <em>" + DateTime.Now + "</em>。</p>");
}
```

最后，最后一步是创建一个页面（我将其命名为`HandlerTest.aspx`），该页面将托管我们的处理程序。清单 5–11 中的页面配置了`OutputCache`过期时间为 40 分钟。

**清单 5–11.** 具有 OutputCaching 的页面

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="HandlerTest.aspx.cs"
    Inherits="HandlerTest" %>
<%@ OutputCache Duration="2400" VaryByParam="*" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "Http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html >
<head runat="server">
    <title>jQuery 通用处理程序缓存测试</title>
    <script src="jquery-1.3.2.min.js" type="text/javascript"></script>
</head>
<body>
    <form id="form1" runat="server">
        <div id="cached">
            <p>缓存时间是 <em><%=DateTime.Now %></em>。</p>
        </div>
        <div id="noncached">
            <!-- 非缓存输出将放在此处 -->
        </div>
        <script type="text/javascript">
            $.ajax({
                type: "GET",
                url: "TimeHandler.ashx",
                cache: false,
                success: function(html) {
                    $("#noncached").append(html);
                }
            });
        </script>
    </form>
</body>
</html>
```

运行时，jQuery 的`$.ajax()`方法将使用`GET`动词自动以非缓存调用方式获取`TimeHandler.ashx`的输出。jQuery 方法`$.append()`会将返回的任何标记添加到 ID 为`"noncached"`的`<div>`元素中。然后（假设服务器返回成功的 200 状态码），它会将该请求的内容附加到 ID 属性为`noncached`的`<div>`元素中。

> **提示** 请记住，jQuery 使用隐式迭代。通过遵循 XHTML 规范并保持页面上元素的唯一 ID，此调用将仅更新 DOM 中的一个元素。为了组织清晰，我建议使用具有唯一 ID 的元素作为通过 jQuery 的 Ajax 调用检索的非缓存内容的存储库；特定内容将放在特定位置，通过使用 ID 并遵循 XHTML 规范，你将确保最终页面按预期显示。

图 5–4 显示了运行此页面的结果。你可以看到，在非缓存部分刷新页面后，时间发生了变化，而页面的其余部分则按预期保持缓存状态。

![图 61](img/index-154_1.jpg)
![图 62](img/index-154_2.jpg)

**图 5–4.** 刷新页面显示缓存输出以及非缓存输出

这里的“诀窍”在于，实际返回给客户端的标记始终相同。清单 5–12 详细说明了客户端在浏览此特定页面时接收到的标记。

**清单 5–12.** 客户端在每次请求时接收到的标记

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "Http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html >
<head><title>
    jQuery 通用处理程序缓存测试
</title>
<script src="js/jquery-1.3.2.min.js" type="text/javascript"></script>
</head>
<body>
    <form name="form1" method="post" action="HandlerTest.aspx" id="form1">
        <div>
            <input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE"
                value="/wEPDwUJOTU4MjMyMzI1ZGQCfpeY54+jXCEVr6SAUzKWolFFXA==" />
        </div>
        <div id="cached">
            <p>缓存时间是 <em>11/16/2009 2:38:00 PM</em>。</p>
        </div>
        <div id="noncached">
            <!-- 非缓存输出将放在此处 -->
        </div>
        <script type="text/javascript">
            $.ajax({
                type: "GET",
                url: "TimeHandler.ashx",
                cache: false,
                success: function(html) {
                    $("#noncached").append(html);
                }
            });
        </script>
    </form>
</body>
</html>
```

这个标记确实被 .NET 的`OutputCaching`缓存了，并在每次页面请求时以相同的方式忠实地返回，直到缓存过期。然而，jQuery 调用是异步的，并且`cache`参数设置为`false`，因此*客户端执行的 JavaScript 从缓存页面中生成了一个唯一请求*。当 DOM 被修改时，用户会在 DOM 中看到更新后的内容。

这是一个需要强调的重点：页面实际上被 100% 缓存了，但该缓存页面内发出的调用在每次请求时都是唯一的。



## 轻量级内容交付与异步错误处理

这种轻量级内容交付方式，对于确保网站在高用户负载压力下保持稳定性和响应能力至关重要。`HTTP Handlers` 提供了一种快速组装内容的绝佳方法，而 `jQuery` 则为你提供了有效的选项，用于进行快速的异步调用，从而轻松绕过缓存问题，且无需你进行大量不必要的底层配置。然而，需要谨慎使用，因为使用过多非缓存组件可能会将工作负载以“保证唯一请求”的形式转移回服务器，从而削弱你的可扩展性。

### 处理异步错误

在理想情况下，代码在第一次（以及随后的每一次）运行时都能完美工作。但现实中，我们知道情况并非如此，有效的错误处理是建立稳定生产环境的关键。`jQuery` 使得处理服务器端在处理异步请求时发生的异常或问题变得非常简单，并允许你根据需求对这些错误条件做出响应。与 `success` 参数类似，`jQuery` 允许你定义一个 `error` 参数，并指定你希望在客户端执行的任何操作。为了演示此功能，让我们在 `Handler` 中人为引发一个异常；具体来说，我们将引发一个“除以零”异常，如清单 5–13 所示，并确保它不会被 `try / catch` 块正确处理。

> **注意：** 这与我们在第 3 章中用于在可嵌入控件中触发异常的方法相同。

***清单 5–13.** 在 Handler 中引发未处理异常*

```csharp
public void DisplayTime()
{
    var zero = 0; // C# 不允许直接的 n / 0 操作
    _context.Response.Write("<p>当前时间是 <em>" + DateTime.Now + "</em>。</p>");
    _context.Response.Write("<p>1 除以 0 等于 " + (1 / zero) + "</p>");
}
```

在 Visual Studio 中运行代码会按预期在除以零操作时触发未处理异常，但页面会继续正常渲染，只是没有来自 handler 的期望输出。如果我们在 Firebug 中检查该请求，可以看到该异常导致 `Handler` 请求返回了 500 内部服务器错误；我们期望的输出都没有渲染到非缓存元素中，但也没有渲染任何错误信息。只有在检查请求管道时才能看到它，如图 5–5 所示。

***图 5–5.** 异常触发服务器返回 500 状态，且没有输出被添加到 DOM 中。*

现在有了一个可重现的错误，我们可以修改 `jQuery` 异步调用，添加一个 `error` 参数来处理来自服务器的这些类型响应。在这种情况下，我们将修改 DOM，添加一条消息，指示服务器端出现问题；清单 5–14 显示了修改后的 `jQuery` 代码。

***清单 5–14.** 添加错误参数以处理服务器端故障*

```html
<script type="text/javascript">
$.ajax({
    type: "GET",
    url: "TimeHandler.ashx",
    cache: false,
    success: function(html) {
        $("#noncached").append(html);
    },
    error: function(html) {
        $("#noncached").append("<p>服务器发生错误。请重试。</p>");
    }
});
</script>
</form>
</body>
</html>
```

> **警告：** 尽管 `jQuery` 在错误处理方面做得很好，但如果故障出在服务器端，则应在服务器端处理该错误。请将此类错误处理视为最后一道防线，或者更准确地说，是应对未处理异常之战中的又一件武器。需要证据吗？对此 handler 的成功调用会向客户端返回大约 40 到 50 字节的数据，而未处理的服务器异常则返回超过 3000 字节的数据；在 Firebug 中检查响应会发现，它实际上将整个 .NET “黄屏死机”页面返回给了客户端。在此实例中，这意味着返回给客户端的非缓存数据量增加了 75 倍（每次请求），这会迅速累积，更不用说未处理异常带来的额外性能损失了。

我们可以在图 5–6 中看到，`jQuery` 已经为我们处理了错误条件，并向客户端显示了适当的消息。尽管在某些情况下你可能只想忽略错误并什么都不显示，但 `jQuery` 确实为你提供了必要的钩子，以便你根据应用程序的需要来处理错误。

***图 5–6.** 错误已被 jQuery 检测并处理。*

### 处理 DOM 修改

关于动态修改页面，我们还需要考虑另一种情况：当我们插入的内容本身旨在修改页面时，此类更新的性质会产生特定效果。例如，JavaScript 支持多种页面修改方式；一种常见的方法是 `document.write()` 函数，它允许直接插入到 DOM 中。Google Analytics 就是使用这种修改方式的外部脚本之一。如果你通过异步 handler 加载 Google Analytics 脚本，结果可能会令人惊讶，因为页面会立即完全变白。

通过一个示例来分析和解决这个问题是最简单的方法。考虑清单 5–15 中的页面，我将其命名为 `dom.aspx`。该页面使用 `jQuery` 加载 `ContentHandler.ashx` 文件的输出，并将其添加到一个 ID 为 `noncached` 的元素中。

***清单 5–15.** 用于通过 jQuery 进行修改的示例页面*

```html
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="dom.aspx.cs"
    Inherits="jQueryPlayground.dom" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html >
<head runat="server">
    <title>DOM 修改测试</title>
    <script src="js/jquery-1.3.2.min.js" type="text/javascript"></script>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <h1>DOM 修改测试</h1>
            <p>此内容将被 JavaScript 覆盖。</p>
            <p id="noncached">
                <!-- 此处为非缓存内容 -->
            </p>
        </div>
    </form>
    <script type="text/javascript">
        $.ajax({
            type: "GET",
            url: "ContentHandler.ashx",
            cache: false,
            success: function (html) {
                $("#noncached").append(html);
            }
        });
    </script>
</body>
</html>
```

虽然我们还没有创建 `ContentHandler.ashx` handler，但在浏览器中查看时，页面看起来如图 5–7 所示。

***图 5–7.** 简单页面的输出*

清单 5–16 演示了一个满足页面需求的简单 handler。请注意，该 handler 的输出是一行 JavaScript，它使用 `document.write()` 方法向页面添加内容。

***清单 5–16.** 返回 JavaScript 的简单 Handler*

```csharp
using System;
using System.Web;

namespace jQueryPlayground
{
    public class ContentHandler : IHttpHandler
    {
        public void ProcessRequest(HttpContext context)
        {
            context.Response.ContentType = "text/html";
            context.Response.Write("<script type=\"text/javascript\">document.write('这应该是页面的唯一内容。');</script>");
        }

        public bool IsReusable
        {
            get
            {
                return false;
            }
        }
    }
}
```

图 5–8 展示了使用此 handler 代码运行 `dom.aspx` 页面的结果。虽然我们期望 ID 为 `noncached` 的元素会追加 handler 中的文本，但整个页面却被替换了。发生了什么？

***图 5–8.** JavaScript 显著修改了我们的页面。*



# `document.write()` 的正确用法

正确使用 `document.write()` 的前提是，调用它的页面本身必须已完全加载。如果在文档完全加载后调用它，则会创建一个新文档。这正是我们问题的根源：`dom.aspx` 页面已完整加载，而异步调用在此之后才从一般处理程序追加内容。当浏览器执行处理程序返回的 JavaScript 时，`document.write()` 函数会创建一个新文档，旧的标记丢失，从而产生如图 5-8 所示的输出。

幸运的是，我们完全有权利和能力在自己的代码中重写 `document.write()` 函数，并根据应用程序的需要处理其行为。然而，重要的是要在该函数被调用和使用之前进行重写；清单 5-17 展示了如何使用 jQuery 重写此函数。

***清单 5-17.** 重写 `document.write()` 方法*

```javascript
<script type="text/javascript">
$.ajax({
    type: "GET",
    url: "ContentHandler.ashx",
    cache: false,
    success: function (html) {
        $("#noncached").append(html);
    }
});
</script>
```

在浏览器中再次查看 `dom.aspx` 页面，确认我们已经捕获并处理了 `document.write()` 方法。处理程序的输出已成功追加到目标页面，如图 5-9 所示。

***图 5-9.** 重写 `document.write()` 以将输出追加到目标元素*

**153**

![Image 68](img/index-162_1.jpg)

第 5 章 ■ 表示层中的 jQuery 与 Ajax

■ **注意** 尽管在此例中可行，但这并非适用于所有情况的理想解决方案。与处理 URL 映射的方式类似，重写浏览器的渲染方法需要承担重大责任；在处理第三方 JavaScript 时，这可能会导致一些意外行为，应谨慎操作。

## 使用 jQuery 改进 CMS 管理后台

jQuery 以其强大和灵活而享有盛誉。我们已经看到它在 DOM 修改和 Ajax 方面的易用性；现在，我们可以将其中一些技术应用于管理后台，打造一个更具吸引力、更用户友好的界面。

让我们先查看图 5-10、图 5-11 和图 5-12；这些图片展示了 CMS 管理后台的用户界面。图 5-10 显示了可嵌入编辑器，系统用户的大部分时间可能都会花在这里。第一个面板默认自动打开，并显示系统中所有内容都将具备的基本属性。

***图 5-10.** CMS 页面的管理编辑器*

**154**

![Image 69](img/index-163_1.jpg)

第 5 章 ■ 表示层中的 jQuery 与 Ajax

图 5-11 显示了用户点击某些面板将其展开后的主页。我们将应用 jQuery 的动画功能来平滑地展开和折叠面板；这种小细节比生硬地出现显得更精致。

***图 5-11.** 面板展开后的可嵌入编辑器*

**最后，图 5-12 显示了用户禁用 JavaScript 后的主页。此图中有几个要点：请注意，所有面板默认都是展开的（这是优雅降级的一个具体实例）。此外，页脚中出现了一小段文字，通知用户 JavaScript 已被禁用，应重新启用它，以便 CMS 能够按预期提供完整的用户体验。

![Image 70](img/index-164_1.jpg)

第 5 章 ■ 表示层中的 jQuery 与 Ajax

***图 5-12.** 禁用 JavaScript 后的管理后台主页*

### 创建可折叠面板

我们可以通过为页面右侧的可折叠面板创建可重用的标记、样式和脚本，来开始管理控制台的工作。这些面板背后的理念是使用简单、清晰的标记（并且尽可能少用）。清单 5-18 展示了一个可折叠面板的标记。

***清单 5-18.** 可折叠面板的标记*

```html
<div class="collapseWrapper">
    <h3>
        标题在此
    </h3>
    <div class="collapse">
        <p>
            内容在此；你可以向这些特定元素中添加相当多的内容。
        </p>
    </div>
</div>
```

■ **提示** 你不必为内部的 `<div>` 指定一个类。你可以使用 CSS，通过 `next()` 方法将适用的样式定位到类为 `collapseWrapper` 的元素内 `<h3>` 之后的第一个 `<div>`。我选择这种方式是为了清晰，但两种方式都完全可行。最大的决定因素是你是否希望将折叠样式应用于可能不在此特定层级结构中的其他元素。

第 5 章 ■ 表示层中的 jQuery 与 Ajax

为什么我们使用类而不是 ID？在整个 CMS 中，我们力求尽可能遵循 Web 标准，而 XHTML 规范规定，任何给定页面上的元素，如果提供了 ID，则该 ID 必须是唯一的。两个元素具有相同的 ID 是违反规范的；但多个元素应用相同的类则不违反。

现在我们有了面板的基本结构，需要为它们设置样式以匹配我们之前看到的设计；清单 5-19 包含了赋予可折叠面板外观的 CSS。样式相当直接；`<h3>` 元素具有粗体白色文本和黑色背景。框的其余部分被设计为与标题形成鲜明对比，并且对边框和框本身的下方应用了一些视觉增强效果，如图 5-13 所示。

***清单 5-19.** 可折叠面板的 CSS*

```css
.collapseWrapper *
{
    font-family: Calibri;
}

.collapseWrapper h3
{
    -moz-border-radius-topleft: 5px;
    -moz-border-radius-topright: 5px;
    background-color: #000;
    color: #FFF;
    font-size: 1.2em;
    margin: 0;
    padding: 0 4px 0 10px;
}

.collapse
{
    -moz-box-shadow: 5px 5px 5px #CCC;
    border: 1px solid #000000;
    margin: 0;
    padding: 0 11px 11px;
}
```

■ **提示** 如果你已经有一些 CSS 经验，可能会想知道 `-moz-border-radius` 和 `-moz-box-shadow` 属性是什么。它们是 Mozilla 对 CSS3 新增的圆角和投影功能的特定实现，消除了对预制图片或其他 hack 的需求。Internet Explorer 用户无法从这组属性中受益，他们将看到普通的 90 度直角且没有任何阴影。这是优雅降级的一个例子，因为这些功能的缺失纯粹是美学问题，完全不会改变页面的功能。

![Image 71](img/index-166_1.jpg)

第 5 章 ■ 表示层中的 jQuery 与 Ajax

***图 5-13.** 应用了 CSS 的示例面板*

### 使用 jQuery 实现展开

如果你还记得本章前面部分，我们讨论了 jQuery 如何在选择 DOM 元素时自动默认为隐式迭代类型的行为。我们可以利用这一点来创建面板的展开和折叠行为；清单 5-20 就是实现 CMS 管理后台面板行为所需的全部代码。

***清单 5-20.** 处理面板行为的 jQuery 代码*

```javascript
<script type="text/javascript">
$("h3").click(function () {
    $(this).next(".collapse").slideToggle(100);
});
$(".collapseWrapper").children(".collapse").hide();
$(".collapseWrapper:eq(0)").children(".collapse").show();
</script>
```

让我们详细看看这段代码。此脚本的第一个任务是将代码附加到页面上每个 `<h3>` 元素的 click 事件。这可能不是你想要的；它可能范围太广。如果你打算在管理页面上将 `<h3>` 元素用于面板标题以外的其他目的，那么你需要更具体一些，选择 `$(".collapseWrapper h3")`，因为当前的实现会影响 DOM 中的每一个 `<h3>`，而后者则不会。



# 点击函数所附带的代码会识别 `<h3>` 之后、具有 `collapse` 类属性的下一个元素（通过名称恰当的 `next()` 方法实现），并使用滑动动画（通过 `slideToggle()` 方法实现）切换该元素的可见性，该动画的完成时间为 100 毫秒的整数值。

![图片 72](img/index-167_1.jpg)

## 第 5 章 ■ 表示层中的 jQuery 与 AJAX

请注意隐式迭代的效果；我们无需遍历 DOM 中的元素，也无需在代码中采取任何额外步骤，就能将所需的行为附加到我们想要选择的每一个元素上。假设我们在页面中添加第二个面板，如图 5–14 所示；尽管标记发生了变化，但我们无需调整 jQuery 代码来适应它；jQuery 自动为我们处理了这一切。

***图 5–14.** 隐式迭代省去了我们为每个 `<h3>` 附加额外编码的工作。*

脚本的接下来两行会自动隐藏和显示面板中的特定元素；第一行隐藏了任何具有 `collapseWrapper` 类属性的元素的所有子元素。这段代码负责实现我们在图 5–10 中看到的行为，即用户浏览到主页时每个面板都是关闭的。第二行完成了所需的行为，并打开页面中第一个具有 `collapseWrapper` 类属性的元素下、具有 `collapse` 类属性的子元素。这两行的最终结果是，当用户浏览到该页面时，第一个面板是展开的，其余面板则是关闭的。

正是这种设计模式确保了页面能够优雅降级；如果用户禁用了 JavaScript，所有面板仍然可见，因为我们使用了 jQuery 来隐藏它们。

如果没有启用 JavaScript，该操作无法完成，面板保持可见，从而保证用户仍然可以使用页面的全部功能。

## 第 5 章 ■ 表示层中的 jQuery 与 AJAX

### 显示 JavaScript 禁用消息

我们可以应用相同的模式，在用户禁用 JavaScript 时，在页面页脚显示错误消息。首先，我们需要一个页面元素，可以通过 jQuery 选择它来修改其行为，如清单 5–21 所示。

***清单 5–21.** 用于存放消息的简单段落元素*

```
<p id="nonScript">
需要启用 JavaScript 才能正常使用管理控制台功能。
</p>
```

像清单 5–22 那样为这个元素设置样式，可以增加一些视觉上的吸引力，并确保该元素能够突出显示；定义的属性使消息呈现亮红色、粗体，并且比客户端浏览器中的基准文本大小稍大。

***清单 5–22.** 为错误消息设置样式以使其突出显示*

```
#nonScript
{
font-family: Calibri;
font-size: 1.2em;
font-weight: bold;
color: #f00;
}
```

现在只需要一点 jQuery 代码，如清单 5–23 所示，就可以在页面加载时隐藏该特定元素。

***清单 5–23.** 处理面板行为的 jQuery 代码*

```
<script type="text/javascript">
$("h4").click(function () {
$(this).next(".collapse").slideToggle(100);
});
$(".collapseWrapper").children(".collapse").hide(); 
$(".collapseWrapper:eq(0)").children(".collapse").show();
$("#nonScript").hide();
</script>
```

图 5–15 展示了这段代码的输出结果。在禁用 JavaScript 的情况下，所有面板都是可见的，红色的错误消息也同样可见。尽管某些功能可能依赖于 JavaScript 才能正常运行，但如果用户碰巧在未启用 JavaScript 的情况下访问，我们也不会让用户束手无策，而不给出任何关于哪里出了问题的提示。

![图片 73](img/index-169_1.jpg)

## 第 5 章 ■ 表示层中的 jQuery 与 AJAX

***图 5–15.** 禁用 JavaScript 后，消息出现，面板自动展开。*

### 防错机制

优秀的 Web 应用程序的一个特点就是使用了*防错机制*。防错机制并不仅限于 Web 应用程序，它们无处不在。它们阻止我们在微波炉正在加热食物时打开它，阻止我们在汽车已经挂挡时启动它，或者阻止我们把 SIM 卡反向插入手机。它们如此普遍，以至于我们常常注意不到它们的存在，但如果它们缺失了，我们肯定会察觉到。简而言之，防错机制是一种防错设计，有助于让用户保持在正确的操作轨道上，并减少使用应用程序时的挫败感。

> **提示** 罗伯特·霍克曼在他的著作《设计显而易见：Web 应用程序设计的常识方法》（New Riders Press，2006 年）中，出色地讨论了多种帮助强化 Web 应用程序以抵御用户错误的方法。

CMS 在几个关键位置使用 jQuery 添加了防错机制；其中最值得注意的是页面内容的管理编辑器。如果用户对页面上的任何内容进行了修改，并试图导航离开（通过点击后退按钮、指向新页面的链接等），浏览器会被指示提醒用户页面已被修改，并给他们一个保存更改或放弃更改的机会。图 5–16 展示了这一机制的实际效果；这是一个如此简单的操作，但却可能决定用户是满意地留下还是成为前用户。

![图片 74](img/index-170_1.jpg)

## 第 5 章 ■ 表示层中的 jQuery 与 AJAX

***图 5–16.** 浏览器提醒用户，如果不保存，他们将丢失更改。*

创建这种机制的第一步是建立一个标志，用于表示页面是否已被修改（或处于“脏”状态）且尚未保存。清单 5–24 展示了如何做到这一点。

***清单 5–24.** 开始创建防错机制*

```
var isDirty = false;
$(document).ready(function () {
});
```

接下来，我们需要确定什么才算是应将 `isDirty` 标志设置为 `true` 的“更改”。

显而易见的第一选择是页面上文本字段的修改。为了处理这种情况，我们需要拦截文本字段的 `keydown()` 事件，并在此时设置该标志。清单 5–25 展示了如何将代码附加到 `keydown()` 事件上。

## 第 5 章 ■ 表示层中的 jQuery 与 AJAX

***清单 5–25.** 将代码附加到页面上文本字段的 `keydown()` 事件*

```
var isDirty = false;
$(document).ready(function () {
});
```

最后，我们将一些代码附加到浏览器的 `onbeforeunload()` 事件上，如清单 5–26 所示；当用户试图离开当前页面时，此事件将触发。浏览器会在加载新页面之前卸载当前页面。正是这个过渡事件给了我们一个机会，可以提示用户确认他们是否要这样做。

***清单 5–26.** 将代码附加到 `onbeforeunload()` 事件*

```
var isDirty = false;
$(document).ready(function () {
});
```

从逻辑上讲，页面上的某个元素必须负责保存页面的修订版或将其发布到线上站点。因此，我们必须有一种方法将 `isDirty` 标志翻转为 `false`，这样就不会不必要地提示用户。清单 5–27 展示了 CMS 如何通过将 `isDirty` 标志标记为 `false`，来豁免“保存修订版”和“发布到线上站点”按钮。

***清单 5–27.** 提交按钮应将页面标记为已保存*

```
var isDirty = false;
$(document).ready(function () {
$('h2').addClass('underlined');
$(function () {
document.write = function (input) {
$("#noncached").append(input);
}
});
$('input[type=text]').keydown(function () {
isDirty = true;
});
$('input[type=text]').keydown(function () {
isDirty = true;
});
window.onbeforeunload = (function () {
if (isDirty) {
return ('页面内容已被修改；离开此页面将放弃这些更改。');
}
});
$('input[type=text]').keydown(function () {
isDirty = true;
});
```



## 排版后的内容

`***});***`

```
$('input[type=submit]').click(function () {
    isDirty = false;
});

window.onbeforeunload = (function () {
    if (isDirty) {
        return ('Page contents have been modified; leaving this page will abandon these changes.');
    }
});
```

在用户离开未保存的页面之前进行提示，这一简单操作的价值不可估量；作为开发者，我们仅需编写 14 行 JavaScript/jQuery 代码（不含空白行）即可实现。与帮助确保用户避免不必要的错误、防止丢失可能花费大量时间定制的内容相比，这点成本简直微不足道。

## 总结

我们概览了 jQuery，了解了它解决的问题，以及它为希望加快并简化客户端代码创建的开发者带来的好处。接着，我们总体介绍了 Ajax 技术，以及 jQuery 如何处理客户端与服务器之间的异步请求。

然后，我们构建了一个 HTTP 处理程序，以轻量、低开销的方式交付内容，并使用 jQuery 从缓存页面调用该处理程序，并用非缓存内容更新页面。接着，我们利用 jQuery 的动画功能来增强网站管理部分的外观，并学习了如何应用优雅降级技术，为可能禁用 JavaScript 的用户提供流畅体验。最后，我们讨论了防错法（poka-yoke）设备，以及如何帮助 CMS 管理端实现用户体验的防错。在后续探讨分布式缓存解决方案时，我们将着眼于加固系统本身，降低服务器负载，并提升 CMS 整体的稳定性。

# 第 6 章

## 通过 Memcached 实现分布式缓存

*“如果你想着手开发某个宏伟的新事物，你不需要数百万美元的资本。你只需要足够的披萨和健怡可乐塞进冰箱，一台便宜的 PC 用来工作，以及坚持到底的决心。”*
——约翰·卡马克

在处理每天处理数百万次（或更多）请求的大型应用时，即使是编写良好的数据密集型应用也可能开始出现裂痕。这些问题可能表现为响应缓慢、超时，或在传入流量减少之前完全失去服务。

除了磁盘 I/O 之外，性能预算中成本最高的任务之一是与数据库之间的通信。尽管当今的关系型数据库管理系统（RDBMS）在存储执行计划和快速检索数据方面表现出色，但有时请求的庞大数量以及处理请求时的微小延迟，会使处理管道中的某个组件不堪重负。显而易见的解决方案是缓存频繁使用或变化不频繁的数据，以避免访问数据库。然而，这并非万能药。对于部署在多个服务器上的应用（例如，在负载均衡环境中），会话内缓存很快就会变得不足，原因我们稍后会探讨。在本章中，我们将讨论该问题的解决方案：分布式缓存。我们将介绍它是什么、不是什么，以及使用它的最佳实践。我们还将为 CMS 创建一个树形结构，并探讨分布式缓存为何是存储此类对象的理想场所；我们还将了解为何正确配置 Memcached 对于有效使用缓存至关重要。

## 什么是分布式缓存，它为何重要？

定义分布式缓存最简单的方法是与典型的会话内缓存进行比较。假设我们有一个在单服务器环境中的假设性应用；我们这台孤立的机器托管着应用，可能也托管着数据库。在这种情况下，使用 .NET 提供的会话内缓存是完全可接受的（而且绝对更快）。假设数据层设计良好，你的缓存命中率应该会迅速变得非常高，数据库流量也会相应减少。

> **提示** 缓存命中率指的是对缓存的请求中成功返回数据的百分比。对于任何特定的数据点，你需要首先检查缓存中是否存在特定的键值对。如果该值存在，你可以检索它并继续；否则，你必须从数据源（RDBMS、XML 源、平面文件等）请求该数据点，然后将该值插入缓存以供下次检索。

显然，你希望缓存命中率尽可能高；将处理时间浪费在过多的缓存未命中上，有时比根本没有缓存更糟糕。

这种设计的局限性只有在转向更复杂的应用托管架构时才会显现。考虑一个场景：你的应用托管在五台位于负载均衡器后面的 Web 服务器上。负载均衡器处理传入的 HTTP 请求，并将流量引导至能够处理额外流量的服务器，从而将工作负载分散到五台机器上（因此称为“负载均衡”）。

你所熟悉的 .NET 缓存与特定机器上应用实例的特定实例绑定；这意味着，如果你的用户命中了机器 A 并将键 `"foo"` 的值存储在缓存中，他们的下一个请求可能会导致他们与机器 B 通信。.NET 缓存不是分布式的，因此机器 B 不知道机器 A 上存在的键值对 `"foo"`。其后果是缓存命中与未命中的比率低得可怜，尤其是随着服务器数量的增加。在机器数量少且流量低的环境中，你可能还能勉强应付，但当流量增加时，这将成为一个潜在的严重瓶颈。

## Memcached

这时，Memcached 登场拯救局面。Memcached 是一个免费、开源、分布式的缓存应用，由 Danga Interactive 编写，该公司正是广受欢迎的 LiveJournal 的幕后公司。让我们先思考一下 LiveJournal 的性质。如果你不熟悉这个网站，只需知道 LiveJournal 是一个非常流行的博客网站，用户可以在上面互加好友并建立社区。对于像在线博客这样的实体，很快就会发现很多数据变化不频繁；博客文章往往是静态实体（这不是硬性规定，而是一种典型的行为概括）。当缓存通常能更快地处理预制的单个数据点时，不断从数据库请求变化不频繁的数据就显得不太合理。

Memcached 的开发目的是让 LiveJournal 能够将其缓存分布到任意数量的服务器上，从而减轻这些代价高昂的数据库访问。自那以后，它变得极为流行，被 Facebook、Twitter、Digg 和 YouTube 等众多公司采用。Memcached 的优势之一在于，许多来自不同公司的经验丰富的开发者和工程师都为它的代码做出了贡献，增加了功能，并提高了稳定性和性能。最终效果是，我们拥有了一款经过实战检验的软件，它已在企业级真实生产环境中一次又一次得到验证……而且，它完全免费。



### 提示：Memcached 的重要性

Memcached（以及更广泛的分布式缓存类别）对于高流量网站的可扩展性潜力有多重要？当 Facebook 推出为个人主页创建特定友好 URL 的选项时，前 3 分钟内就有 20 万人使用了此功能。每个用户名都需要检查是否可用，因此 Facebook 创建了一个专门的 Memcached 层，分配了 1TB 内存来处理此任务。一小时内，就有 100 万人使用了该服务，其正常运行完全归功于 Memcached 层的快速特性，而无需进行代价高昂的数据库查询。你可以在 Facebook 的工程博客上阅读更多相关信息：`http://www.facebook.com/note.php?note_id=39391378919`。

Memcached 可以托管在 Windows 或 Unix 环境中。一旦 Memcached 实例运行起来，它会在特定端口（默认为 `11211`）上监听请求，并提供一组有限的 API 用于 CRUD（创建、读取、更新和删除）操作，以及一些诊断命令。通常你不会直接与 Memcached 通信；更常见的是，你会使用客户端来完成。客户端提供了多种好处，包括处理数据压缩/解压缩以及底层的 TCP/IP 或 UDP 通信需求，这样你就不必自己实现这些功能（当然，你完全可以自己实现）。此外，Memcached 应该是容错的；如果你有 10 台服务器处理 Memcached 请求，你应该能够随时从池中移除任何一台服务器而不会出现问题。客户端库有助于管理服务器池并识别健康、响应迅速的机器。

### 能否遍历 Memcached 中的条目？

由于其内部结构，Memcached 默认不支持的一项功能是遍历和列出其所有内容。例如，你无法构建一个 `for` 循环来输出缓存中的每个条目；这并非限制，而是整体系统设计的一个副作用。这使得正确且高效的键名管理对于缓存工作的成功至关重要。

如果需要，你可以在内存中创建一个已注册键的列表，但为了在键过期时确保列表的准确性而管理和轮询 Memcached 实例，考虑到键创建的开销很低，这很可能比其本身的价值需要更多的基础设施投入。

### 获取 Memcached 客户端库

有多种 Memcached 客户端可用，它们支持大量的语言和平台。

就本章而言，我们将使用可从 `http://sourceforge.net/projects/memcacheddotnet/` 获取的 .NET Memcached 客户端库。该项目包含可导入到 .NET 应用程序中的 DLL，这些 DLL 将连接到 Memcached 服务器。

当你下载并解压此项目后，会发现存在各种源代码控制文件夹。库文件本身位于 `\memcacheddotnet\trunk\clientlib\src` 文件夹中。

你需要打开 .NET 2.0 版本的解决方案并构建它；这将创建可在应用程序中使用的实际 DLL，如图 6-1 所示。`\clientlib\lib` 文件夹及其子文件夹包含其他库，例如作为客户端库依赖项的 `log4net`。

![图 75](img/index-176_1.jpg)

**图 6-1.** 客户端库构建成功的输出

现在你已经有了与 Memcached 服务器通信所需的客户端库，我们需要实际设置一个 Win32 端口的实例。Memcached 的一个免费端口可在 `http://jehiah.cz/projects/memcached-win32/` 获取。如果你愿意，可以随意下载并探索源代码；就本章而言，我们只需要关注二进制文件。

### Memcached 入门指南

获取 Win32 版本的 Memcached 服务器后，打开一个新的命令提示符窗口，并导航到你放置它的目录。输入 `memcached -vv`，然后按 Enter。这将以详细模式启动一个新的 Memcached 实例（省略 `-vv` 参数将启动实例，但不会向控制台窗口发送任何输出）。你也可以将 Memcached 作为 Windows 服务启动，但我们目前不打算介绍这一点；现在，我们希望访问正在发生的实时操作，而如果启动 Windows 服务，我们将无法做到这一点。

当 Memcached 启动时，你会看到默认的 slab 分配，包括该 slab 可接受的最大对象大小（以字节为单位），以及该最大大小对象总共能容纳多少个。*slab* 是一种内存抽象，用于容纳特定大小范围内的对象。这里的好处是，你无需进行任何特定的编码来将对象与 slab 对齐；Memcached 会自动为你处理。图 6-2 显示了默认的 slab 分配。我们将在本章后面讨论关于 slab 大小的配置考虑。

![图 76](img/index-177_1.jpg)

**图 6-2.** 以详细模式运行 Memcached 实例以查看实时活动

> **注意** 最初的 Memcached 依赖于 `glibc malloc` 调用。这导致任何单个实例连续运行几天后，会出现地址空间碎片化和各种性能问题。最终，Memcached 实例会直接崩溃。较新版本的 Memcached 使用自定义的 slab 分配系统，其中条目会根据其大小自动放入特定的桶中；例如，默认情况下，在 500,000+ 的 slab 中只有 2 个用于大条目的空间，但在大小为 80 的 slab 中有超过 13,000 个空间。原因是什么？你更可能存储许多小条目，而不是许多大条目。

当你启动一个实例时，你可以（并且很可能会）调整和重新定义这些 slab 类。目前，默认设置工作正常，尽管在本章结束时，我们将确定默认设置不适用的情况，以及如何更改它们。

![图 77](img/index-178_1.jpg)

Memcached 在启动时通过控制台输出的最后一行通常是类似 `<112 server listening` 的内容。此时，服务器能够接受传入请求。我们*不必*使用手写代码来实现这一点；如果需要，我们可以使用 Telnet 与该实例通信。打开一个新的命令窗口，输入 `telnet localhost 11211`。Memcached 实例将报告有一个新客户端已连接到服务器，如图 6-3 所示。

**图 6-3.** 通过默认端口 `11211` 使用 Telnet 连接。Memcached 实例显示了一个新连接。

通过 Telnet 等直接连接使用 Memcached 需要对 Memcached 协议有相当深入的了解，这很大程度上是因为当你语法错误时返回的消息可能对解决问题帮助不大。话虽如此，一旦你在生产环境中运行它，能够通过 Telnet 连接对于诊断应用程序问题、检查缓存健康状况等非常有用。在撰写本文时，当前协议位于 `http://github.com/memcached/memcached/blob/master/doc/protocol.txt`；绝对值得将其加入书签并随时方便访问。



# 注意

在深入代码之前，请允许我花点时间强调一个关键点：缓存并非易事。将对象存入缓存并取出固然简单，但知道缓存什么、何时缓存（或许更重要的是何时过期）才是构建高效缓存层的核心。最省事的做法似乎是把所有内容都频繁缓存起来，但你的应用程序需求可能并不适合这种方案。

此外，如果在开发过程中过早引入缓存，有时会掩盖各种类型的错误；这也是我们为何在开发后期才讨论它的原因之一。

.NET 4 框架的优势之一在于能够为缓存（包括 `OutputCache`）替换提供程序。因此，如果我们希望在设计缓存选项时具备灵活性，就应该将具体实现细节隐藏在库中，通过抽象和包装器来操作。接下来的几个示例将直接使用我们构建的客户端库来演示其工作原理；随后我们会用其他代码将其包装起来，隐藏实际执行的操作。

### 直接使用客户端库

创建一个名为 `MemcachedTest` 的新控制台应用程序。添加对 `MemcachedClient` 库的引用，然后将清单 6-1 中的代码添加到 `Program.cs` 文件中。

**清单 6-1.** 使用 Win32 Memcached 客户端存储和检索三个对象

```csharp
using System;
using System.Text;
using Memcached.ClientLibrary;

namespace MemcachedTest
{
    class Program
    {
        static void Main(string[] args)
        {
            MemcachedClient cache = new MemcachedClient();
            string[] serverPool = { "127.0.0.1:11211" };
            SockIOPool pool = SockIOPool.GetInstance();
            pool.SetServers(serverPool);
            pool.Initialize();

            cache.Add("Test", "Value");
            cache.Add("Foo", "Bar");
            cache.Add("Number", 5);

            Console.WriteLine(
                "{0}, {1}, {2}", cache.Get("Foo"), cache.Get("Test"), cache.Get("Number")
            );
            Console.ReadLine();
        }
    }
}
```

这段代码实际上相当直观：首先，我们将服务器池配置为一个数组，并通过调用 `SetServers()` 将特定实例添加到其中。接着，我们使用 `Add()` 方法以传统的键值对格式将对象添加到缓存中。最后，我们通过 `Get()` 方法检索项目，并将值输出到控制台窗口，如图 6-4 所示。

# 警告

通过 Memcached 客户端存储和检索对象时，你操作的是 .NET 类型对象。因此，你有责任遵循良好的编码实践；如果你在缓存中存储了一个字符串对象，却试图将其检索到整数变量中，IDE 或编译时不会报错。只有当从 Memcached 实例读取值时，运行时才会抛出异常。稍后，我们将创建一个泛型类，以帮助明确处理对象传输的代码意图。

**图 6-4.** Memcached 执行查找的速度非常快，尤其是在涉及的对象较小时。

### 编写 Memcached 库

既然我们已经确认能够连接到实例，就可以将与 Memcached 通信的代码提取出来，隐藏到单独的库中。创建一个名为 `MemcachedLib` 的新类库，添加对客户端库的引用，并在项目中添加一个名为 `Client.cs` 的文件（同时可以删除默认的类文件）。我们还将创建一个私有的 `MemcachedClient` 来保存客户端库实例，并在初始化代码时检查其是否存在（参见清单 6-2）。

**清单 6-2.** 用于保存 Memcached 实例连接的静态类

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using Memcached.ClientLibrary;

namespace MemcachedLib
{
    public static class Client
    {
        private static string[] _serverPool = { "127.0.0.1:11211" };
        private static MemcachedClient _memcached;
        private static SockIOPool _pool;

        public static MemcachedClient InitClient()
        {
```


```csharp
if (_memcached == null) _memcached = new MemcachedClient();

if (_pool == null)
{
    _pool = SockIOPool.GetInstance();
    _pool.SetServers(_serverPool);
    _pool.Initialize();
}

return _memcached;
```

前面我们简要提到，存入缓存和从缓存中取出的项都是 `object` 类型，因此容易发生（拆）装箱和类型转换错误。我们可以通过创建一个接受泛型类型的类来解决部分问题。在库中添加一个名为 `CacheItem.cs` 的新类文件。这个类将作为处理缓存操作的基本实体（参见清单 6-3）。

**清单 6-3.** 一个用于向 Memcached 实例传输强类型对象的泛型类

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace MemcachedLib
{
    public class CacheItem<T>
    {
        public string Key { get; set; }
        public T Value { get; set; }

        public void Save()
        {
            Memcached.ClientLibrary.MemcachedClient m = Client.InitClient();
            m.Add(Key, Value);
        }

        public T Get()
        {
            Memcached.ClientLibrary.MemcachedClient m = Client.InitClient();
            this.Value = (T)m.Get(Key);
            return this.Value;
        }
    }
}
```

`CacheItem` 对象负责自身的存储和检索；在这里，这属于我个人的偏好。你也可以选择让该类只包含一个字符串类型的 `Key` 属性和一个泛型类型 `T` 的 `Value` 属性，然后让另一个类负责存储和检索。正如我们将在下一个示例中看到的，让对象自身负责这些任务会带来非常自然的语法。

> **注意：** 目前，我们仍然依赖于 `Save()` 和 `Get()` 方法中基于 Memcached 客户端库的具体实现。我们将在后续步骤中提取该功能，以将 `CacheItem` 类与 Memcached 客户端完全解耦。

让我们再次回到控制台应用程序，并修改它以使用这个新的泛型类。添加对 `MemcachedLib` 项目的引用，并对 `Program.cs` 文件进行加粗的修改（参见清单 6-4）。图 6-5 显示了输出结果。

**清单 6-4.** 使用新的泛型类与 Memcached 实例通信

```csharp
using System;
using System.Text;
using MemcachedLib;
using System.Diagnostics;

namespace MemcachedTest
{
    class Program
    {
        static void Main(string[] args)
        {
            AddTest();
            GetTest();
            Console.ReadLine();
        }

        private static void AddTest()
        {
            CacheItem<string> test =
                new CacheItem<string> { Key = "Test", Value = "Value" };
            test.Save();

            CacheItem<string> foo = new CacheItem<string> { Key = "Foo", Value = "Bar" };
            foo.Save();

            CacheItem<int> number = new CacheItem<int> { Key = "Number", Value = 5 };
            number.Save();
        }

        private static void GetTest()
        {
            CacheItem<string> test = new CacheItem<string> { Key = "Test" };
            CacheItem<string> foo = new CacheItem<string> { Key = "Foo" };
            CacheItem<int> number = new CacheItem<int> { Key = "Number" };

            Console.WriteLine("{0}, {1}, {2}", test.Get(), foo.Get(), number.Get());
        }
    }
}
```

**图 6-5.** 新的泛型类让我们能更好地控制如何处理 Memcached 中的对象。

### 测试库

你可能已经注意到，我们在 `Program.cs` 文件中添加了对 `System.Diagnostics` 的引用，但尚未使用该命名空间中的任何内容。我们将修改 `Program` 类，使其将缓存操作迭代 1000 次，并测试完成这些操作所需的时间。我们想要识别任何潜在的性能瓶颈，同时确定 .NET Framework 管理与我们对象相关的内存的效率（参见清单 6-5）。

**清单 6-5.** 使用秒表将初始方法运行 1000 次，以确定大致执行时间

```csharp
namespace MemcachedTest
{
    class Program
    {
```



```csharp
static void Main(string[] args)
{
    for (int i = 0; i < 1000; i++)
    {
        Stopwatch sw = new Stopwatch();
        sw.Start();
        AddTest();
        Console.WriteLine("Operation took {0}ms.", sw.ElapsedMilliseconds); sw.Stop();
        sw.Reset();
        sw.Start();
        GetTest();
        Console.WriteLine("Operation took {0}ms.", sw.ElapsedMilliseconds); sw.Stop();
        sw.Reset();
    }
    Console.ReadLine();
}
```

图 6–6 展示了我们期望看到的结果。即使经过 1000 次迭代，操作完成时间仍然在 3 到 5 毫秒之间。应用程序的内存使用量在各次运行中也保持一致，全程大致占用 25KB 到 26KB 的最大值，如图 6–7 所示。

![Image 82](img/index-185_1.jpg)
![Image 83](img/index-185_2.jpg)

**图 6–6.** 即使连续运行 1000 次，执行时间也非常稳定。

**图 6–7.** 在 1000 次运行中，内存使用量保持一致。

### 从缓存中删除对象

最后一个主要操作是删除，它非常简单。添加到 `CacheItem` 类中的 `Delete()` 方法将负责从缓存中移除对象（参见清单 6–6）。

**清单 6–6.** 一个用于将强类型对象传输到 Memcached 实例的泛型类

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace MemcachedLib
{
    public class CacheItem<T>
    {
        public string Key { get; set; }
        public T Value { get; set; }

        public void Save()
        {
            Memcached.ClientLibrary.MemcachedClient m = Client.InitClient();
            m.Add(Key, Value);
        }

        public T Get()
        {
            Memcached.ClientLibrary.MemcachedClient m = Client.InitClient();
            this.Value = (T)m.Get(Key);
            return this.Value;
        }

        public void Delete()
        {
            Memcached.ClientLibrary.MemcachedClient m = Client.InitClient();
            m.Delete(this.Key);
        }
    }
}
```

### 复杂对象类型

到目前为止，我们存储的对象都是简单的 .NET 类型，例如 `int` 和 `string`。尽管 Memcached 客户端库能够为我们处理大部分管道和基础设施工作，但在类设计方面，我们仍然需要考虑一些因素。为了演示这一点，在 `MemcachedTest` 项目中创建一个名为 `CustomObject.cs` 的新类文件。该类将持有一个理论上的业务实体，该实体公开 `CustomerID`、`CustomerName` 和 `Salary` 属性（参见清单 6–7）。

**清单 6–7.** 一个表示业务层实体的简单自定义对象

```csharp
using System;

namespace MemcachedTest
{
    public class CustomObject
    {
        public int CustomerID { get; set; }
        public string CustomerName { get; set; }
        public decimal Salary { get; set; }
    }
}
```

现在，我们可以修改 `Program.cs` 文件，以将此 `CustomObject` 类型的对象存储到 Memcached 中并从中检索（参见清单 6–8）。

**清单 6–8.** 修改主程序以在缓存中存储 `CustomObject`

```csharp
namespace MemcachedTest
{
    class Program
    {
        static void Main(string[] args)
        {
            AddTest();
            GetTest();
            Console.ReadLine();
        }

        private static void AddTest()
        {
            CacheItem<CustomObject> customObj =
                new CacheItem<CustomObject> {
                    Key = "Customer",
                    Value = new CustomObject {
                        CustomerID = 1, CustomerName = "John Smith", Salary = 100000
                    }
                };
            customObj.Save();
        }

        private static void GetTest()
        {
            CacheItem<CustomObject> customObj =
                new CacheItem<CustomObject> { Key = "Customer" };
            customObj.Get();
        }
    }
}
```

![Image 84](img/index-188_1.png)

运行此代码将触发如下所示的异常。这段代码有什么问题？

```
Type 'MemcachedTest.CustomObject' in Assembly 'MemcachedTest, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null' is not marked as serializable.
```

问题在于 `CustomObject` 类没有标记 `Serializable` 属性；或者，如果需要，也可以实现 `ISerializable` 并手动处理序列化。.NET 内置的二进制序列化足以解决此问题，如清单 6–9 所示；图 6–8 显示了输出结果。

**清单 6–9.** 该类已标记了 `Serializable` 属性

```csharp
using System;

namespace MemcachedTest
{
    [Serializable]
    public class CustomObject
    {
        public int CustomerID { get; set; }
        public string CustomerName { get; set; }
        public decimal Salary { get; set; }
    }
}
```

**图 6–8.** `CustomObject` 已正确序列化并存储。

![Image 85](img/index-189_1.png)

### 协议注意事项

之前我提到过，了解 Memcached 协议有助于设计有效的缓存层。在这种情况下，尽管我们的代码可以运行，但我们引入了一个潜在的细微错误，如果不查看 Memcached 实例的详细输出，这个错误不会完全显现出来。

我们的 `CacheItem` 类使用了 `MemcachedClient` 库的 `Add()` 方法，该方法看起来工作正常。只有当我们在同一对象过期之前重复对其运行 `Add()` 方法时，问题才会暴露出来；请参见图 6–9 以了解实际出现的问题。请注意，输出显示“NOT STORED”，表示缓存未发生任何更改。

**图 6–9.** add 方法不会覆盖缓存中的现有对象。

`MemcachedClient` 库定义了一个名为 `Set()` 的方法，该方法会自动覆盖项的值，无论其是否已过期；`Add()` 是一个条件方法，仅当相关对象不存在或已达到其过期点时，才会修改缓存的内容。请注意，此行为并非由库本身决定，而是由 Memcached 协议决定的；`SET` 会自动覆盖，而 `ADD` 是有条件的。

我们可以通过多种方式解决此问题，包括方法重载或替代方法（在 `CacheItem` 类中创建单独的 `Add()` 和 `Set()` 方法）。由于我们使用的是 .NET 4，因此可以利用一项新功能：可选参数。这种类型的参数允许我们指定某个值（如果需要），或者在没有提供值时使用默认值进行操作，如清单 6–10 所示。这是一种非常方便的方式，可以在不过度重复（俗称“不要重复自己”）的情况下添加条件逻辑。清单 6–10 中的代码产生的结果如图 6–10 所示。

**清单 6–10.** 在这种情况下，可选参数提供了比重载更简洁的方法

```csharp
public class CacheItem<T>
{
    public string Key { get; set; }
    public T Value { get; set; }

    public void Save(bool overwrite = false)
    {
        Memcached.ClientLibrary.MemcachedClient m = Client.InitClient();
        if (overwrite)
        {
            m.Set(Key, Value);
        }
        else
        {
            m.Add(Key, Value);
        }
    }

    public T Get()
    {
        Memcached.ClientLibrary.MemcachedClient m = Client.InitClient();
        this.Value = (T)m.Get(Key);
        return this.Value;
    }
}
```

### 使用 ILDASM 了解 .NET 特性

关于 C# 语言的新特性（例如可选参数）以及现有特性，任何时候你想了解更多关于某事物在底层是如何工作的信息，都值得打开中间语言反汇编器 (ILDASM) 并查看编译过程生成的 IL 代码。请记住，尽管 C#、VB .NET 以及所有其他 .NET 语言可能不会利用 .NET 运行时的每一个特性，但 IL 代码绝对可以；如果你想完全掌控框架，掌握 IL 的工作知识无疑是有利的。



您可以通过启动一个新的 Visual Studio 命令提示符，导航到 `.DLL` 文件所在的文件夹，然后输入 `ildasm "MemcachedLib.dll"` 来查看此类库的 IL 代码。如果打开 `Save()` 方法，您会看到方法签名是 `.method public hidebysig instance void Save([opt] bool overwrite) cil managed`，并且默认值在第 3 行通过 `.param [1] = bool(false)` 设置。

![图片 86](img/index-191_1.png)

# 第 6 章 ■ 通过 Memcached 实现分布式缓存

**图 6–10.** `set` 方法会自动替换缓存中的对象。

## Memcached 内部机制与监控

虽然在理想情况下一切都不会出错，但有时事情确实会偏离轨道，在时间紧迫的情况下，能够识别原因（或至少缩小范围）是非常有价值的。Memcached 协议定义了一个方法（恰当地命名为 `STATS`），用于检索关于实例状态的统计信息；此功能在 `MemcachedClient` 库中通过 `Stats()` 方法暴露出来。

我们将在 `MemcachedLib` 项目的 `Client` 类中进行此修改（列表 6–11）。结果如图 6–11 所示。

**列表 6–11.** 从已注册的缓存实例中检索统计信息

```
using System;
using System.Collections;
using System.Collections.Generic;
using System.Text;
using Memcached.ClientLibrary;

namespace MemcachedLib
{
    public static class Client
    {
        private static string[] _serverPool = { "127.0.0.1:11211" };
        private static MemcachedClient _memcached;
        private static SockIOPool _pool;

        public static MemcachedClient InitClient()
        {
            if (_memcached == null) _memcached = new MemcachedClient();
            if (_pool == null)
            {
                _pool = SockIOPool.GetInstance();
                _pool.SetServers(_serverPool);
                _pool.Initialize();
            }
            return _memcached;
        }

        public static string Stats()
        {
            InitClient();
            StringBuilder results = new StringBuilder();
            Hashtable table = _memcached.Stats();
            foreach (DictionaryEntry serverInstance in table)
            {
                Hashtable properties = (Hashtable)serverInstance.Value;
                foreach (DictionaryEntry property in properties)
                {
                    results.Append(
                        String.Format("{0,-25} : {1}\n", property.Key, property.Value)
                    );
                }
            }
            return results.ToString();
        }
    }
}
```

> **提示** `String.Format()` 允许您指定各种格式化选项，例如列表 6–10 中用于在附加到 `results` 变量的第一个和第二个属性之间填充空格的那个选项。它在功能上与 `object.ToString()` 的重载（例如指定货币输出的能力）类似，但功能更丰富。关于 `String.Format()` 方法的深入讨论可在 MSDN 库中找到，网址为 `http://msdn.microsoft.com/en-us/library/b1csw23d%28VS.100%29.aspx`。

![图片 87](img/index-193_1.jpg)

**图 6–11.** 现在我们可以检索关于实例的格式良好的统计信息。

此输出中提供的最关键的统计信息是 `get_hits` 和 `get_misses`。这两个值构成了缓存命中率，这是判断缓存健康状况的关键诊断指标。

理想情况下，未命中率会非常低，尽管在生产环境中它可能永远不会为零。原因是缓存项存储的典型模式是首先检查缓存中是否存在某个项。如果存在，则返回它；否则，采取必要步骤生成数据，然后将其存储在缓存中。如果您遇到 `get_misses` 字段很高（或者更糟，高于 `get_hits` 值）的情况，那么是时候退后一步，检查与缓存中项相关的业务逻辑了，因为很可能存在严重缺陷。

> **提示** 不幸的是，Win32 版本的 Memcached 并未与基于 Unix 的 Memcached 版本保持同步。Unix 端较新的版本包含更丰富的统计信息，包括一个名为 `evictions` 的属性，它允许您查看缓存的相对变动率。当 slab 空间不足时，Memcached 会驱逐项，因此了解这种情况发生的频率可能是 slab 优化的关键步骤。在生产环境中，我个人的经验（以及我从其他人那里听到的）是，Win32 端口适用于开发和测试，但一个或多个运行最新版本 Memcached 的专用 Unix 主机才是常态。

## 构建缓存友好的站点树

在第 2 章中，我们建立了用于处理单个内容片段的数据结构和代码，这样当用户访问一个页面时，会向他们提供一组桶和可嵌入控件，以形成一个完整的页面。当时我们未能解决的是创建一个适合以可导航方式描述 CMS 站点层次结构的树结构。现在我们有了一个健壮的缓存基础设施，创建树结构将填补这一空白，同时也会演示一些之前暗示过但尚未列举的 Memcached 注意事项。

### 可视化树

在 CMS 的上下文中，树可以被可视化为一个由*节点*组成的*不平衡*集合，这些节点是站点中页面的对象表示。每个节点可以有零到 *n* 个*子节点*，每个子节点又可以有零到 *n* 个自己的子节点，依此类推。同一级别的节点被称为*兄弟节点*。CMS 树被认为是不平衡的，因为不要求一个节点具有特定数量的子节点或兄弟节点；还有其他类型的树结构（例如二叉树）施加了此类限制，但不适合网站层次结构的性质。

图 6–12 展示了一个典型不平衡树的表示。

**图 6–12.** 一个不平衡的树结构

创建 `Node` 对象并用相关字段填充它，似乎是构建这棵树的第一步。

### 定义节点

列表 6–12 中的代码演示了 CMS 中 `Node` 对象的实现。有一些基本属性，如内容的 ID 和作者，一些搜索引擎优化功能，如关键字和描述（在第 9 章中更深入地介绍），以及一些树特定的设置，如 `Node` 对象的 `List` 和指示直接父 `Node` 的 `Guid`。树中的第一个 `Node`（称为*根节点*）不需要有父节点，根据定义，它没有父节点。

**列表 6–12.** 为表示 CMS 页面的节点定义结构

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Business.SiteTree
{
    [Serializable]
    public class Node
    {
        // 基本设置（ID、作者等）
        public Guid ContentID { get; set; }
        public string Title { get; set; }
        public string Author { get; set; }
        public string FriendlyUrl { get; set; }

        // SEO 特定设置
        public string Keywords { get; set; }
        public string Description { get; set; }
        public bool Visible { get; set; }
        public bool FollowLinks { get; set; }

        // 树特定设置
        public List<Node> Pages { get; set; }
        public Guid? ParentID { get; set; }

        public Node()
        {
            Pages = new List<Node>();
        }
    }
}
```

> **注意** `Node` 类已被标记为 `Serializable` 属性，正如我们讨论过的，这是对象能够存储在 Memcached 中所必需的。

### 定义树



## 排版后的内容

鉴于 `Node` 对象包含一个子 `Node` 列表，似乎我们已经拥有了足够的数据结构，`Tree` 对象显得多余。然而，CMS（在实际生产环境中实现）有一个额外的规定要求：尽管每个站点都应有一个包含大部分子页面的主页，但偶尔也需要创建一些不位于常规树结构中的一次性页面（称为*单页*）。这些页面通常是促销活动或短期内容，无需归入常规层级中定义的类别。

由于我们必须具备在常规层级之外创建页面的能力，因此需要创建一个能够以灵活方式容纳 `Node` 的 `Tree` 对象。清单 6–13 展示了基本的 `Tree` 对象。

## 第 6 章 ■ 通过 Memcached 实现分布式缓存

请注意，`Tree` 包含一个 `List<Nodes>` 对象。有了这个对象，我们可以在顶层插入任意数量的 `Node`，每个 `Node` 可以拥有零到 *n* 个子节点。这既满足了系统的业务需求，又为我们提供了一个能够封装 `Node` 并提供实用功能的对象，同时避免使 `Node` 对象本身变得臃肿。

### 清单 6–13. 定义树的结构

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.IO;
using System.Runtime.Serialization;
using System.Runtime.Serialization.Formatters.Binary;
using System.Text;

namespace Business.SiteTree
{
    [Serializable]
    public class Tree
    {
        #region 公共方法
        public List<Node> Pages { get; set; }

        /// <summary>
        /// 初始化页面节点列表
        /// </summary>
        public Tree()
        {
            Pages = new List<Node>();
        }
        #endregion
    }
}
```

> **注意** `Tree` 类也已标记了 `Serializable` 特性，以便于在 Memcached 中存储。

### 查找节点

现在 `Tree` 支持 `Node` 对象列表，我们需要一种方法来查找 `Tree` 中某个未知层级上的特定 `Node`。与系统其他部分的做法一致，我们将从预期用途出发，反向推导，以确保我们的 API 简洁且可用。清单 6–14 演示了从 `Tree` 中检索特定 `Node` 的简单方法。

### 清单 6–14. 在树中查找节点

```
// 创建一个树实例；暂时假设它已填充了节点
Tree site = new Tree();

// 创建一个表示内容的 GUID
Guid contentID = new Guid("9aafa5d0-c20f-41de-9c04-b8284c8cc4cb");

// 仅使用 GUID 获取完整的 Node 对象
Node page = site.FindPage(contentID);
```

理想情况下，我们只需要知道页面在 CMS 中唯一标识它的 GUID。基于该信息，我们无需关心如何搜索树，也无需关心需要深入多少层级才能找到目标 `Node`。这个 API 意味着我们可以“发起即忘”，让 `Tree` 后端为我们处理具体的逻辑。

清单 6–15 展示了实现此类功能的具体代码。请注意，我们将方法分为两个区域：公共方法和私有方法。面向公众的方法应尽可能简单，通过调用一个或多个私有方法来完成所需功能。

> **注意** `Tree` 类的完整实现代码大约有 270 行，包括每个方法的 XML 注释。因此，本章仅介绍最相关的方法；关于 `Node` 重新排序或任意移动等主题，本书的可下载代码将作为演示。

### 清单 6–15. 在树中查找节点的实现

```
namespace Business.SiteTree
{
    [Serializable]
    public class Tree
    {
        #region 公共方法
        public List<Node> Pages { get; set; }

        /// <summary>
        /// 初始化页面节点列表
        /// </summary>
        public Tree()
        {
            Pages = new List<Node>();
        }

        /// <summary>
        /// 根据给定的内容 ID 查找页面节点
        /// </summary>
```



## 排版后的内容

```csharp
/// <param name="contentID">内容的唯一标识符</param>
/// <returns>指定内容 ID 对应的页面节点</returns>
public Node FindPage(Guid contentID)
{
    Node page = new Node();
    Search(this.Pages, contentID, ref page);
    return page;
}
#endregion

#region 私有方法
/// <summary>
/// 递归搜索树结构以查找页面节点
/// </summary>
/// <param name="tree">页面节点列表</param>
/// <param name="contentID">要搜索的页面节点内容 ID</param>
/// <param name="page">
/// 由方法填充的页面节点引用
/// </param>
private void Search(List<Node> tree, Guid contentID, ref Node page)
{
    foreach (var p in tree)
    {
        if (p.ContentID == contentID)
        {
            page = p;
        }
        else
        {
            Search(p.Pages, contentID, ref page);
        }
    }
}
```

`Search()`方法以递归方式运行；如果在当前层级未正确匹配到特定`Node`，该方法将再次被调用，并将当前`Node`的子节点作为第一个参数传入。这允许对结构进行自上而下的搜索，直到（如果）找到匹配项。

### 插入节点

现在`Tree`提供了查找任意深度`Node`的方法，我们需要一种插入它们的方式。如果`Node`有父节点，我们需要使用`FindPages()`方法先定位父节点，然后将该`Node`作为其子节点之一插入。如果未提供父节点，我们可以假定该`Node`作为顶级单页存在。

清单 6-16 演示了我们预期的`Node`插入方式，假设已存在一个名为`ParentNode`的`Node`。将第二个参数保留为`null`表示顶级页面。

**清单 6–16.** 将一个节点作为另一个节点的子节点插入

`tree.InsertPage(NewNode, ParentNode);`

清单 6-17 包含了根据是否提供父节点来插入`Node`的实现。如果提供了父节点 ID，则使用`FindPage()`方法从`Tree`中检索该`Node`，然后将要插入的`Node`添加为其子节点之一。

**清单 6–17.** 将节点插入树中

```csharp
namespace Business.SiteTree
{
    [Serializable]
    public class Tree
    {
        #region 公共方法
        /// <summary>
        /// 在特定父节点下插入一个页面节点
        /// </summary>
        /// <param name="page">要插入的页面节点</param>
        /// <param name="parentID">
        /// 可为空的父节点 ID；没有父节点 ID 的页面为顶级页面
        /// </param>
        public void InsertPage(Node page, Guid? parentID)
        {
            if (parentID.HasValue)
            {
                Node parent = FindPage(parentID.Value);
                page.ParentID = parentID.Value;
                parent.Pages.Add(page);
            }
            else
            {
                this.Pages.Add(page);
            }
        }
        #endregion
    }
}
```

### 为 Memcached 存储序列化/反序列化树

在.NET Framework 中，以二进制形式序列化对象非常容易，只需几行代码即可实现。清单 6-18 中的代码足以处理此功能。

**清单 6–18.** 将节点插入树中

```csharp
namespace Business.SiteTree
{
    [Serializable]
    public class Tree
    {
        #region 公共方法
        /// <summary>
        /// 使用二进制序列化序列化树
        /// </summary>
        /// <returns>包含序列化信息的 MemoryStream</returns>
        public MemoryStream SerializeTree()
        {
            MemoryStream ms = new MemoryStream();
            IFormatter formatter = new BinaryFormatter();
            formatter.Serialize(ms, this);
            return ms;
        }

        /// <summary>
        /// 反序列化二进制序列化的树
        /// </summary>
        /// <param name="serializedNode">包含树的 MemoryStream 对象</param>
```



```csharp
/// <returns>反序列化后的 Tree 对象</returns>
public Tree DeserializeTree(MemoryStream serializedTree)
{
    IFormatter formatter = new BinaryFormatter();
    serializedTree.Seek(0, SeekOrigin.Begin);
    return (Tree)formatter.Deserialize(serializedTree);
}
```

即使对象数量大幅增长，该树结构依然保持高度响应。图 6–13 展示了三次不同测试的输出结果：第一次测试创建了一个 `Tree` 对象，并在随机深度插入了 200 个 `Node`；第二次测试使用了 2000 个 `Node`；第三次测试则使用了 20,000 个。即使在包含 20,000 个 `Node` 的情况下，`Tree` 的序列化时间也仅需约 0.80 秒。

![图 89](img/index-201_1.jpg)
![图 90](img/index-201_2.jpg)
![图 91](img/index-201_3.jpg)

**图 6–13.** 包含递增数量 `Node` 的 `Tree` 对象性能表现

![图 92](img/index-202_1.jpg)

## Memcached 配置注意事项

至此，我们已经开发了一个 Memcached 封装器，用于快速存储和检索缓存中的项目，同时还开发了一个支持二进制序列化的自定义树结构。

在本章前面部分，我们探讨了 Memcached 的 slab 概念，将其视为一种自定义内存分配形式。插入缓存（或在缓存中更新）的对象会自动放置在最适合其大小的 slab 容器中；如果某个 slab 因空间不足而无法容纳对象，则现有对象将被逐出。在高负载下，这会造成潜在的性能瓶颈，因为大型对象会不断进入和离开缓存。

请参考图 6–2，该图描述了 Memcached 自动配置的每个 slab。

图 6–14 显示了一个包含 2,000 个 `Node` 的序列化 `Tree` 的大小。根据图 6–2 所示的 slab 分配及其块大小，在开始耗尽空间并逐出项目之前，我们无法在缓存中容纳太多这种大小的 `Tree` 对象。

在图 6–14 的案例中，对象大小为 95,361 字节。Memcached 随后会检查 slab 以找到最合适的大小；根据图 6–2，这将是 slab 33，因为其块大小为 105,840 字节。可以将块视为对象的容器；我们 95KB 的对象适合放入一个适用于 84,673 字节到 105,840 字节之间对象的块中。Slab 33 当前可容纳 9 个这样的块。一旦 9 个块被填满，对象将开始从缓存中过期。

**图 6–14.** 一个包含 2,000 个 `Node` 的示例 `Tree`，序列化后约为 95KB。

这就是我们在本书此处创建 `Tree` 对象的原因。它是一个真实世界的对象，具有可演示的大小考量，凸显了配置 Memcached 以避免可能迅速演变为严重性能瓶颈的必要性。Memcached 支持多种有助于性能调优的配置选项，尽管需要对 Memcached 的 slab 分配结构有一定了解。例如，slab 大小由基础大小的乘数决定；默认值 1.25 会产生图 6–2 中所示的 slab 大小。图 6–15 展示了如果将 `-f` 参数（代表“因子”）设置为 6.0（而非默认的 1.25）时会发生什么。

![图 93](img/index-203_1.png)

**图 6–15.** 配置了 6.0 slab 增长因子的 Memcached

使用默认的 Memcached 配置，我们可以在相应的 slab 中容纳 9 个对象；通过重新配置为不同的增长因子，我们在相应的 slab 中拥有 60 个可用块（增加了约 6.7 倍），因此应该会经历更少的缓存抖动。

这只是一个如何根据存储的对象类型调整 Memcached 的示例；你的 slab 中的增长因子将由你存储的 `Tree` 对象大小以及你计划存储的任何其他对象的大小决定。例如，如果你不打算在单个 CMS 实例中托管超过一个站点，那么使用默认的 slab 配置可能就足够了。如果你计划托管 20 或 30 个站点，则可能需要相应地划分 slab。

Memcached 擅长处理小对象，但也能相当出色地处理像我们的 `Tree` 这样的大型对象。理解缓存如何分配空间以及如何确定对象的位置，对于识别性能问题并在可能的情况下在它们引起头痛之前消除它们至关重要。

> **提示** 我无论如何强调都不为过：尽早规划缓存但晚些实施，同时仔细评估针对注定要在缓存中生存的对象所收集的指标。识别性能瓶颈，并解决代码或配置中能够解决的问题；然后在适当的地方借助缓存。当一个分布式缓存因为对象不符合默认大小约定而不断使项目过期时，它对你作为开发者毫无用处，而被缓存隐藏的性能问题仍然是一个需要（迟早）解决的问题。

## 总结

在本章中，我们学习了 Memcached 以及它在高流量环境中向外扩展时所解决的问题。我们安装了 Win32 版本的 Memcached 服务器，并构建了自定义库来封装与其的通信。最后，我们为 CMS 创建了一个可序列化的树结构，并用它来演示为什么内部 Memcached slab 分配的配置对于分布式缓存性能的成功至关重要。接下来，我们将研究如何使用 IronPython 在 CMS 中实现自定义脚本解决方案，并将探讨该语言及其为我们开发者带来的好处。

---

# 第 7 章：通过 IronPython 实现脚本

> *“构建软件设计有两种方式。一种是让它简单到明显没有缺陷。另一种是让它复杂到没有明显的缺陷。”*
> — C. A. R. Hoare

我们已经讨论了在 CMS 中扩展应用程序功能的方法，主要是通过依赖新的托管可扩展性框架。这是一种修改系统行为和能力的极其有效的方法，但肯定不代表我们选项的极限。在本章中，我们将研究如何在 CMS 中基于 IronPython 实现脚本引擎，以及如何利用该语言并以一种非常流畅自然的方式与 CMS 交互。

## CMS 如何从脚本功能中受益？

在 CMS 中集成脚本有多种原因：更容易调试有问题的页面和内容、快速原型设计想法，以及可能允许用户在代码级别自定义其页面。让我们更详细地探讨这些可能性。

### 更轻松的调试

就使用 CMS 的开发者体验而言，我们已经通过使用托管可扩展性框架来推广插件的使用，而不是每次需要对系统进行更改时都修改核心 CMS 平台，从而获得了显著的架构灵活性。

灵活的架构很棒，但我们的实时调试能力仍然受到一定程度的阻碍，因为（目前）除了 .NET Framework 开箱即用的跟踪和调试功能之外，我们无法与页面进行交互。我们可以捕获内存转储并在 `WinDbg` 中进行分析（第 8 章将讨论此主题），但我们仍然与问题事件以及解决问题的取证分析部分有些距离。



# 通过 IronPython 进行脚本编程

将脚本功能集成到 CMS 中，实际上为我们打开了与页面实时交互的大门，这在诊断生产环境中出现的问题时是一项巨大的资产。如果我们不仅创建了编写 CMS 脚本的功能，还具备了持久化这些更改的能力，那么我们就能够在不使 CMS 下线的情况下热修补内容，这为我们提供了极大的便利。

这种实时开发并观察其对生产系统影响的能力需要谨慎考虑和负责任的开发，以确保其被恰当使用，但其好处与下一点紧密相关，即快速原型设计所带来的效率提升。

### 快速原型设计

正如我们将看到的，`IronPython` 脚本允许我们对 CMS 中的内容进行操作，并充分利用 `.NET Framework`。从开发者的角度来看，这具有一些非常强大的意义。

可以创建一个环境，使得开发者能够加载 CMS 中的一段内容，为该页面编写全新的控件和行为脚本，并将这些更改持久化到数据库中，以便每次加载该内容时使用。

在实践中，创建复杂控件的行为比这要复杂一些；说实话，最佳结果是通过将原型化的想法通过 CMS 迄今为止建立的 `MEF` 插件系统在服务器端控件中执行来实现的。这确实证明是有用的，因为开发者基本上可以从任何具有可用互联网连接和网络浏览器的机器上处理 CMS 组件。

> **注意** 我实际上在一个 CMS 的生产实例上执行过这个确切的操作。有一个插件问题只在特定条件下出现，在很晚的时候，我能够通过一个 `IronPython` 脚本消除该问题。第二天早上（休息得更好之后），问题在插件中得到了解决，系统也立即相应更新。脚本功能与 `MEF` 插件架构的结合使我能够快速响应，而无需使任何系统下线。

## IronPython 及其语法简介

出于 CMS 的目的，我们将集成 `IronPython` 作为我们选择的脚本语言。虽然是一种 `.NET` 语言，但 `IronPython` 与 `C#` 非常不同；如果你不熟悉该语言及其语法，我们将在本章后面将脚本功能添加到 CMS 核心之前，在此处介绍基础知识。如果你已经是一位精通 Python 的开发者，可以随意浏览或直接跳到“将脚本功能构建到 CMS 中”部分。

### 什么是 IronPython？

对这个问题的简短回答是：“`IronPython` 是 Python 的一个实现，旨在 `.NET` 动态语言运行时上运行。”所有传统的 Python 关键字和内置函数都存在，但额外具备原生使用 `.NET Framework` 库的能力。因此，如果你愿意，你可以编写完全不使用任何框架库的 `IronPython` 代码。如果你已经精通 Python 语言，你将只是获得 `.NET` 特性，而不是替换你已经习惯的语言语法。

`DLR` 是一组构建在公共语言运行时之上的服务；这些服务为 Python 和 Ruby 等语言提供了动态类型系统，以及托管能力。因此，用传统 `.NET` 语言（如 `C#`）编写的代码能够操作在 `IronPython` 中创建的对象，反之亦然。这是在通常分离的编程语言和开发风格之间的一座极其强大的桥梁。

> **注意** 实际的 `IronPython` 实现主要是用 `C#` 编写的；它拥有非常宽松的 Microsoft 公共许可证，你可以自由地在 Microsoft CodePlex 站点上查看 `IronPython` 的源代码。在撰写本文时，代码可以在 `http://ironpython.codeplex.com/sourcecontrol/changeset/view/64033?projectName=IronPython` 查看。

不幸的是，由于在 Visual Studio IDE 中实现完整的一流语言支持存在困难，`IronPython` 仍然没有享受到 `C#` 和 `Visual Basic .NET` 所拥有的好处和开发便利性。这绝不是避免使用它的理由；事实上，越多开发者开始接触并享受将 Python 和 `.NET Framework` 结合使用的体验，未来支持继续增长的可能性就越大。

> **提示** Jeff Hardy，`IronPython` MVP 和 `.NET` 程序员，在他的文章 `http://jdhardy.blogspot.com/2009/12/how-hard-is-it-to-add-ironpython.html` 中表达了 IDE 对 `IronPython` 支持的困难。他是 Visual Studio 2010 IronPython 扩展的作者，该扩展可在 `http://bitbucket.org/jdhardy/ironpython.visualstudio/` 获取。这些扩展为 IDE 提供了一些非常有用的功能（例如语法高亮）。

### 安装 IronPython

由于 `IronPython` 并未随 Visual Studio 2010 一起提供，我们需要从 Microsoft CodePlex 站点（`http://www.codeplex.com/IronPython`）下载它。截至撰写本文时，当前稳定版本是 2.6。

安装好 `IronPython` 后，你基本上有三个主要的应用程序开发选项：你可以直接在基于控制台的解释器中编写 `IronPython` 代码，你可以保存源代码并通过解释器执行它，或者你可以在另一个应用程序中托管 `IronPython` 代码。虽然我们在本章中没有时间涵盖与 `IronPython` 作为语言相关的所有内容，但我们可以从简要讨论开始，以解决一些关键点。

目前，我们将使用 `IronPython` 解释器直接执行代码，以便检查该语言的语法。你可以在“程序” -> “IronPython 2.6”文件夹下找到它，名称为“IronPython 控制台”（如果你的机器是 64 位的，则为“IronPython 64 位控制台”）。图 7-1 显示了解释器窗口。

![Image 94](img/index-208_1.jpg)

**图 7-1.** IronPython 解释器（此处为 64 位版本）

### IronPython 类型系统

如果你以前从未使用过动态语言，编程实践上的差异可能会令人不安，尤其是在开始时。清单 7-1 演示了 `IronPython` 类型系统的性质以及该语言如何解释变量赋值。

**清单 7-1.** IronPython 根据赋值的值确定变量类型



# 注意赋值语句 `firstNumber = 5` 左侧缺少类型信息

`secondNumber = "two"`

`thirdNumber = 42.0`

### IronPython 注释

IronPython 的单行注释以井号（`#`）开头。从技术上讲，该语言不支持多行注释，但可以使用三引号字符串来实现类似效果。

```
class Foo:
    """
    这从技术上讲是一个多行注释。
    但它并不是一种合适的注释代码块的方法。
    """
```

这并不是注释代码块的好方法；如果你输入 `Console.WriteLine("{0}", Foo.__doc__)`，我们在引号之间输入的信息将会被显示出来。这些信息被称为文档字符串，代表通过应用程序运行时维护的元数据；其用途与本书中一直使用的 C# XML 文档有些相似（尽管 XML 文档不会存储在 .NET 的最终程序集中）。

```
/// <summary>
/// 此信息的使用方式与 IronPython 文档字符串类似。
/// </summary>
public class Foo { }
```

如果在解释器中执行这些命令，然后对每个变量调用 `type()`（这是 IronPython 的内置函数），我们可以看到 IronPython 已根据推断出的赋值类型确定了每个变量的类型，如图 7-2 所示。这种编程风格是 Python（以及由此衍生的 IronPython）在众多程序员中如此受欢迎的部分原因：该语言简洁且缺乏所谓的语义杂乱。具有 C 风格语言（包括 Java 和 C#）背景的开发者会注意到，行尾分号、类和方法的花括号以及类型定义（以及其他内容）在 IronPython 代码中都明显缺失。

**图 7-2.** 演示变量类型赋值

需要注意的是，图 7-2 中显示的变量类型并非 `System` 程序集中定义的 .NET 类型；如果是的话，我们期望解释器返回的类型应分别是 `System.Int32`、`System.String` 和 `System.Double`。IronPython 在处理传统 Python 代码与 System 类型之间的类型时非常灵活；如果我们使用 CLR，可以调用 `variable.GetType()` 方法来检查每个变量的 .NET 类型信息，如清单 7-2 所示（结果如图 7-3 所示）。

在 IronPython 中，我们可以通过 `import` 关键字访问 .NET Framework 类，该关键字用于查找特定模块并在必要时初始化它。如果我们需要框架中的其他命名空间，可以导入 `clr` 模块，然后调用 `AddReference()` 方法来访问所需的命名空间（例如 `System.Net` 或 `System.IO`）。

**提示** IronPython 还允许你通过 `import` 命令处理对 .NET 命名空间的引用。例如，你可以使用 `from System import *` 引入整个 `System` 命名空间。

**清单 7–2.** 检查不同变量的类型

```
import clr
clr.AddReference("System")

firstNumber = 5
secondNumber = "two"
thirdNumber = 42.0

fNumType = firstNumber.GetType()
sNumType = secondNumber.GetType()
tNumType = thirdNumber.GetType()

