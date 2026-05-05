# 第 3 章 — Silverlight 中的布局管理

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <toolkit:DockPanel Name="dockPanel1" LastChildFill="False">
        <Button Content="顶部按钮" toolkit:DockPanel.Dock="Top" />
        <Button Content="左侧按钮" toolkit:DockPanel.Dock="Left" />
        <Button Content="右侧按钮" toolkit:DockPanel.Dock="Right" />
        <Button Content="底部按钮" toolkit:DockPanel.Dock="Bottom" />
    </toolkit:DockPanel>
</Grid>
```

10. 添加此控件后，结果应如图 3-24 所示。

**图 3-24.** 放置在 `DockPanel` 中并设置顶部停靠的按钮

## 本章小结

在本章中，我们探讨了 Silverlight 中可用的五种布局控件。我们了解了 `Canvas`、`StackPanel`、`Grid`、`WrapPanel` 和 `DockPanel` 控件。在下一章中，我们将深入探讨 Silverlight 自带的表单控件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

