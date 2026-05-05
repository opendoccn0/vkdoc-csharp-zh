# 2. 编辑 `MainPage.xaml` 文件，在根 `Grid` 中添加一个 `StackPanel`。在该 `StackPanel` 中放置一个 `ToggleButton` 和一个名为 `EnableButton` 的 `CheckBox`，使 `ToggleButton` 位于 `CheckBox` 上方。为 `StackPanel` 添加 20 的外边距，为 `ToggleButton` 和 `CheckBox` 添加 5 的外边距，以在控件之间增加一些间距。页面代码如下：

```
<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel Margin="20">
        <ToggleButton Margin="5" Content="点击切换" />
        <CheckBox
            x:Name="EnableButton" IsChecked="true"
            Margin="5" Content="启用按钮" />
    </StackPanel>
</Grid>
```

