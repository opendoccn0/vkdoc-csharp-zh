# 第 16 章 ■ 模型模板

*表 16-2. MVC 脚手架模板化 HTML 辅助方法*

| **辅助方法** | **示例** | **描述** |
| --- | --- | --- |
| `DisplayForModel` | `Html.DisplayForModel()` | 渲染整个模型对象的只读视图 |
| `EditorForModel` | `Html.EditorForModel()` | 为整个模型对象渲染编辑器元素 |
| `LabelForModel` | `Html.LabelForModel()` | 渲染一个引用整个模型对象的 HTML `<label>`元素 |

清单 16-5 展示了一个使用这些辅助方法之一`EditorForModel`的视图。

*清单 16-5. 使用脚手架模板化 HTML 辅助方法*

```html
@model MVCApp.Models.Person

@{

ViewBag.Title = "Index";

}

<h4>Person</h4>

@Html.EditorForModel()
```

此辅助方法为模型对象中的属性生成 HTML 标签和编辑器元素；我们不需要将模型作为参数传递给辅助方法，因为它由辅助方法直接从视图中读取。图 16-3 展示了渲染后的视图。

![Image 166](img/index-541_1.png)

