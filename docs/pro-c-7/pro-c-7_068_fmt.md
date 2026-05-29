# WPF 类型层次结构与 XAML 语法

## WPF 类型的常见属性
`Cursor` – 获取或设置与派生类型关联的鼠标光标。
`HorizontalAlignment`、`VerticalAlignment` – 获取或设置类型在容器（如面板或列表框）中的定位方式。
`Name` – 允许你为类型指定一个名称，以便在代码文件中访问其功能。
`Resources` – 提供对类型定义的任何资源的访问权限（有关 WPF 资源系统的详细说明，请参见第 29 章）。
`ToolTip` – 获取或设置与派生类型关联的工具提示。

## `System.Windows.UIElement` 的作用
在 `Window` 的继承链中，`UIElement` 基类提供的功能最为丰富。`UIElement` 的主要任务是为派生类型提供大量事件，使其能够接收焦点并处理输入请求。例如，该类提供了许多事件来处理拖放操作、鼠标移动、键盘输入以及触笔输入（适用于 Pocket PC 和 Tablet PC）。
第 25 章将深入探讨 WPF 事件模型；不过，许多核心事件看起来会相当熟悉（如 `MouseMove`、`KeyUp`、`MouseDown`、`MouseEnter`、`MouseLeave` 等）。除了定义数十个事件外，该父类还提供了许多属性来处理控件焦点、启用状态、可见性和命中测试逻辑，如表 24-8 所示。

### 表 24-8. `UIElement` 类型的关键成员
| 成员 | 含义 |
| --- | --- |
| `Focusable`、`IsFocused` | 这些属性允许你在给定的派生类型上设置焦点。 |
| `IsEnabled` | 此属性允许你控制给定的派生类型是启用还是禁用。 |
| `IsMouseDirectlyOver`、`IsMouseOver` | 这些属性提供了一种执行命中测试逻辑的简单方法。 |
| `IsVisible`、`Visibility` | 这些属性允许你处理派生类型的可见性设置。 |
| `RenderTransform` | 此属性允许你建立一个用于渲染派生类型的变换。 |

## `System.Windows.Media.Visual` 的作用
`Visual` 类类型在 WPF 中提供核心渲染支持，包括图形数据的命中测试、坐标变换和边界框计算。实际上，`Visual` 类与底层 DirectX 子系统交互，以在屏幕上实际绘制数据。正如你将在第 26 章中了解到的，WPF 提供了三种可能的渲染图形数据的方式，每种方式在功能和性能上都有所不同。使用 `Visual` 类型（及其子类型，如 `DrawingVisual`）是渲染图形数据最轻量级的方式，但它也需要编写最多的手动代码来处理所有必需的服务。同样，更多细节将在第 28 章中介绍。

## `System.Windows.DependencyObject` 的作用
WPF 支持一种特定风格的 .NET 属性，称为依赖属性。简单来说，这种属性风格提供了额外的代码，使属性能够响应多种 WPF 技术，如样式、数据绑定、动画等。要使类型支持这种新的属性方案，它需要从 `DependencyObject` 基类派生。虽然依赖属性是 WPF 开发的一个关键方面，但很多时候它们的细节对用户是隐藏的。第 25 章将进一步深入探讨依赖属性的细节。

## `System.Windows.Threading.DispatcherObject` 的作用
`Window` 类型的最后一个基类（除了 `System.Object`，我认为在本书的这个阶段无需进一步解释）是 `DispatcherObject`。该类型提供了一个值得关注的属性 `Dispatcher`，它返回关联的 `System.Windows.Threading.Dispatcher` 对象。`Dispatcher` 类是 WPF 应用程序事件队列的入口点，并提供了处理并发和线程的基本构造。

## 理解 WPF XAML 的语法
生产级的 WPF 应用程序通常会使用专用工具来生成必要的 XAML。尽管这些工具非常有用，但了解 XAML 标记的整体结构仍然是一个好主意。为了帮助你学习，请允许我介绍一个流行（且免费）的工具，它可以让你轻松地试验 XAML。

### 介绍 Kaxaml
当你初次学习 XAML 语法时，使用一个名为 Kaxaml 的免费工具会很有帮助。你可以从可下载文件中的 Kaxaml 目录获取这个流行的 XAML 编辑器/解析器。
**注意：** 在本书的多个版本中，我都引导用户访问 [`www.kaxaml.com`](http://www.kaxaml.com)，但不幸的是，该网站已停止运营。我在本书的可下载材料中提供了一个 `.msi` 包的副本，并且我还将该仓库分支到了我的个人 GitHub 账户（[`www.github.com/skimedic/kaxaml`](http://www.github.com/skimedic/kaxaml)），以确保它能继续存在。非常感谢 Kaxaml 的开发者；这是一个很棒的工具，帮助了无数开发者学习 XAML。
Kaxaml 的实用之处在于它完全不了解 C# 源代码、事件处理程序或实现逻辑。与使用完整的 Visual Studio WPF 项目模板相比，它是测试 XAML 片段更直接的方式。此外，Kaxaml 还集成了许多工具，例如颜色选择器、XAML 片段管理器，甚至还有一个“XAML 清理器”选项，可以根据你的设置格式化 XAML。当你首次打开 Kaxaml 时，你会看到一个 `<Page>` 控件的简单标记，如下所示：
```
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Grid>
    </Grid>
</Page>
```
与 `Window` 类似，`Page` 包含各种布局管理器和控件。但是，与 `Window` 不同，`Page` 对象不能作为独立实体运行。相反，它们必须放置在合适的宿主中，例如 `NavigationWindow` 或 `Frame`。好消息是，你可以在 `<Page>` 或 `<Window>` 作用域内键入相同的标记。
**注意：** 如果你将 Kaxaml 标记窗口中的 `<Page>` 和 `</Page>` 元素更改为 `<Window>` 和 `</Window>`，则可以按 F5 键在屏幕上加载一个新窗口。
作为初步测试，请在工具底部的 XAML 窗格中输入以下标记：
```
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel>
        <Label Content="The XAML Editor is Great!" />
    </StackPanel>
</Page>
```
你现在应该会在 Kaxaml 编辑器的上部看到你的页面渲染效果（见图 24-2）。
![A340876_8_En_24_Fig2_HTML.jpg](img/A340876_8_En_24_Fig2_HTML.jpg)
**图 24-2.** Kaxaml 是一个用于学习 XAML 语法的实用（且免费）工具
在使用 Kaxaml 时，请记住，该工具不允许你编写任何需要代码编译的标记（但是，允许使用 `x:Name`）。这包括定义 `x:Class` 属性（用于指定代码文件）、在标记中输入事件处理程序名称，或使用任何也需要代码编译的 XAML 关键字（例如 `FieldModifier` 或 `ClassModifier`）。任何此类尝试都将导致标记错误。

### XAML XML 命名空间和 XAML “关键字”
WPF XAML 文档的根元素（例如 `<Window>`、`<Page>`、`<UserControl>` 或 `<Application>` 定义）几乎总是会引用以下两个预定义的 XML 命名空间：
第一个 XML 命名空间 [`http://schemas.microsoft.com/winfx/2006/xaml/presentation`](http://schemas.microsoft.com/winfx/2006/xaml/presentation) 将大量 WPF .NET 命名空间映射到当前 `*.xaml` 文件使用（包括 `System.Windows`、`System.Windows.Controls`、`System.Windows.Data`、`System.Windows.Ink`、`System.Windows.Media`、`System.Windows.Navigation` 等）。

## WPF 中的 XML 命名空间与 XAML 关键字

这种一对多的映射实际上是通过程序集级别的 `[XmlnsDefinition]` 属性硬编码在 WPF 程序集（`WindowsBase.dll`、`PresentationCore.dll` 和 `PresentationFramework.dll`）中的。例如，如果你打开 Visual Studio 对象浏览器并选择 `PresentationCore.dll` 程序集，你将看到如下条目，它本质上导入了 `System.Windows`：

```
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml/presentation",
"System.Windows")]
```

第二个 XML 命名空间 [`http://schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) 用于包含 XAML 特定的“关键字”（暂且这么称呼），以及包含 `System.Windows.Markup` 命名空间，如下所示：

```
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml",
"System.Windows.Markup")]
```

任何格式良好的 XML 文档（记住，XAML 是一种基于 XML 的语法）的一条规则是，根元素将其中一个 XML 命名空间指定为主命名空间，该命名空间通常包含最常用的项。如果根元素需要包含额外的辅助命名空间（如此处所示），则必须使用唯一的标记前缀来定义它们（以解决任何可能的名称冲突）。按照惯例，前缀通常为 `x`；但是，这可以是任何你需要的唯一标记，例如 `XamlSpecificStuff`。

定义冗长的 XML 命名空间前缀的明显缺点是，每次你的 XAML 文件需要引用此 XAML 中心命名空间中定义的某个项时，你都必须输入 `XamlSpecificStuff`。鉴于 `XamlSpecificStuff` 需要额外的多次击键，还是坚持使用 `x` 吧。

无论如何，除了 `x:Name`、`x:Class` 和 `x:Code` 关键字之外，[`http://schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) XML 命名空间还提供了对其他 XAML 关键字的访问，其中最常用的如下表 24-9 所示。

**表 24-9. XAML 关键字**

| XAML 关键字 | 含义 |
| :--- | :--- |
| `x:Array` | 在 XAML 中表示 .NET 数组类型。 |
| `x:ClassModifier` | 允许你定义由 `Class` 关键字指定的 C# 类的可见性（`internal` 或 `public`）。 |
| `x:FieldModifier` | 允许你为根元素的任何命名子元素（例如，`<Window>` 元素内的 `<Button>`）定义类型成员的可见性（`internal`、`public`、`private` 或 `protected`）。命名元素是使用 `Name` XAML 关键字定义的。 |
| `x:Key` | 允许你为将要放入字典元素的 XAML 项建立键值。 |
| `x:Name` | 允许你指定给定 XAML 元素生成的 C# 名称。 |
| `x:Null` | 表示 `null` 引用。 |
| `x:Static` | 允许你引用类型的静态成员。 |
| `x:Type` | 相当于 C# `typeof` 运算符的 XAML 版本（它将根据提供的名称生成一个 `System.Type`）。 |
| `x:TypeArguments` | 允许你将元素建立为具有特定类型参数的泛型类型（例如，`List<int>` 与 `List<bool>`）。 |

除了这两个必要的 XML 命名空间声明之外，有时还需要在 XAML 文档的根元素中定义额外的标记前缀。当你需要在 XAML 中描述外部程序集中定义的 .NET 类时，通常需要这样做。

例如，假设你构建了几个自定义 WPF 控件，并将它们打包到一个名为 `MyControls.dll` 的库中。现在，如果你想创建一个使用这些控件的新 `Window`，你可以使用 `clr-namespace` 和 `assembly` 标记建立一个映射到你的库的自定义 XML 命名空间。以下是一些示例标记，它创建了一个名为 `myCtrls` 的标记前缀，可用于访问你的库中的控件：

`clr-namespace` 标记被分配了程序集中 .NET 命名空间的名称，而 `assembly` 标记被设置为外部 `*.dll` 程序集的友好名称。你可以对任何你想在标记中操作的外部 .NET 库使用此语法。虽然目前没有必要，但未来的章节将要求你定义自定义 XML 命名空间声明来描述标记中的类型。

**注意**

如果你需要在标记中定义一个属于当前程序集但位于不同 .NET 命名空间中的类，你的 `xmlns` 标记前缀的定义不带 `assembly=` 属性，如下所示：

### 控制类和成员变量的可见性

你将在后续章节中看到许多这些关键字的实际应用；然而，作为一个简单的例子，请考虑以下 XAML `<Window>` 定义，它使用了 `ClassModifier` 和 `FieldModifier` 关键字，以及 `x:Name` 和 `x:Class`（请记住，`kaxaml.exe` 不允许你使用任何涉及代码编译的 XAML 关键字，例如 `x:Code`、`x:FieldModifier` 或 `x:ClassModifier`）：

默认情况下，所有 C#/XAML 类型定义都是 `public` 的，而成员默认为 `internal`。但是，根据你的 XAML 定义，生成的自动文件包含一个 `internal` 类类型，其中包含一个 `public` 的 `Button` 变量。

```
internal partial class MainWindow : System.Windows.Window,
System.Windows.Markup.IComponentConnector
{
public System.Windows.Controls.Button myButton;
...
}
```

### XAML 元素、属性和类型转换器

在确定了根元素和所需的 XML 命名空间后，下一步就是为根元素填充子元素。在真实的 WPF 应用程序中，子元素通常是一个布局管理器（例如 `Grid` 或 `StackPanel`），它本身又包含任意数量的、用于描述用户界面的其他 UI 元素。下一章将详细讨论这些布局管理器，因此目前只需假设你的 `<Window>` 类型包含一个单独的 `Button` 元素。

正如你在本章中已经看到的，XAML 元素映射到给定 .NET 命名空间中的类或结构类型，而开始元素标签中的属性则映射到该类型的属性或事件。为了说明这一点，请在 Kaxaml 中输入以下 `<Button>` 定义：

请注意，分配给每个属性的值都被捕获为简单的文本值。这看起来像是数据类型的完全不匹配，因为如果你要用 C# 代码创建这个 `Button`，你不会将字符串对象分配给这些属性，而是会使用特定的数据类型。例如，以下是用代码编写的同一个按钮：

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

事实证明，WPF 附带了许多类型转换器类，它们用于将简单的文本值转换为正确的底层数据类型。这个过程是透明（且自动）发生的。

虽然这很好，但很多时候你需要为 XAML 属性分配一个更复杂的值，而该值无法用简单的字符串表示。例如，假设你想构建一个自定义画刷来设置 `Button` 的 `Background` 属性。如果你在代码中构建画刷，这非常简单，如下所示：

# XAML 属性语法详解

你如何将复杂的画刷表示为字符串呢？嗯，你做不到！幸运的是，XAML 提供了一种特殊的语法，可以在需要为属性分配复杂对象值时使用，这种语法称为属性元素语法。

## 属性元素语法

属性元素语法允许你将复杂对象分配给属性。以下是一个 `Button` 的 XAML 描述，它使用 `LinearGradientBrush` 来设置其 `Background` 属性：

```xml
<Button>
    <Button.Background>
        <LinearGradientBrush>
            ...
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

请注意，在 `<Button>` 和 `</Button>` 标签的范围内，你定义了一个名为 `<Button.Background>` 的子范围。在此范围内，你定义了一个自定义的 `<LinearGradientBrush>`。（不必担心画刷的确切代码；你将在第 28 章学习 WPF 图形）。

一般来说，任何属性都可以使用属性元素语法来设置，该语法始终遵循以下模式：

```xml
<ParentClass.PropertyName>
    <ChildClass />
</ParentClass.PropertyName>
```

虽然任何属性都可以使用此语法设置，但如果你能将值捕获为简单的字符串，则可以节省打字时间。例如，以下是一种更冗长的方式来设置 `Button` 的 `Width`：

```xml
<Button>
    <Button.Width>
        100
    </Button.Width>
</Button>
```

## 附加属性

除了属性元素语法之外，XAML 还定义了一种用于设置附加属性值的特殊语法。本质上，附加属性允许子元素为实际定义在父元素中的属性设置值。其通用模板如下所示：

```xml
<ParentClass.ChildClass PropertyName="value" />
```

附加属性语法最常见的用途是在 WPF 布局管理器类（`Grid`、`DockPanel` 等）中定位 UI 元素。下一章将详细讨论这些面板；现在，请在 Kaxaml 中输入以下内容：

```xml
<Canvas>
    <Ellipse Width="100" Height="50" Canvas.Left="20" Canvas.Top="10" Fill="Blue" />
</Canvas>
```

在这里，你定义了一个包含 `Ellipse` 的 `Canvas` 布局管理器。请注意，`Ellipse` 能够使用附加属性语法通知其父元素（`Canvas`）其顶部/左侧位置。

关于附加属性，有几点需要注意。首先，这不是一种可以应用于任何父元素任何属性的通用语法。例如，以下 XAML 无法解析，会报错：

```xml
<Button Canvas.Left="20" />
```

实际上，附加属性是 WPF 特定概念（称为依赖属性）的一种特殊形式。除非属性是以特定方式实现的，否则你不能使用附加属性语法来设置其值。你将在第 25 章详细探讨依赖属性。

**注意：** Kaxaml 和 Visual Studio 都具有 IntelliSense 功能，它会显示给定元素可以设置的有效附加属性。