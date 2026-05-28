# 4. ASP.NET Core Razor Pages

在本版本的员工管理系统中，你将使用 ASP.NET Core Razor Pages。用户界面通过 `标记帮助器` 构建，模型验证使用 `数据注解` 执行，数据库 CRUD 操作则通过 `Entity Framework Core` 完成。EF Core 模型采用 `逆向工程技术` 构建，与表结构的映射通过数据注解和 `Fluent API` 共同实现。用户认证与安全机制由 `ASP.NET Core Identity` 提供。具体来说，你将学习：

*   使用 Razor Pages 和标记帮助器构建 Web 用户界面
*   通过逆向工程从现有数据库生成 EF Core 模型
*   使用 ASP.NET Core Identity 异步操作实现身份验证
*   利用异常处理中间件捕获未处理的错误

## 创建 ASP.NET Core Web 应用程序

首先，基于 `空项目模板` 创建一个新的 ASP.NET Core Web 应用程序。将应用程序命名为 `EmployeeManager.RazorPages`，以表明这是该应用程序的 Razor Pages 版本。此操作也会为项目中添加的类设置默认命名空间。

### 注意

你在第 1 章中已学习如何创建新的 ASP.NET Core 项目。为避免重复，此处不再赘述。如需了解如何基于空项目模板创建新的 ASP.NET Core Web 应用程序，请参阅第 1 章。

由于你将使用 EF Core 和 ASP.NET Core Identity，请按照上一章的方法为这些组件添加 NuGet 包。

图 4-1 展示了完成后的 `EmployeeManager.RazorPages` 项目在解决方案资源管理器中的加载情况。

![`../images/481875_1_En_4_Chapter/481875_1_En_4_Fig1_HTML.jpg`](img/481875_1_En_4_Fig1_HTML.jpg)

图 4-1 解决方案资源管理器中的 `EmployeeManager.RazorPages`

此时，你可能还不理解解决方案资源管理器中显示的所有内容，这没关系。只需先了解项目的整体结构和组织方式。在接下来的章节中，你将逐步构建此应用程序。

## 逆向工程 Entity Framework Core 模型

在上一章中，你通过手动创建实体类（`Employee` 和 `Country`）的 POCO 类以及 `DbContext` 类（`AppDbContext`）来构建 EF Core 模型。如果你要为现有数据库（类似我们的示例）构建 EF Core 模型，可以使用逆向工程方法自动创建 EF Core 模型。在这种方法中，EF Core 命令行工具会读取数据库架构，并自动为你生成实体类和 `DbContext`。当然，你可以根据应用程序需求修改生成的类以进行微调。

### 注意

要使用 EF Core 命令行工具，你需要安装 `dotnet-ef` 工具，并在项目中添加 `Microsoft.EntityFrameworkCore.Design` NuGet 包。相关详细信息可参阅上一章。

在本节中，你将使用逆向工程方法创建 EF Core 模型。让我们看看如何操作。

打开 Visual Studio 开发人员命令提示符，导航到项目根文件夹。然后在命令提示符下执行以下命令：

```
dotnet ef dbcontext scaffold "Server=.;Database=Northwind;Integrated Security=true;" Microsoft.EntityFrameworkCore.SqlServer -o Models -c AppDbContext -t Employees -t Countries
```

这里，你使用 EF Core 的 `scaffold` 命令来生成 `DbContext` 类和实体类。该命令需要数据库连接字符串和数据提供程序名称。连接字符串指向 Northwind 数据库。请根据你的开发环境修改连接字符串。由于你使用的是 SQL Server，因此提供程序指定为 `Microsoft.EntityFrameworkCore.SqlServer`。

`-o` 选项用于指定输出文件夹，所有类文件将放置在此文件夹中。在此示例中，你将输出存储在项目根目录下的 `Models` 文件夹中。如果该文件夹不存在，命令会自动创建。`-c` 选项指定生成的 `DbContext` 类的名称。在本例中，`DbContext` 类被命名为 `AppDbContext`。`-t` 选项用于指定要逆向工程的表名，其对应的实体类将被生成。在此示例中，我们要求工具逆向工程 `Employees` 和 `Countries` 表。如果不指定 `-t` 开关，则会生成数据库中所有表的实体类。

图 4-2 显示了运行命令后生成的类。

![`../images/481875_1_En_4_Chapter/481875_1_En_4_Fig2_HTML.jpg`](img/481875_1_En_4_Fig2_HTML.jpg)

图 4-2 使用逆向工程生成 EF Core 模型

让我们快速检查这些类文件的内容。打开 `Countries` 类，你应该会看到类似清单 4-1 的内容。

```
public partial class Countries
{
    public int CountryId { get; set; }
    public string Name { get; set; }
}
```

清单 4-1 `Countries` 实体类

请注意，类名是 `Countries`——与数据库表名相同。`Countries` 类被标记为 `partial`。同时，`CountryId` 和 `Name` 属性是根据 `Countries` 表的列名生成的。

现在打开 `Employees` 类查看其内容。清单 4-2 展示了 `Employees` 类的部分内容。

```
public partial class Employees
{
    public Employees()
    {
        InverseReportsToNavigation = new HashSet<Employees>();
    }
    public int EmployeeId { get; set; }
    public string LastName { get; set; }
    public string FirstName { get; set; }
    public string Title { get; set; }
    public string TitleOfCourtesy { get; set; }
    public DateTime? BirthDate { get; set; }
    public DateTime? HireDate { get; set; }
    ...
    ...
}
```

清单 4-2 `Employees` 实体类

`Employees` 类被标记为 `partial`，并根据 `Employees` 表的列包含多个属性。请注意，`BirthDate` 和 `HireDate` 列允许 NULL 值，因此它们的类型为 `DateTime?`。

`Countries` 和 `Employees` 类没有使用数据注解来映射底层表和列。这是因为该工具默认使用 Fluent API 来执行所需的映射。

### 注意

Entity Framework Core 的 Fluent API 是一种用于配置实体类的技术。Fluent API（流畅接口）通过方法链来执行一系列操作，最终得到配置结果。

要了解如何使用 Fluent API 进行映射，请打开 `AppDbContext` 类并找到重写的 `OnModelCreating()` 方法。在这里，您会看到一系列链式调用的方法，它们配置了 `Countries` 和 `Employees` 实体类。清单 4-3 展示了 `OnModelCreating()` 方法的一部分。

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    ...
    modelBuilder.Entity<Countries>(entity =>
    {
        entity.HasKey(e => e.CountryId)
            .HasName("PK__country__3213E83F562F253C");
        entity.Property(e => e.CountryId).HasColumnName("CountryID");
        entity.Property(e => e.Name)
            .IsRequired()
            .HasMaxLength(80)
            .IsUnicode(false);
    });
    ...
    ...
}
```

清单 4-3 `OnModelCreating()` 包含 Fluent API 调用

本书不会深入探讨 Fluent API 代码的细节。只需知道这是一种配置实体类的方式即可。

您刚刚使用逆向工程生成了使用 Fluent API 进行映射和配置的 EF Core 模型。如果您想使用数据注解（Data Annotations）而不是 Fluent API，该怎么办？幸运的是，您可以在搭建基架时指定使用数据注解，如下所示：

```
> dotnet ef dbcontext scaffold
"Server=.;Database=Northwind;Integrated Security=true;"
Microsoft.EntityFrameworkCore.SqlServer
-o Models
-c AppDbContext
-t Employees
-t Countries
--data-annotations
```

这次，您在命令中添加了 `--data-annotations`。这会指示工具使用数据注解而非 Fluent API 来配置实体类。
运行上述命令，并再次在 Models 文件夹中生成类。让我们观察这次生成的代码。清单 4-4 展示了工具生成的 `Countries` 类。

```
public partial class Countries
{
    [Column("CountryID")]
    public int CountryId { get; set; }
    [Required]
    [StringLength(80)]
    public string Name { get; set; }
}
```

**清单 4-4** `Countries` 类使用数据注解

如您所见，`Countries` 类现在使用了诸如 `[Column]`、`[Required]` 和 `[StringLength]` 等数据注解。
现在打开 `Employees` 实体类查看其内容（清单 4-5 展示了其中一部分）。

```
public partial class Employees
{
    public Employees()
    {
        InverseReportsToNavigation = new HashSet();
    }
    [Key]
    [Column("EmployeeID")]
    public int EmployeeId { get; set; }
    [Required]
    [StringLength(20)]
    public string LastName { get; set; }
    [Required]
    [StringLength(10)]
    public string FirstName { get; set; }
    ...
    ...
}
```

**清单 4-5** `Employees` 类使用数据注解

为了使 Razor Pages 版本与 MVC 版本紧密匹配，您将继续使用数据注解而非 Fluent API。

### 注意

诸如 `[Required]` 和 `[StringLength]` 等数据注解会参与 UI 级别的验证。如果您使用 Fluent API，则需要使用其他替代技术（例如 Fluent Validation）来处理 UI 级别的验证。Fluent Validation 是一个 .NET 的第三方验证库，它使用流畅接口来构建验证规则。您可以在 `https://fluentvalidation.net` 上了解更多关于 Fluent Validation 的信息。

但是，您需要修改生成的 `Countries` 和 `Employees` 类。因此，请对生成的类执行以下更改：

*   将 `Countries` 类（及文件名）更改为 `Country`，并确保它包含所有数据注解和验证错误消息。
*   将 `Employees` 类（及文件名）更改为 `Employee`，并仅保留以下属性：`EmployeeID`、`FirstName`、`LastName`、`Title`、`BirthDate`、`HireDate`、`Country` 和 `Notes`。同时，确保它包含所有数据注解和验证错误消息。
*   打开 `AppDbContext` 类，将 `DbSet` 定义更改为使用 `Country` 和 `Employee` 类。
*   从 `AppDbContext` 类中移除 `OnConfiguring()` 和 `OnModelCreating()` 方法。

完成这些更改后，您的 EF Core 模型将与之前的版本完全相同（请参阅上一章中 ASP.NET Core MVC 版本的 Employee Manager）。如您所见，逆向工程技术帮助您快速生成了 EF Core 模型。尽管您通常需要对生成的模型进行微调，但如果模型包含许多实体类，它可以为您节省大量时间。
至此，本示例所需的 EF Core 模型已完成。

## 创建 Pages 和 EmployeeManager 文件夹

ASP.NET Core Razor Pages 提供了一种以页面为中心的编程模型。页面（`.cshtml`）及其页面模型（`.cs`）存储在 `Pages` 文件夹下。您可以进一步将 Razor Pages 组织到不同的子文件夹中。默认情况下，文件夹结构也控制着访问页面的 URL。例如，位于 `Pages` 文件夹下的名为 `Page1.cshtml` 的 Razor Page 可以通过 `/Page1` 访问，而位于 `Pages` ➤ `MyFolder` 文件夹下的名为 `Page2` 的页面则可以通过 `/MyFolder/Page2` 访问。
在项目根文件夹下创建一个名为 `Pages` 的文件夹。同时在 `Pages` 文件夹下添加 `EmployeeManager` 子文件夹。所有涉及 CRUD 操作的文件都存储在 `EmployeeManager` 子文件夹下。此时，您的解决方案资源管理器应类似于图 4-3。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig3_HTML.jpg](img/481875_1_En_4_Fig3_HTML.jpg)

**图 4-3** 添加 `Pages` 和 `EmployeeManager` 文件夹

## 添加 `_ViewImports` 文件

在接下来的章节中，您将使用 ASP.NET Core 标记助手（Tag Helpers）来渲染用户界面元素，例如表单、表单字段和超链接。为了使用标记助手，您需要在项目中启用它们。这可以通过 `_ViewImports.cshtml` 文件来完成。因此，请在 `Pages` 文件夹中添加一个 `_ViewImports.cshtml` 文件。然后，在 `_ViewImports.cshtml` 文件中写入以下内容：

```
@using EmployeeManager.RazorPages
@using EmployeeManager.RazorPages.Pages
@using EmployeeManager.RazorPages.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

上述代码对您来说应该很熟悉，因为您在 MVC 版本的 Employee Manager 中使用过它。这里，命名空间有所不同，并且随着您的深入，您还会添加更多命名空间。

## 显示员工列表

要显示员工列表（图 4-4），你需要在 `EmployeeManager` 文件夹下创建一个名为 `List.cshtml` 的 Razor 页面。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig4_HTML.jpg](img/481875_1_En_4_Fig4_HTML.jpg)

**图 4-4** `List.cshtml` 显示员工列表

要添加此页面，请右键单击 `EmployeeManager` 文件夹，打开“添加新项”对话框。然后从列表中选择“Razor 页面”，并将页面命名为 `List.cshtml`（图 4-5）。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig5_HTML.jpg](img/481875_1_En_4_Fig5_HTML.jpg)

**图 4-5** 添加 Razor 页面

添加完成后，你会发现与该 Razor 页面关联的两个文件：`List.cshtml` 和 `List.cshtml.cs`（图 4-6）。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig6_HTML.jpg](img/481875_1_En_4_Fig6_HTML.jpg)

**图 4-6** Razor 页面和页面模型文件

`List.cshtml` 是一个 Razor 文件，包含 UI 标记和代码。`List.cshtml.cs` 是页面模型类文件，通常包含属性和页面处理程序方法。
在 IDE 中打开 `List.cshtml.cs`，并编写清单 4-6 所示的代码。

# 员工列表页面

清单 4-6 展示了页面模型类 `ListModel` 的代码，它包含 `OnGet()` 页面处理程序。

```csharp
public class ListModel : PageModel
{
    private readonly AppDbContext db = null;
    public List<Employee> Employees { get; set; }
    public ListModel(AppDbContext db)
    {
        this.db = db;
    }
    public void OnGet()
    {
        this.Employees = (from e in db.Employees orderby e.EmployeeID select e).ToList();
    }
}
```

`List.cshtml.cs` 文件包含一个名为 `ListModel` 的类，它继承自 `PageModel` 类（`Microsoft.AspNetCore.Mvc.RazorPages` 命名空间）。`ListModel` 类包含一个类型为 `AppDbContext` 的成员变量。`AppDbContext` 通过构造函数注入，并存储在此成员变量中。

`Employees` 属性旨在保存数据库中所有 `Employee` 实体的列表。在渲染员工列表时，可以从 `List.cshtml` 页面访问 `Employees` 页面模型属性。

`Employees` 属性在 `OnGet()` 方法内赋值。`OnGet()` 被称为页面处理程序，用于处理对该页面的 GET 请求。如果要处理 POST 请求，则需要创建 `OnPost()` 页面处理程序方法（你将在插入、更新和删除页面中执行此操作）。

在 `OnGet()` 内部，代码选择所有 `Employee` 实体并将它们存储到一个 `List` 中。

现在，打开 `List.cshtml` 文件，并将清单 4-7 中的代码写入其中。

清单 4-7 展示了 `List.cshtml` 如何渲染员工列表。

```cshtml
@page
@model ListModel
员工列表
@TempData["Message"]
插入

员工 ID | 名 | 姓 | 职位 | 操作
--- | --- | --- | --- | ---
@foreach (var item in Model.Employees)
{
    <tr>
        <td>@item.EmployeeID</td>
        <td>@item.FirstName</td>
        <td>@item.LastName</td>
        <td>@item.Title</td>
        <td>
            <a asp-page="./Update" asp-route-id="@item.EmployeeID">更新</a> |
            <a asp-page="./Delete" asp-route-id="@item.EmployeeID">删除</a>
        </td>
    </tr>
}
```

`List.cshtml` 以 `@page` 指令开头。`@page` 指令将该文件标记为 Razor 页面，并且应该是文件的第一行。`@page` 指令之后是 `@model` 指令，它指定此 Razor 页面的页面模型类（`ListModel`）。

在页面标题下方，输出了 `TempData["Message"]`。`TempData["Message"]` 在删除操作期间设置，当你创建删除 Razor 页面时，它将被清除。

一个锚点标签助手会渲染一个指向“插入新员工”Razor 页面的超链接。锚点标签助手的 `asp-page` 属性指向要导航到的 Razor 页面。

员工数据在 `<table>` 中渲染。一个 for 循环遍历员工列表。请注意如何使用 Razor 页面的 `Model` 属性访问 `Employees` 页面模型属性。然后代码输出 `EmployeeID`、`FirstName`、`LastName` 和 `Title` 属性以生成各个表格行。

在每行的末尾，有两个超链接：“更新”和“删除”。它们使用锚点标签助手渲染。`asp-page` 和 `asp-route-id` 属性分别指向目标 Razor 页面（“更新现有员工”和“删除现有员工”页面）和 `EmployeeID`。

至此，列表 Razor 页面就完成了。

# 插入新员工

在员工列表页面上点击“插入”链接，会跳转到另一个页面，您可以在该页面插入新员工（图 3-7）。

![插入新员工页面](img/481875_1_En_4_Fig7_HTML.jpg)

图 3-7：插入新员工

要创建此页面，请将 `Insert.cshtml` Razor 页面添加到 `Pages` ➤ `EmployeeManager` 文件夹。然后打开其页面模型类文件 – `Insert.cshtml.cs` – 并编写清单 4-8 中的代码。

清单 4-8 展示了 `InsertModel` 的成员变量和属性。

```csharp
public class InsertModel : PageModel
{
    private readonly AppDbContext db = null;
    public string Message { get; set; }
    [BindProperty]
    public Employee Employee { get; set; }
    public List<SelectListItem> Countries { get; set; }
    public InsertModel(AppDbContext db)
    {
        this.db = db;
    }
    public void FillCountries()
    {
        List<SelectListItem> countries = (from c in db.Countries
            select new SelectListItem()
            { Text = c.Name,
              Value = c.Name }).ToList();
        this.Countries = countries;
    }
    // ...
}
```

该代码声明了一个类型为 `AppDbContext` 的变量 `db`。`AppDbContext` 通过构造函数注入并存储到此变量中。`Message` 字符串属性表示在插入新员工后要向用户显示的成功或错误消息。

请注意 `Employee` 属性。它使用了 `[BindProperty]` 特性进行修饰。`[BindProperty]` 特性表示所考虑的属性将通过模型绑定获取其值。在插入新员工时，您填写各种表单字段并单击“保存”按钮以 POST 这些值。此时，由于 `[BindProperty]` 特性的存在，表单字段值会被映射到 `Employee` 的属性。

`Countries` 属性持有一个 `List<SelectListItem>`，用于在“国家/地区”下拉列表中显示。`Countries` 属性通过一个辅助方法 `FillCountries()` 进行赋值。

`FillCountries()` 方法查询 `Countries` 表并检索所有国家/地区。这些国家/地区被填充到 `SelectListItem` 对象的 `List` 中，以便它们可以在 Select 标记帮助程序中进行显示。

现在，将 `OnGet()` 和 `OnPost()` 页面处理程序添加到页面模型类中，如清单 4-9 所示。

清单 4-9 展示了 `OnGet()` 和 `OnPost()` 页面处理程序。

```csharp
public void OnGet()
{
    FillCountries();
}

public void OnPost()
{
    FillCountries();
    if (ModelState.IsValid)
    {
        try
        {
            db.Employees.Add(Employee);
            db.SaveChanges();
            Message = "员工插入成功！";
        }
        catch(DbUpdateException ex1)
        {
            Message = ex1.Message;
            if(ex1.InnerException!=null)
            {
                Message += " : " + ex1.InnerException.Message;
            }
        }
        catch(Exception ex2)
        {
            Message = ex2.Message;
        }
    }
}
```

当通过单击“插入”链接首次请求页面时，会调用 `OnGet()` 页面处理程序。它只是调用 `FillCountries()` 辅助方法来准备国家/地区列表。

`OnPost()` 页面处理程序在 POST 请求时被调用。在此示例中，当您点击“保存”按钮时，`<form>` 会执行 POST 操作。在内部，您再次调用 `FillCountries()`。代码检查 `ModelState` 对象的 `IsValid` 属性，以确认所有模型验证是否成功。如果模型验证成功，代码将尝试插入新员工。

这是通过调用 `AppDbContext` 的 `Add()` 方法并提供 `Employee` 对象来完成的。请回想一下，返回此对象的 `Employee` 属性是通过模型绑定填充的。`Add()` 方法将新的 `Employee` 添加到 `Employees` `DbSet` 中。`SaveChanges()` 方法将更改持久化到数据库。一条成功消息被设置到 `Message` 属性中，并呈现在页面上。

整个数据访问代码被包裹在一个`try-catch`块中。如果数据库操作因某种原因失败，EF Core 会引发`DbUpdateException`异常。`InnerException`属性提供了更具体的错误信息。然后，错误消息被存储在`Message`属性中并显示给用户。此处，代码向最终用户显示了实际的错误消息。在更实际的情况下，您可能希望向用户显示一条友好的消息，并将实际错误记录到日志文件中。

现在您已经了解了页面模型的构成，让我们看看 UI 标记和代码是什么样的。清单 4-10 展示了`Insert.cshtml`文件的骨架。

```
@page
@model InsertModel
插入新员工
@Model.Message

...
...

返回员工列表
清单 4-10
Insert.cshtml 的骨架
```

`Insert.cshtml`以`@page`指令开头。`@page`指令后面是`@model`指令，它将页面模型设置为`InsertModel`。来自页面模型`Message`变量的成功或错误消息通过`Model`对象输出。

请注意表单标记帮助程序。它仅将`method`属性设置为`POST`。这是因为默认情况下，表单会提交到同一个 Razor 页面。在这种情况下，单击“保存”按钮后，表单将提交到`Insert` Razor 页面；并且由于表单的`method`是`POST`，因此将使用`OnPost()`页面处理程序来处理它。

`<table>`元素包裹了所有表单字段。此标记与应用程序的 MVC 版本非常相似。清单 4-11 显示了表单的一部分供您理解。

```

:

...
...
:

请选择

清单 4-11
使用标记帮助程序呈现的表单字段
```

各种标记帮助程序（例如输入标记帮助程序和验证消息标记帮助程序）的用法应该看起来很熟悉。但是，请注意`asp-for`属性被设置为`Employee`页面模型属性的相应属性。例如，`FirstName`文本框的`asp-for`属性被设置为`Employee.Firstname`。同样，国家/地区下拉列表的`asp-items`属性被设置为`Model`对象的`Countries`属性。

为简洁起见，此处未给出`Insert.cshtml`的完整标记。您可以从代码下载中获取`Insert.cshtml`文件，并完成其余的表单字段。

在页面底部，有一个“返回员工列表”链接。此链接是使用定位点标记帮助程序生成的。

## 更新现有员工

在员工列表页面上，每个员工行都包含“更新”和“删除”链接。点击“更新”链接会跳转到员工更新页面，该页面会显示该员工的现有详细信息以供编辑（图 4-8）。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig8_HTML.jpg](img/481875_1_En_4_Fig8_HTML.jpg)

图 4-8 更新现有员工

“更新现有员工”页面与“插入新员工”页面类似，区别在于各个控件的值现在已填充了被修改员工的详细信息。作为主键的`EmployeeID`不可修改。

为了完成此页面，你需要一个名为`Update.cshtml`的 Razor 页面。因此，请将`Update.cshtml`添加到`Pages ➤ EmployeeManager`文件夹。然后打开`UpdateModel`类（`Update.cshtml.cs`）并编写清单 4-12 所示的代码。

```
public class UpdateModel : PageModel
{
private readonly AppDbContext db = null;
[BindProperty]
public Employee Employee { get; set; }
public List Countries { get; set; }
public string Message { get; set; }
public bool DataFound { get; set; } = true;
public UpdateModel(AppDbContext db)
{
this.db = db;
}
...
...
}
清单 4-12
UpdateModel 成员
```

这段代码与`InsertModel`类非常相似，只是声明了一个布尔属性`DataFound`。如果在数据库中找不到请求的`EmployeeID`，则此属性被赋值为`false`。相应地，会向用户显示一条错误消息。

虽然清单中未显示，但`FillCountries()`方法会用国家/地区列表填充`Countries`属性。你可以从`InsertModel`类中复制`FillCountries()`辅助方法。

当通过点击某个员工的“更新”链接访问更新页面时，会调用`OnGet()`处理程序。清单 4-13 展示了此页面处理程序。

```
public void OnGet(int id)
{
FillCountries();
Employee = db.Employees.Find(id);
if (Employee == null)
{
this.DataFound = false;
this.Message = "未找到 EmployeeID。";
}
else
{
this.DataFound = true;
this.Message = "";
}
}
清单 4-13
UpdateModel 中的 OnGet() 页面处理程序
```

`OnGet()`处理程序有一个`id`参数。它是从路由传递过来的`EmployeeID`。在内部，代码调用`FillCountries()`来用国家/地区列表填充`Countries`属性。然后使用`Employees` DbSet的`Find()`方法来查找指定的员工。如果找不到该员工，则`Find()`方法返回`null`，并将`DataFound`属性设置为`false`。同时，在`Message`页面模型变量中设置一条错误消息。

如果找到员工，则将`DataFound`属性设置为`true`，并清除`Message`。

当用户点击“保存”按钮时，会调用`OnPost()`页面处理程序。此页面处理程序如清单 4-14 所示。

```
public void OnPost()
{
FillCountries();
if (ModelState.IsValid)
{
try
{
db.Employees.Update(Employee);
db.SaveChanges();
Message = "员工更新成功！";
}
catch (DbUpdateException ex1)
{
Message = ex1.Message;
if (ex1.InnerException != null)
{
Message += " : " + ex1.InnerException.Message;
}
}
catch (Exception ex2)
{
Message = ex2.Message;
}
}
}
清单 4-14
UpdateModel 的 OnPost() 页面处理程序
```

`OnPost()`处理程序更新`Employees` DbSet中的员工，并将更改持久化到数据库。这是通过使用`Update()`和`SaveChanges()`方法完成的。为了进行错误处理，更新操作被包裹在`try-catch`块中。

至此，`UpdateModel`类就完成了。现在打开`Update.cshtml`文件并编写清单 4-15 所示的骨架代码。

```
@page "{id:int}"
@model UpdateModel
更新现有员工
@Model.Message
@if (Model.DataFound)
{

...

}
清单 4-15
Update.cshtml 的骨架
```

请注意用粗体标记的代码。这次，`@page`指令包含一个名为`id`的路由参数。该参数出现在双引号内，并用`{`和`}`括起来。`id`路由参数还有一个路由约束，指定`id`必须是一个整数值。

`if`块检查`DataFound`属性。仅当`DataFound`为`true`时，才会渲染表单和表单字段。

表单的内容与`Insert.cshtml`非常相似，因此此处不详细讨论。你可以从本书的代码下载中获取完整的`Update.cshtml`。

## 删除现有员工

当用户在员工列表页面中点击某个员工记录的“删除”链接时，会显示一个确认页面，警告用户即将删除该员工。一旦用户确认删除，该员工就会从数据库中被删除。图 4-9 显示了为某个员工显示的删除确认页面。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig9_HTML.jpg](img/481875_1_En_4_Fig9_HTML.jpg)

图 4-9 确认删除员工

## 实现删除功能

为了实现删除功能，你需要一个名为 `Delete.cshtml` 的 Razor 页面。因此，请将其添加到 `Pages ➤ EmployeeManager` 文件夹。`DeleteModel` 类在许多方面与更新页面类似。`OnGet()` 处理程序与 `UpdateModel` 类的完全相同。你可以从之前的代码中复制成员和 `OnGet()` 处理程序。

`OnPost()` 处理程序从数据库中删除员工，如清单 4-16 所示。

```
public IActionResult OnPost()
{
Employee emp = db.Employees.Find(Employee.EmployeeID);
try
{
db.Employees.Remove(emp);
db.SaveChanges();
TempData["Message"] = "员工删除成功！";
return RedirectToPage("/EmployeeManager/List");
}
catch (DbUpdateException ex1)
{
Message = ex1.Message;
if (ex1.InnerException != null)
{
Message += " : " + ex1.InnerException.Message;
}
}
catch (Exception ex2)
{
Message = ex2.Message;
}
return Page();
}
清单 4-16
DeleteModel 的 OnPost() 页面处理程序
```

在 `OnPost()` 内部，代码尝试从 `DbSet` 中查找员工，并使用 `Remove()` 方法将其移除。调用 `SaveChanges()` 会从数据库中删除该员工。删除员工后，代码将一条成功消息存储在 `TempData` 中，并使用 `RedirectToPage()` 方法重定向到列表页面。请注意，`OnPost()` 的返回类型是 `IActionResult`，因为 `RedirectToPage()` 返回 `RedirectToPageResult` 对象。此外，在最后一个 catch 块之后，代码调用了 `Page()`，它返回一个 `PageResult` 对象。这会在浏览器中渲染当前页面。

现在 `DeleteModel` 类已经完成，在 IDE 中打开 `Delete.cshtml` 页面并编写清单 4-17 所示的骨架代码。

```
@page "{id}"
@model DeleteModel
删除现有员工

警告：您即将删除一条员工记录！

@if (Model.DataFound)
{

 :

@Model.Employee.EmployeeID

...

}
清单 4-17
Delete.cshtml 的骨架
```

删除页面也在 `@page` 指令中定义了 `id` 路由参数。`DataFound` 属性为 true。由于删除页面没有任何数据输入控件，`EmployeeID` 会以隐藏表单字段的形式输出。这样，当你点击“删除”按钮时，模型绑定将填充 Employee 页面属性的 `EmployeeID` 属性。用于显示现有员工详细信息的 `<div>` 是基于 `Model.Employee` 属性生成的，为简洁起见，此处不讨论。你可以从本书的代码下载中获取 `Delete.cshtml` 的完整代码。

## 添加 Razor 布局和视图起始页

Employee Manager 的 Razor Pages 版本也需要一个布局文件和 `_ViewStart.cshtml`，这与该应用的 MVC 版本类似。两者的标记和代码非常相似，因此此处仅讨论差异部分。

请继续在 `Pages` 文件夹下添加 `Shared` 文件夹。然后在 `Shared` 文件夹中添加 `_Layout.cshtml`。同时将 `_ViewStart.cshtml` 文件放置在 `Pages` 文件夹下。图 4-10 在解决方案资源管理器中展示了这些文件。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig10_HTML.jpg](img/481875_1_En_4_Fig10_HTML.jpg)

**图 4-10**

`_Layout.cshtml` 和 `_ViewStart.cshtml`

代码清单 4-18 展示了“退出登录”按钮的呈现方式。

```
@if (User.Identity.IsAuthenticated)
{
您已登录为 @User.Identity.Name

退出登录

}
代码清单 4-18
呈现“退出登录”按钮
```

如您所见，表单标记帮助程序被配置为使用 `asp-page` 属性将表单提交到 SignOut 页面。SignOut 页面仅处理 POST 操作并重定向到 SignIn 页面。SignOut 页面将在本章后面讨论。

## 客户端验证、样式表和 appsettings.json

为 Razor Pages 启用客户端验证的过程与 Employee Manager 的 MVC 版本完全相同。因此，只需将 `Scripts` 文件夹放置在 `wwwroot` 下，并包含所需的 jQuery 文件，同时确保在 `_Layout.cshtml` 中使用 `<script>` 标签引用它们。

`Site.css` 包含各个页面使用的 CSS 类和样式。`appsettings.json` 存储数据库连接字符串。只需从应用的 MVC 版本中复制 `Site.css` 和 `appsettings.json`，并分别将它们放置在 `wwwroot/Styles` 和项目根文件夹下。

## 配置应用程序启动和错误处理

为 ASP.NET Core Razor Pages 应用程序配置启动的方式与该应用的 MVC 版本非常相似。因此，此处不讨论所有配置步骤。您可以从本书的代码下载中获取完整的 `Startup.cs`。

### 注意

在本节中，您将学习一些异常处理技术。虽然这些技术是针对 Razor Pages 讨论的，但它们也适用于 MVC 应用程序。我鼓励您在完成本章讨论的 Razor Pages 版本后，在应用的 MVC 版本中实现它们。

如果您查看 `Startup` 类的 `ConfigureServices()` 方法，您会注意到代码清单 4-19 中所示的代码。

```
public void ConfigureServices(IServiceCollection services)
{
services.AddRazorPages()
.AddRazorPagesOptions(options =>
{
options.Conventions
.AddPageRoute("/EmployeeManager/List", "");
});
...
...
}
代码清单 4-19
设置应用程序的默认页面
```

`AddRazorPages()` 方法向 DI 框架注册与 Razor Pages 相关的服务。

回想一下，我们将与 CRUD 相关的页面存储在 `Pages/EmployeeManager` 文件夹下。Razor Pages 将 `Pages` 文件夹下的 `Index.cshtml` 视为应用程序的默认页面。您希望更改此设置，并将 `/EmployeeManager/List` 页面设为默认页面。这是通过 `AddRazorPagesOptions()` 方法完成的。Conventions 对象的 `AddPageRoute()` 方法接受一个页面名称及其路由。空字符串表示应用程序的默认页面。

现在，转到 `Configure()` 方法。在那里您会找到两个调用：

```
app.UseStatusCodePagesWithReExecute("/Error","?code={0}");
app.UseExceptionHandler("/Error");
```

这些调用向请求管道添加了异常处理中间件组件。`UseStatusCodePagesWithReExecute()` 方法添加了状态代码页面中间件。此中间件用于处理与 HTTP 相关的错误，例如“页面未找到”（状态代码 404）。`UseStatusCodePagesWithReExecute()` 方法的第一个参数是要显示的错误页面（本例中为 `/Error`），第二个参数用于通过查询字符串将状态代码传递给页面。在此示例中，状态代码将通过名为 `code` 的查询字符串变量传递给错误页面。`{0}` 将被实际的状态代码（例如 404）替换。

接下来，代码还使用 `UseExceptionHandler()` 方法添加了异常处理中间件。异常处理中间件会捕获任何未处理的异常，并将控制权交给指定的页面（本例中为 `/Error`）。

要创建这些异常处理中间件组件使用的错误页面，请在 `Pages` 文件夹中添加一个名为 `Error.cshtml` 的新 Razor 页面。代码清单 4-20 显示了此页面的 `ErrorModel` 类。

## 添加 ASP.NET Core Identity 支持

在上一章中，您为 Employee Manager 应用的 MVC 版本添加了 ASP.NET Core Identity 支持。在本章中，您将为 Razor Pages 版本添加支持。虽然添加 ASP.NET Core Identity 支持的过程非常相似，但存在一些差异，如下所列：

*   用户注册、登录和注销现在由 Razor Pages 处理。

*   ASP.NET Core Identity 以异步方式使用，Razor Pages 异步调用各种方法。

    **注意** 许多现代 Web 应用程序更倾向于异步编程模型而非同步模型。对异步编程模型优势的详细讨论超出了本书的范围。可以说，在涉及数据库访问、Web 服务调用和其他 I/O 操作的许多情况下，异步编程可以提供性能和可伸缩性优势。

为简洁起见，以下各节仅讨论实现中的差异。本章的源代码下载包含完整的代码。您也可以参考 Employee Manager 的 MVC 版本以复习常见的实现细节。

### 添加 AppIdentityUser、AppIdentityRole 和 AppIdentityDbContext 类

Employee Manager 的 Razor Pages 版本同样需要 `AppIdentityUser`、`AppIdentityRole` 和 `AppIdentityDbContext` 类才能运行。这些类与 MVC 版本完全相同。你可以从本章的源代码或 MVC 版本中获取它们。

这些类位于项目根目录下的 Security 文件夹内（图 4-11）。如果从应用程序的 MVC 版本中复制它们，请确保根据 Razor Pages 项目的命名空间更改其命名空间。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig11_HTML.jpg](img/481875_1_En_4_Fig11_HTML.jpg)

图 4-11 AppIdentityDbContext、AppIdentityUser 和 AppIdentityRole 类

### 添加 ASP.NET Core Identity 配置和数据库表

在 Employee Manager 的 MVC 版本中，你在 `Startup` 类中添加了某些特定于 ASP.NET Core Identity 的配置。在 `ConfigureServices()` 中，你使用了诸如 `AddIdentity()`、`AddEntityFrameworkStores()` 和 `ConfigureApplicationCookie()` 等方法。在 `Configure()` 中，你使用 `UseAuthentication()` 和 `UseAuthorization()` 方法添加了身份验证和授权中间件。这些方法调用在 Razor Pages 版本中也完全相同，此处不再赘述。

除了上述启动配置之外，你还需要配置 Northwind 数据库以存储用户和角色。在开发 Employee Manager 的 MVC 版本时，你已经完成了此操作。如果你清理了数据库，请确保执行与之前相同的命令来创建必要的数据库表。

### 向 Pages 文件夹添加 Security 子文件夹

对于 Employee Manager 的 Razor Pages 版本，用户注册、登录和注销由相应的 Razor Pages 处理。这些 Razor Pages 存储在 Pages 文件夹的子文件夹下。因此，请在 Pages 文件夹下创建一个名为 Security 的子文件夹。图 4-12 显示了在完成以下各节后，包含所需 Razor Pages 的 Security 文件夹。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig12_HTML.jpg](img/481875_1_En_4_Fig12_HTML.jpg)

图 4-12 Security 子文件夹包含与安全相关的 Razor Pages

如您所见，Security 文件夹包含三个 Razor Pages，即 `Register.cshtml`、`SignIn.cshtml` 和 `SignOut.cshtml`。您将在接下来的章节中开发这些页面。

### 创建用户注册页面

用户注册页面允许您创建用户帐户。然后，您可以使用创建的帐户登录系统（图 4-13）。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig13_HTML.jpg](img/481875_1_En_4_Fig13_HTML.jpg)

图 4-13 用户注册页面

要创建用户注册页面，您需要在 Models 文件夹中有一个 `Register` 类，并在 Pages ➤ Security 文件夹下有一个名为 `Register` 的 Razor Page。

您可以从本书的源代码或应用程序的 MVC 版本中获取 `Register` 类，并将其放置在 Models 文件夹下。然后，在 Pages ➤ Security 文件夹中添加一个名为 `Register.cshtml` 的新 Razor Page。

接下来，在 IDE 中打开 `Register.cshtml.cs` 页面模型类，并编写如代码清单 4-22 所示的代码。

```csharp
public class RegisterModel : PageModel
{
    [BindProperty]
    public Register RegisterData { get; set; }
    private readonly UserManager userManager;
    private readonly RoleManager roleManager;
    public RegisterModel(UserManager userManager,
                         RoleManager roleManager)
    {
        this.userManager = userManager;
        this.roleManager = roleManager;
    }
}
// 代码清单 4-22
// 注入 UserManager 和 RoleManager
```

代码首先声明了 `RegisterData` 属性。`RegisterData` 属性的类型是 `Register`，并标记了 `[BindProperty]` 特性。由于 `[BindProperty]` 特性，`RegisterData` 会参与模型绑定，表单数据将映射到其属性。

然后，代码声明了两个类型分别为 `UserManager<TUser>` 和 `RoleManager<TRole>` 的变量。`UserManager<TUser>` 和 `RoleManager<TRole>` 对象被注入到页面模型的构造函数中，并存储到这些变量中。`userManager` 和 `roleManager` 在 POST 页面处理程序中使用。

当用户点击表单上的“创建”按钮时，会调用 POST 页面处理程序，如代码清单 4-23 所示。

```
public async Task OnPostAsync()
{
    if (ModelState.IsValid)
    {
        if (!await roleManager.RoleExistsAsync("Manager"))
        {
            AppIdentityRole role = new AppIdentityRole();
            role.Name = "Manager";
            role.Description = "Can perform CRUD operations.";
            IdentityResult roleResult = await roleManager.
                CreateAsync(role);
        }
        AppIdentityUser user = new AppIdentityUser();
        user.UserName = RegisterData.UserName;
        user.Email = RegisterData.Email;
        user.FullName = RegisterData.FullName;
        user.BirthDate = RegisterData.BirthDate;
        IdentityResult result = await userManager.CreateAsync
            (user, RegisterData.Password);
        if (result.Succeeded)
        {
            await userManager.AddToRoleAsync(user, "Manager");
            return RedirectToPage("/Security/SignIn");
        }
        else
        {
            ModelState.AddModelError("", "Invalid user details!");
        }
    }
    return Page();
}
```

代码清单 4-23 注册页面的 `OnPostAsync()` 页面处理程序

请仔细观察代码。虽然它看起来与你在应用程序的 MVC 版本中使用的代码相似，但存在一些差异。

首先，POST 处理程序的名称为 `OnPostAsync()`，并标记了 C# 的 `async` 关键字。这表明它是一个异步方法，并使用了 C# 的 `async`-`await` 模式。

### 注意

关于 C# 的异步编程和 `async`/`await` 关键字的讨论超出了本书的范围。如果你不熟悉这些概念，请考虑阅读 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/)。

`OnPostAsync()` 方法返回一个 `Task<TResult>` 对象。`Task` 类表示一个异步操作，其中 `TResult` 是异步操作结果获得的类型。在这里，`Task` 包装了一个 `IActionResult` 对象。

如果你观察以粗体标记的代码，你会意识到所有这些语句都使用了 `await` 运算符。`await` 关键字后面跟着要执行的异步操作，例如本例中的 `RoleExistsAsync()`、`CreateAsync()` 和 `AddToRoleAsync()`。

创建角色和用户的代码对你来说应该很熟悉，因为它与 MVC 版本类似。总而言之，代码执行了以下操作：

*   `RoleExistsAsync()` 检查数据库中是否已存在 `Manager` 角色。如果不存在，则使用 `CreateAsync()` 方法创建该角色。

*   `UserManager` 的 `CreateAsync()` 方法创建一个新用户。

*   `UserManager` 的 `AddToRoleAsync()` 方法将新创建的用户添加到 `Manager` 角色。

`Register.cshtml` 使用各种 Tag Helpers 在浏览器中呈现用户注册页面。由于该标记相当简单，并且与你之前开发 Razor Pages 时使用的类似，因此此处不再讨论。你可以从本书的代码下载中获取 `Register.cshtml` 的完整代码。

### 创建登录页面

登录 Razor 页面允许用户登录系统，如图 4-14 所示。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig14_HTML.jpg](img/481875_1_En_4_Fig14_HTML.jpg)

图 4-14 登录 Razor 页面

要创建登录页面，你需要 `SignIn` 类和 `SignIn` Razor 页面。`SignIn` 类与 MVC 版本完全相同。你可以从本书的源代码或 MVC 版本中获取它，并将其放置在 `Models` 文件夹下。

然后在 `Pages` ➤ `Security` 文件夹中添加一个名为 `SignIn.cshtml` 的新 Razor 页面。现在，在 IDE 中打开 `SignInModel` 类，并将代码清单 4-24 所示的代码写入其中。

```csharp
public class SignInModel : PageModel
{
    [BindProperty]
    public SignIn SignInData { get; set; }
    private readonly SignInManager signinManager;
    public SignInModel(SignInManager signinManager)
    {
        this.signinManager = signinManager;
    }
}
```

代码清单 4-24 注入 `UserManager`、`RoleManager` 和 `SignInManager`

代码首先创建了 `SignInData` 公共属性。该属性的类型为 `SignIn`，并使用了 `[BindProperty]` 特性进行修饰。

然后声明了一个 `SignInManager<TUser>` 变量。当 `SignInManager` 对象被注入构造函数时，该变量会获取其值。

`OnPostAsync()` 页面处理程序使用异步代码将用户登录到系统，如代码清单 4-25 所示。

```csharp
public async Task OnPostAsync()
{
    if (ModelState.IsValid)
    {
        var result = await signinManager.PasswordSignInAsync
            (SignInData.UserName, SignInData.Password,
            SignInData.RememberMe, false);
        if (result.Succeeded)
        {
            return RedirectToPage("/EmployeeManager/List");
        }
        else
        {
            ModelState.AddModelError("", "Invalid login!");
        }
    }
    return Page();
}
```

代码清单 4-25 将用户登录到系统

请注意用粗体标记的代码。`OnPostAsync()` 方法使用了 `async` 关键字进行标记。为了将用户登录到应用程序，使用了 `SignInManager` 的 `PasswordSignInAsync()` 方法。如果登录操作成功，控制权将被重定向到员工列表页面。否则，会向 `ModelState` 对象添加一条错误消息并显示给用户。

`SignIn.cshtml` 页面标记使用 Tag Helpers 来渲染用户界面，为简洁起见，此处不进行讨论。你可以从本书的源代码中获取 `SignIn.cshtml`。

### 将用户登出应用程序

回想一下，你之前添加了标记来渲染登出按钮（图 4-15），该按钮位于之前开发的 `_Layout.cshtml` 中。当时提到，登出功能封装在 `SignOut` Razor 页面中。现在是时候创建 `SignOut` Razor 页面了。

![../images/481875_1_En_4_Chapter/481875_1_En_4_Fig15_HTML.jpg](img/481875_1_En_4_Fig15_HTML.jpg)

图 4-15 页面底部显示的登出按钮

向 `Pages` ➤ `Security` 文件夹添加一个新的 Razor 页面，并将其命名为 `SignOut.cshtml`。然后在 IDE 中从 `SignOut.cshtml.cs` 文件打开页面模型类，并将代码清单 4-26 所示的代码写入其中。

```
public class SignOutModel : PageModel
{
    private readonly SignInManager signinManager;
    public SignOutModel(SignInManager signinManager)
    {
        this.signinManager = signinManager;
    }
    public async Task OnPostAsync()
    {
        await signinManager.SignOutAsync();
        return RedirectToPage("/Security/SignIn");
    }
}
代码清单 4-26
将用户登出应用程序
```

该代码与 `SignInModel` 类类似，都是将 `SignInManager<TUser>` 的对象注入构造函数。然而，这次 `OnPostAsync()` 方法调用了 `SignInManager` 的 `SignOutAsync()` 方法。一旦用户登出应用程序，浏览器会通过调用 `RedirectToPage()` 方法重定向到登录页面。`SignOut.cshtml` 不包含任何标记，因为它仅用于将用户登出系统。

### 对用户进行身份验证和授权

在开发 Employee Manager 的 MVC 版本时，你使用 `[Authorize]` 特性修饰了操作或控制器。对于 Razor 页面，你可以在页面模型类上使用 `[Authorize]` 特性。代码清单 4-27 展示了使用该特性的 `ListModel` 类。

```
[Authorize(Roles = "Manager")]
public class ListModel : PageModel
{
    ...
    ...
}
代码清单 4-27
将 [Authorize] 添加到 ListModel 类
```

这里，`ListModel` 类使用了 `[Authorize]` 特性进行修饰，并且其 `Roles` 属性被设置为 Manager。这样，只有属于 Manager 角色的已认证用户才能访问 `List.cshtml` Razor 页面。你还需要使用 `[Authorize]` 特性修饰 `InsertModel`、`UpdateModel` 和 `DeleteModel` 页面模型类。

`[Authorize]` 特性也被添加到了 `SignOutModel` 类，因为只有已登录的用户才能登出系统（代码清单 4-28）。

```
[Authorize]
public class SignOutModel : PageModel
{
    ...
    ...
}
代码清单 4-28
使用 [Authorize] 修饰的 SignOutModel
```

在 Employee Manager 的 ASP.NET Core MVC 版本中，你结合使用了 `[ValidateAntiForgeryToken]` 和 Form Tag Helper 来防止跨站请求伪造（CSRF/XSRF）攻击。Razor 页面会自动受到这些攻击的保护，你无需显式编写任何代码来完成此任务。

## 运行应用程序

Employee Manager 应用程序的 Razor Pages 版本现已完成。你可以运行该应用程序，并检查用户账户创建、登录、登出以及 CRUD 操作是否按预期执行。

## 总结

在本章中，你使用 ASP.NET Core Razor Pages 创建了 Employee Manager 应用程序。你使用逆向工程技术自动生成了 EF Core 模型。Razor Pages 提供了一种以页面为中心的方法来构建 Web 应用程序。每个 Razor 页面由位于 `.cshtml` 文件中的页面 UI 和封装在页面模型 `.cshtml.cs` 文件中的页面处理逻辑组成。你还学习了如何使用 `async` 和 `await` 关键字在 Razor 页面中使用 ASP.NET Core Identity 的异步方法。

在下一章中，你将开发一个用于执行 CRUD 操作的 Web API。然后，客户端应用程序将调用该 Web API。