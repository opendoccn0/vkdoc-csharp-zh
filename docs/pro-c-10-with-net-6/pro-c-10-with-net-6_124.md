# WPF 资源、动画、样式与模板

## 应用程序级资源

`可以加以利用`，但应用程序中的其他窗口却无法使用。要在整个应用程序中共享资源，解决方案是在应用程序级别（而非窗口级别）定义对象资源。Visual Studio 中无法自动完成此操作，因此只需将当前画笔对象从 `<Windows.Resources>` 作用域中剪切出来，并放置到 `App.xaml` 文件的 `<Application.Resources>` 作用域中即可。

现在，应用程序中的任何其他窗口或控件都可以自由使用这个相同的画笔。如果要设置控件的 `Background` 属性，应用程序级资源可供选择，如图 28-5 所示。

***图 28-5.** 应用应用程序级资源*

> **注意：** 将资源放置在应用程序级别并将其分配给控件的属性会冻结该资源，从而阻止在运行时更改值。可以克隆该资源，并且可以更新克隆体。

![](img/index-1281_1.jpg)

## 定义合并资源字典

应用程序级资源通常已经足够好，但它们无助于跨项目重用。在这种情况下，你需要定义所谓的*合并资源字典*。可以将其视为 WPF 资源的类库；它只不过是一个包含资源集合的 XAML 文件。单个项目可以根据需要拥有任意数量的此类文件（一个用于画笔，一个用于动画等），每个文件都可以通过“项目”菜单激活的“添加新项”对话框插入（见图 28-6）。

***图 28-6.** 插入新的合并资源字典*

在新的 `MyBrushes.xaml` 文件中，剪切 `Application.Resources` 作用域中的当前资源，并将它们移动到你的字典中，如下所示：

```xml
<ResourceDictionary xmlns=http://schemas.microsoft.com/winfx/2006/xaml/presentation>
    <RadialGradientBrush x:Key="myBrush">
        <GradientStop Color="#FFC44EC4" Offset="0" />
        <GradientStop Color="#FF829CEB" Offset="1" />
        <GradientStop Color="#FF793879" Offset="0.669" />
    </RadialGradientBrush>
</ResourceDictionary>
```

尽管此资源字典是你的项目的一部分，但所有资源字典都必须合并（通常在应用程序级别）到现有的资源字典中才能使用。为此，请在 `App.xaml` 文件中使用以下格式（请注意，可以通过在 `<ResourceDictionary.MergedDictionaries>` 作用域内添加多个 `<ResourceDictionary>` 元素来合并多个资源字典）：

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="MyBrushes.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

这种方法的问题在于，每个资源文件都必须添加到需要这些资源的每个项目中。共享资源的更好方法是定义一个 .NET 类库以在项目之间共享，接下来你将执行此操作。

## 定义纯资源程序集

构建纯资源程序集的最简单方法是从一个 WPF 用户控件库项目开始。通过 Visual Studio 的 **添加 ➤ 新建项目** 菜单选项，将这样一个项目（命名为 `MyBrushesLibrary`）添加到当前解决方案中，并从 `ObjectResourcesApp` 项目中添加对该项目的项目引用。

现在，从项目中删除 `UserControl1.xaml` 文件。接下来，将 `MyBrushes.xaml` 文件拖放到你的 `MyBrushesLibrary` 项目中，并将其从 `ObjectResourcesApp` 项目中删除。最后，在 `MyBrushesLibrary` 项目中打开 `MyBrushes.xaml`，并将文件中的 `x:local` 命名空间更改为 `clr-namespace:MyBrushesLibrary`。你的 `MyBrushes.xaml` 文件应如下所示：

```xml
<ResourceDictionary>
    <RadialGradientBrush x:Key="myBrush">
        <GradientStop Color="#FFC44EC4" Offset="0" />
        <GradientStop Color="#FF829CEB" Offset="1" />
        <GradientStop Color="#FF793879" Offset="0.669" />
    </RadialGradientBrush>
</ResourceDictionary>
```

编译你的用户控件库项目。现在，将这些二进制资源合并到 `ObjectResourcesApp` 项目的应用程序级资源字典中。然而，这样做需要一些相当奇特的语法，如下所示：

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <!-- 语法为 /程序集名称;Component/程序集中 Xaml 文件名.xaml -->
            <ResourceDictionary Source="/MyBrushesLibrary;Component/MyBrushes.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

首先，请注意此字符串对空格敏感。如果分号或正斜杠周围有多余的空格，将会产生错误。字符串的第一部分是外部库的友好名称（无文件扩展名）。在分号之后，键入单词 `Component`，后跟已编译二进制资源的名称，该名称将与原始 XAML 资源字典相同。

至此，对 WPF 资源管理系统的探讨就结束了。你将在大多数（如果不是全部）应用程序中充分利用这些技术。接下来，让我们研究一下 Windows Presentation Foundation 的集成动画 API。

## 理解 WPF 的动画服务

除了你在第 27 章中研究的图形渲染服务之外，WPF 还提供了一个编程接口来支持动画服务。*动画*一词可能会让人联想到旋转的公司徽标、一系列旋转的图像资源（以提供运动的错觉）、在屏幕上弹跳的文本，或特定类型的程序，如视频游戏或多媒体应用程序。

虽然 WPF 的动画 API 当然可以用于此类目的，但动画可以在任何你想为应用程序增添额外魅力的地方使用。例如，你可以为屏幕上的按钮构建一个动画，当鼠标光标悬停在其边界内时，该按钮会稍微放大（一旦鼠标光标移出边界，就会缩小回去）。或者，你可以为窗口设置动画，使其以特定的视觉外观关闭，例如缓慢淡入透明。更侧重于业务应用程序的用途是，在应用程序屏幕上淡入错误消息以改善用户体验。事实上，WPF 的动画支持可以在任何类型的应用程序（业务应用程序、多媒体程序、视频游戏等）中使用，只要你想提供更具吸引力的用户体验。

与 WPF 的许多其他方面一样，构建动画的概念并不新鲜。新鲜的是，与你过去可能使用过的其他 API（包括 Windows Forms）不同，开发人员无需手动编写必要的基础设施。在 WPF 下，无需创建用于推进动画序列的后台线程或计时器，无需定义自定义类型来表示动画，无需擦除和重绘图像，也无需处理繁琐的数学计算。与 WPF 的其他方面一样，你可以完全使用 XAML、完全使用 C# 代码或两者结合来构建动画。

> **注意：** Visual Studio 不支持使用 GUI 动画工具创作动画。如果你使用 Visual Studio 创作动画，则需要直接键入 XAML。但是，Blend for Visual Studio（随 Visual Studio 2019 一起提供的配套产品）确实有一个内置的动画编辑器，可以大大简化你的工作。

### 动画类类型的作用

要理解 WPF 的动画支持，你必须首先研究 `PresentationCore.dll` 的 `System.Windows.Media.Animation` 命名空间中的动画类。在这里，你将找到超过 100 种不同的类类型，它们都使用 `Animation` 标记进行命名。



