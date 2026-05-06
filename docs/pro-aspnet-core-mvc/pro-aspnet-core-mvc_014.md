# 总结

在本章中，我解释了 MVC 项目的结构，描述了可用的两种不同 .NET 运行时，并介绍了 Visual Studio 为 Web 应用程序开发提供的一些功能，包括自动类编译、Browser Link 以及捆绑和压缩。在下一章中，我将解释 ASP.NET Core MVC 项目如何适合进行单元测试。

7. 单元测试 MVC 应用程序



## MVC 应用程序的单元测试

在本章中，我将演示如何对 MVC 应用程序进行单元测试。单元测试是一种测试形式，其中各个组件与应用程序的其他部分隔离，以便可以彻底验证其行为。`ASP.NET Core MVC` 的设计使其易于创建单元测试，并且 `Visual Studio` 为广泛的单元测试框架提供了支持。我将向您展示如何设置单元测试项目，解释如何安装最流行的测试框架之一，并描述编写和运行测试的过程。表 7-1 总结了本章内容。

**表 7-1.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建单元测试 | 创建一个单元测试项目，安装一个测试包，并添加包含测试的类 | 1–8 |
| 隔离组件以进行单元测试 | 使用接口分离应用程序组件，并在单元测试中使用带有受限测试数据的假实现 | 9–16 |
| 使用不同的数据值运行相同的 xUnit 测试 | 使用参数化单元测试或从方法或属性获取测试数据 | 17–19 |
| 简化创建假测试对象的过程 | 使用模拟框架 | 20–22 |

## 决定是否进行单元测试

能够轻松执行单元测试是使用 `ASP.NET Core MVC` 的好处之一，但这并不适合所有人，我也不打算假装不是这样。

我喜欢单元测试，并在自己的项目中使用它，但并非所有项目都使用，也不像您可能期望的那样始终如一。我倾向于专注于为那些我知道很难编写并且可能在部署中成为错误来源的特性和功能编写单元测试。在这些情况下，单元测试有助于构建我关于如何最好地实现所需功能的思路。我发现，仅仅思考我需要测试什么，就有助于产生关于潜在问题的想法，而这还是在开始处理实际错误和缺陷之前。

话虽如此，单元测试是一种工具，而不是一种信仰，只有您自己知道需要多少测试。如果您觉得单元测试没有用，或者您有更适合自己的不同方法，那么不要仅仅因为它很流行就觉得需要进行单元测试。（但是，如果您没有更好的方法，并且根本不进行测试，那么您可能是在让用户发现您的错误，这很少是理想的。您不必进行单元测试，但您确实应该考虑进行某种测试。）

如果您以前没有接触过单元测试，那么我鼓励您尝试一下，看看它是如何工作的。如果您不喜欢单元测试，那么可以跳过本章，直接进入第 8 章，在那里我将开始构建一个更真实的 MVC 应用程序。

## 准备示例项目

在本章中，我继续使用我在第 6 章中创建的 `WorkingWithVisualStudio` 项目。对于本章，我将添加对在存储库中创建新 `Product` 对象的支持。

### 启用内置标签助手

在本章中，我使用一个内置的标签助手来设置锚元素的 `href` 属性。我将在第 23–25 章中详细解释标签助手的工作原理，但为了简单地启用它们，我通过右键单击 `Views` 文件夹，从弹出菜单中选择 **添加 ➤ 新项**，并从 **ASP.NET** 类别中选择 **MVC 视图导入页** 项模板来创建了一个视图导入文件。Visual Studio 自动将文件名设置为 `_ViewImports.cshtml`，单击 **添加** 按钮创建了该文件，这使我能够添加清单 7-1 中所示的语句。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
清单 7-1.
Views 文件夹中 _ViewImports.cshtml 文件的内容
```

此语句启用了内置的标签助手，包括我稍后在 `Index` 视图中使用的那一个。我可以添加 `using` 语句来从项目中导入命名空间，但视图在本章的示例应用程序中并不是重要的部分，因此使用其命名空间引用模型类型没有问题。

### 向控制器添加操作

第一步是向 `Home` 控制器添加操作，这些操作将呈现一个用于输入数据的视图，并接收来自浏览器的数据，如清单 7-2 所示。这些操作遵循我在第 2 章中使用的相同模式，我将在第 17 章中详细解释。

```
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;
namespace WorkingWithVisualStudio.Controllers {
public class HomeController : Controller {
SimpleRepository Repository = SimpleRepository.SharedRepository;
public IActionResult Index() => View(Repository.Products
.Where(p => p?.Price  View(new Product());
[HttpPost]
public IActionResult AddProduct(Product p) {
Repository.AddProduct(p);
return RedirectToAction("Index");
}
}
}
清单 7-2.
在 HomeController.cs 文件中添加操作方法
```

### 创建数据输入表单

为了允许用户创建新产品，我在 `Views/Home` 文件夹中创建了一个名为 `AddProduct.cshtml` 的 Razor 视图。这是与 `Home` 控制器中 `AddProduct` 方法渲染的默认视图相对应的文件名和位置约定。清单 7-3 显示了新视图的内容，该视图依赖于我在第 6 章中使用 Bower 添加到项目中的 Bootstrap 包。

```
@model WorkingWithVisualStudio.Models.Product
@{ Layout = null; }

Working with Visual Studio

Create Product

Name:

Price:

Add
Cancel

清单 7-3.
Views/Home 文件夹中 AddProduct.cshtml 文件的内容
```

此视图包含一个 HTML 表单，该表单使用 HTTP `POST` 请求将 `Name` 和 `Price` 值发送到 `Home` 控制器上的 `AddProduct` 操作。内容使用 Bootstrap CSS 包进行样式设置。

### 更新 Index 视图

最后的准备步骤是更新 `Index` 视图，使其包含一个指向新表单的链接，如清单 7-4 所示。我还借此机会删除了上一章中使用的 JavaScript 文件，并用 Bootstrap 替换了自定义 CSS 样式表，我已将其应用于视图中的 HTML 元素。

```
@model IEnumerable
@{ Layout = null; }

Working with Visual Studio

Products

NamePrice

@foreach (var p in Model) {

@p.Name
@($"{p.Price:C2}")

}

Add New Product

清单 7-4.
更新 Index.cshtml 文件中的内容
```

如果您运行该示例，您将看到新样式的内容和 **添加新产品** 按钮，该按钮指向数据输入表单。提交表单将向存储库添加一个新的 `Product` 对象，并重定向浏览器，以便显示初始应用程序视图，如图 7-1 所示。

![A338050_6_En_7_Fig1_HTML.jpg](img/A338050_6_En_7_Fig1_HTML.jpg)

**图 7-1.** 运行示例应用程序

**提示**

请记住，此示例中的存储库仅将其对象存储在内存中，这意味着您创建的任何新产品在应用程序重新启动时都将丢失。

## MVC 应用程序的单元测试

单元测试用于验证应用程序中各个组件和特性的行为，并且 `ASP.NET Core` 和 `ASP.NET Core MVC` 的设计使其尽可能容易地为 Web 应用程序设置和运行单元测试。在接下来的部分中，我将解释如何在 Visual Studio 中设置单元测试，并演示如何为 MVC 应用程序编写单元测试。我还将介绍一些有用的工具，这些工具使单元测试更简单、更可靠。



