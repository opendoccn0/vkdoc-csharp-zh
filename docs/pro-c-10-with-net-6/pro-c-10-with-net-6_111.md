# 枚举 Windows 集合

`Application` 暴露的另一个有趣属性是 `Windows`，它提供了对当前 WPF 应用程序内存中加载的每个窗口所对应集合的访问。当你创建新的 `Window` 对象时，它们会自动添加到 `Application.Windows` 集合中。以下是一个示例方法，它将最小化应用程序的每个窗口（可能是响应最终用户触发的某个键盘手势或菜单选项）：

```
static void MinimizeAllWindows()
{
    foreach (Window wnd in Application.Current.Windows)
    {
        wnd.WindowState = WindowState.Minimized;
    }
}
```

稍后你将构建一些 WPF 应用程序，但在此之前，让我们先了解 `Window` 类型的核心功能，并在此过程中学习一些重要的 WPF 基类。

## Window 类的作用

`System.Windows.Window` 类（位于 `PresentationFramework.dll` 程序集中）表示由 `Application` 派生类拥有的单个窗口，包括主窗口显示的任何对话框。毫不奇怪，`Window` 有一系列父类，每个父类都带来了更多功能。请参考图 25-1，该图显示了通过 Visual Studio 对象浏览器看到的 `System.Windows.Window` 的继承链（以及实现的接口）。

![](img/index-1146_1.jpg)

**图 25-1.** *Window 类的层次结构*

随着你逐步学习本章及后续章节，你将逐渐理解这些基类提供的许多功能。不过，为了吊起你的胃口，以下部分将分解每个基类提供的功能（详细信息请查阅 .NET 6 文档）。

### System.Windows.Controls.ContentControl 的作用

`Window` 的直接父类是 `ContentControl`，它很可能是所有 WPF 类中最吸引人的一个。这个基类为派生类型提供了承载单个*内容*的能力，简单来说，内容指的是通过 `Content` 属性放置在控件表面区域内部的视觉数据。WPF 内容模型使得自定义内容控件的基本外观和感觉变得非常简单。

例如，当你想到一个典型的“按钮”控件时，你往往会认为其内容是一个简单的字符串字面量（确定、取消、中止等）。如果你使用 XAML 来描述一个 WPF 控件，并且要分配给 `Content` 属性的值可以捕获为简单字符串，你可以在元素的开始定义中设置 `Content` 属性，如下所示（此时不必担心确切的标记）：

```
<!-- 在开始元素中设置 Content 值 -->
<Button Height="80" Width="100" Content="确定"/>
```

> **注意：** `Content` 属性也可以在 C# 代码中设置，这允许你在运行时更改控件的内部内容。

然而，内容几乎可以是任何东西。例如，假设你想要一个“按钮”，其内容比简单字符串更有趣，比如自定义图形和一段文本。在 Windows Forms 等其他 UI 框架中，你需要构建一个自定义控件，这可能需要大量代码和一个全新的类来维护。使用 WPF 内容模型，则无需这样做。

当你想要将 `Content` 属性分配给一个无法捕获为简单字符数组的值时，你不能在控件的开始定义中使用属性来分配它。相反，你必须在元素的作用域内*隐式地*定义内容数据。例如，以下 `<Button>` 包含一个 `<StackPanel>` 作为内容，而该面板本身包含一些独特的数据（确切地说是 `<Ellipse>` 和 `<Label>`）：

```
<!-- 使用复杂数据隐式设置 Content 属性 -->
<Button Height="80" Width="100">
    <StackPanel>
        <Ellipse Fill="Red" Width="25" Height="25"/>
    </StackPanel>
</Button>
```



```xml
<Label Content ="OK!"/>
```

```xml
</StackPanel>
```

```xml
</Button>
```

你还可以利用 XAML 的*属性元素语法*来设置复杂内容。请看以下功能等效的 `<Button>` 定义，它使用属性元素语法显式设置了 `Content` 属性（再次提醒，本章后面会详细介绍 XAML，所以现在不必纠结细节）：

```xml
<!-- 使用属性元素语法设置 Content 属性 -->
<Button Height="80" Width="100">
  <Button.Content>
    <StackPanel>
      <Ellipse Fill="Red" Width="25" Height="25"/>
      <Label Content ="OK!"/>
    </StackPanel>
  </Button.Content>
</Button>
```

请注意，并非每个 WPF 元素都派生自 `ContentControl`，因此并非所有控件都支持这种独特的内容模型（不过大多数控件都支持）。此外，一些 WPF 控件对你刚刚了解的基本内容模型做了一些改进。第 [26](https://doi.org/10.1007/978-1-4842-7869-7_26) 章将更详细地探讨 WPF 内容的作用。

## `System.Windows.Controls.Control` 的作用

与 `ContentControl` 不同，所有 WPF 控件都以 `Control` 基类作为公共父类。这个基类提供了许多核心成员，用于实现基本的 UI 功能。例如，`Control` 定义了用于设置控件大小、不透明度、Tab 键顺序逻辑、显示光标、背景色等属性。此外，这个父类还提供了对*模板化服务*的支持。如第 [27](https://doi.org/10.1007/978-1-4842-7869-7_27) 章所述，WPF 控件可以使用模板和样式完全改变其渲染外观的方式。

表 25-6 按相关功能分组，记录了 `Control` 类型的一些关键成员。

**表 25-6.** `Control` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `Background`、`Foreground`、`BorderBrush`、`BorderThickness`、`Padding`、`HorizontalContentAlignment`、`VerticalContentAlignment` | 这些属性允许你设置有关控件如何渲染和定位的基本设置。 |
| `FontFamily`、`FontSize`、`FontStretch`、`FontWeight` | 这些属性控制各种与字体相关的设置。 |
| `IsTabStop`、`TabIndex` | 这些属性用于在窗口上的控件之间建立 Tab 键顺序。 |
| `MouseDoubleClick`、`PreviewMouseDoubleClick` | 这些事件处理双击控件的行为。 |
| `Template` | 此属性允许你获取和设置控件的模板，该模板可用于更改控件的渲染输出。 |

## `System.Windows.FrameworkElement` 的作用

这个基类提供了许多在整个 WPF 框架中使用的成员，例如对情节提要（用于动画）和数据绑定的支持，以及命名成员（通过 `Name` 属性）、获取派生类型定义的任何资源以及设置派生类型的整体尺寸的能力。表 25-7 列出了重点内容。

**表 25-7.** `FrameworkElement` 类型的关键成员

| 成员 | 含义 |
| --- | --- |
| `ActualHeight`、`ActualWidth`、`MaxHeight`、`MaxWidth`、`MinHeight`、`MinWidth`、`Height`、`Width` | 这些属性控制派生类型的大小。 |
| `ContextMenu` | 获取或设置与派生类型关联的弹出菜单。 |
| `Cursor` | 获取或设置与派生类型关联的鼠标光标。 |
| `HorizontalAlignment`、`VerticalAlignment` | 获取或设置类型在容器（如面板或列表框）中的定位方式。 |
| `Name` | 允许你为类型分配名称，以便在代码文件中访问其功能。 |
| `Resources` | 提供对类型定义的任何资源的访问（有关 WPF 资源系统的介绍，请参见第 [29](https://doi.org/10.1007/978-1-4842-7869-7_29) 章）。 |
| `ToolTip` | 获取或设置与派生类型关联的工具提示。 |

## `System.Windows.UIElement` 的作用



##### 排版后的内容

在`Window`继承链的所有类型中，`UIElement`基类提供了最丰富的功能。`UIElement`的关键任务是为派生类型提供大量事件，使其能够接收焦点并处理输入请求。例如，该类提供了许多事件来处理拖放操作、鼠标移动、键盘输入、触笔输入和触摸操作。

第 25 章深入探讨了 WPF 事件模型；然而，许多核心事件看起来会非常熟悉（`MouseMove`、`KeyUp`、`MouseDown`、`MouseEnter`、`MouseLeave`等）。除了定义数十个事件外，这个父类还提供了几个属性来处理控件焦点、启用状态、可见性和命中测试逻辑，如表 25-8 所示。

**表 25-8.** `UIElement`类型的关键成员

| 成员 | 含义 |
|------|------|
| `Focusable`、`IsFocused` | 这些属性允许你在给定的派生类型上设置焦点。 |
| `IsEnabled` | 该属性允许你控制给定的派生类型是启用还是禁用。 |
| `IsMouseDirectlyOver`、`IsMouseOver` | 这些属性提供了一种执行命中测试逻辑的简单方法。 |
| `IsVisible`、`Visibility` | 这些属性允许你处理派生类型的可见性设置。 |
| `RenderTransform` | 该属性允许你建立一个用于渲染派生类型的变换。 |

## `System.Windows.Media.Visual`的作用

`Visual`类类型在 WPF 中提供了核心渲染支持，包括图形数据的命中测试、坐标变换和边界框计算。实际上，`Visual`类与底层 DirectX 子系统交互以在屏幕上绘制数据。正如你将在第 26 章中了解到的，WPF 提供了三种可能的方式来渲染图形数据，每种方式在功能和性能上有所不同。使用`Visual`类型（及其子类，如`DrawingVisual`）提供了最轻量级的渲染图形数据的方式，但也需要最多的人工代码来处理所有必需的服务。更多细节将在第 28 章中介绍。

## `System.Windows.DependencyObject`的作用

WPF 支持一种特定风格的.NET 属性，称为*依赖属性*。简单来说，这种属性样式提供了额外的代码，使属性能够响应多种 WPF 技术，如样式、数据绑定、动画等。要使类型支持这种新的属性方案，它需要从`DependencyObject`基类派生。虽然依赖属性是 WPF 开发的一个关键方面，但很多时候它们的细节对开发者是隐藏的。第 26 章将进一步深入探讨依赖属性的细节。

## `System.Windows.Threading.DispatcherObject`的作用

`Window`类型的最后一个基类（除了`System.Object`，我认为在本书的这个阶段无需进一步解释）是`DispatcherObject`。该类型提供了一个感兴趣的属性`Dispatcher`，它返回关联的`System.Windows.Threading.Dispatcher`对象。`Dispatcher`类是 WPF 应用程序事件队列的入口点，并提供了处理并发和线程的基本构造。`Dispatcher`类已在第 15 章中探讨过。

## 理解 WPF XAML 的语法

生产级别的 WPF 应用程序通常会使用专用工具来生成必要的 XAML。尽管这些工具非常有用，但了解 XAML 标记的整体结构仍然是一个好主意。为了帮助你的学习过程，请允许我介绍一个流行且免费的工具，它允许你轻松地实验 XAML。

### 介绍 Kaxaml



