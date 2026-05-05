# 第 3 章 — SILVERLIGHT 中的布局管理

***图 3-9.** 水平方向的 `StackPanel` 控件*

6. 请注意，所有按钮都紧挨在一起，这不太美观。你可以通过使用它们的 `Margin` 属性轻松地将它们隔开。此外，你可以通过将 `StackPanel` 控件的 `HorizontalAlignment` 属性设置为 `Center` 来使按钮居中。`HorizontalAlignment` 的其他选项包括 `Left`、`Right` 和 `Stretch`（它会将内容向左右两侧拉伸）。进行以下更改以调整按钮：

```
<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
        <Button Width="100" Height="30" Content="Button 1"
                Margin="5"></Button>
        <Button Width="100" Height="30" Content="Button 2"
                Margin="5"></Button>
        <Button Width="100" Height="30" Content="Button 3"
                Margin="5"></Button>
    </StackPanel>
</Grid>
```

7. 完成这些更改后，你的按钮将整齐地分布在应用程序的中央，如图 3-10 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00106.jpeg)

