# 总结

在本章中，我概述了 Razor 视图引擎以及如何使用它来生成 HTML。我向你展示了如何通过视图模型对象和视图包引用从控制器传递的数据，以及如何使用 Razor 表达式根据数据值定制对用户的响应。在本书的其余部分，你将看到许多不同示例，说明如何使用 Razor，我将在第 21 章详细描述 MVC 视图机制的工作原理。在下一章中，我将介绍 Visual Studio 为处理 ASP.NET Core MVC 项目提供的一些功能。

## 6. 使用 Visual Studio

在本章中，我描述了 Visual Studio 为开发 ASP.NET Core MVC 项目提供的关键功能。表 6-1 总结了本章内容。

**表 6-1.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 向项目添加 .NET 包 | 编辑 `project.json` 文件的依赖项部分或使用 NuGet 工具 | 1-6 |
| 向项目添加 JavaScript 或 CSS 包 | 创建 `bower.json` 文件并将所需包添加到 `dependencies` 部分 | 7, 8 |
| 查看视图或类更改的效果 | 使用迭代开发模型 | 9–11 |
| 在浏览器中显示详细消息 | 使用开发人员异常页面 | |
| 获取有关应用程序执行的详细信息和控制 | 使用调试器 | |
| 使用 Visual Studio 重新加载一个或多个浏览器 | 使用 Browser Link | 14–16 |
| 减少 JavaScript 和 CSS 文件所需的 HTTP 请求数量和带宽 | 使用 Bundler & Minifier 扩展 | 17-28 |

> **注意**
> 正如我在第 2 章中解释的那样，微软已表示将在 Visual Studio 的未来版本中更改用于创建 ASP.NET Core 应用程序的工具。这意味着本章中的说明可能会过时。请参阅本书的 Apress.com 页面以获取修订后的说明，我将在新工具发布并稳定后编写这些说明。

## 准备示例项目

对于本章，我使用 Empty 模板创建了一个名为 `WorkingWithVisualStudio` 的新 ASP.NET Core Web 应用程序（.NET Core）项目。我通过编辑 `project.json` 文件的 `dependencies` 部分添加了 MVC 程序集，如清单 6-1 所示。

```
...
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0"
},
...
Listing 6-1.
Adding the MVC Assembly in the project.json File
```

接下来，我在 `Startup.cs` 文件中启用了 MVC 及其默认配置，如清单 6-2 所示。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
namespace WorkingWithVisualStudio {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
ILoggerFactory loggerFactory) {
app.UseMvcWithDefaultRoute();
}
}
}
Listing 6-2.
Enabling MVC in the Startup.cs File
```

## 创建模型



我创建了一个 `Models` 文件夹，并在其中添加了一个名为 `Product.cs` 的类文件，用于定义清单 6-3 中所示的类。

```
namespace WorkingWithVisualStudio.Models {
public class Product {
public string Name { get; set; }
public decimal Price { get; set; }
}
}
清单 6-3. Models 文件夹中 Product.cs 文件的内容
```

为了创建一个简单的 `Product` 对象存储，我在 `Models` 文件夹中添加了一个名为 `SimpleRepository.cs` 的类文件，并用它来定义清单 6-4 中所示的类。

```
using System.Collections.Generic;
namespace WorkingWithVisualStudio.Models {
public class SimpleRepository {
private static SimpleRepository sharedRepository = new SimpleRepository();
private Dictionary products
= new Dictionary();
public static SimpleRepository SharedRepository => sharedRepository;
public SimpleRepository() {
var initialItems = new[] {
new Product { Name = "Kayak", Price = 275M },
new Product { Name = "Lifejacket", Price = 48.95M },
new Product { Name = "Soccer ball", Price = 19.50M },
new Product { Name = "Corner flag", Price = 34.95M }
};
foreach (var p in initialItems) {
AddProduct(p);
}
}
public IEnumerable Products => products.Values;
public void AddProduct(Product p) => products.Add(p.Name, p);
}
}
清单 6-4. Models 文件夹中 SimpleRepository.cs 文件的内容
```

这个类将模型对象存储在内存中，这意味着当应用程序停止或重启时，对模型的任何更改都会丢失。对于本章的示例来说，非持久化存储已经足够，但这并非一种可用于许多实际项目的方法；有关使用关系数据库持久化存储模型对象的存储库创建示例，请参见第 8 章。

**注意**

在清单 6-4 中，我定义了一个名为 `SharedRepository` 的静态属性，它提供了对单个 `SimpleRepository` 对象的访问，该对象可在整个应用程序中使用。这并非最佳实践，但我想演示一个你在 MVC 开发中会遇到的常见问题；我将在第 18 章中描述一种更好的处理共享组件的方法。

### 创建控制器和视图

我向项目添加了一个 `Controllers` 文件夹，并在其中添加了一个名为 `HomeController.cs` 的类文件，用于定义清单 6-5 中所示的控制器。

```
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
namespace WorkingWithVisualStudio.Controllers {
public class HomeController : Controller {
public IActionResult Index()
=> View(SimpleRepository.SharedRepository.Products);
}
}
清单 6-5. Controllers 文件夹中 HomeController.cs 文件的内容
```

这里有一个名为 `Index` 的单一操作，它获取所有模型对象并将它们传递给 `View` 方法来渲染默认视图。为了添加该视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的视图文件，其内容如清单 6-6 所示。

```
@model IEnumerable
@{ Layout = null; }

Working with Visual Studio

NamePrice

@foreach (var p in Model) {

@p.Name
@p.Price

}

清单 6-6. Views/Home 文件夹中 Index.cshtml 文件的内容
```

该视图包含一个表格，使用 Razor `foreach` 循环为每个模型对象创建行，每行包含 `Name` 和 `Price` 属性的单元格。如果你运行示例应用程序，将看到如图 6-1 所示的结果。

![A338050_6_En_6_Fig1_HTML.jpg](img/A338050_6_En_6_Fig1_HTML.jpg)

图 6-1. 运行示例应用程序

## 选择 .NET 运行时

当你创建新的 ASP.NET Core 项目时，必须在两个名称相似的项目模板之间做出选择：ASP.NET Core Web 应用程序 (.NET Core) 和 ASP.NET Core Web 应用程序 (.NET Framework)。这两个模板都可以用于创建使用 ASP.NET Core MVC 的应用程序，它们之间的区别在于执行代码的 .NET 运行时。

.NET Core 是一个小型优化的运行时，最初专门为 ASP.NET 创建，但现在已为其他类型的 .NET 应用程序承担了更广泛的角色。它被设计为跨平台，并提供了在传统 Windows 平台之外将 ASP.NET 应用程序部署到轻量级云容器（如 Docker）中的机会。.NET Core 运行时将支持 Windows、Mac OS、FreeBSD 和 Linux；它被设计为模块化，并且只包含应用程序所需的程序集，从而提供更小、更简单的部署占用空间。.NET Core API 也更小，因为它移除了特定于 Windows 且无法在其他平台上支持的功能。

短期内，项目运行时的选择将由你依赖的工具和库驱动。第三方软件需要一段时间才能更新以兼容 .NET Core，并达到生产使用所需的稳定性水平。如果你依赖需要完整 .NET Framework 的工具包（或者你有无法更新的遗留代码库），那么在创建 ASP.NET 项目时，应选择 ASP.NET Core Web 应用程序 (.NET Framework) 选项。你仍然可以使用本书中描述的所有功能，唯一的区别是执行代码的运行时。

话虽如此，ASP.NET 的未来是 .NET Core。这并不意味着你必须立即切换现有项目，但确实意味着，如果可能的话，你不应再创建任何对 .NET Framework 的新依赖，并且在选择新工具和库时，应考虑通往 .NET Core 支持的路径。你可以在 [`https://docs.microsoft.com/en-us/dotnet/articles/welcome`](https://docs.microsoft.com/en-us/dotnet/articles/welcome) 了解更多关于 .NET Core 的信息。

## 管理软件包

ASP.NET Core MVC 项目需要两种不同类型的软件包。在接下来的章节中，我将介绍每种类型的包以及 Visual Studio 提供的用于管理它们的工具。

### 理解 NuGet

Visual Studio 提供了一个图形化工具来管理项目中包含的 .NET 包。要打开该工具，请从“工具” ➤ “NuGet 包管理器”菜单中选择“管理解决方案的 NuGet 包”。NuGet 工具打开并显示已安装包的列表，如图 6-2 所示。

![A338050_6_En_6_Fig2_HTML.jpg](img/A338050_6_En_6_Fig2_HTML.jpg)

图 6-2. 使用 NuGet 包管理器

“已安装”选项卡提供了项目中已安装包的摘要。“浏览”选项卡可用于查找和安装新包，“更新”选项卡可用于列出已发布更新版本的包。

### 理解 NuGet 包列表和位置

NuGet 工具管理 `project.json` 文件依赖项部分的内容，该文件由 Visual Studio 在设置新项目时创建，即使使用 `Empty` 模板也是如此。

**注意**

微软打算在 Visual Studio 的未来版本中更改 ASP.NET 的工具。已宣布（但尚未实施）的一项更改是，`project.json` 文件将不再用于管理 NuGet 包。有关微软发布新版本时的更新，请参阅本书的 Apress.com 页面。



我在第 14 章中描述了`project.json`文件的其他部分，但如果你检查 NuGet 工具中显示的包列表，会发现它对应的是 `dependencies` 项，示例项目的依赖项如下所示：

```
...
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0"
},
...
```

每个包都通过其名称和所需的版本号来指定。某些包（例如示例项目中的 `Microsoft.NetCore.App` 包）还包含额外的配置信息，我将在第 14 章中解释。Visual Studio 会监视 `project.json` 文件的内容，这意味着你可以通过直接编辑该文件来添加或删除包——这也是我在本书中采用的方式，因为它有助于确保你在跟随操作时获得预期的结果。

当你使用 NuGet 向项目添加包时，它会自动安装该包及其所依赖的所有包。你可以通过打开解决方案资源管理器中的“引用”项来浏览 NuGet 包及其依赖项，其中包含 `project.json` 文件中每个 NuGet 包的条目。展开某个包项会显示它所依赖的包，如图 6-3 所示。如图所示，当我在清单 6-1 中添加 `Microsoft.AspNetCore.Mvc` 包时，NuGet 下载并安装了该包以及 MVC 开发所需的其他许多包。

![A338050_6_En_6_Fig3_HTML.jpg](img/A338050_6_En_6_Fig3_HTML.jpg)

图 6-3.

解决方案资源管理器中的“引用”部分

## 了解 Bower

客户端包是指包含发送给客户端的内容的包，例如 JavaScript 文件、CSS 样式表或图片。NuGet 过去也用于管理这些项目，但 ASP.NET Core MVC 依赖于一个名为 Bower 的新工具。Bower 是一个开源工具，在微软和 .NET 世界之外开发，并广泛应用于非 ASP.NET 的 Web 应用程序开发。事实上，Bower 已经非常成功，以至于一些流行的客户端包仅通过 Bower 分发。

### 了解 Bower 包列表

Bower 包通过 `bower.json` 文件来指定。要创建此文件，请右键单击解决方案资源管理器中的 WorkingWithVisualStudio 项目项，从弹出菜单中选择“添加”➤“新建项”，然后从“客户端”类别中选择“Bower 配置文件”项模板，如图 6-4 所示。

![A338050_6_En_6_Fig4_HTML.jpg](img/A338050_6_En_6_Fig4_HTML.jpg)

图 6-4.

创建 Bower 配置文件

**注意**

Bower 使用 `git` 工具下载客户端包。你必须替换 Visual Studio 版本的 `git`，Bower 才能正常工作，如第 2 章所述。

Visual Studio 将名称设置为 `bower.json`，单击“添加”按钮会将文件添加到项目中，其默认内容如清单 6-7 所示。

**提示**

Visual Studio 默认隐藏 `bower.json`，必须通过单击解决方案资源管理器窗口顶部的“显示所有文件”按钮才能显示它。

```
{
"name": "asp.net",
"private": true,
"dependencies": {
}
}
清单 6-7.
bower.json 文件的默认内容
```

清单 6-8 展示了向 `bower.json` 文件添加客户端包的操作，即使用与 `project.json` 文件相同的格式，在 `dependencies` 部分添加一个条目。

**提示**

Bower 包的仓库位于 [`http://bower.io/search`](http://bower.io/search)，你可以在此搜索要添加到项目中的包。


```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "3.3.6"
}
}
```
*列表 6-8. 向 `bower.json` 文件添加包*

列表中的添加操作将 Bootstrap CSS 包添加到了示例项目中。当你编辑 `bower.json` 文件时，Visual Studio 会提供一个包名称列表，并列出可用的包版本，如图 6-5 所示。

![A338050_6_En_6_Fig5_HTML.jpg](img/A338050_6_En_6_Fig5_HTML.jpg)

*图 6-5. 列出客户端包的可用版本*

在撰写本文时，`bootstrap` 包的最新版本是 3.3.6。但请注意，Visual Studio 提供了三个选项：`3.3.6`、`³.3.6` 和 `∼3.3.6`。在 `bower.json` 文件中，版本号可以通过多种不同的方式指定，其中最有用的方式在表 6-2 中进行了描述。指定包最安全的方式是使用明确的版本号。这可以确保你始终使用相同的版本，除非你特意更新 `bower.json` 文件以请求不同的版本。

**表 6-2. `bower.json` 文件中版本号的常见格式**

| 格式 | 描述 |
| --- | --- |
| `3.3.6` | 直接指定版本号将安装完全匹配该版本号的包，例如 `3.3.6`。 |
| `*` | 使用星号将允许 Bower 下载并安装该包的任何版本。 |
| `>3.3.6` `>=3.3.6` | 在版本号前加上 `>` 或 `>=` 将允许 Bower 安装任何大于或大于等于给定版本的包。 |
| `<3.3.6` `<=3.3.6` | 在版本号前加上 `<` 或 `<=` 将允许 Bower 安装任何小于或小于等于给定版本的包。 |
| `∼3.3.6` | 在版本号前加上波浪号（`∼` 字符）将允许 Bower 安装即使补丁级别号（三个版本号中的最后一个）不匹配的版本。例如，指定 `∼3.3.6` 将允许 Bower 安装版本 `3.3.7` 或 `3.3.8`（这将是版本 `3.3.6` 的补丁），但不能安装版本 `3.4.0`（这将是一个新的次要版本）。 |
| `³.3.6` | 在版本号前加上脱字符（`^` 字符）将允许 Bower 安装即使次要版本号（三个版本号中的第二个）或补丁号不匹配的版本。例如，指定 `³.3.0` 将允许 Bower 安装版本 `3.3.1`、`3.4.0` 和 `3.5.0` 等，但不能安装版本 `4.0.0`。 |

**提示**

在本书的示例中，我直接创建并编辑 `bower.json` 文件。该文件易于编辑，如果你跟着操作，这有助于确保你获得预期的结果。Visual Studio 还提供了一个用于管理 Bower 包的图形工具，可以通过在解决方案资源管理器中右键单击 `WorkingWithVisualStudio` 项目（即 `bower.json` 文件的父项）并从弹出菜单中选择**管理 Bower 包**来打开。

Visual Studio 会监视 `bower.json` 文件的更改，并自动使用 Bower 工具下载和安装包。当你保存对列表 6-8 文件的更改时，Visual Studio 将下载 Bootstrap 包并将其安装到 `wwwroot/lib` 文件夹中，如图 6-6 所示。

![A338050_6_En_6_Fig6_HTML.jpg](img/A338050_6_En_6_Fig6_HTML.jpg)

*图 6-6. 向项目添加客户端包*

与 NuGet 一样，Bower 会管理你添加到项目中的包的依赖项。Bootstrap 依赖 jQuery JavaScript 库来实现其某些高级功能，这就是图中显示两个包的原因。你可以通过展开解决方案资源管理器中的 `Dependencies` 项来查看包及其依赖项的列表，如图 6-7 所示。

![A338050_6_En_6_Fig7_HTML.jpg](img/A338050_6_En_6_Fig7_HTML.jpg)

*图 6-7. 检查客户端包及其依赖项*

## NPM 和 Gulp 发生了什么？

在 ASP.NET Core 的早期开发过程中，微软采用了 .NET 生态系统之外的另外两个流行的开源开发工具：NPM 和 Gulp。NPM 是一个用于由 Node.js JavaScript 引擎执行的开发工具的包管理器，而 Gulp 是一个基于 JavaScript 的任务运行器，允许编写脚本来执行开发任务，例如连接和压缩文件。

就在 ASP.NET Core 1.0 发布之前，微软改变了主意，这些工具不再自动用于 MVC 项目模板中。Gulp 最常用的任务之一现在由我将在本章的**准备 JavaScript 和 CSS 以进行部署**部分中描述的 Visual Studio 扩展提供。

Visual Studio 仍然支持 NPM 和 Gulp，它们仍然可以用于具有复杂客户端组件的项目。这可能很有用，因为有一些有用的工具和包只能通过 NPM 获得，并且只能使用 Gulp 进行自定义。详情请参阅我的《ASP.NET Core MVC 开发者的专业客户端开发》一书。

## 理解迭代开发

Web 应用程序开发通常是一个迭代过程，你可以在其中对视图或类进行小的更改，然后运行应用程序以测试其效果。MVC 和 Visual Studio 协同工作以支持这种迭代方法，从而可以快速轻松地查看更改的影响。

### 对 Razor 视图进行更改

在开发过程中，对 Razor 视图的更改会在收到来自浏览器的 HTTP 请求后立即生效。为了演示这是如何工作的，请从**调试**菜单中选择**开始调试**来启动应用程序，一旦浏览器选项卡打开并显示数据，对 `Index.cshtml` 文件进行列表 6-9 中所示的更改。

```html
@model IEnumerable
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <title>使用 Visual Studio</title>
</head>
<body>
    <h1>产品</h1>
    <table>
        <thead>
            <tr><th>名称</th><th>价格</th></tr>
        </thead>
        <tbody>
            @foreach (var p in Model) {
                <tr>
                    <td>@p.Name</td>
                    <td>@($"{p.Price:C2}")</td>
                </tr>
            }
        </tbody>
    </table>
</body>
</html>
```
*列表 6-9. 对 `Index.cshtml` 文件进行更改*

保存对 `Index` 视图的更改，并使用浏览器刷新按钮重新加载当前网页。对视图的更改（添加标题并将 `Price` 模型属性格式化为货币）生效并显示在浏览器中，如图 6-8 所示。

![A338050_6_En_6_Fig8_HTML.jpg](img/A338050_6_En_6_Fig8_HTML.jpg)

*图 6-8. 对视图进行更改*

**提示**

我将在第 21 章解释 Razor 视图准备使用的过程。

### 对 C# 类进行更改

对于 C# 类（包括控制器和模型），处理更改的方式取决于你如何启动应用程序。在接下来的部分中，我将描述两种可用的方法，这些方法通过**调试**菜单中的不同项进行选择，如表 6-3 所示以供快速参考。

**表 6-3. 调试菜单项**

| 菜单项 | 描述 |
| --- | --- |
| **开始执行(不调试)** | 项目中的类在收到 HTTP 请求时自动编译，从而提供更动态的开发体验。应用程序在没有调试器的情况下运行，无法用于控制代码执行。 |
| **开始调试** | 在这种开发风格中，你必须显式编译项目并重新启动应用程序才能使更改生效。调试器在应用程序运行时附加到应用程序，允许检查其状态并分析任何问题。 |

#### 自动编译类



