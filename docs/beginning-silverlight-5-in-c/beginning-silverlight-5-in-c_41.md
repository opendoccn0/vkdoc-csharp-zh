# 对 Expression Blend 的第一印象

大多数 ASP.NET 软件开发人员在打开 `Expression Blend` 时的第一反应是震惊。“哇，这看起来完全不像我见过的任何微软开发产品！”确实，`Expression Blend` 与标准的 `Visual Studio` IDE 截然不同。微软开发人员终于为图形设计师群体提供了一款产品，并试图使其与设计师习惯使用的工具非常相似。作为软件开发人员，我们可能需要先在 `Expression Blend` 中摸索一番，才能找到感觉。我发现学习和使用它非常酷，相信你也会有同感。

本章将带你入门 `Expression Blend`。你将了解其关键功能和工作区。最后，我将引导你使用 `Expression Blend` 创建一个网格布局。

## Expression Blend 的关键功能

在本节中，你将了解 `Expression Blend` 中一些值得注意的功能，包括：

- 可视化 XAML 编辑器
- `Visual Studio 2010` 集成
- 拆分视图模式
- 可视化状态管理器和模板编辑支持
- 时间线

[www.it-ebooks.info](http://www.it-ebooks.info/)

> **注意** 微软在过去几年中做得越来越好的一件事就是文档。`Expression Blend` 的文档非常全面。有关本章讨论的任何主题的更多信息，请参阅 `Expression Blend` 附带的用户指南。

## 可视化 XAML 编辑器

显然，`Expression Blend` 最大的特点是它为 XAML 提供了一个所见即所得的编辑器。XAML 是一种非常简洁的语言，但在处理应用程序时，它也可能很快变得相当复杂。当你开始添加动画和变换（将在第 13 章中介绍）时，尤其如此。

虽然可以使用 `IntelliSense` 在 `Visual Studio` 中完全编辑 XAML 文件，但可视化编辑器是不可替代的。此外，`Expression Blend` 生成的 XAML 非常简洁且对开发人员友好。考虑到早期版本 `FrontPage` 的糟糕记忆——每次修改都会导致代码被破坏得面目全非——这应该会让开发人员感到高兴。

此外，当你开始使用样式（将在第 12 章中介绍）时，`Visual Studio` 中的 `IntelliSense` 支持会变得有限，因此手动编辑 XAML 非常困难。`Expression Blend` 提供了一种极其快速简便的方法来编辑和创建样式，这也是它成为编辑 Silverlight 应用程序的宝贵工具的另一个原因。

## Visual Studio 2010 集成

由于强烈推动开发人员和设计人员并行工作，并且考虑到 XAML 文件直接包含在 `Visual Studio 2010` 项目中，一个合理的担忧是 `Expression Blend` 和 `Visual Studio` 的协同工作情况如何。如果这两个 IDE 之间存在冲突，那么开发人员和设计人员之间也可能产生冲突，从而导致并行工作的阻力。

好消息是 `Expression Blend` 与 `Visual Studio` 集成。`Visual Studio 2010` 项目可以直接在 `Expression Blend` 中打开，反之亦然。此外，虽然 `Expression Blend` 默认创建 `Visual Studio 2010` 项目，但它也能够打开 `Visual Studio 2008` 和 `2005` 项目。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 拆分视图模式

如图 11-1 所示，`Expression Blend` 允许你同时在设计模式和源代码（XAML）模式下工作。例如，你可以在设计模式下在屏幕顶部绘制一个对象，源代码窗口中的 XAML 将自动更新。此外，你也可以同样轻松地编辑 XAML，更改将自动反映在设计窗口中。

**图 11-1.** Expression Blend 的拆分视图模式

## 可视化状态管理器和模板编辑支持

Silverlight 的一个很酷的特性是，随其发布的所有控件都支持新的“部件和状态”模型，该模型要求严格分离控件的逻辑和外观。微软建议所有自定义控件也支持此模型。

通过分离控件的逻辑和外观，开发人员或设计人员可以完全改变控件的外观，而不会影响其行为。此过程称为创建模板，或*皮肤化*，并由可视化状态管理器 (VSM) 进行管理。`Expression Blend` 提供了一种非常简洁的方式来创建和编辑这些部件和状态，这使得为应用程序进行皮肤化成为一项相对简单的任务。你将在 Matthew MacDonald 所著的 *Pro Silverlight 5 in C#*（Apress，2012 年）中了解更多关于 VSM 和皮肤化的内容。

## 世界级的时间线

在 Silverlight 中，动画基于情节提要中的关键帧。这些关键帧设置在时间线上，它们定义了平滑视觉过渡的起点和终点。图 11-2 显示了位于“对象和时间线”面板中的 `Expression Blend` 时间线。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**图 11-2.** Expression Blend 时间线

时间线为你提供了 Silverlight 应用程序中所有动画序列的结构。时间线不是基于抽象的帧，而是基于时间，这使得它非常直观且易于理解。此外，在开发动画时，你可以快速导航到时间线上的任何给定时间点，以检查应用程序在该点的外观。

## 动手实践：在 Expression Blend 中处理项目

正如你所了解的，`Expression Blend` 的关键特性之一是其与 `Visual Studio 2010` 项目的直接集成。本练习演示了如何在创建和编辑项目时并排使用这两个产品。

1. 打开 `Expression Blend`。默认情况下，当你打开 `Expression Blend` 时，会看到如图 11-3 所示的启动屏幕。如果你不希望此屏幕在启动 `Expression Blend` 时出现，只需取消选中左下角的 `Run At Startup` 复选框即可。现在，如果出现此屏幕，请单击 `Close` 继续示例。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**图 11-3.** Expression Blend 的启动屏幕

2. 现在你应该有一个空的 `Expression Blend` 工作区。从主菜单中，单击 `File ➤ New Project`。这将显示“新建项目”对话框。

3. 在“新建项目”对话框中，选择 `Silverlight Application + Website` 作为项目类型，然后输入 `BlendProjects` 作为项目名称，如图 11-4 所示。单击 `OK` 创建新项目。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**图 11-4.** 在 Expression Blend 中创建新项目

4. 默认情况下，`Expression Blend` 会打开 `MainPage.xaml` 文件进行编辑。在画板（包含 XML）的右上部分，有用于在设计视图、XAML 视图和拆分视图之间切换的选项。单击 `Split` 可同时查看 XAML 视图和设计视图，如图 11-5 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**图 11-5.** Expression Blend 中的拆分视图模式

5. 现在在 `Visual Studio` 中编辑此项目。在“项目”面板中，右键单击 `BlendProjects` 项目，然后选择 `Edit in Visual Studio`，如图 11-6 所示。这将自动启动 `Visual Studio 2010` 并打开你的项目。

> **注意** 步骤 5 假设你已经安装了 `Visual Studio 2010`。如果没有，你需要安装它才能继续。

[www.it-ebooks.info](http://www.it-ebooks.info/)



### **图 11-6.** 在 Visual Studio 中编辑 Expression Blend 项目

6. 在 Visual Studio 2010 中，双击解决方案资源管理器中的 `MainPage.xaml`。让我们在 Visual Studio 中对应用程序做一个简单的修改。

7. 修改根元素 `Grid`，添加以下以粗体显示的代码，以定义一个包含 `TextBlock`、`TextBox` 和 `Button` 的 `StackPanel`：

```xml
<UserControl
    x:Class="BlendProjects.MainPage"
    Width="640" Height="480">
    <Grid x:Name="LayoutRoot" Background="White">
        <StackPanel Margin="20" Orientation="Vertical">
            <TextBlock Margin="5" Text="Enter Your Name:" />
            <TextBox Margin="5" x:Name="txtName" />
            <Button Margin="5" Content="Click Me!" />
        </StackPanel>
    </Grid>
</UserControl>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00271.jpeg)

第 11 章  EXPRESSION BLEND 简介

8. 从主菜单中，单击**文件** ➤ **全部保存**，以确保所有内容都已保存。

9. 切换回 Expression Blend。它会弹出**文件已修改**对话框，如图 11-7 所示。单击**是**。你会看到 Expression Blend 刷新项目，使其反映你在 Visual Studio 2010 中所做的更改。

### **图 11-7.** Expression Blend 中的文件修改通知

相当巧妙，对吧？当你反向操作时，也会出现相同的文件修改提示：在 Expression Blend 中进行更改，然后返回 Visual Studio。欢迎亲自尝试一下。

正如本练习所示，Expression Blend 和 Visual Studio 能够无缝协作。你可以在这两个产品之间来回切换，无需担心数据丢失或冲突。

> **注意：** 尽管 Expression Blend 通常与 Visual Studio 一起使用，但实际上，它能够捕捉到任何编辑器对打开文件所做的更改。

## 探索工作区

既然我已经简要讨论了 Expression Blend 的一些关键功能，接下来让我们看看其工作区的不同元素。尽管 Expression Blend 的外观颇具颠覆性，但开发人员会发现 Visual Studio 和 Expression Blend 之间有许多相似之处。

让我们先从动画工作区模式下的 Expression Blend 开始查看。通过从主菜单中选择**窗口** ➤ **工作区** ➤ **动画**进入此模式。从左侧开始，你会看到工具箱和画板，画板中包含应用程序和 XAML 源代码。右侧是属性面板。与属性面板停靠在一起的是项目和资源面板。在工作区底部，你会看到 VSM 面板以及对象和时间线面板。让我们更仔细地看看其中一些工作区元素。

### 工具箱

Expression Blend 工具箱提供了在应用程序中添加和操作对象的工具。如图 11-8 所示，它分为五个主要部分：选择工具、视图工具、画笔工具、对象工具和资产工具。对象工具组包含六个子菜单，其中包括路径工具、形状工具、布局工具、文本控件和常用控件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00205.jpeg)

第 11 章  EXPRESSION BLEND 简介

### **图 11-8.** Expression Blend 工具箱

单击工具箱最底部的资产工具图标，将打开资产库窗口，其中列出了 Silverlight 系统控件，如图 11-9 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00023.jpeg)

第 11 章  EXPRESSION BLEND 简介

### **图 11-9.** 资产库窗口

### 项目面板

项目面板与 Visual Studio 中的解决方案资源管理器非常相似。它列出了与项目关联的所有文件。

项目面板还显示项目引用和属性。有关项目面板的示例，请参见本章前面的图 11-6。

### 属性面板

属性面板允许你查看和修改画板上对象的属性。图 11-10 显示了选中 `Ellipse` 控件时属性面板的示例。

属性面板分为多个部分，以帮助你轻松找到特定属性。



显示的各个部分取决于您所选的对象。此外，`Properties`面板顶部的`Search`框允许您通过输入属性名称来筛选列表。图 11-11 展示了搜索`Margin`属性后的`Properties`面板示例。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00290.jpeg)

第 11 章  EXPRESSION BLEND 简介

***图 11-10.** Properties 面板*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00208.jpeg)

第 11 章  EXPRESSION BLEND 简介

***图 11-11.** 筛选 Properties 面板*

## 对象和时间线面板

添加到 Silverlight 应用程序中的所有对象都会在`Objects And Timeline`面板中显示。由于项目可以嵌套在其他对象中，因此会产生一种分层效果。对于包含其他对象的对象，其左侧会出现一个箭头。单击此箭头可以展开或折叠嵌套对象的显示。

当向 Silverlight 应用程序添加动画时，会创建情节提要。情节提要会显示在时间线中，如图 11-2 所示。您将在第 13 章中了解更多关于时间线的信息。

## 使用 Expression Blend 布局应用程序

如第 3 章所述，在布局 Silverlight 应用程序时，您有多种选择。虽然这些布局控件可以手动添加，但 Expression Blend 提供了可视化选项。在本节中，您将了解如何使用 Expression Blend 轻松处理`Grid`布局控件。

### 在 Expression Blend 中使用网格控件

在 Expression Blend 中，您可以通过放置分隔线来在网格中创建列和行。当定义了`Grid`控件后，Expression Blend 会在网格的上方和左侧显示蓝色标尺。当您将光标移到蓝色标尺上时，会出现一条行分隔线。单击蓝色标尺即可放置分隔线，拖动已放置的分隔线可以移动它。稍后您将有机会尝试此操作。

窗口左上角有一个图标，用于确定网格的编辑模式。在 Expression Blend 中，网格有两种布局编辑模式：

- *画布布局模式*：在画布布局模式下，当移动列和行分隔线时，这些行和列中的元素会保持原位。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00145.jpeg)

第 11 章  EXPRESSION BLEND 简介

- *网格布局模式*：在网格布局模式下，元素会随着列和行分隔线一起移动。

### 动手试一试：使用 Expression Blend 编辑布局网格

让我们尝试在 Expression Blend 中进行布局。在本练习中，您将创建一个包含三行两列的简单网格布局。然后，您将在右中单元格中嵌套一个次级网格，并在该网格中再放置两行。最终结果将如图 11-12 所示。

***图 11-12.** 完成的网格布局*

1. 在 Expression Blend 中，创建一个名为`BlendLayout`的新 Silverlight 应用程序 + 网站项目。`MainPage.xaml`文件会自动打开，并且像往常一样，会出现一个名为`LayoutRoot`的根`Grid`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00052.jpeg)

第 11 章  EXPRESSION BLEND 简介

2. 首先，创建列定义。为此，在顶部蓝色网格标尺左侧约 25% 的位置，单击标尺放置一个网格分隔线，如图 11-13 所示。如果您检查 XAML，会注意到已添加了`<Grid.ColumnDefinitions>`元素以及两个`<ColumnDefinition>`元素，如下所示（请注意，您的百分比不必完全精确）：

```
<UserControl
x:Class="BlendLayout.MainPage"
Width="640" Height="480">
<Grid x:Name="LayoutRoot" Background="White">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="0.251*"/>
<ColumnDefinition Width="0.749*"/>
</Grid.ColumnDefinitions>
</Grid>
</UserControl>
```

***图 11-13.** 添加列定义*



3. 接下来，创建行。在左侧的蓝色网格标尺上，分别在距离顶部约 10%和距离底部约 10%的位置单击，放置两个分隔线。此时，你的网格应如图 11-14 所示。

**图 11-14.** 添加行定义

4. `MainPage.xaml` 文件的源代码应与以下内容非常相似（实际高度和宽度无需完全一致）：

```xml
<UserControl
    x:Class="BlendLayout.MainPage"
    Width="634" Height="480">
    <Grid x:Name="LayoutRoot" Background="White">
        <Grid.RowDefinitions>
            <RowDefinition Height="0.106*"/>
            <RowDefinition Height="0.788*"/>
            <RowDefinition Height="0.106*"/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="0.251*"/>
            <ColumnDefinition Width="0.749*"/>
        </Grid.ColumnDefinitions>
    </Grid>
</UserControl>
```

5. 至此，你已经创建了多个单元格。现在，让我们在右侧中间的单元格内创建一个嵌套网格。为此，请确保在“对象和时间线”面板中选中了 `LayoutRoot`，然后双击“工具箱”中的 `Grid` 控件。这将在你的应用程序中添加一个默认大小的 `Grid`，如图 11-15 所示。

**图 11-15.** 添加嵌套网格

6. 选中这个新网格后，编辑其属性。在“属性”面板中，按图 11-16 所示设置属性。

7. 此时，嵌套网格应占据整个右侧中间单元格。在“对象和时间线”面板中，双击刚刚添加的 `innerGrid` 对象。内部网格的顶部和左侧网格标尺将出现，如图 11-17 所示。

8. 此时，你可以像操作 `LayoutRoot` 时那样，轻松地使用标尺添加行和列，但让我们尝试一种不同的方法。

**图 11-16.** 设置嵌套网格属性

**图 11-17.** 带有行和列标尺的嵌套网格

9. 选中 `innerGrid` 后，在“属性”面板的“搜索”框中输入 `Definitions`。这将显示 `RowDefinitions` 和 `ColumnDefinitions` 属性，如图 11-18 所示。

**图 11-18.** RowDefinition 和 ColumnDefinition 属性集合

10. 单击 `RowDefinitions (Collection)` 右侧的按钮，打开“RowDefinition 集合编辑器”对话框。

11. 单击“RowDefinition 集合编辑器”对话框底部的“添加另一个项”按钮，添加两个 `RowDefinition` 项。将第一个 `RowDefinition` 的 `Height` 属性设置为 `25 (Star)`，将第二个 `RowDefinition` 的 `Height` 属性设置为 `75 (Star)`，如图 11-19 所示。然后单击 `OK` 关闭编辑器。

**图 11-19.** 在 RowDefinition 集合编辑器中添加 RowDefinition 项

12. 在“属性”面板中，将两个 `Grids` 的 `ShowGridLines` 属性都设置为 `True`。最终的 XAML 应如下所示（同样，高度和宽度只需接近即可）：

```xml
<UserControl
    x:Class="BlendLayout.MainPage"
    Width="634" Height="480">
    <Grid x:Name="LayoutRoot" Background="White" ShowGridLines="True">
        <Grid.RowDefinitions>
            <RowDefinition Height="0.106*"/>
            <RowDefinition Height="0.788*"/>
            <RowDefinition Height="0.106*"/>
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="0.251*"/>
            <ColumnDefinition Width="0.749*"/>
        </Grid.ColumnDefinitions>
        <Grid Margin="0" Grid.Row="1" Grid.Column="1" ShowGridLines="True">
            <Grid.RowDefinitions>
                <RowDefinition Height="25*"/>
                <RowDefinition Height="75*"/>
            </Grid.RowDefinitions>
        </Grid>
    </Grid>
</UserControl>
```



</Grid.RowDefinitions>

</Grid>

</Grid>

</UserControl>

13. 按 `F5` 测试应用程序。结果应如图 11-12 所示。

如您所见，一旦熟悉了 Expression Blend 的使用，它可以为您节省大量输入工作。这使得应用程序的布局设计变得更加快速和轻松。

## 总结

在本章中，您初步了解了 Expression Blend，以及如何将其与 Visual Studio 2010 结合使用来设计 Silverlight 应用程序。您还学习了如何使用 `Grid` 布局控件为应用程序创建复杂的布局。

后续章节将介绍如何使用 Expression Blend 为 Silverlight 应用程序设置样式，以及添加变换和动画效果。

[www.it-ebooks.info](http://www.it-ebooks.info/)

