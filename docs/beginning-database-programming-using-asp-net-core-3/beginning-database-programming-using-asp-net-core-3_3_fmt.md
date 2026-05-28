# 3. ASP.NET Core MVC

在本章中，你将使用 ASP.NET Core MVC 开发员工管理器。应用程序的用户界面使用标记帮助程序构建。数据库的 CRUD 操作使用 Entity Framework Core 执行。EF Core 模型通过手动创建 POCO 并将其映射到表架构来构建。为了执行映射和模型验证，使用了数据注解属性。用户身份验证和授权通过 ASP.NET Core Identity 提供。具体来说，本章将教你：

* 使用模型-视图-控制器模式构建 ASP.NET Core Web 应用程序
* 利用标记帮助程序渲染 HTML 表单和表单字段
* 使用 Entity Framework Core 执行 CRUD 操作
* 使用数据注解属性执行数据验证
* 使用 ASP.NET Core Identity 实现用户注册和登录

让我们开始吧。

## 创建 ASP.NET Core Web 应用程序

首先，基于空项目模板创建一个新的 ASP.NET Core Web 应用程序。将应用程序命名为 `EmployeeManager.Mvc`，以表明它是该应用程序的 MVC 版本。这也会为你添加到项目中的类设置默认命名空间。

### 注意

你在第 1 章中学习了如何创建新的 ASP.NET Core 项目。为避免重复，此处不再解释这些步骤。如果你在基于空项目模板创建新的 ASP.NET Core Web 应用程序时需要任何帮助，请阅读第 1 章。

图 3-1 显示了完成后的 `EmployeeManager.Mvc` 项目在解决方案资源管理器中的加载情况。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig1_HTML.jpg](img/481875_1_En_3_Fig1_HTML.jpg)

图 3-1 解决方案资源管理器中加载的 EmployeeManager.Mvc

此时，你可能还不理解解决方案资源管理器中显示的所有内容，这没关系。只需大致了解项目的整体结构和组织。在接下来的章节中，你将逐步构建此应用程序。

## 创建 Entity Framework Core 模型

员工管理器使用 Entity Framework Core 执行数据库 CRUD 操作。要使用 EF Core，你需要构建一个 EF Core 模型。在本节中，你将执行此操作。

EF Core 模型是一组实体类和一个自定义的 `DbContext` 类。实体类代表应用程序的业务对象。例如，订单处理系统可能有一个 `Order` 实体，它代表适用于应用程序域的订单。同样，联系人管理软件可能有一个 `Contact` 实体，代表该应用程序的联系人。

`DbContext` 类代表与底层数据库的会话。它提供了各种功能，例如连接管理、更改跟踪、映射、对数据库操作的支持等。`DbContext` 包含一个或多个 `DbSet` 对象。`DbSet` 是实体的集合。例如，`NorthwindDbContext` 可能包含一个用于公开 `Employee` 实体的 `DbSet`。图 3-2 显示了一个示例 EF Core 模型。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig2_HTML.jpg](img/481875_1_En_3_Fig2_HTML.jpg)

图 3-2 实体类、`DbSet` 和 `DbContext`

该图显示了一个 EF Core 模型，该模型由两个实体类（`Employee` 和 `Customer`）、两个 `DbSet` 对象（`Employees` 和 `Customers`）以及一个包含它们的 `DbContext` 类组成。

现在你已经对 EF Core 模型有了一些了解，让我们为员工管理器应用程序创建所需的模型。从依赖项文件夹的快捷菜单中打开管理 NuGet 包页面，并将这些包添加到你的项目中：

* `Microsoft.EntityFrameworkCore.SqlServer`
* `Microsoft.EntityFrameworkCore`
* `Microsoft.EntityFrameworkCore.Relational`

`Microsoft.EntityFrameworkCore.SqlServer` NuGet 包是 Entity Framework Core 的 SQL Server 数据库提供程序。实际上，当你安装 `Microsoft.EntityFrameworkCore.SqlServer` NuGet 包时，其他两个依赖包会自动为你安装。这些 NuGet 包包含执行数据库操作所需的类。

现在在项目中添加一个名为 Models 的文件夹。然后，使用“添加新项”对话框，向 Models 文件夹添加三个类，即 `Employee`、`Country` 和 `AppDbContext`。

然后打开 `Employee` 实体类，并在顶部使用以下命名空间：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

`System.ComponentModel.DataAnnotations` 命名空间包含一组允许你验证数据的属性。`System.ComponentModel.DataAnnotations.Schema` 包含某些允许你将实体类映射到数据库表的属性。

现在将清单 3-1 中所示的代码添加到 `Employee` 类中。

```
[Table("Employees")]
public class Employee
{
    [Column("EmployeeID")]
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    [Required(ErrorMessage = "员工 ID 是必填项")]
    [Display(Name = "员工 ID")]
    public int EmployeeID { get; set; }
    [Column("FirstName")]
    [Display(Name = "名字")]
    [Required(ErrorMessage = "名字是必填项")]
    [StringLength(10,ErrorMessage ="名字长度不能超过 10 个字符")]
    public string FirstName { get; set; }
    [Column("LastName")]
    [Display(Name = "姓氏")]
    [Required(ErrorMessage ="姓氏是必填项")]
    [StringLength(20,ErrorMessage ="姓氏长度不能超过 20 个字符")]
    public string LastName { get; set; }
    [Column("Title")]
    [Display(Name = "职位")]
    [Required(ErrorMessage ="职位是必填项")]
    [StringLength(30,ErrorMessage ="职位长度不能超过 30 个字符")]
    public string Title { get; set; }
    [Column("BirthDate")]
    [Display(Name = "出生日期")]
    [Required(ErrorMessage ="出生日期是必填项")]
    public DateTime BirthDate { get; set; }
    [Column("HireDate")]
    [Display(Name = "雇佣日期")]
    [Required(ErrorMessage ="雇佣日期是必填项")]
    public DateTime HireDate { get; set; }
    [Column("Country")]
    [Display(Name = "国家")]
    [Required(ErrorMessage ="国家是必填项")]
    [StringLength(15,ErrorMessage ="国家长度不能超过 15 个字符")]
    public string Country { get; set; }
    [Column("Notes")]
    [Display(Name = "备注")]
    [StringLength(500,ErrorMessage ="备注长度不能超过 500 个字符")]
    public string Notes { get; set; }
}
```
清单 3-1 `Employee` 实体类

在继续之前，我们先分析一下这段代码。`Employee` 类包含八个公共属性，分别是：`EmployeeID`、`FirstName`、`LastName`、`Title`、`BirthDate`、`HireDate`、`Country` 和 `Notes`。你需要将 `Employee` 实体类映射到底层的 Northwind 数据库的 Employees 表。有三种方法可以执行此映射：

* 你可以遵循某些约定，框架会自动为你完成映射。
* 你可以使用某些数据注解来显式指定映射。
* 你可以使用 Fluent API 来显式指定映射。

如果你观察 `Employee` 类，你会发现它的名称与表名（Employees）匹配，并且其属性名称映射到 `Employees` 表的列名。如果你遵循这些约定，框架会自动为你完成映射。因此，严格来说，`Employee` 类不需要显式映射。然而，为了学习数据注解，`Employee` 使用了第二种方法——使用数据注解显式指定映射。你将在后续章节中初步了解 Fluent API。在本例中，你使用数据注解进行映射和数据验证。

### 注意

`Employee Manager` 应用程序使用现有的数据库和表来运行。如果你愿意，`EF Core` 也可以根据你创建的实体类为你创建数据库和表。在这种情况下，数据注解指定的元数据也用于创建表。在本书中，我们不需要这种方法，因为我们已经安装了 `Northwind` 数据库。

`Employee` 类使用了 `[Table]` 特性进行修饰。`[Table]` 特性用于将类映射到表。在本例中，`Employee` 类被映射到 `Employees` 表。

`EmployeeID` 属性表示员工的数字 ID。它使用了 `[Column]`、`[Key]`、`[DatabaseGenerated]`、`[Required]` 和 `[Display]` 特性进行修饰。`[Column]` 特性用于将底层属性映射到表的列。在本例中，`EmployeeID` 属性被映射到 `Employees` 表的 `EmployeeID` 列。如果你观察 `Employees` 表的架构，你会发现 `EmployeeID` 是一个标识列，并且是该表的主键。`[DatabaseGenerated]` 特性指示该属性值由数据库引擎生成。`DatabaseGeneratedOption.Identity` 的枚举值表示当实体添加到数据库时，该值将由数据库生成。`[Key]` 特性用于标记主键。`[Required]` 特性指示 `EmployeeID` 属性必须被赋予某个值。`[Required]` 特性的 `ErrorMessage` 属性指定了当 `EmployeeID` 未被赋予任何值时，在用户界面上显示的错误消息。`[Display]` 特性指定了用户界面使用的底层属性的名称。显示一个友好的名称而不是实际的属性名称是很有用的。例如，你可能有一个名为 `CustomerID` 的属性，但希望在网页上将其显示为客户代码。

`FirstName` 属性使用了 `[Column]`、`[Required]`、`[StringLength]` 和 `[Display]` 特性进行修饰。`[StringLength]` 特性验证底层属性的特定字符串长度。在本例中，你将 `[StringLength]` 的最大长度参数设置为 10，表示 `FirstName` 可以是最大长度为 10 个字符的字符串。

`LastName` 属性使用了 `[Column]`、`[Required]`、`[StringLength]` 和 `[Display]` 特性进行修饰。这次，`[StringLength]` 将最大长度设置为 20。

`Title` 属性使用了 `[Column]`、`[Required]`、`[StringLength]` 和 `[Display]` 特性进行修饰。这次，`[StringLength]` 将最大长度设置为 30。

`BirthDate` 和 `HireDate` 属性保存 `DateTime` 值，并使用 `[Column]`、`[Required]` 和 `[Display]` 特性进行修饰。

`Country` 属性使用了 `[Column]`、`[Required]`、`[StringLength]` 和 `[Display]` 特性进行修饰。这次，`[StringLength]` 将最大长度设置为 15。

`Notes` 属性使用了 `[Column]`、`[StringLength]` 和 `[Display]` 特性进行修饰。这次，`[StringLength]` 将最大长度设置为 500。`Employees` 表中的 `Notes` 列允许 NULL 值，因此没有提及 `[Required]` 特性。尽管 `Notes` 的类型是 `ntext`，但 `[StringLength]` 将最大长度设置为 500，以禁止用户输入大量的文本数据。

至此，`Employee` 实体类就完成了。现在，打开 `Country` 类，并在其中编写清单 3-2 所示的代码。

```csharp
public class Country
{
    public int CountryID { get; set; }
    public string Name { get; set; }
}
```

清单 3-2 Country 实体类

在创建 `Country` 实体类时，代码依赖内置约定而非数据注解进行映射。这样，`Country` 类会自动映射到数据库中的 `Countries` 表。此外，`CountryID` 和 `Name` 属性将映射到 `Countries` 表的相应列。

`Country` 类主要用于让用户在员工数据录入页面上选择国家。应用程序不允许用户添加或编辑国家。因此，代码未使用 `[Required]` 和 `[StringLength]` 等验证属性。

现在你已经完成了 `Employee` 和 `Country` 实体类，让我们来完成 `AppDbContext` 类。清单 3-3 展示了 `AppDbContext` 的代码。

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions options) : base(options)
    {
    }
    public DbSet<Employee> Employees { get; set; }
    public DbSet<Country> Countries { get; set; }
}
```

清单 3-3 `AppDbContext` 包含 `DbSet` 对象

`AppDbContext` 类继承自位于 `Microsoft.EntityFrameworkCore` 命名空间中的 `DbContext` 类。因此，请在类文件顶部使用该命名空间：

```csharp
using Microsoft.EntityFrameworkCore;
```

然后添加两个类型为 `DbSet<TEntity>` 的公共属性——`Employees` 和 `Countries`。这些属性分别持有 `Employee` 和 `Country` 类型的实体。

`AppDbContext` 类还有一个具有指定签名的公共构造函数。虽然我们尚未在其中添加任何代码，但此构造函数是必需的，以便依赖注入（DI）框架在需要时能够注入 `AppDbContext` 实例（更多内容将在后续章节中介绍）。

至此，本示例所需的 `EF Core` 模型已完成。

## 创建 EmployeeManager 控制器

`Employee Manager` 应用程序的 CRUD 功能在控制器类 `EmployeeManagerController` 中实现。要添加此类，请在项目根目录下创建 `Controllers` 文件夹，并使用“添加新项”对话框（图 3-3）添加一个名为 `EmployeeManagerController` 的控制器类。

![图 3-3 将 EmployeeManagerController 类添加到 Controllers 文件夹](img/481875_1_En_3_Fig3_HTML.jpg)

`EmployeeManagerController` 类继承自 `Controller` 类。`Controller` 基类位于 `Microsoft.AspNetCore.Mvc` 命名空间中。

由于 `EmployeeManagerController` 需要对 `Employees` 表执行 CRUD 操作，因此它需要之前创建的 `AppDbContext` 实例。虽然你可以像实例化任何其他 C# 对象一样实例化 `AppDbContext`，但有更好的方法来完成此任务。你可以借助 ASP.NET Core 的依赖注入（DI）功能，将 `AppDbContext` 对象注入到 `EmployeeManagerController` 的构造函数中。要注入此类实例，你需要编写一个公共构造函数，如清单 3-4 所示。

```csharp
public class EmployeeManagerController : Controller
{
    private AppDbContext db = null;
    public EmployeeManagerController(AppDbContext db)
    {
        this.db = db;
    }
}
```

清单 3-4 将 `AppDbContext` 注入 `EmployeeManagerController`

代码声明了一个类型为 `AppDbContext` 的成员变量 `db`。此变量用于存储注入的 `AppDbContext` 对象，以便在控制器类中使用。公共构造函数通过 `db` 参数接收注入的 `AppDbContext`。在构造函数内部，注入的实例被存储在本地引用中。

### 注意

你需要使用 `EmployeeManager.Mvc.Models` 命名空间才能访问 `AppDbContext`。在所有使用当前命名空间范围之外的类型的地方，都需要执行相同的命名空间引用步骤。为避免重复相同的说明并保持简洁，后续章节不会明确要求你引用命名空间。

接下来，你需要一个私有辅助方法，为插入和更新页面的国家下拉列表提供国家列表。此方法——`FillCountries()`——如清单 3-5 所示。

```csharp
private void FillCountries()
{
List countries =
(from c in db.Countries
orderby c.Name ascending
select new SelectListItem()
{ Text = c.Name,
Value = c.Name }).ToList();
ViewBag.Countries = countries;
}
清单 3-5
FillCountries() 辅助方法
```

`FillCountries()` 辅助方法声明了一个 `SelectListItem` 对象的 `List`。来自 `Microsoft.AspNetCore.Mvc.Rendering` 命名空间的 `SelectListItem` 表示下拉列表项（HTML 的 `<select>` 元素）。由于你想要显示一个可供选择的国家列表，因此创建了一个 `List`。

一个 LINQ to Entities 查询从 `Countries` `DbSet` 中选择所有实体，并将它们投影到新的 `SelectListItem` 对象中。注意 `SelectListItem` 的 `Text` 和 `Value` 属性是如何被赋值为 `Country` 实体的 `Name` 属性的。LINQ to Entities 查询返回 `IQueryable<T>`。`ToList()` 方法将此 `IQueryable` 转换为 `SelectListItem` 对象的 `List`。

国家列表需要传递给视图，以便填充到 `<select>` 元素中。为了促进此数据传输，代码使用了 `ViewBag` 对象。`ViewBag` 是一种动态类型，允许你使用 `object.property` 语法动态设置或获取值。此处，代码将国家列表存储在 `ViewBag` 的 `Countries` 属性中。

## 添加 _ViewImports 文件

在接下来的章节中，你将使用 ASP.NET Core 标记助手来渲染用户界面元素，例如表单、表单字段和超链接。为了使用标记助手，你需要在项目中启用它们。

在项目根文件夹下添加 `Views` 文件夹。然后向 `Views` 文件夹添加一个 `_ViewImports.cshtml` 文件。你可以通过打开“添加新项”对话框并从列表中选择“Razor 视图导入”来完成此操作（图 3-4）。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig4_HTML.jpg](img/481875_1_En_3_Fig4_HTML.jpg)

图 3-4

添加 `_ViewImports.cshtml` 文件

`_ViewImports` 文件是一个特殊文件，它包含命名空间导入和启用标记助手的指令。这些设置随后会应用于所有视图文件。然后在 `_ViewImports.cshtml` 文件中写入以下内容：

```cshtml
@using EmployeeManager.Mvc
@using EmployeeManager.Mvc.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

代码使用 `@using` 指令来引用一些命名空间，例如 `EmployeeManager.Mvc` 和 `EmployeeManager.Mvc.Models`。此处，`@using` 指令的作用与 C# 中的 `using` 指令相同。一旦在此处导入了命名空间，你就可以在任何视图文件中使用这些命名空间中的类。

注意 `@addTagHelper` 指令，它为视图启用了标记助手。`@addTagHelper` 的第一个参数是 `*`，表示将添加后续程序集中所有可用的标记助手到项目中。第二个参数是包含标记助手的程序集名称：此处为 `Microsoft.AspNetCore.Mvc.TagHelpers`。

### 注意

你也可以将 `@using` 和 `@addTagHelper` 指令放在单个视图文件中。但在那种情况下，它们仅应用于所考虑的视图。如果你想在多个视图中使用命名空间和标记助手，`_ViewImports.cshtml` 是更好的位置。

## 显示员工列表

用户成功登录后，你需要显示一个员工列表。用户可以修改现有员工、添加新员工或删除现有员工。虽然你在第 2 章已经了解了员工列表页面，但为了清晰起见，图 3-5 在此再次展示。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig5_HTML.jpg](img/481875_1_En_3_Fig5_HTML.jpg)

图 3-5

显示员工列表

为了显示员工列表，你需要一个名为 `List()` 的操作和一个名为 `List.cshtml` 的视图。要添加 `List()` 操作，请打开 `EmployeeManagerController` 类并编写如代码清单 3-6 所示的代码。

```csharp
public IActionResult List()
{
List<Employee> model = (from e in db.Employees
orderby e.EmployeeID
select e).ToList();
return View(model);
}
代码清单 3-6
List() 操作
```

`List()` 操作返回 `IActionResult`。该代码使用 LINQ to Entities 查询检索一个 `Employee` 对象列表。然后，通过 `View()` 方法将该列表传递给 List 视图。`View()` 方法由 `Controller` 基类提供，并接受一个要发送给视图的模型对象。如果未指定视图名称，则默认使用与操作同名的视图。`View()` 方法返回一个 `ViewResult` 对象（`ViewResult` 实现了 `IActionResult`），该对象表示要在浏览器中呈现的视图。

现在，让我们添加使用这些员工数据并将其呈现在表格中的 List 视图。在项目根目录下添加 `Views` 文件夹，并在 `Views` 文件夹下添加 `EmployeeManager` 文件夹。`Views` 文件夹用于存储 MVC 视图文件。与特定控制器相关的所有视图都分组在一个文件夹中，该文件夹的名称与控制器名称相同，但去掉 `Controller` 后缀。例如，为了存储 `EmployeeManagerController` 的视图，你在 `Views` 文件夹下创建一个 `EmployeeManager` 子文件夹。

然后右键单击 `EmployeeManager` 文件夹，打开“添加新项”对话框。添加一个名为 `List.cshtml` 的 Razor 视图文件（图 3-6）。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig6_HTML.jpg](img/481875_1_En_3_Fig6_HTML.jpg)

图 3-6

添加 List 视图

添加 List 视图后，将代码清单 3-7 所示的代码和标记写入其中。

# List 视图分析

让我们更详细地分析 List 视图。`List.cshtml` 以 `@model` 指令开头。`@model` 指令指定视图使用的模型类型。List 视图需要一个 `Employee` 对象列表来呈现员工表格。因此，`@model` 指令将 `List<Employee>` 指定为模型类型。同时回想一下，`List()` 操作将一个 `Employee` 对象列表传递给 `View()` 方法。使用 `@model` 指令指定模型类型的视图称为强类型视图。

```razor
@model List<Employee>
<h2>员工列表</h2>
<span class="message">@TempData["Message"]</span>
<br /><br />
<a asp-controller="EmployeeManager" asp-action="Insert">插入</a>
<br /><br />
<table border="1">
<thead>
<tr>
<th>员工 ID</th>
<th>名字</th>
<th>姓氏</th>
<th>职位</th>
<th>操作</th>
</tr>
</thead>
<tbody>
@foreach(var item in Model)
{
<tr>
<td>@item.EmployeeID</td>
<td>@item.FirstName</td>
<td>@item.LastName</td>
<td>@item.Title</td>
<td>
<a asp-controller="EmployeeManager" asp-action="Update" asp-route-id="@item.EmployeeID">更新</a>
<a asp-controller="EmployeeManager" asp-action="Delete" asp-route-id="@item.EmployeeID">删除</a>
</td>
</tr>
}
</tbody>
</table>
代码清单 3-7
List 视图呈现员工列表
```

在视图标题下方，代码将 `TempData["Message"]` 输出到响应流。这是使用 Razor 的 `@` 语法完成的。`TempData` 是一个字典对象，用于存储数据直到被读取。你需要在此处使用 `TempData` 来显示员工删除消息。删除员工页面将 `TempData` 的 `Message` 键设置为成功消息，并将用户重定向到列表页面。然后 List 视图向用户显示该消息。当我们稍后讨论删除员工页面时，`TempData` 的用法会变得清晰。

然后标记显示“插入”链接。这是使用锚点标记帮助程序完成的。标记帮助程序允许服务器端代码在 Razor 文件中呈现 HTML 元素。有许多内置的标记帮助程序，例如 Form、Select 和 Input 标记帮助程序。在开发此应用程序的过程中，你将接触到更多标记帮助程序。现在，你使用锚点标记帮助程序显示一个指向“插入新员工”页面的超链接。请注意，锚点标记帮助程序的 `asp-controller` 属性设置为 `EmployeeManager` 控制器，`asp-action` 属性设置为 `Insert` 操作。你将在后续章节中创建 `Insert` 操作。

然后，一个 `<table>` 在页面上显示所有员工的列表。尽管 `Employee` 对象有许多属性，但表格只显示其中四个——`EmployeeID`、`FirstName`、`LastName` 和 `Title`。为了呈现员工列表，使用了 `foreach` 循环。请注意视图的 `Model` 属性的使用，它表示传递给视图的模型对象（在本例中为 `List<Employee>`）。每次迭代都会添加一个表格行，该行包含前面提到的四个属性值。

请注意，每一行还包含“更新”和“删除”链接。它们将用户带到相应的页面。这些链接是使用锚点标记帮助程序呈现的。“更新”链接上的 `asp-controller`、`asp-action` 和 `asp-route-id` 属性分别设置为 `EmployeeManager`、`Update` 和 `EmployeeID`。对于 `EmployeeID` 为 1 的情况，生成的链接将指向 `/EmployeeManager/Update/1`。这意味着单击此链接会将用户带到 `EmployeeManager` 控制器的 `Update()` 操作，并且 `EmployeeID` 也会传递给 `Update()` 操作。需要 `id` 路由参数，以便 `Update()` 操作知道要编辑哪个员工。

#### 注意

“更新”和“删除”链接中使用的 `id` 参数是 ASP.NET Core MVC 路由配置的一部分。你将在本章后面配置应用程序启动时了解路由配置。

同样，“删除”链接指向 `EmployeeManager` 的 `Delete()` 操作，并将 `EmployeeID` 作为路由参数传递。

List 视图使用了某些 CSS 类，例如 `linkbutton` 和 `message`。这些 CSS 类来自应用程序的样式表——`site.css`。此处不讨论 `site.css` 的内容。你可以从本书的源代码中获取该样式表。

## 插入新员工

在员工列表页面点击“插入”链接，会跳转到另一个页面，您可以在该页面插入新员工。此页面如图 3-7 所示。

![`../images/481875_1_En_3_Chapter/481875_1_En_3_Fig7_HTML.jpg`](img/481875_1_En_3_Fig7_HTML.jpg)

图 3-7

插入新员工

该页面包含表单字段，用于接收 `FirstName`、`LastName`、`Title`、`BirthDate`、`HireDate`、`Country` 和 `Notes`。`EmployeeID` 是标识值，不接受最终用户输入。点击“保存”按钮会将员工详细信息插入数据库。“返回员工列表”链接可带您回到员工列表页面。

要构建插入页面，您需要两个操作和一个视图。因此，打开 `EmployeeManagerController` 类并添加两个操作，如代码清单 3-8 所示。

```csharp
public IActionResult Insert()
{
FillCountries();
return View();
}
[HttpPost]
public IActionResult Insert(Employee model)
{
FillCountries();
if (ModelState.IsValid)
{
db.Employees.Add(model);
db.SaveChanges();
ViewBag.Message = "员工插入成功";
}
return View(model);
}
代码清单 3-8
Insert() 操作插入新员工
```

当您在员工列表页面点击“插入”链接时，会调用第一个 `Insert()` 操作。在内部，代码调用 `FillCountries()` 辅助方法将国家列表存储到 `ViewBag` 中。然后，它在浏览器中显示插入视图。插入视图稍后将进行讨论。

当您点击“保存”按钮提交表单时，会调用第二个 `Insert()` 操作。表单使用 POST 方法提交，因此 `Insert()` 使用了 `[HttpPost]` 特性进行修饰。添加 `[HttpPost]` 可确保底层操作仅针对 POST 请求被调用。请注意，此版本的 `Insert()` 接受一个 `Employee` 类型的参数。提交表单后，ASP.NET Core 会自动将表单字段值填充到 `Employee` 对象中。这称为模型绑定。在填充值时，ASP.NET Core 会将表单字段名称与属性名称进行匹配。例如，`Employee` 对象的 `FirstName` 属性将被分配在名为 `FirstName` 的文本框中输入的值。

在内部，`Insert()` 操作调用 `FillCountries()` 辅助方法。在将新员工插入数据库之前，代码会检查 `Employee` 对象是否包含有效值。回想一下，在创建 `Employee` 实体类时，您使用了诸如 `[Required]` 和 `[StringLength]` 之类的数据注解来指定验证条件。为了检查 `Employee` 是否包含有效值，代码使用了 `ModelState` 的 `IsValid` 属性。如果所有验证都成功，`IsValid` 属性返回 `true`；否则返回 `false`。

在前一种情况下，代码将 `Employee` 对象添加到 `Employees` `DbSet` 中。这是通过 `Employees` `DbSet` 的 `Add()` 方法完成的。`Add()` 方法将新员工添加到 `DbSet` 中，并将其标记为新添加的实体。为了将值持久化到数据库中，会调用 `AppDbContext` 的 `SaveChanges()` 方法。一条成功消息被存储到 `ViewBag` 中，以便向用户显示。插入视图会再次在浏览器中渲染，以便您可以根据需要插入另一名员工。

至此，两个 `Insert()` 操作就完成了。现在，让我们继续讨论插入视图。右键单击 Views ➤ EmployeeManager 文件夹，选择“添加新项”对话框，添加一个名为 `Insert.cshtml` 的 Razor 视图。然后，在其中编写代码清单 3-9 中所示的标记。

```
@model Employee
插入新员工
@ViewBag.Message

代码清单 3-9
Insert.cshtml 的骨架标记
```

这里，`@model` 指令将视图的模型类型设置为 `Employee`。在标题下方，输出存储在 `ViewBag` 中的成功消息。最初，当调用第一个 `Insert()` 时，`Message` 属性为空，因此不会显示任何消息。后续的插入操作将向用户显示成功消息。

然后，标记使用表单标记帮助器来渲染一个 HTML `<form>` 元素。表单标记帮助器的 `asp-controller` 属性指定了控制器的名称（`EmployeeManager`），`asp-action` 属性指定了提交时处理表单的操作名称（`Insert`）。`method` 属性指定了表单提交的方法，此处为 POST。

在内部，放置了一个表格来容纳各种表单字段（将在下文讨论）。现在，在 `<table>` 元素内部添加代码清单 3-10 中所示的标记。

```
:

:

:

代码清单 3-10
FirstName、LastName 和 Title 的输入标记帮助器
```

请注意用粗体标记的代码。标签标记帮助器为 `FirstName` 文本框显示一个标签。`asp-for` 属性设置为 `FirstName`，表示 `FirstName` 属性使用了 `[Display]` 特性进行修饰，标签标记帮助器将自动使用该特性作为标签。如果模型属性没有 `[Display]` 特性，则使用实际的属性名称作为标签。

输入标记帮助器将 `<input>` 元素绑定到模型属性。这是通过 `asp-for` 属性完成的。因此，当您添加一个 `asp-for` 属性设置为 `FirstName` 的 `<input>` 元素时，它将生成一个名称为 `FirstName` 且值与该属性值相同的输入元素。

输入元素后面的 `<span>` 元素表示验证消息标记帮助器，用于显示该属性的验证错误消息。`asp-validation-for` 属性指定了要显示其验证错误消息的属性名称（此处为 `FirstName`）。验证错误消息来自创建模型类时使用的数据注解。

接下来的标记为 `LastName` 和 `Title` 属性设置了标记帮助器。

接下来，添加代码清单 3-11 中所示的标记，用于显示 `BirthDate` 和 `HireDate` 字段。

```
:

:

代码清单 3-11
显示 BirthDate 和 HireDate 表单字段
```

此标记与之前讨论的非常相似。但是，请注意输入字段的 `type` 属性设置为 `date`。现代浏览器（如 Firefox 和 Chrome）可以显示日期选择器来输入日期。

现在，在插入视图中添加代码清单 3-12 中所示的标记。

```
:

请选择

:

代码清单 3-12
显示国家/地区下拉列表和备注文本区域
```

此标记看起来应该很熟悉，因为它与之前的标记非常相似。但是，存在一些差异。首先，为了显示可供选择的国家/地区列表，标记使用了选择标记帮助器。`<select>` 元素的 `asp-for` 属性设置为 `Country` 属性，表示控件值绑定到 `Employee` 模型对象的 `Country` 属性。`asp-items` 属性设置为 `ViewBag` 的 `Countries` 属性。回想一下，`FillCountries()` 方法将 `SelectListItem` 对象的列表存储到 `Countries` ViewBag 属性中。将其设置为 `asp-items` 将为 `ViewBag` 中的每个国家/地区生成 `<option>` 元素。请注意，`<select>` 还有一个空的 `<option>` 元素，用于在下拉列表中显示“请选择”项。来自 ViewBag 的国家/地区会追加到此 `<option>` 元素之后。

其次，`Notes` 是使用文本区域标记帮助器输入的。由于 `Notes` 可以是自由格式的文本，因此标记会渲染一个具有 5 行和 40 列的 `<textarea>` 元素。

最后，在插入视图中添加代码清单 3-13 中所示的标记。

```
保存



返回员工列表
列表 3-13
显示“保存”按钮和“返回员工列表”链接
```

此标记使用 `<button>` 元素显示“保存”按钮。点击“保存”按钮即可提交表单。在页面底部，使用锚点标签助手生成一个超链接，将用户带回员工列表页面。锚点标签助手的 `asp-controller` 和 `asp-action` 属性分别设置为 `EmployeeManager` 和 `List`。点击该链接将控制权交给 `List()` 操作。

## 更新现有员工

在员工列表页面上，每个员工行都包含“更新”和“删除”链接。点击“更新”链接将进入员工更新页面，该页面会显示该员工的现有详细信息以供编辑（图 3-8）。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig8_HTML.jpg](img/481875_1_En_3_Fig8_HTML.jpg)

图 3-8

更新现有员工

“更新现有员工”页面与“插入新员工”页面类似，区别在于各个控件的值现在已填充了被修改员工的详细信息。作为主键的 `EmployeeID` 不可修改。

为了完成此页面，你需要两个操作和一个视图。因此，打开 `EmployeeManagerController` 并添加第一个操作，如列表 3-14 所示。

```
public IActionResult Update(int id)
{
FillCountries();
Employee model = db.Employees.Find(id);
return View(model);
}
列表 3-14
第一个 Update() 操作
```

当用户在员工列表页面上点击“更新”链接时，会调用第一个 `Update()` 操作。它有一个参数 `id`，表示被修改员工的 `EmployeeID`。回想一下，`EmployeeID` 是通过“更新”链接的 `id` 路由参数提供的。

在方法内部，调用了 `FillCountries()` 辅助方法，以便 `ViewBag` 中提供国家列表。然后，代码查找 `EmployeeID` 与传递给 `Update()` 操作的参数相匹配的 `Employee` 实体。这是通过 Employees `DbSet` 的 `Find()` 方法完成的。`Find()` 方法接受一个主键值，并返回与该主键匹配的实体。如果未找到匹配项，`Find()` 返回 `null`。返回的 `Employee` 对象通过 `View()` 方法传递给 Update 视图。

然后，添加第二个 `Update()` 操作，如列表 3-15 所示。

```
[HttpPost]
public IActionResult Update(Employee model)
{
FillCountries();
if(ModelState.IsValid)
{
db.Employees.Update(model);
db.SaveChanges();
ViewBag.Message = "员工更新成功";
}
return View(model);
}
列表 3-15
第二个 Update() 操作
```

当用户点击“保存”按钮时，会调用第二个 `Update()` 操作。由于此版本的 `Update()` 通过 POST 方法处理表单提交，因此它带有 `[HttpPost]` 属性。`Update()` 方法通过一个 `Employee` 对象参数接收修改后的值。

在方法内部，代码像之前一样调用了 `FillCountries()`。然后检查 ModelState 的 `IsValid` 属性。为了更新员工，使用了 Employees `DbSet` 的 `Update()` 方法，并将修改后的 `Employee` 对象传递给它。这样，Employee 对象就被标记为已修改。然后调用 `AppDbContext` 的 `SaveChanges()` 方法将更改传播到数据库。成功消息存储在 `ViewBag` 中，并在浏览器中显示 Update 视图。

现在，将 `Update.cshtml` 添加到 Views ➤ EmployeeManager 文件夹。将列表 3-16 中显示的标记添加到 Update 视图中。

```
@model Employee
更新现有员工
@ViewBag.Message

 :

@Model.EmployeeID

列表 3-16
Update 视图中的表单标签助手
```

`@model` 指令将 Update 视图的模型设置为 `Employee`。请注意用粗体标记的代码。表单标签助手使用 POST 方法将表单提交给 `EmployeeManagerController` 的 `Update()` 操作。还要注意，`EmployeeID` 存储在一个隐藏的表单字段中，并且也显示在 `<span>` 元素中。将 `EmployeeID` 存储在隐藏表单字段中可确保在模型绑定期间将其填充到 `Employee` 对象中。

页面其余部分的标记与 Insert 视图相同，因此不再赘述。你可以从 Insert 视图中复制粘贴，或者从本书的源代码中获取。

## 删除现有员工

从数据库中删除现有员工是一个两步过程。首先，当你在员工列表页面点击某个员工记录的“删除”链接时，会显示一个确认页面，警告用户即将删除该员工。一旦用户确认删除，该员工便会从数据库中删除。图 3-9 展示了为某个员工显示的确认页面。

![确认删除员工](img/481875_1_En_3_Fig9_HTML.jpg)

图 3-9 确认删除员工

为了实现这一功能，你需要两个操作和一个视图。清单 3-17 展示了其中一个操作。

```
[ActionName("Delete")]
public IActionResult ConfirmDelete(int id)
{
Employee model = db.Employees.Find(id);
return View(model);
}
```

清单 3-17 用于确认删除操作的操作

`ConfirmDelete()` 操作接受一个待删除 `Employee` 对象的 `EmployeeID`。回想一下，员工列表页面上的“删除”链接会将该 `id` 作为路由参数提供。`ConfirmDelete()` 使用了 `[ActionName]` 特性进行修饰。通常，对外公开的操作名称与操作方法名称相同。但有时你可能希望以不同的名称公开一个操作方法。在本例中，代码将 `ConfirmDelete()` 方法公开为 `Delete`。这允许我们将 URL `/EmployeeManager/Delete` 映射到 `ConfirmDelete()` 操作。

在方法内部，代码查找与提供的 `EmployeeID` 匹配的 `Employee`，并将其传递给 Delete 视图。

第二个操作如清单 3-18 所示。

```
[HttpPost]
public IActionResult Delete(int employeeID)
{
Employee model = db.Employees.Find(employeeID);
db.Employees.Remove(model);
db.SaveChanges();
TempData["Message"] = "Employee deleted successfully";
return RedirectToAction("List");
}
```

清单 3-18 `Delete()` 操作删除一个员工

`Delete()` 操作接受一个参数——`employeeID`。请注意，`ConfirmDelete()` 的参数名为 `id`，因为它作为路由参数提供。另一方面，`Delete()` 通过模型绑定从确认页面接收 `EmployeeID`。因此，它被命名为 `employeeID`——与模型绑定的属性名称相同。`Delete()` 操作使用了 `[HttpPost]` 特性进行修饰，因为我们只想通过 POST 请求来调用它。

在方法内部，代码根据传入操作的 `EmployeeID` 查找要删除的员工。然后调用 `DbSet` 的 `Remove()` 方法来删除该员工。`Remove()` 方法会将实体标记为待删除。为了从数据库中实际删除该员工，需要在 `DbContext` 上调用 `SaveChanges()` 方法。

一旦员工被删除，我们希望重定向到员工列表页面。`ViewBag` 对象的作用域仅限于当前请求。这意味着无论你在 `ViewBag` 中存储什么，都只能在当前请求期间使用。在这种情况下，将用户带到员工列表页面是另一个请求，因此之前请求的 `ViewBag` 值将不可用。作为替代方案，代码使用了 `TempData` 对象。`TempData` 是一个字典，你可以在其中存储键值对。存储在 `TempData` 中的数据会一直保留，直到被另一个请求读取。在这里，代码将一条成功消息存储在 `TempData` 中。这条成功消息会在 List 视图上输出（请参阅员工列表页面的讨论）。

为了将用户重定向到员工列表页面，使用了 `RedirectToAction()` 方法。`RedirectToAction()` 方法接受一个操作的名称，并将控制权重定向到该操作。

### 注意

EF Core 有一个 ChangeTracker，它跟踪由 `DbContext` 管理的实体的状态。调用 `Add()`、`Update()` 和 `Remove()` 方法会分别将实体的状态设置为 `Added`、`Modified` 和 `Deleted`。

现在，在 Views ➤ EmployeeManager 文件夹中添加 `Delete.cshtml`。在其中编写清单 3-19 所示的标记。

```
@model Employee
删除现有员工

警告：您即将删除一条员工记录。

员工编号 ：

@Model.EmployeeID

姓名 ：

@Model.FirstName

...

[删除]

[返回员工列表]
```

清单 3-19 Delete 视图显示警告消息以及员工详细信息

Delete 视图在顶部显示一条警告消息。警告消息下方是一个 `<form>`，它会 POST 到 `EmployeeManagerController` 的 `Delete()` 操作。请注意，`EmployeeID` 存储在一个隐藏的表单字段中。这是必需的，因为当你单击“删除”按钮提交表单时，`Delete()` 操作（前面讨论过）需要知道 `EmployeeID` 才能删除该记录。

表单内的表格显示了现有员工的详细信息（为了减少杂乱，仅显示了 `EmployeeID` 和 `FirstName` 属性）。你可以查看这些详细信息，然后单击表格底部的“删除”按钮。

## 添加 Razor 布局和视图启动文件

至此，你已经完成了与 CRUD 操作相关的功能。在运行应用程序之前，让我们再添加一些内容。首先，为你的视图添加一个 Razor 布局。布局用于为应用程序的各个页面提供一致的页面布局。大多数网站都会在徽标、页眉、页脚以及菜单等导航结构方面提供一致的站点布局。由于这些部分出现在多个页面上，因此最好将它们放在一个地方。布局就是这样一个地方。如果你熟悉 ASP.NET 母版页，你会发现布局与之类似。

其次，你将把这个布局附加到应用程序的各个视图上。你可以使用视图启动文件来完成此操作。

在 Views 下添加一个名为 Shared 的子文件夹。Shared 文件夹用于存储需要在多个控制器或视图之间共享的项目。例如，一个视图文件可能被多个控制器需要。与其在两个特定于控制器的文件夹中保留同一视图的两个副本，不如将其放在 Shared 文件夹中。由于布局通常附加到多个视图，因此它存储在 Shared 文件夹中。

然后右键单击 Shared 文件夹，打开“添加新项”对话框。向 Views 文件夹添加一个名为 `_Layout.cshtml` 的布局（图 3-10）。

![向 Shared 文件夹添加 Razor 布局](img/481875_1_En_3_Fig10_HTML.jpg)

图 3-10 向 Shared 文件夹添加 Razor 布局

接下来，在 `_Layout` 文件中编写清单 3-20 所示的标记。

```
<!DOCTYPE html>
<html>
<head>
    <title>Employee Manager</title>
</head>
<body>
    <div id="header">
        <h1>Employee Manager</h1>
    </div>
    <div id="main">
        @RenderBody()
    </div>
</body>
</html>
```

清单 3-20 来自 `_Layout.cshtml` 的标记

如你所见，布局包含 HTML 元素，例如 `<html>`、`<head>`、`<title>` 和 `<body>`。这些元素定义了页面的骨架。

请注意 `@RenderBody()` 方法的使用。视图的内容将输出在放置 `@RenderBody()` 调用的位置。这样，布局的内容和视图的内容就组合成了最终的页面。

为了将 `_Layout.cshtml` 附加到应用程序的所有视图，请在 Views 文件夹中添加一个 Razor 视图启动文件（图 3-11）。

![添加 Razor 视图启动文件](img/481875_1_En_3_Fig11_HTML.jpg)

图 3-11 添加 Razor 视图启动文件

视图启动文件名为 `_ViewStart.cshtml`，包含以下代码：

```
@{
Layout = "_Layout";
}
```

这是一个 Razor 代码块，它将视图的 `Layout` 属性设置为要附加的布局页面的名称（不带文件扩展名）。

## 启用客户端验证

位于 Models 文件夹中的 `Employee` 类使用了诸如 `[Required]` 和 `[StringLength]` 等数据注解特性进行修饰，这些特性能够在服务器端和客户端执行验证。然而，客户端验证依赖于 jQuery 验证库。因此，你需要向所有视图添加特定的 jQuery 文件。这些文件如下：

*   `jquery.js`
*   `jquery.validate.js`
*   `jquery.validate.unobtrusive.js`

第一个文件是 jQuery 核心库文件。第二个文件是 jQuery 验证插件，第三个文件是 jQuery 验证的附加组件，用于启用非侵入式验证。你可以从本书的源代码下载中获取这些文件。

获取这些文件后，在项目根文件夹下创建 `wwwroot/Scripts` 文件夹，并将它们放入其中。你的解决方案资源管理器应类似于图 3-12。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig12_HTML.jpg](img/481875_1_En_3_Fig12_HTML.jpg)

图 3-12 添加到 wwwroot 文件夹的 jQuery 文件

打开 `_Layout.cshtml` 文件，并为这些文件添加 `<script>` 元素，如列表 3-21 所示。

```
<!-- Employee Manager -->
列表 3-21 启用客户端验证
```

请注意使用 `~` 来表示 Web 应用程序的根目录。在 ASP.NET Core 中，所有静态文件（如图像、脚本和样式表）都放置在 `wwwroot` 文件夹内；`wwwroot` 被视为 Web 应用程序的根目录。

另请注意，标记中还使用了一个名为 `site.css` 的 CSS 样式表。该文件包含视图使用的各种 CSS 类。你可以从本书的源代码中下载此文件。

### 注意

你可以分别访问 `https://jquery.com`、`https://jqueryvalidation.org` 和 `https://github.com/aspnet/jquery-validation-unobtrusive` 来下载这些 jQuery 文件的最新版本。

## 在 appsettings.json 中存储数据库连接字符串

Employee Manager 应用程序使用你之前安装的 Northwind 数据库中的数据。虽然你已经创建了 EF Core 数据模型和数据录入页面，但尚未在任何地方提及数据库连接信息。现在是时候处理这个问题了。

数据库连接字符串是应用程序配置的一部分，ASP.NET Core 有一个专门的文件来存储它：`appsettings.json`。`appsettings.json` 文件以 JSON 格式存储应用程序配置。通常，配置以键值对的形式存储。要添加 `appsettings.json` 文件，请在解决方案资源管理器中右键单击项目，打开“添加新项”对话框。然后找到“应用程序设置文件”条目（图 3-13）。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig13_HTML.jpg](img/481875_1_En_3_Fig13_HTML.jpg)

图 3-13 添加 `appsettings.json` 文件

添加 `appsettings.json` 后，将列表 3-22 中所示的 JSON 片段写入其中。

```json
{
  "ConnectionStrings": {
    "AppDb": "data source=.;initial catalog=Northwind;integrated security=true"
  }
}
```
列表 3-22 在 `appsettings.json` 中存储数据库连接字符串

`ConnectionStrings` 部分用于存储数据库连接字符串。一个应用程序可能涉及多个数据库，所有连接字符串都可以放在 `ConnectionStrings` 部分下。在此例中，名为 `AppDb` 的键存储了 Northwind 数据库的连接字符串。

`data source` 指定 SQL Server 安装的名称或 IP 地址。此处，点 (.) 表示本地主机。`initial catalog` 指定你要连接的数据库名称，此处为 Northwind。`integrated security` 表示将使用 Windows 集成安全性进行数据库级别的身份验证。

请确保根据你的设置更改此连接字符串。将连接字符串存储在配置文件中，可以在后续阶段更改它，而无需更改源代码。

## 配置应用程序启动

在运行 ASP.NET Core 应用程序之前，你需要指定应用程序的启动方式。应用程序的启动包括三个主要任务：

*   读取并加载应用程序的配置，以便应用程序的其他部分可以访问它。
*   注册应用程序所需的服务。服务是一个可重用的组件，它向依赖注入 (DI) 框架注册，然后可以在应用程序的其他部分使用。
*   定义应用程序的请求处理管道。

前面提到的启动信息默认存储在 `Startup` 类中。`Startup` 类通常位于项目根目录。让我们看看 Employee Manager 的 `Startup` 类是什么样的。列表 3-23 展示了 `Startup.cs` 文件的骨架。

```csharp
public class Startup
{
    public Startup(IConfiguration config)
    {
    }

    public void ConfigureServices(IServiceCollection services)
    {
    }

    public void Configure(IApplicationBuilder app,
                          IWebHostEnvironment env)
    {
    }
}
```
列表 3-23 `Startup.cs` 的骨架

启动代码由三部分组成——启动类构造函数、`ConfigureServices()` 方法和 `Configure()` 方法。

启动类构造函数接收一个实现 `IConfiguration` 的对象，该对象代表来自 `appsettings.json` 文件的应用程序配置。

`ConfigureServices()` 方法用于向 DI 框架注册服务。它接收一个 `IServiceCollection` 对象，并允许你添加应用程序所需的服务。

`Configure()` 方法用于定义应用程序的请求管道。请求管道由一系列中间件组成，这些中间件以某种方式处理请求。`Configure()` 方法有两个参数——`IApplicationBuilder` 和 `IWebHostEnvironment`。前者允许你构建请求管道，后者允许读取主机环境详细信息。

这三个部分——构造函数、`ConfigureServices()` 和 `Configure()`——在应用程序首次运行时按此顺序执行。对于后续请求，启动信息已从之前的运行中可用。当然，如果应用程序因某种原因重新启动，这三个方法将再次执行。

现在你已经了解了应用程序启动的基础知识，让我们用 Employee Manager 所需的核心代码来填充这个骨架。

打开 `Startup.cs` 并编写列表 3-24 中所示的代码。

```csharp
private IConfiguration config = null;

public Startup(IConfiguration config)
{
    this.config = config;
}
```
列表 3-24 读取应用程序配置

该代码声明了一个 `IConfiguration` 类型的私有变量。启动类构造函数以 `config` 对象的形式从 `appsettings.json` 接收配置。`config` 对象被存储在刚刚声明的变量中，以供后续使用。

现在完成 `ConfigureServices()`，如列表 3-25 所示。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();
    services.AddDbContext<AppDbContext>(
        options => options.UseSqlServer(
            this.config.GetConnectionString("AppDb")));
}
```
列表 3-25 在 `ConfigureServices()` 中注册 MVC

该代码调用 `AddControllersWithViews()` 方法向 DI 容器注册 MVC 特定的服务。

你之前创建了 `AppDbContext` 类，并在 `EmployeeManagerController` 中使用了它。当时提到，`AppDbContext` 会被注入到控制器中。现在，你正在将 `AppDbContext` 注册到 ASP.NET Core 的 DI 容器中。`AddDbContext<T>()` 方法会将指定的自定义 DbContext 类型（此处为 `AppDbContext`）注册到 DI 容器。在注册 `AppDbContext` 时，代码指定了数据库连接字符串。这是通过 `UseSqlServer()` 方法完成的。请注意，数据库连接字符串是通过 `IConfiguration` 的 `GetConnectionString()` 方法获取的。配置中连接字符串的键是 `AppDb`，`GetConnectionString()` 返回其值。这样，`AppDbContext` 就能知道底层数据库了。

接下来，按照清单 3-26 所示，完成 `Configure()` 方法。

```csharp
public void Configure(IApplicationBuilder app,
IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    app.UseStaticFiles();
    app.UseRouting();
    app.UseEndpoints(endpoints => {
        endpoints.MapControllerRoute(
            name: "default",
            pattern: "{controller=EmployeeManager}/{action=List}/{id?}");
    });
}
// 清单 3-26
// 配置请求管道
```

`Configure()` 方法检查了 `IWebHostEnvironment` 的 `IsDevelopment()` 方法。如果 `ASPNETCORE_ENVIRONMENT` 环境变量设置为 `Development`，此方法返回 `true`。在开发期间，它将是 `Development`。你可以从项目的属性页面更改其值。

如果 `IsDevelopment()` 返回 `true`，代码会使用 `UseDeveloperExceptionPage()` 方法连接开发者异常页面中间件。当发生任何错误时，此中间件会显示详细的错误消息。

然后，代码使用 `UseStaticFiles()` 方法连接静态文件中间件。调用此方法可确保浏览器能够访问静态文件，例如图像、JavaScript 文件和 CSS 样式表文件。

接着，代码调用 `UseRouting()` 方法来连接端点路由中间件。此中间件为你的应用程序启用端点路由。

最后，代码使用 `UseEndpoints()` 方法连接端点中间件。`UseEndpoints()` 方法为应用程序配置路由端点。路由将传入请求映射到某个控制器和操作。`MapControllerRoute()` 方法定义了应用程序的默认映射。

`MapControllerRoute()` 有两个参数——`name` 参数表示给当前路由定义指定的唯一名称，`pattern` 参数指定一个 URL 模式。在此例中，模式由三个参数组成，用 `{` 和 `}` 括起来：`controller`、`action` 和 `id`。`controller` 和 `action` 参数表示控制器和操作的名称将出现在 URL 中参数的位置。它们分别具有默认值 `EmployeeManager` 和 `List`。这表明，如果 URL 中未指定控制器或操作，则假定为 `EmployeeManager` 和 `List`。`id` 参数是可选的（由 `?` 表示），在更新和删除操作中使用。

回想一下你是如何在员工列表页面上指定 Insert、Update 和 Delete 链接的 URL 的。Insert 的 URL 遵循此模式：`/controller/action`，因为不需要 id 参数。另一方面，Update 和 Delete 的 URL 遵循此模式：`/controller/action/id`，因为执行相应操作需要 id 参数。如你所见，这些 URL 背后的配置是在 `MapControllerRoute()` 中指定的。

至此，你的应用程序可以执行 CRUD 操作了。如果你运行该应用程序，将显示员工列表页面；你可以测试插入、更新和删除功能。建议你在继续下一节之前先进行测试。

## 添加 ASP.NET Core Identity 支持

尽管 Employee Manager 应用程序能够列出、插入、更新和删除员工，但该应用程序没有任何安全性。在以下各节中，你将把 ASP.NET Core Identity 连接到应用程序中，以执行用户身份验证和授权。

ASP.NET Core Identity 是一个成员资格框架，为你的应用程序提供身份验证和授权服务。你可以执行各种任务，例如创建新用户帐户以及登录和注销应用程序。用户数据通常存储在 SQL Server 数据库中。ASP.NET Core Identity 还支持外部登录提供程序，例如 Facebook、Twitter 和 Microsoft 帐户。就 Employee Manager 应用程序而言，你将用户数据存储在 SQL Server 数据库中。

添加对 ASP.NET Core Identity 支持的第一步是添加 `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 的 NuGet 包。现在继续以下各节，构建为 Employee Manager 启用 ASP.NET Core Identity 所需的各种组件。

### 添加 AppIdentityUser、AppIdentityRole 和 AppIdentityDbContext 类

为了实现身份验证和授权，系统需要处理用户和角色。因此，Employee Manager 应用程序需要包含分别代表应用程序用户和角色的类。这些类允许你捕获用户和角色的详细信息。

在项目根目录下添加一个名为 `Security` 的文件夹，然后向其中添加三个类：`AppIdentityUser`、`AppIdentityRole` 和 `AppIdentityDbContext`。`AppIdentityUser` 类代表应用程序的用户，`AppIdentityRole` 类代表用户角色。`AppIdentityDbContext` 类代表一个自定义的 DbContext，用于与底层的用户和角色数据存储进行通信。`AppIdentityUser` 类如清单 3-27 所示。

```csharp
public class AppIdentityUser : IdentityUser
{
    public string FullName { get; set; }
    public DateTime BirthDate { get; set; }
}
// 清单 3-27
// AppIdentityUser 类代表应用程序用户
```

`AppIdentityUser` 类继承自位于 `Microsoft.AspNetCore.Identity` 命名空间中的 `IdentityUser` 类。它提供了诸如 `UserName` 和 `Email` 之类的属性。除了这些基本属性之外，你可能还想捕获关于用户的更多详细信息，例如用户的名、姓、地址以及任何此类细节。这些细节可以通过向自定义用户类添加属性来捕获。在本例中，`AppIdentityUser` 添加了两个属性：`FullName` 和 `BirthDate`。

`AppIdentityRole` 类代表一个应用程序角色，如清单 3-28 所示。

```csharp
public class AppIdentityRole : IdentityRole
{
    public string Description { get; set; }
}
// 清单 3-28
// AppIdentityRole 代表一个应用程序角色
```

`AppIdentityRole` 类继承自位于 `Microsoft.AspNetCore.Identity` 命名空间中的 `IdentityRole` 类。诸如 `Name` 之类的属性在 `IdentityRole` 基类中可用。如果你希望捕获关于角色的任何额外信息，可以在派生类中添加属性。在本例中，添加了 `Description` 属性来捕获角色的描述。

现在打开 `AppIdentityDbContext` 类，并在其中编写清单 3-29 所示的代码。

```csharp
public class AppIdentityDbContext : IdentityDbContext
{
    public AppIdentityDbContext
    (DbContextOptions options)
    : base(options)
    {
    }
}
// 清单 3-29
// 用于处理数据存储的 AppIdentityDbContext
```

`AppIdentityDbContext` 与你之前创建的 `AppDbContext` 类非常相似。用户和角色的详细信息需要存储到某个数据存储（例如 SQL Server 数据库）中，并从中检索。`AppIdentityDbContext` 类与底层的用户和角色数据存储进行通信。在此示例中，你将用户和角色详细信息存储在 `Northwind` 数据库本身中。但是，如果你愿意，也可以将这些详细信息存储在单独的数据库中。

请注意，`AppIdentityDbContext` 类继承自位于 `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 命名空间中的 `IdentityDbContext<TUser,TRole,TKey>` 类。`TUser` 参数指示应用程序用户的类型（本例中为 `AppIdentityUser`）。`TRole` 参数指示应用程序角色的类型（本例中为 `AppIdentityRole`），而 `TKey` 参数指示用户和角色的主键类型（本例中为 `string`）。

`AppIdentityDbContext` 类的构造函数设计为支持依赖注入（DI）。

### 将 ASP.NET Core Identity 配置添加到 Startup

现在你已经创建了 `AppIdentityUser`、`AppIdentityRole` 和 `AppIdentityDbContext` 类，是时候在应用程序的启动配置中添加一些细节了。

打开 `Startup` 类，并将清单 3-30 中所示的行添加到 `ConfigureServices()` 方法中。

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllersWithViews();
    ...
    ...
    services.AddDbContext<AppIdentityDbContext>(options =>
        options.UseSqlServer(this.config.GetConnectionString("AppDb")));
    services.AddIdentity<AppIdentityUser, AppIdentityRole>()
        .AddEntityFrameworkStores<AppIdentityDbContext>();
    services.ConfigureApplicationCookie(opt =>
    {
        opt.LoginPath = "/Security/SignIn";
        opt.AccessDeniedPath = "/Security/AccessDenied";
    });
}
```

请注意用粗体标记的代码。`AddDbContext()` 方法将 `AppIdentityDbContext` 注册到 DI 容器中。在此示例中，你使用 `Northwind` 数据库作为身份数据存储，因此其来自配置的连接字符串被传递给 `UseSqlServer()`。

`AddIdentity()` 方法用于将 ASP.NET Core Identity 相关的服务注册到 DI 容器中。`TUser` 和 `TRole` 参数分别接受用户和角色类型。该代码还调用了 `AddEntityFrameworkStores()` 方法，该方法添加了身份数据存储的 EF Core 实现。

默认情况下，ASP.NET Core Identity 会向经过身份验证的用户颁发一个 Cookie。此 Cookie 的作用类似于票据，用于决定是否允许用户访问应用程序。你可以使用 `ConfigureApplicationCookie()` 方法配置此 Cookie 的各种设置。在此示例中，代码将 `LoginPath` 属性设置为 `/Security/SignIn`。`LoginPath` 属性向框架告知应用程序的登录页面。如果未经身份验证的用户尝试访问应用程序，该用户将被自动重定向到此页面。你将在后续章节中创建 `SecurityController` 和 `SignIn()` 操作。

`AccessDeniedPath` 属性设置一个错误页面，当无法授予用户访问权限时显示该页面。例如，用户可能使用有效凭据登录，但可能不属于 `Manager` 角色。

现在，转到 `Configure()` 方法，并添加身份验证和授权中间件，如清单 3-31 所示。

```
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    app.UseStaticFiles();
    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();
    app.UseEndpoints(endpoints=> {
        endpoints.MapControllerRoute(
            name: "default",
            pattern: "{controller=EmployeeManager}/{action=List}/{id?}");
    });
}
```

`UseAuthentication()` 方法将身份验证中间件添加到请求管道中。由于 Employee Manager 使用基于角色的安全性（你将在后续章节中看到），你还需要调用 `UseAuthorization()` 方法。这样，请求现在就可以使用 ASP.NET Core Identity 进行身份验证和授权了。

### 添加数据库表以存储用户和角色详细信息

Employee Manager 应用程序需要将用户和角色详细信息存储到某个持久化数据存储中。为此，你使用 `Northwind` 数据库。为了将这些详细信息存储到数据库中，你需要创建 ASP.NET Core Identity 能够识别的某些表。幸运的是，有一个命令行工具可以帮助你完成此任务。要使用此命令行工具，你首先需要安装它。为此，请打开 Visual Studio 开发人员命令提示符并发出以下命令：

```
> dotnet tool install --global dotnet-ef
```

此命令会在你的机器上安装 `dotnet-ef` 工具。

然后，使用管理 NuGet 包对话框添加 `Microsoft.EntityFrameworkCore.Design` 的 NuGet 包。成功安装工具并添加 NuGet 包后，导航到 Employee Manager 项目的根文件夹。然后发出此命令：

```
> dotnet ef migrations add IdentityMigration --context AppIdentityDbContext
```

上述命令生成一个名为 `IdentityMigration` 的 EF Core 迁移，并使用 `AppIdentityDbContext`。

### 注意

EF Core 迁移提供了一种使数据模型与数据库架构保持同步的方法。执行迁移时，现有数据会被保留。

执行此命令后，你会注意到项目根文件夹下出现了 `Migrations` 文件夹。该文件夹包含 EF Core 迁移所使用的某些文件（图 3-14）。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig14_HTML.jpg](img/481875_1_En_3_Fig14_HTML.jpg)

图 3-14

包含 EF Core 迁移相关文件的 `Migrations` 文件夹

你无需修改这些文件。它们由 EF Core 迁移使用。接下来，在开发者命令提示符中执行以下命令：

```
> dotnet ef database update --context AppIdentityDbContext
```

此命令通过添加 ASP.NET Core Identity 特定的表来更新底层数据库。调用此命令后，如果你查看 `Northwind` 数据库，会发现其中已添加了一些新表。图 3-15 展示了这些表。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig15_HTML.jpg](img/481875_1_En_3_Fig15_HTML.jpg)

图 3-15

ASP.NET Core Identity 相关表

请注意那些以“AspNet”开头的表，例如 `AspNetUsers` 和 `AspNetRoles`。这些表由 ASP.NET Core Identity 用于存储用户和角色信息。

### 将 SecurityController 添加到 Controllers 文件夹

现在，你已将 ASP.NET Core Identity 接入并配置到 Employee Manager 中，可以继续创建注册页面和登录页面了。但在那之前，你需要添加一个包含必要操作的控制器——`SecurityController`。

# SecurityController 的创建与骨架代码

右键单击 Controllers 文件夹，使用“添加新项”对话框添加一个名为 `SecurityController` 的新控制器类。代码清单 3-32 展示了 `SecurityController` 的骨架。

```csharp
public class SecurityController : Controller
{
    private readonly UserManager userManager;
    private readonly RoleManager roleManager;
    private readonly SignInManager signinManager;
    public SecurityController(UserManager userManager, RoleManager roleManager, SignInManager signinManager)
    {
        this.userManager = userManager;
        this.roleManager = roleManager;
        this.signinManager = signinManager;
    }
    public IActionResult Register()
    {
    }
    [HttpPost]
    public IActionResult Register(Register obj)
    {
    }
    public IActionResult SignIn()
    {
    }
    [HttpPost]
    public IActionResult SignIn(SignIn obj)
    {
    }
    [HttpPost]
    public IActionResult SignOut()
    {
    }
}
```
代码清单 3-32 `SecurityController` 的骨架

`SecurityController` 包含五个操作和一个构造函数。该类分别声明了三个类型为 `UserManager<TUser>`、`RoleManager<TRole>` 和 `SignInManager<TUser>` 的成员变量。`UserManager` 类允许你执行以用户为中心的操作，例如创建用户帐户和修改用户详细信息。`RoleManager` 类允许你管理应用程序角色，并允许你在系统中创建或删除角色。`SignInManager` 类允许你验证用户并颁发之前讨论过的身份验证 Cookie。

`UserManager`、`RoleManager` 和 `SignInManager` 对象被注入到 `SecurityController` 的构造函数中，并本地存储到之前声明的变量中。

用户注册由两个 `Register()` 操作处理，而用户身份验证和登录则由两个 `SignIn()` 操作处理。`SignOut()` 操作用于将用户从系统中注销。

`Register()`、`SignIn()` 和 `SignOut()` 操作将在以下各节中讨论。

## 创建用户注册页面

用户注册页面允许你创建用户帐户。然后，你可以使用创建的帐户登录系统（图 3-16）。

![用户注册页面](img/481875_1_En_3_Fig16_HTML.jpg)

图 3-16 用户注册页面

要创建用户注册页面，你需要一个名为 `Register` 的视图模型类、两个 `Register()` 操作以及 `Register` 视图。

右键单击 Models 文件夹，使用“添加新项”对话框向该文件夹添加一个名为 `Register` 的新类。代码清单 3-33 展示了 `Register` 类。

```csharp
public class Register
{
    [Required]
    [Display(Name = "User Name")]
    public string UserName { get; set; }
    [Required]
    [Display(Name = "Password")]
    public string Password { get; set; }
    [Required]
    [Compare("Password")]
    [Display(Name = "Confirm Password")]
    public string ConfirmPassword { get; set; }
    [Required]
    [Display(Name = "Email")]
    [EmailAddress]
    public string Email { get; set; }
    [Required]
    [Display(Name = "Full Name")]
    public string FullName { get; set; }
    [Required]
    [Display(Name = "Birth Date")]
    public DateTime BirthDate { get; set; }
}
```
代码清单 3-33 `Register` 类

`Register` 类包含六个属性，即 `UserName`、`Password`、`ConfirmPassword`、`Email`、`FullName` 和 `BirthDate`。这些属性还使用了数据注解进行修饰。请注意添加到 `ConfirmPassword` 属性上的 `[Compare]` 特性。`[Compare]` 特性指定了一个属性（`Password`），该属性将与底层属性（`ConfirmPassword`）进行比较。如果它们不匹配，则会生成验证错误。另请注意添加到 `Email` 属性之上的 `[EmailAddress]` 特性，以确保只有有效的电子邮件地址才能被赋值给它。

现在，转到 `SecurityController` 并添加两个 `Register()` 操作，如代码清单 3-34 所示。

```csharp
public IActionResult Register()
{
    return View();
}

[HttpPost]
public IActionResult Register(Register obj)
{
    if (ModelState.IsValid)
    {
        if (!roleManager.RoleExistsAsync("Manager").Result)
        {
            AppIdentityRole role = new AppIdentityRole();
            role.Name = "Manager";
            role.Description = "Can perform CRUD operations.";
            IdentityResult roleResult = roleManager.CreateAsync(role).Result;
        }
        AppIdentityUser user = new AppIdentityUser();
        user.UserName = obj.UserName;
        user.Email = obj.Email;
        user.FullName = obj.FullName;
        user.BirthDate = obj.BirthDate;
        IdentityResult result = userManager.CreateAsync(user, obj.Password).Result;
        if (result.Succeeded)
        {
            userManager.AddToRoleAsync(user, "Manager").Wait();
            return RedirectToAction("SignIn", "Security");
        }
        else
        {
            ModelState.AddModelError("", "Invalid user details!");
        }
    }
    return View(obj);
}
```
代码清单 3-34 `Register()` 操作创建新用户帐户

当你从登录页面（稍后讨论）单击“创建新用户帐户”链接时，会调用第一个 `Register()`。它只是显示一个空白用户注册页面，准备接收新的用户详细信息。

当你输入用户详细信息并单击“创建”按钮提交用户注册页面时，会调用第二个 `Register()`。`Register()` 操作通过模型绑定接收一个 `Register` 对象。

在内部，代码使用 `ModelState` 的 `IsValid` 属性检查模型是否包含有效数据。如果模型包含有效值，代码将继续创建新用户帐户。

在继续创建新用户帐户之前，代码需要创建一个名为 Manager 的系统角色。因此，`RoleManager` 类使用 `RoleExistsAsync()` 方法检查 Manager 角色是否存在于系统中。`UserManager`、`RoleManager` 和 `SignInManager` 类是为异步操作设计的。所以 `RoleExistsAsync()` 是一个异步调用。访问 `Result` 属性会等待异步调用完成，并允许你检查其布尔返回值。


## 创建新用户账户

当你首次运行应用程序时，系统中不会存在 Manager 角色，因此 `RoleExistsAsync()` 会返回 false。代码随后会创建一个新的 `AppIdentityRole` 对象，并将其 `Name` 属性设置为 Manager。`Description` 属性也被赋予了对该角色的简要描述。接着，调用 `RoleManager` 的 `CreateAsync()` 方法在系统中创建该角色。

### 注意
此处，你在用户注册时创建了 Manager 角色。你也可以在应用程序初始化时创建它。在更实际的场景中，你将拥有独立的用户管理和角色管理页面，允许你创建角色、删除角色以及为用户分配角色。

要创建新的用户账户，代码会创建一个新的 `AppIdentityUser` 对象。`AppIdentityUser` 代表一个系统用户，其中包含各种详细信息，例如 `UserName`、`Email`、`FullName` 和 `BirthDate`。

要创建新的用户账户，需要调用 `UserManager` 的 `CreateAsync()` 方法。`CreateAsync()` 接受两个参数。第一个参数是代表新系统用户的 `AppIdentityUser` 对象，第二个参数是密码。`CreateAsync()` 方法是一个异步调用。然而，由于 `Register()` 操作不是异步的，代码会调用 `Result` 属性来等待操作的结果。

完成后，`CreateAsync()` 返回一个 `IdentityResult` 对象，该对象代表 Identity 操作的结果。如果用户账户创建成功，`IdentityResult` 的 `Succeeded` 属性返回 true；否则返回 false。

如果账户创建成功，代码会将新创建的用户添加到 Manager 角色中。这是通过 `UserManager` 的 `AddToRoleAsync()` 方法完成的。`AddToRoleAsync()` 接受 `AppIdentityUser` 对象和一个角色名称（此处为 Manager）。属于 Manager 角色的用户可以对 Employees 表执行 CRUD 操作。`Wait()` 方法用于等待异步操作完成。

然后，用户会被重定向到登录页面，在那里他可以使用新创建的账户登录系统。

如果由于某些原因，用户账户创建失败，则会使用 `AddModelError()` 方法向 `ModelState` 对象添加一个错误。此错误将显示在注册页面上。

现在 `Register()` 操作已经完成，你可以继续添加 Register 视图。为此，在 Views 文件夹下添加一个名为 Security 的子文件夹，并向其中添加一个名为 `Register.cshtml` 的新 Razor 视图。然后，将清单 3-35 中所示的标记写入 `Register.cshtml` 文件。

```cshtml
@model Register
创建新用户账户

前往登录页面
```
**清单 3-35**
`Register.cshtml` 的标记

`Register` 类充当 `Register` 视图的模型，正如 `@model` 指令所指定的那样。

表单标签助手将 `asp-controller` 和 `asp-action` 属性分别设置为 `Security` 和 `Register`。method 属性设置为 post。这表明表单将通过 POST 方式提交到 Security 控制器的 `Register()` 操作。

位于 `<form>` 内部的 `<table>` 包含了所有表单字段（稍后讨论）。请注意表格下方 `<div>` 元素形式的验证摘要标签助手。验证摘要标签助手会显示表单中发生的错误消息列表。`asp-validation-summary` 属性设置为 `All`，表示将显示所有验证错误。

### 注意
验证消息标签助手会显示当前字段的错误消息。而验证摘要标签助手则显示该表单中发生的错误消息的汇总列表。

页面底部的锚点标签助手会渲染一个指向登录页面的链接。

清单 3-36 展示了位于 `<table>` 元素内的各种表单字段。

```
 :

 :

 :

 :

 :

 :

创建
```
**清单 3-36**
注册表单字段

此标记负责为 `UserName`、`Email`、`Password`、`ConfirmPassword`、`FullName` 和 `BirthDate` 等字段渲染各种输入文本框。请注意，`Password` 和 `ConfirmPassword` 字段的类型设置为 password。由于此标记相当简单明了，我们不再深入探讨其细节。

### 创建登录页面

登录页面允许用户登录系统，如图 3-17 所示。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig17_HTML.jpg](img/481875_1_En_3_Fig17_HTML.jpg)
图 3-17
登录页面

登录页面包含两个输入文本框，用于输入用户名和密码。“记住我”复选框用于指示是否应在关闭浏览器后保留登录状态。

要创建登录页面，你需要一个 `SignIn` 模型、两个 `SignIn()` 操作和一个 SignIn 视图。首先将 `SignIn` 模型类添加到 Models 文件夹中（清单 3-37）。

```csharp
public class SignIn
{
[Required]
[Display(Name = "User Name")]
public string UserName { get; set; }
[Required]
[Display(Name = "Password")]
public string Password { get; set; }
[Required]
[Display(Name = "Remember Me")]
public bool RememberMe { get; set; }
}
```
**清单 3-37**
`SignIn` 模型类

`SignIn` 模型类包含三个属性，即 `UserName`、`Password` 和 `RememberMe`。这些属性不言自明，因此不再详细讨论。

然后打开 `SecurityController`，将清单 3-38 所示的代码写入其中。

```csharp
public IActionResult SignIn()
{
return View();
}
[HttpPost]
public IActionResult SignIn(SignIn obj)
{
if (ModelState.IsValid)
{
var result = signinManager.PasswordSignInAsync
(obj.UserName, obj.Password,
obj.RememberMe, false).Result;
if (result.Succeeded)
{
return RedirectToAction("List", "EmployeeManager");
}
else
{
ModelState.AddModelError("", " 无效的用户信息！");
}
}
return View(obj);
}
```
**清单 3-38**
`SignIn()` 操作

当用户导航到登录页面时，会调用第一个 `SignIn()` 操作。通常，当用户启动应用程序时，会被导航到登录页面。`SignIn()` 操作只是将 SignIn 视图渲染到浏览器中。

当用户点击登录页面上的“登录”按钮时，会调用第二个 `SignIn()`。此操作接收用户以 `SignIn` 对象形式输入的登录凭据。

在内部，代码检查模型对象是否包含有效值。这是通过 `ModelState` 的 `IsValid` 属性完成的。如果模型包含有效值，代码会尝试通过调用 `PasswordSignInAsync()` 异步方法将用户登录到系统。`PasswordSignInAsync()` 接受四个参数。前三个参数分别代表 `UserName`、`Password` 和 `RememberMe` 的值。第四个参数指示如果登录尝试失败是否锁定帐户。我们不希望锁定帐户，因此传递 false。请注意，`RememberMe` 是一个布尔值。传递 true 表示即使关闭浏览器也应保留身份验证 cookie，而传递 false 表示一旦关闭浏览器就应立即销毁身份验证 cookie。

`PasswordSignInAsync()` 的返回值是一个 `SignInResult` 对象。`SignInResult` 的 `Succeeded` 属性指示登录操作是否成功。如果登录成功，代码会将控制权重定向到 `EmployeeManagerController` 的 `List()` 操作；否则，会向 `ModelState` 添加一条错误消息，以便向用户显示。

现在，在 Views ➤ Security 文件夹中添加 `SignIn.cshtml` 视图文件，并写入清单 3-39 所示的标记。

```cshtml
@model SignIn
登录

:

:

:

登录

创建新用户帐户
```
**清单 3-39**
`SignIn.cshtml` 视图文件的标记


`@model` 指令将视图的模型类型设置为 `SignIn`。表单标记帮助器将登录表单提交到 `SecurityController` 的 `SignIn()` 操作。

用于用户名、密码和“记住我”的输入表单字段位于 `<table>` 元素内。底部放置了一个验证摘要标记帮助器，用于显示所有错误消息。页面底部的定位标记帮助器将用户导航到用户注册页面。

### 注意

`SecurityController` 还包含 `AccessDenied()` 操作，该操作在无法授予用户访问权限时返回 `AccessDenied` 视图。`AccessDenied` 操作和 `AccessDenied` 视图非常简单，因此此处不再讨论。你可以从本书的源代码中获取它们。

### 添加注销按钮

既然用户注册和登录功能已经就绪，让我们来完成注销功能。用户只有登录系统后才能注销。为了启动注销操作，所有页面（列表、插入、更新和删除）底部都会显示一个“注销”按钮（图 3-18）。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig18_HTML.jpg](img/481875_1_En_3_Fig18_HTML.jpg)

图 3-18
页面底部显示的“注销”按钮

由于“注销”按钮在多个页面中通用，因此最好将其添加到站点的布局中。因此，从 `Shared` 文件夹中打开 `_Layout.cshtml`。在布局底部添加清单 3-40 所示的代码和标记。

```
Employee Manager

@RenderBody()

@if (User.Identity.IsAuthenticated)
{
您以 @User.Identity.Name 身份登录

注销

}
```

**清单 3-40**
添加注销按钮

请注意以粗体标记的代码。`Razor if` 语句检查当前请求是否来自经过身份验证的用户。这是通过 `IsAuthenticated` 属性完成的。仅当用户是经过身份验证的用户（`IsAuthenticated` 返回 `true`）时，才会显示 `UserName` 和“注销”按钮。

`Razor` 视图的 `User` 属性代表当前应用程序用户。`User.Identity.Name` 属性返回当前登录到系统的用户的 `UserName`。“注销”按钮将表单提交到 `SecurityController` 的 `SignOut()` 操作。`SignOut()` 操作如清单 3-41 所示。

```
[HttpPost]
public IActionResult SignOut()
{
signinManager.SignOutAsync().Wait();
return RedirectToAction("SignIn", "Security");
}
```

**清单 3-41**
`SignOut()` 操作

`SignOut()` 操作调用 `SignInManager` 类的 `SignOutAsync()` 方法。`SignOutAsync()` 方法通过移除身份验证 cookie 将当前用户从应用程序中注销。控制权被重定向到 `SecurityController` 的 `SignIn()` 操作，以便再次向用户显示登录页面。

### 对用户进行身份验证和授权

在前面的章节中，你构建了实现用户身份验证和授权所需的基础设施。但是，你尚未应用该基础设施。在本节中，你将执行此操作。

在 `ASP.NET Core MVC` 中，身份验证是在操作级别完成的。这是因为操作是你从浏览器调用的内容（请阅读关于路由的讨论）。这意味着你可以决定某个操作是否需要受到保护，以免被匿名用户访问。默认情况下，操作不受保护，即使未经身份验证的用户也可以调用它们。为了保护操作，你可以使用 `[Authorize]` 属性对其进行修饰。`[Authorize]` 属性能够对用户进行身份验证和授权。

### 注意

身份验证是判断用户是否为其所声称身份的过程。授权则是决定已通过身份验证的用户可以对系统执行哪些操作的过程。授权通常通过所谓的基于角色的安全性来实现。从前面的讨论可以明显看出，授权是在身份验证之后进行的。

在 `Employee Manager` 应用程序中，你需要保护所有参与 CRUD 操作的操作。这些操作包括 `EmployeeManagerController` 的所有操作。因此，请打开 `EmployeeManagerController`，并使用 `[Authorize]` 属性修饰所有操作。列表 3-42 以 `List()` 操作为例进行了展示。

```
[Authorize(Roles = "Manager")]
public IActionResult List()
{
List model = (from e in db.Employees
orderby e.EmployeeID
select e).ToList();
return View(model);
}
```

**列表 3-42**
使用 `[Authorize]` 属性修饰的 `List()` 操作

请注意代码是如何使用来自 `Microsoft.AspNetCore.Authorization` 命名空间的 `[Authorize]` 属性的。它有两个目的。首先，在 `List()` 方法顶部添加 `[Authorize]` 可以保护该操作。其次，`[Authorize]` 属性的 `Roles` 属性被设置为 `Manager`。这意味着只有属于 `Manager` 角色的已通过身份验证的用户才能调用此操作。`Roles` 属性接受一个逗号分隔的字符串，其中包含被授予访问该操作权限的角色。在此示例中，只涉及 `Manager` 角色，但你可以通过逗号分隔轻松指定多个角色。

在前面的讨论中，你在 `EmployeeManagerController` 的所有操作上都添加了 `[Authorize]`。但是，有一种快捷方式。你也可以在控制器类的顶部添加 `[Authorize]`。这样做可以保护控制器的所有操作。列表 3-43 展示了如何实现这一点。

```
[Authorize(Roles = "Manager")]
public class EmployeeManagerController : Controller
{
...
}
```

**列表 3-43**
在 `EmployeeManagerController` 上添加 `[Authorize]`

还有一个属性 `– [AllowAnonymous]` – 允许对底层操作进行匿名访问。例如，考虑一个名为 `Help()` 的假设操作，它在浏览器中显示一个帮助页面，并且不需要安全性。如果控制器添加了 `[Authorize]` 属性，那么 `Help()` 操作也将受到保护。在这种情况下，你可以像这样在 `Help()` 操作顶部添加 `[AllowAnonymous]`：

```
[AllowAnonymous]
public IActionResult Help()
{
...
}
```

### 保护应用程序免受跨站请求伪造攻击

在前面的章节中，你保护了 `Employee Manager` 应用程序免受未经授权的访问。尽管应用程序按预期工作，但在本节中，你将保护它免受跨站请求伪造（`CSRF` 或 `XSRF`）攻击。

### 注意

当恶意 Web 应用程序触发浏览器与另一个信任该浏览器的 Web 应用程序之间的交互时，就会发生跨站请求伪造攻击。要了解有关 `CSRF` 攻击的更多信息，请访问 [`https://docs.microsoft.com/en-us/aspnet/core/security/anti-request-forgery`](https://docs.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)。

考虑 `Employee Manager` 应用程序。假设你通过提供有效的用户名和密码登录了该应用程序。在身份验证过程中颁发的身份验证 Cookie 会在每次请求时在客户端浏览器和服务器之间传递。换句话说，`Employee Manager` 现在信任该浏览器。在 `CSRF` 攻击期间，应用程序与浏览器之间建立的这种信任会被利用。例如，同一浏览器中运行的某个恶意 Web 应用程序可能会在你不知情且未同意的情况下向 `Employee Manager` 发送 CRUD 请求（这可能是通过狡猾的表单提交、自动化脚本或任何此类技术实现的）。由于这些请求包含有效的身份验证 Cookie，因此它们将被 `Employee Manager` 执行。幸运的是，`ASP.NET Core` 提供了一种简单的方法来保护你的 Web 应用程序免受 `CSRF` 攻击。如果你运行该应用程序（你可能需要注释掉 `EmployeeManagerController` 中的 `[Authorize]` 属性，因为你尚未创建用户）并查看浏览器中插入、更新或删除页面的 HTML 源代码，你会发现一个为你自动生成的隐藏表单字段（图 3-19）。

![../images/481875_1_En_3_Chapter/481875_1_En_3_Fig19_HTML.jpg](img/481875_1_En_3_Fig19_HTML.jpg)

图 3-19

由表单标记帮助程序生成的防伪令牌

当表单提交方法为 POST 时，表单标记帮助程序会自动生成此隐藏表单字段。此隐藏表单字段称为防伪令牌。为了免受 CSRF 攻击，你应该在代码中检查所有对操作的 POST 请求是否都包含此由服务器颁发的令牌。为了强制执行此条件，你可以使用 `[ValidateAntiForgeryToken]` 属性。列表 3-44 展示了使用 `[ValidateAntiForgeryToken]` 修饰的 `Register()` 和 `SignIn()` POST 操作。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Register(Register obj)
{
    ...
}
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult SignIn(SignIn obj)
{
    ...
}
```

**列表 3-44** 添加 `[ValidateAntiForgeryToken]` 属性

继续，在 `EmployeeManagerController` 和 `SecurityController` 的所有 POST 操作顶部添加 `[ValidateAntiForgeryToken]` 属性。

## 运行应用程序

Employee Manager 应用程序现已完成。你可以运行该应用程序并检查用户帐户创建、登录、注销和 CRUD 操作是否按预期执行。为了方便起见，下面列出了所涉及的一系列步骤：

1.  运行应用程序，并确保你被带到登录页面。
2.  单击登录页面上的“创建新用户帐户”链接，导航到用户注册页面。
3.  通过输入各种表单字段（例如 UserName 和 Password）来创建新用户帐户。
4.  成功创建帐户后，你将被带到登录页面。
5.  使用你刚刚创建的用户帐户登录。
6.  如果登录成功，你将被带到员工列表页面。
7.  通过添加新员工、修改和删除员工来探索插入、更新和删除操作。
8.  单击页面底部的“注销”按钮，退出系统。
9.  在 SQL Server Management Studio 中打开 Northwind 数据库的 Employees 表，并确认你的数据存在于物理数据库中。
10. 打开 AspNetUsers 和 AspNetRoles 表，查看你在应用程序示例运行期间创建的用户和角色。

## 总结

在本章中，你使用 ASP.NET Core MVC 创建了 Employee Manager 应用程序。你学习了如何创建 Entity Framework Core 模型。你了解了 `DbContext` 和 `DbSet` 类。然后，你添加了 `EmployeeManagerController` 以及用于从数据库中插入、更新和删除员工的多个操作。你使用了 Razor 视图和标记帮助程序来呈现应用程序的用户界面。

一旦 HTML 处理和 CRUD 功能准备就绪，你就继续使用 ASP.NET Core Identity 来保护应用程序。ASP.NET Core Identity 可用于实现用户身份验证和授权。你了解了 `UserManager`、`RoleManager` 和 `SignInManager` 类，以及 `[Authorize]` 属性。

在下一章中，你将使用 ASP.NET Core Razor Pages 构建 Employee Manager 应用程序。