# 在示例应用程序中，当你拉取一条 `Inventory` 记录时，需要剥离所有相关对象。`AutoMapper` 可以创建相同类型的新实例，这正是你接下来要做的。在 `InventoryController.cs` 中添加一个构造函数，并在该构造函数中加入以下代码：

```csharp
public InventoryController()
{
    Mapper.Initialize(
        cfg =>
        {
            cfg.CreateMap<Inventory, Inventory>()
                .ForMember(x => x.Orders, opt => opt.Ignore());
        });
}
```

这段代码创建了 `Inventory` 类型与其自身（或 `Inventory` 类型集合）之间的映射，并忽略了 `Orders` 属性。要将一个 `Inventory` 实例转换为新实例（或 `List<Inventory>` 实例），可以使用以下代码（其中 `inventory` 和 `inventories` 是原始项）：

```csharp
var newInv = Mapper.Map<Inventory, Inventory>(inventory)
var newList = Mapper.Map<List<Inventory>, List<Inventory>>(inventories)
```

> **注意**
> 本章篇幅有限，无法深入探讨 `AutoMapper`，但它是 .NET 开发者广泛使用的活跃工具。你应该考虑将其加入标准工具箱。更多信息（包括文档和示例）可在项目主页 [`http://automapper.org`](http://automapper.org) 找到。

## 获取库存数据

现在基础已经就绪，是时候更新 `InventoryController` 来执行实际工作了。首先为库存仓库添加一个类级变量。

```csharp
private readonly InventoryRepo _repo = new InventoryRepo();
```

删除（或注释掉）之前创建的两个示例方法，并用以下代码替换：

```csharp
// GET: api/Inventory
[HttpGet, Route("")]
public IEnumerable<Inventory> GetInventory()
{
    var inventories = _repo.GetAll();
    return Mapper.Map<List<Inventory>, List<Inventory>>(inventories);
}

// GET: api/Inventory/5
[HttpGet, Route("{id}", Name = "DisplayRoute")]
[ResponseType(typeof(Inventory))]
public async Task<IHttpActionResult> GetInventory(int id)
{
    Inventory inventory = _repo.GetOne(id);
    if (inventory == null)
    {
        return NotFound();
    }
    return Ok(Mapper.Map<Inventory, Inventory>(inventory));
}
```

第一个方法从数据库中获取所有 `Inventory` 记录并返回一个列表。该列表将根据客户端以 XML 或 JSON 格式返回。Chrome 和 Firefox 以 XML 格式返回数据，而 Edge 和 Fiddler 以 JSON 格式返回数据。接下来我将介绍 Fiddler。路由名称稍后将在控制器中使用。

第二个方法查找特定的库存记录，如果未找到则返回 HTTP 404（未找到）。如果找到，则返回 HTTP 200（成功）并将记录作为内容。

## 添加 `Dispose()` 方法

在控制器的 `Dispose()` 方法中释放仓库，如下所示：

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

## 使用 Fiddler

Fiddler 是 Progress 软件公司提供的一款免费工具，用于创建和监控 Web 请求。它在测试 Web API 应用程序时非常有用，支持所有需要测试的 HTTP 动词（GET、POST、PUT 和 DELETE）。可从 [`www.telerik.com/fiddler`](http://www.telerik.com/fiddler) 下载。

安装 Fiddler 后，打开主窗口。在主窗口中，单击 Compose 按钮。你将看到输入请求 URI 和类型的位置。选择 Get 并输入应用程序的 URI（本例中为 `http://localhost:60710/api/Inventory`）。如图 30-4 所示。

![A340876_8_En_30_Fig4_HTML.jpg](img/A340876_8_En_30_Fig4_HTML.jpg)

**图 30-4.** 使用 Fiddler 测试获取所有库存操作

运行应用程序后，单击 Execute 按钮，然后在左侧窗口中定位请求。双击该请求，即可在右侧窗口中看到调用结果。你可以选择 XML 或 JSON 格式，检查标头，并查看请求和响应的所有方面。如图 30-5 所示。

![A340876_8_En_30_Fig5_HTML.jpg](img/A340876_8_En_30_Fig5_HTML.jpg)

**图 30-5.** 检查 Web API 应用程序的响应

本章后续部分将使用 Fiddler。

## 更新库存记录（HttpPut）

在 HTTP 中更新记录通过 `HttpPut` 调用实现。在此示例中，我通过 JSON 传递要更新的记录的 `ID` 和一个 `Inventory` 实例。Web API 使用模型绑定（类似于 Web Forms）根据客户端在消息正文中发送的值创建 `Inventory` 类的实例。

创建一个接受 `id` 和 `Inventory` 对象的 `PutInventory()` 方法。代码如下所示，后续将进行讨论：

```csharp
[HttpPut, Route("{id}")]
[ResponseType(typeof(void))]
public IHttpActionResult PutInventory(int id, Inventory inventory)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    if (id != inventory.Id)
    {
        return BadRequest();
    }
    try
    {
        _repo.Save(inventory);
    }
    catch (Exception ex)
    {
        //生产应用程序应在此处做更多处理
        throw;
    }
    return StatusCode(HttpStatusCode.NoContent);
}
```

在操作方法的主体中，首先检查 `ModelState` 是否有效。如果无效，则返回 `HttpBadRequest`（400）。如果有效，该方法会检查通过 URL 传入的 `id` 参数值是否与（消息正文中的）`Inventory` 记录的 `Id` 匹配。这有助于减少（但不能消除）恶意用户的 URL 篡改。然后代码尝试保存记录，如果成功则返回 HTTP 204（无内容）。如果出现异常，此示例仅将其返回给客户端。在生产应用程序中，你需要相应地处理所有异常。

## 设置数据初始化器

在测试数据库更改之前，明智的做法是使用数据初始化器在每次运行应用程序时重新创建数据库。虽然这会增加应用程序的启动时间，但能确保开发过程中体验的一致性。

打开 `Global.asax.cs`，在文件顶部添加以下 `using` 语句：

```csharp
using System.Data.Entity;
using AutoLotDAL.EF;
```

现在，在 `Application_Start()` 方法中添加以下代码行：

```csharp
Database.SetInitializer(new MyDataInitializer());
```

## 测试 Put 方法

打开 Fiddler，在 Compose 屏幕中输入 URI（例如 `http://localhost:60710/api/Inventory/5`），选择 Put 作为方法，并在顶部框中添加以下内容：

```
Content-Type: application/json
```

在底部框中，添加要更新的记录的 JSON。请记住，由于启用了并发检查，你需要有效的 ID 和时间戳值才能成功测试。

> **注意**
>
> 获取 JSON 最简单的方法是使用 Fiddler 执行 Get 测试，双击响应，然后在结果窗格中选择 TextView。将结果复制到 Put 请求的请求正文中。

图 30-6 显示了一个示例请求。

![A340876_8_En_30_Fig6_HTML.jpg](img/A340876_8_En_30_Fig6_HTML.jpg)

**图 30-6.** 使用 Fiddler 创建 Put 请求

执行请求后，你可以使用 Fiddler 执行 Get 请求以确认更改已被接受。

## 添加库存记录（HttpPost）

在 HTTP 中添加记录通过 `HttpPost` 调用实现，并将要添加的对象放在消息正文中传递。`PostInventory()` 方法也使用模型绑定从消息正文创建 `Inventory` 类的实例。添加以下代码，后续将进行讨论：

```csharp
// POST: api/Inventory
[HttpPost, Route("")]
[ResponseType(typeof(Inventory))]
public IHttpActionResult PostInventory(Inventory inventory)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    try
    {
        _repo.Add(inventory);
    }
    catch (Exception ex)
    {
        //生产应用程序应在此处做更多处理
        throw;
    }
    return CreatedAtRoute("DisplayRoute", new { id = inventory.Id }, inventory);
}
```

`PostInventory()`操作被设置为`ResponseType`类型为`Inventory`，因为它返回添加的`Inventory`记录，并包含服务器生成的值。此操作方法还使用模型绑定从消息正文中获取值，检查`ModelState`，如果模型绑定出现问题，则返回`HttpBadRequest`（400）。如果模型绑定成功，该方法会尝试添加新记录。如果添加成功，则操作返回`HttpCreated`（201）并在消息正文中包含新的`Inventory`记录。`CreatedAtRoute`方法将此新项目的 URI 添加到标头中，以便客户端在需要时可以使用它。

以测试`HttpPut`相同的方式测试此方法。确保将类型更改为`Post`，并从 JSON 消息正文中省略`Id`和`Timestamp`属性。执行`Post`时，检查响应消息的标头和正文。

您应该在响应中看到以下标头（或至少类似内容）：

```
HTTP/1.1 201 Created
Cache-Control: no-cache
Pragma: no-cache
Content-Type: application/json; charset=utf-8
Expires: -1
Location: http://localhost:60710/api/Inventory/10
```

文本视图显示已创建记录的完整 JSON，包括`Id`和`Timestamp`属性。

## 删除库存记录（HttpDelete）

要添加的最后一个操作方法是`DeleteInventory()`。添加两个参数：一个整数`id`和一个`Inventory`对象，后者将从消息正文中填充。代码如下：

```csharp
// DELETE: api/Inventory/5
[HttpDelete, Route("{id}")]
[ResponseType(typeof(void))]
public IHttpActionResult DeleteInventory(int id, Inventory inventory)
{
    if (id != inventory.Id)
    {
        return BadRequest();
    }
    try
    {
        _repo.Delete(inventory);
    }
    catch (Exception ex)
    {
        //Production app should do more here
        throw;
    }
    return Ok();
}
```

如您所见，模式与之前的方法相同。

## 总结 ASP.NET API

ASP.NET Web API 充分利用了 ASP.NET MVC 框架，并允许您利用构建 Web 应用程序和使用 ASP.NET 构建 RESTful 服务的知识。

您可以使用 Web API 做更多事情，但本书篇幅有限。本章为您指明了方向，您可以在 [https://docs.microsoft.com/en-us/aspnet/web-api/](https://docs.microsoft.com/en-us/aspnet/web-api/) 了解更多信息。

ASP.NET Web API 可以以多种方式使用——作为独立服务、作为 JavaScript 前端（如 Angular 或 React）的后端，或作为 MVC 应用程序的后端。您将在接下来的内容中看到它的实际应用。

## 源代码

您可以在`Chapter 30`子文件夹的`CarLotWebAPIStandAlone`目录中找到`CarLotWebAPI`解决方案。

## 更新 CarLotMVC 以使用 CarLotWebAPI

第 29 章中的 CarLotMVC ASP.NET MVC 站点使用 AutoLotDAL 库进行所有 CRUD 操作。在本节中，您将用刚刚构建的 CarLotWebAPI 项目替换它。

### 添加 CarLotMVC 应用程序

您可以继续使用本章开头相同的解决方案。为方便起见，下载内容中有两个解决方案；一个是 CarLotWebAPI 项目，第二个是结合了 CarLotMVC 应用程序的解决方案。

将`CarLotMVC`文件夹（来自第 29 章）复制到`CarLotWebAPI`文件夹中，并将其添加到解决方案中。按顺序将 CarLotWebAPI 和 CarLotMVC 项目都设置为启动项目。您可以通过右键单击解决方案，选择“设置启动项目”，并调整对话框以匹配图 30-7 来访问该菜单。

![A340876_8_En_30_Fig7_HTML.jpg](img/A340876_8_En_30_Fig7_HTML.jpg)

图 30-7. 设置多个启动项目

从 CarLotMVC 项目中移除对 AutoLotDAL 项目的引用。您只需要访问模型。最后，在 MVC 项目中打开`Global.asax.cs`，并删除设置`DatabaseInitializer`的行以及`using AutoLotDAL.EF`行。

### 更新 MVC 的 InventoryController

MVC 项目中的`InventoryController`正在使用`InventoryRepo`，您将移除所有对它的引用。继续删除`AutoLotDAL.Repos using`语句，并添加以下内容：

```csharp
using System.Collections.Generic;
using System.Net.Http;
using System.Threading.Tasks;
using AutoLotDAL.Models;
using Newtonsoft.Json;
using System.Text;
```

同时添加一个类级变量来保存 Web API 站点的基本 URL（确保更新您项目的端口）。

```csharp
private string _baseUrl = "http://localhost:60710/api/Inventory";
```

每个方法都将被更新，以使用`HttpClient`类调用 Web API 服务。Web API 方法返回一个`IHTTPActionResult`，它有两个您在此过程中关心的属性：`IsSuccessStatusCode`和`Content`。

`IsSuccessStatusCode`在调用成功时返回`true`。这使您无需检查每个可能返回的代码，因为根据调用类型，有许多代码被认为是成功的。`Content`属性提供对消息正文的访问。每个方法都必须更新为`async`并返回`Task<ActionResult>`。

### 更新 Index() 操作

将`Index`方法更新为以下内容：

```
# 更新控制器操作

此代码创建一个新的`HttpClient`并执行 Get 请求。如果请求成功，它使用 Newtonsoft Json.NET 包将消息内容中的 JSON 转换为`List<Inventory>`。

> **注意**：这些示例都没有达到生产应用程序所需的错误处理级别。做出此决定是为了确保示例清晰简洁。您需要运用在第 7 章中学到的知识来优雅地处理所有异常。

## 更新 `Details()` 操作

下一步是更新`Details()`操作方法。将代码更新为以下内容：

```csharp
// GET: Inventory/Details/5
public async Task<ActionResult> Details(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    var client = new HttpClient();
    var response = await client.GetAsync($"{_baseUrl}/{id.Value}");
    if (response.IsSuccessStatusCode)
    {
        var inventory = JsonConvert.DeserializeObject<Inventory>(
            await response.Content.ReadAsStringAsync());
        return View(inventory);
    }
    return HttpNotFound();
}
```

这里的主要更改（就像在`Index`操作中一样）是使用新的`HttpClient`实例获取记录。再次检查以确保调用成功，如果成功，则使用 Json.NET 将消息内容反序列化为`Inventory`对象。最后，返回视图。

## 更新 `Create()` 操作

第一个`Create()`操作方法不需要更新，因为它加载一个没有数据库交互的视图。`HttpPost`版本需要更新。整个操作方法在此列出，更改将在列表之后讨论：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Create([Bind(Include = "Make,Color,PetName")] Inventory inventory)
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
            return RedirectToAction("Index");
        }
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $"Unable to create record: {ex.Message}");
    }
    return View(inventory);
}
```

`PostAsync()`方法要求请求体以特定格式进行格式化。这通过首先将`Inventory`对象转换为 JSON，然后创建一个新的`StringContent`对象来实现。随后，该对象与 URI 一起传递给`PostAsync()`方法以执行调用。如果一切成功，用户将被重定向到 Index 视图。

## 更新 `Edit()` 操作

两个`Edit()`操作方法都需要更新。`HttpGet`版本的修改方式与`Details()`操作相同，如下所示：

```csharp
public async Task Edit(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    var client = new HttpClient();
    var response = await client.GetAsync($"{_baseUrl}/{id.Value}");
    if (response.IsSuccessStatusCode)
    {
        var inventory = JsonConvert.DeserializeObject(
            await response.Content.ReadAsStringAsync());
        return View(inventory);
    }
    return new HttpNotFoundResult();
}
```

`HttpPost`版本的更新方式与`Create()`操作大致相同，区别在于它使用`PutAsync()`调用而不是`PostAsync()`调用。

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Edit([Bind(Include = "Id,Make,Color,PetName,Timestamp")] Inventory inventory)
{
    if (!ModelState.IsValid) return View(inventory);
    var client = new HttpClient();
    string json = JsonConvert.SerializeObject(inventory);
    var response = await client.PutAsync($"{_baseUrl}/{inventory.Id}",
        new StringContent(json, Encoding.UTF8, "application/json"));
    if (response.IsSuccessStatusCode)
    {
        return RedirectToAction("Index");
    }
    return View(inventory);
}
```

> **注意**：您可能会疑惑，为什么 MVC 控制器中的操作方法标记了`HttpPost`属性，而对 Web 服务的调用却是`HttpPut`。关键在于，用于调用 MVC 操作的 HTTP 动词不必与用于调用 Web API 操作方法的 HTTP 动词匹配。它们是独立的操作。

## 更新 `Delete()` 操作

有两个`Delete()`操作方法，与`Edit() HttpGet`版本类似，唯一的更改是调用 Web 服务以获取数据。

```csharp
// GET: Inventory/Delete/5
public async Task Delete(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    var client = new HttpClient();
    var response = await client.GetAsync($"{_baseUrl}/{id.Value}");
    if (response.IsSuccessStatusCode)
    {
        var inventory = JsonConvert.DeserializeObject(await response.Content.ReadAsStringAsync());
        return View(inventory);
    }
    return new HttpNotFoundResult();
}
```

## 第九部分：.NET Core

### 第 31 章：.NET Core 的理念

2016 年 6 月 27 日，微软宣布发布`.NET Core` 1.0 版本，这是一个面向全球`.NET` 开发者的革命性新平台。这个新平台同时面向 Windows、macOS 和 Linux 发布，它基于您在过去 30 章中学习的 C# 和`.NET Framework`。初始版本包括`.NET Core` 运行时、`ASP.NET Core` 和`Entity Framework Core`。此后还有两个额外版本：1.1 和 2.0（当前版本）。

除了跨平台部署能力之外，还引入了一项重大变化。`.NET Core` 平台及相关框架完全开源。它们不仅仅是公开源代码供您查看和试用，而是成熟的开源项目。实际上，项目接受并期望拉取请求。开发社区做出了重大贡献，超过 10,000 名开发者为`.NET Core` 的初始版本做出了贡献。曾经由相对较小的微软开发团队构建`.NET` 及相关框架，现在更广泛的开发社区可以提供额外功能、性能改进和错误修复。这一开源计划不仅涵盖软件，还包括文档。事实上，本书前几章提供的文档链接都指向新的开源文档平台[`http://docs.microsoft.com`](http://docs.microsoft.com)。

本章向您介绍`.NET Core` 的理念。接下来的三章将涵盖`Entity Framework Core`（第 32 章）和`ASP.NET Core`（第 33 章至第 34 章）。

### 从 Project K 到.NET Core

`HttpPost Delete()`操作方法需要更多工作。正如您可能猜测的那样，`HttpClient`上确实有一个`DeleteAsync()`扩展方法，但它不接受消息体中的任何内容参数。使用此方法将导致`delete`失败，因为时间戳值必须作为并发检查的一部分传入。相反，您必须手动创建`HttpRequestMessage`。以下是代码，随后是讨论：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task Delete([Bind(Include = "Id,Timestamp")] Inventory inventory)
{
    try
    {
        var client = new HttpClient();
        HttpRequestMessage request =
            new HttpRequestMessage(HttpMethod.Delete, $"{_baseUrl}/{inventory.Id}")
            {
                Content =
                    new StringContent(JsonConvert.SerializeObject(inventory), Encoding.UTF8, "application/json")
            };
        var response = await client.SendAsync(request);
        return RedirectToAction("Index");
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $"Unable to create record: {ex.Message}");
    }
    return View(inventory);
}
```

`HttpRequestMessage`的构造函数将`HttpMethod`作为第一个参数，URL 作为第二个参数。`Json.NET` 序列化`inventory` 对象，以便将其添加到`StringContent`实例中，这是消息对象初始化的一部分。如果一切成功，将用户重定向回`Index` 视图。

### 源代码

您可以在`Chapter 30`目录的`CarLotWebAPI`文件夹中找到组合的`CarLotWebAPI`和`CarLotMVC`解决方案。

### 总结

本章探讨了 Web API 的许多方面。您创建了一个新的 Web API 项目，添加了一个控制器，探索了属性路由，并了解了如何使用`Fiddler` 测试 API。您还使用了`AutoMapper` 来避免`Entity Framework` 模型序列化的一些问题。

在完成`CarLotWebAPI`项目中的`InventoryController`操作后，您更新了`CarLotMVC`以调用`CarLotWebAPI`服务的 URL，并使用`Json.NET` 序列化和反序列化记录。您还学习了如何使用 Web API 使用的其他 HTTP 动词进行调用。

至此，您对 4.7 `.NET Framework` 的探讨告一段落。在下一部分中，您将开始探索`.NET Core`、`Entity Framework Core` 和`ASP.NET Core`。