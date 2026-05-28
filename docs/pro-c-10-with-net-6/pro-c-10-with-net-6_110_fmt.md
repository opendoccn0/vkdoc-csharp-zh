# 第 25 章：介绍 Windows Presentation Foundation 与 XAML

对内容的放置和重新定位进行灵活控制。

- 使用增强的数据绑定引擎，以多种方式将内容绑定到 UI 元素。
- 内置样式引擎，允许你为 WPF 应用程序定义"主题"。
- 使用矢量图形，允许内容自动调整大小，以适应承载应用程序的屏幕尺寸和分辨率。
- 支持 2D 和 3D 图形、动画、视频和音频播放。
- 丰富的排版 API，例如支持 XML 纸张规范（XPS）文档、固定文档（所见即所得）、流式文档和文档注释（例如便签 API）。
- 支持与旧版 GUI 模型（例如 Windows Forms、ActiveX 和 Win32 HWND）互操作。例如，你可以将自定义 Windows Forms 控件集成到 WPF 应用程序中，反之亦然。

现在你已经对 WPF 带来的功能有了初步了解，让我们来看看可以使用此 API 创建的各种类型的应用程序。其中许多功能将在后续章节中详细探讨。

## 探究 WPF 程序集

WPF 本质上不过是.NET 程序集中捆绑的一系列类型。表 25-3 描述了用于构建 WPF 应用程序的关键程序集，在创建新项目时，每个程序集都必须被引用。正如你所期望的，Visual Studio WPF 项目会自动引用这些必需的程序集。

**表 25-3.** 核心 WPF 程序集

| 程序集 | 作用说明 |
|----------|----------------|
| `PresentationCore` | 此程序集定义了构成 WPF GUI 层基础的众多命名空间。例如，此程序集包含对 WPF Ink API、动画基元和众多图形渲染类型的支持。 |
| `PresentationFramework` | 此程序集包含大部分 WPF 控件、`Application`和`Window`类、对交互式 2D 图形的支持以及数据绑定中使用的众多类型。 |
| `System.Xaml.dll` | 此程序集提供命名空间，允许你在运行时针对 XAML 文档进行编程。总的来说，此库仅在你编写 WPF 支持工具或需要在运行时对 XAML 进行绝对控制时才有用。 |
| `WindowsBase.dll` | 此程序集定义了构成 WPF API 基础结构的类型，包括表示 WPF 线程类型、安全类型、各种类型转换器以及对*依赖属性*和*路由事件*（在第 27 章中描述）的支持。 |

这四个程序集共同定义了新的命名空间以及.NET 类、接口、结构、枚举和委托。表 25-4 描述了一些（当然并非全部）重要命名空间的作用。

**表 25-4.** 核心 WPF 命名空间

| 命名空间 | 作用说明 |
|-----------|----------------|
| `System.Windows` | 这是 WPF 的根命名空间。在这里，你将找到任何 WPF 桌面项目所需的核心类（例如`Application`和`Window`）。 |
| `System.Windows.Controls` | 包含所有预期的 WPF 控件，包括用于构建菜单系统、工具提示和众多布局管理器的类型。 |
| `System.Windows.Data` | 包含用于处理 WPF 数据绑定引擎的类型，以及对数据绑定模板的支持。 |
| `System.Windows.Documents` | 包含用于处理文档 API 的类型，该 API 允许你通过 XML 纸张规范（XPS）协议将类似 PDF 的功能集成到 WPF 应用程序中。 |
| `System.Windows.Ink` | 提供对 Ink API 的支持，该 API 允许你捕获来自触控笔或鼠标的输入、响应输入手势等。这对于平板电脑编程很有用；然而，任何 WPF 应用程序都可以使用此 API。 |
| `System.Windows.Markup` | 此命名空间定义了若干类型，允许以编程方式解析和处理 XAML 标记（以及等效的二进制格式 BAML）。 |
| `System.Windows.Media` | 这是多个以媒体为中心的命名空间的根命名空间。在这些命名空间中，你将找到用于处理动画、3D 渲染、文本渲染以及其他多媒体基元的类型。 |
| `System.Windows.Navigation` | 此命名空间提供了用于处理 XAML 浏览器应用程序 (XBAP) 以及需要导航页面模型的标准桌面应用程序所采用的导航逻辑的类型。 |
| `System.Windows.Shapes` | 此命名空间定义了允许你渲染能够自动响应鼠标输入的交互式 2D 图形的类。 |

为了开启你的 WPF 编程模型之旅，你将研究 `System.Windows` 命名空间中的两个成员，它们在任何传统桌面开发工作中都很常见：`Application` 和 `Window`。

> **注意** 如果你曾使用 Windows Forms API 创建过桌面 UI，请注意 `System.Windows.Forms.*` 和 `System.Drawing.*` 程序集与 WPF 无关。这些库代表了最初的 .NET GUI 工具包，即 Windows Forms/GDI+。

## Application 类的作用

`System.Windows.Application` 类表示正在运行的 WPF 应用程序的全局实例。该类提供了一个 `Run()` 方法（用于启动应用程序），以及一系列你可以处理的事件，以便与应用程序的生命周期进行交互（例如 `Startup` 和 `Exit`）。表 25-5 详细列出了一些关键属性。

**表 25-5.** Application 类型的关键属性

| 属性 | 含义 |
| --- | --- |
| `Current` | 此静态属性允许你从代码中的任何位置访问正在运行的 `Application` 对象。当窗口或对话框需要访问创建它的 `Application` 对象时（通常是为了访问应用程序范围的变量和功能），这会很有帮助。 |
| `MainWindow` | 此属性允许你以编程方式获取或设置应用程序的主窗口。 |
| `Properties` | 此属性允许你建立和获取可在 WPF 应用程序（窗口、对话框等）的所有方面访问的数据。 |
| `StartupUri` | 此属性获取或设置一个 URI，该 URI 指定应用程序启动时要自动打开的窗口或页面。 |
| `Windows` | 此属性返回一个 `WindowCollection` 类型，该类型提供对从创建 `Application` 对象的线程创建的每个窗口的访问。当你想要遍历应用程序的每个打开的窗口并更改其状态（例如最小化所有窗口）时，这会很有帮助。 |

## 构造 Application 类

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

在 `Startup` 处理程序中，你通常会处理任何传入的命令行参数并启动程序的主窗口。正如你所料，`Exit` 处理程序是你编写程序所需的任何关闭逻辑的地方（例如，保存用户偏好设置、写入 Windows 注册表）。

> **注意** WPF 应用程序的 `Main()` 方法必须使用 `[STAThread]` 属性进行标记，这可以确保你的应用程序使用的任何旧版 COM 对象都是线程安全的。如果你没有以这种方式注解 `Main()`，将会遇到运行时异常。即使 C# 9.0 引入了顶级语句，你仍然希望在 WPF 应用程序中使用更传统的 `Main()` 方法。实际上，`Main()` 方法是为你自动生成的。