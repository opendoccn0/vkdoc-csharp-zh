# 25. 使用其他内置标签助手

我在第 24 章中描述的标签助手专注于生成 HTML 表单，但它们并不是 ASP.NET Core MVC 提供的唯一内置标签助手。在本章中，我描述了管理 JavaScript 和 CSS 样式表、为锚点元素创建 URL、为图像元素提供缓存破坏以及支持数据缓存的标签助手。我还描述了提供应用程序相对 URL 支持的标签助手，这有助于确保当应用程序部署到与其他应用程序共享的环境中时，浏览器能够访问静态内容。表 25-1 总结了本章内容。

表 25-1. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 根据托管环境包含内容 | 使用 `environment` 元素 | 2, 8 |
| 选择 JavaScript 文件 | 对 `script` 元素应用 `asp-src-include` 和 `asp-src-exclude` 属性 | 3–7 |
| 使用 CDN 加载 JavaScript 文件 | 对 `script` 元素应用 `asp-fallback` 属性 | 9, 10 |
| 选择 CSS 文件 | 对 `link` 元素应用 `asp-href-include` 和 `asp-href-exclude` 属性 | |
| 使用 CDN 加载 CSS 文件 | 对 `link` 元素应用 `asp-fallback` 属性 | |
| 为 `anchor` 元素生成 URL | 使用 `AnchorTagHelper` 辅助器 | |
| 确保检测到图像更改 | 对 `img` 元素应用 `asp-append-version` 属性 | |
| 缓存数据 | 使用 `cache` 元素 | 15–23 |
| 创建应用程序相对 URL | 在 URL 前加上 `∼` 字符 | 24–26 |

## 准备示例项目

我将继续使用第 24 章中的 Cities 项目。为准备本章内容，我创建了 `wwwroot/images` 文件夹，并添加了一个名为 `city.png` 的图像文件。这是一张纽约市天际线的公共领域全景图，如图 25-1 所示。

![A338050_7_En_25_Fig1_HTML.jpg](img/A338050_7_En_25_Fig1_HTML.jpg)

图 25-1. 向项目添加图像

此图像文件包含在本章的源代码中，该源代码可在本书的 GitHub 仓库中找到（[`github.com/apress/pro-asp.net-core-mvc-2`](https://github.com/apress/pro-asp.net-core-mvc-2)）。如果您不想下载示例项目，可以使用自己的图像替换。

本章所需的另一项更改是使用 Bower 将 jQuery 添加到项目中，如清单 25-1 所示。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6",
    "jquery": "3.2.1"
  }
}
```

清单 25-1. 将 jQuery 添加到 Cities 文件夹中的 `bower.json` 文件

如果运行应用程序，您将能够列出仓库中的对象并创建新对象，如图 25-2 所示。

![A338050_7_En_25_Fig2_HTML.jpg](img/A338050_7_En_25_Fig2_HTML.jpg)

图 25-2. 运行示例应用程序

## 使用托管环境标记帮助器

`EnvironmentTagHelper` 类应用于自定义的 `environment` 元素，并根据托管环境（我在第 14 章中描述过）决定是否将内容区域包含在发送给浏览器的 HTML 中。这看起来可能不是最令人兴奋的起点，但需要此标记帮助器才能充分利用我稍后将描述的一些相关功能。`environment` 元素依赖于 `names` 属性，我已将其描述在表 25-2 中，以便将来快速参考。

表 25-2. `environment` 元素的内置标记帮助器属性

| 名称 | 描述 |
| --- | --- |
| `names` | 此属性用于指定一个以逗号分隔的托管环境名称列表，对于这些环境，`environment` 元素中包含的内容将包含在发送给客户端的 HTML 中。 |

在清单 25-2 中，我向共享布局添加了 `environment` 元素，为开发和生产托管环境在视图中包含了不同的内容。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Cities</title>
</head>
<body>
    <environment names="Development">
        <div>这是开发环境</div>
    </environment>
    <environment names="Production">
        <div>这是生产环境</div>
    </environment>
    @RenderBody()
</body>
</html>
```

清单 25-2. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中使用 `environment` 元素

图 25-3 显示了在开发和生产托管环境中运行应用程序的效果。`environment` 元素会检查当前的托管环境名称，并决定是包含其包含的内容还是将其省略（`environment` 元素本身始终会从发送给客户端的 HTML 中省略）。

![A338050_7_En_25_Fig3_HTML.jpg](img/A338050_7_En_25_Fig3_HTML.jpg)

图 25-3. 使用托管环境管理内容

## 使用 JavaScript 和 CSS 标记帮助器

下一类内置标记帮助器用于通过 `script` 和 `link` 元素管理 JavaScript 文件和 CSS 样式表，这些元素通常包含在共享布局中。正如您将在后续章节中看到的，这些标记帮助器功能强大且灵活，但需要密切关注以避免产生意外结果。

### 管理 JavaScript 文件

`ScriptTagHelper` 类是 `script` 元素的内置标记帮助器，用于使用表 25-3 中描述的属性管理视图中 JavaScript 文件的包含，我将在后续章节中描述这些属性。

表 25-3. `script` 元素的内置标记帮助器属性

| 名称 | 描述 |
| --- | --- |
| `asp-src-include` | 此属性用于指定将包含在视图中的 JavaScript 文件。 |
| `asp-src-exclude` | 此属性用于指定将从视图中排除的 JavaScript 文件。 |
| `asp-append-version` | 此属性用于缓存破坏，如“理解缓存破坏”边栏中所述。 |
| `asp-fallback-src` | 此属性用于指定在内容交付网络出现问题时使用的备用 JavaScript 文件。 |
| `asp-fallback-src-include` | 此属性用于选择在内容交付网络出现问题时将使用的 JavaScript 文件。 |
| `asp-fallback-src-exclude` | 此属性用于排除 JavaScript 文件，以在内容交付网络出现问题时阻止其使用。 |
| `asp-fallback-test` | 此属性用于指定一段 JavaScript 代码片段，该片段将用于确定 JavaScript 代码是否已从内容交付网络正确加载。 |

### 选择 JavaScript 文件

`asp-src-include` 属性用于使用 globbing 模式在视图中包含 JavaScript 文件。Globbing 模式支持一组用于匹配文件的通配符，表 25-4 描述了最常见的 globbing 模式。

表 25-4. 常见的 Globbing 模式

| 模式 | 示例 | 描述 |
| --- | --- | --- |
| `?` | `js/src?.js` | 此模式匹配除 `/` 之外的任何单个字符。该示例匹配 `js` 目录中任何文件名为 `src`、后跟任意字符、再后跟 `.js` 的文件，例如 `js/src1.js` 和 `js/srcX.js`，但不匹配 `js/src123.js` 或 `js/mydir/src1.js`。 |
| `*` | `js/*.js` | 此模式匹配除 `/` 之外的任意数量的字符。该示例匹配 `js` 目录中任何具有 `.js` 文件扩展名的文件，例如 `js/src1.js` 和 `js/src123.js`，但不匹配 `js/mydir/src1.js`。 |
| `**` | `js/**/*.js` | 此模式匹配包括 `/` 在内的任意数量的字符。该示例匹配 `js` 目录或其任何子目录中包含的任何具有 `.js` 扩展名的文件，例如 `/js/src1.js` 和 `/js/mydir/src1.js`。 |

将 `globbing` 模式与 `asp-src-include` 属性结合使用意味着视图将始终包含应用程序中的 JavaScript 文件，即使文件的名称或路径发生变化，或者文件被添加或删除。在清单 25-3 中，我选择了 jQuery 包的 JavaScript 文件，Bower 会将其安装到 `wwwroot/lib/jquery/dist` 文件夹中。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Cities</title>
    <script asp-src-include="~/lib/jquery/dist/*.min.js"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

### 清单 25-3：在 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件里选择 JavaScript 文件

我在本例中使用的模式是一种常见模式。模式在 `wwwroot` 文件夹内进行评估，jQuery 库以单个名为 `jquery.js` 的 JavaScript 文件形式交付。

通配模式试图选择 jQuery 文件，同时适应 jQuery 分发方式的任何未来变化，例如更改 JavaScript 文件名。如果你运行示例并检查发送给客户端的 HTML，你会发现其中包含一个问题，如下所示：

```html
<script src="/lib/jquery/dist/jquery.js"></script>
<script src="/lib/jquery/dist/jquery.min.js"></script>
```

`ScriptTagHelper` 类会为每个匹配传递给 `asp-src-include` 属性的模式的文件生成一个 `script` 元素。它不仅选择了 `jquery.js` 文件，还包含了 `jquery.min.js` 文件的元素，后者是 `jquery.js` 文件的压缩版本，以及 jQuery 库的标准版和精简版的常规及压缩版本。

你可能没有意识到 jQuery 分发版包含这么多文件，因为 Visual Studio 默认会隐藏它们。要显示 `wwwroot/lib/jquery/dist` 文件夹的全部内容，你需要在解决方案资源管理器中展开 `jquery.js` 项，然后再次展开其包含的项，如图 25-4 所示。

![A338050_7_En_25_Fig4_HTML.jpg](img/A338050_7_En_25_Fig4_HTML.jpg)

**图 25-4.** 在解决方案资源管理器中显示目录的全部内容

我在清单 25-3 中使用的模式将 jQuery 代码多次发送到浏览器，这浪费了带宽并降低了应用程序的速度。对于某些库，这还可能导致错误或意外行为。有三种方法可以解决这个问题，我将在以下章节中描述。

## 使用源映射

JavaScript 文件被压缩以使其更小，这意味着它们可以更快地交付给客户端，并使用更少的带宽。压缩过程会移除文件中的所有空白，并重命名函数和变量，以便像 `myHelpfullyNamedFunction` 这样有意义的名称将由更少的字符表示，例如 `x1`。当使用浏览器的 JavaScript 调试器来追踪压缩代码中的问题时，像 `x1` 这样的名称使得几乎不可能跟踪代码的执行过程。

`jquery.min.map` 文件是一个源映射，某些浏览器可以使用它来帮助调试压缩代码，方法是在压缩代码和开发者可读的未压缩源文件之间提供映射。

在我撰写本文时，源映射并非一个普遍支持的功能，但你可以在最新版本的 Chrome 和 Edge 中使用它们。例如，在 Chrome 中，如果开发者工具窗口是打开的，浏览器会自动请求源映射文件，这意味着你始终可以将 JavaScript 文件的压缩版本发送到浏览器，并且仍然能够轻松地调试它们。

## 缩小通配模式

许多包都提供其 JavaScript 文件的常规版本和压缩版本，如果你只打算使用压缩版本，那么你可以限制通配模式匹配的文件集，如清单 25-4 所示。如果你预计不需要调试 jQuery 库（该库编写良好且问题很少），或者你知道你的目标浏览器支持源映射，那么这是一个好方法。

```html
<script asp-src-include="~/lib/jquery/dist/jquery.min.js"></script>
```

### 清单 25-4：在 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件里仅选择压缩的 JavaScript 文件

如果你运行示例并检查发送到浏览器的 HTML，你会看到只包含了压缩文件：

```html
<script src="/lib/jquery/dist/jquery.min.js"></script>
```

缩小 JavaScript 文件的模式有所帮助，但浏览器最终仍会加载 jQuery 库的标准版和精简版（精简版省略了一些不太常用的函数——详情请参见 `jquery.com`）。为了进一步缩小选择范围，我可以在通配模式中包含 `slim`，如清单 25-5 所示。

```html
<script asp-src-include="~/lib/jquery/dist/jquery.slim.min.js"></script>
```

### 清单 25-5：在 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件里缩小关注范围

结果是只有一个版本的 jQuery 文件会被发送到浏览器，同时仍然保留了文件位置的灵活性：

```html
<script src="/lib/jquery/dist/jquery.slim.min.js"></script>
```

## 排除文件

当你想要选择一个文件名包含特定术语（例如 `slim`）的文件时，缩小 JavaScript 文件的模式会有所帮助。但当你想要的文件不包含该术语时，例如你想要压缩文件的完整版本，这种方法就没有用了。幸运的是，你可以使用 `asp-src-exclude` 属性从 `asp-src-include` 属性匹配的列表中移除文件，如清单 25-6 所示。

```html
<script asp-src-include="~/lib/jquery/dist/*.min.js"
        asp-src-exclude="~/lib/jquery/dist/jquery.slim.min.js"></script>
```

### 清单 25-6：在 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件里排除文件

运行应用程序并检查发送到浏览器的 HTML，你会看到只包含了 jQuery 库的完整压缩版本：

```html
<script src="/lib/jquery/dist/jquery.min.js"></script>
```

当你想要文件的非压缩版本时，也可以使用相同的技术，这在开发过程中可能很有用，如清单 25-7 所示。

```html
<script asp-src-include="~/lib/jquery/dist/*.js"
        asp-src-exclude="~/lib/jquery/dist/*.min.js"></script>
```

### 清单 25-7：在 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件里选择一个非压缩文件

请注意，我可以通过用逗号分隔来指定多个术语。如果你运行应用程序并检查发送到浏览器的 HTML，你会看到只包含了 JavaScript 文件的未压缩版本：

```html
<script src="/lib/jquery/dist/jquery.js"></script>
```

## 使用托管环境选择文件

一种常见的方法是在开发过程中使用常规的 JavaScript 文件，这便于调试，而在生产环境中使用压缩文件，这可以减少带宽。这可以通过使用 `environment` 元素根据托管环境有选择地包含 `script` 元素来实现，如清单 25-8 所示。

```html
<environment include="Development">
    <script asp-src-include="~/lib/jquery/dist/jquery.js"></script>
</environment>
<environment exclude="Development">
    <script asp-src-include="~/lib/jquery/dist/jquery.min.js"></script>
</environment>
```

### 清单 25-8：在 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件里选择文件

这种方法具有使应用程序适应托管环境的优点，但确实意味着你必须编写和维护多组 `script` 元素。

## 理解缓存破坏

静态内容，如图像、CSS 样式表和 JavaScript 文件，通常会被缓存，以阻止对很少更改的内容的请求到达应用程序服务器。缓存可以通过不同的方式实现：服务器可以告诉浏览器缓存内容，应用程序可以使用缓存服务器来补充应用程序服务器，或者内容可以通过内容分发网络进行分发。并非所有缓存都在你的控制之下。例如，大型公司通常会安装缓存以减少带宽需求，因为很大比例的请求往往流向相同的站点或应用程序。

缓存的一个问题是，当你部署静态文件的新版本时，客户端不会立即收到它们，因为它们的请求仍然由先前缓存的内容提供服务。最终，缓存的内容会过期，新内容将被使用，但这会留下一段时间，在此期间应用程序控制器生成的动态内容与缓存交付的静态内容不同步。这可能导致布局问题或意外的应用程序行为，具体取决于已更新的内容。

解决此问题称为缓存破坏（cache busting）。其思路是允许缓存处理静态内容，同时立即反映服务器端所做的任何更改。标签帮助器类通过在静态内容的 URL 中添加一个包含校验和（作为版本号）的查询字符串来支持缓存破坏。例如，对于 JavaScript 文件，`ScriptTagHelper` 类通过 `asp-append-version` 属性支持缓存破坏，如下所示：

```html
<script asp-append-version="true" src="~/lib/jquery/dist/jquery.min.js"></script>
```

启用缓存破坏功能后，发送到浏览器的 HTML 中会生成如下元素：

```html
<script src="/lib/jquery/dist/jquery.min.js?v=A2FZ3xh9Qp..."></script>
```

标签帮助器将使用相同的版本号，直到你更改文件内容（例如更新 JavaScript 库），此时将计算不同的校验和。添加版本号意味着每次更改文件时，客户端都会请求不同的 URL，缓存会将其视为对新内容的请求，无法用先前缓存的内容满足，并将请求传递给应用服务器。然后，该内容会像往常一样被缓存，直到下一次更新，届时将生成另一个带有不同版本的 URL。

## 使用内容分发网络

# 内容分发网络（CDN）

内容分发网络（CDN）用于将应用内容的请求卸载到离用户更近的服务器。浏览器不是从你的服务器请求 JavaScript 文件，而是从一个解析到地理上本地服务器的主机名请求该文件，这减少了加载文件所需的时间，并减少了你为应用配置的带宽。如果你拥有大量地理分布广泛的用户群，那么注册 CDN 可能具有商业意义，但即使是最小、最简单的应用，也可以从使用大型科技公司运营的免费 CDN 交付常见 JavaScript 包（如 jQuery）中受益。

在本章中，我将使用微软 CDN，它提供对流行包的免费访问，其列表可在[`www.asp.net/ajax/cdn`](http://www.asp.net/ajax/cdn)找到。我使用的是`jQuery 3.2.1`，微软 CDN 为此版本提供了六个 URL：

*   [`http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.js`](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.js)
*   [`http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.js`](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.js)
*   [`http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.map`](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.map)
*   [`http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.slim.js`](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.slim.js)
*   [`http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.slim.min.js`](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.slim.min.js)
*   [`http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.slim.min.map`](http://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.slim.min.map)

这些 URL 提供了完整版和精简版 jQuery 的常规 JavaScript 文件、压缩后的 JavaScript 文件以及压缩文件的源映射。在清单 25-9 中，我修改了示例应用中的布局，将本地文件替换为从 CDN 获取的文件。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
    <script src="https://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.js"></script>
</head>
<body>
    <div class="container">
        @RenderBody()
    </div>
</body>
</html>
```

清单 25-9. 在`Views/Shared`文件夹的`_Layout.cshtml`文件中使用 CDN

指定 CDN 意味着对 jQuery 的请求不会到达应用服务器。CDN 的问题在于它们不受你组织的控制，这意味着它们可能会失败，导致你的应用虽然运行但无法按预期工作，因为 CDN 内容不可用。为了帮助解决这个问题，`ScriptTagHelper`类提供了在客户端无法加载 CDN 内容时回退到本地文件的能力，如清单 25-10 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
    <script src="https://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.js"
            asp-fallback-src-include="~/lib/jquery/dist/jquery.min.js"
            asp-fallback-src-exclude=""
            asp-fallback-test="window.jQuery">
    </script>
</head>
<body>
    <div class="container">
        @RenderBody()
    </div>
</body>
</html>
```

清单 25-10. 在`Views/Shared`文件夹的`_Layout.cshtml`文件中使用 CDN 回退

`asp-fallback-src-include`和`asp-fallback-src-exclude`属性用于选择和排除在 CDN 无法交付由常规`src`属性指定的文件时将使用的本地文件。为了判断 CDN 是否正常工作，`asp-fallback-test`属性用于定义一个将在浏览器中评估的 JavaScript 片段。如果该片段评估为`false`，则将请求回退文件。

要了解其工作原理，请运行应用并检查发送到客户端的 HTML。你会看到`ScriptTagHelper`类已从`asp-fallback-test`属性中获取片段，并用它创建了另一个`script`元素，如下所示：

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
    <script src="https://ajax.aspnetcdn.com/ajax/jQuery/jquery-3.2.1.min.js"></script>
    <script>
        (window.jQuery||document.write("\u003Cscript src=\u0022\/lib\/jquery\/dist\/jquery.min.js\u0022\u003E\u003C\/script\u003E"));
    </script>
</head>
<body>
    <div class="container">
        @RenderBody()
    </div>
</body>
</html>
```

你在`asp-fallback-test`属性中指定的 JavaScript 片段必须返回`true`（如果来自 CDN 的文件已加载）和`false`（否则）。最简单的方法通常是检查 JavaScript 代码提供的功能的入口点。jQuery 库在全局`window`对象上创建了一个名为`jQuery`的函数，这就是我在清单 25-10 中测试的内容。你需要为从 CDN 加载的每个文件找到等效的测试。

测试你的回退设置非常重要，因为直到 CDN 停止工作且你的用户无法访问你的应用时，你才会发现它们是否失败。检查回退的最简单方法是将`src`属性指定的文件名更改为你知道不存在的名称（我在文件名后附加了`FAIL`一词），然后使用 F12 开发者工具查看浏览器发出的网络请求。你应该会看到 CDN 文件的错误，随后是对回退文件的请求。

`注意`

CDN 回退功能依赖于浏览器同步加载并按照定义顺序执行`script`元素的内容。目前有多种技术通过使过程异步来加速 JavaScript 加载和执行，但这可能导致在浏览器从 CDN 检索文件并执行其内容之前就执行回退测试，从而导致即使 CDN 正常工作也会请求回退文件，这首先就破坏了使用 CDN 的目的。不要将异步脚本加载与 CDN 回退功能混合使用。

# 管理 CSS 样式表

`LinkTagHelper`类是用于`link`元素的内置标签帮助器，用于管理视图中 CSS 样式表的包含。此标签帮助器支持表 25-5 中描述的属性，我将在以下各节中演示这些属性。

**表 25-5. `link`元素的内置标签帮助器属性**

| 名称 | 描述 |
| --- | --- |
| `asp-href-include` | 此属性用于为输出元素的`href`属性选择文件。 |
| `asp-href-exclude` | 此属性用于从输出元素的`href`属性中排除文件。 |
| `asp-append-version` | 此属性用于启用缓存破坏，如“理解缓存破坏”侧边栏中所述。 |
| `asp-fallback-href` | 此属性用于指定 CDN 出现问题时使用的回退文件。 |
| `asp-fallback-href-include` | 此属性用于选择在 CDN 出现问题时将使用的文件。 |
| `asp-fallback-href-exclude` | 此属性用于从 CDN 出现问题时将使用的文件集中排除文件。 |
| `asp-fallback-href-test-class` | 此属性用于指定将用于测试 CDN 的 CSS 类。 |
| `asp-fallback-href-test-property` | 此属性用于指定测试 CDN 时所用的 CSS 属性。 |
| `asp-fallback-href-test-value` | 此属性用于指定测试 CDN 时所用的 CSS 值。 |

### 选择样式表

`LinkTagHelper` 与 `ScriptTagHelper` 共享许多功能，包括支持使用通配符模式来选择或排除 CSS 文件，从而无需逐一指定。能够精确选择 CSS 文件与选择 JavaScript 文件同样重要，因为样式表也包含常规版本和压缩版本，并且同样支持源映射。我在本书中一直用于设置 HTML 元素样式的流行 Bootstrap 包，其 CSS 样式表位于 `wwwroot/lib/bootstrap/dist/css` 文件夹中。如果你展开解决方案资源管理器中的所有项目，会看到多个可用文件，如图 25-5 所示。

![A338050_7_En_25_Fig5_HTML.jpg](img/A338050_7_En_25_Fig5_HTML.jpg)

图 25-5. Bootstrap 分发文件

`bootstrap.css` 文件是常规样式表，`bootstrap.min.css` 文件是压缩版本，而 `bootstrap.css.map` 文件是源映射。其他文件提供了本章不关注的特定功能。在清单 25-11 中，我在 `link` 元素上使用了 `asp-href-include` 属性来选择压缩样式表。（我还移除了加载 jQuery 的脚本元素，该元素已不再需要。）

```
Cities

@RenderBody()

清单 25-11. 在 Views/Shared 文件夹的 _Layout.cshtml 文件中选择样式表
```

选择 CSS 文件时需要注意的细节与选择 JavaScript 文件时相同，因为很容易为同一文件的多个版本或不需要的文件生成 `link` 元素。你可以采用与上一节中为 JavaScript 文件描述的相同三种方法来控制所选文件：缩小通配符模式、使用 `asp-href-exclude` 属性排除文件，以及使用 `environment` 元素在重复的元素集之间进行选择。

### 使用内容分发网络

`LinkTagHelper` 辅助类提供了一组属性，用于在 CDN 不可用时回退到本地内容，不过测试样式表是否已加载的过程比测试 JavaScript 文件稍微复杂一些。在清单 25-12 中，我使用了 Bootstrap 库的 MaxCDN URL，仅用于展示微软平台之外的替代方案（MaxCDN 是 Bootstrap 项目推荐的 CDN）。

```
Cities

@RenderBody()

清单 25-12. 在 Views/Shared 文件夹的 _Layout.cshtml 文件中使用 CDN 加载 CSS
```

`href` 属性用于指定 CDN URL，我使用了 `asp-fallback-href-include` 和 `asp-fallback-href-exclude` 属性来选择 CDN 不可用时将使用的文件。然而，测试 CDN 是否正常工作需要使用三个不同的属性，并理解所用 CSS 样式表定义的 CSS 类。

CSS 回退功能的工作原理是向文档中添加一个 `meta` 元素，该元素被添加到由 `asp-fallback-test-class` 属性定义的类中。我在清单中指定了 `btn` 类，这意味着类似这样的元素将被添加到发送给浏览器的 HTML 中：

```
<meta name="x-stylesheet-fallback-test" class="btn" />
```

你指定的 CSS 类必须定义在将从 CDN 加载的样式表中。我指定的 `btn` 类为 Bootstrap 按钮元素提供了基本格式。

`asp-fallback-test-property` 属性用于指定由 CSS 类设置的 CSS 属性，而 `asp-fallback-test-value` 属性用于指定该属性将被设置的值。标签辅助器会向视图中添加 JavaScript，用于测试 `meta` 元素上 CSS 属性的值，以判断样式表是否已加载；如果未加载，则会为回退文件添加 `link` 元素。Bootstrap 的 `btn` 类将 `display` 属性设置为 `inline-block`，这提供了测试浏览器是否能够从 CDN 加载 Bootstrap 样式表的方法。

**提示**

找出如何测试像 Bootstrap 这样的第三方包的最简单方法是使用浏览器的 F12 开发者工具。为了确定清单 25-12 中的测试，我将一个元素分配给了 `btn` 类，然后在浏览器中检查它，查看该类更改的各个 CSS 属性。我发现这比尝试阅读冗长复杂的样式表要容易得多。

### 使用锚点元素

`a` 元素是导航应用程序并向应用程序发送 `GET` 请求以请求不同内容的基本工具。`AnchorTagHelper` 类用于转换 `a` 元素的 `href` 属性，使其指向使用路由系统生成的 URL，使用的属性如表 25-6 所述。

**表 25-6. 锚点元素的内置标签辅助器属性**

| 名称 | 描述 |
| --- | --- |
| `asp-action` | 此属性指定 URL 将指向的操作方法。 |
| `asp-controller` | 此属性指定 URL 将指向的控制器。 |
| `asp-area` | 此属性指定 URL 将指向的区域。 |
| `asp-fragment` | 此属性用于指定 URL 片段（出现在 `#` 字符之后）。 |
| `asp-host` | 此属性指定 URL 将指向的主机名称。 |
| `asp-protocol` | 此属性指定 URL 将使用的协议。 |
| `asp-route` | 此属性指定将用于生成 URL 的路由名称。 |
| `asp-route-*` | 名称以 `asp-route-` 开头的属性用于为 URL 指定附加值，以便 `asp-route-id` 属性用于向路由系统提供 `id` 段的值。 |

`AnchorTagHelper` 简单且可预测，使得在 `a` 元素中生成使用应用程序路由配置的 URL 变得容易。在清单 25-13 中，我更新了 `Index.cshtml` 视图中的 `a` 元素，使其 `href` 属性由标签辅助器生成。

```
@model IEnumerable
@{  Layout = "_Layout"; }

名称
国家
人口

@foreach (var city in Model) {

@city.Name
@city.Country
@city.Population?.ToString("#,###")

}

创建
清单 25-13. 在 Views/Home 文件夹的 Index.cshtml 文件中转换锚点元素
```

如果你运行应用程序并请求 `/Home/Index` URL，你会看到标签辅助器已将 `a` 元素转换为如下形式：

```
<a href="/Home/Create">创建</a>
```

### 使用图像元素

`ImageTagHelper` 类用于通过 `img` 元素的 `src` 属性为图像提供缓存破坏功能，使应用程序能够利用缓存，同时确保对图像的修改能立即反映出来。`ImageTagHelper` 类作用于定义了 `asp-append-version` 属性的 `img` 元素，该属性在表 25-7 中进行了快速参考说明。

**表 25-7. 图像元素的内置标签辅助器属性**

| 名称 | 描述 |
| --- | --- |
| `asp-append-version` | 此属性用于启用缓存破坏功能，如“理解缓存破坏”侧边栏所述。 |

在清单 25-14 中，我在共享布局中添加了一个 `img` 元素，用于显示本章开始时添加到项目中的城市天际线图像。（为简洁起见，我还重置了 `style` 元素，使其使用本地文件。）

# Cities

`@RenderBody()`

清单 25-14. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中添加图像

如果运行应用程序，你会看到该图像显示在每个页面的顶部。如果检查发送到浏览器的 HTML，你会发现用于请求图像文件的 URL 包含一个版本校验和，如下所示：

```
与 JavaScript 文件和 CSS 样式表的缓存破坏功能一样，URL 中包含的校验和将保持不变，直到文件被修改。
```

## 使用数据缓存

MVC 包含一个内存缓存，可用于缓存内容片段以加速视图渲染。待缓存的内容在视图文件中使用 `cache` 元素标记，该元素由 `CacheTagHelper` 类处理，并使用表 25-8 中描述的属性。

> **注意**
>
> 缓存是一种重用内容片段的有用工具，这样它们就不必为每个请求重新生成。但有效使用缓存需要仔细思考和规划。虽然缓存可以提高应用程序的性能，但它也可能产生奇怪的效果，例如用户收到过时内容、多个缓存包含不同版本的内容，以及由于应用程序先前版本缓存的内容与新版本内容混合而导致更新部署失败。除非你有明确定义需要解决的性能问题，否则不要启用缓存，并确保你理解缓存将带来的影响。

**表 25-8. `cache` 元素的内置标签助手属性**

| 名称 | 描述 |
| --- | --- |
| `enabled` | 此 `bool` 属性用于控制是否缓存 `cache` 元素的内容。省略此属性则启用缓存。 |
| `expires-on` | 此属性用于指定缓存内容过期的绝对时间，表示为 `DateTime` 值。 |
| `expires-after` | 此属性用于指定缓存内容过期的相对时间，表示为 `TimeSpan` 值。 |
| `expires-sliding` | 此属性用于指定自上次使用后缓存内容过期的时段，表示为 `TimeSpan` 值。 |
| `vary-by-header` | 此属性用于指定请求头的名称，该请求头将用于管理缓存内容的不同版本。 |
| `vary-by-query` | 此属性用于指定查询字符串键的名称，该键将用于管理缓存内容的不同版本。 |
| `vary-by-route` | 此属性用于指定路由变量的名称，该变量将用于管理缓存内容的不同版本。 |
| `vary-by-cookie` | 此属性用于指定 Cookie 的名称，该 Cookie 将用于管理缓存内容的不同版本。 |
| `vary-by-user` | 此 `bool` 属性用于指定是否使用经过身份验证的用户名来管理缓存内容的不同版本。 |
| `vary-by` | 此属性被评估以提供一个键，用于管理内容的不同版本。 |
| `priority` | 此属性用于指定相对优先级，当内存缓存空间不足并清除未过期的缓存内容时，将考虑此优先级。 |

为了演示缓存属性的工作方式，我创建了 `Components` 文件夹，添加了一个名为 `TimeViewComponent.cs` 的类文件，并用它定义了清单 25-15 中所示的视图组件。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
namespace Cities.Components {
public class TimeViewComponent : ViewComponent {
public IViewComponentResult Invoke() {
return View(DateTime.Now);
}
}
}
```

清单 25-15. `Components` 文件夹中 `TimeViewComponent.cs` 文件的内容

`Invoke` 方法选择默认视图，并提供一个 `DateTime` 对象作为视图模型。为了给视图组件提供视图，我创建了 `Views/Home/Components/Time` 文件夹，并添加了一个名为 `Default.cshtml` 的视图文件，其标记如清单 25-16 所示。

```cshtml
@model DateTime

Rendered at @Model.ToString("HH:mm:ss")
```

清单 25-16. `Views/Home/Components/Time` 文件夹中的 `Default.cshtml` 文件

`DateTime` 模型对象用于显示当前时间，精确到秒。在清单 25-17 中，我将上一节的 `img` 元素替换为一个 `@await Component.InvokeAsync` 表达式，该表达式调用视图组件。

```cshtml
Cities

@await Component.InvokeAsync("Time")
@RenderBody()
```

清单 25-17. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中使用视图组件

如果运行应用程序，你会看到横幅显示内容渲染时的时间。等待几秒钟并重新加载页面，你会看到显示的时间已更改，如图 25-6 所示。

![A338050_7_En_25_Fig6_HTML.jpg](img/A338050_7_En_25_Fig6_HTML.jpg)

**图 25-6. 在示例应用程序中显示时间**

`cache` 元素用于包围应添加到缓存中的内容。在清单 25-18 中，我使用了 `cache` 属性将视图组件的输出添加到缓存中。

```cshtml
Cities

@await Component.InvokeAsync("Time")

@RenderBody()
```

清单 25-18. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中缓存内容

不带任何属性地应用 `cache` 元素会告诉 MVC 重用该内容以满足所有未来的请求。如果启动应用程序，视图组件生成的内容将被缓存，因此即使重新加载页面，也会显示相同的时间。

> **提示**
>
> `CacheTagHelper` 类使用的缓存是基于内存的，这意味着其容量受可用 RAM 限制。当容量不足时，内容将从缓存中逐出，并且当应用程序停止或重启时，整个缓存内容将丢失。

### 设置缓存过期

`expires-*` 属性允许你指定缓存内容何时过期，可以表示为绝对时间、相对于当前时间的时间，或者缓存内容未被请求的一段时间。在清单 25-19 中，我使用了 `expires-after` 属性来指定内容应缓存 15 秒。

```cshtml
Cities

@await Component.InvokeAsync("Time")

@RenderBody()
```

清单 25-19. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中设置缓存过期

如果运行应用程序，你会看到缓存数据在 15 秒后过期，之后重新加载页面将调用视图组件并创建一个新的缓存条目，该条目将持续另外 15 秒。

### 设置固定过期时间点

你可以使用 `expires-on` 属性指定缓存内容过期的固定时间，该属性接受一个 `DateTime` 值，如清单 25-20 所示。

```cshtml
Cities

@await Component.InvokeAsync("Time")

@RenderBody()
```

清单 25-20. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中指定固定缓存过期时间点

我指定数据应缓存到 2100 年。这不是一个有用的缓存策略，因为应用程序很可能在下个世纪开始之前重启，但它确实说明了如何指定未来的固定时间点，而不是相对于内容缓存时刻的过期时间点。

### 设置最后使用过期时间

`expires-sliding` 属性用于指定一个时间段，如果内容在此期间未被从缓存中检索，则过期。在清单 25-21 中，我指定了一个十秒的滑动过期时间。

```cshtml
Cities

@await Component.InvokeAsync("Time")

@RenderBody()
```

清单 25-21. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中指定最后使用过期时间

你可以通过运行应用程序并定期重新加载页面来查看 `expires-sliding` 属性的效果。只要你在十秒内重新加载页面，就会使用缓存的内容。如果你等待超过十秒才重新加载页面，那么缓存的内容将被丢弃，视图组件将用于生成新内容，并且该过程将重新开始。

### 使用缓存变体

默认情况下，所有请求都会收到相同的缓存内容。`CacheTagHelper` 类可以维护不同版本的缓存内容，并使用它们来满足不同类型的 HTTP 请求，这是通过使用名称以 `vary-by` 开头的属性之一来指定的。清单 25-22 展示了如何使用 `vary-by-route` 属性，根据路由系统匹配的 `action` 值创建缓存变体。

```cshtml
Cities

@await Component.InvokeAsync("Time")

@RenderBody()
```

清单 25-22. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中创建缓存变体

# 缓存变体与应用程序相对 URL

如果你运行应用程序，并使用两个浏览器标签页或窗口请求 `/Home/Index` 和 `/Home/Create` URL，你会看到每个窗口都接收到自己带有独立过期时间的缓存内容，因为每个请求都会产生不同的 `action` 路由值。`CacheTagHelper` 类支持一系列定义不同变体的属性，包括为单个用户缓存内容。

还有一个 `vary-by` 标头，允许你使用任何数据值定义任意的缓存变体。在清单 25-23 中，我通过指定直接从路由数据中获取的值，重新创建了 `vary-by-route` 属性的效果。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

清单 25-23.
在 Views/Shared 文件夹的 _Layout.cshtml 文件中指定自定义缓存变体
```

`vary-by` 属性可用于创建更复杂的缓存变体，但应谨慎使用，因为很容易失控，最终创建出过于具体的变体，导致缓存中的内容在过期前从未被重用。

## 使用应用程序相对 URL

最后一个内置的标签助手是 `UrlResolutionTagHelper` 类，它用于提供对应用程序相对 URL 的支持，这些 URL 以波浪号（`∼` 字符）为前缀。在清单 25-24 中，我更改了共享布局中的 `link` 元素，使其使用显式定义的 URL，而不是使用标签助手从路由系统生成 URL。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

清单 25-24.
在 Views/Shared 文件夹的 _Layout.cshtml 文件中使用显式 URL
```

只要你理解如果更改应用程序的 URL 方案，就必须更新它们，那么显式 URL 是完全可接受的。对于许多应用程序来说，这是你唯一需要考虑的事情。

然而，某些应用程序将部署到共享环境中，其中单个服务器支持多个应用程序，这些应用程序通过在 URL 中添加前缀来区分。在清单 25-25 中，我更改了应用程序的配置，以便请求管道设置为处理带有 `mvcapp` 前缀的请求，模拟共享环境。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Cities.Models;
namespace Cities {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.Map("/mvcapp", appBuilder => {
appBuilder.UseStatusCodePages();
appBuilder.UseDeveloperExceptionPage();
appBuilder.UseStaticFiles();
appBuilder.UseMvcWithDefaultRoute();
});
}
}
}
清单 25-25.
在 Cities 文件夹的 Startup.cs 文件中添加 URL 前缀
```

`Map` 方法允许使用不同的前缀设置多个请求管道。在日常的 MVC 开发中，这不是一个特别有用的功能，因为你可以使用路由系统在 MVC 应用程序内部创建 URL 前缀。但对于本章来说，这是一个有用的功能，因为它意味着每个 URL 都由客户端请求，包括对静态内容的请求。

你可以通过启动应用程序并请求 `/mvcapp` URL 来看到出现的问题，该 URL 现在是应用程序的默认 URL，并指向 `Home` 控制器上的 `Index` 操作。现在所有 URL 都必须以 `/mvcapp` 开头，`link` 元素中样式表的显式 URL 不起作用，这意味着应用程序中的内容无法设置样式，如图 25-7 所示。（你可能需要清除浏览器缓存才能看到问题。）

![A338050_7_En_25_Fig7_HTML.jpg](img/A338050_7_En_25_Fig7_HTML.jpg)

`图 25-7.` 显式定义 URL 的效果

我可以通过更新显式 URL 以包含前缀来解决此问题，但这并不总是可行的，因为前缀可能在部署时更改，或者在开发时可能未知。更好的解决方案是使用应用程序相对 URL，其中静态内容的路径相对于可能已配置的任何前缀进行表示，如清单 25-26 所示。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

清单 25-26.
在 Views/Shared 文件夹的 _Layout.cshtml 文件中使用应用程序相对 URL
```

`UrlResolutionTagHelper` 类会检测到波浪号，并将其替换为访问 `wwwroot` 文件夹内容所需的路径。如果你运行应用程序，你会看到内容已设置样式，并且检查发送到浏览器的 HTML 将显示 `link` 元素包含一个包含 `mvcapp` 前缀的 URL。

`UrlResolutionTag` 助手会在多种元素中查找 URL，如表 25-9 所述。

> **提示**
> 如果你使用另一个内置的标签助手从路由系统生成 URL，它们生成的 HTML 将自动包含任何所需的前缀，该前缀从 `HttpRequest.PathBase` 上下文属性获取，其值由托管应用程序的服务器提供。

`表 25-9.` `UrlResolutionTagHelper` 转换的元素和属性

| 元素 | 属性 |
| --- | --- |
| `a` | `href` |
| `applet` | `archive` |
| `area` | `href` |
| `audio` | `src` |
| `base` | `href` |
| `blockquote` | `cite` |
| `button` | `formaction` |
| `del` | `cite` |
| `embed` | `src` |
| `form` | `action` |
| `html` | `manifest` |
| `iframe` | `src` |
| `img` | `src`, `srcset` |
| `input` | `src`, `formaction` |
| `ins` | `cite` |
| `link` | `href` |
| `menuitem` | `icon` |
| `object` | `archive`, `data` |
| `q` | `cite` |
| `script` | `src` |
| `source` | `src`, `srcset` |
| `track` | `src` |
| `video` | `src`, `poster` |

## 总结