# XAML 语法学习工具与概念

初次学习 XAML 语法时，使用名为 `Kaxaml` 的免费工具会很有帮助。你可以从 [`github.com/punker76/kaxaml`](https://github.com/punker76/kaxaml) 获取这款广受欢迎的 XAML 编辑器/解析器。

**注意** 在本书的多个版本中，我曾引导读者访问 [www.kaxaml.com](http://www.kaxaml.com)，但遗憾的是该网站已停止运营。[Jan Karger](https://github.com/punker76) 复刻了旧代码并进行了改进。你可以在 GitHub 上找到他维护的工具版本：[`github.com/punker76/kaxaml/releases`](https://github.com/punker76/kaxaml/releases)。在此向 Kaxaml 的原始开发者以及 Jan 为延续其生命所做的贡献致以崇高敬意与感谢；这是一款出色的工具，已帮助无数开发者学习 XAML。

`Kaxaml` 的实用之处在于它完全不涉及 C# 源代码、事件处理程序或实现逻辑。相比使用完整的 Visual Studio WPF 项目模板，它是测试 XAML 代码片段更直接的方式。此外，`Kaxaml` 还集成了多种工具，例如颜色选择器、XAML 片段管理器，甚至还有可根据你的设置格式化 XAML 的“XAML 清理器”选项。首次打开 `Kaxaml` 时，你会看到 `<Page>` 控件的简单标记，如下所示：

```
<Page>
    <Grid>
    </Grid>
</Page>
```

与 `Window` 类似，`Page` 包含各种布局管理器和控件。但与 `Window` 不同的是，`Page` 对象不能作为独立实体运行，而必须放置在合适的宿主中，例如 `NavigationWindow` 或 `Frame`。好消息是，你可以在 `<Page>` 或 `<Window>` 作用域内输入完全相同的标记。

![第 25 章 - 介绍 Windows Presentation Foundation 和 XAML](img/index-1151_1.jpg)

**注意** 如果在 `Kaxaml` 标记窗口中将 `<Page>` 和 `</Page>` 元素改为 `<Window>` 和 `</Window>`，则可以按 `F5` 键在屏幕上加载一个新窗口。

作为初步测试，请在工具底部的 XAML 窗格中输入以下标记：

```
<Page>
    <Grid>
        <!-- 一个包含自定义内容的按钮 -->
        <Button Height="100" Width="100">
            <Ellipse Fill="Green" Height="50" Width="50"/>
        </Button>
    </Grid>
</Page>
```

现在你应该能在 `Kaxaml` 编辑器的上半部分看到页面渲染效果（见图 25-2）。

**图 25-2.** Kaxaml 是一款用于学习 XAML 语法的实用（且免费）工具

使用 `Kaxaml` 时请记住，该工具不允许编写任何需要代码编译的标记（但允许使用 `x:Name`）。这包括定义 `x:Class` 属性（用于指定代码文件）、在标记中输入事件处理程序名称，或使用任何同样需要代码编译的 XAML 关键字（例如 `FieldModifier` 或 `ClassModifier`）。任何此类尝试都将导致标记错误。

## XAML XML 命名空间与 XAML“关键字”

WPF XAML 文档的根元素（例如 `<Window>`、`<Page>`、`<UserControl>` 或 `<Application>` 定义）几乎总是会引用以下两个预定义的 XML 命名空间：

```
<Page>
    <Grid>
    </Grid>
</Page>
```

第一个 XML 命名空间 [`schemas.microsoft.com/winfx/2006/xaml/presentation`](http://schemas.microsoft.com/winfx/2006/xaml/presentation) 将大量 WPF .NET 命名空间映射到当前 `*.xaml` 文件中使用（`System.Windows`、`System.Windows.Controls`、`System.Windows.Data`、`System.Windows.Ink`、`System.Windows.Media`、`System.Windows.Navigation` 等）。

这种一对多的映射关系是通过程序集级别的 `[XmlnsDefinition]` 属性硬编码在 WPF 程序集（`WindowsBase.dll`、`PresentationCore.dll` 和 `PresentationFramework.dll`）中的。例如，如果你打开 Visual Studio 对象浏览器并选择 `PresentationCore.dll` 程序集，你会看到类似以下的条目，它本质上导入了 `System.Windows`：

```
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml/presentation",
                           "System.Windows")]
```

第二个 XML 命名空间 [`schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) 用于包含 XAML 特定的“关键字”（暂且这么称呼），以及引入 `System.Windows.Markup` 命名空间，如下所示：

```
[assembly: XmlnsDefinition("http://schemas.microsoft.com/winfx/2006/xaml",
                           "System.Windows.Markup")]
```

任何格式良好的 XML 文档（请记住，XAML 是一种基于 XML 的语法）都有一条规则：开头的根元素必须指定一个 XML 命名空间作为*主命名空间*，即包含最常见项的命名空间。如果根元素需要包含额外的辅助命名空间（如此处所示），则必须使用唯一的标记前缀来定义它们（以解决任何可能的名称冲突）。按照惯例，前缀通常为 `x`；但也可以是任何你需要的唯一标记，例如 `XamlSpecificStuff`。

```
<Page>
    <Grid>
        <!-- 一个包含自定义内容的按钮 -->
        <Button XamlSpecificStuff:Name="button1" Height="100" Width="100">
            <Ellipse Fill="Green" Height="50" Width="50"/>
        </Button>
    </Grid>
</Page>
```

定义冗长的 XML 命名空间前缀的明显缺点是，每次 XAML 文件需要引用此 XAML 核心命名空间中定义的项时，你都必须输入 `XamlSpecificStuff`。鉴于 `XamlSpecificStuff` 需要额外输入很多字符，还是坚持使用 `x` 吧。

无论如何，除了 `x:Name`、`x:Class` 和 `x:Code` 关键字之外，[`schemas.microsoft.com/winfx/2006/xaml`](http://schemas.microsoft.com/winfx/2006/xaml) XML 命名空间还提供了对其他 XAML 关键字的访问，其中最常用的如表 25-9 所示。

### 表 25-9. XAML 关键字

| XAML 关键字 | 含义 |
|---|---|
| `x:Array` | 在 XAML 中表示 .NET 数组类型。 |
| `x:ClassModifier` | 允许你定义由 `Class` 关键字表示的 C# 类的可见性（`internal` 或 `public`）。 |
| `x:FieldModifier` | 允许你为根元素的任何命名子元素（例如 `<Window>` 元素内的 `<Button>`）定义类型成员的可见性（`internal`、`public`、`private` 或 `protected`）。*命名元素* 使用 `Name` XAML 关键字定义。 |
| `x:Key` | 允许你为将要放入字典元素的 XAML 项建立键值。 |
| `x:Name` | 允许你指定给定 XAML 元素生成的 C# 名称。 |
| `x:Null` | 表示空引用。 |
| `x:Static` | 允许你引用类型的静态成员。 |
| `x:Type` | 相当于 C# `typeof` 运算符的 XAML 版本（它将根据提供的名称生成 `System.Type`）。 |
| `x:TypeArguments` | 允许你将元素建立为具有特定类型参数的泛型类型（例如 `List<int>` 与 `List<bool>`）。 |

除了这两个必要的 XML 命名空间声明之外，有时还需要在 XAML 文档的起始元素中定义额外的标记前缀。当你需要在 XAML 中描述外部程序集中定义的 .NET 类时，通常需要这样做。

例如，假设你构建了几个自定义 WPF 控件，并将它们打包到名为 `MyControls.dll` 的库中。现在，如果你想创建一个使用这些控件的新 `Window`，你可以使用 `clr-namespace` 和 `assembly` 标记建立一个映射到你的库的自定义 XML 命名空间。以下是一些示例标记，它创建了一个名为 `myCtrls` 的标记前缀，可用于访问库中的控件：

```xml
<Window x:Class="WpfApplication1.MainWindow"
        Title="MainWindow" Height="350" Width="525">
  <Grid>
    <myCtrls:MyCustomControl />
  </Grid>
</Window>
```

`clr-namespace` 标记被赋值为程序集中 .NET 命名空间的名称，而 `assembly` 标记被赋值为程序集文件的名称（不带扩展名）。

`assembly token` 被设置为外部 `*.dll` 程序集的友好名称。你可以对任何希望在标记中操作的外部 .NET 库使用此语法。虽然目前没有必要这样做，但未来的章节将要求你定义自定义 XML 命名空间声明，以在标记中描述类型。

**注意**：如果你需要在标记中定义一个属于当前程序集但位于不同 .NET 命名空间中的类，你的 `xmlns` 标签前缀应省略 `assembly=` 属性，如下所示：

### 控制类与成员变量可见性

你将在后续章节中看到这些关键字的实际应用；不过，通过一个简单示例，考虑以下 XAML `<Window>` 定义，它使用了 `ClassModifier` 和 `FieldModifier` 关键字，以及 `x:Name` 和 `x:Class`（请记住，`kaxaml.exe` 不允许你使用任何涉及代码编译的 XAML 关键字，例如 `x:Code`、`x:FieldModifier` 或 `x:ClassModifier`）：

```xml
<!-- This class will now be declared internal in the *.g.cs file -->
<Window x:Class="MyWPFApp.MainWindow" x:ClassModifier ="internal"
>
<!-- This button will be public in the *.g.cs file -->
<Button x:Name ="myButton" x:FieldModifier ="public" Content = "OK"/>
</Window>
```

默认情况下，所有 C#/XAML 类型定义都是 `public` 的，而成员默认为 `internal`。然而，基于你的 XAML 定义，生成的自动文件包含一个 `internal` 类类型，其中包含一个 `public` 的 `Button` 变量。

```csharp
internal partial class MainWindow :
System.Windows.Window,
System.Windows.Markup.IComponentConnector
{
public System.Windows.Controls.Button myButton;
...
}
```

## 第 25 章 ■ 介绍 Windows Presentation Foundation 和 XAML

### XAML 元素、XAML 属性和类型转换器

在建立了根元素和任何必需的 XML 命名空间之后，你的下一个任务是使用*子元素*填充根元素。在真实的 WPF 应用程序中，子元素将是一个布局管理器（例如 `Grid` 或 `StackPanel`），它依次包含任意数量的描述用户界面的附加 UI 元素。下一章将详细讨论这些布局管理器，因此现在只需假设你的 `<Window>` 类型将包含一个单独的 `Button` 元素。

正如你在本章中已经看到的，XAML*元素*映射到给定 .NET 命名空间中的类或结构类型，而开始元素标签中的*属性*映射到该类型的属性或事件。为了说明这一点，请在 Kaxaml 中输入以下 `<Button>` 定义：

```xml
<Page
>
<Grid>
<!-- Configure the look and feel of a Button -->
<Button Height="50" Width="100" Content="OK!"
FontSize="20" Background="Green" Foreground="Yellow"/>
</Grid>
</Page>
```

请注意，分配给每个属性的值已被捕获为简单的文本值。这似乎与数据类型完全不匹配，因为如果你用 C# 代码创建这个 `Button`，你*不会*将字符串对象分配给这些属性，而是会使用特定的数据类型。例如，以下是用代码编写的同一个按钮：

```csharp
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

事实证明，WPF 附带了几个*类型转换器*类，它们将用于将简单的文本值转换为正确的底层数据类型。这个过程是透明（且自动）发生的。

虽然这一切都很好，但很多时候你需要为 XAML 属性分配一个更复杂的值，而该值无法用简单的字符串表示。例如，假设你想构建一个自定义画刷来设置 `Button` 的 `Background` 属性。如果你在代码中构建画刷，这非常简单，如下所示：

```csharp
public void MakeAButton()
{
...
// A fancy brush for the background.
LinearGradientBrush fancyBruch =
new LinearGradientBrush(Colors.DarkGreen, Colors.LightGreen, 45);

myBtn.Background = fancyBruch;

myBtn.Foreground = new SolidColorBrush(Colors.Yellow);
}
```

如何将复杂的画刷表示为字符串？嗯，你做不到！值得庆幸的是，XAML 提供了一种特殊语法，当你需要为属性分配复杂对象的值时可以使用，这种语法称为*属性元素语法*。

#### 理解 XAML 属性元素语法

*属性元素语法*允许你为属性分配复杂对象。以下是一个 `Button` 的 XAML 描述，它使用 `LinearGradientBrush` 来设置其 `Background` 属性：

```xml
<Button Height="50" Width="100" Content="OK!"
        FontSize="20" Foreground="Yellow">
    <Button.Background>
        <LinearGradientBrush>
            <GradientStop Color="DarkGreen" Offset="0"/>
            <GradientStop Color="LightGreen" Offset="1"/>
        </LinearGradientBrush>
    </Button.Background>
</Button>
```

请注意，在 `<Button>` 和 `</Button>` 标签的范围内，你定义了一个名为 `<Button.Background>` 的子范围。在这个范围内，你定义了一个自定义的 `<LinearGradientBrush>`。（不必担心画刷的确切代码；你将在第 [28](https://doi.org/10.1007/978-1-4842-7869-7_28) 章学习 WPF 图形。）任何属性都可以使用属性元素语法来设置，它总是遵循以下模式：

```xml
<DefiningClass>
    <DefiningClass.PropertyOnDefiningClass>
        <!-- 在此处填写属性的值！ -->
    </DefiningClass.PropertyOnDefiningClass>
</DefiningClass>
```

虽然任何属性*都*可以使用这种语法来设置，但如果你能将值表示为简单字符串，则可以节省输入时间。例如，以下是一种更冗长的方式来设置 `Button` 的 `Width` 属性：

```xml
<Button Height="50" Content="OK!"
        FontSize="20" Foreground="Yellow">
    ...
    <Button.Width>
    </Button.Width>
</Button>
```

### 理解 XAML 附加属性

除了属性元素语法之外，XAML 还定义了一种特殊语法，用于设置*附加属性*的值。本质上，附加属性允许子元素设置父元素中定义的属性的值。要遵循的通用模板如下所示：

```
<ParentElement>
    <ChildElement ParentElement.PropertyOnParent = "Value">
</ParentElement>
```

附加属性语法最常见的用途是在 WPF 布局管理器类（`Grid`、`DockPanel`等）中定位 UI 元素。下一章将详细介绍这些面板；现在，请在 Kaxaml 中输入以下内容：

```xml
<Page>
    <Canvas Height="200" Width="200" Background="LightBlue">
        <Ellipse Canvas.Top="40" Canvas.Left="40" Height="20" Width="20" Fill="DarkBlue"/>
    </Canvas>
</Page>
```

在这里，你定义了一个包含`Ellipse`的`Canvas`布局管理器。请注意，`Ellipse`可以使用附加属性语法通知其父元素（`Canvas`）将其左上角定位在何处。

关于附加属性，有几点需要注意。首先也是最重要的一点是，这并不是一种可以应用于*任何*父元素的*任何*属性的通用语法。例如，以下 XAML 在解析时会出现错误：

```xml
<!-- 错误！通过附加属性设置 Canvas 的 Background 属性？ -->
<Canvas Height="200" Width="200">
    <Ellipse Canvas.Background="LightBlue"
             Canvas.Top="40" Canvas.Left="90"
             Height="20" Width="20" Fill="DarkBlue"/>
</Canvas>
```

附加属性是 WPF 特定概念（称为*依赖属性*）的一种特殊形式。除非属性是以特定方式实现的，否则你不能使用附加属性语法来设置其值。你将在第[25](https://doi.org/10.1007/978-1-4842-7869-7_25)章详细探讨依赖属性。

> **注意** Visual Studio 具有 IntelliSense 功能，它会显示给定元素可以设置的有效附加属性。

### 理解 XAML 标记扩展

如前所述，属性值通常使用简单字符串或通过属性元素语法来表示。然而，还有另一种指定 XAML 属性值的方法，即使用*标记扩展*。标记扩展允许 XAML 解析器从专用的外部类获取属性的值。这很有用，因为某些属性值需要执行多条代码语句才能计算出来。

标记扩展提供了一种用新功能干净地扩展 XAML 语法的方法。标记扩展在内部表示为派生自`MarkupExtension`的类。请注意，你永远需要构建自定义标记扩展的可能性微乎其微。然而，一部分 XAML 关键字（例如`x:Array`、`x:Null`、`x:Static`和`x:Type`）实际上是伪装的标记扩展！

标记扩展被包裹在花括号中，如下所示：

```
<Element PropertyToSet = "{MarkUpExtension}"/>
```

为了看到一些标记扩展的实际应用，请在 Kaxaml 中编写以下内容：

```xml
<Page>
    <StackPanel>
        <!-- Static 标记扩展允许我们从类的静态成员获取值 -->
        <Label Content ="{x:Static CorLib:Environment.OSVersion}"/>
        <Label Content ="{x:Static CorLib:Environment.ProcessorCount}"/>

        <!-- Type 标记扩展是 C# typeof 运算符的 XAML 版本 -->
        <Label Content ="{x:Type Button}" />
        <Label Content ="{x:Type CorLib:Boolean}" />

        <!-- 用字符串数组填充 ListBox！ -->
        <ListBox Width="200" Height="50">
            <ListBox.ItemsSource>
                <x:Array Type="CorLib:String">
                    <CorLib:String>Sun Kil Moon</CorLib:String>
                    <CorLib:String>Red House Painters</CorLib:String>
                    <CorLib:String>Besnard Lakes</CorLib:String>
                </x:Array>
            </ListBox.ItemsSource>
        </ListBox>
    </StackPanel>
</Page>
```

首先，请注意`<Page>`定义有一个新的 XML 命名空间声明，它允许你访问`mscorlib.dll`的`System`命名空间。建立了这个 XML 命名空间后，你首先使用`x:Static`标记扩展，并从`System.Environment`类中获取`OSVersion`和`ProcessorCount`的值。

`x:Type`标记扩展允许你访问指定项的元数据描述。在这里，你只是分配了 WPF `Button`和`System.Boolean`类型的完全限定名称。

这个标记中最有趣的部分是`ListBox`。在这里，你将`ItemsSource`属性设置为完全在标记中声明的字符串数组！请注意，`x:Array`标记扩展如何允许你在其范围内指定一组子项：

```xml
<x:Array Type="CorLib:String">
    <CorLib:String>Sun Kil Moon</CorLib:String>
    <CorLib:String>Red House Painters</CorLib:String>
    <CorLib:String>Besnard Lakes</CorLib:String>
</x:Array>
```

> **注意** 前面的 XAML 示例仅用于说明标记扩展的实际应用。正如你将在第[26](https://doi.org/10.1007/978-1-4842-7869-7_26)章中看到的，有更简单的方法来填充`ListBox`控件！

![图 25-3](img/index-1159_1.png)

**图 25-3.** 标记扩展允许你通过专用类的功能来设置值

现在你已经看到了许多示例，展示了 XAML 语法的每个核心方面。你可能同意，XAML 很有趣，因为它允许你以声明方式描述.NET 对象的树。虽然这在配置图形用户界面时非常有用，但请记住，XAML 可以描述*任何*程序集中的*任何*类型，只要它是包含默认构造函数的非抽象类型。

### 使用 Visual Studio 构建 WPF 应用程序

让我们看看 Visual Studio 如何简化 WPF 程序的构建。虽然你可以构建 WPF