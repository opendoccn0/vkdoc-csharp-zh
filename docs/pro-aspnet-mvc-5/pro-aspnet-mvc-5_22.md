# 排版后的内容

为了完成这次添加，我不得不在文件中加入多个命名空间，但创建模拟仓库实现的过程，使用的仍是第 6 章中介绍的 Moq 技术。我希望 Ninject 在收到对 `IProductRepository` 接口的实现请求时，始终返回同一个模拟对象，因此我使用了 `ToConstant` 方法来设置 Ninject 的作用域，如下所示：

```
...
kernel.Bind<IProductRepository>().ToConstant(mock.Object) ;
...
```

Ninject 不会每次都创建实现对象的新实例，而是始终使用同一个模拟对象来满足对 `IProductRepository` 接口的请求。

## 显示产品列表

我本可以用本章剩余的时间来构建领域模型和仓库，完全不碰 UI 项目。不过，我想你会觉得那样很无聊，所以我打算换个方向，开始认真使用 MVC 框架。我会在需要时逐步添加模型和仓库功能。

在本节中，我将创建一个控制器和一个操作方法，用于显示仓库中产品的详细信息。目前，这些数据仅来自模拟仓库，但稍后我会解决这个问题。我还会设置一个初始的*路由配置*，以便 MVC 知道如何将对应用程序的请求映射到我创建的控制器。

## 添加控制器

右键单击 `SportsStore.WebUI` 项目中的 `Controllers` 文件夹，从弹出菜单中选择“添加”![image](img/arrow.jpg) ->“控制器”。选择“MVC 5 控制器 - 空”选项，单击“添加”按钮，并将名称设置为 `ProductController`。再次单击“添加”按钮，Visual Studio 将创建一个名为 `ProductController.cs` 的新类文件，你需要将其编辑为与清单 7-6 一致。

**清单 7-6.** `ProductController.cs` 文件的初始内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class ProductController : Controller {
        private IProductRepository repository;

public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }
    }
}
```

除了移除 `Index` 操作方法外，我还添加了一个构造函数，该构造函数声明了对 `IProductRepository` 接口的依赖。这将使 Ninject 在实例化控制器类时，为产品仓库注入依赖项。我还导入了 `SportsStore.Domain` 命名空间，这样在引用仓库和模型类时就不需要再使用完全限定名称了。接下来，我添加了一个名为 `List` 的操作方法，它将渲染一个显示完整产品列表的视图，如清单 7-7 所示。

**清单 7-7.** 向 `ProductController.cs` 文件添加操作方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class ProductController : Controller {
        private IProductRepository repository;

public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

public ViewResult List() {
            return View(repository.Products);
        }
    }
}
```

像这样调用 `View` 方法（不指定视图名称）会告知框架渲染该操作方法的默认视图。将 `Product` 对象的 `List` 传递给 `View` 方法，为框架提供了数据，以便在强类型视图中填充 `Model` 对象。

### 添加布局、视图启动文件和视图

现在我需要为 `List` 操作方法添加默认视图。右键单击 `HomeController` 类中的 `List` 操作方法，从弹出菜单中选择“添加视图”。将视图名称设置为 `List`，模板设置为“空”，并为模型类选择 `Product`，如图 7-5 所示。确保选中“使用布局页”复选框，然后单击“添加”按钮创建视图。

![9781430265290_Fig07-05.jpg](img/9781430265290_Fig07-05.jpg)

图 7-5. 添加 `Views/Product/List.cshtml` 视图

单击“添加”按钮后，Visual Studio 会创建 `List.cshtml` 文件，同时还会创建 `_ViewStart.cshtml` 文件和 `Shared/_Layout.cshtml` 文件。这是一个有用的功能，但按照微软默认内容的风格，`_Layout.cshtml` 文件包含了一些我不需要也不想要的模板内容。请编辑布局文件，使其与清单 7-8 中的内容一致。

**清单 7-8.** 编辑 `_Layout.cshtml` 文件

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@ViewBag.Title</title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

### 渲染视图数据

虽然我将视图的模型类型设置为 `Product` 类，但实际上我需要处理的是 `IEnumerable<Product>`，这正是 `Product` 控制器从仓库获取并传递给视图的数据类型。在清单 7-9 中，你可以看到我编辑了 `@model` 表达式，并添加了一些 HTML 和 Razor 表达式来显示产品的详细信息。

**清单 7-9.** 编辑 `List.cshtml` 文件

```
@using SportsStore.Domain.Entities
@model IEnumerable<Product>

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

我还更改了页面标题。请注意，我不需要使用 Razor 的 `@:` 表达式来显示视图数据。这是因为代码体中的每一行内容要么是 Razor 指令，要么以 HTML 元素开头。

![image](img/sq.jpg) **提示** 我使用 `ToString("c")` 方法将 `Price` 属性转换为字符串，该方法会根据服务器上生效的区域设置将数值渲染为货币格式。例如，如果服务器设置为 en-US，那么 `(1002.3).ToString("c")` 将返回 `$1,002.30`；但如果服务器设置为 en-GB，则相同的方法将返回 `£1,002.30`。你可以通过在 `Web.config` 文件的 `<system.web>` 节点中添加如下配置来更改服务器的区域设置：`<globalization culture="en-GB" uiCulture="en-GB" />`。

### 设置默认路由

我需要告诉 MVC 框架，应将发往应用程序根 URL（[`mysite/`](http://mysite/)）的请求路由到 `ProductController` 类中的 `List` 操作方法。为此，我编辑了 `App_Start/RouteConfig.cs` 文件中 `RegisterRoutes` 方法内的语句，如清单 7-10 所示。

**清单 7-10.** 在 `RouteConfig.cs` 文件中添加默认路由

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace SportsStore.WebUI {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Product", action = "List",
                    id = UrlParameter.Optional }
            );
        }
    }
}
```



你可以看到以粗体显示的变更。将 `Home` 改为 `Product`，将 `Index` 改为 `List`，如清单所示。我将在第 15 章和第 16 章中详细介绍 ASP.NET 路由功能。目前，只需知道此更改会将默认 URL 的请求定向到 `Product` 控制器中的 `List` 操作方法即可。

![image](img/sq.jpg) **提示** 请注意，我在清单 7-10 中将控制器的值设置为 `Product`，而不是类名 `ProductController`。这是 ASP.NET MVC 命名方案的一部分，其中控制器类*始终*以 `Controller` 结尾，但在引用该类时需省略名称的这一部分。

## 运行应用程序

所有基础工作已就绪。我有了一个控制器，其中包含一个操作方法，当请求默认 URL 时，MVC 框架将调用该方法。该操作方法依赖于存储库接口的模拟实现，该实现会生成一些简单的测试数据。控制器将测试数据传递给我与该操作方法关联的视图，视图会显示每个产品详细信息的简单列表。你可以通过运行应用程序来查看结果，如图 7-6 所示。如果未得到图中的结果，请检查你是否已导航到根 URL，而不是指向其他操作方法的 URL。

![9781430265290_Fig07-06.jpg](img/9781430265290_Fig07-06.jpg)

图 7-6. 查看基本应用程序功能

这是 ASP.NET MVC 框架的典型开发模式。最初需要投入时间进行所有设置，然后应用程序的基本功能就会快速组合在一起。

## 更轻松的调试

当你从“调试”菜单运行项目时，Visual Studio 会创建一个新的浏览器窗口来显示应用程序，这可能需要几秒钟。你可以使用一些技巧来加快此过程。

如果你正在编辑视图文件而不是类文件，则可以在调试器运行时在 Visual Studio 中进行更改。当你想查看更改效果时，重新加载浏览器窗口即可。ASP.NET 会将你的视图重新编译为类并立即显示更改。当调试器运行时，Visual Studio 不允许你编辑类文件或在解决方案资源管理器中对项目进行某些类型的更改，因此此技巧在你微调应用程序生成的 HTML 的样式和细节时最为有用。

Visual Studio 2013 包含一个名为 *browser link* 的新功能，它允许你打开多个浏览器窗口，并从 Visual Studio 菜单栏重新加载它们。我将在第 14 章中演示此功能。

最后一种替代方案是，你可以将应用程序保持在一个独立的浏览器窗口中打开。为此（假设你已至少启动过一次调试器），请右键单击系统托盘中的 IIS Express 图标，然后从弹出菜单中选择应用程序的 URL。完成更改后，在 Visual Studio 中按 `F6` 或选择“生成”![image](img/arrow.jpg)“生成解决方案”来编译解决方案，然后切换到浏览器窗口并重新加载网页。

## 准备数据库

我已经可以显示包含产品详细信息的简单视图，但我显示的是模拟的 `IProductRepository` 返回的测试数据。在实现真正的存储库之前，我需要设置一个数据库并用一些数据填充它。

我将使用 SQL Server 作为数据库，并使用实体框架（EF）访问数据库，EF 是 Microsoft.NET ORM 框架。ORM 框架通过常规的 C# 对象呈现关系数据库的表、列和行。我在第 6 章中提到过，LINQ 可以处理不同的数据源，实体框架就是其中之一。稍后你将看到这如何简化事情。

![image](img/sq.jpg) **注意** 这是一个你可以从多种工具和技术中进行选择的领域。不仅有各种不同的关系数据库可用，你还可以使用对象存储库、文档存储以及一些深奥的替代方案。还有其他 .NET ORM 框架，每个框架采用的方法略有不同：这些变体可能更适合你的项目。

我使用实体框架有几个原因：它简单易用，易于启动和运行；与 LINQ 的集成是一流的（我喜欢使用 LINQ）；而且它本身很好。早期版本有点时好时坏，但当前版本优雅且功能丰富。

### 创建数据库

Visual Studio 和 SQL Server 的一个不错的功能是 *LocalDB* 功能，它是专门为开发人员设计的、无需管理的核心 SQL Server 功能实现。使用此功能，我可以在构建项目时跳过设置数据库的过程，然后部署到完整的 SQL Server 实例。大多数 MVC 应用程序都部署到由专业管理员运行的主机环境中，因此 LocalDB 功能意味着数据库配置可以留给 DBA 处理，而开发人员可以继续编码。LocalDB 功能随 Visual Studio Express 2013 for Web 自动安装，但如果你愿意，也可以直接从 [www.microsoft.com/sqlserver](http://www.microsoft.com/sqlserver) 下载。

第一步是在 Visual Studio 中创建数据库连接。从“视图”菜单打开“服务器资源管理器”窗口，然后单击“连接到数据库”按钮（它看起来像一个带有绿色加号的电源线）。

你将看到“选择数据源”对话框。选择 Microsoft SQL Server 选项，如图 7-7 所示，然后单击“继续”按钮。（Visual Studio 会记住你做出的选择，因此如果你已在另一个项目中创建过数据库连接，则不会看到此窗口。）

![9781430265290_Fig07-07.jpg](img/9781430265290_Fig07-07.jpg)

图 7-7. 选择数据源

接下来，你将看到“添加连接”对话框。将服务器名称设置为 `(localdb)\v11.0`。这是一个特殊名称，表示你要使用 LocalDB 功能。选中“使用 Windows 身份验证”选项，并将数据库名称设置为 `SportsStore`，如图 7-8 所示。

![9781430265290_Fig07-08.jpg](img/9781430265290_Fig07-08.jpg)

图 7-8. 设置 SportsStore 数据库

![image](img/sq.jpg) **提示** 如果你没有看到“选择数据源”对话框，可以单击“添加连接”对话框右上角的“更改”按钮。

单击“确定”按钮，Visual Studio 将提示你创建新数据库：单击“是”继续。服务器资源管理器窗口的“数据连接”部分将出现一个新项，你可以展开它以查看数据库的不同方面，如图 7-9 所示。你应该会看到类似的内容，但数据库连接的名称会有所不同，因为它会包含本地 PC 的名称（我的工作站名称是 tiny）。

![9781430265290_Fig07-09.jpg](img/9781430265290_Fig07-09.jpg)

图 7-9. 服务器资源管理器窗口中显示的 LocalDB 数据库

### 定义数据库架构



### 创建数据库表

正如我在本章开头所解释的，我对 SportsStore 应用程序的关注点集中在 MVC 框架开发过程上，这意味着要尽可能保持应用程序所依赖的其他组件的简单性。我不想深入探讨数据库设计和 Entity Framework 的详细内容，只限于演示如何将数据传入和传出应用程序所需的内容。这些主题本身就很庞大，并且不属于 ASP.NET 或 MVC 框架的范畴。

考虑到这一点，我将使用一个只包含一个表的数据库。当然，这并不是真实电子商务网站构建数据的方式，但本节的重要内容是关于仓储模式以及如何使用它来存储和检索数据，而不是数据库的结构。

要创建数据库表，请在服务器资源管理器窗口中右键单击新的 SportsStore 数据库的 `Tables` 项，然后选择 `Add New Table`，如图 7-10 所示。

![9781430265290_Fig07-10.jpg](img/9781430265290_Fig07-10.jpg)

**图 7-10** 添加新表

Visual Studio 将显示一个用于创建新表的设计器窗口。您可以使用设计器的可视化部分创建新的数据库表，但我将使用 T-SQL 部分，因为它是一种更简洁、更准确的方式来描述本书中所需的表规范。输入清单 7-11 中所示的 SQL 语句，然后单击表设计窗口左上角的 `Update` 按钮。

**清单 7-11** 在 SportsStore 数据库中创建表的 SQL 语句

```sql
CREATE TABLE Products
(
    [ProductID] INT NOT NULL PRIMARY KEY IDENTITY,
    [Name] NVARCHAR(100) NOT NULL,
    [Description] NVARCHAR(500) NOT NULL,
    [Category] NVARCHAR(50) NOT NULL,
    [Price] DECIMAL(16, 2) NOT NULL
)
```

此语句创建一个名为 `Products` 的表，该表包含我在本章前面定义的 `Product` 模型类中不同属性的列。

![image](img/sq.jpg) **提示** 为 `ProductID` 列设置 `IDENTITY` 属性意味着当我向此表添加数据时，SQL Server 将生成唯一的主键值。在 Web 应用程序中使用数据库时，由于用户请求并发到达，生成唯一主键可能很困难。通过启用此功能，我可以存储新的表行，并依赖 SQL Server 来生成唯一值。

单击 `Update` 按钮后，Visual Studio 将显示该语句效果的摘要，如图 7-11 所示。

![9781430265290_Fig07-11.jpg](img/9781430265290_Fig07-11.jpg)

**图 7-11** SQL 语句效果的摘要

单击 `Update Database` 按钮执行 SQL 并在数据库中创建 `Products` 表。如果您单击服务器资源管理器窗口中的 `Refresh` 按钮，您将看到更新的效果。`Tables` 部分显示了新的 `Product` 表以及每一行的详细信息。

![image](img/sq.jpg) **提示** 更新数据库后，您可以关闭 `dbo.Products` 窗口。Visual Studio 会提供保存用于创建数据库的 SQL 脚本的机会。您不需要为本章保存脚本，但在实际项目中，如果需要配置多个数据库，保存脚本会很有用。

### 向数据库添加数据

我将向数据库添加数据，以便在添加第 11 章中的目录管理功能之前有一些数据可以使用。

在服务器资源管理器窗口中，展开 SportsStore 数据库的 `Tables` 项，右键单击 `Products` 表，然后选择 `Show Table Data`。输入图 7-12 中所示的数据。您可以使用 `Tab` 键在行之间移动。在每行的末尾，按 `Tab` 键将移动到下一行并更新数据库中的数据。

![9781430265290_Fig07-12.jpg](img/9781430265290_Fig07-12.jpg)

**图 7-12** 向 Products 表添加数据

![image](img/sq.jpg) **注意** 您必须将 `ProductID` 列留空。它是一个标识列，因此当您按 `Tab` 键移动到下一行时，SQL Server 将生成一个唯一值。

我在表 7-3 中列出了产品详细信息，以防您无法从图中看清细节。如果您没有完全按照我的方式输入所有详细信息，这并不重要，尽管在创建 SportsStore 应用程序其余部分的过程中，您会看到与我显示的结果不同的结果。

**表 7-3** Products 表的数据

![table7-3.jpg](img/table7-3.jpg)

### 创建 Entity Framework 上下文

最新版本的 Entity Framework 包含一个名为 *code-first* 的出色功能。其思想是，我可以在模型中定义类，然后从这些类生成数据库。

这对于绿地开发项目来说非常棒，但这种情况很少见。相反，我将向您展示 code-first 的一种变体，即将模型类与现有数据库关联。在 Visual Studio 中选择 `Tools` → `Library Package Manager` → `Package Manager Console` 打开 NuGet 命令行，然后输入以下命令：

```
Install-Package EntityFramework -projectname SportsStore.Domain
Install-Package EntityFramework -projectname SportsStore.WebUI
```

![image](img/sq.jpg) **提示** 您可能会在包管理器控制台中看到错误，提示无法创建 *绑定重定向*。您可以安全地忽略这些警告。

此命令将 Entity Framework 包添加到解决方案中。我需要在 `Domain` 和 `WebUI` 项目中安装相同的包，以便在 `Domain` 项目中创建访问数据库的类，并在 `WebUI` 项目中访问数据库。

下一步是创建一个*上下文*类，将模型与数据库关联起来。在 `SportsStore.Domain` 项目中创建一个名为 `Concrete` 的新文件夹，并在其中添加一个名为 `EFDbContext.cs` 的新类文件。编辑类文件的内容，使其与清单 7-12 匹配。

**清单 7-12** `EFDbContext.cs` 文件的内容

```csharp
using SportsStore.Domain.Entities;
using System.Data.Entity;

namespace SportsStore.Domain.Concrete {

public class EFDbContext : DbContext {
        public DbSet<Product> Products { get; set; }
    }
}
```

为了利用 code-first 功能，我需要创建一个派生自 `System.Data.Entity.DbContext` 的类。然后，此类会自动为数据库中我想要处理的每个表定义一个属性。

属性的名称指定了表，`DbSet` 结果的类型参数指定了 Entity Framework 应用于表示该表中行的模型类型。在本例中，属性名称是 `Products`，类型参数是 `Product`，这意味着 Entity Framework 应使用 `Product` 模型类型来表示 `Products` 表中的行。

接下来，我需要告诉 Entity Framework 如何连接到数据库，方法是在 `SportsStore.WebUI` 项目的 `Web.config` 文件中添加一个与上下文类同名的数据库连接字符串，如清单 7-13 所示。

**清单 7-13** 在 `Web.config` 文件中添加数据库连接

```xml
<?xml version="1.0" encoding="utf-8"?>
```



```xml
<configuration>
  <connectionStrings>
    <add name="EFDbContext" connectionString="Data Source=(localdb)\v11.0;Initial
        Catalog=SportsStore;Integrated Security=True"
        providerName="System.Data.SqlClient"/>
  </connectionStrings>

  <appSettings>
    <add key="webpages:Version" value="3.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  </appSettings>
  <system.web>
    <compilation debug="true" targetFramework="4.5.1" />
    <httpRuntime targetFramework="4.5.1" />
  </system.web>
</configuration>
```

![image](img/sq.jpg) **提示** 请注意，我在这里切换了项目。我在 `SportsStore.Domain` 项目中定义了模型和仓储逻辑，但数据库连接信息放在了 `SportsStore.WebUI` 项目的 `Web.config` 文件中。

![image](img/sq.jpg) **警告** 为了适应页面排版，我不得不将 `connectionString` 属性的值拆分成多行，但在 `Web.config` 文件中，必须将所有内容放在同一行。

在 `Web.config` 文件的 `connectionsStrings` 部分中，还会有另一个 `add` 元素。Visual Studio 默认会创建此元素，你可以忽略它，或者像我一样，将其从 `Web.config` 文件中删除。

## 创建产品仓储

剩下的工作就是在 `SportsStore.Domain` 项目的 `Concrete` 文件夹中添加一个名为 `EFProductRepository.cs` 的类文件。编辑你的类文件，使其与清单 7-14 一致。

***清单 7-14***。`EFProductRepostory.cs` 文件的内容

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Collections.Generic;

namespace SportsStore.Domain.Concrete {

public class EFProductRepository : IProductRepository {
        private EFDbContext context = new EFDbContext();

public IEnumerable<Product> Products {
            get { return context.Products; }
        }
    }
}
```

这就是仓储类。它实现了 `IProductRepository` 接口，并使用 `EFDbContext` 的实例通过 Entity Framework 从数据库中检索数据。随着我为仓储添加功能，你将看到我如何使用 Entity Framework（以及它有多么简单）。

为了使用新的仓储类，我需要编辑 Ninject 绑定，将模拟仓储替换为真实仓储的绑定。编辑 `SportsStore.WebUI` 项目中的 `NinjectDependencyResolver.cs` 类文件，使 `AddBindings` 方法看起来像清单 7-15 所示。

***清单 7-15***。在 `NinjectDependencyResolver.cs` 文件中添加真实仓储绑定

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using Moq;
using Ninject;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Concrete;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Infrastructure {

public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

public NinjectDependencyResolver(IKernel kernelParam) {
            kernel = kernelParam;
            AddBindings();
        }

public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

private void AddBindings() {
            kernel.Bind<IProductRepository>().To<EFProductRepository>();
        }
    }
}
```

新的绑定以粗体显示。它告诉 Ninject 创建 `EFProductRepository` 类的实例，以服务对 `IProductRepository` 接口的请求。现在剩下的就是再次运行应用程序。图 7-13 显示了结果，表明应用程序正在从数据库获取产品数据，而不是模拟仓储。

![9781430265290_Fig07-13.jpg](img/9781430265290_Fig07-13.jpg)

图 7-13。实现真实仓储的结果

![image](img/sq.jpg) **提示** 如果在启动项目时遇到 `System.ArgumentException` 错误，则说明你在 `Web.config` 文件中将数据库连接的详细信息拆分成了两行。详情请参阅上一节。

这种让 Entity Framework 将 SQL Server 数据库呈现为一系列模型对象的方法简单易用，并且使我能够将注意力集中在 MVC 框架上。当然，我跳过了 Entity Framework 如何运作以及大量可用配置选项的许多细节。我非常喜欢 Entity Framework，建议你花些时间深入了解它。一个很好的起点是微软的 Entity Framework 网站：[`msdn.microsoft.com/data/ef`](http://msdn.microsoft.com/data/ef)。

## 添加分页功能

从图 7-13 可以看出，`List.cshtml` 视图将数据库中的所有产品显示在一个页面上。在本节中，我将添加对分页的支持，以便视图每页显示一定数量的产品，用户可以在页面之间切换以查看整个目录。为此，我将在 `Product` 控制器的 `List` 方法中添加一个参数，如清单 7-16 所示。

***清单 7-16***。在 `ProductController.cs` 文件的 `List` 操作方法中添加分页支持

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

public ViewResult List(int page = 1) {
            return View(repository.Products
                .OrderBy(p => p.ProductID)
                .Skip((page - 1) * PageSize)
                .Take(PageSize));
        }
    }
}
```

`PageSize` 字段指定我希望每页显示四个产品。稍后我会回来用更好的机制替换它。我为 `List` 方法添加了一个*可选参数*。这意味着，如果我调用该方法时不带参数（`List()`），则我的调用会被视为提供了参数定义中指定的值（`List(1)`）。其效果是，当 MVC 框架不带参数调用该操作方法时，它会显示第一页的产品。在操作方法的主体中，我获取 `Product` 对象，按主键排序，跳过当前页开始之前的产品，并获取由 `PageSize` 字段指定数量的产品。

### 单元测试：分页

我可以通过创建模拟仓储，将其注入 `ProductController` 类的构造函数，然后调用 `List` 方法请求特定页面来对分页功能进行单元测试。然后，我可以将获得的 `Product` 对象与模拟实现中的测试数据所期望的结果进行比较。有关如何设置单元测试的详细信息，请参阅第 6 章。以下是我为此目的创建的单元测试，位于 `SportsStore.UnitTests` 项目的 `UnitTest1.cs` 文件中：
```


```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;

namespace SportsStore.UnitTests {
    [TestClass]
    public class UnitTest1 {
        [TestMethod]
        public void Can_Paginate() {
            // 准备
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"},
                new Product {ProductID = 3, Name = "P3"},
                new Product {ProductID = 4, Name = "P4"},
                new Product {ProductID = 5, Name = "P5"}
            });
            ProductController controller = new ProductController(mock.Object);
            controller.PageSize = 3;
            // 执行
            IEnumerable<Product> result =
                (IEnumerable<Product>)controller.List(2).Model;
            // 断言
            Product[] prodArray = result.ToArray();
            Assert.IsTrue(prodArray.Length == 2);
            Assert.AreEqual(prodArray[0].Name, "P4");
            Assert.AreEqual(prodArray[1].Name, "P5");
        }
    }
}
```

注意从控制器方法返回的数据是多么容易获取。我调用结果的 `Model` 属性来获取在 `List` 方法中生成的 `IEnumerable<Product>` 序列。然后我检查数据是否符合预期。在这个例子中，我使用 LINQ 的 `ToArray` 扩展方法将序列转换为数组，并检查了长度和各个对象的值。

### 显示页面链接

如果你运行应用程序，你会看到页面上只显示了四个项目。如果你想查看另一页，可以在 URL 末尾附加查询字符串参数，如下所示：

```
http://localhost:51280/?page=2
```

你需要更改 URL 的端口部分，以匹配你的 ASP.NET 开发服务器正在运行的端口。使用这些查询字符串，你可以浏览产品目录。

当然，客户无法知道这些查询字符串参数的存在，即使知道，他们也不会想用这种方式导航。相反，我需要在每个产品列表的底部渲染一些页面链接，以便客户可以在页面之间导航。为此，我将实现一个可重用的 HTML 辅助方法，类似于我在第 2 章中使用的 `Html.TextBoxFor` 和 `Html.BeginForm` 方法。该辅助方法将生成我所需的导航链接的 HTML 标记。

### 添加视图模型

为了支持 HTML 辅助方法，我将向视图传递关于可用页数、当前页以及仓库中产品总数的信息。最简单的方法是创建一个视图模型，我在第 3 章中简要介绍过。将清单 7-17 中所示的名为 `PagingInfo` 的类添加到 `SportsStore.WebUI` 项目的 `Models` 文件夹中。

**清单 7-17**. `PagingInfo.cs` 文件的内容

```csharp
using System;

namespace SportsStore.WebUI.Models {

public class PagingInfo {
        public int TotalItems { get; set; }
        public int ItemsPerPage { get; set; }
        public int CurrentPage { get; set; }

public int TotalPages {
            get { return (int)Math.Ceiling((decimal)TotalItems / ItemsPerPage); }
        }
    }
}
```

视图模型不是领域模型的一部分。它只是一个用于在控制器和视图之间传递数据的便捷类。为了强调这一点，我将这个类放在 `SportsStore.WebUI` 项目中，以使其与领域模型类分开。

### 添加 HTML 辅助方法

现在有了视图模型，我可以实现 HTML 辅助方法了，我将其命名为 `PageLinks`。在 `SportsStore.WebUI` 项目中创建一个名为 `HtmlHelpers` 的新文件夹，并添加一个名为 `PagingHelpers.cs` 的新类文件，其内容如清单 7-18 所示。

**清单 7-18**. `PagingHelpers.cs` 类文件的内容

```csharp
using System;
using System.Text;
using System.Web.Mvc;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.HtmlHelpers {

public static class PagingHelpers {

public static MvcHtmlString PageLinks(this HtmlHelper html,
                                              PagingInfo pagingInfo,
                                              Func<int, string> pageUrl) {

StringBuilder result = new StringBuilder();
            for (int i = 1; i <= pagingInfo.TotalPages; i++) {
                TagBuilder tag = new TagBuilder("a");
                tag.MergeAttribute("href", pageUrl(i));
                tag.InnerHtml = i.ToString();
                if (i == pagingInfo.CurrentPage) {
                    tag.AddCssClass("selected");
                    tag.AddCssClass("btn-primary");
                }
                tag.AddCssClass("btn btn-default");
                result.Append(tag.ToString());
            }
            return MvcHtmlString.Create(result.ToString());
        }
    }
}
```

`PageLinks` 扩展方法使用 `PagingInfo` 对象中提供的信息生成一组页面链接的 HTML。`Func` 参数接受一个委托，用于生成查看其他页面的链接。

### 单元测试：创建页面链接

为了测试 `PageLinks` 辅助方法，我使用测试数据调用该方法，并将结果与预期的 HTML 进行比较。单元测试方法如下：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;
using SportsStore.WebUI.Models;
using SportsStore.WebUI.HtmlHelpers;

namespace SportsStore.UnitTests {
    [TestClass]
    public class UnitTest1 {

[TestMethod]
        public void Can_Paginate() {
            // ...为简洁起见，省略了语句...
        }

[TestMethod]
        public void Can_Generate_Page_Links() {
            // 准备 - 定义一个 HTML 辅助对象 - 我们需要这样做
            // 以便应用扩展方法
            HtmlHelper myHelper = null;
            // 准备 - 创建 PagingInfo 数据
            PagingInfo pagingInfo = new PagingInfo {
                CurrentPage = 2,
                TotalItems = 28,
                ItemsPerPage = 10
            };

// 准备 - 使用 lambda 表达式设置委托
            Func<int, string> pageUrlDelegate = i => "Page" + i;

// 执行
            MvcHtmlString result = myHelper.PageLinks(pagingInfo, pageUrlDelegate);

// 断言
            Assert.AreEqual(@"<a class=""btn btn-default"" href=""Page1"">1</a>"
       + @"<a class=""btn btn-default btn-primary selected"" href=""Page2"">2</a>"
                + @"<a class=""btn btn-default"" href=""Page3"">3</a>",
                result.ToString());
        }
    }
}
```

这个测试通过使用包含双引号的字符串字面量来验证辅助方法的输出。C# 完全能够处理这样的字符串，只要字符串以 `@` 为前缀，并使用两组双引号（`""`）代替一组双引号。你必须记住不要将字符串字面量分成单独的行，除非你要比较的字符串也做了同样的拆分。例如，我在测试方法中使用的字面量因为印刷页面宽度较窄而换行成了两行。我没有添加换行符；如果我添加了，测试就会失败。



扩展方法仅在包含它的命名空间在作用域内时可用。在代码文件中，这通过`using`语句实现；但对于 Razor 视图，必须在`Web.config`文件中添加配置条目，或在视图本身中添加`@using`语句。令人困惑的是，Razor MVC 项目中有两个`Web.config`文件：主文件位于应用程序项目的根目录，而视图专用文件位于`Views`文件夹中。我需要修改的是`Views/web.config`文件，如清单 7-19 所示。

**清单 7-19**：将 HTML 辅助方法命名空间添加到`Views/web.config`文件

```
...
  <system.web.webPages.razor>
    <host factoryType="System.Web.Mvc.MvcWebRazorHostFactory, System.Web.Mvc, Version=5.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />
    <pages pageBaseType="System.Web.Mvc.WebViewPage">
      <namespaces>
        <add namespace="System.Web.Mvc" />
        <add namespace="System.Web.Mvc.Ajax" />
        <add namespace="System.Web.Mvc.Html" />
        <add namespace="System.Web.Routing" />
        <add namespace="SportsStore.WebUI" />
        <add namespace="SportsStore.WebUI.HtmlHelpers"/>
      </namespaces>
    </pages>
  </system.web.webPages.razor>
...
```

我在 Razor 视图中引用的每个命名空间都需要显式使用，要么在`web.config`文件中声明，要么通过`@using`表达式应用。

### 添加视图模型数据

我尚未准备好使用 HTML 辅助方法。我仍需向视图提供`PagingInfo`视图模型类的实例。我可以通过视图包功能实现这一点，但我更倾向于将所有要从控制器发送到视图的数据封装在单个视图模型类中。为此，我在`SportsStore.WebUI`项目的`Models`文件夹中添加了一个名为`ProductsListViewModel.cs`的类文件。清单 7-20 显示了新文件的内容。

**清单 7-20**：`ProductsListViewModel.cs`文件的内容

```
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {
    public class ProductsListViewModel {

public IEnumerable<Product> Products { get; set; }
        public PagingInfo PagingInfo { get; set; }
    }
}
```

我可以更新`ProductController`类中的`List`操作方法，使用`ProductsListViewModel`类向视图提供页面上要显示的产品详情和分页详情，如清单 7-21 所示。

**清单 7-21**：更新`ProductController.cs`文件中的`List`方法

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

public ViewResult List(int page = 1) {
            ProductsListViewModel model = new ProductsListViewModel {
                Products = repository.Products
                .OrderBy(p => p.ProductID)
                .Skip((page - 1) * PageSize)
                .Take(PageSize),
                PagingInfo = new PagingInfo {
                    CurrentPage = page,
                    ItemsPerPage = PageSize,
                    TotalItems = repository.Products.Count()
                }
            };
            return View(model);
        }
    }
}
```

这些更改将`ProductsListViewModel`对象作为模型数据传递给视图。

### 单元测试：页面模型视图数据

我需要确保控制器向视图发送正确的分页数据。以下是我添加到测试项目中的单元测试，用于验证这一点：

```
...
[TestMethod]
public void Can_Send_Pagination_View_Model() {

// Arrange
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    });

// Arrange
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

// Act
    ProductsListViewModel result = (ProductsListViewModel)controller.List(2).Model;

// Assert
    PagingInfo pageInfo = result.PagingInfo;
    Assert.AreEqual(pageInfo.CurrentPage, 2);
    Assert.AreEqual(pageInfo.ItemsPerPage, 3);
    Assert.AreEqual(pageInfo.TotalItems, 5);
    Assert.AreEqual(pageInfo.TotalPages, 2);
}
...
```

我还需要修改之前包含在`Can_Paginate`方法中的分页单元测试。它依赖于`List`操作方法返回一个`ViewResult`，其`Model`属性是`Product`对象的序列，但我已将该数据包装在另一个视图模型类型中。以下是修改后的测试：

```
...
[TestMethod]
public void Can_Paginate() {

// Arrange
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    });
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

// Act
    ProductsListViewModel result = (ProductsListViewModel)controller.List(2).Model;

// Assert
    Product[] prodArray = result.Products.ToArray();
    Assert.IsTrue(prodArray.Length == 2);
    Assert.AreEqual(prodArray[0].Name, "P4");
    Assert.AreEqual(prodArray[1].Name, "P5");
}
...
```

鉴于这两个测试方法之间存在大量重复，我通常会创建一个通用的设置方法。但由于我是在像这样的独立侧边栏中提供单元测试，我将保持所有内容分离，以便您能独立查看每个测试。

视图当前期望一个`Product`对象的序列，因此我需要更新`List.cshtml`文件，如清单 7-22 所示，以处理新的视图模型类型。

**清单 7-22**：更新`List.cshtml`文件

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model.Products) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

我已更改`@model`指令，告知 Razor 我现在正在处理不同的数据类型。我更新了`foreach`循环，使数据源为模型数据的`Products`属性。

### 显示页面链接

我已准备好将页面链接添加到`List`视图中。我创建了包含分页信息的视图模型，更新了控制器以将此信息传递给视图，并更改了`@model`指令以匹配新的模型视图类型。剩下的工作就是从视图中调用 HTML 辅助方法，您可以在清单 7-23 中看到。

**清单 7-23**：在`List.cshtml`文件中调用 HTML 辅助方法

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model.Products) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```



```html
<div>
    @Html.PageLinks(Model.PagingInfo, x => Url.Action("List", new { page = x }))
</div>
```

如果运行应用程序，你将看到新的页面链接，如图 7-14 所示。样式仍然很基础，我将在本章稍后部分进行修复。目前重要的是，这些链接能让用户在目录中逐页浏览，并查看待售商品。

![9781430265290_Fig07-14.jpg](img/9781430265290_Fig07-14.jpg)

图 7-14 显示页面导航链接

## 为什么不用 GridView？

如果你之前使用过 ASP.NET，可能会觉得为了一个不起眼的结果做了大量工作。我花了大量篇幅才得到一个页面列表。如果使用 Web Forms，我本可以直接将 `Products` 数据库表连接到 ASP.NET Web Forms 的 `GridView` 或 `ListView` 控件，开箱即用地完成同样的事情。

本章所完成的工作可能看起来不多，但这与将控件拖放到设计界面上截然不同。首先，我正在构建一个具有合理且可维护架构的应用程序，该架构涉及适当的关注点分离。与 `ListView` 控件最简单的用法不同，我没有将 UI 和数据库直接耦合：那种方法虽然能快速见效，但随着时间的推移会带来痛苦和麻烦。其次，我在开发过程中一直在创建单元测试，这些测试让我能够以一种自然的方式验证应用程序的行为，而这在使用复杂的 Web Forms 控件时几乎是不可能的。最后，请记住，本章大部分内容都用于创建构建应用程序所需的基础设施。例如，我只需要定义和实现一次仓库，现在我已经完成了，接下来就能快速轻松地构建和测试新功能，后续章节将展示这一点。

当然，这些并不否定 Web Forms 能够提供的即时结果，但正如我在第 3 章中解释的那样，这种即时性是有代价的，在大型复杂项目中可能会变得昂贵且痛苦。

## 改进 URL

页面链接已经可以工作，但它们仍然使用查询字符串向服务器传递页面信息，如下所示：

```
http://localhost/?page=2
```

我通过创建一个遵循*可组合 URL* 模式的方案来创建更具吸引力的 URL。可组合 URL 对用户来说是有意义的，例如：

```
http://localhost/Page2
```

MVC 使得在应用程序中更改 URL 方案变得容易，因为它使用了 ASP.NET 的*路由*功能。我只需要在 `RouteConfig.cs` 文件的 `RegisterRoutes` 方法中添加一条新路由即可，该文件位于 `SportsStore.WebUI` 项目的 `App_Start` 文件夹中。你可以在清单 7-24 中看到我对该文件所做的更改。

***清单 7-24*** 向 `RouteConfig.cs` 文件添加新路由

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace SportsStore.WebUI {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: null,
                url: "Page{page}",
                defaults: new { Controller = "Product", action = "List" }
            );

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Product", action = "List",
                    id = UrlParameter.Optional }
            );
        }
    }
}
```

重要的是，你必须将此路由添加到文件中已有的默认路由之前。正如你将在第 15 章中看到的，路由系统会按照路由列出的顺序进行处理，我需要新路由优先于现有路由。

这是更改产品分页 URL 方案所需的唯一修改。MVC 框架和路由功能紧密集成，因此应用程序会自动在 `Url.Action` 方法（我在 `List.cshtml` 视图中使用它来生成页面链接）产生的结果中反映此类更改。如果现在路由对你来说难以理解，不必担心。我将在第 15 章和第 16 章中详细解释。

如果运行应用程序并导航到某个页面，你将看到新的 URL 方案生效，如图 7-15 所示。

![9781430265290_Fig07-15.jpg](img/9781430265290_Fig07-15.jpg)

图 7-15 浏览器中显示的新 URL 方案

## 样式化内容

我已经构建了大量基础设施，应用程序也开始成型，但我还没有关注它的外观。尽管本书并非关于设计或 CSS，但 SportsStore 应用程序的设计过于简陋，以至于削弱了其技术优势。在本节中，我将对此进行一些改进。我将实现一个经典的两栏布局，并带有页眉，如图 7-16 所示。

![9781430265290_Fig07-16.jpg](img/9781430265290_Fig07-16.jpg)

图 7-16 SportsStore 应用程序的设计目标

### 安装 Bootstrap 包

我将使用 Bootstrap 包来提供应用于应用程序的 CSS 样式。要安装 Bootstrap 包，请从 Visual Studio 的“工具”菜单中选择“库包管理器”![image](img/arrow.jpg)“包管理器控制台”。Visual Studio 将打开 NuGet 命令行。输入以下命令并按回车键：

```
Install-Package -version 3.0.0 bootstrap –projectname SportsStore.WebUI
```

这与我在第 2 章中使用的 NuGet 命令基本相同，只是添加了 `projectname` 参数，以确保 NuGet 将文件添加到正确的项目中。

![image](img/sq.jpg) **注意** 我再次使用 Bootstrap，但不会深入介绍该包提供的功能细节。有关 Bootstrap 以及 Microsoft 认可用于 MVC 框架的其他客户端库的完整详细信息，请参阅我于 2014 年由 Apress 出版的《Pro ASP.NET MVC 5 Client》一书。

### 将 Bootstrap 样式应用于布局

在第 5 章中，我解释了 Razor 布局的工作原理以及如何应用它们。当我为 `Product` 控制器创建 `List.cshtml` 视图时，我要求你勾选使用布局的选项，但将指定布局的框留空。这样做的效果是使用 `Views/_ViewStart.cshtml` 文件指定的布局，Visual Studio 在创建视图时自动生成了该文件。你可以在清单 7-25 中查看视图启动文件的内容。

***清单 7-25*** `_ViewStart.cshtml` 文件的内容

```
@{
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
```

`Layout` 属性的值指定视图将使用 `Views/Shared/_Layout.cshtml` 文件作为布局，除非它们显式指定了替代布局。我在本章前面重置了 `_Layout.cshtml` 文件的内容，以删除 Visual Studio 添加的模板内容，在清单 7-26 中，你可以看到我如何回到该文件，添加 Bootstrap CSS 文件并应用它定义的一些 CSS 样式。



***清单 7-26***. 将 Bootstrap CSS 应用于 `_Layout.cshtml` 文件

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <div class="navbar navbar-inverse" role="navigation">
        <a class="navbar-brand" href="#">SPORTS STORE</a>
    </div>
    <div class="row panel">
        <div id="categories" class="col-xs-3">
            稍后在此处放置一些有用的内容
        </div>
        <div class="col-xs-8">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

我已使用 `link` 元素将 `bootstrap.css` 和 `bootstrap-theme.css` 文件添加到布局中，并应用了各种 Bootstrap 类来创建一个简单的布局。我还需要修改 `List.cshtml` 文件，如清单 7-27 所示。

***清单 7-27***. 应用 Bootstrap 样式化 `List.cshtml` 文件

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model.Products) {
    <div class="well">
        <h3>
            <strong>@p.Name</strong>
            <span class="pull-right label label-primary">@p.Price.ToString("c")</span>
        </h3>
        <span class="lead"> @p.Description</span>
    </div>
}

<div class="btn-group pull-right">
    @Html.PageLinks(Model.PagingInfo, x => Url.Action("List", new { page = x }))
</div>
```

## 样式化元素的问题

MVC 应用程序生成的 HTML 元素来自各种来源（静态内容、Razor 表达式、HTML 辅助方法等），因此样式类会分散在整个项目中。如果这让你感到些许不适，那么你并非个例。将 CSS 样式与元素生成混在一起并非好主意，并且与贯穿 MVC 的分离无关功能的思想背道而驰。你可以通过根据元素在应用程序中的角色为其分配非 Bootstrap 类，然后使用像 jQuery 或 LESS 这样的库在你的自定义类和 Bootstrap 类之间进行映射来改善这种情况。

为了这个应用程序，我将保持简单，并接受将 Bootstrap 类嵌入到整个应用程序中，尽管这会使得将来更改样式的过程变得复杂。在真实项目中我不会这样做，但我知道这个示例应用程序不会进入维护阶段。

如果你运行该应用程序，你会看到我已经改善了外观——至少是稍微改善了一点——如图 图 7-17 所示。

![9781430265290_Fig07-17.jpg](img/9781430265290_Fig07-17.jpg)

图 7-17. 设计增强后的 SportsStore 应用程序

## 创建分部视图

作为本章的收尾技巧，我将重构应用程序以简化 `List.cshtml` 视图。我将创建一个*分部视图*，它是一个可以嵌入到另一个视图中的内容片段，有点像模板。分部视图包含在自己的文件中，并且可以在多个视图中重用，如果你需要在应用程序的多个位置渲染相同类型的数据，这有助于减少重复。

要添加分部视图，请在 `SportsStore.WebUI` 项目中右键单击 `/Views/Shared` 文件夹，然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“视图”。将视图名称设置为 `ProductSummary`，将模板设置为“空”，从模型类下拉列表中选择 `Product`，并勾选“创建为分部视图”复选框，如图 7-18 所示。

![9781430265290_Fig07-18.jpg](img/9781430265290_Fig07-18.jpg)

图 7-18. 创建分部视图

单击“添加”按钮，Visual Studio 将创建一个名为 `Views/Shared/ProductSummary.cshtml` 的分部视图文件。分部视图类似于常规视图，不同之处在于它生成的是 HTML 片段，而不是完整的 HTML 文档。如果你打开 `ProductSummary` 视图，你会看到它只包含模型视图指令，该指令设置为 `Product` 领域模型类。应用清单 7-28 中所示的更改。

***清单 7-28***. 向 `ProductSummary.cshtml` 文件添加标记

```
@model SportsStore.Domain.Entities.Product

<div class="well">
    <h3>
        <strong>@Model.Name</strong>
        <span class="pull-right label label-primary">@Model.Price.ToString("c")</span>
    </h3>
    <span class="lead"> @Model.Description</span>
</div>
```

现在我需要更新 `Views/Products/List.cshtml`，使其使用该分部视图。你可以在清单 7-29 中看到更改。

***清单 7-29***. 在 `List.cshtml` 文件中使用分部视图

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model.Products) {
    @Html.Partial("ProductSummary", p)
}

<div class="pager">
   @Html.PageLinks(Model.PagingInfo, x => Url.Action("List", new {page = x}))
</div>
```

我已将之前位于 `List.cshtml` 视图的 `foreach` 循环中的标记移到了新的分部视图中。我使用 `Html.Partial` 辅助方法调用该分部视图。参数是视图的名称和视图模型对象。像这样切换到分部视图是一种好的实践，但它不会改变应用程序的外观，如图 7-19 所示。

![9781430265290_Fig07-19.jpg](img/9781430265290_Fig07-19.jpg)

图 7-19. 应用分部视图

## 总结

在本章中，我构建了 SportsStore 应用程序的大部分核心基础设施。目前它还没有多少可以向客户展示的功能，但在幕后，已经有了领域模型的雏形，其中包含一个由 SQL Server 和 Entity Framework 支持的产品仓库。有一个单一的控制器 `ProductController`，它可以生成分页的产品列表，并且我已经设置了 DI 并定义了一个清晰友好的 URL 方案。

如果本章感觉像是做了很多准备工作但收益甚微，那么下一章将会平衡这种局面。既然基本结构已经就位，我们可以继续前进并添加所有面向客户的功能：按类别导航、购物车和结账流程。

# 第 8 章

![image](img/frontdot.jpg)

# SportsStore：导航

在上一章中，我设置了 SportsStore 应用程序的核心基础设施。现在我将利用该基础设施为应用程序添加功能，你将开始看到在基本管道上的投入是如何得到回报的。我将能够简单轻松地添加重要的面向客户的功能，并且在此过程中，你将看到 MVC 框架提供的一些额外功能。

## 添加导航控件

如果客户能够按类别浏览产品，SportsStore 应用程序将更加实用。我将分三个阶段完成此操作：

*   增强 `ProductController` 类中的 `List` 操作模型，使其能够过滤仓库中的 `Product` 对象。
*   重新审视并增强 URL 方案，并修改路由策略。
*   创建一个类别列表，该列表将放置在网站的侧边栏中，突出显示当前类别并链接到其他类别。

### 过滤产品列表



我将首先增强上一章添加到 `SportsStore.WebUI` 项目中的视图模型类 `ProductsListViewModel`。为了渲染侧边栏，我需要将当前类别传递给视图，这是一个很好的起点。清单 8-1 展示了我对 `ProductsListView.cs` 文件所做的更改。

**清单 8-1**。增强 `ProductsListView.cs` 文件

```
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {
    public class ProductsListViewModel {

public IEnumerable<Product> Products { get; set; }
        public PagingInfo PagingInfo { get; set; }
        public string CurrentCategory { get; set; }
    }
}
```

我添加了一个名为 `CurrentCategory` 的属性。下一步是更新 `Product` 控制器，以便 `List` 操作方法能够按类别筛选 `Product` 对象，并使用我添加到视图模型中的新属性来指示已选择了哪个类别。更改内容如清单 8-2 所示。

**清单 8-2**。在 `ProductController.cs` 文件的 `List` 操作方法中添加类别支持

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

public ViewResult List(string category , int page = 1) {
            ProductsListViewModel model = new ProductsListViewModel {
                Products = repository.Products
                    .Where(p => category == null || p.Category == category)
                    .OrderBy(p => p.ProductID)
                    .Skip((page - 1) * PageSize)
                    .Take(PageSize),
                PagingInfo = new PagingInfo {
                    CurrentPage = page,
                    ItemsPerPage = PageSize,
                    TotalItems = repository.Products.Count()
                },
                CurrentCategory = category
            };
            return View(model);
        }
    }
}
```

我对操作方法做了三处更改。首先，我添加了一个名为 `category` 的参数。这个 `category` 参数被清单中的第二处更改所使用，即对 LINQ 查询的增强。如果 `category` 不为 null，则仅选择那些具有匹配 `Category` 属性的 `Product` 对象。最后一处更改是设置我添加到 `ProductsListViewModel` 类中的 `CurrentCategory` 属性的值。然而，这些更改意味着 `PagingInfo.TotalItems` 的值计算不正确。我稍后会修复这个问题。

## 单元测试：更新现有单元测试

我更改了 `List` 操作方法的签名，这将导致一些现有的单元测试方法无法编译。为了解决这个问题，我需要在那些与控制器一起工作的单元测试中，将 `null` 作为第一个参数传递给 `List` 方法。例如，在 `Can_Paginate` 测试中，单元测试的操作部分变为如下所示：

```
...
[TestMethod]
public void Can_Paginate() {

// 安排
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    });

// 创建一个控制器并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

// 操作
    ProductsListViewModel result
        = (ProductsListViewModel)controller.List(null, 2).Model;

// 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.IsTrue(prodArray.Length == 2);
    Assert.AreEqual(prodArray[0].Name, "P4");
    Assert.AreEqual(prodArray[1].Name, "P5");
}
...
```

通过使用 `null`，我接收到了控制器从存储库中获取的所有 `Product` 对象，这与添加新参数之前的情况相同。我还需要对 `Can_Send_Pagination_View_Model` 测试进行同样的更改：

```
...
[TestMethod]
public void Can_Send_Pagination_View_Model() {

// 安排
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    });

// 安排
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

// 操作
    ProductsListViewModel result
        = (ProductsListViewModel)controller.List(null, 2).Model;

// 断言
    PagingInfo pageInfo = result.PagingInfo;
    Assert.AreEqual(pageInfo.CurrentPage, 2);
    Assert.AreEqual(pageInfo.ItemsPerPage, 3);
    Assert.AreEqual(pageInfo.TotalItems, 5);
    Assert.AreEqual(pageInfo.TotalPages, 2);
}
...
```

当你进入测试思维模式后，保持单元测试与代码更改同步很快就会成为习惯。

即使只做了这些小的更改，类别筛选的效果也是显而易见的。启动应用程序，并使用以下查询字符串选择一个类别（将端口更改为 Visual Studio 为你的项目分配的端口）：

```
http://localhost:51280/?category=Soccer
```

你将只看到 Soccer 类别中的产品，如图 8-1 所示。

![9781430265290_Fig08-01.jpg](img/9781430265290_Fig08-01.jpg)

图 8-1。使用查询字符串按类别筛选

显然，用户不会希望通过 URL 来导航类别，但你可以看到，一旦基本结构就位，在 MVC Framework 应用程序中，微小的更改也能产生巨大的影响。

## 单元测试：类别筛选

我需要一个单元测试来正确测试类别筛选功能，以确保筛选器能够正确生成指定类别中的产品。以下是测试代码：

```
...
[TestMethod]
public void Can_Filter_Products() {
    // 安排
    // - 创建模拟存储库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    });
    // 安排 - 创建一个控制器并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;
    // 操作
    Product[] result = ((ProductsListViewModel)controller.List("Cat2", 1).Model)
        .Products.ToArray();
    // 断言
    Assert.AreEqual(result.Length, 2);
    Assert.IsTrue(result[0].Name == "P2" && result[0].Category == "Cat2");
    Assert.IsTrue(result[1].Name == "P4" && result[1].Category == "Cat2");
}
...
```

此测试创建了一个模拟存储库，其中包含属于多个类别的 `Product` 对象。通过 `Action` 方法请求一个特定类别，并检查结果以确保返回的对象正确且顺序正确。

## 优化 URL 方案



没有人愿意看到或使用像`/?category=Soccer`这样丑陋的 URL。为了解决这个问题，我将重新审视路由方案，以创建一种更适合我和客户的 URL 方法。为了实现新方案，我修改了`App_Start/RouteConfig.cs`文件中的`RegisterRoutes`方法，如清单 8-3 所示。

**清单 8-3**. `RouteConfig.cs`文件中的新 URL 方案

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace SportsStore.WebUI {

public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(null,
                "",
                new {
                    controller = "Product", action = "List",
                    category = (string)null, page = 1
                }
            );

routes.MapRoute(null,
                "Page{page}",
                new { controller = "Product", action = "List", category = (string)null },
                new { page = @"\d+" }
            );

routes.MapRoute(null,
                "{category}",
                new { controller = "Product", action = "List", page = 1 }
            );

routes.MapRoute(null,
                "{category}/Page{page}",
                new { controller = "Product", action = "List" },
                new { page = @"\d+" }
            );

routes.MapRoute(null, "{controller}/{action}");
        }
    }
}
```

![image](img/sq.jpg) **注意** 务必按照清单 8-3 中所示的顺序添加新路由。路由是按照定义的顺序应用的，如果更改顺序，将会产生一些奇怪的效果。

表 8-1 描述了这些路由所代表的 URL 方案。我将在第 15 章和第 16 章中详细解释路由系统。

表 8-1. 路由摘要

| URL | 导向 |
| --- | --- |
| `/` | 列出所有分类的第一页产品 |
| `/Page2` | 列出指定页面（本例中为第 2 页），显示所有分类的商品 |
| `/Soccer` | 显示特定分类（本例中为 Soccer 分类）的第一页商品 |
| `/Soccer/Page2` | 显示指定分类（本例中为 Soccer）中指定页面（本例中为第 2 页）的商品 |

ASP.NET 路由系统被 MVC 用于处理来自客户端的*传入*请求，但它也会生成符合 URL 方案的*传出*URL，这些 URL 可以嵌入到网页中。通过使用路由系统处理传入请求并生成传出 URL，我可以确保应用程序中的所有 URL 都是一致的。

![image](img/sq.jpg) **注意** 我将在第 15 章中展示如何对路由配置进行单元测试。

`Url.Action`方法是生成传出链接最便捷的方式。在上一章中，我在`List`视图中使用了这个辅助方法来显示页面链接。现在我已经添加了对分类筛选的支持，我需要回过头来将这些信息传递给辅助方法，如清单 8-4 所示。

**清单 8-4**. 在`List.cshtml`文件中向分页链接添加分类信息

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model.Products) {
    @Html.Partial("ProductSummary", p)
}

<div class="btn-group pull-right">
    @Html.PageLinks(Model.PagingInfo, x => Url.Action("List",
        new { page = x, category = Model.CurrentCategory }))
</div>
```

在此更改之前，为分页链接生成的链接如下所示：

```
http://<myserver>:<port>/Page1
```

如果用户点击这样的页面链接，他应用的分类筛选将会丢失，并且他将看到一个包含所有分类产品的页面。通过添加从视图模型中获取的当前分类，我生成了如下所示的 URL：

```
http://<myserver>:<port>/Chess/Page1
```

当用户点击这种链接时，当前分类将被传递给`List`操作方法，并且筛选条件将被保留。完成此更改后，您可以访问诸如`/Chess`或`/Soccer`之类的 URL，您将看到页面底部的页面链接正确地包含了分类。

## 构建分类导航菜单

我需要为客户提供一种无需输入 URL 即可选择分类的方式。这意味着要向他们展示可用分类的列表，并指示当前选择了哪个分类（如果有的话）。在构建应用程序的过程中，我将在多个控制器中使用这个分类列表，所以我需要一些自包含且可重用的东西。

ASP.NET MVC 框架具有*子操作*的概念，这对于创建诸如可重用导航控件之类的项目非常理想。子操作依赖于名为`Html.Action`的 HTML 辅助方法，它允许您在当前视图中包含任意操作方法的输出。在这种情况下，我可以创建一个新的控制器（我将称之为`NavController`），其中包含一个呈现导航菜单的操作方法（我将称之为`Menu`）。然后，我将使用`Html.Action`辅助方法将该方法的输出注入到布局中。

这种方法为我提供了一个真正的控制器，它可以包含我需要的任何应用程序逻辑，并且可以像任何其他控制器一样进行单元测试。这是一种很好的方式，可以在保留整体 MVC 框架方法的同时，创建应用程序的较小片段。

### 创建导航控制器

右键单击`SportsStore.WebUI`项目中的`Controllers`文件夹，然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“控制器”。从列表中选择“MVC 5 控制器 - 空”，单击“添加”按钮，将控制器名称设置为`NavController`，然后单击“添加”按钮以创建`NavController.cs`类文件。删除 Visual Studio 默认添加到新控制器的`Index`方法，并添加一个名为`Menu`的新操作方法，如清单 8-5 所示。

**清单 8-5**. 向`NavController.cs`文件添加`Menu`操作方法

```
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {
    public class NavController : Controller {

public string Menu() {
            return "Hello from NavController";
        }
    }
}
```

此方法返回一个静态消息字符串，但这足以让我开始将子操作集成到应用程序的其余部分。我希望分类列表出现在所有页面上，因此我将在布局中呈现子操作，而不是在特定视图中。编辑`Views/Shared/_Layout.cshtml`文件，使其调用`Html.Action`辅助方法，如清单 8-6 所示。

**清单 8-6**. 向`_Layout.cshtml`文件添加`RenderAction`调用

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <div class="navbar navbar-inverse" role="navigation">
        <a class="navbar-brand" href="#">SPORTS STORE</a>
    </div>
    <div class="row panel">
        <div id="categories" class="col-xs-3">
            @Html.Action("Menu", "Nav")
        </div>
        <div class="col-xs-8">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```



我删除了占位文本，并替换为对 `Html.Action` 方法的调用。该方法的参数是我要调用的操作方法名称（`Menu`）及其所属的控制器（`Nav`）。如果运行应用程序，你会看到 `Menu` 操作方法的输出已包含在发送给浏览器的响应中，如图 8-2 所示。

![9781430265290_Fig08-02.jpg](img/9781430265290_Fig08-02.jpg)

图 8-2. 显示 `Menu` 操作方法的输出

## 生成类别列表

现在我可以回到 `Nav` 控制器，生成一个真实的类别列表。我不想在控制器中生成类别 URL，而是打算在视图中使用一个辅助方法来完成这项工作。在 `Menu` 操作方法中，我只需要创建类别列表，如清单 8-7 所示。

**清单 8-7**. 在 `NavController.cs` 文件中实现 `Menu` 方法

```
using System.Collections.Generic;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using System.Linq;

namespace SportsStore.WebUI.Controllers {

public class NavController : Controller {
        private IProductRepository repository;

public NavController(IProductRepository repo) {
            repository = repo;
        }

public PartialViewResult Menu() {
            IEnumerable<string> categories = repository.Products
                                    .Select(x => x.Category)
                                    .Distinct()
                                    .OrderBy(x => x);

return PartialView(categories);
        }
    }
}
```

第一个改动是添加一个构造函数，它接受一个 `IProductRepository` 实现作为参数。这相当于声明了一个依赖关系，Ninject 在创建 `NavController` 类的实例时会解析该依赖。第二个改动是针对 `Menu` 操作方法，现在它使用 LINQ 查询从仓库中获取类别列表，并将其传递给视图。请注意，由于在此控制器中处理的是分部视图，我在操作方法中调用了 `PartialView` 方法，返回的结果是一个 `PartialViewResult` 对象。

### 单元测试：生成类别列表

对我生成类别列表能力的单元测试相对简单。我的目标是创建一个按字母顺序排序且不包含重复项的列表。最简单的方法是提供一些*确实*包含重复类别且*未*排序的测试数据，将其传递给 `NavController`，然后断言数据已被正确清理。以下是单元测试：

```
[TestMethod]
public void Can_Create_Categories() {

// 准备
    // - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
        new Product {ProductID = 2, Name = "P2", Category = "Apples"},
        new Product {ProductID = 3, Name = "P3", Category = "Plums"},
        new Product {ProductID = 4, Name = "P4", Category = "Oranges"},
    });

// 准备 - 创建控制器
    NavController target = new NavController(mock.Object);

// 执行 - 获取类别集合
    string[] results = ((IEnumerable<string>)target.Menu().Model).ToArray();

// 断言
    Assert.AreEqual(results.Length, 3);
    Assert.AreEqual(results[0], "Apples");
    Assert.AreEqual(results[1], "Oranges");
    Assert.AreEqual(results[2], "Plums");
}
```

我创建了一个包含重复类别且未排序的模拟仓库实现。我断言重复项已被移除，并且已强制按字母顺序排序。

## 创建视图

要为 `Menu` 操作方法创建视图，请右键单击 `Views/Nav` 文件夹，然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“MVC 5 视图页 (Razor)”。将名称设置为 `Menu`，然后单击“确定”按钮创建 `Menu.cshtml` 文件。删除 Visual Studio 添加到新视图的内容，并将内容设置为与清单 8-8 一致。

**清单 8-8**. `Menu.cshtml` 文件的内容

```
@model IEnumerable<string>

@Html.ActionLink("首页", "List", "Product", null,
    new { @class = "btn btn-block btn-default btn-lg" })

@foreach (var link in Model) {
    @Html.RouteLink(link, new {
        controller = "Product",
        action = "List",
        category = link,
        page = 1
    }, new {
        @class = "btn btn-block btn-default btn-lg"
    })
}
```

我添加了一个名为 `首页` 的链接，它将出现在类别列表的顶部，并列出所有产品（不应用类别筛选）。我使用 `ActionLink` 辅助方法实现了这一点，该方法利用之前配置的路由信息生成一个 HTML 锚点元素。

然后，我枚举了类别名称，并使用 `RouteLink` 方法为每个类别创建了链接。`RouteLink` 与 `ActionLink` 类似，但它允许我提供一组名称/值对，在根据路由配置生成 URL 时会考虑这些值。如果这些关于路由的讨论让你感到困惑，不必担心。我将在第 15 章和第 16 章中深入解释所有内容。

默认情况下，我生成的链接看起来会很丑，因此我向 `ActionLink` 和 `RouteLink` 辅助方法都提供了一个对象，用于指定所创建元素上属性的值。我创建的对象定义了 `class` 属性（由于 `class` 是 C# 保留关键字，因此以 `@` 为前缀），并应用 Bootstrap 类将链接样式设置为大按钮。

如果运行应用程序，你可以看到类别链接，如图 8-3 所示。如果点击某个类别，项目列表会更新，仅显示所选类别中的项目。

![9781430265290_Fig08-03.jpg](img/9781430265290_Fig08-03.jpg)

图 8-3. 类别链接

## 高亮显示当前类别

目前，我没有向用户指示他们正在查看哪个类别。用户或许可以从列表中的项目推断出来，但我更倾向于提供清晰的视觉反馈。我可以通过创建一个包含类别列表和所选类别的视图模型来实现这一点，事实上，这通常正是我会采用的做法。但为了多样化，我将使用我在第 2 章中介绍的 ViewBag 功能。此功能允许我在不使用视图模型的情况下，将数据从控制器传递到视图。清单 8-9 展示了 `Nav` 控制器中 `Menu` 操作方法的改动。

**清单 8-9**. 在 `NavController.cs` 文件中使用 ViewBag 功能

```
using System.Collections.Generic;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using System.Linq;

namespace SportsStore.WebUI.Controllers {

public class NavController : Controller {
        private IProductRepository repository;

public NavController(IProductRepository repo) {
            repository = repo;
        }

public PartialViewResult Menu(string category = null) {

ViewBag.SelectedCategory = category;

IEnumerable<string> categories = repository.Products
                                    .Select(x => x.Category)
                                    .Distinct()
                                    .OrderBy(x => x);

return PartialView(categories);
        }
    }
}
```



我给`Menu`操作方法添加了一个名为`category`的参数。该参数的值将由路由配置自动提供。在方法体内，我动态地为`ViewBag`对象分配了一个`SelectedCategory`属性，并将其值设置为当前类别。正如我在第 2 章中解释的，`ViewBag`是一个动态对象，我只需为其设置值即可创建新属性。

## 单元测试：报告所选类别

我可以通过在单元测试中读取`ViewBag`属性的值来测试`Menu`操作方法是否正确添加了所选类别的详细信息，该值可通过`ViewResult`类获取。以下是测试代码：

```
[TestMethod]
public void Indicates_Selected_Category() {

    // Arrange
    // - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
        new Product {ProductID = 4, Name = "P2", Category = "Oranges"},
    });

    // Arrange - create the controller
    NavController target = new NavController(mock.Object);

    // Arrange - define the category to selected
    string categoryToSelect = "Apples";

    // Action
    string result = target.Menu(categoryToSelect).ViewBag.SelectedCategory;

    // Assert
    Assert.AreEqual(categoryToSelect, result);
}
```

除非你按照前一章的描述添加对`Microsoft.CSharp`程序集的引用，否则此单元测试将无法编译。

现在我已经提供了关于哪个类别被选中的信息，我可以更新视图以利用这一点，并为代表所选类别的 HTML 锚元素添加一个 CSS 类。清单 8-10 显示了`Menu.cshtml`文件中的更改。

**清单 8-10.** 在`Menu.cshtml`文件中高亮显示所选类别

```
@model IEnumerable<string>

@Html.ActionLink("Home", "List", "Product", null,
    new { @class = "btn btn-block btn-default btn-lg" })

@foreach (var link in Model) {
    @Html.RouteLink(link, new {
        controller = "Product",
        action = "List",
        category = link,
        page = 1
    }, new {
        @class = "btn btn-block btn-default btn-lg"
            + (link == ViewBag.SelectedCategory ? " btn-primary" : "")
    })
}
```

这个改动很简单。如果当前链接值与`SelectedCategory`值匹配，那么我就在正在创建的元素中添加另一个 Bootstrap 类，这将导致按钮被高亮显示。运行应用程序可以看到类别高亮显示的效果，你也可以在图 8-4 中看到。

![9781430265290_Fig08-04.jpg](img/9781430265290_Fig08-04.jpg)

**图 8-4.** 高亮显示所选类别

## 修正页面计数

我需要修正页面链接，以便在选中某个类别时它们能正常工作。目前，页面链接的数量由仓库中的产品总数决定，而不是所选类别中的产品数量。这意味着客户可以点击“国际象棋”类别的第 2 页链接，最终却看到一个空白页面，因为没有足够的国际象棋产品来填满两页。你可以在图 8-5 中看到这个问题。

![9781430265290_Fig08-05.jpg](img/9781430265290_Fig08-05.jpg)

**图 8-5.** 选中类别时显示错误的页面链接

我可以通过更新`Product`控制器中的`List`操作方法来解决这个问题，使分页信息考虑类别因素。你可以在清单 8-11 中看到所需的更改。

**清单 8-11.** 在`ProductController.cs`文件中创建类别感知的分页数据

```
...
public ViewResult List(string category, int page = 1) {

ProductsListViewModel viewModel = new ProductsListViewModel {
        Products = repository.Products
            .Where(p => category == null || p.Category == category)
            .OrderBy(p => p.ProductID)
            .Skip((page - 1) * PageSize)
            .Take(PageSize),
        PagingInfo = new PagingInfo {
            CurrentPage = page,
            ItemsPerPage = PageSize,
            TotalItems = category == null ?
                repository.Products.Count() :
                repository.Products.Where(e => e.Category == category).Count()
        },
        CurrentCategory = category
    };
    return View(viewModel);
}
...
```

如果已选择了一个类别，则返回该类别中的项目数量；如果没有，则返回产品总数。现在，当我查看某个类别时，页面底部的链接会正确反映该类别中的产品数量，如图 8-6 所示。

![9781430265290_Fig08-06.jpg](img/9781430265290_Fig08-06.jpg)

**图 8-6.** 显示特定类别的页面计数

## 单元测试：特定类别的产品计数

测试我能否为不同类别生成当前产品计数很简单。我创建一个模拟仓库，其中包含一系列类别中的已知数据，然后依次调用请求每个类别的`List`操作方法。以下是单元测试：

```
[TestMethod]
public void Generate_Category_Specific_Product_Count() {

    // Arrange
    // - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    });

    // Arrange - create a controller and make the page size 3 items
    ProductController target = new ProductController(mock.Object);
    target.PageSize = 3;

    // Action - test the product counts for different categories
    int res1 = ((ProductsListViewModel)target
        .List("Cat1").Model).PagingInfo.TotalItems;
    int res2 = ((ProductsListViewModel)target
        .List("Cat2").Model).PagingInfo.TotalItems;
    int res3 = ((ProductsListViewModel)target
        .List("Cat3").Model).PagingInfo.TotalItems;
    int resAll = ((ProductsListViewModel)target
        .List(null).Model).PagingInfo.TotalItems;

    // Assert
    Assert.AreEqual(res1, 2);
    Assert.AreEqual(res2, 2);
    Assert.AreEqual(res3, 1);
    Assert.AreEqual(resAll, 5);
}
```

请注意，我还调用了不指定类别的`List`方法，以确保也能获得正确的总计数。

## 构建购物车

应用程序进展顺利，但在实现购物车之前，我无法销售任何产品。在本节中，我将创建图 8-7 所示的购物车体验。这对于任何曾在网上购物的人来说都很熟悉。

![9781430265290_Fig08-07.jpg](img/9781430265290_Fig08-07.jpg)

**图 8-7.** 基本的购物车流程

目录中的每个产品旁边都会显示一个“添加到购物车”按钮。点击此按钮将显示客户迄今为止所选产品的摘要，包括总价。此时，用户可以点击“继续购物”按钮返回产品目录，或点击“立即结账”按钮完成订单并结束购物会话。

### 定义购物车实体



购物车属于业务领域的一部分，因此在领域模型中通过创建实体来表示购物车是合理的。在`SportsStore.Domain`项目的`Entities`文件夹中添加一个名为`Cart.cs`的类文件，并使用它来定义清单 8-12 中所示的类。

**清单 8-12.** `Cart.cs`文件中的`Cart`和`CartLine`类

```csharp
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.Domain.Entities {

public class Cart {
        private List<CartLine> lineCollection = new List<CartLine>();

public void AddItem(Product product, int quantity) {
            CartLine line = lineCollection
                .Where(p => p.Product.ProductID == product.ProductID)
                .FirstOrDefault();

if (line == null) {
                lineCollection.Add(new CartLine { Product = product,
                    Quantity = quantity });
            } else {
                line.Quantity += quantity;
            }
        }

public void RemoveLine(Product product) {
            lineCollection.RemoveAll(l => l.Product.ProductID == product.ProductID);
        }

public decimal ComputeTotalValue() {
            return lineCollection.Sum(e => e.Product.Price * e.Quantity);

}
        public void Clear() {
            lineCollection.Clear();
        }

public IEnumerable<CartLine> Lines {
            get { return lineCollection; }
        }
    }

public class CartLine {
        public Product Product { get; set; }
        public int Quantity { get; set; }
    }
}
```

`Cart`类使用在同一文件中定义的`CartLine`类来表示客户选择的产品以及用户想要购买的数量。我定义了向购物车添加商品、从购物车中移除之前添加的商品、计算购物车中商品的总成本以及通过移除所有商品来重置购物车的方法。我还提供了一个属性，允许通过`IEnumerable<CartLine>`访问购物车的内容。这些都是直接了当的内容，借助一点`LINQ`可以轻松用`C#`实现。

## 单元测试：测试购物车

`Cart`类相对简单，但它有一系列重要的行为必须正确工作。一个功能不佳的购物车会破坏整个`SportsStore`应用程序。我已经分解了这些功能并逐一进行了测试。我在`SportsStore.UnitTests`项目中创建了一个名为`CartTests.cs`的新单元测试文件来包含这些测试。

第一个行为与向购物车添加商品有关。如果某个`Product`是第一次添加到购物车，我希望添加一个新的`CartLine`。以下是测试，包括单元测试类定义：

```csharp
using System. Linq;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using SportsStore.Domain.Entities;

namespace SportsStore.UnitTests {
    [TestClass]
    public class CartTests {

[TestMethod]
        public void Can_Add_New_Lines() {

// Arrange - create some test products
            Product p1 = new Product { ProductID = 1, Name = "P1" };
            Product p2 = new Product { ProductID = 2, Name = "P2" };

// Arrange - create a new cart
            Cart target = new Cart();

// Act
            target.AddItem(p1, 1);
            target.AddItem(p2, 1);
            CartLine[] results = target.Lines.ToArray();

// Assert
            Assert.AreEqual(results.Length, 2);
            Assert.AreEqual(results[0].Product, p1);
            Assert.AreEqual(results[1].Product, p2);
        }
    }
}
```

然而，如果客户已经将某个`Product`添加到购物车，我希望增加相应`CartLine`的数量，而不是创建一个新的。以下是测试：

```csharp
[TestMethod]
public void Can_Add_Quantity_For_Existing_Lines() {

// Arrange - create some test products
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };

// Arrange - create a new cart
    Cart target = new Cart();

// Act
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 10);
    CartLine[] results = target.Lines.OrderBy(c => c.Product.ProductID).ToArray();

// Assert
    Assert.AreEqual(results.Length, 2);
    Assert.AreEqual(results[0].Quantity, 11);
    Assert.AreEqual(results[1].Quantity, 1);
}
```

我还需要检查用户是否可以改变主意并从购物车中移除商品。这个功能由`RemoveLine`方法实现。以下是测试：

```csharp
[TestMethod]
public void Can_Remove_Line() {

// Arrange - create some test products
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };
    Product p3 = new Product { ProductID = 3, Name = "P3" };

// Arrange - create a new cart
    Cart target = new Cart();

// Arrange - add some products to the cart
    target.AddItem(p1, 1);
    target.AddItem(p2, 3);
    target.AddItem(p3, 5);
    target.AddItem(p2, 1);

// Act
    target.RemoveLine(p2);

// Assert
    Assert.AreEqual(target.Lines.Where(c => c.Product == p2).Count(), 0);
    Assert.AreEqual(target.Lines.Count(), 2);
}
```

接下来要测试的行为是计算购物车中商品总成本的能力。以下是针对此行为的测试：

```csharp
[TestMethod]
public void Calculate_Cart_Total() {

// Arrange - create some test products
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M};
    Product p2 = new Product { ProductID = 2, Name = "P2" , Price = 50M};

// Arrange - create a new cart
    Cart target = new Cart();

// Act
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 3);
    decimal result = target.ComputeTotalValue();

// Assert
    Assert.AreEqual(result, 450M);
}
```

最后一个测试很简单。我想确保重置购物车时，其内容被正确移除。以下是测试：

```csharp
[TestMethod]
public void Can_Clear_Contents() {

// Arrange - create some test products
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
    Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };

// Arrange - create a new cart
    Cart target = new Cart();

// Arrange - add some items
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);

// Act - reset the cart
    target.Clear();

// Assert
    Assert.AreEqual(target.Lines.Count(), 0);
}
```

有时，就像这种情况，测试某个类型功能所需的代码比该类型本身更长、更复杂。不要让这阻止你编写单元测试。简单类中的缺陷可能会产生巨大影响，尤其是像`Cart`在示例应用程序中扮演如此重要角色的类。

## 添加“添加到购物车”按钮

我需要编辑`Views/Shared/ProductSummary.cshtml`视图，以在产品列表中添加按钮。更改如清单 8-13 所示。

**清单 8-13.** 向`Product Summary.cshtml`文件视图添加按钮

```html
@model SportsStore.Domain.Entities.Product

<div class="well">
    <h3>
        <strong>@Model.Name</strong>
        <span class="pull-right label label-primary">@Model.Price.ToString("c")</span>
    </h3>

@using (Html.BeginForm("AddToCart", "Cart")) {
        <div class="pull-right">
            @Html.HiddenFor(x => x.ProductID)
            @Html.Hidden("returnUrl", Request.Url.PathAndQuery)
            <input type="submit" class="btn btn-success" value="Add to cart" />
        </div>
    }

<span class="lead"> @Model.Description</span>
</div>
```

我添加了一个`Razor`块，为列表中的每个产品创建一个小的`HTML`表单。当提交此表单时，它将调用`Cart`控制器中的`AddToCart`操作方法（我稍后将实现它）。



![image](img/sq.jpg) **注意** 默认情况下，`BeginForm` 辅助方法会创建一个使用 HTTP POST 方法的表单。你可以更改此设置，使表单使用 GET 方法，但应谨慎考虑。HTTP 规范要求 GET 请求必须是*幂等*的，这意味着它们不能引起更改，而将商品添加到购物车显然是一种更改。关于此主题，我将在第 16 章中进一步说明，包括解释如果忽略幂等 GET 请求的必要性可能导致的后果。

## 在页面中创建多个 HTML 表单

在每个产品列表中使用 `Html.BeginForm` 辅助方法，意味着每个“添加到购物车”按钮都会在其独立的 HTML 表单元素中呈现。如果你一直使用 ASP.NET Web Forms 进行开发，可能会对此感到惊讶，因为 Web Forms 限制了每个页面只能有一个表单（如果你想使用视图状态功能或复杂控件，而这些控件往往依赖于视图状态）。由于 ASP.NET MVC 不使用视图状态，因此你可以创建的表单数量没有限制。

同样，也没有要求必须为每个按钮创建一个表单。然而，由于每个表单都会回发到同一个控制器方法，但带有不同的参数值集，因此这是一种处理按钮点击的简洁且简单的方式。

## 实现购物车控制器

我需要一个控制器来处理“添加到购物车”按钮的点击。在 `SportsStore.WebUI` 项目中创建一个名为 `CartController` 的新控制器，并编辑其内容，使其与清单 8-14 匹配。

**清单 8-14.** `CartController.cs` 文件的内容

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class CartController : Controller {
        private IProductRepository repository;

public CartController(IProductRepository repo) {
            repository = repo;
        }

public RedirectToRouteResult AddToCart(int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

if (product != null) {
                GetCart().AddItem(product, 1);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

public RedirectToRouteResult RemoveFromCart(int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

if (product != null) {
                GetCart().RemoveLine(product);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

private Cart GetCart() {

Cart cart = (Cart)Session["Cart"];
            if (cart == null) {
                cart = new Cart();
                Session["Cart"] = cart;
            }
            return cart;
        }
    }
}
```

关于此控制器，有几点需要注意。首先，我使用 ASP.NET 会话状态功能来存储和检索 `Cart` 对象。这就是 `GetCart` 方法的目的。ASP.NET 有一个很好的会话功能，它使用 Cookie 或 URL 重写将来自同一用户的多个请求关联起来，形成一个单一的浏览会话。一个相关的功能是会话状态，它将数据与会话关联起来。这非常适合 `Cart` 类。我希望每个用户都有自己的购物车，并且希望购物车在请求之间保持持久性。与会话关联的数据在会话过期时（通常是因为用户有一段时间没有发出请求）会被删除，这意味着我不需要管理 `Cart` 对象的存储或生命周期。要将对象添加到会话状态，我在 `Session` 对象上设置一个键的值，如下所示：

```
...
Session["Cart"] = cart;
...
```

要再次检索对象，我只需读取相同的键，如下所示：

```
...
Cart cart = (Cart)Session["Cart"];
...
```

![image](img/sq.jpg) **提示** 默认情况下，会话状态对象存储在 ASP.NET 服务器的内存中，但你可以配置一系列不同的存储方法，包括使用 SQL 数据库。详情请参阅我的书 *Pro ASP.NET MVC 5 Platform*（Apress，2014 年出版）。

对于 `AddToCart` 和 `RemoveFromCart` 方法，我使用的参数名称与 `ProductSummary.cshtml` 视图中创建的 HTML 表单中的输入元素相匹配。这使得 MVC 框架能够将传入的表单 POST 变量与这些参数关联起来，意味着我不需要自己处理表单。

## 显示购物车内容

关于 `Cart` 控制器，最后需要注意的一点是，`AddToCart` 和 `RemoveFromCart` 方法都调用了 `RedirectToAction` 方法。这会向客户端浏览器发送一个 HTTP 重定向指令，要求浏览器请求一个新的 URL。在本例中，我要求浏览器请求一个将调用 `Cart` 控制器的 `Index` 操作方法的 URL。

我将实现 `Index` 方法，并用它来显示 `Cart` 的内容。如果你回头参考图 8-7，你会看到这是用户单击“添加到购物车”按钮时的工作流程。

我需要向显示购物车内容的视图传递两条信息：`Cart` 对象和用户单击“继续购物”按钮时要显示的 URL。我在 `SportsStore.WebUI` 项目的 `Models` 文件夹中创建了一个名为 `CartIndexViewModel.cs` 的新类文件。该文件的内容如清单 8-15 所示。

**清单 8-15.** `CartIndexViewModel.cs` 文件的内容

```
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {
    public class CartIndexViewModel {
        public Cart Cart { get; set; }
        public string ReturnUrl { get; set; }
    }
}
```

现在我已经有了视图模型，可以在 `Cart` 控制器类中实现 `Index` 操作方法，如清单 8-16 所示。

**清单 8-16.** `CartController.cs` 文件中的 `Index` 操作方法

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class CartController : Controller {
        private IProductRepository repository;

public CartController(IProductRepository repo) {
            repository = repo;
        }

public ViewResult Index(string returnUrl) {
            return View(new CartIndexViewModel {
                Cart = GetCart(),
                ReturnUrl = returnUrl
            });
        }

// ...为简洁起见，省略了其他操作方法...
    }

}
```

显示购物车内容的最后一步是创建新视图。右键单击 `Index` 操作方法，从弹出菜单中选择“添加视图”。将名称设置为 `Index`，然后单击“确定”按钮创建 `Index.cshtml` 视图文件。编辑视图，使其内容与清单 8-17 所示匹配。

**清单 8-17.** `Index.cshtml` 文件的内容

```
@model SportsStore.WebUI.Models.CartIndexViewModel

@{
    ViewBag.Title = "Sports Store: Your Cart";
}
```



## 您的购物车

| 数量 | 商品 | 单价 | 小计 |
| --- | --- | --- | --- |
| `@line.Quantity` | `@line.Product.Name` | `@line.Product.Price.ToString("c")` | `@((line.Quantity * line.Product.Price).ToString("c"))` |
| | **总计：** | | `@Model.Cart.ComputeTotalValue().ToString("c")` |

继续购物

该视图枚举购物车中的商品行，并为每一行在 HTML 表格中添加一行，同时显示每行商品的小计和购物车总价。我为元素指定的类对应了 Bootstrap 的表格和文本对齐样式。至此，购物车的基本功能已经就绪。首先，商品列表会与“添加到购物车”按钮一同显示，如图 8-8 所示。

![9781430265290_Fig08-08.jpg](img/9781430265290_Fig08-08.jpg)

图 8-8. “添加到购物车”按钮

其次，当用户点击“添加到购物车”按钮时，相应的商品会被添加到购物车中，并显示购物车摘要，如图 8-9 所示。点击“继续购物”按钮则会返回用户之前所在的商品页面。

![9781430265290_Fig08-09.jpg](img/9781430265290_Fig08-09.jpg)

图 8-9. 显示购物车内容

## 本章小结

在本章中，我开始充实 SportsStore 应用中面向客户的部分。我提供了让用户按类别导航的功能，并搭建了将商品添加到购物车的基本框架。后续还有更多工作要做，我将在下一章继续开发该应用。

# 第 9 章

![image](img/frontdot.jpg)

## SportsStore：完善购物车

在本章中，我将继续构建 SportsStore 示例应用。在上一章中，我添加了对购物车的基本支持，现在我将改进并完善这一功能。

### 使用模型绑定

MVC 框架使用一种称为*模型绑定*的系统，从 HTTP 请求中创建 C# 对象，以便将它们作为参数值传递给操作方法。例如，MVC 框架处理表单的方式就是：它查看目标操作方法的参数，并使用*模型绑定器*获取浏览器发送的表单值，将其转换为同名参数的类型，然后再传递给操作方法。

模型绑定器可以从请求中可用的任何信息创建 C# 类型。这是 MVC 框架的核心特性之一。我将创建一个自定义模型绑定器来改进 `CartController` 类。

我喜欢在 `Cart` 控制器中使用会话状态功能来存储和管理我在第 8 章中设置的 `Cart` 对象，但我不喜欢必须采用的方式。这种方式与基于操作方法参数的其余应用模型不匹配。除非我模拟基类的 `Session` 参数，否则我无法对 `CartController` 类进行适当的单元测试，而这意味着要模拟一大堆我不愿处理的其他内容。

为了解决这个问题，我将创建一个自定义模型绑定器，用于获取会话数据中包含的 `Cart` 对象。这样，MVC 框架就能创建 `Cart` 对象，并将其作为参数传递给 `CartController` 类中的操作方法。模型绑定功能强大且灵活。我将在第 24 章中更深入地探讨这一特性，但这里是一个很好的入门示例。

## 创建自定义模型绑定器

我通过实现 `System.Web.Mvc.IModelBinder` 接口来创建自定义模型绑定器。为了实现这一点，我在 `SportsStore.WebUI` 项目中添加了一个名为 `Infrastructure/Binders` 的新文件夹，并在其中创建了一个 `CartModelBinder.cs` 类文件。清单 9-1 显示了新文件的内容。

**清单 9-1**. `CartModelBinder.cs` 文件的内容

```
using System.Web.Mvc;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Infrastructure.Binders {

public class CartModelBinder : IModelBinder {
        private const string sessionKey = "Cart";

public object BindModel(ControllerContext controllerContext,
            ModelBindingContext bindingContext) {

// 从会话中获取 Cart 对象

Cart cart = null;
            if (controllerContext.HttpContext.Session != null) {
                cart = (Cart)controllerContext.HttpContext.Session[sessionKey];
            }
            // 如果会话数据中没有 Cart 对象，则创建一个
            if (cart == null) {
                cart = new Cart();
                if (controllerContext.HttpContext.Session != null) {
                    controllerContext.HttpContext.Session[sessionKey] = cart;
                }
            }
            // 返回 cart 对象
            return cart;
        }
    }
}
```

`IModelBinder` 接口定义了一个方法：`BindModel`。提供这两个参数是为了能够创建领域模型对象。`ControllerContext` 提供了对控制器类所拥有的所有信息的访问，包括来自客户端的请求详情。`ModelBindingContext` 则提供了关于你被要求构建的模型对象的信息，以及一些使绑定过程更简单的工具。

就我的目的而言，`ControllerContext` 类是我感兴趣的。它有一个 `HttpContext` 属性，该属性又有一个 `Session` 属性，让我可以获取和设置会话数据。我可以通过从会话数据中读取一个值来获取与用户会话关联的 `Cart` 对象，如果不存在则创建一个 `Cart` 对象。

我需要告诉 MVC 框架，它可以使用 `CartModelBinder` 类来创建 `Cart` 实例。我在 `Global.asax` 的 `Application_Start` 方法中执行此操作，如清单 9-2 所示。

**清单 9-2**. 在 `Global.asax.cs` 文件中注册 `CartModelBinder` 类

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Infrastructure.Binders;

namespace SportsStore.WebUI {

public class MvcApplication : System.Web.HttpApplication {

protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

ModelBinders.Binders.Add(typeof(Cart), new CartModelBinder());
        }
    }
}
```

现在我可以更新 `Cart` 控制器，移除 `GetCart` 方法，并依赖模型绑定器为控制器提供 `Cart` 对象。清单 9-3 显示了所做的更改。

**清单 9-3**. 在 `CartController.cs` 文件中依赖模型绑定器

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;
```



```csharp
namespace SportsStore.WebUI.Controllers {

public class CartController : Controller {
        private IProductRepository repository;

public CartController(IProductRepository repo) {
            repository = repo;
        }

public ViewResult Index(Cart cart, string returnUrl) {
            return View(new CartIndexViewModel {
                ReturnUrl = returnUrl,
                Cart = cart
            });
        }

public RedirectToRouteResult AddToCart(Cart cart, int productId,
                string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

if (product != null) {
                cart.AddItem(product, 1);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

public RedirectToRouteResult RemoveFromCart(Cart cart, int productId,
                string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

if (product != null) {
                cart.RemoveLine(product);
            }
            return RedirectToAction("Index", new { returnUrl });
        }
    }
}
```

我已移除 `GetCart` 方法，并为每个操作方法添加了一个 `Cart` 参数。当 MVC 框架收到一个需要调用（例如）`AddToCart` 方法的请求时，它首先会查看该操作方法的参数。它会检查可用的绑定器列表，并尝试找到一个能够创建每个参数类型实例的绑定器。自定义绑定器被要求创建一个 `Cart` 对象，它通过与会话状态功能协作来完成此操作。在自定义绑定器和默认绑定器的配合下，MVC 框架能够创建调用操作方法所需的一组参数，从而让我能够重构控制器，使其在收到请求时无需了解 `Cart` 对象是如何创建的。

使用这样的自定义模型绑定器有几个好处。首先，我将创建 `Cart` 的逻辑与控制器逻辑分离开来，这样我就可以更改存储 `Cart` 对象的方式，而无需更改控制器。其次，任何处理 `Cart` 对象的控制器类都可以简单地将它们声明为操作方法参数，并利用自定义模型绑定器。第三个好处，也是我认为最重要的一个，就是我现在可以对 `Cart` 控制器进行单元测试，而无需模拟大量 ASP.NET 基础结构。

## 单元测试：购物车控制器

我可以通过创建 `Cart` 对象并将其传递给操作方法，来对 `CartController` 类进行单元测试。我想测试该控制器的三个不同方面：

*   `AddToCart` 方法应将所选产品添加到客户的购物车中。
*   将产品添加到购物车后，用户应被重定向到 `Index` 视图。
*   用户可用来返回目录的 URL 应正确传递给 `Index` 操作方法。

以下是我添加到 `SportsStore.UnitTests` 项目中 `CartTests.cs` 文件里的单元测试：

```csharp
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using SportsStore.Domain.Entities;
using System.Linq;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.WebUI.Controllers;
using System.Web.Mvc;
using SportsStore.WebUI.Models;
namespace SportsStore.UnitTests {
    [TestClass]
    public class CartTests {

// . . . 为简洁起见，省略了现有的测试方法。. .

[TestMethod]
        public void Can_Add_To_Cart() {

// 准备 - 创建模拟仓库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1", Category = "Apples"},
            }.AsQueryable());

// 准备 - 创建一个购物车
            Cart cart = new Cart();

// 准备 - 创建控制器
            CartController target = new CartController(mock.Object);

// 操作 - 将产品添加到购物车
            target.AddToCart(cart, 1, null);

// 断言
            Assert.AreEqual(cart.Lines.Count(), 1);
            Assert.AreEqual(cart.Lines.ToArray()[0].Product.ProductID, 1);
        }

[TestMethod]
        public void Adding_Product_To_Cart_Goes_To_Cart_Screen() {

// 准备 - 创建模拟仓库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1", Category = "Apples"},
            }.AsQueryable());

// 准备 - 创建一个购物车
            Cart cart = new Cart();

// 准备 - 创建控制器
            CartController target = new CartController(mock.Object);

// 操作 - 将产品添加到购物车
            RedirectToRouteResult result = target.AddToCart(cart, 2, "myUrl");

// 断言
            Assert.AreEqual(result.RouteValues["action"], "Index");
            Assert.AreEqual(result.RouteValues["returnUrl"], "myUrl");

}

[TestMethod]
        public void Can_View_Cart_Contents() {

// 准备 - 创建一个购物车
            Cart cart = new Cart();

// 准备 - 创建控制器
            CartController target = new CartController(null);

// 操作 - 调用 Index 操作方法
            CartIndexViewModel result
                = (CartIndexViewModel)target.Index(cart, "myUrl").ViewData.Model;

// 断言
            Assert.AreSame(result.Cart, cart);
            Assert.AreEqual(result.ReturnUrl, "myUrl");
        }
    }
}
```

## 完成购物车功能

既然我已经引入了自定义模型绑定器，现在是时候通过添加两个新功能来完成购物车功能了。第一个功能将允许客户从购物车中移除商品。第二个功能将在页面顶部显示购物车摘要。

### 从购物车中移除商品

我已经在控制器中定义并测试了 `RemoveFromCart` 操作方法，因此让客户移除商品只需在视图中公开此方法即可。我将在购物车摘要的每一行中添加一个“移除”按钮来实现这一点。对 `Views/Cart/Index.cshtml` 的更改如清单 9-4 所示。

***清单 9-4***.  在 `Index.cshtml` 文件中引入“移除”按钮

```html
@model SportsStore.WebUI.Models.CartIndexViewModel

@{
    ViewBag.Title = "Sports Store: Your Cart";
}

<style>
    #cartTable td { vertical-align: middle; }
</style>
```



## 您的购物车

| 数量 | 商品 | 单价 | 小计 |
|----------|------|-------|----------|
| `@line.Quantity` | `@line.Product.Name` | `@line.Product.Price.ToString("c")` | `@((line.Quantity * line.Product.Price).ToString("c"))` |
| | | | `@using (Html.BeginForm("RemoveFromCart", "Cart")) {` `@Html.Hidden("ProductId", line.Product.ProductID)` `@Html.HiddenFor(x => x.ReturnUrl)` `<input class="btn btn-sm btn-warning" type="submit" value="移除" />` `}` |
| **总计：** | | | `@Model.Cart.ComputeTotalValue().ToString("c")` |

<div class="text-center">
    <a class="btn btn-primary" href="@Model.ReturnUrl">继续购物</a>
</div>

我在表格的每一行新增了一列，其中包含一个带有输入元素的表单。我使用 Bootstrap 将输入元素样式化为按钮，并为表格元素添加了样式元素和 id，以确保按钮与其他列的内容能够正确对齐。

![image](img/sq.jpg) **注意** 我使用了强类型的 `Html.HiddenFor` 辅助方法来为 `ReturnUrl` 模型属性创建隐藏字段，但对于 `ProductId` 字段，我不得不使用基于字符串的 `Html.Hidden` 辅助方法。如果我写成 `Html.HiddenFor(x => line.Product.ProductID)`，辅助方法会渲染一个名称为 `line.Product.ProductID` 的隐藏字段。该字段名称与 `CartController.RemoveFromCart` 操作方法参数的名称不匹配，这会阻止默认模型绑定器正常工作，因此 MVC 框架将无法调用该方法。

您可以通过运行应用程序并向购物车添加商品来查看“移除”按钮的实际效果。请记住，购物车已包含移除商品的功能，您可以通过单击其中一个新按钮进行测试，如图 9-1 所示。

![9781430265290_Fig09-01.jpg](img/9781430265290_Fig09-01.jpg)

图 9-1. 从购物车中移除商品

## 添加购物车摘要

我可能已经实现了一个可用的购物车，但其与界面的集成方式存在一个问题。客户只能通过查看购物车摘要页面来了解购物车中的内容。而他们只有向购物车添加新商品后才能查看购物车摘要页面。

为了解决这个问题，我将添加一个用于汇总购物车内容的小部件，该小部件可被点击以在整个应用程序中显示购物车内容。我将采用与添加导航小部件类似的方式来实现——即作为一个操作，将其输出注入到 Razor 布局中。首先，我需要将 清单 9-5 中所示的简单方法添加到 `CartController` 类中。

***清单 9-5***. 将 Summary 方法添加到 `CartController.cs` 文件中

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class CartController : Controller {
        private IProductRepository repository;

public CartController(IProductRepository repo) {
            repository = repo;
        }
```



//  . . . 为简洁起见，省略了其他操作方法 . . .

```
public PartialViewResult Summary(Cart cart) {
    return PartialView(cart);
}
```

这个简单的方法需要渲染一个视图，并将当前的 `Cart`（将通过自定义模型绑定器获取）作为视图数据提供。要创建视图，请右键单击 `Summary` 操作方法，然后从弹出菜单中选择“添加视图”。将视图名称设置为 `Summary`，然后单击“确定”按钮创建 `Views/Cart/Summary.cshtml` 文件。编辑该视图，使其与代码清单 9-6 匹配。

**代码清单 9-6**：`Summary.cshtml` 文件的内容

```
@model SportsStore.Domain.Entities.Cart

<div class="navbar-right">
    @Html.ActionLink("Checkout", "Index", "Cart",
        new { returnUrl = Request.Url.PathAndQuery },
        new { @class = "btn btn-default navbar-btn" })
</div>

<div class="navbar-text navbar-right">
    <b>Your cart:</b>
    @Model.Lines.Sum(x => x.Quantity) item(s),
    @Model.ComputeTotalValue().ToString("c")
</div>
```

该视图显示购物车中的商品数量、这些商品的总价，以及一个向用户展示购物车详细信息的链接（正如您现在所料，我已将视图包含的元素分配给了 Bootstrap 定义的类）。现在我已经创建了由 `Summary` 操作方法返回的视图，我可以在 `_Layout.cshtml` 文件中调用 `Summary` 操作方法，以显示购物车摘要，如代码清单 9-7 所示。

**代码清单 9-7**：将 `Summary` 分部视图添加到 `_Layout.cshtml` 文件

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <div class="navbar navbar-inverse" role="navigation">
        <a class="navbar-brand" href="#">SPORTS STORE</a>
        @Html.Action("Summary", "Cart")
    </div>
    <div class="row panel">
        <div id="categories" class="col-xs-3">
            @Html.Action("Menu", "Nav")
        </div>
        <div class="col-xs-8">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

您可以通过运行应用程序来查看购物车摘要。当您向购物车添加商品时，商品数量和总价会增加，如图 9-2 所示。

![9781430265290_Fig09-02.jpg](img/9781430265290_Fig09-02.jpg)

图 9-2：购物车摘要小部件

通过这一添加，顾客可以知道购物车中的内容，并有一个明确的方式从商店结账。您可以再次看到，使用 `Html.Action` 辅助方法将另一个视图中的操作方法的输出合并进来是多么容易。这是一种很好的技术，可以将应用程序的功能分解为不同的、可重用的模块。

## 提交订单

现在，我已经完成了 SportsStore 中最后一个客户功能：结账并完成订单的能力。在以下各节中，我将扩展领域模型以支持捕获用户的送货详细信息，并添加应用程序支持来处理这些详细信息。

### 扩展领域模型

在 `SportsStore.Domain` 项目的 `Entities` 文件夹中添加一个名为 `ShippingDetails.cs` 的类文件，并将其编辑为与代码清单 9-8 所示内容匹配。这是我用来表示客户送货详细信息的类。

**代码清单 9-8**：`ShippingDetails.cs` 文件的内容

```
using System.ComponentModel.DataAnnotations;

namespace SportsStore.Domain.Entities {

public class ShippingDetails {
        [Required(ErrorMessage = "Please enter a name")]
        public string Name { get; set; }

[Required(ErrorMessage = "Please enter the first address line")]
        public string Line1 { get; set; }
        public string Line2 { get; set; }
        public string Line3 { get; set; }

[Required(ErrorMessage = "Please enter a city name")]
        public string City { get; set; }

[Required(ErrorMessage = "Please enter a state name")]
        public string State { get; set; }

public string Zip { get; set; }

[Required(ErrorMessage = "Please enter a country name")]
        public string Country { get; set; }

public bool GiftWrap { get; set; }
    }
}
```

您可以看到，我使用了 `System.ComponentModel.DataAnnotations` 命名空间中的验证属性，就像我在第 2 章中所做的那样。我将在第 25 章中进一步探讨验证。

![image](img/sq.jpg) **注意** `ShippingDetails` 类没有任何功能，因此没有可以进行合理单元测试的内容。

### 添加结账流程

目标是让用户能够输入他们的送货详细信息并提交订单。为此，我首先需要在购物车摘要视图中添加一个“立即结账”按钮。代码清单 9-9 显示了我对 `Views/Cart/Index.cshtml` 文件所做的更改。

**代码清单 9-9**：将“立即结账”按钮添加到 `Index.cshtml` 文件

```
. . .
<div class="text-center">
    <a class="btn btn-primary" href="@Model.ReturnUrl">Continue shopping</a>
    @Html.ActionLink("Checkout now", "Checkout", null, new { @class = "btn btn-primary"})
</div>
. . .
```

此更改生成了一个链接，我已将其样式设置为按钮，单击该链接将调用 `Cart` 控制器的 `Checkout` 操作方法。您可以在图 9-3 中看到此按钮的外观。

![9781430265290_Fig09-03.jpg](img/9781430265290_Fig09-03.jpg)

图 9-3：“立即结账”按钮

正如您所料，我现在需要在 `CartController` 类中定义 `Checkout` 方法，如代码清单 9-10 所示。

**代码清单 9-10**：`CartController.cs` 文件中的 `Checkout` 操作方法

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class CartController : Controller {
        private IProductRepository repository;

public CartController(IProductRepository repo) {
            repository = repo;
        }

// . . . 为简洁起见，省略了其他操作方法 . . .

public ViewResult Checkout() {
            return View(new ShippingDetails());
        }
    }
}
```

`Checkout` 方法返回默认视图，并传递一个新的 `ShippingDetails` 对象作为视图模型。要为该操作方法创建视图，请右键单击 `Checkout` 操作方法，然后从弹出菜单中选择“添加视图”。将名称设置为 `Checkout`，然后单击“确定”按钮。Visual Studio 将创建 `Views/Cart/Checkout.cshtml` 文件，您应将其编辑为与代码清单 9-11 匹配。

**代码清单 9-11**：`Checkout.cshtml` 文件的内容

```
@model SportsStore.Domain.Entities.ShippingDetails

@{
    ViewBag.Title = "SportStore: Checkout";
}

<h2>Check out now</h2>
<p>Please enter your details, and we'll ship your goods right away!</p>

@using (Html.BeginForm()) {

<h3>Ship to</h3>
    <div class="form-group">
        <label>Name:</label>
        @Html.TextBoxFor(x => x.Name, new {@class = "form-control"})
    </div>

<h3>Address</h3>
```



```html
<div class="form-group">
    <label>地址行 1：</label>
    @Html.TextBoxFor(x => x.Line1, new {@class = "form-control"})
</div>
<div class="form-group">
    <label>地址行 2：</label>
    @Html.TextBoxFor(x => x.Line2, new {@class = "form-control"})
</div>
<div class="form-group">
    <label>地址行 3：</label>
    @Html.TextBoxFor(x => x.Line3, new {@class = "form-control"})
</div>
<div class="form-group">
    <label>城市：</label>
    @Html.TextBoxFor(x => x.City, new {@class = "form-control"})
</div>
<div class="form-group">
    <label>州/省：</label>
    @Html.TextBoxFor(x => x.State, new {@class = "form-control"})
</div>
<div class="form-group">
    <label>邮政编码：</label>
    @Html.TextBoxFor(x => x.Zip, new {@class = "form-control"})
</div>
<div class="form-group">
    <label>国家：</label>
    @Html.TextBoxFor(x => x.Country, new {@class = "form-control"})
</div>

<h3>选项</h3>
<div class="checkbox">
    <label>
        @Html.EditorFor(x => x.GiftWrap)
        将这些商品包装为礼品
    </label>
</div>

<div class="text-center">
    <input class="btn btn-primary" type="submit" value="完成订单" />
</div>
```

对于模型中的每个属性，我都创建了一个使用 Bootstrap 格式化的标签和输入元素，用于捕获用户输入。你可以通过启动应用程序，点击页面顶部的“结账”按钮，然后点击“立即结账”来查看我创建的效果，如图 9-4 所示。（你也可以通过导航到 `/Cart/Checkout` URL 来访问此视图）。

![9781430265290_Fig09-04.jpg](img/9781430265290_Fig09-04.jpg)

图 9-4. 收货详情表单

此视图的问题在于它包含大量重复的标记。MVC 框架的 HTML 辅助方法可以减少重复，但它们使得难以按照我想要的方式构建和样式化内容。因此，我将使用一个便捷功能来获取视图模型对象的元数据，并将其与 C# 和 Razor 表达式混合使用。你可以在清单 9-12 中看到我所做的操作。

***清单 9-12***. 减少 Checkout.cshtml 文件中的重复

```
@model SportsStore.Domain.Entities.ShippingDetails

@{
    ViewBag.Title = "SportStore: 结账";
}

<h2>立即结账</h2>
<p>请输入您的详细信息，我们将立即发货！</p>

@using (Html.BeginForm()) {

<h3>收货地址</h3>
    <div class="form-group">
        <label>姓名</label>
        @Html.TextBoxFor(x => x.Name, new {@class = "form-control"})
    </div>

<h3>地址</h3>

foreach (var property in ViewData.ModelMetadata.Properties) {
        if (property.PropertyName != "Name" && property.PropertyName != "GiftWrap") {
            <div class="form-group">
                <label>@(property.DisplayName ?? property.PropertyName)</label>
                @Html.TextBox(property.PropertyName, null, new {@class = "form-control"})
            </div>
        }
    }

<h3>选项</h3>
    <div class="checkbox">
        <label>
            @Html.EditorFor(x => x.GiftWrap)
            将这些商品包装为礼品
        </label>
    </div>

<div class="text-center">
        <input class="btn btn-primary" type="submit" value="完成订单" />
    </div>
}
```

静态属性 `ViewData.ModelMetadata` 返回一个 `System.Web.Mvc.ModelMetaData` 对象，该对象提供有关视图模型类型的信息。我在 `foreach` 循环中使用的 `Properties` 属性返回一个 `ModelMetaData` 对象集合，每个对象代表模型类型定义的一个属性。我使用 `PropertyName` 属性来确保不为 `Name` 或 `GiftWrap` 属性生成内容（这些属性在视图的其他地方处理），并为所有其他属性生成一组包含 Bootstrap 类的元素。



![image](img/sq.jpg) **提示** 我使用的 `for` 和 `if` 关键字位于 Razor 表达式（即创建表单的 `@using` 表达式）的作用域内，因此无需在其前面添加 `@` 字符。事实上，如果我添加了 `@` 字符，Razor 反而会报错。要习惯 Razor 中何时需要 `@` 字符可能需要一点时间，但对大多数程序员来说，这很快就会成为本能。对于那些第一次没能完全掌握的人（包括我在内），浏览器中显示的 Razor 错误信息会提供具体的修正指导。

不过，我还没完全完成。如果你运行示例并查看视图生成的输出，你会发现某些标签并不完全正确，如图 9-5 所示。

![9781430265290_Fig09-05.jpg](img/9781430265290_Fig09-05.jpg)

图 9-5. 从属性名称生成标签时出现的问题

问题在于属性名称并不总是适合作为标签。这就是为什么在生成表单元素时，我会检查是否存在 `DisplayName` 值，如下所示：

```
. . .
<label>@(property.DisplayName ?? property.PropertyName)</label>
. . .
```

为了利用 `DisplayName` 属性，我需要将 `Display` 特性应用于模型类，如清单 9-13 所示。

**清单 9-13.** 将 `Display` 特性应用于 `ShippingDetails.cs` 文件

```
using System.ComponentModel.DataAnnotations;

namespace SportsStore.Domain.Entities {

public class ShippingDetails {
        [Required(ErrorMessage = "Please enter a name")]
        public string Name { get; set; }

[Required(ErrorMessage = "Please enter the first address line")]
        [Display(Name="Line 1")]
        public string Line1 { get; set; }
        [Display(Name = "Line 2")]
        public string Line2 { get; set; }
        [Display(Name = "Line 3")]
        public string Line3 { get; set; }

[Required(ErrorMessage = "Please enter a city name")]
        public string City { get; set; }

[Required(ErrorMessage = "Please enter a state name")]
        public string State { get; set; }

public string Zip { get; set; }

[Required(ErrorMessage = "Please enter a country name")]
        public string Country { get; set; }

public bool GiftWrap { get; set; }
    }
}
```

为 `Display` 特性设置 `Name` 值，可以让我设置一个值，该值将被视图中的 `DisplayName` 属性读取。启动应用程序并查看结账页面，即可看到效果，如图 9-6 所示。

![9781430265290_Fig09-06.jpg](img/9781430265290_Fig09-06.jpg)

图 9-6. `Display` 特性对模型类型的影响

这个示例展示了使用 MVC 框架的两个不同方面。第一，你可以应对任何情况来简化你的标记或代码。第二，尽管视图在 MVC 模式中的作用仅限于显示数据和标记，但 Razor 和 C# 为此任务提供的工具丰富且灵活，甚至能够处理类型元数据。

## 实现订单处理器

我需要在应用程序中有一个组件，可以将订单详情交给它进行处理。为了遵循 MVC 模型的原则，我将为此功能定义一个接口，编写该接口的实现，然后使用 DI 容器 Ninject 将两者关联起来。

### 定义接口

在 `SportsStore.Domain` 项目的 `Abstract` 文件夹中添加一个名为 `IOrderProcessor` 的新接口，并编辑其内容，使其与清单 9-14 一致。

**清单 9-14.** `IOrderProcessor.cs` 文件的内容

```
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {

public interface IOrderProcessor {

void ProcessOrder(Cart cart, ShippingDetails shippingDetails);
    }
}
```

### 实现接口

`IOrderProcessor` 的实现将通过电子邮件将订单发送给站点管理员来处理订单。当然，我简化了销售流程。大多数电子商务网站不会仅仅通过电子邮件发送订单，而且我也没有提供处理信用卡或其他支付方式的支持。但我希望将重点放在 MVC 上，因此选择电子邮件方式。

在 `SportsStore.Domain` 项目的 `Concrete` 文件夹中创建一个名为 `EmailOrderProcessor.cs` 的新类文件，并编辑其内容，使其与清单 9-15 一致。此类使用 .NET Framework 库中包含的内置 SMTP 支持来发送电子邮件。

**清单 9-15.** `EmailOrderProcessor.cs` 文件的内容

```
using System.Net;
using System.Net.Mail;
using System.Text;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Concrete {

public class EmailSettings {
        public string MailToAddress = "orders@example.com";
        public string MailFromAddress = "sportsstore@example.com";
        public bool UseSsl = true;
        public string Username = "MySmtpUsername";
        public string Password = "MySmtpPassword";
        public string ServerName = "smtp.example.com";
        public int ServerPort = 587;
        public bool WriteAsFile = false;
        public string FileLocation = @"c:\sports_store_emails";
    }

public class EmailOrderProcessor :IOrderProcessor {
        private EmailSettings emailSettings;

public EmailOrderProcessor(EmailSettings settings) {
            emailSettings = settings;
        }

public void ProcessOrder(Cart cart, ShippingDetails shippingInfo) {

using (var smtpClient = new SmtpClient()) {

smtpClient.EnableSsl = emailSettings.UseSsl;
                smtpClient.Host = emailSettings.ServerName;
                smtpClient.Port = emailSettings.ServerPort;
                smtpClient.UseDefaultCredentials = false;
                smtpClient.Credentials
                    = new NetworkCredential(emailSettings.Username,
                          emailSettings.Password);

if (emailSettings.WriteAsFile) {
                    smtpClient.DeliveryMethod
                        = SmtpDeliveryMethod.SpecifiedPickupDirectory;
                    smtpClient.PickupDirectoryLocation = emailSettings.FileLocation;
                    smtpClient.EnableSsl = false;
                }

StringBuilder body = new StringBuilder()
                    .AppendLine("A new order has been submitted")
                    .AppendLine("---")
                    .AppendLine("Items:");

foreach (var line in cart.Lines) {
                    var subtotal = line.Product.Price * line.Quantity;
                    body.AppendFormat("{0} x {1} (subtotal: {2:c}", line.Quantity,
                                      line.Product.Name,
                                      subtotal);
                }

body.AppendFormat("Total order value: {0:c}", cart.ComputeTotalValue())
                    .AppendLine("---")
                    .AppendLine("Ship to:")
                    .AppendLine(shippingInfo.Name)
                    .AppendLine(shippingInfo.Line1)
                    .AppendLine(shippingInfo.Line2 ?? "")
                    .AppendLine(shippingInfo.Line3 ?? "")
                    .AppendLine(shippingInfo.City)
                    .AppendLine(shippingInfo.State ?? "")
                    .AppendLine(shippingInfo.Country)
                    .AppendLine(shippingInfo.Zip)
                    .AppendLine("---")
                    .AppendFormat("Gift wrap: {0}",
                        shippingInfo.GiftWrap ? "Yes" : "No");
```



`MailMessage mailMessage = new MailMessage(
    emailSettings.MailFromAddress,   // 发件人
    emailSettings.MailToAddress,     // 收件人
    "New order submitted!",          // 主题
    body.ToString());                // 正文

if (emailSettings.WriteAsFile) {
    mailMessage.BodyEncoding = Encoding.ASCII;
}

smtpClient.Send(mailMessage);
```

为了简化操作，我还在清单 9-15 中定义了 `EmailSettings` 类。`EmailOrderProcessor` 构造函数需要该类的实例，其中包含配置 .NET 电子邮件类所需的所有设置。

![image](img/sq.jpg) **提示** 如果你没有可用的 SMTP 服务器，不必担心。如果将 `EmailSettings.WriteAsFile` 属性设置为 `true`，电子邮件消息将作为文件写入 `FileLocation` 属性指定的目录。该目录必须存在且可写。文件将以 `.eml` 扩展名写入，但可以使用任何文本编辑器读取。我在清单中设置的位置是 `c:\sports_store_emails`。

## 注册实现

现在我已经有了 `IOrderProcessor` 接口的实现及其配置方法，可以使用 Ninject 创建其实例。编辑 `SportsStore.WebUI` 项目 `Infrastructure` 文件夹中的 `NinjectDependencyResolver.cs` 文件，并对 `AddBindings` 方法进行清单 9-16 所示的更改。

**清单 9-16.** 在 `NinjectDependencyResolver.cs` 文件中为 `IOrderProcessor` 添加 Ninject 绑定

```
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Web.Mvc;
using Moq;
using Ninject;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Concrete;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Infrastructure {

public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

public NinjectDependencyResolver(IKernel kernelParam) {
            kernel = kernelParam;
            AddBindings();
        }

public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

private void AddBindings() {
            kernel.Bind<IProductRepository>().To<EFProductRepository>();

EmailSettings emailSettings = new EmailSettings {
                WriteAsFile = bool.Parse(ConfigurationManager
                    .AppSettings["Email.WriteAsFile"] ?? "false")
            };

kernel.Bind<IOrderProcessor>().To<EmailOrderProcessor>()
                .WithConstructorArgument("settings", emailSettings);
        }
    }
}
```

我创建了一个 `EmailSettings` 对象，并将其与 Ninject 的 `WithConstructorArgument` 方法一起使用，这样在创建新实例以服务 `IOrderProcessor` 接口的请求时，就可以将其注入到 `EmailOrderProcessor` 构造函数中。在清单 9-16 中，我只为 `EmailSettings` 的一个属性指定了值：`WriteAsFile`。我使用 `ConfigurationManager.AppSettings` 属性读取该属性的值，该属性提供了对 `Web.config` 文件（位于根项目文件夹中）中定义的应用程序设置的访问，如清单 9-17 所示。

**清单 9-17.** `Web.config` 文件中的应用程序设置

```
. . .
<appSettings>
  <add key="webpages:Version" value="3.0.0.0" />
  <add key="webpages:Enabled" value="false" />
  <add key="ClientValidationEnabled" value="true" />
  <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  <add key="Email.WriteAsFile" value="true"/>
</appSettings>
. . .
```

## 完成购物车控制器

为了完成 `CartController` 类，我需要修改构造函数，使其需要 `IOrderProcessor` 接口的实现，并添加一个新的操作方法，该方法将在用户点击“完成订单”按钮时处理 HTTP 表单 POST 请求。清单 9-18 显示了这两项更改。

**清单 9-18.** 在 `CartController.cs` 文件中完成控制器

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class CartController : Controller {
        private IProductRepository repository;
        private IOrderProcessor orderProcessor;

public CartController(IProductRepository repo, IOrderProcessor proc) {
            repository = repo;
            orderProcessor = proc;
        }

// . . . 为简洁起见，省略了其他操作方法 . . .

public ViewResult Checkout() {
            return View(new ShippingDetails());
        }

[HttpPost]
        public ViewResult Checkout(Cart cart, ShippingDetails shippingDetails) {
            if (cart.Lines.Count() == 0) {
                ModelState.AddModelError("", "抱歉，您的购物车是空的！");
            }

if (ModelState.IsValid) {
                orderProcessor.ProcessOrder(cart, shippingDetails);
                cart.Clear();
                return View("Completed");
            } else {
                return View(shippingDetails);
            }
        }
    }
}
```

你可以看到，我添加的 `Checkout` 操作方法使用了 `HttpPost` 属性进行修饰，这意味着它将在 POST 请求时被调用——在本例中，即用户提交表单时。我再次依赖模型绑定系统，既用于 `ShippingDetails` 参数（使用 HTTP 表单数据自动创建），也用于 `Cart` 参数（使用自定义绑定器创建）。

![image](img/sq.jpg) **注意** 构造函数的更改迫使我更新为 `CartController` 类创建的单元测试。为新构造函数参数传递 `null` 将使单元测试能够编译。

MVC 框架会检查我通过数据注解属性应用于 `ShippingDetails` 的验证约束，任何验证问题都会通过 `ModelState` 属性传递给操作方法。我可以通过检查 `ModelState.IsValid` 属性来查看是否存在问题。请注意，如果购物车中没有商品，我会调用 `ModelState.AddModelError` 方法来注册一条错误消息。我将在稍后解释如何显示此类错误，并且在第 24 章和第 25 章中，我还会详细介绍模型绑定和验证。

## 单元测试：订单处理

为了完成 `CartController` 类的单元测试，我需要测试 `Checkout` 方法的新重载版本的行为。尽管该方法看起来简短且简单，但使用 MVC 框架模型绑定意味着幕后有很多需要测试的内容。

只有当购物车中有商品*并且*客户提供了有效的送货详细信息时，我才希望处理订单。在所有其他情况下，应向客户显示错误。以下是第一个测试方法：

```
[TestMethod]
public void Cannot_Checkout_Empty_Cart() {
```


```csharp
// 安排 - 创建一个模拟订单处理器
Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();
// 安排 - 创建一个空购物车
Cart cart = new Cart();
// 安排 - 创建配送详情
ShippingDetails shippingDetails = new ShippingDetails();
// 安排 - 创建控制器实例
CartController target = new CartController(null, mock.Object);

// 执行
ViewResult result = target.Checkout(cart, shippingDetails);
// 断言 - 检查订单是否未被传递给处理器
mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()),
    Times.Never());
// 断言 - 检查方法是否返回默认视图
Assert.AreEqual("", result.ViewName);
// 断言 - 检查传递给视图的模型是否无效
Assert.AreEqual(false, result.ViewData.ModelState.IsValid);
```

此测试确保我无法使用空购物车结账。我通过以下方式验证这一点：确保模拟的 `IOrderProcessor` 实现的 `ProcessOrder` 从未被调用，方法返回的是默认视图（该视图将重新显示客户输入的数据，并给他们机会修正），以及传递给视图的模型状态已被标记为无效。这看起来可能是一组多重保险的断言，但我需要全部三个条件才能确保行为正确。下一个测试方法的工作方式大致相同，但会在视图模型中注入一个错误，以模拟模型绑定器报告的问题（当客户输入无效配送数据时，在生产环境中会发生这种情况）：

```csharp
[TestMethod]
public void Cannot_Checkout_Invalid_ShippingDetails() {

    // 安排 - 创建一个模拟订单处理器
    Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();

    // 安排 - 创建一个包含商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);

    // 安排 - 创建控制器实例
    CartController target = new CartController(null, mock.Object);

    // 安排 - 向模型添加一个错误
    target.ModelState.AddModelError("error", "error");

    // 执行 - 尝试结账
    ViewResult result = target.Checkout(cart, new ShippingDetails());

    // 断言 - 检查订单是否未被传递给处理器
    mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()),
        Times.Never());
    // 断言 - 检查方法是否返回默认视图
    Assert.AreEqual("", result.ViewName);
    // 断言 - 检查传递给视图的模型是否无效
    Assert.AreEqual(false, result.ViewData.ModelState.IsValid);
}
```

在确认空购物车或无效详情会阻止订单处理后，我需要确保在适当情况下能够处理订单。以下是测试代码：

```csharp
[TestMethod]
public void Can_Checkout_And_Submit_Order() {

    // 安排 - 创建一个模拟订单处理器
    Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();

    // 安排 - 创建一个包含商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);

    // 安排 - 创建控制器实例
    CartController target = new CartController(null, mock.Object);

    // 执行 - 尝试结账
    ViewResult result = target.Checkout(cart, new ShippingDetails());

    // 断言 - 检查订单是否已传递给处理器
    mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()),
        Times.Once());
    // 断言 - 检查方法是否返回 Completed 视图
    Assert.AreEqual("Completed", result.ViewName);
    // 断言 - 检查传递给视图的模型是否有效
    Assert.AreEqual(true, result.ViewData.ModelState.IsValid);
}
```

请注意，我无需测试自己能否识别有效的配送详情。模型绑定器会根据应用于 `ShippingDetails` 类属性的特性自动为我处理这项工作。

## 显示验证错误


MVC Framework 将使用应用于`ShippingDetails`类的验证属性来验证用户数据。但是，我需要做一些更改来向用户显示任何问题。第一个问题是，我需要向用户提供任何问题的摘要。这在处理与特定字段无关的问题时尤其重要，例如当用户尝试在购物车中没有商品的情况下结账时。

为了显示验证错误的有用摘要，我可以使用`Html.ValidationSummary`辅助方法，就像我在第 2 章中所做的那样。清单 9-19 显示了对`Checkout.cshtml`视图的添加。

**清单 9-19**。向`Checkout.cshtml`文件添加验证摘要

```
. . .
@using (Html.BeginForm()) {

@Html.ValidationSummary()
    <h3>Ship to</h3>
    <div class="form-group">
        <label>Name</label>
        @Html.TextBoxFor(x => x.Name, new {@class = "form-control"})
    </div>

<h3>Address</h3>
. . .
```

下一步是创建一些 CSS 样式，这些样式针对验证摘要使用的类以及 MVC Framework 添加无效元素的类。我在`SportsStore.WebUI`项目的`Content`文件夹中创建了一个名为`ErrorStyles.css`的新样式表，并定义了清单 9-20 中所示的样式。这与我在第 2 章中使用的样式集相同。

**清单 9-20**。`ErrorStyles.css`文件的内容

```
.field-validation-error    {color: #f00;}
.field-validation-valid    { display: none;}
.input-validation-error    { border: 1px solid #f00; background-color: #fee; }
.validation-summary-errors { font-weight: bold; color: #f00;}
.validation-summary-valid  { display: none;}
```

为了应用这些样式，我更新了`_Layout.cshtml`文件，为`ErrorStyles.css`文件添加了一个`link`元素，如清单 9-21 所示。

**清单 9-21**。在`_Layout.cshtml`文件中添加`link`元素

```
. . .
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <link href="∼/Content/ErrorStyles.css" rel="stylesheet" />
    <title>@ViewBag.Title</title>
</head
. . .
```

通过这些更改，验证错误将通过高亮显示有问题的字段和显示问题摘要来报告，如图 9-7 所示。

![9781430265290_Fig09-07.jpg](img/9781430265290_Fig09-07.jpg)

图 9-7。显示验证消息

![image](img/sq.jpg) **提示** 用户提交的数据在验证之前会发送到服务器，这被称为服务器端验证，MVC Framework 对此提供了出色的支持。服务器端验证的问题在于，用户只有在数据发送到服务器、处理完毕并生成结果页面之后才能知道错误——在繁忙的服务器上，这可能需要几秒钟。因此，服务器端验证通常由客户端验证补充，客户端验证使用 JavaScript 在表单数据发送到服务器之前检查用户输入的值。我在第 25 章中描述了客户端验证。

## 显示摘要页面

为了完成结账流程，我将向客户显示一个页面，确认订单已处理并感谢他们的购买。在`Views/Cart`文件夹中创建一个名为`Completed.cshtml`的新视图，并编辑其内容以匹配清单 9-22。

**清单 9-22**。`Completed.cshtml`文件的内容

```
@{
    ViewBag.Title = "SportsStore: Order Submitted";
}

<h2>Thanks!</h2>
Thanks for placing your order. We'll ship your goods as soon as possible.
```

我不需要对代码进行任何更改来将此视图集成到应用程序中，因为我在清单 9-18 中定义`Checkout`操作方法时已经添加了所需的语句。现在，客户可以完成从选择产品到结账的整个过程。如果他们提供了有效的送货详细信息（并且购物车中有商品），当他们单击“完成订单”按钮时，他们将看到摘要页面，如图 9-8 所示。

![9781430265290_Fig09-08.jpg](img/9781430265290_Fig09-08.jpg)

图 9-8。感谢页面

## 总结

我已经完成了 SportsStore 面向客户部分的所有主要部分。这可能还不足以让亚马逊感到担忧，但我已经有了一个可以按类别和页面浏览的产品目录、一个简洁的购物车和一个简单的结账流程。

这种良好分离的架构意味着我可以轻松更改应用程序任何部分的行为，而无需担心在其他地方引起问题或不一致。例如，我可以通过将订单存储在数据库中来处理订单，这不会对购物车、产品目录或应用程序的任何其他区域产生影响。在下一章中，我将使用两种不同的技术来创建 SportsStore 应用程序的移动版本。

