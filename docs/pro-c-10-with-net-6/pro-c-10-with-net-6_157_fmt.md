# A. Troelsen 与 P. Japikse 合著，《Pro C# 10 with .NET 6》

## 第 33 章：使用 MVC 的 Web 应用程序

```csharp
{
    return View();
}
```

**注意** 本章使用基于 Windows 的目录分隔符（`\`）。如果你使用的是非 Windows 机器，请使用适合你操作系统的目录分隔符。

系统会首先搜索以控制器命名的视图文件夹。如果找不到该视图，则会搜索`Shared`文件夹。如果仍然找不到，则会抛出异常。

若要渲染一个名称与操作方法不同的视图，请传入文件名（不带`.cshtml`扩展名）。以下代码将渲染`CustomViewName.cshtml`视图：

```csharp
public ActionResult SampleAction()
{
    return View("CustomViewName");
}
```

最后两个重载用于传入一个数据对象，该对象将成为视图的模型。第一个示例使用默认视图名称，第二个示例指定了不同的视图名称。

```csharp
public ActionResult SampleAction()
{
    var sampleModel = new SampleViewModel();
    return View(sampleModel);
}

public ActionResult SampleAction()
{
    var sampleModel = new SampleViewModel();
    return View("CustomViewName", sampleModel);
}
```

当为某个操作方法找不到视图时，其行为取决于`Program.cs`文件中顶层语句的错误处理配置。当使用开发者异常页面时，大量信息会传递到浏览器。要查看实际效果，请打开`HomeController`并添加一个新的操作方法，如下所示：

```csharp
[HttpGet]
public async Task<IActionResult> RazorSyntaxAsync()
{
    return View();
}
```

该操作方法使用`[HTTPGet]`属性进行修饰，只要请求是 HTTP Get，就将此方法设置为`/Home/RazorSyntax`路由的应用程序端点（请记住，路由引擎会移除`Async`后缀）。该方法使用`View`方法返回一个`ViewResult`。由于未指定视图名称，ASP.NET Core 将在`Views\Home`目录或`Views\Shared`目录中查找名为`RazorSyntax.cshtml`的视图。如果在任一位置都找不到该视图，则会向客户端（浏览器）返回一个异常。

![图 33-1](img/index-1502_1.jpg)

确保`appsettings.Development.json`文件中的`UseApi`标志设置为`false`，然后运行应用程序，并导航至`https://localhost:5001/Home/RazorSyntax` URL，即可看到如图 33-1 所示的开发者异常页面：

**图 33-1.** 开发者异常页面的错误消息

**注意** 本章中的示例 URL 均使用 Kestrel 和端口 5001。如果你使用带有 IIS Express 的 Visual Studio，请使用`launchsettings.json`配置文件中为 IIS 提供的 URL。

开发者异常页面提供了充足的信息来调试你的应用程序，包括包含完整堆栈跟踪的原始异常详细信息。现在，注释掉`Program.cs`文件中顶层语句的那一行，并将其替换为“标准”错误处理程序，如下所示：

```csharp
if (app.Environment.IsDevelopment())
{
    //app.UseDeveloperExceptionPage();
    app.UseExceptionHandler("/Home/Error");
    ...
}
```

再次运行应用程序，并导航至`http://localhost:5001/Home/RazorSyntax`，你将看到标准错误页面，如图 33-2 所示。

![图 33-2](img/index-1503_1.png)

**图 33-2.** 标准错误页面的错误消息

标准错误处理程序会将错误重定向到`HomeController`的`Error`操作方法：

```csharp
[ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
public IActionResult Error()
{
    return View(new ErrorViewModel { RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier });
}
```

如果你检查`\Views\Home`目录，会发现其中没有名为`Error.cshtml`的视图。该视图位于`\Views\Shared`目录中。如果你想自定义该视图，请更新该视图的内容。

完成实验错误处理流程后，记得将`Configure()`方法恢复为使用开发者异常页面：

```csharp
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    ...
}
```

有关自定义错误处理和其他可用选项的更多信息，请查阅文档：<https://docs.microsoft.com/en-us/aspnet/core/fundamentals/error-handling?view=aspnetcore-6.0>

## Razor 视图引擎与 Razor 语法

Razor 视图引擎旨在作为 Web Forms 视图引擎的改进，并使用 Razor 作为核心语言。Razor 是嵌入到视图中的服务器端代码，基于 C#，并修正了 Web Forms 视图引擎的许多不便之处。将 Razor 融入 HTML 和 CSS 后，生成的代码比使用 Web Forms 视图引擎语法更简洁、更易读。

### 入门

首先，在 `AutoLot.Mvc` 项目中右键单击 `Views\Home` 文件夹，选择 **添加** > **视图**，添加一个新视图。从“添加新基架项”对话框中选择 **Razor 视图 - 空**，并将视图命名为 `RazorSyntax.cshtml`。

Razor 视图通常通过 `@model` 指令（注意是小写 `m`）进行强类型化。通过在视图顶部添加以下内容，将新视图的类型更新为 `Car` 实体：

```razor
@model AutoLot.Models.Entities.Car
```

HTML、CSS、JavaScript 和 Razor 在 Razor 视图中协同工作。首先在页面顶部添加一个 `<h1>` 标签来添加标题：

```html
<h1>Razor Syntax</h1>
```

Razor 语句块以 `@` 符号开头，可以是自包含语句（如 `foreach`），也可以包含在大括号中，如下例所示：

```razor
@for (int i = 0; i < 15; i++)
{
    //do something
}

@{
    //Code Block
    var foo = "Foo";
    var bar = "Bar";
    var htmlString = "<ul><li>one</li><li>two</li></ul>";
}
```

要将变量的值输出到视图，只需在变量名前使用 `@` 符号。这相当于 `Response.Write()`。请注意，当直接输出到浏览器时，语句末尾没有分号。

```razor
@foo<br />
@htmlString<br />
@foo.@bar<br />
```

上一个示例（`@foo.@bar`）将两个变量用句点（`.`）连接起来。这不是通常的 C# 属性链导航的“点”表示法。它只是将两个变量输出到响应流，并在它们之间放置一个物理句点。如果需要使用“点”表示法访问变量的属性，请在变量上使用 `@`，然后正常编写代码。

```razor
@foo.ToUpper()<br/>
```

如果要输出原始 HTML，可以使用所谓的 *HTML 帮助器*。这些是 Razor 视图引擎内置的帮助器。以下是输出原始 HTML 的代码行：

```razor
@Html.Raw(htmlString)<br/>
```

<hr />

代码块可以混合标记和代码。以标记开头的行被解释为 HTML，而所有其他行被解释为代码。如果一行以*非*代码的文本开头，则必须使用内容指示符（`@:`）或 `<text></text>` 内容块指示符。请注意，行可以在两者之间来回转换。

以下是一个示例：

# Razor 语法与视图

## Razor 语法

```
@{
    @:Straight Text
    <div>Value:@Model.Id</div>
    <text>
    Lines without HTML tag
    </text>
    <br />
}
```

<hr/>

如果要转义 `@` 符号，请使用双 `@@`。Razor 也能智能处理电子邮件地址，因此它们不需要转义。如果需要 Razor 将 `@` 符号视为 Razor 令牌，请添加括号。

```
Email Address Handling:<br/>
foo@foo.com<br />
@@foo<br />
test@foo<br/>
test@(foo)<br />
```

上述代码分别输出 `foo@foo.com`、`@foo`、`test@foo` 和 `testFoo`。

Razor 注释以 `@*` 开头，以 `*@` 结尾。

```
@*
Multiline Comments
Hi.
*@
```

Razor 也支持内联函数。以下示例函数对一个字符串列表进行排序：

```
@functions {
    public static IList<string> SortList(IList<string> strings) {
        var list = from s in strings orderby s select s;
        return list.ToList();
    }
}
```

以下代码创建一个字符串列表，使用 `SortList()` 函数对其进行排序，然后将排序后的列表输出到浏览器：

```
@{
    var myList = new List<string> {"C", "A", "Z", "F"};
    var sortedList = SortList(myList);
}
```

```
@foreach (string s in sortedList)
{
    @s@:&nbsp;
}
```

<hr/>

这是另一个示例，它创建了一个可用于将字符串设置为粗体的委托：

```
@{
    Func<dynamic, object> b = @<strong>@item</strong>;
}

This will be bold: @b("Foo")
```

Razor 还包含 HTML 帮助器，这些是 ASP.NET Core 提供的方法。两个示例是 `DisplayForModel()` 和 `EditorForModel()`。前者使用反射在视图的模型上显示网页内容。后者也使用反射来创建编辑表单的 HTML（请注意，它不提供表单标签，只提供模型的标记）。HTML 帮助器将在本章后面详细讨论。

最后，ASP.NET Core 中新增了标签帮助器。标签帮助器结合了标记和代码，将在本章后面介绍。

## 视图

视图是扩展名为 `cshtml` 的特殊代码文件，使用 HTML 标记、CSS、JavaScript 和 Razor 语法的组合编写。

### Views 目录

在遵循 MVC 模式的 ASP.NET Core 项目中，视图存储在 `Views` 文件夹中。在 `Views` 文件夹的根目录下，有两个文件：`_ViewStart.cshtml` 和 `_ViewImports.cshtml`。

`_ViewStart.cshtml` 文件在任何其他视图（不包括部分视图和布局）渲染之前执行其代码。该文件通常用于为未指定布局的视图设置默认布局。布局将在“布局”部分更详细地讨论。`_ViewStart.cshtml` 文件内容如下：

```
@{
    Layout = "_Layout";
}
```

`_ViewImports.cshtml` 文件用于导入共享指令，例如 `@using` 语句。其内容适用于 `_ViewImports` 文件所在目录或子目录中的所有视图。此文件相当于 C# 代码的 `GlobalUsings.cs` 文件。为 `AutoLot.Models.Entities` 添加一个 `@using` 语句。

```
@using AutoLot.Mvc
@using AutoLot.Mvc.Models
@using AutoLot.Models.Entities
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

`@addTagHelper` 行将随标签帮助器一起介绍。

> **注意** 为什么 `_ViewStart.html`、`_ViewImports.cshtml` 和 `_Layout.cshtml` 要以下划线开头？Razor 视图引擎最初是为 WebMatrix 创建的，WebMatrix 不允许任何以下划线开头的文件被直接渲染。所有核心文件（如布局和配置文件）的名称都以下划线开头。这不是 MVC 关心的约定，因为 MVC 没有 WebMatrix 的相同问题，但下划线的传统仍然存在。

如前所述，每个控制器在 `Views` 文件夹下都有自己的目录，用于存储其特定的视图。名称与控制器名称匹配（去掉“Controller”一词）。例如，`Views\Cars` 目录保存了 `CarsController` 的所有视图。视图通常以渲染它们的操作方法命名，但名称可以更改，如前所示。

### Shared 目录

`Views` 下有一个名为 `Shared` 的特殊目录。此目录保存对所有控制器和操作都可用的视图。如前所述，如果在特定于控制器的目录中找不到请求的视图文件，则会搜索共享文件夹。

### DisplayTemplates 文件夹

`DisplayTemplates` 文件夹保存自定义模板，这些模板控制类型的渲染方式，并促进代码重用和显示一致性。当调用 `DisplayFor()`/`DisplayForModel()` 方法时，Razor 视图引擎会查找与正在渲染的类型同名的模板，例如 `Car`。