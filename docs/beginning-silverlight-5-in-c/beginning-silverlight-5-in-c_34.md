# 3. 接下来，你需要将 `ToggleButton` 的 `IsEnabled` 属性绑定到 `CheckBox` 的 `IsChecked` 属性。你可以使用本章前面介绍的单向绑定来实现。将 `ElementName` 设置为 `EnableButton`，即你为 `CheckBox` 指定的名称。更新后的源代码现在应如下所示：

```
<Grid x:Name="LayoutRoot" Background="White">
    <StackPanel Margin="20">
        <ToggleButton
            Margin="5" Content="点击切换"
            IsEnabled="{Binding IsChecked, Mode=OneWay,
                ElementName=EnableButton}" />
        <CheckBox
            x:Name="EnableButton" IsChecked="true"
            Margin="5" Content="启用按钮" />
    </StackPanel>
</Grid>
```

