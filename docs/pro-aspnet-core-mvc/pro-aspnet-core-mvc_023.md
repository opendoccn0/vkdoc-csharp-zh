# 锚元素的内置标签帮助器属性

| 名称 | 描述 |
| --- | --- |
| `asp-action` | 此属性指定 URL 将指向的操作方法。 |
| `asp-controller` | 此属性指定 URL 将指向的控制器。 |
| `asp-area` | 此属性指定 URL 将指向的区域。 |
| `asp-fragment` | 此属性用于指定 URL 片段（出现在 `#` 字符之后的部分）。 |
| `asp-host` | 此属性指定 URL 将指向的主机名称。 |
| `asp-protocol` | 此属性指定 URL 将使用的协议。 |
| `asp-route` | 此属性指定用于生成 URL 的路由名称。 |
| `asp-route-*` | 名称以 `asp-route-` 开头的属性用于为 URL 指定附加值，例如 `asp-route-id` 属性用于为路由系统的 `id` 段提供值。 |

`AnchorTagHelper` 简单且可预测，可以轻松地在 `a` 元素中生成使用应用程序路由配置的 URL。在清单 25-11 中，我更新了 `Index.cshtml` 视图中的 `a` 元素，使其 `href` 属性由标签帮助器生成。

```
@model IEnumerable<City>
@{  Layout = "_Layout"; }

<table>
    <tr><th>名称</th><th>国家</th><th>人口</th></tr>
    @foreach (var city in Model) {
        <tr>
            <td>@city.Name</td>
            <td>@city.Country</td>
            <td>@city.Population?.ToString("#,###")</td>
        </tr>
    }
</table>
<a asp-action="Create">创建</a>
```

如果你运行应用程序并请求 `/Home/Index` URL，你会看到标签帮助器已将 `a` 元素转换为如下形式：

```
<a href="/Home/Create">创建</a>
```

## 处理图像元素

`ImageTagHelper` 类用于通过 `img` 元素的 `src` 属性为图像提供缓存破坏功能，使应用程序能够利用缓存的同时，确保对图像的修改能立即生效。`ImageTagHelper` 类作用于定义了 `asp-append-version` 属性的 `img` 元素，该属性在表 25-7 中进行了快速参考说明。

**表 25-7.** 图像元素的内置标签帮助器属性

| 名称 | 描述 |
| --- | --- |
| `asp-append-version` | 此属性用于启用缓存破坏功能，详见“理解缓存破坏”侧边栏。 |

在清单 25-12 中，我在共享布局中添加了一个 `img` 元素，用于显示本章开始时添加到项目中的城市天际线图像。（为简洁起见，我还重置了 `style` 元素，使其使用本地文件。）

```
<!DOCTYPE html>
<html>
<head>
    <title>城市</title>
    <link href="/lib/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet" />
</head>
<body>
    <img src="/images/cityskyline.jpg" asp-append-version="true" />
    @RenderBody()
</body>
</html>
```

如果你运行应用程序，你会看到图像显示在每个页面的顶部。如果你检查发送到浏览器的 HTML，你会看到用于请求图像文件的 URL 包含一个版本校验和，如下所示：

```
<img src="/images/cityskyline.jpg?v=Kl_dqr9NVtnMqMZ9TjnF8Q" />
```

与 JavaScript 文件和 CSS 样式表的缓存破坏功能一样，URL 中包含的校验和将保持不变，直到文件被修改。

## 使用数据缓存

MVC 包含一个内存缓存，可用于缓存内容片段以加速视图渲染。要缓存的内容在视图文件中使用 `cache` 元素表示，该元素由 `CacheTagHelper` 类使用表 25-8 中描述的属性进行处理。

**表 25-8.** `cache` 元素的内置标签帮助器属性

| 名称 | 描述 |
| --- | --- |
| `enabled` | 此 `bool` 属性用于控制是否缓存 `cache` 元素的内容。省略此属性将启用缓存。 |
| `expires-on` | 此属性用于指定缓存内容过期的绝对时间，以 `DateTime` 值表示。 |
| `expires-after` | 此属性用于指定缓存内容过期的相对时间，以 `TimeSpan` 值表示。 |
| `expires-sliding` | 此属性用于指定缓存内容自上次使用后过期的滑动时间，以 `TimeSpan` 值表示。 |
| `vary-by-header` | 此属性用于指定请求头的名称，该请求头将用于管理缓存内容的不同版本。 |
| `vary-by-query` | 此属性用于指定查询字符串键的名称，该键将用于管理缓存内容的不同版本。 |
| `vary-by-route` | 此属性用于指定路由变量的名称，该变量将用于管理缓存内容的不同版本。 |
| `vary-by-cookie` | 此属性用于指定 Cookie 的名称，该 Cookie 将用于管理缓存内容的不同版本。 |
| `vary-by-user` | 此 `bool` 属性用于指定是否使用经过身份验证的用户名来管理缓存内容的不同版本。 |
| `vary-by` | 此属性会被求值，以提供一个用于管理内容不同版本的键。 |
| `priority` | 此属性用于指定相对优先级，当内存缓存空间不足并清除未过期的缓存内容时，会考虑此优先级。 |

> **注意：** 缓存是重用内容片段的有用工具，这样就不必为每个请求都生成内容。但有效使用缓存需要仔细思考和规划。虽然缓存可以提高应用程序的性能，但也可能产生奇怪的效果，例如用户收到过时内容、多个缓存包含不同版本的内容，以及由于应用程序旧版本缓存的内容与新版本内容混合而导致更新部署失败。除非你有明确定义的需要解决的性能问题，否则不要启用缓存，并确保你了解缓存将产生的影响。

为了演示缓存属性的工作方式，我创建了 `Components` 文件夹，添加了一个名为 `TimeViewComponent.cs` 的类文件，并用它定义了清单 25-13 中所示的视图组件。

```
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

`Invoke` 方法选择默认视图，并提供一个 `DateTime` 对象作为视图模型。为了给视图组件提供视图，我创建了 `Views/Home/Components/Time` 文件夹，并添加了一个名为 `Default.cshtml` 的视图文件，其标记如清单 25-14 所示。

```
@model DateTime

<p>渲染于 @Model.ToString("HH:mm:ss")</p>
```

`DateTime` 模型对象用于显示当前时间，精确到秒。在清单 25-15 中，我将上一节中的 `img` 元素替换为一个 `@await Component.InvokeAsync` 表达式，该表达式调用视图组件。

```
<!DOCTYPE html>
<html>
<head>
    <title>城市</title>
    <link href="/lib/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet" />
</head>
<body>
    @await Component.InvokeAsync("Time")
    @RenderBody()
</body>
</html>
```

如果你运行应用程序，你会看到显示内容渲染时间的横幅。等待几秒钟并重新加载页面，你会看到显示的时间发生了变化，如图 25-6 所示。

![A338050_6_En_25_Fig6_HTML.jpg](img/A338050_6_En_25_Fig6_HTML.jpg)

**图 25-6.** 在示例应用程序中显示时间



