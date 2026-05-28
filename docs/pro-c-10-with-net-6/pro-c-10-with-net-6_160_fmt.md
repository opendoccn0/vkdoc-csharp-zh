# 将视图渲染为分部视图

要从控制器的操作方法中将视图渲染为分部视图，请使用`PartialView()`方法，而不是`View()`方法。例如，将`HomeController`的`Index()`操作方法更新为以下内容：

```csharp
public IActionResult Index([FromServices] IOptionsMonitor<DealerInfo> dealerMonitor)
{
    //_logger.LogAppError("Test error");
    var vm = dealerMonitor.CurrentValue;
    return PartialView(vm);
}
```

运行应用时，您将看到视图的内容，但没有任何布局（菜单、页眉、页脚等）。请确保将`Index()`方法恢复为使用`View()`方法。

分部视图也可以使用`<partial>`标签帮助器从视图中渲染，这将在下一节中演示。

## 将布局拆分为分部视图

有时布局文件会变得庞大且难以管理。管理布局的一种技术是将其拆分为一组集中的分部视图。您还需要将引用的 CSS 和 JavaScript 更新到最新版本，因为模板附带的客户端库通常落后一两个次要版本。下一节将创建分部视图，CSS 和 JavaScript 库将在本章后面更新。

### 创建分部视图

在`Shared`文件夹下创建一个名为`Partials`的新文件夹。创建三个空视图，分别命名为`_Head.cshtml`、`_JavaScriptFiles.cshtml`和`_Menu.cshtml`。

#### 头部分部视图

将布局中`<head></head>`标签之间的内容剪切并粘贴到`_Head.cshtml`文件中。

```html
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>@ViewData["Title"] - AutoLot.Mvc</title>
<link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
<link rel="stylesheet" href="~/css/site.css" />
<link rel="stylesheet" href="~/AutoLot.Mvc.styles.css" asp-append-version="true" />
```

在`_Layout.cshtml`中，将删除的标记替换为渲染新分部视图的调用：

```html
<head>
    <partial name="Partials/_Head"/>
</head>
```

`<partial>`标签是标签帮助器的另一个示例。`name`属性是分部视图的名称，路径从视图的当前目录开始（省略`.cshtml`扩展名），在本例中为`Views\Shared`。

#### 菜单分部视图

对于菜单分部视图，剪切`<header></header>`标签（不是`<head></head>`标签）之间的所有标记，并将其粘贴到`_Menu.cshtml`文件中。更新`_Layout`以渲染菜单分部视图。

```html
<header>
    <partial name="Partials/_Menu"/>
</header>
```

#### JavaScript 文件分部视图

此时的最后一步是剪切 JavaScript 文件的`<script>`标签，并将其粘贴到`_JavaScriptFiles`分部视图中。确保保留`RenderSection`标签。以下是`_JavaScriptFiles`分部视图的内容：

```html
<script src="~/lib/jquery/dist/jquery.min.js"></script>
<script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script src="~/js/site.js" asp-append-version="true"></script>
```

以下是`_Layout.cshtml`文件的当前标记：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <partial name="Partials/_Head" />
</head>
<body>
    <header>
        <partial name="Partials/_Menu" />
    </header>
    <div class="container">
        <main role="main" class="pb-3">
            @RenderBody()
        </main>
    </div>
    <footer class="border-top footer text-muted">
        <div class="container">
            &copy; 2021 - AutoLot.Mvc - <a asp-area="" asp-controller="Home" asp-action="Privacy">隐私</a>
        </div>
    </footer>
    <partial name="Partials/_JavaScriptFiles" />
    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>
```

页脚使用了锚点标签帮助器属性（`asp-area`/`asp-controller`/`asp-action`），这将在本章后面介绍。

## 向视图发送数据

有多种方式可以向视图发送数据。当视图是强类型时，可以在渲染视图时发送数据（无论是通过操作方法还是通过`<partial>`标签帮助器）。

在继续之前，将以下全局 using 语句添加到`GlobalUsings.cs`文件中：

```csharp
global using AutoLot.Mvc.Models;
global using AutoLot.Models.Entities;
```