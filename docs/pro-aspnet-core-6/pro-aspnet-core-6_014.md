# 10. SportsStore：管理

在本章中，我继续构建 SportsStore 应用程序，为站点管理员提供管理订单和产品的方式。在本章中，我使用 Blazor 创建管理功能。Blazor 将客户端 JavaScript 代码与 ASP.NET Core 执行的服务器端代码相结合，通过持久的 HTTP 连接进行连接。我将在第 32–35 章中详细描述 Blazor，但重要的是要理解 Blazor 模型并不适用于所有项目。（本章我使用的是 Blazor Server，它是 ASP.NET Core 平台支持的一部分。还有 Blazor WebAssembly，在撰写本文时它仍处于实验阶段，完全在浏览器中运行。我将在第 36 章中描述 Blazor WebAssembly。）

> **提示**
> 
> 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

## 准备 Blazor Server

第一步是启用 Blazor 的服务和中间件，如清单 10-1 所示。

```
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;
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
var app = builder.Build();
app.UseStaticFiles();
app.UseSession();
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
Listing 10-1
Enabling Blazor in the Program.cs File in the SportsStore Folder
```

`AddServerSideBlazor`方法创建 Blazor 使用的服务，`MapBlazorHub`方法注册 Blazor 中间件组件。最后的补充是优化路由系统，以确保 Blazor 与应用程序的其余部分无缝协作。

## 创建导入文件

Blazor 需要自己的导入文件来指定其使用的命名空间。创建`Pages/Admin`文件夹，并向其中添加一个名为`_Imports.razor`的文件，内容如清单 10-2 所示。（如果你使用的是 Visual Studio，可以使用 Razor 组件模板创建此文件。）

> **注意**
> 
> Blazor 文件的常规位置在`Pages`文件夹内，但 Blazor 文件可以定义在项目中的任何位置。例如，在第 4 部分中，我使用了一个名为`Blazor`的文件夹来强调哪些功能由 Blazor 提供，哪些由 Razor 页面提供。

```
@using Microsoft.AspNetCore.Components
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.EntityFrameworkCore
@using SportsStore.Models
Listing 10-2
The Contents of the _Imports.razor File in the SportsStore/Pages/Admin Folder
```

前四个`@using`表达式用于 Blazor 所需的命名空间。最后两个表达式是为了方便后续示例，因为它们将允许我使用 Entity Framework Core 和`Models`命名空间中的类。

## 创建启动 Razor 页面

Blazor 依赖一个 Razor 页面向浏览器提供初始内容，其中包括连接到服务器并渲染 Blazor HTML 内容的 JavaScript 代码。将一个名为`Index.cshtml`的 Razor 页面添加到`Pages/Admin`文件夹，内容如清单 10-3 所示。

```
@page "/admin"
@{  Layout = null; }

SportsStore Admin

Listing 10-3
The Contents of the Index.cshtml File in the SportsStore/Pages/Admin Folder
```

`component`元素用于在 Razor 页面的输出中插入一个 Razor 组件。Razor 组件是名称容易引起混淆的 Blazor 构建块，清单 10-3 中应用的`component`元素名为`Routed`，稍后将创建它。Razor 页面还包含一个`script`元素，告诉浏览器加载 Blazor Server 使用的 JavaScript 文件。对此文件的请求由 Blazor Server 中间件拦截，你无需显式地将 JavaScript 文件添加到项目中。

## 创建路由和布局组件



