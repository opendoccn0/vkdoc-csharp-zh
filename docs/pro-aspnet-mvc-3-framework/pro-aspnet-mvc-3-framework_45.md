# 第 16 章 ■ 模型模板

正如我们所料，现在我们有了允许用户查看值但不能编辑它们的 HTML。

鉴于大多数 MVC 应用程序主要涉及显示或编辑数据，模板化辅助方法非常方便。表 16-1 展示了 MVC 框架支持的不同内置模板化辅助方法。

*表 16-1. MVC 模板化 HTML 辅助方法*

| **辅助方法** | **示例** | **描述** |
| --- | --- | --- |
| `Display` | `Html.Display("FirstName")` | 渲染指定模型属性的只读视图，根据属性的类型和元数据选择 HTML 元素 |
| `DisplayFor` | `Html.DisplayFor(x => x.FirstName)` | 上一个辅助方法的强类型版本 |
| `Editor` | `Html.Editor("FirstName")` | 为指定的模型属性渲染编辑器，根据属性的类型和元数据选择 HTML 元素 |
| `EditorFor` | `Html.EditorFor(x => x.FirstName)` | 上一个辅助方法的强类型版本 |
| `Label` | `Html.Label("FirstName")` | 渲染一个引用指定模型属性的 HTML `<label>`元素 |
| `LabelFor` | `Html.LabelFor(x => x.FirstName)` | 上一个辅助方法的强类型版本 |
| `DisplayText` | `Html.DisplayText("FirstName")` | 绕过所有模板，渲染指定模型属性的简单字符串表示 |
| `DisplayTextFor` | `Html.DisplayTextFor(x => x.FirstName)` | 上一个辅助方法的强类型版本 |

表 16-1 中的辅助方法为单个模型属性生成 HTML，但 MVC 辅助方法还包括为模型对象中*所有*属性生成 HTML 的辅助方法。此过程称为*脚手架*，通过它，我们可以为模型对象创建完整的视图或编辑器，而无需显式处理显示的各个元素。（这是*运行时*脚手架，不同于用预准备方法填充控制器的开发脚手架）。表 16-2 描述了这些脚手架辅助方法。

