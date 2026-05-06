# 第 16 章 ■ 模型模板

*图 16-3. 为整个视图模型对象生成编辑器*

模板化辅助方法是一个有用且方便的功能。然而，正如我们将看到的，我们经常需要调整它们的操作方式，以获得我们精确需要的结果——在使用脚手架辅助方法时尤其如此。在接下来的章节中，我们将向您展示使用模板化辅助方法微调其行为的不同技术。

### 样式化生成的 HTML

当我们使用模板化辅助方法创建编辑器时，生成的 HTML 元素包含有用的`class`属性值，我们可以使用这些值来样式化输出。例如，此辅助方法：

```html
@Html.EditorFor(m => m.BirthDate)
```

生成以下 HTML：

```html
<input class="text-box single-line" id="BirthDate" name="BirthDate" type="text"

value="25/02/1975 00:00:00" />
```

当我们为整个模型对象生成编辑器时，如下所示：

```html
@Html.EditorForModel()
```

![Image 167](img/index-542_1.png)

