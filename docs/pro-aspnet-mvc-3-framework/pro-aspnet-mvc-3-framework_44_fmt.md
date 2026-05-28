# 第 16 章 ■ 模型模板

## 清单 16-3. 由模板化辅助方法生成的 HTML

```html
<div class="field">

<label>Name:</label>

<input class="text-box single-line" id="FirstName" name="FirstName" type="text"

value="Joe" />

<input class="text-box single-line" id="LastName" name="LastName" type="text"

value="Smith" />

</div>

<div class="field">

<label>Approved:</label>

<input checked="checked" class="check-box" id="IsApproved" name="IsApproved"

type="checkbox" value="true" /><input name="IsApproved" type="hidden" value="false" />

</div>
```

可以看到，我们指定的属性名称被用于`id`和`name`属性，为`FirstName`和`LastName`属性创建了文本输入框，并为`IsApproved`属性创建了一个复选框。

我们还可以渲染以只读形式显示模型对象值的 HTML 元素；我们使用`Html.DisplayFor`辅助方法来实现这一点，如清单 16-4 中的视图所示。

## 清单 16-4. 使用模板化辅助方法创建只读 HTML

```html
<div class="field">

<label>Name:</label>

@Html.DisplayFor(x => x.FirstName)

@Html.DisplayFor(x => x.LastName)

</div>

<div class="field">

<label>Approved:</label>

@Html.DisplayFor(x => x.IsApproved)

</div>
```

当我们渲染此视图时，会得到用于显示值的适当 HTML 元素，如图 16-2 所示。

## 图 16-2. 渲染只读 HTML 元素