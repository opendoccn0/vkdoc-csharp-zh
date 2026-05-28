# 第 7 章

## Silverlight 2.0 解决方案

创建网站最常见的方式是向用户呈现 HTML 网页，以便在浏览器中渲染。第 5 章描述了在过去十年中，开发渲染 HTML 内容的应用程序是如何演变的；它详细介绍了如何使用 `ASP.NET` 通过 `ADO.NET` 数据服务返回的数据在服务器端渲染 HTML，以及如何使用客户端 `AJAX` 技术在浏览器内消费数据服务来操作 HTML DOM。在本章中，我们将探讨一种名为 `Silverlight` 的替代技术来创建网站，以及如何在 `Silverlight` 解决方案中消费数据服务。

为了完成本章中的示例，你需要确保计算机上安装了以下软件：

-   Visual Studio 和 .NET Framework Service Pack

-   Microsoft Silverlight Tools for Visual Studio SP1

-   Microsoft Expression Blend SP1

**注意** 你可以在 `dppl6++oehranhecdp*jap+CapOp]npà+` 找到此处列出的所有软件的下载链接。

Silverlight Tools for Visual Studio 2008 SP1 下载包包括 `Silverlight` 的 Visual Studio 工具、`Silverlight 2 SDK` 以及 `Silverlight 2` 插件的开发运行时，该插件支持在 Visual Studio 中进行调试。

## Web 应用程序谱系

HTML 与互联网本身一样古老，这一事实使其成为一种被所有浏览器理解的通用标记语言（尽管在不同浏览器中的效果有所不同）。HTML 的通用性是其优势，但作为一种标记语言，它确实存在局限性；HTML 网页通常基于流式布局，内容会自适应浏览器窗口的大小和浏览器的文本大小。除此之外，对内容布局的控制很少，排版也仅限于从左到右的流动。当用户放大时，图像内容无法平滑缩放，因为图像来自基于光栅的文件格式，如 GIF 或 JPEG 图像，这意味着它们由固定像素组成。HTML 存在图形设计上的限制，因为它期望内容仅在矩形框中渲染，并且除了静态图像之外，对动画、音频或视频等丰富的交互式内容支持有限。

**235**

**236**

第 7 章 Silverlight 2.0 解决方案

随着 Web 应用程序的发展和成熟，对更丰富用户体验的需求也在增长。在客户端操作 HTML DOM 的 `AJAX` 技术提供了比传统服务器端应用程序更丰富的体验，但内容仍然受到 HTML 本身的限制。对更丰富内容的需求推动了新技术的采用，这些技术通过更丰富的媒体来增强 HTML 内容。满足这些需求的技术包括 `Flex` 和 `Silverlight`，它们用于交付一种新型的 Web 应用程序，通常称为富互联网应用程序（RIA）。

更丰富的用户体验的代价是什么？首先，它会将你的目标受众限制在特定的浏览器和设备上；除非用户安装了 `Silverlight` 插件，否则他将无法查看 `Silverlight` 内容。然而，`Silverlight` 插件是一个轻量级的下载包，并且与 `Flash` 非常相似，它在最终用户的计算机上变得越来越普遍。`Silverlight` 插件目前仅适用于 Internet Explorer、Firefox 和 Safari 浏览器（在 Windows 和 Mac 操作系统上）。这涵盖了绝大多数计算机，但如果你需要覆盖所有浏览器、操作系统和设备（包括移动设备），你将需要坚持使用 HTML 内容，直到 `Silverlight` 在其他浏览器和操作系统上得到支持。

更丰富用户体验的第二个代价是带宽；一个只有丰富内容的网站在首次访问时无疑会导致更长的下载时间。随着宽带变得越来越普遍，这已不再是一个大问题，但即便如此，仍然需要考虑这一点。因此，在 HTML 足以满足需求的情况下，将 `Silverlight` 内容与 HTML 混合使用是有用的，因为这可以减少应用程序页面的负载。

现在，开发人员手头有如此多的 Web 应用程序开发选择，决定将哪些技术应用于你的应用程序可能会有些令人望而生畏。一种看待这个问题的方式是将其视为一个表示技术谱系，如图 7-1 所示。

大多数浏览器/设备

有限浏览器/设备

较低带宽

较高带宽

有限用户体验

最丰富用户体验

HTML

ASP.NET

ASP.NET AJAX

Silverlight

WPF

**图 7-1.** *Web 应用程序谱系*

对于大多数开发而言，该谱系两端的选择限制性太强，无法证明开发成本的合理性。因此，本书重点介绍中间三个选项。`ASP.NET` 和 `AJAX` 解决方案已在第 5 章中描述。本章的其余部分将介绍 `Silverlight` 以及如何从 `Silverlight` 应用程序消费数据服务。

## Silverlight 2.0 解决方案

`Silverlight` 是一项相对较新的技术，它通过向浏览器安装跨浏览器兼容的插件，来在 HTML 页面中运行 `Silverlight` 内容。`Silverlight` 使用其基于 XML 的标记语言 `XAML` 在插件内渲染内容。`Silverlight` 标记是 `Windows Presentation Foundation`（`WPF`）所提供功能的一个子集，后者用于在 Windows 平台上开发丰富的用户体验。与传统的 HTML 相比，`XAML` 具有诸多优势；内容使用矢量图形进行渲染，这意味着内容能够根据其渲染窗口的大小正确缩放。`XAML` 对内容布局的控制远胜于 HTML，这意味着您的应用程序能够更有效地响应不同屏幕分辨率下浏览器窗口的尺寸变化。`XAML` 还为富媒体（例如流媒体视频和动画）提供了更多支持，以提供更丰富的用户体验。

`Silverlight` 最初以 `1.0` 版本发布。`Silverlight` 使用 `XAML` 标记来呈现内容，并通过使用 `JavaScript` 编写的代码进行控制。`Silverlight` 在 `XAML` 标记的能力基础上进行了扩展，用编译后的代码取代了解释型的 `JavaScript` 代码模型，这些编译代码在浏览器内的 `Silverlight` 公共语言运行时（`CLR`）中运行，这与原生 `.NET` 应用程序在 `.NET CLR` 上运行的方式非常相似。这种编译后的代码可以使用任何原生 `.NET` 语言（如 `C#` 或 `VB.NET`）编写。与 `JavaScript` 模型相比，使用编译代码具有许多优势；编译代码的性能比 `JavaScript` 有显著提升，并且像 `C#` 这类语言的面向对象结构使得解决方案比使用 `JavaScript` 更易于维护。对于习惯于开发 `ASP.NET` 应用程序的 Web 开发人员来说，另一个好处是，由于标记语言类似于 `ASP.NET` 标记，并且代码隐藏文件使用 `C#` 或 `VB.NET` 编写，因此开发范式和设计时体验会感觉非常熟悉。

在 `Silverlight CLR` 中运行的编译代码基于 `.NET Framework` 的轻量级版本。该框架遵循与其更大父级相同的命名空间结构，但 `Silverlight` 中仅保留适用的类。例如，`WCF` 使用的 `System.ServiceModel` 命名空间在 `Silverlight` 中仍然存在，但仅用于消费服务；因此，在 `.NET` 中用于开发 `WCF` 服务的该命名空间下的类在 `Silverlight` 中不可用。同样，`WPF` 使用的 `System.Windows.Controls` 命名空间也存在，但 `Silverlight XAML` 中不支持的 `WPF XAML` 功能已被移除。

## Silverlight 控件

与 `ASP.NET` 网站非常相似，`Silverlight` 应用程序在标记中包含的内容与处理内容逻辑的代码之间有着清晰的关注点分离。一个 `Silverlight` 应用程序由用户控件构成，每个用户控件都包含 `XAML` 标记和一个代码隐藏文件（在我们的示例中使用 `C#` 编写）。

`XAML` 是 `XML` 的一种特定格式，被 `Silverlight` 和 `WPF` 应用程序用作标记语言。使用标记语言的意义在于，它为 Web 设计师和开发人员创造了一种熟悉的协作模式，类似于处理传统 HTML 网页的方式。使用标记语言可以轻松创建设计时的 `WYSIWYG` 工具。`Silverlight Tools for Visual Studio` 为开发人员提供了这种体验，而 `Expression Blend` 则为设计师提供了量身定制的设计时体验。这两个产品都能针对同一个 `Visual Studio` 解决方案进行工作，这意味着设计师和开发人员可以在项目周期中并肩工作，以最高效的方式交付解决方案。

`Silverlight` 用户控件由 `XAML` 标记中的其他控件组成。`Silverlight` 提供了丰富的预构建控件，与 `ASP.NET` 类似，您可以使用这些控件来组合自己的用户控件，以重用应用程序设计中的元素。`Silverlight` 应用程序的根是一个启动对象，当 `Silverlight` 应用程序由 HTML 网页中 `object` 元素内的插件执行时，该对象是待执行的根用户控件。这通常是创建新的 `Silverlight` 应用程序时生成的 `Page.xaml` 文件，但如有必要，可以在项目属性中进行更改。

`Silverlight` 控件的属性在 `XAML` 标记中作为元素属性进行设置，这与 `ASP.NET` 标记非常相似。然而，与 `ASP.NET` 标记不同的是，其声明性语法使用 XML 命名空间。所有 `Silverlight` 控件最终都继承自 `System.Windows.Controls.Control` 类，该类提供了所有控件共有的控件属性。最重要的是，`Control` 类包含 `Name` 属性，用于标识 `XAML` 中控件的实例。在 `XAML` 中标识控件意味着您能够在代码隐藏文件中引用该控件。`Control` 类的属性在 `XAML` 命名空间 `http://schemas.microsoft.com/winfx/2006/xaml/presentation` 下定义，默认情况下，该命名空间在 `XAML` 中使用名称 `x` 声明。因此，默认情况下，`Name` 属性在 `XAML` 中使用语法 `x:Name="ControlName"` 声明。

一些 `Silverlight` 控件包含在核心 `Silverlight Framework` 之外的其他程序集中。这些控件可以在 `Silverlight SDK` 中找到。引用 `Silverlight` 程序集的方式与引用任何其他 `.NET` 程序集非常相似。来自其他被引用程序集的控件在 `XAML` 中使用额外的 `XSD` 命名空间引用来引用。

对于熟悉 HTML 等标记语言的人来说，`XAML` 提供了一个额外的标记概念；嵌套的 `XAML` 控件可以使用一个称为`附加属性`的功能，这意味着子控件的标记可以设置父容器控件的属性。此功能可以为嵌套控件提供更清晰的标记；例如，`Grid` 控件可以在标记中定义布局行和列，然后 `Grid` 控件的子控件不必在每个行和列下方声明，因为每个子控件都可以在其自身的标记中引用附加属性。

清单 7-1 展示了一些示例 `XAML` 标记，其中包含一个 `Grid` 控件和一个 `DataGrid` 控件。`DataGrid` 控件在标记中使用在 `XAML` 顶部定义为 `dg` 的额外 XML 命名空间进行引用，并且 `DataGrid` 使用附加属性将自身放置在 `Grid` 布局控件的第二行中。

**清单 7-1.** *示例 XAML 标记*

```
<UserControl x:Class="Silverlight.Controls.DataGrid.Services.SilverlightClient.Page"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:dg="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data"
    Width="400" Height="300">
    <Grid x:Name="LayoutRoot" Background="White">
        <Grid.RowDefinitions>
            <RowDefinition Height="0.5*" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <dg:DataGrid x:Name="CustomersDataGrid"
            Grid.Row="1"
            AutoGenerateColumns="False"
            ItemsSource="{Binding Mode=OneWay}"
            Width="200" HorizontalAlignment="Left">
        </dg:DataGrid>
    </Grid>
</UserControl>
```

#### 布局控件

`XAML` 相对于 HTML 改进的一个核心功能是对布局的更强控制，以及当用户更改父窗口大小时界面如何渲染和调整大小。这在 `XAML` 中通过使用继承自 `System.Windows.Controls.Panel` 基类的布局控件来实现。布局控件可以嵌套使用，以完全控制用户控件在调整大小时如何渲染。表 7-1 列出了 `Silverlight` 提供的布局控件，并描述了它们的用法。

**表 7-1.** *核心 Silverlight 布局控件*

| Silverlight 控件 | 描述 |
|-------------------|------|
| `Grid` | 提供基于行和列的网格布局，用于放置子控件 |
| `Canvas` | 提供基于画布特定坐标的画布布局 |
| `StackPanel` | 提供堆叠布局，用于在垂直或水平方向上堆叠放置子控件 |