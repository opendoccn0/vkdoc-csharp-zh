# 构建分类导航菜单

我需要为用户提供一种无需输入 URL 即可选择分类的方式。这意味着要呈现一个可用分类列表，并指示当前选中了哪个分类（如果有的话）。

ASP.NET Core 具有*视图组件*的概念，它非常适合创建可重用的导航控件等元素。视图组件是一个 C# 类，它提供少量可重用的应用程序逻辑，并能够选择和显示 Razor 分部视图。我将在第 24 章中详细介绍视图组件。

在本例中，我将创建一个渲染导航菜单的视图组件，并通过从共享布局中调用该组件将其集成到应用程序中。这种方法为我提供了一个常规的 C# 类，它可以包含我需要的任何应用程序逻辑，并且可以像其他任何类一样进行单元测试。

## 创建导航视图组件

我在 SportsStore 项目中创建了一个名为 `Components` 的文件夹，这是视图组件的常规存放位置，并向其中添加了一个名为 `NavigationMenuViewComponent.cs` 的类文件，我用它来定义清单 8-6 中所示的类。

```
using Microsoft.AspNetCore.Mvc;
namespace SportsStore.Components {
public class NavigationMenuViewComponent : ViewComponent {
public string Invoke() {
return "Hello from the Nav View Component";
}
}
}
```

当在 Razor 视图中使用该视图组件时，会调用其 `Invoke` 方法，并且 `Invoke` 方法的结果会被插入到发送给浏览器的 HTML 中。我从一个返回字符串的简单视图组件开始，但稍后我会将其替换为 HTML。

我希望分类列表出现在所有页面上，因此我打算在共享布局中使用该视图组件，而不是在特定视图中。在视图中，视图组件通过标签助手来应用，如清单 8-7 所示。

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SportsStore</title>
</head>
<body>
    <div>
        <h1>SPORTS STORE</h1>
        <vc:navigation-menu />
        @RenderBody()
    </div>
</body>
</html>
```

我移除了占位文本，并将其替换为 `vc:navigation-menu` 元素，该元素用于插入视图组件。该元素省略了类名中的 `ViewComponent` 部分，并使用连字符连接，因此 `vc:navigation-menu` 指定了 `NavigationMenuViewComponent` 类。

重启 ASP.NET Core 并请求 `http://localhost:5000`，您将看到 `Invoke` 方法的输出包含在发送给浏览器的 HTML 中，如图 8-3 所示。

![](img/338050_9_En_8_Fig3_HTML.jpg)

## 生成分类列表

现在我可以回到导航视图组件，生成一组真实的分类。我可以像处理页面标签助手那样，通过编程方式构建分类的 HTML，但使用视图组件的好处之一是它们可以渲染 Razor 分部视图。这意味着我可以使用视图组件生成分类列表，然后使用更具表现力的 Razor 语法来渲染显示它们的 HTML。第一步是更新视图组件，如清单 8-8 所示。

```
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
namespace SportsStore.Components {
public class NavigationMenuViewComponent : ViewComponent {
private IStoreRepository  repository;
public NavigationMenuViewComponent(IStoreRepository repo) {
repository = repo;
}
public IViewComponentResult Invoke() {
return View(repository.Products
.Select(x => x.Category)
.Distinct()
.OrderBy(x => x));
}
}
}
```

清单 8-8 中定义的构造函数声明了一个 `IStoreRepository` 参数。当 ASP.NET Core 需要创建视图组件类的实例时，它会注意到需要为此参数提供一个值，并检查 `Program.cs` 文件中的配置以确定应使用哪个实现对象。这与我在第 7 章控制器中使用的依赖注入功能相同，并且具有相同的效果，即允许视图组件访问数据而无需知道将使用哪个存储库实现，我将在第 14 章中详细介绍此功能。

在 `Invoke` 方法中，我使用 LINQ 选择并排序存储库中的分类集合，并将其作为参数传递给 `View` 方法，该方法渲染默认的 Razor 分部视图，其详细信息通过 `IViewComponentResult` 对象从方法返回，我将在第 24 章中更详细地描述此过程。

### 单元测试：生成分类列表

对我生成分类列表能力的单元测试相对简单。目标是创建一个按字母顺序排序且不包含重复项的分类列表，最简单的方法是提供一些*确实*包含重复分类且*未*排序的测试数据，将其传递给标签助手类，并断言数据已被正确清理。以下是我在 `SportsStore.Tests` 项目中新建的类文件 `NavigationMenuViewComponentTests.cs` 中定义的单元测试：

```
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Moq;
using SportsStore.Components;
using SportsStore.Models;
using Xunit;
namespace SportsStore.Tests {
public class NavigationMenuViewComponentTests {
[Fact]
public void Can_Select_Categories() {
// Arrange
Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
mock.Setup(m => m.Products).Returns((new Product[] {
new Product {ProductID = 1, Name = "P1",
Category = "Apples"},
new Product {ProductID = 2, Name = "P2",
Category = "Apples"},
new Product {ProductID = 3, Name = "P3",
Category = "Plums"},
new Product {ProductID = 4, Name = "P4",
Category = "Oranges"},
}).AsQueryable());
NavigationMenuViewComponent target =
new NavigationMenuViewComponent(mock.Object);
// Act = get the set of categories
string[] results = ((IEnumerable<string>?)(target.Invoke()
as ViewViewComponentResult)?.ViewData?.Model
?? Enumerable.Empty<string>()).ToArray();
// Assert
Assert.True(Enumerable.SequenceEqual(new string[] { "Apples",
"Oranges", "Plums" }, results));
}
}
}
```

我创建了一个模拟存储库实现，其中包含重复的分类和未排序的分类。我断言重复项已被移除，并且已强制按字母顺序排序。

## 创建视图

Razor 在定位由视图组件选择的视图时使用不同的约定。视图的默认名称和搜索视图的位置都与控制器使用的不同。为此，我在 SportsStore 项目中创建了 `Views/Shared/Components/NavigationMenu` 文件夹，并向其中添加了一个名为 `Default.cshtml` 的 Razor 视图，并添加了清单 8-9 所示的内容。

```
@model IEnumerable<string>

<a class="btn btn-block btn-outline-secondary"
   asp-action="Index"
   asp-controller="Home"
   asp-route-category="">Home</a>

@foreach (string category in Model ?? Enumerable.Empty<string>()) {
    <a class="btn btn-block btn-outline-secondary"
       asp-action="Index"
       asp-controller="Home"
       asp-route-category="@category"
       asp-route-productPage="1">@category</a>
}
```

此视图使用了一个内置的标签助手（我将在第 25 章至第 27 章中介绍），来创建锚点元素，其 `href` 属性包含一个用于选择不同产品分类的 URL。



