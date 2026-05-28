# 5. ASP.NET Core Web API

到目前为止，在本书中，你使用 ASP.NET Core MVC 和 ASP.NET Core Razor Pages 开发了 Employee Manager 应用程序。到现在为止，你已经熟悉了 ASP.NET Core 和 EF Core 下的整体开发流程。为了继续这一旅程，本章将展示 Employee Manager 如何使用 ASP.NET Core Web API 来执行 CRUD 操作。它还将展示如何使用 .NET Core 的 `HttpClient` 类来调用 API。具体来说，你将学习

*   理解什么是 RESTful 服务
*   创建 ASP.NET Core Web API
*   使用 EF Core 执行原始 T-SQL 查询和存储过程
*   将 CRUD 操作封装在存储库中
*   使用 .NET Core 的 `HttpClient` 调用 Web API

## 应用程序架构

到目前为止开发的应用程序只涉及一个项目，其中包含应用程序所需的一切。Employee Manager 的 Web API 版本涉及两个项目——API 项目和客户端应用程序。图 5-1 展示了本章将要开发内容的简化架构视图。

![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig1_HTML.jpg](img/481875_1_En_5_Fig1_HTML.jpg)

图 5-1 Employee Manager 的架构

让我们更详细地讨论这个架构，并理解其中提到的各个部分。

### ASP.NET Core 与 REST 服务

现代 Web 应用程序通常依赖 RESTful 服务来暴露其功能。因此，简要讨论一下什么是 REST 是值得的。

REST 代表表述性状态转移（REpresentational State Transfer）。REST 并非一种标准，而是一种构建服务架构的方式。与使用复杂机制（如简单对象访问协议 (SOAP) 和 Web 服务描述语言 (WSDL)）的 ASMX Web 服务不同，RESTful 服务利用了 HTTP 的简洁性和强大功能。以下是 RESTful 服务的一些基本特征：

*   REST 服务使用 HTTP 协议。
*   REST 服务通过 HTTP 请求（使用有意义的 HTTP 动词，如 `GET`、`POST`、`PUT` 和 `DELETE`）来获取和提交数据。
*   REST 服务本质上是无状态的。
*   REST 将服务暴露为可通过 URL 访问和发现的资源。
*   REST 服务通常以 JSON 或 XML 格式传输数据。

ASP.NET Core Web API 是使用 .NET Core 开发 RESTful 服务的方式，并遵循 ASP.NET Core MVC 的基于控制器的编程模型。要从客户端应用程序调用此类 API，开发人员通常使用 `HttpClient` 组件或 Ajax 技术（如果是 JavaScript 客户端）。

诸如 `GET`、`POST`、`PUT` 和 `DELETE` 之类的 HTTP 动词指示要对资源执行的期望操作。如果某个 API 对数据库执行创建、读取、更新和删除 (CRUD) 操作，你可以使用 `POST` 表示 INSERT 操作，`GET` 表示 SELECT 操作，`PUT` 表示 UPDATE 操作，`DELETE` 表示 DELETE 操作。然而，仅仅使用特定的动词并不能强制只允许特定类型的操作。如何根据应用程序的需求在 API 中实现这些动词，完全取决于你。

### 注意

在使用 ASP.NET Core 构建 RESTful 服务时，你可能会遇到不同的术语——ASP.NET Core Web API、ASP.NET Core REST API、ASP.NET Core API 或 ASP.NET Core REST 服务。它们都表示同一件事。

### 理解 JSON 格式

客户端和 API 经常需要交换数据。这种数据传输的两种常见格式是 JSON 和 XML，尽管大多数现代 Web 应用程序更倾向于使用 JSON 而非 XML。

JSON，全称 JavaScript 对象表示法（JavaScript Object Notation），是一种轻量级的、基于文本的数据交换格式。通过使用 JSON 格式，你可以表示需要在客户端和 API 之间传输的数据。JSON 支持字符串、数字、布尔值、对象和数组。（如果你想表示任何其他数据类型，则必须以支持的格式来表示。）

JSON 格式的对象通常由一个或多个名称/值对组成。对象以 `{` 开头，以 `}` 结尾。名称/值对位于两者之间。属性名称及其值（如果是字符串类型）都用双引号（`"..."`）括起来。属性和值之间用冒号（`:`）分隔。多个名称/值对之间用逗号（`,`）分隔。以下代码展示了一个以 JSON 格式表示的对象：

```
var employee={
"EmployeeID":1,
"FirstName":"Nancy",
"LastName":"Davolio",
"IsContract":false;
};
```

如果你想创建一个员工对象数组，可以编写以下代码：

```
var employeeArray =[
{
"EmployeeID":1,
"FirstName":"Nancy",
"LastName":"Davolio",
"IsContract":false;
},
{
"EmployeeID":2,
"FirstName":"Andrew",
"LastName":"Fuller",
"IsContract":true;
}
];
```

这段代码创建了一个数组，其中包含两个员工对象作为其元素。就像 JavaScript 数组一样，JSON 数组也以 `[` 开头，以 `]` 结尾。构成数组元素的多个 JSON 对象之间用逗号（`,`）分隔。

在使用 ASP.NET Core Web API 时，你可能需要在客户端和服务器端代码中处理 JSON 格式。例如，你可能正在从某个 Web API 接收 JSON 格式的数据，并希望在客户端代码中处理这些 JSON 数据。或者，你可能希望以 JSON 格式向 API 发送数据，以便在服务器端进行处理。

### 仓储（Repository）的作用

到目前为止，在本书中，你一直在控制器类或 Razor Page 处理程序中进行 CRUD 操作。在更实际的情况下，你可能希望将执行 CRUD 操作的代码隔离到一个单独的类中。你可能希望控制器或页面处理程序使用这个类来完成工作。

在这种情况下，仓储模式就派上了用场。`仓储模式在数据访问层和系统的其余部分之间起中介作用。此外，它通过提供类似集合的访问方式来访问底层数据`。

一旦实现了仓储，Web API 代码就不会直接调用 EF Core 代码。相反，它会调用仓储来完成任务。仓储通过提供添加、修改、删除和获取领域对象的方法，提供了一个集合接口。

有趣的是，Entity Framework Core 已经实现了仓储模式。例如，你可以像操作集合一样，对 `DbSet` 进行添加、修改、删除和访问实体。在本例中，你将使用 EF Core 的功能来执行原始 T-SQL 查询和存储过程，以执行 CRUD 操作。并将它们封装到一个仓储中。然后，Web API 调用该仓储来执行必要的操作。这种安排如图 5-2 所示。

![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig2_HTML.jpg](img/481875_1_En_5_Fig2_HTML.jpg)

图 5-2 ASP.NET Core API 使用仓储执行 CRUD 操作

### 注意

在接下来的章节中，你将开发两个 ASP.NET Core 项目——API 及其客户端。为简洁起见，我将不再解释创建和配置 ASP.NET Core 项目的基础知识。你可以阅读前面的章节来了解这些基础知识。你也可以从本书的代码下载中获取本章的完整源代码。

## 创建 EmployeeManager.Api 项目

现在你已经了解了应用程序的整体架构，让我们通过创建 API 项目来开始开发过程。为此，请基于“空”项目模板创建一个新的 ASP.NET Core 项目。将项目命名为 `EmployeeManager.Api`。图 5-3 显示了该项目在完成后的解决方案资源管理器中的样子。

![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig3_HTML.jpg](img/481875_1_En_5_Fig3_HTML.jpg)

图 5-3 完成后的 `EmployeeManager.Api` 项目

如你所见，该项目包含三个文件夹——Models、Controllers 和 Repositories。这些文件夹将存储你将在后续章节中添加的相应类。该项目依赖 EF Core 来执行 CRUD 操作。因此，你需要对其进行设置以使用 EF Core。这些细节与你之前开发的 MVC 和 Razor Pages 应用程序相同，因此不再赘述。你可以阅读前面的章节，了解如何在 ASP.NET Core 项目中设置 EF Core。你也可以从本书的代码下载中获取此示例的完整代码。

## 创建 EF Core 模型和仓储

尽管`EmployeeManager.Api`项目将使用仓储来执行 CRUD 操作，但你仍然需要创建 EF Core 模型。创建 EF Core 模型的过程与 Employee Manager 的先前版本相同。你可以自己创建`AppDbContext`、`Employee`和`Country`类，或者从本书的代码下载中获取它们。确保将它们放置在 Models 文件夹中。

拥有这些类之后，你可以继续创建仓储。在本例中，你将学习如何使用 EF Core 执行原始 SQL 查询以及存储过程。因此，你将创建两组仓储——一组使用 SQL 语句，另一组使用存储过程。

### 创建 EmployeeSqlRepository 和 CountrySqlRepository

在本节中，你将创建第一组仓库，包含两个类和两个定义仓库结构的接口。因此，首先添加 Repositories 文件夹（如果尚未添加）。然后在 Repositories 文件夹中添加一个名为`IEmployeeRepository`的新接口。清单 5-1 展示了包含其成员的`IEmployeeRepository`接口。

```csharp
public interface IEmployeeRepository
{
    List<Employee> SelectAll();
    Employee SelectByID(int id);
    void Insert(Employee emp);
    void Update(Employee emp);
    void Delete(int id);
}
```

清单 5-1：`IEmployeeRepository`接口

`IEmployeeRepository`接口包含五个方法，即`SelectAll()`、`SelectByID()`、`Insert()`、`Update()`和`Delete()`。这些方法规定了`EmployeeSqlRepository`仓库的结构，你将在本节后面看到这一点。

现在，在 Repositories 文件夹中添加另一个名为`ICountryRepository`的接口，并在其中编写清单 5-2 所示的代码。

```csharp
public interface ICountryRepository
{
    List<Country> SelectAll();
}
```

清单 5-2：`ICountryRepository`接口

`ICountryRepository`接口仅包含一个方法——`SelectAll()`。由于你不需要对 Countries 表执行插入、更新和删除操作，因此此处无需这些方法。

现在`IEmployeeRepository`和`ICountryRepository`接口已准备就绪，让我们分别在`EmployeeSqlRepository`和`CountrySqlRepository`类中实现它们。

在 Repositories 文件夹中添加一个名为`EmployeeSqlRepository`的新类，并在其中实现`IEmployeeRepository`接口（清单 5-3）。

```csharp
public class EmployeeSqlRepository : IEmployeeRepository
{
    private readonly AppDbContext db = null;
    public EmployeeSqlRepository(AppDbContext db)
    {
        this.db = db;
    }
    public List<Employee> SelectAll()
    {
        ...
    }
    public Employee SelectByID(int id)
    {
        ...
    }
    public void Insert(Employee emp)
    {
        ...
    }
    public void Update(Employee emp)
    {
        ...
    }
    public void Delete(int id)
    {
        ...
    }
}
```

清单 5-3：`EmployeeSqlRepository`实现`IEmployeeRepository`

如你所见，`EmployeeSqlRepository`声明了一个`AppDbContext`类型的变量。`AppDbContext`通过构造函数注入并存储到该变量中。然后，其他方法使用`db`变量来执行相应的查询。

现在`EmployeeSqlRepository`的骨架已经准备就绪，让我们逐一添加各个方法的实现。清单 5-4 展示了`SelectAll()`方法的实现。

```csharp
public List<Employee> SelectAll()
{
    List<Employee> data = db.Employees.FromSqlRaw("SELECT EmployeeID, FirstName, LastName, Title, BirthDate, HireDate, Country, Notes FROM Employees ORDER BY EmployeeID ASC").ToList();
    return data;
}
```

清单 5-4：实现`SelectAll()`

`SelectAll()`方法旨在从数据库中返回所有员工。因此，其返回类型为`List<Employee>`。在方法内部，代码执行一条 SELECT 语句，从 Employees 表中获取 EmployeeID、FirstName、LastName、Title、BirthDate、HireDate、Country 和 Notes 列。为了执行这条 SQL 语句，使用了`DbSet`类的`FromSqlRaw()`方法。`FromSqlRaw()`方法接受一个 SQL 查询并将其转换为 LINQ 查询。`FromSqlRaw()`方法返回`IQueryable<T>`。为了将数据作为`List<Employee>`获取，代码使用了`ToList()`方法。然后将`List<Employee>`返回给调用者。请注意，SELECT 语句返回的列必须与底层实体属性（本例中为`Employee`类）匹配。

清单 5-5 展示了`SelectByID()`方法的样子。

```csharp
public Employee SelectByID(int id)
{
    Employee emp = db.Employees.FromSqlRaw("SELECT EmployeeID, FirstName, LastName, Title, BirthDate, HireDate, Country, Notes FROM Employees WHERE EmployeeID={0}", id).SingleOrDefault();
    return emp;
}
```

清单 5-5：实现`SelectByID()`方法

`SelectByID()`方法旨在返回特定的`Employee`，因此接受一个`EmployeeID`作为参数。在方法内部，代码执行一条 SQL 语句来获取该特定的`EmployeeID`。注意`{0}`的使用，它表示一个查询参数。`FromSqlRaw()`的第二个参数指定了该查询参数的值。该值会被转换为一个`DbParameter`对象。你也可以自己提供`DbParameter`或`SqlParameter`（在本章后面使用存储过程时会这样做）。

**注意：** 在构建 SQL 语句时，始终建议使用参数而不是字符串拼接。通过字符串拼接构建的 SQL 语句容易受到 SQL 注入攻击，因此应避免使用。

由于查询将返回单个员工（如果未找到匹配项则返回 null），代码使用`SingleOrDefault()`方法来检索该`Employee`。检索到的员工将返回给调用者。

`Insert()`、`Update()`和`Delete()`方法类似，它们都执行操作查询——INSERT、UPDATE 和 DELETE。为简洁起见，清单 5-6 仅展示了`Update()`方法。你可以从本书的源代码中获取其他方法。

# 5.4 实现仓储

## 5.4.1 使用原始 SQL 创建仓储

### 实现 Update() 方法

```csharp
public void Update(Employee emp)
{
    int count = db.Database.ExecuteSqlRaw("UPDATE Employees SET FirstName={0}, LastName={1}, Title={2}, BirthDate={3}, HireDate={4}, Country={5}, Notes={6} WHERE EmployeeID={7}", emp.FirstName, emp.LastName, emp.Title, emp.BirthDate, emp.HireDate, emp.Country, emp.Notes, emp.EmployeeID);
}
```

清单 5-6 实现 `Update()` 方法

`Update()` 方法更新特定员工，因此接受一个 `Employee` 对象作为参数。在方法内部，使用 `ExecuteSqlRaw()` 方法构建并执行一条 UPDATE 操作查询。请注意，`ExecuteSqlRaw()` 是在 `DbContext` 的 `Database` 属性上调用的。`Database` 属性提供了对底层 `DbContext` 的数据库相关信息和操作的访问。

`ExecuteSqlRaw()` 指定了一个参数化查询。注意参数是如何指定的：`{0}`…`{7}`。这些查询参数的值取自 `Employee` 对象，并按相同顺序在 `ExecuteSqlRaw()` 调用中指定。`ExecuteSqlRaw()` 执行操作查询并返回受其影响的记录数。该值存储在 `count` 变量中。虽然我们的实现没有使用 `count`，但如果你愿意，可以将其用于进一步处理。

为了减少杂乱，代码没有添加任何异常处理代码。但在更实际的情况下，你应该为这些方法添加异常处理（有关异常处理的更多详细信息，请参阅前面的章节）。

为了完成 `EmployeeSqlRepository`，以相同的方式添加 `Insert()` 和 `Delete()` 方法（或从本书的源代码中获取）。

### 实现 CountrySqlRepository

接下来，在 `Repositories` 文件夹中添加一个名为 `CountrySqlRepository` 的新类，并在其中实现 `ICountryRepository` 接口。清单 5-7 展示了实现 `SelectAll()` 方法后的 `CountrySqlRepository`。

```csharp
public class CountrySqlRepository : ICountryRepository
{
    private readonly AppDbContext db = null;

    public CountrySqlRepository(AppDbContext db)
    {
        this.db = db;
    }

    public List<Country> SelectAll()
    {
        List<Country> data = db.Countries.FromSqlRaw("SELECT CountryID, Name FROM Countries ORDER BY Name ASC").ToList();
        return data;
    }
}
```

清单 5-7 `CountrySqlRepository` 实现 `ICountryRepository`

`CountrySqlRepository` 的实现应该看起来很熟悉，因为它对 `Countries` `DbSet` 使用了相同的 `FromSqlRaw()` 方法，以从 `Countries` 表中检索所有国家的列表。

### 创建 EmployeeStProcRepository 和 CountryStProcRepository

在前面的章节中，你创建了两个使用原始 SQL 语句执行 CRUD 操作的仓储。在许多实际应用中，你可能更倾向于使用存储过程而非 SQL 查询。因此，了解如何使用 EF Core 执行存储过程是很有价值的。为此，本节将展示如何使用存储过程创建另一组仓储。

为了使用这组仓储，你首先需要在 Northwind 数据库中创建一些存储过程。创建这些存储过程的完整脚本可以在本书的源代码下载中找到。这里，我们讨论几个存储过程，以便你对它们有所了解。请看清单 5-8，其中展示了 `Employees_SelectAll` 存储过程。

```sql
CREATE PROCEDURE [dbo].[Employees_SelectAll]
AS
SELECT EmployeeID, FirstName, LastName, Title, BirthDate, HireDate, Country, Notes FROM Employees ORDER BY EmployeeID ASC
RETURN 0
```

清单 5-8 用于选择所有员工的存储过程

`Employees_SelectAll` 存储过程从 `Employees` 表中返回所有员工记录。清单 5-9 展示了 `Employees_Update` 存储过程。

```sql
CREATE PROCEDURE [dbo].[Employees_Update]
@EmployeeID INT,
@FirstName NVARCHAR(10),
@LastName NVARCHAR(20),
@Title NVARCHAR(30),
@BirthDate DATETIME,
@HireDate DATETIME,
@Country NVARCHAR(15),
@Notes NTEXT
AS
UPDATE Employees SET
FirstName=@FirstName,
LastName=@LastName,
Title=@Title,
BirthDate=@BirthDate,
HireDate=@HireDate,
Country=@Country,
Notes=@Notes
WHERE EmployeeID = @EmployeeID;
RETURN 0
```

清单 5-9 `Employees_Update` 存储过程

`Employees_Update` 存储过程旨在更新 `Employees` 表中的一条员工记录。它包含多个参数，用于传递特定 `EmployeeID` 的修改后的 `FirstName`、`LastName`、`Title`、`BirthDate`、`HireDate`、`Country` 和 `Notes` 值。在内部，它调用了一个 UPDATE 操作查询并执行必要的更新操作。

在继续之前，请完成所有存储过程：`Employees_SelectAll`、`Employees_SelectByID`、`Employees_Insert`、`Employees_Update`、`Employees_Delete` 和 `Countries_SelectAll`。

接下来，将 `EmployeeStProcRepository` 类添加到 `Repositories` 文件夹，并在其中实现 `IEmployeeRepository` 接口。`EmployeeStProcRepository` 类使用你刚刚创建的存储过程来执行 CRUD 操作。它使用了与之前相同的 `FromSqlRaw()` 和 `ExecuteSqlRaw()` 方法，但有一些差异。清单 5-10 展示了 `SelectAll()` 和 `SelectByID()` 方法的实现。

```csharp
public List<Employee> SelectAll()
{
    List<Employee> data = db.Employees.FromSqlRaw("EXEC Employees_SelectAll").ToList();
    return data;
}

public Employee SelectByID(int id)
{
    SqlParameter p = new SqlParameter("@EmployeeID", id);
    Employee emp = db.Employees.FromSqlRaw("EXEC Employees_SelectByID @EmployeeID", p).ToList().SingleOrDefault();
    return emp;
}
```

清单 5-10 实现 `SelectAll()` 和 `SelectByID()` 方法

这段代码你应该很熟悉。请注意以粗体标记的代码。`SelectAll()` 方法中的 `FromSqlRaw()` 调用使用 `EXEC` 命令执行了 `Employees_SelectAll` 存储过程。

`SelectByID()` 方法中的 `EXEC` 调用后面跟着要执行的存储过程名称以及该存储过程接受的参数列表。在本例中，`Employees_SelectByID` 只接受一个参数——`@EmployeeID`。`@EmployeeID` 参数由一个 `SqlParameter` 对象（`Microsoft.Data.SqlClient` 命名空间）表示，该对象封装了参数名称和值。`SqlParameter` 作为第二个参数传递给 `FromSqlRaw()`。

清单 5-11 展示了 `EmployeeStProcRepository` 的 `Update()` 方法。

## 更新员工方法

```csharp
public void Update(Employee emp)
{
SqlParameter[] p = new SqlParameter[8];
p[0] = new SqlParameter("@EmployeeID", emp.EmployeeID);
p[1] = new SqlParameter("@FirstName", emp.FirstName);
p[2] = new SqlParameter("@LastName", emp.LastName);
p[3] = new SqlParameter("@Title", emp.Title);
p[4] = new SqlParameter("@BirthDate", emp.BirthDate);
p[5] = new SqlParameter("@HireDate", emp.HireDate);
p[6] = new SqlParameter("@Country", emp.Country);
p[7] = new SqlParameter("@Notes", emp.Notes ?? SqlString.Null);
int count = db.Database.ExecuteSqlRaw("EXEC Employees_Update @EmployeeID,@FirstName,@LastName,@Title,@BirthDate,@HireDate,@Country,@Notes", p);
}
```
清单 5-11 实现 `Update()` 方法

这次，`EXEC` 命令指定了 `Employees_Update` 作为存储过程名称，后面跟着八个参数。这些参数被封装在一个 `SqlParameter` 对象数组中。`SqlParameter` 数组作为第二个参数传递给 `ExecuteSqlRaw()` 方法。

### 注意
你会发现开发者以不同的方式实现仓库模式。例如，你可能拥有支持批量操作的仓库，并有一个单独的方法（如 `Save()`）负责将数据持久化到数据库中。你还会观察到，工作单元模式通常与仓库模式相辅相成。在这里，我们采用一种简单的方法来创建仓库。

为简洁起见，我们不会讨论 `EmployeeStProcRepository` 和 `CountryStProcRepository` 的所有方法。你可以自己完成这些方法，或者从本书的源代码中获取。

### 向 DI 容器注册仓库
在前面的章节中，你将 `AppDbContext` 注入到控制器或页面模型类中。然后，控制器操作和页面处理程序方法使用 `AppDbContext` 执行 CRUD 操作。在本例中，CRUD 操作由你刚刚创建的仓库执行。因此，你需要将仓库注入到控制器/页面模型中。为了将仓库注入到控制器/页面模型中，你需要将它们注册到 ASP.NET Core 的依赖注入（DI）容器中。

因此，打开 `Startup` 类并转到 `ConfigureServices()` 方法。在那里，添加清单 5-12 所示的代码。
```csharp
public void ConfigureServices(IServiceCollection services)
{
...
...
services.AddScoped<IEmployeeRepository, EmployeeSqlRepository>();
services.AddScoped<ICountryRepository, CountrySqlRepository>();
}
```
清单 5-12 向 DI 容器注册仓库

### 注意
你还需要为 API、EF Core 和路由设置 `ConfigureServices()` 和 `Configure()` 方法。这些细节在第 1 章和第 3 章中讨论过。你可以阅读这些章节，或者查看本章的代码下载。

请注意以粗体标记的代码。它调用了 `AddScoped<TService, TImplementation>()` 方法来注册 `EmployeeSqlRepository` 和 `CountrySqlRepository`。`AddScoped()` 方法创建指定类型的实例，并将其生命周期设置为当前请求。这意味着在请求期间，每当请求 `EmployeeSqlRepository` 时，DI 容器都会提供同一个对象实例。请注意，`IEmployeeRepository` 作为 `TService` 传递，而 `EmployeeSqlRepository` 作为 `TImplementation` 传递。`CountrySqlRepository` 以类似的方式注册。

### 注意
在依赖注入（DI）术语中，向 DI 容器注册的类型被称为服务。与 `AddScoped()` 方法类似，还有 `AddTransient()` 和 `AddSingleton()` 方法，可用于控制向 DI 容器注册的服务的生命周期。你可以在 ASP.NET Core 官方文档 [`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) 中了解更多相关信息。

要向 DI 容器注册 `EmployeeStProcRepository` 和 `CountryStProcRepository`，你需要编写如下代码：
```csharp
services.AddScoped<IEmployeeRepository, EmployeeStProcRepository>();
services.AddScoped<ICountryRepository, CountryStProcRepository>();
```

## 创建 Employees Web API 和 Countries Web API
现在你已经完成了存储库的创建，接下来我们继续创建应用程序所需的 Web API。我们需要两个 Web API——一个用于对员工执行 CRUD 操作，另一个用于从数据库返回国家列表。

首先，在 `Controllers` 文件夹中添加一个名为 `EmployeesController` 的新 API 控制器类（图 5-4）。
![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig4_HTML.jpg](img/481875_1_En_5_Fig4_HTML.jpg)
图 5-4 向项目添加 `EmployeesController`

新添加的 `EmployeesController` 类继承自 `Controller` 类。你需要修改该类，添加如代码清单 5-13 所示的骨架代码。
```csharp
[Route("api/[controller]")]
public class EmployeesController : Controller
{
private readonly IEmployeeRepository employeeRepository = null;
public EmployeesController(IEmployeeRepository employeeRepository)
{
this.employeeRepository = employeeRepository;
}
[HttpGet]
public List<Employee> Get()
{
}
[HttpGet("{id}")]
public Employee Get(int id)
{
}
[HttpPost]
public void Post(Employee emp)
{
}
[HttpPut("{id}")]
public void Put(int id, Employee emp)
{
}
[HttpDelete("{id}")]
public void Delete(int id)
{
}
}
```
代码清单 5-13 `EmployeesController` 的骨架

`EmployeesController` 使用了 `[Route]` 特性进行修饰。在 ASP.NET Core Web API 中，路由是通过 `[Route]` 特性（也称为特性路由）来定义的。`[Route]` 特性指定了用于访问底层 Web API 的 URL 模板。在本例中，模板为 `api/[controller]`。添加 `api` URL 段是为了表明你正在访问一个 API。这是一个可选的段，但在 URL 中添加它会使你的 API URL 更具可读性。

特性路由支持所谓的令牌替换。在构建路由时，URL 模板中指定的 `[controller]` 会被替换为实际的控制器名称（本例中为 `Employees`）。与 `[controller]` 类似，如果你想在 URL 模板中替换操作名称，也可以使用 `[action]`。此处使用的 URL 模板将 API 暴露在 `https://localhost:12345/api/Employees`（端口号会根据你的设置而有所不同）。

## EmployeesController 操作详解

`EmployeesController` 声明了一个 `IEmployeeRepository` 类型的变量（`employeeRepository`）。该变量在类的构造函数中被赋值，框架会将 `IEmployeeRepository` 的一个实现（`EmployeeSqlRepository` 或 `EmployeeStProcRepository`）注入其中。这样注入的存储库会被五个操作使用，即 `Get()`、`Get(id)`、`Post()`、`Put()` 和 `Delete()`，用于执行 CRUD 操作。

现在你已经了解了 `EmployeesController` 的骨架，让我们逐步添加这五个操作。

### 添加 Get() 和 Get(id) 操作

首先，添加 `Get()` 和 `Get(id)` 操作，如代码清单 5-14 所示。

```csharp
[HttpGet]
public List<Employee> Get()
{
    return employeeRepository.SelectAll();
}

[HttpGet("{id}")]
public Employee Get(int id)
{
    return employeeRepository.SelectByID(id);
}
```

代码清单 5-14：`EmployeesController` 的 `Get()` 和 `Get(id)` 操作

`Get()` 和 `Get(id)` 操作分别用于返回所有员工和特定员工。`Get()` 操作返回一个 `List<Employee>`，并使用 `[HttpGet]` 特性进行修饰。回想一下之前提到的，HTTP 动词（如 `GET`、`POST`、`PUT` 和 `DELETE`）控制着框架调用哪个 API 操作。在 `Get()` 操作上方添加 `[HttpGet]` 意味着 `GET` 请求将由 `Get()` 操作处理。在内部，代码调用存储库的 `SelectAll()` 方法来获取所有员工。

`Get(id)` 操作也使用了 `[HttpGet]` 特性进行修饰，但它还接受由 `{id}` 表示的路由参数 id。`Get()` 操作有一个整数类型的 id 参数，代表一个 `EmployeeID`。在内部，代码调用存储库的 `SelectByID()` 方法来返回与指定 `EmployeeID` 匹配的特定员工。

### 添加 Post() 操作

代码清单 5-15 展示了 `EmployeesController` 的 `Post()` 操作。

```csharp
[HttpPost]
public void Post([FromBody] Employee emp)
{
    if (ModelState.IsValid)
    {
        employeeRepository.Insert(emp);
    }
}
```

代码清单 5-15：`Post()` 操作用于插入新员工

`Post()` 操作用于向数据库中插入一条新员工记录。它使用 `[HttpPost]` 特性进行修饰，以将其映射到 `POST` 请求。`Post()` 操作接受一个 `Employee` 对象作为参数。该对象表示要添加到数据库中的新员工。请注意，`emp` 参数带有 `[FromBody]` 特性，表明该参数的值将从请求正文中获取。

在内部，代码使用 `ModelState.IsValid` 属性检查 `Employee` 对象（模型）是否包含有效值。如果模型包含有效值，则调用存储库的 `Insert()` 方法向数据库插入一条新员工记录。

### 注意
存在 `[ApiController]` 特性，它可以通过自动执行模型验证和参数绑定来简化 API 操作。请阅读官方文档以了解有关 `[ApiController]` 特性及其用法的更多信息。

### 添加 Put() 操作

代码清单 5-16 展示了 `EmployeesController` 的 `Put()` 操作。

```csharp
[HttpPut("{id}")]
public void Put(int id, [FromBody] Employee emp)
{
    if (ModelState.IsValid)
    {
        employeeRepository.Update(emp);
    }
}
```

代码清单 5-16：`Put()` 操作用于更新员工

`Put()` 操作用于更新数据库中的员工记录。它使用 `[HttpPut]` 特性进行修饰，表明它映射到 `PUT` 动词。由于更新操作需要指定要修改的 `EmployeeID`，因此路由中添加了 `{id}` 参数。`Put()` 操作接受两个参数：要更新的 `EmployeeID` 和包含修改后值的 `Employee` 对象。`id` 值来自路由参数，而 `Employee` 对象则来自请求正文，如 `[FromBody]` 特性所示。

在内部，如果模型验证成功，代码会调用存储库的 `Update()` 方法。请注意，在此示例中，`Employee` 对象本身包含 `EmployeeID` 属性，因此在处理过程中未使用 `id` 参数。但是，作为 `Put()` 签名的一部分，如果你希望将其用于某些处理，它仍然可供你使用。

### 添加 Delete() 操作

代码清单 5-17 展示了 `EmployeesController` 的 `Delete()` 操作。

```csharp
[HttpDelete("{id}")]
public void Delete(int id)
{
    employeeRepository.Delete(id);
}
```

代码清单 5-17：`Delete()` 操作用于删除员工

`Delete()` 操作用于从数据库中删除一名员工。它使用 `[HttpDelete]` 特性进行修饰，表明它映射到 `DELETE` 动词。它从路由中接收一个 id 参数，该参数指示要删除的 `EmployeeID`。在内部，代码调用存储库的 `Delete()` 方法来删除该员工。

### 注意
在前面的示例中，你使用了诸如 `Get()`、`Post()`、`Put()` 和 `Delete()` 这样的操作名称。这主要是为了便于阅读。不过，你可以根据自己的喜好来命名这些操作。只要使用 `[HttpGet]`、`[HttpPost]`、`[HttpPut]` 和 `[HttpDelete]` 等属性将它们映射到正确的 HTTP 动词，API 就会按预期运行。例如，你可以有一个名为 `SelectAll()` 的操作，并用 `[HttpGet]` 属性进行标记。

你刚刚完成了 `EmployeesController` 类。类似地，也请完成 `CountriesController` 类。`CountriesController` 使用 `CountrySqlRepository` 或 `CountryStProcRepository`，并且只有一个操作：`Get()`——用于向调用者返回所有国家。为简洁起见，此处不讨论 `CountriesController` 类。你也可以从本书的源代码中获取它。为了方便你快速参考，清单 5-18 展示了完整的 `CountriesController` 类。

```csharp
[Route("api/[controller]")]
public class CountriesController : ControllerBase
{
    private readonly ICountryRepository countryRepository = null;

    public CountriesController(ICountryRepository countryRepository)
    {
        this.countryRepository = countryRepository;
    }

    [HttpGet]
    public List<Country> Get()
    {
        return countryRepository.SelectAll();
    }
}
```

清单 5-18：`CountriesController` 的 `Get()` 操作

### 运行 Employees Web API

现在，Employee Manager 所需的 Web API 已经准备就绪，让我们检查它们是否按预期工作。由于你尚未创建客户端应用程序，因此并非所有操作都可以通过浏览器进行测试。不过，你可以按照以下讨论轻松检查 `Get()` 和 `Get(id)` 操作。

在 Visual Studio IDE 中按 `F5` 运行 `EmployeeManager.Api` 项目。当浏览器窗口打开时，在浏览器的地址栏中输入 `https://localhost:12345/api/Employees`（根据你的设置更改端口号）。这将向 `EmployeesController` 发起一个 `GET` 请求。回想一下，`GET` 请求被映射到 `Get()` 操作。因此，将调用 `Get()` 操作，并向浏览器返回一个 `Employee` 对象列表。图 5-5 显示了 Web API 的示例运行。

![图 5-5](img/481875_1_En_5_Fig5_HTML.jpg)

图 5-5：Employees API 返回 JSON

请注意 API 如何以 JSON 格式返回数据。你可以通过在 URL 中添加 `EmployeeID` 来调用 `Get(id)`。例如，将 URL 指定为 `https://localhost:12345/api/Employees/1` 将仅返回一个 `EmployeeID` 为 1 的员工（图 5-6）。

![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig6_HTML.jpg](img/481875_1_En_5_Fig6_HTML.jpg)
图 5-6 `Get(id)` 返回单个员工

### 注意

虽然你可能无法使用前面讨论的技术测试 `Post()`、`Put()` 和 `Delete()` 操作，但你可以使用 Postman 等工具来测试 API 的所有 HTTP 动词。请访问 [`www.getpostman.com`](http://www.getpostman.com) 了解有关 Postman 工具的更多详细信息。

## 为 Web API 创建客户端

在前面的章节中，你创建了在 Employees 表上执行 CRUD 操作的 ASP.NET Core Web API。在接下来的章节中，你将构建一个使用该 Web API 的客户端应用程序。

Web API 的客户端可以是任何类型的应用程序，例如另一个 Web 应用程序、桌面应用程序、另一个服务或 JavaScript 客户端。只要客户端具有网络连接并能够访问 Web API，它就可以通过发出适当的 GET、POST、PUT 和 DELETE 请求来调用该 API。

由于你的重点是 ASP.NET Core，因此你将开发一个 ASP.NET Core MVC 应用程序作为 Web API 的客户端。就项目组织而言，客户端应用程序看起来与你之前开发的 ASP.NET Core MVC 应用程序类似。但是，它依靠 Web API 来执行 CRUD 操作，而不是直接使用 EF Core 代码。因此，首先向同一解决方案中添加一个名为 `EmployeeManager.ApiClient` 的新 ASP.NET Core Web 应用程序。将客户端应用程序添加到同一解决方案中可以使调试和测试变得容易。图 5-7 显示了客户端应用程序完成时的解决方案资源管理器。

![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig7_HTML.jpg](img/481875_1_En_5_Fig7_HTML.jpg)
图 5-7 解决方案资源管理器中的 `EmployeeManager.ApiClient` 项目

由于客户端应用程序是一个 ASP.NET Core MVC 应用程序，因此整体开发流程和项目组织对你来说应该很熟悉。为简洁起见，我不再重复基本步骤。使用 API 所需的步骤将在以下各节中讨论。你可以从本书的源代码下载中获取客户端应用程序的完整源代码。

### 创建视图模型

在开发 API 项目时，你创建了应用程序所需的 EF Core 模型。并且 CRUD 操作被封装在存储库中。因此，客户端应用程序将没有任何 EF Core 模型或数据库访问代码。但是，由于 Web API 项目以 `Employee` 和 `Country` 类的形式处理数据，因此客户端需要拥有这些视图模型类。例如，`EmployeesController` 的 `Get()` 操作返回一个 `List<Employee>`。因此，为了接收该数据，客户端应用程序也需要一个匹配的数据结构。这需要在客户端的 Models 文件夹中添加 `Employee` 和 `Country` 视图模型类。这些类与你之前创建的 `Employee` 和 `Country` 实体类非常相似。但它们不会使用与数据库架构相关的数据注释，例如 `[Table]` 和 `[Column]`。清单 5-19 显示了 `Employee` 视图模型类的一部分，以便让你了解其结构。

```csharp
public class Employee
{
    [Required(ErrorMessage ="员工 ID 是必填项")]
    [Display(Name = "员工 ID")]
    public int EmployeeID { get; set; }
    [Display(Name = "名字")]
    [Required(ErrorMessage = "名字是必填项")]
    [StringLength(10,ErrorMessage ="名字必须少于 10 个字符")]
    public string FirstName { get; set; }
    [Display(Name = "姓氏")]
    [Required(ErrorMessage ="姓氏是必填项")]
    [StringLength(20,ErrorMessage ="姓氏必须少于 20 个字符")]
    public string LastName { get; set; }
    ...
}
```
清单 5-19 `Employee` 视图模型类

如你所见，`Employee` 类属性仅包含验证和 UI 显示所必需的数据注释。

同样，添加 `Country` 类，如下所示：

```csharp
public class Country
{
    public int CountryID { get; set; }
    public string Name { get; set; }
}
```

### 添加 EmployeeManagerController

现在视图模型已准备就绪，在 Controllers 文件夹中添加一个名为 `EmployeeManagerController` 的新控制器类。与 Employee Manager 的 ASP.NET Core MVC 版本一样，`EmployeeManagerController` 也有七个操作（一个用于列表，两个用于插入，两个用于更新，两个用于删除）和一个辅助方法（用于在 ViewBag 中填充国家/地区）。但是，这次的区别如下：
*   操作使用 `HttpClient` 类来调用 Web API。
*   操作使用 async-await 模式。
*   由于 Web API 以 JSON 格式返回数据，客户端代码使用 `System.Text.Json` 命名空间中的类来处理 JSON 数据。

### 注意

你也可以使用第三方 JSON 库（例如 Json.NET，即 Newtonsoft.Json NuGet 包）来处理 Web API 返回的 JSON 数据。

你在前几章中已经使用了 async-await 模式，因此清单 5-20 中展示的 `EmployeeManagerController` 骨架对你来说应该很熟悉。

```csharp
public class EmployeeManagerController : Controller
{
    public EmployeeManagerController(HttpClient client, IConfiguration config)
    {
    }
    public async Task FillCountriesAsync()
    {
    }
    public async Task ListAsync()
    {
    }
    public async Task InsertAsync()
    {
    }
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task InsertAsync(Employee model)
    {
    }
    public async Task UpdateAsync(int id)
    {
    }
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task UpdateAsync(Employee model)
    {
    }
    [ActionName("Delete")]
    public async Task ConfirmDeleteAsync(int id)
    {
    }
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task DeleteAsync(int employeeID)
    {
    }
}
```
清单 5-20 `EmployeeManagerController` 的骨架

现在你对 `EmployeeManagerController` 有了一定了解，接下来我们逐步完成它。

### 设置 HttpClient

`EmployeeManagerController` 使用 `HttpClient` 类来调用 Web API。`HttpClient` 类位于 `System.Net.Http` 命名空间中，并且设计为异步操作。`HttpClient` 对象在 Startup 类的 `ConfigureServices()` 方法中创建并配置。然后，`HttpClient` 的实例被注册到 DI 容器中，以便可以注入到控制器中。清单 5-21 展示了如何实现这一点。

# 配置HttpClient

```csharp
HttpClient client = new HttpClient();
string baseUrl = config.GetValue("AppSettings:BaseUrl");
client.BaseAddress = new Uri(baseUrl);
var contentType = new MediaTypeWithQualityHeaderValue("application/json");
client.DefaultRequestHeaders.Accept.Add(contentType);
services.AddSingleton(client);
```

清单 5-21 创建并配置 HttpClient

代码首先创建了一个 `HttpClient` 对象。还声明了一个字符串变量（`baseUrl`）来保存 API URL。为了避免在代码中硬编码 API URL，客户端应用程序将它们存储在 `appsettings.json` 文件中：

```json
"AppSettings": {
    "BaseUrl": "https://localhost:12345",
    "EmployeesApiUrl": "/api/employees",
    "CountriesApiUrl": "/api/countries"
}
```

注意使用了 `GetValue<T>()` 方法来读取配置信息。`GetValue<T>()` 方法指定了你希望检索值的键以及该值的数据类型（此处为字符串）。注意键的指定方式。例如，`AppSettings:BaseUrl` 表示要检索 `AppSettings` 部分中的 `BaseUrl` 键。`BaseUrl` 的一个示例是 `https://localhost:12345`。`HttpClient` 类的 `BaseAddress` 属性是一个 `Uri`，表示 API 的基地址。

Web API 可以以 JSON 格式或 XML 格式返回数据（你也可以自定义格式）。为了指示客户端需要 JSON 格式的数据，代码设置了 `HttpClient` 的 Accept HTTP 头。这是通过 `HttpClient` 的 `DefaultRequestHeaders.Accept.Add()` 方法完成的。`Add()` 方法接受一个 `MediaTypeWithQualityHeaderValue` 对象，该对象指定了返回数据的内容类型。请注意，`MediaTypeWithQualityHeaderValue` 位于 `System.Net.Http.Headers` 命名空间中。

配置好 `HttpClient` 对象后，使用 `AddSingleton<T>()` 方法将其注册到 DI 系统中。`AddSingleton()` 方法表示只有一个 `HttpClient` 实例将为所有对该对象的请求提供服务。还要注意，我们将之前配置好的 `HttpClient` 实例提供给 `AddSingleton()` 方法，以便这个已配置的实例作为单例可用。

### 注意

你也可以使用 `IHttpClientFactory` 来创建 `HttpClient` 实例。关于使用 `IHttpClientFactory` 的讨论超出了本书的范围。你可以阅读 [`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests) 了解更多详情。

现在可以将 `HttpClient` 注入到 `EmployeeManagerController` 类中。清单 5-22 展示了如何实现这一点。

```csharp
private readonly HttpClient client = null;
private string employeesApiUrl = "";
private string countriesApiUrl = "";

public EmployeeManagerController(HttpClient client, IConfiguration config)
{
    this.client = client;
    employeesApiUrl = config.GetValue("AppSettings:EmployeesApiUrl");
    countriesApiUrl = config.GetValue("AppSettings:CountriesApiUrl");
}
```

清单 5-22 创建并配置 HttpClient

`HttpClient` 和 `IConfiguration` 对象被注入到构造函数中。`IConfiguration` 对象提供了对配置信息的访问。注入到构造函数中的 `HttpClient` 对象被存储到一个局部变量中，以便在操作方法中使用。

构造函数从配置的 `AppSettings` 部分检索两个键，即 `EmployeesApiUrl` 和 `CountriesApiUrl`。`EmployeesApiUrl` 和 `CountriesApiUrl` 的示例分别是 `/api/Employees` 和 `/api/Countries`。

#### 强类型配置

在前面的部分中，你将 `IConfiguration` 对象注入到 `EmployeeManagerController` 中，然后使用 `GetValue()` 方法检索 `EmployeesApiUrl` 和 `CountriesApiUrl` 的值。虽然在这个简单示例中这很有效，但有一种更好的方法来访问配置信息。你可以将所需的配置信息填充到一个对象中，然后以强类型的方式访问它。让我们快速了解一下如何实现。

假设你有一个名为 `WebApiConfig` 的类，如下所示：

```csharp
public class WebApiConfig
{
    public string BaseUrl { get; set; }
    public string EmployeesApiUrl { get; set; }
    public string CountriesApiUrl { get; set; }
}
```

如你所见，`WebApiConfig` 类有三个属性，即 `BaseUrl`、`EmployeesApiUrl` 和 `CountriesApiUrl`。这些属性与存储在 `appsettings.json` 的 `AppSettings` 部分下的相应配置键同名。

你可以在 `ConfigureServices()` 方法中将 `AppSettings` 中的值加载到 `WebApiConfig` 对象中，如下所示：

```csharp
services.Configure<WebApiConfig>(config.GetSection("AppSettings"));
```

`Configure<T>()` 方法接受一个配置部分（此处为 `AppSettings`），并注册一个填充了所需值的 `WebApiConfig` 对象。你可以在 `EmployeeManagerController` 中像这样访问此配置信息：

```csharp
public EmployeeManagerController(HttpClient client, IOptions<WebApiConfig> options)
{
    WebApiConfig config = options.Value;
}
```

如你所见，构造函数现在接受 `IOptions<T>` 参数。实际的 `WebApiConfig` 对象可以通过 `Value` 属性访问。检索后，你可以在需要的地方使用它的 `EmployeesApiUrl` 和 `CountriesApiUrl` 属性。

### 显示员工列表

为了显示员工列表（图 5-8），你需要创建 `ListAsync()` 操作方法和 `List` 视图。

![显示员工列表](../images/481875_1_En_5_Chapter/481875_1_En_5_Fig8_HTML.jpg)

图 5-8 显示员工列表

### 注意

由于 `EmployeeManagerController` 的操作被标记为异步方法，操作名称都带有 `Async` 后缀。例如，控制器中不再有 `List()` 操作，而是使用 `ListAsync()` 操作。

`ListAsync()` 操作负责从 API 获取所有员工信息，如代码清单 5-23 所示。

# `ListAsync()` 方法与异步操作

`ListAsync()` 操作使用 `async` 关键字标记，并返回一个 `Task<IActionResult>`。在方法内部，代码通过发送 GET 请求来调用 API 的 `Get()` 操作。这是通过 `HttpClient` 的 `GetAsync()` 方法完成的。`GetAsync()` 方法接受 Employees API 所在的 URL 部分（例如，`/api/Employees`），并返回包装在 `HttpResponseMessage` 对象中的响应。

```csharp
public async Task<List<Employee>> ListAsync()
{
    HttpResponseMessage response = await client.GetAsync(employeesApiUrl);
    string stringData = await response.Content.ReadAsStringAsync();
    var options = new JsonSerializerOptions
    {
        PropertyNameCaseInsensitive = true
    };
    List<Employee> data = JsonSerializer.Deserialize<List<Employee>>(stringData, options);
    return View(data);
}
```

**代码清单 5-23** `ListAsync()` 操作向 API 发送 GET 请求

`ReadAsStringAsync()` 方法从 `HttpResponseMessage` 对象中读取实际的 JSON 内容。

为了在 `List` 视图上呈现此 JSON 内容，需要将其转换为 `List<Employee>`。这是通过 `JsonSerializer` 类（位于 `System.Text.Json` 命名空间）的 `Deserialize()` 方法完成的。`Deserialize<T>()` 方法接受 JSON 字符串形式的内容，并将其转换为由 `T` 指定的类型（本例中为 `List<Employee>`）。你还可以在 `Deserialize()` 方法的第二个参数中指定解析 JSON 数据时要使用的设置。在本例中，`JsonSerializerOptions` 对象将 `PropertyNameCaseInsensitive` 属性设置为 `true`，表示解析操作应不区分大小写。

然后，`List<Employee>` 被传递给 `List` 视图，用于呈现员工列表。

在迄今为止创建的项目中，你使用了 Tag Helpers 来呈现用户界面。这次，你将使用 HTML Helpers 来完成这项工作。HTML Helpers 在用途上与 Tag Helpers 类似，但它们使用的是面向代码的语法，而不是 Tag Helpers 使用的面向标签的语法。ASP.NET Core 包含 `HtmlHelper` 类，该类公开了多种方法来呈现 HTML 元素。Razor 文件有一个 `Html` 属性，它是 `HtmlHelper` 类的一个实例。通过使用 `Html` 属性，你可以调用 `HtmlHelper` 的各种方法，并根据需要呈现用户界面。

代码清单 5-24 展示了 `List.cshtml` 的内容，说明了如何使用 HTML Helpers。

```cshtml
@model List<Employee>

<h2>List of Employees</h2>

@TempData["Message"]

@Html.ActionLink("Insert","Insert","EmployeeManager",null,new { @class= "linkbutton" })

<table class="table table-striped">
    <tr>
        <th>Employee ID</th>
        <th>First Name</th>
        <th>Last Name</th>
        <th>Title</th>
        <th>Actions</th>
    </tr>
    @foreach(var item in Model)
    {
        <tr>
            <td>@item.EmployeeID</td>
            <td>@item.FirstName</td>
            <td>@item.LastName</td>
            <td>@item.Title</td>
            <td>
                @Html.ActionLink("Update", "Update", "EmployeeManager", new { id=item.EmployeeID },new { @class="linkbutton"})
                @Html.ActionLink("Delete", "Delete", "EmployeeManager", new { id = item.EmployeeID }, new { @class = "linkbutton" })
            </td>
        </tr>
    }
</table>
```

**代码清单 5-24** `List.cshtml` 的内容

这段代码你应该很熟悉，因为在开发 Employee Manager 的 MVC 版本时，你使用了类似的代码。请注意用粗体标记的代码。它使用 `ActionLink` HTML Helper 来生成 Insert、Update 和 Delete 链接。`ActionLink()` 的第一个参数是链接的文本，而第二个和第三个参数分别表示操作名称和控制器名称。

### 注意
尽管异步操作带有 `Async` 后缀，但在 `ActionLink()` HTML Helper（以及一般的任何 URL）中使用这些操作名称时，`Async` 后缀会被省略。框架会自动将它们路由到正确的操作。

你还可以使用第四个和第五个参数指定 `id` 路由参数以及要应用于链接的 CSS 类。这些参数是匿名类型的对象，分别用于指定路由 `id` 值和 CSS 类名。

### 插入新员工

要插入新员工，你需要添加 `InsertAsync()` 操作和插入视图（图 5-9）。

![图 5-9 插入新员工](../images/481875_1_En_5_Chapter/481875_1_En_5_Fig9_HTML.jpg)

处理 GET 和 POST 请求的 `InsertAsync()` 操作如代码清单 5-25 所示。

```csharp
public async Task<IActionResult> InsertAsync()
{
    await FillCountriesAsync();
    return View();
}

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> InsertAsync(Employee model)
{
    await FillCountriesAsync();
    if (ModelState.IsValid)
    {
        string stringData = JsonSerializer.Serialize(model);
        var contentData = new StringContent(stringData, System.Text.Encoding.UTF8, "application/json");
        HttpResponseMessage response = await client.PostAsync(employeesApiUrl, contentData);
        if (response.IsSuccessStatusCode)
        {
            ViewBag.Message = "Employee inserted successfully!";
        }
        else
        {
            ViewBag.Message = "Error while calling Web API!";
        }
    }
    return View(model);
}
```

**代码清单 5-25** `InsertAsync()` 操作添加新员工

当你从员工列表页面点击“插入”链接时，会调用第一个 `InsertAsync()`。在其内部，它调用 `FillCountriesAsync()` 将所有国家放入 `ViewBag`，以便在下拉列表中显示。`FillCountriesAsync()` 辅助方法将在本章后面讨论。执行 `InsertAsync()` 后，浏览器中会显示一个空的插入视图。

第二个 `InsertAsync()` 通过模型绑定接收 `Employee` 对象。在其内部，它像之前一样调用 `FillCountriesAsync()`。然后，它使用 `ModelState.IsValid` 属性检查模型的有效性。如果模型包含有效数据，代码通过调用 API 来插入新员工。要插入员工，首先需要以 JSON 格式表示 `Employee` 对象。这是通过 `JsonSerializer` 类的 `Serialize()` 方法完成的。`Serialize()` 方法接受一个对象，并返回一个表示该对象的 JSON 格式字符串。这样得到的 JSON 字符串被包装到一个 `StringContent` 对象中。

为了启动插入操作，会调用 `HttpClient` 的 `PostAsync()` 方法。`PostAsync()` 方法向提供的 URL（本例中为 `/api/Employees`）发起一个 POST 请求，并携带一个包含要随 POST 请求发送的 JSON 数据的 `StringContent` 对象。`PostAsync()` 调用会调用 Employees API 的 `Post()` 操作。

# `PostAsync()`返回`HttpResponseMessage`对象

`PostAsync()`返回`HttpResponseMessage`对象。代码检查其`IsSuccessStatusCode`属性以确定API调用是否成功。如果响应的HTTP状态码在200–299范围内，`IsSuccessStatusCode`属性返回true；否则返回false。相应地，成功或错误信息被存储在`ViewBag`中，以便在插入视图上显示。

`InsertAsync()`操作将插入视图（`Insert.cshtml`）返回给浏览器。插入视图使用HTML辅助器进行渲染。插入视图的骨架如代码清单5-26所示。

```csharp
@model Employee
Insert New Employee
@ViewBag.Message
@using (Html.BeginForm("Insert", "EmployeeManager", FormMethod.Post))
{
...
...
}
```

代码清单5-26 插入视图的骨架

注意用粗体标记的代码。它使用`BeginForm()` HTML辅助器来渲染`<form>`元素。`BeginForm()`的第一个参数是提交时处理表单的操作名称（本例中为`InsertAsync()` POST操作）。第二个参数表示包含前面指定操作的控制器名称（本例中为`EmployeeManager`）。第三个参数表示提交表单的HTTP方法（本例中为POST）。表单内容包含在`@using`语句内。这确保了在该代码块之后也会输出`</form>`标签。

表单字段，如标签、文本框、下拉列表和按钮，都包含在`@using`代码块内。这些元素使用各种HTML辅助器进行渲染。代码清单5-27展示了此表单的一部分供你理解。

```csharp
@Html.LabelFor(m => m.FirstName) :

@Html.TextBoxFor(m => m.FirstName)
@Html.ValidationMessageFor(m => m.FirstName, null, new { @class = "message" })

...

@Html.LabelFor(m => m.BirthDate) :

@Html.TextBoxFor(m => m.BirthDate, null, new { type = "date" })
@Html.ValidationMessageFor(m => m.BirthDate, null, new { @class = "message" })

...

@Html.LabelFor(m => m.Country) :

@Html.DropDownListFor(m => m.Country, ViewBag.Countries as List,"Please select")
@Html.ValidationMessageFor(m => m.Country, null, new { @class = "message" })

@Html.LabelFor(m => m.Notes) :

@Html.TextAreaFor(m => m.Notes, 5, 40, null)
@Html.ValidationMessageFor(m => m.Notes, null, new { @class = "message" })

Save
```

代码清单5-27 使用HTML辅助器渲染表单字段

注意用粗体标记的代码。代码使用强类型HTML辅助器，如`LabelFor`、`TextBoxFor`、`ValidationMessageFor`、`DropDownListFor`和`TextAreaFor`来渲染表单字段。

`LabelFor()` HTML辅助器接受一个以lambda表达式形式表示的模型属性，并渲染一个`<label>`元素。类似地，`TextBoxFor()` HTML辅助器为指定的模型属性（本例中为`FirstName`）渲染一个文本框（`<input type="text" />`）。

注意`BirthDate`日期选择器是如何显示的。`<input>`元素的`type`属性通过一个匿名对象设置，表明其类型是`date`而非text。

`DropDownListFor()` HTML辅助器（`<select>`和`<option>` HTML元素）显示一个国家列表。这些国家从`ViewBag.Countries`属性中获取。回想一下，`FillCountries()`辅助方法将一个`List<SelectListItem>`存储到`ViewBag`中。这个`List`在此处被绑定到下拉列表。第三个参数表示要添加到下拉列表的默认空`<option>`元素（本例中为“请选择”）。

`TextAreaFor()` HTML辅助器渲染一个具有5行40列的`<textarea>`元素，用于输入备注。

为了显示字段级别的验证错误，在每个数据输入控件之后放置了`ValidationMessageFor()` HTML辅助器。它接受要显示错误消息（如果有）的模型属性。

最后，“保存”按钮将表单提交到指定的操作（本例中为`InsertAsync()` POST操作）。

为简洁起见，此处不讨论表单的所有字段。你可以从本书的代码下载中获取完整的`Insert.cshtml`。

### 注意

使用jQuery的客户端验证也可以与HTML辅助器一起使用。该过程与标签辅助器的过程基本相同，因此此处不再讨论。如果需要复习这些步骤，请阅读前面的章节。你可以从本书的代码下载中获取完整的代码文件集。

## 更新现有员工

当您从员工列表页面点击某个员工的“更新”链接时，将进入“更新现有员工”页面（图5-10）。

![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig10_HTML.jpg](img/481875_1_En_5_Fig10_HTML.jpg)

图5-10 更新视图显示员工详细信息以供编辑

为了更新现有员工，您需要两个`UpdateAsync()`操作和更新视图。处理GET请求的`UpdateAsync()`操作如清单5-28所示。

```csharp
public async Task UpdateAsync(int id)
{
await FillCountriesAsync();
HttpResponseMessage response = await client.GetAsync($"{employeesApiUrl}/{id}");
string stringData = await response.Content.ReadAsStringAsync();
var options = new JsonSerializerOptions
{
PropertyNameCaseInsensitive = true
};
Employee model = JsonSerializer.Deserialize(stringData, options);
return View(model);
}
```

清单5-28 获取待更新的现有员工

`UpdateAsync()`操作包含一个`id`参数，该参数代表待修改员工的`EmployeeID`。此`EmployeeID`作为路由参数从员工列表页面接收。

在方法内部，代码调用`FillCountriesAsync()`辅助方法将国家列表存储到`ViewBag`中。然后，代码使用`HttpClient`的`GetAsync()`方法向Employees API发起GET请求。这次，`EmployeeID`也作为URL的一部分传递。这会将请求映射到Employees API的`Get(id)`操作。

API返回的`Employee`对象通过`ReadAsStringAsync()`从`HttpResponseMessage`对象中解包。这些JSON格式的数据需要转换为`Employee`对象。这是通过`JsonSerializer`的`Deserialize<T>()`方法完成的。由此获得的`Employee`对象作为模型提供给更新视图。

点击“保存”按钮后，表单将提交给`UpdateAsync()`操作（POST请求）。此`UpdateAsync()`操作如清单5-29所示。

# ASP.NET Core 员工管理操作

## UpdateAsync 操作

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task UpdateAsync(Employee model)
{
    await FillCountriesAsync();
    if (ModelState.IsValid)
    {
        string stringData = JsonSerializer.Serialize(model);
        var contentData = new StringContent(stringData,
            System.Text.Encoding.UTF8, "application/json");
        HttpResponseMessage response = await client.PutAsync
            ($"{employeesApiUrl}/{model.EmployeeID}", contentData);
        if (response.IsSuccessStatusCode)
        {
            ViewBag.Message = "员工更新成功！";
        }
        else
        {
            ViewBag.Message = "调用 Web API 时出错！";
        }
    }
    return View(model);
}
```

清单 5-29：`UpdateAsync()` 操作调用 `HttpClient` 的 `PutAsync()` 方法。

`UpdateAsync()` 操作与之前讨论的 `InsertAsync()` POST 操作非常相似。不过，这次它使用 `HttpClient` 的 `PutAsync()` 方法向 API 发起 PUT 请求。`PutAsync()` 方法接受 API URL 和包装了修改后 `Employee` 对象的 `StringContent` 对象。请注意，URL 也包含了被修改 `Employee` 的 `EmployeeID`。根据 `HttpResponseMessage` 的 `IsSuccessStatusCode` 属性，通过 `ViewBag.Message` 属性在更新视图上显示成功或错误消息。

更新视图（`Update.cshtml`）使用 HTML 帮助器渲染其用户界面，与上一节讨论的插入视图非常相似。清单 5-30 展示了更新视图的骨架。

```razor
@model Employee
更新现有员工
@ViewBag.Message
@using (Html.BeginForm("Update", "EmployeeManager", FormMethod.Post))
{
...
}
```

清单 5-30：更新视图的骨架。

`BeginForm()` HTML 帮助器渲染一个 `<form>` 元素。这次，表单被配置为将其内容 POST 到 `EmployeeManager` 的 `UpdateAsync()` 操作。`<form>` 包含的表单字段集与插入视图的情况几乎相同。唯一的区别是 `EmployeeID` 不显示为可编辑字段。它通过一个隐藏字段提供给模型绑定，其值显示在一个 `<span>` 元素中。清单 5-31 展示了如何实现这一点。

```razor
@Html.LabelFor(m => m.EmployeeID) :

@Html.HiddenFor(m=>m.EmployeeID)
@Model.EmployeeID
```

清单 5-31：`EmployeeID` 存储在隐藏表单字段中。

如您所见，`HiddenFor()` HTML 帮助器将 `EmployeeID` 存储在一个隐藏的表单字段中。

### 删除现有员工

当您点击某个员工的“删除”链接时，会显示一个确认页面（图 5-11），用户可以删除该员工。

![图 5-11](../images/481875_1_En_5_Chapter/481875_1_En_5_Fig11_HTML.jpg)

图 5-11：删除员工前寻求确认。

要添加此功能，您需要两个操作和删除视图（`Delete.cshtml`）。显示确认页面的 `Delete` 操作与之前讨论的 `UpdateAsync(id)` 操作相同，此处不再赘述。为方便您快速参考，其代码如清单 5-32 所示。

```csharp
[ActionName("Delete")]
public async Task ConfirmDeleteAsync(int id)
{
    HttpResponseMessage response = await client.GetAsync($"{employeesApiUrl}/{id}");
    string stringData = await response.Content.ReadAsStringAsync();
    var options = new JsonSerializerOptions
    {
        PropertyNameCaseInsensitive = true
    };
    Employee model = JsonSerializer.Deserialize(stringData, options);
    return View(model);
}
```

清单 5-32：显示确认页面的 Delete 操作。

请注意 `[ActionName]` 属性的使用，它将 `ConfirmDeleteAsync()` 方法公开为 `Delete` 操作。

点击“删除”按钮后，表单将提交给 `DeleteAsync()` 操作。`DeleteAsync()` 操作如清单 5-33 所示。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task DeleteAsync(int employeeID)
{
    HttpResponseMessage response = await client.DeleteAsync($"{employeesApiUrl}/{employeeID}");
    if (response.IsSuccessStatusCode)
    {
        TempData["Message"] = "员工删除成功！";
    }
    else
    {
        TempData["Message"] = "调用 Web API 时出错！";
    }
    return RedirectToAction("List");
}
```

清单 5-33：`DeleteAsync()` 操作删除一个员工。

`DeleteAsync()` 操作接收一个 `EmployeeID` 作为其参数。在方法内部，代码调用 `HttpClient` 的 `DeleteAsync()` 方法。这会向 API 发起一个 DELETE 请求并执行其 `Delete()` 操作。请注意，`DeleteAsync()` 方法将待删除 `Employee` 的 `EmployeeID` 附加为 URL 的一部分。

根据 `IsSuccessStatusCode` 的值，成功或错误消息被存储在 `TempData` 字典中，并且控制权被重定向到 `EmployeeManagerController` 的 `ListAsync()` 操作。

向用户寻求确认的 `Delete.cshtml` 视图的骨架如清单 5-34 所示。

```razor
@model Employee
删除现有员工

警告：您即将删除一条员工记录。

@using (Html.BeginForm("Delete", "EmployeeManager", FormMethod.Post))
{
    @Html.HiddenFor(m=>m.EmployeeID)
    ...
    ...
}
```

清单 5-34：`Delete.cshtml` 的骨架。

请注意用粗体标记的代码。`BeginForm()` HTML 帮助器渲染包含员工详细信息的 `<form>` 元素。该表单被 POST 到 `EmployeeManager` 的 `DeleteAsync()` 操作。

除了显示被删除员工的详细信息外，`EmployeeID` 也通过 `HiddenFor()` HTML 帮助器存储在一个隐藏的表单字段中。这样，模型绑定会将 `EmployeeID` 绑定到 `DeleteAsync()` 操作的 `employeeID` 参数。

### FillCountriesAsync() 辅助方法

在 `InsertAsync()` 和 `UpdateAsync()` 操作中，你使用了 `FillCountriesAsync()` 方法，该方法将国家列表放入 `ViewBag` 中。`FillCountriesAsync()` 方法会调用 Countries API。清单 5-35 展示了此方法。

```
public async Task FillCountriesAsync()
{
    HttpResponseMessage response = await client.GetAsync(countriesApiUrl);
    string stringData = await response.Content.ReadAsStringAsync();
    var options = new JsonSerializerOptions
    {
        PropertyNameCaseInsensitive = true
    };
    List listCountries = JsonSerializer.Deserialize<List<Country>>(stringData, options);
    List<SelectListItem> countries = (from c in listCountries select new SelectListItem() { Text = c.Name, Value = c.Name }).ToList();
    ViewBag.Countries = countries;
    return true;
}
```

清单 5-35
`FillCountries` 调用 Countries API

`FillCountriesAsync()` 方法是一个异步方法，它向 Countries API 发起 GET 请求。这是通过 `HttpClient` 的 `GetAsync()` 方法完成的。这段代码你应该很熟悉，因为在调用 Employees API 时你使用了类似的代码。不同之处在于，数据是通过 `Country` 视图模型接收的。将国家数据转换为 `List<SelectListItem>` 后，数据被存储到 `ViewBag` 的 `Countries` 属性中。回想一下，Insert 和 Update 视图将国家下拉列表绑定到了 `ViewBag.Countries` 属性。

### 集成 ASP.NET Core Identity

在前面的章节中，你完成了 `EmployeeManagerController` 的构建。你已经构建了所有用于对 Employees 表执行 CRUD 操作的功能。你还可以将 ASP.NET Core Identity 集成到 Employee Manager 客户端应用程序中，以便要求用户提供用户名和密码才能登录系统。

集成 ASP.NET Core Identity 的过程与 ASP.NET Core MVC 和 ASP.NET Core Razor Pages 版本的应用程序中讨论的过程相同。为简洁起见，我将此集成工作留给你自己完成。你也可以从本书的源代码下载中获取客户端项目，以研究如何完成集成。

#### 注意

在此示例中，身份验证和授权是在客户端应用程序（`EmployeeManagerController`）中强制执行的。在接下来的章节中，你还将学习如何将安全性应用于 API 本身。

## 运行应用程序

现在 Employee Manager API 和客户端应用程序已准备就绪，你可以运行项目来检查一切是否按预期工作。由于客户端应用程序使用 API，你需要先运行 API 项目，然后再运行客户端项目。幸运的是，Visual Studio 允许你通过“解决方案属性页”对话框进行配置。图 5-12 显示了此对话框。

![../images/481875_1_En_5_Chapter/481875_1_En_5_Fig12_HTML.jpg](img/481875_1_En_5_Fig12_HTML.jpg)

图 5-12

配置多个启动项目

对话框中的“启动项目”部分允许你配置解决方案的启动方式。在这里，你需要选择“多个启动项目”选项，然后使用右侧的箭头按所需顺序排列项目。

完成此配置后，如果你按 F5，将首先启动 API 项目，然后启动客户端项目。然后，你可以使用客户端项目测试 CRUD 操作。

## 总结

在本章中，你学习了如何构建 ASP.NET Core Web API。你构建了两个 API，即 Employees 和 Countries。为了在 Employees API 内部对 Employees 表执行 CRUD 操作，你创建了存储库。在此过程中，你学习了如何使用 EF Core 执行原始 SQL 查询和存储过程。存储库使用 `AddScoped()` 方法注册到 DI 框架中。然后，你继续在 ASP.NET Core MVC 中构建客户端应用程序。客户端应用程序使用 `HttpClient` 类来调用 API。`HttpClient` 类在设计上是异步的，因此你还在 `EmployeeManagerController` 中创建了异步操作。`HttpClient` 使用 `AddSingleton()` 方法注册到 DI 框架中。API 和客户端以 JSON 格式传输数据。你使用了 `System.Text.Json` 命名空间中的类，例如 `JsonSerializer` 和 `JsonSerializerOptions`，来序列化和反序列化 JSON 格式的数据。

在此版本的 Employee Manager 中，客户端是一个独立的 Web 应用程序。在下一章中，你将创建一个 jQuery 客户端，该客户端调用 Web API 来完成工作。你还将学习使用 JWT 身份验证来保护 API。
```