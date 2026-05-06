# ASP.NET Core MVC 中的 CSS 隔离与布局

这项新功能允许对网站中的 CSS 进行非常精细的控制，同时仍支持 `site.css` 文件中的通用 CSS。

一个重要的注意事项是，`{assembly_name}.styles.css` 文件仅在开发模式下运行或网站发布时生成。如果在调试时想要更改环境（例如通过 `launchSettings.json` 文件），则必须选择使用静态 Web 资产，如下所示（在 `Program.cs` 文件中）：

```
//在非部署会话中启用 CSS 隔离
if (!builder.Environment.IsDevelopment())
{
    builder.WebHost.UseWebRoot("wwwroot");
    builder.WebHost.UseStaticWebAssets();
}
```

## 布局

与 Web Forms 母版页类似，MVC 支持在视图之间共享的布局，以使网站页面具有一致的外观和风格。导航到 `Views\Shared` 文件夹并打开 `_Layout.cshtml` 文件。这是一个完整的 HTML 文件，包含 `<head>` 和 `<body>` 标签。该文件是其他视图渲染到其中的基础。布局包含导航以及任何页眉和/或页脚标记，从而使视图保持精简、简单且专注。

向下滚动文件，直到看到以下 Razor 代码行：

```
@RenderBody()
```

该行指示布局页面在何处渲染视图。现在向下滚动到结束 `</body>` 标签之前的行。以下行为布局创建了一个新节，并将其设为可选：

```
@await RenderSectionAsync("scripts", required: false)
```

通过传入 `true` 作为第二个参数，也可以将节标记为必需。它们也可以同步渲染，如下所示：

```
@RenderSection("Header",true)
```

视图文件中 `@section` 块内的任何代码和/或标记都不会通过 `@RenderBody()` 调用渲染，而是在布局的节定义位置渲染。例如，假设您有一个包含以下节实现的视图：

```
@section Scripts {
    <script src="~/lib/jquery-validation/dist/jquery.validate.js"></script>
}
```

视图中的代码会渲染到布局中，替换节定义的位置。如果布局具有以下定义：

```
<script src="~/lib/jquery/dist/jquery.min.js"></script>
<script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script src="~/js/site.js" asp-append-version="true"></script>
@await RenderSectionAsync("Scripts", required: false)
```

那么视图的节会被添加，导致以下标记被发送到浏览器：

```
<script src="~/lib/jquery/dist/jquery.min.js"></script>
<script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script src="~/js/site.js" asp-append-version="true"></script>
<script src="~/lib/jquery-validation/dist/jquery.validate.js"></script>
```

ASP.NET Core 中的两个新选项是 `@IgnoreBody()` 和 `@IgnoreSection()`。这些方法放置在布局中，将分别不渲染视图的主体或特定节。它们允许根据条件逻辑（例如安全级别）从布局中打开或关闭视图的功能。

`asp-append-version` 属性是一个标记帮助程序，将在本章后面介绍。

### 为视图指定布局

要为视图指定布局，请在视图顶部添加以下 Razor 块：

```
@{
    Layout = "_MyCustomLayout";
}
```

如果视图没有明确定义布局，则视图将在与视图相同的目录中查找 `_ViewStart.cshtml` 文件。如果同一目录中不存在该文件，则会向上搜索当前目录的每个上级目录，直到找到第一个 `_ViewStart.cshtml` 文件（无论是否定义了 `Layout`）。如果未找到，则不使用任何布局，本质上渲染的是一个分部视图。

## 分部视图

分部视图在概念上类似于 Web Forms 中的用户控件。分部视图对于封装 UI 非常有用，这有助于减少重复的代码和/或标记。分部视图不使用布局，而是注入到另一个视图中，或通过视图组件渲染（将在本章后面介绍）。



