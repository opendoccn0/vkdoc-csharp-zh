# 第 33 章 ■ 使用 MVC 构建 Web 应用程序

## Delete Get 方法

`DeleteAsync()` HTTP get 操作方法的功能与`EditAsync()` get 操作方法相同：

```csharp
[HttpGet("{id?}")]
public virtual async Task<IActionResult> DeleteAsync(int? id)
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
    return View(entity);
}
```

## Delete Post 方法

`Delete()` HTTP post 操作方法仅使用`Id`和`TimeStamp`创建一个新实体，然后将该实例发送到数据服务：

```csharp
[HttpPost("{id}")]
[ValidateAntiForgeryToken]
public virtual async Task<IActionResult> DeleteAsync(int id, TEntity entity)
{
    if (id != entity.Id)
    {
        ViewData["Error"] = "Bad Request";
        return View();
    }
    try
    {
        await MainDataService.DeleteAsync(entity);
        return RedirectToAction(nameof(IndexAsync).RemoveAsyncSuffix());
    }
    catch (Exception ex)
    {
        ModelState.Clear();
        ModelState.AddModelError(string.Empty, ex.Message);
        MainDataService.ResetChangeTracker();
        entity = await GetOneEntityAsync(id);
        return View(entity);
    }
}
```

`Delete()` HTTP Post 方法经过精简，仅发送 EF Core 删除记录所需的值。如果删除成功，这不会成为问题，因为用户会被重定向到索引页面。然而，如果由于某种原因（例如级联问题）删除失败，其余属性（以及任何必要的导航属性）都将为 null。这会导致两个问题。首先，`ModelState`很可能无效。其次，用户将无法确认他们正在删除正确的记录，因为视图中不会显示任何内容。

为了解决这个问题，`ModelState`中的所有错误被清除，然后使用异常错误消息作为内容添加一个模型级错误。下一行调用数据服务以重置`ChangeTracker`。这仅在直接使用`AutoLot.Dal`代码时是必要的。`DbSet<TEntity>.Find()`方法（执行`GetOneEntityAsync()`方法时调用的后端方法）会首先检查是否已跟踪具有相同主键的实体。如果已跟踪，则返回该实例。此工作流中的问题在于，当前正在跟踪的实例仅填充了`Id`和`TimeStamp`属性。调用`ResetChangeTracker()`会强制派生的`DbContext`停止跟踪所有实体（在此情况下仅指要删除的实体）。清除`ChangeTracker`后，`Find()`方法将返回数据库以获取完整的实体。

当使用`AutoLot.Api`作为后端时，这不会成为问题，因为 API 在调用之间不保持状态。

## 使用 BindProperty

MVC 控制器还支持使用`BindProperty`，而不是在每个 HTTP post 方法中接收实体参数。这是控制器上的一个公共属性，使用`BindProperty`属性进行标记，如下所示：

```csharp
[BindProperty]
public TEntity Entity { get; set; }
```

有了这个设置，post 方法签名将删除实体参数，并使用控制器级别的属性。模型绑定仍然是隐式的，并且`ModelState`的工作方式相同。如果你想尝试这个，请在控制器中添加`Entity`属性，并将 post 签名更新为以下内容（仅显示第一行）：

```csharp
namespace AutoLot.Mvc.Controllers.Base;

[Route("[controller]/[action]")]
public abstract class BaseCrudWithBindingPropertyController<TEntity, TController> :
    Controller
    where TEntity : BaseEntity, new()
    where TController : class
{
    [BindProperty]
    public TEntity Entity { get; set; }

    [HttpPost]
    [ValidateAntiForgeryToken]
    [ActionName("Create")]
    public virtual async Task<IActionResult> CreatePostAsync()

    [HttpPost("{id}")]
    [ValidateAntiForgeryToken]
    [ActionName("Edit")]
    public virtual async Task<IActionResult> EditPostAsync(int id)

    [HttpPost("{id}")]
    [ValidateAntiForgeryToken]
    [ActionName("Delete")]
}
```

##### 排版后的内容

`public virtual async Task<IActionResult> DeletePostAsync(int id)`

`}`

除了移除实体参数之外，请注意操作方法名称的更改。这是因为当`CreateAsync()`的 POST 方法失去参数时，它与`CreateAsync()`的 GET 方法具有完全相同的名称和签名。虽然路由引擎对此没有问题（因为一个是 POST，一个是 GET），但 C#不允许。解决方案是更改方法名称，然后添加`ActionName`属性。`ActionName`属性优先于方法名称，因此路由引擎将`CreatePostAsync()`方法映射回`Create`端点。`EditAsync()`和`DeleteAsync()`的 POST 方法在技术上与其 GET 版本（接受`int?`而不是`int`）具有不同的签名，但我更改了所有名称以保持一致性。

对控制器进行的最后一项更新是将每个方法中的`entity`重命名为`Entity`，因为属性是大写的，而参数是小写的。

您可以在本章的示例代码中找到此控制器。

## CarsController

`CarsController`继承自`BaseCrudController`，获得了基础路由和标准的 CRUD 操作。它还强类型化为`Car`实体和`ICarDataService`。右键单击`Controllers`目录，选择添加 ➤ 控制器，然后选择 MVC 控制器 - 空，并将控制器命名为`CarsController`。将其设为`public`并继承自`BaseCrudController`，实现抽象方法，并添加必要的构造函数（确保在重写中添加`async`）：

```csharp
namespace AutoLot.Mvc.Controllers;

public class CarsController : BaseCrudController<Car,CarsController>
{
    public CarsController(IAppLogging<CarsController> appLogging, ICarDataService mainDataService)
        : base(appLogging, mainDataService)
    {
    }

    protected override async Task<SelectList> GetLookupValuesAsync()
    {
        throw new NotImplementedException();
    }
}
```

`Car`实体包含相关的`Make`信息，在编辑或添加`Car`记录时，视图将包含下拉控件，允许用户按名称选择`Make`。为了构建`Make`的`SelectList`，控制器需要一个`IMakeDataService`的实例。更新构造函数以接收此实例并将其分配给类级别字段：

```csharp
private readonly IMakeDataService _lookupDataService;

public CarsController(IAppLogging<CarsController> appLogging, ICarDataService mainDataService,
    IMakeDataService lookupDataService) : base(appLogging, mainDataService)
{
    _lookupDataService = lookupDataService;
}
```

有了数据服务后，更新`GetLookupValuesAsync()`方法以构建`Make`记录的`SelectList`：

```csharp
protected override async Task<SelectList> GetLookupValuesAsync()
    => new SelectList(await _lookupDataService.GetAllAsync(), nameof(Make.Id), nameof(Make.Name));
```

还需要一个操作方法，用于获取所有具有特定`Make`的汽车列表。路由通过`[HttpGet]`属性扩展以接受`makeId`和`makeName`。`makeId`用于选择记录，`makeName`被添加到`ViewBag`中以便在视图中显示：

```csharp
[HttpGet("{makeId}/{makeName}")]
public async Task<IActionResult> ByMakeAsync(int makeId, string makeName)
{
    ViewBag.MakeName = makeName;
    return View(await ((ICarDataService)MainDataService).GetAllByMakeIdAsync(makeId));
}
```

以下是第[30](https://doi.org/10.1007/978-1-4842-7869-7_30)章中关于显式模型绑定的代码，供您参考（也包含在本章的 GitHub 示例代码中）：

```csharp
[HttpPost]
[ActionName("Create")]
[ValidateAntiForgeryToken]
public override async Task<IActionResult> CreateAsync()
{
    var newCar = new Car();
    //var newCar = new Car
    //{
    //    Color = "Purple",
    //    MakeId = 1,
    //    PetName = "Prince"
    //};
    //if (await TryUpdateModelAsync(newCar, "",
    //    c => c.Color, c => c.PetName, c => c.MakeId))
    if (await TryUpdateModelAsync(newCar, "", c => c.PetName, c => c.MakeId))
    {
        await MainDataService.AddAsync(newCar);
        return RedirectToAction(nameof(IndexAsync).RemoveAsyncSuffix(), new { id = newCar.Id });
    }

    var isValid = ModelState.IsValid; //false
    newCar.Color = "Purple";
    TryValidateModel(newCar);
    isValid = ModelState.IsValid; //still false
    ModelState.Clear();
    TryValidateModel(newCar);
    isValid = ModelState.IsValid; //true
    ViewData["MakeId"] = await GetLookupValuesAsync();
    return View(newCar);
}
```

至此，应用程序主体部分的控制器已完成。接下来我们将探讨区域（Areas）。

## 区域

区域是 ASP.NET Core Web 应用程序（基于 MVC 或 Razor Pages）中用于组织相关功能的分区部分。它们拥有独立的路由命名空间，以及独特的视图和 Razor Pages 目录结构。当向项目添加区域时，生成的脚手架文件会创建在 `Areas\[AreaName]` 目录下。`[AreaName]` 目录下会创建四个初始目录：

- `Controllers`
- `Models`
- `Data`
- `Views`（MVC 应用）或 `Pages`（Razor Pages 应用）

区域的控制器必须带有 `[Area("[AreaName]")]` 特性（例如 `[Area("Admin")]`）以标识其为区域控制器。虽然区域控制器*通常*位于 `Areas\[AreaName]\Controllers` 目录下，但只要正确添加了特性，理论上可以放在任何位置。唯一的限制是针对视图和 Razor Pages。默认情况下，视图必须位于以下目录之一（Razor Pages 和区域的详细内容将在下一章介绍）：

- `/Areas/<区域名称>/Views/<控制器名称>/<操作名称>.cshtml`
- `/Areas/<区域名称>/Views/Shared/<操作名称>.cshtml`
- `/Views/Shared/<操作名称>.cshtml`

请注意，该目录结构与主 `Views` 目录相同。控制器的视图应放入以控制器命名的文件夹（去掉 `Controller` 后缀）中，或放入区域目录树中的 `Shared` 目录。如果在这两个位置都未找到视图，则会搜索主 `Views` 目录下的 `Shared` 文件夹。主 `Views\ControllerName` 目录永远不会被搜索来查找区域控制器的视图，即使主应用程序中存在同名的控制器。

对于 `AutoLot.Mvc` 应用程序，我们将添加一个区域来管理 `Make` 记录。要添加区域，请右键单击 `AutoLot.Mvc` 项目，选择 **添加** ➤ **新建支架项**，然后选择 **MVC 区域** 并将其命名为 `Admin`。删除 `Models` 和 `Data` 目录，因为它们不需要。

### 区域路由

当区域被搭建时，项目中会添加一个 `ScaffoldingReadMe.txt` 文件，其中包含为区域添加控制器路由的说明。如果你使用传统路由，建议的路由与你需要添加的内容相近（截至撰写本文时，它尚未更新为 ASP.NET Core 6 语法）。添加区域路由的更好方法是使用 `MapAreaControllerRoute()` 方法，如下所示（确保将区域路由放在任何非区域路由之前）：

```csharp
app.MapAreaControllerRoute(
    name: "AdminArea",
    areaName:"Admin",
    pattern: "Admin/{controller=Home}/{action=Index}/{id?}"
);
```

由于 `AutoLot.Mvc` 使用特性路由，因此不需要 `MapAreaControllerRoute()` 方法。

### `MakesController` 区域控制器

如前所述，区域的控制器必须应用 `[Area]` 特性。为了演示，在 `Areas\Admin\Controllers` 目录中添加一个名为 `MakesController` 的新控制器。初始代码与 `CarsController` 的初始设置完全相同，只是它使用了 `Make` 版本的数据服务，并应用了 `Area` 特性：

# ASP.NET Core MVC 高级主题

## 路由和视图

```csharp
namespace AutoLot.Mvc.Areas.Admin.Controllers;

[Area("Admin")]
[Route("Admin/[controller]/[action]")]
public class MakesController : BaseCrudController<Make, MakesController>
{
    public MakesController(IAppLogging<MakesController> logging,
        IMakeDataService mainDataService) : base(logging, mainDataService)
    {
    }
}
```

`GetLookupValuesAsync()`不是必需的，因此将其设置为返回`Task.FromResult<SelectList>(null)`，这是从异步方法返回`null`的首选方式：

```csharp
protected override async Task<SelectList> GetLookupValuesAsync()
{
    return await Task.FromResult<SelectList>(null);
}
```

作为最后的更改，重写`IndexAsync()`操作方法，以便可以应用默认路由属性，同时仍然使用基类的代码：

```csharp
[Route("/Admin")]
[Route("/Admin/[controller]")]
[Route("/Admin/[controller]/[action]")]
public override async Task<IActionResult> IndexAsync()
{
    return await base.IndexAsync();
}
```

要测试路由是否正常工作，为`Index()`操作方法添加一个简单的视图。首先在`Areas\Admin\Views`文件夹下创建一个名为`Makes`的新目录，然后在该文件夹中添加一个名为`Index.cshtml`的新空 Razor 视图。接下来，运行应用程序并导航到`https://localhost:5001/Admin`，应该会出现一个空白页面。你会发现它适用于`/Admin`、`/Admin/Makes`和`/Admin/Makes/Index`。

为了演示 Area 控制器可以存在于`Areas`目录结构之外，将`MakesController`移动到主`Controllers`文件夹并再次测试路由。你会发现它们仍然有效。但是，如果将`Index.cshtml`文件移动到除`Areas\Admin\Views\Makes`、`Areas\Admin\Views\Shared`或`Views\Shared`之外的任何位置，由于缺少视图，将会抛出`InvalidOperationException`。在继续本章之前，请确保将控制器和视图放回正确的位置。

## `_ViewImports`和`_ViewStart`

`_ViewImports.cshtml`和`_ViewStart.cshtml`文件适用于同一目录级别及以下的所有视图。这些文件的默认位置在主`\Views`目录中。对于 Areas，你可以将现有文件（或创建新文件）复制到`Areas\[ControllerName]\Views`文件夹中，或者将现有文件上移到项目根目录，以便它们也覆盖所有 Area 视图。对于本项目，将`_ViewImports.cshtml`和`_ViewStart.cshtml`文件移动到项目根目录，以便它们应用于整个项目。

## Tag Helpers

Tag helpers 是 ASP.NET Core 中引入的一项新功能。*tag helper*是一种标记（自定义标签或标准标签上的属性），它代表服务器端代码。然后，服务器端代码有助于塑造生成的 HTML。它们极大地改善了 MVC 视图的开发体验和可读性。如果你使用 Visual Studio 进行开发，内置 tag helpers 还有 IntelliSense 的额外好处。Tag helpers 在很大程度上取代了单个标签的 Html helpers。

> **注意** 如果你不熟悉 html helpers，它们是发出 HTML 的 Razor 函数。未被 tag helpers 复制的 html helpers 将在本章后面介绍。

例如，以下 HTML helper 为客户端的`FullName`属性创建一个标签：

```csharp
@Html.Label("FullName","Full Name:",new {@class="customer"})
```

这将生成以下 HTML：

```html
<label class="customer" for="FullName">Full Name:</label>
```

对于一直使用 ASP.NET MVC 和 Razor 的 C#开发人员来说，HTML helper 语法可能很容易理解。但它并不直观，尤其是对于从事 HTML/CSS/JavaScript 而非 C#工作的人来说。

Tag helper 版本如下所示：

```html
<label class="customer" asp-for="FullName">Full Name:</label>
```

它们产生相同的输出，但 tag helpers 通过集成到 HTML 标签中，让你“保持在标记中”。

有许多内置的 tag helpers，它们被设计用来替代各自的 HTML helpers。然而，并非所有 HTML helpers 都有对应的 tag helper。表 33-2 列出了更常用的 tag helpers、它们对应的 HTML helper 以及可用的属性。它们将在本章的其余部分详细讨论。

**表 33-2.** MVC Web 应用程序中常用的内置 Tag Helpers

| Tag Helper | HTML Helper |
|------------|-------------|