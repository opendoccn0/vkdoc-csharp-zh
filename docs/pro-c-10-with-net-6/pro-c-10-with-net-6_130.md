# ControllerBase 类成员

返回当前正在执行的操作的 `HttpResponse`。

`RouteData`

返回当前正在执行的操作的 `RouteData`（路由将在本章后面介绍）。

`ModelState`

返回模型在模型绑定和验证方面的状态（两者均将在本章后面介绍）。

`Url`

返回 `IUrlHelper` 的一个实例，提供对 ASP.NET Core MVC 应用程序和服务构建 URL 的访问。

`User`

返回 `ClaimsPrincipal` 用户。

`Content`

向响应返回一个 `ContentResult`。重载允许添加内容类型和编码定义。

`File`

向响应返回一个 `FileContentResult`。

`Redirect`

一系列通过返回 `RedirectResult` 将用户重定向到另一个 URL 的方法。

`LocalRedirect`

一系列仅在 URL 为本地 URL 时将用户重定向到另一个 URL 的方法。比通用的 `Redirect` 方法更安全。

`RedirectToAction`、`RedirectToPage`、`RedirectToRoute`

一系列重定向到另一个操作方法、Razor 页面或命名路由的方法。路由将在本章后面介绍。

`TryUpdateModelAsync`

用于显式模型绑定（将在本章后面介绍）。

`TryValidateModel`

用于显式模型验证（将在本章后面介绍）。

表 30-3 涵盖了 `ControllerBase` 类提供的一些用于返回 HTTP 状态码的辅助方法。

**表 30-3.** `ControllerBase` 类提供的部分 HTTP 状态码辅助方法

| 辅助方法 | HTTP 状态码操作结果 | 状态码 |
|---------------|-------------------------------|-------------|
| `NoContent` | `NoContentResult` | |
| `Ok` | `OkResult` | |
| `NotFound` | `NotFoundResult` | |
| `BadRequest` | `BadRequestResult` | |
| `Created`、`CreatedAtAction`、`CreatedAtRoute` | `CreatedResult`、`CreatedAtActionResult`、`CreateAtRouteResult` | |
| `Accepted`、`AcceptedAtAction`、`AcceptedAtRoute` | `AcceptedResult`、`AcceptedAtActionResult`、`AcceptedAtRouteResult` | |

#### 第 30 章：ASP.NET Core 简介

## 操作

操作是控制器上的方法，它们返回 `IActionResult`（对于异步操作返回 `Task<IActionResult>`）或一个实现 `IActionResult` 的类，例如 `ActionResult` 或 `ViewResult`。

此示例在基于 MVC 的应用程序中返回一个 `ViewResult`：

```csharp
public async Task<IActionResult> Index()
    => View(await _serviceWrapper.GetCarsAsync());
```

此示例返回一个 HTTP 状态码 200，并附带一个 `Car` 记录的 JSON 列表：

```csharp
[Produces("application/json")]
public ActionResult<IEnumerable<Car>> GetCarsByMake(int? id)
{
    return Ok(MainRepo.GetAll());
}
```

操作及其返回值将在后续章节中详细介绍。

## 防伪令牌

ASP.NET Core 使用防伪中间件来帮助抵御跨站请求伪造攻击。ASP.NET Core 使用同步器令牌模式（STP），该模式会创建一个唯一且不可预测的服务器端令牌。该令牌会随响应一起发送到浏览器。任何返回服务器的请求都必须包含正确的令牌，否则请求将被拒绝。

### 选择加入（MVC 风格 Web 应用）

对于 MVC 风格的 Web 应用程序（MVC），接收令牌并验证它是在操作方法中处理的。要验证令牌，只需在应用程序中的每个 HTTP Post 方法上添加 `ValidateAntiForgeryToken` 特性，如下所示：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create(Car entity)
{
    //执行重要操作
}
```

要选择退出检查，只需不在方法上添加 `ValidateAntiForgeryToken` 特性即可。

> **注意：** 将防伪令牌添加到响应中，将随标记帮助程序和视图一起介绍。

### 选择退出（Razor 页面 Web 应用）

基于 Razor 页面的应用程序会自动参与防伪模式。要选择退出，请将 `IgnoreAntiforgeryToken` 特性添加到 `PageModel` 类：

```csharp
[IgnoreAntiforgeryToken]
public class ErrorModel : PageModel
{
    //为简洁起见，已省略
}
```

## 目录结构约定

要成功构建 ASP.NET Core Web 应用程序和服务，您必须了解几个文件夹约定。Web API/MVC 中的许多目录是相同的（`Controllers`、`Views`、`Areas`），同时也有一些新目录（例如 `Pages`、`wwwroot`）。您会发现目录结构相比 MVC/WebAPI 有所改进。

### Controllers 文件夹

按照约定，`Controllers` 文件夹是 ASP.NET Core MVC 和 API 实现（以及路由引擎）期望放置应用程序控制器的地方。

### Views 文件夹

`Views` 文件夹是存储 MVC 风格应用程序视图的地方。每个控制器在主 `Views` 文件夹下都有一个以其名称命名的子文件夹（去掉 `Controller` 后缀）。默认情况下，操作方法会在其控制器的文件夹中呈现视图。例如，`Views/Home` 文件夹保存了 `HomeController` 控制器类的所有视图。

### Shared 文件夹（位于 Views 下）

`Views` 下的一个特殊文件夹名为 `Shared`。此文件夹对所有控制器及其操作方法都是可访问的。在搜索了以控制器命名的文件夹后，如果找不到视图，则会搜索 `Shared` 文件夹以查找该视图。

### Pages 文件夹

当使用 Razor 页面构建 Web 应用程序时，`Pages` 文件夹是存储应用程序页面的地方。`Pages` 文件夹下的目录结构为每个页面设置了基本路由（稍后会详细介绍路由）。

### Shared 文件夹（位于 Pages 下）

`Pages` 下的一个特殊文件夹名为 `Shared`。此文件夹对基于 Razor 页面的 Web 应用程序中的所有页面都是可访问的。

### Areas 文件夹

区域是一个功能，用于将相关功能组织成一个组，作为路由的单独命名空间以及视图和 Razor 页面的文件夹结构。每个区域都有自己的一组控制器（API 应用程序）、控制器和视图（MVC 风格应用程序）以及页面（基于 Razor 页面的应用程序）。一个应用程序可以有零到多个区域，每个区域都位于父级 `Areas` 文件夹下。

### wwwroot 文件夹

与之前的框架版本相比，ASP.NET Core Web 应用程序的一个改进是创建了一个名为 `wwwroot` 的特殊文件夹。在 ASP.NET MVC 中，JavaScript 文件、图像、CSS 和其他客户端内容与其他所有文件夹混杂在一起。在 ASP.NET Core 中，客户端文件都包含在 `wwwroot` 文件夹下。这种将编译文件与客户端文件分离的做法，在使用 ASP.NET Core 时显著地清理了项目结构。

此约定有一个例外，即与视图和页面相关的 CSS 文件。这些文件与其目标视图/页面存储在一起。它们将在后续章节中介绍。

## 路由

路由是 ASP.NET Core 将 HTTP 请求匹配到适当的代码（可执行的*端点*）以处理这些请求，以及从可执行端点创建 URL 的方式。这是通过在 `Startup` 类（C# 10 之前）或 `Program.cs` 文件（C# 10 及更高版本）中的顶级语句中注册的路由中间件来实现的。

基于 MVC 的 Web 应用程序中的路由由（可选的）区域、控制器、操作方法、HTTP 动词（`POST` 或 `GET`）以及（可选的）附加值（称为*路由值*）组成。ASP.NET Core RESTful 服务中的路由由（可选的）区域、控制器、（可选的）操作方法、HTTP 动词（`POST`、`PUT`、`GET`、`DELETE` 等）以及（可选的）附加路由值组成。在为 ASP.NET RESTful 服务定义路由时，通常不指定操作方法。相反，一旦定位到控制器，要执行的操作方法将基于请求的 HTTP 动词。在 MVC 风格的 Web 应用程序和 RESTful 服务中，路由可以在中间件中配置，也可以通过控制器和操作方法上的路由特性进行配置。



