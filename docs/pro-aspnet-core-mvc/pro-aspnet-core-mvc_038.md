# 29. 应用 ASP.NET Core Identity

在本章中，我将展示如何应用 ASP.NET Core Identity 来对上一章创建的用户账户进行身份验证和授权。表 29-1 总结了本章内容。

**表 29-1. 本章小结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 限制对操作方法的访问 | 应用 `Authorize` 特性 | |
| 验证用户身份 | 创建一个接收用户凭据的 `Account` 控制器，并使用 `UserManager` 类检查凭据 | 2–5 |
| 创建和管理角色 | 使用 `RoleManager` 类 | 6–10 |
| 使用角色授权对操作方法的访问 | 将用户账户添加到角色中，并使用 `Authorize` 特性指定哪些角色可以访问操作方法 | 11–18 |
| 确保存在一个管理账户 | 为数据库设定种子数据以自动创建账户 | 19–23 |

## 准备示例项目

在本章中，我将继续处理我在第 28 章中创建的 Users 项目。为准备本章内容，请运行应用程序，导航到 `/Admin` URL，并使用“创建”按钮确保表 29-2 中的用户账户存在于数据库中。

**表 29-2. 本章所需的用户账户**

| 用户名 | 电子邮件 | 密码 |
| --- | --- | --- |
| `Joe` | `joe@example.com` | `secret123` |
| `Alice` | `alice@example.com` | `secret123` |
| `Bob` | `bob@example.com` | `secret123` |

完成后，请求 `/Admin` URL 应显示一个用户列表，其中包含表 29-2 中描述的用户（如果你创建了其他用户也没关系，只要表中列出的用户存在即可），如图 29-1 所示。

![A338050_6_En_29_Fig1_HTML.jpg](img/A338050_6_En_29_Fig1_HTML.jpg)

*图 29-1. 运行示例应用程序*

## 验证用户身份

ASP.NET Core Identity 最基本的活动是验证用户身份。限制对操作方法访问的关键工具是 `Authorize` 特性，它告诉 MVC 只应处理来自已验证用户的请求。在清单 29-1 中，我将 `Authorize` 特性应用到了 `Home` 控制器的 `Index` 操作上。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
namespace Users.Controllers {
    public class HomeController : Controller {
        [Authorize]
        public ViewResult Index() =>
            View(new Dictionary { ["Placeholder"] = "Placeholder" });
    }
}
```
*清单 29-1. 在 HomeController.cs 文件中限制访问*

如果你启动应用程序，浏览器将向默认 URL 发送请求，该请求将指向已用 `Authorize` 特性修饰的操作方法。目前用户无法进行身份验证，结果会出现如图 29-2 所示的错误。

![A338050_6_En_29_Fig2_HTML.jpg](img/A338050_6_En_29_Fig2_HTML.jpg)

*图 29-2. 访问受保护的操作方法*

`Authorize` 特性并未指定用户应如何被验证，并且与 ASP.NET Core Identity 没有直接关联。Identity 服务和中间件在整个 ASP.NET 平台上工作，这使得与 MVC 应用程序的集成变得简单无缝，其工作方式是通过修改描述 HTTP 请求的上下文对象，向 MVC 提供身份验证过程结果的详细信息，而无需向其提供任何具体细节。

ASP.NET 平台通过 `HttpContext` 对象提供有关用户的信息，`Authorize` 特性使用该对象来检查当前请求的状态，并查看用户是否已通过身份验证。`HttpContext.User` 属性返回一个 `IPrincipal` 接口的实现，该接口定义在 `System.Security.Principal` 命名空间中。`IPrincipal` 接口定义了表 29-3 中所示的属性和方法。

**表 29-3. IPrincipal 接口定义的选定成员**

| 名称 | 描述 |
| --- | --- |
| `Identity` | 返回一个 `IIdentity` 接口的实现，该接口描述与请求关联的用户。 |
| `IsInRole(role)` | 如果用户是指定角色的成员，则返回 `true`。有关使用角色管理授权的详细信息，请参阅“使用角色授权用户”部分。 |

由 `IPrincipal.Identity` 属性返回的 `IIdentity` 接口实现，通过我在表 29-4 中描述的属性，提供了一些关于当前用户的基本但有用的信息。

**表 29-4. IIdentity 接口定义的选定属性**

| 名称 | 描述 |
| --- | --- |
| `AuthenticationType` | 返回一个字符串，描述用于验证用户身份的机制 |
| `IsAuthenticated` | 如果用户已通过身份验证，则返回 `true` |
| `Name` | 返回当前用户的名称 |

**提示**

在第 30 章中，我将描述 ASP.NET Core Identity 用于 `IIdentity` 接口的实现类，该类名为 `ClaimsIdentity`。

ASP.NET Core Identity 中间件使用浏览器发送的 Cookie 来确定用户是否已通过身份验证。如果用户已通过身份验证，则 `IIdentity.IsAuthenticated` 属性设置为 `true`。由于示例应用程序还没有身份验证机制，`IsAuthenticated` 属性始终返回 `false`，这会导致身份验证错误，进而导致客户端被重定向到 `/Account/Login` URL，这是提供身份验证凭据的默认 URL。

浏览器请求 `/Account/Login` URL，但由于该 URL 不对应于示例项目中的任何控制器或操作，服务器返回 `404 – Not Found` 响应，导致出现图 29-2 中所示的错误消息。

### 更改登录 URL

尽管 `/Account/Login` 是当需要授权时客户端被重定向到的默认 URL，但你可以通过在设置 ASP.NET Core Identity 服务时更改配置选项，在 `Startup` 类的 `ConfigureServices` 方法中指定你自己的 URL，如下所示：

```csharp
...
services.AddIdentity(opts => {
    opts.Cookies.ApplicationCookie.LoginPath = "/Users/Login";
})
.AddEntityFrameworkStores();
...
```



