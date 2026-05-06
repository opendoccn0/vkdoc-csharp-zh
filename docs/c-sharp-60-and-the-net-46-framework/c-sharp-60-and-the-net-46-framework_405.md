# 详细信息视图

`Details.cshtml` 视图需要做的改动不多。与 `Index.cshtml` 视图一样，`Details.cshtml` 视图也使用了 `DisplayNameFor()` 和 `DisplayFor()` HTML 辅助方法。由于你更新了 `AutoLotDAL`，“宠物名称”的更改也延续到了此视图。

因此，你在此页面上唯一需要做的就是删除 `TimeStamp` 行。

## 使用 Bootstrap 更新视图

首先删除 `<h2>Details</h2>` 和 `<h4>Inventory</h4>` 行，并在顶部替换为以下内容：

```
<div class="well well-sm"><h1>库存详细信息</h1></div>
```

接下来，更新“编辑”和“返回列表”链接以使用 GlyphIcon，并添加一个“删除”链接。更新后的标记如下所示，更新后的页面如图 34-21 所示：

```
<a href="@Url.Action("Edit", new {id = Model.CarId})">
  <span class="glyphicon glyphicon-edit"></span>&nbsp;编辑
</a> &nbsp;|&nbsp;
<a href="@Url.Action("Delete", new {id = Model.CarId})">
  <span class="glyphicon glyphicon-trash"></span>&nbsp;删除
</a> &nbsp;|&nbsp;
<a href="@Url.Action("Index", new {id = Model.CarId})">
  <span class="glyphicon glyphicon-list"></span>&nbsp;返回列表
</a>
```

![9781484213339_Fig34-21.jpg](img/image02084.jpeg)

图 34-21. 更新后的详细信息视图

