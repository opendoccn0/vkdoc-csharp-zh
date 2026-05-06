# 筛选器

本书其他部分已涵盖大部分筛选器。但有两个筛选器——`RequireHttps` 和 `OutputCache`——确实不适合归入其他章节，因此我们将在此处说明其用法。

### 使用 `RequireHttps` 筛选器

`RequireHttps` 筛选器允许您强制对操作使用 HTTPS 协议。它会将用户的浏览器重定向到同一操作，但使用 `https://` 协议前缀。

您可以重写 `HandleNonHttpsRequest` 方法，以便在收到非安全请求时创建自定义行为。此筛选器仅适用于 GET 请求。如果以这种方式重定向 POST 请求，表单数据值将会丢失。

> **注意** 如果在使用 `RequireHttps` 筛选器时遇到控制筛选器执行顺序的问题，原因在于这是一个授权筛选器，而非操作筛选器。有关不同类型筛选器如何排序的详细信息，请参阅本章前面的“筛选器执行顺序”部分。

### 使用 `OutputCache` 筛选器

`OutputCache` 筛选器告知 MVC 框架缓存操作方法产生的输出，以便相同内容可重复用于服务后续对同一 URL 的请求。缓存操作输出可以显著提升性能，因为处理请求所需的大部分耗时活动（例如查询数据库）都被避免了。当然，缓存的缺点在于您只能对所有请求生成完全相同的响应，这并非适用于所有操作方法。

`OutputCache` 筛选器使用核心 ASP.NET 平台中的输出缓存功能。如果您曾在 Web Forms 应用程序中使用过输出缓存，您会熟悉其配置选项。

`OutputCache` 筛选器可通过影响 `Cache-Control` 标头中发送的值来控制客户端缓存。表 13-10 显示了您可以为该筛选器设置的参数。

*表 13-10. `OutputCache` 筛选器的参数*

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| `Duration` | `int` | 必需——指定输出在缓存中保留的时间（以秒为单位）。 |
| `VaryByParam` | `string`（分号分隔列表） | 告知 ASP.NET 为匹配这些名称的 `Request.QueryString` 和 `Request.Form` 值的每种组合使用不同的缓存条目。默认值 `none` 表示“不因查询字符串或表单值而变化”。另一个选项是 `*`，表示“因所有查询字符串和表单值而变化”。如果未指定，则使用默认值 `none`。 |
| `VaryByHeader` | `string`（分号分隔列表） | 告知 ASP.NET 为这些 HTTP 标头名称中发送的值的每种组合使用不同的缓存条目。 |
| `VaryByCustom` | `string` | 如果指定，ASP.NET 会调用 `Global.asax` 中的 `GetVaryByCustomString` 方法，并将此任意字符串值作为参数传递，以便您可以生成自己的缓存键。特殊值 `browser` 用于根据浏览器名称和主版本号来区分缓存。 |
| `VaryByContentEncoding` | `string`（分号分隔列表） | 允许 ASP.NET 为浏览器可能请求的每种内容编码（例如 `gzip` 和 `deflate`）创建单独的缓存条目。 |
| `Location` | `OutputCacheLocation` | 指定输出缓存的位置。可取枚举值 `Server`（仅服务器内存）、`Client`（仅访客浏览器）、`Downstream`（访客浏览器或任何中间 HTTP 缓存设备，如代理服务器）、`ServerAndClient`（`Server` 和 `Client` 的组合）、`Any`（`Server` 和 `Downstream` 的组合）或 `None`（不缓存）。如果未指定，则采用默认值 `Any`。 |
| `NoStore` | `bool` | 如果为 `true`，则告知 ASP.NET 向浏览器发送 `Cache-Control: no-store` 标头，指示浏览器仅在显示页面所需的时间内缓存该页面。这仅用于保护非常敏感的数据。 |
| `CacheProfile` | `string` | 如果指定，则指示 ASP.NET 从 `Web.config` 中名为 `<outputCacheSettings>` 的特定部分获取缓存设置。 |
| `SqlDependency` | `string` | 如果您指定一个数据库/表名对，则 |



当底层数据库数据发生变化时，`cached data` 将自动过期。这需要借助 ASP.NET SQL 缓存依赖功能，其配置过程可能相当复杂。有关更多详细信息，请参阅 [`msdn.microsoft.com/en-us/library/ms178604.aspx`](http://msdn.microsoft.com/en-us/library/ms178604.aspx)。

`OutputCache` 过滤器的一个优秀特性是它可以应用于子操作。*子操作* 是通过视图中的 `Html.Action` 辅助方法调用的。这是 MVC 3 中的一项新功能，它允许你选择性地缓存响应的某些部分，而其他部分则动态生成。我们将在第 15 章详细讨论子操作，但清单 13-30 提供了一个简单的演示。

*清单 13-30. 缓存子操作的输出*

```
public class ExampleController : Controller {
    public ActionResult Index() {
        Response.Write("Action method is running: " + DateTime.Now);
        return View();
    }

    [OutputCache(Duration = 30)]
    public ActionResult ChildAction() {
        Response.Write("Child action method is running: " + DateTime.Now);
        return View();
    }
}
```

该清单中的控制器定义了两个操作方法：

- `ChildAction` 方法应用了 `OutputCache` 过滤器。这是我们将从视图中调用的操作方法。
- `Index` 操作方法将是父操作。

两个操作方法都将它们被执行的时间写入 `Response` 对象。

![Image 148](img/index-454_1.png)

## 过滤器

清单 31 展示了 `Index.cshtml` 视图（它与 `Index` 操作方法相关联）。

*清单 13-31. 调用已缓存子操作的视图*

```
@{
    ViewBag.Title = "Index";
}

<h2>这是主操作视图</h2>
@Html.Action("ChildAction")
```

你可以看到我们在视图末尾调用了 `ChildAction` 方法。`ChildAction` 方法的视图如清单 13-32 所示。

*清单 13-32. ChildAction.cshtml 视图*

```
@{
    Layout = null;
}

<h4>这是子操作视图</h4>
```

要测试缓存子操作的效果，请启动应用程序并导航到将调用 `Index` 操作的 URL。第一次执行此操作时，你会看到父操作和子操作在其响应中包含的消息中报告的时间相同。如果你重新加载页面（或使用不同的浏览器导航到相同的 URL），你会看到父操作报告的时间发生了变化，但子操作的时间保持不变。这告诉我们，我们看到的是来自原始调用的缓存输出，如图 13-8 所示。

*图 13-8. 缓存子操作的效果*

### 总结

在本章中，你已经了解了如何将处理横切关注点的逻辑封装为过滤器。我们向你展示了可用的不同种类的过滤器以及如何实现它们中的每一种。你了解了过滤器如何作为属性应用于控制器和操作方法，以及如何将它们作为全局过滤器应用。过滤器是一种扩展请求处理过程中所应用逻辑的方法，而无需将该逻辑包含在操作方法中。这是一个强大而优雅的特性。

