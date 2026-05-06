# `OnActionExecuting()` 方法

`OnActionExecuting()` 方法在操作方法执行之前立即执行，而 `OnActionExecuted()` 方法在操作方法执行之后立即执行。操作筛选器可以短路操作方法以及被操作筛选器包装的任何筛选器（执行顺序和包装机制将在稍后介绍）。

## 页面筛选器

`OnHandlerSelected()` 方法在选择处理程序方法之后、模型绑定发生之前执行。`OnPageHandlerExecuting()` 方法在模型绑定完成后执行，而 `OnPageHandlerExecuted()` 方法在处理程序方法执行后执行。

## 异常筛选器

异常筛选器可在应用程序中实现一致的错误处理。当控制器创建、模型绑定、操作筛选器或操作方法、页面筛选器或页面处理程序方法中引发未处理的异常时，`OnException()` 方法会执行。

## 结果筛选器

结果筛选器包装了操作方法中 `IActionResult` 的执行过程。一个常见场景是使用结果筛选器将标头信息添加到 HTTP 响应消息中。`OnResultExecuting()` 方法在响应之前执行，而 `OnResultExecuted()` 方法在响应开始后执行。

#### 总结

本章介绍了 ASP.NET Core，是涵盖 ASP.NET Core 系列章节的第一章。本章首先简要回顾了 ASP.NET 的历史，然后介绍了经典 ASP.NET MVC 和 ASP.NET Web API 中同样存在于 ASP.NET Core 的功能。

下一部分创建了解决方案和项目，更新了端口，并探讨了如何运行和调试 ASP.NET Core Web 应用程序和服务。

在下一章中，你将深入了解 ASP.NET Core 中新增的许多功能。

##### 第 31 章：深入探索 ASP.NET Core

本章将深入探讨 ASP.NET Core 中的新功能。在学习这些功能的过程中，你将把它们添加到上一章“ASP.NET Core 简介”中创建的项目中。

## ASP.NET Core 的新特性

除了支持 ASP.NET MVC 和 ASP.NET Web API 的基础功能外，微软还在先前框架的基础上增加了一系列新功能和改进。除了框架和控制器的统一之外，现在还支持使用 Razor 页面构建新型 Web 应用程序。以下列出了一些额外的改进和创新：

- 基于 Razor 页面的 Web 应用程序
- 环境感知
- 包含顶级语句的最小模板
- 面向云、基于环境的配置系统
- 内置依赖注入
- 选项模式
- HTTP 客户端工厂
- 灵活的开发和部署模型
- 轻量级、高性能、模块化的 HTTP 请求管道
- 标记帮助程序（将在后续章节介绍）
- 视图组件（将在后续章节介绍）
- 性能大幅提升
- 集成日志记录

## Razor 页面

使用 ASP.NET Core 创建 Web 应用程序的另一种选择是使用 Razor 页面。与使用 MVC 模式不同，Razor 页面应用程序（顾名思义）是以*页面*为中心的。每个 Razor 页面由两个文件组成：页面文件（例如 `Index.cshtml`）是视图，而 `PageModel` C# 类（例如 `Index.cshtml.cs`）则作为页面文件的后置代码文件。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_31`](https://doi.org/10.1007/978-1-4842-7869-7_31#DOI)

> **注意** 基于 Razor 页面的 Web 应用程序也支持部分视图和布局视图，这些内容将在后续章节中详细介绍。

### Razor 页面文件

与基于 MVC 的 Web 应用程序一样，Razor 页面文件负责呈现页面内容并接收用户输入。它应保持轻量，并将工作委托给 `PageModel` 类。

Razor 页面文件将在[第 34 章](https://doi.org/10.1007/978-1-4842-7869-7_34)中深入探讨。

### `PageModel` 类



##### 排版后的内容

与 MVC 风格应用程序中的 `Controller` 类类似，`PageModel` 类为基于 Razor 页面的 Web 应用程序提供了辅助方法。Razor 页面继承自 `PageModel` 类，通常以 `Model` 后缀命名，例如 `CreateModel`。在路由到页面时，`Model` 后缀会被省略。表 31-1 列出了最常用的方法，表 31-2 列出了 HTTP 状态码辅助方法。

**表 31-1.** `Controller` 类提供的部分辅助方法

| 辅助方法 | 作用说明 |
| --- | --- |
| `HttpContext` | 返回当前执行操作的 `HttpContext`。 |
| `Request` | 返回当前执行操作的 `HttpRequest`。 |
| `Response` | 返回当前执行操作的 `HttpResponse`。 |
| `RouteData` | 返回当前执行操作的 `RouteData`（路由将在本章后面介绍）。 |
| `ModelState` | 返回模型在模型绑定和验证方面的状态（两者均在本章后面介绍）。 |
| `Url` | 返回 `IUrlHelper` 的实例，提供构建 ASP.NET Core MVC 应用程序和服务 URL 的途径。 |
| `ViewData` | 通过 `ViewDataDictionary` 和 `TempData` 向视图提供数据。 |
| `TempData` | `TempDataDictionary` |
| `Page` | 返回一个 `PageResult`（派生自 `ActionResult`）作为 HTTP 响应。 |
| `PartialView` | 向响应管道返回一个 `PartialViewResult`。 |
| `ViewComponent` | 向响应管道返回一个 `ViewComponentResult`。 |
| `OnPageHandlerSelected` | 在页面处理程序方法被选中但尚未进行模型绑定时执行。 |
| `OnPageHandlerExecuting` | 在页面处理程序方法执行之前执行。 |
| `OnPageHandlerExecutionAsync` | `OnPageHandlerExecuting` 的异步版本。 |
| `OnPageHandlerExecuted` | 在页面处理程序方法执行之后执行。 |
| `OnPageHandlerSelectionAsync` | `OnPageHandlerSelected` 的异步版本。 |
| `User` | 返回 `ClaimsPrincipal` 用户。 |
| `Content` | 向响应返回一个 `ContentResult`。重载方法允许添加内容类型和编码定义。 |
| `File` | 向响应返回一个 `FileContentResult`。 |
| `Redirect` | 一系列方法，通过返回 `RedirectResult` 将用户重定向到另一个 URL。 |
| `LocalRedirect` | 一系列方法，仅当 URL 是本地 URL 时才将用户重定向到该 URL。比通用的 `Redirect` 方法更安全。 |
| `RedirectToAction` | 一系列方法，重定向到另一个操作方法、Razor 页面或命名路由。路由将在本章后面介绍。 |
| `RedirectToPage` | （同上） |
| `RedirectToRoute` | （同上） |
| `TryUpdateModelAsync` | 用于显式模型绑定。 |
| `TryValidateModel` | 用于显式模型验证。 |

**表 31-2.** `PageModel` 类提供的部分 HTTP 状态码辅助方法

| 辅助方法 | HTTP 状态码操作结果 | 状态码 |
| --- | --- | --- |
| `NotFound` | `NotFoundResult` | 404 |
| `Forbid` | `ForbidResult` | 403 |
| `BadRequest` | `BadRequestResult` | 400 |
| `StatusCode(int)` | `StatusCodeResult` | 由 `int` 参数定义。 |
| `StatusCode(int, object)` | `ObjectResult` | 由 `int` 参数定义。 |

你可能会惊讶地看到一些来自 `Controller` 类的熟悉方法。正如你之前所见，并且将在后续章节中继续看到的那样，基于 Razor 页面的应用程序共享了 MVC 风格应用程序的许多特性。

## 页面处理程序方法

如路由部分所述，Razor 页面定义了处理程序方法来处理 HTTP Get 和 Post 请求。`PageModel` 类同时支持同步和异步处理程序方法。所处理的 HTTP 动词基于方法名称，其中 `OnPost()`/`OnPostAsync()` 处理 HTTP Post 请求，而 `OnGet()`/`OnGetAsync()` 处理 HTTP Get 请求。异步版本如下所示：

```csharp
public class DeleteModel : PageModel
{
    public async Task<IActionResult> OnGetAsync(int? id)
    {
        //在此处处理 get 请求
    }

    public async Task<IActionResult> OnPostAsync(int? id)
    {
        //在此处处理 post 请求
    }
}
```

处理程序方法的名称可以更改，并且可以为每个 HTTP 动词定义多个处理程序方法。



