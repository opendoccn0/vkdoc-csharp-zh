# 6. 数据存储与微服务

通常，客户端浏览器应用程序需要存储部分数据。在某些场景下（例如游戏），应用程序可以使用浏览器本地存储，将数据保存在浏览器自身当中。但在大多数情况下，数据存储会在服务器端进行，服务器可以访问 SQL Server 等数据库引擎。本章将学习使用 Entity Framework Core 存储数据的基础知识，以及通过基于 ASP.NET Core 构建的 `REST` 和微服务来公开这些数据。

### 什么是 `REST`？

在 Web 上存储数据无处不在。但应用程序之间如何相互通信？表述性状态转移（`REST`）是一种构建在 `HTTP` 协议之上的协议，用于调用服务器上的功能，例如从数据库检索数据或将数据存储到数据库中。

### 理解 `HTTP`

在讨论 `REST` 之前，你应该先充分理解超文本传输协议，也就是 `HTTP`。`HTTP` 是由蒂姆·伯纳斯-李于 1989 年在欧洲核子研究中心（CERN）创建的。CERN 是一个基础物理研究中心，研究人员完成研究后会做什么？他们会发表包含研究成果的论文。在互联网出现之前，发表论文真的是印在纸上（因此得名），从撰写论文到在研究杂志上发表需要很长时间。相反，蒂姆·伯纳斯-李设计了一种方法，将论文放在服务器上，并允许用户使用一个程序（现在称为浏览器）来阅读这些论文。

此外，科学论文包含大量参考文献，当你想阅读这样一篇论文时，能够访问被引用的论文会很有帮助。互联网通过使用*超文本标记语言*（`HTML`）促进了论文的阅读。超文本是一种电子文档格式，可以包含指向其他文档的链接。你只需点击链接即可阅读另一篇论文，然后只需点击浏览器的后退按钮即可返回到第一篇论文。

## 通用资源标识符与方法

浏览器是懂得如何通过 `HTTP` 进行通信的应用程序，打开浏览器后做的第一件事就是输入一个*通用资源标识符*（`URI`）。`URI` 允许浏览器与服务器对话，但仅此还不够。顾名思义，`URI` 可以通用地标识一个资源，但你还需要使用一个 `HTTP 方法` 来指示服务器对该 `URI` 执行某些操作。最常用的方法是 `GET`。如图 6-1 所示，当你在浏览器中输入一个 `URI` 时，它会向服务器执行一个 `GET` 请求。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig1_HTML.jpg](img/469993_3_En_6_Fig1_HTML.jpg)

*图 6-1：浏览器使用 `GET` 方法检索文档*

每次点击 `HTML` 文档中的超链接，浏览器都会用另一个 `URI` 重复这个过程。

但还有其他方法。如果你想发布一篇新论文，可以使用 `POST` 方法将论文发送到服务器，并提供一个 `URI`。在这种情况下，服务器会将论文存储到所请求的 `URI` 处。如果你想修改自己的论文（例如纠正拼写错误），可以使用 `PUT` 方法。服务器将覆盖该 `URI` 所标识的内容。最后，你可以使用 `DELETE` 方法及其 `URI` 来删除论文。

**注意：** 像这样使用 `GET`、`POST`、`PUT` 和 `DELETE` 方法是一种约定。没有任何规定说你必须这样做，而且确实存在一些使用不同方法和状态码的 `REST` 服务。

### `HTTP` 状态码

当你向服务器请求某个它没有的东西时会发生什么？服务器应该返回什么？服务器不仅返回 `HTML`，还会返回一个关于结果的状态码。当服务器能够成功处理请求时，通常会返回状态码 200（还有其他表示成功的状态码——你可以在 [`https://en.wikipedia.org/wiki/List_of_HTTP_status_codes`](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 找到完整列表）。当服务器找不到资源时，会返回状态码 404。状态码 404 的含义就是“未找到”。客户端收到这个状态码后可以做出适当的反应。当浏览器收到状态码 200（“OK”）时，它会显示 `HTML`；当收到 404 时，它会显示一个未找到的屏幕；以此类推。

### 使用 `REST` 调用服务器功能

想一想我们刚刚讨论的这些方法。使用 `POST`，你可以在服务器上`创建`（CREATE）内容；使用 `GET`，你可以`读取`（READ）内容；使用 `PUT`，你可以`更新`（UPDATE）服务器上的内容；使用 `DELETE`，你可以`删除`（DELETE）服务器上的内容。它们也被称为 `CRUD` 操作（创建-读取-更新-删除）。`REST` 的发明者罗伊·菲尔丁意识到，使用 `HTTP` 协议，你也可以用 `HTTP` 来处理存储在数据库中的数据。例如，如果你使用 `GET` 方法并带上 `URI` `http://someserver/categories`，服务器可以执行一些代码，从分类关系表中检索数据并返回。当然，服务器会使用更适合传输数据的格式，如 `XML` 或 `JSON`。由于数据有多种不同的格式，服务器还需要一种方式来传达它正在发送哪种格式（在 Web 初期，只有 `HTML` 被用作格式）。这是通过 `HTTP` 标头完成的。

### `HTTP` 标头

`HTTP` 标头是在客户端和服务器之间交换的指令。标头是键/值对，客户端和服务器需要就键名达成一致。存在许多标准的 `HTTP` 标头，你可以在 [`https://en.wikipedia.org/wiki/List_of_HTTP_header_fields`](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) 找到它们。例如，服务器可以使用 `Content-Type` 标头告知客户端期望接收特定格式。另一个标头是 `Accept` 标头，由客户端发送给服务器，礼貌地请求服务器以该格式发送内容；这也被称为*内容协商*。目前，最流行的格式是 *JavaScript 对象表示法*（`JSON`）。而这正是你将在 Blazor 中使用的交换格式。

## JavaScript 对象表示法

`JSON` 是一种紧凑的数据传输格式。请看清单 6-1 中的示例。

```
{ "book" : {
"title" : "Microsoft Blazor",
"chapters" : [ "Your first Blazor project", "Data Binding"]
}
}
```

*清单 6-1：`JSON` 示例*

该 JSON 格式描述了一本书，可以轻松转换为内存中的对象。最简单的 JSON 对象是一个字符串，例如 “Hello world!”，但我们也可以创建复杂的对象和 JSON 对象的数组。

对象使用花括号表示，花括号内是以逗号分隔的属性列表。每个属性采用 `键 : 值` 的表示法。代码清单 6-1 包含一个 `book` 对象，其值为另一个嵌套的 JSON 对象。这个嵌套的 JSON 对象包含两个属性：`title` 和 `chapters`。`title` 是一个字符串 `"Microsoft Blazor"`。请注意，属性名也是以字符串形式传递的。最后，`chapters` 属性是一个字符串数组，使用方括号表示数组。

JSON 格式用于两台机器之间的数据传输，但如今也广泛用于工具的配置，例如 ASP.NET Core（只需查看 ASP.NET 服务器项目中的 `appsettings.json`）。如今，JSON 在 Web 上比 XML 流行得多，可能是因为它的简洁性。

## REST 调用的几个示例

你需要从服务器获取一个披萨列表，服务器在 URI `http://someserver/pizza` 上公开披萨数据。要获取披萨列表，可以使用 `GET` 方法，并使用值为 `application/json` 的 `Accept` 标头来请求 JSON 格式。参见图 6-2 中的示例。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig2_HTML.jpg](img/469993_3_En_6_Fig2_HTML.jpg)

图 6-2：使用 REST 检索披萨列表

假设客户端想要显示 `id` 为 5 的披萨详情。此时，可以将该 id 附加到 `URI` 后，并执行 `GET` 请求。如果服务器没有该 id 对应的披萨，则返回状态码 `404`，如图 6-3 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig3_HTML.png](img/469993_3_En_6_Fig3_HTML.png)

图 6-3：使用 REST 通过唯一 ID 检索特定披萨

最后一个示例：将一些数据从客户端发送到服务器。假设客户已填写订单的所有详细信息并点击“下单”按钮。然后，你使用 `POST` 方法（请记住 `POST` 表示插入）将订单作为 JSON 发送到服务器。服务器可以按任意方式处理该订单，例如将其插入数据库并返回 `201`（已创建）状态码，如图 6-4 所示。REST 建议返回状态码 `201`，并将 `Location` 标头设置为新创建资源的 `URI`。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig4_HTML.jpg](img/469993_3_En_6_Fig4_HTML.jpg)

图 6-4：使用 POST 将订单发送到服务器

## 使用 ASP.NET Core 构建简单的微服务

那么，如何构建 REST 服务？你的（托管）Blazor 项目使用 ASP.NET Core 托管 Blazor 客户端，向服务器项目添加 REST 服务很容易。但首先，让我们简单介绍一下微服务。

### 服务与单一职责

服务是某种（此处指软件片段）监听请求的组件；当收到请求时，服务处理请求并返回响应。在第 5 章中，我们构建了一个菜单服务，可以返回披萨列表。在现实生活中，你也会遇到服务，它们非常相似。以银行为例：你走进银行，向柜员提供账号、身份证明并请求提取 100 美元。柜员会检查你的账户；如果余额充足，柜员会扣除相应金额并给你现金。如果余额不足，柜员会拒绝。无论哪种情况，你都会得到回应。

服务还应遵循单一职责原则。它们应该做好一件事，仅此而已。例如，披萨服务允许客户端检索、添加、更新和删除披萨，仅此而已。在这里，单一职责就是“披萨”。你也可以拥有其他服务，每个服务都有自己的职责。只负责一件事的服务称为微服务。

### 披萨服务

打开你之前章节中使用的 `PizzaPlace` 解决方案。在本章中，你将重点关注 `PizzaPlace.Server` 项目。该项目目前唯一的角色是托管 Blazor 客户端应用程序，但现在你将通过添加一些微服务来增强这一角色。

> **注意**
> 在 .NET 6 中，你也可以选择最小 API 方法，它使用简洁的 C# 语法实现相同功能。此时，你需要查看 `Program.cs` 文件而不是 `Startup.cs`。

打开 `Startup.cs`，查看 `Configure` 方法，如代码清单 6-2 所示。

```csharp
public void Configure(IApplicationBuilder app,
IWebHostEnvironment env)
{
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
app.UseWebAssemblyDebugging();
}
else
{
app.UseExceptionHandler("/Error");
// 默认 HSTS 值为 30 天...
app.UseHsts();
}
app.UseHttpsRedirection();
app.UseBlazorFrameworkFiles();
app.UseStaticFiles();
app.UseRouting();
app.UseEndpoints(endpoints =>
{
endpoints.MapRazorPages();
endpoints.MapControllers();
endpoints.MapFallbackToFile("index.html");
});
}
```

代码清单 6-2：`Startup` 类的 `Configure` 方法

最后一行 `endpoints.MapFallbackToFile("index.html")` 方法负责你的 Blazor 客户端项目。但在此之前，你会看到 `endpoints.MapControllers()` 方法，它用于托管你的服务。

`MapControllers` 方法的具体工作原理不是本书的主题，但我将介绍你需要了解的内容。如果你想更深入地学习 ASP.NET Core，有很多优秀的书籍可供参考，例如 Adam Freeman 所著的 *Pro ASP.NET Core MVC*（[`www.apress.com/gp/book/9781430265290`](https://www.apress.com/gp/book/9781430265290)）。简而言之，ASP.NET MVC 会将 HTTP 请求交给一个控制器类（该类应继承 `ControllerBase` 类），然后控制器会执行其某个方法。如何决定执行哪个方法？`MapControllers` 方法会获取请求的 URL（例如 `/pizzas`），并使用 URL 的第一个段来搜索名称匹配的控制器，例如 `PizzasController`。由于我们使用 REST，所选的控制器会根据 HTTP 动词（例如 `GET`）来选择对应的方法。如果你的方法名为 `Get()`，它将被调用，但你也可以在一个方法上使用 `HttpGet` 特性。此时，方法的名称并不重要。通过 `HttpGet` 特性，你可以指定 URL 的格式，从而将 URL 中的参数传递给方法。我们稍后会看一个示例。

接下来是服务器项目中的 `Controllers` 文件夹。最初这个文件夹是空的，你需要将服务类放在这里。在 ASP.NET 中，服务类被称为控制器，文件夹因此得名。

如果你使用的是 Visual Studio，请右键单击此文件夹，选择“添加”➤“控制器”。然后从图 6-5 中选择“API 控制器 - 空”，并单击“添加”。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig5_HTML.jpg](img/469993_3_En_6_Fig5_HTML.jpg)

图 6-5：添加新控制器

键入 `PizzasController`，然后再次单击“添加”。如果你使用的是 Code，只需右键单击 `Controllers` 文件夹并选择“添加文件”，将其命名为 `PizzasController.cs`。然后按清单 6-3 完成类定义。

这将添加一个名为 `PizzasController` 的新类，它继承自 `ControllerBase`，如清单 6-3 所示。该类还带有两个特性。`[ApiController]` 特性告诉 ASP.NET 运行时，这是一个用于 REST 服务的控制器。`[Route]` 特性告诉 ASP.NET 运行时，公开该控制器的 URI 是 `"api/pizzas"`。路由中的 `[controller]` 部分是控制器名称（`Pizzas`）的占位符，但去掉了“Controller”部分。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace PizzaPlace.Server.Controllers
{
[Route("api/[controller]")]
[ApiController]
public class PizzasController : ControllerBase
{
}
}
```

清单 6-3：空的 `PizzasController`

我们来添加一个 GET 方法以获取披萨列表。目前将硬编码该列表，下一节会从数据库中获取。按清单 6-4 修改 `PizzasController`。

```csharp
using Microsoft.AspNetCore.Mvc;
using PizzaPlace.Shared;
using System.Collections.Generic;
using System.Linq;
namespace PizzaPlace.Server.Controllers
{
[Route("api/[controller]")]
[ApiController]
public class PizzasController : ControllerBase
{
private static readonly List pizzas = new List
{
new Pizza(1, "Pepperoni", 8.99M, Spiciness.Spicy ),
new Pizza(2, "Margarita", 7.99M, Spiciness.None ),
new Pizza(3, "Diabolo", 9.99M, Spiciness.Hot )
};
[HttpGet("/pizzas")]
public IQueryable GetPizzas()
=> pizzas.AsQueryable();
}
}
```

清单 6-4：向 `PizzaController` 添加一个获取披萨列表的方法

让我们分析一下这个实现。首先，声明一个硬编码的静态披萨列表。接下来是 `GetPizzas` 方法，它带有 `[HttpGet("/pizzas")]` 特性。该特性表示：当你使用 HTTP `GET` 方法访问服务器上的 `/pizzas` URI 时，服务器应调用 `GetPizzas` 方法。该特性会覆盖类上的 `Route` 特性，因此默认的 `api/pizzas` 不会调用 `GetPizzas` 方法。`GetPizzas` 方法返回 `IQueryable<Pizza>`，ASP.NET Core 会将该结果作为披萨列表发送回客户端。`IQueryable<Pizza>` 接口在 .NET 中用于表示可查询的数据（如数据库数据），并由 LINQ 查询返回。为什么是 `IQueryable<Pizza>`？因为本章后面会从数据库中返回数据，而数据库数据是以此类型公开的。

请注意，`GetPizzas` 方法中没有涉及数据将如何传输到客户端。这一切都由 ASP.NET Core 自动处理！默认情况下，ASP.NET Core 中的实现会使用 JSON，这正是你想要的。ASP.NET Core 允许你选择其他格式，包括自定义格式。客户端可以使用请求中的 `Accept` 头来请求特定格式（如 XML 或 JSON）。这里我们将使用默认的 JSON 格式。

是时候看看它是否可行了。首先，确保 `PizzaPlace.Server` 项目是启动项目（在 Visual Studio 中，右键单击 `PizzaPlace.Server` 项目，从下拉菜单中选择“设为启动项目”。`PizzaPlace.Server` 项目应以粗体显示）。

现在运行你的项目并等待浏览器打开，因为你要执行 GET 操作；可以使用浏览器来执行 GET 方法，但对于其他方法，将使用一个名为 Postman 的好工具。

将浏览器中的 URI 改为 `http://localhost:xxxx/pizzas`，其中 `xxxx` 是你在浏览器中看到的原始端口号（端口号由主机选择，可能与我的不同）。你应该会看到如图 6-6 所示的结果。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig6_HTML.jpg](img/469993_3_En_6_Fig6_HTML.jpg)

图 6-6

从披萨服务获取披萨列表的结果

一个 JSON 编码的披萨列表！成功了！这里我们看到一个对象数组，每个对象都具有我们的 `Pizza` 类的属性（除了属性使用小写，这是 JSON 的惯例）。

现在你已经准备好使用 Entity Framework Core 从真实数据库中检索数据。

## 什么是 Entity Framework Core？

Entity Framework Core 是微软推荐的数据库操作框架。Entity Framework Core（EF）是一个对象关系映射器，它允许你将类编写为普通的 C# 类，然后在不成为 SQL 专家的情况下，从数据库中存储和检索 .NET 对象。它会为你处理数据库中对象的查询、插入、更新和删除。这也被称为持久化无知，即你的代码无需知道数据是如何以及在哪里存储的！Entity Framework Core 支持 SQL Server、SQLite 等。

## 使用代码优先方法

当然，你需要告诉 Entity Framework Core 要存储什么样的数据。Entity Framework Core 使用一种称为“代码优先”的技术，你需要编写代码来描述数据以及数据在数据库中的存储方式。然后，你可以用它来生成数据库、表和约束。如果要对数据库进行更改，可以通过代码优先迁移来更新数据库架构。

如果你已有数据库，也可以从数据库生成代码（即 EF 数据库优先），但这并非本书的目标。

采用代码优先方法时，你需要描述那些将映射到数据库表的类（也称为实体）。你已经有了 `Pizza` 类（位于 `PizzaPlace.Shared` 项目中），它用于描述数据库中的 Pizza 表。不过你还需要做更多工作。

在这一部分，你将使用 SQL Server；如果你没有 SQL Server 环境，也可以使用 SQLite。如果你在 Windows 机器上安装了 Visual Studio，那么 SQL Server 也会一并安装。

你可以按以下方式检查 SQL Server 是否已安装：启动 Visual Studio，从菜单中选择“查看” ➤ “SQL Server 对象资源管理器”。然后点击“添加 SQL Server”。展开本地节点。如果安装了 SQL Server，它应该会列在本地节点下。

如果你机器上没有 SQL Server，可以安装免费版 SQL Server，或者使用云端的 SQL Server 实例，例如 Azure 上的 SQL Server（[`https://azure.microsoft.com/get-started`](https://azure.microsoft.com/get-started)）。

你甚至可以在 Linux 和 OSX 上安装 SQL Server！网上有一些不错的文章（例如 [`https://database.guide/how-to-install-sql-server-on-a-mac/`](https://database.guide/how-to-install-sql-server-on-a-mac/)）介绍了具体方法。如果你不想费心安装 SQL Server，也可以使用 SQLite，它随 .NET Core 直接可用，因此无需为 SQLite 安装任何东西。

我们首先将 Entity Framework Core 添加到 `PizzaPlace.Server` 项目中。如果你使用的是 Visual Studio，请右键单击服务器项目，然后选择“管理 NuGet 包”。Visual Studio 会打开 NuGet 窗口。NuGet 是一种非常实用的方式，用于向项目添加诸如 Entity Framework Core 之类的依赖项。它不仅会安装 `Microsoft.EntityFrameworkCore.SqlServer` 库，还会安装其所有依赖项。

选择“浏览”选项卡，在搜索框中输入 `Microsoft.EntityFrameworkCore.SqlServer`（如果使用 SQLite，则输入 `Microsoft.EntityFrameworkCore.Sqlite`）。你应该会看到这个库位于搜索结果顶部（如果没有，请查看 NuGet 窗口右上角的“包源”，选择 nuget.org 作为源）。选中它，然后从“版本”下拉列表中选择最新的稳定版本，并单击“安装”按钮。

使用代码方式时，打开命令提示符，将当前文件夹设置为 `PizzaPlace.Server` 项目所在的位置，然后输入以下命令：

```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

如果你选择使用 SQLite，则使用以下命令：

```
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

在 `PizzaPlace.Server` 项目中添加一个名为 `PizzaPlaceDbContext` 的新类，如清单 [6-5] 所示。这个类代表数据库，你需要给出一些关于如何将数据存储到 SQL Server（或其他数据库引擎）中的提示（这里使用相同的代码）。

**注意：** 使用 Entity Framework 的核心思想是抽象掉底层数据库。通常，要切换到不同的数据库引擎，只需安装一个不同的 NuGet 包，该包会负责与数据库通信。代码保持不变，EF 非常高效！

```
using Microsoft.EntityFrameworkCore;
using PizzaPlace.Shared;
namespace PizzaPlace.Server
{
public class PizzaPlaceDbContext : DbContext
{
public PizzaPlaceDbContext(DbContextOptions options)
: base(options) { }
public DbSet Pizzas { get; set; } = default!;
protected override void OnModelCreating(
ModelBuilder modelBuilder)
{
base.OnModelCreating(modelBuilder);
var pizzaEntity = modelBuilder.Entity();
pizzaEntity.HasKey(pizza => pizza.Id);
pizzaEntity.Property(pizza => pizza.Name)
.HasMaxLength(80);
pizzaEntity.Property(pizza => pizza.Price)
.HasColumnType("money");
pizzaEntity.Property(pizza => pizza.Spiciness)
.HasConversion();
}
}
}
```

清单 6-5：`PizzaPlaceDbContext` 类

首先，你需要为 `PizzaPlaceDbContext` 类创建一个构造函数，该构造函数接受一个 `DbContextOptions<PizzaPlaceDbContext>` 参数。这用于传递一些选项和数据库服务器的连接信息，你将在本节后面完成这一操作。

接下来，你使用一个 `DbSet<Pizza>` 类型的公共属性向数据库添加一个表示披萨的表。`DbSet<T>` 是 Entity Framework Core 用来表示数据库中表的集合类，但你可以将其视为 `List<T>`（Entity Framework Core 的一个优点是使用集合操作，而不是使用 SQL 与数据库通信）。Entity Framework Core 将使用 `DbSet<T>` 与数据库表进行交互，在这里是 `Pizzas` 表。

最后，你重写 `OnModelCreating` 方法，该方法接受一个 `modelBuilder` 参数。在 `OnModelCreating` 方法中，你描述每个 `DbSet<T>` 应该如何映射到数据库；例如，你可以告诉它使用哪个表、每个列应该叫什么、在数据库中使用什么类型等。在本例中，你告诉 `modelBuilder`：`Pizza` 表应有一个主键，即 `Pizza` 类的 `Id` 属性。你设置 `Name` 属性的最大长度为 80 个字符，并设置 `Price` 属性应映射到的 SQL 类型，这里使用 `MONEY` 类型。

最后，你告诉 EF，`Spiciness` 枚举应使用 `HasConversion<string>()` 方法映射为字符串。这样，我们最终会得到可读性很好的辣度条目，而不是数字。就目前的实现而言，这些已经足够了。你不需要解释每个属性的所有细节，因为有很多默认值可用。例如，.NET 中的 `string` 类型将被映射到数据库中用于字符串的类型。

## 为代码优先迁移准备项目

现在你可以告诉 `PizzaPlace.Server` 项目使用 SQL Server（或 SQLite）作为数据库了。你可以通过依赖注入来实现这一点。在 ASP.NET Core 中，你在 `Startup` 类的 `ConfigureServices` 方法中配置依赖注入。让我们看一下清单 [6-6] 所示的这个方法。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();
    services.AddRazorPages();
}
```

清单 6-6：`Startup.ConfigureServices` 方法

还记得第 5 章中的 `IServiceCollection` 吗？这里添加了 ASP.NET Core 的依赖项，例如服务所需的控制器和 Razor 页面依赖项。

`Startup` 类还有一个构造函数，如清单 [6-7] 所示。

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }
    public IConfiguration Configuration { get; }
}
```

清单 6-7：`Startup` 类的构造函数

你需要这个构造函数来访问项目的配置文件。该配置文件将包含数据库连接字符串。

## 添加 Entity Framework 依赖项

现在我们将 `PizzaPlaceDbContext` 类作为依赖项提供给 `ConfigureServices` 方法。如果你使用的是 SQL Server，请在 `ConfigureServices` 方法的末尾添加清单 6-8 中的以下代码。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();
    services.AddRazorPages();
    services.AddDbContext(options =>
        options.UseSqlServer(
            Configuration.GetConnectionString("PizzaPlaceDb")));
}
```

清单 6-8：添加 Entity Framework 依赖项

这一条语句告诉 ASP.NET Core 你将使用 `PizzaPlaceDbContext`，并将其存储在 SQL Server 中。该代码还会在配置中查找数据库的连接字符串，不过该连接字符串还需要你自行添加。

如果你选择使用 SQLite，则需要添加清单 6-9 中的代码。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();
    services.AddRazorPages();
    services.AddDbContext(options =>
        options.UseSqlite(
            Configuration.GetConnectionString("PizzaPlaceDbLite")));
}
```

清单 6-9：使用 SQLite 作为数据库

ASP.NET Core 允许你将配置设置放在许多不同的地方，例如 JSON 配置文件、环境变量等。我们的服务器项目已经有一个名为 `appsettings.json` 的配置文件，因此请打开它。

你需要添加一个允许访问数据库的连接字符串。数据库连接字符串告诉你的代码在哪里找到数据库服务器、使用哪个数据库以及应使用哪些凭据登录。按照清单 6-10 更新 `appsettings.json` 配置文件。该文件实际上包含两个连接字符串，一个用于 SQL Server，一个用于 SQLite。SQL Server 连接字符串使用 `(localdb)\\MSSQLLocalDB` 服务器，这是随 Visual Studio 安装的服务器。当然，如果你使用的是其他数据库服务器，则还需要更改服务器名称。在 [`www.connectionstrings.com/`](http://www.connectionstrings.com/) 上有许多示例，或者继续阅读以了解如何使用 Visual Studio 获取连接字符串。SQLite 连接字符串要简单得多，它包含我们将使用 SQLite 存储数据的文件名。

```json
{
    "Logging": {
        "LogLevel": {
            "Default": "Information",
            "Microsoft": "Warning",
            "Microsoft.Hosting.Lifetime": "Information"
        }
    },
    "AllowedHosts": "*",
    "ConnectionStrings": {
        "PizzaPlaceDb": "Server=(localdb)\\MSSQLLocalDB;Database=PizzaPlaceDb;Trusted_Connection=True;MultipleActiveResultSets=true",
        "PizzaPlaceDbLite": "Data Source=PizzaPlace.db"
    }
}
```

清单 6-10：`appsettings.json` 配置文件

## 查找数据库服务器的连接字符串

如果不确定使用哪个连接字符串，可以在 Visual Studio 中选择 **视图** ➤ **SQL Server 对象资源管理器** 来找到 SQL Server 的连接字符串。

你可以通过单击带有绿色小加号的服务器图标来连接数据库，如图 6-7 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig7_HTML.jpg](img/469993_3_En_6_Fig7_HTML.jpg)

图 6-7：SQL Server 对象资源管理器

你可以通过展开“本地”、“网络”或“Azure”展开器来查找可用的数据库服务器，如图 6-8 所示。我建议你尝试找到 `MSSQLLocalDB` 数据库服务器。如果你使用其他数据库服务器，则可能需要更改登录数据库的方式。准备就绪后，单击“连接”。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig8_HTML.jpg](img/469993_3_En_6_Fig8_HTML.jpg)

图 6-8：查找数据库的连接字符串

接下来，在图 6-9 中展开 SQL Server 对象资源管理器中的 SQL Server，然后选择你的服务器。右键单击它并选择“属性”。然后从属性窗口中复制连接字符串，将其粘贴到 `appsettings.json` 中，并将数据库名称更改为 `PizzaPlaceDb`。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig9_HTML.jpg](img/469993_3_En_6_Fig9_HTML.jpg)

图 6-9  

获取数据库的属性

## 创建你的第一个代码优先迁移

你已基本准备好从代码生成数据库了。首先，将 `Microsoft.EntityFrameworkCore.Design` NuGet 包添加到 `PizzaPlace.Server` 项目中。你需要此包来执行代码优先迁移。

现在你需要创建一个 *代码优先迁移*。迁移是一个 C# 类，其中包含需要应用到数据库的更改，以便将数据库升级（或降级）到应用程序所需的数据库架构。这是通过一个名为 `dotnet-ef` 的工具完成的。首先，在 Visual Studio 菜单中选择 **视图** ➤ **其他窗口** ➤ **包管理器控制台**。或者，如果你喜欢，也可以使用命令行（`cmd.exe`）。如果你使用的是 Code，请使用集成终端或打开命令提示符。

你必须在 `PizzaPlace.Server` 目录中运行以下命令，因此请确保你位于正确的目录（包含 `PizzaPlace.Server.csproj` 文件的目录）中。

你可能还需要安装全局 `dotnet-ef` 命令行工具。该工具用于从代码生成迁移，并在对生成的迁移满意后更新数据库。运行以下命令安装迁移工具。你只需要安装一次该工具。

`dotnet tool install --global dotnet-ef`

现在执行以下命令来创建迁移：

```
dotnet-ef migrations add CreatingPizzaPlaceDb
```

这里，你使用 `dotnet-ef` 工具添加一个名为 `CreatingPizzaPlaceDb` 的新迁移。你可以为迁移任意选择一个名称；请选择一个有意义的名称。你应该会看到以下输出：

```
Build started...
Build succeeded.
Done. To undo this action, use 'ef migrations remove'
```

如果遇到错误或警告，请检查 `Pizza` 和 `PizzaPlaceDbContext` 类的代码（也可以与本书提供的源代码进行比较），确保所有 Entity Framework 包使用相同的版本，然后重试。

该工具在 `PizzaPlace.Server` 项目中创建了一个新的 `Migrations` 文件夹，其中包含两个文件，类似于图 6-10 但时间戳不同。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig10_HTML.jpg](img/469993_3_En_6_Fig10_HTML.jpg)

图 6-10  

添加第一次迁移的结果

打开清单 6-11 中的 `CreatingPizzaDb.cs` 文件，查看该工具的操作。如果你一直使用 SQLite，请参考清单 6-12。

```
using Microsoft.EntityFrameworkCore.Migrations;
namespace PizzaPlace.Server.Migrations
{
    public partial class CreatingPizzaPlaceDb : Migration
    {
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.CreateTable(
                name: "Pizzas",
                columns: table => new
                {
                    Id = table.Column<int>(type: "int", nullable: false)
                        .Annotation("SqlServer:Identity", "1, 1"),
                    Name = table.Column<string>(type: "nvarchar(80)",
                        maxLength: 80, nullable: false),
                    Price = table.Column<decimal>(type: "money",
                        nullable: false),
                    Spiciness = table.Column<string>(type:
                        "nvarchar(max)", nullable: false)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_Pizzas", x => x.Id);
                });
        }
        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropTable(
                name: "Pizzas");
        }
    }
}
```

清单 6-11  

用于 SQL Server 的 `CreatingPizzaDb.cs` 文件

迁移类有两个方法：`Up` 和 `Down`。`Up` 方法将升级数据库架构。在本例中，它将创建一个名为 `Pizzas` 的新表，包含 `Id`、`Name`、`Price` 和 `Spiciness` 列。

`Down` 方法用于降级数据库架构，在此示例中是通过删除列实现的。在开发过程中，你会对数据库架构进行细微修改；每次修改就构成一次迁移。然后我们就可以利用这些迁移来更新数据库，或者回退到之前的数据库架构。当你想更新生产数据库以使其与开发数据库的架构保持一致时，也可以应用一整套变更。

```
using Microsoft.EntityFrameworkCore.Migrations;

namespace PizzaPlace.Server.Migrations
{
    public partial class Created : Migration
    {
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.CreateTable(
                name: "Pizzas",
                columns: table => new
                {
                    Id = table.Column<int>(type: "INTEGER", nullable: false)
                        .Annotation("Sqlite:Autoincrement", true),
                    Name = table.Column<string>(type: "TEXT", maxLength: 80, nullable: false),
                    Price = table.Column<decimal>(type: "money", nullable: false),
                    Spiciness = table.Column<string>(type: "TEXT", nullable: false)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_Pizzas", x => x.Id);
                });
        }

        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropTable(name: "Pizzas");
        }
    }
}
```

清单 6-12 SQLite 的迁移类

## 生成数据库

现在你已经准备好从迁移生成数据库。使用 Visual Studio 时，请返回命令行或包管理器控制台窗口（视图 ➤ 其他窗口 ➤ 包管理器控制台）；如果使用 Code，请打开集成终端（视图 ➤ 终端）。确保你位于包含`PizzaPlace.Server`项目的文件夹中，然后输入以下命令：

```
dotnet-ef database update
```

这行命令刚刚为你创建了数据库！让我们来看看数据库。首先，看一下 SQL Server。

在 Visual Studio 中，打开“视图 ➤ SQL Server 对象资源管理器”，然后展开`PizzaPlaceDb`数据库的树形结构，如图 6-11 所示（你可能需要刷新数据库：右键单击“数据库”并选择“刷新”）。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig11_HTML.jpg](img/469993_3_En_6_Fig11_HTML.jpg)

图 6-11 显示 PizzaPlaceDb 数据库的 SQL Server 对象资源管理器

如果没有 Visual Studio，可以从[`https://docs.microsoft.com/sql/azure-data-studio/download-azure-data-studio`](https://docs.microsoft.com/sql/azure-data-studio/download-azure-data-studio%253Fview%253Dsql-server-ver15)下载`Azure Data Studio`。安装完成后，启动 Azure Data Studio 并创建一个新连接。输入你的服务器名称，然后从下拉列表中选择`PizzaPlaceDb`，如图 6-12 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig12_HTML.jpg](img/469993_3_En_6_Fig12_HTML.jpg)

图 6-12 使用 SQL Operations Studio 连接

要查看 SQLite 数据库，你需要从[`https://sqlitebrowser.org/`](https://sqlitebrowser.org/)下载并安装 SQLite 数据库浏览器。

现在运行 DB Browser，并打开`PizzaPlace.db`。然后就可以使用该工具浏览数据库，如图 6-13 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig13_HTML.jpg](img/469993_3_En_6_Fig13_HTML.jpg)

图 6-13 使用 SQLite 的 DB Browser

## 增强 Pizza 微服务

让我们为 Pizza 微服务添加一些功能，使其使用数据库而不是硬编码数据，并添加一个在数据库中插入披萨的方法。

打开位于`PizzaPlace.Server`项目的`Controllers`文件夹中的`PizzaController`类。首先添加一个以`PizzaPlaceDbContext`为参数的构造函数，如清单 6-13 所示。

```
using Microsoft.AspNetCore.Mvc;
using PizzaPlace.Shared;
using System.Collections.Generic;
using System.Linq;

namespace PizzaPlace.Server.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class PizzasController : ControllerBase
    {
        private readonly PizzaPlaceDbContext db;

        public PizzasController(PizzaPlaceDbContext db)
        {
            this.db = db;
        }

        ...
    }
}
```

清单 6-13 将`PizzaPlaceDbContext`实例注入控制器

为了与数据库交互，`PizzasController`需要一个`PizzaPlaceDbContext`实例，正如你在第[5]章中所学，可以通过构造函数来实现。目前，构造函数只需将引用保存到本地字段中即可。

你不再需要硬编码的披萨列表，因此请移除静态字段，并更新`GetPizza`方法以使用`PizzaPlaceDbContext`，如清单 6-14 所示。要获取所有披萨，只需使用`PizzaPlaceDbContext`的`Pizzas`属性。Entity Framework 在访问`Pizzas`属性时会访问数据库并返回`Pizza`表中的所有行。同时移除`Route`特性，因为`GetPizzas`方法已指定其 URL。

```
using Microsoft.AspNetCore.Mvc;
using PizzaPlace.Shared;
using System.Collections.Generic;
using System.Linq;

namespace PizzaPlace.Server.Controllers
{
    [ApiController]
    public class PizzasController : ControllerBase
    {
        private readonly PizzaPlaceDbContext db;

        public PizzasController(PizzaPlaceDbContext db)
        {
            this.db = db;
        }

        [HttpGet("/pizzas")]
        public IQueryable<Pizza> GetPizzas() => db.Pizzas;
    }
}
```

清单 6-14 从数据库检索披萨

现在让我们添加一个在数据库中插入新披萨的方法。将清单 6-15 中的`InsertPizza`方法添加到`PizzasController`类中。该方法会从客户端接收一个披萨实例作为 POST 请求体的一部分，因此你需要添加`HttpPost`特性并指定 POST 的目标 URI。披萨对象将通过请求体发送，这就是为什么`InsertPizza`方法的`pizza`参数带有`FromBody`特性，以告知 ASP.NET MVC Core 将请求体转换为披萨实例。该方法将披萨添加到`PizzaPlaceDbContext`的`Pizzas`表中，然后使用`SaveChanges`方法将其保存到数据库。按照 REST 的惯例，`InsertPizza`方法随后返回 201 Created 状态码，并以披萨的 URI 作为响应。控制器方法可以返回多种 HTTP 状态码。但最常见的状态码有专门的辅助方法，可以轻松返回特定状态码，例如`Ok()`、`NotFound()`。这里返回的是 201 Created 状态码。你将在本章后续部分使用 Postman 检查此响应。

```
using Microsoft.AspNetCore.Mvc;
using PizzaPlace.Shared;
using System.Collections.Generic;
using System.Linq;

namespace PizzaPlace.Server.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class PizzasController : ControllerBase
    {
        private readonly PizzaPlaceDbContext db;

        public PizzasController(PizzaPlaceDbContext db)
        {
            this.db = db;
        }

        [HttpGet("/pizzas")]
        public IQueryable<Pizza> GetPizzas() => db.Pizzas;

        [HttpPost("/pizzas")]
        public IActionResult InsertPizza([FromBody] Pizza pizza)
        {
            db.Pizzas.Add(pizza);
            db.SaveChanges();
            return Created($"pizzas/{pizza.Id}", pizza);
        }
    }
}
```

清单 6-15 `InsertPizza`方法

这只是对 REST 服务的入门介绍。要构建包含各种不同方法和最佳实践的实际服务，可能需要一整本书的篇幅。本章的目的是让你能够快速上手运行。

## 使用 Postman 测试微服务

现在你已经有了第一个微服务。但如何测试它呢？此前，你使用浏览器测试了 `GetPizzas` 方法（该方法使用 `GET` 方法）。对于 `POST`、`PUT` 和 `DELETE` 等其他方法，你需要一个更好的工具。这里，我们将使用 Postman，这是一款专门用于测试 REST 服务的工具。

打开你喜欢的浏览器，访问 [`www.getpostman.com`](http://www.getpostman.com)。下载应用程序并安装。在阅读本书时，安装步骤可能稍有变化，请按照安装程序的提示操作。安装完成后，运行 Postman。

Postman 会打开，并询问你想做什么。选择 `Create New`，如图 [6-14] 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig14_HTML.jpg](img/469993_3_En_6_Fig14_HTML.jpg)

**图 6-14** 选择 `Create New` 开始使用 Postman

现在选择 `Create a request`，如图 [6-15] 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig15_HTML.jpg](img/469993_3_En_6_Fig15_HTML.jpg)

**图 6-15** 使用 Postman 创建请求

现在运行 PizzaPlace 解决方案，并从浏览器中复制 URI。将其粘贴到 Postman 的 URL 字段中，并在末尾加上 `/pizzas`，如图 [6-16] 所示。不要忘记，你很可能使用不同的端口号！

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig16_HTML.jpg](img/469993_3_En_6_Fig16_HTML.jpg)

**图 6-16** 使用 Postman 发起 `GET` 请求

在点击 `Send` 之前，我们先添加 `Accept` 标头。点击 `Headers` 选项卡，输入 `Accept` 作为键，`application/json` 作为值。请参考图 [6-17]。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig17_HTML.jpg](img/469993_3_En_6_Fig17_HTML.jpg)

**图 6-17** 在 Postman 中为请求添加标头

现在你可以点击 `Send`。你应该会收到一个空列表，如图 [6-18] 所示。同时注意到 `200 OK` 状态码，表示该方法已成功执行！只是我们数据库中还没有任何披萨。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig18_HTML.jpg](img/469993_3_En_6_Fig18_HTML.jpg)

**图 6-18** 从服务器收到空的披萨列表

让我们向数据库中添加几个披萨。在 Postman 顶部，你会找到一个带加号的选项卡。点击它以添加另一个选项卡。选择 `POST` 作为方法，并复制上一个选项卡中的 URI，如图 [6-19] 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig19_HTML.jpg](img/469993_3_En_6_Fig19_HTML.jpg)

**图 6-19** 开始使用 `POST` 请求

现在选择 `Headers` 部分，添加一个新标头，键为 `Content-Type`，值为 `application/json`，如图 [6-20] 所示。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig20_HTML.jpg](img/469993_3_En_6_Fig20_HTML.jpg)

**图 6-20** 为 `POST` 请求添加 `Content-Type` 标头

现在选择 `Body` 部分，使用下拉菜单选择 `raw` 格式，并使用 JSON 输入一个披萨对象。请参考图 [6-21]。注意，这个原始字符串包含序列化为 JSON 的披萨属性，并且你不需要发送 `Id` 属性，因为服务器会在将数据插入数据库时生成该 id。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig21_HTML.jpg](img/469993_3_En_6_Fig21_HTML.jpg)

**图 6-21** 使用 JSON 输入一个披萨

确保你的 PizzaPlace 应用程序仍在运行，然后点击 `Send` 按钮。如果一切顺利，你应该会收到一个成功的 `201 Created` 响应，如图 [6-22] 所示。在 Postman 的响应区域中，选择 `Headers` 选项卡。查找 `Location` 标头。它会显示分配给这个披萨的新 URI。这个 `Location` 标头由你在清单 6-15 最后一行调用的 `Created` 方法返回。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig22_HTML.jpg](img/469993_3_En_6_Fig22_HTML.jpg)

**图 6-22** Postman 中的 `POST` 响应

点击你之前创建 `GET` 请求的第一个选项卡，再次点击 `Send`。现在你应该会看到一个披萨列表（包含一个披萨）。尝试再创建几个其他披萨。图 [6-23] 是我添加了三个披萨后的结果。

![../images/469993_3_En_6_Chapter/469993_3_En_6_Fig23_HTML.png](img/469993_3_En_6_Fig23_HTML.png)

**图 6-23** 存储在数据库中的披萨列表

### 小结

在本章中，你学习了如何使用 Entity Framework Core 在服务器上存储数据，以及如何使用 Web API、REST 和微服务暴露这些数据。你向 PizzaPlace 应用程序添加了披萨服务，然后使用 Postman 对其进行了测试。在下一章中，你将学习如何从 Blazor 与你的服务进行通信。