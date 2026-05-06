# 第 16 章 ■ 模型模板

```csharp
public enum Role {

Admin,

User,

Guest

}
```

作为模板化辅助方法的一个简单示例，清单 16-2 中的视图强类型化为`Person`视图模型，并使用模板辅助方法来显示和创建编辑器。

*清单 16-2. 使用模板化 HTML 辅助方法的视图*

```html
@model MVCApp.Models.Person

@{

ViewBag.Title = "Index";

}

<h4>Person</h4>

<div class="field">

<label>Name:</label>

@Html.EditorFor(x => x.FirstName)

@Html.EditorFor(x => x.LastName)

</div>

<div class="field">

<label>Approved:</label>

@Html.EditorFor(x => x.IsApproved)

</div>
```

此清单使用了`Html.EditorFor`辅助方法，该方法会生成一个用于编辑属性的 HTML 元素。图 16-1 展示了渲染该视图的效果。

*图 16-1. 使用模板化编辑器渲染视图*

清单 16-3 展示了已生成的 HTML。

![Image 165](img/index-538_1.png)

