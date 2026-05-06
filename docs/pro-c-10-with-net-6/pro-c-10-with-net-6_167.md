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

在 `Pages\Cars` 目录下创建一个名为 `Partials` 的新目录。在此目录中，添加一个新的



```markdown
##### 排版后的文档

查看名为`_CarListPartial.cshtml`的视图，并清除现有代码。将`IEnumerable<Car>`设置为类型，并添加一个 Razor 块以确定是否应显示`Makes`。当此分部视图用于整个库存列表时，应显示`Makes`。当它仅显示单个`Make`时，`Make`字段应隐藏，因为它将位于页面标题中。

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

接下来的标记使用`ItemCreateTagHelper`创建一个指向 HTTP Get 方法`Create`的链接（回想一下，在 Razor 视图中，标记帮助器使用小写 kebab-case）。在表头中，使用 Razor HTML 帮助器获取每个属性的`DisplayName`。此部分使用一个 Razor 块，根据之前设置的视图级变量来显示`Make`信息。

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

最后一部分循环遍历记录，并使用`DisplayFor` Razor HTML 帮助器显示表格记录。此块还使用了`item-edit`、`item-details`和`item-delete`自定义标记帮助器。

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

```csharp
public async Task OnGetAsync()
{
    await GetLookupValuesAsync(_makeService, nameof(Make.Id), nameof(Make.Name));
}
```

HTTP POST 处理程序方法使用基类的 `SaveWithLookupAsync()` 方法，然后返回基类方法中的 `IActionResult`。请注意该方法名称的非标准形式。这将在视图表单中通过 `<form>` 标签帮助程序进行处理：

```csharp
public async Task<IActionResult> OnPostCreateNewCarAsync()
{
    return await SaveWithLookupAsync(
        DataService.AddAsync,
        _makeService,
        nameof(Make.Id),
        nameof(Make.Name));
}
```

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



# Helper 与 `EditorFor()` HTML Helper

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

最后的更新是在 `Scripts` 部分中添加 `_ValidationScriptsPartial` 分部视图。回想一下，在布局中，该部分位于加载 jQuery *之后*。这种分区模式有助于确保在加载该部分内容之前，已加载了正确的依赖项：

```razor
@section Scripts {
    <partial name="_ValidationScriptsPartial"/>
}
```

编辑表单可以在 `/Cars/Edit/1` 查看。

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
@model IEnumerable<Make>

<div class="dropdown-menu">
    <a class="dropdown-item text-dark" asp-area="" asp-page="Cars/Index">全部</a>
    @foreach (var item in Model)
    {
        <a class="dropdown-item text-dark" asp-page="/Cars/Index" asp-route-makeId="@item.Id"
           asp-route-makeName="@item.Name">@item.Name</a>
    }
</div>
```

要使用标签帮助器语法调用视图组件，必须将以下行添加到 `_ViewImports.cshtml` 文件中（该文件已为自定义标签帮助器添加）：

```csharp
@addTagHelper *, AutoLot.Web
```

最后，打开 `_Menu.cshtml` 分部视图，导航到映射到 `/Index` 页面的 `<li></li>` 块之后。将以下标记复制到该分部视图中：

```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-page="/Index">首页 <i class="fa fa-home"></i></a>
</li>
<li class="nav-item dropdown">
    <a class="nav-link dropdown-toggle text-dark" data-bs-toggle="dropdown">库存 <i class="fa fa-car"></i></a>
    <vc:menu></vc:menu>
</li>
```

现在，当你运行应用程序时，你将看到库存菜单，其中列出了作为子菜单项的制造商。

## 区域

Razor Pages 中的区域与基于 MVC 的应用程序略有不同。由于 Razor Pages 基于目录结构进行路由，因此无需处理额外的路由配置。唯一的规则是页面必须放在 `Areas\[AreaName]\Pages` 目录中。要在 `AutoLot.Web` 中添加一个区域，首先在项目根目录中添加一个名为 `Areas` 的目录。接下来，添加一个名为 `Admin` 的目录，然后添加一个名为 `Pages` 的新目录。最后，添加一个名为 `Makes` 的新目录。

### 使用 Razor Pages 的区域路由

当导航到某个区域中的 Razor Pages 时，`Areas` 目录名称会被省略。例如，位于 `Areas\Admin\Makes\Pages` 目录中的 `Index` 页面可以通过 `/Admin/Makes`（或 `Admin/Makes/Index`）路由访问。

### _ViewImports 和 _ViewStart

在 Razor Pages 中，`_ViewImports.cshtml` 和 `_ViewStart.cshtml` 文件适用于同一目录级别及以下的所有视图。将 `_ViewImports.cshtml` 和 `_ViewStart.cshtml` 文件移动到项目根目录，以便它们应用于整个项目。

## 制造商 Razor Pages

支持制造商管理区域 CRUD 操作的页面遵循与汽车页面相同的模式。此处将列出它们，并附上简要说明。

### 制造商显示模板

在管理区域的 `Makes` 目录下添加一个名为 `DisplayTemplates` 的新目录。在新目录中添加一个名为 `Make.cshtml` 的新 Razor 视图（空）。将内容更新为以下内容：

```html
@model Make

<hr/>
<dl class="row">
    <dt class="col-sm-2">@Html.DisplayNameFor(model => model.Name)</dt>
    <dd class="col-sm-10">@Html.DisplayFor(model => model.Name)</dd>
</dl>
```

### 制造商编辑器模板

在管理区域的 `Makes` 目录下添加一个名为 `EditorTemplates` 的新目录。在新目录中添加一个名为 `Make.cshtml` 的新 Razor 视图（空）。将内容更新为以下内容：

```html
@model Make

<div>
    <label asp-for="Name" class="col-form-label"></label>
    <input asp-for="Name" />
    <span asp-validation-for="Name" class="text-danger"></span>
</div>
```

### 索引 Razor 页面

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

### 索引 Razor 页面视图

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

### 详细信息 Razor 页面

详细信息页面用于在收到 HTTP GET 请求时显示单条记录。将一个名为 `Details.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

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

#### 详细信息 Razor 页面视图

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

### 创建 Razor 页面

将一个名为 `Create.cshtml` 的空 Razor 页面添加到 `Pages\Makes` 目录，并将内容更新为以下内容：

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

#### 创建 Razor 页面视图

将 `Create.cshtml` Razor 页面视图更新为以下内容：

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

### 编辑 Razor 页面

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

## 编辑 Razor 页面视图

将 `Edit.cshtml` Razor 页面视图更新为以下内容：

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
```


此处展示的是 Validation 页面视图，其代码与 MVC 版本相同，唯一区别在于使用了 `asp-page` 标签帮助程序替代了 `asp-action` 标签帮助程序：

```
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

接下来，添加菜单项以导航到 Validation 视图。在菜单列表末尾（在结束的 `</ul>` 标签之前）添加以下内容：

```
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-page="Validation" title="验证示例">验证<i class="fas fa-check"></i></a>
</li>
```

服务器端验证已内置到属性中，因此您可以操作页面，查看验证错误返回页面并通过验证标签帮助程序显示。

接下来，从上一章复制验证脚本，或者在此处创建它们。要创建它们，请在 `wwwroot\js` 目录中创建一个名为 `validations` 的新目录。创建一个名为 `errorFormatting.js` 的新 JavaScript 文件，并将内容更新为以下内容：

```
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

```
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

更新 `Program.cs` 顶层语句中对 `AddWebOptimizer()` 的调用，以便在非开发环境中捆绑新文件：

```
builder.Services.AddWebOptimizer(options =>
{
    // 为简洁起见省略
    options.AddJavaScriptBundle("/js/validationCode.js",
        "js/validations/validators.js", "js/validations/errorFormatting.js");
});
```



# 更新 site.css 以包含错误类：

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

#### 总结

本章完成了`AutoLot.Web`。首先深入探讨了 Razor Pages 和页面视图、部分视图以及编辑器和显示模板。接下来的一组主题涵盖了客户端库，包括项目中库的管理以及捆绑和压缩。

接着检查了标签助手和项目自定义标签助手的创建。创建了 Cars Razor Pages 以及一个自定义基类。添加了一个视图组件以使菜单动态化，添加了一个管理区域及其页面，最后涵盖了验证和 GDPR 支持。

## 索引

**A**

`.NET`平台, 797
`System.Data`命名空间, 800–804
抽象基类, 268, 270, 316–318, 644, 823, 1225
事务, 847–849
聚合方法, 942–943, 1084–1086
抽象类, 268, 269, 668
别名, 628
`Abstract FileSystemInfo`基类, 753, 765
`All()`方法, 943–944, 1086
抽象成员, 14, 206, 270, 315, 334, 355, 795
动画服务
C#代码文件, 1247–1248
类类型, 1245–1246
持续时间属性, 1248–1249
关键属性, 1246
`Abstract`流类
`FileStreams`, 766–767
`I/O`操作, 765
成员, 766–767
`Accelerate()`方法, 295, 296, 299, 306, 476, 492
反向/循环过程, 1249
访问修饰符
时间线基类, 1247
默认, 208
`To`、`From`和`By`属性, 1246
文档, 208
视频游戏/多媒体应用, 1245
嵌套类型, 209
注解, 890, 903
`actionToExecute()`, 926
匿名委托, 592, 596
`Activator.CreateInstance()`方法, 679, 680, 709
匿名方法, #, C
Active Data Objects (ADO), 797
定义, 494
`Add()`方法, 9, 12, 90, 91, 129, 922
丢弃, 497
`Add`命令, 913–914
局部变量访问, 495
`AddParams`参数, 579
静态, 496
`AddRange()`方法, 390, 924, 1089
语法, 495
`AddWrapper()`方法, 130
匿名类型
ADO.NET
定义, 451, 452
*vs*. ADO, 797
内部表示, 452, 453
`AutoLot`数据库备份, 812–816
限制, 456
批量复制, 852–857
相等性语义, 454–456
命令对象, 832–833
`ToString()`和`GetHashCode()`
连接字符串, 829–831
实现, 453
连接字符串构建器对象, 831
`Any()`和`All()`方法, 943–944, 1086
基于控制台的客户端应用, 846–847
`AppDomain`类, 564
CRUD, 835–846
`AppendFormatted()`方法, 84
数据提供者, 798–800
`AppendLiteral()`方法, 84
使用接口的数据提供者, 804–807
`ApplicationDbContext`, 871, 874, 885, 900, 907, 1003
数据读取器对象, 834–835
约定, 1024
数据读取器, 833–834
`CustomerOrderViewModel`, 1020
EF, 862 ( *参见* Entity Framework (EF))
驱动实体, 1006
`.NET`数据提供者工厂模式, 828–833
映射的数据库函数, 1022
类类型, 824
收音机实体, 1009
单一代码, 823
`SeriLogEntry`实体, 1018

© Andrew Troelsen, Phil Japikse 2022
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7`](https://doi.org/10.1007/978-1-4842-7869-7#DOI)

■ 索引

`ApplicationDbContext.cs`, 865
控制器类



`ApplicationDbContextFactory`，866

`helper method`，1329

`ApplicationDbContextFactory.cs` 文件，951

HTTP 状态码，1330

`ApplicationDbContext.OnModelCreating()`

依赖注入（DI），1365–1376

`method`，1004

部署，1391

应用程序域（AppDomains）

`EntityFrameworkCore` 包，1322

并发，572

筛选器，1352

默认应用程序域，564–565

`action method`，1353

托管，572

授权，1353

加载上下文，566–569

异常/页面，1353

已加载的 .NET Core 程序集，565–566

资源，1353

.NET Core 平台，563

结果，1353

线程同步，573

`GlobalUsings.cs` 类，1323

应用程序级异常（`System.ApplicationException`），302–306

命令行，1320–1322

应用程序编程接口（API），1417

命令行/终端窗口，1325

`APIExplorerOptions` 属性，1429–1430

`Controller` 类

`ApiVersion` 特性，1423

`ControllerBase` 类，1330

`ApiVersion` 类，1418

HTTP 状态码，1330

`APIVersioningOptions` 属性，1420

调试，1325–1327

特性优先级，1426

设计目标与特性，1328

特性，1422–1423

开发，1323

控制器拆分，1424

目录结构，1332

弃用版本，1428

`Areas` 文件夹，1333

交错，1423–1425

`Controllers` 文件夹，1332

`MapToApiVersion` 特性，1423

`Pages` 文件夹，1332

命名约定更新，1421

`Shared` 文件夹，1332

NuGet 包，1418–1419

`Views` 文件夹，1332

查询字符串请求/路由，1425–1426

`wwwroot` 文件夹，1333

请求版本，1426

禁用可为空引用类型，1323

REST 指南，1417

环境变量，1358–1360

状态值，1427

`HostEnvironmentEnvExtensions` 方法，1359

顶级语句，1421

HTTP 客户端工厂，1379–1390

不支持的请求，1428

改进与创新，1355

URL 段版本控制，1427–1428

`IWebHostEnvironment` 属性，1358

版本支持，1419–1421

Kestrel 配置文件，1327–1328

日志记录，1391–1405

`appsettings.development.json`，639

模型绑定，1343–1352

`appsettings.json`，637，825

模型验证

`ArrayList` 对象，390

特性，1350，1351

数组，#，C

显式方法，1351，1352

参数/返回值，124

MVC，1313（*另请参阅* Model-View-Controller (MVC)）

隐式类型本地数组，121

命名约定，1328

索引和范围，126，128

.NET Core 应用程序，1314–1315

初始化语法，120，121

选项模式

多维数组，122，123

`appsettings.json` 文件，1377

对象，122

经销商信息，1377–1378

`System.Array` 基类，125

`GlobalUsings.cs` 文件，1378

`AsParallel()`，603

`IOptions` 接口，1376

ASP.NET Core 应用程序，1314

`OnGet()` 方法，1378

操作方法

属性文件夹，1323

`ActionResult`/`ViewResult`，1331

Razor 页面应用程序，1355–1358

防伪令牌，1331

RESTful 服务，1407（*另请参阅* 表述性状态转移 (RESTful) 服务）

选择加入，1331

路由系统，1333–1343

选择退出，1332

源代码，1325

应用程序配置，1364–1365

字符串工具，1405

AutoLot 数据库，993–994

Visual Studio，1315–1320，1324–1325

AutoLot 数据库备份

`WebAppBuilder`/`WebApp`，1361–1364

复制，813

程序集

将数据库恢复到 SQL Server，813–815

代码重用，631

使用 SSMS，813

动态加载，677–678

AutoLot 数据库创建，817

自描述，632

客户表，818

类型边界，632

`GetPetName()` 存储过程，821

可版本化单元，632

库存表，817

程序集特性，652，690–691

制造商表，818

`AssemblyAttributes.cs`，690

订单与客户关系，820

程序集中心指令，725

订单表，818–819

`.assembly extern` 块，645

表，817

程序集隔离，566–569

`AutoLot.DataReader`，829

程序集级特性

`AutoLot.Models` 项目，991–992，1051

单独文件，690

`AutoLot.Samples` 项目，877

`AssemblyLoadContext` 类，567，569

自动属性

`Assembly.Load()` 方法，677

类定义，223

程序集清单，13

和默认值，224，225

程序集令牌，665

初始化，225

赋值运算符，159

自动属性语法，222，644

`AutoResetEvent` 类，580–581

异步/等待模式，621。*另请参阅* 异步调用

`Await` 关键字，605–607，622。

异步调用

*另请参阅* 异步调用



# 索引

`await` 关键字, 605–607

`Azure Data Studio`, 812, 815–816, 986

取消操作, 616–619

`Azure Key Vault`, 642

`C# async`, 605–607

`ConfigureAwait`, 607–608

## B

不返回任何内容, 608

多个 await, 611–613

后台垃圾回收, 365

命名约定, 608

后台线程, 581–582

`SynchronizationContext`, 607

备份文件, 813

同步方法, 613–614

基类库 (BCLs), 5

void 方法, 610–612

`BaseCrudController` 方法

异步流, 619–620

`AddOne` 方法, 1451–1452

异步返回类型, 615

`BaseCrudController.cs`, 1446

异步 void 方法, 609–610

构造函数, 1447

使用任务, 610–612

`DeleteOne` 方法, 1452–1453

原子操作, 572

`Get` 方法, 1447–1449

`AttributedCarLibrary` 程序集, 687, 692

`GlobalUsings.cs` 文件, 1446

特性, 652

`UpdateOne` 方法, 1449–1451

在 C# 中, 683–684

`BaseEntity` 类, 886, 998, 1000, 1017

CIL, 715

构造函数参数, 685

`BaseRepo` 实现, 1031

消费者, 683

`BaseTest` 类, 1056–1057

元数据描述, 682

`BaseViewRepo` 实现, 1028–1030

语句批处理, 973–974

obsolete 特性, 685–687

`BeginTransaction()`, 851

采样, 683

`BigInteger` 数据类型, 70, 76

使用早期绑定, 691–692

二进制应用程序标记

使用晚期绑定, 692–693

语言 (BAML), 1131

`AutoLot.Client` 项目, 857

二进制字面量, 78

`AutoLot.Dal`, 991–992, 1051

`BinaryOp` 类, 469

`AutoLot.Dal` 内部机制, 1053

`BinaryOp` 类类型, 470

`AutoLot.Dal.Tests`, 1053

`BinaryOp` 委托类型, 472

AutoLot 数据访问层, 1051

`BinaryReaders`, 772–773

## C

二进制资源

`CarName` 值, 637

配置, 1235

`Car` 对象, 639

嵌入资源, 1237

Car 仓库, 1039–1040

事件处理程序, 1234

接口, 1036

图标/图像文件, 1234

`CarTests.cs` 类, 1072

图像文件, 1234

`CarViewModel` 类的创建, 836

加载事件图像, 1236–1237

级联删除

松散文件, 1235

可选关系, 883

`BinaryWriters`, 772–773

必需关系, 883–884

`Bind()` 方法, 640

`C# async`, 605–607

位运算, 150

捕获级联, 958

画笔/笔刷

捕获级联删除失败, 1095

代码配置, 1211–1212

捕获异常, 296, 297

派生类型, 1207

捕获系统异常, 997

`DrawingBrush` 和 `VisualBrush` 类, 1208

`C#` 特性, 684

绘制圆形, 1211

`C#` 客户端应用程序, 648–650

笔刷配置, 1212

`C# dynamic` 关键字

Visual Studio, 1210–1213

控制台应用程序项目, 702

Bug, 289

动态声明的数据, 704–705

批量复制

动态数据类型, 703

数据读取器, 852–856

局限性, 706–707

执行, 856–857

实际用途, 707

`SqlBulkCopy` 类, 852

之前的代码, 704

`BulkImport`, 852, 856

作用域, 706

`Bundle` 命令, 915

变更跟踪器, 910

`ChangeTracker` 事件, 1022–1023

`StateChanged` 事件, 871

`Tracked` 事件, 872

`C# 10`, 7

检查约束, 896–897

回调函数, 468

`Checked` 关键字, 92, 93

回调机制, 467

CIL 代码, 635

`CancellationToken`, 597–599, 617–620

`CILTypes.ilproj`, 724

`CancellationTokenSource` 对象, 597, 603

类定义, 216

取消 async/await 操作

类设计器工具箱, 42

同步调用, 619

类关系图查看器, 41

`WaitAsync()`, 619

类, 357

`CanSubmerge`, 788

系统类型的类层次结构, 71

`Car.Accelerate()` 方法, 300

经典继承, 439

`Car` 类, 663–665

经典多态, 207

`CarConfiguration` 类, 1004–1005

类库

*vs*. 控制台应用程序, 636

`CarData.json` 文件, 786

自定义命名空间, 625–631

`CarDelegate`, 475

类类型, 183–185, 726–727

`CarDriverConfiguration` 类, 1007–1008

`CarDriver` 实体

`ClearSampleData()` 方法, 930, 988

`ApplicationDbContext` 类, 1007

`ClientSetNull`, 883

`CarDriverConfiguration` 类, 1007–1008

`C# LINQ` 查询运算符

代码, 1007

使用可枚举类型计数, 537

`CarDriver` 仓库, 1038–1039

数据类型投影, 535–537

接口, 1036

非枚举计数, 538

`CarLibrary(-n)`, 643

数据分页, 533, 534 ( *另请参阅* 数据分页)

`CarLibrary(-o)`, 643

移除重复项, 543

`CarLibrary.dll`, 655, 663, 677, 680

反转结果集, 539

`CarLibrary.dll` 文件, 634

选择语法, 531, 532

`CarLibrary.il` 文件, 662

排序表达式, 539

`CarName` 属性, 638

数据子集, 532

`C# lock` 关键字, 584–586



# 索引

`delete car`按钮，1306

`Clone()`方法，348，349

`DeleteCar()`和`CanDeleteCar()`

`CloneMe()`方法，326

方法，1306

`Close()`，830

`Execute()`和`CanExecute()`类，1305

`CloseConnection()`，837

`MainWindow.xaml.cs`，1306

CLR 文件头，634–635

`CommandText`属性，832

代码库，684

`CommandType`枚举，832

Code First，910–911

`CommandType`属性，846

应用迁移，995–996

`CommandType.StoredProcedure`，846

`DbContext`设计时工厂，994

公共中间语言（CIL），3，647

开发，861

特性，715

迁移，994–995

优势，11

过程，994

分支操作码，738

代码标签，721

类类型，726–727

代码库，631

数据类型映射，730

`Collect()`方法，368

定义和实现接口，727–728

集合类

指令，715

`ArrayList`，390

枚举，728

定义，388

外部引用程序集，724–725

`System.Collections`命名空间，389

泛型，729

`System.Collections.Specialized`命名空间，390

`*.il`文件，730

集合初始化语法，405

交互，721–722

`Collection()`方法，1080

`Microsoft.NET.Sdk.il`项目，722–724

冒号，725

动机，713–714

逗号分隔的字符串，677

命名空间，726

命令行参数，58–60，642

操作码/CIL 助记符区别，716–717

命令行界面（CLI），643，1184

操作码，716，734

`add`命令，913–914

平台特定指令，11

`bundle`命令，915

角色，8，10，11

`list`命令，915

基于栈的本质，717–718

迁移命令，913

结构，728

`PostBuild`事件，695–696

类型成员，731–733

`remove`命令，915

单词，739

`script`命令，916

公共语言规范（CLS），3，5，17–19

命令对象，832–833

通用读取方法，1032

命令（WPF）

`CommonSnappableTypes`项目，697，699

`AddCarCommand`类

公共类型系统（CTS），3，5，714

添加文件，1303

类特征，14

`ChangeColorCommand`，1304

类类型，14

`MainWindow.xaml`，1304

数据类型，16，17

`MainWindow.xaml.cs`，1303

委托类型，16

`CanExecute()`方法，1299

枚举类型，15

`ChangeColor`命令

接口类型，14

`CanExecute()`方法，1300

结构类型，15

命令管理器，1300

类型成员，16

`MainWindow.xaml`，1301

编译器错误，68

`MainWindow.xaml.cs`，1300

计算列，896

测试应用程序，1301，1302

`Concat()`扩展方法，541，543

更新信息，1300

并发，572，966–968

`using`语句，1299

`AppDomain`，582

`CommandBase`类，1302

多线程应用程序，582

`ICommand`接口，1299

`MultiThreadedPrinting`，582

`RelayCommand`，1304

同步，584

基类创建，1305

并发检查，1093–1094，1096

创建，1305

并发令牌，895

■ 索引

条件编译器符号，805

面板控件，1141

条件运算符，108，109

属性，1141

`ConfigurationBuilder`，638

`ScrollViewer`类，1150–1151

配置文件

`StackPanel`控件，1145–1146

多个配置文件，639

按钮控件，1141

.NET 应用程序，637

垂直堆叠，1146

对象，639–642

Visual Studio，1151–1155

选项，642

`WrapPanel`，1143–1145

引用，637

控件无关事件，1160

`ConfigureAwait`，607–608

控制进程，561–562

`ConfigureConventions`，885，1024

控件模板/触发器框架

`ContentPresenter`类，1270

`Configure()`方法，900

`ControlTemplate`对象，1266

连接词，727

属性元素语法，1267

连接弹性，968–969

样式，1270–1271

连接字符串，829–831

`{TemplateBinding}`标记扩展

连接字符串构建器对象，831

扩展，1269–1270

控制台应用程序项目，676，771，829

模板，1267–1268

控制台应用程序，636

视觉提示，1268–1269

基于控制台的客户端应用程序，846–847

约定，903

`Console`类，52

EF Core，884

`Console.ReadLine()`，582

映射属性，884

常量字段数据，231，232

覆盖，885

常量内插字符串，232

`Count()`扩展方法，544

约束

`Count()`方法，942，1085

泛型类型参数，423

`Count`属性，390

运算符，425

C# `out`修饰符，134

构造函数链，191–193

`coverlet.collector`包，1052

构造函数参数，685

C++分析工具，633

构造函数，89，746，836

C#编程，730



# 索引

`custom`, `defining`, 187, 188

创建自定义异常（`Create custom exceptions`），997–998

`default`, `role`, 186

`CreateDbContext()`方法，866, 951, 952

表达式主体成员（`expression-bodied members`），188

`CreateMyAsm()`方法，742, 747

无参数，188

创建、读取、更新和删除（CRUD）

## 构造

### 功能

`foreach`循环，101

添加删除逻辑，841

`foreach`中的隐式类型

添加更新逻辑，841

构造，102

`Car`和`CarViewModel`类

`for`循环，101

创建，836

`while`和`do/while`，102

构造函数，836

## 容器，808

插入新记录，840–841

包含/委托编程，260–263

`InventoryDal`类，836

内容分发网络（CDN），1515

操作，921

## 内容布局

选择方法的添加，838–839

`Canvas`面板，1142–1143

`CreateSavePoint()`，868

`DockPanel`，1149–1150

`CreateThread()`，553

网格面板

### 以创建为中心的方法，744

列和行，1148

`CreditRiskConfiguration`类，1014

定义，1147

`CreditRisk`实体，1013–1014

`GridWithSplitter.xaml`文件，1148–1149

信用风险接口，1036

`SimpleGrid.xaml`文件，1147, 1148

`CreditRisk`仓库，1041–1042

分割器，1148–1149

`CreditRisks`，819

步骤，1146

`CreditRisks`关系，820–821

水平堆叠，1146

`CreditRisks`表，823, 849, 852

布局管理器/面板类型，1140

跨语言继承，651

■ 索引

跨域请求（CORS），1459

`CustomNamespaces.exe`，625

创建，1459

`CustomNamespaces.My3DShapes`，627, 728

HTTP 管道处理，1459

`CustomNamespaces.MyShapes`命名空间，627

`Program.cs`文件，1459

自定义静态属性，354

`CSharpCarClient`，649

### 自定义类型转换

`CSharpCarClient.exe`时钟，657

类类型，439, 440

`CSharpSnapIn`，702

显式转换，`Square`类型，443

`CSharpSnapIn.csproj`，696

隐式转换例程，443, 444

`CSharpSnapIn.dll`，700

数值转换，439

`CSharpSnapIn`项目，697–699

例程创建，440–442

当前程序集，725–726

自定义 XML 命名空间，684

自定义类库，625

### 自定义属性，682, 684, 687, 689–690, 694–695

## D

应用，687–688

命名属性语法，688

守护线程，581–582

自定义集合类，398

数据访问层（DAL），1273

### 自定义构造函数，153, 154, 187–189, 252

数据注解，885–890

自定义数据读取器，852–856

### 数据库命令

`CustomerConfiguration`类，1011

删除，917

`Customer`实体，1010–1011

更新，917

`CustomerOrderView`，1018

数据库优先，910–911

`CustomerOrderViewModel`，1025

数据库函数映射，969–971

`ApplicationDbContext`类，1020

数据库生成的值，964–966

`INonPersisted`接口，1020

数据库管理系统（DBMS），798

`CustomerOrderViewModelConfiguration`类，1020

数据库事务，847–849

`CustomerOrderViewModel`仓库，1041

数据库视图，992

`CustomerOrderViewModel`仓库接口，1036

### 数据绑定模型

`Customer`仓库，1041

`ConfigureGrid()`方法，1186

接口，1037

控件属性，1179

`Customers`表，818, 822

`ConvertBack()`方法，1182

`DataContext`属性，1180–1181

`DataGrid`控件，1184–1186

### 自定义泛型方法，416–419

格式化数据，1181

### 自定义泛型结构和类

`GetConfigurationAndContext()`方法，1185

默认字面量表达式，422

`IValueConverter`接口，1182–1183

默认值表达式，420, 421

`labelSBThumb`，1180

模式匹配，422

`MainWindow.xaml.cs`，1185

自定义接口，319

NuGet 包，1184

### 自定义元数据查看器

`ScrollBar`值，1181

显示各种统计信息，672

`SetBindings()`方法，1183–1184

字段和属性，671

工具箱和属性编辑器，1179

泛型类型，674

### 数据初始化

实现的接口，671

加载示例数据，1049–1050

反射方法，670–671

创建示例数据，1047–1049

静态类型，674

顶层语句，672–674

### 数据并行，592–596

`DataParallelismWithForEach.csproj`文件，593

### 自定义命名空间

`DataProviderEnum`，827

别名，628

`DataProviderEnum.cs`，824

C# 编译器，626

### 数据提供程序

完全限定名，627–628

ADO.NET，799

嵌套命名空间，629–630

DBMS，798

C# 10 之前的命名空间语法，626

命名空间，798

项目文件，630–631

使用接口，804–807

类型，625

数据读取器对象，834–835

Visual Studio 2022，630



# 索引

## D

- 数据读取器，833–834
- `DataTable` 对象，431
- 发送对象状态通知
- 数据类型类层次结构，71, 72
- 方法组转换语法，481, 482
- 数据类型转换，90
- 多播，478, 479
- `DateTime` 类型，75
- 移除目标，480, 481
- `DbCommand` 类型，832–833
- `System.Delegate` 基类，470, 472
- `DbConnection` 基类，830
- `System.MulticastDelegate` 类，470, 472
- `DbContext`，1022–1023
- 委托，261
- 类，864–865
- `Delete()` 方法，753
- 命令，918–920
- `DeleteBehavior` 枚举，882
- 配置，865
- `DeleteCar()` 方法，843
- 派生，865
- 删除，841
- 设计时，866–868
- 非追踪实体，1095
- 优化命令，919–920
- 追踪记录，1094–1095
- 重置，872
- 依赖注入 (DI)
- 应用程序服务，1368–1369
- `DbContext` 类，1367
- `DbContextDesignTimeServices`，987
- 层次结构，1369
- `DbContext` 实例，1055
- 注入方法，1369–1370
- `DbContext.OnModelCreating()` 方法，890
- 生命周期选项，1365
- `Program.cs` 文件，1370–1371
- `DbContextOptions`，865, 1029
- 共享数据服务，1371
- `DbContextOptionsBuilder`，866
- API 实现，1374–1375
- `DbDataReader`，833
- `AutoLot.Dal` 实现，1372–1374
- `DbParameter` 类型，842
- 数据服务集合，1375–1376
- `DbProviderFactory` 派生类型，824
- 接口，1372
- `DbSet<T>`，869–870, 1087
- `WebApplication` 对象，1366
- `DbUpdateConcurrencyException`，967
- Web 应用程序，1366–1367
- 调试 (ASP.NET)
- 附加进程，1326
- 特性，1325
- 运行进程，1326–1327
- VS Code，1326
- 调试 LINQ 表达式，522
- `DeclareImplicitNumerics`，97
- `DeclareImplicitVars()` 方法，97
- `Deconstruct()` 方法，239, 243, 260
- 解构，177–179
- `Default` 字面量，69
- 默认访问修饰符，208
- 默认应用程序域，564–565
- 默认构造函数，70, 186
- `DefaultDeclarations()`，69
- `DefaultIfEmpty()` 方法，522
- `DefaultInterpolatedStringHandler` 的构造函数，84
- 默认值，892–895
- 延迟执行，521
- `DefineDefaultConstructor()` 方法，746
- 委托类型，467
- `Delegate.Combine()` 方法，488
- `Delegate.Remove()`，480
- 委托类型
- `BinaryOp` 委托类型，472–474
- 在 C# 中，468–470
- 对象，474
- `Dictionary` 初始化，413
- `Dictionary<TKey,TValue>` 类型，413, 414
- 数字分隔符，77
- 指令，715
- `Directory.GetLogicalDrives()`，758
- `DirectoryInfo`，753–754
- 枚举文件，755–756
- 功能，753
- 静态方法，754
- 子目录，756–757
- 类型，754, 757–758
- `DirectoryInfo.CreateSubdirectory()` 方法，756
- 直接引用，650
- 弃元
- 匿名方法，497
- Lambda 表达式，504
- `switch` 语句，281
- `DisplayCompanyData()` 方法，700
- 显示名称，678
- `DisplayStats()` 方法，223, 265
- `DisplayTypes()`，676
- 可释放对象，373–377
- `Dispose()` 方法，374–376, 378
- `Distinct()` 扩展方法，543
- `DoBulkCopy()`，857
- Docker 容器，810–811
- Docker Desktop，807–809
- 文档化
- 程序集，665
- 引用的程序集，665
- 字符串，666
- 文档类型定义 (DTD)，781
- `DoIt()` 方法，700

## E

- 即时加载，945–947
- EF Core 命令选项，912
- EF Core 迁移，991
- EF Core 工具命令，912
- `EF.Functions`，971–973
- EF 迁移
- 应用迁移，1027
- 创建和更新迁移，1027
- `MigrationHelpers` 类，1025–1026
- `ElementAt()` 扩展方法，128
- `Employee` 类类型，214
- `EmpTypeEnum` 枚举，145
- `EnableRetryOnFailure()`，968
- 封装，204
- 属性，212–215
- 只读属性，217
- 传统的访问器和修改器，210–212
- 只写属性，218
- `EngineStateEnum`，643
- `EngineStateEnum` 枚举，662–663
- `EnsureAutoLotDatabaseTestFixture` 类，1058
- `EnterLogData()` 方法，144
- 实体
- `AutoLot.Models` 项目，998



`dotnet-ef` 全局 CLI 工具，911

`BaseEntity` 类，998

`dotnet publish`，655

`CarDriver` 实体，1007–1008

`DownloadStringAsync()`，600

约定，884–885

`DoWorkAsync()` 方法，606, 608

`CreditRisk` 实体，1013–1014

`DoWork()` 方法，605, 608, 614

customer 实体，1010–1011

`Draw()` 方法，207, 271, 338

数据库列，872

`DriveInfo`

driver 实体，1006–1008

类类型，758–759

框架，885–890

`DriverConfiguration` 类

`Inventory` 表，999–1005

driver 实体，1006–1008

松散耦合，872

`Driver` 仓库，1042

`Makes` 表，1011–1013

`DropCommand`，917

`Orders` 表，1015–1018

`dumpbin.exe`，634

拥有的，999

`Dynamic` 程序集

属性，872

构造函数，746

radio 实体，1008–1009

发出，742–745

实体数据模型 (EDM)，872

`ModuleBuilder` TypeC，744–745

实体设计器，861

模块集，744

`EntityFrameworkCode`，678

.NET 编程，739

Entity Framework (EF)

编程任务，740

ADO.NET 基础架构，862

`SayHello()` 方法，747

注解，885–890

`System.Reflection.Emit.ILGenerator`，741

语句批处理，973–974

`System.Reflection.Emit` 命名空间，740–741

`ChangeTracker`，870–872

动态语言运行时 (DLR)，661

清除示例数据，930

编译时错误，707

CLI，911 ( *另请参阅* 命令行

表达式树，708–709

接口 (CLI))

动态加载

`DbContext` 类，864–866

控制台应用程序项目，677

`DbSet<T>` 类，869–870

辅助方法，676

删除记录，956–958

■ 索引

Entity Framework (EF) ( *续*.)

`HelpLink` 属性，299

实体，861, 872

`StackTrace` 属性，299

Fluent API，890–903

`TargetSite` 属性，298

函数，971–973

抛出，295, 296

全局查询过滤器，958–960

`ExecuteBulkImport` 方法，856, 857

导航属性，875–884

`ExecuteInASharedTransaction()` 方法，1058

.NET 6 Framework，861

`ExecuteInATransaction()` 方法，1057

`OnModelCreating` 方法，867

`ExecuteNonQuery()` 方法，835, 851

ORM，862

`ExecutePatternMatchingSwitch()`，113

拥有的实体类型，903–906

`ExecuteReader()` 方法，833, 835

查询执行，909–910

显式转换，91, 277

查询数据，931–945

显式转换，443

查询相关数据，945–954

显式加载，949–951, 961–962

查询临时表，984–986

表达式主体成员，129, 505, 506

查询类型，906–908

表达式主体成员风格，188

保存更改，867–869

表达式树，708–709

保存/已保存更改事件，869

可扩展应用程序，700–702

影子属性，977–979

CLI，694 ( *另请参阅* 命令行

SQL Server 临时表，979

接口 (CLI))

临时表，979–982

`CommonSnappableTypes`，699

跟踪 *与* 非跟踪查询，910

C# 插件，699

更新记录，954–956

多项目 ExtendableApp 解决方案，695

值转换器，974–977

`VBSnapIn` 项目，700

实体导航属性，945

Visual Studio，696–698

实体特定的仓库接口，1035

扩展属性模式，221

实体特定的仓库，1038

可扩展应用程序标记

`EntityState`，922, 954, 956

语言 (XAML)，1099

`EntityStateChangedEventArgs`，871

附加属性，1116

`EntityTypeConfiguration`，1002

特性，1115

`Entry()` 方法，949, 1080

类/成员变量，1114

枚举，15, 145, 728–729

元素，1115

`EnumModsForPid()` 方法，559

Kaxaml，1110–1112

枚举类型

关键字，1113

标志和位运算，150

标记扩展，1117–1119

名称-值对，148, 149

属性-元素语法，1116

存储控制，146

类型转换器，1115

`System.Enum` 类型，147

XML 命名空间，1112–1114

变量声明，146, 147

可扩展标记语言 (XML)，776, 779–780

`Environment` 类，61

扩展方法

临时段，365

定义，445, 446

`Equals()` 方法，86, 286, 287

支持 `GetEnumerator`，449, 450

转义字符，81, 82

导入，447

事件处理程序，注册，490, 491

接口，447, 448

事件，#, C

调用，446

自定义事件参数，491–493

`ExternalAssemblyReflector`，677

泛型 `EventHandler<T>` 委托，493, 494

外部引用的程序集，724–725

传入，489, 490

关键字，486, 488

� �

**F**

使用 Visual Studio 注册，490, 491

幕后，488

事实测试方法，1054

`ExceptBy()` 扩展方法，541

`FieldInfo` 数组，671

`Except()` 扩展方法，539



# 字段初始化器，154

# 异常，289，290

# 以文件为中心的成员，764–765

# 捕获，296，297

# FileInfo，753–754，759

# 数据属性，300，301

# FileInfo.AppendText() 方法，763

# FileInfo.Create() 方法，760

# FromSqlInterpolated() 方法，908，982，1062

# FileInfo.CreateText() 方法，763

# FromSqlRaw()，908，962，982，1062

# FileInfo.Open() 方法，761–762

# FromSqlRawInterpolated()，962

# FileInfo.OpenRead() 方法，762

# 完全限定名称，627–628

# FileInfo.OpenText() 方法，763

# 函数，128，971–973

# FileInfo.OpenWrite() 方法，762，773

# FunWithConfiguration，637

# FileMode 枚举，761

# FunWithCSharpAsync，605

# 文件，774–776

# FunWithMethodOverloading，142

# 文件范围命名空间，24

# FunWithProbingPaths，659

# FileStreams，766–767

# FileSystemInfo，754，759

# FileSystemWatcher 类型，774

# File 类型

# 以文件为中心的成员，764–765

# 功能，764

# FillTheseValues() 方法，134

# GC.Collect() 方法，368

# 筛选器，948

# 通用数据保护条例 (GDPR)，1549

# 筛选相关数据，1079–1080

# Cookie 政策支持，1549

# 筛选记录，932–934，1063–1067，1082

# 授予/撤销同意，1551–1552

# FinalizableDisposableClass，378

# 分部视图，1550–1551

# 可终结对象，构建

# 过程，373

# System.Object.Finalize()，371，372

# 终结队列，373

# Finalize() 方法，371，373，378

# Find() 方法，941

# FindTenMostCommon() 方法，601

# First()，937–939，1069

# 泛型集合，388

# FirstOrDefault()，937–939，1069，1070

# 泛型 CollectionsT，398，399

# 灵活查询，909

# 泛型委托类型，482–485

# Fluent API，903

# 泛型 EventHandler<T> 委托，493，494

# 检查约束，896–897

# 泛型接口，402，403

# 类和属性映射，890

# 泛型，387

# 泛型类型参数

# 类/结构体，400，402

# 默认值，892–895

# 泛型接口，402，403

# 排除实体，900

# 泛型成员，402

# 字段大小，891

# 泛型类型，674

# 索引，890–891

# GetAllInventory() 方法，838

# 键，890–891

# GetAllTracks() 方法，381，382

# 多对多关系，898–900

# GetAssemblies() 方法，565

# 可为空性，891

# GetBook() 方法，599

# 一对多关系，897–898

# GetBookAsync()，621

# 一对一关系，898

# GetCar() 方法，842–843

# SQL Server 稀疏列，895

# getdate() 方法，892

# foreach 循环，101

# GetEnumerator() 方法，340–342，449，450

# 前台线程，581–582

# GetFiles() 方法，756

# ForeignKey，887

# GetHashCode()，286

# 外键值，876

# GetInterfaces()，671

# 规范化释放模式，378–380

# GetMsg()，742

# 四部分数值版本号，632

# GetParameters() 方法，675

# 框架程序集

# 显示名称，677

# GetPetName() 存储过程，821

# LINQ 查询，678

# GetSchemaTable() 方法，854

# 版本号，678

# GetSection() 方法，640

# 框架依赖应用程序，656

# GetStringArray() 方法，124

# GetStringBuilder() 方法，771

# GetStringSubset()，526

# DisplayForModel() 帮助器，1524

# GetType()，669

# EditorFor() 和 EditorForModel() 帮助器

# 函数，1525

# GetValue() 方法，638，640，853

# 超文本传输协议 (HTTP)

# GiveBonus() 方法，220，264

# AutoLot API 服务

# GivePromotion() 方法，277，279，280

# ApiServiceSettings 节，1382

# 全局程序集缓存 (GAC)，24，658

# ApiServiceSettings.cs，1383

# global.json 文件，723

# ApiServiceWrapperBase，1384

# 全局查询筛选器，958–960

# ApiWrapper 目录，1388

# 禁用，1072

# 应用程序配置，1382

# 显式加载，961–962

# 构造函数，1385

# 导航属性，960–961，1073–1074

# Delete 辅助方法，1386，1388

# 查询筛选器，1073–1074

# 泛型基类，1383

# GlobalUsings.cs 文件，877，1021，1044

# Get 调用，1386

# GlobalUsings 文件，996–997，1053

# IApiServiceWrapper.cs，1384

# 全局 using 语句，22，23

# Interfaces 目录，1388

# gothicBands 数组，127

# Post 和 Put 辅助方法，1385，1387

# 图形渲染服务

# 客户端工厂

# 方面，1198

# AutoLot API 服务包装器，1381–1390

# 画笔/钢笔，1207–1212

# CreateClient() 方法，1379

# 绘图/几何图形，1220

# 派生类型，1220



机制，1379

`DrawingBrush`，1221–1222

命名客户端，1380

`paint/DrawingBrush`，1221

类型化客户端，1380–1381

`DrawingImage` 类型，1222

数据服务，1389

形状，1199–1207

`ApiDataServiceBase` 类，1389

即时模式，1197

`CarApiDataService` 和 `MakeApiDataService` 类，1390

保留模式图形，1197

`GetAllByMakeIdIdAsync()` 方法，1390

形状、绘图和视觉对象，1197

变换，1212–1219

`ServiceWrapper`，1390

基于矢量的图像，1222–1225

轻量级/模块化，1391

视觉层，1225

基类/派生子类，1225

**I**

`DrawingVisual` 类，1226, 1227

`FrameworkElement`，1230

`IAsyncEnumerable`，792

`HitTest()` 方法，1230

`IBaseRepo` 接口，1030–1031

命中测试操作，1230–1231

`IBaseViewRepo` 接口，1028

内存位图，1227

`ICarDriverRepo.cs` 接口，1036

布局管理器，1228–1230

`ICloneable` 接口，345–350

`IComparable` 接口，437

**H**

`Car` 类型，352

自定义属性和排序类型，354

处理数据库生成的值，964–966

多重排序顺序，353, 354

`HasComputedColumnSql()`，896

返回值，352

`HasDefaultValueSql()` 方法，892

`IConfiguration`，638

`HasKey()` 方法，890

`ICreditRiskRepo.cs`，1036

`HelloClass` 类型，745

`IDataAdapter`，803

`HelloWorld` 类，742

`IDataParameter`，802

辅助函数，72

`IDataReader`，803–804, 852

辅助方法，1034

`IDataRecord`，803–804

`HelpLink` 属性，299

`IDbCommand` 接口，801–802

历史表交互，983–984

`IDbConnection` 接口，801

`HorseAndBuggy` 类型，684

`IDbDataAdapter`，803

超文本标记语言 (HTML)

`IDbDataParameter`，802

标记帮助程序

`IDbTransaction`，849

`DisplayFor()` 帮助程序，1524

`IDbTransaction` 接口，801

■ 索引

标识列，925–927

`RadioButton` 类，1171

`IDisposable` 接口，373, 374, 837, 1056

`RadioButtonClicked()`，1175

`IDriverRepo.cs` 接口，1037

保存/加载/清除数据，1178–1179

`IEntityTypeConfiguration` 类，900–903

保存/加载/删除按钮，1172

`IEntityTypeConfiguration<T>`，991, 1004

`TabItem`/`StackPanel` 标签，1171

`IEnumerable` 和 `IEnumerator` 接口

`ToolBar` 控件，1171

类，340

工具箱，1173

使用 `yield` 关键字的迭代器方法，342–344

内存数据，709

命名迭代器，344, 345

内部异常，310, 311

`IEnumerable<T>`，592, 595

`INonPersisted` 接口，1020

`IEnumerator` 类型，341

`INotifyPropertyChanged` 模式，873

`if/else` 语句，104

输入和输出 (I/O) 服务，751–752

`IfElsePatternMatching` 方法，106

`InsertAuto()` 方法，840, 841, 844–845

带模式匹配的 `if/else`，106

`InsertCar()` 方法，840

`IgnoreQueryFilters()`，1073, 1082

插入新记录，840–841

`ILASM.EXE`，722

安装，.NET 6

`ILDasm.exe`，667, 714

CLI SDK 选项，28

`ILGenerator`，741

SDK，29

`IMakeRepo.cs` 接口，1037

检查更新，29

不可变记录结构，242

版本编号方案，27

不可变记录类型，237, 238

实例级成员，574–575

隐式转换，276

集成开发环境 (IDE)，9

隐式转换例程，443, 444

集成测试类，1059–1062

隐式类型化局部数组，121

集成测试帮助程序，1055–1056

隐式类型化局部变量

`IntelliSense`，491

数值隐式，97

接口

限制，98, 99

默认实现，324, 325

强类型数据，99

显式实现，331–334

实用性，100

实现，320–322

隐式类型化局部变量，96

作为参数，326–328

`In` 修饰符，136, 137

作为返回值，328

`IMyDataReader`，852

静态构造函数和成员，325

`IMyDataReader.cs`，852

Visual Studio/Visual Studio Code，330

`Include()` 方法，946, 1074

`InterfaceExtensions`，448

索引器方法

接口层次结构设计

使用字符串值的数据，429

默认实现，335, 337

定义，428

接口类型，337, 338

接口类型，定义，432

接口引用

多个维度，431, 432

`is` 关键字，324

重载，430

`as` 关键字，323

索引运算符，427

接口，804–807

继承，205, 206

接口类型

基类构造函数，252–254

*对比* 抽象基类，316–318

多个基类，248

数组，328, 330

现有类的父类，246–248

`Interlocked.Increment()` 方法，587

protected 关键字，254

中间语言 (IL)，8



# 索引

## K

`Kaxaml`, 1110–1112  
`Kill()`方法, 561

## L

Lambda 表达式, 467  
`CarEvents`, 重构, 505  
discards, 504  
`FindAll()`方法, 500  
表达式体成员, 505, 506  
多个（或零个）参数, 502, 503  
处理参数, 501, 502  
静态, 504  

`LambdaExpressionSyntax()`方法, 501  
语言集成查询（LINQ）, 6  
聚合操作, 544  
核心 LINQ 程序集, 514  
数据, 513  
表达式是强类型的, 514  
扩展方法, 520  
立即执行, 523, 524  
隐式类型局部变量, 519, 520  
构建查询表达式  
可枚举类型与匿名方法, 547, 548  
可枚举类型与 Lambda 表达式, 546, 547  
可枚举类型与原始委托, 548, 549  
查询运算符, 530, 545  
维恩图工具, 539–542  

语言特定库, 20  
`Last()`, 939, 1070  
`LastOrDefault()`, 939, 1070  
后期绑定, 694–695  
硬编码编译时知识, 679  
调用方法, 681–682  
`System.Activator`类, 679–681  

`LateBindingWithDynamic`项目, 710  
后期绑定调用  
利用, 710–711  
类型, 709  

后期绑定方法, 661  
懒加载, 951–954  
懒对象实例化, 380–383  
LINQ API, 514  
LINQ 查询, 962–963  

LINQ 查询到集合对象  
`AutoLot.Mvc`和`AutoLot.Web`项目, 1396  
访问包含的子对象, 528  
使用`OfType<T>()`过滤数据, 529  
非泛型集合, 528, 529  
配置, 1396–1398  
测试驱动框架, 1405  

LINQ 查询到原始数组  
延迟执行, 521  
查询表达式, 516  
`ReflectOverQueryResults()`, 517, 518  
结果, 525, 526  

LINQ 查询, 670, 909, 959, 1076  
LINQ 特定编程结构  
匿名类型, 513  
扩展方法, 512  
局部变量的隐式类型, 510  
Lambda 表达式, 511, 512  
对象和集合初始化语法, 511  

`List`命令, 915  
`ListFields()`, 671  
`ListInterfaces()`, 671  
逻辑运算符, 109  
长期支持（LTS）版本, 4  

## M

`Main()`方法, 51–54, 83, 552, 650, 720, 730  
主表, 983–984  
`MakeConfiguration`类, 1012  
`Make`实体, 1011–1013  
`MakeNavigation`属性, 1074  
`Make`仓库, 1043  
`Makes`表, 818, 821  
`MakeTests.cs`类, 1079  
托管堆, 357, 358, 363  
托管代码与非托管代码, 7  
清单部分, 635, 645–647



`List<T>` 类，406–408

多对多查询，949

`ListMethods()`，674，675

多对多记录，928–929

`listOfHandlers` 成员变量，486

多对多关系，880，898–900

`Load()` 方法，1080

映射的数据库函数，1022

加载上下文，566–569

映射，737

已加载的 .NET Core 程序集，565–566

`MathLibrary.csproj` 文件，710

`LoadExternalModule()` 方法，700

`.maxstack` 指令，736

`LoadFrom` 方法，677

成员参数，733

加载相关数据

数值数据类型的成员，72

实体，1074

`System.Boolean` 的成员，73

显式加载，1080–1082

`System.Char` 的成员，73

筛选，1079–1080

`MemberwiseClone()`，349

生成的查询，1075

`MemoryMappedFile` 类，551

下一个测试，1074

元数据，635，647

拆分查询，1076–1079

程序集，665

更新后的测试，1075

`Car` 类，663–665

加载特定操作码，735

描述，661

`LocalDb`，811–812

文档化，665–666

局部函数，129，130，615

`EngineStateEnum` 枚举，662–663

`LocalNullableVariables()` 方法，166

详细模式，662

`LocalVarDeclarations()`，69

方法组转换，481

局部变量

方法组转换语法，490

声明，736–737

`MethodInfo` 类，709

映射参数，737

`MethodInfo.Name` 属性，670

日志记录方法

方法重载，141–143

AutoLot 框架

方法重写，264–266

`AppLogging` 类，1400–1402

方法参数，674–676

配置，1402

检查参数是否为空，144

`IApplogging<T>` 接口，1398–1399

引用类型的默认行为，133

数据服务

值类型的默认行为，132

基类，1403

丢弃 out 参数，135

实体，1404

`in` 修饰符，131，136，137

`LoggerExtensions` 类，1391

命名参数，139，140

Serilog

可选参数，138，139

`AppLoggingSettings`，1393–1397

`out` 修饰符，133，134

■ 索引

方法参数（续）

命令行，1556

`params` 修饰符，137

Visual Studio，1555，1556

`ref` 修饰符，135，136

捆绑，1489

`MethodReturningVoidAsync()` 方法，609

`CarsController`

`MethodWithProblems()`，615

构造函数，1500

`Microsoft.Data.SqlClient` 包，824，829

`GetLookupValuesAsync()` 方法，1501

`Microsoft.EntityFrameworkCore` 包，659，

源代码，1501

863，991

汽车视图

`Microsoft.EntityFrameworkCore.Design` 包，

分部视图，1525–1526

863，991，1052

`ByMake` 视图，1527

`Microsoft.EntityFrameworkCore.Proxies`

`Create` 视图，1529

包，951

删除表单，1533–1534

`Microsoft.EntityFrameworkCore.SqlServer`

`Details.cshtml`，1528，1529

包，863，991

编辑选项，1531

`Microsoft.Extensions.Configuration.Json`，824

库存页面，1527

`Microsoft.NET.Sdk.il` 项目，722–724

索引视图，1527

`Microsoft.NET.Test.Sdk`，1052

创建视图，1529

`Microsoft.VisualStudio.Threading.Analyzers`

客户端库，1485

包，613

`AutoLot.Mvc`，1485

迁移，994–995

命令行，1486

应用，1027

`libman.json` 文件，1485–1488

创建，1027

.NET 全局工具，1485

文件，900

Visual Studio，1485

处理，1044–1047

控制器，1314

更新，1027

`BaseCrudController`，1493

`MigrationHelpers` 类，1025–1026

`BindProperty` 属性，1499–1500

迁移命令，913

`CreateAsync` 操作方法，1495–1496

混合客户端-服务器评估，909

`DeleteAsync` 过程，1497–1499

模型绑定

`DetailsAsync()` 方法，1494

绑定源，1349–1350

`EditAsync` 操作方法，1496–1497

显式模型，1345–1346

`HomeController`，1492

处理属性，1347–1348

`IndexAsync()` 方法，1494

隐式模型，1345

`MapControllers()` 方法，1491

`ModelState` 字典

错误消息，1469

`BadRequestObject`，1344

GDPR，1549（另请参阅通用数据保护条例 (GDPR)）

`Clear()` 方法，1344

定义，1344

HTML 帮助器，1523–1525

错误，1344

JavaScript 和 CSS 文件，1488

`OnPostAsync()` 方法，1345

布局

过度发布，1348–1349

Razor 代码，1478

属性，1347

节实现，1479

`TryUpdateModelAsync()` 方法，1348

规范，1479

模型-视图-控制器 (MVC)，1467

压缩过程，1489

管理区域，1553–1555

分部布局文件，1480

区域控制器

头部部分，1480

控制器，1502

JavaScript 文件，1481

目录，1502

菜单部分，1481

`IndexAsync()` 操作方法，1503

分部视图，1480

`MakesController`，1503–1504

Razor 视图引擎/语法，1470–1473



# 路由，1502

# 发送数据

# ViewImports.cshtml 和 ViewStart.cshtml

# GlobalUsings.cs 文件，1482

# 文件，1504

# 注入数据，1484

# ASP.NET Core，1314

# 强类型视图/视图模型，1482–1483

# AutoLot.Mvc 和 AutoLot.Api

# ViewBag、ViewData 和 TempData 对象，

# 服务，1555–1556

# 1483–1484

# ■ 索引

## 标记帮助程序

### 目录，1473

### 定位点帮助程序，1509

### DisplayTemplates 文件夹，1474–1476

### 汽车创建，1508–1509

### EditorTemplates 文件夹，1476–1477

### 属性，1504–1507

### 共享，1474

### 基类，1518–1519

### Web 应用程序，1329

### BuildContent() 方法，1519, 1520

### WebOptimizer 解决方案，1489

### 自定义信息，1523

### 配置，1489–1491

### 启用选项，1507

### ViewImports.cshtml，1491

### 环境，1513

## 模型-视图-视图模型 (MVVM)

### 表单操作，1509

### 贫血模型/贫血视图模型，1274

### `<form>` 标签，1507

### AutoLot.Dal，1309

### 基础，1518

## 迁移代码/数据

### 控制标记，1308

### HTML 帮助程序，1504–1507

### MainWindow.xaml.cs，1307–1308

### HTML5 类型属性，1510

### 命名空间，1307

### 图像，1517

### 视图模型实现，1309

### 输入帮助程序，1510–1511

### 模型，1273

### ItemCreateTagHelper.cs，1522

### 可观察模式，1273

### ItemDeleteTagHelper.cs，1520

### 视图模型，1274

### ItemDetailsTagHelper.cs，1519–1520

### 视图，1274

### ItemEditTagHelper.cs，1521–1523

### 链接，1514–1516

### 模块，558–560, 635

### Process() 方法，1519

### 模块集，744

### Program.cs，1518

### Monitor.Enter() 方法，586

### 脚本标签，1516–1517

### Motorcycle 类，189

### 选择标签，1511

### MSBuild，825

### 文本区域，1511

### [mscorlib]System.Collections.ArrayList，733

### 验证消息/摘要，1512

### 多播，478, 479

### 验证属性

### 多维数组，122, 123

### 操作方法，1539

### 多个 await，611–613

### 客户端验证，1544

### MultipleAwaitsTake2Async()，612

### 数据注解/验证属性，1537

### 多个配置文件，639

### 错误格式化，1545–1546

### 多个异常处理

### GreaterThanZero() 方法，1547

### catch 语句，309

### JavaScript 文件，1549

### 异常过滤器，312

### 菜单项，1539

### finally 块，311, 312

### MustBeGreaterThanZeroAttribute，

### 内部异常，310, 311

### 1540–1541, 1546–1547

### 重新抛出异常，309

### MustNotBeGreaterThanAttribute，

### 多重继承，248

### 1542–1544, 1547–1548

### 多条记录，1089–1090

### 服务器端验证，1539

### 多项目可扩展应用

### ViewModels 文件夹，1537

### 解决方案，695

### ViewsHome 文件夹，1538

### 多线程打印，582

### 视图组件，1533

### 多线程进程，553

### Invoke()/InvokeAsync() 方法，1534

### MusicMediaEnum 枚举，643

### 调用方法，1536

### 可变记录结构，241

### 菜单项，1536

### 可变记录类型，239

### 分部视图，1535

### 修改器方法，215

### 服务器端代码，1534–1535

### MyBaseClass，726

### 视图模型，1313

### MyConnectionFactory，805

### ViewResult 和操作方法，1467–1470

### MyDerivedClass，727

### 视图，1314, 1473

### MyEBookReader，599

### Cars 目录，1475

### MyEventHandler()，494

### Color 属性值，1476

### MyExtendableApp，697

### CSS 隔离，1477–1478

### MyTypeViewer，670

# ■ 索引

# **N**

### 类型元数据，648

### Visual Basic 客户端应用程序，650–651

### 名称冲突解决

### 别名，628

### .NET 控制台应用程序，625

### 完全限定名称，627–628

### .NET Core 应用程序，1314–1315

### 命名参数，139, 140

### 使用 Visual Studio 的 .NET Core 应用程序

### 命名迭代器，344, 345

### Visual Studio 2022 (Windows)

### Name 属性，216, 576

### C# 10 功能，37

### 命名属性语法，688

### 安装，30, 31

### 命名空间，20–23, 726

### 新项目对话框和 C# 代码

### 名称-值对，639, 731

### 编辑器，32–34

### NarrowingAttempt() 方法，92

### 运行和调试，37

### 收缩操作，91

### 解决方案资源管理器，38

### 导航属性，951, 1073–1074

### 目标 .NET Core 框架，35, 36

### 注解，890

### 可视化类图工具，39–44

### 级联删除，882–884

### .NET (Core) 类库，636

### Collection() 方法，949

### .NET Core 文档，47

### 定义，875

### .NET Core 平台

### 外键值，876

### 类库，553

### 全局查询过滤器，960–961

### 控制进程，561–562

### 多对多关系，880–882

### 方法，555

### 一对多关系，876–878

### 模块集，558–560

### 一对一关系，878–880

### 操作系统谓词，562–563

### 使用的术语，876

### 以进程为中心的类型，553

### 嵌套命名空间，629–630

### 进程的线程集，557–558

### 属性，554



# 嵌套面板/窗口框架

正在运行的进程，555–556

`DockPanel` 元素，1156

特定进程的调查，556

菜单系统，1156–1157

启动和停止进程，560–561

`MouseEnter`、`MouseLeave` 和 `MouseExit`

NET 数据提供程序工厂模式

处理程序，1159

完整示例，824–828

可为空引用类型，1155

缺点，828

拼写检查器实现，1160

# .NET 异常处理

拼写检查功能，1155

构建块，291

状态栏，1155

`System.Exception` 基类，291, 292

`StatusBar` 控件，1158

.NET/.NET Core 平台，571

工具栏，1158

# .NET/.NET Core 平台

UI 设计，1158–1159

优势，4

可视化设计，1157

构建块，5

`Nested` 类型，209

生命周期，4

定义，261–263

.NET 运行时，19

# .NET 程序集

.NET Standard，6, 636

C++ 分析工具，633

.NET 类型元数据，12

CLR 文件头，634–635

`NewingDataTypes`，70

操作系统，633–634

`newobj` 指令，360

可选程序集资源，635

# 新记录插入

支持 .NET 的编程

语言，7

.NET 基类库，730

# .NET 类库

程序集，658–660

自动生成的文件，643

C# 客户端应用程序，648–650

CIL，647

跨语言继承，651

清单部分，645–647

项目文件，653

# 非泛型集合

`Generic Collections<T>`，398, 399

性能问题，392–395

类型安全问题，395–398

# 非跟踪实体

删除，957

# 通知系统 (WRF)

绑定系统，1275

数据绑定语句，1277

主从窗口，1276

通知，1282

可观察模型，1278–1282

`ObservableCollection<T>` 类，414–416

可观察模型和集合，1275–1277

###### 可观察模型

集合更改，1280

脏跟踪，1280, 1281

车辆数据，1278

`ObservableCollection<T>` 类，1280

`UpdateSourceTrigger` 值，1282

`INotifyPropertyChanged` 接口，1278

`nameof` 方法，1280

`OnPropertyChanged()` 辅助方法，1279

`PropertyChanged` 事件，1279

# 对象关系映射器 (ORM)

`Object` 类，282

# 对象序列化

`Obsolete` 特性，685–687

# 可为空引用类型

迁移注意事项，170

选择启用，168, 169

`Program.cs` 文件，169, 170

将警告视为错误，170

# 可为空类型

`Nullable` 数据类型，165

`Nullable` 变量类型，165

# 可为空值类型

`Null-coalescing assignment` 运算符，172

`Null-coalescing` 运算符，171

`Null conditional` 运算符，172, 173

# 数值转换

`Numerical format` 字符，65

# NuGet

包，654–655

打包程序集，653–654

`NuGet.Config` 文件，654

`NuGet` 包，742

# 对象代

`Object` 类，282

# 对象图

# 对象初始化

自定义构造函数，228, 229

初始化数据，230, 231

仅初始化设置器，227, 228

语法，226, 227, 405

# 对象生存期

`new` 的 CIL，359, 360

将对象引用设置为 `null`，361

# 对象/逻辑资源

应用程序级资源，1242

按钮控件，1237

`Cancel_OnClick()` 事件处理程序，1241

`DynamicResource` 标记扩展，1241

合并的资源字典，1243–1244

仅资源程序集，1244

资源属性，1238

# 一对多关系

# 一对一关系

`OnModelBuilding()` 方法，1005

`OnModelCreating` 方法，867

`OnModelCreating()` 方法，893, 900, 908, 1004

# 操作码

类别，734

特定于实现的 CIL，734

索引位置，738

迭代结构，738–739

局部变量，736–737

`.maxstack` 指令，736

主栈中心，735

# OpenAPI/Swagger 配置

`ConfigureSwaggerOptions` 类，1437–1439

文档选项，1445–1446

`GlobalUsings.cs` 文件，1430

`SwaggerDefaultValues` 操作，1437–1438

`SwaggerGen()` 调用，1439–1440

`swagger.json` 文件，1430

Swagger 设置，1434–1436

`UseSwaggerUI()` 调用，1440–1441

版本选择器，1442

查看结果，1441–1444

XML 文档文件，1430–1434, 1442

# OpenConnection()

`Open()` 方法，761, 830

# 操作系统

# 运算符约束

# 运算符重载

二元，433, 435

比较运算符，437, 438

相等性，437

`+=` 和 `-=`，435

一元，436

# 输出 (`-o`) 位置



# 索引

## O

`Optimize command`，919–920

`{StaticResource}` 标记扩展，1241

`Optional arguments`，138, 139

`window-wise resources`，1238–1240

`Optional relationship`，905

`Object-oriented programming (OOP)`，14

`OrderBy()`/`OrderByDescending()`，1067

`encapsulation`，204

`OrderConfiguration` 类，1016–1017

`inheritance`，205, 206

`Order repository`，1043

`polymorphism`，206, 207

`Order repository interface`，1037

`Orders table`，818–819, 823, 1015–1018

`operators and keywords`，457

`Outmodifier`，135

`sizeof` 关键字，465

`Outer variables`，495

`stackalloc` 关键字，463

`Overloading binary operators`，433, 435

`unsafe`（及安全）交换函数，462

`Overloading comparison operators`，437, 438

`unsafe` 关键字，459, 461

`Overloading equality operators`，437

`PointRef` 对象，464

`Overloading indexer methods`，430

`Point` 结构，435

`Overloading unary operators`，436

`Polymorphic interface`，206, 270–273, 316

`Overridden`，206

`Polymorphism`，206, 207

`Owned entity types`，903–906

`abstract classes`，268, 269

`Owned person entity`，999

`member shadowing`，274, 275

`overriding virtual members`，267

## P

`Packages`，654–656

`Pooled threads`，591–592

`Paging`，935–936

`Pop-centric opcodes`，735

`Paging data`

`PrintArray()` 方法，124

`chunks`，535

`PrintDataAndBeep()` 方法，448

`ranges`，534

`Printer` 类，577

`TakeWhile()` 方法，533

`Printer.PrintNumbers()`，581

`Panel layout`

`PrintMessage()` 方法，717

`content`，1140（*另请参阅* Content layouts）

`PrintNumbers()` 方法，578, 583, 590

`nest panels`，1155–1160

`PrintState()`，184

`Parallel` 类，599–602

`Priority` 属性，576–577

`ParallelEnumerable` 类，602

`PriorityQueue`，410

`Parallel.ForEach()`，617

`Private data`，210

`Parallel.ForEachAsync()` 方法，620–621

`Probing properties`，659

`Parallel.Invoke()` 方法，602

`ProcessBulkImport.cs`，856

`Parallel LINQ Queries (PLINQ)`

`Processes`

`AsParallel()`，603

`concurrency`，572

`cancelling`，603–605

`.NET Core`，551–561

`framework`，602

`.NET application domains`，563–566

`LINQ query`，602

`thread synchronization`，573

`Parameter arrays`，137

`Windows process`，553

`Parameterized queries`，842

`ProcessFileAsync()`，618

`ParameterizedThreadStart` 委托，579–580

`ProcessFiles()` 方法，595

`Parameter modifiers`，132

`Process.GetProcessById()` 方法，556

`ParseFromStrings()`，74

`Process.GetProcesses()` 方法，555

`ParseFromStringWithTryParse()`，74

`Process identifier (PID)`，551

`Partial classes`，234–235

`ProcessIntData()` 方法，604

`Pascal casing`，788–789

`ProcessManipulator.exe`，559

`Path.Combine` 方法，568

`Process.Start()` 方法，561, 562

`Path.VolumeSeparatorChar`，754

`ProcessStartInfo` 类，561–563

`Pattern matching`，106

`ProcessThreadCollection` 类，557

`property patterns`，219–221

`ProcessThread` 类型，558

`improvements`，107

`ProductInfo` 类，537

`switch statement`，114, 281

`Program.cs` 文件，649, 846, 851

`PersonCollection` 类，397, 428, 429

`Programmatic database`

`Picture Handler` 与 `async`/`await`，616

`clean`，1045–1047

`PLINQDataProcessingWithCancellation`，603

`create`，1045–1047

`Point` 类，347

`drop`，1045–1047

`PointDescription` 引用类型，347

`operations`，1044

`Pointer types`

`Projections`，963–964

`*` 和 `&` 运算符，461

`Project reference`，650

`field access`，463

`Properties`

`private` 和 `public` get/set 方法，218

## R

`Property()` 方法，891

`PropertyInfo` 值，854

`RadioConfiguration` 类，1009

`PropertyInfo.GetValue()` 方法，693

`Radio.cs`，879

`PropertyNamingPolicy`，789

`Radio entity`

`Protected members`，255

`ApplicationDbContext` 类，1009

`Pseudocode`，738

`RadioConfiguration` 类，1009

`Public access modifier`，184

`Radio repository`，1044

`Public data`，210

`interface`，1038

`Publickeytoken`，645, 724

`Raw SQL queries`，962–963

`PublicKeyToken=null`，678

`Razor page applications`，1355

`Public keyword`，152

`areas`

`Public read-write properties`，884

`make admin`，1598–1604

`Publishing console applications`

`menu item`，1604

`framework-dependent applications`，656

`rounting`，1598

`options`，656

`ViewImports`/`ViewStart`，1598

`self-contained deployments`，657

`cars pages`

`BasePageModel`，1583–1586

`DeleteOneAsync()` 方法，1586

## Q

`Query execution`，883, 909–910

`Query expressions`，514



# 查询筛选器，1073–1074，1081–1082

详情页面，1589–1590

## 查询数据

`GetOneAsync()` 方法，1584

聚合方法，942–943

索引页面，1586–1587

数据检索模式，944–945

页面视图，1589

筛选记录，932–934

分部视图，1587–1588

获取所有记录，931

创建页面，1590–1592

分页，935–936

`SaveOneAsync()` 方法，1584

检索单条记录，936

`SaveWithLookupAsync()` 方法，1585，1591，1593

排序记录，933–934

使用 first，937–939

使用 last，939

## 查询临时表 (T-SQL)，984–986

## 查询数据库

聚合方法，1084–1086

筛选记录，1063

获取所有记录，1063

全局查询筛选器，1072–1074

`LINQ` 语句，1062

加载相关数据，1074–1080

单条记录查询，1069–1072

`SQL` 查询，1083–1084

存储过程，1087

时态查询，1082

`Query()` 方法，1082

`QueryOverStrings()` 方法，517，518

`QueryOverStringsWithExtensionMethods()` 方法，518

`QueryStringsWithEnumerableAndLambdas()` 方法，546

`QueryStringsWithOperators()`，545

查询类型，906–908

`Queue<T>` 类，410

`Queue<T>` 类型，成员，409

## Razor 页面应用程序 (*续*)

异常筛选器，1456

`AddControllers()` 方法，1458

`CustomExceptionFilter`，1456–1458

测试，1458

`JSON` 响应，1408–1412

`Swagger/OpenAPI`，1430–1446

`Read()` 方法，853，1030

只读字段数据，232

只读属性，217

只读结构体，155

记录

并发检查，1093–1094

删除，1094–1096

多条记录，1089–1090

非跟踪实体，1092

对象图，1090–1091

单条记录，1088

排序，1067–1068

更新跟踪实体，1092

创建记录

实体，922

标识列，925–927

多对多表，928–929

多条记录，924–925

添加单条记录，922–925

记录结构体，241–243

记录类型，235，236

记录类型，表达式，240

记录类型，继承

解构器行为，260

相等性，259，260

非破坏性变更，259

位置参数，258

标准属性，257，258

矩形数组，122

`ref` 参数修饰符，135，136

`ref` 结构体，156

`Reference()` 方法，949

引用的程序集，665

引用类型，119，133，159，160，464

按引用传递，163，164

按值传递，162，163

*对比* 值类型，164，165

引用外部程序集，24

反射，97，694–695

元数据查看器，676 (*另请参阅* 自定义元数据查看器)

参数，667

`System.Object.GetType()`，668

`System.Type` 类，667–668

## 表述性状态转移 (RESTful) 服务

`ApiController` 特性，1412–1417

特性要求，1413

自动响应，1413–1414

错误状态码，1415–1416

测试，1416

API，1417 (*另请参阅* 应用程序编程接口 (API))

身份验证

控制器，1463–1466

处理方法，1461–1463

`HTTP` 请求，1460

安全信息，1460–1461

## 客户端库/AutoLot.Web

命令行，1571

JavaScript 和 CSS 库，1572–1574

`libman.json` 文件，1570–1572

Visual Studio，1570

文件，1356

辅助方法，1356

`HTTP` 状态码，1357

`GDPR` 页面，1607–1610

`GlobalUsings.cs` 文件，1559

## 创建管理员

`Create.cshtml`，1601

`Delete.cshtml`，1603

详情页面，1600

`DisplayTemplate`，1598

`EditorTemplates`，1598

空页面，1602

索引页面，1599

`OnPost()`/`OnPostAsync()` 方法，1562

页面处理程序方法，1357

`PageModel` 类，1356，1357

`PageModel`/页面处理程序方法，1559–1562

分部视图，1569

标记帮助程序

锚点标记，1577

特性，1575–1576

基类，1578–1579

`BuildContent()` 方法，1579

自定义可见性，1583

启用选项，1576

表单操作按钮/图像，1577

表单标记，1576–1577

`GlobalUsings.cs` 文件，1577

`ItemCreateTagHelper.cs`，1581–1582

`ItemDeleteTagHelper.cs`，1580

`ItemDetailsTagHelper.cs`，1579–1580

`ItemEditTagHelper.cs`，1581

`ItemListTagHelper.cs`，1582–1583

`Program.cs`，1578

验证特性，1604–1607

`ViewBag`、`ViewData` 和 `TempData` 对象，1570

视图组件

`GlobalUsings.cs` 文件，1596

`MenuViewComponent.cs`，1596

分部视图，1597

视图方法

`BindProperty`，1562，1563

Cars 目录，1565

`CSS` 隔离，1568

DateTime 显示模板，1565

`DisplayTemplates` 文件夹，1565

`EditorTemplates` 文件夹，1567

共享目录，1564

注入数据，1568

布局，1568

颜色模板，1567

`RazorSyntax.cshtml` 文件，1562

`_ViewStart` 和 `_ViewImports`，1564

`WebOptimizer`，1574–1575



# BaseCrudController，第 1446–1453 页

`System.Type.GetType()`，第 669 页

`CarsController`，第 1453–1454 页

`typeof()`，第 669 页

`controller action`，第 1408 页

`refValue` 变量，第 109 页

`controllers`，第 1454–1456 页

`RegisterWithCarEngine()` 辅助方法，第 477 页

`跨域请求 (CORS)`，第 1459–1460 页

`关系运算符和相等运算符`，第 105 页

## 索引

`Remove` 命令，第 915 页

`Rollback()`，第 849 页

`Remove()` 方法，第 480 页，第 956 页

`RollbackToSavepoint()`，第 868 页

`RenamedEventHandler` 委托类型，第 774 页

### 根命名空间

`项目文件`，第 630–631 页

### 仓储

`add`、`update` 和 `delete` 方法，第 1032–1033 页

`BaseRepo` 实现，第 1031 页

`BaseViewRepo` 实现，第 1028–1030 页

`CarDriver`，第 1038–1039 页

`CarDriver` 仓储接口，第 1036 页

`credit risk` 接口，第 1036 页

`customer`，第 1041 页

`driver` 仓储接口，第 1037 页

`entity-specific repo` 接口，第 1035 页

`helper` 方法，第 1034 页

`IBaseRepo` 接口，第 1030–1031 页

`IBaseViewRepo` 接口，第 1028 页

`ITemporalTableBaseRepo` 接口，第 1033 页

`make repository` 接口，第 1037 页

`order repository` 接口，第 1037 页

`radio repository` 接口，第 1038 页

`Read Methods`，第 1030 页

`SaveChanges()` 方法，第 1031–1032 页

`temporal` 方法，第 1034 页

### 往返工程

`基类`，第 720 页

`CIL 代码标签`，第 721 页

`CIL 编译器`，第 718 页

`命令`，第 719 页

`RoundTrip.il` 文件，第 723 页

`往返` 实验，第 721–722 页

### 路由系统

`属性`，第 1337–1339 页

#### 传统选项

`区域路由`，第 1337 页

`HTTP 动词`、`路径` 和 `参数`，第 1336 页

`MapControllerRoute()` 方法，第 1335 页

`名称`，第 1337 页

`定义`，第 1333 页

`HTTP 动词`，第 1340 页

`MVC 模式`，第 1340–1341 页

`Razor 页面`，第 1342 页

`RESTful 服务`，第 1341–1342 页

`Razor 页面`，第 1339–1340 页

`服务器端重定向`，第 1343 页

`URL 模式/令牌`

`C# 方法签名`，第 1334 页

`约束`，第 1335 页

`自定义页面`，第 1334 页

`定义`，第 1333 页

### 表述性状态转移 (RESTful) 服务

`ApiController` 特性

`绑定源推断约定`，第 1415 页

`身份验证`

`Swagger 对话框`，第 1466 页

`ResetPoint()` 方法，第 422 页

`弹性`，第 968–969 页

### 资源系统

`动画服务`，第 1245–1250 页

`二进制资源`，第 1234–1237 页

`btnTemplate_Click()` 事件，第 1264 页

`控件模板`，第 1266–1271 页

`默认模板`，第 1260 页，第 1263–1266 页

`GetChildren()` 方法，第 1261 页

`逻辑树`，第 1260–1262 页

`对象/逻辑资源`，第 1233 页，第 1237 页

`样式`，第 1253–1259 页

`可视化树`，第 1260 页，第 1262–1263 页

`XAML 动画`，第 1250–1253 页

### RESTful 服务应用程序

`Web 应用程序`，第 1329 页

### 还原数据库

`使用 Azure Data Studio`，第 815–816 页

`SQL Server`，第 813–815 页

`使用 SSMS`，第 813 页

### 限制特性使用，第 688–689 页

### 重新抛出异常，第 309 页

### 返回值，第 328 页，第 674–676 页

### Reverse() 和 Clear() 方法，第 125 页

### 反向排序记录，第 934 页，第 1068 页

### RockPaperScissors 方法，第 116 页

## S

### 示例记录，第 929–930 页

### SampleTests.cs，第 1053 页

### 示例类型，第 777–779 页

### 附属程序集，第 635 页

### SaveChanges()，第 867 页，第 966 页，第 984 页，第 1024 页，第 1031–1032 页，第 1087 页

### SaveChangesAsync()，第 867 页

### 保存更改

`事件`，第 869 页

`执行策略`，第 868–869 页

`显式事务`，第 868–869 页

`Program.cs` 文件，第 867 页

`事务`，第 867–868 页

### SayHello() 方法，第 747 页

### 脚手架命令，第 919–920 页

### 作用域，第 103 页

### 脚本命令，第 916 页

### Sealed 关键字，第 249 页，第 267 页

### 密封类，第 255 页

### 创建辅助线程

`AutoResetEvent` 类，第 580–581 页

`后台线程`，第 581–582 页

`前台线程`，第 581–582 页

`ParameterizedThreadStart` 委托，第 579–580 页

`System.Threading` 命名空间，第 577 页

`ThreadStart` 委托，第 577–579 页

### 添加选择方法，第 838–839 页

### 独立应用程序，第 656–658 页

### 自描述性，第 632 页

### SendAPersonByReference() 方法，第 163 页

### SendAPersonByValue() 方法，第 163 页

### 序列化

`对象集合`，第 794 页

`反序列化对象`，第 794 页

`基于 GUI 的桌面应用程序`，第 776 页

`JSON 序列化`，第 784–785 页

`对象图`，第 776–777 页

`持久化过程`，第 776 页

`System.Text.Json`，第 785–796 页

`XML`，第 779–780 页

### SimpleCSharpApp

`应用程序错误代码`，第 56–58 页

`命令行参数`，第 58–60 页

`使用 Visual Studio 2022 的命令行参数`，第 60 页

`Main()` 方法，第 53 页，第 54 页

`顶级语句`，第 54 页，第 55 页

### SimpleMultiThreadApp，第 577 页

### Single()，第 1071 页

### Single()/SingleOrDefault()，第 940–941 页

### 单个文件，第 657–658 页

### 单个逻辑参数，第 137 页

### SingleOrDefault()，第 1071 页

### 单条记录

`使用 attach`，第 1088–1089 页

`Inventorytable`，第 1088 页

### 添加单条记录

`add`，第 922–923 页

`attach`，第 923–924 页

### 单记录查询，第 909 页

`使用 first`，第 1069–1070 页



# 索引

## A
`using last`, 1070–1071
`XmlSerializer`, 781–785
`using single`, 1071–1072
`SerilogEntryConfiguration` 类, 1018
单线程进程, 552
`SeriLogEntry` 实体
`SkipLast()` 方法, 534
`ApplicationDbContext` 类, 1018
软删除, 958
ASP.NET Core 项目, 1017
`SortedSet<T>` 类, 411, 412
服务器垃圾回收, 365
排序, 1067–1068
`ServiceCollection`, 987
排序记录, 933–934
`SET IDENTITY_INSERT` 命令, 925
`SetName()` 方法, 212
拆分查询, 1076–1079
`set_PetName()`, 665
`SqlBulkCopy` 类, 852, 853, 856, 857
设置项目级溢出检查, 94
`SqlCommand` 类型, 832, 851
阴影, 274, 275
`SqlConnection`, 830, 840, 854
阴影属性, 977–979
`SqlException`, 841
形状
SQL 查询, 1083–1084
抽象基类, 1199
SQL Server
关键属性, 1199
连接, 810
`MouseDown` 事件, 1199
Docker 容器, 810–811
路径迷你语言, 1207–1208
Docker Desktop, 807–809
矩形/椭圆/线条
IDE, 809
添加画布, 1200–1202
安装, 807
数据属性, 1204
实例, 812
几何派生类, 1205
`LocalDb`, 811–812
`MouseLeftButtonDown`, 1202
还原, 813–815
路径信息, 1205
SQL Server 2019
多边形和折线, 1204–1205
镜像与运行, 808–810
`RadioButtons`, 1201
安装, 809
移除选项, 1203
SQL Server Management Studio (SSMS), 813
`SelectedShape` 值, 1201
`SqlServerOptions`, 968
`UIElement` 对象, 1206
`SqlServerRetryingExecutionStrategy`, 968
`ShouldGetTheCarsByMake()`, 1082
SQL Server 稀疏列, 895
`ShowEnvironmentDetails()`, 61
SQL Server 时态表, 979
`SimpleArrays()` 方法, 119, 120
`SqlTransaction`, 849, 851
`SimpleBoxUnboxOperation`, 392
`Stackalloc` 关键字, 463
基于栈的特性, 717–718
`String` 值, 706
`Stack<T>`, 408, 717
`StringWriters`, 771–772
栈根, 361
`Structure`, 15
栈变量, 361
构造函数, 153, 154
独立弃元, 589
可释放的 ref 结构, 157
标准属性语法, 237
字段初始化器, 154
`Point` 类型, 152
`StartAndKillProcess()`, 562
只读成员, 156
`Start()` 方法, 561
只读结构, 155
启动和停止进程, 560–561
ref 结构, 156
`StateChanged` 事件, 871
变量, 153
语句, 973–974
静态类, 202
样式
静态构造函数, 200–202
动画序列, 1258
静态构造函数和成员, 325
定义, 1253–1254
静态数据, 361
派生类, 1256
静态事件处理程序, 495
`ListBox` 控件, 1259
静态字段数据, 197, 198
多个条件, 1257–1258
`Static` 关键字, 53
覆盖选项, 1254
类, 202
安全设置, 1258
导入静态成员, 203, 204
样式类, 1253
静态构造函数, 200–202
子类化样式, 1256
静态字段数据, 197, 198
`TargetType` 属性, 1254, 1255
静态方法, 199, 200
触发器, 1256–1257
静态局部函数, 131
`TryFindResource()` 方法, 1259
静态成员, 196
子目录, 756–757
`System.Object` 的成员, 288
`SuperMethod`, 708
静态属性, 218
超父类, 282
静态只读字段, 233
`Swap` 函数, 462
静态类型, 674
`Swap<T>()` 方法, 417
存储过程, 845–846, 1087
`Switch` 语句, 109–112
存储, 717
`Switch` 表达式, 115, 116
流
同步, 573
后代, 766
C# `lock` 关键字, 584–586
反序列化, 792
`System.Threading.Interlocked` 类型, 587–588
`FileStream` 类, 766–767
`System.Threading.Monitor` 类型, 586–587
序列化, 792
同步中心类型, 584
`StreamReaders`
`SynchronizationContext`, 607
创建, 770
同步器令牌模式 (STP), 1331
读取文本文件, 769–770
同步调用, 619
`StreamWriters`, 768
`System.Action<T>`, 592
创建, 770
`System.Activator` 类, 679–681
写入文本文件, 768–770
`System.AppDomain` 类, 564
`TextWriter`, 768
`System.Array` 类, 351, 387
`StringBuilder`, 89
`System.Array` 对象, 536
`StringComparison` 枚举, 86
`System.Array` 基类, 125, 138
`System.Attribute` 基类, 682
字符串连接, 80
`System.Char` 类型, 73
字符串相等运算符, 86
`System.Collections.Generic` 命名空间
字符串插值, 82, 83
类, 404
`String.Length` 属性, 105
`Dictionary<TKey, TValue>` 类, 413, 414
字符串转义字符, 81
初始化语法, 405, 406
字符串字面量, 666



# 索引

## S

- `String` 操作，79, 80
- `String` 接口，404
- `String` 成员变量，745
- `List<T>` 类，406–408
- `StringReaders`，771–772
- `PriorityQueue<TElement, TPriority>`
- `StringsAreImmutable2()` 方法，88
- `PriorityQueue<TElement, TPriority>` 类，410, 411

## System.Collections.Generic

- `System.Object` 类型，388
- `System.Collections.Generic` 命名空间（*续*）
- `System.Reflection`，676, 678
- `Queue<T>` 类，409, 410
- `System.Reflection.Emit` 命名空间，713, 714, 739
- `SortedSet<T>` 类，411, 412
- `System.Reflection.Emit.ILGenerator`，741
- `Stack<T>` 类，408
- `System.Reflection.Emit` 命名空间，740–741
- `System.Collections` 命名空间，286, 300, 301, 340, 389, 426, 428, 429
- `System.Reflection.MethodInfo`，670
- `System.Reflection` 命名空间，445, 661, 712
- `System.Collections.ObjectModel` 命名空间，414–416, 426
- `System.String`
    - 相等性，85
    - 转义字符，81, 82
    - 不可变性，87, 88
    - 成员，79
- `System.Collections.Specialized` 命名空间，388, 390, 391, 396, 426
- `System.Text.Json`
    - 控制，785
    - `JsonSerializer`，786–794
- `System.Console` 类
    - 控制台输出格式，64
    - 输入与输出（I/O），63, 64
    - 成员，63
    - 控制台应用程序之外的数值数据，66
    - 数值数据格式化，65, 66
- `System.Text.Json.JsonSerializer`，785, 792
- `System.Console.WriteLine()` 方法，718
- `System.Text.StringBuilder` 类型，89
- `System.Data.Common` 命名空间，823
- `System.Threading` 命名空间，571, 577
- `System.Data` 命名空间
    - 核心成员，800
    - `IDbCommand` 接口，801–802
    - `IDbConnection` 接口，801
    - `IDbTransaction` 接口，801
- `System.Threading.Interlocked` 类型，587–588
- `System.Data.Odbc`，797, 800, 824
- `System.Threading.Monitor` 类型，586–587
- `System.Data.OleDb`，797, 799, 800, 824
- `System.Threading` 命名空间，573
- `System.Data.SqlClient`，53, 317, 800, 806
- `System.Threading.Tasks`，591, 606
- `System.DateTime`，75
- `System.Threading.Thread` 类
    - `AppDomain`，574
    - 关键静态成员，574
    - `name` 属性，576
    - `priority` 属性，576–577
    - 统计信息，575–576
- `System.Diagnostics.Process` 类，554, 555, 557, 560, 570
- `System.Threading.Timer` 类型，588
- `System.TimeSpan`，75
- `System.Enum` 派生类型，715, 731
- `System.Type` 类，667–668, 712
- `System.Enum` 类型，147, 665
- `System.Type.GetType()`，669
- `System.Environment` 类，61, 62
- `System.Exception` 基类，289, 291, 292
- `System` 异常，302
- `System.Exception.StackTrace` 属性，299
- `System.Exception.TargetSite` 属性，298
- `System.Exception` 类型，292, 303
- `System.GC` 类型，366–370
- `System.IComparable` 接口，350
- `System.IO.DirectoryNotFoundException`，754
- `System.IO` 命名空间，751–752
- `System.IO.Pipes`，551
- 系统级异常（`System.SystemException`），289, 302
- `System.MulticastDelegate`，16, 468, 471
- `System` 命名空间，17, 20, 22, 35, 51, 53, 75, 1118
- `System.Numerics` 命名空间，76, 77
- `System.Object`，72, 282–284, 702, 704
- `System.Object` 参数，492
- `System.Object.Equals()`，285, 286, 437
- `System.Object.GetHashCode()`，286, 287
- `System.Object.GetType()`，668, 669
- `System.Object` 引用，681, 703
- `System.Object.ToString()`，285

## T

- 表映射，909
- TPH，873–874
- TPT，874–875
- 按层次结构（TPH）映射的表，873–874
- 按类型（TPT）映射的表，874–875
- 表值函数映射，969
- `TakeWhile()` 方法，533, 534
- `Task` 类，597, 599
- 任务并行库（TPL）
    - 取消请求，597–599
    - 数据并行，592–596
    - `Parallel` 类，591–592, 599–602
    - 辅助线程，596–597
    - `System.Threading.Tasks`，591
    - `Task` 类，597
    - UI 元素，596–597
- `TaskScheduler`，607
- `Task`/`Task<T>` 方法，610
- `Task.WhenAll()` 方法，611, 612
- 时态方法，1034
- 时态查询，1082
- 时态表，979–982
- `TemporalTableBaseRepo` 实现，1034
- 时态表，清理，986–989
- `TemporalViewModel`，1021, 1034
- 测试驱动
    - `BaseTest` 类，1056–1057
    - 执行测试，1054
    - `Fact` 测试方法，1054
    - `GlobalUsings` 文件，1053
    - 项目创建，1051–1052
    - `Theory` 测试方法，1054
- 测试执行辅助工具，1057–1058
- 测试夹具，1058, 1059
- `Throw` 作为表达式，297, 298
- `ThrowIfCancellationRequested()`，599
- `throw()` 语句，295, 296
- 定时器回调
    - 辅助函数，588
    - 独立弃元，589
- `Timer` 类型，588
- `TimeSpan` 结构，75
- `TimeStamp` 属性，886, 888, 967, 1017, 1093, 1096
- `TimeToDraw()` 方法，336
- `ToArray()` 扩展方法，536
- `ToArray()` 方法，407
- 顶级语句，54, 55, 575, 578, 672–674, 747, 777–779



# 测试辅助工具，1055–1056

`ToQueryString()` 方法，931，1062

## 测试记录

`ToString()`/`GetHashCode()` 方法，454

`Customers` 表，822

`ToString()` 方法，451，675，1001

`Makes` 表，821

`ToUpper()`，705

`Orders` 表，823

## 跟踪记录的删除，956–957

`table`，822

## 传统访问器，215

## 文本文件

### 事务

读取，769–770

数据库操作，848

写入，768–770

`InventoryDal` 类，849–852

`ThenBy()`/`ThenByDescending()`，1067

关键成员，848

`ThenInclude()` 方法，946，1074

.NET 平台，848

## 理论测试方法，1054

测试执行辅助工具，1057–1058

## `this` 关键字，429

链式构造函数调用，191–193

构造函数流程，193，195

可选参数，再探，195，196

`SetDriverName()`，190

`System.Threading` 命名空间，571

## 线程

后台线程，581–582

类，574

并发，572

定义，571

执行线程，575–576

前台线程，581–582

实例级成员，574–575

多线程进程，553

`Name` 属性，576

线程池，590–591

主线程，552

优先级属性，576–577

线程集，557–558

单线程进程，552

同步，573

`Thread.GetDomain()` 方法，572

线程本地存储 (TLS)，553

`ThreadPool`，590–591

`ThreadPool.QueueUserWorkItem()` 方法，590

`Thread.Start()` 方法，577–579，581

`ThreadStats`，575–576

## 变换

画布数据，1214–1216

文档，1212

外部流动，1215

关键后代，1212

`LayoutTransform`/`RenderTransform`，1213

`RotateTransform` 对象，1213–1214

`ScaleTransform`，1213

`TextBox`，1214

`ToggleButton`，1214

Visual Studio，1216

画布源代码，1219

设计时，1218–1219

初始布局，1216–1218

`LayoutTransform` 属性，1219

## 修剪过程，657

## `Try` 和 `catch` 关键字，278

## `Try` 块，297

## `TryParse()` 方法，75

## 元组

注意事项，173

数据类型，174

解构，177–179

弃元，176

相等性/不等性，175

推断变量名，174

方法返回值，175，176

模式匹配 switch 表达式，176，177

属性，174

## TurboBoost() 方法，644，647，651，681

## TypDefName 令牌，663

## TypeAttributes 枚举，744，745

## 类型边界，632

## 类型构造函数，732

## Type.GetCustomAttributes() 方法，692

## Type.GetFields()，667，671

## Type.GetMethods()，667，670

## Type.GetType() 方法，669

## 类型成员

构造函数，732

字段数据，731

参数，733

## 类型元数据，6，8，12，648，661，662，713

## 类型参数，130，132，133，383，388，400，418，420，423，536，546，606，729，1246

## 类型引用，662，665

`System.Object.GetType()`，668

`System.Type.GetType()`，669

`typeof()`，669

## U

## Unchecked 关键字，51，92，95，96，117

## 统一资源标识符 (URI)，1407

## 统一资源定位符 (URL)，1407

## UnionBy() 方法，542

## Union() 方法，540

## 非托管代码，7，21

## 不安全代码，427，457–459，461，462

## 未跟踪的实体，955–956，1092

## UpdateCarPetName 方法，843

## Update 命令，917

## 更新跟踪的实体，1092

## 更新记录

未跟踪的实体，955–956

跟踪的实体，954

## 用户定义的数据库函数，1022

## 用户定义的函数，962，969，982，991

## V

## 值转换器，974–977

## 值相等性，记录类型，239，240

## 值类型，119，132，133，136，159–161，164，165

## ValueTypeAssignment() 方法，160

## 变量声明/初始化，68–69

## VBSnapIn，698，700，702

## 基于矢量的图像

转换数据，1223–1224

文件夹层次结构，1224

Inkscape，1223

交互，1225

WPF 应用程序，1224

## VehicleDescriptionAttribute，687，689，691，692

## VehicleDescriptionAttributeReader，692

## 逐字字符串，84，85

## 冗长方法，548

## 版本编号方案，27

###### 视图模型

`CustomerOrderViewModel`，1018–1021

`TemporalViewModel`，1021

## Visual Basic 客户端应用程序，650–651

## Visual Basic 管理单元，700

## 可视化类图工具，39–44

## 可视状态管理器 (VSM)，1266

## Visual Studio，685，719

ASP.NET Core

## W

## ErrorTemplate，1284，1296–1298

异常，1283

`IDataErrorInfo` 接口，1284–1287

`INotifyDataErrorInfo` 接口，1287，1289

基础代码，1293

`CheckMakeAndColor()` 辅助方法，1290

`ErrorsChanged` 事件，1288

`Errors` 属性，1292–1293

实现，1287–1289

`INotifyDataErrorInfo`，1290

`ModelT` 验证，1289

`OnErrorsChanged()` 辅助方法，1288

关键成员，1283

含义，1283

`OnPropertyChanged()` 方法，1286

更新 (WpfValidations)，1283



# 用户定义类型 (UDT)，15

`Api` 项目，1319

`User` 错误，289，290

`AutoLot.Api` 项目，1316

`UserPersonCollection()` 方法，397

`AutoLot.Models`/`AutoLot.Dal`，1318

`User Strings` 令牌，666

调试配置文件，1324–1325

`UseShellExecute` 属性，562

`Mvc` 项目，1319

`Utility` 类，196，197

`NuGet` 包，1319

项目引用，1318

## V

`razor` 页面，1318

`services` 项目，1320

`Validation` (WPF)

`solution`/`projects`，1315

数据注解

错误消息，1294，1295

`Web API` 模板，1316

`web application` 模板，1317

`using` 语句，1294

`web` 项目，1319

## W

`WaitAsync()`，619

`WaitCallback` 委托，590

`WebAppBuilder`/`WebApp`

面板/内容布局

文档大纲窗口，1153

网格控件，1152

分组项目，1154

重新定位项目，1154

using 语句，1151

`VisualLayoutTester`，1151–1155

`PostBuild` 事件，698

转换，1216–1219

`WebClient` 类，600

`Web` 默认值，793

`Where()` 方法，516，545–547，932，942，943，1064，1084

`where` 关键字，423，424，426

`while` 循环结构，102

`Windows Presentation Foundation (WPF)`，3，592，873

程序集，1102–1103

命令架构，1161

任意（特定于应用程序的）事件，1162–1163

`CanExecuteRoutedEventArgs` 对象，1164

`CommandBinding` 定义，1164

内置命令对象，1161

属性，1162

保存/打开对象，1163–1165

命令，1306–1310

控件

通用对话框，1138

概念，1137

内容布局，1140–1155

文档处理，1138

功能，1169

`Ink API`，1138

`TabControl` 节点，1170

`Visual Studio`，1139–1140

窗口框架/嵌套面板，1155–1160

数据绑定，1179–1186

依赖属性，1186–1195

枚举，1105

功能丰富的桌面应用程序，1099

特性，1101

全局应用程序对象，1104

图形渲染，1197 ( *另请参阅* 图形渲染服务)

`Ink` 选项卡，1170–1179

`MVVM`，1273 ( *另请参阅* 模型-视图-视图模型 (MVVM))

命名空间，1102

通知系统，1275–1282

属性/应用程序类，1103

渲染图形数据，1101

资源系统，1233

`RoutedEventArgs` 参数，1165–1169

分离，1100

统一对象模型，1100

验证，1282–1298

`Visual Studio`，1119

窗口类

`ContentControl`，1107–1108

`DependencyObject` 基类，1109

`DispatcherObject`，1110

`FrameworkElement` 类型，1108

层次结构，1106

`XML Paper Specification (XPS)`，1103，1137，1138

属性元素语法，1107

模板服务，1107

`UIElement` 类型，1109

可视化类类型，1109

`XAML` 标记，1110–1119

`Windows` 进程

描述，551

`.NET Core` 应用程序，551

映像名称，551

`PID`，551

线程，552–553

`Windows Task Manager`，551，552

`WindowStyle`，563

`Window-wide` 资源，1238–1240

`WithCancellation()` 扩展方法，604

`Workstation` 垃圾回收，365

`WorkWithArrayList()` 方法，395

`WPF`/`WinForms`，3，607

`WriteLine()` 方法，53，63，64，196，204，705

`Write()` 方法，63，772，794

`Write-only` 属性，218

`WriteToServer()`，852，856

## X

`XAML browser applications (XBAPs)`，1103

`XmlSerializer`

对象集合，783

控制，781–783

反序列化，783

序列化集合，783

序列化对象，782–783

`xUnit`，1051–1054，1056，1058，1059

## Y, Z

`Yield` 关键字，342，344



*   目录
*   关于作者
*   关于技术审校者
*   致谢
*   引言
*   第一部分：介绍 C# 和 .NET 6
*   第 1 章：介绍 C# 和 .NET 6
    *   探索 .NET 平台的一些关键优势
    *   理解 .NET 支持生命周期
    *   预览 .NET 平台的构建块
        *   基类库的作用
            *   .NET Standard 的作用
        *   C# 带来的优势
            *   先前版本的主要特性
            *   C# 10 的新特性
        *   托管代码与非托管代码
    *   使用其他支持 .NET 的编程语言
    *   了解 .NET 程序集概览
        *   通用中间语言的作用
        *   CIL 的优势
        *   将 CIL 编译为平台特定指令
            *   预编译 CIL 为平台特定指令
        *   .NET 类型元数据的作用
        *   程序集清单的作用
    *   理解通用类型系统
        *   CTS 类类型
        *   CTS 接口类型
        *   CTS 结构类型
        *   CTS 枚举类型
        *   CTS 委托类型
        *   CTS 类型成员
        *   内在的 CTS 数据类型
    *   理解通用语言规范
        *   确保 CLS 合规性
    *   理解 .NET 运行时
    *   区分程序集、命名空间和类型
        *   以编程方式访问命名空间
        *   全局 using 语句（10.0 新增）
            *   隐式全局 using 语句（10.0 新增）
        *   文件范围的命名空间（10.0 新增）
        *   引用外部程序集
    *   使用 `ildasm.exe` 探索程序集
    *   总结
*   第 2 章：构建 C# 应用程序
    *   安装 .NET 6
        *   理解 .NET 版本编号方案
        *   确认 .NET 6 安装
            *   检查更新
            *   使用早期版本的 .NET (Core) SDK
    *   使用 Visual Studio 构建 .NET Core 应用程序
        *   安装 Visual Studio 2022 (Windows)
        *   试用 Visual Studio 2022
            *   使用新建项目对话框和 C# 代码编辑器
            *   更改目标 .NET Core 框架
            *   使用 C# 10 特性
    *   运行和调试你的项目
        *   使用解决方案资源管理器
        *   使用可视化类设计器工具
    *   使用 Visual Studio Code 构建 .NET Core 应用程序
        *   试用 Visual Studio Code
            *   创建解决方案和项目
            *   探索 Visual Studio Code 工作区
            *   还原包、构建和运行程序
            *   调试你的项目
    *   查找 .NET Core 和 C# 文档
    *   总结
*   第 3 章：核心 C# 编程结构，第 1 部分
    *   剖析一个简单的 C# 程序（C# 10 更新）
        *   使用 `Main()` 方法的变体（7.1 更新）
        *   使用顶级语句（9.0 新增）
        *   指定应用程序错误代码（9.0 更新）
        *   处理命令行参数（9.0 更新）
        *   使用 Visual Studio 2022 指定命令行参数
    *   `System.Environment` 类的其他成员（10.0 更新）
    *   使用 `System.Console` 类
        *   使用 Console 类执行基本输入和输出 (I/O)
        *   格式化控制台输出
        *   格式化数值数据
        *   在控制台应用程序之外格式化数值数据
    *   使用系统数据类型和相应的 C# 关键字
        *   理解变量声明和初始化
            *   `default` 字面量（7.1 新增）
        *   使用内在数据类型和 `new` 运算符（9.0 更新）
        *   理解数据类型类层次结构
        *   理解数值数据类型的成员
        *   理解 `System.Boolean` 的成员
        *   理解 `System.Char` 的成员
        *   从字符串数据中解析值
        *   使用 `TryParse` 从字符串数据中解析值
        *   使用 `System.DateTime` 和 `System.TimeSpan`（10.0 更新）
        *   使用 `System.Numerics` 命名空间
        *   使用数字分隔符（7.0 新增）
        *   使用二进制字面量（7.0/7.2 新增）
    *   使用字符串数据
        *   执行基本字符串操作
        *   执行字符串拼接
        *   使用转义字符
        *   执行字符串插值
            *   性能改进（10.0 更新）
        *   定义逐字字符串（8.0 更新）
        *   处理字符串与相等性
            *   修改字符串比较行为
        *   字符串是不可变的



*   使用 System.Text.StringBuilder 类型
    *   数据类型转换：收缩与扩展
        *   使用 checked 关键字
        *   设置项目级溢出检查（项目文件）
        *   设置项目级溢出检查（Visual Studio）
            *   选择生成配置
        *   使用 unchecked 关键字
    *   理解隐式类型局部变量
        *   隐式声明数值类型
        *   理解隐式类型变量的限制
        *   隐式类型数据是强类型数据
        *   理解隐式类型局部变量的实用性
    *   使用 C# 迭代结构
        *   使用 for 循环
        *   使用 foreach 循环
        *   在 foreach 结构中使用隐式类型
        *   使用 while 和 do/while 循环结构
    *   关于作用域的简要讨论
    *   使用决策结构与关系/相等运算符
        *   使用 if/else 语句
        *   使用相等和关系运算符
        *   结合模式匹配使用 if/else（7.0 新增）
        *   改进模式匹配（9.0 新增）
        *   使用条件运算符（7.2、9.0 更新）
        *   使用逻辑运算符
        *   使用 switch 语句
        *   执行 switch 语句模式匹配（7.0 新增，9.0 更新）
        *   使用 switch 表达式（8.0 新增）
    *   总结
*   第 4 章：核心 C# 编程结构，第二部分
    *   理解 C# 数组
        *   查看 C# 数组初始化语法
        *   理解隐式类型局部数组
        *   定义对象数组
        *   使用多维数组
        *   将数组用作参数或返回值
        *   使用 System.Array 基类
        *   使用索引和范围（8.0 新增，10.0 更新）
    *   理解方法
        *   理解表达式体成员
        *   理解局部函数（7.0 新增，9.0 更新）
        *   理解静态局部函数（8.0 新增）
    *   理解方法参数
        *   理解方法参数修饰符
        *   理解默认的参数传递行为
            *   值类型的默认行为
            *   引用类型的默认行为
        *   使用 out 修饰符（7.0 更新）
            *   丢弃 out 参数（7.0 新增）
        *   构造函数和初始化器中的 out 修饰符（7.3 新增）
        *   使用 ref 修饰符
        *   使用 in 修饰符（7.2 新增）
        *   使用 params 修饰符
        *   定义可选参数
        *   使用命名参数（7.2 更新）
        *   理解方法重载
        *   检查参数是否为 null（10.0 更新）
    *   理解 enum 类型
        *   控制 enum 的底层存储
        *   声明 enum 变量
        *   使用 System.Enum 类型
        *   动态发现 enum 的名称-值对
        *   使用枚举、标志和位运算
    *   理解结构体
        *   创建结构体变量
        *   结构体构造函数（10.0 更新）
        *   使用字段初始化器（10.0 新增）
        *   使用只读结构体（7.2 新增）
        *   使用只读成员（8.0 新增）
        *   使用 ref 结构体（7.2 新增）
        *   使用可释放的 ref 结构体（8.0 新增）
    *   理解值类型和引用类型
        *   使用值类型、引用类型和赋值运算符
        *   使用包含引用类型的值类型
        *   按值传递引用类型
        *   按引用传递引用类型
        *   关于值类型和引用类型的最终细节
    *   理解 C# 可空类型
        *   使用可空值类型
        *   使用可空引用类型（8.0 新增，10.0 更新）
            *   选择启用可空引用类型（10.0 更新）
            *   可空引用类型实战
            *   迁移注意事项
            *   将可空警告更改为错误
        *   对可空类型进行操作
            *   空合并运算符
            *   空合并赋值运算符（8.0 新增）
            *   空条件运算符
    *   理解元组（7.0 新增/更新）
        *   元组入门
        *   使用推断的变量名（7.1 更新）
        *   理解元组相等/不等（7.3 新增）
        *   理解作为方法返回值的元组
        *   理解元组的弃元
        *   理解元组模式匹配 switch 表达式（8.0 新增）
        *   解构元组（10.0 更新）
            *   使用位置模式匹配解构元组（8.0 新增）
    *   总结
*   [第 5 章：理解封装](#index_split_005.



#### 介绍 C# 类类型

#### 使用 `new` 关键字分配对象

#### 理解构造函数

##### 理解默认构造函数的作用

##### 定义自定义构造函数

#### 作为表达式体成员的构造函数（C# 7.0 新特性）

##### 带 `out` 参数的构造函数（C# 7.3 新特性）

##### 重新理解默认构造函数

#### 理解 `this` 关键字的作用

### 使用 `this` 链式调用构造函数

### 观察构造函数执行流程

### 重新审视可选参数

#### 理解 `static` 关键字

##### 定义静态字段数据

##### 定义静态方法

##### 定义静态构造函数

##### 定义静态类

### 通过 C# `using` 关键字导入静态成员

## 定义面向对象编程的三大支柱

##### 理解封装的作用

##### 理解继承的作用

##### 理解多态的作用

## 理解 C# 访问修饰符（更新于 C# 7.2）

##### 使用默认访问修饰符

### 使用访问修饰符与嵌套类型

#### 理解第一支柱：C# 的封装服务

### 使用传统的访问器和修改器进行封装

##### 使用属性进行封装

#### 作为表达式体成员的属性（C# 7.0 新特性）

##### 在类定义中使用属性

##### 只读属性

##### 只写属性

### 在属性上混合使用私有和公共的 Get/Set 方法

### 重新审视 `static` 关键字：定义静态属性

##### 使用属性模式进行模式匹配（C# 8.0 新特性）

### 扩展属性模式（C# 10.0 新特性）

#### 理解自动属性

##### 与自动属性交互

##### 自动属性与默认值

##### 初始化自动属性

#### 理解对象初始化

##### 查看对象初始化语法

### 使用仅 `init` 设置器（C# 9.0 新特性）

##### 使用初始化语法调用自定义构造函数

##### 使用初始化语法初始化数据

#### 使用常量和只读字段数据

##### 理解常量字段数据

#### 常量内插字符串（C# 10.0 新特性）

##### 理解只读字段

#### 理解静态只读字段

#### 理解分部类

#### 记录（C# 9.0 新特性）

##### 使用标准属性语法的不可变记录类型

##### 使用位置语法的不可变记录类型

###### 解构可变记录类型

##### 可变记录类型

###### 记录类型的值相等性

##### 使用 `with` 表达式复制记录类型

## 记录结构（C# 10.0 新特性）

### 可变记录结构

### 不可变记录结构

### 解构记录结构

#### 总结

###### 第 6 章：理解继承与多态

#### 理解继承的基本机制

##### 指定现有类的父类

##### 关于多个基类

#### 使用 `sealed` 关键字

## 重新审视 Visual Studio 类图

## 理解面向对象编程的第二支柱：继承的细节

##### 使用 `base` 关键字调用基类构造函数

##### 保守家族秘密：`protected` 关键字

##### 添加 `sealed` 类

#### 理解记录类型的继承（C# 9.0 新特性）

##### 具有标准属性的记录类型的继承

##### 具有位置参数的记录类型的继承

##### 继承记录类型的非破坏性变更

##### 继承记录类型的相等性

##### 继承记录类型的解构器行为

## 为包含/委托进行编程

#### 理解嵌套类型定义

## 理解面向对象编程的第三支柱：C# 的多态支持

##### 使用 `virtual` 和 `override` 关键字

##### 使用 Visual Studio/Visual Studio Code 重写虚拟成员

### 密封虚拟成员（更新于 C# 10.0）

##### 理解抽象类

##### 理解多态接口

##### 理解成员隐藏

## 理解基类/派生类转换规则

### 使用 C# `as` 关键字

### 使用 C# `is` 关键字（更新于 C# 7.0、9.0）

#### 在 `is` 关键字中使用弃元（C# 7.0 新特性）

### 重新审视模式匹配（C# 7.0 新特性）

#### 在 `switch` 语句中使用弃元（C# 7.0 新特性）

#### 理解超级父类：`System.Object`

##### 重写 `System.Object.ToString()`

##### 重写 `System.Object.Equals()`

##### 重写 `System.Object.GetHashCode()`



* 测试修改后的人员类
    * 使用 System.Object 的静态成员
* 总结
* 第 7 章：理解结构化异常处理
    * 错误、Bug 和异常颂
    * .NET 异常处理的作用
        * .NET 异常处理的构建块
        * System.Exception 基类
    * 最简单的示例
        * 抛出一般异常
        * 捕获异常
        * 作为表达式的 throw（C# 7.0 新增）
    * 配置异常的状态
        * TargetSite 属性
        * StackTrace 属性
        * HelpLink 属性
        * Data 属性
    * 系统级异常（System.SystemException）
    * 应用程序级异常（System.ApplicationException）
        * 构建自定义异常，方法一
        * 构建自定义异常，方法二
        * 构建自定义异常，方法三
    * 处理多个异常
        * 通用 catch 语句
        * 重新抛出异常
        * 内部异常
        * finally 块
        * 异常筛选器
    * 使用 Visual Studio 调试未处理的异常
    * 总结
* 第 8 章：使用接口
    * 理解接口类型
        * 接口类型与抽象基类
    * 定义自定义接口
    * 实现接口
    * 在对象级别调用接口成员
        * 获取接口引用：as 关键字
        * 获取接口引用：is 关键字（C# 7.0 更新）
    * 默认实现（C# 8.0 新增）
    * 静态构造函数和成员（C# 8.0 新增）
    * 接口作为参数
    * 接口作为返回值
    * 接口类型数组
    * 使用 Visual Studio 或 Visual Studio Code 实现接口
    * 显式接口实现
    * 设计接口层次结构
        * 具有默认实现的接口层次结构（C# 8.0 新增）
        * 接口类型的多重继承
    * IEnumerable 和 IEnumerator 接口
        * 使用 yield 关键字构建迭代器方法
            * 使用局部函数进行守卫子句（C# 7.0 新增）
        * 构建命名迭代器
    * ICloneable 接口
* 更复杂的克隆示例
    * IComparable 接口
        * 使用 IComparer 指定多个排序顺序
        * 自定义属性和自定义排序类型
    * 总结
* 第 9 章：理解对象生命周期
    * 类、对象和引用
    * 对象生命周期基础
        * new 的 CIL 代码
        * 将对象引用设置为 null
    * 判断对象是否存活
    * 理解对象代龄
        * 短期代龄和段
    * 垃圾回收类型
        * 后台垃圾回收
    * System.GC 类型
        * 强制进行垃圾回收
    * 构建可终结对象
        * 重写 System.Object.Finalize()
        * 详细说明终结过程
    * 构建可释放对象
        * 重用 C# using 关键字
        * using 声明（C# 8.0 新增）
    * 构建既可终结又可释放的类型
        * 正式的释放模式
    * 理解延迟对象实例化
        * 自定义延迟数据的创建
* 第 10 章：集合与泛型
    * 集合类的动机
        * System.Collections 命名空间
            * 示例说明：使用 ArrayList
        * System.Collections.Specialized 命名空间概览
    * 非泛型集合的问题
        * 性能问题
        * 类型安全问题
        * 初识泛型集合
    * 泛型类型参数的作用
        * 为泛型类/结构指定类型参数
        * 为泛型成员指定类型参数
        * 为泛型接口指定类型参数
    * System.Collections.Generic 命名空间
        * 理解集合初始化语法
        * 使用 List\<T\> 类
        * 使用 Stack\<T\> 类
        * 使用 Queue\<T\> 类
        * 使用 PriorityQueue\<TElement, TPriority\> 类（C# 10 新增）
        * 使用 SortedSet\<T\> 类
        * 使用 Dictionary\<TKey, TValue\> 类
    * System.Collections.ObjectModel 命名空间
        * 使用 ObservableCollection\<T\>
    * 创建自定义泛型方法
        * 类型参数推断



*   创建自定义泛型结构和类
    *   泛型的默认值表达式
    *   默认字面量表达式（7.1 新增）
    *   泛型的模式匹配（7.1 新增）
*   约束类型参数
    *   使用 `where` 关键字的示例
    *   缺少运算符约束
*   小结
*   第 11 章：高级 C# 语言特性
    *   理解索引器方法
        *   使用字符串值索引数据
        *   重载索引器方法
        *   多维索引器
        *   接口类型上的索引器定义
    *   理解运算符重载
        *   重载二元运算符
        *   `+=` 和 `-=` 运算符呢？
        *   重载一元运算符
        *   重载相等运算符
        *   重载比较运算符
        *   关于运算符重载的最终思考
    *   理解自定义类型转换
        *   回顾：数值转换
        *   回顾：相关类类型之间的转换
        *   创建自定义转换例程
        *   Square 类型的其他显式转换
        *   定义隐式转换例程
    *   理解扩展方法
        *   定义扩展方法
        *   调用扩展方法
        *   导入扩展方法
        *   扩展实现特定接口的类型
        *   扩展方法 `GetEnumerator` 支持（9.0 新增）
    *   理解匿名类型
        *   定义匿名类型
        *   匿名类型的内部表示
        *   `ToString()` 和 `GetHashCode()` 的实现
        *   匿名类型的相等性语义
        *   包含匿名类型的匿名类型
    *   使用指针类型
        *   `unsafe` 关键字
        *   使用 `*` 和 `&` 运算符
        *   一个不安全（且安全）的交换函数
        *   通过指针访问字段（`->` 运算符）
        *   `stackalloc` 关键字
        *   通过 `fixed` 关键字固定类型
        *   `sizeof` 关键字
    *   小结
*   第 12 章：委托、事件和 Lambda 表达式
    *   理解委托类型
        *   在 C# 中定义委托类型
        *   `System.MulticastDelegate` 和 `System.Delegate` 基类
    *   最简单的委托示例
        *   调查委托对象
    *   使用委托发送对象状态通知
        *   启用多播
        *   从委托的调用列表中移除目标
        *   方法组转换语法
    *   理解泛型委托
        *   泛型 `Action<>` 和 `Func<>` 委托
    *   理解 C# 事件
        *   C# `event` 关键字
        *   事件的底层机制
        *   监听传入事件
        *   使用 Visual Studio 简化事件注册
        *   创建自定义事件参数
        *   泛型 `EventHandler<T>` 委托
    *   理解 C# 匿名方法
        *   访问局部变量
        *   将 `static` 与匿名方法一起使用（9.0 新增）
        *   匿名方法中的弃元（9.0 新增）
    *   理解 Lambda 表达式
        *   剖析 Lambda 表达式
        *   在多个语句中处理参数
        *   具有多个（或零个）参数的 Lambda 表达式
        *   将 `static` 与 Lambda 表达式一起使用（9.0 新增）
        *   Lambda 表达式中的弃元（9.0 新增）
        *   使用 Lambda 表达式改造 CarEvents 示例
        *   Lambda 和表达式体成员（7.0 更新）
    *   小结
*   第 13 章：LINQ to Objects
    *   LINQ 特定的编程结构
        *   局部变量的隐式类型
        *   对象和集合初始化语法
        *   Lambda 表达式
        *   扩展方法
        *   匿名类型
    *   理解 LINQ 的作用
        *   LINQ 表达式是强类型的
        *   核心 LINQ 程序集
    *   将 LINQ 查询应用于原始数组
        *   再次使用扩展方法
        *   再次，不使用 LINQ
        *   反射 LINQ 结果集
        *   LINQ 和隐式类型局部变量
        *   LINQ 和扩展方法
        *   延迟执行的作用
            *   `DefaultIfEmpty`（10.0 新增）
        *   立即执行的作用
            *   [为 `[First/Last/Single]OrDefault` 方法设置默认值（10 新增）](#index_split_011.html#p573)
    *   返回 LINQ 查询的结果
        *   通过立即执行返回 LINQ 结果
    *   将 LINQ 查询应用于集合对象
        *   访问包含的子对象



# 将 LINQ 查询应用于非泛型集合
- 使用 `OfType<T>()` 筛选数据

## 探究 C# LINQ 查询运算符
- 基本选择语法
- 获取数据子集
- 数据分页
- 使用范围进行数据分页（10.0 新增）
- 使用区块进行数据分页（10.0 新增）
- 投影新数据类型
- 投影到不同数据类型
- 使用 `Enumerable` 获取计数
- 获取非枚举计数（10.0 新增）
- 反转结果集
- 排序表达式
- 将 LINQ 用作更优的维恩图工具
  - 使用选择器绘制维恩图（10.0 新增）
- 删除重复项
  - 使用选择器删除重复项（10.0 新增）
- LINQ 聚合操作
  - 使用选择器进行聚合（10.0 新增）

## LINQ 查询语句的内部表示
- 使用查询运算符构建查询表达式（重访）
- 使用 `Enumerable` 类型和 Lambda 表达式构建查询表达式
- 使用 `Enumerable` 类型和匿名方法构建查询表达式
- 使用 `Enumerable` 类型和原始委托构建查询表达式

## 小结
- 小结

##### 第 14 章：进程、应用程序域和加载上下文
## Windows 进程的角色
- 线程的角色

## 使用 .NET Core 与进程交互
- 枚举正在运行的进程
- 调查特定进程
- 调查进程的线程集
- 调查进程的模块集
- 以编程方式启动和停止进程
- 使用 `ProcessStartInfo` 类控制进程启动
- 利用 `ProcessStartInfo` 使用操作系统谓词

## 理解 .NET 应用程序域
- `System.AppDomain` 类
- 与默认应用程序域交互
- 枚举已加载的程序集

## 使用应用程序加载上下文进行程序集隔离
- 使用应用程序加载上下文进行程序集隔离

## 总结进程、应用程序域和加载上下文
- 总结进程、应用程序域和加载上下文

## 小结
- 小结

##### 第 15 章：多线程、并行和异步编程
## 进程/应用程序域/上下文/线程的关系
- 并发问题
- 线程同步的角色

## `System.Threading` 命名空间
- `System.Threading` 命名空间

## `System.Threading.Thread` 类
- `System.Threading.Thread` 类

## 获取当前执行线程的统计信息
- `Name` 属性
- `Priority` 属性

## 手动创建辅助线程
- 使用 `ThreadStart` 委托
- 使用 `ParameterizedThreadStart` 委托
- `AutoResetEvent` 类
- 前台线程和后台线程

## 并发问题
- 使用 C# `lock` 关键字进行同步
- 使用 `System.Threading.Monitor` 类型进行同步
- 使用 `System.Threading.Interlocked` 类型进行同步

## 使用定时器回调进行编程
- 使用独立弃元（7.0 新增）

## 理解 `ThreadPool`
- 理解 `ThreadPool`

## 使用任务并行库进行并行编程
- `System.Threading.Tasks` 命名空间
- `Parallel` 类的角色
- 使用 `Parallel` 类进行数据并行
- 在辅助线程上访问 UI 元素
- `Task` 类
- 处理取消请求
- 使用 `Parallel` 类进行任务并行

## 并行 LINQ 查询 (PLINQ)
- 选择加入 PLINQ 查询
- 取消 PLINQ 查询

## 使用 `async`/`await` 模式的异步调用
- 初探 C# `async` 和 `await` 关键字（7.1、9.0 更新）
- SynchronizationContext 与 `async`/`await`
- `ConfigureAwait` 的角色
- 异步方法的命名约定
- 不返回数据的异步方法
  - 异步 void 方法
  - 使用 `Task` 的异步 void 方法
- 具有多个等待的异步方法
- 从同步方法调用异步方法
- 在 `catch` 和 `finally` 块中使用 Await
- 通用化异步返回类型（7.0 新增）
- 使用 `async`/`await` 的局部函数（7.0 新增）
- 取消 `async`/`await` 操作
  - 使用 `WaitAsync()` 取消 `async`/`await` 操作（10.0 新增）
  - 在同步调用中取消 `async`/`await` 操作
- 异步流（8.0 新增）
- `Parallel.ForEachAsync()` 方法（10.0 新增）
- 使用 `async`/`await` 更新书籍阅读器应用
- 总结 `async` 和 `await`

## 小结
- 小结

##### 第 16 章：构建和配置类库
## 定义自定义命名空间（10.0 更新）
- 使用完全限定名称解决名称冲突



# 使用别名解决名称冲突
- 创建嵌套命名空间
- 使用 Visual Studio 2022 更改根命名空间
- 使用项目文件更改根命名空间

## .NET 程序集的作用
- 程序集促进代码复用
- 程序集建立类型边界
- 程序集是可版本化的单元
- 程序集是自描述的

## 理解 .NET 程序集的格式
- 安装 C++ 分析工具
- 操作系统（Windows）文件头
- CLR 文件头
- CIL 代码、类型元数据和程序集清单
- 可选的程序集资源

## 类库与控制台应用程序

## .NET Standard 与 .NET (Core) 类库

## 使用配置文件配置应用程序
- 多个配置文件
- 使用对象（更新至 10.0）
- 其他配置选项

## 构建和使用 .NET 类库
- 探索清单
- 探索 CIL
- 探索类型元数据
- 构建 C# 客户端应用程序
- 构建 Visual Basic 客户端应用程序
- 跨语言继承的实际应用
- 向其他程序集公开内部类型
  - 使用程序集特性
  - 使用项目文件

##### NuGet 与 .NET Core
- 使用 NuGet 打包程序集
- 引用 NuGet 包

## 发布控制台应用程序（更新至 .NET 5/6）
- 发布框架依赖型应用程序
- 发布独立应用程序
  - 将独立应用程序发布为单个文件

##### .NET 如何定位程序集

#### 总结

##### 第 17 章：类型反射、后期绑定、特性和动态类型

##### 类型元数据的必要性
- 查看 `EngineStateEnum` 枚举的（部分）元数据
- 查看 `Car` 类型的（部分）元数据
- 检查 `TypeRef`
- 记录定义程序集
- 记录引用的程序集
- 记录字符串字面量

##### 理解反射
- `System.Type` 类
- 使用 `System.Object.GetType()` 获取类型引用
- 使用 `typeof()` 获取类型引用
- 使用 `System.Type.GetType()` 获取类型引用

##### 构建自定义元数据查看器
- 反射方法
- 反射字段和属性
- 反射已实现的接口
- 显示各种杂项
- 添加顶级语句
- 反射静态类型
- 反射泛型类型
- 反射方法参数和返回值

##### 动态加载程序集

###### 反射框架程序集

##### 理解后期绑定
- `System.Activator` 类
- 调用无参数方法
- 调用带参数的方法

## 理解 .NET 特性的作用
- 特性消费者
- 在 C# 中应用特性
- C# 特性简写表示法
- 为特性指定构造函数参数
- `Obsolete` 特性的实际应用

## 构建自定义特性
- 应用自定义特性
- 命名属性语法
- 限制特性使用

## 程序集级特性
- 为程序集特性使用单独的文件

## 使用项目文件管理程序集特性

## 使用早期绑定反射特性

## 使用后期绑定反射特性

## 全面理解反射、后期绑定和自定义特性

## 构建可扩展应用程序
- 构建多项目 `ExtendableApp` 解决方案
  - 使用 CLI 创建解决方案和项目
    - 在项目文件中添加 `PostBuild` 事件
  - 使用 Visual Studio 创建解决方案和项目
    - 设置项目生成依赖项
    - 添加 `PostBuild` 事件
- 构建 `CommonSnappableTypes.dll`
- 构建 C# 插件
- 构建 Visual Basic 插件
- 为 `ExtendableApp` 添加代码

## C# `dynamic` 关键字的作用
- 调用动态声明数据的成员
- `dynamic` 关键字的作用域
- `dynamic` 关键字的限制
- `dynamic` 关键字的实际用途

## 动态语言运行时的作用
- 表达式树的作用



# 表达式树的动态运行时查找

- 使用动态类型简化后期绑定调用
  - 利用 `dynamic` 关键字传递参数
- 总结

#### 第 18 章：理解 CIL 与动态程序集的作用

- 学习 CIL 语法的动机
- 审视 CIL 指令、特性与操作码
  - CIL 指令的作用
  - CIL 特性的作用
  - CIL 操作码的作用
  - CIL 操作码与 CIL 助记符的区别
- 压栈与出栈：CIL 基于栈的本质
- 理解往返工程
  - CIL 代码标签的作用
  - 与 CIL 交互：修改 `*.il` 文件
  - 使用 `ILASM.EXE` 编译 CIL 代码
  - 使用 `Microsoft.NET.Sdk.il` 项目编译 CIL 代码
- 理解 CIL 指令与特性
  - 在 CIL 中指定外部引用的程序集
  - 在 CIL 中定义当前程序集
  - 在 CIL 中定义命名空间
  - 在 CIL 中定义类类型
  - 在 CIL 中定义与实现接口
  - 在 CIL 中定义结构体
  - 在 CIL 中定义枚举
  - 在 CIL 中定义泛型
  - 编译 `CILTypes.il` 文件
- .NET 基类库、C# 与 CIL 数据类型映射
- 在 CIL 中定义类型成员
  - 在 CIL 中定义字段数据
  - 在 CIL 中定义类型构造函数
  - 在 CIL 中定义属性
  - 定义成员参数
- 审视 CIL 操作码
  - `.maxstack` 指令
  - 在 CIL 中声明局部变量
  - 在 CIL 中将参数映射到局部变量
  - 隐藏的 `this` 引用
  - 在 CIL 中表示迭代结构
  - CIL 的最终总结
- 理解动态程序集
  - 探索 `System.Reflection.Emit` 命名空间
  - `System.Reflection.Emit.ILGenerator` 的作用
  - 发出动态程序集
  - 发出程序集与模块集
  - `ModuleBuilder` 类型的作用
  - 发出 `HelloClass` 类型与 `String` 成员变量
  - 发出构造函数
  - 发出 `SayHello()` 方法
  - 使用动态生成的程序集
- 总结

#### 第 19 章：文件 I/O 与对象序列化

- 探索 `System.IO` 命名空间
  - `Directory(Info)` 与 `File(Info)` 类型
    - 抽象的 `FileSystemInfo` 基类
  - 使用 `DirectoryInfo` 类型
    - 使用 `DirectoryInfo` 类型枚举文件
    - 使用 `DirectoryInfo` 类型创建子目录
  - 使用 `Directory` 类型
  - 使用 `DriveInfo` 类类型
  - 使用 `FileInfo` 类
    - `FileInfo.Create()` 方法
    - `FileInfo.Open()` 方法
    - `FileInfo.OpenRead()` 与 `FileInfo.OpenWrite()` 方法
    - `FileInfo.OpenText()` 方法
    - `FileInfo.CreateText()` 与 `FileInfo.AppendText()` 方法
  - 使用 `File` 类型
    - 其他以文件为中心的成员
  - 抽象的 `Stream` 类
    - 使用 `FileStreams`
  - 使用 `StreamWriters` 与 `StreamReaders`
    - 写入文本文件
    - 从文本文件读取
    - 直接创建 `StreamWriter`/`StreamReader` 类型
  - 使用 `StringWriters` 与 `StringReaders`
  - 使用 `BinaryWriters` 与 `BinaryReaders`
  - 以编程方式监视文件
  - 理解对象序列化
    - 对象图的作用
    - 创建示例类型与顶级语句
    - 可扩展标记语言 (XML)
      - 使用 `XmlSerializer` 进行序列化与反序列化
        - 控制生成的 XML 数据
        - 使用 `XmlSerializer` 序列化对象
        - 序列化对象集合
        - 反序列化对象与对象集合
    - JavaScript 对象表示法 (JSON) 序列化
      - 使用 `System.Text.Json` 进行序列化与反序列化
        - 控制生成的 JSON 数据
        - 使用 `JsonSerializer` 序列化对象
          - 包含字段
          - 美化打印 JSON
          - PascalCase 或 camelCase 格式的 JSON
          - 使用 `JsonSerializer` 忽略循环引用（新增于 .NET 10）
          - 使用 `JsonSerializer` 处理数字
          - JSON 属性排序（新增于 .NET 10）
          - 支持 `IAsyncEnumerable`（新增于 .NET 10）
          - 流式序列化
          - 流式反序列化
          - 使用 `JsonSerializerOptions` 的潜在性能问题



# JsonSerializer 的 Web 默认值
## JsonSerializer 的常规默认值
## 序列化对象集合
## 反序列化对象及对象集合
## JsonConverters
#### 总结

##### 第 20 章：使用 ADO.NET 进行数据访问
## ADO.NET 与 ADO 对比
## 理解 ADO.NET 数据提供程序
### ADO.NET 数据提供程序
## System.Data 命名空间的类型
### IDbConnection 接口的作用
### IDbTransaction 接口的作用
### IDbCommand 接口的作用
### IDbDataParameter 与 IDataParameter 接口的作用
### IDbDataAdapter 与 IDataAdapter 接口的作用
### IDataReader 与 IDataRecord 接口的作用
## 使用接口抽象数据提供程序
## 安装 SQL Server 与 Azure Data Studio
### 安装 SQL Server
#### 在 Docker 容器中安装 SQL Server
##### 拉取镜像并运行 SQL Server 2019
#### 安装 SQL Server 2019
### 安装 SQL Server IDE
### 连接到 SQL Server
#### 连接到 Docker 容器中的 SQL Server
#### 连接到 SQL Server LocalDb
#### 连接到任何其他 SQL Server 实例
## 还原 AutoLot 数据库备份
### 将备份文件复制到容器中
### 使用 SSMS 还原数据库
#### 将数据库还原到 SQL Server（Docker）
#### 将数据库还原到 SQL Server（Windows）
### 使用 Azure Data Studio 还原数据库
## 创建 AutoLot 数据库
### 创建数据库
### 创建表
#### 创建 Inventory 表
#### 创建 Makes 表
#### 创建 Customers 表
#### 创建 Orders 表
#### 创建 CreditRisks 表
### 创建表关系
#### 创建 Inventory 与 Makes 的关系
#### 创建 Inventory 与 Orders 的关系
#### 创建 Orders 与 Customers 的关系
#### 创建 Customers 与 CreditRisks 的关系
### 创建 GetPetName() 存储过程
### 添加测试记录
#### Makes 记录
#### Inventory 表记录
#### Customer 记录
#### Order 记录
#### CreditRisk 记录
## ADO.NET 数据提供程序工厂模型
### 完整的数据提供程序工厂示例
### 数据提供程序工厂模型的潜在缺点
## 深入探讨连接、命令与数据读取器
### 使用连接对象
#### 使用 ConnectionStringBuilder 对象
### 使用命令对象
### 使用数据读取器
#### 使用数据读取器获取多个结果集
## 使用创建、更新与删除查询
### 创建 Car 和 CarViewModel 类
### 添加 InventoryDal 类
#### 添加构造函数
#### 打开和关闭连接
##### 添加 IDisposable
#### 添加选择方法
#### 插入新车
##### 创建强类型 InsertCar() 方法
### 添加删除逻辑
### 添加更新逻辑
### 使用参数化命令对象
#### 使用 DbParameter 类型指定参数
#### 更新 GetCar 方法
#### 更新 DeleteCar 方法
#### 更新 UpdateCarPetName 方法
#### 更新 InsertAuto 方法
### 执行存储过程
## 创建基于控制台的客户端应用程序
## 理解数据库事务
### ADO.NET 事务对象的关键成员
## 向 InventoryDal 添加事务方法
### 测试数据库事务
## 使用 ADO.NET 执行批量复制
### 探索 SqlBulkCopy 类
### 创建自定义数据读取器
### 执行批量复制
### 测试批量复制
#### 总结

##### 第 21 章：Entity Framework Core 入门
## 对象关系映射器
## 理解 Entity Framework Core 的作用
## Entity Framework 的构建块
### DbContext 类
#### 创建派生的 DbContext
#### 配置 DbContext
#### 设计时 DbContext 工厂
#### OnModelCreating
#### 保存更改
##### 事务与保存点支持



# Entity Framework Core 目录

- 显式事务与执行策略
- 保存/已保存更改事件
- DbSet<T> 类
- ChangeTracker（更改跟踪器）
  - ChangeTracker 事件
    - StateChanged 事件
    - Tracked 事件
  - 重置 DbContext 状态
- 实体
  - 实体属性与数据库列
  - 表映射方案
    - 每个层次结构一张表（TPH）映射
    - 每个类型一张表（TPT）映射
  - 导航属性与外键
    - 缺失的外键属性
    - 一对多关系
    - 一对一关系
    - 多对多关系
      - EF Core 5 之前的多对多关系
    - 级联行为
      - 可选关系
      - 必需关系
  - 实体约定
    - 将属性映射到列
    - 重写 EF Core 约定
  - Entity Framework 数据注解
    - 注解与导航属性
  - Fluent API
    - 类与属性方法
      - 类与属性映射
      - 键与索引
      - 字段大小与可空性
      - 默认值
      - RowVersion/并发令牌
      - SQL Server 稀疏列
      - 计算列
      - 检查约束
    - 一对多关系
    - 一对一关系
    - 多对多关系
    - 从迁移中排除实体
    - 使用 IEntityTypeConfiguration 类
  - 约定、注解与 Fluent API，天哪！
- 拥有的实体类型
- 查询类型
  - 灵活的查询/表映射
- 查询执行
  - 混合客户端-服务器评估
- 跟踪查询与非跟踪查询
- Code First 与 Database First
- EF Core 全局工具 CLI 命令
  - 迁移命令
    - Add 命令
    - Remove 命令
    - List 命令
    - Bundle 命令
    - Script 命令
  - 数据库命令
    - Drop 命令
    - Database Update 命令
  - DbContext 命令
    - DbContext Scaffold 命令
    - DbContext Optimize 命令
- 总结

##### 第 22 章：探索 Entity Framework Core

## 创建记录

- 实体状态
- 使用 Add 添加单条记录
- 使用 Attach 添加单条记录
- 一次添加多条记录
- 添加记录时标识列的注意事项
- 添加对象图
- 添加多对多记录
- 添加示例记录

## 清除示例数据

- 清除示例数据

## 查询数据

- 获取所有记录
- 筛选记录
- 排序记录
  - 反向排序记录
- 分页
- 检索单条记录
  - 使用 First
  - 使用 Last
  - 使用 Single
  - 使用 Find
- 聚合方法
- Any() 和 All()
- 从存储过程获取数据

## 查询相关数据

- 预先加载
  - 筛选后的 Include
  - 使用拆分查询的预先加载
  - 多对多查询
- 显式加载
- 延迟加载

## 更新记录

- 实体状态
- 更新跟踪实体
- 更新非跟踪实体

## 删除记录

- 实体状态
- 删除跟踪记录
- 删除非跟踪实体
- 捕获级联删除失败

## 值得注意的 EF Core 功能

- 全局查询筛选器
  - 导航属性上的全局查询筛选器
  - 使用全局查询筛选器的显式加载
- 使用 LINQ 的原始 SQL 查询
- 投影
- 处理数据库生成的值
- 并发检查
- 连接弹性
- 数据库函数映射
- EF



# 函数
- 语句批处理
- 值转换器
- 影子属性
- SQL Server 时态表支持
  - 配置时态表
  - 主表与历史表的交互
  - 查询时态表
  - 清理时态表

#### 总结

##### 第 23 章：使用 Entity Framework Core 构建数据访问层
- 创建 AutoLot.Dal 和 AutoLot.Models 项目
- 添加数据库视图
- 搭建 DbContext 和实体
  - 检查结果
- 切换到 Code First
  - 创建 DbContext 设计时工厂
  - 创建初始迁移
  - 应用迁移
- 创建 GlobalUsings 文件
- 创建自定义异常
- 最终确定实体和视图模型
  - 实体
    - BaseEntity 类
    - 拥有的 Person 实体
    - Car (Inventory) 实体
      - 更新 ApplicationDbContext 类
      - CarConfiguration 类
    - Driver 实体
      - 更新 ApplicationDbContext 类
      - DriverConfiguration 类
    - CarDriver 实体
      - 更新 ApplicationDbContext 类
      - CarDriverConfiguration 类
    - Radio 实体
      - 更新 ApplicationDbContext 类
      - RadioConfiguration 类
    - Customer 实体
      - CustomerConfiguration 类
    - Make 实体
      - MakeConfiguration 类
    - CreditRisk 实体
      - CreditRiskConfiguration 类
    - Order 实体
      - OrderConfiguration 类
    - SeriLogEntry 实体
      - 更新 ApplicationDbContext 类
      - SerilogEntryConfiguration 类
  - 视图模型
    - CustomerOrderViewModel
      - 添加 INonPersisted 接口
      - 更新 ApplicationDbContext 类
      - CustomerOrderViewModelConfiguration 类
      - 更新 GlobalUsings.cs 文件
    - TemporalViewModel
- 更新 ApplicationDbContext
  - 添加映射的数据库函数
  - 处理 DbContext 和 ChangeTracker 事件
  - 重写约定
  - 重写 SaveChanges 方法
- 创建下一个迁移并更新数据库
- 使用 EF 迁移创建/更新数据库对象
  - 添加 MigrationHelpers 类
  - 创建并更新迁移
  - 应用迁移
- 添加仓库
  - 添加 IBaseViewRepo 接口
  - 添加 BaseViewRepo 实现
    - 实现读取方法
  - 添加 IBaseRepo 接口
  - 添加 BaseRepo 实现
    - 实现 SaveChanges 方法
    - 实现通用读取方法
    - Add、Update 和 Delete 方法
  - 添加 ITemporalTableBaseRepo 接口
  - 添加 TemporalTableBaseRepo 实现
    - 实现辅助方法
    - 实现时态方法
  - 实体特定仓库接口
    - CarDriver 仓库接口
    - Car 仓库接口
    - CreditRisk 接口
    - CustomerOrderViewModel 仓库接口
    - Customer 仓库接口
    - Driver 仓库接口
    - Make 仓库接口
    - Order 仓库接口
    - Radio 仓库接口
  - 实现实体特定仓库
    - CarDriver 仓库
    - Car 仓库
    - CreditRisk 仓库
    - CustomerOrderViewModel 仓库
    - Customer 仓库
    - Driver 仓库
    - Make 仓库
    - Order 仓库
    - Radio 仓库
  - 更新 GlobalUsings.cs 文件
- 编程式数据库和迁移处理
  - 删除、创建和清理数据库
- 数据初始化
  - 创建示例数据
  - 加载示例数据
- 总结

# 第 24 章：试驾 AutoLot
- 设置试驾



# 创建项目

## 使 AutoLot.Dal 的内部成员对 AutoLot.Dal.Tests 可见

## 添加 GlobalUsings 文件

## 初探 xUnit

### Fact 测试方法

### Theory 测试方法

### 执行测试

## 配置项目和 DbContext 实例

### 创建集成测试辅助类

## 添加 BaseTest 类

### 添加事务性测试执行辅助方法

## 添加 EnsureAutoLotDatabase 测试夹具类

## 添加集成测试类

# 查询数据库

## LINQ 查询

### LINQ 执行

### 获取所有记录

### 筛选记录

### 排序记录

#### 反向排序记录

### 单记录查询

#### 使用 First

#### 使用 Last

#### 使用 Single

### 全局查询过滤器

#### 禁用查询过滤器

#### 导航属性上的查询过滤器

### 预先加载相关数据

#### 拆分相关数据查询

#### 筛选相关数据

### 显式加载相关数据

#### 使用查询过滤器显式加载相关数据

## 时态查询

## 使用 LINQ 进行 SQL 查询

## 聚合方法

## Any() 和 All()

## 从存储过程获取数据

# 创建记录

## 添加单条记录

## 使用 Attach 添加单条记录

## 一次添加多条记录

## 添加对象图

# 更新记录

## 更新已跟踪实体

## 更新未跟踪实体

## 更新记录时的并发检查

# 删除记录

## 删除已跟踪记录

## 删除未跟踪实体

## 捕获级联删除失败

## 删除记录时的并发检查

#### 总结

# 第 25 章：介绍 Windows Presentation Foundation 和 XAML

## WPF 背后的动机

### 统一多样化的 API

### 通过 XAML 实现关注点分离

### 提供优化的渲染模型

### 简化复杂的 UI 编程

## 探究 WPF 程序集

### Application 类的作用

### 构建 Application 类

### 枚举 Windows 集合

### Window 类的作用

#### System.Windows.Controls.ContentControl 的作用

#### System.Windows.Controls.Control 的作用

#### System.Windows.FrameworkElement 的作用

#### System.Windows.UIElement 的作用

#### System.Windows.Media.Visual 的作用

#### System.Windows.DependencyObject 的作用

#### System.Windows.Threading.DispatcherObject 的作用

## 理解 WPF XAML 的语法

### 介绍 Kaxaml

### XAML XML 命名空间和 XAML “关键字”

### 控制类和成员变量的可见性

### XAML 元素、XAML 属性和类型转换器

### 理解 XAML 属性元素语法

### 理解 XAML 附加属性

### 理解 XAML 标记扩展

## 使用 Visual Studio 构建 WPF 应用程序

### WPF 项目模板

### 工具箱和 XAML 设计器/编辑器

### 使用属性窗口设置属性

### 使用属性窗口处理事件

### 在 XAML 编辑器中处理事件

### 文档大纲窗口

### 启用或禁用 XAML 调试器

### 检查 App.xaml 文件

### 将窗口 XAML 标记映射到 C# 代码

### BAML 的作用

### 揭开 Main() 的神秘面纱

### 与应用程序级数据交互

### 处理 Window 对象的关闭事件

### 拦截鼠标事件

### 拦截键盘事件

#### 总结

##### 第 26 章：WPF 控件、布局、事件和数据绑定

## 核心 WPF 控件概览

### WPF 墨迹控件

### WPF 文档控件

### WPF 通用对话框

## Visual Studio WPF 设计器简述

### 使用 Visual Studio 处理 WPF 控件

### 使用文档大纲编辑器

## 使用面板控制内容布局

### 在 Canvas 面板中定位内容

### 在 WrapPanel 面板中定位内容



*   在 StackPanel 面板中定位内容
    *   在 Grid 面板中定位内容
        *   设置 Grid 列和行的大小
    *   使用 GridSplitter 类型的 Grid
    *   在 DockPanel 面板中定位内容
    *   为面板类型启用滚动
    *   使用 Visual Studio 设计器配置面板
*   使用嵌套面板构建窗口框架
    *   构建菜单系统
    *   可视化构建菜单
    *   构建工具栏
    *   构建状态栏
    *   最终确定 UI 设计
    *   实现 MouseEnter/MouseLeave 事件处理程序
    *   实现拼写检查逻辑
*   理解 WPF 命令
    *   内置命令对象
    *   将命令连接到 Command 属性
    *   将命令连接到任意操作
    *   使用打开和保存命令
*   理解路由事件
    *   路由冒泡事件的作用
    *   继续或停止冒泡
    *   路由隧道事件的作用
*   深入了解 WPF API 和控件
    *   使用 TabControl
*   构建 Ink API 选项卡
    *   设计工具栏
    *   RadioButton 控件
    *   添加保存、加载和删除按钮
    *   添加 InkCanvas 控件
    *   预览窗口
    *   处理 Ink API 选项卡的事件
    *   向工具箱添加控件
    *   InkCanvas 控件
    *   ComboBox 控件
    *   保存、加载和清除 InkCanvas 数据
*   介绍 WPF 数据绑定模型
    *   构建数据绑定选项卡
    *   建立数据绑定
    *   DataContext 属性
    *   格式化绑定数据
    *   使用 IValueConverter 进行数据转换
    *   在代码中建立数据绑定
    *   构建 DataGrid 选项卡
*   理解依赖属性的作用
    *   检查现有的依赖属性
    *   关于 CLR 属性包装器的重要说明
*   构建自定义依赖属性
    *   添加数据验证例程
    *   响应属性更改
*   总结
*   第 27 章：WPF 图形渲染服务
*   理解 WPF 的图形渲染服务
    *   WPF 图形渲染选项
*   使用形状渲染图形数据
    *   向 Canvas 添加矩形、椭圆和线条
    *   从 Canvas 移除矩形、椭圆和线条
    *   使用折线和多边形
    *   使用路径
        *   路径建模“迷你语言”
*   WPF 画刷和笔
    *   使用 Visual Studio 配置画刷
    *   在代码中配置画刷
    *   配置笔
*   应用图形变换
    *   初识变换
    *   变换 Canvas 数据
*   使用 Visual Studio 变换编辑器
    *   构建初始布局
    *   在设计时应用变换
    *   在代码中变换 Canvas
*   使用 Drawing 和 Geometry 渲染图形数据
    *   使用 Geometry 构建 DrawingBrush
    *   使用 DrawingBrush 进行绘制
    *   在 DrawingImage 中包含 Drawing 类型
*   使用矢量图像
    *   将示例矢量图形文件转换为 XAML
    *   将图形数据导入 WPF 项目
    *   与标志交互
*   使用可视化层渲染图形数据
    *   Visual 基类及其派生子类
    *   初识 DrawingVisual 类的使用
    *   将可视化数据渲染到自定义布局管理器
    *   响应命中测试操作
*   总结
*   第 28 章：WPF 资源、动画、样式和模板
*   理解 WPF 资源系统
    *   使用二进制资源
        *   在项目中包含松散资源文件
        *   配置松散资源
        *   以编程方式加载图像
        *   嵌入应用程序资源
*   使用对象（逻辑）资源
    *   Resources 属性的作用
    *   定义窗口级资源
    *   {StaticResource} 标记扩展
    *   {DynamicResource} 标记扩展
    *   应用程序级资源
    *   定义合并资源字典
    *   定义仅包含资源的程序集
*   理解 WPF 的动画服务
    *   动画类类型的作用



*   To、From 和 By 属性
    *   Timeline 基类的作用
    *   在 C# 代码中创作动画
    *   控制动画的节奏
    *   反转和循环播放动画
*   在 XAML 中创作动画
    *   Storyboard 的作用
    *   事件触发器的作用
    *   使用离散关键帧的动画
*   理解 WPF 样式的作用
    *   定义和应用样式
    *   覆盖样式设置
    *   TargetType 对样式的影响
    *   对现有样式进行子类化
    *   使用触发器定义样式
    *   使用多个触发器定义样式
    *   动画样式
    *   以编程方式分配样式
*   逻辑树、可视化树和默认模板
    *   以编程方式检查逻辑树
    *   以编程方式检查可视化树
    *   以编程方式检查控件的默认模板
*   使用触发器框架构建控件模板
    *   将模板作为资源
    *   使用触发器整合视觉提示
    *   {TemplateBinding} 标记扩展的作用
    *   ContentPresenter 的作用
    *   将模板整合到样式中
*   总结
*   第 29 章：WPF 通知、验证、命令和 MVVM
    *   介绍 Model-View-ViewModel
        *   模型（Model）
        *   视图（View）
        *   视图模型（View Model）
        *   贫血模型或贫血视图模型
    *   WPF 绑定通知系统
        *   可观察模型和集合
        *   添加绑定和数据
        *   以编程方式更改车辆数据
        *   可观察模型
            *   使用 nameof
        *   可观察集合
            *   使用 ObservableCollections 类
            *   实现脏标记
            *   通过 UI 交互更新源
        *   总结通知与可观察对象
    *   WPF 验证
        *   为验证示例更新示例
        *   Validation 类
        *   验证选项
            *   异常时通知
            *   IDataErrorInfo
            *   INotifyDataErrorInfo
            *   实现支持代码
                *   使用 INotifyDataErrorInfo 进行验证
                *   结合 IDataErrorInfo 与 INotifyDataErrorInfo 进行验证
                *   显示所有错误
                *   将支持代码移至基类
        *   在 WPF 中利用数据注解
            *   向模型添加数据注解
            *   检查基于数据注解的验证错误
        *   自定义 ErrorTemplate
        *   总结验证
    *   创建自定义命令
        *   实现 ICommand 接口
        *   添加 ChangeColorCommand
            *   将命令附加到 CommandManager
            *   更新 MainWindow.xaml.cs
            *   更新 MainWindow.xaml
            *   测试应用程序
        *   创建 CommandBase 类
        *   添加 AddCarCommand 类
            *   更新 MainWindow.xaml.cs
            *   更新 MainWindow.xaml
            *   更新 ChangeColorCommand
        *   RelayCommand
            *   创建基础 RelayCommand
            *   创建 RelayCommand<T>
            *   更新 MainWindow.xaml.cs
            *   添加并实现“删除车辆”按钮
        *   总结命令
    *   将代码和数据迁移到视图模型
        *   移动 MainWindow.xaml.cs 中的代码
        *   更新 MainWindow 的代码和标记
        *   更新控件标记
        *   总结视图模型
    *   为 MVVM 更新 AutoLot.Dal
    *   总结
*   第 30 章：介绍 ASP.NET Core
    *   回顾 ASP.NET MVC
        *   介绍 MVC 模式
            *   模型（Model）
            *   视图（View）
            *   控制器（Controller）
        *   ASP.NET Core 与 MVC 模式
    *   ASP.NET Core 与 .NET Core
        *   一个框架，多种用途
    *   创建并配置解决方案和项目
        *   使用 Visual Studio 2022
            *   创建解决方案和项目
            *   添加 AutoLot.Models 和 AutoLot.Dal
            *   添加项目引用
            *   添加 NuGet 包
        *   使用命令行
        *   更新 Entity Framework Core 包引用
        *   为所有项目禁用可为空引用类型



# 在每个项目中创建 GlobalUsing.cs 类

## 运行 ASP.NET Core 应用程序

### 使用 Visual Studio

### 使用 Visual Studio Code

### 使用命令行或终端窗口

### 调试时更改代码

### 调试 ASP.NET Core 应用程序

#### 使用 Visual Studio 附加进程

#### 使用 Visual Studio Code 附加进程

### 更新 AutoLot.Api 和 AutoLot.Web 的 Kestrel 端口

## MVC/Web API 中的 ASP.NET Core 概念

### 约定优于配置

#### 命名约定

### 控制器与操作（基于 MVC 的 Web 应用和 RESTful 服务）

#### Controller 类

#### ControllerBase 类

#### 操作

#### 防伪令牌

##### 选择启用（MVC 风格 Web 应用）

##### 选择退出（Razor Page Web 应用）

### 目录结构约定

#### Controllers 文件夹

#### Views 文件夹

##### Shared 文件夹

#### Pages 文件夹

##### Shared 文件夹

#### Areas 文件夹

#### wwwroot 文件夹

### 路由

#### URL 模式与路由令牌

##### 处理重复的 C# 方法签名

##### 自定义路由令牌

##### 路由令牌约束

#### 传统路由（MVC 风格 Web 应用）

##### 区域路由

##### 命名路由

#### 属性路由（MVC 风格 Web 应用和 RESTful 服务）

#### Razor Page 路由

#### 路由与 HTTP 动词

##### MVC 风格 Web 应用属性路由中的 HTTP 动词

##### RESTful 服务路由中的 HTTP 动词

##### Razor Page 路由中的 HTTP 动词

#### 使用路由进行重定向

### 模型绑定

#### ModelState 字典

##### 向 ModelState 字典添加自定义错误

##### 清空 ModelState 字典

#### 隐式模型绑定

#### 显式模型绑定

#### 属性模型绑定

#### 处理属性名称前缀

#### 防止过度提交

#### 在 ASP.NET Core 中控制模型绑定源

### 模型验证

#### 显式模型验证

### 筛选器

#### 授权筛选器

#### 资源筛选器

#### 操作筛选器

#### 页面筛选器

#### 异常筛选器

#### 结果筛选器

#### 总结

##### 第 31 章：深入探索 ASP.NET Core

## ASP.NET Core 的新特性

## Razor Pages

### Razor Page 文件

### PageModel 类

### 页面处理程序方法

## 环境感知

### 确定运行时环境

## WebAppBuilder 与 WebApp

### 使用 RESTful 服务的 Program.cs 文件

### 使用 MVC 风格应用程序的 Program.cs 文件

### 使用基于 Razor Page 的应用程序的 Program.cs 文件

## 应用程序配置

## 内置依赖注入

### 向依赖注入容器添加 Web 应用支持

### 向 DI 容器添加派生的 DbContext 类

### 向依赖注入容器添加自定义服务

### 依赖层次结构

### 注入依赖项

### 在 Program.cs 中获取依赖项

### 构建共享数据服务

#### 接口

#### AutoLot.Dal 直接实现

#### API 初始实现

#### 将数据服务添加到 DI 容器

## ASP.NET Core 中的选项模式

### 使用选项模式

## HTTP 客户端工厂

### 基本用法

### 命名客户端

### 类型化客户端

### AutoLot API 服务包装器

#### 更新应用程序配置

#### 创建 ApiServiceSettings 类

#### 注册 ApiServiceSettings 类

#### API 服务包装器基类与接口

##### IApiServiceWrapperBase 接口

##### ApiServiceWrapperBase 类

###### 在构造函数中配置 HttpClient

###### 内部支持方法

- Post 和 Put 辅助方法
- HTTP Delete 辅助方法调用

###### HTTP Get 调用



# HTTP Post 调用
# HTTP Put 调用
# HTTP Delete 调用
# 实体特定接口
# 实体特定类
# 完成 API 数据服务
## 完成 ApiDataServiceBase 类
## 完成实体特定类
# 部署 ASP.NET Core 应用程序
# 轻量级模块化 HTTP 请求管道
# 日志记录
## 使用 Serilog 添加日志记录
### 日志记录设置
### 日志记录配置
## AutoLot 日志记录框架
### IAppLogging 接口
### AppLogging 类
### 最终配置
## 向数据服务添加日志记录
### 更新基类
### 更新实体特定数据服务类
## 测试驱动日志记录框架
# 字符串工具类
#### 总结
##### 第 32 章：使用 ASP.NET Core 构建 RESTful 服务
## 介绍 ASP.NET Core RESTful 服务
## 使用 RESTful 服务的控制器操作
### 格式化的 JSON 响应结果
#### 配置 JSON 处理
### ApiController 特性
#### 特性路由要求
#### 自动 400 响应
#### 绑定源参数推断
#### 错误状态码的问题详情
#### 重置设置
## API 版本控制
### Microsoft 的 REST API 指南
### 添加版本控制 NuGet 包
#### ApiVersion 类
### 添加 API 版本支持
#### 更新顶层语句
#### API 版本与命名约定更新
### API 版本特性
### 版本交错
#### 控制器拆分
### 查询字符串版本请求与路由
#### 特性优先级
### 在请求中获取 API 版本
### URL 段版本控制的路由更新
#### URL 段版本控制与版本状态值
### 弃用版本
### 不支持的版本请求
### 添加 API 版本浏览器
## 更新 Swagger/OpenAPI 设置
### 添加 XML 文档文件
### 应用程序的 Swagger 设置
### SwaggerDefaultValues 操作过滤器
### ConfigureSwaggerOptions 类
### 更新 SwaggerGen() 调用
### 更新 UseSwaggerUI() 调用
### 在 Swagger UI 中查看结果
### API 端点的附加文档选项
## 构建 BaseCrudController
### 构造函数
### Get 方法
### UpdateOne 方法
### AddOne 方法
### DeleteOne 方法
## CarsController
## 其余控制器
##### 异常过滤器
### 创建 CustomExceptionFilter
#### 应用过滤器
### 测试异常过滤器
## 添加跨域请求支持
### 创建 CORS 策略
### 将 CORS 策略添加到 HTTP 管道处理中
## 基本身份验证
### 添加并配置安全信息
### 构建基本身份验证处理器
### 注册基本身份验证处理器并保护控制器
#### 总结
##### 第 33 章：使用 MVC 构建 Web 应用程序
## 介绍 ASP.NET Core 中的“V”
### ViewResult 与操作方法
### Razor 视图引擎与 Razor 语法
###### 视图
#### Views 目录
##### Shared 目录
##### DisplayTemplates 文件夹
###### DateTime 显示模板
###### Car 显示模板
###### 带颜色的 Car 显示模板
##### EditorTemplates 文件夹
###### Car 编辑模板
#### 视图 CSS 隔离
### 布局
#### 为视图指定布局
### 分部视图
### 将布局拆分为分部视图
#### 创建分部视图
##### Head 分部视图
##### Menu 分部视图
##### JavaScript 文件分部视图
### 向视图发送数据
#### 强类型视图与视图模型
#### ViewBag、ViewData 和 TempData
#### 注入数据
## 管理客户端库



*   将库管理器安装为 .NET 全局工具
    *   向 AutoLot.Mvc 添加客户端库
        *   添加 libman.json 文件
            *   Visual Studio
            *   命令行
        *   更新 libman.json 文件
        *   更新 JavaScript 和 CSS 引用
    *   打包与压缩
        *   打包
        *   压缩
        *   WebOptimizer 解决方案
            *   添加并配置 WebOptimizer
            *   更新 _ViewImports.cshtml
    *   控制器
        *   HomeController
        *   BaseCrudController
            *   IndexAsync 方法
            *   DetailsAsync 方法
            *   CreateAsync 操作方法
                *   Get 方法
                *   Post 方法
            *   EditAsync 操作方法
                *   Get 方法
                *   Post 方法
            *   DeleteAsync 操作方法
                *   Delete Get 方法
                *   Delete Post 方法
            *   使用 BindProperty
        *   CarsController
    *   区域
        *   区域路由
        *   MakesController 区域控制器
        *   _ViewImports 和 _ViewStart
    *   标记帮助程序
        *   启用标记帮助程序
        *   表单标记帮助程序
            *   Cars 创建表单
        *   表单操作按钮/图像标记帮助程序
        *   锚点标记帮助程序
        *   输入标记帮助程序
        *   文本区域标记帮助程序
        *   选择标记帮助程序
        *   验证标记帮助程序
        *   环境标记帮助程序
        *   链接标记帮助程序
        *   脚本标记帮助程序
        *   图像标记帮助程序
    *   自定义标记帮助程序
        *   设置基础
            *   更新 Program.cs
        *   创建基类
        *   项目详情标记帮助程序
        *   项目删除标记帮助程序
        *   项目编辑标记帮助程序
        *   项目创建标记帮助程序
        *   项目列表标记帮助程序
        *   使自定义标记帮助程序可见
    *   HTML 帮助程序
        *   DisplayFor HTML 帮助程序
        *   DisplayForModel HTML 帮助程序
        *   EditorFor 和 EditorForModel HTML 帮助程序
    *   Car 视图
        *   Car 列表分部视图
        *   Index 视图
        *   ByMake 视图
        *   Details 视图
        *   Create 视图
        *   Edit 视图
        *   Delete 视图
    *   视图组件
        *   服务器端代码
        *   构建分部视图
        *   调用视图组件
        *   更新菜单
    *   自定义验证特性
        *   搭建舞台
            *   视图模型
            *   视图
            *   验证操作方法
            *   验证菜单项
        *   服务器端验证
            *   MustBeGreaterThanZero 验证特性
            *   MustNotBeGreaterThan 验证特性
        *   客户端验证
            *   客户端错误格式化
            *   MustBeGreaterThanZero 验证特性
            *   MustNotBeGreaterThan 验证特性
        *   更新验证脚本分部
    *   通用数据保护条例支持
        *   添加 Cookie 策略支持
        *   Cookie 支持分部视图
        *   用于接受/撤回 Cookie 策略同意的菜单支持
    *   完成管理区域
    *   同时运行 AutoLot.Mvc 和 AutoLot.Api
        *   使用 Visual Studio
        *   使用命令行
    *   总结
*   第 34 章：使用 Razor Pages 的 Web 应用程序
    *   Razor Page 的结构
        *   Razor Page 的 PageModel 类和页面处理程序方法
        *   Razor Page 视图
        *   Razor 视图
            *   _ViewStart 和 _ViewImports 视图
            *   Shared 目录
            *   DisplayTemplates 文件夹
                *   DateTime 显示模板
                *   Car 显示模板
                *   带颜色的 Car 显示模板
            *   EditorTemplates 文件夹
                *   Car 编辑模板
            *   视图 CSS 隔离
            *   布局
            *   注入数据
        *   分部视图
            *   创建分部视图
            *   向分部视图发送数据



### 目录

- ViewBag、ViewData 和 TempData
- 为 AutoLot.Web 添加客户端库
  - 添加 libman.json 文件
    - Visual Studio
    - 命令行
  - 更新 libman.json 文件
  - 更新 JavaScript 和 CSS 引用
- 添加并配置 WebOptimizer
- 标签助手
  - 启用标签助手
  - 表单标签助手
  - 表单操作按钮/图像标签助手
  - 锚点标签助手
- 自定义标签助手
  - 更新 Program.cs
  - 创建基类
  - 项目详情标签助手
  - 项目删除标签助手
  - 项目编辑标签助手
  - 项目创建标签助手
  - 项目列表标签助手
  - 使自定义标签助手可见
- Cars Razor 页面
  - BasePageModel 类
  - Index Razor 页面
    - 汽车列表分部视图
    - Index Razor 页面视图
  - Details Razor 页面
    - Details Razor 页面视图
  - Create Razor 页面
    - Create Razor 页面视图
  - Edit Razor 页面
    - Edit Razor 页面视图
  - Delete Razor 页面
    - Delete Razor 页面视图
- 视图组件
  - 构建分部视图
- 区域
  - 使用 Razor 页面进行区域路由
  - _ViewImports 和 _ViewStart
  - Makes Razor 页面
    - Make 显示模板
    - Make 编辑器模板
    - Index Razor 页面
      - Index Razor 页面视图
    - Details Razor 页面
      - Details Razor 页面视图
    - Create Razor 页面
      - Create Razor 页面视图
    - Edit Razor 页面
      - Edit Razor 页面视图
    - Delete Razor 页面
      - Delete Razor 页面视图
  - 添加区域菜单项
- 自定义验证属性
- 通用数据保护条例支持
  - Cookie 支持分部视图
- 菜单支持接受/撤回 Cookie 政策同意
- 总结
- 索引
