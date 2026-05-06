# WPF 控件、布局、事件与数据绑定

**注意：** 本章的目的*并非*逐一讲解每个 WPF 控件的每个成员。相反，你将获得对各种控件的概述，重点在于底层编程模型以及大多数 WPF 控件共有的关键服务。

## WPF 墨迹控件

除了表 26-1 中列出的常见 WPF 控件外，WPF 还定义了用于处理数字墨迹 API 的附加控件。WPF 开发的这一方面在平板电脑开发中非常有用，因为它允许你捕获来自触控笔的输入。然而，这并不意味着标准桌面应用程序不能利用墨迹 API，因为相同的控件可以使用鼠标捕获输入。

`PresentationCore.dll` 中的 `System.Windows.Ink` 命名空间包含各种墨迹 API 支持类型（例如 `Stroke` 和 `StrokeCollection`）；然而，大多数墨迹 API 控件（例如 `InkCanvas` 和 `InkPresenter`）与常见的 WPF 控件一起打包在 `PresentationFramework.dll` 程序集的 `System.Windows.Controls` 命名空间下。你将在本章后面使用墨迹 API。

## WPF 文档控件

WPF 还提供了用于高级文档处理的控件，允许你构建集成类似 Adobe PDF 功能的应用程序。使用 `System.Windows.Documents` 命名空间（也在 `PresentationFramework.dll` 程序集中）中的类型，你可以创建支持缩放、搜索、用户批注（便签）和其他富文本服务的、可直接打印的文档。

然而，在底层，文档控件并不使用 Adobe PDF API；相反，它们使用 XML 纸张规范 (XPS) API。对于最终用户来说，实际上看不出什么区别，因为 PDF 文档和 XPS 文档在外观和感觉上几乎相同。事实上，你可以找到许多免费工具，允许你在这两种文件格式之间即时转换。由于篇幅限制，这些控件在本版中不再赘述。

## WPF 通用对话框

WPF 还为你提供了一些通用对话框，例如 `OpenFileDialog` 和 `SaveFileDialog`。这些对话框定义在 `PresentationFramework.dll` 程序集的 `Microsoft.Win32` 命名空间中。使用这些对话框只需创建一个对象并调用 `ShowDialog()` 方法，如下所示：

```
using Microsoft.Win32;

// 为简洁起见省略

private void btnShowDlg_Click(object sender, RoutedEventArgs e)
{
    // 显示一个文件保存对话框。
    SaveFileDialog saveDlg = new SaveFileDialog();
    saveDlg.ShowDialog();
}
```

正如你所期望的，这些类支持各种成员，允许你建立文件过滤器和目录路径，并访问用户选择的文件。你将在后面的示例中使用这些文件对话框；你还将学习如何构建自定义对话框来收集用户输入。

## Visual Studio WPF 设计器简要回顾

大多数标准 WPF 控件都打包在 `PresentationFramework.dll` 程序集的 `System.Windows.Controls` 命名空间中。当你使用 Visual Studio 构建 WPF 应用程序时，只要将 WPF 设计器作为活动窗口打开，你就会在工具箱中找到大多数这些常见控件。

与使用 Visual Studio 创建的其他 UI 框架类似，你可以将这些控件拖放到 WPF 窗口设计器上，并使用“属性”窗口（你在第 25 章中学习过）进行配置。

虽然 Visual Studio 会为你生成大量 XAML，但手动编辑标记本身也并不罕见。让我们回顾一下基础知识。

## 使用 Visual Studio 处理 WPF 控件

你可能还记得第 25 章中提到，当你将 WPF 控件放置到 Visual Studio 设计器上时，你希望通过“属性”窗口（或直接通过 XAML）设置 `x:Name` 属性，因为这样



`allows you to access the object in your related C# code file. You might also recall that you can use the Events tab of the Properties window to generate event handlers for a selected control. Thus, you could use Visual Studio to generate the following markup for a simple Button control:`
允许你在相关的 C# 代码文件中访问该对象。你可能还记得，可以使用“属性”窗口的“事件”选项卡为选定的控件生成事件处理程序。因此，你可以使用 Visual Studio 为一个简单的 `Button` 控件生成以下标记：

```xml
<Button x:Name="btnMyButton" Content="Click Me!" Height="23" Width="140" Click="btnMyButton_
Click" />
```

在这里，你将 `Button` 的 `Content` 属性设置为一个值为 `"Click Me!"` 的简单字符串。

然而，得益于 WPF 控件内容模型，你可以创建一个包含以下复杂内容的 `Button`：

```xml
<Button x:Name="btnMyButton" Height="121" Width="156" Click="btnMyButton_Click">
    <Button.Content>
        <StackPanel Height="95" Width="128" Orientation="Vertical">
            <Ellipse Fill="Red" Width="52" Height="45" Margin="5"/>
            <Label Width="59" FontSize="20" Content="Click!" Height="36" />
        </StackPanel>
    </Button.Content>
</Button>
```

你可能还记得，`ContentControl` 派生类的直接子元素就是隐式内容；因此，在指定复杂内容时，你无需显式定义 `Button.Content` 范围。你可以直接编写如下代码：

```xml
<Button x:Name="btnMyButton" Height="121" Width="156" Click="btnMyButton_Click">
    <StackPanel Height="95" Width="128" Orientation="Vertical">
        <Ellipse Fill="Red" Width="52" Height="45" Margin="5"/>
        <Label Width="59" FontSize="20" Content="Click!" Height="36" />
    </StackPanel>
</Button>
```

无论哪种情况，你都将按钮的 `Content` 属性设置为一个包含相关项的 `StackPanel`。你也可以使用 Visual Studio 设计器来编写这种复杂内容。为内容控件定义布局管理器后，你可以在设计器上选择它，将其作为内部控件的放置目标。此时，你可以使用“属性”窗口编辑每个控件。如果你使用“属性”窗口来处理 `Button` 控件的 `Click` 事件（如之前的 XAML 声明所示），IDE 将生成一个空的事件处理程序，你可以在其中添加自己的自定义代码，如下所示：

```csharp
private void btnMyButton_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("You clicked the button!");
}
```

## 使用文档大纲编辑器

你应该还记得上一章的内容，Visual Studio 的“文档大纲”窗口（可以通过 `View ➤ Other Windows` 菜单打开）在设计具有复杂内容的 WPF 控件时非常有用。该窗口会显示正在构建的 `Window` 的 XAML 逻辑树，如果你单击其中任何一个节点，该节点会在可视化设计器和 XAML 编辑器中自动被选中，以便进行编辑。

在当前版本的 Visual Studio 中，“文档大纲”窗口增加了一些你可能觉得有用的额外功能。在任何节点的右侧，你会发现一个看起来像眼球的图标。切换此按钮时，你可以选择在设计器上隐藏或显示某个项目，这在你想专注于编辑特定部分时非常有用（请注意，这*不会*在运行时隐藏该项目；它仅在设计图面上隐藏项目）。

在“眼球图标”旁边是第二个切换按钮，它允许你在设计器上锁定一个项目。正如你可能猜到的，这在你想确保你（或你的同事）不会意外更改某个项目的 XAML 时非常有用。实际上，锁定项目会使其在设计时变为只读（不过，你可以在运行时更改对象的状态）。

## 使用面板控制内容布局

WPF 应用程序通常包含大量 UI 元素（例如，用户输入控件、图形内容、菜单系统和状态栏），这些元素需要在各个窗口中良好地组织。放置好 UI 元素后，你需要确保当最终用户调整窗口大小或窗口的某一部分（例如在拆分窗口的情况下）时，它们能按预期行为运行。为了确保你的 WPF 控件在宿主窗口中保持其位置，你可以利用多种*面板类型*（也称为*布局管理器*）。

默认情况下，使用 Visual Studio 创建的新 WPF `Window` 会使用类型为 `Grid` 的布局管理器（稍后会详细介绍）。不过，现在假设有一个没有声明布局管理器的 `Window`，如下所示：

```xml
<Window x:Class="MyWPFApp.MainWindow"
        Title="Fun with Panels!" Height="285" Width="325">
</Window>
```

当你直接在未使用面板的窗口内声明一个控件时，该控件会被放置在容器的正中央。考虑以下简单的窗口声明，它包含一个单独的 `Button` 控件。无论你如何调整窗口大小，该 UI 小部件始终与客户区的四个边保持等距。`Button` 的大小由其分配的 `Height` 和 `Width` 属性决定。

```xml
<!-- 此按钮始终位于窗口中央 -->
<Window x:Class="MyWPFApp.MainWindow"
        Title="Fun with Panels!" Height="285" Width="325">
    <Button x:Name="btnOK" Height = "100" Width="80" Content="OK"/>
</Window>
```

你可能还记得，如果你尝试将多个元素直接放置在 `Window` 的作用域内，你将收到标记错误和编译时错误。这些错误的原因是，一个窗口（或任何 `ContentControl` 的后代）只能将单个对象分配给其 `Content` 属性。因此，以下 XAML 会产生标记错误和编译时错误：

```xml
<!-- 错误！Content 属性被隐式设置了多次！ -->
<Window x:Class="MyWPFApp.MainWindow"
        Title="Fun with Panels!" Height="285" Width="325">
    <!-- 错误！<Window> 的两个直接子元素！ -->
    <Label x:Name="lblInstructions" Width="328" Height="27" FontSize="15" Content="Enter Information"/>
    <Button x:Name="btnOK" Height = "100" Width="80" Content="OK"/>
</Window>
```

显然，一个只能包含单个控件的窗口几乎没什么用。当一个窗口需要包含多个元素时，这些元素必须被安排在任何数量的面板中。面板将包含代表窗口的所有 UI 元素，然后面板本身被用作分配给 `Content` 属性的单个对象。

`System.Windows.Controls` 命名空间提供了许多面板，每个面板都控制着子元素如何被维护。你可以使用面板来建立控件在最终用户调整窗口大小时的行为，例如控件是否保持在设计时放置的确切位置，控件是否从左到右水平流动或从上到下垂直流动，等等。

你也可以在其他面板内混合使用面板控件（例如，一个包含其他项 `StackPanel` 的 `DockPanel`），以提供极大的灵活性和控制力。表 26-2 记录了一些常用 WPF 面板控件的作用。

**表 26-2.** 核心 WPF 面板控件

| 面板 | 含义 |
| :--- | :--- |
| `Canvas` | 提供经典的内容放置模式。项目在设计时放置的位置将保持不变。 |
| `DockPanel` | 将内容锁定到面板的指定侧（顶部、底部、左侧或右侧）。 |
| `Grid` | 在由表格网格维护的一系列单元格中排列内容。 |
| `StackPanel` | 根据 `Orientation` 属性的指示，以垂直或水平方式堆叠内容。 |
| `WrapPanel` | 从左到右定位内容，在包含框的边缘处将内容换行到下一行。后续排序根据 `Orientation` 属性的值，从上到下或从右到左依次进行。 |

在接下来的几节中，你将通过复制一些示例来学习如何使用这些常用的面板类型。


将预定义的 XAML 数据加载到你在第 [25](https://doi.org/10.1007/978-1-4842-7869-7_25) 章安装的 `kaxaml.exe` 应用程序中。你可以在第 26 章代码下载文件夹的 `PanelMarkup` 子文件夹中找到所有这些松散的 XAML 文件。

使用 Kaxaml 时，要模拟调整窗口大小，请更改标记中 `Page` 元素的高度或宽度。

## 在 Canvas 面板中定位内容

如果你有 WinForms 背景，你可能会对 `Canvas` 面板感到最熟悉，因为它允许对 UI 内容进行绝对定位。如果最终用户将窗口调整到比 `Canvas` 面板维护的区域更小的区域，则内部内容将不可见，直到容器被拉伸到等于或大于 `Canvas` 区域的大小。

要向 `Canvas` 添加内容，你首先需要在开始和结束的 `Canvas` 标签范围内定义所需的控件。接下来，为每个控件指定左上角；这是应使用 `Canvas.Top` 和 `Canvas.Left` 属性开始渲染的位置。你可以通过设置每个控件的 `Height` 和 `Width` 属性间接指定右下角区域，或者直接使用 `Canvas.Right` 和 `Canvas.Bottom` 属性。

要查看 `Canvas` 的实际效果，请使用 `kaxaml.exe` 打开提供的 `SimpleCanvas.xaml` 文件。你应该会看到以下 `Canvas` 定义（如果将这些示例加载到 WPF 应用程序中，则需要将 `Page` 标签更改为 `Window` 标签）：

```xml
<Page
Title="Fun with Panels!" Height="285" Width="325">

<Canvas Background="LightSteelBlue">
<Button x:Name="btnOK" Canvas.Left="212" Canvas.Top="203" Width="80" Content="OK"/>
<Label x:Name="lblInstructions" Canvas.Left="17" Canvas.Top="14" Width="328" Height="27"
FontSize="15"
Content="Enter Car Information"/>
<Label x:Name="lblMake" Canvas.Left="17" Canvas.Top="60" Content="Make"/>
<TextBox x:Name="txtMake" Canvas.Left="94" Canvas.Top="60" Width="193" Height="25"/>
<Label x:Name="lblColor" Canvas.Left="17" Canvas.Top="109" Content="Color"/>
<TextBox x:Name="txtColor" Canvas.Left="94" Canvas.Top="107" Width="193" Height="25"/> 1142
![](img/index-1183_1.jpg)
ChaPTeR 26 ■ WPF ConTRols, layouTs, evenTs, and daTa Binding
<Label x:Name="lblPetName" Canvas.Left="17" Canvas.Top="155" Content="Pet Name"/>
<TextBox x:Name="txtPetName" Canvas.Left="94" Canvas.Top="153" Width="193" Height="25"/>
</Canvas>
</Page>
```

你应该会在屏幕的上半部分看到图 26-1 所示的窗口。

***图 26-1.** Canvas 布局管理器允许对内容进行绝对定位*

请注意，你在 `Canvas` 中声明内容的顺序不用于计算位置；相反，位置是基于控件的大小以及 `Canvas.Top`、`Canvas.Bottom`、`Canvas.Left` 和 `Canvas.Right` 属性。

> **注意**：如果 `Canvas` 内的子元素没有使用附加属性语法（例如 `Canvas.Left` 和 `Canvas.Top`）定义特定位置，它们会自动附加到 `Canvas` 的最左上角。

使用 `Canvas` 类型似乎是排列内容的首选方式（因为它感觉非常熟悉），但这种方法确实存在一些局限性。首先，`Canvas` 内的项目在应用样式或模板时不会动态调整自身大小（例如，它们的字体大小不受影响）。其次，当最终用户将窗口调整到更小的表面时，`Canvas` 不会尝试保持元素可见。

也许 `Canvas` 类型的最佳用途是定位*图形内容*。例如，如果你正在使用 XAML 构建自定义图像，你当然希望线条、形状和文本保持在相同的位置，而不是在用户调整窗口大小时看到它们动态重新定位！你将在第 [27](https://doi.org/10.1007/978-1-4842-7869-7_27) 章中再次回顾 `Canvas`，届时你将学习 WPF 的图形渲染服务。

## 在 WrapPanel 面板中定位内容



`WrapPanel`允许您定义在调整窗口大小时会跨面板流动的内容。在`WrapPanel`中定位元素时，您不需要像通常使用`Canvas`那样指定顶部、底部、左侧和右侧的停靠值。但是，每个子元素都可以自由定义`Height`和`Width`值（以及其他属性值），以控制其在容器中的整体大小。

![](img/index-1184_1.jpg)

## 第 26 章 ■ WPF 控件、布局、事件和数据绑定

由于`WrapPanel`中的内容不会停靠到面板的特定侧边，因此声明元素的顺序很重要（内容从第一个元素渲染到最后一个元素）。如果您加载`SimpleWrapPanel.xaml`文件中的 XAML 数据，您会发现它包含以下标记（包含在`Page`定义中）：

```xml
<WrapPanel Background="LightSteelBlue">
    <Label x:Name="lblInstruction" Width="328" Height="27" FontSize="15" Content="Enter Car Information"/>
    <Label x:Name="lblMake" Content="Make"/>
    <TextBox x:Name="txtMake" Width="193" Height="25"/>
    <Label x:Name="lblColor" Content="Color"/>
    <TextBox x:Name="txtColor" Width="193" Height="25"/>
    <Label x:Name="lblPetName" Content="Pet Name"/>
    <TextBox x:Name="txtPetName" Width="193" Height="25"/>
    <Button x:Name="btnOK" Width="80" Content="OK"/>
</WrapPanel>
```

当您加载此标记时，内容看起来有些混乱，因为它从左到右流过窗口（见图 26-2）。

***图 26-2.** `WrapPanel`中的内容行为类似于传统的 HTML 页面*

默认情况下，`WrapPanel`中的内容从左到右流动。但是，如果将`Orientation`属性的值更改为`Vertical`，则内容可以自上而下地换行。

```xml
<WrapPanel Background="LightSteelBlue" Orientation="Vertical">
```

您可以通过指定`ItemWidth`和`ItemHeight`值来声明`WrapPanel`（以及其他一些面板类型），这些值控制每个项目的默认大小。如果子元素确实提供了自己的`Height`和/或`Width`值，它将相对于面板建立的大小进行定位。请考虑以下标记：

```xml
<Page
    Title="Fun with Panels!" Height="100" Width="650">
    <WrapPanel Background="LightSteelBlue" Orientation="Horizontal" ItemWidth="200"
        ItemHeight="30">
        <Label x:Name="lblInstruction" FontSize="15" Content="Enter Car Information"/>
        <Label x:Name="lblMake" Content="Make"/>
        <TextBox x:Name="txtMake"/>
        <Label x:Name="lblColor" Content="Color"/>
        <TextBox x:Name="txtColor"/>
        <Label x:Name="lblPetName" Content="Pet Name"/>
        <TextBox x:Name="txtPetName"/>
        <Button x:Name="btnOK" Width="80" Content="OK"/>
    </WrapPanel>
</Page>
```

渲染后的代码如图 26-3 所示（注意`Button`控件的大小和位置，它指定了唯一的`Width`值）。

***图 26-3.** `WrapPanel`可以建立给定项目的宽度和高度*

查看图 26-3 后，您可能会同意，`WrapPanel`通常不是直接在窗口中排列内容的最佳选择，因为当用户调整窗口大小时，其元素可能会变得混乱。在大多数情况下，`WrapPanel`将作为另一个面板类型的子元素，允许窗口的一小块区域在调整大小时换行其内容（例如，`ToolBar`控件）。

## 在`StackPanel`面板中定位内容

与`WrapPanel`类似，`StackPanel`控件将内容排列成一行，该行可以根据分配给`Orientation`属性的值水平或垂直（默认）定向。然而，不同之处在于，`StackPanel`*不会*在用户调整窗口大小时尝试换行内容。相反，`StackPanel`中的项目只会拉伸（基于其方向）以适应`StackPanel`本身的大小。例如，`SimpleStackPanel.xaml`文件包含以下标记，其输出结果如图 26-4 所示：

```xml
<Page
    Title="Fun with Panels!" Height="200" Width="400">
    <StackPanel Background="LightSteelBlue" Orientation="Vertical">
        <Label Name="lblInstruction"
            FontSize="15" Content="Enter Car Information"/>
        <Label Name="lblMake" Content="Make"/>
        <TextBox Name="txtMake"/>
        <Label Name="lblColor" Content="Color"/>
        <TextBox Name="txtColor"/>
        <Label Name="lblPetName" Content="Pet Name"/>
        <TextBox Name="txtPetName"/>
        <Button Name="btnOK" Width="80" Content="OK"/>
    </StackPanel>
</Page>
```

![](img/index-1186_1.jpg)

![](img/index-1186_2.jpg)

## 第 26 章 ■ WPF 控件、布局、事件和数据绑定

***图 26-4.** 内容的垂直堆叠*

如果您将`Orientation`属性分配为`Horizontal`，如下所示，渲染后的输出将匹配图 26-5 所示：

```xml
<StackPanel Background="LightSteelBlue" Orientation="Horizontal">
```

***图 26-5.** 内容的水平堆叠*

再次强调，与`WrapPanel`的情况一样，您很少会希望直接使用`StackPanel`在窗口内排列内容。相反，您应该将`StackPanel`用作主面板的子面板。

## 在`Grid`面板中定位内容

在 WPF API 提供的所有面板中，`Grid`无疑是最灵活的。类似于 HTML 表格，`Grid`可以被划分为一组单元格，每个单元格提供内容。在定义`Grid`时，您需要执行以下三个步骤：

1.  定义和配置每一列。
2.  定义和配置每一行。
3.  使用附加属性语法将内容分配给网格的每个单元格。

## 第 26 章 ■ WPF 控件、布局、事件和数据绑定

> **注意** 如果您没有定义任何行或列，`Grid`默认为一个填充整个窗口表面的单个单元格。此外，如果您没有为`Grid`内的子元素分配单元格值（列和行），它会自动附加到第 0 列、第 0 行。

您可以通过使用`Grid.ColumnDefinitions`和`Grid.RowDefinitions`元素来实现前两个步骤（定义列和行），这两个元素分别包含`ColumnDefinition`和`RowDefinition`元素的集合。网格中的每个单元格确实是一个真正的.NET 对象，因此您可以根据需要配置每个单元格的外观、感觉和行为。

以下是一个`Grid`定义（您可以在`SimpleGrid.xaml`文件中找到），它按照图 26-6 所示排列您的 UI 内容：

```xml
<Grid ShowGridLines="True" Background="LightSteelBlue">
    <!-- Define the rows/columns -->
    <Grid.ColumnDefinitions>
        <ColumnDefinition/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
        <RowDefinition/>
        <RowDefinition/>
    </Grid.RowDefinitions>
    <!-- Now add the elements to the grid's cells -->
    <Label x:Name="lblInstruction" Grid.Column="0" Grid.Row="0"
        FontSize="15" Content="Enter Car Information"/>
    <Button x:Name="btnOK" Height="30" Grid.Column="0"
        Grid.Row="0" Content="OK"/>
    <Label x:Name="lblMake" Grid.Column="1"
        Grid.Row="0" Content="Make"/>
    <TextBox x:Name="txtMake" Grid.Column="1"
        Grid.Row="0" Width="193" Height="25"/>
    <Label x:Name="lblColor" Grid.Column="0"
        Grid.Row="1" Content="Color"/>
    <TextBox x:Name="txtColor" Width="193" Height="25"
        Grid.Column="0" Grid.Row="1" />
    <!-- Just to keep things interesting, add some color to the pet name cell -->
    <Rectangle Fill="LightGreen" Grid.Column="1" Grid.Row="1" />
    <Label x:Name="lblPetName" Grid.Column="1" Grid.Row="1" Content="Pet Name"/>
    <TextBox x:Name="txtPetName" Grid.Column="1" Grid.Row="1"
        Width="193" Height="25"/>
</Grid>
```

![](img/index-1188_1.jpg)

## 第 26 章 ■ WPF 控件、布局、事件和数据绑定

***图 26-6.** `Grid`面板的实际应用*



请注意，每个元素（包括为了更好展示而加入的浅绿色矩形元素）都通过`Grid.Row`和`Grid.Column`附加属性连接到网格中的某个单元格。默认情况下，网格中单元格的排序从左上角开始，您可以使用`Grid.Column="0" Grid.Row="0"`来指定。鉴于您的网格定义了总共四个单元格，您可以使用`Grid.Column="1" Grid.Row="1"`来标识右下角的单元格。

## 调整网格列和行的大小

网格中的列和行可以通过以下三种方式之一进行大小调整。

- **绝对大小**（例如，`100`）
- **自动大小**
- **相对大小**（例如，`3*`）

绝对大小正如您所期望的那样；列（或行）被调整为特定数量的设备无关单位。自动大小会根据列或行中包含的控件来调整每列或每行的大小。相对大小与 CSS 中的百分比大小非常相似。相对大小的列或行中的数字总和会被分配到可用的总空间中。

在以下示例中，第一行获得 25%的空间，第二行获得 75%的空间：

```
<Grid.ColumnDefinitions>
    <ColumnDefinition Width="1*" />
    <ColumnDefinition Width="3*" />
</Grid.ColumnDefinitions>
```

## 带有 GridSplitter 类型的网格

`Grid`对象也可以支持**拆分器**。正如您可能知道的，拆分器允许最终用户调整网格类型的行或列的大小。当进行此操作时，每个可调整大小的单元格中的内容将根据项目的包含方式重新调整自身。向`Grid`添加拆分器很容易；您只需定义`GridSplitter`控件，并使用附加属性语法来指定它影响的行或列。

请注意，您必须为拆分器指定`Width`或`Height`值（取决于垂直或水平拆分），以便它在屏幕上可见。考虑以下简单的`Grid`类型，它在第一列（`Grid.Column = "0"`）上有一个拆分器。提供的`GridWithSplitter.xaml`文件内容如下所示：

```
<Grid Background ="LightSteelBlue">
    <!-- 定义列 -->
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width ="Auto"/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>

    <!-- 将此标签添加到单元格 0 -->
    <Label x:Name="lblLeft" Background ="GreenYellow"
           Grid.Column="0" Content ="Left!"/>

    <!-- 定义拆分器 -->
    <GridSplitter Grid.Column ="0" Width ="5"/>

    <!-- 将此标签添加到单元格 1 -->
    <Label x:Name="lblRight" Grid.Column ="1" Content ="Right!"/>
</Grid>
```

首先，请注意支持拆分器的列的`Width`属性为`Auto`。接下来，请注意`GridSplitter`使用附加属性语法来指定它正在处理哪一列。如果您查看此输出，您会发现一个五像素宽的拆分器，允许您调整每个`Label`的大小。请注意，内容会填满整个单元格，因为您没有为任一`Label`指定`Height`或`Width`属性（参见图 26-7）。

**图 26-7.** 包含拆分器的网格类型

## 在 DockPanel 面板中定位内容

`DockPanel`通常用作一个容器，用于容纳任意数量的附加面板，以便对相关内容进行分组。`DockPanel`使用附加属性语法（如`Canvas`或`Grid`类型所示）来控制每个项目在`DockPanel`内的停靠位置。

`SimpleDockPanel.xaml`文件定义了以下简单的`DockPanel`定义，其输出结果如图 26-8 所示：

```
<DockPanel LastChildFill ="True" Background="AliceBlue">
    <!-- 将项目停靠到面板 -->
    <Label DockPanel.Dock ="Top" Name="lblInstruction" FontSize="15" Content="Enter Car Information"/>
    <Label DockPanel.Dock ="Left" Name="lblMake" Content="Make"/>
    <Label DockPanel.Dock ="Right" Name="lblColor" Content="Color"/>
    <Label DockPanel.Dock ="Bottom" Name="lblPetName" Content="Pet Name"/>
</DockPanel>
```



```xml
<Button Name="btnOK" Content="OK"/>
```

```xml
</DockPanel>
```

**图 26-8.** 一个简单的 `DockPanel`

**注意** 如果向 `DockPanel` 的同一侧添加多个元素，它们将按照声明的顺序沿指定边缘堆叠。

使用 `DockPanel` 类型的好处在于，当用户调整窗口大小时，每个元素仍会保持与面板指定侧边的连接（通过 `DockPanel.Dock`）。另外请注意，此示例中的起始 `DockPanel` 标签将 `LastChildFill` 属性设置为 `true`。由于 `Button` 控件确实是容器中的“最后一个子元素”，因此它将在剩余空间中被拉伸。

## 为面板类型启用滚动

值得指出的是，WPF 提供了一个 `ScrollViewer` 类，可为面板对象中的数据提供自动滚动行为。`SimpleScrollViewer.xaml` 文件定义了以下内容：

```xml
<ScrollViewer>
  <StackPanel>
    <Button Content ="First" Background = "Green" Height ="50"/>
    <Button Content ="Second" Background = "Red" Height ="50"/>
    <Button Content ="Third" Background = "Pink" Height ="50"/>
    <Button Content ="Fourth" Background = "Yellow" Height ="50"/>
    <Button Content ="Fifth" Background = "Blue" Height ="50"/>
  </StackPanel>
</ScrollViewer>
```

你可以在图 26-9 中看到上述 XAML 定义的结果（注意右侧的滚动条，因为窗口大小不足以显示全部五个按钮）。

![](img/index-1191_1.jpg)

**图 26-9.** 使用 `ScrollViewer` 类型

正如你所料，每个面板都提供了大量成员，允许你微调内容的放置。与此相关的是，许多 WPF 控件支持两个重要属性（`Padding` 和 `Margin`），允许控件本身告知面板其期望的处理方式。具体来说，`Padding` 属性控制内部控件周围应留出多少额外空间，而 `Margin` 则控制控件外部的额外空间。

本章对 WPF 主要面板类型及其定位内容的各种方式的介绍到此结束。接下来，你将学习如何使用 Visual Studio 设计器创建布局。

## 使用 Visual Studio 设计器配置面板

现在你已经了解了用于定义一些常见布局管理器的 XAML，你会很高兴地知道 Visual Studio 在构建布局方面提供了非常出色的设计时支持。关键在于本章前面介绍的 `文档大纲` 窗口。为了说明一些基础知识，请创建一个名为 `VisualLayoutTester` 的新 WPF 应用程序项目。

回想一下，WPF 应用程序项目模板不会设置隐式 using 语句或可为空引用类型的选项。对于本章中的每个项目，我都在项目级别启用了全局隐式 using 语句，并禁用了可为空引用类型。

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net6.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>disable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

请注意，你的初始 `Window` 默认使用了 `Grid` 布局，如下所示：

```xml
<Window x:Class="VisualLayoutTester.MainWindow"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
  <Grid>
  </Grid>
</Window>
```

如果你乐于使用 `Grid` 布局系统，请注意在图 26-10 中，你可以使用可视化布局轻松划分和调整网格单元格的大小。为此，首先在 `文档大纲` 窗口中选择 `Grid` 组件，然后单击网格边框以创建新的行和列。

**图 26-10.** 可以使用 IDE 的设计器将 `Grid` 控件可视地切割成单元格

现在，假设你已经定义了一个包含若干单元格的网格。然后，你可以将控件拖放



进入布局系统的给定单元格后，IDE 会自动设置该控件的`Grid.Row`和`Grid.Column`属性。以下是将`Button`拖入预定义单元格后，IDE 可能生成的标记：

```
<Button x:Name="button" Content="Button" Grid.Column="0" HorizontalAlignment="Left"
Margin="21,21.4,0,0" Grid.Row="1" VerticalAlignment="Top" Width="75"/>
```

现在，假设你根本不想使用`Grid`。如果在“文档大纲”窗口中右键单击任何布局节点，你会找到一个菜单选项，允许你将当前容器更改为另一种容器（见图 26-11）。请注意，当你这样做时，很可能会彻底改变控件的位置，因为控件将遵循新面板类型的规则。

![](img/index-1193_1.jpg)

**第 26 章 ■ WPF 控件、布局、事件和数据绑定**

***图 26-11.** “文档大纲”窗口允许你转换为新的面板类型*

另一个便捷技巧是，可以在可视化设计器中选择一组控件，并将它们分组到一个新的嵌套布局管理器中。假设你有一个包含一组随机对象的`Grid`。现在，按住`Ctrl`键并用鼠标左键单击每个项目，在设计器中选择一组项目。然后右键单击所选内容，即可将所选项目分组到一个新的子面板中（见图 26-12）。

![](img/index-1194_1.jpg)

![](img/index-1194_2.jpg)

**第 26 章 ■ WPF 控件、布局、事件和数据绑定**

***图 26-12.** 将项目分组到新的子面板中*

完成此操作后，再次检查“文档大纲”窗口以验证嵌套布局系统。在构建功能齐全的 WPF 窗口时，你很可能总是需要使用嵌套布局系统，而不是仅仅为所有 UI 显示选择一个单一面板（事实上，本文中剩余的 WPF 示例通常会这样做）。最后一点，“文档大纲”窗口中的节点都是可拖放的。例如，如果你想将当前位于`DockPanel`中的控件移动到父面板中，可以按照图 26-13 中的建议进行操作。

***图 26-13.** 通过“文档大纲”窗口重新定位项目*

![](img/index-1195_1.png)

**第 26 章 ■ WPF 控件、布局、事件和数据绑定**

在完成剩余 WPF 章节的学习过程中，我会在可能的情况下指出额外的布局快捷方式。不过，你绝对值得花时间自己实验和测试各种功能。为了让你保持正确的方向，本章的下一个示例将演示如何为自定义文本处理应用程序（带有拼写检查功能！）构建一个嵌套布局管理器。

### 使用嵌套面板构建窗口框架

如前所述，一个典型的 WPF 窗口不会使用单一的面板控件，而是将面板嵌套在其他面板中，以获得所需的布局系统。首先创建一个名为`MyWordPad`的新 WPF 应用程序，并启用隐式`using`语句，禁用可为空引用类型：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net6.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>disable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

你的目标是构建一个布局，其中主窗口有一个顶部的菜单系统、菜单系统下方的工具栏，以及一个位于窗口底部的状态栏。状态栏将包含一个窗格，用于在用户选择菜单项（或工具栏按钮）时显示文本提示，而菜单系统和工具栏将提供 UI 触发器，用于关闭应用程序并在`Expander`小部件中显示拼写建议。图 26-14 显示了你想要实现的初始布局；它还展示了 WPF 中的拼写检查功能。

***图 26-14.** 使用嵌套面板建立窗口的 UI*

**第 26 章 ■ WPF 控件、布局、事件和数据绑定**

要开始构建此 UI，请更新`Window`类型的初始 XAML 定义，使其使用`DockPanel`子元素，而不是默认的`Grid`，如下所示：

```
<Window x:Class="MyWordPad.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
        mc:Ignorable="d"
        Title="My Spell Checker" Height="450" Width="800">
    <!-- 此面板为窗口建立内容 -->
    <DockPanel>
    </DockPanel>
</Window>
```

### 构建菜单系统

WPF 中的菜单系统由`Menu`类表示，该类维护一个`MenuItem`对象的集合。在 XAML 中构建菜单系统时，你可以让每个`MenuItem`处理各种事件。这些事件中最值得注意的是`Click`事件，当最终用户选择一个子项时会发生该事件。在此示例中，你首先构建两个顶层菜单项（`File`和`Tools`；你将在本示例稍后构建`Edit`菜单），它们分别公开`Exit`和`Spelling Hints`子项。

除了处理每个子项的`Click`事件外，你还需要处理`MouseEnter`和`MouseExit`事件，你将在后续步骤中使用这些事件来设置状态栏文本。在`DockPanel`作用域内添加以下标记：

```
<!-- 将菜单系统停靠在顶部 -->
<Menu DockPanel.Dock="Top"
      HorizontalAlignment="Left" Background="White" BorderBrush="Black">
    <MenuItem Header="_File">
        <Separator/>
        <MenuItem Header="_Exit" 
                  MouseEnter="MouseEnterExitArea"
                  MouseLeave="MouseLeaveArea" 
                  Click="FileExit_Click"/>
    </MenuItem>
    <MenuItem Header="_Tools">
        <MenuItem Header="_Spelling Hints"
                  MouseEnter="MouseEnterToolsHintsArea"
                  MouseLeave="MouseLeaveArea" 
                  Click="ToolsSpellingHints_Click"/>
    </MenuItem>
</Menu>
```

请注意，你将菜单系统停靠到了`DockPanel`的顶部。此外，你使用了`Separator`元素在菜单系统中插入一条细水平线，正好位于`Exit`选项之前。还要注意，每个`MenuItem`的`Header`值都包含一个嵌入的下划线标记（例如`_Exit`）。你使用此标记来建立当最终用户按下`Alt`键时哪个字母会被加下划线（用于键盘快捷键）。这与 Windows Forms 中使用的`&`字符不同，因为 XAML 基于 XML，而`&`字符在 XML 中有特殊含义。

到目前为止，你已经实现了完整的菜单系统定义；接下来，你需要实现各种事件处理程序。首先，你有`File Exit`处理程序`FileExit_Click()`，它简单地关闭窗口，这反过来会终止应用程序，因为这是你的顶层窗口。每个子项的`MouseEnter`和`MouseExit`事件处理程序最终将更新你的状态栏；但是，目前你只需提供空壳。最后，`Tools Spelling Hints`菜单项的`ToolsSpellingHints_Click()`处理程序暂时也保持为空壳。以下是代码隐藏文件的当前更新（包括更新的`using`语句）：

```
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using Microsoft.Win32;

namespace MyWordPad;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    protected void FileExit_Click(object sender, RoutedEventArgs args)
    {
        // 关闭此窗口。
        this.Close();
    }

    protected void ToolsSpellingHints_Click(object sender, RoutedEventArgs args)
    {
    }

    protected void MouseEnterExitArea(object sender, RoutedEventArgs args)
    {
    }

    protected void MouseEnterToolsHintsArea(object sender, RoutedEventArgs args)
    {
    }

    protected void MouseLeaveArea(object sender, RoutedEventArgs args)
    {
    }
}
```

### 可视化构建菜单

虽然了解如何在 XAML 中手动定义项目总是好的，但这可能有点繁琐。



