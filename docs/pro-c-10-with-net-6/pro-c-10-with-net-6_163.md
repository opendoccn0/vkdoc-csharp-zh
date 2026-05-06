# 请求为 POST 方法

该请求是一个 POST 请求。`ValidateAntiForgeryToken` 特性会验证请求中 `__RequestVerificationToken` 的隐藏输入值。关于如何将令牌添加到视图中的内容将在本章后续部分介绍。

`entity` 参数会隐式绑定到传入的请求数据。如果 `ModelState` 有效，则实体将被添加到数据库中，然后用户会被重定向到 `IndexAsync()` 操作方法。这就是 Post-Redirect-Get（PRG）模式。用户提交了一个 POST 方法（`CreateAsync()`），然后被重定向到一个 GET 方法（`DetailsAsync()`）。这可以防止用户在刷新页面时浏览器重新提交 POST 请求。在重定向命令中使用 `nameof()` 方法而非简单字符串，是为了获得编译器检查。但请注意，路由会从操作方法中移除 `Async` 后缀，因此要使用 `nameof()` 方法，必须移除该后缀。`RemoveAsyncSuffix()` 扩展方法正是为此而编写的。

关于重定向的最后一点说明：`DetailsAsync()` 操作需要路由参数 `id`。路由参数通过一个匿名对象传递给 `RedirectToAction()` 方法，该对象的属性名称必须与路由参数名称匹配。

如果 `ModelState` 无效，则 `SelectList` 会被添加到 `ViewData` 中，并且提交的实体将被发送回视图，以便用户修正问题。`ModelState` 也会被隐式发送到视图，以便显示任何错误信息。

## EditAsync 操作方法

编辑过程也使用两个操作方法：一个 HTTP GET 方法用于返回待编辑的实体，以及一个 HTTP POST 方法用于提交更新后的记录值。

### GET 方法

`EditAsync()` HTTP GET 操作方法通过服务包装器根据 `Id` 获取单个汽车记录，并将其发送到视图。

```
[HttpGet("{id?}")]
public virtual async Task<IActionResult> EditAsync(int? id)
{
    if (!id.HasValue)
    {
        ViewData["Error"] = "Bad Request";
        return View();
    }

    var entity = await GetOneEntityAsync(id.Value);
    if (entity == null)
    {
        ViewData["Error"] = "Not Found";
        return View();
    }

    ViewData["LookupValues"] = await GetLookupValuesAsync();
    return View(entity);
}
```

该路由有一个可选的 `id` 参数，该参数通过 `id` 参数传入方法。该方法使用 `GetOneEntityAsync()` 辅助方法来获取记录。如果 `id` 为空或找不到记录，该方法会向 `ViewData` 添加一条错误消息，并返回不带任何数据的视图。否则，它会创建一个查找值的 `SelectList`，将其添加到 `ViewData` 字典中，并渲染视图。

### POST 方法

`EditAsync()` HTTP POST 操作方法类似于 `CreateAsync()` HTTP POST 方法，不同之处在于它调用了数据服务类上的 `UpdateAsync()` 方法：

```
[HttpPost("{id}")]
[ValidateAntiForgeryToken]
public virtual async Task<IActionResult> EditAsync(int id, TEntity entity)
{
    if (id != entity.Id)
    {
        ViewData["Error"] = "Bad Request";
        return View();
    }

    if (ModelState.IsValid)
    {
        await MainDataService.UpdateAsync(entity);
        return RedirectToAction(nameof(DetailsAsync).RemoveAsyncSuffix(), new { id });
    }

    ViewData["LookupValues"] = await GetLookupValuesAsync();
    return View(entity);
}
```

`EditAsync()` HTTP POST 方法接受一个必需的 `id` 路由参数。如果该参数与重构实体的 `Id` 不匹配，则会向客户端发送一条错误消息和一个空视图结果。如果 `ModelState` 有效，则更新实体，然后用户会被重定向到 `DetailsAsync()` 操作方法，并将 `id` 参数作为路由值传入。由于变量名与参数名匹配，因此使用了创建匿名对象的简化方法（`new { id }`）。这也使用了 Post-Redirect-Get 模式。

如果 `ModelState` 无效，则 `SelectList` 会被添加到 `ViewData` 中，并且提交的实体将被发送回视图。`ModelState` 也会被隐式发送到视图，以便显示任何错误信息。

## DeleteAsync 操作方法

删除过程也使用两个操作方法。



