# Silverlight 与 WPF

Silverlight 最有趣的方面之一是它借鉴了 WPF（Windows Presentation Foundation）模型来设计丰富的客户端用户界面。

WPF 是一项最近推出的、用于创建 Windows 应用程序的下一代技术，它内置了对丰富功能（如 3D 图形、动画、文档显示等）的支持。它作为 Windows Forms 的继任者在 .NET 3.0 中引入。WPF 之所以引人注目，不仅因为它通过一组强大的高级功能简化了开发，还因为它通过 DirectX 管道渲染所有内容来提高性能。要了解 WPF，您可以参考 *Pro WPF: Windows Presentation Foundation in .NET 3.0*（Apress 出版）。

Silverlight 显然无法复制 WPF 的所有功能，因为其中许多功能严重依赖于操作系统的能力，包括 Windows 特定的显示驱动程序和 DirectX 技术。然而，Silverlight 并没有为客户端开发发明一套全新的控件和类，而是使用了 WPF 模型的一个子集。如果您有任何 WPF 经验，您会惊讶地发现 Silverlight 与其“大哥”有多么相似。以下是一些常见的细节：

-   要定义 Silverlight 用户界面（构成 Silverlight 页面或内容窗口的元素集合），您可以使用 XAML 标记，就像在 WPF 中一样。

> **注意**：XAML（Extensible Application Markup Language 的缩写，发音为 *zammel*）是一种用于实例化 .NET 对象的标记语言。接下来，您将看到如何使用它来定义 Silverlight 内容。

-   在创建用户界面时，您会使用 WPF 中也存在的元素，包括 `Canvas` 布局容器；`Rectangle`、`Ellipse`、`Line`、`Polyline` 和 `Polygon` 等形状；`TextBlock` 和 `Image`；等等。

> **注意**：在 WPF 术语中，用户界面中出现的、由 .NET 类表示的每个图形小部件都称为*元素*。术语*控件*通常保留给允许用户交互的元素。

-   要在 Silverlight 中绘制二维图形，您可以使用路径、变换、几何图形和画笔，所有这些都与它们在 WPF 中的对应物非常匹配。
-   Silverlight 提供了一个基于情节提要的声明式动画模型，其工作方式与 WPF 的动画系统相同。
-   要显示视频或播放音频文件，您可以使用 `MediaElement` 类，就像在 WPF 中一样。



微软毫不掩饰其意图，即通过借鉴完整的 WPF 模型，持续扩展 Silverlight 的功能。在未来的 Silverlight 版本中，你可能会看到诸如数据绑定、更多布局容器、以及复制常见 Windows 控件的元素等功能。

换句话说，Silverlight 是一个基于 .NET 的 Flash 竞争对手。它旨在与当前的 Flash 竞争，同时为未来提供更多功能铺平道路。与 Flash 开发模型不同（该模型因其多年来的演变方式而在某些方面受到限制），Silverlight 是一次从头开始的尝试，完全基于 .NET 和 WPF，因此将使 .NET 开发人员的工作效率大大提高。在许多方面，Silverlight 是两大趋势的结晶：一是推动网页扩展以融入更多丰富的客户端功能，二是推动 .NET Framework 获得更广泛的应用。

## 安装 Silverlight 和 Visual Studio 扩展

虽然你可以手动创建 Silverlight 页面，但这并不容易（也不值得费这个劲）。相反，使用像 Visual Studio 或 Expression Blend 这样的设计工具是明智之举。

目前，Visual Studio 在设计时并不支持创建 Silverlight 内容。然而，微软已经发布了一个免费的附加组件，其中包含用于在 Visual Studio 2008 中开发 Silverlight 1.1 内容的扩展。这些扩展（在撰写本文时仍处于测试阶段）包含了用于创建使用 Silverlight 内容的网站和 ASP.NET 页面的实用模板。但是，这些扩展目前不包含可视化设计器。换句话说，你无法在 Visual Studio 中查看你的 Silverlight 内容，也无法通过拖放来创建它。相反，你需要手动编写标记，然后在浏览器中运行它。

你可以从 `http://silverlight.net/GetStarted` 下载 Visual Studio 扩展以及开始使用 Silverlight 所需的其他一切。以下是你会找到的内容：

- **Silverlight 1.1 运行时**：这是一个浏览器插件，允许你运行 Silverlight 内容。（你还会看到完全独立的 Silverlight 1.0 运行时。）
- **ASP.NET Futures**：这是 ASP.NET 的一个附加组件，包含将成为未来 ASP.NET 版本一部分的功能。（当然，这些功能在正式发布时可能会有很大变化。ASP.NET AJAX 就是一个例子，它最初是作为一个单独的附加组件发布的，后来被集成到 .NET Framework 中。）ASP.NET Futures 包含 `Xaml` Web 控件，如果你想以一种直接的方式将 Silverlight 内容放置到 ASP.NET 页面的某个区域中，这是必需的。
- **用于 Visual Studio 2008 的 Silverlight 工具**：这是一个 Visual Studio 附加组件，允许你创建用于 `Xaml` Web 控件的 Silverlight 网站和 Silverlight 页面。
- **Silverlight 1.1 软件开发工具包**：此 SDK 提供了额外的文档和示例。它是可选的，但很有用。

在继续学习 Silverlight 示例之前，请确保你已经安装了所有这些组件：Silverlight 1.1 运行时、ASP.NET Futures 和用于 Visual Studio 的 Silverlight 工具。

未来的 Visual Studio 版本肯定会为 Silverlight 内容提供更好的设计时支持。还有另一种选择——你可以使用 Microsoft Expression Blend 2 创建 Silverlight 应用程序，这是一个专业的设计工具，具有 Visual Studio 的许多功能，但专为 UI 设计人员和高度图形导向的开发（而非纯编码）而设计。Expression Blend 2 允许你创建使用 WPF 的桌面应用程序和使用 Silverlight 的网页，但它不允许你创建 ASP.NET 网页。因此，如果你使用 Expression Blend 2，则需要自行在 Visual Studio 中为网站的其余部分创建 ASP.NET 网页。Expression Blend 2 目前处于早期测试阶段，此处不作讨论。不过，你可以找到关于 Expression Blend 1 的整本书，它允许你使用相同的模型创建功能完备的 WPF 用户界面（但不包括 Silverlight 内容）。

## 创建 Silverlight 项目

有两种方法可以将 Silverlight 内容集成到 ASP.NET 应用程序中：

- **创建包含 Silverlight 内容的 HTML 文件**：你将这些文件放置在 ASP.NET 网站文件夹中，就像处理任何其他普通 HTML 文件一样。这种方法的唯一限制是，你的 HTML 文件显然不能包含 ASP.NET 控件，因为它不会在服务器上进行处理。
- **将 Silverlight 内容放置在 ASP.NET Web 表单内**：要实现这一点，你需要借助 `Xaml` Web 控件。你还可以将其他 ASP.NET 控件添加到页面的不同区域。这种方法的唯一缺点是页面总是在服务器上进行处理。如果你实际上没有使用任何服务器端的 ASP.NET 内容，那么在首次请求页面时，这会产生一些不必要的额外开销。

当然，你也可以自由地混合使用这两种方法，在同一站点中，既在专用的 HTML 页面中使用 Silverlight 内容，也在 ASP.NET 网页中使用。

Visual Studio 提供了两种开发 Silverlight 内容的方法，它们几乎（但不完全）一致：

- **创建 Silverlight 项目**：一个 Silverlight 项目包含 Silverlight 文件（定义 Silverlight 内容和代码的 XAML 文件，以及展示此内容的普通 HTML 网页）。由于 Silverlight 是一种客户端技术，你可以直接在 Web 浏览器中请求这些 HTML 页面。Visual Studio 不需要使用其集成的 Web 服务器，因为服务器上没有代码在运行。
- **在 ASP.NET Web 表单中使用 `Xaml` 控件**：你可以在现有 ASP.NET 网站的现有 ASP.NET Web 表单中使用 `Xaml` 控件。`Xaml` Web 控件是一个与众不同的 ASP.NET Web 控件——它不渲染通常的 HTML 和 JavaScript，而是渲染定义 Silverlight 用户界面的 XAML 标记。但是，XAML 标记并非直接编码在你的 ASP.NET 页面中（那样会有点混乱）。相反，它是从作为你网站一部分的单独 Silverlight 文件中提取出来的。

在本节中，你将首先使用第一种方法。在探索了 Silverlight 环境并了解了如何将 Silverlight 内容集成到普通网页中之后，你将考虑如何将其嵌入到 ASP.NET Web 表单中。

要创建 Silverlight 项目，只需在 Visual Studio 中选择“文件” ➤ “新建” ➤ “项目”，然后选择“Silverlight 项目”模板。像往常一样，你需要选择一个项目名称和硬盘上的位置，然后单击“确定”创建项目。

每个 Silverlight 项目都以一小组基本文件开始，如图 2 所示。这些文件将在以下各节中描述。

**图 2.** *一个 Silverlight 项目*

### HTML 入口页面

此页面是进入你的 Silverlight 内容的入口点——换句话说，是用户在 Web 浏览器中请求的页面。Visual Studio 将此文件命名为 `TestPage.html`，尽管你可能希望将其重命名为更合适的名称。

HTML 入口页面实际上并不*包含* Silverlight 标记或代码隐藏。相反，它使用少量 JavaScript 来创建它。（因此，禁用 JavaScript 的浏览器将无法看到 Silverlight 内容。）

以下是 HTML 入口页面的样子：

```html
<html >
<head>
<title>Silverlight 项目测试页面</title>
<script type="text/javascript" src="Silverlight.js"></script>
<script type="text/javascript" src="TestPage.html.js"></script>
<style type="text/css">
.silverlightHost { width: 640px; height: 480px; }
</style>
</head>
<body>
<div id="SilverlightControlHost" class="silverlightHost">
```



```html
<script type="text/javascript">
createSilverlight();
</script>

</div>
</body>
</html>

如你所见，此页面引用了另外两个 JavaScript 文件（`TestPage.html.js` 和 `Silverlight.js`）。

虽然你可以向页面添加其他 HTML 内容，但此示例仅包含一个用于放置 Silverlight 控件的 `<div>` 元素。当浏览器处理这个 `<div>` 元素时，脚本块中的 JavaScript 代码将被执行。这段代码会调用 `createSilverlight()` 函数（该函数定义在 `TestPage.html.js` 中）来生成 Silverlight 内容。在内容创建完毕且浏览器处理完 HTML 入口页面中的所有标记后，body 元素的 `onload` 事件会确保 `SilverlightControl` 获得键盘焦点。

> **注意：** Visual Studio 将 `TestPage.html` 设置为项目的起始页。因此，当你启动项目时，浏览器将加载此页面。你可以通过在解决方案资源管理器中右键单击某个 HTML 文件并选择**“设为起始页”**来更改起始页。

## Silverlight 初始化脚本

默认情况下，Visual Studio 会生成一个名为 `createSilverlight()` 的 JavaScript 函数来初始化你的 Silverlight 内容区域。它将此代码放在名为 `TestPage.html.js` 的文件中（不过你可以自由重命名该文件或将 JavaScript 代码移到其他地方，只要更新 HTML 入口页面中的引用以匹配即可）。

以下是 `createSilverlight()` 函数的内容：

```javascript
function createSilverlight()
{
    Silverlight.createObjectEx({
        source: "Page.xaml",
        parentElement: document.getElementById("SilverlightControlHost"),
        id: "SilverlightControl",
        properties: {
            width: "100%",
            height: "100%",
            version: "1.1",
            enableHtmlAccess: "true"
        },
        events: {}
    });

    // 默认将键盘焦点赋予 Silverlight 控件
    document.body.onload = function() {
        var silverlightControl = document.getElementById('SilverlightControl');
        if (silverlightControl)
            silverlightControl.focus();
    }
}
```

`createSilverlight()` 函数调用了 `Sys.Silverlight.createObjectEx()` 函数，该函数定义在 `Silverlight.js` 文件中。`Silverlight.js` 文件是 Silverlight 基础设施的基本组成部分，你不太可能需要修改它。它包含检查 Silverlight 是否已安装（如果未安装则提供重定向选项）的 JavaScript 代码，以及实例化 Silverlight 控件的 JavaScript 代码。如果同一台 Web 服务器上有多个 Silverlight 应用程序，它们很可能共享同一个 `Silverlight.js` 文件。

另一方面，`TestPage.html.js` 文件中 `createSilverlight()` 函数的代码则更为重要。当 `createSilverlight()` 函数调用 `createObjectEx()` 时，它指定了关于 Silverlight 控件的一些关键细节，包括存储标记的 XAML 文件名、放置 Silverlight 控件的 `<div>` 元素名称、分配给 Silverlight 控件的名称、Silverlight 控件的大小、所需的最低 Silverlight 版本，以及是否要启用 Silverlight 与 HTML DOM 之间的交互。

由于这些信息各不相同，每个 Silverlight 页面都有自己独立的 `createSilverlight()` 函数来设置 Silverlight 内容区域。

在此示例中（显示的是 Visual Studio 生成的默认代码），XAML 文件名为 `Page.xaml`，`<div>` 元素名为 `SilverlightControlHost`，Silverlight 控件将被命名为 `SilverlightControl`。

宽度和高度设置为 `100%`，这意味着 Silverlight 内容将始终刚好填满其容器元素。在本例中，该容器元素是直接放置在网页 body 中的 `<div>` 元素。通常，以这种方式放置的 `<div>` 元素可以不受限制地扩展。但是，当你创建 Silverlight 页面时，Visual Studio 会添加一条样式规则来限制 `<div>` 的大小。该样式规则如下所示：

```css
<style type="text/css">
.silverlightHost { width: 640px; height: 480px; }
</style>
```

这为 `<div>` 元素指定了精确的 640×480 像素大小。你可以修改样式规则来选择不同的大小。（你也可以更改 `createObjectEx()` 调用中的参数，使其使用固定的像素值，但将这些细节放在 HTML 文件中会更清晰。）你可以移除 `height` 属性，这样 Silverlight 内容区域会扩展以适应可用宽度，但高度会受到限制。如果你同时移除 `width` 和 `height` 属性（或者完全移除样式规则），Silverlight 内容区域将根据其容器调整大小，在本例中，它将获得浏览器窗口的高度和宽度。这通常不是你期望的行为，如果页面上还有其他 HTML 内容，这绝对不是正确的选择。（例如，如果你在 `<div>` 元素之后放置了一些 HTML 内容，这些内容将不可见，因为它们会始终位于填满浏览器窗口的 Silverlight 内容下方。）如果你不使用 `width` 和 `height` 属性，你可能需要通过将 `<div>` 元素放置在布局中的特定位置来约束它，例如放在其他 `<div>` 元素之间、另一个固定大小的元素中，或者表格的单元格中。

![图 4](img/index-15_1.png)

> **提示：** 你也可以为 `<div>` 应用样式来绘制 Silverlight 内容区域的边框，以便清晰地看到其边界。为此，只需在样式中设置 CSS 边框属性即可。

在宽度和高度信息之后，`createObjectEx()` 调用中还有两个细节。`version` 表示客户端必须安装的最低 Silverlight 版本才能查看此内容。如果版本不匹配，系统将提示用户从 Microsoft 网站安装相应版本的 Silverlight。

最后，传递给 `createObjectEx()` 的最后一个属性是 `enableHtmlAccess` 标志。如果你希望通过 Silverlight 代码与入口页面上的 HTML 元素进行交互，请使用 `true`。稍后你将学习如何实现这一步骤。

## XAML 页面

当你的入口页面调用 `createObjectEx()` 时，它会指定一个 XAML 文件的名称。此 XAML 文件包含用于生成 Silverlight 内容区域中显示的元素集的标记。默认情况下，Visual Studio 将此文件命名为 `Page.xaml`。

以下是 Visual Studio 添加到 `Page.xaml` 文件中的标记，其中添加了一行——以粗体显示的 `<TextBlock>` 元素：

```xml
<Canvas x:Name="parentCanvas"
        Loaded="Page_Loaded"
        x:Class="SilverlightProject1.Page;assembly=ClientBin/SilverlightProject1.dll"
        Width="640"
        Height="480"
        Background="White"
>
    <TextBlock FontSize="20">Hello, World!</TextBlock>
</Canvas>
```

这足以让你测试 Silverlight 项目。如果你运行应用程序，Visual Studio 会启动默认的 Web 浏览器并导航到 `TestPage.html`。测试页面会创建一个新的 Silverlight 控件，并使用 `Page.xaml` 中的标记对其进行初始化。图 3 显示了最终的简单结果。

**图 3.** *包含 Silverlight 内容的页面*

为了理解此标记的工作原理以及如何创建你想要的 Silverlight 用户界面，你需要更深入地研究 XAML 标准。

## 理解 XAML

XAML 是一种用于实例化 .NET 对象的标记语言。虽然 XAML 是一种可以应用于许多不同问题领域的技术，但它最初被设计为一种让开发人员为丰富的 Windows 应用程序构建 WPF 用户界面的方式。由于 Silverlight 是 WPF 的一个小子集，它使用相同的 XAML 标记标准。



# XAML 概念与元素

## XAML 概述

从概念上讲，`XAML` 扮演的角色与 `HTML` 类似。`HTML` 允许你定义构成普通网页的元素，而 `XAML` 允许你定义构成 XAML 内容块的元素。要操作 `HTML` 元素，你可以使用客户端 `JavaScript`（或者像 `ASP.NET` 在每次回发后那样重新渲染整个页面）。要操作 `XAML` 元素，你可以编写客户端 `C#` 代码。最后，`XAML` 和 `HTML` 看起来是一样的。与 `XHTML` 类似，`XAML` 是一种基于 `XML` 的语言，由可以按任意方式嵌套以表达包含关系的元素组成。

你可以手动编写 `XAML` 标记，也可以使用生成所需 `XAML` 的工具。

目前，`Visual Studio` 不包含通过可视化设计界面创建 `XAML` 页面的支持，不过你可以期待它很快出现（毕竟，`Visual Studio` *确实*允许你为完整的 `WPF` 应用程序设计 `XAML` 窗口）。

## Silverlight 元素

`XAML` 文档中的每个元素都映射到 `Silverlight` 类的一个实例。元素的名称与类的名称*完全*匹配。例如，元素 `<Canvas>` 指示 `Silverlight` 创建一个 `Canvas` 对象。`<TextBlock>` 指示 `Silverlight` 创建一个 `TextBlock` 对象。由于 `<TextBlock>` 元素嵌套在 `<Canvas>` 元素内部，并且 `Canvas` 是一个容器控件，因此 `TextBlock` 被放置在 `Canvas` 内部。

目前，`Silverlight` 包含的元素集非常小，如表 1 所述。未来的版本中预计会增加更多元素。随着学习的深入，你将接触到所有这些元素。

**表 1.** *Silverlight 元素*

| **类** | **描述** |
| --- | --- |
| `Canvas` | 一个布局容器，可以容纳任意数量的其他 `Silverlight` 元素，并使用固定坐标进行排列。 |
| `TextBlock` | 一个包含单行或多行文本内容的元素。 |
| `Image` | 一个显示图片文件的元素，通常使用 `GIF`、`JPG` 或 `PNG` 格式。 |
| `Rectangle`、`Ellipse`、`Line`、`Polygon`、`Polyline`、`Path` | 表示各种二维图形的形状绘制元素。你可以组合使用这些元素来构建复杂的矢量艺术作品。 |
| `MediaElement` | 一个管理音频或视频文件播放的元素，并可选择显示视频窗口。 |

## XAML 命名空间

当你在 `XAML` 文件中使用像 `<Canvas>` 这样的元素时，`Silverlight` 解析器会识别出你想要创建一个 `Canvas` 类的实例。然而，它不一定知道要使用*哪个* `Canvas` 类。毕竟，即使 `Silverlight` 命名空间中只包含一个具有该名称的类，也无法保证你不会创建自己同名的类。显然，你需要一种方法来指示 `Silverlight` 命名空间信息，以便使用元素。

在 `Silverlight` 中，类是通过将 `XML` 命名空间映射到 `Silverlight` 命名空间来解析的。在之前展示的示例文档中，定义了两个命名空间：

```
<Canvas x:Name="parentCanvas"
```

你会在为 `Silverlight` 创建的每个 `XAML` 文档中找到这两个命名空间：

- `http://schemas.microsoft.com/client/2007` 是核心的 `Silverlight 1.1` 命名空间。它包含了所有 `Silverlight 1.1` 类，包括 `Canvas`。通常，这个命名空间在声明时不带命名空间前缀，因此它成为整个文档的默认命名空间。换句话说，除非你另行指定，否则每个元素都会自动放置在此命名空间中。
- `http://schemas.microsoft.com/winfx/2006/xaml` 是 `XAML` 命名空间。它包含各种 `XAML` 实用功能，允许你影响文档的解释方式。此命名空间映射到前缀 `x`。

在许多情况下，你可能希望在 `XAML` 文件中访问自己的命名空间。最常见的例子是，如果你想使用自己（或其他开发者）创建的自定义 `Silverlight` 控件。在这种情况下，你需要定义一个新的 `XML` 命名空间前缀，并将其映射到你的程序集。以下是所需的语法：

```
<Canvas x:Name="parentCanvas"
```



```xml
xmlns:**w**="clr-namespace:**Widgets**;assembly=ClientBin/**Widgets.dll**"
```

XML 命名空间声明设置了三条信息：

- **XML 命名空间前缀**：你将在 XAML 页面中使用该命名空间前缀来引用命名空间。在此示例中，前缀为`w`，但你可以选择任何不与其它命名空间前缀冲突的名称。
- **.NET 命名空间**：在此例中，类位于`Widgets`命名空间中。如果你有要在多个命名空间中使用的类，可以将它们映射到不同的 XML 命名空间，或映射到同一个 XML 命名空间（只要不存在任何冲突的类名）。
- **程序集**：在此例中，类属于`Widgets.dll`程序集。你始终需要在该程序集前面加上文件夹名称`ClientBin`。这是网站的子文件夹，Visual Studio 会将编译后的 Silverlight 程序集及其使用的任何类库程序集放置在此处。（稍后你将更详细地了解 Silverlight 编译模型。）如果你想使用在 Silverlight 项目程序集中定义的类，则程序集名称基于项目名称，例如`SilverlightProject1.dll`。

> **注意**：请记住，Silverlight 使用精简版的 CLR。因此，Silverlight 应用程序不能使用完整的 .NET 类库程序集。相反，它需要使用 Silverlight 类库。你可以通过在 Visual Studio 中选择“Silverlight 类库”项目模板轻松创建 Silverlight 类库。

---

**SILVERLIGHT 与 ASP.NET 揭秘**

**13**

一旦将 .NET 命名空间映射到 XML 命名空间，你就可以在 XAML 文档的任何位置使用它。例如，如果`Widgets`命名空间包含一个名为`HotButton`的控件，你可以像这样创建其实例：

```xml
<w:HotButton Text="Click Me!" Click="DoSomething"></w:HotButton>
```

**XAML 代码隐藏**

XAML 允许你构建用户界面，但为了创建可运行的应用程序，你需要一种方法来连接包含应用程序代码的事件处理程序。XAML 通过使用如下所示的`Class`属性使这变得简单：

```xml
<Canvas x:Name="parentCanvas" ...
x:Class="SilverlightProject1.Page;assembly=ClientBin/SilverlightProject1.dll"
...
```

`x`命名空间前缀将`Class`属性置于 XAML 命名空间中，这意味着`Class`属性是 XAML 语言中更通用的部分，而不是特定的 Silverlight 成分。

实际上，`Class`属性告诉 Silverlight 解析器生成一个具有指定名称的新类。该类派生自 XML 元素所命名的类。换句话说，此示例创建了一个名为`SilverlightProject1.Page`的新类，该类派生自基类`Canvas`。

该类的自动生成部分将与你在代码隐藏文件中提供的代码合并。

通常，每个 XAML 文件都会有一个对应的、包含客户端 C# 代码的代码隐藏类。

Visual Studio 为`Page.xaml`文件创建一个名为`Page.xaml.cs`的代码隐藏类。以下是你在`Page.xaml.cs`文件中看到的内容：

```csharp
using System;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Documents;
using System.Windows.Ink;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Animation;
using System.Windows.Shapes;

namespace SilverlightProject1
{
    public partial class Page : Canvas
    {
        private void Page_Loaded(object o, EventArgs e)
        {
            // Required to initialize variables
            InitializeComponent();
        }
    }
}
```

敏锐的读者会注意到，`Page_Loaded()`事件处理程序实际上响应的是一个名称略有不同的事件——`Canvas.Loaded`事件。该事件处理程序在页面的 XAML 标记中附加。使用名称`Page_Loaded()`是因为它对 ASP.NET 开发人员来说更熟悉，并且更清晰地传达了刚刚发生的事情——即页面上的 Silverlight 内容已完成初始化。

**14**

■ SILVERLIGHT 与 ASP.NET 揭秘



# 排版后的文档

目前，`Page` 类的代码不包含任何实际功能。但它确实包含一个重要的细节——默认构造函数，当你创建该类的实例时，它会调用 `InitializeComponent()`。此方法会解析你的标记，创建相应的对象，设置它们的属性，并附加你已定义的任何事件处理程序。

**注意** `InitializeComponent()` 方法在 Silverlight 内容中扮演着关键角色。因此，你绝不应从构造函数中删除 `InitializeComponent()` 调用。同样，如果你添加了另一个构造函数，请确保它也调用了 `InitializeComponent()`。

还有一个细节需要考虑。在你的代码隐藏类中，你经常需要以编程方式操作控件。例如，你可能想要读取或更改属性，或者动态地附加和分离事件处理程序。为了实现这一点，控件必须包含 `Name` 属性。

在前面的示例中，`TextBlock` 控件不包含 `Name` 属性，因此你将无法在其代码隐藏文件中操作它。

以下是如何为 `TextBlock` 附加名称的方法：

```
<TextBlock x:Name="txt" FontSize="20">Hello, World!</TextBlock>
```

这种模式与开发 ASP.NET 网页惊人地相似。然而，底层的机制是完全不同的。XAML 标记由 Silverlight 引擎在客户端使用 CLR 的精简版本进行解析。最终内容使用嵌入在页面中的专用 Silverlight 控件进行渲染。ASP.NET 标记则由服务器上的 ASP.NET 引擎与页面包含的任何普通 HTML 一起处理。最终结果被渲染为 HTML，然后发送到客户端。

## 属性和事件

为了用 Silverlight 做任何实际的事情，你需要设置元素的属性并将事件处理程序附加到它们的事件上。

设置属性很简单——你只需使用一个属性，其值为字符串。

Silverlight 使用类型转换器（如同在 ASP.NET 页面中）将字符串值转换为适当的数据类型。在许多情况下，这是一项简单的任务——例如，将包含数字的字符串更改为数字，或将包含颜色名称的字符串更改为相应的颜色值，这并不困难。然而，在其他情况下，你需要使用一个不能轻易表示为单个字符串的对象来设置属性。

在 Silverlight 中，这通过一种特殊的嵌套元素语法来处理。嵌套元素采用 `ClassName.PropertyName` 形式的双部分名称。在此元素内部，你可以使用适当的元素实例化所需的对象。

例如，以下标记通过创建一个 `RadialGradientBrush` 来设置 `Canvas.Background` 属性。它使用 `<Canvas.Background>` 元素来实现这一点（而不是像前面的示例那样设置 `<Canvas>` 元素的 `Background` 属性）。要配置 `RadialGradientBrush`，你需要提供渐变的中心点以及渐变停止点（渐变中的颜色）。图 4 显示了结果。

```
<Canvas ... >
  <Canvas.Background>
    <RadialGradientBrush Center="0.5,0.5">
      <GradientStop Offset="0" Color="LightSteelBlue" />
      <GradientStop Offset="1" Color="White" />
    </RadialGradientBrush>
  </Canvas.Background>
  <TextBlock x:Name="txt" FontSize="20">Hello, World!</TextBlock>
</Canvas>
```

![Image 5](img/index-20_1.png)

**图 4.** *一个具有 RadialGradientBrush 背景的 Canvas*

要附加事件，你也可以使用属性。但是，现在你需要将事件处理程序的名称分配给事件的名称。这类似于 ASP.NET 网页中使用的方法，不同之处在于事件属性不以单词 `On` 开头。

Silverlight 元素支持相对较少的事件，包括 `GotFocus`、`KeyDown`、`KeyUp`、`Loaded`、`LostFocus`、`MouseEnter`、`MouseLeave`、`MouseLeftButtonDown`、`MouseLeftButtonUp` 和 `MouseMove`。没有更高级别的 `Click` 事件。

例如，这是一个通过更改 `TextBlock` 中的文本来响应鼠标点击的事件处理程序：

```csharp
public partial class Page : Canvas
{
    ...
    private void txt_Click(object o, EventArgs e)
    {
        txt.Text = "You clicked here.";
    }
}
```

以下是你如何将该事件连接到 `TextBlock` 的方法：

```
<TextBlock ... MouseLeftButtonDown="txt_Click">Hello, World!</TextBlock>
```

## Silverlight 编译

由于 Silverlight 使用 CLR（尽管是精简版），它支持与其他 .NET 应用程序相同的编译模型。

当你构建 Silverlight 应用程序时，代码会被编译成一个以项目命名的程序集（例如，`SilverlightProject1.dll`）。该程序集位于项目目录内的 `ClientBin` 子文件夹中。与 ASP.NET Web 应用程序中的代码不同，Silverlight 项目中的代码必须在开发期间编译——当请求 Silverlight 文件时，服务器不会执行 JIT 编译。这是有道理的——毕竟，没有理由假设 Silverlight 应用程序的 Web 服务器甚至安装了 .NET Framework。

Silverlight 项目程序集包含来自代码隐藏类的代码，以及项目中任何其他代码文件的编译代码。它还可以选择包含资源——需要易于访问的二进制数据块，例如图像。尽管这些资源*可以*包含通过代码提取的 XAML 文档，但在当前的 Visual Studio 开发模型中，你创建的 XAML 文件并未嵌入到程序集中。（创建自定义 Silverlight 控件的开发人员经常使用此模型，并将定义其控件内容的 XAML 模板作为程序集资源嵌入。）

Silverlight 编译模型具有许多优点，包括易于部署以及与普通 JavaScript 相比性能的大幅提升。然而，尽管代码是编译的，但 Silverlight 程序集与任何其他类型的客户端代码一样，需要考虑相同的问题。IL 代码很容易被反编译或逆向工程，因此它不是存储秘密（如加密密钥、专有算法等）的合适位置。如果你需要执行使用敏感代码的任务，请考虑从你的 Silverlight 应用程序调用 Web 服务。

一旦你理解了 Silverlight 编译模型，就很容易理解部署模型了。当你部署 Silverlight 应用程序时，需要将以下文件传输到 Web 服务器：

- HTML 入口页面。
- `.js` 脚本页面。
- XAML 页面。
- `ClientBin` 文件夹及其所有程序集。（你不需要 `.pdb` 调试文件。）

你不需要复制原始源代码，因为它已编译到 `ClientBin` 文件夹中的项目程序集中。

托管 Silverlight 应用程序时，你的 Web 服务器必须配置为允许对两种新文件类型的请求：`.xaml` 和 `.dll`。这允许 HTML 入口页面下载初始的 XAML 页面，然后该页面再下载包含代码隐藏类的项目程序集。

Silverlight 执行模型非常简单。首先，客户端请求 HTML



# Silverlight 基础

## 入口页面

此时，浏览器会下载 HTML 文件以及链接的 `.js` 文件。在处理 HTML 页面时，浏览器会执行 JavaScript 代码，其中包括用于创建 Silverlight 内容区域的 `createObjectEx()` 调用。完成此步骤后，客户端插件将接管控制权。它会下载链接的 XAML 文件（该文件由传递给 `createObjectEx()` 方法的 `source` 参数标识）。当插件处理 XAML 文件时，会遇到 `Class` 属性，该属性引用了编译后的项目程序集。随后，浏览器会完整下载该程序集，以及任何其他被引用的程序集（例如包含自定义类型并在页面中使用的类库程序集）。这些程序集会缓存在客户端，因此当用户访问使用相同程序集的新页面时，无需重复下载。所有 Silverlight 代码均由嵌入在 Silverlight 插件中的 .NET Framework 精简版在客户端执行。

## Silverlight 基础

现在您已经对 Silverlight 模型有了一个概览，接下来可以更深入地了解构建 Silverlight 内容所涉及的基本概念。在本节中，您将探索 Silverlight 版本的 .NET Framework、Silverlight 布局模型以及 `TextBlock`。您还将学习如何与 HTML 元素交互以及如何使用独立存储。

## Silverlight 中的 .NET Framework 类

Silverlight 包含了完整 .NET Framework 中类的一个子集。虽然将整个 .NET Framework 塞进 Silverlight 是不可能的——毕竟它只是一个 4 MB 的下载包，需要支持多种浏览器和操作系统——但 Silverlight 包含的功能已经相当可观。

Silverlight 版本的 .NET Framework 通过两种方式进行了简化。首先，它没有提供完整 .NET Framework 中那么多的类型。其次，它所包含的类通常也不提供完整的构造函数、方法、属性和事件集。

相反，Silverlight 只保留了最重要类中最实用的成员，这使其具备了足够的功能来创建令人惊讶的强大代码。

> **注意：** Silverlight 类的设计使其公共接口与 .NET Framework 中对应的完整类相似。然而，这些类的实际内部机制却大相径庭。所有 Silverlight 类都已从头重写，以尽可能精简高效。

在开始任何严肃的 Silverlight 编程之前，您可能想浏览一下 Silverlight 版本的 .NET Framework。一种方法是打开一个 Silverlight 项目，然后在 Visual Studio 中显示对象浏览器（选择“视图” ➤ “对象浏览器”）。除了您项目代码的程序集之外，您还会看到以下 Silverlight 程序集（如图 5 所示）：

- **`mscorlib.dll`**：此程序集相当于包含 .NET Framework 最基础部分的 `mscorlib.dll` 程序集的 Silverlight 版本。Silverlight 版本包含了 `System` 命名空间中的核心数据类型、异常和接口、普通和泛型集合、文件管理类，以及对全球化、反射、资源、调试和多线程的支持。

> **注意：** Silverlight 程序集中的某些成员仅对 .NET Framework 代码可用，不能从您的代码中调用。这些成员标有 `SecurityCritical` 属性。但是，此属性不会在对象浏览器中显示，因此您无法确定某个特定功能是否可在 Silverlight 应用程序中使用，直到您尝试使用它。（如果您尝试使用具有 `SecurityCritical` 属性的成员，将会收到 `SecurityException`。）例如，Silverlight 应用程序只允许通过独立存储 API 访问文件系统。因此，`FileStream` 类的构造函数被标记了 `SecurityCritical` 属性。

- **`System.dll`**：此程序集包含额外的泛型集合、用于处理 URI 的类以及用于处理正则表达式的类。
- **`System.Core.dll`**：此程序集包含对 LINQ 的支持。（您可能还记得，.NET 3.5 中所有的新特性都在名为 `System.Core.dll` 的程序集中实现。）
- **`System.Silverlight.dll`**：此程序集包含用于与 HTML 元素交互的类、一个与独立存储配合使用的 `OpenFileDialog` 版本，以及用于发送 HTTP 请求的类。
- **`System.Xml.core.dll`**：此程序集包含 XML 处理所需的最基本类：`XmlReader` 和 `XmlWriter`。
- **`agclr.dll`**：此程序集包含从 WPF 模型派生而来的 Silverlight UI 类。例如，您可以找到所有 Silverlight 元素和动画的类。（有传言说，`agclr.dll` 名称中的 *ag* 源自元素周期表中银的符号，而 *clr* 代表 Silverlight 使用的 CLR 精简版。）

![图 6](img/index-23_1.png)

**图 5.** *对象浏览器中的 Silverlight 程序集*

## Canvas

在上一节讨论的示例中，XAML 页面的根元素是一个 `Canvas`。`Canvas` 是一个*布局容器*，这意味着它是一个可以容纳（并显示）其他元素的元素。完整的 WPF 平台包含多个布局管理器，包括可以自动堆叠元素、将元素换行排列或将其排列成不可见网格的布局管理器。`Canvas` 是最简单的布局管理器——它只是使用固定坐标来定位每个项目。虽然计划为 Silverlight 添加更多布局管理器，但 `Canvas` 是目前唯一包含的。

从技术上讲，您可以使用任何元素作为 Silverlight XAML 文件的根。然而，`Canvas` 是最常见且最合乎逻辑的选择，因为它能够容纳其他元素。例如，如果您使用 `Rectangle` 作为根元素，您的 Silverlight 内容将仅限于该单个 `Rectangle` 对象，因为 `Rectangle` 内部无法容纳任何其他内容。

> **注意：** 默认情况下，Visual Studio 通过在 XAML 文件中设置 `Width` 和 `Height` 属性，将 `Canvas` 的大小设置为 640×480。然而，这里存在一个潜在的差异，因为 `Canvas` 内部的内容允许超出其边界。因此，如果您将一个 640×480 的 `Canvas` 放置在一个尺寸更大的 Silverlight 内容区域中，您将看到内容延伸到这些边界之外。通常，您不会看到这种行为，因为如前所述，在“Silverlight 初始化脚本”一节中，Silverlight 内容区域也通过样式规则限制为 640×480。

## 在 Canvas 中定位元素



为了在`Canvas`中定位元素，你需要使用**附加属性**。附加属性是另一个从 WPF 引入的概念。本质上，附加属性是由一个类定义但被另一个类使用的属性。附加属性是一个关键的扩展性机制，因为它们允许类在没有预先规划的情况下以灵活的方式进行交互。例如，`Canvas`定义了三个附加属性：`Left`、`Top`和`ZIndex`。`Canvas`内部的元素可以使用这些属性来定位自身。这比将这些属性定义为某些基元素类的一部分是更好的解决方案，因为它更加松散耦合。元素不需要专门设计来与`Canvas`配合工作——它们自然就能做到。并且当 Silverlight 添加更多布局管理器时，它们将包含自己的一套与布局相关的附加属性。从概念上讲，将这些属性“附加”到`Canvas`上也更有意义，因为读取这些值并对其采取行动的是`Canvas`，而不是被包含的元素。

要在 XAML 中设置附加属性，你需要使用带句点的两部分语法。左侧部分是定义该属性的类名（如`Canvas`），而右侧部分是属性名（如`Top`）。以下是一个示例，将一个`Rectangle`放置在`Canvas`中的特定位置：

```xml
<Rectangle x:Name="rect" Canvas.Top="30" Canvas.Left="30"
Fill="Blue" Height="50" Width="50" />
```

坐标从左上角开始测量，因此这会创建一个距离顶部和左侧边缘各 30 像素的形状。如果你不设置`Top`和`Left`属性，它们默认为 0，这会将元素放置在左上角（正如上一个示例中演示的`TextBlock`那样）。

如果你想以编程方式修改附加属性，你需要使用稍微复杂一些的语法。诀窍是在你的元素上调用`SetValue<T>`方法。你将属性的数据类型指定为类型参数，并传入两个参数：要修改的属性以及要设置的新值。以下代码行将应用于`Rectangle`的`Canvas.Top`属性设置为 100。

```csharp
rect.SetValue<double>(Canvas.TopProperty, 100);
```

在指定属性时，你使用`ClassName.PropertyNameProperty`的语法。换句话说，`Canvas.Top`属性由一个名为`Canvas.TopProperty`的静态字段表示。

## 在 Canvas 中层叠元素

如果你有多个重叠的元素，你可以设置附加的`Canvas.ZIndex`属性来控制它们如何分层。

通常，你添加的所有元素都具有相同的`ZIndex`：0。当元素具有相同的`ZIndex`时，它们按照在 XAML 标记中声明的相同顺序显示。在标记中稍后声明的元素显示在较早声明的元素之上。

但是，你可以通过增加其`ZIndex`将任何元素提升到更高的层级。这是因为较高`ZIndex`的元素*总是*出现在较低`ZIndex`的元素之上。以下是一个使用此技术来反转两个矩形层叠顺序的示例：

```xml
<Rectangle Canvas.Left="60" Canvas.Top="80" Canvas.ZIndex="1"
Fill="Blue" Width="50" Height="50" />
<Rectangle Canvas.Left="70" Canvas.Top="120" Width="100" Height="50"
Fill="Yellow" />
```

现在黄色矩形将叠加在蓝色矩形之上，尽管它在标记中声明得更早。

![Image 7](img/index-25_1.png)

**20**

■ SILVERLIGHT AND ASP.NET REVEALED

■**注意** 你为`Canvas.ZIndex`属性使用的实际值没有意义。重要的是一个元素的`ZIndex`值与另一个元素的`ZIndex`值之间的比较。你可以使用任何正整数或负整数来设置`ZIndex`。

`ZIndex`属性在你需要以编程方式更改元素位置时特别有用。只需在你想要修改的元素上调用`SetValue<T>`方法，并传入你想要应用的新`ZIndex`值。不幸的是，没有`BringToFront()`或`SendToBack()`方法——如果你想要实现此行为，需要由你自己跟踪最高和最低的`ZIndex`值。

## 拖拽圆形

你可以通过一个简单的示例将这些概念结合起来。

图 6 展示了一个 Silverlight 应用程序，它允许你绘制和移动小圆形。每次你点击`Canvas`时，就会出现一个红色圆形。要移动一个圆形，你只需点击并将其拖拽到新位置。当你点击一个圆形时，它会从红色变为绿色。最后，当你释放圆形时，它会变为橙色。你可以添加的圆形数量或在其绘图表面上移动它们的次数没有限制。

**图 6.** *拖拽形状*

每个圆形都是`Ellipse`对象的一个实例。显然，你无法在 XAML 标记中定义所有需要的椭圆。相反，你需要一种方法，在用户每次点击`Canvas`时动态生成`Ellipse`对象。

创建一个`Ellipse`对象并不十分困难——毕竟，你可以像实例化任何其他.NET 对象一样实例化它，设置其属性，并附加事件处理程序。你甚至可以使用`SetValue<T>`方法来设置附加属性，将其放置在`Canvas`中的正确位置。然而，还有一个细节需要处理——你需要一种方法将`Ellipse`放入`Canvas`中。这很容易，因为`Canvas`类暴露了一个包含所有子元素的`Children`集合。一旦你将一个元素添加到此集合中，它就会出现在`Canvas`中。

此示例的 XAML 页面为`Canvas.MouseLeftButtonDown`事件使用了一个单一的事件处理程序。没有定义其他元素。

```xml
<Canvas x:Name="parentCanvas" ...
MouseLeftButtonDown="canvas_Click">
</Canvas>
```

在代码隐藏类中，你需要两个成员变量来跟踪椭圆拖拽操作当前是否正在进行：

```csharp
// Keep track of when an ellipse is being dragged.
private bool isDragging = false;

// When an ellipse is clicked, record the exact position
// where the click is made.
private Point mouseOffset;
```

以下是当`Canvas`被点击时创建椭圆的事件处理代码：

```csharp
private void canvas_Click(object o, MouseEventArgs e)
{
    // Create an ellipse (unless the user is in the process
    // of dragging another one).
    if (!isDragging)
    {
        // Give the ellipse a 50-pixel diameter and a red fill.
        Ellipse ellipse = new Ellipse();
        ellipse.Fill = new SolidColorBrush(Colors.Red);
        ellipse.Width = 50;
        ellipse.Height = 50;

        // Use the current mouse position for the center of
        // the ellipse.
        Point point = e.GetPosition(this);
        ellipse.SetValue<double>(Canvas.TopProperty,
            point.Y - ellipse.Height/2);
        ellipse.SetValue<double>(Canvas.LeftProperty,
            point.X - ellipse.Width/2);

        // Watch for left-button clicks.
        ellipse.MouseLeftButtonDown += ellipse_MouseDown;

        // Add the ellipse to the Canvas.
        this.Children.Add(ellipse);
    }
}
```

这段代码不仅创建了椭圆，还连接了一个事件处理程序，该处理程序在椭圆被点击时响应。此事件处理程序更改椭圆颜色并启动椭圆拖拽操作：

```csharp
private void ellipse_MouseDown(object o, MouseEventArgs e)
{
    // Dragging mode begins.
    isDragging = true;
    Ellipse ellipse = (Ellipse)o;

    // Get the position of the click relative to the ellipse
    // so the top-left corner of the ellipse is (0,0).
    mouseOffset = e.GetPosition(ellipse);

    // Change the ellipse color.
    ellipse.Fill = new SolidColorBrush(Colors.Green);

    // Watch this ellipse for more mouse events.
    ellipse.MouseMove += ellipse_MouseMove;
    ellipse.MouseLeftButtonUp += ellipse_MouseUp;

    // Capture the mouse. This way you'll keep receiveing
    // the MouseMove event even if the user jerks the mouse
    // off the ellipse.
}
```



`ellipse.CaptureMouse();`

}

椭圆实际上直到`MouseMove`事件发生时才被移动。此时，在椭圆上设置`Canvas.Left`和`Canvas.Top`附加属性，将其移动到新位置。坐标基于鼠标的当前位置设置，并考虑用户最初点击的点。然后，椭圆会随鼠标无缝移动，直到释放鼠标左键。

```
private void ellipse_MouseMove(object o, MouseEventArgs e)
{
    if (isDragging)
    {
        Ellipse ellipse = (Ellipse)o;

        // Get the position of the ellipse relative to the Canvas.
        Point point = e.GetPosition(this);

        // Move the ellipse.
        ellipse.SetValue<double>(Canvas.TopProperty, point.Y - mouseOffset.Y);
        ellipse.SetValue<double>(Canvas.LeftProperty, point.X - mouseOffset.X);
    }
}
```

当释放鼠标左键时，代码会更改椭圆的颜色，释放鼠标捕获，并停止监听`MouseMove`和`MouseUp`事件。用户可以再次点击椭圆以重新开始整个过程。

```
private void ellipse_MouseUp(object o, EventArgs e)
{
    if (isDragging)
    {
        Ellipse ellipse = (Ellipse)o;

        // Change the ellipse color.
        ellipse.Fill = new SolidColorBrush(Colors.Orange);

        // Don't watch the mouse events any longer.
        ellipse.MouseMove += ellipse_MouseMove;
        ellipse.MouseLeftButtonUp += ellipse_MouseUp;
        ellipse.ReleaseMouseCapture();
        isDragging = false;
    }
}
```

## 文本

正如你已经了解的，使用`TextBlock`元素向 Silverlight 用户界面添加文本。`TextBlock`元素包含几个关键属性，如表 2 所述。

**表 2.** `TextBlock`属性

| 属性 | 描述 |
|------|------|
| `FontFamily` | 指定要使用的字体名称，例如`Times New Roman`或`Arial`。此名称不应包含任何格式信息——换句话说，不要使用像`Times New Roman Bold`这样的值。默认值为`Portable User Interface`，这是 Silverlight 附带的`Lucida Sans`字体的别名。 |
| `FontSize` | 以像素为单位指定字体大小。默认值为 14.666 像素，正好是 11 磅。 |
| `FontStyle` | 指定字体样式是正常还是斜体。默认值为`Normal`。 |
| `FontWeight` | 描述字体的相对粗细。默认值为`Normal`。`FontWeight`枚举定义了所有支持的值，例如`Thin`、`Light`、`Medium`、`Bold`、`ExtraBold`、`Black`等。 |
| `FontStretch` | 描述字体形式从其正常宽高比拉伸的程度，通过水平拉伸或压缩字母。默认值为`Normal`。`FontStretch`枚举定义了所有支持的值，例如`UltraCondensed`、`Condensed`、`Medium`、`Expanded`等。 |
| `TextDecorations` | 允许使用`TextDecorations`命名空间中的值对字体应用额外的图形细节。目前只有两个选项：`Normal`（默认）和`Underline`。 |
| `TextWrapping` | 允许将文本换行到多行。可以选择`NoWrap`（默认）、`Wrap`或`WrapWithOverflow`。`Wrap`和`WrapWithOverflow`都启用文本换行。区别在于，如果没有空格或连字符可以断开，`WrapWithOverflow`允许单个长单词超出元素边界，而`Wrap`在这种情况下会拆分单词。 |

> **注意** 通常，不需要设置`TextBlock`的`Width`和`Height`。`TextBlock`会自动设置为足够高以显示当前字体的一行文本，并且足够宽以容纳所有提供的文本（即使这意味着`TextBlock`超出 Silverlight 内容区域的边界，因此不可见）。但是，如果要使用文本换行，必须设置`TextBlock`的宽度以限制行的长度。这会使文本内容流向后续行，并导致`TextBlock`的高度增加以容纳所有文本。

![Image 8](img/index-29_1.png)



虽然你可以通过 `FontFamily` 属性设置任意字体，但无法保证你想要的字体在客户端计算机上可用。为了获得一致的效果，你应该使用 Silverlight 自带的、如图 7 所示的核心字体之一。

**图 7.** *Silverlight 字体*

与设置 ASP.NET 控件字体时类似，你可以提供一个逗号分隔的列表，将首选字体放在开头，后备字体放在末尾。

在某些情况下，你可能只想格式化 `TextBlock` 中的部分内容。你可以通过在 `TextBlock` 内嵌套一个 `Run` 元素来实现这一点。`Run` 代表任意一段格式相同的文本。以下是一个使用示例：

```
<TextBlock FontFamily="Arial" Width="400" TextWrapping="Wrap">
  To create the Silverlight control, you use
  the <Run Foreground="Maroon" FontFamily="Courier New">createObjectEx()</Run> JavaScript function.
</TextBlock>
```

除了 `Run` 元素，你还可以在 `TextBlock` 内放置一个 `LineBreak` 元素来强制换行。

> **注意** 如果你在 `<TextBlock>` 内的文本开头或结尾放置了额外的空白字符，这些空白字符将被忽略。

## 与 HTML 交互

Silverlight 包含一组托管类，这些类在托管代码中复制了 HTML DOM（文档对象模型）。这些类允许你的 Silverlight 代码与同一页面上的 HTML 内容进行交互。根据具体场景，这种交互可能涉及读取控件值、更新文本或向页面添加新的 HTML 元素。

执行这些操作所需的类属于 `System.Silverlight.dll` 程序集，位于 `System.Windows.Browser` 命名空间中。这些类包括：`HtmlElement`，代表任何 HTML 元素；`HtmlObject`，代表 HTML DOM 中可编写脚本的对象（例如，框架集中的窗口）；以及 `HtmlDocument`，代表完整的 HTML 文档。要获取这些类的活动实例，你需要使用 `HtmlPage` 辅助类，该类提供了表 3 中列出的静态成员。

> SILVERLIGHT 与 ASP.NET 揭秘

**25**

**表 3.** *HtmlPage 类的静态成员*

| 成员 | 描述 |
| --- | --- |
| `BrowserInformation` | 返回一个 `BrowserInformation` 对象，其中包含浏览器版本、平台、用户代理字符串和 Cookie 支持信息。 |
| `Cookies` | 提供所有当前 HTTP Cookie 的集合。你可以读取或设置这些 Cookie 中的值。Cookie 提供了一种简单、低成本的方式，用于将信息从服务器端 ASP.NET 代码传输到客户端 Silverlight 代码。 |
| `CurrentBookmark` | 返回 URL 字符串中可选的书签部分，该部分可以指向页面上的特定锚点。你可以使用 `NavigateToBookmark()` 移动到不同的书签。 |
| `Document` | 返回代表当前 HTML 文档的 `HtmlDocument` 对象。 |
| `DocumentUri` | 以 `Uri` 对象的形式返回当前文档的 URL。 |
| `QueryString` | 以单个长字符串的形式返回 URL 的查询字符串部分，你需要自行解析该字符串。 |
| `Window` | 返回一个代表当前浏览器窗口的 `HtmlObject`。 |
| `Navigate()` | 将浏览器导航到另一个页面。你可以使用 `Navigate()` 方法的重载版本来指定目标框架。 |
| `NavigateToBookmark()` | 滚动到当前页面中的特定书签。 |
| `Submit()` | 提交页面。如果你在 ASP.NET 页面中托管 Silverlight 控件，这非常有用，因为它会触发回发，从而允许服务器端代码运行。 |

如果你想与当前页面上的 HTML 内容进行交互，`HtmlPage.Document` 属性是最好的起点。一旦获得了代表页面的 `HtmlDocument` 对象，你就可以向下浏览元素树（从 `HtmlDocument.DocumentElement` 开始），或者搜索具有特定名称的元素（使用 `HtmlDocument` 类的 `GetElementByID()` 或 `GetElementsByTagName()` 方法）。当你获得一个特定的 `HtmlElement` 时，你可以为其设置焦点、添加或删除子元素，或者修改文本内容。



■**提示** 你可以使用 `System.Windows.Browser` 命名空间中的 `HttpUtility` 类来执行常见任务，例如 HTML 编码和解码（使文本在网页中安全显示）以及 URL 编码和解码（使文本在 URL 中安全使用——例如，作为查询字符串参数）。

例如，假设你的 Silverlight 内容区域下方有这段 HTML 标记（且你的 Silverlight 内容区域并未填满整个浏览器窗口），如下所示：

```html
<html >
<head>
<title>Silverlight 项目测试页面</title>
<script type="text/javascript" src="Silverlight.js"></script>
<script type="text/javascript" src="TestPage.html.js"></script>
<style type="text/css">
.silverlightHost { width: 640px; height: 480px; }
</style>
</head>
<body>
<div id="SilverlightControlHost" class="silverlightHost">
<script type="text/javascript">
createSilverlight();
</script>
</div>
<div>
<hr />
<p id="paragraph"></p>
</div>
</body>
</html>
```

你可以在任何 Silverlight 事件处理程序中获取一个代表该段落的 `HtmlElement` 对象。以下代码获取该段落并修改其中的文本：

```csharp
HtmlElement element = HtmlPage.Document.GetElementByID("paragraph");
element.SetProperty("innerHTML",
"此 HTML 段落已被 Silverlight 更新。");
```

你会注意到，Silverlight 与 HTML DOM 之间的转换并非完美无缺。Silverlight 并未包含完整的 HTML DOM，而只是一个轻量级版本，它基于一个基本的 `HtmlElement` 类进行了标准化。为了有意义地操作此元素，你通常需要使用 `SetProperty()` 方法设置一个 HTML DOM 属性（例如上例中的 `innerHTML`），并将属性名称作为字符串提供。

反向交互也是可能的——换句话说，允许 HTML 元素在响应特定事件时触发你的 Silverlight 代码。最简单的方法是在 Silverlight 代码中使用 `HtmlElement.AttachEvent()` 方法来连接你的事件处理程序。你可以在任何时候执行此操作，但最合理的做法是在 Silverlight 内容首次初始化时（通过响应 `Canvas.Loaded` 事件）执行一次。

以下是一个示例，它将 Silverlight 事件处理程序连接到 HTML `<p>` 元素的 `onclick` 事件：

```csharp
public partial class Page : Canvas
{
    private void Page_Loaded(object o, EventArgs e)
    {
        InitializeComponent();
        element.AttachEvent("onclick", paragraph_Click);
    }

    private void paragraph_Click(object o, HtmlEventArgs e)
    {
        txt.Text =
            "你点击了一个 HTML 元素，但这个 Silverlight 应用程序注意到了。";
    }
}
```

同样，你需要知道 HTML DOM 事件的名称。换句话说，你需要具备 JavaScript 技能，才能在 Silverlight 和 HTML 之间实现跨越。

这项技术实现了令人印象深刻的功能。通过 Silverlight 作为中介，你可以使用客户端 C# 代码来编写 HTML 页面的脚本，而无需使用通常所需的 JavaScript。

图 8 展示了此代码的实际运行效果。

**图 8.** *Silverlight 与 HTML 的交互*

在某些情况下，你可能会选择通过另一层来加深集成。与其将 Silverlight 事件处理程序直接连接到 HTML DOM 事件，不如将事件连接到 JavaScript 方法，然后让该 JavaScript 方法调用你的 Silverlight 代码。这稍微复杂一些。为了使其正常工作，你需要执行以下步骤：

1. 在 Silverlight 代码中创建一个公共方法，公开你希望网页使用的信息或功能。你需要坚持使用简单的数据类型，例如字符串、布尔值和数字，除非你愿意额外进行将对象序列化为更简单形式的工作。

2. 使用 `Scriptable` 属性标记该方法。

3. 使用 `Scriptable` 属性标记你的 Silverlight 类（从 `Canvas` 派生的自定义类）。



**4.** 要公开你的 Silverlight 方法给 JavaScript，请在 `Page_Loaded()` 事件处理程序中调用 `WebApplication.RegisterScriptableObject()` 方法，此时你的 Silverlight 内容首次加载。

只要你完成了所有这些步骤，你的 JavaScript 代码就能像调用 Silverlight 控件的方法一样调用你的 Silverlight 方法。

例如，考虑下面展示的代码隐藏类，它包含一个名为 `RemoveGradient()` 的可脚本化方法：

```
[Scriptable]
public partial class Page : Canvas
{
    public void Page_Loaded(object o, EventArgs e)
    {
        // Required to initialize variables
        InitializeComponent();
        WebApplication.Current.RegisterScriptableObject("SilverlightPage", this);
    }

    [Scriptable]
    public void RemoveGradient()
    {
        this.Background = new SolidColorBrush(Colors.LightGray);
    }
    ...
}
```

`RemoveGradient()` 方法以名称 `Canvas` 注册。因此，Silverlight 会创建一个名为 `Canvas` 的属性，并在该属性上公开 `RemoveGradient()` 方法。你可以使用任何你想要的属性名称，但在此示例中，强调该方法附加到 `Canvas` 是有意义的，因为调用它会影响 `Canvas`。

现在你只需要一个调用 `RemoveGradient()` 方法的 JavaScript 函数：

```
<script type="text/javascript">
function removeGradient()
{
    var control = document.getElementById("SilverlightControl");
    control.Content.Canvas.RemoveGradient();
}
</script>
```

你可以随时触发这个 JavaScript 方法。以下是一个示例，当点击段落时触发它：

```
<p onclick="removeGradient()">Click here to remove the gradient</p>
```

现在点击段落会触发 `removeGradient()` JavaScript 函数，该函数进而调用属于你的 Silverlight 类的 `RemoveGradient()` 方法。

## 独立存储

Silverlight 代码不允许写入文件系统的任意位置（或从中读取）。显然，如果这种能力*可能*实现，它将破坏 Web 浏览器的安全沙箱模型。

然而，需要永久存储数据的 Silverlight 应用程序仍然有一个选择。它们可以使用*独立存储*。

独立存储提供了一个虚拟文件系统，允许你将数据写入一个小的、特定于用户和应用程序的存储槽。硬盘上的实际位置是混淆的（因此无法事先知道数据将被写入的确切位置），并且总可用空间为 512 KB。

一个典型的位置是形如 `c:\Document and Settings\[UserName]\Local Settings\Application Data\Isolated Storage\[Guid_Identifier]` 的路径。一个用户的独立存储中的数据对所有其他非管理用户是受限的。

> **注意** 独立存储是普通网页中持久性 cookie 的 .NET 等效物——它允许将少量信息存储在专用位置，该位置具有特定的控制措施以防止恶意攻击（例如试图填满硬盘或替换系统文件的代码）。

独立存储非常易于使用，因为它公开了与普通文件访问相同的基于流的模型。你只需使用 `System.IO.IsolatedStorage` 命名空间中的类型。首先调用 `IsolatedStorageFile.GetUserStoreForApplication()` 方法获取当前用户和应用程序的独立存储引用（每个应用程序获得一个单独的存储）。然后，你可以使用 `IsolatedStorageFileStream` 在该位置创建一个虚拟文件。以下是一个示例，将当前日期写入独立存储中名为 `date.txt` 的虚拟文件。要按原样使用此代码，你必须导入 `System.IO` 和 `System.IO.IsolatedStorage` 命名空间。

```
// Write to isolated storage.
try
{
    IsolatedStorageFile store =
        IsolatedStorageFile.GetUserStoreForApplication();
    using (IsolatedStorageFileStream fs = new IsolatedStorageFileStream(
        "date.txt", FileMode.Create, store))
    {
        StreamWriter w = new StreamWriter(fs);
        w.Write(DateTime.Now);
        w.Close();
    }
}
```



```csharp
txtData.Text = "Data written to date.txt";
}
catch (Exception err)
{
    txtData.Text = err.Message;
}
```

检索信息同样简单。你只需以读取模式打开 `IoslatedStorageFileStream`：

```csharp
// 从独立存储中读取。
try
{
    IsolatedStorageFile store =
        IsolatedStorageFile.GetUserStoreForApplication();
    using (IsolatedStorageFileStream fs = new IsolatedStorageFileStream(
        "date.txt", FileMode.Open, store))
    {
        StreamReader r = new StreamReader(fs);
        txtData.Text = r.ReadLine();
        r.Close();
    }
}
```

**30** ■ SILVERLIGHT 与 ASP.NET 揭秘

```csharp
catch (Exception err)
{
    // 如果尝试打开不存在的文件，将会发生异常。
    txtData.Text = err.Message;
}
```

你可以通过随可下载示例附带的 `IsolatedStorageTest.html` 页面来测试这段代码。

与完整的 .NET Framework 不同，Silverlight 版本的 `IsolatedStorageFile` 类不包含 `IsolatedStorageFile.GetFileNames()` 和 `IsolatedStorageFile.GetDirectoryNames()` 等方法，这些方法允许你枚举独立存储中的内容。相反，你只能获取当前应用程序的当前存储，并通过名称创建或检索文件。

## Silverlight 与 ASP.NET

你目前看到的 Silverlight 示例可以用于基本的独立网站或 ASP.NET Web 应用程序。如果你想在 ASP.NET 网站中使用它们，只需将 Silverlight 文件添加到你的网站文件夹或 Web 项目中。你复制的是部署 Silverlight 应用程序时所需的相同文件——除了源代码文件之外的所有内容。（有关 Silverlight 部署的更多信息，请参阅“Silverlight 编译”部分。）遗憾的是，ASP.NET 开发流程和 Silverlight 开发流程在 Visual Studio 中尚未集成。因此，你需要单独编译 Silverlight 项目，并手动复制编译后的程序集。（你不能简单地添加对编译后程序集的引用，因为 Visual Studio 会将引用的程序集放置在 `Bin` 文件夹中，以便 ASP.NET 服务器端代码可以访问，但这并非你所需。相反，你需要将其放置在 `ClientBin` 文件夹中，这是你的 HTML 入口页面期望找到它的位置。）这种方法允许你将 Silverlight 和 ASP.NET 页面并排放置在同一个网站上；但它们并未以任何方式集成。你可以从一个页面导航到另一个页面（例如，使用链接将用户从 ASP.NET Web 窗体发送到 Silverlight 入口页面），但服务器端和客户端代码之间没有交互。在许多情况下，这种设计是完全合理的，因为 Silverlight 应用程序代表了网站中一个独立的“小程序”。在其他场景中，你可能希望共享部分数据模型，或者将服务器端处理和客户端处理集成到单个任务中。

## ASP.NET Futures

ASP.NET Futures 版本包含两个用于呈现 Silverlight 内容的 ASP.NET Web 控件：`Xaml` 和 `Media`（将在以下章节中描述）。这两个控件都位于名为 `Microsoft.Web.Preview.dll` 的程序集中，你可以在类似 `c:\Program Files\Microsoft ASP.NET\ASP.NET Futures July 2007\v1.2.61025\3.5` 的目录中找到它。

为了使用 `Xaml` 和 `Media` 控件，你需要引用 `Microsoft.Web.Preview.dll` 程序集。你还需要为 `Microsoft.Web.Preview.UI.Controls` 命名空间（`Xaml` 控件所在的位置）注册一个控件标签前缀。以下是你可以在网页中添加的 `Register` 指令（紧跟在 `Page` 指令之后），以便将熟悉的 `asp` 标签前缀用于新的 ASP.NET Futures 控件：

```aspx
<%@ Register Assembly="Microsoft.Web.Preview"
    Namespace="Microsoft.Web.Preview.UI.Controls" TagPrefix="asp" %>
```

**31** ■ SILVERLIGHT 与 ASP.NET 揭秘

或者，你可以在 `web.config` 文件中注册控件前缀，使其自动应用于所有页面：

```xml
<?xml version="1.0"?>
<configuration>
    ...
    <system.web>
        <pages>
            <controls>
                <add tagPrefix="asp" namespace="Microsoft.Web.Preview.UI.Controls"
                    assembly="Microsoft.Web.Preview" />
                ...
            </controls>
        </pages>
        ...
    </system.web>
    ...
</configuration>
```

除了手动添加程序集引用和编辑 `web.config` 文件之外，你还可以使用 Visual Studio 网站模板。选择 **文件** ➤ **新建** ➤ **网站**，然后选择 **ASP.NET Futures 网站**。

当你采用这种方法时，`web.config` 文件中最终会添加更多的新设置，这些设置是为了启用其他与 Silverlight 无关的 ASP.NET Futures 功能。完成这些配置步骤后，你就可以在网页中放置 `Xaml` 和 `Media` 控件了。

你需要手动输入这些控件的标记，因为它们不会出现在工具箱中。（你可以将它们添加到工具箱，但考虑到 ASP.NET Futures 近期可能会有更新的版本，这可能不值得费心。）

### Xaml 控件

正如你之前所学，HTML 入口页面使用一个 `<div>` 占位符和一小段 JavaScript 代码来创建 Silverlight 内容区域。你完全可以采用相同的方法在 ASP.NET Web 窗体中放置 Silverlight 内容区域。不过，有一个快捷方式可以使用。你可以使用 `Xaml` 控件，而无需手动创建 `<div>` 标签和添加 JavaScript 代码。

`Xaml` 控件使用的技术与之前看到的 HTML 入口页面基本相同，它会渲染一个 `<div>` 标签并添加 JavaScript。其优势在于，你可以通过服务器端的属性来指定要使用的 XAML 页面（并配置一些额外的细节）。这为你提供了一个稍微简单的模型，并且可以轻松地动态更改这些细节（例如，根据服务器端信息（如当前用户的身份）选择不同的 XAML 页面）。

以下是用于显示名为 `Page.xaml` 的 XAML 文件的 ASP.NET 标记：

```aspx
<form id="form1" runat="server">
    <asp:ScriptManager ID="ScriptManager1" runat="server" />
    <asp:Xaml XamlUrl="~/Page.xaml" runat="server"></asp:Xaml>
</form>
```

你可以在 `Xaml` 控件上设置多个属性来配置 Silverlight 内容区域的创建方式，包括 `Height`、`Width`、`MinimumSilverlightVersion`、`SilverlightBackColor` 和 `EnableHtmlAccess`。你还可以将 `Xaml` 控件附加到两个 JavaScript 函数。将 `OnClientXamlError` 设置为一个 JavaScript 函数的名称，该函数将在 Silverlight XAML 无法加载时触发；将 `OnClientXamlLoaded` 设置为一个 JavaScript 函数的名称，该函数将在 Silverlight 内容区域成功创建时触发。

![图片 10](img/index-37_1.png)

**32** ■ SILVERLIGHT 与 ASP.NET 揭秘

你还需要将 XAML 页面添加到你的网站。遗憾的是，当前版本的 ASP.NET Futures 不包含用于 Silverlight 1.1 内容的 XAML 模板。相反，它包含一个用于 Silverlight 1.0 内容的 XAML 模板，并附带一个 JavaScript 代码隐藏文件。（选择此方案是为了与不支持客户端 C# 和精简版 CLR 的 Silverlight 1.0 兼容。）将 Silverlight 1.1 内容与 `Xaml` 控件一起使用的最简单方法是在专用的 Silverlight 项目中创建 XAML 页面。然后，你可以将 XAML 文件和 `ClientBin` 文件夹复制到你的 ASP.NET 网站。这种额外的工作并非技术限制所致——它仅仅是预发布软件的限制。

### Media 控件

`Media` Web 控件为 Silverlight 中的 `MediaElement` 类提供了一个服务器端抽象。（如前所述，`MediaElement` 是一个管理音频或视频文件播放的 Silverlight 元素。）



# 使用 `MediaElement` 与服务器端 `Media` 控件

显而易见的问题是：“何时应该使用 `MediaElement`，何时应该优先使用服务器端的 `Media` Web 控件？”它们本质上是一回事——毕竟，服务器端的 `Media` Web 控件会渲染一个 `MediaElement`，尽管它在服务器端需要稍多一些工作。使用 `Media` Web 控件的主要优势在于，你可以通过服务器端代码设置其部分属性。例如，你可以根据数据库中的信息设置媒体 URL，甚至通过数据绑定来提取它。

以下是定义 `Media` 控件的一个示例：

```xml
<asp:Media runat="server" ID="Media1"
    AutoPlay="true" MediaUrl="MyVideoFile.wmv"
    SilverlightBackColor="blue" MediaSkin="Professional"
    Height="240" Width="320" />
```

这会创建一个包含媒体播放器的 Silverlight 控件，如图 9 所示。

**图 9.** *Silverlight 媒体播放器*

媒体播放器会尝试访问 `MyViewFile.wmv` 文件，并立即开始播放。为了优化视频播放体验，媒体播放器在播放时会下载并缓冲小块视频数据。最棒的是，Silverlight 媒体播放器无需 Windows Media Player 即可运行。它更轻量、性能更佳，并且用户界面（播放按钮、皮肤等）更具可定制性。

要充分利用 Silverlight 的媒体播放能力，你需要仔细查看 `Media` 控件提供的属性。表 4 列出了一些最重要的属性。

**表 4.** *Media Web 控件的属性*

| 属性 | 描述 |
|------|------|
| `MediaUrl` | 标识媒体文件的位置。你可以使用 `.wma`、`.wmv`、`.mp3` 和 `.asx` 文件类型。你可以指定 Web 服务器上文件的相对路径（如前面的示例所示），或者提供指向其他位置的完整 URL。 |
| `AutoPlay` | 设置页面初始化时是否立即开始播放。默认值为 `false`，这意味着用户需要使用播放控件来启动播放。 |
| `AutoScale` | 设置是否应调整 XAML 大小以适应播放器尺寸。默认值为 `true`。 |
| `LoopCount` | 设置媒体文件循环（重复）播放的次数。使用值 `0` 可连续循环播放媒体文件。 |
| `MediaSkin` | 指定决定媒体播放器外观的“皮肤”。媒体播放器包含多种内置皮肤，它们具有不同的图形、颜色和动画效果。每种皮肤都定义在嵌入 Silverlight 程序集的 XAML 资源中。皮肤由 `MediaSkin` 枚举定义，包括 `AudioGray`、`Basic`、`Blitz`、`Classic`、`Expression`、`Game`、`Professional` 和 `Simple`。 |
| `PlaceholderImageUrl` | 指定在打开媒体文件时显示的占位图像的 URL。一旦媒体文件被打开，此图像将被视频的第一帧替换。 |
| `Volume` | 将音量设置为介于 0（静音）和 1（最大音量）之间的值。 |
| `Muted` | 确定音频最初是否应静音。默认值为 `false`。 |
| `StartTime` | 指定媒体文件中开始播放的位置（以秒为偏移量）。默认情况下，播放从文件开头开始。 |
| `Duration` | 设置媒体在停止前应播放的秒数。默认情况下，播放整个媒体文件。 |

`Media` 控件还有几个此处未涵盖的功能：

- 你可以定义链接到媒体文件中特定位置的章节，并在媒体播放器中显示它们。然后，用户可以直接跳转到这些章节之一。
- 你可以将媒体播放器的任何皮肤导出为 XAML，进行自定义，然后在网页上使用该自定义版本。
- 你可以使用 JavaScript 方法控制媒体播放。这为你提供了另一种与 ASP.NET 交互的方式，因为你可以创建与媒体播放器交互的 ASP.NET AJAX 例程。

你还可以设置各种 `On*Xxx*` 属性（如 `OnClientMediaEnded` 和 `OnClientMediaFailed`），以便在媒体播放器中发生特定事件时触发 JavaScript 函数。

有关这些更高级任务的详细信息，请参阅 http://quickstarts.asp.net/Futures/Silverlight/media.aspx。

## 在 Silverlight 和 ASP.NET 之间通信

如果你的网站包含 ASP.NET 代码和 Silverlight 内容，你可能希望将一些信息从一侧传递到另一侧。有几种方法可以实现这种交互。以下是两种简单的方法：

- 当将用户从 ASP.NET 网页重定向到 Silverlight 入口页面时，你可以在 cookie 或查询字符串中提供启动信息。Silverlight 代码可以使用 `System.Windows.Browser` 命名空间中的类访问此信息，如“与 HTML 交互”部分所述。
- 类似地，你的 Silverlight 应用程序可以通过调用 `HtmlPage.Navigate()` 在导航到 ASP.NET Web 表单之前使用查询字符串或设置 cookie。如果 Silverlight 控件位于 ASP.NET Web 表单上，它可以调用 `HtmlPage.Submit()` 来触发回发。这也在“与 HTML 交互”部分中进行了描述。

这两种技术都允许你在从客户端切换到服务器端（反之亦然）时发送信息。例如，如果你的 Silverlight 控件调用 `HtmlPage.Submit()`，则整个页面被回发，Silverlight 应用程序结束，并创建 ASP.NET 对象。如果你希望用户对你的 Silverlight 应用程序执行另一个操作，你需要返回一个包含 Silverlight 内容的新页面。然后，Silverlight 控件需要重新创建并初始化。

另一种选择是允许长时间运行的 Silverlight 应用程序触发一些服务器端代码，而无需实际回发页面。这样，应用程序可以继续运行。最简单的方法是让 Silverlight 应用程序调用 ASP.NET Web 服务，就像使用 ASP.NET AJAX 页面一样。开发模型非常方便——当你在 Silverlight 项目中添加对 Web 服务的 Web 引用时，Visual Studio 会生成调用 Web 服务所需的代理类。你只需实例化代理类并调用其方法，就像在调用 Web 服务的完整 .NET 应用程序中一样。（有关设计 Web 服务、在 Visual Studio 中生成代理类以及在富客户端中调用它们的更多信息，请参阅补充章节 2、补充章节 3 和补充章节 4，这些章节可在 http://www.apress.com/book/view/1590598938 上找到。）

> **注意** 在当前 Silverlight 版本中，你无法启动跨域 Web 服务调用。换句话说，你只能调用 Silverlight 页面所在网站的 Web 服务。

## 2D 绘图

你可能已经注意到，Silverlight 包含的元素相对较少，并且没有富客户端开发人员习惯的高级控件（如按钮、文本框、列表框、滚动条等）。所有这些细节都计划在未来的版本中实现，但 Silverlight 的第一个版本专注于两个不同的领域——2D 绘图和动画。接下来，你将考虑这两个功能领域。

Silverlight 的 2D 绘图支持是许多更复杂功能（如自定义绘制控件、交互式图形和动画）的基础。即使你计划在更高级别上编码并处理功能更强大的 Silverlight 控件（当它们出现时），你也需要对绘图基础知识（如几何图形、画笔和透明度）有扎实的理解。

### 创建 XAML 图形



在许多情况下，你不会手动创建 Silverlight 艺术图形。相反，你（或设计师）会使用设计工具创建矢量图，然后将其导出为 XAML。最终得到的导出 XAML 文档本质上是一个包含多个 `Shape` 元素的 `Canvas`。你可以将这个 `Canvas` 放入现有的 `Canvas` 中，以展示你的艺术作品。

`Microsoft Expression Design` 是一个原生支持 XAML 的设计工具示例。然而，许多其他流行格式也有可用的插件和转换工具。例如，你可以使用位于 `http://www.mikeswanson.com/xamlexport` 的转换器将 Adobe Illustrator 文档转换为 XAML。

Silverlight 支持其功能更强大的兄弟 WPF 中一个令人惊讶的大量子集绘图功能。在本节中，你将了解如何创建包含弧线和曲线的复杂几何图形，如何使用画笔创建渐变和其他效果，以及如何使用部分透明度。但每个 Silverlight 绘图都始于一个相对简单的要素——形状。

## 简单形状

Silverlight 包含一组表示形状的元素：`Rectangle`、`Ellipse`、`Line`、`Polyline`、`Polygon` 和 `Path`。你已经接触过 `Rectangle` 和 `Ellipse`，但尚未考虑它们所涉及的所有细节。例如，你之前专注于使用 `Fill` 属性来绘制矩形和椭圆的内部，而没有考虑允许你绘制其轮廓的 `Stroke` 属性。

所有形状类都共享一些基于表 5 中列出的属性的通用功能。在接下来的章节中，你将首先更仔细地了解这些形状类。

**表 5.** *形状属性*

| **名称** | **描述** |
| :--- | :--- |
| `Fill` | 设置绘制形状表面（其边界内的所有内容）的画笔对象。 |
| `Stroke` | 设置绘制形状边缘（其边框）的画笔对象。 |
| `StrokeThickness` | 设置边框的厚度，以像素为单位。绘制线条时，Silverlight 将宽度平分到两侧。因此，一条 10 单位宽的线条，在绘制单单位线条的位置两侧各占 5 单位空间。 |
| `StrokeStartLineCap` 和 `StrokeEndLineCap` | 确定线条起点和终点边缘的轮廓。这些属性仅对 `Line`、`Polyline` 以及（有时）`Path` 形状有效。所有其他形状都是封闭的，因此没有起点和终点。 |
| `StrokeDashArray`、`StrokeDashOffset` 和 `StrokeDashCap` | 允许你在形状周围创建虚线边框。你可以控制虚线的大小和频率，以及每条虚线起点和终点边缘的轮廓。 |
| `StrokeLineJoin` 和 `StrokeMiterLimit` | 确定形状拐角的轮廓。从技术上讲，这些属性影响不同线条相交的*顶点*，例如 `Rectangle` 的拐角。这些属性对没有拐角的形状（如 `Line` 和 `Ellipse`）无效。 |

![Image 11](img/index-41_1.png)

**36** ■ SILVERLIGHT 与 ASP.NET 揭秘

> **注意** 请记住，Silverlight 形状类是真正的元素。这意味着它们支持所有标准元素事件，允许你对鼠标移动和鼠标点击做出反应，以创建交互式界面。

## `Rectangle` 和 `Ellipse`

`Rectangle` 和 `Ellipse` 是两个最简单的形状。要创建其中任何一个，请设置熟悉的 `Height` 和 `Width` 属性（继承自 `FrameworkElement`）来定义形状的大小，然后设置 `Fill` 或 `Stroke` 属性（或两者）以使形状可见。

`Ellipse` 类没有添加任何继承自 `FrameworkElement` 之外的属性。`Rectangle` 类只添加了两个属性：`RadiusX` 和 `RadiusY`。当设置为非零值时，这些属性允许你创建漂亮的圆角。

你可以将 `RadiusX` 和 `RadiusY` 视为描述一个仅用于填充矩形拐角的椭圆。例如，如果你将两个属性都设置为 10，Silverlight 将使用半径为 10 像素的圆的边缘来绘制拐角。随着半径增大，矩形的更多部分将被圆角化。如果你将 `RadiusY` 增加得比 `RadiusX` 多，那么拐角在左右两侧会变得更平缓，而在顶部和底部边缘则更尖锐。如果你将 `RadiusX` 属性增加到与矩形的宽度匹配，并将 `RadiusY` 增加到与其高度匹配，你最终会将矩形转换为一个普通的椭圆。

图 10 显示了一些带有圆角的矩形。

**图 10.** *圆角*

## `Line`

`Line` 形状表示连接两个点的直线。起点和终点由四个属性设置：`X1` 和 `Y1`（用于第一个点）以及 `X2` 和 `Y2`（用于第二个点）。例如，下面是一条从 `(0, 0)` 延伸到 `(10, 100)` 的线条：

```xml
<Line Stroke="Blue" X1="0" Y1="0" X2="10" Y2="100"></Line>
```

`Fill` 属性对线条无效。你必须设置 `Stroke` 属性。

![Image 12](img/index-42_1.png)

**37** ■ SILVERLIGHT 与 ASP.NET 揭秘

线条中使用的坐标是相对于放置线条的左上角而言的。

当你将线条放置在 `Canvas` 上的特定位置时，线条的起点会偏移 `Canvas` 的坐标。考虑这条线：

```xml
<Line Stroke="Blue" X1="0" Y1="0" X2="10" Y2="100"
      Canvas.Left="5" Canvas.Top="100"></Line>
```

它从 `(0, 0)` 延伸到 `(10, 100)`，使用的坐标系将 `Canvas` 上的点 `(5, 100)` 视为 `(0, 0)`。这使得它等同于下面这条不使用 `Top` 和 `Left` 属性的线条：

```xml
<Line Stroke="Blue" X1="5" Y1="100" X2="15" Y2="200"></Line>
```

在 `Canvas` 上放置 `Line` 时，是否使用位置属性由你决定。通常，选择一个好的起点可以简化线条绘制。

## `Polyline`

`Polyline` 类允许你绘制一系列相连的直线。你只需使用 `Points` 属性提供 X 和 Y 坐标列表。从技术上讲，`Points` 属性需要一个 `PointCollection` 对象，但你可以使用简洁的基于字符串的语法在 XAML 中填充此集合。你只需提供一系列点，并在每个坐标之间添加空格或逗号。

一个 `Polyline` 可以只有两个点。例如，下面是一个 `Polyline`，它复制了上一个示例中从 `(5, 100)` 延伸到 `(15, 200)` 的线条：

```xml
<Polyline Stroke="Blue" Points="5,100 15,200"></Polyline>
```

下面是一个更复杂的 `Polyline`，它从 `(10, 150)` 开始。这些点稳定地向右移动，在较高和较低的 Y 值之间振荡：

```xml
<Polyline Stroke="Blue" StrokeThickness="5"
          Points="10,150 30,140 50,160 70,130 90,170 110,120
                  130,180 150,110 170,190 190,100 210,240">
</Polyline>
```

图 11 显示了最终的线条。

**图 11.** *一条具有多个线段的线条*

**38** ■ SILVERLIGHT 与 ASP.NET 揭秘

## `Polygon`

`Polygon` 与 `Polyline` 几乎相同。与 `Polyline` 类一样，`Polygon` 类有一个 `Points` 集合，用于获取坐标列表。唯一的区别是 `Polygon` 添加了一个将最后一个点连接到起点的最终线段。（如果你的最后一个点已经与第一个点相同，那么 `Polygon` 类就没有区别。）你可以使用 `Fill` 画笔填充此形状的内部。

在一个线条从不交叉的简单形状中，填充内部很容易。然而，有时你会遇到更复杂的 `Polygon`，其中哪些部分在形状“内部”（应该被填充）以及哪些部分在外部，并不一定显而易见。



例如，考虑图 12，其中有一条线穿过了多条其他线，在中心留下了一个不规则的区域，你可能想要填充它，也可能不想。显然，你可以通过将这个图形分解成更小的形状来精确控制填充的内容。但你可能并不需要这样做。

每个 `Polygon` 和 `Polyline` 都包含一个 `FillRule` 属性，它允许你在两种不同的区域填充方法之间进行选择。理解 `FillRule` 的工作原理是填充复合形状中所需区域的关键。

默认情况下，`FillRule` 设置为 `EvenOdd`。为了决定是否填充一个区域，Silverlight 会计算必须穿过多少条线才能到达形状的外部。如果这个数字是奇数，则该区域被填充；如果是偶数，则不填充。在图 12 的中心区域，你必须穿过两条线才能离开形状，因此它不会被填充。

**图 12.** *当 `FillRule` 为 `EvenOdd` 时确定填充区域* Silverlight 还包含一个 `Nonzero` 填充规则，这稍微复杂一些。本质上，对于 `Nonzero`，Silverlight 遵循与 `EvenOdd` 相同的线条计数过程，但它会考虑每条线的*方向*。如果朝一个方向（例如从左到右）的线条数量与朝相反方向（从右到左）的线条数量相等，则该区域不填充。如果这两个计数之差不为零，则该区域*被*填充。在前一个示例的形状中，如果你将 `FillRule` 设置为 `Nonzero`，内部区域会被填充。图 13 说明了原因。（在此示例中，点按绘制顺序编号，箭头显示了每条线的绘制方向。）**图 13.** *当 `FillRule` 为 `Nonzero` 时确定填充区域*

■**注意** 如果线条数量为奇数，则两个计数之差不可能为零。因此，`Nonzero` 填充规则总是至少填充与 `EvenOdd` 规则一样多的区域，并且可能还会多填充一些。

`Nonzero` 的棘手之处在于，其填充设置取决于你*如何*绘制形状，而不是形状本身的样子。例如，你可以用某种方式绘制同一个形状，使得中心区域不被填充（尽管这要别扭得多——你需要先绘制内部区域，然后以相反方向绘制外部的尖刺）。

以下是绘制图 13 所示星形的标记：

```
<Polygon Stroke="Blue" StrokeThickness="1" Fill="Yellow"
Canvas.Left="10" Canvas.Top="175" FillRule="Nonzero"
Points="15,200 68,70 110,200 0,125 134,125">
</Polygon>
```

**路径与几何图形**

`Path` 是一种与众不同的形状。与你目前所考虑的简单形状不同，`Path` 能够包含任何简单形状、形状组以及更复杂的元素（如曲线）。

`Path` 类包含一个名为 `Data` 的单一属性，它接受一个 `Geometry` 对象，该对象定义了路径所包含的形状（或形状组）。你不能直接创建 `Geometry` 对象，因为它是一个抽象类。相反，你需要使用表 6 中列出的派生类之一。

**表 6.** *几何图形类*

| **名称** | **描述** |
| :--- | :--- |
| `LineGeometry` | 表示一条直线，是 `Line` 形状的几何图形等效项 |
| `RectangleGeometry` | 表示一个矩形（可选圆角），是 `Rectangle` 形状的几何图形等效项 |
| `EllipseGeometry` | 表示一个椭圆，是 `Ellipse` 形状的几何图形等效项 |
| `GeometryGroup` | 将任意数量的 `Geometry` 对象添加到一个 `Path` 中，使用 `EvenOdd` 或 `Nonzero` 填充规则来确定要填充的区域 |
| `PathGeometry` | 表示由弧线、曲线和直线组成的更复杂的图形，可以是开放或封闭的 |

此时，你可能想知道路径和几何图形之间的区别是什么。几何图形*定义*了一个形状。路径允许你*绘制*这个形状。因此，`Geometry` 对象定义了诸如形状的坐标和大小等细节，而 `Path` 对象则提供了用于绘制它的 `Stroke` 和 `Fill` 画笔。`Path` 类还包括诸如鼠标和键盘处理等元素功能。

在接下来的部分中，你将快速了解从 `Geometry` 派生的类。

■**注意** 几何图形不仅限于与 `Path` 一起使用。你还可以将它们用于*裁剪*，以定义一个限制元素显示范围的形状区域。要使用裁剪，只需设置元素的 `Clip` 属性即可。例如，如果你将 `Canvas` 的 `Clip` 属性设置为一个椭圆，那么通常绘制在该椭圆之外的所有内容将不会被显示。

**直线、矩形和椭圆几何图形**

`LineGeometry`、`RectangleGeometry` 和 `EllipseGeometry` 类直接映射到 `Line`、`Rectangle` 和 `Ellipse` 形状。例如，你可以将使用 `Rectangle` 元素的标记：

```
<Rectangle Fill="Yellow" Stroke="Blue"
Width="100" Height="50"></Rectangle>
```

转换为使用 `Path` 元素的标记：

```
<Path Fill="Yellow" Stroke="Blue">
  <Path.Data>
    <RectangleGeometry Rect="0,0 100,50"></RectangleGeometry>
  </Path.Data>
</Path>
```

唯一真正的区别在于，`Rectangle` 形状接受 `Height` 和 `Width` 值，而 `RectangleGeometry` 接受四个数字来描述矩形的尺寸*和*位置。前两个数字描述矩形左上角所在的 X、Y 坐标点，后两个数字设置矩形的宽度和高度。你可以将矩形起始于 `(0, 0)` 以获得与普通 `Rectangle` 元素相同的效果，或者你可以使用不同的值来偏移矩形。`RectangleGeometry` 类还包含 `RadiusX` 和 `RadiusY` 属性，允许你圆角化矩形的角（如前所述）。

类似地，你可以将以下 `Line`：

```
<Line Stroke="Blue" X1="0" Y1="0" X2="10" Y2="100"></Line>
```

转换为这个 `LineGeometry`：

```
<Path Fill="Yellow" Stroke="Blue">
  <Path.Data>
    <LineGeometry StartPoint="0,0" EndPoint="10,100"></LineGeometry>
  </Path.Data>
</Path>
```

并且你可以将像这样的 `Ellipse`：

```
<Ellipse Fill="Yellow" Stroke="Blue"
Width="100" Height="50"></Ellipse>
```

转换为这个 `EllipseGeometry`：

```
<Path Fill="Yellow" Stroke="Blue">
  <Path.Data>
    <EllipseGeometry RadiusX="50" RadiusY="25" Center="50,25"></EllipseGeometry>
  </Path.Data>
</Path>
```

注意，两个半径值只是宽度和高度值的一半。你还可以使用 `Center` 属性来偏移椭圆的位置。在此示例中，中心点被放置在椭圆边界框的正中间，因此它的绘制方式与 `Ellipse` 形状完全相同。

总的来说，这些简单的几何图形的工作方式与相应的形状完全相同。你获得了偏移矩形和椭圆的额外能力，但如果你将形状放置在 `Canvas` 上，这并非必需，因为 `Canvas` 已经允许你将形状定位在特定位置。事实上，如果这就是几何图形所能做的全部，你可能不会费心去使用 `Path` 元素。当你决定在同一个路径中组合多个几何图形时，差异就显现出来了，如下一节所述。

**使用 GeometryGroup 组合形状**

组合几何图形最简单的方法是使用 `GeometryGroup` 类，并将其他从 `Geometry` 派生的对象嵌套在其中。以下是一个示例，它将一个椭圆放置在一个正方形旁边：

```
<Path Fill="Yellow" Stroke="Blue" Canvas.Top="10" Canvas.Left="10" >
  <Path.Data>
    <GeometryGroup>
      <RectangleGeometry Rect="0,0 100,100" />
      <EllipseGeometry Center="150,50" RadiusX="35" RadiusY="25"/>
    </GeometryGroup>
  </Path.Data>
</Path>
```



# 在单个 `Path` 元素中组合几何图形的影响

此标记的效果与提供两个 `Path` 元素（一个包含 `RectangleGeometry`，另一个包含 `EllipseGeometry`）的效果相同（这也等同于使用 `Rectangle` 和 `Ellipse` 形状）。然而，这种方法有一个优点：你将两个元素替换为一个，这意味着你减少了用户界面的开销。

在单个 `Path` 元素中组合几何图形也有一个缺点——即你将无法分别对不同形状进行事件处理。相反，`Path` 元素将触发所有鼠标事件。不过，你仍然可以独立操作嵌套的 `RectangleGeometry` 和 `EllipseGeometry` 对象来改变整体路径。例如，每个几何图形都提供了一个 `Transform` 属性，你可以设置该属性来拉伸、倾斜或旋转路径的该部分。

当你的形状相交时，`GeometryGroup` 会变得更有趣。`GeometryGroup` 并非简单地将你的绘图视为实心形状的组合，而是使用其 `FillRule` 属性（如前所述，可以是 `EvenOdd` 或 `Nonzero`）来决定填充哪些形状。考虑一下，如果你像这样修改前面显示的标记，将椭圆放在正方形上方，会发生什么：

```xml
<Path Fill="Yellow" Stroke="Blue" Canvas.Top="10" Canvas.Left="10" >
  <Path.Data>
    <GeometryGroup>
      <RectangleGeometry Rect="0,0 100,100"/>
      <EllipseGeometry Center="50,50" RadiusX="35" RadiusY="25"/>
    </GeometryGroup>
  </Path.Data>
</Path>
```

现在，此标记创建了一个带有椭圆孔的正方形（通过该孔，你可以看到下方叠加的任何内容）。如果将 `FillRule` 更改为 `Nonzero`，你将得到一个位于实心矩形之上的实心椭圆，两者都具有相同的黄色填充。

## 使用 `PathGeometry` 绘制曲线和直线

`PathGeometry` 是几何图形中的超级力量。它可以绘制其他几何图形能绘制的任何内容，甚至更多。唯一的缺点是语法较长（且稍微复杂一些）。

每个 `PathGeometry` 对象都由一个或多个 `PathFigure` 对象（存储在 `PathGeometry.Figures` 集合中）构建而成。每个 `PathFigure` 是一组连续的、相连的直线和曲线，可以是闭合的或开放的。如果图形中最后一条线的终点连接到第一条线的起点，则该图形是闭合的。

`PathFigure` 类有四个关键属性，如表 7 所述。

**表 7.** *PathFigure 属性*

| 名称          | 描述                                                                                   |
|---------------|---------------------------------------------------------------------------------------|
| `StartPoint`  | 这是一个 `Point`，指示图形线条的起点。                                                |
| `Segments`    | 这是一个 `PathSegment` 对象的集合，用于绘制图形。                                     |
| `IsClosed`    | 如果为 `true`，Silverlight 会添加一条直线来连接起点和终点（如果它们不相同）。          |
| `IsFilled`    | 如果为 `true`，则使用 `Path.Fill` 画笔填充图形内部的区域。                            |

到目前为止，这一切听起来相当简单。`PathFigure` 是一个使用由多个线段组成的连续线条绘制的形状。然而，关键在于有几种类型的线段，它们都派生自 `PathSegment` 类。有些很简单，比如绘制直线的 `LineSegment`。其他的，比如 `BezierSegment`，则绘制曲线，并且相应地更复杂。总的来说，当使用 `PathGeometry` 时，你的标记将采用以下形式：

```xml
<Path Stroke="Blue">
  <Path.Data>
    <PathGeometry>
      <PathFigure>
        <segment/>
        <segment/>
        ...
      </PathFigure>
    </PathGeometry>
  </Path.Data>
</Path>
```

你可以自由混合搭配不同的线段来构建你的图形。表 8 列出了你可以使用的线段类。

**表 8.** *PathSegment 类*

| 名称                           | 描述                                                                                   |
|--------------------------------|---------------------------------------------------------------------------------------|
| `LineSegment`                  | 在两点之间创建一条直线。                                                               |
| `ArcSegment`                   | 在两点之间创建一个椭圆弧。                                                             |
| `BezierSegment`                | 在两点之间创建一条贝塞尔曲线。                                                         |
| `QuadraticBezierSegment`       | 创建一种更简单的贝塞尔曲线形式，只有一个控制点而不是两个，计算速度更快。               |
| `PolyLineSegment`              | 创建一系列直线。你可以使用多个 `LineSegment` 对象获得相同效果，但单个 `PolyLineSegment` 更简洁。 |
| `PolyBezierSegment`            | 创建一系列贝塞尔曲线。                                                                 |
| `PolyQuadraticBezierSegment`   | 创建一系列更简单的二次贝塞尔曲线。                                                     |

在接下来的部分中，你将看到几个使用这些线段创建基本形状的 `Path` 对象示例。

### 直线

使用 `LineSegment` 和 `PathGeometry` 类创建简单的直线非常容易。你只需设置 `StartPoint`，并为线条的每一段添加一个 `LineSegment`。`LineSegment.Point` 属性标识每个线段的终点。

例如，以下标记从 (10, 100) 开始，绘制一条直线到 (100, 100)，然后从该点绘制一条直线到 (100, 50)。由于 `PathFigure.IsClosed` 属性设置为 `true`，因此会添加一条连接 (100, 50) 到 (0, 0) 的最终线段。最终结果是一个直角三角形：

```xml
<Path Stroke="Blue">
  <Path.Data>
    <PathGeometry>
      <PathFigure IsClosed="True" StartPoint="10,100">
        <LineSegment Point="100,100" />
        <LineSegment Point="100,50" />
      </PathFigure>
    </PathGeometry>
  </Path.Data>
</Path>
```

### 弧线

弧线比直线稍微有趣一些。你使用 `ArcSegment.Point` 属性来标识线的终点，就像使用 `LineSegment` 一样。然而，`PathFigure` 会从起点（或前一个线段的终点）绘制一条曲线到弧线的终点。这条弯曲的连接线实际上是椭圆边缘的一部分。

![图 13](img/index-49_1.png)

显然，仅凭终点不足以绘制弧线，因为连接两点可以有多种曲线（有些平缓，有些更剧烈）。你还需要指示用于绘制弧线的虚拟椭圆的大小。你可以使用 `ArcSegment.Size` 属性来做到这一点，该属性提供椭圆的 X 半径和 Y 半径。虚拟椭圆越大，其边缘的曲率就越平缓。

> **注意：** 对于任意两点，椭圆都有一个实际的最大和最小尺寸。最大值出现在你创建一个非常大的椭圆，以至于你正在绘制的线段看起来是直线时。超过此点再增加尺寸没有效果。最小值出现在椭圆足够小，以至于一个完整的半圆连接这两点时。超过此点再缩小尺寸也没有效果。

以下是一个示例，创建了图 14 中所示的平缓弧线：

```xml
<Path Stroke="Blue" StrokeThickness="3">
  <Path.Data>
    <PathGeometry>
      <PathFigure IsClosed="False" StartPoint="10,100" >
        <ArcSegment Point="250,150" Size="200,300" />
      </PathFigure>
    </PathGeometry>
  </Path.Data>
</Path>
```

**图 14.** *一个简单的弧线*

到目前为止，弧线听起来相当简单。然而，事实证明，即使有了起点、终点和椭圆的大小，你仍然没有绘制弧线所需的所有信息，无法避免歧义。在前面的示例中，你依赖于两个可能不符合你喜好的默认值。

要理解这个问题，你需要考虑弧线连接相同两点的其他方式。如果你在椭圆上想象两个点，很明显你可以通过两种方式连接它们——沿着短边绕行，或者沿着长边绕行。图 15 说明了这一点。

**图 15.** *沿椭圆追踪曲线的两种方式*

你使用 `ArcSegment.IsLargeArc` 属性设置方向，该属性可以为 `true` 或 `false`。默认值为 `false`，这意味着你得到的是两个弧线中较短的那个。

即使你设置了方向，仍然存在一个歧义点——椭圆的位置。



例如，假设你绘制一条弧线，用最短的路径连接左侧的一个点和右侧的一个点。连接这两个点的曲线可以向下拉伸再向上，也可以翻转，使其先向上再向下。得到的弧线取决于你在弧线中定义这两个点的顺序以及`ArcSegment.SweepDirection`属性，该属性可以是`Counter-clockwise`（默认值）或`Clockwise`。图 16 展示了这种差异。

**图 16.** *翻转曲线的两种方式*

![Image 14](img/index-51_1.png)

**46**

■ SILVERLIGHT 与 ASP.NET 揭秘

### 贝塞尔曲线

贝塞尔曲线通过一个复杂的数学公式连接两条线段，该公式包含两个决定曲线形状的*控制点*。贝塞尔曲线几乎是所有矢量绘图应用程序中的基本元素，因为它们非常灵活。仅凭一个起点、一个终点和两个控制点，就能创建出种类繁多且令人惊叹的平滑曲线（包括环状曲线）。图 17 展示了一条经典的贝塞尔曲线。两个小圆圈表示控制点，虚线将每个控制点连接到其影响最大的线段端点。

**图 17.** *一条贝塞尔曲线*

即使不理解其数学原理，也很容易掌握贝塞尔曲线的“感觉”。本质上，两个控制点完成了所有神奇的工作。它们通过两种方式影响曲线：

- 在起点处，贝塞尔曲线与连接起点和第一个控制点的线段平行。在终点处，曲线与连接终点和第二个控制点的线段平行。（在中间部分，曲线弯曲。）
- 弯曲程度由到两个控制点的距离决定。如果一个控制点更远，它会产生更强的“拉力”。

要在标记中定义贝塞尔曲线，你需要提供三个点。前两个点（`BezierSegment.Point1` 和 `BezierSegment.Point2`）是控制点。第三个点（`BezierSegment.Point3`）是曲线的终点。与往常一样，起点是路径的起点或上一个线段结束的位置。

图 17 所示的示例包含三个独立的组件，每个组件使用不同的描边，因此需要单独的`Path`元素。第一个路径创建曲线，第二个路径添加虚线，第三个路径绘制表示控制点的圆圈。以下是完整的标记：

```xml
<Canvas ...>
  <Path Stroke="Blue" StrokeThickness="5" Canvas.Top="20">
    <Path.Data>
      <PathGeometry>
        <PathFigure StartPoint="10,10">
          <BezierSegment Point1="130,30" Point2="40,140"
                         Point3="150,150"></BezierSegment>
        </PathFigure>
      </PathGeometry>
    </Path.Data>
  </Path>

  <Path Stroke="Green" StrokeThickness="2" StrokeDashArray="5 2" Canvas.Top="20">
    <Path.Data>
      <GeometryGroup>
        <LineGeometry StartPoint="10,10" EndPoint="130,30"></LineGeometry>
        <LineGeometry StartPoint="40,140" EndPoint="150,150"></LineGeometry>
      </GeometryGroup>
    </Path.Data>
  </Path>

  <Path Fill="Red" Stroke="Red" StrokeThickness="8" Canvas.Top="20">
    <Path.Data>
      <GeometryGroup>
        <EllipseGeometry Center="130,30"></EllipseGeometry>
        <EllipseGeometry Center="40,140"></EllipseGeometry>
      </GeometryGroup>
    </Path.Data>
  </Path>
</Canvas>
```

尝试手动编写贝塞尔路径的代码，往往需要经历无数令人沮丧的试错过程。更明智的做法是在专门的绘图程序（支持导出为 XAML 格式）或 Microsoft Expression Blend 中绘制曲线（以及许多其他图形元素）。

### 画刷

许多 Silverlight 元素都支持背景和前景的概念。通常，背景是元素的表面（如`Canvas`），而前景是文本（如`TextBlock`）。在 Silverlight 中，你可以使用`Background`和`Foreground`属性设置这两个区域（但不包括内容）的颜色。形状类稍微改变了这个模型——它们没有`Background`或`Foreground`属性，而是公开了`Fill`和`Stroke`属性，用于绘制形状的内部区域及其边框。

人们很自然地会认为`Background`、`Foreground`、`Fill`和`Stroke`属性会使用某种颜色对象。然而，这些属性实际上使用了更通用的东西：`Brush`对象。这让你可以灵活地使用纯色（通过`SolidColorBrush`）或更奇特的内容（如图像或渐变）来填充背景和前景内容。

表 9 列出了 Silverlight 当前支持的画刷。

**表 9.** *画刷类*

| 名称 | 描述 |
| :--- | :--- |
| `SolidColorBrush` | 使用单一颜色绘制区域。 |
| `LinearGradientBrush` | 使用渐变填充绘制区域，这是一种逐渐着色填充，从一种颜色过渡到另一种颜色（并且，可选地，再过渡到另一种颜色，以此类推）。 |
| `RadialGradientBrush` | 使用径向渐变填充绘制区域，类似于线性渐变，但它从中心点开始以圆形图案向外辐射。 |
| *续* | |

**48**

■ SILVERLIGHT 与 ASP.NET 揭秘

**表 9.** *续*

| 名称 | 描述 |
| :--- | :--- |
| `ImageBrush` | 使用可以拉伸、缩放或平铺的图像绘制区域。 |
| `VideoBrush` | 使用视频帧绘制区域。随着视频播放，画刷会发生变化，并且绘制的区域会自动更新。`VideoBrush`与 Silverlight 的媒体播放功能配合使用。 |

### 渐变画刷

你已经见过`RadialGradientBrush`的示例，它被用来为`Canvas`创建背景。`RadialGradientBrush`和`LinearGradientBrush`的工作方式类似。它们包含一个`GradientStop`对象的集合，这些对象设置渐变中的颜色。

通常，渐变有两种颜色（允许使用`LinearGradientBrush`从一侧渐变到另一侧，或使用`RadialGradientBrush`从中心点向外辐射到外半径）。然而，这不是必须的。实际上，你可以使用任意多种颜色。关键在于设置每个`GradientStop`的`Offset`属性，将其放置在渐变中的特定位置。`Offset`值的范围可以从 0（填充起始处）到 1（填充结束处）。

例如，以下渐变从左上角的黄色开始，依次过渡到红色、蓝色，最后在右下角变为绿色。

```xml
<Rectangle Width="150" Height="100">
  <Rectangle.Fill>
    <LinearGradientBrush>
      <GradientStop Color="Yellow" Offset="0.0" />
      <GradientStop Color="Red" Offset="0.25" />
      <GradientStop Color="Blue" Offset="0.75" />
      <GradientStop Color="Green" Offset="1.0" />
    </LinearGradientBrush>
  </Rectangle.Fill>
</Rectangle>
```

通过更改`Offset`值，你可以修改此渐变，使其更快或更慢地过渡到特定颜色。例如，如果你希望颜色在开始时混合得更慢，在结束时更快，你可以将偏移量设置为 0、0.1、0.3 和 1。



# LinearGradientBrush 的起点与终点

默认情况下，`LinearGradientBrush` 会从填充区域的左上角到右下角沿对角线绘制渐变。然而，您可能希望创建从上到下、从左到右或使用不同对角角度的渐变。您可以通过 `LinearGradientBrush` 的 `StartPoint` 和 `EndPoint` 属性来控制这些细节。这些属性允许您选择第一个颜色开始变化的点，以及颜色变化结束并变为最终颜色的点（中间区域会逐渐混合）。但有一个特殊之处：您为起点和终点使用的坐标并非真实坐标。相反，无论要填充的区域实际有多宽多高，`LinearGradientBrush` 都会将点 `(0, 0)` 分配给左上角，将点 `(1, 1)` 分配给右下角。

要创建从上到下的水平填充，您可以使用左上角的起点 `(0, 0)` 和代表左下角的终点 `(0, 1)`。要创建从左到右的垂直填充（无倾斜），您可以使用起点 `(0, 0)` 和代表右下角的终点 `(1, 0)`，如下所示：

```xml
<Rectangle Width="150" Height="100">
  <Rectangle.Fill>
    <LinearGradientBrush StartPoint="0,0" EndPoint="1,0" >
      ...
    </LinearGradientBrush>
  </Rectangle.Fill>
</Rectangle>
```

# RadialGradientBrush

`RadialGradientBrush` 的工作方式与 `LinearGradientBrush` 类似。它也接受一系列具有不同偏移量的颜色。与 `LinearGradientBrush` 一样，您可以使用任意数量的颜色。区别在于如何放置渐变。要标识渐变中第一个颜色开始的点，您可以使用 `GradientOrigin` 属性。默认情况下，该属性值为 `(0.5, 0.5)`，代表填充区域的中心。渐变从起点（由 `StartPoint` 设置）以圆形方式向外辐射。最终，渐变会到达一个内部渐变圆的边缘（由 `Center`、`RadiusX` 和 `RadiusY` 属性描述），并在该处结束。内部渐变圆边缘与填充区域最外边缘之间的区域，将使用 `RadialGradientBrush.GradientStops` 集合中定义的最后一个颜色进行纯色填充。

# 使用画笔填充文本

请记住，画笔不仅限于形状绘制。在任何通常使用 `SolidColorBrush` 的地方，您都可以替换为特殊的画笔，如 `LinearGradientBrush`、`RadialGradientBrush`、`ImageBrush` 或 `VideoBrush`。例如，图 18 展示了一个 `TextBlock` 示例，其 `Foreground` 属性设置为使用与上一节中应用于 `Rectangle` 元素相同的多色 `LinearGradientBrush`。

**图 18.** *使用 `LinearGradientBrush` 设置 `TextBlock.Foreground` 属性*

# 透明度

在迄今为止的示例中，您看到的形状都是完全不透明的。然而，Silverlight 支持真正的透明度。这意味着如果您将多个元素层叠在一起，并为它们赋予不同的透明度层，您将看到完全符合预期的效果。简单来说，此功能使您能够创建“透出”上层元素的图形背景。复杂来说，此功能允许您创建多层动画和其他效果。

有几种方法可以使元素部分透明：

- **设置 `Opacity` 属性**：`Opacity` 是一个从 0 到 1 的小数值，其中 1 表示完全不透明（默认值），0 表示完全透明。`Opacity` 属性定义在 `UIElement` 类（以及基类 `Brush`）中，因此适用于所有元素。
- **使用半透明颜色**：任何 alpha 值小于 255 的颜色都是半透明的。
- **设置 `OpacityMask` 属性**：这允许您使元素的特定区域透明或部分透明。例如，您可以使用它来使形状逐渐淡出到透明。

前两种技术相当直接。`OpacityMask` 属性稍微复杂一些，将在下一个示例中演示。

`OpacityMask` 属性接受任何画笔。画笔的 alpha 通道决定了透明度发生的位置。

> **注意** Silverlight 支持 ARGB 颜色标准，该标准使用四个值来描述每种颜色。这四个值（每个值的范围从 0 到 255）分别记录 alpha、红色、绿色和蓝色分量。*alpha* 分量是衡量颜色透明度的指标——0 表示完全透明，255 表示完全不透明。当您将颜色（或包含多种颜色的图像）与 `OpacityMask` 属性一起使用时，这是唯一重要的细节。
>
> 顺便提一下，Silverlight 还支持一个更复杂的标准，称为 scRGB，它使用浮点值表示四个颜色分量。scRGB 标准使用 alpha 通道来表示透明度，方式与 ARGB 相同。

例如，如果您使用设置为透明颜色的 `SolidColorBrush` 作为 `OpacityMask`，您的整个元素将消失。如果您使用设置为非透明颜色的 `SolidColorBrush`，您的元素将保持完全可见。颜色的其他细节（红色、绿色和蓝色分量）并不重要，在设置 `OpacityMask` 属性时会被忽略。

使用 `SolidColorBrush` 的 `OpacityMask` 意义不大，因为您可以使用 `Opacity` 属性更轻松地实现相同的效果。然而，当您使用更特殊类型的画笔（如 `LinearGradientBrush` 或 `RadialGradientBrush`）时，`OpacityMask` 会变得更加有用。使用从纯色到透明色的渐变，您可以创建在元素表面逐渐淡入的透明度效果。

例如，以下示例在同一位置创建了两个元素（它们的左上角位于 `Canvas` 的 `(0, 0)` 位置）。根据声明顺序，蓝色矩形将叠加在图像之上。然而，该矩形使用 `OpacityMask` 属性从左到右逐渐淡入透明度。

```xml
<Canvas ... >
  <Image Source="grandpiano.jpg"></Image>
  <Rectangle Fill="Blue" Width="300" Height="200">
    <Rectangle.OpacityMask>
      <LinearGradientBrush StartPoint="0,0" EndPoint="1,0">
        <GradientStop Offset="0" Color="Black"></GradientStop>
        <GradientStop Offset="1" Color="Transparent"></GradientStop>
      </LinearGradientBrush>
    </Rectangle.OpacityMask>
  </Rectangle>
</Canvas>
```

图 19 显示了结果。

**图 19.** *一个从纯色渐变到透明的矩形*

# Silverlight 控件

Silverlight 图形不仅用于静态艺术。您还可以使用它们来创建控件。例如，如果您使用 `Canvas` 在背景中包裹一个 `Rectangle`，并在其上放置一个 `TextBlock`，您可以创建一个出奇美观的按钮。添加一点事件处理逻辑，您将拥有一个动态按钮，当鼠标悬停在其上时会改变其阴影。

事实上，Silverlight 1.1 SDK 包含使用此方法创建五个常见控件的示例：`Button`、`ScrollBar`、`ScrollViewer`（一个可滚动区域，您可以在其中放置内容）、`Slider` 和 `ListBox`，所有这些控件都带有精心着色的蓝色渐变填充。最终，这些控件将被集成到核心 Silverlight 程序集中，但它们可能会在此过程中发生巨大变化。目前，您可以将它们包含在自己的测试项目中。只需从 `http://silverlight.net/GetStarted` 下载 Silverlight 1.1 SDK。



# Silverlight 中的第三方控件与动画

您可能也会对第三方控件感兴趣。一个令人印象深刻的例子是 `GOA WinForms`，它提供了复制 Windows Forms 开发中基本控件的 Silverlight 元素。（还有一个版本的 `GOA WinForms` 为 Flash 应用程序提供了相同的控件集。）您可以在 `http://community.netikatech.com/demos` 找到更多信息。许多第三方组件开发商正在创建自己的 Silverlight 控件套件（一个例子是 `ComponentOne` 的 `Sapphire`，位于 `http://labs.componentone.com/Sapphire`），并且许多开发者正在发布他们自己的开源实验（请参见 `http://tinyurl.com/39oaul` 了解一个雄心勃勃的例子，其中包含一个模拟 WPF 的布局框架）。

## 动画

与 2D 绘图一样，动画是 Silverlight 1.1 的另一项关键能力。动画允许您创建真正动态的用户界面。它通常用于应用效果——例如，鼠标悬停时放大的图标、旋转的徽标、滚动进入视野的文本等等。

动画是 Silverlight 模型的核心部分。这意味着您不需要使用计时器和事件处理代码来让它们动起来。相反，您可以声明式地创建它们，使用少数几个类进行配置，并且无需编写一行 C# 代码即可让它们运行。

### 动画基础

Silverlight 动画是 WPF 动画系统的精简版本。为了理解 Silverlight 动画，您需要了解以下关键规则：

- Silverlight 执行基于时间的动画。因此，您需要设置动画的初始状态、最终状态和持续时间。Silverlight 会计算帧速率。
- Silverlight 使用基于属性的动画模型。这意味着 Silverlight 动画只能做一件事：在一段时间间隔内修改属性的值。这听起来像是一个显著的局限性（并且在很多方面确实如此），但仅通过修改属性，您就能创造出数量惊人的效果。
- 要动画化一个属性，您需要一个支持其数据类型的动画类。例如，如果您想更改一个使用 `double` 数据类型的属性（这是最常见的情况之一），您必须使用 `DoubleAnimation` 类。如果您想修改用于绘制 `Canvas` 背景的颜色，您需要使用 `ColorAnimation` 类。

Silverlight 的动画类相对较少，因此您可使用的数据类型有限。目前，您可以使用动画来修改具有以下数据类型的属性：`double`、`Color` 和 `Point`。

一般来说，基于属性的动画是为原本普通的应用程序（例如发光的按钮、鼠标悬停时放大的图片等）添加动态效果的好方法。但是，如果您需要将动画作为应用程序核心功能的一部分，并希望它们在应用程序的整个生命周期中持续运行，您可能需要更灵活、更强大的东西。例如，如果您正在创建一个基本的街机游戏或使用复杂的物理计算来模拟碰撞，您需要对动画有更强的控制。不幸的是，Silverlight 没有基于帧的动画选项，因此您将被迫以老式方式创建此类应用程序——通过无限循环，小心地修改视觉效果并在每次迭代后检查用户输入。您可以在 `http://bubblemark.com` 的球碰撞模拟器中看到这种技术的一个例子。

### 定义动画

创建动画是一个多步骤的过程。您需要创建三个独立的要素：一个执行动画的动画对象，一个管理动画的情节提要，以及一个启动情节提要的事件触发器。在以下部分中，您将逐步处理这些步骤。

#### 动画类

Silverlight 中实际上有两种类型的动画类。每种类型的动画使用不同的策略来改变属性值。

- **线性插值**：使用线性插值时，属性值在动画持续时间内平滑且连续地变化。例子包括 `DoubleAnimation`、`PointAnimation` 和 `ColorAnimation`。
- **关键帧动画**：使用关键帧动画时，值可以从一个值突然跳到另一个值，或者它们可以结合跳跃和线性插值阶段。例子包括 `ColorAnimationUsingKeyFrames`、`DoubleAnimationUsingKeyFrames` 和 `PointAnimationUsingKeyFrames`。

在这里，您将只关注最常用的动画类：`DoubleAnimation` 类。它使用线性插值将 `double` 值从起始值更改为结束值。

动画是使用 XAML 标记定义的。尽管动画类不是元素，但它们仍然可以使用相同的 XAML 语法创建。例如，以下是创建 `DoubleAnimation` 所需的标记：

```xml
<DoubleAnimation From="160" To="300" Duration="0:0:5"></DoubleAnimation>
```

此动画持续 5 秒（由 `Duration` 属性指示，该属性采用 `Hours:Minutes:Seconds.FractionalSeconds` 格式的时间值）。在动画运行时，它会将目标值从 160 更改为 300。由于 `DoubleAnimation` 使用线性插值，此更改会平滑且连续地进行。

此标记中缺少一个重要细节。动画指示了属性将如何更改，但没有指示要使用*哪个*属性。此细节由另一个要素提供，该要素由 `Storyboard` 类表示。

#### 情节提要类

情节提要管理动画的时间线。您可以使用情节提要对多个动画进行分组，并且它还具有控制动画播放的能力——暂停、停止和更改其位置。然而，`Storyboard` 类提供的最基本功能是能够使用 `TargetProperty` 和 `TargetName` 属性指向特定的属性和特定的元素。换句话说，情节提要弥合了动画与您想要动画化的属性之间的差距。

以下是如何定义一个情节提要，该情节提要将对名为 `rect` 的元素的 `Width` 属性应用 `DoubleAnimation`：

```xml
<Storyboard x:Name="storyboard"
  Storyboard.TargetName="rect" Storyboard.TargetProperty="Width">
  <DoubleAnimation From="160" To="300" Duration="0:0:5"></DoubleAnimation>
</Storyboard>
```

`TargetName` 和 `TargetProperty` 都是附加属性。这意味着您可以直接将它们应用于动画，如下所示：

```xml
<Storyboard x:Name="storyboard">
  <DoubleAnimation
    Storyboard.TargetName="rect" Storyboard.TargetProperty="Width"
    From="160" To="300" Duration="0:0:5"></DoubleAnimation>
</Storyboard>
```

这种语法更常见，因为它允许您将多个动画放在同一个情节提要中，但允许每个动画作用于不同的元素和属性。

如果您为情节提要命名（如前面的示例所示），您可以在代码中与之交互。`Storyboard` 类包含四个方法，允许您手动控制动画：`Begin()`、`Stop()`、`Pause()` 和 `Resume()`。但是，如果您只想在响应某个事件时启动动画，有一个更简单的解决方案。您可以将此事件直接连接到 `BeginStoryboard` 操作，如下一节所述。

#### 事件触发器

定义情节提要和动画是创建动画的第一步。要实际启动此情节提要，您需要一个事件触发器。事件触发器通过执行情节提要操作来响应事件。Silverlight 当前唯一支持的情节提要操作是 `BeginStoryboard`，它启动一个情节提要（从而启动其中包含的所有动画）。


以下是根据您的要求排版后的 Markdown 文档：


以下示例使用 `Canvas` 的 `Triggers` 集合将动画附加到 `Loaded` 事件。当 Silverlight 内容首次在浏览器中渲染，且 `Canvas` 元素加载完成后，矩形开始增长。五秒后，其宽度从 160 像素拉伸至 300。

```
<Canvas ... >
  <Canvas.Triggers>
    <EventTrigger RoutedEvent="Canvas.Loaded">
      <EventTrigger.Actions>
        <BeginStoryboard>
          <Storyboard>
            <DoubleAnimation Storyboard.TargetName="rect"
                             Storyboard.TargetProperty="Width"
                             From="160" To="300" Duration="0:0:5"></DoubleAnimation>
          </Storyboard>
        </BeginStoryboard>
      </EventTrigger.Actions>
    </EventTrigger>
  </Canvas.Triggers>
  <Rectangle Name="rect" Height="40" Width="160" Fill="Blue"
             Canvas.Left="10" Canvas.Top="10"></Rectangle>
</Canvas>
```

`Storyboard.TargetProperty` 属性标识了您要更改的属性（本例中为 `Width`）。如果您未提供类名，情节提要会使用父元素。如果您要设置附加属性（例如 `Canvas.Left` 或 `Canvas.Top`），则需要将整个属性用括号括起来，如下所示：

```
<DoubleAnimation Storyboard.TargetProperty="(Canvas.Left)" ... />
```

如果您想在同一个情节提要中使用多个动画，只需在 `<Storyboard>` 元素内添加多个 `<Animation>` 元素即可。例如，您可以使用此技术让矩形同时增加宽度和高度。

## 使用代码启动动画

`EventTrigger` 方法是启动动画的一种简便方式。然而，在当前版本中，并非所有 Silverlight 事件都能用作事件触发器。`Loaded` 事件是支持的，但鼠标相关事件（如 `MouseEnter`、`MouseLeave` 和 `MouseMove`）则不支持。

如果您想响应这些事件来启动动画，则需要以编程方式与情节提要交互。幸运的是，这很容易实现。第一步是将情节提要移出 `Triggers` 集合，并将其放入同一元素的另一个集合：`Resources` 集合。

所有 Silverlight 元素都提供一个 `Resources` 属性，该属性包含一个集合，您可以在其中存储各种对象。`Resources` 集合的主要用途是允许您在 XAML 中定义非元素对象，这些对象无法放入内容区域的视觉布局中。例如，您可能希望将 `Brush` 对象声明为资源，以便多个元素使用。资源可以在代码中检索，或在标记的其他位置使用。

以下示例将矩形增长动画定义为资源：

```
<Canvas x:Name="canvas" MouseLeftButtonDown="canvas_Click" ... >
  <Canvas.Resources>
    <Storyboard x:Name="growStoryboard">
      <DoubleAnimation Storyboard.TargetName="rect"
                       Storyboard.TargetProperty="Width"
                       Storyboard.TargetName="canvas"
                       From="160" To="300" Duration="0:0:5"></DoubleAnimation>
    </Storyboard>
  </Canvas.Resources>
  <Rectangle Name="rect" Height="40" Width="160" Fill="Blue"
             Canvas.Left="10" Canvas.Top="10"></Rectangle>
</Canvas>
```

请注意，现在它已被赋予名称，因此您可以在代码中对其进行操作。您还会注意到，使用此方法时，需要显式指定 `Storyboard.TargetName` 属性，以将其连接到正确的元素。

现在，您只需在 Silverlight 代码隐藏文件的事件处理程序中调用 `Storyboard` 对象的方法即可。您可以使用的方法包括 `Begin()`、`Stop()`、`Pause()`、`Resume()` 和 `Seek()`，这些方法都相当直观。

```
private void canvas_Click(object o, EventArgs e)
{
    growStoryboard.Begin();
}
```

## 配置动画属性

要充分利用动画，您需要更深入地了解基础 `Animation` 类，该类定义了所有动画类提供的属性。表 10 对此进行了全面描述。

**表 10.** *动画类的属性*

| **名称** | **描述** |
|----------|----------|
| `From`   |          |


# 设置动画的起始值

在许多情况下，你不需要设置 `From`。此时，Silverlight 会使用元素的当前值。例如，如果在矩形增长示例中你没有设置初始宽度，它会从当前宽度开始。当你正在动画化一个可能被其他代码或其他动画改变的值时，这一点尤其有用。

在这种情况下，你希望动画从当前值开始，而不是突然跳到一个预设的 `From` 值。

# To

设置动画的结束值。在某些情况下，你不需要设置 `From` 或 `To`。此时，属性会恢复到 XAML 标记中设置的任何初始值。例如，你可以使用此技术将前一个示例中的矩形在点击时缩小回其原始大小。

# By

你可以使用 `By` 代替 `To` 来创建累积动画。`By` 设置一个将被添加到初始值的数字。例如，如果你将矩形增长示例中的 `To` 值替换为 `By` 值 10，那么矩形将在动画过程中比其当前宽度增长 10 像素。如果你每次点击矩形时都运行此动画，它将继续增长，不断变大。

# Duration

动画从开始到结束运行的时间长度，作为一个 `Duration` 对象。

# AutoReverse

如果为 `true`，动画在完成后将反向播放，恢复到原始值。这也会使动画所需的时间加倍。

# RepeatBehavior

允许你以特定的秒数重复动画。或者，你可以使用 `Forever` 来无限重复动画。

*续*

![Image 17](img/index-61_1.png)

**56**

■ SILVERLIGHT 与 ASP.NET 揭秘

**表 10.** *续*

**名称** | **描述**
--- | ---
`BeginTime` | 设置在动画开始前添加的延迟（作为一个 `TimeSpan`）。此延迟会添加到总时间中，因此一个 5 秒的动画加上 5 秒的延迟总共需要 10 秒。`BeginTime` 在同步同时开始但应按顺序应用其效果的不同动画时非常有用。
`SpeedRatio` | 增加或减少动画的速度。通常，`SpeedRatio` 为 1。如果你增加它，动画会更快完成（例如，`SpeedRatio` 为 5 时完成速度快五倍）。如果你减少它，动画会变慢（例如，`SpeedRatio` 为 0.5 时所需时间加倍）。你可以更改动画的持续时间以达到等效结果。在应用 `BeginTime` 延迟时不考虑 `SpeedRatio`。
`FillBehavior` | 决定动画结束时发生什么。通常，它会使属性固定在结束值（`FillBehavior.HoldEnd`），但你也可以选择将其恢复到原始值（`FillBehavior.Stop`）。

# 交互式动画示例

在前面的示例中，你使用动画在元素首次出现时改变它。然而，在大多数应用程序中，动画将由其他事件触发，例如鼠标移动或鼠标点击。

以下示例演示了一个稍微更真实的动画使用场景，如图 20 所示。它从一个填充有不规则形状矩形的内容区域开始。当你点击一个矩形时，它开始向 `Canvas` 底部下落，同时开始改变颜色。

当你点击另一个矩形时，第一个动画停止，该矩形开始下落。

**图 20.** *下落的矩形*

■ SILVERLIGHT 与 ASP.NET 揭秘

**57**

这个动画示例很简单，但它演示了 Silverlight 动画中的几个微妙概念。

此示例的标记定义了一个情节提要。这个情节提要没有放在 `Triggers` 集合中，因为它最初没有连接到任何特定的矩形。相反，它被放置在 `Canvas.Resources` 集合中，以便在需要时可以通过代码检索它。

```xml
<Canvas ... >
  <Canvas.Resources>
    <Storyboard x:Name="fallingSquareStoryboard">
      <DoubleAnimation
        Storyboard.TargetProperty="(Canvas.Top)"
        To="400" Duration="0:0:2" />
      <ColorAnimation Storyboard.TargetProperty="Rectangle.Fill.Color"
        To="Blue" Duration="0:0:2" />
    </Storyboard>
  </Canvas.Resources>
</Canvas>
```

这个情节提要包含两个动画：一个移动矩形的 `DoubleAnimation`，以及一个改变其颜色的 `ColorAnimation`。`ColorAnimation` 使用线性插值，这意味着它将逐步将颜色从其初始值（在此示例中为红色）混合到其最终值（蓝色）。

你还会注意到 `Canvas` 不包含任何其他元素。这是因为此示例使用了一种更灵活的方法——它动态生成矩形。当 `Canvas` 加载时，它会在随机位置创建 12 个随机大小的矩形。它将每个矩形的 `MouseLeftButtonDown` 事件连接到同一个事件处理程序。

```csharp
public void Page_Loaded(object o, EventArgs e)
{
  // 初始化变量所必需
  InitializeComponent();

  // 生成一些矩形。
  Random rand = new Random();
  for (int i = 0; i < 12; i++)
  {
    Rectangle rect = new Rectangle();
    rect.Fill = new SolidColorBrush(Colors.Red);

    // 随机设置大小和位置。
    rect.Width = rand.Next(10, 40);
    rect.Height = rand.Next(10, 40);
    rect.SetValue<double>(Canvas.TopProperty,
      rand.Next((int)this.Height / 2));
    rect.SetValue<double>(Canvas.LeftProperty,
      rand.Next((int)this.Width));

    // 处理点击事件。
    rect.MouseLeftButtonDown += rect_Click;

    // 给它一个唯一的名称，这是动画所必需的。
    rect.SetValue<string>(Rectangle.NameProperty, "rect" + i.ToString());

    **58**

    ■ SILVERLIGHT 与 ASP.NET 揭秘

    // 将其添加到 Canvas。
    this.Children.Add(rect);
  }
}
```

当点击一个矩形时，需要执行两个步骤。需要停止当前矩形的动画（通过调用 `Storyboard.Stop()` 方法），并将现有的情节提要附加到新的矩形上。

然而，这里有一个技巧。动画实际上并不改变属性的底层值，它们只是临时覆盖它。当动画结束时，该属性会无限期地保持在其最终值（除非你将动画类的 `FillBehavior` 属性设置为 `FillBehavior.Stop`）。但在此示例中，动画需要被反复停止。如果你不采取任何额外步骤，每次你停止一个下落矩形的动画时，它的位置将被重置为其原始值，这意味着它会“跳”回到 `Canvas` 的顶部。

解决方案是检索矩形的 `Canvas.Top` 属性的当前值，然后停止动画，再设置动画后的值。这最后一步将矩形移动到其最近的动画位置。结果是，每次你点击一个新矩形时，之前正在下落的矩形会停在原地，但保持在相同的位置。

以下是实现此设计的代码：

```csharp
// 跟踪正在被动画化的矩形。
private Rectangle currentlyFallingRectangle;

private void rect_Click(object o, EventArgs e)
{
  // 检索情节提要。
  Storyboard sb = (Storyboard)this.FindName("fallingSquareStoryboard");
  if (currentlyFallingRectangle != null)
  {
    // 停止当前动画并将矩形移动到其当前位置。
    double top =
      (double)currentlyFallingRectangle.GetValue(Canvas.TopProperty);
    sb.Stop();
    currentlyFallingRectangle.SetValue<double>(Canvas.TopProperty, top);
  }

  // 获取被点击的矩形。
  currentlyFallingRectangle = (Rectangle)o;

  // 为新矩形启动动画。
  sb.SetValue<string>(Storyboard.TargetNameProperty, currentlyFallingRectangle.Name);
  sb.Begin();
}
```

尽管在动画停止后手动设置了 `Canvas.Top` 属性，但颜色没有设置。因此，一旦另一个矩形开始下落，该矩形就会恢复为其初始的蓝色。



# Silverlight 与 ASP.NET 实战揭秘

这个示例中还有一个有趣的特性。动画始终使用相同的持续时间（2 秒）。然而，你点击的方块可能靠近底部，也可能远离底部。因此，靠近底部的方块下落速度会更慢，而远离底部的方块下落速度会更快。

在这个示例中，每次只有一个情节提要（Storyboard）在工作。你可能会问，能否创建一个类似的示例，让每个被点击的矩形都持续下落？这是可行的，但需要采用不同的设计。

在 Silverlight 1.1 的当前版本中，`Storyboard` 对象无法通过编程方式完全配置。因此，你需要在 XAML 中定义所需的情节提要和动画。如果你要动态创建元素，并且不知道会使用多少个情节提要，这显然是一个挑战。解决方案是创建一个具有自身动画行为的自定义控件。要在之前的示例中实现这种设计，你需要创建一个拥有自己 XAML 模板的自定义矩形。这个 XAML 将指定该矩形应使用的动画。

因此，每次创建这个自定义控件的实例时，它都会预先配置好动画支持。遗憾的是，这种更模块化的设计需要更多的代码，并且超出了本文的讨论范围。不过，如果你有兴趣了解更多，可以查看 `http://tinyurl.com/398qf4` 上的 Silverlight 气球示例。它通过一系列不断上升的气球（每个气球都是自定义 `Balloon` 控件的一个实例）清晰地展示了这一原理。

## 变换

正如你已经了解到的，Silverlight 动画通过修改属性的值来工作。元素有几个属性可以有效地进行更改。例如，你可以使用 `Canvas.Left` 和 `Canvas.Top` 来移动元素。或者，你可以更改 `Opacity` 设置，使元素淡入或淡出视图。然而，如何执行更令人兴奋的更改（如旋转）并不明显。

秘诀在于*变换*。变换是一种对象，它通过改变元素所使用的坐标系来改变形状或其他元素的绘制方式。你可以使用变换来拉伸、旋转、倾斜以及以其他方式操作 Silverlight 用户界面中的形状、图像和文本。变换对于获得你想要的正确形状非常有用，但在制作动画时它们会变得更加有趣。通过动画化变换中的某个属性，你可以旋转形状、将其从一个位置移动到另一个位置，或动态地扭曲它。

表 11 列出了 Silverlight 中支持的变换。

**表 11.** *变换类*

| 名称 | 描述 | 属性 |
|------|------|------|
| `TranslateTransform` | 将坐标系平移一定量。如果你想在不同位置绘制相同的形状，此变换非常有用。 | `X`, `Y` |
| `RotateTransform` | 旋转坐标系。你正常绘制的形状会围绕你选择的中心点旋转。 | `Angle`, `CenterX`, `CenterY` |
| `ScaleTransform` | 放大或缩小坐标系，从而使绘制的形状变小或变大。你可以在 X 和 Y 维度上应用不同程度的缩放，从而拉伸或压缩你的形状。 | `ScaleX`, `ScaleY`, `CenterX`, `CenterY` |
| `SkewTransform` | 通过将坐标系倾斜一定角度来扭曲它。例如，如果你绘制一个正方形，它会变成一个平行四边形。 | `AngleX`, `AngleY`, `CenterX`, `CenterY` |
| `MatrixTransform` | 使用你提供的矩阵通过矩阵乘法修改坐标系。这是最复杂的选项——需要一些数学技巧。 | `Matrix` |
| `TransformGroup` | 组合多个变换，以便它们可以同时应用。应用变换的顺序很重要——它会影响最终结果。 | 不适用 |

例如，使用 `RotateTransform` 旋转一个形状...



# Silverlight 中的变换

## 旋转与平移

先旋转形状（使用 `RotateTransform`）再移动它（使用 `TranslateTransform`），与先移动它*然后*再旋转，会使形状朝不同的方向移动。

从技术上讲，所有变换都使用矩阵运算来改变形状的坐标。然而，使用预构建的变换（如 `TranslateTransform`、`RotateTransform`、`ScaleTransform` 和 `SkewTransform`）远比使用 `MatrixTransform` 并尝试为所需操作计算出正确的矩阵要简单得多。当你使用 `TransformGroup` 执行一系列变换时，Silverlight 会将你的变换融合成一个单一的 `MatrixTransform`，从而确保最佳性能。

## 使用变换

要变换一个元素，你需要使用所需的变换对象设置其 `RenderTransform` 属性。根据你使用的变换对象，你需要填写不同的属性来配置它，具体如表 11 所示。

例如，如果你要旋转一个形状，你需要使用 `RotateTransform` 并提供以度为单位的角度。下面是一个将正方形顺时针旋转 25 度的示例：

```xml
<Rectangle Width="80" Height="10" Stroke="Blue" Fill="Yellow"
Canvas.Left="100" Canvas.Top="100">
  <Rectangle.RenderTransform>
    <RotateTransform Angle="25" />
  </Rectangle.RenderTransform>
</Rectangle>
```

当你以这种方式旋转形状时，你是围绕形状的原点（左上角）进行旋转。

如果你想围绕一个不同的点旋转形状，可以使用方便的 `RenderTransformOrigin` 属性。该属性使用一个在两个维度上均从 0 延伸到 1 的比例坐标系统来设置中心点。换句话说，点 (0, 0) 被指定为左上角，点 (1, 1) 是右下角。（如果形状区域不是正方形，坐标系统会相应地被拉伸。）

借助 `RenderTransformOrigin` 属性，你可以使用如下标记围绕任何形状的中心点进行旋转：

```xml
<Rectangle Width="80" Height="10" Stroke="Blue" Fill="Yellow"
Canvas.Left="100" Canvas.Top="100" RenderTransformOrigin="0.5,0.5">
  <Rectangle.RenderTransform>
    <RotateTransform Angle="25" />
  </Rectangle.RenderTransform>
</Rectangle>
```

这样做的原因是，无论形状大小如何，点 (0.5, 0.5) 都指定了其中心。

> **提示：** 在设置 `RenderTransformOrigin` 属性时，你可以使用大于 1 或小于 0 的值来指定出现在形状边界框之外的点。例如，你可以将此技术与 `RotateTransform` 结合使用，使形状围绕一个非常远的点（如 (5, 5)）进行大弧度旋转。

## 动画化变换

要在动画中使用变换，第一步是定义变换。（动画可以更改现有的变换，但不能创建新的变换。）例如，假设你想让一个矩形旋转。这需要用到 `RotateTransform`：

```xml
<Rectangle x:Name="rect" Width="80" Height="50" Stroke="Blue" Fill="Yellow"
Canvas.Left="100" Canvas.Top="100" RenderTransformOrigin="0.5,0.5">
  <Rectangle.RenderTransform>
    <RotateTransform></RotateTransform>
  </Rectangle.RenderTransform>
</Rectangle>
```

现在，这是一个在鼠标移过矩形时使其旋转的情节提要。它使用目标属性 `(UIElement.RenderTransform).Angle`——换句话说，它读取 `Rectangle` 的 `RenderTransform` 属性，并修改其中定义的 `RotateTransform` 对象的 `Angle` 属性。`RenderTransform` 属性可以包含各种不同的变换对象，每个对象都有不同的属性，这一事实并不会造成问题。只要你使用的变换具有角度属性，此触发器就能正常工作。

```xml
<Rectangle x:Name="rect" Width="80" Height="50" Stroke="Blue" Fill="Yellow"
Canvas.Left="100" Canvas.Top="100" RenderTransformOrigin="0.5,0.5"
MouseEnter="rect_Enter">
  <Rectangle.RenderTransform>
    <RotateTransform></RotateTransform>
  </Rectangle.RenderTransform>
  <Rectangle.Resources>
    <Storyboard x:Name="rotateStoryboard">
      <DoubleAnimation
        Storyboard.TargetName="rect"
        Storyboard.TargetProperty="(UIElement.RenderTransform).Angle"
        To="360" Duration="0:0:0.8" RepeatBehavior="Forever"></DoubleAnimation>
    </Storyboard>
  </Rectangle.Resources>
</Rectangle>
```

最后，一个事件处理程序启动该情节提要：

```csharp
private void rect_Enter(object o, EventArgs e)
{
    rotateStoryboard.Begin();
}
```

矩形每 0.8 秒旋转一圈，并持续旋转。

在矩形旋转时，它仍然是完全可用的——例如，如果你点击它，它仍然会引发 `MouseLeftButtonDown` 事件。

要停止旋转，你可以使用响应 `MouseLeave` 事件的第二个触发器。此时，你可以调用 `Storyboard.Stop()` 方法，但这会导致按钮一步跳回其原始方向。更好的方法是启动一个*第二个*动画来替换第一个动画。第二个动画的定义如下：

```xml
<Storyboard x:Name="revertStoryboard">
  <DoubleAnimation
    Storyboard.TargetName="rect"
    Storyboard.TargetProperty="(UIElement.RenderTransform).Angle"
    To="0" Duration="0:0:0.2"></DoubleAnimation>
</Storyboard>
```

这个动画在 0.2 秒内平滑地将矩形旋转回其原始方向。你可以将此情节提要放在与第一个动画相同的 `Rectangle.Resources` 集合中。你只需要为 `Rectangle.MouseLeave` 事件附加一个事件处理程序来运行该情节提要：

```csharp
private void rect_Leave(object o, EventArgs e)
{
    revertStoryboard.Begin();
}
```

> **提示：** 你可以轻松地组合使用变换。事实上，这很简单——你只需要使用 `TransformGroup` 来设置 `RenderTransform` 属性。你可以在 `TransformGroup` 内嵌套任意多个所需的变换。

## 总结

在本文中，你深入了解了 Silverlight，这是一个以另外两种技术（.NET 和 WPF）为模型的新平台。

Silverlight 正在快速发展。在几个月内，将会有更多包含更多控件和新功能的版本发布。目前，除了高度定制化和高度图形化的应用程序外，Silverlight 仍然无法为其他应用提供足够的功能。缺乏基础功能（如文本输入控件）使其对业务开发人员的吸引力较小。

虽然现在评估 Silverlight 的浏览器插件及其在其他浏览器和操作系统上的性能还为时过早，但我们有理由期待最好的结果。Silverlight 是微软最受期待的新技术之一，它激发的开发者兴趣常常超过自 .NET 1.0 以来的任何其他版本。现在学习 Silverlight 模型的开发者将在掌握更成熟的未来版本方面占据先机。

如果你决定开始一个 Silverlight 项目，最好的起点是查看 Web 上的一些现有示例。它们是学习开发者如何应对当前 Silverlight 平台限制的最佳教程，例如创建自定义控件、显示单独的“屏幕”、执行后台工作以及管理应用程序的生命周期。你可以在 `http://silverlight.net/community/gallerydetail.aspx?cat=2` 找到一组包含完整源代码的优秀示例。有关你可能想要使用的 Silverlight 1.1 控件的更多信息，请参考前面提到的“Silverlight 控件”。
