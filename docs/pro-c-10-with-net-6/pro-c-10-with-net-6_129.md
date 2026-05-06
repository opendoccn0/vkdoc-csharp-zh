# 约定优于配置

ASP.NET MVC 和 ASP.NET Web API 通过引入特定约定，减少了所需的配置量。遵循这些约定时，它们能减少手动（或模板化）配置的工作量，但也要求开发者了解这些约定才能充分利用它们。其中两个主要约定包括命名约定和目录结构。

## 命名约定

ASP.NET Core 中存在多种命名约定，适用于 MVC 风格和 RESTful 服务应用程序，以及基于 Razor 页面的应用程序。例如，控制器通常除了继承自 `Controller`（或 `ControllerBase`）之外，还会以 `Controller` 后缀命名（如 `HomeController`）。通过路由访问时，`Controller` 后缀会被省略。当路由到以 `Async` 后缀命名的异步操作方法时，`Async` 后缀会被省略。Razor 页面的代码隐藏文件以 `Model` 后缀命名（`ErrorModel`），该后缀与 `Controller` 和 `Async` 后缀一样会被省略。这种省略后缀的约定在 ASP.NET Core 中反复出现。

另一个命名约定用于定位控制器操作方法的视图。在查找控制器的视图时，控制器名称去掉后缀后的部分即为起始搜索位置。默认情况下，操作方法将呈现与方法同名的视图。

后续章节将介绍许多 ASP.NET Core 约定的示例。

## 第 30 章 ■ ASP.NET Core 简介

### 控制器和操作（基于 MVC 的 Web 应用和 RESTful 服务）

与 ASP.NET MVC 和 ASP.NET Web API 一样，控制器和操作方法是 ASP.NET Core MVC 风格 Web 应用程序或 RESTful 服务应用程序的核心。

> **注意：** Razor 页面继承自 `PageModel` 类，这将在下一章中介绍。

### Controller 类

如前所述，ASP.NET Core 统一了 ASP.NET MVC5 和 ASP.NET Web API。这种统一还将 MVC5 和 Web API 2.2 中的 `Controller`、`ApiController` 和 `AsyncController` 基类合并为一个新类 `Controller`，该类自身有一个名为 `ControllerBase` 的基类。ASP.NET Core Web 应用程序控制器继承自 `Controller` 类，而 ASP.NET Core 服务控制器继承自 `ControllerBase` 类（将在下文介绍）。

`Controller` 类为 MVC 风格的 Web 应用程序提供了大量辅助方法。表 30-1 列出了最常用的方法。

**表 30-1.** `Controller` 类提供的部分辅助方法

| 辅助方法 | 用途说明 |
| --- | --- |
| `ViewData` `TempData` `ViewBag` | 通过 `ViewDataDictionary`、`TempDataDictionary` 和动态 `ViewBag` 传输向视图提供数据。 |
| `View` | 返回一个 `ViewResult`（派生自 `ActionResult`）作为 HTTP 响应。默认返回与操作方法同名的视图，也可指定特定视图。所有选项都允许指定一个强类型视图模型并发送给 `View`。 |
| `PartialView` | 向响应管道返回一个 `PartialViewResult`。 |
| `ViewComponent` | 向响应管道返回一个 `ViewComponentResult`。 |
| `Json` | 返回一个 `JsonResult`，其中包含一个序列化为 JSON 的对象作为响应。 |
| `OnActionExecuting` | 在操作方法执行之前执行。 |
| `OnActionExecutionAsync` | `OnActionExecuting` 的异步版本。 |
| `OnActionExecuted` | 在操作方法执行之后执行。 |

### ControllerBase 类

`ControllerBase` 类为 ASP.NET Core MVC 风格 Web 应用程序和 RESTful 服务提供了核心功能，此外还提供了用于返回 HTTP 状态码的辅助方法。表 30-2 列出了 `ControllerBase` 中的一些核心功能。

**表 30-2.** `ControllerBase` 类提供的部分辅助方法

| 辅助方法 | 用途说明 |
| --- | --- |
| `HttpContext` | 返回当前执行操作的 `HttpContext`。 |
| `Request` | 返回当前执行操作的 `HttpRequest`。 |
| `Response` | （内容继续...） |



