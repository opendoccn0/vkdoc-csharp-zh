# 重启 ASP.NET Core 并以用户 `bob`（密码 `secret`）进行身份验证，然后请求 `http://localhost:5000/depts`。该用户无权查看 `Locations` 列的内容，如图 39-9 所示。以用户 `admin`（密码 `secret`）进行身份验证，并再次请求 `http://localhost:5000/depts`。此时该用户是 `Admins` 角色的成员，通过了授权检查，同样如图 39-9 所示。

![](img/338050_9_En_39_Fig9_HTML.png)

**图 39-9** 基于授权有选择性地显示内容

## 对 Web 服务进行身份验证和授权

上一节中的授权过程依赖于能够将客户端重定向到一个允许用户输入凭据的 URL。当为 Web 服务添加身份验证和授权时，需要采用不同的方法，因为无法向用户提供 HTML 表单来收集其凭据。为 Web 服务身份验证添加支持的第一步是禁用重定向，以便客户端在尝试请求需要身份验证的端点时收到 HTTP 错误响应。在 `Advanced` 文件夹中添加一个名为 `CookieAuthenticationExtensions.cs` 的类文件，并使用它来定义清单 39-18 中所示的扩展方法。

```
using System.Linq.Expressions;
namespace Microsoft.AspNetCore.Authentication.Cookies {
public static class CookieAuthenticationExtensions {
public static void DisableRedirectForPath(
this CookieAuthenticationEvents events,
Expression<Func<CookieAuthenticationEvents, Func<RedirectContext<CookieAuthenticationOptions>, Task>>> expr,
string path, int statuscode) {
string propertyName = ((MemberExpression)expr.Body).Member.Name;
var oldHandler = expr.Compile().Invoke(events);
Func<RedirectContext<CookieAuthenticationOptions>, Task> newHandler
= context => {
if (context.Request.Path.StartsWithSegments(path)) {
context.Response.StatusCode = statuscode;
} else {
oldHandler(context);
}
return Task.CompletedTask;
};
typeof(CookieAuthenticationEvents).GetProperty(propertyName)?
.SetValue(events, newHandler);
}
}
}
```

**清单 39-18** `Advanced` 文件夹中 `CookieAuthenticationExtensions.cs` 文件的内容

这段代码不太好理解。ASP.NET Core 提供了 `CookieAuthenticationOptions` 类，用于配置基于 Cookie 的身份验证。`CookieAuthenticationOptions.Events` 属性返回一个 `CookieAuthenticationEvents` 对象，该对象用于设置身份验证系统触发的事件处理程序，包括当用户请求未经授权的内容时发生的重定向。清单 39-18 中的扩展方法将事件的默认处理程序替换为仅在请求不以指定路径字符串开头时才执行重定向的处理程序。清单 39-19 使用该扩展方法替换了 `OnRedirectToLogin` 和 `OnRedirectToAccessDenied` 处理程序，以便在请求路径以 `/api` 开头时不执行重定向。

```
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Authentication.Cookies;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<DataContext>(opts => {
opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddSingleton<IdentityDataContext>(opts =>
opts.UseSqlServer(builder.Configuration[
"ConnectionStrings:IdentityConnection"]));
builder.Services.AddDbContext<IdentityDataContext>(opts =>
opts.UseSqlServer(builder.Configuration[
"ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
.AddEntityFrameworkStores<IdentityDataContext>();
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
.GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);
IdentitySeedData.CreateAdminAccount(app.Services, app.Configuration);
app.Run();
```

## 清单 39-19 在 `Advanced` 文件夹的 `Program.cs` 文件中阻止重定向

`AddAuthentication` 方法用于选择基于 Cookie 的身份验证，并与 `AddCookie` 方法链式调用，以替换原本会触发重定向的事件处理程序。

## 构建一个简单的 JavaScript 客户端

为了演示如何对 Web 服务执行身份验证，我将创建一个简单的 JavaScript 客户端，它将从示例项目的 `Data` 控制器中消费数据。

> **提示** 您无需熟悉 JavaScript 即可学习本章这一部分的示例。重要的是服务器端代码以及它如何支持客户端进行身份验证，以便客户端能够访问 Web 服务。

在 `Advanced` 项目的 `wwwroot` 文件夹中添加一个名为 `webclient.html` 的 HTML 页面，其元素如清单 39-20 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Web 服务身份验证</title>
</head>
<body>
    <h1>Web 服务身份验证</h1>
    <pre id="data">无数据</pre>
    <script src="webclient.js"></script>
</body>
</html>
```

## 清单 39-20 `Advanced` 项目 `wwwroot` 文件夹中 `webclient.html` 文件的内容

在 `Advanced` 项目的 `wwwroot` 文件夹中添加一个名为 `webclient.js` 的 JavaScript 文件，其内容如清单 39-21 所示。

# 清单 39-21：Advanced 项目 `wwwroot` 文件夹中 `webclient.js` 文件的内容

```javascript
const username = "bob";
const password = "secret";
window.addEventListener("DOMContentLoaded", () => {
    const controlDiv = document.getElementById("controls");
    createButton(controlDiv, "Get Data", getData);
    createButton(controlDiv, "Log In", login);
    createButton(controlDiv, "Log Out", logout);
});

function login() {
    // do nothing
}

function logout() {
    // do nothing
}

async function getData() {
    let response = await fetch("/api/people");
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
    button.classList.add("btn", "btn-primary", "m-2");
    button.innerText = label;
    button.onclick = handler;
    parent.appendChild(button);
}
```

这段代码为用户提供了**获取数据**、**登录**和**登出**按钮。点击**获取数据**按钮会使用 `Fetch API` 发送一个 HTTP 请求，处理 JSON 结果，并显示一个姓名列表。其他按钮目前没有功能，但将在后续示例中用于使用 JavaScript 代码中的硬编码凭据对 `ASP.NET Core` 应用程序进行身份验证。

> **警告**：这只是一个用于演示服务器端身份验证功能的简单客户端。如果你需要编写 JavaScript 客户端，请考虑使用 `Angular` 或 `React` 等框架。无论你如何构建客户端，都不要在 JavaScript 文件中包含硬编码的凭据。

请求 `http://localhost:5000/webclient.html` 并点击**获取数据**按钮。JavaScript 客户端将向 `Data` 控制器发送一个 HTTP 请求并显示结果，如图 39-10 所示。

![图 39-10](img/338050_9_En_39_Fig10_HTML.png)

*图 39-10：一个简单的 Web 客户端*

## 限制对 Web 服务的访问

使用标准的授权功能来限制对 Web 服务端点的访问。在清单 39-22 中，`Authorize` 属性已被应用于 `DataController` 类。

```csharp
using Advanced.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Authorization;

namespace Advanced.Controllers {
    [ApiController]
    [Route("/api/people")]
    [Authorize]
    public class DataController : ControllerBase {
        private DataContext context;
        // ...为简洁起见，方法已省略...
    }
}
```

*清单 39-22：在 Advanced 项目 `Controllers` 文件夹的 `DataController.cs` 文件中应用属性*

重启 `ASP.NET Core` 并请求 `http://localhost:5000/account/logout`，以确保 JavaScript 客户端没有使用之前示例中的身份验证 cookie。请求 `http://localhost:5000/webclient.html` 加载 JavaScript 客户端，然后点击**获取数据**按钮发送 HTTP 请求。服务器将返回 `401 Unauthorized` 响应，如图 39-11 所示。

![图 39-11](img/338050_9_En_39_Fig11_HTML.jpg)

*图 39-11：未经授权的请求*

## 使用 Cookie 身份验证

实现身份验证的最简单方法是依赖前面章节演示的标准 `ASP.NET Core` cookie。在 `Advanced` 项目的 `Controllers` 文件夹中添加一个名为 `ApiAccountController.cs` 的类文件，并使用它来定义清单 39-23 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;

namespace Advanced.Controllers {
    [ApiController]
    [Route("/api/account")]
    public class ApiAccountController : ControllerBase {
        private SignInManager signinManager;

        public ApiAccountController(SignInManager mgr) {
            signinManager = mgr;
        }

        [HttpPost("login")]
        public async Task Login([FromBody] Credentials creds) {
            Microsoft.AspNetCore.Identity.SignInResult result
                = await signinManager.PasswordSignInAsync(creds.Username,
                    creds.Password, false, false);
            if (result.Succeeded) {
                return Ok();
            }
            return Unauthorized();
        }

        [HttpPost("logout")]
        public async Task Logout() {
            await signinManager.SignOutAsync();
            return Ok();
        }

        public class Credentials {
            public string Username { get; set; } = string.Empty;
            public string Password { get; set; } = string.Empty;
        }
    }
}
```

*清单 39-23：Advanced 项目 `Controllers` 文件夹中 `ApiAccountController.cs` 文件的内容*

这个 Web 服务控制器定义了允许客户端登录和登出的操作。成功身份验证请求的响应将包含一个 cookie，浏览器会自动将其包含在 JavaScript 客户端发出的请求中。

清单 39-24 为简单的 JavaScript 客户端添加了使用清单 39-23 中定义的操作方法进行身份验证的支持。

```markdown
## 清单 39-24：在 Advanced 项目 `wwwroot` 文件夹的 `webclient.js` 文件中添加身份验证

```javascript
const username = "bob";
const password = "secret";
window.addEventListener("DOMContentLoaded", () => {
const controlDiv = document.getElementById("controls");
createButton(controlDiv, "Get Data", getData);
createButton(controlDiv, "Log In", login);
createButton(controlDiv, "Log Out", logout);
});
async function login() {
let response = await fetch("/api/account/login", {
method: "POST",
headers: { "Content-Type": "application/json" },
body: JSON.stringify({ username: username, password: password })
});
if (response.ok) {
displayData("Logged in");
} else {
displayData(`Error: ${response.status}: ${response.statusText}`);
}
}
async function logout() {
let response = await fetch("/api/account/logout", {
method: "POST"
});
if (response.ok) {
displayData("Logged out");
} else {
displayData(`Error: ${response.status}: ${response.statusText}`);
}
}
async function getData() {
let response = await fetch("/api/people");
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

重启 ASP.NET Core，请求 `http://localhost:5000/webclient.html`，然后点击`登录`按钮。等待确认身份验证的消息，然后点击`获取数据`按钮。浏览器会包含身份验证 cookie，请求通过授权检查。点击`登出`按钮，然后再次点击`获取数据`。此时没有使用 cookie，请求失败。图 39-12 显示了这两个请求。

![图 39-12](img/338050_9_En_39_Fig12_HTML.png)

### 图 39-12：使用 Cookie 身份验证
```