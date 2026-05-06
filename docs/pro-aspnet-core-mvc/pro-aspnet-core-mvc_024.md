# 缓存内容管理

`cache`元素用于包围应添加到缓存中的内容。在清单 25-16 中，我使用了`cache`属性将视图组件的输出添加到缓存中。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

Listing 25-16.
在 _Layout.cshtml 文件中缓存内容
```

应用不带任何属性的`cache`元素会告诉 MVC 重用该内容以满足所有未来请求。如果启动应用程序，视图组件生成的内容将被缓存，因此即使重新加载页面，也会显示相同的时间。

> **提示**：`CacheTagHelper`类使用的缓存是基于内存的，这意味着其容量受可用 RAM 限制。当容量不足时，内容将从缓存中逐出，并且当应用程序停止或重新启动时，整个缓存内容将丢失。

## 设置缓存过期

`expires-*`属性允许您指定缓存内容的过期时间，可以表示为绝对时间、相对于当前时间的时间，或缓存内容未被请求的时间段。在清单 25-17 中，我使用了`expires-after`属性来指定内容应缓存 15 秒。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

Listing 25-17.
在 _Layout.cshtml 文件中设置缓存过期
```

如果运行应用程序，您将看到缓存数据在 15 秒后过期，之后重新加载页面将调用视图组件并创建一个新的缓存条目，该条目将持续另外 15 秒。

## 设置固定过期时间点

您可以使用`expires-on`属性指定缓存内容过期的固定时间，该属性接受一个`DateTime`值，如清单 25-18 所示。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

Listing 25-18.
在 _Layout.cshtml 文件中指定固定缓存过期时间点
```

我指定数据应缓存到 2100 年。这不是一个有用的缓存策略，因为应用程序很可能在下个世纪开始之前重新启动，但它确实说明了如何指定未来的固定时间点，而不是相对于内容缓存时刻的过期时间点。

## 设置最后使用过期时间

`expires-sliding`属性用于指定内容在未被从缓存中检索后过期的时长。在清单 25-19 中，我指定了 10 秒的滑动过期时间。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

Listing 25-19.
在 _Layout.cshtml 文件中指定最后使用缓存过期时间
```

您可以通过运行应用程序并定期重新加载页面来查看`expires-sliding`属性的效果。只要您在 10 秒内重新加载页面，就会使用缓存内容。如果等待超过 10 秒才重新加载页面，则缓存内容将被丢弃，视图组件将用于生成新内容，并且该过程将重新开始。

## 使用缓存变体

默认情况下，所有请求都接收相同的缓存内容。`CacheTagHelper`类可以维护不同版本的缓存内容，并使用它们来满足不同类型的 HTTP 请求，通过使用名称以`vary-by`开头的属性之一来指定。清单 25-20 展示了使用`vary-by-route`属性基于路由系统匹配的`action`值创建缓存变体。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

Listing 25-20.
在 _Layout.cshtml 文件中创建缓存变体
```

如果运行应用程序并使用两个浏览器标签或窗口请求`/Home/Index`和`/Home/Create` URL，您将看到每个窗口接收自己的缓存内容及其自己的过期时间，因为每个请求产生不同的`action`路由值。`CacheTagHelper`类支持一系列定义不同变体的属性，包括为单个用户缓存内容。

还有一个`vary-by`标头，允许您使用任何数据值定义任意缓存变体。在清单 25-21 中，我通过指定直接从路由数据获取的值，重新创建了`vary-by-route`属性的效果。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

Listing 25-21.
在 _Layout.cshtml 文件中指定自定义缓存变体
```

`vary-by`属性可用于创建更复杂的缓存变体，但应谨慎使用，因为很容易过度使用，最终创建的变体过于具体，以至于缓存中的内容在过期前永远不会被重用。

## 使用应用程序相对 URL

最后一个内置标签助手是`UrlResolutionTagHelper`类，它用于提供对应用程序相对 URL 的支持，这些 URL 以波浪号（`~`字符）为前缀。在清单 25-22 中，我更改了共享布局中的`link`元素，使其使用显式定义的 URL，而不是使用标签助手从路由系统生成 URL。

```
Cities

@await Component.InvokeAsync("Time")

@RenderBody()

Listing 25-22.
在 _Layout.cshtml 文件中使用显式 URL
```

只要您理解如果更改应用程序的 URL 架构，就必须更新它们，显式 URL 是完全可接受的。对于许多应用程序来说，这是您唯一需要考虑的事项。

然而，某些应用程序将部署在共享环境中，其中单个服务器支持多个应用程序，这些应用程序通过向 URL 添加前缀来区分。在清单 25-23 中，我更改了应用程序的配置，使请求管道设置为处理带有`mvcpp`前缀的请求，模拟共享环境。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Cities.Models;
namespace Cities {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.Map("/mvcapp", appBuilder => {
appBuilder.UseStatusCodePages();
appBuilder.UseDeveloperExceptionPage();
appBuilder.UseStaticFiles();
appBuilder.UseMvcWithDefaultRoute();
});
}
}
}
Listing 25-23.
在 Startup.cs 文件中添加 URL 前缀
```

`Map`方法允许设置多个具有不同前缀的请求管道。在日常 MVC 开发中，这不是一个特别有用的功能，因为您可以使用路由系统在 MVC 应用程序内创建 URL 前缀。但对于本章来说，这是一个有用的功能，因为它意味着每个 URL 都由客户端请求，包括对静态内容的请求。

您可以通过启动应用程序并请求`/mvcapp` URL 来查看出现的问题，该 URL 现在是应用程序的默认 URL，并针对`Home`控制器的`Index`操作。现在所有 URL 都必须以`/mvcapp`开头，`link`元素中样式表的显式 URL 无法工作，这意味着应用程序中的内容无法设置样式，如图 25-7 所示。

![A338050_6_En_25_Fig7_HTML.jpg](img/A338050_6_En_25_Fig7_HTML.jpg)

**图 25-7.** 显式定义 URL 的效果



