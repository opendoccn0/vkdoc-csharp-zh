# 路由

基于 Razor 页面的应用程序中的路由由应用程序的目录结构、HTTP 谓词、页面本身以及（可选的）附加路由值组成。除了默认构造之外，所有 ASP.NET 风格的应用程序都可以创建忽略标准模板的路由。在基于 Razor 页面的应用程序中，路由基于应用程序的目录结构，并且可以通过`@page`指令使用附加令牌。所有这些内容将在稍后详细讨论。

## URL 模式与路由令牌

路由定义由 URL 模式组成，这些模式包含变量占位符（称为*令牌*）和（可选的）字面量，它们被放入一个称为*路由表*的有序集合中。路由表中的每个条目必须定义一个不同的 URL 模式以供匹配。表 30-4 列出了保留的令牌名称及其定义。

**表 30-4.** MVC 风格和 RESTful 服务应用程序的保留路由令牌

| 令牌 | 含义 |
|------|------|
| `Area` | 定义路由的区域 |
| `Controller` | 定义控制器（不含`Controller`后缀） |
| `Action` | 定义操作方法名称 |
| `*` 或 `**` | 通配参数。当用作路由参数的前缀时，它绑定 URI 的其余部分。例如，`car/{**slug}` 匹配任何以`/car`开头且其后有任何值的 URI。后面的值被分配给`slug`路由值。在路径中使用双`**`会保留路径分隔符，而单`*`则不会。 |

## 处理重复的 C# 方法签名

默认情况下，`action`令牌匹配控制器上的 C# 方法名称。可以使用`ActionName`属性来更改与路由相关的名称。例如，以下代码指定了具有相同名称和相同签名的 HTTP Get 和 HTTP Post 操作方法。C# 不允许两个具有相同签名且名称相同的方法，因此会发生编译器错误：

```csharp
[HttpGet]
public async Task<IActionResult> Create()
{
    //do something
}

[HttpPost]
[ValidateAntiForgeryToken]
//Compiler error
public async Task<IActionResult> Create()
{
    //Do something else
}
```

解决方案是重命名其中一个方法，并添加`ActionName`属性以更改路由引擎使用的名称：

```csharp
[HttpPost]
[ActionName("Create")]
[ValidateAntiForgeryToken]
public async Task<IActionResult> CreateCar()
{
    //Do something else
}
```

## 自定义路由令牌

除了保留令牌之外，路由还可以包含自定义令牌，这些令牌被映射（模型绑定）到控制器操作方法或 Razor 页面处理程序方法的参数。使用令牌定义路由时，令牌之间必须有一个字面量分隔。虽然`{controller}/{action}/{id?}`是有效的，但`{controller}{action}{id?}`无效。

## 路由令牌约束

路由令牌也可以被约束，以消除相似路由的歧义。表 30-5 显示了可用的路由令牌约束。请注意，这些约束不应用于验证。如果路由值基于约束无效（例如，对于`int`约束来说太大），路由引擎将找不到匹配项并返回 404（未找到）。然而，业务逻辑可能要求返回 400（错误请求）。

**表 30-5.** MVC 风格和 RESTful 服务应用程序的路由令牌约束

| 约束 | 示例 | 含义 |
|------|------|------|
| `int` | `{id:int}` | 匹配任何整数。 |
| `bool` | `{active:bool}` | 匹配`true`或`false`。不区分大小写。 |
| `datetime` | `{dob:datetime}` | 匹配固定区域性中的有效`DateTime`值。 |
| `decimal` | `{price:decimal}` | 匹配固定区域性中的有效`decimal`值。 |
| `double` | `{weight:double}` | 匹配固定区域性中的有效`double`值。 |
| `float` | `{weight:float}` | 匹配固定区域性中的有效`float`值。 |
| `guid` | `{id:guid}` | 匹配有效的 GUID 值。 |
| `long` | `{ticks:long}` | 匹配固定区域性中的有效`long`值。 |
| `minlength(value)` | `{name:minlength(4)}` | 字符串长度必须至少为`value`个字符。 |
| `maxlength(value)` | `{name:maxlength(12)}` | 字符串长度最多为`value`个字符。 |



`String must be at most value characters long.`

`length(value)`

`{name:length(12)}`

`String must be exactly value characters long.`

`min(value)`

`{age:min(18)}`

`Integer must be at least value`

`max(value)`

`{age:max(65)}`

`Integer must be at most value`

`range(min,max)`

`{age:range(12,65)}`

`Integer must be between min and max`

`alpha`

`{name:alpha}`

`String must only contain letters a-z, case insensitive.`

`regex(expression)` `{ssn:regex(^\\d{{3}}-`

`String must match regular expression.`

`\\d{{2}}-\\d{{4}}$)}`

`required`

`{name:required}`

`Value is required.`

## 传统路由（MVC 风格 Web 应用）

传统路由在 `Startup` 类（.NET6 之前）或 `Program.cs` 文件的顶级语句（.NET6+）中构建路由表。`MapControllerRoute()` 方法向路由表中添加一个端点。

该方法指定一个名称、URL 模式以及 URL 模式中变量的任何默认值。在以下代码示例中，预定义的 `{controller}` 和 `{action}` 占位符分别指代一个控制器（不含 `Controller` 后缀）和该控制器中包含的一个操作方法。占位符 `{id}` 是自定义的，会被转换为操作方法的一个参数（名为 `id`）。在路由令牌后添加问号表示该路由值为可选，并在操作方法中表示为可为 null 的参数。

```
app.UseRouting();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}"
);
```

当请求一个 URL 时，会将其与路由表进行比对。如果匹配成功，还会检查请求的 HTTP 动词（`Post`、`Get` 等），以确保该应用程序端点处的代码接受请求的动词。例如，一个 HTTP Post 请求携带 URL（不含协议和域名）`Car/Delete/5` 进入应用程序。从以下两个操作方法中，第二个删除操作方法将成为目标（因为它标记了 `[HttpPost]` 属性），并将 `5` 作为 `id` 参数的值传入：

```
public class CarController : ControllerBase
{
    [HttpGet]
    public async Task<IActionResult> Delete(int? id)
    {
        //返回一个视图
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Delete(int id, Car car)
    {
        //删除记录
    }
}
```

默认值指定了如何为不包含所有已定义组件的 URL 填充空白。在前面的代码中，如果 URL 中没有指定额外的路由值（例如 `http://localhost:5001`），则路由引擎将调用 `HomeController` 类的 `Index()` 操作方法，且不带 `id` 参数。默认值是渐进式的，意味着它们可以从右向左被省略。但是，路由部分不能跳过。输入像 `http://localhost:5001/Delete/5` 这样的 URL 将无法匹配 `{controller}/{action}/{id}` 模式。

传统路由依赖于顺序。路由引擎从路由表的顶部开始，将尝试基于（可选的）区域、控制器、操作、自定义令牌和 HTTP 动词找到第一个匹配的路由。如果路由引擎找到多个同时匹配路由和 HTTP 动词的端点，则会抛出 `AmbiguousMatchException` 异常。如果路由引擎找不到匹配的路由，则会返回 404。

请注意，路由模板不包含协议或主机名。路由引擎在创建路由时会自动添加正确的信息，并使用 HTTP 动词、路径和参数来确定正确的应用程序端点。例如，如果你的站点运行在 `https://www.skimedic.com` 上，则在创建路由时会自动添加协议（`HTTPS`）和主机名（`www.skimedic.com`）（例如 `https://www.skimedic.com/Car/Delete/5`）。对于传入的请求，路由引擎使用 URL 的 `Car/Delete/5` 部分。

### 区域路由



如果您的应用程序包含一个区域，则需要映射一个额外的路由模式。不要使用`MapControllerRoute()`，而是调用`MapAreaControllerRoute()`，如下所示：

```
app.UseRouting();

app.MapAreaControllerRoute(
    name: "areaRoute",
    areaName: "Admin",
    pattern: "Admin/{controller}/{action}/{id?}");
```

由于区域路由比非区域路由更具体，它们通常首先被添加到路由表中，如下所示：

```
app.UseRouting();

app.MapAreaControllerRoute(
    name: "areaRoute",
    areaName: "Admin",
    pattern: "Admin/{controller}/{action}/{id?}");

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

## 命名路由

路由名称可以用作从应用程序内部生成 URL 的简写。在上述传统路由中，端点被分配了名称`default`。

## 属性路由（MVC 风格 Web 应用和 RESTful 服务）

属性路由在将路由与应用程序端点和 HTTP 动词匹配时，其工作方式与传统路由相同。区别在于路由的配置方式。在属性路由中，路由是使用 C# 属性在控制器及其操作方法上定义的。这可以实现更精确的路由，但也可能增加配置量，因为每个控制器和操作都需要指定路由信息。在查看属性路由示例之前，必须通过在`Startup`类（.NET 6 之前）或`Program.cs`文件的顶级语句（.NET 6+）中调用`MapControllers()`来启用它：`app.MapControllers()`。

以下是属性路由的一个示例代码片段。`Index()`操作方法上的四个`Route`属性等同于之前定义的默认路由。`Index()`操作方法是以下 URL 的应用程序端点：

- `mysite.com`（`[Route("/")]`）
- `mysite.com/Home`（`[Route("/Home")]`）
- `mysite.com/Home/Index`（`[Route("/Home/Index")]`）
- `mysite.com/Home/Index/5`（`[Route("/Home/Index/{id?}")]`）

```
public class HomeController : Controller
{
    [Route("/")]
    [Route("/Home")]
    [Route("/Home/Index")]
    [Route("/Home/Index/{id?}")]
    public IActionResult Index(int? id)
    {
        ...
    }
}
```

在前面的示例中，使用的唯一路由令牌是可选的`id`参数。可以使用控制器和操作路由令牌创建相同的路由集，如下所示：

```
public class HomeController : Controller
{
    [Route("/")]
    [Route("/[controller]")]
    [Route("/[controller]/[action]")]
    [Route("/[controller]/[action]/{id?}")]
    public IActionResult Index(int? id)
    {
        ...
    }
}
```

传统路由和属性路由之间的主要区别在于，传统路由覆盖整个应用程序，而属性路由仅通过`Route`属性覆盖控制器及其操作方法。如果不使用传统路由，则每个控制器都需要通过属性路由定义其路由，否则将无法访问。例如，如果路由表中没有定义默认路由（使用传统路由），则以下代码是不可发现的，因为该控制器没有配置任何路由：

```
public class CarController : Controller
{
    public IActionResult Delete(int id)
    {
        ...
    }
}
```

> **注意**：传统路由和属性路由可以一起使用。如果像传统路由示例中那样设置了默认控制器路由，则上述控制器将由路由表定位。

当在控制器级别添加路由时，操作方法会继承该基础路由。例如，以下控制器路由覆盖了`Delete()`（以及任何其他）操作方法：

```
[Route("[controller]/[action]/{id?}")]
public class CarController : Controller
{
    public IActionResult Delete(int id)
    {
        ...
    }
}
```

> **注意**：在属性路由中，内置令牌使用方括号（`[]`）进行区分，而不是传统路由中使用的花括号（`{}`）。自定义令牌仍然使用花括号。




如果某个操作方法需要重新定义路由模式，请在路由前加上正斜杠（`/`）。例如，如果`delete`方法应遵循`mysite.com/Delete/Car/5`的 URL 模式，请按如下方式配置该操作：

```
[Route("[controller]/[action]/{id?}")]
public class CarController : Controller
{
    [Route("/[action]/[controller]/{id}")]
    public IActionResult Delete(int id)
    {
        ...
    }
}
```

如默认特性路由示例所示，路由定义可以使用字面路由值，而非令牌替换。以下代码将为`Delete()`操作方法产生与上一代码示例相同的结果：

```
[Route("[controller]/[action]/{id?}")]
public class CarController : Controller
{
    [Route("/Delete/Car/{id}")]
    public IActionResult Delete(int id)
    {
        ...
    }
}
```

## Razor Page 路由

如前所述，Razor Page 路由基于应用程序的文件夹结构。要启用路由，请在`Startup`类（.NET 6 之前）或`Program.cs`文件的顶级语句（.NET 6+）中调用`MapRazorPages()`：

```
app.UseRouting();
app.MapRazorPages();
```

对于基于 Razor Page 的 Web 应用程序，`Index`页面是目录的默认页面。这意味着，如果`Index.cshtml`页面位于`Pages/Cars/Index.cshtml`，则映射到该页面的两个路由包括`/Cars`和`/Cars/Index`。

可以在`@page`指令后添加额外的路由令牌来细化路由。假设在`Pages`文件夹下有一个`Car`文件夹，并且在`Cars`文件夹中有一个名为`Delete.cshtml`的页面。该页面的默认路由是`/Cars/Delete`。要添加一个可选的`id`令牌以接受类似`/Cars/Delete/5`的 URI，请将`@page`指令更新为以下内容：

```
@page "{id?}"
```

与 MVC 风格应用程序的路由一样，可以使用正斜杠（`/`）重置路由。重置后，可以添加字面量和令牌来完全改变路由。例如，`Delete.cshtml`页面的路由可以通过以下方式更新为`/Delete/Vehicle/5`：

```
@page "/Delete/Vehicle/{id?}"
```

## 路由与 HTTP 动词

正如我们已经讨论过的，路由模板均未定义 HTTP 动词。在基于 MVC 的应用程序和 RESTful 服务中，操作方法会通过特性来指示其应处理的 HTTP 动词。对于基于 Razor Page 的应用程序，不同的 HTTP 动词通过特定的页面处理程序方法来处理。

### MVC 风格 Web 应用程序特性路由中的 HTTP 动词

如前所述，在使用 MVC 模式的 Web 应用程序中，一个常见模式是存在两个与特定路由模板匹配的应用程序端点。在这些情况下，区分因素是 HTTP 动词，正如我们在`CarController`的两个`Delete()`操作方法中所见。

路由也可以使用 HTTP 动词特性进行修改。例如，以下代码展示了为两个`Delete()`方法的路由模板添加了可选的`id`路由令牌：

```
[Route("[controller]/[action]")]
public class CarController : Controller
{
    [HttpGet("{id?}")]
    public IActionResult Delete(int? id)
    {
        ...
    }

    [HttpPost("{id}")]
    [ValidateAntiForgeryToken]
    public IActionResult Delete(int id, Car recordToDelete)
    {
        ...
    }
}
```

> **注意**：浏览器仅支持 GET 和 POST 请求，因此虽然你可以为 MVC Web 应用程序的方法添加其他 HTTP 动词特性（如`HttpPut`和`HttpDelete`），但浏览器将无法发出适当的请求来利用这些端点。

路由也可以使用 HTTP 动词进行重置；只需在路由模板前加上正斜杠（`/`），如下例所示：

```
[HttpGet("/[controller]/[action]/{makeId}/{makeName}")]
public IActionResult ByMake(int makeId, string makeName)
{
    ViewBag.MakeName = makeName;
    return View(_repo.GetAllBy(makeId));
}
```

如果某个操作方法没有使用 HTTP 动词特性进行修饰，则默认接受 HTTP GET 请求。然而，在 MVC 风格的 Web 应用程序中，未标记的操作方法也可以响应 HTTP 请求。




