# ASP.NET 身份验证与安全

事实上，关于安全与身份验证的细节足以写成一本书。如前所述，`ASP.NET Identity` 基于 `OWIN`，将身份验证与对 `IIS` 的依赖分离开来。虽然这种分离在使用 `.NET 4.6` 框架的 `MVC` 中并不明显，但如果你在 `ASP.NET Web API` 中自行托管服务，这一点就至关重要。

## RouteConfig

早期版本的 `ASP.NET Web Forms` 根据项目的物理文件夹结构定义网站 URL。虽然可以通过 `HttpModules` 和 `HttpHandlers` 更改，但这远非理想方案。`MVC` 从一开始就包含路由功能，使你能够塑造 URL 以更好地满足用户需求。本章稍后将对此进行更详细的介绍。

## Content 文件夹

`Content` 文件夹用于存放网站的 CSS 文件。通常也用于存放图片和其他非程序性内容。与这里列出的许多文件夹不同，该文件夹名称并非强制依赖，只是一种约定俗成的惯例。

`ASP.NET MVC` 内置了 `Bootstrap`，这是当今最流行的 HTML、CSS 和 JavaScript 框架之一。两个默认的 CSS 文件（`bootstrap.css` 和 `bootstrap.min.css`）是 `Bootstrap` 的一部分，而 `site.css` 则用于存放你网站特有的 CSS。

### Bootstrap

`Bootstrap` 是一个开源的 HTML、CSS 和 JavaScript 框架，用于开发响应式、移动优先的网站。微软从 `MVC4` 开始集成 `Bootstrap`，并继续在 `MVC5` 中提供，`MVC5` 的默认项目模板使用 `Bootstrap` 来样式化脚手架页面。虽然本书没有足够篇幅深入介绍 `Bootstrap`，但你将在本章中使用 `Bootstrap` 的一些功能为网站添加额外样式。

## Fonts 文件夹

`Bootstrap` 内置了 `GlyphIcons-Halflings` 字体集，你将在本章稍后使用它来增强应用程序的用户界面。`MVC` 项目模板附带的 `Bootstrap` 版本要求字体文件位于 `Fonts` 文件夹中。

## Scripts 文件夹

`Scripts` 文件夹用于存放 JavaScript 文件。表 34-7 列出了默认模板附带的文件及其用途。

表 34-7. ASP.NET MVC 项目模板中的 JavaScript 文件

| JavaScript 文件 | 用途说明 |
| --- | --- |
| `_references.js` | `_references.js` 文件用于 Visual Studio IntelliSense。你可以在此文件中添加指向自定义 JavaScript 文件的额外引用。 |
| `bootstrap.js` `bootstrap.min.js` | 这些是 `Bootstrap` 的 JavaScript 文件。`.min` 文件是预压缩版本。 |
| `jquery-1.x.intellisense.js` `jquery-1.x.js` `jquery-1.x.min.js` `jquery-1.x.min.map` | `jQuery` 是 Web 开发人员的主流 JavaScript 框架。除了 DOM 操作功能外，还有许多框架依赖于 `jQuery`，包括 `MVC` 项目模板中使用的验证插件。`MVC` 项目模板附带的是较旧版本的 `jQuery`。在下一节中，你将把它们更新到当前版本。 |
| `jquery.validate-vsdoc.js` `jquery.validate.js` `jquery.validate.min.js` | `jQuery Validate` 插件使客户端验证变得更加简单。`vsdoc` 文件用于 Visual Studio IntelliSense，`.min` 文件是预压缩版本。 |
| `jquery.validate.unobtrusive.js` `jquery.validate.unobtrusive.min.js` | `Unobtrusive jQuery Validation` 插件与 `jQuery Validation` 配合使用，利用 HTML5 属性进行客户端验证。 |
| `modernizr-2.x.js` | `Modernizr` 包含一系列快速测试（`Modernizr` 术语中称为“检测”），用于确定浏览器能力。它直接针对浏览器工作，而不是依赖可能过时的浏览器能力文件。 |
| `respond.js` `respond.min.js` | `Respond.js` 是一个实验性的 `jQuery` 插件，用于构建具有响应式内容的网站。 |

## 将 NuGet 包更新到最新版本

如你所见，构成核心 `MVC` 项目模板的文件和包*非常*多，其中许多是开源框架。开源项目的更新速度远快于微软能够（或应该）发布 Visual Studio 更新的速度。几乎可以肯定，一旦你创建新项目，这些包就已经过时了。

幸运的是，更新它们只需运行 `NuGet` 图形界面即可。右键单击项目，从上下文菜单中选择**管理 NuGet 包**。加载 `NuGet 包管理器` 后，将**筛选器**更改为**已安装**，这样只会显示已安装的包。带有向上蓝色箭头的包表示有可用更新，如图 34-6 所示。继续更新所有包。

![9781484213339_Fig34-06.jpg](img/image02069.jpeg)

图 34-6. 更新 NuGet 包

## 试驾你的网站

在继续阅读本章之前，运行项目并点击浏览，看看默认项目模板包含了什么。你会发现已经为你构建了很多内容。模板包含菜单、多个屏幕和登录功能（附带注册屏幕）。图 34-7 显示了主页。

![9781484213339_Fig34-07.jpg](img/image02070.jpeg)

图 34-7. 默认主页

如前所述，`Bootstrap` 是一个*响应式*框架，这意味着它能够根据视口调整用户界面。缩小浏览器窗口大小，你会看到主页变为更适合移动设备显示，如图 34-8 所示。菜单变为标准的“汉堡包”图标，三个“了解更多”部分的水平布局变为垂直布局。

![9781484213339_Fig34-08.jpg](img/image02071.jpeg)

图 34-8. 主页的响应式视图

## 路由

路由是 `MVC` 将 URL 请求匹配到应用程序中控制器和操作的方式，而不是旧 Web Forms 中将 URL 匹配到文件结构的方式。再次运行 `CarLotMVC` 项目，注意 URL 基本上是空的。在我的机器上，URL 是 `http://localhost:14264`（在你的机器上，端口号很可能不同）。现在点击**联系**链接，URL 变为 `http://localhost:14264/Home/Contact`。检查你的解决方案，并没有 `Home/Contact` 的文件夹路径。这是因为路由表将 `Home/Contact` 的 URL 请求映射到执行 `HomeController.cs` 类中的 `Contact()` 操作方法。（你将在本章稍后了解更多关于控制器和操作的内容。）

### URL 模式

路由条目由 URL 模式组成，这些模式包含变量占位符和字面量，并放入一个称为*路由表*的集合中，每个条目定义了一个不同的 URL 模式用于匹配。变量占位符可以是自定义变量，也可以是预定义变量列表中的变量。例如，`{controller}` 和 `{action}` 指向控制器和操作。占位符 `{id}` 是自定义的，会被转换为操作的参数。当 URL 与路由表进行匹配时，过程是串行且有序的。它按照条目添加的顺序，将 URL 与集合中的条目进行匹配。当找到第一个匹配项时，过程停止；即使路由表中后面有*更优*的匹配项，也不会继续。这是在添加路由表条目时需要牢记的重要考虑因素。

打开 `RouteConfig.cs`（位于 `App_Start` 文件夹中），检查其内容，如下所示：

```csharp
public class RouteConfig {
    public static void RegisterRoutes(RouteCollection routes) {
        routes.IgnoreRoute("{resource}.axd/{*pathInfo}");
        routes.MapRoute(
            name: "Default",
            url: "{controller}/{action}/{id}",
            defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
        );
    }
}
```

第一行指示路由引擎忽略对具有`.axd`扩展名的请求，该扩展名表示一个`HttpHandler`。`IgnoreRoute()`方法将请求传递回 Web 服务器（此处为 IIS）。`{*pathinfo}`模式处理可变数量的参数，将匹配范围扩展到任何包含`HttpHandler`的 URL。

`MapRoute()`方法向路由表中添加一个新条目。该调用指定了名称、URL 模式以及 URL 模式中变量的默认值。前面示例中的 URL 模式与之前讨论的相同，即在指定控制器上调用指定操作，并将`{id}`条目作为参数传递给操作方法。一个可由该路由处理的示例 URL 是`Inventory/Add/5`。这将调用`InventoryController`上的`Add()`操作方法，并将 5 传递给`id`参数。

默认值指定如何填充部分 URL 中的空白。在前面的代码中，如果 URL 中未指定任何内容（例如`http://localhost:14264`），则路由引擎将调用`HomeController`类的`Index()`操作方法，且不带任何`id`参数。默认值是渐进式的，意味着它们可以从右向左排除。输入像`http://localhost14264/Add/5`这样的 URL 将无法匹配`{controller}/{action}/{id}`模式。

## 为联系人和关于页面创建路由

当然，当你的网站部署后，URL 不会是`localhost:14264`，而会是像`http://skimedic.com`这样有意义的地址。路由的优势之一在于能够根据用户的需求塑造 URL。这意味着创建易于记忆且便于搜索引擎发现的 URL。例如，除了`http://skimedic.com/Home/Contact`和`http://skimedic.com/Home/About`之外，最好也能通过`http://skimedic.com/Contact`和`http://skimedic.com/About`访问它们（当然，不能丢失较长的映射）。使用路由，这很容易实现。

打开`RouteConfig.cs`，并在`IgnoreRoutes`调用*之后*、默认路由*之前*添加以下代码行：

```csharp
routes.MapRoute("Contact", "Contact", new { controller = "Home", action = "Contact" });
```

这行代码向路由表中添加了一个名为`Contact`的新条目，该条目仅包含一个字面值`Contact`。它映射到`Home/Contact`，不是作为默认值，而是作为硬编码值。要测试这一点，请运行应用程序，并点击“Contact”链接。URL 将变为`http://localhost:14264/Contact`，这正是你想要的——一个便于客户记忆的 URL。

现在将 URL 更新为`http://localhost:14264/Home/Contact/Foo`。它仍然有效！这是因为该 URL 未能匹配路由表中的第一个条目，从而落入并匹配了第二个路由条目。现在将浏览器中的 URL 更新为`http://localhost:14264/Home/Contact/Foo/Bar`。这次它失败了，因为它不匹配任何路由。通过向模式中添加`{*pathinfo}`来修复此问题。这允许任意数量的额外 URL 参数。将`Contact`路由条目更新为以下内容：

```csharp
routes.MapRoute("Contact", "Contact/{*pathinfo}", new { controller = "Home", action = "Contact" });
```

现在，当你输入 URL `http://localhost:14264/Home/Contact/Foo/Bar`时，它仍然显示“Contact”页面。任务完成。这对你的用户来说是一个易于记忆的 URL，即使他们在末尾添加了一堆额外的垃圾内容，他们仍然可以找到你的页面。

为了完成这个练习，请在`Contact`条目之后立即添加以下代码行，为“About”页面创建一个路由：

```csharp
routes.MapRoute("About", "About/{*pathinfo}", new { controller = "Home", action = "About" });
```

## 使用路由重定向用户

路由的另一个优势是，你不再需要为网站中的其他页面硬编码 URL。路由条目是双向使用的，不仅用于匹配传入请求，还用于构建你网站的 URL。例如，打开`Views/Shared`文件夹中的`_Layout.cshtml`文件。注意这一行（暂时不用担心语法；你很快就会学到）：

```csharp
@Html.ActionLink("Contact", "Contact", "Home")
```

`ActionLink()` HTML 辅助方法为`Home`控制器中的`Contact`操作创建一个显示文本为 *Contact* 的超链接。就像传入请求一样，路由引擎从顶部开始向下查找，直到找到匹配项。这一行匹配你本章前面添加的`Contact`路由，并用于创建以下链接：

```html
<a href="/Contact">Contact</a>
```

如果你没有添加 Contact 路由，路由引擎会创建以下内容：

```html
<a href="/Home/Contact">Contact</a>
```

![图片](img/image01664.jpeg) **注意** 本节介绍了一些我尚未涵盖的新项目，例如`@`语法、`Html`对象和`_Layout.cshtml`文件。这些内容很快就会全部介绍。主要收获是，路由表不仅用于解析传入请求并将其发送到适当的资源进行处理，还用于根据指定的资源创建 URL。

## 添加 AutoLotDAL

应用程序需要数据，CarLotMVC 也不例外。首先将 第 31 章 中的 AutoLotDAL 项目及其所有文件复制到`CarLotMVC`文件夹中（与 CarLotMVC 解决方案文件同级）。你也可以从源代码下载的 `第 34 章` 子文件夹中复制该项目。你将基于在 `第 31 章` 中构建的数据访问库进行更新，因此不能仅仅引用 DLL。

通过右键单击 CarLotMVC 解决方案，选择“添加”![图片](img/image01665.jpeg) “现有项目”，导航到`AutoLotDAL`文件夹，然后选择`AutoLotDAL.csproj`，将该项目添加到你的解决方案中。通过右键单击 CarLotMVC 项目，并从上下文菜单中选择“添加”![图片](img/image01665.jpeg) “引用”，来添加对 AutoLotDAL 的引用。在“引用管理器”对话框中，在左侧边栏中选择“项目”![图片](img/image01665.jpeg) “解决方案”，勾选 AutoLotDAL 旁边的复选框（如 图 34-9 所示），然后单击“确定”。

![9781484213339_Fig34-09.jpg](img/image02072.jpeg)

图 34-9. 添加 AutoLotDAL 的项目引用

下一步是将 AutoLot 数据库的连接字符串添加到 CarLotMVC 的`Web.config`文件中。由于 ASP.NET Identity 使用实体框架 (EF)，你不需要像构建 Web Forms 网站时那样安装 EF 包。你只需要添加另一个连接字符串。打开`Web.config`文件并找到`<connectionStrings>`元素。要么从 AutoLotDAL 项目的`App.config`文件中复制`AutoLotConnection`值，要么手动添加`AutoLotConnection`值，如下所示（根据你安装 SQL Server Express 的方式，你的值可能与此处显示的值略有不同）：

```xml
<connectionStrings>
  <!-- 为简洁起见，省略了默认连接 -->
    <add name="AutoLotConnection" connectionString="data source=localhost\SQLEXPRESS2014;initial catalog=AutoLot;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework" providerName="System.Data.SqlClient" />
  </connectionStrings>
```

![图片](img/image01664.jpeg) **注意** 你可能已经注意到 ASP.NET Identity 使用 LocalDb（一种轻量级的 SQL Server 版本，无需管理）作为数据源，并且你当然可以在 ASP.NET MVC 项目中使用 LocalDb（许多开发人员都这样做）。

由于本书从第 21 章开始，所有数据驱动的示例都使用同一个数据库，因此我决定创建一个 SQL Express 数据库，而不是使用 LocalDb。这会影响你构建此网站的方式吗？不，不会。最终结果是一样的，我希望专注于 C#，并让 SQL Server 方面保持简单且不显眼。

## 控制器与操作方法

如前所述，当浏览器发出请求时，该请求（通常）会被映射到特定控制器类的操作方法。虽然听起来很复杂，但实际上相当直接。控制器是一个继承自两个抽象类之一的类：`Controller` 或 `AsyncController`。请注意，你也可以通过实现 `IController` 从头创建控制器，但这超出了本书的范围。操作方法则是控制器类的一个方法。

### 添加 Inventory 控制器

理解这一点的最佳方法是使用 Visual Studio 中的内置助手添加一个带有操作方法的新控制器。右键单击项目中的 `Controllers` 文件夹，然后选择“添加”![image](img/image01665.jpeg) “控制器”，如图 34-10 所示。

![9781484213339_Fig34-10.jpg](img/image02073.jpeg)

图 34-10。为新控制器启动“添加脚手架”对话框

这将弹出“添加脚手架”对话框，如图 34-11 所示。有多个选项可供选择，你需要选择“包含视图的 MVC5 控制器，使用 Entity Framework”。

![9781484213339_Fig34-11.jpg](img/image02074.jpeg)

图 34-11。“添加脚手架”对话框

这将弹出一个额外的对话框（如图 34-12 所示），允许你指定控制器和操作方法的类型。第一个问题是指定模型类，这决定了控制器和操作方法的类型。从下拉列表中选择 `Inventory` 类。下一个问题要求你指定上下文类。如果你不选择，向导会为你创建一个。对于数据上下文，选择 `AutoLotEntities`。下一个选项是使用 `async` 操作方法。选择最符合你项目需求的选项。对于此示例，请选中“使用异步控制器操作”复选框。“生成视图”选项（默认开启）指示向导为每个操作方法创建一个相关视图。“引用脚本库”选项指示包含用于 jQuery 验证的渲染。“使用布局页”选项将在本章后面讨论。保持这三个选项（生成视图、引用脚本库和使用布局页）处于选中状态，并将名称从 `InventoriesController` 更改为 `InventoryController`。

![9781484213339_Fig34-12.jpg](img/image02075.jpeg)

图 34-12。选择模型、上下文和其他选项

![Image](img/image01664.jpeg) **注意** Visual Studio 中有许多 MVC 工具辅助功能。你刚刚看到了如何调用“新建控制器向导”，该向导使用脚手架创建控制器和一系列视图（基于你在向导中的回答）。如果你右键单击 `Views` 文件夹，会有一个用于添加新视图的菜单项，“新建视图向导”会调用视图脚手架。如果你右键单击一个操作，可以添加一个新视图（该视图将被放置在 `Views/Controller` 文件夹中，名称与操作相同），或者你可以导航到相应的视图。所有这些功能都依赖于前面讨论的约定，因此如果你遵循规则，一切都会很顺利！

这会为你完成几件事。首先，它在 `Controllers` 文件夹中创建了一个 `InventoryController` 类。它还在 `Views` 文件夹中创建了一个 `Inventory` 文件夹，并在该文件夹下添加了五个视图。我们现在将详细检查每一个。

### 检查脚手架生成的视图

要无需修改 URL 即可访问新视图，你需要为它们创建一个菜单项。打开 `_Layout.cshtml`（位于 `Views/Shared` 下），找到包含 `@Html.ActionLink(" Home", "Index","Home")` 的行。复制该行并将其粘贴到下方。将该行更新为以下内容：

```
<li>@Html.ActionLink("Inventory", "Index", "Inventory")</li>
```

在运行程序之前，你需要更改项目的启动设置。在解决方案资源管理器中选择 `CarLotMVC` 项目，右键单击并选择“属性”。在左侧边栏中导航到“Web”，然后在“启动操作”下选择“特定页”（将值留空），如图 34-13 所示。这将使 Visual Studio 在根目录（例如 `http://localhost:14264`）启动你的网站。

![9781484213339_Fig34-13.jpg](img/image02076.jpeg)

图 34-13。更新 Web 启动操作

现在运行程序，单击“Inventory”链接，然后尝试查看、编辑、创建和删除汽车。这些视图不会赢得任何设计奖项，但它们功能齐全。你将在下一节中升级 UI，但现在，让我们更详细地检查控制器和操作方法。

### MVC 控制器

打开 `InventoryController.cs` 类。注意它遵循以单词 *Controller* 结尾的约定。它还派生自抽象类 `Controller`。有一系列方法（操作），例如 `Index()`、`Edit()` 等。你将依次检查每个方法以及修饰它们的属性。最后，有一个 `Dispose()` 重写，你可以用它来强制垃圾回收控制器使用的任何昂贵资源。

### 操作结果

操作通常返回一个 `ActionResult`（对于 `async` 操作，则返回 `Task<ActionResult>`）。有几种类型派生自 `ActionResult`，表 34-8 列出了一些更常见的类型。

表 34-8。典型的 `ActionResult` 派生类

| 操作结果 | 含义 |
| --- | --- |
| `ViewResult` `PartialViewResult` | 返回一个视图（或分部视图）作为网页 |
| `RedirectResult` `RedirectToRouteResult` | 重定向到另一个操作 |
| `JsonResult` | 向客户端返回序列化的 JSON 结果 |
| `FileResult` | 向客户端返回二进制文件内容 |
| `ContentResult` | 向客户端返回用户定义的内容类型 |
| `HttpStatusCodeResult` | 返回特定的 HTTP 状态码 |

### 使用 Inventory 仓库

`InventoryController` 类中的第一行创建了一个新的 `AutoLotEntities` 实例，这正是你告诉向导要使用的。你需要将其更改为使用 `InventoryRepo` 类。在类的顶部添加一个 `InventoryRepo` 实例变量，如下所示：

```
private readonly InventoryRepo _repo = new InventoryRepo();
```

接下来，在 `Dispose` 重写中释放该实例：

```
protected override void Dispose(bool disposing)
{
  if (disposing)
  {
    db.Dispose();
    _repo.Dispose();
  }
  base.Dispose(disposing);
}
```

### Index 操作

`Index` 操作获取所有 `Inventory` 记录并将数据返回给视图（下一节将详细介绍视图）。更新调用以使用 `InventoryRepo` 类，而不是直接调用 `AutoLotEntities` 类。

```
public async Task<ActionResult> Index()
{
  return View(await _repo.GetAllAsync());
}
```

前面代码片段中的 `View()` 调用是 `Controller` 基类中的一个重载方法，并返回一个新的 `ViewResult`。当未传入视图名称时（如你刚刚看到的版本），按照约定，视图将以操作方法命名，并位于以控制器命名的文件夹中，在本例中为 `Views/Inventory/Index.cshtml`。你也可以更改视图名称，并将新名称传递给 `View()` 方法。

例如，如果你将视图命名为 `Foo.cshtml`，则应如下调用 `View()` 方法：

```
return View("Foo",await _repo.GetAllAsync());
```

### 详细信息操作

`Details()` 操作方法返回单个 `Inventory` 记录的所有详细信息。格式为 `http://mysite.com/Inventory/Details/5` 的 URL 将映射到 `InventoryController` 的 `Details()` 操作方法，其中包含一个名为 `id`、值为 5 的参数。请更新此方法，使其调用 `_repo.GetOneAsync(id)` 而不是直接调用 `AutoLotEntities`，如下所示：

# ASP.NET MVC 操作方法详解

## Details 操作

```csharp
// GET: Inventory/Details/5
public async Task<ActionResult> Details(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    var inventory = await _repo.GetOneAsync(id);
    if (inventory == null)
    {
        return HttpNotFound();
    }
    return View(inventory);
}
```

在这个看似简单的方法中有几个有趣的点。回顾路由讨论，`id` 参数是可选的，因此 URL `/Inventory/Details` 将正确映射到此方法。但是，如果没有向方法传递 `id` 值，就无法获取 `Inventory` 记录，因此该方法会返回 `HttpStatusCode` 400（错误请求）。尝试运行应用程序并输入 `Inventory/Details`（省略 URL 中的 `id` 部分），你应该会看到一个类似于图 34-14 的错误页面。

![9781484213339_Fig34-14.jpg](img/image02077.jpeg)

图 34-14. 返回 `HttpStatusCode`（错误请求）

同样，如果找不到库存记录，操作方法会返回 `HttpNotFound`（404）状态码。

最后，如果 URL 格式正确且找到了 `Inventory` 记录，则会将 `Views/Inventory/Details.cshtml` 页面返回给客户端。

## 创建操作

接下来，检查 `Create()` 操作方法，你会看到两个 `Create()` 方法：一个不带参数，另一个接受一个 `Inventory` 对象作为参数。

### HttpGet

不带任何参数的 `Create()` 方法处理 `HttpGet` 请求，不调用数据库（这很合理，因为用户不是在创建新记录，而是在检索记录），并返回 `~/Views/Inventory/Create.cshtml` 视图。

```csharp
// GET: Inventory/Create
public ActionResult Create()
{
    return View();
}
```

暂时不必担心视图细节；我很快会介绍。

### HttpPost

接受 `Inventory` 对象作为参数（使用隐式模型绑定实例化）的 `Create()` 重载方法有两个方法级属性 `[HttpPost]` 和 `[ValidateAntiForgeryToken]`，以及一个参数级属性 `[Bind]`。当用户点击创建表单的提交按钮时（假设所有客户端验证都通过），将执行此版本。

## 模型绑定

回顾第 32 章，模型绑定会获取所有表单、查询字符串等名称-值对，并尝试使用反射重新构建指定的类型。有显式模型绑定和隐式模型绑定。在每种情况下，模型绑定引擎都会尝试将值（来自提交的表单值中的名称-值对）分配给目标类型上的匹配属性。如果无法分配一个或多个值（例如，由于数据类型转换问题或验证错误），它会将 `ModelState.IsValid` 设置为 `false`。如果所有匹配的属性都成功分配，它会将 `ModelState.IsValid` 设置为 `true`。除了 `IsValid` 属性之外，`ModelState` 是一个 `ModelStateDictionary`，包含每个失败属性的错误信息以及模型级别的错误信息。如果你想为某个属性添加特定错误，可以编写如下代码：

```csharp
ModelState.AddModelError("Name","Name is required");
```

如果你想为整个模型添加错误，请对属性名称使用 `string.Empty`，如下所示：

```csharp
ModelState.AddModelError(string.Empty, $"Unable to create record: {ex.Message}");
```

对于显式模型绑定，你调用 `TryUpdateModel()`，并传入一个类型实例。如果模型绑定失败，`TryUpdateModel()` 调用返回 `false`。例如，你可以这样编写 `Create()` 方法：

```csharp
public async Task<ActionResult> Create()
{
  var inv = new Inventory();
  if (TryUpdateModel(inv))
  {
    //保存数据
  }
}
```

对于隐式模型绑定，你将所需的类型用作方法的参数。模型绑定引擎对参数执行的操作与上一个示例中对 `TryUpdateModel()` 执行的操作相同。

```csharp
public async Task<ActionResult> Create(Inventory inventory)
{
  if (ModelState.IsValid)
  {
    //保存数据；
  }
}
```

## HttpPost 与 HttpGet

虽然 ASP.NET Web Forms 在很大程度上忽略了 `HttpGet` 和 `HttpPost` 之间的区别，但 MVC 恰当地使用了 HTTP 动词。超文本传输协议（HTTP）将 `HttpGet` 调用定义为从服务器请求数据，将 `HttpPost` 调用定义为将数据提交到特定资源进行处理。

在 MVC 中，任何没有 HTTP 属性（例如 `HttpPost`）的操作都将作为 `HttpGet` 操作执行。要指定 `HttpPost`（一种将提交数据并可能更新的操作），你必须使用 `[HttpPost]` 属性修饰你的操作。

## 防伪令牌

作为抵御黑客攻击的众多武器之一，`AntiForgeryToken` 是一个添加到视图中的表单值。当 `HttpPost` 请求进来时，只要存在 `[ValidateAntiForgeryToken]` 属性，就会验证该令牌。虽然它不是安全的一站式解决方案（Web 安全超出了本书的范围），但每个表单都应添加一个 `AntiForgeryToken`，并且每个 `HttpPost` 操作都应验证它。

## Bind 属性

`Create()` 和 `Edit()` 操作方法中的 `Bind` 属性允许你设置白名单、黑名单或为属性添加前缀（本章不涉及）。当字段被列入白名单时，它们是唯一会通过模型绑定分配的字段，有助于保护你的数据免受用户过度提交数据的影响。黑名单则从模型绑定中排除属性。在 `Create()` 方法中，所有字段都被列入白名单，但你只希望提交 `Make`、`Color` 和 `PetName`。从 `Include` 部分中移除 `CarId` 和 `Timestamp` 字段，如下所示：

```csharp
public async Task<ActionResult> Create([Bind(Include = "Make,Color,PetName")] Inventory inventory)
```

## 现在来看代码……

如果模型状态无效，该方法会将 `Create` 视图连同当前数据一起发送回用户，让他们有机会更正任何错误数据。如果模型状态确实有效，并且值已由存储库成功保存，则操作方法会返回一个 `RedirectToAction`，将用户重定向到库存控制器的 `Index` 操作方法。成功保存后重定向到 `Index` 视图可防止用户再次点击“创建”按钮，从而避免重复提交。如果在保存过程中抛出错误，则会向 `ModelState` 添加一个新的 `ModelError`，并将用户发送回“创建”页面以重试。注意：我喜欢翻转初始的 `if` 语句，以使方法更具可读性。最后的更改是使用存储库的 `AddAsync()` 方法。更新后的代码应如下所示：

```csharp
[HttpPost][ValidateAntiForgeryToken]
public async Task<ActionResult> Create([Bind(Include = "Make,Color,PetName")] Inventory inventory)
{
  if (!ModelState.IsValid) { return View(inventory); }
  try
  {
    await _repo.AddAsync(inventory);
    return RedirectToAction("Index");
  }
  catch (Exception ex)
  {
    ModelState.AddModelError(string.Empty, $"Unable to create record: {ex.Message}");
    return View(inventory);
  }
}
```

## 编辑操作

与 `Create()` 操作方法类似，`Edit()` 操作方法也有两个：一个处理 `HttpGet` 请求，另一个处理 `HttpPost` 请求。

#### HttpGet

第一个 `Edit()` 方法接收一个 `id` 参数，与 `Details()` 的 `HttpGet` 方法相同。请确保将方法改为使用 `Inventory` 仓储，而不是 `AutoLotEntities`。

```csharp
public async Task<ActionResult> Edit(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    Inventory inventory = await _repo.GetOneAsync(id);
    if (inventory == null)
    {
        return HttpNotFound();
    }
    return View(inventory);
}
```

#### HttpPost

与 `Create()` 操作方法类似，当用户点击编辑表单的提交按钮时（假设所有客户端验证均通过），将执行此版本。如果模型状态无效，该方法将再次返回编辑视图，并发送 `Inventory` 对象的当前值。如果模型状态有效，则将 `Inventory` 对象发送到仓储尝试保存。除了常规的错误处理（如你在 `Create()` 方法中所用），你还需要添加对 `DbUpdateConcurrencyException` 的检查，当其他用户自该用户最初将记录加载到网页后更新了该记录时，将引发此异常。如果一切顺利，操作方法将返回 `RedirectToAction` 结果，将用户重定向到 `InventoryController` 的 `Index()` 操作方法。

`Bind` 属性可以保持不变，因为所有值都需要来自表单，但要将方法改为使用仓储的 `AddAsync()` 方法，如下所示：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<ActionResult> Edit(
    [Bind(Include = "CarId,Make,Color,PetName,Timestamp")] Inventory inventory)
{
    if (!ModelState.IsValid) { return View(inventory); }
    try
    {
        await _repo.SaveAsync(inventory);
        return RedirectToAction("Index");
    }
    catch (DbUpdateConcurrencyException)
    {
        ModelState.AddModelError(string.Empty, "无法保存记录。另一用户已更新该记录。");
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $"无法保存记录：{ex.Message}");
    }
    return View(inventory);
}
```

![Image](img/image01664.jpeg) **注意** 正如你在第 23 章中所见，`DbUpdateConcurrencyException` 为你（开发者）提供了大量信息。由于篇幅限制，本章将不演示如何利用该功能。

### 删除操作

`Delete()` 操作方法也有两个：一个处理 `HttpGet` 请求，另一个处理 `HttpPost` 请求。

#### HttpGet

第一个 `Delete()` 方法接收一个 `id` 参数，与 `Details()` 和 `Edit()` 的 `HttpGet` 方法相同。请确保将 `HttpGet` 版本改为使用 `Inventory` 仓储，而不是 `AutoLotEntities`。

```csharp
public async Task<ActionResult> Delete(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    Inventory inventory = await _repo.GetOneAsync(id);
    if (inventory == null)
    {
        return HttpNotFound();
    }
    return View(inventory);
}
```

#### HttpPost

当用户点击删除表单的提交按钮时，将执行此版本。此方法的自动生成版本仅将 `id` 作为参数，这意味着它与该方法的 `HttpGet` 版本具有相同的签名。由于不能有两个同名且签名相同的方法，向导将此方法命名为 `DeleteConfirmed()`，并添加了 `[ActionName("Delete")]` 属性。`AutoLotDAL` 会检查并发冲突，并且需要 `Timestamp` 属性以及 `CarId` 才能删除记录。你还希望有一个 `Inventory` 实例来显示任何模型错误。

为满足这些需求，只需将 `int id` 参数改为 `Inventory inventory`。此更改将使用隐式模型绑定从请求中获取 `Inventory` 记录值。

要删除记录，你只需要 `CarId` 和 `Timestamp` 属性。添加一个 `[Bind]` 属性，其 `Include` 值为 `"CarId,Timestamp"`，以将这些值提取到 `Inventory` 实例中，并忽略其余值。现在方法签名已与 `HttpGet` 版本不同，你可以将方法重命名为 `Delete()` 并移除 `ActionName` 属性。最后，更新方法以使用 `Inventory` 仓储的 `DeleteAsync()` 方法，并添加错误处理（与你在 `Edit()` 方法的 `HttpPost` 版本中所做相同）。代码的最终版本如下：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<ActionResult> Delete([Bind(Include="CarId,Timestamp")]Inventory inventory)
{
    try
    {
        await _repo.DeleteAsync(inventory);
        return RedirectToAction("Index");
    }
    catch (DbUpdateConcurrencyException)
    {
        ModelState.AddModelError(string.Empty, "无法删除记录。另一用户已更新该记录。");
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $"无法创建记录：{ex.Message}");
    }
    return View(inventory);
}
```

如果你现在运行项目并尝试删除一条 `Inventory` 记录，它将无法工作，因为视图没有发送 `Timestamp` 属性，只发送了 `CarId`。你稍后将修复此问题。

### Dispose 方法

最后，在 `Dispose()` 方法中，删除对 `AutoLotEntities` 变量（`db`）的释放，然后删除 `AutoLotEntities` 的类级变量。清理后的 `Dispose()` 方法应如下所示：

```csharp
protected override void Dispose(bool disposing)
{
    if (disposing)
    {
        _repo.Dispose();
    }
    base.Dispose(disposing);
}
```

### 关于控制器的最后总结

这里涵盖了大量信息，并且（就像路由一样）我们只是触及了 MVC 控制器和操作方法所能实现的一切的皮毛。然而，总结起来，控制器只是 C# 类。它们应遵循 `<Name>Controller.cs` 命名约定（名称中的 `Controller` 部分会被框架剥离）。操作是控制器类中返回 `ActionResult` 的方法。操作方法可以用一个属性来修饰，指示它是 `HttpPost` 还是 `HttpGet`（默认），并且所有 `HttpPost` 方法都应验证 `AntiForgery` 令牌。现在，让我们继续讨论视图。