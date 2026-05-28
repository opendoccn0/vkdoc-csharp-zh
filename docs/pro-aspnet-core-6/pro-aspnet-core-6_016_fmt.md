# Razor 组件

顾名思义，Razor 组件依赖于 Razor 方法来注解 HTML 元素。组件的视图部分由 `@code` 段中的语句支持。此组件中的 `@code` 段定义了四个属性，这些属性都带有 `Parameter` 特性，这意味着它们的值将在运行时由父组件提供（我稍后会创建）。为参数提供的值用于组件的视图部分，以显示一系列 `Order` 对象的详细信息。

Blazor 为 Razor 语法添加了表达式。此组件的视图部分包含这个 `button` 元素，它有一个 `@onclick` 特性：

```
...
 OrderSelected.InvokeAsync(o.OrderID))">
@ButtonLabel

...
```

这告诉 Blazor 当用户点击按钮时如何响应。在此例中，表达式告诉 Razor 调用 `OrderSelected` 属性的 `InvokeAsync` 方法。这就是表格与 Blazor 应用程序其余部分通信的方式，随着我构建更多功能，这一点将变得更加清晰。

> **提示**
> 我将在本书的第 4 部分深入介绍 Blazor，因此如果你觉得本章中的 Razor 组件难以立即理解，不必担心。SportsStore 示例的目的是展示整体开发流程，即使个别功能尚未理解也无妨。

下一步是创建一个组件，该组件将从数据库获取 `Order` 数据，并使用 `OrderTable` 组件将其显示给用户。删除 `Orders` 组件中的占位符内容，并将其替换为清单 10-11 中所示的代码和内容。

```
@page "/admin/orders"
@inherits OwningComponentBase

UpdateData())">刷新数据
@code {
public IOrderRepository Repository => Service;
public IEnumerable AllOrders { get; set; } = Enumerable.Empty();
public IEnumerable UnshippedOrders { get; set; }
= Enumerable.Empty();
public IEnumerable ShippedOrders { get; set; }
= Enumerable.Empty();
protected async override Task OnInitializedAsync() {
await UpdateData();
}
public async Task UpdateData() {
AllOrders = await Repository.Orders.ToListAsync();
UnshippedOrders = AllOrders.Where(o => !o.Shipped);
ShippedOrders = AllOrders.Where(o => o.Shipped);
}
public void ShipOrder(int id) => UpdateOrder(id, true);
public void ResetOrder(int id) => UpdateOrder(id, false);
private void UpdateOrder(int id, bool shipValue) {
Order? o = Repository.Orders.FirstOrDefault(o => o.OrderID == id);
if (o != null) {
o.Shipped = shipValue;
Repository.SaveOrder(o);
}
}
}
```

`清单 10-11` `SportsStore/Pages/Admin` 文件夹中 `Orders.razor` 文件的修订内容

Blazor 组件与其他用于 SportsStore 应用程序面向用户部分的应用程序框架构建块不同。组件不处理单个请求，而是可以长期存在，并在较长时间内处理多个用户交互。这需要一种不同的开发风格，尤其是在使用 Entity Framework Core 处理数据时。`@inherits` 表达式确保此组件拥有自己的存储库对象，从而保证其操作与显示给同一用户的其他组件执行的操作分离。并且为了避免重复查询数据库（这在 Blazor 中可能是一个严重问题，正如我在第 4 部分中解释的那样），存储库仅在组件初始化时（即 Blazor 调用 `OnInitializedAsync` 方法时）或用户点击“刷新数据”按钮时使用。

为了向用户显示数据，使用了 `OrderTable` 组件，它被应用为一个 HTML 元素，如下所示：

```
...

...
```

分配给 `OrderTable` 元素特性的值用于设置清单 10-10 中带有 `Parameter` 特性的属性。通过这种方式，可以配置单个组件来呈现两组不同的数据，而无需重复代码和内容。`ShipOrder` 和 `ResetOrder` 方法被用作 `OrderSelected` 特性的值，这意味着当用户点击 `OrderTable` 组件显示的某个按钮时，这些方法会被调用，从而通过存储库更新数据库中的数据。

要查看新功能，请重启 ASP.NET Core，请求 `http://localhost:5000`，并创建一个订单。一旦数据库中至少有一个订单，请求 `http://localhost:5000/admin/orders`，你将看到你创建的订单摘要显示在“未发货订单”表格中。点击“发货”按钮，订单将被更新并移动到“已发货订单”表格，如图 10-3 所示。

![](img/338050_9_En_10_Fig3_HTML.jpg)

`图 10-3` 管理订单

## 添加目录管理

管理更复杂项目集合的惯例是向用户呈现两个界面：一个*列表*界面和一个*编辑*界面，如图 10-4 所示。

![](img/338050_9_En_10_Fig4_HTML.jpg)

`图 10-4` 产品目录的 CRUD UI 草图

这两个界面共同允许用户创建、读取、更新和删除集合中的项目。这些操作统称为 *CRUD*。在本节中，我将使用 Blazor 实现这些界面。

> **提示**
> 开发人员需要如此频繁地实现 CRUD，以至于 Visual Studio 脚手架包含了创建 CRUD 控制器或 Razor 页面的方案。但是，与所有 Visual Studio 脚手架一样，我认为最好学习如何直接创建这些功能，这就是为什么我将在后续章节中为所有 ASP.NET Core 应用程序框架演示 CRUD 操作。

### 扩展存储库

第一步是向存储库添加功能，以允许创建、修改和删除 `Product` 对象。清单 10-12 向 `IStoreRepository` 接口添加了新方法。

```
namespace SportsStore.Models {
public interface IStoreRepository {
IQueryable Products { get; }
void SaveProduct(Product p);
void CreateProduct(Product p);
void DeleteProduct(Product p);
}
}
```

`清单 10-12` 在 `SportsStore/Models` 文件夹的 `IStoreRepository.cs` 文件中添加方法

清单 10-13 向 Entity Framework Core 存储库类添加了这些方法的实现。

```
namespace SportsStore.Models {
public class EFStoreRepository : IStoreRepository {
private StoreDbContext context;
public EFStoreRepository(StoreDbContext ctx) {
context = ctx;
}
public IQueryable Products => context.Products;
public void CreateProduct(Product p) {
context.Add(p);
context.SaveChanges();
}
public void DeleteProduct(Product p) {
context.Remove(p);
context.SaveChanges();
}
public void SaveProduct(Product p) {
context.SaveChanges();
}
}
}
```

`清单 10-13` 在 `SportsStore/Models` 文件夹的 `EFStoreRepository.cs` 文件中实现方法

### 将验证特性应用于数据模型

我希望在用户编辑或创建 `Product` 对象时验证其提供的值，就像我在客户结账流程中所做的那样。在清单 10-14 中，我向 `Product` 数据模型类添加了验证特性。

## 验证方法

Blazor 使用与 ASP.NET Core 其余部分相同的验证方法，但正如您将看到的，它以不同的方式应用验证，以应对 Razor 组件更具交互性的特性。

## 创建列表组件

首先，我将创建一个表格，向用户展示产品列表以及允许检查和编辑产品的链接。将 `Products.razor` 文件的内容替换为清单 10-15 所示的内容。

```razor
@page "/admin/products"
@page "/admin"
@inherits OwningComponentBase

<table class="table table-striped table-bordered">
    <thead>
        <tr>
            <th>ID</th>
            <th>名称</th>
            <th>类别</th>
            <th>价格</th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @if (ProductData?.Count() > 0) {
            @foreach (Product p in ProductData) {
                <tr>
                    <td>@p.ProductID</td>
                    <td>@p.Name</td>
                    <td>@p.Category</td>
                    <td>@p.Price.ToString("c")</td>
                    <td>
                        <NavLink class="btn btn-info btn-sm"
                                 href="@GetDetailsUrl(p.ProductID)">详情</NavLink>
                        <NavLink class="btn btn-warning btn-sm"
                                 href="@GetEditUrl(p.ProductID)">编辑</NavLink>
                    </td>
                </tr>
            }
        } else {
            <tr>
                <td colspan="5" class="text-center">暂无产品</td>
            </tr>
        }
    </tbody>
</table>
<NavLink class="btn btn-primary" href="/admin/products/create">创建</NavLink>

@code {
    public IStoreRepository Repository => Service;
    public IEnumerable<Product> ProductData { get; set; }
        = Enumerable.Empty<Product>();
    protected async override Task OnInitializedAsync() {
        await UpdateData();
    }
    public async Task UpdateData() {
        ProductData = await Repository.Products.ToListAsync();
    }
    public string GetDetailsUrl(long id) => $"/admin/products/details/{id}";
    public string GetEditUrl(long id) => $"/admin/products/edit/{id}";
}
```

**清单 10-15** `SportsStore/Pages/Admin` 文件夹中 `Products.razor` 文件的修订内容

该组件将仓库中的每个 `Product` 对象呈现在表格行中，并附带 `NavLink` 组件，这些组件将导航到提供详细视图和编辑器的组件。还有一个按钮，用于导航到允许创建新 `Product` 对象并将其存储到数据库的组件。重启 ASP.NET Core 并请求 `http://localhost:5000/admin/products`，您将看到图 10-5 所示的内容，尽管 `Products` 组件呈现的所有按钮目前都无法工作，因为我尚未创建它们所指向的组件。

![图 10-5](img/338050_9_En_10_Fig5_HTML.jpg)

**图 10-5** 展示产品列表

## 创建详情组件

详情组件的作用是显示单个 `Product` 对象的所有字段。在 `Pages/Admin` 文件夹中添加一个名为 `Details.razor` 的 Razor 组件，内容如清单 10-16 所示。

```razor
@page "/admin/products/details/{id:long}"
<h3>详情</h3>
<div class="card">
    <div class="card-body">
        <p><strong>ID</strong> @Product?.ProductID</p>
        <p><strong>名称</strong> @Product?.Name</p>
        <p><strong>描述</strong> @Product?.Description</p>
        <p><strong>类别</strong> @Product?.Category</p>
        <p><strong>价格</strong> @Product?.Price.ToString("C")</p>
    </div>
</div>
<NavLink class="btn btn-warning" href="@EditUrl">编辑</NavLink>
<NavLink class="btn btn-secondary" href="/admin/products">返回</NavLink>

@code {
    [Inject]
    public IStoreRepository? Repository { get; set; }
    [Parameter]
    public long Id { get; set; }
    public Product? Product { get; set; }
    protected override void OnParametersSet() {
        Product = Repository?.Products.FirstOrDefault(p => p.ProductID == Id);
    }
    public string EditUrl => $"/admin/products/edit/{Product?.ProductID}";
}
```

**清单 10-16** `SportsStore/Pages/Admin` 文件夹中 `Details.razor` 文件的内容

该组件使用 `Inject` 特性声明它需要 `IStoreRepository` 接口的实现，这是 Blazor 提供对应用程序服务访问权限的方式之一。`Id` 属性的值将从用于导航到该组件的 URL 中填充，并用于从数据库中检索 `Product` 对象。要查看详情视图，请重启 ASP.NET Core，请求 `http://localhost:5000/admin/products`，然后点击其中一个“详情”按钮，如图 10-6 所示。

![图 10-6](img/338050_9_En_10_Fig6_HTML.jpg)

**图 10-6** 显示产品详情

## 创建编辑器组件

创建和编辑数据的操作将由同一个组件处理。在 `Pages/Admin` 文件夹中添加一个名为 `Editor.razor` 的 Razor 组件，内容如清单 10-17 所示。

```razor
@page "/admin/products/edit/{id:long}"
@page "/admin/products/create"
@inherits OwningComponentBase

<style>
    div.validation-message { color: rgb(220, 53, 69); font-weight: 500 }
</style>

<h3>@TitleText 产品</h3>

@if(Product.ProductID != 0) {
    <div class="form-group">
        <label>ID</label>
        <input class="form-control" disabled value="@Product.ProductID" />
    </div>
}

<div class="form-group">
    <label>名称</label>
    <ValidationMessage For="@(() => Product.Name)" />
    <input class="form-control" @bind="Product.Name" />
</div>

<div class="form-group">
    <label>描述</label>
    <ValidationMessage For="@(() => Product.Description)" />
    <textarea class="form-control" @bind="Product.Description"></textarea>
</div>

<div class="form-group">
    <label>类别</label>
    <ValidationMessage For="@(() => Product.Category)" />
    <input class="form-control" @bind="Product.Category" />
</div>

<div class="form-group">
    <label>价格</label>
    <ValidationMessage For="@(() => Product.Price)" />
    <input class="form-control" type="number" step="0.01" @bind="Product.Price" />
</div>

<button class="btn btn-@ThemeColor" @onclick="SaveProduct">保存</button>
<NavLink class="btn btn-secondary" href="/admin/products">取消</NavLink>

@code {
    public IStoreRepository Repository => Service;
    [Inject]
    public NavigationManager? NavManager { get; set; }
    [Parameter]
    public long Id { get; set; } = 0;
    public Product Product { get; set; } = new Product();
    protected override void OnParametersSet() {
        if (Id != 0) {
            Product = Repository.Products.FirstOrDefault(p => p.ProductID == Id)
                ?? new();
        }
    }
    public void SaveProduct() {
        if (Id == 0) {
            Repository.CreateProduct(Product);
        } else {
            Repository.SaveProduct(Product);
        }
        NavManager?.NavigateTo("/admin/products");
    }
    public string ThemeColor => Id == 0 ? "primary" : "warning";
    public string TitleText => Id == 0 ? "创建" : "编辑";
}
```

**清单 10-17** `SportsStore/Pages/Admin` 文件夹中 `Editor.razor` 文件的内容

# 清单 10-17

`SportsStore/Pages/Admin` 文件夹中 `Editor.razor` 文件的内容

Blazor 提供了一组内置的 Razor 组件，用于显示和验证表单，这一点很重要，因为浏览器无法在 Blazor 组件中使用 `POST` 请求提交数据。`EditForm` 组件用于呈现 Blazor 友好的表单，而 `InputText` 和 `InputNumber` 组件则呈现接受字符串和数值的 `input` 元素，并在用户做出更改时自动更新模型属性。数据验证已集成到这些内置组件中，`EditForm` 组件上的 `OnValidSubmit` 特性用于指定一个方法，该方法仅在输入到表单中的数据符合验证特性定义的规则时才会被调用。Blazor 还提供了 `NavigationManager` 类，用于在组件之间以编程方式导航，而无需触发新的 HTTP 请求。`Editor` 组件使用作为服务获取的 `NavigationManager`，在数据库更新后返回到 `Products` 组件。

要查看编辑器，请重启 ASP.NET Core，请求 `http://localhost:5000/admin`，然后点击“创建”按钮。在不填写表单字段的情况下点击“保存”按钮，您将看到 Blazor 自动生成的验证错误，如图 10-7 所示。填写表单并再次点击“保存”，您将看到您创建的产品显示在表格中，也如图 10-7 所示。

![图 10-7](img/338050_9_En_10_Fig7_HTML.jpg)

**图 10-7** 使用编辑器组件

点击某个产品的“编辑”按钮，同一个组件将用于编辑所选 `Product` 对象的属性。点击“保存”按钮，您所做的任何更改（如果通过验证）都将存储到数据库中，如图 10-8 所示。

![图 10-8](img/338050_9_En_10_Fig8_HTML.jpg)

### 图 10-8

编辑产品

### 删除产品

CRUD 功能的最后一项是删除产品，这在 `Products` 组件中很容易实现，如代码清单 10-18 所示。

```
@page "/admin/products"
@page "/admin"
@inherits OwningComponentBase

IDName
CategoryPrice

@if (ProductData?.Count() > 0) {
@foreach (Product p in ProductData) {

@p.ProductID
@p.Name
@p.Category
@p.Price.ToString("c")

详情

编辑

DeleteProduct(p))">
删除

}
} else {

无产品

}

创建
@code {
public IStoreRepository Repository => Service;
public IEnumerable ProductData { get; set; }
= Enumerable.Empty();
protected async override Task OnInitializedAsync() {
await UpdateData();
}
public async Task UpdateData() {
ProductData = await Repository.Products.ToListAsync();
}
public async Task DeleteProduct(Product p) {
Repository.DeleteProduct(p);
await UpdateData();
}
public string GetDetailsUrl(long id) => $"/admin/products/details/{id}";
public string GetEditUrl(long id) => $"/admin/products/edit/{id}";
}
代码清单 10-18
在 SportsStore/Pages/Admin 文件夹的 Products.razor 文件中添加删除支持
```

新的 `button` 元素配置了 `@onclick` 属性，该属性会调用 `DeleteProduct` 方法。选中的 `Product` 对象会从数据库中删除，并且组件显示的数据会更新。重启 ASP.NET Core，请求 `http://localhost:5000/admin/products`，然后点击某个“删除”按钮即可从数据库中移除一个对象，如图 10-9 所示。

![](img/338050_9_En_10_Fig9_HTML.jpg)

### 图 10-9

从数据库中删除对象

### 本章小结

在本章中，我介绍了管理功能，并向你展示了如何使用 Blazor Server 实现 CRUD 操作，使管理员能够对仓库中的产品进行创建、读取、更新和删除，并将订单标记为已发货。在下一章中，我将向你展示如何保护管理功能，使其不对所有用户开放，并准备将 SportsStore 应用程序部署到生产环境。

# 11. SportsStore：安全与部署

身份验证和授权由 ASP.NET Core Identity 系统提供，该系统无缝集成到 ASP.NET Core 平台和各个应用程序框架中。在接下来的章节中，我将创建一个基本的安全设置，允许一个名为 `Admin` 的用户进行身份验证并访问应用程序中的管理功能。ASP.NET Core Identity 提供了更多用于验证用户身份以及授权访问应用程序功能和数据的特性，你可以在第 37 章和第 38 章中找到更多信息，我将向你展示如何创建和管理用户帐户，以及如何使用角色执行授权。但是，正如我之前提到的，ASP.NET Core Identity 本身就是一个庞大的框架，本书仅涵盖其基本功能。本章的目标仅仅是提供足够的功能，以防止客户能够访问 SportsStore 应用程序的敏感部分，并借此让你了解身份验证和授权如何融入 ASP.NET Core 应用程序。

> **提示**

> 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

## 创建 Identity 数据库

ASP.NET Identity 系统具有无限的可配置性和可扩展性，并支持多种用户数据存储方式。我将使用最常见的方式，即通过 Entity Framework Core 访问 Microsoft SQL Server 来存储数据。

### 安装用于 Entity Framework Core 的 Identity 包

要添加包含 ASP.NET Core Identity 对 Entity Framework Core 支持的包，请使用 PowerShell 命令提示符在 `SportsStore` 文件夹中运行代码清单 11-1 所示的命令。

```
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 6.0.0
代码清单 11-1
安装 Entity Framework Core 包
```

### 创建上下文类

我需要创建一个数据库上下文文件，该文件将充当数据库与其提供访问权限的 Identity 模型对象之间的桥梁。我在 `Models` 文件夹中添加了一个名为 `AppIdentityDbContext.cs` 的类文件，并使用它来定义代码清单 11-2 中所示的类。

```
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
namespace SportsStore.Models {
public class AppIdentityDbContext : IdentityDbContext {
public AppIdentityDbContext(DbContextOptions options)
: base(options) { }
}
}
代码清单 11-2
SportsStore/Models 文件夹中 AppIdentityDbContext.cs 文件的内容
```

`AppIdentityDbContext` 类派生自 `IdentityDbContext`，后者为 Entity Framework Core 提供了 Identity 特定的功能。对于类型参数，我使用了 `IdentityUser` 类，这是用于表示用户的内置类。

### 定义连接字符串

下一步是定义用于数据库的连接字符串。代码清单 11-3 显示了将连接字符串添加到 SportsStore 项目的 `appsettings.json` 文件中的情况，其格式与我为产品数据库定义的连接字符串相同。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "SportsStoreConnection": "Server=(localdb)\\MSSQLLocalDB;Database=SportsStore;MultipleActiveResultSets=true",
    "IdentityConnection": "Server=(localdb)\\MSSQLLocalDB;Database=Identity;MultipleActiveResultSets=true"
  }
}
```

代码清单 11-3 在 SportsStore 文件夹的 `appsettings.json` 文件中定义连接字符串

请记住，连接字符串必须在 `appsettings.json` 文件中定义为连续的一行，此处由于书籍页面宽度限制而显示为多行。清单中的新增内容定义了一个名为 `IdentityConnection` 的连接字符串，它指定了一个名为 `Identity` 的 LocalDB 数据库。

### 配置应用程序

与其他 ASP.NET Core 功能一样，Identity 在 `Program.cs` 文件中进行配置。代码清单 11-4 显示了我在 SportsStore 项目中为设置 Identity 所做的添加，使用了之前定义的上下文类和连接字符串。

```csharp
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;
using Microsoft.AspNetCore.Identity;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();
builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(
        builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});
builder.Services.AddScoped<IProductRepository, EFProductRepository>();
builder.Services.AddScoped<Cart>(SessionCart.GetCart);
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession();
builder.Services.AddScoped(sp => SessionCart.GetCart(sp));
builder.Services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<AppIdentityDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration["ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
    .AddEntityFrameworkStores<AppIdentityDbContext>();

var app = builder.Build();

app.UseStaticFiles();
app.UseSession();
app.UseAuthentication();
app.UseAuthorization();

app.MapControllerRoute("catpage",
    "{category}/Page{productPage:int}",
    new { Controller = "Home", action = "Index" });
app.MapControllerRoute("page", "Page{productPage:int}",
    new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("category", "{category}",
    new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("pagination",
    "Products/Page{productPage}",
    new { Controller = "Home", action = "Index", productPage = 1 });
app.MapDefaultControllerRoute();
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/admin/{*catchall}", "/Admin/Index");

SeedData.EnsurePopulated(app);
app.Run();
```

清单 11-4 在 SportsStore 文件夹的 `Program.cs` 文件中配置 Identity

在此清单中，我扩展了 Entity Framework Core 配置，注册了上下文类，并使用 `AddIdentity` 方法通过内置类来设置 Identity 服务，以表示用户和角色。我调用了 `UseAuthentication` 和 `UseAuthorization` 方法来设置实现安全策略的中间件组件。

## 创建并应用数据库迁移

基本配置已经就绪，现在该使用 Entity Framework Core 的迁移功能来定义架构并将其应用到数据库。打开一个新的命令提示符或 PowerShell 窗口，在 `SportsStore` 文件夹中运行清单 11-5 所示的命令，为 Identity 数据库创建一个新的迁移。

```
dotnet ef migrations add Initial --context AppIdentityDbContext
```

清单 11-5 创建 Identity 迁移

与之前的数据库命令相比，重要的区别在于我使用了 `-context` 参数来指定我想要操作的数据库所关联的上下文类的名称，即 `AppIdentityDbContext`。当应用程序中有多个数据库时，确保你正在操作正确的上下文类非常重要。

Entity Framework Core 生成初始迁移后，在 `SportsStore` 文件夹中运行清单 11-6 所示的命令，以创建数据库并应用迁移。

```
dotnet ef database update --context AppIdentityDbContext
```

清单 11-6 应用 Identity 迁移

结果是一个名为 `Identity` 的新 LocalDB 数据库，你可以使用 Visual Studio SQL Server 对象资源管理器进行检查。

## 定义种子数据

我打算在应用程序启动时通过为数据库设定种子数据来显式创建 `Admin` 用户。我在 `Models` 文件夹中添加了一个名为 `IdentitySeedData.cs` 的类文件，并定义了清单 11-7 中所示的静态类。

# 清单 11-7

`SportsStore/Models` 文件夹中 `IdentitySeedData.cs` 文件的内容

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
namespace SportsStore.Models {
public static class IdentitySeedData {
private const string adminUser = "Admin";
private const string adminPassword = "Secret123$";
public static async void EnsurePopulated(IApplicationBuilder app) {
AppIdentityDbContext context = app.ApplicationServices
.CreateScope().ServiceProvider
.GetRequiredService();
if (context.Database.GetPendingMigrations().Any()) {
context.Database.Migrate();
}
UserManager userManager = app.ApplicationServices
.CreateScope().ServiceProvider
.GetRequiredService>();
IdentityUser user = await userManager.FindByNameAsync(adminUser);
if (user == null) {
user = new IdentityUser("Admin");
user.Email = "admin@example.com";
user.PhoneNumber = "555-1234";
await userManager.CreateAsync(user, adminPassword);
}
}
}
}
```

这段代码确保数据库已创建且为最新，并使用 `UserManager<T>` 类（如第 38 章所述，该类由 ASP.NET Core Identity 作为服务提供，用于管理用户）。系统会在数据库中搜索 `Admin` 用户账户，如果不存在，则创建该账户（密码为 `Secret123$`）。请勿更改此示例中的硬编码密码，因为 Identity 有一个验证策略，要求密码包含数字和一定范围的字符。有关如何更改验证设置的详细信息，请参阅第 38 章。

### 警告

通常需要硬编码管理员账户的详细信息，以便在应用程序部署后能够登录并开始管理。执行此操作时，必须记住更改所创建账户的密码。有关如何使用 Identity 更改密码的详细信息，请参阅第 38 章。有关如何将敏感数据（例如默认密码）排除在源代码控制之外的信息，请参阅第 15 章。

为了确保应用程序启动时 Identity 数据库被设定种子数据，我在 `Program.cs` 文件的 `Configure` 方法中添加了清单 11-8 中所示的语句。

```csharp
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;
using Microsoft.AspNetCore.Identity;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext<StoreDbContext>(opts => {
    opts.UseSqlServer(
    builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});
builder.Services.AddScoped<IStoreRepository, EFStoreRepository>();
builder.Services.AddScoped<IOrderRepository, EFOrderRepository>();
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession();
builder.Services.AddScoped(sp => SessionCart.GetCart(sp));
builder.Services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<AppIdentityDbContext>(options =>
    options.UseSqlServer(
    builder.Configuration["ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
    .AddEntityFrameworkStores<AppIdentityDbContext>();

var app = builder.Build();
app.UseStaticFiles();
app.UseSession();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllerRoute("catpage",
    "{category}/Page{productPage:int}",
    new { Controller = "Home", action = "Index" });
app.MapControllerRoute("page", "Page{productPage:int}",
    new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("category", "{category}",
    new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("pagination",
    "Products/Page{productPage}",
    new { Controller = "Home", action = "Index", productPage = 1 });
app.MapDefaultControllerRoute();
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/admin/{*catchall}", "/Admin/Index");
SeedData.EnsurePopulated(app);
IdentitySeedData.EnsurePopulated(app);
app.Run();
```

清单 11-8：在 `SportsStore` 文件夹的 `Program.cs` 文件中为 Identity 数据库填充种子数据

### 删除并重新创建 ASP.NET CORE IDENTITY 数据库

如果需要重置 Identity 数据库，请运行以下命令：

```
dotnet ef database drop --force --context AppIdentityDbContext
```

重新启动应用程序，数据库将被重新创建并填充种子数据。

### 添加常规管理功能

在清单 11-9 中，我使用 Blazor 创建了管理功能，以便在 SportsStore 项目中演示 ASP.NET Core 的广泛功能。虽然 Blazor 很有用，但它并不适用于所有项目（正如我在第 4 部分中解释的那样），大多数项目可能会使用控制器或 Razor Pages 来实现其管理功能。我将在第 38 章中描述 ASP.NET Core Identity 如何与所有应用程序框架协同工作，但为了平衡第 10 章中创建的全 Blazor 工具，我将创建一个 Razor Page 来显示 ASP.NET Core Identity 数据库中的用户列表。我将在第 38 章中更详细地描述如何管理 Identity 数据库，而这个 Razor Page 只是为了给 SportsStore 应用程序添加一个非 Blazor 创建的敏感功能。在 `SportsStore/Pages/Admin` 文件夹中添加一个名为 `IdentityUsers.cshtml` 的 Razor Page，其内容如清单 11-9 所示。

# 配置ASP.NET Core Identity

```
@page
@model IdentityUsersModel
@using Microsoft.AspNetCore.Identity

<h1>管理员用户</h1>

<table>
    <tr><th>用户</th><td>@Model.AdminUser.UserName</td></tr>
    <tr><th>电子邮件</th><td>@Model.AdminUser.Email</td></tr>
    <tr><th>电话</th><td>@Model.AdminUser.PhoneNumber</td></tr>
</table>

@functions{
    public class IdentityUsersModel: PageModel {
        private UserManager<IdentityUser> userManager;
        public IdentityUsersModel(UserManager<IdentityUser> mgr) {
            userManager = mgr;
        }
        public IdentityUser AdminUser { get; set; } = new();
        public async Task OnGetAsync() {
            AdminUser = await userManager.FindByNameAsync("Admin");
        }
    }
}
```

清单 11-9：`SportsStore/Pages/Admin` 文件夹中 `IdentityUsers.cshtml` 文件的内容

重新启动 ASP.NET Core 并请求 `http://localhost:5000/admin/identityusers` 以查看 Razor Page 生成的内容，如图 11-1 所示。

![图 11-1](img/338050_9_En_11_Fig1_HTML.jpg)

图 11-1：一个 Razor Page 管理功能

## 应用基本授权策略

现在我已经配置了 ASP.NET Core Identity，我可以将授权策略应用于我想要保护的应用程序部分。我将使用尽可能基本的授权策略，即允许任何经过身份验证的用户访问。虽然这在真实应用程序中也可能是一个有用的策略，但也有选项可以创建更细粒度的授权控制，如第 37 章和第 38 章所述，但由于 SportsStore 应用程序只有一个用户，区分匿名请求和经过身份验证的请求就足够了。

对于控制器和 Razor Pages，使用 `Authorize` 属性来限制访问，如清单 11-10 所示。

```
@page
@model IdentityUsersModel
@using Microsoft.AspNetCore.Identity
@using Microsoft.AspNetCore.Authorization

<h1>管理员用户</h1>

<table>
    <tr><th>用户</th><td>@Model.AdminUser.UserName</td></tr>
    <tr><th>电子邮件</th><td>@Model.AdminUser.Email</td></tr>
    <tr><th>电话</th><td>@Model.AdminUser.PhoneNumber</td></tr>
</table>

@functions{
    [Authorize]
    public class IdentityUsersModel: PageModel {
        private UserManager<IdentityUser> userManager;
        public IdentityUsersModel(UserManager<IdentityUser> mgr) {
            userManager = mgr;
        }
        public IdentityUser AdminUser { get; set; } = new();
        public async Task OnGetAsync() {
            AdminUser = await userManager.FindByNameAsync("Admin");
        }
    }
}
```

清单 11-10：在 `SportsStore/Pages/Admin` 文件夹的 `IdentityUsers.cshtml` 文件中限制访问

当只有授权用户和未授权用户时，可以将 `Authorize` 属性应用于作为应用程序 Blazor 部分入口点的 Razor Page，如清单 11-11 所示。

```
@page "/admin"
@{  Layout = null; }
@using Microsoft.AspNetCore.Authorization
@attribute [Authorize]

<h1>SportsStore 管理</h1>
```

清单 11-11：在 `SportsStore/Pages/Admin` 文件夹的 `Index.cshtml` 文件中应用授权

由于此 Razor Page 已配置了页面模型类，我可以使用 `@attribute` 表达式应用该属性。

## 创建 Account 控制器和视图

当未经身份验证的用户发送需要授权的请求时，用户会被重定向到 `/Account/Login` URL，应用程序可以使用该 URL 提示用户输入其凭据。在第 38 章和第 39 章中，我将向您展示如何使用 Razor Pages 处理身份验证，因此，为了多样化，我将为 SportsStore 使用控制器和视图。作为准备，我通过向 `Models/ViewModels` 文件夹添加一个名为 `LoginModel.cs` 的类文件来添加一个表示用户凭据的视图模型，并使用它来定义清单 11-12 中所示的类。

```
using System.ComponentModel.DataAnnotations;

namespace SportsStore.Models.ViewModels {
    public class LoginModel {
        [Required]
        public string? Name { get; set; }
        [Required]
        public string? Password { get; set; }
        public string ReturnUrl { get; set; } = "/";
    }
}
```

清单 11-12：`SportsStore/Models/ViewModels` 文件夹中 `LoginModel.cs` 文件的内容

`Name` 和 `Password` 属性已使用 `Required` 属性进行修饰，该属性使用模型验证来确保已提供值。接下来，我向 `Controllers` 文件夹添加了一个名为 `AccountController.cs` 的类文件，并使用它来定义清单 11-13 中所示的控制器。该控制器将响应发送到 `/Account/Login` URL 的请求。

```markdown
## 测试安全策略

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
public class AccountController : Controller {
private UserManager userManager;
private SignInManager signInManager;
public AccountController(UserManager userMgr,
SignInManager signInMgr) {
userManager = userMgr;
signInManager = signInMgr;
}
public ViewResult Login(string returnUrl) {
return View(new LoginModel {
ReturnUrl = returnUrl
});
}
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Login(LoginModel loginModel) {
if (ModelState.IsValid) {
IdentityUser user =
await userManager.FindByNameAsync(loginModel.Name);
if (user != null) {
await signInManager.SignOutAsync();
if ((await signInManager.PasswordSignInAsync(user,
loginModel.Password, false, false)).Succeeded) {
return Redirect(loginModel?.ReturnUrl ?? "/Admin");
}
}
ModelState.AddModelError("", "Invalid name or password");
}
return View(loginModel);
}
[Authorize]
public async Task Logout(string returnUrl = "/") {
await signInManager.SignOutAsync();
return Redirect(returnUrl);
}
}
}
```

清单 11-13 `SportsStore/Controllers` 文件夹中 `AccountController.cs` 文件的内容

当用户被重定向到 `/Account/Login` URL 时，`Login` 动作方法的 GET 版本会渲染页面的默认视图，提供一个视图模型对象，其中包含如果身份验证请求成功，浏览器应重定向到的 URL。身份验证凭据会提交给 `Login` 方法的 POST 版本，该方法使用通过控制器构造函数接收的 `UserManager<IdentityUser>` 和 `SignInManager<IdentityUser>` 服务来验证用户身份并将其登录到系统。我将在第 37 章和第 38 章中解释这些类的工作原理，但目前，只需知道如果身份验证失败，我会创建一个模型验证错误并渲染默认视图；然而，如果身份验证成功，我会将用户重定向到他们在被提示输入凭据之前想要访问的 URL。

警告：通常，使用客户端数据验证是一个好主意。它可以减轻服务器的一些工作，并为用户提供关于他们提供的数据的即时反馈。但是，你不应该试图在客户端执行身份验证，因为这通常涉及将有效的凭据发送到客户端，以便它们可以用来检查用户输入的用户名和密码，或者至少信任客户端关于它们是否已成功验证的报告。身份验证应始终在服务器端进行。

为了给 `Login` 方法提供一个要渲染的视图，我创建了 `Views/Account` 文件夹，并添加了一个名为 `Login.cshtml` 的 Razor 视图文件，其内容如清单 11-14 所示。

```html
@model LoginModel
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SportsStore</title>
</head>
<body>
    <h1>SPORTS STORE</h1>
    <h2>Log In</h2>
    <div asp-validation-summary="All"></div>
    <form asp-action="Login" asp-controller="Account" method="post">
        <input type="hidden" asp-for="ReturnUrl" />
        <p><label asp-for="Name">Username:</label>
        <input asp-for="Name" /></p>
        <p><label asp-for="Password">Password:</label>
        <input asp-for="Password" type="password" /></p>
        <button type="submit">Log In</button>
    </form>
</body>
</html>
```

清单 11-14 `SportsStore/Views/Account` 文件夹中 `Login.cshtml` 文件的内容

最后一步是更改共享的管理布局，添加一个按钮，通过向 `Logout` 动作发送请求来注销当前用户，如清单 11-15 所示。这是一个有用的功能，可以更轻松地测试应用程序，否则你需要清除浏览器的 cookie 才能返回到未认证状态。

```html
@inherits LayoutComponentBase

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SPORTS STORE Administration</title>
</head>
<body>
    <header>
        <nav class="navbar navbar-light bg-light">
            <a class="navbar-brand" href="#">SPORTS STORE Administration</a>
            <button class="btn btn-secondary" @onclick="Logout">Log Out</button>
        </nav>
    </header>
    <div class="container">
        <div class="row">
            <div class="col-2">
                <ul class="nav nav-pills flex-column">
                    <li class="nav-item">
                        <a class="nav-link" href="">Products</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="">Orders</a>
                    </li>
                </ul>
            </div>
            <div class="col-10">
                @Body
            </div>
        </div>
    </div>
</body>
</html>

@code {
    [Inject]
    public NavigationManager Navigation { get; set; }

    public void Logout()
    {
        Navigation.NavigateTo("Account/Logout", true);
    }
}
```

清单 11-15 在 `SportsStore/Pages/Admin` 文件夹的 `AdminLayout.razor` 文件中添加注销按钮
```

一切就绪，你可以通过重启 ASP.NET Core 并请求 `http://localhost:5000/admin` 或 `http://localhost:5000/admin/identityusers` 来测试安全策略。

由于你当前未通过身份验证，并且试图访问需要授权的动作，你的浏览器将被重定向到 `/Account/Login` URL。输入 `Admin` 和 `Secret123$` 作为用户名和密码并提交表单。`Account` 控制器将检查你提供的凭据与添加到 Identity 数据库中的种子数据，并——假设你输入了正确的详细信息——验证你的身份并将你重定向到你请求的 URL，你现在可以访问该 URL。图 11-2 说明了这个过程。

![](img/338050_9_En_11_Fig2_HTML.jpg)

图 11-2

管理身份验证/授权过程

## 准备部署 ASP.NET Core

在本节中，我将准备 SportsStore 并创建一个可以部署到生产环境的容器。ASP.NET Core 应用程序有多种部署模型，但我选择了 Docker 容器，因为它们可以在大多数托管平台上运行，或者部署到私有数据中心。这不是一个完整的部署指南，但它会让你了解准备应用程序的过程。

### 配置错误处理

目前，应用程序配置为使用对开发者友好的错误页面，当出现问题时，这些页面会提供有用的信息。这些信息不应被最终用户看到，因此我向 `Pages` 文件夹添加了一个名为 `Error.cshtml` 的 Razor 页面，其内容如清单 11-16 所示。

```html
@page "/error"
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Error</title>
</head>
<body>
    <h1>Error.</h1>
    <h2>An error occurred while processing your request</h2>
</body>
</html>
```

清单 11-16

`Pages` 文件夹中 `Error.cshtml` 文件的内容

这种错误页面是最后的手段，最好尽可能保持简单，不要依赖共享视图、视图组件或其他丰富的功能。在这种情况下，我禁用了共享布局，并定义了一个简单的 HTML 文档，说明发生了错误，而不提供任何关于发生了什么的信息。

在清单 11-17 中，我重新配置了应用程序，以便在应用程序处于生产环境时，`Error` 页面用于处理未处理的异常。我还设置了区域设置，这在部署到 Docker 容器时是必需的。我选择的区域设置是 `en-US`，它代表了美国英语的语言和货币约定。

```csharp
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;
using Microsoft.AspNetCore.Identity;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext(opts => {
opts.UseSqlServer(
builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});
builder.Services.AddScoped();
builder.Services.AddScoped();
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession();
builder.Services.AddScoped(sp => SessionCart.GetCart(sp));
builder.Services.AddSingleton();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext(options =>
options.UseSqlServer(
builder.Configuration["ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity()
.AddEntityFrameworkStores();
var app = builder.Build();
if (app.Environment.IsProduction()) {
app.UseExceptionHandler("/error");
}
app.UseRequestLocalization(opts => {
opts.AddSupportedCultures("en-US")
.AddSupportedUICultures("en-US")
.SetDefaultCulture("en-US");
});
app.UseStaticFiles();
app.UseSession();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllerRoute("catpage",
"{category}/Page{productPage:int}",
new { Controller = "Home", action = "Index" });
app.MapControllerRoute("page", "Page{productPage:int}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("category", "{category}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("pagination",
"Products/Page{productPage}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapDefaultControllerRoute();
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/admin/{*catchall}", "/Admin/Index");
SeedData.EnsurePopulated(app);
IdentitySeedData.EnsurePopulated(app);
app.Run();
```

清单 11-17 在 `SportsStore` 文件夹的 `Program.cs` 文件中配置错误处理

正如我在第 12 章中解释的，`IWebHostEnvironment` 接口描述了应用程序运行的环境。这些更改意味着当应用程序处于生产环境时，会调用 `UseExceptionHandler` 方法，否则将使用对开发者友好的错误页面。

### 创建生产配置设置

用于定义连接字符串等设置的 JSON 配置文件可以创建为仅在应用程序处于特定环境（如开发、预发布或生产）时应用。我在第 7 章中创建 SportsStore 项目时使用的模板创建了 `appsettings.json` 和 `appsettings.Development.json` 文件，这些文件旨在作为默认设置，并由特定于开发的设置覆盖。本章我将采用相反的方法，定义一个仅包含特定于生产环境的设置的文件。在 `SportsStore` 文件夹中添加一个名为 `appsettings.Production.json` 的 JSON 文件，内容如清单 11-18 所示。

> **警告**  
> 请勿在实际项目中使用这些连接字符串。你必须正确描述与生产数据库的连接，这不太可能与清单中的相同。

```json
{
"ConnectionStrings": {
"SportsStoreConnection": "Server=sqlserver;Database=SportsStore;MultipleActiveResultSets=true;User=sa;Password=MyDatabaseSecret123",
"IdentityConnection": "Server=sqlserver;Database=Identity;MultipleActiveResultSets=true;User=sa;Password=MyDatabaseSecret123"
}
}
```

**清单 11-18** `SportsStore` 文件夹中 `appsettings.Production.json` 文件的内容

这些连接字符串（每个都定义在一行中）描述了与运行在 `sqlserver` 上的 SQL Server 的连接，`sqlserver` 是另一个运行 SQL Server 的 Docker 容器。

## 创建 Docker 镜像

在接下来的章节中，我将配置并创建应用程序的 Docker 镜像，该镜像可部署到 Microsoft Azure 或 Amazon Web Services 等容器环境中。请记住，容器只是一种部署风格，如果这种方法不适合你，还有许多其他方法可用。

> **注意**
>
> 请记住，我将连接到开发机器上运行的数据库，这并不是大多数实际应用程序的配置方式。请务必配置数据库连接字符串和容器网络设置以匹配你的生产环境。

### 安装 Docker Desktop

访问 Docker.com 并下载安装 Docker Desktop 软件包。按照安装过程操作，重启 Windows 机器，然后运行清单 11-19 中所示的命令，检查 Docker 是否已安装并在你的路径中。（Docker 的安装过程似乎经常变化，这就是为什么我没有更具体地说明该过程的原因。）

> **注意**
>
> 你需要在 Docker.com 上创建一个帐户才能下载安装程序。

```bash
docker --version
```

**清单 11-19** 检查 Docker Desktop 安装

### 创建 Docker 配置文件

Docker 使用名为 `Dockerfile` 的文件进行配置。Visual Studio 没有针对此文件的项模板，因此请使用文本文件模板向项目添加一个名为 `Dockerfile.text` 的文件，然后将该文件重命名为 `Dockerfile`。如果你使用的是 Visual Studio Code，则可以直接创建一个名为 `Dockerfile` 且不带扩展名的文件。使用清单 11-20 中所示的配置设置作为新文件的内容。

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:6.0
COPY /bin/Release/net6.0/publish/ SportsStore/
ENV ASPNETCORE_ENVIRONMENT Production
ENV Logging__Console__FormatterName=Simple
EXPOSE 5000
WORKDIR /SportsStore
ENTRYPOINT ["dotnet", "SportsStore.dll",  "--urls=http://0.0.0.0:5000"]
```

**清单 11-20** `SportsStore` 文件夹中 `Dockerfile` 文件的内容

这些指令将 SportsStore 应用程序复制到 Docker 镜像中并配置其执行。接下来，创建一个名为 `docker-compose.yml` 的文件，内容如清单 11-21 所示。Visual Studio 没有针对此类文件的模板，但如果你选择文本文件模板并输入完整的文件名，它将创建该文件。Visual Studio Code 用户可以直接创建一个名为 `docker-compose.yml` 的文件。

```yaml
version: "3"
services:
sportsstore:
build: .
ports:
- "5000:5000"
environment:
- ASPNETCORE_ENVIRONMENT=Production
depends_on:
- sqlserver
sqlserver:
image: "mcr.microsoft.com/mssql/server"
environment:
SA_PASSWORD: "MyDatabaseSecret123"
ACCEPT_EULA: "Y"
```

**清单 11-21** `SportsStore` 文件夹中 `docker-compose.yml` 文件的内容

YML 文件对格式和缩进特别敏感，务必严格按照所示内容创建此文件。如果遇到问题，请使用本书 GitHub 仓库中的 `docker-compose.yml` 文件，地址为 [`https://github.com/apress/pro-asp.net-core-3`](https://github.com/apress/pro-asp.net-core-3)。

### 发布应用程序并生成镜像

通过在 `SportsStore` 文件夹中使用 PowerShell 提示符运行清单 11-22 中所示的命令来准备 SportsStore 应用程序。

```bash
dotnet publish -c Release
```

**清单 11-22** 准备应用程序

接下来，运行清单 11-23 中所示的命令，为 SportsStore 应用程序创建 Docker 镜像。此命令首次运行时需要一些时间才能完成，因为它会下载 ASP.NET Core 的 Docker 镜像。

```bash
docker-compose build
```

**清单 11-23** 执行 Docker 构建

首次运行此命令时，系统可能会提示你允许 Docker 使用网络，如图 11-3 所示。

![](img/338050_9_En_11_Fig3_HTML.jpg)

**图 11-3** 授予网络访问权限

点击**允许**按钮，返回 PowerShell 提示符，使用 `Control+C` 终止 Docker 容器，然后再次运行清单 11-23 中的命令。

## 运行容器化应用程序

在 `SportsStore` 文件夹中运行清单 11-24 所示的命令，为 SQL Server 启动 Docker 容器。

```bash
docker-compose up sqlserver
```

**清单 11-24** 启动数据库容器

首次运行此命令需要一些时间才能完成，因为它会下载 SQL Server 的 Docker 镜像。当 SQL Server 启动时，您将看到大量输出。数据库运行后，使用另一个命令提示符运行清单 11-25 所示的命令，为 SportsStore 应用程序启动容器。

```bash
docker-compose up sportsstore
```

**清单 11-25** 启动 SportsStore 容器

当您看到如下输出时，应用程序即准备就绪：

```
...
sportsstore_1  | info: Microsoft.Hosting.Lifetime[0]
sportsstore_1  |       Now listening on: http://0.0.0.0:5000
sportsstore_1  | info: Microsoft.Hosting.Lifetime[0]
sportsstore_1  |       Application started. Press Ctrl+C to shut down.
sportsstore_1  | info: Microsoft.Hosting.Lifetime[0]
sportsstore_1  |       Hosting environment: Production
sportsstore_1  | info: Microsoft.Hosting.Lifetime[0]
sportsstore_1  |       Content root path: /SportsStore
...
```

打开一个新的浏览器窗口，请求 `http://localhost:5000`，您将收到来自容器化版本 SportsStore 的响应，如图 11-4 所示，该版本现已准备好部署。在 PowerShell 命令提示符下使用 `Control+C` 终止 Docker 容器。

![](img/338050_9_En_11_Fig4_HTML.jpg)

**图 11-4** 在容器中运行 SportsStore 应用程序

## 总结

在本章及前几章中，我演示了如何使用 ASP.NET Core 创建一个真实的电子商务应用程序。这个扩展示例介绍了许多关键特性：控制器、操作方法、视图、Razor Pages、Blazor、路由、验证、身份验证等。您还了解了与 ASP.NET Core 使用方式相关的一些关键技术，包括 Entity Framework Core、ASP.NET Core Identity 和单元测试。至此，SportsStore 应用程序的讲解就结束了。在本书的下一部分，我将开始深入探讨 ASP.NET Core 的细节。

## 第二部分

### 12. 理解 ASP.NET Core 平台

ASP.NET Core 平台是创建 Web 应用程序的基础，它提供了允许使用 MVC 和 Blazor 等框架的特性。在本章中，我将解释基本的 ASP.NET Core 特性如何工作，描述 ASP.NET Core 项目中文件的作用，并解释如何使用 ASP.NET Core 请求管道处理 HTTP 请求，同时演示其不同的自定义方式。

如果本章中的内容不能立即理解，或者看起来不适用于您打算创建的应用程序，请不要担心。我在本章中描述的特性是 ASP.NET Core 所做一切的基础，理解它们的工作原理有助于为您理解日常使用的特性提供背景，同时也为您在遇到预期之外的行为时诊断问题提供所需的知识。表 12-1 将 ASP.NET Core 平台置于上下文中。

### 表 12-1 将 ASP.NET Core 平台置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | ASP.NET Core 平台是构建 Web 应用程序的基础，并提供处理 HTTP 请求的特性。 |
| 它为什么有用？ | ASP.NET Core 平台处理 Web 应用程序的底层细节，使开发人员能够专注于面向最终用户的特性。 |
| 如何使用它？ | 关键的构建块是服务和中间件组件，两者都可以使用 `Program.cs` 文件中的顶级语句创建。 |
| 是否有任何陷阱或限制？ | `Program.cs` 文件的使用可能会令人困惑，必须密切关注其中语句的顺序。 |
| 是否有替代方案？ | ASP.NET Core 平台是 ASP.NET Core 应用程序所必需的，但您可以选择不直接使用该平台，而仅依赖更高级别的 ASP.NET Core 特性，这些特性将在后续章节中介绍。 |

表 12-2 总结了本章内容。

### 表 12-2 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建中间件组件 | 调用 `Use` 或 `UseMiddleware` 方法，向请求管道添加函数或类。 | 6–8 |
| 修改响应 | 编写一个使用返回管道路径的中间件组件。 | 9 |
| 阻止其他组件处理请求 | 短路请求管道或创建终端中间件。 | 10, 12–14 |
| 使用不同的中间件集合 | 创建管道分支。 | 11 |
| 配置中间件组件 | 使用选项模式。 | 15–18 |

## 本章准备

为准备本章，我将使用提供最小 ASP.NET Core 设置的模板创建一个名为 `Platform` 的新项目。从 Windows 开始菜单打开一个新的 PowerShell 命令提示符，并运行清单 12-1 中所示的命令。

**提示**

您可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```
dotnet new globaljson --sdk-version 6.0.100 --output Platform
dotnet new web --no-https --output Platform --framework net6.0
dotnet new sln -o Platform
dotnet sln Platform add Platform
清单 12-1
创建项目
```

如果您使用的是 Visual Studio，请打开 `Platform` 文件夹中的 `Platform.sln` 文件。如果您使用的是 Visual Studio Code，请打开 `Platform` 文件夹。当提示添加构建和调试项目所需的资产时，点击**是**按钮。

打开 `Properties` 文件夹中的 `launchSettings.json` 文件，更改用于处理 HTTP 请求的端口，如清单 12-2 所示。

```
{
"iisSettings": {
"windowsAuthentication": false,
"anonymousAuthentication": true,
"iisExpress": {
"applicationUrl": "http://localhost:5000",
"sslPort": 0
}
},
"profiles": {
"Platform": {
"commandName": "Project",
"dotnetRunMessages": true,
"launchBrowser": true,
"applicationUrl": "http://localhost:5000",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
},
"IIS Express": {
"commandName": "IISExpress",
"launchBrowser": true,
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
}
}
}
清单 12-2
在 Properties 文件夹的 launchSettings.json 文件中设置端口
```

## 运行示例应用程序

要启动应用程序，请在 `Platform` 文件夹中运行清单 12-3 中所示的命令。

```
dotnet run

清单 12-3

启动示例应用程序
```

打开一个新的浏览器窗口，并使用它请求 `http://localhost:5000`。您将看到如图 12-1 所示的输出。

![](img/338050_9_En_12_Fig1_HTML.jpg)

**图 12-1** 运行示例应用程序

# 理解 ASP.NET Core 平台

要理解 ASP.NET Core，关键在于聚焦其核心特性：请求管道、中间件和服务。理解这些特性如何协同工作——即使不深入细节——也能为理解 ASP.NET Core 项目的内容和 ASP.NET Core 平台的形态提供有用的背景知识。

## 理解中间件与请求管道

ASP.NET Core 平台的目的是接收 HTTP 请求并向其发送响应，ASP.NET Core 将此任务委托给*中间件组件*。中间件组件以链式结构排列，形成所谓的*请求管道*。

当一个新的 HTTP 请求到达时，ASP.NET Core 平台会创建一个描述该请求的对象，以及一个对应的描述将要返回的响应的对象。这些对象被传递给链中的第一个中间件组件，该组件检查请求并修改响应。然后，请求被传递给链中的下一个中间件组件，每个组件都会检查请求并向响应中添加内容。一旦请求走完整个管道，ASP.NET Core 平台就会发送响应，如图 12-2 所示。

![](img/338050_9_En_12_Fig2_HTML.jpg)

**图 12-2** ASP.NET Core 请求管道

有些组件专注于为请求生成响应，但其他组件则用于提供辅助功能，例如格式化特定数据类型或读写 Cookie。ASP.NET Core 包含解决常见问题的中间件组件，如第 15 章和第 16 章所述，我将在本章后面展示如何创建自定义中间件组件。如果中间件组件没有生成任何响应，那么 ASP.NET Core 将返回一个 HTTP 404 Not Found 状态码的响应。

## 理解服务

服务是提供 Web 应用程序功能的对象。任何类都可以用作服务，并且对服务提供的功能没有限制。服务的特殊之处在于它们由 ASP.NET Core 管理，并且一个名为*依赖注入*的特性使得在应用程序的任何地方（包括中间件组件）都能轻松访问服务。

依赖注入可能是一个难以理解的主题，我将在第 14 章中详细描述。目前，只需知道存在一些由 ASP.NET Core 平台管理的对象，这些对象可以被中间件组件共享，用于协调组件之间的工作或避免重复实现通用功能（如日志记录或加载配置数据），如图 12-3 所示。

![](img/338050_9_En_12_Fig3_HTML.jpg)

**图 12-3** ASP.NET Core 平台中的服务

如图所示，中间件组件仅使用它们完成工作所需的服务。正如你将在后续章节中学到的，ASP.NET Core 提供了一些基础服务，这些服务可以通过特定于应用程序的额外服务进行补充。

## 理解 ASP.NET Core 项目

`web` 模板生成的项目仅包含足够的代码和配置，以启动带有一些基本服务和中间件组件的 ASP.NET Core 运行时。图 12-4 显示了模板添加到项目中的文件。

![](img/338050_9_En_12_Fig4_HTML.jpg)

**图 12-4** 示例项目中的文件

Visual Studio 和 Visual Studio Code 在显示文件和文件夹方面采用了不同的方法。Visual Studio 会隐藏开发中不常用的项目，并将相关项目嵌套在一起，而 Visual Studio Code 则显示所有内容。这就是图中两个项目视图不同的原因：Visual Studio 隐藏了 `bin` 和 `obj` 文件夹，并将 `appsettings.Development.json` 文件嵌套在 `appsettings.json` 文件中。解决方案资源管理器窗口顶部的按钮可用于防止嵌套并显示项目中的所有文件。

尽管项目中的文件很少，但它们支撑着 ASP.NET Core 开发，并在表 12-3 中进行了描述。

**表 12-3** 示例项目中的文件和文件夹

| 名称 | 描述 |
| --- | --- |
| `appsettings.json` | 此文件用于配置应用程序，如第 15 章所述。 |
| `appsettings.Development.json` | 此文件用于定义特定于开发的配置设置，如第 15 章所述。 |
| `bin` | 此文件夹包含编译后的应用程序文件。Visual Studio 会隐藏此文件夹。 |
| `global.json` | 此文件用于选择特定版本的 .NET Core SDK。 |
| `Properties/launchSettings.json` | 此文件用于配置应用程序启动时的行为。 |
| `obj` | 此文件夹包含编译器的中间输出。Visual Studio 会隐藏此文件夹。 |
| `Platform.csproj` | 此文件向 .NET Core 工具描述项目，包括包依赖项和生成指令，如“理解项目文件”部分所述。Visual Studio 会隐藏此文件，但可以通过在解决方案资源管理器中右键单击项目项并从弹出菜单中选择“编辑项目文件”来进行编辑。 |
| `Platform.sln` | 此文件用于组织项目。Visual Studio 会隐藏此文件夹。 |
| `Program.cs` | 此文件是 ASP.NET Core 平台的入口点，用于配置平台，如“理解入口点”部分所述。 |

## 理解入口点

`Program.cs` 文件包含应用程序启动时执行的代码语句，这些语句用于配置 ASP.NET 平台及其支持的各个框架。以下是示例项目中 `Program.cs` 文件的内容：

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.Run();
```

此文件仅包含顶级语句。第一条语句调用 `WebApplication.CreateBuilder` 并将结果赋值给一个名为 `builder` 的变量：

```csharp
var builder = WebApplication.CreateBuilder(args);
```

此方法负责设置 ASP.NET Core 平台的基本功能，包括创建负责配置数据和日志记录的服务，这两者都将在第 15 章中描述。此方法还设置了用于接收 HTTP 请求的 HTTP 服务器（名为 Kestrel）。

`CreateBuilder` 方法返回的结果是一个 `WebApplicationBuilder` 对象，用于注册额外的服务，尽管目前没有定义任何服务。`WebApplicationBuilder` 类定义了一个 `Build` 方法，用于完成初始设置：

```csharp
var app = builder.Build();
```

`Build` 方法返回的结果是一个 `WebApplication` 对象，用于设置中间件组件。该模板使用 `MapGet` 扩展方法设置了一个中间件组件：

```csharp
app.MapGet("/", () => "Hello World!");
```

`MapGet` 是一个针对 `IEndpointRouteBuilder` 接口的扩展方法，该接口由 `WebApplication` 类实现，用于设置一个处理指定 URL 路径 HTTP 请求的函数。在此例中，该函数响应默认 URL 路径（用 `/` 表示）的请求，并通过返回一个简单的 `string` 响应来处理所有请求，图 12-1 所示的输出就是这样产生的。

大多数项目需要更复杂的响应集，微软在 ASP.NET Core 中提供了其他中间件，用于处理 Web 应用所需的最常见功能，我将在第 15 章和第 16 章中介绍。当内置功能不满足需求时，你也可以按照“创建自定义中间件”一节所述，创建自己的中间件。

`Program.cs` 文件中的最后一条语句调用了 `WebApplication` 类定义的 `Run` 方法，该方法开始监听 HTTP 请求。

尽管与 `MapGet` 方法配合使用的函数返回一个字符串，但 ASP.NET Core 足够智能，能够创建浏览器能够理解的合法 HTTP 响应。在 ASP.NET Core 仍在运行时，打开一个新的 PowerShell 命令提示符，运行清单 12-4 中所示的命令，向 ASP.NET Core 服务器发送一个 HTTP 请求。

```powershell
(Invoke-WebRequest http://localhost:5000).RawContent
```

**Listing 12-4** Sending an HTTP Request

此命令的输出显示，ASP.NET Core 发送的响应包含一个 HTTP 状态码和一组基本标头，如下所示：

```
HTTP/1.1 200 OK

Transfer-Encoding: chunked

Content-Type: text/plain; charset=utf-8
```


Date: Thu, 11 Nov 2021 18:08:35 GMT

Server: Kestrel

Hello World!

## 理解项目文件

`Platform.csproj`文件（称为*项目文件*）包含.NET Core 用于构建项目和跟踪依赖项的信息。以下是创建项目时，Empty 模板添加到文件中的内容：

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

使用 Visual Studio 时，`csproj`文件是隐藏的；你可以通过右键单击解决方案资源管理器中的 Platform 项目项，然后从弹出菜单中选择“编辑项目文件”来编辑它。

项目文件包含向 MSBuild（微软构建引擎）描述项目的 XML 元素。MSBuild 可用于创建复杂的构建过程，详细描述请参见[`https://docs.microsoft.com/en-gb/visualstudio/msbuild/msbuild`](https://docs.microsoft.com/en-gb/visualstudio/msbuild/msbuild)。在大多数项目中，无需直接编辑项目文件。最常见的文件更改是添加对其他.NET 包的依赖，但这些通常是通过命令行工具或 Visual Studio 提供的界面来添加的。

要使用命令行向项目添加包，请打开一个新的 PowerShell 命令提示符，导航到`Platform`项目文件夹（包含`csproj`文件的文件夹），然后运行清单 12-5 中所示的命令。

```
dotnet add package Swashbuckle.AspNetCore --version 6.2.2
```

**Listing 12-5: Adding a Package to the Project**

此命令将`Swashbuckle.AspNetCore`包添加到项目中。你将在第 20 章中看到这个包的使用，但现在重要的是`dotnet add package`命令的效果。

新的依赖项将显示在`Platform.csproj`文件中：

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.2.2" />
  </ItemGroup>
</Project>
```

## 创建自定义中间件

如前所述，微软为 ASP.NET Core 提供了各种中间件组件，用于处理 Web 应用最常用的功能。你也可以创建自己的中间件，这是理解 ASP.NET Core 工作原理的有用方式，即使你只在项目中使用标准组件。创建中间件的关键方法是`Use`，如清单 12-6 所示。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) => {
    if (context.Request.Method == HttpMethods.Get
        && context.Request.Query["custom"] == "true") {
        context.Response.ContentType = "text/plain";
        await context.Response.WriteAsync("Custom Middleware \n");
    }
    await next();
});

app.MapGet("/", () => "Hello World!");
app.Run();
```

**Listing 12-6: Creating Custom Middleware in the Program.cs File in the Platform Folder**

`Use`方法注册一个中间件组件，该组件通常表示为一个 lambda 函数，该函数在请求通过管道时接收每个请求（还有另一种用于类的方法，将在下一节中描述）。lambda 函数的参数是一个`HttpContext`对象和一个函数，该函数被调用来告诉 ASP.NET Core 将请求传递给管道中的下一个中间件组件。

`HttpContext`对象描述了 HTTP 请求和 HTTP 响应，并提供了额外的上下文，包括与请求关联的用户详细信息。表 12-4 描述了`HttpContext`类提供的最有用的成员，该类定义在`Microsoft.AspNetCore.Http`命名空间中。

**表 12-4: 有用的 HttpContext 成员**

| 名称 | 描述 |
| --- | --- |
| `Connection` | 此属性返回一个`ConnectionInfo`对象，该对象提供有关 HTTP 请求底层网络连接的信息，包括本地和远程 IP 地址及端口的详细信息。 |
| `Request` | 此属性返回一个`HttpRequest`对象，该对象描述正在处理的 HTTP 请求。 |
| `RequestServices` | 此属性提供对请求可用服务的访问，如第 14 章所述。 |
| `Response` | 此属性返回一个`HttpResponse`对象，用于创建对 HTTP 请求的响应。 |
| `Session` | 此属性返回与请求关联的会话数据。会话数据功能在第 16 章中描述。 |
| `User` | 此属性返回与请求关联的用户详细信息，如第 37 章和第 38 章所述。 |
| `Features` | 此属性提供对请求功能的访问，允许访问请求处理的底层方面。有关使用请求功能的示例，请参见第 16 章。 |

ASP.NET Core 平台负责处理 HTTP 请求以创建`HttpRequest`对象，这意味着中间件和端点不必担心原始请求数据。表 12-5 描述了`HttpRequest`类最常用的成员。

**表 12-5: 有用的 HttpRequest 成员**

| 名称 | 描述 |
| --- | --- |
| `Body` | 此属性返回一个可用于读取请求正文的流。 |
| `ContentLength` | 此属性返回`Content-Length`标头的值。 |
| `ContentType` | 此属性返回`Content-Type`标头的值。 |
| `Cookies` | 此属性返回请求的 Cookie。 |
| `Form` | 此属性返回请求正文作为表单的表示形式。 |
| `Headers` | 此属性返回请求标头。 |
| `IsHttps` | 如果请求是使用 HTTPS 发出的，则此属性返回`true`。 |
| `Method` | 此属性返回用于请求的 HTTP 动词（也称为 HTTP 方法）。 |
| `Path` | 此属性返回请求 URL 的路径部分。 |
| `Query` | 此属性以键值对的形式返回请求 URL 的查询字符串部分。 |

`HttpResponse`对象描述了当请求通过管道时，将发送回客户端的 HTTP 响应。表 12-6 描述了`HttpResponse`类中最有用的成员。ASP.NET Core 平台使处理响应变得尽可能简单，自动设置标头，并简化了向客户端发送内容的过程。

**表 12-6: 有用的 HttpResponse 成员**

| 名称 | 描述 |
| --- | --- |
| `ContentLength` | 此属性设置`Content-Length`标头的值。 |
| `ContentType` | 此属性设置`Content-Type`标头的值。 |
| `Cookies` | 此属性允许将 Cookie 与请求关联。 |
| `HasStarted` | 如果 ASP.NET Core 已开始向客户端发送响应标头，则此属性返回`true`，之后无法再更改状态码或标头。 |
| `Headers` | 此属性允许设置响应标头。 |
| `StatusCode` | 此属性设置响应的状态码。 |
| `WriteAsync(data)` | 此异步方法将数据字符串写入响应正文。 |


| `Redirect(url)` | 此方法发送重定向响应。 |

在创建自定义中间件时，会直接使用 `HttpContext`、`HttpRequest` 和 `HttpResponse` 对象，但正如你将在后续章节中学到的，在使用更高级的 ASP.NET Core 功能（如 MVC 框架和 Razor Pages）时，通常不需要这样做。

我在清单 12-6 中定义的中间件函数使用 `HttpRequest` 对象来检查 HTTP 方法和查询字符串，以识别查询字符串中包含值为 `true` 的 `custom` 参数的 GET 请求，如下所示：

```csharp
...
if (context.Request.Method == HttpMethods.Get
&& context.Request.Query["custom"] == "true") {
...
```

`HttpMethods` 类为每个 HTTP 方法定义了静态字符串。对于具有预期查询字符串的 GET 请求，中间件函数使用 `ContentType` 属性设置 `Content-Type` 标头，并使用 `WriteAsync` 方法向响应正文添加一个字符串。

```csharp
...
context.Response.ContentType = "text/plain";
await context.Response.WriteAsync("Custom Middleware \n");
...
```

设置 `Content-Type` 标头很重要，因为它可以防止后续的中间件组件尝试设置响应状态码和标头。ASP.NET Core 总是会尽力确保发送有效的 HTTP 响应，但这可能导致在较早的组件已经向响应正文写入内容后，响应标头或状态码才被设置，从而产生异常（因为必须在响应正文开始之前将标头发送给客户端）。

> **注意**
>
> 在本书的这一部分，所有示例都向浏览器发送简单的字符串结果。在第三部分中，我将向你展示如何创建返回 JSON 数据的 Web 服务，并介绍 ASP.NET Core 生成 HTML 结果的不同方式。

中间件的第二个参数是通常命名为 `next` 的函数，它告诉 ASP.NET Core 将请求传递给请求管道中的下一个组件。

```csharp
...
if (context.Request.Method == HttpMethods.Get
&& context.Request.Query["custom"] == "true") {
context.Response.ContentType = "text/plain";
await context.Response.WriteAsync("Custom Middleware \n");
}
await next();
...
```

调用下一个中间件组件时不需要任何参数，因为 ASP.NET Core 负责为该组件提供 `HttpContext` 对象及其自身的 `next` 函数，以便它可以处理请求。`next` 函数是异步的，这就是为什么使用 `await` 关键字，以及为什么使用 `async` 关键字定义 lambda 函数的原因。

> **提示**
>
> 你可能会遇到调用 `next.Invoke()` 而不是 `next()` 的中间件。这两者是等价的，`next()` 是编译器为了方便生成简洁代码而提供的。

使用 `dotnet run` 命令启动 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/?custom=true`。你将看到新的中间件函数在将请求传递给下一个中间件组件之前，将其消息写入响应，如图 12-5 所示。删除查询字符串，或将 `true` 更改为 `false`，中间件组件将传递请求而不向响应添加任何内容。

![图 12-5 创建自定义中间件](img/338050_9_En_12_Fig5_HTML.jpg)

### 使用类定义中间件

使用 lambda 函数定义中间件很方便，但这可能导致 `Program.cs` 文件中的语句冗长且复杂，并且使得在不同项目中重用中间件变得困难。中间件也可以使用类来定义。在 `Platform` 文件夹中添加一个名为 `Middleware.cs` 的类文件，并添加清单 12-7 中所示的代码。

```csharp
namespace Platform {
    public class QueryStringMiddleWare {
        private RequestDelegate next;
        public QueryStringMiddleWare(RequestDelegate nextDelegate) {
            next = nextDelegate;
        }
        public async Task Invoke(HttpContext context) {
            if (context.Request.Method == HttpMethods.Get
                && context.Request.Query["custom"] == "true") {
                if (!context.Response.HasStarted) {
                    context.Response.ContentType = "text/plain";
                }
                await context.Response.WriteAsync("Class-based Middleware \n");
            }
            await next(context);
        }
    }
}
```

*清单 12-7 Platform 文件夹中 Middleware.cs 文件的内容*

中间件类接收一个 `RequestDelegate` 作为构造函数参数，用于将请求转发到管道中的下一个组件。当收到请求时，ASP.NET Core 会调用 `Invoke` 方法，该方法接收一个 `HttpContext` 对象，该对象提供对请求和响应的访问，使用的类与 lambda 函数中间件接收的相同。`RequestDelegate` 返回一个 `Task`，使其能够异步工作。

基于类的中间件的一个关键区别是，在调用 `RequestDelegate` 转发请求时，必须将 `HttpContext` 对象作为参数传递，如下所示：

```csharp
...
await next(context);
...
```

基于类的中间件组件通过 `UseMiddleware` 方法添加到管道中，该方法接受中间件作为类型参数，如清单 12-8 所示。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.Use(async (context, next) => {
    if (context.Request.Method == HttpMethods.Get
        && context.Request.Query["custom"] == "true") {
        context.Response.ContentType = "text/plain";
        await context.Response.WriteAsync("Custom Middleware \n");
    }
    await next();
});
app.UseMiddleware<QueryStringMiddleWare>();
app.MapGet("/", () => "Hello World!");
app.Run();
```

*清单 12-8 在 Platform 文件夹的 Program.cs 文件中添加基于类的中间件组件*

当 ASP.NET Core 启动时，`QueryStringMiddleware` 类将被实例化，并且其 `Invoke` 方法将在收到请求时被调用来处理请求。

> **警告**
>
> 单个中间件对象用于处理所有请求，这意味着 `Invoke` 方法中的代码必须是线程安全的。

使用 `dotnet run` 命令启动 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/?custom=true`。你将看到来自两个中间件组件的输出，如图 12-6 所示。

![图 12-6 使用基于类的中间件组件](img/338050_9_En_12_Fig6_HTML.jpg)

### 理解返回管道路径

中间件组件可以在调用 `next` 函数后修改 `HTTPResponse` 对象，如清单 12-9 中的新中间件所示。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
```

# ASP.NET Core 中间件管道

app.Use(async (context, next) => {

await next();

await context.Response

.WriteAsync($"\nStatus Code: { context.Response.StatusCode}");

});

app.Use(async (context, next) => {

if (context.Request.Method == HttpMethods.Get

&& context.Request.Query["custom"] == "true") {

context.Response.ContentType = "text/plain";

await context.Response.WriteAsync("Custom Middleware \n");

}

await next();

});

app.UseMiddleware();

app.MapGet("/", () => "Hello World!");

app.Run();

清单 12-9

在 Platform 文件夹的 `Program.cs` 文件中添加新中间件

新的中间件立即调用 `next` 方法将请求沿管道传递，然后使用 `WriteAsync` 方法向响应体添加一个字符串。这看起来可能是一种奇怪的方法，但它允许中间件通过在调用 `next` 函数前后定义语句，在请求沿管道传递之前和之后对响应进行修改，如图 12-7 所示。

![](img/338050_9_En_12_Fig7_HTML.jpg)

图 12-7 通过 ASP.NET Core 管道传递请求和响应

中间件可以在请求传递之前、请求被其他组件处理之后，或两者兼有地执行操作。结果是多个中间件组件共同贡献于生成的响应，每个组件提供响应的某些方面，或提供稍后在管道中使用的某些功能或数据。

使用 `dotnet run` 命令启动 ASP.NET Core，并使用浏览器请求 `http://localhost:5000`，这将产生包含新中间件组件内容的输出，如图 12-8 所示。

![](img/338050_9_En_12_Fig8_HTML.jpg)

图 12-8 在返回路径中修改响应

**注意**

一旦 ASP.NET Core 开始向客户端发送响应，中间件组件不得更改响应状态码或标头。请检查表 12-6 中描述的 `HasStarted` 属性，以避免异常。

## 短路请求管道

生成完整响应的组件可以选择不调用 `next` 函数，这样请求就不会被传递。不传递请求的组件被称为*短路*管道，清单 12-10 中所示的新中间件组件对针对 `/short` URL 的请求执行了此操作。

```
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.Use(async (context, next) => {

await next();

await context.Response

.WriteAsync($"\nStatus Code: { context.Response.StatusCode}");

});

app.Use(async (context, next) => {

if (context.Request.Path == "/short") {

await context.Response

.WriteAsync($"Request Short Circuited");

} else {

await next();

}

});

app.Use(async (context, next) => {

if (context.Request.Method == HttpMethods.Get

&& context.Request.Query["custom"] == "true") {

context.Response.ContentType = "text/plain";

await context.Response.WriteAsync("Custom Middleware \n");

}

await next();

});

app.UseMiddleware();

app.MapGet("/", () => "Hello World!");

app.Run();
```

清单 12-10 在 Platform 文件夹的 `Program.cs` 文件中短路请求管道

新的中间件检查 `HttpRequest` 对象的 `Path` 属性，以查看请求是否针对 `/short` URL；如果是，则调用 `WriteAsync` 方法而不调用 `next` 函数。要查看效果，请重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/short?custom=true`，这将产生如图 12-9 所示的输出。

![](img/338050_9_En_12_Fig9_HTML.jpg)

图 12-9 短路请求管道

即使 URL 包含管道中下一个组件所期望的查询字符串参数，请求也不会被转发，因此该中间件不会被使用。但请注意，管道中的前一个组件已将其消息添加到响应中。这是因为短路仅阻止管道中更靠后的组件被使用，而不会影响更靠前的组件，如图 12-10 所示。

![](img/338050_9_En_12_Fig10_HTML.jpg)

图 12-10 短路请求管道

## 创建管道分支

`Map` 方法用于创建管道的一个部分，用于处理特定 URL 的请求，从而创建一个独立的中间件组件序列，如清单 12-11 所示。

```
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

((IApplicationBuilder)app).Map("/branch", branch => {

branch.UseMiddleware();

branch.Use(async (HttpContext context, Func next) => {

await context.Response.WriteAsync($"Branch Middleware");

});

});

app.UseMiddleware();

app.MapGet("/", () => "Hello World!");

app.Run();
```

清单 12-11 在 Platform 文件夹的 `Program.cs` 文件中创建管道分支

如第 5 章所述，使用全局导入需要消除 `WebApplication` 类实现的不同接口所定义的名为 `Map` 的扩展方法之间的歧义。在这种情况下，需要的是 `IApplicationBuilder` 接口的 `Map` 扩展方法，并且需要进行强制转换以确保调用的是此方法：

```
...

((IApplicationBuilder) app).Map("/branch", branch => {

...
```

### 使用谓词进行分支

ASP.NET Core 还支持 `MapWhen` 方法，该方法可以使用谓词匹配请求，从而允许根据 URL 以外的条件将请求选择到管道分支。

`MapWhen` 方法的参数包括一个谓词函数，该函数接收一个 `HttpContext`，并为应遵循该分支的请求返回 `true`；以及一个函数，该函数接收一个代表管道分支的 `IApplicationBuilder` 对象，并向其添加中间件。以下是使用 `MapWhen` 方法分支管道的示例：

```csharp
app.MapWhen(context => context.Request.Query.Keys.Contains("branch"),
    branch => {
        // ...在此处添加中间件组件...
    });
```

对于查询字符串中包含名为 `branch` 的参数的请求，谓词函数返回 `true` 以进行分支。不需要强制转换为 `IApplicationBuilder` 接口，因为只定义了一个 `MapWhen` 扩展方法。

### 创建终端中间件

终端中间件永远不会将请求转发给其他组件，并且始终标记请求管道的结束。`Program.cs` 文件中有一个终端中间件组件，如下所示：

```csharp
branch.Use(async (context, next) => {
    await context.Response.WriteAsync($"分支中间件");
});
```

ASP.NET Core 支持 `Run` 方法作为创建终端中间件的便捷功能，这明确表明中间件组件不会转发请求，并且已做出不调用 `next` 函数的审慎决定。在清单 12-12 中，我在管道分支中使用了 `Run` 方法作为终端中间件。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
((IApplicationBuilder)app).Map("/branch", branch => {
    branch.UseMiddleware();
    branch.Run(async (context) => {
        await context.Response.WriteAsync($"分支中间件");
    });
});
app.UseMiddleware();
app.MapGet("/", () => "Hello World!");
app.Run();
```

清单 12-12 在 Platform 文件夹的 `Program.cs` 文件中使用 `Run` 方法

传递给 `Run` 方法的中间件函数仅接收一个 `HttpContext` 对象，并且不必定义未使用的参数。在后台，`Run` 方法是通过 `Use` 方法实现的，此功能仅作为便捷方式提供。

> **警告**：在终端组件之后添加到管道的中间件永远不会收到请求。如果在管道结束前添加终端组件，ASP.NET Core 不会发出警告。

可以编写基于类的组件，使其既可用作常规中间件，也可用作终端中间件，如清单 12-13 所示。

```csharp
namespace Platform {
    public class QueryStringMiddleWare {
        private RequestDelegate? next;
        public QueryStringMiddleWare() {
            // 不执行任何操作
        }
        public QueryStringMiddleWare(RequestDelegate nextDelegate) {
            next = nextDelegate;
        }
        public async Task Invoke(HttpContext context) {
            if (context.Request.Method == HttpMethods.Get
                && context.Request.Query["custom"] == "true") {
                if (!context.Response.HasStarted) {
                    context.Response.ContentType = "text/plain";
                }
                await context.Response.WriteAsync("基于类的中间件 \n");
            }
            if (next != null) {
                await next(context);
            }
        }
    }
}
```

清单 12-13 在 Platform 文件夹的 `Middleware.cs` 文件中添加终端支持

仅当构造函数为 `nextDelegate` 参数提供了非 `null` 值时，该组件才会转发请求。清单 12-14 展示了该组件在标准形式和终端形式下的应用。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
((IApplicationBuilder)app).Map("/branch", branch => {
    branch.Run(new Platform.QueryStringMiddleWare().Invoke);
});
app.UseMiddleware();
app.MapGet("/", () => "Hello World!");
app.Run();
```

清单 12-14 在 Platform 文件夹的 `Program.cs` 文件中应用基于类的中间件

终端中间件没有与 `UseMiddleware` 方法等效的方法，因此必须通过创建中间件类的新实例并选择其 `Invoke` 方法来使用 `Run` 方法。使用 `Run` 方法不会改变中间件的输出，您可以通过重启 ASP.NET Core 并导航到 `http://localhost:5000/branch?custom=true` URL 来查看，该 URL 产生的内容如图 12-13 所示。

![图 12-13 使用 `Run` 方法创建终端中间件](img/338050_9_En_12_Fig13_HTML.jpg)

### 配置中间件

有一种常见的配置中间件的模式，称为*选项模式*，后续章节中描述的一些内置中间件组件会使用该模式。

起点是定义一个包含中间件组件配置选项的类。在 `Platform` 文件夹中添加一个名为 `MessageOptions.cs` 的类文件，其代码如清单 12-15 所示。

```csharp
namespace Platform {
    public class MessageOptions {
        public string CityName { get; set; } = "New York";
        public string CountryName{ get; set; } = "USA";
    }
}
```

清单 12-15 Platform 文件夹中 `MessageOptions.cs` 文件的内容

`MessageOptions` 类定义了描述城市和国家的属性。在清单 12-16 中，我使用了选项模式来创建一个自定义中间件组件，该组件依赖 `MessageOptions` 类进行配置。为简洁起见，我还删除了之前示例中的一些中间件。

```csharp
using Microsoft.Extensions.Options;
using Platform;
```

# 选项模式

## 基本用法

选项通过 `WebApplicationBuilder` 类定义的 `Services.Configure` 方法进行设置，使用泛型类型参数，如下所示：

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure(options => {
    options.CityName = "Albany";
});

var app = builder.Build();
```

此语句使用 `MessageOptions` 类创建选项，并更改 `CityName` 属性的值。当应用程序启动时，ASP.NET Core 平台将创建 `MessageOptions` 类的新实例，并将其传递给作为 `Configure` 方法参数提供的函数，从而允许更改默认选项值。这些选项将作为服务提供，这意味着此语句必须在调用 `Build` 方法之前出现，如清单所示。

## 在中间件中使用选项

中间件组件可以通过为处理请求的函数定义一个参数来访问配置选项，如下所示：

```csharp
app.MapGet("/location", async (HttpContext context,
    IOptions<MessageOptions> msgOpts) => {
    Platform.MessageOptions opts = msgOpts.Value;
    await context.Response.WriteAsync($"{opts.CityName}, {opts.CountryName}");
});
```

一些用于注册中间件组件的扩展方法会接受任何处理请求的函数。当处理请求时，ASP.NET Core 平台会检查该函数以查找需要服务的参数，这允许中间件组件在其生成的响应中使用配置选项：

```csharp
app.MapGet("/", () => "Hello World!");
```

这是一个依赖注入的示例，我在第 14 章中详细描述了它。不过现在，你可以通过重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/location` 来查看中间件组件如何使用选项模式，这将产生如图 12-14 所示的响应。

![图 12-14 使用选项模式](img/338050_9_En_12_Fig14_HTML.jpg)

## 将选项模式用于基于类的中间件

选项模式也可以用于基于类的中间件，其应用方式类似。将清单 12-17 中所示的语句添加到 `Middleware.cs` 文件中，以定义一个使用 `MessageOptions` 类进行配置的基于类的中间件组件。

```csharp
using Microsoft.Extensions.Options;

namespace Platform {

    public class QueryStringMiddleWare {
        private RequestDelegate? next;
        // ...为简洁起见，省略了语句...
    }

    public class LocationMiddleware {
        private RequestDelegate next;
        private MessageOptions options;

        public LocationMiddleware(RequestDelegate nextDelegate,
            IOptions<MessageOptions> opts) {
            next = nextDelegate;
            options = opts.Value;
        }

        public async Task Invoke(HttpContext context) {
            if (context.Request.Path == "/location") {
                await context.Response
                    .WriteAsync($"{options.CityName}, {options.CountryName}");
            } else {
                await next(context);
            }
        }
    }
}
```

`LocationMiddleware` 类定义了一个 `IOptions<MessageOptions>` 构造函数参数，该参数可在 `Invoke` 方法中用于访问选项设置。

清单 12-18 重新配置了请求管道，用清单 12-17 中的类替换了 lambda 函数中间件组件。

```csharp
//using Microsoft.Extensions.Options;
using Platform;

var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure<MessageOptions>(options => {
    options.CityName = "Albany";
});

var app = builder.Build();

app.UseMiddleware<LocationMiddleware>();

app.MapGet("/", () => "Hello World!");

app.Run();
```

**清单 12-18** 在 `Platform` 文件夹的 `Program.cs` 文件中使用基于类的中间件

当执行 `UseMiddleware` 语句时，会检查 `LocationMiddleware` 构造函数，其 `IOptions<MessageOptions>` 参数将使用通过 `Services.Configure` 方法创建的对象来解析。这是通过第 14 章中描述的依赖注入功能完成的，但直接效果是选项模式可用于轻松配置基于类的中间件。重启 ASP.NET Core 并请求 `http://localhost:5000/location` 来测试新的中间件，它将产生与图 12-14 相同的输出。

## 本章小结

在本章中，我重点介绍了 ASP.NET Core 平台，引入了请求管道、中间件组件，并简要介绍了服务。我描述了使用 `web` 模板时添加到项目中的文件，并解释了 `Program` 类的作用。在下一章中，我将介绍 ASP.NET Core URL 路由功能。

## 13. 使用 URL 路由

URL 路由功能通过整合请求 URL 的处理和匹配，使生成响应更加容易。在本章中，我将解释 ASP.NET Core 平台如何支持 URL 路由，展示其用法，并说明为什么它可能比创建自定义中间件组件更可取。表 13-1 将 URL 路由置于上下文中。

> **注意** 本章重点介绍 ASP.NET Core 平台的 URL 路由。有关 ASP.NET Core 更高级部分如何基于本章描述的功能构建的详细信息，请参见第 3 部分。

**表 13-1** 将 URL 路由置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | URL 路由整合了 URL 的处理和匹配，允许称为*端点*的组件生成响应。 |
| 它为什么有用？ | URL 路由消除了每个中间件组件处理 URL 以查看请求是否会被处理或沿管道传递的需要。结果更高效且更易于维护。 |
| 如何使用它？ | URL 路由中间件组件被添加到请求管道中，并配置一组路由。每个路由包含一个 URL 路径和一个委托，当收到具有匹配路径的请求时，该委托将生成响应。 |
| 是否有任何陷阱或限制？ | 为复杂应用支持的所有 URL 定义匹配的路由集可能很困难。 |
| 是否有替代方案？ | URL 路由是可选的，可以使用自定义中间件组件代替。 |

表 13-2 总结了本章内容。

**表 13-2** 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 处理特定 URL 集的请求 | 定义一个模式与所需 URL 匹配的路由。 | 1–7 |
| 从 URL 中提取值 | 使用段变量。 | 8–11, 15 |
| 生成 URL | 使用链接生成器从路由生成 URL。 | 12–14, 16 |
| 匹配具有不同段数的 URL | 在 URL 路由模式中使用可选段或通配段。 | 17–19 |
| 限制匹配 | 在 URL 路由模式中使用约束。 | 20–22, 24–27 |
| 匹配未以其他方式处理的请求 | 定义回退路由。 | 23 |
| 查看哪个端点将处理请求 | 使用路由上下文数据。 | 28 |

## 本章准备

在本章中，我继续使用第 12 章中的 `Platform` 项目。为准备本章，请在 `Platform` 文件夹中添加一个名为 `Population.cs` 的文件，其中包含清单 13-1 所示的代码。

> **提示** 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```csharp
namespace Platform {

public class Population {

private RequestDelegate? next;

public Population() { }

public Population(RequestDelegate nextDelegate) {

next = nextDelegate;

}

public async Task Invoke(HttpContext context) {

string[] parts = context.Request.Path.ToString()

.Split("/", StringSplitOptions.RemoveEmptyEntries);

if (parts.Length == 2 && parts[0] == "population") {

string city = parts[1];

int? pop = null;

switch (city.ToLower()) {

case "london":

pop = 8_136_000;

break;

case "paris":

pop = 2_141_000;

break;

case "monaco":

pop = 39_000;

break;

}

if (pop.HasValue) {

await context.Response

.WriteAsync($"City: {city}, Population: {pop}");

return;

}

}

if (next != null) {

await next(context);

}

}

}

}
```

**清单 13-1** `Platform` 文件夹中 `Population.cs` 文件的内容

这个中间件组件响应 `/population/<city>` 的请求，其中 `<city>` 是 `london`、`paris` 或 `monaco`。中间件组件拆分 URL 路径字符串，检查其是否具有预期的长度，并使用 `switch` 语句确定它是否是对其可以响应的 URL 的请求。如果 URL 与中间件正在查找的模式匹配，则生成响应；否则，请求将沿管道传递。

在 `Platform` 文件夹中添加一个名为 `Capital.cs` 的类文件，其中包含清单 13-2 所示的代码。

```csharp
namespace Platform {

public class Capital {

private RequestDelegate? next;

public Capital() { }

public Capital(RequestDelegate nextDelegate) {

next = nextDelegate;

}

public async Task Invoke(HttpContext context) {

string[] parts = context.Request.Path.ToString()

.Split("/", StringSplitOptions.RemoveEmptyEntries);

if (parts.Length == 2 && parts[0] == "capital") {

string? capital = null;

string country = parts[1];

switch (country.ToLower()) {

case "uk":

capital = "London";

break;

case "france":

capital = "Paris";

break;

case "monaco":

context.Response.Redirect($"/population/{country}");

return;

}

if (capital != null) {

await context.Response

.WriteAsync($"{capital} is the capital of {country}");

return;

}

}

if (next != null) {

await next(context);

}

}

}

}
```

**清单 13-2** `Platform` 文件夹中 `Capital.cs` 文件的内容

该中间件组件用于查找针对 `/capital/<country>` 的请求，其中 `<country>` 为 `uk`、`france` 或 `monaco`。它会显示英国和法国的首都，但对于既是城市又是国家的摩纳哥的请求，则会被重定向到 `/population/monaco`。

**清单 13-3** 替换了上一章的中间件示例，并将新的中间件组件添加到请求管道中。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.UseMiddleware<Population>();

app.UseMiddleware<Capital>();

app.Run(async (context) => {
```

await context.Response.WriteAsync("Terminal Middleware Reached");

});

app.Run();

```
清单 13-3 替换 `Platform` 文件夹中 `Program.cs` 文件的内容

通过在 `Platform` 文件夹中运行清单 13-4 所示的命令来启动 ASP.NET Core。

```
dotnet run
```

清单 13-4 启动 ASP.NET Core 运行时

导航至 `http://localhost:5000/population/london`，您将看到图 13-1 左侧的输出。导航至 `http://localhost:5000/capital/france` 可查看另一个中间件组件的输出，如图 13-1 右侧所示。

![](img/338050_9_En_13_Fig1_HTML.jpg)

图 13-1 运行示例应用程序

## 理解 URL 路由

每个中间件组件都会决定是否对沿管道传递的请求进行处理。有些组件会查找特定的标头或查询字符串值，但大多数组件（尤其是终端和短路组件）都试图匹配 URL。

当请求沿管道传递时，每个中间件组件都必须重复执行相同的步骤。您可以在上一节定义的中间件中看到这一点，这两个组件都经历了相同的过程：拆分 URL、检查部分数量、检查第一部分，等等。

这种方法远非理想。它效率低下，因为处理 URL 时重复了相同的操作集。它难以维护，因为每个组件要查找的 URL 都隐藏在其代码中。它很容易出错，因为更改必须在多个地方仔细处理。例如，`Capital` 组件将请求重定向到路径以 `/population` 开头的 URL，该 URL 由 `Population` 组件处理。如果 `Population` 组件被修改为支持 `/size` URL，那么此更改也必须反映在 `Capital` 组件中。

真实的应用程序可以支持复杂的 URL 集，并且完全通过单个中间件组件进行工作更改可能很困难。

URL 路由通过引入负责匹配请求 URL 的中间件来解决这些问题，这样称为*端点*的组件就可以专注于响应。端点与其所需 URL 之间的映射关系在*路由*中表达。路由中间件处理 URL、检查路由集并找到处理请求的端点，这个过程称为*路由*。

## 添加路由中间件并定义端点

路由中间件使用两个独立的方法添加：`UseRouting` 和 `UseEndpoints`。`UseRouting` 方法将负责处理请求的中间件添加到管道中。`UseEndpoints` 方法用于定义将 URL 匹配到端点的路由。URL 使用与请求 URL 路径进行比较的模式进行匹配，每条路由都会创建一个 URL 模式与一个端点之间的关系。清单 13-5 展示了路由中间件的使用，并包含一个简单的路由。

> 提示
> 我将在“在中间件组件中访问端点”一节中解释为什么有两种路由方法。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.UseMiddleware();

app.UseMiddleware();

app.UseRouting();

app.UseEndpoints(endpoints => {

endpoints.MapGet("routing", async context => {

await context.Response.WriteAsync("Request Was Routed");

});

});

app.Run(async (context) => {

await context.Response.WriteAsync("Terminal Middleware Reached");

});

app.Run();
```

清单 13-5 在 `Platform` 文件夹的 `Program.cs` 文件中使用路由中间件

`UseRouting` 方法没有参数。`UseEndpoints` 方法接收一个接受 `IEndpointRouteBuilder` 对象的函数，并使用表 13-3 中描述的扩展方法创建路由。

> 提示
> 还有一些扩展方法用于为 ASP.NET Core 的其他部分（例如 MVC 框架）设置端点，如第 3 部分所述。

表 13-3 `IEndpointRouteBuilder` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `MapGet(pattern, endpoint)` | 此方法将匹配 URL 模式的 HTTP GET 请求路由到端点。 |
| `MapPost(pattern, endpoint)` | 此方法将匹配 URL 模式的 HTTP POST 请求路由到端点。 |
| `MapPut(pattern, endpoint)` | 此方法将匹配 URL 模式的 HTTP PUT 请求路由到端点。 |
| `MapDelete(pattern, endpoint)` | 此方法将匹配 URL 模式的 HTTP DELETE 请求路由到端点。 |
| `MapMethods(pattern, methods, endpoint)` | 此方法将使用指定 HTTP 方法之一且匹配 URL 模式的请求路由到端点。 |
| `Map(pattern, endpoint)` | 此方法将所有匹配 URL 模式的 HTTP 请求路由到端点。 |

端点使用 `RequestDelegate` 定义，该委托与常规中间件使用的委托相同，因此端点是接收 `HttpContext` 对象并使用它生成响应的异步方法。这意味着第 12 章中描述的中间件组件的功能也可以在端点中使用。

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/routing` 来测试新路由。当匹配请求时，路由中间件将路由的 URL 模式应用于 URL 的路径部分。路径通过 `/` 字符与主机名分隔，如图 13-2 所示。

![](img/338050_9_En_13_Fig2_HTML.jpg)

图 13-2 URL 路径

URL 中的路径与路由中指定的模式匹配。

```
...

endpoints.MapGet("routing", async context => {

...

```

URL 模式在表达时不带前导 `/` 字符，该字符不是 URL 路径的一部分。当请求 URL 路径匹配 URL 模式时，请求将被转发到端点函数，该函数生成如图 13-3 所示的响应。

![](img/338050_9_En_13_Fig3_HTML.jpg)

图 13-3 使用端点生成响应

当路由匹配到 URL 时，路由中间件会短路管道，以便仅由路由的端点生成响应。请求不会被转发到请求管道中稍后出现的其他端点或中间件组件。如果请求 URL 未被任何路由匹配，则路由中间件将请求传递给请求管道中的下一个中间件组件。要测试此行为，请请求 `http://localhost:5000/notrouted` URL，其路径与清单 13-5 中定义的路由模式不匹配。

路由中间件无法将 URL 路径匹配到路由，并将请求转发，该请求到达终端中间件，产生如图 13-4 所示的响应。

![](img/338050_9_En_13_Fig4_HTML.jpg)

图 13-4 请求没有匹配路由的 URL

端点生成响应的方式与前面章节演示的中间件组件相同：它们接收一个 `HttpContext` 对象，该对象通过 `HttpRequest` 和 `HttpResponse` 对象提供对请求和响应的访问。这意味着任何中间件组件也可以用作端点。清单 13-6 添加了一个路由，该路由使用 `Capital` 和 `Population` 中间件组件作为端点。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

//app.UseMiddleware();

//app.UseMiddleware();

app.UseRouting();

app.UseEndpoints(endpoints => {

endpoints.MapGet("routing", async context => {

await context.Response.WriteAsync("Request Was Routed");

});

endpoints.MapGet("capital/uk", new Capital().Invoke);

endpoints.MapGet("population/paris", new Population().Invoke);

});

app.Run(async (context) => {

await context.Response.WriteAsync("Terminal Middleware Reached");

});
```

app.Run();

### 清单 13-6

在 Platform 文件夹的 `Program.cs` 文件中将组件用作端点

```csharp
// 代码内容（此处省略，保持原样）
```

像这样使用中间件组件很笨拙，因为我需要创建类的新实例来选择 `Invoke` 方法作为端点。路由使用的 URL 模式仅支持中间件组件支持的某些 URL，但理解端点依赖于前面章节熟悉的功能是有用的。要测试新路由，请重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/capital/uk` 和 `http://localhost:5000/population/paris`，这将产生如图 13-5 所示的结果。

![图 13-5 使用中间件组件作为端点](img/338050_9_En_13_Fig5_HTML.jpg)

### 简化管道配置

我演示了 `UseRouting` 和 `UseEndpoints` 方法的使用，因为我想强调路由建立在标准管道功能之上，并使用常规中间件组件实现。

然而，作为简化 ASP.NET Core 应用程序配置的一部分，Microsoft 会自动将 `UseRouting` 和 `UseEndpoints` 方法应用于请求管道，这意味着表 13-3 中描述的方法可以直接在 `WebApplication.CreateBuilder` 方法返回的 `WebApplication` 对象上使用，如清单 13-7 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("routing", async context => {

    await context.Response.WriteAsync("Request Was Routed");

});

app.MapGet("capital/uk", new Capital().Invoke);

app.MapGet("population/paris", new Population().Invoke);

//app.Run(async (context) => {

//    await context.Response.WriteAsync("Terminal Middleware Reached");

//});

app.Run();
```

#### 清单 13-7

在 Platform 文件夹的 `Program.cs` 文件中简化代码

`WebApplication` 类实现了 `IEndpointRouteBuilder` 接口，这意味着可以更简洁地创建端点。在幕后，路由中间件仍然负责匹配请求和选择路由。请注意，我已从管道中移除了终端中间件组件。在前面的示例中，我显式添加到管道中的路由中间件仅在没有路由匹配时才会将请求沿管道转发。像清单 13-7 那样直接定义路由会改变此行为，使得请求始终被转发，这意味着终端中间件将用于每个请求。我将在“定义回退路由”部分向您展示一种替代终端中间件的方法，该方法是 URL 路由系统的一部分，但重要的是要理解，使用简化的管道配置不仅减少了 `Program.cs` 文件中的代码量，还可能改变请求的处理方式。

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/capital/uk` 和 `http://localhost:5000/population/paris`，这将产生如图 13-5 所示的结果。

### 理解 URL 模式

使用中间件组件作为端点表明 URL 路由建立在标准的 ASP.NET Core 平台功能之上。虽然可以通过检查路由来查看应用程序处理的 URL，但并非 `Capital` 和 `Population` 类理解的所有 URL 都被路由，并且没有效率提升，因为 URL 被路由中间件处理一次以选择路由，然后再次被 `Capital` 或 `Population` 类处理以提取它们所需的数据值。

## 使用 URL 模式进行改进

要进行改进，需要更深入地了解 URL 模式的使用方式。当请求到达时，路由中间件会处理 URL，从其路径中提取段，这些段是由 `/` 字符分隔的路径部分，如图 13-6 所示。

![图 13-6 URL 段](img/338050_9_En_13_Fig6_HTML.jpg)

路由中间件还会从 URL 路由模式中提取段，如图 13-7 所示。

![图 13-7 URL 模式段](img/338050_9_En_13_Fig7_HTML.jpg)

为了路由请求，会将 URL 模式中的段与请求中的段进行比较，以查看它们是否匹配。如果请求的路径包含相同数量的段，并且每个段的内容与 URL 模式中的段相同，则该请求会被路由到端点，如表 13-4 所总结。

**表 13-4** 匹配 URL 段

| URL 路径 | 描述 |
| --- | --- |
| `/capital` | 不匹配——段太少 |
| `/capital/europe/uk` | 不匹配——段太多 |
| `/name/uk` | 不匹配——第一个段不是 `capital` |
| `/capital/uk` | 匹配 |

### 在 URL 模式中使用段变量

清单 13-7 中使用的 URL 模式使用了*字面量段*，也称为*静态段*，它使用固定字符串来匹配请求。例如，模式中的第一个段只会匹配路径中第一个段为 `capital` 的请求，而模式中的第二个段只会匹配第二个段为 `uk` 的请求。将这些结合起来，你就能明白为什么该路由只匹配路径为 `/capital/uk` 的请求。

*段变量*，也称为*路由参数*，扩展了模式段可以匹配的路径段范围，从而实现更灵活的路由。段变量被赋予一个名称，并用花括号（`{` 和 `}` 字符）表示，如清单 13-8 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("{first}/{second}/{third}", async context => {

    await context.Response.WriteAsync("请求已被路由\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/uk", new Capital().Invoke);

app.MapGet("population/paris", new Population().Invoke);

app.Run();
```

**清单 13-8** 在`Platform`文件夹的`Program.cs`文件中使用段变量

URL 模式`{first}/{second}/{third}`匹配路径包含三个段的 URL，无论这些段的内容是什么。当使用段变量时，路由中间件会向端点提供它们所匹配的 URL 路径段的内容。此内容可通过`HttpRequest.RouteValues`属性获取，该属性返回一个`RouteValuesDictionary`对象。表 13-5 描述了最有用的`RouteValuesDictionary`成员。

**表 13-5** 有用的`RouteValuesDictionary`成员

| 名称 | 描述 |
| --- | --- |
| `[key]` | 该类定义了一个索引器，允许通过键检索值。 |
| `Keys` | 此属性返回段变量名称的集合。 |
| `Values` | 此属性返回段变量值的集合。 |
| `Count` | 此属性返回段变量的数量。 |
| `ContainsKey(key)` | 如果路由数据包含指定键的值，则此方法返回`true`。 |

**提示**
有一些保留字不能用作段变量的名称：`action`、`area`、`controller`、`handler`和`page`。

`RouteValuesDictionary`类是可枚举的，这意味着它可以在`foreach`循环中使用，以生成`KeyValuePair<string, object>`对象的序列，每个对象对应一个段变量的名称以及从请求 URL 中提取的相应值。清单 13-8 中的端点枚举了`HttpRequest.RouteValues`属性，以生成一个响应，列出 URL 模式匹配的段变量的名称和值。

段变量的名称是`first`、`second`和`third`，你可以通过重启 ASP.NET Core 并请求任意三个段的 URL（例如`http://localhost:5000/apples/oranges/cherries`）来查看从 URL 中提取的值，这将产生如图 13-8 所示的响应。

![](img/338050_9_En_13_Fig8_HTML.jpg)

**图 13-8** 使用段变量

## 理解路由选择

在处理请求时，中间件会找到所有可以匹配该请求的路由，并为每个路由打分，得分最低的路由被选中来处理该路由。评分过程很复杂，但效果是最具体的路由会接收到请求。这意味着字面量段优先于段变量，并且带有约束的段变量优先于没有约束的段变量（约束将在本章后面的“约束段匹配”部分中描述）。评分系统可能会产生令人惊讶的结果，你应该检查以确保应用程序支持的 URL 能够被你期望的路由匹配。

如果两个路由得分相同，意味着它们同样适合路由该请求，则会抛出一个异常，指示路由选择不明确。有关如何避免不明确路由的详细信息，请参阅本章后面的“避免不明确路由异常”部分。

## 将中间件重构为端点

端点通常依赖路由中间件来提供特定的段变量，而不是枚举所有段变量。通过依赖 URL 模式来提供特定值，我可以重构`Capital`和`Population`类，使其依赖于路由数据，如清单 13-9 所示。

```csharp
namespace Platform {

    public class Capital {

        public static async Task Endpoint(HttpContext context) {

            string? capital = null;

            string? country = context.Request.RouteValues["country"] as string;

            switch ((country ?? "").ToLower()) {

                case "uk":

                    capital = "London";

                    break;

                case "france":

                    capital = "Paris";

                    break;

                case "monaco":

                    context.Response.Redirect($"/population/{country}");

                    return;

            }

            if (capital != null) {

                await context.Response

                    .WriteAsync($"{capital} is the capital of {country}");

            } else {

                context.Response.StatusCode = StatusCodes.Status404NotFound;

            }

        }

    }

}
```

**清单 13-9** 在`Platform`文件夹的`Capital.cs`文件中依赖路由数据

中间件组件可以用作端点，但一旦依赖于路由中间件提供的数据，反过来就不成立了。在清单 13-9 中，我使用路由数据通过`RouteValuesDictionary`类定义的索引器获取名为`country`的段变量的值。

```csharp
...

string country = context.Request.RouteValues["country"] as string;

...
```

索引器返回一个`object`值，使用`as`关键字将其转换为`string`。该清单删除了将请求沿管道传递的语句，路由中间件代表端点处理这些请求。段变量的使用意味着请求可能会被路由到端点，并带有不支持的数值，因此我添加了一条语句，为端点无法识别的国家返回 404 状态码。

我移除了构造函数，并将`Invoke`实例方法替换为名为`Endpoint`的`static`方法，这更符合端点（endpoint）在路由中的使用方式。清单 13-10 对`Population`类应用了相同的更改，将其从标准中间件组件转换为一个端点，该端点依赖于路由中间件来处理 URL。

```csharp
namespace Platform {

    public class Population {

        public static async Task Endpoint(HttpContext context) {

            string? city = context.Request.RouteValues["city"] as string;

            int? pop = null;

            switch ((city ?? "").ToLower()) {

                case "london":

                    pop = 8_136_000;

                    break;

                case "paris":

                    pop = 2_141_000;

                    break;

                case "monaco":

                    pop = 39_000;

                    break;

            }

            if (pop.HasValue) {

                await context.Response

                    .WriteAsync($"City: {city}, Population: {pop}");

            } else {

                context.Response.StatusCode = StatusCodes.Status404NotFound;

            }

        }

    }

}
```

**清单 13-10** 在`Platform`文件夹的`Population.cs`文件中依赖路由数据

改为静态方法简化了定义路由时端点的使用，如清单 13-11 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("{first}/{second}/{third}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country}", Capital.Endpoint);

app.MapGet("population/{city}", Population.Endpoint);

app.Run();
```

**清单 13-11** 在`Platform`文件夹的`Program.cs`文件中更新路由

新的路由匹配路径包含两个段的 URL，其中第一个段是`capital`或`population`。第二个段的内容被分配给名为`country`和`city`的段变量，这使得端点能够支持本章开头处理的所有 URL 集合，而无需直接处理 URL。要测试新路由，请重启 ASP.NET Core 并请求`http://localhost:5000/capital/uk`和`http://localhost:5000/population/london`，这将产生如图 13-9 所示的响应。

![img/338050_9_En_13_Fig9_HTML.jpg](img/338050_9_En_13_Fig9_HTML.jpg)
*Figure 13-9: Using segment variables in endpoints*

这些更改解决了我在本章开头描述的两个问题。效率得到了提升，因为 URL 仅由路由中间件处理一次，而不是由多个组件处理。并且，由于 URL 模式显示了请求将如何被匹配，因此更容易看出每个端点支持的 URL。

## 从路由生成 URL

最后一个问题是进行更改的困难。`Capital`端点仍然对`Population`端点支持的 URL 存在硬编码依赖。为了打破这种依赖，路由系统允许通过为段变量提供数据值来生成 URL。第一步是为将成为生成 URL 目标的路由分配一个名称，如清单 13-12 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("{first}/{second}/{third}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country}", Capital.Endpoint);

app.MapGet("population/{city}", Population.Endpoint)

    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

*Listing 13-12: Naming a Route in the Program.cs File in the Platform Folder*

`WithMetadata`方法用于`MapGet`方法的结果，以向路由分配元数据。生成 URL 所需的唯一元数据是一个名称，通过传递一个新的`RouteNameMetadata`对象来分配，其构造函数参数指定了用于引用该路由的名称。清单中更改的效果是将路由名称分配为`population`。

> **提示**
> 命名路由有助于避免生成的链接指向非预期的路由，但也可以省略名称，在这种情况下，路由系统将尝试找到最佳匹配的路由。

在清单 13-13 中，我修改了`Capital`端点，移除了对`/population` URL 的直接依赖，并依赖路由功能来生成 URL。

```csharp
namespace Platform {

    public class Capital {

        public static async Task Endpoint(HttpContext context) {

            string? capital = null;

            string? country = context.Request.RouteValues["country"] as string;

            switch ((country ?? "").ToLower()) {

                case "uk":

                    capital = "London";

                    break;

                case "france":

                    capital = "Paris";

                    break;

                case "monaco":

                    LinkGenerator? generator =

                        context.RequestServices.GetService<LinkGenerator>();

                    string? url = generator?.GetPathByRouteValues(context,

                        "population", new { city = country });

                    if (url != null) {

                        context.Response.Redirect(url);

                    }

                    return;

            }

            if (capital != null) {

                await context.Response

                    .WriteAsync($"{capital} is the capital of {country}");

            } else {

                context.Response.StatusCode = StatusCodes.Status404NotFound;

            }

        }

    }

}
```

*Listing 13-13: Generating a URL in the Capital.cs File in the Platform Folder*

URL 是使用`LinkGenerator`类生成的。你不能直接创建一个新的`LinkGenerator`实例；必须使用第 14 章描述的依赖注入功能来获取一个。对于本章，只需知道以下语句获取了端点将使用的`LinkGenerator`对象即可：

```csharp
...

LinkGenerator? generator = context.RequestServices.GetService<LinkGenerator>();

...
```

`LinkGenerator`类提供了`GetPathByRouteValues`方法，用于生成重定向中使用的 URL。

```csharp
...

generator?.GetPathByRouteValues(context,"population", new { city = country });

...
```

`GetPathByRouteValues`方法的参数是端点的`HttpContext`对象、将用于生成链接的路由名称，以及一个用于提供段变量值的对象。`GetPathByRouteValues`方法返回一个将被路由到`Population`端点的 URL，这可以通过重启 ASP.NET Core 并请求`http://localhost:5000/capital/monaco` URL 来确认。该请求将被路由到`Capital`端点，该端点将生成 URL 并使用它来重定向浏览器，产生如图 13-10 所示的结果。

![img/338050_9_En_13_Fig10_HTML.jpg](img/338050_9_En_13_Fig10_HTML.jpg)
*Figure 13-10: Generating a URL*

这种方法的好处是 URL 是从命名路由的 URL 模式生成的，这意味着 URL 模式的更改会反映在生成的 URL 中，而无需更改端点。为了演示，清单 13-14 更改了 URL 模式。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("{first}/{second}/{third}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country}", Capital.Endpoint);

app.MapGet("size/{city}", Population.Endpoint)

    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

*Listing 13-14: Changing a URL Pattern in the Program.cs File in the Platform Folder*

分配给路由的名称保持不变，这确保了生成的 URL 指向相同的端点。要查看新模式的效果，请重启 ASP.NET Core 并再次请求 `http://localhost:5000/capital/monaco` URL。重定向将指向一个与修改后的模式匹配的 URL，如图 13-11 所示。此功能解决了我在本章开头描述的最后一个问题，使得更改应用程序支持的 URL 变得容易。

![Figure 13-11](img/338050_9_En_13_Fig11_HTML.jpg)

图 13-11 更改 URL 模式

## URL 路由和区域

URL 路由系统支持一个称为*区域*的功能，它允许应用程序的独立部分拥有自己的控制器、视图和 Razor Pages。我在本书中没有描述区域功能，因为它并未被广泛使用，而且当使用它时，往往带来的问题比解决的问题多。如果你想拆分一个应用程序，那么我建议创建单独的项目。

## 管理 URL 匹配

上一节介绍了基本的 URL 路由功能，但大多数应用程序需要更多工作来确保 URL 被正确路由，无论是为了增加还是限制路由匹配的 URL 范围。在接下来的章节中，我将向你展示调整 URL 模式以微调匹配过程的不同方法。

### 从单个 URL 段匹配多个值

大多数段变量直接对应 URL 路径中的一个段，但路由中间件能够执行更复杂的匹配，允许将单个段匹配到一个变量，同时丢弃不需要的字符。清单 13-15 定义了一个路由，该路由仅将 URL 段的一部分匹配到一个变量。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("files/{filename}.{ext}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country}", Capital.Endpoint);

app.MapGet("size/{city}", Population.Endpoint)

    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

清单 13-15 在 `Platform` 文件夹的 `Program.cs` 文件中匹配段的一部分

一个 URL 模式可以根据需要包含任意数量的段变量，只要它们由静态字符串分隔。需要静态分隔符是为了让路由中间件知道一个变量的内容在哪里结束，下一个变量的内容在哪里开始。清单 13-15 中的模式匹配名为 `filename` 和 `ext` 的段变量，它们由句点分隔；此模式通常用于处理文件名。要查看该模式如何匹配 URL，请重启 ASP.NET Core 并请求 `http://localhost:5000/files/myfile.txt` URL，这将产生如图 13-12 所示的响应。

![Figure 13-12](img/338050_9_En_13_Fig12_HTML.jpg)

图 13-12 从单个路径段匹配多个值

#### 避免复杂模式不匹配的陷阱

图 13-12 中段变量的顺序表明，包含多个变量的模式段是从右向左匹配的。这在大多数时候并不重要，因为端点不能依赖特定的键顺序，但它确实表明复杂 URL 模式的处理方式不同，这反映了匹配它们的难度。

事实上，匹配过程非常困难，以至于可能会出现意外的匹配失败。随着 ASP.NET Core 的每个版本发布，匹配过程会进行调整以解决问题，但调整往往会引入新问题。在撰写本文时，存在一个关于 URL 模式的问题，即应由第一个变量匹配的内容也作为字面字符串出现在段的开头。通过一个例子更容易理解这一点，如下所示：

```csharp
...

app.MapGet("example/red{color}", async context => {

    ...

```

此模式有一个以字面字符串 `red` 开头的段，后跟一个名为 `color` 的段变量。路由中间件将正确地将该模式与 URL 路径 `example/redgreen` 匹配，并且 `color` 路由变量的值将是 `green`。然而，URL 路径 `example/redredgreen` 将不匹配，因为匹配过程混淆了字面内容的位置与应分配给 `color` 变量的内容的第一部分。当你阅读本书时，这个问题可能已被修复，但复杂模式还会有其他问题。最好保持 URL 模式尽可能简单，并确保获得你期望的匹配结果。

### 为段变量使用默认值

模式可以定义默认值，当 URL 不包含相应段的值时使用这些默认值，从而增加路由可以匹配的 URL 范围。清单 13-16 展示了模式中默认值的使用。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("files/{filename}.{ext}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country=France}", Capital.Endpoint);

app.MapGet("size/{city}", Population.Endpoint)

    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

清单 13-16 在 `Platform` 文件夹的 `Program.cs` 文件中使用默认值

默认值使用等号和要使用的值来定义。清单中的默认值在 URL 路径中没有第二个段时使用值 `France`。结果是路由可以匹配的 URL 范围增加了，如表 13-6 所述。

表 13-6 匹配 URL

| URL 路径 | 描述 |
| :--- | :--- |
| `/` | 不匹配——段太少 |
| `/city` | 不匹配——第一个段不是 `capital` |
| `/capital` | 匹配，`country` 变量是 `France` |
| `/capital/uk` | 匹配，`country` 变量是 `uk` |
| `/capital/europe/italy` | 不匹配——段太多 |

要测试默认值，请重启 ASP.NET Core 并导航到 `http://localhost:5000/capital`，这将产生如图 13-13 所示的结果。

![Figure 13-13](img/338050_9_En_13_Fig13_HTML.jpg)

图 13-13 为段变量使用默认值

### 在 URL 模式中使用可选段

默认值允许使用更少的段来匹配 URL，但默认值的使用对端点来说并不明显。一些端点定义自己的响应来处理省略段的 URL，为此会使用*可选段*。作为准备，清单 13-17 更新了 `Population` 端点，以便在路由数据中没有 `city` 值时使用默认值。

```csharp
namespace Platform {

    public class Population {

        public static async Task Endpoint(HttpContext context) {

            string city

                = context.Request.RouteValues["city"] as string ?? "london";

            int? pop = null;

            switch (city.ToLower()) {

                case "london":

                    pop = 8_136_000;

                    break;

                case "paris":

                    pop = 2_141_000;

                    break;

                case "monaco":

                    pop = 39_000;

                    break;

            }

            if (pop.HasValue) {

                await context.Response

                    .WriteAsync($"City: {city}, Population: {pop}");

            } else {
```

context.Response.StatusCode = StatusCodes.Status404NotFound;
}
}
}
}
```

*清单 13-17：在 Platform 文件夹的 Population.cs 文件中使用默认值*

此更改使用 `london` 作为默认值，因为没有可用的 `city` 段变量。清单 13-18 更新了 `Population` 端点的路由，使第二个段变为可选。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("files/{filename}.{ext}", async context => {
    await context.Response.WriteAsync("Request Was Routed\n");
    foreach (var kvp in context.Request.RouteValues) {
        await context.Response
            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");
    }
});

app.MapGet("capital/{country=France}", Capital.Endpoint);
app.MapGet("size/{city?}", Population.Endpoint)
    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

*清单 13-18：在 Platform 文件夹的 Program.cs 文件中使用可选段*

可选段通过在变量名后添加问号（`?` 字符）来表示，它允许路由匹配那些没有对应路径段的 URL，如表 13-7 所述。

*表 13-7：匹配 URL*

| URL 路径 | 描述 |
| --- | --- |
| `/` | 不匹配——段数太少。 |
| `/city` | 不匹配——第一个段不是 `size`。 |
| `/size` | 匹配。未向端点提供 `city` 变量的值。 |
| `/size/paris` | 匹配，`city` 变量为 `paris`。 |
| `/size/europe/italy` | 不匹配——段数太多。 |

要测试可选段，请重启 ASP.NET Core 并导航至 `http://localhost:5000/size`，将产生如图 13-14 所示的响应。

![图 13-14](img/338050_9_En_13_Fig14_HTML.jpg)

*图 13-14：使用可选段*

## 使用全捕获段变量

可选段允许模式匹配更短的 URL 路径。而*全捕获*段则相反，它允许路由匹配包含比模式更多段的 URL。全捕获段通过在变量名前添加星号（`*`）来表示，如清单 13-19 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("{first}/{second}/{*catchall}", async context => {
    await context.Response.WriteAsync("Request Was Routed\n");
    foreach (var kvp in context.Request.RouteValues) {
        await context.Response
            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");
    }
});

app.MapGet("capital/{country=France}", Capital.Endpoint);
app.MapGet("size/{city?}", Population.Endpoint)
    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

*清单 13-19：在 Platform 文件夹的 Program.cs 文件中使用全捕获段*

新模式包含两个段变量和一个全捕获段，其结果是该路由将匹配任何路径包含两个或更多段的 URL。此路由中的 URL 模式可以匹配的段数没有上限，任何额外段的内容都会被分配给名为 `catchall` 的段变量。重启 ASP.NET Core 并导航至 `http://localhost:5000/one/two/three/four`，将产生如图 13-15 所示的响应。

![图 13-15](img/338050_9_En_13_Fig15_HTML.jpg)

*图 13-15：使用全捕获段变量*

*提示* 请注意，全捕获段捕获的段以 *段*/*段*/*段* 的形式呈现，端点负责处理该字符串以分解出各个段。

## 约束段匹配

默认值、可选段和全捕获段都增加了路由匹配的 URL 范围。约束则具有相反的效果，它限制匹配。当端点只能处理特定的段内容，或者您希望为不同端点区分匹配紧密相关的 URL 时，这会很有用。约束通过在段变量名后添加冒号（`:` 字符）和约束类型来应用，如清单 13-20 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("{first:int}/{second:bool}", async context => {
    await context.Response.WriteAsync("Request Was Routed\n");
    foreach (var kvp in context.Request.RouteValues) {
        await context.Response
            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");
    }
});

app.MapGet("capital/{country=France}", Capital.Endpoint);
app.MapGet("size/{city?}", Population.Endpoint)
    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

# ASP.NET Core 路由约束

*清单 13-20：在 Platform 文件夹的 Program.cs 文件中应用约束*

此示例约束了第一个段变量，使其仅匹配可解析为 `int` 值的路径段；并约束了第二个段，使其仅匹配可解析为 `bool` 值的路径段。不满足约束条件的值将不会被该路由匹配。表 13-8 描述了 URL 模式约束。

**表 13-8：URL 模式约束**

| 约束 | 描述 |
| --- | --- |
| `alpha` | 此约束匹配字母 *a* 到 *z*（不区分大小写）。 |
| `bool` | 此约束匹配 `true` 和 `false`（不区分大小写）。 |
| `datetime` | 此约束匹配以非本地化固定区域性格式表示的 `DateTime` 值。 |
| `decimal` | 此约束匹配以非本地化固定区域性格式化的 `decimal` 值。 |
| `double` | 此约束匹配以非本地化固定区域性格式化的 `double` 值。 |
| `file` | 此约束匹配内容表示文件名的段，格式为 `name.ext`。不验证文件是否存在。 |
| `float` | 此约束匹配以非本地化固定区域性格式化的 `float` 值。 |
| `guid` | 此约束匹配 `GUID` 值。 |
| `int` | 此约束匹配 `int` 值。 |
| `length(len)` | 此约束匹配具有指定字符数的路径段。 |
| `length(min, max)` | 此约束匹配长度在指定下限和上限之间的路径段。 |
| `long` | 此约束匹配 `long` 值。 |
| `max(val)` | 此约束匹配可解析为小于或等于指定值的 `int` 值的路径段。 |
| `maxlength(len)` | 此约束匹配长度小于或等于指定值的路径段。 |
| `min(val)` | 此约束匹配可解析为大于或等于指定值的 `int` 值的路径段。 |
| `minlength(len)` | 此约束匹配长度大于或等于指定值的路径段。 |
| `nonfile` | 此约束匹配不表示文件名的段，即不会被 `file` 约束匹配的值。 |
| `range(min, max)` | 此约束匹配可解析为 `int` 值且该值在指定的包含范围内的路径段。 |
| `regex(expression)` | 此约束应用正则表达式来匹配路径段。 |

**注意**

某些约束匹配的类型格式可能因区域设置而异。路由中间件不处理本地化格式，只会匹配那些以固定区域性格式表示的值。

要测试这些约束，请重启 ASP.NET Core 并请求 `http://localhost:5000/100/true`，该 URL 的路径段符合清单 13-20 中的约束，并产生如图 13-16 左侧所示的结果。请求 `http://localhost:5000/apples/oranges`，该 URL 具有正确数量的段，但包含不符合约束的值。没有路由匹配该请求，该请求被转发到终端中间件，如图 13-16 右侧所示。

![img/338050_9_En_13_Fig16_HTML.jpg](img/338050_9_En_13_Fig16_HTML.jpg)

图 13-16 测试约束

约束可以组合使用以进一步限制匹配，如清单 13-21 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("{first:alpha:length(3)}/{second:bool}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country=France}", Capital.Endpoint);

app.MapGet("size/{city?}", Population.Endpoint)

    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

清单 13-21 在 Platform 文件夹的 Program.cs 文件中组合 URL 模式约束

约束被组合在一起，只有能够满足所有约束的路径段才会被匹配。清单 13-21 中的组合限制了 URL 模式，使得第一个段只匹配三个字母字符。要测试此模式，请重启 ASP.NET Core 并请求 `http://localhost:5000/dog/true`，这将产生如图 13-17 所示的输出。请求 URL `http://localhost:5000/dogs/true` 将不会匹配该路由，因为第一个段包含四个字符。

![img/338050_9_En_13_Fig17_HTML.jpg](img/338050_9_En_13_Fig17_HTML.jpg)

图 13-17 组合约束

## 将匹配约束到特定的值集合

`regex` 约束应用正则表达式，这为最常见的限制之一提供了基础：仅匹配特定的值集合。在清单 13-22 中，我将 `regex` 约束应用于 `Capital` 端点的路由，因此它将仅接收其能够处理的值的请求。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("{first:alpha:length(3)}/{second:bool}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country:regex(^uk|france|monaco$)}", Capital.Endpoint);

app.MapGet("size/{city?}", Population.Endpoint)

    .WithMetadata(new RouteNameMetadata("population"));

app.Run();
```

清单 13-22 在 Platform 文件夹的 Program.cs 文件中匹配特定值

该路由将仅匹配具有两个段的 URL。第一个段必须是 `capital`，第二个段必须是 `uk`、`france` 或 `monaco`。正则表达式不区分大小写，您可以通过重启 ASP.NET Core 并请求 `http://localhost:5000/capital/UK` 来确认这一点，这将产生如图 13-18 所示的结果。

![img/338050_9_En_13_Fig18_HTML.jpg](img/338050_9_En_13_Fig18_HTML.jpg)

图 13-18 使用正则表达式匹配特定值

**提示**

您可能会发现浏览器请求的是 `/capital/uk`，其中 `uk` 是小写的。如果发生这种情况，请清除浏览器历史记录，然后重试。

## 定义回退路由

回退路由仅在没有其他路由匹配请求时，将请求定向到某个端点。回退路由通过确保路由系统始终生成响应，来防止请求被进一步传递到请求管道中，如清单 13-23 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("{first:alpha:length(3)}/{second:bool}", async context => {

    await context.Response.WriteAsync("Request Was Routed\n");

    foreach (var kvp in context.Request.RouteValues) {

        await context.Response

            .WriteAsync($"{kvp.Key}: {kvp.Value}\n");

    }

});

app.MapGet("capital/{country:regex(^uk|france|monaco$)}", Capital.Endpoint);

app.MapGet("size/{city?}", Population.Endpoint)

    .WithMetadata(new RouteNameMetadata("population"));

app.MapFallback(async context => {
```

清单 13-23 在 Platform 文件夹的 Program.cs 文件中使用回退路由

`MapFallback` 方法创建一个将作为最后手段使用的路由，并且它将匹配任何请求。表 13-9 描述了创建回退路由的方法。（还有一些创建回退路由的方法特定于 ASP.NET Core 的其他部分，将在第 3 部分中描述。）

**表 13-9** 创建回退路由的方法

| 名称 | 描述 |
| --- | --- |
| `MapFallback(endpoint)` | 此方法创建一个回退，将请求路由到某个端点。 |
| `MapFallbackToFile(path)` | 此方法创建一个回退，将请求路由到某个文件。 |

随着清单 13-23 中路由的添加，路由中间件将处理所有请求，包括那些不匹配任何常规路由的请求。重启 ASP.NET Core 并导航到任何路由都无法匹配的 URL，例如 `http://localhost:5000/notmatched`，您将看到如图 13-19 所示的响应。

![](img/338050_9_En_13_Fig19_HTML.jpg)

图 13-19 使用回退路由

## 高级路由特性

前面章节描述的路由特性满足了大多数项目的需求，尤其是因为它们通常通过更高级别的特性（如第 3 部分中描述的 MVC 框架）来访问。对于具有不寻常路由需求的项目，还有一些高级特性，我将在以下章节中描述。

### 创建自定义约束

如果表 13-8 中描述的约束不够用，您可以通过实现 `IRouteConstraint` 接口来定义自己的自定义约束。要创建自定义约束，请在 `Platform` 文件夹中添加一个名为 `CountryRouteConstraint.cs` 的文件，并添加清单 13-24 中所示的代码。

```csharp
namespace Platform {

public class CountryRouteConstraint : IRouteConstraint {

private static string[] countries = { "uk", "france", "monaco" };

public bool Match(HttpContext? httpContext, IRouter? route,

string routeKey, RouteValueDictionary values,

RouteDirection routeDirection) {

string segmentValue = values[routeKey] as string ?? "";

return Array.IndexOf(countries, segmentValue.ToLower()) > -1;

}

}

}
```

清单 13-24 Platform 文件夹中 CountryRouteConstraint.cs 文件的内容

`IRouteConstraint` 接口定义了 `Match` 方法，该方法被调用以允许约束决定请求是否应与路由匹配。`Match` 方法的参数提供了请求的 `HttpContext` 对象、路由、段名称、从 URL 中提取的段变量，以及请求是检查传入还是传出 URL。如果请求满足约束，`Match` 方法返回 `true`，否则返回 `false`。

清单 13-24 中的约束定义了一组国家，这些国家与已应用约束的段变量的值进行比较。如果该段与其中一个国家匹配，则满足约束。自定义约束使用选项模式设置，如清单 13-25 所示。（选项模式在第 12 章中描述。）

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure(opts => {

opts.ConstraintMap.Add("countryName",

typeof(CountryRouteConstraint));

});

var app = builder.Build();

app.MapGet("capital/{country:countryName}", Capital.Endpoint);

app.MapGet("capital/{country:regex(^uk|france|monaco$)}", Capital.Endpoint);

app.MapGet("size/{city?}", Population.Endpoint)

.WithMetadata(new RouteNameMetadata("population"));

app.MapFallback(async context => {

await context.Response.WriteAsync("Routed to fallback endpoint");

});

app.Run();
```

清单 13-25 在 Platform 文件夹的 Program.cs 文件中使用自定义约束

选项模式应用于 `RouteOptions` 类，该类定义了 `ConstraintMap` 属性。每个约束都注册了一个键，允许其在 URL 模式中应用。在清单 13-25 中，`CountryRouteConstraint` 类的键是 `countryName`，这允许我像这样约束路由：

```csharp
...

endpoints.MapGet("capital/{country:countryName}", Capital.Endpoint);

...
```

仅当 URL 的第一个段是 `capital` 且第二个段是清单 13-24 中定义的国家之一时，请求才会与此路由匹配。

### 避免歧义路由异常

当尝试路由请求时，路由中间件会为每个路由分配一个分数。如本章前面所述，更具体的路由具有更高的优先级，路由选择通常是一个直接且可预测的过程，尽管如果你没有充分考虑和测试应用程序将支持的所有 URL 范围，偶尔也会出现意外。

如果两个路由具有相同的分数，路由系统无法在它们之间做出选择，并会抛出一个异常，指示路由存在歧义。在大多数情况下，最佳方法是修改歧义路由，通过引入文字段或约束来提高其特异性。在某些情况下，这可能无法实现，需要额外的工作才能使路由系统按预期工作。清单 13-26 将前一个示例中的路由替换为两个新的歧义路由，但仅对某些请求存在歧义。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure(opts => {

opts.ConstraintMap.Add("countryName",

typeof(CountryRouteConstraint));

});

var app = builder.Build();

app.Map("{number:int}", async context => {

await context.Response.WriteAsync("Routed to the int endpoint");

});

app.Map("{number:double}", async context => {

await context.Response

.WriteAsync("Routed to the double endpoint");

});

app.MapFallback(async context => {

await context.Response.WriteAsync("Routed to fallback endpoint");

});

app.Run();
```

清单 13-26 在 Platform 文件夹的 Program.cs 文件中定义歧义路由

这些路由仅对某些值存在歧义。只有一个路由匹配 URL，其中第一个路径段可以解析为 `double`，但两个路由都匹配该段可以解析为 `int` 或 `double` 的情况。要查看此问题，请重启 ASP.NET Core 并请求 `http://localhost:5000/23.5`。路径段 `23.5` 可以解析为 `double`，并产生如图 13-20 左侧所示的响应。请求 `http://localhost:5000/23`，您将看到图 13-20 右侧所示的异常。段 `23` 可以同时解析为 `int` 和 `double`，这意味着路由系统无法识别单个路由来处理该请求。

![](img/338050_9_En_13_Fig20_HTML.jpg)

图 13-20 一个偶尔出现歧义的路由配置

对于这些情况，可以通过定义路由相对于其他匹配路由的顺序来给予某个路由优先级，如清单 13-27 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure(opts => {
```

清单 13-27

在 Platform 文件夹的 Program.cs 文件中打破路由歧义

```csharp
opts.ConstraintMap.Add("countryName",
    typeof(CountryRouteConstraint));
});

var app = builder.Build();

app.Map("{number:int}", async context => {
    await context.Response.WriteAsync("Routed to the int endpoint");
}).Add(b => ((RouteEndpointBuilder)b).Order = 1);

app.Map("{number:double}", async context => {
    await context.Response
        .WriteAsync("Routed to the double endpoint");
}).Add(b => ((RouteEndpointBuilder)b).Order = 2);

app.MapFallback(async context => {
    await context.Response.WriteAsync("Routed to fallback endpoint");
});

app.Run();
```

这个过程有些笨拙，需要调用`Add`方法，强制转换为`RouteEndpointBuilder`并设置`Order`属性的值。优先级赋予`Order`值最低的路由，这意味着这些更改告诉路由系统，对于两个路由都能处理的 URL，使用第一个路由。重启 ASP.NET Core 并再次请求`http://localhost:5000/23` URL，您将看到第一个路由处理了该请求，如图 13-21 所示。

![](img/338050_9_En_13_Fig21_HTML.jpg)

图 13-21 避免歧义路由

## 在中间件组件中访问端点

如前面章节所示，并非所有中间件都会生成响应。一些组件提供稍后在请求管道中使用的功能，例如会话中间件，或者以某种方式增强响应，例如状态码中间件。

正常请求管道的一个限制是，管道开头的中间件组件无法判断后面的哪个组件将生成响应。路由中间件则有所不同。

正如我在本章开头所演示的，路由是通过调用`UseRouting`和`UseEndpoints`方法来设置的，无论是显式调用还是依赖 ASP.NET Core 平台在启动期间调用它们。

尽管路由是在`UseEndpoints`方法中注册的，但路由的选择是在`UseRouting`方法中完成的，而端点则在`UseEndpoints`方法中执行以生成响应。任何添加到`UseRouting`方法和`UseEndpoints`方法之间的请求管道中的中间件组件，都可以在生成响应之前看到已选择了哪个端点，并相应地改变其行为。

在清单 13-28 中，我添加了一个中间件组件，该组件根据已选择用于处理请求的路由，向响应添加不同的消息。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure(opts => {
    opts.ConstraintMap.Add("countryName",
        typeof(CountryRouteConstraint));
});

var app = builder.Build();

app.Use(async (context, next) => {
    Endpoint? end = context.GetEndpoint();
    if (end != null) {
        await context.Response
            .WriteAsync($"{end.DisplayName} Selected \n");
    } else {
        await context.Response.WriteAsync("No Endpoint Selected \n");
    }
    await next();
});

app.Map("{number:int}", async context => {
    await context.Response.WriteAsync("Routed to the int endpoint");
}).WithDisplayName("Int Endpoint")
    .Add(b => ((RouteEndpointBuilder)b).Order = 1);

app.Map("{number:double}", async context => {
    await context.Response
        .WriteAsync("Routed to the double endpoint");
}).WithDisplayName("Double Endpoint")
    .Add(b => ((RouteEndpointBuilder)b).Order = 2);

app.MapFallback(async context => {
    await context.Response.WriteAsync("Routed to fallback endpoint");
});

app.Run();
```

清单 13-28 在 `Platform` 文件夹的 `Program.cs` 文件中添加中间件组件

`HttpContext` 类上的 `GetEndpoint` 扩展方法返回已选定用于处理请求的端点，并通过一个 `Endpoint` 对象进行描述。`Endpoint` 类定义了表 13-10 中描述的属性。

**表 13-10** `Endpoint` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `DisplayName` | 此属性返回与端点关联的显示名称，可在创建路由时使用 `WithDisplayName` 方法进行设置。 |
| `Metadata` | 此属性返回与端点关联的元数据集合。 |
| `RequestDelegate` | 此属性返回将用于生成响应的委托。 |

**警告**

还有一个 `SetEndpoint` 方法，允许在生成响应之前更改由路由中间件选择的端点。此方法应谨慎使用，并且仅在确实需要干预正常路由选择过程时才使用。

为了更容易识别路由中间件选择的端点，我在清单 13-28 中使用了 `WithDisplayName` 方法为路由分配名称。新的中间件组件会在响应中添加一条消息，报告已选择的端点。重启 ASP.NET Core 并请求 `http://localhost:5000/23` URL，即可看到中间件的输出，该输出显示端点已在将路由中间件添加到请求管道的两个方法之间被选中，如图 13-22 所示。

![图 13-22](img/338050_9_En_13_Fig22_HTML.jpg)

**图 13-22** 确定端点

## 本章小结

在本章中，我介绍了端点路由系统，并解释了它如何处理常规中间件中出现的一些常见问题。我向你展示了如何定义路由、如何匹配和生成 URL，以及如何使用约束来限制路由的使用。我还介绍了一些路由系统的高级用法，包括自定义约束和避免路由歧义。在下一章中，我将解释 ASP.NET Core 服务是如何工作的。

## 14. 使用依赖注入

服务是在中间件组件和端点之间共享的对象。服务可以提供的功能没有限制，但它们通常用于应用程序多个部分所需的任务，例如日志记录或数据库访问。

ASP.NET Core 的*依赖注入*功能用于创建和使用服务。这是一个容易引起混淆且难以理解的话题。在本章中，我将描述依赖注入解决的问题，并解释 ASP.NET Core 平台如何支持依赖注入。表 14-1 将依赖注入置于上下文中。

**表 14-1** 将依赖注入置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 依赖注入使得创建松散耦合的组件变得容易，这通常意味着组件使用接口定义的功能，而无需直接了解正在使用哪些实现类。 |
| 它为什么有用？ | 依赖注入通过更改实现定义应用程序功能的接口的组件，使得更改应用程序的行为更加容易。它还能产生更易于隔离以进行单元测试的组件。 |
| 如何使用？ | `Program.cs` 文件用于指定哪些实现类用于提供应用程序使用的接口所指定的功能。可以通过 `IServiceProvider` 接口显式请求服务，或通过声明构造函数或方法参数来请求服务。 |
| 是否有任何陷阱或限制？ | 中间件组件和端点的处理方式以及访问具有不同生命周期的服务的方式存在一些差异。 |
| 是否有替代方案？ | 你不必在代码中使用依赖注入，但了解其工作原理很有帮助，因为 ASP.NET Core 平台使用它来向开发人员提供功能。 |

表 14-2 总结了本章内容。

**表 14-2** 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 在 `Program.cs` 文件中定义的处理函数中获取服务 | 向处理函数添加一个参数。 | 13 |
| 在中间件组件中获取服务 | 定义一个构造函数参数。 | 14, 32–34 |
| 在端点中获取服务 | 通过上下文对象获取 `IServiceProvider` 对象。 | 15–18 |
| 实例化具有构造函数依赖项的类 | 使用 `ActivatorUtilities` 类。 | 19–21 |
| 定义为每个依赖项实例化的服务 | 定义瞬态服务。 | 22–26 |
| 定义为每个请求实例化的服务 | 定义作用域服务。 | 27–31 |
| 在 `Program.cs` 文件中调用 `Build` 方法之前访问配置服务 | 使用 `WebApplicationBuilder` 类定义的属性。 | 35 |
| 管理服务实例化 | 使用服务工厂。 | 36, 37 |
| 为服务定义多个实现 | 定义具有相同作用域的多个服务，并通过 `GetServices` 方法使用它们。 | 38–40 |
| 使用支持泛型类型参数的服务 | 使用具有未绑定类型的服务。 | 41 |

### 本章准备工作

在本章中，我继续使用第 13 章中的 `Platform` 项目。需要创建新的类来为本章做准备。首先创建 `Platform/Services` 文件夹，并向其中添加一个名为 `IResponseFormatter.cs` 的类文件，代码如清单 14-1 所示。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```csharp
namespace Platform.Services {
    public interface IResponseFormatter {
        Task Format(HttpContext context, string content);
    }
}
```

清单 14-1 `Services` 文件夹中 `IResponseFormatter.cs` 文件的内容

`IResponseFormatter` 接口定义了一个接收 `HttpContext` 对象和一个 `string` 的单一方法。为了创建该接口的实现，向 `Platform/Services` 文件夹添加一个名为 `TextResponseFormatter.cs` 的类，代码如清单 14-2 所示。

```csharp
namespace Platform.Services {
    public class TextResponseFormatter : IResponseFormatter {
        private int responseCounter = 0;
        public async Task Format(HttpContext context, string content) {
            await context.Response.
                WriteAsync($"Response {++responseCounter}:\n{content}");
        }
    }
}
```

清单 14-2：`Services` 文件夹中 `TextResponseFormatter.cs` 文件的内容

`TextResponseFormatter` 类实现了该接口，并将内容以简单字符串形式写入响应，并附带一个前缀，以便在使用该类时能够清晰识别。

### 创建中间件组件和端点

本章中的一些示例展示了在使用中间件和端点时，功能如何以不同方式应用。在 `Platform` 文件夹中添加一个名为 `WeatherMiddleware.cs` 的文件，其代码如列表 14-3 所示。

```csharp
namespace Platform {
    public class WeatherMiddleware {
        private RequestDelegate next;
        public WeatherMiddleware(RequestDelegate nextDelegate) {
            next = nextDelegate;
        }
        public async Task Invoke(HttpContext context) {
            if (context.Request.Path == "/middleware/class") {
                await context.Response
                    .WriteAsync("Middleware Class: It is raining in London");
            } else {
                await next(context);
            }
        }
    }
}
```

列表 14-3：`Platform` 文件夹中 `WeatherMiddleware.cs` 文件的内容

为了创建一个与中间件组件产生类似结果的端点，在 `Platform` 文件夹中添加一个名为 `WeatherEndpoint.cs` 的文件，其代码如列表 14-4 所示。

```csharp
namespace Platform {
    public class WeatherEndpoint {
        public static async Task Endpoint(HttpContext context) {
```

## 配置请求管道

将 `Program.cs` 文件的内容替换为列表 14-5 所示的内容。上一节中定义的类与产生类似结果的 lambda 函数一起应用。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseMiddleware();

IResponseFormatter formatter = new TextResponseFormatter();

app.MapGet("middleware/function", async (context) => {
    await formatter.Format(context, "Middleware Function: It is snowing in Chicago");
});

app.MapGet("endpoint/class", WeatherEndpoint.Endpoint);

app.MapGet("endpoint/function", async context => {
    await context.Response.WriteAsync("Endpoint Function: It is sunny in LA");
});

app.Run();
```

*列表 14-5：替换 `Platform` 文件夹中 `Program.cs` 文件的内容*

通过打开一个新的 PowerShell 命令提示符，导航到 `Platform` 项目文件夹，并运行列表 14-6 所示的命令来启动应用程序。

```
dotnet run
```

*列表 14-6：启动 ASP.NET Core 运行时*

使用浏览器请求 `http://localhost:5000/middleware/function`，您将看到如图 14-1 所示的响应。每次重新加载浏览器时，响应中显示的计数器都会递增。

![图 14-1](img/338050_9_En_14_Fig1_HTML.jpg)
*图 14-1：运行示例应用程序*

## 理解服务定位与紧耦合

要理解依赖注入，首先需要了解它所解决的两个问题。在接下来的章节中，我将描述依赖注入所解决的这两个问题。

### 关于依赖注入的观点

依赖注入是读者最常联系我讨论的话题之一。大约一半的邮件抱怨我“强迫”他们使用 DI。奇怪的是，另一半邮件则抱怨我没有足够强调 DI 的好处，其他读者可能没有意识到它有多么有用。

依赖注入可能是一个难以理解的话题，其价值也存在争议。DI 可以是一个有用的工具，但并非每个人都喜欢它——或需要它。如果你不进行单元测试，或者你正在处理一个小型、独立且稳定的项目，DI 带来的好处有限。理解 DI 的工作原理仍然很有帮助，因为 DI 用于访问前面章节中描述的一些重要的 ASP.NET Core 功能，但你并不总是需要在自定义类中采用 DI。还有其他创建共享功能的方法——我在接下来的章节中描述了其中两种——如果你不喜欢 DI，使用这些方法也是完全可以接受的。

我在我的应用程序中依赖 DI，因为我发现项目往往会朝着意想不到的方向发展，能够轻松地用新的实现替换组件可以为我节省大量繁琐且容易出错的更改。我宁愿在项目开始时付出一些努力，也不愿之后进行复杂的编辑。但我对依赖注入并不教条，你也不应该如此。依赖注入解决的问题并非在每个项目中都会出现，只有你自己才能确定你的项目是否需要 DI。

### 理解服务定位问题

大多数项目都有需要在应用程序不同部分使用的功能，这些功能被称为*服务*。常见的例子包括日志工具和配置设置，但也可以扩展到任何共享功能，包括列表 14-2 中定义并由其中一个中间件组件使用的 `TextResponseFormatter` 类。

每个 `TextResponseFormatter` 对象维护一个计数器，该计数器包含在发送给浏览器的响应中，如果我想将相同的计数器合并到其他端点生成的响应中，我需要有一种方法，使得单个 `TextResponseFormatter` 对象能够以易于查找和消费的方式，在生成响应的每个位置都可用。

有很多方法可以使服务可定位，但除了本章的主要主题之外，还有两种主要方法。第一种方法是创建一个对象，并将其作为构造函数或方法参数传递给需要它的应用程序部分。另一种方法是向服务类添加一个 `static` 属性，该属性提供对共享实例的直接访问，如列表 14-7 所示。这被称为*单例模式*，在依赖注入广泛使用之前，这是一种常见的方法。

```csharp
namespace Platform.Services {
    public class TextResponseFormatter : IResponseFormatter {
        private int responseCounter = 0;
        private static TextResponseFormatter? shared;

        public async Task Format(HttpContext context, string content) {
            await context.Response.
                WriteAsync($"Response {++responseCounter}:\n{content}");
        }

        public static TextResponseFormatter Singleton {
            get {
                if (shared == null) {
                    shared = new TextResponseFormatter();
                }
                return shared;
            }
        }
    }
}
```

*列表 14-7：在 `Services` 文件夹的 `TextResponseFormatter.cs` 文件中创建单例*

这是单例模式的基本实现，还有许多变体更关注诸如安全并发访问等问题。对于本章而言，重要的是列表 14-7 中的更改依赖于 `TextResponseFormatter` 服务的消费者通过静态 `Singleton` 属性获取共享对象，如列表 14-8 所示。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseMiddleware();

//IResponseFormatter formatter = new TextResponseFormatter();

app.MapGet("middleware/function", async (context) => {
    await TextResponseFormatter.Singleton.Format(context,
        "中间件函数：芝加哥正在下雪");
});

app.MapGet("endpoint/class", WeatherEndpoint.Endpoint);

app.MapGet("endpoint/function", async context => {
    await TextResponseFormatter.Singleton.Format(context,
        "端点函数：洛杉矶天气晴朗");
});

app.Run();
```

单例模式允许我共享一个单一的 `TextResponseFormatter`，使其被中间件组件和端点使用，效果是单个计数器会因两个不同 URL 的请求而递增。要观察单例模式的效果，请重启 ASP.NET Core 并请求 `http://localhost:5000/middleware/function` 和 `http://localhost:5000/endpoint/function` 这两个 URL。两个 URL 会更新同一个计数器，如图 14-2 所示。

![图 14-2](img/338050_9_En_14_Fig2_HTML.jpg)

**图 14-2** 实现单例模式以创建共享服务

单例模式易于理解和使用，但服务定位的知识分散在整个应用程序中，所有服务类和服务消费者都需要了解如何访问共享对象。这可能导致在创建新服务时出现单例模式的变体，并在代码中产生许多点，当发生变化时必须更新这些点。这种模式也可能很僵化，在服务管理方式上缺乏灵活性，因为每个消费者总是共享一个单一的服务对象。

## 理解紧耦合组件问题

尽管我在清单 14-1 中定义了一个接口，但我使用单例模式的方式意味着消费者始终知道他们正在使用的实现类，因为正是该类的静态属性用于获取共享对象。如果我想切换到 `IResponseFormatter` 接口的不同实现，我必须找到服务的每个使用点，并将现有的实现类替换为新的实现类。也有解决这个问题的模式，例如*类型代理*模式，其中类通过其接口提供对单例对象的访问。将名为 `TypeBroker.cs` 的类文件添加到 `Platform/Services` 文件夹，并使用它来定义清单 14-9 中所示的代码。

```csharp
namespace Platform.Services {

public static class TypeBroker {

private static IResponseFormatter formatter = new TextResponseFormatter();

public static IResponseFormatter Formatter => formatter;

}

}
```

`Formatter` 属性提供了对实现 `IResponseFormatter` 接口的共享服务对象的访问。服务的消费者需要知道 `TypeBroker` 类负责选择将要使用的实现，但这种模式意味着服务消费者可以通过接口而不是具体类来工作，如清单 14-10 所示。

```csharp
using Platform;

using Platform.Services;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.UseMiddleware();

app.MapGet("middleware/function", async (context) => {

await TypeBroker.Formatter.Format(context,

"中间件函数：芝加哥正在下雪");

});

app.MapGet("endpoint/class", WeatherEndpoint.Endpoint);

app.MapGet("endpoint/function", async context => {

await TypeBroker.Formatter.Format(context,

"端点函数：洛杉矶天气晴朗");

});

app.Run();
```

这种方法使得只需更改 `TypeBroker` 类即可轻松切换到不同的实现类，并防止服务消费者对特定实现产生依赖。这也意味着服务类可以专注于它们提供的功能，而无需处理这些功能将如何被定位。为了演示，将名为 `HtmlResponseFormatter.cs` 的类文件添加到 `Platform/Services` 文件夹，其中包含清单 14-11 中所示的代码。

```csharp
namespace Platform.Services {

public class HtmlResponseFormatter : IResponseFormatter {

public async Task Format(HttpContext context, string content) {

context.Response.ContentType = "text/html";

await context.Response.WriteAsync($@"

<html><body><h2>响应</h2><p>格式化响应：{content}</p></body></html>

");

}

}

}
```

这个 `IResponseFormatter` 的实现设置了 `HttpResponse` 对象的 `ContentType` 属性，并将内容插入到 HTML 模板字符串中。要使用新的格式化类，我只需要更改 `TypeBroker`，如清单 14-12 所示。

```csharp
namespace Platform.Services {

public static class TypeBroker {

private static IResponseFormatter formatter = new HtmlResponseFormatter();

public static IResponseFormatter Formatter => formatter;

}

}
```

要确认新的格式化程序是否工作，请重启 ASP.NET Core 并请求 `http://localhost:5000/endpoint/function`，这将产生如图 14-3 所示的结果。

![图 14-3](img/338050_9_En_14_Fig3_HTML.jpg)

**图 14-3** 使用不同的服务实现类

## 使用依赖注入

依赖注入提供了一种替代方法来提供服务，它清理了单例模式和类型代理模式中出现的粗糙边缘，并与 ASP.NET Core 的其他功能集成。清单 14-13 展示了使用 ASP.NET Core 依赖注入来替换上一节中的类型代理。

```csharp
using Platform;

using Platform.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton<IResponseFormatter, TextResponseFormatter>();

var app = builder.Build();

app.UseMiddleware();

app.MapGet("middleware/function", async (HttpContext context,

IResponseFormatter formatter) => {

await formatter.Format(context,"中间件函数：芝加哥正在下雪");

});

app.MapGet("endpoint/class", WeatherEndpoint.Endpoint);

app.MapGet("endpoint/function", async (HttpContext context,

IResponseFormatter formatter) => {

await formatter.Format(context, "端点函数：洛杉矶天气晴朗");

});

app.Run();
```

服务通过 `IServiceCollection` 接口定义的扩展方法进行注册，该接口的实现通过 `WebApplicationBuilder.Services` 属性获得。在清单中，我使用了一个扩展方法来为 `IResponseFormatter` 接口创建服务：

```csharp
...

builder.Services.AddSingleton<IResponseFormatter, TextResponseFormatter>();

...
```

# `AddSingleton` 方法

`AddSingleton` 方法是可用于服务的扩展方法之一，它告诉 ASP.NET Core 应使用单个对象来满足对该服务的所有需求（其他扩展方法在“使用服务生命周期”一节中描述）。接口和实现类被指定为泛型类型参数。为了使用该服务，我向处理请求的函数添加了参数，如下所示：

```
...

async (HttpContext context, IResponseFormatter formatter) => {

...
```

许多用于注册中间件或创建端点的方法可以接受任何函数，这允许为生成响应所需的服务定义参数。此功能的一个后果是 C# 编译器无法确定参数类型，这就是为什么我必须在代码清单中指定它们的原因。新参数声明了对 `IResponseFormatter` 接口的依赖，并且该函数被称为依赖于该接口。在调用函数处理请求之前，会检查其参数，检测到依赖关系，并检查应用程序的服务以确定是否能够解析该依赖关系。

调用 `AddSingleton` 方法告诉依赖注入系统，对 `IResponseFormatter` 接口的依赖可以通过 `HtmlResponseFormatter` 对象来解析。该对象被创建并用作调用处理函数时的参数。由于解析依赖关系的对象是从使用它的函数外部提供的，因此它被称为被注入，这就是该过程被称为依赖注入的原因。

## 在中间件类中使用服务

在同一代码文件中定义服务并使用它可能看起来并不令人印象深刻，但一旦定义了服务，它几乎可以在 ASP.NET Core 应用程序的任何地方使用。清单 14-14 在章节开头定义的中间件类中声明了对 `IResponseFormatter` 接口的依赖。

```csharp
using Platform.Services;

namespace Platform {

public class WeatherMiddleware {

private RequestDelegate next;

private IResponseFormatter formatter;

public WeatherMiddleware(RequestDelegate nextDelegate,

IResponseFormatter respFormatter) {

next = nextDelegate;

formatter = respFormatter;

}

public async Task Invoke(HttpContext context) {

if (context.Request.Path == "/middleware/class") {

await formatter.Format(context,

"Middleware Class: It is raining in London");

} else {

await next(context);

}

}

}

}
```

**清单 14-14** 在 Services 文件夹的 `WeatherMiddleware.cs` 文件中声明依赖关系

为了声明依赖关系，我添加了一个构造函数参数。要查看结果，请重启 ASP.NET Core 并请求 `http://localhost:5000/middleware/class` URL，这将产生如图 14-4 所示的响应。

![图 14-4](img/338050_9_En_14_Fig4_HTML.jpg)

**图 14-4** 在中间件类中声明依赖关系

当设置请求管道时，ASP.NET Core 平台会执行 `Program.cs` 文件中添加 `WeatherMiddleware` 类作为组件的语句。

```csharp
...

app.UseMiddleware<WeatherMiddleware>();

...
```

平台理解它需要创建 `WeatherMiddleware` 类的实例，并检查其构造函数。检测到对 `IResponseFormatter` 接口的依赖，检查服务以查看是否可以解析该依赖，并在调用构造函数时使用共享的服务对象。

关于这个例子，有两个重要的点需要理解。首先，`WeatherMiddleware` 不知道将使用哪个实现类来解析其对 `IResponseFormatter` 接口的依赖——它只知道将通过其构造函数参数接收一个符合该接口的对象。其次，`WeatherMiddleware` 类不知道依赖关系是如何解析的——它只是声明了一个构造函数参数，并依赖 ASP.NET Core 来弄清楚细节。这比我本章前面实现的单例和类型代理模式更优雅，我可以通过更改 `Program.cs` 文件中使用的泛型类型参数来更改用于解析服务的实现类。

## 在端点中使用服务

在 `WeatherEndpoint` 类中情况更复杂，它是静态的，没有构造函数来声明依赖关系。有几种方法可用于解析端点类的依赖关系，这些方法将在以下各节中描述。

### 从 `HttpContext` 对象获取服务

可以通过 `HttpContext` 对象访问服务，该对象在请求被路由到端点时接收，如清单 14-15 所示。

```csharp
using Platform.Services;

namespace Platform {

public class WeatherEndpoint {

public static async Task Endpoint(HttpContext context) {

IResponseFormatter formatter =

context.RequestServices.GetRequiredService<IResponseFormatter>();

await formatter.Format(context,

"Endpoint Class: It is cloudy in Milan");

}

}

}
```

**清单 14-15** 在 Platform 文件夹的 `WeatherEndpoint.cs` 文件中使用服务

`HttpContext.RequestServices` 属性返回一个实现 `IServiceProvider` 接口的对象，该接口提供对已在 `Program.cs` 文件中配置的服务的访问。`Microsoft.Extensions.DependencyInjection` 命名空间包含 `IServiceProvider` 接口的扩展方法，允许获取单个服务，如表 14-3 所述。

**表 14-3** 用于获取服务的 `IServiceProvider` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `GetService<T>()` | 此方法返回由泛型类型参数指定的类型的服务，如果未定义此类服务，则返回 `null`。 |
| `GetService(type)` | 此方法返回指定类型的服务，如果未定义此类服务，则返回 `null`。 |
| `GetRequiredService<T>()` | 此方法返回由泛型类型参数指定的服务，如果服务不可用，则抛出异常。 |
| `GetRequiredService(type)` | 此方法返回指定类型的服务，如果服务不可用，则抛出异常。 |

当调用 `Endpoint` 方法时，使用 `GetRequiredService<T>` 方法获取 `IResponseFormatter` 对象，该对象用于格式化响应。要查看效果，请重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/endpoint/class`，这将产生如图 14-5 所示的格式化响应。

![图 14-5](img/338050_9_En_14_Fig5_HTML.jpg)

**图 14-5** 在端点类中使用服务

## 使用适配器函数

使用 `HttpContext.RequestServices` 方法的缺点在于，每次请求路由到端点时都必须解析服务。正如你将在本章后面学到的，某些服务确实需要这样做，因为它们提供了特定于单个请求或响应的功能。但对于 `IResponseFormatter` 服务而言则并非如此，单个对象即可用于格式化多个响应。

一种更优雅的方式是在创建端点路由时获取服务，而不是为每个请求都获取。清单 14-16 修改了静态的 `Endpoint` 方法，使其声明对 `IResponseFormatter` 接口的依赖。

```csharp
using Platform.Services;

namespace Platform {

public class WeatherEndpoint {

public static async Task Endpoint(HttpContext context,

IResponseFormatter formatter) {

await formatter.Format(context, "Endpoint Class: It is cloudy in Milan");

}

}

}
```

**清单 14-16** 在 Platform 文件夹的 `WeatherEndpoint.cs` 文件中定义适配器函数

在 `Platform/Services` 文件夹中添加一个名为 `EndPointExtensions.cs` 的文件，并添加清单 14-17 所示的代码。

```csharp
using Platform.Services;

namespace Microsoft.AspNetCore.Builder {

public static class EndpointExtensions {
```

# 使用激活工具类

我在第 13 章中为端点类定义了静态方法，因为这样在创建路由时更容易使用它们。但对于需要服务的端点，使用可实例化的类通常更简单，因为它允许采用更通用的方法来处理服务。清单 14-19 使用构造函数修改了端点，并从 `Endpoint` 方法中移除了 `static` 关键字。

```csharp
using Platform.Services;

namespace Platform {
    public class WeatherEndpoint {
        private IResponseFormatter formatter;

        public WeatherEndpoint(IResponseFormatter responseFormatter) {
            formatter = responseFormatter;
        }

        public async Task Endpoint(HttpContext context) {
            await formatter.Format(context, "Endpoint Class: It is cloudy in Milan");
        }
    }
}
```

**清单 14-19** 在 `Platform` 文件夹的 `WeatherEndpoint.cs` 文件中修改端点

在 ASP.NET Core 应用程序中，依赖注入最常见的用途是在类构造函数中。通过方法进行注入（例如为中间件类所做的那样）是一个复杂的重建过程，但有一些有用的内置工具可以负责检查构造函数并使用服务解析依赖关系，如清单 14-20 所示。

```csharp
//using Platform.Services;
using System.Reflection;

namespace Microsoft.AspNetCore.Builder {
    public static class EndpointExtensions {
        public static void MapEndpoint<T>(this IEndpointRouteBuilder app,
            string path, string methodName = "Endpoint") {

            MethodInfo? methodInfo = typeof(T).GetMethod(methodName);
            if (methodInfo == null || methodInfo.ReturnType != typeof(Task)) {
                throw new System.Exception("Method cannot be used");
            }

            T endpointInstance =
                ActivatorUtilities.CreateInstance<T>(app.ServiceProvider);

            app.MapGet(path, (RequestDelegate)methodInfo
                .CreateDelegate(typeof(RequestDelegate), endpointInstance));
        }
    }
}
```

**清单 14-20** 在 `Services` 文件夹的 `EndpointExtensions.cs` 文件中解析依赖关系

这个扩展方法接受一个泛型类型参数，用于指定将要使用的端点类。其他参数是用于创建路由的路径以及处理请求的端点类方法的名称。

会创建端点类的一个新实例，并使用指向指定方法的委托来创建路由。与任何使用 .NET 反射的代码一样，清单 14-20 中的扩展方法可能难以阅读，但以下是本章的关键语句：

```csharp
...
T endpointInstance = ActivatorUtilities.CreateInstance<T>(app.ServiceProvider);
...
```

`ActivatorUtilities` 类定义在 `Microsoft.Extensions.DependencyInjection` 命名空间中，它提供了实例化那些通过构造函数声明依赖关系的类的方法。表 14-4 展示了最有用的 `ActivatorUtilities` 方法。

**表 14-4** `ActivatorUtilities` 方法

| 名称 | 描述 |
| --- | --- |
| `CreateInstance<T>(services, args)` | 此方法创建由类型参数指定的类的新实例，使用服务和其他（可选）参数解析依赖关系。 |
| `CreateInstance(services, type, args)` | 此方法创建由参数指定的类的新实例，使用服务和其他（可选）参数解析依赖关系。 |
| `GetServiceOrCreateInstance<T>(services, args)` | 如果存在指定类型的服务，此方法返回该服务；如果没有服务，则创建一个新实例。 |
| `GetServiceOrCreateInstance(services, type, args)` | 如果存在指定类型的服务，此方法返回该服务；如果没有服务，则创建一个新实例。 |

这两种方法都通过 `IServiceProvider` 对象使用服务来解析构造函数依赖关系，并接受一个可选的参数数组，用于处理那些不是服务的依赖关系。这些方法使得将依赖注入应用于自定义类变得容易，而使用 `CreateInstance` 方法则产生了一个扩展方法，该扩展方法可以使用消费服务的端点类来创建路由。清单 14-21 使用这个新的扩展方法来创建路由。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<IResponseFormatter, WeatherFormatter>();
var app = builder.Build();
```

清单 14-17 `Services` 文件夹中 `EndpointExtensions.cs` 文件的内容

这个新文件为 `IEndpointRouteBuilder` 接口创建了一个扩展方法，该接口用于在 `Program.cs` 文件中创建路由。该接口定义了一个 `ServiceProvider` 属性，该属性返回一个 `IServiceProvider` 对象，通过它可以获取服务。扩展方法获取服务，并使用 `MapGet` 方法注册一个 `RequestDelegate`，该委托将 `HttpContext` 对象和 `IResponseFormatter` 对象传递给 `WeatherEndpoint.Endpoint` 方法。在清单 14-18 中，我使用这个扩展方法为端点创建了路由。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<IResponseFormatter, WeatherFormatter>();

var app = builder.Build();

app.UseMiddleware<WeatherMiddleware>();

app.MapGet("middleware/function", async (HttpContext context,
    IResponseFormatter formatter) => {
        await formatter.Format(context, "Middleware Function: It is snowing in Chicago");
    });

//app.MapGet("endpoint/class", WeatherEndpoint.Endpoint);
app.MapWeather("endpoint/class");

app.MapGet("endpoint/function", async (HttpContext context,
    IResponseFormatter formatter) => {
        await formatter.Format(context, "Endpoint Function: It is sunny in LA");
    });

app.Run();
```

**清单 14-18** 在 `Platform` 文件夹的 `Program.cs` 文件中创建路由

`MapWeather` 扩展方法设置了路由，并围绕端点类创建了适配器。要查看结果，请重启 ASP.NET Core 并请求 `http://localhost:5000/endpoint/class` URL，这将产生与上一个示例相同的结果，如图 14-5 所示。

app.UseMiddleware();

app.MapGet("middleware/function", async (HttpContext context,

IResponseFormatter formatter) => {

await formatter.Format(context, "Middleware Function: It is snowing in Chicago");

});

//app.MapWeather("endpoint/class");

app.MapEndpoint("endpoint/class");

app.MapGet("endpoint/function", async (HttpContext context,

IResponseFormatter formatter) => {

await formatter.Format(context, "Endpoint Function: It is sunny in LA");

});

app.Run();

```

`清单 14-21` 在 `Platform` 文件夹的 `Program.cs` 文件中使用扩展方法创建路由

这种扩展方法简化了端点类的使用，并提供了与第 12 章中描述的 `UseMiddleware` 方法类似的体验。要确认请求是否被路由到端点，请重启 ASP.NET Core 并请求 `http://localhost:5000/endpoint/class` URL，应得到与图 14-5 相同的响应。

## 使用服务生命周期

在上一节创建服务时，我使用了 `AddSingleton` 扩展方法，如下所示：

```csharp
...
builder.Services.AddSingleton();
...
```

`AddSingleton` 方法创建的服务在首次用于解析依赖项时实例化，之后每次依赖项解析都会复用该实例。这意味着对 `IResponseFormatter` 对象的任何依赖都将使用同一个 `HtmlResponseFormatter` 对象来解析。

单例服务是入门的好选择，但有些问题并不适合用单例解决，因此 ASP.NET Core 支持*作用域*和*瞬态*服务，它们为创建用于解析依赖项的对象提供了不同的生命周期。表 14-5 描述了用于创建服务的方法集。这些方法还有接受类型作为常规参数的版本，如本章后面的“在服务中使用未绑定类型”一节所示。

`表 14-5` 用于创建服务的扩展方法

| 名称 | 描述 |
| --- | --- |
| `AddSingleton<T, U>()` | 此方法创建一个类型为 `U` 的单一对象，用于解析所有对类型 `T` 的依赖。 |
| `AddTransient<T, U>()` | 此方法创建一个新的类型为 `U` 的对象，用于解析每个对类型 `T` 的依赖。 |
| `AddScoped<T, U>()` | 此方法创建一个新的类型为 `U` 的对象，用于在单个作用域（如请求）内解析对 `T` 的依赖。 |

表 14-5 中的方法还有仅包含一个类型参数的版本，这允许创建一种服务，该服务能解决服务定位问题，但无法解决紧耦合问题。你可以在第 24 章中看到此类服务的示例，其中我分享了一个不通过接口访问的简单数据源。

### 创建瞬态服务

`AddTransient` 方法与 `AddSingleton` 方法相反，它为每个被解析的依赖项创建一个新的实现类实例。为了创建一个能演示服务生命周期的服务，请在 `Platform/Services` 文件夹中添加一个名为 `GuidService.cs` 的文件，其代码如清单 14-22 所示。

```csharp
namespace Platform.Services {
    public class GuidService : IResponseFormatter {
        private Guid guid = Guid.NewGuid();
        public async Task Format(HttpContext context, string content) {
            await context.Response.WriteAsync($"Guid: {guid}\n{content}");
        }
    }
}
```

`清单 14-22` `Services` 文件夹中 `GuidService.cs` 文件的内容

`Guid` 结构体生成一个唯一标识符，当使用不同实例解析对 `IResponseFormatter` 接口的依赖时，这一点会非常明显。在清单 14-23 中，我修改了创建 `IResponseFormatter` 服务的语句，改用 `AddTransient` 方法和 `GuidService` 实现类。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddTransient();

var app = builder.Build();

app.UseMiddleware();
app.MapGet("middleware/function", async (HttpContext context,
    IResponseFormatter formatter) => {
    await formatter.Format(context, "Middleware Function: It is snowing in Chicago");
});

//app.MapWeather("endpoint/class");
app.MapEndpoint("endpoint/class");
app.MapGet("endpoint/function", async (HttpContext context,
    IResponseFormatter formatter) => {
    await formatter.Format(context, "Endpoint Function: It is sunny in LA");
});

app.Run();
```

`清单 14-23` 在 `Platform` 文件夹的 `Program.cs` 文件中创建瞬态服务

如果你重启 ASP.NET Core 并请求 `http://localhost:5000/endpoint/class` 和 `http://localhost:5000/middleware/class` URL，你将收到如图 14-6 所示的响应。每个响应都会显示不同的 GUID 值，这证实了端点组件和中间件组件对 `IResponseFormatter` 服务的依赖是通过瞬态服务对象解析的。（GUID 的特性意味着你会在响应中看到不同的值。重要的是，你不会看到两个响应使用相同的值。）

![](img/338050_9_En_14_Fig6_HTML.jpg)

`图 14-6` 使用瞬态服务

### 避免瞬态服务复用陷阱

前面的示例表明，当创建不同的服务对象时，效果可能并不完全如你所预期，你可以通过点击刷新按钮来观察。响应中不会出现新的 GUID 值，而是包含相同的值，如图 14-7 所示。

![](img/338050_9_En_14_Fig7_HTML.jpg)

`图 14-7` 响应中出现相同的 GUID 值

新的服务对象仅在依赖项被解析时创建，而非在服务被使用时创建。示例应用程序中的组件和端点仅在应用程序启动且 `Program.cs` 文件中的顶级语句执行时解析其依赖项。每个组件和端点都会获得一个单独的服务对象，该对象随后会在每个处理的请求中被复用。

为了解决中间件组件的这个问题，可以将服务的依赖项移至 `Invoke` 方法中，如清单 14-24 所示。

```csharp
using Platform.Services;

namespace Platform {
    public class WeatherMiddleware {
        private RequestDelegate next;
        //private IResponseFormatter formatter;
        public WeatherMiddleware(RequestDelegate nextDelegate,
            IResponseFormatter respFormatter) {
            next = nextDelegate;
            //formatter = respFormatter;
        }
        public async Task Invoke(HttpContext context, IResponseFormatter formatter) {
            if (context.Request.Path == "/middleware/class") {
                await formatter.Format(context,
                    "Middleware Class: It is raining in London");
            } else {
```

await next(context);

}

}

}

}

```

**清单 14-24** 在 `Platform` 文件夹的 `WeatherMiddleware.cs` 文件中移动依赖项

ASP.NET Core 平台会在每次处理请求时解析 `Invoke` 方法声明的依赖项，这确保了每次都会创建一个新的瞬态服务对象。

`ActivatorUtilities`类不处理方法的依赖项解析，ASP.NET Core 仅对中间件组件包含此功能。解决端点此问题的最简单方法是在处理每个请求时显式请求服务，这也是我之前在展示服务使用方式时所采用的方法。还可以增强扩展方法，使其代表端点请求服务，如清单 14-25 所示。

```csharp
using System.Reflection;

namespace Microsoft.AspNetCore.Builder {

public static class EndpointExtensions {

public static void MapEndpoint<T>(this IEndpointRouteBuilder app,

string path, string methodName = "Endpoint") {

MethodInfo? methodInfo = typeof(T).GetMethod(methodName);

if (methodInfo == null || methodInfo.ReturnType != typeof(Task)) {

throw new System.Exception("Method cannot be used");

}

T endpointInstance =

ActivatorUtilities.CreateInstance<T>(app.ServiceProvider);

ParameterInfo[] methodParams = methodInfo!.GetParameters();

app.MapGet(path, context => (Task)(methodInfo.Invoke(endpointInstance,

methodParams.Select(p => p.ParameterType == typeof(HttpContext)

? context

: app.ServiceProvider.GetService(p.ParameterType)).ToArray()))!);

}

}

}
```

清单 14-25 在 Services 文件夹的 EndpointExtensions.cs 文件中请求服务

清单 14-25 中的代码不如 ASP.NET Core 平台为中间件组件所采用的方法高效。处理请求的方法定义的所有参数（`HttpContext`参数除外）都被视为待解析的服务。系统会创建一个带有委托的路由，该委托为每个请求解析服务并调用处理请求的方法。清单 14-26 修改了`WeatherEndpoint`类，将对`IResponseFormatter`的依赖移至`Endpoint`方法，以便每个请求都能收到一个新的服务对象。

```csharp
using Platform.Services;

namespace Platform {

public class WeatherEndpoint {

//private IResponseFormatter formatter;

//public WeatherEndpoint(IResponseFormatter responseFormatter) {

//    formatter = responseFormatter;

//}

public async Task Endpoint(HttpContext context,

IResponseFormatter formatter) {

await formatter.Format(context, "Endpoint Class: It is cloudy in Milan");

}

}

}
```

清单 14-26 在 Platform 文件夹的 WeatherEndpoint.cs 文件中移动依赖项

清单 14-24 到清单 14-26 中的更改确保每个请求都会解析瞬态服务，这意味着会创建一个新的`GuidService`对象，并且每个响应都包含一个唯一的 ID。

重启 ASP.NET Core，导航至`http://localhost:5000/middleware/class`，然后点击浏览器的重新加载按钮。每次重新加载时，都会向 ASP.NET Core 发送一个新请求，处理该请求的组件或端点会收到一个新的服务对象，因此每个响应中会显示不同的 GUID，如图 14-8 所示。

![图 14-8](img/338050_9_En_14_Fig8_HTML.jpg)

图 14-8 使用瞬态服务

## 使用作用域服务

作用域服务在单一实例服务和瞬态服务之间取得了平衡。在一个作用域内，依赖项使用同一个对象进行解析。每个 HTTP 请求都会启动一个新的作用域，这意味着处理该请求的所有组件将共享一个服务对象。为了准备作用域服务，清单 14-27 修改了`WeatherMiddleware`类，声明了对同一服务的三个依赖项。

```csharp
using Platform.Services;

namespace Platform {

public class WeatherMiddleware {

private RequestDelegate next;

public WeatherMiddleware(RequestDelegate nextDelegate) {

next = nextDelegate;

}

public async Task Invoke(HttpContext context, IResponseFormatter formatter1,

IResponseFormatter formatter2, IResponseFormatter formatter3) {

if (context.Request.Path == "/middleware/class") {

await formatter1.Format(context, string.Empty);

await formatter2.Format(context, string.Empty);

await formatter3.Format(context, string.Empty);

} else {

await next(context);

}

}

}

}
```

清单 14-27 在 Platform 文件夹的 WeatherMiddleware.cs 文件中添加依赖项

在实际项目中，对同一服务声明多个依赖项并非必需，但在此示例中很有用，因为每个依赖项都是独立解析的。由于`IResponseFormatter`服务是使用`AddTransient`方法创建的，因此每个依赖项都会使用不同的对象进行解析。重启 ASP.NET Core 并请求`http://localhost:5000/middleware/class`，您将看到写入响应的三条消息各自使用了不同的 GUID，如图 14-9 所示。当您重新加载浏览器时，会显示一组新的三个 GUID。

![图 14-9](img/338050_9_En_14_Fig9_HTML.jpg)

图 14-9 解析瞬态服务的依赖项

清单 14-28 将`IResponseFormatter`服务更改为使用`AddScoped`方法的作用域生命周期。

> **提示**
> 您可以通过`IServiceProvider`接口的`CreateScope`扩展方法创建作用域。结果是一个与新的作用域关联的`IServiceProvider`，它将拥有自己的作用域服务实现对象。

```csharp
using Platform;

using Platform.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IResponseFormatter, GuidService>();

var app = builder.Build();

app.UseMiddleware<WeatherMiddleware>();

app.MapGet("middleware/function", async (HttpContext context,

IResponseFormatter formatter) => {

await formatter.Format(context, "Middleware Function: It is snowing in Chicago");

});

//app.MapWeather("endpoint/class");

app.MapEndpoint<WeatherEndpoint>("endpoint/class");
```

app.MapGet("endpoint/function", async (HttpContext context,
    IResponseFormatter formatter) => {
    await formatter.Format(context, "Endpoint Function: It is sunny in LA");
});
app.Run();
```

清单 14-28 在 Platform 文件夹的 `Program.cs` 文件中使用作用域服务

重启 ASP.NET Core 并再次请求`http://localhost:5000/middleware/class`，您将看到中间件组件声明的所有三个依赖项都使用相同的 GUID 进行解析，如图 14-10 所示。当浏览器重新加载时，发送到 ASP.NET Core 的 HTTP 请求会创建一个新的作用域和一个新的服务对象。

![图 14-10](img/338050_9_En_14_Fig10_HTML.jpg)
图 14-10 使用作用域服务

## 避免作用域服务验证陷阱

服务消费者不知道为单一实例服务和瞬态服务选择了哪种生命周期：它们声明依赖项或请求服务，然后获得所需的对象。

作用域服务只能在作用域内使用。每个接收到的请求都会自动创建一个新的作用域。在作用域外请求作用域服务会导致异常。要查看此问题，请请求`http://localhost:5000/endpoint/class`，这将生成如图 14-11 所示的异常响应。

![图 14-11](img/338050_9_En_14_Fig11_HTML.jpg)
图 14-11 请求作用域服务

配置端点的扩展方法通过从路由中间件获取的`IServiceProvider`对象来解析服务，如下所示：

```csharp
...
app.MapGet(path, context => (Task)(methodInfo.Invoke(endpointInstance,
    methodParams.Select(p => p.ParameterType == typeof(HttpContext)
        ? context : app.ServiceProvider.GetService(p.ParameterType)).ToArray()))!);
app.MapGet(path, context => (Task)methodInfo.Invoke(endpointInstance,
    methodParams.Select(p => p.ParameterType == typeof(HttpContext)
        ? context : app.ServiceProvider.GetService(p.ParameterType)).ToArray()));
...
```

## 通过上下文对象访问作用域服务

`HttpContext` 类定义了一个 `RequestServices` 属性，该属性返回一个 `IServiceProvider` 对象，允许访问作用域服务，以及单例和瞬态服务。这与作用域服务最常见的用法非常契合，即每个 HTTP 请求使用一个服务对象。清单 14-29 修改了端点扩展方法，以便使用通过 `HttpContext` 提供的服务来解析依赖项。

```csharp
using System.Reflection;

namespace Microsoft.AspNetCore.Builder {
    public static class EndpointExtensions {
        public static void MapEndpoint<T>(this IEndpointRouteBuilder app,
            string path, string methodName = "Endpoint") {
            MethodInfo? methodInfo = typeof(T).GetMethod(methodName);
            if (methodInfo == null || methodInfo.ReturnType != typeof(Task)) {
                throw new System.Exception("Method cannot be used");
            }
            T endpointInstance =
                ActivatorUtilities.CreateInstance<T>(app.ServiceProvider);
            ParameterInfo[] methodParams = methodInfo!.GetParameters();
            app.MapGet(path, context => (Task)(methodInfo.Invoke(endpointInstance,
                methodParams.Select(p => p.ParameterType == typeof(HttpContext)
                    ? context
                    : context.RequestServices.GetService(p.ParameterType)).ToArray()))!);
        }
    }
}
```

清单 14-29 在 Services 文件夹的 `EndpointExtensions.cs` 文件中使用作用域服务

只有处理请求的方法声明的依赖项才会使用 `HttpContext.RequestServices` 属性来解析。端点类构造函数声明的服务仍然使用 `IEndpointRouteBuilder.ServiceProvider` 属性来解析，这确保了端点不会不恰当地使用作用域服务。

## 为每个请求创建新的处理器

扩展方法的问题在于，它要求端点类了解其所依赖服务的生命周期。`WeatherEndpoint` 类依赖于 `IResponseFormatter` 服务，并且必须知道依赖项只能通过 `Endpoint` 方法声明，而不能通过构造函数声明。

为了消除这种了解的必要性，可以为每个请求创建一个新的端点类实例，如清单 14-30 所示，这样可以在无需知道哪些服务是作用域服务的情况下解析构造函数和方法依赖项。

```csharp
using System.Reflection;

namespace Microsoft.AspNetCore.Builder {
    public static class EndpointExtensions {
        public static void MapEndpoint<T>(this IEndpointRouteBuilder app,
            string path, string methodName = "Endpoint") {
            MethodInfo? methodInfo = typeof(T).GetMethod(methodName);
            if (methodInfo == null || methodInfo.ReturnType != typeof(Task)) {
                throw new System.Exception("Method cannot be used");
            }
            T endpointInstance =
                ActivatorUtilities.CreateInstance<T>(app.ServiceProvider);
            ParameterInfo[] methodParams = methodInfo!.GetParameters();
            app.MapGet(path, context => {
                T endpointInstance =
                    ActivatorUtilities.CreateInstance<T>(context.RequestServices);
                return (Task)methodInfo.Invoke(endpointInstance!,
                    methodParams.Select(p => p.ParameterType == typeof(HttpContext)
                        ? context
                        : context.RequestServices.GetService(p.ParameterType)).ToArray())!;
            });
        }
    }
}
```

清单 14-30 在 Services 文件夹的 `EndpointExtensions.cs` 文件中实例化端点

这种方法需要为每个请求创建一个新的端点类实例，但它确保无需了解服务生命周期。

## 在 Lambda 表达式中使用作用域服务

`HttpContext` 类也可以用于定义为 lambda 表达式的中间件组件和端点，如清单 14-31 所示。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IResponseFormatter, HtmlResponseFormatter>();
var app = builder.Build();
app.UseMiddleware<WeatherMiddleware>();
app.MapGet("middleware/function", async (HttpContext context,
    IResponseFormatter formatter) => {
```

# 在配置请求管道时访问作用域服务

如果你需要在 `Program.cs` 文件中使用作用域服务来配置应用程序，那么你可以创建一个新的作用域，然后请求该服务，如下所示：

```csharp
...
app.Services.CreateScope().ServiceProvider.GetRequiredService();
...
```

`CreateScope` 方法创建一个允许访问作用域服务的作用域。如果你尝试在不创建作用域的情况下获取作用域服务，将会收到一个异常。

## 其他依赖注入特性

在接下来的章节中，我将介绍使用依赖注入时可用的一些其他特性。这些特性并非所有项目都需要，但值得了解，因为它们提供了依赖注入工作原理的背景信息，并且在标准功能不能满足项目需求时可能会有所帮助。

### 创建依赖链

当实例化一个类以解析服务依赖项时，会检查其构造函数，并解析对服务的任何依赖项。这允许一个服务声明对另一个服务的依赖，从而创建一个自动解析的链。为了演示，在 `Platform/Services` 文件夹中添加一个名为 `TimeStamping.cs` 的类文件，其代码如清单 14-32 所示。

```csharp
namespace Platform.Services {
    public interface ITimeStamper {
        string TimeStamp { get; }
    }

    public class DefaultTimeStamper : ITimeStamper {
        public string TimeStamp {
            get => DateTime.Now.ToShortTimeString();
        }
    }
}
```

**清单 14-32** `Services` 文件夹中 `TimeStamping.cs` 文件的内容

该类文件定义了一个名为 `ITimeStamper` 的接口和一个名为 `DefaultTimeStamper` 的实现类。接下来，在 `Platform/Services` 文件夹中添加一个名为 `TimeResponseFormatter.cs` 的文件，其代码如清单 14-33 所示。

```csharp
namespace Platform.Services {
    public class TimeResponseFormatter : IResponseFormatter {
        private ITimeStamper stamper;

        public TimeResponseFormatter(ITimeStamper timeStamper) {
            stamper = timeStamper;
        }

        public async Task Format(HttpContext context, string content) {
            await context.Response.WriteAsync($"{stamper.TimeStamp}: {content}");
        }
    }
}
```

**清单 14-33** `Services` 文件夹中 `TimeResponseFormatter.cs` 文件的内容

`TimeResponseFormatter` 类是 `IResponseFormatter` 接口的一个实现，它通过构造函数参数声明了对 `ITimeStamper` 接口的依赖。清单 14-34 在 `Program.cs` 文件中为这两个接口定义了服务。

> **注意**
>
> 服务的生命周期不必与其依赖项保持一致，但如果混合使用不同的生命周期，可能会产生奇怪的效果。生命周期仅在解析依赖项时应用，这意味着，例如，如果作用域服务依赖于瞬态服务，那么瞬态对象的行为将如同被分配了作用域生命周期一样。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IResponseFormatter, TimeResponseFormatter>();
builder.Services.AddScoped<ITimeStamper, DefaultTimeStamper>();

var app = builder.Build();

app.UseMiddleware<TimeMiddleware>();

app.MapGet("middleware/function", async (HttpContext context,
        IResponseFormatter formatter) => {
    await formatter.Format(context, "Middleware Function: It is snowing in Chicago");
});

//app.MapWeather("endpoint/class");
app.MapEndpoint<WeatherEndpoint>("endpoint/class");

app.MapGet("endpoint/function", async (HttpContext context) => {
    IResponseFormatter formatter =
        context.RequestServices.GetRequiredService<IResponseFormatter>();
    await formatter.Format(context, "Endpoint Function: It is sunny in LA");
});

app.Run();
```

重启 ASP.NET Core 并请求 `http://localhost:5000/endpoint/function`。将从上下文中获取作用域服务，产生如图 14-12 所示的响应。

![img/338050_9_En_14_Fig12_HTML.jpg](img/338050_9_En_14_Fig12_HTML.jpg)

**图 14-12** 在 lambda 函数中使用作用域服务

当解析对 `IResponseFormatter` 服务的依赖时，会检查 `TimeResponseFormatter` 构造函数，并检测到它对 `ITimeStamper` 服务的依赖。此时会创建一个 `DefaultTimeStamper` 对象并注入到 `TimeResponseFormatter` 构造函数中，从而使得原始依赖得以解析。要查看依赖链的实际效果，请重启 ASP.NET Core 并请求 `http://localhost:5000/middleware/function`，您将看到由 `DefaultTimeStamper` 类生成的时间戳包含在 `TimeResponseFormatter` 类产生的响应中，如图 14-13 所示。

![图 14-13](img/338050_9_En_14_Fig13_HTML.jpg)

### 图 14-13 创建依赖链

## 在 `Program.cs` 文件中访问服务

一个常见需求是使用应用程序的配置设置来更改在 `Program.cs` 文件中创建的服务集合。这带来了一个问题，因为配置本身是以服务的形式呈现的，而在调用 `WebApplicationBuilder.Build` 方法之前，通常无法访问服务。

为了解决这个问题，`WebApplication` 和 `WebApplicationBuilder` 类定义了提供对内置服务访问的属性，这些内置服务用于访问应用程序配置，如表 14-6 所述。

### 表 14-6 用于配置服务的 `WebApplication` 和 `WebApplicationBuilder` 属性

| 名称 | 描述 |
| --- | --- |
| `Configuration` | 此属性返回 `IConfiguration` 接口的实现，该接口提供对应用程序配置设置的访问，如第 15 章所述。 |
| `Environment` | 此属性返回 `IWebHostEnvironment` 接口的实现，该接口提供有关应用程序执行环境的信息，其主要用途是确定应用程序是为开发还是部署配置的，如第 15 章所述。 |

这些服务将在第 15 章中描述，但本章的重点是，它们可用于自定义在 `Program.cs` 文件中配置哪些服务，如清单 14-35 所示。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);

IWebHostEnvironment env = builder.Environment;

if (env.IsDevelopment()) {
    builder.Services.AddScoped<IResponseFormatter, TimeResponseFormatter>();
    builder.Services.AddScoped<ITimeStamper, DefaultTimeStamper>();
} else {
    builder.Services.AddScoped<IResponseFormatter, GuidService>();
}

var app = builder.Build();

app.UseMiddleware<TimeMiddleware>();

app.MapGet("middleware/function", async (HttpContext context,
    IResponseFormatter formatter) => {
    await formatter.Format(context, "Middleware Function: It is snowing in Chicago");
});

//app.MapWeather("endpoint/class");
app.MapEndpoint<WeatherEndpoint>("endpoint/class");

app.MapGet("endpoint/function", async (HttpContext context) => {
    IResponseFormatter formatter =
        context.RequestServices.GetRequiredService<IResponseFormatter>();
    await formatter.Format(context, "Endpoint Function: It is sunny in LA");
});

app.Run();
```

此示例使用 `Environment` 属性获取 `IWebHostEnvironment` 接口的实现，并使用其 `IsDevelopment` 方法来决定为应用程序设置哪些服务。

## 使用服务工厂函数

工厂函数允许您控制服务实现对象的创建方式，而不是依赖 ASP.NET Core 为您创建实例。`AddSingleton`、`AddTransient` 和 `AddScoped` 方法都有对应的工厂版本，它们都使用一个接收 `IServiceProvider` 对象并返回服务实现对象的函数。

工厂函数的一个用途是将服务的实现类定义为配置设置，并通过 `IConfiguration` 服务读取该设置。这需要使用上一节中描述的 `WebApplicationBuilder` 属性。清单 14-36 为 `IResponseFormatter` 服务添加了一个工厂函数，该函数从配置数据中获取实现类。

```csharp
using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);

//IWebHostEnvironment env = builder.Environment;
IConfiguration config = builder.Configuration;

builder.Services.AddScoped<IResponseFormatter>(serviceProvider => {
    string? typeName = config["services:IResponseFormatter"];
    return (IResponseFormatter)ActivatorUtilities
        .CreateInstance(serviceProvider, typeName == null
            ? typeof(GuidService) : Type.GetType(typeName, true)!);
});

builder.Services.AddScoped<ITimeStamper, DefaultTimeStamper>();

var app = builder.Build();

app.UseMiddleware<TimeMiddleware>();

app.MapGet("middleware/function", async (HttpContext context,
    IResponseFormatter formatter) => {
    await formatter.Format(context, "Middleware Function: It is snowing in Chicago");
});

//app.MapWeather("endpoint/class");
app.MapEndpoint<WeatherEndpoint>("endpoint/class");

app.MapGet("endpoint/function", async (HttpContext context) => {
    IResponseFormatter formatter =
        context.RequestServices.GetRequiredService<IResponseFormatter>();
    await formatter.Format(context, "Endpoint Function: It is sunny in LA");
});

app.Run();
```

工厂函数从配置数据中读取一个值，该值被转换为类型并传递给 `ActivatorUtilities.CreateInstance` 方法。清单 14-37 向 `appsettings.Development.json` 文件添加了一个配置设置，该设置选择 `HtmlResponseFormatter` 类作为 `IResponseFormatter` 服务的实现。JSON 配置文件将在第 15 章中详细描述。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "services": {
    "IResponseFormatter": "Platform.Services.HtmlResponseFormatter"
  }
}
```

当解析对 `IResponseFormatter` 服务的依赖时，工厂函数会创建配置文件中指定类型的实例。重启 ASP.NET Core 并请求 `http://localhost:5000/middleware/function` URL，将产生如图 14-14 所示的响应。

![](img/338050_9_En_14_Fig14_HTML.png)

图 14-14  
使用服务工厂

## 创建具有多个实现的服务

服务可以定义多个实现，这允许使用者选择最适合特定问题的实现。当服务接口能够提供每个实现类的能力信息时，此功能效果最佳。为了提供关于 `IResponseFormatter` 实现类能力的信息，请将清单 14-38 中所示的默认属性添加到接口中。

```csharp
namespace Platform.Services {
    public interface IResponseFormatter {
        Task Format(HttpContext context, string content);
        public bool RichOutput => false;
    }
}
```

清单 14-38  
在 `Services` 文件夹的 `IResponseFormatter.cs` 文件中添加属性

对于未覆盖默认值的实现类，此 `RichOutput` 属性将为 `false`。为了确保有一个实现返回 `true`，请将清单 14-39 中所示的属性添加到 `HtmlResponseFormatter` 类中。

```csharp
namespace Platform.Services {
    public class HtmlResponseFormatter : IResponseFormatter {
        public async Task Format(HttpContext context, string content) {
            context.Response.ContentType = "text/html";
            await context.Response.WriteAsync($@"
                <html>
                    <head><title>Response</title></head>
                    <body>
                        <h2>Formatted Response</h2>
                        <div>{content}</div>
                    </body>
                </html>");
        }
        public bool RichOutput => true;
    }
}
```

清单 14-39  
在 `Services` 文件夹的 `HtmlResponseFormatter.cs` 文件中覆盖属性

清单 14-40 为 `IResponseFormatter` 服务注册了多个实现，这是通过重复调用 `Add<lifecycle>` 方法完成的。该清单还用两个路由替换了现有的请求管道，以演示如何使用该服务。

```csharp
//using Platform;
using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IResponseFormatter, GuidService>();
builder.Services.AddScoped<IResponseFormatter, GuidService>();
builder.Services.AddScoped<IResponseFormatter, HtmlResponseFormatter>();

var app = builder.Build();

app.MapGet("single", async context => {
    IResponseFormatter formatter = context.RequestServices
        .GetRequiredService<IResponseFormatter>();
    await formatter.Format(context, "Single service");
});

app.MapGet("/", async context => {
    IResponseFormatter formatter = context.RequestServices
        .GetServices<IResponseFormatter>().First(f => f.RichOutput);
    await formatter.Format(context, "Multiple services");
});

app.Run();
```

清单 14-40  
在 `Platform` 文件夹的 `Program.cs` 文件中定义和使用服务

`AddScoped` 语句为 `IResponseFormatter` 接口注册了三个服务，每个服务都有不同的实现类。`/single` URL 的路由使用 `IServiceProvider.GetRequiredService<T>` 方法来请求服务，如下所示：

```csharp
...
context.RequestServices.GetRequiredService<IResponseFormatter>();
...
```

这是一个不知道存在多个实现的服务使用者。该服务使用最近注册的实现来解析，即 `GuidService` 类。重启 ASP.NET Core 并请求 `http://localhost:5000/single`，您将看到图 14-15 左侧的输出。

![](img/338050_9_En_14_Fig15_HTML.jpg)

图 14-15  
使用多个服务实现

另一个端点是一个服务使用者，它知道可能存在多个实现，并使用 `IServiceProvider.GetServices<T>` 方法来请求服务。

```csharp
...
context.RequestServices.GetServices<IResponseFormatter>().First(f => f.RichOutput);
...
```

该方法返回一个 `IEnumerable<IResponseFormatter>`，其中枚举了可用的实现。这些实现通过 LINQ 的 `First` 方法进行筛选，以选择其 `RichOutput` 属性返回 `true` 的实现。如果你请求 `http://localhost:5000`，你将看到图 14-15 右侧的输出，显示端点已选择最适合其需求的服务实现。

## 在服务中使用未绑定类型

服务可以使用泛型类型参数进行定义，这些参数在请求服务时会绑定到特定类型，如清单 14-41 所示。

```csharp
//using Platform.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton(typeof(ICollection<>), typeof(List<>));

var app = builder.Build();

app.MapGet("string", async context => {
    ICollection<string> collection
        = context.RequestServices.GetRequiredService<ICollection<string>>();
    collection.Add($"Request: { DateTime.Now.ToLongTimeString() }");
    foreach (string str in collection) {
        await context.Response.WriteAsync($"String: {str}\n");
    }
});

app.MapGet("int", async context => {
    ICollection<int> collection
        = context.RequestServices.GetRequiredService<ICollection<int>>();
    collection.Add(collection.Count() + 1);
    foreach (int val in collection) {
        await context.Response.WriteAsync($"Int: {val}\n");
    }
});

app.Run();
```

清单 14-41  
在 `Platform` 文件夹的 `Program.cs` 文件中使用未绑定类型

此功能依赖于 `AddSingleton`、`AddScoped` 和 `AddTransient` 方法中接受类型作为常规参数的版本，并且无法使用泛型类型参数执行。清单 14-41 中的服务是使用未绑定类型创建的，如下所示：

```csharp
...
services.AddSingleton(typeof(ICollection<>), typeof(List<>));
...
```

当解析对 `ICollection<T>` 服务的依赖时，将创建一个 `List<T>` 对象，以便例如对 `ICollection<string>` 的依赖将使用 `List<string>` 对象来解析。未绑定服务无需为每种类型分别提供服务，即可为所有泛型类型创建映射。

清单 14-41 中的两个端点请求 `ICollection<string>` 和 `ICollection<int>` 服务，每个服务都将使用不同的 `List<T>` 对象进行解析。要访问这些端点，请重启 ASP.NET Core 并请求 `http://localhost:5000/string` 和 `http://localhost:5000/int`。该服务已定义为单例，这意味着将使用相同的 `List<string>` 和 `List<int>` 对象来解析所有对 `ICollection<string>` 和 `ICollection<int>` 的请求。每个请求都会向集合中添加一个新项，你可以通过重新加载 Web 浏览器来查看，如图 14-16 所示。

![](img/338050_9_En_14_Fig16_HTML.jpg)

图 14-16 将单例服务与未绑定类型一起使用

# 本章小结

在本章中，我介绍了依赖注入，它用于定义易于使用、易于更改和易于消费的服务。我展示了消费服务的不同方式，解释了服务可以具有的不同生命周期，并解释了一些较少使用的功能，例如依赖链和未绑定服务类型。在下一章中，我将介绍 ASP.NET Core 平台提供的内置功能。

# 15. 使用平台功能，第一部分

ASP.NET Core 包含一组内置服务和中间件组件，它们提供 Web 应用程序通常需要的功能。在本章中，我将介绍三个最重要且广泛使用的功能：应用程序配置、日志记录和提供静态内容。在第 16 章中，我将继续介绍平台功能，重点介绍更高级的内置服务和中间件。表 15-1 将本章置于上下文中。

表 15-1 将平台功能置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 平台功能处理常见的 Web 应用程序需求，例如配置、日志记录、静态文件、会话、身份验证和数据库访问。 |
| 它们为什么有用？ | 使用这些功能意味着你不必在自己的项目中重新创建它们的功能。 |
| 如何使用它们？ | 使用名称以 `Use` 开头的扩展方法将内置中间件组件添加到请求管道中。使用以 `Add` 开头的方法设置服务。 |
| 是否有任何陷阱或限制？ | 最常见的问题与中间件组件添加到请求管道的顺序有关。中间件组件形成一个链，请求沿着该链传递，如第 12 章所述。 |
| 是否有任何替代方案？ | 你不必使用 ASP.NET Core 提供的任何服务或中间件组件。 |

表 15-2 总结了本章内容。

表 15-2 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 访问配置数据 | 使用 `IConfiguration` 服务。 | 4–8 |
| 设置应用程序环境 | 使用启动设置文件。 | 9-11 |
| 确定应用程序环境 | 使用 `IWebHostEnvironment` 服务。 | 12 |
| 将敏感数据保留在项目之外 | 创建用户机密。 | 13–18 |
| 记录消息 | 使用 `ILogger<T>` 服务。 | 19–28 |
| 提供静态内容 | 启用静态内容中间件。 | 29–32 |
| 提供客户端包 | 使用 LibMan 安装包，并使用静态内容中间件提供它。 | 33–36 |

## 本章准备

在本章中，我继续使用第 14 章中创建的 Platform 项目。为本章做准备，请更新 `Program.cs` 文件以移除中间件和服务，如清单 15-1 所示。

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("/", async context => {

await context.Response.WriteAsync("Hello World!");

});

app.Run();
```

清单 15-1 在 Platform 文件夹的 `Program.cs` 文件中移除中间件和服务

本章的主要主题之一是配置数据。将 `appsettings.Development.json` 文件的内容替换为清单 15-2 的内容，以移除第 14 章中添加的设置。

```json
{

"Logging": {

"LogLevel": {

"Default": "Debug",

"System": "Information",

"Microsoft": "Information"

}

}

}
```

清单 15-2 替换 Platform 文件夹中 `appsettings.Development.json` 文件的内容

通过打开一个新的 PowerShell 命令提示符，导航到 `Platform` 项目文件夹，并运行清单 15-3 中所示的命令来启动应用程序。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```bash
dotnet run
```

清单 15-3 启动 ASP.NET Core 运行时

打开一个新的浏览器选项卡并导航到 `http://localhost:5000`；你将看到图 15-1 所示的内容。

![](img/338050_9_En_15_Fig1_HTML.jpg)

图 15-1 运行示例应用程序

## 使用配置服务

ASP.NET Core 提供的内置功能之一是访问应用程序的配置设置，该功能以服务的形式呈现。

## ASP.NET Core 中的配置数据

配置数据的主要来源是 `appsettings.json` 文件。第 12 章使用的模板创建的 `appsettings.json` 文件包含以下设置：

```json
{

"Logging": {

"LogLevel": {

"Default": "Information",

"Microsoft.AspNetCore": "Warning"

}

},

"AllowedHosts": "*"

}
```

配置服务将处理 JSON 配置文件，并创建包含各个设置的嵌套配置节。对于示例应用程序中的 `appsettings.json` 文件，配置服务将创建一个 `Logging` 配置节，其中包含一个 `LogLevel` 节。`LogLevel` 节将包含 `Default`、`Microsoft` 和 `Microsoft.Hosting.Lifetime` 的设置。此外，还有一个 `AllowedHosts` 设置，它不属于任何配置节，其值为星号（`*` 字符）。

配置服务并不理解 `appsettings.json` 文件中配置节或设置的含义，它只负责处理 JSON 数据文件，并将配置设置与从其他来源（如环境变量或命令行参数）获取的值合并。最终结果是一组层次化的配置属性，如图 15-2 所示。

![](img/338050_9_En_15_Fig2_HTML.jpg)

图 15-2 `appsettings.json` 文件中配置属性的层次结构

## 理解环境特定的配置文件

大多数项目包含多个 JSON 配置文件，以便为开发周期的不同阶段定义不同的设置。有三个预定义的环境，分别名为 `Development`、`Staging` 和 `Production`，每个环境对应一个常用的开发阶段。在启动期间，配置服务会查找名称中包含当前环境的 JSON 文件。默认环境是 `Development`，这意味着配置服务将加载 `appsettings.Development.json` 文件，并使用其内容来补充主 `appsettings.json` 文件的内容。

> **注意：** Visual Studio 的解决方案资源管理器会将 `appsettings.Development.json` 文件嵌套在 `appsettings.json` 项下。您可以展开 `appsettings.json` 文件来查看和编辑嵌套的条目，或者单击解决方案资源管理器顶部的按钮来禁用嵌套功能。

以下是清单 15-2 中添加到 `appsettings.Development.json` 文件的配置设置：

```json
{

"Logging": {

"LogLevel": {

"Default": "Debug",

"System": "Information",

"Microsoft": "Information"

}

}

}
```

当两个文件中定义了相同的设置时，`appsettings.Development.json` 文件中的值将替换 `appsettings.json` 文件中的值，这意味着这两个 JSON 文件的内容将产生如图 15-3 所示的配置设置层次结构。

![](img/338050_9_En_15_Fig3_HTML.jpg)

**图 15-3** 合并 JSON 配置设置

这些额外配置设置的效果是增加了日志消息的详细级别，我将在“使用日志记录服务”一节中更详细地描述这一点。

## 访问配置设置

配置数据通过服务进行访问。如果您只需要配置数据来配置中间件，则可以使用参数声明对配置服务的依赖，如清单 15-4 所示。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("config", async (HttpContext context, IConfiguration config) => {
    string defaultDebug = config["Logging:LogLevel:Default"];
    await context.Response
        .WriteAsync($"The config setting is: {defaultDebug}");
});

app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});

app.Run();
```

**清单 15-4** 在 `Platform` 文件夹的 `Program.cs` 文件中访问配置数据

配置数据通过 `IConfiguration` 接口提供；该接口定义在 `Microsoft.Extensions.Configuration` 命名空间中，并提供了一个用于导航配置层次结构和读取配置设置的 API。可以通过指定穿过配置节的路径来读取配置设置，如下所示：

```csharp
...
string defaultDebug = config["Logging:LogLevel:Default"];
...
```

此语句读取 `Default` 设置的值，该设置定义在配置的 `Logging` 部分的 `LogLevel` 节中。配置节和配置设置的名称使用冒号（`:` 字符）分隔。

清单 15-4 中读取的配置设置值用于为处理 `/config` URL 的中间件组件提供结果。在命令提示符下使用 Control+C 重启 ASP.NET Core，并在 `Platform` 文件夹中运行清单 15-5 所示的命令。

```bash
dotnet run
```

**清单 15-5** 启动 ASP.NET Core 平台

运行时重启后，导航到 `http://localhost:5000/config` URL，您将看到浏览器标签页中显示的配置设置值，如图 15-4 所示。

![](img/338050_9_En_15_Fig4_HTML.jpg)

**图 15-4** 读取配置数据

## 在 `Program.cs` 文件中使用配置数据

如第 14 章所述，`WebApplication` 和 `WebApplicationBuilder` 类提供了一个 `Configuration` 属性，可用于获取 `IConfiguration` 接口的实现，这在使用配置数据配置应用程序的服务时非常有用。清单 15-6 展示了配置数据的两种用法。

```csharp
var builder = WebApplication.CreateBuilder(args);
var servicesConfig = builder.Configuration;
// - 使用配置设置来设置服务

var app = builder.Build();
var pipelineConfig = app.Configuration;
// - 使用配置设置来设置管道

app.MapGet("config", async (HttpContext context, IConfiguration config) => {
    string defaultDebug = config["Logging:LogLevel:Default"];
    await context.Response
        .WriteAsync($"The config setting is: {defaultDebug}");
});

app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});

app.Run();
```

**清单 15-6** 在 `Platform` 文件夹的 `Program.cs` 文件中配置服务和管道

这看起来可能是一个不必要的步骤，因为在此示例应用程序的 `Program.cs` 文件中代码很少，这清楚地表明配置服务没有被替换。但在实际项目中，情况并不总是那么明显，因为服务可以通过在 `Program.cs` 文件外部定义的方法进行分组定义，这使得很难看出这些方法是否更改了 `IConfiguration` 服务。

## 使用选项模式处理配置数据

在第 12 章中，我描述了选项模式，这是一种配置中间件组件的有用方法。`IConfiguration` 服务提供的一个有用功能是能够直接从配置数据创建选项。

为了准备，请将清单 15-7 中所示的配置设置添加到 `appsettings.json` 文件中。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Location": {
    "CityName": "Buffalo"
  }
}
```

**清单 15-7** 在 `Platform` 文件夹的 `appsettings.json` 文件中添加配置数据

配置文件中的 `Location` 部分可用于提供选项模式值，如清单 15-8 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);
var servicesConfig = builder.Configuration;
builder.Services.Configure(servicesConfig.GetSection("Location"));

var app = builder.Build();
var pipelineConfig = app.Configuration;
// - 使用配置设置来建立管道

app.UseMiddleware();
app.MapGet("config", async (HttpContext context, IConfiguration config) => {
    string defaultDebug = config["Logging:LogLevel:Default"];
    await context.Response
        .WriteAsync($"配置设置为: {defaultDebug}");
});

app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});

app.Run();
```

清单 15-8：在`Platform`文件夹的`Program.cs`文件中使用配置数据

配置数据通过`GetSection`方法获取，并在创建选项时传递给`Configure`方法。所选部分中的配置值会被检查，并用于替换选项类中同名的默认值。要查看效果，请重启 ASP.NET Core，并使用浏览器导航到`http://localhost:5000/location` URL。您将看到如图 15-5 所示的结果，其中`CityName`选项取自配置数据，而`CountryName`选项取自选项类中的默认值。

![图 15-5](img/338050_9_En_15_Fig5_HTML.jpg)

图 15-5：在选项模式中使用配置数据

## 了解启动设置文件

`Properties`文件夹中的`launchSettings.json`文件包含启动 ASP.NET Core 平台的配置设置，包括用于监听 HTTP 和 HTTPS 请求的 TCP 端口，以及用于选择其他 JSON 配置文件的环境。

> **提示：** Visual Studio 通常会隐藏`Properties`文件夹。如果您看不到该文件夹，请单击解决方案资源管理器顶部的“显示所有文件”按钮，以显示该文件夹和`launchSettings.json`文件。

以下是创建项目时添加到`launchSettings.json`文件中的内容，随后经过编辑以设置 HTTP 端口：

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "Platform": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

`iisSettings`部分用于配置通过 IIS Express 启动 ASP.NET Core 平台时使用的 HTTP 和 HTTPS 端口，这是旧版 ASP.NET Core 的部署方式。`profiles`部分描述了一系列启动配置文件，这些文件定义了不同运行应用程序方式的配置设置。`Platform`部分定义了`dotnet run`命令使用的配置。`IIS Express`部分定义了应用程序与 IIS Express 一起使用时使用的配置。

两个配置文件都包含一个`environmentVariables`部分，用于定义添加到应用程序配置数据中的环境变量。默认情况下只定义了一个环境变量：`ASPNETCORE_ENVIRONMENT`。在启动过程中，`ASPNETCORE_ENVIRONMENT`设置的值用于选择额外的 JSON 配置文件，例如，值为`Development`将导致加载`appsettings.Development.json`文件。

当在 Visual Studio Code 中启动应用程序时，`ASPNETCORE_ENVIRONMENT`是在另一个文件中设置的。选择“运行” ➤ “打开配置”以打开`.vscode`文件夹中的`launch.json`文件，该文件是在使用 Visual Studio Code 编辑项目时创建的。以下是示例项目的默认配置，显示了当前的`ASPNETCORE_ENVIRONMENT`值，为简洁起见已删除注释：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": ".NET Core Launch (web)",
      "type": "coreclr",
      "request": "launch",
      "preLaunchTask": "build",
      "program": "${workspaceFolder}/bin/Debug/net6.0/Platform.dll",
      "args": [],
      "cwd": "${workspaceFolder}",
      "stopAtEntry": false,
      "serverReadyAction": {
        "action": "openExternally",
        "pattern": "\\bNow listening on:\\s+(https?://\\S+)"
      },
      "env": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "sourceFileMap": {
        "/Views": "${workspaceFolder}/Views"
      }
    },
    {
      "name": ".NET Core Attach",
      "type": "coreclr",
      "request": "attach"
    }
  ]
}
```

要显示`ASPNETCORE_ENVIRONMENT`设置的值，请将语句添加到响应`/config` URL 的中间件组件中，如清单 15-9 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);
var servicesConfig = builder.Configuration;
builder.Services.Configure(servicesConfig.GetSection("Location"));

var app = builder.Build();
var pipelineConfig = app.Configuration;

// - 使用配置设置来建立管道
app.UseMiddleware();
app.MapGet("config", async (HttpContext context, IConfiguration config) => {
    string defaultDebug = config["Logging:LogLevel:Default"];
    await context.Response
        .WriteAsync($"配置设置为: {defaultDebug}");
    string environ = config["ASPNETCORE_ENVIRONMENT"];
    await context.Response.WriteAsync($"\n 环境设置为: {environ}");
});
app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});
app.Run();
```

清单 15-9：在`Platform`文件夹的`Program.cs`文件中显示配置设置

重启 ASP.NET Core 并导航到`http://localhost:5000/config`，您将看到`ASPNETCORE_ENVIRONMENT`设置的值，如图 15-6 所示。

![图 15-6](img/338050_9_En_15_Fig6_HTML.jpg)

图 15-6：显示环境配置设置

要查看`ASPNETCORE_ENVIRONMENT`设置对整体配置的影响，请更改`launchSettings.json`文件中的值，如清单 15-10 所示。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "Platform": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Production"
      }
    },
    "IIS Express": {
```

## 使用环境服务

ASP.NET Core 平台提供了 `IWebHostEnvironment` 服务来确定当前环境，从而无需手动获取配置设置。`IWebHostEnvironment` 服务定义了表 15-3 中所示的属性和方法。这些方法是定义在 `Microsoft.Extensions.Hosting` 命名空间中的扩展方法。

表 15-3 `IWebHostEnvironment` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `EnvironmentName` | 此属性返回当前环境。 |
| `IsDevelopment()` | 当选择了 `Development` 环境时，此方法返回 `true`。 |
| `IsStaging()` | 当选择了 `Staging` 环境时，此方法返回 `true`。 |
| `IsProduction()` | 当选择了 `Production` 环境时，此方法返回 `true`。 |
| `IsEnvironment(env)` | 当选择了参数指定的环境时，此方法返回 `true`。 |

如果在设置服务时需要访问环境，可以使用 `WebApplicationBuilder.Envirionment` 属性。如果在配置管道时需要访问环境，可以使用 `WebApplication.Envirionment` 属性。如果需要在中间件组件或端点中访问环境，可以定义一个 `IWebHostEnvironment` 参数。这三种方法如清单 15-12 所示。

```
using Platform;

var builder = WebApplication.CreateBuilder(args);

var servicesConfig = builder.Configuration;

builder.Services.Configure(servicesConfig.GetSection("Location"));

var servicesEnv = builder.Environment;

// - 使用环境设置服务

var app = builder.Build();

var pipelineConfig = app.Configuration;

// - 使用配置设置设置管道

var pipelineEnv = app.Environment;

// - 使用环境设置管道

app.UseMiddleware();

app.MapGet("config", async (HttpContext context,
    IConfiguration config, IWebHostEnvironment env) => {

    string defaultDebug = config["Logging:LogLevel:Default"];

    await context.Response
        .WriteAsync($"配置设置为: {defaultDebug}");

    await context.Response
        .WriteAsync($"\n 环境设置为: {env.EnvironmentName}");

});

app.MapGet("/", async context => {

    await context.Response.WriteAsync("Hello World!");

});

app.Run();
```
清单 15-12 在 `Platform` 文件夹的 `Program.cs` 文件中访问环境

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/config`，将产生如图 15-8 所示的输出。

### 存储用户机密

在开发过程中，通常需要使用敏感数据来与应用程序所依赖的服务进行交互。这些数据可能包括 API 密钥、数据库连接密码或默认管理帐户，它们既用于访问服务，也用于重新初始化服务，以便使用全新的数据库或用户配置来测试应用程序的更改。

如果敏感数据包含在 C# 类或 JSON 配置文件中，它将被检入源代码版本控制仓库，并对所有开发人员以及任何能看到代码的人可见——对于拥有开放仓库或安全性较差的仓库的项目来说，这可能意味着对全世界可见。

用户机密服务允许将敏感数据存储在一个不属于项目且不会被检入版本控制的文件中，从而使每个开发人员都能拥有敏感数据，而不会因版本控制检入而意外暴露。

第一步是准备用于存储敏感数据的文件。打开一个新的 PowerShell 命令提示符，并在 `Platform` 文件夹（包含 `Platform.csproj` 文件的文件夹）中运行清单 15-13 所示的命令。

```
dotnet tool uninstall  --global dotnet-user-secrets
dotnet tool install --global dotnet-user-secrets --version 3.0.0-preview-18579-0056
```
清单 15-13 安装用户机密工具包

这些命令会移除之前安装的包（如果已安装），并安装本章所需的版本。接下来，在 `Platform` 文件夹中运行清单 15-14 所示的命令。

> **注意**
> 如果在运行本节中的命令时遇到问题，请关闭 PowerShell 提示符，并在安装全局工具包后打开一个新的提示符。

```
dotnet user-secrets init
```
清单 15-14 初始化用户机密

此命令会向 `Platform.csproj` 项目文件中添加一个元素，其中包含一个唯一 ID，该 ID 将在每台开发机器上与机密关联。接下来，在 `Platform` 文件夹中运行清单 15-15 所示的命令。

```
dotnet user-secrets set "WebService:Id" "MyAccount"
```

# 存储和读取用户机密

## 存储用户机密

执行以下命令来设置一个用户机密：

```dotnet
dotnet user-secrets set "WebService:Key" "MySecret123$"
```

**清单 15-15** 存储用户机密

每个密钥都有一个键和一个值，相关的密钥可以通过使用公共前缀（后跟冒号`:`字符，再跟密钥名称）进行分组。清单 15-15 中的命令创建了具有`WebService`前缀的相关`Id`和`Key`密钥。

执行每条命令后，您将看到一条确认消息，表明密钥已添加到密钥存储中。要检查项目的密钥，请在`Platform`文件夹中使用命令提示符运行清单 15-16 中所示的命令。

```dotnet
dotnet user-secrets list
```

**清单 15-16** 列出用户机密

此命令产生以下输出：

```
WebService:Key = MySecret123$
WebService:Id = MyAccount
```

在后台，已在`%APPDATA%\Microsoft\UserSecrets`文件夹（或 Linux 的`~/.microsoft/usersecrets`文件夹）中创建了一个 JSON 文件来存储密钥。每个项目都有自己的文件夹（其名称对应于清单 15-14 中`init`命令创建的唯一 ID）。

**提示**：如果您使用的是 Visual Studio，可以通过在解决方案资源管理器中右键单击项目，然后从弹出菜单中选择“管理用户机密”来直接创建和编辑 JSON 文件。

## 读取用户机密

用户机密与正常配置设置合并，并以相同的方式访问。在清单 15-17 中，我添加了一条语句，将机密显示给处理`/config` URL 的中间件组件。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);
var servicesConfig = builder.Configuration;
builder.Services.Configure(servicesConfig.GetSection("Location"));
var servicesEnv = builder.Environment;
// - use environment to set up services

var app = builder.Build();
var pipelineConfig = app.Configuration;
// - use configuration settings to set up pipeline
var pipelineEnv = app.Environment;
// - use envirionment to set up pipeline

app.UseMiddleware();

app.MapGet("config", async (HttpContext context,
    IConfiguration config, IWebHostEnvironment env) => {
    string defaultDebug = config["Logging:LogLevel:Default"];
    await context.Response
        .WriteAsync($"The config setting is: {defaultDebug}");
    await context.Response
        .WriteAsync($"\nThe env setting is: {env.EnvironmentName}");
    string wsID = config["WebService:Id"];
    string wsKey = config["WebService:Key"];
    await context.Response.WriteAsync($"\nThe secret ID is: {wsID}");
    await context.Response.WriteAsync($"\nThe secret Key is: {wsKey}");
});

app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});

app.Run();
```

**清单 15-17** 在 `Platform` 文件夹的 `Program.cs` 文件中使用用户机密

用户机密仅在应用程序设置为`Development`环境时加载。编辑`launchSettings.json`文件，将环境更改为`Development`，如清单 15-18 所示。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "Platform": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

**清单 15-18** 在 `Platform/Properties` 文件夹的 `launchSettings.json` 文件中更改环境

保存更改，使用`dotnet run`命令重新启动 ASP.NET Core 运行时，并请求`http://localhost:5000/config` URL 以查看用户机密，如图 15-9 所示。

![图 15-9](img/338050_9_En_15_Fig9_HTML.jpg)
**图 15-9** 显示用户机密

## 使用日志记录服务

ASP.NET Core 提供了一个日志记录服务，可用于记录描述应用程序状态的消息，以跟踪错误、监控性能并帮助诊断问题。日志消息被发送到日志记录提供程序，这些提供程序负责将消息转发到可以查看、存储和处理的位置。有用于基本日志记录的内置提供程序，还有一系列第三方提供程序可用于将消息输入到允许整理和分析消息的日志记录框架中。

默认情况下启用了三个内置提供程序：控制台提供程序、调试提供程序和`EventSource`提供程序。调试提供程序转发消息，以便通过`System.Diagnostics.Debug`类进行处理，而`EventSource`提供程序将消息转发给事件跟踪工具，例如`PerfView`（[`github.com/Microsoft/perfview`](https://github.com/Microsoft/perfview)）。本章我使用控制台提供程序，因为它简单且不需要任何额外配置即可显示日志消息。

**提示**：您可以在[`docs.microsoft.com/en-us/aspnet/core/fundamentals/logging`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging)查看可用提供程序列表及其启用说明。

### 生成日志消息

为了准备本节，清单 15-19 重新配置了应用程序，以删除上一节中的服务、中间件和端点。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("population/{city?}", Population.Endpoint);

app.Run();
```

**清单 15-19** 在 `Platform` 文件夹的 `Program.cs` 文件中配置应用程序

日志消息是使用无界`ILogger<>`服务生成的，如清单 15-20 所示。

```csharp
namespace Platform {
    public class Population {
        public static async Task Endpoint(HttpContext context,
            ILogger<Population> logger) {
            logger.LogDebug($"Started processing for {context.Request.Path}");
            string city
```

# 清单 15-20

在 Platform 文件夹的 `Population.cs` 文件中生成日志消息

```csharp
string city = context.Request.RouteValues["city"] as string ?? "london";

int? pop = null;

switch (city.ToLower()) {

case "london":

pop = 8_136_000;

break;

case "paris":

pop = 2_141_000;

break;

case "monaco":

pop = 39_000;

break;

}

if (pop.HasValue) {

await context.Response

.WriteAsync($"City: {city}, Population: {pop}");

} else {

context.Response.StatusCode = StatusCodes.Status404NotFound;

}

logger.LogDebug($"Finished processing for {context.Request.Path}");

}

}

}
```

日志记录服务根据分配给消息的类别对日志消息进行分组。日志消息是使用 `ILogger<T>` 接口编写的，其中泛型参数 `T` 用于指定类别。惯例是使用生成消息的类的类型作为类别类型，这就是为什么清单 15-20 使用 `Population` 作为类型参数声明对服务的依赖，如下所示：

```csharp
public static async Task Endpoint(HttpContext context, ILogger<Population> logger) {

...

}
```

这确保了由 `Endpoint` 方法生成的日志消息将被分配类别 `Population`。日志消息是使用表 15-4 中所示的扩展方法创建的。

## 表 15-4 `ILogger<T>` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `LogTrace` | 此方法生成 `Trace` 级别的消息，用于开发期间的底层调试。 |
| `LogDebug` | 此方法生成 `Debug` 级别的消息，用于在开发或生产问题排查期间进行底层调试。 |
| `LogInformation` | 此方法生成 `Information` 级别的消息，用于提供有关应用程序一般状态的信息。 |
| `LogError` | 此方法生成 `Error` 级别的消息，用于记录应用程序未处理的异常或错误。 |
| `LogCritical` | 此方法生成 `Critical` 级别的消息，用于记录需要立即响应的严重故障。 |

日志消息被分配了一个反映其重要性和详细程度的级别。这些级别从用于详细诊断的 `Trace` 到用于需要立即响应的最重要信息的 `Critical`。每个方法都有重载版本，允许使用字符串或异常生成日志消息。在清单 15-20 中，我使用了 `LogDebug` 方法在处理请求时生成日志消息。

```csharp
logger.LogDebug($"Started processing for {context.Request.Path}");
```

结果是在响应开始和完成时生成的 `Debug` 级别的日志消息。要查看日志消息，请重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/population`。查看控制台输出，您将在 ASP.NET Core 的输出中看到日志消息，如下所示：

```
Building...

info: Microsoft.Hosting.Lifetime[14]

Now listening on: http://localhost:5000

info: Microsoft.Hosting.Lifetime[0]

Application started. Press Ctrl+C to shut down.

info: Microsoft.Hosting.Lifetime[0]

Hosting environment: Development

info: Microsoft.Hosting.Lifetime[0]

Content root path: C:\Platform

dbug: Platform.Population[0]

Started processing for /population

dbug: Platform.Population[0]

Finished processing for /population
```

## Program.cs 文件中的日志记录

`Logger<>` 服务适用于在类中进行日志记录，但不适用于在 `Program.cs` 文件中进行日志记录，因为该文件使用顶级语句来配置应用程序。最简单的方法是使用由 `WebApplication` 类的 `Logger` 属性返回的 `ILogger`，如清单 15-21 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.Logger.LogDebug("Pipeline configuration starting");

app.MapGet("population/{city?}", Population.Endpoint);

app.Logger.LogDebug("Pipeline configuration complete");

app.Run();
```

`ILogger` 接口定义了表 15-4 中描述的所有方法。启动 ASP.NET Core，您将在启动输出中看到日志消息，如下所示：

```
Building...

dbug: Platform[0]

Pipeline configuration starting

dbug: Platform[0]

Pipeline configuration complete

info: Microsoft.Hosting.Lifetime[14]

Now listening on: http://localhost:5000

info: Microsoft.Hosting.Lifetime[0]

Application started. Press Ctrl+C to shut down.

info: Microsoft.Hosting.Lifetime[0]

Hosting environment: Development

info: Microsoft.Hosting.Lifetime[0]

Content root path: C:\Platform
```

使用 `WebApplication` 类提供的 `ILogger` 生成的日志消息的类别是应用程序的名称，在此示例中为 `Platform`。如果您想使用不同的类别生成日志消息（例如，在 lambda 函数中可能很有用），那么您可以使用 `ILoggerFactory` 接口（可作为服务使用），并调用 `CreateLogger` 方法来获取指定类别的 `ILogger`，如清单 15-22 所示。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

var logger = app.Services

.GetRequiredService<ILoggerFactory>().CreateLogger("Pipeline");

logger.LogDebug("Pipeline configuration starting");

app.MapGet("population/{city?}", Population.Endpoint);

logger.LogDebug("Pipeline configuration complete");

app.Run();
```

重启 ASP.NET Core，您将在应用程序启动时产生的输出中看到以下消息：

```
Building...

dbug: Pipeline[0]

Pipeline configuration starting

dbug: Pipeline[0]

Pipeline configuration complete

info: Microsoft.Hosting.Lifetime[14]

Now listening on: http://localhost:5000

info: Microsoft.Hosting.Lifetime[0]
```

Application started. Press `Ctrl+C` to shut down.

info: `Microsoft.Hosting.Lifetime[0]`

Hosting environment: Development

info: `Microsoft.Hosting.Lifetime[0]`

Content root path: `C:\Platform`

## 使用属性记录日志消息

生成日志消息的另一种方法是使用 `LoggerMessage` 属性，如清单 15-23 所示。

```csharp
namespace Platform {

public partial class Population {

public static async Task Endpoint(HttpContext context,

ILogger<Population> logger) {

//logger.LogDebug($"Started processing for {context.Request.Path}");

StartingResponse(logger, context.Request.Path);

string city

= context.Request.RouteValues["city"] as string ?? "london";

int? pop = null;

switch (city.ToLower()) {

case "london":

pop = 8_136_000;

break;

case "paris":

pop = 2_141_000;

break;

case "monaco":

pop = 39_000;

break;

}

if (pop.HasValue) {

await context.Response

.WriteAsync($"City: {city}, Population: {pop}");

} else {

context.Response.StatusCode = StatusCodes.Status404NotFound;

}

logger.LogDebug($"Finished processing for {context.Request.Path}");

}

[LoggerMessage(0, LogLevel.Debug, "Starting response for {path}")]

public static partial void StartingResponse(ILogger logger, string path);

}

}
```

### Listing 15-23

Using the `LoggerMessage` Attribute in the `Population.cs` File in the Platform Folder

`LoggerMessage` 属性应用于 `partial` 方法，这些方法必须在 `partial` 类中定义。编译应用程序时，该属性会为其应用的方法生成实现，从而实现日志记录。微软表示，这比本节中描述的其他技术提供了更好的性能。有关此功能如何工作的完整详细信息，请访问 [`https://docs.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator`](https://docs.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator)。

> **注意**
> 我不怀疑微软关于使用 `LoggerMessage` 属性更快的断言，但我怀疑这对大多数项目来说是否重要。如果您觉得这种方法更容易理解和维护，请使用该属性，但不要仅仅为了性能提升而急于采用它，除非您的应用程序未达到其性能目标，并且您确定日志记录性能是导致问题的原因。我相信对于大多数项目来说，情况永远不会如此，因为大多数 Web 应用程序的性质使然，但如果您发现自己处于这种情况，请与我联系，因为我总是愿意接受我的假设被证明是错误的。

启动 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/population`，输出将包含以下日志消息：

```
dbug: Platform.Population[0]
Starting response for /population
dbug: Platform.Population[0]
Finished processing for /population
```

## 配置最低日志记录级别

在第 14 章中，我向你展示了 `appsettings.json` 和 `appsettings.Development.json` 文件的默认内容，并解释了它们如何合并以创建应用程序的配置设置。JSON 文件中的设置用于配置日志记录服务，ASP.NET Core 通过该服务记录有关应用程序状态的消息。

`appsettings.json` 文件中的 `Logging:LogLevel` 部分用于设置日志消息的最低级别。低于最低级别的日志消息将被丢弃。`appsettings.json` 文件包含以下级别：

```
...
"Default": "Information",
"Microsoft.AspNetCore": "Warning"
...
```

日志消息的类别——通过泛型类型参数设置（如清单 15-20 所示）或使用字符串设置（如清单 15-22 所示）——用于选择最低过滤级别。例如，对于由 `Population` 类生成的日志消息，其类别将是 `Platform.Population`，这意味着可以通过在 `appsettings.json` 文件中添加 `Platform.Population` 条目来直接匹配它们，或者通过仅指定 `Platform` 命名空间来间接匹配。任何没有最低日志级别的类别都将由设置为 `Information` 的 `Default` 条目匹配。

通常，在开发过程中会增加显示的日志消息的详细程度，这就是为什么 `appsettings.Development.json` 文件中的级别指定了更详细的日志记录级别，如下所示：

```
...
"Default": "Debug",
"System": "Information",
"Microsoft": "Information"
...
```

当应用程序配置为 `Development` 环境时，默认日志记录级别为 `Debug`。`System` 和 `Microsoft` 类别的级别设置为 `Information`，这会影响 ASP.NET Core 以及 Microsoft 提供的其他包和框架生成的日志消息。

你可以通过将级别设置为 `Trace`、`Debug`、`Information`、`Error` 或 `Critical` 来定制日志记录级别，从而将日志聚焦于应用程序中感兴趣的部分。可以使用 `None` 值禁用某个类别的日志记录消息。清单 15-24 将 `Microsoft.AspNetCore` 设置的级别设置为 `Debug`，这将提高默认的详细程度，并会显示 ASP.NET Core 生成的调试级别消息。

> **提示**
> 如果你使用的是 Visual Studio，可能需要在解决方案资源管理器中展开 `appsettings.json` 项才能看到 `appsettings.Development.json` 文件。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information",
      "Microsoft.AspNetCore": "Debug"
    }
  }
}
```

### 清单 15-24

在 Platform 文件夹的 `appsettings.Development.json` 文件中选择日志级别

重启 ASP.NET Core 并请求 `http://localhost:5000/population` URL，你将看到来自不同 ASP.NET Core 组件的一系列消息。你可以通过更具体地指定需要消息的命名空间来减少详细程度，如清单 15-25 所示。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.AspNetCore.Routing": "Debug"
    }
  }
}
```

### 清单 15-25

在 Platform 文件夹的 `appsettings.Development.json` 文件中更改调试级别

这些更改将`Microsoft.AspNetCore`类别恢复为`Warning`，并将`Microsoft.AspNetCore.Routing`类别设置为`Debug`，从而提高了负责路由的组件生成的日志消息的详细程度。重启 ASP.NET Core 并再次请求`http://localhost:5000/population`，你将看到总体消息更少，但仍然能看到那些报告请求如何与路由匹配的消息：

```
dbug: Microsoft.AspNetCore.Routing.Matching.DfaMatcher[1001]
      为请求路径 '/population' 找到 1 个候选
dbug: Microsoft.AspNetCore.Routing.Matching.DfaMatcher[1005]
      端点 'HTTP: GET population/{city?} => Endpoint' 及其路由模式 'population/{city?}' 对请求路径 '/population' 有效
dbug: Microsoft.AspNetCore.Routing.EndpointRoutingMiddleware[1]
      请求匹配到端点 'HTTP: GET population/{city?} => Endpoint'
info: Microsoft.AspNetCore.Routing.EndpointMiddleware[0]
      正在执行端点 'HTTP: GET population/{city?} => Endpoint'
dbug: Platform.Population[0]
      开始响应 /population
dbug: Platform.Population[0]
      完成处理 /population
info: Microsoft.AspNetCore.Routing.EndpointMiddleware[1]
      已执行端点 'HTTP: GET population/{city?} => Endpoint'
```

如果你在理解路由方案时遇到困难，这些消息可以帮助你弄清楚应用程序如何处理请求。

## 记录 HTTP 请求和响应

ASP.NET Core 包含内置中间件，用于生成描述应用程序接收的 HTTP 请求及其产生的响应的日志消息。清单 15-26 将 HTTP 日志记录中间件添加到请求管道中。

```csharp
using Platform;

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.UseHttpLogging();

//var logger = app.Services
//  .GetRequiredService<ILoggerFactory>().CreateLogger("Pipeline");
//logger.LogDebug("Pipeline configuration starting");

app.MapGet("population/{city?}", Population.Endpoint);

//logger.LogDebug("Pipeline configuration complete");

app.Run();
```

清单 15-26 在 Platform 文件夹的 Program.cs 文件中添加日志记录中间件

`UseHttpLogging`方法添加了一个中间件组件，该组件生成描述 HTTP 请求和响应的日志消息。这些日志消息以`Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware`类别和`Information`严重级别生成，我在清单 15-27 中已启用该级别。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware": "Information"
    }
  }
}
```

清单 15-27 在 Platform 文件夹的 appsettings.Development.json 文件中启用日志记录消息

重启 ASP.NET Core 并请求`http://localhost:5000/population`，你将看到描述浏览器发送的 HTTP 请求以及应用程序产生的响应的日志消息，类似于以下内容：

```
info: Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware[1]
      请求:
      协议: HTTP/1.1
      方法: GET
      方案: http
      路径基:
      路径: /population
      接受: text/html,application/xhtml+xml,application/xml;q=0.9,
            image/avif,image/webp,image/apng,*/*;q=0.8,
            application/signed-exchange;v=b3;q=0.9
      连接: keep-alive
      主机: localhost:5000
      用户代理: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
                 AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.71 Safari/537.36
      接受编码: gzip, deflate, br
      接受语言: en-GB,en-US;q=0.9,en;q=0.8
      缓存控制: [已编辑]
      Cookie: [已编辑]
      升级不安全请求: [已编辑]
      sec-ch-ua: [已编辑]
      sec-ch-ua-mobile: [已编辑]
      sec-ch-ua-platform: [已编辑]
      Sec-Fetch-Site: [已编辑]
      Sec-Fetch-Mode: [已编辑]
      Sec-Fetch-User: [已编辑]
      Sec-Fetch-Dest: [已编辑]
dbug: Platform.Population[0]
      开始响应 /population
dbug: Platform.Population[0]
      完成处理 /population
info: Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware[2]
      响应:
      状态码: 200
      日期: [已编辑]
      服务器: [已编辑]
      传输编码: chunked
```

HTTP 请求和响应日志消息的详细信息可以使用`AddHttpLogging`方法进行配置，如清单 15-28 所示。

```csharp
using Platform;
using Microsoft.AspNetCore.HttpLogging;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpLogging(opts => {
    opts.LoggingFields = HttpLoggingFields.RequestMethod
        | HttpLoggingFields.RequestPath | HttpLoggingFields.ResponseStatusCode;
});

var app = builder.Build();

app.UseHttpLogging();

app.MapGet("population/{city?}", Population.Endpoint);

app.Run();
```

清单 15-28 在 Platform 文件夹的 Program.cs 文件中配置 HTTP 日志记录消息

此方法选择包含在日志记录消息中的字段和标头。清单 15-28 中的配置从 HTTP 请求中选择了方法和路径，并从响应中选择了状态码。有关 HTTP 日志记录的完整配置选项集，请参阅 [docs.microsoft.com/en-us/aspnet/core/fundamentals/http-logging/?view=aspnetcore-6.0](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-logging/%253Fview%253Daspnetcore-6.0)。

重启 ASP.NET Core 并请求 `http://localhost:5000/population`，您将在输出中看到所选详细信息：

```
info: Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware[1]
      Request:
      Method: GET
```

PathBase:

Path: /population

dbug: Platform.Population[0]

Starting response for /population

dbug: Platform.Population[0]

Finished processing for /population

info: Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware[2]

Response:

StatusCode: 200

...

```

> **注意：** ASP.NET Core 还提供了中间件，可以生成 W3C 格式的日志消息。详情请参阅 [`docs.microsoft.com/en-us/aspnet/core/fundamentals/w3c-logger/?view=aspnetcore-6.0`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/w3c-logger/%253Fview%253Daspnetcore-6.0)。

## 使用静态内容和客户端包

大多数 Web 应用程序都依赖于动态生成内容和静态内容的混合。动态内容由应用程序根据用户的身份和操作生成，例如购物车的内容或特定产品的详细信息，并且每次请求都会重新生成。我将在第 3 部分中描述使用 ASP.NET Core 创建动态内容的不同方式。

静态内容不会改变，用于提供图像、CSS 样式表、JavaScript 文件以及应用程序依赖但无需为每个请求生成的其他任何内容。在 ASP.NET Core 项目中，静态内容的传统位置是 `wwwroot` 文件夹。

为了准备本节示例中使用的静态内容，请创建 `Platform/wwwroot` 文件夹，并向其中添加一个名为 `static.html` 的文件，内容如清单 15-29 所示。如果您使用的是 Visual Studio，可以使用 HTML 页面模板创建该文件。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Static Content</title>
</head>
<body>
    This is static content
</body>
</html>
```

*清单 15-29：`wwwroot` 文件夹中 `static.html` 文件的内容*

该文件包含一个基本的 HTML 文档，仅包含在浏览器中显示消息所需的基本元素。

### 添加静态内容中间件

ASP.NET Core 提供了一个处理静态内容请求的中间件组件，该组件在清单 15-30 中被添加到请求管道中。

```csharp
using Platform;
using Microsoft.AspNetCore.HttpLogging;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpLogging(opts => {
    opts.LoggingFields = HttpLoggingFields.RequestMethod
    | HttpLoggingFields.RequestPath | HttpLoggingFields.ResponseStatusCode;
});

var app = builder.Build();

app.UseHttpLogging();
app.UseStaticFiles();
app.MapGet("population/{city?}", Population.Endpoint);

app.Run();
```

*清单 15-30：在 `Platform` 文件夹的 `Program.cs` 文件中添加中间件*

`UseStaticFiles` 扩展方法将静态文件中间件添加到请求管道中。此中间件响应与磁盘文件名匹配的请求，并将所有其他请求传递给管道中的下一个组件。此中间件通常添加在请求管道的较前位置，以便其他组件不会处理针对静态文件的请求。

重启 ASP.NET Core 并导航到 `http://localhost:5000/static.html`。静态文件中间件将接收请求，并使用 `wwwroot` 文件夹中 `static.html` 文件的内容进行响应，如图 15-10 所示。

![图 15-10：提供静态内容](img/338050_9_En_15_Fig10_HTML.jpg)

中间件组件返回所请求文件的内容，并设置响应标头（例如 `Content-Type` 和 `Content-Length`），向浏览器描述内容。

### 更改静态内容中间件的默认选项

当 `UseStaticFiles` 方法在无参数的情况下被调用时，中间件将使用 `wwwroot` 文件夹来定位与请求 URL 路径匹配的文件。

可以通过向 `UseStaticFiles` 方法传递一个 `StaticFileOptions` 对象来调整此行为。表 15-5 描述了 `StaticFileOptions` 类定义的属性。

**表 15-5：`StaticFileOptions` 类定义的属性**

| 名称 | 描述 |
| --- | --- |
| `ContentTypeProvider` | 此属性用于获取或设置负责生成文件 MIME 类型的 `IContentTypeProvider` 对象。该接口的默认实现使用文件扩展名来确定内容类型，并支持最常见的文件类型。 |
| `DefaultContentType` | 如果 `IContentTypeProvider` 无法确定文件类型，则使用此属性设置默认内容类型。 |
| `FileProvider` | 此属性用于定位请求的内容，如下面的清单所示。 |
| `OnPrepareResponse` | 此属性可用于注册一个操作，该操作将在生成静态内容响应之前被调用。 |
| `RequestPath` | 此属性用于指定中间件将响应的 URL 路径，如下面的清单所示。 |
| `ServeUnknownFileTypes` | 默认情况下，静态内容中间件不会提供 `IContentTypeProvider` 无法确定内容类型的文件。通过将此属性设置为 `true` 可以更改此行为。 |

`FileProvider` 和 `RequestPath` 属性是最常用的。`FileProvider` 属性用于为静态内容选择不同的位置，而 `RequestPath` 属性用于指定表示静态内容请求的 URL 前缀。清单 15-31 使用这两个属性来配置静态文件中间件。

> **提示：** 还有一个版本的 `UseStaticFiles` 方法接受单个字符串参数，该参数用于设置 `RequestPath` 配置属性。这是一种无需创建选项对象即可添加对 URL 支持的便捷方式。

```csharp
using Platform;
using Microsoft.AspNetCore.HttpLogging;
using Microsoft.Extensions.FileProviders;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpLogging(opts => {
    opts.LoggingFields = HttpLoggingFields.RequestMethod
    | HttpLoggingFields.RequestPath | HttpLoggingFields.ResponseStatusCode;
});

var app = builder.Build();

app.UseHttpLogging();
app.UseStaticFiles();

var env = app.Environment;
app.UseStaticFiles(new StaticFileOptions {
    FileProvider = new
    PhysicalFileProvider($"{env.ContentRootPath}/staticfiles"),
    RequestPath = "/files"
});

app.MapGet("population/{city?}", Population.Endpoint);

app.Run();
```

# 排版后的内容

可以在管道中添加多个中间件组件实例，每个实例处理 URL 与文件位置之间的独立映射。在清单中，第二个静态文件中间件实例被添加到请求管道中，以便对以 `/files` 开头的 URL 的请求，将使用名为 `staticfiles` 的文件夹中的文件进行处理。从该文件夹读取文件是通过 `PhysicalFileProvider` 类的实例完成的，该类负责读取磁盘文件。`PhysicalFileProvider` 类需要一个绝对路径才能工作，我基于 `IWebHostEnvironment` 接口定义的 `ContentRootPath` 属性值来设置该路径，该接口与用于确定应用程序是在 `Development` 环境还是 `Production` 环境中运行的接口相同。

为了给新的中间件组件提供内容，请创建 `Platform/staticfiles` 文件夹，并向其中添加一个名为 `hello.html` 的 HTML 文件，其内容如清单 15-32 所示。

```
Static Content

This is additional static content
```

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/files/hello.html` URL。对以 `/files` 开头且对应于 `staticfiles` 文件夹中文件的 URL 的请求，将由新的中间件处理，如图 15-11 所示。

![图 15-11 配置静态文件中间件](img/338050_9_En_15_Fig11_HTML.jpg)

## 使用客户端包

大多数 Web 应用程序依赖客户端包来支持其生成的内容，使用 CSS 框架来设计内容样式，或使用 JavaScript 包在浏览器中创建丰富的功能。微软提供了库管理器工具（称为 LibMan），用于下载和管理客户端包。

### 为客户端包准备项目

使用命令提示符运行清单 15-33 中所示的命令，这些命令将移除任何现有的 LibMan 包，并安装本章所需的版本作为全局 .NET Core 工具。

```
dotnet tool uninstall --global Microsoft.Web.LibraryManager.Cli

dotnet tool install --global Microsoft.Web.LibraryManager.Cli --version 2.1.113
```

下一步是创建 LibMan 配置文件，该文件指定用于获取客户端包的存储库以及包将下载到的目录。打开 PowerShell 命令提示符，并在 `Platform` 文件夹中运行清单 15-34 中所示的命令。

```
libman init -p cdnjs
```

`-p` 参数指定获取包的提供程序。我使用了 `cdnjs`，它选择 `cdnjs.com`。另一个选项是 `unpkg`，它选择 `unpkg.com`。如果您之前没有使用包存储库的经验，那么您应该从 `cdnjs` 选项开始。

清单 15-34 中的命令在 `Platform` 文件夹中创建一个名为 `libman.json` 的文件；该文件包含以下设置：

```
...

{

"version": "1.0",

"defaultProvider": "cdnjs",

"libraries": []

}

...
```

如果您使用的是 Visual Studio，可以通过选择“项目”➤“管理客户端库”来直接创建和编辑 `libman.json` 文件。

### 安装客户端包

如果您使用的是 Visual Studio，可以通过在解决方案资源管理器中右键单击 Platform 项目项，然后从弹出菜单中选择“添加”➤“客户端库”来安装客户端包。Visual Studio 将提供一个简单的用户界面，允许在存储库中定位包并将其安装到项目中。当您在“库”文本字段中键入时，存储库将查询名称匹配的包。在文本字段中输入 `bootstrap@5.1.3`，将选择流行的 Bootstrap CSS 框架，如图 15-12 所示。

![图 15-12 在 Visual Studio 中选择客户端包](img/338050_9_En_15_Fig12_HTML.jpg)

名称中 `@` 字符后面的部分指定包版本，本章需要版本 5.1.3。单击“安装”按钮下载并安装 Bootstrap 包。

也可以从命令行安装包。如果您使用的是 Visual Studio Code（或者像我一样更喜欢命令行），则在 `Platform` 文件夹中运行清单 15-35 中所示的命令来安装 Bootstrap 包。

```
libman install bootstrap@5.1.3 -d wwwroot/lib/bootstrap
```

所需版本通过 `@` 字符与包名分隔，`-d` 参数用于指定包的安装位置。`wwwroot/lib` 文件夹是在 ASP.NET Core 项目中安装客户端包的常规位置。

### 使用客户端包

安装客户端包后，其文件可以通过 `script` 或 `link` HTML 元素引用，或者通过使用后续章节中描述的高级 ASP.NET Core 功能提供的特性来引用。

为简单起见，在本章中，清单 15-36 向本节前面创建的静态 HTML 文件添加了一个 `link` 元素。

```
Static Content

This is static content
```

重启 ASP.NET Core 并请求 `http://localhost:5000/static.html`。当浏览器接收并处理 `static.html` 文件的内容时，它将遇到 `link` 元素，并向 ASP.NET Core 运行时发送一个针对 `/lib/bootstrap/css/bootstrap.min.css` URL 的 HTTP 请求。在清单 15-30 中添加的原始静态文件中间件组件将接收此请求，确定它对应于 `wwwroot` 文件夹中的一个文件，并返回其内容，从而为浏览器提供 Bootstrap CSS 样式表。Bootstrap 样式通过分配给 `h3` 元素的类来应用，产生如图 15-13 所示的结果。

![图 15-13 使用客户端包](img/338050_9_En_15_Fig13_HTML.jpg)

## 总结

在本章中，我描述了 ASP.NET Core 为 Web 应用程序提供的一些最重要和最有用的功能。我向您展示了如何配置 ASP.NET Core 应用程序，如何生成和管理日志消息，以及如何提供静态内容，包括客户端包的内容。在下一章中，我将继续描述 ASP.NET Core 平台功能。

## 16. 使用平台功能，第二部分

在本章中，我将继续描述 ASP.NET Core 平台提供的基本功能。我将解释如何使用 Cookie 以及如何管理用户对跟踪 Cookie 的同意。我将描述会话如何提供比基本 Cookie 更强大的替代方案，如何使用和强制 HTTPS 请求，如何处理错误，以及如何基于 `Host` 标头过滤请求。表 16-1 总结了本章内容。

表 16-1 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 使用 Cookie | 利用上下文对象来读写 Cookie。 | 1–3 |
| 管理 Cookie 同意 | 使用同意中间件。 | 4–6 |
| 跨请求存储数据 | 使用会话。 | 7, 8 |
| 保护 HTTP 请求 | 使用 HTTPS 中间件。 | 9–13 |
| 处理错误 | 使用错误和状态码中间件。 | 14–19 |
| 使用主机头限制请求 | 设置 `AllowedHosts` 配置项。 | 20 |

### 本章准备

在本章中，我继续使用第 15 章的 Platform 项目。为准备本章，请将 `Program.cs` 文件的内容替换为清单 16-1 中的内容，该操作移除了上一章中的中间件和服务。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

## 使用 Cookie

Cookie 是添加到响应中的少量文本，浏览器会在后续请求中包含它们。Cookie 对于 Web 应用程序非常重要，因为它们允许开发跨越一系列 HTTP 请求的功能，每个请求都可以通过浏览器发送给服务器的 Cookie 来识别。

ASP.NET Core 通过提供给中间件组件的 `HttpRequest` 和 `HttpResponse` 对象来支持 Cookie 操作。为了演示，清单 16-3 更改了示例应用程序中的路由配置，添加了实现计数器的端点。

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("/cookie", async context => {

int counter1 =

int.Parse(context.Request.Cookies["counter1"] ?? "0") + 1;

context.Response.Cookies.Append("counter1", counter1.ToString(),

new CookieOptions {

MaxAge = TimeSpan.FromMinutes(30)

});

int counter2 =

int.Parse(context.Request.Cookies["counter2"] ?? "0") + 1;

context.Response.Cookies.Append("counter2", counter2.ToString(),

new CookieOptions {

MaxAge = TimeSpan.FromMinutes(30)

});

await context.Response

.WriteAsync($"Counter1: {counter1}, Counter2: {counter2}");

});

app.MapGet("clear", context => {

context.Response.Cookies.Delete("counter1");

context.Response.Cookies.Delete("counter2");

context.Response.Redirect("/");

return Task.CompletedTask;

});

app.MapFallback(async context =>

await context.Response.WriteAsync("Hello World!"));

app.Run();
```

清单 16-3 在 Platform 文件夹的 `Program.cs` 文件中使用 Cookie

新的端点依赖于名为 `counter1` 和 `counter2` 的 Cookie。当请求 `/cookie` URL 时，中间件会查找这些 Cookie 并将其值解析为 `int`。如果没有 Cookie，则使用回退值零。

```csharp
...

int counter1 = int.Parse(context.Request.Cookies["counter1"] ?? "0") + 1;

...
```

通过 `HttpRequest.Cookies` 属性访问 Cookie，其中 Cookie 的名称用作键。从 Cookie 中检索到的值会递增，并用于在响应中设置 Cookie，如下所示：

```csharp
...

context.Response.Cookies.Append("counter1", counter1.ToString(),

new CookieOptions {

MaxAge = TimeSpan.FromMinutes(30)

});

...
```

通过 `HttpResponse.Cookies` 属性设置 Cookie，`Append` 方法在响应中创建或替换一个 Cookie。`Append` 方法的参数是 Cookie 的名称、其值以及一个用于配置 Cookie 的 `CookieOptions` 对象。`CookieOptions` 类定义了表 16-2 中描述的属性，每个属性对应一个 Cookie 字段。

**表 16-2** `CookieOptions` 属性

| 名称 | 描述 |
| --- | --- |
| `Domain` | 此属性指定浏览器将向其发送 Cookie 的主机。默认情况下，Cookie 仅发送给创建它的主机。 |
| `Expires` | 此属性设置 Cookie 的过期时间。 |
| `HttpOnly` | 当为 `true` 时，此属性告诉浏览器不要将 Cookie 包含在 JavaScript 代码发起的请求中。 |
| `IsEssential` | 此属性用于指示 Cookie 是否为必需的，如“管理 Cookie 同意”部分所述。 |
| `MaxAge` | 此属性指定 Cookie 过期前的秒数。较旧的浏览器不支持带有此设置的 Cookie。 |
| `Path` | 此属性用于设置一个 URL 路径，浏览器在发送 Cookie 之前，请求中必须包含该路径。 |
| `SameSite` | 此属性用于指定是否应在跨站点请求中包含 Cookie。其值为 `Lax`、`Strict` 和 `None`（默认值）。 |
| `Secure` | 当为 `true` 时，此属性告诉浏览器仅通过 HTTPS 发送 Cookie。 |

**注意**

Cookie 在响应头中发送，这意味着只能在写入响应正文之前设置 Cookie，之后对 Cookie 的任何更改都将被忽略。

清单 16-3 中设置的唯一 Cookie 选项是 `MaxAge`，它告诉浏览器 Cookie 在 30 分钟后过期。清单 16-3 中的中间件在请求 `/clear` URL 时删除这些 Cookie，这是通过 `HttpResponse.Cookies.Delete` 方法完成的，之后浏览器会被重定向到 `/` URL。

```csharp
...

app.MapGet("clear", context => {

context.Response.Cookies.Delete("counter1");

context.Response.Cookies.Delete("counter2");

context.Response.Redirect("/");

return Task.CompletedTask;

});

...
```

重启 ASP.NET Core 并导航到 `http://localhost:5000/cookie`。响应将包含 Cookie，这些 Cookie 会包含在后续请求中，并且每次重新加载浏览器时计数器都会递增，如图 16-2 所示。请求 `http://localhost:5000/clear` 将删除这些 Cookie，计数器将被重置。

![img/338050_9_En_16_Fig2_HTML.jpg](img/338050_9_En_16_Fig2_HTML.jpg)

图 16-2 使用 Cookie

## 启用 Cookie 同意检查

欧盟通用数据保护条例 (GDPR) 要求在使用非必要 Cookie 之前必须获得用户同意。ASP.NET Core 提供了获取同意以及在未获得同意时阻止向浏览器发送非必要 Cookie 的支持。使用选项模式为 Cookie 创建策略，该策略由中间件组件应用，如清单 16-4 所示。

**警告**

Cookie 同意只是 GDPR 的一部分。有关该法规的详细概述，请参阅 [`https://en.wikipedia.org/wiki/General_Data_Protection_Regulation`](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation)。

```csharp
var builder = WebApplication.CreateBuilder(args);
```

# 管理 Cookie 同意

## 清单 16-4：在 Platform 文件夹的 Program.cs 文件中启用 Cookie 同意

```csharp
builder.Services.Configure(opts => {
    opts.CheckConsentNeeded = context => true;
});

var app = builder.Build();

app.UseCookiePolicy();

app.MapGet("/cookie", async context => {
    int counter1 =
        int.Parse(context.Request.Cookies["counter1"] ?? "0") + 1;
    context.Response.Cookies.Append("counter1", counter1.ToString(),
        new CookieOptions {
            MaxAge = TimeSpan.FromMinutes(30),
            IsEssential = true
        });

    int counter2 =
        int.Parse(context.Request.Cookies["counter2"] ?? "0") + 1;
    context.Response.Cookies.Append("counter2", counter2.ToString(),
        new CookieOptions {
            MaxAge = TimeSpan.FromMinutes(30)
        });

    await context.Response
        .WriteAsync($"Counter1: {counter1}, Counter2: {counter2}");
});

app.MapGet("clear", context => {
    context.Response.Cookies.Delete("counter1");
    context.Response.Cookies.Delete("counter2");
    context.Response.Redirect("/");
    return Task.CompletedTask;
});

app.MapFallback(async context =>
    await context.Response.WriteAsync("Hello World!"));

app.Run();
```

选项模式用于配置 `CookiePolicyOptions` 对象，该对象使用表 16-3 中描述的属性设置应用程序中 Cookie 的总体策略。

## 表 16-3 CookiePolicyOptions 属性

| 名称 | 描述 |
| --- | --- |
| `CheckConsentNeeded` | 此属性被赋予一个函数，该函数接收一个 `HttpContext` 对象，如果该请求需要 Cookie 同意，则返回 `true`。每个请求都会调用此函数，默认函数始终返回 `false`。 |
| `ConsentCookie` | 此属性返回一个对象，用于配置发送到浏览器以记录用户 Cookie 同意的 Cookie。 |
| `HttpOnly` | 此属性设置 `HttpOnly` 属性的默认值，如表 16-2 所述。 |
| `MinimumSameSitePolicy` | 此属性设置 `SameSite` 属性的最低安全级别，如表 16-2 所述。 |
| `Secure` | 此属性设置 `Secure` 属性的默认值，如表 16-2 所述。 |

为了启用同意检查，我为 `CheckConsentNeeded` 属性分配了一个新函数，该函数始终返回 `true`。ASP.NET Core 接收的每个请求都会调用此函数，这意味着可以定义复杂的规则来选择需要同意的请求。对于此应用程序，我采取了最谨慎的方法，要求所有请求都获得同意。

使用 `UseCookiePolicy` 方法将强制执行 Cookie 策略的中间件添加到请求管道中。结果是，只有 `IsEssential` 属性为 `true` 的 Cookie 才会被添加到响应中。清单 16-4 仅在 `cookie1` 上设置了 `IsEssential` 属性，您可以通过重启 ASP.NET Core，请求 `http://localhost:5000/cookie` 并重新加载浏览器来查看效果。只有标记为必要的 Cookie 对应的计数器会更新，如图 16-3 所示。

![图 16-3](img/338050_9_En_16_Fig3_HTML.jpg)

*图 16-3 使用 Cookie 同意*

除非用户已给予同意，否则只允许使用对 Web 应用程序核心功能至关重要的 Cookie。同意通过一个*请求功能*进行管理，该功能为中间件组件提供了访问 ASP.NET Core 如何处理请求和响应的实现细节的途径。功能通过 `HttpRequest.Features` 属性访问，每个功能由一个接口表示，其属性和方法处理底层请求处理的一个方面。

功能处理很少需要更改的请求处理方面，例如响应的结构。例外情况是 Cookie 同意的管理，它通过 `ITrackingConsentFeature` 接口进行处理，该接口定义了表 16-4 中描述的方法和属性。

## 表 16-4 ITrackingConsentFeature 成员

| 名称 | 描述 |
| --- | --- |
| `CanTrack` | 如果可以将非必要 Cookie 添加到当前请求中（无论是由于用户已给予同意还是不需要同意），此属性返回 `true`。 |
| `CreateConsentCookie()` | 此方法返回一个 Cookie，JavaScript 客户端可以使用该 Cookie 来表示同意。 |
| `GrantConsent()` | 调用此方法会向响应中添加一个 Cookie，以授予对非必要 Cookie 的同意。 |
| `HasConsent` | 如果用户已授予对非必要 Cookie 的同意，此属性返回 `true`。 |
| `IsConsentNeeded` | 如果当前请求需要同意非必要 Cookie，此属性返回 `true`。 |
| `WithdrawConsent()` | 此方法删除同意 Cookie。 |

为了处理同意，在 `Platform` 文件夹中添加一个名为 `ConsentMiddleware.cs` 的类文件，并添加清单 16-5 中所示的代码。管理 Cookie 同意可以使用 lambda 表达式完成，但在此示例中，我使用了一个类来保持 `Configure` 方法的整洁。

```csharp
using Microsoft.AspNetCore.Http.Features;

namespace Platform {
    public class ConsentMiddleware {
        private RequestDelegate next;

        public ConsentMiddleware(RequestDelegate nextDelgate) {
            next = nextDelgate;
        }

        public async Task Invoke(HttpContext context) {
            if (context.Request.Path == "/consent") {
                ITrackingConsentFeature? consentFeature
                    = context.Features.Get<ITrackingConsentFeature>();
                if (consentFeature != null) {
                    if (!consentFeature.HasConsent) {
                        consentFeature.GrantConsent();
                    } else {
                        consentFeature.WithdrawConsent();
                    }
                    await context.Response.WriteAsync(consentFeature.HasConsent
                        ? "Consent Granted \n" : "Consent Withdrawn\n");
                }
            } else {
                await next(context);
            }
        }
    }
}
```

# 使用会话

上一节的示例使用 Cookie 存储应用程序的状态数据，为中间件组件提供了所需的数据。这种方法的问题在于 Cookie 的内容存储在客户端，可能被篡改并用于改变应用程序的行为。

更好的方法是使用 ASP.NET Core 的会话功能。会话中间件会在响应中添加一个 Cookie，用于标识相关请求，并与存储在服务器端的数据相关联。当收到包含会话 Cookie 的请求时，会话中间件组件会检索与该会话关联的服务器端数据，并通过 `HttpContext` 对象将其提供给其他中间件组件。使用会话意味着应用程序的数据保留在服务器端，只有会话标识符被发送到浏览器。

## 配置会话服务与中间件

设置会话需要配置服务，并在请求管道中添加中间件组件。清单 16-7 在 `Program.cs` 文件中添加了语句，为示例应用程序设置会话，并移除了上一节的终结点。

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDistributedMemoryCache();

builder.Services.AddSession(opts => {
    opts.IdleTimeout = TimeSpan.FromMinutes(30);
    opts.Cookie.IsEssential = true;
});

var app = builder.Build();

app.UseSession();
app.UseMiddleware();
app.MapFallback(async context =>
    await context.Response.WriteAsync("Hello World!"));

app.Run();
```

*清单 16-7 在 Platform 文件夹的 `Program.cs` 文件中配置会话*

使用会话时，必须决定如何存储关联数据。ASP.NET Core 提供了三种会话数据存储选项，每种都有对应的服务注册方法，如表 16-5 所述。

**表 16-5 会话存储方法**

| 名称 | 描述 |
| --- | --- |
| `AddDistributedMemoryCache` | 此方法设置一个内存缓存。尽管名称如此，该缓存并非分布式，仅负责为创建它的 ASP.NET Core 运行时实例存储数据。 |
| `AddDistributedSqlServerCache` | 此方法设置一个将数据存储在 SQL Server 中的缓存，安装 `Microsoft.Extensions.Caching.SqlServer` 包后即可使用。该缓存将在第 17 章中使用。 |
| `AddStackExchangeRedisCache` | 此方法设置一个 Redis 缓存，安装 `Microsoft.Extensions.Caching.Redis` 包后即可使用。 |

缓存将在第 17 章中详细描述，但本章我使用了内存缓存：

```csharp
...
builder.Services.AddDistributedMemoryCache();
...
```

尽管名称如此，`AddDistributedMemoryCache` 方法创建的缓存服务并非分布式，仅为单个 ASP.NET Core 运行时实例存储会话数据。如果通过部署多个运行时实例来扩展应用程序，则应使用其他缓存，例如第 17 章中演示的 SQL Server 缓存。

下一步是使用选项模式配置会话中间件，如下所示：

```csharp
...
builder.Services.AddSession(opts => {
    opts.IdleTimeout = TimeSpan.FromMinutes(30);
    opts.Cookie.IsEssential = true;
});
...
```

表 16-6 显示了会话的选项类为 `SessionOptions`，并描述了其定义的关键属性。

**表 16-6 `SessionOptions` 类定义的属性**

| 名称 | 描述 |
| --- | --- |
| `Cookie` | 此属性用于配置会话 Cookie。 |
| `IdleTimeout` | 此属性用于配置会话过期的时间间隔。 |

`Cookie` 属性返回一个可用于配置会话 cookie 的对象。表 16-7 描述了用于会话数据的最有用的 cookie 配置属性。

**表 16-7 Cookie 配置属性**

| 名称 | 描述 |
| --- | --- |
| `HttpOnly` | 此属性指定浏览器是否会阻止 cookie 被 JavaScript 代码发出的 HTTP 请求包含。对于使用 JavaScript 应用程序且其请求应包含在会话中的项目，此属性应设置为 `true`。默认值为 `true`。 |
| `IsEssential` | 此属性指定 cookie 是否是应用程序运行所必需的，并且即使用户指定不希望应用程序使用 cookie，也应使用该 cookie。默认值为 `false`。更多详情请参阅“管理 Cookie 同意”部分。 |
| `SecurityPolicy` | 此属性使用 `CookieSecurePolicy` 枚举中的值设置 cookie 的安全策略。这些值为 `Always`（将 cookie 限制为仅 HTTPS 请求）、`SameAsRequest`（如果原始请求是使用 HTTPS 发出的，则将 cookie 限制为 HTTPS）和 `None`（允许 cookie 在 HTTP 和 HTTPS 请求上使用）。默认值为 `None`。 |

清单 16-7 中设置的选项允许会话 cookie 包含在由 JavaScript 发起的请求中，并将 cookie 标记为必需，以便即使用户表达了不使用 cookie 的偏好，也会使用该 cookie（有关必需 cookie 的更多详情，请参阅“管理 Cookie 同意”部分）。`IdleTimeout` 选项已设置，以便如果在 30 分钟内未收到包含会话 cookie 的请求，会话将过期。

**注意**

默认情况下，会话 cookie 未被标记为必需，这在使用 cookie 同意时可能会导致问题。清单 16-7 将 `IsEssential` 属性设置为 `true`，以确保会话始终正常工作。如果您发现会话未按预期工作，则这很可能是原因，您必须将 `IsEssential` 设置为 `true`，或者调整您的应用程序以处理那些不授予同意且不接受会话 cookie 的用户。

最后一步是将会话中间件组件添加到请求管道中，这是通过 `UseSession` 方法完成的。当中间件处理包含会话 cookie 的请求时，它会从缓存中检索会话数据，并通过 `HttpContext` 对象使其可用，然后将请求沿请求管道传递并提供给其他中间件组件。当请求到达时没有会话 cookie，则会启动一个新会话，并将一个 cookie 添加到响应中，以便后续请求可以被识别为会话的一部分。

## 使用会话数据

会话中间件通过 `HttpContext` 对象的 `Session` 属性提供对与请求关联的会话详细信息的访问。`Session` 属性返回一个实现 `ISession` 接口的对象，该接口提供了表 16-8 中所示的用于访问会话数据的方法。

**表 16-8 有用的 `ISession` 方法和扩展方法**

| 名称 | 描述 |
| --- | --- |
| `Clear()` | 此方法移除会话中的所有数据。 |
| `CommitAsync()` | 此异步方法将更改的会话数据提交到缓存。 |
| `GetString(key)` | 此方法使用指定的键检索字符串值。 |
| `GetInt32(key)` | 此方法使用指定的键检索整数值。 |
| `Id` | 此属性返回会话的唯一标识符。 |
| `IsAvailable` | 当会话数据已加载时，此方法返回 `true`。 |
| `Keys` | 此方法枚举会话数据项的键。 |
| `Remove(key)` | 此方法移除与指定键关联的值。 |
| `SetString(key, val)` | 此方法使用指定的键存储字符串。 |
| `SetInt32(key, val)` | 此方法使用指定的键存储整数。 |

会话数据以键值对的形式存储，其中键是字符串，值是字符串或整数。这种简单的数据结构允许表 16-6 中列出的每个缓存轻松存储会话数据。需要存储更复杂数据的应用程序可以使用序列化，这就是我为 SportsStore 采用的方法。清单 16-8 使用会话数据重新创建计数器示例。

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDistributedMemoryCache();

builder.Services.AddSession(opts => {

opts.IdleTimeout = TimeSpan.FromMinutes(30);

opts.Cookie.IsEssential = true;

});

var app = builder.Build();

app.UseSession();

app.UseMiddleware();

app.MapGet("/session", async context => {

int counter1 = (context.Session.GetInt32("counter1") ?? 0) + 1;

int counter2 = (context.Session.GetInt32("counter2") ?? 0) + 1;

context.Session.SetInt32("counter1", counter1);

context.Session.SetInt32("counter2", counter2);

await context.Session.CommitAsync();

await context.Response

.WriteAsync($"Counter1: {counter1}, Counter2: {counter2}");

});

app.MapFallback(async context =>

await context.Response.WriteAsync("Hello World!"));

app.Run();
```

**清单 16-8 在 Platform 文件夹的 Program.cs 文件中使用会话数据**

`GetInt32` 方法用于读取与键 `counter1` 和 `counter2` 关联的值。如果这是会话中的第一个请求，则不会有可用的值，并且使用 null 合并运算符提供初始值。该值递增，然后使用 `SetInt32` 方法存储，并用于为客户端生成简单结果。`CommitAsync` 方法的使用是可选的，但使用它是一种好习惯，因为如果会话数据无法存储在缓存中，它会抛出异常。默认情况下，如果存在缓存问题，不会报告错误，这可能导致不可预测和令人困惑的行为。

所有对会话数据的更改必须在将响应发送到客户端之前完成，这就是为什么我在清单 16-8 中调用 `Response.WriteAsync` 方法之前读取、更新和存储会话数据的原因。请注意，清单 16-8 中的语句不需要处理会话 cookie、检测过期会话或从缓存加载会话数据。所有这些工作都由会话中间件自动完成，它通过 `HttpContext.Session` 属性呈现结果。这种方法的一个后果是，`HttpContext.Session` 属性在会话中间件处理完请求之前不会填充数据，这意味着您只应在调用 `UseSession` 方法后添加到请求管道的中间件或端点中尝试访问会话数据。

重启 ASP.NET Core 并导航到 `http://localhost:5000/session` URL，您将看到计数器的值。重新加载浏览器，计数器值将递增，如图 16-5 所示。当 ASP.NET Core 停止时，会话和会话数据将丢失，因为我选择了内存缓存。其他存储选项在 ASP.NET Core 运行时之外运行，并在应用程序重启后仍然存在。

![图 16-5 使用会话数据](img/338050_9_En_16_Fig5_HTML.jpg)

图 16-5 使用会话数据

## 使用 HTTPS 连接

用户越来越期望 Web 应用程序使用 HTTPS 连接，即使对于不包含或返回敏感数据的请求也是如此。ASP.NET Core 支持 HTTP 和 HTTPS 连接，并提供可以强制 HTTP 客户端使用 HTTPS 的中间件。

### HTTPS 概述

`HTTPS` 是 HTTP 与传输层安全（`TLS`）或安全套接层（`SSL`）的结合。`TLS` 已取代过时的 `SSL` 协议，但术语 `SSL` 已成为安全网络的代名词，并且在实际使用 `TLS` 时也经常被使用。

如果你对安全性和密码学感兴趣，那么 `HTTPS` 的细节值得探索，[`https://en.wikipedia.org/wiki/HTTPS`](https://en.wikipedia.org/wiki/HTTPS) 是一个很好的起点。

### 启用 HTTPS 连接

`HTTPS` 在 `Properties` 文件夹中的 `launchSettings.json` 文件中启用和配置，如清单 16-9 所示。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "Platform": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000;https://localhost:5500",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

清单 16-9：在 Platform/Properties 文件夹的 `launchSettings.json` 文件中更改 HTTPS 端口

新的 `applicationUrl` 设置设置了应用程序将响应的 URL，通过向配置设置添加 HTTPS URL 来启用 `HTTPS`。请注意，URL 之间用分号分隔，并且不允许有空格。

.NET Core 运行时包含一个用于 `HTTPS` 请求的测试证书。在 `Platform` 文件夹中运行清单 16-10 中所示的命令，以重新生成并信任该测试证书。

```
dotnet dev-certs https –clean
dotnet dev-certs https --trust
```

清单 16-10：重新生成开发证书

在提示中选择“是”以删除已受信任的现有证书，并选择“是”以信任新证书，如图 16-6 所示。

![图 16-6](img/338050_9_En_16_Fig6_HTML.jpg)

图 16-6：重新生成 HTTPS 证书

### 检测 HTTPS 请求

使用 `HTTPS` 发出的请求可以通过 `HttpRequest.IsHttps` 属性进行检测。在清单 16-11 中，我在回退响应中添加了一条消息，报告请求是否使用 `HTTPS` 发出。

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(opts => {
    opts.IdleTimeout = TimeSpan.FromMinutes(30);
    opts.Cookie.IsEssential = true;
});
var app = builder.Build();
app.UseSession();
app.UseMiddleware();
app.MapGet("/session", async context => {
    int counter1 = (context.Session.GetInt32("counter1") ?? 0) + 1;
    int counter2 = (context.Session.GetInt32("counter2") ?? 0) + 1;
    context.Session.SetInt32("counter1", counter1);
    context.Session.SetInt32("counter2", counter2);
    await context.Session.CommitAsync();
    await context.Response
        .WriteAsync($"Counter1: {counter1}, Counter2: {counter2}");
});
app.MapFallback(async context => {
    await context.Response
        .WriteAsync($"HTTPS Request: {context.Request.IsHttps} \n");
    await context.Response.WriteAsync("Hello World!");
});
app.Run();
```

清单 16-11：在 Platform 文件夹的 Program.cs 文件中检测 HTTPS

要测试 `HTTPS`，请重启 ASP.NET Core 并导航到 `http://localhost:5000`。这是一个常规的 HTTP 请求，将产生如图 16-7 左侧所示的结果。接下来，导航到 `https://localhost:5500`，密切注意 URL 方案，它是 `https` 而不是 `http`，这与之前的示例不同。新的中间件将检测 `HTTPS` 连接并产生如图 16-7 右侧所示的输出。

![图 16-7](img/338050_9_En_16_Fig7_HTML.jpg)

图 16-7：检测 HTTPS 请求

### 强制 HTTPS 请求

ASP.NET Core 提供了一个中间件组件，通过为通过 HTTP 到达的请求发送重定向响应来强制使用 `HTTPS`。清单 16-12 将此中间件添加到请求管道中。

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(opts => {
```

## 配置 HTTPS 重定向

可以使用选项模式通过调用 `AddHttpsRedirection` 方法来配置 `HTTPS` 重定向中间件，如下所示：

```csharp
builder.Services.AddHttpsRedirection(opts => {
    opts.RedirectStatusCode = StatusCodes.Status307TemporaryRedirect;
    opts.HttpsPort = 443;
});
```

此片段中仅显示了两个配置选项，它们设置了重定向响应中使用的状态码，以及客户端重定向到的端口，覆盖了从配置文件中加载的值。在部署应用程序时，指定 `HTTPS` 端口可能很有用，但在更改重定向状态码时应小心。

重启 ASP.NET Core 并请求 `http://localhost:5000`，这是应用程序的 HTTP URL。`HTTPS` 重定向中间件将拦截请求并将浏览器重定向到 `HTTPS` URL，如图 16-8 所示。

![图 16-8](img/338050_9_En_16_Fig8_HTML.jpg)
*图 16-8：强制 HTTPS 请求*

> **提示**：现代浏览器通常会隐藏 URL 方案，这就是为什么你应该注意显示的端口号。为了在图中显示 URL 方案，我不得不点击 URL 栏，以便浏览器显示完整的 URL。

## 启用 HTTP 严格传输安全

`HTTPS` 重定向的一个限制是，用户可以在被重定向到安全连接之前使用 HTTP 发出初始请求，这带来了安全风险。

HTTP 严格传输安全（`HSTS`）协议旨在帮助减轻此风险，其工作原理是在响应中包含一个标头，告诉浏览器在向 Web 应用程序的主机发送请求时仅使用 `HTTPS`。在收到 `HSTS` 标头后，支持 `HSTS` 的浏览器将使用 `HTTPS` 向应用程序发送请求，即使用户指定了 HTTP URL。清单 16-13 显示了将 `HSTS` 中间件添加到请求管道的过程。

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(opts => {
    opts.IdleTimeout = TimeSpan.FromMinutes(30);
    opts.Cookie.IsEssential = true;
});
builder.Services.AddHsts(opts => {
    opts.MaxAge = TimeSpan.FromDays(1);
    opts.IncludeSubDomains = true;
});
var app = builder.Build();
if (app.Environment.IsProduction()) {
    app.UseHsts();
}
app.UseHttpsRedirection();
app.UseSession();
app.UseMiddleware();
app.MapGet("/session", async context => {
    int counter1 = (context.Session.GetInt32("counter1") ?? 0) + 1;
    int counter2 = (context.Session.GetInt32("counter2") ?? 0) + 1;
    context.Session.SetInt32("counter1", counter1);
    context.Session.SetInt32("counter2", counter2);
    await context.Session.CommitAsync();
    await context.Response
        .WriteAsync($"Counter1: {counter1}, Counter2: {counter2}");
});
app.MapFallback(async context => {
    await context.Response
        .WriteAsync($"HTTPS Request: {context.Request.IsHttps} \n");
    await context.Response.WriteAsync("Hello World!");
});
app.Run();
```
清单 16-13 在 Platform 文件夹的 `Program.cs` 文件中启用 HSTS

该中间件通过 `UseHsts` 方法添加到请求管道中。HSTS 中间件可以使用 `AddHsts` 方法进行配置，其属性如表 16-9 所述。

### 表 16-9 HSTS 配置属性

| 名称 | 描述 |
| --- | --- |
| `ExcludeHosts` | 此属性返回一个 `List<string>`，其中包含中间件不会向其发送 HSTS 标头的主机。默认值排除 `localhost` 以及 IP 版本 4 和版本 6 的回环地址。 |
| `IncludeSubDomains` | 当为 `true` 时，浏览器会将 HSTS 设置应用于子域。默认值为 `false`。 |
| `MaxAge` | 此属性指定浏览器应仅发出 HTTPS 请求的时间段。默认值为 30 天。 |
| `Preload` | 对于属于 HSTS 预加载方案的域，此属性设置为 `true`。这些域被硬编码到浏览器中，从而避免了初始的不安全请求，并确保仅使用 HTTPS。更多详情请参见 `hstspreload.org`。 |

HSTS 在开发期间被禁用，仅在生产环境中启用，这就是为什么 `UseHsts` 方法仅针对该环境调用的原因。

```csharp
if (app.Environment.IsProduction()) {
    app.UseHsts();
}
```

# 使用 HSTS 时必须小心，因为很容易造成客户端无法访问应用程序的情况，尤其是在 HTTP 和 HTTPS 使用非标准端口时。例如，如果示例应用程序部署到名为 `myhost` 的服务器上，并且用户请求 `http://myhost:5000`，浏览器将被重定向到 `https://myhost:5500` 并收到 HSTS 标头，应用程序将按预期工作。但是，下次用户请求 `http://myhost:5000` 时，他们将收到一个错误，提示无法建立安全连接。

出现此问题是因为某些浏览器对 HSTS 采取了过于简单化的方法，并假设 HTTP 请求在端口 80 上处理，HTTPS 请求在端口 443 上处理。当用户请求 `http://myhost:5000` 时，浏览器会检查其 HSTS 数据，发现之前收到过针对 `myhost` 的 HSTS 标头。浏览器不会使用用户输入的 HTTP URL，而是向 `https://myhost:5000` 发送请求。ASP.NET Core 不会在其用于 HTTP 的端口上处理 HTTPS，因此请求失败。浏览器不会记住或理解它之前收到的针对端口 5001 的重定向。

当端口 80 用于 HTTP 且端口 443 用于 HTTPS 时，这不是问题。URL `http://myhost` 等同于 `http://myhost:80`，而 `https://myhost` 等同于 `https://myhost:443`，这意味着更改方案会定位到正确的端口。

一旦浏览器收到 HSTS 标头，它将在标头的 `MaxAge` 属性持续时间内继续遵守该标头。首次部署应用程序时，最好将 HSTS 的 `MaxAge` 属性设置为相对较短的持续时间，直到您确信 HTTPS 基础设施正常工作，这就是为什么我在清单 16-13 中将 `MaxAge` 设置为一天的原因。一旦您确定客户端不需要发出 HTTP 请求，就可以增加 `MaxAge` 属性。通常使用一年的 `MaxAge` 值。

**提示：** 如果您正在使用 Google Chrome 测试 HSTS，可以通过导航到 `chrome://net-internals/#hsts` 来检查和编辑应用了 HSTS 的域列表。

## 处理异常和错误

创建请求管道时，`WebApplicationBuilder` 类使用开发环境来启用中间件，该中间件通过生成对开发人员有帮助的 HTTP 响应来处理异常。以下是来自 `WebApplicationBuilder` 类的代码片段：

```csharp
if (context.HostingEnvironment.IsDevelopment()) {
    app.UseDeveloperExceptionPage();
}
```

`UseDeveloperExceptionPage` 方法添加了中间件组件，该组件拦截异常并呈现更有用的响应。为了演示异常的处理方式，清单 16-14 将早期示例中使用的中间件和端点替换为一个故意抛出异常的新组件。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.Run(context => {
    throw new Exception("Something has gone wrong");
});
app.Run();
```

清单 16-14 在 `Platform` 文件夹的 `Program.cs` 文件中添加中间件组件

重启 ASP.NET Core 并导航到 `http://localhost:5000` 以查看中间件组件生成的响应，如图 16-9 所示。该页面显示堆栈跟踪和请求的详细信息，包括其包含的标头和 cookie 的详细信息。

![图 16-9](img/338050_9_En_16_Fig9_HTML.jpg)

图 16-9 开发人员异常页面

### 返回 HTML 错误响应

当开发人员异常中间件被禁用时（就像应用程序在生产环境中一样），ASP.NET Core 会通过发送仅包含错误代码的响应来处理未处理的异常。清单 16-15 将环境更改为生产环境。

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "Platform": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000;https://localhost:5500",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Production"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

清单 16-15：在 `Platform/Properties` 文件夹的 `launchSettings.json` 文件中更改环境

使用 `dotnet run` 命令启动 ASP.NET Core，并导航至 `http://localhost:5000`。你看到的响应将取决于浏览器，因为 ASP.NET Core 仅向浏览器提供了包含状态码 500 的响应，没有任何要显示的内容。图 16-10 展示了 Google Chrome 如何处理此情况。

![图 16-10](img/338050_9_En_16_Fig10_HTML.jpg)

图 16-10：返回错误响应

作为仅返回状态码的替代方案，ASP.NET Core 提供了一种中间件，它可以拦截未处理的异常，并向浏览器发送重定向，从而显示比原始状态码更友好的响应。异常重定向中间件通过 `UseExceptionHandler` 方法添加，如清单 16-16 所示。

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
if (!app.Environment.IsDevelopment()) {
    app.UseExceptionHandler("/error.html");
    app.UseStaticFiles();
}
app.Run(context => {
    throw new Exception("Something has gone wrong");
});
app.Run();
```

清单 16-16：在 `Platform` 文件夹的 `Program.cs` 文件中返回 HTML 错误响应

当抛出异常时，异常处理中间件将拦截响应，并将浏览器重定向到作为参数传递给 `UseExceptionHandler` 方法的 URL。在此示例中，重定向指向一个将由静态文件处理的 URL，因此管道中也添加了 `UseStaticFiles` 中间件。

要添加浏览器将接收的文件，请在 `wwwroot` 文件夹中创建一个名为 `error.html` 的 HTML 文件，并添加清单 16-17 所示的内容。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Error</title>
</head>
<body>
    <h1>Something went wrong...</h1>
    <p>You can go back to the <a href="/">homepage</a> and try again</p>
</body>
</html>
```

*清单 16-17：`Platform/wwwroot` 文件夹中 `error.html` 文件的内容*

重新启动 ASP.NET Core 并导航至 `http://localhost:5000`，以查看新中间件的效果。浏览器将收到 `/error.html` URL 的内容，而不是原始状态码，如图 16-11 所示。

![图 16-11](img/338050_9_En_16_Fig11_HTML.jpg)
*图 16-11：显示 HTML 错误*

`UseExceptionHandler` 方法有多个版本，允许组合更复杂的响应，但我的建议是尽可能保持错误处理的简单性，因为你无法预料应用程序可能遇到的所有问题，并且在尝试处理触发处理程序的异常时，可能会遇到另一个异常，从而导致令人困惑的响应或根本没有响应。

## 丰富状态码响应

并非所有错误响应都是由未捕获的异常引起的。某些请求可能因软件缺陷以外的原因而无法处理，例如请求不支持的 URL 或需要身份验证的 URL。对于这类问题，将客户端重定向到不同的 URL 可能会带来问题，因为某些客户端依赖错误代码来检测问题。在后续章节中，当我展示如何创建和使用 RESTful Web 应用程序时，你将看到此类示例。

ASP.NET Core 提供了一种中间件，可以在无需重定向的情况下，为错误响应添加用户友好的内容。这既保留了错误状态码，又提供了人类可读的消息，帮助用户理解问题。

最简单的方法是定义一个字符串作为响应的正文。这比简单地指向一个文件更麻烦，但是一种更可靠的技术，并且通常来说，在处理错误时，简单可靠的技术更可取。要为示例项目创建字符串响应，请在 `Platform` 文件夹中添加一个名为 `ResponseStrings.cs` 的类文件，代码如清单 16-18 所示。

```csharp
namespace Platform {

    public static class Responses {

        public static string DefaultResponse = @"

<!DOCTYPE html>

<html>

<head>

    <title>Error</title>

</head>

<body>

    <h1>Error {0}</h1>

    <p>You can go back to the <a href=""/"">homepage</a> and try again</p>

</body>

</html>

";

    }

}
```

*清单 16-18：`Platform` 文件夹中 `ResponseStrings.cs` 文件的内容*

`Responses` 类定义了一个 `DefaultResponse` 属性，我为其分配了一个包含简单 HTML 文档的多行字符串。其中有一个占位符 `{0}`，在向客户端发送响应时，响应状态码将被插入到该位置。

清单 16-19 将状态码中间件添加到请求管道中，并添加了一个新的中间件组件，该组件将返回 404 状态码，表示请求的 URL 未找到。

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

if (!app.Environment.IsDevelopment()) {

    app.UseExceptionHandler("/error.html");

    app.UseStaticFiles();

}

app.UseStatusCodePages("text/html", Platform.Responses.DefaultResponse);

app.Use(async (context, next) => {

    if (context.Request.Path == "/error") {

        context.Response.StatusCode = StatusCodes.Status404NotFound;

        await Task.CompletedTask;

    } else {

        await next();

    }

});

app.Run(context => {

    throw new Exception("Something has gone wrong");

});

app.Run();
```

*清单 16-19：在 `Platform` 文件夹的 `Program.cs` 文件中添加状态码中间件*

`UseStatusCodePages` 方法将丰富响应的中间件添加到请求管道中。第一个参数是用于响应 `Content-Type` 标头的值，在此示例中为 `text/html`。第二个参数是用作响应正文的字符串，即来自清单 16-18 的 HTML 字符串。自定义中间件组件设置 `HttpResponse.StatusCode` 属性来指定响应的状态码，使用 `StatusCode` 类定义的值。中间件组件需要返回一个 `Task`，因此我使用了 `Task.CompletedTask` 属性，因为该中间件组件没有需要执行的工作。

要查看 404 状态码的处理方式，请重新启动 ASP.NET Core 并请求 `http://localhost:5000/error`。状态码中间件将拦截结果，并将图 16-12 所示的内容添加到响应中。用作 `UseStatusCodePages` 第二个参数的字符串会使用状态码进行插值，以解析占位符。

![图 16-12](img/338050_9_En_16_Fig12_HTML.jpg)
*图 16-12：使用状态码中间件*

状态码中间件仅对 400 到 600 之间的状态码做出响应，并且不会更改已包含内容的响应，这意味着如果在另一个中间件组件开始生成响应后发生错误，你将不会看到图中的响应。状态码中间件不会对未处理的异常做出响应，因为异常会中断请求在管道中的流程，这意味着状态码中间件在响应发送到客户端之前没有机会检查它。因此，`UseStatusCodePages` 方法通常与 `UseExceptionHandler` 或 `UseDeveloperExceptionPage` 方法结合使用。

**注意**

有两种相关的方法：`UseStatusCodePagesWithRedirects` 和 `UseStatusCodePagesWithReExecute`。它们的工作原理是将客户端重定向到不同的 URL，或者通过不同的 URL 在管道中重新执行请求。在这两种情况下，原始状态码都可能丢失。

## 使用主机标头过滤请求

HTTP 规范要求请求包含一个 `Host` 标头，用于指定请求的目标主机名。这使得支持虚拟服务器成为可能，即一台 HTTP 服务器在单个端口上接收请求，并根据请求的主机名进行不同处理。
`Program` 类添加到请求管道的默认中间件集合中包含一个基于 `Host` 标头过滤请求的中间件，因此只有针对已批准主机名列表的请求才会被处理，所有其他请求都会被拒绝。

`Hosts` 标头中间件的默认配置包含在 `appsettings.json` 文件中，如下所示：

```json
...

{

"Logging": {

"LogLevel": {

"Default": "Information",

"Microsoft.AspNetCore": "Warning"

}

},

"AllowedHosts": "*",

"Location": {

"CityName": "Buffalo"

}

}

...

```

`AllowedHosts` 配置属性在项目创建时被添加到 JSON 文件中，其默认值接受所有请求，无论 `Host` 标头的值是什么。你可以通过编辑 JSON 文件来更改配置。也可以使用选项模式更改配置，如清单 16-20 所示。

> **注意**
> 默认情况下，该中间件会被添加到管道中，但如果你需要显式添加该中间件，可以使用 `UseHostFiltering` 方法。

```csharp
using Microsoft.AspNetCore.HostFiltering;

var builder = WebApplication.CreateBuilder(args);

builder.Services.Configure<HostFilteringOptions>(opts => {

    opts.AllowedHosts.Clear();

    opts.AllowedHosts.Add("*.example.com");

});

var app = builder.Build();

if (!app.Environment.IsDevelopment()) {

    app.UseExceptionHandler("/error.html");

    app.UseStaticFiles();

}

app.UseStatusCodePages("text/html", Platform.Responses.DefaultResponse);

app.Use(async (context, next) => {

    if (context.Request.Path == "/error") {
```

context.Response.StatusCode = StatusCodes.Status404NotFound;

await Task.CompletedTask;

} else {

await next();

}

});

app.Run(context => {

throw new Exception("Something has gone wrong");

});

app.Run();

清单 16-20

在 Platform 文件夹的 Program.cs 文件中配置主机标头过滤

```

`HostFilteringOptions` 类用于配置主机过滤中间件，其属性在表 16-10 中描述。

**表 16-10**
`HostFilteringOptions` 属性

| 名称 | 描述 |
| --- | --- |
| `AllowedHosts` | 此属性返回一个 `List<string>`，其中包含允许请求的域名。允许使用通配符，因此 `*.example.com` 接受 `example.com` 域中的所有名称，而 `*` 接受所有标头值。 |
| `AllowEmptyHosts` | 当为 `false` 时，此属性指示中间件拒绝不包含 `Host` 标头的请求。默认值为 `true`。 |
| `IncludeFailureMessage` | 当为 `true` 时，此属性会在响应中包含一条消息，指示错误原因。默认值为 `true`。 |

在清单 16-20 中，我调用了 `Clear` 方法来移除从 `appsettings.json` 文件加载的通配符条目，然后调用了 `Add` 方法来接受 `example.com` 域中的所有主机。从浏览器发送到 localhost 的请求将不再包含可接受的 `Host` 标头。你可以通过重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000` 来查看效果。`Host` 标头中间件会检查请求中的 `Host` 标头，确定请求主机名与 `AllowedHosts` 列表不匹配，并以 400 状态码终止请求，这表示错误请求。图 16-13 显示了错误消息。

![](img/338050_9_En_16_Fig13_HTML.jpg)

**图 16-13**
基于 Host 标头被拒绝的请求

## 总结

在本章中，我继续描述了 ASP.NET Core 平台提供的基本功能。我向你展示了如何管理 Cookie 和跟踪 Cookie 同意、如何使用会话、如何使用和强制 HTTPS、如何处理未处理的异常和状态码响应，以及最后如何基于 `Host` 标头过滤请求。在下一章中，我将解释 ASP.NET Core 如何支持数据处理。

## 17. 数据处理

本书本部分前面章节中的所有示例都为每个请求生成了全新的响应，这在处理简单字符串或小的 HTML 片段时很容易做到。大多数实际项目处理的数据生成成本很高，需要尽可能高效地使用。在本章中，我描述了 ASP.NET Core 为缓存数据和缓存整个响应提供的功能。我还向你展示了如何使用 Entity Framework Core 创建和配置访问数据库所需的服务。表 17-1 将 ASP.NET Core 的数据处理功能置于上下文中。

> **注意**
> 本章中的示例依赖于第 2 章中安装的 SQL Server LocalDB 功能。如果你没有安装 LocalDB 和所需的更新，将会遇到错误。

**表 17-1**
将 ASP.NET Core 数据处理功能置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 本章描述的功能允许使用先前创建的数据生成响应，这些数据可能是为之前的请求创建的，也可能是存储在数据库中的。 |
| 为什么它们有用？ | 大多数 Web 应用程序处理的数据为每个请求重新创建的成本很高。本章中的功能允许更高效、更少资源地生成响应。 |
| 如何使用它们？ | 数据值通过服务进行缓存。响应由基于 `Cache-Control` 标头的中间件组件缓存。数据库通过一个将 LINQ 查询转换为 SQL 语句的服务进行访问。 |
| 是否有任何陷阱或限制？ | 对于缓存，在部署应用程序之前测试缓存策略的效果非常重要，以确保你在效率和响应性之间找到了正确的平衡。对于 Entity Framework Core，注意发送到数据库的查询非常重要，以确保它们不会检索大量数据，这些数据被处理后又会被应用程序丢弃。 |
| 是否有替代方案？ | 本章描述的所有功能都是可选的。你可以选择不缓存数据或响应，或者使用外部缓存。你可以选择不使用数据库，或者使用 Entity Framework Core 之外的框架访问数据库。 |

**表 17-2**
章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 缓存数据值 | 设置缓存服务，并在端点及中间件组件中使用它来存储数据值。 | 3–6 |
| 创建持久化缓存 | 使用基于数据库的缓存。 | 7–12 |
| 缓存完整响应 | 启用缓存中间件，并在响应中设置 `Cache-Control` 标头。 | 13, 14 |
| 存储应用程序数据 | 使用 Entity Framework Core。 | 15–21, 24–26 |
| 创建数据库架构 | 创建并应用迁移。 | 22, 23 |
| 在端点中访问数据 | 使用数据库上下文服务。 | 27 |
| 在日志消息中包含所有请求详情 | 启用敏感数据日志记录功能。 | 28 |

## 本章准备

在本章中，我继续使用第 16 章的 `Platform` 项目。为准备本章内容，请将 `Program.cs` 文件的内容替换为清单 17-1 所示的代码。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章及本书其他所有章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.MapGet("/", async context => {

await context.Response.WriteAsync("Hello World!");

});

app.Run();

清单 17-1

替换 Platform 文件夹中 Program.cs 文件的内容

```

通过打开一个新的 PowerShell 命令提示符，导航到 `Platform` 项目文件夹（包含 `Platform.csproj` 文件），并运行清单 17-2 所示的命令来启动应用程序。

```

dotnet run

清单 17-2

启动 ASP.NET Core 运行时

```

打开一个新的浏览器标签页，导航到 `https://localhost:5000`，你将看到图 17-1 所示的内容。

![](img/338050_9_En_17_Fig1_HTML.jpg)

图 17-1
运行示例应用程序

## 缓存数据

在大多数 Web 应用程序中，总有一些数据项生成成本相对较高，但会被重复请求。这些数据的具体性质因项目而异，但重复执行同一组计算会增加托管应用程序所需的资源。为了模拟一个高成本的响应，请在 `Platform` 文件夹中添加一个名为 `SumEndpoint.cs` 的类文件，其代码如清单 17-3 所示。

```

namespace Platform {

public class SumEndpoint {

public async Task Endpoint(HttpContext context) {

int count;

int.TryParse((string?)context.Request.RouteValues["count"],

out count);

long total = 0;

for (int i = 1; i <= count; i++) {

total += i;

}

string totalString = $"({ DateTime.Now.ToLongTimeString() }) {total}";

await context.Response.WriteAsync(

$"({DateTime.Now.ToLongTimeString()}) Total for {count}"

+ $" values:\n{totalString}\n");

}

}

}

清单 17-3

Platform 文件夹中 SumEndpoint.cs 文件的内容

```

清单 17-4 创建了一个使用该端点的路由，该路由通过第 14 章创建的 `MapEndpoint` 扩展方法应用。

```

var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

# 缓存数据值

ASP.NET Core 提供了一个可通过 `IDistributedCache` 接口缓存数据值的服务。清单 17-5 修改了端点，声明了对该服务的依赖，并使用它来缓存计算出的值。

```csharp
using Microsoft.Extensions.Caching.Distributed;

namespace Platform {

public class SumEndpoint {

public async Task Endpoint(HttpContext context, IDistributedCache cache) {

int count;

int.TryParse((string?)context.Request.RouteValues["count"],

out count);

string cacheKey = $"sum_{count}";

string totalString = await cache.GetStringAsync(cacheKey);

if (totalString == null) {

long total = 0;

for (int i = 1; i <= count; i++) {

total += i;

}

totalString = $"({ DateTime.Now.ToLongTimeString() }) {total}";

await cache.SetStringAsync(cacheKey, totalString,

new DistributedCacheEntryOptions {

AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(2)

});

}

await context.Response.WriteAsync(

$"({DateTime.Now.ToLongTimeString()}) Total for {count}"

+ $" values:\n{totalString}\n");

}

}

}
```

### 清单 17-5

在 Platform 文件夹的 `SumEndpoint.cs` 文件中使用缓存服务

缓存服务只能存储字节数组，这虽然有限制性，但允许使用一系列 `IDistributedCache` 实现。有一些可用的扩展方法允许使用字符串，这是一种更方便的缓存大多数数据的方式。表 17-3 描述了使用缓存最常用的方法。

### 表 17-3

有用的 `IDistributedCache` 方法

| 名称 | 描述 |
| --- | --- |
| `GetString(key)` | 此方法返回与指定键关联的缓存字符串，如果不存在该项，则返回 `null`。 |
| `GetStringAsync(key)` | 此方法返回一个 `Task<string>`，该任务生成与键关联的缓存字符串，如果不存在该项，则返回 `null`。 |
| `SetString(key, value, options)` | 此方法使用指定的键将字符串存储在缓存中。缓存条目可以通过可选的 `DistributedCacheEntryOptions` 对象进行配置。 |
| `SetStringAsync(key, value, options)` | 此方法使用指定的键异步地将字符串存储在缓存中。缓存条目可以通过可选的 `DistributedCacheEntryOptions` 对象进行配置。 |
| `Refresh(key)` | 此方法重置与键关联的值的过期时间间隔，防止其从缓存中清除。 |
| `RefreshAsync(key)` | 此方法异步重置与键关联的值的过期时间间隔，防止其从缓存中清除。 |
| `Remove(key)` | 此方法移除与键关联的缓存项。 |
| `RemoveAsync(key)` | 此方法异步移除与键关联的缓存项。 |

---

`app.MapEndpoint("/sum/{count:int=1000000000}");`

`app.MapGet("/", async context => {`

`await context.Response.WriteAsync("Hello World!");`

`});`

`app.Run();`

### 清单 17-4

在 Platform 文件夹的 `Program.cs` 文件中添加端点

```csharp
app.MapEndpoint("/sum/{count:int=1000000000}");

app.MapGet("/", async context => {

await context.Response.WriteAsync("Hello World!");

});

app.Run();
```

重启 ASP.NET Core，并使用浏览器请求 `https://localhost:5000/sum`。该端点将对 1,000,000,000 个整数值求和，并产生如图 17-2 所示的结果。重新加载浏览器窗口，端点将重复计算。响应中的两个时间戳都会发生变化，如图所示，这表明响应的每个部分都是为每个请求全新生成的。

**提示**

你可能需要根据机器的性能来增加或减少路由参数的默认值。尝试找到一个需要两三秒才能产生结果的值——时间足够长，让你能判断出计算正在执行，但又不会长到你可以趁机去喝杯咖啡。

![img/338050_9_En_17_Fig2_HTML.jpg](img/338050_9_En_17_Fig2_HTML.jpg)

图 17-2
一个高成本的响应