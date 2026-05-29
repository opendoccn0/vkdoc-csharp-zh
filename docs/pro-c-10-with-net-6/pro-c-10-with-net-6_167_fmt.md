# 第 34 章 ■ 使用 Razor Pages 的 Web 应用程序

`DeleteOneAsync()` 方法的工作方式与 AutoLot MVC 版本中的 `Delete()` HTTP Post 方法相同。该视图经过精简，仅发送 EF Core 删除记录所需的值，即 `Id` 和 `TimeStamp`。如果删除因某种原因失败，则会清除 `ModelState`，重置 `ChangeTracker`，重新检索实体，并将 `Error` 属性设置为异常消息：

```csharp
public async Task<IActionResult> DeleteOneAsync(int? id)
{
    if (!id.HasValue || id.Value != Entity.Id)
    {
        Error = "Bad Request";
        return Page();
    }

    try
    {
        await DataService.DeleteAsync(Entity);
        return RedirectToPage("./Index");
    }
    catch (Exception ex)
    {
        ModelState.Clear();
        DataService.ResetChangeTracker();
        Entity = await DataService.FindAsync(id.Value);
        Error = ex.Message;
        AppLoggingInstance.LogAppError(ex, "An error occurred");
        return Page();
    }
}
```

最后，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Web.Pages.Base;
```

## Index Razor 页面

Index 页面将显示 `Car` 记录的列表，并提供指向其他 CRUD 页面的链接。该列表可以是库存中所有的 `Car` 记录，也可以仅包含具有特定 `Make` 值的记录。回想一下，在 Razor Pages 路由中，Index Razor 页面是目录的默认页面，可通过 `/Cars` 和 `/Cars/Index` URL 访问，因此无需额外路由（与 MVC 版本不同）。

首先，在 `Pages\Cars` 目录中添加一个名为 `Index.cshtml` 的空 Razor 页面。Index 页面不需要 `BasePageModel` 类的任何功能，因此让它继承自 `PageModel`。添加一个构造函数，该函数接收 `IAppLogging<IndexModel>` 和 `ICarDataService` 的实例，并将它们分配给类级别的字段：

```csharp
namespace AutoLot.Web.Pages.Cars;

public class IndexModel : PageModel
{
    private readonly IAppLogging<IndexModel> _appLogging;
    private readonly ICarDataService _carService;

    public IndexModel(IAppLogging<IndexModel> appLogging, ICarDataService carService)
    {
        _appLogging = appLogging;
        _carService = carService;
    }
}
```

在类上添加三个公共属性。其中两个属性用于保存按 `Make` 列出汽车时使用的 `MakeName` 和 `MakeId` 属性，第三个属性用于保存实际的 `Car` 记录列表。请注意，它不是 `BindProperty`，因为 Index 页面不会有任何 HTTP post 请求。

```csharp
public string MakeName { get; set; }
public int? MakeId { get; set; }
public IEnumerable<Car> CarRecords { get; set; }
```

HTTP get 方法接收 `makeId` 和 `makeName` 的可选参数，然后将公共属性设置为这些参数值（即使它们为 null）。这些参数是路由的一部分，路由将随视图一起更新。然后，它调用数据服务的 `GetAllByMakeIdAsync()` 方法，如果 `makeId` 为 null，则返回所有记录，否则仅返回该 `Make` 的 `Car` 记录：

```csharp
public async Task OnGetAsync(int? makeId, string makeName)
{
    MakeId = makeId;
    MakeName = makeName;
    CarRecords = await _carService.GetAllByMakeIdAsync(makeId);
}
```

## Car 列表分部视图

Index 页面有两个可用视图。一个显示所有汽车的库存，另一个按制造商显示汽车列表。由于 UI 相同，列表将使用分部视图进行渲染。此分部视图与 MVC 应用程序中的相同，展示了分部视图的跨框架支持。

在 `Pages\Cars` 目录下创建一个名为 `Partials` 的新目录。在此目录中，添加一个新的视图名为 `_CarListPartial.cshtml` 的视图，并清除现有代码。将 `IEnumerable<Car>` 设置为类型，并添加一个 Razor 块以确定是否应显示 `Makes`。当此分部视图用于整个库存列表时，应显示 `Makes`。当它仅显示单个 `Make` 时，`Make` 字段应隐藏，因为它将位于页面标题中。

```razor
@model IEnumerable<Car>

@{
    var showMake = true;
    if (bool.TryParse(ViewBag.ByMake?.ToString(), out bool byMake))
    {
        showMake = !byMake;
    }
}
```

接下来的标记使用 `ItemCreateTagHelper` 创建一个指向 HTTP Get 方法 `Create` 的链接（回想一下，在 Razor 视图中，标记帮助器使用小写 kebab-case）。在表头中，使用 Razor HTML 帮助器获取每个属性的 `DisplayName`。此部分使用一个 Razor 块，根据之前设置的视图级变量来显示 `Make` 信息。

```html
<p>
    <item-create></item-create>
</p>

<table class="table">
    <thead>
        <tr>
            @if (showMake)
            {
                <th>@Html.DisplayNameFor(model => model.MakeId)</th>
            }
            <th>@Html.DisplayNameFor(model => model.Color)</th>
            <th>@Html.DisplayNameFor(model => model.PetName)</th>
            <th>@Html.DisplayNameFor(model => model.Price)</th>
            <th>@Html.DisplayNameFor(model => model.DateBuilt)</th>
            <th>@Html.DisplayNameFor(model => model.IsDrivable)</th>
            <th></th>
        </tr>
    </thead>
```

最后一部分循环遍历记录，并使用 `DisplayFor` Razor HTML 帮助器显示表格记录。此块还使用了 `item-edit`、`item-details` 和 `item-delete` 自定义标记帮助器。

```markdown
## Index Razor Page 视图

有了`_CarListPartial`分部视图后，`Index` Razor Page 视图非常简洁，这展示了使用分部视图减少重复标记的好处。第一步是通过向`@page`指令添加两个可选路由令牌来更新路由信息：

```razor
@page "{makeId?}/{makeName?}"
@model AutoLot.Web.Pages.Cars.IndexModel
```

下一步是确定`PageModel`的可空属性`MakeId`是否有值。回想一下，`MakeId`和`MakeName`是根据路由参数在`OnGetAsync()`方法中更新的。如果有值，则在标题中显示`MakeName`，并创建一个包含`ByMake`属性的新`ViewDataDictionary`。然后将其与`CarRecords`模型属性一起传递给分部视图，这两者都被`_CarListPartial`分部视图使用。如果`MakeId`没有值，则仅使用`CarRecords`属性调用`_CarListPartial`分部视图，而不传递`ViewDataDictionary`：

```razor
@{
    if (Model.MakeId.HasValue)
    {
        <h1>Vehicle Inventory for @Model.MakeName</h1>
        var mode = new ViewDataDictionary(ViewData) { { "ByMake", true } };
        <partial name="Partials/_CarListPartial" model="@Model.CarRecords" view-data="@mode" />
    }
    else
    {
        <h1>Vehicle Inventory</h1>
        <partial name="Partials/_CarListPartial" model="@Model.CarRecords" />
    }
}
```

要查看此视图的实际效果，请运行应用程序并导航至`https://localhost:5001/Cars/Index`（或`https://localhost:5001/Cars`）以查看完整的车辆列表。要查看 BMW 的列表，请导航至`https://localhost:5001/Cars/Index/5/BMW`（或`https://localhost:5001/Cars/5/BMW`）。

## Details Razor Page

`Details`页面用于在收到 HTTP GET 请求时显示单条记录。路由扩展了一个可选的`id`值。将代码更新为以下内容，该代码利用了`BasePageModel`类：

```csharp
namespace AutoLot.Web.Pages.Cars;
```

```csharp
public class DetailsModel : BasePageModel<Car,DetailsModel>
{
    public DetailsModel(
        IAppLogging<DetailsModel> appLogging,
        ICarDataService carService) : base(appLogging, carService, "Details") { }

    public async Task OnGetAsync(int? id)
    {
        await GetOneAsync(id);
    }
}
```

构造函数接收 `IAppLogging<T>` 和 `ICarDataService` 的实例，并将它们与页面标题一起传递给基类。`OnGetAsync()` 页面处理程序方法接收可选路由参数，然后调用基类的 `GetOneAsync()` 方法。由于该方法不返回 `IActionResult`，因此方法执行完毕后会渲染视图。

## Details Razor 页面视图

第一步是更新路由，使其包含可选的 `id` 路由令牌，并添加一个标题：

```razor
@page "{id?}"
@model AutoLot.Web.Pages.Cars.DetailsModel
<h1>@Model.Entity.PetName 的详细信息</h1>
```

如果 `Errors` 属性中有值，则需要在横幅中显示该消息。如果没有错误值，则使用 `Car` 显示模板来显示记录信息。最后使用自定义导航标签帮助程序关闭视图：

```razor
@if (!string.IsNullOrEmpty(Model.Error))
{
    <div class="alert alert-danger" role="alert">@Model.Error</div>
}
else
{
    @Html.DisplayFor(m => m.Entity)
    <div>
        <item-edit item-id="@Model.Entity.Id"></item-edit> |
        <item-delete item-id="@Model.Entity.Id"></item-delete> |
        <item-list></item-list>
    </div>
}
```

`@Html.DisplayFor()` 这一行可以替换为 `@Html.DisplayFor(m=>m.Entity,"CarWithColors")`，以显示在显示中使用颜色的模板。

## Create Razor 页面

Create Razor 页面继承自 `BasePageModel`。清除生成的脚手架代码，并将其替换为以下内容：

```csharp
namespace AutoLot.Web.Pages.Cars;
public class CreateModel : BasePageModel<Car,CreateModel>
{
    //实现代码在此处
}
```

除了基类所需的 `IAppLogging<T>` 和 `ICarDataService` 之外，构造函数还接收一个 `IMakeDataService` 实例，并将其赋值给一个类级别的字段：

```csharp
private readonly IMakeDataService _makeService;

public CreateModel(
    IAppLogging<CreateModel> appLogging,
    ICarDataService carService,
    IMakeDataService makeService) : base(appLogging, carService, "Create")
{
    _makeService = makeService;
}
```

HTTP GET 处理程序方法填充 `LookupValues` 属性。由于没有返回值，方法结束时视图会被渲染：

```html
<tbody>
    @foreach (var item in Model)
    {
        <tr>
            @if (showMake)
            {
                <td>@Html.DisplayFor(modelItem => item.MakeNavigation.Name)</td>
            }
            <td>@Html.DisplayFor(modelItem => item.Color) </td>
            <td>@Html.DisplayFor(modelItem => item.PetName)</td>
            <td>@Html.DisplayFor(modelItem => item.Price)</td>
            <td>@Html.DisplayFor(modelItem => item.DateBuilt)</td>
            <td>@Html.DisplayFor(modelItem => item.IsDrivable)</td>
            <td>
                <item-edit item-id="@item.Id"></item-edit> |
                <item-details item-id="@item.Id"></item-details> |
                <item-delete item-id="@item.Id"></item-delete>
            </td>
        </tr>
    }
</tbody>
</table>
```

```markdown
## Create Razor 页面视图

该视图使用基本路由，因此 `@page` 指令无需更改。添加标题和错误块：

```razor
@page
@model AutoLot.Web.Pages.Cars.CreateModel
<h1>创建新车</h1>
<hr/>
@if (!string.IsNullOrEmpty(Model.Error))
{
    <div class="alert alert-danger" role="alert">@Model.Error</div>
}
else
{
}
```

`<form>` 标签使用了两个标签帮助程序。`asp-page` 帮助程序将表单的操作设置为回发到 Create 路由（在当前目录 Cars 中）。`asp-page-handler` 标签帮助程序指定方法名称，去掉 `OnPost` 前缀和 `Async` 后缀。请记住，如果使用了 `<form>` 标签帮助程序，防伪令牌会自动添加到表单数据中：

```razor
else
{
    <form asp-page="Create" asp-page-handler="CreateNewCar">
    </form>
}
```

表单的内容主要是布局。需要注意的两行是 `asp-validation-summary` 标签

## Helper 与 `EditorFor()` HTML Helper

`EditorFor()` 方法会调用 `Car` 类的编辑器模板。第二个参数将 `SelectList` 添加到 `ViewBag` 中。验证摘要仅显示模型级别的错误，因为编辑器模板会显示字段级别的错误：

```html
<form asp-page="Create" asp-page-handler="CreateNewCar">
  <div class="row">
    <div class="col-md-4">
      <div asp-validation-summary="ModelOnly" class="text-danger"></div>
      @Html.EditorFor(x => x.Entity, new { LookupValues = Model.LookupValues })
    </div>
  </div>
  <div class="d-flex flex-row mt-3">
    <button type="submit" class="btn btn-success">创建 <i class="fas fa-plus"></i>
    </button>&nbsp;&nbsp;|&nbsp;&nbsp;
    <item-list></item-list>
  </div>
</form>
```

最后的更新是在 `Scripts` 部分中添加 `_ValidationScriptsPartial` 分部视图。回想一下，在布局中，此部分位于*加载* jQuery *之后*。部分模式有助于确保在加载部分内容之前加载正确的依赖项：

```html
@section Scripts {
  <partial name="_ValidationScriptsPartial"/>
}
```

创建表单可以在 `/Cars/Create` 查看。

## 编辑 Razor 页面

编辑 Razor 页面遵循与创建 Razor 页面相同的模式。它继承自 `BasePageModel`。清除生成的脚手架代码，并将其替换为以下内容：

```csharp
namespace AutoLot.Web.Pages.Cars;

public class EditModel : BasePageModel<Car, EditModel>
{
  //实现代码写在这里
}
```

除了基类所需的 `IAppLogging<T>` 和 `ICarDataService` 之外，构造函数还接收一个 `IMakeDataService` 实例，并将其赋值给一个类级别的字段：

```csharp
private readonly IMakeDataService _makeService;

public EditModel(
  IAppLogging<EditModel> appLogging,
  ICarDataService carService,
  IMakeDataService makeService) : base(appLogging, carService, "Edit")
{
  _makeService = makeService;
}
```

HTTP GET 处理程序方法填充 `LookupValues` 属性并尝试获取实体。由于没有返回值，方法结束时将呈现视图：

```csharp
public async Task OnGetAsync(int? id)
{
  await GetLookupValuesAsync(_makeService, nameof(Make.Id), nameof(Make.Name));
  GetOneAsync(id);
}
```

HTTP POST 处理程序方法使用基类的 `SaveWithLookupAsync()` 方法，然后返回基类方法中的 `IActionResult`：

```csharp
public async Task<IActionResult> OnPostAsync()
{
  return await SaveWithLookupAsync(
    DataService.UpdateAsync,
    _makeService,
    nameof(Make.Id),
    nameof(Make.Name));
}
```

## 编辑 Razor 页面视图

视图接收一个可选的 `id` 作为路由令牌，该令牌会被添加到 `@page` 指令中。更新指令并添加头部和错误块：

```html
@page "{id?}"
@model AutoLot.Web.Pages.Cars.EditModel
<h1>编辑 @Model.Entity.PetName</h1>
<hr/>
@if (!string.IsNullOrEmpty(Model.Error))
{
  <div class="alert alert-danger" role="alert">
    @Model.Error
  </div>
}
else
{
}
```

`<form>` 标签使用了两个标签助手。`asp-page` 助手将表单的操作设置为回发到编辑路由（在当前目录，即 Cars 目录）。`asp-route-id` 标签助手指定 `id` 路由参数的值：

```html
else
{
  <form asp-page="Edit" asp-route-id="@Model.Entity.Id">
  </form>
}
```

表单的内容主要是布局。需要注意的四行是 `asp-validation-summary` 标签助手、`EditorFor()` HTML 助手以及两个隐藏的输入标签。`EditorFor()` 方法会调用 `Car` 类的编辑器模板。第二个参数将 `SelectList` 添加到 `ViewBag` 中。验证摘要仅显示模型级别的错误，因为编辑器模板会显示字段级别的错误。两个隐藏的输入标签保存 `Id` 和 `TimeStamp` 属性的值，这些值对于更新过程是必需的，但对用户没有意义：
```

## 删除 Razor 页面

删除 Razor 页面继承自 `BasePageModel`，并且有一个构造函数，该构造函数接收所需的两个参数：

```csharp
namespace AutoLot.Web.Pages.Cars;

public class DeleteModel : BasePageModel<Car, DeleteModel>
{
    public DeleteModel(
        IAppLogging<DeleteModel> appLogging,
        ICarDataService carService) : base(appLogging, carService, "Delete")
    {
    }

    public async Task<IActionResult> OnPostAsync(int? id)
    {
        return await DeleteOneAsync(id);
    }
}
```

此视图不使用 `SelectList` 值，因此 HTTP GET 处理方法仅获取实体。由于该方法没有返回值，因此当方法结束时，视图会被渲染：

```csharp
public async Task OnGetAsync(int? id)
{
    await GetOneAsync(id);
}
```

HTTP POST 处理方法使用基类的 `DeleteOneAsync()` 方法，然后返回基类方法中的 `IActionResult`：

```csharp
public async Task<IActionResult> OnPostAsync(int? id)
{
    return await DeleteOneAsync(id);
}
```

### 删除 Razor 页面视图

该视图接收一个可选的 `id` 作为路由令牌，该令牌会被添加到 `@page` 指令中。更新指令并添加标题、头部和错误块：

```razor
@page "{id?}"
@model AutoLot.Web.Pages.Cars.DeleteModel
<h1>删除 @Model.Entity.PetName</h1>
@if (!string.IsNullOrEmpty(Model.Error))
{
    <div class="alert alert-danger" role="alert">
        @Model.Error
    </div>
}
else
{
}
```

`<form>` 标签使用了两个标签助手。`asp-page` 助手将表单的操作设置为回发到 Delete 路由（在当前目录中，即 Cars）。`asp-route-id` 标签助手指定了 `id` 路由参数的值：

```razor
else
{
    <form asp-page="Delete" asp-route-id="@Model.Entity.Id">
    </form>
}
```

该视图在表单外部使用了 Car 显示模板，并在表单内部为 `Id` 和 `TimeStamp` 属性使用了隐藏字段。由于删除过程中的任何错误都会显示在错误横幅中，因此没有验证摘要：

```razor
<h3>您确定要删除这辆车吗？</h3>
<div>
    @Html.DisplayFor(c => c.Entity)
    <form asp-page="Delete" asp-route-id="@Model.Entity.Id">
        <input type="hidden" asp-for="Entity.Id"/>
        <input type="hidden" asp-for="Entity.TimeStamp"/>
        <button type="submit" class="btn btn-danger">删除 <i class="fas fa-trash"></i>
        </button>&nbsp;&nbsp;|&nbsp;&nbsp;
        <item-list></item-list>
    </form>
</div>
```

不需要 `_ValidationScriptsPartial` 分部视图，这样就完成了删除页面视图。删除表单可以在 `/Cars/Delete/5` 查看。

## 视图组件

基于 Razor 页面的应用程序中的视图组件，其构建和功能与基于 MVC 的应用程序相同。主要区别在于分部视图必须放置的位置。首先，在 `AutoLot.Web` 项目中，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using Microsoft.AspNetCore.Mvc.ViewComponents;
```

在根目录中创建一个名为 `ViewComponents` 的新文件夹。将一个新的类文件 `MenuViewComponent.cs` 添加到此文件夹中，并将代码更新为以下内容（与上一章中构建的相同）：

```csharp
public class MenuViewComponent : ViewComponent
{
    private readonly IMakeDataService _dataService;

    public MenuViewComponent(IMakeDataService dataService)
    {
        _dataService = dataService;
    }

    public async Task<IViewComponentResult> InvokeAsync()
    {
    }
}
```

```csharp
var makes = (await _dataService.GetAllAsync()).ToList();

if (!makes.Any())
{
    return new ContentViewComponentResult("Unable to get the makes");
}

return View("MenuView", makes);
```

## 构建分部视图

在 Razor Pages 中，菜单项必须使用 `asp-page` 锚点标签帮助器，而不是 `asp-controller` 和 `asp-action` 标签帮助器。在 `Pages\Shared` 文件夹下创建一个名为 `Components` 的新文件夹。在这个新文件夹中，再创建一个名为 `Menu` 的新文件夹。在此文件夹中，创建一个名为 `MenuView.cshtml` 的分部视图。

清除现有代码并添加以下标记：

```html
<form asp-page="Edit" asp-route-id="@Model.Entity.Id">
  <div class="row">
    <div class="col-md-4">
      <div asp-validation-summary="ModelOnly"></div>
      @Html.EditorFor(x => x.Entity, new { LookupValues = Model.LookupValues })
    </div>
  </div>
</form>
```

```html
<input type="hidden" asp-for="Entity.Id"/>
<input type="hidden" asp-for="Entity.TimeStamp"/>

</div>
</div>

<div class="d-flex flex-row mt-3">
  <button type="submit" class="btn btn-primary">保存 <i class="fas fa-save"></i></button>&nbsp;&nbsp;|&nbsp;&nbsp;
  <item-list></item-list>
</div>

</form>
```

最后的更新是在 `Scripts` 部分中添加 `_ValidationScriptsPartial` 分部视图。回想一下，在布局中，该部分位于加载 jQuery `之后`。这种分区模式有助于确保在加载该部分内容之前，已加载了正确的依赖项：

```razor
@section Scripts {
    <partial name="_ValidationScriptsPartial"/>
}
```

编辑表单可以在 `/Cars/Edit/1` 查看。

```markdown
# Razor Pages 中的区域

Razor Pages 中的区域与基于 MVC 的应用程序略有不同。由于 Razor Pages 基于目录结构进行路由，因此无需处理额外的路由配置。唯一的规则是页面必须放在 `Areas\[AreaName]\Pages` 目录中。要在 `AutoLot.Web` 中添加一个区域，首先在项目根目录中添加一个名为 `Areas` 的目录。接下来，添加一个名为 `Admin` 的目录，然后添加一个名为 `Pages` 的新目录。最后，添加一个名为 `Makes` 的新目录。

## 使用 Razor Pages 的区域路由

当导航到某个区域中的 Razor Pages 时，`Areas` 目录名称会被省略。例如，位于 `Areas\Admin\Makes\Pages` 目录中的 `Index` 页面可以通过 `/Admin/Makes`（或 `Admin/Makes/Index`）路由访问。

## _ViewImports 和 _ViewStart

在 Razor Pages 中，`_ViewImports.cshtml` 和 `_ViewStart.cshtml` 文件适用于同一目录级别及以下的所有视图。将 `_ViewImports.cshtml` 和 `_ViewStart.cshtml` 文件移动到项目根目录，以便它们应用于整个项目。

# 制造商 Razor Pages

支持制造商管理区域 CRUD 操作的页面遵循与汽车页面相同的模式。此处将列出它们，并附上简要说明。

## 制造商显示模板

在管理区域的 `Makes` 目录下添加一个名为 `DisplayTemplates` 的新目录。在新目录中添加一个名为 `Make.cshtml` 的新 Razor 视图（空）。将内容更新为以下内容：

```html
@model Make

<hr/>
<dl class="row">
    <dt class="col-sm-2">@Html.DisplayNameFor(model => model.Name)</dt>
    <dd class="col-sm-10">@Html.DisplayFor(model => model.Name)</dd>
</dl>
```

## 制造商编辑器模板

在管理区域的 `Makes` 目录下添加一个名为 `EditorTemplates` 的新目录。在新目录中添加一个名为 `Make.cshtml` 的新 Razor 视图（空）。将内容更新为以下内容：

```html
@model Make

<div>
    <label asp-for="Name" class="col-form-label"></label>
    <input asp-for="Name" />
    <span asp-validation-for="Name" class="text-danger"></span>
</div>
```

## 索引 Razor 页面

`Index` 页面将显示 `Make` 记录列表，并提供指向其他 CRUD 页面的链接。向 `Pages\Makes` 目录添加一个名为 `Index.cshtml` 的空 Razor 页面，并将内容更新为以下内容：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class IndexModel : PageModel
{
```

```csharp
private readonly IAppLogging<IndexModel> _appLogging;
private readonly IMakeDataService _makeService;

[ViewData]
public string Title => "Makes";

public IndexModel(IAppLogging<IndexModel> appLogging, IMakeDataService carService)
{
    _appLogging = appLogging;
    _makeService = carService;
}

public IEnumerable<Make> MakeRecords { get; set; }

public async Task OnGetAsync()
{
    MakeRecords = await _makeService.GetAllAsync();
}
```

## 索引 Razor 页面视图

由于 `Make` 类非常小，因此没有使用分部视图来显示记录列表。将 `Index.cshtml` 文件更新为以下内容：

```html
@page
@model AutoLot.Web.Areas.Admin.Pages.Makes.IndexModel

<h1>车辆品牌</h1>
<p><item-create></item-create></p>
<table class="table">
    <thead>
        <tr>
            <th>@Html.DisplayNameFor(model => ((List<Make>)model.MakeRecords)[0].Name)</th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (var item in Model.MakeRecords) {
            <tr>
                <td>@Html.DisplayFor(modelItem => item.Name) </td>
                <td>
                    <item-edit item-id="@item.Id"></item-edit> |
                    <item-details item-id="@item.Id"></item-details> |
                    <item-delete item-id="@item.Id"></item-delete>
                </td>
            </tr>
        }
    </tbody>
</table>
```

要查看此视图的实际效果，请运行应用程序并导航至 `https://localhost:5001/Admin/Makes/Index`（或 `https://localhost:5001/Admin/Makes`）以查看完整的记录列表。

## 详细信息 Razor 页面

详细信息页面用于在收到 HTTP GET 请求时显示单条记录。将一个名为 `Details.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

```html
@model Make

<div>
    <h4>Make</h4>
    <hr />
    <dl class="row">
        <dt class="col-sm-2">
            @Html.DisplayNameFor(model => model.Name)
        </dt>
        <dd class="col-sm-10">
            @Html.DisplayFor(model => model.Name)
        </dd>
    </dl>
</div>
<div>
    <a asp-page="./Edit" asp-route-id="@Model.Id">Edit</a> |
    <a asp-page="./Index">Back to List</a>
</div>
```

## 创建 Razor 页面

创建页面用于在收到 HTTP GET 请求时显示一个空的创建表单，并在收到 HTTP POST 请求时处理表单提交。将一个名为 `Create.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

```html
@page
@model AutoLot.Web.Areas.Admin.Pages.Makes.CreateModel

<h1>Create</h1>

<h4>Make</h4>
<hr />
<div class="row">
    <div class="col-md-4">
        <form method="post">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <div class="form-group">
                <label asp-for="Make.Name" class="control-label"></label>
                <input asp-for="Make.Name" class="form-control" />
                <span asp-validation-for="Make.Name" class="text-danger"></span>
            </div>
            <div class="form-group">
                <input type="submit" value="Create" class="btn btn-primary" />
            </div>
        </form>
    </div>
</div>

<div>
    <a asp-page="Index">Back to List</a>
</div>

@section Scripts {
    @{await Html.RenderPartialAsync("_ValidationScriptsPartial");}
}
```

对应的页面模型类 `CreateModel` 位于 `Create.cshtml.cs` 文件中：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class CreateModel : PageModel
{
    private readonly IMakeDataService _service;
    private readonly IAppLogging<CreateModel> _appLogging;

    public CreateModel(IMakeDataService service, IAppLogging<CreateModel> appLogging)
    {
        _service = service;
        _appLogging = appLogging;
    }

    [BindProperty]
    public Make Make { get; set; }

    public void OnGet()
    {
    }

    public async Task<IActionResult> OnPostAsync()
    {
        if (!ModelState.IsValid)
        {
            return Page();
        }

        await _service.AddOrUpdateAsync(Make);
        return RedirectToPage("./Index");
    }
}
```

## 编辑 Razor 页面

编辑页面用于在收到 HTTP GET 请求时显示一个预填充的编辑表单，并在收到 HTTP POST 请求时处理表单提交。将一个名为 `Edit.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

```html
@page "{id:int}"
@model AutoLot.Web.Areas.Admin.Pages.Makes.EditModel

<h1>Edit</h1>

<h4>Make</h4>
<hr />
<div class="row">
    <div class="col-md-4">
        <form method="post">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <input type="hidden" asp-for="Make.Id" />
            <div class="form-group">
                <label asp-for="Make.Name" class="control-label"></label>
                <input asp-for="Make.Name" class="form-control" />
                <span asp-validation-for="Make.Name" class="text-danger"></span>
            </div>
            <div class="form-group">
                <input type="submit" value="Save" class="btn btn-primary" />
            </div>
        </form>
    </div>
</div>

<div>
    <a asp-page="./Index">Back to List</a>
</div>

@section Scripts {
    @{await Html.RenderPartialAsync("_ValidationScriptsPartial");}
}
```

对应的页面模型类 `EditModel` 位于 `Edit.cshtml.cs` 文件中：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class EditModel : PageModel
{
    private readonly IMakeDataService _service;
    private readonly IAppLogging<EditModel> _appLogging;

    public EditModel(IMakeDataService service, IAppLogging<EditModel> appLogging)
    {
        _service = service;
        _appLogging = appLogging;
    }

    [BindProperty]
    public Make Make { get; set; }

    public async Task<IActionResult> OnGetAsync(int? id)
    {
        if (id == null)
        {
            return NotFound();
        }

        Make = await _service.FindAsync(id.Value);
        if (Make == null)
        {
            return NotFound();
        }
        return Page();
    }

    public async Task<IActionResult> OnPostAsync()
    {
        if (!ModelState.IsValid)
        {
            return Page();
        }

        await _service.AddOrUpdateAsync(Make);
        return RedirectToPage("./Index");
    }
}
```

## 删除 Razor 页面

删除页面用于在收到 HTTP GET 请求时显示确认删除的视图，并在收到 HTTP POST 请求时执行删除操作。将一个名为 `Delete.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

```html
@page "{id:int}"
@model AutoLot.Web.Areas.Admin.Pages.Makes.DeleteModel

<h1>Delete</h1>

<h3>Are you sure you want to delete this?</h3>
<div>
    <h4>Make</h4>
    <hr />
    <dl class="row">
        <dt class="col-sm-2">
            @Html.DisplayNameFor(model => model.Make.Name)
        </dt>
        <dd class="col-sm-10">
            @Html.DisplayFor(model => model.Make.Name)
        </dd>
    </dl>

    <form method="post">
        <input type="hidden" asp-for="Make.Id" />
        <input type="submit" value="Delete" class="btn btn-danger" /> |
        <a asp-page="./Index">Back to List</a>
    </form>
</div>
```

对应的页面模型类 `DeleteModel` 位于 `Delete.cshtml.cs` 文件中：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class DeleteModel : PageModel
{
    private readonly IMakeDataService _service;
    private readonly IAppLogging<DeleteModel> _appLogging;

    public DeleteModel(IMakeDataService service, IAppLogging<DeleteModel> appLogging)
    {
        _service = service;
        _appLogging = appLogging;
    }

    [BindProperty]
    public Make Make { get; set; }

    public async Task<IActionResult> OnGetAsync(int? id)
    {
        if (id == null)
        {
            return NotFound();
        }

        Make = await _service.FindAsync(id.Value);
        if (Make == null)
        {
            return NotFound();
        }
        return Page();
    }

    public async Task<IActionResult> OnPostAsync(int? id)
    {
        if (id == null)
        {
            return NotFound();
        }

        await _service.DeleteAsync(id.Value, 0);
        return RedirectToPage("./Index");
    }
}
```

## 部署与测试

完成上述所有页面的创建后，运行应用程序。导航至 `https://localhost:5001/Admin/Makes` 即可看到制造商列表。通过页面上的链接，你可以测试创建、编辑、查看详情和删除制造商记录的完整 CRUD 流程。
```

# AutoLot Web 应用程序 - Makes 管理页面

## 详细信息 Razor 页面

将 `Details.cshtml` Razor 页面视图更新为以下内容：

```html
@page "{id?}"
@model AutoLot.Web.Areas.Admin.Pages.Makes.DetailsModel

@{
    //ViewData["Title"] = "Details";
}

<h1>@Model.Entity.Name 的详细信息</h1>

@if (!string.IsNullOrEmpty(Model.Error))
{
    <div class="alert alert-danger" role="alert">
        @Model.Error
    </div>
}
else
{
    @Html.DisplayFor(m => m.Entity)
    <div>
        <item-edit item-id="@Model.Entity.Id"></item-edit> |
        <item-delete item-id="@Model.Entity.Id"></item-delete> |
        <item-list></item-list>
    </div>
}
```

对应的 `DetailsModel` 代码如下：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class DetailsModel : BasePageModel<Make, DetailsModel>
{
    public DetailsModel(
        IAppLogging<DetailsModel> appLogging,
        IMakeDataService makeService)
        : base(appLogging, makeService, "Details") { }

    public async Task OnGetAsync(int? id)
    {
        await GetOneAsync(id);
    }
}
```

## 创建 Razor 页面

将一个名为 `Create.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

```html
@page
@model AutoLot.Web.Areas.Admin.Pages.Makes.CreateModel

<h1>创建新车</h1>
<hr/>

@if (!string.IsNullOrEmpty(Model.Error))
{
    <div class="alert alert-danger" role="alert">@Model.Error</div>
}
else
{
    <form asp-page="Create">
        <div class="row">
            <div class="col-md-4">
                <div asp-validation-summary="ModelOnly" class="text-danger"></div>
                @Html.EditorFor(x => x.Entity, new { LookupValues = Model.LookupValues })
            </div>
        </div>
        <div class="d-flex flex-row mt-3">
            <button type="submit" class="btn btn-success">创建 <i class="fas fa-plus"></i></button>&nbsp;&nbsp;|&nbsp;&nbsp;
            <item-list></item-list>
        </div>
    </form>
}

@section Scripts {
    <partial name="_ValidationScriptsPartial"/>
}
```

对应的 `CreateModel` 代码如下：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class CreateModel : BasePageModel<Make, CreateModel>
{
    private readonly IMakeDataService _makeService;

    public CreateModel(
        IAppLogging<CreateModel> appLogging,
        IMakeDataService makeService)
        : base(appLogging, makeService, "Create") { }

    public void OnGet() { }

    public async Task<IActionResult> OnPostAsync()
    {
        return await SaveOneAsync(DataService.AddAsync);
    }
}
```

## 编辑 Razor 页面

将一个名为 `Edit.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class EditModel : BasePageModel<Make, EditModel>
{
    public EditModel(
        IAppLogging<EditModel> appLogging,
        IMakeDataService makeService)
        : base(appLogging, makeService, "Edit") { }
}
```

```csharp
IMakeDataService makeService)
: base(appLogging, makeService, "Edit") { }

public async Task OnGetAsync(int? id)
{
    await GetOneAsync(id);
}

public async Task<IActionResult> OnPostAsync()
{
    return await SaveOneAsync(DataService.UpdateAsync);
}
```

### 编辑 Razor 页面视图

将 `Edit.cshtml` Razor 页面视图更新为以下内容：

# Razor页面示例

```razor
@page "{id?}"
@model AutoLot.Web.Areas.Admin.Pages.Makes.EditModel

<h1>编辑 @Model.Entity.Name</h1>
<hr/>

@if (!string.IsNullOrEmpty(Model.Error))
{
    <div class="alert alert-danger" role="alert">@Model.Error</div>
}
else
{
    <form asp-page="Edit" asp-route-id="@Model.Entity.Id">
        <div class="row">
            <div class="col-md-4">
                <div asp-validation-summary="ModelOnly"></div>
                @Html.EditorFor(x => x.Entity)
                <input type="hidden" asp-for="Entity.Id"/>
                <input type="hidden" asp-for="Entity.TimeStamp"/>
            </div>
        </div>
        <div class="d-flex flex-row mt-3">
            <button type="submit" class="btn btn-primary">保存 <i class="fas fa-save"></i></button>&nbsp;&nbsp;|&nbsp;&nbsp;
            <item-list></item-list>
        </div>
    </form>
}

@section Scripts {
    @{ await Html.RenderPartialAsync("_ValidationScriptsPartial"); }
}
```

## 删除 Razor 页面

在 `Pages\Makes` 目录中添加一个名为 `Delete.cshtml` 的空 Razor 页面，并将其内容更新为以下内容：

```csharp
namespace AutoLot.Web.Areas.Admin.Pages.Makes;

public class DeleteModel : BasePageModel<Make,DeleteModel>
{
    public DeleteModel(
        IAppLogging<DeleteModel> appLogging,
        IMakeDataService makeService)
        : base(appLogging, makeService, "Delete") { }

    public async Task OnGetAsync(int? id)
    {
        await GetOneAsync(id);
    }

    public async Task<IActionResult> OnPostAsync(int? id)
    {
        return await DeleteOneAsync(id);
    }
}
```

## 删除 Razor 页面视图

将 `Delete.cshtml` Razor 页面视图更新为以下内容：

```razor
@page "{id?}"
@model AutoLot.Web.Areas.Admin.Pages.Makes.DeleteModel

<h1>删除 @Model.Entity.Name</h1>

@if (!string.IsNullOrEmpty(Model.Error))
{
    <div class="alert alert-danger" role="alert">@Model.Error</div>
}
else
{
    <h3>您确定要删除这辆车吗？</h3>
    <div>
        @Html.DisplayFor(c=>c.Entity)
        <form asp-page="Delete" asp-route-id="@Model.Entity.Id">
            <input type="hidden" asp-for="Entity.Id"/>
            <input type="hidden" asp-for="Entity.TimeStamp"/>
            <button type="submit" class="btn btn-danger">删除 <i class="fas fa-trash"></i></button>&nbsp;&nbsp;|&nbsp;&nbsp;
            <item-list></item-list>
        </form>
    </div>
}
```

## 添加区域菜单项

更新 `_Menu.cshtml` 分部视图，通过添加以下内容为 Admin 区域添加一个菜单项：

```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="Admin" asp-page="Makes/Index" title="Makes Admin">Makes 管理 <i class="fas fa-cog"></i></a>
</li>
```

在构建指向其他区域的链接时，必须使用 `asp-area` 标签帮助器，并且页面的完整路径必须放在 `asp-page` 标签帮助器中。

## 自定义验证特性

上一章构建的自定义验证特性同时适用于基于 MVC 和 Razor 页面的应用程序。为了演示这一点，在主 `Pages` 目录中创建一个名为 `Validation.cshtml` 的新空 Razor 页面。将 `ValidationModel` 代码更新为以下内容：

```csharp
namespace AutoLot.Web.Pages;

public class ValidationModel : PageModel
{
    [ViewData]
    public string Title => "验证示例";

    [BindProperty]
    public AddToCartViewModel Entity { get; set; }

    public void OnGet()
    {
        Entity = new AddToCartViewModel
        {
            Id = 1,
            ItemId = 1,
            StockQuantity = 2,
            Quantity = 0
        };
    }

    public IActionResult OnPost()
    {
        if (!ModelState.IsValid)
        {
            return Page();
        }
        return RedirectToPage("Validation");
    }
}
```

HTTP GET 处理程序方法创建了一个新的 `AddToCartViewModel` 实例，并将其分配给 `BindProperty`。当方法执行完毕后，页面会自动渲染。

HTTP POST 处理程序方法检查 `ModelState` 错误，如果存在错误，则将错误数据返回给视图。如果验证成功，则按照 Post-Redirect-Get (PRG) 模式重定向到 HTTP GET 页面处理程序。

此处展示的是 Validation 页面视图，其代码与 MVC 版本相同，唯一区别在于使用了 `asp-page` 标签帮助程序替代了 `asp-action` 标签帮助程序：

## Razor 页面代码

```razor
@page
@model AutoLot.Web.Pages.ValidationModel
@{
}
<h1>验证</h1>
<h4>添加到购物车</h4>
<hr />
<div class="row">
    <div class="col-md-4">
        <form asp-page="/Validation">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <div>
                <label asp-for="Entity.Id" class="col-form-label"></label>
                <input asp-for="Entity.Id" class="form-control" />
                <span asp-validation-for="Entity.Id" class="text-danger"></span>
            </div>
            <div>
                <label asp-for="Entity.StockQuantity" class="col-form-label"></label>
                <input asp-for="Entity.StockQuantity" class="form-control" />
                <span asp-validation-for="Entity.StockQuantity" class="text-danger"></span>
            </div>
            <div>
                <label asp-for="Entity.ItemId" class="col-form-label"></label>
                <input asp-for="Entity.ItemId" class="form-control" />
                <span asp-validation-for="Entity.ItemId" class="text-danger"></span>
            </div>
            <div>
                <label asp-for="Entity.Quantity" class="col-form-label"></label>
                <input asp-for="Entity.Quantity" class="form-control" />
                <span asp-validation-for="Entity.Quantity" class="text-danger"></span>
            </div>
            <div style="margin-top:5px">
                <input type="submit" value="保存" class="btn btn-primary" />
            </div>
        </form>
    </div>
</div>
@section Scripts {
    @{await Html.RenderPartialAsync("_ValidationScriptsPartial");}
}
```

## 添加菜单项

接下来，添加菜单项以导航到 `Validation` 视图。在菜单列表末尾（在结束的 `</ul>` 标签之前）添加以下内容：

```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-page="Validation" title="验证示例">验证<i class="fas fa-check"></i></a>
</li>
```

服务器端验证已内置到属性中，因此您可以操作页面，查看验证错误返回页面并通过验证标签帮助程序显示。

## 验证脚本

接下来，从上一章复制验证脚本，或者在此处创建它们。要创建它们，请在 `wwwroot\js` 目录中创建一个名为 `validations` 的新目录。创建一个名为 `errorFormatting.js` 的新 JavaScript 文件，并将内容更新为以下内容：

```javascript
$.validator.setDefaults({
    highlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name).addClass(errorClass).removeClass(validClass);
        } else {
            $(element).addClass(errorClass).removeClass(validClass);
            $(element).closest('div').addClass('has-error');
        }
    },
    unhighlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name).removeClass(errorClass).addClass(validClass);
        } else {
            $(element).removeClass(errorClass).addClass(validClass);
            $(element).closest('div').removeClass('has-error');
        }
    }
});
```

接下来，添加一个名为 `validators.js` 的 JavaScript 文件，并将其内容更新为以下内容。请注意，与 MVC 版本相比，`Entity_` 前缀已更新。这是由于 `BindProperty` 的名称为 `Entity`：

```javascript
$.validator.addMethod("greaterthanzero", function (value, element, params) {
    return value > 0;
});
$.validator.unobtrusive.adapters.add("greaterthanzero", function (options) {
    options.rules["greaterthanzero"] = true;
    options.messages["greaterthanzero"] = options.message;
});
$.validator.addMethod("notgreaterthan", function (value, element, params) {
    return +value <= +$(params).val();
});
$.validator.unobtrusive.adapters.add("notgreaterthan", ["otherpropertyname","prefix"], function(options) {
    options.rules["notgreaterthan"] = "#Entity_" + options.params.prefix + options.params.otherpropertyname;
    options.messages["notgreaterthan"] = options.message;
});
```

## 更新 Program.cs

更新 `Program.cs` 顶层语句中对 `AddWebOptimizer()` 的调用，以便在非开发环境中捆绑新文件：

```csharp
builder.Services.AddWebOptimizer(options =>
{
    // 为简洁起见省略
    options.AddJavaScriptBundle("/js/validationCode.js",
        "js/validations/validators.js", "js/validations/errorFormatting.js");
});
```

## 更新 site.css

更新 `site.css` 以包含错误类：

```css
.has-error {
  border: 3px solid red;
  padding: 0px 5px;
  margin: 5px 0;
}
```

最后，更新 `_ValidationScriptsPartial` 分部视图，使其在开发环境中包含原始文件，在非开发环境中包含打包/压缩后的文件：

```html
<environment include="Development">
  <script src="~/js/validations/errorFormatting.js" asp-append-version="true"></script>
  <script src="~/js/validations/validators.js" asp-append-version="true"></script>
</environment>
<environment exclude="Development">
  <script src="~/js/validationCode.js"></script>
</environment>
```

# 通用数据保护条例支持

Razor Pages 中的 GDPR 支持与 MVC 应用程序中的支持一致。首先，在 `Program.cs` 的顶层语句中添加 `CookiePolicyOptions`，并将 `TempData` 和 `Session` Cookie 标记为必需：

```csharp
builder.Services.Configure<CookiePolicyOptions>(options =>
{
    // 此 lambda 表达式决定对于给定请求是否需要用户同意非必要 Cookie。
    options.CheckConsentNeeded = context => true;
    options.MinimumSameSitePolicy = SameSiteMode.None;
});
```

```csharp
// TempData 提供程序 Cookie 不是必需的。将其设为必需，
// 以便在禁用跟踪时 TempData 仍能正常工作。
builder.Services.Configure<CookieTempDataProviderOptions>(options => { options.Cookie.IsEssential = true; });
builder.Services.AddSession(options => { options.Cookie.IsEssential = true; });
```

对顶层语句的最后一项更改是向 HTTP 管道添加 Cookie 策略支持：

```csharp
app.UseStaticFiles();
app.UseCookiePolicy();
app.UseRouting();
```

将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using Microsoft.AspNetCore.Http.Features;
```

## Cookie 支持分部视图

在 `Pages/Shared` 目录中创建一个名为 `_CookieConsentPartal.cshtml` 的新视图。此视图与 MVC 应用程序中的视图相同：

```html
@{
    var consentFeature = Context.Features.Get<ITrackingConsentFeature>();
    var showBanner = !consentFeature?.CanTrack ?? false;
    var cookieString = consentFeature?.CreateConsentCookie();
}

@if (showBanner)
{
    <div id="cookieConsent" class="alert alert-info alert-dismissible fade show" role="alert">
        在此处总结您的隐私和 Cookie 使用政策。
        <a asp-area="" asp-page="Privacy">了解更多</a>。
        <button type="button" class="accept-policy close" data-dismiss="alert" aria-label="关闭" data-cookie-string="@cookieString">
            <span aria-hidden="true">接受</span>
        </button>
    </div>
    <script>
        (function () {
            var button = document.querySelector("#cookieConsent button[data-cookie-string]");
            button.addEventListener("click", function (event) {
                document.cookie = button.dataset.cookieString;
                window.location = '@Url.Page("/Index")';
            }, false);
        })();
    </script>
}
```

最后，将分部视图添加到 `_Layout` 分部视图中：

```html
<div class="container">
    <partial name="_CookieConsentPartial"/>
    <main role="main" class="pb-3">
        @RenderBody()
    </main>
</div>
```

完成上述操作后，运行应用程序时您将看到 Cookie 同意横幅。如果用户点击接受，则会创建 `.AspNet.Content` Cookie。下次加载站点时，该横幅将不再显示。

## 接受/撤销 Cookie 政策同意的菜单支持

对应用程序的最后一项更改是添加用于授予或撤销同意的菜单支持。在主 `Pages` 目录中创建一个名为 `Consent.cshtml` 的新空白 Razor 页面。将 `PageModel` 更新为以下内容：

```csharp
namespace AutoLot.Web.Pages;

public class ConsentModel : PageModel
{
    public IActionResult OnGetGrantConsent()
    {
        HttpContext.Features.Get<ITrackingConsentFeature>()?.GrantConsent();
        return RedirectToPage("./Index");
    }

    public IActionResult OnGetWithdrawConsent()
    {
        HttpContext.Features.Get<ITrackingConsentFeature>()?.WithdrawConsent();
        return RedirectToPage("./Index");
    }
}
```

该 Razor 页面有两个 HTTP GET 页面处理程序。为了调用它们，链接必须使用 `asp-page-handler` 标签帮助程序。

打开 `_Menu.cshtml` 分部视图，并添加一个 Razor 代码块来检查用户是否已授予同意：

```html
@{
```

```csharp
var consentFeature = Context.Features.Get<ITrackingConsentFeature>();
var showBanner = !consentFeature?.CanTrack ?? false;
```

如果横幅正在显示（用户尚未同意），则显示菜单链接，供用户接受 Cookie 政策。如果用户已同意，则显示撤回同意的菜单链接。

以下内容还更新了隐私链接，以包含 Font Awesome 秘密图标。注意`asp-page-handler`标签助手：

```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-page="/Privacy">
        Privacy <i class="fa fa-user-secret"></i>
    </a>
</li>

@if (showBanner)
{
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="Consent" asp-page-handler="GrantConsent"
           title="Accept Cookie Policy">Accept Cookie Policy <i class="fas fa-cookie-bite"></i></a>
    </li>
}
else
{
    <li class="nav-item">
        <a class="nav-link text-dark" asp-page="Consent" asp-page-handler="WithdrawConsent"
           title="Revoke Cookie Policy">Revoke Cookie Policy <i class="fas fa-cookie"></i></a>
    </li>
}
```

## 总结

本章完成了`AutoLot.Web`。首先深入探讨了 `Razor Pages` 和页面视图、部分视图以及编辑器和显示模板。接下来的一组主题涵盖了客户端库，包括项目中库的管理以及捆绑和压缩。

接着检查了标签助手和项目自定义标签助手的创建。创建了 `Cars Razor Pages` 以及一个自定义基类。添加了一个视图组件以使菜单动态化，添加了一个管理区域及其页面，最后涵盖了验证和 `GDPR` 支持。