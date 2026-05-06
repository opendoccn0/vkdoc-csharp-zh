# 第 9 章 ■ SPORTSSTORE：管理功能

### 显示确认消息

我们将在 `_AdminLayout.cshtml` 布局文件中处理通过 `TempData` 存储的消息。通过在模板中处理消息，我们可以在任何使用该模板的视图中创建消息，而无需额外编写 Razor 代码块。清单 9-15 展示了对此文件的修改。

*清单 9-15. 在布局中处理 ViewBag 消息*

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Admin.css")" rel="stylesheet" type="text/css" />
</head>
<body>
    <div>
        @if (TempData["message"] != null) {
            <div class="Message">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

> **提示** 像这样在模板中处理消息的好处是，用户保存更改后，无论渲染哪个页面，都能看到该消息。目前我们将其返回到产品列表，但我们可以更改工作流以渲染其他视图，用户仍会看到消息（只要下一个视图也使用相同的布局）。

现在我们已经具备了测试产品编辑所需的所有元素。运行应用程序，导航到 `Admin/Index` URL，并进行一些编辑。点击**保存**按钮。您将返回到列表视图，并显示 `TempData` 消息，如图 9-12 所示。

![图 100](img/index-271_1.png)

*图 9-12. 编辑产品并查看 TempData 消息*

如果重新加载产品列表页面，该消息将消失，因为 `TempData` 在读取后会被删除。这非常方便，因为我们不希望旧消息残留。

### 添加模型验证

与往常一样，我们需要为模型实体添加验证规则。目前，管理员可以输入负价格或空白描述，而 SportsStore 会将这些数据愉快地存入数据库。清单 9-16 展示了我们如何像上一章对 `ShippingDetails` 类所做的那样，为 `Product` 类应用数据注解属性。

*清单 9-16. 为 Product 类应用验证属性*

```csharp
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {
    public class Product {
        [HiddenInput(DisplayValue=false)]
        public int ProductID { get; set; }

        [Required(ErrorMessage = "请输入产品名称")]
        public string Name { get; set; }

        [Required(ErrorMessage = "请输入描述")]
        [DataType(DataType.MultilineText)]
        public string Description { get; set; }

        [Required]
        [Range(0.01, double.MaxValue, ErrorMessage = "请输入正数价格")]
        public decimal Price { get; set; }

        [Required(ErrorMessage = "请指定类别")]
        public string Category { get; set; }
    }
}
```

> **注意** 目前 `Product` 类的属性数量已少于注解数量。如果您觉得注解使类变得难以阅读，不必担心。您可以将注解移到另一个类中，并告诉 MVC 在哪里找到它们。我们将在第 16 章展示如何操作。

当我们使用 `Html.EditorForModel` 辅助方法创建编辑 `Product` 的表单元素时，MVC 框架已添加了所有必要的标记和 CSS，用于内联显示验证错误。图 9-13 展示了当您编辑产品并输入违反清单 9-16 中验证规则的数据时的效果。

![图 101](img/index-273_1.png)

*图 9-13. 编辑产品时的数据验证*



### 启用客户端验证

目前，我们的数据验证仅在管理员向服务器提交编辑内容时生效。大多数网络用户期望在输入数据出现问题时能获得即时反馈。这就是为什么 Web 开发者常常希望执行*客户端验证*，即在浏览器中使用 JavaScript 检查数据。MVC 框架能够基于我们应用于领域模型类的数据注解来执行客户端验证。

此功能默认是启用的，但之前一直未能生效，因为我们没有添加所需 JavaScript 库的链接。添加这些链接最简单的位置是在 `_AdminLayout.cshtml` 文件中，这样客户端验证就能在使用此布局的任何页面上工作。清单 9-17 展示了对此布局的修改。MVC 客户端验证功能基于 jQuery JavaScript 库，这一点可以从脚本文件的名称推断出来。

**清单 9-17：导入用于客户端验证的 JavaScript 文件**

```
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Admin.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.4.4.min.js")" type="text/javascript"></script>
    <script src="@Url.Content("~/Scripts/jquery.validate.min.js")" type="text/javascript"></script>
    <script src="@Url.Content("~/Scripts/jquery.validate.unobtrusive.min.js")" type="text/javascript"></script>
</head>
<body>
    <div>
        @if (TempData["message"] != null) {
            <div class="Message">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

有了这些添加项，客户端验证将能在我们的管理视图中工作。向用户显示错误信息的方式与之前相同，因为服务器验证所使用的 CSS 类同样被客户端验证使用，但响应是即时的，无需向服务器发送请求。

在大多数情况下，客户端验证是一项有用的功能，但如果出于某种原因，你不想在客户端进行验证，则需要使用以下语句：

```
HtmlHelper.ClientValidationEnabled = false;
HtmlHelper.UnobtrusiveJavaScriptEnabled = false;
```

如果你将这些语句放在视图或控制器中，则仅对当前操作禁用客户端验证。你可以通过在 `Global.asax` 的 `Application_Start` 方法中使用这些语句，或者向 `Web.config` 文件添加值来为整个应用程序禁用客户端验证，如下所示：

```
<configuration>
    <appSettings>
        <add key="ClientValidationEnabled" value="false"/>
        <add key="UnobtrusiveJavaScriptEnabled" value="false"/>
    </appSettings>
</configuration>
```

### 创建新产品

接下来，我们将实现 `Create` 操作方法，即产品列表页面中“添加新产品”链接所指定的方法。这将允许管理员向产品目录中添加新项目。

添加创建新产品的功能只需要对我们的应用程序进行一处小的添加和一处小的修改。这是一个很好的例子，展示了设计良好的 MVC 应用程序的强大功能和灵活性。

首先，将清单 9-18 中所示的 `Create` 方法添加到 `AdminController` 类中。

**清单 9-18：向 Admin 控制器添加 Create 操作方法**

```
public ViewResult Create() {
    return View("Edit", new Product());
}
```

`Create` 方法并未渲染其默认视图。相反，它指定应使用 `Edit` 视图。一个操作方法使用通常与另一个视图关联的视图是完全可接受的。在这种情况下，我们注入一个新的 `Product` 对象作为视图模型，以便 `Edit` 视图填充空字段。

这就引出了我们的修改。我们通常期望表单回发到渲染它的操作，这也是 `Html.BeginForm` 在生成 HTML 表单时默认假设的行为。



