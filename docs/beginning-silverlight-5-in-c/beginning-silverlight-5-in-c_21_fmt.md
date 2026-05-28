# 第 3 章 — SILVERLIGHT 中的布局管理

- 在该嵌套的 `StackPanel` 内部，包含三个按钮，标签分别为 `Button Middle 1`、`Button Middle 2` 和 `Button Middle 3`。
- 所有按钮的 `Margin` 属性都应设置为 `5`，`Height` 设置为 `30`，`Width` 设置为 `100`。

以下是更新后的源代码：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
        <Button Width="100"
                Height="30"
                Content="Button Left"
                Margin="5" />
        <StackPanel VerticalAlignment="Center">
            <Button Width="100"
                    Height="30"
                    Content="Button Middle 1"
                    Margin="5"></Button>
            <Button Width="100"
                    Height="30"
                    Content="Button Middle 2"
                    Margin="5"></Button>
            <Button Width="100"
                    Height="30"
                    Content="Button Middle 3"
                    Margin="5"></Button>
        </StackPanel>
        <Button Width="100"
                Height="30"
                Content="Button Right"
                Margin="5"></Button>
    </StackPanel>
</Grid>
```

这段代码的酷炫结果如图 `3-11` 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00007.jpeg)

![](img/00274.jpeg)

![](img/00187.jpeg)

![](img/00047.jpeg)

![](img/00272.jpeg)

![](img/00222.png)