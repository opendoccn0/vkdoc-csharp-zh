# 5. 介绍 ASP.NET Core

既然你已经完成了 SpyStore 电子商务网站的数据访问层，现在是时候关注 ASP.NET Core 了。ASP.NET Core 将用于创建 RESTful 服务和面向客户的 Web 应用程序。

## 简要回顾

微软于 2007 年发布了 ASP.NET MVC，并取得了巨大成功。该框架基于模型-视图-控制器模式，为那些对 WebForms 感到沮丧的开发者提供了解决方案，WebForms 本质上是对 HTTP 的一种有漏洞的抽象。WebForms 旨在帮助客户端-服务器开发者转向 Web，并且在这方面相当成功。然而，随着开发者越来越熟悉 Web 开发，许多人希望更多地控制渲染输出、消除视图状态，并遵循经过验证的 Web 应用程序设计模式。基于这些目标，ASP.NET MVC 应运而生。

### 介绍 MVC 模式

模型-视图-控制器（MVC）模式自 20 世纪 70 年代就已存在，最初是作为 Smalltalk 的一种模式而创建的。该模式最近重新兴起，在许多不同的语言中都有实现，包括 Java（Spring 框架）、Ruby（Ruby on Rails）和 .NET（ASP.NET MVC）。

#### 模型

模型是应用程序的数据。数据通常由普通旧 CLR 对象（POCO）表示。视图模型由一个或多个模型组成，并针对数据的使用者进行特定塑造。思考模型和视图模型的一种方式是将它们与数据库表和数据库视图联系起来。

从学术上讲，模型应该非常干净，不包含验证或任何其他业务规则。实际上，模型是否包含验证逻辑或其他业务规则完全取决于所使用的语言和框架，以及特定的应用程序需求。例如，EF Core 包含许多数据注释，这些注释既可作为塑造数据库表的机制，也可作为 ASP.NET Core Web 应用程序中的验证手段。在本书中（以及在我的专业工作中），示例侧重于减少代码重复，将数据注释和验证放在最合理的位置。

#### 视图

视图是应用程序的用户界面。视图接受命令并将这些命令的结果呈现给用户。视图应尽可能轻量，不实际处理任何工作，而是将所有工作交给控制器。

#### 控制器

控制器是应用程序的大脑。控制器通过操作方法接收来自用户（通过视图）或客户端（通过 API 调用）的命令/请求，并适当处理它们。操作的结果随后返回给用户或客户端。控制器应保持轻量，并利用其他组件或服务来处理请求的细节。这促进了关注点分离，并提高了可测试性和可维护性。

### ASP.NET Core 与 MVC 模式

ASP.NET Core 能够创建多种类型的 Web 应用程序和服务。两种选项是“Web 应用程序（模型-视图-控制器）”和“API”。它们分别类似于 ASP.NET MVC 和 ASP.NET WebAPI。Web 应用程序（MVC）和 API 应用程序类型共享模式中的“模型”和“控制器”部分，而 Web 应用程序（MVC）还实现了“视图”以完成 MVC 模式。

## ASP.NET Core 与 .NET Core

正如 Entity Framework Core 是对 Entity Framework 6 的完全重写一样，ASP.NET Core 是对流行的 ASP.NET 框架的重写。重写 ASP.NET 并非易事，但为了消除对 `System.Web` 的依赖，这是必要的。消除这一依赖使得 ASP.NET 应用程序能够在 Windows 以外的操作系统和 Internet 信息服务（IIS）以外的其他 Web 服务器上运行，包括自托管。这为 ASP.NET Core 应用程序使用一个名为 Kestrel 的跨平台、轻量、快速且开源的 Web 服务器打开了大门。Kestrel 在所有平台上提供了统一的开发体验。

### 注意

Kestrel 最初基于 libuv，但从 ASP.NET Core 2.1 开始，它已转而基于托管套接字。

与 EF Core 一样，ASP.NET Core 也在 GitHub 上作为一个完全开源的项目进行开发（[`https://github.com/aspnet`](https://github.com/aspnet)）。它还被设计为一个由 NuGet 包组成的模块化系统。开发者只需安装特定应用程序所需的功能，从而最大限度地减小应用程序体积、降低开销并减少安全风险。其他改进包括简化的启动流程、内置的依赖注入、更简洁的配置系统以及可插拔的中间件。

### 一个框架，多种用途

正如你将在本节后续章节中看到的，ASP.NET Core 有许多变化和改进。除了跨平台能力之外，另一个重大变化是现在有了一个统一的框架，它将 ASP.NET MVC、ASP.NET WebAPI 和 WebPages 整合到了同一个开发框架中。使用完整的 .NET 框架开发 Web 应用程序和服务有几种选择：WebForms、MVC、WebAPI、Windows Communication Foundation (WCF) 和 WebMatrix。它们各有优缺点；有些密切相关，有些则截然不同。所有这些选择意味着开发者必须了解每一种技术，才能为手头的任务选择合适的技术，或者只能选择一种并寄希望于最好的结果。

使用 ASP.NET Core，你可以构建使用 Razor Pages、模型-视图-控制器模式、RESTful 服务以及使用 Angular 和 React 等 JavaScript 框架的 SPA 应用程序。虽然 UI 渲染会因选择 MVC 模式还是 JavaScript 框架而有所不同，但底层开发框架在所有选择中都是相同的。之前未被引入 ASP.NET Core 的两个选择是 WebForms 和 WCF。

### 注意

随着所有独立的框架被整合到同一个框架下，ASP.NET MVC 和 ASP.NET Web API 的旧名称已正式退役。在本书中，为简单起见，我仍将使用模型-视图-控制器模式的 ASP.NET Core Web 应用程序称为 MVC，将 ASP.NET RESTful 服务称为 WebAPI。

在接下来的几章以及本节结束时，我们将构建一个 ASP.NET Core API RESTful 服务以及一个 ASP.NET Core MVC Web 应用程序。本书的下一节将使用该 RESTful 服务作为后端，并使用各种 JavaScript 框架重建 Web 应用程序。这与使用内置的 ASP.NET Core 模板（将 .NET Core 与 JavaScript 框架混合，如使用 Angular 和 React 模板所做的那样）不同。

## ASP.NET Core 中来自 MVC/WebAPI 的功能

许多促使开发者使用 ASP.NET MVC 的设计目标和功能，在使用 MVC 和 API 服务的 ASP.NET Core Web 应用程序中仍然得到支持（并有所改进）。其中一些包括（但不限于）：

*   约定优于配置

*   控制器和操作

*   模型绑定

*   模型验证

*   路由

*   过滤器

*   布局和 Razor 视图

这些内容将在接下来的章节中介绍，但布局和 Razor 视图除外，后者将在第 8 章中介绍。

### 约定优于配置

ASP.NET MVC 和 ASP.NET Web API 通过引入某些约定来减少必要的配置量。当遵循这些约定时，它们会减少手动（或模板化）配置的数量，但也要求开发者了解这些约定才能充分利用它们。两个主要的约定包括命名约定和目录结构。

#### 命名约定

ASP.NET Core 中有多种命名约定，既适用于 MVC 也适用于 API 应用程序。例如，控制器通常以“Controller”后缀命名（例如，`HomeController`），并且派生自 `Controller`（或 `ControllerBase`）。通过路由访问时，“Controller”后缀会被省略。当查找控制器的视图时，控制器名称去掉后缀后的部分就是起始搜索位置。这种去掉后缀的约定在 ASP.NET Core 中反复出现。第 7 章和第 8 章将涵盖许多示例。

另一个命名约定是针对 Razor 视图的。默认情况下，操作方法（在 MVC 应用程序中）将呈现与操作方法同名的视图。编辑器模板和显示模板以它们在视图中呈现的类命名。如果你的应用程序需要，可以更改这些默认值。

#### 目录结构

要成功构建 ASP.NET Core Web 应用程序和服务，你必须了解几个文件夹约定。

##### Controllers 文件夹

按照约定，`Controllers` 文件夹是 ASP.NET Core MVC 和 API 实现（以及路由引擎）期望放置应用程序控制器的地方。

##### Views 文件夹

`Views` 文件夹用于存储应用程序的视图。每个控制器在主 `Views` 文件夹下都有自己的子文件夹，该子文件夹以控制器名称（去掉 `Controller` 后缀）命名。默认情况下，操作方法将在其控制器的文件夹中呈现视图。例如，`Views/Home` 文件夹包含 `HomeController` 控制器类的所有视图。

###### Shared 文件夹

`Views` 下的一个特殊文件夹名为 `Shared`。所有控制器及其操作方法都可以访问此文件夹。在搜索了以控制器命名的文件夹后，如果找不到视图，则会搜索 `Shared` 文件夹以查找该视图。

## wwwroot 文件夹（ASP.NET Core 中的新特性）

与 ASP.NET MVC 相比的一个改进是，为 ASP.NET Core Web 应用程序创建了一个名为 `wwwroot` 的特殊文件夹。在 ASP.NET MVC 中，JavaScript 文件、图像、CSS 和其他客户端内容与其他所有文件夹混杂在一起。在 ASP.NET Core 中，客户端内容全部包含在 `wwwroot` 文件夹下，并且该文件夹被设置为内容根目录。这在使用 ASP.NET Core 时显著地清理了项目结构。

## 控制器和操作

就像 ASP.NET MVC 和 ASP.NET Web API 一样，控制器和操作方法是 ASP.NET Core MVC 或 API 应用程序的主力。

### Controller 基类

如前所述，ASP.NET Core 统一了 ASP.NET MVC5 和 ASP.NET Web API。这一统一还将 MVC5 和 Web API 2.2 中的 `Controller`、`ApiController` 和 `AsyncController` 基类合并为一个新类 `Controller`，该类自身有一个名为 `ControllerBase` 的基类。ASP.NET Core Web 应用程序控制器继承自 `Controller` 类，而 ASP.NET Core 服务控制器则继承自 `ControllerBase` 类（将在下一节介绍）。

`Controller` 类为 Web 应用程序提供了大量辅助方法。表 5-1 列出了最常用的方法。

表 5-1 `Controller` 类提供的部分辅助方法

| 辅助方法 | 功能说明 |
| --- | --- |
| `ViewData` `TempData` `ViewBag` | 通过 `ViewDataDictionary`、`TempDataDictionary` 和动态 `ViewBag` 传输机制向视图提供数据 |
| `View` | 返回一个 `ViewResult`（派生自 `ActionResult`）作为 HTTP 响应。默认返回与操作方法同名的视图，也可指定特定视图。所有选项都允许指定一个强类型 ViewModel 并发送给视图。视图将在第 8 章中介绍。 |
| `PartialView` | 向响应管道返回一个 `PartialViewResult`。分部视图将在第 8 章中介绍。 |
| `ViewComponent` | 向响应管道返回一个 `ViewComponentResult`。视图组件将在第 8 章中介绍。 |
| `Json` | 返回一个 `JsonResult`，其中包含一个序列化为 JSON 的对象作为响应 |
| `OnActionExecuting` | 在操作方法执行之前执行 |
| `OnActionExecutionAsync` | `OnActionExecuting` 的异步版本。 |
| `OnActionExecuted` | 在操作方法执行之后执行 |

### ControllerBase 类

`ControllerBase` 类为 ASP.NET Core Web 应用程序和服务提供了核心功能，此外还提供了用于返回 HTTP 状态码的辅助方法。表 5-2 列出了 `ControllerBase` 中的部分核心功能，表 5-3 涵盖了用于返回 HTTP 状态码的辅助方法。

表 5-3 `ControllerBase` 类提供的部分 HTTP 状态码辅助方法

| 辅助方法 | HTTP 状态码操作结果 | 状态码 |
| --- | --- | --- |
| `NoContent` | `NoContentResult` | `204` |
| `Ok` | `OkResult` | `200` |
| `NotFound` | `NotFoundResult` | `404` |
| `BadRequest` | `BadRequestResult` | `400` |
| `Created` `CreateAtAction` `CreateAtRoute` | `CreatedResult` `CreatedAtActionResult` `CreateAtRouteResult` | `201` |
| `Accepted` `AcceptedAtAction` `AcceptedAtRoute` | `AcceptedResult` `AcceptedAtActionResult` `AcceptedAtRouteResult` | `202` |

表 5-2 `ControllerBase` 类提供的部分辅助方法

| 辅助方法 | 功能说明 |
| --- | --- |
| `HttpContext` | 返回当前执行操作的 `HttpContext` |
| `Request` | 返回当前执行操作的 `HttpRequest` |
| `Response` | 返回当前执行操作的 `HttpResponse` |
| `RouteData` | 返回当前执行操作的 `RouteData`（路由将在本章后面介绍） |
| `ModelState` | 返回模型在模型绑定和验证方面的状态（两者均在本章后面介绍） |
| `Url` | 返回 `IUrlHelper` 的一个实例，提供对为 ASP.NET Core MVC 应用程序和服务构建 URL 的访问 |
| `User` | 返回 `ClaimsPrincipal` User |
| `Content` | 向响应返回一个 `ContentResult`。重载允许添加内容类型和编码定义。 |
| `File` | 向响应返回一个 `FileContentResult` |
| `Redirect` | 一系列方法，通过返回 `RedirectResult` 将用户重定向到另一个 URL |
| `LocalRedirect` | 一系列方法，仅当 URL 是本地 URL 时才将用户重定向到该 URL。比通用的 `Redirect` 方法更安全 |
| `RedirectToAction` `RedirectToPage` `RedirectToRoute` | 一系列方法，重定向到另一个操作方法、Razor 页面或命名路由。路由将在本章后面介绍。 |
| `TryUpdateModel` | 显式模型绑定（将在本章后面介绍） |
| `TryValidateModel` | 显式模型验证（将在本章后面介绍） |

### 操作

操作是控制器上的方法，它们返回一个 `IActionResult`（对于异步操作返回 `Task<IActionResult>`），或者返回一个实现 `IActionResult` 的类，例如 `ActionResult` 或 `ViewResult`。操作将在后续章节中进一步介绍。

## 模型绑定

模型绑定是 ASP.NET Core 获取可用的名称/值对，并尝试使用反射和递归重新构建操作参数类型的过程。在适用的情况下会执行隐式转换，例如使用名称/值对中的 int 值设置字符串属性。如果转换不成功，该属性会在 `ModelState` 中被标记为错误。

操作方法可用的名称/值对按顺序搜索，首先尝试匹配第一个名称。顺序如下：

*   HTTP Post 方法中的表单值（包括 JavaScript ajax 提交）
*   通过 ASP.NET Core 路由提供的路由值
*   查询字符串值

当绑定复杂类型时，该类型必须具有公共默认构造函数和公共可写属性才能进行绑定。当参数被绑定时，绑定引擎会在名称/值对中查找名称匹配（按前面列出的顺序）。如果未找到名称，则该属性将设置为其默认值。例如，以下方法将尝试设置 `ShoppingCartRecord` 类型的所有属性。如果没有错误，`ModelState.IsValid` 将被设置为 `true`：

```csharp
[HttpPost]
public ActionResult Create(ShoppingCartRecord cartRecord)
{
    if (ModelState.IsValid)
    {
        //保存数据；
    }
}
```

### 隐式与显式模型绑定

存在显式和隐式模型绑定。当请求被路由到具有参数的操作方法时，会发生隐式模型绑定。显式模型绑定通过调用 `TryUpdateModelAsync` 来执行，并传入一个正在绑定的类型的实例。如果模型绑定失败，该方法返回 `false`，并以与隐式模型绑定相同的方式设置 `ModelState` 错误。

使用显式模型绑定时，正在绑定的类型不需要是操作方法的参数。例如，你可以这样编写 `Create` 方法并使用隐式模型绑定：

```csharp
[HttpPost]
public async Task Create()
{
    var cartRecord = new ShoppingCartRecord();
    if (await TryUpdateModelAsync(cartRecord))
    {
        //执行一些重要操作
    }
}
```

### Bind 特性

HTTPPost 方法中的 `Bind` 特性允许你设置属性白名单（以防止过度发布攻击），或为属性指定前缀。当字段被`列入白名单`时，它们将是唯一通过模型绑定进行赋值的字段。

在之前的 Create 操作方法示例中，`ShoppingCartRecord` 实例上的所有字段都可用于模型绑定。假设你的业务需求指定在 Create 方法中只允许更新 `ProductId`、`CustomerId` 和 `Quantity` 字段。添加 `Bind` 特性（如下例所示）可将这三个必需的属性列入白名单，并指示模型绑定器忽略其余属性：

```csharp
[HttpPost]
public ActionResult Create(
[Bind(nameof(ShoppingCartRecord.ProductId),nameof(ShoppingCartRecord.CustomerId),nameof(ShoppingCartRecord.Quantity))]ShoppingCartRecord record)
{
    if (ModelState.IsValid)
    {
        //保存数据;
    }
}
```

`Bind` 特性也可用于为属性名称指定前缀。当显示属性列表或使用视图模型时，发送到操作方法的名值对名称可能会添加前缀。如果目标是仅绑定列表中的某一项，或不绑定整个视图模型，可以按如下方式使用 `Bind` 特性的 `Prefix` 属性：

```csharp
[HttpPost]
public ActionResult Create(
[Bind(nameof(ShoppingCartRecord.ProductId),nameof(ShoppingCartRecord.CustomerId),nameof(ShoppingCartRecord.Quantity),Prefix="CartItem")]ShoppingCartRecord record)
{
    if (ModelState.IsValid)
    {
        //保存数据;
    }
}
```

## ModelState 字典

`ModelState` 字典包含通过模型绑定器绑定的每个条目，以及整个模型本身的条目。如果在模型绑定期间发生错误，绑定引擎会将错误添加到该属性的字典条目中，并将 `ModelState.IsValid` 设置为 `false`。如果所有匹配的属性都成功赋值，绑定引擎会将 `ModelState.IsValid` 设置为 `true`。

## 注意

模型验证（也会设置 `ModelState` 字典条目）发生在模型绑定之后。隐式和显式模型绑定都会自动调用模型的验证。验证将在下一节中介绍。

### 向 ModelState 字典添加自定义错误

除了绑定引擎添加的属性和错误之外，还可以向 `ModelState` 字典添加自定义错误。错误可以在属性级别或整个模型级别添加。要为特定属性添加错误，请使用以下代码：

```csharp
ModelState.AddModelError("Name","Name is required");
```

要为整个模型添加错误，请使用 `string.Empty` 作为属性名称，如下所示：

```csharp
ModelState.AddModelError(string.Empty, $"Unable to create record: {ex.Message}");
```

## 在 ASP.NET Core 中控制模型绑定源

绑定源可以通过操作参数上的一组特性来控制。也可以创建自定义模型绑定器，但这超出了本书的范围。表 5-4 列出了可用于控制模型绑定的特性。

表 5-4 控制模型绑定源

| 特性 | 含义 |
| :--- | :--- |
| BindingRequired | 如果无法进行绑定，将添加模型状态错误，而不是仅将属性设置为其默认值。 |
| BindNever | 告知模型绑定器永远不要绑定到此参数 |
| FromHeaderFromQueryFromRouteFromForm | 用于指定要应用的精确绑定源（Header、QueryString、Route 参数或 Form 值） |
| FromServices | 使用依赖注入绑定类型（本章稍后介绍） |
| FromBody | 绑定来自请求正文的数据。格式化程序根据请求的内容（例如 JSON、XML 等）进行选择。最多只能有一个参数使用 `FromBody` 特性修饰。 |
| ModelBinder | 用于覆盖默认模型绑定器（用于自定义模型绑定） |

## 模型验证

模型验证发生在模型绑定（隐式和显式）之后，或通过 `TryValidateModel` 显式进行。模型绑定因转换问题向 `ModelState` 数据字典添加错误，而验证则基于业务规则向 `ModelState` 数据字典添加错误。业务规则的示例包括缺少必填字段、字符串超过允许的最大长度或日期超出允许范围。

验证规则通过验证特性（内置或自定义）设置。表 5-5 列出了一些内置的验证特性。请注意，其中一些特性也兼作塑造 EF Core 实体的数据注释。

表 5-5 部分内置验证特性

| 特性 | 含义 |
| :--- | :--- |
| CreditCard | 对信用卡号执行 Luhn-10 校验 |
| Compare | 验证模型中的两个属性是否匹配 |
| EmailAddress | 验证属性是否具有有效的电子邮件格式 |
| Phone | 验证属性是否具有有效的电话号码格式 |
| Range | 验证属性是否在指定范围内 |
| RegularExpression | 验证属性是否与指定的正则表达式匹配 |
| Required | 验证属性是否有值 |
| StringLength | 验证属性不超过最大长度 |
| Url | 验证属性是否具有有效的 URL 格式 |
| Remote | 通过调用服务器上的操作方法在客户端验证输入 |

自定义验证特性将在第 7 章中介绍。

## 路由

路由是 ASP.NET Core 将 URL 请求与应用程序中的控制器和操作相匹配的方式，取代了旧式 Web Forms 将 URL 匹配到项目文件结构的过程。它还提供了一种基于控制器和操作创建 URL 的机制，而不是在应用程序中对它们进行硬编码。路由存储在一个单一的集合中，也称为路由表。路由按照它们在集合中放置的顺序进行匹配，因此，如果一个更通用的路由位于一个更具体的路由之前，并且一个路由请求（传入或传出）可能同时匹配两者，则将匹配第一个路由（更通用的那个）。因此，在创建路由表的条目时必须小心。

在 ASP.NET Core 中，路由使用路由中间件来匹配传入请求的 URL 并生成响应中发送的 URL。该中间件可以在 `Startup` 类中配置，也可以通过路由特性配置，两者都将在本章后面介绍。

### URL 模式和路由令牌

路由条目由 URL 模式组成，这些模式包含变量占位符（或令牌）和字面量，并放置在一个称为`路由表`的有序集合中。每个条目定义了一个不同的 URL 模式用于匹配。占位符可以是自定义变量，也可以来自预定义列表。表 5-6 列出了保留的路由名称。

表 5-6 保留的路由令牌

| 令牌 | 含义 |
| :--- | :--- |
| Area | 定义路由的 MVC 区域 |
| Controller | 定义控制器（不含 Controller 后缀） |
| Action | 定义 MVC 应用程序中的操作名称 |
| Page | 定义 Razor 页面 |

除了保留的令牌之外，路由还可以包含映射（模型绑定）到操作方法参数的自定义令牌。

#### 路由与 ASP.NET Core 服务

在为 ASP.NET 服务定义路由时，不指定操作方法。相反，一旦定位到控制器，要执行的操作方法将基于请求的 HTTP 动词以及 HTTP 动词到操作方法的分配。稍后将详细介绍这一点。

### 常规路由

常规路由通过 `UseMvc` `IApplicationBuilder` 对象的 `IRouteBuilder` 选项构建路由表。这是在 `Startup` 类的 `Configure` 方法中配置的（本章后面会介绍）。

`MapRoute` 方法将条目添加到路由表中。该调用指定了名称、URL 模式以及 URL 模式中变量的任何默认值。在以下代码示例中，预定义的 `{controller}` 和 `{action}` 占位符分别指代控制器和操作方法。占位符 `{id}` 是自定义的，会被转换为操作方法的一个参数（名为 id）。在路由标记后添加问号表示该标记是可选的：

```csharp
app.UseMvc(routes =>
{
    routes.MapRoute(
        name: "default",
        template: "{controller=Home}/{action=Index}/{id?}");
});
```

当请求一个 URL 时，会将其与路由表进行匹配。如果匹配成功，则执行相应的代码。一个可由该路由处理的 URL 示例是 `Inventory/Delete/5`。这会调用 `InventoryController` 上的 `Delete` 操作方法，并将 5 传递给 `id` 参数。

默认值指定了如何填充那些未包含所有已定义组件的 URL 中的空白。在前面的代码中，如果 URL 中未指定任何内容（例如 `http://localhost:60466`），则路由引擎将调用 `HomeController` 类的 `Index` 操作方法，且不带 `id` 参数。默认值是渐进式的，这意味着它们可以从右向左被省略。但是，路由部分不能跳过。输入像 `http://localhost:60466/Delete/5` 这样的 URL 将无法匹配 `{controller}/{action}/{id}` 模式。

重要的是要记住，这个过程是串行且有序的。它会按照条目添加到路由表中的顺序，将 URL 与路由表中的条目进行匹配。当找到第一个匹配项时，该过程就会停止；即使路由表后面有`更优`的匹配项也无济于事。这是在添加路由表条目时需要牢记的一个重要考量。

请注意，路由不包含服务器（或域）地址。`IIS` 会在定义的路由参数之前自动添加正确的信息。例如，如果你的站点运行在 `http://skimedic.com` 上，那么示例路由的一个正确 URL 可能是 `http://skimedic.com/Inventory/Delete/5`。

### 属性路由

在属性路由中，路由是使用 C# 属性在控制器及其操作方法上定义的。这可以实现更精确的路由，但也可能增加配置量，因为每个控制器和操作方法都需要指定路由信息。

例如，请看以下代码片段。`Index` 操作方法上的四个 `Route` 属性等同于之前定义的路由。当 URL 为 `localhost:36522`、`localhost:36522/Home`、`localhost:36522/Home/Index` 或 `localhost:36522/Home/Index/5` 时，将呈现 Index 视图：

```
public class HomeController : Controller
{
    [Route("")]
    [Route("Home")]
    [Route("Home/Index")]
    [Route("Home/Index/{id?}")]
    public IActionResult Index(int? id)
    {
        return View();
    }
}
```

主要区别在于，额外的控制器也需要定义路由，否则它们将无法被访问。例如，以下代码将无法通过路由 `localhost:36522/Inventory/Delete/5` 被发现：

```
public class InventoryController : Controller
{
    public IActionResult Delete(int id)
    {
        return View();
    }
}
```

当在控制器级别添加路由时，操作方法会继承该基础路由。例如，以下控制器路由`将`把之前的 URL 指向 `InventoryController` 的 `Delete` 操作方法：

```
[Route("[controller]/[action]/{id?}")]
public class InventoryController : Controller
{
    public IActionResult Delete(int id)
    {
        return View();
    }
}
```

### 注意

在属性路由中，内置标记使用方括号（`[ ]`）而不是花括号（`{ }`）来区分。自定义标记仍然使用花括号。

如果某个操作方法需要重新开始路由模式，请在路由前加上正斜杠（`/`）。例如，如果 delete 方法应遵循 URL 模式 `localhost:36522/Delete/Inventory/5`，则按如下方式定义代码：

```
[Route("[controller]/[action]/{id?}")]
public class InventoryController : Controller
{
    [Route("/Delete/Inventory/{id}")]
    public IActionResult Delete(int id)
    {
        return View();
    }
}
```

路由也可以硬编码路由值，而不是使用标记替换。以下代码将产生与之前代码示例相同的结果：

```
[Route("[controller]/[action]/{id?}")]
public class InventoryController : Controller
{
    [Route("/[action]/[controller]/{id}")]
    public IActionResult Delete(int id)
    {
        return View();
    }
}
```

### 命名路由

路由也可以被分配一个名称。这创建了一种简写方法，只需使用名称即可重定向到特定路由。例如，以下路由属性具有名称 `GetOrderDetails`：

```
[HttpGet("{orderId}", Name = "GetOrderDetails")]
```

### 路由与 HTTP 方法

`HTTP` 动词参与路由，尽管对于 `MVC` 应用程序和 `API` 服务而言方式不同。

#### Web 应用程序路由

你可能已经注意到，两种路由定义方法都没有定义 `HTTP` 动词。这是因为路由引擎（在 `MVC` 应用程序中）会结合使用路由`和` `HTTP` 动词来选择正确的操作方法。例如，如果有两个名为 `Edit` 的操作方法，定义如下代码示例所示，路由引擎将匹配这两个方法。区分因素是动词。当请求是 `HTTP Get` 时，执行第一个操作方法；如果请求是 `HTTP Post`，则执行第二个：

```
[Route("[controller]/[action]/{id?}")]
public class InventoryController : Controller
{
    [HttpGet]
    public IActionResult Delete(int id)
    {
        return View();
    }
    
    [HttpPost]
    public IActionResult Delete(int id, Inventory recordToDelete)
    {
        return View();
    }
}
```

路由也可以使用 `HTTP` 动词进行修改。例如，如果从控制器级别的路由定义中移除可选的 `id` 路由标记，则可以将其作为必需的路由参数添加到 `Delete` 方法中，如下代码所示：

```
[Route("[controller]/[action] ")]
public class InventoryController : Controller
{
    [HttpGet("{id}")]
    public IActionResult Delete(int id)
    {
        return View();
    }
    
    [HttpPost("{id}")]
    public IActionResult Delete(int id, Inventory recordToDelete)
    {
        return View();
    }
}
```

路由也可以使用 `HTTP` 动词重新开始，只需在路由前加上正斜杠（`/`）即可。

#### API 服务路由

如前所述，`ASP.NET Core API` 服务的路由不会在路由中指定操作方法。操作方法是根据请求的 `HTTP` 动词和操作方法上的 `HTTP` 动词属性来选择的。例如，如果前面的示例被修改为反映一个 `API` 控制器，如下所示：

```
[Route("api/[controller]")]
public class InventoryController : Controller
{
    [HttpGet("{id}")]
    public IActionResult Delete(int id)
    {
        return View();
    }
    
    [HttpPost("{id}")]
    public IActionResult Delete(int id, Inventory recordToDelete)
    {
        return View();
    }
}
```

虽然两个操作方法都满足相同的路由（`localhost:36522/Inventory/5`），但每个操作方法的 `HTTPVerb` 属性也会被检查。匹配路由和请求的 `HTTP` 动词的操作方法将被执行。如果路由请求匹配但动词不匹配，则服务器将返回 `404`（未找到）。

### 注意

`ASP.NET Web API 2.2` 允许你，如果方法名称以 `Get`、`Put`、`Delete` 或 `Post` 开头，则可以不指定其 `HTTP` 动词。这种约定通常被认为是一个坏主意，并且在 `ASP.NET Core` 中已被移除。如果某个操作方法没有指定 `HTTP` 动词，它将通过 `HTTP Get` 被调用。

### 使用路由进行重定向

# 路由的优势

路由的另一个优势是，你不再需要为网站中的其他页面硬编码 URL。路由条目是双向使用的，不仅用于匹配传入请求，还用于构建网站的 URL。例如，以下代码示例（第一个使用 Html 辅助方法，第二个使用新的 TagHelpers）创建了一个指向 /Home/Contact URL 的链接。方案、主机和端口会根据当前值自动添加：

```
@Html.ActionLink("Contact", "Contact", "Home")
<a asp-controller="Home" asp-action="Contact">Contact</a>
```

此功能使你的应用程序代码能够独立于主机、方案或端口运行。在控制器端，`RedirectToAction` 的工作方式相同：

```
RedirectToAction("Home", "Contact")
```

## 筛选器

ASP.NET Core 中的筛选器可以在请求处理管道的特定阶段之前或之后运行代码。内置了用于授权和缓存的筛选器，也提供了分配自定义筛选器的选项。表 5-7 列出了可以添加到管道中的筛选器类型，并按执行顺序排列。

表 5-7：ASP.NET Core 中可用的筛选器

| 筛选器 | 作用 |
| --- | --- |
| 授权筛选器 | 首先运行，确定用户是否被授权处理当前请求 |
| 资源筛选器 | 在授权筛选器之后立即运行，并可在管道其余部分完成后运行。在模型绑定之前运行 |
| 操作筛选器 | 在操作方法执行之前和/或之后立即运行。可以更改传递给操作的值以及操作返回的结果 |
| 异常筛选器 | 用于对写入响应正文之前发生的未处理异常应用全局策略 |
| 结果筛选器 | 在操作结果成功执行后立即运行代码。对于围绕视图或格式化程序执行的逻辑非常有用 |

以下各节将介绍这些筛选器类型。

### 授权筛选器

授权筛选器有一个前置方法，但没有后置方法。不建议构建自定义授权筛选器，因为在使用 ASP.NET Core Identity 时，内置的 `AuthorizeAttribute` 和 `AllowAnonymousAttribute` 通常已足够覆盖需求。

### 资源筛选器

资源筛选器的前置代码在授权筛选器之后、任何其他筛选器之前执行，后置代码在所有其他筛选器之后执行。这使得资源筛选器能够短路整个响应管道。资源筛选器的一个常见用途是缓存。如果响应已在缓存中，筛选器可以跳过管道的其余部分。

### 操作筛选器

操作筛选器的前置代码在操作方法执行之前立即执行，后置代码在操作方法执行之后立即执行。操作筛选器可以短路操作方法以及被该操作筛选器包装的任何筛选器（执行顺序和包装机制将在稍后介绍）。

### 异常筛选器

异常筛选器在应用程序中实现横切关注点的错误处理。它们没有前置或后置事件，但会处理控制器创建、模型绑定、操作筛选器或操作方法中出现的任何未处理异常。你将在第 6 章中向 `SpyStore.Service` 添加一个异常筛选器。

### 结果筛选器

结果筛选器包装了操作方法的 `IActionResult` 的执行。一个常见场景是使用结果筛选器向 HTTP 响应消息中添加标头信息。

### 将筛选器添加到处理管道

筛选器可以应用于操作方法、控制器或全局应用于应用程序。筛选器的前置代码从外向内执行（全局、控制器、操作方法），而后置代码从内向外执行（操作方法、控制器、全局）。

在应用程序级别添加筛选器，是在 `Startup` 类的 `ConfigureServices` 方法中添加 `Mvc` 时完成的。例如，要添加一个自定义异常筛选器，请使用以下代码：

```
services.AddMvcCore(config =>
config.Filters.Add(new SpyStoreExceptionFilter(_env)));
```

要在控制器或操作方法级别添加筛选器，请将筛选器创建为特性，并将该特性添加到控制器。要创建自定义异常筛选器特性，以下代码演示了起点：

```
public class MyExceptionFilterAttribute : ExceptionFilterAttribute
{
public override void OnException(ExceptionContext context)
{
//执行有意义的操作
}
}
```

## ASP.NET Core 的新特性

决定重写 ASP.NET Core 并只保留一个框架，为团队提供了创新和改进功能集的机会，同时也将性能作为首要关注点。除了支持 ASP.NET MVC 和 ASP.NET Web API 的基本功能外，团队还能够在先前框架的基础上添加大量新功能和改进。除了框架和控制器的统一之外，以下是一些额外的改进和创新：

*   内置依赖注入。

*   支持云端、基于环境的配置系统。

*   可在 .NET Core 或完整 .NET Framework 上运行。

*   轻量级、高性能、模块化的 HTTP 请求管道。

*   框架基于细粒度的 NuGet 包。

以下功能将在第 7 章和第 8 章中介绍：

*   集成现代客户端框架和开发工作流

*   引入 Tag Helpers

*   引入 View Components

### 内置依赖注入

依赖注入（DI）是一种支持对象间松耦合的机制。它不直接创建依赖对象或将特定实现传入类和/或方法，而是将参数定义为接口。这样一来，任何实现了该接口的对象都可以被传入类或方法中，从而极大地提高了应用程序的灵活性。

DI 支持是 ASP.NET Core 重写过程中的主要原则之一。不仅 `Startup` 类（本章后续会介绍）通过依赖注入接受所有配置和中间件服务，你的自定义类也可以（并且应该）被添加到服务容器中，以便注入到应用程序的其他部分。

ASP.NET Core DI 容器通常在 `Startup` 类的 `ConfigureServices` 方法中配置，该方法使用自身被注入的 `IServiceCollection` 实例。当某个项被配置到 DI 容器中时，有四种生命周期选项，如表 5-8 所示。

表 5-8：服务的生命周期选项

| 生命周期选项 | 提供的功能 |
| --- | --- |
| Transient | 每次需要时都会创建 |
| Scoped | 每个请求创建一次。推荐用于 Entity Framework `DbContext` 对象 |
| Singleton | 首次请求时创建一次，然后在对象的生命周期内重复使用。这是推荐的方法，优于将类实现为单例模式。 |
| Instance | 类似于 Singleton，但在调用 `Instance` 时创建，而非首次请求时创建 |

例如，要将 `CategoryRepo` 添加到 DI 容器中，请在 `Startup` 类的 `ConfigureServices` 方法中添加以下代码行：

```
public void ConfigureServices(IServiceCollection services)
{
// 为简洁起见，省略了部分代码
services.AddScoped();
// 为简洁起见，省略了部分代码
}
```

要在类的构造函数中使用接口的实现，请将接口定义添加为构造函数参数，如下代码所示：

```
public class CategoryController:Controller
{
public CategoryController(ICategoryRepo repo, IProductRepo productRepo)
{
Repo = repo;
ProductRepo = productRepo;
}
// 为简洁起见，省略了部分代码
}
```

依赖关系也可以通过使用 `[FromServices]` 属性注入到方法中，如下所示：

```
public class CategoryController:Controller
{
public IActionResult DoSomething([FromServices]ICategoryRepo repo)
{
// 为简洁起见，省略了部分代码
}
// 为简洁起见，省略了部分代码
}
```

接下来的两章将大量使用 DI 框架来处理在数据访问层中创建的存储库和服务。

### 支持云环境的基于环境的配置系统

这实际上包含了两项改进。第一项是 ASP.NET Core 应用程序能够在配置过程中利用机器环境设置。第二项是一个大大简化的配置系统。

#### 确定运行时环境

ASP.NET Core 会查找名为 `ASPNETCORE_ENVIRONMENT` 的环境变量来确定当前运行环境。在开发环境中，此变量可以通过设置文件来设置，而下游环境则使用标准的操作系统环境变量。有三个内置的环境名称：`Development`、`Staging` 和 `Production`，但名称可以设置为团队决定使用的任何值。环境变量的值可以通过 `IHostingEnvironment` 实例获取，该实例由框架创建，并可通过 ASP.NET Core DI 框架获取。表 5-9 列出了 `IHostingEnvironment` 实例的一些常用方法，表 5-10 列出了可用的属性。

### 表 5-10：`IHostingEnvironment` 属性

| 属性 | 提供的功能 |
| --- | --- |
| `ApplicationName` | 获取或设置应用程序的名称。默认为入口程序集的名称 |
| `ContentRootPath` | 获取或设置包含应用程序内容文件的目录的绝对路径 |
| `ContentRootFileProvider` | 获取或设置指向 `ContentRootPath` 的 `IFileProvider` |
| `EnvironmentName` | 获取或设置环境的名称。设置为 `ASPNETCORE_ENVIRONMENT` 环境变量的值 |
| `WebRootFileProvider` | 获取或设置指向 `WebRootPath` 的 `IFileProvider` |
| `WebRootPath` | 获取或设置包含可供 Web 服务的应用程序内容文件的目录的绝对路径 |

### 表 5-9：`IHostingEnvironment` 方法

| 方法 | 提供的功能 |
| --- | --- |
| `IsProduction` | 如果环境变量设置为“Production”（不区分大小写），则返回 `true` |
| `IsStaging` | 如果环境变量设置为“Staging”（不区分大小写），则返回 `true` |
| `IsDevelopment` | 如果环境变量设置为“Development”（不区分大小写），则返回 `true` |
| `IsEnvironment` | 如果环境变量与传递给方法的字符串匹配（不区分大小写），则返回 `true` |

使用环境设置的一些示例如下：

* 确定要加载哪些配置文件
* 设置调试、错误和日志记录选项
* 加载特定于环境的 JavaScript 和 CSS 文件

在接下来的两章中构建 `SpyStore.Service` 和 `SpyStore.MVC` 应用程序时，你将看到这些设置的实际应用。

### 应用程序配置

以前版本的 ASP.NET 使用 `web.config` 文件来配置服务和应用程序，开发者通过 `System.Configuration` 类访问配置设置。当然，站点的*所有*配置设置（不仅仅是特定于应用程序的设置）都被塞进了 `web.config` 文件中，使其成为一个（可能）复杂混乱的文件。

ASP.NET Core 引入了一个大大简化的配置系统。默认情况下，它基于简单的 JSON 文件，这些文件以名称/值对的形式保存配置设置。默认的配置文件是 `appsettings.json` 文件。由 ASP.NET Core MVC 和 API 模板创建的 `appsettings.json` 文件的初始版本仅包含日志记录的配置信息以及一个限制主机的设置，如下所示：

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

该模板还会创建一个 `appsettings.Development.json` 文件。配置系统与运行时环境感知协同工作，根据运行时环境加载额外的配置文件。这是通过指示配置系统在加载 `appsettings.json` 文件之后，再加载一个名为 `appsettings.{environmentname}.json` 的文件来实现的。在 `Development` 环境下运行时，`appsettings.Development.json` 文件会在初始设置文件之后加载。如果环境是 `Staging`，则会加载 `appsettings.Staging.json` 文件。需要注意的是，当加载多个文件时，任何在两个文件中都出现的设置都会被最后加载的文件覆盖——它们不是累加的。

#### 检索设置

配置构建完成后，可以使用传统的 `Get` 系列方法（例如 `GetSection`、`GetValue` 等）来访问设置：

```csharp
Configuration.GetSection("Logging")
```

还有一个获取应用程序连接字符串的快捷方式：

```csharp
Configuration.GetConnectionString("SpyStore")
```

整个类也可以使用 ASP.NET Core 配置系统进行填充。这将在第 7 章中详细讨论。

### 在 .NET Core 或完整 .NET Framework 上运行

ASP.NET Core 既可与完整 .NET Framework 配合使用，也可与 .NET Core 配合使用。如果在完整 .NET Framework（版本 4.6.1 或更高版本，推荐 4.7.1）上运行，则必须部署到 Windows。如果部署到 macOS 或 Linux，则唯一的选择是在 .NET Core 应用程序中使用 ASP.NET Core。

你可能会问，为什么要在完整 .NET Framework 中使用 ASP.NET Core。一个答案很简单——你想利用 ASP.NET Core 中所有的新功能和改进的性能。另一个原因是对尚未移植到 .NET Core 的现有服务或中间层代码（甚至第三方库）的依赖。

在 .NET Core 上运行 ASP.NET Core 应用程序是推荐路径，以便利用跨平台能力、更高的性能、并行版本控制以及 .NET Core 中提供的新 API。同样重要的是要知道，当 ASP.NET Core 3.0 发布时，它将无法部署到完整 .NET Framework 上。仅支持 .NET Core。

> **注意**：与 EF Core 和 EF 6 不同，ASP.NET Core 和旧版 ASP.NET 不能共存于同一应用程序中。迁移到 ASP.NET Core 不是升级，而是移植。

### 部署 ASP.NET Core 应用程序

旧版 ASP.NET 应用程序只能使用 IIS 部署到 Windows 服务器。ASP.NET Core 可以通过多种方式部署到多个操作系统，包括在 Web 服务器之外。高级选项如下：

* 在 Windows 服务器（包括 Azure）上使用 IIS
* 在 Windows 服务器（包括 Azure 应用服务）上，不使用 IIS
* 在 Linux 服务器上使用 Apache
* 在 Linux 服务器上使用 NGINX
* 在 Windows 或 Linux 上的 Docker 容器中

这种灵活性允许组织决定对其最有意义的部署平台，包括流行的基于容器的部署模型（例如使用 Docker），而不是被锁定在 Windows 服务器上。

### 轻量级模块化 HTTP 请求管道

遵循 .NET Core 的核心原则，ASP.NET Core 中的一切都是选择加入的过程。默认情况下，应用程序中不会加载任何内容。这使得应用程序尽可能轻量，从而提高性能并最小化其攻击面。

### 基于细粒度 NuGet 包的框架

ASP.NET Core 被构建为一组 NuGet 包，而不是几个大型分发文件。这使得框架团队能够在创建大型版本之外，根据需要（例如出于安全原因）更新单个包。为了简化 ASP.NET Core 应用程序的创建，有一个元包（`Microsoft.AspNetCore.App`），它几乎包含了所有需要的包，至少对于典型的 ASP.NET Web 应用程序和服务来说是这样。此元包会根据当前的 ASP.NET Core/.NET Core 版本进行更新，并且无法手动配置。

> **注意**：2.x 版本的元包还包括 Entity Framework Core 和 EF Core SQL Server 包。对于 .NET Core 3.0，EF Core 包已被移除，以便开发人员对随 ASP.NET Core 应用程序安装的 EF Core 版本有更多控制权。

### 运行 ASP.NET Core 应用程序

旧版 ASP.NET Web 应用程序是从 IIS（或在开发期间使用 IIS Express）运行的。如前所述，ASP.NET Core 团队已采用开源 Web 服务器 Kestrel 作为主要执行平台。Kestrel 在所有平台上提供了统一的开发体验。

Kestrel 和 .NET Core 命令行界面（CLI）的加入为运行 ASP.NET Core 应用程序时提供了更多选择。现在（在开发期间）可以通过多种方式运行它们：

* 从 Visual Studio 使用 IIS Express
* 从 Visual Studio 使用 Kestrel

*   从命令提示符使用`.NET CLI`和`Kestrel`
*   从`Visual Studio Code`使用终端窗口

`launchsettings.json`文件（位于解决方案资源管理器中的`Properties`节点下）配置了应用程序在`Kestrel`和`IIS Express`下的运行方式。此处列出`launchsettings.json`文件以供参考（你的端口会不同）：

```
{
"iisSettings": {
"windowsAuthentication": false,
"anonymousAuthentication": true,
"iisExpress": {
"applicationUrl": "http://localhost:55882",
"sslPort": 0
}
},
"$schema": "http://json.schemastore.org/launchsettings.json",
"profiles": {
"IIS Express": {
"commandName": "IISExpress",
"launchBrowser": true,
"launchUrl": "swagger",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
},
"SpyStore.Service": {
"commandName": "Project",
"launchBrowser": true,
"launchUrl": "api/values",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
},
"applicationUrl": "http://localhost:5000"
},
}
}
```

`iisSettings`部分定义了使用`IIS Express`作为Web服务器运行应用程序的设置。需要注意的最重要的设置是定义端口的`applicationUrl`和定义运行时环境的`environmentVariables`块。在调试模式下运行时，此设置会覆盖任何机器环境设置。

第二个配置文件（`SpyStore.Service`）定义了使用`Kestrel`作为Web服务器运行应用程序时的设置。该配置文件定义了`applicationUrl`和端口，以及环境。

`Visual Studio`中的运行命令允许选择`IIS Express`或`Kestrel`，如图5-1所示。

![../images/416920_2_En_5_Chapter/416920_2_En_5_Fig1_HTML.jpg](img/416920_2_En_5_Fig1_HTML.jpg)

图 5-1 可用的 `Visual Studio` 调试配置文件

要从命令行运行，请导航到应用程序`.csproj`文件所在的目录。输入以下命令以使用`Kestrel`作为Web服务器启动应用程序：

```
dotnet run
```

要结束进程，请按`Ctrl-C`。

## 创建和配置 `WebHost`

除了新功能和更新功能之外，在构建`SpyStore`服务和`MVC` Web应用程序之前，还有一个变化需要考虑。与`ASP.NET MVC`或`ASP.NET Web API`应用程序不同，`ASP.NET Core`应用程序是创建`WebHost`的简单`.NET Core`控制台应用程序。`WebHost`的创建和后续配置使应用程序能够监听（并响应）HTTP请求。`WebHost`在`Program.cs`文件的`Main`方法中创建。然后，在`Startup.cs`文件中为你的应用程序配置`WebHost`。

### `Program.cs` 文件

打开`SpyStore.Service`应用程序中的`Program.cs`类，并检查其内容，此处列出以供参考：

```
public class Program
{
public static void Main(string[] args)
{
CreateWebHostBuilder(args).Build().Run();
}
public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
WebHost.CreateDefaultBuilder(args)
.UseStartup();
}
```

`CreateDefaultBuilder`方法将最典型的应用程序设置压缩为一次方法调用。该方法由以下代码支持：

```
public static IWebHostBuilder CreateDefaultBuilder(string[] args)
{
IWebHostBuilder hostBuilder = new WebHostBuilder().UseKestrel(
(Action)
((builderContext, options)
=> options.Configure((IConfiguration)
builderContext.Configuration.GetSection("Kestrel"))))
.UseContentRoot(Directory.GetCurrentDirectory())
.ConfigureAppConfiguration((Action) ((hostingContext, config) =>
{
IHostingEnvironment hostingEnvironment =
hostingContext.HostingEnvironment;
config.AddJsonFile("appsettings.json", true, true)
.AddJsonFile(string.Format("appsettings.{0}.json",
(object) hostingEnvironment.EnvironmentName), true, true);
if (hostingEnvironment.IsDevelopment())
{
Assembly assembly = Assembly.Load(
new AssemblyName(hostingEnvironment.ApplicationName));
if (assembly != (Assembly) null)
config.AddUserSecrets(assembly, true);
}
config.AddEnvironmentVariables();
if (args == null)
return;
config.AddCommandLine(args);
}))
.ConfigureLogging((Action)
((hostingContext, logging) =>
{
logging.AddConfiguration((IConfiguration)
hostingContext.Configuration.GetSection("Logging"));
logging.AddConsole();
logging.AddDebug();
}))
.ConfigureServices((Action)
((hostingContext, services) =>
{
services.
PostConfigure(
(Action) (options =>
{
if (options.AllowedHosts != null && options.AllowedHosts.Count != 0)
return;
string str = hostingContext.Configuration["AllowedHosts"];
string[] strArray1;
if (str == null)
strArray1 = (string[]) null;
else
strArray1 = str.Split(new char[1]{ ';' },
StringSplitOptions.RemoveEmptyEntries);
string[] strArray2 = strArray1;
HostFilteringOptions filteringOptions = options;
string[] strArray3;
if (strArray2 == null || strArray2.Length == 0)
strArray3 = new string[1]{ "*" };
else
strArray3 = strArray2;
filteringOptions.AllowedHosts = (IList) strArray3;
}));
Services
.AddSingleton>(
(IOptionsChangeTokenSource)
new ConfigurationChangeTokenSource(
hostingContext.Configuration));
services.AddTransient();
}))
.UseIISIntegration()
.UseDefaultServiceProvider(
(Action)
((context, options) =>
options.ValidateScopes = context.HostingEnvironment.IsDevelopment()));
if (args != null)
hostBuilder.UseConfiguration((IConfiguration)
new ConfigurationBuilder()
.AddCommandLine(args)
.Build());
return hostBuilder;
}
```

上述代码展示了 ASP.NET Core 的模块化特性及其服务的可选加入性质。在创建 `WebHostBuilder` 的新实例后，代码仅启用了应用程序所需的功能。`Kestrel` 网络服务器被启用，内容根目录被设置为项目目录。下一个代码块配置了应用程序，并演示了如何根据当前执行环境使用不同的 JSON 文件。添加了 `IIS` 集成（在 `IIS` 和 `Kestrel` 之间使用反向代理），并应用了配置。

回到 `CreateWebHostBuilder` 方法，`UseStartup` 方法将 Web 主机配置类设置为 `Startup.cs`，然后返回到 `Main` 方法，该方法从 `WebHostBuilder` 实例构建 `WebHost`，并为应用程序进行了完全配置。最后一步是使用 `Run` 命令激活 Web 主机。

### 注意

虽然本书未涉及，但构建 WebHost 的过程可以被拦截以添加额外的服务，例如第三方日志框架 `Serilog`。这种机制使该过程极其灵活，能够满足项目的特定需求。

### Startup.cs 文件

`Startup` 类配置应用程序如何处理 HTTP 请求和响应，配置任何所需的服务，并设置依赖注入容器。类名可以是任何名称，只要与 `WebHostBuilder` 配置中的 `UseStartup<T>` 行匹配即可，但惯例是将类命名为 `Startup.cs`。

打开 `SpyStore.Service` 应用程序中的 `Startup.cs` 文件，以便跟随以下各节进行操作。

#### Startup 的可用服务

启动过程需要访问框架和环境服务及值，这些由框架注入到类中。`Startup` 类有五种可用于配置应用程序的服务，如表 5-11 所示。

表 5-11

Startup 中的可用服务

| 服务 | 提供的功能 |
| --- | --- |
| `IApplicationBuilder` | 定义一个类，提供配置应用程序请求管道的机制 |
| `IHostingEnvironment` | 提供有关应用程序运行所在的 Web 托管环境的信息 |
| `ILoggerFactory` | 用于配置日志记录系统，并从已注册的日志记录提供程序创建记录器实例 |
| `IServiceCollection` | 指定服务描述符集合的契约。属于依赖注入框架的一部分 |
| `IConfiguration` | 应用程序配置的实例，在 Program 类的 Main 方法中创建 |

构造函数接受一个 `IConfiguration` 实例和可选的 `IHostingEnvironment` 实例，尽管典型的实现仅使用 `IConfiguration` 参数。`Configure` 方法必须接受一个 `IApplicationBuilder` 实例，但也可以接受 `IHostingEnvironment` 和/或 `ILoggerFactory` 的实例。`ConfigureServices` 方法接受一个 `IServiceCollection` 实例。

模板化的 `Startup` 类如下所示（为适应页面进行了格式化）：


```
public class Startup
{
public Startup(IConfiguration configuration)
{
Configuration = configuration;
}
public IConfiguration Configuration { get; }
// 此方法由运行时调用。使用此方法将服务添加到容器。
public void ConfigureServices(IServiceCollection services)
{
Services
.AddMvc()
.SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
}
// 此方法由运行时调用。使用此方法配置 HTTP 请求管道。
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
}
app.UseMvc();
}
}
```

每个组件将在接下来的章节中讨论。

#### 构造函数

构造函数接受一个由 `Program.cs` 文件中的 `WebHost.CreateDefaultBuilder` 方法创建的 `IConfiguration` 接口实例，并将其分配给 `Configuration` 属性，以便在类中的其他地方使用。构造函数也可以接受 `IHostingEnvironment` 和/或 `ILoggerFactory` 的实例，尽管默认模板中并未添加这些。

#### Configure 方法

`Configure` 方法用于设置应用程序以响应 HTTP 请求。默认模板对 MVC Web 应用程序和 API 服务的配置方式不同。

##### API 服务

`Configure` 方法检查环境，如果设置为开发环境，则将 `DeveloperExceptionPage` 中间件添加到处理管道中。最后，将 MVC 中间件添加到处理管道中。模板化方法如下所示：

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
}
app.UseMvc();
}
```

##### Web 应用程序

与 API 应用程序相比，Web 应用程序的 `Configure` 方法稍微复杂一些，这也在意料之中。该方法还会检查环境，如果设置为“development”，则会添加 `DeveloperExceptionPage` 中间件。如果环境不是开发环境，则会将通用的 `ExceptionHandler` 中间件添加到管道中。

接下来，添加对静态文件的支持。这是 ASP.NET Core 选择性加入特性的一个示例。只有你需要的服务才会被显式添加。如果没有添加 `StaticFiles` 中间件，ASP.NET Core 将不会向响应中呈现它们。接着，添加 `CookiePolicy` 中间件（这是 ASP.NET Core 2.1 中新增的通用数据保护条例（GDPR）支持的一部分）。

#### 注意

通用数据保护条例（GDPR）超出了本书的讨论范围。更多信息可以在 ASP.NET Core 文档中找到，地址如下：[`https://docs.microsoft.com/en-us/aspnet/core/security/gdpr?view=aspnetcore-2.1`](https://docs.microsoft.com/en-us/aspnet/core/security/gdpr?view=aspnetcore-2.1)。

最后，将 MVC 中间件插入管道，并将默认路由添加到路由表中。该方法如下所示：

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
}
else
{
app.UseExceptionHandler("/Home/Error");
}
app.UseStaticFiles();
app.UseCookiePolicy();
app.UseMvc(routes =>
{
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
```

#### ConfigureServices 方法

`ConfigureServices` 方法用于配置应用程序所需的任何服务，并将它们插入依赖注入容器。API 服务和 Web 应用程序都会添加 MVC 服务，其中包括授权、RazorViews 和 RazorPages 等。两者还会设置兼容性版本，这是 ASP.NET Core 2.1 中新增的一项功能。这允许应用程序选择加入或退出 ASP.NET Core 框架后续版本中引入的潜在破坏性更改。对于 API 服务，完整的 `ConfigureServices` 方法如下所示：

```
public void ConfigureServices(IServiceCollection services)
{
Services
.AddMvc()
.SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
}
```

##### Web 应用程序

Web 应用程序的 `ConfigureServices` 方法会添加用于处理 Cookie 的服务，作为 GDPR 支持的另一部分。该方法的 MVC 版本如下所示：

```
public void ConfigureServices(IServiceCollection services)
{
services.Configure(options =>
{
// 此 lambda 表达式确定给定请求是否需要用户同意非必要 Cookie。
options.CheckConsentNeeded = context => true;
options.MinimumSameSitePolicy = SameSiteMode.None;
});
Services
.AddMvc()
.SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
}
```

### 总结

本章介绍了 ASP.NET Core，首先从模型-视图-控制器模式开始。然后，介绍了 ASP.NET Core 的构建块，从 .NET Core 的基础开始，介绍了从 ASP.NET MVC 和 ASP.NET Web API 继承的一些特性，然后介绍了 ASP.NET Core 中的许多新特性。

最后几节涵盖了运行 ASP.NET Core 应用程序和 Web 主机的基本配置。

下一章将扩展基础知识，并为 SpyStore 应用程序构建 ASP.NET Core API 服务。
