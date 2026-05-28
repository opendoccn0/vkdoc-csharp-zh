# 使用 GlyphIcons 图标

GlyphIcons 是一组随 Bootstrap 提供的图标，可用于为链接和按钮添加视觉效果。你将在 `Index` 视图的所有链接中添加图标，但首先了解一下另一个 HTML 辅助方法会有所帮助：`@Url.Action()`。`@Url.Action()` 辅助方法仅返回 *URL 部分*，而 `Html.ActionLink()` 则会创建锚点标签的完整标记。

将 `@Html.ActionLink("Create")` 这一行更新为：

```
<a href="@Url.Action("Create")">创建新车</a>
```

这会生成与 `ActionLink` 相同的 URL，但现在你可以完全控制标记。接下来，将“加号”GlyphIcon 添加到锚点标签的内容中，如下所示：

```
<a href="@Url.Action("Create")">
  <span class="glyphicon glyphicon-plus"></span>&nbsp;创建新车
</a>
```

图 34-19 展示了更新后的链接。

![9781484213339_Fig34-19.jpg](img/image02082.jpeg)

图 34-19. 带有加号 GlyphIcon 的“创建新车”链接

接下来，更新表格中的“编辑”、“详细信息”和“删除”链接，分别使用“编辑”、“列表-替代”和“垃圾桶”GlyphIcon。如下代码清单所示：

```
<a href="@Url.Action("Edit", new {id = item.CarId})">
  <span class="glyphicon glyphicon-edit"></span>&nbsp;编辑
</a> &nbsp;|&nbsp;
<a href="@Url.Action("Details", new {id = item.CarId})">
  <span class="glyphicon glyphicon-list-alt"></span>&nbsp;详细信息
</a> &nbsp;|&nbsp;
<a href="@Url.Action("Delete", new {id = item.CarId})">
  <span class="glyphicon glyphicon-trash"></span>&nbsp;删除
</a>
```

图 34-20 展示了最终页面。

![9781484213339_Fig34-20.jpg](img/image02083.jpeg)

图 34-20. 最终的 `Index` 视图