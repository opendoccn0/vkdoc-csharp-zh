# Visual Studio 添加浏览器链接功能

Visual Studio 会向发送到浏览器的 HTML 中添加一对`script`元素，用于建立与应用程序服务器的长期 HTTP 连接，以便 Visual Studio 可以强制浏览器重新加载页面。（如果看不到`script`元素，请确保在图 6-18 所示的菜单中选中了**启用浏览器链接**）。清单 6-16 展示了对`Index`视图的修改，这将演示使用浏览器链接的效果。

![A338050_6_En_6_Fig18_HTML.jpg](img/A338050_6_En_6_Fig18_HTML.jpg)

**图 6-18.** 使用浏览器链接重新加载浏览器

```
@model IEnumerable
@{ Layout = null; }

Working with Visual Studio

Products
Request Time: @DateTime.Now.ToString("HH:mm:ss")

NamePrice

@foreach (var p in Model) {

@p.Name
@($"{p.Price:C2}")

}

清单 6-16. 在 Index.cshtml 文件中添加时间戳
```

保存对视图文件的更改，然后从 Visual Studio 工具栏的**浏览器链接**菜单中选择**刷新链接的浏览器**，如图 6-18 所示。（如果浏览器链接不起作用，请尝试重新启动 Visual Studio 并重试）。

嵌入在发送到浏览器的 HTML 中的 JavaScript 代码将重新加载页面，显示添加的效果——即添加一个简单的时间戳。每次选择 Visual Studio 菜单项时，浏览器都会向服务器发出新请求。该请求将导致`Index`视图被渲染，生成带有更新时间戳的新 HTML 页面。

> **注意**
> 
> 浏览器链接的`script`元素仅嵌入在成功的响应中，这意味着如果在编译类、渲染 Razor 视图或处理请求时抛出异常，浏览器与 Visual Studio 之间的连接将丢失，您必须在解决问题后使用浏览器重新加载页面。

## 使用多个浏览器

浏览器链接可用于同时在多个浏览器中显示应用程序，这在您想要消除浏览器之间的实现差异（尤其是在实现自定义 CSS 样式表时）或查看应用程序在桌面和移动浏览器混合环境中的渲染效果时非常有用。

要选择要使用的浏览器，请从 Visual Studio 工具栏上的 **IIS Express** 按钮中选择**浏览方式**，如图 6-19 所示。

![A338050_6_En_6_Fig19_HTML.jpg](img/A338050_6_En_6_Fig19_HTML.jpg)

**图 6-19.** 选择多个浏览器

Visual Studio 会显示其已知的浏览器列表。图 6-20 显示了我系统上安装的浏览器，其中一些是随 Windows 安装的（Internet Explorer 和 Edge），另一些是我因为广泛使用而安装的。

![A338050_6_En_6_Fig20_HTML.jpg](img/A338050_6_En_6_Fig20_HTML.jpg)

**图 6-20.** 从列表中选择浏览器

Visual Studio 在安装过程中会查找常见浏览器，但您可以使用**添加**按钮来设置未自动发现的浏览器。您还可以设置第三方测试工具，如 Browser Stack，这些工具在云托管的虚拟机上运行浏览器，这样您就不必管理大量的操作系统和浏览器矩阵进行测试。

我在图中选择了三个浏览器：Chrome、Internet Explorer 和 Edge。单击**浏览**按钮将启动所有三个浏览器，并使它们加载示例应用程序的 URL，如图 6-21 所示。

![A338050_6_En_6_Fig21_HTML.jpg](img/A338050_6_En_6_Fig21_HTML.jpg)

**图 6-21.** 使用多个浏览器

您可以通过选择**浏览器链接仪表板**菜单项来查看浏览器链接正在管理哪些浏览器，这将打开如图 6-22 所示的窗口。仪表板显示每个浏览器显示的 URL，并且可以单独刷新每个浏览器。

![A338050_6_En_6_Fig22_HTML.jpg](img/A338050_6_En_6_Fig22_HTML.jpg)

**图 6-22.** 浏览器链接仪表板窗口

## 准备部署 JavaScript 和 CSS

在创建 Web 应用程序的客户端部分时，您通常会创建许多自定义的 JavaScript 和 CSS 文件，用于补充 Bower 安装的包中的文件。这些文件需要经过处理，以优化其在生产环境中的交付，从而最大限度地减少 HTTP 请求数量和将其交付给客户端所需的网络带宽。在本节中，我将介绍 Microsoft 提供的用于执行此任务的 Visual Studio 扩展。

### 启用静态内容交付

ASP.NET Core 包含从`wwwroot`文件夹向客户端交付静态文件的支持，但在使用`Empty`模板创建项目时默认未启用。要启用静态文件支持，需要在`project.json`文件的依赖项部分添加一个新包，如清单 6-17 所示。

```
...
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0",
"Microsoft.VisualStudio.Web.BrowserLink.Loader": "14.0.0",
"Microsoft.AspNetCore.StaticFiles": "1.0.0"
},
...
清单 6-17. 在 project.json 文件中添加包
```

`Microsoft.AspNetCore.StaticFiles`包包含处理静态文件的功能，必须在`Startup`类中启用，如清单 6-18 所示。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
namespace WorkingWithVisualStudio {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
ILoggerFactory loggerFactory) {
app.UseDeveloperExceptionPage();
app.UseBrowserLink();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
清单 6-18. 在 Startup.cs 文件中启用静态文件支持
```

### 向项目添加静态内容

为了演示捆绑和压缩过程，我需要向项目添加一些静态内容，并添加将其交付给客户端的能力。首先，我创建了`wwwroot/css`文件夹，这是存储自定义 CSS 文件的位置。然后，我使用**样式表**项模板添加了一个名为`first.css`的文件，如图 6-23 所示。

![A338050_6_En_6_Fig23_HTML.jpg](img/A338050_6_En_6_Fig23_HTML.jpg)

**图 6-23.** 创建 CSS 样式表

我编辑了`first.css`文件，添加了清单 6-19 中所示的 CSS 样式。

```
h3 {
font-size: 18 pt;
font-family: sans-serif;
}
table, td {
border: 2px solid black;
border-collapse:collapse;
padding: 5px;
font-family: sans-serif;
}
清单 6-19. wwwroot/css 文件夹中 first.css 文件的内容
```

我重复该过程，在`wwwroot/css`文件夹中创建了另一个名为`second.css`的样式表，其内容如清单 6-20 所示。

```
p {
font-family: sans-serif;
font-size: 10 pt;
color: darkgreen;
background-color:antiquewhite;
border: 1px solid black;
padding: 2px;
}
清单 6-20. wwwroot/css 文件夹中 second.css 文件的内容
```

自定义 JavaScript 文件存储在`wwwroot/js`文件夹中。我创建了此文件夹，并使用**JavaScript 文件**项模板创建了一个名为`third.js`的文件，如图 6-24 所示。

![A338050_6_En_6_Fig24_HTML.jpg](img/A338050_6_En_6_Fig24_HTML.jpg)

**图 6-24.** 创建 JavaScript 文件



我在新文件中添加了一些简单的 JavaScript 代码，如代码清单 6-21 所示。

```
document.addEventListener("DOMContentLoaded", function () {
var element = document.createElement("p");
element.textContent = "This is the element from the third.js file";
document.querySelector("body").appendChild(element);
});
代码清单 6-21. wwwroot/js 文件夹中 third.js 文件的内容
```

我还需要一个 JavaScript 文件。我在 `wwroot/js` 文件夹中创建了一个名为 `fourth.js` 的文件，并添加了如代码清单 6-22 所示的代码。

```
document.addEventListener("DOMContentLoaded", function () {
var element = document.createElement("p");
element.textContent = "This is the element from the fourth.js file";
document.querySelector("body").appendChild(element);
});
代码清单 6-22. wwwroot/js 文件夹中 fourth.js 文件的内容
```

## 更新视图

最后的准备步骤是更新 `Index.cshtml` 视图，以使用新的 CSS 样式表和 JavaScript 文件，如代码清单 6-23 所示。

```
@model IEnumerable
@{ Layout = null; }

Working with Visual Studio

Products
Request Time: @DateTime.Now.ToString("HH:mm:ss")

NamePrice

@foreach (var p in Model) {

@p.Name
@($"{p.Price:C2}")

}

代码清单 6-23. 向 Index.cshtml 文件添加 script 和 link 元素
```

如果运行示例应用程序，您将看到如图 6-25 所示的内容。现有内容已由 CSS 样式表设置样式，JavaScript 代码也已添加了新内容。

![A338050_6_En_6_Fig25_HTML.jpg](img/A338050_6_En_6_Fig25_HTML.jpg)

图 6-25. 运行示例应用程序

## MVC 应用程序中的捆绑与压缩

目前，有四个静态文件，浏览器需要发出四次请求才能获取这些静态文件。而且，每个文件在传输给客户端时占用的带宽都超过了必要值，因为它们包含了对开发者有意义但对浏览器无意义的空白字符和变量名。

将相同类型的文件合并称为捆绑。使文件变小称为压缩。在 ASP.NET Core MVC 应用程序中，这两项任务由 Visual Studio 的 Bundler & Minifier 扩展执行。

### 安装 Visual Studio 扩展

第一步是安装扩展。选择 `Tools` ➤ `Extensions and Updates` 菜单，点击 Online 类别以显示可用的 Visual Studio 扩展库。在窗口右上角的搜索框中输入 `Bundler & Minifier`，如图 6-26 所示。找到 Bundler & Minifier 扩展，点击 Download 按钮将其添加到 Visual Studio。完成安装过程并重启 Visual Studio。

![A338050_6_En_6_Fig26_HTML.jpg](img/A338050_6_En_6_Fig26_HTML.jpg)

图 6-26. 查找 Visual Studio 扩展

### 捆绑与压缩文件

安装扩展并重启 Visual Studio 后，您可以选择多个相同类型的文件，将它们捆绑在一起并压缩其内容。例如，在解决方案资源管理器中选择 `first.css` 和 `second.css` 文件，右键单击，然后从弹出菜单中选择 Bundler & Minifier ➤ Bundle and Minify Files，如图 6-27 所示。

![A338050_6_En_6_Fig27_HTML.jpg](img/A338050_6_En_6_Fig27_HTML.jpg)

图 6-27. 捆绑和压缩 CSS 文件

将输出文件保存为 `bundle.css`，扩展程序将处理这些 CSS 文件。解决方案资源管理器将显示一个新的 `bundle.css` 项，您可以展开它以查看压缩后的文件，名为 `bundle.min.css`。如果打开压缩文件，您会看到两个独立 CSS 文件的内容已被合并，并且所有空白字符都已被移除。您不会直接使用此文件，但它更小，并且只需要一个 HTTP 连接即可将 CSS 样式传递给客户端。

对 `third.js` 和 `fourth.js` 文件重复此过程，以在 `wwwroot/js` 文件夹中创建名为 `bundle.js` 和 `bundle.min.js` 的新文件。

**注意：** 请确保按照浏览器加载文件的顺序选择文件，以保留输出文件中样式或代码语句的顺序。例如，确保在选择 `fourth.js` 文件之前先选择 `third.js` 文件，以确保代码按正确顺序执行。

在代码清单 6-24 中，我将用于单独文件的 `link` 元素替换为在 `Index.cshtml` 视图中请求捆绑和压缩文件的元素。

```
@model IEnumerable
@{ Layout = null; }

Working with Visual Studio

Products
Request Time: @DateTime.Now.ToString("HH:mm:ss")

NamePrice

@foreach (var p in Model) {

@p.Name
@($"{p.Price:C2}")

}

代码清单 6-24. 在 Index.cshtml 文件中使用捆绑和压缩后的文件
```

运行应用程序时，视觉上没有任何变化，但浏览器会使用捆绑和压缩后的文件来获取所有在单独文件中定义的样式和代码。

当您执行捆绑和压缩操作时，扩展程序会在项目根文件夹中一个名为 `bundleconfig.json` 的文件中记录已处理的文件。以下是示例应用程序中文件生成的配置：

```
[
{
"outputFileName": "wwwroot/css/bundle.css",
"inputFiles": [
"wwwroot/css/first.css",
"wwwroot/css/second.css"
]
},
{
"outputFileName": "wwwroot/js/bundle.js",
"inputFiles": [
"wwwroot/js/third.js",
"wwwroot/js/fourth.js"
]
}
]
```

该扩展程序会自动监视输入文件的更改，并在发生更改时重新生成输出文件，确保您所做的任何编辑都能反映在捆绑和压缩后的文件中。为了演示，代码清单 6-25 显示了对 `third.js` 文件的更改。

```
document.addEventListener("DOMContentLoaded", function () {
var element = document.createElement("p");
element.textContent = "This is the element from the (modified) third.js file";
document.querySelector("body").appendChild(element);
});
代码清单 6-25. 对 third.js 文件进行更改
```

文件保存后，扩展程序会立即重新生成 `bundle.min.js` 文件。如果重新加载浏览器，您将看到如图 6-28 所示的更改。

![A338050_6_En_6_Fig28_HTML.jpg](img/A338050_6_En_6_Fig28_HTML.jpg)

图 6-28. 捆绑和压缩文件中的更改检测

