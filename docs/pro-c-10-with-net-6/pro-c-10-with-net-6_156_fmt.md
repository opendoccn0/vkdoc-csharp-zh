# 基本身份验证

基本身份验证是一种使用用户名和密码保护 HTTP 调用的方法。用户名和密码通过冒号连接（`username:password`），然后进行 Base64 编码。此组合以 `Authorization Basic <CombinedAndEncodedCredentials>` 的格式放置在请求的 `Authorization` 标头中。需要注意的是，用户名和密码并未加密，因此使用基本身份验证的调用应始终使用 HTTPS 以及额外的安全机制，例如 IP 地址过滤。

本示例将使用 ASP.NET Core 应用程序中与安全相关的两个主要属性。第一个是 `[Authorize]`，它要求用户通过身份验证才能访问受保护的资源。该属性可以应用于控制器或操作级别。如果应用于控制器级别，则它将应用于控制器中的所有操作方法。

下一个属性是 `[AllowAnonymous]`，它会关闭对修饰资源的保护。该属性也可以应用于控制器或操作级别。需要注意的是，`AllowAnonymous` 属性始终会覆盖 `Authorize` 属性，即使 `AllowAnonymous` 属性应用于控制器级别，而 `Authorize` 属性应用于该控制器的某个操作上。

**注意：** 本节并非旨在提供生产就绪的授权，而是演示如何将自定义授权添加到 ASP.NET Core RESTful 服务中。有关安全的更多信息，请参阅从 [`docs.microsoft.com/en-us/aspnet/core/security/?view=aspnetcore-6.0`](https://docs.microsoft.com/en-us/aspnet/core/security/?view=aspnetcore-6.0) 开始的文档。

## 添加并配置安全信息

在本演示中，我们将采用最不安全的方式，将用户名和密码存储在 `appsettings.Development.json` 文件中。再次强调，目标是展示如何向 API 添加安全性，而不是作为保护应用程序的入门指南。首先，将以下部分添加到设置文件中：

```json
"SecuritySettings": {
  "UserName": "AutoLotUser",
  "Password": "SecretPassword"
}
```

接下来，提供一个与 Options 模式配合使用的模型来获取安全信息。此模型将位于 `AutoLot.Services` 项目中，以便与 ASP.NET Core Web 应用程序共享。在 `ViewModels` 文件夹中添加一个名为 `SecuritySettings` 的新类，并更新代码以匹配以下内容：

```csharp
namespace AutoLot.Services.ViewModels;

public class SecuritySettings
{
    public string UserName { get; set; }
    public string Password { get; set; }
}
```

将新的命名空间添加到 `AutoLot.Api` 项目的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.ViewModels;
```

将以下内容添加到 `AutoLot.Api` 项目的 `Program.cs` 文件的顶层语句中，位于调用 `builder.Build()` 之前：

```csharp
builder.Services.Configure<SecuritySettings>(builder.Configuration.GetSection(nameof(SecuritySettings)));
```

在构建基本身份验证处理程序之前，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using Microsoft.AspNetCore.Authentication;
global using Microsoft.AspNetCore.Authorization;
global using System.Net.Http.Headers;
global using System.Security.Claims;
global using System.Text;
global using System.Text.Encodings.Web;
```

本章的其余工作将在 `AutoLot.Api` 项目中进行。

## 构建基本身份验证处理程序

要构建基本身份验证处理程序，首先创建一个名为 `Security` 的新文件夹。在该文件夹中，创建一个名为 `BasicAuthenticationHandler.cs` 的新公共类，该类继承自 `AuthenticationHandler<AuthenticationSchemeOptions>`，如下所示：

```csharp
namespace AutoLot.Api.Security;

public class BasicAuthenticationHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{
    public BasicAuthenticationHandler(
        IOptionsMonitor<AuthenticationSchemeOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder,
        ISystemClock clock) : base(options, logger, encoder, clock)
    {
    }

    protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        //实现代码放在这里
        throw new NotImplementedException();
    }
}
```

接下来，更新所需的构造函数，使其接受应用程序 `SecuritySettings` 的 `IOptionsMonitor`。将 `SecuritySettings` 值分配给类级别变量：

```csharp
private readonly SecuritySettings _securitySettings;

public BasicAuthenticationHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder,
    ISystemClock clock,
    IOptionsMonitor<SecuritySettings> securitySettingsMonitor)
    : base(options, logger, encoder, clock)
{
    _securitySettings = securitySettingsMonitor.CurrentValue;
}
```

有一个方法需要重写，即 `HandleAuthenticateAsync()`。第一步是检查 `AllowAnonymous` 属性，如果找到，则返回 `AuthenticateResult.NoResult()`，这实际上允许访问。

```csharp
protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
{
    // 如果端点具有 [AllowAnonymous] 属性，则跳过身份验证
    var endpoint = Context.GetEndpoint();
    if (endpoint?.Metadata?.GetMetadata<IAllowAnonymous>() != null)
    {
        return AuthenticateResult.NoResult();
    }
}
```

接下来，检查 `Authorization` 标头键，如果未找到，则使身份验证失败：

```csharp
protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
{
    // 为简洁起见省略
    if (!Request.Headers.ContainsKey("Authorization"))
    {
        return AuthenticateResult.Fail("缺少 Authorization 标头");
    }
}
```

该方法的其余部分在此列出，随后进行解释：

# 第 32 章：使用 ASP.NET Core 构建 RESTful 服务

```csharp
try
{
    AuthenticationHeaderValue authHeader = AuthenticationHeaderValue.Parse(Request.Headers["Authorization"]);
    byte[] credentialBytes = Convert.FromBase64String(authHeader.Parameter);
    string[] credentials = Encoding.UTF8.GetString(credentialBytes).Split(new[] { ':' }, 2);
    string userName = credentials[0];
    string password = credentials[1];

    if (userName.Equals(_securitySettings.UserName, StringComparison.OrdinalIgnoreCase) &&
    password.Equals(_securitySettings.Password, StringComparison.OrdinalIgnoreCase))
    {
        var claims = new[] {
            new Claim(ClaimTypes.NameIdentifier, userName),
            new Claim(ClaimTypes.Name, userName),
        };
        var identity = new ClaimsIdentity(claims, Scheme.Name);
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, Scheme.Name);
        return AuthenticateResult.Success(ticket);
    }
    return AuthenticateResult.Fail("Invalid Authorization Header");
}
catch
{
    return AuthenticateResult.Fail("Invalid Authorization Header");
}
```

第一步是解析标头中的 `Authorization` 属性。如果解析成功，参数会从 `Base64` 编码还原为纯文本，若值格式正确，将得到一个格式为 `username:password` 的字符串。

接下来，将用户名和密码与设置文件中的值进行比较，如果匹配，则创建一个新的 `ClaimsPrincipal`。授权过程报告成功，从而有效登录新用户。

如果用户名和密码不匹配，或者在此过程中任何位置发生异常，则身份验证失败。

最后一步是将新的命名空间添加到 `GlobalUsings.cs` 的全局 using 语句中：

```csharp
global using AutoLot.Api.Security;
```

## 注册基本身份验证处理器并保护控制器

最后几步是注册处理器、启用身份验证并保护控制器。首先，在 `Program.cs` 的顶层语句中的 `IServiceCollection` 中添加以下内容：

```csharp
builder.Services.AddAuthentication("BasicAuthentication")
    .AddScheme<AuthenticationSchemeOptions, BasicAuthenticationHandler>("BasicAuthentication", null);
```

接下来，为应用程序启用身份验证：

```csharp
//启用授权检查
app.UseAuthentication();
app.UseAuthorization();
```

最后一步是将 `[Authorize]` 属性添加到 `BaseCrudController`，这将同时保护所有派生控制器：

```csharp
[ApiController]
[Route("api/[controller]")]
[Route("api/v{version:apiVersion}/[controller]")]
[Authorize]
public abstract class BaseCrudController<TEntity, TController> : ControllerBase
    where TEntity : BaseEntity, new()
    where TController : class
{
}
```

作为替代方案，你可以设置所有控制器都需要授权，除非它们带有 `[AllowAnonymous]` 属性。有几种方法可以实现这一点。最简单的方法是在 `MapControllers()` 方法中添加 `RequireAuthorization()` 方法：

```csharp
app.MapControllers().RequireAuthorization();
```

如果需要更多控制，可以创建一个策略，并将其添加为 `Authorization` 策略。以下示例创建了一个授权策略，要求所有调用都必须经过授权（除非存在 `[AllowAnonymous]` 属性）：

```csharp
builder.Services.AddControllers(config =>
{
    config.Filters.Add(new CustomExceptionFilterAttribute(builder.Environment));
    var policy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
    config.Filters.Add(new AuthorizeFilter(policy));
})
.AddJsonOptions(options =>
{
    //为简洁起见，此处省略
})
.ConfigureApiBehaviorOptions(options =>
{
    //为简洁起见，此处省略
});
```

将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
using Microsoft.AspNetCore.Mvc.Authorization;
```

为了允许匿名访问 `WeatherController` 和两个 `ValuesControllers`，必须向这些控制器添加 `[AllowAnonymous]` 属性：

```csharp
//WeatherForecastController.cs
[ApiVersionNeutral]
[ApiController]
[Route("[controller]")]
[AllowAnonymous]
public class WeatherForecastController : ControllerBase
{
    //为简洁起见，此处省略
}

//ValuesController.cs
[ApiVersion("0.5", Deprecated = true)]
[ApiVersion("1.0")]
[ApiController]
[Route("api/[controller]")]
[Route("api/v{version:apiVersion}/[controller]")]
[AllowAnonymous]
public class ValuesController : ControllerBase
{
    //为简洁起见，此处省略
}

//Values2Controller.cs
[ApiVersion("2.0")]
[ApiVersion("2.0-Beta")]
[ApiController]
[Route("api/[controller]")]
[Route("api/v{version:apiVersion}/[controller]")]
[AllowAnonymous]
public class Values2Controller : ControllerBase
{
    //为简洁起见，此处省略
}
```

为了测试新的安全机制，请运行应用程序，点击 `Authorize` 按钮，然后输入凭据（`AutoLotUser`，`SecretPassword`），如图 32-11 所示。点击 `Close`，然后尝试访问其中一个受保护的端点。

![图 32-11](img/index-1499_1.png)

**图 32-11.** Swagger 授权对话框

### 本章小结

本章继续我们对 ASP.NET Core 的学习。我们首先学习了如何从操作方法返回 JSON 以及如何配置 JSON 格式。接着，我们探讨了`ApiController`特性及其对 API 控制器的影响。随后，为应用程序添加了版本控制功能，并更新了通用的 Swashbuckle 实现，使其包含应用程序的 XML 文档、来自操作方法特性的额外信息以及 API 版本支持。

接下来，我们构建了基础控制器，它承载了应用程序的大部分功能。之后，将派生的、特定于实体的控制器添加到了项目中。控制器就位后，我们创建了应用程序范围的异常过滤器并将其添加到过滤器集合中，启用了跨域请求支持，最后，为应用程序添加了基本身份验证。

在下一章“使用 MVC 的 Web 应用程序”中，你将回到第 30 章开始的使用 MVC 模式的 ASP.NET Core Web 应用程序。

## 第 33 章：使用 MVC 的 Web 应用程序

第 30 章介绍了 ASP.NET Core 以及所有 ASP.NET Core 应用程序共有的许多特性。本章涵盖区域、ASP.NET Core 的用户界面功能、视图组件、管理客户端库，并完成`AutoLot.Mvc` Web 应用程序。本章首先将*V*放回 MVC 中。

> **注意：** 本章的示例代码位于本书仓库的 Chapter 33 目录中。欢迎继续使用你在之前 ASP.NET Core 章节中开始的解决方案。

### 介绍 ASP.NET Core 中的“V”

在构建 ASP.NET Core 服务时，仅使用了 MVC 模式中的*M*（模型）和*C*（控制器）。用户界面是使用*V*（即 MVC 模式中的视图）创建的。视图是使用 HTML、JavaScript、CSS 和 Razor 代码构建的。它们可以选择性地拥有一个基础布局视图，并由控制器操作方法或视图组件呈现。如果你使用过经典的 ASP.NET MVC，这听起来应该很熟悉。

### ViewResults 与操作方法

正如第 30 章简要提到的，`ViewResult`和`PartialViewResult`是使用`Controller`辅助方法从操作方法返回的`ActionResult`类型。`PartialViewResult`设计为在另一个视图内部呈现，不使用布局视图，而`ViewResult`通常与布局视图一起呈现。

ASP.NET Core 中的约定（与 ASP.NET MVC 中一样）是让`View`或`PartialView`呈现一个与方法同名的`.cshtml`文件。该视图应位于以控制器命名的文件夹中（去掉`Controller`后缀）或`Shared`文件夹中（两者都位于父级`Views`文件夹下）。例如，以下代码将呈现位于`Views\Sample`或`Views\Shared`文件夹中的`SampleAction.cshtml`视图：

```csharp
[Route("[controller]/[action]")]
// 控制器名称是 Views 文件夹下的主文件夹
public class SampleController : Controller
{
    // 操作名称是控制器文件夹下视图的默认名称
    public ActionResult SampleAction()
    {
        // ...
    }
}
```

© Andrew Troelsen, Phil Japikse 2022