# 更新 AutoLotMVC_Core2 以使用 AutoLotAPI_Core2

就像你将 CarLotMVC ASP.NET MVC 站点更新为使用 CarLotWebAPI 一样，现在你将更新 AutoLotMVC_Core2 以使用 AutoLotAPI_Core2 服务作为后端数据访问层，而不是 AutoLotDAL_Core2。

## 复制并添加 AutoLotMVC_Core2 应用程序

将 AutoLotMVC_Core2 项目文件夹（来自第 33 章）复制到 AutoLotAPI_Core2 解决方案文件夹中。通过右键单击解决方案并选择“添加”>“现有项目”将其添加到解决方案中。将 AutoLotAPI_Core2 和 AutoLotMVC_Core2 项目都设置为启动项目，按此顺序。通过右键单击解决方案，选择“设置启动项目”，并调整打开的对话框以匹配图 34-7 来执行此操作。

![A340876_8_En_34_Fig7_HTML.jpg](img/A340876_8_En_34_Fig7_HTML.jpg)

图 34-7. 设置多个启动项目

## 从 AutoLotMVC_Core2 中移除 AutoLotDAL_Core2

你不再需要引用 AutoLotDAL_Core2，但你仍然需要访问 AutoLotDAL_Models 中的模型。通过展开 AutoLotMVC_Core2 项目下的`Dependencies\Projects`节点来移除对 AutoLotDAL_Core2 的引用。

## 更新 Program.cs

打开`Program.cs`，并移除初始化数据库的代码。完成后的`Main()`方法将如下所示：

```csharp
public static void Main(string[] args)
{
    var webHost = BuildWebHost(args);
    webHost.Run();
}
```

同时，移除多余的`using`语句。完成后你只需要以下两个：

```csharp
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
```

## 更新 Startup.cs

打开`Startup.cs`。在`ConfigureServices()`方法中，移除初始化`AutoLotContext`的代码，并移除将`InventoryRepo`添加到 DI 容器的代码行。完成后的方法将如下所示：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
}
```

你还需要移除引用`AutoLotDAL_Core2`数据库的两个`using`语句，并移除两个`EntityFrameworkCore using`语句。移除以下`using`语句：

```csharp
using AutoLotDAL_Core2.EF;
using AutoLotDAL_Core2.Repos;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
```

## 更新设置文件

你不再需要在`appsettings.Development.json`文件中使用连接字符串。打开该文件，删除`ConnectionStrings`节点，并将其替换为 AutoLotAPI_Core2 服务的基础 URL。你的文件将类似于这样（你的端口会不同）：

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  },
  "ServiceAddress":"http://localhost:51714/api/Inventory"
}
```

要确认你的端口，请打开 AutoLotAPI_Core2 服务的`launchSettings.json`文件。确定你将使用 IIS 还是 Kestrel 进行测试，并选择相应的端口。

## 创建新的 InventoryController

你将从头开始构建新的`InventoryController`。删除现有的`InventoryController.cs`类，并创建一个同名的新类。在文件顶部添加以下`using`语句：

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using AutoLotDAL_Core2.Models;
using Microsoft.Extensions.Configuration;
using Newtonsoft.Json;
```

### 创建构造函数

接下来，将类设为 public 并继承自`Controller`。添加一个私有变量来保存服务的 URL，以及一个接受`IConfiguration`类实例的构造函数。使用`IConfiguration`实例从设置文件中获取基础 URL。以下是目前的类：

```csharp
public class InventoryController : Controller
{
    private readonly string _baseUrl;
    public InventoryController(IConfiguration configuration)
    {
        _baseUrl = configuration.GetSection("ServiceAddress").Value;
    }
}
```

### 创建 GetInventoryRecord() 方法

接下来，你将创建一个私有辅助方法，用于从服务获取单个库存记录。代码将创建一个新的`HttpClient()`并调用 AutoLotAPI_Core2 中`InventoryController`的`GetInventory()`方法。如果调用成功，JSON.NET 将用于从返回的 JSON 创建一个`Inventory`记录实例。如果调用不成功，该方法返回 null。以下是完整的方法：

```csharp
private async Task<Inventory> GetInventoryRecord(int id)
{
    var client = new HttpClient();
    var response = await client.GetAsync($"{_baseUrl}/{id}");
    if (response.IsSuccessStatusCode)
    {
        var inventory = JsonConvert.DeserializeObject<Inventory>(await response.Content.ReadAsStringAsync());
        return inventory;
    }
    return null;
}
```

### 创建 Index() 操作

`Index()`操作方法创建一个新的`HttpClient`并调用服务上的默认 HTTP GET 方法。该方法如下所示：

```csharp
public async Task<IActionResult> Index()
{
    var client = new HttpClient();
    var response = await client.GetAsync(_baseUrl);
    if (response.IsSuccessStatusCode)
    {
        var items = JsonConvert.DeserializeObject<List<Inventory>>(
            await response.Content.ReadAsStringAsync());
        return View(items);
    }
    return NotFound();
}
```

如果你选择使用利用`InventoryViewComponent`的版本，则将`Index()`操作方法更新为：

```csharp
public async Task<IActionResult> Index()
{
    return View("IndexWithViewComponent");
}
```

无论哪种方式，你都需要更新`InventoryViewComponent`，因为当前版本仍然引用 AutoLotDAL_Core2 项目。

### 更新 InventoryViewComponent

`InventoryViewComponent.cs`类也需要更新为使用 RESTful 服务，而不是 AutoLotDAL_Core2。首先将`using`语句更新为以下内容：

```markdown
接下来，更新构造函数以接收 `IConfiguration` 实例并获取根 URL，就像你为 `InventoryController` 所做的那样。以下是更新后的代码：

```csharp
private readonly string _baseUrl;
public InventoryViewComponent(IConfiguration configuration)
{
    _baseUrl = configuration.GetSection("ServiceAddress").Value;
}
```

最后，更新 `InvokeAsync()` 方法，使用 `HttpClient` 类的新实例获取要传递到分部视图中的 `Inventory` 记录列表：

```csharp
public async Task InvokeAsync()
{
    var client = new HttpClient();
    var response = await client.GetAsync(_baseUrl);
    if (response.IsSuccessStatusCode)
    {
        var items = JsonConvert.DeserializeObject<List<Inventory>>(await response.Content.ReadAsStringAsync());
        return View("InventoryPartialView", items);
    }
    return new ContentViewComponentResult("Unable to return records.");
}
```

## 创建 `Details()` 操作

下一步是添加 `Details()` 操作方法。它首先检查是否传入了 `id` 参数，如果没有，则返回 `BadRequest()`。如果存在 ID，则使用 `GetInventoryRecord()` 方法返回包含 `Inventory` 记录的 `Details.cshtml` 视图，或者如果 `GetInventoryRecord()` 方法返回的值为 null，则返回 `NotFound()`。添加以下代码：

```csharp
public async Task Details(int? id)
{
    if (id == null)
    {
        return BadRequest();
    }
    var inventory = await GetInventoryRecord(id.Value);
    return inventory != null ? (IActionResult) View(inventory) : NotFound();
}
```

## 添加 `Create()` 操作方法

第一个 `Create()` 操作方法与前一个版本相同。

```csharp
// GET: Inventory/Create
public IActionResult Create()
{
    return View();
}
```

HTTP POST 版本的 `Create()` 方法会检查模型状态，然后使用 `HttpClient` 的新实例向服务提交 POST 请求。如果成功，该方法会重定向到 `Index()` 操作方法。如果不成功，用户将返回到 `Create.cshtml` 视图以更正任何错误。

```csharp
// POST: Inventory/Create
// 为防止过度发布攻击，请启用要绑定的特定属性，有关
// 更多详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=317598。
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Create([Bind("Make,Color,PetName")] Inventory inventory)
{
    if (!ModelState.IsValid) return View(inventory);
    try
    {
        var client = new HttpClient();
        string json = JsonConvert.SerializeObject(inventory);
        var response = await client.PostAsync(_baseUrl,
            new StringContent(json, Encoding.UTF8, "application/json"));
        if (response.IsSuccessStatusCode)
        {
            return RedirectToAction(nameof(Index));
        }
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $"无法创建记录: {ex.Message}");
    }
    return View(inventory);
}
```

## 添加 `Edit()` 操作方法

HTTP GET 版本的 `Edit()` 操作方法会检查是否向该方法传入了 ID，如果是，则使用 `GetInventoryRecord()` 方法获取 `Inventory` 实例并将其传递到 `Edit.cshtml` 视图中。该方法如下所示：

```csharp
// GET: Inventory/Edit/5
public async Task Edit(int? id)
{
    if (id == null)
    {
        return BadRequest();
    }
    var inventory = await GetInventoryRecord(id.Value);
    return inventory != null ? (IActionResult)View(inventory) : NotFound();
}
```

HTTP POST 版本的 `Edit()` 操作方法操作方式与 `Create()` 操作方法基本相同，不同之处在于它向服务创建了一个 PUT 请求。完整代码如下所示：

```csharp
// POST: Inventory/Edit/5
// 为防止过度发布攻击，请启用要绑定的特定属性，有关
// 更多详细信息，请参阅 http://go.microsoft.com/fwlink/?LinkId=317598。
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Edit(int id, [Bind("Make,Color,PetName,Id,Timestamp")] Inventory inventory)
{
    if (id != inventory.Id) return BadRequest();
    if (!ModelState.IsValid) return View(inventory);
    var client = new HttpClient();
    string json = JsonConvert.SerializeObject(inventory);
    var response = await client.PutAsync($"{_baseUrl}/{inventory.Id}",
        new StringContent(json, Encoding.UTF8, "application/json"));
    if (response.IsSuccessStatusCode)
    {
        return RedirectToAction(nameof(Index));
    }
    return View(inventory);
}
```

## 添加 `Delete()` 操作方法

GET 版本的 `Delete()` 操作方法的工作方式与 GET 版本的 `Edit()` 操作方法非常相似，如下所示：

```csharp
// GET: Inventory/Delete/5
public async Task Delete(int? id)
{
    if (id == null)
    {
        return BadRequest();
    }
    var inventory = await GetInventoryRecord(id.Value);
    return inventory != null ? (IActionResult)View(inventory) : NotFound();
}
```

POST 版本使用 Json.NET 将 `Timestamp` 属性转换为字符串，以便将其添加到路由中。然后它使用 `HttpClient` 创建一个 DELETE 请求。如果一切成功，用户将被重定向到 `Index` 操作方法。

```csharp
// POST: Inventory/Delete/5
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Delete([Bind("Id,Timestamp")] Inventory inventory)
{
    var client = new HttpClient();
    var timeStampString = JsonConvert.SerializeObject(inventory.Timestamp);
    HttpRequestMessage request =
        new HttpRequestMessage(HttpMethod.Delete, $"{_baseUrl}/{inventory.Id}/{timeStampString}");
    await client.SendAsync(request);
    return RedirectToAction(nameof(Index));
}
```

## 完成 AutoLotMVC_Core2 的迁移

对 `AutoLotMVC_Core2` 所做的更改（使其使用 RESTful 服务而不是 `AutoLotDAL_Core2`）与你在第 30 章中所做的练习类似。许多相同的代码可用于与 `CarLotAPI` 项目通信，而不是 `AutoLotAPI_Core2`。

#### 源代码

你可以在下载文件的 `Chapter` `34` 目录中找到组合的 `AutoLotAPI_Core2` 和 `AutoLotMVC_Core2` 解决方案。

## 总结

本章通过构建一个 RESTful 服务，完成了你对 ASP.NET Core 的探索。创建解决方案后，你检查了 Web API 2.2 和 ASP.NET Core 之间在第 33 章中未涵盖的其他差异。

接下来，你构建了 `AutoLotAPI_Core2` 应用程序来处理 `Inventory` 记录的 CRUD 操作。将连接字符串添加到 `appsettings.development.json` 后，你更新了 `Startup.cs` 和 `Program.cs` 文件。你添加了 `AutoLotExceptionFilter` 来处理应用程序操作方法中的异常，并将该过滤器注册到 MVC 框架中。

然后，你使用内置脚手架添加了 `InventoryController`，并更新了控制器以使用 `InventoryRepo` 而不是 `AutoLotContext`。最后，你更新了 `AutoLotMVC_Core2` 以调用 `AutoLotAPI_Core2` 服务的 URL，并使用 JSON.NET 来序列化和反序列化记录。

## 索引

### A

抽象流类

- `FileStream`

- 成员

- `System.IO.Stream` 类

`Activator.CreateInstance()` 方法

Active Data Objects (ADO) — 参见 ADO.NET

`AddComplete()` 方法

`Add()` 方法

`AddOne()` 方法

ADO.NET

- AutoLot 数据库 — 参见 AutoLot

- 批量复制，`SqlBulkCopy` — 参见 SqlBulkCopy

- 核心命名空间

- 连接层

  - `AutoLotDataReader`

  - 命令对象

  - 连接对象

  - 连接字符串生成器对象

  - 数据读取器对象

- 控制台应用程序

- 构造函数

- 数据库事务

  - AutoLot

  - `Connection` 属性

  - `DBTransaction`

  - `IDbTransaction` 接口

  - `InventoryDAL`

  - `Rollback()`

  - 保存点

  - 测试

- 数据提供程序

  - 应用程序配置文件

  - 优点

  - 核心对象

  - 数据提供程序工厂 — 参见数据提供程序工厂模型

  - DBMS