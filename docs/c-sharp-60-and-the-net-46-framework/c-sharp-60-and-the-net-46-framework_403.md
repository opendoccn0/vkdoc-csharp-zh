# 更新表格

接下来，你需要更新表格。Bootstrap 中的默认表格类添加了一些基本的设计元素，包括分隔线。你还可以添加其他内置样式，如表 34-10 所示。

表 34-10. 表格样式选项

| 样式 | 含义 |
| --- | --- |
| `.table` | 这是基础表格样式。它添加了分隔线和适中的内边距。 |
| `.table-striped` | 为表格添加斑马条纹效果（想象一下绿色条纹）。在 Internet Explorer 8 中不可用。 |
| `.table-bordered` | 为表格中的每个单元格添加边框。 |
| `.table-hover` | 为表格添加悬停高亮效果。 |
| `.table-condensed` | 将单元格内边距减半。 |
| `.table-responsive` | 使表格在移动设备上更具响应性。 |

将除`table-condensed`之外的所有样式添加到`<table>`的 class 属性中，并在下一行添加一个带有文本“车辆列表”的`<caption>`标签，如下所示：

```
<table class="table table-striped table-responsive table-hover table-bordered">
    <caption>车辆列表</caption>
```

图 34-18 展示了最终的 UI。

![9781484213339_Fig34-18.jpg](img/image02081.jpeg)

图 34-18. 更新后的表格 UI

