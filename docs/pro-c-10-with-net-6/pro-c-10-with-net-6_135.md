# 属性模型绑定



MVC 样式控制器或 Razor 页面 `PageModel` 上的属性可以标记为 HTTP POST 请求的绑定目标。这是通过将公共属性添加到类并使用 `BindProperty` 特性标记它来实现的。使用属性绑定时，控制器的操作方法或 `PageModel` 处理程序方法不会将该属性作为参数。以下是两个示例，它们在 MVC 样式应用程序和 Razor 页面 `PageModel` 中对 `Car` 属性使用了属性绑定：

```csharp
//CarsController - MVC

public class CarsController : Controller
{
    [BindProperty] public Car Entity { get; set; }

    [HttpPost("{id}")]
    [ValidateAntiForgeryToken]
    [ActionName("Edit")]
    public async Task<IActionResult> Edit(int id)
    {
        //处理 POST 请求
    } //为简洁起见省略
}

//EditPage -- Razor

public class EditModel : PageModel
{
    [BindProperty] public Car Entity { get; set; }

    public async Task<IActionResult> OnGet(int? id)
    {
        //处理 HTTP GET 请求
    }

    public async Task<IActionResult> OnPost(int id)
    {
        //处理 HTTP POST 请求
    }
}
```

默认情况下，属性绑定仅适用于 HTTP POST 请求。如果需要 HTTP GET 请求也绑定到该属性，请按如下方式更新 `BindProperty` 特性：

```csharp
[BindProperty(Name="car",SupportsGet = true)] public Car Entity { get; set; }
```

## 处理属性名称前缀

有时，数据会从表、父子结构或复杂对象进入您的操作方法，这些对象会向名称-值对中的名称添加前缀。回想一下，隐式和显式模型绑定都使用反射将属性名称与请求的名称-值对中的名称进行匹配，而名称的前缀将阻止匹配成功。

使用隐式模型绑定时，`Bind` 特性用于指定属性名称的前缀。以下示例为名称设置了一个前缀：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Create([Bind(Prefix="CarList")]Car car)
{
    if (ModelState.IsValid)
    {
        //保存数据；
    }
    //处理绑定错误
}
```

使用显式模型绑定时，前缀在 `TryUpdateModelAsync()` 方法中通过第二个参数设置（在之前的示例中，该参数只是一个空字符串）：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create()
{
    var newCar = new Car();
    if (await TryUpdateModelAsync(newCar, "CarList", c=>c.Color,c=>c.PetName,c=>c.MakeId))
    {
        //保存数据
    }
    //处理绑定错误
}
```

## 防止过度提交

过度提交是指请求提交的值超出了您的预期（或期望）。这可能是偶然的（开发人员在表单中留下了太多字段），也可能是恶意的（有人在提交表单前使用浏览器开发者工具修改了表单）。例如，假设您希望应用程序允许更改颜色、名称或制造商，但不允许更改 `Car` 记录的价格。

HTTP POST 方法中的 `Bind` 特性允许您限制参与隐式模型绑定的属性。如果 `Bind` 特性放置在引用参数上，则 `Include` 列表中列出的字段是唯一将通过模型绑定赋值的字段。如果未使用 `Bind` 特性，则所有字段都是可绑定的。

以下示例使用 `Bind` 特性仅允许在 `Update()` 方法中更新 `PetName` 和 `Color` 字段：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Update([Bind(nameof(Car.PetName),nameof(Car.Color))]Car car)
{
    //为简洁起见省略主体
}
```

以下是 Razor 页面中的相同示例：

```csharp
public async Task<ActionResult> OnPostAsync(int? id, [Bind(nameof(Car.PetName),nameof(Car.Color))]Car car)
{
    //为简洁起见省略主体
}
```

要防止在使用显式模型绑定时发生过度提交，您需要从 `TryUpdateModel()` 方法的主体中移除不应被接受的属性。以下示例仅允许在 `Update()` 方法中更新 `PetName` 和 `Color` 字段：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Update()
{
```



```csharp
var newCar = new Car();

if (await TryUpdateModelAsync(newCar, "", c => c.Color, c => c.PetName))
{
    //保存数据
}

//处理绑定错误
```

使用这种隐式模型绑定的方法时，可以使用 `Bind` 属性来防止过度提交：

```csharp
public async Task<ActionResult> OnPostAsync(int? id, [Bind(nameof(Car.PetName), nameof(Car.Color))] Car car)
{
    //为简洁起见，省略了方法体
}
```

你也可以在 Razor 页面中指定绑定源。以下代码指示绑定引擎从请求的表单数据中获取数据：

```csharp
public async Task<ActionResult> OnPostAsync(int? id, [FromForm] Car car)
{
    //为简洁起见，省略了方法体
}
```

## 在 ASP.NET Core 中控制模型绑定源

绑定源可以通过操作参数上的一组属性来控制。也可以创建自定义模型绑定器，但这超出了本书的范围。表 30-7 列出了可用于控制模型绑定的属性。

**表 30-7.** 控制模型绑定源

| 属性 | 含义 |
| --- | --- |
| `BindingRequired` | 如果无法进行绑定，则会添加模型状态错误，而不是仅将属性设置为其默认值。 |
| `BindNever` | 告知模型绑定器永远不要绑定到此参数。 |
| `FromHeader` / `FromQuery` / `FromRoute` / `FromForm` | 用于指定要应用的确切绑定源（标头、查询字符串、路由参数或表单值）。 |
| `FromServices` | 使用依赖项注入绑定类型（本章稍后介绍）。 |
| `FromBody` | 从请求正文绑定数据。格式化程序根据请求的内容（例如 JSON、XML 等）进行选择。最多只能有一个参数使用 `FromBody` 属性进行修饰。 |
| `ModelBinder` | 用于覆盖默认模型绑定器（用于自定义模型绑定）。 |

以下是两个展示如何使用 `FromForm` 属性的示例。第一个在 RESTful 服务控制器中，第二个来自 Razor 页面处理程序方法：

```csharp
//API 操作方法
[HttpPost]
public ActionResult<T> Create([FromForm] Car entity)
{
    //为简洁起见，省略了方法体
}

//Razor 页面
public async Task<ActionResult> OnPostAsync(int? id, [FromForm] Car car)
{
    //为简洁起见，省略了方法体
}
```

## 模型验证

模型验证在模型绑定（包括显式和隐式绑定）之后立即发生。模型绑定因转换问题向 `ModelState` 数据字典添加错误，而验证失败则因违反验证规则向 `ModelState` 数据字典添加错误。验证规则的示例包括必填字段、具有最大允许长度的字符串、格式正确的电话号码或处于特定允许范围内的日期。

验证规则通过验证属性设置，这些属性可以是内置的，也可以是自定义的。表 30-8 列出了一些内置的验证属性。请注意，其中一些属性也兼作数据注释，用于塑造 EF Core 实体。

**表 30-8.** 部分内置验证属性

| 属性 | 含义 |
| --- | --- |
| `CreditCard` | 对信用卡号执行 Luhn-10 校验 |
| `Compare` | 验证模型中的两个属性是否匹配 |
| `EmailAddress` | 验证属性是否具有有效的电子邮件格式 |
| `Phone` | 验证属性是否具有有效的电话号码格式 |
| `Range` | 验证属性是否在指定范围内 |
| `RegularExpression` | 验证属性是否与指定的正则表达式匹配 |
| `Required` | 验证属性是否有值 |
| `StringLength` | 验证属性是否不超过最大长度 |
| `Url` | 验证属性是否具有有效的 URL 格式 |
| `Remote` | 通过调用服务器上的操作方法在客户端验证输入 |

也可以开发自定义验证属性，这将在本书后面介绍。

## 显式模型验证



