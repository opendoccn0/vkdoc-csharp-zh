# 6. jQuery

在前一章中，你创建了 Web API 并使用 `HttpClient` 消费了它们。另一种流行的调用 Web API 的方式是使用 jQuery Ajax。jQuery 是一个功能丰富的 JavaScript 库，用于执行以 HTML 为中心的操作，例如 DOM 操作、事件处理、动画和 Ajax。成千上万的网站都在使用 jQuery，学习如何使用这个流行的客户端库执行 CRUD 操作是很有价值的。为此，本章将教你：

*   构建异步 Web API
*   使用 jQuery 库的 Ajax 功能调用 Web API
*   使用 Entity Framework Core 的异步方法
*   使用基于 JSON Web Token (`JWT`) 的身份验证方案执行用户身份验证

让我们开始吧。

> **注意**
> 本章假设你对 jQuery 库有基本的了解。虽然示例应用程序使用的 jQuery Ajax 功能会在遇到时进行讨论，但本章不会教你 jQuery 的基础知识。你可以考虑阅读 jQuery 官方文档（[`https://jquery.com`](https://jquery.com)）来熟悉该库。

## Ajax 概述

在真正查看本章示例的任何代码之前，有必要先了解什么是 Ajax，以及你的 Web 应用程序如何通过将其与 ASP.NET Core 集成而受益。

最初，Ajax 是 Asynchronous JavaScript and XML（异步 JavaScript 和 XML）的缩写。然而，现代 Web 应用程序更倾向于使用 JSON 而非 XML 作为数据传输格式。简而言之，Ajax 是浏览器客户端与服务器之间的一种通信方式，它利用了 HTML、XML、JSON 和 JavaScript 等现有技术。

让我们简要了解一下在 JavaScript 语境中什么是异步通信。考虑一个数据输入页面，它允许你输入某些数据，然后将这些数据提交给服务器。服务器处理这些数据，并将处理结果发送回浏览器。

在没有 Ajax 的情况下，这种通信采取以下形式：

*   用户向数据输入页面发起初始请求。
*   服务器将请求的页面发送到浏览器。
*   用户填写数据输入表单，然后通过提交表单将数据发送到服务器。
*   表单一旦提交，用户就无法再操作该表单，因为浏览器正在等待服务器发送响应。
*   服务器处理数据并将一些响应发送回浏览器。
*   一旦响应在浏览器中呈现，用户就可以再次与页面交互。

上述操作是一个同步操作，因为数据输入（客户端活动）和数据处理（服务器端活动）是依次发生的。

现在假设同一个页面是使用 Ajax 构建的。这种情况下，操作顺序如下：

*   用户向数据输入页面发起初始请求。
*   服务器将请求的页面发送到浏览器。
*   用户填写数据输入表单，然后通过提交表单将数据发送到服务器。
*   这次表单是使用 Ajax 提交的。Ajax 作为一种异步操作，可以通过 JavaScript 代码在后台执行。
*   即使浏览器正在等待服务器的响应，用户与页面的交互也不会中断。
*   服务器处理数据并将一些响应发送回浏览器。
*   浏览器可以通知用户有关响应的信息，以便采取进一步操作（如果有的话）。

因此，在 Ajax 通信中，用户与页面的交互和服务器处理可以并行发生。需要注意的是，在 Ajax 通信期间，你需要选择数据格式，例如 XML 或 JSON。上述 Ajax 通信是使用 JavaScript 和浏览器提供的 `XMLHttpRequest` 对象触发的。

jQuery 库将其 Ajax 功能封装到一组方法中，其中最重要的是 `$.ajax()`。其他方法依赖于 `$.ajax()` 方法来完成任务。因此，在本章构建的示例应用程序中，你将使用 `$.ajax()`。

> **注意**
> 本章开发的示例使用 jQuery 的 `$.ajax()` 方法来完成任务。要了解有关其他 Ajax 方法的更多信息，请阅读 [`https://api.jquery.com/category/ajax`](https://api.jquery.com/category/ajax)。

## 创建 ASP.NET Core Web 应用程序

你在本章中开发的示例作为一个 `EmployeeManager.Jquery` 项目存在。该项目包含所需的 Web API，以及使用这些 API 的 jQuery 客户端。`EmployeeManager.Jquery` 应用程序在三个地方使用了异步：

*   Web API 操作本质上是异步的。
*   执行 CRUD 操作的 Entity Framework Core 代码使用了异步方法（在适用的情况下）。
*   jQuery 客户端代码使用 `$.ajax()`，这是一种异步通信。

在前面的示例中，你一直在使用 ASP.NET Core Identity 来实现用户身份验证。在本示例中，你将学习使用基于 JSON Web Token (`JWT`) 的身份验证系统。有关 `JWT` 身份验证的更多详细信息，请参阅本章后面的章节。

你可以像在前几章中创建 MVC 和 Web API 项目一样，创建和配置 `EmployeeManager.Jquery` 项目。图 6-1 显示了完成后的 `EmployeeManager.Jquery` 项目在解决方案资源管理器中的加载情况。

![../images/481875_1_En_6_Chapter/481875_1_En_6_Fig1_HTML.jpg](img/481875_1_En_6_Fig1_HTML.jpg)

图 6-1

加载到解决方案资源管理器中的 `EmployeeManager.Jquery`

项目的整体组织与之前的示例非常相似，但存在一些差异。例如，`Controllers` 文件夹包含 API 控制器和 MVC 控制器。在接下来的章节中，你将开发构成此应用程序的几个部分，主要关注 Ajax 通信。你可以从本书的代码下载中获取此应用程序的完整代码。为简洁起见，此处不再讨论你已经了解的步骤（例如 EF Core 模型创建）。

> **注意**
> 在下一节中开发的 Web API 中，数据访问代码直接添加到操作中。这样做是为了简洁和简单。完成此应用程序后，你可以将数据访问代码移动到存储库中。

## Employees Web API 和 Countries Web API

`EmployeesController` 和 `CountriesController` 代表执行 CRUD 操作的 Web API 类。`EmployeesController` 的 `GetAsync()` 和 `GetAsync(id)` 操作如清单 6-1 所示。

```csharp
[HttpGet]
public async Task<IActionResult> GetAsync()
{
    List<Employee> data = await db.Employees.ToListAsync();
    return Ok(data);
}

[HttpGet("{id}")]
public async Task<IActionResult> GetAsync(int id)
{
    Employee emp = await db.Employees.FindAsync(id);
    return Ok(emp);
}
```

清单 6-1 `EmployeesController` 的 `GetAsync()` 和 `GetAsync(id)` 操作

`GetAsync()` 操作使用 `async` 关键字标记为异步操作，并返回一个 `Task<IActionResult>`。在内部，代码使用 IQueryable 的 `ToListAsync()` 方法检索所有员工。你可能已经猜到，`ToListAsync()` 是一个异步方法。请注意，`ToListAsync()` 行使用了 `await` 关键字。`List<Employee>` 使用 `Ok()` 方法返回给调用者。`Ok()` 方法将 `OkObjectResult` 对象返回给调用者，并将 HTTP 状态码设置为 200 (Ok)。在这种情况下，`List<Employee>` 也会返回给调用者。

`GetAsync(id)` 操作与刚刚讨论的 `GetAsync()` 操作类似。但是，它返回一个 `Task<Employee>`，因为只返回一个 `Employee`。在内部，它使用 `FindAsync()` 异步方法来查找具有匹配 `EmployeeID` 的 `Employee`。然后，`Employee` 对象在包装到 `Ok()` 方法中后返回给调用者。

> **说明**
> API 操作可以通过三种方式向调用方返回数据。它可以返回具体类型（如字符串或 `Employee`），也可以将数据包装在 `IActionResult` 的实现中，或者向调用方返回 `ActionResult<T>`。在上一章中，你使用了第一种技术。在本章中，你将使用第二种技术向 jQuery 客户端返回数据。

清单 6-2 展示了 `EmployeesController` 的 `PostAsync()` 操作，该操作向 `Employees` 表中插入一条新员工记录。

# 清单 6-2

```csharp
[HttpPost]
public async Task PostAsync([FromBody]Employee emp)
{
    if (ModelState.IsValid)
    {
        await db.Employees.AddAsync(emp);
        await db.SaveChangesAsync();
        return CreatedAtAction("Get", new { id = emp.EmployeeID }, emp);
    }
    else
    {
        return BadRequest();
    }
}
```
`PostAsync()` 操作插入新员工。

`PostAsync()` 操作是一个异步方法，并返回包装在 `Task` 中的 `IActionResult` 对象。`PostAsync()` 操作接受一个 `Employee` 对象作为其参数，该参数指示要添加到数据库中的新员工。

请注意以粗体标记的代码。第一行使用 `AddAsync()` 方法将员工添加到 `DbSet`。然后代码调用 `SaveChangesAsync()` 方法将更改持久化到数据库。请注意，`AddAsync()` 和 `SaveChangesAsync()` 是异步方法，因此各自的调用都使用了 `await` 关键字。

`PostAsync()` 操作向调用方返回成功状态码或错误状态码。操作成功完成通过使用 `CreatedAtAction()` 方法返回 `CreatedAtActionResult` 对象来表示。`CreatedAtAction()` 方法将 HTTP 状态码设置为 201（已创建），并设置 Location HTTP 头，指示新创建资源的 URI。它接受三个参数：用于生成 Location URL 的操作名称、生成 URL 时使用的路由数据以及新创建的资源。一个示例 Location URL 是 `/api/Employees/1234`，其中 1234 是新创建员工的 `EmployeeID`。

错误状态通过使用 `BadRequest()` 方法返回给调用方。`BadRequest()` 方法向调用方返回 `BadRequestObjectResult`，并将 HTTP 状态码设置为 400（错误请求），指示由于某些客户端错误，服务器无法处理该请求。

# 清单 6-3

```csharp
[HttpPut("{id}")]
public async Task PutAsync(int id, [FromBody]Employee emp)
{
    if (ModelState.IsValid)
    {
        db.Employees.Update(emp);
        await db.SaveChangesAsync();
        return NoContent();
    }
    else
    {
        return BadRequest();
    }
}
```
`PutAsync()` 操作更新员工

这段代码你应该很熟悉，因为它与 `PostAsync()` 操作非常相似。这次代码使用了 `Employees` `DbSet` 的 `Update()` 方法来更新员工。然后 `SaveChangesAsync()` 方法将更改保存到数据库。

操作成功完成通过使用 `NoContent()` 方法返回 `NoContentResult` 对象来表示。`NoContent()` 方法将 HTTP 状态码设置为 204（无内容）。错误状态通过像之前一样调用 `BadRequest()` 方法返回。

`EmployeesController` 的 `DeleteAsync()` 操作（用于删除员工）如清单 6-4 所示。

# 清单 6-4

```csharp
[HttpDelete("{id}")]
public async Task DeleteAsync(int id)
{
    Employee emp = await db.Employees.FindAsync(id);
    db.Employees.Remove(emp);
    await db.SaveChangesAsync();
    return NoContent();
}
```
`DeleteAsync()` 操作删除员工

请注意以粗体标记的代码。`DeleteAsync()` 操作首先使用 `Employees` `DbSet` 的 `FindAsync()` 方法查找要删除的员工。然后使用 `Remove()` 方法将该员工从 `DbSet` 中移除。接着 `SaveChangesAsync()` 方法从数据库中删除该员工。和之前一样，通过调用 `NoContent()` 方法向调用方返回成功状态码 204。

至此，`EmployeesController` 就完成了。按照同样的思路，你可以创建 `CountriesController`。`CountriesController` 只包含 `GetAsync()` 操作，如清单 6-5 所示。

# 清单 6-5

```csharp
[HttpGet]
public async Task GetAsync()
{
    List countries=await db.Countries.ToListAsync();
    return Ok(countries);
}
```
通过 `CountriesController` 返回国家列表

`GetAsync()` 操作非常简单，它使用 `ToListAsync()` 来具体化所有 `Country` 实体。然后通过将它们包装在 `Ok()` 方法中返回给调用方。

## EmployeeManager 控制器

`EmployeeManagerController` 非常简单明了。由于实际的 CRUD 调用是从 jQuery 代码发起的，因此 `EmployeeManagerController` 没有太多代码。它包含的操作只是将视图返回给客户端。清单 6-6 展示了这些操作，供你快速参考。

# 清单 6-6

```csharp
public IActionResult List()
{
    return View();
}
public IActionResult Insert()
{
    return View();
}
public IActionResult Update(int id)
{
    ViewBag.EmployeeID = id;
    return View();
}
public IActionResult Delete(int id)
{
    ViewBag.EmployeeID = id;
    return View();
}
```
`EmployeeManagerController` 包含在浏览器中渲染视图的操作

如你所见，`List()`、`Insert()`、`Update()` 和 `Delete()` 操作会渲染各自的视图。`Update()` 和 `Delete()` 操作有一个 `id` 参数，该参数存储在 `ViewBag` 中，以便在各自的视图上可以访问 `EmployeeID`。在 Ajax 更新和删除操作期间需要此 `EmployeeID`。

确保将这些操作返回的视图（`List.cshtml`、`Insert.cshtml`、`Update.cshtml` 和 `Delete.cshtml`）添加到 `Views/EmployeeManager` 文件夹中。

## 向项目添加 jQuery 库

在 Employee Manager 应用程序的早期版本中，你将一组 jQuery 文件包含在 `wwwroot\Scripts` 文件夹中。这些文件是各种数据输入表单的客户端验证所必需的。你在 `_Layout.cshtml` 文件中添加了对这些文件的 `<script>` 引用，如下所示：

在本示例中，你还需要将这些文件包含在 `wwwroot\Scripts` 文件夹中。特别是核心 jQuery 库（`jquery.js`）和 jQuery 验证插件（`jquery.validate.js`）对于本章的示例非常重要。图 6-2 显示了放置在 `Scripts` 文件夹中的这些文件。

![../images/481875_1_En_6_Chapter/481875_1_En_6_Fig2_HTML.jpg](img/481875_1_En_6_Fig2_HTML.jpg)
图 6-2

放置在 `wwwroot\Scripts` 文件夹中的 jQuery 库和 jQuery 验证插件文件

由于 `EmployeeManager.Jquery` 使用 jQuery Ajax 来调用 Web API，因此表单的渲染和处理方式将发生变化：
*   数据输入表单不再使用 Tag Helpers 或 HTML Helpers。它们使用纯 HTML 标记。
*   表单在从服务器发送时不会预加载数据。相反，数据是从客户端脚本加载的。
*   由于表单不使用 Tag Helpers/HTML Helpers，因此数据注解验证不用于执行验证。你需要使用 jQuery 验证插件设置验证规则。
*   插入、更新和删除操作通过捕获“保存/删除”按钮的点击事件以编程方式启动。

## 显示员工列表

员工列表由`List.cshtml`视图（图 6-3）通过 jQuery Ajax 渲染而成。jQuery 代码调用 Employees API 的 `GetAsync()` 操作，并动态生成员工列表。

![../images/481875_1_En_6_Chapter/481875_1_En_6_Fig3_HTML.jpg](img/481875_1_En_6_Fig3_HTML.jpg)

图 6-3

显示员工列表

为了实现此功能，请打开`List.cshtml`文件并添加如清单 6-7 所示的 HTML 标记。

```
员工列表

插入

员工 ID
名
姓
职位
操作

清单 6-7
List.cshtml 的标记
```

这个标记非常直接，你应该会感到熟悉。页面顶部有一个使用锚点标签助手（Anchor Tag Helper）渲染的“插入”链接。更重要的是紧随其后的 HTML 表格。`<table>` 有一个 `employeeList` 的 id。jQuery 代码在向表格添加各种行时会使用这个 id。由于行是动态添加的，因此“更新”和“删除”链接也是通过代码渲染的。

现在，在`List.cshtml`的顶部（就在页面标题上方），添加一个如清单 6-8 所示的脚本块。

```
$(document).ready(function () {
});

清单 6-8
jQuery ready() 方法
```

在这段代码中，`$` 指的是 jQuery 对象。括号中的内容称为 jQuery 选择器。这里使用的是 `document` 选择器。选择器有多种类型，你将在后续章节中使用其中一些。jQuery 选择器返回零个或多个 DOM 元素。这里，代码选择了页面的 document 对象并调用了它的 `ready()` 方法。

`ready()` 方法接受一个匿名函数，该函数将在页面的 HTML 文档对象模型（DOM）在浏览器中可访问时被调用。你希望在浏览器加载完`List.cshtml`之后才调用 Employees API，以便 `employeeList` 表格可被访问。`ready()` 方法可以帮助你轻松确保这一点。

实际调用 Employees API 的 jQuery 代码位于传递给 `ready()` 方法的匿名函数内部，如清单 6-9 所示。

```
var options = {};
options.url = "/api/employees";
options.type = "GET";
options.dataType = "json";
options.beforeSend = function (request) {
...
};
options.success = function (data) {
...
};
options.error = function (xhr) {
...
}
$.ajax(options);
清单 6-9
向 Employees API 的 GetAsync() 操作发起 Ajax 调用
```

这段代码创建了一个名为 `options` 的新 JavaScript 对象。然后在此 `options` 对象上设置了一系列属性。这些属性配置了向 Employees API 发起的 Ajax 调用，总结如下（请记住，jQuery 作为一个 JavaScript 库，是区分大小写的）：

*   `url` 属性指示 API 端点 URL。Ajax 请求将发送到此目标 URL。

*   `type` 属性指示用于调用 API 的 HTTP 动词。在这种情况下，使用 GET 动词，因为你要调用 API 的 `GetAsync()` 操作。

*   `dataType` 属性指示从 API 返回的数据类型。这里使用的是 JSON。其他可能性包括 XML、HTML 和字符串。

*   `beforeSend` 属性是一个回调函数，在发起 Ajax 调用之前被调用。

*   `success` 属性是一个回调函数，在 API 调用成功完成时被调用。

*   `error` 属性是一个回调函数，在 API 调用失败时被调用。

最后，代码调用 jQuery 的 `$.ajax()` 方法来发起 Ajax 调用。包含配置设置的 `options` 对象作为参数传递给 `$.ajax()` 调用。

现在，我们来讨论代码中提到的三个回调函数：`beforeSend`、`success` 和 `error`。`beforeSend` 回调非常简单，如清单 6-10 所示。

```
options.beforeSend = function (xhr) {
$("h3.message").html("请稍候...");
};
清单 6-10
beforeSend 回调函数
```

这里，回调函数接受一个 `jqXHR` 类型的对象。`jqXHR` 基本上是 `XMLHttpRequest` 对象的超集。虽然代码目前没有使用 `xhr` 参数，但你仍然将其添加到签名中，因为你在实现 JWT 身份验证时会用到它。

在回调函数内部，它使用 jQuery 的 CSS 选择器获取应用了 `message` CSS 类的 `<h3>` 元素。然后，它使用 `html()` 方法将 `<h3>` 元素的 HTML 内容设置为一条进度消息。这样，用户可以得知后台正在进行 Ajax 进度。你也可以使用精美的图形或动画来代替文本消息。

Ajax 调用成功完成后调用的 success 函数如清单 6-11 所示。

```
options.success = function (data) {
data.forEach(function (element) {
var row = "";
row += "<tr>";
row += "<td>" + element.employeeID + "</td>";
row += "<td>" + element.firstName + "</td>";
row += "<td>" + element.lastName + "</td>";
row += "<td>" + element.title + "</td>";
row += "<td><a href='/EmployeeManager/Update/" + element.employeeID + "'>更新</a></td>";
row += "<td><a href='/EmployeeManager/Delete/" + element.employeeID + "'>删除</a></td>";
row += "</tr>";
$("#employeeList").append(row);
});
$("h3.message").html("");
if (sessionStorage.hasOwnProperty("message")) {
$("h3.message").html(sessionStorage.getItem("message"));
sessionStorage.removeItem("message");
}
};
清单 6-11
成功回调函数向表格添加行
```

success 函数接收从 API 返回的值作为其参数。回想一下，Employees API 的 `GetAsync()` 操作返回一个 `Employee` 对象列表。因此，success 函数接收一个 `Employee` 对象数组作为其参数。

在函数内部，代码使用数组的 `forEach()` 方法遍历数组。每次迭代形成一个表格行（`<tr>` 元素）。每行包含输出员工 `employeeID`、`firstName`、`lastName` 和 `title` 的列。请注意，服务器端属性名称（如 `EmployeeID`、`FirstName` 和 `LastName`）会自动转换为它们对应的驼峰式名称。这样做是因为在 JavaScript 世界中，驼峰式命名非常常见和流行。

请注意，表格行还包含“更新”和“删除”链接。这些链接分别指向 `EmployeeManagerController` 的 `Update()` 和 `Delete()` 操作。还要注意，`employeeID` 通过路由参数传递给这些操作。

一旦创建了一行的 HTML 标记，就使用 `append()` 方法将该行添加到 `employeeList` 表格中。为了获取 `employeeList` 表格，使用了 jQuery 的 ID 选择器（# 后跟 HTML 元素的 id）。添加完表格行后，通过将进度消息的值设置为空字符串来清除它。

接下来，在删除操作期间，删除页面会将一条成功消息设置到客户端的 `sessionStorage` 对象中。`sessionStorage` 对象是一种客户端存储机制，允许你存储任意的键值对。`sessionStorage` 对象在当前会话期间一直存在。如果你关闭浏览器标签页或浏览器窗口，则 `sessionStorage` 中的所有数据都将被丢弃。代码检查 `sessionStorage` 对象是否包含一个名为 `message` 的键。这是通过 `hasOwnProperty()` 方法完成的。如果 `message` 属性存在，`hasOwnProperty()` 方法返回 true。然后使用 `getItem()` 方法检索 `message`，并将其赋值给 `<h3>` 元素。然后使用 `remove()` 方法从 `sessionStorage` 中移除 `message` 键。

在调用 Employees API 时如果出现任何错误，则会调用 error 回调函数，如清单 6-12 所示。

```
options.error = function (xhr) {
    $("h3.message").html("Error while calling the API");
}
```

代码清单 6-12 API 调用失败时执行错误回调函数

错误回调函数接收一个 `jqXHR` 对象，与 `beforeSend` 回调函数类似。在回调函数内部，错误信息会显示在 `<h3>` 元素中，以便用户能够获知错误信息。

## 插入新员工

在员工列表页面点击“插入”链接，会跳转到另一个页面，您可以在该页面插入新员工（图 6-4）。

![../images/481875_1_En_6_Chapter/481875_1_En_6_Fig4_HTML.jpg](img/481875_1_En_6_Fig4_HTML.jpg)

图 6-4 插入新员工

`Insert.cshtml` 使用纯 HTML 标记来渲染数据录入表单。该标记如代码清单 6-13 所示。请注意，为清晰起见，清单中省略了与插入操作不直接相关的标记。

```
Insert New Employee
...
    First Name : ...
...
    Last Name : ...
...
    Title : ...
...
    Birth Date : ...
...
    Hire Date : ...
...
    Country : ...
        Please select ...
...
    Notes : ...
...
    Save ...
...
```

代码清单 6-13 `Insert.cshtml` 的标记

`<form>` 元素的 id 为 `insertForm`。表单的 action 和 method 属性未设置，因为表单不是通过传统的 HTML 方式提交的；而是使用 Ajax 调用将数据发送到服务器。

表单内部有一系列用于输入各种数据的表单字段。请注意，这些元素的 id 和 name 属性分别设置为 `firstName`、`lastName`、`title`、`birthDate`、`hireDate`、`country` 和 `notes`。`id` 属性主要用于 jQuery 代码，而 `name` 属性则在使用 jQuery 验证插件配置验证规则时使用。

表单验证在 jQuery 的 `ready()` 回调函数中配置。这段代码涉及设置验证规则、验证消息等任务。这里为了简单起见，只进行了必要的配置。您可以访问 jQuery 验证插件的官方网站（[`https://jqueryvalidation.org`](https://jqueryvalidation.org)）获取更详细的信息。配置验证的 jQuery 代码如代码清单 6-14 所示。

```
$("#insertForm").validate({
    rules: {
        firstName: {
            required: true,
            maxlength: 10
        },
        lastName: {
            required: true,
            maxlength: 20
        },
        title: {
            required: true,
            maxlength: 30
        },
        birthDate: "required",
        hireDate: "required",
        country:"required",
        notes: {
            maxlength: 500
        }
    },
    messages: {
        firstName: "Invalid First Name",
        lastName: "Invalid Last Name",
        title: "Invalid Title",
        birthDate: "Invalid Birth Date",
        hireDate: "Invalid Hire Date",
        country:"Invalid Country",
        notes: "Invalid Notes"
    },
    errorClass: "message"
});
```

代码清单 6-14 配置表单验证规则

这段代码在 `insertForm` 上初始化了 jQuery 验证插件。通过 jQuery 的 ID 选择器（`#insertForm`）选中 `insertForm`，然后对其调用 `validate()` 方法并传入配置详情。配置详情通过一个 JavaScript 对象字面量传递，总结如下：

*   这里使用了三个主要的配置属性——`rules`、`messages` 和 `errorClass`。
*   `rules` 属性包含一组表单字段及其应用的验证规则。例如，`firstName` 输入字段的验证规则包括 `required` 和 `maxlength`。`required` 属性设置为 `true`，表示该字段为必填项。`maxlength` 属性设置为 `10`，表示该字段最多可输入十个字符。同理，其他表单字段的验证规则也按此方式配置。
*   `messages` 属性包含一组要为表单字段显示的验证错误消息。例如，如果 `firstName` 输入字段的任何验证规则失败，则会显示“Invalid First Name”。
*   `errorClass` 属性指示一个 CSS 类，当表单字段包含无效数据时，该类会应用于这些字段和错误消息。

除了指定验证规则，您也可以以 HTML5 属性的形式指定它们。例如，`firstName` 的验证规则也可以这样指定：

因此，根据您的需求和偏好的编码风格，您可以选择其中一种方式来指定验证规则。

一旦 `Insert.cshtml` 在浏览器中加载，您就需要发起一个对 Countries API 的 Ajax 请求，以获取所有国家的列表。然后将此列表填充到“国家”下拉列表中。代码清单 6-15 展示了如何实现这一点（将此代码放在初始化 jQuery 验证插件之后立即执行）。

```
var options = {};
options.url = "/api/countries";
options.type = "GET";
options.dataType = "json";
options.beforeSend = function (request) {
    $("h3.message").html("Wait...");
};
options.success = function (countries) {
    for (var i = 0; i < countries.length; i++) {
        $("#country").append("<option>" + countries[i].name + "</option>");
    }
    $("h3.message").html("");
};
options.error = function (xhr) {
    $("h3.message").html("Error while calling the API!");
};
$.ajax(options);
```

代码清单 6-15 填充国家下拉列表

这段代码您应该很熟悉，因为您在 `List.cshtml` 中使用了类似的代码。这里，代码通过发起一个 GET 请求来调用 Countries API 的 `GetAsync()` 操作。`options` 对象的 `url` 和 `type` 属性已相应设置。

看一下 `success` 回调函数。它接收一个 `countries` 数组作为参数，因为 Countries API 返回一个 `Country` 对象的列表。在回调函数内部，一个 `for` 循环遍历 `countries` 数组，并逐个将国家添加到“国家”下拉列表中。jQuery 的 `append()` 方法接受一个 HTML 标记并将其追加到选中的元素中。一个 `<select>` 元素包含 `<option>` 子元素，因此各种 `<option>` 元素被追加到“国家”下拉列表中。

通过调用 jQuery 的 `$.ajax()` 方法并将 `options` 对象传递给它来发起 Ajax 调用。

当用户填写完各种表单字段并点击“保存”按钮时，您需要调用 Employees API 的 `PostAsync()` 操作，并将新员工保存到数据库中。这需要处理“保存”按钮的点击事件（代码清单 6-16）。

```
$("#save").click(function () {
    if ($("#insertForm").valid()) {
```

var `options` = {};

`options`.url = "/api/employees";

`options`.type = "POST";

var `obj` = {};

`obj`.firstName = `$("#firstName").val()`;

`obj`.lastName = `$("#lastName").val()`;

`obj`.title = `$("#title").val()`;

`obj`.birthDate = `$("#birthDate").val()`;

`obj`.hireDate = `$("#hireDate").val()`;

`obj`.country = `$("#country").val()`;

`obj`.notes = `$("#notes").val()`;

`options`.data = `JSON.stringify(obj)`;

`options`.contentType = "application/json";

`options`.beforeSend = function (request) {

  `$("h3.message").html("Wait...")`;

};

`options`.success = function () {

  `$("h3.message").html("Employee inserted successfully!")`;

};

`options`.error = function (xhr) {

  `$("h3.message").html("Error while calling the API!")`;

};

`$.ajax(options)`;

}

});

`代码清单 6-16`

调用 `Employees` API 的 `PostAsync()` 操作

该代码使用 `jQuery` 的 `click()` 方法来指定一个回调函数，当用户点击“保存”按钮时执行该函数。仅当所有表单字段都包含有效值时，才会发起 `Ajax` 请求。这一点通过 `jQuery` 验证插件的 `valid()` 方法进行检查。如果表单有效（`valid()` 返回 `true`），则创建 `options` 对象并设置其各种属性。

由于您想要调用 `Employees` API 的 `PostAsync()` 操作，因此类型设置为 `POST`。在发起 `POST` 请求时，您还需要发送新员工的详细信息。这些详细信息被填充到一个名为 `obj` 的 `JavaScript` 对象中。请注意如何使用 `val()` 方法从表单字段中检索值。请记住，`obj` 的属性名称必须与 `Employee` 的属性名称匹配。

然后，使用 `JSON.stringify()` 方法将 `obj` `JavaScript` 对象转换为其等效的 `JSON` 格式。`JSON.stringify()` 方法在所有现代浏览器中都可用。它接受一个 `JavaScript` 对象并将其转换为等效的 `JSON` 格式。生成的 `JSON` 字符串被赋值给 `options` 对象的 `data` 属性。

`contentType` 属性用于指示随请求发送的数据的内容类型。由于员工数据以 `JSON` 格式发送，因此 `contentType` 设置为 `application/json`。

`beforeSend` 回调函数向用户显示一条进度消息，指示 `Ajax` 调用正在进行中。

如果 `Web API` 调用成功，则调用 `success` 回调函数，并向用户显示一条成功消息。

如果 `API` 调用失败，则调用 `error` 回调函数，并向用户显示一条错误消息。

最后，使用 `jQuery` 的 `$.ajax()` 方法发起 `Ajax` 调用。

## 更新现有员工

在员工列表页面上，每个员工行都有“更新”和“删除”链接。单击“更新”链接会跳转到更新员工页面，在该页面中，该员工的现有详细信息会呈现出来以供编辑（图 6-5）。

![../images/481875_1_En_6_Chapter/481875_1_En_6_Fig5_HTML.jpg](img/481875_1_En_6_Fig5_HTML.jpg)

`图 6-5` 更新现有员工

“更新现有员工”页面看起来与“插入新员工”页面类似，只是各个控件的值现在填充了被修改员工的详细信息。作为主键的 `EmployeeID` 不能被修改。

`Update.cshtml` 包含一个 `<form>`，它与上一节中的表单非常相似。不过，这次它还将被修改的 `EmployeeID` 嵌入到一个隐藏的表单字段中。如代码清单 6-17 所示。

```html
...
员工 ID : ...
@ViewBag.EmployeeID ...
```

`代码清单 6-17` `Update.cshtml` 将 `EmployeeID` 嵌入为隐藏表单字段

如您所见，`updateForm` 在一个 `<span>` 元素中显示 `EmployeeID`，并将其值存储在一个隐藏的表单字段中。回想一下，`EmployeeManagerController` 的 `Update()` 操作将 `EmployeeID` 存储到 `ViewBag` 中。这里正在检索相同的 `ViewBag` 属性并将其赋值给隐藏的表单字段。

`updateForm` 的其他表单字段与之前的表单非常相似，因此此处不再讨论。连接表单验证和填充国家/地区下拉列表的过程与之前完全相同，因此也不再赘述。

一旦国家/地区下拉列表填充完毕，您需要向 `Employees` `API` 发起一个 `Ajax` 请求，该请求将调用 `GetAsync(id)` 操作。这是必要的，因为您需要将现有员工的详细信息填充到各个表单字段中，以便用户可以根据需要进行修改。此 `Ajax` 调用如代码清单 6-18 所示。

```javascript
var options = {};
options.url = "/api/employees/" + $("#employeeID").val();
options.type = "GET";
options.dataType = "json";
options.beforeSend = function (request) {
    $("h3.message").html("请稍候...");
};
options.success = function (data) {
    $("#firstName").val(data.firstName);
    $("#lastName").val(data.lastName);
    $("#title").val(data.title);
    $("#birthDate").val(data.birthDate.substring(0, 10));
    $("#hireDate").val(data.hireDate.substring(0, 10));
    $("#country").val(data.country);
    $("#notes").val(data.notes);
    $("h3.message").html("");
};
options.error = function () {
    $("h3.message").html("调用 API 时出错！");
};
$.ajax(options);
```

`代码清单 6-18` 使用现有员工详细信息填充表单字段

请注意以粗体显示的代码。这次，`options` 对象的 `url` 属性还包含了要检索其详细信息的 `EmployeeID`。`EmployeeID` 是从隐藏的表单字段中检索的。

`success` 函数接收从服务器获取其详细信息的 `Employee` 对象。然后，代码使用从 `API` 接收到的详细信息填充各个表单字段，例如 `firstName`、`lastName`、`title`、`birthDate`、`hireDate`、`country` 和 `notes`。请注意使用 `val()` 方法来设置表单字段的值。还要注意 `birthDate` 和 `hireDate` 值的赋值方式。默认情况下，`Web API` 以 `ISO` 日期格式返回日期：`yyyy-MM-ddThh:mm:ss`。由于这些字段是日期字段，因此在将值分配给输入字段之前，需要修剪时间部分。这是使用 `JavaScript` 的 `substring()` 方法完成的（您也可以使用其他 `JavaScript` 技术来获取 `yyyy-MM-dd` 格式的日期值）。一旦表单字段值被赋值，进度消息就会被移除。

像之前一样，使用 `$.ajax()` 方法发起 `Ajax` 调用。

当用户更改员工详细信息并单击“保存”按钮时，您需要调用 `Employees` `API` 的 `PutAsync()` 操作，以便将更改保存到数据库中。这需要处理“保存”按钮的点击事件，如代码清单 6-19 所示。

```javascript
$("#save").click(function () {
    if ($("#updateForm").valid()) {
        var options = {};
        options.url = "/api/employees/" + $("#employeeID").val();
        options.type = "PUT";
        var obj = {};
```

## 调用 Employees API 的 PutAsync() 操作

`obj.employeeID = parseInt($("#employeeID").val());`

`obj.firstName = $("#firstName").val();`

`obj.lastName = $("#lastName").val();`

`obj.title = $("#title").val();`

`obj.birthDate = $("#birthDate").val();`

`obj.hireDate = $("#hireDate").val();`

`obj.country = $("#country").val();**

`obj.notes = $("#notes").val();`

`options.data = JSON.stringify(obj);`

`options.contentType = "application/json";`

`options.beforeSend = function (request) {`

`$("h3.message").html("请稍候...");`

`};`

`options.success = function () {`

`$("h3.message").html("员工更新成功！");`

`};`

`options.error = function (xhr) {`

`$("h3.message").html("调用 API 时出错！");`

`};`

`$.ajax(options);`

`}`

`});`

`代码清单 6-19`

这段代码与插入新员工的代码非常相似。请注意以粗体显示的代码。这次，`url` 属性还包含了 `EmployeeID`。此 `EmployeeID` 被提供给 `PutAsync()` API 操作的 `id` 参数。此外，由于这是一个更新操作，`type` 属性中指定的 HTTP 动词是 `PUT`。还要注意使用 JavaScript 的 `parseInt()` 方法将隐藏输入字段中的字符串 `EmployeeID` 转换为整数。

最后，`$.ajax()` 接受包含配置设置的 `options` 对象并发起 Ajax 调用。

## 删除现有员工

当您在 `List.cshtml` 中单击某个员工记录的“删除”链接时，会显示一个确认页面，警告用户即将删除该员工。

一旦用户确认删除，该员工将从数据库中被删除（图 6-6）。

![../images/481875_1_En_6_Chapter/481875_1_En_6_Fig6_HTML.jpg](img/481875_1_En_6_Fig6_HTML.jpg)
图 6-6 确认删除员工

当 `Delete.cshtml` 在浏览器中渲染时，你需要发起一个 Ajax 调用，获取特定 `EmployeeID` 的员工详细信息。为了显示这些详细信息，你可以使用 `<span>` 元素，如清单 6-20 所示。为清晰起见，此处仅展示部分完整标记。

```
删除现有员工

警告：您即将删除一条员工记录。

员工 ID：

@ViewBag.EmployeeID

名字：

姓氏：

...

...

删除

清单 6-20

在 `<span>` 元素中显示员工详细信息
```

回想一下，`EmployeeManagerController` 的 `Delete()` 操作将 `EmployeeID` 存储在 `ViewBag` 中。该 `EmployeeID` 被存储在一个隐藏的输入字段中，以便 jQuery Ajax 代码知道要删除哪个员工。显示员工详细信息的 `<span>` 元素具有 id 属性：`firstName`、`lastName`、`title`、`birthDate`、`hireDate`、`country` 和 `notes`。这些 `<span>` 元素将被赋予稍后讨论的 jQuery 代码中的相应值。此外，还有一个 `Delete` 按钮，可用于启动删除操作。

加载员工详细信息的 jQuery 代码与之前一样，放在 `ready()` 方法中。清单 6-21 展示了具体实现方式。

```
var options = {};

options.url = "/api/employees/" + $("#employeeID").val();

options.type = "GET";

options.dataType = "json";

options.beforeSend = function (request) {

$("h3.message").html("Wait...");

};

options.success = function (data) {

$("#firstName").html(data.firstName);

$("#lastName").html(data.lastName);

$("#title").html(data.title);

$("#birthDate").html(data.birthDate.substring(0, 10));

$("#hireDate").html(data.hireDate.substring(0, 10));

$("#country").html(data.country);

$("#notes").html(data.notes);

$("h3.message").html("");

};

options.error = function (xhr) {

$("h3.message").html("Error while calling the API!");

};

$.ajax(options);

清单 6-21

jQuery 代码从 Employees API 加载员工详细信息
```

该代码向 Employees API 发起一个 GET 请求，并在 URL 中传递 `EmployeeID`。这样，Employees API 的 `GetAsync(id)` 操作被调用，并返回一个特定的员工。该员工对象在成功回调函数中被接收。在成功回调内部，代码使用 `html()` 方法将值赋给各个 `<span>` 元素。`beforeSend` 回调和错误回调非常简单，与之前的调用相同。最后，`$.ajax()` 方法接受包含各种配置设置的 `options` 对象，并启动 Ajax 调用。

当用户点击 Delete 按钮时，会向服务器发起另一个 Ajax 调用来删除该员工。这需要在 jQuery 代码中处理 Delete 按钮的点击事件。清单 6-22 展示了具体实现方式。

```
$("#delete").click(function () {

var options = {};

options.url = "/api/employees/" + $("#employeeID").val();

options.type = "DELETE";

options.contentType = "application/json";

options.beforeSend = function (request) {

$("h3.message").html("Wait...");

};

options.success = function () {

sessionStorage.setItem("message", "Employee deleted successfully!");

window.location.href = "/EmployeeManager/List";

};

options.error = function (xhr) {

$("h3.message").html("Error while calling the API!");

};

$.ajax(options);

});

清单 6-22

通过调用 DeleteAsync() 操作删除员工
```

# 点击回调函数

点击回调函数首先配置 `options` 对象。请注意，`options` 对象的 `type` 属性被设置为 `DELETE`，以便调用 Employees API 的 `DeleteAsync()` 操作。同时注意，存储在隐藏输入字段中的 `EmployeeID` 被附加到 `url` 属性指定的 URL 中。员工成功删除后，会调用 `success` 回调。在回调内部，一条成功消息被存储在 `sessionStorage` 对象的 `message` 键中。然后用户被重定向到员工列表页面。回想一下，`List.cshtml` 会向用户显示存储在 `sessionStorage` 中的成功消息。最后，使用 `$.ajax()` 方法启动 Ajax 调用。

至此，你的应用程序已准备好执行 CRUD 操作。你可以运行应用程序，检查所有 jQuery Ajax 调用是否按预期工作。在接下来的章节中，你将把基于 JSON Web Token (JWT) 的身份验证方案集成到 Employee Manager 应用程序中。

# 基于 JSON Web Token (JWT) 的身份验证概述

在前面的章节中，你使用了 ASP.NET Core Identity 来对用户进行身份验证和授权。你知道 ASP.NET Core Identity 在其功能中使用了基于 Cookie 的身份验证。尽管基于 Cookie 的身份验证对许多应用程序来说效果很好，但在某些情况下，开发者更倾向于使用替代方案。请考虑以下几点：

*   Cookie 会在请求-响应周期中自动在浏览器和服务器之间传输。这种自动的 Cookie 传输可能会使 Web 应用程序面临 CSRF/XSRF 攻击的风险。
*   浏览器自动发送 Cookie 仅适用于同源请求。这意味着跨域调用无法有效使用 Cookie 身份验证。
*   Cookie 主要适用于基于浏览器的客户端。非浏览器客户端（如移动应用）可能无法处理 Cookie。

考虑到这一点，越来越多的现代 Web 应用程序，尤其是单页应用程序 (SPA) 和 Web API，倾向于使用替代方案来替代传统的 Cookie 身份验证。其中一种流行的替代方案就是所谓的 JSON Web Token 或 JWT。

## 什么是 JWT？

JWT 是一种在客户端和服务器之间传递用户数据的开放标准。JWT 更安全，也可以与非浏览器客户端一起使用。JWT 由三部分组成，即头部、载荷和签名：

```
header.payload.signature
```

头部部分包含诸如用于生成签名的算法等信息，并且是一个 JSON 对象。
载荷部分包含要存储在 JWT 内部的数据或声明。例如，用户 ID 和角色可以作为 JWT 载荷的一部分。
基于头部和载荷，使用某种算法（如 HS256，即 HMAC with SHA-256）生成加密哈希。生成此哈希时使用了一个密钥。生成的哈希数据随后作为 JWT 的签名部分附加。

> **注意**
> 此处仅介绍 JWT 的简化版本，旨在让你对 JWT 的整体生成过程有一个简要的了解。讨论所有涉及的编码和哈希技术超出了本书的范围。

与浏览器自动将 Cookie 传递给服务器不同，JWT 需要显式地传递给服务器。因此，简化的操作流程如下：

*   客户端将安全凭据（如用户名和密码）发送到服务器进行验证。
*   服务器验证用户名和密码。
*   如果验证正确，服务器生成并向客户端颁发一个 JWT。
*   客户端接收令牌并将其存储在某个位置。
*   在向服务器请求任何资源时，客户端将之前颁发的 JWT 添加到 `Authorization` 标头中。
*   服务器读取 `Authorization` 标头以检索 JWT。
*   如果令牌有效，服务器执行客户端请求的操作。

该操作流程如图 6-7 所示。

![JWT 认证流程简图](img/481875_1_En_6_Fig7_HTML.jpg)

### 图 6-7
JWT 认证流程简图

从图中可以看出，存在三个不同的部分——客户端、认证服务和 CRUD 服务。用户通过向认证服务发送用户名和密码来登录系统。这里假设认证服务和 CRUD 服务属于同一个应用程序。不过，认证服务也可以是第三方服务。认证服务首先通过验证提供的用户名和密码来对用户进行身份验证。如果信息有效，它会创建一个 JWT 并将其颁发给该用户。现在，用户可以调用 CRUD 服务（或任何其他特定于应用程序的服务）。在此过程中，用户通过 `Authorization` 标头发送 JWT。CRUD 服务验证传入的 JWT。如果 JWT 有效，则继续调用所请求的操作。操作的结果会发送回用户。

就 Employee Manager 而言，JWT 由 `SecurityController` 创建——这是一个负责用户注册和登录的 Web API。`SecurityController` 将在后续章节中讨论。

# 添加对 JWT 认证的支持

既然你已经熟悉了基于 JWT 的认证，那么让我们为本章前面开发的 Employee Manager 添加 JWT 认证支持。在接下来的章节中，你将逐步添加此支持，第一步是为用户信息定义一个数据存储。

## 存储用户详细信息

ASP.NET Core Identity 将用户和角色详细信息（例如 `UserName`、`Password` 和 `Email`）存储在特定的 SQL Server 表中；你从前几章的示例中已经熟悉了这些表。既然你想使用不同的认证方案（此处为 JWT），你还需要决定这些详细信息的存储位置。在本示例中，你为此目的在 Northwind 数据库中创建一个新表。通常的做法是创建三个表，即 `Users`、`Roles` 和 `UserRoles`，分别用于存储用户详细信息、角色详细信息以及用户与角色的映射关系。然而，为简单起见，此处你只创建一个名为 `Users` 的表，其架构如图 6-8 所示。

![添加到 Northwind 数据库的 Users 表](img/481875_1_En_6_Fig8_HTML.jpg)

### 图 6-8
添加到 Northwind 数据库的 `Users` 表

如你所见，`Users` 表包含以下列：`UserID`、`UserName`、`Password`、`Email`、`FullName`、`BirthDate` 和 `Role`。列名不言自明。`Role` 列保存分配给用户的角色名称。在本示例中，一个用户只分配了一个角色——Manager。因此，这种简单的安排适用于 Employee Manager。请注意，所有这些详细信息都以纯文本形式存储。在更真实的场景中，你应该考虑采用某种加密策略来存储这些详细信息。

将 `Users` 表添加到 Northwind 数据库后，你可以创建映射到此表的 `User` 实体类。`User` 类如代码清单 6-23 所示。

```csharp
public class User
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    [Required]
    [Display(Name ="User ID")]
    public int UserID { get; set; }

    [Required]
    [StringLength(20)]
    [Display(Name = "User Name")]
    public string UserName { get; set; }

    [Required]
    [StringLength(20)]
    [Display(Name = "Password")]
    public string Password { get; set; }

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

    [Required]
    [StringLength(50)]
    [Display(Name = "Role")]
    public string Role { get; set; }
}
```

**代码清单 6-23**
`User` 类映射到 `Users` 表

`User` 类包含多个属性，例如 `UserID`、`UserName`、`Password`、`Email`、`FullName`、`BirthDate` 和 `Role`。这些属性映射到你刚刚创建的 `Users` 表的列。

确保将 `Users` `DbSet` 添加到 `AppDbContext` 中，以便可以通过 EF Core 访问用户数据：

```csharp
public class AppDbContext:DbContext
{
    ...
    public DbSet<User> Users { get; set; }
}
```

# 启用和配置 JWT 认证

既然你已经创建了 `Users` 表和 `User` 实体类，就可以为你的 Web 应用程序启用 JWT 认证了。你在 `Startup` 类的 `ConfigureServices()` 方法中执行此操作。然而，在继续处理 `ConfigureServices()` 之前，你需要添加这个 NuGet 包——`Microsoft.AspNetCore.Authentication.JwtBearer`。该包代表一个启用 JWT 认证功能的 ASP.NET Core 中间件。

现在，将代码清单 6-24 中所示的配置信息添加到 `appsettings.json` 中。

```json
"Jwt": {
  "Key": "c65decd0-c396-4083-a71e-f8ad42cf7f7d",
  "Issuer": "Employee Manager Security API",
  "Audience": "Employee Manager Client App"
}
```

代码清单 6-24：将 JWT 配置添加到 `appsettings.json`

这里，添加了一个名为 `Jwt` 的配置节，其中包含三个键——`Key`、`Issuer` 和 `Audience`。`Key` 是用于签署 JWT 的密钥。在此示例中，使用了一个 GUID 作为示例。`Issuer` 键指示表示 JWT 颁发者的字符串值。颁发者是颁发 JWT 的一方。在本示例中，`SecurityController` Web API 是颁发者。`Audience` 是指示 JWT 预期接收者的一方。在本示例中，jQuery 客户端是接收者。

JWT 携带颁发者和接收者详细信息，这些信息可在验证 JWT 时使用。颁发给一个应用程序的 JWT 不应被另一个应用程序使用。这通过使用颁发者和接收者值来确保。在更真实的场景中，你应该将这些键设置为更有意义的值，例如指示相应各方的 URI。

这些详细信息（`Key`、`Issuer` 和 `Audience`）在代码中的两个不同位置使用。首先，在创建新的 JWT 时使用它们。这发生在 `SecurityController` 中（稍后讨论）。其次，在配置 JWT 认证时使用这些详细信息，以便在调用 Employees Web API 和 Countries Web API 时提供的 JWT 可以对照这些详细信息进行验证。这发生在应用程序启动时（稍后讨论）。这些值存储在 `appsettings.json` 中，以避免在源代码中硬编码。

然后打开 `Startup` 类并使用以下命名空间：

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
```

接下来，转到 `ConfigureServices()` 方法，并在该方法末尾添加代码清单 6-25 中所示的配置。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    ...
    ...
    services.AddAuthentication
    (JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters =
        new TokenValidationParameters
        {
            ClockSkew = TimeSpan.Zero,
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = config["Jwt:Issuer"],
            ValidAudience = config["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(config["Jwt:Key"]))
        };
    });
}
```

代码清单 6-25：在 `ConfigureServices()` 方法中配置 JWT 认证

该代码使用 `AddAuthentication()` 方法指定认证方案为 `JwtBearerDefaults.AuthenticationScheme`。接着，`AddJwtBearer()` 方法配置了验证 JWT 时使用的各种参数。`ValidateIssuer`、`ValidateAudience`、`ValidateLifetime` 和 `ValidateIssuerSigningKey` 属性均设置为 true，表示 JWT 的颁发者、受众、生存期和签名密钥应与指定值进行验证。这些信息的值通过 `ValidIssuer`、`ValidAudience` 和 `IssuerSigningKey` 属性提供。JWT 的生存期在生成时指定。`ValidIssuer`、`ValidAudience` 和 `IssuerSigningKey` 的值从 `appsettings.json` 中获取（请参阅之前的讨论）。请注意，`IssuerSigningKey` 被分配了一个 `SymmetricSecurityKey` 对象。`SymmetricSecurityKey` 对象通过传递存储在 `appsettings.json` 中的密钥字节数组来构造。

一旦 `ConfigureServices()` 完成，转到 `Configure()` 并像往常一样调用 `UseAuthentication()` 和 `UseAuthorization()` 方法（列表 6-26）。

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    ...
    app.UseStaticFiles();
    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();
    ...
}
```

列表 6-26：启用认证和授权

这些方法在 HTTP 管道中连接了认证和授权中间件。

## 创建新用户账户

创建新用户账户和让用户登录应用程序的操作在 `SecurityController` 中完成。`SecurityController` 的 `Register()` 操作执行此功能，如列表 6-27 所示。

```csharp
[HttpPost]
[Route("[action]")]
public IActionResult Register([FromBody]Register userDetails)
{
    var usr = from u in db.Users
              where u.UserName == userDetails.UserName
              select u;
    if (usr.Count() <= 0)
    {
        var user = new User();
        user.UserName = userDetails.UserName;
        user.Password = userDetails.Password;
        user.Email = userDetails.Email;
        user.FullName = userDetails.FullName;
        user.BirthDate = userDetails.BirthDate;
        user.Role = "Manager";
        db.Users.Add(user);
        db.SaveChanges();
        return Ok("用户创建成功。");
    }
    else
    {
        return BadRequest("用户名已存在。");
    }
}
```

列表 6-27：`SecurityController` 的 `Register()` 操作创建新用户账户

通常，API 操作的调用由 HTTP 动词决定。Security API 包含两个公共操作：`Register()` 和 `SignIn()`。这两个操作都通过 POST 请求调用。因此，为了区分这两个请求，需要通过路由来识别它们。这就是添加到 `Register()` 操作上的 `[Route]` 属性的作用。添加带有 `[action]` 令牌的 `[Route]` 属性意味着底层操作将通过此 URL 调用：`/api/Security/Register`。`Register()` 操作通过 `Register` 模型类接收新用户账户的详细信息。`Register` 模型类与之前章节中使用的相同，因此此处不再赘述。

在 `Register()` 操作内部，会检查具有相同 `UserName` 的用户是否已存在。如果 `UserName` 不存在，代码会继续创建一个新的 `User` 对象，并将其添加到 `Users` DbSet 中。然后调用 `SaveChanges()` 将用户详细信息保存到 Users 数据库表中。请注意，`User` 对象的 `Role` 属性被设置为 Manager。一旦用户被添加到数据库，就会向调用方发送一条成功消息。

> **注意**
> 此处，您在用户注册时为其分配了 Manager 角色。在更实际的情况下，您将拥有单独的用户管理和角色管理页面，允许您创建角色、删除角色以及为用户分配角色。

如果数据库中已存在该 `UserName`，则会向调用方发送一条错误消息。

`Register()` 操作通过 jQuery Ajax 从 `Register.cshtml` 调用。为简洁起见，此处不讨论 `Register.cshtml` 的 HTML 标记和 jQuery 验证插件配置。您可以从本书的源代码中获取这些内容。调用 `Register()` 操作的 jQuery Ajax 调用如列表 6-28 所示。

```javascript
$("#create").click(function () {
    if ($("#registerForm").valid()) {
        var options = {};
        options.url = "/api/security/register";
        options.type = "POST";

        var obj = {};
        obj.userName = $("#userName").val();
        obj.password = $("#password").val();
        obj.confirmPassword = $("#confirmPassword").val();
        obj.email = $("#email").val();
        obj.fullName = $("#fullName").val();
        obj.birthDate = $("#birthDate").val();

        options.data = JSON.stringify(obj);
        options.contentType = "application/json";
        options.dataType = "text";

        options.success = function (msg) {
            $("h3.message").html(msg);
            $("#userName").val("");
            $("#password").val("");
            $("#confirmPassword").val("");
            $("#email").val("");
            $("#fullName").val("");
            $("#birthDate").val("");
        };

        options.error = function () {
            $("h3.message").html("调用 API 时出错！");
        };

        $.ajax(options);
    }
});
```

列表 6-28 使用 jQuery Ajax 调用 `Register()` 操作

这段代码您应该很熟悉，因为在编写 CRUD 操作时您使用了类似的代码。该代码像之前一样创建了 `options` 对象。这次，`options` 对象的 `url` 属性设置为 `/api/security/register`，因为您想要调用 `Register()` 操作。`type` 属性设置为 `POST`。用户账户详细信息（如 `UserName`、`Password`、`Email`、`FullName` 和 `BirthDate`）从各个表单字段中获取，然后封装到一个 JavaScript 对象中。该对象的 JSON 等效形式被设置为 `options` 对象的 `data` 属性。此数据随 Ajax 请求一起发送到 Security API。`success` 回调从 Security API 接收一条成功消息。该消息显示在 `<h3>` 元素中，并且各个表单字段被清空。最后，代码使用 `$.ajax()` 方法发起一个 Ajax 调用。

## 登录应用程序

为了登录应用程序，用户在登录页面上指定用户名和密码。登录页面向 Security API 的 `SignIn()` 操作发起一个 Ajax 请求。`SignIn()` 操作如列表 6-29 所示。

```csharp
[HttpPost]
[Route("[action]")]
public IActionResult SignIn([FromBody]SignIn loginDetails)
{
    var query = from u in db.Users
                where u.UserName == loginDetails.UserName
                && u.Password == loginDetails.Password
                select u;

    if (query.Count() > 0)
    {
        var tokenString = GenerateJWT(loginDetails.UserName);
        return Ok(new { token = tokenString });
    }
    else
    {
        return Unauthorized();
    }
}
```

列表 6-29 `SignIn()` 操作签发 JWT

`SignIn()` 操作也像 `Register()` 操作一样，使用了 `[Route]` 特性进行修饰。它接受一个包含 `UserName` 和 `Password` 的 `SignIn` 对象作为参数。`SignIn` 类与之前的示例非常相似，只是它没有 `RememberMe` 属性（因为本示例中未使用 Cookie）。为简洁起见，此处不再赘述 `SignIn` 类。

在 `SignIn()` 操作内部，代码会检查 `Users` 表中是否存在 `UserName` 和 `Password` 的组合。如果存在，则 `query.Count()` 大于 0，表明用户的登录凭据有效。如果用户凭据有效，代码会继续使用 `GenerateJWT()` 辅助方法生成一个新的 JWT。`GenerateJWT()` 方法将在稍后讨论。

由 `GenerateJWT()` 方法生成的 JWT 会通过 `Ok()` 方法封装到一个 `OkObjectResult` 中。`OkObjectResult` 会向调用方返回 HTTP 状态码 200，并附带指定的内容（此处为 JWT）。在本例中，内容是一个匿名对象，其 `token` 属性被设置为生成的 JWT。

如果用户验证失败，则会使用 `Unauthorized()` 方法向调用方返回一个 `UnauthorizedResult` 对象。`UnauthorizedResult` 对象会向浏览器返回 HTTP 状态码 401，表明用户无权访问某个资源。

`SignIn()` 操作所使用的 `GenerateJWT()` 辅助方法如代码清单 6-30 所示。

```csharp
private string GenerateJWT(string userName)
{
    var usr = (from u in db.Users
               where u.UserName == userName
               select u).SingleOrDefault();

    var claims = new List();
    claims.Add(new Claim(ClaimTypes.Name,usr.UserName));
    claims.Add(new Claim(ClaimTypes.Role, usr.Role));

    var securityKey = new SymmetricSecurityKey(
        Encoding.UTF8.GetBytes(config["Jwt:Key"]));

    var credentials = new SigningCredentials(
        securityKey,
        SecurityAlgorithms.HmacSha256);

    var token = new JwtSecurityToken(
        issuer: config["Jwt:Issuer"],
        audience: config["Jwt:Audience"],
        expires: DateTime.Now.AddHours(12),
```

## 创建和签名 JWT

现在我们已经创建了 `Claim` 对象的 `List`，可以创建 `JwtSecurityToken` 对象了。代码清单 6-30 所示的完整 `GenerateJWT()` 方法创建并返回 JWT。

`GenerateJWT()` 方法接受一个用户名作为其参数。在方法内部，它会获取一个包含该用户详细信息的 `User` 对象。然后，它会创建一个 `Claim` 对象的 `List`（请确保使用了 `System.Security.Claims` 命名空间）。声明是关于用户的一条陈述。例如，用户的姓名、电子邮件或角色都可以被视为该用户做出的声明。这里，两个 `Claim` 对象被添加到列表中——一个持有 `UserName`，另一个持有分配给用户的 `Role`。请注意，添加的声明的类型是通过 `ClaimTypes` 类指定的。

然后，基于配置文件中指定的安全 `Key`，创建一个 `SymmetricSecurityKey` 对象（`Microsoft.IdentityModel.Tokens` 命名空间）。`SymmetricSecurityKey` 类表示一个用于加密目的的密钥，该密钥通过对称算法生成。回想一下，您之前在 `Startup` 类的 `ConfigureServices()` 方法中使用过这个类。

接下来，通过传入之前创建的安全密钥和要使用的安全算法，创建一个 `SigningCredentials` 对象（`Microsoft.IdentityModel.Tokens` 命名空间）。在本例中，使用了 `HmacSha256` 算法。基于这些详细信息，`SigningCredentials` 对象可以生成用于签署 JWT 的数字签名。

然后，创建一个新的 `JwtSecurityToken` 对象。`JwtSecurityToken` 类表示一个 JWT，其构造函数中提供了多条信息。

`issuer` 参数指示此 JWT 的颁发者，其值从配置文件中获取。`audience` 参数指示此 JWT 的预期接收者或受众，其值从配置文件中获取。`expires` 参数指示一个 `DateTime`，在此时间点之后，所创建的 JWT 将被视为过期。在本例中，过期时间设置为 12 小时，但您可以根据需要更改此值。`signingCredentials` 参数指示一个 `SigningCredentials` 对象，用于对所创建的 JWT 进行数字签名。`claims` 参数指示属于此 JWT 的声明列表。

然后，创建一个 `JwtSecurityTokenHandler` 类的对象。`JwtSecurityTokenHandler` 类用于创建和验证 JWT。`JwtSecurityTokenHandler` 的 `WriteToken()` 方法接受之前创建的 `JwtSecurityToken` 对象，并创建一个表示该 JWT 的字符串。最后，该字符串令牌被返回给调用方（本例中为 `SignIn()` 操作）。

```csharp
var tokenHandler = new JwtSecurityTokenHandler();
var stringToken = tokenHandler.WriteToken(token);
return stringToken;
}
```

**代码清单 6-30**  
`GenerateJWT()` 方法创建一个新的 JWT

## 调用 API 以签名并存储 JWT

现在您已经了解了如何从 Security API 创建和颁发 JWT，接下来让我们讨论调用 Security API 的 `SignIn()` 操作的 jQuery Ajax 代码。为简洁起见，此处不讨论 HTML 标记和验证规则的配置。包含必要 jQuery Ajax 代码的“登录”按钮的点击事件处理程序如代码清单 6-31 所示。

```javascript
$("#signin").click(function () {
    if ($("#signinForm").valid()) {
        var options = {};
        options.url = "/api/security/signin";
        options.type = "POST";

        var obj = {};
        obj.userName = $("#userName").val();
        obj.password = $("#password").val();
        options.data = JSON.stringify(obj);
        options.contentType = "application/json";
        options.dataType = "json";

        options.success = function (obj) {
            sessionStorage.setItem("token", obj.token);
            sessionStorage.setItem("userName", $("#userName").val());
            window.location.href = "/EmployeeManager/List";
        };
        options.error = function () {
            $("h3.message").html("无法登录");
        };
        $.ajax(options);
    }
});
```

**代码清单 6-31**  
调用 `SignIn()` 操作并在客户端存储 JWT

这段代码你应该很熟悉，因为在本章前面你已经多次使用过类似的代码。请注意，`options` 对象的 `url` 属性指向 `SignIn()` 操作。用户输入的用户名和密码被封装在 `obj` JavaScript 对象中，并随 `POST` 请求一起发送。

请注意用粗体标记的代码。它显示了 `success` 回调函数，该函数在 API 调用成功时执行。`success` 回调函数接收一个包含由 `SignIn()` 操作颁发的 JWT 的对象。该 JWT 以 `token` 为键名保存在浏览器的 `sessionStorage` 对象中。用户的登录名也存储在 `sessionStorage` 的 `username` 键中。这样，服务器颁发的 JWT 就存储在客户端机器上了。你可以在调用 Employees API（稍后讨论）时使用这个持久化的 JWT。

一旦 JWT 和用户名存储在 `sessionStorage` 中，用户就会被重定向到 `/EmployeeManager/List`，以便渲染员工列表页面。这是通过 `window.location.href` 属性实现的。

> **注意**  
> 在这里，你使用 `sessionStorage` 对象来持久化服务器颁发的 JWT。当你关闭浏览器窗口或标签页时，`sessionStorage` 会被清空。下次访问应用程序时，你需要获取另一个令牌。如果你愿意，也可以将令牌存储在 `localStorage` 对象中，该对象在浏览器会话之间是持久保留的。

如果在登录操作期间发生错误，则会调用 `error` 回调函数，向用户显示错误消息。

## 注销应用程序

注销应用程序需要移除存储在 `sessionStorage` 对象中的 JWT。执行此操作的 jQuery 代码位于布局文件 (`Layout.cshtml`) 中。请查看清单 6-32，其中显示了 `_Layout.cshtml` 的一个片段。

```html
<h2 id="userName"></h2>
<form id="signoutForm">
    <input type="button" id="signout" value="注销" />
</form>
```

**清单 6-32**  
显示用户名和注销按钮

标记显示了一个 `id` 为 `userName` 的 `<h2>` 元素和一个 `id` 为 `signoutForm` 的 `<form>` 元素。`signoutForm` 包含 `signout` 按钮。`userName` 元素用于显示当前登录到应用程序的用户名，而点击 `signout` 按钮则会移除存储在 `sessionStorage` 中的 JWT。

清单 6-33 展示了 jQuery 代码如何使用这些元素。

```javascript
$(document).ready(function () {
    if (sessionStorage.hasOwnProperty("userName")) {
        $("#userName").html("您已登录为 " + sessionStorage.getItem("userName"));
    }
    else {
        $("#signoutForm").hide();
    }

    $("#signout").click(function () {
        sessionStorage.removeItem("token");
        sessionStorage.removeItem("userName");
        window.location.href = "/EmployeeManager/SignIn";
    });
});
```

**清单 6-33**  
用于显示用户名和让用户注销应用程序的 jQuery 代码

当浏览器中显示任何页面时，都会执行 `ready()` 方法中的代码。该代码检查 `sessionStorage` 对象是否包含 `userName` 键。如果包含 `userName` 键，则表示当前有用户登录到应用程序。因此，代码会在 `<h2>` 元素中显示用户名。如果 `userName` 键不存在，则表示当前没有用户登录到应用程序，因此 `signoutForm` 保持隐藏状态。
`signout` 按钮的点击事件处理程序会从 `sessionStorage` 对象中移除 `token` 和 `userName` 键。通过将 `window.location.href` 属性设置为 `/EmployeeManager/SignIn`，用户被重定向到登录页面。

# 在所有页面上强制实施身份验证

现在登录和注销操作已经完成，你可以继续保护 Employees API 和执行 CRUD 操作的页面了。

## 打开 Employees API

并用 `[Authorize]` 属性装饰控制器类：

```csharp
[Route("api/[controller]")]
[Authorize(Roles = "Manager")]
public class EmployeesController : ControllerBase
{
    ...
}
```

### 如你所见

`[Authorize]` 属性的用法与之前的示例完全相同，尽管这次你使用的是 JWT 身份验证。唯一的区别是 `EmployeesController` 是一个 API 控制器类。当你添加 `[Authorize]` 属性时，Employees API 将只允许授权用户调用其操作。

## 从客户端发送 JWT

由于 Employees API 现在需要 JWT 身份验证，你应该在发起 Ajax 调用时发送存储在 `sessionStorage` 中的 JWT。清单 6-34 展示了 `List.cshtml` 的一部分，说明了如何实现这一点。

```javascript
$(document).ready(function () {
    if (!sessionStorage.hasOwnProperty("token")) {
        window.location.href = "/EmployeeManager/SignIn";
    }
    ...
    options.beforeSend = function (xhr) {
        xhr.setRequestHeader("Authorization",
            "Bearer " + sessionStorage.getItem("token"));
        $("h3.message").html("请稍候...");
    };
    ...
});
```

清单 6-34：从客户端向服务器发送 JWT

### 请注意用粗体显示的代码

当页面在浏览器中加载时，代码会检查 JWT 是否存储在 `sessionStorage` 中。这是通过检查 `sessionStorage` 中是否存在 `token` 键来完成的。如果不存在 JWT，则用户被重定向到登录页面。
`beforeSend` 回调函数在发起 Ajax 请求之前设置 `Authorization` HTTP 头。这是通过 `jqXHR` 对象的 `setRequestHeader()` 方法完成的。`Authorization` 头包含用于向服务器验证用户身份的凭据。在这里，你想向服务器发送一个 JWT 持有者令牌。因此，`Authorization` 头的值是一个字符串——`Bearer` 后跟来自 `sessionStorage` 的实际 JWT。

## 处理 401 未授权响应

如果请求不包含 JWT，或者令牌已过期，或者令牌无效，则 Employees API 会返回 HTTP 状态码 401（未授权）。你需要在 `error` 回调函数中检查此状态码，如清单 6-35 所示。

```javascript
options.error = function (xhr) {
    if (xhr.status == 401) {
        window.location.href = "/EmployeeManager/SignIn";
    }
    $("h3.message").html("调用 API 时出错");
};
```

清单 6-35：如果 JWT 无效，Employees API 返回 401 – 未授权状态码

```
`jqXHR` 对象的 `status` 属性指示从服务器返回的 HTTP 状态码。如果是 `401`（未授权），则用户被重定向到登录页面。确保将前面讨论的代码添加到所有参与 CRUD 操作的页面中。至此，使用 `jQuery Ajax` 的 `Employee Manager` 应用程序就完成了。请验证用户注册、登录和注销操作是否与 CRUD 操作一样按预期工作。

## 总结

在本章中，你使用 `ASP.NET Core MVC`、`Web API` 和 `jQuery Ajax` 创建了 `Employee Manager` 应用程序。你学习了如何使用 `jQuery` 的 `$.ajax()` 方法调用 `Web API`。你使用 `jQuery Ajax` 编写了 CRUD 操作，然后实现了基于 `JWT` 的身份验证。在保护 `API` 和 `SPA` 方面，`JWT` 身份验证是一种流行的身份验证方案。你学习了如何使用 `.NET Core` 类配置和生成 `JWT`。你还学习了如何使用客户端脚本存储和发送服务器颁发的 `JWT`。尽管本章讨论的示例大量使用了 `jQuery Ajax`，但它并不是一个单页应用程序（`SPA`）。在下一章中，你将使用 `ASP.NET Core` 和 `Angular` 将 `Employee Manager` 开发成一个 `SPA`。

## 7. Angular

在本章中，你将把员工管理器应用程序开发为一个 `Angular SPA`（单页应用程序）。`Angular` 是一个 `JavaScript` 框架，允许你构建丰富的客户端应用程序，并提供组件、指令、数据绑定、表单处理、服务和依赖注入等诸多功能。`Angular` 应用程序使用 `TypeScript`（`JavaScript` 的超集）编写。`TypeScript` 是一种类型化语言，提供了许多面向对象特性，如类、接口和数据类型。`TypeScript` 代码会被编译（通常称为转译）为纯 `JavaScript`，以便在任何浏览器中使用。你在本章中开发的员工管理器应用程序通过 `ASP.NET Core Web API` 公开其 `CRUD` 功能。用户认证也通过 `Web API` 和 `JWT` 完成。`Angular` 前端利用 `Angular` 的 `HttpClient` 来使用这些 `Web API`。具体来说，本章将教你：
*   使用 `Angular` 构建 `SPA`
*   使用 `Angular` 的 `HttpClient` 类来利用 `ASP.NET Core Web API`
*   使用 `Angular` 命令行界面（`CLI`）创建 `Angular` 应用程序、组件和服务
*   使用 `Angular` 响应式表单（也称为模型驱动表单）验证和处理表单
*   将 `ASP.NET Core` 的 `JWT` 认证方案与 `Angular` 应用程序集成

让我们开始吧。

**注意**：本章假设你对 `Angular` 和 `TypeScript` 有基本的了解。虽然示例应用程序使用的 `Angular` 特性会在遇到时进行讨论，但本章并不试图教你 `Angular` 的基础知识。你可以考虑阅读 `Angular` 官方文档（[`https://angular.io`](https://angular.io)）和 `TypeScript` 官方文档（[`www.typescriptlang.org`](http://www.typescriptlang.org)）以获取更多详细信息。本章还假设你已在开发机器上安装了 `Node.js` 和 `Angular CLI`。更多详情请阅读 `Angular` 官方网站。

### 项目结构概览

你在本章中构建的员工管理器应用程序为了开发方便，被分为两个应用程序。第一个应用程序是一个 `ASP.NET Core API` 应用程序，托管员工管理器所使用的 `Web API`。这意味着员工 `API`、国家 `API` 和安全 `API` 都是此应用程序的一部分。这些 `Web API` 与你上一章构建的完全相同，因此此处不再讨论。第二个应用程序是一个 `Angular` 应用程序，代表 `Web API` 的前端。它包含 `Angular` 应用程序的各种组成部分，如类、组件和服务。在开发过程中，`ASP.NET Core` 应用程序和 `Angular` 应用程序作为两个独立的项目存在。因此，它们之间的通信是跨域通信。由于浏览器默认禁止跨域调用，你需要在 `ASP.NET Core` 应用程序中启用 `CORS`（跨域资源共享）。

**注意**：如果通信双方的原点不同，则称该通信为跨域通信。原点由方案、主机和端口组成。为了接受来自不同原点的请求，`Web` 服务器应配置为包含 `Access-Control-Allow-Origin` HTTP 标头。你可以在 [`https://docs.microsoft.com/en-us/aspnet/core/security/cors`](https://docs.microsoft.com/en-us/aspnet/core/security/cors) 阅读更多关于 `CORS` 的信息。

开发完成后，生成的 `Angular` 应用程序将成为 `ASP.NET Core` 应用程序的一部分，因此不再需要启用 `CORS`。图 7-1 展示了包含 `Web API` 的 `ASP.NET Core` 项目的整体布局。

![图 7-1](img/481875_1_En_7_Fig1_HTML.jpg)

**图 7-1**：包含 `Web API` 的 `ASP.NET Core` 项目

如你所见，`EmployeeManager.Angular` 项目的大部分组成部分与你上一章开发的 `EmployeeManager.Jquery` 项目相同。这里没有 `Views` 文件夹，因为应用程序的用户界面由 `Angular` 提供。同时请注意，`EF Core` 模型及相关类与 `EmployeeManager.Jquery` 项目相同。你可以从本章的源代码下载中获取完整的 `EmployeeManager.Angular` 项目。

图 7-2 展示了代表员工管理器前端的 `Angular SPA`。

![图 7-2](img/481875_1_En_7_Fig2_HTML.jpg)

**图 7-2**：`Angular` 应用程序提供员工管理器的前端

**注意**：简单来说，单页应用程序或 `SPA` 通过重写当前页面来动态生成其用户界面，而不是从 `Web` 服务器获取不同的页面。此类应用程序还可以提供其他功能，例如客户端路由。因此，应用程序看起来像是在页面之间“导航”，但实际上它只是在同一页面上渲染 `UI` 的不同部分。

从图中可以看出，`Angular` 代码文件被组织在 `app` 文件夹下的几个子文件夹中（项目根文件夹名为 `EmployeeManagerAngularApp`，但你可以随意命名）。随着时间的推移，你将了解构成前端的各个部分。目前，只需熟悉整体项目结构即可。你也可以从本书的源代码中获取此 `Angular` 应用程序的完整源码。

一旦 `Angular` 应用程序完成，它会被编译以生成纯 `JavaScript` 代码。生成的 `JavaScript` 代码随后被放置在 `EmployeeManager.Angular` 项目的 `wwwroot` 文件夹中。如图 7-3 所示。

![图 7-3](img/481875_1_En_7_Fig3_HTML.jpg)

**图 7-3**：与 `ASP.NET Core` 应用程序集成的 `Angular` 应用程序

因此，一旦开发完成，你就可以将员工管理器作为一个单一的 `ASP.NET Core` 应用程序来运行和部署。在 `wwwroot` 文件夹中看到的 `Index.html` 是 `Angular SPA` 的启动页面。

**注意**：`Visual Studio` 也提供了用于创建 `Angular` 应用程序的项目模板。但是，本书不会使用它。独立于 `ASP.NET Core` 应用程序处理 `Angular` 应用程序，可以让你清楚地了解 `Angular` 应用程序的工作原理以及如何将其集成到 `ASP.NET Core` 应用程序中。一旦你了解了这些细节，就可以轻松使用 `Visual Studio Angular` 项目模板来构建 `Angular` 应用程序。

### 创建 ASP.NET Core Web API 应用程序

为了完成本章的示例，你首先需要创建一个名为 `EmployeeManager.Angular` 的 `ASP.NET Core Web API` 应用程序。此应用程序与你上一章开发的 `EmployeeManager.Jquery` 应用程序非常相似。因此，在创建 `EmployeeManager.Angular` 项目时，你可以利用该代码库。`EmployeeManager.Angular` 应用程序提供三个 `Web API`，即 `EmployeesController`、`CountriesController` 和 `SecurityController`。此外，它还包含 `EF Core` 模型类（`AppDbContext`、`Employee` 和 `Country` 类）以及用户认证功能所需的视图模型（`User`、`Register` 和 `SignIn` 类）。由于这些类与上一个示例相同，此处不再讨论。但请注意：
*   `EmployeeManager.Angular` 项目没有 `Views` 文件夹，因为 `UI` 是使用 `Angular` 应用程序渲染的
*   出于同样的原因，`Controllers` 文件夹中没有 `EmployeeManagerController` 类
*   `wwwroot` 文件夹可以为空，因为此项目中不需要 `jQuery` 文件和样式表文件

由于 `Web API` 需要提供给独立的 `Angular` 应用程序使用，因此必须在 `Web API` 项目中启用 `CORS`。

如果你愿意，可以直接从本章的代码下载中获取 `EmployeeManager.Angular` 项目，并按照下文所述的方式运行它。

#### 在 Web API 项目中启用 CORS

要在 `EmployeeManager.Angular` 应用程序中启用 `CORS`，请转到 `Startup` 类，并将以下代码行添加到 `ConfigureServices()` 方法中：

```

# 配置 CORS 与运行 Web API

## 配置 CORS

在 `ConfigureServices` 方法中，调用 `services.AddCors()` 将 CORS 服务添加到 `IServiceCollection`。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddCors();
    ...
}
```

接下来，转到 `Configure` 方法，并添加以下代码。

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    ...
    app.UseCors(builder => builder
        .AllowAnyOrigin()
        .AllowAnyMethod()
        .AllowAnyHeader());
    ...
}
```

### 清单 7-1：配置 CORS 中间件

`UseCors()` 方法将 CORS 中间件连接到 HTTP 管道。它还通过指定三个设置来配置 CORS 策略：

*   `AllowAnyOrigin()` 表示允许来自任何源的外部请求访问此应用程序的资源。
*   `AllowAnyMethod()` 表示可以使用任何 HTTP 方法（GET、POST 等）发起请求。
*   `AllowAnyHeader()` 表示允许任何 HTTP 标头。

> **注意**：此处你授予了 Web API 对任何外部请求的访问权限。然而，在更实际的情况下，你应该确保只允许特定的源和特定的 HTTP 方法访问 Web API。关于 CORS 和 CORS 策略的详细讨论超出了本书的范围。你可以在 `https://docs.microsoft.com/en-us/aspnet/core/security/cors` 阅读更多关于 ASP.NET Core 中 CORS 的内容。

前面讨论的代码应仅在开发期间使用。一旦你将 Angular 应用程序与 ASP.NET Core 应用程序集成，就应该删除此代码。

## 运行 Web API 应用程序

一旦 `EmployeeManager.Angular` 项目中的 Web API 准备就绪，就需要将它们提供给后续章节中开发的 Angular 应用程序使用。通常，你会在 Visual Studio 中运行 Web 应用程序，以便进行调试和测试。此处，由于 Web API 已经就绪，你将使用另一种方法来运行应用程序。

找到 Visual Studio 程序组，然后点击“开发人员命令提示符”条目。这将打开一个控制台窗口。将工作文件夹更改为 `EmployeeManager.Angular` 项目的根文件夹，然后执行以下命令：

```
> dotnet run
```

此处，你正在使用 .NET Core 命令行界面 (CLI) 来运行应用程序。执行此命令后，你的控制台窗口应类似于图 7-4。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig4_HTML.jpg](img/481875_1_En_7_Fig4_HTML.jpg)

**图 7-4**：使用 .NET Core CLI 运行 Web API 项目

请注意，Web API 应用程序现在可在 `http://localhost:5000` 访问（此 URL 可能因项目设置而异）。如果你想检查 Web API 是否可用，只需注释掉添加到它们上面的 `[Authorize]` 属性，然后按照前面所述的方式运行项目。然后，你可以尝试使用浏览器访问它们。图 7-5 显示了浏览器访问 Employees API 的情况。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig5_HTML.jpg](img/481875_1_En_7_Fig5_HTML.jpg)

**图 7-5**：使用浏览器访问 Employees Web API

如你所见，Employees API 的 `Get()` 操作被调用，并将员工列表返回给浏览器。在继续之前，请确保取消注释 `[Authorize]` 属性，然后再次运行应用程序。你可以在开始开发 Angular 应用程序时让此应用程序在后台运行，也可以在 Angular 应用程序需要时再运行它。你可以按 `Ctrl + C` 终止 Web API 应用程序。

## 创建 Angular 应用程序

现在 `EmployeeManager.Angular` 项目已经就绪，你可以继续创建 Angular 应用程序了。为此，请从 Node.js 程序组中打开 Node.js 命令提示符。转到你想要放置新创建的 Angular 应用程序的文件夹。要创建 Angular 应用程序，请在命令提示符下执行以下 Angular CLI 命令：

```
> ng new EmployeeManagerAngularApp
```

执行此命令后，系统会询问你是否要添加 Angular 路由。输入 `Y`，因为你希望为应用程序实现客户端路由，然后按回车键。接下来，系统会询问你想要使用哪种样式表格式。从列表中选择 `CSS`（默认），然后按回车键。项目创建开始，一个新的 Angular 应用程序将在 `EmployeeManagerAngularApp` 文件夹中创建。

当收到项目创建完成的通知后，进入 `EmployeeManagerAngularApp` 文件夹，并在命令提示符下执行以下命令：

```
> ng serve --open
```

此命令构建 Angular 应用程序，并开始监听 `http://localhost:4200`。`--open` 开关会打开默认浏览器并启动刚刚提到的 URL。要终止 Angular 应用程序，可以按 `Ctrl + C`。图 7-6 显示了新创建的 Angular 应用程序在浏览器中的外观。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig6_HTML.jpg](img/481875_1_En_7_Fig6_HTML.jpg)

图 7-6 新创建的 Angular 应用程序在浏览器中启动

在开始 Angular 应用程序开发之前，值得注意的是，ASP.NET Core Web API 应用程序可在 `http://localhost:5000` 访问，而 Angular 应用程序可在 `http://localhost:4200` 访问。因此，它们之间的通信将是跨域通信，并且需要在 Web API 应用程序中启用 CORS（请参阅前面的启用 CORS 部分）。

## Angular 应用程序架构

现在您已经创建了一个 Angular 应用程序，简要了解其整体架构是值得的。这里不会讨论 Angular 应用程序的每一个细节，而是聚焦于您将在 `EmployeeManagerAngularApp` 应用程序中使用的部分。

一个 Angular 应用程序由一个或多个模块（即 NgModules）组成。模块将相关功能封装在一起。每个应用程序至少有一个根模块。您还可以添加额外的模块，称为特性模块（可选）。NgModules 可以导入其他 NgModules 的功能，也可以将自己的功能导出给其他 NgModules。根模块负责加载应用程序（通常称为引导启动）。查看应用程序创建过程中生成的代码文件，`app.module.ts` 包含了名为 `AppModule` 的根模块。

一个 Angular 应用程序包含一个或多个组件。组件处理用户界面的某一部分。组件由视图以及相关的数据和逻辑组成。视图是一个 HTML 文件，通常包含 HTML 标记和数据绑定代码。视图所需的数据可以打包到模型类中。每个 Angular 应用程序至少需要一个组件。`app.component.ts` 文件包含一个名为 `AppComponent` 的默认组件。

一个 Angular 应用程序可以包含多个视图（由应用程序的不同组件提供）。您可以使用 Angular 的路由服务在这些视图之间“导航”。路由器可以定义客户端路由和相关的导航功能。

在典型的 Angular 应用程序中，您通常还会将可重用的代码片段隔离到一个或多个服务中。这样，应用程序的代码库就可以实现模块化、可重用和可维护。服务通过 Angular 的依赖注入系统注入到组件中。

在代码层面，前面提到的构建块——NgModules、组件和服务——都以 TypeScript 类的形式存在。这些类通过所谓的装饰器进行修饰，装饰器提供了所描述类的元数据信息。例如，NgModule 类使用 `@NgModule()` 装饰器修饰，组件类使用 `@Component()` 装饰器修饰，服务类使用 `@Injectable()` 装饰器修饰。

## 在 Visual Studio 中编辑 Angular 项目文件

Angular 项目文件可以使用您选择的任何文本编辑器进行编辑。但这里我们使用 Visual Studio 来完成。其他一些用于处理 Angular 项目的流行应用程序包括 Visual Studio Code、WebStorm、Atom 和 Sublime Text。

要在 Visual Studio 中打开刚刚创建的 Angular 项目，请单击 **文件** ➤ **打开** ➤ **文件夹** 菜单选项。然后在“选择文件夹”对话框中选择 `EmployeeManagerAngularApp` 文件夹，并单击“选择文件夹”按钮。这将在 Visual Studio 中打开所选文件夹，您的解决方案资源管理器将如图 7-7 所示。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig7_HTML.jpg](img/481875_1_En_7_Fig7_HTML.jpg)

图 7-7 在 Visual Studio 中打开的 `EmployeeManagerAngularApp` 文件夹

在解决方案资源管理器显示的所有文件夹和文件中，`EmployeeManagerAngularApp` ➤ `src` ➤ `app` 文件夹下的文件对您来说更为重要，因为它们代表了应用程序的代码。许多其他文件由 Angular 内部使用，您无需以任何方式更改它们。

在 Angular 应用程序的开发过程中，您使用 Angular CLI 添加应用程序所需的各种部分，然后使用 Visual Studio IDE 进行编辑。一旦您根据需求编辑了文件，就可以使用 Angular CLI 构建并运行应用程序。

在接下来的章节中，您将添加各种部分，例如类、组件和服务，以构建您的 Angular 应用程序。

### 添加 Employee、Country 和 User 类

使用 Web API 的 Angular 应用程序需要处理员工、国家和用户。因此，您需要三个 TypeScript 类，即 `Employee`、`Country` 和 `User`，它们分别代表相应的实体。

您将这些类添加到 `Models` 文件夹，并使用 Angular CLI 创建它们。转到 Node.js 命令提示符，并依次发出以下命令：

```shell
ng generate class models/Employee
ng generate class models/Country
ng generate class models/User
```

`ng generate` 命令用于生成 Angular 应用程序的各种部分，例如类、组件和服务。指定 `class` 选项表示您想要创建一个类。`class` 选项后面跟着类的路径和名称。在此例中，`Employee` 类在 `Models` 文件夹内创建。如果 `Models` 文件夹不存在，系统会自动创建。

发出此命令会为每个类创建两个文件——`*.ts` 文件和 `*.spec.ts` 文件。`.ts` 文件是主要的 TypeScript 类文件，`.spec.ts` 文件包含代码的单元测试。本书中不会使用 `.spec.ts` 文件，甚至可以删除它们以减少文件夹中的杂乱。

接下来，在 Visual Studio 中打开 `Employee` 类（`Employee.ts`）并按清单 7-2 所示进行修改。

```typescript
export class Employee {
    employeeID: number;
    firstName: string;
    lastName: string;
    title: string;
    birthDate: Date;
    hireDate: Date;
    country: string;
    notes: string;
}
```

清单 7-2 Employee TypeScript 类

`export` 关键字表示所描述的类可以从应用程序的其他部分访问。`class` 关键字后跟类名表示您希望创建的类（此处为 `Employee`）。
`Employee` 类包含多个成员，例如 `employeeID`、`firstName`、`lastName`、`title`、`birthDate`、`hireDate`、`country` 和 `notes`。请注意，这些成员名称与服务器端 `Employee` 类的属性名称相对应。这是因为您需要通过这些属性在 Angular 应用程序和 ASP.NET Core 应用程序之间传输数据。另请注意，这些成员具有诸如 `number`、`string` 和 `Date` 等数据类型。

> **注意**
> 在 TypeScript 类中，成员默认是公共的。如果需要，您可以显式使用 `public` 或 `private` 访问修饰符。

按照同样的思路，您可以创建 `Country` 和 `User` 类。这些类如清单 7-3 所示。

```typescript
export class Country {
    countryID: number;
    name: string;
}

export class User {
    userName: string;
    password: string;
    email: string;
    fullName: string;
    birthDate: Date;
}
```

清单 7-3 Country 和 User TypeScript 类

## 添加服务以调用 Employees Web API

为了调用 Web API，您需要使用 Angular 的 `HttpClient` 类。与其在多个地方编写与 `HttpClient` 相关的代码，不如将其隔离在一个地方。然后，您可以在应用程序中任何需要的地方重用该代码。您可以通过创建 Angular 服务来实现这一点。创建后，Angular 服务可以注入到应用程序的其他部分。服务公开某些可重用的功能，并且不包含任何用户界面元素。

在本节中，您将创建 `EmployeesApi` 服务，该服务帮助您调用 Employees Web API 的各种操作。要创建此服务，请转到 Node.js 命令提示符并发出以下命令：

```bash
ng generate service employees-api/EmployeesApi
```

上述命令在 `employees-api` 文件夹下创建一个服务 `EmployeesApiService`（`Service` 后缀会自动添加到您指定的名称后面）。该服务物理上存在于 `employees-api.service.ts` 文件中。如果您打开此文件，将看到清单 7-4 所示的代码。

### 清单 7-4 新创建的 EmployeesApiService 类

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class EmployeesApiService {
  constructor() { }
}
```

顶部的 `import` 语句表明你希望从 `@angular/core` 包中使用 `Injectable` 符号。`EmployeesApiService` 类使用了 `@Injectable()` 装饰器进行修饰。使用 `@Injectable()` 装饰器意味着该类可以被 Angular 的依赖注入系统注入。

`@Injectable()` 装饰器接受一个元数据对象。在此例中，元数据对象的 `providedIn` 属性被设置为 `root`，表示你希望在应用程序的根级别提供该服务。这意味着 Angular 会创建该服务的一个共享实例，并将其注入到请求该服务的组件中。

`EmployeesApiService` 类还有一个空的构造函数。该构造函数可用于初始化服务，与 C# 的构造函数类似。

现在让我们修改 `EmployeesApiService`，使其使用 Angular 的 `HttpClient` 类来调用 Employees Web API。

转到 .ts 文件的顶部，添加以下两条 `import` 语句：

```typescript
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Employee } from '../models/employee';
```

第一条 `import` 语句表明你希望使用指定 Angular 包中的 `HttpClient` 类和 `HttpHeaders` 类。第二条 `import` 语句表明你希望使用位于指定 .ts 文件中的 `Employee` 模型类（你在上一节中已创建了该类）。

然后转到 `EmployeesApiService` 类，声明几个成员，并按照清单 7-5 所示定义构造函数。

### 清单 7-5 将 HttpClient 注入构造函数

```typescript
baseUrl: string = 'http://localhost:5000/api/employees';
client: HttpClient;

constructor(client: HttpClient) {
  this.client = client;
}
```

代码首先声明了 `baseUrl` 成员，该成员保存了 Employees Web API 所在的 URL。回想一下，`dotnet run` 命令使 Web API 在指定的 URL 和端口上可用。然后声明了一个 `HttpClient` 类型的成员，用于保存 `HttpClient` 类的实例。如图所示，`HttpClient` 类被注入到构造函数中。`HttpClient` 类允许你向 Web API 等网络资源发起 HTTP 请求。你会发现这种构造函数注入机制与 ASP.NET Core 的构造函数注入非常相似。

接下来，添加一个名为 `selectAll()` 的方法，该方法旨在调用 Employees Web API 的 `Get()` 操作（清单 7-6）。

### 清单 7-6 `selectAll()` 方法调用 Employees Web API 的 `Get()` 操作

```typescript
selectAll() {
  return this.client.get(this.baseUrl, {
    headers: new HttpHeaders({
      "Authorization": "Bearer " + sessionStorage.getItem('token')
    })
  });
}
```

`selectAll()` 方法调用了 `HttpClient` 类的 `get()` 方法。`get()` 方法向指定资源发起 GET 请求。在此例中，资源是 Employees Web API。由于 Employees Web API 受 JWT 身份验证保护，代码还传递了用户登录系统时颁发并存储在 `sessionStorage` 对象中的 JWT。JWT 作为 Authorization 标头的一部分传递给服务器。Authorization 标头被封装在 `HttpHeaders` 对象中，并作为 `get()` 方法的 `headers` 参数传递。`HttpClient` 的 `get()` 方法返回一个称为 `Observable` 的对象。`Observable` 使用发布者-订阅者模式向其订阅者发送一个或多个值。因此，`Observable` 发布值，而感兴趣接收这些值的订阅者则订阅它。在这里，员工列表被发布给订阅者。需要注意的是，`Observable` 只有在至少有一个订阅者时才会执行。在此示例中，显示员工列表的 Angular 组件充当了该 `Observable` 的订阅者。

> **注意**
> 对 `Observable` 的详细讨论超出了本书的范围。你可以在 [`https://angular.io/guide/observables`](https://angular.io/guide/observables) 上阅读更多关于 `Observable` 的内容。

`selectByID()` 方法与 `selectAll()` 方法类似，如清单 7-7 所示。

### 清单 7-7 `selectByID()` 调用 Employees Web API 的 `Get(id)` 操作

```typescript
selectByID(id: number) {
  return this.client.get(this.baseUrl + "/" + id, {
    headers: new HttpHeaders({
      "Authorization": "Bearer " + sessionStorage.getItem('token')
    })
  });
}
```

`selectByID()` 方法接受一个数字类型的 `id` 参数，表示要检索数据的 EmployeeID。在方法内部，代码像之前一样调用了 `HttpClient` 的 `get()` 方法。但这次 `id` 被附加到 URL 中，以便调用 Employees Web API 的 `Get(id)` 操作。

要向 Employees Web API 发起 POST 请求，你需要添加 `insert()` 方法，如清单 7-8 所示。

### 清单 7-8 `insert()` 方法向 Employees Web API 发起 POST 请求

```typescript
insert(emp: Employee) {
  return this.client.post(this.baseUrl, emp, {
    headers: new HttpHeaders({
      "Authorization": "Bearer " + sessionStorage.getItem('token'),
      "Content-Type": "application/json"
    })
  });
}
```

### 方法详解

`insert()` 方法接受一个 `Employee` 类型的参数，该参数表示要添加到数据库中的新员工。在方法内部，代码调用 `HttpClient` 的 `post()` 方法向 `Employees` Web API 发起 POST 请求。除了 URL 和 `HttpHeaders` 之外，`emp` 对象也作为第二个参数传递。请注意，`HttpHeaders` 对象除了包含 `Authorization` 标头外，还包含 `Content-Type` 标头。通过这种方式，你表明 JSON 数据正在随请求一起传递。与 `selectAll()` 和 `selectByID()` 方法一样，`post()` 方法也向调用者返回一个 `Observable`。

要向 Web API 发送 PUT 请求，你需要编写 `update()` 方法，如清单 7-9 所示。

```
update(emp: Employee) {
    return this.client.put(this.baseUrl + '/' + emp.employeeID, emp, {
        headers: new HttpHeaders({
            "Authorization": "Bearer " + sessionStorage.getItem('token'),
            "Content-Type": "application/json"
        })
    });
}

// 清单 7-9
// update() 方法向 Employees Web API 发起 PUT 请求
```

`update()` 方法与 `insert()` 方法非常相似，它接受一个要随 PUT 请求一起发送的 `Employee` 对象，并向调用者返回一个 `Observable`。然而，它调用的是 `HttpClient` 的 `put()` 方法（以便调用 Web API 的 Put() 操作），并将 `employeeID` 附加到 URL 中。与之前的情况一样，你使用 `HttpHeaders` 对象传递 Authorization 和 Content-Type 标头。

最后，`delete()` 方法会向 Web API 发送一个 DELETE 请求，以调用其 `Delete()` 操作（清单 7-10）。

```
delete(id: number) {
    return this.client.delete(this.baseUrl + "/" + id, {
        headers: new HttpHeaders({
            "Authorization": "Bearer " + sessionStorage.getItem('token')
        })
    });
}

// 清单 7-10
// delete() 方法向 Employees Web API 发起 DELETE 请求
```

`delete()` 方法接受一个数字类型的 EmployeeID，并返回一个 `Observable`。在方法内部，代码通过将 id 参数附加到 URL 来调用 `HttpClient` 的 `delete()` 方法。Authorization HTTP 头的赋值方式与之前相同。

至此，`EmployeeApiService` 服务就完成了。按照同样的思路，你可以在 countries-api 文件夹内创建 `CountriesApiService`。`CountriesApiService` 类只有一个方法——`selectAll()`。由于该类非常简单，此处不再赘述。你可以从本章的代码下载中获取完整的 `CountriesApiService` 类。为了方便你快速参考，`selectAll()` 方法如清单 7-11 所示。

```
selectAll() {
    return this._http.get(this.baseUrl, {
        headers: new HttpHeaders({
            "Authorization": "Bearer " + sessionStorage.getItem('token')
        })
    });
}

// 清单 7-11
// CountriesApiService 类的 selectAll() 方法
```

如你所见，`selectAll()` 方法调用了 `HttpClient` 的 `get()` 方法，并返回一个 `Observable`。

### 添加服务以调用 Security Web API

现在 `EmployeesApiService` 和 `CountriesApiService` 已经就绪，让我们继续创建一个调用 Security Web API 的 Angular 服务。打开 Angular CLI 并执行以下命令：

```
> ng generate service security-api/SecurityApi
```

这将在 security-api 文件夹下创建一个名为 `SecurityApiService` 的新服务类。在该类的顶部，添加以下两个导入语句：

```
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { User } from '../models/user';
```

这里，你像之前一样导入了 `HttpClient` 和 `HttpHeaders` 类。此外，你还导入了之前创建的 User 模型类。

`SecurityApiService` 包含一个注入 `HttpClient` 的构造函数和两个方法——一个用于注册用户，另一个用于让用户登录系统。完整的 `SecurityApiService` 类如清单 7-12 所示。

```
@Injectable()
export class SecurityApiService {
    baseUrl: string = 'http://localhost:5000/api/security';
    client: HttpClient;

    constructor(client: HttpClient) {
        this.client = client;
    }

    signIn(usr: User) {
        return this.client.post(this.baseUrl + "/signin", usr);
    }

    register(usr: User) {
        return this.client.post(this.baseUrl + "/register", usr,
            { responseType: 'text'});
    }
}

// 清单 7-12
// SecurityApiService 类
```

这段代码你应该很熟悉，因为它与之前的服务类似。`baseURL` 和 client 成员分别存储 Security Web API 的 URL 和 `HttpClient` 对象。`HttpClient` 通过构造函数注入。`signIn()` 方法接受一个 User 类型的参数，并返回一个 `Observable`。在方法内部，它使用 `HttpClient` 的 `post()` 方法向 Security Web API 的 `SignIn()` 操作发起 POST 请求。请注意，`post<T>()` 方法指定了响应体类型为 `any`（`any` 类型表示在开发时不知道确切的数据类型）。这是因为 `SignIn()` 操作要么返回一个包含 `token` 属性的 JSON 对象（如果用户凭据有效），要么返回 HTTP 状态码 401（未授权）。另外请注意，包含用户名和密码的 `User` 对象被传递给了 `post()` 方法的第二个参数。`register()` 方法接受一个 `User` 对象，并返回一个 `Observable`。在方法内部，代码向 Security Web API 的 `Register()` 操作发起 POST 请求。这次，除了 URL 和 `User` 对象之外，你还需要将 `responseType` 设置为 `text`。这是因为 `Register()` 操作返回一个字符串类型的成功或错误消息。

至此，应用程序所需的所有 Angular 服务就完成了。这些服务将被一组 Angular 组件所使用。在接下来的章节中，你将创建这些组件。

### 显示员工列表

为了显示员工列表（图 7-8），你需要创建一个名为 EmployeeListComponent 的 Angular 组件。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig8_HTML.jpg](img/481875_1_En_7_Fig8_HTML.jpg)
*图 7-8 显示员工列表*

要创建该组件的骨架，请打开 Angular CLI 并进入项目文件夹。然后执行以下命令：

```
> ng generate component EmployeeList
```

## 清单 7-13
上述命令会创建一个名为`EmployeeListComponent`的新组件类（`Component`后缀会自动为你添加），并将组件文件放置在`employee-list`文件夹中（文件夹名称源自组件名称，并会自动为你创建）。如果你查看`employee-list`文件夹内部，会发现四个文件：

* `employee-list.component.ts`

* `employee-list.component.html`

* `employee-list.component.css`

* `employee-list.component.spec.ts`

第一个文件包含一个存放组件数据和逻辑的类。第二个文件代表组件的视图，包含 UI 标记。第三个文件是可选的，可以包含视图使用的 CSS 样式。第四个文件也是可选的，包含组件的单元测试。在本例中，你不需要组件的`.css`和`.spec.ts`文件，可以删除它们以减少杂乱。

如果你打开`employee-list.component.ts`文件，会看到如清单 7-13 所示的代码。

```typescript
import { Component, OnInit } from '@angular/core';

@Component({
    selector: 'app-employee-list',
    templateUrl: './employee-list.component.html',
    styleUrls: ['./employee-list.component.css']
})
export class EmployeeListComponent implements OnInit {
    constructor() { }

    ngOnInit() {

    }
}

清单 7-13 EmployeeListComponent 的骨架
```

代码从指定的包中导入了`Component`符号和`OnInit`接口。然后，代码声明了一个名为`EmployeeListComponent`的类。该类使用了`@Component()`装饰器进行装饰。`@Component()`装饰器表明其修饰的类是一个组件。`@Component()`装饰器还指定了以下元数据信息：

* `selector`：组件以标记标签的形式存在于视图中。`selector`属性指明了该标记标签的名称。在本例中，`EmployeeListComponent`由`<app-employee-list></app-employee-list>`表示。

* `templateUrl`：这是组件视图文件的路径。

* `styleUrls`：指向组件所使用的 CSS 文件的一个或多个路径。由于 CSS 文件是可选的，你可以移除此属性。

请注意，`EmployeeListComponent`类实现了`OnInit`接口。实现`OnInit`接口意味着该类必须包含`ngOnInit()`方法。Angular 提供了多个生命周期钩子，使开发者能够在特定生命周期事件发生时执行某些代码。其中一个生命周期钩子就是`ngOnInit()`。`ngOnInit()`方法在组件初始化时自动执行一次。

### 注意
乍一看，`ngOnInit`生命周期钩子与构造函数类似。然而，它们是不同的。构造函数在类实例化时被调用，通常用于成员初始化和依赖注入。而`ngOnInit`生命周期钩子则在框架初始化组件时执行。有关 Angular 生命周期钩子的更多信息，请阅读[`https://angular.io/guide/lifecycle-hooks`](https://angular.io/guide/lifecycle-hooks)。

现在你已经了解了组件的基本骨架，让我们根据应用需求修改`EmployeeListComponent`。

转到组件类文件的顶部，在现有导入语句下方添加以下导入语句：

```typescript
import { Router } from '@angular/router';
import { EmployeesApiService } from '../employees-api/employees-api.service';
import { Employee } from '../models/employee';
```

第一条导入语句导入了`Router`类。该类为你的组件提供了路由和导航功能。接着，代码导入了`EmployeesApiService`服务，因为组件需要从 Employees Web API 获取数据。最后，还导入了`Employee`类。

接下来，转到`EmployeeListComponent`类，并添加成员和构造函数，如代码清单 7-14 所示。

## 清单 7-14
```typescript
employees: Array<Employee> = [];
message: string;
employeesApi: EmployeesApiService;
router: Router;

constructor(employeesApi: EmployeesApiService, router: Router) {
    this.employeesApi = employeesApi;
    this.router = router;
}

代码清单 7-14 EmployeeListComponent 的成员和构造函数
```

`employees`成员用于保存从 Web API 返回的`Employee`对象数组。因此，其类型为`Array<Employee>`。`message`字符串变量保存一条显示给最终用户的消息（可以是成功消息或错误消息）。`employeesApi`变量的类型为`EmployeesApiService`，并保存对注入的`EmployeesApiService`服务实例的引用。`router`变量是一个注入到构造函数中的`Router`对象。
构造函数通过依赖注入接收`EmployeesApiService`对象和`Router`对象。在构造函数内部，对注入对象的引用被存储在相应的类成员中。

要显示员工列表，你需要从 Web API 获取员工数据。这是在`ngOnInit()`方法内部完成的，如代码清单 7-15 所示。

## 清单 7-15
```typescript
ngOnInit() {
    if (!sessionStorage.hasOwnProperty("token")) {
        this.router.navigate(['/signin']);
    }

    this.employeesApi.selectAll().subscribe(
        data => this.employees = data as Array<Employee>,
        error => {
            if (error.status === 401) {
                this.router.navigate(['/signin']);
            }
            this.message = error.message
        }
    );

    if (sessionStorage.hasOwnProperty("message")) {
        this.message = sessionStorage.getItem("message");
        sessionStorage.removeItem("message");
    }
}

代码清单 7-15 ngOnInit() 获取员工数据
```

### 在调用 Employees Web API 之前，代码会检查用户是否已登录系统。这是通过检查 `sessionStorage` 对象中的 JWT 来完成的。如果 JWT 不存在，控制权将转移到位于 `/signin` 的登录页面（稍后讨论）（例如 `http://localhost:1234/signin`）。这个客户端 URL 由后面章节讨论的路由配置定义。要导航到此 URL，代码使用了 `Router` 对象的 `navigate()` 方法。`navigate()` 方法接受一个链接参数数组，该数组指定目标 URL（本例中为 `/signin`）。

接下来，代码调用了 `EmployeesApiService` 的 `selectAll()` 方法。回想一下，`selectAll()` 返回一个 `Observable`。因此，代码使用 `subscribe()` 方法订阅它。`subscribe()` 方法接受两个参数。第一个参数是一个处理函数，它接收 `Observable` 返回的值。该函数使用箭头函数语法编写。箭头函数的 `data` 参数保存了 Web API 返回的员工数据。在将 `data` 类型转换为 `Array<Employee>` 后，这些员工数据被存储在 `employees` 成员中。第二个箭头函数在执行调用时如果出现任何错误，则会接收一个 `error` 对象。错误处理程序检查 HTTP 状态码，如果是 401（未授权），则用户被导航到登录页面。如果出现 401 以外的任何错误，错误消息将存储在 `message` 成员中。此消息会显示在视图上。

> **注意**
> `Observable` 可以发送三种类型的通知：`next`、`error` 和 `complete`。相应地，你可以提供三个回调函数来处理这些通知。当接收到一个值时，会调用 `next` 处理程序（零次或多次）。如果在执行 observable 时出现任何错误，则会调用 `error` 处理程序回调。当 observable 执行完成时，会调用 `complete` 处理程序。在此示例中，你使用了 `next` 处理程序和 `error` 处理程序来处理相应的通知。有关 observable 的更多详细信息，请阅读 [`https://angular.io/guide/observables`](https://angular.io/guide/observables)。

删除员工页面（稍后讨论）会在 `sessionStorage` 对象中设置一条消息。如果用户在删除员工后进入员工列表页面，该消息会存储在 `message` 成员中，并且 `sessionStorage` 中的条目会被移除。

员工列表页面有三个按钮——插入、更新和删除，它们将用户带到相应的页面。这些按钮的点击事件处理程序也位于 `EmployeeListComponent` 中，如代码清单 7-16 所示。

```typescript
insert_click() {
  this.router.navigate(['/employees/insert']);
}

update_click(id) {
  this.router.navigate(['/employees/update', id]);
}

delete_click(id) {
  this.router.navigate(['/employees/delete', id]);
}
```

`insert_click()` 方法表示插入按钮的点击事件处理程序。它调用 `Router` 对象的 `navigate()` 方法，将用户带到“插入新员工”页面。

`update_click()` 方法表示更新按钮的点击事件处理程序。此事件处理程序接收 `employeeID` 作为其 `id` 参数。在方法内部，它调用 `Router` 对象的 `navigate()` 方法，将用户导航到“更新现有员工”页面。请注意，传递给 `navigate()` 方法的数组现在有了第二个元素，该元素保存了 `id`。这会将 `id` 附加到第一个参数指定的 URL 后面。

`delete_click()` 方法表示删除按钮的点击事件处理程序。此事件处理程序与 `update_click()` 非常相似，但会将用户导航到“删除现有员工”页面。

至此，`EmployeeListComponent` 类的代码已完成。接下来，我们来完成其视图。请在 Visual Studio 中打开 `employee-list.component.html` 文件，并写入清单 7-17 中所示的标记代码。

```html
<div class="container">
  <h2>员工列表</h2>
  <button (click)="insert_click()">插入</button>
  <div *ngIf="message">{{message}}</div>
  <table>
    <thead>
      <tr>
        <th>员工 ID</th>
        <th>名</th>
        <th>姓</th>
        <th>职位</th>
        <th>操作</th>
      </tr>
    </thead>
    <tbody>
      <tr *ngFor="let emp of employees">
        <td>{{emp.employeeID}}</td>
        <td>{{emp.firstName}}</td>
        <td>{{emp.lastName}}</td>
        <td>{{emp.title}}</td>
        <td>
          <button (click)="update_click(emp.employeeID)">更新</button>
          <button (click)="delete_click(emp.employeeID)">删除</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
<app-signout></app-signout>
```

在标题下方，使用 `<button>` 标签放置了“插入”按钮。请注意 Angular 的事件绑定语法——`(click)`——其中 `click` 事件被放在圆括号内，并且也指定了其事件处理函数（`insert_click()`）。

在“插入”按钮下方，放置了 `<h3>` 元素，用于向用户显示通知和消息。组件类中包含一个 `message` 成员，用于保存要显示给用户的消息。为了在页面上输出消息，使用了 Angular 的插值语法——`{{expression}}`。

然后，一个表格用于渲染员工列表。该表格由一个静态表头和动态生成的行组成。为了动态生成表格行，标记代码使用了 Angular 的 `*ngFor` 语法。`ngFor` 结构型指令类似于 C# 中使用的 foreach 循环，它会遍历提供的数据，并为每个数据项渲染内部内容。在此例中，组件类的 `employees` 成员（`Array<Employee>`）是要遍历的数据。单个数据项的值通过 `emp` 局部变量来访问。表格行内的前四个 `<td>` 元素使用插值语法和 `emp` 变量来显示 `employeeID`、`firstName`、`lastName` 和 `title` 的值。

> **注意**
> 关于 `ngFor` 和 Angular 其他结构型指令的详细讨论超出了本书的范围。您可以在 Angular 官方文档中了解更多信息，文档地址为 [`https://angular.io/guide/structural-directives`](https://angular.io/guide/structural-directives)。

每个表格行还渲染了一个“更新”按钮和一个“删除”按钮。`employeeID` 被传递给“更新”和“删除”按钮的点击事件处理函数（`update_click(id)` 和 `delete_click(id)` 函数）。

在视图底部，通过其选择器 `<app-signout>` 放置了 `SignOutComponent`。`SignOutComponent` 负责管理登出功能，将在本章后面讨论。

至此，`EmployeeListComponent` 完成。

### 插入新员工

点击员工列表页面上的“插入”链接，您将进入另一个页面，在那里可以插入新员工（图 7-9）。

![图 7-9：插入新员工](img/481875_1_En_7_Fig9_HTML.jpg)

“插入新员工”页面由一个名为 `EmployeeInsertComponent` 的组件表示。因此，请通过执行以下命令将此组件添加到项目中：

```bash
> ng generate component EmployeeInsert
```

添加组件后，在 Visual Studio 中打开 `employee-insert.component.ts` 文件，并添加清单 7-18 中所示的导入语句。

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { Country } from '../models/country';
import { EmployeesApiService } from '../employees-api/employees-api.service';
import { CountriesApiService } from '../countries-api/countries-api.service';
```

```
第二个 `import` 语句导入了三个类，即 `FormBuilder`、`FormGroup` 和 `Validators`。`FormBuilder` 类用于根据开发者定义的配置构建 Angular 表单。`FormGroup` 类代表一组表单控件，并跟踪它们的值和验证状态。`Validators` 类提供了对 Angular 内置验证器的访问，这些验证器可用于验证表单控件。

### 注意
在 Angular 中创建表单有两种方式：模板驱动表单和响应式表单（也称为模型驱动表单）。前者适用于简单表单，而后者适用于复杂且可扩展的表单。本书中使用的是响应式表单。要了解更多信息，请访问 [`https://angular.io/guide/forms-overview`](https://angular.io/guide/forms-overview)。

下一个 `import` 语句导入了 `Router` 类。这应该看起来很熟悉，因为在 `EmployeeListComponent` 中也导入了它。

接下来的三个 `import` 语句导入了 `Country` 模型类、`EmployeesApiService` 和 `CountriesApiService` 服务。您已经了解它们的用途。

接下来，转到 `EmployeeInsertComponent` 类，并声明一组成员，如清单 7-19 所示。

```
formBuilder: FormBuilder;

insertForm: FormGroup;

router: Router;

employeesApi: EmployeesApiService;

countriesApi: CountriesApiService;

countries: Array;

message: string;
```

**清单 7-19**
**EmployeeInsertComponent 类的成员**

类成员声明非常直接。这些对象中的许多都被注入到构造函数中（稍后讨论），并存储在相应的成员变量中。请注意，声明了一个 `Country` 对象数组，以便可以用国家列表填充国家下拉列表。

注入所需对象并构建所需数据输入表单的构造函数如清单 7-20 所示。

```
constructor(formBuilder: FormBuilder,
            router: Router,
            employeeApi: EmployeesApiService,
            countriesApi:CountriesApiService) {

  this.formBuilder = formBuilder;
  this.router = router;
  this.employeesApi = employeeApi;
  this.countriesApi = countriesApi;
  this.insertForm = this.formBuilder.group({
    firstName: [", [Validators.required, Validators.maxLength(10)]],
    lastName: [", [Validators.required, Validators.maxLength(20)]],
    title: [", [Validators.required, Validators.maxLength(30)]],
    birthDate: [", [Validators.required]],
    hireDate: [", [Validators.required]],
    country: [", [Validators.required, Validators.maxLength(15)]],
    notes: [", [Validators.maxLength(500)]]
  });

}
```

**清单 7-20**
**构造函数定义了一个插入新员工的表单**

构造函数注入了组件所需的对象。它们包括 `FormBuilder`、`Route`、`EmployeesApiService` 和 `CountriesApiService` 的实例。

在构造函数内部，注入的对象和服务被存储在前面声明的类成员中。接下来，您需要根据需求构建一个包含表单控件的表单。一个表单控件由 `FormControl` 类表示。一个或多个 `FormControl` 对象构成一个 `FormGroup`。为了创建插入新员工所需的 `FormGroup`，使用了 `FormBuilder` 类的 `group()` 方法。

`group()` 方法接受一个包含表单控件配置的对象，并返回一个 `FormGroup` 实例。表单控件配置以键值对格式指定，其中键代表表单控件的名称，值代表其配置。为了理解表单控件配置是如何指定的，请看以下片段：

```
firstName: [", [Validators.required,
 Validators.maxLength(10)]]
```

这里，正在定义一个用于名字的表单控件。因此，键是 `firstName`。值是一个数组——数组的第一个元素是该控件的默认值，第二个元素是另一个数组，包含要附加到该控件上的验证器。在此例中，有两个验证器附加到了 `firstName` 控件上。`required` 验证器表示必须向此控件输入一些值。`maxLength` 验证器表示最多可以向该控件输入十个字符（尽管在上述代码中未使用，但如果一个控件只附加了一个验证器，您可以在第二个元素中仅指定该验证器，而不必将其指定为数组）。

### 注意
`Validators` 类还提供了许多其他验证器，例如 `minLength`、`min`、`max`、`email` 和 `pattern`。你可能已经猜到，其中许多验证器提供的验证功能与 HTML5 验证属性相同。

其他控件，即 `lastName`、`title`、`birthDate`、`hireDate`、`country` 和 `notes`，也以类似方式配置。

由 `group()` 方法返回的 `FormGroup` 被赋值给 `insertForm` 成员。

当显示此组件时，你需要从 Countries Web API 获取国家列表。这是在 `ngOnInit()` 方法中完成的，如清单 7-21 所示。

```
ngOnInit() {
  if (!sessionStorage.hasOwnProperty("token")) {
    this.router.navigate(["/signin"]);
  }
  this.countriesApi.selectAll()
    .subscribe(data => this.countries = data as Array
    , error => this.message = error.message);
}
```

**清单 7-21**
**在 ngOnInit() 中调用 Countries Web API**

请注意以粗体显示的代码。它订阅了 `CountriesApiService` 对象的 `selectAll()` 方法，并检索了一个 `Country` 对象数组。第一个处理函数将检索到的国家存储到 `countries` 成员中。第二个处理函数将错误消息存储在 `message` 成员中。

当用户在各个表单控件中输入数据并点击“保存”按钮时，组件类中的 `save_click()` 事件处理方法将被执行。此方法如清单 7-22 所示。

```
save_click() {
  if (this.insertForm.invalid) {
    this.message = "一个或多个值无效。";
    return;
  }
  this.employeesApi.insert(this.insertForm.value)
    .subscribe(() => this.message = "员工插入成功！", error => {
      if (error.status === 401) {
        this.router.navigate(["/signin"]);
      }
      this.message = error.message
    });
}
```

**清单 7-22**
**save_click() 调用 EmployeesApiService 的 insert() 方法**
```

## 插入新员工

代码首先检查 `insertForm` `FormGroup` 的 `invalid` 属性。如果 `FormGroup` 中的一个或多个控件包含无效值，则 `invalid` 属性返回 `true`。如果所有表单控件都包含有效值，则返回 `false`（与 `invalid` 属性类似，还有一个 `valid` 属性，如果所有控件都包含有效值则返回 `true`；否则返回 `false`）。如果表单包含一个或多个无效值，则会通过 `message` 成员向用户显示错误消息。如果所有表单控件都包含有效值，则代码继续执行，将新员工插入数据库。

为了插入新员工，代码调用了 `EmployeesApiService` 类的 `insert()` 方法。回想一下，`insert()` 方法需要一个包含员工详细信息的员工对象。该对象通过 `FormGroup` 的 `value` 属性获得。`value` 属性返回一个包含所有表单控件值的对象。例如，`value` 属性返回的示例对象如下所示：

```typescript
{
  birthDate: "1948-12-08",
  country: "USA",
  employeeID: 1,
  firstName: "Nancy",
  hireDate: "1992-05-01",
  lastName: "Davolio",
  notes: "Education includes...",
  title: "Sales Representative"
}
```

如你所见，属性名称取自控件名称，属性值保存相应的控件值。
为了处理调用 Employees Web API 时的成功或错误情况，代码订阅了由 `insert()` 方法返回的 `Observable`。当 Web API 调用成功时，会调用第一个处理函数。在该函数内部，将一条成功消息赋值给 `message` 成员。如果出现错误，则执行第二个处理函数。如果 HTTP 状态码指示请求未经授权（401 – Unauthorized），则用户将被导航到登录页面。否则，将错误消息赋值给 `message` 成员。

“插入新员工”页面底部有一个链接，可将用户带回员工列表页面。此链接的点击事件处理程序如清单 7-23 所示。

```typescript
cancel_click() {
  this.router.navigate(["/employees/list"]);
}
```

当用户点击该链接时，`Router` 类的 `navigate()` 方法会将用户导航到员工列表页面。

至此，组件类就完成了。现在让我们继续看组件视图。清单 7-24 展示了 `employee-update.component.html` 文件的一部分（为了减少杂乱，省略了不必要的标记）。

```html
插入新员工

{{message}}

...
名字：
...
姓氏：
...
头衔：
...
出生日期：
...
入职日期：
...
国家：
请选择
{{c.name}}
...
备注：
...
保存
...
...
返回员工列表
...
```

在顶部，页面标题正下方，代码使用插值语法显示 `message` 成员。下面是 `<form>` 元素，它需要绑定到类文件中定义的 `FormGroup`（`insertForm`）。为此，使用了 Angular 的 `formGroup` 指令。指令是添加到 HTML 元素的一种特殊属性，可为元素附加特定行为。请注意绑定语法：`formGroup` 指令放在方括号内，要绑定的成员（`insertForm`）作为其值进行赋值。
`FormGroup` 会捕获 `<form>` 元素的提交事件并触发 `ngSubmit` 事件。因此，`ngSubmit` 放在圆括号内，并指定了事件处理函数 `save_click()`。
你在定义 `FormGroup` 时已经配置了验证规则。因此，向表单添加了 `novalidate` HTML 属性以抑制浏览器的原生验证。
在表单元素内部，有一系列用于接受用户输入的 `<input>` 元素。这些元素使用 Angular 的 `formControlName` 指令将输入元素与 `FormGroup` 中的表单控件关联起来。例如，将 `formControlName` 设置为 `firstName` 会将此输入元素与 `insertForm` `FormGroup` 中的 `firstName` 表单控件关联起来。
请注意国家下拉列表是如何填充所有国家列表的。除了第一个 `<option>` 元素（请选择）之外，它还通过遍历 `countries` 成员（`Array<Country>`）动态添加更多的 `<option>` 元素。这是使用前面讨论过的 `ngFor` 结构指令完成的。每个新的选项元素都从 `Country` 对象的 `Name` 属性获取其 `value`。`Name` 属性也使用插值语法在 `<option>` 和 `</option>` 之间渲染。
表单可以使用“保存”提交按钮提交。在“保存”按钮下方，有一个链接可将用户带回员工列表页面。该链接的 `click` 事件处理程序（`cancel_click()`）使用事件绑定语法进行附加。
在视图底部，放置了 `SignOutComponent`（稍后讨论），允许用户退出系统。

注意
在此表单中，你没有显示任何字段级验证。这样做只是为了减少杂乱。在本章后面创建登录表单时，你将学习使用字段级验证消息。一旦你学会了如何实现，就可以修改 `EmployeeInsertComponent` 以显示字段级验证错误消息。

至此，`EmployeeInsertComponent` 的视图就完成了。保存到目前为止的工作，然后继续下一个组件。

## 更新现有员工

在员工列表页面上点击“更新”按钮，将带你进入“更新现有员工”页面，在该页面中，现有员工的详细信息会呈现出来以供编辑（图 7-10）。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig10_HTML.jpg](img/481875_1_En_7_Fig10_HTML.jpg)

图 7-10
更新现有员工

“更新现有员工”页面与“插入新员工”页面外观相似，区别在于前者各控件已填充了待修改员工的详细信息。作为主键的 `EmployeeID` 不可修改。下文仅讨论您需要注意的差异。您可以从本书的代码下载中获取此组件的完整源代码。

要开发更新现有员工页面，您需要使用 Angular CLI 添加 `EmployeeUpdateComponent`。回想一下，“更新”链接包含待修改的 `EmployeeID`。您需要获取此 `EmployeeID` 并提取该员工的详细信息。要获取当前路由 URL 中传递的 `EmployeeID`，请使用 Angular 的 `ActivatedRoute` 接口。因此，通过修改 `import` 语句来导入它，如下所示：

```typescript
import { Router, ActivatedRoute } from '@angular/router';
```

`ActivatedRoute` 的一个对象被注入到构造函数中，并存储在一个成员变量中。如清单 7-25 所示。

```typescript
formBuilder: FormBuilder;
route: ActivatedRoute;
id: number;
router: Router;
employeesApi: EmployeesApiService;
countriesApi: CountriesApiService;
updateForm: FormGroup;
message: string;
countries: Array<Country>;

constructor(formBuilder: FormBuilder,
  router: Router,
  route: ActivatedRoute,
  employeesApi: EmployeesApiService,
  countriesApi: CountriesApiService) {
  this.formBuilder = formBuilder;
  this.route = route;
  this.router = router;
  this.employeesApi = employeesApi;
  this.countriesApi = countriesApi;
  if (this.route.snapshot.params["id"]) {
    this.id = this.route.snapshot.params["id"];
  }
  ...
}
```


请注意用粗体标记的代码。类中声明了两个额外的成员——`route` 和 `id`。它们分别代表`ActivatedRoute`对象和 URL 中传递的`id`。
要检索 URL 中传递的`id`，使用了`ActivatedRoute`对象的`snapshot`属性（snapshot 属性的类型为`ActivatedRouteSnapshot`）。然后从`params`集合中检索`id`值。检索到的`id`存储在一个成员变量中。
构造函数的其余部分定义了`updateForm` `FormGroup`，其方式与上一节中定义`insertForm`的方式类似。为简洁起见，此处不再重复该配置。

`ngOnInit()`方法通过调用`EmployeesApiService`对象的`selectByID()`方法来检索指定员工的详细信息。如清单 7-26 所示。

```
this.employeesApi.selectByID(this.id)

.subscribe((data:any) => {

data.birthDate = data.birthDate.substring(0, 10);

data.hireDate = data.hireDate.substring(0, 10);

this.updateForm.setValue(data);

}, error => {

if (error.status === 401) {

this.router.navigate(["/signin"]);

}

this.message = error.message

});
```

清单 7-26 使用`selectByID()`获取员工详细信息

该代码通过将`id`成员传递给`EmployeesApiService`的`selectByID()`方法来调用它。`subscribe()`方法提供了值处理函数和错误处理函数。请注意，`data`参数被标记为`any`类型，因为您需要在值处理函数内部进行操作。Web API 返回的 BirthDate 和 HireDate 值是 ISO 日期格式，并包含时区信息。但是，在浏览器的日期输入字段中显示这些日期时，您需要修剪时区部分。这是在值处理函数内部使用 JavaScript 的`substring()`方法完成的。为了显示从 Web API 获取的员工详细信息，代码使用了`FormGroup`的`setValue()`方法。`setValue()`方法接受一个对象，并用相应的值填充表单控件。错误处理函数的工作方式与之前相同。
“保存”按钮的点击事件处理程序与插入员工时使用的处理程序非常相似，不同之处在于它调用了`EmployeesApiService`的`update()`方法。因此，此处不再赘述。

`EmployeeUpdateComponent`的视图与上一节中开发的视图非常相似。唯一的区别是更新视图还显示了`EmployeeID`。如清单 7-27 所示。

```
员工 ID :

{{id}}

...
```

清单 7-27 更新视图显示`EmployeeID`

`formGroup`指令将`updateForm` `FormGroup`成员与表单元素关联起来。`EmployeeID`使用`<span>`元素和插值语法以只读方式显示。虽然用户无法编辑`EmployeeID`，但它必须在组件类和视图之间传递，因为它在更新操作中使用。因此，`EmployeeID`也保存在一个隐藏的表单字段中。这样，`setValue()`会将当前的`EmployeeID`分配给这个隐藏的表单字段。而调用`updateForm`的`value`属性将连同其他表单控件值一起返回它。

## 删除现有员工

在员工列表页面上单击“删除”按钮后，您将导航到“删除现有员工”页面（图 7-11）。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig11_HTML.jpg](img/481875_1_En_7_Fig11_HTML.jpg)

图 7-11 向用户请求删除确认

此页面由`EmployeeDeleteComponent`表示，类似于前面讨论的更新表单，它根据路由中传递的 id 获取特定员工。员工详细信息以只读方式显示。单击“删除”按钮会调用`EmployeesApiService`的`delete()`方法。为简洁起见，下文仅讨论对`selectByID()`和`delete()`方法的调用。您可以从本章的代码下载中获取此组件的完整代码（包括视图文件）。

`EmployeesApiService`的`selectAll()`方法获取一个员工对象，其 id 在路由中指定。如清单 7-28 所示。

```
this.employeesApi.selectByID(this.id)

.subscribe(data => {

this.employee = data as Employee;

this.deleteForm.controls['employeeID']

.setValue(this.employee.employeeID);

}

, error => {

if (error.status === 401) {

this.router.navigate(["/signin"]);

}

this.message = error.message

});
```

清单 7-28 `selectAll()`检索一个员工对象

请注意传递给`subscribe()`方法的值处理函数。数据对象存储在组件类的`employees`成员中。你可以使用`employees`成员在视图上显示员工详细信息。由于员工详细信息以只读方式显示，表单上没有数据输入控件。你需要的唯一表单控件是一个存储`EmployeeID`的隐藏表单字段。因此，代码直接使用`deleteForm` `FormGroup`的`controls`集合设置隐藏表单字段`employeeID`。表单控件的`setValue()`方法接受一个要分配给该控件的值。

删除按钮的点击事件处理器调用`EmployeesApiService`的`delete()`方法，如清单 7-29 所示。

```
this.employeesApi.delete(

this.deleteForm.controls["employeeID"].value)

.subscribe(() => {

sessionStorage.setItem("message", "Employee

deleted successfully!");

this.router.navigate(['/employees/list']);

}, error => {

if (error.status === 401) {

this.router.navigate(["/signin"]);

}

this.message = error.message

});
```

清单 7-29 调用`delete()`方法删除员工

`delete()`方法接受一个要删除的`EmployeeID`。该`EmployeeID`通过`controls`集合从隐藏表单字段中检索。集合中表单控件的`value`属性返回其值。值处理函数将一条成功消息存储到`sessionStorage`对象中。回想一下，这条`sessionStorage`消息会显示在员工列表页面上。然后用户被导航到员工列表页面。

## 登录组件

当你首次运行应用程序时，你会被带到由`SignInComponent`表示的登录页面（该组件渲染的 UI 类似于上一章讨论的 jQuery 示例的登录页面）。此组件调用 Security Web API 来获取 JWT。然后令牌被存储在`sessionStorage`对象中。建议你从本书的代码下载中获取组件类文件（signin.component.ts）和视图文件（signin.component.html）。虽然这里不讨论`SignInComponent`的完整代码，但有几点值得注意：

- 如何显示字段级验证错误
- 如何调用 Security API 并获取 JWT

`SignInComponent`类在构造函数中配置`signinForm`，如清单 7-30 所示。

```
this.signinForm = this.formBuilder.group({

userName: [", [Validators.required, Validators.maxLength(20)]],

password: [", [Validators.required, Validators.maxLength(20)]]

});
```

清单 7-30 `signinForm`的配置


# 表单验证、API调用与模块结构

如你所见，`signinForm` 由两个表单控件组成——一个用于接受用户名，一个用于接受密码。这两个表单控件都附加了 `required` 和 `maxLength` 验证器。你可能希望在视图中显示字段级验证错误消息，以便知道哪个表单控件无效。要在视图上显示验证错误，你可以使用 Angular 的 `ngIf` 结构指令，如清单 7-31 所示。

```
用户名为必填项

用户名必须少于 20 个字符
```

清单 7-31 显示字段级验证错误消息

此代码展示了如何为用户名输入字段显示验证错误消息。应用于外部 `<div>` 元素的 `ngIf` 结构指令类似于 C# 中的 `if` 语句，因为它检查一个或多个布尔表达式。这里，代码检查两个布尔表达式。首先，它检查 `userName` 表单控件是否已被编辑。这是通过从 `signinForm` FormGroup 的 `controls` 集合中访问 `userName` 表单控件，然后检查其 `dirty` 属性来完成的。如果控件值已被编辑，`dirty` 属性返回 `true`；否则返回 `false`。其次，它检查 `userName` 表单控件的 `invalid` 属性。如果控件包含无效值，`invalid` 属性返回 `true`；否则返回 `false`。仅当两个条件都评估为 `true` 时，才会显示错误消息。你可以进一步检查验证错误的类型，并相应地显示错误消息。`userName` 表单控件附加了两个验证器——`required` 和 `maxLength`。要检查它们的验证状态，你可以使用 `userName` 表单控件的 `errors` 集合。例如，如果 `errors.required` 不为 `null`，则表明表单控件为空。类似地，如果 `errors.maxlength` 不为 `null`，则表明控件包含的值超过了最大允许长度。相应地，会显示带有错误消息的各个 `<div>` 元素。注意使用了 `ngClass` 指令，它将 `message` CSS 类应用于 `<div>` 元素以突出显示错误消息。此标记为 `userName` 表单控件显示错误消息。你也可以使用相同的技术为 `password` 表单控件显示错误消息。

既然你已经知道如何显示字段级验证错误消息，接下来让我们继续讨论调用 Security Web API 的代码（清单 7-32）。

```
signin_click() {

if (this.signinForm.invalid) {

this.message = "一个或多个值无效。";

return;

}

this.securityApi.signIn(this.signinForm.value)

.subscribe(token => {

sessionStorage.setItem('token', token.token);

sessionStorage.setItem('userName', this.signinForm.controls['userName'].value);

this.router.navigate(["/employees/list"])

}, error => this.message = "无法登录");

}
```

清单 7-32 登录表单调用 Security Web API

注意用粗体标记的代码。它通过传递 `signinForm` 值（一个包含 `userName` 和 `password` 属性的对象）来调用 `SecurityApiService` 的 `signIn()` 方法。如果用户验证成功，值处理函数会收到由 Security Web API 颁发的 JWT。此令牌被持久化到 `sessionStorage` 对象中，以便在执行 CRUD 操作时可以将其传递给服务器。代码还在 `sessionStorage` 中设置了 `userName` 条目，以便可以在应用程序的其他页面上显示当前用户的登录名。当前用户的登录名通过其 `value` 属性从 `userName` 表单控件中检索。成功登录系统后，用户被导航到员工列表页面。如果在调用 Security Web API 时出现任何错误，错误处理器会在 `message` 成员中设置一条错误消息。

## 注销组件

注销组件显示当前登录用户的用户名，并显示一个“注销”按钮，以便用户可以退出应用程序。此组件由 `SignOutComponent` 类及其关联视图表示。你可以从本章的代码下载中获取此组件的完整代码。这里仅讨论该类的 `ngOnInit()` 方法和“注销”按钮的点击事件处理器（清单 7-33）。

```
ngOnInit() {

this.userName = sessionStorage.getItem('userName');

}

signout_click() {

sessionStorage.removeItem('token');

sessionStorage.removeItem('userName');

this.router.navigate(["/signin"]);

}
```

清单 7-33 `SignOutComponent` 将用户从应用程序中注销

如您所见，`ngOnInit()` 方法仅从 `sessionStorage` 对象中检索 `userName` 键，并将其存储在 `userName` 成员变量中。此 `userName` 会显示在视图上。点击“注销”按钮会触发 `signout_click()` 事件处理程序。在该处理程序内部，代码从 `sessionStorage` 中移除 `token` 键。这样，Web API 调用将不再包含 JWT，用户身份验证将失败。该代码还会从 `sessionStorage` 中移除 `userName` 键，并将用户导航到登录页面。

至此，注销组件就完成了。用于显示用户注册页面的注册组件与您在本章前面开发的组件非常相似，因此此处不再赘述。您可以从本章的代码下载中获取 `RegisterComponent` 的完整代码。

## 理解 app.module.ts

到目前为止，在本章中，您已经创建了应用程序所需的各种组件和服务。现在，是时候查看位于 `app.module.ts` 文件中的应用程序根模块了。

如果您打开 `app.module.ts` 文件，您会发现顶部有一系列导入语句，后面跟着模块类 `AppModule`。这些导入语句可以分为三组。第一组由导入应用程序运行所必需的外部模块的导入语句组成。清单 7-34 显示了这些导入语句。

```
import { NgModule } from '@angular/core';

import { BrowserModule } from '@angular/platform-browser';

import { ReactiveFormsModule } from '@angular/forms';

import { HttpClientModule } from '@angular/common/http';

import { RouterModule } from '@angular/router';

import { AppRoutingModule } from './app-routing.module';
```

清单 7-34 导入应用程序所需的模块

这些导入语句导入了 Employee Manager 应用程序所依赖的 Angular 模块。特别值得注意的是 `ReactiveFormsModule`、`HttpClientModule` 和 `RouterModule`，因为它们分别对于响应式表单、`HttpClient` 和路由功能至关重要。`AppRoutingModule` 模块是一个自定义模块，它包含了应用程序的路由配置，将在下一节中讨论。

第二组导入语句由开发过程中添加的服务组成，如清单 7-35 所示。

```
import { EmployeesApiService } from './employees-api/employees-api.service';

import { CountriesApiService } from './countries-api/countries-api.service';

import { SecurityApiService } from './security-api/security-api.service';
```

清单 7-35 导入服务

第三组导入语句导入了您应用程序的组件（清单 7-36）。

```
import { AppComponent } from './app.component';

import { EmployeeListComponent } from './employee-list/employee-list.component';

import { EmployeeInsertComponent } from './employee-insert/employee-insert.component';
```

# 导入组件

```typescript
import { EmployeeUpdateComponent } from './employee-update/employee-update.component';

import { EmployeeDeleteComponent } from './employee-delete/employee-delete.component';

import { SignInComponent } from './signin/signin.component';

import { RegisterComponent } from './register/register.component';

import { SignOutComponent } from './signout/signin.component';
```

除了`AppComponent`之外，所有其他组件都是在开发过程中添加的。`AppComponent`组件是默认的根组件，将在后面的章节中讨论。

在这些导入语句下方，是使用`@NgModule()`装饰器装饰的`AppModule`类。一个包含模块元数据的对象被提供给`@NgModule()`装饰器。清单 7-37 显示了`@NgModule()`装饰器。

## 指定模块的元数据

```typescript
@NgModule({
  declarations: [
    AppComponent,
    EmployeeListComponent,
    EmployeeInsertComponent,
    EmployeeUpdateComponent,
    EmployeeDeleteComponent,
    SignInComponent,
    RegisterComponent,
    SignOutComponent
  ],
  imports: [
    BrowserModule,
    ReactiveFormsModule,
    HttpClientModule,
    RouterModule,
    AppRoutingModule
  ],
  providers: [
    EmployeesApiService,
    CountriesApiService,
    SecurityApiService
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

该对象包含四个数组属性：`declarations`、`imports`、`providers`和`bootstrap`。虽然对这些属性的详细讨论超出了本书的范围，但可以简要说明：
* `declarations`部分列出了属于此应用程序的所有组件
* `imports`部分列出了此应用程序的所有外部依赖项
* `providers`部分列出了此应用程序的所有服务
* `bootstrap`部分指定了应用程序的根组件

> **注意**
> 如果您的服务包含指定了元数据`{ providedIn: 'root' }`的`@Injectable()`装饰器，则无需在`providers`部分再次列出它们。此处列出它们只是为了清晰理解。

## 路由

在开发Angular应用程序的各种组件时，您在多个地方使用了诸如`/employees/list`和`/signin`之类的路由。现在是时候研究路由配置了。

除了`app.module.ts`文件之外，您还会找到`app-routing.module.ts`文件。此文件包含一个用于设置应用程序路由的模块。清单 7-38 显示了此模块的初始内容。

```typescript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

const routes: Routes = [];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

请注意以粗体显示的代码。该代码声明了一个空的`routes`数组。`routes`数组被提供给`RouterModule`的`forRoot()`方法。Angular的`RouterModule`处理应用程序的路由和导航。`forRoot()`方法准备模块以使用指定的路由。

为了定义应用程序的路由，您需要修改`routes`数组以包含所需的路由配置（您还需要添加导入语句来导入路由配置中提到的组件）。清单 7-39 显示了正在开发的应用程序所需的路由配置。

```typescript
const routes: Routes = [
  { path: "", redirectTo: "employees/list", pathMatch: 'full' },
  { path: "register", component: RegisterComponent },
  { path: "signin", component: SignInComponent },
  { path: "employees/list", component: EmployeeListComponent },
  { path: "employees/insert", component: EmployeeInsertComponent },
  { path: "employees/update/:id", component: EmployeeUpdateComponent },
  { path: "employees/delete/:id", component: EmployeeDeleteComponent },
  { path: '**', component: EmployeeListComponent }
];
```

如您所见，路由器数组包含定义各种路由的对象。此配置中使用的路由对象的各个属性如下所列：

* `path`：表示来自URL的路径，通常映射到一个组件。如果未指定路径，你可以根据`redirectTo`属性中指定的路径进行重定向。如果路径值为通配符（`**`），则表示该路径与任何其他已定义的路径都不匹配。请注意，在更新和删除路由中，使用`:id`语法指定了id路由参数。
* `redirectTo`：指定在匹配路径时要重定向到的URL。
* `pathMatch`：表示路径匹配策略；值为`full`表示在匹配过程中将使用整个路径。
* `component`：表示实例化以处理路径的组件。例如，如果你导航到`/employees/list` URL，将调用`EmployeeListComponent`。

> **注意**
> 对Angular路由功能的详细讨论超出了本书的范围。请考虑阅读[`https://angular.io/guide/router`](https://angular.io/guide/router)以获取更多详细信息。

至此，应用程序所需的客户端路由配置已完成。但应用程序仍不会根据此配置显示组件。你需要指定一个占位符来加载这些路由。这可以通过Angular的`RouterOutlet`指令来实现。要使用`RouterOutlet`指令，请打开根组件视图文件 – `app.component.html` – 并编写清单 7-40 中所示的标记。

## 在根组件视图中放置 RouterOutlet 指令

```html
<Employee Manager></Employee Manager>
```

## 客户端路由问题

如你所见，`<router-outlet>` 指令标记了路由配置展开以显示应用程序各个“页面”的位置。
需要注意的是，Angular 路由是一种客户端机制。虽然它允许我们以“逐页”的方式访问应用程序，但客户端路由也有其自身的问题。如果用户在地址栏中手动输入客户端 URL 会怎样？如果用户收藏了客户端 URL 并试图在将来某个时候访问它会怎样？在这种情况下，你会从 ASP.NET Core 应用程序收到 404（未找到）错误，因为这些 URL 对服务器来说是未知的。你需要在 ASP.NET Core 应用程序中处理此类情况。处理此类情况的一种可能方法已添加到本章的源代码中。为简洁起见，此处不进行讨论，但你可以通过下载源代码来查看。

## CSS 样式准备

你在本章开发的组件中使用了各种 CSS 类和样式。它们存在于 `src` 文件夹下的 `styles.css` 文件中。因此，只需将完整的 CSS 样式（`site.css`）从 Employee Manager 的任何先前版本（例如 MVC 版本）复制到此文件中即可。

## 运行 Angular 应用程序

现在你已经完成了代表 Employee Manager 前端的 Angular 应用程序，是时候运行该应用程序并检查一切是否按预期工作了。

要运行该应用程序，首先需要运行包含 Employees Web API、Countries Web API 和 Security Web API 的 ASP.NET Core Web API 项目。因此，打开 Visual Studio 命令提示符，导航到 `EmployeeManager.Angular` 项目文件夹，并发出以下 .NET CLI 命令：

```
> dotnet run
```

这将在 `http://localhost:5000` 运行该应用程序。

现在，打开 Node.js 命令提示符并导航到 Angular 项目的根文件夹。然后发出以下 Angular CLI 命令：

```
> ng serve --open
```

此命令启动 Angular 应用程序并在 `http://localhost:4200` 为其提供服务。`--open` 开关表示将打开一个浏览器窗口，并在其中启动该应用程序。如果一切顺利，你将看到一个登录页面。使用有效凭据登录（你可以使用在测试 jQuery 应用程序时创建的用户帐户，因为 Angular 应用程序也使用相同的 Users 表）或创建一个新帐户。成功登录后，你可以尝试执行 CRUD 操作。同时，检查浏览器地址栏是否根据路由配置显示 URL。

## 将 Angular 应用与 ASP.NET Core 应用集成

在前一节中，你将 ASP.NET Core 应用和 Angular 应用作为两个独立的应用程序运行。这在开发和测试阶段是可以接受的。然而，一旦开发完成，你可能希望将 Angular 应用与 ASP.NET Core 应用集成。

为此，首先进入你在本应用中创建的所有 Angular 服务，并将 `baseUrl` 成员修改为：

```typescript
baseUrl: string = '/api/employees';
```

如你所见，`baseUrl` 不再包含主机和端口信息，因为 Angular 应用将与 ASP.NET Core 应用合并。你需要在 `EmployeesApiService`、`CountriesApiService` 和 `SecurityApiService` 类中进行此修改。

然后，使用以下 Angular CLI 命令构建 Angular 应用：

```
> ng build --prod = true
```

此命令会编译 Angular 应用。`--prod` 开关设置为 true，表示将使用生产配置编译应用。默认情况下，编译输出存储在项目根目录下的 `dist` 文件夹中。图 7-12 显示了编译输出。

![../images/481875_1_En_7_Chapter/481875_1_En_7_Fig12_HTML.jpg](img/481875_1_En_7_Fig12_HTML.jpg)

图 7-12 编译输出存储在 `dist` 文件夹下

请注意作为 Angular SPA 应用起始页的 `index.html` 文件。

接下来，复制所有这些文件，并将它们直接放置在 ASP.NET Core 应用的 `wwwroot` 文件夹下。打开 `Startup` 类，并按清单 7-41 所示修改 `Configure()` 方法。

```csharp
...
app.UseDefaultFiles();
app.UseStaticFiles();
...
```

清单 7-41 为 ASP.NET Core 应用启用默认页面

# 8. Blazor

## Angular 与 ASP.NET Core 的集成总结

在前面的章节中，你使用 ASP.NET Core 和 Angular 创建了 Employee Manager 应用。ASP.NET Core Web API 提供了核心应用功能，而 Angular SPA 则提供了使用这些 Web API 的前端。

你学习了如何使用 Angular CLI 并创建了 Angular 组件和服务。为了实现 CRUD 功能，你创建了 `EmployeeListComponent`、`EmployeeInsertComponent`、`EmployeeUpdateComponent` 和 `EmployeeDeleteComponent`。

用户认证通过 JWT 认证方案提供。在实现应用的认证功能时，使用了 `SignInComponent`、`SignOutComponent` 和 `RegisterComponent`。

你熟悉了 Angular 应用的整体架构，并实现了路由和导航。最后，你将 Angular 应用与 ASP.NET Core 应用集成。

## Blazor 简介

在前面的章节中，你学习了如何使用 jQuery 和 Angular 来构建 ASP.NET Core 应用的 JavaScript 前端。因此，你的应用是服务器端 C# 代码和客户端 JavaScript 代码的混合体。

如果你能在服务器端和客户端都使用 C#，那岂不是很好？这正是 Blazor 让你能够实现的目标。Blazor 是一个使用 ASP.NET Core 构建丰富且交互式客户端 Web 用户界面的框架。使用 Blazor，你可以使用 C#、HTML 和 CSS 创建 UI 组件。本章将教你如何做到这一点。具体来说，你将学习：

*   了解 Blazor 托管模型
*   理解什么是 Razor 组件
*   创建执行数据验证和数据绑定的 Blazor UI
*   使用生命周期方法、依赖注入和路由
*   在 Blazor 服务器端应用中集成 ASP.NET Core Identity

让我们开始吧。

## Blazor 托管模型

在开始开发 Blazor 应用之前，你需要决定应用将在哪里执行。这就是 Blazor 托管模型发挥作用的地方。

到目前为止，你已经知道 Blazor 是一个用于构建丰富客户端用户界面的框架。在开始 Blazor 开发之前，你需要决定要为应用使用哪种托管模型。Blazor 应用的代码可以在浏览器内部或服务器上执行。根据应用代码运行的位置，Blazor 提供了两种托管模型：客户端（Blazor WebAssembly）和服务器端（Blazor Server）。

托管模型的选择通常在你开始应用开发之前进行。这是因为两种托管模型之间存在某些差异。甚至 Visual Studio 项目模板对于这些托管模型也是不同的。以下各节将更详细地描述这些托管模型。

### 客户端（Blazor WebAssembly）

在此模式下，Blazor 应用及其依赖项由浏览器下载到客户端，并且应用在浏览器的边界内运行。客户端托管模型使用 WebAssembly 进行工作。

WebAssembly（通常缩写为 Wasm）是一种紧凑的二进制格式，可为 Web 应用提供良好的性能（几乎像本地执行一样）。WebAssembly 的设计方式使得任何编程语言都可以编译为 WebAssembly 格式。目前，所有主流浏览器都支持 WebAssembly，因此你的应用不依赖于特定浏览器。

> **注意**
> 对 WebAssembly 的详细讨论超出了本书的范围。如果你想了解更多信息，请考虑访问 [webassembly.org](https://webassembly.org) 和 [MDN WebAssembly 文档](https://developer.mozilla.org/en-US/docs/WebAssembly)。

一旦应用被下载到客户端，它就会由浏览器执行。UI 的渲染和用户交互（例如点击按钮）由浏览器处理，就像任何其他 Web 应用一样。

在评估你是否要选择客户端托管时，请考虑以下几点：

*   由于应用是在客户端下载的，此模型有效地利用了客户端资源，从而提供了良好的整体性能。
*   应用在浏览器的边界内运行。因此，浏览器的所有限制都适用于该应用。
*   对于较大的应用，下载时间可能更长，导致初始加载时间更长。
*   此托管模型依赖于支持 WebAssembly 的浏览器。

### 服务器端（Blazor Server）

在服务器端托管模型中，Blazor 应用在 ASP.NET Core 应用内部的 Web 服务器上执行。DOM 的更改和事件处理通过 SignalR 连接执行。

SignalR 是一个为 ASP.NET Core 应用添加实时功能的库。使用 SignalR，服务器可以向客户端推送通知。SignalR 利用现代浏览器功能（如 WebSocket 和 HTML5）进行此通信。如果不支持 WebSocket，SignalR 也可以使用其他技术来完成其工作。

> **注意**
> 对 SignalR 的详细讨论超出了本书的范围。如果你想了解更多信息，请考虑访问 [ASP.NET Core SignalR](https://dotnet.microsoft.com/apps/aspnet/real-time)。

在评估你是否要选择服务器端托管时，请考虑以下几点：

*   由于浏览器不会下载应用及其依赖项，因此初始加载时间要快得多。
*   由于应用程序运行在 ASP.NET Core 服务器上，你可以像使用 ASP.NET Core MVC 或 ASP.NET Core Razor Pages 应用程序一样，使用 ASP.NET Core 的许多功能（例如 ASP.NET Core Identity）。
*   由于应用程序在服务器上运行，每次用户交互都需要一次小型的服务器通信。
*   如果你打算为应用程序支持非常庞大的用户群，服务器端托管模型可能会带来挑战。

如前所述，在开始开发之前，就应该决定使用哪种托管模型。Visual Studio 提供了涵盖这些托管模型的独特项目模板。首先，你需要在“创建新项目”对话框中选择 `Blazor 应用`（图 8-1）。

![图 8-1：创建新的 Blazor 应用程序](img/481875_1_En_8_Fig1_HTML.jpg)

选择此项目类型并指定项目名称后，你需要选择一个项目模板，如图 8-2 所示。

![图 8-2：Visual Studio Blazor 项目模板](img/481875_1_En_8_Fig2_HTML.jpg)

每个 Blazor 项目模板的用途如下：

*   `Blazor Server 应用`：此项目模板为应用程序使用服务器端托管模型。会创建一个包含默认文件集的 Visual Studio 项目。
*   `Blazor WebAssembly 应用`：此项目模板使用客户端托管模型。客户端代码可以调用服务器端 Web API 来执行服务器端处理。

> **注意**
> 在撰写本文时，Blazor WebAssembly 仍处于预览阶段。你可以使用 .NET Core CLI 安装最新的 Blazor WebAssembly 模板。请阅读 [Blazor 托管模型](https://docs.microsoft.com/en-us/aspnet/core/blazor/hosting-models) 了解更多详情。

本章的其余部分将使用 Blazor 服务器端托管模型来构建一个 Employee Manager 版本，该版本使用 Razor Pages（用于用户注册和登录）、Razor Components（用于 CRUD 页面）、Entity Framework Core（用于数据访问）和 ASP.NET Core Identity（用于用户身份验证）。

Razor Components 是 Blazor 应用程序的构建块。下一节将为你提供有关 Razor Components 的更多详细信息。

## Razor Components 概述

一个 Blazor 应用程序由所谓的 Razor Components 组成。一个 Razor Component 以 `.razor` 文件的形式存在，包含 C# 代码和 HTML 标记。编译时，这两部分会合并成一个组件类。

C# 代码通常包含变量、属性、方法和事件处理程序等成员。你还可以使用 C# 结构（例如 `for` 循环或 `if` 语句）来动态生成 HTML 输出。前一种类型的 C# 代码存在于 `@code` 块中，而后一种类型的 C# 代码则与 HTML 标记交织在一起。

> **注意**
> 你可能会发现 Razor Components 在许多方面与 Razor Views（.cshtml）非常相似。事实上，你也可以将 Razor Components 集成到 Razor Pages 和 Razor Views 中。然而，在本书中，为了清晰理解和保持一致性，你将坚持使用 `.razor` 文件。

当 Razor Component 在浏览器中首次渲染时，它会生成其 HTML 响应。如果任何事件导致 HTML 响应发生变化（例如，由于点击事件处理程序而添加了一个 HTML 元素），那么 Razor Component 会重新生成新的 HTML 响应。然后，Blazor 引擎通过比较新旧 DOM（文档对象模型）树来确定旧 HTML 响应与新生成的 HTML 响应之间的差异。在此比较过程中发现的任何修改都会反映在浏览器中。

一旦创建，Razor Component 可以通过两种方式使用：

*   它可以作为标记元素放置在另一个组件内部。例如，一个名为 `HelloWorld` 的组件可以使用标记 `<HelloWorld></HelloWorld>` 放置在另一个组件内部。
*   可以使用 `@page` 指令将 Razor Component 标记为页面，并与路由关联。在这种情况下，可以使用其路由来调用该组件。例如，标记为页面的 `HelloWorld` 组件可以在 `/HelloWorld` 路径下访问。

非页面的 Razor Components 可以位于项目文件夹中的任何位置，而充当页面的 Razor Components 则放置在项目根目录下的 `Pages` 文件夹中（这与 Razor Pages 放置在 `Pages` 文件夹中的方式类似）。

> **注意**
> 由于一个 Razor Component 可以容纳在另一个 Razor Component 内部，因此你还可以创建具有父子关系的 Razor Components 树。

Razor Components 还支持数据绑定和事件绑定。例如，你可以将 Razor Component 的 `Message` 属性与文本框进行数据绑定。当组件首次渲染时，它会在文本框中显示 `Message` 属性的值。对文本框值所做的任何更改都会反映在 `Message` 属性中。你还可以通过提供事件处理函数来处理客户端事件。例如，你可以将按钮的 `onclick`（在 HTML 中，大多数事件由标记中的相应属性表示。例如，click 事件由标记中的 `onclick` 属性表示。）事件绑定到事件处理方法 `OnButtonClick()`。

## 组件生命周期方法

Razor Component 在其生命周期中会经历一系列事件。这些生命周期事件由某些方法标记，组件创建者可以在创建组件时重写这些方法。这些生命周期方法总结如下：

*   `OnInitialized`：此方法可用于执行一些初始化任务。例如，你可以将组件成员设置为一些默认值。
*   `OnParametersSet`：组件可以具有参数。参数由属性表示，可以从外部世界（例如组件的父级）设置。当参数属性被赋值时，重写的 `OnParametersSet()` 方法会被执行。
*   `OnAfterRender`：此方法在组件渲染后被调用。在此阶段可以访问渲染后的内容。如果你的初始化逻辑涉及渲染后的内容，可以使用此方法。

前面提到的所有方法都有其异步对应方法。例如，`OnInitializedAsync()` 可用于异步处理初始化任务。

## Employee Manager 项目结构

在接下来的章节中，你将构建一个利用 Blazor 服务器端托管模型的 Employee Manager。由于应用程序使用服务器端托管模型，你还可以使用 ASP.NET Core 服务器端功能，例如 ASP.NET Core Identity。

事实上，本章构建的 Employee Manager 应用程序使用了 ASP.NET Core Identity 以及你在前面章节中开发的相关 Razor Pages。为了执行数据访问操作，应用程序使用了 Entity Framework Core。数据访问通过仓库进行。这些仓库与你在本书前面处理 Web API 项目时开发的仓库非常相似。你还需要执行 CRUD 操作的页面。这些页面是使用 Razor Components 构建的，并使用仓库从数据库中列出、插入、更新和删除员工详细信息。

本章开发的 Employee Manager 应用程序作为 `EmployeeManager.Blazor.ServerSide` 项目存在，如图 8-3 所示。

![图 8-3：Employee Manager 的 Blazor 版本](img/481875_1_En_8_Fig3_HTML.jpg)

你可能会发现这个项目的组织结构与 Razor Pages 应用程序非常相似。请查看包含本章开发的所有 Razor 组件的 `Pages` 文件夹。注意那些以 `.razor` 文件形式存在的 Razor 组件。`Security` 文件夹包含一组用于用户注册和登录应用程序的 Razor Pages（`Register.cshtml`、`SignIn.cshtml` 和 `SignOut.cshtml`）。这些 Razor Pages 本质上与你在开发 Employee Manager 的 Razor Pages 版本时构建的页面相同。

`Models` 文件夹包含 EF Core 模型类，例如 `Employee` 和 `Country`。`Repositories` 文件夹包含仓库类，例如 `EmployeeRepository` 和 `CountryRepository`。`Security` 文件夹包含与身份相关的类，例如 `AppIdentityUser` 和 `AppIdentityUser`。

现在你已经熟悉了项目组织结构，让我们通过添加 EF Core 模型和仓库来开始开发这个项目。确保你已经基于前面讨论过的 Blazor Server App 项目模板创建了 `EmployeeManager.Blazor.ServerSide` 项目。你也可以删除项目模板中包含的默认 Razor 组件和类，以减少杂乱。

## Entity Framework Core 模型和仓库

为了执行 CRUD 操作，你需要使用 Entity Framework Core。因此，你需要在项目中拥有一个自定义的 `DbContext` 和实体类（`Employee` 和 `Country`）。

在项目根文件夹下添加 `Models` 文件夹，并从之前的项目（例如 Employee Manager 的 MVC 版本）中将 `AppDbContext.cs`、`Employee.cs` 和 `Country.cs` 文件放置到该文件夹中。将这些文件添加到项目后，确保将其命名空间更改为 `EmployeeManager.Blazor.ServerSide.Models`。你已经熟悉了数据访问所需的 EF Core 模型，因此这里不再赘述。

> **注意**
> 你可以从本书的源代码下载中获取本章正在开发的 Employee Manager 应用程序的完整代码。

与其在 Razor 组件中直接使用 `AppDbContext` 类，不如创建仓库来封装 CRUD 操作。要创建仓库，请添加 `Repositories` 文件夹，并向其中添加两个接口，分别命名为 `IEmployeeRepository` 和 `ICountryRepository`。这些接口应该看起来很熟悉，因为你在学习 Web API 时已经创建过它们。为了方便你快速参考，它们如清单 8-1 所示。

# 仓储模式与依赖注入

## 定义接口

清单 8-1

`IEmployeeRepository` 和 `ICountryRepository` 接口

```csharp
public interface IEmployeeRepository
{
    List<Employee> SelectAll();
    Employee SelectByID(int id);
    void Insert(Employee emp);
    void Update(Employee emp);
    void Delete(int id);
}

public interface ICountryRepository
{
    List<Country> SelectAll();
}
```

## 实现仓储类

接下来，向 `Repositories` 文件夹添加一个名为 `EmployeeRepository` 的新类，并在其中实现 `IEmployeeRepository` 接口。清单 8-2 展示了完整的 `EmployeeRepository` 类。

清单 8-2

`EmployeeRepository` 封装了对 `Employees` 表的 CRUD 操作

```csharp
public class EmployeeRepository : IEmployeeRepository
{
    private AppDbContext db = null;

    public EmployeeRepository(AppDbContext db)
    {
        this.db = db;
    }

    public List<Employee> SelectAll()
    {
        return db.Employees.ToList();
    }

    public Employee SelectByID(int id)
    {
        return db.Employees.Find(id);
    }

    public void Insert(Employee emp)
    {
        db.Employees.Add(emp);
        db.SaveChanges();
    }

    public void Update(Employee emp)
    {
        db.Employees.Update(emp);
        db.SaveChanges();
    }

    public void Delete(int id)
    {
        Employee emp = db.Employees.Find(id);
        db.Employees.Remove(emp);
        db.SaveChanges();
    }
}
```

这段代码应该看起来很熟悉，因为你已经使用过 EF Core 方法，例如 `Add()`、`Update()`、`Remove()` 和 `SaveChanges()`。`EmployeeRepository` 类在构造函数中注入了 `AppDbContext`，并将其存储在一个类成员变量中。所有其他方法在执行 CRUD 操作时都会使用 `db` 成员变量。`CountryRepository` 实现了 `ICountryRepository`，如清单 8-3 所示。

清单 8-3

`CountryRepository` 从 `Countries` 表返回所有国家

```csharp
public class CountryRepository : ICountryRepository
{
    private readonly AppDbContext db = null;

    public CountryRepository(AppDbContext db)
    {
        this.db = db;
    }

    public List<Country> SelectAll()
    {
        return db.Countries.ToList();
    }
}
```

## 注册服务

你需要向 DI 框架注册 `AppDbContext`、`EmployeeRepository` 和 `CountryRepository` 类。这是因为你希望在后续章节开发的 Razor 组件中注入这些仓库。为此，请打开 `Startup` 类，并向 `ConfigureServices()` 方法添加代码，如清单 8-4 所示。

清单 8-4

向 DI 容器注册 `AppDbContext` 和仓库

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddRazorPages();
    services.AddServerSideBlazor();

    services.AddDbContext<AppDbContext>(options => options.UseSqlServer(this.Configuration.GetConnectionString("AppDb")));
    services.AddScoped<IEmployeeRepository, EmployeeRepository>();
    services.AddScoped<ICountryRepository, CountryRepository>();
}
```

注意以粗体显示的代码。第一行注册了 `AppDbContext` 以供 DI 使用。该代码从 `appsettings.json` 文件中获取数据库连接字符串（如果你还没有添加连接字符串，则需要将其添加到 `appsettings.json` 文件中）。第二行和第三行使用 `AddScoped()` 方法向 DI 注册了 `EmployeeRepository` 和 `CountryRepository`。回顾前面章节的内容，使用 `AddScoped()` 方法添加的服务会在每次请求时创建一次。

> **注意**
> 你是使用 Blazor Server App 项目模板创建此应用程序的。你会注意到 `ConfigureServices()` 调用了 `AddRazorPages()` 和 `AddServerSideBlazor()` 方法来注册 Blazor 服务器端应用程序所需的服务。类似地，`Configure()` 方法内部的 `UseEndpoints()` 调用使用 `MapBlazorHub()` 和 `MapFallbackToPage()` 方法来设置 Blazor 的路由。

## 显示员工列表

为了显示员工列表（图 8-4），你需要创建一个名为 `List.razor` 的 Razor 组件。

![显示员工列表](img/481875_1_En_8_Fig4_HTML.jpg)
*图 8-4 显示员工列表*

要添加 `List.razor`，请右键单击 `Pages` 文件夹，然后选择“添加” ➤ “新建项”，打开“添加新项”对话框，如图 8-5 所示。

![添加新的 Razor 组件](img/481875_1_En_8_Fig5_HTML.jpg)
*图 8-5 添加新的 Razor 组件*

从列表中选择“Razor 组件”条目，将名称指定为 `List`，然后单击“添加”按钮。

一旦 `List.razor` 被添加，在 Visual Studio 编辑器中打开它，并在 Razor 组件的顶部添加清单 8-5 所示的代码。

清单 8-5

定义路由并注入服务

```csharp
@page "/"
@page "/Employees/List"
@using Microsoft.AspNetCore.WebUtilities
@inject NavigationManager UriHelper
@inject IEmployeeRepository EmpRepository
```

## 指令说明

该代码由一系列指令组成。您希望将 `List.razor` 组件用作一个“页面”，而不是将其嵌套在其他组件内部。因此，使用了 `@page` 指令将该组件与路由模板关联起来。请注意，代码中使用了两个 `@page` 指令，每个指令都指定了一个路由模板。第一个 `@page` 指令使该组件成为应用程序的默认页面，因此其路由模板为“`/`”。第二个 `@page` 指令使该组件可通过 `/Employees/List` 访问。Blazor 路由与 ASP.NET Core 的终结点路由集成在一起。

`@using` 指令指定了您想要使用的命名空间（本例中为 `Microsoft.AspNetCore.WebUtilities`）。您也可以将此命名空间指定在 `_Imports.razor` 文件中，这样所有组件都可以使用它，而无需使用 `@using` 指令。该命名空间中的 `QueryHelpers` 类将在后续代码中使用。

然后，使用 `@inject` 指令注入 `Microsoft.AspNetCore.Components.NavigationManager` 类的对象。`@inject` 指令指定了两项内容：要注入的类型，后跟一个用于接收注入类型的属性名称（该属性由编译器自动创建）。您在 C# 代码中使用此属性名称来访问注入的对象。

注入到组件中的 `NavigationManager` 对象可用于处理 URL 和编程式导航。您可以使用此对象来读取查询字符串值（如果有），本节稍后将对此进行讨论。

同样，代码注入了 `IEmployeeRepository` 对象，可通过 `EmpRepository` 属性进行访问。

接下来，在刚刚讨论的指令下方添加一个 `@code` 块，并将清单 8-6 中所示的代码写入其中。

```csharp
@code {
    List<Employee> Employees { get; set; }
    string Message { get; set; }

    protected override void OnInitialized()
    {
        Employees = EmpRepository.SelectAll();
        var uri = new Uri(UriHelper.Uri);
        if (QueryHelpers.ParseQuery(uri.Query).Count > 0)
        {
            Message = QueryHelpers.ParseQuery(uri.Query)
                .First().Value;
        }
    }
}
```

**清单 8-6 `@code` 块获取员工列表**

`@code` 块声明了两个属性，即 `Employees` 和 `Message`。前者属性用于存储由 `EmpRepository` 返回的员工列表，而后者属性用于存储要向用户显示的消息（如果有）。

然后是 `OnInitialized()` 生命周期方法，该方法在组件初始化时被调用。在 `OnInitialized()` 方法内部，代码调用了 `EmpRepository` 对象的 `SelectAll()` 方法来检索 `Employee` 对象的 `List`。`SelectAll()` 的返回值被赋值给 `Employees` 属性。

下一段代码检查 URL 是否包含消息。您需要这样做，因为删除组件（本章稍后讨论）会通过查询字符串向员工列表页面传递一条消息。如果查询字符串中存在此消息，则需要将其显示给用户。

首先，根据当前 URL 创建一个 `Uri` 对象。当前 URL 是通过 `UriHelper` 对象的 `Uri` 属性获取的。返回的 URL 被传递给 `Uri` 类的构造函数。

接下来的 `if` 语句检查查询字符串是否包含任何参数。这是借助 `QueryHelpers` 类及其 `ParseQuery()` 方法完成的。`ParseQuery()` 方法解析查询字符串以获取其键值对。`Count` 属性返回键值对的数量。在内部，代码选取第一个查询字符串值（本例中只有一个键值对）并将其赋值给 `Message` 属性。该消息将显示给用户。

> **注意**
> 在此示例中，您使用查询字符串参数将消息从删除员工页面传递到员工列表页面。但是，您也可以使用路由参数来代替查询字符串。路由参数将在后续章节中讨论。在更实际的场景中，您还应该对传递的查询字符串参数进行一些错误检查和验证。

## HTML 表格与链接

至此，`@code` 块完成。在 `@code` 块下方，编写 HTML 标记和混合的 C# 代码，以表格形式显示员工列表（清单 8-7）。

```razor
<h3>List of Employees</h3>
@Message
<a href="/employees/insert">Insert</a>

<table>
    <thead>
        <tr>
            <th>Employee ID</th>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Title</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var item in Employees)
        {
            <tr>
                <td>@item.EmployeeID</td>
                <td>@item.FirstName</td>
                <td>@item.LastName</td>
                <td>@item.Title</td>
                <td>
                    <a href="/employees/update/@item.EmployeeID">Update</a>
                    <a href="/employees/delete/@item.EmployeeID">Delete</a>
                </td>
            </tr>
        }
    </tbody>
</table>
```

**清单 8-7 在 HTML 表格中显示员工列表**

在页面标题下方，页面上显示了 `Message` 属性的值。一个锚点元素指向可通过 `/employees/insert` 访问的 Insert.razor 组件（本章稍后讨论）。

> **注意**
> 在此示例中，您使用了锚点元素，因为导航非常简单直接。Blazor 还提供了 `<NavLink>` 组件，可用于呈现指向 Razor 组件的超链接。它有一些额外的功能，例如，如果 `href` 属性与当前 URL 匹配，则自动为链接设置活动的 CSS 类。

然后，渲染一个 `<table>` 来显示员工列表。请注意使用 `@foreach` 循环来生成表格行。生成的每一行都显示员工的 `EmployeeID`、`FirstName`、`LastName` 和 `Title`。每一行还包含“更新”和“删除”链接。“更新”链接指向可通过 `/employees/update` 访问的 Update.razor，“删除”链接指向可通过 `/employees/delete` 访问的 Delete.razor。`EmployeeID` 也会在这些路由中传递。

至此，List.razor 组件完成。

## 插入新员工

单击员工列表组件上的“插入”链接，将导航到另一个组件，您可以在其中插入新员工（图 8-6）。

![图 8-6 插入新员工](../images/481875_1_En_8_Chapter/481875_1_En_8_Fig6_HTML.jpg)

要开发此组件，请在 Pages 文件夹中添加一个名为 Insert.razor 的新 Razor 组件。

然后，在 Insert.razor 顶部添加清单 8-8 中所示的指令。

```razor
@page "/Employees/Insert"
@inject IEmployeeRepository EmpRepository
@inject ICountryRepository CtryRepository
```

**清单 8-8 为 Insert.razor 定义路由和注入仓库**

此处，`@page` 指令指定路由模板为 `/Employees/Insert`。`@inject` 语句注入了两个仓库，它们可以分别作为 `EmpRepository` 和 `CtryRepository` 属性进行访问。

接下来，向组件添加一个 `@code` 块，并编写清单 8-9 中所示的代码。

```csharp
@code {
```

`Employee EmployeeModel { get; set; }`

`List<Country> Countries { get; set; }`

`string Message { get; set; }`

`protected override void OnInitialized()`

`{`

`    EmployeeModel = new Employee();`

`    Countries = CtryRepository.SelectAll();`

`}`

`private void OnSaveClick()`

`{`

`    EmpRepository.Insert(EmployeeModel);`

`    Message = "Employee inserted successfully!";`

`}`

`}`

## 清单 8-9
包含属性和事件处理程序的 `@code` 块

```csharp
Employee EmployeeModel { get; set; }

List<Country> Countries { get; set; }

string Message { get; set; }

protected override void OnInitialized()
{
    EmployeeModel = new Employee();
    Countries = CtryRepository.SelectAll();
}

private void OnSaveClick()
{
    EmpRepository.Insert(EmployeeModel);
    Message = "Employee inserted successfully!";
}
```

`@code` 代码块定义了三个属性，分别是 `EmployeeModel`、`Countries` 和 `Message`。`EmployeeModel` 属性的类型为 `Employee`，用于与数据输入表单（将在后文讨论）进行数据绑定。`Countries` 属性持有一个 `Country` 对象的 `List`，用于填充国家下拉列表。`Message` 字符串属性用于向用户显示成功或错误消息。

随后，`@code` 代码块重写了 `OnInitialized()` 生命周期方法。在该方法内部，代码将一个新的 `Employee` 对象赋值给 `EmployeeModel` 属性。代码还调用了 `CtryRepository` 的 `SelectAll()` 方法，该方法从 Countries 表中获取所有国家的列表。

接下来，`@code` 代码块包含一个名为 `OnSaveClick()` 的事件处理方法。此事件处理方法处理数据输入表单（将在后文讨论）的 `OnValidSubmit` 事件。在该方法内部，代码通过传递与表单绑定的 `Employee` 对象数据（由 `EmployeeModel` 属性表示）来调用 `EmpRepository` 的 `Insert()` 方法。通过将成功消息赋值给 `Message` 属性，将其显示给用户。

至此，`@code` 代码块结束。现在，继续添加清单 8-10 中所示的标记。

## 清单 8-10
使用 `<EditForm>` 组件创建数据输入表单

```html
<EditForm Model="EmployeeModel" OnValidSubmit="OnSaveClick">
    <DataAnnotationsValidator />
    <ValidationSummary />
    <!-- 其他标记将在下文添加 -->
</EditForm>

<p>Insert New Employee</p>
<p>@Message</p>
<p><a href="employeelisting">Back to Employee Listing</a></p>
```

请注意以粗体显示的标记。它展示了用于定义数据输入表单的 Blazor `<EditForm>` 组件。`<EditForm>` 元素的 `Model` 属性指定了一个用于与表单进行数据绑定的模型对象。请注意 `EmployeeModel` 属性是如何用于此目的的。`OnValidSubmit` 属性表示一个事件，当表单包含有效条目并由用户提交时触发。之前在 `@code` 代码块中创建的 `OnSaveClick()` 方法被指定为 `OnValidSubmit` 事件的事件处理程序。

在 `<EditForm>` 元素内部，有两个组件，分别是 `<DataAnnotationsValidator>` 和 `<ValidationSummary>` 元素。`<DataAnnotationsValidator>` 组件为此表单启用了基于数据注释的验证。`Employee` 模型类使用了诸如 `[Required]` 和 `[StringLength]` 之类的数据注释。使用 `<DataAnnotationsValidator>` 意味着可以根据这些数据注释对表单进行验证。`<ValidationSummary>` 组件会渲染表单中的验证错误列表（如果有的话）。

表单的其他部分对你来说应该很熟悉，因为你在 `List.razor` 组件中也使用了它们。

接下来，在 `<DataAnnotationsValidator>` 和 `<ValidationSummary>` 组件之间添加清单 8-11 中所示的标记。为清晰起见，仅显示名字字段；其他字段将在后文讨论。

## 清单 8-11
定义表单字段和验证

```html
<p>
    First Name :
    <InputText @bind-Value="EmployeeModel.FirstName" />
    <ValidationMessage For="@(() => EmployeeModel.FirstName)" />
</p>
<!-- ... 其他字段 ... -->
```

请注意以粗体显示的代码。它展示了用于渲染文本框（类型为 `text` 的 HTML `<input>` 字段）的 `<InputText>` 组件。`<InputText>` 需要与 `Employee` 对象的 `FirstName` 属性进行数据绑定。这是通过将组件的 `@bind-Value` 属性设置为 `Employee` 对象的 `FirstName` 属性来实现的。

为了显示字段级别的验证错误（如果有的话），使用了 `<ValidationMessage>` 组件。`<ValidationMessage>` 元素的 `For` 属性指定了一个 lambda 表达式，该表达式代表一个关联的模型属性（本例中为 `FirstName`）。

与 `<InputText>` 组件类似，还有几个其他组件，包括 `<InputDate>`、`<InputSelect>` 和 `<InputTextArea>`。这些组件分别渲染类型为 `date` 的 `<input>` 字段、`<select>` 元素和 `<textarea>`。在此示例中，`BirthDate` 和 `HireDate` 模型属性使用 `<InputDate>` 组件显示，`Country` 属性使用 `<InputSelect>` 组件显示，`Notes` 属性使用 `<InputTextArea>` 组件显示。

显示 `BirthDate` 和 `HireDate` 属性的标记如清单 8-12 所示。

## 清单 8-12
使用 `<InputDate>` 组件显示 `BirthDate` 和 `HireDate`

```html
<InputDate @bind-Value="EmployeeModel.BirthDate" />
<ValidationMessage For="@(() => EmployeeModel.BirthDate)" />

<InputDate @bind-Value="EmployeeModel.HireDate" />
<ValidationMessage For="@(() => EmployeeModel.HireDate)" />
```

此标记与前一个非常相似，只是它使用了 `<InputDate>` 组件。使用 `@bind-Value` 属性分别将 `BirthDate` 和 `HireDate` 属性进行数据绑定。`<ValidationMessage>` 元素显示 `BirthDate` 和 `HireDate` 属性的验证消息。

> **注意**
> 诸如 `<InputText>`、`<InputDate>`、`<InputSelect>` 和 `<InputTextArea>` 之类的组件统称为输入组件。当字段值发生更改以及提交表单时，输入组件会进行验证（如果关联了验证逻辑）。你也可以使用纯 HTML `<input>` 元素来渲染数据输入字段。

要显示 `Country` 属性，请使用 `<InputSelect>` 组件。你还需要添加一些代码，因为需要根据 `Countries` 列表添加 `<option>` 元素。清单 8-13 展示了如何实现这一点。

## 清单 8-13
使用 `<InputSelect>` 组件显示 `Country`

```html
<InputSelect @bind-Value="EmployeeModel.Country">
    <option value="">Please select</option>
    @foreach (var c in Countries)
    {
        <option value="@c.Name">@c.Name</option>
    }
</InputSelect>
<ValidationMessage For="@(() => EmployeeModel.Country)" />
```

`<InputSelect>` 元素通过 `@bind-Value` 属性与 `Country` 属性进行数据绑定。一个空的 `<option>` 元素（值为 "Please select"）被添加到生成的 `<select>` 元素中。此外，一个 `foreach` 循环遍历 `Countries` 列表，并为每个可用的国家添加 `<option>` 元素。像之前一样，使用 `<ValidationMessage>` 组件显示验证消息。

要显示 `Notes` 属性，请添加清单 8-14 中所示的标记。

## 清单 8-14
使用 `<InputTextArea>` 组件显示 `Notes`

```html
<InputTextArea @bind-Value="EmployeeModel.Notes" />
<ValidationMessage For="@(() => EmployeeModel.Notes)" />
```

## 使用 `<InputTextArea>` 组件显示 Notes

```
<InputTextArea @bind-Value="EmployeeModel.Notes" rows="5" cols="60" />
```

**清单 8-14**

请注意，除了 `@bind-Value` 属性之外，`<InputTextArea>` 元素还指定了 `rows` 和 `cols` 属性，以指定生成的 `<textarea>` 的行数和列数。最后，数据输入表单底部还有一个用于提交表单的“提交”按钮。你可以从本章的代码下载中获取 `Insert.razor` 的完整上下文。

> **注意**
> 你可能会注意到，在插入员工时，插入组件最初会在 `BirthDate` 和 `HireDate` 输入组件中显示 `DateTime.MinValue`。如果你想将这些字段显示为空，只需将 `Employee` 类的 `BirthDate` 和 `HireDate` 属性设置为可为空即可。例如，`BirthDate` 属性可以更改为 `public DateTime? BirthDate { get; set; }`，`HireDate` 可以更改为 `public DateTime? HireDate { get; set; }`。

## 更新现有员工

在员工列表页面上点击“更新”按钮，会跳转到用于更新现有员工的 Razor 组件，该组件会显示现有员工信息以供编辑（图 8-7）。

![../images/481875_1_En_8_Chapter/481875_1_En_8_Fig7_HTML.jpg](img/481875_1_En_8_Fig7_HTML.jpg)

**图 8-7**

要创建此页面，请添加一个名为 `Update.razor` 的新 Razor 组件，并放置 `@page` 和 `@inject` 语句，如代码清单 8-15 所示。

```
@page "/Employees/Update/{EmployeeID:int}"

@inject IEmployeeRepository EmpRepository

@inject ICountryRepository CtryRepository
```

**代码清单 8-15**

请注意以粗体显示的代码。它定义了更新组件的路由模板。更新组件需要接受一个 `EmployeeID`，以便更新其详细信息。因此，路由模板还包含一个名为 `EmployeeID` 的路由参数。`EmployeeID` 是一个整数值，因此参数约束将其数据类型指定为 `int`。`@inject` 语句与之前创建的插入组件相同，用于将 `EmployeeRepository` 和 `CountryRepository` 对象注入到组件中。

接下来，添加一个 `@code` 块，并在其中放入代码清单 8-16 所示的代码。

```
@code {
    [Parameter]
    public int EmployeeID { get; set; }
    Employee EmployeeModel { get; set; }
    List Countries { get; set; }
    string Message { get; set; }

    protected override void OnInitialized()
    {
        Countries = CtryRepository.SelectAll();
        EmployeeModel = EmpRepository.SelectByID(EmployeeID);
    }

    private void OnSaveClick()
    {
        EmpRepository.Update(EmployeeModel);
        Message = "Employee updated successfully!";
    }
}
```

**代码清单 8-16**

请注意以粗体显示的代码。首先，有一个公共的 `EmployeeID` 整数属性。`EmployeeID` 路由参数的值将被赋值给此属性。其上方标记的 `[Parameter]` 特性负责完成此工作。
除了获取所有国家/地区的列表外，`OnInitialized()` 生命周期方法还会从数据库中获取一个现有员工。这是通过调用 `EmpRepository` 的 `SelectByID()` 方法并传入 `EmployeeID` 来实现的。返回的 `Employee` 对象充当 `<EditForm>` 组件的模型，并存储在 `EmployeeModel` 属性中。
`OnSaveClick()` 方法充当 `<EditForm>` 元素的 `OnValidSubmit` 事件处理程序。在其内部，它调用 `EmpRepository` 的 `Update()` 方法，并将修改后的 `Employee` 对象（由 `EmployeeModel` 属性表示）传递给它。

在 `@code` 块下方，你需要编写用于渲染更新表单的标记。此标记与插入组件的标记非常相似，使用了 `<EditForm>` 组件以及其他输入组件（如 `<InputText>`）。唯一的区别是它还会在表格中显示正在修改的 `EmployeeID`（代码清单 8-17）。

```
Update Existing Employee

@Message

Employee ID :

@EmployeeModel.EmployeeID

...

...

Back to Employee Listing
```

**代码清单 8-17**

如你所见，正在修改的 `EmployeeID` 会输出到页面上。其他标记与插入组件相同，你可以从本章代码下载中的 `Update.razor` 文件中获取。

## 删除现有员工

在员工列表页面上点击“删除”按钮后，你会导航到删除现有员工的 Razor 组件（图 8-8）。

![../images/481875_1_En_8_Chapter/481875_1_En_8_Fig8_HTML.jpg](img/481875_1_En_8_Fig8_HTML.jpg)

**图 8-8**

要创建删除组件，请添加一个名为 `Delete.razor` 的新 Razor 组件，并按代码清单 8-18 所示进行设置。

```
@page "/Employees/Delete/{EmployeeID:int}"

@inject IEmployeeRepository EmpRepository

@inject NavigationManager UriHelper
```

**代码清单 8-18**

这段代码你应该很熟悉，因为它与更新组件非常相似。与更新组件一样，路由模板包含 `EmployeeID` 参数。还要注意，除了注入 `EmpRepository` 之外，它还注入了 `NavigationManager` 对象。你需要此对象，以便在删除员工记录后以编程方式导航回员工列表页面。

在 `@page` 和 `@inject` 指令下方，你需要编写如代码清单 8-19 所示的 `@code` 块。

```
@code {
    [Parameter]
    public int EmployeeID { get; set; }
    Employee EmployeeModel { get; set; }
    string Message { get; set; }

    protected override void OnInitialized()
    {
        EmployeeModel = EmpRepository.SelectByID(EmployeeID);
    }

    private void OnDeleteClick()
    {
        EmpRepository.Delete(EmployeeID);
        Message = "Employee deleted successfully!";
        UriHelper.NavigateTo
            ($"/employees/list?Message={Message}");
    }
}
```

**代码清单 8-19**

# 代码块解析

`@code`块声明了`EmployeeID`公共属性，并用`[Parameter]`特性标记了它。这样，路由中传递的`EmployeeID`就会被赋值给`EmployeeID`属性。
`EmployeeModel`属性在`OnInitialized()`生命周期方法中被赋值。这是通过调用`EmpRepository`的`SelectByID()`方法并传入`EmployeeID`值来实现的。
点击“删除”按钮后，会调用`OnDeleteClick()`事件处理方法。在该方法内部，代码通过传入`EmployeeID`来调用`EmpRepository`的`Delete()`方法。一条成功消息被赋值给`Message`属性。
成功删除员工记录后，你需要将用户带回员工列表页面。此外，你还希望在员工列表页面上显示一条成功消息，以指示删除操作的结果。为此，代码使用了`UriHelper`对象。`UriHelper`的`NavigateTo()`方法接受一个要导航到的URL，并将用户重定向到该URL。在这里，代码还传递了一个名为`Message`的查询字符串参数，该参数保存了`Message`属性的值。回想一下，你在`List.razor`中编写了代码来读取此查询字符串参数并在屏幕上渲染。

# 删除功能实现

在`@code`块下方，你需要编写标记，将`EmployeeModel`中的员工详细信息显示到HTML表格中。你还需要向用户请求删除确认。你也可以在此处使用`<EditForm>`组件。但是，由于此页面上没有可编辑的控件，因此你使用如代码清单8-20所示的变体。

```
Delete Existing Employee

Warning : You are about to delete an employee record.

EmployeeID :

@EmployeeModel.EmployeeID

...

...

Delete

Back to Employee Listing

代码清单 8-20

显示员工详细信息并请求删除确认
```

请注意以粗体显示的代码。这里，你使用了`<form>`元素而不是`<EditForm>`组件。在其内部，渲染了一个显示员工详细信息的表格。为清晰起见，仅显示了表格的第一行和最后一行（你可以从本章的代码下载中获取完整的标记）。第一行显示`EmployeeID`，最后一行包含一个`<button>`元素。该按钮的`type`是`button`而不是`submit`。此外，`@onclick`事件属性被赋值为`OnDeleteClick`（你在`@code`块中编写的事件处理方法的名称）。这样，点击“删除”按钮将调用`OnDeleteClick()`事件处理方法。

**注意**
`onclick`事件处理程序方法可以接受一个类型为`MouseEventArgs`的参数。此事件参数对象提供有关事件的附加信息，例如Ctrl、Shift和Alt键的状态、鼠标指针的屏幕坐标、按下的鼠标按钮等。在前面显示的代码中，你不需要任何此类信息，因此未使用该参数。

至此，执行CRUD操作所需的全部四个Razor组件（`List.razor`、`Insert.razor`、`Update.razor`和`Delete.razor`）已完成。在运行应用程序并确认其工作正常之前，你需要将CSS样式表和布局应用到应用程序。这将在下一节中说明。

# 应用CSS与布局

从前一章的示例中，你知道Employee Manager的样式信息位于`/wwwroot/Styles`文件夹下的`Site.css`文件中。因此，首先将`Site.css`文件放入Blazor项目的`/wwwroot/styles`文件夹中。

然后，从Pages文件夹中找到`_Host.cshtml`文件，并按清单8-21所示进行修改。

```
@page "/"

@namespace EmployeeManager.Blazor.ServerSide.Pages

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

...

Employee Manager

...

清单 8-21

应用 CSS 样式表
```

`_Host.cshtml`文件包含顶级HTML元素，例如`<html>`、`<head>`和`<body>`。
请注意以粗体显示的标记。它将应用程序的标题设置为**Employee Manager**，并添加了指向`/wwwroot/Styles`文件夹中`Site.css`的`<link>`元素。确保移除其他将Bootstrap CSS框架应用于应用程序的`<link>`元素。

`<ValidationMessage>`和`<ValidationSummary>`组件在显示错误消息时使用名为`validation-message`的CSS类。因此，将其添加到你的`Site.css`文件中：

```
.validation-message {

color: red;

font-weight: bold;

}
```

接下来，从Shared文件夹中找到`MainLayout.razor`文件，并按清单8-22所示进行修改。

```
@inherits LayoutComponentBase

Employee Manager

@Body

清单 8-22

MainLayout.razor 包含应用于组件的布局
```

# 集成 ASP.NET Core Identity

在前面的章节中，你使用 Blazor 服务器端托管模型开发了 Employee Manager。尽管该应用程序能够执行 CRUD 操作，但它缺少用户身份验证。就用户身份验证而言，Blazor 服务器端应用程序可以像 ASP.NET Core MVC 和 ASP.NET Core Razor Pages 应用程序一样利用 ASP.NET Core Identity。

在将 ASP.NET Core Identity 支持集成到 Employee Manager Blazor 应用程序时，你需要添加与本书前面为 Razor Pages 版本的 Employee Manager 所做的相同的 Identity DbContext、模型、Razor Pages 和启动配置。你也可以使用 MVC 版本，但 Razor Pages 版本在这里更合适，因为 Blazor 语法与 Razor Pages 语法非常接近。

由于所需的所有部分都已准备就绪，只需按照以下说明将它们复制到此项目中即可。然后，按照后续章节的说明，在几个地方对它们进行微调。

为了在此项目中集成 ASP.NET Core Identity，你需要执行以下步骤。

## 布局说明

该标记非常简单。Blazor 布局继承自 `LayoutComponentBase` 类。此处，布局设置了应用程序的主标题。要在布局文件中的特定位置渲染各种 Razor 组件的输出，请使用 `@Body` 语法。在将 ASP.NET Core Identity 与应用程序集成后，你将再次回顾 MainLayout。

> **注意**
> 你可能想知道 `MainLayout.razor` 究竟应用于哪些 Razor 组件。这是在项目根文件夹下的 `App.razor` 文件中完成的。所有组件都基于此设置应用了 MainLayout。

## 添加 IdentityDbContext 和关联类

在 Employee Manager Blazor 应用程序的根文件夹下创建一个名为 `Security` 的新文件夹。然后，从 Razor Pages 版本的 Employee Manager 中将以下文件复制到该文件夹：

*   `AppIdentityDbContext.cs`
*   `AppIdentityUser.cs`
*   `AppIdentityRole.cs`

添加这些文件后，确保将其命名空间更改为 `EmployeeManager.Blazor.ServerSide.Security`。第一个文件表示与底层数据存储通信的 `AppIdentityDbContext`。另外两个文件分别表示自定义用户和角色。

> **注意**
> 你还需要 ASP.NET Core Identity 使用的数据库表。如果你已经完成了本书中讨论的早期版本的 Employee Manager，那么 Northwind 数据库中已经存在这些表。否则，你需要安装 `dotnet-ef` 工具和 EF Core 迁移来创建所需的表。有关更多详细信息，请参阅第 3 章。

## 添加注册和登录视图模型

项目根文件夹中已有一个包含实体类（如 `Employee` 和 `Country`）的 `Models` 文件夹。将 Razor Pages 版本中的 `Register.cs` 和 `SignIn.cs` 文件添加到该文件夹中。

添加文件后，将其命名空间更改为 `EmployeeManager.Blazor.ServerSide.Models`。这些文件分别表示用户注册页面和登录页面的视图模型。

## 添加注册、登录和注销 Razor Pages

在 `Pages` 文件夹下，创建一个名为 `Security` 的子文件夹。然后，从 Razor Pages 版本中复制以下文件：

*   `Register.cshtml` 和 `Register.cshtml.cs`
*   `SignIn.cshtml` 和 `SignIn.cshtml.cs`
*   `SignOut.cshtml` 和 `SignOut.cshtml.cs`

`.cshtml` 文件包含 Razor Pages 标记，而 `.cshtml.cs` 文件包含 `PageModel` 类。和之前一样，将页面模型类的命名空间更改为 `EmployeeManager.Blazor.ServerSide.Pages.Security`。

添加这些文件后，打开 `SignIn.cshtml.cs` 并转到 `OnPostAsync()` 页面处理程序方法。如果登录操作成功，用户应被重定向到默认的 Razor 组件（`List.razor`）。因此，按清单 8-23 所示更改该行。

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
            return Redirect("/Employees/List");
        }
        else
        {
            ModelState.AddModelError("", "Invalid user details");
        }
    }
    return Page();
}
```

**清单 8-23** 成功登录后用户被重定向到 `List.razor`

回想一下，`List.razor` 与 `/Employees/List` 路由模板相关联。

现在打开 `SignOut.cshtml.cs` 并将 `OnPostAsync()` 页面处理程序方法重命名为 `OnGetAsync()`。你需要这样做，因为在这种情况下，“注销”按钮位于 `MainLayout.razor`（Razor Pages 外部）中。单击“注销”按钮应调用 `SignInManager` 的 `SignOutAsync()` 方法。修改后的页面处理程序如清单 8-24 所示。

```csharp
public async Task OnGetAsync()
{
    await signinManager.SignOutAsync();
    return RedirectToPage("/Security/SignIn");
}
```

**清单 8-24** `SignOut` 页面的 `OnGetAsync()` 页面处理程序

如你所见，`OnGetAsync()` 通过调用 `SignInManager` 的 `SignOutAsync()` 方法移除身份验证 cookie，并将用户重定向到登录页面。

## 添加 _Layout、_ViewStart 和 _ViewImports 文件

在本章前面，你使用了 `MainLayout.razor` 和 `_Imports.razor` 文件。它们应用于 Razor 组件。Register、SignIn 和 SignOut Razor Pages 也需要它们的布局页面、视图起始页面和视图导入页面。因此，从 Razor Pages 版本中复制这些文件，并将它们放置在 Pages > Security 文件夹中：

*   `_Layout.cshtml`
*   `_ViewStart.cshtml`
*   `_ViewImports.cshtml`

然后打开 `_ViewImports.cshtml` 并修改它以包含 Security 命名空间，如清单 8-25 所示。

```cshtml
@using EmployeeManager.Blazor.ServerSide.Pages.Security
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 8-25** 将 Security 命名空间添加到 `_ViewImports.cshtml`

如你所见，`using` 语句现在指定了 `EmployeeManager.Blazor.ServerSide.Pages.Security` 命名空间。由于这条语句，你可以在 `@model` 指令中直接指定页面模型类名，而无需使用完全限定类名。此外，还有一条 `@addTagHelper` 语句，因为 Razor Pages 使用 Tag Helpers 来渲染其用户界面。

## 注册和配置 ASP.NET Core Identity

为了使用 ASP.NET Core Identity，你需要在 Startup 类的 `ConfigureServices()` 方法中注册它。如清单 8-26 所示。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddRazorPages();
    services.AddServerSideBlazor();
```

# 注册 ASP.NET Core Identity 服务

```csharp
services.AddDbContext(options => options.UseSqlServer(this.Configuration.GetConnectionString("AppDb")));

services.AddDbContext(options =>
    options.UseSqlServer(this.Configuration.GetConnectionString("AppDb")));

services.AddIdentity()
    .AddEntityFrameworkStores();

services.AddScoped();
services.AddScoped();
}
```

*清单 8-26*

请注意以粗体显示的代码。首先，它使用`AddDbContext()`方法将`AppIdentityDbContext`注册到 DI 容器中。其次，它使用`AddIdentity()`方法注册 ASP.NET Core Identity 服务。这也会将应用程序的安全方案设置为 ASP.NET Core Identity。这段代码你应该很熟悉，因为在早期版本的 Employee Manager 中也使用过。

接下来，进入`Configure()`方法并按照清单 8-27 所示进行修改。

## 添加身份验证和授权中间件

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    ...

    app.UseStaticFiles();
    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapBlazorHub();
        endpoints.MapFallbackToPage("/_Host");
    });
}
```

*清单 8-27*

`UseAuthentication()`方法将身份验证中间件添加到请求管道中。类似地，`UseAuthorization()`方法添加授权中间件。现在你可以决定应用程序的哪些部分需要身份验证和授权。

## 保护 CRUD Razor 组件

就正在开发的 Employee Manager 应用程序而言，你需要保护所有参与 CRUD 操作的 Razor 组件。这包括`List.razor`、`Insert.razor`、`Update.razor`和`Delete.razor`。

为了在这些 Razor 组件中启用用户身份验证，你需要使用`@attribute`指令。`@attribute`指令后跟一个属性，该属性会被添加到生成的组件类中。清单 8-28 展示了如何将`@attribute`添加到`List.razor`组件中。

```razor
@page "/"
@page "/Employees/List"

@using Microsoft.AspNetCore.WebUtilities
@inject NavigationManager UriHelper
@inject IEmployeeRepository EmpRepository

@attribute [Authorize(Roles = "Manager")]
```

*清单 8-28*

`@attribute`指令向组件添加一个属性

请注意以粗体显示的行。它包含`@attribute`指令，后跟`[Authorize]`属性。`[Authorize]`属性将`Roles`属性指定为`Manager`。你会发现`[Authorize]`属性的语法与之前的示例相同。回想一下，在 MVC 应用程序中，`[Authorize]`应用于操作或控制器，而在 Razor Pages 应用程序中，它应用于页面模型类。在 Blazor 中，它是通过`@attribute`指令应用的。

使用`@attribute`指令将`[Authorize]`属性添加到其他 Razor 组件。此时，如果你运行应用程序，默认组件（回想一下，`List.razor`与“/”路由模板关联）会显示一条错误消息，如图 8-9 所示。

![访问 List.razor 组件时出错](../images/481875_1_En_8_Chapter/481875_1_En_8_Fig9_HTML.jpg)

*图 8-9*

如你所见，如果用户未通过身份验证或用户无权访问某个组件，浏览器中会显示一条错误消息（未授权）。这是默认的错误消息，你可以按照稍后的描述进行自定义。

要消除此错误，请导航到`/security/signin`并使用有效的用户帐户登录。成功登录系统后，你将再次被带到`List.razor`，这次员工列表将按预期显示。

## 显示用户名和注销按钮

一旦用户成功登录应用程序，其用户名将显示在所有 Razor 组件的底部，并附带注销按钮。这是在`MainLayout.razor`文件中完成的。清单 8-29 展示了如何实现。

```razor
@inherits LayoutComponentBase

Employee Manager

@Body

You are signed in as @context.User.Identity.Name
<a href="Security/SignOut">Sign Out</a>
```

*清单 8-29*

显示用户名和注销按钮

请注意放置在`MainLayout.razor`文件末尾的`<AuthorizeView>`组件。`<AuthorizeView>`组件能够根据用户是否被授权来显示用户界面。在这种情况下，`<Authorized>`部分包含一个用户界面标记，仅当用户被授权访问组件时才显示。

`<Authorized>`部分内的标记使用`context`变量显示用户的登录名。`context`变量是`AuthenticationState`类的一个对象。你可以使用`context`对象来访问用户信息。

然后，该标记渲染一个充当注销按钮的超链接。该链接指向你之前在 Security 文件夹中添加的`SignOut` Razor Page。

## 配置初始登录提示

从之前的讨论中，你知道当你在未登录系统的情况下访问 Razor 组件时，会看到一条“未授权”错误消息。你可以通过添加更友好的消息和登录页面链接来自定义此行为。

为此，请从项目根文件夹打开`App.razor`文件。此文件代表 Blazor 的 Router 组件。如果找不到与路由关联的组件或用户授权失败，`App.razor`文件允许你渲染自定义用户界面。按照清单 8-30 所示修改`App.razor`。

```razor
<p>You are not authorized to view this page.</p>
<p>To sign in click <a href="security/signin">here</a>.</p>

<p>Sorry, there's nothing at this address.</p>
```

*清单 8-30*

如果授权失败，渲染自定义用户界面

# 用户界面与授权配置

`App.razor` 文件包含 `<Router>` 组件。内部有两个部分，由 `<Found>` 和 `<NotFound>` 参数定义。
如果路由未与任何组件关联，则希望在浏览器中渲染的用户界面由 `<NotFound>` 参数控制。`<AuthorizeRouteView>` 组件及其 `<NotAuthorized>` 参数控制用户无权访问组件时显示的用户界面。`<NotAuthorized>` 部分的内容告知用户授权状态，并提供登录页面的链接。另请注意，`DefaultLayout` 和 `Layout` 值使用指定的布局渲染组件。

进行这些更改后，如果你运行应用程序，将显示如图 8-10 所示的用户界面。

![用户未授权界面](img/481875_1_En_8_Fig10_HTML.jpg)

*图 8-10 用户未授权时显示自定义用户界面*

现在你可以点击登录链接进入登录页面，并使用有效凭据登录以访问员工列表。

至此应用程序已完成。运行它，使用有效用户凭据登录，并确认 CRUD 操作是否正常工作。

## 使用基于策略的授权

到目前为止，本书使用了基于角色的授权，以确保只有属于 Manager 角色的用户才能访问 CRUD 页面。基于角色的授权在许多情况下效果很好。然而，有时你的授权需求会稍微复杂一些。

假设你在系统中定义了三个角色，例如 Manager、Operator 和 Administrator。随着应用程序的发展，你可能会发现很难将所有授权规则都适配到这三个预定义角色中。例如，你可能希望根据用户的角色以及一些附加条件来授权某些页面。在这种情况下，你不能简单地根据角色来授权用户。这时就可以使用 ASP.NET Core 的基于策略的授权。

基于策略的授权使用策略来授权用户。策略是一个或多个需求的集合。需求是一个实现了 `IAuthorizationRequirement` 接口的对象。有趣的是，ASP.NET Core 的基于角色的授权和基于声明的授权内部都使用了需求和预定义的策略。

### 定义授权策略

授权策略在 `ConfigureServices()` 中定义。清单 8-31 展示了一个名为 `MustBeManager` 的策略的定义。

```csharp
public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddIdentity()
            .AddEntityFrameworkStores();
    services.AddAuthorization(config =>
    {
        config.AddPolicy("MustBeManager",
            policy =>
            {
                policy.RequireRole("Manager");
            }
        );
    });
    ...
}
```

*清单 8-31 定义自定义策略*

请注意代码。`AddAuthorization()` 方法使用 `AddPolicy()` 方法定义了一个新策略。`AddPolicy()` 方法接受两个参数：策略名称和一组需求。就 Employee Manager 而言，需求是用户必须属于 Manager 角色。为了指定这个需求，代码使用了 `RequireRole()` 方法。你也可以使用 `RequireClaim()` 方法来指定声明作为需求，或者使用 `Requirements` 集合来添加自定义的 `IAuthorizationRequirement` 对象。

### 将策略应用于组件

现在你已经准备好了 `MustBeManager` 策略。下一步是在授权用户时指定此策略。这通过添加到各个组件中的 `[Authorize]` 属性来完成。清单 8-32 展示了 `List.razor` 组件中修改后的 `[Authorize]` 属性。

```razor
@page "/"
@page "/Employees/List"
@using Microsoft.AspNetCore.WebUtilities
@inject NavigationManager UriHelper
@inject IEmployeeRepository EmpRepository

@attribute [Authorize(Policy = "MustBeManager")]
```

*清单 8-32 将策略应用于 Razor 组件*

# 9. Azure SQL 数据库、Azure Cosmos DB 和 MongoDB

Blazor 是 ASP.NET Core 家族中相对较新的成员，它允许你开发在浏览器中运行的丰富客户端应用程序。更重要的是，你可以使用 C#、HTML 和 CSS 进行整个开发（服务器端和客户端）。

Blazor 提供了两种托管模型：客户端和服务器端。客户端托管模型使用 WebAssembly，而服务器端托管模型使用 SignalR 进行工作。本章使用 Blazor 的服务器端托管构建了 Employee Manager。你了解了 Blazor 的许多功能，例如生命周期方法、创建自定义 Razor 组件、使用内置组件、路由和依赖注入。在开发了 CRUD 组件之后，你还将 ASP.NET Core Identity 支持集成到了应用程序中。

到目前为止，本书使用了本地安装的 SQL Server 来满足数据存储需求。现代应用程序通常采用基于云的数据存储。此外，NoSQL 数据库也变得越来越普遍。为此，下一章将向你展示如何处理三种不同的数据存储：Azure SQL 数据库、Cosmos DB 和 MongoDB。

到目前为止，本书一直使用本地 SQL Server 实例来存放 Northwind 数据库。在本章中，你将使用 Azure SQL 数据库将 Northwind 数据库迁移到云端。然后，Employee Manager 应用程序将使用此数据库执行 CRUD 操作。虽然关系数据库通常用于存储应用程序数据，但非关系型和 NoSQL 数据库正变得越来越普遍。本章涵盖两种这样的数据存储：Cosmos DB 和 MongoDB。具体来说，本章将教你：

*   使用 Azure 门户创建 Azure SQL 数据库，并使用 SQL Server Management Studio 连接它
*   使用 `Microsoft.Data.SqlClient` 数据提供程序对 Azure SQL 数据库执行 CRUD 操作
*   了解什么是 NoSQL 数据库，以及 Cosmos DB 和 MongoDB 在其中的位置
*   使用 Microsoft Azure Cosmos DB 客户端库和适用于 Cosmos DB 的 EF Core 提供程序对 Cosmos DB 执行 CRUD 操作
*   使用 MongoDB .NET 驱动程序对 MongoDB 执行 CRUD 操作
*   在不使用 ASP.NET Core Identity 的情况下使用自定义 Cookie 身份验证

让我们从 Azure SQL 数据库开始本章的旅程。

## 创建 Azure SQL 数据库

传统上，你使用安装在本地开发环境中或已知网络内某处的 SQL Server。Azure 将 SQL Server 数据库迁移到云端。Azure SQL 数据库是一种关系数据库托管服务，提供与你一直在本地 SQL Server 中使用的相同功能集。使用 Azure SQL 数据库的一个优点是，你无需仅仅因为将数据迁移到云端而更改应用程序代码。它是相同的数据库引擎，但数据由 Azure 数据中心托管和管理。

由于这些 SQL 数据库由 Azure 托管和管理，你需要拥有一个 Azure 帐户才能创建和使用它们。因此，我建议你在继续学习以下各节讨论的示例之前，先获取一个 Azure 帐户。

这里，我假设你拥有一个 Azure 帐户，并且能够登录到你的帐户以创建 SQL 数据库。图 9-1 显示了成功登录后显示的 Azure 门户初始页面。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig1_HTML.jpg](img/481875_1_En_9_Fig1_HTML.jpg)

图 9-1 Azure 门户中的 SQL 数据库选项

如你所见，主页顶部和左侧都有一个 SQL 数据库选项。单击 SQL 数据库选项将带你进入另一个页面，如图 9-2 所示。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig2_HTML.jpg](img/481875_1_En_9_Fig2_HTML.jpg)

图 9-2 创建新的 SQL 数据库

在此屏幕上，点击顶部的“添加”按钮。这将打开另一个屏幕，你需要在其中填写一个包含各种设置的表单，以创建一个新的 SQL 数据库（图 9-3）。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig3_HTML.jpg](img/481875_1_En_9_Fig3_HTML.jpg)

图 9-3 指定新 SQL 数据库的设置

至少，你需要根据你的 Azure 账户设置指定以下配置：

*   订阅
*   资源组
*   数据库名称（此处为 Northwind）
*   服务器

请务必根据你的 Azure 账户设置指定这些详细信息。指定这些详细信息后，点击页面底部的“查看 + 创建”按钮，完成新数据库的创建过程。数据库创建成功后，你将看到一条成功通知。

现在，你可以在 SQL 数据库部分的主页上看到新创建的数据库。你可以通过点击“概览”选项（图 9-4）查看基本数据库设置。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig4_HTML.jpg](img/481875_1_En_9_Fig4_HTML.jpg)

图 9-4 数据库概览页面

你无需深入了解此页面的过多细节。对你来说重要的是右侧的“连接字符串”部分。点击“显示数据库连接字符串”链接，将跳转到另一个页面，你可以在该页面看到 ADO.NET 连接字符串。请将此连接字符串保存在方便的位置，因为在连接数据库时会用到它。

在完成本节之前，最后一步是配置服务器防火墙以允许你的客户端 IP 地址。为此，请转到 Northwind 数据库概览页面，并点击顶部的“设置服务器防火墙”选项（图 9-5）。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig5_HTML.jpg](img/481875_1_En_9_Fig5_HTML.jpg)

图 9-5 设置服务器防火墙

点击“添加客户端 IP”按钮，将客户端的 IP 添加到允许的 IP 地址列表中。
现在，你的数据库已准备好从 SQL Server Management Studio 进行访问。

## 使用 SQL Server Management Studio 连接到 Azure SQL 数据库

现在，让我们连接到刚刚在 Azure 中创建的 Northwind 数据库。打开 SQL Server Management Studio，并根据之前获取的连接字符串指定连接详细信息，例如服务器、用户名和密码。图 9-6 显示了成功连接后的空 Northwind 数据库。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig6_HTML.jpg](img/481875_1_En_9_Fig6_HTML.jpg)

图 9-6 SQL Server Management Studio 中的 Northwind 数据库

现在，你可以在 Northwind 数据库中创建 `Employees` 和 `Countries` 表（可以使用 `CREATE TABLE` 语句来完成）。你还可以在 `Employees` 和 `Countries` 表中添加一些示例数据。

> **注意**
> 你也可以借助 Northwind 数据库的 T-SQL 脚本（你在第 1 章从 GitHub 获取的脚本）向 `Employees` 表添加示例数据。

图 9-7 显示了对托管在 Azure 中的 Northwind 数据库执行查询并返回员工记录的过程。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig7_HTML.jpg](img/481875_1_En_9_Fig7_HTML.jpg)

图 9-7 从 Azure SQL 数据库中获取员工记录

## 使用 Azure SQL 数据库的员工管理器

在接下来的章节中，你将构建员工管理器应用程序（`EmployeeManager.AzureSql`），该应用程序对托管在 Azure 中的 Northwind 数据库执行 CRUD 操作。该应用程序将遵循与你之前开发的 MVC 版本相同的过程。但是，存在一些差异：

*   该应用程序使用 Northwind Azure SQL 数据库，而不是本地安装的 Northwind。
*   该应用程序使用 `Microsoft.Data.SqlClient` 对象模型来执行 CRUD 操作，而不是使用 EF Core。
*   数据访问代码封装在存储库中，`EmployeeManagerController` 调用这些存储库来完成任务。
*   ASP.NET Core Identity 表是在 Azure SQL 数据库中创建的。

由于你现在对该应用程序已经很熟悉，我将只关注 CRUD 操作。你可以从本书的源代码下载中获取此示例的完整代码。

> **注意**
> 此示例使用 `Microsoft.Data.SqlClient` 类来执行 CRUD 操作。虽然 Entity Framework Core 是在 ASP.NET Core 中访问数据的首选方式，但有时你可能希望对整体数据访问逻辑拥有更多控制权。例如，你可能希望快速将 ADO.NET 代码迁移到更新的框架，或者你可能希望直接使用查询和存储过程，而不是通过对象关系映射器。

### Employee 和 Country 模型类

为了使用此示例，你需要像之前一样的 `Employee` 和 `Country` 模型类。但是，由于在此示例中你没有使用 EF Core，因此这些模型类不是实体类。它们是带有验证特性的 POCO。回想一下，在构建 ASP.NET Core Web API 的客户端应用程序时，你开发了这样的模型类。你可以获取相同的类并将它们放在 `Models` 文件夹中，或者重新创建它们。如果你愿意，也可以从本书的代码下载中获取它们。由于这些类你已经熟悉，这里不再赘述。

### 创建 `EmployeeRepository` 和 `CountryRepository`

CRUD 操作封装在两个存储库中，即 `EmployeeRepository` 和 `CountryRepository`。这些存储库基于你在第 5 章中创建的相同接口（`IEmployeeRepository` 和 `ICountryRepository`），并位于 `Repositories` 文件夹中。因此，我不打算在此详细讨论这些接口。为了方便你快速参考，这些接口如清单 9-1 所示。

如你所见，`[Authorize]` 属性现在使用其 `Policy` 属性来指定授权策略（本例中为 `MustBeManager`）。用户只有满足指定策略设置的需求时，才能访问 `List.razor`。

> **注意**
> 你可以使用相同的技术在 MVC 和 Razor Pages 应用程序中使用基于策略的授权。对基于策略的授权的详细讨论超出了本书的范围。你可以在[`https://docs.microsoft.com/en-us/aspnet/core/security/authorization/policies`](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/policies) 阅读更多内容。

## 总结

Blazor 是 ASP.NET Core 家族中相对较新的成员，它允许你开发在浏览器中运行的丰富客户端应用程序。更重要的是，你可以使用 C#、HTML 和 CSS 进行整个开发（服务器端和客户端）。

Blazor 提供了两种托管模型：客户端和服务器端。客户端托管模型使用 WebAssembly，而服务器端托管模型使用 SignalR 进行工作。本章使用 Blazor 的服务器端托管构建了 Employee Manager。你了解了 Blazor 的许多功能，例如生命周期方法、创建自定义 Razor 组件、使用内置组件、路由和依赖注入。在开发了 CRUD 组件之后，你还将 ASP.NET Core Identity 支持集成到了应用程序中。

到目前为止，本书使用了本地安装的 SQL Server 来满足数据存储需求。现代应用程序通常采用基于云的数据存储。此外，NoSQL 数据库也变得越来越普遍。为此，下一章将向你展示如何处理三种不同的数据存储：Azure SQL 数据库、Cosmos DB 和 MongoDB。

```

# EmployeeRepository 实现

## 接口定义

清单 9-1 展示了 `IEmployeeRepository` 和 `ICountryRepository` 接口。

```csharp
public interface IEmployeeRepository
{
    List<Employee> SelectAll();
    Employee SelectByID(int id);
    void Insert(Employee emp);
    void Update(Employee emp);
    void Delete(int id);
}

public interface ICountryRepository
{
    List<Country> SelectAll();
}
```

现在，将 `EmployeeRepository` 类添加到 `Repositories` 文件夹中。清单 9-2 显示了此类的框架。

```csharp
public class EmployeeRepository : IEmployeeRepository
{
    private string connectionString;
    public EmployeeRepository(IConfiguration config)
    {
        this.connectionString = config.GetConnectionString("AppDb");
    }
    ...
}
```

如你所见，`EmployeeRepository` 构造函数接受一个 `IConfiguration` 对象。这是必需的，因为在执行 CRUD 操作时需要数据库连接字符串。连接字符串存储在一个成员变量中供以后使用。

## SelectAll() 方法

`EmployeeRepository` 的 `SelectAll()` 方法将所有 `Employee` 对象返回给调用者，如清单 9-3 所示。

```csharp
public List<Employee> SelectAll()
{
    using (SqlConnection cnn = new SqlConnection(connectionString))
    {
        SqlCommand cmd = new SqlCommand();
        cmd.Connection = cnn;
        cmd.CommandType = CommandType.Text;
        cmd.CommandText = "SELECT EmployeeID, FirstName, LastName, Title, BirthDate, HireDate, Country, Notes FROM Employees ORDER BY EmployeeID ASC";
        cnn.Open();
        SqlDataReader reader = cmd.ExecuteReader();
        List<Employee> employees = new List<Employee>();
        while (reader.Read())
        {
            Employee item = new Employee();
            item.EmployeeID = reader.GetInt32(0);
            item.FirstName = reader.GetString(1);
            item.LastName = reader.GetString(2);
            item.Title = reader.GetString(3);
            item.BirthDate = reader.GetDateTime(4);
            item.HireDate = reader.GetDateTime(5);
            item.Country = reader.GetString(6);
            if (!reader.IsDBNull(7))
            {
                item.Notes = reader.GetString(7);
            }
            employees.Add(item);
        }
        reader.Close();
        cnn.Close();
        return employees;
    }
}
```

代码首先创建一个新的 `SqlConnection` 对象。`SqlConnection` 类表示一个数据库连接，位于 `Microsoft.Data.SqlClient` 命名空间中。要访问此命名空间中的类，你需要为项目安装 NuGet 包 `Microsoft.Data.SqlClient`（如果安装了 `Microsoft.EntityFrameworkCore.SqlServer`，则此程序集也会被安装）。请注意，整个代码被放在 `using` 块内，以便在方法完成后释放 `SqlConnection` 对象。在 `using` 块内部，代码创建了一个新的 `SqlCommand` 对象。`SqlCommand` 对象表示你想要执行的数据库命令。随后配置了 `SqlCommand` 的三个属性。执行数据库命令需要一个打开的数据库连接。`Connection` 属性指向执行数据库命令时你想要使用的 `SqlCommand` 对象。`CommandType` 属性用于指定你想要执行的数据库命令类型，例如 SQL 语句（`Text`）或存储过程（`StoredProcedure`）。`CommandText` 属性指定要执行的数据库命令。在本例中，代码执行一条 `SELECT` 语句，从 `Employees` 表中获取所需数据。为了执行 `SELECT` 语句，需要使用 `SqlConnection` 的 `Open()` 方法建立数据库连接。查询通过 `SqlCommand` 对象的 `ExecuteReader()` 方法执行。`ExecuteReader()` 方法执行查询并以 `SqlDataReader` 对象的形式返回数据。`SqlDataReader` 对象是一个只读且只进的光标，代码使用 `Read()` 方法对其进行迭代。`Read()` 方法将当前记录指针前进到下一条记录，并允许你读取该记录。如果已到达记录末尾，`Read()` 返回 `false`。在 `while` 循环内部，代码使用 `GetInt32()`、`GetString()` 和 `GetDateTime()` 等方法读取各个列的值。这些方法接受列号（根据 `SELECT` 查询）来读取值。使用哪个可用的 `GetXXXXXXX()` 方法取决于列的数据类型。例如，`EmployeeID` 是一个整数值，因此代码使用了 `GetInt32()` 方法。类似地，`HireDate` 是一个 `DateTime` 值，因此使用了 `GetDateTime()`。从这些方法获取的列值被填充到一个 `Employee` 对象中，然后将该 `Employee` 对象添加到 `List` 中。`IsDBNull()` 方法接受一个列索引，如果指定列包含数据库 `NULL` 值，则返回 `true`。最后，使用 `Close()` 方法关闭数据读取器和数据库连接，并将 `Employee` 对象的 `List` 返回给调用者。

## SelectByID() 方法

`SelectByID()` 方法与 `SelectAll()` 类似，但只向调用者返回一个特定的 `Employee`。清单 9-4 展示了此方法。

```csharp
public Employee SelectByID(int id)
{
    using (SqlConnection cnn = new SqlConnection(connectionString))
    {
        SqlCommand cmd = new SqlCommand();
        cmd.Connection = cnn;
        cmd.CommandType = CommandType.Text;
        cmd.CommandText = "SELECT EmployeeID, FirstName, LastName, Title, BirthDate, HireDate, Country, Notes FROM Employees WHERE EmployeeID=@EmployeeID";
        SqlParameter p = new SqlParameter("@EmployeeID", id);
        cmd.Parameters.Add(p);
        cnn.Open();
        SqlDataReader reader = cmd.ExecuteReader();
        List<Employee> employees = new List<Employee>();
        while (reader.Read())
        {
            Employee item = new Employee();
            item.EmployeeID = reader.GetInt32(0);
            item.FirstName = reader.GetString(1);
            item.LastName = reader.GetString(2);
            item.Title = reader.GetString(3);
            item.BirthDate = reader.GetDateTime(4);
            item.HireDate = reader.GetDateTime(5);
            item.Country = reader.GetString(6);
        }
    }
}
```

if (!reader.IsDBNull(7))
{
    item.Notes = reader.GetString(7);
}
employees.Add(item);
}

reader.Close();
cnn.Close();
return employees.SingleOrDefault();
}
}

### 清单 9-4

`SelectByID()` 方法返回特定员工

```
```

`SelectByID()` 方法接受一个 `EmployeeID` 作为其参数。这次 `SELECT` 查询包含一个 `WHERE` 子句，只获取 `EmployeeID` 与提供的值匹配的员工。请注意，`EmployeeID` 由 `@EmployeeID` 参数表示。`@EmployeeID` 参数的值被封装在一个 `SqlParameter` 对象中，然后添加到 `SqlCommand` 对象的 `Parameters` 集合中。

## Insert() 方法

`Insert()` 方法向 Employees 表中插入一条新员工记录，如清单 9-5 所示。

```
public void Insert(Employee emp)
{
    using (SqlConnection cnn = new SqlConnection(connectionString))
    {
        SqlCommand cmd = new SqlCommand();
        cmd.Connection = cnn;
        cmd.CommandType = CommandType.Text;
        cmd.CommandText = "INSERT INTO Employees(FirstName, LastName, Title, BirthDate, HireDate, Country, Notes)  VALUES(@FirstName, @LastName, @Title, @BirthDate, @HireDate, @Country, @Notes)";

        SqlParameter[] p = new SqlParameter[7];
        p[0] = new SqlParameter("@FirstName", emp.FirstName);
        p[1] = new SqlParameter("@LastName", emp.LastName);
        p[2] = new SqlParameter("@Title", emp.Title);
        p[3] = new SqlParameter("@BirthDate", emp.BirthDate);
        p[4] = new SqlParameter("@HireDate", emp.HireDate);
        p[5] = new SqlParameter("@Country", emp.Country);
        p[6] = new SqlParameter("@Notes", emp.Notes ?? SqlString.Null);

        cmd.Parameters.AddRange(p);

        cnn.Open();
        int i = cmd.ExecuteNonQuery();
        cnn.Close();
    }
}
```

### 清单 9-5

`Insert()` 方法插入一条新员工记录

`Insert()` 方法接受一个 `Employee` 对象，该对象表示要添加到数据库的新员工。这次 `CommandText` 指定了一条 `INSERT` 查询，其中包含多个参数，例如 `@FirstName` 和 `@Notes`。为了提供这些参数值，声明了一个 `SqlParameter` 数组（七个数组元素），所有参数值都被封装在 `SqlParameter` 对象中。使用 `AddRange()` 方法将 `SqlParameter` 数组添加到 `SqlCommand` 的 `Parameters` 集合中。为了执行 `INSERT` 语句，代码使用了 `SqlCommand` 对象的 `ExecuteNonQuery()` 方法。`ExecuteNonQuery()` 方法执行一个操作查询，并返回受该查询影响的记录数。在本例中，由于插入了一条记录，它将返回 1（如果成功）。虽然这里没有使用 `i` 的值，但如果需要，你可以将其用于进一步处理。

## Update() 方法

`Update()` 方法与前面讨论的 `Insert()` 方法非常相似。但它执行的是 `UPDATE` 语句，如清单 9-6 所示。

```
public void Update(Employee emp)
{
    using (SqlConnection cnn = new SqlConnection(connectionString))
    {
        SqlCommand cmd = new SqlCommand();
        cmd.Connection = cnn;
        cmd.CommandType = CommandType.Text;
        cmd.CommandText = "UPDATE Employees SET FirstName=@FirstName, LastName=@LastName, Title=@Title, BirthDate=@BirthDate, HireDate=@HireDate, Country=@Country, Notes=@Notes WHERE EmployeeID=@EmployeeID";

        SqlParameter[] p = new SqlParameter[8];
        p[0] = new SqlParameter("@FirstName", emp.FirstName);
        p[1] = new SqlParameter("@LastName", emp.LastName);
        p[2] = new SqlParameter("@Title", emp.Title);
        p[3] = new SqlParameter("@BirthDate", emp.BirthDate);
        p[4] = new SqlParameter("@HireDate", emp.HireDate);
        p[5] = new SqlParameter("@Country", emp.Country);
        p[6] = new SqlParameter("@Notes", emp.Notes ?? SqlString.Null);
        p[7] = new SqlParameter("@EmployeeID", emp.EmployeeID);

        cmd.Parameters.AddRange(p);

        cnn.Open();
        int i = cmd.ExecuteNonQuery();
        cnn.Close();
    }
}
```

### 清单 9-6

`Update()` 方法更新一名员工

`Update()` 方法接受一个需要更新到数据库中的现有 `Employee` 对象。在方法内部，构建了一条 `UPDATE` 语句，并通过 `ExecuteNonQuery()` 方法执行。

## Delete() 方法

`Delete()` 方法从数据库中删除一名现有员工，如清单 9-7 所示。

```
public void Delete(int id)
{
    using (SqlConnection cnn = new SqlConnection(connectionString))
    {
        SqlCommand cmd = new SqlCommand();
        cmd.Connection = cnn;
        cmd.CommandType = CommandType.Text;
        cmd.CommandText = "DELETE FROM Employees WHERE EmployeeID=@EmployeeID";

        SqlParameter p = new SqlParameter("@EmployeeID", id);
        cmd.Parameters.Add(p);

        cnn.Open();
        int i = cmd.ExecuteNonQuery();
        cnn.Close();
    }
}
```

### 清单 9-7

`Delete()` 方法删除一名员工

`Delete()` 方法接受一个现有的 `EmployeeID`，并从 Employees 表中删除该记录。这次它通过 `ExecuteNonQuery()` 方法执行了一条 `DELETE` 语句。

**注意**
`CountryRepository` 包含一个单一方法——`SelectAll()`——它向调用者返回所有国家，你应该对此很熟悉。为简洁起见，此处不讨论 `CountryRepository`。你可以从本书的代码下载中获取它。

仓库准备就绪后，你需要在 `ConfigureServices()` 方法中将它们注册到 DI 容器中。清单 9-8 展示了如何完成此操作。

```
public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddScoped<IEmployeeRepository, EmployeeRepository>();
}
```

# 在 ASP.NET Core 中注册和使用 Repository

## 注册 Repository

在 `Startup.cs`（或 `Program.cs`）的 `ConfigureServices` 方法中，使用 `AddScoped()` 方法注册仓库服务。

```csharp
services.AddScoped<ICountryRepository, CountryRepository>();

...
}
```

> 清单 9-8：使用 `AddScoped()` 注册仓库

这段代码你应该很熟悉，因为你之前已经使用过 `AddScoped()` 方法。

### EmployeeManagerController 类

现在 `EmployeeRepository` 和 `CountryRepository` 已经就绪，你可以在 `EmployeeManagerController` 中使用它们了。因此，在 `Controllers` 文件夹中添加 `EmployeeManagerController`，并将两个仓库注入到其构造函数中（清单 9-9）。

```csharp
public class EmployeeManagerController : Controller
{
    private IEmployeeRepository employeeRepository;
    private ICountryRepository countryRepository;

    public EmployeeManagerController(IEmployeeRepository empRepository, ICountryRepository ctryRepository)
    {
        this.employeeRepository = empRepository;
        this.countryRepository = ctryRepository;
    }

    ...
}
```

> 清单 9-9：将仓库注入到 `EmployeeManagerController` 中

如你所见，`EmployeeRepository` 和 `CountryRepository` 的实例被注入到构造函数中。`employeeRepository` 和 `countryRepository` 成员被 `EmployeeManagerController` 的其他操作使用，以完成其工作。例如，下面将讨论 `EmployeeManagerController` 的 `Update()` 操作。

### Update() 操作

处理初始 GET 请求的 `Update()` 操作如清单 9-10 所示。

```csharp
public IActionResult Update(int id)
{
    FillCountries();
    Employee model = employeeRepository.SelectByID(id);
    return View(model);
}
```

> 清单 9-10：处理 GET 请求的 `Update()` 操作

`Update()` 操作通过传递一个 `EmployeeID` 来调用 `EmployeeRepository` 的 `SelectByID()` 方法。返回的 `Employee` 对象被传递给 Update 视图。

在“更新现有员工”页面上点击“保存”按钮后，表单会被提交到 `Update()` 的 POST 版本。如清单 9-11 所示。

```csharp
[HttpPost]
public IActionResult Update(Employee model)
{
    FillCountries();
    if(ModelState.IsValid)
    {
        employeeRepository.Update(model);
        ViewBag.Message = "员工更新成功";
    }
    return View(model);
}
```

> 清单 9-11：使用 `Update()` 保存修改

`Update()` 操作通过传递一个 `Employee` 对象来调用 `EmployeeRepository` 的 `Update()` 方法。然后向用户显示一条成功消息。

你可以完成 `EmployeeManagerController` 的其他操作，并自行添加视图，或者从本书的源代码中获取它们。

### 注意

添加对 ASP.NET Core Identity 支持的过程与之前完全相同，因此此处不再讨论。但请记住，这次 Northwind 数据库托管在 Azure 中。因此，`AspNetUsers` 和 `AspNetRoles` 等表也会在 Azure SQL 数据库中创建。本书的源代码包含完整的 Employee Manager 应用程序。

## 数据库连接字符串

在本章前面，你创建了一个新的 Azure SQL 数据库。当时我要求你从 Azure 门户获取 ADO.NET 数据库连接字符串（如果之前没有获取，现在就去获取）。现在是时候使用该连接字符串了。打开 `appsettings.json` 文件，并将 `AppDb` 键替换为你的连接字符串。以下示例连接字符串展示了修改后 `AppDb` 应如何呈现：

```json
"ConnectionStrings": {
    "AppDb": "Server=你的服务器地址;
    Initial Catalog=Northwind;
    Persist Security Info=False;
    User ID=你的用户 ID;
    Password=你的密码;
    MultipleActiveResultSets=False;
    Encrypt=True;
    TrustServerCertificate=False;
    Connection Timeout=30;"
}
```

只需将用户 ID、密码和其他详细信息的占位符替换为你的实际值，就可以运行 Employee Manager 应用程序了。

## NoSQL 数据库概述

到目前为止，本书一直使用 Microsoft SQL Server 数据库来存储数据。SQL Server 是一个关系型数据库管理系统（RDBMS）。任何 RDBMS（如 SQL Server）都将数据存储在表中。表有行，行有列。在存储任何数据之前，你需要预先决定表的结构（通常称为模式）。如果表模式发生任何更改，它将影响存储在该表中的所有行。
为了查询存储在 RDBMS 中的数据并对其进行操作，你通常使用结构化查询语言（SQL）。在对 RDBMS 执行 CRUD 操作时，诸如 SELECT、INSERT、UPDATE 和 DELETE 等 SQL 语句非常常用。
在现代计算中，新一代数据库正变得越来越普遍和流行。它们被称为 NoSQL 数据库。NoSQL 数据库不将数据存储在基于严格模式的表、行和列中。相反，它们以非关系方式存储数据，例如文档和键值对。由于存储模型的这种转变，NoSQL 数据库不使用 SQL 来查询和操作数据。它们通常使用面向对象的 API 来访问数据存储。

虽然对 NoSQL 数据库的详细讨论超出了本书的范围，但以下特性值得注意：

*   NoSQL 数据库以不同的方式存储数据。一些常见的方式包括文档存储、键值对和图存储。

*   将数据存储为文档的 NoSQL 数据库通常被称为文档数据库。MongoDB、CouchDB、RavenDB 和 Cosmos DB 都是文档数据库的示例。

*   文档数据库通常以 JSON 格式存储文档。

*   NoSQL 数据库使用动态模式。这意味着你无需预先定义存储模式。结构不同的数据片段可以存储在一起。例如，你可以将两个结构不同的 JSON 文档存储在一起。

*   为了执行 CRUD（及其他数据访问）操作，NoSQL 数据库提供了特定于数据库的面向对象 API。例如，MongoDB 和 Cosmos DB 都提供了各自的数据访问 API。

*   NoSQL 数据库易于水平扩展。例如，要增加数据库的容量，你只需添加更多服务器。数据库数据随后可以分布到这些新增的服务器上。

现在你对 NoSQL 数据库有了一些了解，接下来让我们快速认识一下本章将要使用的文档数据库：Cosmos DB 和 MongoDB。

### Cosmos DB

Cosmos DB 是一项基于 Azure 的数据库服务。这意味着你的 Cosmos DB 数据库托管在 Azure 中，并且你的数据库可以享受云环境的所有优势。Cosmos DB 的一个有趣特性是它可以使用一个后端支持多种数据模型。例如，Cosmos DB 可用于存储文档、键值对和图模型。
Cosmos DB 通常被归类为 NoSQL 数据库，因为你无需定义任何模式即可存储数据。然而，它附带了一种面向 JSON 的查询语言，该语言类似于 SQL。更重要的是，Cosmos DB 为各种流行的 NoSQL API 提供了原生支持，包括 MongoDB、Cassandra 和 Gremlin。
访问 Cosmos DB 数据库中的数据有两种选择。你可以使用通过客户端库公开的 Cosmos DB SQL API – `Microsoft.Azure.DocumentDB.Core`。
该客户端库以 NuGet 包的形式提供，使 ASP.NET Core 应用程序能够通过 SQL API（也称为 DocumentDB）连接到 Azure Cosmos DB。
微软还为 Cosmos DB 开发了一个 Entity Framework Core 提供程序，可通过 `Microsoft.EntityFrameworkCore.Cosmos` NuGet 包获得。如果你使用此提供程序，开发过程将与 EF Core 非常相似。这意味着你需要创建一个自定义的 `DbContext` 和映射到 JSON 文档的实体类。可以使用 `Add()`、`Remove()` 和 `SaveChanges()` 等方法执行 CRUD 操作。

注意：在 Cosmos DB 之前，微软提供了 DocumentDB 作为 NoSQL 文档数据库。Cosmos DB 发布后，DocumentDB 成为 Cosmos DB 的一部分。DocumentDB 在描述数据时使用集合和文档等术语。另一方面，Cosmos DB 使用容器和项目这两个术语来表示相同的内容。在使用各自的数据访问技术时，我将使用相同的术语。

### MongoDB

MongoDB 是一个流行的 NoSQL 数据库引擎，它将数据存储为文档。文档以类似 JSON 的格式存储。MongoDB 被设计为分布式数据库，旨在实现高可用性和水平扩展。你可以下载并安装 MongoDB 服务器到你的机器上，以便使用本章讨论的示例。MongoDB 为 .NET 提供了一个驱动程序，允许你执行数据访问和操作。该驱动程序以 NuGet 包的形式提供 – `MongoDB.Driver`。

注意：对 Cosmos DB 和 MongoDB 的详细讨论超出了本书的范围。你可以分别在其官方文档 `https://docs.microsoft.com/en-us/azure/cosmos-db` 和 `www.mongodb.com` 上阅读。本章的其余部分假设你可以访问 Azure Cosmos DB，并且已在计算机上安装了 MongoDB。

### 创建 Cosmos DB 账户

在本节中，你将创建一个新的 Cosmos DB 账户，该账户可用于创建 Employee Manager 应用程序所需的 Northwind 数据库。

为了创建 Cosmos DB 账户，你需要像之前一样登录 Azure 门户。不过，这次你需要选择 Azure Cosmos DB 选项，如图 9-8 所示。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig8_HTML.jpg](img/481875_1_En_9_Fig8_HTML.jpg)

图 9-8：创建和管理 Cosmos DB 账户的选项

然后点击“添加”按钮创建一个新的 Azure Cosmos DB 账户。账户创建界面如图 9-9 所示。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig9_HTML.jpg](img/481875_1_En_9_Fig9_HTML.jpg)

图 9-9：创建新的 Cosmos DB 账户

在此界面上，选择（或创建）一个资源组，并输入你选择的账户名称。你可以将其他设置保留为默认值。点击“查看 + 创建”按钮完成账户创建过程。

一旦 Cosmos DB 账户准备就绪，导航到该账户并点击“密钥”选项以显示密钥和连接字符串，如图 9-10 所示。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig10_HTML.jpg](img/481875_1_En_9_Fig10_HTML.jpg)

图 9-10：获取 Cosmos DB 账户密钥和连接字符串

请将你的密钥和连接字符串放在手边，因为在开发 Employee Manager 应用程序时会用到它们。

## 使用 Cosmos DB 的 Employee Manager

在接下来的章节中，你将使用 Cosmos DB 开发 Employee Manager。尽管整体开发过程保持不变，但仍存在一些差异：

*   员工数据现在驻留在一个名为 Northwind 的 Cosmos DB 数据库中。

*   该应用程序使用自定义的 Cookie 身份验证，而不使用 ASP.NET Core Identity。用户名、密码和角色等用户详细信息也存储在 Cosmos DB 数据库中。

*   Cosmos DB 数据库包含集合和文档。打个比方，你可以将文档视为一条记录，将集合视为一组文档。数据库、集合和文档是从 Employee Manager 应用程序内部以编程方式创建的。

*   Cosmos DB 以 JSON 文档形式存储数据。每个文档都有一个唯一的字符串 ID。因此，Employee 文档将有一个名为 `DocumentID` 的额外属性（这是对 `EmployeeID` 整数属性的补充），用于存储字符串 GUID。

*   由于上述更改，插入和更新页面将在可编辑的文本框中显示 `EmployeeID`。你本可以完全避免使用 `EmployeeID`，因为 `DocumentID` 扮演了主键的角色，但为了与 Employee Manager 的其他版本保持一致，你仍将其作为 JSON 文档的一部分。

*   该应用程序使用 `Microsoft.Azure.DocumentDB.Core` 客户端库来执行 CRUD 操作等。

既然你已经了解了 Employee Manager 开发过程中的差异，让我们开始创建一个基于空项目模板的新 ASP.NET Core Web 应用程序，命名为 EmployeeManager.CosmosDB。由于你现在对整个开发过程已经相当熟悉，以下章节仅讨论前面概述的差异。

### Cosmos DB 连接详情

Employee Manager 需要 Cosmos DB 账户连接详情来执行 CRUD 操作。因此，将它们存储在 `appsettings.json` 文件中。清单 9-12 显示了一个名为 `CosmosDBSettings` 的配置节，该节将放入 `appsettings.json` 中。

# Cosmos DB 设置与模型类

## Cosmos DB 设置

列表 9-12 展示了 Cosmos DB 帐户的连接详细信息。
```json
"CosmosDBSettings": {
    "Uri": "your_uri_here",
    "PrimaryKey": "your_primary_key_here",
    "DatabaseName": "Northwind",
    "EmployeeCollectionName": "Employees",
    "CountryCollectionName": "Countries",
    "UserCollectionName": "Users"
}
```

`Uri` 键指定了 Cosmos DB 帐户终结点 URI。你可以从 Azure 门户获取此 URI（请参阅前面的讨论）。`PrimaryKey` 键指定了从 Azure 门户获取的主密钥。`DatabaseName` 键指定了 Employee Manager 应用程序所使用的数据库名称。请注意，Northwind 数据库尚未在 Cosmos DB 帐户中创建。你将在后续章节中以编程方式创建它。为了避免对数据库名称进行硬编码，你将其保存在配置文件中。万一你想为了测试而使用其他名称，只需在此处更改即可。

Cosmos DB 将数据存储在集合中。集合存储 JSON 文档。此处，你使用 `EmployeeCollectionName`、`CountryCollectionName` 和 `UserCollectionName` 键指定了三个集合名称。请注意，由于此示例使用自定义 Cookie 身份验证而非 ASP.NET Core 标识，因此你需要将用户详细信息存储在某处。该示例倾向于将它们存储在 `Users` 集合中。为简单起见，用户名、密码和角色等用户详细信息以纯 JSON 文档形式存储。然而，在更实际的情况下，你应该考虑使用强加密技术来保护用户数据。你甚至可能更愿意将用户详细信息存储在其他数据存储中。数据加密和安全技术超出了本书的讨论范围。

## Microsoft.Azure.DocumentDB.Core 客户端库

如前所述，Cosmos DB 是一个多模型数据库。它允许你使用多种 API 存储和检索数据。Cosmos DB 的数据访问模型之一是称为 SQL API 的 SQL 方言。`Microsoft.Azure.DocumentDB.Core` 客户端库是围绕 SQL API 构建的，这正是你将在本示例中使用的库。`Microsoft.Azure.DocumentDB.Core` 库允许你的应用程序将数据作为 C# 对象（例如 Employee 或 Country）进行处理，并处理所有必要的后台处理，包括将数据序列化和反序列化为 JSON 格式。`Microsoft.Azure.DocumentDB.Core` 客户端库以 NuGet 包的形式提供，你需要将其添加到项目中。

## Employee 和 Country 模型类

### Employee 模型

`Employee` 模型类是一个 POCO，其形式如列表 9-13 所示。
```csharp
public class Employee
{
    [JsonProperty(PropertyName = "id")]
    public Guid DocumentID { get; set; }

    [Required]
    [Display(Name ="Employee ID")]
    [JsonProperty(PropertyName ="employeeID")]
    public int EmployeeID { get; set; }

    [Required]
    [StringLength(10)]
    [Display(Name = "First Name")]
    [JsonProperty(PropertyName = "firstName")]
    public string FirstName { get; set; }

    [Required]
    [StringLength(20)]
    [Display(Name = "Last Name")]
    [JsonProperty(PropertyName = "lastName")]
    public string LastName { get; set; }

    [Required]
    [StringLength(30)]
    [Display(Name = "Title")]
    [JsonProperty(PropertyName = "title")]
    public string Title { get; set; }

    [Required]
    [Display(Name = "Birth Date")]
    [JsonProperty(PropertyName = "birthDate")]
    public DateTime BirthDate { get; set; }

    [Required]
    [Display(Name = "Hire Date")]
    [JsonProperty(PropertyName = "hireDate")]
    public DateTime HireDate { get; set; }

    [Required]
    [StringLength(15)]
    [Display(Name = "Country")]
    [JsonProperty(PropertyName = "country")]
    public string Country { get; set; }

    [StringLength(500)]
    [Display(Name = "Notes")]
    [JsonProperty(PropertyName = "notes")]
    public string Notes { get; set; }
}
```
列表 9-13: Employee 类被序列化为 JSON 文档

如你所见，`Employee` 类拥有所有属性，例如 `EmployeeID`、`FirstName`、`LastName`、`Title`、`BirthDate`、`HireDate`、`Country` 和 `Notes`。此外，它还具有 `DocumentID` 属性，该属性以 `Guid` 形式表示 JSON 文档的唯一标识符。`Employee` 属性使用了 `[JsonProperty]` 特性进行修饰。`[JsonProperty]` 特性来自 `Newtonsoft.Json` 命名空间，表示在 JSON 序列化期间将包含底层属性。`[JsonProperty]` 的 `PropertyName` 属性指定了底层属性的 JSON 属性名称。例如，`EmployeeID` 属性将表示为 `employeeID`。请注意，`DocumentID` 属性的 `PropertyName` 是 `id`，因为它将充当 JSON 文档的唯一标识符。

### Country 模型

`Country` 类的创建方式类似，如列表 9-14 所示。
```csharp
public class Country
{
    [JsonProperty(PropertyName = "id")]
    public Guid  DocumentID { get; set; }

    [JsonProperty(PropertyName = "countryID")]
    public int CountryID { get; set; }

    [JsonProperty(PropertyName = "name")]
    public string Name { get; set; }
}
```
列表 9-14: 带有 `[JsonProperty]` 特性的 `Country` 类

## 创建 EmployeeManagerController

现在 `Employee` 和 `Country` 模型类已准备就绪，让我们继续创建 `EmployeeManagerController`。与之前一样，`EmployeeManagerController` 将包含用于执行 CRUD 操作的操作方法。

> **注意**
> 在接下来的示例中，你将数据访问代码直接写在控制器中。这样做是为了简单起见，并保持对数据访问逻辑的关注。然而，一旦你熟悉了 NoSQL 数据库的操作，应考虑将数据访问代码迁移到存储库中。

`EmployeeManagerController` 类声明了一组代码其他部分所需的变量。这些变量如列表 9-15 所示。
```csharp
public class EmployeeManagerController : Controller
{
    private DocumentClient client;
    private Uri employeeCollectionUri;
    private Uri countryCollectionUri;
    private string databaseName;
    private string employeeCollectionName;
    private string countryCollectionName;
    // ...
}
```
列表 9-15: 存储 Cosmos DB 帐户详细信息的变量

## 显示员工列表

`List()` 操作从 Northwind 数据库中获取员工，如代码清单 9-17 所示。

### 代码清单 9-17

从数据库中获取员工文档

```csharp
public IActionResult List()
{
    var model = client.CreateDocumentQuery
    (employeeCollectionUri)
    .OrderBy(e=>e.EmployeeID).ToList();
    return View(model);
}
```

为了从数据库中检索员工，代码使用了 `DocumentClient` 对象的 `CreateDocumentQuery<T>()` 方法。该调用指定 JSON 数据将映射到 `Employee` 类型，并接受一个集合 URI。`CreateDocumentQuery()` 方法返回 `IOrderedQueryable`。代码根据员工的 `EmployeeID` 进行排序，并使用 `ToList()` 方法将数据具体化为 `List<Employee>`。然后将 `List<Employee>` 传递给 `List` 视图。

以表格形式显示员工的 `List` 视图与 MVC 版本的 `Employee Manager` 非常相似，不同之处在于“更新”和“删除”链接使用 `DocumentID` 来唯一标识员工。这些链接如代码清单 9-18 所示。

### 代码清单 9-18

使用 `DocumentID` 渲染“更新”和“删除”链接

```html
...
<a asp-action="Update" asp-route-id="@item.DocumentID">更新</a>
<a asp-action="Delete" asp-route-id="@item.DocumentID">删除</a>
...
```

如您所见，`asp-route-id` 属性使用 `DocumentID` 而不是 `EmployeeID`。`List` 视图的其余部分与您已知的非常相似，因此此处不再讨论。您可以从本书的代码下载中获取 `List.cshtml` 的完整代码。

## 插入新员工

呈现空白“插入新员工”页面的 `Insert()` 操作如代码清单 9-19 所示。

### 代码清单 9-19

`Insert()` 呈现“插入新员工”视图

```csharp
public IActionResult Insert()
{
    FillCountries();
    return View();
}
```

`Insert()` 操作调用 `FillCountries()` 来填充国家/地区下拉列表，这将在后面的章节中讨论。当您单击“插入新员工”页面上的“保存”按钮时，将调用代码清单 9-20 中所示的 `Insert()` 操作。

### 代码清单 9-20

```csharp
public async Task<IActionResult> Insert(Employee emp)
{
    FillCountries();
    if (ModelState.IsValid)
    {
```

## 更新现有员工

当你从员工列表页面单击“更新”链接时，将显示“更新现有员工”页面，其中预填充了员工详细信息到各个数据输入字段。执行此操作的`Update()`操作如代码清单9-21所示。

```csharp
public IActionResult Update(string id)
{
    FillCountries();
    Guid docId = new Guid(id);
    Employee emp = client.CreateDocumentQuery<Employee>(employeeCollectionUri).Where(e => e.DocumentID == id).AsEnumerable().SingleOrDefault();
    return View(emp);
}
```

代码清单 9-21
Update() 操作获取要更新的现有员工

`Update()`操作接收一个`DocumentID`作为其参数。请注意以粗体标记的代码。该代码将`id`转换为`Guid`，因为`DocumentID`是一个GUID。然后，代码使用`DocumentClient`的`CreateDocumentQuery()`方法，仅获取其`DocumentID`与指定`docId`匹配的`Employee`文档。随后，该`Employee`对象被传递给Update视图。

当你点击“更新现有员工”页面的“保存”按钮时，会调用`Update()`操作（POST），如清单9-22所示。

```csharp
public async Task Update(Employee emp)
{
    FillCountries();
    if (ModelState.IsValid)
    {
        await client.ReplaceDocumentAsync(UriFactory.CreateDocumentUri(databaseName, employeeCollectionName, emp.DocumentID.ToString()), emp);
        ViewBag.Message = "Employee updated successfully!";
    }
    return View(emp);
}
```

清单 9-22
Update() 将更改保存到数据库

代码使用`DocumentClient`的`ReplaceDocumentAsync()`方法，用新文档替换现有的Employee文档。现有的Employee文档由`DocumentID`标识。`ReplaceDocumentAsync()`的第一个参数会形成指向该特定文档的Uri。`ReplaceDocumentAsync()`的第二个参数传递修改后的`Employee`文档。
Update视图与你之前开发的视图非常相似，因此此处不再讨论。你也可以从本章的代码下载中获取它。

## 删除现有员工

当你在员工列表页面上点击某个员工的“删除”链接时，会显示一个确认页面。负责显示确认页面的操作如清单9-23所示。

```csharp
[ActionName("Delete")]
public IActionResult ConfirmDelete(string id)
{
    Guid docId = new Guid(id);
    Employee emp = client.CreateDocumentQuery(employeeCollectionUri).Where(e => e.DocumentID == docId).AsEnumerable().SingleOrDefault();
    return View(emp);
}
```

清单 9-23
显示删除确认页面

此代码与第一个`Update()`操作相同，因此不再赘述。

点击确认页面上的“删除”按钮后，将调用清单9-24中所示的`Delete()`操作。

```csharp
public async Task Delete(string documentID)
{
    await client.DeleteDocumentAsync(UriFactory.CreateDocumentUri(databaseName, employeeCollectionName, documentID));
    TempData["Message"] = "Employee deleted successfully!";
    return RedirectToAction("List");
}
```

清单 9-24
删除 Employee 文档

`Delete()`操作接受要删除的`Employee`文档的`DocumentID`。在内部，代码调用`DocumentClient`对象的`DeleteDocumentAsync()`方法来删除指定的文档。`DeleteDocumentAsync()`方法接受一个指向要删除的Employee文档的`Uri`。该`Uri`基于`databaseName`、`employeeCollectionName`和`documentID`形成。
为简洁起见，此处不讨论Delete视图。它与你之前开发的视图非常相似，你可以从本章的代码下载中获取它。

## FillCountries() 辅助方法

前面讨论的`Insert()`和`Update()`操作使用了一个辅助方法——`FillCountries()`。`FillCountries()`方法创建一个要在国家/地区下拉列表中显示的国家/地区列表。`FillCountries()`方法如清单9-25所示。

```csharp
public void FillCountries()
{
    if (client.CreateDocumentQuery(countryCollectionUri).Count() == 0)
    {
        Country usa = new Country() { DocumentID = Guid.NewGuid(), CountryID = 1, Name = "USA" };
        Country uk = new Country() { DocumentID = Guid.NewGuid(), CountryID = 2, Name = "UK" };
        client.CreateDocumentAsync(countryCollectionUri, usa).Wait();
        client.CreateDocumentAsync(countryCollectionUri, uk).Wait();
    }
}
```


## FillCountries() 方法

var ctry = client.CreateDocumentQuery(countryCollectionUri).ToList();

List countries = (from c in ctry select new SelectListItem() { Text = c.Name, Value = c.Name }).ToList();

ViewBag.Countries = countries;

```

代码首先检查 `Countries` 集合是否包含任何文档。这是通过 `CreateDocumentQuery()` 方法返回的 `IOrderedQueryable` 上的 `Count()` 方法完成的。
最初，`Countries` 集合中不会有任何国家/地区，因此 `Count()` 将返回 0。如果是这样，代码会使用 `CreateDocumentAsync()` 方法向 `Countries` 集合添加几个 `Country` 文档。
接下来，代码使用 `CreateDocumentQuery()` 方法从数据库中获取所有 `Country` 文档，并形成一个 `List<SelectListItem>`。然后将该列表存储在 `ViewBag.Countries` 属性中。
至此，你的应用程序可以执行 CRUD 操作。我建议你暂停一下，测试到目前为止添加的所有功能。一旦确认 CRUD 操作按预期工作，你就可以按照以下各节所述，为应用程序添加身份验证和授权功能。

## 数据资源管理器

Azure 门户还允许你使用数据资源管理器（可从 Cosmos DB 数据库管理页面访问）查看和操作 Cosmos DB 数据库。图 9-11 显示了包含一个示例 Employee 文档的数据资源管理器。

![数据资源管理器显示新添加的员工](img/481875_1_En_9_Fig11_HTML.jpg)

请注意，除了 `Employee` 类中可用的文档属性外，Cosmos DB 还自动添加了一些其他属性（如 `_rid` 和 `_self`）供其使用。另请注意，JSON 属性名称与 `[JsonProperty]` 属性中指定的名称一致。

## 添加对身份验证和授权的支持

在 Employee Manager 的 MVC 版本中，你使用了 ASP.NET Core Identity 来实现身份验证和授权。那时，用户名、密码和角色等用户详细信息存储在 SQL Server 数据库中。在此示例中，你使用 Cosmos DB 来存储这些详细信息。你使用自定义 Cookie 身份验证，而不是使用 ASP.NET Core Identity（默认情况下需要在 SQL Server 数据库中创建某些表）。
自定义 Cookie 身份验证和授权遵循与 ASP.NET Core Identity 相同的整体流程。但是，你需要设计自己的用户和角色管理机制。

要启用自定义 Cookie 身份验证，你需要在 `ConfigureServices()` 中添加清单 9-26 中提到的配置。

```

public void ConfigureServices(IServiceCollection services)

{

...

...

services.AddAuthentication

(CookieAuthenticationDefaults.AuthenticationScheme)

.AddCookie(o =>

{

o.LoginPath = "/Security/SignIn";

o.AccessDeniedPath = "/Security/AccessDenied";

});

}

```

请注意，代码使用 `AddAuthentication()` 方法来注册与自定义 Cookie 身份验证相关的服务。`CookieAuthenticationDefaults`（`Microsoft.AspNetCore.Authentication.Cookies` 命名空间）的 `AuthenticationScheme` 属性传递了身份验证方案的默认名称（Cookies）。`AddCookie()` 配置了要颁发的身份验证 Cookie。
`Configure()` 方法看起来与之前的示例相同，因此此处不再讨论。

## 存储用户详细信息

在使用 ASP.NET Core Identity 时，用户、角色以及用户-角色映射等详细信息会存储在 SQL Server 表中。由于本示例未使用 ASP.NET Core Identity，而是采用 Cosmos DB 数据库来存储用户详细信息，因此你需要决定如何存储这些信息。
你本可以使用三个 Cosmos DB 集合（例如 Users、Roles 和 UserRoles）来分别持久化相应的数据。然而，为简单起见，本示例仅使用一个集合——`Users`——来存储用户的 `UserName`、`Password`、`Email`、`FullName`、`BirthDate` 和 `Role` 等详细信息。
尽管 Employee Manager 使用了基于角色的安全性，但涉及的角色并不多。因此，这种简单的文档结构足以满足需求。但在更实际的场景中，你需要考虑更复杂且更精细的配置。

为了表示持久化到 `Users` 集合中的 JSON 文档，你需要一个包含前述所有属性的类。清单 9-27 展示了封装所有这些详细信息的 `AppUser` 类。

```

public class AppUser

{

[JsonProperty(PropertyName = "id")]

public Guid DocumentID { get; set; }

[JsonProperty(PropertyName = "userName")]

public string UserName { get; set; }

[JsonProperty(PropertyName = "password")]

public string Password { get; set; }

[JsonProperty(PropertyName = "email")]

public string Email { get; set; }

[JsonProperty(PropertyName = "fullName")]

public string FullName { get; set; }

[JsonProperty(PropertyName = "birthDate")]

public DateTime BirthDate { get; set; }

[JsonProperty(PropertyName = "role")]

public string Role { get; set; }

}

```

`AppUser` 类包含多个属性，即 `DocumentID`、`UserName`、`Password`、`Email`、`FullName`、`BirthDate` 和 `Role`。这些属性都使用了 `[JsonProperty]` 特性进行修饰。

一旦 `AppUser` 类准备就绪，你就可以继续添加 `SecurityController`，它负责处理用户注册、登录和注销操作。

## 创建 SecurityController

`SecurityController` 包含用于创建新用户帐户、通过颁发身份验证 Cookie 让用户登录以及通过移除身份验证 Cookie 让用户注销的操作。以下各节将讨论 `SecurityController` 中负责这些操作的 `Register()`、`SignIn()` 和 `SignOut()` 操作。你可以从本章的代码下载中获取 `SecurityController` 的完整代码。

### 创建新用户帐户

为了创建新用户帐户，你需要向 Cosmos DB 数据库的 Users 集合中添加一个 JSON 文档。这由 `Register()` 操作完成，如清单 9-28 所示。

```

[HttpPost]

public async Task Register(Register model)

{

if (ModelState.IsValid)

{

AppUser usr = client.CreateDocumentQuery(userCollectionUri).Where(u => u.UserName == model.UserName).AsEnumerable().SingleOrDefault();

if (usr != null)

{

ModelState.AddModelError("", "UserName already exists!");

}

else

{

AppUser user = new AppUser();

user.DocumentID = Guid.NewGuid();
```

## 9.28 创建新用户帐户

```csharp
user.UserName = model.UserName;
user.Password = model.Password;
user.Email = model.Email;
user.FullName = model.FullName;
user.BirthDate = model.BirthDate;
user.Role = "Manager";

await client.CreateDocumentAsync(userCollectionUri, user);

ViewData["message"] = "User created successfully!";
}
}

return View();
}
```

代码首先检查具有特定`UserName`的用户是否已存在于`Users`集合中。这是通过`DocumentClient`的`CreateDocumentQuery()`方法完成的。如果`UserName`不存在，代码将继续创建新的`AppUser`对象并设置其属性。回想一下，`AppUser`代表你想要存储在`Users`集合中的JSON文档。一旦`AppUser`对象准备就绪，代码便使用`CreateDocumentAsync()`方法将其添加到`Users`集合中。请注意，`Users`集合的`Uri`与`AppUser`对象一起传递给了`CreateDocumentAsync()`方法。

## 9.29 让用户登录应用程序

为了让用户登录Employee Manager，你需要验证用户凭据并颁发身份验证Cookie。由于本示例未使用ASP.NET Core Identity，因此你采用ASP.NET Core的`HttpContext.SignInAsync()`方法和所谓的`ClaimsPrincipal`。清单9-29展示了具体实现方式。

```csharp
[HttpPost]
public async Task SignIn(SignIn model)
{
    AppUser usr = client.CreateDocumentQuery(userCollectionUri).Where(u => u.UserName == model.UserName && u.Password==model.Password).AsEnumerable().SingleOrDefault();
    bool isUserValid = (usr == null ? false : true);

    if (ModelState.IsValid && isUserValid)
    {
        var claims = new List<Claim>();
        claims.Add(new Claim(ClaimTypes.Name, usr.UserName));
        claims.Add(new Claim(ClaimTypes.Role, usr.Role));

        var identity = new ClaimsIdentity(claims, CookieAuthenticationDefaults.AuthenticationScheme);
        var principal = new ClaimsPrincipal(identity);

        var props = new AuthenticationProperties();
        props.IsPersistent = model.RememberMe;

        await HttpContext.SignInAsync(CookieAuthenticationDefaults.AuthenticationScheme, principal, props);
        return RedirectToAction("List", "EmployeeManager");
    }
    else
    {
        ModelState.AddModelError("","Invalid UserName or Password!");
    }
    return View();
}
```

代码首先检查用户提供的`UserName`和`Password`是否有效。这是通过使用`CreateDocumentQuery()`方法查询`Users`集合中特定的`UserName`和`Password`组合来完成的。如果用户凭据有效，代码将继续执行登录操作。为了让用户登录应用程序，你需要构造`ClaimsPrincipal`对象。要构造`ClaimsPrincipal`，你需要一个`ClaimsIdentity`和一个`Claim`对象列表。

> **注意**
> 对基于声明的安全性、`ClaimsIdentity`和`ClaimsPrincipal`等安全概念的详细讨论超出了本书的范围。你可以在官方文档 [https://docs.microsoft.com/en-us/dotnet/api/system.security.claims.claimsprincipal](https://docs.microsoft.com/en-us/dotnet/api/system.security.claims.claimsprincipal) 中阅读更多关于这些概念的内容。

请看粗体显示的代码。两个`Claim`对象被创建并添加到`List<Claim>`中。这些`Claim`对象分别存储了`UserName`和用户的`Role`。基于这些声明，构建了一个`ClaimsIdentity`对象。然后，通过传递刚刚创建的`ClaimsIdentity`，构建了一个`ClaimsPrincipal`。接下来，创建了一个`AuthenticationProperties`类的对象。`AuthenticationProperties`类用于存储身份验证会话的属性。在此示例中，`IsPersistent`属性根据登录页面的“记住我”复选框被设置为`true`或`false`。最后，调用`HttpContext`类的`SignInAsync()`方法，将用户登录到应用程序。`SignInAsync()`方法接受三个参数——身份验证方案、`ClaimsPrincipal`对象和`AuthenticationProperties`对象。然后，它会向用户颁发身份验证Cookie。该身份验证Cookie会在浏览器和服务器之间随每个请求一起传递，以便服务器知道用户已登录到应用程序。

## 9.30 将用户从应用程序中注销

`SecurityController`的`SignOut()`操作通过移除身份验证Cookie将用户从应用程序中注销。`SignOut()`操作如清单9-30所示。

```csharp
[HttpPost]
public async Task SignOut()
{
    await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);
    return RedirectToAction("SignIn", "Security");
}
```

如您所见，`HttpContext`的`SignOutAsync()`方法负责将用户从应用程序中注销。`SignOutAsync()`接受用作其参数的身份验证方案的名称。

## 9.31 使用 `[Authorize]` 属性保护 `EmployeeManagerController`

一旦您按照前文所述集成了自定义Cookie身份验证，就可以使用`[Authorize]`属性来保护`EmployeeManagerController`。您还可以使用`[ValidateAntiForgeryToken]`属性来保护控制器POST操作免受CSRF/XSRF攻击。此过程与您为MVC版本的Employee Manager所做的操作相同。为了快速参考，应用了这些属性的`EmployeeManagerController`的一部分如清单9-31所示。

```csharp
[Authorize(Roles = "Manager")]
public class EmployeeManagerController : Controller
{
    ...
    [HttpPost]
    [ValidateAntiForgeryToken]
    public IActionResult Insert(Employee emp)
    {
        ...
    }
    ...
}
```

使用适用于 Cosmos DB 的 EF Core 提供程序
之前提到过，您也可以使用适用于 Cosmos DB 的 EF Core 提供程序（可通过 `Microsoft.EntityFrameworkCore.Cosmos` NuGet 包获得）来处理 Cosmos DB。在本节中，您将学习如何在 Employee Manager 中使用它。这里不讨论整个 Employee Manager 在 `Microsoft.EntityFrameworkCore.Cosmos` 下的实现，仅讨论 CRUD 操作。但本书的代码下载中包含一个使用 `Microsoft.EntityFrameworkCore.Cosmos` 提供程序开发的完整 Employee Manager 应用程序。

## 创建 AppDbContext

请看清单 9-32，它显示了一个为 Cosmos DB 创建的名为 `AppDbContext` 的自定义 `DbContext`。

```csharp
public class AppDbContext:DbContext
{
    public AppDbContext(DbContextOptions options) : base(options)
    {

    }

    public DbSet<Employee> Employees { get; set; }
    public DbSet<Country> Countries { get; set; }
    public DbSet<AppUser> Users { get; set; }
}
```

清单 9-32 适用于 Cosmos DB 的 DbContext

如您所见，`AppDbContext` 类看起来与您在前面的示例中创建的任何其他 `DbContext` 非常相似。`DbSet` 属性使用的 `Employee`、`Country` 和 `AppUser` 实体类的创建方式也与任何其他实体类类似。例如，`Employee` 类如清单 9-33 所示。

```csharp
public class Employee
{
    [Key]
    [Required]
    public Guid DocumentID { get; set; }

    [Required]
    [Display(Name ="Employee ID")]
    public int EmployeeID { get; set; }

    [Required]
    [StringLength(10)]
    [Display(Name = "First Name")]
    public string FirstName { get; set; }

    [Required]
    [StringLength(20)]
    [Display(Name = "Last Name")]
    public string LastName { get; set; }

    [Required]
    [StringLength(30)]
    [Display(Name = "Title")]
    public string Title { get; set; }

    [Required]
    [Display(Name = "Birth Date")]
    public DateTime BirthDate { get; set; }

    [Required]
    [Display(Name = "Hire Date")]
    public DateTime HireDate { get; set; }

    [Required]
    [StringLength(15)]
    [Display(Name = "Country")]
    public string Country { get; set; }

    [StringLength(500)]
    [Display(Name = "Notes")]
    public string Notes { get; set; }
}
```

清单 9-33 Employee 实体类

请注意，`DocumentID` 属性的类型为 `Guid`，并且还标有 `[Key]` 属性，表明它是文档的唯一标识符。`Country` 和 `AppUser` 实体类非常简单，此处不再讨论。

您可以通过在 `ConfigureServices()` 中注册 `AppDbContext` 来将其注入到任何控制器中。清单 9-34 展示了如何实现这一点。

```csharp
services.AddDbContext<AppDbContext>(options =>
    options.UseCosmos(
        "your_account_uri",
        "your_account_secret_key",
        "your_database_name"
    ));
```

清单 9-34 在 `ConfigureServices()` 中注册 `AppDbContext`

`UseCosmos()` 方法提供三个信息——您的 Cosmos DB 帐户终结点 URI（与您的服务器配置设置相同）、您的帐户密钥（与存储在配置文件中的 `PrimaryKey` 相同）以及数据库名称。这些详细信息对于建立与数据库的连接是必需的。对于此示例，最好使用不同的数据库名称，因为 Northwind 已在之前的示例中创建。

## 执行 CRUD 操作

在使用 `Microsoft.Azure.DocumentDB.Core` 客户端库时，您以编程方式创建了 Northwind 数据库。在使用适用于 Cosmos DB 的 EF Core 提供程序时，您可以完成同样的操作，如清单 9-35 所示。

```csharp
public class EmployeeManagerController : Controller
{
    private readonly AppDbContext db;

    public EmployeeManagerController(AppDbContext db)
    {
        this.db = db;
        db.Database.EnsureCreated();
    }
    ...
}
```

清单 9-35 如果数据库不存在则创建

`EmployeeManagerController` 构造函数获取 `AppDbContext` 的一个实例，并将其存储在一个成员变量 (`db`) 中。然后，调用 `Database` 对象的 `EnsureCreated()` 方法。`EnsureCreated()` 方法会创建在 `UseCosmos()` 方法中指定的数据库（如果该数据库尚不存在）。当您使用适用于 Cosmos DB 的 EF Core 提供程序时，它会将各种 `Employee` 项存储在一个名为 `AppDbContext` 的容器下。此容器会自动为您创建。

您可以向 `AppDbContext` 中插入一个新的 `Employee` 项，如清单 9-36 所示。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Insert(Employee emp)
{
    FillCountries();

    if (ModelState.IsValid)
    {
        Employee obj = (from e in db.Employees
                        where e.EmployeeID == emp.EmployeeID
                        select e).SingleOrDefault();

        if (obj == null)
        {
            emp.DocumentID = Guid.NewGuid();
            db.Employees.Add(emp);
            db.SaveChanges();
            ViewBag.Message = "Employee inserted successfully!";
        }
        else
        {
            ViewBag.Message = "EmployeeID already exists!";
        }
    }

    return View(emp);
}
```

清单 9-36 在 `AppDbContext` 容器中插入新员工

请注意，代码首先检查正在添加的 `EmployeeID` 是否已存在于数据库中。它通过查询容器中具有特定 `EmployeeID` 的项目来实现这一点。如您所见，此查询与任何其他 LINQ to Entities 查询非常相似。如果 `EmployeeID` 尚不存在于数据库中，代码将继续创建一个新的 `Employee` 实体。`DocumentID` 属性被分配一个新的 `Guid` 值。新创建的 `Employee` 使用 `Add()` 方法添加到 `Employees` `DbSet` 中，并调用 `SaveChanges()` 来持久化更改。

为了更新现有员工，您需要一个 `Update()` 操作，如清单 9-37 所示。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Update(Employee emp)
{
    FillCountries();

    if (ModelState.IsValid)
    {

    }
}
```

清单 9-37 更新现有员工

（注意：原文中`Update`方法的代码示例不完整，但根据规则，只对已提供内容进行排版，不补充或修改语义。）

## 更新现有员工

```csharp
Employee obj = db.Employees.Find(emp.DocumentID);

obj.EmployeeID = emp.EmployeeID;

obj.FirstName = emp.FirstName;

obj.LastName = emp.LastName;

obj.Title = emp.Title;

obj.BirthDate = emp.BirthDate;

obj.HireDate = emp.HireDate;

obj.Country = emp.Country;

obj.Notes = emp.Notes;

db.SaveChanges();

ViewBag.Message = "Employee updated successfully!";

}

return View(emp);

}
```

清单 9-37 更新现有员工

请注意以粗体标记的代码，它更新了 Cosmos DB 数据库中的现有员工。首先，代码使用 `Find()` 方法检索与指定 `DocumentID` 匹配的实体。然后，它将 `Employee` 的各种属性分配为修改后的值。接着，代码调用 `SaveChanges()` 方法将更改保存到数据库中。

如果您希望从 `AppDbContext` 容器中删除一个 `Employee` 项目，可以编写如清单 9-38 所示的代码。

```csharp
[HttpPost]

[ValidateAntiForgeryToken]

public IActionResult Delete(string documentID)

{

Employee emp = db.Employees.Find(new Guid(documentID));

db.Employees.Remove(emp);

db.SaveChanges();

TempData["Message"] = "Employee deleted successfully!";

return RedirectToAction("List");

}
```

清单 9-38 删除员工项目

该代码使用 `Find()` 方法检索需要删除的 `Employee` 实体。检索到的实体被传递给 `Remove()` 方法，以将其从 `Employees` `DbSet` 中移除。最后，`SaveChanges()` 方法将其从数据库中删除。

如果您在 `AppDbContext` 容器中有 `Employee` 项目，可以像清单 9-39 所示那样获取它们。

```csharp
public IActionResult List()

{

var query = from e in db.Employees

orderby e.EmployeeID

select e;

return View(query.ToList());

}
```

清单 9-39 检索所有员工

一个 LINQ to Entities 查询会获取所有员工，并将它们发送到 `List` 视图进行显示。

> **注意**
> 从前面的代码片段可以看出，使用 EF Core 提供程序对 Cosmos DB 执行 CRUD 操作的整体过程与 SQL Server 数据库非常相似。因此，此处不再讨论此 `EmployeeManager` 示例的其他部分。您可以从本书的代码下载中获取此示例的完整源代码。

如果您运行此 `EmployeeManager` 应用程序并添加一些 `Employee` 项目，您也可以从数据资源管理器中查看它们。图 9-12 显示了一个这样的示例 `Employee` 项目。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig12_HTML.jpg](img/481875_1_En_9_Fig12_HTML.jpg)

图 9-12 数据资源管理器显示已添加到 `AppDbContext` 容器中的 `Employee` 项目

## 安装和运行 MongoDB

在前面的章节中，您使用了 Cosmos DB 来构建 `EmployeeManager` 应用程序。在本节中，您将使用另一个流行的 NoSQL 数据库——MongoDB。在开始编写执行 CRUD 操作的代码之前，您需要在本地机器上安装 MongoDB。在本节中，您将执行此操作，并运行数据库引擎，以便您的 ASP.NET Core 应用程序可以连接到数据库。

第一步是访问 MongoDB 官方网站，下载 MongoDB 数据库服务器。你可以选择下载 MSI 文件或 ZIP 文件形式的数据库服务器。图 9-13 展示了解压 ZIP 文件后 Bin 文件夹的内容。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig13_HTML.jpg](img/481875_1_En_9_Fig13_HTML.jpg)

图 9-13 使用 `mongod.exe` 运行数据库引擎

请注意 `mongod.exe` 文件。它是针对 Windows 平台构建的 MongoDB 守护进程。启动 MongoDB 服务器的一个简单方法是在命令提示符下运行此可执行文件。默认情况下，MongoDB 服务器运行在端口 27017。你也可以指定一个存储数据的文件夹。例如，以下命令启动 MongoDB 服务器，并将数据目录指定为 `Data`（在运行此命令前，请在 MongoDB 安装文件夹下创建 `Data` 文件夹）：

```
> mongod --dbpath ..\Data
```

图 9-14 显示了 MongoDB 服务器成功启动时的命令提示符。

![../images/481875_1_En_9_Chapter/481875_1_En_9_Fig14_HTML.jpg](img/481875_1_En_9_Fig14_HTML.jpg)

图 9-14 MongoDB 服务器成功运行

一旦 MongoDB 服务器启动，你就可以继续执行 CRUD 操作了。

> **注意**
> 详细教授 MongoDB 和 MongoDB 驱动程序超出了本书的范围。以下各节重点介绍如何执行 CRUD 操作。更多详情，请访问官方文档：[`https://docs.mongodb.com/ecosystem/drivers/csharp/`](https://docs.mongodb.com/ecosystem/drivers/csharp/)。

## 执行 CRUD 操作

在本节中，你将学习如何对名为 `Northwind` 的 MongoDB 数据库执行 CRUD 操作。你尚未创建 `Northwind` 数据库及其集合。这些将通过 MongoDB 驱动程序完成。因此，在创建并配置新项目（`EmployeeManager.MongoDB`）后，请确保添加 NuGet 包 `MongoDB.Driver`，它代表了 .NET 的 MongoDB 驱动程序。为简洁起见，以下各节仅讨论来自 `EmployeeManagerController` 的 CRUD 操作。

### 配置 MongoClient

为了连接到 MongoDB 服务器，你需要使用 `MongoClient` 类。清单 9-40 展示了如何在应用程序中配置和使用 `MongoClient`。

```csharp
public class EmployeeManagerController : Controller

{

private IMongoCollection<Employee> employees;

private IMongoCollection<Country> countries;

public EmployeeManagerController(IConfiguration config)

{

var client = new MongoClient(config.GetValue<string>

("MongoDBSettings:Server"));

IMongoDatabase db = client.GetDatabase(config.GetValue<string>

("MongoDBSettings:DatabaseName"));

this.employees = db.GetCollection<Employee>(config.GetValue<string>

("MongoDBSettings:EmployeeCollectionName"));

this.countries = db.GetCollection<Country>(config.GetValue<string>

(       "MongoDBSettings:CountryCollectionName"));

}

}
```

清单 9-40 使用 `MongoClient` 连接 MongoDB 服务器

## MongoDB 连接与数据库操作

在 `EmployeeManagerController` 的构造函数内部，代码通过传递服务器端点 URI 创建了一个新的 `MongoClient` 实例。默认情况下，此 URI 是 `mongodb://localhost:27017`，并存储在 `appsettings.json` 文件中。
一旦与服务器建立连接，代码便通过 `MongoClient` 的 `GetDatabase()` 方法获取 `Northwind` 数据库。
`GetDatabase()` 方法接受一个数据库名称。如果指定的数据库已存在，则将其作为 `IMongoDatabase` 实现返回。如果数据库尚不存在，则会创建它，然后作为 `IMongoDatabase` 返回。
然后，代码继续使用 `GetCollection()` 方法检索两个文档集合——Employees 和 Countries。如果集合已存在，则以 `IMongoCollection` 的形式返回；否则，创建该集合并以 `IMongoCollection` 的形式返回。

### Employee 和 Country 模型类

Employee 和 Country 模型类与你为 Cosmos DB 示例创建的类类似。不过，这次它们使用了 `[BsonId]` 和 `[BsonElement]` 属性。清单 9-41 展示了带有这些属性的 Employee 类。

```csharp
public class Employee
{
    [BsonId]
    public ObjectId DocumentID { get; set; }

    [BsonElement("employeeID")]
    [Required]
    [Display(Name ="Employee ID")]
    public int EmployeeID { get; set; }

    [BsonElement("firstName")]
    [Required]
    [StringLength(10)]
    [Display(Name = "First Name")]
    public string FirstName { get; set; }

    [BsonElement("lastName")]
    [Required]
    [StringLength(20)]
    [Display(Name = "Last Name")]
    public string LastName { get; set; }

    [BsonElement("title")]
    [Required]
    [StringLength(30)]
    [Display(Name = "Title")]
    public string Title { get; set; }

    [BsonElement("birthDate")]
    [Required]
    [Display(Name = "Birth Date")]
    [BsonDateTimeOptions(DateOnly = true)]
    public DateTime BirthDate { get; set; }

    [BsonElement("hireDate")]
    [Required]
    [Display(Name = "Hire Date")]
    [BsonDateTimeOptions(DateOnly = true)]
    public DateTime HireDate { get; set; }

    [BsonElement("country")]
    [Required]
    [StringLength(15)]
    [Display(Name = "Country")]
    public string Country { get; set; }

    [BsonElement("notes")]
    [StringLength(500)]
    [Display(Name = "Notes")]
    public string Notes { get; set; }
}
```
*清单 9-41* 使用 `[BsonId]` 和 `[BsonElement]`

前面提到过，MongoDB 以 JSON 文档的形式存储数据。为了高效存储这些文档，MongoDB 使用了一种名为 BSON（二进制 JSON）的二进制格式。
Employee 类的 `DocumentID` 属性标记有 `[BsonId]` 属性（位于 `MongoDB.Bson.Serialization.Attributes` 命名空间），其数据类型为 `ObjectId`。这表明 `DocumentID` 属性将充当 JSON 文档的唯一标识符。（在 MongoDB 中，JSON 文档的 `_id` 属性充当唯一标识符。`[BsonId]` 属性会自动将底层属性保存为 `_id`。）`ObjectId` 类型由 MongoDB 驱动程序定义，表示一个 12 字节的值。
其他属性则使用 `[BsonElement]` 属性（位于 `MongoDB.Bson.Serialization.Attributes` 命名空间）进行修饰，表明底层属性将被序列化为 JSON 元素。你还可以使用 `[BsonElement]` 属性的参数为 JSON 属性指定一个替代名称。如果不指定替代名称，则使用底层属性的名称。
请注意，`BirthDate` 和 `HireDate` 属性还使用了 `[BsonDateTimeOptions]` 属性进行修饰。`[BsonDateTimeOptions]` 的 `DateOnly` 属性为 `true`，表示在序列化和反序列化这些属性时，仅考虑日期部分。

`Country` 类可以按照同样的思路创建，并在清单 9-42 中展示，供你快速参考。

```csharp
public class Country
{
    [BsonId]
    public ObjectId DocumentID { get; set; }

    [BsonElement]
    public int CountryID { get; set; }

    [BsonElement]
    public string Name { get; set; }
}
```
*清单 9-42* Country 类

### 显示员工列表

为了从 MongoDB 数据库中检索 Employee 文档列表，你可以使用 employees `IMongoCollection`，如清单 9-43 所示。

```csharp
public IActionResult List()
{
    var model = this.employees.Find(FilterDefinition<Employee>.Empty)
        .ToList();
    return View(model);
}
```
*清单 9-43* 检索员工列表

在 employees `IMongoCollection` 上调用的 `Find()` 方法接受一个以 `FilterDefinition` 对象形式表示的筛选条件。由于我们不想设置任何筛选器，因此传递了一个空的筛选条件。`Find()` 方法返回一个以 `IFindFluent` 形式表示的流畅查找接口。为了将数据作为 `List<Employee>` 获取，调用了 `ToList()` 方法。

### 插入新员工

为了向数据库中插入一条新的 `Employee` 记录，你需要使用 `IMongoCollection` 的 `InsertOne()` 方法。如清单 9-44 所示。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Insert(Employee emp)
{
    FillCountries();
    if (ModelState.IsValid)
    {
        Employee existing = this.employees.Find(e => e.EmployeeID == emp.EmployeeID).FirstOrDefault();
        if(existing == null)
        {
            this.employees.InsertOne(emp);
            ViewBag.Message = "Employee inserted successfully!";
        }
        else
        {
            ViewBag.Message = "EmployeeID already exists!";
        }
    }
    return View();
}
```
*清单 9-44* Inserting a new employee

## POST 类型的 `Insert()` 操作

POST 类型的 `Insert()` 操作首先使用 employees `IMongoCollection` 来检查正在插入的 `EmployeeID` 是否已存在。如果该 `EmployeeID` 不存在，则通过传递要添加的新员工来调用 employees `IMongoCollection` 的 `InsertOne()` 方法。

### 更新现有员工

为了更新现有员工，你可以使用 `IMongoCollection` 的 `ReplaceOne()` 方法。如果你希望更改特定属性而不是更新整个文档，还可以使用 `UpdateOne()` 方法。`ReplaceOne()` 的使用方法如清单 9-45 所示。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Update(string documentID, Employee emp)
{
    FillCountries();
    if (ModelState.IsValid)
    {
        emp.DocumentID = new ObjectId(documentID);
        var filter = Builders.Filter.Eq(e => e.DocumentID, emp.DocumentID);
        var result = employees.ReplaceOne(filter, emp);
        if (result.IsAcknowledged)
        {
            ViewBag.Message = "Employee updated successfully!";
        }
        else
        {
            ViewBag.Message = "Error while updating Employee!";
        }
    }
    return View(emp);
}
```

Listing 9-45

Updating an employee

请注意，`Update()` POST 方法不仅接收 `Employee` 对象，还接收 `documentID` 字符串。这是因为模型绑定无法自动将字符串 `DocumentID` 转换为 `ObjectId` 实例。因此，代码获取字符串 `DocumentID`，将其转换为 `ObjectId`，并将其赋值给 `Employee` 的 `DocumentID` 属性。然后，代码构建一个过滤器，该过滤器基于 `DocumentID` 过滤员工。在这种情况下，由于过滤器基于 `DocumentID`，因此只会过滤出一个 `Employee`。此过滤器被传递给 `ReplaceOne()` 方法的第一个参数。`ReplaceOne()` 的第二个参数是修改后的 `Employee` 文档。

### 删除现有员工

为了删除现有员工，你需要使用 `IMongoCollection` 的 `DeleteOne()` 方法。如清单 9-46 所示。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Delete(string documentID)
{
    ObjectId docID = new ObjectId(documentID);
    var result = this.employees.DeleteOne(e => e.DocumentID == docID);
    if (result.IsAcknowledged)
    {
        TempData["Message"] = "Employee deleted successfully!";
    }
    else
    {
        TempData["Message"] = "Error while deleting Employee!";
    }
    return RedirectToAction("List");
}
```

Listing 9-46

Deleting an employee

# 10. 部署

`Delete()` 操作接收一个字符串 `documentID`，并将其转换为 `ObjectId` 实例。然后，在 employees `IMongoCollection` 上调用 `DeleteOne()` 方法，并以 LINQ 表达式的形式传递删除条件。至此，CRUD 操作完成。你可以从本书的代码下载中获取此示例的完整源代码。

## 实现身份验证和授权

在此示例中实现用户身份验证和基于角色的安全性与 Cosmos DB 示例非常相似，因为此示例也使用了自定义 Cookie 身份验证。用户数据（例如 `UserName`、`Password` 和 `Role`）存储在名为 Users 的 MongoDB 集合中。然而，在更实际的情况下，你应该考虑使用强加密技术来保护用户数据。你甚至可能更倾向于将用户详细信息存储在其他数据存储中。数据加密和安全技术超出了本书的讨论范围。

`SecurityController` 包含一组相同的操作——`Register()`、`SignIn()` 和 `SignOut()`——来处理各自的操作。`[Authorize]` 属性的使用也与之前相同。为简洁起见，此处不讨论这些实现细节。你可以从本书的代码下载中获取 `SecurityController`。

## 总结

本章向你介绍了三种数据存储——Azure SQL 数据库、Cosmos DB 和 MongoDB。Azure SQL 数据库与你熟悉的 SQL Server 数据库相同，但它由 Azure 托管和管理。如今，NoSQL 数据库也相当普遍，你学习了其中的两种——Cosmos DB 和 MongoDB。两者都以 JSON 文档的形式存储数据。为了对 Cosmos DB 数据库执行 CRUD 操作，你使用了 Cosmos DB 客户端库以及用于 Cosmos DB 的 EF Core 提供程序。你还学习了使用适用于 .NET 的 MongoDB 驱动程序来处理数据访问。总之，本章让你熟悉了基于云和 NoSQL 的数据存储。

你在本书中一直在开发各种版本的 Employee Manager。在下一章中，你将学习将 Employee Manager 部署到 IIS 和 Azure 应用服务。

到目前为止，你在本书中的旅程涉及使用 ASP.NET Core 技术系列中可用的各种技术选项来开发 Employee Manager 应用程序。在开发应用程序时，你使用了 IIS Express Web 服务器。完成应用程序开发后，你希望最终用户能够使用它。这需要将应用程序部署到某个托管环境中，并使其可供最终用户访问。

如果你以前开发过 ASP.NET Web 应用程序，你可能了解基于 Internet 信息服务 (IIS) 的托管。这种部署 ASP.NET 应用程序的传统方式仍然适用于 ASP.NET Core 开发人员。此外，许多现代 Web 应用程序都托管在 Azure 应用服务中。为此，本章将教你如何：

*   在 Internet 信息服务或 IIS 中部署 Employee Manager
*   在 Azure 应用服务中部署 Employee Manager

为了说明前面提到的部署选项，本章使用了你之前开发的两个项目，即 `EmployeeManager.Mvc` 和 `EmployeeManager.AzureSql`。因此，请将它们准备好。

### 注意

本章假设你已在计算机上安装了 IIS 和 Web Deploy。要了解有关 Web Deploy 的更多信息，请访问 [`https://docs.microsoft.com/en-us/iis/publish/using-web-deploy/introduction-to-web-deploy`](https://docs.microsoft.com/en-us/iis/publish/using-web-deploy/introduction-to-web-deploy)。还假设你可以访问 Azure 门户和 Azure 应用服务。

## 将 Employee Manager 部署到 IIS

在本节中，你将学习将 Employee Manager 应用程序部署到 IIS。因此，首先，在 Visual Studio 中打开 `EmployeeManager.Mvc` 项目。打开项目时，你需要以管理员模式打开它，因为你希望使用 Web Deploy 来部署 Web 应用程序。你可以通过右键单击 Windows 开始屏幕中的 Visual Studio 条目，然后选择“以管理员身份运行”来执行此操作（图 10-1）。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig1_HTML.jpg](img/481875_1_En_10_Fig1_HTML.jpg)

图 10-1 以管理员身份运行 Visual Studio

然后构建项目，确保没有编译错误。为方便你快速参考，图 10-2 显示了在解决方案资源管理器中打开的 `EmployeeManager.Mvc`。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig2_HTML.jpg](img/481875_1_En_10_Fig2_HTML.jpg)

图 10-2 在解决方案资源管理器中打开的 EmployeeManager.Mvc

回想一下，你已将数据库连接字符串存储在应用程序配置文件 `appsettings.json` 中。在开发 Employee Manager 时，你使用了 SQL Server 的本地安装。你的数据库连接看起来像这样：

```json
"ConnectionStrings": {
    "AppDb": "data source=.;
              initial catalog=Northwind;
              integrated security=true;"
}
```

如你所见，`integrated security` 选项设置为 `true`，表示 SQL Server 将使用 Windows 身份验证。这在开发过程中没问题，因为你的 Web 应用程序和 SQL Server 运行在同一台机器上。然而，在许多实际情况下，SQL Server 安装在另一台服务器上，并且你希望使用 SQL Server 身份验证来访问它。这意味着你将拥有一个 SQL Server 用户 ID 和密码，供你的 Web 应用程序用来访问数据。在这种情况下，你需要修改数据库连接字符串以反映 SQL Server 的详细信息。请考虑以下使用此类凭据的连接字符串：

```json
"ConnectionStrings": {
    "AppDb": "data source=your_sql_server;
              initial catalog=Northwind;
              user id=your_sql_server_userid;
              password=your_sql_server_password"
}
```

```markdown
# 将 Employee Manager 部署到 IIS 和 Azure

如你所见，`data source` 设置现在指定了目标 SQL Server 的名称或 IP 地址。`user ID` 和 `password` 设置指定了相应的值。请确保根据你的设置更改这些设置，并保存 `appsettings.json` 文件。

## 创建目标 SQL Server 数据库

就本例而言，此步骤是可选的。然而，在大多数实际应用程序中，你需要将数据库和数据从本地安装的 SQL Server 传输到生产环境安装的 SQL Server。有多种方法可以完成此任务，包括：
*   你可以使用 SQL Server Management Studio 生成数据库脚本，并在目标 SQL Server 上运行这些脚本。
*   你可以使用 SQL Server Management Studio 的导入/导出数据功能，将数据从本地数据库传输到目标数据库。
*   你可以使用 SQL Server Management Studio 的复制数据库功能，将数据库对象和数据从本地数据库复制到目标数据库。

对这些数据库部署技术的讨论超出了本书的范围。如果你想使用本地机器上运行的 SQL Server 实例以外的实例，请使用这些技术中的任何一种将数据库部署到目标服务器。确保根据目标数据库更改 `appsettings.json` 中的数据库连接字符串（有关更多详细信息，请参阅上一节）。

## 创建 IIS 站点

在使用 Web Deploy 将 Employee Manager 部署到 IIS 之前，你需要创建一个 IIS 站点来托管你的 Web 应用程序文件。为此，请打开 Internet 信息服务 (IIS) 管理器（图 10-3）。

![图 10-3](img/481875_1_En_10_Fig3_HTML.jpg)
图 10-3 Internet 信息服务 (IIS) 管理器

然后右键单击“Sites”文件夹，选择“添加网站”快捷菜单选项，打开如图 10-4 所示的对话框。

![图 10-4](img/481875_1_En_10_Fig4_HTML.jpg)
图 10-4 配置新的 IIS 网站

在此对话框中，将站点名称指定为 `EmployeeManager`。然后选择一个物理文件系统文件夹，用于存储站点的文件（本例中为 `C:\EmployeeManager`）。IIS 下的默认站点监听 80 端口，为避免与其冲突，请指定一个未使用的端口号，例如 9000。在更实际的情况下，你应该在 IIS 中设置 SSL 证书，并在应用程序中强制使用 HTTPS，如 [`https://docs.microsoft.com/en-us/aspnet/core/security/enforcing-ssl`](https://docs.microsoft.com/en-us/aspnet/core/security/enforcing-ssl) 所述。现在，单击“确定”按钮创建站点。

站点创建完成后，单击“应用程序池”选项以显示 IIS 应用程序池（图 10-5）。

![图 10-5](img/481875_1_En_10_Fig5_HTML.jpg)
图 10-5 IIS 应用程序池

在这里，你应该会看到 `EmployeeManager` 的条目。双击 `EmployeeManager` 应用程序池以显示其设置。将 .NET CLR 版本更改为“无托管代码”（图 10-6），然后关闭对话框。

![图 10-6](img/481875_1_En_10_Fig6_HTML.jpg)
图 10-6 更改应用程序池属性

接下来，在 IIS 管理器中单击 `EmployeeManager` 站点，然后从“功能视图”中双击“模块”（图 10-7）。

![图 10-7](img/481875_1_En_10_Fig7_HTML.jpg)
图 10-7 IIS 模块列表

注意列出的 ASP.NET Core 模块。这是一个处理 ASP.NET Core Web 应用程序的 IIS 模块。

> **注意**
> 根据运行 IIS 的机器的配置，你可能需要在其上安装 ASP.NET Core 托管捆绑包。ASP.NET Core 托管捆绑包会安装 .NET Core 运行时、.NET Core 库和 ASP.NET Core 模块。关于 ASP.NET Core 模块和各种托管模型的详细讨论超出了本书的范围。你可以考虑阅读 [`https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/aspnet-core-module`](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/aspnet-core-module) 以获取更多详细信息。

## 从 Visual Studio 发布 Employee Manager

现在 `EmployeeManager` 站点已在 IIS 中创建，你可以将应用程序部署到该站点。切换回加载了 `EmployeeManager.Mvc` 项目的 Visual Studio IDE。单击“生成”菜单，然后选择“发布 EmployeeManager.Mvc”菜单选项。

执行此操作时，系统会要求你选择发布目标（图 10-8）。

![图 10-8](img/481875_1_En_10_Fig8_HTML.jpg)
图 10-8 选择发布目标

在此对话框中，从左侧列表中选择“IIS、FTP 等”选项，然后单击“发布”按钮。这将打开一个如图 10-9 所示的对话框。

![图 10-9](img/481875_1_En_10_Fig9_HTML.jpg)
图 10-9 指定 Web Deploy 设置

在此对话框的顶部，你可以选择发布方法。虽然你将使用 Web Deploy，但列举可用的选项还是值得的：
*   **Web Deploy：** 这会将你的应用程序文件部署到配置为使用 Web Deploy 的目标 IIS。
*   **Web Deploy 包：** 此选项生成一个包含所有要部署的文件和设置的 ZIP 文件。然后你可以将该包安装到目标 IIS 中。
*   **FTP：** 此选项允许你将 Web 应用程序文件上传到 FTP 位置。
*   **文件系统：** 此选项允许你将 Web 应用程序发布到文件系统文件夹。然后你可以将这些文件复制到 IIS。

因此，在“发布方法”下拉列表中选择 **Web 部署**，并填写以下详细信息：
*   **服务器：** 这是安装了 IIS 和 Web Deploy 的目标服务器的名称或 IP。在此示例中，应用程序将部署到本地的 IIS 安装，因此服务器指定为 `localhost`。
*   **站点名称：** 这是您之前创建并配置的 IIS 站点名称 – `EmployeeManager`。
*   **用户名和密码：** 如果目标服务器需要用户名和密码才能连接，您还需要在相应的文本框中指定它们。
*   **目标 URL：** 指定目标 URL 是可选的。如果指定，Visual Studio 将在部署完成后在浏览器中启动此 URL。在此示例中，目标 URL 是 `http://localhost:9000`，因为 `EmployeeManager` 站点配置为使用 9000 端口。

输入所有这些详细信息后，单击“验证连接”按钮，以便 Visual Studio 验证在各个字段中指定的连接设置，并通知您成功或错误。

如果连接验证成功，请单击“下一步”按钮进入向导的下一步（图 10-10）。

![图 10-10](img/481875_1_En_10_Fig10_HTML.jpg)
图 10-10 指定发布设置

在发布设置对话框中，您可以指定各种设置，如下所述：
*   **配置：** Visual Studio 允许您以两种模式构建应用程序 – `Debug` 和 `Release`。前者在开发和调试阶段很有用，而后者在应用程序开发完成后适用。发布模式输出在性能和物理磁盘大小方面更加优化。因此，在此下拉列表中选择 `Release`。
*   **目标框架：** 此下拉列表允许您选择框架的目标版本。对于 Employee Manager 应用程序，它是 `netcoreapp3.0`。
*   **部署模式：** 此下拉列表包含两个用于部署 Web 应用程序的选项 – `Framework-Dependent` 和 `Self-Contained`。前者选项假定您的应用程序将在服务器上安装的 .NET Core 之上运行。因此，仅部署您的应用程序文件和第三方依赖项。后一种模式除了特定于应用程序的文件外，还捆绑了构建应用程序所使用的 .NET Core 框架文件。根据您的选择，从列表中选择一个选项。

> **注意**
> 要了解有关框架依赖和独立部署模式的更多信息，您可以阅读 [`https://docs.microsoft.com/en-us/dotnet/core/deploying`](https://docs.microsoft.com/en-us/dotnet/core/deploying)。

*   **目标运行时：** 此设置可用于指定应用程序的目标运行时环境。有各种选项，例如 `win-x86`、`win-x64`、`linux-x64` 和 `Portable`。默认选择是 `Portable`。我们不想针对特定的运行时，因此保留默认选择。
*   **文件发布选项、数据库和 Entity Framework 迁移：** 这些类别中的选项可用于执行一些额外任务，例如从目标计算机中删除多余文件以及从您的项目运行 EF Core 迁移。Employee Manager 应用程序不需要这些选项中的任何一个。因此，保持所有选项均未选中（默认）。

指定这些选项后，单击“保存”按钮。这将保存您的部署首选项并启动部署过程。“Web 发布活动”窗口会显示部署过程的状态（图 10-11）。

![图 10-11](img/481875_1_En_10_Fig11_HTML.jpg)
图 10-11 “Web 发布活动”窗口显示部署状态

部署完成后，Visual Studio 还将在浏览器中启动该应用程序。图 10-12 显示了部署到 `EmployeeManager` 文件夹的文件。

![图 10-12](img/481875_1_En_10_Fig12_HTML.jpg)
图 10-12 部署到 EmployeeManager 站点的文件

> **注意**
> 在前面的示例中，您使用了最常见的部署选项来部署 Employee Manager 应用程序。有许多配置设置允许您微调部署。讨论所有这些配置设置超出了本书的范围。您可以在 [`https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis`](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis) 阅读更多内容。

让我们快速列举一些作为发布操作结果获得的重要输出文件：
*   **`appsettings.json`** 是应用程序配置文件，它会像在开发应用程序时一样被部署。如果您更改此文件中的配置设置（例如，数据库连接字符串），应用程序将使用更改后的设置。
*   **`EmployeeManager.Mvc.dll`** 是一个包含已编译的 C# 应用程序代码的程序集。这包括 EF Core 模型、控制器以及您可能拥有的任何其他 C# 代码。
*   **`EmployeeManager.Mvc.exe`** 是一个可执行文件，代表一个侦听 HTTP 请求的进程。根据您的发布配置，此可执行文件通常由 `web.config` 的 `<aspNetCore>` 部分使用。
*   **`EmployeeManager.Mvc.Views.dll`** 是一个程序集，包含所有 Razor 文件（`*.cshtml`）的编译输出，包括视图文件、视图导入文件、View Start 文件和布局文件。
*   您的应用程序所需的所有 **NuGet 包**和**依赖项**也会被部署。例如，`Microsoft.EntityFrameworkCore.dll` 和 `Microsoft.AspNetCore.Identity.EntityFrameworkCore.dll` 会被部署到目标位置。
*   发布操作还会生成一个 **`web.config`** 文件。此文件不直接由您的应用程序代码使用，但它包含 IIS 使用的某些设置。例如，`web.config` 指定了 ASP.NET Core 模块配置和应用程序使用的主机模型。
*   还有一个 **`wwwroot`** 文件夹，其中包含您的应用程序使用的静态资源。例如，您在开发期间放置在 `wwwroot` 下的 `Site*.css` 和 `jquery*.js` 文件会被部署到目标位置。

成功部署应用程序后，Visual Studio 会启动 `http://localhost:9000`。您可以尝试登录应用程序并测试 CRUD 操作。图 10-13 显示了成功登录后启动的 Web 应用程序。

![图 10-13](img/481875_1_En_10_Fig13_HTML.jpg)
图 10-13 成功部署后启动的 Employee Manager

## 重新部署应用程序

在前面的章节中，您将 Employee Manager 应用程序部署到了 IIS。很多时候，在部署应用程序后，您会对代码库进行更改。这就需要将应用程序重新部署到服务器。为了协助您进行重新部署过程，Visual Studio 会将您之前的发布设置保存在一个发布配置文件中。

如果您再次选择“生成”➤“发布 EmployeeManager.Mvc”菜单选项，将会显示一个如图 10-14 所示的对话框。

![图 10-14](img/481875_1_En_10_Fig14_HTML.jpg)
图 10-14 发布设置存储在自定义发布配置文件中

如您所见，下拉列表中已选中了一个自定义发布配置文件。下拉列表下方有“新建”、“编辑”、“重命名”和“删除”按钮，可用于对发布配置文件执行相应操作。
*   如果您希望在不更改发布设置的情况下重新部署 Web 应用程序，只需单击“发布”按钮即可开始重新部署。
*   如果您希望对发布设置进行任何更改，可以单击“编辑”按钮进行必要的修改。完成更改后，即可单击“发布”按钮重新部署应用程序。

## 将 Employee Manager 部署到 Azure App Service

在本节中，您将把 Employee Manager 应用程序部署到 Azure App Service。在本书前面，您开发了一个使用 Azure SQL 数据库的 Employee Manager 版本（`EmployeeManager.AzureSql` 项目）。尽管该应用程序使用 Azure SQL 数据库作为员工数据的数据存储，但 Web 应用程序当时仍在您的本地计算机上运行。在本节中，您将把该应用程序部署到 Azure App Service。

Azure App Service 是一种基于平台即服务（PaaS）模型运行的 Azure 服务。它可以运行和管理 Web 应用程序、移动应用程序、API 以及业务逻辑应用程序。您可以将 Azure App Service 视为 ASP.NET Core Web 应用程序的托管环境。

> **注意**
> 对 Azure App Service 的详细讨论超出了本书的范围。您可以在 [`https://azure.microsoft.com/en-in/services/app-service`](https://azure.microsoft.com/en-in/services/app-service) 阅读更多内容。

在本示例中，您将使用之前创建的 `EmployeeManager.AzureSql` 项目。为方便您快速参考，图 10-15 显示了在解决方案资源管理器中打开的项目。

![图 10-15](img/481875_1_En_10_Fig15_HTML.jpg)
**图 10-15** 在解决方案资源管理器中打开的 EmployeeManager.AzureSql

由于该项目已使用了 Azure SQL 数据库，因此您无需对存储在 `appsettings.json` 中的数据库连接字符串进行任何更改。为方便您快速参考，连接字符串如下所示：

```

## 部署准备

```json
"ConnectionStrings": {
    "AppDb": "Server=your_server_address_here;Initial Catalog=Northwind;Persist Security Info=False;User ID=your_user_id_here;Password=your_password_here;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
}
```

在继续之前，请确保您的服务器、用户 ID、密码和其他详细信息的值是正确的。

## 部署到 `Azure App Service`

要将 `EmployeeManager.AzureSql` 部署到 `Azure App Service`，您基本上需要运行与本章前面部署到 IIS 时相同的向导。但是，各种选项和设置的选择有所不同。

因此，首先打开“生成”菜单，然后选择“发布 EmployeeManager.AzureSql”菜单选项以启动向导。图 10-16 显示了向导的第一步，您需要在此选择发布目标。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig16_HTML.jpg](img/481875_1_En_10_Fig16_HTML.jpg)

**图 10-16** 发布到 `Azure App Service`

在此步骤中，从左侧选项中选择“App Service”，然后选中“新建”单选按钮，以表明您希望将应用程序部署到新的 `Azure App Service`。然后单击“发布”按钮进入下一步（图 10-17）。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig17_HTML.jpg](img/481875_1_En_10_Fig17_HTML.jpg)

**图 10-17** 指定 `Azure App Service` 详细信息

在此屏幕中，您需要指定新 `Azure App Service` 的各种详细信息，例如：

*   **名称：** 指示正在创建的新 `Azure App Service` 的名称。此名称需要唯一。如果您指定的名称已被使用，系统会通知您。此名称也会出现在最终网站的 URL 中。因此，请务必在此处输入简短且有意义的名称。

*   **订阅：** 从此下拉列表中选择您的 Azure 订阅。

*   **资源组：** 资源组是资源的逻辑分组。如果您已创建了某些资源组，请选择其名称，或通过单击“新建”按钮创建一个新的资源组。

*   **托管计划：** 您还需要为 Web 应用程序选择一个托管计划。您可以保留默认的托管计划选择，也可以通过单击“新建”按钮创建一个新的托管计划。您应根据自己的需求选择或创建托管计划。图 10-18 显示了使用默认大小定义的新托管计划。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig18_HTML.jpg](img/481875_1_En_10_Fig18_HTML.jpg)

**图 10-18** 创建新的托管计划

*   **Application Insights：** 如果您有兴趣分析应用程序的性能，可以选择一个 `Application Insights`。对于本示例，您可以保留默认选择“无”。

请注意，屏幕右侧有创建新存储帐户和 Azure SQL 数据库的选项。本示例不需要这些，因为您的数据已存储在 Azure SQL 数据库中。

接下来，单击“创建”按钮，根据给定的规格创建一个新的 `Azure App Service`。创建 `App Service` 后，必要的文件将部署到其中。部署完成后，您将收到通知（图 10-19）。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig19_HTML.jpg](img/481875_1_En_10_Fig19_HTML.jpg)

**图 10-19** 成功部署到 `Azure App Service`

请注意“Web 发布活动”窗口中给出的 URL。其格式如下：

```
https://your_app_service_name.azurewebsites.net/
```

# 部署 ASP.NET Core Web 应用程序

如果您使用浏览器导航到此 URL（请确保替换为您的 Azure App Service 名称），您应该会看到应用程序的登录页面。然后您可以登录系统并像之前一样测试 CRUD 操作。图 10-20 显示了成功登录后的员工列表页面。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig20_HTML.jpg](img/481875_1_En_10_Fig20_HTML.jpg)

**图 10-20**
访问托管在 Azure App Service 中的 Employee Manager

如果您登录 Azure 门户并转到“App Services”部分，您会发现新创建的 App Service 列在其中（图 10-21）。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig21_HTML.jpg](img/481875_1_En_10_Fig21_HTML.jpg)

**图 10-21**
Azure 门户中列出的新创建的 App Service

## 在 App Service 中存储连接字符串
在前面的部分中，您将数据库连接字符串存储在 `appsettings.json` 文件中。但是，出于安全原因，您可能希望避免将数据库连接字符串存储在 `appsettings.json` 文件中。此外，您的开发连接字符串和生产连接字符串可能不同。幸运的是，Azure App Service 允许您以更安全的方式存储数据库连接。
您可以使用 Azure 门户在 App Service 中定义数据库连接字符串。此连接字符串将具有与 `appsettings.json` 键（本示例中为 `AppDb`）相同的名称。在运行时，将使用 App Service 中定义的连接字符串，而不是 `appsettings.json` 中定义的连接字符串。这会自动为您完成，无需对源代码进行任何更改。

要在 App Service 中定义连接字符串，请进入 App Service 并点击如图 10-22 所示的“配置”选项。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig22_HTML.jpg](img/481875_1_En_10_Fig22_HTML.jpg)

图 10-22
Azure App Service 配置

然后，你可以通过点击“新建连接字符串”按钮来添加数据库连接字符串（图 10-23）。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig23_HTML.jpg](img/481875_1_En_10_Fig23_HTML.jpg)

图 10-23
添加数据库连接字符串

指定连接字符串的名称、值和类型。然后点击顶部的“保存”按钮保存配置。如图所示，一个名为 `AppDb` 的连接字符串已添加到 App Service 配置中。请确保此连接字符串名称与你之前在 `appsettings.json` 文件和代码中使用的名称一致。就这样。现在，已部署的 Web 应用程序将使用此连接字符串。

## 重新部署应用程序
如果需要重新部署应用程序，整体流程与部署到 IIS 时相同。图 10-24 显示了已选中先前设置的发布向导。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig24_HTML.jpg](img/481875_1_En_10_Fig24_HTML.jpg)

图 10-24
使用发布向导重新部署 Web 应用程序

和之前一样，你可以使用“新建”、“编辑”、“重命名”和“删除”按钮对发布配置文件执行相应操作。你可以点击“发布”按钮，根据选定的发布配置文件重新部署 Web 应用程序。

点击“编辑”按钮，将打开一个如图 10-25 所示的对话框。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig25_HTML.jpg](img/481875_1_En_10_Fig25_HTML.jpg)

图 10-25
更改部署连接设置

如你所见，这是正在对 Azure App Service 执行的 Web 部署。如果你点击向导的“下一步”按钮，则可以配置与部署到 IIS 时相同的设置。这些设置如图 10-26 所示。

![../images/481875_1_En_10_Chapter/481875_1_En_10_Fig26_HTML.jpg](img/481875_1_En_10_Fig26_HTML.jpg)

图 10-26
更改部署配置设置

你可以按照向导步骤完成部署，并通过启动浏览器重新运行应用程序。

## 总结
在本章中，你学习了如何部署 ASP.NET Core Web 应用程序。讨论了两种常见的部署选项，即部署到 IIS 和部署到 Azure App Service。为了使用其中任一选项部署 Web 应用程序，你使用了“生成”菜单下的“发布”菜单选项。你还了解了部署操作期间可用的各种配置设置，例如目标框架和部署模式。
本书试图向你介绍构建 ASP.NET Core Web 应用程序时可用的各种技术选项，包括 MVC、Razor Pages、Web API、jQuery Ajax、Angular SPA、Blazor、Azure SQL 数据库、NoSQL 数据库等。我希望掌握了这些知识后，你能够准备好深入探索 ASP.NET Core 技术家族的世界。

# 索引

## A

*   `AddAsync()` 方法
*   `AddAuthentication()` 方法
*   `AddControllersWithViews()` 方法
*   `AddCors()` 方法
*   `AddDbContext()` 方法
*   `AddEntityFrameworkStores()` 方法
*   `AddIdentity()` 方法
*   `AddJwtBearer()` 方法
*   `Add()` 方法
*   `AddModelError()` 方法
*   `AddNewtonsoftJson()` 方法
*   `AddPageRoute()` 方法
*   `AddRange()` 方法
*   `AddRazorPages()` 方法
*   `AddRazorPagesOptions()` 方法
*   `AddScoped()` 方法
*   `AddServerSideBlazor()` 方法
*   `AddSingleton()` 方法
*   `AddToRoleAsync()` 方法
*   Ajax
*   Angular SPA
*   添加员工、国家和用户
*   `app.module.ts` 文件
*   ASP.NET Core 应用程序
    *   启用 CORS
    *   运行 Web API
    *   Web API
*   删除现有员工
*   显示员工列表
*   添加成员和构造函数
*   `@Component()` 装饰器
*   创建组件
*   事件处理程序
*   标记
*   `ngOnInit()` 方法
*   `selectAll()` 方法
*   骨架
*   编辑文件，Visual Studio
*   插入新员工
    *   构造函数
    *   导入类
*   列表页面
    *   `ngOnInit()` 方法
    *   `save_click()` 事件处理程序方法
*   集成应用程序
    *   调用安全 Web API
    *   调用 Web API
    *   构造函数
    *   创建服务
    *   `delete()` 方法
    *   `@Injectable()` 装饰器
    *   `insert()` 方法
    *   `selectAll()` 方法
    *   `selectByID()` 方法
    *   `update()` 方法
    *   模块
    *   项目创建
    *   路由
    *   运行应用程序
*   SignInComponent
*   注销组件
*   更新现有员工
*   `AppDbContext` 类
*   `AppIdentityDbContext` 类
*   `AppIdentityRole` 类
*   `AppIdentityUser` 类
*   应用程序架构
    *   员工管理器
    *   JSON 格式
    *   存储库角色
    *   RESTful 服务
*   应用程序启动与配置
    *   代码
    *   `Configure()` 方法
    *   `ConfigureServices()` 方法
    *   部件
    *   `Startup.cs` 文件
    *   任务
*   `AppMessage` 类
*   `AppSettings.json` 文件
*   ASP.NET Core
    *   特性
    *   框架
    *   层
    *   MVC
    *   Razor Pages
    *   Web API
*   ASP.NET Core Identity
    *   身份验证/授权中间件
    *   CRUD Razor 组件
    *   `IdentityDbContext`
    *   初始登录提示与配置
    *   `List.razor`
    *   `OnGetAsync()` 页面处理程序
    *   基于策略的授权
    *   `Register.cs`/`SignIn.cs` 文件
    *   用户名和注销按钮
    *   `_ViewImports.cshtml`
*   ASP.NET Core Identity，MVC
    *   `AccessDeniedPath` 属性
    *   身份验证
    *   授权中间件
    *   `ConfigureServices()` 方法
    *   跨站请求伪造，防护
    *   数据库表
    *   定义
    *   安全控制器
    *   `SignIn()` 操作
    *   登录页面
    *   `@model` 指令
    *   `SignIn()` 操作
    *   `SignIn.cshtml`
    *   `SignIn` 模型类
    *   注销
    *   用户注册页面
        *   `AppIdentityRole` 对象
        *   `AppIdentityUser`
        *   创建
        *   表单字段
        *   表单标签助手
        *   `Register()` 操作
        *   `Register` 类
        *   `Register.cshtml`
*   ASP.NET Core Identity，Razor Pages
    *   身份验证
    *   数据库表
    *   `OnPostAsync()` 页面处理程序
    *   安全子文件夹
    *   登录页面
    *   `OnPostAsync()` 页面处理程序
    *   `SignIn` 类
    *   `SignIn.cshtml`
    *   `SignInData` 公共属性
    *   `SignInManager<TUser>` 变量
    *   注销
    *   用户注册页面
        *   代码
        *   创建
        *   `OnPostAsync()` 页面处理程序
        *   `Register.cshtml`
        *   `RegisterData` 属性
        *   变量
*   `asp-route-id` 属性
*   Azure 应用服务
    *   访问员工管理器
    *   应用程序性能
    *   连接字符串
    *   CRUD 操作
    *   部署
    *   托管计划
    *   名称
    *   PaaS 模型
    *   发布
    *   资源组
    *   订阅
    *   Web 应用程序
*   Azure Cosmos DB
*   Azure SQL 数据库
    *   优势
    *   员工管理器（参见员工管理器，Azure）
    *   `EmployeeManagerController`
    *   数据库连接字符串
    *   `Update()` 方法
    *   获取员工记录
    *   防火墙服务器
    *   新建页面，创建
    *   概览页面
    *   门户
    *   服务器管理工作室
    *   指定设置
*   B

## B

*   `BadRequest()` 方法
*   Blazor
    *   客户端
    *   显示列表
    *   添加 Razor 组件
    *   `@code` 块
    *   `@foreach` 循环
    *   `@inject` 指令
    *   路由/注入服务
*   员工管理器
*   框架
*   托管模型
*   新建应用程序，创建
*   Razor 组件
    *   DOM
    *   生命周期方法
    *   服务器端
    *   模板
*   C

## C

*   客户端创建，Web API
    *   ASP.NET Core Identity
    *   CRUD 操作
    *   `EmployeeManager.ApiClient` 项目
    *   `EmployeeManagerController`
    *   员工列表
*   删除现有员工
*   获取员工
    *   `FillCountriesAsync()` 辅助方法
    *   `GetAsync()` 方法
*   `HttpClient` 类
*   `ListAsync()` 操作
*   `List.cshtml` 内容
*   插入新员工
    *   `BeginForm()`
    *   `DropDownListFor()`
    *   表单字段
*   `InsertAsync()` 操作
*   `Serialize()` 方法
*   `ValidationMessageFor()`
*   运行应用程序
*   `UpdateAsync()` 操作
*   更新视图
*   视图模型类
*   `WebApiConfig` 类
*   客户端验证
*   `@Component()` 装饰器
*   `ConfigureApplicationCookie()` 方法
*   `Configure()` 方法
*   `ConfigureServices()` 方法
*   `ConfirmDelete()` 操作
*   Cosmos DB
    *   身份验证和授权
    *   创建/管理账户
    *   EF Core 提供程序
    *   `AppDbContext`
*   CRUD 操作
*   员工管理器（参见员工管理器，Cosmos DB）
*   `SecurityController`（参见 `SecurityController`）
*   国家实体类
*   `CreateAsync()` 方法
*   `CreateDatabaseIfNotExistsAsync()` 方法
*   `CreatedAtAction()` 方法
*   `CreateDocumentAsync()` 方法
*   `CreateDocumentCollectionIfNotExistsAsync()` 方法
*   `CreateDocumentCollectionUri()` 方法
*   `CreateDocumentQuery()` 方法
*   跨平台框架
*   跨站请求伪造 (CSRF)
*   CRUD 操作
    *   Cosmos DB
        *   `AppDbContext`
        *   数据库创建
        *   数据资源管理器
        *   删除员工项目
        *   `Update()` 操作
    *   MongoDB
        *   `[BsonId]/[BsonElement]` 特性
        *   删除员工
        *   插入新员工
        *   `MongoClient`
        *   检索员工列表
        *   更新员工

## D

*   `DbContext` 类
*   `Delete()` 操作
*   `DeleteAsync()` 操作
*   删除现有员工
*   依赖注入 (DI)
*   部署
    *   配置设置
    *   连接设置
    *   数据库连接字符串
*   EmployeeManager（参见 EmployeeManager 站点）
    *   将 Employee Manager 部署到 IIS
    *   IIS 站点
    *   目标 SQL Server 数据库
*   文档对象模型 (DOM)

## E

*   EF Core 模型
    *   创建 `EmployeeStProcRepository`
    *   `FromSqlRaw()` 方法
    *   `ICountryRepository` 接口
    *   `IEmployeeRepository` 接口
    *   注册仓库
    *   `SelectAll()` 实现
    *   `SelectByID()` 方法
    *   `Update()` 方法
*   `Employee` 实体类
*   创建 `EmployeeManager.Api`
*   Employee Manager 应用程序
    *   添加新员工
    *   Angular
    *   Blazor
    *   CRUD 操作
    *   部署
    *   编辑现有员工
    *   删除员工
    *   员工列表
    *   功能特性
    *   CRUD 操作
    *   部署
    *   框架
    *   HTML
    *   用户认证
    *   GitHub 仓库
    *   HTML 表单渲染
    *   插入操作
    *   JavaScript 库和框架
    *   jQuery
    *   MongoDB
    *   MVC
    *   Razor Pages
    *   运行
    *   请求确认
    *   登录页面
    *   注销
    *   表格
        *   连接详情
        *   数据源
        *   数据类型
        *   编辑器
        *   Northwind 数据库
        *   结构
        *   测试连接
    *   用户认证
    *   用户注册页面
    *   验证错误
    *   Web API
    *   Web 应用程序
*   Employee Manager, Azure
    *   `AddScoped()` 方法
    *   `Country` 模型类
    *   CRUD 操作
    *   `delete()` 方法
    *   创建 `EmployeeRepository`/`CountryRepository`
    *   `IEmployeeRepository`/`ICountryRepository` 接口
    *   `Insert()` 方法
    *   MVC 版本
    *   `selectAll()` 方法
    *   `selectByID()` 方法
    *   `Update()` 方法
*   `EmployeeManagerController` 类
*   Employee Manager, Cosmos DB
    *   连接详情
    *   `country` 类 `[JsonProperty]` 特性
    *   差异
    *   `EmployeeManagerController`
        *   账户详情
        *   数据库和集合
    *   删除确认页面
    *   获取文档
    *   `FillCountries()` 方法
    *   插入新员工
    *   更新现有员工
    *   JSON 文档
    *   `Microsoft.Azure.DocumentDB.Core` 客户端库
*   `EmployeeManager.Mvc`
*   EmployeeManager 站点
    *   CRUD 操作
    *   输出文件，发布操作
    *   发布设置
    *   发布目标
    *   Web Deploy
    *   Web 发布活动窗口
*   创建 Employees Web API
    *   `delete()` 操作
    *   `EmployeesController`
    *   `Get()` 操作
    *   `Get(id)` 返回
    *   JSON
    *   `Post()` 操作
*   添加项目
*   `Put()` 操作
*   `EnsureCreated()` 方法
*   Entity framework core 模型
    *   `DbContext` 类
    *   `DbSet`
    *   定义
    *   实体类
    *   映射
    *   属性
*   Entity framework core 模型和仓库
    *   `AppDbContext`
    *   `CountryRepository`
    *   CRUD 操作
    *   `IEmployeeRepository`/`ICountryRepository` 接口
*   `ErrorModel` 类
*   `ExecuteNonQuery()` 方法

## F

*   `FillCountries()` 辅助方法
*   `FillCountries()` 方法
*   `FindAsync()` 异步方法
*   `Find()` 方法
*   `forEach()` 方法
*   `forRoute()` 方法

## G

*   `GenerateJWT()` 方法
*   `GetAsync()` 操作
*   `GetCollection()` 方法
*   `GetConnectionString()` 方法
*   `GetDatabase()` 方法
*   `getItem()` 方法
*   `GetValue()` 方法

## H

*   `hasOwnProperty()` 方法
*   托管代码，GitHub 仓库
    *   更新对话框
*   Employee Manager
    *   GitHub 选项
    *   HelloWorldMVC
    *   源代码管理
    *   团队资源管理器窗口
    *   Visual Studio 项目
*   `HttpContext.SignInAsync()` 方法

## I

*   `@Injectable()` 装饰器
*   `insert_click()` 方法
*   插入新员工
    *   `@bind-Value` 特性
    *   `BirthDate` 和 `HireDate` 属性
    *   `@code` 块
    *   创建数据录入
    *   字段和验证
    *   `<InputSelect>` 组件
    *   `<InputTextArea>` 组件
    *   路由/注入仓库
*   Internet 信息服务 (IIS)
*   `IsDevelopment()` 方法

## J, K

*   jQuery
    *   向项目添加库
    *   Ajax
*   创建 ASP.NET Core Web 应用程序
*   CRUD 操作
*   定义
*   显示员工列表
    *   添加 HTML 标记
    *   添加脚本块
    *   回调函数
*   `GetAsync()` 操作
*   属性
*   `ready()` 方法
*   删除员工
    *   `EmployeeManagerController`
*   员工和国家/地区 Web API
    *   `CountriesController`
    *   CRUD 操作
    *   `DeleteAsync()` 操作
    *   `GetAsync()` 操作
    *   `PostAsync()` 操作
    *   `PutAsync()` 操作
*   插入新员工
    *   配置属性
    *   填充国家/地区下拉列表
    *   标记
*   `PostAsync()` 操作
*   验证规则
*   基于 JWT 的认证
    *   `[Authorize]` 特性
    *   `ConfigureServices()` 方法
    *   启用和配置
    *   操作
    *   组成部分
    *   `SignIn()` 操作
    *   注销应用程序
    *   创建用户账户
    *   存储用户数据
*   更新现有员工
    *   隐藏表单字段
    *   `PutAsync()` 操作
*   `JSON.stringify()` 方法
*   JSON Web Token（JWT）身份验证系统

## L

*   `_Layout.cshtml` 文件
*   `List()` 操作

## M

*   `MapControllerRoute()` 方法
*   `MapRazorPages()` 方法
*   `Microsoft.EntityFrameworkCore.SqlServer`
*   模型-视图-控制器（MVC）
    *   现有员工，删除
        *   操作
        *   `ConfirmDelete()` 操作
        *   `delete()` 操作
        *   `Delete.cshtml`
    *   现有员工，更新
        *   `EmployeeID`
        *   第一个操作
        *   第二个操作
        *   Update 视图
    *   员工列表
        *   `delete()` 操作
        *   显示
        *   `EmployeeManager`
        *   `List()` 操作
        *   列表视图
        *   `TempData`
        *   `Update()` 操作
    *   新员工
        *   国家/地区下拉列表
        *   `FirstName` 属性
        *   表单字段
        *   `insert()` 操作
        *   `Insert.cshtml`
        *   插入
        *   `IsValid` 属性
        *   `Message` 属性
        *   POST 方法
        *   保存按钮
        *   `ViewBag` 的 `Countries` 属性
*   模型-视图-控制器（MVC）模式
    *   `AppMessage` 类
    *   组件
    *   `ConfigureServices()` 方法
    *   控制器类
    *   “Hello World”项目
    *   `Index.cshtml` 文件
    *   索引视图
    *   模型文件夹
    *   名称和位置，规范
    *   .NET 框架类型
    *   新项目，创建
    *   项目模板
    *   解决方案资源管理器
    *   `UseEndpoints()` 方法
*   模型-视图-视图模型（MVVM）
*   MongoDB
    *   CRUD 操作
    *   安装文件夹
    *   MSI/ZIP 文件

## N

*   `navigate()` 方法
*   `NavigationManager` 对象
*   `@NgModule()` 装饰器
*   `ngOnInit()` 方法
*   `NoContent()` 方法
*   Northwind 数据库，安装
*   NuGet 包

## O

*   `OnGet()` 方法
*   `OnInitialized()` 生命周期方法
*   `OnModelCreating()` 方法
*   `OnParametersSet()` 重写方法
*   `OnPostAsync()` 方法
*   `OnSaveClick()` 方法

## P, Q

*   `PasswordSignInAsync()` 方法
*   平台即服务（PaaS）模型
*   `PostAsync()` 操作
*   POST `Insert()` 操作
*   `PutAsync()` 操作

## R

*   Razor Pages
    *   `AppDbContext` 类
    *   应用程序配置，启动
    *   `Configure()` 方法
    *   默认页面
    *   `Error.cshtml`
    *   错误页面
    *   参数
    *   路由相关配置
*   ASP.NET Core Web 应用程序
    *   类生成
    *   客户端验证
    *   `Countries` 类
    *   数据注解
    *   EF Core 模型
    *   EF Core 脚手架命令
    *   `EmployeeManager` 文件夹
    *   `Employees` 类
    *   现有员工，删除
        *   确认
        *   `Delete.cshtml`
        *   `OnPost()` 页面处理程序
    *   现有员工，更新
        *   布尔属性
        *   `FillCountries()` 方法
        *   `Find()` 方法
        *   `OnGet()` 页面处理程序
        *   `OnPost()` 页面处理程序
        *   `Update.cshtml` 文件
        *   `UpdateModel` 成员
    *   员工列表
        *   添加
        *   定位点标记帮助程序
        *   `Employees` 属性
        *   超链接
        *   `List.cshtml`
        *   `ListModel` 类
        *   `@page` 指令
    *   新员工
        *   `Add()` 方法
        *   `asp-for` 属性
        *   `Countries` 属性
        *   `Employee` 属性
        *   表单字段
        *   表单标记帮助程序
        *   `Insert.cshtml`
        *   插入
        *   `OnGet()` 页面处理程序
        *   `OnPost()` 页面处理程序
        *   `@page` 指令
        *   `SaveChanges()` 方法
    *   `OnModelCreating()` 方法
    *   选项
    *   页面创建
    *   运行，应用程序
*   Razor Pages，ASP.NET Core
    *   `AppMessage` 类
    *   `Configure()` 方法
    *   `HelloWorldRazorPages` 项目
    *   `Index.cshtml`
    *   `MapRazorPages()` 方法
    *   MVVM
    *   `OnGet()` 方法
    *   解决方案资源管理器
    *   ViewModel
*   `ready()` 方法
*   重新部署
*   `RedirectToAction()` 方法
*   `RedirectToPage()` 方法
*   `Register()` 操作
*   关系数据库管理系统（RDBMS）
    *   Cosmos DB
    *   功能
    *   MongoDB
    *   SQL
*   `Remove()` 方法
*   `@RenderBody()` 方法
*   `ReplaceDocumentAsync()` 方法
*   `ReplaceOne()` 方法
*   `RoleExistsAsync()` 方法
*   `RoleManager` 类

## S

*   `SaveChangesAsync()` 方法
*   `SaveChanges()` 方法
*   `save_click()` 事件处理程序方法
*   `SecurityController`
    *   `[Authorize]` 属性
    *   新用户帐户，创建
    *   登录用户
*   `selectAll()` 方法
*   `selectByID()` 方法
*   `setRequestHeader()` 方法
*   SignalR
*   `SignInAsync()` 方法
*   `SignIn()` 方法
*   简单对象访问协议（SOAP）
*   单页应用程序（SPA）
*   SQL Server Management Studio
*   启动类构造函数
*   结构化查询语言（SQL）
*   `subscribe()` 方法
*   `System.ComponentModel.DataAnnotations`

## T

*   `ToListAsync()` 方法
*   `ToList()` 方法

## U

*   `Update()` 操作
*   更新现有员工
    *   `<EditForm>` 组件
    *   页面路由
    *   `[Parameter]` 属性
*   `UpdateOne()` 方法
*   `UseAuthentication()` 方法
*   `UseCors()` 方法
*   `UseCosmos()` 方法
*   `UseDeveloperExceptionPage()` 方法
*   `UseEndpoints()` 方法
*   `UseExceptionHandler()` 方法
*   `UseRouting()` 方法
*   `UseStaticFiles()` 方法
*   `UseStatusCodePagesWithReExecute()` 方法

## V

*   `_ViewImports.cshtml` 文件
*   `_ViewImports` 文件
*   `View()` 方法
*   `_ViewStart.cshtml` 文件

## W, X, Y, Z

*   Web API 项目
    *   `Configure()` 方法
    *   控制器类
    *   `Get()` 操作
    *   JSON 格式
    *   `MapControllers()` 方法
    *   NuGet 包
    *   RESTful 服务
*   WebAssembly
*   Web 服务描述语言（WSDL）