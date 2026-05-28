# Car 类的 cshtml 文件

如果找不到自定义模板，则会通过反射来渲染标记。搜索路径从 `Views\{CurrentControllerName}\DisplayTemplates` 文件夹开始，如果未找到，则会在 `Views\Shared\DisplayTemplates` 文件夹中查找。显示模板不必与类名匹配。如果模板和类名不相同，则必须将模板的名称传递给 `DisplayFor()`/`DisplayForModel()` 方法。

> **注意** 本章稍后将深入介绍 `DisplayFor()`/`DisplayForModel()` 方法。目前，只需知道 `DisplayFor()` 方法接受一个表达式，用于显示视图所绑定模型上的属性。而 `DisplayForModel()` 方法则用于显示整个模型。

## DateTime 显示模板

在 `Views\Shared` 文件夹下创建一个名为 `DisplayTemplates` 的新文件夹。在该文件夹中添加一个名为 `DateTime.cshtml` 的新视图。清除所有生成的代码和注释，并将其替换为以下内容：

```
@model DateTime?

@if (Model == null)
{
    @:Unknown
}
else
{
    if (ViewData.ModelMetadata.IsNullableValueType)
    {
        @:@(Model.Value.ToString("d"))
    }
    else
    {
        @:@(((DateTime)Model).ToString("d"))
    }
}
```

请注意，用于强类型化视图的 `@model` 指令使用的是小写 `m`。在 Razor 中引用模型的赋值时，则使用大写 `M`。在此示例中，模型定义可为 null。如果传递给视图的模型值为 `null`，则模板会显示单词 `Unknown`。否则，它会使用可为 null 类型的 `Value` 属性或实际模型本身，以短日期格式显示日期。

## Car 显示模板

在 `Views` 目录下创建一个名为 `Cars` 的新目录，并在 `Cars` 目录下添加一个名为 `DisplayTemplates` 的目录。在该文件夹中添加一个名为 `Car.cshtml` 的新视图。清除所有生成的代码和注释，并将其替换为以下显示 `Car` 实体的代码：

```
@model AutoLot.Models.Entities.Car

<dl class="row">
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.MakeId)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.MakeNavigation.Name)
    </dd>
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.Color)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.Color)
    </dd>
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.PetName)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.PetName)
    </dd>
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.Price)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.Price)
    </dd>
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.DateBuilt)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.DateBuilt)
    </dd>
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.IsDrivable)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.IsDrivable)
    </dd>
</dl>
```

`DisplayNameFor()` HTML 帮助器会显示属性的名称，除非该属性使用了 `Display(Name="")` 或 `DisplayName("")` 特性进行修饰，在这种情况下，会使用显示值。`DisplayFor()` 方法会显示表达式中指定的模型属性的值。请注意，这里使用了 `MakeNavigation` 导航属性来获取制造商名称。

## 带颜色的 Car 显示模板

将 `Car.cshtml` 视图复制到 `Cars\DisplayTemplates` 目录中的另一个名为 `CarWithColors.cshtml` 的视图。区别在于，此模板会根据模型的 `Color` 属性值更改 *Color* 文本的颜色。将新模板中 `Color` 的 `<dd>` 标签更新为以下内容：

```
<dd class="col-sm-10" style="color:@Model.Color">
    @Html.DisplayFor(model => model.Color)
</dd>
```

要使用此模板而不是 `Car.cshtml` 模板，请使用模板名称调用 `DisplayForModel()`（注意，位置规则仍然适用）。

```
@Html.DisplayForModel("CarWithColors")
```

## EditorTemplates 文件夹

`EditorTemplates` 文件夹与 `DisplayTemplates` 文件夹的工作方式相同，区别在于这些模板用于编辑。

## 汽车编辑模板

在 `Views\Cars` 目录下创建一个名为 `EditorTemplates` 的新目录。在该文件夹中添加一个名为 `Car.cshtml` 的新视图。清除所有生成的代码和注释，并将其替换为以下代码，这些代码表示编辑 `Car` 实体的标记：

```html
@model Car

<div asp-validation-summary="All" class="text-danger"></div>

<div>
    <label asp-for="MakeId" class="col-form-label"></label>
    <select asp-for="MakeId" class="form-control" asp-items="@ViewBag.LookupValues"></select>
    <span asp-validation-for="MakeId" class="text-danger"></span>
</div>

<div>
    <label asp-for="Color" class="col-form-label"></label>
    <input asp-for="Color" class="form-control"/>
    <span asp-validation-for="Color" class="text-danger"></span>
</div>

<div>
    <label asp-for="PetName" class="col-form-label"></label>
    <input asp-for="PetName" class="form-control" />
    <span asp-validation-for="PetName" class="text-danger"></span>
</div>

<div>
    <label asp-for="Price" class="col-form-label"></label>
    <input asp-for="Price" class="form-control"/>
    <span asp-validation-for="Price" class="text-danger"></span>
</div>

<div>
    <label asp-for="DateBuilt" class="col-form-label"></label>
    <input asp-for="DateBuilt" class="form-control"/>
    <span asp-validation-for="DateBuilt" class="text-danger"></span>
</div>

<div>
    <label asp-for="IsDrivable" class="col-form-label"></label>
    <input asp-for="IsDrivable" />
    <span asp-validation-for="IsDrivable" class="text-danger"></span>
</div>
```

编辑器模板使用了多个标签助手（`asp-for`、`asp-items`、`asp-validation-for`和`asp-validation-summary`）。这些将在本章后面介绍。

编辑器模板通过`EditorFor()`/`EditorForModel()` HTML 助手调用。与显示模板类似，这些方法会查找以正在显示的类型命名的视图（例如`Car.cshtml`）或传递给方法的视图名称。

## 视图 CSS 隔离

CSS 隔离是 ASP.NET Core 6 中的一个新功能，它支持视图特定的 CSS 文件。例如，默认模板会创建一个`_Layout.cshtml.css`文件以及`_Layout.cshtml`文件。`_Layout.cshtml.css`中的 CSS 以及任何视图特定文件（例如`Index.cshtml.css`）中的 CSS 会被合并到一个名为`{assembly_name}.styles.css`的文件中。该文件会被加载到发送给浏览器的渲染内容中。如果你检查`wwwroot\css`目录中的`site.css`文件，你会发现它非常小。在 ASP.NET Core 6 模板中，大部分默认 CSS 已被移入`_Layout.cshtml.css`文件。

接下来，右键单击`\Views\Home`目录，选择“添加” ➤ “新建项”，在左侧导航栏中导航到“ASP.NET Core/Web/Content”，选择“样式表”并将其命名为`Index.cshtml.css`。将内容更新为以下代码：

```css
h1 {
    background-color: blue;
}
```

当你运行应用程序时，你会看到主页上“Welcome”文本的背景变为蓝色。现在，通过单击菜单中的链接导航到“隐私”页面，你会看到该页面的标题没有蓝色背景。

当你检查开发者工具中的源代码时，你会看到`site.css`文件（位于`css`文件夹中）以及`AutoLot.Mvc.Styles.css`文件，后者将`_Layout.cshtml.css`和`Index.cshtml.css`视图中的 CSS 合并到了根目录。打开合并后的文件，你会看到所有 CSS 选择器都带有属性选择器。每个文件都会在其定义的 CSS 中添加一个生成的属性选择器。例如，`Index.cshtml.css`文件的 CSS 如下所示：

```css
h1[b-7wgwza0zra] {
    background-color: blue;
}
```

这些属性用于标记该 CSS 文件作用域内的元素。如果你检查元素，并导航到`Index`视图中的`<h1>`标签，你会在生成的 HTML 上看到该属性：

```html
<h1 b-7wgwza0zra="" class="display-4">Welcome</h1>
```