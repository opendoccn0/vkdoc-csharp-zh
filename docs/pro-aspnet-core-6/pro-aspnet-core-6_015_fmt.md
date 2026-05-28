# 添加 Razor 组件

在 `Pages/Admin` 文件夹中添加一个名为 `Routed.razor` 的 Razor 组件，并添加清单 10-4 所示的内容。

```
未找到匹配的路由

清单 10-4
SportsStore/Pages/Admin 文件夹中 Routed.razor 文件的内容
```

该组件的内容将在本书第 4 部分详细描述，但对于本章而言，只需知道该组件将使用浏览器的当前 URL 来定位一个可显示给用户的 Razor 组件即可。如果找不到匹配的组件，则会显示一条错误消息。

Blazor 拥有自己的布局系统。要为管理工具创建布局，请在 `Pages/Admin` 文件夹中添加一个名为 `AdminLayout.razor` 的 Razor 组件，其内容如清单 10-5 所示。

```
@inherits LayoutComponentBase

SPORTS STORE 管理

产品

订单

@Body

清单 10-5
SportsStore/Pages/Admin 文件夹中 AdminLayout.razor 文件的内容
```

Blazor 使用 Razor 语法生成 HTML，但引入了自己的指令和特性。此布局呈现一个两列显示，包含“产品”和“订单”导航按钮，这些按钮是使用 `NavLink` 元素创建的。这些元素应用了一个内置的 Razor 组件，该组件可以在不触发新 HTTP 请求的情况下更改 URL，从而使 Blazor 能够在不丢失应用程序状态的情况下响应用户交互。

### 创建 Razor 组件

为了完成初始设置，我需要添加将提供管理工具的组件，尽管它们最初将包含占位符消息。在 `Pages/Admin` 文件夹中添加一个名为 `Products.razor` 的 Razor 组件，其内容如清单 10-6 所示。

```
@page "/admin/products"
@page "/admin"
这是产品组件
清单 10-6
SportsStore/Pages/Admin 文件夹中 Products.razor 文件的内容
```

`@page` 指令指定了将显示此组件的 URL，即 `/admin/products` 和 `/admin`。接下来，在 `Pages/Admin` 文件夹中添加一个名为 `Orders.razor` 的 Razor 组件，其内容如清单 10-7 所示。

```
@page "/admin/orders"
这是订单组件
清单 10-7
SportsStore/Pages/Admin 文件夹中 Orders.razor 文件的内容
```

## 检查 Blazor 设置

为了确保 Blazor 正常工作，启动 ASP.NET Core 并请求 `http://localhost:5000/admin`。此请求将由 `Pages/Admin` 文件夹中的 `Index` Razor 页面处理，该页面将在发送给浏览器的内容中包含 Blazor JavaScript 文件。JavaScript 代码将打开一个到 ASP.NET Core 服务器的持久 HTTP 连接，并呈现初始的 Blazor 内容，如图 10-1 所示。

> **注意**
> 微软尚未发布用于测试 Razor 组件的工具，这就是本章中没有单元测试示例的原因。

![](img/338050_9_En_10_Fig1_HTML.jpg)

图 10-1 Blazor 应用程序

单击“订单”按钮，将显示由 `Orders` Razor 组件生成的内容，如图 10-2 所示。与我之前章节中使用的其他 ASP.NET Core 应用程序框架不同，即使浏览器显示的 URL 发生了变化，新内容的显示也不会发送新的 HTTP 请求。

![](img/338050_9_En_10_Fig2_HTML.jpg)

图 10-2 在 Blazor 应用程序中导航

## 管理订单

现在 Blazor 已经设置并测试完毕，我将开始实现管理功能。在上一章中，我添加了接收客户订单并将其存储在数据库中的支持。在本节中，我将创建一个简单的管理工具，用于查看已收到的订单并将其标记为已发货。

### 增强模型

我需要做的第一件事是增强数据模型，以便能够记录哪些订单已发货。清单 10-8 显示了向 `Order` 类添加一个新属性，该类定义在 `Models` 文件夹的 `Order.cs` 文件中。

```
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace SportsStore.Models {
public class Order {
[BindNever]
public int OrderID { get; set; }
[BindNever]
public ICollection Lines { get; set; } = new List();
[Required(ErrorMessage = "请输入姓名")]
public string? Name { get; set; }
[Required(ErrorMessage = "请输入第一行地址")]
public string? Line1 { get; set; }
public string? Line2 { get; set; }
public string? Line3 { get; set; }
[Required(ErrorMessage = "请输入城市名称")]
public string? City { get; set; }
[Required(ErrorMessage = "请输入州/省名称")]
public string? State { get; set; }
public string? Zip { get; set; }
[Required(ErrorMessage = "请输入国家名称")]
public string? Country { get; set; }
public bool GiftWrap { get; set; }
[BindNever]
public bool Shipped { get; set; }
}
}
清单 10-8
在 SportsStore/Models 文件夹的 Order.cs 文件中添加属性
```

这种通过扩展和调整数据模型来支持不同功能的迭代方法是 ASP.NET Core 开发的典型特征。在理想情况下，您可以在项目开始时完全定义数据模型，并围绕它构建应用程序，但这仅适用于最简单的项目。实际上，随着对需求理解的深入和演变，迭代开发是意料之中的。

Entity Framework Core 迁移使此过程更加容易，因为您无需通过编写自己的 SQL 命令来手动保持数据库架构与模型类同步。为了更新数据库以反映向 `Order` 类添加 `Shipped` 属性的情况，请打开一个新的 PowerShell 窗口，并在 SportsStore 项目中运行清单 10-9 所示的命令。

```
dotnet ef migrations add ShippedOrders
清单 10-9
创建新迁移
```

当应用程序启动并且 `SeedData` 类调用 Entity Framework Core 提供的 `Migrate` 方法时，迁移将自动应用。

### 向管理员显示订单

我将显示两个表格，一个显示待发货的订单，另一个显示已发货的订单。每个订单都将附带一个按钮，用于更改发货状态。这并不完全符合现实情况，因为订单处理通常比简单地更新数据库中的字段要复杂得多，但与仓库和履行系统的集成远远超出了本书的范围。

为了避免重复代码和内容，我将创建一个 Razor 组件，该组件在不知道所处理订单类别的情况下显示一个表格。在 `Pages/Admin` 文件夹中添加一个名为 `OrderTable.razor` 的 Razor 组件，其内容如清单 10-10 所示。

## 清单 10-10
SportsStore/Pages/Admin 文件夹中 OrderTable.razor 文件的内容

```
@TableTitle

@if (Orders?.Count() > 0) {
    @foreach (Order o in Orders) {

        @o.Name @o.Zip 产品数量

        <button @onclick="() => OrderSelected.InvokeAsync(o.OrderID)">
            @ButtonLabel
        </button>

        @foreach (CartLine line in o.Lines) {

            @line.Product.Name @line.Quantity

        }
    }
} else {
    无订单
}

@code {
    [Parameter]
    public string TableTitle { get; set; } = "订单";
    [Parameter]
    public IEnumerable<Order> Orders { get; set; } = Enumerable.Empty();
    [Parameter]
    public string ButtonLabel { get; set; } = "发货";
    [Parameter]
    public EventCallback<Order> OrderSelected { get; set; }
}
```