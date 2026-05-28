# 什么是 Silverlight？

正如我在上一节中解释的那样，所有 RIA 都有一个共同特点：一个位于用户和服务器之间的客户端运行时。对于微软的 RIA 解决方案而言，Silverlight 就是这个客户端运行时。具体来说，Silverlight 是一个跨平台、跨浏览器的插件，它在一个可插入 HTML 页面的画布上渲染用户界面和图形资源。
用于定义 Silverlight 画布的标记语言称为可扩展应用程序标记语言（`XAML`，发音为“zammel”）。`XAML` 是一种基于 XML 的语言，在某些方面与 HTML 类似。
与 HTML 一样，`XAML` 定义了哪些元素出现以及这些元素的布局。然而，与 HTML 不同的是，`XAML` 远不止于简单的元素定义和布局。使用 `XAML`，您还可以指定时间线、变换、动画和事件。
以下是用 `XAML` 定义的 Silverlight 画布示例：
```xml
<UserControl
    x:Class="FirstLookXaml.MainPage"
    Width="640" Height="480">
    <Canvas x:Name="LayoutRoot" Background="White">
        <Rectangle Height="119" Canvas.Left="75" Stroke="Black"
            Canvas.Top="92" Width="183"/>
        <Ellipse Height="119" Canvas.Left="347" Stroke="Black"
            Canvas.Top="92" Width="189"/>
        <Button Content="XAML Rocks!" Height="43" Canvas.Left="233"
            Canvas.Top="285" Width="161"/>
    </Canvas>
</UserControl>
```
图 1-6 显示了在 `Microsoft Expression Blend`（用于编辑和创建 Silverlight 应用程序 `XAML` 的设计工具）中的这个画布。您可以看到，这段 `XAML` 仅仅在画布上定义了一个矩形，以及与该矩形关联的属性，包括其名称、位置、大小、颜色和边框。
**图 1-6.** `Microsoft Expression Blend` 中的基本 `XAML` 画布
这个简单的例子只是为了让你对 `XAML` 的样子有个概念。你将在后续章节中了解更多关于 `XAML` 的知识。现在，让我们继续看看 Silverlight 的优势。