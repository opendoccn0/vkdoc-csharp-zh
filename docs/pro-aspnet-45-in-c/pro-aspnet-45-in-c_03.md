# 第一部分：入门

本书开篇将直接切入 ASP.NET，并创建一个简单的应用程序。随后，我们将解释 ASP.NET 开发所需的 C#语言特性和开发工具，并利用它们创建一个名为 SportsStore 的真实 Web 应用程序。

## 第 1 章：你的第一个 ASP.NET 应用程序

开始学习 ASP.NET 的最佳方式就是直接动手实践。在本章中，我们将向你展示如何配置 ASP.NET 开发环境并构建你的第一个 ASP.NET 应用程序。我们将构建的应用程序虽然简单，但它能让你了解如何为 ASP.NET 开发准备工作站、ASP.NET 开发工具的工作原理，以及最重要的是——你能多快上手并运行 ASP.NET。我们将在下一章提供一些关于 ASP.NET 框架的背景知识，但本书侧重于编码，因此我们将从这里开始。

### 准备工作站

进行 ASP.NET 开发只需要两样东西——一台 Windows 7 或 Windows 8 工作站，以及微软开发环境 Visual Studio。你可能已经安装了 Windows，但如果需要购买，通常也能找到相当不错的优惠。如果你是学生或教师，或者想从旧版 Windows 升级，微软都提供了折扣方案。如果你希望更广泛地使用其软件产品，微软还提供了订阅方案。如果你没有 Windows，又想在不投入资金的情况下熟悉 ASP.NET 开发，可以从`http://msdn.microsoft.com/en-us/windows/apps`获取 Windows 8 的 90 天试用版。

你需要 Visual Studio 2012 来使用 ASP.NET 4.5（本书使用的 ASP.NET 框架版本）构建应用程序。Visual Studio 2012 有多个不同版本，但我们将使用微软免费提供的版本——Visual Studio Express 2012 for Web。微软为付费版 Visual Studio 添加了一些不错的功能，但本书中你不需要用到它们。此外，本书中的所有截图均使用运行在 Windows 8 上的 Express 版截取。你可以从`www.microsoft.com/visualstudio/eng/products/visual-studio-express-products`下载 Express 版。Visual Studio 2012 Express 有多个不同版本，每个版本用于不同类型的开发——请确保你获取的是支持 ASP.NET 应用程序的 Web 版。

> **提示：** 你可以使用任何版本的 Visual Studio 2012 来运行本书中的示例。你可能会在某些对话框、菜单和工具栏配置上看到细微差异，但除此之外不会有任何问题。

### 创建新的 ASP.NET 项目

启动 Visual Studio 2012，从`文件`菜单中选择`新建项目`。你将看到`新建项目`对话框，顾名思义，它用于创建新的 Visual Studio 项目。

你会在对话框左侧面板中看到可用项目类型的列表。导航到`已安装` → `模板` → `Visual C#` → `Web`，你将看到可用的 ASP.NET 项目集，如图 1-1 所示。

![9781430242543_Fig01-01.jpg](img/9781430242543_Fig01-01.jpg)

**图 1-1.** 新建项目对话框

> **提示：** 请确保选择`Visual C#`而不是`Visual Basic`。如果你尝试在 Visual Basic 项目中遵循我们的 C#示例，将会遇到一些非常奇怪的行为和错误。



#### 选择项目模板并创建项目

从对话框中央面板中选择`ASP.NET Empty Web Application`项——不同项目类型的名称有些相似，请确保选择了正确的项。确保屏幕顶部的下拉菜单中选中了`.Net Framework 4.5`，并将`Name`字段设置为`PartyInvites`。点击`OK`按钮创建新项目。

![image](img/sq.jpg) **提示** Visual Studio 会将`Solution Name`字段设置为`PartyInvites`以匹配项目名称。Visual Studio 解决方案是一个包含一个或多个项目的容器，但在本书的所有示例中，我们的解决方案只包含一个项目，这对于 ASP.NET Framework 开发来说是典型的做法。

`ASP.NET Empty Web Application`是最简单的项目模板，它创建的项目只包含一个`Web.config`文件，该文件包含 ASP.NET 应用程序的配置信息。Visual Studio 会在解决方案资源管理器窗口中显示文件，如图 1-2 所示。解决方案资源管理器是浏览项目的主要工具。

![9781430242543_Fig01-02.jpg](img/9781430242543_Fig01-02.jpg)

**图 1-2** Visual Studio 解决方案资源管理器窗口

#### 添加新的 Web 窗体

正如你在创建 Visual Studio 项目时所看到的，ASP.NET 应用程序有不同的类型。对于本书中描述的应用程序类型，内容是通过 Web 窗体生成的。这个名称有些误导性，我们将在第 2 章中解释，但目前只需知道我们通过添加新的 Web 窗体项来向应用程序添加内容。

要向项目添加新的 Web 窗体，请在解决方案资源管理器窗口中右键单击`PartyInvites`项目条目，然后从弹出菜单中选择`Add` ![arrow](img/arrow.jpg) `Web Form`。当提示时，输入`Default`作为新项的名称，如图 1-3 所示。

![image](img/sq.jpg) **注意** 在本书中，我们逐步构建每个示例，以便你可以在自己的 Visual Studio 项目中跟随操作。如果你不想跟随操作，可以从`apress.com`下载完整的示例项目集。我们按章节组织了示例，并包含了所有需要的文件。

![9781430242543_Fig01-03.jpg](img/9781430242543_Fig01-03.jpg)

**图 1-3** 设置新 Web 窗体的名称

点击`OK`按钮关闭对话框并创建新项。你会看到 Visual Studio 在解决方案资源管理器中向项目添加了一个`Default.aspx`文件，并打开了该文件进行编辑。你可以在清单 1-1 中看到文件的初始内容。

**清单 1-1** `Default.aspx`文件的初始内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="PartyInvites.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>

</div>
    </form>
</body>
</html>
```

Web 窗体文件本质上是一个增强的 HTML 文件。带有`<%`和`%>`标签的元素表明这不是一个常规的 HTML 文件，`head`和`form`元素中的`runat`属性也是如此。我们稍后会解释所有这些含义，但现在我们只想强调我们确实在处理 HTML。在清单 1-2 中，你可以看到我们向`Default.aspx`文件添加了一些标准 HTML 元素。

**清单 1-2** 向`Default.aspx`文件添加标准 HTML 元素

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="PartyInvites.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <h1>Hello</h1>
        <p>This is a new web form</p>
    </div>
    </form>
</body>
</html>
```

我们添加了一个`h1`元素和一个`p`元素，其中包含一些简单的文本。这些元素中没有任何特定于 ASP.NET 的内容——它们是标准的 HTML。

#### 测试示例应用程序

Visual Studio 工具栏包含一个下拉列表，其中列出了你工作站上安装的浏览器名称（点击名称右侧的小向下箭头可显示列表）。

你可以在图 1-4 中看到我们的列表，其中显示我们安装了多个浏览器。至少，你会看到`Internet Explorer`和`Page Inspector`（一个帮助你调试 HTML 的工具，我们将在第 5 章中演示）的条目。

![9781430242543_Fig01-04.jpg](img/9781430242543_Fig01-04.jpg)

**图 1-4** 在 Visual Studio 中选择浏览器

本书将使用 Internet Explorer，因为它始终在 Windows 工作站上可用。有时我们会使用或引用其他浏览器来演示特定功能，但发生这种情况时我们总会明确说明（如果你不想安装其他浏览器，我们会通过截图展示效果）。

### 使用多个浏览器进行测试

尽管本书使用 Internet Explorer，但我们建议你尽可能使用多种浏览器测试 ASP.NET 应用程序，即使你不想将它们安装在开发工作站上。在 HTML 版本 4 和 CSS 版本 2 标准方面，浏览器已经达到了大致的对等水平，但我们正在向 HTML5 和 CSS3 过渡。这意味着 Web 应用程序有一些有用且令人兴奋的功能可用，但你必须彻底测试它们，以确保它们在各个浏览器中处理一致。

确保选中了`Internet Explorer`，然后点击按钮或从 Visual Studio 的`Debug`菜单中选择`Start Debugging`。Visual Studio 将编译你的项目并打开一个新的浏览器窗口来显示 Web 窗体，如图 1-5 所示。目前 Web 窗体中没有太多内容，但至少我们知道一切都在按预期工作。

![9781430242543_Fig01-05.jpg](img/9781430242543_Fig01-05.jpg)

**图 1-5** 在浏览器中显示 Web 窗体

以下是 Internet Explorer 用于我们示例的 URL：`http://localhost:60015/Default.aspx`

当你启动应用程序时，你会看到类似的 URL，但不会完全相同。你会看到`http://`部分（指定使用 HTTP 协议）和`localhost`部分，这是一个指代工作站的特殊名称。URL 的端口部分（在我们的例子中是`60015`）是随机分配的，你会看到不同的数字。URL 的最后一部分`Default.aspx`指定我们想要`Default.aspx`文件的内容，也就是你在浏览器窗口中看到的内容。

那么这个 URL 与什么相关呢？Visual Studio 2012 包含 IIS Express，这是一个精简版的 Microsoft 应用程序服务器开发版本，用于运行 ASP.NET 应用程序。IIS Express 会自动安装，当它运行时，你会在通知窗口中看到一个图标。如果你右键单击此图标，可以看到正在运行的 ASP.NET 应用程序列表，并打开浏览器窗口查看它们，如图 1-6 所示。

![9781430242543_Fig01-06.jpg](img/9781430242543_Fig01-06.jpg)

**图 1-6** 与 IIS Express 交互



当您使用 Visual Studio 运行应用程序时，IIS Express 会启动并开始监听请求（对我们来说是端口 60015，对您来说很可能是不同的端口）。IIS Express 启动后，Visual Studio 会创建一个新的 Internet Explorer 窗口，并使用它导航到 URL，该 URL 从 IIS Express 加载我们的 `Default.aspx` 文件。

您可以通过在浏览器窗口中右键单击并选择 `View Source` 来查看 IIS Express 和 ASP.NET 框架（已集成到 IIS 中）发送到浏览器的 HTML。我们在清单 1-3 中展示了该 HTML，您会注意到它与 `Default.aspx` 文件的内容不同。

**清单 1-3**。IIS Express 响应 `Default.aspx` 请求而发送到浏览器的 HTML

```
<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head><title>

</title></head>
<body>
    <form method="post" action="Default.aspx" id="form1">
    <div class="aspNetHidden">
        <input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE"
            value="Agt1lWw0aAOOuIlRgFGlnqPKiiOlhPrUBEtN9rfe9Ub4PEAl1oPkeWAELlA9OU4YIwJKj
                rm1ZukKx41t0WQxDSMlETbUqfEgVelN4WkWp1M=" />
    </div>
    <div>
        <h1>Hello</h1>
        <p>This is a new web form</p>
    </div>
    </form>
</body>
</html>
```

发送到浏览器的 HTML 是 ASP.NET 框架处理我们的 `Default.aspx` 文件的结果。`<%` 和 `%>` 标签已被移除，并添加了一个隐藏的 `input` 元素，但由于我们的 `Default.aspx` 文件目前没有执行任何有趣的操作，文件内容基本未经修改地传递给了浏览器。

看起来可能不像，但您已经创建了一个非常简单的 ASP.NET Web 应用程序。此时需要记住的关键点如下：

1.  用户请求针对我们添加到项目中的 Web Form 文件的 URL。
2.  请求由 IIS Express 接收，它会定位请求的文件。
3.  IIS Express 处理 Web Form 文件以生成标准 HTML 页面。
4.  HTML 返回给浏览器，并在浏览器中显示给用户。

这是任何 ASP.NET 应用程序的本质。我们的目标是利用 ASP.NET 框架处理 Web Form 文件的方式，来创建更复杂的 HTML 和用户交互序列。在接下来的章节中，我们将以此为基础进行构建。

### 创建简单应用程序

在本章的剩余部分，我们将探索一些用于创建简单数据输入应用程序的基本 ASP.NET 功能。在本节中，我们将加快节奏——我们的目标是演示 ASP.NET 的实际运行，因此我们将跳过关于事物如何在幕后工作的详细解释。我们将在后续章节中深入探讨这些主题。

#### 场景设定

我们假设一位朋友决定举办一个新年晚会，并且她要求我们创建一个网站，以便她的受邀者可以电子方式回复。她要求具备以下关键功能：

*   一个显示晚会信息和 RSVP 表单的页面
*   RSVP 表单的验证，该验证将显示一个确认页面
*   一个列出受邀者回复的页面

在接下来的章节中，我们将基于本章开头创建的 `PartyInvites` ASP.NET 项目进行构建，并添加这些功能。

### 创建数据模型和存储库

几乎所有 Web 应用程序都依赖于某种数据模型，无论用于创建它们的技术是什么。我们正在构建一个简单的应用程序，因此我们只需要一个简单的数据模型。在解决方案资源管理器中右键单击 `PartyInvites` 项，然后从弹出菜单中选择 `Add` ![arrow](img/arrow.jpg) `Class`。

![image](img/sq.jpg) **提示** 如果 `Class` 菜单项缺失或禁用，那么您可能让 Visual Studio 调试器保持运行状态。Visual Studio 会在应用程序运行时限制您对项目所做的更改。从 `Debug` 菜单中选择 `Stop Debugging`，然后重试。

Visual Studio 将显示 `Add New Item` 对话框，其中包含您可以添加到 ASP.NET 项目的所有项的模板。`Class` 模板应该已经被选中，因此将名称设置为 `GuestResponse.cs` 并单击 `Add` 按钮。Visual Studio 将创建一个新的 C# 类文件并打开它进行编辑。设置文件内容，使其与清单 1-4 匹配。

![image](img/sq.jpg) **提示** 我们在 `GuestResponse` 类中使用了一种称为*自动实现的属性*的 C# 语言特性，如果您一直在使用较旧版本的 .NET Framework，您可能不熟悉它。我们在第 3 章中解释了我们使用的 C# 语言特性。

**清单 1-4**。`GuestResponse` 类

```
namespace PartyInvites {
    public class GuestResponse {
        public string Name { get; set; }
        public string Email { get; set; }
        public string Phone { get; set; }
        public bool? WillAttend { get; set; }
    }
}
```

![image](img/sq.jpg) **提示** 请注意，我们将 `WillAttend` 属性定义为了可空 `bool`。这意味着该属性可以是 `true`、`false` 或 `null`。我们将在本章后面的“执行验证”部分解释为什么选择此数据类型。

我们将使用 `GuestResponse` 类的实例来表示来自我们派对客人的回复。我们需要一个存储库来存储我们创建的 `GuestResponse` 对象。在实际应用程序中，这通常是一个数据库。我们将在第 6 章中展示如何设置和使用数据库，届时我们将创建一个更真实的 ASP.NET 应用程序。在本章中，我们只想要快速简单的东西，因此我们将把对象存储在内存中。这样做的好处是易于实现，但这意味着每次应用程序停止或重新启动时，我们的数据都会丢失。对于真正的 Web 应用程序来说，这将是一个奇怪的选择，但对于本章的目的来说，这已经足够了。为了定义存储库，向项目添加一个名为 `ResponseRepository.cs` 的新类文件，并确保文件内容与清单 1-5 中所示的内容匹配。

**清单 1-5**。`ResponseRepository` 类

```
using System.Collections.Generic;

namespace PartyInvites {
    public class ResponseRepository {
        private static ResponseRepository repository = new ResponseRepository();
        private List<GuestResponse> responses = new List<GuestResponse>();

public static ResponseRepository GetRepository() {
            return repository;
        }

public IEnumerable<GuestResponse> GetAllResponses() {
            return responses;
        }

public void AddResponse(GuestResponse response) {
            responses.Add(response);
        }
    }
}
```

存储库通常具有用于创建、读取、更新和删除数据对象的方法（统称为 CRUD 方法），但在此应用程序中，我们只需要能够读取所有数据对象并添加新对象。我们将在第 6 章中展示一个更典型的存储库。

#### 创建表单并设置样式

我们的下一步是创建包含晚会信息和允许客人回复的 HTML 表单的页面。我们将使用本章前面创建的 `Default.aspx` 文件。您可以在清单 1-6 中看到我们所做的更改。

**清单 1-6**。创建表单



```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="PartyInvites.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="rsvpform" runat="server">
        <div>
            <h1>在 Jacqui 家跨年！</h1>
            <p>我们将举办一场激动人心的派对，诚邀您的光临！</p>
        </div>
        <div><label>您的姓名：</label><input type="text" id="name" /></div>
        <div><label>您的邮箱：</label><input type="text" id="email" /></div>
        <div><label>您的电话：</label><input type="text" id="phone" /></div>
        <div>
            <label>您会出席吗？</label>
            <select id="willattend">
                <option value="">请选择</option>
                <option value="true">是</option>
                <option value="false">否</option>
            </select>
        </div>
        <div>
            <button type="submit">提交 RSVP</button>
        </div>
    </form>
</body>
</html>
```

我们修改了`form`元素的`id`属性值，并添加了一些标准 HTML 元素来显示派对信息并收集用户的 RSVP 详情。启动应用程序（从`Debug`菜单中选择`Start Debugging`，或点击工具栏上的`Internet Explorer`按钮），即可看到这些更改的效果。如图 1-7 所示，我们有了一个表单，但它的外观并不美观。

![9781430242543_Fig01-07.jpg](img/9781430242543_Fig01-07.jpg)

图 1-7 在 Default.aspx 文件中向 form 元素添加内容的效果

我们为 Web 表单中的元素设置样式的方式与普通 HTML 页面相同——即使用层叠样式表（CSS）。要为应用程序添加一些基本样式，请在解决方案资源管理器中右键单击`PartyInvites`项，然后从弹出菜单中选择`添加` ![arrow](img/arrow.jpg) `样式表`。将名称设置为`PartyStyles`，然后点击`确定`按钮。Visual Studio 会向项目中添加一个新的`PartyStyles.css`文件。将该新文件的内容设置为与清单 1-7 中所示的 CSS 一致。虽然这些是非常基础的 CSS 样式，但它们会改善我们表单字段的外观。

**清单 1-7** PartyStyles.css 文件中定义的 CSS 样式

```
#rsvpform label { width: 120px; display: inline-block;}
#rsvpform input { margin: 2px; margin-left: 4px; width: 150px;}
#rsvpform select { margin: 2px 0; width: 154px;}
button[type=submit] { margin-top: 5px;}
```

我们使用`link`元素将 CSS 样式表与 Web 表单关联起来。在清单 1-8 中，您可以看到我们如何将这样一个元素添加到`Default.aspx`文件的`head`部分。

![image](img/sq.jpg) **提示** 如果您不熟悉支撑 Web 内容的标准和技术（如 HTML、CSS 和基本 JavaScript），我们建议您查阅 Adam 的著作《HTML5 权威指南》，该书同样由 Apress 出版，是一本全面的参考书。

**清单 1-8** 在 Default.aspx 文件的 head 部分添加 link 元素

```
. . . 
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="PartyStyles.css" />
</head>
. . . 
```

再次注意，我们使用的是标准 HTML 元素来链接包含标准 CSS 样式的文件。（我们不想过分强调这一点，但使用 ASP.NET 的一个好处是它建立在您已有的 Web 标准知识之上。）启动应用程序即可看到 CSS 的效果，如图 1-8 所示。

![9781430242543_Fig01-08.jpg](img/9781430242543_Fig01-08.jpg)

图 1-8 在 Default.aspx 中添加 CSS 样式表 link 元素的效果

### 处理表单

我们有一个可以向受邀参加派对的人展示的 HTML 表单，但当他们点击`提交 RSVP`按钮时，页面会反复显示相同的内容。为了解决这个问题，我们需要实现处理表单数据（当数据被提交到服务器时）的代码。

在`Default.aspx`文件的顶部，有以下元素：

```
. . . 
<%@ Page Language="C#" AutoEventWireup="true"CodeBehind="Default.aspx.cs"
    Inherits="PartyInvites.Default" %>
. . . 
```

这被称为*页面指令*，该元素定义的属性向 ASP.NET 提供了关于 Web 表单文件的详细信息。我们将在第 12 章中详细讨论该指令，但现在我们关注的是`CodeBehind`属性。该属性告诉 ASP.NET 哪个 C#类文件包含与 Web 表单关联的代码。在本例中，它是`Default.aspx.cs`文件，即`Default.aspx`的代码隐藏文件。

Visual Studio 将相关文件分组为解决方案资源管理器中的单个项目，以便于大型项目的导航。如果您点击`Default.aspx`条目左侧的箭头，可以看到 Visual Studio 隐藏的文件，如图 1-9 所示，其中之一就是`CodeBehind`属性引用的`Default.aspx.cs`文件。

![9781430242543_Fig01-09.jpg](img/9781430242543_Fig01-09.jpg)

图 1-9 在 Visual Studio 解决方案资源管理器中展开 Default.aspx 文件

双击`Default.aspx.cs`文件在编辑器中打开，您将看到清单 1-9 中所示的代码。

**清单 1-9** Default.aspx.cs 代码隐藏文件的初始内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace PartyInvites {
    public partial class Default : System.Web.UI.Page {

protected void Page_Load(object sender, EventArgs e) {
        }
    }
}
```

我们代码隐藏类的基类是`System.Web.UI.Page`，它包含许多用于响应 Web 请求的有用方法和属性。我们将在本书的第 2 部分中详细描述`Page`类。在本章中，我们关注的是代码隐藏类中的`Page_Load`方法，当有对`Default.aspx`的请求时，ASP.NET 框架会调用该方法，这为我们提供了响应这些请求的机会。

在我们的示例中，`Page_Load`方法将在页面首次加载时被调用一次，并在用户提交表单时再次被调用。（我们将在第 2 部分中解释为什么会这样。）在清单 1-10 中，您可以看到我们添加到`Page_Load`方法中以响应请求的代码。

**清单 1-10** 向 Page_Load 方法添加代码

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Web.ModelBinding;

namespace PartyInvites {
    public partial class Default : System.Web.UI.Page {
```



`protected void Page_Load(object sender, EventArgs e) {
    if (IsPostBack) {
        GuestResponse rsvp = new GuestResponse();
        if (TryUpdateModel(rsvp,
                new FormValueProvider(ModelBindingExecutionContext))) {
            ResponseRepository.GetRepository().AddResponse(rsvp);
            if (rsvp.WillAttend.HasValue && rsvp.WillAttend.Value) {
                Response.Redirect("seeyouthere.html");
            } else {
                Response.Redirect("sorryyoucantcome.html");
            }
        }
    }
}`

我们通过检查 `IsPostBack` 属性来判断当前处理的请求是否为表单回发到服务器。如果是，则创建一个新的 `GuestResponse` 数据模型对象实例，并将其传递给从基类 `Page` 继承的 `TryUpdateModel` 方法。

`TryUpdateModel` 方法执行一个称为*模型绑定*的过程，该过程利用浏览器请求中的数据值来填充数据模型对象的属性。`TryUpdateModel` 方法的另一个参数是 ASP.NET 用于获取所需值的对象——我们使用了 `System.Web.ModelBinding.FormValueProvider` 类，该类提供来自表单数据的值。我们在第 3 部分中更深入地描述了模型绑定，但调用 `TryUpdateModel` 方法的结果是，`GuestResponse` 对象的属性会被更新，以反映用户在表单中提交的数据值。然后，我们将 `GuestResponse` 对象存储到存储库中。

当用户提交表单时，我们希望给用户一些反馈，为此我们使用了 `Response.Redirect` 方法，该方法会重定向用户的浏览器。如果 `WillAttend` 属性为 `true`，则表示用户会来参加聚会，我们将他或她重定向到 `seeyouthere.html` 文件。否则，我们将用户重定向到 `sorryyoucantcome.html` 文件。

### 创建 HTML 响应文件

并非 ASP.NET 应用程序中的所有页面都必须从 Web Form 文件生成。我们也可以包含常规的静态 HTML 文件。要创建第一个响应文件，请在解决方案资源管理器中右键单击 `PartyInvites` 项，然后从弹出菜单中选择 `添加` ![arrow](img/arrow.jpg) `新建项`。从“添加新项”对话框中选择 `HTML 页` 模板，并将名称设置为 `seeyouthere.html`。最后，单击 `添加` 按钮创建 HTML 文件。确保文件内容与清单 1-11 中的内容一致。

**清单 1-11**. `seeyouthere.html` 文件的内容

```
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head>
    <title>到时见！</title>
</head>
<body>
    <h1>到时见！</h1>
    <p>晚上 9 点左右来。奇装异服随意。</p>
</body>
</html>
```

重复此过程以创建 `sorryyoucantcome.html` 文件，并将其内容设置为与清单 1-12 中的内容一致。

**清单 1-12**. `sorryyoucantcome.html` 文件的内容

```
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head>
    <title></title>
</head>
<body>
    <h1>很遗憾你不能来！</h1>
    <p>没有你，聚会会不一样。也许明年吧。</p>
</body>
</html>
```

### 将 HTML 元素纳入作用域

我们的应用程序基本结构已基本就绪，但还不太完善。我们需要告诉 Visual Studio 在启动应用程序时应加载哪个文件。之前这并不重要，因为只有 `Default.aspx` 文件，而 Visual Studio 足够智能，能判断出这是我们想要的文件。但现在我们还有几个 HTML 文件，需要给 Visual Studio 一些帮助。在解决方案资源管理器中右键单击 `Default.aspx` 条目，然后从弹出菜单中选择 `设为起始页`。

现在，您可以通过从 `调试` 菜单中选择 `开始调试`，或单击 `Internet Explorer` 工具栏按钮来启动应用程序。填写表单，并确保从 `select` 元素中选择了 `是` 选项。提交表单后，您将看到本应仅在您选择 `否` 选项时才显示的响应，如图 1-10 所示。显然，有些地方不对劲。

![9781430242543_Fig01-10.jpg](img/9781430242543_Fig01-10.jpg)

图 1-10. 应用程序始终返回否定反馈

出现此问题的原因是，ASP.NET 在处理 Web Form 文件时，只会查找具有 `runat` 属性且其值为 `server` 的元素。所有其他元素都会被忽略，由于 `Default.aspx` 文件中的 `input` 和 `select` 元素没有此属性/值组合，模型绑定过程无法找到 HTML 表单中提交的值。在清单 1-13 中，您可以看到我们是如何纠正这个问题的。

**清单 1-13**. 为 `input` 和 `select` 元素添加 `runat` 属性

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="PartyInvites.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="PartyStyles.css" />
</head>
<body>
    <form id="rsvpform" runat="server">
        <div>
            <h1>Jacqui 家的跨年夜！</h1>
            <p>我们将举办一场激动人心的派对。你被邀请了！</p>
        </div>
        <div><label>你的名字：</label><input type="text" id="name"runat="server"/></div>
        <div>
            <label>你的邮箱：</label><input type="text" id="email"runat="server"/>
        </div>
        <div>
            <label>你的电话：</label><input type="text" id="phone"runat="server"/>
        </div>
        <div>
            <label>你会来吗？</label>
            <select id="willattend"runat="server">
                <option value="">选择一个选项</option>
                <option value="true">是</option>
                <option value="false">否</option>
            </select>
        </div>
        <div>
            <button type="submit">提交 RSVP</button>
        </div>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **提示** `runat` 属性除了 `server` 之外没有其他值。如果你省略了 `runat` 属性或使用了 `server` 以外的值，你的 HTML 元素将对 ASP.NET 完全不可见。如果你的 Web Form 行为不符合预期，首先应该检查的就是是否缺少 `runat` 属性。

启动应用程序并再次填写表单。这次提交表单时，您将看到正确的响应，如图 1-11 所示。

![9781430242543_Fig01-11.jpg](img/9781430242543_Fig01-11.jpg)

图 1-11. 为 `input` 和 `select` 元素添加 `runat` 属性的效果

### 创建摘要视图

我们的应用程序基本构建块已就位，受邀者可以回复 RSVP。在本节中，我们将添加对显示已收到回复摘要的支持，以便我们的朋友可以看到谁要来，并据此制定计划。


好的，作为一名高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


在解决方案资源管理器中，右键单击`PartyInvites`项，然后从弹出菜单中选择`Add` ![arrow](img/arrow.jpg) `Web Form`。将名称设置为`Summary`，然后单击`OK`按钮创建一个名为`Summary.aspx`的新文件。确保此新文件的内容与清单 1-14 中所示的内容一致。

**清单 1-14**. `Summary.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Summary.aspx.cs"
    Inherits="PartyInvites.Summary" %>
<%@ Import Namespace="PartyInvites" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="PartyStyles.css" />
</head>
<body>
    <h2>RSVP Summary</h2>

<h3>People Who Will Attend</h3>
    <table>
        <thead>
            <tr><th>Name</th><th>Email</th><th>Phone</th></tr>
        </thead>
        <tbody>
            <% var yesData = ResponseRepository.GetRepository().GetAllResponses()
                    .Where(r => r.WillAttend.HasValue && r.WillAttend.Value);
                foreach (var rsvp in yesData) {
                    string htmlString =
                        String.Format("<tr><td>{0}</td><td>{1}</td><td>{2}</td>",
                            rsvp.Name, rsvp.Email, rsvp.Phone);
                    Response.Write(htmlString);
                } %>
        </tbody>
    </table>
</body>
</html>
```

这是你的第一个 ASP.NET 应用程序，因此我们想在本章中演示尽可能多的技术。这就是`Summary.aspx`文件的内容看起来与`Default.aspx`文件截然不同的原因。

我们稍后会详细介绍文件的不同部分，但首先要注意的是`Summary.aspx`文件中没有`form`元素。Web Form 这个名称有些误导性，尽管表单在大多数 Web 应用程序中很有用，但 Web Form 文件实际上只是一个由 ASP.NET 处理的增强型 HTML 文件。对于`Default.aspx`文件，增强功能以代码隐藏文件的形式出现，因此我们可以用它来处理表单提交。对于`Summary.aspx`文件，我们更进一步，使用了`<%`和`%>`标签来为浏览器请求文件时生成的 HTML 添加动态内容。

`<%`和`%>`标签的官方术语是*服务端脚本分隔符*，尽管它们更常被称为*代码块*。有不同类型的代码块可用，我们在清单 1-14 中添加了两种不同的类型。这是第一种：

```
. . . 
<%@ Import Namespace="PartyInvites" %>
. . . 
```

一个开头标签为`<%@`的代码块是一个*指令*。指令允许你执行影响整个 Web Form 的操作。在这种情况下，我们创建了一个`Import`指令，它将项目中的一个命名空间引入作用域，这样我们就可以在不限定类名的情况下引用类。

为什么我们要关心命名空间？因为列表中的另一个代码块是一个 C# 代码块，它将在页面被请求时执行，能够在不使用命名空间的情况下引用类可以使代码更简单。代码块的开头标签只是`<%`，没有任何额外的字符。（所有类型代码块的结束标签始终是`%>`）。

在我们的代码块中，我们使用了常规的 C# 语句来生成一组 HTML 元素，这些元素是`table`元素中的行，列出了已接受邀请的人。我们调用`ResponseRepository.GetRepository().GetAllResponses()`方法来获取存储库中的所有数据对象，并使用 LINQ 的`Where`方法来选择肯定回复。然后我们使用`foreach`循环为每个数据对象生成 HTML 字符串：

```
. . . 
string htmlString = String.Format("<tr><td>{0}</td><td>{1}</td><td>{2}</td>",
    rsvp.Name, rsvp.Email, rsvp.Phone);
Response.Write(htmlString);
. . . 
```

`String.Format`允许我们组合包含每个要显示的`GuestResponse`对象属性值的 HTML 字符串，然后我们使用`Response.Write`方法将 HTML 添加到发送到浏览器的输出中。

**格式化动态 HTML**

你会注意到，我们在`Summary.aspx`文件中包含了一个`link`元素，它导入了`PartyStyles.css`文件及其包含的样式。我们这样做是为了演示，我们可以像处理页面中的静态 HTML 一样，为从代码块生成的元素设置样式。在清单 1-15 中，你可以看到我们添加到`PartyStyles.css`文件中供`Summary.aspx`使用的样式。

**清单 1-15**. 向`PartyStyles.css`文件添加样式

```
#rsvpform label { width: 120px; display: inline-block;}
#rsvpform input { margin: 2px; margin-left: 4px; width: 150px;}
#rsvpform select { margin: 2px 0; width: 154px;}
button[type=submit] { margin-top: 5px;}

table, td, th {
    border: thin solid black; border-collapse: collapse; padding: 5px;
    background-color: lemonchiffon; text-align: left; margin: 10px 0;
}
```

**测试动态代码**

要测试`Summary.aspx`文件，请启动应用程序并使用`Default.aspx`页面将数据添加到存储库——请记住，在此示例中我们不会持久存储数据，因此每次启动应用程序时都需要重新输入数据。在提交表单几次后，导航到`/Summary.aspx` URL，你将看到如图 1-12 所示的输出。

![9781430242543_Fig01-12.jpg](img/9781430242543_Fig01-12.jpg)

**图 1-12**. 显示肯定回复的摘要

**调用代码隐藏方法**

尽管你可以在 Web Form 文件中包含 C# 代码块，但通常这样做没有意义，因为它很快就会变得难以阅读和维护。一种更简洁、更常见的方法是在代码隐藏文件中定义方法，然后使用代码块调用该方法并将结果插入到发送到浏览器的 HTML 中。在清单 1-16 中，你可以看到我们如何在`Summary.aspx.cs`代码隐藏文件中定义了一个名为`GetNoShowHtml`的新方法。此方法生成与上一节中生成的相同类型的表格行。

**清单 1-16**. `Summary.aspx.cs`代码隐藏文件中的`GetNoShowHtml`方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;

namespace PartyInvites {
    public partial class Summary : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetNoShowHtml() {
            StringBuilder html = new StringBuilder();
            var noData = ResponseRepository.GetRepository()
                .GetAllResponses().Where(r => r.WillAttend.HasValue
                    && !r.WillAttend.Value);
            foreach (var rsvp in noData) {
                html.Append(String.Format("<tr><td>{0}</td><td>{1}</td><td>{2}</td>",
                    rsvp.Name, rsvp.Email, rsvp.Phone));
            }
            return html.ToString();
        }
    }
}
```

然后，我们可以从`Summary.aspx`文件中的代码块调用此方法，如清单 1-17 所示。

**清单 1-17**. 从`Summary.aspx`文件调用代码隐藏方法

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Summary.aspx.cs"
    Inherits="PartyInvites.Summary" %>
<%@ Import Namespace="PartyInvites" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="PartyStyles.css" />
</head>
<body>
    <h2>RSVP Summary</h2>



#### 与会人员

| 姓名 | 邮箱 | 电话 |
| --- | --- | --- |
| `<% var yesData = ResponseRepository.GetRepository().GetAllResponses().Where(r => r.WillAttend.Value); foreach (var rsvp in yesData) { string htmlString = String.Format("<tr><td>{0}</td><td>{1}</td><td>{2}</td>", rsvp.Name, rsvp.Email, rsvp.Phone); Response.Write(htmlString); } %>` |

#### 未与会人员

| 姓名 | 邮箱 | 电话 |
| --- | --- | --- |
| `<%= GetNoShowHtml() %>` |

在此列表中，我们使用了代码块，其开始标记为 `<%=`。这告诉 ASP.NET 将方法的结果插入到发送给浏览器的输出中，与直接在页面中包含代码相比，这种方法更简洁、可读性更强。生成的 HTML 与前一个代码块相同，区别在于我们为拒绝派对邀请的人员生成了表格行，如图 1-13 所示。

![9781430242543_Fig01-13.jpg](img/9781430242543_Fig01-13.jpg)

图 1-13. 使用代码块将方法调用的结果插入响应

### 执行验证

我们的应用程序已基本完成，但仍有一个问题需要解决：用户可以在 `Default.aspx` 表单中提交任意数据，甚至可以不输入任何数据就提交表单。我们需要确保获取所有表单字段的值，以便获得有效数据，并了解谁将参加派对、谁不会参加。

ASP.NET 提供了多种不同的验证技术，但我们最喜欢的方法是将属性应用于数据模型类，从而指定验证要求。我们将在第 8 章中重新讨论验证，并在第 3 部分中深入探讨该主题，但您可以在清单 1-18 中看到我们如何将基本验证应用于 `GuestResponse` 类。

**清单 1-18.** 将验证属性应用于 `GuestResponse` 类

```
using System.ComponentModel.DataAnnotations;

namespace PartyInvites {
    public class GuestResponse {

        [Required]
        public string Name { get; set; }
        [Required]
        public string Email { get; set; }
        [Required]
        public string Phone { get; set; }
        [Required]
        public bool? WillAttend { get; set; }
    }
}
```

`Required` 属性位于 `System.ComponentModel.DataAnnotations` 命名空间中，它告诉 ASP.NET 我们需要为其所应用的属性提供一个值。由于我们将该属性应用于 `GuestResponse` 类中的所有属性，因此我们已告知 ASP.NET 我们需要为所有数据模型类属性提供值。这是一种非常基本的验证形式，因为我们不检查该值是否有用——只检查用户是否提供了该值——但对于我们的示例来说已经足够了。

> **提示：** `Required` 只是可用的验证属性之一。我们在本书的第 3 部分中描述了其他属性。

当用户在 `Default.aspx` 文件中提交表单时，ASP.NET 框架将调用 `Default.aspx.cs` 代码隐藏文件中的 `Page_Load` 方法。在本章前面，我们展示了如何调用 `TryUpdateModel` 方法来执行模型绑定。现在我们已经添加了 `Required` 属性，此方法将检查以确保我们已收到所有属性的值。

我们需要对 `Default.aspx` 文件进行补充，以便在用户提交的表单数据验证出现问题时向用户显示消息。在清单 1-19 中，您可以看到所需的补充内容。

**清单 1-19.** 在 `Default.aspx` 文件中向用户显示验证错误

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="PartyInvites.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="PartyStyles.css" />
</head>
<body>
    <form id="rsvpform" runat="server">
        <div>
            <h1>Jacqui 家的跨年夜派对！</h1>
            <p>我们将举办一场激动人心的派对。您已被邀请！</p>
        </div>
        <asp:ValidationSummary ID="validationSummary" runat="server"
            ShowModelStateErrors="true" />
        <div><label>您的姓名：</label><input type="text" id="name" runat="server"/></div>
        <div><label>您的邮箱：</label>
            <input type="text" id="email" runat="server" /></div>
        <div><label>您的电话：</label>
            <input type="text" id="phone" runat="server" /></div>
        <div>
            <label>您会参加吗？</label>
            <select id="willattend" runat="server">
                <option value="">选择一个选项</option>
                <option value="true">是</option>
                <option value="false">否</option>
            </select>
        </div>
        <div>
            <button type="submit">提交 RSVP</button>
        </div>
    </form>
</body>
</html>
```

我们添加了一个 ASP.NET *Web Forms 控件*。控件会在页面中生成 HTML——有不同类型的控件可用，它们是封装功能以便在整个应用程序中重复使用的便捷方式。您可以创建自己的控件，也可以使用 Microsoft 提供的控件。我们将在本书的第 3 部分中向您介绍有关控件的所有必要知识，但我们添加了 `ValidationSummary` 控件，该控件由 Microsoft 提供，用于显示验证错误。

此控件会生成一段 HTML，列出在表单数据中发现的验证问题。您可以通过启动应用程序并在不输入任何数据的情况下单击 `Submit RSVP` 按钮来查看其工作方式，结果如图 1-14 所示。

![9781430242543_Fig01-14.jpg](img/9781430242543_Fig01-14.jpg)

图 1-14. 显示验证错误消息

我们可以定义一个 CSS 样式来突出显示错误，但我们将在第 3 部分深入探讨验证时再讨论这一点。目前，我们想关注最后一条验证错误消息——即告知用户 `WillAttend` 字段为必填项的消息。

当我们在 `GuestResponse` 类中定义 `WillAttend` 属性时，我们使用了可为空的 `bool` 类型，该类型可以具有 `true` 和 `false` 值，但也可以是 `null`。我们利用此功能来确定用户何时为 `WillAttend` 选择元素选择了值：

```
. . . 
<select id="willattend" runat="server">
    <option value="">选择一个选项</option>
    <option value="true">是</option>
    <option value="false">否</option>
</select>
. . . 
```

模型绑定过程与 `Required` 验证属性之间存在一种我们可以利用的有用交互。模型绑定过程会将第一个 `option` 元素的空字符串值转换为 `null`，但如果 `Required` 属性未获得 `true` 或 `false` 值，则会生成验证错误。这种不匹配使我们能够在用户未在下拉列表中选择 `是` 或 `否` 值时自动生成错误。



这种方法唯一的问题是验证消息对用户毫无意义，用户不会意识到标签为 `Will you attend?` 的 `select` 元素对应一个名为 `WillAttend` 的数据模型属性。为了解决这个问题，我们需要为 `Required` 特性提供一条不同的显示消息，如清单 1-20 所示。

**清单 1-20**。在 `GuestResponse` 类中提供自定义验证消息

```
using System.ComponentModel.DataAnnotations;

namespace PartyInvites {
    public class GuestResponse {

[Required]
        public string Name { get; set; }
        [Required]
        public string Email { get; set; }
        [Required]
        public string Phone { get; set; }
        [Required(ErrorMessage="Please tell us if you will attend")]
        public bool? WillAttend { get; set; }
    }
}
```

我们将 `ErrorMessage` 属性设置为一条更有用的消息。如果你启动应用程序并再次不输入任何数据就提交表单，可以在浏览器中看到这条消息，如图 1-15 所示。

![9781430242543_Fig01-15.jpg](img/9781430242543_Fig01-15.jpg)

图 1-15。自定义验证消息的效果

至此，我们完成了示例应用程序，并满足了所有既定需求。受邀者只有在填写表单中的所有字段后才能进行 RSVP。我们的朋友可以看到谁接受了邀请、谁拒绝了邀请，并据此进行规划。

### 小结

在本章中，我们创建了一个新的 ASP.NET 项目，并用它构建了一个简单的数据输入应用程序，让你初步了解了 ASP.NET 平台。我们跳过了许多关键特性，但向你展示了 ASP.NET 应用程序的精髓——使用代码隐藏文件响应请求、使用代码块生成动态内容、使用验证检查用户提交的输入，以及最终以控件形式使用预打包功能。在下一章中，我们将为本书的其余部分提供背景，并介绍我们解释 ASP.NET Framework 工作原理的方法。

# 第 2 章

![image](img/frontdot.jpg)

# 将 ASP.NET 置于上下文中

在第 1 章中，我们深入介绍了如何创建你的第一个 ASP.NET 应用程序。现在，是时候退一步，将我们展示的内容置于上下文中，解释 ASP.NET Framework 的性质和目的了。在本章中，我们将为你提供 ASP.NET Framework 的高级概述，并介绍本书的其余部分。

### ASP.NET Framework 概述

ASP.NET Framework 的结构由其历史塑造而成。微软在 20 世纪 90 年代末开始开发 ASP.NET，当时其许多客户正在使用 Visual Basic 开发 Windows 应用程序。微软创建 ASP.NET 是为了将 Visual Basic 编程模型引入 Web 开发世界，包括拖放控件、事件和设计图面等概念，其前提是开发者不需要直接了解或控制底层的 HTML 和 HTTP。

这在今天可能看起来是一个奇怪的概念，因为每个开发者至少都具备 HTTP 和 HTML 的基本知识，但在当时这是有道理的。当时有大量的 Visual Basic 开发者期望这种抽象，微软希望通过为他们提供基于现有经验的 Web 开发工具来保护其市场份额。在图 2-1 中，我们展示了早期版本 ASP.NET 的基本结构。

![image](img/sq.jpg) **注意** 当我们提到 Visual Basic 模型时，我们指的不是语言本身；而是指 Visual Basic 程序员过去使用的方法、工具和环境。自 .NET 引入以来，Visual Basic 语言一直举步维艰。许多程序员已转向 C#，导致 Visual Basic .NET 的市场份额大幅缩减。

![9781430242543_Fig02-01.jpg](img/9781430242543_Fig02-01.jpg)

图 2-1。早期版本 ASP.NET 的基本结构

我们在图 2-1 中简化了内容，但存在一组核心服务，提供任何 Web 应用程序平台所需的功能，例如处理 HTTP 请求、会话管理、缓存等的能力。其中一个关键特性是动态生成 HTML 的能力，微软称之为 *Web Forms*。

选择 *Web Forms* 这个名称是为了强调微软试图在桌面开发和 Web 开发之间提供的一致性。用于桌面开发的 .NET UI 工具包的初始版本被称为 *Windows Forms*，这两个术语都源于微软开发者社区编写的大多数应用程序都是企业数据输入应用程序这一事实。

你在第 1 章中看到了 Web Form 文件的示例，正如我们所解释的，它们是经过代码块（文件中由 `<%` 和 `%>` 标签标记的区域）增强的 HTML 文件。当浏览器请求 Web Form 的内容时，ASP.NET Framework 通过将 Web Form 文件的静态 HTML 元素与评估代码块和代码隐藏文件中的语句所产生的动态输出相结合来生成输出。Web Forms 可以包含任何 HTML，并且不必用于收集数据，正如你在第 1 章中所见。

Web Forms 还可以包含*控件*，这些控件以可重用的方式封装了生成常用 HTML 的能力。当我们在第 1 章中使用验证摘要时，你看到了一个简单控件的示例。此外，还有可用于生成各种 HTML 内容的控件，包括一些用于显示和编辑数据的相当复杂的控件。我们将在本书的第 3 部分中深入探讨控件。

### ASP.NET 的演进与重构

在 ASP.NET 的早期，你必须使用 Web Forms 来生成动态 HTML，因为没有其他选择。当有人说他们正在构建一个 ASP.NET 应用程序时，隐含了使用 Web Forms 的意思。但随着 ASP.NET 的成熟，微软增加了对 Web 应用程序开发不同方法的支持，这导致了 ASP.NET Framework 的重塑，如图 2-2 所示。

![9781430242543_Fig02-02.jpg](img/9781430242543_Fig02-02.jpg)

图 2-2。ASP.NET Framework 的演进

现在有多种不同的方式来生成动态内容，包括非 HTML 的内容。因此，在讨论 ASP.NET 开发时，我们需要更加具体。ASP.NET Framework 中提供通用服务（如会话管理、缓存、授权等）的部分现在属于核心 ASP.NET 平台，而特定于新增功能的部分则是独立的。

本书主要介绍核心 ASP.NET Framework、Web Forms 以及 Web Forms 支持的控件。然而，Web Forms 与 ASP.NET 平台之间并没有清晰的界限。Web Forms 在 ASP.NET 的历史中根深蒂固，以至于将它们视为独立的实体是没有意义的。



### Web Forms 开发概述

当我们谈论 Web Forms 开发时，我们指的是三件事：核心 ASP.NET 平台的能力、从包含代码块的页面渲染 HTML 的能力，以及代码隐藏类。当我们谈论页面控件时，我们指的是提供常用功能的可重用 Web Forms 功能块。

### ASP.NET 框架的其他部分

MVC 框架遵循流行的 Web 开发框架（如 Ruby on Rails）的开发风格。MVC 框架适合构建需要长期维护的大型应用程序，但它包含许多对 .NET 开发者来说全新的概念，因此需要相对较大的前期投入。

MVC 框架围绕一种名为 *MVC* 的设计模式构建，*MVC* 代表 *Model-View-Controller*（模型-视图-控制器）。使用 MVC 框架开发的应用程序被分解为这三个区域，称为 *关注点*，通过这种分离，您可以创建易于测试和维护的应用程序。本书不涉及 MVC 框架，但有关更多信息，请参阅 Adam 的 *Pro ASP.NET MVC 4.5 Framework*，该书也由 Apress 出版。

Web API 是 ASP.NET 4.5 的新增功能，它允许您快速轻松地创建向应用程序客户端提供数据的 Web 服务。Web API 服务通常处理 Web 浏览器发出的 Ajax 请求。Web API 功能与 MVC 框架共享共同的设计基础，但它可以在任何类型的 ASP.NET 应用程序中使用。我们在本书的第 4 部分中使用 Web API，其中我们还解释了如何创建和管理 Ajax 请求。

### 关于本书

本书是关于使用 Web Forms 和 ASP.NET 框架创建 Web 应用程序的。为了创建出色的 Web 应用程序，开发者需要直接控制他们生成的 HTML。这意味着我们不会使用 Microsoft 为 Web Forms 开发提供的可视化设计工具。假装 Web 开发与桌面开发相同从未真正适用于 ASP.NET 框架，并且使用可视化工具的结果非常参差不齐。事实上，我们发现结果令人失望且不灵活。

更广泛地说，Web 开发者可以不理解 HTTP、HTML 和 JavaScript 至少基础知识的日子已经过去了。好消息是，Web Forms 可用于开发快速、流畅且生成跨浏览器兼容的标准 HTML 的 Web 应用程序。我们所要做的就是抛弃可视化开发工具，直接处理 Web Forms 文件的内容，就像我们在第 1 章中所做的那样。正如您将学到的，这个过程并不困难，并且它让您完全控制应用程序的外观和行为。

本书充满了代码、标记和代码块。如果您想深入了解并控制您的 Web 应用程序，这本书适合您。我们建议您这样做，因为 ASP.NET Web Forms 值得您付出努力。

### 您需要了解什么？

您不需要有任何 ASP.NET 或 Web Forms 的先前经验，但要充分利用本书，您应该有一些使用 C# 进行开发的经验，并且您应该具备 C#、HTML 和 CSS 的基础知识。

在第 3 章中，我们描述了本书中使用的 C# 语言特性。许多 .NET 开发者多年来一直坚持使用特定版本的 .NET Framework，然后一次性跳越多个版本。如果您跳到了 .NET 4.5，我们在第 3 章中描述的特性可能是新的。

我们还在第 4 章中为您提供了 jQuery 的基本介绍。jQuery 是一个非常流行的开源 JavaScript 库，它使 Web 应用程序中的客户端开发更快、更简单。Microsoft 已将 jQuery 用于 ASP.NET 开发，并且 Visual Studio 将其添加到新的 ASP.NET Web Forms 项目中（这在第 1 章中没有发生，因为我们创建了一个空的 ASP.NET 项目，但其他项目类型包含 JavaScript 文件）。

#### 如果我没有这些经验怎么办？

您可能仍然会从本书中受益，但您会发现它更难进行，并且您必须自己弄清楚 Web 应用程序开发所需的许多基本技术。如果您想提高技能，Adam 写了一些您可能会觉得有用的书。如果您是 HTML 新手，请阅读 *The Definitive Guide to HTML5*。这本书解释了创建常规 Web 内容和基本 Web 应用程序所需的一切，描述了如何使用 HTML 标记和 CSS3（包括新的 HTML5 元素）以及如何使用 DOM API 和 HTML5 API（如果您是新手，还包括 JavaScript 入门）。

我们在本书中只是浅尝辄止地涉及 jQuery，因为它本身就是一个主题。如果您想详细了解它（我们认为您应该这样做），那么请阅读 *Pro jQuery*。Adam 涵盖了 jQuery 库的各个方面，以及用于在网页中创建丰富用户界面的 jQuery UI 和 jQuery Mobile 库（但我们在本书中不涉及这些）。

对于更高级的主题，请阅读 *Pro JavaScript for Web Apps*，其中 Adam 描述了他自己在 Web 开发项目中使用的开发技巧和技术。这三本书均由 Apress 出版。

### 我需要什么软件和技术？

进行 ASP.NET 开发需要两样东西：Windows 和 Visual Studio 2012。如果您能够按照第 1 章中的示例进行操作，那么您就拥有了开始所需的一切。

当您开始开发自己的项目时，您需要一个平台来托管它们。有很多托管选择。在第 10 章中，我们向您展示了如何将 Web Forms 应用程序部署到 Microsoft Windows Azure 云平台。我们选择 Azure 是因为它普遍可用且易于使用，并且它提供免费试用，以便您可以在不做出财务承诺的情况下跟随示例。有很多公司以各种价格点和服务质量提供 ASP.NET 应用程序托管，因此如果您选择不托管在 Microsoft，您有很多选择。

您还可以通过使用 Windows Server 来托管自己的服务。这意味着设置 Internet 信息服务（IIS），这可能是一个复杂的过程，但好处是您可以完全控制服务的交付方式（当然，您也必须负责确保您的基础设施安全、可扩展和健壮）。一些混合平台正在兴起，允许您将本地服务器与云中的服务器混合使用。有各种不同的服务可用，但总体目标是提供灵活性以应对应用程序的峰值需求，并在硬件故障时保证服务连续性。

我们已将大部分项目切换到云服务，因为这样做使我们免于配置和运行服务器，但还有很多其他选择和供应商，您一定会找到适合您的东西。

### 本书中有很多示例吗？



本书包含*大量*示例，并演示了创建一流 Web Forms 应用程序所需的所有功能。通过跟随示例并观察我们如何构建特性和功能，您将从本书中获得最大收益，但您无需亲自输入所有代码。相反，您可以免费从 `apress.com` 下载本书每一章的完整示例集。

### 本书结构

您已在第 1 章中创建了第一个 ASP.NET 应用程序。在第 3 章中，我们将向您展示一些用于 Web 应用程序开发的有用语言特性和工具。然后，我们将通过构建一个名为 `SportsStore` 的真实 Web Forms 应用程序来完成本书的这一部分，带您从创建项目一直走到将其部署供公众使用。我们想为您提供一个从头到尾的演示，因为它展示了 Web 应用程序开发的自然流程，而当我们专注于单个功能时，这种流程往往会丢失。

![image](img/sq.jpg) **提示** 第 1 章中的 `PartyInvites` 应用程序和第 6–10 章中的 `SportsStore` 与 Adam 在 *Pro ASP.NET MVC Framework 4* 中使用的示例相同。如果您想了解如何使用不同的开发技术实现相同的功能，这可能会引起您的兴趣。显然，如果您购买一本该书的副本，Adam 会很高兴，但您只需从 `apress.com` 下载 MVC 书籍的源代码并将其与本书中的代码进行比较，就能学到不少东西。

#### 第 1 部分：入门

这是本书的第一部分。我们向您介绍 ASP.NET 和 Web Forms，并从头到尾创建一个真实的应用程序。在此过程中，我们涵盖了有效的 ASP.NET Web Forms 开发所需的一些核心语言特性和工具。

#### 第 2 部分：核心 ASP.NET 平台

在第 2 部分中，我们深入探讨核心 ASP.NET 平台的细节以及使用 Web Forms 生成动态内容。我们向您展示 Web Forms 的实际工作原理，并演示 ASP.NET Framework 如何处理请求。我们向您展示如何管理请求处理过程、如何扩展 ASP.NET Framework、如何存储和缓存数据以及如何处理错误。到第 2 部分结束时，您将对 ASP.NET Framework 有相当深入的了解。

#### 第 3 部分：表单和控件

在第 3 部分中，我们向您展示 ASP.NET Framework 如何处理 HTML 表单（允许用户向应用程序提供数据）和控件（生成响应片段并可在整个应用程序中重用）。这两个主题的核心都是数据，我们将向您展示 ASP.NET 4.5 新增的功能，这些功能使数据处理比以往任何版本都更简单、更容易。

# 第 4 部分：客户端开发

在第 4 部分中，我们向您展示 ASP.NET 提供的功能，使客户端开发更简单、更容易。这些功能包括优化脚本和 CSS 数据、为特定浏览器定制内容以及创建应用程序的移动版本。

### 理解 Web Forms

ASP.NET Web Forms 遵循一种称为*智能用户界面*（*smart UI*）的架构模式，该模式源于桌面开发。一般来说，为了构建智能用户界面应用程序，开发人员通过应用或组合一组*组件*或*控件*来构建用户界面。控件通过为按钮按下、按键、鼠标移动等发出事件来报告与用户的交互。开发人员在一系列*事件处理程序*中添加代码来响应这些事件，这些事件处理程序是在特定组件上发出特定事件时被调用的小代码块。在这种方法中，我们最终得到如图 2-3 所示的模式。

![9781430242543_Fig02-03.jpg](img/9781430242543_Fig02-03.jpg)

图 2-3。智能用户界面架构

这是许多开发方法论使用的基本模式。您的应用程序接收某种输入（例如，用户点击按钮），内部引发一个事件来反映该输入，然后您通过更改应用程序的内部状态并产生某种输出（例如更改显示）来做出响应。在此过程中，您可能会从某种持久化机制（通常是数据库）中读取或写入数据。您可以在图 2-4 中看到智能用户界面如何映射到 Web Forms。

![9781430242543_Fig02-04.jpg](img/9781430242543_Fig02-04.jpg)

图 2-4。用智能用户界面架构模式表达 Web Forms

这里的输入是来自用户浏览器的请求。该请求由 ASP.NET Framework 接收，它通过处理 Web Forms 文件及其代码隐藏类来做出响应。您通过更改发送回浏览器的 HTML 中元素的状态，来读取和更改此类中对浏览器的响应状态。您还可以利用页面控件（或创建自己的控件）。这些控件严格来说是可选的，并且正如我们提到的，它们可用于为常用功能生成 HTML，例如显示和编辑数据。

当您在第 1 章中构建第一个 ASP.NET Web Forms 应用程序时，您已经看到了每个关键构建块。您已经看到了 Web Forms 如何混合代码块和静态 HTML 标记来为请求生成动态响应，您已经使用代码隐藏类来响应表单的提交，并且您已经使用页面控件向用户显示验证错误。我们将更详细地介绍这些组件的工作原理，但您已经在掌握基础知识方面有了一个良好的开端。

### 理解 Web Forms 的优势

Web Forms 有很多值得喜欢的地方。以下各节描述了该技术的优势之一。软件中没有绝对的对与错——只有特定技术在多大程度上适合解决特定类型的问题。我们描述的 Web Forms 的优势只有在正确的上下文中才是优势，正如其缺点只有在 Web Forms 被用于错误类型的情况时才成为问题一样。

#### 构建快速，使用简单

使用 Web Forms 是创建复杂 Web 应用程序最快、最简单的方法之一。只需一点经验，就可以在几分钟内启动并运行一个简单的 Web 应用程序，如第 1 章所示。只要您远离可视化设计工具，Visual Studio 中对 Web Forms 的支持就相当不错，总的来说，我们认为 Visual Studio 作为开发环境是无与伦比的——更多内容将在第 5 章中介绍，届时我们将带您了解基本的 Web Forms 开发工具。

#### 易于招募人才

Web Forms 是一种使用非常广泛的技术。尽管焦点可能已经转向 MVC Framework，但大多数 ASP.NET 开发工作仍然使用 Web Forms 完成。



### 微软的一项非正式调查

微软的一项非正式调查表明，大约 90% 的 ASP.NET 开发项目都在使用 Web Forms。开发人员的可用性可以成为一项关键的技术差异化因素，而 Web Forms 方面并不缺乏开发经验。此外，Web Forms 的简洁性意味着，稍具才能的人就能发挥很大作用。即使是团队中最弱的开发人员，使用 Web Forms 也能保持相当的生产力。

### 积极开发，广泛支持

微软持续投资并开发 Web Forms。我们在本书中描述的一些功能是 ASP.NET 4.5 中新增的，例如模型绑定、请求验证和 HTML5 支持。

Web Forms 也受到第三方的广泛支持，尤其是在控件领域。一些优秀的控件库可供使用，一个充满活力的市场创造了多种价位（包括免费）和许可模式。如果你在谷歌上搜索“Web Forms Controls”，就会明白我们的意思。很少有 Web 应用程序框架能拥有 Web Forms 那样的部署规模或深度。

### 理解 Web Forms 的弱点

当然，Web Forms 并非一项完美的技术，当它被应用于不合适的场景时，可能会出现问题。以下部分描述了与 Web Forms 相关的一些常见问题。

#### 可维护性差

虽然使用 Web Forms 可以快速获得结果，但你也可能为自己挖下一个深坑。众所周知，智能 UI 应用程序长期来看难以维护，Web Forms 应用程序也不例外。根据我们的经验，复杂的 Web Forms 项目最终往往会变成一团乱麻般的代码，一个改动就会引发一连串的意外行为和错误。

这个问题的根源在于，Web Forms 架构鼓励开发者将处理界面的代码、管理数据的代码以及应用业务逻辑的代码混合在一起。最终，这些功能开始相互渗透，解开这些紧密交织的关系以实施变更会变得很棘手。

这种功能的混合违背了一个常见的设计原则，即*关注点分离*。关注点分离背后的理念是，通过将应用程序分解为不同的功能区域，并限制它们之间责任的模糊性，可以构建出更好的应用程序。

在大多数情况下，Web Forms 应用程序的*关注点分离*做得*很差*，其后果之一就是大型或复杂的 Web Forms 应用程序难以维护。当然，情况并非必然如此，但要创建一个易于扩展和维护的复杂 Web Forms 应用程序，需要严格的纪律和周密的规划。那种冷静、深思熟虑地构建具有良好关注点分离的 Web Forms 应用程序的方法，与支撑大多数大型开发项目的紧迫感和分散的责任感是格格不入的。

在本书的这一部分，我们将经常提到我们采用的一种有助于创建更易于维护的应用程序的技术或方法。我们尽量不在此赘述，但要充分利用 Web Forms，你需要留意未来进行改动的难易程度。在第 11 章中，我们将向你展示我们用于开发最重要 Web Forms 项目的技术，这些技术借鉴了强调代码维护的 Web 开发框架（包括 ASP.NET Framework 和 MVC Framework）的技巧和方法。

#### 单元可测试性差

关注点分离不佳引发的另一个问题是，Web Forms 使得进行单元测试变得困难。单元测试的广泛实践是在 Web Forms 最初设计之后才兴起的，而智能 UI 应用程序紧密集成的特性使得它们难以被隔离并对代码单元进行单独测试。话虽如此，只要多花一点功夫，你也可以创建出能够进行单元测试的 Web Forms 应用程序——我们将在第 11 章中向你展示如何做到这一点。

#### 占用带宽的视图状态

对 Web Forms 的一个常见批评是它可能消耗大量带宽。这是由于用户界面的状态是通过隐藏的 `input` 元素存储在 HTML 中的，这种机制被称为*视图状态*。

对于一个复杂的 Web Form，需要在浏览器和服务器之间传输的视图状态数据量可能相当可观。在企业内部网应用中这很少成为问题，但在公共互联网上，带宽并非免费且网络连接状况各异，这就可能成为一个问题。

我们将向你展示如何减少发送的视图状态数据量，但你需要密切关注视图状态，以确保发送的数据量处于可控范围内，尤其是对于通过互联网交付的应用程序。

#### 开发者关注度降低

ASP.NET MVC Framework 抢走了 Web Forms 的一部分关注度。这不仅令人遗憾，而且可能引发问题。虽然周围有很多经验丰富的 Web Forms 开发者，但他们中的许多人正倾向于转向使用 MVC Framework。

回想 90 年代末那段令人兴奋的日子，Adam 曾靠拯救一些“臭鼬工厂”式的 Java 项目为生。Java 是当时*最热门的*技术，大多数程序员都担心如果不掌握 Java 技能就会被淘汰。一些完全胜任 C 语言工作、其项目也极其适合用 C 语言编写的程序员，会开始转而使用 Java，而且常常不告诉任何人。最终会变得很明显：关键的应用组件是用 Java 编写的，但写得不好，而且根本没有经过测试。

如果你正在着手一个新的 Web Forms 项目，我们强烈建议你花时间争取开发者和经理对该技术的承诺。如果你不这样做，你可能会面临这样的风险：以一个 Web Forms 项目开始，最终却得到一个奇怪的 Web Forms/MVC 混合怪物。

### 总结

在本章中，我们提供了一些在第 1 章中略过的背景和上下文信息。我们解释了自 90 年代末以来 Web Forms 和 ASP.NET Framework 是如何演变的，并阐述了 Web Forms 开发的优缺点。我们还描述了本书的每一部分，并强调我们不会采用拖放式的方法来创建 Web 应用程序。本书的核心是直接与应用程序打交道。为了铺垫这一点，我们将描述你需要了解的关键工具和语言特性——从我们在本书中依赖的 C# 特性开始。

# 第 3 章

![image](img/frontdot.jpg)

# 核心 C# 语言特性

C# 是一门功能丰富的语言；然而，并非所有程序员都熟悉我们将在本书中讨论的所有特性。在本章中，我们将介绍一个优秀的 Web Forms 程序员需要了解的 C# 语言特性。

我们只对每个特性提供一个简短的总结。如果你想更深入地了解 C# 或 LINQ，Adam 的三本书可能会引起你的兴趣。关于 C# 的完整指南，请参阅 *Introducing Visual C#*；关于 LINQ 的详细探讨，请查阅 *Pro LINQ in C#*；关于 .NET 对异步编程支持的全面审视，请参见 *Pro .Net Parallel Programming in C#*。所有这些书籍均由 Apress 出版。

### 创建示例项目



为了演示本书这一部分的语言特性，我们创建了一个名为`LanguageFeatures`的新 Visual Studio `ASP.NET Empty Web Application`项目。我们描述的语言特性并非特定于 Web Forms，但 Visual Studio Express 2012 for Web 不支持创建可以写入控制台的项目。因此，如果你想跟着示例操作，就必须创建一个 ASP.NET 应用程序。

为了演示不同的特性，我们需要向项目添加一个 Web Form，因此我们添加了一个名为`Default.aspx`的新文件，其初始内容见清单 3-1。

***清单 3-1***. `Default.aspx`文件的初始内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="LanguageFeatures.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title> Language Features </title>
</head>
<body>
    <h2>Language Features</h2>
    <p><%= GetMessage() %></p>
</body>
</html>
```

我们为页面添加了一个标题，并将默认的`form`条目替换为一些标准 HTML 元素，包括一个包含代码块的`p`元素，该代码块插入调用名为`GetMessage`的方法的结果。我们在`Default.aspx.cs`代码隐藏文件中定义了`GetMessage`方法，该文件的内容见清单 3-2。

***清单 3-2***. `Default.aspx.cs`代码隐藏文件的初始内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetMessage() {
            return "Hello. This is a Web Form";
        }
    }
}
```

这是一个非常简单的起点。你可以通过启动应用程序来查看 Web Form 生成的 HTML，如图图 3-1 所示。

![9781430242543_Fig03-01.jpg](img/9781430242543_Fig03-01.jpg)

图 3-1. 测试示例项目

### 使用自动实现的属性

C# 属性特性允许你以将数据与其设置和检索方式解耦的方式，从类中公开一段数据。清单 3-3 包含一个名为`Product`的类中的简单示例，我们已将其添加到`LanguageFeatures`项目中。（要创建新类，请在解决方案资源管理器中右键单击`LanguageFeatures`项，然后从弹出菜单中选择`Add` ![arrow](img/arrow.jpg) `Class`。将名称设置为`Product.cs`，然后单击`Add`按钮创建文件。）

***清单 3-3***. 定义属性

```
namespace LanguageFeatures {

public class Product {
        private string name;

public string Name {
            get { return name; }
            set { name = value; }
        }
    }
}
```

名为`Name`的属性以粗体显示。`get`代码块（称为 *getter*）中的语句在读取属性值时执行，`set`代码块（称为 *setter*）中的语句在为属性赋值时执行（特殊变量`value`表示所赋的值）。

属性被其他类像字段一样使用，如清单 3-4 所示，该清单说明了我们如何在`Default.aspx.cs`代码隐藏类中使用该属性。

***清单 3-4***. 使用属性

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
```



```csharp
namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {
            Product myProduct = new Product();
            myProduct.Name = "Kayak";

            return String.Format("Product name: {0}", myProduct.Name);
        }
    }
}
```

可以看到，属性值的读取和设置就像普通字段一样。使用属性比使用字段更可取，因为你可以更改 `get` 和 `set` 块中的语句，而无需更改所有依赖于该属性的类。

启动项目即可看到此示例的效果。由于我们仅使用 `Default.aspx` Web 窗体来显示 `GetMessage` 方法返回的字符串，因此我们将以文本形式而非截图形式向您展示结果。以下是应用程序启动时浏览器显示的消息：

```
Product name: Kayak
```

一切顺利，但当一个类包含大量属性，且这些属性都只是作为访问字段的中介时，就会变得繁琐。最终我们会得到一些不必要的冗长代码，如清单 3-5 所示。

**清单 3-5.** 冗长的属性定义

```csharp
namespace LanguageFeatures {

public class Product {
        private int productID;
        private string name;
        private string description;
        private decimal price;
        private string category;

public int ProductID {
            get { return productID; }
            set { productID = value; }
        }

public string Name {
            get { return name; }
            set { name = value; }
        }

public string Description {
            get { return description; }
            set { description = value; }
        }

public decimal Price {
            get { return price; }
            set { price = value; }
        }

public string Category {
            get { return category; }
            set { category = value; }
        }
    }
}
```

使用属性是一种良好的实践，因为你以后可能需要更改获取和设置值的方式，但这种灵活性会产生大量低价值、难以阅读的代码。解决方案是使用*自动实现的属性*，也称为*自动属性*。使用自动属性，你可以创建字段支持属性的模式，而无需冗余代码，如清单 3-6 所示。

**清单 3-6.** 使用自动实现的属性

```csharp
namespace LanguageFeatures {

public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

使用自动属性时需要注意几点。第一，我们不需要定义 getter 和 setter 的主体。第二，我们不需要定义属性所支持的字段。当我们构建类时，C# 编译器会为我们完成这两项工作。使用自动属性与使用常规属性没有区别；清单 3-4 中代码隐藏类的代码无需任何修改即可正常工作。

通过使用自动属性，我们节省了一些输入，创建了更易于阅读的代码，并且仍然保留了属性提供的灵活性。如果将来需要更改属性的实现方式，我们可以再回到常规属性格式。假设我们需要更改 `Name` 属性的处理方式，如清单 3-7 所示。

**清单 3-7.** 从自动属性回退到常规属性

```csharp
namespace LanguageFeatures {

public class Product {
        private string name;

public int ProductID { get; set; }

public string Name {
            get {
                return ProductID + name;
            }
            set {
                name = value;
            }
        }

public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

![image](img/sq.jpg) **注意** 请注意，我们必须同时实现 getter 和 setter 才能回到常规属性。C# 不支持在单个属性中混合使用自动样式和常规样式的 getter 和 setter。

### 使用对象和集合初始化器

另一个繁琐的编程任务是构造一个新对象，然后必须单独为其属性赋值，如清单 3-8 所示，该清单显示了对 `Default.aspx.cs` 代码隐藏类所做的更改。

**清单 3-8.** 使用属性构造和初始化对象

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {

            // 创建一个新的 Product 对象
            Product myProduct = new Product();

            // 设置属性值
            myProduct.ProductID = 100;
            myProduct.Name = "Kayak";
            myProduct.Description = "A boat for one person";
            myProduct.Price = 275M;
            myProduct.Category = "Watersports";

            return String.Format("Category: {0}", myProduct.Category);
        }
    }
}
```

我们必须经过三个阶段才能创建一个 `Product` 对象并产生结果：创建对象、设置参数值，然后返回我们想要插入到 `Default.aspx` Web 窗体返回的 HTML 中的值。我们可以通过使用 C# *对象初始化器*功能来消除其中一个步骤，该功能允许我们在一个步骤中创建并填充 `Product` 实例，如清单 3-9 所示。

**清单 3-9.** 使用对象初始化器功能

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {

            // 创建一个新的 Product 对象
            Product myProduct = new Product {
                ProductID = 100, Name = "Kayak",
                Description = "A boat for one person",
                Price = 275M, Category = "Watersports"
            };

            return String.Format("Category: {0}", myProduct.Category);
        }
    }
}
```

`Product` 名称调用后的花括号 (`{}`) 构成了*初始化器*，我们用它来在构造过程中为参数提供值。每个赋值之间用逗号分隔，并且我们不需要以任何方式为要赋值的属性名称添加前缀。（换句话说，我们赋值给 `ProductID` 而不是 `myProduct.ProductID`）。

与自动属性类似，这是一个由编译器实现的功能，旨在使 C# 代码更易于读写。如果你启动应用程序，将在浏览器中看到以下消息：

```
Category: Watersports
```

同样的功能让我们可以在构造过程中初始化集合和数组的内容，如清单 3-10 所示。

**清单 3-10.** 初始化集合和数组

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
```



```csharp
namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {

            string[] stringArray = { "apple", "orange", "plum" };

            List<int> intList = new List<int> { 10, 20, 30, 40 };

            Dictionary<string, int> myDict = new Dictionary<string, int> {
                { "apple", 10 }, { "orange", 20 }, { "plum", 30 }
            };

            return String.Format("Fruit: {0}", (object)stringArray[1]);
        }
    }
}
```

该清单演示了如何构造和初始化一个数组以及来自泛型集合库的两个类。如果运行此示例，您将在浏览器中看到以下消息：

```
Fruit: orange
```

此功能是一种语法便利——它只是让 C# 使用起来更愉快，但没有任何其他影响。

#### 使用扩展方法

扩展方法是一种向您不拥有且无法直接修改的类添加方法的便捷方式。清单 3-11 展示了 `ShoppingCart` 类，我们在一个名为 `ShoppingCart.cs` 的新类文件中定义了该类。`ShoppingCart` 表示一个 `Product` 对象的集合。

**清单 3-11**.  `ShoppingCart` 类

```csharp
using System.Collections.Generic;

namespace LanguageFeatures {
    public class ShoppingCart {
        public List<Product> Products { get; set; }
    }
}
```

这是一个非常简单的类，充当 `Product` 对象的 `List` 的包装器（对于此示例，我们只需要一个基本类）。假设我们需要能够确定 `ShoppingCart` 类中 `Product` 对象的总价值，但我们无法修改该类本身，可能是因为它来自第三方并且我们没有源代码。我们可以使用扩展方法来获得所需的功能。清单 3-12 展示了 `MyExtensionMethods` 类，我们在一个名为 `MyExtensionMethods.cs` 的新类文件中定义了该类。

**清单 3-12**.  定义扩展方法

```csharp
namespace LanguageFeatures {
    public static class MyExtensionMethods {

        public static decimal TotalPrices(this ShoppingCart cartParam) {
            decimal total = 0;
            foreach (Product prod in cartParam.Products) {
                total += prod.Price;
            }
            return total;
        }
    }
}
```

扩展方法必须是静态的，并且定义在静态类中。第一个参数前面的 `this` 关键字将 `TotalPrices` 标记为扩展方法。第一个参数告诉 .NET 该扩展方法可以应用于哪个类——在我们的例子中是 `ShoppingCart`。我们可以通过使用 `cartParam` 参数来引用应用了该扩展方法的 `ShoppingCart` 实例。我们的方法枚举 `ShoppingCart` 中的 `Product`，并返回 `Product.Price` 属性的总和。清单 3-13 展示了我们如何在 `Default.aspx.cs` 代码隐藏类中应用扩展方法。

![image](img/sq.jpg) **注意**   扩展方法不会让您突破类为其方法、字段和属性定义的访问规则。您可以通过使用扩展方法来扩展类的功能，但只能使用您本来就有权访问的类成员。

**清单 3-13**.  应用扩展方法

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {
            ShoppingCart cart = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Price = 275M},
                    new Product {Name = "Lifejacket", Price = 48.95M},
                    new Product {Name = "Soccer ball", Price = 19.50M},
                    new Product {Name = "Corner flag", Price = 34.95M}
                }
            };

            decimal cartTotal = cart.TotalPrices();

            return String.Format("Total: {0:c}", cartTotal);
        }
    }
}
```

关键语句是这一行：

```csharp
... 
decimal cartTotal = cart.TotalPrices();
... 
```

如您所见，我们在 `ShoppingCart` 对象上调用了 `TotalPrices` 方法，就好像它是 `ShoppingCart` 类的一部分一样，尽管它完全是由另一个类定义的扩展方法。如果您的扩展类在作用域内，.NET 将会找到它们，这意味着它们与您调用扩展方法的类位于同一个命名空间中，或者位于 `using` 语句所引用的命名空间中。结果如下：

```
Total: $378.40
```

我们使用了区域敏感的货币字符串格式，该格式会显示本地货币符号以及数字金额。这意味着您看到的结果将基于您的位置，并且您可能不会得到我们显示的美元符号。（例如，Adam 住在伦敦，因此他看到的是 `£378.40`。）

### 将扩展方法应用于接口

我们还可以创建应用于接口的扩展方法，这允许我们在实现该接口的所有类上调用该扩展方法。清单 3-14 展示了更新后的 `ShoppingCart` 类，它实现了 `IEnumerable<Product>` 接口。

**清单 3-14**.  在 `ShoppingCart` 类中实现接口

```csharp
using System.Collections.Generic;
using System.Collections;

namespace LanguageFeatures {

    public class ShoppingCart : IEnumerable<Product> {

        public List<Product> Products { get; set; }

        public IEnumerator<Product> GetEnumerator() {
            return Products.GetEnumerator();
        }

        IEnumerator IEnumerable.GetEnumerator() {
            return GetEnumerator();
        }
    }
}
```

我们现在可以更新扩展方法，使其处理 `IEnumerable<Product>`，如清单 3-15 所示，该清单展示了 `MyExtensionMethods` 类的更改。

**清单 3-15**.  在接口上工作的扩展方法

```csharp
using System.Collections.Generic;

namespace LanguageFeatures {
    public static class MyExtensionMethods {

        public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }
    }
}
```

我们将参数类型更改为 `IEnumerable<Product>`，这意味着方法体中的 `foreach` 循环直接对 `Product` 对象进行操作。切换到接口意味着我们可以计算任何 `IEnumerable<Product>` 所枚举的 `Product` 对象的总价值，这包括 `ShoppingCart` 的实例，也包括 `Product` 对象的数组，如清单 3-16 所示。

**清单 3-16**.  将扩展方法应用于同一接口的不同实现

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }
```



```csharp
protected string GetMessage() {
    IEnumerable<Product> products = new ShoppingCart {
        Products = new List<Product> {
            new Product {Name = "Kayak", Price = 275M},
            new Product {Name = "Lifejacket", Price = 48.95M},
            new Product {Name = "Soccer ball", Price = 19.50M},
            new Product {Name = "Corner flag", Price = 34.95M}
        }
    };

    Product[] productArray = {
        new Product {Name = "Kayak", Price = 275M},
        new Product {Name = "Lifejacket", Price = 48.95M},
        new Product {Name = "Soccer ball", Price = 19.50M},
        new Product {Name = "Corner flag", Price = 34.95M}
    };

    decimal cartTotal = products.TotalPrices();
    decimal arrayTotal = products.TotalPrices();

    return String.Format("Cart Total: {0:c}, Array Total: {1:c}",
        cartTotal, arrayTotal);
}
```

![image](img/sq.jpg) **注意** C# 数组实现 `IEnumerable<T>` 接口的方式有点特殊。你不会在 MSDN 文档的实现接口列表中找到它。这种支持由编译器处理，以便早期版本的 C# 代码仍能编译。这很奇怪，但却是事实。在这个例子中，我们本可以使用另一个泛型集合类，但我们想展示我们对 C# 规范中晦涩角落的了解。这同样很奇怪，但也是事实。

如果你启动项目，浏览器将显示以下消息，这表明无论 `Product` 对象是如何收集的，我们从扩展方法中得到的结果都是相同的：

```
Cart Total: $378.40, Array Total: $378.40
```

### 创建过滤扩展方法

关于扩展方法，我们最后想向你展示的是，它们可以用来过滤对象集合。一个操作于 `IEnumerable<T>` 并返回 `IEnumerable<T>` 的扩展方法，可以使用 `yield` 关键字将选择条件应用于源数据中的项，从而生成一个缩减后的结果集。清单 3-17 演示了这样一个方法，我们已将其添加到 `MyExtensionMethods` 类中。

**清单 3-17.** 一个过滤扩展方法

```csharp
using System.Collections.Generic;

namespace LanguageFeatures {
    public static class MyExtensionMethods {

        public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }

        public static IEnumerable<Product> FilterByCategory(
            this IEnumerable<Product> productEnum, string categoryParam) {

            foreach (Product prod in productEnum) {
                if (prod.Category == categoryParam) {
                    yield return prod;
                }
            }
        }
    }
}
```

这个名为 `FilterByCategory` 的扩展方法接受一个额外的参数，允许我们在调用该方法时注入一个过滤条件。那些 `Category` 属性与参数匹配的 `Product` 对象会包含在结果 `IEnumerable<Product>` 中返回，而不匹配的则被丢弃。清单 3-18 展示了此方法的使用。

**清单 3-18.** 使用过滤扩展方法

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {

            IEnumerable<Product> products = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
                    new Product {Name = "Lifejacket", Category = "Watersports",
                       Price = 48.95M},
                    new Product {Name = "Soccer ball", Category = "Soccer",
                       Price = 19.50M},
                    new Product {Name = "Corner flag", Category = "Soccer",
                       Price = 34.95M}
                }
            };

            decimal total = products.FilterByCategory("Soccer").TotalPrices();
            return String.Format("Soccer Total: {0:c}", total);
        }
    }
}
```

当我们在 `ShoppingCart` 上调用 `FilterByCategory` 方法时，只有属于 `Soccer` 类别的 `Product` 会被返回。如果你启动项目，浏览器将显示以下消息，这是 `Soccer` 产品价格的总和：

```
Soccer Total: $54.45
```

请注意，我们能够应用 `TotalPrices` 扩展方法来对 `FilterByCategory` 扩展方法返回的 `Product` 对象的价格进行求和。

### 使用 Lambda 表达式

我们可以使用委托来使我们的 `FilterByCategory` 方法更加通用。这样，针对每个 `Product` 调用的委托可以按照我们选择的任何方式过滤对象，如清单 3-19 所示，该清单展示了我们如何向 `MyExtensionMethods` 类添加一个名为 `Filter` 的扩展方法。

**清单 3-19.** 在扩展方法中使用委托

```csharp
using System.Collections.Generic;
using System;

namespace LanguageFeatures {
    public static class MyExtensionMethods {

        public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }

        public static IEnumerable<Product> FilterByCategory(
            this IEnumerable<Product> productEnum, string categoryParam) {

            foreach (Product prod in productEnum) {
                if (prod.Category == categoryParam) {
                    yield return prod;
                }
            }
        }

        public static IEnumerable<Product> Filter(
            this IEnumerable<Product> productEnum, Func<Product, bool> selectorParam) {

            foreach (Product prod in productEnum) {
                if (selectorParam(prod)) {
                    yield return prod;
                }
            }
        }
    }
}
```

我们使用了一个 `Func` 作为过滤参数，这意味着我们不需要按类型定义委托。该委托接受一个 `Product` 参数并返回一个 `bool`，如果该 `Product` 应包含在结果中，则返回 `true`。这种安排的另一方面有点冗长，如清单 3-20 所示，该清单展示了我们对 `Default.aspx.cs` 代码隐藏类所做的更改。

**清单 3-20.** 使用带有 func 的过滤扩展方法

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {
```


```csharp
IEnumerable<Product> products = new ShoppingCart {
    Products = new List<Product> {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports",
           Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer",
           Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer",
           Price = 34.95M}
    }
};

Func<Product, bool> categoryFilter = delegate(Product prod) {
    return prod.Category == "Soccer";
};

decimal total = products.Filter(categoryFilter).TotalPrices();
return String.Format("Soccer Total: {0:c}", total);
```

从某种意义上说，我们向前迈进了一步，因为现在可以使用委托中指定的任何条件来筛选 `Product` 对象，但我们必须为每种所需的筛选定义一个 `Func`，这并不理想。更简洁的替代方案是使用 *lambda 表达式*，这是一种以简洁格式在委托中表达方法体的方式。我们可以用它来替换委托定义，如清单 3-21 所示。

**清单 3-21**。使用 lambda 表达式替换委托定义

```csharp
... 
protected string GetMessage() {

IEnumerable<Product> products = new ShoppingCart {
    Products = new List<Product> {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports",
            Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer",
            Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer",
            Price = 34.95M}
    }
};

Func<Product, bool> categoryFilter = prod => prod.Category == "Soccer";

decimal total = products.Filter(categoryFilter).TotalPrices();
return String.Format("Soccer Total: {0:c}", total);
}
...
```

lambda 表达式以粗体显示。参数在表达时无需指定类型，类型会被自动推断。`=>` 字符读作“goes to”，它将参数与 lambda 表达式的结果连接起来。在我们的示例中，名为 `prod` 的 `Product` 参数指向一个 `bool` 结果，如果 `prod` 的 `Category` 参数等于 `Soccer`，则该结果为 `true`。我们甚至可以完全去掉 `Func`，使语法更加紧凑，如清单 3-22 所示。

**清单 3-22**。不带 func 的 lambda 表达式

```csharp
...
protected string GetMessage() {

IEnumerable<Product> products = new ShoppingCart {
    Products = new List<Product> {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports",
            Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer",
            Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer",
            Price = 34.95M}
    }
};

decimal total = products.Filter(prod => prod.Category == "Soccer").TotalPrices();
return String.Format("Soccer Total: {0:c}", total);
}
...
```

在这个示例中，我们将 lambda 表达式作为参数提供给 `Filter` 方法。这是一种表达我们想要应用的筛选器的简洁而自然的方式。我们可以通过扩展 lambda 表达式的结果部分来组合多个筛选器，如清单 3-23 所示。

**清单 3-23**。扩展 lambda 表达式表达的筛选条件

```csharp
...
protected string GetMessage() {

IEnumerable<Product> products = new ShoppingCart {
    Products = new List<Product> {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports",
            Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer",
            Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer",
            Price = 34.95M}
    }
};

decimal total = products
    .Filter(prod => prod.Category == "Soccer" || prod.Price > 20).TotalPrices();
return String.Format("Filter Total: {0:c}", total);
}
...
```

这个修改后的 lambda 表达式将匹配属于 `Soccer` 类别或其 `Price` 属性大于 `20` 的 `Product` 对象。

### LAMBDA 表达式的其他形式

我们不需要在 lambda 表达式中表达委托的逻辑。我们也可以轻松地调用一个方法，如下所示：

```csharp
prod => EvaluateProduct(prod)
```

如果我们需要一个用于具有多个参数的委托的 lambda 表达式，则必须将参数括在圆括号中，如下所示：

```csharp
(prod, count) => prod.Price > 20 && count > 0
```

最后，如果 lambda 表达式中的逻辑需要多个语句，我们可以通过使用花括号（`{}`）并以 `return` 语句结束来实现，如下所示：

```csharp
(prod, count) => {
    //... 多个代码语句
    return result;
}
```

你不必在代码中使用 lambda 表达式，但它们是一种以简洁、可读且清晰的方式表达复杂函数的好方法。我们非常喜欢它们，并且你会在本书中经常看到它们的使用。

### 使用自动类型推断

C# 的 `var` 关键字允许你在不显式指定变量类型的情况下定义局部变量，如清单 3-24 所示。这被称为*类型推断*，或*隐式类型*。

**清单 3-24**。使用类型推断

```csharp
...
var myVariable = new Product { Name = "Kayak", Category = "Watersports", Price = 275M };

string name = myVariable.Name;  // 合法
int count = myVariable.Count;   // 编译器错误
...
```

这并不是说 `myVariable` 没有类型。只是我们要求编译器从代码中推断出它的类型。从后面的语句可以看出，编译器只允许调用推断出的类（此处为 `Product`）的成员。

### 使用匿名类型

通过结合对象初始化器和类型推断，我们可以创建简单的数据存储对象，而无需定义相应的类或结构。清单 3-25 展示了一个示例。

**清单 3-25**。创建匿名类型

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetMessage() {
            var myAnonType = new {
                Name = "Kayak",
                Category = "Watersports"
            };

return string.Format("Name: {0}, Type: {1}", myAnonType.Name,
                myAnonType.Category);
        }
    }
}
```

在这个示例中，`myAnonType` 是一个匿名类型对象。这并不意味着它像 JavaScript 变量那样是动态类型的。它只是意味着类型定义将由编译器自动创建。例如，你只能获取和设置在初始化器中定义的属性。此示例在浏览器中生成以下消息：

```
Name: Kayak, Type: Watersports
```


C#编译器根据初始化器中参数的名称和类型生成类。两个具有相同属性名称和类型的匿名类型对象将被分配给同一个自动生成的类。这意味着我们可以创建匿名类型对象的数组，如清单 3-26 所示。

**清单 3-26**. 创建匿名类型对象的数组

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetMessage() {

var oddsAndEnds = new[] {
                new { Name = "Blue", Category = "Color"},
                new { Name = "Hat", Category = "Clothing"},
                new { Name = "Apple", Category = "Fruit"}
            };

StringBuilder result = new StringBuilder();
            foreach (var item in oddsAndEnds) {
                result.Append(item.Name).Append(" ");
            }

return result.ToString();
        }
    }
}
```

请注意，我们使用`var`来声明数组。我们必须这样做，因为我们没有像在常规类型数组中那样指定类型。尽管我们没有为这些对象中的任何一个定义类，但我们仍然可以枚举数组的内容，并从每个对象中读取`Name`属性的值。这一点很重要，因为如果没有这个特性，我们根本无法创建匿名类型对象的数组。或者更确切地说，我们可以创建数组，但无法对它们进行任何有用的操作。如果运行该示例，您将看到以下结果：

```
Blue Hat Apple
```

### 使用泛型类型

泛型类型是一个优雅的特性，允许您创建操作其他类型的类。要了解泛型类型为何如此有用，我们需要看看它解决的问题。首先，我们在示例项目中添加了一个名为`MyContainers.cs`的新类文件。您可以在清单 3-27 中看到此文件的内容。

**清单 3-27**. `MyContainers.cs`文件的内容

```
using System;

namespace LanguageFeatures {

public class StringContainer {
        public string Value { get; set; }

public bool HasValue {
            get { return Value != null; }
        }
    }
}
```

清单中显示的`StringContainer`类是一个操作其他类型（本例中为`string`类型）的类的示例。我们面临的第一个问题是，如果我们想要为不同的类型（例如`DateTime`）提供类似的功能，就必须创建第二个类。在清单 3-28 中，您可以看到我们如何在`MyContainer.cs`文件中添加了一个`DateTimeContainer`类。

**清单 3-28**. 将`DateTimeContainer`类添加到`MyContainers.cs`文件中

```
using System;

namespace LanguageFeatures {

public class StringContainer {
        public string Value { get; set; }

public bool HasValue {
            get { return Value != null;}
        }
    }

public class DateTimeContainer {
        public DateTime Value { get; set; }

public bool HasValue {
            get { return Value != null; }
        }
    }
}
```

您已经可以看到我们开始重复代码了——而且这还是在开始添加处理我们可能感兴趣的其他类型的类版本之前。像这样的重复代码很危险，因为它难以维护——总有一天我们需要更改`HasValue`属性的实现方式，并且必须将相同的更改应用于每一个特定类型的类。随着我们添加的特定类型类数量的增加，完全正确地完成此操作的几率会急剧下降。

在我们继续之前，我们只想向您展示如何使用`StringContainer`和`DateTimeContainer`类——不是因为它们有什么特别之处，而是因为这将使我们能够在以后演示不同的方法。在清单 3-29 中，您可以看到我们如何在`Default.aspx.cs`代码隐藏文件中使用`StringContainer`和`DateTimeContainer`类。

**清单 3-29**. 使用`StringContainer`和`DateTimeContainer`类

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;
using System.Threading.Tasks;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetMessage() {

StringContainer stringContainer = new StringContainer();
            stringContainer.Value = "Hello";

DateTimeContainer dtContainer = new DateTimeContainer();
            dtContainer.Value = DateTime.Now;

if (stringContainer.HasValue && dtContainer.HasValue) {
                return String.Format("Char: {0}, Year: {1}",
                    stringContainer.Value.ToCharArray().First(),
                    dtContainer.Value.Year);
            } else {
                return "No values";
            }
        }
    }
}
```

我们创建了一个`StringContainer`和一个`DateTimeContainer`，并为它们赋值。然后我们读取这些值，并对它们执行特定类型的操作——对于字符串，我们调用`ToCharArray`方法，并使用 LINQ 的`First`方法（我们将在本章后面解释）来获取第一个字符。对于`DateTime`对象，我们读取`Year`属性的值。运行该示例会在浏览器中产生以下消息：

```
Char: H, Year: 2012
```

#### 使用公共基类

在 C#支持泛型类型之前，解决代码重复问题的常用方法是创建一个操作公共基类的单一类，您感兴趣的所有类型都派生自该基类。对于我们的`string`和`DateTime`类型，公共类型将是`object`。您可以在清单 3-30 中看到我们如何遵循这种方法，该清单显示了我们在`MyContainers.cs`文件中用单个`BaseContainer`类替换了`StringContainer`和`DateTimeContainer`类。

**清单 3-30**. 操作公共基类

```
using System;

namespace LanguageFeatures {

public class BaseContainer {
        public object Value { get; set; }

public bool HasValue {
            get { return Value != null; }
        }
    }
}
```

这解决了我们的代码重复问题，但我们又产生了另一个问题。使用`BaseContainer`类需要我们跟踪它包含的对象类型，以便在调用特定类型的方法时能够转换`Value`属性。您可以在清单 3-31 中看到我们的意思，该清单显示了更新为使用`BaseContainer`类的`Default.aspx.cs`代码隐藏文件。

**清单 3-31**. 在`Default.aspx.cs`代码隐藏文件中使用`BaseContainer`类

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;
using System.Threading.Tasks;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetMessage() {

BaseContainer stringContainer = new BaseContainer();
            stringContainer.Value = "Hello";

BaseContainer dtContainer = new BaseContainer();
            dtContainer.Value = DateTime.Now;
```



```csharp
if (stringContainer.HasValue && dtContainer.HasValue) {
    return String.Format("Char: {0}, Year: {1}",
        ((string)stringContainer.Value).ToCharArray().First(),
        ((DateTime)dtContainer.Value).Year);
} else {
    return "No values";
}
```

清单 3-31 中的代码运行正常（并产生与之前相同的输出），但在清单 3-32 中，我们修改了 `Default.aspx.cs` 文件中的代码，以展示使用基类时常见的一个陷阱。

**清单 3-32**。误用基类型容器类

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;
using System.Threading.Tasks;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {

            BaseContainer stringContainer = new BaseContainer();
            stringContainer.Value = "Hello";
            return String.Format("Year: {1}", ((DateTime)stringContainer.Value).Year);
        }
    }
}
```

我们创建了一个 `BaseContainer` 来保存 `string` 值，但我们将 `Value` 属性强制转换为 `DateTime` 对象，以便读取 `Year` 属性，这会导致应用程序启动时引发 `System.InvalidCastException`。

这类问题无法被编译器检测到，只有通过彻底的运行时测试才能发现——这意味着错误可能在应用程序部署给用户之后才会显现。

#### 使用泛型

我们需要的是能够创建适用于一系列类型的类，并且让编译器能够检测潜在问题——这正是泛型的用武之地。在清单 3-33 中，你可以看到我们在 `MyContainers.cs` 文件中定义了一个新类，替换了现有代码。

**清单 3-33**。定义 `ValueContainer` 类

```csharp
using System;

namespace LanguageFeatures {

    public class ValueContainer<T> {
        public T Value { get; set; }

        public bool HasValue {
            get { return Value != null; }
        }
    }
}
```

这个类叫做 `ValueContainer<T>`。`<T>` 部分表示这个类有一个名为 `T` 的*泛型类型参数*。泛型类型参数告诉编译器，我们想要处理一个特定的类型，但还不知道具体是什么，因此用 `T` 来指代它。当我们将 `Value` 属性定义为 `T` 的实例时，就能看到这一点。`T` 并没有定义——它只是一个占位符。

![image](img/sq.jpg) **提示** 惯例是用单个字母 `T` 或带有 `T` 前缀的描述性名称（如 `TKey` 或 `TValue`）来指代泛型类型。

当我们实例化 `ValueContainer` 类时，会将泛型类型参数解析为特定类型。在清单 3-34 的 `Default.aspx.cs` 文件中，你可以看到我们是如何做到这一点的。

**清单 3-34**。实例化带有泛型类型参数的类

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;
using System.Threading.Tasks;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {
            ValueContainer<string> stringContainer = new ValueContainer<string>();
            stringContainer.Value = "Hello";
            return String.Format("Year: {1}", stringContainer.Value.Year);
        }
    }
}
```

当我们创建 `ValueContainer<T>` 类的实例时，我们在尖括号中用想要使用的类型替换 `T`。我们想要创建一个操作字符串对象的 `ValueContainer<T>` 实例，因此创建了一个 `ValueContainer<string>` 对象。

使用泛型类型参数意味着我们不必强制转换 `Value` 属性，并且它允许编译器检查我们的代码。在清单 3-34 中，我们创建了一个 `ValueContainer<string>`，但试图读取 `Value` 对象上的 `Year` 属性，就好像它是一个 `DateTime` 实例一样：

```csharp
...
return String.Format("Year: {1}", stringContainer.Value.Year );
...
```

当我们使用泛型类型参数时，我们为编译器提供了检查我们在类中使用类型方式所需的信息。例如，在图 3-2 中，你可以看到 Visual Studio 代码编辑器如何高亮显示代码错误中的 `Year` 属性。

![9781430242543_Fig03-02.jpg](img/9781430242543_Fig03-02.jpg)

**图 3-2**。使用泛型类型参数允许编译器检查类型使用情况

如果我们尝试通过选择 `Build` > `Build Solution` 来编译此代码，会看到一个编译器错误，提示 `string` 类型没有名为 `Year` 的属性。

为了完成本节，我们重写了清单 3-34 中 `Default.aspx.cs` 文件开头的代码，以使用我们的泛型类型类。你可以在清单 3-35 中看到修改后的代码。

**清单 3-35**。使用泛型类型类重写初始代码

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;
using System.Threading.Tasks;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected string GetMessage() {

            ValueContainer<string> stringContainer = new ValueContainer<string>();
            stringContainer.Value = "Hello";

            ValueContainer<DateTime> dtContainer = new ValueContainer<DateTime>();
            dtContainer.Value = DateTime.Now;

            if (stringContainer.HasValue && dtContainer.HasValue) {
                return String.Format("Char: {0}, Year: {1}",
                    stringContainer.Value.ToCharArray().First(),
                    dtContainer.Value.Year);
            } else {
                return "No values";
            }
        }
    }
}
```

通过使用泛型类型参数，我们解决了代码重复的问题，并巧妙地避免了运行时强制转换的风险。泛型语法的所有尖括号看起来有点笨拙（你会在本书后面看到一些定义具有多个泛型类型的类的示例，这些示例读起来更加笨拙），但在简洁性、可维护性和健壮性方面的好处使得这些努力是值得的。

### 显式实现接口

显式实现接口允许你创建一个单一的类，该类实现多个定义了相同方法签名的接口。在本节中，我们将 `MyInterfaces.cs` 文件添加到项目中，并用它来定义清单 3-36 中所示的两个接口。

**清单 3-36**。在 `MyInterfaces.cs` 文件中定义接口

```csharp
using System;

namespace LanguageFeatures {

    public interface IMonthProvider {
        string GetCurrent();
    }

    public interface IYearProvider {
        string GetCurrent();
    }
}
```



`IMonthProvider`和`IYearProvider`接口都定义了一个`GetCurrent`方法，该方法不接受任何参数并返回一个`string`结果。这两个接口都与时间单位相关。我们可能决定创建一个同时实现这两个方法的单一类，以便共享一些通用代码和功能。这就是显式接口实现发挥作用的地方。在清单 3-37 中，我们在`MyInterfaces.cs`文件中添加了一个`TimeProvider`类，该类实现了`IMonthProvider`和`IYearProvider`接口。

**清单 3-37**。使用显式接口实现

```
using System;

namespace LanguageFeatures {

public interface IMonthProvider {
        string GetCurrent();
    }

public interface IYearProvider {
        string GetCurrent();
    }

public class TimeProvider : IMonthProvider, IYearProvider {
        private DateTime now = DateTime.Now;

string IMonthProvider.GetCurrent() {
            return now.ToString("MMM");
        }

string IYearProvider.GetCurrent() {
            return now.Year.ToString();
        }
    }
}
```

术语“显式”源于我们为每个`GetCurrent`实现都添加了其所属接口的名称作为前缀，如下所示：

```
...
string IMonthProvider. GetCurrent() {
...
string IYearProvider. GetCurrent() {
...
```

通过这种方式，我们可以为来自不同接口的方法创建实现，而这些方法原本会相互冲突。这种方法的唯一缺点是，显式实现的方法只有在将实现类强制转换为其实现的某个接口类型时才能访问。为了说明这一点，我们修改了`Default.aspx.cs`代码隐藏文件中的代码，以使用`TimeProvider`，如清单 3-38 所示。

**清单 3-38**。使用显式实现的接口

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;
using System.Threading.Tasks;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetMessage() {

TimeProvider provider = new TimeProvider();
            IMonthProvider monthProvider = (IMonthProvider)provider;
            IYearProvider yearProvider = (IYearProvider)provider;

return string.Format("Month: {0}, Year {1}",
                monthProvider.GetCurrent(),
                yearProvider.GetCurrent());
        }
    }
}
```

我们创建了一个`TimeProvider`类的实例，然后将其强制转换为`IMonthProvider`和`IYearProvider`类型，以创建两个特定于接口的变量，我们使用这些变量来调用`GetCurrent`方法。你不需要强制转换实现类来创建变量——我们这样做是为了澄清发生了什么。当我们运行应用程序时，.NET 足够智能，能够知道需要哪个实现方法来满足对`GetCurrent`方法的每次调用，从而允许我们实现那些方法签名原本会相互冲突的接口。

### 执行语言集成查询

到目前为止，我们描述的所有特性在 LINQ 中都得到了很好的应用。我们热爱 LINQ。它是 .NET 中一个奇妙且异常引人注目的补充。如果你从未使用过 LINQ，那你一直错过了一个好东西。LINQ 是一种类似 SQL 的语法，用于查询类中的数据。假设我们有一个`Product`对象的集合，并且想要查找并显示价格最高的三个。如果没有 LINQ，我们最终会得到类似于清单 3-39 的代码。

**清单 3-39**。不使用 LINQ 进行查询

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;

namespace LanguageFeatures {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

}

protected string GetMessage() {
            Product[] products = {
                new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
                new Product {Name = "Lifejacket", Category = "Watersports",
                    Price = 48.95M},
                new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
                new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
            };

Product[] foundProducts = new Product[3];
            Array.Sort(products, (item1, item2) => {
                return Comparer<decimal>.Default.Compare(item1.Price, item2.Price);
            });
            Array.Copy(products, foundProducts, 3);

StringBuilder result = new StringBuilder();
            foreach (Product p in foundProducts) {
                result.AppendFormat("Price: {0} ", p.Price);
            }

return result.ToString();
        }
    }
}
```

使用 LINQ，我们可以显著简化查询过程，如清单 3-40 所示。

**清单 3-40**。使用 LINQ 查询数据

```
...
protected string GetMessage() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

var foundProducts = from match in products
                        orderby match.Price descending
                        select match.Price;

int count = 0;
    StringBuilder result = new StringBuilder();
    foreach (var price in foundProducts) {
        result.AppendFormat("Price: {0} ", price);
        if (++count == 3) {
            break;
        }
    }

return result.ToString();
}
...
```

使用 LINQ 要简洁得多。你可以看到以粗体显示的类似 SQL 的查询。我们按降序对`Product`对象进行排序，并使用`select`关键字仅返回`Price`属性值。这种 LINQ 风格被称为“查询语法”，这是开发人员在开始使用 LINQ 时感觉最舒适的一种。这个查询的一个小问题是，它为源查询中使用的数组中的每个`Product`返回一个值，因此我们需要对结果进行处理以获取前三个并打印出详细信息。

然而，如果我们愿意放弃查询语法的简洁性，我们可以从 LINQ 中获得更强大的功能。另一种选择是“点标记语法”或“点表示法”，它基于扩展方法。清单 3-41 展示了如何使用这种替代语法来处理我们的`Product`对象。

**清单 3-41**。使用 LINQ 点表示法

```
...
protected string GetMessage() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

var foundProducts = products.OrderByDescending(e => e.Price)
                        .Take(3)
                        .Select(e => e.Price);

StringBuilder result = new StringBuilder();
    foreach (var price in foundProducts) {
        result.AppendFormat("Price: {0} ", price);
    }

return result.ToString();
}
...
```



我们首先承认，这个以粗体显示的 LINQ 查询在视觉上不如使用查询语法的那个美观，但并非所有 LINQ 功能都有对应的查询语法关键字。对于严肃的 LINQ 编程，我们需要转而使用扩展方法。清单 3-41 中的每个 LINQ 扩展方法都应用于 `IEnumerable<T>`，并且也返回一个 `IEnumerable<T>`，这使我们能够将这些方法链接起来，形成复杂的查询。

![image](img/sq.jpg) **注意** 所有 LINQ 扩展方法都位于 `System.Linq` 命名空间中，你必须通过 `using` 语句将其引入作用域，然后才能进行查询。Visual Studio 会自动将此命名空间添加到代码隐藏类中，并使其可在代码块中使用。

`OrderByDescending` 方法会重新排列数据源中的项。在此例中，lambda 表达式返回我们想要用于比较的值。`Take` 方法从结果的前端返回指定数量的项（这是我们使用查询语法无法做到的）。`Select` 方法允许我们投影结果，指定我们想要的结果。在此例中，我们投影的是 `Price` 属性。

表 3-1 描述了最有用的 LINQ 扩展方法。我们在本书的其余部分都会使用 LINQ，当你遇到之前未接触过的扩展方法时，回头查阅此表可能会很有帮助。表 3-1 中显示的所有 LINQ 方法都作用于 `IEnumerable<T>`。

表 3-1. 一些有用的 LINQ 扩展方法

| 扩展方法 | 描述 | 延迟执行 |
| --- | --- | --- |
| **All** | 如果源数据中的所有项都匹配谓词，则返回 **true** | 否 |
| **Any** | 如果源数据中至少有一项匹配谓词，则返回 **true** | 否 |
| **Contains** | 如果数据源包含特定项或值，则返回 **true** | 否 |
| **Count** | 返回数据源中的项数 | 否 |
| **First** | 返回数据源中的第一项 | 否 |
| **FirstOrDefault** | 返回数据源中的第一项，如果没有项则返回默认值 | 否 |
| **Last** | 返回数据源中的最后一项 | 否 |
| **LastOrDefault** | 返回数据源中的最后一项，如果没有项则返回默认值 | 否 |
| **MaxMin** | 返回由 lambda 表达式指定的最大值或最小值 | 否 |
| **OrderByOrderByDescending** | 根据 lambda 表达式返回的值对源数据进行排序 | 是 |
| **Reverse** | 反转数据源中项的顺序 | 是 |
| **Select** | 从查询中投影结果 | 是 |
| **SelectMany** | 将每个数据项投影到一个项序列中，然后将所有生成的序列连接成一个序列 | 是 |
| **Single** | 返回数据源中的第一项，如果有多个匹配项则抛出异常 | 否 |
| **SingleOrDefault** | 返回数据源中的第一项，如果没有项则返回默认值，如果有多个匹配项则抛出异常 | 否 |
| **SkipSkipWhile** | 跳过指定数量的元素，或者在谓词匹配时跳过 | 是 |
| **Sum** | 对谓词选择的值求和 | 否 |
| **TakeTakeWhile** | 从数据源开头选择指定数量的元素，或者在谓词匹配时选择项 | 是 |
| **ToArrayToDictionaryToList** | 将数据源转换为数组或其他集合类型 | 否 |
| **Where** | 从数据源中筛选出不匹配谓词的项 | 是 |

### 理解延迟执行的 LINQ 查询

你会注意到表 3-1 包含一个标记为*延迟执行*的列。LINQ 查询中扩展方法的执行方式存在一个有趣的差异。仅包含延迟方法的查询在枚举结果中的项之前不会执行，如清单 3-42 所示。

**清单 3-42**. 在查询中使用延迟执行的 LINQ 扩展方法

```
...
protected string GetMessage() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

var foundProducts = products.OrderByDescending(e => e.Price)
                        .Take(3)
                        .Select(e => e.Price);

products[2] = new Product { Name = "Stadium", Price = 79600M };

StringBuilder result = new StringBuilder();
    foreach (var price in foundProducts) {
        result.AppendFormat("Price: {0} ", price);
    }

return result.ToString();
}
...
```

在定义 LINQ 查询和枚举结果之间，我们更改了 `products` 数组中的一项。此示例的输出如下：

```
Price: 79600 Price: 275 Price: 48.95
```

你可以看到，查询直到枚举结果时才被评估，因此我们所做的更改——将 `Stadium` 引入 `Product` 数组——反映在了输出中。

![image](img/sq.jpg) **提示** 延迟执行的 LINQ 扩展方法产生的一个有趣特性是，每次枚举结果时都会从头评估查询，这意味着你可以随着源数据的变化重复执行查询。

相比之下，使用任何非延迟执行的扩展方法都会导致 LINQ 查询立即执行。为了演示这一点，我们在查询中使用了 `Sum` 扩展方法，如清单 3-43 所示。

**清单 3-43**. 一个立即执行的 LINQ 查询

```
...
protected string GetMessage() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

var totalPrice = products.OrderByDescending(e => e.Price)
                        .Take(3)
                        .Select(e => e.Price)
                        .Sum(e => e);

products[2] = new Product { Name = "Stadium", Price = 79600M };

return String.Format("Total: {0}", totalPrice.ToString());
}
...
```

此示例使用了 `Sum` 方法，该方法不是延迟执行的，并产生以下结果：

```
Total: 358.90
```

你可以看到，价格高得多的 `Stadium` 项并未包含在总计中——这是因为 `Sum` 方法的结果在方法被调用时即被评估，而不是延迟到结果被使用时。

### LINQ 与 IQUERYABLE<T> 接口

LINQ 有多种变体，尽管使用方式几乎相同。其中一种变体是 LINQ to Objects，这也是我们在本章示例中一直使用的。LINQ to Objects 允许你查询驻留在内存中的 C# 对象。另一种变体是 LINQ to XML，它是一种非常方便且强大的创建、处理和查询 XML 内容的方式。并行 LINQ 是 LINQ to Objects 的超集，支持在多个处理器或核心上并发执行 LINQ 查询。



### LINQ to Entities 与异步方法

#### LINQ to Entities 简介

我们特别关注的是 LINQ to Entities，它允许对从实体框架获取的数据执行 LINQ 查询。实体框架是微软的 ORM 框架，属于更广泛的 ADO.NET 平台的一部分。ORM 允许你使用 C# 对象处理关系数据，这也是本书中用于访问数据库中存储数据的机制。你将在第 3 章中了解实体框架和 LINQ to Entities 的使用方法，但在介绍 LINQ 时，我们想先提一下 `IQueryable<T>` 接口。

`IQueryable<T>` 接口派生自 `IEnumerable<T>`，用于表示针对特定数据源执行的查询结果。在我们的示例中，这个数据源将是 SQL Server 数据库。无需直接使用 `IQueryable<T>`。LINQ 的一个优秀特性是，同一个查询可以在多种类型的数据源（对象、XML、数据库等）上执行。当你在后续章节的示例中看到我们使用 `IQueryable<T>` 时，是因为我们想明确表示正在处理来自数据库的数据。

### 使用异步方法

.NET 4.5 中 C# 的重大新增功能之一是处理*异步方法*方式的改进。异步方法在后台执行工作，并在工作完成时通知你，从而允许你的代码在后台工作期间处理其他事务。异步方法是消除代码瓶颈的重要工具，它们使应用程序能够利用多个处理器和处理器核心并行执行工作。

C# 和 .NET 对异步方法提供了出色的支持，但代码往往冗长。因此，不熟悉并行编程的开发人员常常会被不寻常的语法所困扰。我们将通过使用 `System.Net.Http.HttpClient` 类来演示这个问题，该类用于发起异步 HTTP 请求。包含 `System.Net.Http` 命名空间的程序集默认不会添加到 Web Forms 项目中。要允许此类编译，请从 Visual Studio 的 `Project` 菜单中选择 `Add Reference`，然后在 `Framework` 类别中找到并勾选 `System.Net.Http` 程序集，如图 3-3 所示。

![9781430242543_Fig03-03.jpg](img/9781430242543_Fig03-03.jpg)

图 3-3。将 `System.Net.Http` 程序集添加到示例项目

在清单 3-44 中，你可以看到一个名为 `GetPageLength` 的异步方法，我们在一个名为 `MyAsyncMethods` 的类中定义了它。

**清单 3-44**。一个简单的异步方法

```
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures {

public class MyAsyncMethods {

public static Task<long?> GetPageLength() {

HttpClient client = new HttpClient();

var httpTask = client.GetAsync(" http://apress.com ");

// 我们可以在等待 HTTP 请求完成时做其他事情

return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => {
                return antecedent.Result.Content.Headers.ContentLength;
            });
        }
    }
}
```

这是一个简单的方法，它使用 `System.Net.Http.HttpClient` 对象请求 Apress 主页的内容并返回其长度。我们高亮显示了该方法中容易引起混淆的部分，即一个*任务延续*的示例。

.NET 将异步完成的工作表示为 `Task`。Task 对象根据后台工作产生的结果进行强类型化。因此，当我们调用 `HttpClient.GetAsync` 方法时，返回的是一个 `Task<HttpResponseMessage>`。这告诉我们，请求将在后台执行，并且请求的结果将是一个 `HttpResponseMessage` 对象。

![image](img/sq.jpg) **提示** 当我们使用诸如*后台*这样的词语时，我们跳过了许多细节，以便突出对 ASP.NET 世界至关重要的关键点。总的来说，.NET 对异步方法和并行编程的支持非常出色，如果你想创建能够利用多核和多处理器硬件的高性能应用程序，我们鼓励你进一步学习相关知识。我们稍后会回到 Web Forms 的异步方法。如果你需要关于 C# 异步编程的更详细信息，请参阅 Adam 的 *Pro .NET Parallel Programming in C#*，该书也由 Apress 出版。

大多数程序员感到困惑的部分是*延续*，这是一种机制，用于指定后台任务完成时你想要发生的事情。在示例中，我们使用了 `ContinueWith` 方法来处理从 `HttpClient.GetAsync` 方法获得的 `HttpResponseMessage` 对象，我们通过一个 lambda 表达式来实现，该表达式返回从 Apress Web 服务器获取的内容的长度。请注意，我们使用了两次 `return` 关键字：

```
...
return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => {
    return antecedent.Result.Content.Headers. ContentLength ;
});
...
```

这就是让人头疼的部分。第一次使用 `return` 关键字指定我们返回一个 `Task<HttpResponseMessage>` 对象，当任务完成时，该对象将 `return` `ContentLength` 头的长度。`ContentLength` 头返回一个 `long?` 结果（一个可为 null 的 `long` 值），这意味着我们的 `GetPageLength` 方法的结果是 `Task<long?>`，如下所示：

```
...
public static Task<long?> GetPageLength() {
...
```

如果这让你感到困惑，请不要担心——即使这是一个非常简单的示例，感到困惑的也不止你一个人。复杂的异步操作可以使用 `ContinueWith` 方法将大量任务链接在一起，这会导致代码难以阅读且更难维护。

#### 应用 async 和 await 关键字

微软为 C# 引入了两个新关键字，专门用于简化异步方法的使用，例如 `HttpClient.GetAsync`。这两个新关键字是 `async` 和 `await`，你可以在清单 3-45 中看到我们如何使用它们来简化示例方法。

**清单 3-45**。使用 `async` 和 `await` 关键字

```
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures {

public class MyAsyncMethods {

public async static Task<long?> GetPageLength() {

HttpClient client = new HttpClient();

var httpMessage = await client.GetAsync(" http://apress.com ");

return httpMessage.Content.Headers.ContentLength;
        }
    }
}
```

我们在调用异步方法时使用了 `await` 关键字。这告诉 C# 编译器，我们想要等待 `GetAsync` 方法返回的 `Task` 的结果，然后继续执行同一方法中的其他语句。

应用 `await` 关键字意味着我们可以将 `GetAsync` 方法的结果视为常规方法的结果，并直接将返回的 `HttpResponseMessage` 对象赋值给一个变量。更棒的是，我们可以以常规方式使用 `return` 关键字来产生另一个方法的结果——在本例中，是 `ContentLength` 属性的值。这是一种看起来更自然的方法，也意味着我们不必担心 `ContinueWith` 方法和多次使用 `return` 关键字的问题。



### 使用 `async` 和 `await` 关键字

使用 `await` 关键字时，必须在方法签名中添加 `async` 关键字，正如我们在示例中所做的那样。方法的结果类型不会改变——我们的示例 `GetPageLength` 方法仍然返回 `Task<long?>`。这是因为 `await` 和 `async` 关键字是通过一些巧妙的编译器技巧实现的，允许我们使用更自然的语法，但不会改变它们所应用的方法内部的行为。调用我们 `GetPageLength` 方法的人仍然需要处理 `Task<long?>` 结果，因为仍然有一个后台操作生成一个可为空的 long 类型值——当然，该程序员也可以选择使用 `await` 和 `async` 关键字。

![image](img/sq.jpg) **注意** 您可能已经注意到，我们没有提供 Web Forms 示例供您测试 `async` 和 `await` 关键字。我们之所以没有这样做，是因为在 Web Forms 应用程序中使用异步方法需要特殊技术，并且在介绍异步 Web Forms 之前，我们需要向您提供一些额外的信息。

### 总结

在本章中，我们首先概述了高效的 Web Forms 程序员需要了解的关键 C# 语言特性。这些特性被整合到 LINQ 中，我们将在本书中用它来查询数据。正如我们所说，我们是 LINQ 的忠实粉丝，它在我们的 ASP.NET 应用程序中扮演着重要角色。我们还向您展示了新的 `async` 和 `await` 关键字，它们使处理异步方法变得更加容易——当我们向您展示如何在 Web Forms 中使用异步方法时，我们将再次讨论这个主题。在第 4 章中，我们将转向 jQuery，这是一个 JavaScript 库，可以简单轻松地操作浏览器中的 HTML 内容。

# 第 4 章

![image](img/frontdot.jpg)

# 使用 jQuery

过去，浏览器除了显示 HTML 之外几乎无能为力。因此，早期的 Web 应用程序依赖服务器端代码来响应用户交互和执行数据操作。Web 应用程序通过 HTML `form` 元素和浏览器向服务器发送数据的能力拼接在一起。

随着 Web 浏览器的发展，Web 应用程序的世界已经发生了变化。现代浏览器复杂而精密，并为客户端 JavaScript 编程提供了广泛的 API。如今，很少能找到完全由服务器端代码组成的 Web 应用程序，客户端技能对于创建一流的 Web 应用程序至关重要。

最常用的浏览器 API 是 DOM API，它允许操作*文档对象模型*（*DOM*）。对 DOM 的更改会反映在向用户显示的 HTML 中。因此，任何想要提供客户端功能的 Web 应用程序都会在某个时候使用 DOM API。不幸的是，DOM API 很难使用——它冗长且结构不佳，并且在不同浏览器之间存在一些令人遗憾的怪癖和实现差异。

使用 JavaScript DOM 操作库（作为 DOM API 的包装器）可以使其更易于使用。最流行的库之一叫做 jQuery，微软已将其用于 ASP.NET 框架。在本章中，我们将向您介绍 jQuery 的基本功能。

![image](img/sq.jpg) **注意** 我们不会深入讨论 jQuery，因为 jQuery 本身就是一个值得写一本书的主题。如果您想全面了解 jQuery（及其姊妹库 jQuery UI 和 jQuery Mobile），请参阅 Adam 的 *Pro jQuery* 一书（同样由 Apress 出版），或访问 `jquery.com` 网站。

### 创建示例项目

为了演示 jQuery，我们从 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `UsingjQuery` 的新 Visual Studio 项目。我们将使用 Web Form 生成 HTML，然后使用 jQuery 对其进行操作。对于本章中的大多数示例，我们可以使用简单的静态 HTML 文件，但我们想强调 Web Forms 和 jQuery 可以和谐共存的事实。我们向项目添加了一个名为 `Default.aspx` 的新 Web Form，您可以在清单 4-1 中看到该文件的内容。

***清单 4-1***。`Default.aspx` Web Form 的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="UsingjQuery.Default" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>Summits</title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <h2>Summits</h2>
    <table id="peaksTable">
        <thead><tr><th class="name">Name</th><th>Height (m)</th></tr></thead>
        <tbody id="tableBody">
            <tr><td class="name">Everest</td><td class="height">8848</td></tr>
            <tr><td class="name">Aconcagua</td><td class="height">6962</td></tr>
            <tr><td class="name">McKinley</td><td class="height">6194</td></tr>
            <tr><td class="name">Kilimanjaro</td><td class="height">5895</td></tr>
            <tr><td class="name">K2</td><td class="height">8611</td></tr>
        </tbody>
    </table>
    <input type="button" value="Delete" />
</body>
</html>
```

此 Web Form 中没有代码片段，因为我们将使用静态 HTML 开始演示基本的 jQuery 功能。我们没有对 Visual Studio 创建的 `Default.aspx.cs` 代码隐藏文件进行任何更改。

您会注意到，我们在 `Default.aspx` 文件中使用了一个 `link` 元素来导入名为 `Styles.css` 的 CSS 样式表，其内容如清单 4-2 所示。

***清单 4-2***。`Styles.css` 文件的内容

```
button {
    margin-top: 5px;
}

table, td, th {
    border: thin solid black; border-collapse: collapse; padding: 5px;
    background-color: lemonchiffon; text-align: left; margin: 10px 0;
}

.highlight {
    border: thick solid red;padding: 2px;
    background-color: lightgray; font-size: larger;
}
```

您可以通过从 Visual Studio 的 `Debug` 菜单中选择 `Start Debugging` 来查看我们的 HTML 和 CSS 在浏览器中的显示效果，如图 4-1 所示。

![9781430242543_Fig04-01.jpg](img/9781430242543_Fig04-01.jpg)

图 4-1。示例项目的 HTML 和 CSS 在浏览器中的显示效果

### 将 jQuery 添加到示例项目

Visual Studio 集成了 NuGet 包管理器，可以轻松下载和安装流行的包，包括 jQuery 等 JavaScript 库。NuGet 管理包之间的依赖关系，这使得升级到您所依赖的包的最新版本变得快速且轻松。

从 Visual Studio 的 `Project` 菜单中选择 `Manage NuGet Packages` 以显示 `NuGet` 窗口。在左侧窗格中选择 `Online` 类别，然后在窗口右上角的搜索框中输入 `jQuery`。NuGet 将列出 jQuery 以及许多名称中包含 jQuery 的包。找到主要的 jQuery 库，然后单击 `Install` 按钮，如图 4-2 所示。NuGet 将下载并安装最新版本的 jQuery 库。

![9781430242543_Fig04-02.jpg](img/9781430242543_Fig04-02.jpg)

图 4-2。使用 NuGet 将 jQuery 添加到项目



NuGet 安装会在项目中创建一个`Scripts`文件夹（这是 Web Forms 中存储 JavaScript 文件的约定），并将三个新文件添加到该文件夹中，如图 4-3 所示。由于 NuGet 会安装最新版本的 jQuery，因此你的项目中可能会看到不同的文件。

![9781430242543_Fig04-03.jpg](img/9781430242543_Fig04-03.jpg)

图 4-3. NuGet 为 jQuery 添加的文件夹和文件

`jquery-1.8.2.js`文件是 jQuery 库的调试版本——它包含人类可读的函数名和变量名，并且代码格式清晰，易于解读，这在调试客户端代码时非常重要。`jquery-1.8.2.min.js`文件是 jQuery 库的压缩版本，这是你在最终应用程序中部署的版本。压缩后的文件体积更小，但所有格式化和有意义的名称都被移除，这使得排查问题变得更加困难。

在本章中，我们将使用文件的调试版本，但在第 8 章中，我们将向你展示如何使用一个名为*bundles*的功能来优化 JavaScript 文件的使用，并自动在调试版本和压缩版本之间切换。第三个文件`jquery-1.8.2.intellisense.js`为 Visual Studio 提供了在 Web Form 文件中为 jQuery 函数执行自动补全所需的信息。我们稍后将展示其工作原理。

### 将 jQuery 添加到 Web Form

我们需要在`Default.aspx`文件中添加两个`script`元素来使用 jQuery。一个`script`元素导入 jQuery 库，另一个元素定义或导入我们利用 jQuery 的代码。在本章中，我们将使用`Scripts`文件夹中一个名为`Default.js`的独立脚本文件来定义我们的代码。你可以在清单 4-3 中看到由此产生的两个`script`元素。

***清单 4-3***. 向`Default.aspx`文件添加`script`元素

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="UsingjQuery.Default" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>Summits</title>
    <link rel="stylesheet" href="Styles.css" />
    <script src="/Scripts/jquery-1.8.2.js"></script>
    <script src="/Scripts/Default.js"></script>
</head>
<body>
    <h2>Summits</h2>
    <table id="peaksTable">
        <thead><tr><th>Name</th><th>Height (m)</th></tr></thead>
        <tbody>
            <tr><td class="name">Everest</td><td class="height">8848</td></tr>
            <tr><td class="name">Aconcagua</td><td class="height">6962</td></tr>
            <tr><td class="name">McKinley</td><td class="height">6194</td></tr>
            <tr><td class="name">Kilimanjaro</td><td class="height">5895</td></tr>
            <tr><td class="name">K2</td><td class="height">8611</td></tr>
        </tbody>
    </table>
</body>
</html>
```

我们通过右键单击`Scripts`文件夹并从弹出菜单中选择`Add` ![arrow](img/arrow.jpg) `JavaScript File`，将`Default.js`文件添加到项目中。我们将项目名称设置为`Default`，然后单击`OK`按钮创建文件。

![image](img/sq.jpg) **提示**  JavaScript 文件添加到 Web Form 的顺序很重要，就像编写静态 HTML 页面时一样。我们的`Default.js`文件将调用由 jQuery 定义的函数，这意味着我们必须确保`jquery-1.8.2.js`的`script`元素出现在`Default.js`的`script`元素之前。

首先，我们只在 JavaScript 文件中添加了一行代码，如清单 4-4 所示。

***清单 4-4***. `/Scripts/Default.js`文件的初始内容

```
/// <reference path="jquery-1.8.2.js" />
```

我们通过将`Scripts`文件夹中的`jquery-1.8.2.js`项拖放到`Default.js`文件的代码编辑器上创建了这一行。`reference`元素允许 Visual Studio 为 jQuery 代码提供代码补全支持。它被自动注释掉，因为它不是有效的 JavaScript（然而，Visual Studio 会找到并处理它，即使它被注释掉了）。

### jQuery 入门

在接下来的章节中，我们将向你展示 jQuery 的基础知识。正如我们之前解释的，我们无法在一章中完整地介绍 jQuery，但我们可以让你达到能够对 HTML 文档中的内容执行简单操作的程度，并且至关重要的是，能够理解本书其余部分的示例。

jQuery 功能是通过一个名为`jQuery`的 JavaScript 函数访问的，但很少看到实际使用`jQuery`函数。这是因为该函数有一个简写名称，即美元符号（`$`）。当你看到以`$`开头的 JavaScript 代码时，你就知道你在看 jQuery 代码。

![image](img/sq.jpg) **注意** 我们稍微概括了一下——还有其他 DOM 操作库，其中一些也使用`$`。对名为`$`的 JavaScript 函数的调用可能表示另一个库的代码，但鉴于 jQuery 已经变得如此流行，这种情况越来越不可能。

#### 等待 DOM

当你在浏览器中处理 HTML 文档的内容时，你需要确保在开始进行更改之前所有元素都已加载。这一点尤其重要，因为正如你将看到的，jQuery 的核心是使用 CSS 选择器在文档中查找元素。如果在浏览器成功加载并处理整个 HTML 文档之前应用这些选择器，你会得到意想不到的结果，因为你要查找的部分或全部元素将不可用。

有两种方法可以确保你的 jQuery 代码在 DOM 完全处理之前不会执行。第一种方法是将`script`元素放在 HTML 文档的`body`部分的末尾，这样它们就是浏览器最后处理的元素。第二种方法，也是我们使用的方法，是使用 jQuery 的`ready`函数，如清单 4-5 所示。

***清单 4-5***. 使用 jQuery 的`ready`函数等待 DOM

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    // . . .code will go here . . .
});
```

你会在网上遇到的几乎每个 jQuery 示例或演示中看到`ready`函数。我们传递给`$`函数的`document`对象是浏览器用来表示 HTML 文档的标准 DOM API 对象。我们在`$`函数返回的结果上调用`ready`函数，将我们希望在 DOM 就绪时执行的函数作为唯一参数传递。当浏览器处理完文档中的所有元素时，`ready`函数会执行我们作为参数提供的函数。

![image](img/sq.jpg) **提示** 描述 JavaScript 的问题在于，我们很快就会写出包含大量*函数*一词引用的句子，以至于很难理解发生了什么。清单中代码的最终结果是，只有当浏览器处理完 HTML 文档中的所有元素时，任何替换我们`code will go here`注释的语句才会被执行。

#### 理解 jQuery 语句

jQuery 语句通常由两部分组成。第一部分选择你想要处理的元素，第二部分对这些元素执行操作。在清单 4-6 中，我们在`Default.js`文件中添加了一个相当典型的 jQuery 语句。

***清单 4-6***. 使用 jQuery 选择器



```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $('th').addClass("highlight");
});
```

jQuery 使用 CSS 选择器来定位元素，因此清单 4-6 中的语句首先使用 `$` 函数选择文档中所有的 `th` 元素。`$` 函数返回一个匹配对象的集合，你可以对这些对象执行操作，通常是通过调用其他 jQuery 函数来实现。在清单中，我们调用了 `addClass` 函数，该函数会修改集合中所有元素的 `class` 属性，以添加指定的类（本例中为 `highlight`）。

以下是我们的 Web Form 发送给浏览器的 `th` 元素：

```
. . .
<tr><th>Name</th><th>Height (m)</th></tr>
. . .
```

以下是 jQuery 代码执行后的相同元素：

```
. . .
<tr><thclass="highlight">Name</th><thclass="highlight">Height (m)</th></tr>
. . .
```

我们的 jQuery 语句对 HTML 文档中的所有 `th` 元素进行操作。jQuery 使用浏览器定义的 DOM API 来修改用于向用户显示内容的 HTML 文档表示。这意味着当我们使用 jQuery 对元素执行操作时，更改会立即显示给用户，你可以在图 4-4 中看到将 `highlight` 类添加到 `th` 元素的效果。

![9781430242543_Fig04-04.jpg](img/9781430242543_Fig04-04.jpg)

图 4-4. 将 `highlight` 类应用于文档中 `th` 元素的效果

图中显示的视觉变化源于我们在清单 4-2 的 `Styles.css` 文件中定义了一个名为 `highlight` 的 CSS 样式。通过向 `th` 元素添加一个类，我们改变了浏览器向用户显示这些元素的方式。我们不想过多强调这一点，但重要的是要理解 jQuery 并没有施展什么魔法——它只是为标准的浏览器 API 提供了一个便捷的封装，使其更易于使用。

![image](img/sq.jpg) **注意**   jQuery 所做的更改仅限于浏览器内部，不会对从 Web Form 生成的 HTML 产生任何影响。jQuery 用于在 Web Form 发送的内容到达浏览器后对其进行微调。尽管 Web Form 将 jQuery 语句发送给了浏览器，但实际执行这些语句并响应更改的是浏览器本身。

### 选择元素

jQuery 的一个优秀特性是我们可以使用 CSS 选择器来指定要操作的元素。这意味着，如果你已经掌握了 CSS 知识，那么在掌握 jQuery 的道路上就能走得很远。如果你对 CSS 不够熟悉，选择器可能会让你感到困惑，因此我们将在本节中提供一个快速总结，描述不同的 CSS 选择器样式。

![image](img/sq.jpg) **注意**   在较新版本的 DOM API 中，你也可以使用 CSS 选择器来选择元素，但方式不够灵活和友好。jQuery 的另一个优秀特性是，如果可用，它会出于性能原因使用原生的 DOM API 实现，否则会使用 JavaScript 来定位元素，以支持旧版浏览器。

#### 按类型、类或 ID 选择元素

最简单的选择器是指定你想要元素的类型、元素的类（即所有具有给定 `class` 属性值的元素），或者通过元素的 `id` 属性值来指定单个元素。表 4-1 展示了四种基本选择器。

表 4-1. 基于类型、类或 ID 选择元素

| 选择器 | 描述 |
| --- | --- |
| `$('*')` | 选择文档中的所有元素 |
| `$('.myclass')` | 选择所有被分配了 CSS 类 `myclass` 的元素 |
| `$('element')` | 选择所有类型为 `element` 的元素 |
| `$('#myid')` | 选择 ID 为 `myid` 的元素 |

jQuery 选择器是*贪婪的*，这意味着它们会尽可能多地选择 HTML DOM 中的元素。一个例外是 `$('#id')` 选择器，它选择具有指定 `id` 属性值的元素。我们在清单 4-6 中使用的选择器就是按类型选择元素的一个例子（我们匹配了文档中所有的 `th` 元素）。

![image](img/sq.jpg) **提示**   元素 `id` 值在 HTML 中应该是唯一的，尽管 Web 应用程序中一个常见的错误是从数据对象生成重复的 ID 值。当这种情况发生时，你通常可以预期得到第一个具有指定 `id` 值的元素，但你不应依赖这种行为，因为它取决于用户浏览器的行为。在使用 Web Form 时，ASP.NET 框架会为元素生成 ID 值——我们将在第 3 部分中展示如何处理这种情况。

#### 使用关系和并集选择元素

我们可以根据元素与其他元素的关系来选择元素，或者组合选择器来创建并集。表 4-2 给出了此类中五种选择器的示例。

表 4-2. 基于关系和并集选择元素

| 选择器 | 描述 |
| --- | --- |
| `$('tr td')` | 匹配作为 `tr` 元素后代的 `td` 元素 |
| `$('tr > td')` | 匹配作为 `tr` 元素直接后代的 `td` 元素 |
| `$('h2 + table')` | 匹配紧跟在 `h2` 元素之后的 `table` 元素 |
| `$('tr ∼ td')` | 匹配跟在 `h2` 元素之后的 `table` 元素（不一定是紧接的） |
| `$('tr, td')` | 匹配 `tr` 和 `td` 元素 |

`+` 和 `∼` 修饰符经常引起混淆，因为它们涉及兄弟元素，而大多数程序员习惯于使用 CSS 来指定祖先/后代关系。清单 4-7 展示了一个选择直接兄弟元素的语句。

**清单 4-7**. 选择直接兄弟元素

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $('td + td').addClass("highlight");
});
```

我们选择了作为其他 `td` 元素直接兄弟的 `td` 元素。这看起来可能有点奇怪，但它有助于展示此类选择器的几个关键点。你可以在图 4-5 中看到结果代码。

![9781430242543_Fig04-05.jpg](img/9781430242543_Fig04-05.jpg)

图 4-5. 选择后续兄弟元素

你可以看到，只有表格中的第二列被高亮显示了。这是因为 CSS 选择器只会选择*后续*兄弟元素，而不会选择前面的兄弟元素。就像无法选择元素的祖先一样，选择器也没有提供选择*前面*兄弟元素的机制。

![image](img/sq.jpg) **提示**   jQuery 提供了一组函数，允许你导航 DOM，这些函数超越了 CSS 选择器的能力。我们将在本章后面展示其中一些函数。

#### 使用属性选择元素

除了基本选择器之外，还有*属性选择器*。顾名思义，这些选择器基于属性及其值进行操作。表 4-3 描述了属性选择器。

表 4-3. jQuery 属性选择器



| 选择器 | 描述 |
| --- | --- |
| `$('[attr]')` | 选择包含名为 `attr` 属性的元素，无论该属性的值是什么 |
| `$('[attr]="val"')` | 选择 `attr` 属性值为 `val` 的元素 |
| `$('[attr]!="val"')` | 选择 `attr` 属性值*不*为 `val` 的元素 |
| `$('[attr]^="val"')` | 选择 `attr` 属性值以 `val` 开头的元素 |
| `$('[attr]∼="val"')` | 选择 `attr` 属性值包含 `val` 的元素 |
| `$('[attr]$="val"')` | 选择 `attr` 属性值以 `val` 结尾的元素 |
| `$('[attr]&#124;="val"')` | 选择 `attr` 属性值为 `val`，或以 `val` 开头后跟连字符（`val-`）的元素 |

我们可以同时应用多个属性选择器，此时只会选择满足所有条件的元素。代码清单 4-8 包含了一个示例。

**代码清单 4-8**. 组合属性选择器

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $('[type][value="Delete"]').addClass("highlight");
});
```

此语句中的选择器匹配那些拥有 `type` 属性（任意值）且 `value` 属性值为 `Delete` 的元素。在我们的示例中，只有一个元素被选中，即 `Delete` 按钮，如图 4-6 所示。

![9781430242543_Fig04-06.jpg](img/9781430242543_Fig04-06.jpg)

图 4-6. 通过组合属性选择元素

### 使用过滤器选择元素

除了选择器，jQuery 还支持*过滤器*，这是一种缩小所选元素范围的便捷方法。部分过滤器源自 CSS，但也有一些是 jQuery 特有的。在表 4-4 中，我们描述了基本过滤器。

表 4-4. jQuery 基本过滤器

| 过滤器 | 描述 |
| --- | --- |
| `:eq(n)` | 使用从零开始的索引，选择集合中的第 `n` 个元素 |
| `:even:odd` | 选择偶数或奇数位置的元素 |
| `:first:last` | 选择第一个或最后一个元素 |
| `:gt(n):lt(n)` | 选择相对于其兄弟元素索引大于或小于 `n` 的所有元素 |
| `:header` | 选择所有标题元素（`h1`、`h2` 等） |
| `:not(` *选择器*`)` | 选择所有不匹配该选择器的元素 |

关于这些过滤器，需要理解的重要一点是，它们是在元素被选中之后才应用的。为了说明这一点，我们在 `Default.js` 文件中添加了一个使用过滤器的选择器，如代码清单 4-9 所示。

**代码清单 4-9**. 在选择器中使用过滤器

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $('tr:eq(1)').addClass("highlight");
});
```

此选择器匹配所有 `tr` 元素，并过滤出集合中位置为 1 的那个元素。元素按照它们在文档中出现的顺序被选中，这意味着我们选中了文档中出现的第二个 `tr` 元素（因为 `eq` 过滤器使用从零开始的索引）。你可以在图 4-7 中看到结果。

![9781430242543_Fig04-07.jpg](img/9781430242543_Fig04-07.jpg)

图 4-7. 在选中元素时使用过滤器

### 使用内容过滤器

jQuery 支持一组*内容过滤器*，如表 4-5 所述。这些过滤器专注于元素的内容，包括文本和其他元素。

表 4-5. jQuery 内容过滤器

| 过滤器 | 描述 |
| --- | --- |
| `:contains('text')` | 选择包含 `text` 或其子元素包含 `text` 的元素 |
| `:has('selector')` | 选择至少有一个子元素匹配 `selector` 的元素 |
| `:empty` | 选择没有子元素的元素 |
| `:parent` | 选择至少有一个其他元素的元素 |
| `:first-child` | 选择作为其父元素第一个子元素的元素 |
| `:last-child` | 选择作为其父元素最后一个子元素的元素 |
| `:nth-child(n)` | 使用从一开始的索引，选择作为其父元素第 `n` 个子元素的元素 |
| `:only-child` | 选择作为其父元素唯一子元素的元素 |

为了保持与 CSS 惯例的兼容性，`nth-child` 过滤器是从一开始的。换句话说，如果你想选择作为其父元素第一个子元素的元素，请使用 `:nth-child(1)`，而不是 `:nth-child(0)`。在代码清单 4-10 中，你可以看到我们如何组合过滤器，根据元素的类型、其包含的子元素类型以及这些子元素的内容来选择元素。

**代码清单 4-10**. 组合内容过滤器

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $('tr:has(td:contains("Kili"))').addClass("highlight");
});
```

在这个示例中，我们选择包含 `td` 元素且这些 `td` 元素的文本包含 `Kili` 的 `tr` 元素。你可以在图 4-8 中看到结果。

![9781430242543_Fig04-08.jpg](img/9781430242543_Fig04-08.jpg)

图 4-8. 组合内容过滤器以选择元素

### 使用表单过滤器

我们要介绍的最后一组过滤器是*表单过滤器*，它们对于选择与 HTML 表单相关的元素非常方便。表 4-6 描述了这些元素。

表 4-6. jQuery 表单过滤器

| 过滤器 | 描述 |
| --- | --- |
| `:button` | 选择 `button` 元素以及 `type` 为 `button` 的 `input` 元素 |
| `:checkbox` | 选择复选框 |
| `:checked` | 选择被选中的复选框和单选按钮元素 |
| `:disabled:enabled` | 分别选择被禁用或启用的元素 |
| `:input` | 选择 `input` 元素 |
| `:password` | 选择密码输入框元素 |
| `:radio` | 选择单选按钮 |
| `:reset` | 选择 `type` 为 `reset` 的 `input` 元素 |
| `:selected` | 选择被选中的 `option` 元素 |
| `:submit` | 选择 `type` 为 `submit` 的 `input` 元素 |
| `:text` | 选择 `type` 为 `text` 的 `input` 元素 |

你可以使用过滤器而不将其附加到基本选择器上。在使用表单过滤器时，我们经常这样做，以便用最简洁的选择器获得最广泛的匹配。请考虑代码清单 4-11 中的示例。

**代码清单 4-11**. 使用未附加到基本选择器的过滤器

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $(':button').addClass("highlight");
});
```

当单独使用时，此过滤器将匹配 `button` 元素以及 `type` 属性为 `button` 的 `input` 元素，对于如此简洁的选择器来说，这是一个相当广泛的选择范围。

### 使用 jQuery 函数

一旦我们选择了要操作的元素，jQuery 提供了大量的函数，我们可以用它们来对这些元素执行操作。到目前为止，我们向你展示的唯一函数是 `addClass`，它是用于管理 CSS 样式应用于元素的一组函数之一。你可以在表 4-7 中看到此类别中的其他函数。

表 4-7. jQuery CSS 函数



| 函数 | 描述 |
| --- | --- |
| `addClass('myClass')` | 向所选元素的 `class` 属性添加指定的类名 |
| `hasClass('myClass')` | 如果任一选中元素已被分配了指定的类，则返回 `true` |
| `removeClass('myClass')` | 从所选元素的 `class` 属性中移除指定的类名 |
| `toggleClass('myClass')` | 若指定类不存在则添加，否则移除 |
| `css('property', 'value')` | 向所选元素的 style 属性添加指定的属性和值 |
| `css('property')` | 返回第一个匹配元素中指定属性的值 |

请注意，除一个函数外，所有这些函数都作用于选中集合中的所有元素。唯一的例外是当你仅使用一个参数调用 `css` 函数时——在这种情况下，会从第一个选中的元素返回指定 CSS 属性的值。

根据经验法则，影响所有选中元素的函数会返回这些相同的元素，以便你可以将函数调用链式连接。你可以在清单 4-12 中看到我们如何使用表中的一些函数来实现这一点。

**清单 4-12**。链式调用 jQuery 函数

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $('td').addClass("highlight").css("color", "blue");
});
```

我们选中文档中所有的 `td` 元素，并调用 `addClass` 函数来应用 `highlight` 类。`addClass` 函数返回的结果与我们使用 `$` 函数选中的元素集合相同。这使我们能够链式调用 `css` 函数来设置 CSS 的 `color` 属性。你可以在图 4-9 中看到结果。

![9781430242543_Fig04-09.jpg](img/9781430242543_Fig04-09.jpg)

图 4-9。链式调用函数

### 使用 DOM 导航函数

jQuery 提供了一组函数，允许在文档中的元素之间灵活导航。可用的函数非常多——多到无法在本章中一一列举——因此我们在表 4-8 中描述了我们最常使用的函数。

表 4-8。精选的 jQuery DOM 导航函数

| 函数 | 描述 |
| --- | --- |
| `children()` | 获取所选元素的子元素 |
| `closest('selector')` | 遍历每个选中元素的祖先，找到第一个与指定选择器匹配的元素实例 |
| `filter('selector')` | 将选中元素缩减为与指定选择器匹配的那些元素 |
| `first('selector')` | 遍历选中元素的后代，定位所有与指定选择器匹配的元素 |
| `next()` | 获取紧跟在所选元素之后的同级元素 |
| `prev()` | 获取紧跟在所选元素之前的同级元素 |
| `parent()` | 返回所选元素的直接父元素 |
| `sibilings()` | 返回所选元素的同级元素 |

理解这些函数的关键在于，它们会应用于每个选中的元素。为了说明这一点，我们定义了清单 4-13 中所示的语句。

**清单 4-13**。使用 DOM 导航函数

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {
    $('table').find("td[class]").parent().filter(":odd").addClass("highlight");
});
```

你可以看到我们如何通过链式调用函数来获得所需的效果。在这个例子中，我们选中了 `table` 元素，然后查找所有具有 `class` 属性的后代 `td` 元素。我们使用 `odd` 过滤器仅选中我们选中的奇数编号元素，并调用 `addClass` 函数来应用我们的 CSS 类。这是一个略显牵强的例子，用于展示我们如何在 DOM 中移动，但你可以在图 4-10 中看到结果。

![9781430242543_Fig04-10.jpg](img/9781430242543_Fig04-10.jpg)

图 4-10。使用导航函数

### 使用 DOM 操作函数

用于操作 DOM 的 jQuery 函数非常全面，本章只能浅尝辄止。我们可以添加、移除和更改 DOM 元素，甚至可以将元素从 DOM 的一个部分移动到另一个部分。在表 4-9 中，你可以看到我们最常使用的函数。

表 4-9。精选的 jQuery DOM 操作函数

| 函数 | 描述 |
| --- | --- |
| `before('new')after('new')` | 在所选元素之前或之后插入元素 `new` |
| `insertBefore()insertAfter()` | 与 `before` 和 `after` 类似，但新元素和选择器的顺序相反，并且这些函数返回新创建的元素 |
| `prepend('new')append('new')` | 在所选元素内部插入元素 `new`，作为第一个或最后一个子元素 |
| `prependTo()appendTo()` | 与 `prepend` 和 `append` 类似，但新元素和选择器的顺序相反，并且这些函数返回新创建的元素 |
| `empty()` | 移除所选元素的所有子元素 |
| `remove()` | 从 DOM 中移除所选元素 |
| `attr('name', 'val')` | 在所选元素上将属性 `name` 设置为值 `val`；如果属性不存在则创建该属性 |
| `removeAttr('name')` | 从所选元素中移除属性 `name` |

在清单 4-14 中，你可以看到我们如何使用 DOM 操作函数向 `table` 元素添加一个新列，允许用户通过单选按钮选择其中一行。（我们将在本章后面响应点击 `Delete` 按钮时使用这些单选按钮。）

**清单 4-14**。使用 DOM 操作函数

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {

$('tr').prepend("<td></td>");
    $('<input name="delete" type="radio"/>').prependTo('tbody td:first-child')
        .first().attr("checked", true);
});
```

这个例子中有两个 jQuery 语句。第一个语句选中文档中所有的 `tr` 元素，并使用 `prepend` 函数为每个 `tr` 元素插入一个空的 `td` 元素作为第一个子元素。

第二个语句使用 `prependTo` 函数，将一个新的单选按钮插入到那些作为其父元素第一个子元素且是 `tbody` 元素后代的 `td` 元素中——这指的是我们刚刚创建的 `td` 元素的一个子集，排除了我们在表头中添加的那个。

`prependTo` 函数的结果是已添加到文档中的元素集合。我们利用这一点来调用 `first` 函数（当不使用选择器时，它会匹配集合中的第一个元素，无论它是什么），然后调用 `attr` 函数将 `checked` 属性设置为 `true`。

最终结果是，我们在整个表格中添加了一个新的 `td` 元素列，并在位于表格主体中的那些新单元格中插入了单选按钮，同时确保第一个单选按钮被选中。你可以在图 4-11 中看到结果。



![image](img/sq.jpg) **提示** 我们发现，使用 jQuery 最吸引人的一点在于，你可以通过多种不同的方式来实现相同的结果。如果你不喜欢上一个示例中的方法，可以使用不同的选择和函数序列来代替。随着你对 jQuery 越来越熟悉，你会开始建立自己的使用模式。

![9781430242543_Fig04-11.jpg](img/9781430242543_Fig04-11.jpg)

图 4-11. 向 DOM 中插入元素

### 使用 jQuery 事件

jQuery 库包含一个出色的事件处理系统，它支持所有底层的 JavaScript 事件，但使其更易于使用、在浏览器间保持一致，并且与选择器兼容。清单 4-15 包含一个演示，该演示依赖于我们在上一节中添加的单选按钮。

***清单 4-15***. 使用 jQuery 处理 JavaScript 事件

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {

$('tr').prepend("<td></td>");
    $('<input name="delete" type="radio"/>').prependTo('tbody td:first-child')
        .first().attr("checked", true);

$(':button').bind("click", function (e) {
        $(':radio:checked').closest('tr').remove();
        $(':radio').first().attr("checked", true);
    });
});
```

`bind` 函数接受两个参数——我们想要处理的事件的名称，以及事件发生时将要执行的函数。我们在一个 jQuery 集合上调用 `bind` 函数，其效果是在所有选中的元素上设置事件处理程序。

在示例中，我们使用 `bind` 函数来监听所有与 `:button` 过滤器匹配的元素的 `click` 事件。在我们的处理函数中，我们选中已勾选的单选按钮，使用 `closest` 函数找到最近的 `tr` 祖先元素，并调用 `remove` 函数从表格中移除该行。其效果是，点击 `Delete` 按钮会移除其单选按钮被选中的那一行。删除该行后，我们找到文档中的第一个单选按钮，并将其 `checked` 属性设置为 `true`，这样后续的按钮点击将删除表格中的第一行。你可以在图 4-12 中看到按钮点击的结果。

![9781430242543_Fig04-12.jpg](img/9781430242543_Fig04-12.jpg)

图 4-12. 使用 `bind` 函数响应事件

除了 `bind` 函数之外，jQuery 还定义了许多可用于为特定函数设置事件处理程序的函数。这类函数有很多，但在表 4-10 中，我们列出了我们认为最有用的那些。

表 4-10. 精选的 jQuery 事件处理函数

| 函数 | 描述 |
| --- | --- |
| `click` | 对应于 `click` 事件，当用户按下并释放鼠标时触发 |
| `dblclick` | 对应于 `dblclick` 事件，当用户快速连续两次按下并释放鼠标时触发 |
| `mouseenter` | 对应于 `mouseenter` 事件，当鼠标进入元素所占用的屏幕区域时触发 |
| `mouseleave` | 对应于 `mouseleave` 事件，当鼠标离开元素所占用的屏幕区域时触发 |
| `change` | 对应于 `change` 事件，当元素的值发生变化时触发 |
| `select` | 对应于 `select` 事件，当用户选择元素值时触发 |
| `submit` | 对应于 `submit` 事件，当用户提交 `form` 时触发 |

我们可以重写示例，使用 `click` 函数代替 `bind`，如清单 4-16 所示。

***清单 4-16***. 用 `click` 替换 `bind` 函数

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {

$('tr').prepend("<td></td>");
    $('<input name="delete" type="radio"/>').prependTo('tbody td:first-child')
        .first().attr("checked", true);

$(':button').click(function (e) {
        $(':radio:checked').closest('tr').remove();
        $(':radio').first().attr("checked", true);
    });
});
```

请注意，`click` 的参数是我们在事件触发时希望执行的函数。功能或行为上没有变化，但我们喜欢使用特定于事件的函数，因为当我们使用 `bind` 函数时，有时会拼错事件名称——这一点直到我们测试应用程序并与元素交互时没有得到预期的响应时才会意识到。

### 使用 JSON 数据

JavaScript 对象表示法（JSON）格式已成为在 Web 应用程序的客户端和服务器组件之间发送数据的主要机制。它比 XML 更简洁且更易于处理，而 XML 近年来已不再受欢迎。例如，以下是一个对象数组的 JSON 表示，这些对象描述了我们在浏览器中显示的数据：

```
[{"Name":"Everest","Height":8848},{"Name":"Aconcagua","Height":6962},
 {"Name":"McKinley","Height":6194},{"Name":"Kilimanjaro","Height":5895},
 {"Name":"K2","Height":8611}]
```

每个对象都有一个 `Name` 和 `Height` 属性，整体数据格式与 JavaScript 代码非常相似。但需要明确的是，JSON 数据是 JavaScript 对象的字符串表示形式，我们必须解析该字符串才能创建我们可以操作的对象。

处理 JSON 数据在 Web 应用程序开发中非常重要，因为它允许你利用 Ajax 请求来使用 Web 服务——我们将在第 4 部分中回到这个主题。在本章中，我们将向你展示如何处理嵌入在 JavaScript 文件中的静态 JSON 字符串，并使用它在 DOM 中生成元素，至于如何动态获取此类数据的细节，我们将在本书后面部分介绍。

在清单 4-17 中，你可以看到我们已经从 `Default.aspx` 文件中移除了包含数据的表格元素。

***清单 4-17***. 移除 HTML 数据元素

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="UsingjQuery.Default" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>Summits</title>
    <link rel="stylesheet" href="Styles.css" />
    <script src="/Scripts/jquery-1.8.2.js"></script>
    <script src="/Scripts/Default.js"></script>
</head>
<body>
    <h2>Summits</h2>
    <table id="peaksTable">
        <thead><tr><th class="name">Name</th><th>Height (m)</th></tr></thead>
        <tbody id="tableBody"></tbody>
    </table>
    <input type="button" value="Delete" />
</body>
</html>
```

在清单 4-18 中，你可以看到我们如何向 `Default.js` 文件添加了一个 JSON 字符串，并使用它来创建用于填充表格的 JavaScript 对象。

***清单 4-18***. 在 `Default.js` 文件中使用 JSON 数据

```
/// <reference path="jquery-1.8.2.js" />
$(document).ready(function () {

var jsonString = '[{"Name":"Everest","Height":8848},'
        + '{"Name":"Aconcagua","Height":6962},{"Name":"McKinley","Height":6194},'
        + '{"Name":"Kilimanjaro","Height":5895},{"Name":"K2","Height":8611}]';

var dataObjects = $.parseJSON(jsonString);

var targetElem = $('#tableBody');
```


```javascript
for (var i = 0; i < dataObjects.length; i++) {
    targetElem.append('<tr><td class="name">'
        + dataObjects[i].Name + '</td><td class="height">'
        + dataObjects[i].Height + '</td></tr>');
}
$('tr').prepend("<td></td>");
$('<input name="delete" type="radio"/>').prependTo('tbody td:first-child')
    .first().attr("checked", true);

$(':button').click(function (e) {
    $(':radio:checked').closest('tr').remove();
    $(':radio').first().attr("checked", true);
});
});
```

我们使用 jQuery 工具函数 `$.parseJSON` 将 JSON 字符串转换为 JavaScript 对象数组，并使用 `for` 循环为每个对象在表格体中生成一行。为了简洁起见，我们保留了示例中的其他语句，尽管本可以将单选按钮的添加合并到 `for` 循环中。

![image](img/sq.jpg) **注意** 我们通过拼接字符串和属性值来创建添加到表格中的 HTML。这对于像这样的简单示例来说没问题，但会导致代码难以阅读和维护。更好的方法是使用模板系统，它可以重用 HTML 块作为从数据值生成元素的基础。有许多模板系统可供选择——我们喜欢 Knockout 库（`knockoutjs.com`）中包含的模板，或者微软几年前开发并可从 `http://api.jquery.com/category/plugins/templates` 获取的模板。微软的库已不再受支持（与 jQuery 团队存在一些未明确的分歧），但代码仍然有效，且该库使用简单。

解析 JSON 字符串并处理对象的结果如图 4-13 所示，与我们在本章开头 Web 表单中静态定义的 HTML 相同。当数据从服务器动态获取时，这一成果更为显著，我们将在第 3 部分中演示这一点。

![9781430242543_Fig04-13.jpg](img/9781430242543_Fig04-13.jpg)

图 4-13. 从 JSON 数据生成元素

### 总结

jQuery 是一个强大、灵活且功能丰富的库，我们可以用它来简化客户端代码的编写过程，这是任何现代 Web 应用程序的基本组成部分。在本章中，我们向您展示了如何将 jQuery 安装到 ASP.NET 项目中，如何使用 CSS 选择器和过滤器定位 HTML 中的元素，以及如何使用 jQuery 函数导航和修改内容。在本章结尾，我们向您展示了使用 JSON 数据值生成 HTML 元素是多么简单——这在我们在第 3 部分讨论 Ajax 和 Web 服务时会非常有用。在第 5 章中，我们将向您介绍 ASP.NET 开发所需的基本开发工具。

# 第 5 章

![image](img/frontdot.jpg)

## 基本开发工具

在本章中，我们将介绍 ASP.NET Framework 应用程序开发的一些基本工具和功能。这些工具和功能并非 Web Forms 项目所特有，但值得讨论，因为它们可以应用于任何类型的 ASP.NET 应用程序（在某些情况下，还可以应用于任何类型的 Web 应用程序，包括那些未使用 .NET Framework 开发的应用程序）。

### 创建示例项目

在本章中，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `EssentialTools` 的新项目。我们向项目添加了一个名为 `Default.aspx` 的新 Web 表单，其内容如清单 5-1 所示。

***清单 5-1***. `EssentialTools` 项目中 `Default.aspx` 文件的内容

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"Inherits="EssentialTools.Default" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <form id="form1" runat="server">
        <div><label>Name:</label><input id="name" runat="server"/></div>
        <div><label>City:</label><input id="city" runat="server" /></div>
        <button type="submit">Submit</button>
    </form>
    <p id="target" runat="server"></p>
</body>
</html>
```

此 Web 表单包含一个简单的 HTML `form` 元素和一些输入字段。您可以在清单 5-2 中看到我们如何处理表单提交时的数据，该清单显示了 `Default.aspx.cs` 代码隐藏文件的内容。

***清单 5-2***. `Default.aspx.cs` 代码隐藏文件的内容

```csharp
using System;
using System.Web.ModelBinding;

namespace EssentialTools {
    public partial class Default : System.Web.UI.Page {

        public class FormData {
            public string Name { get; set; }
            public string City { get; set; }
        }

        protected void Page_Load(object sender, EventArgs e) {

            if (IsPostBack) {

                FormData dataObject = new FormData();

                if (TryUpdateModel(dataObject,
                        new FormValueProvider(ModelBindingExecutionContext))) {
                    target.InnerText = String.Format("Name: {0}, City: {1}",
                        dataObject.Name, dataObject.
```


```csharp
City);                 }             }         }     } }
```

此代码隐藏类使用了我们在第 1 章中提及（并在第 3 部分中详细讨论）的模型绑定功能来处理表单数据，并创建一个`FormData`对象（为简单起见，我们在代码隐藏文件中定义了该对象）。表单数据的详细信息通过标记中的`p`元素显示。

我们在`Default.aspx`文件中包含了一个`link`元素，用于加载我们添加到项目中的名为`Styles.css`的 CSS 样式表。您可以在清单 5-3 中查看此文件的内容。

**清单 5-3**. `Styles.css`文件的内容

```css
form label { width: 120px; display: inline-block; }
form input { margin: 2px; margin-left: 4px; width: 150px; }
button[type=submit] { margin-top: 5px; }
```

您可以通过启动应用程序、填写表单并单击`Submit`按钮来查看这些文件如何协同工作，如图 5-1 所示。尽管这是一个非常简单的应用程序，但它演示了一些有用的工具功能。

![9781430242543_Fig05-01.jpg](img/9781430242543_Fig05-01.jpg)

图 5-1. 测试示例应用程序

### 使用 Visual Studio 调试器

Web Forms 开发中最有用的工具之一是 Visual Studio 调试器，它处理 ASP.NET Framework 应用程序的方式与处理其他类型的 .NET 项目相同。当调试器遇到未处理的异常时，会暂停应用程序的执行，这被称为*中断*。未处理的异常是指代码中没有对应的`try...catch`处理程序块的异常。此类异常通常表明应用程序已进入开发过程中未预料到的状态。

大多数情况下，我们倾向于使用*断点*来强制 Visual Studio 调试器中断，以便查看代码为何未按预期方式运行。

创建断点的最简单方法是右键单击您感兴趣的代码行，然后从弹出菜单中选择`断点` ![arrow](img/arrow.jpg) `插入断点`。编辑器窗口的边距中会出现一个红点，并且该语句会以红色标记，如图 5-2 所示，我们在创建`FormData`对象的语句上插入了一个断点。

![9781430242543_Fig05-02.jpg](img/9781430242543_Fig05-02.jpg)

图 5-2. 创建断点

当您使用调试器启动应用程序时，应用程序将正常运行，直到即将执行应用了断点的语句——此时，调试器将中断，应用程序的执行也会暂停。

这些都是标准功能，如果您使用过集成开发环境（IDE），应该会对此很熟悉。当调试器中断时，您可以使用 Visual Studio `调试`菜单上的项来控制应用程序的执行。这些是任何 IDE 中都能找到的标准调试器控件。当调试器运行时，会显示相应的工具栏按钮和键盘快捷键（使用`F5`、`F10`和`F11`键），用于逐语句、逐过程或跳出代码并恢复执行。

#### 单步执行 .NET Framework 源代码

默认情况下，Visual Studio 调试器只允许您单步执行应用程序代码，而会跳过对 .NET Framework 方法和属性的调用。它支持一项名为 *.NET Framework 源代码单步执行*的功能，该功能使用 Microsoft 提供的服务器来获取有关 .NET Framework 程序集及其源代码的调试信息。

您可以在 `http://referencesource.microsoft.com/serversetup.aspx` 找到此功能的详细信息和设置说明。

这个想法很棒——您可以调试应用程序，并深入 ASP.NET Framework 的实现来了解发生了什么。

尽管想法很好，但实现上有所欠缺。每次新版本的 Visual Studio 发布时，我们都尝试让此功能正常工作，但它从未为我们正常运作过，包括在 Visual Studio 2012 下也是如此。

然而，我们希望能够查看 .NET Framework 源代码，因为有时这是理解应用程序中出现复杂问题的唯一途径。好消息是，Microsoft 提供了 .NET Framework 源代码的下载，网址为 `http://referencesource.microsoft.com/netframework.aspx`，其中包括 ASP.NET Framework 和 Web Forms。此下载适用的许可证仅允许将源代码用于参考目的，因此您不能修改代码并创建自己的框架。但能够查看关键类是如何实现的，会非常有帮助。正如您所料，源代码下载的文件夹结构是为 Visual Studio 使用而设计的；快速搜索类名即可找到源文件的位置。

#### 创建条件断点

Visual Studio 的 Express 版本对创建*条件断点*的支持不如付费版本。条件断点仅在满足您指定的条件时才会触发，例如当某个方法被调用了特定次数，或者当某个属性被设置为特定值时——这些在 Web Forms 开发中非常有用，因为您经常需要调试仅在特定情况下或随时间推移才出现的问题。

但不必担心——尽管使用 Express 版本无法以完全相同的方式创建条件断点，但您可以通过使用代码语句显式中断调试器来达到相同的效果。在清单 5-4 中，您可以看到我们如何在`Default.aspx.cs`代码隐藏文件中添加语句，以便在表单提交了某些数据值时中断执行。

**清单 5-4**. 使用代码语句中断调试器

```csharp
using System;
using System.Web.ModelBinding;

namespace EssentialTools {
    public partial class Default : System.Web.UI.Page {
        public class FormData {
            public string Name { get; set; }
            public string City { get; set; }
        }

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                
                FormData dataObject = new FormData();
                if (TryUpdateModel(dataObject,
                        new FormValueProvider(ModelBindingExecutionContext))) {
                    if (dataObject.Name == "Bob") {
                        System.Diagnostics.Debugger.Break();
                    }
                    target.InnerText = String.Format("Name: {0}, City: {1}",
                        dataObject.Name, dataObject.City);
                }
            }
        }
    }
}
```

我们使用常规的 C# 语句来检查 `dataObject.Name` 属性的值，如果该值为 `Bob`，则调用静态方法 `System.Diagnostics.Debugger.Break`，该方法会像断点一样导致调试器中断。

当您通过从 Visual Studio `调试`菜单中选择`开始调试`来启动应用程序并提交表单时，您可以看到其工作原理。Web Forms 应用程序的执行将正常继续，直到您提交一个名称为 `Bob` 的表单，此时调试器将中断，并将应用程序的执行控制权交给您。当前执行的语句在图 5-3 中以黄色显示。

![9781430242543_Fig05-03.jpg](img/9781430242543_Fig05-03.jpg)

图 5-3.



### 使用代码语句中断执行的效果

在应用程序部署后调用 `Debugger.Break` 方法不会产生任何效果，但我们建议在完成问题追踪和修复后，务必移除所有与调试器相关的代码语句。

### 在没有调试器的情况下工作

Visual Studio 调试器非常有用，但启动和停止需要几秒钟时间。如果你正尝试迭代式地开发功能，并希望看到大量小改动带来的效果，这种延迟可能会令人沮丧。

在这种工作模式下，我们更倾向于不使用调试器，而是依赖 Visual Studio 和 IIS Express（实际运行 Web Forms 应用程序）之间的交互方式。要了解其工作原理，请从 Visual Studio 的 `Debug` 菜单中选择 `Start Without Debugging`。应用程序将启动并在浏览器中显示——而且这比调试器运行时快得多。

接着，我们通过选择 `Build` ![arrow](img/arrow.jpg) `Build Solution` 来编辑代码，然后重新加载浏览器页面。IIS Express 会使用我们重新编译的应用程序来响应浏览器请求，这样我们就能快速轻松地看到改动效果。对于 Web Forms 的 `.aspx` 文件以及 CSS 和 HTML 文件等静态内容的改动，我们甚至无需编译项目——只需重新加载浏览器即可。当遇到问题时，我们再切换回调试器，逐步执行源代码来查看具体情况。

我们发现这是开发 Web Forms 应用程序更自然、更流畅的方式，尤其是在处理向用户展示的内容（如 JavaScript 代码、CSS 样式等）的细节和最终效果时。

### 了解应用程序状态

一旦调试器中断执行，你可以通过多种不同方式探索应用程序的状态。我们最常用的一种技术是将鼠标指针悬停在代码编辑器中的变量上。片刻之后，会弹出一个显示变量详细信息的窗口——如果是简单类型，则显示其值；否则显示对象的结构。在图 5-4 中，你可以看到当我们将鼠标悬停在 `dataObject` 引用上时显示的弹出窗口。

![9781430242543_Fig05-04.jpg](img/9781430242543_Fig05-04.jpg)

图 5-4。从调试器获取变量信息

在图 5-4 中，我们展开了该项以查看正在检查的对象各个属性的值。请注意弹出窗口右侧边缘的图钉图标——如果你点击它，该弹出窗口将保持可见，并在你逐步执行应用程序代码时高亮显示值的变化。

你也可以从 `Locals` 窗口获取相同的信息，该窗口可通过 `Debug` ![arrow](img/arrow.jpg) `Windows` 菜单打开，如图 5-5 所示。我们发现弹出窗口的方式更自然，但信息是完全相同的。

![9781430242543_Fig05-05.jpg](img/9781430242543_Fig05-05.jpg)

图 5-5。Visual Studio 的 Locals 窗口

### 使用即时窗口

即时窗口可以从 `Debug` ![arrow](img/arrow.jpg) `Windows` 菜单打开，允许你输入在应用程序当前上下文中计算的表达式。这相当于 Visual Studio 中的浏览器 JavaScript 控制台，我们将在本章后面介绍。

即时窗口相当灵活，并使用自动完成功能来帮助你构建想要执行的语句。在图 5-6 中，你可以看到我们通过简单地输入 `dataObject.Name` 属性名称并计算一个简单表达式来获取其值。

![9781430242543_Fig05-06.jpg](img/9781430242543_Fig05-06.jpg)

图 5-6。使用即时窗口

我们还可以更改应用程序的状态，如图 5-6 中的最后一条语句所示。我们使用标准的 C# 赋值表达式为 `dataObject.Name` 属性分配了一个新值。当我们恢复应用程序执行时，将使用这个新值替换用户提供的值。

### 使用页面检查器和浏览器 F12 工具

Visual Studio 的页面检查器功能提供了有关 ASP.NET 框架如何与浏览器中呈现给用户的内容和功能相关联的信息。

要使用页面检查器，请在解决方案资源管理器中右键单击 Web Forms 的 `ASPX` 文件，然后从弹出菜单中选择 `View in Page Inspector`。Visual Studio 的布局将发生变化，你将看到该 Web Forms 的浏览器输出以及一些附加窗口。在图 5-7 中，你可以看到当我们使用页面检查器查看示例项目中的 `Default.aspx` 文件时显示的布局。

![9781430242543_Fig05-07.jpg](img/9781430242543_Fig05-07.jpg)

图 5-7。使用页面检查器

这些工具与 Internet Explorer 10 中包含的工具非常相似，我们稍后将介绍它们。使用页面检查器的主要优点是，当你使用 Web Forms 控件时，它可以找出代码的哪一部分生成了 HTML 内容，我们将在本书的第 3 部分中对此进行描述。

在应用程序显示的 HTML 内容下方，你会看到 `Inspect`、`HTML` 和 `Files` 按钮。`Inspect` 按钮允许你选择并检查标记中的元素，`HTML` 按钮显示正在显示的标记，`Files` 按钮显示项目中用于生成输出的文件。

Visual Studio 的页面检查器工具与 Internet Explorer 中包含的开发人员工具非常相似。所有主流浏览器都有开发人员工具，通常被称为 *F12 工具*，因为它们是通过按下 `F12` 键激活的。我们更倾向于使用浏览器工具而不是页面检查器——部分出于习惯，部分因为我们喜欢用各种浏览器测试我们的应用程序。

Internet Explorer 的 F12 工具曾经很糟糕，但它们已经逐渐改进，我们发现自己越来越频繁地使用它们。我们也喜欢 Google Chrome 自带的工具，并且我们在 Mozilla Firefox 中使用 Firebug。（Firebug 是 Firefox 的一个附加组件，你可以从 `http://getfirebug.com` 获取。）

要将 F12 工具与 Web Forms 一起使用，请启动应用程序，当浏览器显示应用程序时按下 `F12` 键。我们将重点介绍 Internet Explorer 10 的工具，因为这是本书重点关注的浏览器，但所有主流浏览器都提供类似的功能。与页面检查器一样，你可以使用 F12 工具来探索应用程序生成的标记和样式，但我们想提请您注意三个不太常用但对我们开发 Web 应用程序非常有帮助的工具。

#### 使用 JavaScript 控制台

JavaScript 控制台位于 IE10 的 `F12` 工具窗口的 `Console` 选项卡下。JavaScript 控制台显示对 JavaScript `console.log` 函数的调用结果，并且可以像 Visual Studio 的 `Immediate Window` 用于计算 C# 语句一样，用于计算任意 JavaScript 语句。

如果你的 Web Forms 包含 jQuery 库，你可以在 JavaScript 控制台中使用 jQuery 语句。在构建 Web 应用程序的框架结构但尚未添加任何脚本库时，我们经常需要使用 JavaScript 控制台。在这种情况下，我们会使用一个 *书签小工具*，这是一种可以执行 JavaScript 代码的浏览器书签。



我们使用的书签工具名为 `jQuerify`，可在 `www.learningjquery.com/2009/04/better-stronger-safer-jquerify-bookmarklet` 找到。安装方式是将页面中的链接拖拽到浏览器的收藏夹栏。点击该书签工具后，`jQuerify` 会将 `jQuery` 添加到任何 HTML 页面（包括 Web Forms 页面）。此时会弹出一条消息，告知你正在运行的 `jQuery` 版本，如图 5-8 所示。

![9781430242543_Fig05-08.jpg](img/9781430242543_Fig05-08.jpg)

Figure 5-8. 将 jQuery 添加到任意 HTML 文档

安装 `jQuery` 后，你可以使用我们在第 4 章中描述的 `jQuery` 特性来查询和更改应用程序的客户端状态，如图 5-9 所示。

![9781430242543_Fig05-09.jpg](img/9781430242543_Fig05-09.jpg)

Figure 5-9. 使用 jQuery 查询和更改客户端应用程序状态

从图 5-9 中可能难以看清，但我们使用以下语句检查了输入到 `Name` 字段的值：

```js
$('#name').attr('value')
```

我们使用以下语句更改了 `City` 字段的值：

```js
$('#city').attr('value', 'Paris')
```

![image](img/sq.jpg) **提示** 你可以使用 `jQuery` 的 `val` 函数（即 `$('#name').val()`）来获取和设置输入元素的值。

`jQuery` 与 JavaScript 控制台的组合在排查客户端内容问题时非常有用。我们发现，通过这种方式解决的大多数问题都与追踪 CSS 样式应用的异常情况，以及处理从 Ajax Web 服务获取的 JSON 数据时出现的问题有关。（我们将在第 4 部分中描述 JSON 和 Ajax。）

### 使用网络监视器

`Network` 选项卡允许你跟踪浏览器为显示内容而请求的文件。点击 `Start Capturing` 按钮并重新加载 Web Form。你将看到请求了哪些 URL、服务器如何响应以及每个请求花费了多长时间，如图 5-10 所示。

![image](img/sq.jpg) **提示** 浏览器会尽可能使用之前缓存的响应来服务文件请求。如果你想查看没有缓存数据时的情况，请在重新加载 Web Form 之前点击 `Clear Browser Cache` 按钮（该按钮由一个带有红色叉号的小浏览器图标表示）。

![9781430242543_Fig05-10.jpg](img/9781430242543_Fig05-10.jpg)

Figure 5-10. 使用 F12 工具的网络监视器

`Go To Detailed View` 按钮将显示请求和响应的标头与正文，并提供详细的计时信息，这对于优化请求顺序和页面的整体加载性能非常有用。

![image](img/sq.jpg) **提示** 我们将在第 4 部分中展示 ASP.NET Framework 如何帮助优化浏览器请求的文件。

浏览器网络监视器的一个替代方案是优秀的 `Fiddler`，你可以使用它来监控系统上的所有 HTTP 请求，而不仅仅是单个浏览器窗口的请求。你可以从 `www.fiddler2.com` 获取 `Fiddler`。`Fiddler` 是一个更复杂的工具，但它非常强大且可扩展。

### 使用 JavaScript 分析器

`Profiler` 选项卡允许你对 JavaScript 代码的性能进行分析。我们开发 Web 应用程序客户端部分的一般方法是尽可能保持简单，但这并不总是可行的。通常，当需要开始关注性能时，就需要用到它。

点击 `Start Profiling` 按钮并重新加载 Web 浏览器，以从 IIS Express 加载 HTML 和 JavaScript。

使用应用程序执行你想要监控的任务，完成后点击 `Stop Profiling` 按钮。你将看到所有已执行函数的详细信息，包括每个函数被调用的次数以及执行所花费的时间。由于我们的示例应用程序中没有 JavaScript 代码，图 5-11 显示了我们在加载 `http://apress.com` 时生成的部分分析数据。

![9781430242543_Fig05-11.jpg](img/9781430242543_Fig05-11.jpg)

Figure 5-11. 来自 F12 工具的分析信息

在开始进行更改之前，务必在广泛的浏览器和设备上进行性能分析，并广泛测试你所做更改的效果。JavaScript 性能问题通常是由于调用底层 DOM API 引起的，而该 API 在某个特定浏览器或平台上运行缓慢。你可能会陷入一种“打地鼠”游戏，将问题转移到另一个浏览器的 API 的其他部分。在寻求改善 JavaScript 性能时，我们遵循一些基本规则，这些规则将在以下各节中描述。

#### 减少或重新格式化数据

在第 4 章中，我们向你展示了如何使用 JSON 数据生成 HTML 元素。如果数据量很大，这可能是一个耗时的过程。最明显的做法是确保你没有向客户端发送被忽略的数据——这是通过 Web 服务 API 发送数据对象时常见的问题，我们将在第 4 部分中展示。

如果你的数据和要生成的 HTML 元素特别复杂，你可能需要考虑在带宽和计算之间进行权衡，并向浏览器发送预格式化的 HTML 块，而不是 JSON 数据。这通常需要在 Web 应用程序的服务器端进行更多处理，因此需要考虑其成本和复杂性（以及对带宽有限客户端的影响）。

#### 重构客户端设计

在 Web 应用程序开发中，有一种日益增长的趋势是创建这样的应用程序：所有标记和数据都发送到客户端，并由 JavaScript 处理，以创建丰富且流畅的交互式体验。我们喜欢这种方法，但对于复杂的数据集或处理能力或带宽有限的设备，并不总能获得所需的性能。考虑将应用程序拆分为多个部分，并使用 Ajax 加载所需内容，以创建流畅（但并非无缝）的用户体验——我们将在第 4 部分中解释如何将 Ajax 添加到 ASP.NET Framework Web Forms 应用程序中。

#### 避免在 JavaScript 中实现原生函数

在大多数情况下，现代浏览器中内置的 JavaScript 和 DOM API 函数运行快速且实现良好，你应该尽可能使用它们。我们目前正处于向 HTML5 API 和功能过渡的时期，这意味着有时你需要为旧版浏览器上不可用的功能创建一个纯 JavaScript 实现。

当你这样做时，你可能会造成性能瓶颈，因为你的 JavaScript 实现可能比其他浏览器上的原生实现慢得多。更糟糕的是，你通常会发现，由于缺少许多较新的功能，你不得不在单个浏览器上使用多个纯 JavaScript 实现。

在这种情况下，你应该考虑*不*实现缺失的功能，而是提供简化的功能。你不能指望旧版浏览器总能足够快地执行你的 JavaScript 代码以满足性能要求，并且你对代码所能做的优化类型也有限制。与其创建一个缓慢且笨拙的实现，不如考虑提供更简单的客户端体验。



### 使用 NuGet

在第 4 章中，我们使用 NuGet 将 jQuery 添加到了示例项目中。NuGet 是 Visual Studio 的一个绝佳补充，也是向应用程序项目添加包的最简单方式——但我们在添加 jQuery 时，其某些优势并未显现出来。

NuGet 的一大好处是它能管理依赖关系。这个好处在 jQuery 上并未体现，因为它不依赖于其他包——事实上，它非常流行，以至于许多其他包都依赖于它。

为了了解其工作原理，我们将安装一个用于对 HTML 表单执行客户端验证的包（我们将在第 8 章中展示其工作原理）。要安装该包，请从 Visual Studio 的 `Project` 菜单中选择 `Manage NuGet Packages`，然后搜索 `unobstrusive validation`。我们感兴趣的包名为 `Microsoft jQuery Unobtrusive Validation`，如图 5-12 所示。

![9781430242543_Fig05-12.jpg](img/9781430242543_Fig05-12.jpg)

图 5-12. 定位 `Microsoft jQuery Unobtrusive Validation` 包

如果你在列表中选择该包并查看右侧面板中显示的详细信息，你将在“依赖项”部分看到以下信息：

```
jQuery.Validation (>= 1.7 && < 2.0)
```

这告诉我们，我们要安装的包依赖于另一个名为 `jQuery.Validation` 的包，并且我们需要一个大于 1.7 但小于 2.0 的版本。（你看到的版本号可能不同，因为 NuGet 包通常会积极更新。）

如果你向上滚动 NuGet 包列表，你将能够看到所引用的 `jQuery.Validation` 包。该包的依赖项信息如下：

```
jQuery (>= 1.3.2)
```

这意味着 `Microsoft jQuery Unobtrusive Validation` 包依赖于 `jQuery.Validation` 包，而后者又依赖于 `jQuery` 包。这是一个依赖链，在 NuGet 出现之前，你必须确保下载并使用正确版本的包才能让一切正常工作。NuGet 为你自动完成了所有这些工作。

要了解此过程的工作原理，请返回 `Microsoft jQuery Unobtrusive Validation` 条目并单击 `Install` 按钮。你将看到一个对话框，显示 NuGet 正在解析依赖关系并定位合适的包。

依赖关系解析完成后，你将看到一个许可屏幕。单击 `I Accept`（假设你愿意接受许可条款），NuGet 将安装你选择的包。安装完成后，单击 NuGet 窗口中的 `Installed Packages` 链接，你将看到依赖链中的所有三个包都已安装，如图 5-13 所示。

![9781430242543_Fig05-13.jpg](img/9781430242543_Fig05-13.jpg)

图 5-13. NuGet 安装包及其依赖项

单击 `Close` 按钮关闭 NuGet 窗口，然后将注意力转向解决方案资源管理器。NuGet 已创建一个 `Scripts` 文件夹，其中包含我们安装的所有库的 JavaScript 库文件。

当你使用的包有可用更新时，NuGet 也会管理依赖关系，并且它会安装能够满足所有相关依赖约束的最新更新。如果你是 Web 应用程序开发的新手，你可能会奇怪为什么我们对这个工具如此重视——但替代方案是一个痛苦且令人沮丧的过程，即使只是发现依赖关系是什么也可能是一项耗时的活动。NuGet 让处理包变得简单且轻松。

### 使用 Opera Mobile

大多数现代 Web 应用程序都需要针对某种移动设备，在第 4 部分中，我们将向你展示如何在 Web Forms 应用程序中实现这一点。移动设备浏览器有许多怪癖和异常，没有什么可以替代在你打算支持的所有移动平台上对你的应用程序进行完整彻底的测试。

话虽如此，我们经常希望在全面测试之前快速测试一个新功能，而建立一个移动设备实验室则有些小题大做。在这些情况下，我们使用 Opera Mobile 模拟器，你可以从 `www.opera.com/developer/tools/mobile` 下载。

Opera 浏览器在移动平台上被广泛使用，并且可以设置模拟器来模拟各种手机和平板电脑，支持触摸枚举和设备旋转。它并不完美，但对于开发过程中的简单测试来说已经足够好了。作为额外的好处，你可以使用桌面版 Opera 将调试器连接到模拟器，尽管这样做的方法有点笨拙——详情和说明请参见 `http://dev.opera.com/articles/view/opera-mobile-emulator`。

![image](img/sq.jpg) **注意** 我们经常使用 Opera Mobile 模拟器，但我们也会花时间进行真实的设备测试。我们强烈建议你也这样做。

我们将在第 4 部分中使用 Opera Mobile 模拟器，你可以在图 5-14 中看到它如何显示本章的示例应用程序。在此图中，模拟器被配置为模拟一个相当标准的智能手机。

![9781430242543_Fig05-14.jpg](img/9781430242543_Fig05-14.jpg)

图 5-14. 使用 Opera Mobile 模拟器显示示例应用程序

### 有用的 JavaScript 库

这是一本关于 ASP.NET 框架的书，因此我们的重点在于 Web 开发的服务器端方面。我们在本书中会涉及 jQuery，并向你展示用于优化客户端请求和针对移动平台的 ASP.NET 功能——但这差不多就是我们涵盖客户端开发的全部内容了。

然而，我们认为列出我们在项目中使用的部分客户端库会很有用。我们在本书中不会涵盖这些库，但我们鼓励你去探索它们。如果你不喜欢这些特定的库，还有其他你可能更喜欢的库。

![image](img/sq.jpg) **注意** Adam 撰写了大量关于客户端 JavaScript 开发主题的文章。关于我们描述的库的详细信息，请参阅他的《Pro jQuery》和《Pro JavaScript for Web Apps》两本书，这两本书均由 Apress 出版。

#### jQuery、jQuery UI 和 jQuery Mobile

我们在第 4 章中探讨了 jQuery，你将在本书的其余部分经常看到它的使用。jQuery 有两个你可能喜欢使用的相关库。jQuery UI 使用标准的 HTML、JavaScript 和 CSS 在浏览器中创建丰富的 UI 控件。jQuery Mobile 为移动设备做了同样的事情，但更侧重于较小的屏幕和触摸交互。详情请参见 `http://jquery.com`、`http://jqueryui.com` 和 `http://jquerymobile.com`。

#### Knockout

Knockout 库允许你在客户端 jQuery 中实现*模型-视图-视图模型*（*MVVM*）模式，这意味着你可以将在浏览器中操作的数据与显示和编辑数据的 HTML 元素分离开来。为了支持 MVVM，Knockout 包含一个出色的模板引擎，你可以使用它轻松生成表示数据项的 HTML 元素。详情请参见 `http://knockoutjs.com`。

#### Modernizr

Modernizr 包含一组广泛的测试，让你能够动态确定运行你的 JavaScript 代码的浏览器是否实现了特定的 HTML5 功能。更多详情请参见 `http://modernizr.com`。

我们将 Modernizr 与 `http://caniuse.com` 网站结合使用，该网站维护着关于 HTML5 浏览器支持的广泛功能表。我们使用 `caniuse.com`。



### 排版后的内容

使用 `com` 来判断是否有足够的渗透率，使得采用新功能成为明智的策略，并使用 `Modernizr` 来确定在应用程序运行时该功能是否可用。

#### `requireJS`

`requireJS` 是一款出色的脚本加载器库，支持*异步模块定义*（*AMD*）标准——这使得 jQuery 库能够声明其依赖关系，从而避免各种棘手的脚本排序和加载问题。详情请参见 `http://requirejs.org`。

### 总结

在本章中，我们向您介绍了我们认为对 ASP.NET Framework 开发至关重要的开发工具。我们展示了 Visual Studio 调试器中一些不常用但很有用的功能，演示了如何使用 C# 语句创建条件断点，并重点介绍了我们经常使用的浏览器 F12 工具。在本章的最后，我们简要描述了一些我们在自己项目中使用并认为值得探索的 JavaScript。在第 6 章中，我们将开始构建一个名为 `SportsStore` 的更真实的 Web Forms 应用程序。

# 第 6 章

![图片](img/frontdot.jpg)

# SportsStore：一个真实的应用程序

在本章中，我们将开始创建一个名为 `SportsStore` 的真实 ASP.NET Web 应用程序。在我们深入讨论本书第 2 部分中的各个功能之前，我们想向您展示如何构建端到端的应用程序。我们的 `SportsStore` 应用程序遵循了各地在线商店的基本方法。在本章及后续章节中，我们将创建一个用户可以按类别浏览的在线产品目录、一个用户可以添加和删除产品的购物车，以及一个客户可以输入其送货详细信息的结账区域。我们还将创建一个可用于管理目录的管理区域——并且我们会对其进行保护，以便只有管理员才能进行更改。最后，我们将向您展示如何将应用程序部署到生产环境中。

我们在 `SportsStore` 应用程序中使用的许多功能在本书后面都有专门的章节介绍。为了避免在此处重复所有内容，我们将提供足够的信息让您理解示例，并引导您参考其他章节以获取深入信息。

### 创建项目

在本章中，我们再次使用 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `SportsStore` 的新 Visual Studio 项目。我们将从设置数据模型和数据库开始，然后添加我们需要的其他功能。

我们将详细说明创建应用程序所采取的每一个步骤，以便您了解我们使用的各种功能是如何结合在一起的，并且您可以跟随我们在自己的计算机上操作示例。当然，您也可以从 `http://apress.com` 下载已完成应用程序的源代码，以及本书每一章的源代码。当然，您不必跟着操作，我们已尽力使我们的说明和截图尽可能清晰，以防您是在火车上、咖啡馆里或任何其他没有开发 PC 的地方阅读本书。

#### 创建文件夹结构

在第 1 章中，我们将所有应用程序文件都放在项目的根目录中，这对于简单的应用程序来说没问题，但在较大的项目中可能难以管理。在这个项目中，我们将更有条理，并遵循我们在真实项目中使用的结构。在表 6-1 中，我们描述了已创建的每个文件夹，并解释了我们将向每个文件夹中放入何种内容（我们将在创建这些类型的内容时解释其中的一些类别）。

表 6-1. 添加到 SportsStore 项目的文件夹用途

| 名称 | 描述 |
| --- | --- |
| `App_Start` | 此文件夹通常包含在应用程序启动时执行初始配置的类。我们在第 23 章配置 URL 路由时使用此文件夹。 |
| `Content` | 此文件夹通常包含静态内容，例如 CSS。 |
| `Controls` | 此文件夹将包含我们的用户控件。 |
| `Models` | 此文件夹将包含我们的数据模型类。 |
| `Models/Repository` | 此文件夹将包含我们用于为数据模型类实现持久化存储库的类。 |
| `Pages` | 此文件夹将包含我们的 Web Form 文件。 |
| `Pages/Admin` | 我们将使用此文件夹来包含我们在第 9 章中创建的 `SportsStore` 管理功能的 Web Form 文件。 |
| `Pages/Helpers` | 我们将使用此文件夹来包含我们在 Web Forms 中依赖的类。 |
| `Scripts` | 此文件夹将存放我们的 JavaScript 文件。 |

现在创建这些文件夹，以便我们在本章及后续章节中添加不同类型的内容时它们已准备就绪。创建完文件夹后，解决方案资源管理器应类似于图 6-1。

![9781430242543_Fig06-01.jpg](img/9781430242543_Fig06-01.jpg)

图 6-1. 向 SportsStore 项目添加文件夹

这种文件夹结构适合我们，但您可以自由使用任何适合您需求的结构——对于内容放置位置几乎没有限制，尤其是在您应用 URL 路由功能时，我们将在第 7 章中将其应用于 `SportsStore` 应用程序，并在第 23 章中详细描述。

#### 使用 ASP.NET Web Forms 应用程序模板

您可能想知道为什么我们一直使用 `ASP.NET 空 Web 应用程序` 模板，而列表中也有 `ASP.NET Web Forms 应用程序` 模板。微软提供了许多模板选项，旨在通过添加在不同项目类型中广泛使用的文件和功能来快速启动开发过程。`ASP.NET Web Forms 应用程序` 模板旨在为 Web Forms 项目做到这一点。

我们认为这些模板毫无用处，我们宁愿只取用我们需要的功能和文件，而不是在项目中包含各种通用且未使用的文件。对于任何 .NET 项目类型，我们都不特别看重预配置的模板，而且它们不包含任何您自己无法轻松添加的内容。

在本书中，我们始终使用空项目选项，因为我们想解释每个重要功能的工作原理，以及如何将该功能添加或安装到任何 Web Forms 应用程序中。您可能更愿意在自己的项目中使用预配置的模板——很多人确实如此——但我们认为，如果您从基础开始，并理解您自己添加的每个内容的目的和作用，您会做得更好。

#### 添加全局应用程序类

当 Web Forms 应用程序启动时，运行时查找*全局应用程序类*，该类用于响应应用程序生命周期中的事件，并且通常用于执行一次性的设置任务。全局应用程序类具有 `.asax` 后缀，通常有一个名为 `Global.asax` 的类。您不需要全局应用程序类也能使 Web Forms 应用程序工作（如前几章的示例所示），但大多数应用程序确实需要一些初始配置，而我们希望在 `SportsStore` 应用程序中使用的一些功能最容易通过这种方式管理。

要添加全局应用程序类，请在解决方案资源管理器中右键单击 `SportsStore` 项，然后从弹出菜单中选择 `添加` ![箭头](img/arrow.jpg) `新建项`。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


找到`Global Application Class`模板项（如图 Figure 6-2 所示），确保名称设置为`Global.asax`，然后点击`Add`按钮。  
![9781430242543_Fig06-02.jpg](img/9781430242543_Fig06-02.jpg)  
Figure 6-2. 创建新的全局应用程序类  

Visual Studio 将创建`Global.asax`文件和一个名为`Global.asax.cs`的代码隐藏类文件。Visual Studio 处理这些文件的方式反映了它们的用途——当你在解决方案资源管理器中双击`Global.asax`文件时，实际打开编辑的是`Global.asax.cs`文件。你可以在 Listing 6-1 中看到 Visual Studio 创建的`Global.asax.cs`文件的初始内容。  

***Listing 6-1***. `Global.asax.cs`文件的初始内容  
```  
using System;  
using System.Collections.Generic;  
using System.Linq;  
using System.Web;  
using System.Web.Security;  
using System.Web.SessionState;  

namespace SportsStore {  
    public class Global : System.Web.HttpApplication {  

        protected void Application_Start(object sender, EventArgs e) {}  

        protected void Session_Start(object sender, EventArgs e) {}  

        protected void Application_BeginRequest(object sender, EventArgs e) {}  

        protected void Application_AuthenticateRequest(object sender, EventArgs e) {}  

        protected void Application_Error(object sender, EventArgs e) {}  

        protected void Session_End(object sender, EventArgs e) {}  

        protected void Application_End(object sender, EventArgs e) {}  
    }  
}  
```  

每个方法允许你定义在应用程序生命周期的关键点执行的操作——例如应用程序启动时、应用程序停止时、发生错误时等。  

![image](img/sq.jpg) **提示** 我们无需执行任何操作来注册`Global.asax`文件。当应用程序启动时，ASP.NET Framework 会自动定位该文件，并在相应的生命周期事件发生时执行其方法。  

如果你想查看`Global.asax`文件的内容（而非代码隐藏类），请在解决方案资源管理器中右键单击`Global.asax`项，然后从弹出菜单中选择`View Markup`。打开的文件包含一行内容，如 Listing 6-2 所示。  

***Listing 6-2***. `Global.asax`文件的内容  
```  
<%@ Application Codebehind="Global.asax.cs" Inherits="SportsStore.Global"  
    Language="C#" %>  
```  

该代码块与 Web Form 文件中的类似，但它使用`Application`指令告诉 ASP.NET Framework 这是全局应用程序类的一部分，并提供了代码隐藏类的位置信息。我们暂时不会向`Global.asax.cs`文件添加任何自定义代码——我们将在 Chapter 23 中设置 URL 路由功能时再回到这里。  

## 创建数据库  

Visual Studio 2012 的一个优秀新增功能是*LocalDB*特性，它是专门为开发人员设计的、无需管理的核心 SQL Server 功能实现。使用此功能，我们可以在构建项目时跳过设置数据库服务器的过程，然后在部署应用程序时部署到完整的 SQL Server 实例——开始开发所需的全部工作就是创建数据库架构并用一些初始数据填充它。  

大多数 Web Forms 应用程序部署在由专业管理员管理的托管环境中，因此 LocalDB 特性意味着数据库配置可以交给 DBA 处理，而开发人员可以专注于编码。LocalDB 特性随 Visual Studio Express 2012 for Web 自动安装，但如果你愿意，也可以直接从`www.microsoft.com/sqlserver`下载。  

第一步是在 Visual Studio 中创建数据库连接。从`View`菜单打开`Database Explorer`窗口，然后点击`Connect to Database`按钮（看起来像带有绿色加号的电源线）。  

你将看到`Add Connection`对话框。将服务器名称设置为`(localdb)\v11.0`——这是一个特殊名称，表示你想使用 LocalDB 特性。确保选中`Use Windows Authentication`选项，并将数据库名称设置为`SportsStore`，如图 Figure 6-3 所示。（根据你使用的 Visual Studio 版本，你可能需要选择 Microsoft SQL Server 作为`Data source`。）  

![9781430242543_Fig06-03.jpg](img/9781430242543_Fig06-03.jpg)  
Figure 6-3. 设置 SportsStore 数据库  

点击`OK`按钮，系统将提示你创建新数据库。点击`Yes`按钮，`Database Explorer`窗口中将出现一个新条目。你可以展开此项以查看新创建的数据库的不同方面，如图 Figure 6-4 所示。  

![9781430242543_Fig06-04.jpg](img/9781430242543_Fig06-04.jpg)  
Figure 6-4. Database Explorer 窗口中显示的 LocalDB 数据库  

你应该会看到与 Figure 6-4 非常相似的内容，但数据库连接的名称会有所不同，特别是因为它会包含本地 PC 名称（我们的 PC 名为`tiny`）。  

## 定义数据库架构  

我们的数据库中只需要一个表，用于存储产品详细信息。使用`Database Explorer`窗口，展开刚刚创建的数据库，以便看到`Tables`项，然后右键单击它。从菜单中选择`Add New Table`，如图 Figure 6-5 所示。  

![9781430242543_Fig06-05.jpg](img/9781430242543_Fig06-05.jpg)  
Figure 6-5. 添加新表  

将显示用于创建新表的设计器。你可以使用设计器的可视化部分创建新数据库表，但我们将使用 T-SQL 窗口，因为它是一种更简洁、更准确的方式来描述我们所需的表规范。输入 Listing 6-3 中所示的 SQL 语句，然后点击表设计窗口左上角的`Update`按钮。  

***Listing 6-3***. 在 SportsStore 数据库中创建表的 SQL 语句  
```  
CREATE TABLE Products (  
    [ProductID] INT NOT NULL PRIMARY KEY IDENTITY,  
    [Name] NVARCHAR(100) NOT NULL,  
    [Description] NVARCHAR(500) NOT NULL,  
    [Category] NVARCHAR(50) NOT NULL,  
    [Price] DECIMAL(16, 2) NOT NULL  
)  
```  

此语句创建一个名为`Products`的表，该表包含我们希望在应用程序中使用的不同属性的列——稍后你将看到如何将这些列映射到应用程序中的数据对象。  

![image](img/sq.jpg) **提示** 为`ProductID`列设置`IDENTITY`属性意味着，当我们向此表添加数据时，SQL Server 将生成唯一的主键值。在 Web 应用程序中使用数据库时，由于用户请求并发到达，生成唯一主键可能非常困难。启用此功能意味着我们可以存储新的表行，并依赖 SQL Server 为我们处理唯一值。  

点击`Update`按钮后，将显示该语句效果的摘要，如图 Figure 6-6 所示。  

![9781430242543_Fig06-06.jpg](img/9781430242543_Fig06-06.jpg)  
Figure 6-6. SQL 语句效果的摘要  

点击`Update Database`按钮执行 SQL 并在数据库中创建`Products`表。



如果你在 `Database Explorer` 窗口中点击 `Refresh` 按钮，就能看到更新后的效果。`Tables` 部分会显示新的 `Product` 表以及每一行的详细信息。

![image](img/sq.jpg)

**提示** 更新数据库后，你可以关闭 `dbo.Products` 窗口。Visual Studio 会提示你保存用于创建数据库的 SQL 脚本。本章不需要保存该脚本，但在实际项目中，如果需要配置多个数据库，这个功能会很有用。

#### 向数据库添加数据

我们将手动向数据库添加一些数据，以便在第 9 章添加 `SportsStore` 管理功能之前，有数据可供操作。

在 `Database Explorer` 窗口中，展开 `SportsStore` 数据库的 `Tables` 项，右键点击 `Products` 表，然后选择 `Show Table Data`。输入图 6-7 所示的数据。你可以使用 `Tab` 键在行之间移动。每行结束时，按 `Tab` 键会移动到下一行并更新数据库中的数据。

![9781430242543_Fig06-07.jpg](img/9781430242543_Fig06-07.jpg)

图 6-7. 向 Products 表添加数据

![image](img/sq.jpg)

**注意** 你必须将 `ProductID` 列留空。它是一个标识列，因此当你切换到下一行时，SQL Server 会自动生成一个唯一值。

我们在表 6-2 中列出了产品详情，以防你无法从图 6-7 中看清细节。即使你没有完全按照我们的方式输入所有细节也没关系，尽管在创建 `SportsStore` 应用程序的过程中，你看到的结果可能会与我们展示的不同。

表 6-2. Products 表的数据

![Table6-2.jpg](img/Table6-2.jpg)

### 创建数据模型和存储库

我们需要一种方法，能够从 ASP.NET Framework 应用程序内部操作数据库及其内容。为此，我们将使用 Entity Framework，这是微软的对象关系映射框架。最新版本的 Entity Framework 包含一个名为 *code-first* 的出色功能。其理念是，我们可以在模型中定义类，然后根据这些类生成数据库。

这对于全新开发项目来说非常棒，但这类项目并不多见。相反，我们将向你展示 code-first 的一种变体：我们在应用程序中创建一些数据模型类，然后将它们与现有数据库关联起来——对我们来说，这个数据库就是我们在上一节中创建的数据库。

#### 创建数据模型类

我们需要创建一个类来表示 `SportsStore` 数据库中的行。每个数据库行都包含我们在线商店中某个产品的描述，因此我们在 `Models` 项目文件夹中创建了一个名为 `Product.cs` 的新类文件。你可以在清单 6-4 中看到该文件的内容。

**清单 6-4**. `/Models/Product.cs` 文件的内容

```
namespace SportsStore.Models {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

该文件定义了一个简单的 `Product` 类，其中包含自动实现的属性，这些属性对应于本章前面在数据库中创建的列。（我们在第 3 章中解释了自动属性的工作原理。）

![image](img/sq.jpg)

**提示** 请注意，我们在 `SportsStore.Models` 命名空间中定义了 `Product` 类。

我们喜欢将用于组织项目中文件的文件夹包含在我们使用的命名空间中，但这只是我们的偏好——许多 Web Forms 应用程序的编写方式是将所有创建的类都放在一个命名空间中。两种方法都没有特别的优势，你应该采用最适合你的技术——但如果你决定使用单个命名空间，则需要调整 Visual Studio 在创建新类文件时（当它们与文件夹一起创建时）添加到其中的 `namespace` 声明。

#### 添加 Entity Framework

将 Entity Framework 添加到 `SportsStore` 项目中最简单的方法是使用 NuGet。从 `Project` 菜单中选择 `Manage NuGet Packages`，然后在 `Online` 类别中搜索 `entity`，如图 6-8 所示。

![9781430242543_Fig06-08.jpg](img/9781430242543_Fig06-08.jpg)

图 6-8. 搜索 Entity Framework

选择 `EntityFramework` 包（其名称中没有空格）。在我们撰写本文时，Entity Framework 的当前版本是 5.0，但你可能会找到更新的版本。点击 `Install` 按钮——NuGet 会要求你接受许可协议，假设你同意，它将下载并安装程序集。解决方案资源管理器中的项目结构没有可见的变化，但如果你打开 `References` 项，你会看到已安装了新的程序集。

#### 创建 Entity Framework 上下文

我们需要创建一个类，将我们的 `Product` 数据模型与我们创建的数据库关联起来。我们喜欢 Entity Framework 的原因之一是，这个过程非常简单。我们在 `Models/Repository` 文件夹中添加了一个名为 `EFDbContext.cs` 的新类文件，你可以在清单 6-5 中看到其内容。

**清单 6-5**. `EFDbContext.cs` 文件的内容

```
using System.Data.Entity;

namespace SportsStore.Models.Repository {
    public class EFDbContext : DbContext {
        public DbSet<Product> Products { get; set; }
    }
}
```

要将 `Product` 类与我们的数据库关联，我们需要创建一个派生自 `System.Data.Entity.DbContext` 的类，并且该类为数据库中我们想要操作的每个表都提供一个属性。

属性的名称指定了表，`DbSet` 结果的类型参数指定了 Entity Framework 应用于表示该表中行的模型。在我们的例子中，属性名称是 `Products`，类型参数是 `Product`，这告诉 Entity Framework，我们希望使用 `Product` 模型类型来表示 `Products` 表中的行。

我们还需要告诉 Entity Framework 如何连接到数据库，这可以通过在 `Web.config` 文件中包含数据库连接字符串来实现。`Web.config` 文件包含 ASP.NET Framework 应用程序的配置信息。在清单 6-6 中，你可以看到 `Web.config` 文件的内容，以及我们为定义数据库连接所做的添加。

**清单 6-6**. 向 `Web.config` 文件添加连接字符串

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="entityFramework"
        type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection,
            EntityFramework, Version=5.0.0.0, Culture=neutral,
            PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <connectionStrings>
    <add name="EFDbContext" connectionString="Data Source=(localdb)\v11.0;Initial
        Catalog=SportsStore;Integrated Security=True"
            providerName="System.Data.SqlClient"/>
  </connectionStrings>
  <system.web>
    <compilation debug="true" targetFramework="4.
```



```xml
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>
  <entityFramework>
    <defaultConnectionFactory
        type="System.Data.Entity.Infrastructure.LocalDbConnectionFactory, EntityFramework">
      <parameters>
        <parameter value="v11.0" />
      </parameters>
    </defaultConnectionFactory>
  </entityFramework>
</configuration>
```

![image](img/sq.jpg) **警告**  为了在页面上显示，我们不得不将连接字符串和其他一些属性值拆分成多行，但务必在 `Web.config` 文件中将所有内容放在一行。

`name` 属性对应我们在上一节中定义的类名，这使得 Entity Framework 能够自动发现数据库连接信息。

![image](img/sq.jpg) **提示**  要确定项目所需的 `connectionString` 和 `providerName` 属性值，请在 Visual Studio 的 `Database Explorer` 窗口中右键单击数据库连接，然后从弹出窗口中选择 `Properties`，其中包含您需要的信息。

### 创建产品仓库

我们需要做的最后一项添加工作是添加一个仓库类，该类操作我们之前创建的 `EFDbContext` 类，并充当应用程序业务逻辑与数据库之间的桥梁。我们在 `Models/Repository` 文件夹中创建了一个名为 `Repository.cs` 的新类文件，您可以在清单 6-7 中看到该新文件的内容。

***清单 6-7***.  `/Models/Repository/Repository.cs` 文件的内容

```csharp
using System.Collections.Generic;

namespace SportsStore.Models.Repository {
    public class Repository {
        private EFDbContext context = new EFDbContext();

        public IEnumerable<Product> Products {
            get { return context.Products; }
        }
    }
}
```

`Repository` 类定义了一个名为 `Products` 的属性，该属性返回从 `EFDbContext` 类读取同名属性的结果。我们很快会为此类添加更多功能，但目前，我们已经能够从数据库中检索所有行，并让每一行都由 `Product` 对象表示。

### 创建产品列表

现在我们已经有了数据模型、数据库和仓库，可以开始构建面向用户的功能了。我们在 `Pages` 文件夹中添加了一个名为 `Listing.aspx` 的新 Web 窗体，您可以在清单 6-8 中看到其内容。

***清单 6-8***.  `Listing.aspx` Web 窗体文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Listing.aspx.cs"
    Inherits="SportsStore.Pages.Listing" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>SportsStore</title>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <%foreach (SportsStore.Models.Product prod in GetProducts()) {
                  Response.Write("<div class='item'>");
                  Response.Write(string.Format("<h3>{0}</h3>", prod.Name));
                  Response.Write(prod.Description);
                  Response.Write(string.Format("<h4>{0:c}</h4>", prod.Price));
                  Response.Write("</div>");
              }%>
        </div>
    </form>
</body>
</html>
```

此 Web 窗体包含一个代码片段，该片段通过调用代码隐藏类中的 `GetProducts` 方法获取一组 `Product` 对象，并为每个对象生成一些基本的 HTML 元素。

![image](img/sq.jpg) **提示**  请注意，我们使用 `{0:c}` 格式化程序将 `Price` 属性转换为字符串，该格式化程序会根据 IIS 中生效的区域设置（通常取自服务器操作系统的配置）将数值呈现为货币格式。例如，如果服务器设置为使用 `en-US`，则 `(1002.3).ToString("c")` 将返回 `$1,002.30`；但如果服务器设置为 `en-GB`，则相同的方法将返回 `£1,002.30`。您可以通过在 `Web.config` 文件的 `<system.web>` 节点中添加如下节来更改服务器的区域设置：`<globalization culture="en-GB" uiCulture="en-GB" />`。

您可以在清单 6-9 中看到 `GetProducts` 方法，该清单显示了 Visual Studio 为 Web 窗体创建的 `Listing.aspx.cs` 代码隐藏文件的内容，并添加了一些内容以在 `GetProducts` 方法中使用 `Repository` 类。

***清单 6-9***.  `Listing.aspx.cs` 代码隐藏文件的内容

```csharp
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Models.Repository;

namespace SportsStore.Pages {
    public partial class Listing : System.Web.UI.Page {
        private Repository repo = new Repository();

        protected void Page_Load(object sender, EventArgs e) {

        }

        protected IEnumerable<Product> GetProducts() {
            return repo.Products;
        }
    }
}
```

要将数据库的内容引入代码隐藏类，我们只需创建一个新的 `Repository` 类实例并读取 `Products` 属性。要测试我们的新功能，请在解决方案资源管理器中选择 `/Pages/Listing.aspx` 项，然后从弹出菜单中选择 `Set As Start Page`。从 `Debug` 菜单中选择 `Start Debugging`，Visual Studio 将启动应用程序，创建所选浏览器的新实例，并导航到显示该页面的 URL。您可以在图 6-9 中看到结果。

![9781430242543_Fig06-09.jpg](img/9781430242543_Fig06-09.jpg)

图 6-9. 列出产品信息

您可以看到，创建一个数据库、将其与我们的数据模型类关联，并通过 Web 窗体向用户显示数据库中的数据是多么容易。它可能看起来不太美观，但只需很少的努力，我们就已经搭建好了应用程序的基本结构——这种速度和优雅让我们有更多时间专注于应用程序的功能。诚然，目前我们只是*读取*数据库的内容，但随着我们继续构建 `SportsStore` 应用程序，我们将添加对其他类型数据操作的支持。

当然，要达到这一点，我们跳过了关于 Entity Framework 如何运作以及大量可用配置选项的许多细节。我们非常喜欢 Entity Framework，并建议您花些时间深入了解它。一个很好的起点是 Microsoft 的 Entity Framework 网站：`http://msdn.microsoft.com/data/ef`。

### 添加分页

从图 6-9 中可以看到，数据库中的所有产品都显示在一个巨大的单页列表中。在本节中，我们将添加对分页的支持，以便一次只显示少量产品，并允许用户浏览整个产品目录。我们需要分两个阶段来完成这项工作——首先，我们需要添加对显示产品子集的支持，然后添加用户可以用来在不同产品集之间导航的链接。



### 显示产品页面

通过对从数据库获取的 `Product` 对象集合应用一些 LINQ 查询，我们可以每页显示固定数量的产品——我们只需要知道每页显示多少产品以及用户想查看哪一页。你可以在代码清单 6-10 中看到我们是如何实现这一点的，该清单展示了我们对 `/Pages/Listing.aspx.cs` 文件中的代码隐藏类所做的修改。

**代码清单 6-10**。添加对产品分页显示的支持

```
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Models.Repository;
using System.Linq;

namespace SportsStore.Pages {
    public partial class Listing : System.Web.UI.Page {
        private Repository repo = new Repository();
        private int pageSize = 4;

        protected void Page_Load(object sender, EventArgs e) {

        }

        protected IEnumerable<Product> GetProducts() {
            return repo.Products
                .OrderBy(p => p.ProductID)
                .Skip((CurrentPage - 1) * pageSize)
                .Take(pageSize);
        }

        protected int CurrentPage {
            get {
                int page;
                return int.TryParse(Request.QueryString["page"], out page) ? page: 1;
            }
        }
    }
}
```

我们通过 `PageSize` 字段指定了每页显示四个产品。为了确定当前页码，我们创建了 `CurrentPage` 属性，该属性使用基类定义的 `Request.QueryString` 集合来检查所请求的 URL 中是否包含 `page` 值。

![image](img/sq.jpg) **提示** `Request` 属性提供了对当前请求详细信息的访问。我们将在第 12 章中深入探讨该属性提供的详细信息。

因此，举例来说，如果 Web 窗体正在处理类似以下 URL 的请求：

`http://localhost:53506/Pages/Listing.aspx?page=2`

那么 `Request.QueryString` 集合将包含一个值为 `2` 的 `page` 键。从 `Request.QueryString` 集合返回的值是字符串类型，因此我们使用 `int.TryParse` 方法尝试将字符串转换为数值。如果查询字符串中没有指定 `page`，或者我们无法解析该值，则默认值为 `1`，表示第一页产品。

`CurrentPage` 和 `PageSize` 值使我们能够从存储库中选择所需的 `Product` 对象。我们使用 LINQ 的 `OrderBy` 方法确保 `Product` 对象始终按相同顺序处理，使用 `Skip` 方法忽略目标页面之前的 `Product` 对象，并使用 `Take` 方法选择要展示给用户的 `Product` 对象数量。你可以通过启动应用程序并手动导航到 URL 来测试此代码。在图 6-10 中，你可以看到导航到第二页产品的效果。

![9781430242543_Fig06-10.jpg](img/9781430242543_Fig06-10.jpg)

图 6-10。测试分页代码

如图 6-10 所示，我们每页显示四个产品。如果你试用此功能一段时间，会发现可以请求超出数据库中产品数量的页面，从而导致显示空白页面。例如，以下 URL 就展示了这个问题：

```
http://localhost:53506/Pages/Listing.aspx?page=200
```

在处理请求时，考虑可能需要处理的值范围总是值得的，尤其是当用户能够如此轻松地直接导航到某个页面时。我们可以通过向用户显示错误信息或将浏览器重定向到有效页面的 URL 来处理此问题。

我们将采用另一种方法，即只显示最后一页产品。在代码清单 6-11 中，你可以看到我们如何更新 `/Pages/Listing.aspx.cs` 文件中的 `GetProducts` 方法来检测并处理此问题。

**代码清单 6-11**。更新 `GetProducts` 方法以避免空白页面

```
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Models.Repository;
using System.Linq;

namespace SportsStore.Pages {
    public partial class Listing : System.Web.UI.Page {
        private int pageSize = 4;
        private Repository repo = new Repository();

        protected void Page_Load(object sender, EventArgs e) {

        }

        protected IEnumerable<Product> GetProducts() {
            return repo.Products
                .OrderBy(p => p.ProductID)
                .Skip((CurrentPage - 1) * pageSize)
                .Take(pageSize);
        }

        protected int CurrentPage {
            get {
                int page;
                page = int.TryParse(Request.QueryString["page"], out page) ? page: 1;
                return page > MaxPage ? MaxPage : page;
            }
        }

        protected int MaxPage {
            get {
                return (int)Math.Ceiling((decimal)repo.Products.Count()/ pageSize);
            }
        }
    }
}
```

`MaxPage` 属性返回可以显示产品的最大页码。我们在 `CurrentPage` 属性的 getter 中使用此值，结果是，例如，对第 `200` 页的请求等同于请求最后一个有效页面（在我们的示例中，由于数据库中有九个项目，并且每页显示四个项目，因此最后一页是第 3 页）。在图 6-11 中，你可以看到请求第 200 页的效果。

![9781430242543_Fig06-11.jpg](img/9781430242543_Fig06-11.jpg)

图 6-11。确保不显示空白产品页面

### 添加分页链接

向用户呈现分页链接的方法有很多，但我们将采用为每个可用页面显示一个 HTML 锚点（`a`）元素的方法。点击其中一个链接将请求该链接所代表的页面。

我们的代码隐藏类已经提供了所需的信息，因此我们可以使用 `/Pages/Listing.aspx` Web 窗体文件中的代码块来生成所需的链接，如代码清单 6-12 所示。

**代码清单 6-12**。添加分页链接

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Listing.aspx.cs"
    Inherits="SportsStore.Pages.Listing" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>SportsStore</title>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <%foreach (SportsStore.Models.Product prod in GetProducts()) {
                  Response.Write("<div class='item'>");
                  Response.Write(string.Format("<h3>{0}</h3>", prod.Name));
                  Response.Write(prod.Description);
                  Response.Write(string.Format("<h4>{0:c}</h4>", prod.Price));
                  Response.Write("</div>");
              }%>
        </div>
    </form>
    <div>
        <% for (int i = 1; i <= MaxPage; i++) {
            Response.Write(
                string.Format("<a href='/Pages/Listing.aspx?page={0}' {1}>{2}</a>",
                    i, i == CurrentPage ? "class='selected'" : "", i));
          }%>
    </div>
</body>
</html>
```

我们的代码使用一个 `for` 循环为每个可以显示内容的页面生成一个 `a` 元素。代码块的结果是生成如下链接：

```
<a href='/Pages/Listing.aspx?page=2' class='selected'>2</a>
```



`page=2' >2</a>` 用于每个页面，而当前显示的页面则使用如下链接：`<a href='/Pages/Listing.aspx?page=1' class='selected' >1</a>`。我们将在下一节中使用 `selected` 类来设置元素样式，从而创建当前显示页面的视觉提示。以这种方式生成链接需要谨慎使用 C# 字符串格式化功能，我们将在第 23 章应用 ASP.NET 框架路由功能时，向您展示另一种方法。

启动应用程序后，您可以看到并测试分页链接。我们的数据库中有足够多的产品，需要三页才能全部显示，因此您应该会看到三个页面链接，如图 6-12 所示。

![9781430242543_Fig06-12.jpg](img/9781430242543_Fig06-12.jpg)

图 6-12. 使用分页链接浏览产品目录

### 设置列表 Web 窗体的样式

我们已经构建了应用程序的基本结构，功能也日趋完善——我们有了数据库、向用户展示的产品列表以及浏览目录的链接。这一切都很好，但我们一直专注于功能而非外观，结果导致内容设计过于简陋，反而削弱了技术成果。在本节中，我们将改善视觉效果，尽管本书并非关于网页设计或 CSS。我们将实现一个经典的带页眉的两栏布局，如图 6-13 所示。

![9781430242543_Fig06-13.jpg](img/9781430242543_Fig06-13.jpg)

图 6-13. SportsStore 应用程序的设计目标

![image](img/sq.jpg) **注意** 在本章的这部分内容中，我们将要求您添加 CSS 样式，但不会解释其含义。Adam 在其著作 *《HTML5 权威指南》*（同样由 Apress 出版）中提供了关于 CSS 的详细讲解。

### 创建母版页

我们可以通过创建*母版页*来创建多个 Web 窗体之间共享的内容，母版页作为一种模板，我们可以将特定于页面的内容插入其中。在 `解决方案资源管理器` 中右键单击 `Pages` 文件夹，然后从弹出菜单中选择 `添加` ![arrow](img/arrow.jpg) `新建项`，即可向应用程序添加母版页。找到 `母版页` 模板项，如图 6-14 所示，将其名称设置为 `Store.Master`，然后单击 `添加` 按钮。

![9781430242543_Fig06-14.jpg](img/9781430242543_Fig06-14.jpg)

图 6-14. 使用“添加新项”对话框创建母版页

在清单 6-13 中，您可以看到 Visual Studio 为新的母版页生成的初始内容。如您所见，母版页与常规 Web 窗体具有相同的结构。

***清单 6-13***. `Store.Master` 母版页的初始内容

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Store.master.cs" 
    Inherits="SportsStore.Pages.Store" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <asp:ContentPlaceHolder ID="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
        </asp:ContentPlaceHolder>
    </div>
    </form>
</body>
</html>
```

页面顶部代码块中的 `Master` 指令告诉 ASP.NET 框架这是一个母版页。`asp:ContentPlaceHolder` 元素是我们用来将 Web 窗体中的内容插入到模板中的机制。

标签名以 `asp:` 开头的元素表示 Web 窗体*控件*，这是一种可重用的代码和标记包——`ContentPlaceHolder` 控件会拉取使用该母版页的 Web 窗体中的内容。在清单 6-13 所示的默认内容中，存在 `ContentPlaceHolder` 控件，允许我们将内容插入到母版页的 `head` 和 `body` 部分。

### 自定义母版页

在您根据应用程序需求自定义母版页之前，它并没有太大用处。我们需要对母版页进行几处修改，您可以在清单 6-14 中看到这些修改。

***清单 6-14***. 自定义母版页

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Store.master.cs" 
    Inherits="SportsStore.Pages.Store" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>SportsStore</title>
    <link rel="stylesheet" href="/Content/Styles.css" />
</head>
<body>
    <form id="form1" runat="server">
        <div id="header">
            <div class="title">SPORTS STORE</div>
        </div>
        <div id="categories">
            我们稍后会在这里放一些有用的内容
        </div>
        <div>
            <asp:ContentPlaceHolder ID="bodyContent" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```

我们添加了一些 HTML 元素来创建页眉和其他所需的结构项。我们移除了母版页 `head` 部分中的占位符，并添加了一个 `link` 元素，该元素将从 `Content` 文件夹中名为 `Styles.css` 的样式表导入 CSS 样式。

在清单 6-15 中，您可以看到 `Styles.css` 文件的内容，我们通过右键单击 `Content` 文件夹，从弹出菜单中选择 `添加` ![arrow](img/arrow.jpg) `新建项`，然后使用 `样式表` 模板创建了该文件。

***清单 6-15***. `/Content/Styles.css` 文件的内容

```
BODY { font-family: Cambria, Georgia, "Times New Roman"; margin: 0; }
DIV#header DIV.title, DIV.item H3, DIV.item H4, DIV.pager A {
    font: bold 1em "Arial Narrow", "Franklin Gothic Medium", Arial;
}
DIV#header { background-color: #444; border-bottom: 2px solid #111; color: White; }
DIV#header DIV.title { font-size: 2em; padding: .6em; }
DIV#content { border-left: 2px solid gray; margin-left: 9em; padding: 1em; }
DIV#categories { float: left; width: 8em; padding: .3em; }
DIV.item { border-top: 1px dotted gray; padding-top: .7em; margin-bottom: .7em; }
DIV.item:first-child { border-top:none; padding-top: 0; }
DIV.item H3 { font-size: 1.3em; margin: 0 0 .25em 0; }
DIV.item H4 { font-size: 1.1em; margin:.4em 0 0 0; }
DIV.pager { text-align:right; border-top: 2px solid silver;
    padding: .5em 0 0 0; margin-top: 1em; }
DIV.pager A { font-size: 1.1em; color: #666; text-decoration: none;
      padding: 0 .4em 0 .4em; }
DIV.pager A:hover { background-color: Silver; }
DIV.pager A.selected { background-color: #353535; color: White; }
```

### 应用母版页

我们必须告诉 ASP.NET 框架某个 Web 窗体应使用母版页。这需要做两处修改——第一处是向 `Page` 指令添加 `MasterPageFile` 属性，第二处是重新组织内容，以便移除母版页已定义的 HTML 元素。您可以在清单 6-16 中看到我们如何将母版页应用于 `/Content/Listing.aspx` 文件。

***清单 6-16***. 将母版页应用于 `/Content/Listing.aspx` 文件

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Listing.aspx.cs" 
    MasterPageFile="/Pages/Store.Master" 
    Inherits="SportsStore.Pages.
```



```aspx
<asp:Content ContentPlaceHolderID="bodyContent" runat="server">
    <div id="content">
        <%foreach (SportsStore.Models.Product prod in GetProducts()) {
            Response.Write("<div class='item'>");
            Response.Write(string.Format("<h3>{0}</h3>", prod.Name));
            Response.Write(prod.Description);
            Response.Write(string.Format("<h4>{0:c}</h4>", prod.Price));
            Response.Write("</div>");
        }%>
    </div>
    <div class="pager">
        <% for (int i = 1; i <= MaxPage; i++) {
            Response.Write(
                string.Format("<a href='/Pages/Listing.aspx?page={0}' {1}>{2}</a>",
                    i, i == CurrentPage ? "class='selected'" : "", i));
        }%>
    </div>
</asp:Content>
```

我们无需在 Web Form 中定义 `html`、`head` 和 `body` 元素，因为它们已经存在于母版页中，而母版页已通过 `MasterPageFile` 属性指定。

我们希望插入到母版页中的内容包含在 `asp:Content` 控件中。该控件与母版页中的 `ContentPlaceHolder` 控件相对应，您会注意到 `Content` 和 `ContentPlaceHolder` 控件的 `ContentPlaceHolderID` 值相匹配——这正是我们告诉 ASP.NET 框架应将 Web Form 内容插入到母版页中哪个位置的方式。

### 测试母版页

我们可以通过启动应用程序来测试母版页。当 ASP.NET 框架收到对 `Listing.aspx` 文件的请求时，它会检测 `Page` 指令中的 `MasterPageFile` 属性，并使用 `Store.Master` 文件生成发送到浏览器的 HTML 响应的基本结构。每当 ASP.NET 框架在母版页中找到 `ContentPlaceHolder` 控件时，它就会在 Web Form 文件中查找具有匹配 `ContentPlaceHolderID` 属性值的 `Content` 控件，并将其包含的内容添加到输出中。您可以在图 6-15 中看到如何使用母版页和 CSS 样式来改善 `SportsStore` 应用程序的外观。

![9781430242543_Fig06-15.jpg](img/9781430242543_Fig06-15.jpg)

图 6-15. 为应用程序应用母版页和部分 CSS

我们仍需生成类别列表——这将在第 7 章中完成——但我们已经创建了一个可在整个应用程序中使用的统一模板，该模板使用户更易于使用分页链接，并清楚当前显示的是哪一页产品。

### 本章小结

在本章中，我们构建了 `SportsStore` 应用程序的大部分核心基础设施。目前它还没有太多可以向客户展示的功能，但在幕后，我们已经有了一个包含单个 Web Form、一个母版页和一个可运行数据库的应用程序雏形。如果本章让你感觉做了大量准备工作却收效甚微，那么下一章将平衡这种局面。既然我们已经解决了基本要素，接下来就可以继续前进，添加所有面向客户的功能：按类别导航、购物车和结账流程。

# 第 7 章

![image](img/frontdot.jpg)

## SportsStore：导航与购物车

在第 6 章中，我们设置了 `SportsStore` 应用程序的基本功能。现在，我们将基于这些功能扩展应用程序，以便您了解 Web Forms 项目是如何整合的。在此过程中，您将看到 ASP.NET 框架提供的一些额外功能。

### 配置 URL 路由

默认情况下，我们在 ASP.NET 框架应用程序中用于访问 Web Form 的 URL 与文件名相对应。因此，对此 URL 的请求：

```
http://localhost:53506/Pages/Listing.aspx
```

将处理 `Pages` 文件夹中的 `Listing.aspx` 文件，并将生成的 HTML 返回给客户端浏览器。如果我们将 `Listing.aspx` 文件移动到一个名为 `Store` 的文件夹中，那么我们需要请求如下 URL：

```
http://localhost:53506/Store/Listing.aspx
```

才能获得相同的内容。这种模型的优点是简单易懂。但它并不总是方便——Web Form 文件位置的更改意味着我们必须遍历并更新所有引用文件，这可能是一个繁琐且容易出错的过程。例如，在第 6 章中，我们在创建分页链接时引用了 `Listing.aspx` 文件的位置：

```
. . .
<div class="pager">
    <% for (int i = 1; i <= MaxPage; i++) {
        Response.Write(
            string.Format("<a href='/Pages/Listing.aspx?page={0}' {1}>{2}</a>",
                i, i == CurrentPage ? "class='selected'" : "", i));
        }%>
</div>
. . .
```

我们的项目相当简单，但在复杂的应用程序中，可能会有很多类似的引用。找到它们并准确更新需要时间——并且需要彻底测试以确保您已找到所有引用。仅靠查找和替换是不够的，因为您通常会发现页面路径的生成方式多种多样，很少像上面展示的那样容易找到。（一种典型的方法是将文件夹和文件后缀硬编码，然后使用变量插入文件名。）

将 URL 映射到路径也会给用户带来问题，用户通常热衷于为特定 URL 创建书签。当您重命名文件时，用户书签中的 URL 将失效。

我们需要更健壮、更灵活的东西——这就是 URL 路由解决方案的用武之地。路由允许您在应用程序支持的 URL 与它们所关联的 Web Form 文件之间创建抽象。我们将在第 23 章中详细描述 URL 路由功能，但本章将向您展示基本配置，以便您了解其工作原理。

#### 创建路由配置类

路由配置需要在 ASP.NET 框架应用程序启动时进行设置，以便在收到第一个客户端请求之前定义我们将支持的 URL。启动配置的惯例是在 `App_Start` 文件夹中创建一个包含设置方法的类，然后从我们在第 6 章中创建的 `Global.asax` 全局应用程序类中调用此方法。

`App_Start` 文件夹中类文件的命名约定是 `<feature>Config.cs`，因此我们创建了一个名为 `RouteConfig.cs` 的新类文件，其内容见清单 7-1。

***清单 7-1***. `/App_Start/RouteConfig.cs` 文件的内容

```csharp
using System.Web.Routing;

//namespace SportsStore.App_Start { namespace SportsStore {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute(null, "", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list", "∼/Pages/Listing.aspx");

        }
    }
}
```

![image](img/sq.jpg) **提示** 请注意，我们已注释掉 Visual Studio 添加到 `RouteConfig.cs` 文件中的命名空间。默认情况下，`RouteConfig` 类将位于 `SportsStore.App_Start` 命名空间中——该命名空间本身没有问题，但我们更倾向于将配置类放在 `SportsStore` 命名空间中。这是我们非常坚持的编码偏好之一，尽管我们无法给出合理的理由。

我们使用 `RouteConfig` 类为 `SportsStore` 应用程序定义了一个新的 URL 方案。



传递给`RegisterRoutes`方法的`routes`参数是一个`RouteCollection`对象。我们使用它定义的`MapPageRoute`方法来创建路由。路由告诉 ASP.NET Framework 如何处理与磁盘上的 Web Forms `.aspx`文件不对应的 URL。

设置 ASP.NET Framework 应用程序的路由配置有很多不同的方法，但其中许多方法需要详细解释，我们打算到第 23 章再深入探讨。我们创建了一个依赖某些基本功能的路由配置，并在第 23 章中向您展示一些更优雅的替代方案。`RegisterRoutes`中的两条语句创建了一个新的*URL 方案*，这是一组可用于定位应用程序中 Web Form 文件的 URL：

```
. . .
routes.MapPageRoute(null, "", "∼/Pages/Listing.aspx");
routes.MapPageRoute(null, "list", "∼/Pages/Listing.aspx");
. . .
```

例如，如果应用程序在`localhost`的端口`2000`上运行，那么这些语句将支持以下 URL：

```
http://localhost:2000/
http://localhost:2000/list
```

这两条语句都将导致处理`/Pages/Listing.aspx` Web Form 文件来服务请求。

![image](img/sq.jpg) **提示** 我们将在第 23 章中解释为什么将`MapPageRoute`方法的第一个参数设置为`null`。

我们仍然需要能够导航到特定的产品信息页面——并且我们宁愿不使用笨拙且已过时的 URL 查询字符串。我们想要做的是支持如下所示的 URL：

```
http://localhost:53506/list/2
```

其中产品页面包含在 URL 中。这是一种被称为*可中断*或*可组合*风格的 URL 示例。我们尽可能喜欢使用这种类型，因为它看起来更简洁，并且用户直接编辑起来比编辑查询字符串更容易。（您可能会惊讶于有多少 Web 应用程序用户喜欢直接输入 URL。）我们可以通过在`RegisterRoutes`方法中添加一条新语句来实现我们的需求，如清单 7-2 所示。

***清单 7-2***。为 SportsStore 应用程序添加对可组合 URL 的支持

```
using System.Web.Routing;

//namespace SportsStore.App_Start {
namespace SportsStore {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute(null, "list/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list", "∼/Pages/Listing.aspx");
        }
    }
}
```

`{page}`部分被称为*路由段变量*。它允许我们捕获 URL 的一部分，并在处理请求时使用它。当 ASP.NET Framework 接收到如下 URL 时：

```
http://localhost:2000/list/2
```

请求由`Listing.aspx`页面处理，并创建一个名为`page`的变量，其值被赋为`2`。我们稍后将向您展示如何访问路由变量的值。在第 23 章中，我们将更详细地介绍它们的工作原理以及不同的使用方式。

![image](img/sq.jpg) **提示** 路由定义的顺序很重要，因此我们将新路由作为`RegisterRoutes`方法中的第一条语句添加。我们在本章后面生成新的分页链接时，依赖于我们定义的路由顺序。我们在第 23 章中解释了为什么顺序很重要。

**更新全局应用程序类**

我们需要在应用程序启动时调用`RouteConfig.RegisterRoutes`方法，这需要使用我们在第 6 章中创建的`Global.asax`全局应用程序类。

在清单 7-3 中，您可以看到我们如何更新了`Global.asax.cs`文件以调用路由配置方法，并删除了当前不需要的方法。

***清单 7-3***。使用`Global.asax.cs`执行启动配置

```
using System;
using System.Web.Routing;

namespace SportsStore {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            RouteConfig.RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

`System.Web.RouteTable`类定义了一个静态的`Routes`属性，它为我们提供了执行配置所需的`RouteCollection`对象，我们在全局应用程序类的`Application_Start`方法中执行此操作。

**使用路由变量**

我们必须更新`/Pages/Listing.aspx.cs`代码隐藏类中的代码，以检查路由变量，看是否捕获了`page`值。您可以在清单 7-4 中看到我们是如何做到这一点的。

***清单 7-4***。在`Listing.aspx` Web Form 的代码隐藏类中使用路由变量

```
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Models.Repository;
using System.Linq;

namespace SportsStore.Pages {
    public partial class Listing : System.Web.UI.Page {
        private int pageSize = 4;
        private Repository repo = new Repository();
        protected void Page_Load(object sender, EventArgs e) {

        }

        protected IEnumerable<Product> GetProducts() {
            return repo.Products
                .OrderBy(p => p.ProductID)
                .Skip((CurrentPage - 1) * pageSize)
                .Take(pageSize);
        }

        protected int CurrentPage {
            get {
                int page = GetPageFromRequest();
                return page > MaxPage ? MaxPage : page;
            }
        }

        protected int MaxPage {
            get {
                return (int)Math.Ceiling((decimal)repo.Products.Count()/ pageSize);
            }
        }

        private int GetPageFromRequest() {
            int page;
            string reqValue = (string)RouteData.Values["page"] ??
                Request.QueryString["page"];
            return reqValue != null && int.TryParse(reqValue, out page) ? page : 1;
        }
    }
}
```

我们通过`RouteData.Values`集合获取路由变量。在清单 7-4 中，我们尝试获取`page`变量的值。不能保证我们一定会从 URL 中捕获到该变量的值，因此我们必须小心处理`null`值。我们的旧 URL 方案仍然有效，因此如果没有可用的路由变量，我们会检查`Request.QueryString`属性。

**测试路由配置**

从 Visual Studio 的`Project`菜单中选择`SportsStore Properties`，然后导航到`Web`选项卡。这是 Visual Studio 记录应用程序启动时浏览器导航到的页面的地方。当您在第 6 章中将其选为起始页时，您的选择已存储在`/Pages/Listing.aspx`中。确保选中`Specific Page`选项，并将字段值设置为`list`，如图 7-1 所示。

![9781430242543_Fig07-01.jpg](img/9781430242543_Fig07-01.jpg)

图 7-1。设置 SportsStore 项目的起始 URL

从`Debug`菜单中选择`Start With Debugging`启动应用程序。浏览器将导航到您指定的`/list` URL。您可以通过在 URL 后附加`/2`或`/3`来导航到特定的产品页面，如图 7-2 所示。（但不要使用分页链接——它们仍然使用旧的 URL 方案，我们稍后会修复。）



### 生成路由链接

旧的 URL 方案仍然有效，这很有用，因为我们在分页链接中仍在使用旧 URL。为了完全采用我们在路由配置中定义的 URL，我们需要更改`/Pages/Listing.aspx`文件中创建分页链接的方式，如代码清单 7-5 所示。

***代码清单 7-5***。更新分页链接中使用的 URL

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Listing.aspx.cs"
    MasterPageFile="/Pages/Store.Master" Inherits="SportsStore.Pages.Listing" %>
<%@ Import Namespace="System.Web.Routing" %>

<asp:Content ContentPlaceHolderID="bodyContent" runat="server">
    <div id="content">
        <%foreach (SportsStore.Models.Product prod in GetProducts()) {
                Response.Write("<div class='item'>");
                Response.Write(string.Format("<h3>{0}</h3>", prod.Name));
                Response.Write(prod.Description);
                Response.Write(string.Format("<h4>{0:c}</h4>", prod.Price));
                Response.Write("</div>");
            }%>
    </div>
    <div class="pager">
        <% for (int i = 1; i <= MaxPage; i++) {
            string path = RouteTable.Routes.GetVirtualPath(null, null,
                  new RouteValueDictionary() {{ "page", i }}).VirtualPath;
            Response.Write(
                string.Format("<a href='{0}' {1}>{2}</a>",
                    path, i == CurrentPage ? "class='selected'" : "", i));
          }%>
    </div>
</asp:Content>
```

如果我们只是将新的 URL 方案硬编码到 Web 窗体文件中，那么使用 URL 路由并不会带来任何实际好处——我们虽然能支持更美观的 URL，但当需要修改路由方案时，仍然需要查找并更改所有引用。

相反，我们使用静态方法`RouteTable.Routes.GetVirtualPath`来生成所需的 URL。生成分页链接所需的代码略显笨拙，因为应用程序的路由配置可能非常复杂——我们将在第 23 章中详细解释所有这些内容。目前，只需知道修改后的代码片段会生成形如`http://localhost:2000/list/2`的分页链接即可。

![image](img/sq.jpg) **提示** 我们通常会将根据路由生成链接的语句放在代码隐藏类中——为了简化示例，我们将其保留在代码片段中。还有其他使用路由配置生成链接的方法，其中一些更适合在代码片段中使用——我们将在第 23 章全面探讨 URL 路由时详细介绍。

### 添加分类信息

在本节中，我们将创建一个 Web 窗体*控件*，用于显示我们在第 6 章中描述的分类信息。我们将在本书后面详细讨论控件。控件是可重用的功能块，用于生成 HTML 作为对浏览器响应的一部分。我们将创建一个*用户控件*，它使用与 Web 窗体和母版页相同的标记/代码片段/代码隐藏方法。

![image](img/sq.jpg) **提示** 用户控件不仅可重用，而且通过提供一种将功能分解为独立单元的机制，有助于为 Web 窗体应用程序增加结构——这使得应用和测试更改比将所有标记和代码包含在单个 Web 窗体或母版页中更容易。

### 创建用户控件

在解决方案资源管理器中右键单击`Controls`文件夹，然后从弹出菜单中选择`添加` ![arrow](img/arrow.jpg) `新建项`。

选择`Web 用户控件`模板项（如图 7-3 所示），将名称设置为`CategoryList.ascx`，然后单击`添加`按钮。Visual Studio 会将`CategoryList.ascx`项添加到解决方案资源管理器中，展开后可以看到`CategoryList.ascx.cs`代码隐藏文件和`CategoryList.ascx.designer.cs`文件（我们不会使用后者，因为我们不喜欢可视化 Web 应用程序设计——详见第 2 章）。

![9781430242543_Fig07-03.jpg](img/9781430242543_Fig07-03.jpg)

图 7-3。向 SportsStore 应用程序添加用户控件

![image](img/sq.jpg) **提示** `.ascx`后缀表示用户控件，就像`.aspx`表示 Web 窗体一样。文件后缀在 Web 窗体应用程序中很重要。在本书中，我们将随着介绍不同的 ASP.NET Framework 功能，向您介绍其他文件类型。

Visual Studio 在创建控件文件时会自动打开`CategoryList.ascx`文件进行编辑。确保此文件的内容与代码清单 7-6 中所示一致。

***代码清单 7-6***。`CategoryList.ascx`文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true" CodeBehind="CategoryList.ascx.cs"
    Inherits="SportsStore.Controls.CategoryList" %>

<%=CreateHomeLinkHtml() %>

<% foreach (string cat in GetCategories()) {
       Response.Write(CreateLinkHtml(cat)); }%>
```

您可以看到用户控件文件与 Web 窗体非常相似，不同之处在于文件顶部的声明中有一个`Control`指令，它告诉 ASP.NET Framework 这是一个控件，而不是一个完整的 Web 窗体。

我们在这个 Web 窗体中使用了两个代码片段。第一个调用代码隐藏类中的`CreateHomeLinkHtml`方法，生成一个显示所有产品的链接（无论其分类如何）——此链接标记为`Home`。

第二个代码片段调用代码隐藏文件中的`GetCategories`方法，获取可用产品分类的枚举。我们使用`foreach`循环调用`CreateLinkHtml`方法（也在代码隐藏文件中）为每个分类生成 HTML。

在代码清单 7-7 中，您可以看到我们添加到`CategoryList.ascx.cs`代码隐藏文件中的代码，用于定义我们从代码片段中调用的方法。

***代码清单 7-7***。在用户控件代码隐藏文件中定义方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Routing;
using SportsStore.Models.Repository;

namespace SportsStore.Controls
{
    public partial class CategoryList : System.Web.UI.UserControl
    {
        protected void Page_Load(object sender, EventArgs e)
        {
        }

        protected IEnumerable<string> GetCategories()
        {
            return new Repository().Products
                .Select(p => p.Category)
                .Distinct()
                .OrderBy(x => x);
        }

        protected string CreateHomeLinkHtml()
        {
            string path = RouteTable.Routes.GetVirtualPath(null, null).VirtualPath;
            return string.Format("<a href='{0}'>Home</a>", path);
        }

        protected string CreateLinkHtml(string category)
        {
            string path = RouteTable.Routes.GetVirtualPath(null, null,
                new RouteValueDictionary() { { "category", category },
                    {"page", "1"} }).VirtualPath;

            return string.Format("<a href='{0}'>{1}</a>", path, category);
        }
    }
}
```

用户控件的代码隐藏类派生自`System.Web.UI.UserControl`，我们将在第 3 部分中深入探讨。除了基类之外，用户控件的代码隐藏类与 Web 窗体的代码隐藏类非常相似。



可以看到，我们在之前的代码片段中定义了三个方法。`GetCategories` 方法使用 LINQ 生成一个按字母顺序排序且不重复的分类名称列表。`CreateLinkHtml` 方法利用路由系统生成包含分类组件的 URL，而 `CreateHomeLinkHtml` 方法则生成不包含分类的 URL，从而向用户展示未经过滤的产品列表。我们采用与第 23 章中创建分页 URL 相同的方法，根据路由配置生成所有链接元素。稍后我们将检查并调整这些 URL。

### 将用户控件应用于母版页

我们将把用户控件应用于 `Store.Master` 文件，以便任何使用此母版页的 Web 窗体都能使用它。你可以在清单 7-8 中看到我们对 `/Pages/Store.Master` 文件所做的更改。

**清单 7-8**。将用户控件应用于 `/Pages/Store.Master` 文件

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Store.master.cs" 
    Inherits="SportsStore.Pages.Store" %>
<%@ Register TagPrefix="SS" TagName="CatLinks" Src="∼/Controls/CategoryList.ascx" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>SportsStore</title>
    <link rel="stylesheet" href="/Content/Styles.css" />
</head>
<body>
    <form id="form1" runat="server">
        <div id="header">
            <div class="title">SPORTS STORE</div>
        </div>
        <div id="categories">
            <SS:CatLinks runat="server" />
        </div>
        <div>
            <asp:ContentPlaceHolder ID="bodyContent" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```

应用用户控件需要添加两个部分。第一步是添加一个 `Register` 指令，告诉 ASP.NET Framework 哪个文件包含该控件，以及如何在标记中引用该控件。我们使用 `Src` 属性指定了 `/Controls/CategoryList.ascx` 文件，并使用 `TagPrefix` 和 `TagName` 属性来指示我们将使用组合标签 `SS:Catlinks` 来引用该控件。

当 ASP.NET Framework 在母版页中找到带有该标签的元素时，它将处理我们的用户控件，并将其生成的 HTML 添加到发送给浏览器的响应中。正如你在清单 7-8 中所见，我们添加了一个引用该用户控件的元素：

```
. . .
<SS:CatLinksrunat="server"/>
. . .
```

请注意，在应用用户控件时，我们必须将 `runat` 属性设置为 `server`——如果不这样做，ASP.NET Framework 将忽略该元素，并且不会处理该控件。

### 添加 CSS 样式

我们需要向 `/Content/Styles.css` 添加一些样式，以管理我们生成的分类链接的外观。在清单 7-9 中，你可以看到我们定义的新样式。

**清单 7-9**。向 `/Content/Styles.css` 文件添加样式

```
. . .
DIV#categories A {
    font: bold 1.1em "Arial Narrow","Franklin Gothic Medium",Arial; display: block;
    text-decoration: none; padding: .6em; color: Black;
    border-bottom: 1px solid silver;
}
DIV#categories A.selected { background-color: #666; color: White; }
DIV#categories A:hover { background-color: #CCC; }
DIV#categories A.selected:hover { background-color: #666; }
. . .
```

![image](img/sq.jpg) **提示** 修改应用程序的 CSS 文件后，通常需要在浏览器中重新加载网页。浏览器会缓存 CSS 文件，重启应用程序不会导致浏览器请求新版本。

### 扩展 URL 方案

启动应用程序后，你将看到用户控件如何处理以创建图 7-4 中所示的分类链接。目前点击这些链接没有任何效果，因为我们尚未实现任何支持它们的功能。

![9781430242543_Fig07-04.jpg](img/9781430242543_Fig07-04.jpg)

图 7-4。用户控件生成的分类链接

在本节中，我们关注的是为链接生成的 URL。如果将鼠标悬停在某个特定分类的链接上，你将看到如下形式的 URL：

```
http://localhost:53506/1?category=Watersports
```

我们在用户控件代码隐藏类中创建链接时指定了一个 `category` 变量，默认情况下，ASP.NET Framework 会使用查询字符串来表达该信息。我们希望生成与新的路由方案一致的 URL。这意味着我们必须修改路由配置，以添加对分类的支持。在清单 7-10 中，你可以看到我们对 `/App_Start/RouteConfig.cs` 文件所做的更改。

**清单 7-10**。在路由配置中添加对分类变量的支持

```
using System.Web.Routing;

namespace SportsStore {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute(null, "list/{category}/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list", "∼/Pages/Listing.aspx");
        }
    }
}
```

我们在路由配置中添加了对一种新 URL 类型的支持，从而允许支持如下形式的 URL：

```
http://localhost:53506/list/chess/2
```

该 URL 指定了一个分类和一个页码，我们将此解释为显示给定分类中指定页产品的请求。我们仍然使用基本的路由功能来定义对这些 URL 的支持——我们将在第 23 章中详细描述路由时，向你展示一种更简洁的方法。

如果再次启动应用程序并将鼠标悬停在一个分类链接上，你将看到 URL 的格式已更改，如下所示：

```
http://localhost:53506/list/Watersports/1
```

![image](img/sq.jpg) **注意** 这里有几个关键点需要注意。首先，我们创建的链接的性质和结构完全来自路由配置——这意味着我们创建的用户控件没有硬编码信息，当 URL 方案更改时，我们无需更改这些信息。其次，用户控件不知道分类 URL 所针对的 Web 窗体，这意味着如果我们希望分类 URL 指向不同的 Web 窗体，只需更改路由配置即可。路由功能不仅允许我们创建漂亮的 URL 方案，而且还提供了一种在应用程序中构建灵活性的方法，并简化了后续应用更改的任务——我们将在第 23 章中再次讨论这个主题。

### 添加对显示分类的支持

我们将扩展 `/Pages/Listing.aspx` 文件中的现有功能，以添加按分类过滤产品的支持。在清单 7-11 中，你可以看到我们对 `Listing.aspx.cs` 代码隐藏文件所做的更改。

**清单 7-11**。向 `Listing.aspx.cs` 代码隐藏文件添加按分类过滤产品的支持

```
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Models.Repository;
using System.Linq;

namespace SportsStore.
```



```csharp
Pages { 
    public partial class Listing : System.Web.UI.Page { 
        private int pageSize = 4; 
        private Repository repo = new Repository(); 

        protected void Page_Load(object sender, EventArgs e) { 
        } 

        protected IEnumerable<Product> GetProducts() { 
            return FilterProducts() 
                .OrderBy(p => p.ProductID) 
                .Skip((CurrentPage - 1) * pageSize) 
                .Take(pageSize); 
        } 

        protected int CurrentPage { 
            get { 
                int page = GetPageFromRequest(); 
                return page > MaxPage ? MaxPage : page; 
            } 
        } 

        protected int MaxPage { 
            get { 
                int prodCount = FilterProducts().Count(); 
                return (int)Math.Ceiling((decimal)prodCount / pageSize); 
            } 
        } 

        private IEnumerable<Product> FilterProducts() { 
            IEnumerable<Product> products = repo.Products; 
            string currentCategory = (string)RouteData.Values["category"] ?? 
                Request.QueryString["category"]; 
            return currentCategory == null ? products 
                : products.Where(p => p.Category == currentCategory); 
        } 

        private int GetPageFromRequest() { 
            int page; 
            string reqValue = (string)RouteData.Values["page"] ?? 
                Request.QueryString["page"]; 
            return reqValue != null && int.TryParse(reqValue, out page) ? page : 1; 
        } 
    } 
}
```

我们新增了从路由值或查询字符串值中读取所选类别，并对显示的产品集合进行筛选的功能。当提供了类别时，我们使用 LINQ 来筛选产品对象（并计算出需要显示的产品页数）。

这些变更为类别链接的正常工作提供了必要的支持。你可以通过启动应用程序并点击其中一个链接来测试它们。在图 7-5 中，你可以看到点击 `Chess` 链接后，仅显示该类别产品的效果。

![9781430242543_Fig07-05.jpg](img/9781430242543_Fig07-05.jpg)

图 7-5. 使用类别链接筛选产品

`Listing.aspx` Web 窗体并不知道也不关心类别链接是如何生成的——它只是在其接收到的请求中查找类别的详细信息。创建链接的用户控件与使用这些链接的 Web 窗体之间没有直接关系——一切通过路由配置进行中介。这意味着我们可以独立地更改用户控件和 Web 窗体，或者创建更多的类别导航链接来源。

### 高亮显示当前类别

我们希望对类别导航链接进行最后一项更改，即高亮显示当前选中的类别——这不仅能在点击某个链接时提供视觉反馈，还能让用户清楚地知道当前只显示了部分产品。我们需要对 `/Pages/CategoryList.ascx` 代码隐藏文件进行一个简单的修改，如清单 7-12 所示。

**清单 7-12.** 高亮显示当前选中的类别

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Routing;
using SportsStore.Models.Repository;

namespace SportsStore.Controls {
    public partial class CategoryList : System.Web.UI.UserControl {

        protected void Page_Load(object sender, EventArgs e) {
        }

        protected IEnumerable<string> GetCategories() {
            return new Repository().Products
                .Select(p => p.Category)
                .Distinct()
                .OrderBy(x => x);
        }

        protected string CreateHomeLinkHtml() {
            string path = RouteTable.Routes.GetVirtualPath(null, null).VirtualPath;
            return string.Format("<a href='{0}'>Home</a>", path);
        }

        protected string CreateLinkHtml(string category) {
            string selectedCategory = (string)Page.RouteData.Values["category"]
                ?? Request.QueryString["category"];

            string path = RouteTable.Routes.GetVirtualPath(null, null,
                new RouteValueDictionary() { { "category", category },
                    {"page", "1"} }).VirtualPath;
            return string.Format("<a href='{0}' {1}>{2}</a>",
                path, category == selectedCategory ? "class='selected'" : "", category);
        }
    }
}
```

用户控件可以通过 `Request` 属性访问正在处理的请求的详细信息，但我们需要使用 `Page.RouteData` 属性来获取路由变量——`Page` 属性使我们能够访问使用该控件的 Web 窗体的详细信息。我们为当前选中的类别创建的链接元素添加了 `selected` 类。你可以在图 7-6 中看到此更改的效果，其中 `Chess` 类别被高亮显示。

![9781430242543_Fig07-06.jpg](img/9781430242543_Fig07-06.jpg)

图 7-6. 高亮显示当前选中的类别

点击 `Home` 链接会请求一个不包含 `category` 值的 URL——这会清除高亮显示，并向用户表明所有产品都已显示。

### 构建购物车

我们的应用程序进展顺利，但在实现购物车之前，我们无法销售任何产品。在本节中，我们将创建如图 7-7 所示的购物车体验。任何曾在网上购物过的人都会对此感到熟悉。

![9781430242543_Fig07-07.jpg](img/9781430242543_Fig07-07.jpg)

图 7-7. 基本的购物车流程

我们目录中的每个产品旁边都会显示一个 `Add to cart` 按钮。点击此按钮将显示客户迄今为止所选产品的摘要，包括总价。此时，用户可以点击 `Continue shopping` 按钮返回产品目录，或点击 `Checkout now` 按钮完成订单并结束购物会话。

#### 定义 Cart 类

为了表示购物车及其内容，我们在 `SportsStore` 项目的 `Models` 文件夹中添加了一个名为 `Cart.cs` 的新类文件。你可以在清单 7-13 中查看此文件的内容。

**清单 7-13.** `/Models/Cart.cs` 文件的内容

```csharp
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.Models {

    public class Cart {
        private List<CartLine> lineCollection = new List<CartLine>();

        public void AddItem(Product product, int quantity) {
            CartLine line = lineCollection
                .Where(p => p.Product.ProductID == product.ProductID)
                .FirstOrDefault();

            if (line == null) {
                lineCollection.Add(new CartLine {
                    Product = product,
                    Quantity = quantity
                });
            } else {
                line.Quantity += quantity;
            }
        }

        public void RemoveLine(Product product) {
            lineCollection.RemoveAll(l => l.Product.ProductID == product.ProductID);
        }

        public decimal ComputeTotalValue() {
            return lineCollection.Sum(e => e.Product.Price * e.Quantity);
        }

        public void Clear() {
            lineCollection.
```


```csharp
Clear();         }          public IEnumerable<CartLine> Lines {             get { return lineCollection; }         }     }      public class CartLine {         public Product Product { get; set; }         public int Quantity { get; set; }     } }
```

`Cart`类使用在同一文件中定义的`CartLine`来表示客户选择的产品以及用户想要购买的数量。我们定义了向购物车添加商品、从购物车移除之前添加的商品、计算购物车中商品总价以及通过移除所有选择来重置购物车的方法。我们还提供了一个属性，该属性使用`IEnumerable<CartLine>`来访问购物车的内容。这些都是非常直接的内容，借助一点 LINQ 就可以在 C#中轻松实现。

### 添加购物车按钮

我们需要向`/Pages/Listing.aspx` Web 窗体添加按钮，以便用户可以将产品添加到购物车。您可以在清单 7-14 中看到我们是如何实现这一点的。

***清单 7-14***。向`Listing.aspx` Web 窗体添加按钮

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Listing.aspx.cs" 
    MasterPageFile="/Pages/Store.Master" Inherits="SportsStore.Pages.Listing" %>
<%@ Import Namespace="System.Web.Routing" %>

<asp:Content ContentPlaceHolderID="bodyContent" runat="server">
    <div id="content">
        <%foreach (SportsStore.Models.Product prod in GetProducts()) {
                Response.Write("<div class='item'>");
                Response.Write(string.Format("<h3>{0}</h3>", prod.Name));
                Response.Write(prod.Description);
                Response.Write(string.Format("<h4>{0:c}</h4>", prod.Price));
                Response.Write(string.Format("<button name='add' type='submit'"
                    + "value='{0}'>Add to Cart</button>", prod.ProductID));
                Response.Write("</div>");
            }%>
    </div>

    <div class="pager">
        <% for (int i = 1; i <= MaxPage; i++) {
            string path = RouteTable.Routes.GetVirtualPath(null, null, 
                  new RouteValueDictionary() {{ "page", i }}).VirtualPath;
            Response.Write(
                string.Format("<a href='{0}' {1}>{2}</a>", 
                    path, i == CurrentPage ? "class='selected'" : "", i));
          }%>
    </div>
</asp:Content>
```

您可以看到，我们在代码块中添加了一条语句，为每个产品项添加了一个`button`元素。单击这些按钮之一将提交我们在第 6 章的母版页中定义的 HTML `form`元素。（在 ASP.NET Framework 应用程序中，约定是在母版页中定义`form`元素，而不是在单个 Web 窗体中定义。）

### 使用服务器控件和数据绑定

更广泛地说，您还可以看到我们的代码块已经变得难以阅读——代码越难读，就越可能包含错误。问题在于，没有一种好的方式使用 C#语句来表达 HTML 片段——这在代码块中和在代码隐藏类中一样真实。

幸运的是，有一种替代方法，在清单 7-15 中，您可以看到我们如何通过移除代码块以及两个重要的 Web Forms 功能：*服务器控件*和*数据绑定*，来整理`Listing.aspx`文件。

***清单 7-15***。替换`Listing.aspx`文件中复杂的代码块

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Listing.aspx.cs" 
    MasterPageFile="/Pages/Store.Master" Inherits="SportsStore.Pages.Listing" %>
<%@ Import Namespace="System.Web.Routing" %>

<asp:Content ContentPlaceHolderID="bodyContent" runat="server">
    <div id="content">
        <asp:Repeater ItemType="SportsStore.Models.Product" 
                SelectMethod="GetProducts" runat="server">
            <ItemTemplate>
                <div class="item">
                    <h3><%# Item.Name %></h3>
                    <%# Item.Description %>
                    <h4><%# Item.Price.ToString("c") %></h4>
                    <button name="add" type="submit" 
                        value="<%# Item.ProductID %>">Add to Cart</button>
                </div>
            </ItemTemplate>
        </asp:Repeater>
    </div>

    <div class="pager">
        <% for (int i = 1; i <= MaxPage; i++) {
            string path = RouteTable.Routes.GetVirtualPath(null, null, 
                  new RouteValueDictionary() {{ "page", i }}).VirtualPath;
            Response.Write(
                string.Format("<a href='{0}' {1}>{2}</a>", 
                    path, i == CurrentPage ? "class='selected'" : "", i));
          }%>
    </div>
</asp:Content>
```

*服务器控件*是一块可重用的功能，类似于用户控件，但通过不同的过程创建——我们在本书的第 3 部分中对此进行了更多解释。Microsoft 在 ASP.NET Framework 中包含了许多现成的服务器控件，用于执行常见任务——`Repeater`控件用于为数据对象集合中的每个项生成相同的一组元素。

![image](img/sq.jpg) **提示** 您可以通过应用它的元素前缀`asp`来判断您正在使用 Microsoft 服务器控件——例如，`asp:Repeater`。

我们使用`ItemType`属性告诉`Repeater`控件我们正在处理什么类型的数据对象，并通过使用`SelectMethod`属性告诉它如何获取数据对象：

```aspx-csharp
. . .
<asp:Repeater ItemType="SportsStore.Models.Product" SelectMethod="GetProducts" 
    runat="server">
. . .
```

在我们的示例中，我们指定了`Product`类，并告诉`Repeater`通过使用代码隐藏类中的`GetProducts`方法来获取数据对象。`ItemType`和`SelectMethod`属性是 ASP.NET 4.5 中新的数据绑定功能的一部分，该功能被称为*强类型数据控件*。在早期版本中，让控件使用应用程序数据的过程相当繁琐。在最新版本中，它已大大简化和改进。

`Repeater`控件将为其从`GetProducts`方法获取的每个数据对象生成包含在其`ItemTemplate`子元素中的内容。我们使用一种特殊的代码块来包含来自数据对象的值，如下所示：

```aspx-csharp
. . .
<h3><%# Item.Name %></h3>
. . .
```

`#`字符告诉 ASP.NET Framework 我们要插入一个数据值。`Item`变量用于引用`Repeater`控件当前正在操作的数据对象——在此片段中，我们需要`Name`属性，因此我们只需调用`Item.Name`。我们不必再处理字符串格式化和组合，因为我们处理的是 HTML 元素而不是 C#语句，这使得 Web 窗体更易于阅读和维护。

使用`Repeater`的效果是，我们创建了一个模板，将数据值插入其中。ASP.NET Framework 擅长处理数据，并且服务器控件包含许多有用的功能，我们将在本书的第 3 部分中深入解释。

### 使数据方法公开

正如我们将在第 12 章中解释的那样，代码隐藏类中的大多数方法都被标记为`protected`——这确保它们可以从 Web 窗体访问，但不能从其他地方访问。但是，在服务器控件上使用`SelectMethod`属性的方法必须是公开的。因此，我们需要对`/Pages/Listing.aspx.cs`代码隐藏文件进行一个简单的更改，如清单 7-16 所示。

***清单 7-16***。使数据方法公开

```csharp
using System;
using System.Collections.
```


```csharp
using System;
using System.Web.SessionState;
using SportsStore.Models;
using SportsStore.Pages.Helpers;

namespace SportsStore.Pages.Helpers
{
    public enum SessionKey
    {
        CART,
        RETURN_URL
    }

    public static class SessionHelper
    {
        public static void Set(HttpSessionState session, SessionKey key, object value)
        {
            session[Enum.GetName(typeof(SessionKey), key)] = value;
        }

        public static T Get<T>(HttpSessionState session, SessionKey key)
        {
            object dataValue = session[Enum.GetName(typeof(SessionKey), key)];
            if (dataValue != null && dataValue is T)
            {
                return (T)dataValue;
            }
            else
            {
                return default(T);
            }
        }

        public static Cart GetCart(HttpSessionState session)
        {
            Cart myCart = Get<Cart>(session, SessionKey.CART);
            if (myCart == null)
            {
                myCart = new Cart();
                Set(session, SessionKey.CART, myCart);
            }
            return myCart;
        }
    }
}
```

添加购物车按钮的 CSS

为了管理购物车按钮的外观，我们将清单 7-17 中所示的样式添加到了 `/Content/Styles.css` 文件中。

***清单 7-17***。在 `/Content/Styles.css` 文件中为购物车按钮定义样式

```css
. . . DIV.item BUTTON {
    color:White; background-color: #333; border: 1px solid black; float: right;
} . . .
```

启动应用程序即可看到这些添加内容的效果。每个产品都带有一个按钮，用于提交母版页中定义的 `form`，如图 7-8 所示。

![9781430242543_Fig07-08.jpg](img/9781430242543_Fig07-08.jpg)

图 7-8。为产品列表添加购物车按钮

创建会话帮助器

ASP.NET 框架包含一个支持*会话状态*的功能，它允许我们将数据与会话关联起来，该会话可以跨越多个请求，可能涉及应用程序中不同的 Web 窗体。这意味着我们可以为每个用户在多次与应用程序交互的过程中保留数据对象——这对于我们的 `Cart` 类来说非常理想。

我们希望每个用户都有自己的购物车，并且希望购物车在请求之间保持持久性。与会话关联的数据在会话过期时（通常是因为用户有一段时间没有发出请求）会被删除，这意味着我们不需要管理 `Cart` 对象的存储或生命周期。

![image](img/sq.jpg) **提示** 每个 Web 应用程序框架都有某种状态机制——它是让我们能够在无状态的 HTTP 请求之上构建应用程序的粘合剂。ASP.NET 框架支持另一种称为*视图状态*的状态机制，我们在第 18 章中进行了描述。

我们可以使用 Web 窗体或代码隐藏类中的 `Session` 属性来访问会话数据，该属性返回一个 `System.Web.SessionState.HttpSessionState` 对象。要向会话状态添加对象，我们在 `Session` 对象上设置一个键的值，如下所示：

```csharp
. . . Session["Cart"] = cart; . . .
```

要再次检索对象，我们只需读取相同的键，如下所示：

```csharp
. . . Cart cart = (Cart)Session["Cart"]; . . .
```

会话状态机制非常有用，但在使用过程中可能会出现一些常见问题，尤其是在有多个程序员的大型项目中。第一类问题出现在处理 `string` 键和 `object` 数据值时。应用程序的不同部分会对不同的数据类型使用相同的键（这会在 `object` 结果进行类型转换时导致问题），或者对相同的数据使用不同的键（这意味着数据被放入了会话状态，但未能正确检索）。正如我们在第 3 章中解释的，这正是泛型类型可以解决的问题。第二个问题是代码重复，即应用程序中多次实现了相同的功能。我们希望避免重复，因为它会使应用程序的测试和维护变得更加困难。

![image](img/sq.jpg) **提示** 默认情况下，会话状态对象存储在 ASP.NET 服务器的内存中，但你可以配置一系列不同的存储方式，包括使用 SQL 数据库。

作为这两类问题的示例，下面是从会话状态获取 `Cart` 对象并在需要时创建一个的代码片段：

```csharp
. . . Cart cart = (Cart)Session["Cart"];
    if (cart == null) {
    cart = new Cart();
    Session["Cart"] = cart;
} . . .
```

这段代码将在应用程序中任何需要使用 `Cart` 对象的 Web 窗体中重复出现。要使这段代码正常工作，我们需要确保始终使用键 `Cart` 来获取或设置会话数据值，并且只将 `Cart` 对象与 `Cart` 键关联。如果创建或管理 `Cart` 对象的方式发生变化，我们需要找到这段代码的每个实例并全部更新。

我们通过创建一个包含一些静态方法来处理会话数据的类来避免这些问题。我们在 `/Pages/Helpers` 文件夹中添加了一个名为 `SessionHelper.cs` 的新类文件。你可以在清单 7-18 中看到此文件的内容。

***清单 7-18***。`/Pages/Helpers/SessionHelper.cs` 的内容

```csharp
using System;
using System.Web.SessionState;
using SportsStore.Models;

namespace SportsStore.Pages.Helpers
{
    public enum SessionKey
    {
        CART,
        RETURN_URL
    }

    public static class SessionHelper
    {
        public static void Set(HttpSessionState session, SessionKey key, object value)
        {
            session[Enum.GetName(typeof(SessionKey), key)] = value;
        }

        public static T Get<T>(HttpSessionState session, SessionKey key)
        {
            object dataValue = session[Enum.GetName(typeof(SessionKey), key)];
            if (dataValue != null && dataValue is T)
            {
                return (T)dataValue;
            }
            else
            {
                return default(T);
            }
        }

        public static Cart GetCart(HttpSessionState session)
        {
            Cart myCart = Get<Cart>(session, SessionKey.CART);
            if (myCart == null)
            {
                myCart = new Cart();
                Set(session, SessionKey.CART, myCart);
            }
            return myCart;
        }
    }
}
```

我们定义了一个名为 `SessionKey` 的 `enum`，其中包含我们将要存储在会话中的数据类型对应的值。有 `CART`（我们将用于 `Cart` 对象）和 `RETURN_URL`（我们用于用户点击 `Continue Shopping` 按钮后将返回的 URL，确保他们的类别和分页值得以保留）的值。

`SessionHelper` 类包含一个 `Set` 方法，该方法将使用 `SessionKey` 值将新的数据对象放入会话状态。`Get<T>` 方法接受一个 `SessionKey` 值并返回相应的数据对象。`Get` 方法有一个泛型类型参数，我们用它来确保预期的数据类型与存储的类型匹配。我们在 `Get<T>` 和 `Set` 方法的基础上创建了 `GetCart` 方法，该方法解决了代码重复问题，并在一个地方为用户管理 `Cart` 对象。

![image](img/sq.jpg) **注意** 像这样的会话帮助器类并不能阻止开发人员在 Web 窗体或代码隐藏类中直接使用 `Session` 属性，但根据我们的经验，它通常能达到预期的效果。我们配置版本控制系统，拒绝任何直接使用 `Session` 属性的文件，这有助于发现任何遗漏的直接使用情况。

处理表单提交

我们在母版页中定义的 `form` 元素将回发到当前页面，在本例中是 `/Pages/Listing.aspx`。我们需要在 `Listing.aspx.cs` 代码隐藏文件中添加一些代码来处理表单提交，并将所选产品添加到用户的购物车中。你可以在[清单 7-19](#9781430242543_Ch07.



### 排版后的内容

使用我们在上一节中定义的`SessionHelper`类（清单 7-19）。**清单 7-19** 将产品添加到购物车

```
using System;
using System.Collections.Generic;
using System.Linq;
using SportsStore.Models;
using SportsStore.Models.Repository;
using SportsStore.Pages.Helpers;
using System.Web.Routing;

namespace SportsStore.Pages {
    public partial class Listing : System.Web.UI.Page {
        private int pageSize = 4;
        private Repository repo = new Repository();

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                int selectedProductId;
                if (int.TryParse(Request.Form["add"], out selectedProductId)) {
                    Product selectedProduct = repo.Products
                        .Where(p => p.ProductID == selectedProductId).FirstOrDefault();
                    if (selectedProduct != null) {
                        SessionHelper.GetCart(Session).AddItem(selectedProduct, 1);
                        SessionHelper.Set(Session, SessionKey.RETURN_URL,
                            Request.RawUrl);

                        Response.Redirect(RouteTable.Routes
                            .GetVirtualPath(null, "cart", null).VirtualPath);
                    }
                }
            }
        }

        // . . . 为简洁起见，省略了其他方法和属性 . . .
    }
}
```

我们从接收到的表单数据中定位所需产品的`id`值，并使用仓库检索相应的`Product`对象。使用`SessionHelper`类，我们获取与用户会话关联的`Cart`，并将所选产品添加到其中。

我们通过使用`Response.Redirect`方法将用户重定向到另一个 URL 来完成对回发的响应。（我们在第 12 章中详细讨论了`Response`属性，但目前只需知道`Redirect`方法向浏览器发送重定向消息即可。）我们重定向浏览器的 URL 是根据路由配置生成的——生成 URL 时仍然有很多`null`，但此版本的`GetVirtualPath`方法从名为`cart`的路由创建 URL。在清单 7-20 中，您可以看到对`/App_Start/RouteConfig.cs`文件的添加，这使得这一点成为可能。

**清单 7-20** 向路由配置添加命名路由

```
using System.Web.Routing;

namespace SportsStore {

    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute(null, "list/{category}/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list", "∼/Pages/Listing.aspx");

            routes.MapPageRoute("cart", "cart", "∼/Pages/CartView.aspx");
        }
    }
}
```

`MapPageRoute`方法的第一个参数指定了路由的名称。我们通常不会在应用程序中命名主要的路由集（这就是它们都是`null`的原因），但这对于将用户从应用程序的一个部分重定向到另一个部分非常有用。新路由增加了对`/cart` URL 的支持，该 URL 由`/Pages/CartView.aspx` Web 窗体处理。我们将很快创建此文件，并用它来显示购物车的内容。

![image](img/sq.jpg) **提示** 费尽周折使用路由系统生成像`/cart`这样的 URL 似乎有点奇怪。毕竟，为什么我们不能直接将`/cart`传递给`Response.Redirect`方法呢？我们这样做是为了能够通过仅更改路由配置来更改映射到`CartView.aspx`页面的 URL，而无需更改依赖该 URL 的 Web 窗体和代码隐藏类。

永远只需要修改一个路由配置类，但可能有数十个 Web 窗体和代码隐藏类。

### 显示购物车内容

如上一节所述，`Listing.aspx` Web 窗体在将产品添加到购物车后，将用户的浏览器重定向到`/cart`路由。现在我们需要创建将用于处理此 URL 的 Web 窗体。我们在`SportsStore`项目的`Pages`文件夹中添加了一个名为`CartView.aspx`的新 Web 窗体。在清单 7-21 中，您可以看到`CartView.aspx.cs`代码隐藏文件的内容。

**清单 7-21** `/Pages/CartView.aspx.cs`文件的内容

```
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Pages.Helpers;

namespace SportsStore.Pages {
    public partial class CartView : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

        }

        public IEnumerable<CartLine> GetCartLines() {
            return SessionHelper.GetCart(Session).Lines;
        }

        public decimal CartTotal {
            get {
                return SessionHelper.GetCart(Session).ComputeTotalValue();
            }
        }

        public string ReturnUrl {
            get {
                return SessionHelper.Get<string>(Session, SessionKey.RETURN_URL);
            }
        }
    }
}
```

此类提供了一个方法和一对属性，我们将需要它们来显示购物车的内容。在此清单中，您可以更清楚地看到我们如何使用`SessionHelper`类——我们将`Session`属性的值传递给`GetCart`和`Get<T>`方法以获取所需的会话数据对象，并且我们不必担心对象类型的转换，或者在不存在`Cart`对象时创建一个。

在清单 7-22 中，您可以看到`/Pages/CartView.aspx` Web 窗体的内容，它使用代码隐藏类中的方法和属性向用户显示购物车的内容。

**清单 7-22** `CartView.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="CartView.aspx.cs"
    Inherits="SportsStore.Pages.CartView" MasterPageFile="∼/Pages/Store.Master" %>

<asp:Content ID="Content1" ContentPlaceHolderID="bodyContent" runat="server">
    <div id="content">
        <h2>Your cart</h2>
        <table id="cartTable">
            <thead><tr>
                <th>Quantity</th>
                <th>Item</th>
                <th>Price</th>
                <th>Subtotal</th>
            </tr></thead>
            <tbody>
                <asp:Repeater ItemType="SportsStore.Models.CartLine"
                    SelectMethod="GetCartLines" runat="server">
                    <ItemTemplate>
                        <tr>
                            <td><%# Item.Quantity %></td>
                            <td><%# Item.Product.Name %></td>
                            <td><%# Item.Product.Price.ToString("c")%></td>
                            <td><%# ((Item.Quantity *
                                Item.Product.Price).ToString("c"))%></td>
                        </tr>
                    </ItemTemplate>
                </asp:Repeater>
            </tbody>
            <tfoot><tr>
                <td colspan="3">Total:</td>
                <td><%= CartTotal.ToString("c") %></td>
            </tr></tfoot>
        </table>
        <p class="actionButtons">
            <a href="<%= ReturnUrl %>">Continue shopping</a>
        </p>
    </div>
</asp:Content>
```

此 Web 窗体基于我们已经介绍过的技术构建。我们在`Page`声明中使用了`MasterPageFile`属性来指定应使用`Store.Master`页面。这为我们提供了与`Listing.aspx`页面一致的外观。



我们按照第 6 章（并在第 3 部分中详细讨论）所述，将想要显示的标记放在一个`Content`控件中。我们使用`Repeater`控件来显示各个`CartLine`对象的详细信息，这些对象是通过数据绑定功能从`GetCartLines`代码隐藏方法中获取的。其他数据值则通过代码块获取，这些代码块显示了我们定义的代码隐藏属性的值。这很好地演示了如何利用几个核心的 Web Forms 技术来构建应用程序。

显示购物车内容的最后一步是设置 HTML 元素的样式。在清单 7-23 中，您可以看到我们对`/Content/Styles.css`文件所做的添加。（这些样式应用于`CartView.aspx`文件，因为我们在第 6 章的`Store.Master`母版页中添加了指向 CSS 样式表的链接元素。）

**清单 7-23.** 为购物车向`Styles.css`文件添加样式

```
. . .
H2 { margin-top: 0.3em }
#cartTable { width: 90%;}
#cartTable TFOOT TD { border-top: 1px dotted gray; font-weight: bold; }
#cartTable thead th { text-align: right;}
#cartTable thead th:first-child { text-align: center;}
#cartTable thead th:nth-child(2) { text-align: left;}
#cartTable tbody td { text-align: right;}
#cartTable tbody td:first-child { text-align: center;}
#cartTable tbody td:nth-child(2) { text-align: left;}
#cartTable tfoot tr td { text-align: right;}
p.actionButtons { text-align: center;}
.actionButtons A, button.actionButtons {
    font: .8em Arial; color: White; margin: .5em;
    text-decoration: none; padding: .15em 1.5em .2em 1.5em;
    background-color: #353535; border: 1px solid black; }
. . .
```

### 测试购物车

启动应用程序并浏览产品列表。点击您感兴趣产品的`Add to Cart`按钮，您将看到购物车视图，如图图 7-9 所示。

![9781430242543_Fig07-09.jpg](img/9781430242543_Fig07-09.jpg)

图 7-9. 将产品添加到购物车

点击`Continue Shopping`按钮返回产品页面，您可以在该页面上点击`Add to Cart`按钮。产品按照添加到客户端的顺序显示，同时显示每项小计和总计。

### 本章小结

在本章中，我们扩展了`SportsStore`应用程序的基本功能。我们应用了 URL 路由来引入一个更新、更简洁的 URL 模式，使用了母版页来为整个应用程序添加一致的样式，并向您展示了如何使用用户控件来创建可重用的功能块。我们还向您介绍了`Repeater`服务器控件，我们用它来清理代码块并创建更易于阅读和维护的标记。

我们利用 ASP.NET 框架的会话状态功能在请求之间共享购物车数据，并向您展示了我们处理状态数据的方法。我们通过构建一个用户可以添加产品的购物车来结束本章。在第 8 章中，我们将完成购物车的功能并添加对商店结账的支持。

# 第 8 章

![image](img/frontdot.jpg)

# SportsStore：完成购物车

在本章中，我们将通过完成购物车并添加提交和验证订单的支持，来完成`SportsStore`应用程序面向用户的部分。

### 移除不需要的购物车商品

我们需要为用户提供从购物篮中移除商品的方法。在清单 8-1 中，您可以看到我们如何为购物车中的每个商品向`CartView.aspx` Web 窗体添加了`Remove`按钮。

**清单 8-1.** 添加从购物车中移除产品的支持

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="CartView.aspx.cs"
    Inherits="SportsStore.Pages.CartView" MasterPageFile="∼/Pages/Store.Master" %>

<asp:Content ID="Content1" ContentPlaceHolderID="bodyContent" runat="server">
    <div id="content">
        <h2>您的购物车</h2>
        <table id="cartTable">
            <thead><tr>
                <th>数量</th>
                <th>商品</th>
                <th>价格</th>
                <th>小计</th>
            </tr></thead>
            <tbody>
                <asp:Repeater ItemType="SportsStore.Models.CartLine"
                    SelectMethod="GetCartLines" runat="server">
                    <ItemTemplate>
                        <tr>
                            <td><%# Item.Quantity %></td>
                            <td><%# Item.Product.Name %></td>
                            <td><%# Item.Product.Price.ToString("c")%></td>
                            <td><%# ((Item.Quantity *
                                Item.Product.Price).ToString("c"))%></td>
                            <td>
                                <button type="submit" class="actionButtons" name="remove"
                                    value="<%#Item.Product.ProductID %>">移除</button>
                            </td>
                        </tr>
                    </ItemTemplate>
                </asp:Repeater>
            </tbody>
            <tfoot><tr>
                <td colspan="3">总计：</td>
                <td><%= CartTotal.ToString("c") %></td>
            </tr></tfoot>
        </table>
        <p class="actionButtons">
            <a href="<%= ReturnUrl %>">继续购物</a>
        </p>
    </div>
</asp:Content>
```

我们在`Repeater`控件的`ItemTemplate`部分添加了一个`type`属性为`submit`的`button`元素，并使用数据绑定将`value`属性设置为产品 ID。中继器将为购物车中的每个产品创建一个`button`元素。点击这些按钮中的任何一个，都会将母版页中定义的表单提交到服务器。

在清单 8-2 中，您可以看到我们如何更新了`CartView.aspx.cs`代码隐藏文件，以处理点击某个`Remove`按钮时收到的 HTTP POST 请求。我们使用`Request.Form`从表单中定位`remove`值——这将给出用户希望移除的产品的 ID。我们使用该 ID 从存储库中获取一个`Product`对象，然后获取`Cart`并调用`RemoveLine`方法。

**清单 8-2.** 处理表单提交以从购物车中移除商品

```
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Pages.Helpers;
using SportsStore.Models.Repository;
using System.Linq;

namespace SportsStore.Pages {
    public partial class CartView : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                Repository repo = new Repository();
                int productId;
                if (int.TryParse(Request.Form["remove"], out productId)) {
                    Product productToRemove = repo.Products
                        .Where(p => p.ProductID == productId).FirstOrDefault();
                    if (productToRemove != null) {
                        SessionHelper.GetCart(Session).RemoveLine(productToRemove);
                    }
                }
            }
        }

        public IEnumerable<CartLine> GetCartLines() {
            return SessionHelper.GetCart(Session).Lines;
        }

        public decimal CartTotal {
            get {
                return SessionHelper.GetCart(Session).ComputeTotalValue();
            }
        }

        public string ReturnUrl {
            get {
                return SessionHelper.Get<string>(Session, SessionKey.
```



```  
RETURN_URL);  
}  
}  
}  
```  

这段代码按预期工作，利用 Web Forms 对处理 POST 请求的支持来访问我们的 `Cart` 和 `Product` 对象。然而，目前我们的 `Remove` 按钮并未按预期方式工作。

### 理解视图状态

为了说明问题，启动应用程序，向购物车中添加两三个商品，然后点击其中一个 `Remove` 按钮。你会看到总价正确更新了，但所选商品仍然保留在购物车中，如图 8-1 所示。

![9781430242543_Fig08-01.jpg](img/9781430242543_Fig08-01.jpg)

图 8-1. 购物车中使用 Remove 按钮时的意外行为

我们遇到了 ASP.NET Framework 中最容易被误解和滥用的功能之一：*视图状态*。我们将在第 18 章和第 22 章中详细解释视图状态功能，但其基本思想是：Web 应用程序的状态包含在一个隐藏的 `input` 元素中，并作为响应的一部分发送给浏览器。视图状态数据用于在多个请求之间提供连续性，类似于会话状态，但由客户端存储，并作为发送给服务器的表单数据的一部分提交。

如果你使用浏览器的 F12 工具（我们在第 5 章中介绍过）查看购物车中有商品时浏览器显示的 HTML，你会看到视图状态元素：

```  
...  
<div class="aspNetHidden">  
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value="2lH+baB1su22NLKqY0GX+TXd9FL6vFegSUa/utx7tuA9rNdNUiWySbSWOY7yq+Xhq8dKjTAptcHPngVBWaCaosBdxw1HLphHa5B6g2+iGwPJDoj73hvVIJ9SZCeWCLQgfCKy3gOWPC3oUQgwagEWvb/7xrD9QPV3nZzYQsLvyQ1JMu1mjvEVD8N+9USiySi7kkaQNRH7mBSdBqjt6qrXM6OkMbhcsG5niw6/ry5WCyQ1SsXfWkEKIiMktz6kNqGk9sMKAsA2KIeVjWlX5+kKadIFoLllT+jR7r0gl65rQ+7fdh7OYWk1qPjmqGaG+6lD" />  
</div>  
...  
```  

这些数据被添加到发送给浏览器的 HTML 中，以便 `Repeater` 控件可以缓存其正在显示的购物车数据，而不是从会话状态中的最新 `Cart` 对象请求数据。我们知道 `Cart` 对象被正确修改了，因为购物车总价正确更新了——这个值没有缓存在视图状态中，因为它是在 `Repeater` 控件之外生成的。

![image](img/sq.jpg) **注意**   如果你有很多使用视图状态的控件，那么添加到每个请求中的数据量可能会很大。这是 Web Forms 的主要批评点之一。视图状态复制了我们已经发送给浏览器的 HTML 元素中包含的数据，并且需要更多带宽来向用户传递内容。对于内网应用程序来说，这不算大问题，但我们需要关注为互联网应用程序生成的流量。视图状态数据很快就会成为一个问题。这并不是说视图状态功能没有用，而是应该谨慎且有节制地使用——而默认情况并非如此。我们将在第 32 章中回到这个话题。

### 禁用视图状态

我们可以通过将 `EnableViewState` 属性设置为 `false` 来阻止 `Repeater` 控件使用视图状态数据，如清单 8-3 所示。这一更改会强制 `Repeater` 控件从 `Cart` 对象加载新数据，而不是使用隐藏在发送给浏览器的 HTML 中的缓存副本。

![image](img/sq.jpg) **注意**   你可能会想，为什么会有人认为视图状态是个好主意。我们只能说，微软当时非常热衷于尝试为 Web 应用程序重现 Visual Basic 应用程序开发体验，这延伸到了有状态用户界面。思考视图状态功能的最佳方式是，它是另一个时代的遗物，在现代 Web 应用程序中偶尔会有用。

***清单 8-3***.  在 CartView.aspx 文件中为 Repeater 控件禁用视图状态

```  
...  
<asp:Repeater ItemType="SportsStore.Models.CartLine"  
    SelectMethod="GetCartLines" runat="server"EnableViewState="false">  
    <ItemTemplate>  
        <tr>  
            <td><%# Item.Quantity %></td>  
            <td><%# Item.Product.Name %></td>  
            <td><%# Item.Product.Price.ToString("c")%></td>  
            <td><%# ((Item.Quantity *  
                Item.Product.Price).ToString("c"))%></td>  
            <td>  
                <button type="submit" class="actionButtons" name="remove"  
                    value="<%#Item.Product.ProductID %>">Remove</button>  
            </td>  
        </tr>  
    </ItemTemplate>  
</asp:Repeater>  
...  
```  

以这种方式应用 `EnableViewState` 属性只会影响单个控件。（在第 18 章和第 32 章中，我们将展示如何为 Web Form 中的所有控件以及整个应用程序禁用视图状态。）一旦应用了 `EnableViewStart` 属性，你可以重新测试 `Remove` 按钮——你会看到行为符合预期，购物车内容和总价都正确更新了，如图 8-2 所示。

![9781430242543_Fig08-02.jpg](img/9781430242543_Fig08-02.jpg)

图 8-2. 在 Repeater 控件上禁用视图状态的效果

### 添加购物车摘要

我们有了一个可用的购物车，但在将购物车集成到界面方面存在一个问题。客户只能通过查看购物车视图 Web Form 来了解购物车中的内容。而他们只能通过向购物车添加新商品来查看购物车视图 Web Form。

为了解决这个问题，我们将添加一个显示购物车内容摘要的小部件，点击它可以显示购物车内容。我们将采用与添加类别导航小部件类似的方式来实现——即作为用户控件添加到母版页中。但我们想强调的是，Web Forms 开发并不全是关于代码片段和视图状态，我们想向你展示如何直接操作发送给浏览器的 HTML 元素。

我们在 `SportsStore` 项目的 `Controls` 文件夹中添加了一个名为 `CartSummary.ascx` 的新 `Web 用户控件`，并添加了清单 8-4 中所示的标记。

***清单 8-4***.  `/Pages/CartSummary.ascx` Web 控件文件的内容

```  
<%@ Control Language="C#" AutoEventWireup="true" CodeBehind="CartSummary.ascx.cs"  
    Inherits="SportsStore.Controls.CartSummary" %>  

<div id="cartSummary">  
    <span class="caption">  
        <b>您的购物车：</b>  
        <span id="csQuantity" runat="server"></span> 件商品，  
        <span id="csTotal" runat="server"></span>  
    </span>  
    <a id="csLink" runat="server">结算</a>  
</div>  
```  

我们尽可能保持标记简单——有两个 `span` 元素，用于显示购物车中的商品总数和总价值。我们还添加了一个锚点（`a`）元素，我们将对其进行配置，以便点击它可将用户带到 `CartView.aspx` Web Form。

我们将通过代码隐藏类来配置这些元素。为此，我们必须确保为每个元素应用 `runat` 属性，并将其值设置为 `server`。当 ASP.NET Framework 处理 Web Form 或用户控件时，它会为找到的每个具有 `runat` 属性的 HTML 元素创建变量。`id` 属性值用作变量名，这意味着清单中显示的标记将生成名为 `csQuantity` 和 `csTotal` 的变量（代表 `span` 元素），以及名为 `csLink` 的变量（代表 `a` 元素）。你可以在 `CartSummary.ascx` 中看到我们如何使用这些变量。



`cs` 代码隐藏文件位于清单 8-5。

**清单 8-5.** `/Controls/CartSummary.ascx.cs` 文件的内容

```
using System;
using System.Linq;
using System.Web.Routing;
using SportsStore.Models;
using SportsStore.Pages.Helpers;

namespace SportsStore.Controls {
    public partial class CartSummary : System.Web.UI.UserControl {

        protected void Page_Load(object sender, EventArgs e) {
            Cart myCart = SessionHelper.GetCart(Session);
            csQuantity.InnerText = myCart.Lines.Sum(x => x.Quantity).ToString();
            csTotal.InnerText = myCart.ComputeTotalValue().ToString("c");
            csLink.HRef = RouteTable.Routes.GetVirtualPath(null, "cart",
                null).VirtualPath;
        }
    }
}
```

我们通过 ASP.NET 框架创建的变量来配置每个元素。这些变量返回 `System.Web.UI.HtmlControls` 命名空间中的对象；诸如 `span` 之类的简单元素由 `HtmlGenericControl` 类的实例表示，而更复杂的元素则有各自的类来表示。例如，`a` 元素由 `HtmlAnchor` 类表示，该类定义了用于配置 `a` 元素独特属性的属性。在清单 8-5 中，我们使用 `HRef` 属性来设置 `href` 属性的值，从而配置链接，使其使用我们的路由方案 URL 向用户显示购物车内容。

![image](img/sq.jpg) **提示** 使用对象来表示标记中的元素，类似于使用 JavaScript 在浏览器中导航内容的文档对象模型（DOM）API，如果你编写过任何客户端脚本，可能对此已经熟悉。

### 定义 CSS 样式

与我们向应用程序添加的每一项内容一样，我们需要为汇总购物车的元素定义一些 CSS 样式。在清单 8-6 中，你可以看到我们添加到 `/Content/Styles.css` 文件中的样式。

**清单 8-6.** 向 `/Content/Styles.css` 文件添加样式以支持购物车摘要

```
...
DIV#cartSummary {
float:right;
margin: .8em;
color: Silver;
  background-color: #555;
padding: .5em .5em .5em 1em;
}
DIV#cartSummary A {
text-decoration: none;
padding: .4em 1em .4em 1em;
line-height:2.1em;
  margin-left: .5em;
background-color: #333;
color:White;
border: 1px solid black;}
...
```

### 应用购物车摘要控件

要应用 `CartSummary` 控件，我们使用 `Register` 指令告知 ASP.NET 框架有关用户控件的信息，然后添加一个元素来指定控件出现的位置。我们希望 `CartSummary` 控件在整个应用程序中显示，因此我们修改了 `/Pages/Store.Master` 文件，如清单 8-7 所示。

**清单 8-7.** 将 `CartSummary` 用户控件应用于母版页

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Store.master.cs"
    Inherits="SportsStore.Pages.Store" %>

<%@ Register TagPrefix="SS" TagName="CatLinks" Src="∼/Controls/CategoryList.ascx" %>
<%@ Register TagPrefix="SS" TagName="CartSummary" Src="∼/Controls/CartSummary.ascx" %>

<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>SportsStore</title>
    <link rel="stylesheet" href="/Content/Styles.

css" />
</head>
<body>
    <form id="form1" runat="server">
        <div id="header">
            <SS:CartSummary runat="server" />
            <div class="title">SPORTS STORE</div>
        </div>
        <div id="categories">
            <SS:CatLinks runat="server" />
        </div>
        <div>
            <asp:ContentPlaceHolder ID="bodyContent" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```

现在，用户可以在整个应用程序中看到其购物车的摘要，并随时查看购物车内容，如图 8-3 所示。

![9781430242543_Fig08-03.jpg](img/9781430242543_Fig08-03.jpg)

图 8-3. 显示购物车摘要

### 整合用户控件声明

我们不喜欢在 Web Form 和母版页文件中使用 `Register` 指令。在复杂的应用程序中，可能会有很多用户控件，最终我们会在整个应用程序中重复相同的 `Register` 信息。更好的方法是在 `Web.config` 文件中声明我们的用户控件，这意味着它们将在整个应用程序中可用，而无需 `Register` 指令。在清单 8-8 中，你可以看到我们如何在 `Web.config` 文件的 `system.web` 部分声明了两个用户控件。

**清单 8-8.** 在 `Web.config` 文件中声明用户控件

```
...
<system.web>
  <globalization culture="en-US" uiCulture="en-US" />
  <compilation debug="true" targetFramework="4.5" />
  <httpRuntime targetFramework="4.5" />
  <pages>
    <controls>
      <add tagPrefix="SS" tagName="CatLinks" src="∼/Controls/CategoryList.ascx"/>
      <add tagPrefix="SS" tagName="CartSummary" src="∼/Controls/CartSummary.ascx"/>
    </controls>
  </pages>
</system.web>
...
```

我们对控件使用了相同的标记前缀和名称。在 `Web.config` 文件中定义它们意味着我们可以在整个应用程序中应用控件，而无需单独的 `Register` 指令。清单 8-9 展示了我们如何从 `Store.Master` 文件中移除这些指令。

**清单 8-9.** 从 `/Pages/Store.Master` 文件中移除用户控件的 `Register` 指令

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Store.master.cs"
    Inherits="SportsStore.Pages.Store" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>SportsStore</title>
    <link rel="stylesheet" href="/Content/Styles.css" />
</head>
<body>
    <form id="form1" runat="server">
        <div id="header">
            <SS:CartSummary runat="server" />
            <div class="title">SPORTS STORE</div>
        </div>
        <div id="categories">
            <SS:CatLinks runat="server" />
        </div>
        <div>
            <asp:ContentPlaceHolder ID="bodyContent" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```

我们最终得到了一个更专注于内容的母版页，并且有一个单一的位置来应用对控件声明的更改。

![image](img/sq.jpg) **提示** 你不能使用 `Web.config` 文件来声明与使用它们的 Web Form 或母版页位于同一目录中的用户控件——这就是我们使用单独的 `Controls` 文件夹的原因。

### 提交订单

我们已经到达 `SportsStore` 中最终的客户功能：结账并完成订单。在以下部分中，我们将扩展项目以支持捕获用户的配送详细信息，并添加一个处理这些详细信息的特性。

#### 扩展数据库和数据模型

我们将基于现有数据库进行构建，添加额外的表来记录用户订单的详细信息和配送信息。



要更新数据库，请打开 Visual Studio 的 `Database Explorer` 窗口，右键点击 `EFDbContext (SportsStore)` 项，然后从弹出窗口中选择 `New Query`。将清单 8-10 中显示的 SQL 语句输入到打开的窗口的文本区域中。

**清单 8-10.** 用于扩展 SportsStore 数据库的 SQL 语句

```sql
CREATE TABLE [dbo].[Orders] (
    [OrderId]    INT            IDENTITY (1, 1) NOT NULL,
    [Name]       NVARCHAR (MAX) NULL,
    [Line1]      NVARCHAR (MAX) NULL,
    [Line2]      NVARCHAR (MAX) NULL,
    [Line3]      NVARCHAR (MAX) NULL,
    [City]       NVARCHAR (MAX) NULL,
    [State]      NVARCHAR (MAX) NULL,
    [GiftWrap]   BIT            NOT NULL,
    [Dispatched] BIT            NOT NULL,
    CONSTRAINT [PK_dbo.Orders] PRIMARY KEY CLUSTERED ([OrderId] ASC)
);

CREATE TABLE [dbo].[OrderLines] (
    [OrderLineId]       INT IDENTITY (1, 1) NOT NULL,
    [Quantity]          INT NOT NULL,
    [Product_ProductID] INT NULL,
    [Order_OrderId]     INT NULL,
    CONSTRAINT [PK_dbo.OrderLines] PRIMARY KEY CLUSTERED ([OrderLineId] ASC),
    CONSTRAINT [FK_dbo.OrderLines_dbo.Products_Product_ProductID] FOREIGN KEY
        ([Product_ProductID]) REFERENCES [dbo].[Products] ([ProductID]),
    CONSTRAINT [FK_dbo.OrderLines_dbo.Orders_Order_OrderId] FOREIGN KEY ([Order_OrderId])
        REFERENCES [dbo].[Orders] ([OrderId])
);
```

输入 SQL 后，在文本区域中右键点击，然后从弹出窗口中选择 `Execute`。点击 `Database Explorer` 窗口中的 `Refresh` 图标，您将看到两个新表 `OrderLines` 和 `Orders` 已添加到数据库中，如图 8-4 所示。

![9781430242543_Fig08-04.jpg](img/9781430242543_Fig08-04.jpg)

图 8-4. 向 SportsStore 数据库添加新表

![image](img/sq.jpg) **提示** 我们在本书附带的源代码下载中包含了本章和第 6 章需要执行的 SQL 语句，这样您就不必从清单中手动输入。您可以从 `http://Apress.com` 获取下载。

我们将使用 `Orders` 表来存储订单的配送详细信息，并使用 `OrderLines` 表来存储构成订单的产品的详细信息。我们在 `OrderLines` 表与 `Orders` 和 `Products` 表之间定义了外键关系，以便更轻松地处理数据。

### 添加数据模型类

我们需要在 `Models` 文件夹中创建类，以表示 `Orders` 和 `OrderLines` 表中的行。我们创建了一个名为 `Order.cs` 的新类，其内容见清单 8-11。

**清单 8-11.** `/Models/Order.cs` 文件的内容

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace SportsStore.Models
{
    public class Order {
        public int OrderId { get; set; }
        public string Name { get; set; }
        public string Line1 { get; set; }
        public string Line2 { get; set; }
        public string Line3 { get; set; }
        public string City { get; set; }
        public string State { get; set; }
        public bool GiftWrap { get; set; }
        public bool Dispatched { get; set; }
        public virtual List<OrderLine> OrderLines { get; set; }
    }

    public class OrderLine {
        public int OrderLineId { get; set; }
        public Order  Order { get; set; }
        public Product Product { get; set; }
        public int Quantity { get; set; }
    }
}
```

我们在同一个文件中定义了 `Order` 和 `OrderLine` 类。

我们利用了 Entity Framework 的功能，通过对象属性来表达表之间的关系，这就是为什么 `OrderLine` 类定义了 `Product` 和 `Order` 属性（而不是 `int` 值）来保存 `Products` 和 `Orders` 表中行的键。Entity Framework 会自动使用外键定位其他表中的行，并用 C# 对象表示它们。类似地，在 `Order` 类中对 `OrderLines` 属性应用 `virtual` 关键字，会使 Entity Framework 加载与订单关联的所有 `OrderLine` 行，并用 `OrderLine` 对象列表来表示它们。

![image](img/sq.jpg) **提示** 我们只是浅尝辄止地介绍了 Entity Framework。您可以在 `http://msdn.microsoft.com/en-gb/data/ef.aspx` 了解更多关于其功能的信息。

### 扩展上下文和仓储类

我们需要在上下文和仓储类中为新的数据模型类添加支持。在清单 8-12 中，您可以看到我们对 `/Models/Repository/EFDbContext.cs` 类文件所做的更改。

**清单 8-12.** 扩展数据库上下文类

```csharp
using System.Data.Entity;

namespace SportsStore.Models.Repository
{
    public class EFDbContext : DbContext {
        public DbSet<Product> Products { get; set; }
        public DbSet<Order> Orders { get; set; }
    }
}
```

我们添加了一个名为 `Orders` 的新属性，以添加对 `Products` 表的支持。我们不需要为 `OrderLines` 表添加属性，因为我们不会直接操作它。Entity Framework 处理外键关系的方式意味着 `OrderLine` 对象将通过它们关联的 `Order` 对象自动处理。

在定义了 Entity Framework 用于提供对 `Orders` 表访问权限的属性之后，我们可以更新 `/Models/Repository/Repository.cs` 类文件，以便能够读取和写入 `Order` 和 `OrderLine` 对象。您可以在清单 8-13 中看到这些更改。

**清单 8-13.** 向 `Repository` 类添加对 `Order` 和 `OrderLine` 对象的支持

```csharp
using System.Collections.Generic;
using System.Data.Entity;
using System.Linq;

namespace SportsStore.Models.Repository
{
    public class Repository {
        private EFDbContext context = new EFDbContext();

        public IEnumerable<Product> Products {
            get { return context.Products; }
        }

        public IEnumerable<Order> Orders {
            get { return context.Orders
                .Include(o => o.OrderLines
                    .Select(ol => ol.Product)); }
        }

        public void SaveOrder(Order order) {
            if (order.OrderId == 0) {
                order = context.Orders.Add(order);

                foreach (OrderLine line in order.OrderLines) {
                    context.Entry(line.Product).State
                        = System.Data.EntityState.Modified;
                }

            } else {
                Order dbOrder = context.Orders.Find(order.OrderId);
                if (dbOrder != null) {
                    dbOrder.Name = order.Name;
                    dbOrder.Line1 = order.Line1;
                    dbOrder.Line2 = order.Line2;
                    dbOrder.Line3 = order.Line3;
                    dbOrder.City = order.City;
                    dbOrder.State = order.State;
                    dbOrder.JpgtWrap = order.JpgtWrap;
                    dbOrder.Dispatched = order.Dispatched;
                }
            }
            context.SaveChanges();
        }
    }
}
```

`Orders` 属性返回 `Orders` 数据库表中行的枚举，其中每一行都由一个 `Order` 对象表示。



`Include`和`Select`方法确保我们在查询数据库时加载与每个`OrderLine`关联的`Product`对象。`SaveOrder`方法允许我们存储新的`Order`对象或修改现有的对象。我们可以检测尚未存储的新`Order`对象，因为它们的`OrderId`属性被设置为零。为表示现有表行而创建的`Order`对象将具有非零的`OrderId`值，该值由数据库服务器分配。

我们最终通过 C#对象获得了一种相当自然的处理表行和关系的方法。当我们更新上下文和存储库类时，必须了解 Entity Framework 的操作方式，但这些细节对`SportsStore`应用程序的其余部分是隐藏的。这使我们能够自由地通过仅更改几个类来调整 Entity Framework 的设置方式（或完全用竞争性的 ORM 系统替换它）。

### 添加结账链接和 URL

我们需要为用户提供一种方式来结算其购物车中的内容，这意味着向`CartView.aspx` Web 窗体添加一个链接，该链接将引导他们进入结账流程的起点。

我们希望用户遵循的链接与我们创建的其余 URL 模式相匹配，因此我们需要扩展路由配置。在清单 8-14 中，您可以看到我们在`/App_Start/RouteConfig.cs`文件中定义的新 URL。

***清单 8-14***. 在路由配置中添加对新 URL 的支持

```
using System.Web.Routing;
//namespace SportsStore.App_Start { namespace SportsStore {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute(null, "list/{category}/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list", "∼/Pages/Listing.aspx");

            routes.MapPageRoute("cart", "cart", "∼/Pages/CartView.aspx");
            routes.MapPageRoute("checkout", "checkout", "∼/Pages/Checkout.aspx");
        }
    }
}
```

我们的新语句将`/checkout` URL 映射到`Pages`文件夹中名为`Checkout.aspx`的 Web 窗体——该 Web 窗体目前还不存在，但我们很快就会创建它。

现在我们已经有了一个可以生成所需 URL 的路由，我们可以将`Checkout`链接添加到购物车中。在清单 8-15 中，您可以看到我们对`/Pages/CartView.aspx` Web 窗体文件所做的更改。

***清单 8-15***. 向 CartView Web 窗体添加结账链接

```
...
<p class="actionButtons">
    <a href="<%= ReturnUrl %>">继续购物</a>
    <a href="<%= CheckoutUrl %>">结账</a>
</p>
...
```

我们没有列出`CartView.aspx`文件的完整内容，因为更改非常小——我们添加了一个`a`元素，其`href`属性设置为一个名为`CheckoutUrl`的新代码隐藏属性的值。在清单 8-16 中，您可以看到我们如何在`CartView.aspx.cs`代码隐藏文件中定义`CheckoutUrl`属性。

***清单 8-16***. 在 CartView.aspx.cs 代码隐藏文件中定义 CheckoutUrl 属性

```
using System;
using System.Collections.Generic;
using SportsStore.Models;
using SportsStore.Pages.Helpers;
using SportsStore.Models.Repository;
using System.Linq;
using System.Web.Routing;

namespace SportsStore.Pages {
    public partial class CartView : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                Repository repo = new Repository();
                int productId;
                if (int.TryParse(Request.Form["remove"], out productId)) {
                    Product productToRemove = repo.Products
                        .Where(p => p.ProductID == productId).FirstOrDefault();
                    if (productToRemove != null) {
                        SessionHelper.GetCart(Session).RemoveLine(productToRemove);
                    }
                }
            }
        }

        public IEnumerable<CartLine> GetCartLines() {
            return SessionHelper.GetCart(Session).Lines;
        }

        public decimal CartTotal {
            get {
                return SessionHelper.GetCart(Session).ComputeTotalValue();
            }
        }

        public string ReturnUrl {
            get {
                return SessionHelper.Get<string>(Session, SessionKey.RETURN_URL);
            }
        }

        public string CheckoutUrl {
            get {
                return RouteTable.Routes.GetVirtualPath(null, "checkout",
                    null).VirtualPath;
            }
        }
    }
}
```

我们使用与之前链接相同的技术从路由配置生成属性值。我们将在第 23 章和第 24 章中讨论路由系统的细节，但我们使用路由系统是为了能够仅通过更改路由配置来更改应用程序的 URL 模式，而无需修改任何 Web 窗体、用户控件或代码隐藏类。您可以在图 8-5 中看到`Checkout`链接，我们的 CSS 样式将其显示为一个按钮。

![9781430242543_Fig08-05.jpg](img/9781430242543_Fig08-05.jpg)

图 8-5. 向 CartView.aspx Web 窗体添加结账链接

### 处理订单

我们在`Pages`文件夹中创建了一个名为`Checkout.aspx`的新 Web 窗体来处理结账流程。您可以在清单 8-17 中看到新文件的内容。

***清单 8-17***. Checkout.aspx 文件的内容

```
<%@ Page Title="" Language="C#" MasterPageFile="∼/Pages/Store.Master" AutoEventWireup="true" CodeBehind="Checkout.aspx.cs"
    Inherits="SportsStore.Pages.Checkout" %>

<asp:Content ID="Content1" ContentPlaceHolderID="bodyContent" runat="server">
<div id="content">
    <div id="checkoutForm" class="checkout" runat="server">
        <h2>立即结账</h2>
        请输入您的详细信息，我们将尽快发货！

        <div id="errors">
            <asp:ValidationSummary runat="server"/>
        </div>

        <h3>收货人</h3>
        <div>
            <label for="name">姓名：</label>
            <input id="name" name="name" />
        </div>

        <h3>地址</h3>
        <div><label for="line1">地址行 1：</label><input id="line1" name="line1" /></div>
        <div><label for="line2">地址行 2：</label><input id="line2" name="line2" /></div>
        <div><label for="line3">地址行 3：</label><input id="line3" name="line3" /></div>
        <div><label for="city">城市：</label><input id="city" name="city" /></div>
        <div><label for="state">州/省：</label><input id="state" name="state" /></div>

        <h3>选项</h3>
        <input type="checkbox" id="giftwrap" name="giftwrap" value="true"/>
        将这些商品包装成礼品？

        <p class="actionButtons">
            <button class="actionButtons" type="submit">完成订单</button>
        </p>
    </div>
    <div id="checkoutMessage" runat="server">
        <h2>感谢！</h2>
        感谢您下单。我们将尽快发货。
    </div>
</div>
</asp:Content>
```

此 Web 窗体由两个内容部分组成，每个部分都包含在一个`div`元素中，我们已将该元素的`runat`属性设置为`server`，以便我们可以在代码隐藏类中操作这些元素。



一个部分包含收集用户所需信息的`input`元素，另一个部分包含结账流程完成时显示的简单消息。在其他方面，我们使用了标准标记来创建 HTML 表单。（提醒一下，`form`元素是在第 7 章创建的母版页中定义的。）为了设置我们创建的元素的样式，我们将清单 8-18 中显示的样式添加到了`/Content/Styles.css`文件中。

**清单 8-18**。为结账表单定义 CSS 样式

```
...
.checkout label { display: inline-block; width: 50px; text-align: right;}
.checkout div input { width: 200px; margin: 2px;}
#errors { color: red;}
...
```

在清单 8-19 中，你可以看到我们如何在`/Pages/Checkout.aspx.cs`代码隐藏文件中处理 Web 表单的请求。

**清单 8-19**。`/Pages/Checkout.aspx`文件的内容

```
using System;
using System.Collections.Generic;
using System.Web.ModelBinding;
using SportsStore.Models;
using SportsStore.Models.Repository;
using SportsStore.Pages.Helpers;

namespace SportsStore.Pages {
    public partial class Checkout : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            checkoutForm.Visible = true;
            checkoutMessage.Visible = false;

            if (IsPostBack) {
                Order myOrder = new Order();
                if (TryUpdateModel(myOrder,
                  new FormValueProvider(ModelBindingExecutionContext))) {

                    myOrder.OrderLines = new List<OrderLine>();

                    Cart myCart = SessionHelper.GetCart(Session);
                    foreach (CartLine line in myCart.Lines) {
                        myOrder.OrderLines.Add(new OrderLine {
                            Order = myOrder,
                            Product = line.Product,
                            Quantity = line.Quantity
                        });
                    }

                    new Repository().SaveOrder(myOrder);
                    myCart.Clear();

                    checkoutForm.Visible = false;
                    checkoutMessage.Visible = true;
                }
            }
        }
    }
}
```

我们使用`IsPostBack`属性检测 POST 请求，并使用模型绑定从用户在表单中提交的数据创建一个`Order`对象。如果模型绑定成功，则从`Session`数据中获取`Cart`，并为用户创建的每个`CartLine`创建一个`OrderLine`对象。然后，我们使用本章前面定义的`SaveOrder`方法将`Order`存储在存储库中。将新的`Order`对象存储到存储库后，我们清除`Cart`对象的内容，以便用户可以重新开始购物。

![image](img/sq.jpg) **提示** 你可能已经注意到`CartLine`和`OrderLine`对象非常相似。再花点功夫，我们本可以使用`CartLine`对象来表示与订单关联的项目，但我们喜欢将数据模型对象分开，即使这意味着要执行你在清单 8-19 中看到的那种映射。如果你将数据模型对象用于多种角色（例如表示购物车*和*订单中的行），你会得到更简洁的初始应用程序代码，但如果需要更改数据库数据的表示方式（这是一种非常常见的更改类型），就会变得困难。我们认为在`CartLine`和`OrderLine`等对象之间进行映射，比试图分解一个对象所扮演的角色要好，尤其是当该对象在整个应用程序中使用时。

请注意，我们使用`Visible`属性来确定向用户显示哪个内容。

当页面首次被请求时，我们向用户显示包含`input`元素的内容部分，并隐藏另一个内容部分，如下所示：

```
...
checkoutForm.Visible = true;
checkoutMessage.Visible = false;
...
```

当`Visible`属性设置为`false`时，ASP.NET 框架不会将该元素或其内容包含在发送给浏览器的响应中。对于习惯于使用 JavaScript 在浏览器中操作 HTML DOM 的开发人员来说，这通常是造成混淆的常见原因，因为在浏览器中，可见性只是隐藏元素而不移除它们。当你在代码隐藏类中使用`Visible`属性时，这些元素根本不会被发送。

你可以通过启动应用程序、将产品添加到购物车并单击`Checkout`按钮来测试新功能。首先，你将看到图 8-6 所示的表单字段。

![9781430242543_Fig08-06.jpg](img/9781430242543_Fig08-06.jpg)

**图 8-6**。填写送货详情

当你单击`Complete Order`时，表单被提交到服务器，数据被写入数据库，并且我们更改了内容元素的可见性，以便你看到图 8-7 所示的消息。

![9781430242543_Fig08-07.jpg](img/9781430242543_Fig08-07.jpg)

**图 8-7**。订单处理完成时显示消息

![image](img/sq.jpg) **注意** 我们跳过了订单付款的问题。ASP.NET 框架中没有内置支持付款的功能，因此我们添加的任何付款服务都只是集成一个付款提供商的练习。有很多不同的付款选项可用，它们的工作方式各不相同。为了将重点放在 ASP.NET 框架上，我们的`SportsStore`应用程序将允许用户下订单而无需提供付款详细信息。

### 添加验证

我们已经有了基本的结账流程，但需要添加一些基本的验证，以确保用户不提供我们所需的信息就无法完成流程。在清单 8-20 中，你可以看到我们如何将`Required`属性应用于`Order`类中的某些属性。

**清单 8-20**。向`Order`类添加`Required`属性

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.ComponentModel.DataAnnotations;

namespace SportsStore.Models {

    public class Order {
        public int OrderId { get; set; }

        [Required(ErrorMessage = "Please enter your name")]
        public string Name { get; set; }

        [Required(ErrorMessage = "Please enter the first address line")]
        public string Line1 { get; set; }
        public string Line2 { get; set; }
        public string Line3 { get; set; }

        [Required(ErrorMessage = "Please enter a city name")]
        public string City { get; set; }

        [Required(ErrorMessage = "Please enter a state")]
        public string State { get; set; }
        public bool GiftWrap { get; set; }
        public bool Dispatched { get; set; }
        public virtual List<OrderLine> OrderLines { get; set; }
    }

    public class OrderLine {
        public int OrderLineId { get; set; }
        public Order  Order { get; set; }
        public Product Product { get; set; }
        public int Quantity { get; set; }
    }
}
```

这与你在第 1 章创建第一个 ASP.NET 框架 Web 应用程序时应用的`Required`验证属性相同，但我们为`ErrorMessage`属性设置了值，以指定在用户未提供值时将显示给用户的自定义错误消息。我们向`Checkout`添加了一个`ValidationSummary`控件。



`aspx` Web Form 中定义该控件的方式与清单 8-17 相同。如果省略了`Required`表单字段的值，此控件将显示错误消息，如图 8-8 所示。

![9781430242543_Fig08-08.jpg](img/9781430242543_Fig08-08.jpg)

图 8-8. 在`Order`类的属性中添加`Required`属性的效果

这被称为*服务器端验证*，即浏览器将表单数据发送到服务器进行检查，然后服务器返回一个包含错误信息的完整 HTML 页面作为响应。

这种方式并不理想，因为用户在提交表单后需要等待一段时间才能得知所提供数据是否存在问题——如果服务器繁忙或带宽有限，这种延迟可能长达数秒。

解决方案是使用*客户端验证*来补充服务器端验证。客户端验证会在表单数据发送到服务器*之前*，利用 JavaScript 检查用户是否提供了合适的数据。

![image](img/sq.jpg) **提示** 客户端验证是服务器端验证的补充，而非替代。在禁用了 JavaScript 的浏览器上（这是一种相当常见的配置），客户端验证将无法执行。服务器端验证是防止恶意用户向数据库插入垃圾数据的重要保护措施。请使用客户端验证改善用户体验，并使用服务器端验证保护您的应用程序。

ASP.NET Framework 确实支持客户端验证，但其实现存在严重缺陷。您需要在 Web Form 中添加特殊的验证控件，然后服务器会生成用户提交表单时执行验证所需的 JavaScript。

这种方法存在一些严重缺陷。首先，无法使用应用于数据模型类的验证属性（例如`Required`）来驱动验证过程，这意味着我们最终需要在模型类（以便在代码隐藏类中使用模型绑定）和 Web Form 中重复设置验证规则。

其次，如果您在代码隐藏类中使用模型绑定从表单数据创建数据对象（如我们在`Checkout.aspx.cs`文件中所做的那样），ASP.NET Framework 的验证控件将无法工作。如果调用`TryUpdateModel`方法，验证控件就会停止工作，这意味着您必须在两个 ASP.NET Framework 功能之间做出选择。

我们非常喜欢使用模型绑定功能，这意味着我们必须找到一种替代方法来实现客户端验证。在接下来的章节中，我们将向您展示我们采用的方法。

### 添加 NuGet 包

我们将使用 jQuery Validation 库，该库基于核心 jQuery 功能构建，并支持相当全面的表单验证选项。我们不会直接使用 jQuery Validation 库，而是将重新利用微软最初为 MVC Framework 编写的一个 JavaScript 库。

从 Visual Studio 的`Project`菜单中选择`Manage Nuget Packages`，在左侧面板中选择`Online`，然后在右上角的搜索框中输入`unobtrusive validation`。在列表中找到`Microsoft jQuery Unobtrusive Validation`包，并点击`Install`按钮，如图 8-9 所示。

![image](img/sq.jpg) **提示** *非侵入式 JavaScript* 是一个定义较为宽泛的术语，但通常指 JavaScript 代码包含在`script`元素或外部文件中，而不是作为 HTML 元素的一部分来定义。在表单验证的情况下，它还意味着我们通过向`input`元素添加`data`属性来指定所需的验证行为。

![9781430242543_Fig08-09.jpg](img/9781430242543_Fig08-09.jpg)

图 8-9. 安装 Microsoft jQuery Unobtrusive Validation 包

NuGet 将下载并安装我们所需的包，包括 jQuery 和 jQuery Validation。如果您查看`/Scripts`文件夹，将会看到已安装的 JavaScript 文件。

我们还需要`Microsoft ASP.NET Web Optimization Framework`包，它包含用于管理 JavaScript 文件的有用功能，包括我们将在本章下一节中使用的 bundles 功能。找到该包并将其添加到项目中。

### 更新包

由于代码打包方式的原因，我们最终会得到旧版本的 jQuery 和 jQuery Validation 库。要获取最新版本，请点击左侧面板中的`Updates`，然后为显示的每个包点击`Update`按钮，如图 8-10 所示。

![9781430242543_Fig08-10.jpg](img/9781430242543_Fig08-10.jpg)

图 8-10. 更新 jQuery 和 jQuery Validation 包

### 创建和使用脚本包

*bundles* 功能允许我们通过定义相关文件组并将其视为一个整体，从而更轻松地管理 JavaScript 和 CSS 文件。设置 bundles 有一个约定，即首先在`App_Start`文件夹中创建一个名为`BundleConfig.cs`的新类文件。您可以在清单 8-21 中看到我们添加到此文件中的代码。

**清单 8-21.** `/App_Start/BundleConfig.cs`文件的内容

```
using System.Web.Optimization;

namespace SportsStore {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {
            bundles.Add(new ScriptBundle("∼/bundles/validation").Include(
                "∼/Scripts/jquery-{version}.js",
                "∼/Scripts/jquery.validate.js",
                "∼/Scripts/jquery.validate.unobtrusive.js"));
        }
    }
}
```

![image](img/sq.jpg) **提示** 如果 Visual Studio 无法解析我们在清单 8-21 中使用的`System.Web.Optimization`命名空间，很可能是因为您没有安装上一节中的某个 NuGet 包。

我们将在第 39 章中详细介绍 bundles 功能，但`RegisterBundles`方法中的代码允许我们使用名称`∼/bundles/validation`将客户端验证所需的三个脚本文件作为一个整体来引用。

![image](img/sq.jpg) **提示** 请注意，我们更改了 Visual Studio 默认添加到类文件中的命名空间，就像我们在第 6 章中对`RouteConfig.cs`文件所做的那样。

我们的文件包只有在调用静态`RegisterBundles`方法后才会注册，我们在`Global.asax.cs`全局应用程序代码隐藏类中执行此操作，如清单 8-22 所示。这确保了当`SportsStore`应用程序启动时，我们的包配置会被应用。

**清单 8-22.** 在应用程序启动时设置包配置

```
using System;
using System.Web.Routing;
using System.Web.Optimization;

namespace SportsStore {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```

接下来，我们需要将包应用到`/Pages/Store.Master`母版页，以便 ASP.NET Framework 在发送给浏览器的 HTML 中包含我们三个 JavaScript 文件的`script`元素。在清单 8-23 中，您可以看到我们是如何实现这一点的。



***清单 8-23***. 向 `/Pages/Store.Master` 母版页添加脚本包

```
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Store.master.cs" 
    Inherits="SportsStore.Pages.Store" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title>SportsStore</title>
    <link rel="stylesheet" href="/Content/Styles.css" />
    <%:  System.Web.Optimization.Scripts.Render("∼/bundles/validation") %>
</head>
<body>
    <form id="form1" runat="server">
        <div id="header">
            <SS:CartSummary runat="server" />
            <div class="title">SPORTS STORE</div>
        </div>
        <div id="categories">
            <SS:CatLinks runat="server" />
        </div>
        <div>
            <asp:ContentPlaceHolder ID="bodyContent" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```

如果你启动应用程序并查看发送到浏览器的 HTML，你会发现以下元素已被添加到 `head` 部分：

```
...
<script src="/Scripts/jquery-1.8.3.js"></script>
<script src="/Scripts/jquery.validate.js"></script>
<script src="/Scripts/jquery.validate.unobtrusive.js"></script>
...
```

能够引用包确保我们始终能按照所需的顺序获取所需的文件——当然，在 `BundleConfig.cs` 文件中定义哪些文件与某个包关联，确保我们可以在一个地方更改所使用的文件，而无需在多个 Web Form 和母版页文件中搜索并编辑单个引用。

![image](img/sq.jpg) **提示** 请注意，在配置包时，我们并未指定所需的 jQuery 文件版本，但 ASP.NET Framework 已正确找到并使用 `jquery-1.8.3.js` 文件。这是包功能的一个优点，我们将在第 39 章中介绍。

### 设置客户端验证

我们通过向 `input` 元素添加 `data` 属性来设置客户端验证——`data` 属性长期以来一直是定义 HTML 元素自定义属性的非官方约定，现已成为 HTML5 规范的一部分。你可以在清单 8-24 中看到我们添加到 `/Pages/Checkout.aspx` 文件中的 data 属性。

***清单 8-24***. 应用 data 属性配置客户端验证

```
<%@ Page Title="" Language="C#" MasterPageFile="∼/Pages/Store.Master" AutoEventWireup="true" CodeBehind="Checkout.aspx.cs" 
    Inherits="SportsStore.Pages.Checkout" %>

<asp:Content ID="Content1" ContentPlaceHolderID="bodyContent" runat="server">
<div id="content">
    <div id="checkoutForm" class="checkout" runat="server">
        <h2>立即结账</h2>
        请输入您的详细信息，我们将立即发货！

        <div id="errors"data-valmsg-summary="true">
            <ul><li style="display:none"></li></ul>
            <asp:ValidationSummary ID="ValidationSummary1" runat="server"/>
        </div>

        <h3>收货信息</h3>
        <div>
            <label for="name">姓名：</label>
            <input id="name" name="name"data-val="true"
                  data-val-required="请输入姓名"/>
        </div>

        <h3>地址</h3>
        <div><label for="line1">地址行 1：</label><input id="line1" name="line1" /></div>
        <div><label for="line2">地址行 2：</label><input id="line2" name="line2" /></div>
        <div><label for="line3">地址行 3：</label><input id="line3" name="line3" /></div>
        <div><label for="city">城市：</label><input id="city" name="city" /></div>
        <div><label for="state">州/省：</label><input id="state" name="state" /></div>

        <h3>选项</h3>
        <input type="checkbox" id="giftwrap" name="giftwrap" value="true"/>
        将这些商品包装成礼品？

        <p class="actionButtons">
            <button class="actionButtons" type="submit">完成订单</button>
        </p>
    </div>
    <div id="checkoutMessage" runat="server">
        <h2>感谢！</h2>
        感谢您下单。我们将尽快发货。
    </div>
</div>
</asp:Content>
```

我们添加到项目中的 Microsoft 非侵入式验证库会查找特定的 data 属性，并在浏览器加载 HTML 文档时使用它们来配置 jQuery Validation 库。这意味着我们无需向 Web Form 添加任何 JavaScript 代码，验证配置会自动通过属性创建。

我们将在第 41 章中详细解释支持的 `data` 属性，但 `data-valmsg-summary` 属性指定了我们希望用于显示验证错误摘要的元素——验证代码会查找我们添加的列表元素，并使用它们来添加验证消息。我们复用了包含 `ValidationSummary` 控件的同一个元素，以便在相同位置（并使用相同的 CSS 样式）显示客户端和服务器端验证错误。

我们需要向 `input` 元素添加两个 `data` 属性来执行验证。将 `data-val` 属性设置为 `true` 表示我们希望对该元素执行验证。`data-val-required` 属性指定了验证类型（本例中为必填项）以及验证错误时将显示的消息。还有其他不同的 `data` 属性可用于指定不同类型的验证，但本章我们只使用 `data-val-required`。

新属性的结果是，我们为 `name` 字段设置了客户端验证。要查看其工作原理，请启动应用程序，将一些商品添加到购物车，然后结账。在不输入姓名的情况下提交配送详情表单，你将看到如图 8-11 所示的验证消息。

![9781430242543_Fig08-11.jpg](img/9781430242543_Fig08-11.jpg)

图 8-11. 客户端验证消息

验证是在不向服务器发送请求的情况下执行的，用户必须解决所有客户端验证错误后才能提交表单。这减少了服务器需要处理的请求数量，并为用户提供了更即时的反馈。

### 创建服务器控件

使用 JavaScript 验证库只解决了我们的一个问题。我们可以将客户端验证与模型绑定结合使用，但验证逻辑仍然在两个地方重复——Web Form 中的 `data` 属性和应用于 `Order` 类的 `Required` 属性。

通过创建一个控件，该控件将生成一个包含从数据模型类获取的数据验证属性的 `input` 元素，我们将解决第二个问题。我们使用*服务器控件*，以便在构建 `SportsStore` 应用程序时向你展示尽可能多的技术，但我们也可以轻松地使用用户控件实现类似效果。在第 3 部分中，我们将解释何时应使用每种控件。

在解决方案资源管理器中右键单击 `Controls` 文件夹，然后从弹出菜单中选择 `添加新项`。从列表中选择 `ASP.NET 服务器控件` 项，将名称设置为 `VInput`，然后单击 `添加` 按钮创建新项。服务器控件由一个 C# 类组成，你会看到 Visual Studio 在 `Controls` 文件夹中创建了一个名为 `VInput.cs` 的新文件。编辑此文件，使其内容与清单 8-25 所示一致。

***清单 8-25***. `/Controls/VInput.` 的内容



```cs
using System;
using System.ComponentModel.DataAnnotations;
using System.Reflection;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace SportsStore.Controls {
    public class VInput : WebControl {
        private string nspace = "SportsStore.Models";
        private string model = "Order";

        public string Namespace {
            get { return nspace; }
            set { nspace = value; }
        }
        public string Model {
            get { return model; }
            set { model = value; }
        }

        public string Property { get; set; }

        protected override void RenderContents(HtmlTextWriter output) {
            output.AddAttribute(HtmlTextWriterAttribute.Id, Property.ToLower());
            output.AddAttribute(HtmlTextWriterAttribute.Name, Property.ToLower());

            Type modelType = Type.GetType(string.Format("{0}.{1}", Namespace, Model));
            PropertyInfo propInfo = modelType.GetProperty(Property);
            var attr = propInfo.GetCustomAttribute<RequiredAttribute>(false);
            if (attr != null) {
                output.AddAttribute("data-val", "true");
                output.AddAttribute("data-val-required", attr.ErrorMessage);
            }
            output.RenderBeginTag("input");
            output.RenderEndTag();
        }

        public override void RenderBeginTag(HtmlTextWriter writer) {
        }
        public override void RenderEndTag(HtmlTextWriter writer) {
        }
    }
}
```

我们不会深入探讨自定义服务器控件的工作原理，这部分内容将在第 3 部分中介绍。但`VInput`控件会查找数据模型类属性上的`Required`特性，并生成包含我们所需`data`属性的`input`元素。我们保持了这个控件的简洁性，这意味着它除了`Required`之外不处理任何其他验证特性，并且默认配置为使用`SportsStore.Models.Order`类。

我们需要向 ASP.NET 框架注册该控件，通过编辑`Web.config`文件来实现，如清单 8-26 所示。

**清单 8-26.** 在`Web.config`文件中注册服务器控件

```xml
...
<pages>
  <controls>
    <add tagPrefix="SS" tagName="CatLinks" src="∼/Controls/CategoryList.ascx"/>
    <add tagPrefix="SS" tagName="CartSummary" src="∼/Controls/CartSummary.ascx"/>
    <add tagPrefix="SX" namespace="SportsStore.Controls" assembly="SportsStore"/>
  </controls>
</pages>
...
```

我们为服务器控件指定了命名空间和程序集，ASP.NET 框架会自动找到所有控件。服务器控件和用户控件不能共享相同的前缀，因此我们选择了前缀`SX`。

### 应用服务器控件

剩下的工作就是将`VInput`服务器控件应用到`/Pages/Checkout.aspx` Web 窗体文件中，我们在清单 8-27 中完成了这一操作。

**清单 8-27.** 将`VInput`服务器控件应用到结账 Web 窗体

```aspx-cs
<%@ Page Title="" Language="C#" MasterPageFile="∼/Pages/Store.Master" AutoEventWireup="true" CodeBehind="Checkout.aspx.cs"
    Inherits="SportsStore.Pages.Checkout" %>

<asp:Content ID="Content1" ContentPlaceHolderID="bodyContent" runat="server">
<div id="content">
    <div id="checkoutForm" class="checkout" runat="server">
        <h2>立即结账</h2>
        请输入您的详细信息，我们将立即发货！

        <div id="errors" data-valmsg-summary="true">
            <ul><li style="display:none"></li></ul>
            <asp:ValidationSummary ID="ValidationSummary1" runat="server"/>
        </div>

        <h3>收货信息</h3>
        <div>
            <label for="name">姓名：</label>
            <SX:VInput Property="Name" runat="server" />
        </div>

        <h3>地址</h3>
        <div>
            <label for="line1">地址行 1：</label>
            <SX:VInput Property="Line1" runat="server" />
        </div>
        <div>
            <label for="line2">地址行 2：</label>
            <SX:VInput Property="Line2" runat="server" />
        </div>
        <div>
            <label for="line3">地址行 3：</label>
            <SX:VInput Property="Line3" runat="server" />
        </div>
        <div>
            <label for="city">城市：</label>
            <SX:VInput Property="City" runat="server" />
        </div>
        <div>
            <label for="state">州/省：</label>
            <SX:VInput Property="State" runat="server" />
        </div>

        <h3>选项</h3>
        <input type="checkbox" id="giftwrap" name="giftwrap" value="true"/>
        将这些商品包装成礼品？

        <p class="actionButtons">
            <button class="actionButtons" type="submit">完成订单</button>
        </p>
    </div>
    <div id="checkoutMessage" runat="server">
        <h2>感谢！</h2>
        感谢您提交订单。我们将尽快发货。
    </div>
</div>
</asp:Content>
```

即使对于没有应用`Required`特性的属性，我们也使用了`VInput`控件——一如既往，我们着眼于应用程序的维护性，希望生成的 HTML 能够自动反映我们添加到数据模型类中的任何新特性。

最终结果是，我们利用应用于数据模型类的验证特性，通过 JavaScript 执行客户端验证。您可以在图 8-12 中看到尝试提交空结账表单的效果——请注意，验证消息与本章前面为`Required`特性设置的`ErrorMessage`值相对应。

![9781430242543_Fig08-12.jpg](img/9781430242543_Fig08-12.jpg)

**图 8-12.** 由数据模型验证特性驱动的客户端验证效果

本章中我们保持了服务器控件的简洁性，但很容易扩展其功能以支持其他验证特性和 HTML 元素类型。我们将在第 34 章和第 41 章中深入探讨验证主题。

一方面，客户端验证的内置支持存在缺陷令人遗憾；但另一方面，这也给了我们机会来证明，您可以自定义或替换 ASP.NET 框架提供的几乎任何功能。

### 总结

在本章中，我们完成了`SportsStore`应用程序的用户部分——我们完善了购物车，并增加了显示购物车中商品摘要的功能。我们还增加了提交订单的支持，并使用服务器控件对用户提供的信息进行客户端验证。在第 9 章中，我们将创建`SportsStore`的管理功能，以便管理产品目录和客户提交的订单。

# 第 9 章

![image](img/frontdot.jpg)

# SportsStore：管理

在本章中，我们将继续构建`SportsStore`应用程序，为网站管理员提供处理订单和管理产品目录的方式。

### 添加通用构建模块

我们将创建一个母版页和一个 CSS 样式表，专门用于`SportsStore`应用程序的管理部分。



在本节中，我们将设置这些通用的构建块，并为本章稍后将要添加的 Web Forms 做好准备。

#### 扩展路由配置

我们将在应用程序中支持两个新的 URL，它们将指向本章稍后添加的两个 Web Forms，以支持订单处理和管理目录。在清单 9-1 中，您可以看到我们如何在`/App_Start/RouteConfig.cs`文件中扩展了路由配置。（提醒一下，我们将在第 23 章中深入介绍 URL 路由功能。）

***清单 9-1***。向`/App_Start/RouteConfig.cs`文件添加路由

```csharp
using System.Web.Routing;

//namespace SportsStore.App_Start { namespace SportsStore {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute(null, "list/{category}/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list/{page}", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "", "∼/Pages/Listing.aspx");
            routes.MapPageRoute(null, "list", "∼/Pages/Listing.aspx");

            routes.MapPageRoute("cart", "cart", "∼/Pages/CartView.aspx");
            routes.MapPageRoute("checkout", "checkout", "∼/Pages/Checkout.aspx");

            routes.MapPageRoute("admin_orders", "admin/orders",
                "∼/Pages/Admin/Orders.aspx");
            routes.MapPageRoute("admin_products", "admin/products",
                "∼/Pages/Admin/Products.aspx");
        }
    }
}
```

我们的添加意味着 URL `/admin/orders` 将导致处理`/Pages/Admin/Orders.aspx` Web Form，而 URL `/admin/products` 将导致处理`/Pages/Admin/Products.aspx`文件。这些 Web Form 文件尚不存在，但我们将在本章稍后添加它们。

#### 添加管理母版页

我们将为应用程序的管理页面使用一个母版页——这将帮助我们避免在多个 Web Forms 中重复标记，并明确我们处于应用程序的管理部分，而不是用户部分。

在解决方案资源管理器中选择`/Pages/Admin`文件夹，然后从弹出菜单中选择`添加` ![arrow](img/arrow.jpg) `新建项`。从项目模板列表中选择`母版页`，将名称字段设置为`Admin.Master`，单击`添加`按钮创建一个新文件，并将文件内容设置为与清单 9-2 中所示的内容一致。

***清单 9-2***。`/Pages/Admin/Admin.Master`文件的内容

```aspx-cs
<%@ Master Language="C#" AutoEventWireup="true" CodeBehind="Admin.master.cs"
    Inherits="SportsStore.Pages.Admin.Admin" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="∼/Content/AdminStyles.css" />
</head>
<body>
    <form id="adminForm" runat="server">
        <h1 class="title">SportsStore: Admin</h1>

        <div class="adminContent">
            <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">

            </asp:ContentPlaceHolder>
        </div>
    </form>
    <div id="nav">
        <a href="<%= OrdersUrl %>">管理订单</a>
        <a href="<%= ProductsUrl %>">管理产品</a>
    </div>
</body>
</html>
```

这个母版页中没有新的技术。我们使用了一个`ContentPlaceHolder`控件，以便能够从使用此母版页的 Web Forms 中引入内容，并用一些额外的元素包围它，这些元素将为管理页面提供一致的结构。我们使用了几个`a`元素来链接到管理页面，以便用户可以在它们之间切换——`href`属性是使用代码块设置的，这些代码块从代码隐藏类中读取`OrdersUrl`和`ProductsUrl`属性，您可以在清单 9-3 中看到。

***清单 9-3***。`/Pages/Admin/Admin.Master.cs`代码隐藏文件的内容

```csharp
using System;
using System.Web.Routing;

namespace SportsStore.Pages.Admin {
    public partial class Admin : System.Web.UI.MasterPage {

        protected void Page_Load(object sender, EventArgs e) {

        }

        public string OrdersUrl {
            get {
                return generateURL("admin_orders");
            }
        }

        public string ProductsUrl {
            get {
                return generateURL("admin_products");
            }
        }

        private string generateURL(string routeName) {
            return RouteTable.Routes.GetVirtualPath(null, routeName, null).VirtualPath;
        }
    }
}
```

我们之前不需要为应用于 Web Forms 的母版页使用代码隐藏类，但从清单 9-3 中可以看出，母版页的代码隐藏类与 Web Forms 使用的类似——尽管基类是`System.Web.UI.MasterPage`。我们将在第 12 章中详细介绍`MasterPage`类及其提供的功能，但目前我们只需要`OrdersUrl`和`ProductsUrl`属性，它们返回从路由配置生成的 URL。

#### 添加 CSS 样式表

当我们编辑`Admin.Master`母版页时，我们添加了一个用于 CSS 样式表的`link`元素，我们将在本节中创建它。右键单击解决方案资源管理器中的`Content`文件夹，然后从弹出菜单中选择`添加` ![arrow](img/arrow.jpg) `新建项`。选择`样式表`项目模板，将名称设置为`AdminStyles.css`，然后单击`添加`按钮创建新文件。编辑样式表的内容，使其与清单 9-4 中所示的内容一致。

***清单 9-4***。`/Content/AdminStyles.css`文件的内容

```css
body {font-family: "Arial";}
h1.title {background-color: black;color: white; width: 100%; text-align: center;}
DIV#nav {text-align: center;}
DIV#nav A {
    font: bold 1.1em "Arial Narrow","Franklin Gothic Medium",Arial;
    display: inline-block; color: black; padding: 4px; border: solid medium black;
    text-decoration: none; width: 150px; text-align: center;
}
.adminContent {margin: 20px 0;border: solid thin black;padding: 5px;}
#ordersCheck { font: bold 1.1em "Arial Narrow","Franklin Gothic Medium",Arial;
    margin-top: 10px;text-align: center;}
div.outerContainer {text-align: center;}
table {display: inline-block;text-align: left; margin: 20px 0;}
table th, table td {text-align: left; width: 100px; padding: 0px 10px;}
#ordersTable th:nth-last-child(2), #ordersTable td:nth-last-child(2) {text-align: right;}
#productsTable td.description span {text-overflow: ellipsis; overflow: hidden;
    white-space: nowrap; width: 150px; display: inline-block;1}
#productsTable td:last-of-type { width: 140px;}
#productsTable input[type=submit] { width: 60px;}
.loginContainer { padding: 10px; text-align: center;}
.loginContainer label { display: inline-block; width: 120px; margin: 5px;}
.loginContainer input { width: 150px; margin: 5px;}
.loginContainer button {margin-top: 10px;}
.error {color: red; text-align: center; margin: 10px;}
```

样式表包含了母版页中元素所需的样式，以及本章稍后添加的 Web Forms 的样式。

#### 添加 Web Form

单独查看母版页是不可能的，因此我们将添加一个 Web Form 来查看我们创建的效果。在前面的章节中，我们创建了一个标准的、独立的 Web Form 文件，然后编辑其内容以使其使用母版页。但是，如果母版页已经存在，Visual Studio 提供了一种更便捷的创建 Web Form 的方法——作为演示，我们将创建`/Pages/Admin/Orders`。



修改`aspx` Web Form，使其使用我们在上一节创建的母版页。在解决方案资源管理器中，选择`/Pages/Admin`文件夹，然后从弹出菜单中选择`Add` ![arrow](img/arrow.jpg) `New Item`。点击`Web Form Using Master Page`项模板，将名称设置为`Orders.aspx`，然后点击`Add`按钮。Visual Studio 将显示`Select a Master Page`对话框，您可以在其中选择要应用的母版页。导航到`Pages/Admin`文件夹，选择`Admin.Master`文件，如图 Figure 9-1 所示。

![9781430242543_Fig09-01.jpg](img/9781430242543_Fig09-01.jpg)

Figure 9-1. 为新 Web Form 文件选择母版页

![image](img/sq.jpg) **提示** 您的母版页不必与 Web Form 文件位于同一文件夹中。我们倾向于将它们分组在一起，但我们知道许多 ASP.NET Framework 开发者喜欢将他们的母版页全部放在一个与 Web Form 文件分开的文件夹中。

点击`OK`按钮创建新的 Web Form。在 Listing 9-5 中，您可以看到 Visual Studio 首次创建新文件时的内容。

**Listing 9-5**. `/Pages/Admin/Orders.aspx`文件的初始内容

```
<%@ Page Title="" Language="C#" MasterPageFile="∼/Pages/Admin/Admin.Master"
    AutoEventWireup="true" CodeBehind="Orders.aspx.cs"
    Inherits="SportsStore.Pages.Admin.Orders" %>

<asp:Content ID="Content1" ContentPlaceHolderID="ContentPlaceHolder1" runat="server">
</asp:Content>
```

Visual Studio 添加了一个`Page`指令，该指令配置为使用母版页，以及一个`Content`控件，我们可以使用它将内容插入到发送到浏览器的整体标记中。这足以让我们看到母版页的效果，您可以通过启动应用程序并在浏览器中导航到`/admin/orders` URL 来查看，如图 Figure 9-2 所示。

![9781430242543_Fig09-02.jpg](img/9781430242543_Fig09-02.jpg)

Figure 9-2. 母版页创建的结构和元素

显然，在拥有任何有用的内容之前，我们还有工作要做，但您可以看到我们将应用于应用程序管理部分的通用元素。在接下来的章节中，我们将构建应用程序以提供管理功能。

### 添加订单管理

在第 8 章中，我们添加了支持，用于接收来自用户的订单并通过存储库类将其添加到数据库。在本章中，我们将完成此过程，并创建一个可用于查看订单并将其标记为已发货的管理页面。我们将使用与前几章相同的技术来创建显示数据库中订单的标准 HTML。

#### 清理和填充数据库

在开始添加代码来显示和管理订单之前，我们需要清理数据库。曾经有一段时间，我们允许用户提交订单而无需任何验证，为了简单起见，我们将清除所有订单数据，并用一些示例订单替换它，我们将在本节中进行演示。

打开 Visual Studio 数据库资源管理器窗口，展开其内容，直到您可以右键单击`EFDbContext (SportsStore)`项。从弹出菜单中选择`New Query`，并将 Listing 9-6 中显示的 SQL 语句输入到 Visual Studio 打开的窗口的文本框中。

**Listing 9-6**. 清理并重新填充`Orders`和`OrderLines`表的 SQL 语句

```
delete from OrderLines
delete from Orders
```

右键单击文本区域，然后从弹出菜单中选择`Execute`来执行 SQL 语句。我们想用一些示例订单填充数据库，这些订单列在 Table 9-1 中。您不必创建相同的订单，但如果您的数据库包含不同的内容，您将看到略有不同的结果。对于每个示例订单，我们选择了单个类别中的所有产品。

Table 9-1. 向数据库添加示例订单

![image](img/Table9-1.jpg)

#### 添加 Web Form 内容

我们已经创建了`/Pages/Admin/Orders.aspx` Web Form 文件，以便测试母版页，因此我们只需添加允许管理员管理订单所需的内容。在 Listing 9-7 中，您可以看到我们对`Orders.aspx`文件所做的添加。

**Listing 9-7**. 向`Orders.aspx`文件添加内容

```
<%@ Page Title="" Language="C#" MasterPageFile="∼/Pages/Admin/Admin.Master"
    AutoEventWireup="true" CodeBehind="Orders.aspx.cs"
    EnableViewState="false"Inherits="SportsStore.Pages.Admin.Orders" %>

<asp:Content ID="Content1" ContentPlaceHolderID="ContentPlaceHolder1" runat="server">
    <div class="outerContainer">
        <table id="ordersTable">
    <tr><th>Name</th><th>City</th><th>Items</th><th>Total</th><th></th></tr>
            <asp:Repeater runat="server" SelectMethod="GetOrders"
                    ItemType="SportsStore.Models.Order">
                <ItemTemplate>
                        <tr>
                            <td><%#: Item.Name %></td>
                            <td><%#: Item.City %></td>
                            <td><%# Item.OrderLines.Sum(ol => ol.Quantity) %></td>
                            <td><%# Total(Item.OrderLines).ToString("C") %> </td>
                            <td>
                                <asp:PlaceHolder Visible="<%# !Item.Dispatched %>"
                                        runat="server">
                                    <button type="submit" name="dispatch"
                                        value="<%# Item.OrderId %>">Dispatch</button>
                                </asp:PlaceHolder>
                            </td>
                        </tr>
                </ItemTemplate>
            </asp:Repeater>
        </table>
    </div>

    <div id="ordersCheck">
        <asp:CheckBox ID="showDispatched" runat="server" Checked="false"
            AutoPostBack="true" />Show Dispatched Orders?
    </div>
</asp:Content>
```

此 Web Form 的核心是一个`Repeater`控件。我们使用通过`ItemType`和`SelectMethod`属性表达的 Web Forms 数据绑定支持，通过代码隐藏类获取一组`Order`数据对象，并为每个对象重复一段标记。我们生成的标记部分是 HTML `table`中的一行，其单元格显示订单的各个方面。

![image](img/sq.jpg) **提示** 请注意，我们已在`Page`指令中禁用了整个 Web Form 的视图状态功能。

通过向您展示最终结果然后逆向解释，将更容易解释 Web Form 的内容。在 Figure 9-3 中，您可以看到`Order.aspx` Web Form 显示了我们之前添加到数据库中的示例订单。

![9781430242543_Fig09-03.jpg](img/9781430242543_Fig09-03.jpg)

Figure 9-3. 使用`Orders.aspx` Web Form 管理订单

![image](img/sq.jpg) **警告** 在您定义代码隐藏类之前，您将无法获得图中所示的结果，我们稍后将对此进行描述。



为了得到图中所示的结果，我们点击了`Peter James`订单的`Dispatch`按钮，然后勾选了`Show Dispatched Orders`选项。

### 理解数据绑定表达式

我们使用了一系列不同的数据绑定表达式，来演示如何将数据对象中的值引入到 HTML 中。对于`Name`和`City`属性，我们使用了*编码*的数据绑定代码块，如下所示：

```
...
<td><%#: Item.Name %></td>
<td><%#: Item.City %></td>
...
```

请注意，在代码块标签的井号（`#`）后面有一个冒号（`:`）。编码的数据绑定代码块的工作方式与常规数据绑定相同——`Item`属性引用的是`Repeater`控件当前正在处理的数据对象。这些代码块将`Name`和`City`属性的值插入到`td`元素中，以构成表格行的一部分，但它们确保数据值在浏览器中显示是安全的。在显示来自未知或不可信来源（包括用户）的任何数据时，这是一种良好的实践。我们在第 12 章中演示了编码代码块解决的问题，并在那里更详细地描述了每种代码块类型。

对于我们认为可信的数据，我们使用了常规的数据绑定代码块——在`SportsStore`应用中，我们决定信任来自`Products`表的数据（尽管在实际项目中，你需要对数据信任问题更加谨慎，我们建议广泛使用编码代码块——更多细节请参见第 12 章）。

我们还可以使用 LINQ 来处理数据值，如下所示：

```
...
<td><%# Item.OrderLines.Sum(ol => ol.Quantity) %></td>
...
```

在这个代码块中，我们使用了 LINQ 的`Sum`扩展方法，对与`Repeater`正在处理的`Order`对象相关联的所有`OrderLine`对象的`Quantity`属性值进行求和，从而得到已订购商品的总数量。

我们还可以从数据绑定代码块中调用方法，如下所示：

```
...
<td><%# Total(Item.OrderLines).ToString("C") %></td>
...
```

我们调用了`Total`方法，并将`Item`属性作为参数传递（我们稍后将在代码隐藏类中定义`Total`方法）。我们对结果调用`ToString`方法，以将值格式化为货币金额。如你所见，数据绑定代码块为你提供了`Item`属性，并且你可以非常灵活地对其进行操作。我们将在第 3 部分中详细讨论数据绑定。

### 数据绑定与占位符

我们将允许用户选择是显示所有订单，还是仅显示尚未发货的订单。我们只想为未发货的订单显示一个`Dispatch`按钮，你可以在图 9-3 中看到这种效果。

我们通过将数据绑定与`PlaceHolder`控件结合使用来实现这一点。`PlaceHolder`是一个围绕内容部分的包装器，只有当`Visible`属性为`true`时，该内容部分才会被插入到最终的 HTML 中。我们使用数据绑定代码块来设置`Visible`属性的值，如下所示：

```
...
<td>
    <asp:PlaceHolder Visible="<%# !Item.Dispatched %>" runat="server">
       <button type="submit" name="dispatch"
           value="<%# Item.OrderId %>">Dispatch</button>
    </asp:PlaceHolder>
</td>
...
```

我们使用`PlaceHolder`控件来包含一个`Dispatch`按钮，该按钮在被点击时会向服务器提交表单。我们还使用了另一个数据绑定代码块来设置`button`元素的`value`属性，以便我们能够确定哪个订单已被发货。通过这些代码片段，你可以感受到数据和数据绑定在 Web Forms 项目中的核心地位。

### 理解 CheckBox 控件

我们想让你注意的 Web Form 的最后一部分是`CheckBox`控件：

```
...

<div id="ordersCheck">
   <asp:CheckBox ID="showDispatched" runat="server" Checked="false" AutoPostBack="true"/>
   Show Dispatched Orders?
</div>
...
```

`CheckBox`控件是生成一个`type`属性为`checkbox`的`input`元素的便捷方式。我们本可以直接添加`input`元素，就像我们对其他 HTML 元素所做的那样，但这个控件有一些有用的特性。

第一个特性是通过`AutoPostBack`属性配置的。当该属性为`true`时，它会使`CheckBox`控件向发送到浏览器的 HTML 中添加一些简单的 JavaScript 代码，当用户勾选或取消勾选该复选框时，这些代码会自动提交表单。使用像 jQuery 这样的 JavaScript 库来完成这个任务很简单，但这表明了微软控件所能提供的附加价值。`CheckBox`控件的第二个有用特性与数据绑定相关，它允许我们在代码隐藏类中过滤显示的数据对象，我们将在下一节中对此进行描述。

### 创建代码隐藏类

`/Pages/Admin/Orders.aspx.cs`代码隐藏类非常简单，主要使用了我们在前几章中介绍过的功能。你可以在清单 9-8 中看到我们在此文件中定义的代码。

***清单 9-8***. `/Pages/Admin/Orders.aspx.cs`文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.ModelBinding;
using SportsStore.Models;
using SportsStore.Models.Repository;

namespace SportsStore.Pages.Admin {
    public partial class Orders : System.Web.UI.Page {
        private Repository repo = new Repository();

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                int dispatchID;
                if (int.TryParse(Request.Form["dispatch"], out dispatchID)) {
                    Order myOrder = repo.Orders
                        .Where(o => o.OrderId == dispatchID)
                        .FirstOrDefault();
                    if (myOrder != null) {
                        myOrder.Dispatched = true;
                        repo.SaveOrder(myOrder);
                    }
                }
            }
        }

        public decimal Total(IEnumerable<OrderLine> orderLines) {
            decimal total = 0;
            foreach (OrderLine ol in orderLines) {
                total += ol.Product.Price * ol.Quantity;
            }
            return total;
        }

        public IEnumerable<Order> GetOrders([Control] bool showDispatched) {
            if (showDispatched) {
                return repo.Orders;
            } else {
                return repo.Orders.Where(o => !o.Dispatched);
            }
        }
    }
}
```

在`Page_Load`方法中，我们使用`IsPostBack`属性来检测 POST 请求，并使用`Request.Form`集合来确定哪个按钮被点击，从而确定哪个订单已被发货。我们解析请求中的值，从仓库中获取相应的`Order`数据对象，并执行更新。

`Total`方法计算订单的总价值。这是我们在 Web Form 中从某个数据绑定代码块调用的方法，它执行一个简单的计算并返回结果。

我们想让你注意的方法是`GetOrders`，我们在 Web Form 中配置`Repeater`控件时，将其用作`SelectMethod`属性的值。请仔细查看该方法签名：

```
...
public IEnumerable<Order> GetOrders([Control] bool showDispatched) {
...
```

我们定义了一个`bool`参数，用于确定应返回哪些`Order`对象。`Repeater`控件不知道我们需要什么数据——那么参数值从何而来？答案是另一个有用的数据绑定特性——`Control`属性。

`Control`属性告诉 ASP.



NET Framework 从 Web Form 中定义的控件获取值。在这种情况下，参数值取自`showDispatched`控件，即我们添加到`Orders.aspx`文件中的`CheckBox`。我们无需添加任何代码来从`CheckBox`控件获取值并将其用作参数——当我们应用`Control`属性时，这一切会自动处理。您可以通过启动应用程序并导航到`/admin/orders`URL 来查看其工作原理。确保其中一个订单已被派发（通过单击相应的`Dispatch`按钮），然后勾选和取消勾选复选框。

当使用复选框时，表单会自动提交，发送到服务器的表单数据包含新的复选框设置。此新值用作`GetOrders`方法的参数，该方法充当过滤器，对传递给`Repeater`控件的数据进行过滤，随后返回给用户。我们最终以一种简单而优雅的方式，让用户以最少的编码需求控制他们看到的数据。您可以在图 9-4 中看到效果。

![9781430242543_Fig09-04.jpg](img/9781430242543_Fig09-04.jpg)

图 9-4. 通过使用控件值过滤数据

数据绑定是一个极其有用的功能，我们将在第 3 部分中深入解释该功能。

### 添加目录管理

在本节中，我们将添加对管理员管理产品目录内容的支持。管理项目集合的惯例是显示现有内容的列表，并向用户提供一系列输入字段，以便他们编辑或插入新项目。

在此功能之下，我们需要提供在数据存储库中创建、读取、更新和删除项目的能力。这些操作统称为*CRUD*，并且应用程序中对 CRUD 操作的需求非常普遍，以至于 ASP.NET Framework 中提供了丰富的功能来简化这些操作。在本节中，我们将演示一个这样的功能来实现`SportsStore`目录管理功能：`ListView`控件。

#### 扩展存储库

在开始添加 Web Form 功能之前，我们需要扩展存储库类，以便能够在数据库中添加、修改和删除产品数据。在清单 9-9 中，您可以看到我们添加到`/Models/Repository/Repository.cs`文件中`Repository`类的`SaveProduct`和`DeleteProduct`方法的定义。

![image](img/sq.jpg) **注意** 删除一个`Product`将删除数据库中包含该`Product`的任何`Order`。我们不能仅删除`Product`数据，因为这样做会导致数据库服务器产生引用完整性错误。`DeleteProduct`方法中的复杂 LINQ 查询确保我们删除依赖于我们删除的`Products`的`Orders`和`OrderLines`表中的行，从而维护数据库的完整性。

***清单 9-9***. 向 Repository 类添加保存产品数据的支持

```
using System.Collections.Generic;
using System.Data.Entity;
using System.Linq;

namespace SportsStore.Models.Repository {
    public class Repository {
        private EFDbContext context = new EFDbContext();

        public IEnumerable<Product> Products {
            get { return context.Products; }
        }

        public void SaveProduct(Product product) {
            if (product.ProductID == 0) {
                product = context.Products.Add(product);
            } else {
                Product dbProduct = context.Products.Find(product.ProductID);
                if (dbProduct != null) {
                    dbProduct.Name = product.Name;
                    dbProduct.Description = product.Description;
                    dbProduct.Price = product.Price;
                    dbProduct.Category = product.Category;
                }
            }
            context.SaveChanges();
        }

        public void DeleteProduct(Product product) {
            IEnumerable<Order> orders = context.Orders
                .Include(o => o.OrderLines.Select(ol => ol.Product))
                .Where(o => o.OrderLines.Count(ol => ol.Product
                    .ProductID == product.ProductID) > 0).ToArray();

            foreach (Order order in orders) {
                context.Orders.Remove(order);
            }
            context.Products.Remove(product);
            context.SaveChanges();
        }

        public IEnumerable<Order> Orders {
            //...为简洁起见省略了语句...
        }

        public void SaveOrder(Order order) {
            //...为简洁起见省略了语句...
        }
    }
}
```

我们通过检查`ProductID`值是否为零来识别数据库中不存在对应行的`Product`对象。如果`Product`对象具有非零的`ProductID`，则更新数据库中存储的现有数据。

#### 添加 Web Form

我们创建了`/Pages/Admin/Products.aspx` Web Form 来处理产品管理功能，并使用了本章前面创建的`/Pages/Admin/Admin.Master`母版页。您可以在清单 9-10 中看到`Products.aspx`页面的内容。

***清单 9-10***. /Pages/Admin/Products.aspx Web Form 文件的内容

```
<%@ Page Language="C#" MasterPageFile="∼/Pages/Admin/Admin.Master"
    AutoEventWireup="true" CodeBehind="Products.aspx.cs"
    Inherits="SportsStore.Pages.Admin.Products" %>

<asp:Content ID="Content1" ContentPlaceHolderID="ContentPlaceHolder1" runat="server">

    <asp:ListView ItemType="SportsStore.Models.Product"  SelectMethod="GetProducts"
        DataKeyNames="ProductID" UpdateMethod="UpdateProduct"
        DeleteMethod="DeleteProduct" InsertMethod="InsertProduct"
        InsertItemPosition="LastItem" EnableViewState="false" runat="server">
        <LayoutTemplate>
            <div class="outerContainer">
                <table id="productsTable">
                    <tr>
                        <th>名称</th>
                        <th>描述</th>
                        <th>类别</th>
                        <th>价格</th>
                    </tr>
                    <tr runat="server" id="itemPlaceholder"></tr>
                </table>
            </div>
        </LayoutTemplate>
        <ItemTemplate>
            <tr>
                <td><%# Item.Name %></td>
                <td class="description"><span><%# Item.Description %></span></td>
                <td><%# Item.Category %></td>
                <td><%# Item.Price.ToString("c") %></td>
                <td>
                    <asp:Button CommandName="Edit" Text="编辑" runat="server" />
                    <asp:Button CommandName="Delete" Text="删除" runat="server" />
                </td>
            </tr>
        </ItemTemplate>
        <EditItemTemplate>
            <tr>
                <td><input name="name" value="<%# Item.Name %>" />
                    <input type="hidden" name="ProductID" value="<%# Item.ProductID%>" />
                </td>
                <td><input name="description" value="<%# Item.Description %>" /></td>
                <td><input name="category" value="<%# Item.Category %>" /></td>
                <td><input name="price" value="<%# Item.
```



```asp
<Price %>" /></td>                 <td>                     <asp:Button CommandName="Update" Text="Update" runat="server"/>                     <asp:Button CommandName="Cancel" Text="Cancel" runat="server"/>                 </td>             </tr>         </EditItemTemplate>         <InsertItemTemplate>             <tr>                 <td><input name="name" />                     <input type="hidden" name="ProductID" value="0" />                 </td>                 <td><input name="description" /></td>                 <td><input name="category"/></td>                 <td><input name="price" /></td>                 <td>                     <asp:Button CommandName="Insert" Text="Add" runat="server"/>                 </td>             </tr>         </InsertItemTemplate>     </asp:ListView> </asp:Content>
```

我们不会深入探讨`ListView`控件的工作原理，这部分内容将在第 3 部分中介绍，但通过观察标记的结构，您可以大致了解其运作方式。

请注意，`ListView`包含多个不同的模板。这些模板用于生成 HTML 和 JavaScript 的混合代码，以显示数据对象，并允许用户编辑、删除现有数据项以及创建新数据项。

我们定义的模板包含常规的 HTML 元素以及一些`Button`控件。这些控件用于触发不同的`ListView` CRUD 操作，或在不同的模板之间切换。`ListView`控件拥有*大量*功能，您可以自定义和调整其行为，以控制数据管理的各个方面。当然，您并非必须使用`ListView`控件，有时我们更倾向于在项目中自行编写 HTML 和 JavaScript 代码——但 Web Forms 包含了许多复杂的数据中心控件，例如`ListView`，它们可用于轻松创建复杂的功能。

### 设置 CRUD 方法

`ListView`并不了解我们如何获取和存储`Product`数据对象，因此我们需要在与数据仓库交互的后置代码类中编写一些方法。在代码清单 9-11 中，您可以看到`/Pages/Admin/Products.aspx.cs`文件的内容。

***代码清单 9-11***.  Products.aspx.cs 后置代码类的内容

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using SportsStore.Models;
using SportsStore.Models.Repository;
using System.Web.ModelBinding;

namespace SportsStore.Pages.Admin
{
    public partial class Products : System.Web.UI.Page
    {
        private Repository repo = new Repository();

        protected void Page_Load(object sender, EventArgs e)
        {
        }

        public IEnumerable<Product> GetProducts()
        {
            return repo.Products;
        }

        public void UpdateProduct(int productID)
        {
            Product myProduct = repo.Products
                .Where(p => p.ProductID == productID).FirstOrDefault();
            if (myProduct != null && TryUpdateModel(myProduct,
                new FormValueProvider(ModelBindingExecutionContext)))
            {
                repo.SaveProduct(myProduct);
            }
        }

        public void DeleteProduct(int productID)
        {
            Product myProduct = repo.Products
                .Where(p => p.ProductID == productID).FirstOrDefault();
            if (myProduct != null)
            {
                repo.DeleteProduct(myProduct);
            }
        }

        public void InsertProduct()
        {
            Product myProduct = new Product();
            if (TryUpdateModel(myProduct,
                new FormValueProvider(ModelBindingExecutionContext)))
            {
                repo.SaveProduct(myProduct);
            }
        }
    }
}
```

您可以看到这些方法如何映射到我们的 CRUD 操作。`GetProducts`方法*读取*我们的数据对象。

`InsertProduct`、`UpdateProduct`和`DeleteProduct`方法分别负责创建、更新和删除数据对象。

我们通过 Web Form 中的一系列属性告诉`ListView`控件使用哪些方法，如下所示：

```asp
...
<asp:ListView ItemType="SportsStore.Models.Product"SelectMethod="GetProducts"
    DataKeyNames="ProductID"UpdateMethod="UpdateProduct" DeleteMethod="DeleteProduct"
    InsertMethod="InsertProduct"InsertItemPosition="LastItem" EnableViewState="false"
    runat="server">
...
```

`ListView`控件负责生成浏览器所需的 HTML 和 JavaScript，并确保用户的操作能够调用我们的 CRUD 方法。我们无需处理单个请求、解析表单数据或过程中的任何其他方面。

### 测试目录管理

要查看`ListView`控件的工作方式，请启动应用程序并导航至`/admin/products` URL。您将看到数据库中的产品列表以网格形式显示，如图 9-5 所示。

![9781430242543_Fig09-05.jpg](img/9781430242543_Fig09-05.jpg)

图 9-5. 使用 ListView 管理产品目录

每一行都包含单个产品的详细信息，以及允许您编辑或删除该产品的按钮。如果您点击`Edit`按钮，产品详情将被替换为内联编辑器，如图 9-6 所示。

![9781430242543_Fig09-06.jpg](img/9781430242543_Fig09-06.jpg)

图 9-6. 在 ListView 控件中编辑项目

![image](img/sq.jpg) **警告**  请谨慎使用`Delete`按钮。如前所述，删除产品将同时删除包含该产品的所有订单。

您可以使用`Cancel`按钮放弃更改，并通过点击`Update`按钮将更改保存到数据库。最后，您可以通过填写网格底部的空白编辑器字段并点击`Add`按钮，向数据库添加新项目。

您可以看到使用控件处理数据的吸引力和缺点。一方面，我们能够以最小的努力快速轻松地获得非常复杂的功能。另一方面，我们放弃了对应用程序工作方式的控制和洞察。对于我们自己的项目，我们倾向于采用在`SportsStore`应用程序中使用的方法——我们完全控制应用程序面向用户的部分，并自行编写几乎所有代码，而对于管理页面（这些页面使用频率较低，我们可以少花些精力），我们则使用像`ListView`这样的控件。

### 设置授权

目前，任何人都可以导航到该 URL 并开始处理订单和编辑产品目录。为了解决这个问题，我们将设置授权，以便 ASP.NET Framework 只允许经过身份验证的用户访问管理页面。

#### 保护管理页面

Web Forms 应用程序中的页面通过`Web.config`文件中的条目进行保护。在代码清单 9-12 中，您可以看到我们为保护`/Pages/Admin`文件夹中的 Web Forms 所做的添加。

***代码清单 9-12***.  在 Web.config 文件中应用授权

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="entityFramework"
        type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection,
        EntityFramework, Version=5.0.0.0, Culture=neutral,
        PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>

  <location path="admin">
    <system.web>
      <authorization>
        <deny users="?"/>
      </authorization>
    </system.web>
```



```xml
<location path="admin">
  <system.web>
    <authorization>
      <allow roles="Admin"/>
      <deny users="*"/>
    </authorization>
  </system.web>
</location>
```

`<location>`元素表示授权策略，`path`属性告诉 ASP.NET Framework，我们要保护通过以`admin`开头的 URL 访问的页面，这符合我们的 URL 路由方案，并覆盖了我们要保护的页面。`<location>`包含的元素用于设置访问`path`属性所覆盖页面的权限——我们将在第 25 章中详细介绍这种配置的细节，但我们的元素允许任何经过身份验证的用户访问管理页面。

![image](img/sq.jpg)**注意**：身份验证并未集成到路由配置系统中，这意味着当您更改路由配置时，需要更新`Web.config`文件，以确保授权策略正确应用。

由于我们只打算授权经过身份验证的用户，因此需要设置身份验证策略，这通过`authentication`属性完成。身份验证用户的方式有很多种。您将使用的方式取决于托管应用程序的平台，或者您希望采用的公共身份验证系统（例如 Facebook 或 Google 登录，我们在第 25 章中进行了描述）。

![image](img/sq.jpg)**提示**：*身份验证*是识别用户的过程，通常通过用户名和密码进行。一旦我们知道用户是谁，我们就应用*授权*来确定允许他们使用哪些应用程序功能。

我们将使用*表单身份验证*，它非常简单，并且包含在 ASP.NET Framework 本身中。我们在这里跳过了一些重要的细节，但我们希望专注于授权过程，而不是身份验证。我们将在第 25 章中回到这个主题。

我们通过将`authentication`元素上的`mode`属性设置为`forms`来选择表单身份验证。`<forms>`元素告诉 ASP.NET Framework，它应将用户重定向到`/Pages/Login.aspx`页面，我们将在下一节中创建该页面。

### 创建身份验证登录 Web 窗体

我们需要一种让用户对自己进行身份验证的方法，对于`SportsStore`应用程序，这将使用简单的用户名和密码。我们在`Pages`文件夹中创建了一个名为`Login.aspx`的新 Web 窗体。我们使用`Web Form with Master Page`模板创建了这个新的 Web 窗体，并选择了`/Pages/Admin/Admin.Master`母版页。您可以在清单 9-13 中看到 Web 窗体的内容。

![image](img/sq.jpg)**提示**：请注意，我们在受保护文件夹之外创建了用作登录页面的 Web 窗体。这样做可以使身份验证过程的配置和管理比尝试保护文件夹中除一个文件之外的所有文件要简单得多。

***清单 9-13***。`/Pages/Login.aspx` Web 窗体文件的内容

```aspx-cs
<%@ Page Title="" Language="C#" MasterPageFile="~/Pages/Admin/Admin.Master"
    AutoEventWireup="true" CodeBehind="Login.aspx.cs"
    Inherits="SportsStore.Pages.Login" %>

<asp:Content ID="Content1" ContentPlaceHolderID="ContentPlaceHolder1" runat="server">
    <asp:ValidationSummary runat="server" DisplayMode="SingleParagraph"
        CssClass="error"/>
    <div class="loginContainer">
        <div>
            <label for="name">Name:</label>
            <input name="name" />
        </div>
        <div>
            <label for="password">Password:</label>
            <input type="password" name="password" />
        </div>
        <button type="submit">Log In</button>
    </div>
</asp:Content>
```

这是一个非常简单的 Web 窗体，包含用于捕获名称和密码的输入元素，以及一个用于将表单发送到服务器的`Submit`按钮。我们添加了一个`ValidationSummary`控件，以便使用模型绑定功能轻松地向用户显示登录错误。您可以在清单 9-14 中看到我们如何处理表单提交，该清单显示了`/Pages/Login.aspx.cs`文件中代码隐藏类的内容。

***清单 9-14***。`Login.aspx.cs`文件的内容

```csharp
using System;
using System.Web.Security;

namespace SportsStore.Pages {
    public partial class Login : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                string name = Request.Form["name"];
                string password = Request.Form["password"];
                if (name != null && password != null
                        && FormsAuthentication.Authenticate(name, password)) {
                    FormsAuthentication.SetAuthCookie(name, false);
                    Response.Redirect(Request["ReturnUrl"] ?? "/");
                } else {
                    ModelState.AddModelError("fail", "Login failed. Please try again");
                }
            }
        }
    }
}
```

我们使用`Request.Form`集合获取用户提供的用户名和密码值，并使用`FormsAuthentication.Authenticate`方法检查它们是否正确。

![image](img/sq.jpg)**提示**：如果您在 Visual Studio 中按照示例操作，您会收到警告，提示`FormsAuthentication.Authenticate`方法已弃用。现在不用担心这个——我们只需要一个简单的身份验证系统。我们将在第 25 章中回到身份验证和授权的主题。

如果`Authenticate`方法返回`true`，则我们调用`SetAuthCookie`方法向响应中添加一个 cookie，该 cookie 将允许用户发出后续请求而无需重新进行身份验证。（我们为`SetAuthCookie`方法提供了`false`作为第二个参数，这意味着有效的身份验证仅在用户会话期间持续——这在测试期间特别有用，因为它意味着我们可以通过重新启动应用程序来使任何经过身份验证的会话失效）。创建 cookie 后，我们调用`Response.Redirect`方法将用户发送到`ReturnUrl`属性提供的 URL。当 ASP.NET Framework 需要身份验证时，会设置此属性——您很快就会看到它是如何工作的。

如果`Authenticate`方法返回`false`，则我们知道用户未提供有效的凭据。我们通过调用`ModelState.AddModelError`方法处理这种情况，该方法向响应中添加一条消息，该消息将显示在我们在 Web 窗体中定义的`ValidationSummary`控件中。这是一个模型绑定功能，我们将在第 3 部分中深入讨论。

### 测试失败的身份验证

我们尚未为 ASP.NET Framework 定义任何用户凭据，因此任何身份验证尝试都将失败。您可以通过启动应用程序来查看我们的授权配置如何工作。当您导航到`/admin/orders`或`admin/products`URL 时，您将被重定向到`Login.aspx`页面。



`aspx` Web 表单，并提示输入用户名和密码。点击`Log In`按钮将提交表单，并显示如图 9-7 所示的错误消息。

![9781430242543_Fig09-07.jpg](img/9781430242543_Fig09-07.jpg)

图 9-7. `Login.aspx` Web 表单上显示的错误消息

如果你查看浏览器重定向到的 URL，会发现你最初请求的原始 URL 已包含在查询字符串中。你还会注意到该 URL 与我们的路由方案不一致。ASP.NET Framework 中的内置身份验证和授权支持与路由功能（这是一个相对较新的功能）配合得并不理想。

### 测试成功的身份验证和授权

我们将在`Web.config`文件中定义凭据。在实际项目中你绝不会这样做，因为它不具备良好的可扩展性，也不允许用户更改自己的凭据。但对于`SportsStore`示例应用程序，我们只需要一个用户凭据来演示授权功能，而`Web.config`文件简单且易于设置。你可以在代码清单 9-15 中看到我们对之前定义的身份验证元素所做的补充。

***代码清单 9-15***. 在`Web.config`文件中定义用户凭据

```
...
<authentication mode="Forms">
  <forms loginUrl="∼/Pages/Login.aspx">
    <credentials passwordFormat="Clear">
      <user name="admin" password="secret" />
    </credentials>
  </forms>
</authentication>
...
```

我们创建了一个名为`admin`的用户，其密码为`secret`。我们可以通过启动应用程序并导航到`/admin/orders` URL 来测试成功身份验证和授权的效果。系统会再次提示我们输入凭据，如果输入正确，我们将被重定向到所请求的页面。

### 总结

在本章中，我们完成了`SportsStore`应用程序，增加了对订单管理和产品目录管理的支持。我们向你展示了一些更高级的模型绑定功能，并涉及了复杂的`ListView`控件的功能。最后，我们通过保护应用程序的管理部分来结束本章，使其仅对经过身份验证的用户可用。在第 10 章中，我们将向你展示如何将`SportsStore`应用程序部署到生产环境。

# 第 10 章

![image](img/frontdot.jpg)

# SportsStore：部署

在本章中，我们将向你展示如何准备应用程序进行部署，并执行一个示例部署。

部署 ASP.NET Framework 应用程序有多种不同的方式，并且有各种各样的部署目标。你可以部署到本地运行和管理的、运行 Internet 信息服务 (IIS) 的 Windows Server 机器上；可以部署到为你管理服务器的远程托管服务上；或者，越来越多地，可以部署到云基础设施平台上，该平台可以配置和扩展你的应用程序以无缝满足需求。

我们花了一些时间讨论如何在本章中创建一个有用的部署示例。我们排除了向你展示如何直接部署到 IIS，因为服务器配置过程既长又复杂，而且大多数针对本地服务器的 ASP.NET Framework 开发人员都依赖 IT 运维团队来执行配置和部署任务。我们也排除了演示部署到托管公司的可能性，因为每家公司都有自己定制的部署流程，没有哪家公司能设定托管标准。

因此，在某种程度上，我们默认选择演示部署到 Windows Azure，这是微软的云平台，并且对 ASP.NET Framework 应用程序有很好的支持。

我们并不是说 Azure 适用于所有部署，但我们喜欢它的工作方式，并且使用它可以让我们展示一个真实的部署过程。在我们撰写本文时，Azure 提供 90 天免费试用（一些 MSDN 订阅也包含 Azure），这意味着即使你不打算使用 Azure 来托管你的应用程序，也应该能够遵循本章中的示例。我们首先向你展示如何准备应用程序进行部署，然后逐步完成部署本身。

部署 Web 应用程序曾经是一个繁琐且容易出错的过程，但微软在改进 Visual Studio 中的部署工具方面投入了大量精力，因此即使你需要部署到不同类型的基础设施，你也会发现 Visual Studio 能够为你完成大部分繁重的工作。

![image](img/sq.jpg) **警告** 我们建议你在尝试将实际应用程序部署到生产环境之前，先使用测试应用程序和服务器练习部署。就像软件开发生命周期的其他方面一样，部署过程也能从测试中受益。我们有一些项目团队因过于仓促且测试不足的部署程序而破坏了运营应用程序的可怕故事。这并不是说 ASP.NET 部署功能特别危险——它们并不危险——而是任何涉及运行中且包含真实用户数据的应用程序的操作都值得仔细思考和规划。

### 为最终测试禁用调试模式

部署应用程序时，你应该关注的最重要的`Web.config`设置之一是`compilation`，如代码清单 10-1 所示。

***代码清单 10-1***. `Web.config`中的`compilation`设置

```
...
<system.web>
  <httpRuntime targetFramework="4.5" />
  <compilation debug="true" targetFramework="4.5" />
  <authentication mode="Forms">
    <forms loginUrl="∼/Account/Login" timeout="2880">
...
```

当`debug`属性设置为`true`时，编译器和应用程序的行为旨在支持开发过程。例如，编译器会执行以下操作：

- 省略一些代码优化，以便编译器可以逐行单步执行代码
- 禁用请求超时，以便我们可以在调试器中花费很长时间
- 限制浏览器缓存内容的方式

此外，我们在第 8 章中提及（并将在第 3 部分中再次讨论）的捆绑功能能够将多个文件连接在一起，以优化应用程序的网络请求。当`debug`属性设置为`true`时，连接功能被禁用，以便你可以调试单个文件。

这些在开发应用程序时都是有用的功能，但在部署时会妨碍性能。正如你可能想象到的，解决方案是将`debug`设置的值更改为`false`，如下所示：

```
...
 <compilation debug="false" targetFramework="4.5" />
...
```

你通常不需要为了执行部署而进行此更改，因为 Visual Studio 部署工具（它允许你为应用程序选择配置或`Web.config`文件中的值）将被 IIS 应用程序服务器的配置所覆盖。

然而，由于当`debug`属性设置为`false`时应用程序的行为会有所不同，因此在执行部署之前，务必在禁用调试模式的情况下运行测试程序。你应该检查视图是否按预期呈现，以及应用程序中使用`{version}`令牌定义的任何捆绑包是否指定了服务器上存在且可用的文件。

### 准备 Windows Azure

在使用 Azure 之前，你必须创建一个帐户，可以通过访问`www.windowsazure.com`来完成。



在撰写本文时，微软提供免费试用账户，部分 MSDN 订阅包也包含 Azure 服务。创建账户后，你可以通过访问 `manage.windowsazure.com` 并提供凭据来管理 Azure 服务。首次登录时，你将看到如图 10-1 所示的概览视图。

![9781430242543_Fig10-01.jpg](img/9781430242543_Fig10-01.jpg)

图 10-1. Azure 门户

![image](img/sq.jpg) **注意** 在撰写本文时，Azure 门户仅支持 Internet Explorer 浏览器。其他浏览器可能无法显示所有弹出窗口，或无法加载配置数据库所需的 Silverlight 应用程序。

### 创建网站和数据库

我们首先创建一个新的网站和数据库服务。点击门户窗口左下角的大加号，然后依次选择 `Compute` ![arrow](img/arrow.jpg) `Web Site` ![arrow](img/arrow.jpg) `Create With Database`。你将看到如图 10-2 所示的表单。

![9781430242543_Fig10-02.jpg](img/9781430242543_Fig10-02.jpg)

图 10-2. 创建新的网站和数据库

![image](img/sq.jpg) **提示** 在撰写本文时，网站功能仍处于预览阶段。你可以通过点击 `Compute` 选项后出现的链接来启用该功能。

我们需要为应用程序选择一个 URL。对于免费和基础版 Azure 服务，我们只能使用 `azurewebsites.net` 域名下的名称。我们选择了 `webformssportsstore` 这个名称，但你需要自行选择一个唯一的名称，因为每个 Azure 网站都需要一个唯一名称。

选择你希望部署应用程序的区域，并确保 `Database` 字段选中了 `Create a new SQL database` 选项（Azure 也可以使用 MySQL，但我们的应用程序并未配置使用 MySQL，因此我们需要选择能提供 SQL Server 数据库的选项）。

将数据库的 `Connection String Name` 字段设置为 `EFDbContext`。这是 `SportsStore` 应用程序用于获取数据库连接的名称，通过在 Azure 服务中使用此名称，我们可以确保应用程序代码在部署时无需修改即可正常运行。填写完表单后，点击箭头按钮进入如图 10-3 所示的表单。

![9781430242543_Fig10-03.jpg](img/9781430242543_Fig10-03.jpg)

图 10-3. 配置数据库

在 `Server` 字段中选择 `New SQL Database Server` 选项，然后输入登录名和密码。我们指定了名称为 `sportstore`，并按照表单提示选择了包含大小写字母和数字的密码：在本例中为 `Webforms99`。请记下你使用的用户名和密码，因为下一节会用到。点击对勾按钮完成设置过程。Azure 将创建新的网站和数据库服务，这可能需要几分钟时间。设置完成后，你将返回概览页面，并看到 `Web Sites` 和 `SQL Databases` 类别各显示一个项目，如图 10-4 所示。

![9781430242543_Fig10-04.jpg](img/9781430242543_Fig10-04.jpg)

图 10-4. 创建带数据库的网站的效果

### 准备数据库以进行远程管理

下一步是配置 Azure 数据库，使其包含与第 6 章中相同的架构和数据。点击 Azure 概览页面中的 `SQL Databases` 链接，然后点击 `SQL Databases` 表格中出现的条目（如果你接受了默认值，数据库名称将为 `mvc4sportsstore_db`）。

门户将显示数据库的详细信息及其性能，由于没有内容且未收到任何查询，性能数据将为空。点击 `Quick Glance` 部分中的 `Manage allowed IP addresses` 链接，你将看到如图 10-5 所示的表单。

![9781430242543_Fig10-05.jpg](img/9781430242543_Fig10-05.jpg)

图 10-5. 启用防火墙访问以进行配置

Azure 限制对数据库的访问，使其只能被其他 Azure 服务访问。我们需要授予开发机器的访问权限，方法是点击 `Add to Allowed IP Addresses`，然后点击 `Save` 按钮（该按钮位于浏览器窗口底部）。

![image](img/sq.jpg) **提示** 你需要添加所有希望能够管理 Azure 数据库的客户端机器的 IP 地址。

点击页面顶部的 `Dashboard` 链接，然后点击 `Manage URL` 下显示的链接。这将打开一个新的浏览器窗口，并加载一个 Silverlight 数据库管理工具。

![image](img/sq.jpg) **提示** 如果你尚未安装 Silverlight，此时需要安装。浏览器会提示你执行安装，并自动引导你完成整个过程。

将 `Database` 字段留空，然后输入你在上一节中创建的凭据，开始管理数据库。如果你看到一条消息提示连接服务器时出错，请等待几分钟后重试——这是因为授予你机器访问权限的防火墙规则需要几分钟时间才能在 Azure 基础设施中传播。

### 创建架构

下一步是为我们的数据库创建架构。点击 `Administration` 按钮（位于屏幕左下角），你将在浏览器窗口的主要部分看到代表我们之前创建的数据库的项目（如果你接受了默认名称，它将被称为 `mwebformssportsstore_db`）。

数据库项目底部有几个小按钮。找到并点击 `Query` 按钮，这将显示一个空的文本区域。我们将在此处提供创建所需数据库表的 SQL 命令。（要看到这些小按钮，你需要先点击数据库项目。）

#### 获取架构命令

我们可以从 Visual Studio 获取所需的 SQL 命令。打开 `Database Explorer` 窗口，展开其中的项目，直到找到 `Products` 表的条目。右键点击该表，选择 `Open Table Definition`，如图 10-6 所示。

![9781430242543_Fig10-06.jpg](img/9781430242543_Fig10-06.jpg)

图 10-6. 在数据资源管理器中获取表定义

打开的窗口将显示创建该表所需的 SQL 语句。如果你对 `Orders` 和 `OrderLines` 表重复此过程，你将收集到在 Azure 中重建 `SportsStore` 数据库所需的 SQL 语句，如清单 10-2 所示。

![image](img/sq.jpg) **提示** 务必按照我们展示的顺序放置这些语句，以确保创建 `OrderLines` 表的语句位于列表最后。

**清单 10-2**. 创建数据库表的语句

```
CREATE TABLE [dbo].[Products] (
    [ProductID]   INT             IDENTITY (1, 1) NOT NULL,
    [Name]        NVARCHAR (100)  NOT NULL,
    [Description] NVARCHAR (500)  NOT NULL,
    [Category]    NVARCHAR (50)   NOT NULL,
    [Price]       DECIMAL (16, 2) NOT NULL,
    PRIMARY KEY CLUSTERED ([ProductID] ASC)
);

CREATE TABLE [dbo].
```



```sql
CREATE TABLE [dbo].[Orders] (
    [OrderId]    INT            IDENTITY (1, 1) NOT NULL,
    [Name]       NVARCHAR (MAX) NULL,
    [Line1]      NVARCHAR (MAX) NULL,
    [Line2]      NVARCHAR (MAX) NULL,
    [Line3]      NVARCHAR (MAX) NULL,
    [City]       NVARCHAR (MAX) NULL,
    [State]      NVARCHAR (MAX) NULL,
    [GiftWrap]   BIT            NOT NULL,
    [Dispatched] BIT            NOT NULL,
    CONSTRAINT [PK_dbo.Orders] PRIMARY KEY CLUSTERED ([OrderId] ASC)
);

CREATE TABLE [dbo].[OrderLines] (
    [OrderLineId]       INT IDENTITY (1, 1) NOT NULL,
    [Quantity]          INT NOT NULL,
    [Product_ProductID] INT NULL,
    [Order_OrderId]     INT NULL,
    CONSTRAINT [PK_dbo.OrderLines] PRIMARY KEY CLUSTERED ([OrderLineId] ASC),
    CONSTRAINT [FK_dbo.OrderLines_dbo.Products_Product_ProductID] FOREIGN KEY
        ([Product_ProductID]) REFERENCES [dbo].[Products] ([ProductID]),
    CONSTRAINT [FK_dbo.OrderLines_dbo.Orders_Order_OrderId] FOREIGN KEY ([Order_OrderId])
        REFERENCES [dbo].[Orders] ([OrderId])
);
```

将 SQL 粘贴到浏览器的文本区域中，然后点击浏览器窗口顶部的 `Run` 按钮。片刻之后，您将看到消息 `Command(s) completed successfully`，这表明我们的 Azure 数据库包含一个与我们之前在 `SportStore` 应用程序中定义的架构相同的数据库。

### 添加表数据

现在我们已经创建了表，可以用第 6 章中使用的产品数据来填充它。返回 `Database Explorer` 窗口中的 `Products` 条目，右键单击，然后从弹出菜单中选择 `Show Table Data`。您会在打开的窗口顶部找到一个 `Script` 按钮，如图 10-7 所示。

![9781430242543_Fig10-07.jpg](img/9781430242543_Fig10-07.jpg)

图 10-7. 表数据显示中的脚本按钮

将打开一个新窗口，其中包含另一个 SQL 语句，如清单 10-3 所示。

**清单 10-3.** 向 Products 表添加数据的 SQL 语句

```sql
SET IDENTITY_INSERT [dbo].[Products] ON
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (1, N'Kayak', N'A boat for one person', N'Watersports', CAST(275.00 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (2, N'Lifejacket', N'Protective and fashionable', N'Watersports', CAST(48.95 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (3, N'Soccer Ball', N'FIFA-approved size and weight', N'Soccer', CAST(19.50 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (4, N'Corner Flags', N'Give your playing field a professional touch', N'Soccer', CAST(34.95 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (5, N'Stadium', N'Flat-packed 35,000-seat stadium', N'Soccer', CAST(79500.00 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (6, N'Thinking Cap', N'Improve your brain efficiency by 75%', N'Chess', CAST(16.00 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (7, N'Unsteady Chair', N'Secretly give your opponent a disadvantage', N'Chess', CAST(29.95 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (8, N'Human Chess Board', N'A fun game for the family', N'Chess', CAST(75.00 AS Decimal(16, 2)))
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price])
VALUES (9, N'Bling-Bling King', N'Gold-plated, diamond-studded King', N'Chess', CAST(1200.00 AS Decimal(16, 2)))
SET IDENTITY_INSERT [dbo].[Products] OFF
```

清除 Azure 浏览器窗口中的文本区域，然后将清单 10-3 中显示的 SQL 粘贴到该位置。点击 `Run` 按钮，脚本将被执行并将数据添加到表中。

### 部署应用程序

现在设置已完成，部署应用程序相对简单。返回 Azure 主门户，点击 `Web Sites` 按钮。点击 `webformssportstore` 网站以打开仪表板页面，然后点击 `Quick Glance` 部分中的 `Download publish profile` 链接。将此文件保存在一个显眼的位置。对于我们的 Azure 服务，该文件名为 `webformssportsstore.azurewebsites.net.PublishSettings`，我们将其保存到了桌面。此文件包含 Visual Studio 将您的应用发布到 Azure 基础设施所需的详细信息。

在解决方案资源管理器中右键单击 `SportsStore` 项目，然后从弹出菜单中选择 `Publish`。您将看到 `Publish Web` 对话框，如图 10-8 所示。

![9781430242543_Fig10-08.jpg](img/9781430242543_Fig10-08.jpg)

图 10-8. Publish Web 对话框

点击 `Import` 按钮，找到您从 Azure 门户下载的文件。Visual Studio 将处理该文件并显示您的 Azure 服务配置的详细信息，如图 10-9 所示。您的详细信息将反映您为网站选择的名称。

![9781430242543_Fig10-09.jpg](img/9781430242543_Fig10-09.jpg)

图 10-9. 应用程序将部署到的 Azure 服务的详细信息

无需更改显示的任何值。点击 `Next` 按钮进入部署过程的下一阶段，您可以在图 10-10 中看到该阶段。

![9781430242543_Fig10-10.jpg](img/9781430242543_Fig10-10.jpg)

图 10-10. 已部署应用程序的设置

您可以选择部署中使用的配置——这通常是 `Release`，但如果您打算在 Azure 基础设施上测试您的应用程序，并且希望为编译器和应用程序包使用调试设置，则可以选择 `Debug`。

此过程的另一部分是配置数据库连接。Visual Studio 允许您在项目中定义的数据库连接与 Azure 网站关联的数据库之间创建映射。我们的 `Web.config` 文件只包含一组详细信息——而且由于我们只创建了一个 Azure 数据库，因此默认映射就可以了。如果您的应用程序中有多个数据库，则应确保每个应用程序连接都与正确的 Azure 数据库相关联。

点击 `Next` 按钮预览部署效果，如图 10-11 所示。当您点击 `Start Preview` 按钮时，Visual Studio 会遍历部署过程，但实际上并不会将文件发送到服务器。如果您正在升级已部署的应用程序，这可以作为一个有用的检查，以确保您只替换了预期的文件。

![9781430242543_Fig10-11.jpg](img/9781430242543_Fig10-11.jpg)

图 10-11. Publish Web 对话框的预览部分

这是我们第一次部署应用程序，因此项目中的所有文件都将出现在预览窗口中，如图 10-12 所示。请注意，每个文件旁边都有一个复选框——您可以阻止部署单个文件，但执行此操作时应小心谨慎。



我们在这方面相当保守，宁愿部署不需要的文件，也不愿忘记部署需要的文件。  
![9781430242543_Fig10-12.jpg](img/9781430242543_Fig10-12.jpg)  
图 10-12. 预览部署更改  

点击 `Publish` 按钮将应用程序部署到 Azure 平台。`Publish Web` 对话框将关闭，你可以在 Visual Studio 的 `Output` 窗口中看到部署进度的详细信息，如图 10-13 所示。  

![9781430242543_Fig10-13.jpg](img/9781430242543_Fig10-13.jpg)  
图 10-13. 将应用程序部署到 Azure 平台  

![image](img/sq.jpg) **提示** 你可能会看到一条错误消息，提示“在应用程序级别之外使用注册为 allowDefinition='MachineToApplication' 的节是错误的”。这是部署应用程序后出现的一个 bug。我们发现的唯一可靠清除方法是：在 `Debug` 模式下清理项目，在 `Release` 模式下清理项目，然后在 `Debug` 模式下生成应用程序。重新生成项目后，你可以重复部署——`Publish Web` 对话框会记住你的部署设置，并直接跳转到过程的预览部分。  

部署应用程序可能需要几分钟时间，但过程完成后，Visual Studio 会打开一个浏览器窗口，导航到你的 Azure 网站 URL。对我们来说，这个 URL 是 `http://webformssportsstore.azurewebsites.net/`，如图 10-14 所示。  

![9781430242543_Fig10-14.jpg](img/9781430242543_Fig10-14.jpg)  
图 10-14. 在 Windows Azure 平台上运行的 SportStore 应用程序  

![image](img/sq.jpg) **注意** 我们在部署应用程序后禁用了此 URL，因为 Azure 对试用账户可以产生的流量有限制。  

## 总结  

在本章中，我们向你展示了如何准备应用程序进行部署，以及如何创建简单的 Windows Azure 服务并将应用程序部署到其中。部署应用程序有许多不同的方式，也有许多不同的平台可供选择，但我们在本章中展示的过程代表了你可以预期的典型情况，即使你不使用 Azure 也是如此。  

至此，`SportsStore` 应用程序就结束了。我们从创建一个空的 ASP.NET Framework 项目开始，带你经历了创建简单但真实的 Web Forms 应用程序的过程。在第 11 章中，我们将向你展示如何创建更易于支持单元测试和长期维护的 Web Forms 应用程序。  

# 第 11 章  

![image](img/frontdot.jpg)  

# 可测试的 Web 应用  

在第 1 章中，我们带你经历了构建一个简单的 ASP.NET Web Forms 应用程序来处理聚会邀请回复的过程。这个过程快速且简单，我们以最小的努力实现了一些基本功能，这正是 Web Forms 的魅力所在。  

在本章中，我们将再次构建同一个应用程序，但这次我们将借鉴其他 Web 应用程序开发风格（尤其是 ASP.NET MVC 框架）中的模式、工具和技术，构建一个更坚实的基础。MVC 框架强调模块化的应用程序设计，易于维护和单元测试——而这些正是我们希望在 Web Forms 应用程序中拥有的特性。  

在 Web Forms 最初创建时，人们对单元测试和长期可维护性带来的好处认识不足。关键术语是*开发人员生产力*，这是一个暗语，指的是能够快速开发新功能——这正是 Web Forms 所擅长的。  

然而，开发人员相对较少的时间花在*绿地开发*上——即在新项目中构建新功能。相反，开发人员大部分时间都花在*棕地开发*上——这意味着追踪问题和 bug，并修改现有代码以新的方式工作。设计从一开始就承认软件开发现实的应用程序，才是提高生产力的真正关键。  

在接下来的章节中，我们将向你展示我们创建自己的 Web Forms 项目所采用的路径，因为我们知道，花在打好基础上的时间将在我们进行维护时，以节省时间和避免挫折的形式带来回报。我们*不是*试图用 Web Forms 重建 MVC 框架。相反，我们将向你展示如何借鉴 MVC 框架所基于的一些理念，并将其有效地应用于 Web Forms 应用程序。  

## 理解问题  

我们希望避免的问题是代码混乱地散布在整个 Web Forms 应用程序中——鉴于 Web Forms 和代码隐藏类的灵活性，这是一个很容易陷入的陷阱。在清单 11-1 中，你可以看到我们在第 1 章中最终得到的 `Default.aspx.cs` 代码隐藏文件的内容。  

***清单 11-1***. 来自第 1 章的 `Default.aspx.cs` 代码隐藏文件的内容  

```  
using System;  
using System.Collections.Generic;  
using System.Linq;  
using System.Web;  
using System.Web.UI;  
using System.Web.UI.WebControls;  
using System.Web.ModelBinding;  

namespace PartyInvites {  
    public partial class Default : System.Web.UI.Page {  

        protected void Page_Load(object sender, EventArgs e) {  
            if (IsPostBack) {  
                GuestResponse rsvp = new GuestResponse();  
                if (TryUpdateModel(rsvp,  
                        new FormValueProvider(ModelBindingExecutionContext))) {  
                    ResponseRepository.GetRepository().AddResponse(rsvp);  
                    if (rsvp.WillAttend.HasValue && rsvp.WillAttend.Value) {  
                        Response.Redirect("seeyouthere.html");  
                    } else {  
                        Response.Redirect("sorryyoucantcome.html");  
                    }  
                }  
            }  
        }  
    }  
}  
```  

这个类中有两种代码。第一种是*请求与响应*代码，负责处理我们从浏览器收到的 Web Form 请求，并生成我们发回的 HTML——在这个例子中，响应是重定向到一个静态 HTML 页面。第二种代码是业务逻辑，它对从请求中获取的数据（`GuestResponse` 对象）进行操作，并决定应该如何处理它：将数据存储在存储库中，并决定应用程序应做出何种响应。  

![image](img/sq.jpg) **提示** 业务逻辑是一个总括术语，用于描述对数据进行操作以推进应用程序状态的代码。在企业应用程序中，这可以是字面意义上的业务逻辑——处理销售、更新账户和其他业务活动。但该术语适用于任何应用程序，在我们的示例中，业务逻辑负责处理用户提交的 RSVP 信息，并处理查看回复摘要列表的请求。  

即使在这个简单的例子中，你可能也很难看出单个语句属于哪个类别。而这正是问题的核心——一切都混乱不堪。由此产生了两个问题。第一个问题是，我们无法重用业务逻辑代码，因为它与请求和响应代码混杂在一起。因此，我们不得不在需要执行相同操作的任何地方重复相同的逻辑——这在大型复杂应用程序中是一场维护噩梦。


### 第二个问题：单元测试隔离

第二个问题是我们无法隔离业务逻辑代码并执行单元测试。单元测试是提升软件质量的强大工具，而清单中的代码几乎无法测试。当我们开始使用代码块包含 C# 语句时，情况会更糟——就像我们在第 1 章的 `Summary.aspx` 文件中做的那样。我们不会通过列出所有代码来赘述这一点，因为很明显，Web Forms 应用程序可能会变得相当混乱，即使是在处理像第 1 章中那样简单的示例应用程序时也是如此。

### 理解解决方案

我们构建应用程序所采用的方法是使用一种称为*模型-视图-展示器*（MVP）的模式，也称为*监督控制器*模式。这是 MVC 框架使用的模型-视图-控制器模式的一种变体，专为在 Web Forms 应用程序中使用而定制。我们使用该模式的简化版本，它使我们能够分离应用程序的不同部分，而无需增加太多额外的结构。我们将应用程序分成几个部分，如图 11-1 所示。

![9781430242543_Fig11-01.jpg](img/9781430242543_Fig11-01.jpg)

图 11-1. MVP 模式的组件

### 警惕模式狂热者

在本章中，我们将介绍一些常见的软件设计模式，并向你展示如何在 Web Forms 开发中使用它们，同时还会介绍一些有用的工具。我们并不是说这是创建 Web Forms 应用程序的唯一方法，也不是说每个项目都会从我们描述的技术中受益。相反，我们是在向你展示我们如何开发 Web Forms 应用程序，并试图解释我们认为其中的好处。我们希望你能选择并使用我们概述的技术，并根据你的需求进行调整。

不幸的是，软件开发界有很多人认为模式是神圣不可侵犯的，并坚持要严格遵循它们。这是无稽之谈，你应该忽略这些人。模式捕捉有用的想法并表达出来，以便它们可以被重用和调整——这里的关键词是*调整*。软件开发中没有绝对的真理，你应该使用对你自己、你的团队和你的项目有意义的技巧。不要让模式狂热者强迫你遵循那些没有明显好处的实践，也不要听信那些认为了解模式就能替代经验的人。

### 展示器的角色

最大的区别在于增加了展示器，我们将在其中包含业务逻辑。重要的是，应用程序的每个区域都有明确的角色和职责，我们在表 11-1 中对此进行了总结。

表 11-1. 根据类型、类或 ID 选择元素

| 组件 | 职责 | 与……隔离 |
| --- | --- | --- |
| `视图` | 接收来自浏览器的请求，并使用展示器执行业务逻辑，以便生成对客户端的响应 | 业务逻辑和数据模型/仓库 |
| `展示器` | 处理来自视图的数据，使用仓库更新应用程序状态，并向视图提供生成响应所需的详细信息 | 请求/响应过程和格式的详细信息。数据对象在仓库中存储方式的详细信息 |
| `模型/仓库` | 存储和检索数据模型对象 | 不了解浏览器请求、响应或业务逻辑 |

*视图*只是一个常规的 Web Form 和代码隐藏类，就像你在前面的示例中看到的那样。在遵循此模式时，我们只注意包含从请求中获取数据或设置响应的代码。

*展示器*是一个类，它接收来自视图的数据，并使用这些数据（必要时使用仓库）来更新应用程序的状态。展示器还负责向视图提供生成对浏览器响应所需的数据。

你在第 6 章中已经看到了我们如何使用仓库作为数据模型对象的中央存储。我们将在本章中使用类似的方法，但会进行一些更改，以便更容易替换所使用的仓库的实现（这有助于单元测试）。

随着我们构建示例应用程序，每个组件的角色和性质将变得更加清晰，但请记住，我们的目标是让每个组件专注于其职责，而不依赖于其他组件如何工作的细节。

### 为什么不直接使用 MVC？

你可能想知道为什么我们要尝试将 MVC 框架的思想引入 Web Forms 开发——毕竟，我们不能直接用 MVC 重写应用程序吗？

这个问题凸显了绿地开发的完美世界与专业软件开发的现实之间的对比。在绿地开发的情况下，我们会抛弃我们在第 1 章中创建的代码，拥抱 MVC 框架及其改进的可测试性和可维护性，然后幸福地生活下去。

在现实世界中，这几乎是不可能的——开发团队在 Web Forms 应用程序上投入了大量资金，没有时间或技能学习新框架，而且（相当合理地）不想对使当前版本的应用程序能够正常运行的、长达十年的调整和修复进行回归测试。在这些情况下，逐步引入现代设计和测试主题可以带来显著的好处，而无需承受重新开始的痛苦。

除了务实之外，Web Forms 开发还有很多值得喜欢的地方。我们热爱 MVC，认为它很棒——但我们也花了很多时间使用 Web Forms，而且我们都在可以自由选择工具和框架的环境中工作。我们使用 Web Forms 是因为它上手快、使用简单且被广泛理解——这些都是令人钦佩的特性，尤其是在将我们的项目交给内部开发团队维护和扩展时。

### 创建示例项目

首先，我们使用 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `PartyInvites` 的新 Visual Studio 项目，就像我们在第 1 章中所做的那样。在第 1 章中，我们将所有文件都放入了根项目文件夹，但在本章中，我们希望为项目添加一些结构。因此，我们创建了一些额外的文件夹，你可以在图 11-2 的解决方案资源管理器中看到它们。

![9781430242543_Fig11-02.jpg](img/9781430242543_Fig11-02.jpg)

图 11-2. 向项目添加文件夹结构

我们添加的文件夹是 `Content`、`Models`、`Models/Repository`、`Pages`、`Presenters` 和 `Presenters/Results`。我们将使用这些文件夹将项目分解为不同的部分，你将在本章的学习过程中看到我们是如何做到这一点的。

#### 设置静态内容

`Content` 文件夹是我们放置静态 HTML 和 CSS 内容的地方。我们将重新创建第 1 章中应用程序的功能和内容。这意味着我们需要首先向 `Content` 文件夹添加一些文件。在清单 11-2 中，你可以看到我们在 `/Content/PartyStyles.css` 文件中定义的 CSS 样式。

***清单 11-2***。`/Content/PartyStyles.css` 文件。



```css
#rsvpform label { width: 120px; display: inline-block;}
#rsvpform input { margin: 2px; margin-left: 4px; width: 150px;}
#rsvpform select { margin: 2px 0; width: 154px;}
button[type=submit] { margin-top: 5px;}
table, td, th {
    border: thin solid black;
    border-collapse: collapse;
    padding: 5px;
    background-color: lemonchiffon;
    text-align: left;
    margin: 10px 0;
}
```

![image](img/sq.jpg) **提示** 当我们使用类似 `/Content/PartyStyles.css` 这样的名称引用文件时，指的是我们放置在 `Content` 项目文件夹中名为 `PartyStyles.css` 的文件。

在清单 11-3 中，你可以看到 `/Content/seeyouthere.html` 文件的内容。

***清单 11-3***。`/Content/seeyouthere.html` 文件

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>See you there!</title>
</head>
<body>
    <h1>See you there!</h1>
    <p>Come around 9pm. Fancy dress is optional</p>
</body>
</html>
```

在清单 11-4 中，你可以看到 `/Content/sorryyoucantcome.html` 文件的内容。

***清单 11-4***。`/Content/sorryyoucantcome.html` 文件

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title></title>
</head>
<body>
    <h1>Sorry you can't come!</h1>
    <p>It won't be the same without you. Maybe next year.</p>
</body>
</html>
```

这些文件与我们在第 1 章中使用的文件同名且内容相同，但它们位于 `Content` 文件夹中，当我们需要使用它们时，将需要引用该文件夹。

#### 设置数据模型

我们将数据模型类放在 `Models` 文件夹中。在 `PartyInvites` 应用程序中，我们只有一个数据模型类，并且不需要对其定义方式进行任何更改。创建一个新的 `/Models/GuestResponse.cs` 类文件，并将其内容设置为与清单 11-5 所示一致。

***清单 11-5***。`/Models/GuestReponse.cs` 类文件的内容

```csharp
using System.ComponentModel.DataAnnotations;

namespace PartyInvites.Models {
    public class GuestResponse {
        [Required]
        public string Name { get; set; }
        [Required]
        public string Email { get; set; }
        [Required]
        public string Phone { get; set; }
        [Required(ErrorMessage = "Please tell us if you will attend")]
        public bool? WillAttend { get; set; }
    }
}
```

![image](img/sq.jpg) **警告** 如果你正在从第 1 章的示例应用程序中复制粘贴文件，请确保更新此类的命名空间，使其为 `PartyInvites.Models`，而不仅仅是 `PartyInvites`。

#### 实现仓库

在本节中，我们将重新设计数据仓库，以便将功能的定义与实现分离开来。这将使我们更容易隔离使用仓库进行测试的类。首先，在 `Models/Repository` 文件夹中创建一个名为 `IRepository.cs` 的新接口文件，并将其内容设置为与清单 11-6 一致。

![image](img/sq.jpg) **提示** 要创建接口，请右键单击 `Models` 文件夹，从弹出菜单中选择 `添加` ![arrow](img/arrow.jpg) `新建项`，然后使用 `接口` 模板项。

***清单 11-6***。`IRepository.cs` 接口

```csharp
using System.Collections.Generic;

namespace PartyInvites.Models.Repository {
    public interface IRepository {
        IEnumerable<GuestResponse> GetAllResponses();
        void AddResponse(GuestResponse response);
    }
}
```

我们此应用程序的仓库非常简单，因此 `IRepository` 接口仅定义了获取所有 `GuestResponse` 数据对象和添加新 `GuestResponse` 对象的方法。

为了创建此接口的实现，我们在 `Models/Repository` 文件夹中添加了一个名为 `MemoryRepository.cs` 的新类文件，其内容如清单 11-7 所示。（我们命名仓库类时，会反映数据模型对象的存储机制——在本例中，存储在内存中，这意味着当应用程序停止或重启时，我们存储的数据将会丢失。）

***清单 11-7***。`MemoryRepository` 类

```csharp
using System.Collections.Generic;

namespace PartyInvites.Models.Repository {
    public class MemoryRepository: IRepository  {
        private List<GuestResponse> responses = new List<GuestResponse>();

        public IEnumerable<GuestResponse> GetAllResponses() {
            return responses;
        }

        public void AddResponse(GuestResponse response) {
            responses.Add(response);
        }
    }
}
```

在第 6 章中，我们向仓库类添加了一个静态的 `GetRepository` 方法，以便我们可以在整个应用程序中共享仓库的单个实例。在本章中，我们将采用不同的方法，该方法依赖于一种称为*依赖注入*的技术。当我们搭建好更多应用程序基础设施后，我们将向你展示其工作原理。

#### 添加基础设施

我们需要向应用程序添加一些基础设施，以便实现我们的模式。我们希望能够在网页（在模式中扮演视图角色）与展示器类之间建立关联，而无需在它们之间建立硬性依赖关系。这意味着我们需要定义一个接口，概述展示器的基本功能，我们通过创建包含 `IPresenter<T>` 接口的 `Presenters/IPresenter.cs` 文件来实现这一点，如清单 11-8 所示。

***清单 11-8***。`IPresenter<T>` 接口

```csharp
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public interface IPresenter<T> {
        IResult GetResult();
        IResult GetResult(T requestData);
    }
}
```

我们使用了泛型接口，因为它允许我们创建能够通过使用多个类型参数对不同数据类型进行操作的展示器类——我们将在本章后面实现摘要页面时向你展示这一点。

该接口定义了两个名为 `GetResult` 的方法。当视图需要初始化但请求中没有可用数据时，使用不带参数的方法。另一个版本的 `GetResult` 方法在有数据需要处理时使用，例如当用户提交表单时。

这两个方法都通过返回 `IResult` 接口的实现来为视图应执行的操作提供指导，以生成响应。我们在 `Presenters/Results/IResults.cs` 文件中定义了该接口，如清单 11-9 所示。

***清单 11-9***。`IResult` 接口

```csharp
namespace PartyInvites.Presenters.Results {
    public interface IResult {
    }
}
```

这只是一个空接口，我们可以用它来实现视图要执行的不同类型的操作。我们在示例项目中定义了两个 `IResult` 实现。第一个是 `RedirectResult`，如清单 11-10 所示，我们在 `/Presenters/Results/RedirectResult.cs` 文件中定义了它。



***清单 11-10***. `RedirectResult` 类

```
namespace PartyInvites.Presenters.Results {
    public class RedirectResult : IResult {
        private string url;

        public RedirectResult(string urlValue) {
            url = urlValue;
        }

        public string Url {
            get {
                return url;
            }
        }
    }
}
```

我们将使用这个类来指示我们希望将用户的浏览器重定向到其他地方。目标 URL 被传递给 `RedirectResult` 构造函数，并可以通过一个只读属性进行访问。

我们还定义了 `DataResult` 类，你可以在清单 11-11 中看到它（我们在 `/Presenters/Results/DataResult.cs` 文件中定义了它）。

***清单 11-11***. `DataResult` 类

```
namespace PartyInvites.Presenters.Results {
    public class DataResult<T> : IResult {
        private T dataItem;

        public DataResult(T data) {
            dataItem = data;
        }

        public T DataItem {
            get {
                return dataItem;
            }
        }
    }
}
```

这个类使用一个泛型类型参数来表示我们希望视图显示的数据对象。使用类型参数（而不是 `object`）将有助于我们测试是否从业务逻辑中获得了预期的结果类型。

#### 实现 RSVP 页面

现在我们已经有了仓库和基础设施，可以开始构建应用程序的其余部分，首先从捕获潜在派对嘉宾回复的功能开始。

### 创建 Presenter

我们将从创建 presenter 开始，它将包含支持用户提交的 RSVP 回复的业务逻辑。我们创建了一个名为 `/Presenters/RSVPPresenter.cs` 的新类文件，其内容如清单 11-12 所示。

***清单 11-12***. `RSVPPresenter` 类

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public class RSVPPresenter {

    }
}
```

我们将分阶段构建这个类，以使我们所遵循的过程非常清晰。清单 11-12 显示了该类的初始定义。下一步是声明 `RSVPPresenter` 类实现了 `IPresenter<T>` 接口，我们在清单 11-13 中完成了这一步。

***清单 11-13***. 声明对 `IPresenter<T>` 接口的支持

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public class RSVPPresenter : IPresenter<GuestResponse> {

    }
}
```

我们使用了泛型类型参数来指定这个类将对 `GuestResponse` 对象进行操作。下一步是显式实现该接口。最简单的方法是在代码列表中右键单击 `IPresenter` 名称，然后选择 `实现接口` ![arrow](img/arrow.jpg) `显式实现接口`。你可以在清单 11-14 中看到 Visual Studio 为支持该接口而添加到 `RSVPPresenter` 类中的代码。

***清单 11-14***. 显式实现 `IPresenter<GuestResponse>` 接口

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public class RSVPPresenter : IPresenter<GuestResponse> {

        IResult IPresenter<GuestResponse>.GetResult() {
            throw new System.NotImplementedException();
        }

        IResult IPresenter<GuestResponse>.GetResult(GuestResponse requestData) {
            throw new System.NotImplementedException();
        }
    }
}
```

![image](img/sq.jpg) **提示** 显式实现接口意味着我们定义的方法只有在实现类被转换为接口类型时才可访问。这意味着我们可以在一个类中实现多个定义了相同签名方法的接口。在本章后面介绍一个名为*依赖注入*的主题时，你会明白为什么我们如此热衷于正确实现接口。

剩下的就是在接口方法中实现我们需要的业务逻辑，你可以在清单 11-15 中看到。

***清单 11-15***. 在 `RSVPPresenter` 类中实现业务逻辑

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public class RSVPPresenter : IPresenter<GuestResponse> {

        public IRepository repository { get; set; }

        IResult IPresenter<GuestResponse>.GetResult() {
            return new DataResult<GuestResponse>(new GuestResponse());
        }

        IResult IPresenter<GuestResponse>.GetResult(GuestResponse requestData) {
            repository.AddResponse(requestData);
            if (requestData.WillAttend.Value) {
                return new RedirectResult("/Content/seeyouthere.html");
            } else {
                return new RedirectResult("/Content/sorryyoucantcome.html");
            }
        }
    }
}
```

当调用不带参数的 `GetResult` 方法重载时，我们将创建一个新的 `GuestResponse` 对象，并使用 `DataResult` 对象将其返回给视图。将生成新数据模型对象的代码保留在视图之外总是一个好主意，因为这在应用程序的生命周期中经常发生变化。

当调用 `GetResult` 方法的另一个重载时，我们将 `GuestResponse` 参数存储在仓库中，并返回一个 `RedirectResult` 对象，该对象指示浏览器应重定向到何处。为了访问仓库，我们定义了一个名为 `repository` 的属性，在使用该类之前必须设置该属性。

##### 创建视图

视图只是一个使用 presenter 类来处理其业务逻辑的 Web 表单。判断哪些是业务逻辑，哪些与处理请求和响应相关，需要根据具体情况来判断。很容易模糊不同组件之间的界限——当我们在第 2 章中提到需要纪律时，指的就是这类事情。我们认为业务逻辑是任何触及仓库或修改数据模型对象的代码——作为一个指导原则，它可以帮助你决定哪些代码放在哪里，当你习惯了这种方法后，你最终会形成自己的经验法则。

我们在 `Pages` 文件夹中创建了一个名为 `Default.aspx` 的新 Web 表单，你可以在清单 11-16 中看到其标记。

***清单 11-16***. `/Pages/Default.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="PartyInvites.Pages.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head id="Head1" runat="server">
    <title></title>
    <link rel="stylesheet" href="/Content/PartyStyles.css" />
</head>
<body>
    <form id="rsvpform" runat="server">
        <div>
            <h1>在 Jacqui 家跨年！</h1>
            <p>我们将举办一场激动人心的派对。你被邀请了！
```



```html
<div>
    <asp:ValidationSummary ID="validationSummary" runat="server" ShowModelStateErrors="true" />
</div>
<div>
    <label>您的姓名：</label>
    <input type="text" id="name" runat="server" />
</div>
<div>
    <label>您的邮箱：</label>
    <input type="text" id="email" runat="server" />
</div>
<div>
    <label>您的电话：</label>
    <input type="text" id="phone" runat="server" />
</div>
<div>
    <label>您会参加吗？</label>
    <select id="willattend" runat="server">
        <option value="">选择一个选项</option>
        <option value="true">是</option>
        <option value="false">否</option>
    </select>
</div>
<div>
    <button type="submit">提交 RSVP</button>
</div>
```

与第 1 章中对应的文件相比，有几处不同。首先，我们修改了文件开头 `Page` 指令中的 `Inherits` 属性值，以反映新的命名空间。（Visual Studio 会自动为您设置此项，但如果您从第 1 章的示例文件中复制粘贴，则需要格外小心。）另一个变化是，`link` 元素引用了位于 `Content` 文件夹新位置中的 `PartStyles.css` 文件。除此之外，这与我们在第 1 章中使用的标记完全相同。

在清单 11-17 中，您可以看到 `/Pages/Default.aspx.cs` 代码隐藏文件。我们在此处使用展示器来处理简单的业务逻辑，以便 Web 窗体能够履行视图角色，并专注于浏览器请求和响应。

**清单 11-17.** `/Pages/Default.aspx.cs` 代码隐藏文件

```csharp
using System;
using System.Web.ModelBinding;
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Pages
{
    public partial class Default : System.Web.UI.Page
    {
        public IPresenter<GuestResponse> presenter { get; set; }

        protected void Page_Load(object sender, EventArgs e)
        {
            presenter = new RSVPPresenter { repository = new MemoryRepository() };
            if (IsPostBack)
            {
                GuestResponse rsvp = ((DataResult<GuestResponse>)presenter
                    .GetResult()).DataItem;

                if (TryUpdateModel(rsvp, new FormValueProvider(
                        ModelBindingExecutionContext)))
                {
                    Response.Redirect(((RedirectResult)presenter.GetResult(rsvp)).Url);
                }
            }
        }
    }
}
```

我们使用了一个 `RSVPPresenter` 对象来生成新的 `GuestResponse` 对象，并处理用户提交的这些对象。这种方法的优点是我们可以在不更改代码隐藏类的情况下更改业务逻辑，但缺点正如您所见，处理展示器返回的 `IResult` 实现有些笨拙。遗憾的是，没有完美的模式，这是为了追求测试和维护灵活性而必须付出的代价之一。

![image](img/sq.jpg) **注意** 请注意，`Page_Load` 方法中的第一条语句创建了展示器和存储库对象。这是一种让应用程序启动并运行的临时措施，但它削弱了我们方法的一个优势，因为每个 Web 窗体都会硬编码依赖于其展示器和存储库实现，并且每个请求都会创建一个新的存储库。在本章后面，我们将向您展示如何使用一种称为*依赖注入*的技术来解决这个问题。

### 测试 RSVP 页面

现在我们已经可以测试所创建的页面了。

在解决方案资源管理器中右键单击 `/Pages/Default.aspx` 文件，然后选择 `设置为起始页`，以便浏览器自动加载此 Web 窗体。启动应用程序，可以通过 Visual Studio 工具栏或从 `调试` 菜单中选择 `开始调试`，您将看到图 11-3 中显示的内容。

![9781430242543_Fig11-03.jpg](img/9781430242543_Fig11-03.jpg)

图 11-3. 重新设计的 RSVP 页面

### 添加单元测试

当我们在上一节中启动应用程序时，我们能够看到基本功能正在运行。我们可以看到初始 HTML 内容已正确发送到浏览器，并且当我们提交表单时，应用程序按预期做出了响应。

这种测试可能非常有用，但我们只测试了加载 HTML 内容和提交表单的端到端场景。我们还想测试应用程序的各个组件，尤其是展示器类，因为在真实应用程序中，复杂性往往集中于此。在本章的这一部分，我们将向您展示如何使用 Visual Studio 内置的单元测试支持。我们不打算详细讨论测试方法——我们只想证明我们的方法使单元测试成为可能（并且简单）。有关 Visual Studio 功能的更多详细信息，请参阅 Adam 的 *Pro Visual Studio* 一书，该书也由 Apress 出版。

#### 创建单元测试项目

要设置单元测试，请确保调试器已停止，然后选择 `文件` ![arrow](img/arrow.jpg) `添加` ![arrow](img/arrow.jpg) `新建项目`。您将看到 `添加新项目` 对话框。使用左侧面板导航到 `已安装` ![arrow](img/arrow.jpg) `Visual C#` ![arrow](img/arrow.jpg) `测试` 类别，然后选择 `单元测试项目` 模板，如图 11-4 所示。

![9781430242543_Fig11-04.jpg](img/9781430242543_Fig11-04.jpg)

图 11-4. 向解决方案添加单元测试项目

![image](img/sq.jpg) **提示** 我们等到构建了大部分应用程序之后才添加单元测试项目，但您通常应该在开始时就这样做。某些测试方法，最著名的是*测试驱动开发*（TDD），要求您从定义测试开始，然后实现通过测试所需的代码。我们认为在 Web 窗体项目中进行任何单元测试都是一个好主意，我们鼓励您找到一种适合您开发流程且不超过您组织测试承受能力的方法。我们见过许多单元测试计划失败，因为推动者过于激进和仓促，最终变成了狂热分子（您已经知道我们对此的看法）。

将名称设置为 `PartyInvites.Tests`，然后单击 `确定` 按钮创建项目并将其添加到解决方案中。稍等片刻，您将看到 Visual Studio 在解决方案资源管理器窗口中添加了一个新项目。

![image](img/sq.jpg) **提示** 需要告诉 Visual Studio 解决方案中哪个项目是我们默认要启动的项目。创建测试项目后，在解决方案资源管理器窗口中右键单击 `PartyInvites` 项目，然后从弹出菜单中选择 `设置为启动项目`。现在，当您从 `调试` 菜单中选择 `开始调试` 时，将始终启动 Web 应用程序项目——如果不进行此更改，Visual Studio 将启动您在解决方案资源管理器中最近选择的项目。

在解决方案资源管理器中右键单击 `PartyInvites.Tests` 项，然后从弹出菜单中选择 `添加引用` 以打开 `引用管理器` 窗口。单击左侧面板中的 `解决方案` 项，然后选中 `PartyInvites` 条目左侧的复选框，如图 11-5 所示。



这将我们在 `PartyInvites` 项目中定义的类引入测试项目的作用域，并允许我们在测试中使用它们。

![9781430242543_Fig11-05.jpg](img/9781430242543_Fig11-05.jpg)

图 11-5. 向测试项目添加引用

点击 `OK` 按钮关闭对话框。Visual Studio 将更新解决方案资源管理器中 `PartyInvites.Tests` 项目的 `References` 项，以反映新的引用。

### 创建单元测试

单元测试是测试应用程序组件特定行为的方法。多个测试被分组到测试类中，Visual Studio 在创建新测试项目时会在 `UnitTest1.cs` 文件中创建这样一个类。

我们希望确保测试类具有有意义的名称，因此第一步是通过右键单击解决方案资源管理器中的 `UnitTest1.cs` 文件条目，并从弹出菜单中选择 `Rename` 来更改其名称。我们将使用此文件来包含 `RSVPPresenter` 类的测试，因此我们将名称设置为 `RSVPPresenterTests.cs`。当您更改文件名时，Visual Studio 会提供更新文件内部类名的选项，如图 图 11-6 所示。

![9781430242543_Fig11-06.jpg](img/9781430242543_Fig11-06.jpg)

图 11-6. 重命名测试类文件的效果

点击 `Yes` 按钮，Visual Studio 将重命名该文件并将其内容更新为 清单 11-18 所示。

**清单 11-18.** `RSVPPresenterTests.cs` 文件的初始内容

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;

namespace PartyInvites.Tests {
    [TestClass]
    public class RSVPPresenterTests {

        [TestMethod]
        public void TestMethod1() {
        }
    }
}
```

关于此类需要注意的重点是使用了 `TestClass` 属性，它告诉 Visual Studio 这是一个包含单元测试的类，以及使用了 `TestMethod` 属性，它表示一个单独的测试。在 清单 11-19 中，您可以看到我们如何为 `RSVPPresenter` 类定义了一个基本的单元测试。

**清单 11-19.** 为 `RSVPPresenter` 类定义单元测试

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Collections.Generic;
using System.Linq;
using PartyInvites.Models.Repository;
using PartyInvites.Models;
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Tests {
    [TestClass]
    public class RSVPPresenterTests {

        class MockRepository: IRepository {
            private List<GuestResponse> mockData = new List<GuestResponse> {
                new GuestResponse {Name = "Person1", WillAttend = true},
                new GuestResponse {Name = "Person2", WillAttend = false},
            };

            public IEnumerable<GuestResponse> GetAllResponses() {
                return mockData;
            }

            public void AddResponse(GuestResponse response) {
                mockData.Add(response);
            }
        }
        [TestMethod]
        public void Adds_Object_To_Repository() {

            // 安排
            IRepository repo = new MockRepository();
            IPresenter<GuestResponse> target = new RSVPPresenter {repository = repo};
            GuestResponse dataObject =
                new GuestResponse { Name = "TEST", WillAttend = true };

            // 执行
            IResult result = target.GetResult(dataObject);

            // 断言
            Assert.AreEqual(repo.GetAllResponses().Count(), 3);
            Assert.AreEqual(repo.GetAllResponses().Last().Name, "TEST");
            Assert.AreEqual(repo.GetAllResponses().Last().
WillAttend, true);
        }
    }
}
```

我们定义了一个名为 `Adds_Object_To_Repository` 的单元测试方法，它执行一些基本测试，以确保 presenter 类正确地将数据对象添加到存储库。真实的单元测试会更全面，并且适当的单元测试会测试类的许多不同方面，但我们只想向您展示使用 MVP 模式的效果。为此，我们保持简单。

在执行测试时，您通常不希望使用真实的数据存储库。相反，通常会使用*模拟实现*，它只实现执行测试所需的功能。在我们的示例中，我们为 `IRepository` 接口定义了一个模拟实现，其中包含一些初始数据——这在测试中非常常见且有用。

![image](img/sq.jpg) **提示** 为简单起见，我们使用 C# 类创建了模拟实现，但有一些优秀的库可以创建非常复杂的模拟对象，从而实现非常详细的单元测试。我们最喜欢的是 *Moq*，您可以在 `http://code.google.com/p/moq/` 了解它，并且可以使用 NuGet 将其添加到单元测试项目中。

我们遵循了一种称为“安排/执行/断言”的简单测试模式。在安排阶段，您为单元测试做准备，创建目标对象和测试所需的对象。在执行阶段，您执行要测试的过程。在断言阶段，您检查是否获得了预期结果。Visual Studio 对单元测试的支持依赖于 `Assert` 类进行这些检查，该类定义了许多静态方法，以便您可以评估不同类型的条件。我们使用了 `Assert.AreEqual` 方法来检查两个值是否相同，但还有许多其他可用的方法，如 表 11-2 所示。

表 11-2. 静态 `Assert` 方法

| 方法 | 描述 |
| --- | --- |
| `AreEqual<T>(T, T)` | 断言类型 `T` 的两个对象具有相同的值 |
| `AreNotEqual<T>(T, T)` | 断言类型 `T` 的两个对象不具有相同的值 |
| `AreSame<T>(T, T)` | 断言两个变量引用同一个对象 |
| `AreNotSame<T>(T, T)` | 断言两个变量引用不同的对象 |
| `Fail()` | 使断言失败——不检查任何条件 |
| `Inconclusive()` | 表示无法明确确定单元测试的结果 |
| `IsTrue(bool)` | 断言一个 `bool` 值为 true——最常用于评估返回 `bool` 结果的表达式 |
| `IsFalse(bool)` | 断言一个 `bool` 值为 false |
| `IsNull(object)` | 断言一个变量未分配对象引用 |
| `IsNotNull(object)` | 断言一个变量已分配对象引用 |
| `IsInstanceOfType(object, Type)` | 断言一个对象是指定类型或派生自指定类型 |
| `IsNotInstanceOfType(object, Type)` | 断言一个对象不是指定类型 |

要执行单元测试，请选择 `Test` ![arrow](img/arrow.jpg) `Run` ![arrow](img/arrow.jpg) `All Tests`。Visual Studio 将编译应用程序和单元测试项目，然后打开测试资源管理器窗口，我们在 图 11-7 中展示了该窗口。

![9781430242543_Fig11-07.jpg](img/9781430242543_Fig11-07.jpg)

图 11-7. Visual Studio 测试资源管理器对话框

我们只有一个单元测试，这并不会产生最有趣的显示——但在实际项目中，您通常会有数百个测试，而测试资源管理器对话框允许您决定运行哪些测试，并为您提供在测试失败时追踪问题的工具。

### 测试输入值

我们经常发现使用单元测试来检查对应用程序运行至关重要的方法的参数值范围非常有用。



程序员通常会对自己需要处理的值的类型做出假设，而这些假设往往未能考虑到用户可能带来的想象力，从而创造出意想不到的情况。我们不能合理地期望用户知道我们做了哪些假设，因此必须花一些时间思考我们的设计，并测试我们编写的代码。

作为一个简单的例子，我们将测试 `GuestResponse.WillAttend` 属性可以设置的值范围，以及它们对 `RSVPPresenter` 类的影响。在清单 11-20 中，你可以看到我们在单元测试项目的 `RSVPPresenterTests` 类中添加的新单元测试。

**清单 11-20**。为 `WillAttend` 值添加单元测试

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Collections.Generic;
using System.Linq;
using PartyInvites.Models.Repository;
using PartyInvites.Models;
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Tests {
    [TestClass]
    public class RSVPPresenterTests {

        class MockRepository: IRepository {
            // ...为简洁起见省略了语句...
        }

        [TestMethod]
        public void Adds_Object_To_Repository() {
            // ...为简洁起见省略了语句...
        }

        [TestMethod]
        public void Handles_WillAttend_Values() {
            // 安排
            IRepository repo = new MockRepository();
            IPresenter<GuestResponse> target = new RSVPPresenter { repository = repo };
            bool?[] values = {true, false, null};

            // 执行与断言
            foreach (bool? testValue in values) {
                GuestResponse dataObject =
                    new GuestResponse { Name = "TEST", WillAttend = testValue };
                IResult result = target.GetResult(dataObject);
                Assert.IsInstanceOfType(result, typeof(RedirectResult));

            }
        }
    }
}
```

在这个测试中，我们将执行和断言阶段合并，以便使用 `foreach` 循环来测试 `bool?` 属性的每个可能值（即 `true`、`false` 和 `null`）。当我们运行测试时，会在测试资源管理器中看到如图 11-8 所示的输出。

![9781430242543_Fig11-08.jpg](img/9781430242543_Fig11-08.jpg)

图 11-8。一个失败的单元测试

我们的新单元测试失败了。要查看发生了什么，我们可以点击测试资源管理器中“失败的测试”部分的项目来查看详细信息，如图 11-9 所示。

![9781430242543_Fig11-09.jpg](img/9781430242543_Fig11-09.jpg)

图 11-9。显示失败单元测试的详细信息

测试遇到了由 `RSVPPresenter` 类抛出的异常。当 `GuestResponse` 对象的 `WillAttend` 属性为 `null` 时，问题就出现了，如清单 11-21 所示。我们只是假设 `WillAttend.Value` 属性是已定义的。

**清单 11-21**。`RSVPPresenter` 类中 `null` 值的问题

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public class RSVPPresenter : IPresenter<GuestResponse> {

        public IRepository repository { get; set; }

        IResult IPresenter<GuestResponse>.GetResult() {
            return new DataResult<GuestResponse>(new GuestResponse());
        }

        IResult IPresenter<GuestResponse>.GetResult(GuestResponse requestData) {
            repository.AddResponse(requestData);
            if (requestData.WillAttend.Value) {
                return new RedirectResult("/Content/seeyouthere.html");
            } else {
                return new RedirectResult("/Content/sorryyoucantcome.html");
            }
        }
    }
}
```

我们之前没有看到这个问题，是因为表单提交时执行的数据验证屏蔽了 `null` 值。我们可以依赖这种保护，但经验告诉我们这是个坏主意。在未来的某个时候，我们需要更改数据验证的方式，`null` 值就会开始传入 `RSVPPresenter` 类。更好的方法是确保 `RSVPPresenter` 能够处理它可能遇到的所有值范围，这样我们将来就不会有任何问题。

解决这个问题的方法有很多，但我们将在遇到 `null` 值时抛出一个异常，如清单 11-22 所示。

**清单 11-22**。通过将 `null` 值合并为 `false` 来处理

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public class RSVPPresenter : IPresenter<GuestResponse> {

        public IRepository repository { get; set; }

        IResult IPresenter<GuestResponse>.GetResult() {
            return new DataResult<GuestResponse>(new GuestResponse());
        }

        IResult IPresenter<GuestResponse>.GetResult(GuestResponse requestData) {
            repository.AddResponse(requestData);
            if (!requestData.WillAttend.HasValue) {
                throw new System.ArgumentNullException("WillAttend");
            } else if (requestData.WillAttend.Value) {
                return new RedirectResult("/Content/seeyouthere.html");
            } else {
                return new RedirectResult("/Content/sorryyoucantcome.html");
            }
        }
    }
}
```

我们可以更新单元测试以反映这一变化，如清单 11-23 所示。

**清单 11-23**。更新单元测试以反映目标类的变化

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Collections.Generic;
using System.Linq;
using PartyInvites.Models.Repository;
using PartyInvites.Models;
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Tests {

    [TestClass]
    public class RSVPPresenterTests {

        class MockRepository: IRepository {
            // ...为简洁起见省略了语句...
        }

        [TestMethod]
        public void Adds_Object_To_Repository() {
            // ...为简洁起见省略了语句...
        }

        [TestMethod]
        public void Handles_WillAttend_Bool_Values() {
            // 安排
            IRepository repo = new MockRepository();
            IPresenter<GuestResponse> target = new RSVPPresenter { repository = repo };
            bool?[] values = {true, false};

            // 执行与断言
            foreach (bool? testValue in values) {
                GuestResponse dataObject =
                    new GuestResponse { Name = "TEST", WillAttend = testValue };
                IResult result = target.GetResult(dataObject);
                Assert.IsInstanceOfType(result, typeof(RedirectResult));

            }
        }

        [TestMethod]
        [ExpectedException(typeof(ArgumentNullException))]
        public void Handles_WillAttend_Null_Values() {
            // 安排
            IRepository repo = new MockRepository();
            IPresenter<GuestResponse> target = new RSVPPresenter { repository = repo };

            // 执行
            GuestResponse dataObject
                = new GuestResponse { Name = "TEST", WillAttend = null };
            IResult result = target.GetResult(dataObject);
        }
    }
}
```



`GetResult(dataObject);`

我们将测试拆分为两个，以便 `true` 和 `false` 值由 `Handles_WillAttend_Bool_Values` 方法测试，而 `null` 值由 `Handles_WillAttend_Null_Values` 方法测试。我们为新的单元测试应用了 `ExpectedException` 特性，这告诉 Visual Studio 我们期望该测试会引发异常。我们将 `null` 测试拆分到一个单独的方法中，因为一旦遇到异常，测试方法的执行就会停止，我们不希望将其他地方引发的 `ArgumentNullException` 与我们刚刚添加的混淆。现在运行单元测试，会看到如图 11-10 所示的结果。

![9781430242543_Fig11-10.jpg](img/9781430242543_Fig11-10.jpg)

图 11-10. 运行修改后的单元测试

我们使用 MVP 模式意味着能够将 `RSVPPresenter` 类与应用程序的其他部分隔离开，并用我们在整体测试应用程序时根本无法生成的值来测试它。在实际项目中，我们会继续向 `/Pages/Default.aspx` 文件添加代码来处理异常，但本章将跳过这一步，以便专注于实现 MVP 模式的其余部分以及应用程序的其余部分。

### 添加依赖注入

在创建 `Default.aspx.cs` 文件时，我们走了一条捷径，你可以在清单 11-24 中看到。

**清单 11-24.** `/Pages/Default.aspx.cs` 文件

```
using System;
using System.Web.ModelBinding;
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Pages {
    public partial class Default : System.Web.UI.Page {

        public IPresenter<GuestResponse> presenter { get; set;}

        protected void Page_Load(object sender, EventArgs e) {

            presenter = new RSVPPresenter {repository = new MemoryRepository()};
            if (IsPostBack) {
                GuestResponse rsvp = ((DataResult<GuestResponse>)presenter
                    .GetResult()).DataItem;
                if (TryUpdateModel(rsvp, new FormValueProvider(
                        ModelBindingExecutionContext))) {
                    Response.Redirect(((RedirectResult)presenter.GetResult(rsvp)).Url);
                }
            }
        }
    }
}
```

我们费尽心思创建了接口及其实现，然后却直接实例化了 `RSVPPresenter` 和 `MemoryRepository` 类。我们的目标之一是尽可能保持组件的分离，但仅凭一条语句，我们就在视图与 presenter 及 repository 类之间创建了依赖关系。这意味着，如果我们想更改所使用的 `IPresenter` 或 `IRepository` 接口的实现，就必须编辑所有代码隐藏文件，找到并更改类引用。

更好的方法是使用*依赖注入*（DI），也称为*控制反转*。简单来说，DI 允许我们维护应用程序中使用的接口及其实现列表。一个名为 *DI 容器*的软件组件负责在需要时实例化实现类，从而让我们能够从视图和 presenter 类中移除对类名的引用。

#### 添加 Ninject 包

有许多可用的 DI 容器，但我们最喜欢的是 Ninject，你可以在 `http://ninject.org` 上了解它。在 Web Forms 应用程序中设置 Ninject 的最佳方式是使用 NuGet 安装 `Ninject.Web` 包，如图 11-11 所示。

（在选择 `项目` ![arrow](img/arrow.jpg) `管理 NuGet 包` 之前，请确保在解决方案资源管理器中选中了 `PartyInvites` 项目——而不是单元测试项目。）

![9781430242543_Fig11-11.jpg](img/9781430242543_Fig11-11.jpg)

图 11-11. 使用 NuGet 将 `Ninject.Web` 包添加到 `PartyInvites` 项目

NuGet 下载了三个包来满足我们的要求——这是使用 NuGet 的好处之一。它管理依赖关系，因此你无需自行查找所需库的特定版本。

安装过程完成后，你会注意到项目中添加了一个 `App_Start` 文件夹。这是放置应用程序启动时所需功能的标准位置，它将包含两个新类：`NinjectWeb.cs` 和 `NinjectWebCommon.cs`。

打开 `NinjectWebCommon.cs` 文件，找到文件底部的 `RegisterServices` 方法。将清单 11-25 中所示的语句添加到 `RegisterServices` 方法中。

**清单 11-25.** 向 `RegisterServices` 方法添加依赖注入信息

```
...
private static void RegisterServices(IKernel kernel) {
    DIConfiguration.SetupDI(kernel);
}
...
```

我们喜欢将依赖注入的配置信息放在一个单独的类文件中，添加到 `RegisterServices` 方法中的语句将调用名为 `DIConfiguration` 的类中的 `SetupDI` 方法。我们在一个名为 `/App_Start/DIConfiguration.cs` 的新文件中定义了该类，其内容如清单 11-26 所示。

**清单 11-26.** `/App_Start/DIConfiguration.cs` 文件的内容

```
using Ninject;
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters;
using System.Collections.Generic;

namespace PartyInvites.App_Start {
    public static class DIConfiguration {

        public static void SetupDI(IKernel kernel) {
            kernel.Bind<IPresenter<GuestResponse>>().To<RSVPPresenter>();
            kernel.Bind<IRepository>().To<MemoryRepository>().InSingletonScope();
        }
    }
}
```

我们在这个类中设置了两组关系。第一组告诉 Ninject，当收到对 `IPresenter<GuestResponse>` 接口的请求时，我们希望它使用 `RSVPPresenter` 类，如下所示：

```
...
kernel.Bind<IPresenter<GuestResponse>>().To<RSVPPresenter>();
...
```

`Ninject.IKernel` 接口定义了强类型的 `Bind` 方法，我们调用它来指定要设置的接口。`Bind` 方法返回的对象允许我们将 `RSVPPresenter` 类关联为要使用的实现。当我们像这样使用 `Bind` 和 `To` 方法时，我们告诉 Ninject，对于它收到的每个 `IPresenter<GuestResponse>` 实现请求，都应该创建一个新的 `RSVPPresenter` 类实例。

我们设置的第二组关系略有不同：

```
...
kernel.Bind<IRepository>().To<MemoryRepository>().InSingletonScope();
...
```

添加 `InSingletonScope` 方法调用告诉 Ninject，它应该使用 `MemoryRepository` 类的单个实例来响应所有对 `IRepository` 接口的请求。你可能还记得，我们在第 6 章中不得不设置静态方法和变量，以确保所有页面能够共享 repository 的单个实例。本章中我们不想再采用那种方法，因为那意味着 presenter 类必须知道所使用的 `IRepository` 实现的名称。通过使用 Ninject，我们可以在不使用 `static` 方法和变量的情况下确保共享类的单个实例。



### 配置注入

Ninject 会自动进行配置，以便 ASP.NET 框架在处理 Web 请求需要新类时使用它。当 Ninject 创建类的新实例时，它会查找 `Ninject.Inject` 特性，该特性表示我们希望它创建某个实现类的实例，并用它来设置属性的值。你可以在清单 11-27 中看到我们是如何做到这一点的，该清单展示了应用于 `RSVPPresenter` 类的 `Inject` 特性。

**清单 11-27**. 将 `Inject` 特性应用于 `RSVPPresenter` 类

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Presenters {
    public class RSVPPresenter : IPresenter<GuestResponse> {

        [Ninject.Inject]
        public IRepository repository { get; set; }

        IResult IPresenter<GuestResponse>.GetResult() {
            return new DataResult<GuestResponse>(new GuestResponse());
        }

        IResult IPresenter<GuestResponse>.GetResult(GuestResponse requestData) {
            repository.AddResponse(requestData);
            if (!requestData.WillAttend.HasValue) {
                throw new System.ArgumentNullException("WillAttend");
            } else if (requestData.WillAttend.Value) {
                return new RedirectResult("/Content/seeyouthere.html");
            } else {
                return new RedirectResult("/Content/sorryyoucantcome.html");
            }
        }
    }
}
```

当 Ninject 在此类中遇到 `Inject` 特性时，它会知道我们希望它为 `IRepository` 接口创建指定实现类的实例，并将其赋值给 `repository` 属性。通过这种方式，我们能够指定要使用 `MemoryRepository` 类，而 `RSVPPresenter` 甚至无需知道它的存在。如果我们想更改所使用的存储库实现，只需更改 `DIConfiguration` 类中的配置，该更改就会在应用程序中任何将 `Inject` 特性应用于类型为 `IRepository` 的属性的地方生效。

在清单 11-28 中，你可以看到我们如何将特性应用于 `Default.aspx.cs` 类，并移除了按名称创建实现类实例的语句。

**清单 11-28**. 将 DI 应用于 `Default.aspx.cs` 类

```
using System;
using System.Web.ModelBinding;
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Pages {
    public partial class Default : System.Web.UI.Page {

        [Ninject.Inject]
        public IPresenter<GuestResponse> presenter { get; set;}

        protected void Page_Load(object sender, EventArgs e) {

            // 此语句已被注释掉
            presenter = new RSVPPresenter {repository = new MemoryRepository()};
            if (IsPostBack) {
                GuestResponse rsvp = ((DataResult<GuestResponse>)presenter
                    .GetResult()).DataItem;
                if (TryUpdateModel(rsvp, new FormValueProvider(
                        ModelBindingExecutionContext))) {
                    Response.Redirect(((RedirectResult)presenter.GetResult(rsvp)).Url);
                }
            }
        }
    }
}
```

我们只是浅尝辄止地介绍了 Ninject 的用法，但你可以看到，仅用几行代码和几个特性，我们就能够从类中移除所有对接口实现的引用，并创建一个单一的定义，从而允许我们更改所使用的实现类，而无需遍历整个应用程序进行手动修改。

### 完成应用程序

我们现在要做的就是添加摘要页面来完成应用程序。我们在 `Pages` 文件夹中添加了一个名为 `Summary.aspx` 的新 Web 窗体。你可以在清单 11-29 中看到其内容。

**清单 11-29**. `/Pages/Summary.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Summary.aspx.cs"
    Inherits="PartyInvites.Pages.Summary" %>
<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head id="Head1" runat="server">
    <title></title>
    <link rel="stylesheet" href="/Content/PartyStyles.css" />
</head>
<body>
    <h2>RSVP 摘要</h2>
    <h3>将参加的人</h3>
    <table>
        <thead><tr><th>姓名</th><th>电子邮件</th><th>电话</th></tr></thead>
        <tbody><%= GetResponses(true) %></tbody>
    </table>
    <h3>不会参加的人</h3>
    <table>
        <thead><tr><th>姓名</th><th>电子邮件</th><th>电话</th></tr></thead>
        <tbody><%= GetResponses(false) %></tbody>
    </table>
</body>
</html>
```

此 Web 窗体中的代码片段调用了 `GetResponses` 方法，该方法定义在 `/Pages/Summary.aspx.cs` 代码隐藏文件中，如清单 11-30 所示。

**清单 11-30**. 实现 `/Pages/Summary.aspx.cs` 代码隐藏文件

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using PartyInvites.Models;
using PartyInvites.Presenters;
using PartyInvites.Presenters.Results;

namespace PartyInvites.Pages {
    public partial class Summary : System.Web.UI.Page {
        private IEnumerable<GuestResponse> data;

        [Ninject.Inject]
        public IPresenter<IEnumerable<GuestResponse>> presenter {get; set;}

        protected void Page_Load(object sender, EventArgs e) {
            data = ((DataResult<IEnumerable<GuestResponse>>)presenter
                .GetResult()).DataItem;
        }

        protected string GetResponses(bool accepted) {
            StringBuilder html = new StringBuilder();
            var selectedData = data.Where(r => r.WillAttend.HasValue
                && r.WillAttend.Value == accepted);
            foreach (var rsvp in selectedData) {
                html.Append(String.Format("<tr><td>{0}</td><td>{1}</td><td>{2}</td>",
                    rsvp.Name, rsvp.Email, rsvp.Phone));
            }
            return html.ToString();
        }
    }
}
```

我们使用 Ninject 注入 `IPresenter<IEnumerable<GuestResponse>>` 接口的一个实现，以便能够获取存储库中的数据对象。请注意，我们并未直接访问存储库——即使对于简单操作，我们也始终通过 presenter 进行。这保持了 MVP 实现的完整性，并且意味着我们以后可以轻松地在 presenter 类中插入业务逻辑（如果需要）。

### 创建 Presenter

我们将重用 `RSVPPresenter` 类，以便拥有一个处理所有 `GuestResponse` 对象的单一 presenter。你可以在清单 11-31 中看到我们如何在 `RSVPPresenter` 类中显式实现 `IPresenter<IEnumerable<GuestResponse>>` 接口。

**清单 11-31**. 在 `RSVPPresenter` 类中实现一个新的 presenter 接口

```
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters.Results;
using System.Collections.Generic;

namespace PartyInvites.Presenters {
    public class RSVPPresenter : IPresenter<GuestResponse>,
        IPresenter<IEnumerable<GuestResponse>>{

        [Ninject.Inject]
        public IRepository repository { get; set; }

        IResult IPresenter<GuestResponse>.GetResult() {
            return new DataResult<GuestResponse>(new GuestResponse());
        }

        IResult IPresenter<GuestResponse>.
```



`GetResult(GuestResponse requestData) {  
    repository.AddResponse(requestData);  
    if (!requestData.WillAttend.HasValue) {  
        throw new System.ArgumentNullException("WillAttend");  
    } else if (requestData.WillAttend.Value) {  
        return new RedirectResult("/Content/seeyouthere.html");  
    } else {  
        return new RedirectResult("/Content/sorryyoucantcome.html");  
    }  
}  

IResult IPresenter<IEnumerable<GuestResponse>>.GetResult() {  
    return new DataResult<IEnumerable<GuestResponse>>(repository  
        .GetAllResponses());  
}  

IResult IPresenter<IEnumerable<GuestResponse>>.GetResult(  
        IEnumerable<GuestResponse> requestData) {  
    throw new System.NotImplementedException();  
}`

我们只需要实现不带参数的 `GetResult` 方法，因为 `Summary.aspx` Web 窗体没有从浏览器提交任何数据。可以看到，我们仅使用存储库获取所有可用的数据对象，并通过 `DataResult` 对象将它们返回给视图。

### 配置依赖注入

最后一步是在 `/App_Start/DIConfiguration` 类的 `SetupDI` 方法中添加一个条目，告诉 Ninject 我们希望它为 `IPresenter<IEnumerable<GuestResponse>>` 接口的请求创建 `RSVPPresenter` 类的实例，如清单 11-32 所示。

**清单 11-32**。添加新的 DI 配置条目

```
using Ninject;
using PartyInvites.Models;
using PartyInvites.Models.Repository;
using PartyInvites.Presenters;
using System.Collections.Generic;

namespace PartyInvites.App_Start {
    public static class DIConfiguration {

        public static void SetupDI(IKernel kernel) {
            kernel.Bind<IPresenter<GuestResponse>>().To<RSVPPresenter>();
            kernel.Bind<IPresenter<IEnumerable<GuestResponse>>>().To<RSVPPresenter>();
            kernel.Bind<IRepository>().To<MemoryRepository>().InSingletonScope();
        }
    }
}
```

完成这些后，我们就使用偏好的 MVP 模式版本重新实现了 `PartyInvites` 应用程序。

### 总结

在本章中，我们向您展示了如何创建一个遵循模型/视图/展示器模式的 Web 窗体应用程序。结果是，该应用程序需要更多的设置工作，但允许组件被隔离以进行单元测试，并且可以轻松替换为新的实现。

我们并不是说 MVP 方法适用于每个项目，但我们认为其好处值得考虑，特别是当您的组织希望提高软件质量，但尚未准备好跃迁到像 MVC 框架这样的平台时。Web 窗体有很多值得喜欢的地方，而 MVP 模式帮助您创建结合了 Web 窗体功能优势以及单元测试、组件化开发和依赖注入所提供的稳健性的 Web 应用程序。在本书的第二部分，我们将深入探讨 ASP.NET 框架各个功能的细节，提供支撑我们迄今为止所采用的广度优先方法的深度知识。

# 第二部分

![image](img/frontdot.jpg)

## ASP.NET 核心平台

在本书的这一部分，我们将向您展示 ASP.NET 如何处理 HTTP 请求以及 Web 窗体实际上是如何工作的。我们还将展示 ASP.NET 平台的核心功能，这些功能对于构建健壮且完整的 Web 应用程序至关重要。

# 第 12 章

![image](img/frontdot.jpg)

## 使用 Web 窗体

在本书的这一部分，我们将研究 ASP.NET 框架处理请求的端到端序列。

我们还将探讨如何根据您的需求自定义该过程——但在深入细节之前，我们将先看看位于 ASP.NET 框架应用程序核心的组件：Web 窗体。

我们将解释 Web 窗体的用途，演示它包含的不同类型的内容，并解释代码隐藏类和母版页的支持作用。我们还将向您展示 ASP.NET 框架如何处理 Web 窗体以生成 HTML，这将有助于将后续内容置于上下文中。

您会发现，我们对于应如何使用不同类型的内容以及与 Web 窗体相关的不同类型文件提出了规范性建议。您不必遵循我们的建议，但如果您这样做，最终将获得更健壮、更易于测试和维护的应用程序。正如我们在本书第一部分中所解释的，Web 窗体非常灵活，很容易创建一个在将来进行更改时会带来麻烦的应用程序。我们曾多次遇到这种麻烦，因此对哪些方法有效、哪些无效有了非常清晰的认识——我们将指出使用每个功能的最佳方式。我们的指导原则是：我们希望应用程序中的每个标记或代码区域只编写一次；我们希望将显示内容的部分与包含应用程序/业务逻辑的部分分离开来；并且我们不会为了短期利益而使用 ASP.NET 框架功能，从而给自己带来长期困难。

### 创建示例项目

对于本章，我们使用 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `WebForms` 的新 Visual Studio 项目。我们向项目添加了一个名为 `Default.aspx` 的新 Web 窗体。这历来是 Web 应用程序中初始登录页面的 Web 窗体名称的惯例，但正如我们在 `SportStore` 应用程序中所示，最近的特性（如 URL 路由）已降低了此惯例的重要性。我们仍然使用 `Default.aspx` 作为项目的起点，但这更多是出于习惯而非必要。

当您向项目添加 Web 窗体时，Visual Studio 会创建三个文件。在本节中，我们将向您展示每个文件的内容，并在后续章节中解释每个文件的用途。

第一个文件是 Web 窗体本身，扩展名为 `ASPX`。在我们的示例中，该文件是 `Default.aspx`，您可以在清单 12-1 中看到其初始内容。

**清单 12-1**。`Default.aspx` 文件的初始内容

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>

<!DOCTYPE html>

<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
        
    </div>
    </form>
</body>
</html>
```

第二个文件是代码隐藏类，扩展名为 `CS`，通常以其关联的 Web 窗体命名。在我们的示例中，该文件是 `Default.aspx.cs`。您不必遵循 Visual Studio 使用的命名约定，但大多数人都会这样做。您可以在清单 12-2 中看到 `Default.aspx.cs` 文件的内容。

**清单 12-2**。`Default.aspx.cs` 文件的初始内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace WebForms {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }
    }
}
```

最后一个文件是设计器文件，扩展名为 `DESIGNER`。



CS` 文件扩展名——该文件由可视化设计工具使用，我们在本书中不推荐也不使用这类工具。我们仅在（本章稍后）提及一次设计器文件，之后便不再引用这些文件。即使你使用了可视化设计器，也无需对这些文件进行任何操作——它们是自动生成的，不会在 Web 应用程序编程中直接使用。

### 理解 Web 窗体文件

我们将从 `ASPX` 文件开始，该文件包含 ASP.NET 框架用于生成请求响应的标记。与所有 Web 应用程序框架一样，ASP.NET 框架允许我们在 HTML 中定义程序化元素，从而为不同请求生成定制响应，这正是动态 Web 应用的基础。除了常规 HTML 元素外，Web 窗体文件包含三类内容：代码片段、可编程 HTML 元素和控件。你在之前的示例中已经见过这三类内容，但我们将逐一回顾，为后续章节奠定基础。

#### 应使用哪种动态内容？

如你所见，在 Web 窗体中生成动态内容时有多种选择。你可以在代码片段、控件甚至代码隐藏文件（本章稍后介绍）之间进行选择。那么，该如何选择呢？

在决定如何构建应用程序时，始终遵循两条规则：尽可能少地在代码片段中放置内容，并避免重复代码。

仅当你想向 HTML 响应中添加简单数据值时使用代码片段。保持代码片段简短简洁——如果你无法通过单个 C# 语句实现目标，则不应使用代码片段，因为复杂的代码片段难以测试、修改和维护。

处理请求、执行 CRUD 操作和管理用户会话所需的所有逻辑应放入代码隐藏类中。

代码隐藏类应仅包含特定于单个 Web 窗体的代码。如果存在多个 Web 窗体之间共享的代码，则应创建共享类（如我们在 `SportsStore` 应用程序中使用的 `Repository`）或创建自定义控件。当需要创建共享功能或为输出生成 HTML 时使用控件；否则使用共享类。

#### 使用代码片段

*代码片段*是放置在 `<%` 和 `%>` 标签之间的 C# 表达式，但正如我们在本书第 1 部分中所示，存在不同类型的代码片段。在表 12-1 中，我们列出了可在代码片段中使用的不同起始标签类型及其含义。如果描述现在看起来难以理解，不必担心——我们稍后将演示每种代码片段，并且你会在本书中看到无数示例。

当你刚接触 ASP.NET 时，可能会忘记每种代码片段的作用，因此我们在表中编写了描述以帮助你记忆。（你可能想高亮显示此表——我们保证在学习编写 Web 窗体应用程序时，你会反复参考它。）

表 12-1. Web 窗体代码片段类型

| 代码片段标签 | 描述 |
| --- | --- |
| `<%` | 表示标准代码片段，包含由 ASP.NET 框架计算的代码语句。如果要在发送给浏览器的响应中包含 HTML，则必须在代码片段中使用 `Response.Write` 方法。 |
| `<%=` | 表示内容代码片段。与标准代码片段类似，但结果会直接插入到发送给浏览器的响应中，无需显式调用 `Response.Write`。 |
| `<%:` | 表示编码代码片段。与 `<%=` 类似，但响应会进行 HTML 编码。 |
| `<%#` | 表示数据绑定代码片段，用于引用当前数据对象。 |
| `<%#:` | 表示编码数据绑定代码片段，其中数据绑定值会被编码。 |
| `<%$` | 属性代码片段。用于引用配置值，例如在 `Web.config` 中定义的值。 |
| `<%@` | 表示指令，用于配置 Web 窗体（或控件或母版页，具体取决于指令类型。我们将在本章稍后介绍指令）。 |

我们将在后续章节中演示每种代码片段类型，包括本书第 1 部分中已介绍的类型。代码片段的某些方面将在本书后续其他主题中介绍，我们会告知你查找这些额外信息的位置。

#### 使用标准代码片段

最基本的代码片段类型是*标准代码片段*，它包含常规 C# 语句，在窗体处理时由 ASP.NET 框架计算。在清单 12-3 中，你可以看到一个标准代码片段的简单示例，我们将其添加到 `Default.aspx` 文件中。

***清单 12-3***. 向 `Default.aspx` 文件添加标准代码片段

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>

<!DOCTYPE html>

<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title></title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
        我住在：
        <% string[] cities = { "London", "New York", "Paris" };
            string myCity = cities[new Random().Next(cities.Length)];
            Response.Write(myCity);%>
    </div>
    </form>
</body>
</html>
```

我们定义了一个包含三个 `string` 值（代表城市）的数组，并随机选择其中一个。使用标准代码片段时，我们必须调用 `Response.Write` 方法将内容添加到发送给浏览器的响应中，这里我们添加了所选的城市名称。效果是其中一个字符串值（例如 `London`）会被添加到发送给浏览器的 HTML 文档中。

![image](img/sq.jpg) **注意** 标准代码片段可以包含*任何* C# 代码。请小心——你可能会从简单内容开始，但随着逐步添加功能，最终会陷入难以阅读和维护的大量代码中。我们很少使用标准代码片段，并建议你遵循相同策略。相反，应在代码隐藏类中创建方法，并使用内容代码片段调用这些方法（我们将在下一节演示此技术）。

#### 使用内容代码片段

*内容代码*片段是一种便捷方式，无需调用 `Response.Write` 方法即可将内容插入到发送给浏览器的响应中，最常用于调用代码隐藏类中的方法。在清单 12-4 中，你可以看到我们将城市名称代码移到了 `Default.aspx.cs` 文件的一个方法中。

***清单 12-4***. 在代码隐藏类中定义方法

```
using System;

namespace WebForms {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
        }

        protected string GetCity() {
            string[] cities = { "London", "New York", "Paris" };
            return cities[new Random().Next(cities.Length)];
        }
    }
}
```

在清单 12-5 中，你可以看到我们如何使用内容代码片段调用 `GetCity` 代码隐藏方法，并将其返回的结果插入到 HTML 响应中。

***清单 12-5***. 在 `Default.aspx` 文件中使用内容代码片段

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>

<!DOCTYPE html>

<html xmlns = " http://www.w3.
```



```html
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        I live in: <% = GetCity() %>
    </div>
    </form>
</body>
</html>
```

这是我们推荐你使用的替代标准代码块的方法——将你的 C# 语句放入一个方法中，然后通过内容代码块调用该方法。代码块中唯一应该包含的代码就是方法调用，以及对返回结果进行格式化的其他调用——你在 `SportStore` 应用中已经看到我们如何使用 `ToString("c")` 来格式化货币结果。

![image](img/sq.jpg) **提示** 如果你只从我们关于关注点分离的建议中采纳一条实践，那就选这条吧。让你的 Web Form 代码块尽可能简单，并将所有应用逻辑放在代码隐藏类中。即使你忽略我们推荐的其他所有内容，这个简单的技巧也能帮助你管理、扩展和维护你的 Web Forms 项目，并为你节省无数小时的痛苦和困惑。

如果你有任何理由不信任要添加到 HTML 响应中的数据值，就应该使用*编码后的*内容代码块——当你显示从用户那里获取的数据值时尤其如此。为了演示这个问题，我们修改了 `Default.aspx.cs` 代码隐藏类中 `GetCity` 方法返回的数据值，如列表 12-6 所示。

***列表 12-6***。修改代码隐藏类返回的数据

```csharp
using System;

namespace WebForms {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
        }

        protected string GetCity() {
            //string[] cities = { "London", "New York", "Paris" };
            string[] cities
                 = {" < input id = password/> < button type = submit > Submit</button > " };
            return cities[new Random().Next(cities.Length)];
        }
    }
}
```

我们将城市名称替换为一个包含有效 HTML 元素的字符串，并假设这些数据是由用户提供的。当我们请求 `Default.aspx` Web Form 时，内容代码块会将这个 HTML 片段插入到响应中，导致浏览器向用户显示该元素，如图 12-1 所示。

![9781430242543_Fig12-01.jpg](img/9781430242543_Fig12-01.jpg)

图 12-1。在响应中包含未编码的 HTML 字符串的效果

这是一个相当简单的例子，但你可以看到问题所在。最好的情况是，内容并非恶意添加，我们只是遇到了一个损坏的 Web 应用。最坏的情况是，HTML 是恶意添加的，有人试图为了自己的邪恶目的破坏我们的应用。试图利用注入未编码内容的效果是一种常见的攻击形式，而 HTML 和 JavaScript 的巧妙组合可能会产生毁灭性的影响。解决方案是使用编码后的内容代码块，如列表 12-7 所示。

***列表 12-7***。在 `Default.aspx` Web Form 中使用编码后的内容代码块

```html
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>

<!DOCTYPE html>

<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
        I live in: <%: GetCity() %>
    </div>
    </form>
</body>
</html>
```

我们只更改了一个字符（将 `=` 替换为 `:` 字符），但效果是显著的。编码后的内容代码块会将任何危险字符替换为安全的替代字符，你可以在图 12-2 中看到结果。

浏览器将数据显示为字符串，而不是将其解释为 HTML。

![9781430242543_Fig12-02.jpg](img/9781430242543_Fig12-02.jpg)

图 12-2。编码内容的效果

![image](img/sq.jpg) **警告** 当你处理来自不可信或未知来源的数据时，应始终使用编码后的内容代码块。不要信任用户提供的任何内容，即使它只会显示给输入该数据值的用户。不可信的内容是危险的。

### 使用数据绑定代码块

*数据绑定代码块*与*强类型*（或*数据绑定*）控件一起使用，允许你引用控件正在处理的当前数据对象。我们将在第 3 部分中深入介绍数据绑定，但在列表 12-8 中，你可以看到我们如何更新 `Default.aspx.cs` 代码隐藏类，使其返回一个可由强类型控件使用的数据对象集合。

***列表 12-8***。在代码隐藏类中返回数据对象集合

```csharp
using System;

namespace WebForms {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
        }

        public string[] GetCities() {
            return new [] { "London", "New York", "Paris", " < input/>" };
        }
    }
}
```

![image](img/sq.jpg) **提示** 代码隐藏方法通常定义为 `protected`，但你需要为与强类型控件的数据绑定创建 `public` 方法。如果你忘记将方法设为 `public`，将会看到一条错误消息，提示未找到该方法或存在多个同名方法。

在列表 12-9 中，你可以看到我们如何使用 `GetCities` 方法向 `Repeater` 控件提供数据对象，并使用数据绑定代码块将每个对象的值插入到 HTML 响应中。

***列表 12-9***。使用数据绑定代码块显示数据对象

```html
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>

<!DOCTYPE html>

<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
        Here are some cities:
        <ul>
        <asp:Repeater ItemType = "System.String" SelectMethod = "GetCities" runat = "server">
            <ItemTemplate>
                <li > <%# Item % > </li>
            </ItemTemplate>
        </asp:Repeater>
        </ul>
    </div>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **提示** 数据绑定代码块只能用于支持数据绑定的控件。如果你尝试在其他情况下使用它们，将会收到错误。有关 Web Forms 对数据绑定的支持详情，请参阅第 3 部分。

使用数据绑定代码块时，我们可以通过特殊变量 `Item` 引用当前数据对象。在我们的例子中，我们只需要将值插入到 HTML 中，因此代码块只包含 `Item`，但我们可以在当前数据对象上调用方法或属性来执行格式化或执行 LINQ 查询等操作（例如，我们在 `SportsStore` 应用中就是这样做的）。

![image](img/sq.jpg) **提示** 请注意，当处理字符串时，我们必须为 `Repeater` 控件的 `ItemType` 属性使用显式的 `System.String` 类型，而不是使用 `string` 便捷关键字。这是数据绑定过程检查数据对象方式的一个产物。

如果你要绑定到来自不可信来源的数据，则应使用编码后的数据绑定代码块。



常规数据绑定代码块会原样传递指定的数据值，这意味着我们在清单 12-6 中定义的`< input />`字符串将被逐字传递，并由浏览器显示为 HTML 元素。编码数据绑定代码块的起始标签会在井号后附加一个冒号：`<%#:`，并执行我们之前描述的相同字符替换。在清单 12-10 中，你可以看到我们如何修改了`Default.aspx`文件中的代码块。

**清单 12-10.** 在`Default.aspx`文件中使用编码数据绑定代码块

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>
<!DOCTYPE html>
<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
        Here are some cities:
        <ul>
        <asp:Repeater ItemType = "System.String" SelectMethod = "GetCities" runat = "server">
            <ItemTemplate>
                <li > <%#: Item % > </li>
            </ItemTemplate>
        </asp:Repeater>
        </ul>
    </div>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **注意** 除非你绝对确信要显示的数据不包含任何可能被解释为 HTML 元素的字符，否则应始终考虑使用编码代码块。根据我们的经验，很少有数据可以完全信任；即使你的数据在应用程序部署时是安全的，你也可能会发现未来某个时候获取数据的方式发生了变化，从而引发潜在问题，并破坏你最初对代码块的选择。在 Web 应用程序开发这个领域，保持适度的多疑是一件好事。

### 使用属性代码块

属性代码块允许你获取先前定义的配置属性的值。为了演示其工作原理，我们在`Web.config`文件中添加了一些元素，如清单 12-11 所示。

**清单 12-11.** 向`Web.config`文件添加配置元素

```
<?xml version = "1.0"?>
<configuration>
    <system.web>
      <compilation debug = "true" targetFramework = "4.5" />
      <httpRuntime targetFramework = "4.5" />
    </system.web>

  <appSettings>
    <add key = "cityMessage" value = "Here are the names of some cities:"/>
  </appSettings>

</configuration>
```

`appSettings`元素包含应用程序配置信息的声明。我们使用`add`元素创建了一个新的配置属性。我们使用`key`属性将属性名称设置为`cityMessage`，并使用`value`属性设置要存储的值。

使用属性代码块来显示配置属性是一个笨拙的过程，如清单 12-12 所示，该清单展示了我们如何向`Default.aspx` Web 窗体添加一个属性代码块。

**清单 12-12.** 向`Default.aspx` Web 窗体添加属性代码块

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>
<!DOCTYPE html>
<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
        <asp:Literal Text = " < %$ AppSettings: cityMessage % > " runat = "server" />
        <ul>
        <asp:Repeater ItemType = "System.String" SelectMethod = "GetCities" runat = "server">
            <ItemTemplate>
                <li > <%#: Item % > </li>
            </ItemTemplate>
        </asp:Repeater>
        </ul>
    </div>
    </form>
</body>
</html>
```

我们必须使用一个`Literal`控件（我们在第 3 部分中描述），并将属性代码块应用于`Text`属性。

### 使用指令

最后一种代码块是指令，其起始标签为`< %@`，它提供 ASP.NET 框架处理 Web 窗体以及其他类型内容（如母版页和用户控件）所需的配置信息。

Visual Studio 在创建 Web 窗体文件时会添加一个指令。以下是示例应用程序中添加到`Default.aspx`文件的指令：

```
...
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs"
    Inherits = "WebForms.Default" %>
...
```

第一个单词指定了指令的类型。这是一个`Page`指令，这是在开发 ASP.NET 框架应用程序时最常遇到的类型，因为它配置单个 Web 窗体文件。指令中的每个属性都配置了 Web 窗体行为的一个方面。`Page`指令支持多种属性，但其中许多是随着时间的推移添加的，现已不常用。在表 12-2 中，我们描述了最常用的属性，你可以在`http://msdn.microsoft.com/en-us/library/ydy4x04a(v=vs.100).aspx`查看完整列表。表中描述的一些属性与我们其他章节涵盖的主题相关。

**表 12-2.** `Page`指令支持的常用属性

| 属性 | 描述 |
| --- | --- |
| `Async` | 当为`true`时，此属性告诉 ASP.NET 框架异步处理请求。我们在第 28 章中解释异步请求。默认值为`false`。 |
| `AutoEventWireUp` | 当为`true`时，ASP.NET 框架将自动调用代码隐藏类中的方法以响应页面事件。我们在第 13 章和第 16 章中解释事件。 |
| `CodeBehind` | 用于指定包含代码隐藏类的文件。 |
| `EnableEventValidation` | 当为`true`时，ASP.NET 框架将验证 POST 请求，以尝试防止处理恶意创建的请求。我们在第 16 章中解释事件，并在第 3 部分中解释验证。默认值为`true`，我们建议你不要禁用此功能。 |
| `EnableSessionState` | 确定 ASP.NET 框架是否支持 Web 窗体的会话状态。默认值为`true`，但此属性也可以设置为`false`（禁用会话状态）或`ReadOnly`，这意味着无法进行状态修改。会话状态可能对性能产生重大影响，如我们在第 18 章中所述。 |
| `EnableViewState` | 确定 ASP.NET 框架是否将使用视图状态来保留控件的状态。默认值为`true`，我们在第 18 章中解释视图状态，并在第 3 部分中深入探讨。 |
| `EnableViewStateMac` | 确定 ASP.NET 是否将使用消息认证码（MAC）来验证视图状态数据的完整性，我们在第 3 部分中解释。 |
| `ErrorPage` | 指定在处理 Web 窗体发生错误时应向用户显示的页面。我们在第 21 章中描述 ASP.NET 框架的错误处理功能。 |
| `Inherits` | 指定与 Web 窗体关联的代码隐藏类。此属性的值用于选择由`CodeBehind`属性指定的文件中定义的类。 |



| | `Language` | 指定代码片段中使用的 .NET 语言。本书中我们将始终使用 C#，但 ASP.NET Framework 支持任何 .NET 语言。 |
| `MasterPageFile` | 指定用作母版页的文件。我们将在本章后续部分以及第 3 部分中介绍母版页。 |
| `ValidateRequest` | 当设置为 `true` 时，ASP.NET Framework 会检查发布到应用程序的数据中是否包含潜在危险内容。默认值为 `true`，你不应禁用此功能。我们将在第 3 部分中解释验证过程。 |
| `ViewStateMode` | 用于启用或禁用视图状态功能，我们将在第 18 章中介绍。 |
| `ViewStateEncryptionMode` | 用于启用或禁用视图状态加密，我们将在第 18 章中介绍。 |

使用此表，你可以看到 Visual Studio 添加到 `Default.aspx` 文件中的 `Page` 指令指定了以下内容：

- 代码片段使用的语言是 C#
- 应使用 `Default.aspx.cs` 文件中的 `WebForms.Default` 类作为代码隐藏类
- 事件应自动连接（我们将在第 16 章中解释这最后一个选项）。

所有未显式使用的属性都会应用默认值，这意味着会话和视图状态均已启用，请求验证将会执行，以此类推。

我们将在其他章节中再次讨论这些属性，以解释它们所关联的功能，你可以在表 12-3 中查看其他指令的列表。这些指令在上下文中才最有意义，因此我们将在涉及相关主题时逐一介绍——尽管有些指令并非特别有用，我们建议你不要使用（因此，我们也不会进一步详细描述它们）。

表 12-3。指令类型

| 指令 | 描述 |
| --- | --- |
| `Application` | 配置全局应用程序类——参见第 13 章。 |
| `Assembly` | 注册一个程序集以供在 Web Form 中使用。我们建议你不要使用此指令。相反，请使用 NuGet 安装所需的包，这将在应用程序的 `Web.config` 文件中注册程序集。 |
| `Control` | 配置用户控件——参见第 3 部分。 |
| `Implements` | 声明 Web Form 实现了一个接口。我们建议你不要使用此指令，而是依赖代码隐藏类。 |
| `Import` | 导入一个命名空间，以便你可以在代码片段中无需限定即可引用其包含的类。我们很少使用此指令，因为我们倾向于保持代码片段简单，并将代码放入代码隐藏文件中。 |
| `Master` | 配置母版页——参见本章后面的“使用母版页”部分。 |
| `MasterPageFile` | 配置母版页——详情参见本章后面的“使用母版页”部分。 |
| `MasterType` | 用于声明自定义母版页的类型，以供 Web Form 代码隐藏类使用。参见本章后面的“使用母版页”部分。 |
| `OutputCache` | 配置 Web Form 或控件的输出缓存策略。详情参见第 20 章。 |
| `Page` | 配置 Web Form——参见表 2。 |
| `PreviousPageType` | 用于声明上一页的类型。详情参见第 3 部分。 |
| `Register` | 注册一个控件以供在 Web Form 中使用。详情参见第 3 部分。 |
| `WebHandler` | 用于配置通用请求处理程序。详情参见第 15 章。 |

### 理解可编程 HTML 元素

当 ASP.NET Framework 处理 Web Form 文件时，它会忽略所有常规 HTML 元素，并将其原封不动地传递给浏览器。如果我们想操作某个元素以创建动态效果，就需要将其转换为*可编程 HTML 元素*，方法是为其应用 `runat` 属性，并将 `value` 设置为 server。

![image](img/sq.jpg) **注意** `runat` 属性唯一有效的值是 `server`。ASP.NET Framework 会从发送给浏览器的 HTML 中移除 `runat` 属性，这意味着你无需担心不支持非标准 HTML 元素的浏览器（例如旧版本的 Internet Explorer）。

Web Form 文件在被用于处理请求之前，会被编译成 C# 类（我们将在本章后面介绍此过程）。在编译过程中，会为每个可编程 HTML 元素创建一个字段，以便你可以在代码隐藏类中操作它（或者在代码片段中操作——但正如我们所说，我们认为保持代码片段简单并专注于显示数据非常重要）。

在清单 12-13 中，我们向 `Default.aspx` Web Form 文件添加了一个可编程 HTML 元素。（Visual Studio 在创建新的 Web Form 时会使 `form` 元素变为可编程，但我们将在第 2 部分和第 3 部分中再处理表单问题）。

**清单 12-13**。向 Default.aspx 文件添加可编程 HTML 元素

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>

<!DOCTYPE html>

<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
       我住在：<span id = "mySpan" runat = "server" > </span>
    </div>
    </form>
</body>
</html>
```

我们定义了一个 `id` 为 `mySpan` 的 `span` 元素，并使用 `runat` 属性来表示我们想要一个可编程 HTML 元素。ASP.NET Framework 将创建一个与 `span` 元素对应的字段，你可以在清单 12-14 中看到我们如何使用它，该清单显示了一个更新后的 `Default.aspx.cs` 代码隐藏文件。

**清单 12-14**。在 Default.aspx.cs 代码隐藏类中使用可编程 HTML 元素

```
using System;

namespace WebForms {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            string[] cities = { "London", "New York", "Paris", " < input/>" };
            string myCity = cities[new Random().Next(cities.Length)];

            mySpan.InnerText = Server.HtmlEncode(myCity);
        }
    }
}
```

你在本书的第 1 部分中已经看到，当 ASP.NET Framework 使用 Web Form 处理请求时，会调用 `Page_Load` 方法。我们将在第 16 章中解释这实际上是如何工作的，但目前只需知道当请求 Web Form 时会调用该方法，并且我们可以用它来执行配置任务。

在此示例中，我们从字符串数组中选择一个值，并使用 ASP.NET Framework 创建的字段来配置我们的 `span` 元素。`System.Web.UI.HtmlControls` 命名空间包含一组用于表示不同类型可编程 HTML 元素的类，其中 `HtmlGenericControl` 类用于表示 `span` 元素。`HtmlGenericControl` 类定义了一个 `InnerText` 属性，我们可以用它来设置元素的内容。（我们将在第 3 部分中介绍 `System.Web.UI.HtmlControls` 命名空间中的类及其定义的方法。）

![image](img/sq.jpg) **注意** 请注意，我们在设置 `span` 元素的内容时调用了 `Server.HtmlEncode` 方法。



您将看到，我们使用的数组中的某个值是有效的 HTML 字符串，我们希望阻止它作为元素显示给用户。`Server.HtmlEncode`方法执行了我们在本章前面使用编码代码块时所依赖的字符替换。在使用可编程 HTML 元素时，您必须记住显式地对数据值进行编码。我们的代码效果是在 HTML 响应发送到服务器之前设置`span`元素的内容，从而生成以下 HTML：

```
... I live in: <span id = "mySpan" > London</span> ...
```

请注意，`runat`属性已被移除，我们最终得到了完全标准且正常的 HTML——没有任何迹象表明我们以编程方式设置了`span`元素的内容。可编程 HTML 元素是 ASP.NET 框架中的一个重要构建块，我们在本书中会一直使用它们。

### 理解控件

您将在 Web 表单中找到的最后一种内容是*控件*，它们是生成 HTML 片段的可重用功能块。控件有不同的类型：*用户控件*、*服务器控件*，以及对于 ASP.NET 框架新手来说可能最重要的、由微软开发并可在 Web 表单应用程序中无需额外安装和配置即可使用的一组*内置*控件。我们将在第 3 部分中详细讨论控件。

![image](img/sq.jpg) **提示** 还有大量可用的第三方控件可供选择。有些是开源的，可以免费使用，有些则需要商业许可。只需搜索“asp.net third-party controls”，您就会看到可用的选项。

我们不打算在本章中深入探讨控件的细节。您已经在`SportsStore`应用程序和本章前面的内容中看到了一些使用控件的示例。在清单 12-10 中，我们使用了`Repeater`控件为一组数据对象生成相同的 HTML 元素集；在清单 12-12 中，我们使用了`Literal`控件来显示来自`Web.config`文件的配置值。控件是 Web 表单的一个重要特性，我们将在第 3 部分中深入探讨这个主题。

### 理解代码隐藏类

代码隐藏类是 Web 表单文件的对应部分，其主要目的是便于定义支持动态内容生成的复杂逻辑。代码隐藏类也是使用一系列 ASP.NET 框架特性的手段，我们将在本书的其余部分中反复提及。在本节中，我们将探讨代码隐藏类的定义方式以及它们如何与 Web 表单协同工作。作为提醒，清单 12-15 显示了 Visual Studio 创建并在我们之前的示例中添加了内容的`Default.aspx.cs`代码隐藏文件。

***清单 12-15***。`Default.aspx.cs`代码隐藏文件

```
using System;

namespace WebForms {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            string[] cities = { "London", "New York", "Paris", " < input/>" };
            string myCity = cities[new Random().Next(cities.Length)];
            mySpan.InnerText = Server.HtmlEncode(myCity);
        }
    }
}
```

代码隐藏*文件*是`Default.apsx.cs`，它只是一个普通的 C# 文件，可以包含一个或多个类。惯例是根据其关联的 Web 表单来命名文件，这样我们可以轻松地判断哪些代码隐藏文件与哪个 Web 表单对应（这也是 Visual Studio 在解决方案资源管理器中对文件进行分组的方式）。

Web 表单和代码隐藏文件之间的关联是通过`Page`指令中的`CodeBehind`属性建立的（我们在本章前面已经描述过）。

由于代码隐藏文件可以包含多个类，我们使用`Page`指令中的`Inherits`属性来告诉 ASP.NET 框架哪个类与给定的 Web 表单相关联——这就是代码隐藏*类*，它必须派生自`System.Web.UI.Page`类。

我们的代码隐藏类名为`Default`（惯例是以 Web 表单的名称命名类），它位于`WebForms`命名空间中。您可以看到这与 Visual Studio 添加到`Default.aspx` Web 表单中的`Page`指令的属性值是如何对应的：

```
... <%@ Page Language = "C#" AutoEventWireup = "true"CodeBehind = "Default.aspx.cs"
    Inherits = "WebForms.Default"%> ...
```

代码隐藏类中的方法通常标记为`protected`，这确保它们只能在代码隐藏类或其派生类中访问——这与 ASP.NET 框架处理 Web 表单的方式相吻合，我们将在下一节中解释这一点。此惯例的一个例外是，用于向强类型控件（通过`Repeater`和`ListView`等控件的`SelectMethod`属性）提供数据对象的方法必须是公共的。

![image](img/sq.jpg) **提示** `Page_Load`方法支持 Web 表单生命周期的一部分，我们在第 16 章中对此进行了描述。Visual Studio 将`Page_Load`方法添加到新的代码隐藏类中，因为它几乎在每个应用程序中都会用到，但代码隐藏类并非必须定义此方法，即使没有它也能正常工作。

### 避免代码隐藏类中的重复

当您需要在多个代码隐藏类中使用相同的功能时，有两种选择。第一种方法是创建在整个应用程序中都可访问的共享类——这就是我们在`SportStore`示例中对`Repository`所做的，它提供了对整个应用程序中数据库内容的访问。这是我们偏好的方法，适用于那些并非专门用于从 Web 表单生成 HTML 内容的功能。

另一种方法是创建一个公共基类，然后让您的代码隐藏类从该基类派生。为了演示其工作原理，我们向示例应用程序添加了一个名为`CommonPageBase.cs`的新 C# 类文件，并用它来定义`CommonPageBase`类，如清单 12-16 所示。

***清单 12-16***。`CommonPageBase`类

```
using System;
using System.Web.UI;

namespace WebForms {
    public class CommonPageBase : Page {
        protected string GetDayOfWeek() {
            return DateTime.Now.DayOfWeek.ToString();
        }
    }
}
```

我们创建的类派生自`System.Web.UI.Page`类，并定义了一个名为`GetDayOfWeek`的受保护方法，该方法包含一些我们希望在多个代码隐藏类之间共享的简单功能。在清单 12-17 中，您可以看到我们如何更改了`WebForm.Default`代码隐藏类的基类，以便能够访问共享功能。

***清单 12-17***。更改代码隐藏类的基类以访问共享功能

```
using System;

namespace WebForms {
    public partial class Default :CommonPageBase{
        protected void Page_Load(object sender, EventArgs e) {
            string[] cities = { "London", "New York", "Paris", " < input/>" };
            string myCity = cities[new Random().Next(cities.Length)];
            mySpan.InnerText = Server.HtmlEncode(myCity);
        }
    }
}
```

在清单 12-18 中，我们向`Default.aspx` Web 表单添加了一个代码块，以调用`GetDayOfWeek`方法。



***列表 12-18***. 调用与 Web 窗体关联的后置代码类基类中的方法

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" 
    Inherits = "WebForms.Default" %>
<!DOCTYPE html>
<html xmlns = " http://www.w3.org/1999/xhtml ">
<head id = "Head1" runat = "server">
    <title> </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
       I live in: <span id = "mySpan" runat = "server"> </span>
    </div>
     <div> Today is: <%: GetDayOfWeek() %> </div>
    </form>
</body>
</html>
```

我们要强调的一点是，后置代码类可能有一些特殊要求，但它们仍然是 C# 类，并且具有你所期望的所有行为，包括标准的继承特性。你不必因为使用 ASP.NET Framework 而妥协应用程序的面向对象设计。

![image](img/sq.jpg) **注意** 不要试图从一个后置代码类派生出另一个后置代码类。在某些时候，你可能需要更改第一个后置代码类的操作方式，这意味着当你使用公共基类时，对派生类进行修改将更加复杂。始终在单独的基类中定义通用功能。

### 理解 Web 窗体的工作原理

至此，你已经知道如何向 Web 窗体添加动态内容，但如果你还了解 ASP.NET Framework 如何处理 Web 窗体以生成 HTML 响应，那么后续的许多细节将更容易理解。为了演示这一点，我们需要稍微简化一下 Web 窗体和后置代码文件。在列表 12-19 中，你可以看到我们将在本节中使用的 `Default.aspx` 文件。

***列表 12-19***. 简化的 `Default.aspx` 文件

```
<%@ Page Language = "C#" AutoEventWireup = "true" CodeBehind = "Default.aspx.cs" Inherits = "WebForms.Default" %>
<!DOCTYPE html>
<html xmlns = " http://www.w3.org/1999/xhtml ">
<head id = "Head1" runat = "server">
    <title> </title>
</head>
<body>
    <form id = "form1" runat = "server">
    <div>
        I live in: <%: GetCity() %>
    </div>
    </form>
</body>
</html>
```

你可能认出这是我们用来描述代码块的示例之一——我们使用了一个编码内容代码块，将从 `GetCity` 后置代码方法获取的值添加到发送给浏览器的 HTML 中。在列表 12-20 中，你可以看到 `Default.aspx.cs` 后置代码文件及其定义的 `GetCity` 方法。为了简化，我们将后置代码类的基类改回了 `Page`。

***列表 12-20***. `Default.aspx.cs` 后置代码文件

```
using System;

namespace WebForms {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
        }

        protected string GetCity() {
            string[] cities = { "London", "New York", "Paris" };
            return cities[new Random().Next(cities.Length)];
        }
    }
}
```

ASP.NET Framework 支持*动态编译*，它会在首次请求 Web 窗体文件时，根据该文件创建并编译一个 C# 类——随后对该文件的请求将重用此类，直到 Web 窗体文件发生更改（此时会创建并编译一个新类）。解析 HTML 元素是一个相对较慢的过程，使用 C# 类可以提高性能，并使代码块等功能的实现更加容易。

![image](img/sq.jpg) **提示** 动态编译过程是导致应用程序首次启动时，在浏览器中请求 Web 窗体与看到响应之间可能存在短暂延迟的原因。

对同一窗体的第二次及后续请求会快得多，因为编译后的类会被重用。

### 处理可编程 HTML 元素

编译过程的第一部分是生成一个类，该类包含表示 Web 窗体中可编程 HTML 元素的字段。这是自动完成的，但如果你打开设计器文件，就可以看到生成的类。在我们的示例中，该文件是 `Default.aspx.designer.cs`，如列表 12-21 所示。

***列表 12-21***. `Default.aspx.designer.cs` 文件的内容

```
namespace WebForms {

    public partial class Default {

        protected System.Web.UI.HtmlControls.HtmlHead Head1;

        protected System.Web.UI.HtmlControls.HtmlForm form1;
    }
}
```

我们删除了一些注释并稍微整理了该类，使其更易于阅读。如果你将类中的字段与列表 12-19 中的 `Default.aspx` Web 窗体进行比较，可以看到每个可编程 HTML 元素都使用 `System.Web.UI.HtmlControls` 命名空间中的一个类来表示，该类使用相应 HTML 元素的 `id` 属性值命名。（我们将在第 3 部分中描述 `System.Web.UI.HtmlControls` 命名空间中的类。）

![image](img/sq.jpg) **提示** 设计器文件在实际编译过程中并不使用——一个新的类是由一个特殊的 ASP.NET 编译器生成的，该编译器集成在托管 Web 窗体应用程序的应用程序服务器中。Visual Studio 需要相同的信息来使可视化设计工具工作，因此必须生成设计器文件，这对我们来说只是方便而已。

请注意，生成的类是 `partial` 的，这意味着该类的完整定义包含在多个 `class` 定义中。该类的名称是 `WebForms.Default`，与我们的后置代码类名称相同，如列表 12-21 所示。将两个类都声明为 partial，允许编译器生成一个简单的编译类，该类结合了后置代码类和可编程 HTML 元素字段的内容。其效果等同于下面这样的单个类定义：

```
using System;

namespace WebForms {
    public class Default : System.Web.UI.Page {

        protected System.Web.UI.HtmlControls.HtmlHead Head1;
        protected System.Web.UI.HtmlControls.HtmlForm form1;

        protected void Page_Load(object sender, EventArgs e) {
        }

        protected string GetCity() {
            string[] cities = { "London", "New York", "Paris" };
            return cities[new Random().Next(cities.Length)];
        }
    }
}
```

我们说*等同于*是因为这个类定义从未被创建——编译器能够处理多个 `partial` 定义，而无需生成中间代码文件——但我们想向你展示其效果，因为这有助于你更容易理解后续步骤。

### 编译 Web 窗体

下一步是根据 `ASPX` Web 窗体文件生成一个 C# 类。你可以通过查看 Windows 7 和 Windows 8 上的 `c:\Users\<你的登录名>\AppData\Local\Temp\Temporary ASP.NET Files` 目录，来了解 ASP.NET Framework 创建的类。要找到为特定 Web 窗体生成的代码文件，需要稍微探索一下。通常会有许多名称晦涩的文件夹，并且 `.cs` 文件的名称与其包含的类的名称并不对应。例如，我们在 `root\5f7f2d04\9e5c6b2e` 文件夹中一个名为 `App_Web_nwbfdcye.0.cs` 的文件里，找到了列表 12-19 中 Web 窗体的生成类。

这些类很难阅读，因为它们包含大量对 ASP 有用的无关信息。



```asp
namespace ASP {
    public class default_aspx : WebForms.Default,
        System.Web.SessionState.IRequiresSessionState, System.Web.IHttpHandler {

        private void BuildControlTree(default_aspx @__ctrl) {

            new System.Web.UI.LiteralControl("\r\n\r\n < !DOCTYPE html > \r\n\r\n < html xmlns = \" http://www.w3.org/1999/xhtml\">\r\n ");
            Head1 = new System.Web.UI.HtmlControls.HtmlHead("head");
            new System.Web.UI.LiteralControl("\r\n < body > \r\n    ");
            form1 = new System.Web.UI.HtmlControls.HtmlForm();

            Write("\r\n    <div > \r\n        I live in: ");
            Write(System.Web.HttpUtility.HtmlEncode( GetCity() ));
            Write("\r\n    </div > \r\n    ");

            new System.Web.UI.LiteralControl("\r\n</body > \r\n</html > \r\n");
        }
    }
}
```

请记住，这并不是一个真实的类——我们只是对其进行了精简，以便你能看到 Web Form 是如何被翻译成 C#，并进而用于生成 HTML 的。

首先，注意类的定义方式：

```csharp
... public class default_aspx : WebForms.Default,
    System.Web.SessionState.IRequiresSessionState, System.Web.IHttpHandler { ...
```

生成的类名为 `default_aspx`，以匹配 Web Form 文件名。基类是 `WebForms.Default`，即代码隐藏类。这就是为什么指定代码隐藏类的 `Page` 指令属性被称为 `Inherits`：Web Form 类派生自代码隐藏类。一旦你理解了 Web Form 和代码隐藏类之间的关系，Web Forms 的工作方式就会变得更加清晰——尤其是 `protected` 关键字的使用，它限制了对定义该成员或其派生类的访问。在代码隐藏类中使用 `protected` 可以确保你的字段、属性或方法对 Web Form 可访问，但对应用程序的其他部分不可访问。

![image](img/sq.jpg) **提示** 我们在第 18 章（针对 `IRequiresSessionState` 接口）和第 15 章（针对 `IHttpHandler` 接口）中描述了生成的类所实现的接口。

基于此，我们来看 HTML 元素是如何被处理的。可编程的 HTML 元素通过为代码隐藏类中定义的属性实例化对象来处理。标准的 HTML 元素则作为字符串值处理，多个元素由 `LiteralControl` 表示，它只是将内容原封不动地添加到响应中。

![image](img/sq.jpg) **注意** 在这个例子中，我们做了大多数 Web Forms 开发者都会做的事情：创建一个新的 Web Form 文件，然后添加我们需要的功能。由于 Visual Studio 默认会创建一个包含几个可编程 HTML 元素的 Web Form，这意味着即使我们在代码中从未引用过某些 HTML 元素，也会为它们定义字段并创建对象。如果我们从代码中未使用的元素上移除 `runat` 属性，就可以减少 ASP.NET Framework 在从 Web Form 渲染 HTML 时必须执行的工作量。

你还可以看到我们的代码块是如何被处理的：

```csharp
... Write(System.Web.HttpUtility.HtmlEncode( GetCity() )); ...
```

代码块完美地融入了编译模型，因为它们本质上是 C# 语句的包装器。我们使用了一个编码内容代码块的例子，你可以看到来自 `GetCity` 代码隐藏类的响应是如何传递给名为 `HtmlEncode` 的方法的，该方法执行字符替换，以安全地显示不可信数据——这相当于我们在清单 12-21 的可编程元素示例中调用 `Server.HtmlEncode` 方法。（`GetCity` 方法之所以能这样调用，是因为它是 `protected` 的，意味着它被 Web Form 类从代码隐藏类继承而来）。

编译过程的结果是一个类，ASP.NET Framework 可以使用它来处理请求，而无需每次都解析 HTML 文件。以下是为此示例生成的 HTML：

```html
<!DOCTYPE html>
<html xmlns = " http://www.w3.org/1999/xhtml ">
<head id = "Head1" ><title>  </title ></head>
<body>
    <form method = "post" action = "Default.aspx" id = "form1">
    <div class = "aspNetHidden">
    <input type = "hidden" name = "__VIEWSTATE" id = "__VIEWSTATE"
        value = "c4ra8qUeDxXA + hdmRwg5DvDBU6YZjRwafno + GOTpDjOmIKTCD1IVKal
            1YVXyY + GeZNEt4kW + Tm76/3BVYrdDnv + xekW8tIAZoeIMOu1F6Gs = " />
    </div>
    <div>
        I live in: New York
    </div>
    </form>
</body>
</html>
```

结果是完全标准的 HTML，包含了我们通过代码块指定的数据值。HTML 还包含了视图状态数据，这是 ASP.NET Framework 特有的，我们将在第 18 章中描述。

#### 使用母版页

母版页提供了一种很好的模板方法，用于创建外观和感觉在应用程序中保持一致性的 Web Forms。母版页可以相当复杂——正如你将了解到的，它们有自己的代码隐藏和基类，可用于操作请求和响应，并可以为单个 Web Forms 提供功能。在本节中，我们将向你展示母版页的工作原理，并说明应如何使用它们。

#### 何时使用母版页

与许多 ASP.NET Framework 功能一样，母版页可以通过多种不同的方式使用——而某些方法可能会导致我们一直警告你的那种测试和维护问题。使用母版页为两个或更多 Web Forms 创建通用外观，并且仅使用母版页代码隐藏类来支持这一目标。不要使用母版页来定义通用的应用程序或业务逻辑——相反，创建一个通用的 Web Form 代码隐藏基类（如本章前面所示），或者创建一个单独的类，你可以从 Web Form 代码隐藏类中实例化它，就像我们在第 6 章中为 `SportsStore` 应用程序的 `Repository` 类所做的那样。为什么这很重要？因为你经常需要更改一个 Web Form，使其依赖于不同的母版页——当这种情况发生时，你将需要复制或移动它所依赖的母版页功能，这是一项繁琐且容易出错的任务。

首先，我们在示例项目中添加了一个名为 `Basic.Master` 的母版页。你可以在清单 12-23 中看到由 Visual Studio 创建的此文件的内容。

**清单 12-23**。`Basic.Master` 母版页的内容

```asp
<%@ Master Language = "C#" AutoEventWireup = "true" CodeBehind = "Basic.master.cs"
    Inherits = "WebForms.Basic" %>

<!DOCTYPE html>
<html xmlns = " http://www.w3.
```



```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <asp:ContentPlaceHolder ID="head" runat="server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:ContentPlaceHolder ID="ContentPlaceHolder1" runat="server">
        </asp:ContentPlaceHolder>
    </div>
    </form>
</body>
</html>
```

在接下来的章节中，我们将解释母版页的工作原理，以及如何在 Web Forms 项目中配置和使用它们。

### 配置母版页

母版页通过 `Master` 指令进行配置，该指令支持 `Page` 指令所支持属性的一个子集。在表 12-4 中，我们描述了有用的 `Master` 指令属性。（还有一些额外的属性可用，但它们支持较旧风格的 Web 应用程序开发，不应再使用。）

表 12-4. Master 指令支持的常用属性

| 属性 | 描述 |
| --- | --- |
| `AutoEventWireUp` | 当为 `true` 时，ASP.NET 框架将自动调用代码隐藏类中的方法来响应生命周期事件。我们将在第 16 章中解释事件系统。 |
| `CodeBehind` | 用于指定包含母版页代码隐藏类的文件。 |
| `EnableViewState` | 确定 ASP.NET 框架是否将使用视图状态来保留母版页中控件的状态。默认值为 `true`，我们将在第 18 章中解释视图状态。 |
| `Inherits` | 指定与母版页关联的代码隐藏类。此属性的值用于选择在 `CodeBehind` 属性指定的文件中定义的类。 |
| `Language` | 指定代码块中使用的 .NET 语言。本书中我们将始终使用 C#，但 ASP.NET 框架支持任何 .NET 语言。 |
| `MasterPageFile` | 用于嵌套母版页，如下所述。 |

这些属性的工作方式与其对应的 `Page` 指令属性完全相同。唯一的例外是 `MasterPageFile` 属性，我们将在下面演示。

### 理解母版页占位符

母版页包含您希望出现在 Web Forms 中的所有共享元素。您希望由页面生成的部分页面内容由 `ContentPlaceHolder` 控件表示。

当 Visual Studio 创建新的母版文件时，它会生成两个 `ContentPlaceHolder` 控件——一个用于将内容插入到 head 部分，另一个用于填充 body 中的 form 元素。这是一种非常标准的方法，但您不必遵循它，在清单 12-24 中，您可以看到我们如何编辑 `Basic.Master` 文件以定制我们想要显示的内容。

![image](img/sq.jpg) **提示** 您可以拥有多个母版页，这允许您将不同的母版页应用于应用程序的不同部分——我们在 `SportsStore` 应用程序中就是这样做的，其中我们为面向用户的 Web Forms 使用了一个母版页，为管理用途的 Web Forms 使用了另一个母版页。

**清单 12-24.** 编辑 `Basic.Master` 页面的内容

```
<%@ Master Language = "C#" AutoEventWireup = "true"
    CodeBehind = "Basic.master.cs" Inherits = "WebForms.Basic" %>

<!DOCTYPE html>

<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
</head>
<body>
    这是一个 < asp:ContentPlaceHolder ID = "ListType" runat = "server"/> 列表:
    <ul>
        <asp:ContentPlaceHolder ID = "ListEntries" runat = "server" />
    </ul>
</body>
</html>
```

我们移除了默认的 `ContentPlaceHolder` 控件和 `form` 元素，并添加了两个新控件。

您可以使用 `ContentPlaceHolders` 来表示您需要的任意少量或大量内容，为了演示这一点，我们将使用 `ID` 为 `ListType` 的 `ContentListType` 来显示一个单词，并使用 `ID` 为 `ListEntries` 的控件来显示一组 `li` 元素。（通常您会为较大的内容区域使用 `ContentPlaceHolder` 控件，但这只是惯例，我们想向您展示母版页可以有多么灵活。）

### 应用母版页

我们在 Web Form 文件中使用 `MasterPageFile` 属性来应用母版页。使用母版页的最简单方法是使用 `Web Form using Master Page` 模板项创建一个新的 Web Form——Visual Studio 允许您选择要使用的母版页，并生成一个仅包含填充 `ContentPlaceHolder` 控件所需内容的 Web Form。在清单 12-25 中，您可以看到我们创建的一个名为 `Colors.aspx` 的 Web Form 的内容。

**清单 12-25.** `Colors.aspx` Web Form 的内容

```
<%@ Page Title = "" Language = "C#" MasterPageFile = "∼/Basic.Master"
    AutoEventWireup = "true" CodeBehind = "Colors.aspx.cs" Inherits = "WebForms.Colors" %>

<asp:Content ID = "Content1" ContentPlaceHolderID = "ListType" runat = "server">
</asp:Content>

<asp:Content ID = "Content2" ContentPlaceHolderID = "ListEntries" runat = "server">
</asp:Content>
```

该 Web Form 包含一个指定母版页的 `Page` 指令和一对 `Content` 控件。`Content` 控件是母版页中 `ContentPlaceHolder` 控件的对应物，您放入 `Content` 控件中的 HTML 元素和代码块将在处理 Web Form 时用于替换 `ContentPlaceHolder`。`ContentPlaceHolderID` 属性告诉您每个 `Content` 控件对应哪个 `ContentPlaceHolder` 控件。

对于此示例，我们在 `Colors.aspx.cs` 代码隐藏文件中定义了一个简单的方法，您可以在清单 12-26 中看到。

**清单 12-26.** 在 `Colors.aspx.cs` 代码隐藏文件中定义一个方法

```
using System.Collections.Generic;

namespace WebForms {
    public partial class Colors : System.Web.UI.Page {

        public string[] GetColors() {
            return new string[] {"Red", "Blue", "Green", "Orange"};
        }
    }
}
```

`GetColors` 方法返回一个字符串数组，其中包含我们想要在列表中显示的项目。在清单 12-27 中，您可以看到我们如何使用此方法来完成 `Colors.aspx` Web Form，以便填充 `Content` 控件。

**清单 12-27.** 完成 `Colors.aspx` Web Form

```
<%@ Page Title = "" Language = "C#" MasterPageFile = "∼/Basic.Master"
    AutoEventWireup = "true" CodeBehind = "Colors.aspx.cs" Inherits = "WebForms.Colors" %>

<asp:Content ID = "Content1" ContentPlaceHolderID = "ListType" runat = "server">
    我喜欢的颜色
</asp:Content>

<asp:Content ID = "Content2" ContentPlaceHolderID = "ListEntries" runat = "server">
    <asp:Repeater SelectMethod = "GetColors" ItemType = "System.String" runat = "server">
        <ItemTemplate>
            <li > <%#: Item % > </li>
        </ItemTemplate>
    </asp:Repeater>
</asp:Content>
```

我们用简单的字符串填充了第一个 `Content` 控件，并使用强类型的 `Repeater` 控件在第二个 `Content` 控件中生成了 `li` 项。当处理 `Colors.aspx` Web Form 时，ASP.NET 框架将生成取自母版页并与来自 Web Form 的内容片段混合的 HTML。您可以在图 12-3 中看到请求 `Colors.aspx` 文件的结果。

![9781430242543_Fig12-03.jpg](img/9781430242543_Fig12-03.jpg)

图 12-3.



#### 使用母版页

##### 利用母版页的代码隐藏类

我们通常不会像本示例这样拆分内容，让 `ul` 元素位于母版页中，而 `li` 项位于 Web 窗体中。这种拆分方式会造成紧密耦合，意味着如果我们想改变数据的显示方式，就必须在多个地方进行修改——这是我们希望避免的。例如，如果我们想以表格形式显示数据，就需要在母版页中添加一个 `table` 元素，然后替换 `Colors.aspx` Web 窗体中的 `Repeater` 控件，使其生成 `tr` 和 `td` 元素（并且我们必须在所有使用同一母版页的其他 Web 窗体中进行相同的修改）。

我们通常通过创建自定义控件来避免这个问题，这在 `SportsStore` 应用程序（用于显示产品分类）中已有演示，并在第 3 部分中进行了详细描述。但另一种方法，也是我们这样设置示例的原因，是在母版页的代码隐藏文件中提供格式化功能。在清单 12-28 中，你可以看到 `Basic.Master.cs` 代码隐藏文件，这是 Visual Studio 在我们向项目添加母版页时创建的。

***清单 12-28***。`Basic.Master.cs` 母版页代码隐藏文件

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace WebForms {
    public partial class Basic : System.Web.UI.MasterPage {

        protected void Page_Load(object sender, EventArgs e) {

        }
        public string DisplayList(string[] dataItems) {
            StringBuilder sb = new StringBuilder();
            foreach (string item in dataItems) {
                sb.AppendFormat(" < li > {0}</li > ", item);
            }
            return sb.ToString();
        }
    }
}
```

你会注意到，母版页的代码隐藏类与 Web 窗体的代码隐藏类类似。基类不同——是 `MasterPage` 而不是 `Page`，但两者包含的功能基本相同，因为在这两种代码隐藏类中，你可以执行几乎相同的操作。（本章不打算深入探讨这两个基类的功能）。

我们定义了一个名为 `DisplayList` 的 `public` 方法，它接收一个字符串数组，并生成一组 HTML 元素，以我们所需的格式显示它们。（我们通常使用控件来处理这类事情的原因是，在代码隐藏类中创建 HTML 元素是一种字符串操作练习，不如声明式 HTML 易于阅读。）

然后，我们可以在 Web 窗体中使用此方法，这样所有数据的格式化工作都集中在母版页中。在清单 12-29 中，你可以看到我们对 `Colors.aspx` 文件所做的更改。

***清单 12-29***。在 Web 窗体中使用母版页代码隐藏页中的方法

```
<%@ Page Title = "" Language = "C#" MasterPageFile = "∼/Basic.Master"
    AutoEventWireup = "true" CodeBehind = "Colors.aspx.cs" Inherits = "WebForms.Colors" %>

<%@ MasterType TypeName = "WebForms.Basic" %>

<asp:Content ID = "Content1" ContentPlaceHolderID = "ListType" runat = "server">
    colors that I like
</asp:Content>

<asp:Content ID = "Content2" ContentPlaceHolderID = "ListEntries" runat = "server">
    <% = Master.DisplayList(GetColors()) %>
</asp:Content>
```

我们可以通过 `Master` 属性访问 Web 窗体中的母版页（该属性由 `Page` 类定义，`Page` 类是代码隐藏类的基类，因此在 Web 窗体编译时被继承）。默认情况下，`Master` 属性返回一个 `MasterPage` 对象，因此我们必须使用 `MasterType` 指令来指定我们要使用的派生类型：

```
...
```

`<%@ MasterType TypeName = "WebForms.Basic" %>`

```
...
```

我们指定的类型 `WebForms.Basic` 对应于清单 12-28 中的母版页代码隐藏类型。这使我们能够调用 `DisplayList` 方法，并完全移除 Web 窗体中的 `Repeater` 控件。这种方法处理问题略显笨拙，但它确实意味着我们可以轻松更改数据的显示方式，而无需修改使用该母版页的 Web 窗体。

![image](img/sq.jpg) **提示** 再次强调，在实际项目中我们不会这样做——我们只是想演示母版页和 Web 窗体如何协同工作。如果在实际工作中遇到此类数据显示问题，请参阅第 3 部分了解自定义控件的详细信息。

### 嵌套母版页

母版页的一个优秀特性是支持嵌套，这样你可以通过顶级母版页创建全局主题，然后为各个部分使用嵌套页面。为了演示其工作原理，我们向示例项目创建了一个名为 `Top.Master` 的新母版页。你可以在清单 12-30 中看到此文件的内容。

***清单 12-30***。`Top.Master` 文件的内容

```
<%@ Master Language = "C#" AutoEventWireup = "true"
    CodeBehind = "Top.master.cs" Inherits = "WebForms.Top" %>
<!DOCTYPE html>
<html xmlns = " http://www.w3.org/1999/xhtml ">
<head runat = "server">
    <title > </title>
    <style type = "text/css">
        body { font-family: sans-serif; }
        h1.title { text-align: center; background-color: black; color: white;}
    </style>
    <asp:ContentPlaceHolder ID = "head" runat = "server">
    </asp:ContentPlaceHolder>
</head>
<body>
    <h1 class = "title" > MyApplication</h1>
    <asp:ContentPlaceHolder ID = "sectionHeader" runat = "server" />
    <div > <asp:ContentPlaceHolder ID = "mainContent" runat = "server" /></div>
</body>
</html>
```

这是一个标准的母版页。我们定义了三个 `ContentPlaceHolder` 控件。第一个允许我们将 CSS 样式等内容插入到 HTML 响应的 `head` 部分，另外两个分别用于插入节标题和页面主要内容。

下一步是使用 `嵌套母版页` 模板向项目添加一个名为 `Admin.Master` 的新项。使用此模板时，Visual Studio 会要求你选择一个母版页，我们选择了 `Top.Master` 页面。Visual Studio 会创建一个新的母版页，你可以在清单 12-31 中看到它。

***清单 12-31***。`Admin.Master` 页面的内容

```
<%@ Master Language = "C#" MasterPageFile = "∼/Top.Master" AutoEventWireup = "true"
    CodeBehind = "Admin.master.cs" Inherits = "WebForms.Admin" %>

<asp:Content ID = "Content1" ContentPlaceHolderID = "head" runat = "server">
</asp:Content>

<asp:Content ID = "Content2" ContentPlaceHolderID = "sectionHeader" runat = "server">
</asp:Content>

<asp:Content ID = "Content3" ContentPlaceHolderID = "mainContent" runat = "server">
</asp:Content>
```

Visual Studio 创建了一个母版页，其中包含与 `Top.Master` 中的 `ContentPlaceHolder` 控件相对应的 `Content` 控件。我们将使用 `Admin.Master` 作为应用程序管理部分的母版页，因此我们向控件中添加了内容，如清单 12-32 所示。

***清单 12-32***。向 `Admin.master` 文件添加内容

```
<%@ Master Language = "C#" MasterPageFile = "∼/Top.Master"
    AutoEventWireup = "true" CodeBehind = "Admin.master.cs" Inherits = "WebForms.Admin" %>

<asp:Content ID = "Content1" ContentPlaceHolderID = "head" runat = "server">
    <style type = "text/css">
        h2.
```



```css
sectionTitle {
    text-align: center;
    border: medium solid black;
}
</style>
<asp:ContentPlaceHolder ID = "pageHead" runat = "server" />
</asp:Content>

<asp:Content ID = "Content2" ContentPlaceHolderID = "sectionHeader" runat = "server">
    <h2 class = "sectionTitle" > 管理</h2>
</asp:Content>

<asp:Content ID = "Content3" ContentPlaceHolderID = "mainContent" runat = "server">
    <asp:ContentPlaceHolder ID = "pageContent" runat = "server" />
</asp:Content>
```

对于管理页面中我们希望保持一致的部分，只需向 `Content` 控件添加内容即可——可以看到，我们在 `sectionHeader` 部分已经这样做了，这里我们只想显示一个包含 `Administration` 一词的 `h2` 元素。

如果我们希望将内容生成委托给 Web 窗体，则需要在 `Content` 控件内部放置一个 `ContentPlaceHolder` 控件——可以看到，我们在 `mainContent` 部分已经这样做了，这里我们定义了一个名为 `pageContent` 的新 `ContentPlaceHolder`。

当然，我们也可以将在嵌套母版页中定义的内容与从 Web 窗体获取的内容混合使用。在 `head` 部分可以看到这一点，我们为本地内容定义了一些 CSS，并定义了一个 `ContentPlaceHolder` 控件，以便 Web 窗体也能执行相同的操作。

![image](img/sq.jpg) **提示** `ContentPlaceHolder` 控件不会被 Web 窗体继承。这意味着，如果你没有在 `ContentPlaceHolder` 内部嵌套 `Content` 控件，那么 Web 窗体将无法将内容插入到 HTML 响应的该部分。

我们使用 `使用母版页的 Web 窗体` 模板添加了一个名为 `Users.apsx` 的新 Web 窗体。该 Web 窗体代表应用程序管理部分的一个页面，当 Visual Studio 要求我们选择母版页时，我们选择了 `Admin.Master`。你可以在列表 12-33 中查看此 Web 窗体的内容。

***列表 12-33***。Users.aspx Web 窗体文件的内容

```
<%@ Page Title = "" Language = "C#" MasterPageFile = "∼/Admin.master"
    AutoEventWireup = "true" CodeBehind = "Users.aspx.cs" Inherits = "WebForms.Users" %>

<asp:Content ID = "Content1" ContentPlaceHolderID = "pageHead" runat = "server">
    <style type = "text/css">
        span {
            display: block;
            border: thin double black;
            padding: 10px;
        }
    </style>
</asp:Content>

<asp:Content ID = "Content2" ContentPlaceHolderID = "pageContent" runat = "server">
    <span > 这是 Users.aspx 页面内容</span>
</asp:Content>
```

可以看到，Visual Studio 创建了与 `Admin.Master` 文件中的 `ContentPlaceHolder` 控件相对应的 `Content` 控件，我们使用这些控件定义了一些额外的 CSS 样式和页面内容。

你可以通过在解决方案资源管理器中右键单击 `Users.aspx`，然后从弹出菜单中选择 `在浏览器中查看` 来测试嵌套母版页的效果。Web 窗体将使用嵌套母版页进行编译，你将看到如图 12-4 所示的组合内容。

![9781430242543_Fig12-04.jpg](img/9781430242543_Fig12-04.jpg)

图 12-4。使用嵌套母版页

我们的内容非常简单，但你可以看到我们创建的效果。我们创建的任何使用 `Admin.Master` 文件的 Web 窗体都将包含 `MyApplication` 和 `Administration`。我们可以为应用程序的其他部分创建额外的嵌套母版页，从而提供替代内容来替换 `Administration`。如果没有嵌套母版页，我们就必须在应用程序同一部分的每个 Web 窗体中重复这些内容。

### 总结

在本章中，我们向你介绍了 Web 窗体、它们可以包含的内容以及支持它们的文件。我们向你展示了如何使用代码片段和指令，以及如何创建可在代码隐藏类中操作的可编程 HTML 元素。我们解释了如何对内容值进行 HTML 编码，并展示了 ASP.NET 框架如何处理 Web 窗体以创建 C# 类，该类经过编译以提高 Web 应用程序性能。本章的主题之一是减少 Web 窗体应用程序中标记和代码重复的必要性。我们向你展示了如何通过为代码隐藏类创建公共基类以及使用母版页来实现这一点。在第 13 章中，我们将更深入地探讨 ASP.NET 框架的细节，并解释 ASP.NET 请求的生命周期，带你了解请求处理过程，以解释 ASP.NET 如何从接收 HTTP 请求到从 Web 窗体生成 HTML 响应。

# 第 13 章

![image](img/frontdot.jpg)

## 生命周期与上下文

本书这一部分的开头，我们用一章的篇幅介绍了 Web 窗体，为深入探讨 ASP.NET 框架如何处理请求奠定了基础。在本章中，我们将开始探索 ASP.NET 框架如何为 Web 应用程序及其接收的请求定义生命周期。*事件*是发送到应用程序某部分的消息，用于指示发生了重要的事情。ASP.NET 定义了大量事件来指示不同生命周期阶段的进展。我们解释了每个事件，并向你展示如何在关键时刻使用它们执行操作并控制应用程序的行为。我们还介绍了关键的 ASP.NET 框架*上下文对象*，它们提供了以有意义的方式响应生命周期事件所需的信息和功能。

从本章及后续章节开始，我们将真正深入探讨 ASP.NET 的细节，但我们建议你花时间仔细阅读内容。理解请求处理对于理解 ASP.NET 框架至关重要。

### 创建示例项目

对于本章，我们使用 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `Events` 的新 Visual Studio 项目。我们首先创建了一个名为 `EventCollection.cs` 的类文件，你可以在列表 13-1 中看到它。

***列表 13-1***。EventCollection.cs 文件的内容

```
using System.Collections.Generic;

namespace Events {
    public enum EventSource {
        Application,
        Page,
        MasterPage,
        Control
    }

    public class EventDescription {
        public EventSource Source {get; set;}
        public string Type {get; set;}
    }

    public class EventCollection {
        private static List<EventDescription> events = new List<EventDescription>();

        public static void Add(EventSource level, string type) {
            events.Add(new EventDescription { Source = level, Type = type });
            System.Diagnostics.Debug.WriteLine("Event: {0}, {1}", level, type);
        }

        public static IEnumerable<EventDescription> Events {
            get { return events; }
        }
    }
}
```

该文件包含 `EventCollection` 类和一些支持类型。ASP.NET 框架事件最重要的方面之一是它们发生的顺序；我们将使用 `EventCollection` 来记录我们收到的事件。`EventCollection` 的成员是 `static` 的——`Add` 方法让我们记录一个新事件，`Events` 属性则提供到目前为止收到的事件的枚举，其中每个事件由一个 `EventDescription` 对象表示。



`EventDescription`记录了事件的来源（使用`EventSource`枚举中的一个值）和事件的类型（我们将其存储为`string`）。事件存储在一个`List`集合中，但我们也使用`System.Diagnostics.Debug.WriteLine`方法来写入事件的详细信息，以便它们可以在 Visual Studio 的`Output`窗口中看到。我们添加了一个名为`Default.aspx`的 Web 表单，您可以在清单 13-2 中看到它。我们使用`Repeater`控件在表格中生成行，以显示通过名为`GetEvents`的代码隐藏方法接收到的事件详情，该方法返回来自`EventCollection.Events`属性的枚举。我们将从应用程序各处收集事件，并通过`Repeater`显示它们，`Repeater`将按照事件接收的顺序将事件填充到我们的`table`中。

***清单 13-2***。`Default.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Default.aspx.cs" Inherits="Events.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        th, td { border: thin solid black; text-align: left;
            padding: 3px; width: 120px;}
        table { border-collapse: collapse;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <h2>Events</h2>
            <table id="eventTable">
                <tr><th>Source</th><th>Type</th></tr>
                <asp:Repeater SelectMethod="GetEvents" 
                        ItemType="Events.EventDescription" runat="server">
                    <ItemTemplate>
                        <tr><td><%#: Item.Source %></td><td><%#: Item.Type %></td></tr>
                    </ItemTemplate>
                </asp:Repeater>
            </table>
        </div>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **注意**：在解决方案资源管理器中右键单击`Default.aspx`项，然后从弹出菜单中选择`Set As Start Page`。（如果不这样做，稍后会出现一些奇怪的结果。）

在清单 13-3 中，您可以看到`Default.aspx.cs`文件的内容，我们在其中实现了`Repeater`控件使用的`GetEvents`方法。

***清单 13-3***。`Default.aspx.cs`文件的内容

```
using System;
using System.Collections.Generic;

namespace Events {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<EventDescription> GetEvents() {
            return EventCollection.Events;
        }
    }
}
```

如果您启动示例应用程序，将看不到任何有用的显示——我们尚未开始记录接收到的事件，因此没有数据可显示。我们使用*全局应用程序类*来接收事件。一个应用程序中最多只能有一个全局应用程序类——它具有`ASAX`文件扩展名，并且必须位于项目的根文件夹中。

使用 Visual Studio 的`Global Application Class`项模板向项目添加一个新项。Visual Studio 会为新添加的项建议名称`Global.asax`，这是标准的命名约定。

### 理解全局应用程序类

`Global.asax`文件过去在 ASP.NET Framework 应用程序中扮演着更重要的角色，但如今所有重要的工作都在代码隐藏文件`Global.asax.cs`中完成。事实上，`Global.asax`的使用如此之少，以至于当您在解决方案资源管理器中双击它时，打开的是其代码隐藏文件。

为完整起见，您可以在清单 13-4 中看到`Global.asax`的内容。（要打开`ASAX`文件而不是代码隐藏文件，请在解决方案资源管理器中选择`Global.asax`，然后从弹出菜单中选择`View Markup`。）

***清单 13-4***。`Global.asax`文件的内容

```
<%@ Application Codebehind="Global.asax.cs" Inherits="Events.Global" Language="C#" %>
```

`Application`指令表示这是全局应用程序类，而`Codebehind`、`Inherits`和`Language`属性与`Page`指令中的含义相同，用于建立`ASAX`文件与其代码隐藏类之间的关系。在清单 13-5 中，您可以看到 Visual Studio 在`Global.asax.cs`文件中定义的`Global`代码隐藏类。

***清单 13-5***。Visual Studio 创建的`Global.asax.cs`文件的初始内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Security;
using System.Web.SessionState;

namespace Events {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
        }

        protected void Session_Start(object sender, EventArgs e) {
        }

        protected void Application_BeginRequest(object sender, EventArgs e) {
        }

        protected void Application_AuthenticateRequest(object sender, EventArgs e) {
        }

        protected void Application_Error(object sender, EventArgs e) {
        }

        protected void Session_End(object sender, EventArgs e) {
        }

        protected void Application_End(object sender, EventArgs e) {
        }
    }
}
```

虽然看起来很简单，但列表中显示的`Global`类有着复杂的生命周期，由其基类`System.Web.HttpApplication`的角色驱动。列表中的每个方法都由 ASP.NET Framework 调用，以指示 ASP.NET 应用程序生命周期中的一个重要事件。尽管这些方法看起来相似，但它们属于不同的类别，我们在表 13-1 中进行了描述。本章的目的是描述前两个类别，并向您展示它们如何与 ASP.NET Framework 应用程序的生命周期相关联。我们将在第 18 章中描述最后一个类别。

**表 13-1**。全局应用程序类定义的方法类别

| 方法 | 描述 |
| --- | --- |
| `Application_Start`<br>`Application_End` | 这些方法处理*应用程序生命周期*。 |
| `Application_BeginRequest`<br>`Application_AuthenticateRequest`<br>`Application_Error` | 这些方法处理*请求生命周期事件*。 |
| `Session_Start`<br>`Session_End` | 这些方法处理*模块事件*。 |

### 理解应用程序生命周期

当您的应用程序启动时，ASP.NET Framework 会创建一个在`Global.asax.cs`代码隐藏文件中定义的`Global`类的实例。该实例在应用程序的整个生命周期中保留，并且在应用程序生命周期的关键时刻会调用两个特殊方法。我们在表 13-2 中描述了这些方法。

**表 13-2**。全局应用程序类可以定义的特殊方法

| 名称 | 描述 |
| --- | --- |
| `Application_Start(src, args)` | 在应用程序启动时调用 |
| `Application_End(src, args)` | 在应用程序即将终止时调用 |

对`Application_Start`方法的调用是您在应用程序中收到的第一个生命周期通知，而对`Application_End`的调用是最后一个。这些方法允许您在应用程序启动时执行一次性的初始化任务，并在应用程序退出时释放您已使用的任何资源。

在我们自己的项目中，我们经常使用这些方法来设置应用程序状态和缓存属性的初始值（我们将在第 18 章和第 19 章中描述）。



### 使用全局应用程序类

### 使用 `Application_Start` 和 `Application_End` 方法

`Application_Start` 和 `Application_End` 方法最常见的用途包括设置和释放数据库连接以及需要显式初始化和管理的资源。在清单 13-6 中，你可以看到我们如何修改了 `Global.asax.cs` 文件，以便通过 `Application` 属性设置数据值，该属性返回一个 `HttpApplicationState` 对象。（我们将在本章后面描述 `HttpApplication` 类定义的属性，并在第 18 章中介绍 `HttpApplicationState` 类。）我们还添加了对本章开头创建的 `EventCollection` 类的 `Add` 方法的调用，以便记录应用程序接收到的事件。

![image](img/sq.jpg) **提示** 如果你不打算使用 `Application_Start` 和 `Application_End` 方法，则不必在全局应用程序类中定义它们。如果你没有希望在应用程序启动和停止时执行的代码，可以省略其中一个或两个方法。

***清单 13-6***. 在 `Global.asax.cs` 代码隐藏文件中使用 `Application_Start` 方法

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }
    }
}
```

在清单 13-7 中，你可以看到我们如何更新了 `Default.aspx` Web 窗体以显示我们创建的应用程序状态数据值。

![image](img/sq.jpg) **注意** 尽管这两个方法都接受 `sender` 和 `EventArgs` 参数，但你需要使用 `HttpApplication` 基类定义的属性来与应用程序和 ASP.NET Framework 交互——例如，你可以看到我们如何使用 `Application` 属性来获取应用程序状态——这是我们在第 18 章中描述的功能。我们在本章后面列出了 `HttpApplication` 定义的属性。

***清单 13-7***. 使用在应用程序初始化期间创建的应用程序状态值

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Events.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        th, td { border: thin solid black; text-align: left;
            padding: 3px; width: 120px;}
        table { border-collapse: collapse;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <h2><%: Application["message"] %></h2>
            <table id="eventTable">
                <tr><th>Source</th><th>Type</th></tr>
                <asp:Repeater ID="Repeater1" SelectMethod="GetEvents"
                        ItemType="Events.EventDescription" runat="server">
                    <ItemTemplate>
                        <tr><td><%#: Item.Source %></td><td><%#: Item.Type %></td></tr>
                    </ItemTemplate>
                </asp:Repeater>
            </table>
        </div>
    </form>
</body>
</html>
```

你可以通过启动应用程序并请求 `Default.aspx` 文件来查看使用全局应用程序类的结果，如图 13-1 所示。

![9781430242543_Fig13-01.jpg](img/9781430242543_Fig13-01.jpg)

图 13-1. 显示 `Default.aspx` Web 窗体的内容

`Default.aspx` 页面生成的 HTML 看起来很简单，但我们只看到了调用 `Application_Start` 方法的结果，而没有看到 `Application_End` 的结果。

我们没有看到 `Application_End` 通知，因为我们的应用程序仍在运行，所以该方法从未被调用。停止 Visual Studio 调试器并不会停止 Web Forms 应用程序——IIS Express 会继续运行并继续响应请求。要终止 Web Forms 应用程序并触发对 `Application_End` 方法的调用，需要找到并右键单击任务栏通知区域中的 IIS Express 图标，然后从弹出菜单中选择 `Exit`。（你也可以使用弹出菜单退出单个应用程序。）

如果在 Visual Studio 调试器运行时退出 IIS Express，你将在 `Output` 窗口中看到以下内容：

```
Event: Application, End
```

这是由 `EventCollection` 类写入的消息，表明 ASP.NET Framework 已调用全局应用程序类中的 `Application_End` 方法。`Application_Start` 和 `Application_End` 方法充当 ASP.NET Framework 应用程序生命周期的书签，我们在图 13-2 中表示了这一点。

![9781430242543_Fig13-02.jpg](img/9781430242543_Fig13-02.jpg)

图 13-2. ASP.NET Framework 应用程序的生命周期

当我们的应用程序启动时，全局应用程序类被实例化，并且如果定义了 `Application_Start` 方法，它会被调用，以便我们可以准备好处理请求。ASP.NET Framework 开始处理请求，直到将来的某个时刻，我们的应用程序退出——这可能是因为我们使用 IIS 停止了应用程序，或者因为服务器关闭等原因——此时会调用我们的 `Application_End` 方法。

### 理解请求生命周期

全局应用程序类还用于处理描述单个请求生命周期的事件——即*请求生命周期*。ASP.NET Framework 创建 `Global` 类的实例，并使用它定义的事件来引导请求，直到生成响应并发送回浏览器。

#### 请求生命周期中的 `HttpApplication` 对象

ASP.NET Framework 会创建多个 `HttpApplication` 类的实例来处理请求，并且这些实例可以被重用，以便在其生命周期内处理多个请求。ASP.NET Framework 完全自由地在需要时创建 `HttpApplication` 实例，并在不再需要时销毁它们。这意味着你的全局应用程序类必须编写为允许多个实例同时存在，并且这些实例可以在被销毁之前用于处理多个请求。你唯一可以依赖的是，一个实例一次只处理一个请求，这意味着你只需要担心对共享数据对象的并发访问。（我们在第 18 章中介绍应用程序范围的状态数据时，会向你展示这个问题的示例。）

对于这种 `Global` 实例，`Application_Start` 和 `Application_End` 方法不会被调用。相反，ASP.NET Framework 会触发我们在表 13-3 中描述的事件序列。这些事件代表了*请求生命周期*。

表 13-3. `HttpApplication` 类定义的请求生命周期事件

| 名称 | 描述 |
| --- | --- |
| `BeginRequest` | 当接收到新请求时，由 ASP.NET Framework 作为第一个事件触发。 |
| `AuthenticateRequest` / `PostAuthenticateRequest` | 当 ASP.NET Framework 需要识别发出请求的用户时，触发 `AuthenticateRequest` 事件。当所有事件处理程序处理完毕后，触发 `PostAuthenticateRequest`。 |
| `AuthorizeRequest` | 当 ASP.NET Framework 需要授权请求时，触发 `AuthorizeRequest`。 |



### ASP.NET 请求生命周期事件

当所有事件处理程序处理完毕后，会触发`PostAuthorizeRequest`事件。

| 事件 | 说明 |
|------|------|
| `ResolveRequestCache` / `PostResolveRequestCache` | 当 ASP.NET Framework 尝试从缓存数据中解析请求时触发`ResolveRequestCache`事件——我们在第 20 章中描述了 ASP.NET Framework 的输出缓存功能。当事件处理程序处理完毕后，会触发`PostResolveRequestCache`事件。 |
| `MapRequestHandler` / `PostMapRequestHandler` | 当 ASP.NET Framework 想要为请求定位处理程序时触发`MapRequestHandler`事件。我们在第 15 章中展示了如何创建处理程序。一旦处理程序被选定，就会触发`PostMapRequestHandler`事件。 |
| `AcquireRequestState` / `PostAcquireRequestState` | 当 ASP.NET Framework 需要获取与请求关联的状态（如会话状态）时触发`AcquireRequestState`事件。当所有事件处理程序处理完毕后，会触发`PostAcquireRequestState`事件。 |
| `PreRequestHandlerExecute` / `PostRequestHandlerExecute` | 这些事件在处理程序被要求处理请求之前和之后立即触发。 |
| `ReleaseRequestState` / `PostReleaseRequestState` | 当 ASP.NET Framework 不再需要与请求关联的状态时触发`ReleaseRequestState`事件。当事件处理程序处理完毕后，会触发`PostReleaseRequestState`事件。 |
| `UpdateRequestCache` | 触发此事件以便负责缓存的模块可以更新其状态。我们将在本章后面讨论模块。 |
| `LogRequest` / `PostLogRequest` | 当 ASP.NET Framework 想要记录此请求的详细信息时触发`LogRequest`事件。当所有事件处理程序处理完毕后，会触发`PostLogRequest`事件。 |
| `EndRequest` | 当 ASP.NET Framework 已完成请求处理并准备将响应发送到浏览器时触发`EndRequest`事件。 |
| `PreSendRequestHeaders` | 恰好在 HTTP 标头发送到浏览器之前触发`PreSendRequestHeaders`事件。 |
| `PreSendRequestContent` | 在标头已发送但内容尚未发送到浏览器时触发`PreSendRequestContent`事件。 |
| `Error` | 当遇到错误时触发`Error`事件——这可能在请求过程中的任何时刻发生。（有关 ASP.NET 错误处理的详细信息，请参见第 21 章。） |

ASP.NET Framework 触发这些事件来描绘请求在处理生命周期中的路径。每个事件都为*模块*或*处理程序*提供了执行某些操作的机会——我们将在后续章节中解释这两个术语，并在第 14 章和第 15 章中深入描述它们。

### 理解模块和处理程序

*模块*是实现了`System.Web.IHttpModule`接口的类，它处理一个或多个请求生命周期事件。生命周期事件指示请求在处理管道中到达了哪个阶段，这使得模块能够在其功能相关的关键点做出响应。模块可以执行三种工作：它可以为后续处理阶段准备请求，可以更新应用程序状态，或者可以生成响应的某些部分。

例如，当 ASP.NET Framework 想要收集与请求关联的所有状态数据时，会触发`AcquireRequestState`事件。ASP.NET Framework 本身并不管理这些数据——它依赖于模块。微软提供的一个模块负责管理会话数据，该模块负责设置我们在`SportsStore`应用程序中使用的`Session`属性的值，我们在第 18 章中对此进行了全面描述。

该模块为`AcquireRequestState`事件注册了一个处理程序方法，这是它加载会话数据并将其与请求关联的信号。

表中的许多事件都是成对出现的——第二个事件允许模块注册事件处理程序，这些处理程序在所有对第一个事件感兴趣的模块处理完毕之后才会执行。例如，依赖会话状态数据可用的模块将处理`PostAcquireRequestState`事件。此事件只有在所有`AcquireRequestState`的事件处理程序执行完毕后才会触发，此时会话数据（如果正在使用）将可用。我们在第 14 章中深入介绍了模块。

相比之下，*处理程序*是实现了`System.Web.IHttpHandler`接口的类，由 ASP.NET Framework 用于为请求生成响应。处理程序可以支持不同类型的请求。在之前的示例中，我们依赖于知道如何从 Web 窗体文件生成 HTML 的处理程序，但这并不是 ASP.NET Framework 支持的唯一类型的处理程序。从非常简单的（如 CSS 样式表和图像等静态文件）到非常复杂的（如 Web API 服务的处理程序，我们在第 4 部分中描述），都有内置的处理程序。尽管本书主要关注 Web 窗体处理程序，但处理程序是自定义请求处理过程的重要方式，我们在第 15 章中展示了一些重要示例。

`MapRequestHandler`和`PostMapRequestHandler`事件在处理程序被选定之前和之后触发，而`PreRequestHandlerExecute`和`PostRequestHandlerExecute`事件在处理程序被要求生成响应之前和之后触发。（在第 17 章中，我们解释了如何控制请求处理，包括如何抢占`MapRequestHandler`所引用的处理程序选择过程。）

请求生命周期事件以及模块和处理程序的使用，使我们能够更精细地理解请求的处理方式，如图 13-3 所示。

![9781430242543_Fig13-03.jpg](img/9781430242543_Fig13-03.jpg)

**图 13-3.** ASP.NET Framework 请求处理过程

在应用程序生命周期中，我们的应用程序启动，调用`Application_Start`方法，然后处理请求。应用程序将继续处理请求，其中许多请求将被分组以形成会话，从而在原本无状态的 HTTP 请求之间创建连续性。应用程序持续处理请求，直到它被终止，此时会调用`Application_End`方法。

而且，正如您所见，每个请求都有自己的生命周期，该生命周期通过`HttpApplication`类定义的事件进行管理。这些事件由在请求通过管道时对其进行操作的模块处理。ASP.NET Framework 选择一个处理程序来执行并生成响应——此时生命周期事件继续，直到响应到达返回给浏览器的时刻。

![image](img/sq.jpg) **提示** 处理程序是请求处理中唯一特定于 Web 窗体的部分——这也是 ASP.NET Framework 能够支持 MVC 等替代框架的方式。正如您将在第 15 章中学到的，处理程序是根据它们可以处理的文件类型来设置的。MVC Framework 只是拥有自己的处理程序来处理 MVC 文件，例如那些具有`CSHTML`文件类型的文件。Adam 的《Pro ASP.NET MVC Framework》一书（同样由 Apress 出版）包含了更多详细信息。



### 处理请求生命周期事件

模块和处理程序并非处理请求生命周期事件的唯一方式——我们还可以直接在 `Global.asax.cs` 代码隐藏文件中定义的 `Global` 类中添加处理程序方法。在这个类中处理事件的方法有些特殊。你可以在清单 13-8 中看到我们如何在 `Global.asax.cs` 代码隐藏文件中处理 `BeginRequest` 和 `EndRequest` 事件。

**清单 13-8.** 在全局应用程序类中处理应用程序事件

```
using System;

namespace Events {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }

        protected void Application_BeginRequest(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "BeginRequest");
            Response.Write(string.Format("Request started at {0}",
                DateTime.Now.ToLongTimeString()));
        }

        protected void Application_EndRequest(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "EndRequest");
        }
    }
}
```

请注意，我们无需显式注册事件处理程序方法。只需创建名称格式为 `Application_<EventName>` 的方法，其中 `<EventName>` 是我们希望接收的请求生命周期事件名称。在清单中，我们创建了名为 `Application_BeginRequest` 和 `Application_EndRequest` 的方法，它们将自动接收 `BeginRequest` 和 `EndRequest` 事件。这类方法被称为*声明式*事件处理程序。

我们通过调用 `EventCollection.Add` 方法来处理这两个事件。在 `Application_BeginRequest` 方法中，我们额外调用了 `Response.Write` 方法，向发送给浏览器的响应中添加了一个字符串。`Response` 属性返回一个 `HttpResponse` 对象，该对象表示正在构建的响应，而 `Write` 方法允许我们将内容插入用于存储响应数据的缓冲区——本章稍后将对 `HttpResponse` 对象进行更多说明。

我们添加到响应中的字符串显示了请求被处理的时间——这在调试过程中经常用到，以确保请求按预期顺序在预期时间到达。要测试事件处理程序，请使用 IIS Express 停止应用程序，然后使用 Visual Studio 重新启动。图 13-4 显示了结果。

![9781430242543_Fig13-04.jpg](img/9781430242543_Fig13-04.jpg)

图 13-4. 在全局应用程序类中响应 `BeginRequest` 事件

你可以看到我们添加到响应中的时间戳——它出现在浏览器窗口的顶部，因为我们在任何 HTML 内容生成之前就将该字符串添加到了响应中。（实际上，如果你查看此页面的 HTML 源代码，会发现该消息出现在 `doctype` 和 `html` 元素之前。）

![image](img/sq.jpg) **提示** 如果你在表格中看到多个 `BeginRequest` 条目，很可能是因为你忘记将 `Default.aspx` Web 窗体设置为应用程序的默认页面。重复条目的出现是由于 ASP.NET 框架将 `/` URL 的请求映射到 Web 窗体的方式所致。在解决方案资源管理器中右键单击 `Default.aspx`，然后从弹出菜单中选择 `设置为起始页`。

有一个 `Start` 事件和一个 `BeginRequest` 事件，分别反映了事件的初始启动和我们已处理的单个请求。不过，没有 `EndRequest` 事件的条目。

如果你重新加载页面，会看到一些奇怪的现象，如图 图 13-5 所示。

![9781430242543_Fig13-05.jpg](img/9781430242543_Fig13-05.jpg)

图 13-5. 重新加载页面以查看额外事件

现在我们可以看到来自上一个请求的 `EndRequest` 事件。要理解为什么会这样，请查看我们在表 13-3 中展示的请求生命周期事件序列。请注意，`EndRequest` 事件是在 `PreRequestHandlerExecute` 和 `PostRequestHandlerExecute` 事件之后触发的。负责从 `Default.aspx` Web 窗体生成 HTML 的处理程序在 `EndRequest` 事件触发并添加到 `EventCollection` 数据之前就被要求生成结果。但该事件仍然被记录并作为下一个请求的 HTML 的一部分显示出来。

理解事件与请求处理之间的关系对于使用 ASP.NET 框架至关重要。处理程序在生命周期中途被要求生成响应——这意味着你不能使用响应来报告所有事件。这就是为什么我们的 `EventCollection.Add` 方法还会向 Visual Studio 的 `输出` 窗口写入一条消息：

```
Event: Application, Start
Event: Application, BeginRequest
Event: Application, EndRequest
Event: Application, BeginRequest
Event: Application, EndRequest
```

这种方法让我们无需额外请求就能查看每个记录事件的详细信息。

### 在单个方法中处理多个事件

当我们使用声明式事件处理程序时，每个事件对应一个方法。这并不像看起来那么麻烦，因为你通常只需要处理少量事件，而且每个事件的处理方式会截然不同。

另一种方法是在全局应用程序类中使用传统的 C# 事件处理，尽管这里有一个与生命周期事件发送到处理程序方法的方式相关的特殊问题。你可以在清单 13-9 中看到这个问题。

**清单 13-9.** 使用单个方法处理多个应用程序事件

```
using System;

namespace Events {
    public class Global : System.Web.HttpApplication {

        public Global() {
            BeginRequest += HandleEvent;
            EndRequest += HandleEvent;
            AcquireRequestState += HandleEvent;
            PostAcquireRequestState += HandleEvent;
        }

        protected void HandleEvent(object sender, EventArgs e) {

        }

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }
    }
}
```

我们为类添加了一个构造函数，并使用 C# 内置支持将 `HandleEvent` 方法注册为 `BeginRequest`、`EndRequest`、`AcquireRequestState` 和 `PostAcquireRequestState` 事件的处理程序。我们面临的问题是，`object` 和 `EventArgs` 参数不提供任何关于我们正在处理的事件类型的信息——`object` 参数始终是 `HttpApplication` 实例，而 `EventArgs` 始终为空。

![image](img/sq.jpg) **提示** `Application_Start` 和 `Application_End` 方法不是声明式事件处理程序——它们是 ASP.NET 框架查找并在全局应用程序类中定义时执行的特殊方法。因此，如果我们希望接收这些通知，就必须定义这些方法。

幸运的是，我们可以通过 `HttpApplication.Context` 属性返回的 `HttpContext` 对象来确定我们收到了哪个事件。



`HttpContext`类为我们提供了对应用程序、正在处理的请求以及正在构建的响应等各种信息的访问。我们将在本章后面再次讨论`HttpContext`对象，但在处理应用程序事件时，有两个属性值得我们关注，我们在表 13-4 中对其进行了描述。

表 13-4. 用于确定当前应用程序事件的`HttpContext`属性

| 名称 | 描述 |
| --- | --- |
| `CurrentNotification` | 此属性使用`System.Web.RequestNotification`枚举中的值指示当前应用程序事件。 |
| `IsPostNotification` | 如果当前应用程序事件是`CurrentNotification`属性返回的事件的`Post<Name>`变体，则此属性返回`true`。 |

这两个属性有些特殊。`CurrentNotification`属性定义了`HttpApplication`事件的一个子集，我们必须使用`IsPostNotification`属性来判断我们正在处理的是像`AcquireRequestState`这样的事件，还是其配对事件`PostAcquireRequestState`。您可以在清单 13-10 中看到这是如何工作的。

**清单 13-10.** 使用`HttpContext`属性确定当前应用程序事件

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        public Global() {
            BeginRequest += HandleEvent;
            EndRequest += HandleEvent;
            AcquireRequestState += HandleEvent;
            PostAcquireRequestState += HandleEvent;
        }

        protected void HandleEvent(object sender, EventArgs e) {
            string eventName = "<Unknown>";
            switch (Context.CurrentNotification) {
                case RequestNotification.BeginRequest:
                case RequestNotification.EndRequest:
                    eventName = Context.CurrentNotification.ToString();
                    break;
                case RequestNotification.AcquireRequestState:
                    if (Context.IsPostNotification) {
                        eventName = "PostAcquireRequestState";
                    } else {
                        eventName = "AcquireRequestState";
                    }
                    break;
            }
            EventCollection.Add(EventSource.Application, eventName);
        }

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }
    }
}
```

例如，当`CurrentNotification`值为`AcquireRequestState`时，我们必须使用`IsPostNotification`属性来判断我们正在处理的是`AcquireRequestState`事件（由`IsPostNotification`为`false`指示）还是`PostAcquireRequestState`事件（由`IsPostNotification`为`true`指示）。我们不明白为什么微软采取了如此笨拙的方法，但如果您想在一个方法中处理多个应用程序事件，这是您必须采用的技术。在表 13-5 中，我们列出了`System.Web.RequestNotification`枚举的值以及每个值指示的事件。

表 13-5. `RequestNotification`枚举的值

| 值 | 描述 |
| --- | --- |
| `BeginRequest` | 对应于`EndRequest`事件。 |
| `AuthenticateRequest` | 对应于`AuthenticateRequest`和`PostAuthenticateRequest`事件。 |
| `AuthorizeRequest` | 对应于`AuthorizeRequest`事件。 |
| `ResolveRequestCache` | 对应于`ResolveRequestCache`和`PostResolveRequestCache`事件。 |
| `MapRequestHandler` | 对应于`MapRequestHandler`和`PostMapRequestHandler`事件。 |
| `AcquireRequestState` | 对应于`AcquireRequestState`和`PostAcquireRequestState`事件。 |
| `PreExecuteRequestHandler` | 对应于`PreExecuteRequestHandler`事件。 |
| `ExecuteRequestHandler` | 对应于`ExecuteRequestHandler`事件。 |
| `ReleaseRequestState` | 对应于`ReleaseRequestState`和`PostReleaseRequestState`事件。 |
| `UpdateRequestCache` | 对应于`UpdateRequestCache`事件。 |
| `LogRequest` | 对应于`LogRequest`事件。 |
| `EndRequest` | 对应于`EndRequest`事件。 |
| `SendResponse` | 指示正在发送响应——松散地对应于`PreSendRequestHeaders`和`PreSendRequestContent`事件。 |

### 理解上下文对象

我们通常需要做的不仅仅是记录我们收到了一个事件（尽管这在调试问题时可能很重要）。关于应用程序状态、正在处理的请求以及正在构建的响应的详细信息是通过*上下文对象*构建的。如果我们想在收到生命周期事件时以任何有意义的方式采取行动，我们需要在全局应用程序类中使用这些对象。在接下来的章节中，我们将描述用于提供上下文的类：`HttpContext`、`HttpApplication`、`HttpRequest`和`HttpResponse`类，所有这些类都是`System.Web`命名空间的一部分。

在接下来的章节中，我们将描述上下文类定义的最重要的属性和方法，您最常使用它们来处理应用程序和请求生命周期事件。当您开始自己的 ASP.NET Framework 应用程序时，您会大量使用这些对象，我们包含了这些表格作为快速参考。许多最重要的特性与其他章节相关，在这些章节中我们深入介绍了 ASP.NET 的某些方面——在这些情况下，我们包含了相关章节的参考。

![image](img/sq.jpg) **提示** 这些表格并未包含上下文对象定义的所有成员。我们将在后续章节中介绍更多专门的成员。

### 使用`HttpContext`对象

`HttpContext`类用于跟踪从开始到结束的请求状态，并充当所有可用信息的网关，包括`HttpRequest`和`HttpResponse`对象。在表 13-6 中，我们列出了`HttpContext`类定义的通用属性，其中大部分返回其他上下文对象。还有一些用于特定任务的成员——例如，您可以在第 17 章中看到一些示例，当我们向您展示如何更改 ASP.NET Framework 选择处理程序来为请求生成响应的方式时，或者在第 21 章中，当我们展示如何处理错误时。

表 13-6. 通用`HttpContext`成员

| 名称 | 描述 |
| --- | --- |
| `Application` | 返回用于管理应用程序状态数据的`HttpApplicationState`对象。（参见第 18 章。） |
| `ApplicationInstance` | 返回与当前请求关联的`HttpApplication`对象。 |
| `Cache` | 返回用于缓存响应数据的`Cache`对象。详情请参见第 20 章。 |
| `Current` | （静态）返回当前请求的`HttpContext`对象。 |
| `IsDebuggingEnabled` | 如果调试器附加到 Web Forms 应用程序，则返回`true`。您可以使用它来执行特定于调试的活动，但如果这样做，请确保在部署前在没有调试器的情况下进行彻底测试。 |
| `Items` | 返回一个可用于在 ASP 之间传递状态数据的集合。 |



参与处理请求的 NET Framework 组件。详见第 15 章。

| | `GetSection(name)` | 从 `Web.config` 文件中获取指定的配置节。我们将在第 27 章中演示如何操作 `Web.config` 文件。 |
| | `Profile` | 返回一个 `ProfileBase` 对象，该对象提供对每个用户配置文件数据的访问。并非所有安全模块都设置此值，因此应使用 `ProfileBase.Create` 方法，如第 18 章所示。 |
| | `Request` | 返回一个 `HttpRequest` 对象，该对象提供正在处理的请求的详细信息。我们将在下文介绍 `HttpRequest` 类。 |
| | `Response` | 返回一个 `HttpResponse` 对象，该对象提供正在构建并将发送到浏览器的响应的详细信息。 |
| | `Session` | 返回一个 `HttpSession` 状态对象，该对象提供对会话状态的访问。在触发 `PostAcquireRequestState` 应用程序事件之前，此属性将返回 `null`。详见第 18 章。 |
| | `Server` | 返回一个 `HttpServerUtility` 对象，该对象包含实用函数，其中最有用的是安全编码字符串以便显示为 HTML 的方法，以及控制请求处理程序执行的能力。详见第 17 章。 |
| | `Timestamp` | 返回一个 `DateTime` 对象，其中包含创建 `HttpContext` 对象的时间。 |
| | `User` | 返回 `IPrincipal` 接口的一个实现，该接口提供对请求安全信息的访问。详见第 25 章和第 26 章。 |

`HttpContext` 类还定义了可用于管理请求生命周期的方法和属性——例如我们在上一节处理生命周期事件时使用的 `CurrentNotification` 和 `IsPostNotification` 属性。我们将在与功能相关的章节中介绍不同的上下文对象特性，包括由 `HttpContext` 定义的特性。

![image](img/sq.jpg) **提示** 在 ASP.NET Framework 中使用的大多数类都提供了对当前请求的 `HttpContext` 对象的便捷访问，通常通过名为 `Context` 的属性实现。你也可以使用静态属性 `HttpContext.Current` 获取 `HttpContext` 对象。

### 使用 HttpApplication 对象

在 ASP.NET Framework 中使用的许多基类都提供了映射到 `HttpContext` 类所定义属性的便捷属性。在表 13-7 中，你可以看到 `HttpApplication` 类定义的属性和方法，其中一些与 `HttpContext` 定义的属性相关。

表 13-7 HttpApplication 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `Application` | 映射到 `HttpContext.Application` 属性。 |
| `CompleteRequest()` | 放弃当前请求的生命周期，并直接进入 `EndRequest` 事件。 |
| `Context` | 返回当前请求的 `HttpContext` 对象。 |
| `Init()` | 在每个已注册模块上调用了 `Init` 方法时调用。详见第 16 章。 |
| `Modules` | 返回一个 `HttpModuleCollection` 对象，该对象详细说明了应用程序中的模块。我们在第 14 章中演示了此属性。 |
| `RegisterModule(type)` | 添加一个新模块。我们在第 14 章中演示了此方法。 |
| `Request` | 返回 `HttpContext.Request` 的值，但如果该值为 `null`，则抛出 `HttpException`。 |
| `Response` | 返回 `HttpContext.Response` 的值，但如果该值为 `null`，则抛出 `HttpException`。 |
| `Server` | 映射到 `HttpContext.Server` 属性。 |
| `Session` | 返回 `HttpContext.Session` 的值，但如果该值为 `null`，则抛出 `HttpException`。 |
| `User` | 返回 `HttpContext.User` 的值，但如果该值为 `null`，则抛出 `HttpException`。 |

这些成员中的大多数都是映射到 `HttpContext` 类的便捷属性，但有一些需要注意的地方，如下一节所述。

#### 处理属性异常

`Request`、`Response`、`Session` 和 `User` 属性都返回 `HttpContext` 类中相应属性的值，但有一个细微差别——如果从 `HttpContext` 获取的值为 `null`，所有这些属性都会抛出 `HttpException`。这是有道理的，因为 `HttpApplication` 类有两个角色，其中只有一个与正在处理的请求相关——例如，你不会期望在 `Application_Start` 或 `Application_End` 方法中获取会话数据。即便如此，我们认为抛出异常有点过于严厉，因为这使得编写处理来源不明的 `HttpApplication` 对象的代码变得困难。你可以在清单 13-11 中看到此问题的一个示例，该清单显示了我们已对 `Global.asax.cs` 文件所做的更改。

***清单 13-11***。编写处理两种 HttpApplication 对象的代码

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        public Global() {
            BeginRequest += HandleEvent;
        }

        protected void HandleEvent(object sender, EventArgs e) {
            switch (Context.CurrentNotification) {
                case RequestNotification.BeginRequest:
                    EventCollection.Add(EventSource.Application, "BeginRequest");
                    CreateTimeStamp();
                    break;
            }
        }

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
            CreateTimeStamp();
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }

        protected void CreateTimeStamp() {
            string stamp = Context.Timestamp.ToLongTimeString();
            if (Session != null) {
                Session["request_timestamp"] = stamp;
            } else {
                Application["app_timestamp"] = stamp;
            }
        }
    }
}
```

我们移除了注册和处理某些生命周期事件的代码，并定义了一个新方法，该方法创建时间戳并将其存储在状态数据中。我们称此方法为 `CreateTimeStamp`，如果 `Session` 属性的值不为 `null`，则将时间戳存储为会话状态；否则，将其存储为应用程序状态。这使我们能够将时间戳代码放在一个地方，而不是在 `Application_Start` 和 `HandleEvent` 方法中重复它。

这对于为处理请求生命周期而实例化的 `Global` 对象实例有效，但对于为应用程序生命周期创建的实例无效，并且当我们在 `Application_Start` 方法中调用 `CreateTimeStamp` 时会导致 `HttpException`。我们可以使用 `try...catch` 块来处理异常，但我们通常直接使用 `HttpContext` 值，如清单 13-12 所示。

***清单 13-12***。更新 CreateTimeStamp 方法以使用 HttpContext 属性

```csharp
...
protected void CreateTimeStamp() {
    string stamp = Context.Timestamp.ToLongTimeString();
    if (Context.Session!= null) {
        Session["request_timestamp"] = stamp;
    } else {
        Application["app_timestamp"] = stamp;
    }
}
...
```



我们只需要修改在`if`子句中读取的属性，因为如果值不是`null`（如子句中所确定的），那么当我们向会话数据添加时间戳时，`HttpApplication.Session`属性就不会抛出异常。

#### 完成请求

`HttpApplication.CompleteRequest`方法可用于放弃请求在其生命周期中的正常流程，并直接跳转到`LogRequest`事件。如果你正在实现一个自定义错误处理模块（我们将在第 14 章中更深入地讨论模块，并在第 21 章中讨论错误处理），或者当你的代码能够自行满足请求而无需其他模块或处理程序的帮助时，你可以使用此方法。你可以在 13-13 中看到一个简单的示例，其中我们更新了全局应用程序类以支持一个返回当前时间的特殊 URL。

![image](img/sq.jpg) **提示** 你经常会读到`CompleteRequest`方法会跳转到`EndRequest`事件——这并不正确。ASP.NET Framework 总是提供记录事件详细信息的机会，即使请求被提前终止，正如本例所示。

***清单 13-13***。在全局应用程序类中使用`CompleteRequest`方法

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        public Global() {
            BeginRequest += HandleEvent;
            EndRequest += HandleEvent;
            LogRequest += HandleEvent;
            PreRequestHandlerExecute += HandleEvent;
            PostRequestHandlerExecute += HandleEvent;
        }

        protected void HandleEvent(object sender, EventArgs e) {
            switch (Context.CurrentNotification) {
                case RequestNotification.BeginRequest:
                    EventCollection.Add(EventSource.Application, "BeginRequest");
                    if (Request.RawUrl == "/Time") {
                        Response.Write(Context.Timestamp.ToLongTimeString());
                        CompleteRequest();
                    }
                    break;
                default:
                    string eventName = Context.CurrentNotification.ToString();
                    EventCollection.Add(EventSource.Application, eventName);
                    break;
            }
        }

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }
    }
}
```

我们使用`Request`属性获取一个`HttpRequest`对象，并读取`RawUrl`属性的值。我们使用该值来判断是否正在处理对`/Time` URL 的请求，如果是，则写出从`HttpContext.Timestamp`属性获取的当前时间。我们不想（也不需要）遵循请求生命周期的其余部分，因此我们调用了`CompleteRequest`方法。我们更改了在此示例中处理的生命周期事件，以便你可以看到调用`CompleteRequest`方法的效果。如果你启动应用程序，将请求默认的 Web 窗体，这将产生一个`RawUrl`值为`/Default.aspx`的结果。我们的代码让此请求正常通过生命周期，这会在“输出”窗口中产生以下消息：

```
Event: Application, BeginRequest
Event: Application, PreExecuteRequestHandler
Event: Application, ExecuteRequestHandler
Event: Application, LogRequest
Event: Application, EndRequest
```

你可以看到 ASP.NET Framework 使用了一个处理程序类来生成响应，在这种情况下，它将从我们的`Default.aspx` Web 窗体文件渲染 HTML。

如果你导航到`/Time` URL，你将看到不同的事件序列：

```
Event: Application, BeginRequest
Event: Application, LogRequest
Event: Application, EndRequest
```

如你所见，我们跳过了所有事件，并从`BeginRequest`直接跳转到`LogRequest`。使用`CompleteRequest`方法时要小心，因为它可能导致一些复杂的问题。你的全局应用程序类并不是请求生命周期事件的唯一接收者，当你放弃正常的事件序列时，可能会在模块中引起问题。编写良好的模块会处理这种情况，但我们见过很多模块未能正确释放资源或未能正确更新共享状态。因此，请谨慎使用`CompleteRequest`方法，并且仅在没有更好的方法可用时才使用。

![image](img/sq.jpg) **注意** 我们演示了一个特殊的 URL，因为它是一个简单的例子，但你不应该像这样使用`CompleteRequest`方法。我们将在第 15 章中向你展示如何为特殊 URL 创建自定义处理程序。

#### 使用`HttpRequest`对象

`HttpRequest`对象描述了正在处理的 HTTP 请求。我们将在本书中反复回到`HttpRequest`类，尤其是在处理表单数据时（我们在第 3 部分中介绍）。在表 13-8 中，我们列出了提供请求信息的属性。

表 13-8. `HttpRequest`类定义的描述性属性

| 名称 | 描述 |
| --- | --- |
| `AcceptTypes` | 返回一个`string`数组，包含浏览器接受的 MIME 类型。 |
| `Browser` | 返回一个`HttpBrowserCapabilities`对象，描述浏览器的功能。更多详情请参见第 4 部分。 |
| `ContentEncoding` | 返回一个`System.Text.Encoding`对象，表示用于编码请求数据的字符集。 |
| `ContentLength` | 返回请求中内容的字节数。 |
| `ContentType` | 返回请求中包含的内容的 MIME 类型。 |
| `Cookies` | 返回一个`HttpCookieCollection`对象，包含请求中的 cookie。详情请参见第 18 章。 |
| `Files` | 返回浏览器在表单中发送的文件集合。ASP.NET 表单处理的详情请参见第 3 部分。 |
| `Form` | 提供对表单数据的访问。详情请参见第 3 部分。 |
| `Headers` | 返回一个包含请求标头的集合。 |
| `HttpMethod` | 返回用于发出请求的 HTTP 方法（`GET`、`POST`等）。 |
| `InputStream` | 返回一个可用于读取请求内容的流。 |
| `IsLocal` | 当请求源自本地机器时返回`true`。 |
| `Params` | 一个集合，包含来自查询字符串、表单字段和 cookie 的组合数据项。你也可以直接在`HttpRequest`对象上使用数组样式的索引器，例如`Request["myname"]`等同于`Request.Params["myname"]`。 |
| `QueryString` | 返回查询字符串参数的集合。 |
| `RawUrl` | 返回 URL 中主机名之后的部分；换句话说，对于`http://apress.com:80/books/Default.aspx`，此属性将返回`/books/Default.aspx`。 |
| `Url` | 将请求 URL 作为`System.Uri`对象返回。 |
| `UrlReferrer` | 将引用 URL 作为`System.Uri`对象返回。 |
| `UserAgent` | 返回浏览器提供的用户代理字符串。 |
| `UserHostAddress` | 返回远程客户端的 IP 地址，以字符串形式表示。 |
| `UserHostName` | 返回远程客户端的 DNS 名称。 |
| `UserLanguages` | 返回一个`string`数组，包含浏览器/用户偏好的语言。 |



大多数属性都是不言自明的，或者已在本书其他部分介绍过。这里我们想描述一个属性：`Params`。该属性允许你从多个数据源（查询字符串、Cookie 以及随请求发送的表单数据）中按名称获取值。你也可以通过对`Request`应用数组样式的索引器对象来查询相同的数据。此功能存在一个潜在问题，为了演示它，我们在示例应用程序中添加了一个名为`Params.aspx`的新 Web 表单。你可以在清单 13-14 中查看`Params.aspx`文件的内容。

***清单 13-14***。`Params.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Params.aspx.cs" Inherits="Events.Params" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <input type="hidden" name="accessLevel" value="normal" />
        <button type="submit">Submit</button>
    </div>
    </form>
</body>
</html>
```

此 Web 表单包含一个隐藏的`input`元素，其`name`为`accessLevel`，`value`为`normal`。还有一个按钮，用于将表单提交到服务器。在清单 13-15 中，你可以看到`Params.aspx.cs`代码隐藏文件的内容。

***清单 13-15***。`Params.aspx.cs`代码隐藏文件的内容

```
using System;

namespace Events {
    public partial class Params : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            System.Diagnostics.Debug.WriteLine("Access Level:" + Request["accessLevel"]);
        }
    }
}
```

此类通过使用数组样式索引器从`accessLevel`的组合数据集中获取值，并将其写入`Output`窗口，从而处理`Load`事件。如果你启动应用程序，导航到`Params.aspx` URL 并提交表单，你将看到以下输出：

```
Access Level:normal
```

一切如预期。现在导航到 URL `/Params/aspx?accessLevel=High`并点击按钮提交表单。这次`Output`窗口将显示以下内容：

```
Access Level:High
```

这里的问题是，`Params`属性（以及直接应用的索引器）按特定顺序查找数据：查询字符串、表单数据，然后是 Cookie。通过手动为查询字符串指定一个值，我们能够覆盖表单数据值。

这里有两个教训。第一，请求数据的搜索顺序很重要，如果数据来源很重要，你应该使用单独的`QueryString`、`Form`和`Cookies`属性。

第二，也是最重要的教训是，永远不要将重要数据放入响应中，而不期望用户会更改、替换或以其他方式操纵它。你不想让用户看到和更改的数据应存储在会话和用户数据中——而不是 Cookie 中，不是查询字符串中，当然也不是隐藏的`hidden`表单元素中。

### 使用 HttpResponse 对象

`HttpResponse`对象表示正在构建中的响应，并提供让你自定义它的方法和属性。与`HttpRequest`一样，此类具有许多功能，我们将在本书其余部分逐步介绍它们。在本章中，我们只关注与响应基本结构相关的成员，这些成员已在表 13-9 中描述。

表 13-9。`HttpResponse`类定义的基本属性

| 名称 | 描述 |
| --- | --- |
| `AppendCookie(cookie)` | 将 Cookie 添加到集合中的便捷方法。有关使用 Cookie 的详细信息，请参见第 18 章。 |
| `AppendHeader(name, val)` | 向响应添加新标头的便捷方法。 |
| `BufferOutput` | 获取或设置一个值，指示在将请求发送到浏览器之前是否应完全缓冲。默认值为`true`。将其更改为`false`将阻止后续模块和处理程序更改响应。 |
| `Cache` | 返回一个`HttpCachePolicy`对象，该对象指定响应的缓存策略。我们在第 20 章中介绍 ASP.NET 框架缓存功能。 |
| `CacheControl` | 获取或设置响应的`cache-control` HTTP 标头。 |
| `Charset` | 获取或设置为响应指定的字符集。 |
| `Clear()` / `ClearContent()` | 这些方法是等效的，它们会移除响应中的任何内容。 |
| `ClearHeaders()` | 移除响应中的所有标头。 |
| `ContentEncoding` | 获取或设置响应内容使用的编码。 |
| `Cookies` | 获取响应的 Cookie 集合。有关详细信息，请参见第 18 章。 |
| `Headers` | 返回响应的标头集合。 |
| `IsClientConnected` | 如果客户端仍连接到服务器，则返回`true`。 |
| `IsRequestBeingDirected` | 如果浏览器将被发送重定向，则返回`true`。 |
| `Output` | 返回一个`TextWriter`，可用于将文本写入响应。 |
| `OutputStream` | 返回一个`Stream`，可用于将二进制数据写入响应。 |
| `RedirectLocation` | 获取或设置 HTTP `Location`标头的值。 |
| `Status` | 获取或设置响应的状态——默认值为`200 (OK)`。 |
| `StatusCode` | 获取或设置状态的数字部分——默认值为`200`。 |
| `StatusDescription` | 获取或设置状态的文本部分——默认值为`(OK)`。 |
| `SuppressContent` | 当设置为`true`时，此属性阻止将响应内容发送到客户端。 |
| `Write(data)` | 将数据写入响应输出流。 |
| `WriteFile(path)` | 将指定文件的内容写入输出流。 |

当设置为`true`时，`SuppressContent`属性会阻止将结果的内容部分发送到浏览器。请求仍会经历完整的生命周期，但只有标头会发送回浏览器。不会记录任何异常，也不会向浏览器发送错误——浏览器收到的响应仅包含状态代码和标头。在清单 13-16 中，你可以看到我们如何更新全局应用程序类，以便在使用除 Google Chrome 之外的任何浏览器时抑制响应内容。

***清单 13-16***。在`Global.asax.cs`文件中抑制内容

```
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        public Global() {
            BeginRequest += HandleEvent;
            EndRequest += HandleEvent;
            PreRequestHandlerExecute += HandleEvent;
            PostRequestHandlerExecute += HandleEvent;
        }

        protected void HandleEvent(object sender, EventArgs e) {
            switch (Context.CurrentNotification) {
                case RequestNotification.BeginRequest:
                    EventCollection.Add(EventSource.Application, "BeginRequest");
                    if (Request.UserAgent.ToLower().IndexOf("chrome") == -1) {
                        Response.SuppressContent = true;
                    }
                    break;
                default:
                    string eventName = Context.CurrentNotification.ToString();
                    EventCollection.Add(EventSource.Application, eventName);
                    break;
            }
        }

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.
```



```csharp
Application, "Start");             Application["message"] = "Application Events";         }          protected void Application_End(object sender, EventArgs e) {             EventCollection.Add(EventSource.Application, "End");         }     } }
```

我们无法确切判断当前是否在使用 Chrome，因此基于请求中的 `user-agent` 标头进行近似判断——如果其中不包含 `chrome`，则将 `SuppressContent` 属性设置为 `true`。该属性有时用于阻止内容通过不安全的连接发送，但这并非特别明智的做法——尤其是因为模块或其他事件处理方法可能会将该属性的值改回。此外，我们认为让请求完整走完生命周期，然后才阻止内容发送的做法也有些奇怪——就像给用户展示一个空白屏幕一样。更好的做法是使用 `HttpApplication.CompleteRequest` 方法，或者——我们更推荐的做法——向用户显示一条解释问题的消息。有关错误处理的详细信息，请参阅第 21 章，该功能非常适合此任务。

### 综合运用

为了结束本章，我们更新了 `Global.asax.cs` 文件，使 `Global` 类更贴近实际。您可以在清单 13-17 中看到我们所做的更改。这仍然是一个简单的示例，但它展示了三种将生命周期事件与上下文对象结合以执行有用任务的方式。

***清单 13-17***.  扩展 `Global.asax.cs` 文件中的类

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {
        private DateTime startTime;

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }

        protected void Application_BeginRequest(object sender, EventArgs e) {
            startTime = Context.Timestamp;
        }

        protected void Application_EndRequest(object sender, EventArgs e) {
            double elapsed = DateTime.Now.Subtract(startTime).TotalMilliseconds;
            System.Diagnostics.Debug.WriteLine(
                string.Format("Duration: {0} {1}ms", Request.RawUrl, elapsed));
        }

        protected void Application_PostAuthenticateRequest(object sender, EventArgs e) {
            if (Request.Url.LocalPath == "/Params.aspx" &&
                    !User.Identity.IsAuthenticated) {
                Context.AddError(new UnauthorizedAccessException());
            }
        }

        protected void Application_LogRequest(object sender, EventArgs e) {
            System.Diagnostics.Debug.WriteLine(
                string.Format("Request for {0} - code {1}",
                    Request.RawUrl, Response.StatusCode));
        }
    }
}
```

我们保留了之前示例中的 `Application_Start` 和 `Application_End` 方法不变，但重新设计了响应请求生命周期事件的方式，并创建了四个声明性处理程序——它们分别对应 `BeginRequest`、`EndRequest`、`PostAuthenticateRequest` 和 `LogRequest` 事件。这些事件处理方法执行三项不同的任务，我们将在以下各节中描述。

#### 计时请求

我们使用 `BeginRequest` 和 `EndRequest` 方法对请求进行简单的计时。虽然有更好的方法（我们在第 27 章中演示），但使用 `DateTime` 对象足以满足本章的需求。我们在 `BeginRequest` 处理程序中使用 `HttpContext.Timestamp` 属性获取请求开始的时间，并在 `EndRequest` 处理程序中据此计算出已用时间。

每次处理请求时，计时代码都会生成如下输出：

```
Duration: /Default.aspx 156.1037ms
Duration: /Params.aspx 4.0023ms
```

![image](img/sq.jpg) **提示**   通常，应用程序启动后的第一个请求所报告的时间会长得多，因为 Web Form 文件会被编译成 C# 类，如第 12 章所述。对于我们的开发 PC，第一个请求的持续时间通常约为 250 毫秒，之后则在 2 到 5 毫秒之间。

#### 限制访问

我们使用 `PostAuthenticateRequest` 事件来限制对 `Params.aspx` Web Form 的访问（这是我们在上一节中用于演示通过查询字符串覆盖表单数据是多么容易的 Web Form）。我们使用 `Request.Url` 属性获取所请求 URL 的路径部分。如果路径与 `Params.aspx` Web Form 匹配，则使用 `User` 属性判断用户是否已通过身份验证。如果用户未通过身份验证，则使用 `HttpContext.AddError` 方法报告未经授权的访问。

我们尚未向示例应用程序添加任何身份验证，因此对 `Params.aspx` Web Form 的每个请求都会导致报告错误。当我们调用 `AddError` 方法时，`HttpContext` 类会触发请求生命周期的 `Error` 事件。有一个内置模块通过调用 `CompleteRequest` 方法并向用户显示错误来响应此事件。您可以通过启动应用程序并导航到 `Params.aspx` 文件来查看此错误，如图 13-6 所示。

![9781430242543_Fig13-06.jpg](img/9781430242543_Fig13-06.jpg)

图 13-6. 调用 `AddError` 方法的结果

**编写自定义安全代码的危险性**

在本示例中，我们演示了请求生命周期和上下文对象，因此做了一件极其危险的事情：编写自定义安全代码。之所以危险，是因为很容易编写出看似有效但实际上存在严重缺陷的代码。此示例也不例外——它看起来简单，但实际上效果并不好。有两种明显的方法可以绕过我们对 `Params.aspx` Web Form 文件的保护。第一种是发出小写形式的请求：

```
http://localhost/params.aspx
```

另一种方法是使用间接映射到 Web Form 文件的 URL，例如使用 URL 路由功能定义的 URL，我们在第 7 章中介绍了该功能，并在第 23 章和第 24 章中进行了全面介绍。我们检查的是所请求的 URL，而不是处理请求的 Web Form。如果 `Params.aspx` Web Form 包含敏感信息或功能，我们将会给自己带来极大的麻烦。

编写自定义安全代码是一项专业技能。它需要大量的测试，不应轻易尝试。ASP.NET 框架提供了已在各种情况下经过测试的安全功能，您应始终尝试使用这些功能来满足应用程序的需求。在授权方面，我们在第 25 章中描述了内置的 ASP.NET 框架支持。

我们的示例演示了如何利用通过上下文对象提供的数据来中断生命周期事件的正常流程，但您绝不应在实际应用程序中使用此方法进行授权。

#### 记录请求

我们处理的最后一个事件是 `LogRequest`，我们用它来将已处理请求的详细信息写入 Visual Studio 的 `输出` 窗口。ASP.NET 有一些非常优秀的日志记录包可供使用。



### .NET Framework（其中最好的部分是免费的），但这种方法对于调试来说已经足够了。您可以通过启动应用程序并请求 Web Forms 来查看效果。以下是我们生成的输出示例：

```
Request for /Default.aspx - code 200
Request for /Params.aspx - code 500
```

当您实际运行代码时，您会看到输出是混合在一起的，但为了清晰起见，我们分别展示了每个功能区域的输出。

请注意，我们看到了所有请求的详细信息，包括那些我们使用 `AddError` 方法拒绝的请求。我们之所以能够做到这一点，是因为错误处理模块调用的 `CompleteRequest` 方法会导致生命周期跳转到 `LogRequest` 事件，该事件发生在 `EndRequest` 事件之前，正如本章前面所演示的那样。

### 总结

在本章中，我们向您展示了 ASP.NET Framework 的生命周期事件系统，并利用它们演示了全局应用程序类的作用。我们向您展示了 ASP.NET Framework 用于指示 Web 应用程序何时启动以及即将终止的特殊方法，以及处理单个请求时触发的每个请求事件。我们介绍了提供响应生命周期事件所需信息和功能的上下文对象——在接下来的章节中，当我们描述 ASP.NET Framework 的不同方面时，我们将反复用到这些类。在第 14 章中，我们将继续讨论请求处理的主题，并向您详细展示模块和处理程序的工作原理。

# 第 14 章

![image](img/frontdot.jpg)

# 模块

在第 13 章中，我们向您介绍了全局应用程序类及其在 ASP.NET Framework 请求处理过程中的作用。我们向您展示了应用程序和请求页面的生命周期，并解释了*模块*和*处理程序*的作用。本章专门讨论模块——我们将解释它们的工作原理，如何创建和使用自定义实现，以及如何管理 ASP.NET 内置的模块。我们还将完成对全局应用程序类中不同类型方法的解释——这是我们在第 13 章中开始的内容。

到本章结束时，您将对 ASP.NET Framework 处理请求的方式以及一些关键功能元素的实现方式有更全面的理解。

### 准备示例应用程序

在本章中，我们将继续使用我们在第 13 章中开始的 `Events` 项目。该项目包含 `EventCollection` 类，它允许我们记录接收到的生命周期事件，以及使用 `Repeater` 控件显示这些事件的 `Default.aspx` Web Form。

作为提醒，清单 14-1 显示了我们在第 13 章中完成的全局应用程序类。我们为应用程序生命周期和四个请求生命周期事件创建了声明式处理程序。

***清单 14-1***。`Events` 项目中 `Global.asax.cs` 文件的内容

```
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {
        private DateTime startTime;

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }

        protected void Application_BeginRequest(object sender, EventArgs e) {
            startTime = Context.Timestamp;
        }

        protected void Application_EndRequest(object sender, EventArgs e) {
            double elapsed = DateTime.Now.Subtract(startTime).TotalMilliseconds;
            System.Diagnostics.Debug.WriteLine(
                string.Format("Duration: {0} {1}ms", Request.RawUrl, elapsed));
        }

        protected void Application_PostAuthenticateRequest(object sender, EventArgs e) {
            if (Request.Url.LocalPath == "/Params.aspx" &&
                    !User.Identity.IsAuthenticated) {
                Context.AddError(new UnauthorizedAccessException());
            }
        }

        protected void Application_LogRequest(object sender, EventArgs e) {
            System.Diagnostics.Debug.WriteLine(
                string.Format("Request for {0} - code {1}",
                    Request.RawUrl, Response.StatusCode));
        }
    }
}
```

我们使用请求事件执行了三个任务：计时处理请求所需的时间、阻止未经身份验证的用户查看 `Params.aspx` Web Form，以及记录请求的详细信息。

我们拥有一些有用的功能，但其结构并不特别理想。我们在同一段代码中进行了三种不同的活动，并且不同语句之间的关系并不明显——这在需要进行更改时常常是一个问题。在实际项目中，全局应用程序类很快就会变得难以阅读，而且最后一个问题是，如果我们想重用代码，就必须将 `Global.asax.cs` 文件中的代码剪切并粘贴到新项目中。

我们可以通过将代码分解为*模块*来解决这些问题，模块是自包含的代码单元，可以响应由 `HttpApplication` 类定义的请求生命周期事件。在此之前，我们需要从全局应用程序类中移除这些功能，以免与我们即将放入模块中的功能重复。您可以在清单 14-2 中看到我们对全局应用程序类所做的修改。

***清单 14-2***。从全局应用程序类中移除功能

```
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }
    }
}
```

我们已经移除了所有请求生命周期事件的处理程序。在接下来的章节中，我们将通过一系列模块重新创建这些功能。

### 理解模块

模块实现了 `System.Web.IHttpModule` 接口，该接口定义了表 14-1 中所示的两种方法。

表 14-1。`IHttpModule` 接口定义的方法

| 名称 | 描述 |
| --- | --- |
| `Init(app)` | 当模块类被实例化时调用此方法，并传入一个 `HttpApplication` 实例。使用此方法为 `HttpApplication` 事件注册处理程序方法，并初始化所需的任何资源。 |
| `Dispose()` | 当请求处理完成时调用此方法。使用此方法释放任何需要显式管理的资源。 |

在接下来的章节中，我们将创建一系列模块，并向您展示如何将它们注册到 ASP.NET Framework 中，以便它们能够参与请求处理。

#### 模块的生命周期

当创建新的 `HttpApplication` 对象时，模块会被实例化。每个 `HttpApplication` 都有自己的一组模块对象。当模块被实例化时，会调用 `Init` 方法，并且与其关联的 `HttpApplication` 对象一样，该模块可能用于处理多个请求（尽管一次只能处理一个请求）。



编写模块代码时，请记住模块在任何时刻都可能存在多个实例，务必确保处理多个请求时不会产生意外后果（例如，请确保在收到 `BeginRequest` 事件时重置模块状态，而不是在 `Init` 方法中）。`HttpApplication` 类还定义了一个 `Init` 方法，当所有已实例化的模块对象都调用了 `Init` 方法后，该方法会被调用。你可以使用此方法为模块定义的事件注册处理程序，我们将在本章后面演示这一点。

### 创建模块

我们将从创建一个模块开始，该模块用于阻止未经身份验证的用户查看 `Params.aspx` Web 窗体。为此，我们使用 `ASP.NET Module` 项模板向示例项目添加了一个名为 `ParamsModule.cs` 的新项。模块只是 C# 类，你可以在清单 14-3 中看到 Visual Studio 生成的文件内容。

**清单 14-3.** `ParamsModule.cs` 文件的初始内容

```
using System;
using System.Web;

namespace Events {
    public class ParamsModule : IHttpModule {

        public void Init(HttpApplication context) {
            context.LogRequest += new EventHandler(OnLogRequest);
        }

        public void Dispose() {
        }

        public void OnLogRequest(Object source, EventArgs e) {
        }
    }
}
```

我们删除了一些注释并整理了代码，以便更容易看清 Visual Studio 创建的内容。我们有一个名为 `ParamsModule` 的类，它实现了 `IHttpModule` 接口，并为 `HttpApplication.LogRequest` 事件注册了一个空处理程序方法。从这个起点开始，实现我们简单安全模块所需的功能就很简单了。你可以在清单 14-4 中看到我们所做的更改。

**清单 14-4.** 实现 `ParamsModule` 类的功能

```
using System;
using System.Web;

namespace Events {
    public class ParamsModule : IHttpModule {

        public void Init(HttpApplication app) {

            app.PostAuthenticateRequest += (src, args) => {
                if (app.Request.Url.LocalPath == "/Params.aspx" &&
                        !app.User.Identity.IsAuthenticated) {
                    app.Context.AddError(new UnauthorizedAccessException());
                }
            };
        }

        public void Dispose() {
        }
    }
}
```

我们使用 lambda 表达式为 `PostAuthenticateRequest` 事件创建了一个处理程序。请注意，我们必须通过传递给 `Init` 方法的 `HttpApplication` 实例来访问上下文对象。（我们使用 lambda 表达式是为了多样化。我们发现对于像这样的简单事件处理程序，代码更易读，但你可以使用常规方法，我们将在下一个示例中演示。）

**提示** 请注意，我们更改了传递给 `Init` 方法的参数名称。我们喜欢在上下文对象变量的命名上保持合理的一致性，例如 `HttpApplication` 实例通常命名为 `app`，`HttpContext` 对象称为 `context`，而 `HttpRequest` 和 `HttpResponse` 对象分别称为 `request` 和 `response`。

### 注册模块

ASP.NET 框架不会自动发现我们的模块类，因此我们必须提供类的详细信息，使其成为生命周期的一部分。我们通过 `Web.config` 文件来实现这一点，你可以在清单 14-5 中看到我们添加的元素。

**清单 14-5.** 在 `Web.config` 文件中注册模块

```
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>

  <system.webServer>
    <modules>
      <add name="ParamsProtection" type="Events.ParamsModule"/>
    </modules>
  </system.webServer>

</configuration>
```

**提示** 该清单显示了适用于最常见的 IIS 和 IIS Express 配置的注册元素。你可以在 `http://msdn.microsoft.com/en-us/library/46c5ddfy(v=vs.100).aspx` 上查看如何为其他 IIS 配置注册模块。

处理请求的责任属于应用程序服务器，我们使用 `system.webServer` 元素对其进行配置。`modules` 元素包含用于管理模块类的指令，我们使用 `add` 元素来注册模块。`modules/add` 元素的属性包括 `name`（定义我们引用模块的名称）和 `type`（指定模块类的完全限定名称）。在清单 14-5 中，我们为 `ParamsModule` 类指定了名称 `ParamsProtection`。

**提示** 你还可以使用 `clear` 元素移除所有内置模块，使用 `remove` 元素移除单个模块。我们将在第 27 章中解释这种配置集合的工作方式。

我们可以通过启动应用程序并请求 `Params.aspx` Web 窗体来测试我们的模块。我们会看到与授权检查位于全局应用程序类时相同的错误消息。

### 创建模块项目

保护特定的 Web 窗体（无论多么薄弱）是单个应用程序特有的功能。我们的其他功能——请求计时和日志记录——则更为通用，可以在多个项目中使用。在本节中，我们将在单独的项目中创建模块，以便打包并重复使用。这使我们能够演示模块的一个关键优势以及一些用于注册它们的便捷功能。

#### 创建 Visual Studio 项目

我们将从创建一个名为 `CommonModules` 的新项目开始。我们不想在多个 Visual Studio 窗口之间来回切换，因此我们将向 Visual Studio 为 `Events` 项目创建的解决方案中添加另一个项目。（解决方案是一个或多个项目的容器，Visual Studio 通常默认创建它们——每个项目都是独立的，但解决方案允许我们同时处理它们。）

从 Visual Studio 的 `File` 菜单中选择 `Add` → `New Project`，你将看到 `Add New Project` 对话框，其中包含常见的项目模板。模块只是 C# 类，我们使用 `Class Library` 项目来创建它们，你可以在 `Installed` → `Visual C#` → `Windows` 类别中找到它。选择该模板，在 `Name` 字段中输入 `CommonModules`，然后单击 `OK` 按钮创建新项目。

**提示** 调试器运行时，你将无法添加新项目——菜单项将不会显示。停止调试器后，菜单项将出现。

我们需要将 `System.Web` 程序集添加到 `CommonModules` 项目中，以便能够访问 `IHttpModule` 接口和上下文对象。右键单击解决方案资源管理器中的 `CommonModules` 条目，然后从弹出菜单中选择 `Add Reference`。找到 `System.Web` 程序集（你可以在 `Assemblies` → `Framework` 部分找到它），并勾选其旁边的复选框，如图 14-1 所示。

![9781430242543_Fig14-01.jpg](img/9781430242543_Fig14-01.jpg)

图 14-1. 添加 `System.Web` 程序集。



Web Assembly

点击`OK`按钮关闭对话框，并将程序集引用添加到项目中。现在解决方案中有两个项目，我们需要告诉 Visual Studio 在运行调试器时启动哪个项目。在`Solution Explorer`中右键点击`Events`项目，然后从弹出菜单中选择`Set As StartUp Project`。

Visual Studio 会向新的类库项目添加一个名为`Class1.cs`的类文件。我们不会使用这个文件，因此在`Solution Explorer`窗口中右键点击该文件条目，然后从弹出菜单中选择`Delete`。

### 创建模块

我们将把每个模块创建在各自的类文件中。在`Solution Explorer`中右键点击`CommonModules`项目，然后从弹出菜单中选择`Add` ![arrow](img/arrow.jpg) `Class`。将名称设置为`LogModule.cs`，点击`Add`按钮创建文件，并将内容修改为与清单 14-6 一致。

***清单 14-6***。在`LogModule.cs`文件中创建模块类

```
using System;
using System.Web;

namespace CommonModules {
    public class LogModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.LogRequest += HandleEvent;
        }

        public void Dispose() {
            // nothing to do
        }

        protected void HandleEvent(object src, EventArgs args) {
            HttpApplication app = src as HttpApplication;
            System.Diagnostics.Debug.WriteLine(
                string.Format("Request for {0} - code {1}",
                    app.Request.RawUrl, app.Response.StatusCode));
        }
    }
}
```

我们定义了一个实现`IHttpModule`接口的类，并使用`Init`方法为`LogRequest`事件注册了一个处理程序方法。事件处理程序方法包含与第 13 章中相同的代码，用于写入已处理请求的详细信息，以便在 Visual Studio 的`Output`窗口中查看。对于最后一个模块，我们在`CommonModules`项目中添加了一个名为`TimerModule.cs`的类文件。你可以在清单 14-7 中查看此文件的内容。

***清单 14-7***。`TimerModule.cs`文件的内容

```
using System;
using System.Web;

namespace CommonModules {
    public class TimerModule : IHttpModule {
        private DateTime startTime;

        public void Init(HttpApplication app) {
            app.BeginRequest += HandleEvent;
            app.EndRequest += HandleEvent;
        }

        private void HandleEvent(object src, EventArgs args) {
            HttpApplication app = src as HttpApplication;
            switch (app.Context.CurrentNotification) {
                case RequestNotification.BeginRequest:
                    startTime = app.Context.Timestamp;
                    break;
                case RequestNotification.EndRequest:
                    double elapsed = DateTime.Now.Subtract(startTime).TotalMilliseconds;
                    System.Diagnostics.Debug.WriteLine(
                        string.Format("Duration: {0} {1}ms",
                            app.Request.RawUrl, elapsed));
                    break;
            }
        }

        public void Dispose() {
            // nothing to do
        }
    }
}
```

此模块通过使用`HttpContext.TimeStamp`属性并处理`BeginRequest`和`EndRequest`事件来确定请求处理所花费的时间，就像我们在全局应用程序类中实现此功能时一样。在此示例中，我们使用了`HttpContext.CurrentNotification`属性来演示模块可以使用与第 13 章中相同的技术，用同一个处理程序处理多个事件。

### 注册模块

我们可以在`Events`项目的`Web.config`文件中注册这些模块，但我们不喜欢这种方法——我们更喜欢自包含的功能单元，并且不喜欢将元素添加到某个项目的`Web.config`文件中来使用其他项目中的类。

相反，我们将使用一种技术，让我们的模块自动向 ASP.NET Framework 注册，而无需配置条目。从版本 4 开始，ASP.NET Framework 支持一项功能，你可以在全局应用程序类的`Application_Start`方法被调用之前指定要执行的代码。

我们需要创建一个包含要执行语句的类——为此，我们在`CommonModules`项目中添加了一个名为`ModuleRegistration.cs`的类文件，你可以在清单 14-8 中查看其内容。

***清单 14-8***。`CommonModules`项目中`ModuleRegistration.cs`文件的内容

```
using System;
using System.Web;

[assembly: PreApplicationStartMethod(
    typeof(CommonModules.ModuleRegistration), "RegisterModules")]

namespace CommonModules {
     
    public class ModuleRegistration {

        public static void RegisterModules() {
            Type[] moduleTypes = {
                typeof(CommonModules.TimerModule),
                typeof(CommonModules.LogModule)
            };

            foreach (Type t in moduleTypes) {
                HttpApplication.RegisterModule(t);
            }
        }
    }
}
```

我们在此文件中应用的`PreApplicationStartMethod`程序集属性告诉 ASP.NET Framework 在应用程序启动时调用`ModuleRegistration`类中的`RegisterModules`方法——指定的方法必须是`public`和`static`。

在`RegisterModules`类内部，我们调用静态的`HttpApplication.RegisterModule`方法来注册我们创建的模块。这会产生自动将我们的模块设置到任何添加了`CommonModules`程序集的 ASP.NET Framework 项目中的效果——完全无需向`Web.config`文件添加元素。

最后一步是将`CommonModules`项目创建的程序集导入到`Events`项目中。在`Solution Explorer`中右键点击`Events`项目，然后从弹出菜单中选择`Add Reference`。点击`Solution`类别，找到`CommonModules`条目。勾选复选框，如图 14-2 所示，然后点击`OK`按钮关闭对话框并添加引用。

![9781430242543_Fig14-02.jpg](img/9781430242543_Fig14-02.jpg)

图 14-2。向 Events 项目添加引用

要测试模块是否正常工作，启动应用程序并导航到`Default.aspx`和`Params.aspx` Web 窗体文件。在 Visual Studio 的`Output`窗口中，你将看到类似以下内容：

```
Request for /Default.aspx - code 200
Duration: /Default.aspx 16.0107ms
Request for /Params.aspx - code 500
Duration: /Params.aspx 2.0013ms
```

### 使用模块事件

模块不必孤立存在，我们可以通过使用事件暴露功能来避免重复代码——这允许我们创建基于其他模块功能构建的模块。在接下来的章节中，我们将向你展示如何向模块添加事件，以及如何定位该模块并为事件注册处理程序。

#### 定义模块事件

我们将创建一个新模块，用于记录处理请求的平均时间。这需要我们测量每个单独请求所花费的时间——我们不想在新模块中执行此操作，因为我们在`TimerModule`类中已经拥有该功能。在清单 14-9 中，你可以看到我们如何向`TimerModule`添加了一个事件。



### 排版后的内容

修改`CommonModules`项目中的`TimerModule.cs`文件，使模块发布其计时数据。

***清单 14-9***. 在`CommonModules`项目的`TimerModule.cs`文件中添加事件

```csharp
using System;
using System.Web;

namespace CommonModules {
    public class TimerEventArgs : EventArgs {
        public double Duration { get; set; }
    }

    public class TimerModule : IHttpModule {
        private DateTime startTime;
        public event EventHandler<TimerEventArgs> RequestTimed;

        public void Init(HttpApplication app) {
            app.BeginRequest += HandleEvent;
            app.EndRequest += HandleEvent;
        }

        private void HandleEvent(object src, EventArgs args) {
            HttpApplication app = src as HttpApplication;
            switch (app.Context.CurrentNotification) {
                case RequestNotification.BeginRequest:
                    startTime = app.Context.Timestamp;
                    break;
                case RequestNotification.EndRequest:
                    double elapsed = DateTime.Now.Subtract(startTime).TotalMilliseconds;
                    System.Diagnostics.Debug.WriteLine(
                      string.Format("Duration: {0} {1}ms", app.Request.RawUrl, elapsed));
                    if (RequestTimed != null) {
                        RequestTimed(this, new TimerEventArgs { Duration = elapsed });
                    }
                    break;
            }
        }

        public void Dispose() {
            // nothing to do
        }
    }
}
```

我们定义了一个名为`RequestTimed`的事件，它向处理程序发送一个`TimerEventArgs`对象——该对象定义了一个名为`Duration`的`double`属性，用于提供对计时信息的访问。

### 处理模块事件

我们在`Events`项目中添加了一个名为`AverageTimeModule.cs`的新类文件，并用它来定义将跟踪平均请求时间的模块。在清单 14-10 中，您可以看到我们如何实现该模块。

***清单 14-10***. `AverageTimeModule`类

```csharp
using System.Web;
using CommonModules;

namespace Events {
    public class AverageTimeModule : IHttpModule {
        private static double totalTime;
        private static int requestCount;
        private static object lockObject = new object();

        public void Init(HttpApplication app) {
            for (int i = 0; i < app.Modules.Count; i++ ) {
                if (app.Modules[i] is TimerModule) {
                    (app.Modules[i] as TimerModule).RequestTimed += (src, args) => {
                        addNewDataPoint(args.Duration);
                    };
                    break;
                }
            }
        }

        private void addNewDataPoint(double duration) {
            lock (lockObject) {
                double ave = (totalTime += duration) / (++requestCount);
                System.Diagnostics.Debug.WriteLine(
                    string.Format("Average request duration: {0:F2}ms", ave));
            }
        }

        public void Dispose() {
            // nothing to do
        }
    }
}
```

这是一个简短的类文件，但有几件事需要注意。请记住，ASP.NET Framework 可能会创建多个`HttpApplication`对象来处理请求，每个对象都会有一个发出`RequestTimed`事件的`TimerModule`和一个处理这些事件的`AverageTimeModule`。我们希望汇总所有计时信息，而不仅仅是来自单个`HttpApplication`实例及其模块产生的信息。

我们通过将`totalTime`和`requestCount`变量设为`static`，确保了`AverageTimeModule`类的所有实例共享相同的数据值。

我们希望确保不会同时从两个处理程序实例更新这些变量，因此我们在`addNewDataPoint`方法中使用了`lock`语句，并使用一个`static`对象作为锁定引用（这是必需的，以确保模块类的所有实例使用相同的引用进行锁定）。

![image](img/sq.jpg) **警告** 任何通过`lock`块或其他同步原语强制请求处理的代码都会严重降低 Web 应用程序的性能，不应在实际项目中使用。有一些技术可以在不牺牲吞吐量的情况下确保数据完整性，但这些技术需要详细探索与 ASP.NET 不直接相关的并行编程概念。有关详细信息，请参阅 Adam 的《Pro .NET Parallel Programming in C#》一书，同样由 Apress 出版。

### 定位另一个模块

确保汇总所有数据很重要，但就本章而言，我们最感兴趣的是一个模块如何定位另一个模块，以便注册事件处理程序。模块可以通过`HttpApplication`类定义的`Modules`属性来发现。该属性返回一个`HttpModulesCollection`对象，该对象是向 ASP.NET Framework 注册的`IHttpModule`实现的只读集合。您可以在表 14-2 中看到`HttpModulesCollection`类定义的属性。

表 14-2. `HttpModulesCollection`类定义的属性

| 名称 | 描述 |
| --- | --- |
| `AllKeys` | 返回一个字符串数组，包含所有已注册模块的名称。 |
| `Count` | 返回已注册模块的数量。 |

除了这些属性之外，`HttpModulesCollection`类还定义了数组样式的索引器，允许您按名称或按集合中的索引从集合中检索`IHttpModule`对象。我们通过检查`HttpModulesCollection`中包含的每个`IHttpModule`实现的类型来定位我们正在寻找的模块：

```csharp
...
public void Init(HttpApplication app) {
    for (int i = 0; i < app.Modules.Count; i++ ) {
        if (app.Modules[i] is TimerModule) {
            (app.Modules[i] as TimerModule).RequestTimed += (src, args) => {
                addNewDataPoint(args.Duration);
            };
            break;
        }
    }
}
...
```

我们依次检查每个模块，对于`TimerModule`的实例，我们使用 lambda 表达式为`RequestTimed`事件注册一个处理程序。`HttpModulesCollection`类实际上旨在允许您按名称定位模块，但在此示例中这不是一个选项——我们将在本章后面解释原因。

![image](img/sq.jpg) **提示** 您不必担心注册模块的顺序。所有模块在调用`Init`方法之前都已实例化，因此每个模块在执行其`Init`方法时都能找到所有其他模块。

我们必须注册新模块，然后 ASP.NET Framework 才能使用它。您可以在清单 14-11 中看到我们对`Events`项目中的`Web.config`文件所做的添加。

***清单 14-11***. 在`Web.config`文件中注册`AverageTime`模块

```xml
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>

  <system.webServer>
    <modules>
      <add name="ParamsProtection" type="Events.ParamsModule"/>
      <add name="AverageTime" type="Events.AverageTimeModule"/>
    </modules>
  </system.webServer>
</configuration>
```


```xml
<configuration>
  ...
</configuration>
```

通过这一添加，我们可以在 Visual Studio 的 `Output` 窗口中看到处理请求所花费时间的运行平均值，如下所示：

```
Request for /ListModules.aspx - code 200 Duration: /ListModules.aspx 273.182ms Average request duration: 273.18ms
Request for /Params.aspx - code 500 Duration: /Params.aspx 2.0014ms Average request duration: 137.59ms
```

### 按名称定位模块

在前面的示例中，我们通过搜索所有已注册模块并检查其类型来找到所需的模块。还有一种更简单的方法——我们可以通过模块注册时使用的名称来定位它们。为了演示其工作原理（并为后续要展示的其他功能做铺垫），我们在 `AverageTimeModule` 类中添加了一个事件，如清单 14-12 所示。

***清单 14-12***。在 `AverageTimeModule.cs` 文件的 `AverageTimeModule` 类中添加事件

```csharp
using System;
using System.Web;
using CommonModules;

namespace Events {
    public class AverageTimeEventArgs : EventArgs {
        public double AverageTime { get; set; }
    }

    public class AverageTimeModule : IHttpModule {
        private static double totalTime;
        private static int requestCount;
        private static object lockObject = new object();
        public event EventHandler<AverageTimeEventArgs> NewAverage;

        public void Init(HttpApplication app) {
            for (int i = 0; i < app.Modules.Count; i++ ) {
                if (app.Modules[i] is TimerModule) {
                    (app.Modules[i] as TimerModule).RequestTimed += (src, args) => {
                        addNewDataPoint(args.Duration);
                    };
                    break;
                }
            }
        }

        private void addNewDataPoint(double duration) {
            lock (lockObject) {
                double ave = (totalTime += duration) / (++requestCount);
                System.Diagnostics.Debug.WriteLine(
                    string.Format("Average request duration: {0:F2}ms", ave));
                if (NewAverage != null) {
                    NewAverage(this, new AverageTimeEventArgs { AverageTime = ave });
                }
            }
        }

        public void Dispose() {
            // 无需执行任何操作
        }
    }
}
```

我们定义了一个名为 `NewAverage` 的事件，它会向处理程序发送一个包含最新数据的 `AverageTimeEventArgs` 对象。在清单 14-13 中，你可以看到我们如何修改了 `Global.asax.cs` 文件，在 `Init` 方法中定位模块，并为新事件设置处理程序。我们使用了数组样式的索引器来定位以名称 `AverageTime` 注册的模块。

***清单 14-13***。在 `Global.asax.cs` 文件中处理模块事件

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }

        public override void Init() {
            IHttpModule mod = Modules["AverageTime"];
            if (mod is AverageTimeModule) {
                ((AverageTimeModule)mod).NewAverage += (src, args) => {
                    Response.Write(string.Format("<h3>Ave time: {0:F2}ms</h3>",
                        args.AverageTime));
                };
            }
        }
    }
}
```

![image](img/sq.jpg) **注意** 我们不能使用这种技术来定位 `CommonModules` 项目中的模块，因为当我们使用自动技术注册模块时，ASP.NET 框架会为我们生成一个极其冗长的名称——你可以在本章后面看到这类名称。请像之前演示的那样，按类型定位自动注册的模块。

我们仍然会检查获取到的对象的类型——它可能是 `null`，这意味着没有该名称的模块；也可能是与我们预期不同的类型，这表明我们的代码与 `Web.config` 文件不同步。如果我们确实获取到了预期的类型，我们会使用 lambda 表达式来处理该事件。

![image](img/sq.jpg) **提示** 在所有模块对象创建完毕且每个模块的 `Init` 方法被调用之后，`HttpApplication.Init` 方法才会被调用，这为设置事件处理程序提供了绝佳时机——模块已准备好开始处理请求生命周期事件，但 `BeginEvent` 尚未发送。在实现 `Init` 方法时，请务必使用 `override` 关键字；否则，你的代码将不会被调用。

我们添加到全局应用程序类中的代码，会在每个请求的响应中插入一个 `h3` 元素，用于报告平均时间，如图 14-3 所示。表中没有行，因为本章我们未使用 `EventCollection` 类来记录生命周期事件。

![9781430242543_Fig14-03.jpg](img/9781430242543_Fig14-03.jpg)

图 14-3。在每个响应中添加平均请求处理时间的详细信息

你可以在模块内部使用相同的技术。我们使用全局应用程序类，是因为我们想演示一种*无法*在模块中实现的替代方法。在清单 14-14 中，你可以看到我们如何为 `AverageTimeModule` 类定义的 `NewAverage` 事件定义了一个声明式处理程序。

***清单 14-14***。为模块事件定义声明式处理程序

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
            Application["message"] = "Application Events";
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }

        public void AverageTime_NewAverage(object src, AverageTimeEventArgs args) {
            Response.Write(string.Format("<h3>Ave time: {0:F2}ms</h3>",
                args.AverageTime));
        }
    }
}
```

我们创建声明式事件处理程序的方式与生命周期事件相同，只是方法名由三部分拼接而成：`Web.config` 文件中用于注册模块的 `name` 属性值、下划线以及事件名称。

### 使用内置模块

在第 13 章开头，我们创建了一个新的全局应用程序类，并告诉你默认代码包含三种方法。作为提醒，以下是 Visual Studio 创建的代码：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Security;
using System.Web.SessionState;

namespace Events {
    public class Global : System.Web.
```


```csharp
HttpApplication {
    protected void Application_Start(object sender, EventArgs e) {}
    protected void Session_Start(object sender, EventArgs e) {}
    protected void Application_BeginRequest(object sender, EventArgs e) {}
    protected void Application_AuthenticateRequest(object sender, EventArgs e) {}
    protected void Application_Error(object sender, EventArgs e) {}
    protected void Session_End(object sender, EventArgs e) {}
    protected void Application_End(object sender, EventArgs e) {}
}
```

既然我们已经解释了如何为模块定义的事件创建声明式处理程序，那么您可以看到，我们在第 13 章中未作解释的两个方法——`Session_Start`和`Session_End`，正是名为`Session`的注册模块所定义的`Start`和`End`事件的处理程序。

ASP.NET Framework 包含许多由微软提供的模块，这些模块提供了处理请求的功能。我们可以使用`HttpApplication.Modules`属性获取这些模块的详细信息。为此，我们在项目中添加了一个名为`ListModules.aspx`的新 Web 窗体，如清单 14-15 所示。

***清单 14-15***。`ListModules.aspx.cs`代码隐藏类的内容

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace Events {
    public class ModuleDescription {
        public string Name { get; set; }
        public string TypeName { get; set; }
    }

    public partial class ListModules : System.Web.UI.Page {
        public IEnumerable<ModuleDescription> GetModules() {
            HttpModuleCollection modules = Context.ApplicationInstance.Modules;
            foreach (string key in modules.AllKeys.OrderBy(x => x)) {
                yield return new ModuleDescription {
                    Name = key,
                    TypeName = modules[key].GetType().ToString()
                };
            }
        }
    }
}
```

我们的代码隐藏类定义了一个`ListModules`方法，我们将从 Web 窗体中的代码块调用该方法。此方法的目标是生成一个对象集合，用于描述已注册到`HttpApplication`对象的模块。

要从 Web 窗体代码隐藏类中获取`HttpApplication`实例，我们使用`Context.ApplicationInstance`属性。一旦获得`HttpApplication`对象，我们调用`Modules`属性来获取一个`HttpModulesCollection`对象——这是一个简单的集合，它按照模块注册时的名称（即`Web.config`文件中`modules/add`元素的`name`属性值）来存储模块类。

在清单 14-15 中，您可以看到我们使用`AllKeys`属性获取名称集合，并利用它（以及一些 LINQ 查询）生成一系列`ModuleDescription`对象，这些对象作为`GetModules`方法的结果返回。每个`ModuleDescription`对象包含模块注册时的名称以及`IHttpModule`实现类的类型。在清单 14-16 中，您可以看到`ListModules.aspx`文件的内容，该文件使用`Repeater`控件来显示模块的详细信息。

***清单 14-16***。`ListModules.aspx`文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="ListModules.aspx.cs"
    Inherits="Events.ListModules" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        th, td { border-bottom: thin solid black; text-align: left;
            padding: 3px;}
        td span { display: inline-block; text-overflow: ellipsis;
            overflow: hidden; white-space:nowrap; width: 300px;}
        table { border-collapse: collapse;}
    </style>
</head>
<body>
    <div>
        <table>
            <tr><th>名称</th><th>类型</th></tr>
            <asp:Repeater ID="Repeater1" ItemType="Events.ModuleDescription"
                SelectMethod="GetModules" runat="server">
                <ItemTemplate>
                    <tr>
                        <td><span><%#: Item.Name %></span></td>
                        <td><%#: Item.TypeName %></td>
                    </tr>
                </ItemTemplate>
            </asp:Repeater>
        </table>
    </div>
</body>
</html>
```

如果您启动应用程序并导航到`ListModules.aspx` Web 窗体，您将看到已注册模块的列表，如图 14-4 所示。

![9781430242543_Fig14-04.jpg](img/9781430242543_Fig14-04.jpg)

图 14-4。显示 ASP.NET Framework 应用程序中注册的模块列表

我们的 Web 窗体显示了每个模块的名称和类型。前三个模块的名称被截断了，因为它们太长——这些是 ASP.NET Framework 为自动注册的模块生成的名称。例如，以下是为我们的`LogModule`类生成的完整名称：

```
__DynamicModule_CommonModules.LogModule, CommonModules, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null_602f9111-0495-4382-917f-90d4ffb250d4
```

生成的名称包含模块类所在程序集的详细信息，这对于唯一标识类很有用，但在尝试按名称定位模块时却无法使用（这就是我们向您展示如何按类型在`CommonModules`项目中定位模块的原因）。其中两个长名称属于我们的`CommonModules`类，第三个则支持我们在第 5 章中描述的 Visual Studio 页面检查器功能。

我们目前不关心这三个模块——我们感兴趣的是其他模块。这些细节从图中可能难以阅读，因此我们在表 14-3 中列出了每个内置模块，以及类类型、模块用途和它定义的事件。

表 14-3。ASP.NET Framework 应用程序中的模块

| 名称 | 类型 |
| --- | --- |
| `AnonymousIdentification` | 该模块由`System.Web.Security.AnonymousIdentificationModule`类实现，负责唯一标识请求，以便即使未对用户进行身份验证，也能使用用户配置文件等功能（参见第 18 章）。定义了`Creating`事件，该事件提供了覆盖标识的机会。`Creating`事件将`AnonymousIdentificationEventArgs`类的实例发送给事件处理程序。 |
| `DefaultAuthentication` | 该模块由`System.Web.Security.DefaultAuthenticationModule`类实现，负责确保如果其他身份验证模块尚未设置`HttpContext`对象的`User`属性，则将其设置为实现`IPrincipal`接口的对象。我们在第 13 章中解释了`HttpContext`类，并在第 25 章和第 26 章中描述了`IPrincipal`接口。此模块定义了`Authenticate`事件，该事件在模块设置`User`属性时触发，并将`DefaultAuthenticationEventArgs`类的实例发送给事件处理程序。 |
| `FileAuthorization` | 该模块由`System.Web.Security.` |



`FileAuthorizationModule`类，并确保在使用 Windows 身份验证时，用户有权访问请求所涉及的文件。我们在第 25 章中描述了 ASP.NET 身份验证，但本书不涉及 Windows 集成。

| | `FormsAuthentication` | 此模块由`System.Web.Security.FormsAuthenticationModule`类实现，并在使用表单身份验证时设置`HttpContext.User`属性的值。我们在第 25 章中解释了表单身份验证。此模块定义了`Authenticate`事件，允许您覆盖`User`属性的值。事件处理程序会收到一个`FormsAuthenticationEventArgs`对象。 |
| | `OutputCache` | 此模块由`System.Web.Caching.OutputCacheModule`类实现，负责缓存发送到浏览器的响应。我们在第 20 章中解释了 ASP.NET Framework 输出缓存功能的工作原理。此模块未定义任何事件。 |
| | `Profile` | 此模块由`System.Web.Profile.ProfileModule`类实现，负责将用户配置文件数据与请求关联。（有关配置文件数据的详细信息，请参见第 18 章）。当匿名用户登录时，会触发`MigrateAnonymous`事件，并向处理程序发送一个`ProfileMigrateEventArgs`对象。当配置文件数据与请求关联时，会触发`Personalize`事件，并提供覆盖所使用数据的机会（处理程序会收到一个`ProfileEventArgs`对象）。 |
| | `RoleManager` | 此模块由`System.Web.Security.RoleManagerModule`类实现，负责将分配给用户的角色详细信息分配给请求。我们在第 25 章中解释了角色。此模块定义了`GetRoles`事件，允许您覆盖与请求关联的角色信息。事件处理程序会收到一个`RoleManagerEventArgs`对象。 |
| | `ScriptModule-4.0` | 此模块由`System.Web.Handlers.ScriptModule`类实现，负责支持 Ajax 请求，我们在第 4 部分中对此进行了解释。未定义任何事件。 |
| | `ServiceModel-4.0` | 此模块由`System.ServiceModel.Activation.ServiceHttpModule`类实现。此模块用于激活 ASP.NET Web 服务——我们不介绍此 Web 服务模型，因为我们更喜欢新的 Web API 功能，我们在第 4 部分中对此进行了描述。 |
| | `Session` | 此模块由`System.Web.SessionState.SessionStateModule`类实现，负责将会话数据与请求关联。当新会话启动时，会触发`Start`事件；当事件过期时，会触发`End`事件。这两个事件都会向处理程序发送标准的`EventArgs`对象。 |
| | `UrlAuthorization` | 此模块由`System.Web.Security.UrlAuthorizationModule`类实现，确保用户有权访问他们请求的 Web Forms。我们在第 25 章中描述了授权系统。此模块未定义任何事件。 |
| | `UrlMappingsModule` | 此模块由`System.Web.UrlMappingsModule`类实现，负责实现 URL 映射功能，我们在第 22 章中对此进行了描述。未定义任何事件。 |
| | `UrlRoutingModule-4.0` | 此模块由`System.Web.Routing.UrlRoutingModule`类实现，负责实现 URL 路由功能，我们在第 23 章和第 24 章中对此进行了描述。未定义任何事件。 |
| | `WindowsAuthentication` | 此模块由`System.Web.Security.WindowsAuthenticationModule`类实现，负责在使用 Windows 身份验证时设置`HttpContext.User`属性的值。此模块定义了`Authenticate`事件，允许您覆盖与请求关联的身份。事件处理程序会收到一个`WindowsAuthenticationEventArgs`对象。 |

![image](img/sq.jpg) **提示** 我们建议您亲自运行示例，因为 ASP.NET Framework 的更新可能导致模块集合与我们在此处展示的不同。

回到全局应用程序类，您可以看到`Session`模块由`SessionStateModule`类实现，该类定义了`Start`和`End`事件，反映了每个请求会话状态的建立和拆除。我们在第 18 章中详细解释了会话状态功能。

### 综合运用

为了结束本章，我们将创建一个更复杂的模块，向您展示如何整合我们向您展示的不同技术。模块的强大之处在于，您可以在请求处理过程中的任何点插入自定义逻辑。使用模块可以做到的事情，在 ASP.NET Framework 的其他地方也都可以做到，但我们喜欢模块的自包含和可重用性，并且我们喜欢使用它们来执行跨越我们正在构建的应用程序功能的功能。

在本节中，我们将创建一个模块，该模块根据请求中提供的信息设置区域性信息。这将覆盖应用程序服务器的默认区域性，并正确设置货币和日期（以及其他内容）的格式。

为了进行测试，我们在`Events`文件夹中添加了一个名为`Price.aspx`的新 Web Form。您可以在清单 14-17 中看到此文件的内容。

***清单 14-17***。`Price.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Price.aspx.cs" Inherits="Events.Price" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <p>Today's date is <%= DateTime.Now.ToShortDateString() %></p>
    <p>A new shirt costs <%= 20.ToString("C") %></p>
</body>
</html>
```

我们的测试服务器位于美国，这意味着当我们请求`Price.aspx`文件时，会看到以下输出：

```
Today's date is 1/8/2013
A new shirt costs $20.00
```

Adam 居住在英国，英国有自己的货币并使用不同的日期格式。我们的目标是检测浏览器提供的区域设置信息，以便 Adam 看到的数据能够根据他的位置进行格式化。为此，我们在`Events`文件夹中创建了一个名为`LocaleModule.cs`的新类。在清单 14-18 中，您可以看到我们如何定义解决区域设置问题的模块。

***清单 14-18***。`LocaleModule.cs`文件的内容

```
using System;
using System.Globalization;
using System.Threading;
using System.Web;

namespace Events {
    public class LocaleModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.BeginRequest += HandleEvent;
        }

        protected void HandleEvent(object src, EventArgs args) {
            string[] langs = ((HttpApplication)src).Request.UserLanguages;

            if (langs != null && langs.Length > 0 && langs[0] != null) {
                try {
                    Thread.CurrentThread.CurrentCulture = new CultureInfo(langs[0]);
                    //Thread.CurrentThread.CurrentCulture = new CultureInfo("en-GB");
                } catch {}
            }
        }

        public void Dispose() {
        }
    }
}
```

此模块处理`BeginRequest`事件，并使用`HttpRequest.UserLanguages`属性获取浏览器指定的语言集合。



### 文档排版

请求可以包含用户愿意接受的多种语言的详细信息，`UserLanguages` 属性会按偏好顺序返回这些语言。在本模块中，我们采用了一种非常简单的做法，即取第一个指定的语言，并尝试用它来设置请求的区域设置信息。

在清单 14-19 中，你可以看到我们如何在 `Web.config` 文件中注册该模块。

**清单 14-19**. 在 `Web.config` 文件中注册 `LocaleModule`

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
      <globalization culture="en-US" uiCulture="en-US"/>
    </system.web>

  <system.webServer>
    <modules>
      <add name="ParamsProtection" type="Events.ParamsModule"/>
      <add name="AverageTime" type="Events.AverageTimeModule"/>
      <add name="Locale" type="Events.LocaleModule"/>
    </modules>
  </system.webServer>
</configuration>
```

你可以通过启动应用程序并请求 `Price.aspx` Web 窗体来查看此模块的效果——但要看到变化，你可能需要更改操作系统和浏览器的区域设置偏好。如果你不想更改区域设置，仍然可以通过取消注释清单中模拟指定 `en-GB` 请求的语句来查看效果。以下是当从设置为 `en-GB` 区域设置的浏览器发出请求时的输出，显示了英国的正确日期格式和货币符号：

```
Today's date is 08/01/2013
A new shirt costs £20.00
```

### 总结

在本章中，我们向你展示了如何使用模块将功能从全局应用程序类中提取到独立且可重用的类中。我们向你展示了如何在 ASP.NET 项目内以及单独的项目中创建模块，以及注册模块的不同方式。我们解释了模块如何发出事件，以及为了注册处理程序方法而定位模块的不同方式。最后，我们向你展示了一个模块，它根据浏览器发送的 HTTP 标头提供的详细信息来设置请求的区域设置信息。在下一章中，我们将向你展示另一种自定义请求处理方式的方式：*处理程序*。

# 第 15 章

![image](img/frontdot.jpg)

# 处理程序

在第 14 章中，我们向你展示了如何使用模块来自定义请求的处理方式——它们可以查看标头、设置状态数据、验证用户，甚至向响应中添加数据片段。但生成响应的任务是*处理程序*的职责。生命周期事件、模块以及处理请求的所有准备工作，都是为了定位一个处理程序，将 HTTP 请求传递给它，并要求它生成响应。模块很有用——但繁重的工作是在处理程序中完成的。在本章中，我们将向你展示处理程序的工作原理，演示创建和使用处理程序的不同方式，并向你展示如何控制处理程序的选择和创建方式。

### 准备示例应用程序

对于本章，我们使用 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `Handlers` 的新 Visual Studio 项目。我们首先创建了一个名为 `Default.aspx` 的 Web 窗体，其内容见清单 15-1。

**清单 15-1**. `Default.aspx` Web 窗体的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Handlers.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        The time is <%: DateTime.Now.ToShortTimeString() %>
    </div>
    </form>
</body>
</html>
```

此 Web 窗体包含一个代码块，用于将当前时间插入到响应中。本章中我们不会大量使用 Web 窗体，因此我们没有对代码隐藏类进行任何更改。在解决方案资源管理器中右键单击 `Default.aspx` 文件，然后从弹出菜单中选择 `设为起始页`。

![image](img/sq.jpg) **注意** 如果你不将 `Default.aspx` Web 窗体设为起始页，你将看到与我们本章所示不同的结果。

不过，我们添加了一个全局应用程序类。你可以在清单 15-2 中看到 `Global.asax.cs` 代码隐藏类的内容。

**清单 15-2**. 全局应用程序类代码隐藏文件的内容

```
using System;

namespace Handlers {
    public class Global : System.Web.HttpApplication {

        public Global() {
            MapRequestHandler += HandleEvent;
            PostMapRequestHandler += HandleEvent;
            PreRequestHandlerExecute += HandleEvent;
            PostRequestHandlerExecute += HandleEvent;
        }

        private void HandleEvent(object sender, EventArgs e) {
            string eventType = Context.CurrentNotification.ToString();
            if (Context.IsPostNotification) {
                eventType = "Post" + eventType;
            }

            System.Diagnostics.Debug.WriteLine("Request Event: {0}",
                new[] { eventType });
        }
    }
}
```

我们设置了一个方法，用于处理与处理程序关系最密切的四个请求生命周期事件。如果你启动应用程序，浏览器将自动请求 `Default.aspx` Web 窗体，你将在 Visual Studio 的 `输出` 窗口中看到以下内容：

```
Request Event: MapRequestHandler
Request Event: PostMapRequestHandler
Request Event: PreExecuteRequestHandler
Request Event: PostExecuteRequestHandler
```

如果你看到其他事件，最可能的原因是你没有按照上述指示选择 `Default.aspx` 作为起始页。

### 理解处理程序

任何实现 `System.Web.IHttpHandler` 接口的类都可以作为传入 HTTP 请求的目标，而如何响应该请求的细节完全由处理程序实现决定。在表 15-1 中，我们描述了 `IHttpHandler` 接口定义的两个成员。

**表 15-1**. `IHttpHandler` 接口定义的成员

| 名称 | 描述 |
| --- | --- |
| `ProcessRequest(context)` | 当 ASP.NET 框架希望处理程序为请求生成响应时，会调用此方法。参数是一个 `HttpContext` 对象，它提供了对请求详细信息的访问。 |
| `IsReusable` | 此属性告诉 ASP.NET 框架该处理程序是否可用于处理更多请求。如果该属性返回 `false`，则 ASP.NET 框架将为每个请求创建新实例。在大多数情况下，返回 `true` 值并不意味着处理程序会被重用——我们稍后会对此进行更多说明。 |

处理程序通过传递给 `ProcessRequest` 方法的 `HttpContext` 对象来工作。`HttpContext` 对象通过 `HttpRequest` 对象提供有关请求的详细信息，并通过 `HttpResponse` 对象构建响应——这些是我们在第 13 章中描述并在整个 ASP.NET 框架中使用的相同上下文类的实例。

处理程序可以生成任何可以通过 HTTP 传输的响应，并且对如何生成该响应没有限制。ASP.



### ASP.NET 处理程序与模块

.NET 自带了一些内置处理程序，负责我们示例应用程序中一直依赖的核心功能：从 Web 窗体生成 HTML 响应的能力。处理程序所具备的灵活性，是 ASP.NET 框架能够支持不同风格 Web 应用程序开发的关键。例如，ASP.NET 能够同时支持 Web 窗体和 MVC 框架，这是因为每种风格都使用一组独立的处理程序来实现。核心 ASP.NET 平台专注于处理 HTTP 请求并在生命周期中进行编排，而将响应的生成工作交给处理程序。在本章中，我们将演示不同类型和风格的处理程序，并借此帮助您全面理解 ASP.NET 框架的实际工作原理。

### 模块与处理程序

模块和处理程序都是实现简单接口的类，它们操作相同的上下文对象，并参与请求生命周期。那么，当您想要自定义请求处理方式时，该如何选择使用哪一个呢？

答案相当简单。如果您想自定义现有 Web 应用程序框架（如 Web Forms）的响应处理方式，请使用模块。模块构建起来简单快捷。您可以在请求传递给处理程序之前使用模块来准备请求，*以及*在响应发送回客户端之前对生成的响应进行调整。

另一方面，如果您想创建一种新的 Web 应用程序栈，例如一种用于生成动态 HTML 的新文件格式或某种令人兴奋的 Web 服务，那么您应该使用处理程序。

换句话说，模块为处理程序准备请求，而处理程序为客户端生成响应。不要在模块中生成响应，也不要在处理程序中实现请求功能（如状态管理和安全性）。

### 处理程序与请求生命周期

在第 13 章中，我们向您介绍了请求生命周期事件，其中有四个事件与处理程序的工作方式相关。我们在表 15-2 中描述了这些事件（您可以在第 13 章中看到完整列表）。

表 15-2。与处理程序相关的请求生命周期事件

| 名称 | 描述 |
| --- | --- |
| `MapRequestHandler` / `PostMapRequestHandler` | 当 ASP.NET 框架想要为请求定位处理程序时，会触发 `MapRequestHandler`。除非处理程序的 `IsReusable` 属性返回 `true`（这种情况下可能会选择一个现有对象），否则将创建一个新的处理程序实例。一旦处理程序被选定，就会触发 `PostMapRequestHandler` 事件。 |
| `PreRequestHandlerExecute` / `PostRequestHandlerExecute` | 这些事件分别在调用处理程序的 `ProcessRequest` 方法之前和之后立即触发。 |

我们在第 13 章中从全局应用程序类和模块类的角度介绍了这些事件，但在本章中，我们需要从不同的视角来看待这些事件。

`MapRequestHandler` 和 `PostMapRequestHandler` 事件与生命周期中的其他事件对有所不同。通常，一对事件中的第一个事件是请求模块为 ASP.NET 框架提供服务，第二个事件则标志着该生命周期阶段已完成——例如，`AcquireRequestState` 事件是请求处理状态数据的模块将数据与请求关联起来，而 `PostAcquireRequestState` 事件则标志着所有处理第一个事件的模块都已响应完毕。

`MapRequestHandler` 事件并非邀请模块为请求提供处理程序——这是 ASP.NET 框架自行处理的任务，该事件告诉我们即将进行选择。我们将在本章后面展示 ASP.NET 框架如何选择处理程序，以及如何覆盖该选择。`PostMapRequestHandler` 事件标志着处理程序已被选定，这允许模块对处理程序的选择做出响应——我们稍后将向您展示模块和处理程序如何交互。在本章中，这些事件标志着处理程序类的实例化，或者如果处理程序的 `IsReusable` 属性返回 `true`（并且您处于处理程序被重用的场景中——我们稍后会提供更多细节），则重用现有实例。

处理程序对象的 `ProcessRequest` 方法在 `PreRequestHandlerExecute` 和 `PostRequestHandlerExecute` 事件之间被调用。模块可以利用这些事件作为在处理程序生成响应之前操作上下文对象的最后机会，以及作为处理程序完成后操作响应的第一个机会。您可以在图 15-1 中看到处理程序生命周期如何融入整体处理流程。

![9781430242543_Fig15-01.jpg](img/9781430242543_Fig15-01.jpg)

图 15-1。处理程序的生命周期

处理程序的生命周期与请求和模块的生命周期交织在一起。这看起来可能过于复杂，但它为处理程序和模块（或者全局应用程序类，如果您在那里定义了事件处理程序的话）之间提供了非常灵活的交互。当您看到一些处理程序示例及其使用方式时，所有这些都会变得更加清晰。

### 创建泛型处理程序

创建处理程序有两种方法，我们将从最简单的方法开始，即创建*泛型处理程序*。这种处理程序非常容易创建，但它有一些局限性，我们稍后会解释。

使用 `Generic Handler` 项模板向示例项目添加一个新项。泛型处理程序文件具有 `ASHX` 后缀，我们将新文件命名为 `Time.asxh`。泛型处理程序文件通过其代码隐藏类实现，但为了完整性，清单 15-3 显示了 `Time.ashx` 文件本身的内容（要查看此内容，请在 Visual Studio 解决方案资源管理器中右键单击 `Time.ashx` 项，然后从弹出菜单中选择 `View Markup`）。

***清单 15-3***。`Time.ashx` 文件的内容

```
<%@ WebHandler Language="C#" CodeBehind="Time.ashx.cs" Class="Handlers.Time" %>
```

`WebHandler` 指令指定该文件代表一个泛型处理程序，而 `Language`、`CodeBehind` 和 `Class` 属性与其他指令（如 `Page` 和 `Application`）具有相同的含义（详见第 12 章）。在清单 15-4 中，您可以看到当我们将泛型处理程序添加到项目时，Visual Studio 创建的 `Time.ashx.cs` 代码隐藏文件的初始内容。

***清单 15-4***。`Time.ashx.cs` 代码隐藏文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace Handlers {
    public class Time : IHttpHandler {
        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write("Hello World");
        }

        public bool IsReusable {
            get {
                return false;
            }
        }
    }
}
```

Visual Studio 创建的默认实现非常简单，但它强调了处理程序负责通过传递给 `ProcessRequest` 方法的 `HttpContext` 对象来配置请求的每个方面。默认实现通过使用 `ContentType` 属性和 `HttpResponse` 类定义的 `Write` 方法来生成一个简单的文本响应。

![image](images/sq.



**注意** 通用处理程序永远不会被重用——至少在包括 4.5 版本在内的所有 ASP.NET 发行版中都是如此。即使 `IsReusable` 属性返回 `true`，每次请求都会创建通用处理程序类的新实例。这是由负责管理通用处理程序的*处理程序工厂*导致的结果。在本章后面，我们将展示如何创建自己的自定义处理程序工厂，从而允许你实现自己的重用策略。

我们定位通用处理程序的方式与定位 Web Forms 相同——通过请求文件名（尽管我们可以使用 URL 路由功能来创建隐藏文件名的 URL，我们将在第 23 章和第 24 章中对此进行描述）。要测试列表中的处理程序，请启动应用程序并使用浏览器请求 `Time.ashx`，如图 15-2 所示。

![9781430242543_Fig15-02.jpg](img/9781430242543_Fig15-02.jpg)

图 15-2. 定位通用处理程序

来自浏览器的 HTTP 请求由 ASP.NET 框架接收，并经过请求处理生命周期，但是，与本书前面的示例不同，该请求并未映射到 Web Form 文件。相反，ASP.NET 框架知道 `ASHX` 文件扩展名是对通用处理程序的请求，并使用文件名选择我们的 `Time.ashx` 文件作为请求处理程序。

### 实现自定义行为

使用处理程序是一种权衡。我们失去了处理 Web Forms 的内置处理程序所带来的所有功能——这意味着不支持 HTML 标记、代码块、控件、母版页以及我们一直在使用的所有其他功能。

我们得到的是完全的自由——我们可以以任何方式响应请求，返回任何我们想要的内容，以任何我们想要的格式。例如，我们可以利用这种灵活性来创建 Web Forms 的完整替代方案——这正是微软在 MVC 框架中所做的（一些开源项目也通过这种方式实现了替代的 Web 应用程序方法论）。一个更常见的目标是使用处理程序来响应特定于应用程序的请求，而无需承担处理 Web Form 所带来的开销。

![image](img/sq.jpg) **注意** Web Forms 足够复杂且功能丰富，以至于它们拥有自己的生命周期，我们在第 16 章中对此进行了详细说明。在不引入这种复杂性及其带来的开销的情况下，为某些请求（尤其是返回原始数据的请求）生成响应可能很有吸引力——当我们想要响应 JSON 数据的 Ajax 请求时尤其如此。我们更倾向于使用新的 Web API 功能创建 JSON 服务，这将在第 4 部分中讨论，但你应该花时间阅读本章，因为示例的目的是演示请求处理程序，这是 ASP.NET 框架的重要组成部分。

添加到通用处理程序的默认代码并未利用通用处理程序提供的灵活性。在清单 15-5 中，你可以看到我们如何替换默认代码来创建一个处理程序，该处理程序以当前时间响应请求，并根据请求类型调整其数据格式。

***清单 15-5***. 在 `Time.ashx.cs` 文件中实现自定义通用处理程序

```
using System;
using System.Web;

namespace Handlers {
    public class Time : IHttpHandler {
        public void ProcessRequest(HttpContext context) {
            string time = DateTime.Now.ToShortTimeString();
            if (IsAjaxRequest(context.Request)) {
                context.Response.ContentType = "application/json";
                context.Response.Write(string.Format("{{\"time\": \"{0}\"}}", time));
            } else {
                context.Response.ContentType = "text/html";
                context.Response.Write(string.Format("<span>{0}</span>", time));
            }
        }

        private bool IsAjaxRequest(HttpRequest request) {
            return request.Headers["X-Requested-With"] == "XMLHttpRequest"
                || request["X-Requested-With"] == "XMLHttpRequest";
        }

        public bool IsReusable {
            get {
                return false;
            }
        }
    }
}
```

我们的处理程序定义了一个名为 `IsAjaxRequest` 的方法，该方法接收一个 `HttpRequest` 对象并判断它是否代表一个 Ajax 请求。我们通过查找是否存在值为 `XMLHttpRequest` 的 `X-Requested-With` 标头来实现这一点。此标头的存在表示这是一个 Ajax 请求——但我们还会检查请求中查询字符串、表单数据和 cookie 的组合数据值，因为一些较旧的 Ajax 实现不使用此标头，而是将 `X-Requested-With` 值设置在其他地方。

当调用 `ProcessRequest` 方法时，我们会根据请求类型定制响应类型。如果处理的是 Ajax 请求，则返回一个 JSON 响应，其中包含一个具有 `time` 属性的对象的描述。如果不是 Ajax 请求，则发送一段 HTML 片段。两种响应都包含相同的数据——服务器上的当前时间——但我们能够动态调整响应的格式。

![image](img/sq.jpg) **注意** 在此示例中，我们手动格式化 JSON 结果——我们如此喜欢 Web API 功能的原因之一就是它具有一些非常出色的自动格式化功能。详情请参见第 4 部分。

### 测试通用处理程序

我们可以像之前一样，通过启动应用程序并在浏览器中请求 `Time.ashx` 文件来测试该处理程序。当前时间会显示在浏览器中，并且通过使用浏览器的 F12 工具（我们在第 5 章中介绍过），我们能够看到生成的 HTTP 响应的详细信息：

```
HTTP/1.1 200 OK
Cache-Control: private
Content-Type: text/html; charset=utf-8
Vary: Accept-Encoding
Server: Microsoft-IIS/8.0
X-AspNet-Version: 4.0.30319
X-SourceFiles: =?UTF-8?B?QzpcVXNlcnNcYWRhbVxEb2N1bWVudHNcQm9va3NcUHJvIEFTUC5ORVQgNC41XFNvdXJjZSBDb2RlXENoYXB0ZXIgMTVcSGFuZGxlcnNcSGFuZGxlcnNcVGltZS5hc2h4?=
X-Powered-By: ASP.NET
Date: Thu, 10 Jan 2013 15:32:01 GMT
Content-Length: 18

<span>15:32</span>
```

我们已高亮显示了在通用处理程序中设置的响应部分——内容类型和响应正文。

![image](img/sq.jpg) **提示** `X-SourceFiles` 标头由调试器使用，对通用处理程序的工作方式没有任何影响。

在请求中检查 `X-Requested-With` 的组合数据查询字符串、表单和 cookie 值的一个好处是，它允许我们演示通用处理程序如何生成 JSON 响应，而无需编写任何 JavaScript Ajax 代码（我们将在本书的第 4 部分中介绍）。使用浏览器，请求 URL `http://localhost:10387/Time.ashx?X-Requested-With=XMLHttpRequest`，这会在查询字符串中添加处理程序 `IsAjaxRequest` 方法正在查找的短语。某些浏览器（如 Google Chrome）会在浏览器窗口中显示 JSON 数据，但 Internet Explorer 会提示你打开或保存来自处理程序的响应。打开文件将显示以下数据：

```
{"time": "15:32"}
```

使用 F12 工具，我们可以查看为 Ajax 请求生成的响应的完整详细信息，如下所示：

```
HTTP/1.1 200 OK
Cache-Control: private
Content-Type: application/json; charset=utf-8
Server: Microsoft-IIS/8.0
X-AspNet-Version: 4.0.30319
X-SourceFiles: =?UTF-8?B?QzpcVXNlcnNcYWRhbVxEb2N1bWVudHNcQm9va3NcUHJvIEFTUC5ORVQgNC41XFNvdXJjZSBDb2RlXENoYXB0ZXIgMTVcSGFuZGxlcnNcSGFuZGxlcnNcVGltZS5hc2h4?=
X-Powered-By: ASP.NET
```



### HTTP 响应与自定义处理程序

`NET Date: Thu, 10 Jan 2013 15:37:41 GMT Content-Length: 17 {"time": "15:32"}`

我们的示例相对简单，但您可以看到处理程序允许您以任何所需的方式响应 HTTP 请求。我们建议尽可能坚持使用内置的 ASP.NET Framework 功能，但当您需要为应用程序添加新的创新功能时，处理程序是一个很好的起点。

### 过早自定义和优化的危险

当您了解模块和处理程序等自定义功能时，很容易产生将它们应用于应用程序的冲动。您可能会告诉自己，需要避免标准 Web 表单处理的开销，或者确实需要避免 Web API 并创建自定义 Web 服务，以便从服务器硬件中榨取最大性能。

软件开发中最有害的两种行为是：在并非真正需要时自定义框架和优化代码。我们理解深入研究细节很有趣，但大多数应用程序使用标准功能就能运行得很好。编写自己的特殊处理程序所获得的边际性能提升，将被您本可用于编写用户会喜欢的功能、却花费在调试上的数周时间所抵消。我们特别不喜欢过早优化，因为它会产生难以阅读和管理的代码，并且常常在难以预测和测试的边缘情况下崩溃。

有时您确实需要优化或需要复杂的定制处理程序——但在那之前，请问问自己到底在做什么。如果您只是想通过一些有趣的探索性编码来让枯燥的项目变得生动，那么您真的应该找一份新工作。而如果您确实有真实的性能问题，硬件和云服务的竞争性定价意味着，购买更多容量来提升现有代码的吞吐量可能更便宜、更简单。

如果您确实走上了定制之路，那么请确保您有一个路线图。首先，测量当前实现的性能。其次，确保您清楚自己的目标。“让它更快”是行不通的——您需要具体的目标，例如“在 Y 硬件上每小时处理 10,000 个 X 类型的请求”，这样您就知道何时完成。最后，测试、测试、再测试。使用像 ASP.NET 这样的框架的内置功能的好处是，许多错误已经被发现并修复——而您自己的代码将不得不重复这一过程。确保在用户发现错误之前找到它们。

#### 创建自定义处理程序

通用处理程序快速而简单——您只需创建`ASHX`文件并编写生成响应的代码。这种简单性带来了一些限制：通用处理程序只能响应针对单个`ASHX`文件的 URL，并且我们无法选择处理程序将响应的 HTTP 动词（`GET`、`POST`等）。

如果我们愿意多做一点工作并创建一个*自定义处理程序*，就可以克服这些限制。自定义处理程序是一个实现`IHttpHandler`接口的 C# 类，我们使用`Web.config`文件对其进行配置。我们在`Web.config`中提供的配置信息允许我们指定处理程序可以为其生成响应的 HTTP 动词和 URL 类型。

#### 创建自定义处理程序

为了演示如何创建自定义处理程序，我们在示例项目中添加了一个名为`CustomHandler.cs`的新类文件，并使用它创建了一个实现`IHttpHandler`接口的类，如清单 15-6 所示。

***清单 15-6***。`CustomHandler.cs`文件的内容

```csharp
using System;
using System.Web;

namespace Handlers {
    public class CustomHandler : IHttpHandler {
        
        public void ProcessRequest(HttpContext context) {
            string time = DateTime.Now.ToShortTimeString();
            if (context.Request.CurrentExecutionFilePathExtension == ".json") {
                context.Response.ContentType = "application/json";
                context.Response.Write(string.Format("{{\"time\": \"{0}\"}}", time));
            } else {
                context.Response.ContentType = "text/html";
                context.Response.Write(string.Format("<span>{0}</span>", time));
            }
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

我们采用了与通用处理程序相同的基本方法，但根据 URL 中的文件扩展名来决定是用 JSON 还是文本数据响应请求，我们通过`HttpRequest.CurrentExecutionFilePathExtension`属性获取该扩展名。

我们将在第 22 章中讨论文件名及其与 URL 的关系，并在第 23 章和第 24 章中讨论 URL 路由功能时重新讨论该主题。对于本章，只需知道如果浏览器请求 URL `/Time.json`或`/Time.text`，那么`CurrentExecutionFilePathExtension`属性将返回`.json`或`.text`即可。

![image](img/sq.jpg) **注意**：默认情况下，自定义处理程序不会被重用——无论`IsReusable`属性返回什么值，都会创建一个新实例来响应每个请求。如果您想重用自定义处理程序对象，则需要创建一个自定义处理程序工厂——我们将在本章后面向您展示如何做到这一点（并解释为什么这并不总是一个好主意）。

#### 注册自定义处理程序

我们必须向`Web.config`文件添加元素，以便让 ASP.NET Framework 使用我们的自定义处理程序类来处理请求。在清单 15-7 中，您可以看到我们如何注册`CustomHandler`类。

***清单 15-7***。在`Web.config`文件中注册自定义处理程序

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>

  <system.webServer>
    <handlers>
      <add name="CustomJSON" path="*.json" verb="GET" type="Handlers.CustomHandler"/>
      <add name="CustomText" path="Time.text" verb="*" type="Handlers.CustomHandler"/>
    </handlers>
  </system.webServer>

</configuration>
```

我们在`handlers`元素中注册处理程序工厂，该元素定义在`system.webServer`元素内。`handlers`元素表示一个集合，因此我们使用`add`元素注册新的处理程序工厂，该元素定义了我们在表 15-3 中描述的属性。

表 15-3。`Handlers/Add`属性定义的属性

| 名称 | 描述 |
| --- | --- |
| `name` | 定义唯一标识处理程序的名称 |
| `path` | 指定处理程序可以处理的 URL 路径 |
| `verb` | 指定处理程序支持的 HTTP 动词。您可以使用星号（`"*"`）指定支持所有动词，指定支持单个动词（`"GET"`），或使用逗号分隔的值来支持多个动词（`"GET,POST"`）。使用逗号分隔的值时，请确保值之间不要有空格。 |
| `type` | 指定`IHttpHandler`或`IHttpHandlerFactory`实现类的类型。（我们将在本章后面描述`IHttpHandlerFactory`接口。） |

![image](img/sq.jpg) **提示**：还有一些与 IIS 和文件访问相关的附加属性。我们在本书中不使用它们，但您可以在`http://msdn.microsoft.com/en-us/library/ms691481(v=vs.90).aspx`获取详细信息。



从列表中可以看到，我们为`CustomHandler`类创建了两个配置条目。第一个条目注册了自定义处理程序，用于处理所有使用 GET 请求、请求 JSON 扩展名文件的 URL。第二个条目注册了相同的处理程序类，但用于使用任何 HTTP 动词（`GET`、`POST`、`DELETE`等）请求`Time.text`文件的请求。

要测试自定义处理程序，请启动应用程序并请求一个以`.json`结尾的 URL，例如`/Time.json`或`/Default.json`。只要 URL 以`.json`结尾，其余部分无关紧要。ASP.NET Framework 会将请求与自定义处理程序匹配，并生成 JSON 响应。现在请求`/Time.text`，您将看到纯文本响应。这次，URL 的其余部分确实重要——例如，如果您请求`Default.text`，则会看到 404 错误，这表明 ASP.NET Framework 无法找到处理程序来生成请求。

在注册自定义处理程序时，您可以尽可能通用或具体，并且可以创建任意数量的配置条目。这允许您创建能够以不同方式响应请求的处理程序，而不会被指定`ASHX`文件扩展名的 URL 所针对。

### 创建自定义处理程序工厂

为了完全的灵活性，我们需要创建一个*自定义处理程序工厂*，这是一个实现`IHttpHandlerFactory`接口的类，负责生成`IHttpHandler`对象来生成响应。处理程序工厂的配置方式与自定义处理程序相同，但它允许我们控制将生成响应的处理程序类的实例化。`IHttpFactory`接口定义了我们在表 15-4 中描述的方法。

表 15-4. `IHttpHandlerFactory`接口定义的成员

| 名称 | 描述 |
| --- | --- |
| `GetHandler(context, verb, url, path)` | 当 ASP.NET Framework 需要处理与工厂注册匹配的请求的处理程序时调用。 |
| `ReleaseHandler(handler)` | 在请求后调用，为工厂提供重用处理程序的机会。 |

当 ASP.NET Framework 需要处理程序来处理请求时，会调用`GetHandler`方法。单个工厂可以支持多种类型的处理程序，因此`GetHandler`方法会传递请求的详细信息。这种方式确保可以返回正确类型的处理程序。我们在表 15-5 中描述了`GetHandler`方法的每个参数。

表 15-5. `IHttpHandlerFactory.GetHandler`方法的参数

| 名称 | 描述 |
| --- | --- |
| `context` | 一个`HttpContext`对象，通过它可以获取有关请求和应用程序状态的信息 |
| `reqType` | 一个`string`，包含用于发出请求的 HTTP 动词（`GET`、`POST`等） |
| `url` | 一个`string`，包含请求的 URL |
| `path` | 一个`string`，结合了应用程序部署到的目录和请求的 URL。我们在第 22 章中解释了 ASP.NET Framework 如何处理路径和文件。 |

这些参数被传递给处理程序工厂，以帮助它决定如何实例化处理程序。您可能需要自定义处理程序工厂的原因有四个：

1.  您需要控制自定义处理程序类的实例化方式。
2.  您需要为同一请求类型在不同的自定义处理程序之间进行选择。
3.  您需要重用处理程序，而不是为每个请求创建一个新的处理程序。
4.  您需要在内置处理程序的功能基础上进行构建。

我们将在接下来的章节中演示前三个原因，并解释为什么在编写自己的处理程序工厂之前应该仔细考虑。

我们在本章末尾的*综合应用*部分演示最后一个原因。

#### 控制处理程序实例化

最简单的处理程序工厂是您为了控制自定义处理程序的实例化方式而创建的。我们见过的这类工厂的最佳示例是处理 Web 窗体文件请求的工厂——我们在第 12 章中描述的编译过程相当复杂，而响应具有`ASPX`扩展名的文件请求的处理程序工厂确保创建并编译一个`Page`类来处理响应。

![image](img/sq.jpg) **提示** 您可能已经猜到，用作编译后 Web 窗体（及其代码隐藏类）基类的`System.Web.UI.Page`类实现了`IHttpHandler`接口。Web 窗体请求的处理程序工厂是`PageHandlerFactory`类（也在`System.Web.UI`命名空间中），我们将在本章后面向您展示如何在其功能基础上进行构建。

需要生成和编译处理程序类是非常不常见的——最常见的一种需要工厂的处理程序是需要某种初始化，或者需要构造函数参数的处理程序——通常用于某种资源配置，例如数据库连接。我们将保持示例简单，仅将计数器值作为构造函数参数传递。在清单 15-8 中，您可以看到我们添加到示例项目中的`InstantiationControl.cs`类文件的内容。

***清单 15-8***. `InstantiationControl.cs`类文件的内容

```csharp
using System.Web;

namespace Handlers {
    public class InstanceControlFactory : IHttpHandlerFactory {
        private int factoryCounter = 0;

        public IHttpHandler GetHandler(HttpContext context, string requestType,
                string url, string pathTranslated) {

            return new InstanceControlHandler(++factoryCounter);
        }

        public void ReleaseHandler(IHttpHandler handler) {
            // do nothing - handlers are not reused
        }
    }

    public class InstanceControlHandler : IHttpHandler {
        private int handlerCounter;

        public InstanceControlHandler(int count) {
            handlerCounter = count;
        }

        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write(string.Format("The counter value is {0}",
                handlerCounter));
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

我们在同一个文件中定义了处理程序工厂和处理程序类。`InstanceControlFactory`维护一个计数器，它通过`InstanceControl`处理程序构造函数将该计数器传递给处理程序实例——然后我们在为浏览器生成的响应中显示此计数器的值。

我们在`Web.config`文件中注册处理程序工厂类，而不是处理程序。您可以在清单 15-9 中看到我们为`InstanceControlFactory`类添加的元素。

***清单 15-9***. 在`Web.config`文件中注册处理程序工厂

```xml
...
<system.webServer>
  <handlers>
    <add name="CustomJSON" path="*.json" verb="GET" type="Handlers.CustomHandler"/>
    <add name="CustomText" path="Time.text" verb="GET" type="Handlers.CustomHandler"/>
    <add name="InstanceControl" path="*.instance" verb="*"
        type="Handlers.InstanceControlFactory"/>
  </handlers>
</system.webServer>
...
```

我们已将工厂注册为任何以`.instance`文件类型结尾的请求的目标，这意味着您可以通过启动应用程序并导航到诸如`/Default.instance`之类的 URL 来测试处理程序工厂。



您会在浏览器窗口中看到类似这样的消息：

```
The counter value is 1
```

每次请求以`.instance`结尾的 URL 时，ASP.NET Framework 都会调用`InstanceControlFactory`类的`GetHandler`方法，该方法会递增计数器值，并使用该值创建新的`InstanceControlHandler`对象。如果重新加载浏览器窗口，您会看到计数器值递增。这是因为 ASP.NET Framework 只创建工厂类的一个实例，并在应用程序的整个生命周期中使用它。我们的处理程序对象仅用于服务一次请求——这是因为我们实现工厂类的方式，本章后面会展示一个回收处理程序对象的工厂。

![image](img/sq.jpg) **提示** 当您创建并注册一个同时实现`IHttpHandler`和`IHttpHandlerFactory`接口的类时会发生什么？ASP.NET Framework 会首先检查`IHttpHandler`接口，这意味着您的类将被视为自定义处理程序，而`IHttpHandlerFactory`接口定义的方法将永远不会被调用。

### 动态选择处理程序

处理程序工厂可用的第二种情况是，当您希望从两种或更多类型的处理程序中选择一种来为单个 URL 扩展生成响应时。作为演示，我们在项目中添加了一个名为`SelectionControl.cs`的新类文件，并使用它创建了这种工厂，如清单 15-10 所示。

***清单 15-10***. `SelectionControl.cs`类文件的内容

```csharp
using System;
using System.Web;

namespace Handlers {
    public class SelectionControlFactory : IHttpHandlerFactory {
        public IHttpHandler GetHandler(HttpContext context, string requestType,
                string url, string pathTranslated) {

            if (url.ToLower().StartsWith("/time")) {
                return new CurrentTimeHandler();
            } else {
                return new CurrentDayHandler();
            }
        }

        public void ReleaseHandler(IHttpHandler handler) {
            // do nothing - handlers are not reused
        }
    }

    public class CurrentTimeHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write(string.Format("The time is: {0}",
                DateTime.Now.ToShortTimeString()));
        }

        public bool IsReusable {
            get { return false; }
        }
    }

    public class CurrentDayHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write(string.Format("Today is: {0}",
                DateTime.Now.DayOfWeek.ToString()));
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

和之前一样，我们希望尽可能保持示例简单，仅演示技术本身。在此示例中，我们定义了`SelectionControlFactory`类，这是一个处理程序工厂，我们已将其注册用于处理以`.select`结尾的 URL。您可以在清单 15-11 中看到我们添加到`Web.config`文件的注册信息。

***清单 15-11***. 在`Web.config`文件中注册处理程序工厂

```xml
...
<system.webServer>
  <handlers>
    <add name="CustomJSON" path="*.json" verb="GET" type="Handlers.CustomHandler"/>
    <add name="CustomText" path="Time.text" verb="GET" type="Handlers.CustomHandler"/>
    <add name="InstanceControl" path="*.instance" verb="*"
        type="Handlers.InstanceControlFactory"/>
    <add name="SelectionControl" path="*.select" verb="*"
        type="Handlers.SelectionControlFactory"/>
  </handlers>
</system.webServer>
...
```

当处理程序工厂收到对以`/Time`或`/time`开头的 URL 的请求时，它会创建`CurrentTimeHandler`的实例。对于所有其他请求，工厂会创建`CurrentDayHandler`的实例。

![image](img/sq.jpg) **提示** 当您需要区分具有共同 URL 结构（甚至相同 URL）但在其他特征上不同的请求时，这种工厂非常有用。我们上次在真实项目中需要创建这种处理程序，是为了能够根据请求来源的域为相同 URL 生成不同的结果。我们能够做到这一点，是因为处理程序工厂会传递一个`HttpContext`对象，通过该对象我们可以获取请求的完整详细信息。我们本可以用不同的方式实现这种方法，但当时我们正在为现有应用程序添加功能，而自定义处理程序是获得所需行为的最简单、最直接的方法。

### 回收处理程序

大多数处理程序对象仅用于为一次请求生成响应。这种方法的优点是简单——您不必担心在处理程序重用之前重置其状态，也无需在处理程序工厂中处理回收问题。

如果处理程序需要一些初始的耗时配置，并且可以通过为多个请求重用处理程序来分摊这些成本，那么重用处理程序会变得更有吸引力。典型的例子当然是数据库连接，但您实际上需要处理更麻烦的事情才能使回收变得有意义——例如，从 C#类生成并编译一个类。

我们在示例项目中添加了一个名为`Recycling.cs`的新类文件，以演示如何创建重用其处理程序的处理程序工厂。您可以在清单 15-12 中看到此文件的内容。

***清单 15-12***. `Recycling.cs`类文件的内容

```csharp
using System.Collections.Concurrent;
using System.Web;

namespace Handlers {
    public class RecyclingFactory : IHttpHandlerFactory {
        private BlockingCollection<RecylingHandler> pool
            = new BlockingCollection<RecylingHandler>();
        private int handler_count = 0;
        private int handler_limit = 100;
        private int totalRequests = 0;

        public IHttpHandler GetHandler(HttpContext context, string requestType,
                string url, string pathTranslated) {

            totalRequests++;
            RecylingHandler handler;
            if (!pool.TryTake(out handler)) {
                if (handler_count < handler_limit) {
                    handler_count++;
                    handler = new RecylingHandler(this, handler_count);
                    pool.Add(handler);
                } else {
                    handler = pool.Take();
                }
            }
            handler.RequestCount++;
            return handler;
        }

        public void ReleaseHandler(IHttpHandler handler) {
            if (handler.IsReusable) {
                pool.Add((RecylingHandler)handler);
            }
        }

        public int TotalRequests {
            get { return totalRequests; }
        }
    }

    public class RecylingHandler : IHttpHandler {
        private int handlerID;
        private RecyclingFactory factory;

        public RecylingHandler(RecyclingFactory f, int id) {
            factory = f;
            handlerID = id;
        }

        public int RequestCount { get; set; }

        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write(string.Format
                ("Total requests: {0}, HandlerID: {1}, Handler Requests {2}",
                factory.
```



### 排版后的内容

`TotalRequests`, `handlerID`, `RequestCount`));  
        }  
        public bool IsReusable {  
            get { return `RequestCount < 4`; }  
        }  
    }  
}  

![image](img/sq.jpg)  

**提示**   这是一个涉及并行编程和同步的高级主题。我们不会在本书中解释这些概念。如果你不熟悉这些概念，那么应该跳过本节，并在想进一步了解时查阅 Adam 的 *Pro .NET Parallel Programming* 一书（同样由 Apress 出版）。

我们定义了一个名为 `RecyclingHandler` 的处理程序类，它在处理五次请求后便会指示自身无法再被使用。这看起来可能有点奇怪，但这是我们不得不创建回收处理程序工厂的唯一场景——当时我们从一个服务中消费数据，该服务会发放令牌，每个请求都必须提交令牌，而每个令牌仅能用于 1,000 次请求。（该服务在设计时考虑的是低请求量，并且在取得成功后也未曾更新。）

即使以回收处理程序工厂的标准来看，这也不是常见情况，但我们想借此展示在考虑回收处理程序对象时，你可以管理哪些类型的交互。

处理程序工厂类 `RecyclingFactory` 使用 `BlockingCollection` 类来管理一个处理程序对象池。我们使用非阻塞的 `TryTake` 方法从池中检索处理程序，如果未能获取到，我们会惰性地创建一个新对象，直到创建了 100 个处理程序对象为止。一旦达到 100 个对象的限制，我们就切换到阻塞的 `Take` 方法，并等待处理程序被返回到池中，这一操作在 `ReleaseHandler` 方法中完成。池中的对象数量会随着每个处理程序达到其五次请求的限制并被淘汰而上下波动。

清单 15-13 展示了我们如何在 `Web.config` 文件中注册处理程序工厂。

***清单 15-13***.  在 `Web.config` 文件中注册回收处理程序工厂

```
...
<system.webServer>
  <handlers>
    <add name="CustomJSON" path="*.json" verb="GET" type="Handlers.CustomHandler"/>
    <add name="CustomText" path="Time.text" verb="GET" type="Handlers.CustomHandler"/>
    <add name="InstanceControl" path="*.instance" verb="*"
        type="Handlers.InstanceControlFactory"/>
    <add name="SelectionControl" path="*.select" verb="*"
        type="Handlers.SelectionControlFactory"/>
    <add name="Recycler" path="Recycle" verb="*" type="Handlers.RecyclingFactory"/>
  </handlers>
</system.webServer>
...
```

我们注册了该工厂，以便它用于响应针对 URL `/Recycle` 的请求。要测试该工厂和处理程序，请启动应用程序，导航到 `/Recycle`，然后开始按 F5 键在浏览器中重新加载页面。你将看到类似如下的消息序列：

```
Total requests: 1, HandlerID: 1, Handler Requests 1
Total requests: 2, HandlerID: 1, Handler Requests 2
Total requests: 3, HandlerID: 1, Handler Requests 3
Total requests: 4, HandlerID: 1, Handler Requests 4
Total requests: 5, HandlerID: 1, Handler Requests 5
Total requests: 6, HandlerID: 2, Handler Requests 1
Total requests: 7, HandlerID: 2, Handler Requests 2
...
```

在此测试中，我们没有生成任何并发请求，但你可以从浏览器窗口中显示的消息中计数器的变化，看到处理程序工厂与处理程序对象之间的交互。

### 理解处理程序重用问题

我们向你展示了一个解决方案，用于处理程序必须被回收以完成其完整生命周期的场景，但开发者重用处理程序对象最常见的原因是为了避免为处理程序处理的每个请求都创建新对象所带来的开销，从而提升性能。

其结果通常是在开发和测试期间性能略有提升，但在应用程序部署且请求量增加后，性能反而会*下降*。

当你回收处理程序时，最终会管理一个固定大小的对象池。在我们还能惰性创建对象时一切正常，但一旦达到对象限制，请求处理就会开始阻塞——而我们希望 Web 应用程序中的阻塞越少越好。

当池限制过低时，请求会阻塞，性能会下降；但如果池设置得过大，对象又无法被充分回收以弥补实例化的开销。合理设置池的大小很困难，一旦出错，任何性能提升都将被抵消。

雄心勃勃的程序员会尝试创建一个自适应池——为每个处理程序对象设定有限的生命周期，并修剪未使用的对象以释放资源。这是最糟糕的结果，因为相对较少的主流程序员能够毫无错误地编写这类代码，而管理池的复杂性会超过对象重用带来的性能收益。

简而言之，重用处理程序对象通常是错误判断优化的表现，大多数 Web 应用程序在每次请求都实例化一个新处理程序时也能运行得很好。例外情况是，在处理程序能够处理请求之前需要进行大量准备工作——例如，加载大型数据集或管理访问令牌。在所有其他情况下，我们建议避免处理程序重用。

### 在模块与处理程序之间协调

有几种不同的方式可以在模块和处理程序之间进行协调——以及我们为何需要这种协调的几个原因。在接下来的小节中，我们将向你展示相关技术，并解释它们为何有用。

#### 使用 Items 集合

第一种协调方式是使用 `HttpContext` 类定义的 `Items` 属性在模块和处理程序之间传递数据。`Items` 属性返回 `IDictionary` 接口的实现，存储在集合中的对象在整个请求处理过程中都是可用的。为了演示这一点，我们创建了一个模块，该模块使用 `Items` 集合将一个值传递给处理程序，然后处理程序再将该值传回。通过这种方式，我们能够实现处理请求所花费时间的累积记录。

### 创建模块

对于模块，我们在示例项目中添加了一个名为 `TotalDurationModule.cs` 的新类文件，其内容见清单 15-14。

***清单 15-14***.  `TotalDurationModule.cs` 文件的内容

```
using System;
using System.Web;

namespace Handlers {
    public class TotalDurationHandlerArgs: EventArgs {
        public double TotalTime { get; set;}
        public int Requests {get; set;}
    }

    public class TotalDurationModule : IHttpModule {
        private double totalTime = 0;
        private int requestCount = 0;

        public void Init(HttpApplication app) {
            app.PreRequestHandlerExecute += HandleEvent;
            app.PostRequestHandlerExecute += HandleEvent;
        }

        private void HandleEvent(object src, EventArgs args) {
            HttpContext context = ((HttpApplication)src).Context;
            if (!context.IsPostNotification) {
                context.Items["total_time"] = totalTime;
            } else {
                totalTime = (double)context.Items["total_time"];
                requestCount++;
                System.Diagnostics.Debug.WriteLine(
                    string.Format("Total Duration is {0}ms for {1} requests",
                        totalTime, requestCount));
            }
        }

        public void Dispose() {
            // 无需执行任何操作
        }
    }
}
```

![image](img/sq.jpg)



**警告**  
`HttpContext.Items` 属性返回的集合可用于使用任意键存储任意对象——这带来了键和类型冲突的常见风险。我们建议你通过辅助类（例如我们在第 18 章中为会话数据创建的类）来访问 `Items` 集合。

本模块基于我们在第 14 章中描述的功能构建。新增内容是利用 `HttpContext.Items` 属性存储数据值。我们通过向 `Items` 集合中添加一个键为 `total_time` 的 double 类型值来处理 `PreRequestHandlerExecute` 事件，并在处理 `PostRequestHandlerExecute` 事件时检索该值。我们在处理程序执行前后分别添加和检索该值，并依赖处理程序在生成结果时更新该值。每次在处理程序执行后更新数据值时，我们都会向 Visual Studio 输出窗口写入一条消息。

**提示**  
为简化示例，我们省略了第 14 章中演示的静态变量和 `lock` 关键字的使用。这意味着 ASP.NET Framework 创建的每个模块实例都将整理自己的数据。这并非理想做法，但我们关注的是模块与处理程序之间的交互，而非数据质量。

在清单 15-15 中，你可以看到我们如何在 `Web.config` 文件中注册模块，使其成为请求处理过程的一部分。

***清单 15-15***. 在 Web.config 文件中注册 TotalDuration 模块

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>

  <system.webServer>
    <modules>
      <add name="TotalTime" type="Handlers.TotalDurationModule"/>
    </modules>
    <handlers>
      <add name="CustomJSON" path="*.json" verb="GET" type="Handlers.CustomHandler"/>
      <add name="CustomText" path="Time.text" verb="*" type="Handlers.CustomHandler"/>
      <add name="InstanceControl" path="*.instance" verb="*"
          type="Handlers.InstanceControlFactory"/>
      <add name="SelectionControl" path="*.select" verb="*"
          type="Handlers.SelectionControlFactory"/>
      <add name="Recycler" path="Recycle" verb="*" type="Handlers.RecyclingFactory"/>
    </handlers>
  </system.webServer>
</configuration>
```

### 创建处理程序

我们将更新本章前面创建的 `Time.ashx` 泛型处理程序，以使用并更新模块放入 `HttpContext.Items` 集合中的数据。你可以在清单 15-16 中看到我们所做的添加。

***清单 15-16***. 在 Time.ashx.cs 泛型处理程序代码隐藏文件中使用 HttpContext.Items 集合

```csharp
using System;
using System.Web;

namespace Handlers {
    public class Time : IHttpHandler {
        public void ProcessRequest(HttpContext context) {
            string time = DateTime.Now.ToShortTimeString();
            if (IsAjaxRequest(context.Request)) {
                context.Response.ContentType = "application/json";
                context.Response.Write(string.Format("{{\"time\": \"{0}\"}}", time));
            } else {
                context.Response.ContentType = "text/html";
                context.Response.Write(string.Format("<span>{0}</span>", time));
            }

            double? totalTime = context.Items["total_time"] as double?;
            if (totalTime != null) {
                totalTime +=
                    (DateTime.Now.Subtract(context.Timestamp).TotalMilliseconds);
                context.Items["total_time"] = totalTime;
            }
        }

        private bool IsAjaxRequest(HttpRequest request) {
            return request.Headers["X-Requested-With"] == "XMLHttpRequest"
                    || request["X-Requested-With"] == "XMLHttpRequest";
        }

        public bool IsReusable {
            get {
                return false;
            }
        }
    }
}
```

我们只需从 `Items` 集合中获取数据值，更新它以反映生成响应所花费的时间（我们使用 `HttpContext.Timestamp` 属性获取请求处理的开始时间），然后更新集合中的值。使用 `Items` 属性与其他基于键的集合类似，唯一的区别是该集合可供请求处理过程中的所有参与者使用——全局应用程序类、模块、处理程序工厂以及处理程序本身。数据在请求处理过程结束时丢失，这意味着你必须确保为每个接收到的请求初始化数据值。

**提示**  
不要试图将 `Items` 集合用于常规状态数据存储。相反，请使用我们在第 18 章中描述的更通用的状态数据管理功能之一。同样，不要尝试使用 `Items` 集合在模块之间传递数据。你无法确定 ASP.NET Framework 执行模块的顺序，最终可能会以错误的顺序进行初始化和更新。请改用模块事件，如第 14 章所述。

我们的示例虽然简单，但展示了数据如何双向流动——我们将一个值从模块传递给处理程序，然后将修改后的值传回另一个方向。你可以通过启动应用程序并导航到 `Time.ashx` 来查看此通信的结果。你将在 Visual Studio 的 `输出` 窗口中看到类似以下的消息：

```
Total Duration is 3.002 for 2 requests
```

### 使用声明性接口

从 `TotalDuration` 模块获得的输出表明了一个问题——即使 ASP.NET Framework 选择的处理程序不是知道 `Items` 集合中 `total_time` 值的 `Time.ashx` 泛型处理程序，我们的模块也会更新其数据。我们在本章开始时让你将 `Default.aspx` 设置为项目的起始页。这意味着应用程序接收到的初始请求由默认的 Web Forms 处理程序处理。

我们可以通过使用*声明性接口*来选择模块为处理程序提供的服务——这些是常规的 C# 接口，不定义任何方法，仅用于让处理程序表明它支持或需要某种特殊功能。

在我们的示例中，我们将创建一个声明性接口，并使用它让我们的模块知道哪些处理程序会更新 `Items` 集合中的 `total_time` 值，这样我们就不会错误地更新数据。我们向项目添加了一个名为 `IRequiresDurationData.cs` 的新类文件，并用它来定义接口 `IRequiresDurationData`，如清单 15-17 所示。

***清单 15-17***. 在 IRequiresDurationData.cs 文件中定义声明性接口

```csharp
namespace Handlers {
    public interface IRequiresDurationData {
        // 未定义任何方法——这是一个声明性接口
    }
}
```

接下来，我们可以更新处理程序类，使其实现 `IRequiresDurationData` 接口，如清单 15-18 所示。

***清单 15-18***. 将 IRequiresDurationData 接口应用于 Time.ashx 泛型处理程序

```csharp
...
public class Time : IHttpHandler, IRequiresDurationData {
...
```



当然，我们不需要实现任何方法，因为这是一个声明式接口。我们可以在 `TotalDurationModule` 类的 `HandleEvent` 方法中测试该接口，并据此调整行为，如清单 15-19 所示。

**清单 15-19.** 在 `TotoalDurationModule.cs` 类文件中测试声明式接口

```
... private void HandleEvent(object src, EventArgs args) {
    HttpContext context = ((HttpApplication)src).Context;
    if (!context.IsPostNotification) {
        context.Items["total_time"] = totalTime;
    } else if (context.Handler is IRequiresDurationData) {
        totalTime = (double)context.Items["total_time"];
        requestCount++;
        System.Diagnostics.Debug.WriteLine(
            string.Format("Total Duration is {0}ms for {1} requests",
                totalTime, requestCount));
    }
} ...
```

我们选择仍然将 `total_time` 值添加到集合中，并在收到 `PostRequestHandlerExecute` 事件时检查我们是否在处理正确类型的处理程序，但其他模块会在流程中更早地检查声明式接口，从而避免执行对性能有显著影响的工作。

![image](img/sq.jpg) **注意** 在负责会话状态的模块中可以找到一个很好的声明式接口示例。正如我们将在第 18 章中展示的，你可以选择将会话状态存储在数据库中，以减少服务器上的内存消耗并提高数据持久性。检索会话数据并将其与请求关联的过程可能会减慢请求处理速度，因此会话模块仅当处理程序实现了 `IRequiresSessionState` 接口（该接口包含在 `System.Web.SessionState` 命名空间中）时，才会执行此工作。

### 综合运用

到目前为止，我们在本章中向您展示的所有示例都集中在特定的处理程序技术上。这固然不错，但递增计数器并不是创建处理程序或处理程序工厂的特别现实的原因。为了演示一些更有用的内容，我们在示例应用程序中添加了一个名为 `SourceViewer.cs` 的新类文件。您可以在清单 15-20 中查看此文件的内容。

**清单 15-20.** `SourceViewer.cs` 文件的内容

```
using System.IO;
using System.Web;
using System.Web.UI;

namespace Handlers {
    public class SourceViewer : PageHandlerFactory {

        public override IHttpHandler GetHandler(HttpContext context, string requestType,
                string virtualPath, string path) {

            if ((context.Request.QueryString["source"] ?? "").ToLower() == "true") {
                return new SourceViewHandler();
            } else {
                return base.GetHandler(context, requestType, virtualPath, path);
            }
        }

        public override void ReleaseHandler(IHttpHandler handler) {
            if (!(handler is SourceViewer)) {
                base.ReleaseHandler(handler);
            }
        }
    }

    public class SourceViewHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/html";
            context.Response.Write(string.Format("<h3>Contents of {0}</h3>",
                context.Request.FilePath));

            context.Response.Write("<pre>");
            StreamReader sr
                = new StreamReader(context.Request.MapPath(context.Request.FilePath));
            context.Response.Write(context.Server.HtmlEncode(sr.ReadToEnd()));
            context.Response.Write("</pre>");
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

该清单展示了我们给出的编写自定义处理程序工厂的第四个原因：在内置工厂之一提供的功能基础上进行构建。这不是你经常做的事情——尤其是因为有更简单、更容易的方法来增强内置功能（用于代码隐藏文件的自定义基类、模块、全局应用程序类等）。

因此，对于这个示例，我们做了一些不同的事情——我们在处理 Web 窗体文件的处理程序工厂的功能基础上进行了构建，以便我们可以选择查看常规输出或查看 ASPX 文件的内容。

![image](img/sq.jpg) **警告** 不要部署此类功能——它仅用于示例目的。公开 Web 窗体的内容意味着公开代码片段的内容，我们经常遇到将关键密码作为代码片段文字字符串嵌入的项目。

这段代码中发生了相当多的事情，因此我们将对其进行分解，并在接下来的章节中解释发生了什么。

#### 找到正确的内置处理程序工厂

对于这个示例，我们需要做的第一件事是找到负责处理 Web 窗体请求的处理程序工厂。我们通过打开 IIS Express 的 `applicationhost.config` 文件来做到这一点——右键单击 IIS Express 通知区域图标，从弹出菜单中选择 `Show All Applications`，然后单击应用程序列表中的某个项目。窗口底部会出现两个链接，如果你单击标记为 `Config` 的链接，`applicationhost.config` 文件将打开以供编辑。

`applicationhost.config` 文件定义了 IIS Express 使用的默认配置。所有 IIS 安装上都有类似的文件，但你并不总是能够打开它们——尤其是在云托管平台上。

我们搜索了 `*.aspx` 以找到 Web 窗体处理程序，并在文件中找到了这个条目：

```
... <add name="PageHandlerFactory-Integrated-4.0" path="*.aspx" verb="GET,HEAD,POST,DEBUG"
    type="System.Web.UI.PageHandlerFactory"
    preCondition="integratedMode,runtimeVersionv4.0" /> ...
```

`applicationhost.config` 文件的 `handlers` 部分中有几个条目支持 `ASPX` 文件，因此可能需要花点时间才能找出哪个是我们感兴趣的。在这种情况下，是 `preCondition` 属性标记出了我们想要的条目——此属性用于限制处理程序的使用方式，并且在 `Web.config` 文件中很少使用。它在 `applicationhost.config` 文件中用于区分用于*集成*模式和*经典*模式的处理程序。现代版本的 IIS（以及因此的 IIS Express）使用集成模式，你可以看到这被定义为 `preCondition` 值的一部分。

##### 经典模式与集成模式

IIS 在 ASP.NET 发布之前就已存在，早期的 ASP.NET 版本是作为称为 ISAPI 的插件标准实现的。IIS 不知道 ASP.NET 如何工作，并且像对待任何其他插件功能一样对待它——这就是*经典模式*。经典模式可以工作，但它有一些问题。例如，某些请求处理步骤（如身份验证）最终由 IIS 执行，然后由 ASP.NET 框架再次执行。

最近，IIS 和 ASP.NET 已紧密集成——称为*集成模式*——这提高了性能，减少了处理重复，并允许一些新的 ASP.NET 功能，如我们在第 25 章中描述的表单身份验证。最新版本的 IIS 默认以集成模式运行，这也是你应该在项目中使用的模式。经典模式仍然支持 ASP。



### 在 IIS 7 发布之前编写的 .NET 应用程序，但你不应出于任何其他目的启用此模式（因为它速度较慢、重复处理请求、禁用功能等）。

### 基于基类构建

`applicationhost.config` 文件中的条目告诉我们，ASPX 文件由 `System.Web.UI.PageHandlerFactory` 类处理。了解这一点后，我们可以创建一个派生自 `PageHandlerFactory` 的新类：

```
...
public class SourceViewer : PageHandlerFactory {
...
```

我们不想干扰 `PageHandler` 类的内部工作——我们只想拦截对 ASPX 文件的请求，并将它们导向标准的 `PageHandler` 功能（即渲染 HTML 内容）或显示 Web 窗体文件的内容。这很容易实现，因为我们知道 ASP.NET 框架通过 `IHttpHandlerFactory` 接口与 `PageHandler` 类交互，所以我们只需重写 `GetHandler` 方法的实现，如下所示：

```
...
public override IHttpHandler GetHandler(HttpContext context, string requestType,
        string virtualPath, string path) {
    if ((context.Request.QueryString["source"] ?? "").ToLower() == "true") {
        return new SourceViewHandler();
    } else {
        return base.GetHandler(context, requestType, virtualPath, path);
    }
}
...
```

当我们收到一个查询字符串 `source` 值为 `true` 的请求时，我们会显示 Web 窗体文件的内容。如果我们遇到任何使用此功能提供功能的 Web 窗体，这将成为一个问题，但它的优点是在浏览器中很容易添加到请求中。

如果我们找到了我们正在寻找的查询字符串值，我们会返回一个 `SourceViewHandler` 类的实例——这是我们自定义的处理程序，它将列出文件的内容。如果我们没有找到查询字符串值，那么我们会调用 `base.GetHandler` 来访问标准的 `PageHandlerFactory` 功能，并获取一个 `Page` 对象，该对象将处理 Web 窗体并渲染 HTML 响应。

### 编写处理程序

我们创建的自定义处理程序非常简单，但我们使用了几个尚未介绍的 `HttpRequest` 成员。`HttpRequest.FilePath` 属性返回请求所关联的文件名，我们用它来在我们生成的响应中显示一个标题：

```
...
context.Response.Write(string.Format("<h3>Contents of {0}</h3>",
    context.Request.FilePath));
...
```

我们将在第 22 章中解释 ASP.NET 框架如何处理文件和路径，但目前只需知道当我们请求 URL `/Default.aspx` 时，`FilePath` 属性也将是 `/Default.aspx`（我们目前处理的是非常简单的 URL——我们将在第 23 章中讨论更复杂的 URL）。

我们需要能够将对 Web 窗体文件的请求转换为可用于从磁盘读取内容的路径。我们使用 `HttpRequest.MapPath` 方法来实现这一点，该方法接受一个相对于应用程序根目录的文件名，并返回磁盘上文件的路径——例如，`/Default.aspx` 变为以下内容：

```
"C:\\Projects\\Handlers\\Default.aspx"
```

当然，文件路径会根据你创建项目的位置而有所不同，但我们可以使用此字符串来读取文件内容，对其进行 HTML 编码，并将结果作为响应的一部分写出，如下所示：

```
...
context.Response.Write("<pre>");
StreamReader sr = new StreamReader(context.Request.MapPath(context.Request.FilePath));
context.Response.Write(context.Server.HtmlEncode(sr.ReadToEnd()));
context.Response.Write("</pre>");
...
```

我们需要对 Web 窗体文件的内容进行编码，因为它包含 HTML 元素，浏览器会将其解释为 HTML 元素。通过对内容进行编码，我们确保 ASPX 文件中的标记以文本形式显示。

### 注册处理程序工厂

我们添加到 `Web.config` 文件处理程序部分的条目优先于 `applicationhost.config` 文件中的条目。这当然是有道理的，否则应用程序就无法在共享托管环境中定义自己的设置。通过将我们的自定义处理程序工厂注册为 ASPX 文件的目标，我们替换了默认处理程序，并能够拦截请求。你可以在清单 15-21 中看到我们对 `Web.config` 文件所做的添加。

***清单 15-21***。在 `Web.config` 文件中注册自定义处理程序工厂

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>

  <system.webServer>
    <modules>
      <add name="TotalTime" type="Handlers.TotalDurationModule"/>
    </modules>
    <handlers>
      <add name="CustomJSON" path="*.json" verb="GET" type="Handlers.CustomHandler"/>
      <add name="CustomText" path="Time.text" verb="*" type="Handlers.CustomHandler"/>
      <add name="InstanceControl" path="*.instance" verb="*"
          type="Handlers.InstanceControlFactory"/>
      <add name="SelectionControl" path="*.select" verb="*"
          type="Handlers.SelectionControlFactory"/>
      <add name="Recycler" path="Recycle" verb="*" type="Handlers.RecyclingFactory"/>
      <add name="SourceView" path="*.aspx" verb="GET" type="Handlers.SourceViewer"/>
    </handlers>
  </system.webServer>
</configuration>
```

### 测试处理程序工厂

只需启动应用程序即可查看处理程序的工作方式。当应用程序首次启动时，浏览器将被定向到请求 `Default.aspx` 文件——此请求将由我们的自定义处理程序工厂接收。浏览器将显示由 Web 窗体文件渲染的 HTML，如图 15-3 所示。

![9781430242543_Fig15-03.jpg](img/9781430242543_Fig15-03.jpg)

图 15-3。显示 Web 窗体文件的渲染内容

我们的处理程序工厂为此请求使用了其基类的功能。要触发我们的自定义行为，请请求 URL `/Default.aspx?source=true`。此 URL 向处理程序工厂提供了它正在寻找的信号，以创建一个自定义处理程序对象，该对象将加载并显示文件的内容，如图 15-4 所示。

![9781430242543_Fig15-04.jpg](img/9781430242543_Fig15-04.jpg)

图 15-4。显示 Web 窗体文件的内容而不进行渲染

我们能够在查看 Web 窗体渲染的 HTML 和查看 Web 窗体文件的内容之间切换——所有这些都只需几行代码，这些代码构建在内置处理程序工厂之上。

### 总结

在本章中，我们向你展示了如何使用处理程序为请求生成响应。我们向你展示了如何创建通用处理程序、自定义处理程序，然后为了获得完全控制，还创建了自定义处理程序工厂。我们解释了为什么处理程序工厂很有用，并演示了不同类型的工厂，包括一个回收其处理程序对象的工厂。在本章的最后，我们创建了一个自定义处理程序工厂，它依赖于内置功能来添加新功能，这证明了你不必总是从头开始创建自定义类。

在下一章中，我们将向你展示 ASP.NET 框架如何处理错误，以及错误如何中断我们最近几章一直在描述的请求处理序列。

# 第 16 章

![image](img/frontdot.jpg)

## 页面和控件生命周期事件

我们在第 15 章中结束了讨论。



### 理解 Page 类

ASP.NET 框架通过增强处理程序工厂的功能，从 Web 窗体文件（`.aspx`）生成类。该处理程序工厂接收对 Web 窗体文件的请求，并创建用于呈现其中所含 HTML 的处理程序。这些处理程序是 `System.Web.UI.Page` 类的实例，该类位于 Web 窗体应用程序的核心位置。

`Page` 类从 Web 窗体生成 HTML 的过程相当复杂，拥有其自身的生命周期和定义该过程的事件。在本章中，我们将向您展示这些事件，解释它们如何融入 ASP.NET 请求处理的整体流程，并演示 Web 窗体中的部分内容如何拥有其自身的生命周期。我们还将展示 `Page` 类提供的一些基本功能，以便您能够获取关于 Web 窗体的上下文信息，以及它将如何用于生成响应。

### 准备示例应用程序

在本章中，我们将回到上次在第 14 章中使用的 `Events` 项目。该项目包含 `EventCollection` 类，它允许我们记录接收到的事件——我们将利用这一点来介绍本章中描述的事件。

我们需要更新全局应用程序类，以便它能够捕获一些应用程序和请求生命周期事件。这将使我们能够向您展示 `Page` 类及其内容的事件是如何融入整体处理流程的。您可以在清单 16-1 中看到我们对 `Global.asax.cs` 文件所做的更改。

***清单 16-1***。在 `Global.asax.cs` 文件中捕获事件

```csharp
using System;
using System.Web;

namespace Events {
    public class Global : HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "Start");
        }

        protected void Application_End(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "End");
        }

        protected void Application_BeginRequest(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "BeginRequest");
        }

        protected void Application_EndRequest(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "EndRequest");
        }

        protected void Application_PreRequestHandlerExecute(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Application, "PreRequestHandlerExecute");
         }

        protected void Application_PostRequestHandlerExecute(object send, EventArgs e) {
            EventCollection.Add(EventSource.Application, "PostRequestHandlerExecute");
        }
    }
}
```

如果您此时启动应用程序，您将看到我们能够看到直到 `PreRequestHandlerExecute` 的应用程序事件，如图 16-1 所示。

![9781430242543_Fig16-01.jpg](img/9781430242543_Fig16-01.jpg)

图 16-1。在示例应用程序中收集事件

提醒一下，我们看不到任何后续应用程序事件的原因是，它们发生在 Web 窗体处理程序被要求生成发送到浏览器的 HTML 响应之后。您可以在 Visual Studio 的 `Output` 窗口中看到我们通过 `EventCollection` 类记录的所有事件，如下所示：

```
...
Event: Application, Start
Event: Application, BeginRequest
Event: Application, PreRequestHandlerExecute
Event: Application, PostRequestHandlerExecute
Event: Application, EndRequest
...
```

`EventCollection.Add` 方法接收来自 `EventSource` 枚举的一个值，该枚举允许我们区分事件的来源。该枚举定义了 `Application`、`Page`、`MasterPage` 和 `Control` 的值，我们将在本章中使用所有这些值。

### 理解 Page 类

在第 12 章中，我们展示了如何从 Web 窗体文件创建类，然后编译这些类以生成 HTML 响应。此后，我们一直在描述 ASP.NET 框架处理请求的方式。现在，我们终于可以将这两个主题联系起来，并展示 Web 窗体如何融入 ASP.NET 框架。

在第 12 章中，我们展示了 ASP.NET 框架从 Web 窗体文件生成的类类型。以下是示例项目中从 `Default.aspx` 文件生成的文件的 `class` 声明：

```csharp
...
public class default_aspx : Events.Default,
    System.Web.SessionState.IRequiresSessionState { ...
```

从 Web 窗体文件生成的类的基类是其代码隐藏类。代码隐藏类中的大多数方法都被标记为 `protected`，以便可以从 `ASPX` 文件中的代码块访问它们。

![image](img/sq.jpg) **提示** 请注意，生成的类实现了 `IRequiresSessionState` 接口。我们在第 15 章中提到过，这个声明性接口表示 Web 窗体类需要会话状态数据——更多关于此功能的内容请参见第 18 章。

Web 窗体代码隐藏类的基类是 `System.Web.UI.Page`，如果您打开示例项目中的 `Default.aspx.cs` 代码隐藏文件，就可以看到这一点：

```csharp
using System;
using System.Collections.Generic;

namespace Events {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<EventDescription> GetEvents() {
            return EventCollection.Events;
        }
    }
}
```

在 Visual Studio 中打开此文件，然后在代码编辑器中右键单击 `Page` 类名。从弹出菜单中选择 `转到定义`，Visual Studio 将加载 `Page` 类的元数据，其中包括类定义：

```csharp
...
public class Page : TemplateControl, IHttpHandler { ...
```

`Page` 类实现了 `IHttpHandler` 接口。这意味着从 Web 窗体文件生成的类就是一个处理程序，就像我们在第 15 章中创建的那些处理程序一样——而这正是 Web 窗体融入请求处理流程的方式。`PageHandlerFactory` 类（我们在第 15 章末尾对其进行了扩展）的工作是返回从我们的 Web 窗体文件生成的类的实例，每个实例都能够直接生成 HTML 响应。

![image](img/sq.jpg) **提示** 我们将在第 3 部分中解释 `Page` 基类 `TemplateControl` 的性质和用途。

我们喜欢这种方法的优雅和对称性——一旦您了解了 ASP.NET 框架如何处理请求，您就会开始理解 Web 窗体应用程序中所有部分是如何组合在一起的。当然，我们还没有描述您可以在 Web 窗体文件中执行的所有操作，但是一旦您知道所有这些功能都是为了支持对 `IHttpHandler` 接口定义的 `ProcessRequest` 的调用，理解这些功能的任务就会变得不那么令人生畏。

#### 另一个 `IHttpHandler` 声明

当我们向您展示生成的类文件中的类声明时，我们稍微耍了个花招。以下是真正的声明：

```csharp
...
public class default_aspx : Events.Default,
    System.Web.SessionState.IRequiresSessionState, System.Web.IHttpHandler { ...
```

生成的类不仅通过其从 `Page` 类的间接派生而成为 `IHttpHandler`，而且还直接实现了 `IHttpHandler` 接口。我们不知道为什么 `IHttpHandler` 接口被指定了两次。我们怀疑这只是随着 `IHttpHandler` 接口在 ASP.NET 框架中的使用范围不断扩大而逐步变化的结果。



微软源代码中仍有部分地方假设它处理的是`Page`对象而非`IHttpHandler`实现——在第 17 章讨论控制处理程序选择与执行时，我们将展示其中一个实例。

### 重新创建处理程序工厂

为完善我们的说明，同时也因为这件事很有趣，我们将创建自己的处理程序工厂，用于生成`Page`对象来处理 Web 窗体文件的请求。这相当简单，因为从标记生成和编译类的所有复杂工作都由`System.Web.Compilation`命名空间中的类处理——我们完全不需要干预这些类。虽然实际项目中无需这样做，但这确实展示了请求处理过程（及其模块、处理程序和处理程序工厂组件）在 ASP.NET Framework 中的深入程度。我们并非刻意强调这一点，而是希望通过理解请求处理来深入掌握 ASP.NET Framework。

我们在示例项目中添加了一个名为`WebFormHandlerFactory.cs`的新类文件，并用它定义替代处理程序工厂，如代码清单 16-2 所示。

***代码清单 16-2***. `WebFormHandlerFactory.cs`文件的内容

```
using System.Web;
using System.Web.Compilation;
using System.Web.UI;

namespace Events {
    public class WebFormHandlerFactory : IHttpHandlerFactory {
        public IHttpHandler GetHandler(HttpContext context, string requestType,
                string url, string pathTranslated) {
            Page page = BuildManager.CreateInstanceFromVirtualPath(
                context.Request.Path, typeof(Page)) as Page;
            context.Response.Write(
                string.Format("<div style=\"padding=10px;background-color="
                + "lightgrey;border=thin solid black\">Content from {0}</div>",
                context.Request.Path));
            return page;
        }
        public void ReleaseHandler(IHttpHandler handler) {
            // 不执行任何操作 - 处理程序不会被回收
        }
    }
}
```

我们使用静态方法`BuildManager.CreateInstanceFromVirtualPath`获取 Web 窗体的`Page`对象。内置的`PageHandlerFactory`类使用了该方法的一个重载版本，该版本只能由`System.Web`程序集中的类访问，但公共版本的方法适用于大多数 Web 窗体，并且完全适用于示例项目中的 Web 窗体。

为了能够识别我们的处理程序工厂何时被使用，我们通过`HttpResponse.Write`方法向发送给浏览器的响应中插入一段 HTML 片段。可以看到处理程序工厂类非常简单——内置类也基本如此。（主要区别在于`PageHandlerFactory`实现了`IHttpHandlerFactory`接口的一个内部替代版本，但该版本不适用于非微软用途。）

在代码清单 16-3 中，你可以看到我们如何在`Web.config`文件中注册处理程序工厂。

***代码清单 16-3***. 在`Web.config`文件中注册处理程序工厂

```
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
      <globalization culture="en-US" uiCulture="en-US"/>
    </system.web>

  <system.webServer>
    <modules>
      <add name="ParamsProtection" type="Events.ParamsModule"/>
      <add name="AverageTime" type="Events.AverageTimeModule"/>
      <add name="Locale" type="Events.LocaleModule"/>
    </modules>
    <handlers>
      <add name="WFHandler" path="*.aspx" verb="*" type="Events.WebFormHandlerFactory"/>
    </handlers>
  </system.webServer>
</configuration>
```

`Web.config`文件中的其他条目是在前面章节中添加的——本章唯一需要添加的是`handlers`节和`WebFormHandlerFactory`类的`add`元素。

要测试处理程序工厂，只需从 Visual Studio 启动应用程序。我们将`Default.aspx` Web 窗体设置为启动文件，浏览器发出的初始请求将指向我们的自定义处理程序工厂。结果如图 16-2 所示。

![9781430242543_Fig16-02.jpg](img/9781430242543_Fig16-02.jpg)

图 16-2. 为 Web 窗体文件重新创建处理程序工厂

![image](img/sq.jpg) **提示** 如果遇到查找和加载程序集错误的报告，你需要通过通知区域图标退出 IIS Express。重新启动应用程序后一切应恢复正常。

### 理解页面生命周期

`Page`类定义了自身的生命周期事件，用于标识生成 HTML 响应过程中不同阶段的信号。其中一些事件与 Web 窗体包含的控件生成内容有关。本章将简要介绍控件以描述这些事件，但直到第 3 部分才会深入探讨控件的工作原理。我们在表 16-1 中描述了`Page`类定义的事件（称为页面事件）。

表 16-1. `System.Web.UI.Page`类定义的事件

| 名称 | 描述 |
| --- | --- |
| `PreInit` | 在 ASP.NET Framework 调用`IHttpHandler`接口定义的`ProcessRequest`方法后触发。此事件用于配置页面，通常通过设置与`Page`指令中属性对应的属性值来实现。 |
| `Init` | 在页面中所有控件都已发送`Init`事件后触发。（我们将在本章后面描述控件事件。） |
| `InitComplete` | 在视图状态设置完成后触发。在此事件触发前分配的视图状态数据值将丢失。视图状态功能的详细信息请参见第 18 章，完整介绍见第 3 部分。 |
| `PreLoad` | 在请求中的数据（包括视图状态和表单数据）处理完成后触发。 |
| `Load` | 在`Load`事件发送给 Web 窗体中的控件之前触发。此事件提供了设置控件所需资源（如数据库）的机会。 |
| `LoadComplete` | 在所有控件的事件处理程序执行完成后触发。这包括控件的`Load`事件以及控件发出的任何自定义事件（我们将在本章后面描述）。 |
| `PreRender` | 在从 Web 窗体生成 HTML 响应之前触发。此事件提供了对 Web 窗体内容、可编程 HTML 元素或其包含的控件进行最终调整的机会。 |
| `PreRenderComplete` | 在`PreRender`事件发送给 Web 窗体中包含的控件后调用。我们将在本章后面解释控件事件。 |
| `SaveStateComplete` | 在状态数据（包括视图状态和会话状态）保存后触发。在此事件触发后对状态所做的更改将丢失，但会影响 HTML 响应。 |
| `Unload` | 在 HTML 响应生成后触发，以便释放 Web 窗体使用的任何资源（如数据库连接）。 |
| `Error` | 当 Web 窗体或其包含的控件中出现未处理的异常时触发。我们将在第 21 章中解释 ASP.NET 如何处理错误。此事件可在事件序列中的任何时刻触发。 |



在接下来的章节中，我们将向您展示如何处理这些事件，并解释它们在更广泛的请求生命周期中所处的位置。

### 处理页面事件

我们在 Web 窗体的代码隐藏类中处理页面事件，并且可以使用声明性事件处理程序，就像我们在全局应用程序类中处理请求生命周期事件一样。在清单 16-4 中，您可以看到我们如何在 `Default.aspx.cs` 代码隐藏文件中定义声明性处理程序。

**清单 16-4.** 在 `Default.aspx.cs` 代码隐藏文件中添加声明性事件处理程序

```
using System;
using System.Collections.Generic;
using System.Web.UI;

namespace Events {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<EventDescription> GetEvents() {
            return EventCollection.Events;
        }

        protected void Page_PreInit(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "PreInit");
        }

        protected void Page_Init(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "Init");
        }

        protected void Page_InitComplete(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "InitComplete");
        }

        protected void Page_PreLoad(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "PreLoad");
        }

        protected void Page_Load(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "Load");
        }

        protected void Page_LoadComplete(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "LoadComplete");
        }

        protected void Page_PreRender(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "PreRender");
        }

        protected void Page_PreRenderComplete(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "PreRenderComplete");
        }

        protected void Page_SaveStateComplete(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "SaveStateComplete");
        }

        protected override void Render(HtmlTextWriter writer) {
            EventCollection.Add(EventSource.Page, "Render");
            base.Render(writer);
        }

        protected void Page_Unload(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "Unload");
        }
    }
}
```

代码隐藏类中的声明性处理程序与全局应用程序类中的类似。我们定义的方法名称格式为 `Page_` 后跟事件名称。例如，`Page_Load` 方法就是 `Load` 事件的声明性处理程序。

只有当 Web 窗体中的 `Page` 指令的 `AutoEventWireup` 属性设置为 `true` 时，声明性处理程序才会生效。Visual Studio 在创建新 Web 窗体时默认会设置此属性。例如，这是来自 `Default.aspx` 文件的指令：

```
... <%@ Page Language="C#"AutoEventWireup="true"CodeBehind="Default.aspx.cs"
    Inherits="Events.Default" %> ...
```

如果您启动应用程序，您将在 Visual Studio 输出窗口中看到页面事件的顺序，以及它们与全局应用程序类处理的请求事件之间的关系。（其中一些事件也会显示在 Web 窗体生成的 HTML 中，但仅限于在内容被渲染并发送回浏览器之前触发的事件。）以下是您将看到的输出：

```
Event: Application, BeginRequest
Event: Application, PreRequestHandlerExecute
Event: Page, PreInit
Event: Page, Init
Event: Page, InitComplete
Event: Page, Load
Event: Page, LoadComplete
Event: Page, PreRender
Event: Page, PreRenderComplete
Event: Page, Render
Event: Page, SaveStateComplete
Event: Page, Unload
Event: Application, PostRequestHandlerExecute
Event: Application, EndRequest
```

我们在 `Default.aspx.cs` 代码隐藏文件中定义的方法之一是 `Render`，它不是一个事件处理程序。没有 `Render` 事件，但 `Render` 方法在 `PreRenderComplete` 和 `SaveStateComplete` 事件之间被调用，它负责根据 Web 窗体中的标记生成内容。我们将此方法包含在生命周期中，因为 Web 窗体中包含的所有控件都会调用相同的方法。正如您将看到的，Web 窗体的生命周期与其包含的控件的生命周期紧密相连。

![image](img/sq.jpg) **提示** 请注意，我们尚未向您展示如何使用单个方法处理多个事件。`Page` 类定义了您可以直接使用的事件，但无法区分不同的事件——所有页面事件都接收一个标准的 `EventArgs` 对象，并且对于页面事件，没有与 `HttpContext.CurrentNotification` 属性等效的属性。因此，声明性事件通常用于处理 `Page` 事件。

### 处理控件事件

您会记得，控件是可重用的功能块，用于生成 HTML 片段。我们不想过早深入探讨控件主题，直到第 3 部分，届时我们将开始深入探索控件可以提供的所有功能。然而，控件和 Web 窗体是紧密相连的，如果不查看 `System.Web.UI.Control` 类（所有控件的最终基类）定义的生命周期，就无法描述 `Page` 类定义的生命周期。`Control` 类定义了我们在表 16-2 中展示的事件。

**表 16-2.** 发送给控件的事件

| 名称 | 描述 |
| --- | --- |
| `Init` | 在控件首次初始化时触发。处理此事件以执行基本初始化，例如设置数据库连接。您可以访问有关请求的基本信息，但视图状态和表单数据尚不可用。不要尝试访问其他控件（我们将在第 3 部分中演示），因为它们可能尚未初始化。 |
| `Load` | 在视图状态和表单数据可用时触发。您还可以定位 Web 窗体中的其他控件并与之交互。 |
| `PreRender` | 恰好在调用 `Render` 方法为响应生成 HTML 片段之前触发。处理此事件以设置您想要生成的内容，包括管理您在标记中包含的任何嵌套控件。 |
| `Unload` | 在渲染过程之后调用。处理此事件以释放您一直在使用的任何资源，例如数据库连接。 |

![image](img/sq.jpg) **提示** 有几种不同类型的控件，其中一些定义了额外的生命周期事件。在本章中，我们将仅介绍基本的 `Control` 类。我们将在后续章节中介绍更专门的控件类型时再介绍其他事件。

### 创建一个简单的控件

为了演示控件如何接收生命周期事件，我们使用了 `Web User Control` 项模板，向示例项目添加了一个名为 `ViewCounter.ascx` 的控件。您可以在清单 16-5 中看到 `ViewCounter.ascx` 文件的内容。

**清单 16-5.** `ViewCounter.ascx` 文件的内容


```ascx
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="ViewCounter.ascx.cs" Inherits="Events.ViewCounter" %>
本页面已被浏览 <%: GetCounter() %> 次。
```

在这个用户控件中，我们没有使用任何新技术，但请注意，`AutoEventWireup` 属性已在 `Control` 指令中定义，并设置为 `true`。控件使用声明性处理程序方法来处理其事件，与 `Page` 类一样，此功能由 `AutoEventWireup` 属性控制。

![image](img/sq.jpg) **提示** 你可以将该属性设置为 `false` 并自行设置事件处理程序，但这样做几乎没有优势，因为当多个事件由同一方法处理时，你无法区分它们。

`Control` 和 `Page` 事件之间的相似性不仅仅体现在 `AutoEventWireup` 事件的使用上，如清单 16-6 所示，该清单展示了我们如何在 `ViewCounter.aspx.cs` 代码隐藏文件中使用声明性处理程序。（用户控件代码隐藏类的基类 `UserControl` 派生自 `Control`。）我们将声明性处理程序方法命名为 `Page_<Event>`，尽管我们处理的是控件的代码隐藏类，而不是 Web 窗体。

**清单 16-6.** 在 `ViewCounter.aspx.cs` 代码隐藏文件中使用声明性事件处理程序方法

```csharp
using System;
using System.Web.UI;

namespace Events {
    public partial class ViewCounter : UserControl {

        protected void Page_Init(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Control, "Init");
        }

        protected void Page_Load(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Control, "Load");
            Session["counter"] = ((int)(Session["counter"] ?? 0)) + 1;
        }

        protected void Page_PreRender(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Control, "PreRender");
        }

        protected override void Render(HtmlTextWriter writer) {
            EventCollection.Add(EventSource.Control, "Render");
            base.Render(writer);
        }

        protected void Page_Unload(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Control, "Unload");
        }

        protected int? GetCounter() {
            return Session["counter"] as int? ?? 0;
        }
    }
}
```

我们为表中展示的所有事件声明了处理程序方法，并重写了 `Render` 方法。在用户控件中，`Render` 方法根据 `ASCX` 文件中的标记和代码片段生成 HTML 片段。我们调用了此方法的基类实现，但同时通过示例项目中的 `EventCollection` 类记录了该方法调用。

我们使用 `Page_Load` 方法来递增一个简单的基于会话的计数器。该值通过 `GetCounter` 方法从 `ViewCounter.ascx` 的代码片段中访问。

![image](img/sq.jpg) **提示** `Control` 事件是 `Page` 类定义的事件的一个子集，这看起来可能有些奇怪，但原因在于 `Page` 是 `Control` 的子类。这似乎有悖直觉，因为 Web 窗体包含 `Controls`，但它允许一组高度一致的接口。你将在第 3 部分中看到一个示例，届时我们将展示如何在 Web 窗体中导航内容层次结构。

### 注册并应用控件

在查看控件接收的事件之前，我们必须先注册并应用该控件。在清单 16-7 中，你可以看到我们如何使用 `Register` 指令为控件定义前缀 `Events` 和 `TagName` `Counter`，以及如何使用这些将控件添加到 `Default.aspx` 文件的标记中。

我们为控件分配了一个 `id` 属性值 `counter`，稍后在本章中，当我们想从 Web 窗体代码隐藏文件配置该控件时，将使用此值。

**清单 16-7.** 在 `Default.aspx` 文件中注册并应用用户控件

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Events.Default" %>

<%@ Register TagPrefix="Events" TagName="Counter" Src="~/ViewCounter.ascx" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    ...为简洁起见，省略了头部元素...
</head>
<body>
    <Events:Counter id="counter" runat="server" />
    ...为简洁起见，省略了其他标记...
</body>
</html>
```

用户控件生成的 HTML 片段将被插入到 Web 窗体的整体响应中，但我们想要查看的是记录在 Visual Studio `输出` 窗口中的事件。启动应用程序并请求 `Default.aspx` 文件将生成以下输出：

```
Event: Application, Start
Event: Application, BeginRequest
Event: Application, PreRequestHandlerExecute
Event: Page, PreInit
Event: Control, Init
Event: Page, Init
Event: Page, InitComplete
Event: Page, PreLoad
Event: Page, Load
Event: Control, Load
Event: Page, LoadComplete
Event: Page, PreRender
Event: Control, PreRender
Event: Page, PreRenderComplete
Event: Page, SaveStateComplete
Event: Page, Render
Event: Control, Render
Event: Control, Unload
Event: Page, Unload
Event: Application, PostRequestHandlerExecute
Event: Application, EndRequest
```

你可以看到 `Control` 接收的事件与 `Page` 接收的事件是如何交错出现的，并且所有事件都落在请求生命周期的更广泛范围内。

### 接收控件事件

关于控件事件，我们还没有完全讲完。控件不仅能接收事件，还能触发事件。这个想法源于微软最初构建 ASP.NET 时所采用的类似桌面的开发风格，但至今仍在使用，并且它是在 Web 窗体的不同部分之间传递重要信息的一种非常有效的方式。

同样，我们将在后续章节中深入探讨这个主题。控件通常在 `Page_Load` 事件发生时触发其事件——最常见的情况是当 HTML 表单被提交时。在本章中，我们将保持简单，每当计数器值更新时就触发一个事件。在清单 16-8 中，你可以看到我们如何在用户控件代码隐藏类 `ViewCounter.ascx.cs` 中定义事件以及如何触发它。我们使用了 `Page` 类定义的 `Session` 属性来访问 ASP.NET 会话状态功能，我们将在第 18 章中对此进行详细描述。

**清单 16-8.** 在 `ViewCounter.ascx.cs` 代码隐藏文件中定义并触发事件

```csharp
using System;
using System.Web.UI;

namespace Events {
    public class ViewCounterEventArgs : EventArgs {
        public int Counter {get; set;}
    }

    public partial class ViewCounter : UserControl {
        public event EventHandler<ViewCounterEventArgs> Count;

        protected void Page_Init(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Control, "Init");
        }

        protected void Page_Load(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Control, "Load");
            int count;
            Session["counter"] = count = ((int)(Session["counter"] ?? 0)) + 1;
            if (Count != null) {
                Count(this, new ViewCounterEventArgs { Counter = count});
            }
        }

        protected void Page_PreRender(object sender, EventArgs e) {
            EventCollection.Add(EventSource.Control, "PreRender");
        }
    }
}
```


```csharp
Control, "PreRender");         
}          
protected override void Render(HtmlTextWriter writer) { 
    EventCollection.Add(EventSource.Control, "Render"); 
    base.Render(writer); 
}          
protected void Page_Unload(object sender, EventArgs e) { 
    EventCollection.Add(EventSource.Control, "Unload"); 
}          
protected int? GetCounter() { 
    return Session["counter"] as int? ?? 0; 
}     
} 
}
```

我们定义了一个名为 `Count` 的事件，它会向处理程序发送一个包含最新计数器值的 `ViewCounterEventArgs` 对象。该事件允许我们将控件中发生的关键事件传达给其他相关方。在微软提供的控件中，事件最常见的用途是模拟桌面 UI 风格的交互，但我们可以更广泛地运用这一技术，在控件之间创建复杂的协调机制——我们将在第 3 部分中深入探讨控件的细节。

![image](img/sq.jpg) **提示** 在本章中，你会注意到我们通过将计数变量插入到获取和更新会话状态值的语句中来为其赋值。我们利用了一个较少使用的 C# 特性，该特性允许将同一个值赋给多个变量。例如，`a = b = c = 3` 这条语句会将值 `3` 赋给变量 `a`、`b` 和 `c`。

### 处理控件事件

我们可以通过几种方式处理控件发出的事件。第一种方式是使用标准的 C# 编程式事件处理，在 Web 窗体或我们希望接收事件的控件的代码隐藏类中注册一个方法。为简单起见，我们将在 Web 窗体中处理该事件。你可以在清单 16-9 中看到我们是如何实现这一点的，该清单展示了需要对 `Default.aspx.cs` 文件进行的修改。

**清单 16-9.** 在 `Default.aspx.cs` 文件中以编程方式处理控件事件

```csharp
using System;
using System.Collections.Generic;
using System.Web.UI;

namespace Events {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<EventDescription> GetEvents() {
            return EventCollection.Events;
        }

        protected void Page_PreInit(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "PreInit");
        }

        protected void Page_Init(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "Init");
        }

        protected void Page_InitComplete(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "InitComplete");
            counter.Count += (csrc, cargs) => {
                EventCollection.Add(EventSource.Page,
                    string.Format("Control - Counter: {0}", cargs.Counter));
            };
        }

        // ...为简洁起见，省略了其他声明性处理程序方法...
    }
}
```

我们使用与 `Default.aspx` 文件中元素上定义的 `id` 属性相对应的变量来定位控件：

```xml
<Events:Counter id="counter" runat="server" />
```

在第 12 章中，我们展示了当从 Web 窗体生成类时，这些变量是如何创建的。在本例中，`counter` 变量返回一个 `ViewCounter` 对象，我们使用 lambda 表达式来处理控件发出的事件。控件本身会将计数器值插入到 HTML 响应中，因此我们选择在 Web 窗体的代码隐藏类中处理该事件，将值写入 Visual Studio 的 `Output` 窗口。

请注意，我们在收到 `InitComplete` 方法时才设置处理程序。该事件是在 `Init` 事件发送给所有控件之后接收到的，这标志着控件可以开始初始化自身。

这是页面生命周期中最早可以安全开始与控件交互的时间点——再早一些，我们可能会发现控件尚未就绪。这可能会导致异常，或者更常见的是，导致我们的事件处理程序被忽略。

尽管 `InitComplete` 方法是设置处理程序的最早时机，但它并非最常用的方法。控件通常不会在收到 `Load` 事件之前发出它们的事件，因为它们会根据正在处理的请求生成事件。`Page` 对象在控件收到其 `Load` 事件之前会先收到自己的 `Load` 事件，这意味着我们通常可以在 `Page_Load` 方法中设置事件处理程序，如清单 16-10 所示。

**清单 16-10.** 响应 `Load` 事件设置控件事件处理程序

```csharp
protected void Page_Load(object src, EventArgs args) {
    EventCollection.Add(EventSource.Page, "Load");
    counter.Count += (csrc, cargs) => {
        EventCollection.Add(EventSource.Page,
            string.Format("Control - Counter: {0}", cargs.Counter));
    };
}
```

事实上，`Load` 事件被用作在 Web 窗体中执行大多数操作的信号，通常来说，一切都会顺利进行。`Page_Load` 方法使用非常普遍，以至于它是 Visual Studio 默认添加到新代码隐藏类中的唯一方法。

但需要谨慎。虽然大多数情况下 `Load` 事件对于大多数活动都是安全的，但有时你可能会遇到两类问题之一。第一类是，控件在收到其 `Load` 事件时并不一定会发出它们的事件，尽管它们通常都会这样做——控件可能会在响应其收到的任何事件时发出事件。这种情况相当罕见，通常是编写控件的人不了解生命周期事件的表现，但确实会发生。

第二类问题更为常见。当收到 `Load` 事件时，所有控件都已完成了初始化任务。你在代码中对初始化设置所做的任何更改可能不会生效。因此，你可以在收到 `Load` 事件时设置事件处理程序并执行其他配置任务，但要注意，如果未获得预期行为，则可能需要使用 `InitComplete` 方法。

### 使用声明性处理程序

我们可以使用声明性处理程序来接收控件事件，但控件事件的声明性处理程序与我们用于页面和请求事件的处理程序略有不同。首先，我们需要在 Web 窗体的代码隐藏类中定义一个处理程序方法，并移除我们在上一节中设置的编程式处理程序。你可以在清单 16-11 中看到我们对 `Default.aspx.cs` 文件所做的修改。

**清单 16-11.** 为声明性处理程序准备 `Default.aspx.cs` 代码隐藏文件

```csharp
using System;
using System.Collections.Generic;
using System.Web.UI;

namespace Events {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<EventDescription> GetEvents() {
            return EventCollection.Events;
        }

        protected void HandleEvent(object src, ViewCounterEventArgs args) {
            EventCollection.Add(EventSource.Page,
                string.Format("Control - Counter: {0}", args.Counter));
        }

        // ...为简洁起见，省略了声明性处理程序方法...

        protected void Page_Load(object src, EventArgs args) {
            EventCollection.Add(EventSource.Page, "Load");
        }

        // ...为简洁起见，省略了声明性处理程序方法...
    }
}
```

我们从 `Page_Load` 方法中移除了 lambda 表达式事件处理程序，并将其包含的代码转移到了一个名为 `HandleEvent` 的新方法中。



新方法遵循标准的事件处理程序签名，即接收一个 `object` 和事件发送的 `EventArgs` 子类，在本例中为 `ViewCounterEventArgs` 类。控件事件的声明性处理程序方法的名称无关紧要——例如，我们不需要使用像 `Page_` 或 `Application_` 这样的前缀。相反，将方法关联到事件的声明被应用于在 Web Form 的标记中添加该控件的元素。你可以在 清单 16-12 中看到我们如何在 `Default.aspx` 文件中为 `HandleEvent` 方法进行声明。

**清单 16-12.** 为控件事件声明事件处理程序

```
... <Events:Counter id="counter"OnCount="HandleEvent"runat="server" /> ...
```

要声明一个处理程序，我们需要添加一个形式为 `On` 加上事件名称的属性——在本例中是 `OnCount`，因为 `Count` 是 `ViewCounter` 控件定义的事件名称。该属性的值是代码隐藏类中处理程序方法的名称——在我们的例子中是 `HandleEvent`。我们在标记中声明处理程序的原因是，我们可以在一个页面中拥有同一控件的多个实例，每个实例都有自己的一组事件处理程序。

![image](img/sq.jpg) **提示** 你可以指定一个单一方法来处理来自多个控件或同一控件多个实例的事件。如果这样做，你可以使用传递给处理程序方法的 `object` 参数来确定事件来自哪个控件——只需将 `object` 与生成 Web Form 类时为表示该控件而创建的实例变量进行比较即可。

无论我们使用哪种技术来设置处理程序，处理来自用户控件的事件的结果都是相同的。我们接收事件并将消息写入 `Output` 窗口：

```
Event: Application, PreRequestHandlerExecute
Event: Page, PreInit
Event: Control, Init
Event: Page, Init
Event: Page, InitComplete
Event: Page, PreLoad
Event: Page, Load
Event: Control, Load
Event: Page, Control - Counter: 1
Event: Page, LoadComplete
Event: Page, PreRender
Event: Control, PreRender
Event: Page, PreRenderComplete
Event: Page, SaveStateComplete
Event: Page, Render
Event: Control, Render
Event: Control, Unload
Event: Page, Unload
Event: Application, PostRequestHandlerExecute
Event: Application, EndRequest
```

### 理解端到端的 Web 生命周期

我们已经向你展示了 ASP.NET Framework 应用程序的端到端生命周期，从应用程序启动的那一刻开始（当全局应用程序类中的 `Application_Start` 方法被调用时），一直到接收并处理一个 HTTP 请求（该请求由 `HttpApplication` 类中发送给全局应用程序类或模块的事件标记，这些事件导致处理程序的选择和响应的生成）。

如果处理程序是一个 `Page` 对象（当用户请求一个 Web Form 时会发生这种情况），那么我们会看到页面生命周期事件——并且如果 Web Form 包含控件，我们还会看到控件事件——一些事件发送给控件用于其生命周期，另一些则由控件发出以向其他对象发出有趣事件发生的信号。我们已在 图 16-3 中展示了页面和控件事件，以及它们如何融入更广泛的生命周期。

![9781430242543_Fig16-03.jpg](img/9781430242543_Fig16-03.jpg)

图 16-3. 页面和控件生命周期事件

![image](img/sq.jpg) **注意** 为了达到这一点，我们跳过了一些关于控件如何工作的细节，但不用担心。控件是 ASP.NET Web 应用程序中的重要构建块，我们将在第 3 部分中深入探讨它们。

请记住，页面和控件生命周期事件仅用于 Web Forms。这是因为这些事件是由 `Page` 类定义的，而 `Page` 类是用于处理 ASPX 文件请求的默认 `IHttpHandler` 实现。

### 页面上下文

`Page` 类提供了方法和属性来帮助你为 Web Form 生成响应。这包括管理由 Web Form 标记定义的元素和控件。`Page` 类有很多特性，在本节中，我们将向你展示它定义的通用成员。我们将在后续章节中描述其他方法和属性，届时我们会介绍它们所关联的 ASP.NET 功能。

#### 访问上下文对象

`Page` 类的主要目的之一是提供对请求、响应和应用程序状态信息的访问。这通过两种方式实现。第一种方式是通过返回上下文对象的便捷属性——我们在第 13 章中描述了其中大部分，还有一些我们将在后续章节中介绍。我们在表 16-3 中描述了这些便捷属性。

表 16-3. Page 类定义的便捷属性

| 名称 | 描述 |
| --- | --- |
| `Application` | 返回包含应用程序状态数据的 `HttpApplicationState` 对象。参见第 13 章。 |
| `Cache` | 返回应用程序的 `Cache` 对象。详情参见第 20 章。 |
| `Context` | 返回一个 `HttpContext` 对象。 |
| `Items` | 返回仅限于当前页面的数据对象集合，通常用于将数据从页面传递到控件。这与 `HttpContext.Items` 属性引用的集合不同。 |
| `ModelState` | 返回由模型绑定功能创建的数据模型。详情参见第 3 部分。 |
| `Request` | 返回表示正在处理的请求的 `HttpRequest` 对象。 |
| `Response` | 返回包含响应的 `HttpResponse` 对象。 |
| `Server` | 返回包含实用方法的 `HttpServerUtility` 对象。 |
| `Session` | 返回包含会话状态数据的 `HttpSessionState` 对象。参见第 18 章。 |
| `User` | 返回一个实现 `IPrincipal` 接口并描述当前用户的对象。更多详情参见第 25 章和第 26 章。 |
| `ViewState` | 返回与请求关联的视图状态。详情参见第 18 章。 |

`Page` 类并未为 ASP.NET Framework 定义的所有上下文对象提供便捷属性，但你可以通过 `Context` 属性访问其他对象，该属性返回一个 `HttpContext` 对象。例如，没有属性返回与请求关联的 `HttpApplication` 对象，但你可以通过 `Context.ApplicationInstance` 属性获取它。

#### 设置页面指令值

`Page` 类定义了许多属性，你可以使用这些属性来获取在 `ASPX` 文件的 `Page` 指令中指定的属性值。你还可以使用其中一些属性来覆盖某些属性值，并更改请求的处理方式。你不能覆盖所有属性值，尤其是因为其中一些会影响从 Web Form 生成的类的定义。在表 16-4 中，你可以看到 `Page` 指令属性及其对应的 `Page` 属性列表。我们不打算深入讨论这些属性。你可以在表中引用的章节中获得更多详细信息。

[表 16-4.](#9781430242543_Ch16.



### 用于设置页面指令属性值的 Page 类属性

| 指令属性 | Page 属性及说明 |
| --- | --- |
| `Async` | 使用 `AsyncMode` 属性管理异步执行，我们在第 27 章中对此进行了说明。 |
| `AutoEventWireUp` | 没有对应的属性——该属性值在 Web 窗体类编译时使用。 |
| `CodeBehind` | 没有对应的属性——该属性值在 Web 窗体类编译时使用。 |
| `EnableEventValidation` | `Page` 类定义了 `EnableEventValidation` 属性。我们在第 3 部分中介绍了事件验证。 |
| `EnableSessionState` | 没有对应的属性，这是一个问题，因为一旦你在代码隐藏类中访问已禁用会话状态的 Web 窗体的 `Page.Session` 属性，就会抛出异常。要以编程方式判断会话状态是否已禁用，请检查 `Page.Context.Session` 属性是否为 `null`。如果是，则可以认为会话状态已禁用，并且不应尝试访问 `Page.Session` 属性。如果 `Page.Context.Session` 返回一个 `HttpSessionState` 对象，则可以使用 `IsReadOnly` 属性来判断是否可以设置新值。详见第 18 章。 |
| `EnableViewState` | `Page` 类定义了 `EnableViewState` 属性。视图状态功能的详细信息请参见第 18 章。 |
| `EnableViewStateMac` | `Page` 类定义了 `EnableViewStateMac` 属性。视图状态功能的详细信息请参见第 18 章。 |
| `ErrorPage` | `Page` 类定义了 `ErrorPage` 属性。ASP.NET Framework 错误处理的详细信息请参见第 21 章。 |
| `Inherits` | 没有对应的属性——该属性值在 Web 窗体类编译时使用。 |
| `Language` | 没有对应的属性——该属性值在 Web 窗体类编译时使用。 |
| `MasterPageFile` | `Page` 类定义了 `MasterPageFile` 属性。我们在第 13 章中介绍了母版页。 |
| `ValidateRequest` | `Page` 类定义了 `ValidateRequestMode` 属性。请求验证的详细信息请参见第 3 部分。 |
| `ViewStateMode` | `Page` 类定义了 `ViewStateMode` 属性。视图状态功能的详细信息请参见第 18 章。 |
| `ViewStateEncryptionMode` | `Page` 类定义了 `ViewStateEncryptionMode` 属性。视图状态功能的详细信息请参见第 18 章。 |

### 提供 Web 窗体特定信息

`Page` 类定义了提供关于请求的、特定于 Web 窗体工作方式的信息的成员。您可以在表 16-5 中看到最常用的一些成员。

表 16-5. Page 类定义的 Web 窗体特定信息属性

| 名称 | 描述 |
| --- | --- |
| `ClientQueryString` | 返回与请求关联的查询字符串。此属性会移除 ASP.NET Framework 为支持无 Cookie 状态数据等功能而添加的键，因此该属性的值可能与 `HttpRequest.QueryString` 不同。 |
| `Controls` | 返回 Web 窗体中控件的集合。参见第 3 部分。 |
| `IsCallback` | 如果当前请求是由控件回调发起的，则返回 `true`，我们在第 3 部分中对此进行了说明。 |
| `IsCrossPagePostBack` | 如果当前请求是来自另一个 Web 窗体的回发结果，则返回 `true`。详见第 3 部分。 |
| `IsPostBack` | 如果 Web 窗体是作为客户端回发的结果被请求的，则返回 `true`；如果是首次被请求，则返回 `false`。 |
| `IsValid` | 如果页面验证成功，则返回 `true`。详见第 3 部分。 |

#### `IsPostBack` 属性与 HTTP 动词

`IsPostBack` 属性是 `Page` 类定义的最常用的属性。它通常用于区分页面的初始请求和用户通过 HTTP `POST` 请求将表单发送回服务器时生成的请求。这很有用，因为它意味着我们可以根据用户的操作来定制响应——我们稍后将向您展示一个示例。

`IsPostBack` 属性起源于微软试图向 Web 应用程序开发者隐藏 HTTP 细节的时代，并且该属性有一个特性：它并不与 `POST` 请求绑定。当数据被发送到服务器时，`IsPostBack` 属性将为 `true`，即使您使用 `form` 元素上的 `method` 属性覆盖了默认的浏览器行为，使得数据通过 `GET` 请求发送到浏览器。

这意味着您不能依赖 `IsPostBack` 属性来指示您正在处理一个 `POST` 请求。如果这一点很重要，请检查 `HttpRequest.RequestType` 属性的值。

##### GET 和 POST：选择正确的方法

仅仅因为 `IsPostBack` 属性不区分 `GET` 和 `POST` 请求，并不意味着您应该在应用程序中将它们视为相同。

经验法则是，`GET` 请求应用于所有只读信息检索，而 `POST` 请求应用于任何更改应用程序状态的操作。从标准合规性角度来看，`GET` 请求用于安全交互（除了信息检索外没有副作用），而 `POST` 请求用于不安全交互（做出决定或更改某些内容）。这些约定由万维网联盟（W3C）制定，网址为 `www.w3.org/Protocols/rfc2616/rfc2616-sec9.html`。

`GET` 请求是可寻址的——所有信息都包含在 URL 中，因此可以对这些地址添加书签和链接。不要将 `GET` 请求用于更改状态的操作。许多 Web 开发者在 2005 年 Google Web Accelerator 向公众发布时，通过惨痛教训学到了这一点。该应用程序会预取每个页面链接的所有内容，这在 HTTP 中是合法的，因为 `GET` 请求应该是安全的。

不幸的是，许多 Web 开发者忽略了 HTTP 约定，在他们的应用程序中放置了简单的链接，如“删除项目”或“添加到购物车”。混乱随之而来。

有一家公司认为他们的内容管理系统遭到了反复的恶意攻击，因为他们所有的内容不断被删除。他们后来发现，一个搜索引擎爬虫找到了一个管理页面的 URL，并正在爬取所有删除链接。身份验证可能会保护您免受此影响，但它无法保护您免受 Web 加速器的影响。

### 综合运用

为了结束本章，我们将向您展示 `Load` 事件如何最常与 `IsPostBack` 属性结合使用，以改变对客户端响应的性质。这不是一个复杂的示例，但它演示了一种您将在许多 Web 窗体项目中看到的有用技术。

我们在示例项目中添加了一个名为 `PostBack.aspx` 的 Web 窗体，您可以在清单 16-13 中看到该文件的内容。

**清单 16-13.** `PostBack.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="PostBack.aspx.cs" Inherits="Events.PostBack" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
```



```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:PlaceHolder id="firstPH" runat="server">
            <div>
                <input id="firstNumber" runat="server" />
                +
                <input id="secondNumber" runat="server"/>
            </div>
            <button type="submit">计算</button>
        </asp:PlaceHolder>

        <asp:PlaceHolder id="secondPH" runat="server">
            <p>总和为 <span id="result" runat="server"></span></p>
        </asp:PlaceHolder>
    </div>
    </form>
</body>
</html>
```

我们创建了一个简单的计算器 Web 表单，用于收集用户输入的两个数字，并在表单回发到应用程序时将它们相加。我们使用了内置的 `PlaceHolder` 控件在 Web 表单中定义了两个区域。我们将在第 3 部分中全面介绍此控件，但就本章而言，只需知道它定义了 `Visible` 属性即可——当此属性为 `true` 时，控件的内容会添加到响应中；当它为 `false` 时，内容则从响应中省略。

你可以看到我们如何在 `PostBack.aspx.cs` 代码隐藏文件中使用 `Repeater` 控件和 `IsPostBack` 属性，该文件如代码清单 16-14 所示。

***代码清单 16-14***。`PostBack.aspx.cs` 代码隐藏文件的内容

```csharp
using System;

namespace Events {
    public partial class PostBack : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            firstPH.Visible = !(secondPH.Visible = IsPostBack);
            if (IsPostBack) {
                int firstNum = int.Parse(firstNumber.Value);
                int secondNum = int.Parse(secondNumber.Value);
                result.InnerText = (firstNum + secondNum).ToString();
            }
        }
    }
}
```

我们为 `Load` 事件使用了一个声明式处理程序方法。在此方法中，我们将 `IsPostBack` 属性用于两个目的。第一个目的是为两个 `Repeater` 控件设置 `Visible` 属性的值。这确保了当页面首次被请求时，我们显示包含 `input` 元素的内容区域；当我们收到 `POST` 请求时，则显示结果：

```csharp
... firstPH.Visible = !(secondPH.Visible = IsPostBack); ...
```

在一条语句中，我们设置了两个控件的 `Visible` 属性。我们喜欢一步完成此操作，因为这使得代码中控件之间的关系一目了然，有助于确保在将来更新或调试代码时保持控件的可见性。

`IsPostBack` 属性的第二个用途是确保我们仅在用户发送了数据时才尝试获取表单数据值并执行计算。我们在此 Web 表单中执行的计算很简单，但如果我们能避免，就绝不想承担不必要的工作，而 `IsPostBack` 属性让我们能够拆分 `Load` 事件处理程序方法中的代码，以便我们仅在必要时才执行计算。

你可以通过启动应用程序并导航到 `/PostBack.aspx` URL 来测试此示例。在 `input` 字段中输入数字，然后单击 `Calculate` 按钮。你会看到，通过 `Repeater` 控件的 `Visible` 属性（该属性又由 `IsPostBack` 属性设置），为两个请求生成的内容是不同的（如图 16-4 所示）。

![9781430242543_Fig16-04.jpg](img/9781430242543_Fig16-04.jpg)

图 16-4。使用 `IsPostBack` 属性生成不同的响应

![image](img/sq.jpg) **提示** 浏览器窗口中显示的灰色框是由我们自定义的处理程序工厂生成的，我们在本章前面为 `ASPX` 文件设置了该工厂。

这是一个简单的示例，但它展示了一个重要的概念。通过使用 `Page` 类提供的上下文信息，我们使用单个 Web 表单为对同一 URL 的请求生成了两个完全不同的结果。当用户发出初始的 `GET` 请求时，我们生成一个包含 `input` 元素和 `button` 的响应。当用户 `POST` 表单时，我们生成一个包含 `span` 元素的响应。这种灵活性——以及通过 `Page` 类和其他上下文对象提供的丰富上下文信息——是 ASP.NET 框架的核心。

### 总结

在本章中，我们向你展示了 `Page` 类定义的生命周期事件，该类是 Web 表单及其代码隐藏类的基础。我们向你展示了页面事件如何与控件接收和发送的事件交织在一起。我们向你介绍了 `Page` 类提供的一些核心功能，这些功能允许你控制 Web 表单用于生成内容的方式。在本章的最后，我们通过一个简单的演示，展示了如何根据请求的特征完全改变网页生成的响应。

# 第 17 章

![image](img/frontdot.jpg)

## 管理请求执行

在最后几章中，我们向你展示了 ASP.NET 框架如何通过处理过程推送请求，触发事件以便不同的组件能够提供其功能。

在本章中，我们将向你展示中断请求正常流程的技术。中断流程有充分的理由——例如，将用户重定向到另一个页面，或者对选定的请求预先阻止默认的处理程序选择过程。我们描述的每种技术都会改变请求处理的某些方面，我们将解释每种技术的用途、你可能发现其有用的原因以及其局限性。

### 准备示例应用程序

对于本章，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `RequestControl` 的新项目。我们创建了一个名为 `Default.aspx` 的 Web 表单，其内容见代码清单 17-1。

***代码清单 17-1***。`Default.aspx` 文件的内容

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="RequestControl.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <h3>这是 Default.aspx</h3>
        <div>
            <input type="radio" name="choice"
                value="redirect302" checked="checked"/>重定向
        </div>
        <div>
            <input type="radio" name="choice" value="redirect301" />永久重定向
        </div>
        <div>
            <input type="radio" name="choice" value="remaphandler" />重新映射处理程序
        </div>
        <div>
            <input type="radio" name="choice" value="transferpage" />传输页面
        </div>
        <div>
            <input type="radio" name="choice" value="execute" />执行处理程序
        </div>
        <p><button type="submit">提交</button></p>
    </div>
    </form>
</body>
</html>
```

此表单包含一系列单选按钮，描述了控制请求执行的不同方式，以及一个将表单回发到服务器的 `button` 元素。我们没有对默认的代码隐藏类进行任何更改，这意味着提交表单目前没有效果——我们将在介绍每种技术时处理不同的单选按钮。

我们添加了第二个 Web 表单，名为 `SecondPage.aspx`，其内容见代码清单 17-2。此 Web 表单仅包含一条简单的消息，同样，我们没有对默认的代码隐藏文件进行任何更改。



***清单 17-2***。`SecondPage.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SecondPage.aspx.cs" Inherits="RequestControl.SecondPage" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        This is SecondPage.aspx
    </div>
    </form>
</body>
</html>
```

我们还使用通用处理程序项模板添加了一个名为 `CurrentTimeHandler.ashx` 的处理程序。你可以在清单 17-3 中查看 `CurrentTimeHandler.ashx.cs` 文件的内容。

***清单 17-3***。`CurrentTimeHandler.ashx.cs` 的内容

```
using System;
using System.Web;

namespace RequestControl
{
    public class CurrentTimeHandler : IHttpHandler
    {
        public void ProcessRequest(HttpContext context)
        {
            context.Response.ContentType = "text/plain";
            context.Response.Write(string.Format("The time is: {0}",
                DateTime.Now.ToShortTimeString()));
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

该处理程序生成一条包含当前时间的消息。我们在此示例中能够使用如此简单的内容，是因为我们将要研究如何将请求定向到不同目标，而不是对显示的内容感兴趣。

### 使用 URL 重定向

控制响应的最简单方法是将浏览器*重定向*到应用程序的另一部分。重定向会向浏览器返回一个指定了替代 URL 的响应。然后，浏览器向你指定的 URL 发出第二个请求，如图 17-1 所示。

![9781430242543_Fig17-01.jpg](img/9781430242543_Fig17-01.jpg)

图 17-1。URL 重定向

该图展示了一个简单的重定向。浏览器请求 `Default.aspx`，但收到的不是 Web 表单的内容，而是一条重定向指令，该指令指定了 `SecondPage.aspx` Web 表单。然后，浏览器使用这个新 URL 发出第二个请求——在我们的图中是请求 `SecondPage.aspx`——这次它获取到了 Web 表单的内容。

你可以使用两种重定向，它们通过 HTTP 响应的状态码来区分。第一种重定向的状态码为 `302`，表示*临时*重定向。这意味着浏览器应始终请求 `Default.aspx`，即使之前对同一 URL 的请求被重定向到了其他地方。

另一种重定向的状态码为 `301`，表示*永久*重定向。当浏览器收到永久重定向时，它不应在后续请求中再次请求原始 URL——尽管实际上，永久 URL 的实现并不一致，通常被视为等同于临时重定向（但是，你不应在代码中依赖这种等同性）。

在 Web 应用程序开发中，我们通常需要临时重定向，因为重定向是基于请求的某些特征进行的，而这些特征在未来的请求中可能会发生变化，从而需要应用程序做出不同的响应。例如，如果用户请求一个需要身份验证的 URL，但请求中不包含身份验证 cookie，我们可以将浏览器重定向到登录页面。但是，当请求确实包含 cookie 时，我们希望显示内容。

重定向简单且应用广泛，但在考虑使用它们时，有三个问题需要注意。

首先，重定向代价高昂，因为浏览器生成一页内容需要两个完整的请求——一个用于重定向，一个用于内容页面。这意味着你应该谨慎使用重定向，并在规划部署规模时考虑它们产生的负载。

其次，浏览器没有义务发出第二个请求。这意味着你绝不能在应用程序中预先分配资源来期待重定向后的请求。例如，对于图中的场景，当你重定向对 `Default.aspx` 的请求时，可能会想预先从 `SecondPage.aspx` Web 表单生成内容，以此作为性能优化。但第二个请求可能永远不会到达，这样你就会浪费 CPU 来生成响应，浪费内存来存储它，并且通过管理这个过程使你的应用程序变得更加复杂。

最后一个问题是，重定向必须协调一致，尤其是在将它们用作快捷方式向现有应用程序中植入功能时。很容易最终形成一长串重定向链，而没有一个能为浏览器提供要显示的内容。大多数浏览器在报告错误之前只会跟随少量重定向，你应特别小心，不要创建重定向循环。

### 执行 URL 重定向

`HttpResponse` 类提供了一些支持 URL 重定向的便捷方法和属性，我们在表 17-1 中进行了描述。`HttpResponse` 类定义的某些方法与 URL 路由功能相关，我们将在第 23 章和第 24 章中介绍，因此本章不涉及这些内容。

表 17-1。用于重定向请求的 `HttpRequest` 方法

| 名称 | 描述 |
| --- | --- |
| `IsRequestBeingRedirected` | 当请求正在被重定向时返回 `true`。此属性仅在将 `Redirect` 和 `RedirectPermanent` 方法的第二个参数设置为 `false` 以便不立即终止请求处理时有用。 |
| `Redirect(url)` `Redirect(url, end)` | 发送一个状态码为 `302` 的响应，将客户端定向到指定的 URL。第二个参数是一个 `bool` 值，如果为 `true`，则通过调用 `HttpApplication.CompleteRequest` 立即终止请求处理过程。重载版本等同于将第二个参数设置为 `true`。 |
| `RedirectLocation` | 用于在执行手动重定向时设置目标 URL。请参阅本章后面的示例。 |
| `RedirectPermanent(url)` `RedirectPermanent(url, end)` | 与 `Redirect` 方法类似，但发送的响应状态码为 `301`。 |
| `RedirectToRoute(name)` | 发送一个状态码为 `302` 的响应，定向到从路由生成的 URL。有关 URL 路由功能的详细信息，请参阅第 23 章和第 24 章。 |
| `RedirectToRoutePermanent(name)` | 发送一个状态码为 `301` 的响应，定向到从路由生成的 URL。有关 URL 路由功能的详细信息，请参阅第 23 章和第 24 章。 |

当 Web 表单中的表单回发到服务器时，我们在 `Default.aspx.cs` 代码隐藏文件中执行重定向，如清单 17-4 所示。

***清单 17-4***。在 `Default.aspx` 文件中执行重定向

```
using System;

namespace RequestControl
{
    public partial class Default : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (IsPostBack)
            {
                switch (Request.Form["choice"])
                {
                    case "redirect302":
                        Response.Redirect("/SecondPage.
```


```aspx", false); break; case "redirect301": Response.RedirectPermanent("/CurrentTimeHandler.ashx"); break; } } } } ```

我们使用`IsPostBack`属性来判断当前是否处理一个 POST 请求，如果是，则检查表单数据以确定选择了哪个单选按钮。然后调用`Redirect`或`RedirectPermanent`方法，将浏览器重定向到`SecondPage.aspx`Web 窗体或`CurrentTimeHandler`一般处理程序。你可以通过启动应用程序、选择一个单选按钮并点击`Submit`按钮来测试该示例，如图 17-2 所示。

![9781430242543_Fig17-02.jpg](img/9781430242543_Fig17-02.jpg)

图 17-2. 重定向请求

这是在 Web 应用程序中使用重定向的理想场景：我们根据正在处理的请求的某个方面有选择地进行重定向。不要使用重定向来重构应用程序的 URL 架构——当你创建的 Web 窗体总是重定向请求而不检查它时，你就能发现这种情况。请改用 URL 路由功能，我们将在第 23 章和第 24 章中介绍。

**避免扭曲应用程序**

我们的示例从 Web 窗体重定向请求，但你可以在请求处理序列的任何组件中执行重定向：全局应用程序类、模块、处理程序工厂、处理程序、Web 窗体和控件。我们经常看到一些项目，开发者试图通过将重定向代码从 Web 窗体移到处理流程中更早的位置（通常是模块）来减少重定向之前的请求处理量。

这是一种不好的做法，因为它扭曲了请求在应用程序中的自然流程，并且通常意味着需要从 Web 窗体复制代码来测试导致重定向发生的条件。重复的代码难以保持同步，最终会随着模块及其对应的 Web 窗体逐渐偏离而导致问题。

这并不意味着你不应该在其它组件中执行重定向——但只有当重定向是该组件功能的自然组成部分时才这样做。避免创建仅仅为了提升性能而执行重定向的模块或处理程序工厂。如果性能有问题，请考虑使用一些内置的 ASP.NET 功能，例如输出缓存（第 20 章）。

### 手动执行重定向

`Redirect`和`RedirectPermanent`方法是执行重定向的便捷方式，但我们也可以使用`HttpResponse`类定义的属性来手动执行重定向。在清单 17-5 中，你可以看到我们如何更新`Default.aspx.cs`文件中的代码隐藏类来执行手动重定向。

***清单 17-5***. 在 Default.aspx.cs 文件中执行手动重定向

```csharp
using System;

namespace RequestControl {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                switch (Request.Form["choice"]) {
                    case "redirect302":
                        Response.Redirect("/SecondPage.aspx", false);
                        break;
                    case "redirect301":
                        //Response.RedirectPermanent("/CurrentTimeHandler.ashx");
                        Response.RedirectLocation = "/CurrentTimeHandler.ashx";
                        Response.StatusCode = 301;
                        Context.ApplicationInstance.CompleteRequest();
                        break;
                }
            }
        }
    }
}
```

![提示](img/sq.jpg) **提示** 像这样手动控制重定向并没有优势，我们展示这种技术只是为了完整性，并且因为它有点意思。

我们使用`RedirectLocation`属性来指定要将浏览器重定向到的 URL，并使用`StatusCode`属性来设置重定向的类型。我们不希望在设置属性值后请求继续被处理，因此我们调用`HttpApplication.CompleteRequest`方法来终止请求处理过程。

**重定向时终止请求处理**

当你在 Web 窗体代码隐藏类中执行重定向时，终止请求处理是一种良好的做法——当你调用不带第二个参数的`Redirect`和`RedirectPermanent`方法时，就会发生这种情况。

通过终止请求处理，你可以防止模块通过更改正在生成的请求来拦截并覆盖你的重定向。我们不赞成在 Web 窗体中为重定向这样做，因为处理程序（记住`Page`类是一个处理程序）是响应的来源，我们认为处理程序不应该能够否决其它处理程序。（这种做法没有依据——这只是我们对 ASP.NET Framework 请求处理序列中各组件角色的看法。）

同样的策略意味着，如果我们在模块中执行重定向，我们不会终止请求处理——我们倾向于给处理程序一个覆盖重定向的机会。当然，对于出于安全原因执行重定向的模块，我们会破例。当然，你可以自由地形成自己的方法，但请确保一致地应用它，以便在整个应用程序中获得统一的行为。

### 管理处理程序的选择与执行

管理请求流的另一种方法是控制处理程序的选择和执行。这样做的好处是可以避免使用 HTTP 重定向所产生的额外请求，但正如你将了解到的，它也有自身的复杂性。我们将在接下来的章节中解释可用的不同技术，这些技术依赖于`HttpContext`和`HttpServerUtility`类定义的成员。在表 17-2 和表 17-3 中，我们总结了我们将使用的方法和属性。

表 17-2. 管理处理程序选择的 HttpContext 方法和属性

| 名称 | 描述 |
| --- | --- |
| `CurrentHandler` | 返回请求已被转移到的处理程序。 |
| `Handler` | 返回最初被选中为请求生成响应的处理程序。 |
| `PreviousHandler` | 返回请求从中转移出来的处理程序。 |
| `RemapHandler(handler)` | 抢先于标准处理程序选择过程。此方法必须在触发`MapRequestHandler`事件之前调用。 |

表 17-3. 管理处理程序选择和执行的 HttpServerUtility 方法

| 名称 | 描述 |
| --- | --- |
| `Transfer(path)` | 将请求转移到指定路径的处理程序。表单和查询字符串数据会传递给新的处理程序。 |
| `Transfer(path, preserve)` | 将请求转移到指定路径的处理程序。如果`preserve`参数为`true`，则表单和查询字符串数据会传递给新的处理程序。 |
| `Transfer(handler, preserve)` | 将请求转移到指定的处理程序对象。如果`preserve`参数为`true`，则表单和查询字符串数据会传递给新的处理程序。 |
| `Execute(path)` | 从指定路径的处理程序生成响应，而不终止正常的处理序列。请求中的表单和查询字符串数据会传递给该处理程序。 |


| | `Execute(path, preserve)` | 为指定路径从处理程序生成响应，但不终止正常处理序列。如果 `preserve` 参数为 `true`，则请求中的表单和查询字符串数据会传递给处理程序。 |
| | `Execute(path, writer)` | 为指定路径从处理程序生成响应，但不终止正常处理序列。响应会写入指定的 `TextWriter` 对象，而非响应流。请求中的表单和查询字符串数据会传递给处理程序。 |
| | `Execute(path, writer, preserve)` | 为指定路径从处理程序生成响应，但不终止正常处理序列。响应会写入指定的 `TextWriter` 对象，而非响应流。如果 `preserve` 参数为 `true`，则请求中的表单和查询字符串数据会传递给处理程序。 |
| | `Execute(handler, writer, preserve)` | 从指定处理程序生成响应，但不终止正常处理序列。响应会写入指定的 `TextWriter` 对象，而非响应流。如果 `preserve` 参数为 `true`，则请求中的表单和查询字符串数据会传递给处理程序。 |

只要理解这些技术的局限性，以下技巧就会非常有用——同时请记住，对于大多数应用程序而言，我们之前描述的 HTTP 重定向技术可能更易于使用。仅当您的 HTTP 重定向确实存在问题（例如基础设施无法承受额外请求的负载，或目标浏览器/客户端无法可靠地遵循重定向）时，才使用我们下面描述的技术。

### 抢先处理程序选择

控制处理程序的最简单方法是自行选择，这可以通过模块实现。在清单 17-6 中，您可以看到我们添加到示例项目中的新类文件 `HandlerSelectionModule.cs` 的内容，该文件用于定义模块和处理程序。

***清单 17-6***。`HandlerSelectionModule.cs` 文件的内容

```
using System.Web;

namespace RequestControl {
    public class HandlerSelectionModule : IHttpModule {
        public void Init(HttpApplication app) { 
            app.PostResolveRequestCache += (src, args) => {
                if (app.Request.RequestType == "POST") {
                    switch (app.Request.Form["choice"]) {
                        case "remaphandler":
                            app.Context.RemapHandler(new CurrentTimeHandler());
                            break;
                    }
                }
            };
        }
        public void Dispose() {
            // 不执行任何操作
        }
    }
}
```

我们创建了一个名为 `HandlerSelectionModule` 的模块类，并使用 `Init` 方法注册了一个 lambda 表达式作为 `PostResolveRequestCache` 事件的处理程序。这看起来可能是一个奇怪的事件，但希望抢先于默认 ASP.NET 处理程序选择过程的模块必须在 `MapRequestHandler` 事件触发之前完成此操作。在此之后，ASP.NET 将完成其选择，覆盖该选择将导致异常。

我们使用 `HttpContext.RemapHandler` 方法选择处理程序，该方法接受一个 `IHttpHandler` 对象作为参数。在我们的示例中，我们检查某个单选按钮是否被选中，如果被选中，则调用 `RemapHandler` 方法，如下所示：

```
...
app.Context.RemapHandler(new CurrentTimeHandler());
...
```

请注意，我们必须实例化处理程序，而不是使用 `Web.config` 文件来注册类及其使用条件的详细信息。`Web.config` 文件元素由内置的处理程序选择过程使用，当我们抢先选择时，这些元素不可用。

我们需要在 `Web.config` 文件中注册该模块，如清单 17-7 所示。请注意，我们注册的是模块，而不是处理程序。正如我们在第 15 章中解释的，通用处理程序有自己的处理程序工厂，但在我们的示例中，我们绕过了这一点，直接实例化处理程序类。

***清单 17-7***。在 `Web.config` 文件中注册模块

```
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>
  <system.webServer>
    <modules>
      <add name="handlerSelector" type="RequestControl.HandlerSelectionModule"/>
    </modules>
  </system.webServer>
</configuration>
```

在示例中，我们只是创建了 `CurrentTimeHandler` 类的一个实例。该处理程序生成一个包含简单文本消息的响应，表明处理程序选择已被抢先。您可以通过启动应用程序、选中 `Remap Handler` 单选按钮并单击 `Submit` 按钮来测试处理程序抢先。我们的模块将检测到单选按钮的选择，并使用 `RemapHandler` 方法抢先于默认选择过程，如图 17-3 所示。

![9781430242543_Fig17-03.jpg](img/9781430242543_Fig17-03.jpg)

图 17-3。使用模块抢先处理程序选择

我们仅对某些请求抢先选择过程——当请求包含设置为 `remaphandler` 的选择表单值（对应于 Web 表单中的单选按钮）时。

![image](img/sq.jpg) **警告** 您可以看到我们在模块中如何使用 `HttpRequest.RequestType` 属性来确保在处理程序选择之前处理的是 `POST` 请求。这是因为 `GET` 请求的响应可能被浏览器或代理缓存。当使用缓存数据时，我们的应用程序不会收到请求，用户会收到上次的响应——这可能不是我们的应用程序本应生成的响应。（这与输出缓存无关，我们在第 20 章中描述输出缓存。）

### 传输请求

`RemapHandler` 方法的一个限制是，您不能使用它来呈现来自 Web 表单的响应。当您尝试使用一个 Web 表单发送的 `POST` 请求来生成另一个 Web 表单的响应时，`Page` 类会抛出异常。出现异常是因为 `Page` 类执行*请求验证*以尝试保护 Web 应用程序免受恶意行为侵害——我们在第 3 部分中解释了其工作原理。页面验证会生成错误，因为请求包含看起来像攻击的*视图数据*（我们在第 18 章中介绍视图数据功能，并在第 3 部分中深入探讨）。

对此有一些变通方法，但它们涉及创建包装类来隐藏包含问题数据的表单数据（这不是一个好主意）或禁用请求验证（这非常非常糟糕）。

好消息是，我们可以通过将请求*传输*到新的处理程序来避免这些问题。我们通过调用 `HttpServerUtility.Transfer` 方法来执行传输。我们可以传入一个 `IHttpHandler` 对象或文件路径——如果使用文件路径，则使用默认的处理程序选择技术。在清单 17-8 中，您可以看到我们如何在 `Default.aspx.cs` 代码隐藏文件中使用 `Transfer` 方法。我们通过 `Page.Server` 便捷属性获取 `HttpServerUtility` 对象。

***清单 17-8***。在 `Default.aspx.cs` 代码隐藏文件中传输请求

```
using System;

namespace RequestControl {
    public partial class Default : System.Web.UI.
```


```csharp
Page {
    protected void Page_Load(object sender, EventArgs e) {
        if (IsPostBack) {
            switch (Request.Form["choice"]) {
                case "redirect302":
                    Response.Redirect("/SecondPage.aspx", false);
                    break;
                case "redirect301":
                    //Response.RedirectPermanent("/CurrentTimeHandler.ashx");
                    Response.RedirectLocation = "/CurrentTimeHandler.ashx";
                    Response.StatusCode = 301;
                    Context.ApplicationInstance.CompleteRequest();
                    break;
                case "transferpage":
                    Server.Transfer("/SecondPage.aspx");
                    break;
            }
        }
    }
}
```

![image](img/sq.jpg) **提示** `Transfer` 方法有一个重载版本，允许你在将请求传递给新处理程序之前，从请求中移除表单和查询字符串数据。

你可以在图 17-4 中看到，在 Web Form 代码隐藏类中执行传输对请求产生的影响。

![9781430242543_Fig17-04.jpg](img/9781430242543_Fig17-04.jpg)

图 17-4. 传输请求

`Transfer` 方法有几个重要的限制。第一个也是最严重的问题是，在处理程序用于生成响应后，请求生命周期即告终止。这意味着后续的请求生命周期事件不会被触发。ASP.NET 框架将直接跳转到 `LogRequest` 事件，就像你调用了 `HttpApplication.CompleteRequest` 方法一样。任何依赖于你调用 `Transfer` 之后通常会发生的事件的模块，都将无法正常工作。

但是，如果你在原始处理程序生成响应*之后*调用 `Transfer` 方法，客户端将收到来自*两个*处理程序输出的串联结果。实际上，这意味着如果你正在编写一个模块，你需要从 Web Form 代码隐藏类内部或在 `PreExecuteRequestHandler` 事件之前调用 `Transfer` 方法。

你可以使用 `Handler`、`CurrentHandler` 和 `PreviousHandler` 属性获取有关正在用于处理请求的处理程序的信息，所有这些属性都由 `HttpContext` 类定义。

`Handler` 属性返回最初由默认进程或抢占方式选定的 `IHttpHandler` 对象。`CurrentHandler` 返回请求已传输到的 `IHttpHandler` 对象，而 `PreviousHandler` 返回请求从中传输过来的 `IHttpHandler` 对象。

为了演示这些属性的用法，我们在 `SecondPage.aspx` Web Form 中添加了一些元素和代码片段，如清单 17-9 所示。

***清单 17-9***. 向 `SecondPage.aspx` 文件添加元素和代码片段

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SecondPage.aspx.cs" Inherits="RequestControl.SecondPage" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        这是 SecondPage.aspx
        <p>Handler: <%: Context.Handler %> </p>
        <p>CurrentHandler: <%: Context.CurrentHandler %> </p>
        <p>PreviousHandler: <%: Context.PreviousHandler %> </p>
    </div>
    </form>
</body>
</html>
```

要查看这些添加内容的效果，请启动应用程序，选中 `Transfer Page` 单选按钮，然后单击 `Submit` 按钮。`Default.aspx` Web Form 的代码隐藏类将执行到 `SecondPage.aspx` 的传输，并产生如图 17-5 所示的结果。

![9781430242543_Fig17-05.jpg](img/9781430242543_Fig17-05.jpg)

图 17-5. 传输后显示关于处理程序的信息

请注意，图中浏览器显示的 URL 是 `Default.aspx`，尽管内容是由 `SecondPage.aspx` 生成的。与 HTTP 重定向不同，传输完全发生在服务器内部，对浏览器（或用户）是不可见的。

![image](img/sq.jpg) **提示** 一个常见的错误是将 `Handler` 和 `PreviousHandler` 属性视为等同。混淆的产生是因为大多数请求只导致一次传输，这意味着这两个属性返回相同的对象。但是，在请求期间可以多次调用 `Transfer` 方法来创建传输链，并导致 `Handler` 和 `PreviousHandler` 属性返回不同的值。

### 通过显式执行处理程序来组合响应

当你调用 `Transfer` 方法时，你指定的处理程序用于生成响应，然后请求处理终止。`HttpServerUtility` 类还定义了 `Execute` 方法，你可以使用该方法从处理程序生成响应，*而无需*终止请求处理。这允许你从多个处理程序组合响应。

为了演示其工作原理，我们更新了 `HandlerSelectionModule.cs` 类文件中的代码，如清单 17-10 所示。

***清单 17-10***. 在 `HandlerSelectionModule.cs` 文件中使用 `HttpServerUtility.Execute` 方法

```csharp
using System.Web;

namespace RequestControl {
    public class HandlerSelectionModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.PostResolveRequestCache += (src, args) => {
                if (app.Request.RequestType == "POST") {
                    switch (app.Request.Form["choice"]) {
                        case "remaphandler":
                            app.Context.RemapHandler(new CurrentTimeHandler());
                            break;
                        case "execute":
                            string[] paths = { "Default.aspx", "SecondPage.aspx" };
                            foreach (string path in paths) {
                                app.Response.Write(string.Format(
                                    "<div>这是 {0} 的响应</div>", path));
                                app.Server.Execute(path);
                            }
                            app.CompleteRequest();
                            break;
                    }
                }
            };
        }

        public void Dispose() {
            // 不做任何操作
        }
    }
}
```

在此示例中，我们定义了一个 Web Form 路径列表，并依次为每个路径调用 `Execute` 方法。你可以通过启动应用程序，选中 `Execute Handlers` 单选按钮，然后单击 `Submit` 按钮来查看效果。浏览器显示的结果是每个单独处理程序生成的响应的串联。图 17-6 显示了示例中使用的两个 Web Form 的请求处理方式。

![9781430242543_Fig17-06.jpg](img/9781430242543_Fig17-06.jpg)

图 17-6. 使用 `Execute` 方法从多个处理程序组合响应

与所有这些高级技术一样，使用 `Execute` 方法时有一个你需要了解的限制：它仅适用于 `Page` 对象——任何指向其他类型处理程序的路径都将引发异常。这是因为 `Execute` 方法在 ASP.NET 框架中存在已久，并且对 `Page` 类有硬编码的依赖。这并不意味着你不应该使用此方法，但你确实需要确保你了解正在处理的是哪种处理程序。

![image](img/sq.jpg)
```


**提示** 我们在第 20 章的最后一个示例中展示了一种解决此限制的变通方法，但这并非完美方案，应谨慎使用。

还有一点需要注意。调用 `Execute` 方法并不会终止请求处理，这意味着由默认机制选择的处理程序也会生成一个响应，该响应将与您通过 `Execute` 方法使用的处理程序输出拼接在一起。使用 `Execute` 方法时，您通常希望完全控制用于生成响应的处理程序，这就是我们在示例代码中调用 `HttpApplication.CompleteRequest` 方法的原因。

### 综合运用

为了向您提供更多关于如何使用本章技术的示例，我们将重新探讨显示项目中文件内容的想法。这与我们在第 15 章中构建的功能相同，但我们将采用不同的方法来实现，以便能够运用本章介绍的技术。

#### 创建源代码视图处理程序

我们首先创建 `IHttpHandler` 实现，用于显示项目文件的内容。我们添加了一个名为 `SourceViewHandler.cs` 的新类文件，其内容见清单 17-11。

***清单 17-11***. `SourceViewHandler.cs` 类文件的内容

```
using System;
using System.IO;
using System.Web;

namespace RequestControl {
    public class SourceViewHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {

            string reqFilePath = context.Request.FilePath;
            reqFilePath = reqFilePath.Substring(0, reqFilePath.LastIndexOf('.'));

            StreamReader sr =
                new StreamReader(context.Request.MapPath(reqFilePath));

            context.Response.ContentType = "text/plain";
            context.Response.Write("<pre>");
            context.Response.Write(context.Server.HtmlEncode(sr.ReadToEnd()));
            context.Response.Write("</pre>");
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

此处理程序期望接收形如 `Default.aspx.src` 格式的文件请求，它会处理该请求以获取用户想要查看的文件——在此例中为 `Default.aspx`。在清单 17-12 中，您可以看到我们如何在 `Web.config` 文件中注册该处理程序。

***清单 17-12***. 在 `Web.config` 文件中注册处理程序

```
<?xml version="1.0"?>

<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <modules>
      <add name="handlerSelector"
           type="RequestControl.HandlerSelectionModule"/>
    </modules>
    <handlers>
      <add name="SoureView" path="*.src" verb="*"
           type="RequestControl.SourceViewHandler"/>
    </handlers>
  </system.webServer>

</configuration>
```

我们将处理程序设置为接收所有以 `.src` 结尾的文件请求，并支持任何 HTTP 动词。您可以通过启动应用程序并请求诸如 `/Default.aspx.src` 之类的 URL 来测试该处理程序，结果如图 17-7 所示。

![9781430242543_Fig17-07.jpg](img/9781430242543_Fig17-07.jpg)

图 17-7. 显示 Web 表单 ASPX 文件的内容

#### 使用 HTTP 重定向

我们的处理程序将显示项目中任何文件的内容，包括类文件和 `Web.config` 文件。在本节中，我们将使用 HTTP 重定向来排除一般处理程序文件。

当我们收到对 `ASHX` 文件的请求时，我们会将浏览器重定向到所请求的文件。在清单 17-13 中，您可以看到我们如何在 `SourceViewHandler.cs` 文件中应用重定向。

***清单 17-13***. 在 `SourceViewHandler.cs` 文件中使用 HTTP 重定向限制文件类型范围

```
using System;
using System.IO;
using System.Web;

namespace RequestControl {
    public class SourceViewHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {

            string reqFilePath = context.Request.FilePath;
            reqFilePath = reqFilePath.Substring(0, reqFilePath.LastIndexOf('.'));

            if (reqFilePath.ToLower().EndsWith(".ashx")) {
                context.Response.Redirect(reqFilePath);
            }

            StreamReader sr =
                new StreamReader(context.Request.MapPath(reqFilePath));

            context.Response.ContentType = "text/plain";
            context.Response.Write("<pre>");
            context.Response.Write(context.Server.HtmlEncode(sr.ReadToEnd()));
            context.Response.Write("</pre>");
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

在此示例中，重定向特别有用，因为使用 `Web.config` 文件很难达到我们想要的效果。我们可以轻松地为要支持的文件类型创建多个注册，但无法表达要排除的文件类型。

在此示例中，我们检查被请求显示内容的文件类型，如果请求的是通用处理程序文件，则使用重定向，以便直接定位该处理程序本身并用于生成响应。

#### 重新映射处理程序

抢先默认处理程序选择是我们最不常用的技术，但当我们使用它时，通常是为了在不触及脆弱代码的情况下，为我们继承的项目中的 Web 应用程序改造功能。为此，我们将在示例应用程序中添加一个模块，用于拦截 Ajax 请求并返回 JSON 结果。我们添加了一个名为 `AjaxSourceModule.cs` 的新类文件，并定义了如清单 17-14 所示的类。

***清单 17-14***. `AjaxSourceModule.cs` 文件的内容

```
using System.Web;

namespace RequestControl {

    public class RequestedFileInfo {
        public string Name { get; set; }
        public string Path { get; set; }
    }

    public class AjaxSourceModule : IHttpModule {

        public void Init(HttpApplication app) {
            app.BeginRequest += (src, args) => {
                if (IsAjaxRequest(app.Request) &&
                    app.Request.CurrentExecutionFilePathExtension == ".src") {

                    string reqFilePath = app.Request.FilePath;
                    reqFilePath = reqFilePath.Substring(0, reqFilePath.LastIndexOf('.'));

                    app.Context.Items["fileInfo"] = new RequestedFileInfo {
                        Name = reqFilePath,
                        Path = app.Request.MapPath(reqFilePath)
                    };

                    app.Context.RemapHandler(new AjaxSourceHandler());
                }
            };
        }

        private bool IsAjaxRequest(HttpRequest request) {
            return request.Headers["X-Requested-With"] == "XMLHttpRequest"
                || request["X-Requested-With"] == "XMLHttpRequest";
        }

        public void Dispose() {
            // 不执行任何操作
        }
    }

    public class AjaxSourceHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {

            RequestedFileInfo fileInfo = (RequestedFileInfo)context.Items["fileInfo"];

            string response = string.
```



`Format("{{\"name\":\"{0}\", \"path\":\"{1}\"}}", fileInfo.Name, fileInfo.Path);`  
`context.Response.ContentType = "application/json";`  
`context.Response.Write(response);`  

`public bool IsReusable { get { return false; } }`  

我们定义了一个模块，用于处理 `BeginRequest` 事件，并检查请求是否具有与 Ajax 请求相关的特征。如果是，则使用 `RemapHandler` 方法来抢占常规的处理程序选择，以便使用 `AjaxSourceHandler` 对象为请求生成响应。这个处理程序与我们模块定义在同一个类文件中，它通过 `HttpContext.Items` 集合接收要显示的数据，并生成一个包含文件名和路径的简单 JSON 响应。（当然，处理程序也可以直接从请求中获取文件名，但我们只是想演示另一个功能。）

在清单 17-15 中，你可以看到我们如何在 `Web.config` 文件中注册该模块。（我们不需要注册处理程序，因为它只会在模块抢占正常选择过程时用于处理请求。）

**清单 17-15**. 在 `Web.config` 文件中注册 `AjaxSourceModule`

```xml
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <modules>
      <add name="handlerSelector"
           type="RequestControl.HandlerSelectionModule"/>
      <add name="ajaxSourceView"
           type="RequestControl.AjaxSourceModule"/>
    </modules>
    <handlers>
      <add name="SoureView" path="*.src" verb="*"
           type="RequestControl.SourceViewHandler"/>
    </handlers>
  </system.webServer>
</configuration>
```

你可以通过启动应用程序并请求以下 URL 来测试模块和处理程序：

```
http://localhost:<port>/Default.aspx.src?X-Requested-With=XMLHttpRequest
```

其中 `<port>` 替换为 IIS Express 为你的项目使用的端口号。正如我们之前提到的，将 `X-Requested-With` 值添加到查询字符串是一种无需编写任何 JavaScript 代码即可模拟 Ajax 查询的简单方法。

该模块将拦截请求并创建一个 `AjaxSourceHandler` 对象来抢占处理程序选择。浏览器将收到如下 JSON 响应（路径值将根据项目文件的位置而变化）：

```json
{"name":"/Default.aspx", "path":"C:\RequestControl\Default.aspx"}
```

### 执行多个处理程序

为了结束本章，我们将向你展示如何使用三个不同的处理程序组合一个响应，以便并排显示 Web 窗体 `ASPX` 文件的标记及其生成的 HTML。为什么是三个处理程序？因为我们使用另一个 Web 窗体来显示执行原始两个处理程序所获得的内容。

#### 创建结果 Web 窗体

我们将首先创建用于并排显示 HTML 和源代码的 Web 窗体。我们使用 Web 窗体而不是处理程序有两个原因。第一个原因是，你只能在 `Page` 对象上使用 `HttpServerUtility.Execute` 方法，我们在本章前面提到过这一点。第二个原因是，与在 C# 类中构建字符串相比，使用 Web 窗体是定义 HTML 更自然的方式。

我们在示例项目中添加了一个名为 `SxSView.aspx` 的 Web 窗体，你可以在清单 17-16 中看到我们创建的标记。

**清单 17-16**. `SxSView.aspx` Web 窗体文件的内容

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SxSView.aspx.cs" Inherits="RequestControl.SxSView" %>

<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div.contentPanel {
            width: 45%; border: thin solid black;
            margin: 10px; padding: 10px;
            float: left; overflow: auto; }
    </style>
</head>
<body>
    <div>
        <div id="htmlPanel" class="contentPanel" runat="server"></div>
        <div id="srcPanel" class="contentPanel" runat="server"></div>
    </div>
</body>
</html>
```

我们创建了一个包含两个 `div` 元素的 HTML 文档，这两个元素都设置了 `runat` 属性为 `server`，以便我们能够在代码隐藏类中操作这些元素。你可以在清单 17-17 中看到代码隐藏文件 `SxSView.aspx.cs` 的内容。

**清单 17-17**. `SxSView.aspx.cs` 文件的内容

```csharp
using System;

namespace RequestControl
{
    public partial class SxSView : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            string html = (string)Context.Items["htmlResponse"];
            string src = (string)Context.Items["sourceResponse"];

            htmlPanel.InnerHtml = html;
            srcPanel.InnerHtml = src;
        }
    }
}
```

当我们收到 `Load` 事件时，我们从 `HttpContext.Items` 集合中检索两个字符串值。键为 `htmlResponse` 的项将是用户请求的 Web 窗体渲染出的 HTML，键为 `sourceResponse` 的项将是 Web 窗体 `ASPX` 文件包含的标记。

我们在这个例子中的目标是安排事务，以便我们拦截对诸如 `Default.aspx.src` 等文件的请求，获取所引用的 ASPX 文件（本例中为 `Default.aspx`）中包含的标记及其生成的 HTML，将标记和 HTML 放入 `Items` 集合中，然后从 `SxSView.aspx` Web 窗体生成另一个 HTML 响应，并将其返回给用户。

![image](img/sq.jpg) **提示** 有两个 `Items` 集合——一个由 `HttpContext` 类定义，另一个由 `Page` 类定义。`HttpContext.Items` 集合通常用于将数据值从模块和处理程序工厂传递给处理程序。`Page.Items` 集合通常用于将数据从 Web 窗体代码隐藏类传递给 Web 窗体包含的控件。一个常见的错误是将数据添加到 `HttpContext.Items` 集合，却试图从 `Page.Items` 中检索它。

#### 准备源处理程序

我们将重用上一节中定义的 `SourceViewHandler` 类。这个类实现了 `IHttpHandler` 接口，但 `Execute` 方法仅适用于 `Page` 类，这意味着我们需要进行一个小的调整，你可以在清单 17-18 中看到。

**清单 17-18**. 在 `SourceViewHandler.cs` 文件中准备处理程序

```csharp
using System;
using System.IO;
using System.Web;
using System.Web.UI;

namespace RequestControl
{
    public class SourceViewHandler : Page, IHttpHandler
    {
        public override void ProcessRequest(HttpContext context)
        {
            string reqFilePath = context.Request.FilePath;
            reqFilePath = reqFilePath.Substring(0, reqFilePath.LastIndexOf('.'));

            if (reqFilePath.ToLower().EndsWith(".ashx"))
            {
                context.Response.Redirect(reqFilePath);
            }

            StreamReader sr =
                new StreamReader(context.Request.MapPath(reqFilePath));

            context.Response.ContentType = "text/plain";
            context.Response.Write("<pre>");
            context.Response.Write(context.Server.HtmlEncode(sr.ReadToEnd()));
            context.Response.
```



```csharp
Write("</pre>");        
}        
//public bool IsReusable {        
//    get { return false; }        
//}    
} 
```

我们让处理程序成为`Page`的子类。这是一个糟糕的权宜之计，但它绕过了`Execute`方法的限制，且不影响处理程序的功能。我们不得不注释掉`IsReusable`属性的实现，因为`Page`类被设计为阻止子类重写它——但我们*能够*重写`ProcessRequest`方法，而这正是编写处理程序时最重要的部分。

![image](img/sq.jpg) **注意** 这确实是一个糟糕的权宜之计——比表面看起来更糟。`Page`类庞大且复杂，在此示例中，我们承担了实例化它的开销，尽管并未从其任何功能中受益。我们不建议在实际项目中这样做。

### 创建并排处理程序

现在我们可以创建处理程序，它将协调我们正在构建的并排视图的组成。我们在示例项目中添加了一个名为`SxSHandler.cs`的新类文件，你可以在清单 17-19 中看到我们定义的类。

***清单 17-19***。`SxSHandler.cs`文件的内容

```csharp
using System.IO;
using System.Web;

namespace RequestControl {
    public class SxSHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {

            string reqFilePath = context.Request.FilePath;
            reqFilePath = reqFilePath.Substring(0, reqFilePath.LastIndexOf('.'));

            StringWriter htmlResponseString = new StringWriter();
            StringWriter sourceResponseString = new StringWriter();

            context.Server.Execute(reqFilePath, htmlResponseString);
            context.Server.Execute(new SourceViewHandler(), sourceResponseString, true);

            context.Items["htmlResponse"] = htmlResponseString.ToString();
            context.Items["sourceResponse"] = sourceResponseString.ToString();

            context.Server.Execute("/SxSView.aspx");
            context.ApplicationInstance.CompleteRequest();
        }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

我们使用接受`TextWriter`参数的`Execute`方法版本来获取 Web 窗体的标记和 HTML。我们使用`StringWriter`对象，这样`Execute`方法从每个处理程序获取的响应就可以作为字符串使用，而不是直接写入响应。

要获取 Web 窗体的 HTML，我们只需调用 ASPX 文件的`Execute`方法，如下所示：

```csharp
...
context.Server.Execute(reqFilePath, htmlResponseString);
...
```

我们依赖内置的处理程序选择过程来为 Web 窗体文件找到合适的处理程序并生成响应。然而，当需要从`SourceViewHandler`类获取响应时，我们必须采用不同的方法：

```csharp
...
context.Server.Execute(new SourceViewHandler(), sourceResponseString, true);
...
```

我们可以通过将`SourceViewHandler`类派生自`Page`来绕过`Execute`方法仅限`Page`的限制，但前提是我们自己实例化该对象并将其传递给`Execute`方法。如果我们让默认的选择过程根据请求路径来定位处理程序，就会出错，因为`Execute`方法对处理程序类的实例化方式有一些硬编码的假设——由于`SourceViewHandler`实际上并不是 Web 窗体的代码隐藏类，我们违反了这些假设，从而产生异常。

一旦我们获得了包含标记和 HTML 的字符串值，就将数据存储在`HttpContext.Items`集合中，然后调用`Execute`方法从`SxSView.aspx` Web 窗体生成响应，并依赖默认的选择过程来定位处理程序。

在这种情况下，我们不必担心`Execute`方法的限制，因为我们确实是在处理一个标准的 Web 窗体。`Execute`调用的结果会自动写入响应，然后我们调用`HttpApplication.CompleteRequest`方法来阻止任何其他处理程序用于生成响应。

我们必须在`Web.config`文件中注册该处理程序，如清单 17-20 所示。

***清单 17-20***。在`Web.config`文件中注册`SxSHandler`类

```xml
<?xml version="1.0"?>

<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <modules>
      <add name="handlerSelector"
           type="RequestControl.HandlerSelectionModule"/>
      <add name="ajaxSourceView"
           type="RequestControl.AjaxSourceModule"/>
    </modules>
    <handlers>
      <add name="SxSView" path="*.aspx.src" verb="GET"
           type="RequestControl.SxSHandler" />
      <add name="SoureView" path="*.src" verb="*"
           type="RequestControl.SourceViewHandler"/>
    </handlers>
  </system.webServer>

</configuration>
```

我们已注册该处理程序，使其用于对以`.aspx.src`结尾的文件名的 GET 请求。ASP.NET 框架按注册顺序评估处理程序，这意味着我们的`SxSHandler`将用于诸如`Default.aspx.src`之类的请求，即使这些请求与我们注册的其他处理程序重叠。

### 测试处理程序

启动应用程序并请求`/Default.aspx.src` URL。我们的`SxSHandler`将用于处理该请求，并使用`Execute`方法创建如图 17-8 所示的输出。

![9781430242543_Fig17-08.jpg](img/9781430242543_Fig17-08.jpg)

图 17-8。显示 Web 窗体文件的 HTML 和标记

如你所见，Web 窗体文件生成的 HTML 与用于创建它的标记并排显示。`Execute`方法的限制相当严重，但通过仔细规避这些限制，你可以创建一些有用的功能。

### 总结

在本章中，我们向你展示了一系列不同的技术，用于中断请求在其标准生命周期中的流程。我们向你展示了如何将浏览器重定向到另一个 URL，如何抢先处理程序选择过程，如何将请求转移到不同的处理程序，以及最后如何执行多个处理程序来组合响应。这些技术各有其用途和缺点。请谨慎选择，如有疑问，请从使用标准 HTTP 重定向开始。在下一章中，我们将向你展示 ASP.NET 用于管理 HTTP 请求之间状态的不同功能。

# 第 18 章

![image](img/frontdot.jpg)

## 管理状态数据

在前面的章节中，我们向你展示了 ASP.NET 处理请求的方式。本章的主题是*状态数据*，它允许像 ASP.NET 这样的框架通过一系列无状态的 HTTP 请求来创建应用程序，使我们能够将相关请求关联起来，并存储和检索为用户创建连续性所需的数据。在本章中，我们向你展示无状态 HTTP 请求带来的问题，以及 ASP.NET 为解决该问题提供的不同功能。

### 创建示例应用程序

对于本章，我们使用`ASP.NET 空 Web 应用程序`模板创建了一个名为`State`的新 Visual Studio 项目，并添加了一个名为`Default.aspx`的 Web 窗体（未使用母版页）。你可以在清单 18-1 中看到`Default.aspx`文件的内容。

***清单 18-1***。`Default.aspx`文件的内容



```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs" 
    Inherits="State.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>此页面已显示 <%: GetCounter() %> 次。</div>
    </form>
</body>
</html>
```

这是一个简单的 Web Form，其中包含调用代码隐藏类中 `GetCounter` 和 `GetLastTime` 方法的代码块，如清单 18-2 所示。

**清单 18-2.** `Default.aspx.cs` 文件的内容

```csharp
using System;

namespace State {
    public partial class Default : System.Web.UI.Page {
        private int counter = 0;

        protected int GetCounter() {
            return ++counter;
        }
    }
}
```

代码隐藏类定义了一个名为 `counter` 的 `int` 字段，每次调用 `GetCounter` 方法时，该字段都会递增。其思路是持续记录 `Default.aspx` 被显示的次数，但正如你将了解到的，这段代码存在一个问题，它直接触及了 Web Form 工作方式的核心。

### 理解状态数据

如果你启动示例应用程序，会看到一个简单的计数器，告诉你 Web Form 被显示了多少次，如图 18-1 所示。

![9781430242543_Fig18-01.jpg](img/9781430242543_Fig18-01.jpg)

图 18-1. 运行示例应用程序

但我们遇到了一个问题：无论你重新加载或请求页面多少次，计数器*始终*显示值为 1。这是 ASP.NET 框架新手开发者最常遇到的问题，被称为*状态丢失问题*。

在第 12 章中，我们向你展示了 ASP.NET 框架如何从 Web Form 和代码隐藏类创建 C# 类。并且，正如我们在第 15 章中所解释的，会创建该类的一个新实例来处理每个请求。如果你习惯于 C# 编程，这可能会违反直觉，因为通常你会希望尽量减少创建的对象数量以提高性能。

在 ASP.NET 框架中，对象的创建和销毁是在简单性和性能之间进行权衡——创建多个处理程序对象可以同时处理对同一 Web Form 的多个请求。如果使用单个对象，我们就必须处理线程安全、信号量以及并行编程的其他方面问题（我们稍后会再讨论这个问题）。

由于每个请求都会获得 Web Form 处理程序的一个新实例，因此我们也会获得一个新的 `counter` 变量，其初始值在类实例化时设置，并且在对象被丢弃之前仅修改一次。对于收到的每个请求，此过程都会重复，因此我们会丢失应用程序的状态，因为每个请求都由 Web Form 类的不同实例处理——这些实例之间不共享实例数据。但别担心——有几种不同的方法可以保存状态，包括一些有用的 ASP.NET 框架功能。

使用 ASP.NET 框架提供的*状态数据管理*功能，可以很容易地避免状态丢失问题并在应用程序中存储状态数据。你应该使用的具体功能取决于你希望数据的作用域：你可以存储应用程序中所有请求共享的数据（*应用程序数据*）、同一用户所有请求共享的数据（*配置文件数据*）、单个会话中所有请求共享的数据（*会话数据*）、两个请求之间共享的数据（*视图数据*），或者浏览器窗口发出的请求之间共享的数据（*Cookie*）。我们将在后续章节中解释所有这些内容。

![image](img/sq.jpg) **警告** 不要试图通过将实例变量设为 `static` 来避免状态丢失问题。这大致相当于使用*应用程序数据*，但它会强制 ASP.NET 框架序列化对变量的访问，从而降低应用程序的性能。如果你确实使用了 `static` 关键字，则需要确保数据安全更新，这意味着要使用并发编程技术（如果你不熟悉并发/并行编程，使用这些技术会很危险）。

在决定使用哪种状态数据时，请考虑数据所需的作用域（全局可用、每个用户唯一、每个会话唯一或每个请求唯一）以及数据需要持久化的程度。我们为你展示了存储某些类型状态数据的不同选项，你选择的技术需要在性能和弹性之间取得平衡。

没有一种单一的状态机制能满足所有可能的需求，但在我们自己的项目中，我们经常使用配置文件数据和会话数据，通常存储在 SQL 数据库中（我们将在本章后面展示如何设置）。我们很少使用应用程序数据，并且对视图数据所需的额外流量持谨慎态度。简而言之，我们倾向于优先考虑弹性而非性能，并建议你采取类似的立场。我们发现，扩展数据库通常比处理所有可能因将状态数据存储在内存中而导致的数据丢失场景要容易得多。

### 存储应用程序数据

当你存储*应用程序数据*时，无论正在处理哪个请求，该数据在整个应用程序中都是可用的。在清单 18-3 中，你可以看到我们如何更新 `Default.aspx.cs` 代码隐藏文件以使用应用程序数据功能。

**清单 18-3.** 更新代码隐藏类以使用应用程序数据

```csharp
using System;

namespace State {
    public partial class Default : System.Web.UI.Page {

        protected int GetCounter() {
            Application.Lock();
            int result = (int)(Application["counter"] ?? 0);
            Application["counter"] = ++result;
            Application.UnLock();
            return result;
        }
    }
}
```

我们通过 `Application` 属性访问应用程序数据功能，该属性继承自 `System.Web.UI.Page` 基类，或来自 `HttpContext` 对象的同名属性（我们在第 13 章中描述过）。`Application` 属性返回一个 `System.Web.HttpApplicationState` 对象，我们可以用它来存储和检索数据。

![image](img/sq.jpg) **警告** 我们通过 `Application` 属性存储的数据保存在内存中，当应用程序停止或重启时会丢失。ASP.NET 还支持应用程序缓存功能，该功能也使状态数据在整个应用程序中可用，但提供了定义策略以从缓存中逐出数据以释放内存的支持。详情请参见第 20 章，包括关于何时使用应用程序状态以及何时使用应用程序缓存的指导。

`HttpApplicationState` 对象存储键/值对。你可以使用类似数组的索引器来存储和检索数据值，如下所示：

```csharp
...
Application["counter"] = ++result;
...
```

此语句将一个新值赋给键为 `counter` 的应用程序数据值。当你检索应用程序数据属性时，你将收到一个 `object`，必须将其强制转换或转换为你可以使用的类型，如下所示：

```csharp
...
int result = (int)(Application["counter"] ?? 0);
...
```

![image](img/sq.jpg) **警告** 使用 `string` 键和 `object` 值意味着应用程序中所有使用应用程序数据的代码都必须就每个存储键的含义和类型达成一致。



我们建议您使用一个强类型辅助类，类似于我们在第 7 章中为`SportsStore`应用引入的那个。测试应用程序数据示例的最佳方法是启动应用程序，并使用两个浏览器窗口请求`Default.aspx` Web 窗体。依次重新加载每个浏览器窗口，您会看到计数器上的效果是累积的——应用程序收到的每个请求，无论来自何处，都会导致计数器更新。

除了数组样式的索引器之外，`HttpApplicationState`类还定义了一些在处理数据值时可能有用的其他成员。我们在表 18-1 中列出了这些成员。（表中还有更多成员，但它们不是特别有用。）

表 18-1. `HttpApplicationState`类定义的选定成员

| 成员 | 描述 |
| --- | --- |
| `AllKeys` | 返回一个包含所有键值的字符串数组。 |
| `Count` | 返回应用程序数据项的数量。 |
| `Clear()` | 从应用程序状态中移除所有数据项。 |
| `Lock()` | 序列化对应用程序数据的访问。 |
| `Remove(key)` | 从应用程序状态中移除具有指定键的项。 |
| `UnLock()` | 解锁应用程序数据，以便可以执行并发更新。 |

在更新应用程序数据值之前，您应该始终调用`Lock`方法，之后调用`UnLock`，就像我们在清单 18-3 中所做的那样。这可以确保您的更新安全地应用，并且不会与其他请求的更新发生冲突。如果您只是读取应用程序数据值，则无需使用`Lock`和`Unlock`——只有在进行更新时才需要。

使用应用程序状态时，还有其他几点需要注意。首先，您应该尽量少地更新应用程序状态。当您调用`Lock`方法时，您强制 ASP.NET Framework 开始对应用程序数据的访问进行排队，这意味着请求将按顺序执行，并且应用程序的性能会急剧下降。

其次，当您执行更新时，请记住在完成后调用`UnLock`。如果不这样做，随着访问应用程序数据的队列不断增长，您的应用程序将逐渐能够处理的请求越来越少。

第三，请记住，每个单独的请求都可以访问相同的数据值。如果您希望每个用户、会话或请求能够拥有自己独特的数据值，则需要选择本章描述的其他状态管理功能之一。

最后，请记住，应用程序数据不是持久化的，当应用程序停止或重新启动时，数据值会丢失。这意味着您不能假设某个键存在值，并且由于任何请求都可以使用任何数据对象修改该值，因此您必须始终检查您收到的对象的类型。我们建议您在辅助类中完成所有这些操作，就像我们在第 7 章中为处理会话数据引入的那个类一样。

当您在应用程序初始化期间设置值，然后在代码中读取这些值而不更新它们时，应用程序数据的效果最好。这避免了序列化更新以及需要使用`Lock`和`UnLock`的问题。设置值的最佳位置是在`Global.asax`文件中，我们在第 13 章中对此进行了描述。

![image](img/sq.jpg) **提示** 我们在示例中选择了一个页面视图计数器，因为它是应用程序数据最常见的用途之一，尽管它为了更新数据值而序列化了每个请求。不要试图以这种方式跟踪页面浏览量。相反，可以看看可用的众多 Web 分析包之一。

这些包通常通过向 Web 窗体添加 JavaScript 来工作，其效果是将跟踪工作从您的服务器卸载到用户的浏览器和分析提供商的服务器基础设施上。其中许多包是免费的。一个很好的起点是 Google Analytics，它易于设置和使用。

### 存储用户数据

我们可以使用*配置文件*功能存储特定于单个用户的数据——从该用户收到的所有请求都可以访问相同的数据值。默认情况下，配置文件数据存储在 SQL 数据库中，这需要一些初始设置，然后我们才能存储任何数据。

![image](img/sq.jpg) **提示** 如果您不想使用数据库，可以实现一个*配置文件提供程序*，它充当 ASP.NET Framework 和您的自定义配置文件数据存储之间的接口。有关详细信息，请参阅 `http://msdn.microsoft.com/en-us/library/0580x1f5(v=vs.100).aspx`。

#### 创建配置文件数据库

Microsoft 提供了一个自动设置配置文件数据库的工具。打开命令提示符并导航到 .NET Framework 安装目录。对我们来说，这个文件夹是 `C:\Windows\Microsoft.NET\Framework\v4.0.30319`，但如果您安装了自我们编写本书以来发布的 .NET Framework 更新，您的文件夹名称可能会略有不同。

![image](img/sq.jpg) **提示** 按照本章中的说明操作将在数据库中创建一些额外的表，这些表不用于配置文件数据。但是，ASP.NET *成员资格*（我们在第 26 章中描述）会使用它们。

运行 `aspnet_regsql.exe`，它在不带任何参数执行时会显示一个向导。在初始向导屏幕中单击`下一步`开始，然后确保选中`为应用程序服务配置 SQL Server`选项，然后再单击`下一步`。此时，系统会提示您输入数据库的详细信息。我们将在本地开发机器上设置数据库，因此在`服务器`字段中输入 `(localdb)\v11.0`，保留`Windows 身份验证`选项，并在`数据库`字段中输入 `Aspnetdb`（不要从下拉列表中选择值，因为我们要创建一个新数据库），如图 18-2 所示。（我们输入的值使用了我们在第 6 章中介绍的 `LocalDB` 功能。）

![9781430242543_Fig18-02.jpg](img/9781430242543_Fig18-02.jpg)

图 18-2. 提供要配置的数据库的详细信息

![image](img/sq.jpg) **注意** 在本章中，我们使用的是经典的数据库架构，它已成为 ASP.NET 的一部分多年。它运行得相当好，但很复杂，并且依赖于仅由 SQL Server 支持的功能。在第 26 章中，我们将向您展示如何使用新的*通用提供程序*数据库，该数据库不需要显式创建架构，并且可以与更广泛的数据库（包括一些托管在云中的数据库）一起使用。

单击`下一步`，然后再次单击`下一步`以浏览屏幕，然后单击`完成`关闭向导。数据库结构将被创建并准备好使用。数据库设置完成后，您可以将其用于支持多个 ASP.NET Framework 应用程序。

#### 检查数据库

检查数据库是否已创建的最简单方法是使用 Visual Studio 的`数据库资源管理器`窗口。单击`连接到数据库`按钮（显示为带有加号的电源线）并填写表单。在`服务器`字段中输入 `(localdb)\v11.0`，然后从`选择或输入数据库名称`下拉列表中选择 `Aspnetdb`（这些是我们上一节中创建数据库时使用的相同设置）。单击`确定`按钮，您将看到数据库的详细信息出现在`数据库资源管理器`窗口中。



您可以展开项目查看数据库的详细信息，如图 Figure 18-3 所示。  
![9781430242543_Fig18-03.jpg](img/9781430242543_Fig18-03.jpg)  
Figure 18-3. 检查数据库是否已正确创建  
![image](img/sq.jpg) **提示** 根据您使用的 Visual Studio 版本，您可能需要为“数据源”字段选择 Microsoft SQL Server 提供程序。

如图所示，向导已创建了多个表，包括我们需要用于存储配置文件数据的表。

#### 配置数据库连接

数据库只需创建一次，但每次创建新项目时，都需要将如何连接数据库的详细信息添加到`Web.config`文件中，该文件是 ASP.NET Framework 应用程序中配置信息的存储库。

为此，我们需要获取数据库的*连接字符串*。右键单击`数据库资源管理器`窗口中的连接项（这是`Tables`、`Views`和其他项目的容器），然后从弹出窗口中选择`属性`。记下表中`连接字符串`行的内容，对我们来说，该内容为：

```
Data Source=(localdb)\v11.0;Initial Catalog=Aspnetdb;Integrated Security=True
```

现在我们有了连接字符串，可以将其添加到`Web.config`文件中，以便 ASP.NET Framework 知道如何找到其数据库。您可以在 Listing 18-4 中看到我们对`Web.config`文件所做的更改。

***Listing 18-4***. 更新`Web.config`以使用 ASP.NET Framework 数据库

```
<?xml version="1.0"?>
<configuration>
    <connectionStrings>
      <add name="profileDb" connectionString="Data Source=(localdb)\v11.0;Initial 
          Catalog=Aspnetdb;Integrated Security=True"
          providerName="System.Data.SqlClient"/>
    </connectionStrings>
  
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
    </system.web>
</configuration>
```

`Web.config`文件具有一个必须遵循的明确定义的架构。顶级元素是`configuration`，它可以包含多个二级元素。我们关注的是`connectionStrings`元素，它定义了数据库的连接信息。

![image](img/sq.jpg) **提示** `Web.config`架构定义了许多不同的元素类型，其中大部分您可能永远不需要使用。我们在本书中介绍了最重要的配置类型，但有关完整列表，请参阅 MSDN 文档：`http://msdn.microsoft.com/en-us/library/ms228147(v=vs.100).aspx`。我们在 Chapter 27 中更详细地描述了`Web.config`文件。

`Web.config`文件的结构有点不一致。用于定义项目集合的元素（包括`connectionStrings`）通过`add`、`remove`和`clear`元素进行配置。`add`元素定义一个新的连接字符串，`remove`元素删除一个，而`clear`元素删除所有已定义的连接字符串。这一点很重要，因为 ASP.NET Framework 配置的某些方面在应用程序启动时会设置默认值，而`remove`和`clear`元素允许您用自己的配置替换这些默认值。我们使用`add`元素定义了一个新的连接字符串，该字符串定义了 Table 18-2 中描述的属性。

Table 18-2. 创建连接字符串时由`add`元素定义的属性

| 属性 | 描述 |
| --- | --- |
| `name` | 为此连接分配一个名称。此名称用于引用该连接，最常见的是在`Web.config`文件的其他地方使用。 |
| `connectionString` | 连接的详细信息。 |
| `providerName` | 将用于连接数据库的类的类型。默认值为`System.Data.SqlClient`。 |

使用表中的描述，您可以看到我们通过`add`元素设置了什么：

```
...
<add name="profileDb" connectionString="Data Source=(localdb)\v11.0;Initial 
    Catalog=Aspnetdb;Integrated Security=True"
    providerName="System.Data.SqlClient"/>
...
```

我们定义了一个名为`profileDb`的连接，使用了从数据库资源管理器获取的连接字符串。我们喜欢指定`providerName`值，即使我们依赖默认值——这仅仅是为了明确我们正在使用对 SQL 连接的内置支持。`SqlClient`类将连接到 SQL Server 数据库，但所有主要的数据库公司都有您可以使用的数据库连接提供程序。Microsoft 发布了一组*通用提供程序*，它们允许您在本地 SQL Server 和托管在 Azure 平台上的数据库之间无缝切换——在 NuGet 上搜索“universal providers”以获取该包。（如果您像我们在 Chapter 10 中那样使用 Azure Web Sites 部署应用程序，则不需要通用提供程序——仅当您想从本地托管的 IIS 服务器连接到 Azure 数据库时才需要。）

![image](img/sq.jpg) **提示** 请小心处理您的数据库连接字符串。我们不得不格式化列表以使其适合页面，因此我们的字符串跨两行显示。在实际项目中不能这样做——`connectionString`值必须在一行上。否则，应用程序启动时会引发错误。

#### 配置配置文件和配置文件属性

下一步是配置配置文件功能，以便 ASP.NET Framework 知道我们希望它使用哪个数据库连接以及支持哪些配置文件属性。在 Listing 18-5 中，您可以看到我们为启用和配置配置文件功能而对`Web.config`文件所做的添加。

***Listing 18-5***. 在`Web.config`文件中配置配置文件功能

```
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="profileDb" connectionString="Data Source=(localdb)\v11.0;Initial 
         Catalog=Aspnetdb;Integrated Security=True"
        providerName="System.Data.SqlClient"/>
  </connectionStrings>

  <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <profile defaultProvider="profileDb">
        <providers>
          <add name="profileDb" connectionStringName="profileDb"
               type="System.Web.Profile.SqlProfileProvider"/>
        </providers>
        <properties>
          <add name="counter" type="int"/>
        </properties>
      </profile>
     
    </system.web>
</configuration>
```

`system.web`属性包含配置 ASP.NET Framework 功能的配置元素，`profile`元素对应于配置文件功能。`profile`元素定义了 Table 18-3 中所示的属性。

Table 18-3. 由`profile`元素定义的属性

| 属性 | 描述 |
| --- | --- |
| `enabled` | （可选）指定是否启用配置文件功能。默认值为`true`。 |
| `defaultProvider` | 指定要用于获取配置文件值的`provider`元素的`name`属性值。此值可以在单个属性上使用`properties`/`add`元素上的`provider`属性进行覆盖。有关详细信息，请参见 Table 18-4。 |

从表中可以看出，我们的`profile`元素使用`defaultProvider`属性来指定我们希望使用其`name`属性为`profileDb`的提供程序来获取配置文件数据值。

`profile`元素包含`providers`和`properties`元素。



提供程序用于定义配置文件数据的来源。与其他类型的状态不同，配置文件数据要求您预先声明要存储的数据项——这正是 `properties` 元素的作用。我们将在后续章节中解释这两个元素。

### 定义配置文件提供程序

`providers` 元素包含 `add`、`remove` 和 `clear` 元素，用于操作提供程序的集合。有一个名为 `AspNetSqlProfileProvider` 的默认提供程序，由 ASP.NET 框架定义。如果您想重用此名称，则需要使用 `clear` 或 `remove` 元素，然后使用 `add` 元素重新定义该值。

我们更倾向于使用自己的名称，并希望保持命名的一致性，因此我们为提供程序使用的名称与它在 `Web.config` 文件的 `connectionStrings` 部分中依赖的连接字符串名称相同。为此，我们定义了以下 `add` 元素：

```
...
<add name="profileDb" connectionStringName="profileDb"
    type="System.Web.Profile.SqlProfileProvider"/>
...
```

`providers` 元素中包含的 `add` 元素与 `connectionStrings` 中的 `add` 元素不同，它定义了一组不同的属性，我们在表 18-4 中进行了描述。

表 18-4. Profile/Providers/Add 元素定义的属性

| 属性 | 描述 |
| --- | --- |
| `name` | 指定此提供程序的名称。通常与 `profile` 元素中的 `defaultProvider` 属性值匹配。 |
| `type` | 指定将被实例化以提供配置文件值的类。我们使用了 `System.Web.Profile.SqlProfileProvider`，它从 SQL 数据库中获取值。您可以实现自己的配置文件提供程序类。有关详细信息，请参阅本章前面的说明。 |
| `connectionStringName` | 指定用于连接数据库的连接字符串的名称。此值对应于 `Web.config` 文件 `connectionStrings` 部分中的一个元素。我们使用了 `profileDb`，这是我们在本章前面设置的。 |
| `applicationName` | （可选）为应用程序指定一个名称。我们在本章前面设置的数据库可用于存储多个 ASP.NET 框架应用程序的数据，此值用于指定当前应用程序数据存储的名称。您可以使用此属性允许两个不同的 ASP.NET 框架应用程序共享相同的配置文件数据。如果省略此属性，将自动生成一个唯一名称。 |
| `commandTimeout` | （可选）指定 SQL 命令超时前的秒数。默认值为 30，表示 30 秒。 |
| `description` | （可选）为提供程序指定描述。很少使用。 |

![image](img/sq.jpg) **提示** 当我们需要区分元素时，我们将使用 `providers`/`add` 这种形式来表示我们正在讨论的是 `providers` 元素中包含的 `add` 元素，而不是，例如，`connectionStrings`/`add`，后者表示 `connectionStrings` 元素中包含的（完全不同的）`add` 元素。

从表中可以看出，我们使用 `add` 元素创建了一个名为 `profileDb` 的提供程序（正如我们提到的，我们喜欢保持所有名称一致），它使用名为 `profileDb` 的连接字符串（非常非常一致），并依赖于内置的 SQL 提供程序类。

### 定义配置文件属性

配置文件功能要求您在 `Web.config` 文件中声明要存储的属性，我们使用 `properties` 元素来完成此操作。以下是我们示例 `Web.config` 文件中定义的元素：

```
...
<properties>
    <add name="counter" type="int"/>
</properties>
...
```

`properties` 元素表示一个集合，因此我们必须使用 `add`、`remove` 和 `clear` 元素来创建所需的数据项。

#### WEB 应用程序项目与 WEB 站点项目

您必须声明要存储的配置文件属性的原因是，将创建一个自定义类来定义您指定的属性。这意味着您不必担心将数据值转换为正确的类型，或使用数组样式索引器中的字符串值来引用属性（您将在本章后面部分看到）。我们不会使用此功能，因为它仅适用于 ASP.NET 框架 *Web 站点* 项目，而我们使用的是 *Web 应用程序* 项目。

几年前，微软试图更新 ASP.NET 框架项目的创建和编译方式，并引入了 *Web 站点* 项目来取代现有的 *Web 应用程序* 项目模板。Web 站点项目从未真正流行起来，我们现在都重新使用 *Web 应用程序* 项目。您可以在 `http://msdn.microsoft.com/en-us/library/dd547590.aspx` 阅读有关差异的信息。我们认为 *Web 站点* 项目几乎毫无用处，甚至可能很危险——例如，它们鼓励在生产服务器上编辑 Web 应用程序文件，这是我们绝不推荐的做法。

我们从未有过使用 `remove` 和 `clear` 的理由，因为 ASP.NET 框架应用程序中没有定义默认属性——我们只需要使用 `add` 元素，它支持我们在表 18-5 中描述的属性。

表 18-5. Profile/Properties/Add 元素定义的属性

| 属性 | 描述 |
| --- | --- |
| `name` | 正在定义的配置文件属性的名称。 |
| `type` | （可选）属性的类型。如果省略此属性，则默认值为 `String`。正确设置此属性可以更轻松地解析或转换值（如下所示）。 |
| `provider` | （可选）指定此值的提供程序。每个属性可以通过不同的提供程序获取。如果省略此属性，则使用 `profile` 元素上的 `defaultProvider` 属性值。 |
| `allowAnonymous` | （可选）当为 `true` 时，可以从匿名请求访问配置文件属性。默认值为 `false`。有关此设置及其与请求身份验证的关系的更多信息，请参见下文。 |
| `defaultValue` | （可选）如果数据库中未存储该用户的值，则设置分配给该属性的默认值。如果省略此值，将使用属性类型的默认值——`string` 类型为空字符串，`int` 类型为零，依此类推。您也可以将此属性设置为 `Stringnull`，这意味着使用的值将为 `null`。 |
| `readOnly` | （可选）当为 `true` 时，阻止更改该值。默认值为 `false`。 |

查看表格，您可以看到我们使用了 `name` 和 `type` 属性创建了一个名为 `counter` 的配置文件属性，并将其定义为 `int` 类型。我们省略了其他属性，这意味着将使用默认提供程序（因此我们的数据值将从 SQL 数据库中获取），不允许匿名访问该属性，该属性可以被修改，最后，我们没有更改默认值。

### 使用配置文件数据

配置文件数据是每个用户特有的，这意味着我们需要一种方法来指定我们希望在 Web 窗体中处理哪个用户配置文件。在清单 18-6 中，您可以看到我们对 `Default.aspx` 文件所做的添加。

***清单 18-6***. 增强 Default.aspx Web 窗体以准备使用配置文件数据

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="State.Default" %>
```



```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        .nameContainer { margin: 10px 0;}
        input { margin-right: 10px; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
    <div>本页面已显示 <%: GetCounter() %> 次。</div>
    <div class="nameContainer">
        <input id="requestedUser" value="Joe" runat="server" />
        <button type="submit">提交</button>
    </div>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **注意** 配置文件数据可以在 Web Form 或其他处理程序中自由使用，但如果你想在模块中使用配置文件数据，则必须等待 `PostAcquireRequestState` 生命周期事件。详情请参见第 13 章。

我们添加了一个 `input` 元素，用于输入名称，以及一个 `button` 元素，用于将 `form` 数据提交到服务器（同时添加了一些基本的 CSS 来设置元素样式）。

![image](img/sq.jpg) **注意** 在实际项目中，你通常会通过身份验证来识别用户。我们在第 25 章中介绍身份验证，因此我们需要其他方式来识别用户。我们的新元素让我们无需设置身份验证即可提供所需的用户。

在清单 18-7 中，你可以看到我们如何更新了代码隐藏类中的 `GetCounter` 方法，以使用配置文件数据。

**清单 18-7**. 在 `Default.aspx.cs` 代码隐藏文件中使用配置文件数据

```csharp
using System;
using System.Web.Profile;

namespace State {
    public partial class Default : System.Web.UI.Page {
        private string user;

        protected void Page_Load(object sender, EventArgs e) {
            user = Request.Form["requestedUser"] ?? "Joe";
        }

        protected int GetCounter() {
            ProfileBase profile = ProfileBase.Create(user);
            int counter = (int)(profile["counter"]);
            profile["counter"] = ++counter;
            profile.Save();
            return counter;
        }
    }
}
```

在实际项目中，你会通过身份验证过程来识别用户（我们在第 25 章中描述了 ASP.NET Framework 的身份验证功能），但我们将从请求的表单数据中获取用户（如果没有表单数据，则使用默认值）。我们定义了一个名为 `user` 的实例变量，并在 `Page_Load` 方法中设置它。（我们在第 16 章中解释了 `Page_Load` 方法的作用，但目前只需知道，当请求 Web Form 时，`Page_Load` 方法会在 `Default.aspx` 文件中的代码块调用 `GetCounter` 方法之前被调用——这对本例至关重要。）

我们通过 `System.Web.Profile.ProfileBase` 类访问配置文件数据。我们调用静态 `Create` 方法来获取一个 `ProfileBase` 对象，该对象包含指定用户的配置文件数据。在我们的示例中，我们使用了 `user` 值：

```csharp
... ProfileBase profile = ProfileBase.Create(user); ...
```

需要注意的重要一点是，`ProfileBase.Create` 方法不执行任何身份验证，也不要求我们预先设置用户的详细信息。如果这是我们第一次请求某个用户的数据，配置文件系统将为我们在 `Web.config` 文件中定义的每个属性创建数据值，并确保数据存储在数据库中。

我们使用类似数组的索引器从配置文件数据中读取值，就像处理应用程序数据一样，指定属性名称。如果尚未为该用户存储值，则使用我们在 `Web.config` 中指定的 `type` 属性值来设置默认值。对于我们的 `counter` 属性，我们将收到一个值为零的值，因为我们指定了 `type` 值为 `int`。

![image](img/sq.jpg) **提示** 设置 `type` 属性值非常重要。如果我们省略了 `type` 属性，则会使用 `string`，这意味着 counter 属性的默认值将是空字符串（`""`），它无法转换为 `int`，并且会在运行时导致异常。

我们还使用类似数组的索引器来设置配置文件属性的值，但在调用 `Save` 方法之前，值不会更新：

```csharp
... profile["counter"] = ++counter;
profile.Save(); ...
```

这样做的目的是允许我们通过一次数据库更新来更新多个配置文件属性值，但这确实意味着，如果你忘记调用 `Save`，你的更新将会丢失。正如你现在可能预料到的，我们喜欢使用一个辅助类来处理配置文件数据，类似于我们在第 7 章中用于会话数据的辅助类。

除了类似数组的索引器和 `Save` 方法之外，`ProfileBase` 类还定义了表 18-6 中所示的成员。

表 18-6. `ProfileBase` 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `IsAnonymous` | 如果配置文件是针对匿名用户的，则返回 `true`。 |
| `IsDirty` | 如果配置文件中的一个或多个属性已更改，则返回 `true`。你可以使用此属性来避免对 `Save` 方法进行不必要的调用。 |
| `LastActivityDate` | 返回一个 `DateTime`，表示上次读取或修改配置文件的时间。 |
| `LastUpdatedDate` | 返回一个 `DateTime`，表示上次修改配置文件的时间。 |
| `Properties` | （静态）返回配置文件属性的集合。 |
| `UserName` | 返回配置文件所代表的用户的名称。 |
| `Create(name)` / `Create(name, auth)` | 加载指定用户的配置文件。`auth` 参数是一个 `bool`，当为 `true` 时表示用户已通过身份验证，当为 `false` 时表示用户是匿名的。 |
| `Save()` | 保存已更改的配置文件属性值。 |

要查看配置文件数据的工作原理，请启动应用程序并多次单击 `Submit` 按钮。`input` 元素的默认值是 `Joe`。每次提交表单时，用户 `Joe` 的 `counter` 配置文件属性都会递增。

现在，在输入元素中输入 `Bob`，再单击几次 `Submit` 按钮。请注意，页面中显示的计数器已重置。这是因为 `Bob` 有自己的计数器，该计数器与 `Joe` 看到的计数器是分开管理的。作为最终测试，在 `input` 元素中输入 `Joe`，然后再次单击 `Submit`。你将看到显示的计数器从其最后一个值开始继续计数，如图 18-4 所示。

![9781430242543_Fig18-04.jpg](img/9781430242543_Fig18-04.jpg)

图 18-4. 使用配置文件数据存储每个用户的值

### 存储会话数据

当你首次向 ASP.NET Framework 发出请求时，它会创建一个新会话并向响应中添加一个 Cookie。你随后发出的任何请求都包含此 Cookie，从而使 ASP.NET Framework 能够在一组无状态的 HTTP 请求之间建立连续性。从每个浏览器或浏览器窗口发出的请求都是不同会话的一部分，并且每个会话都有固定的（且相对较短的）生命周期。

会话数据在单个会话的所有请求之间共享。不要将会话数据与配置文件数据混淆——一个用户可以有多个并发会话。所有这些会话都将访问相同的配置文件数据，但每个会话都有自己的会话数据。（如果目前这听起来不太合理，请不要担心。本节中的示例将演示其区别。）

![image](img/sq.jpg) **注意** 会话数据可以在 Web Form 或其他处理程序中自由使用，但如果你想在模块中使用会话数据，则必须等待 `PostAcquireRequestState` 生命周期事件。详情请参见第 14 章。



### 处理后的文本

通过 `HttpApplication` 对象访问会话数据时需格外小心。如果请求没有关联的会话数据，将会抛出异常。建议改用 `HttpContext.Session` 属性，如第 13 章所示。

### 使用会话数据

我们通过代码隐藏类从 `Page` 基类继承的 `Session` 属性（或第 13 章中描述的 `HttpContext.Session` 属性）来访问会话数据。`Session` 属性返回一个 `System.Web.SessionState.HttpSessionState` 对象，我们可以使用数组样式的索引器（指定属性名称）来读写会话数据值。为了展示配置文件数据与会话数据的区别，我们对 `Default.aspx` Web 窗体文件进行了修改，如清单 18-8 所示。

***清单 18-8***。更新 Default.aspx Web 窗体以显示配置文件和会话数据

```
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs" 
    Inherits="State.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        .nameContainer { margin: 10px 0;}
        input { margin-right: 10px; }
    </style>
</head>
<body>
    <form id="form1" runat="server">

    <div>
        此页面已为该用户显示 <%: GetUserCounter() %> 次，
        并为本次会话显示 <%: GetSessionCounter() %> 次。
    </div>

    <div class="nameContainer">
        <input id="requestedUser" value="Joe" runat="server" />
        <button type="submit">提交</button>
    </div>

    </form>
</body>
</html>
```

我们在 Web 窗体中修改了描述文本，使其包含两个代码块。第一个调用 `GetProfileCounter` 方法（将显示配置文件数据值），第二个调用 `GetSessionCounter` 方法（将显示会话数据值）。您可以在清单 18-9 的 `Default.aspx.cs` 文件中查看这些方法的实现方式。

***清单 18-9***。更新代码隐藏类以显示配置文件和会话数据

```
using System;
using System.Web.Profile;

namespace State {
    public partial class Default : System.Web.UI.Page {
        private string user;

        protected void Page_Load(object sender, EventArgs e) {
            user = Request.Form["requestedUser"] ?? "Joe";
        }

        protected int GetUserCounter() {
            ProfileBase profile = ProfileBase.Create(user);
            int counter = (int)(profile["counter"]);
            profile["counter"] = ++counter;
            profile.Save();
            return counter;
        }

        protected int GetSessionCounter() {
            int counter = (int)(Session["counter"] ?? 0);
            Session["counter"] = ++counter;
            return counter;
        }
    }
}
```

`GetProfileCounter` 方法包含与上一节中用于读取和更新配置文件属性相同的代码。新增的 `GetSessionCounter` 方法则使用 `Session` 属性访问 `HttpSessionState` 对象，以读写 `counter` 数据项。

与配置文件数据不同，我们无需预先指定会话数据项的名称。这意味着我们无法定义默认值，因此必须检查 `null`——如果请求的数据项在当前会话中未存储任何值，我们将收到 `null`。

![image](img/sq.jpg) **提示** 与其他所有状态管理功能一样，我们不喜欢直接处理对象值或使用字符串请求数据项。在第 7 章中，您可以看到我们为 `SportsStore` 应用程序创建的辅助类示例，该类用于中介并规范化会话数据的访问。我们建议您在项目中考虑使用此类。

启动应用程序即可查看会话状态功能的工作方式。每次重新加载页面或点击 `提交` 按钮时，两个计数器都会递增。如果您打开另一个浏览器窗口并请求 `Default.aspx` Web 窗体，您会看到用户配置文件数据计数器继续递增，但会话计数器被重置，如图 18-5 所示。

![9781430242543_Fig18-05.jpg](img/9781430242543_Fig18-05.jpg)

图 18-5。显示会话和用户配置文件数据

![image](img/sq.jpg) **注意** 您需要打开一个新的浏览器窗口，而不仅仅是同一窗口中的新标签页。会话通过 Cookie 管理，大多数浏览器在标签页之间共享 Cookie，因此它们属于同一会话。

所有会话都有各自的会话数据值，并访问相同的用户配置文件数据。这意味着您可以使用配置文件数据存储长期数据（例如用户的电子邮件或送货地址），并使用会话数据存储短期数据（例如购物车内容）。

### 会话状态请求排队

会话状态可能对性能产生重大影响，因为 ASP.NET 框架会将同一会话的并发请求排队，并逐一处理。当用户从浏览器发出常规 HTTP 请求时，这不是问题，但当您使用 Ajax 在后台发出请求时，就会成为问题。通常您希望同时发出多个请求，但它们在服务器端排队会带来麻烦。

我们将在第 4 部分中再次讨论 Ajax 请求，但您可以通过 `Page` 指令的 `EnableSessionState` 属性为单个 Web 窗体配置会话状态来解决此问题。`EnableSessionState` 值为 `True`（如果从指令中省略该属性，则为默认值）表示启用会话状态，同时请求将被排队。值为 `False` 表示禁用会话状态。这可以防止排队问题，但意味着如果您尝试读取或修改任何会话状态值，将生成异常。您还可以设置 `ReadOnly` 值。这是一种折衷设置，允许您读取但不修改会话数据值。ASP.NET 框架将处理 `ReadOnly` Web 窗体的多个请求，并且仅当需要处理同一会话中 `EnableSessionState` 值为 `True` 的 Web 窗体请求时，才会开始排队。您还可以在 `Web.config` 文件中为整个应用程序禁用会话状态。详情如下。

我们建议在合理的情况下使用 `ReadOnly` 和 `False` 值，以减少潜在的性能问题。如果您发现所有 Web 窗体都在修改会话状态值，则应考虑增加视图状态的使用，以减少会话状态修改的次数，从而允许您更多地使用 `ReadOnly` 和 `False` 会话状态值。

除了允许我们按名称检索和存储会话状态值之外，`Session` 属性返回的 `HttpSessionState` 对象还定义了一些有用的成员，可以更轻松地处理会话数据。我们在表 18-7 中详细列出了这些成员。

表 18-7。HttpSessionState 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `Count` | 返回会话数据项的数量。 |
| `IsCookieLess` | 请求与会话的关联方式：通过向请求添加 Cookie，或向请求 URL 添加信息。 |



当使用请求 URL 选项时，此属性返回 `true`。我们将在本章下一节中向您展示如何通过 `Web.config` 文件进行配置。

| | `IsNewSession` | 如果这是会话的第一次请求，则返回 `true`。 |
| | `IsReadOnly` | 如果会话数据是只读的，则返回 `true`，当 Web Form `Page` 指令中的 `EnableSessionState` 属性设置为 `ReadOnly` 时会发生这种情况。（详情请参阅“会话状态请求排队”侧边栏。） |
| | `Keys` | 返回所有会话状态数据项的键的集合。 |
| | `Mode` | 使用 `System.Web.SessionState.SessionStateMode` 枚举中的值返回会话数据存储方式的详细信息。我们将在本章后面解释不同的存储选项。 |
| | `SessionID` | 返回当前会话的唯一 ID。 |
| | `Abandon()` | 结束当前会话。任何进一步的请求都将导致创建一个新会话。 |
| | `Clear()` | 从当前会话的会话状态中移除所有数据项。 |

### 配置会话数据

我们使用 `sessionState` 元素来更改 `Web.config` 文件中的配置，尽管如果我们对默认配置满意，则无需向 `Web.config` 文件添加任何元素。`sessionState` 元素被添加到 `system.web` 元素中，在清单 18-10 中，您可以看到我们对 `Web.config` 文件所做的更改。

***清单 18-10***。在 `Web.config` 文件中配置会话状态功能

```
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="profileDb" connectionString="Data Source=(localdb)\v11.0;Initial Catalog=Aspnetdb;Integrated Security=True"
        providerName="System.Data.SqlClient"/>
  </connectionStrings>

  <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <profile defaultProvider="profileDb">
        <providers>
          <add name="profileDb" connectionStringName="profileDb"
               type="System.Web.Profile.SqlProfileProvider"/>
        </providers>
        <properties>
          <add name="counter" type="int"/>
        </properties>
      </profile>

      <sessionState timeout="60" />

    </system.web>
</configuration>
```

这是大多数开发人员会进行的配置更改——指定一个时间段（以分钟为单位），如果在此时间段内未收到包含会话 cookie 的请求，会话将被终止，我们通过 `timeout` 属性来实现。`sessionState` 元素定义了其他属性，我们在表 18-8 中进行了描述。其中许多属性与会话数据在服务器上的存储方式有关，我们稍后将详细介绍。

表 18-8。`sessionState` 元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `allowCustomSqlDatabase` | 详情请参见下面的“使用 SQL 数据库”部分。 |
| `cookieless` | 指定如何使用 cookie 将请求与会话关联。默认值为 `AutoDetect`，此时 ASP.NET Framework 将判断浏览器是否支持 cookie，如果不支持，则将会话信息嵌入 URL 中。其他值为 `UseCookies` 和 `UseUri`，分别强制使用 cookie 和 URL。 |
| `cookieName` | 指定存储会话 ID 的 cookie 的名称。默认值为 `ASP.NET_SessionId`。 |
| `mode` | 指定会话数据的存储方式。默认值为 `InProc`，表示会话数据存储在 ASP.NET Framework 应用程序中。其他值为：`Off`（整个应用程序禁用会话状态）、`SQLServer` 和 `StateServer`。有关这些选项的详细信息，请参见下文。 |
| `sqlConnectionString` | 当会话数据存储在 SQL 数据库中时使用，用于指定与数据库服务器连接的详细信息。 |
| `stateConnectionString` | 当会话数据存储在状态服务器中时使用，用于指定与服务器进程连接的详细信息。 |

通过省略除 `timeout` 之外的所有属性，我们接受了在浏览器上存储会话 ID 的默认配置。ASP.NET Framework 会在可能的情况下在 cookie 中设置一个唯一的会话 ID，并使用该 ID 将请求与其会话关联起来。如果浏览器不接受 cookie，则会话信息将被添加到 URL 中。（这是一种不太可靠的机制，并且会导致一些非常难看的 URL——我们尽可能避免这种情况。）

我们还接受了默认的会话数据存储配置，即数据由 ASP.NET Framework 存储在内存中——这就是 `InProc` 选项。这具有简单和快速的优点，但扩展性不太好。如果您有大量会话和大量会话数据项，可能会很快耗尽可用的服务器内存。在接下来的部分中，我们将向您展示可以使用的其他存储技术。

![image](img/sq.jpg) **提示** 如果内置选项不适合您，您还可以创建自定义的会话状态存储机制。更多详情，请参见 `http://msdn.microsoft.com/en-us/library/ms178587(v=vs.100).aspx`。

### 使用状态服务器

ASP.NET Framework 附带一个单独的服务器，可用于存储会话状态，当 `mode` 属性设置为 `StateServer` 时使用。这种方法的优点在于，您可以将会话状态服务器托管在专用机器上，这意味着当 Web Forms 应用程序停止或重启时，会话数据不会丢失。

会话数据仍然存储在内存中——只是另一个进程的内存，该进程可能运行在另一台服务器上。性能不如使用 `InProc` 选项时好，因为数据必须从一个进程发送到另一个进程，可能还要跨网络传输。存储在状态服务器中的数据不是持久的，当状态服务器进程停止时，数据将会丢失。

![image](img/sq.jpg) **提示** 使用状态服务器时，必须确保所有会话数据都可以序列化。有关使对象可序列化的详细信息，请参见 `http://msdn.microsoft.com/en-gb/library/vstudio/ms233843.aspx`。内置类型（如 `int` 和 `string`）已经是可序列化的，无需特殊操作。

如果您的应用程序使用了大量会话状态，并且会话数据突然消失也没关系，那么您应该使用状态服务器。当您仅将会话数据用于生命周期很短且易于重新创建的数据时，通常就是这种情况。在这种情况下，您可以向用户显示一条错误消息，让他们重复他们执行的最后一个操作。这并不理想（并且您不应低估这样惹恼用户的影响），但它可以代表一种相对高性能的路径，用于扩展依赖大量会话状态的 Web 应用程序。

ASP.NET 状态服务器是一个 Windows 服务，作为 .NET Framework 的一部分安装。要启动该服务器，请打开 `Services` 控制面板，找到并启动 ASP.NET 状态服务，如图 18-6 所示。

![9781430242543_Fig18-06.jpg](img/9781430242543_Fig18-06.jpg)

图 18-6。启动 ASP.NET 状态服务

![image](img/sq.jpg) **提示** 如果要在另一台机器上运行状态服务器，还需要执行一些额外的配置步骤。在将要运行该服务的机器上，将注册表属性 `HKLM\SYSTEM\CurrentControlSet\Services\aspnet_state\Parameters\AllowRemoteConnection` 更改为 `1`，并添加一条防火墙规则，允许对端口 `42424` 的传入请求。



现在可以启动服务，并在应用程序中将 `stateConnectionString` 属性指定为 `tcpip=<servername>:42424`。在清单 18-11 中，你可以看到我们如何更新 `Web.config` 文件以使用状态服务器。

**清单 18-11**。配置会话状态以使用状态服务器

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="profileDb" connectionString="Data Source=(localdb)\v11.0;Initial
        Catalog=Aspnetdb;Integrated Security=True"
        providerName="System.Data.SqlClient"/>
  </connectionStrings>

  <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <profile defaultProvider="profileDb">
        <providers>
          <add name="profileDb" connectionStringName="profileDb"
               type="System.Web.Profile.SqlProfileProvider"/>
        </providers>
        <properties>
          <add name="counter" type="int"/>
        </properties>
      </profile>

      <sessionState timeout="60" mode="StateServer"
        stateConnectionString="tcpip=localhost:42424" />

    </system.web>
</configuration>
```

我们将 `mode` 属性设置为 `StateServer`，并使用 `stateConnetionString` 指定了服务器名称和状态服务器运行的端口，默认端口为 `42424`。你可以通过编辑注册表属性 `HKLM\SYSTEM\CurrentControlSet\Services\aspnet_state\Parameters\Port` 来更改端口。

应用程序的运行方式不会有明显变化，但如果你重启应用程序，会话数据将不会丢失。（你需要从任务栏关闭 IIS Express 来模拟应用程序停止运行。）

### 使用 SQL 数据库

如果持久性比性能更重要，则应使用 SQL 数据库来存储会话数据。从数据库读取和写入会话数据速度较慢，但数据在应用程序和数据库服务器重启后仍然存在。

这是我们通常在自己项目中采用的方法。我们倾向于不让用户重复最近的操作，并且我们发现扩展运行数据库的硬件以支持应用程序的请求量既简单又经济高效。尽管 NoSQL 运动令人兴奋，但除了最大的 Web 应用程序之外，所有其他应用程序使用 SQL 数据库都能很好地工作。

![image](img/sq.jpg) **注意** 我们并不反对使用 NoSQL 数据存储，尽管该术语涵盖了如此广泛的方法和技术，以至于用它们不是什么来定义它们正变得笨拙。当项目团队仅仅因为 NoSQL 是新的、不同的而采用它时，我们确实会遇到问题。如果你有非常高的数据和请求量（类似于 Amazon、Google 和 Facebook 处理的那种），*并且*性能比即时数据一致性更重要，那么 NoSQL 路线值得探索。一个不错的起点是 MongoDB（`http://www.mongodb.org`）。在所有其他情况下，你应该坚持使用 SQL。

当我们更多地使用托管/云平台时尤其如此，在这些平台上，可以按需添加额外的服务器容量，而无需资本支出。在接下来的章节中，我们将向你展示如何配置数据库以及如何使用它来存储会话数据。

![image](img/sq.jpg) **注意** 尽管我们讨论的是使会话数据持久化，但会话本身仍然是短暂的。通过使用数据库，我们确保如果应用程序或数据库停止，任何有效的会话在应用程序再次启动时仍然有效。会话仍会像其他存储选项一样过期，并且数据会自动从数据库中删除。

### 创建会话数据库

要设置数据库，我们需要使用与本章前面创建配置文件数据库相同的工具。没有用于设置会话数据库的向导，这意味着我们必须从命令行操作。

打开命令提示符，导航到 `C:\Windows\Microsoft.NET\Framework\v4.0.30319` 目录，请注意，你安装的 .NET Framework 版本可能略有不同，因此可能有一个不同的 `v4.0.xxx` 目录。输入以下命令：

```
.\aspnet_regsql.exe -S "(localdb)\v11.0" -E -ssadd -sstype p
```

`-S` 选项允许我们指定数据库服务器（我们使用的是我们在第 6 章中首次介绍的 LocalDB 功能），`-E` 选项指定应使用 Windows 凭据系统对数据库连接进行身份验证。`-ssadd` 选项用于创建会话数据库，`-sstype` 选项指定我们希望如何存储数据。有三种不同的数据存储方式，我们在表 18-9 中进行了描述。

表 18-9。会话状态数据库的数据存储选项

| 选项 | 描述 |
| --- | --- |
| `t` | 用于管理会话数据的存储过程在名为 `ASPState` 的数据库中创建，但数据本身不会持久化，如果数据库重启，数据将丢失。 |
| `p` | 存储过程和数据都持久化在名为 `ASPState` 的数据库中。数据库服务器重启时数据不会丢失。 |
| `c` | 存储过程和数据在通过 `-d` 选项指定名称的数据库中创建。数据库服务器重启时数据不会丢失。 |

我们使用了 `p` 选项，这意味着我们最终会得到一个名为 `ASPState` 的数据库，该数据库将用于存储数据以及管理这些数据所需的存储过程。

你可以通过在“数据库资源管理器”窗口中添加新连接来检查数据库是否已创建。将服务器名称设置为 `(localdb)\v11.0`，然后从数据库下拉列表中选择 `ASPState`。创建连接后，你将能够在“数据库资源管理器”中展开连接项，并查看表和存储过程，如图 18-7 所示。

![9781430242543_Fig18-07.jpg](img/9781430242543_Fig18-07.jpg)

图 18-7。创建 ASPState 数据库

你可以通过右键单击连接并从弹出菜单中选择 `Properties` 来获取数据库的连接字符串。记下 `Connection String` 字段的值，我们将在下一节中用到它。对于我们的数据库，连接字符串如下：

```
Data Source=(localdb)\v11.0;Initial Catalog=ASPState;Integrated Security=True
```

### 使用会话数据库

剩下的就是更新 `Web.config` 文件，告诉 ASP.NET 框架我们希望使用数据库来存储会话数据。你可以在清单 18-12 中看到我们所做的更改。

**清单 18-12**。配置应用程序以使用会话数据库

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="profileDb" connectionString="Data Source=(localdb)\v11.0;Initial Catalog=Aspnetdb;Integrated Security=True"
        providerName="System.Data.SqlClient"/>
  </connectionStrings>

  <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <profile defaultProvider="profileDb">
        <providers>
          <add name="profileDb" connectionStringName="profileDb"
               type="System.Web.Profile.SqlProfileProvider"/>
        </providers>
        <properties>
          <add name="counter" type="int"/>
        </properties>
      </profile>

      <sessionState mode="SQLServer"
        sqlConnectionString="Data Source=(localdb)\v11.0;Initial Catalog=ASPState;Integrated Security=True" />

    </system.web>
</configuration>
```


```xml
<configuration>
  <system.web>
    <profile>
      <providers>
        <add name="SqlProfileProvider" type="System.Web.Profile.SqlProfileProvider" connectionStringName="profileDb" applicationName="/" />
      </providers>
      <properties>
        <add name="counter" type="int" />
      </properties>
    </profile>
    <sessionState timeout="60" mode="SQLServer" sqlConnectionString="Data Source=(localdb)\v11.0;Integrated Security=True" />
  </system.web>
</configuration>
```

请注意，这与我们从数据库资源管理器中获得的连接字符串并不完全相同。我们必须删除`InitialCatalog`属性。ASP.NET 框架会自动查找名为`ASPState`的数据库，并阻止我们指定其他数据库——我们一直不明白为什么会这样，但 ASP.NET 框架就是这样工作的，我们只能接受。

在我们的示例中，从连接字符串中省略数据库名称是可以的，但如果我们创建了一个自定义名称的数据库，这就会成为问题。如果你需要使用完整的连接字符串来指定数据库的位置，那么你需要将`sessionState`元素上的`allowCustomSqlDatabase`属性设置为`true`，如下所示：

```xml
<sessionState timeout="60" mode="SQLServer" allowCustomSqlDatabase="true"
    sqlConnectionString="Data Source=(localdb)\v11.0;Initial Catalog=ASPState;Integrated
        Security=True" />
```

![image](img/sq.jpg) **注意** 像往常一样，注意不要让连接字符串跨两行——我们别无选择，因为我们必须为页面格式化代码，但你应该确保`sqlConnectionString`属性的整个值都在一行上。

我们的会话数据现在存储在数据库中，并且会在应用程序或数据库服务器重启后继续存在。性能会更差，尤其是与`InProc`选项相比，但我们发现持久性通常更重要。

### 使用视图数据

视图数据允许你通过向发送给浏览器的响应中添加隐藏的 HTML 元素，来为同一个 Web 窗体在请求之间存储数据。你之前遇到过视图状态，当时我们向你展示了其中一个 Microsoft 控件如何使用它来维护自己的状态，这与我们编写的代码是分开的。控件是视图状态最频繁的使用者，我们将在第 3 部分中向你展示如何在你自己的自定义控件中使用它。

![image](img/sq.jpg) **注意** 视图状态是专门为 Web 窗体、母版页和控件指定的。你不能在模块和其他类型的处理程序中使用视图状态数据。

视图状态可能很有用，但需要谨慎且有节制地使用，因为它会添加作为响应一部分发送给客户端的数据——然后在下一个请求中又会被发送回服务器。只有在无法使用会话、配置文件或应用程序状态，*并且*处理的数据量非常小时，才应该使用视图状态。我们很少使用视图状态，但当我们使用时，通常是因为出于性能原因禁用了会话状态（详情请参阅“会话状态请求排队”侧边栏），并且我们只有几个小的数据项需要临时存储。

为了演示视图状态功能，我们修改了简单的示例应用程序。在清单 18-13 中，你可以看到我们对`Default.aspx` Web 窗体文件所做的更改。

***清单 18-13***. 简化 Default.aspx 文件

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Default.aspx.cs"
    Inherits="State.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        button { margin: 10px 0; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            This page has been displayed <%: GetCounter() %> time(s).
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

这个示例中我们不需要指定用户，但我们需要一个按钮来提交表单。视图数据是使用隐藏的`input`元素存储的，这意味着它只在用户向服务器提交表单*并且* Web 窗体包含一个可编程的 HTML `form`元素（即`runat`属性设置为`server`）时才有效。在清单 18-14 中，你可以看到我们如何修改了`Default.aspx.cs`代码隐藏文件以使用视图状态，并删除了不再需要的代码。

***清单 18-14***. 在 Default.aspx.cs 代码隐藏文件中使用视图状态

```csharp
using System;

namespace State {
    public partial class Default : System.Web.UI.Page {
        private int counter;

        protected void Page_Load(object src, EventArgs e) {
            counter = (int)(ViewState["counter"] ?? 0);
            ViewState["counter"] = ++counter;
        }

        protected int GetCounter() {
            return counter;
        }
    }
}
```

代码隐藏类的结构与本章其他示例不同，因为视图状态必须以非常特定的方式使用。

正如你在第 12 章中看到的，ASP.NET 框架将 Web 窗体编译成类，这些类依次使用每个控件、可编程元素和代码块来生成 HTML。我们面临的问题是，视图状态数据在到达`form`元素时就被添加到 HTML 响应中，这发生在我们的代码块被处理之前。这意味着我们需要确保在 HTML 渲染开始之前已经读取并更新了视图状态值。实现这一点的一种方法是依赖`Load`事件。由于视图数据是在`Page_Load`方法中处理的，我们的`GetCounter`方法（从代码块中调用）只需要返回`counter`值。

我们通过从`Page`基类继承的`ViewState`属性来访问视图状态功能，该属性返回一个`System.Web.UI.StateBag`对象。与其他类型的状态管理一样，我们通过使用数组样式的索引器和所需数据项的名称来读写数据值。（并且，和之前一样，我们建议你通过一个辅助类来访问视图状态功能，类似于我们在第 7 章中向你展示的用于处理会话状态数据的类。）除了数组样式的索引器，`StateBag`类还定义了一些在处理视图状态数据时可能有用的其他成员，如表 18-10 所述。

表 18-10. StateBag 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `Count` | 返回视图状态数据项的数量。 |
| `Keys` | 返回视图状态数据项名称的集合。 |
| `Values` | 返回`StateItem`对象的集合，每个对象代表一个视图状态数据项。 |
| `Clear()` | 从视图状态中移除所有数据项。 |
| `Remove(name)` | 从视图状态中移除具有指定名称的数据项。 |
| `IsItemDirty(name)` | 如果具有指定名称的数据项已被修改，则返回`true`。 |

### 配置视图状态

我们使用`Web.config`文件中`system.web`元素包含的`pages`元素来配置视图状态。在清单 18-15 中，我们将`pages`元素添加到了`Web.config`文件中，并指定了它支持的与视图状态相关的三个属性。

***清单 18-15***. 在 Web.config 文件中配置视图状态

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="profileDb" connectionString="Data Source=(localdb)\v11.0;Initial Catalog=Aspnetdb;Integrated Security=True"
        providerName="System.Data.SqlClient" />
  </connectionStrings>
  <system.web>
    <pages enableViewState="true" enableViewStateMac="true" viewStateEncryptionMode="Auto" />
  </system.web>
</configuration>
```


```xml
<configuration>
  <connectionStrings>
    <add name="profileDb" connectionStringName="profileDb" 
         type="System.Web.Profile.SqlProfileProvider"/>
  </connectionStrings>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
    <profile defaultProvider="profileDb">
      <providers>
        <add name="profileDb" connectionStringName="profileDb" 
             type="System.Web.Profile.SqlProfileProvider"/>
      </providers>
      <properties>
        <add name="counter" type="int"/>
      </properties>
    </profile>
    <sessionState timeout="60" mode="SQLServer" allowCustomSqlDatabase="true" 
                  sqlConnectionString="Data Source=(localdb)\v11.0;Initial 
                  Catalog=ASPState;Integrated Security=True" />
    <pages enableViewState="true" enableViewStateMac="true" 
           viewStateEncryptionMode="Auto" />
  </system.web>
</configuration>
```

![image](img/sq.jpg) **提示** 你可以通过使用与 `pages` 元素属性相对应的 `Page` 指令属性，来覆盖单个页面的 `Web.config` 设置。有关这些属性的列表，请参阅第 12 章。

我们在表 18-11 中描述了所使用的三个属性。在每种情况下，我们都使用了默认值。更改默认值通常毫无意义，因为它们启用了视图状态并使其安全。鉴于我们使用默认值，我们在使用 `pages` 元素时通常会省略这些属性（或者完全省略 `pages` 元素）。

表 18-11. `sessionState` 元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `enableViewState` | 指定是否启用视图状态。默认值为 `true`。 |
| `enableViewStateMac` | 当为 `true` 时，ASP.NET Framework 将检查用户是否修改了视图状态数据，并拒绝任何被篡改的请求。默认值为 `true`，你不应禁用此功能，尤其是在部署给用户的应用程序中。 |
| `viewStateEncryptionMode` | 指定视图状态数据的加密方式。三个值分别为 `Always`（始终加密视图状态）、`Auto`（如果 Web 窗体中的控件请求，则加密视图状态数据）和 `Never`（从不加密视图状态数据）。默认值为 `Auto`。 |

### 使用 Cookie

我们也可以使用 Cookie 来存储状态数据。我们很少直接使用 Cookie，因为它们使用起来很麻烦。相反，我们更倾向于使用与会话关联但存储在服务器上的会话数据。在清单 18-16 中，你可以看到我们如何更新 `Default.aspx.cs` 代码隐藏文件，以使用 Cookie 存储显示计数器。

***清单 18-16***. 使用 Cookie 存储状态数据

```csharp
using System;
using System.Web;

namespace State {
    public partial class Default : System.Web.UI.Page {
        private int counter;

        protected void Page_Load(object src, EventArgs e) {
            HttpCookie incomingCookie = Request.Cookies["counter"];
            counter = incomingCookie == null ? 0 : int.Parse(incomingCookie.Value);
            counter++;
            Response.Cookies.Add(new HttpCookie("counter", counter.ToString()));
        }

        protected int GetCounter() {
            return counter;
        }
    }
}
```

我们使用 `Request.Cookies` 属性访问浏览器随请求发送的 Cookie。此属性返回一个 `HttpCookieCollection` 对象，该对象支持数组样式的索引器，允许我们按名称检索 Cookie——我们为 Cookie 使用的名称是 `counter`。

除了数组样式的索引器（也允许你按集合中的位置检索 Cookie）之外，`HttpCookieCollection` 类还定义了表 18-12 中所示的成员。

表 18-12. `HttpCookieCollection` 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `Add(cookie)` | 向集合中添加一个新的 Cookie。 |
| `Clear()` | 移除所有 Cookie。 |
| `CopyTo(array)` | 将 Cookie 复制到一个 `HttpCookie` 数组中。 |
| `Count` | 返回集合中 Cookie 的数量。 |
| `Keys` | 返回 Cookie 名称的集合。 |
| `Remove(name)` | 从集合中移除具有指定名称的 Cookie。 |

单个 Cookie 由 `HttpCookie` 对象表示，该对象定义了我们在表 18-13 中所示的成员。

表 18-13. `HttpCookie` 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `Domain` | 获取和设置与 Cookie 关联的域。 |
| `Expires` | 获取或设置 Cookie 的过期时间。 |
| `HttpOnly` | 获取或设置是否可以通过 Ajax JavaScript 调用访问 Cookie。 |
| `Name` | 获取或设置 Cookie 的名称。 |
| `Secure` | 获取或设置是否应仅通过 SSL 连接发送 Cookie。 |
| `Shareable` | 获取或设置是否应缓存和共享 Cookie 值——我们在第 20 章中讨论缓存。 |
| `Value` | 获取或设置 Cookie 的值。 |

我们不能依赖 Cookie 始终可用——用户可能已禁用 Cookie 或删除了之前存储的 Cookie 数据——因此我们检查是否存在名为 `counter` 的 Cookie 与请求关联。如果存在，我们解析 `Value` 属性：

```csharp
...
HttpCookie incomingCookie = Request.Cookies["counter"];
counter = incomingCookie == null ? 0 : int.Parse(incomingCookie.Value ...
```

要为 Cookie 指定一个值，我们需要访问 `Response.Cookies` 属性返回的 `HttpCookieCollection`，并创建一个新的 `HttpCookie` 对象，然后使用 `Add` 方法将其添加到集合中，如下所示：

```csharp
...
Response.Cookies.Add(new HttpCookie("counter", counter.ToString()));
...
```

当我们作为请求的一部分创建 Cookie 时，我们将在下一个请求中看到我们设置的值。对于我们的计数器，这意味着我们必须始终注意设置一个新值。否则，我们将来会收到带有过期值的请求。

![image](img/sq.jpg) **注意** 我们建议你在 ASP.NET Framework 应用程序中避免使用 Cookie，而改用会话或配置文件数据。直接使用 Cookie 既繁琐又令人沮丧，而且你只能存储少量数据——这些数据存储在用户可以看到和读取的地方。会话数据依赖 Cookie 将请求与给定会话关联起来，但数据本身存储在服务器上——我们发现这更灵活、更安全。

### 综合运用

为了结束本章，我们将向你展示一个使用会话状态的简单示例。示例本身并不重要——此示例的目的是向你展示在处理会话数据时避免异常的不同技术。当在会话状态被禁用或只读时访问数据时，会出现这些异常，它们会导致无尽的混乱。

### 创建模块

我们将首先创建一个模块，该模块在新会话创建时设置一些默认状态数据。我们在示例项目中添加了一个名为 `StateModule.cs` 的新类文件。你可以在清单 18-17 中看到该文件的内容。

***清单 18-17***. `StateModule.cs` 文件的内容

```csharp
using System.Web;

namespace State {
    public enum City {
        London, Paris, Chicago
    }

    public enum Color {
        Red, Green, Blue
    }

    public class StateModule : IHttpModule {
        
        public void Init(HttpApplication app) {

            app.PostAcquireRequestState += (src, args) => {
                if (app.Context.Session != null 
                        && app.Context.Session.
```



```csharp
IsNewSession && !app.Context.Session.IsReadOnly) {
    app.Context.Session["color"] = Color.Green;
    app.Context.Session["city"] = City.London;
}
public void Dispose() {
    // do nothing
}
```

该模块处理 `PostAcquireRequestState` 事件，该事件在状态数据与请求关联后被触发。我们希望为新会话设置一些初始值，但当会话状态被禁用或设置为只读时，这就会成为一个问题。

![image](img/sq.jpg) **注意** 我们定义了一对枚举，用于指定我们将要处理的颜色和城市的取值范围。这将使我们更容易在下一节的 Web Form 中生成 HTML 元素。

在模块中，你会在两种情况下遇到会话状态错误。第一种情况是，当所选处理程序禁用了会话状态时，你尝试读取 `HttpApplication.Session` 属性的值。我们通过使用 `HttpContext.Session` 属性来避免此异常，该属性可以在不抛出异常的情况下访问状态数据。如果会话数据被禁用，那么 `HttpContext.Session` 属性会返回 `null`。我们非常不喜欢 `HttpApplication.Session` 抛出的异常，并认为这是糟糕 API 设计的一个例子。

![image](img/sq.jpg) **提示** 此技术的替代方案是处理 `SessionStateModule` 模块定义的 `Start` 事件，如第 14 章所述。

你会遇到异常的第二种情况是，当出于性能原因将会话状态设置为只读时，你尝试修改值。我们通过检查 `HttpContext.Session.IsReadOnly` 属性的值来避免此异常——尽管你只能在通过检查 `HttpContext.Session` 属性确认会话状态可用后，才能安全地调用此属性。这些检查的结果是，我们仅在新会话且会话状态已启用且未设置为只读时，才为 `color` 和 `city` 键赋值。

在清单 18-18 中，你可以看到我们如何在 `Web.config` 文件中注册该模块。

***清单 18-18***. 在 Web.config 文件中注册 StateModule

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
      ...为简洁起见，省略了连接字符串元素...
  </connectionStrings>

  <system.web>
      ...为简洁起见，省略了其他配置元素...
  </system.web>

  <system.webServer>
    <modules>
      <add name="StateModule" type="State.StateModule"/>
    </modules>
  </system.webServer>
  
</configuration>
```

### 创建 Web Form

我们创建了一个名为 `CityAndColor.aspx` 的 Web Form，以允许用户访问和更改我们存储在会话数据中的数据值。你可以在清单 18-19 中看到这个新文件的内容。

***清单 18-19***. CityAndColor.aspx Web Form 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CityAndColor.aspx.cs" Inherits="State.CityAndColor"
    EnableViewState="false" EnableSessionState="True" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style type="text/css">
        div.section { margin: 10px 0;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div class="section">
            Select a Color:
            <asp:DropDownList ID="colorSelect" ItemType="System.String"
                SelectMethod="GetColors" runat="server" />
        </div>

        <div class="section">
            Select a City:
            <asp:DropDownList ID="citySelect" ItemType="System.String"
                SelectMethod="GetCities" runat="server" />
        </div>
        <div class="section">
            <button type="submit">Submit</button>
        </div>
    </form>
</body>
</html>
```

在此示例中，我们使用了内置的 `DropDownList` 控件，该控件会生成一个 `select` 元素，并使用数据绑定功能（我们在第 3 部分中描述）通过代码隐藏方法返回的值来创建一组 `option` 元素。

![image](img/sq.jpg) **提示** 我们通常使用 `Repeater` 控件生成元素的技术在这里行不通，因为我们要操作的是 `select` 元素。一旦我们将 `runat` 属性设置为 `true`，Visual Studio 就会创建一个控件，该控件认为它不应包含除 `option` 元素之外的任何内容。我们在第 4 部分中演示了 `DropDownList` 控件，并深入探讨了 ASP.NET 用于带有 `runat` 属性的常规 HTML 元素的控件。

结果是一对 `select` 元素，允许用户选择城市和颜色，以及一个将表单数据提交到服务器的 `Submit` 按钮。我们不会对这些值做任何处理——我们只是希望用户能够进行选择，以便我们能够处理代码隐藏文件中所需的会话数据更改，如清单 18-20 所示。

***清单 18-20***. CityAndColor.aspx.cs 代码隐藏文件的内容

```csharp
using System;
using System.Web.SessionState;

namespace State {
    public partial class CityAndColor : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack && this is IRequiresSessionState) {
                Session["color"] = Enum.Parse(typeof(Color), colorSelect.SelectedValue);
                Session["city"] = Enum.Parse(typeof(City), citySelect.SelectedValue);
            }
            if (this is IReadOnlySessionState || this is IRequiresSessionState) {
                colorSelect.Enabled = citySelect.Enabled = true;
                colorSelect.SelectedValue = Session["color"].ToString();
                citySelect.SelectedValue = Session["city"].ToString();
            } else {
                colorSelect.Enabled = citySelect.Enabled = false;
            }
        }

        public string[] GetColors() {
            return Enum.GetNames(typeof(Color));
        }

        public string[] GetCities() {
            return Enum.GetNames(typeof(City));
        }
    }
}
```

`GetColors` 和 `GetCities` 方法为 Web Form 中的控件提供生成 `option` 元素所需的值。更值得关注的是 `Page_Load` 方法，我们用它来管理用户所做的选择以及相关的会话数据。

你将从第 15 章中回忆起，所有处理程序都可以使用会话数据——它们只需实现 `System.Web.SessionState` 命名空间中的 `IRequiresSessionState` 接口。如果处理程序想要对会话数据进行只读访问，则实现 `IReadOnlySessionState` 接口。

`Page` 指令中的 `EnableSessionState` 属性决定了哪些接口被应用于从 Web Form 生成和编译的处理程序类。知道了这一点，我们可以通过测试这些接口的存在来判断给定 Web Form（或任何类型的处理程序——但在此示例中，我们专注于 Web Form）的会话状态是如何配置的。

我们使用 `Page.IsPostBack` 属性来查看用户是否正在向服务器提交新的选择，但我们知道，只有为 Web Form 启用了会话状态，我们才能使用这些值。因此，仅当当前对象是 `IRequiresSessionState` 接口的实现时，我们才使用 `is` 关键字更新会话状态值，如下所示：

```csharp
...



```csharp
if (IsPostBack && this is IRequiresSessionState) {
    Session["color"] = Enum.Parse(typeof(Color), colorSelect.SelectedValue);
    Session["city"] = Enum.Parse(typeof(City), citySelect.SelectedValue);
}
```

这种技术使我们能够避免进行会导致异常的更新。更广泛地说，我们只希望在会话状态可用时允许用户进行更新：

```csharp
if (this is IReadOnlySessionState || this is IRequiresSessionState) {
    colorSelect.Enabled = citySelect.Enabled = true;
    colorSelect.SelectedValue = Session["color"].ToString();
    citySelect.SelectedValue = Session["city"].ToString();
} else {
    colorSelect.Enabled = citySelect.Enabled = false;
}
```

如果会话状态被完全禁用，我们通过将 `Enabled` 属性设置为 `false` 来禁用 Web 窗体中的 `DropDownList` 控件。这会在 HTML 响应中生成禁用的 select 元素。

如果会话状态已启用或为只读，我们则启用这些控件（以及相应的 select 元素）。这是一个简单的示例，因此即使当表单提交时用户无法进行持久更改，我们也会为只读状态启用控件。在实际项目中，你可以区分接口实现，以便根据三种不同的会话状态设置（完全启用、启用读取访问和完全禁用）来定制生成的 HTML。

我们喜欢这种方法，因为它非常自然地契合了 C# 语言模型，并且可以在整个应用程序中使用，而无需记住哪些属性会抛出异常。它在模块中也能正常工作，因为在 `PostAcquireRequestState` 事件发生之前，会话数据是不可用的——该事件发生在 `PostMapRequestHandler` 事件*之后*——此时处理程序已被选定，你可以检查处理程序对象上的接口。

### 总结

在本章中，我们解释了 ASP.NET 提供的不同状态数据管理功能，并演示了如何使用它们来创建在不同级别共享的数据——在整个应用程序中共享、在单个用户的所有请求中共享、在单个会话的所有请求中共享，以及仅在两个请求之间共享。我们还演示了 ASP.NET 框架对 HTTP Cookie 的支持，如果其他状态功能不适合你的应用程序，Cookie 可以作为一个很好的后备方案。本章的主题非常重要——状态数据是将一系列请求构建成 Web 应用程序的关键——而审慎地使用状态数据是 Web 应用程序开发人员的一项基本技能。特别是，你需要确保在适当的级别共享数据，并在性能、规模和弹性之间取得恰当的平衡。在下一章中，我们将向你展示如何执行数据和输出缓存——这两者都是管理 ASP.NET 框架应用程序性能的关键技术。

## 第 19 章

![image](img/frontdot.jpg)

