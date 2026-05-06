# 第 33 章 ■ 使用 MVC 的 Web 应用程序

## `IndexAsync` 方法

`IndexAsync()` 方法作为派生控制器的默认方法，因此需要像 `HomeController` 上的 `Index()` 方法一样，定义 `[controller]` 和 `[controller]/[action]` 路由。请注意，一个应用程序只能定义一个基础路由（`[Route("/")]`），因此请确保仅添加以下两个 `Route` 属性以及 `[HttpGet]` 属性：

```
[HttpGet]
[Route("/[controller]")]
[Route("/[controller]/[action]")]
public IActionResult Index()
{
    return View();
}
```

基控制器上的所有操作方法都被标记为 `virtual`，以允许派生控制器重写它们，并标记为 `async`，以支持对数据服务的调用：

```
public virtual async Task<IActionResult> IndexAsync()
{
    return View();
}
```

回想一下，当路由到带有 `Async` 后缀的异步操作方法时，该后缀会被省略。`IndexAsync()` 方法的路由是 `/[controller]/Index`，而不是 `/[controller]/IndexAsync`。

`IndexAsync()` 方法（以及即将介绍的视图）用于显示所有实体的列表。该列表通过数据服务类上的 `GetAllAsync()` 方法检索，然后传递给视图（注意改为使用表达式主体）：

```
public virtual async Task<IActionResult> IndexAsync()
    => View(await MainDataService.GetAllAsync());
```

## `DetailsAsync` 方法

`DetailsAsync()` 方法用于在收到 HTTP GET 请求时显示单条记录。控制器路由扩展了一个可选的 `id` 值。可选路由标记在标记中用问号表示，并代表操作方法上的可为空参数。添加以下操作方法：

```
[HttpGet("{id?}")]
public virtual async Task<IActionResult> DetailsAsync(int? id)
{
}
```

如果参数为 `null`，方法体返回 `BadRequest()`，否则调用基类的 `GetOneEntityAsync()` 方法。如果数据库/API 未返回实体，则方法返回 `NotFound()` 结果。如果找到实体，则将其返回给视图：

```
[HttpGet("{id?}")]
public virtual async Task<IActionResult> DetailsAsync(int? id)
{
    if (!id.HasValue)
    {
        return BadRequest();
    }

    var entity = await GetOneEntityAsync(id.Value);
    if (entity == null)
    {
        return NotFound();
    }

    return View(entity);
}
```

`BadRequest()` 和 `NotFound()` 方法是第[30](https://doi.org/10.1007/978-1-4842-7869-7_30)章讨论的 `ControllerBase` 辅助方法中的两个。它们是向客户端返回 400 和 404 HTTP 状态码的便捷方法。

> **注意：** 仅向浏览器返回 400 和 404 错误码可能不会受到用户的最佳接受。对于生产应用程序，您需要发送更友好的消息。这将在本章后面演示。

## `CreateAsync` 操作方法

创建过程使用两个操作方法：一个作为 HTTP GET 请求的端点，另一个接收 HTTP POST 请求。

### Get 方法

`CreateAsync()` GET 操作方法将相关记录的 `SelectList` 添加到 `ViewData` 字典中，并返回视图。

```
[HttpGet]
public virtual async Task<IActionResult> CreateAsync()
{
    ViewData["LookupValues"] = await GetLookupValuesAsync();
    return View();
}
```

### Post 方法

`CreateAsync()` HTTP POST 操作方法使用隐式模型绑定，从表单值实例化类型为 `TEntity` 的实体。代码如下，随后进行解释：

```
[HttpPost]
[ValidateAntiForgeryToken]
public virtual async Task<IActionResult> CreateAsync(TEntity entity)
{
    if (ModelState.IsValid)
    {
        await MainDataService.AddAsync(entity);
        return RedirectToAction(nameof(DetailsAsync).RemoveAsyncSuffix(), new { id = entity.Id });
    }

    ViewData["LookupValues"] = await GetLookupValuesAsync();
    return View(entity);
}
```

`HttpPost` 属性将此标记为 `Controller/Create` 路由的应用程序端点，当



