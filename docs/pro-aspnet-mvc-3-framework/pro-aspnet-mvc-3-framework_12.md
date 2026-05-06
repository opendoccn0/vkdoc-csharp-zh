# 排版后的内容

### 清单 7-2. 向 MVC 框架注册 `NinjectControllerFactory`

```
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
    ControllerBuilder.Current.SetControllerFactory(new NinjectControllerFactory());
}
```

### 启动应用程序

如果从“调试”菜单中选择“开始调试”，您将看到一个错误页面。这是因为您请求的 URL 关联了一个 Ninject 尚未为其创建绑定的控制器，如图 7-4 所示。

![图 52](img/index-161_1.png)
![图 53](img/index-161_2.jpg)

**图 7-4. 错误页面**

如果您已经进行到这一步，说明您的 Visual Studio 2010 和 ASP.NET MVC 开发环境已按预期正常工作。如果您的默认浏览器是 Internet Explorer，可以通过关闭浏览器窗口来停止调试。或者，您可以切换回 Visual Studio，然后从“调试”菜单中选择“停止调试”。

### 更便捷的调试

当您从“调试”菜单运行项目时，Visual Studio 会创建一个新的浏览器窗口来显示应用程序。作为一种更快捷的方式，您可以将应用程序保持在一个独立的浏览器窗口中打开。为此，假设您已经至少启动过一次调试器，请右键单击系统托盘中的 ASP.NET 开发服务器图标，然后从弹出窗口中选择“在 Web 浏览器中打开”，如图 7-5 所示。

**图 7-5. 在不使用调试器的情况下启动应用程序**

这样，每次对应用程序进行更改后，您无需启动新的调试会话即可查看效果。您只需在 Visual Studio 中按 `F6` 或选择“生成”➤“生成解决方案”来编译解决方案，然后切换到浏览器窗口并重新加载网页即可。

![图 54](img/index-162_1.png)

### 启动领域模型

我们将从领域模型开始。MVC 应用程序中的几乎所有内容都围绕领域模型展开，因此这是最合适的起点。

由于这是一个电子商务应用程序，我们最需要的领域实体显然是产品。

在 `SportsStore.Domain` 项目中创建一个名为 `Entities` 的新文件夹，然后在该文件夹中创建一个名为 `Product` 的新 C# 类。您可以在图 7-6 中看到我们期望的结构。

**图 7-6. 创建 `Product` 类**

您已经熟悉 `Product` 类的内容，因为我们将使用与前几章相同的类。它包含我们需要的所有常见属性。请编辑您的 `Product` 类文件，使其与清单 7-3 一致。

### 清单 7-3. `Product` 类文件

```
namespace SportsStore.Domain.Entities {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

我们遵循了在单独的 Visual Studio 项目中定义领域模型的惯例，这意味着该类必须标记为 `public`。您不必遵循此惯例，但我们发现这有助于将模型与控制器分离。

### 创建抽象仓库

我们知道需要某种方式从数据库中获取 `Product` 实体。正如我们在第 4 章中解释的那样，我们希望将持久化逻辑与领域模型实体分离——我们通过使用仓库模式来实现这一点。目前我们无需担心如何实现持久化，但我们将开始为其定义接口。

在 `SportsStore.Domain` 项目中创建一个名为 `Abstract` 的新顶级文件夹，并创建一个名为 `IProductsRepository` 的新接口，其内容如清单 7-4 所示。您可以通过右键单击 `Abstract` 文件夹，选择“添加”➤“新建项”，然后选择“接口”模板来添加新接口。

### 清单 7-4. `IProductRepository` 接口文件



```csharp
using System.Linq;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {
        IQueryable<Product> Products { get; }
    }
}
```

该接口使用 `IQueryable<T>` 接口来获取 `Product` 对象的序列，而不涉及数据存储的位置、方式或检索方法。任何使用 `IProductRepository` 接口的类都可以获取 `Product` 对象，而无需了解这些对象的来源或交付方式。这正是仓储模式的精髓。在后续开发过程中，我们将反复使用此接口来添加功能。

### 创建模拟仓储

既然我们已经定义了抽象接口，接下来就可以实现持久化机制并将其连接到数据库。我们将在本章稍后部分完成这项工作。为了能够开始编写应用程序的其他部分，我们将为 `IProductRepository` 接口创建一个模拟实现。我们将在 `NinjectControllerFactory` 类的 `AddBindings` 方法中完成此操作，如清单 7-5 所示。

*清单 7-5. 添加模拟 IProductRepository 实现*

```csharp
private void AddBindings() {
    // IProductRepository 接口的模拟实现
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new List<Product> {
        new Product { Name = "Football", Price = 25 },
        new Product { Name = "Surf board", Price = 179 },
        new Product { Name = "Running shoes", Price = 95 }
    }.AsQueryable());
    ninjectKernel.Bind<IProductRepository>().ToConstant(mock.Object);
}
```

Visual Studio 能够解析这些语句中所有新类型的命名空间，但你需要添加一条 `using` 语句来导入 `System.Linq` 命名空间，以便访问 `AsQueryable` 扩展方法。

### 显示产品列表

我们本可以用本章剩余部分来构建领域模型和仓储，完全不涉及 UI 项目。但我们认为这样会显得枯燥，因此我们将切换方向，开始认真使用 MVC 框架。我们将根据需要逐步为模型和仓储添加功能。

在本节中，我们将创建一个控制器和一个操作方法，用于显示仓储中产品的详细信息。目前，这些数据仅来自模拟仓储，我们稍后会进行完善。我们还将设置初始路由配置，以便 MVC 知道如何将应用程序的请求映射到我们将要创建的控制器。

### 添加控制器

右键单击 `SportsStore.WebUI` 项目中的 `Controllers` 文件夹，然后从弹出菜单中选择 **添加 ➤ 控制器**。将控制器名称更改为 `ProductController`，并确保 **模板** 选项设置为 **空控制器**。当 Visual Studio 打开文件供你编辑时，你可以删除自动添加的默认操作方法，使文件内容与清单 7-6 一致。

*清单 7-6. 空的 ProductController 类*

```csharp
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;

namespace SportsStore.WebUI.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;

        public ProductController(IProductRepository productRepository) {
            repository = productRepository;
        }
    }
}
```

可以看到，我们添加了一个接受 `IProductRepository` 参数的构造函数。这样，Ninject 在实例化控制器类时就能注入产品仓储的依赖项。接下来，我们将添加一个名为 `List` 的操作方法，用于渲染显示完整产品列表的视图，如清单 7-7 所示。

*清单 7-7. 添加操作方法*

```csharp
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;

namespace SportsStore.WebUI.Controllers {
```



```csharp
public class ProductController : Controller {

    private IProductRepository repository;

    public ProductController(IProductRepository productRepository) {

        repository = productRepository;

    }

    public ViewResult List() {

        return View(repository.Products);

    }

}
```

正如你可能从第 3 章中记得的那样，像这样调用`View`方法（不指定视图名称）会告诉框架为该操作方法渲染默认视图。通过将`Product`对象的`List`传递给`View`方法，我们为框架提供了数据，以便在强类型视图中填充`Model`对象。

### 添加视图

当然，现在我们需要为`List`操作方法添加默认视图。右键单击`List`方法，从弹出菜单中选择“添加视图”。将视图命名为`List`，并选中创建强类型视图的选项，如图 7-7 所示。

![Image 55](img/index-166_1.png)

*图 7-7. 添加 List 视图*

对于模型类，输入`IEnumerable<SportsStore.Domain.Entities.Product>`。你需要手动输入此内容；它不会出现在下拉列表中，因为下拉列表不包含领域对象的枚举。稍后我们将使用默认的 Razor 布局为视图添加一致的外观，因此请选中使用布局的选项，但将文本框留空，如图所示。

单击“添加”按钮创建视图。

知道视图中的模型包含`IEnumerable<Product>`意味着我们可以使用 Razor 中的`foreach`循环来创建列表，如清单 7-8 所示。

*清单 7-8. List.cshtml 视图*

```razor
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model) {
    <div class="item">
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

我们更改了页面标题并创建了一个简单的列表。请注意，我们不需要使用 Razor 的`text`或`@:`元素。这是因为代码体中的每一行内容要么是 Razor 指令，要么以 HTML 元素开头。

> **提示** 请注意，我们使用`ToString("c")`方法将`Price`属性转换为字符串，该方法会根据服务器上生效的区域设置将数值渲染为货币格式。例如，如果服务器设置为`en-US`，则`(1002.3).ToString("c")`将返回`$1,002.30`；但如果服务器设置为`fr-FR`，则相同的方法将返回`1 002,30 €`。你可以通过向`Web.config`的`<system.web>`节点添加如下部分来更改服务器的区域设置：`<globalization culture="fr-FR" uiCulture="fr-FR" />`。

### 设置默认路由

我们现在需要做的就是告诉 MVC 框架，到达我们网站根目录（`http://mysite/`）的请求应映射到`ProductController`类中的`List`操作方法。我们通过编辑`Global.asax.cs`中`RegisterRoutes`方法的语句来实现这一点，如清单 7-9 所示。

*清单 7-9. 添加默认路由*

```csharp
public static void RegisterRoutes(RouteCollection routes) {
    routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

    routes.MapRoute(
        "Default", // 路由名称
        "{controller}/{action}/{id}", // 带参数的 URL
        new { controller = "Product", action = "List", id = UrlParameter.Optional }
    );
}
```

你可以看到粗体显示的更改——将`Home`改为`Product`，将`Index`改为`List`，如清单所示。

我们将在第 11 章中详细介绍 ASP.NET 路由功能。目前，只需知道此更改会将默认 URL 的请求定向到我们定义的操作方法即可。

![Image 56](img/index-168_1.png)

> **提示** 请注意，我们在清单 7-9 中将控制器的值设置为`Product`，而不是类名`ProductController`。这是 ASP.NET MVC 的强制性命名方案，其中控制器类*始终*以`Controller`结尾，并且在引用类时省略名称的这一部分。

### 运行应用程序

我们已经具备了所有基础。我们有一个控制器，其中包含一个操作方法，当请求默认 URL 时会调用该方法。该操作方法依赖于我们存储库接口的模拟实现，该实现会生成一些简单的测试数据。测试数据被传递给我们与操作方法关联的视图，视图会为每个产品创建一个简单的详细信息列表。如果你运行应用程序，可以看到结果，如图 7-8 所示。

*图 7-8. 查看基本应用程序功能*

此应用程序的开发模式对于 ASP.NET MVC 框架来说是典型的。我们投入相对较长的时间进行设置，然后应用程序的基本功能很快就整合在一起了。

### 准备数据库

我们已经可以显示包含产品详细信息的简单视图，但我们仍在显示模拟`IProductRepository`返回的测试数据。在实现真正的存储库之前，我们需要设置一个数据库并用一些数据填充它。

我们将使用 SQL Server 作为数据库，并使用实体框架（EF）访问数据库，EF 是.NET ORM 框架。ORM 框架允许我们使用常规的 C#对象来处理关系数据库的表、列和行。我们在第 4 章中提到，LINQ 可以处理不同的数据源，其中之一就是实体框架。稍后你将看到这如何简化事情。

这是另一个你可以从多种工具和技术中进行选择的领域。不仅有不同的关系数据库可用，你还可以使用对象存储库、文档存储库以及一些非常深奥的替代方案。还有许多 ORM 框架，每个框架都采用略有不同的方法——这些变体可能更适合你的项目。

我们使用实体框架有几个原因。首先，它简单且易于启动和运行。其次，它与 LINQ 的集成是一流的，我们喜欢使用 LINQ。第三个原因是它实际上相当不错。早期版本有点好坏参半，但当前版本非常优雅且功能丰富。

### 创建数据库

第一步是创建数据库，我们将使用 Visual Studio 中内置的数据库管理工具来完成。通过从“视图”菜单中选择“服务器资源管理器”项，打开服务器资源管理器窗口（图 7-9）。

*图 7-9. 服务器资源管理器窗口*

右键单击“数据连接”，从弹出菜单中选择“创建新数据库”。输入数据库服务器的名称，并将新数据库的名称设置为`SportStore`。如果你已在开发机器上安装了 SQL Server，则服务器名称将为`.\SQLEXPRESS`，如图 7-10 所示。

![Image 58](img/index-170_1.png)

*图 7-10. 创建新数据库*

单击“确定”按钮创建数据库。服务器资源管理器窗口将更新以反映新添加的内容。

### 定义数据库架构

我们的数据库中只需要一个表，用于存储`Product`数据。使用服务器资源管理器，展开刚刚添加的数据库，以便看到“表”项，然后右键单击它。从菜单中选择“添加新表”，如图 7-11 所示。

![Image 59](img/index-171_1.png)
![Image 60](img/index-171_2.png)

*图 7-11. 添加新表*

将打开一个用于创建表的模板。添加如图 7-12 所示的列。对于每一列，请确保选择正确的数据类型，并取消选中“允许空值”选项。

*图 7-12. 创建表列*



右键单击`ProductID`列，然后选择“设置主键”（Set Primary Key）。这将添加一个黄色的小钥匙图标，如图 7-12 所示。再次右键单击`ProductID`列，然后选择“属性”（Properties）菜单项。

在属性窗口中，将“标识列”（Identity Column）属性的值设置为`ProductID`。

![Image 61](img/index-172_1.jpg)

**提示**：设置“标识列”属性意味着，当我们向此表添加数据时，SQL Server 将生成唯一的主键值。在 Web 应用程序中使用数据库时，由于用户请求是并发到达的，生成唯一主键可能非常困难。启用此功能意味着我们可以存储新的表行，并依赖 SQL Server 为我们处理唯一值。

当您输入所有列并更改属性后，按`Control+S`保存新表。系统将提示您为表输入名称，如图 7-13 所示。将名称设置为`Products`，然后单击“确定”创建表。

*图 7-13. 命名数据库表*

### 向数据库添加数据

我们将手动向数据库添加一些数据，以便在第九章添加目录管理功能之前有数据可用。在“解决方案资源管理器”窗口中，展开`SportsStore`数据库的`Tables`项，右键单击`Products`表，然后选择“显示表数据”（Show Table Data）。

输入如图 7-14 所示的数据。您可以使用`Tab`键在行之间移动。

**注意**：您必须将`ProductID`列留空。它是一个标识列，因此当您按`Tab`键移动到下一行时，SQL Server 将生成一个唯一值。

![Image 62](img/index-173_1.png)

*图 7-14. 向 Products 表添加数据*

### 创建实体框架上下文

Entity Framework 4.1 版本包含一个名为“代码优先”（code-first）的出色功能。其思想是，我们可以在模型中定义类，然后根据这些类生成数据库。

这对于全新开发项目来说非常棒，但这类项目很少见。相反，我们将向您展示代码优先的一种变体，即将我们的模型类与现有数据库关联起来。第一步是将 Entity Framework 4.1 添加到我们的`SportsStore.Domain`项目中。我们在第二章安装的 MVC 3 工具更新会自动在 MVC 框架项目中安装 Entity Framework 4.1，但对于类库项目，我们需要手动安装。

右键单击“引用”（References），然后从弹出菜单中选择“添加库包引用”（Add Library Package Reference）。搜索或向下滚动列表，直到找到`EntityFramework`包，如图 7-15 所示，然后单击“安装”（Install）按钮。Visual Studio 将下载并安装最新的 Entity Framework 版本。

![Image 63](img/index-174_1.png)

*图 7-15. 添加 EntityFramework 库包*

下一步是创建一个上下文类，将我们的简单模型与数据库关联起来。在`Concrete`文件夹中添加一个名为`EFDbContext`的新类，然后编辑其内容，使其与清单 7-10 匹配。

*清单 7-10. EfDbContext 类*

```csharp
public class EFDbContext : DbContext {

    public DbSet<Product> Products { get; set; }

}
```

为了利用代码优先功能，我们需要创建一个派生自`System.Data.Entity.DbContext`的类。然后，该类为我们要操作的每个表定义一个属性。属性的名称指定了表，而`DbSet`结果的类型参数指定了 Entity Framework 应用于表示该表中行的模型。在我们的例子中，属性名称是`Products`，类型参数是`Product`。我们希望使用`Product`模型类型来表示`Products`表中的行。

我们需要告诉 Entity Framework 如何连接到数据库，方法是在`SportsStore.WebUI`项目的`Web.config`文件中添加一个与上下文类同名的数据库连接字符串，如清单 7-11 所示。

*清单 7-11. 添加数据库连接*

```xml
<configuration>
    <connectionStrings>
        <add name="EFDbContext" 
             connectionString="Data Source=TITAN\SQLEXPRESS;Initial Catalog=SportsStore;Persist Security Info=True;User ID=adam;Password=adam"
             providerName="System.Data.SqlClient"/>
    </connectionStrings>
...
```

此连接字符串连接到`TITAN`，这是我们的数据库服务器。如果您在本地计算机上安装了 SQL Server Express，则连接将如清单 7-12 所示。

*清单 7-12. 连接到本地 SQL Server Express 安装*

```xml
<configuration>
    <connectionStrings>
        <add name="EFDbContext" 
             connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=SportsStore;Integrated Security=SSPI"
             providerName="System.Data.SqlClient"/>
    </connectionStrings>
...
```

连接字符串中`name`属性的值与上下文类的名称匹配非常重要，因为这是 Entity Framework 找到我们要操作的数据库的方式。

### 创建产品仓库

现在我们拥有了真正实现`IProductRepository`接口所需的一切。在`SportsStore.Domain`项目的`Concrete`文件夹中添加一个名为`EFProductRepository`的类。编辑您的类文件，使其与清单 7-13 匹配。

*清单 7-13. EFProductRepostory.cs*

```csharp
using System.Linq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Concrete {

    public class EFProductRepository : IProductRepository {
        private EFDbContext context = new EFDbContext();

        public IQueryable<Product> Products {
            get { return context.Products; }
        }
    }
}
```

![Image 64](img/index-176_1.png)

这是我们的仓库类。它实现了`IProductRepository`接口，并使用`EFDbContext`的实例通过 Entity Framework 从数据库检索数据。随着我们向仓库添加功能，您将看到我们如何与 Entity Framework 协作（以及它有多么简单）。

最后一步是用真实仓库的绑定替换模拟仓库的 Ninject 绑定。编辑`SportsStore.WebUI`项目中的`NinjectControllerFactory`类，使`AddBindings`方法看起来像清单 7-14。

*清单 7-14. 添加真实仓库绑定*

```csharp
private void AddBindings() {
    // put additional bindings here
    ninjectKernel.Bind<IProductRepository>().To<EFProductRepository>();
}
```

新的绑定以粗体显示。它告诉 Ninject，我们希望创建`EFProductRepository`类的实例来服务对`IProductRepository`接口的请求。现在剩下的就是再次运行应用程序。结果如图 7-16 所示，您可以看到我们的列表现在包含了我们放入数据库的产品数据。

*图 7-16. 实现真实仓库的结果*

### 添加分页功能

从图 7-16 中可以看到，数据库中的所有产品都显示在一个页面上。在本节中，我们将添加分页支持，以便每页显示一定数量的产品，并且用户可以在页面之间移动以查看整个目录。为此，我们将在`Product`控制器的`List`方法中添加一个参数，如清单 7-15 所示。

*清单 7-15. 为 Product 控制器的 List 方法添加分页支持*

```csharp
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;

namespace SportsStore.WebUI.Controllers {

    public class ProductController : Controller {
        public int PageSize = 4; // We will change this later
        private IProductRepository repository;

        public ProductController(IProductRepository repoParam) {
            repository = repoParam;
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



### 对控制器类的新增部分以粗体显示。`PageSize` 字段指定每页显示四个产品。我们稍后会回来用更好的机制替换它。我们在`List`方法中添加了一个*可选参数*。这意味着如果我们不带参数调用该方法（`List()`），则调用会被视为我们已提供了参数定义中指定的值（`List(1)`）。这样做的效果是，当我们未指定页码时，默认获取第一页。

`LINQ`让分页变得非常简单。在`List`方法中，我们从仓库获取`Product`对象，按主键排序，跳过当前页之前的产品，然后获取由`PageSize`字段指定数量的产品。

## 第 7 章 ■ SPORTSSTORE：一个真实应用

### 单元测试：分页

我们可以通过创建模拟仓库，将其注入`ProductController`类的构造函数，然后调用`List`方法请求特定页面，来对分页功能进行单元测试。接着，我们可以将获取到的`Product`对象与模拟实现中测试数据的预期结果进行比较。关于如何设置单元测试的详细信息，请参阅第 6 章。以下是我们为此创建的单元测试：

```
[TestMethod]
public void Can_Paginate() {
    // 准备
    // - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }.AsQueryable());

    // 创建控制器并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

    // 执行
    IEnumerable<Product> result = (IEnumerable<Product>)controller.List(2).Model;

    // 断言
    Product[] prodArray = result.ToArray();
    Assert.IsTrue(prodArray.Length == 2);
    Assert.AreEqual(prodArray[0].Name, "P4");
    Assert.AreEqual(prodArray[1].Name, "P5");
}
```

请注意，从控制器方法获取返回数据是多么简单。我们调用结果上的`Model`属性来获取在`List`方法中生成的`IEnumerable<Product>`序列。然后我们可以检查数据是否符合预期。在这个例子中，我们将序列转换为数组，并检查了数组长度以及各个对象的值。

## 第 7 章 ■ SPORTSSTORE：一个真实应用

### 显示页面链接

如果你运行应用程序，你会看到页面上只显示了四个商品。如果你想查看其他页面，可以在 URL 末尾附加查询字符串参数，如下所示：`http://localhost:23081/?page=2`

你需要更改 URL 中的端口部分，以匹配你的 ASP.NET 开发服务器正在运行的端口。使用这些查询字符串，我们可以在产品目录中导航。

当然，只有我们知道这一点。客户无法发现这些查询字符串参数可以用，即使他们发现了，我们也可以确信客户不会想用这种方式导航。我们需要在每个产品列表底部渲染一些页面链接，以便客户可以在页面之间导航。为此，我们将实现一个可重用的 HTML 辅助方法，类似于我们在第 3 章中使用的`Html.TextBoxFor`和`Html.BeginForm`方法。我们的辅助方法将生成我们所需的导航链接的 HTML 标记。

### 添加视图模型

为了支持 HTML 辅助方法，我们将向视图传递关于可用页数、当前页以及仓库中产品总数的信息。最简单的方法是创建一个视图模型，我们在第 4 章中简要提到过。将清单 7-16 中名为`PagingInfo`的类添加到`SportsStore.WebUI`项目的`Models`文件夹中。

*清单 7-16. `PagingInfo` 视图模型类*

```
using System;
```



```csharp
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

视图模型不属于我们的领域模型。它只是一个用于在控制器和视图之间传递数据的便捷类。为了强调这一点，我们将此类放在 `SportsStore.WebUI` 项目中，使其与领域模型类保持分离。

## 第 7 章 ■ SPORTSSTORE：一个真实的应用程序

### 添加 HTML 辅助方法

现在我们有了视图模型，就可以实现 HTML 辅助方法了，我们将其命名为 `PageLinks`。在 `SportsStore.WebUI` 项目中创建一个名为 `HtmlHelpers` 的新文件夹，并添加一个名为 `PagingHelpers` 的新静态类。该类文件的内容如代码清单 7-17 所示。

*代码清单 7-17\. `PagingHelpers` 类*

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
                TagBuilder tag = new TagBuilder("a"); // 构造一个 <a> 标签
                tag.MergeAttribute("href", pageUrl(i));
                tag.InnerHtml = i.ToString();
                if (i == pagingInfo.CurrentPage)
                    tag.AddCssClass("selected");
                result.Append(tag.ToString());
            }
            return MvcHtmlString.Create(result.ToString());
        }
    }
}
```

`PageLinks` 扩展方法使用 `PagingInfo` 对象提供的信息生成一组页面链接的 HTML。`Func` 参数允许传入一个委托，该委托将用于生成查看其他页面的链接。

## 第 7 章 ■ SPORTSSTORE：一个真实的应用程序

### 单元测试：创建页面链接

为了测试 `PageLinks` 辅助方法，我们使用测试数据调用该方法，并将结果与预期的 HTML 进行比较。单元测试方法如下：

```csharp
[TestMethod]
public void Can_Generate_Page_Links() {
    // 准备 - 定义一个 HTML 辅助器 - 我们需要这样做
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
    Assert.AreEqual(result.ToString(), @"<a href=""Page1"">1</a><a class=""selected""
href=""Page2"">2</a><a href=""Page3"">3</a>");
}
```

此测试通过使用包含双引号的字面字符串值来验证辅助方法的输出。C# 完全能够处理此类字符串，只要我们记得在字符串前加上 `@` 前缀，并使用两组双引号（`""`）代替一组双引号。我们还必须注意不要将字面字符串拆分成多行，除非我们比较的字符串也以同样的方式拆分。例如，我们在测试方法中使用的字面字符串由于印刷页面宽度较窄而换行成了两行。我们没有添加换行符；如果添加了，测试将会失败。

请记住，只有当包含扩展方法的命名空间在作用域内时，该扩展方法才可用。在代码文件中，这通过 `using` 语句实现；但对于 Razor 视图，我们必须向 `Web.config` 文件添加配置条目，或者向视图本身添加 `@using` 语句。令人困惑的是，Razor MVC 项目中有两个 `Web.config` 文件：主文件位于应用程序项目的根目录中，而视图专用的文件位于 `Views` 文件夹中。我们需要修改的是 `Views/Web.config` 文件，如代码清单 7-18 所示。

## 第 7 章 ■ SPORTSSTORE：一个真实的应用程序

*代码清单 7-18\. 将 HTML 辅助方法命名空间添加到 `Views/Web.config` 文件中*


```xml
<system.web.webPages.razor>

<host factoryType="System.Web.Mvc.MvcWebRazorHostFactory, System.Web.Mvc,

Version=3.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />

<pages pageBaseType="System.Web.Mvc.WebViewPage">

<namespaces>

<add namespace="System.Web.Mvc" />

<add namespace="System.Web.Mvc.Ajax" />

<add namespace="System.Web.Mvc.Html" />

<add namespace="System.Web.Routing" />

<add namespace="SportsStore.WebUI.HtmlHelpers"/>

</namespaces>
```

在 Razor 视图中需要引用的每个命名空间都必须以这种方式声明，或者在视图本身中使用 `@using` 语句声明。

**添加视图模型数据**

我们还没有准备好使用 HTML 辅助方法。我们还需要向视图提供 `PagingInfo` 视图模型类的实例。我们可以使用 `View Data` 或 `View Bag` 功能来实现，但需要处理类型转换。

我们更倾向于将所有要从控制器发送到视图的数据封装到一个单独的视图模型类中。为此，在 `SportsStore.WebUI` 文件夹的 `Models` 文件夹中添加一个名为 `ProductsListViewModel` 的新类。该类的内容如清单 7-19 所示。

*清单 7-19. `ProductsListViewModel` 视图模型*

```csharp
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {
    public class ProductsListViewModel {
        public IEnumerable<Product> Products { get; set; }
        public PagingInfo PagingInfo { get; set; }
    }
}
```

现在，我们可以更新 `ProductController` 类中的 `List` 方法，使用 `ProductsListViewModel` 类向视图提供要显示在页面上的产品详细信息以及分页详细信息，如清单 7-20 所示。

*清单 7-20. 更新 `List` 方法*

```csharp
public ViewResult List(int page = 1) {
    ProductsListViewModel viewModel = new ProductsListViewModel {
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
    return View(viewModel);
}
```

这些更改将一个 `ProductsListViewModel` 对象作为模型数据传递给视图。

**单元测试：页面模型视图数据**

我们需要确保控制器向视图发送了正确的分页数据。以下是我们添加到测试项目中的单元测试：

```csharp
[TestMethod]
public void Can_Send_Pagination_View_Model() {
    // Arrange
    // - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }.AsQueryable());

    // Arrange - create a controller and make the page size 3 items
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

    // Action
    ProductsListViewModel result = (ProductsListViewModel)controller.List(2).Model;

    // Assert
    PagingInfo pageInfo = result.PagingInfo;
    Assert.AreEqual(pageInfo.CurrentPage, 2);
    Assert.AreEqual(pageInfo.ItemsPerPage, 3);
    Assert.AreEqual(pageInfo.TotalItems, 5);
    Assert.AreEqual(pageInfo.TotalPages, 2);
}
```

我们还需要修改之前包含在 `Can_Paginate` 方法中的分页单元测试。该测试依赖于 `List` 操作方法返回一个 `ViewResult`，其 `Model` 属性是 `Product` 对象的序列，但现在我们已经将该数据包装在另一个视图模型类型中。以下是修改后的测试：

```csharp
[TestMethod]
public void Can_Paginate() {
    // Arrange
    // - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
    });
```


`new Product {ProductID = 5, Name = "P5"}`

`}.AsQueryable());`

```csharp
// 创建一个控制器，并将页面大小设置为 3 个商品
ProductController controller = new ProductController(mock.Object);
controller.PageSize = 3;

// 执行操作
ProductsListViewModel result = (ProductsListViewModel)controller.List(2).Model;

// 断言
Product[] prodArray = result.Products.ToArray();
Assert.IsTrue(prodArray.Length == 2);
Assert.AreEqual(prodArray[0].Name, "P4");
Assert.AreEqual(prodArray[1].Name, "P5");
```

鉴于这两个测试方法之间存在大量重复代码，我们通常会创建一个通用的设置方法。不过，由于我们是在像这样的独立侧边栏中提供单元测试，因此我们将保持所有内容相互独立，以便您能单独查看每个测试。

目前，视图期望接收一个 `Product` 对象序列，因此我们需要更新 `List.cshtml`，如清单 7-21 所示，以处理新的视图模型类型。

## 第 7 章：SportsStore：一个真实的应用程序

**清单 7-21. 更新 `List.cshtml` 视图**

```html
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "商品";
}

@foreach (var p in Model.Products) {
    <div class="item">
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

我们修改了 `@model` 指令，以告知 Razor 我们现在正在使用不同的数据类型。我们还需要更新 `foreach` 循环，使数据源变为模型数据的 `Products` 属性。

### 显示页面链接

我们已经准备好所有条件，可以向 `List` 视图添加页面链接了。我们创建了包含分页信息的视图模型，更新了控制器以便将此信息传递给视图，并修改了 `@model` 指令以匹配新的模型视图类型。剩下的工作就是在视图中调用我们的 HTML 辅助方法，您可以在清单 7-22 中看到这一点。

**清单 7-22. 调用 HTML 辅助方法**

```html
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "商品";
}

@foreach (var p in Model.Products) {
    <div class="item">
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}

<div class="pager">
    @Html.PageLinks(Model.PagingInfo, x => Url.Action("List", new {page = x}))
</div>
```

![图片 65](img/index-186_1.png)

## 第 7 章：SportsStore：一个真实的应用程序

如果您运行应用程序，您会看到我们已经添加了页面链接，如图 7-17 所示。样式仍然非常基础，我们将在本章后面部分进行改进。目前重要的是，这些链接能让我们在商品目录中逐页浏览，并探索待售商品。

**图 7-17. 显示页面导航链接**

## 第 7 章：SportsStore：一个真实的应用程序

### 为什么不直接使用 GridView？

如果您之前使用过 ASP.NET，您可能会觉得为了一个相当不起眼的结果做了大量工作。我们花了数页篇幅才得到一个页面列表。如果我们使用的是 Web Forms，我们可以直接使用 ASP.NET Web Forms 的 `GridView` 控件，将其直接连接到我们的 `Products` 数据库表，开箱即用地完成同样的事情。

到目前为止，我们所取得的成就看起来并不多，但这与将 `GridView` 拖放到设计图面上截然不同。首先，我们正在构建一个具有健全且可维护架构的应用程序，该架构涉及适当的关注点分离。与 `GridView` 最简单的用法不同，我们没有将 UI 和数据库直接耦合在一起——这种方法虽然能快速得到结果，但随着时间的推移会带来痛苦和麻烦。其次，我们在开发过程中一直在创建单元测试，这些测试使我们能够以一种自然的方式验证应用程序的行为，而这在使用 Web Forms 的 `GridView` 控件时几乎是不可能的。

最后，请记住，本章的大部分内容都用于创建构建应用程序所需的基础设施。例如，我们只需要定义和实现一次存储库，而现在我们已经完成了这一步，我们将能够快速轻松地构建和测试新功能，正如后续章节将展示的那样。



### 优化 URL

目前页面链接功能已实现，但仍通过查询字符串向服务器传递页面信息，例如：

`http://localhost/?page=2`

我们可以做得更好，具体方法是创建一种遵循*可组合 URL* 模式的方案。可组合 URL 对用户而言更直观，例如：

`http://localhost/Page2`

幸运的是，MVC 利用 ASP.NET 路由功能，使得更改 URL 方案变得非常容易。我们只需在 `Global.asax.cs` 的 `RegisterRoutes` 方法中添加一条新路由，如清单 7-23 所示。

![图 66](img/index-188_1.png)

### 清单 7-23. 添加新路由

```
public static void RegisterRoutes(RouteCollection routes) {

routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(

null, // 无需指定名称

"Page{page}",

new { Controller = "Product", action = "List" }

);

routes.MapRoute(

"Default", // 路由名称

"{controller}/{action}/{id}", // 带参数的 URL

new { controller = "Product", action = "List", id = UrlParameter.Optional }

);

}
```

务必在 `Default` 路由之前添加此路由。如第 11 章所述，路由按列出的顺序处理，我们需要新路由优先于现有路由。

这是更改产品分页 URL 方案所需的唯一修改。

MVC 框架与路由功能紧密集成，因此此类更改会自动反映在 `Url.Action` 方法（我们在 `List.cshtml` 视图中使用该方法生成页面链接）生成的结果中。如果目前您对路由机制感到困惑，不必担心——我们将在第 11 章详细解释。运行应用程序并导航至某个页面时，您将看到新的 URL 方案生效，如图 7-18 所示。

*图 7-18. 浏览器中显示的新 URL 方案*

### 样式化内容

我们已经构建了大量基础架构，应用程序开始初具规模，但尚未关注其外观。尽管本书并非关于网页设计或 CSS，但 SportStore 应用程序的设计过于简陋，削弱了其技术优势。在本节中，我们将对此进行改进。

![图 67](img/index-189_1.png)

> **注意** 在本节中，我们将要求您添加 CSS 样式，但不会解释其含义。如果您想了解更多关于 CSS 的知识，我们推荐 Michael Bowers 的《Pro CSS and HTML Design Patterns》（Apress, 2007）以及 David Schultz 和 Craig Cook 的《Beginning HTML with CSS and HTML》（Apress, 2007）。

我们将实现一个带有页眉的经典两栏布局，如图 7-19 所示。

*图 7-19. SportsStore 应用程序的设计目标*

### 在布局中定义公共内容

Razor 布局系统相当于 ASPX 母版页系统。我们可以在一个位置定义内容，然后选择性地将其应用于各个视图，从而在应用程序中创建一致的外观。我们在第 5 章中解释了 Razor 布局的工作原理及应用方式。创建 `Product` 控制器的 `List.cshtml` 视图时，我们要求您勾选使用布局的选项，但将指定布局的文本框留空。这样会使用默认布局 `_Layout.cshtml`，该文件位于 `SportsStore.WebUI` 项目的 `Views/Shared` 文件夹中。打开此文件并应用清单 7-24 所示的更改。

### 清单 7-24. 修改默认 Razor 布局

```
<!DOCTYPE html>

<html>

<head>

<title>@ViewBag.Title</title>

<link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />

<script src="@Url.Content("~/Scripts/jquery-1.4.4.min.js")"

type="text/javascript"></script>

</head>

<body>

<div id="header">

<div class="title">SPORTS STORE</div>

</div>

<div id="categories">

稍后在此处添加有用内容

</div>

<div id="content">

@RenderBody()

</div>
```



### 添加 CSS 规则

清单 7-24 中的 HTML 标记是 ASP.NET MVC 应用程序的典型特征。它简洁且纯粹是语义化的。它描述了内容，但完全没有说明内容应如何在屏幕上布局。

我们将使用 CSS 来告诉浏览器我们刚刚添加的元素应如何布局。

即使创建的是空项目，Visual Studio 也会自动为我们创建一个 CSS 文件。这个 `Site.css` 文件可以在 `SportsStore.WebUI` 项目的 `Content` 文件夹中找到。该文件已在 `_Layout.cshtml` 文件中被引用，如下所示：

```html
<link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
```

**提示** 请注意，清单 7-24 中引用的 CSS 和 JavaScript 文件是通过 `@Url.Content` 方法完成的。与 ASPX 视图引擎不同，Razor 不会自动将波浪号字符（`~`）解释为应用程序根目录的引用，因此我们必须使用这个辅助方法来显式地完成此操作。

打开 `Site.css` 文件，并将清单 7-25 中所示的样式添加到文件底部（不要删除 `Site.css` 中的现有内容）。您无需手动输入这些内容。您可以作为本书附带的代码示例的一部分，下载这些 CSS 新增内容以及项目的其余部分。

*清单 7-25. 定义 CSS*

```css
BODY { font-family: Cambria, Georgia, "Times New Roman"; margin: 0; }

DIV#header DIV.title, DIV.item H3, DIV.item H4, DIV.pager A {
  font: bold 1em "Arial Narrow", "Franklin Gothic Medium", Arial;
}

DIV#header { background-color: #444; border-bottom: 2px solid #111; color: White; }

DIV#header DIV.title { font-size: 2em; padding: .6em; }

DIV#content { border-left: 2px solid gray; margin-left: 9em; padding: 1em; }

DIV#categories { float: left; width: 8em; padding: .3em; }

DIV.item { border-top: 1px dotted gray; padding-top: .7em; margin-bottom: .7em; }

DIV.item:first-child { border-top:none; padding-top: 0; }

DIV.item H3 { font-size: 1.3em; margin: 0 0 .25em 0; }

DIV.item H4 { font-size: 1.1em; margin:.4em 0 0 0; }

DIV.pager { text-align:right; border-top: 2px solid silver;
  padding: .5em 0 0 0; margin-top: 1em; }

DIV.pager A { font-size: 1.1em; color: #666; text-decoration: none;
  padding: 0 .4em 0 .4em; }

DIV.pager A:hover { background-color: Silver; }

DIV.pager A.selected { background-color: #353535; color: White; }
```

如果您运行该应用程序，您会发现外观有所改善——至少是稍微改善了一点。这些变化如图 7-20 所示。

*图 7-20. 设计增强后的 SportStore 应用程序*

### 创建分部视图

作为本章的收尾技巧，我们将重构应用程序以简化 `List.cshtml` 视图。我们将创建一个*分部视图*，它是嵌入到另一个视图中的内容片段。分部视图包含在它们自己的文件中，并且可以在多个视图中重用，这有助于减少重复，特别是当您需要在应用程序的多个位置渲染相同类型的数据时。

要添加分部视图，请右键单击 `SportsStore.WebUI` 项目中的 `/Views/Shared` 文件夹，然后从弹出菜单中选择 **添加** > **视图**。将视图名称设置为 `ProductSummary`。我们想要显示产品的详细信息，因此从 **模型类** 下拉菜单中选择 `Product` 类，或者手动输入完全限定的类名。勾选 **创建为分部视图** 选项，如图 7-21 所示。

*图 7-21. 创建分部视图*

单击 **添加** 按钮，Visual Studio 将在 `/Views/Shared/ProductSummary.cshtml` 处创建一个分部视图文件。分部视图与常规视图非常相似，不同之处在于，渲染时它生成的是 HTML 片段，而不是完整的 HTML 文档。如果您打开 `ProductSummary` 视图，您会发现它只包含模型视图指令，该指令设置为我们的 `Product` 领域模型类。应用清单 7-26 中所示的更改。



*列表 7-26 向 ProductSummary 分部视图添加标记*

```html
@model SportsStore.Domain.Entities.Product

<div class="item">

<h3>@Model.Name</h3>

@Model.Description

<h4>@Model.Price.ToString("c")</h4>

</div>
```

第 7 章 ■ SPORTSSTORE：一个真实的应用程序

现在我们需要更新 `Views/Products/List.cshtml`，使其使用该分部视图。你可以在列表 7-27 中看到这一变化。

*列表 7-27 从 List.cshtml 中使用分部视图*

```html
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
ViewBag.Title = "Products";
}

@foreach (var p in Model.Products) {
Html.RenderPartial("ProductSummary", p);
}

<div class="pager">
@Html.PageLinks(Model.PagingInfo, x => Url.Action("List", new {page = x}))
</div>
```

我们将原本位于 `List.cshtml` 视图中 `foreach` 循环内的标记移到了新的分部视图中。我们使用 `Html.RenderPartial` 辅助方法来调用该分部视图。其参数分别是视图名称和视图模型对象。

**提示** `RenderPartial` 方法不像大多数其他辅助方法那样返回 HTML 标记。相反，它直接将内容写入响应流，这就是为什么我们必须像编写完整的 C# 代码行一样，使用分号来调用它。

这比缓冲从分部视图渲染出的 HTML 效率稍高一些，因为无论如何它都会被写入响应流。如果你更喜欢一致的语法，可以使用 `Html.Partial` 方法，该方法与 `RenderPartial` 方法功能完全相同，但会返回一个 HTML 片段，并且可以像 `@Html.Partial("ProductSummary", p)` 这样使用。

像这样切换到分部视图是一种良好的实践，但它不会改变应用程序的外观。如果你运行它，会发现显示效果与之前相同，如图 7-22 所示。

![图片 70](img/index-194_1.png)

第 7 章 ■ SPORTSSTORE：一个真实的应用程序

*图 7-22 应用分部视图*

### 总结

在本章中，我们构建了 SportsStore 应用程序的大部分核心基础设施。目前它还没有太多可以向客户展示的功能，但在幕后，我们已经有了领域模型的雏形，以及一个由 SQL Server 和 Entity Framework 支持的产品仓库。我们有一个控制器 `ProductController`，它可以生成分页的产品列表，并且我们已经设置了依赖注入以及一个简洁友好的 URL 方案。

如果本章让你感觉做了很多准备工作但收益甚微，那么下一章将会平衡这种局面。

既然我们已经解决了基本要素，就可以继续前进，添加所有面向客户的功能：按类别导航、购物车以及结账流程。

