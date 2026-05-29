# 回顾迄今为止的故事

Windows Presentation Foundation（WPF）是一个用于构建桌面应用程序的 API，它将多种桌面 API 整合到单一对象模型中，并通过 XAML 实现了关注点的清晰分离。除了这些主要特点外，WPF 应用程序还受益于一种将服务集成到程序中的简单方法，而传统上这些服务的实现相当复杂。以下是 WPF 核心功能的快速概览：

-   提供大量布局管理器（远多于 Windows Forms），可对内容的放置和重新定位进行极其灵活的控制。
-   使用增强的数据绑定引擎，以多种方式将内容绑定到 UI 元素。
-   内置样式引擎，允许你为 WPF 应用程序定义“主题”。
-   使用矢量图形，使内容能够自动调整大小，以适应承载应用程序的屏幕尺寸和分辨率。
-   支持 2D 和 3D 图形、动画、视频和音频播放。
-   丰富的排版 API，例如支持 XML 纸张规范（XPS）文档、固定文档（所见即所得）、流式文档和文档注释（例如便签 API）。
-   支持与旧版 GUI 模型（例如 Windows Forms、ActiveX 和 Win32 HWND）互操作。例如，你可以将自定义的 Windows Forms 控件集成到 WPF 应用程序中，反之亦然。

既然你已经对 WPF 能带来什么有了初步了解，接下来让我们看看可以使用此 API 创建的各种类型的应用程序。其中许多功能将在后续章节中详细探讨。

## 探究 WPF 程序集

WPF 本质上不过是 .NET 程序集中捆绑的一系列类型。表 24-3 描述了用于构建 WPF 应用程序的关键程序集，在创建新项目时必须引用这些程序集。正如你所期望的，Visual Studio WPF 项目会自动引用这些必需的程序集。

**表 24-3. 核心 WPF 程序集**

| 程序集 | 作用说明 |
| --- | --- |
| `PresentationCore.dll` | 此程序集定义了构成 WPF GUI 层基础的众多命名空间。例如，此程序集包含对 WPF Ink API、动画基元和众多图形渲染类型的支持。 |
| `PresentationFramework.dll` | 此程序集包含大部分 WPF 控件、`Application` 和 `Window` 类、对交互式 2D 图形的支持以及数据绑定中使用的众多类型。 |
| `System.Xaml.dll` | 此程序集提供了一些命名空间，允许你在运行时针对 XAML 文档进行编程。总的来说，此库仅在你编写 WPF 支持工具或需要在运行时对 XAML 进行绝对控制时才有用。 |
| `WindowsBase.dll` | 此程序集定义了构成 WPF API 基础结构的类型，包括代表 WPF 线程类型、安全类型、各种类型转换器以及支持依赖属性和路由事件（在第 27 章中描述）的类型。 |

这四个程序集共同定义了许多新的命名空间以及数百个新的 .NET 类、接口、结构、枚举和委托。虽然你应该查阅 .NET Framework 4.7 SDK 文档以获取完整详细信息，但表 24-4 描述了一些（当然并非全部）重要命名空间的作用。

**表 24-4. 核心 WPF 命名空间**

| 命名空间 | 作用说明 |
| --- | --- |
| `System.Windows` | 这是 WPF 的根命名空间。在这里，你将找到任何 WPF 桌面项目所需的核心类（例如 `Application` 和 `Window`）。 |
| `System.Windows.Controls` | 此命名空间包含所有预期的 WPF 小部件，包括用于构建菜单系统、工具提示和众多布局管理器的类型。 |
| `System.Windows.Data` | 此命名空间包含用于处理 WPF 数据绑定引擎的类型，以及对数据绑定模板的支持。 |
| `System.Windows.Documents` | 此命名空间包含用于处理文档 API 的类型，该 API 允许你通过 XML 纸张规范（XPS）协议将类似 PDF 的功能集成到 WPF 应用程序中。 |
| `System.Windows.Ink` | 此命名空间提供对 Ink API 的支持，允许你捕获来自触控笔或鼠标的输入、响应输入手势等。这对于平板电脑编程很有用；然而，任何 WPF 应用程序都可以使用此 API。 |
| `System.Windows.Markup` | 此命名空间定义了许多类型，允许以编程方式解析和处理 XAML 标记（以及等效的二进制格式 BAML）。 |
| `System.Windows.Media` | 这是多个以媒体为中心的命名空间的根命名空间。在这些命名空间中，你将找到用于处理动画、3D 渲染、文本渲染和其他多媒体基元的类型。 |
| `System.Windows.Navigation` | 此命名空间提供了一些类型，用于处理 XAML 浏览器应用程序（XBAP）以及需要导航页面模型的标准桌面应用程序所使用的导航逻辑。 |
| `System.Windows.Shapes` | 此命名空间定义了允许你渲染能够自动响应鼠标输入的交互式 2D 图形的类。 |

为了开始你的 WPF 编程模型之旅，你将研究 `System.Windows` 命名空间中两个在任何传统桌面开发工作中都很常见的成员：`Application` 和 `Window`。

> **注意：** 如果你曾使用 Windows Forms API 创建过桌面 UI，请注意 `System.Windows.Forms.*` 和 `System.Drawing.*` 程序集与 WPF 无关。这些库代表原始的 .NET GUI 工具包，即 Windows Forms/GDI+。

## Application 类的作用

`System.Windows.Application` 类代表正在运行的 WPF 应用程序的全局实例。该类提供了一个 `Run()` 方法（用于启动应用程序）、一系列你可以处理以与应用程序生命周期交互的事件（例如 `Startup` 和 `Exit`），以及一些特定于 XAML 浏览器应用程序的事件（例如当用户在页面之间导航时触发的事件）。表 24-5 详细介绍了其中一些关键属性。

**表 24-5. Application 类型的关键属性**

| 属性 | 作用说明 |
| --- | --- |
| `Current` | 此静态属性允许你从代码中的任何位置访问正在运行的 `Application` 对象。当窗口或对话框需要访问创建它的 `Application` 对象时（通常是为了访问应用程序范围的变量和功能），这会很有帮助。 |
| `MainWindow` | 此属性允许你以编程方式获取或设置应用程序的主窗口。 |
| `Properties` | 此属性允许你建立和获取可在 WPF 应用程序（窗口、对话框等）的所有方面访问的数据。 |
| `StartupUri` | 此属性获取或设置一个 URI，该 URI 指定应用程序启动时要自动打开的窗口或页面。 |
| `Windows` | 此属性返回一个 `WindowCollection` 类型，该类型提供对从创建 `Application` 对象的线程创建的每个窗口的访问。当你想要遍历应用程序的每个打开的窗口并更改其状态（例如最小化所有窗口）时，这会很有帮助。 |

### 构建 Application 类

任何 WPF 应用程序都需要定义一个继承自 `Application` 的类。在此类中，你将定义程序的入口点（`Main()` 方法），该方法创建此子类的实例，并通常（根据需要）处理 `Startup` 和 `Exit` 事件。以下是一个示例：

```csharp
// 定义此 WPF 程序的全局应用程序对象。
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

在 `Startup` 处理程序中，你通常会处理所有传入的命令行参数并启动程序的主窗口。正如你所料，`Exit` 处理程序是编写程序所需的任何关闭逻辑的地方（例如，保存用户首选项、写入 Windows 注册表）。

> **注意**
> WPF 应用程序的 `Main()` 方法必须使用 `[STAThread]` 特性进行标记，这可以确保应用程序使用的任何旧版 COM 对象都是线程安全的。如果不以这种方式标记 `Main()`，将会遇到运行时异常。

## 枚举 Windows 集合

`Application` 公开的另一个有趣属性是 `Windows`，它提供了对当前 WPF 应用程序加载到内存中的每个窗口的集合的访问。回想一下，当你创建新的 `Window` 对象时，它们会自动添加到 `Application.Windows` 集合中。下面是一个示例方法，它将最小化应用程序的每个窗口（可能是响应最终用户触发的某个键盘手势或菜单选项）：

```csharp
static void MinimizeAllWindows()
{
    foreach (Window wnd in Application.Current.Windows)
    {
        wnd.WindowState = WindowState.Minimized;
    }
}
```

你很快就会构建一些 WPF 应用程序，但在此之前，让我们先了解一下 `Window` 类型的核心功能，并在此过程中了解一些重要的 WPF 基类。

## Window 类的作用

`System.Windows.Window` 类（位于 `PresentationFramework.dll` 程序集中）表示由 `Application` 派生类拥有的单个窗口，包括主窗口显示的任何对话框。毫不奇怪，`Window` 有一系列父类，每个父类都带来了更多的功能。请考虑图 24-1，它显示了通过 Visual Studio 对象浏览器看到的 `System.Windows.Window` 的继承链（以及实现的接口）。

![A340876_8_En_24_Fig1_HTML.jpg](img/A340876_8_En_24_Fig1_HTML.jpg)

**图 24-1.** `Window` 类的层次结构

随着本章及后续章节的深入，你将逐渐理解这些基类提供的许多功能。不过，为了吊起你的胃口，以下各节将分解每个基类提供的功能（有关完整详细信息，请参阅 .NET Framework 4.7 SDK 文档）。

### `System.Windows.Controls.ContentControl` 的作用

`Window` 的直接父类是 `ContentControl`，它很可能是所有 WPF 类中最吸引人的一个。这个基类为派生类型提供了承载单个内容的能力，简单来说，内容指的是通过 `Content` 属性放置在控件表面区域内部的可视化数据。WPF 内容模型使得自定义内容控件的基本外观和感觉变得非常简单。

例如，当你想到一个典型的“按钮”控件时，你往往会认为其内容是一个简单的字符串文字（确定、取消、中止等）。如果你使用 XAML 来描述一个 WPF 控件，并且你想要分配给 `Content` 属性的值可以捕获为一个简单的字符串，你可以在元素的开始定义中设置 `Content` 属性，如下所示（此时不必担心确切的标记）：

> **注意**
> `Content` 属性也可以在 C# 代码中设置，这允许你在运行时更改控件的内部内容。

然而，内容几乎可以是任何东西。例如，假设你想要一个“按钮”，它包含比简单字符串更有趣的东西，比如自定义图形和一段文本。在诸如 Windows Forms 等其他 UI 框架中，你需要构建一个自定义控件，这可能需要相当多的代码和一个全新的类来维护。使用 WPF 内容模型，则无需这样做。

当你想要将 `Content` 属性分配给一个无法捕获为简单字符数组的值时，你不能在控件的开始定义中使用特性来分配它。相反，你必须在元素的作用域内隐式地定义内容数据。例如，下面的 `<Button>` 包含一个 `<StackPanel>` 作为内容，而该 `<StackPanel>` 本身又包含一些独特的数据（确切地说，是一个 `<Ellipse>` 和一个 `<Label>`）：

你也可以使用 XAML 的属性元素语法来设置复杂内容。请考虑以下功能等效的 `<Button>` 定义，它使用属性元素语法显式设置了 `Content` 属性（同样，你将在本章后面找到有关 XAML 的更多信息，所以现在不必纠结于细节）：

请注意，并非每个 WPF 元素都派生自 `ContentControl`，因此并非所有控件都支持这种独特的内容模型（不过，大多数控件都支持）。此外，一些 WPF 控件对你刚刚了解的基本内容模型进行了一些改进。第 25 章将更详细地探讨 WPF 内容的作用。

### `System.Windows.Controls.Control` 的作用

与 `ContentControl` 不同，所有 WPF 控件都共享 `Control` 基类作为公共父类。这个基类提供了许多核心成员，用于实现基本的 UI 功能。例如，`Control` 定义了用于建立控件大小、不透明度、Tab 键顺序逻辑、显示光标、背景色等的属性。此外，这个父类还提供了对模板化服务的支持。如第 27 章所述，WPF 控件可以使用模板和样式完全改变其呈现外观的方式。表 24-6 按相关功能分组，记录了 `Control` 类型的一些关键成员。

**表 24-6.** `Control` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `Background`, `Foreground`, `BorderBrush`, `BorderThickness`, `Padding`, `HorizontalContentAlignment`, `VerticalContentAlignment` | 这些属性允许你设置有关控件如何呈现和定位的基本设置。 |
| `FontFamily`, `FontSize`, `FontStretch`, `FontWeight` | 这些属性控制各种与字体相关的设置。 |
| `IsTabStop`, `TabIndex` | 这些属性用于在窗口上的控件之间建立 Tab 键顺序。 |
| `MouseDoubleClick`, `PreviewMouseDoubleClick` | 这些事件处理双击小部件的行为。 |
| `Template` | 此属性允许你获取和设置控件的模板，该模板可用于更改小部件的呈现输出。 |

### `System.Windows.FrameworkElement` 的作用

这个基类提供了许多在整个 WPF 框架中使用的成员，例如对情节提要（用于动画）的支持、对数据绑定的支持，以及命名成员（通过 `Name` 属性）、获取派生类型定义的任何资源以及建立派生类型的整体尺寸的能力。表 24-7 突出了要点。

**表 24-7.** `FrameworkElement` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `ActualHeight`, `ActualWidth`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `Height`, `Width` | 这些属性控制派生类型的大小。 |
| `ContextMenu` | 获取或设置与派生类型关联的弹出菜单。 |