# 第 16 章 ■ 模型模板

那么生成的 HTML 为我们提供了大量应用样式的机会。为`BirthDate`属性生成的 HTML 如下（我们添加了缩进以使 HTML 更易于阅读）：

```html
<div class="editor-label">

<label for="BirthDate">BirthDate</label>

</div>

<div class="editor-field">

<input class="text-box single-line" id="BirthDate" name="BirthDate" type="text"

value="25/02/1975 00:00:00" />

</div>
```

为模型中的每个属性生成类似的 HTML，不同类型的编辑器会有所变化。例如，以下是为`IsApproved`属性生成的 HTML：

```html
<div class="editor-label">

<label for="IsApproved">IsApproved</label>

</div><div class="editor-field">

<input checked="checked" class="check-box" id="IsApproved" name="IsApproved"

type="checkbox" value="true" />

<input name="IsApproved" type="hidden" value="false" />

</div>
```

使用这些类，将样式应用于生成的 HTML 是一件简单的事情。为了方便起见，`~/Content/Site.css`文件中为`editor-label`和`editor-field`类定义了 CSS 样式——您可以在本章的源代码下载中看到这些样式。我们使用这些样式来对齐标签和编辑器，如图 16-4 所示。

*图 16-4. 使用 class 属性值将样式应用于生成的编辑器元素*

