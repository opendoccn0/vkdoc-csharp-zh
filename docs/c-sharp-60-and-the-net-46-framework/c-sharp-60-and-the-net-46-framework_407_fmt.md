## 排版后的内容

回顾一下，在 MVC 中，`Add()`、`Update()` 和 `Delete()` 操作各有两种方法，MVC 会根据请求中的 HTTP 动词（`HttpGet` 或 `HttpPost`）来决定使用哪一个。Web API 遵循相同的模式，但使用额外的 HTTP 动词来区分不同的调用。除了 MVC 中使用的 `HttpGet` 和 `HttpPost` 动词外，Web API 还使用 `HttpPut` 和 `HttpDelete`。另一个显著的区别是操作上没有装饰 HTTP 动词特性！这更多是**约定优于配置**。Web API 会查找操作名称开头与 HTTP 动词的不区分大小写的匹配。例如，名为 `DeleteInventory()` 的操作将处理 `HttpDelete` 请求。你当然可以随意命名该方法，但那样就必须记得用正确的特性来装饰该方法。在接下来的章节中，当你更新操作以使用 `AutoLotDAL` 库中的 `InventoryRepo` 时，你将更详细地检查这些操作。

## 获取所有库存记录

有两个 `HttpGet` 方法：`GetInventory()` 和 `GetInventory(int id)`。第一个方法获取所有库存记录（回想一下，路由中的 `id` 参数是可选的）。这是一个非常标准的方法，就像你在 MVC 控制器中看到的那样，只是这个操作方法不返回 `ActionResult`；它看起来只是返回数据。实际上，除了数据之外，Web API 框架会将数据包装在一个 `HttpOk`（200）`HttpResponseMessage` 中，并将数据作为消息体添加。对此方法的唯一更改是更新 `InventoryRepo.GetAll()` 方法，并将返回类型更改为 `IEnumerable<Inventory>`，如下所示：

```
// GET: api/Inventory
public IEnumerable<Inventory> GetInventory()
{
    return _repo.GetAll();
}
```

现在是时候测试应用程序了。当你运行解决方案时，似乎什么也没发生，只是 Visual Studio 中的“运行”图标变成了传统的“暂停/停止”图标。这是因为你将项目设置为无头运行，只等待外部调用。当所有内容加载完毕（并且调试图标已更改）后，打开一个新的 Web 浏览器。输入服务的 URL（你在更改项目 Web 属性时看到过这个 URL），再加上路由 `api/Inventory`。在我的机器上，这相当于（你的端口号很可能不同）：

```
http://localhost:46024/api/Inventory
```

当你在浏览器中输入此 URL 时，你将收到以下纯文本错误（实际上错误要长得多，但这里缩短了以显示消息的关键部分）。没有你习惯在 Web Forms 和 MVC 中看到的“黄屏死机”！

```
"Message":"An error has occurred.","ExceptionMessage":"Self referencing loop detected for property ’Car’ with type ’System.Data.Entity.DynamicProxies.Inventory_4F2216023579E149E169D586253289F35987B42694292AD3BF08836508A419F5’. Path ’[0].Orders[0]’"
```

没有出现你在 MVC（或 Web Forms）中得到的传统错误页面，是因为除非另有指定，否则 Web API 将所有内容都返回为 JSON。因此，调用应用程序（本例中为浏览器）不知道发生了错误；它只是显示返回的文本。请注意，Web API 也可以返回任何标准的 HTTP 错误代码（稍后你将看到）。当 Web API 返回错误时，调用应用程序负责解释它并相应地处理它。要查看这一点，请打开浏览器的开发者工具（大多数浏览器按 F12），导航到“网络”选项卡，然后刷新浏览器。开发者工具将向你显示关于调用、返回的 `HttpMessage` 以及任何错误的详细信息（如图 34-35 所示）。

![9781484213339_Fig34-35.jpg](img/image02098.jpeg)

图 34-35. 在 Microsoft Edge 浏览器中显示 HTTP 错误

错误本身是因为 EF（默认情况下）会延迟加载实体。

如果你还记得第 23 章的内容，延迟加载意味着当请求属性时，EF 会从数据库调用数据。.NET 对象的序列化会遍历每个属性，因此在这种情况下，它会遍历 `Orders` 列表，而 `Order` 类有一个指向其 `Inventory` 类的引用。这种循环引用导致序列化失败。要解决此问题，你需要么关闭延迟加载，要么将所有相关属性复制到一个新类中，忽略那些会导致序列化问题的属性。接下来你将使用 AutoMapper 来完成此操作。

## 使用 AutoMapper 创建视图模型

AutoMapper（你已在本节前面安装）是一个免费的开源工具，用于从一个类型的实例创建另一个类型的新实例。它也可以用于创建同一类型的新实例，你将在此处执行此操作。在 `InventoryController.cs` 中添加一个新的构造函数，并在该构造函数中添加以下代码：

```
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

此代码创建了 `Inventory` 类型与其自身之间的映射，并忽略了 `Orders` 属性。AutoMapper 使用反射来确定两个类型之间哪些属性匹配，并将所有值从原始实例复制到目标类型的新实例中，但任何被忽略的属性（在此示例中为 `Orders` 导航属性）除外。它也可以用于集合，你接下来将看到这一点。

接下来，更新 `GetInventory()` 方法，将 `Inventory` 记录列表转换为不包含任何 `Orders` 的新 `Inventory` 记录列表，如下所示：

```
// GET: api/Inventory
public IEnumerable<Inventory> GetInventory()
{
  var inventories = _repo.GetAll();
  return Mapper.Map<List<Inventory>, List<Inventory>>(inventories);
}
```

![Image](img/image01664.jpeg) **注意** 本章篇幅有限，无法深入介绍 AutoMapper，但它是一个活跃且被 .NET 开发人员广泛使用的工具。你应该考虑将其添加到你的标准工具箱中。你可以在项目主页 `http://automapper.org` 找到更多信息，包括文档和示例。

再次运行应用程序，并使用 Internet Explorer 或 Microsoft Edge（Chrome 和 Firefox 默认返回 XML），输入 `Inventory` URI（`http://localhost:46024/api/Inventory`）。

您将看到以下 JSON 输出（您的实际数据可能有所不同）：

```json
[{"CarId":1,"Make":"VW","Color":"Black","PetName":"Zippy","Timestamp":"AAAAAAAAB9o=","Orders":[]},{"CarId":2,"Make":"Ford","Color":"Rust","PetName":"Rusty","Timestamp":"AAAAAAAAB9s=","Orders":[]},{"CarId":3,"Make":"Saab","Color":"Black","PetName":"Mel","Timestamp":"AAAAAAAAB9w=","Orders":[]},{"CarId":4,"Make":"Yugo","Color":"Yellow","PetName":"Clunker","Timestamp":"AAAAAAAAB90=","Orders":[]},{"CarId":5,"Make":"BMW","Color":"Black","PetName":"Bimmer","Timestamp":"AAAAAAAAB94=","Orders":[]},{"CarId":6,"Make":"BMW","Color":"Green","PetName":"Hank","Timestamp":"AAAAAAAAB98=","Orders":[]},{"CarId":7,"Make":"BMW","Color":"Pink","PetName":"Pinky","Timestamp":"AAAAAAAAB+A=","Orders":[]},{"CarId":13,"Make":"Pinto","Color":"Black","PetName":"Pete","Timestamp":"AAAAAAAAB+E=","Orders":[]},{"CarId":54,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABX5E=","Orders":[]},{"CarId":55,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABbzE=","Orders":[]},{"CarId":56,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABftE=","Orders":[]},{"CarId":57,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABjnE=","Orders":[]},{"CarId":58,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABnhE=","Orders":[]},{"CarId":59,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABrbE=","Orders":[]},{"CarId":60,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABvVE=","Orders":[]},{"CarId":61,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAABzPE=","Orders":[]},{"CarId":62,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAAB3JE=","Orders":[]},{"CarId":63,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAAB7DE=","Orders":[]},{"CarId":64,"Make":"Yugo","Color":"Brown","PetName":"Brownie","Timestamp":"AAAAAAAB+9E=","Orders":[]}]
```

可以看到 `Orders` 属性仍然存在，但所有记录都为空，从而避免了循环引用问题。问题解决了！

## 获取一条库存记录

第二个 `HttpGet` 方法 `GetInventory(int id)` 根据传入的 ID 返回一条库存记录。更新该方法，使其调用仓库的 `GetOneAsync()` 方法，并使用 AutoMapper 创建一个新的 `Inventory` 类实例，如下所示：

```csharp
// GET: api/Inventory/5
[ResponseType(typeof(Inventory))]
public async Task<IHttpActionResult> GetInventory(int id)
{
    Inventory inventory = await _repo.GetOneAsync(id);
    if (inventory == null)
    {
        return NotFound();
    }
    return Ok(Mapper.Map<Inventory,Inventory>(inventory));
}
```

此操作方法中有四个新项目/方法：`ResponseType` 属性、`IHttpActionResult`，以及 `NotFound()` 和 `Ok()` 方法。`ResponseType` 属性用于指定 `HttpResponseMessage` 正文中返回的实体类型。在此，它预先准备为 `HttpActionResult`（即 Web API 版本的 MVC `ActionResult`）序列化一个 `Inventory` 记录。`NotFound()` 返回一个 `NotFoundResult`，它会被转换为 404 错误消息。`Ok()` 返回一个 `HttpOk` (200)，并将传入方法的对象（根据浏览器不同，以 JSON 或 XML 格式）添加到消息正文中。

要测试此功能，请在 Internet Explorer/Edge 中输入以下内容（您的端口和 `CarId` 可能不同）：

```
http://localhost:46024/api/Inventory/5
```

## 更新库存记录

在 HTTP 语言中，更新记录是通过 `HttpPut` 调用实现的，需要传入要更新记录的 `id` 以及正在更新的对象实例。此方法使用模型绑定（就像 Web Forms 和 MVC 一样）来创建一个 `Inventory` 类的实例，该实例包含从客户端在消息正文中发送的值。更新 `PutInventory()` 方法以使用 `InventoryRepo`。

代码如下所示，将在代码清单之后进行讨论：

```csharp
// PUT: api/Inventory/5
[ResponseType(typeof(void))]
public async Task<IHttpActionResult> PutInventory(int id, Inventory inventory)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    if (id != inventory.CarId)
    {
        return BadRequest();
    }
    try
    {
        await _repo.SaveAsync(inventory);
    }
    catch (Exception ex)
    {
        //生产应用程序应在此处做更多处理
        throw;
    }
    return StatusCode(HttpStatusCode.NoContent);
}
```

在操作方法的主体中（与 MVC 和 Web Forms 中的模型绑定一样），首先检查 `ModelState` 是否有效。如果无效，则返回 `HttpBadRequest` (400)。如果有效，该方法会检查通过 URL 传入的 `id` 是否与 `Inventory` 记录（来自消息正文）的 `CarId` 匹配。这有助于减少（但不能消除）不道德用户对 URL 的篡改。然后，代码尝试保存记录，如果成功，则返回 HTTP 204（无内容）。如果出现异常，此示例仅将其抛出给客户端。在生产应用程序中，您需要相应地处理所有异常。

## 添加库存记录

在 HTTP 语言中，添加记录是通过 `HttpPost` 调用实现的，需要在消息正文中传入正在更新的对象。在 MVC 中，除了 `HttpGet` 请求外，您只使用 `HttpPost`，但 Web API 更擅长正确使用 HTTP 动词。`PostInventory()` 方法也使用模型绑定来创建一个 `Inventory` 类的实例，该实例包含从客户端在消息正文中发送的值。更新该方法以使用 `InventoryRepo`。代码如下所示，将在代码清单之后进行讨论：

```csharp
// POST: api/Inventory
[ResponseType(typeof(Inventory))]
public async Task<IHttpActionResult> PostInventory(Inventory inventory)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    try
    {
        await _repo.AddAsync(inventory);
    }
    catch (Exception ex)
    {
        //生产应用程序应在此处做更多处理
        throw;
    }
    return CreatedAtRoute("DefaultApi", new { id = inventory.CarId }, inventory);
}
```

`PostInventory()` 操作返回添加的 `Inventory` 记录，其中包含服务器生成的值，因此 `ResponseType` 为 `Inventory` 类型。此操作方法也使用模型绑定从消息正文中获取值，检查 `ModelState`，如果模型绑定出现问题，则返回 `HttpBadRequest` (400)。如果模型绑定成功，该方法会尝试添加新记录。如果添加成功，则操作返回 `HttpCreated` (201)，并在消息正文中包含新的 `Inventory` 记录。

## 删除库存记录

要更新的最后一个操作方法是 `DeleteInventory`。控制器模板创建了一个方法，该方法接受一个 `id`，查找记录，如果找到，则将其删除。这样做的问题（正如您在 MVC `Delete` 操作中发现的那样）在于 AutoLotDAL 库使用并发检查来确保在当前用户发送删除请求之前，没有其他人更改过该记录。因此，您需要更新签名以接受一个 `id` 和一个 `Inventory` 对象，该对象将从消息正文中填充。将方法更新为以下内容：

```csharp
// DELETE: api/Inventory/5
[ResponseType(typeof(void))]
public async Task<IHttpActionResult> DeleteInventory(int id, Inventory inventory)
{
    if (id != inventory.CarId)
    {
        return BadRequest();
    }
    try
    {
        await _repo.DeleteAsync(inventory);
    }
    catch (Exception ex)
    {
        //生产应用程序应在此处做更多处理
        throw;
    }
    return Ok();
}
```

第一个更改是将 `ResponseType` 更新为 `void`。接下来，更新签名以接受一个 `Inventory` 类型以及 `id` 参数。在方法主体中，您还需要检查 `id` 参数是否与消息正文中 `Inventory` 记录的 `CarId` 匹配。

如果匹配成功，则尝试删除 `Inventory` 记录。如果删除成功，返回 `HttpOk` (200)。

## 移除 `AutoLotEntities` 变量

对 `InventoryController` 的最终清理工作是从类顶部移除 `AutoLotEntities` 变量，并在控制器的 `Dispose` 方法中释放 repo。更新后的 `Dispose` 方法如下所示：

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

## 更新 `CarLotMVC` 以使用 `CarLotWebAPI`

目前，`CarLotMVC` 的所有 CRUD 操作都使用 `AutoLotDAL` 库。在本节中，你将使用 `CarLotWebAPI` 进行所有数据访问操作。

### 更新 `Index` 操作

接下来，在 `CarLotMVC` 中打开 `InventoryController.cs` 文件，并导航到 `Index()` 操作方法。你将不再使用 `AutoLotDAL` 库中的 `InventoryRepo`，而是使用 `CarLotWebAPI` 中的服务。为此，创建一个新的 `HttpClient` 并调用 `GetAsync()`，传入 `GetInventory()` 操作方法的 URL。此 Web API 方法返回一个 `IHTTPActionResult`。该结果有两个你在此方法中关心的属性：`IsSuccessStatusCode` 和 `Content`。如果调用成功，`IsSuccessStatusCode` 返回 `true`。这可以避免你检查每一个可能返回的状态码，因为有很多状态码都被视为成功。`Content` 属性提供对消息正文的访问。对于 `Index()` 操作方法，如果返回了 `Inventory` 记录，Web API 会返回一个 `HttpOk` (200)。

如果一切正常，所有 `Inventory` 记录都会以 JSON 格式包含在 `Content` 属性中。这就是 JSON.NET 发挥作用的地方（如本章前面所述）。调用 `JsonConvert.DeserializeObject<T>()` 方法时，使用单个类型（`Inventory`）或类型的 `IEnumerable`（`List<Inventory>`）作为泛型参数。然后传入 JSON 字符串，它会尝试将 JSON 字符串转换为指定的类型。如果该方法成功地将文本转换为对象，则返回 `Index` 视图。请注意，你的 Web API 调用端口可能不同。

```csharp
// GET: Inventory
public async Task<ActionResult> Index()
{
  var client = new HttpClient();
  var response = await client.GetAsync("http://localhost:46024/api/Inventory");
  if (response.IsSuccessStatusCode)
  {
    var items = JsonConvert.DeserializeObject<List<Inventory>>(
        await response.Content.ReadAsStringAsync());
    return View(items);
  }
  return HttpNotFound();
}
```

![Image](img/image01664.jpeg) **注意** 这些示例均未达到生产应用程序所需的错误处理级别。做出此决定是为了确保示例清晰简洁。你应该运用在第 7 章中学到的知识，优雅地处理所有异常。

确保 `CarLotMVC` 应用程序被设置为启动项目，方法是在解决方案资源管理器中右键单击 `CarLotMVC` 项目名称。运行应用程序并单击“设置为启动项目”。运行应用程序并单击菜单中的“Inventory”链接，你将看到与 `Index()` 方法直接调用 `AutoLotDAL` 库时相同的页面。就是这么简单！

![Image](img/image01664.jpeg) **注意** 你可能想知道是否仍然需要在 `CarLotMVC` 中引用 `AutoLotDAL`。答案是肯定的，至少对于此解决方案的结构来说是这样。`AutoLotDAL` 包含模型定义，而 `CarLotMVC` 需要访问模型类。一种常见的模式（为简单起见，此处未展示）是将模型定义放入单独的程序集中，并从任何需要模型类型定义的项目中引用该库。

### 更新 `Details` 操作

下一步是更新 `Details()` 操作方法。

将代码更新为以下内容（根据需要更改你的端口）：

## 更新 Details 操作

```csharp
// GET: Inventory/Details/5
public async Task<ActionResult> Details(int? id)
{
  if (id == null)
  {
    return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
  }
  var client = new HttpClient();
  var response = await client.GetAsync($"http://localhost:46024/api/Inventory/{id.Value}");
  if (response.IsSuccessStatusCode)
  {
    var inventory = JsonConvert.DeserializeObject<Inventory>(
        await response.Content.ReadAsStringAsync());
    return View(inventory);
  }
  return HttpNotFound();
}
```

这里的主要更改（与 `Index` 操作中一样）是使用新的 `HttpClient` 将对 `CarLotMVC` 的调用更改为获取记录。检查响应是否成功，如果成功，则使用 JSON.NET 将消息内容反序列化为 `Inventory` 对象。最后，返回视图。

## 更新 Add 操作

有两个 `Create()` 操作方法，但 `HttpGet` 版本无需更新，因为它加载视图时不涉及任何数据库交互。`HttpPost` 版本需要更新。幸运的是，`HttpClient` 为你处理了大量工作（就像在 `Index()` 操作方法中一样）。但是，在更新方法之前，你需要为 `System.Net.Http` 添加一个 `using` 语句，并为 `System.Net.Http.Formatting` 添加一个引用。`System.Net.Http.Formatting` 类包含你将在整个项目中使用的扩展方法，例如以下代码中所示的 `PostAsJsonAsync()`。此处列出了整个操作方法，更改将在列表之后讨论：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<ActionResult> Create([Bind(Include = "Make,Color,PetName"] Inventory inventory)
{
  if (!ModelState.IsValid)
  {
    ModelState.AddModelError(string.Empty,
         "An error occurred in the data.  Please check all values and try again.");
    return View(inventory);
  }
  try
  {
    var client = new HttpClient();
    var response = await client.PostAsJsonAsync("http://localhost:46024/api/Inventory", inventory);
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

主要更改是，在创建 `HttpClient` 实例后，调用 `PostAsJsonAsync()` 扩展方法。此方法接受两个参数：服务 URI（例如 `http:/localhost/46024/api/Inventory`）和要发布的数据（`inventory`）。该方法负责为你创建 JSON、创建 `HttpPost` 方法，并将你的数据插入消息正文。如果请求成功，`IsSuccessStatusCode` 将被设置为 `true`。

## 更新 Edit 操作

两个 `Edit()` 操作方法都需要更新。`HttpGet` 版本必须调用 `CarLotWebAPI` 来获取要显示的记录，所做的更改与你对 `Details()` 操作方法所做的更改相同，以便从 Web 服务获取数据。

```csharp
// GET: Inventory/Edit/5
public async Task<ActionResult> Edit(int? id)
{
  if (id == null)
  {
    return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
  }
  var client = new HttpClient();
  var response = await client.GetAsync($"http://localhost:46024/api/Inventory/{id.Value}");
  if (response.IsSuccessStatusCode)
  {
    var inventory = JsonConvert.DeserializeObject<Inventory>(
      await response.Content.ReadAsStringAsync());
    return View(inventory);
  }
  return new HttpNotFoundResult();
}
```

`HttpPost` 版本使用与 `Add()` 操作方法类似的扩展方法。`PutAsJsonAsync()` 在指定的 URL 处创建一个 `HttpPut` 消息，并将对象以 JSON 格式添加到消息正文中。

更新后的代码如下所示：

```csharp
// POST: Inventory/Edit/5
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<ActionResult> Edit(
    [Bind(Include = "CarId,Make,Color,PetName,Timestamp")] Inventory inventory)
{
    if (!ModelState.IsValid) { return View(inventory); }
    var client = new HttpClient();
    var response = await client.PutAsJsonAsync($"http://localhost:46024/api/Inventory/{inventory.CarId}", inventory);
    if (response.IsSuccessStatusCode)
    {
        return RedirectToAction("Index");
    }
    return View(inventory);
}
```

![Image](img/image01664.jpeg) **注意** 你可能会疑惑，为什么 MVC 控制器中的操作方法标记了 `HttpPost` 特性，但对 Web 服务的调用却是 `HttpPut`。关键在于，调用 MVC 操作所使用的 HTTP 动词不必与调用 Web API 操作方法所使用的 HTTP 动词相匹配。它们是两个独立的操作。

## 更新 Delete 操作

有两个 `Delete()` 操作方法，与 `Edit() HttpGet` 版本类似，唯一的改动是调用 Web 服务来获取数据。改动方式与你对 `Delete()` 和 `Details()` 操作方法所做的相同。

# HttpGet Delete() 操作方法详解

`HttpGet Delete()` 操作方法需要更多工作。正如你可能猜到的，`HttpClient` 上确实有一个 `DeleteAsync()` 扩展方法，但它不接受消息正文中的任何内容参数。使用此方法会导致 `delete` 失败，因为时间戳值必须作为并发检查的一部分传入。相反，你必须手动创建 `HttpRequestMessage`。`HttpRequestMessage` 的构造函数将 `HttpMethod` 作为第一个参数，将 URL 作为第二个参数。创建一个新实例，传入 `HttpDelete` 作为动词，以及 `Delete()` 操作方法的 URL，如下所示：

```csharp
HttpRequestMessage request = new HttpRequestMessage(
    HttpMethod.Delete,
    $"http://localhost:46024/api/Inventory/{inventory.CarId}");
```

接下来，使用 `JSON.NET` 序列化 `inventory` 对象，然后将其添加到内容中。序列化调用很简单：

```csharp
JsonConvert.SerializeObject(inventory)
```

当为 `HttpRequestMessage` 分配内容时，你必须设置编码和类型，即 `application.json`，如下所示：

```csharp
Content = new StringContent(JsonConvert.SerializeObject(inventory), Encoding.UTF8, "application/json")
```

使用对象初始化器将它们组合在一起，你应该得到如下代码：

```csharp
HttpRequestMessage request = new HttpRequestMessage(
    HttpMethod.Delete,
    $"http://localhost:46024/api/Inventory/{inventory.CarId}")
    {
        Content =
            new StringContent(JsonConvert.SerializeObject(inventory), Encoding.UTF8, "application/json")
    };
```

最后，通过在 `HttpClient` 实例上调用 `SendAsync()` 来发送消息，从而发送你刚刚创建的请求。完整的 `Delete()` 方法如下所示：

```csharp
// POST: Inventory/Delete/5
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<ActionResult> Delete([Bind(Include = "CarId,Timestamp")]Inventory inventory)
{
    try
    {
        var client = new HttpClient();
        HttpRequestMessage request = new HttpRequestMessage(
            HttpMethod.Delete,
            $"http://localhost:46024/api/Inventory/{inventory.CarId}")
            {
                Content =
                    new StringContent(JsonConvert.SerializeObject(inventory), Encoding.UTF8, "application/json")
            };
        var response = await client.SendAsync(request);
        return RedirectToAction("Index");
    }
    catch (DbUpdateConcurrencyException)
    {
        ModelState.AddModelError(string.Empty, "无法删除记录。另一位用户已更新该记录。");
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, $"无法创建记录：{ex.Message}");
    }
    return View(inventory);
}
```

## 测试应用程序

要运行应用程序，你需要将 `CarLotMVC` 和 `CarLotWebAPI` 都设置为在开始调试时启动。在解决方案资源管理器中右键单击解决方案，然后选择“设置启动项目”。在打开的对话框中，选择“多个启动项目”，并将 `CarLotMVC` 和 `CarLotWebAPI` 都设置为“启动”（如图 34-36 所示）。

![9781484213339_Fig34-36.jpg](img/image02099.jpeg)

图 34-36. 设置多个启动项目

现在，当你按下 `F5` 运行解决方案时，`CarLotMVC` 项目将加载一个浏览器到主页，而 `CarLotWebAPI` 将作为无头应用程序运行，等待调用。运行应用程序，单击“Inventory”菜单，并在各个页面中单击浏览。从用户角度来看，应用程序的工作方式与之前相同。

![Image](img/image01664.jpeg) **源代码** `CarLotMVC_Web API` 解决方案可以在 `第 34 章` 子文件夹中找到。

## 总结

本章探讨了 `ASP.NET MVC` 和 `Web API` 的许多方面。你首先学习了模型-视图-控制器模式，然后构建了你的第一个 `MVC` 站点。你了解了 `MVC` 框架的约定优于配置，以及作为新项目模板一部分为你搭建的所有文件，以及创建的文件夹及其用途。你检查了 `App_Start` 文件夹中创建的每个类，以及它们如何帮助你创建 `MVC` 应用程序。你还学习了捆绑和压缩，以及如何在需要时将其关闭。

下一部分介绍了路由以及请求如何被定向到你的控制器和操作。你为“关于”和“联系”页面创建了新路由，并学习了如何使用路由（而不是硬编码的 URL）将用户重定向到站点中的其他资源。

接下来，你为 `Inventory` 页面创建了一个控制器，并了解了 `Visual Studio` 内置的脚手架如何创建基本的操作方法和视图。你学习了 `HttpGet` 和 `HttpPost` 请求，以及它们如何与路由配合使用，从而更精细地控制调用哪个操作方法。然后，你更新了操作方法以使用 `AutoLotDAL`，并更新了签名和代码以满足你的业务需求。

接着，你学习了 `Razor` 视图引擎、语法以及 `Razor` 辅助方法、函数和委托。你还进一步了解了强类型视图、分部视图和布局。你还学习了如何使用 `ViewBag`、`ViewData` 和 `TempData` 将数据发送到视图。

之后，你修改了每个搭建的视图，更新了 `InventoryController` 操作，添加了验证，并使用 `Bootstrap` 美化了 `UI`。

在接下来的主要部分中，你学习了 `Web API`。你创建了一个新的 `Web API` 项目，并检查了搭建的文件和文件夹及其用途。然后，你使用 `Visual Studio` 脚手架添加了一个控制器及其操作方法。你学习了其他 `HTTP` 动词以及它们如何在 `Web API` 路由中应用。你更新了每个操作方法以使用 `AutoLotDAL` 和 `Entity Framework`，并使用 `AutoMapper` 来避免 `EF` 延迟加载和序列化中的循环引用问题。

在更新了 `CarLotWebAPI` 中所有 `InventoryController` 操作后，你更新了 `CarLotMVC` 以调用 `CarLotWebAPI` 服务的 URL，并使用 JSON.NET 来序列化和反序列化记录。你还学习了如何使用 Web API 使用的其他 HTTP 动词进行调用。

## 索引

![images](Images/image01664.)

- 抽象流成员
- `Accelerate()` 方法
- `Activator.CreateInstance()` 方法
- Active Data Objects (ADO)。`参见` ADO.NET
- 自适应渲染
- `Add()` 方法
- `AddAsync()` 方法
- `AddComplete()` 方法
- `add_Exploded()` 方法
- `AddOne()` 方法
- `AddPerson()`
- `AddWithThreads`
- ADO.NET
  - AutoLot 数据库创建
    - 添加测试记录
    - Customers 和 Orders 表
    - `GetPetName()` 存储过程
    - Inventory 表创建
    - Visual Studio 中的表关系
  - 连接层
    - `AutoLotDataReader`
    - 命令对象
    - 连接对象
    - `ConnectionStringBuilder` 对象
    - 数据读取器对象
  - 基于控制台 UI 的前端
    - `AutoLotCUIClient`
    - `<connectionStrings>` 元素
    - `DeleteCar()` 方法
    - `InsertNewCar()` 方法
    - `ListInventory()` 方法
    - `LookUpPetName()`
    - `Main()` 方法实现
    - `ShowInstructions()` 方法
    - 语句
    - `UpdateCarPetName()` 方法
  - 数据库事务
    - API
    - `Connection` 属性
    - `CreditRisks` 表
    - `DBTransaction`
    - `IDbTransaction` 接口
    - `ProcessCreditRisk()`
    - `Rollback()`
    - 保存点
    - 测试
  - 数据提供程序
    - 应用程序配置文件
    - 优势
    - C# 控制台应用程序项目
    - 核心命名空间
    - 核心对象
    - DBMS
    - 工厂模式 (`参见` 数据提供程序工厂模型)
    - `IDbConnection` 参数
    - Microsoft
    - Microsoft SQL Server
    - `System.Data.OracleClient.dll`
    - 第三方
  - 数据读取器
    - `DbDataReader` 类型
    - `ExecuteReader()`
    - 多个结果集
    - `Read()` 方法
    - `string/int`
  - `DataSets`
    - `DataTable`
    - 断开连接层
    - EF
  - 可重用的数据访问库
    - `AutoLotDAL`
    - `CloseConnection()` 方法
    - `DbParameter` 类型
    - 删除逻辑
    - 插入逻辑
    - `InventoryDAL.cs`
    - `OpenConnection()` 方法
    - 参数化命令对象
    - 选择逻辑
    - 存储过程
    - 更新逻辑
  - `System.Data` 命名空间
    - 核心成员
    - 数据库基元
    - `IDataReader` 和 `IDataRecord` 接口
    - `IDbConnection` 接口
    - `IDbDataParameter` 和 `IDataParameter` 接口
    - `IDbTransaction` 接口
    - `System.Data.dll`
- `Application_Error()` 方法
- 应用程序编程接口 (API)
  - COM+
  - DCOM
  - MSMQ
  - .NET 远程处理
  - Web 服务标准
  - XML Web 服务
- `AsDataView<T>()` 扩展方法
- `AsParallel()` 扩展方法
- `AspNetCarsSite` 网站
  - `AdRotator` 控件
  - `AutoLotDAL` 程序集
  - `BuildCar.aspx` 内容页
  - 默认内容页
  - 筛选
  - `GridView` 控件
  - 就地编辑和删除
  - 库存内容页
  - 母版页
  - `SiteMapPath` 类型
  - 排序和分页
  - `TreeView` 控件站点导航逻辑
- ASP.NET 状态管理
  - 添加自定义数据
  - `Application_End()` 方法
  - 应用程序/会话状态区别
  - `Application_Start()` 方法
  - `ASPNETDB.mdf` 文件
  - 分配数据项
  - `btnGetCar` 处理程序
  - `CacheDependency` 对象
  - `Cache.NoSlidingExpiration` 参数
  - `Context.Cache` 属性
  - Cookie (`参见` Cookie)
  - `DateTime.Now.AddSeconds` 参数
  - `Default.aspx` 页面
  - `EnableViewState`
  - 事件处理程序
  - `GetUserAddress` 数据
  - `Global.asax` 文件
  - `HttpApplicationState` 类型
  - `lblUserData` 标签
  - `ListItems`
  - `Lock()` 方法
  - `machine.config` 文件
  - `Page_Load` 事件处理程序
  - `Profile` 属性
  - 配置文件数据
  - `Remove()` 方法
  - `RemoveAll()` 方法
  - 会话数据 (`参见` 会话数据)
  - 会话变量
  - 简单 Web UI
  - 存储会话数据
    - `aspnet_state.exe`
    - `InstallSqlState.sql`
    - 会话状态服务器
    - `web.config` 文件
  - `System.Web.Caching.Cache` 类
  - `System.Web.HttpApplication` 类型
- `Unlock()` 方法
- `UserAddress` 数据
- 视图状态
- `web.config` 文件
- ASP.NET Web 窗体
- `AutoEventWireup` 属性
- 客户端脚本
- 代码后置模型
- 优势
- `AutoLotDAL` 项目
- C# 代码文件
- `CodeFile` 属性
- 调试与跟踪
- `Default.aspx.cs`
- `*.designer.cs` 文件
- 示例
- `GetData` 方法
- 代码文件
- 核心事件
- 目录结构
- `App_Code` 文件夹
- 引用程序集
- 子目录
- `Error` 事件
- 特性
- HTML (`参见` HTML)
- HTTP (`参见` HTTP)
- IIS (`参见` Internet 信息服务 (IIS))
- 生命周期
- `Load` 事件
- 页面类型
- 继承链
- 属性
- 回发至 Web 服务器
- 单文件页面模型
- 应用程序
- `*.aspx` 文件
- `AutoLotDAL` 目录
- 控件声明
- 数据访问逻辑
- 指令
- 脚本块
- 模板
- UI 设计
- `Unload` 事件
- `Web.config` 文件
- Web 控件
- Web Forms 2.0
- Web Forms 3.5
- Web Forms 4.0
- Web Forms 4.5
- Web Forms 4.6
- 网站 *vs*. Web 应用程序
- 程序集级属性
- 异步方法调用

```
if (condVar > someVal) {console.log("xxx")}
```

# C# 与 .NET 技术术语索引

## 异步编程与线程
- `Add()` 方法
- `AsyncCallback` 委托
- `AsyncResult` 类
- `AsyncState`
- `BeginInvoke()` 方法
- `EndInvoke()` 方法
- `IAsyncResult` 接口
- `Main()` 方法
- 线程同步
- 异步编程
- `AddWithThreads`
- C# async
- 多个 await
- 命名约定
- 返回 void

## 属性与元数据
- 基于属性的编程
- 自定义属性
- `AssemblyInfo.cs`
- 程序集级属性
- `AttributeTargets` 枚举
- `AttributeUsage`
- 类定义
- 创建
- 模块级属性
- 命名属性

## 反射与动态加载
- 动态加载
- `Assembly` 类
- `Assembly.Load()` 方法
- `AssemblyName` 类型
- `ExternalAssemblyReflector` 类
- LINQ
- 可扩展应用程序
- 构建过程
- `CommonSnappableTypes.dll`
- `CSharpSnapIn`
- `DisplayCompanyData()` 方法
- 外部程序集
- GUI
- `LoadExternalModule()` 方法
- `VbSnapIn`
- Windows 窗体应用程序
- 后期绑定
- `CreateUsingLateBinding()` 方法
- 调用方法
- `System.Activator` 类
- `TurboBoost()` 方法
- `VehicleDescriptionAttributeReader`
- `VehicleDescriptionAttributeReaderLateBinding`
- 元数据
- 程序集令牌
- `AssemblyRef #n` 令牌
- `CarLibrary.EngineState` 枚举
- `get_PetName()` 方法
- `ildasm.exe`
- `set_PetName()` 方法
- 字符串字面量
- `TypeRef`
- .NET 属性
- 符合 CLS 的构造
- 构造函数参数
- `ildasm.exe`
- notserialized 令牌
- 过时类型
- 预定义属性
- serializable 令牌
- 简写属性
- 反射
- `GetInterfaces()` 方法
- 后期绑定与自定义属性
- `ListFields()` 方法
- `ListInterfaces()` 方法
- `Main()` 方法实现
- 参数类型
- 返回类型
- `System.Collections.Generic.List`
- `System.Object.GetType()` 类
- `System.Reflection` 命名空间
- `System.Type` 类
- `System.Type.GetType()` 运算符
- `Type.GetMethods()` 方法
- `typeof()` 运算符
- 自动递增能力

## 数据访问与实体框架
- `AutoLotDAL` 版本 4
- `AutoLotTestDrive`（参见 `AutoLotTestDrive`）
- 新增 `BaseRepo`
- `Add()` 和 `AddRange()` 方法
- `DbSet<T>` 属性
- `Delete()`/`DeleteAsync()` 方法
- `IDisposable` 接口
- 初始类定义
- 检索记录
- `SaveChanges()` 辅助方法
- `Save()`/`SaveAsync()` 方法
- `CreditRisk` 类
- `CreditRiskRepo`
- 客户模型类
- `CustomerRepo`
- 数据注解
- `DataInitialize`
- 新增 `DbContext`
- `DropCreateDatabaseAlways` 类

## 索引
- `DropCreateDatabaseAlways<AutoLotEntities>` 类
- `DropCreateDatabaseIfModelChanges<TContext>` 类
- `inventory` 模型类
- `Inventory` 仓库
- `IRepo` 接口的添加
- NuGet 包
- `order` 模型类
- `OrderRepo`
- `Seed()` 方法
- `AutoLot` 数据库
- `AutoLot` 数据库
- 添加测试记录
- `Customers` 和 `Orders` 表
- `GetPetName()` 存储过程
- `Inventory` 表的创建
- 表关系，在 Visual Studio 中
- `AutoLotTestDrive`
- `connectionStrings` 的更新
- 库存记录
- `Add()` 或 `AddRange()` 方法
- 编辑
- 打印
- `Main()` 方法
- `MakeCustomerARisk()` 方法
- 导航属性
- 预先加载
- 输出窗口
- `ShowAllOrders()` 方法
- `PrintAllCustomersAndCreditRisks()` 方法

## UI 与数据绑定
- `BasicStringFunctionality()` 方法
- `BeginInvoke()` 方法
- 二进制应用程序标记语言 (BAML)
- `BinaryFormatter` 类型
- `BinaryFormatter.Serialize()` 方法
- `Deserialize()` 方法
- 网络流
- `SaveAsBinaryFormat()` 方法
- 二元运算符
- 绑定通知系统
- 添加绑定和数据
- 可观察模型
- `nameof` 方法
- `PropertyChanged` 事件
- 可观察模型（参见 可观察模型）
- 车辆数据
- `BuildTableRelationship()` 辅助函数
- `BundleConfig`
- C# 访问修饰符
- 回调函数
- `CallMeHere()` 方法
- `Cancel()` 方法
- `CanExecute` 方法
- `CanHelpExecute()` 方法
- `CarLotMVC` 项目（参见 模型-视图-控制器 (MVC) 模式）

## 数组与枚举
- C# 构造
- 数组
- `ArrayOfObjects()` 方法
- 创建
- `GetStringArray()` 方法
- 隐式类型本地数组
- 初始化语法
- `JaggedMultidimensionalArray()`
- `PrintArray()` 方法
- `RectMultidimensionalArray()`
- `Reverse()`/`Clear()` 方法
- `SimpleArrays()` 方法
- `System.Array` 类
- `System.Object.GetType()` 方法
- `enum` 类型
- 定义
- 枚举值
- `Enum.GetUnderlyingType()` 方法
- 魔数
- 名称-值对
- 存储值
- `System.Enum` 类型
- 基础类型

## 方法参数与类型
- 变量声明
- 方法，参数修饰符
- `CalculateAverage()` 方法
- `DisplayFancyMessage()` 方法
- 逻辑参数
- 方法重载
- 命名参数
- 可选参数
- `out` 修饰符
- 输出参数
- 位置参数
- 引用参数
- 按值传递
- 按变量传递
- 可为空类型
- 赋值运算符
- 条件运算符
- 数据类型
- 相等运算符
- `GetBoolFromDatabase()` 方法
- `if/else` 条件
- 空合并运算符
- `PointRef` 类型
- 矩形类型
- `SendAPersonByReference()` 方法
- `SendAPersonByValue()` 方法
- 值类型与引用类型
- 结构体
- 自定义构造函数
- 默认构造函数
- 定义
- 类型
- 变量创建

## 动态编程与扩展
- C# `dynamic` 关键字
- 动态数据变量
- 限制
- 实际用途
- 作用域
- C# 扩展方法
- 公共中间语言 (CIL)，动态程序集

## 迭代与循环
- C# 迭代构造
- `foreach` 循环
- `for` 循环
- `while` 和 `do/while` 循环

## 命名空间与类库
- 类库
- 配置文件架构
- 自定义命名空间
- `BinaryFormatter` 类
- `Circle.class`
- 类定义
- 编译时错误
- 自定义别名
- 默认命名空间
- 完全限定名称
- `My3DShapes` 命名空间

# 术语表

- `MyShapes` 命名空间
- 名称冲突
- 根命名空间
- `ShapesLib.cs`
- .NET 程序集
- 抽象基类
- 添加引用对话框
- `.assembly extern` 令牌
- 程序集的元数据
- `CarLibrary.dll`
- C# 类库
- C# 客户端应用程序
- CIL 代码、元数据和程序集清单
- CLR 头
- 代码库
- 代码复用
- 跨语言继承
- `DerivedCars.cs`
- 嵌入资源

## 索引

- 探索 CIL
- GUI 编辑器
- GUI 属性编辑器
- `ildasm.exe`
- 清单数据
- 自描述
- 唯一类型
- 可版本化单元
- Visual Basic 控制台应用程序
- Windows 文件头
- XML 配置文件
- 私有程序集
- App.Config 文件
- 配置文件
- `CSharpCarClient.exe`
- `MyLibraries` 子目录
- `privatePath` 属性
- 探测过程
- 版本号
- 发布者策略程序集
- 禁用策略
- 输入参数
- `<codeBase>` 元素
- `publickeytoken` 值
- 共享程序集
- `AssemblyInfo.cs` 文件
- 程序集级属性
- 程序集清单
- `bindingRedirect`
- `CarLibrary 2.0.0.0`
- 命令提示符
- 配置文件
- 控制台窗口
- 当前版本
- 数字签名
- `gacutil.exe`
- 高层库
- 历史 GAC
- `MyTestKeyPair.snk`
- 引用的库
- `SharedCarLibClient`
- `SharedCarLibClient.exe`
- `*.snk` 文件
- 强名称
- Visual Studio
- `System.Configuration` 命名空间
- `ClearErrors()` 方法
- 客户端脚本
- `CloneMe()` 方法
- `CloseConnection()` 方法
- 集合类
- 数组
- 泛型集合（参见 泛型集合）
- 非泛型集合（参见 非泛型集合）
- `System.Collections`
- `ArrayList`
- 类
- 关键接口
- 类型
- 类型
- `ColorChanged()` 方法
- `Commit()` 方法
- 公共中间语言 (CIL)
- `AppDomain.DefineDynamicAssembly()` 方法
- `AppDomain.DefineDynamicModule()` 方法
- 属性
- 优势
- `Calc` 类
- `CILCarClient.exe`
- `CILCars.dll`
- C# 关键字
- `CreateMyAsm()` 方法
- 创建 `MyAssembly.dll`
- 自定义构造函数
- 数据类型映射
- 定义构造函数
- `DefineDefaultConstructor()` 方法
- 定义字段数据
- 指令和属性
- 程序集声明
- `CILTypes` 程序集
- `CILTypes.il` 文件
- `.class` 指令
- 通用程序集级指令
- CTS 结构
- 定义类类型
- 枚举属性
- 外部程序集
- 泛型成员
- 实现接口
- `MyBaseClass` 命名空间
- `.namespace` 指令
- 类型参数
- `Emit()` 方法
- `.field` 指令
- `HelloWorld` 类类型
- 成员参数
- 助记符区分
- `ModuleBuilder` 类型
- 模块集
- 动机
- .NET 应用程序
- .NET 类库
- 操作码
- 迭代结构
- 局部变量声明
- 映射参数
- `.maxstack` 指令
- 成员实现
- 非静态方法
- 以弹出为中心
- 主要基于栈
- `this` 引用
- `OpCodes.Call` 方法
- 平台特定指令
- 属性和方法
- 压栈和出栈
- 往返工程
- 分支/循环结构
- C# 控制台应用
- 代码标签
- 通用 `ilasm.exe`
- 默认构造函数
- `HelloProgram.il` 文件
- `*.il` 文件
- 以加载为中心
- `MessageBox.Show()` 方法
- `mscorlib`
- `peverify.exe`
- `SayHello()` 方法
- 字符串成员变量
- `System.AppDomain` 类型
- `System.Reflection.Emit.ILGenerator`
- `System.Reflection.Emit` 命名空间
- `TypeAttributes` 枚举
- 公共语言运行时 (CLR)
- 定义
- 关键区别
- `mscoree.dll`
- 公共语言规范 (CLS)
- 符合性
- 编程结构
- 规则
- 公共类型系统 (CTS)
- 类类型
- 委托类型
- 枚举类型
- 接口类型
- 内置数据类型
- 结构类型
- 类型成员
- 比较运算符
- 组件对象模型 (COM)
- `ConfigureGrid()` 函数
- `Console.WriteLine()` 方法
- `Contact()` 操作方法
- `ControlTemplate` 类
- `Convert()` 方法
- `ConvertBack()` 方法
- `Cookie`
- `CookieStateApp`
- 定义
- `HttpCookie.Expires` 属性
- `HttpRequest.Cookies` 属性
- C# 参数修饰符
- C# 编程
- `BigInteger` 数据类型
- 类层次结构
- 条件运算符
- 数据类型转换
- `checked` 关键字
- `class Program`
- 隐式拓宽
- 缩窄操作
- 项目级溢出/下溢数据检查
- `unchecked` 关键字
- `if/else` 语句
- 隐式类型局部变量
- `DeclareExplicitVars()` 方法
- 限制
- 强类型数据
- 用途
- 内部数据类型
- 迭代构造（参见 C# 迭代构造）
- `Main()` 方法（参见 `Main()` 方法）
- 数值系统类型
- 解析值
- 关系/相等运算符
- `SimpleCSharpApp`
- `switch` 语句
- `System.Boolean` 数据类型
- `System.Char` 类型
- `System.Console` 类（参见 `System.Console` 类）
- `System.DateTime`
- `System.Environment` 类（参见 `System.Environment` 类）
- `System.String`
  - 基本字符串操作
  - 连接
  - 转义字符
  - 不可变性
  - 成员
  - `StringBuilder`
  - 字符串相等性
  - 字符串插值
  - 逐字字符串
- `System.TimeSpan`
- 变量声明
- C# 编程语言
  - 匿名类型
    - 定义
    - 相等性
    - 内部表示
    - `ToString()` 和 `GetHashCode()` 实现
  - 自定义类型转换
    - 类类型
    - 自定义转换例程
    - 显式转换，`Square` 类型
    - 隐式转换例程
    - 数值转换
  - 扩展方法
    - 定义
    - 导入
    - 智能感知
    - 接口
    - 调用
  - 索引器定义，针对接口类型
  - 索引器方法
    - 多维
    - 重载
    - 字符串索引值
  - 运算符重载
    - 二元运算符
    - 相等运算符
    - `MiniVan` 类
    - `+=` 和 `–+` 运算符
    - 一元运算符
  - 指针类型
    - 字段访问
    - 关键字
    - 固定引用
    - `sizeof` 关键字
    - `stackalloc` 关键字
    - 不安全（和安全）交换函数
    - `unsafe` 关键字
- `Create()` 操作方法
- `CreateDataReader()` 方法
- `CurrentNumberChanged()` 方法
- 自定义命令
  - `AddCarCommand`
    - 命令类
    - XAML
  - `CommandManager`

# 命令模式

## 创建 `CommandBase` 类

## 更新 `ChangeColorCommand` 类

## `ICommand` 接口

## `RemoveCarCommand`

### 命令类

### XAML

## 测试应用程序

## 更新 `MainWindow.xaml`

## 更新 `MainWindow.xaml.cs`

# `CustomDepPropApp`

# 自定义泛型

## `default` 关键字

## `DisplayBaseClass<T>` 方法

## `Point<T>` 类型

## `Swap<T>` 方法

## 类型参数

# 自定义方法

# C# Windows 操作系统

## .NET 框架文档系统

## Visual Studio 2015 专业版 IDE

## Visual Studio Community IDE

## 类设计器工具箱

## 类详细信息窗口

## 类关系图文件

## 类关系图查看器

## 类可视化

## 项目类型

## Visual Studio Express IDE

## 添加引用

## Express for Web

## 成员

## 创建新项目

## 对象浏览器

## 项目属性窗口

## 设置断点

## 解决方案资源管理器

## 工具

# `![images](img/image01664.jpeg)` D

# 数据适配器

## 用单个表填充 `DataSet`

## 将数据库名称映射为友好名称

## 成员，`DbDataAdapter` 类

## 多表 `DataSet` 对象和数据关系

## 属性

## 强类型

# 数据注解

## `ErrorTemplate`

## `System.ComponentModel.DataAnnotations`

## 验证错误

# `DataColumn`

## 添加对象

## 自动递增字段

## 开发

## 属性

# 数据提供程序工厂模型

## `<connectionStrings>` 元素

## `DbProviderFactory`

## 缺点

## `Main()` 方法

## `System.Configuration.dll`

## `System.Data.Common` 命名空间

# 术语索引

- `System.Data.OleDb`
- `DataRowExtensions.Field<T>()` 扩展方法
- `DataRows`
- `DataRowVersion` 属性
- `DataTable.NewRow()` 方法
- 关键成员
- `RowState` 属性
- `DataSet` 结构剖析
- 开发
- `ExtendedProperties` 属性
- LINQ（*参见* LINQ 编程）
- 方法
- 属性
- `Tables` 属性
- `DataSet Extensions Library`
- `DataTable.NewRow()` 方法
- `DataTableReader` 对象
- `DataTables` 绑定
- Windows Forms GUI
- `DataView` 类型
- 删除行
- 从泛型列表填充数据
- 初始 GUI
- 选择行
- 更新行
- 插入到 DataSets
- 关键成员
- LINQ 编程
- 在 DataSet 中获取数据
- 使用 `DataTableReader` 对象处理
- 以二进制格式序列化
- 以 XML 格式序列化
- `DbDataAdapter` 类
- 默认应用程序域
- `AssemblyLoad` 事件
- 已加载的程序集
- 默认构造函数
- `Delegate.Combine()` 方法
- `Delegate` 类型
- `BeginInvoke()` 方法
- `BinaryOp` 类
- C# 匿名方法
- `AboutToBlow` 事件
- 访问局部变量
- `Car` 类
- 伪代码
- C# 事件
- `Accelerate()` 方法
- `add_Exploded()` 方法
- 样板代码
- `CarDelegate`
- `CarEngineHandler` 对象
- `CarEvents`
- 清理事件调用
- 自定义事件参数
- 创建自定义方法
- 事件注册
- `Generic EventHandler<T>` 委托
- 传入事件
- 注册和注销方法
- `remove_Exploded()` 方法
- 定义
- 委托对象
- `EndInvoke()` 方法
- `GenericDelegate`
- 泛型
- `Action<>` 和 `Func<>` 委托
- `MyGenericDelegate<T>`
- `StringTarget()` 方法
- `Invoke()` 方法
- `Main()` 方法
- `MyDelegate`
- `MyOtherDelegate`
- 对象状态通知
- `Accelerate()` 方法
- `CarDelegate`
- `CarEngineHandler`
- `listOfHandlers`
- `Main()` 方法
- 方法组转换语法
- 多播启用
- `OnCarEngineEvent()` 方法
- `Program` 类
- `RegisterWithCarEngine()` 辅助方法
- `RegisterWithCarEngine()` 方法
- `Remove()` 方法
- 更新
- 伪代码
- `SimpleDelegate`
- `SimpleMath`
- `SquareNumber()` 方法
- `System.Delegate` 基类
- `System.MulticastDelegate`
- `Delete()` 操作方法
- `DeleteAsync()` 扩展方法
- `DeleteCar()` 方法
- `Delete()`/`DeleteAsync()` 方法
- `DependencyProperty.Register()` 方法
- `Dequeue()` 方法
- `Details()` 操作方法
- 断开连接的功能
- 配置数据适配器
- 定义初始类类型
- 实现 `GetAllInventory()`
- 实现 `UpdateInventory()`
- 设置版本号
- 测试断开连接层。*参见* `DataSet`
- `DisplayDefiningAssembly()`
- `DisplayDelegateInfo()` 方法
- `DisplayMessage()` 方法
- `DisplayTable()` 辅助方法
- `Dispose()` 方法
- 分布式组件对象模型 (DCOM)
- 分布式系统
- 下载缓存
- `DownloadStringAsync()` 方法
- `DoWork()` 方法
- 动态数据
- COM 互操作痛点
- 使用 C# 的 COM 互操作
- 不使用 C# 的 COM 互操作
- 互操作元数据
- 主互操作程序集
- 动态语言运行时 (DLR)
- 表达式树
- `System.Dynamic` 命名空间
- `![images](img/image01664.jpeg)` E
- `Edit()` 操作方法
- `Enable()` 方法
- `EnableAnnotations()` 方法
- 封装
- 自动属性
- 默认值
- `DisplayStats()` 方法
- 期望的属性语法
- 只读自动属性的初始化
- 属性语法
- 只写属性
- C# 访问修饰符
- C# 类类型
- `Car` 变量插入
- 成员变量
- 对象分配
- `PrintState()`
- `SpeedUp()`
- 类定义
- 常量字段数据
- 构造函数
- 自定义构造函数
- 默认构造函数
- 关键字
- `构造函数链`
- `构造函数流程`
- `IntelliSense`
- `Main()` 方法
- `可选参数`
- `SetDriverName()`
- `.NET 属性`
- `对象初始化语法`
- `自定义构造函数`
- `初始化数据`
- `objectInitializers`
- `点对象`
- `OOP`
- `Draw()` 方法
- `封装`，作用
- “has-a”关系
- `继承`，作用
- “is-a”关系
- `多态`
- `分部类`
- `属性`
- `只读属性`
- `static 关键字`
- `导入静态成员`
- `静态类`
- `静态构造函数`
- `静态字段数据`
- `静态方法`
- `工具类`
- `WriteLine()` 方法
- `静态属性`
- `传统访问器与修改器`
- `只写属性`
- `EndInvoke()` 方法
- `Enqueue()` 方法
- `EnterLogData()` 方法
- `实体数据模型 (EDM)`
- `实体数据模型 XML (EDMX) 文件`
- `实体框架`
- `AddRecords()` 方法
- `AutoLotConsoleApp`
- `ADO.NET EDM 项目项插入`
- `AutoLotConnection`
- `configSection`
- `Customer 与 Orders 关系`
- `数据注解`
- `数据库选择`
- `DbSet<TEntity>` 属性
- `默认映射`
- `设计器生成的类`
- `EDM 生成`
- `实体名称`
- `FluentAPI`
- `Key 特性`
- `Order 类`
- `Orders 与 Inventory 关系`

- `StringLength 特性`
- `SuppressMessage 特性`
- `table 特性`
- `AutoLotDAL 版本 4`（*参见* `AutoLotDAL 版本 4`）
- `AutoLot 数据库`，`Inventory 表`
- `构建块`
- `DbContext 类`
- `DbSet<T>`
- `空代码优先模型`
- `实体状态`
- `System.Data.Entity.dll 程序集`
- `事务支持`
- `并发`
- `连接层`
- `约定与配置`
- `DataSet 类`
- `断开层`
- `EDM`
- `EDMX 文件`
- `目标`
- `内部应用程序`
- `拦截`
- `ConsoleWriterInterceptor`
- `DatabaseLogger 拦截器`
- `IDbCommandInterceptor 接口`
- `注册`
- `WriteInfo()` 方法
- `LINQ 查询`
- `LINQ to SQL`
- `迁移`
- `基线迁移`
- `并发检查`
- `Credit Risk 类`
- `Customer 类`
- `Inventory 类`
- `__MigrationHistory 表`
- `Order 类`
- `Seed()` 方法
- `System.InvalidOperationException`
- `Timestamp 属性`
- `模型类`（*参见* `模型类`）
- `ObjectContext 类`
- `访问`
- `ObjectMaterialized 事件`
- `SavingChanges 事件`
- `POCO 类`
- `运行时`
- `SQL Server Express`
- `表适配器支持的方法`
- `事务测试`
- `实体框架 (EF)`
- `ExecuteNonQuery()` 方法
- `ExecuteReader()` 方法
- `文件 I/O`
- `BinaryReader 对象`
- `BinaryWriter 对象`
- `Directory.GetLogicalDrives()` 方法
- `DirectoryInfo.CreateSubdirectory()` 方法
- `DirectoryInfo 类型`
- `DriveInfo.GetDrives()` 方法
- `文件类型`
- `FileAccess 枚举`
- `以文件为中心的成员`
- `FileInfo.AppendText()` 方法
- `FileInfo 类`
- `FileInfo.Create()` 方法
- `FileInfo.CreateText()` 方法
- `FileInfo.Open()` 方法
- `FileInfo.OpenText()` 方法
- `FileInfo 类型`
- `FileMode 枚举`
- `FileShare 枚举`
- `FileStream 对象`
- `FileSystemEventHandler`
- `FileSystemInfo 类型`
- `FileSystemInfo 基类`
- `FileSystemWatcher 类型`
- `GetFiles()` 方法
- `GetStringBuilder()` 方法
- `MemoryStream 对象`
- `MyFolder 目录`
- `Stream 类`
- `CreateText()` 方法
- `File.CreateText()` 方法
- `FileStreams 类型`
- `StreamReader 类型`
- `StreamWriter 类型`
- `StringReader 类型`
- `TextReader 类`
- `TextWriter 类`
- `StringReader 对象`
- `StringWriter 对象`
- `System.IO 命名空间`
- `System.IO.NotifyFilters 枚举`
- `Fill()` 方法
- `FilterConfig`
- `FormatNumericalData()` 函数
- images G
- `泛型集合`
- `优势`
- `类型参数`
- `约束`
- `泛型类/结构`
- `泛型接口`
- `泛型项`
- `泛型成员`
- `运算符约束`
- `where 子句`
- `GetAllInventory()`
- `GetAllInventoryAsList()` 方法
- `GetChildren()` 方法
- `GetCoffee()` 函数
- `GetCommandLineArgs()` 方法
- `GetErrors` 方法
- `GetInventory()` 方法
- `GetInventory(int id)` 方法
- `GetOneAsync()` 方法
- `GetOne()` 方法
- `GetPerson()`
- `GetValue()` 方法
- `Global.asax.cs` 文件
- `全局程序集缓存 (GAC)`
- `全局唯一标识符 (GUID)`
- 图形渲染，WPF
    - 添加矩形、椭圆和线条
    - 画刷和画笔
    - `Brush` 派生类型
    - 在代码中配置
    - 配置画笔
    - 使用 Visual Studio 配置
    - 绘图和几何图形
        - 使用几何图形构建 `DrawingBrush`
        - 在 `DrawingImage` 中包含绘图类型
        - `Drawing` 类
        - `Drawing` 派生类型
        - `DrawingImage`
        - `Drawing` *与* `Shape` 类型
        - 使用 `DrawingBrush` 进行绘制
    - 图形变换（*参见* 图形变换）
    - 选项
    - 路径
        - `Geometry` 派生类
        - 关键成员
        - 迷你语言
    - 折线和多边形
    - 移除矩形、椭圆和线条
    - `Shape` 基类
    - 矢量图像（*参见* 矢量图像）
    - 视觉层（*参见* 视觉层）
    - Visual Studio 变换编辑器（*参见* Visual Studio 变换编辑器）
- 图形变换
    - 添加最终的 `<ToggleButton>`
    - 添加最终的布尔成员变量
    - 带有倾斜变换的 `Button`
    - `Click` 事件处理程序
    - 缩放 20% 的 `Ellipse`
    - 带有旋转变换的 `Rectangle`
    - 渲染整个 `<DockPanel>`
    - 响应键盘输入的 `TextBox`
    - 旋转并倾斜的 `TextBox`
    - `Transform` 派生类
    - 未定义的裁剪区域
![images](img/image01664.jpeg) H
- `HasErrors` 属性
- `HelpExecuted()` 方法
- HTML
    - 定义
    - 文档结构
    - 表单
    - Visual Studio
- HTTP
    - 浏览器统计信息
    - `btnGetFormData_OnClick` 值
    - `HttpRequest` 类类型
    - `HttpRequest.Form` 属性
    - `HttpRequest.QueryString` 属性
    - `HTTPResponse` 类型
    - `HttpResponse.Write()` 方法
    - `HttpResponse.WriteFile()` 方法
    - 方法
    - 属性
    - 用户重定向
    - `IsPostBack` 属性
    - `MapPath()` 方法
    - 请求/响应周期
    - `SaveAs` 方法
    - 无状态协议
    - `Text` 属性
    - `ValidateInput()` 方法
- `HttpRequest.Browser` 属性
![images](img/image01664.jpeg) I
- `IAsyncResult` 接口
- `IDbCommand` 接口
- `IDbDataAdapter` 和 `IDataAdapter` 接口
- `IgnoreRoute()` 方法
- `ImageMagick` 工具
- `即时模式` 图形系统
- `Index()` 操作方法
- 索引器方法
- 继承与多态
    - 抽象类
    - 基类/派生类

# 基本机制

- `Car` 类
- 包含/委托
- `GetBenefitCost()`
- “has-a” 关系
- `Main()` 方法
- 嵌套类型定义
- 控制基类
- `Employee.cs` 和 `Employee.Core.cs` 文件
- `GiveBonus()`
- “is-a” 关系
- `Manager` 类
- 主父类
- `Main()` 方法
- `ObjectOverrides`
- Person 类
- 静态成员
- `System.Object`
- `System.Object.Equals()`
- `System.Object.GetHashCode()`
- `System.Object.ToString()`
- 多个基类
- 父类
- 多态接口
    - 抽象方法
    - `Draw()` 方法
    - `Main()` 方法
    - 隐藏
    - 形状层次结构
    - 虚方法和抽象方法
- `protected` 关键字
- `SalesPerson` 类
- `密封` 类
- `sealed` 关键字
- 密封虚成员
- `virtual` 和 `override` 关键字
- Visual Studio 类图
- Visual Studio IDE
- `InitializeComponent()` 方法
- `INotifyPropertyChanged` 接口
- `InsertAuto()` 方法
- `InsertCar()` 方法
- `InsertNewElement()` 方法
- 接口
    - 抽象基类
- 抽象成员
- 数组
- `CloneMe()` 方法
- 克隆过程
- 名为 `Point` 的类
- `ICloneable` 接口
- `MemberwiseClone()` 方法
- `PointDescription` 类型
- 自定义接口
- 访问修饰符
- 类/结构体
- 编译器错误
- `IPointy`
- 命名空间
- 只读属性
- 显式接口实现
- `Draw()` 方法
- `InterfaceNameClash`
- `Octagon` 类型
- `Hexagon` 类型
- `IComparable` 接口
- `Car` 类
- 自定义静态属性
- 定义
- `int` 数据类型
- 内部 `CarID`
- 返回值
- 排序顺序
- `System.Array` 类
- `IDbConnection`
- `IDraw3D` 接口
- `IEnumerable` 和 `IEnumerator`
- 数组类型
- `Garage`
- `GetEnumerator()` 方法
- 迭代器方法
- 命名迭代器
- `System.Collections` 命名空间
- 实现
- `InterfaceHierarchy`
- `BitmapImage`
- 绘制行为
- `IAdvancedDraw`
- `MIInterfaceHierarchy`
- 以渲染为中心的接口
- `InvalidCastException`
- `Main()` 方法
- 方法返回值
- 空引用
- `ThreeDCircle` 和 `Hexagon`
- 类型
- Visual Studio 类图
- Visual Studio 支持
- `Interlocked.Exchange()` 方法
- Internet 信息服务 (IIS)
- 默认网站节点
- Express
- 虚拟目录
- `Inventory()` 方法
- `InventoryList`
- `Clear` 方法
- `NotificationCollectionChangedAction.Add` 值
- `NotificationCollectionChangedAction.Remove` 值
- `OnCollectionChanged` 方法
- `RemoveAt` 方法
- `Invoke()` 方法
- `IsEvenNumber()` 方法
- ![images](img/image01664.jpeg) J, K
- JavaScript 对象表示法 (JSON)
- ![images](img/image01664.jpeg) L
- Lambda 表达式
    - 剖析
    - Lambda 与单语句成员实现
    - 多个/零个参数
    - 处理参数，多语句
    - 改造 `CarEvents`
    - `SimpleLambdaExpressions`
    - `LambdaExpressionSyntax()` 方法
- `语言集成查询` (LINQ)
- `LayoutTransform` 属性
- `LinqOverDataTable()` 方法
- LINQ 编程
    - `DataRowExtensions.Field<T>()` 扩展方法
    - DataSet 扩展库
    - 填充新的 DataTable
    - 兼容 LINQ 的 DataTable
- LINQ 编程模型
    - 聚合操作
    - 匿名类型
    - C# LINQ 查询运算符
    - `Count()` 扩展方法，`Enumerable` 类
    - 数据类型
    - 去除重复
    - `Reverse<>()` 扩展方法
    - 选择语法
    - 排序表达式
    - 数据子集
    - 核心 LINQ 程序集
    - 数据，API 用途
    - `DataSet`
    - 实体
    - 表达式
    - 扩展方法
    - Lambda 表达式
    - 局部变量
    - 对象和集合初始化语法
    - 查询
        - 和扩展方法
        - 和局部变量
        - 包含的子对象
        - 延迟执行
        - 可枚举类型和匿名方法
        - 可枚举类型和 Lambda 表达式
        - 可枚举类型和原始委托
        - 过滤数据，`OfType<T>()`
        - 即时执行，作用
        - 非泛型集合
        - 查询表达式
        - 查询运算符
        - `QueryOverStrings()` 方法
        - 结果集
        - 维恩图工具
        - XML
- LINQ 技术
- LINQ to SQL
- LINQ to XML
    - 内存中的 XML 文档
    - GUI
    - 辅助类
    - `Inventory.xml` 文件
    - Windows Forms 应用程序
    - `Inventory.xml` 文件
    - `LinqToXmlFirstLook` 项目
    - `System.Xml.dll` 程序集
    - `System.Xml.Linq` 命名空间
        - 轴方法
        - 类层次结构
        - 成员
        - `XNamespace`
    - 自顶向下的代码
    - VB 字面量语法
    - `XElement` 和 `XDocument`
    - 数组和容器
    - 示例
    - 假设的样式表
    - 库存项
    - `Load()` 和 `Parse()` 方法
    - `SimpleInventory.xml` 文件
    - UTF-8 编码
    - `XmlDocument` 和 `XmlElement` 类
    - XML 文档创建
- `ListInventory()` 方法
- `Load()` 方法
- `LogicalTreeHelper` 类

# 索引

- `LookUpColorsForMake()`方法
- `MagicEightBallServiceLib`
- `Main()`方法
- 应用程序错误代码
- 命令行参数
- `Program`类
- 重构
- 变体
- `MapPath()`方法
- `MapRoute()`方法
- 元数据交换（MEX）
- 方法重载
- `Add()`方法
- 类定义
- `IntelliSense`列表
- Microsoft 消息队列（MSMQ）
- Microsoft .NET 平台
- 程序集清单
- 程序集/命名空间/类型区分
- 基类库
- CIL（*参见* 公共中间语言（CIL））
- CLI 分区
- CLR（*参见* 公共语言运行时（CLR））
- CLS（*参见* 公共语言规范（CLS））
- 公共语言运行时
- 公共语言规范
- 公共类型系统

# .NET 与 C# 编程核心概念

## COM 与 .NET 基础
- COM 编程模型
- C# 编程语言
- 特性
- `ildasm.exe`
- CIL 代码
- 清单数据
- 元数据
- IL 指令
- 托管代码 vs. 非托管代码
- Mono 项目
- 多语言应用程序
- 命名空间编程
- .NET Core 框架
- .NET 发行版
- .NET 元数据
- .NET 命名空间
- 根命名空间
- `Windows\Assembly\GAC`
- Microsoft 事务服务器（MTS）

## 数据访问与实体框架
- 模型类
- `DbSet<Car>` 集合
- LINQ 查询
- `Main()` 方法
- 导航属性
- 预先加载
- 显式加载
- JOIN 操作
- 延迟加载
- `virtual ICollection<Order>`
- `PrintAllInventory()` 方法
- 记录删除
- `EntityState`
- `Find()` 方法
- 记录插入
- 记录更新
- `SqlQuery`

## ASP.NET MVC 模式
- 模型-视图-控制器（MVC）模式
- 添加
- ASP.NET Web Forms
- `AutoLotDAL` 项目
- 组件
- `App_Start` 文件夹
- ASP.NET 文件夹
- Bootstrap
- `Content` 文件夹
- `Controllers` 文件夹
- `Fonts` 文件夹
- `Models` 文件夹
- 项目根文件
- `Scripts` 文件夹
- `Views` 文件夹
- 控制器和动作
- `ActionResult` 派生类
- `Create()` 动作方法
- `Delete()` 动作方法
- `Details()` 动作方法
- `Dispose()` 方法
- `Edit()` 动作方法
- 库存仓库
- `Index()` 方法
- 库存控制器
- `InventoryController.cs` 类
- Web 启动动作更新
- 约定优于配置
- 创建视图
- 添加库存视图
- 防伪令牌
- `BeginForm()` HTML 辅助方法
- `EditorFor()` HTML 辅助方法
- `LabelFor` 辅助方法
- 删除视图
- 详细信息视图
- 编辑视图
- 主页更新
- 索引视图
- 数据注解
- `DisplayFor()`
- `DisplayNameFor()` HTML 辅助方法
- GlyphIcons
- 页眉更新
- 更新后的表格
- 布局
- 布局视图更新
- 模型
- MVC5
- MVVM
- NuGet 包更新
- 分部视图
- 项目创建
- 身份验证选项
- 生成的文件和文件夹
- 新建 ASP.NET Web 应用程序
- 选择
- Razor 视图引擎
- HTML 辅助方法
- Razor 委托
- Razor 函数
- Razor 语法
- 移除
- 路由
- `ActionLink()` HTML 辅助方法
- `Contact()` 动作方法
- 创建
- `_Layout.cshtml` 文件
- URL 模式
- 强类型视图
- `TempData`
- 测试驱动
- 验证
- 客户端
- 服务端
- `ViewBag`
- `ViewData`
- 视图模型
- 模型-视图-视图模型（MVVM）模式
- 贫血模型
- 应用程序
- `AutoLotDAL`
- 基类
- `INotifyPropertyChanged`
- 库存分部
- `ConnectionStrings` 节点
- 定义
- 实现
- 按钮命令绑定语句
- 数据源
- `ObjectMaterialized` 事件
- 模块级属性
- `Monitor.Enter()` 方法
- 多表 `DataSet` 对象和数据关系
- 建立表关系
- 显示数据
- 在相关表之间导航
- 按钮的点击事件处理程序
- 指定客户 ID 时的输出
- 客户订单信息的用户界面
- 准备工作
- 准备数据
- 更新数据库表

## 多线程与同步
- 多线程应用程序
- `AutoResetEvent` 类
- 后台线程
- 前台线程
- 操作系统/公共语言运行时
- `ParameterizedThreadStart` 委托
- 同步
- 特性
- C# `lock` 关键字
- `System.Threading.Interlocked` 类型
- `System.Threading.Monitor` 类
- 同步线程
- `System.Threading` 命名空间
- `ThreadStart` 委托
- `MyLocalVariables()` 方法
- `nameof` 方法
- `NarrowingAttempt()` 方法
- .NET 委托
- .NET 平台
- 上下文灵活类型和上下文绑定类型
- 上下文绑定对象
- 新的应用程序域
- 自定义应用程序域
- 以编程方式卸载 `AppDomain`
- 对象上下文检查
- 进程的模块集
- 进程的线程集
- 以编程方式启动和终止进程
- 正在运行的进程
- `Start()` 方法
- 静态 `Process.GetProcessById()` 方法
- `System.AppDomain` 类
- `System.Diagnostics` 命名空间
- `system.diagnostics.process`
- 非泛型集合
- 性能问题
- 类型安全问题

## 垃圾回收与对象生命周期
- 对象代
- 对象生存期
- 应用程序根
- CIL `newobj` 指令
- 类、对象和引用
- 并发后台垃圾回收
- 并发垃圾回收
- 可释放对象
- 可终结和可释放类型
- 可终结对象
- 终结过程
- 重写 `System.Object.Finalize()`
- 延迟对象实例化
- `MakeACar()` 方法
- 将对象引用设置为 `null`
- `System.GC` 类型
- 垃圾回收
- 成员选择

## 面向对象编程 (OOP)
- 面向对象编程 (OOP)
- `Draw()` 方法
- 封装，作用
- “has-a”关系
- 继承
- 控制基类
- `Employee.cs` 和 `Employee.Core.cs` 文件
- `Manager` 类
- `protected` 关键字
- `SalesPerson` 类
- 密封类
- 继承，作用
- “is-a”关系
- 多态
- 抽象类
- 抽象方法
- `GiveBonus()`
- `Main()` 方法
- 密封虚拟成员
- 隐藏
- 形状层次结构
- 虚拟方法和抽象方法
- `virtual` 和 `override` 关键字
- Visual Studio IDE
- 多态性
- `ObjectResourcesApp`

## 对象序列化
- 对象序列化
- 自定义序列化过程
- 格式化程序
- `BinaryFormatter` 类型
- `Deserialize()` 方法
- `IFormatter` 类型
- `IRemotingFormatter` 接口
- `Person` 类型
- `Serialize()` 方法
- `SoapFormatter` 类型
- 类型保真度
- `XmlSerializer` 类型
- `GetObjectData()` 方法
- `ISerializable` 接口
- `ISerializable` 对象
- `MyStringData`
- 对象图
- 对象集
- 私有字段
- 公共字段
- 公共属性
- 可序列化类型
- `SerializationInfo` 参数
- `StreamingContextStates` 枚举
- 字符串数据
- `System.Object`
- `System.Runtime.Serialization` 命名空间
- `UserPrefs` 类

## WPF 数据绑定与通知
- 可观察模型
- 集合
- 脏标记
- `IList<Inventory>` (`参见` `InventoryList`)
- `Inventory` 类
- `MainWindow.xaml.cs`
- 通知
- `NotifyCollectionChangedAction` 枚举值
- `NotifyCollectionChangedEventArgs` 构造函数选项
- `UpdateSourceTrigger` 值
- `INotifyPropertyChanged` 事件
- `INotifyPropertyChanged` 接口
- `OnPropertyChanged` 辅助方法
- `PropertyChangedEventArgs` 构造函数
- `Ok()` 方法
- `OnCarEngineEvent()` 方法
- `OnStart()` 方法
- `OnStop()` 方法
- `OnTransformDirty()` 方法

# 索引

- `OpenConnection()` 方法
- ![images](img/image01664.jpeg) P
- `Parallel.ForEach()` 方法
- `Parallel.For()` 方法
- `Parallel.Invoke()` 方法
- 并行 LINQ 查询 (PLINQ)
- `AsParallel()` 扩展方法
- `cancellation`
- `nonparallel version`
- `ParallelEnumerable` 类
- `Parallel programming`
- `CancellationTokenSource` 类
- `data parallelism`
- `System.Threading.Tasks` 命名空间
- `System.Threading.Tasks.Parallel` 类
- `Task` 类
- `task parallelism`
- `Task Parallel Library` (TPL)
- `thread affinity`
- `ParseFromStrings()` 方法
- `PartialView()` 方法
- `plain old CLR objects` (POCOs)
- `Polymorphism`
- `PopulateDocument()` 方法
- `PostAsJsonAsync()` 扩展方法
- `PostInventory()` 方法
- `Pre-WPF solutions`
- `PrintDataSet()` 方法
- `PrintNumbers()` 方法
- `PrintTime()` 方法
- `ProcessCreditRisk()` 方法
- `ProcessFiles()` 方法
- `ProcessIntData()` 方法
- `PutInventory()` 方法
- Q
- `Queued Components` (QC)
- `Queuing data`
- R
- `Read()` 方法
- `RegisterWithCarEngine()` 方法
- `Remove()` 方法
- `RemoveAt` 方法
- `remove_Exploded()` 方法
- `RenderTransform` 属性
- `ResetPoint()` 方法
- `Retained-mode graphics`
- `ReverseDigits()`
- `Rollback()` 方法
- `RouteConfig`
- `RowState` 属性
- S
- `SaveAs` 方法
- `Select()` 方法
- `Serviced component`
- `Service-oriented architecture` (SOA)
- `Session data`
- `HttpSessionState` 类
- `session application GUI`
- `Session_End()`
- `Session_Start()`
- `UserShoppingCart`
- `SetBinding()` 方法
- `SetBindings()` 函数
- `SetF1CommandBinding()` 方法
- `SetValue()` 方法
- `ShowDialog()` 方法
- `ShowEnvironmentDetails()` 方法
- `ShowInstructions()` 方法
- `SimpleBoxUnboxOperation()` 方法
- `Simple Object Access Protocol` (SOAP)
- `SoapFormatter` 类型
- `ref tokens`
- `System.Runtime.Serialization.Formatters.Soap.dll`
- `SortCars()` 函数
- `SqlCommandBuilder`
- `SquareNumber()` 方法
- `Static method`
- `static Thread.GetDomain()` 方法
- `static Thread.Sleep()` 方法
- `StringConcatenation()` 函数
- `String.Format()` 方法
- `StringTarget()` 方法
- `Strongly typed Data Adapter`
- `Strongly typed DataRow`
- `Strongly typed DataSet`
- `custom aspects of AutoLot`
- `deleting data with generated code`
- `inserting data with generated code`
- `inserting into new folder`
- `invoking stored procedure`
- `selecting data with generated code`
- `viewing generated code`
- `Strongly typed DataTable`
- `Structured exception handling`
- `Accelerate()` 方法
- `application-level exceptions`
- `attributes/object serialization`
- `CarIsDeadException`
- `code snippet template`
- `custom exception`
- `prim-and-proper custom exception class`
- `ArgumentOutOfRangeException`
- `catch logic`
- `catch statements`
- `compile-time errors`
- `constructors`
- `containment/delegation`
- `data property`
- `debugging`
- `definitions`
- `filters`
- `HelpLink` 属性
- `inner exceptions`
- `Main()` 方法
- `.NET`
- `building blocks`
- `C code`
- `E_FILENOTFOUND` 常量
- `System.Exception` 基类
- `WCF service`
- `Radio` 类型
- `rethrowing exceptions`
- `StackTrace` 属性
- `system exceptions`
- `TargetSite` 属性
- `try/catch` 块
- `verbose error dump`
- `Subtract()` 方法
- `*.svc` 文件
- `svcutil.exe`
- `System.Collections.Generic`
- `Classes`
- `Dictionary<TKey,TValue>` 类型
- `initialization syntax`
- `Key Interfaces`
- `List<T>` 类
- `Queue<T>` 类型
- `SortedSet<T>` 类
- `Stack<T>` 类
- `System.Collections.ObjectModel`
- `members`
- `ObservableCollection<T>` 类
- `System.Console` 类
- `formatting`
- `Console.WriteLine()`
- `numerical data`
- `string.Format()` 方法
- `input and output`
- `members`
- `System.EnterpriseServices`
- `System.Environment` 类
- `properties`
- `ShowEnvironmentDetails()` 方法
- `System.IO.Stream` 类
- `System.Messaging`
- `System.Reflection`
- `System.Runtime.Remoting`
- `System.Threading` 命名空间
- `CLR thread pool`
- `core types`

## 索引

- 当前线程执行
- `Name` 属性
- `Priority` 属性
- 线程类型
- 实例级成员
- 静态成员
- `TimerCallback` 委托
- `System.Web` 命名空间
- `System.Windows.Markup`
- `System.Xml`
- `System.Xml.dll` 程序集
- T
  - 任务并行库 (TPL)

# 主题

## App_Theme 文件夹

## 分配

## CssStyle 属性

## 逐页级别

## 属性设置

## 选择

## 站点范围主题

## *.skin 文件

## SkinID 属性

## 样式表

# ThreadPool.QueueUserWorkItem() 方法

# Thread.Sleep() 方法

# Thread.Start() 方法

# TimerCallback 委托

# ToArray() 扩展方法

# ToolsSpellingHints_Click() 方法

# TreesAndTemplatesApp

# TryFindResource() 方法

# TryUpdateModel

# U

## Update() 方法

## UpdateCarPetName() 方法

## UpdateInventory()

## Update() 方法

# V

## ValidateCurrentNumber 方法

## ValidateInput() 方法

## 验证

### CardId

### 类

### ErrorTemplate 属性

### IDataErrorInfo 接口

### INotifyDataErrorInfo 接口

### 附加功能

### CheckMakeAndColor 辅助方法

### 代码实现

### 错误集合

### GetErrors 方法

### InventoryPartial.cs 类

### ModelT 验证

### System.Collections 和 System.ComponentModel

### ValidationError 对象

## Label 和 TextBox

## 验证控件

### 客户端表单验证

### 客户端 JavaScript 验证支持

### CompareValidator

### 数据注解

### 应用测试

### 代码

### EditItemTemplate

### FormView 控件

### InsertItemTemplate

### Inventory 类

### Inventory.cs 类

### ItemTemplate

### ModelErrorMessage 控件

### 布局

### 属性

### RangeValidator

### RegularExpressionValidator

### RequiredFieldValidator

### ValidationGroups.aspx

### ValidationSummary 小组件

### ValidatorCtrls 网站

## ValueAndReferenceTypes() 方法

## 矢量图像

### 导入图形数据

### 与符号交互

### 示例矢量图形文件转换为 XAML

### 文件夹层次结构

### 打印

### 渲染图像

### 使用 Inkscape

## 逐字字符串

## View() 方法

## 虚拟执行栈

## 虚拟成员

## 视觉层

### DrawingVisual 类

### 渲染到自定义布局管理器

### 响应命中测试操作

### Visual 基类及其派生子类

## Visual Studio

## Visual Studio 变换编辑器

### 在设计时应用变换

### 构建初始布局

### 在代码中变换 Canvas

# W

## WCF 参见 Windows Communication Foundation (WCF)

## WcfTestClient.exe

## Web API 项目

### AutoLotDAL 项目

### 移除 AutoLotEntities 变量

### AutoMapper

### CarLotWebAPI

### Add 操作

### Delete() 操作方法

### Details() 操作方法

### Edit() 操作方法

### Index() 操作方法

### 多个启动项目

### 配置

### 默认路由

### 空项目模板

### 启用属性路由

### Global.asax.cs 文件

### InventoryController.cs 类

### 库存记录

#### 添加

#### AutoMapper

#### 删除

#### 错误，Microsoft Edge 浏览器

#### GetInventory()

#### GetInventory(int id)

#### GetOneAsync() 方法

#### HttpActionResult

#### HttpResponseMessage

#### NotFound()

#### Ok() 方法

#### ResponseType 属性

#### 更新

### JSON

### 用于控制器的模型和上下文类

### 新建 ASP.NET Web 应用程序

### 新建 Web API 2 控制器

### NuGet 包

### RouteParameter.Optional

## Web 应用程序

## web.config 文件

## Web 控件

### AutoPostBack 属性

### btnAddWidgets 按钮

### btnClearPanel 按钮

### Button 控件

### 类别

### C# 代码

### 数据为中心的控件

### 文档

### [动态控件](#part0048.xhtml#cXXX.)

# .NET 与 WPF 技术术语表

## 核心概念与控件

- `1891a`
- `btnGetTextData button`
- `enumeration`
- `lblTextBoxData`
- `text boxes`
- `WebControl 基类`
- `web 页面`
- `HTML 描述`
- `Label 控件`
- `<asp:TextBox>` 标签
- `服务器端 <script>` 块
- `Page_Load()` 事件
- `Panel 控件`
- `安全性`
- `服务器端事件处理`
- `标准`
- `System.Web.UI.Control`
- `成员`
- `属性`
- `System.Web.UI.HtmlControls`
- `System.Web.UI.LiteralControl`
- `System.Web.UI.WebControls`
- `验证控件` (参见 `验证控件`)
- `Visual Studio 属性`
- `Web 表单汽车网站` (参见 `AspNetCarsSite` 网站)

## WCF (Windows Communication Foundation)

- `Web 服务器`
- `Windows Communication Foundation (WCF)`
- `地址`
- `API` (参见 应用程序编程接口 (API))
- `AutoLotService.cs`
- `绑定`
- `特性`
- `以 HTTP 为中心`
- `以 MSMQ 为中心`
- `以 TCP 为中心`
- `客户端`
- `客户端代理配置`
- `配置设置`
- `bindingConfiguration` 属性
- `客户端代理刷新`
- `默认终结点`
- `MEX 服务行为`
- `多个终结点`
- `协定`
- `分布式应用程序`
- `功能`
- `托管`
- `基址规范`
- `编码`
- `配置`
- `定义`
- `元数据交换 (MEX)`
- `代理文件, Visual Studio`
- `ServiceHost` 类型
- `service.serviceModel`
- `svcutil.exe`
- `基于 TCP 的绑定`
- `MathService`
- `命名空间`
- `.NET 程序集`
- `服务程序集`
- `服务主机`
- `服务接口`
- `[OperationContract]` 属性
- `[ServiceContract]` 属性
- `服务库项目`
- `MathServiceLibrary`
- `SvcConfigEditor.exe`
- `WcfTestClient.exe`
- `面向服务的架构`
- `.svc` 文件
- `测试`
- `Visual Studio`
- `以 Web 为中心的服务`
- `web.config` 文件
- `Windows 服务托管`
- `ABC 规范`
- `安装`
- `MathWindowsServiceHost`
- `元数据交换`
- `Windows 服务安装程序`

## Windows 窗体数据库设计器

- `Windows 窗体数据库设计器工具`
- `完成`
- `生成的 App.config` 文件
- `强类型数据适配器检查`
- `强类型数据行检查`
- `强类型数据集检查`
- `强类型数据表检查`
- `可视化设计`
- `数据库选择`
- `数据数据库模型选择`
- `DataGridView 编辑器`
- `数据源类型选择`
- `库存表选择`
- `输出`
- `保存连接字符串`
- `Windows 窗体 GUI`
- `DataView` 类型
- `删除行`
- `从泛型 List 中填充`
- `选择行`
- `更新行`

## WPF (Windows Presentation Foundation)

- `Windows Presentation Foundation (WPF)`
- `优势`
- `动画` (参见 WPF 动画)
- `Application` 类
- `Application.Windows` 集合
- `程序集`
- `ButtonTemplate`
- `代码文件方法`
- `MainWindow` 类
- `msbuild.exe`
- `MyApp` 类
- `ContentPresenter`
- `控件`
- `默认模板`
- `所需功能`
- `桌面应用程序`
- `逻辑树`
- `命名空间`
- `导航应用程序`
- `渲染模型`
- `资源系统` (参见 WPF 资源系统)
- `Silverlight`
- `样式` (参见 WPF 样式)
- `System.Windows.Controls.ContentControl`
- `System.Windows.Controls.Control`
- `System.Windows.DependencyObject`
- `System.Windows.FrameworkElement`
- `System.Windows.Media.Visual`
- `System.Windows.Threading.DispatcherObject`
- `模板绑定`
- `模板资源`
- `3D 功能`
- `UI 编程`
- `视觉提示`
- `Visual Studio`
- `Button 和 Calendar 控件`
- `文档大纲窗口`
- `拖放操作`
- `项目模板`
- `属性窗口`
- `解决方案资源管理器窗口`
- `工具箱`
- `窗口设计器`
- `XAML 编辑器` (参见 XAML 编辑器)
- `可视化树`
- `Window` 类
- `不使用 XAML`
- `AppExit()` 方法
- `Application 和 Window` 类
- `应用程序级数据`
- `AppStartUp()` 方法

## 索引

- C# 文件
- 键盘事件
- 鼠标事件
- `Program` 类
- 简单用户界面
- 启动和退出事件
- `StartupEventArgs`
- `StartupEventHandler` 委托
- 窗口关闭事件
- `Window` 对象
- XAML
- `Application` 对象
- `Application` XAML 标记
- 附加属性
- BAML
- 子元素
- `ClassModifier` 和 `FieldModifier` 关键字
- 编译时过程
- 定义
- 元素
- 实现逻辑
- Kaxaml
- 关键字
- 布局管理器
- 标记扩展
- 标记/过程代码
- `msbuild.exe`
- 属性元素语法
- 类型转换器 *类*
- `Window` 对象
- `Window` XAML 标记
- 基于 XAML 的语法
- XML 命名空间
- `x:Name` 和 `x:Class`
- XBAP 应用程序
- Windows 进程
- 线程，作用
- 唯一进程标识符
- `WithCancellation()` 扩展方法
- WPF (参见 Windows Presentation Foundation (WPF))
- WPF 动画
    - `AutoReverse` 属性
    - `By` 属性
    - C# 代码
    - 类类型
    - 定义
    - `Duration` 属性
    - `From` 属性
    - `RepeatBehavior` 属性
    - `Timeline` 基类
    - `To` 属性
- WPF 命令
    - `CanExecute` 事件处理程序
    - `CanHelpExecute()` 方法
    - `CommandBindings`
    - 自定义帮助系统
    - 内部命令对象
    - 打开命令
    - 属性
    - 保存命令
- WPF 控件
    - 命令 (参见 WPF 命令)
    - 内容定位
        - `Canvas` 面板
        - `DockPanel`
        - `Grid` 面板
        - `Grid` 分割器
        - `ScrollViewer` 类
        - `StackPanel`
        - `WrapPanel`
    - 数据绑定
        - `CheckBox` 控件
        - `DataContext` 属性
        - `DataGrid` 控件
        - `DataGrid` 对象
        - 初始布局
        - `IValueConverter` 接口
        - `Label`
        - `SetBindings()` 函数
        - Visual Studio
    - 文档
    - 文档控件
        - `Documents` 选项卡
        - `AnnotationService` 类
        - 文档阅读器控件
        - `FlowDocument`
        - 便签！
        - `TabItem` 控件
    - Ink API 选项卡
        - `ComboBox` 控件
        - 处理事件
        - `InkCanvas` 控件
        - 布局管理器
        - `RadioButton` 控件
        - 保存/加载/清除数据
        - `ToolBar` 控件
    - Ink 控件
    - `OpenFileDialog` 对话框
    - 面板控件
    - 路由事件 (参见 WPF 路由事件)
    - `SaveFileDialog` 对话框
    - `TabControl`
    - Visual Studio
        - `Button` 控件
        - `ContentControl`
        - 数据绑定
        - 文档大纲窗口
        - 面板配置
- WPF 依赖属性
    - 优点
    - CLR 包装器
    - 自定义控件
    - `CurrentNumber` 属性
    - 数据验证
    - .NET 属性
    - 属性更改
    - `UserControl`
    - 定义
    - `Height` 属性
    - 实现
    - `SetBinding()` 方法
- WPF 文档 API
    - 块元素

# WPF 资源系统

## 二进制资源

- `BinaryResourcesApp`
- 嵌入资源
- 图像加载
- 松散资源
- 简单图片查看器

## 逻辑资源

- 应用程序级资源
- `DynamicResource`
- 合并资源字典
- `MyBrushes.xaml` 文件
- `ObjectResourcesApp`
- 纯资源库
- `Resources` 属性
- `StaticResource`
- 窗口级资源

# WPF 路由事件

- 冒泡事件
- 隧道事件

# WPF 样式

- 动画样式
- `App.xaml` 文件
- `BasedOn` 属性
- `DynamicResource`
- 多重触发器
- 覆盖设置
- `StaticResource`
- 样式分配
- `TargetType`
- 模板
- 触发器

# WPF 窗口

- 菜单系统
- `MouseEnter` 处理程序
- `MouseExit` 处理程序
- `MouseLeave` 处理程序

# 其他概念

- `xhtml#cXXX.1531`
- `嵌套面板`
- `拼写检查器`
- `状态栏`
- `工具栏`
- `UI 设计`
- ![images](img/image01664.jpeg)
- `X`, `Y`, `Z`
- `Xamarin Studio`
- `XamlAnimations`
- `离散关键帧`
- `事件触发器`
- `GrowLabelFont.xaml` 文件
- `情节提要`
- `XAML 编辑器`
- `应用程序测试`
- `按钮的点击事件`
- `关闭事件`
- `事件处理`
- `GUI 设计`
- `加载事件`
- `WPF 文档`
- `基于 XML 的语法（XAML）`
- `XML 纸张规范（XPS）`
- `XmlSerializer` 类型
- `System.Xml.Serialization` 命名空间
- `System.Xml.Serialization.XmlSerializer`
- `XML 属性`
- `XML 文件`