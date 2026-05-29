# 24. 介绍 Windows Presentation Foundation 和 XAML

当 .NET 平台 1.0 版本发布时，需要构建图形桌面应用程序的程序员主要使用名为 Windows Forms 和 GDI+ 的两个 API，它们主要封装在 `System.Windows.Forms.dll` 和 `System.Drawing.dll` 程序集中。虽然 Windows Forms 和 GDI+ 仍然是构建传统桌面 GUI 的可行 API，但微软从 .NET 3.0 版本开始，推出了一种替代性的 GUI 桌面 API，名为 Windows Presentation Foundation (WPF)。

本章作为 WPF 的入门章节，首先探讨了这个新 GUI 框架背后的动机，这将帮助你理解 Windows Forms/GDI+ 与 WPF 编程模型之间的差异。接下来，你将了解几个重要类的作用，包括 `Application`、`Window`、`ContentControl`、`Control`、`UIElement` 和 `FrameworkElement`。

然后，本章将向你介绍一种基于 XML 的语法，名为可扩展应用程序标记语言（XAML；发音为“zammel”）。在这里，你将学习 XAML 的语法和语义（包括附加属性语法以及类型转换器和标记扩展的作用）。

本章最后，你将通过构建第一个 WPF 应用程序来探究 Visual Studio 中集成的 WPF 设计器。在此过程中，你将学习如何拦截键盘和鼠标活动、定义应用程序范围的数据以及执行其他常见的 WPF 任务。

注意

本书此版本使用的是 Windows Presentation Foundation 的 .NET Core 版本，该版本随 3.1 版本一起发布为长期支持版本。WPF 仍然仅在 Windows 机器上可用。

## WPF 背后的动机

多年来，微软创建了许多图形用户界面工具包（原始的 C/C++/Windows API 开发、VB6、MFC 等）来构建桌面可执行程序。这些 API 中的每一个都提供了一个代码库来表示 GUI 应用程序的基本方面，包括主窗口、对话框、控件、菜单系统和其他基本必需品。随着 .NET 平台的首次发布，Windows Forms API 凭借其简单而强大的对象模型，迅速成为 UI 开发的首选模型。

虽然许多功能齐全的桌面应用程序已使用 Windows Forms 成功创建，但事实上，这种编程模型是相当不对称的。简而言之，`System.Windows.Forms.dll` 和 `System.Drawing.dll` 并未直接支持构建功能丰富的桌面应用程序所需的许多其他技术。为了说明这一点，请考虑 WPF 发布之前 GUI 桌面开发的临时性质（见表 24-1）。

**表 24-1.** 所需功能在 WPF 之前的解决方案

| 所需功能 | 技术 |
| --- | --- |
| 构建带控件的窗口 | Windows Forms |
| 2D 图形支持 | GDI+ (`System.Drawing.dll`) |
| 3D 图形支持 | DirectX API |
| 流媒体视频支持 | Windows Media Player API |
| 流式文档支持 | 对 PDF 文件的程序化操作 |

如你所见，Windows Forms 开发人员必须从许多不相关的 API 和对象模型中引入类型。虽然使用这些不同的 API 在语法上可能看起来很相似（毕竟只是 C# 代码），但你可能也会同意，每种技术都需要截然不同的思维方式。例如，使用 `DirectX` 创建 3D 渲染动画所需的技能与将数据绑定到网格所需的技能完全不同。可以肯定的是，Windows Forms 程序员很难掌握每个 API 的多样性。

### 统一多样化的 API

WPF 被特意创建出来，旨在将这些以前不相关的编程任务合并到一个统一的对象模型中。因此，如果你需要创作一个 3D 动画，你无需手动针对 `DirectX` API 进行编程（尽管你可以这样做），因为 3D 功能已直接内置于 WPF 中。为了了解事情变得多么简洁，请参考表 24-2，该表展示了自 .NET 3.0 以来引入的桌面开发模型。

**表 24-2.** 所需功能在 .NET 3.0 中的解决方案

| 所需功能 | 技术 |
| --- | --- |
| 构建带控件的表单 | WPF |
| 2D 图形支持 | WPF |
| 3D 图形支持 | WPF |
| 流媒体视频支持 | WPF |
| 流式文档支持 | WPF |

这里显而易见的好处是，.NET 程序员现在拥有一个单一的、对称的 API 来满足所有常见的 GUI 桌面编程需求。一旦你熟悉了关键 WPF 程序集的功能和 XAML 的语法，你会惊讶于创建复杂 UI 的速度之快。

### 通过 XAML 实现关注点分离

也许最引人注目的好处之一是，WPF 提供了一种方法，可以将 GUI 应用程序的外观与其驱动的编程逻辑清晰地分离开来。使用 XAML，可以通过 XML 标记来定义应用程序的 UI。然后，可以将此标记（理想情况下使用 Microsoft Visual Studio 或 Blend for Visual Studio 等工具生成）连接到相关的 C# 代码文件，以提供程序功能的核心部分。

注意

XAML 并不仅限于 WPF 应用程序。任何应用程序都可以使用 XAML 来描述 .NET 对象的树状结构，即使这些对象与可见的用户界面完全无关。

当你深入研究 WPF 时，你可能会惊讶于这种“桌面标记”所提供的灵活性。XAML 不仅允许你在标记中定义简单的 UI 元素（按钮、网格、列表框等），还可以定义交互式 2D 和 3D 图形、动画、数据绑定逻辑以及多媒体功能（例如视频播放）。

XAML 还使得自定义控件渲染其视觉外观变得容易。例如，定义一个带有公司徽标动画效果的圆形按钮控件只需要几行标记。如第 27 章所示，WPF 控件可以通过样式和模板进行修改，这使你可以轻松地更改应用程序的整体外观，而无需太多麻烦。与 Windows Forms 开发不同，从头开始构建自定义 WPF 控件的唯一令人信服的理由是，当你需要更改控件的行为时（例如，添加自定义方法、属性或事件；对现有控件进行子类化以重写虚拟成员）。如果你只需要更改控件的外观（例如，一个圆形动画按钮），你可以完全通过标记来实现。

### 提供优化的渲染模型

诸如 Windows Forms、MFC 或 VB6 等 GUI 工具包，都是通过一个基于 C 语言的底层 API（`GDI`）来执行所有图形渲染请求（包括按钮和列表框等 UI 元素的渲染），该 API 多年来一直是 Windows 操作系统的一部分。`GDI` 为典型的业务应用程序或简单的图形程序提供了足够的性能；然而，如果 UI 应用程序需要利用高性能图形，则必须使用 `DirectX`。

WPF 编程模型则截然不同，它在渲染图形数据时不使用 `GDI`。所有渲染操作（例如 2D 图形、3D 图形、动画、控件渲染等）现在都利用 `DirectX` API。第一个明显的好处是，你的 WPF 应用程序将自动利用硬件和软件优化。此外，WPF 应用程序可以利用非常丰富的图形服务（模糊效果、抗锯齿、透明度等），而无需直接针对 `DirectX` API 进行复杂的编程。

注意

尽管 WPF 确实将所有渲染请求推送到 `DirectX` 层，但我并不是说 WPF 应用程序的性能能与直接使用非托管 C++ 和 `DirectX` 构建的应用程序相媲美。尽管每个版本的 WPF 在性能方面都有显著提升，但如果你打算构建一个需要最快执行速度的桌面应用程序（例如 3D 视频游戏），非托管 C++ 和 `DirectX` 仍然是最佳选择。

### 简化复杂的 UI 编程

回顾一下到目前为止的故事，Windows Presentation Foundation (WPF) 是一个用于构建桌面应用程序的 API，它将各种桌面 API 集成到一个单一的对象模型中，并通过 XAML 提供了清晰关注点分离。除了这些主要优点之外，WPF 应用程序还受益于一种将服务集成到程序中的简单方法，而这些服务在历史上实现起来相当复杂。以下是核心 WPF 功能的快速概览：

-   大量的布局管理器（远多于 Windows Forms），可对内容的放置和重新定位提供极其灵活的控制。
-   使用增强的数据绑定引擎，以多种方式将内容绑定到 UI 元素。
-   内置样式引擎，允许你为 WPF 应用程序定义“主题”。
-   使用矢量图形，允许内容自动调整大小以适应托管应用程序的屏幕尺寸和分辨率。
-   支持 2D 和 3D 图形、动画以及视频和音频播放。
-   丰富的排版 API，例如支持 XML 纸张规范 (XPS) 文档、固定文档 (WYSIWYG)、流式文档和文档注释（例如便签 API）。
-   支持与旧版 GUI 模型（例如 Windows Forms、ActiveX 和 Win32 HWND）互操作。例如，你可以将自定义的 Windows Forms 控件合并到 WPF 应用程序中，反之亦然。

现在你已经对 WPF 能提供什么有了一些了解，让我们看看可以使用此 API 创建的各种类型的应用程序。这些功能中的许多将在后续章节中详细探讨。

## 探究 WPF 程序集

WPF 本质上不过是捆绑在 .NET Core 程序集中的一系列类型。表 24-3 描述了用于构建 WPF 应用程序的关键程序集，在创建新项目时必须引用这些程序集。正如你所期望的，Visual Studio WPF 项目会自动引用这些必需的程序集。

**表 24-3.** 核心 WPF 程序集

| 程序集 | 作用 |
| --- | --- |
| `PresentationCore` | 此程序集定义了构成 WPF GUI 层基础的众多命名空间。例如，此程序集包含对 WPF Ink API、动画基元和众多图形渲染类型的支持。 |
| `PresentationFramework` | 此程序集包含大部分 WPF 控件、`Application` 和 `Window` 类、对交互式 2D 图形的支持以及数据绑定中使用的众多类型。 |
| `System.Xaml.dll` | 此程序集提供命名空间，允许你在运行时针对 XAML 文档进行编程。总的来说，此库仅在你编写 WPF 支持工具或需要在运行时对 XAML 进行绝对控制时才有用。 |
| `WindowsBase.dll` | 此程序集定义了构成 WPF API 基础结构的类型，包括表示 WPF 线程类型、安全类型、各种类型转换器以及对依赖属性和路由事件（在第 27 章中描述）的支持。 |

这四个程序集共同定义了许多新的命名空间以及数百个新的 .NET Core 类、接口、结构、枚举和委托。表 24-4 描述了一些（当然并非全部）重要命名空间的作用。

**表 24-4.** 核心 WPF 命名空间

| 命名空间 | 作用 |
| --- | --- |
| `System.Windows` | 这是 WPF 的根命名空间。在这里，你将找到任何 WPF 桌面项目所需的核心类（例如 `Application` 和 `Window`）。 |
| `System.Windows.Controls` | 这包含所有预期的 WPF 小部件，包括用于构建菜单系统、工具提示和众多布局管理器的类型。 |
| `System.Windows.Data` | 这包含用于处理 WPF 数据绑定引擎的类型，以及对数据绑定模板的支持。 |
| `System.Windows.Documents` | 这包含用于处理文档 API 的类型，该 API 允许你通过 XML 纸张规范 (XPS) 协议将类似 PDF 的功能集成到 WPF 应用程序中。 |
| `System.Windows.Ink` | 这提供对 Ink API 的支持，允许你捕获来自触控笔或鼠标的输入、响应输入手势等。这对于 Tablet PC 编程很有用；但是，任何 WPF 应用程序都可以使用此 API。 |
| `System.Windows.Markup` | 此命名空间定义了许多类型，允许以编程方式解析和处理 XAML 标记（以及等效的二进制格式 BAML）。 |
| `System.Windows.Media` | 这是几个以媒体为中心的命名空间的根命名空间。在这些命名空间中，你将找到用于处理动画、3D 渲染、文本渲染和其他多媒体基元的类型。 |
| `System.Windows.Navigation` | 此命名空间提供用于处理 XAML 浏览器应用程序 (XBAP) 以及需要导航页面模型的标准桌面应用程序所采用的导航逻辑的类型。 |
| `System.Windows.Shapes` | 这定义了允许你渲染可自动响应鼠标输入的交互式 2D 图形的类。 |

为了开始你的 WPF 编程模型之旅，你将研究 `System.Windows` 命名空间中两个在任何传统桌面开发工作中都很常见的成员：`Application` 和 `Window`。

**注意**

如果你曾使用 Windows Forms API 创建过桌面 UI，请注意 `System.Windows.Forms.*` 和 `System.Drawing.*` 程序集与 WPF 无关。这些库代表了原始的 .NET GUI 工具包，即 Windows Forms/GDI+。

### Application 类的作用

`System.Windows.Application` 类代表正在运行的 WPF 应用程序的全局实例。该类提供了 `Run()` 方法（用于启动应用程序），以及一系列事件，你可以通过处理这些事件来与应用程序的生命周期进行交互（例如 `Startup` 和 `Exit`）。表 24-5 详细列出了其中一些关键属性。

**表 24-5.** Application 类型的关键属性

| 属性 | 含义 |
| --- | --- |
| `Current` | 此静态属性允许你从代码中的任何位置访问正在运行的 `Application` 对象。当窗口或对话框需要访问创建它的 `Application` 对象时（通常是为了访问应用程序范围的变量和功能），这会很有帮助。 |
| `MainWindow` | 此属性允许你以编程方式获取或设置应用程序的主窗口。 |
| `Properties` | 此属性允许你建立和获取可在 WPF 应用程序的所有方面（窗口、对话框等）中访问的数据。 |
| `StartupUri` | 此属性获取或设置一个 URI，该 URI 指定应用程序启动时要自动打开的窗口或页面。 |
| `Windows` | 此属性返回一个 `WindowCollection` 类型，该类型提供对从创建 `Application` 对象的线程创建的每个窗口的访问。当你想遍历应用程序的每个打开的窗口并更改其状态（例如最小化所有窗口）时，这会很有帮助。 |

### 构造 Application 类

任何 WPF 应用程序都需要定义一个继承自 `Application` 的类。在此类中，你将定义程序的入口点（`Main()` 方法），该方法创建此子类的实例，并通常处理 `Startup` 和 `Exit` 事件（根据需要）。示例如下：

```
// 为此 WPF 程序定义全局应用程序对象。
class MyApp : Application
{
    [STAThread]
    static void Main(string[] args)
    {
        // 创建应用程序对象。
        MyApp app = new MyApp();
        // 注册 Startup/Exit 事件。
        app.Startup += (s, e) => { /* 启动应用程序 */ };
        app.Exit += (s, e) => { /* 退出应用程序 */ };
    }
}
```

在 `Startup` 处理程序中，你通常会处理任何传入的命令行参数并启动程序的主窗口。正如你所料，`Exit` 处理程序是你编写程序所需的任何关闭逻辑的地方（例如，保存用户首选项、写入 Windows 注册表）。

**注意**

WPF 应用程序的 `Main()` 方法必须使用 `[STAThread]` 特性进行标记，这可以确保应用程序使用的任何旧版 COM 对象都是线程安全的。如果你没有以这种方式注释 `Main()`，将会遇到运行时异常。

### 枚举 Windows 集合

`Application` 公开的另一个有趣的属性是 `Windows`，它提供对表示当前 WPF 应用程序加载到内存中的每个窗口的集合的访问。当你创建新的 `Window` 对象时，它们会自动添加到 `Application.Windows` 集合中。以下是一个示例方法，它将最小化应用程序的每个窗口（可能是响应最终用户触发的某个键盘手势或菜单选项）：

```
static void MinimizeAllWindows()
{
    foreach (Window wnd in Application.Current.Windows)
    {
        wnd.WindowState = WindowState.Minimized;
    }
}
```

你很快就会构建一些 WPF 应用程序，但在此之前，让我们先了解一下 `Window` 类型的核心功能，并在此过程中了解一些重要的 WPF 基类。

### Window 类的作用

`System.Windows.Window` 类（位于 `PresentationFramework.dll` 程序集中）表示由 `Application` 派生类拥有的单个窗口，包括主窗口显示的任何对话框。毫不奇怪，`Window` 有一系列父类，每个父类都为该表带来了更多功能。请考虑图 24-1，它显示了通过 Visual Studio 对象浏览器看到的 `System.Windows.Window` 的继承链（以及实现的接口）。

![../images/340876_9_En_24_Chapter/340876_9_En_24_Fig1_HTML.jpg](img/340876_9_En_24_Fig1_HTML.jpg)

**图 24-1.** Window 类的层次结构

# WPF 基类功能概览

随着你学习本章及后续章节，你将逐渐理解这些基类提供的许多功能。不过，为了吊起你的胃口，以下各节将分解每个基类提供的功能（有关完整详细信息，请参阅 .NET Framework 4.7 SDK 文档）。

## `System.Windows.Controls.ContentControl` 的作用

`Window` 的直接父类是 `ContentControl`，它很可能是所有 WPF 类中最吸引人的一个。这个基类为派生类型提供了托管单个*内容*的能力，简单来说，内容指的是通过 `Content` 属性放置在控件表面区域内部的视觉数据。WPF 内容模型使得自定义内容控件的基本外观和感觉变得非常简单。

例如，当你想到一个典型的“按钮”控件时，你往往会认为其内容是一个简单的字符串字面量（确定、取消、中止等）。如果你使用 XAML 来描述一个 WPF 控件，并且要分配给 `Content` 属性的值可以捕获为一个简单的字符串，你可以在元素的开始定义中设置 `Content` 属性，如下所示（此时不要担心确切的标记）：

**注意**

`Content` 属性也可以在 C# 代码中设置，这允许你在运行时更改控件的内部内容。

然而，内容几乎可以是任何东西。例如，假设你想要一个“按钮”，其内容比简单的字符串更有趣，也许是一个自定义图形和一段文本。在 Windows 窗体等其他 UI 框架中，你需要构建一个自定义控件，这可能需要大量代码和一个全新的类来维护。使用 WPF 内容模型，则无需这样做。

当你想要将 `Content` 属性分配给一个无法捕获为简单字符数组的值时，你不能使用控件开始定义中的属性来分配它。相反，你必须在元素的范围内*隐式地*定义内容数据。例如，以下 `<Button>` 包含一个 `<StackPanel>` 作为内容，而该 `<StackPanel>` 本身又包含一些独特的数据（确切地说是 `<Ellipse>` 和 `<Label>`）：

你还可以利用 XAML 的*属性元素语法*来设置复杂内容。请考虑以下功能等效的 `<Button>` 定义，它使用属性元素语法显式设置了 `Content` 属性（同样，你将在本章后面找到有关 XAML 的更多信息，所以现在不必纠结于细节）：

请注意，并非每个 WPF 元素都派生自 `ContentControl`，因此并非所有控件都支持这种独特的内容模型（不过，大多数控件都支持）。此外，一些 WPF 控件对你刚刚检查的基本内容模型进行了一些改进。第 25 章将更详细地探讨 WPF 内容的作用。

## `System.Windows.Controls.Control` 的作用

与 `ContentControl` 不同，所有 WPF 控件都共享 `Control` 基类作为公共父类。该基类提供了许多核心成员，负责基本的 UI 功能。例如，`Control` 定义了用于设置控件大小、不透明度、Tab 键顺序逻辑、显示光标、背景色等属性。此外，这个父类还提供了对模板化服务的支持。正如第 27 章所述，WPF 控件可以使用模板和样式完全改变其外观的渲染方式。表 24-6 按相关功能分组，记录了 `Control` 类型的一些关键成员。

**表 24-6. `Control` 类型的关键成员**

| 成员 | 含义 |
| --- | --- |
| `Background`、`Foreground`、`BorderBrush`、`BorderThickness`、`Padding`、`HorizontalContentAlignment`、`VerticalContentAlignment` | 这些属性允许你设置关于控件如何渲染和定位的基本设置。 |
| `FontFamily`、`FontSize`、`FontStretch`、`FontWeight` | 这些属性控制各种与字体相关的设置。 |
| `IsTabStop`、`TabIndex` | 这些属性用于在窗口上的控件之间建立 Tab 键顺序。 |
| `MouseDoubleClick`、`PreviewMouseDoubleClick` | 这些事件处理双击控件的行为。 |
| `Template` | 此属性允许你获取和设置控件的模板，该模板可用于更改控件的渲染输出。 |

## `System.Windows.FrameworkElement` 的作用

这个基类提供了许多在整个 WPF 框架中使用的成员，例如对情节提要（用于动画）的支持、对数据绑定的支持，以及命名成员（通过 `Name` 属性）、获取派生类型定义的任何资源以及建立派生类型的整体尺寸的能力。表 24-7 列出了重点内容。

**表 24-7. `FrameworkElement` 类型的关键成员**

| 成员 | 含义 |
| --- | --- |
| `ActualHeight`、`ActualWidth`、`MaxHeight`、`MaxWidth`、`MinHeight`、`MinWidth`、`Height`、`Width` | 这些属性控制派生类型的大小。 |
| `ContextMenu` | 获取或设置与派生类型关联的弹出菜单。 |
| `Cursor` | 获取或设置与派生类型关联的鼠标光标。 |
| `HorizontalAlignment`、`VerticalAlignment` | 获取或设置类型在容器（如面板或列表框）中的定位方式。 |
| `Name` | 允许你为类型分配名称，以便在代码文件中访问其功能。 |
| `Resources` | 提供对类型定义的任何资源的访问（有关 WPF 资源系统的介绍，请参见第 29 章）。 |
| `ToolTip` | 获取或设置与派生类型关联的工具提示。 |

## `System.Windows.UIElement` 的作用

在 `Window` 继承链的所有类型中，`UIElement` 基类提供的功能最多。`UIElement` 的关键任务是为派生类型提供大量事件，以允许派生类型接收焦点并处理输入请求。例如，此类提供了许多用于处理拖放操作、鼠标移动、键盘输入、触笔输入和触摸的事件。

第 25 章将深入探讨 WPF 事件模型；然而，许多核心事件看起来会非常熟悉（`MouseMove`、`KeyUp`、`MouseDown`、`MouseEnter`、`MouseLeave` 等）。除了定义数十个事件之外，这个父类还提供了许多属性来处理控件焦点、启用状态、可见性和命中测试逻辑，如表 24-8 所示。

**表 24-8. `UIElement` 类型的关键成员**

| 成员 | 含义 |
| --- | --- |
| `Focusable`、`IsFocused` | 这些属性允许你在给定的派生类型上设置焦点。 |
| `IsEnabled` | 此属性允许你控制给定的派生类型是启用还是禁用。 |
| `IsMouseDirectlyOver`、`IsMouseOver` | 这些属性提供了一种执行命中测试逻辑的简单方法。 |
| `IsVisible`、`Visibility` | 这些属性允许你处理派生类型的可见性设置。 |
| `RenderTransform` | 此属性允许你建立一个将用于渲染派生类型的变换。 |

## `System.Windows.Media.Visual` 的作用

`Visual` 类类型在 WPF 中提供核心渲染支持，包括图形数据的命中测试、坐标变换和边界框计算。实际上，`Visual` 类与底层 DirectX 子系统交互，以在屏幕上实际绘制数据。正如你将在第 26 章中看到的那样，WPF 提供了三种可能的渲染图形数据的方式，每种方式在功能和性能上都有所不同。使用 `Visual` 类型（及其子类型，如 `DrawingVisual`）提供了渲染图形数据的最轻量级方式，但它也需要最多的人工代码来处理所有必需的服务。同样，更多细节将在第 28 章中介绍。

## `System.Windows.DependencyObject` 的作用

WPF 支持一种特定风格的 .NET 属性，称为依赖属性。简而言之，这种属性风格提供了额外的代码，使属性能够响应多种 WPF 技术，例如样式、数据绑定、动画等。要使类型支持这种新的属性方案，它需要从 `DependencyObject` 基类派生。虽然依赖属性是 WPF 开发的一个关键方面，但很多时候它们的细节是隐藏的。第 25 章将进一步深入探讨依赖属性的细节。

## `System.Windows.Threading.DispatcherObject` 的作用

`Window` 类型的最后一个基类（除了 `System.Object`，我认为在本书的这个阶段无需进一步解释）是 `DispatcherObject`。此类型提供了一个值得关注的属性 `Dispatcher`，它返回关联的 `System.Windows.Threading.Dispatcher` 对象。`Dispatcher` 类是 WPF 应用程序事件队列的入口点，它提供了处理并发和线程的基本构造。

## 理解 WPF XAML 的语法

生产级别的 WPF 应用程序通常会使用专用工具来生成必要的 XAML。尽管这些工具很有帮助，但了解 XAML 标记的整体结构仍然是一个好主意。为了帮助你学习，请允许我介绍一个流行（且免费）的工具，它可以让你轻松地试验 XAML。

## 介绍 Kaxaml

当你初次学习 XAML 语法时，使用一个名为 `Kaxaml` 的免费工具会很有帮助。你可以从 [`https://github.com/punker76/kaxaml`](https://github.com/punker76/kaxaml) 获取这款流行的 XAML 编辑器/解析器。

**注意**

在本书的多个版本中，我曾引导用户访问 [`www.kaxaml.com`](http://www.kaxaml.com)，但遗憾的是，该网站已停止运营。Jan Karger ([`https://github.com/punker76`](https://github.com/punker76)) 复刻了旧代码并进行了改进。你可以在 GitHub 上找到他版本的该工具：[`https://github.com/punker76/kaxaml`](https://github.com/punker76/kaxaml)。在此向 Kaxaml 的原开发者以及 Jan 为延续其生命所做的贡献致以崇高敬意和感谢；这是一款出色的工具，已帮助无数开发者学习 XAML。

Kaxaml 的实用之处在于，它对 C# 源代码、事件处理程序或实现逻辑一无所知。与使用完整的 Visual Studio WPF 项目模板相比，它是测试 XAML 代码片段更直接的方式。此外，Kaxaml 还集成了许多工具，例如颜色选择器、XAML 片段管理器，甚至还有一个“XAML 清理器”选项，可以根据你的设置格式化 XAML。当你首次打开 Kaxaml 时，会看到 `<Page>` 控件的简单标记，如下所示：

与 `Window` 类似，`Page` 包含各种布局管理器和控件。然而，与 `Window` 不同，`Page` 对象不能作为独立实体运行。相反，它们必须放置在合适的宿主中，例如 `NavigationWindow` 或 `Frame`。好消息是，你可以在 `<Page>` 或 `<Window>` 作用域内输入相同的标记。

**注意**

如果将 Kaxaml 标记窗口中的 `<Page>` 和 `</Page>` 元素更改为 `<Window>` 和 `</Window>`，则可以按 F5 键在屏幕上加载一个新窗口。

作为初步测试，请在工具底部的 XAML 窗格中输入以下标记：

现在，你应该能在 Kaxaml 编辑器的上半部分看到页面渲染效果（见图 24-2）。

![../images/340876_9_En_24_Chapter/340876_9_En_24_Fig2_HTML.jpg](img/340876_9_En_24_Fig2_HTML.jpg)

**图 24-2.** Kaxaml 是一款用于学习 XAML 语法的实用（且免费）工具

在使用 Kaxaml 时，请记住，该工具不允许你编写任何需要代码编译的标记（但允许使用 `x:Name`）。这包括定义 `x:Class` 属性（用于指定代码文件）、在标记中输入事件处理程序名称，或使用任何同样需要代码编译的 XAML 关键字（例如 `FieldModifier` 或 `ClassModifier`）。任何此类尝试都将导致标记错误。

## XAML XML 命名空间与 XAML“关键字”

WPF XAML 文档的根元素（例如 `<Window>`、`<Page>`、`<UserControl>` 或 `<Application>` 定义）几乎总是会引用以下两个预定义的 XML 命名空间：

第一个 XML 命名空间 [`http://schemas.microsoft.com/winfx/2006/xaml/presentation`](http://schemas.microsoft.com/winfx/2006/xaml/presentation) 将大量 WPF .NET 命名空间映射到当前 `*.xaml` 文件中使用（例如 `System.Windows`、`System.Windows.Controls`、`System.Windows.Data`、`System.Windows.Ink`、`System.Windows.Media`、`System.Windows.Navigation` 等）。

这种一对多的映射实际上是通过程序集级别的 `[XmlnsDefinition]` 属性硬编码在 WPF 程序集（`WindowsBase.dll`、`PresentationCore.dll` 和 `PresentationFramework.dll`）中的。例如，如果你打开 Visual Studio 对象浏览器并选择 `PresentationCore.dll` 程序集，你将看到类似以下的条目，它本质上导入了 `System.Windows`：

```
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml/presentation",
"System.Windows")]
```

第二个 XML 命名空间 [`http://schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) 用于包含 XAML 特定的“关键字”（暂且这么说），以及引入 `System.Windows.Markup` 命名空间，如下所示：

```
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml",
"System.Windows.Markup")]
```

任何格式良好的 XML 文档（记住，XAML 是一种基于 XML 的语法）都有一条规则：开头的根元素指定一个 XML 命名空间作为*主命名空间*，通常这个命名空间包含最常用的项。如果根元素需要包含额外的次要命名空间（如此处所示），则必须使用唯一的标记前缀来定义它们（以解决任何可能的名称冲突）。按照惯例，前缀通常为 `x`；但也可以是任何你需要的唯一标记，例如 `XamlSpecificStuff`。

定义冗长的 XML 命名空间前缀的明显缺点是，每次 XAML 文件需要引用此 XAML 核心 XML 命名空间中定义的项时，你都必须输入 `XamlSpecificStuff`。鉴于 `XamlSpecificStuff` 需要额外敲击许多按键，还是坚持使用 `x` 吧。

无论如何，除了 `x:Name`、`x:Class` 和 `x:Code` 关键字之外，[`http://schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) XML 命名空间还提供了对其他 XAML 关键字的访问，其中最常用的如表 24-9 所示。

**表 24-9.** XAML 关键字

| XAML 关键字 | 含义 |
| --- | --- |
| `x:Array` | 在 XAML 中表示 .NET 数组类型。 |
| `x:ClassModifier` | 允许你定义由 `Class` 关键字表示的 C# 类的可见性（internal 或 public）。 |
| `x:FieldModifier` | 允许你为根元素的任何命名子元素（例如 `<Window>` 元素内的 `<Button>`）定义类型成员的可见性（internal、public、private 或 protected）。*命名元素* 使用 `Name` XAML 关键字定义。 |
| `x:Key` | 允许你为将要放入字典元素的 XAML 项建立键值。 |
| `x:Name` | 允许你指定给定 XAML 元素生成的 C# 名称。 |
| `x:Null` | 表示 `null` 引用。 |
| `x:Static` | 允许你引用类型的静态成员。 |
| `x:Type` | 相当于 C# 中 `typeof` 运算符的 XAML 版本（它将根据提供的名称生成 `System.Type`）。 |
| `x:TypeArguments` | 允许你将元素建立为具有特定类型参数的泛型类型（例如 `List<int>` 与 `List<bool>`）。 |

除了这两个必要的 XML 命名空间声明之外，有时还需要在 XAML 文档的起始元素中定义额外的标记前缀。当你需要在 XAML 中描述外部程序集中定义的 .NET Core 类时，通常会这样做。

例如，假设你构建了几个自定义 WPF 控件，并将它们打包到名为 `MyControls.dll` 的库中。现在，如果你想创建一个使用这些控件的新 `Window`，你可以使用 `clr-namespace` 和 `assembly` 标记建立一个映射到你的库的自定义 XML 命名空间。以下是一些示例标记，它创建了一个名为 `myCtrls` 的标记前缀，可用于访问库中的控件：

`clr-namespace` 标记被赋值为程序集中 .NET Core 命名空间的名称，而 `assembly` 标记被设置为外部 `*.dll` 程序集的友好名称。你可以对任何希望在标记中操作的外部 .NET Core 库使用此语法。虽然目前还不需要这样做，但后续章节将要求你定义自定义 XML 命名空间声明，以在标记中描述类型。

**注意**

如果你需要在标记中定义一个属于当前程序集但位于不同 .NET Core 命名空间中的类，则你的 `xmlns` 标记前缀定义时不带 `assembly=` 属性，如下所示：`.`

### 控制类与成员变量的可见性

在后续章节中，你将会看到许多此类关键字在需要的地方发挥作用；不过，通过一个简单的示例，请考虑以下 XAML `<Window>` 定义，它使用了 `ClassModifier` 和 `FieldModifier` 关键字，以及 `x:Name` 和 `x:Class`（请记住，`kaxaml.exe` 不允许你使用任何涉及代码编译的 XAML 关键字，例如 `x:Code`、`x:FieldModifier` 或 `x:ClassModifier`）：

默认情况下，所有 C#/XAML 类型定义都是公共的，而成员默认为内部。然而，根据你的 XAML 定义，生成的自动文件包含一个内部类类型，其中包含一个公共的 `Button` 变量。

```
internal partial class MainWindow : System.Windows.Window, System.Windows.Markup.IComponentConnector
{
    public System.Windows.Controls.Button myButton;
    ...
}
```

### XAML 元素、XAML 属性和类型转换器

在建立了根元素和任何必需的 XML 命名空间之后，你的下一个任务是用一个*子元素*填充根元素。在真实的 WPF 应用程序中，子元素将是一个布局管理器（例如 `Grid` 或 `StackPanel`），它依次包含描述用户界面的任意数量的其他 UI 元素。下一章将详细讨论这些布局管理器，所以现在只需假设你的 `<Window>` 类型将包含一个单独的 `Button` 元素。

正如你在本章中已经看到的，XAML *元素*映射到给定 .NET Core 命名空间中的类或结构类型，而开始元素标签中的*属性*则映射到该类型的属性或事件。为了说明这一点，请在 Kaxaml 中输入以下 `<Button>` 定义：

请注意，分配给每个属性的值已被捕获为简单的文本值。这看起来像是数据类型的完全不匹配，因为如果你要在 C# 代码中创建这个 `Button`，你*不会*将字符串对象分配给这些属性，而是会使用特定的数据类型。例如，以下是用代码编写的同一个按钮：

```
public void MakeAButton()
{
    Button myBtn = new Button();
    myBtn.Height = 50;
    myBtn.Width = 100;
    myBtn.FontSize = 20;
    myBtn.Content = "OK!";
    myBtn.Background = new SolidColorBrush(Colors.Green);
    myBtn.Foreground = new SolidColorBrush(Colors.Yellow);
}
```

事实证明，WPF 附带了多个*类型转换器*类，它们将用于将简单的文本值转换为正确的底层数据类型。这个过程是透明（且自动）发生的。

虽然这一切都很好，但很多时候你需要为 XAML 属性分配一个更复杂的值，而该值无法用简单的字符串表示。例如，假设你想构建一个自定义画刷来设置 `Button` 的 `Background` 属性。如果你在代码中构建画刷，这非常简单，如下所示：

```
public void MakeAButton()
{
    ...
    // 一个用于背景的华丽画刷。
    LinearGradientBrush fancyBruch = new LinearGradientBrush(Colors.DarkGreen, Colors.LightGreen, 45);
    myBtn.Background = fancyBruch;
    myBtn.Foreground = new SolidColorBrush(Colors.Yellow);
}
```

你如何将复杂的画刷表示为字符串？嗯，你做不到！幸运的是，XAML 提供了一种特殊的语法，可以在你需要为属性分配复杂对象值时使用，称为*属性元素语法*。

### 理解 XAML 属性元素语法

*属性元素语法*允许你将复杂对象分配给属性。以下是一个 `Button` 的 XAML 描述，它使用 `LinearGradientBrush` 来设置其 `Background` 属性：

请注意，在 `<Button>` 和 `</Button>` 标签的范围内，你定义了一个名为 `<Button.Background>` 的子范围。在此范围内，你定义了一个自定义的 `<LinearGradientBrush>`。（不必担心画刷的确切代码；你将在第 28 章中学习 WPF 图形）。

一般来说，任何属性都可以使用属性元素语法来设置，它总是分解为以下模式：

虽然任何属性*都可以*使用此语法设置，但如果你能将值捕获为简单的字符串，你将节省打字时间。例如，以下是一种更冗长的方式来设置 `Button` 的 `Width`：

```
...
<Button.Width>
    100
</Button.Width>
...
```

### 理解 XAML 附加属性

除了属性元素语法之外，XAML 还定义了一种特殊的语法，用于为*附加属性*设置值。本质上，附加属性允许子元素为实际定义在父元素中的属性设置值。要遵循的通用模板如下所示：

附加属性语法最常见的用途是在 WPF 布局管理器类（`Grid`、`DockPanel` 等）中定位 UI 元素。下一章将详细讨论这些面板；现在，请在 Kaxaml 中输入以下内容：

在这里，你定义了一个包含 `Ellipse` 的 `Canvas` 布局管理器。请注意，`Ellipse` 能够使用附加属性语法通知其父元素（`Canvas`）其顶部/左侧位置。

关于附加属性，有几点需要注意。首先，这不是一种可以应用于*任何*父元素的*任何*属性的通用语法。例如，以下 XAML 无法无错误地解析：

实际上，附加属性是 WPF 特定概念（称为*依赖属性*）的一种特殊形式。除非属性是以特定方式实现的，否则你不能使用附加属性语法设置其值。你将在第 25 章中详细探讨依赖属性。

**注意：** Visual Studio 具有 IntelliSense，它会显示给定元素可以设置的有效附加属性。

### 理解 XAML 标记扩展

如前所述，属性值通常使用简单字符串或通过属性元素语法表示。然而，还有另一种指定 XAML 属性值的方法，即使用*标记扩展*。标记扩展允许 XAML 解析器从专用的外部类获取属性的值。这很有益，因为某些属性值需要执行许多代码语句才能计算出值。

标记扩展提供了一种用新功能干净地扩展 XAML 语法的方法。标记扩展在内部表示为派生自 `MarkupExtension` 的类。请注意，你需要构建自定义标记扩展的可能性微乎其微。然而，XAML 关键字的一个子集（例如 `x:Array`、`x:Null`、`x:Static` 和 `x:Type`）实际上是伪装的标记扩展！

标记扩展被包裹在花括号中，如下所示：

```
<SomeControl SomeProperty="{markupExtensionName}" />
```

要查看一些标记扩展的实际应用，请在 Kaxaml 中编写以下内容：

```
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      xmlns:sys="clr-namespace:System;assembly=mscorlib">
    <StackPanel>
        <TextBlock Text="{x:Static sys:Environment.OSVersion}" />
        <TextBlock Text="{x:Static sys:Environment.ProcessorCount}" />
        <TextBlock Text="{x:Type Button}" />
        <TextBlock Text="{x:Type sys:Boolean}" />
        <ListBox ItemsSource="{Binding Source={x:Array Type=sys:String, 
            ItemsSource={Binding Source={x:Array Type=sys:String, 
                ItemsSource={Binding Source={x:Array Type=sys:String, 
                    ItemsSource={Binding Source={x:Array Type=sys:String, 
                        ItemsSource={Binding Source={x:Array Type=sys:String, 
                            ItemsSource={Binding Source={x:Array Type=sys:String, 
                                ItemsSource={Binding Source={x:Array Type=sys:String, 
                                    ItemsSource={Binding Source={x:Array Type=sys:String, 
                                        ItemsSource={Binding Source={x:Array Type=sys:String, 
                                            ItemsSource={Binding Source={x:Array Type=sys:String, 
                                                ItemsSource={Binding Source={x:Array Type=sys:String, 
```