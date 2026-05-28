# 创建视图

为了创建 `Index` 操作方法的默认视图，我创建了一个 `Views/Home` 文件夹，并在其中添加了一个名为 `Index.cshtml` 的 MVC 视图页面文件，并向其中添加了列表 5-5 中所示的内容。

```html
@model Razor.Models.Product
@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width" />
<title>Index</title>
</head>
<body>
Content will go here
</body>
</html>
```

*列表 5-5. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容*

在接下来的章节中，我将介绍 Razor 视图的不同部分，并演示一些可以用它完成的不同操作。在学习 Razor 时，牢记视图的存在是为了向用户展示模型的一个或多个部分——这意味着生成显示从一个或多个对象检索到的数据的 HTML。如果你记住我一直在尝试构建一个可以发送到客户端的 HTML 页面，那么 Razor 所做的一切就都说得通了。如果你运行该应用程序，你将看到图 5-1 中所示的简单输出。

![A338050_6_En_5_Fig1_HTML.jpg](img/A338050_6_En_5_Fig1_HTML.jpg)
*图 5-1. 运行示例应用程序*

## 使用模型对象

让我们从 `Index.cshtml` 视图文件中的第一行开始：

```html
...
@model Razor.Models.Product
...
```

Razor 表达式以 `@` 字符开头。在这种情况下，`@model` 表达式声明了将从操作方法传递给视图的模型对象的类型。这允许我通过 `@Model` 引用视图模型对象的方法、字段和属性，如列表 5-6 所示，该列表显示了对 `Index` 视图的一个简单添加。

```html
@model Razor.Models.Product
@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width" />
<title>Index</title>
</head>
<body>
@Model.Name
</body>
</html>
```

*列表 5-6. 在 `Index.cshtml` 文件中引用视图模型对象属性*

> **注意：** 请注意，我使用 `@model`（小写 `m`）声明视图模型对象类型，并使用 `@Model`（大写 `M`）访问 `Name` 属性。当你开始使用 Razor 时，这有点令人困惑，但它很快就会变得得心应手。

如果你运行该应用程序，你将看到图 5-2 中所示的输出。

![A338050_6_En_5_Fig2_HTML.jpg](img/A338050_6_En_5_Fig2_HTML.jpg)
*图 5-2. 在视图中读取属性值的效果*

使用 `@model` 表达式指定类型的视图称为`强类型视图`。当你在 `@Model` 后输入句点时，Visual Studio 能够使用 `@model` 表达式弹出成员名称的建议，如图 5-3 所示。

![A338050_6_En_5_Fig3_HTML.jpg](img/A338050_6_En_5_Fig3_HTML.jpg)
*图 5-3. Visual Studio 基于 `@Model` 表达式提供成员名称建议*

Visual Studio 的成员名称建议有助于避免 Razor 视图中的错误。如果你愿意，可以忽略这些建议，Visual Studio 会突出显示成员名称的问题，以便你进行更正，就像处理常规的 C# 类文件一样。你可以在图 5-4 中看到一个问题突出显示的示例，其中我尝试引用 `@Model.NotARealProperty`。Visual Studio 已经意识到我在模型类型中指定的 `Product` 类没有这样的属性，并在编辑器中突出显示了一个错误。

![A338050_6_En_5_Fig4_HTML.jpg](img/A338050_6_En_5_Fig4_HTML.jpg)
*图 5-4. Visual Studio 报告 `@Model` 表达式的问题*

## 使用视图导入

当我在 `Index.cshtml` 文件的开头定义模型对象时，我必须包含包含模型类的命名空间，如下所示：

```html
...
@model Razor.Models.Product
...
```

默认情况下，强类型 Razor 视图中引用的所有类型都必须使用命名空间限定。当唯一的类型引用是模型对象时，这没什么大不了的，但在编写更复杂的 Razor 表达式（例如我将在本章后面描述的表达式）时，它会使视图更难阅读。

你可以通过向项目添加`视图导入文件`来指定一组应搜索类型的命名空间。视图导入文件放置在 `Views` 文件夹中，并命名为 `_ViewImports.cshtml`。

> **注意：** `Views` 文件夹中名称以下划线（`_` 字符）开头的文件不会返回给用户，这允许文件名区分你想要渲染的视图和支持它们的文件。视图导入文件和布局（我稍后将描述）以下划线为前缀。

要创建视图导入文件，请在解决方案资源管理器中右键单击 `Views` 文件夹，从弹出菜单中选择**添加 ➤ 新建项**，然后从 ASP.NET 类别中选择 **MVC 视图导入页面**模板，如图 5-5 所示。

![A338050_6_En_5_Fig5_HTML.jpg](img/A338050_6_En_5_Fig5_HTML.jpg)
*图 5-5. 创建视图导入文件*

Visual Studio 会自动将文件名设置为 `_ViewImports.cshtml`，单击**添加**按钮将创建该文件。添加列表 5-7 中所示的表达式。

```csharp
@using Razor.Models
```

*列表 5-7. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容*

应搜索 Razor 视图中使用的类的命名空间使用 `@using` 表达式指定，后跟命名空间。在列表 5-7 中，我为包含示例应用程序中模型类的 `Razor.Models` 命名空间添加了一个条目。

现在 `Razor.Models` 命名空间已包含在视图导入文件中，我可以从 `Index.cshtml` 文件中删除该命名空间，如列表 5-8 所示。

```html
@model Product
@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width" />
<title>Index</title>
</head>
<body>
@Model.Name
</body>
</html>
```

*列表 5-8. 在 `Index.cshtml` 文件中引用不带命名空间的模型类*

> **提示：** 你也可以向单个视图文件添加 `@using` 表达式，这允许在单个视图中使用不带命名空间的类型。

## 使用布局

`Index.cshtml` 视图文件中还有另一个重要的 Razor 表达式：

```html
...
@{
Layout = null;
}
...
```

这是一个 Razor 代码块的示例，它允许我在视图中包含 C# 语句。代码块以 `@{` 开头，以 `}` 结尾，其中包含的语句会在视图渲染时被求值。

该代码块将 `Layout` 属性的值设置为 `null`。在 MVC 应用程序中，Razor 视图会被编译成 C# 类，而所使用的基类定义了 `Layout` 属性。我将在第 21 章中向你展示这一切是如何工作的，但将 `Layout` 属性设置为 `null` 的效果是告诉 MVC，该视图是自包含的，并将渲染客户端所需的所有内容。

自包含视图对于简单的示例应用来说没问题，但一个真实项目可能包含数十个视图，并且某些视图会包含共享内容。在视图中重复共享内容会变得难以管理，尤其是当你需要做出更改，并且必须找到所有需要修改的视图时。

更好的方法是使用 Razor 布局，它是一个包含通用内容的模板，可以应用于一个或多个视图。当你对布局进行更改时，该更改将自动影响所有使用它的视图。

## 创建布局

布局通常由多个控制器使用的视图共享，并存储在名为 `Views/Shared` 的文件夹中，这是 Razor 在尝试查找文件时会查找的位置之一。要创建布局，请创建 `Views/Shared` 文件夹，右键单击它，然后从弹出菜单中选择“添加” ➤ “新建项”。从 ASP.NET 类别中选择“MVC 视图布局页”模板，并将文件名设置为 `_BasicLayout.cshtml`，如图 5-6 所示。单击“添加”按钮创建文件。（与视图导入文件一样，布局文件的名称以下划线开头。）

![A338050_6_En_5_Fig6_HTML.jpg](img/A338050_6_En_5_Fig6_HTML.jpg)

图 5-6. 创建布局

列表 5-9 显示了 Visual Studio 在创建文件时添加的 `_BasicLayout.cshtml` 文件的初始内容。

```
@ViewBag.Title

@RenderBody()

列表 5-9. _BasicLayout.cshtml 文件的初始内容
```

布局是视图的一种特殊形式，我在列表中高亮显示了 `@` 表达式。对 `@RenderBody` 方法的调用会将操作方法指定的视图内容插入到布局标记中。布局中的另一个 Razor 表达式会查找名为 `ViewBag.Title` 的属性，以便设置 `title` 元素的内容。`ViewBag` 是一个方便的功能，允许数据值在应用程序中传递，在此例中，是在视图及其布局之间传递。当我将布局应用于视图时，你将看到它是如何工作的。

布局中的 HTML 元素将应用于任何使用它的视图，从而为定义通用内容提供模板。在列表 5-10 中，我向布局添加了一些简单的标记，以便其模板效果更加明显。

```
@ViewBag.Title

#mainDiv {
padding: 20px;
border: solid medium black;
font-size: 20 pt
}

Product Information

@RenderBody()

列表 5-10. 向 _BasicLayout.cshtml 文件添加内容
```

我添加了一个 header 元素以及一些 CSS 来设置包含 `@RenderBody` 表达式的 `div` 元素内容的样式，只是为了明确哪些内容来自布局，哪些来自视图。

## 应用布局

要将布局应用于视图，我需要设置 `Layout` 属性的值，并移除现在将由布局提供的 HTML，例如 `html`、`head` 和 `body` 元素，如列表 5-11 所示。

```
@model Product
@{
Layout = "_BasicLayout";
ViewBag.Title = "Product Name";
}
Product Name: @Model.Name
列表 5-11. 在 Index.cshtml 文件中应用布局
```

`Layout` 属性指定了将用于视图的布局文件的名称，不带 `cshtml` 文件扩展名。Razor 将在 `/Views/Home` 和 `Views/Shared` 文件夹中查找指定的布局文件。

我还在列表中设置了 `ViewBag.Title` 属性。当视图被渲染时，布局将使用该属性来设置 `title` 元素的内容。

即使对于这样一个简单的应用程序，视图的转换也是巨大的。布局包含了任何 HTML 响应所需的所有结构，这使得视图可以只专注于向用户呈现数据的动态内容。当 MVC 处理 `Index.cshtml` 文件时，它会应用布局来创建一个统一的 HTML 响应，如图 5-7 所示。

![A338050_6_En_5_Fig7_HTML.jpg](img/A338050_6_En_5_Fig7_HTML.jpg)

图 5-7. 将布局应用于视图的效果

## 使用视图起始文件

我仍然有一个小问题需要解决，那就是我必须在每个视图中指定我想要的布局文件。因此，如果我需要重命名布局文件，我将不得不找到所有引用它的视图并进行更改，这将是一个容易出错的过程，并且与贯穿 MVC 开发的易于维护的总体主题相悖。

我可以通过使用视图起始文件来解决这个问题。当渲染视图时，MVC 会查找一个名为 `_ViewStart.cshtml` 的文件。该文件的内容将被视为包含在视图文件本身中，我可以利用此功能自动设置 `Layout` 属性的值。

要创建视图起始文件，请右键单击 `Views` 文件夹，从弹出菜单中选择“添加” ➤ “新建项”，然后从 ASP.NET 类别中选择“MVC 视图起始页”模板，如图 5-8 所示。

![A338050_6_En_5_Fig8_HTML.jpg](img/A338050_6_En_5_Fig8_HTML.jpg)

图 5-8. 创建视图起始文件

Visual Studio 会自动将文件名设置为 `_ViewStart.cshtml`，单击“添加”按钮将创建文件，其初始内容如列表 5-12 所示。

```
@{
Layout = "_Layout";
}
列表 5-12. _ViewStart.cshtml 文件的初始内容
```

为了将我的布局应用于应用程序中的所有视图，我更改了分配给 `Layout` 属性的值，如列表 5-13 所示。

```
@{
Layout = "_BasicLayout";
}
列表 5-13. 在 _ViewStart.cshtml 文件中应用默认视图
```

由于视图起始文件包含了 `Layout` 属性的值，我可以从 `Index.cshtml` 文件中移除相应的表达式，如列表 5-14 所示。

```
@model Product
@{
ViewBag.Title = "Product Name";
}
Product Name: @Model.Name
列表 5-14. 更新 Index.cshtml 文件以反映视图起始文件的使用
```

我不需要指定要使用视图起始文件。MVC 会自动定位该文件并使用其内容。视图文件中定义的值具有更高优先级，这使得覆盖视图起始文件变得容易。

你还可以使用多个视图起始文件来为应用程序的不同部分设置默认值。Razor 会查找最接近正在处理的视图的视图起始文件，这意味着你可以通过向 `Views/Home` 或 `Views/Shared` 文件夹添加视图起始文件来覆盖默认设置，例如。

### 警告

理解从视图文件中省略 `Layout` 属性与将其设置为 `null` 之间的区别非常重要。如果你的视图是自包含的，并且你不想使用布局，那么请将 `Layout` 属性设置为 `null`。如果你省略了 `Layout` 属性，那么 MVC 会假定你确实想要一个布局，并且应该使用它在视图起始文件中找到的值。

## 使用 Razor 表达式