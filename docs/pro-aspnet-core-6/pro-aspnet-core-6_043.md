# 使用 Bearer 令牌认证

并非所有 Web 服务都能依赖 Cookie，因为并非所有客户端都能使用它们。另一种方法是使用 Bearer 令牌，这是一种提供给客户端的字符串，并包含在客户端发送给 Web 服务的请求中。客户端不理解令牌的含义——这被称为*不透明*——只需使用服务器提供的任何令牌即可。

我将演示使用 JSON Web 令牌（JWT）进行认证，该令牌向客户端提供一个包含已认证用户名的加密令牌。客户端无法解密或修改令牌，但当令牌包含在请求中时，ASP.NET Core 服务器会解密令牌，并使用其中包含的名称作为用户身份。JWT 格式在 [`https://tools.ietf.org/html/rfc7519`](https://tools.ietf.org/html/rfc7519) 中有详细描述。

## 注意事项

ASP.NET Core 会信任任何包含令牌的请求都来自已认证的用户。就像使用 Cookie 一样，生产环境应用应使用 HTTPS 以防止令牌被拦截和重用。

## 准备应用程序

打开一个新的 PowerShell 命令提示符，导航到 `Advanced` 项目文件夹，并运行清单 39-25 中所示的命令，将 JWT 所需的包添加到项目中。

```
dotnet add package System.IdentityModel.Tokens.Jwt --version 6.14.1
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 6.0.0
```

**清单 39-25** 安装 NuGet 包

JWT 需要一个用于加密和解密令牌的密钥。将清单 39-26 中所示的配置设置添加到 `appsettings.json` 文件中。如果在实际应用中使用 JWT，请确保更改密钥。

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "PeopleConnection": "Server=(localdb)\\MSSQLLocalDB;Database=People;MultipleActiveResultSets=True",
    "IdentityConnection": "Server=(localdb)\\MSSQLLocalDB;Database=Identity;MultipleActiveResultSets=True"
  },
  "jwtSecret": "apress_jwt_secret"
}
```

**清单 39-26** 在 Advanced 项目的 `appsettings.json` 文件中添加设置

## 创建令牌

客户端将发送一个包含用户凭据的 HTTP 请求，并收到一个 JWT 作为响应。清单 39-27 在 `ApiAccount` 控制器中添加了一个操作方法，该方法接收凭据、验证凭据并生成令牌。

```
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.IdentityModel.Tokens;
using System.IdentityModel.Tokens.Jwt;
using System.Text;
using System.Security.Claims;

namespace Advanced.Controllers {
    [ApiController]
    [Route("/api/account")]
    public class ApiAccountController : ControllerBase {
        private SignInManager<IdentityUser> signinManager;
        private UserManager<IdentityUser> userManager;
        private IConfiguration configuration;

        public ApiAccountController(SignInManager<IdentityUser> mgr,
                UserManager<IdentityUser> usermgr, IConfiguration config) {
            signinManager = mgr;
            userManager = usermgr;
            configuration = config;
        }

        [HttpPost("login")]
        public async Task<IActionResult> Login([FromBody] Credentials creds) {
            Microsoft.AspNetCore.Identity.SignInResult result
                = await signinManager.PasswordSignInAsync(creds.Username,
                    creds.Password, false, false);
            if (result.Succeeded) {
                return Ok();
            }
            return Unauthorized();
        }

        [HttpPost("logout")]
        public async Task<IActionResult> Logout() {
            await signinManager.SignOutAsync();
            return Ok();
        }

        [HttpPost("token")]
        public async Task<IActionResult> Token([FromBody] Credentials creds) {
            if (await CheckPassword(creds)) {
                JwtSecurityTokenHandler handler = new JwtSecurityTokenHandler();
                byte[] secret = Encoding.ASCII.GetBytes(configuration["jwtSecret"]);
                SecurityTokenDescriptor descriptor = new SecurityTokenDescriptor {
                    Subject = new ClaimsIdentity(new Claim[] {
                        new Claim(ClaimTypes.Name, creds.Username)
                    }),
                    Expires = DateTime.UtcNow.AddHours(24),
                    SigningCredentials = new SigningCredentials(
                        new SymmetricSecurityKey(secret),
                        SecurityAlgorithms.HmacSha256Signature)
                };
                SecurityToken token = handler.CreateToken(descriptor);
                return Ok(new {
                    success = true,
                    token = handler.WriteToken(token)
                });
            }
            return Unauthorized();
        }

        private async Task<bool> CheckPassword(Credentials creds) {
            IdentityUser user = await userManager.FindByNameAsync(creds.Username);
            if (user != null) {
                return (await signinManager.CheckPasswordSignInAsync(user,
                    creds.Password, true)).Succeeded;
            }
            return false;
        }

        public class Credentials {
            public string Username { get; set; } = string.Empty;
            public string Password { get; set; } = string.Empty;
        }
    }
}
```

**清单 39-27** 在 Advanced 项目的 `Controllers` 文件夹中的 `ApiAccountController.cs` 文件中生成令牌

`UserManager<T>` 类定义了一个 `PasswordValidators` 属性，该属性返回一个实现 `IPasswordValidator<T>` 接口的对象序列。当调用 `Token` 操作方法时，它会将凭据传递给 `CheckPassword` 方法，该方法枚举 `IPasswordValidator<T>` 对象，并对每个对象调用 `ValidateAsync` 方法。如果密码被任何一个验证器验证通过，则 `Token` 方法会创建一个令牌。

JWT 规范定义了一种通用令牌，其用途比在 HTTP 请求中标识用户更为广泛，本示例中不需要使用许多可用的选项。清单 39-27 中创建的令牌包含如下有效载荷：

```
...
{
  "unique_name": "bob",
  "nbf": 1579765454,
  "exp": 1579851854,
  "iat": 1579765454
}
...
```

`unique_name` 属性包含用户名，用于认证包含该令牌的请求。其他有效载荷属性是时间戳，我并未使用。

该有效载荷使用清单 39-27 中定义的密钥进行加密，并以 JSON 编码的响应返回给客户端，如下所示：

```
...
{
  "success":true,
  "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
...
```

我只展示了令牌的第一部分，因为它们是长字符串，重要的是响应的结构。客户端接收令牌，并在后续请求中通过 `Authorization` 标头包含它，如下所示：

```
...
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
...
```



服务器接收令牌，使用密钥解密，并通过令牌负载中`unique_name`属性的值对请求进行身份验证。不执行进一步验证，携带有效令牌的请求将使用负载中包含的任何用户名进行身份验证。

## 使用令牌进行身份验证

下一步是配置应用程序以接收和验证令牌，如清单 39-28 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.IdentityModel.Tokens;
using System.Text;
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication.JwtBearer;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<PeopleContext>(opts => {
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
    opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddSingleton<IdentityContext>();
builder.Services.AddDbContext<IdentityContext>(opts =>
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
    .AddEntityFrameworkStores<IdentityContext>();
builder.Services.Configure<IdentityOptions>(opts => {
    opts.Password.RequiredLength = 6;
    opts.Password.RequireNonAlphanumeric = false;
    opts.Password.RequireLowercase = false;
    opts.Password.RequireUppercase = false;
    opts.Password.RequireDigit = false;
    opts.User.RequireUniqueEmail = true;
    opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
});
builder.Services.AddAuthentication(opts => {
    opts.DefaultScheme =
        CookieAuthenticationDefaults.AuthenticationScheme;
    opts.DefaultChallengeScheme =
        CookieAuthenticationDefaults.AuthenticationScheme;
}).AddCookie(opts => {
    opts.Events.DisableRedirectForPath(e => e.OnRedirectToLogin,
        "/api", StatusCodes.Status401Unauthorized);
    opts.Events.DisableRedirectForPath(e => e.OnRedirectToAccessDenied,
        "/api", StatusCodes.Status403Forbidden);
}).AddJwtBearer(opts => {
    opts.RequireHttpsMetadata = false;
    opts.SaveToken = true;
    opts.TokenValidationParameters = new TokenValidationParameters {
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.ASCII.GetBytes(builder.Configuration["jwtSecret"])),
        ValidateAudience = false,
        ValidateIssuer = false
    };
    opts.Events = new JwtBearerEvents {
        OnTokenValidated = async ctx => {
            var usrmgr = ctx.HttpContext.RequestServices
                .GetRequiredService<UserManager<IdentityUser>>();
            var signinmgr = ctx.HttpContext.RequestServices
                .GetRequiredService<SignInManager<IdentityUser>>();
            string? username =
                ctx.Principal?.FindFirst(ClaimTypes.Name)?.Value;
            IdentityUser idUser = await usrmgr.FindByNameAsync(username);
            ctx.Principal =
                await signinmgr.CreateUserPrincipalAsync(idUser);
        }
    };
});
var app = builder.Build();
app.UseStaticFiles();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.MapControllerRoute("controllers",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.UseBlazorFrameworkFiles("/webassembly");
app.MapFallbackToFile("/webassembly/{*path:nonfile}", "/webassembly/index.html");
var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<PeopleContext>();
SeedData.SeedDatabase(context);
IdentitySeedData.CreateAdminAccount(app.Services, app.Configuration);
app.Run();
```
**清单 39-28**：在 Advanced 项目的 `Program.cs` 文件中进行令牌身份验证

`AddJwtBearer` 方法为身份验证系统添加了 JWT 支持，并提供了解密令牌所需的设置。我为 `OnTokenValidated` 事件添加了一个处理程序，该事件在令牌验证通过时触发，以便查询用户数据库并将 `IdentityUser` 对象与请求关联起来。这充当了 JWT 令牌与 ASP.NET Core Identity 数据之间的桥梁，确保基于角色的授权等功能能够无缝工作。

## 使用令牌限制访问

为了允许使用令牌访问受限制的端点，我修改了应用于 `Data` 控制器的 `Authorize` 属性，如清单 39-29 所示。

```csharp
using Advanced.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Authorization;
namespace Advanced.Controllers {
    [ApiController]
    [Route("/api/people")]
    [Authorize(AuthenticationSchemes = "Identity.Application, Bearer")]
    public class DataController : ControllerBase {
        private DataContext context;
        // ...methods omitted for brevity...
    }
}
```
**清单 39-29**：在 Advanced 项目的 `Controllers` 文件夹的 `DataController.cs` 文件中启用令牌

`AuthenticationSchemes` 参数用于指定可用于授权访问控制器的身份验证类型。在此例中，我指定了可以使用默认的 Cookie 身份验证和新的 Bearer 令牌。

## 使用令牌请求数据

最后一步是更新 JavaScript 客户端，使其获取令牌并将其包含在数据请求中，如清单 39-30 所示。

```javascript
const username = "bob";
const password = "secret";
let token;
window.addEventListener("DOMContentLoaded", () => {
    const controlDiv = document.getElementById("controls");
    createButton(controlDiv, "Get Data", getData);
    createButton(controlDiv, "Log In", login);
    createButton(controlDiv, "Log Out", logout);
});
async function login() {
    let response = await fetch("/api/account/token", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ username: username, password: password })
    });
    if (response.ok) {
        token = (await response.json()).token;
        displayData("Logged in", token);
    } else {
        displayData(`Error: ${response.status}: ${response.statusText}`);
    }
}
async function logout() {
    token = "";
    displayData("Logged out");
}
async function getData() {
    let response = await fetch("/api/people", {
        headers: { "Authorization": `Bearer ${token}` }
    });
    if (response.ok) {
        let jsonData = await response.json();
        displayData(...jsonData.map(item => `${item.surname}, ${item.firstname}`));
    } else {
        displayData(`Error: ${response.status}: ${response.statusText}`);
    }
}
function displayData(...items) {
    const dataDiv = document.getElementById("data");
    dataDiv.innerHTML = "";
    items.forEach(item => {
        const itemDiv = document.createElement("div");
        itemDiv.innerText = item;
        itemDiv.style.wordWrap = "break-word";
        dataDiv.appendChild(itemDiv);
    })
}
function createButton(parent, label, handler) {
    const button = document.createElement("button");
    button.classList.add("btn", "btn-primary",  "m-2");
    button.innerText = label;
    button.onclick = handler;
    parent.appendChild(button);
}
```
**清单 39-30**：在 Advanced 项目的 `wwwroot` 文件夹的 `webclient.js` 文件中使用令牌

客户端接收身份验证响应并分配令牌，以便 `GetData` 方法可以使用它，该方法设置了 `Authorization` 头。请注意，不需要登出请求，当用户点击“Log Out”按钮时，用于存储令牌的变量会被简单地重置。

> **注意**：在尝试测试令牌时，很容易最终使用 Cookie 进行身份验证。在测试此功能之前，请确保清除浏览器 Cookie，以确保不会使用之前测试中的 Cookie。



Restart ASP.NET Core 并请求`http://localhost:5000/webclient.html`。  
点击“Log In”按钮，将生成并显示一个令牌。  
点击“Get Data”按钮，该令牌将被发送到服务器，用于验证用户身份，并产生如图 39-13 所示的结果。

![Figure 39-13](img/338050_9_En_39_Fig13_HTML.png)

**图 39-13** 使用令牌进行身份验证

## 总结

在本章中，我向你展示了如何在 ASP.NET Core 应用程序中应用身份验证和授权。我解释了验证用户身份和限制端点访问的过程。我说明了如何在 Blazor 应用程序中对用户进行授权，并演示了如何使用 Cookie 和 Bearer 令牌对 Web 服务客户端进行身份验证。  
关于 ASP.NET Core，我要教给你的内容就这些。我只能希望你阅读本书的乐趣与我写作时一样多，并祝你在 ASP.NET Core 项目中取得圆满成功。

---

## 索引

### A

- `Action` 方法  
- `Action` 结果  
  - 重定向  
  - 发送文件  
  - 状态码  
- `ActivatorUtilities` 类，解析服务  
- `appsettings.Development.json` 文件  
  - 参见 `Configuration`  
- `appsettings.json` 文件  
  - 参见 `Configuration`  
- 数组，模型绑定  
- ASP.NET Core  
  - 应用程序框架  
    - Blazor  
    - MVC 框架  
    - Razor Pages  
  - 架构  
    - gRPC  
    - 平台  
    - SignalR  
    - 实用框架  
- ASP.NET Core Identity  
  - Entity Framework Core  
- ASP.NET Core Identity  
  - 访问拒绝端点  
  - 应用程序配置  
  - 身份验证  
  - 身份验证 *vs.* 授权  
  - 身份验证 Cookie  
  - 身份验证中间件  
  - 授权  
  - `[Authorize]` 特性  
    - 端点  
    - Web 服务  
  - 授权中间件  
  - `[Authorize]` 特性  
    - `AuthenticationSchemes` 参数  
    - `Roles` 参数  
  - `authZ`  
  - Blazor 应用程序  
  - 更改密码  
  - `ClaimsPrincipal` 类  
  - 创建角色  
  - 创建用户  
  - 数据库配置  
  - 数据库迁移  
  - 数据库重置  
  - 删除角色  
  - 删除用户  
  - 禁用重定向  
  - 编辑角色  
  - 编辑用户  
  - Entity Framework Core  
  - 枚举角色  
  - 枚举用户  
  - `IdentityResult` 类  
  - `IdentityRole` 类  
  - Identity Server  
  - `IdentityUser` 类  
  - HTTPS 的重要性  
  - 登录  
  - 注销  
  - 管理工具  
  - OAuth  
  - 选项模式  
  - 包，添加  
  - `PasswordOptions` 类  
  - 密码验证  
  - 重定向 URL  
  - `RoleManager<T>` 类  
  - 角色成员资格  
  - 脚手架  
  - 种子数据  
  - 服务配置  
  - `SignInManager<T>` 类  
  - 双因素身份验证  
  - `UserManager<T>` 类  
  - `UserOptions` 类  
  - 验证用户详细信息  
  - Web 服务  
    - Bearer 令牌  
    - Cookie 身份验证  
    - JSON Web Token  
- ASP.NET Core 平台  
  - 参见 `Platform`  
- 身份验证  
  - 参见 `ASP.NET Core Identity`  
- 授权  
  - 参见 `ASP.NET Core Identity`  

### B

- Blazor  
  - 优势  
  - 应用程序错误  
  - 元素 ID  
  - 错误边界  
  - 架构  
  - 特性参数  
  - 特性展开  
  - 授权  
    - `AuthorizeRouteView` 组件  
    - `AuthorizeView` 组件  
  - 绑定  
    - 配置  
    - `DateTime` 绑定  
    - 定义  
  - Blazor Server  
  - Blazor WebAssembly  
  - 级联参数  
  - 客户端代码  
  - 组件  
    - 应用  
    - 特性  
    - 批量特性  
    - 级联参数  
    - 子内容  
    - `@ChildContent` 表达式  
    - 代码部分  
    - 组合  
    - 配置  
    - 内容部分  
    - 创建  
    - 自定义绑定  
    - 自定义事件  
    - 泛型模板  
    - `@key` 表达式  
    - 限制元素重用  
    - 模板  
  - 组件  
    - 纯代码组件  
    - 自定义表单组件  
    - `DataAnnotationsValidator` 组件  
    - 元素引用  
    - 表单  
    - `InvokeAsync` 方法  
    - 从其他代码调用  
    - JavaScript  
    - `LayoutView` 组件  
    - 分部类  
    - `StateHasChanged` 方法  
    - `ValidationMessage` 组件  
    - `ValidationSummary` 组件  
  - 组件标签帮助程序  
  - 连接错误  
  - 元素类  
  - 元素 ID  
  - 使用 Fiddler 测试  
  - 数据验证  
  - 缺点  
  - `EditForm` 组件  
  - 启用  
  - Entity Framework Core  
    - 依赖注入作用域  
    - 重复查询  
  - 错误  
  - 事件  
    - 特性  
    - 默认操作  
    - 事件类型  
    - 处理程序方法名称  
    - 处理程序参数  
    - 内联表达式  
    - 参数  
    - 传播  
  - 表单功能  
  - 表单  
    - CRUD 操作  
    - `EditContext` 功能  
  - HTTP 连接  
  - 中心  
  - 创建导入文件  
  - `InputCheckbox` 组件  
  - `InputDate` 组件  
  - `InputNumber` 组件  
  - `InputTextArea` 组件  
  - `InputText` 组件  
  - JavaScript 文件  
  - `@layout` 表达式  
  - 布局  
  - 生命周期方法  
  - `[Parameter]` 特性  
  - `@ref` 表达式  
  - 渲染模式  
  - 保留引用，`@ref` 表达式



