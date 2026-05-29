# 在 `StackPanel` 面板中定位内容

与 `WrapPanel` 类似，`StackPanel` 控件将内容排列成一行，该行可以根据分配给 `Orientation` 属性的值水平或垂直（默认）定向。然而，不同之处在于，`StackPanel` 不会在用户调整窗口大小时尝试换行内容。相反，`StackPanel` 中的项目只会拉伸（基于其方向）以适应 `StackPanel` 本身的大小。例如，`SimpleStackPanel.xaml` 文件包含以下标记，其输出结果如图 25-4 所示：

```
<StackPanel>
  <Button Content="Button 1"/>
  <Button Content="Button 2"/>
  <Button Content="Button 3"/>
</StackPanel>
```

![A340876_8_En_25_Fig4_HTML.jpg](img/A340876_8_En_25_Fig4_HTML.jpg)

**图 25-4.** 内容的垂直堆叠

如果你将 `Orientation` 属性设置为 `Horizontal`，如下所示，则渲染输出将与图 25-5 所示匹配：

```
<StackPanel Orientation="Horizontal">
  <Button Content="Button 1"/>
  <Button Content="Button 2"/>
  <Button Content="Button 3"/>
</StackPanel>
```

![A340876_8_En_25_Fig5_HTML.jpg](img/A340876_8_En_25_Fig5_HTML.jpg)

**图 25-5.** 内容的水平堆叠

同样，与 `WrapPanel` 的情况一样，你很少会想使用 `StackPanel` 直接在窗口中排列内容。相反，你应该将 `StackPanel` 用作主面板的子面板。