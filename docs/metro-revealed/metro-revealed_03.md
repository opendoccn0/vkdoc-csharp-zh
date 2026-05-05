# 第 1 章 ■ 入门指南

如果您之前使用过 XAML，就会认出 `Grid` 控件。Metro UI 控件的工作方式通常与 WPF 或 Silverlight 中的控件相同，但数量更少，并且一些高级布局和数据绑定功能不可用。我将在第 2 章开始构建示例项目时创建更有用的页面布局。如果您有 XAML 经验，`BlankPage.xaml` 的代码隐藏文件也会让您感到熟悉，如清单 1-5 所示。

**T**

■ **ip** 暂时不必担心 XAML 和代码隐藏文件；我将在本章后面快速概述它们。

***清单 1-5.*** `BlankPage.xaml.cs` 文件的内容

```csharp
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Navigation;

namespace MetroGrocer {
    public sealed partial class BlankPage : Page {
        public BlankPage() {
            this.InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e) {
        }
    }
}
```

#### 探索 StandardStyles.xaml 文件

`Common` 文件夹包含 Visual Studio 项目模板使用的文件。我在此文件夹中唯一关心的文件是 `StandardStyles.xaml`，它是 `App.xaml` 文件中引用的资源字典文件（如清单 1-2 所示）。`StandardStyles.xaml` 文件包含一些样式和模板，使创建具有与更广泛 Metro 外观和感觉一致的应用变得更加容易。我不会列出完整文件，因为它内容很多，但清单 1-6 展示了一个与文本相关的样式示例。

***清单 1-6.*** `StandardStyles.xaml` 文件中的样式

```xml
…
<Style x:Key="HeaderTextStyle" TargetType="TextBlock"
       BasedOn="{StaticResource BaselineTextStyle}">
    <Setter Property="FontSize" Value="56"/>
    <Setter Property="FontWeight" Value="Light"/>
    <Setter Property="LineHeight" Value="40"/>
    <Setter Property="RenderTransform">
        <Setter.Value>
            <TranslateTransform X="-2" Y="8"/>
        </Setter.Value>
    </Setter>
</Style>
…
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 1 章 ■ 入门指南

■ **注意** 不要编辑 `Common` 文件夹中的文件。我将在第 2 章后面向您展示如何创建和引用自定义资源字典。

#### 探索 Package.appxmanifest 文件

最后值得一提的文件是应用程序清单，称为 `Package.appxmanifest`。这是一个 XML 文件，向 Windows 运行时提供有关您的 Metro 应用的信息。您可以将其作为原始 XML 编辑，但 Visual Studio 提供了一个不错的基于属性的编辑器来代替。我将在后面的章节中回到这个文件来配置一些应用程序设置。

### 极其简短的 XAML 概述

如果您之前没有使用过 XAML，请不要担心。创建 Metro 应用的学习曲线会更陡峭，但您的优势在于不会期望 Metro 中不可用的其他 XAML 应用程序类型的特性。

XAML 的核心是以声明方式（而不是通过代码）创建用户界面。因此，如果我想向项目中添加几个按钮控件，我会在 XAML 文件中添加一些标记，如清单 1-7 所示。

***清单 1-7.*** 向 XAML 文档添加控件

```xml
<Page
    x:Class="MetroGrocer.BlankPage"
    mc:Ignorable="d">
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">
            <Button x:Name="FirstButton" HorizontalAlignment="Center"
                    Click="ButtonClick">Click Me!</Button>
            <Button Style="{StaticResource TextButtonStyle}"
                    HorizontalAlignment="Center"
                    Click="ButtonClick">Or Click Me!</Button>
        </StackPanel>
    </Grid>
</Page>
```

XAML 元素中的标签名称指定将添加到布局中的控件。我向项目添加了一个 `StackPanel` 和两个 `Button` 控件。`StackPanel` 是一个简单的容器，有助于为布局增加结构；它将其子控件沿水平或垂直线（*堆叠*）定位。`Button` 控件正如您所期望的那样：一个在用户单击时发出事件的按钮。

XML 的层次结构被转换为 UI 控件的层次结构。通过将 `Button` 元素放置在 `StackPanel` 内部，我指定了 `StackPanel` 负责 `Button` 元素的布局。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 6](img/index-13_1.png)

第 1 章 ■ 入门指南

### 使用 Visual Studio 设计界面

您可以在 Metro 项目中完全用 C# 完成所有工作，而根本不使用 XAML。但是有一些令人信服的理由来采用 XAML。主要优势在于 Visual Studio 中对 XAML 的设计支持相当不错，并且在大多数情况下会实时显示对 XAML 文件所做的更改的效果。如图 1-4 所示，Visual Studio 在其 XAML 设计界面上反映了添加 `StackPanel` 和 `Button` 元素的效果。这与运行应用程序不同，但它是一个大致忠实的呈现；这对于在 C# 中创建的界面是不可用的。

***图 1-4.** Visual Studio 在其设计界面上反映 XAML 文件的内容*

尽管 XAML 往往很冗长，但 Visual Studio 做了很多工作来简化其创建和编辑；它有一些出色的自动完成功能，可以为标签名称、属性和值提供建议。您也可以通过将控件从工具箱直接拖到设计界面上，然后使用“属性”窗口进行配置来设计界面。如果这两种方法都不适合您，Visual Studio 附带的 Blend 测试版（作为 Visual Studio 安装的一部分已安装在您的计算机上）支持为 Metro 应用创建 XAML。我倾向于直接在代码编辑器中编写 XAML，但话说回来，我是一个守旧的老派程序员，从未真正信任过可视化的设计工具，尽管它们近年已经变得相当不错。您可能不那么守旧，您应该尝试不同风格的 UI 开发，看看哪种适合您。就本书而言，我将直接向您展示对 XAML 的更改。

### 在 XAML 中配置控件

通过在相应的 XAML 元素上设置属性来配置 Metro UI 控件。例如，我希望 `StackPanel` 将其子控件居中。为此，我为 `HorizontalAlignment` 和 `VerticalAlignment` 属性设置值，如下所示：

`<StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">`

#### 应用样式

属性也用于将样式应用于 UI 控件。例如，我应用了 Microsoft 在 `StandardStyles.xaml` 文件中定义的 `TextButtonStyle`：

`<Button Style="{StaticResource TextButtonStyle}" HorizontalAlignment="Center" Click="ButtonClick">Or Click Me!</Button>`

在 XAML 中有不同的定义和引用样式的方法。我使用了 `StaticResource` 来指定我想要的样式，但也有选项可以从各种来源获取样式信息。在本书中，我将尽量保持简单，尽可能坚持基础，重点关注 Metro 应用特有的特性。

#### 指定事件处理程序

要为事件指定处理方法，只需使用与所需事件对应的元素属性，如下所示：

`<Button x:Name="FirstButton" HorizontalAlignment="Center" Click="ButtonClick">Click Me!</Button>`

我已指定单击事件（当用户单击按钮时触发）将由 `ButtonClick` 方法处理。当您应用事件属性时，Visual Studio 会为您提供创建事件处理程序方法的选项；我将在下一节向您展示这种关系的另一面。

### 在代码中配置控件


