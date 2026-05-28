# 八、保护 API

到处都有 API 是很好的，但是它们需要在内部和外部都是安全的。即使是一个小小的漏洞也有潜在的破坏性连锁反应的风险。API 安全性不限于身份验证或授权，还包括保护底层基础设施，如限制速率以防止拒绝服务(dos)或分布式拒绝服务(DDoS)攻击。攻击者不断想出新的和创造性的方法来破坏系统，因此保持标准和最新的威胁是很重要的。

ASP.NET Core 提供了广泛的功能来帮助我们配置和管理我们的 API 的安全性。该框架提供了一个丰富的身份模型来保护应用，并与第三方身份提供商(如脸书或 Twitter)集成，还提供了一种机制来管理与这些提供商通信的应用机密。

在这一章中，我们将通过清楚地理解认证和授权之间的区别以及在我们的 API 应用中实现它们的方法来学习什么是认证和授权的基础知识。我们将了解用于安全存储敏感数据的 ASP.NET Core 数据保护堆栈，以及如何通过使用安全套接字层(SSL)来加强安全通信。

我们将通过实现跨源资源共享(CORS)来防止跨域服务调用和速率限制，从而防止 DoS 和 DDoS 攻击来结束本章。

> Note
> 本书的总体范围仅涵盖了 ASP.NET Core 提供的所有安全特性的一个子集，这些特性侧重于在 API 应用的上下文中实现安全性。

## 认证和授权

在我们继续之前，理解什么是身份验证和授权，以及它们之间的区别是很重要的。身份验证是验证请求访问特定资源的人或系统的身份的过程，而授权是验证经过身份验证的用户是否有足够的权限来做某些事情的过程。可以把认证看作是一个人进入房间的权利，而授权则规定了一个人进入房间后可以做什么。

身份验证过程可以从应用中抽象出来，也可以由其他服务使用，但是授权过程通常特定于应用，其中特定的角色具有不同的权限。

HTTP 协议提供了一种协商访问安全资源的机制。图 [8-1](#Fig1) 显示了 HTTP 认证的过程。

![A459256_1_En_8_Fig1_HTML.jpg](img/A459256_1_En_8_Fig1_HTML.jpg)

图 8-1：A typical authentication flow

标准的身份验证工作流始于对服务器上受保护资源的匿名请求。HTTP 服务器处理请求，并由于凭证不足而拒绝对受保护资源的访问，然后发回一个`WWW-Authenticate`头，指示所需的认证方案的类型。客户端发送一个包含一个`Authorization`头的请求，其值符合所需的特定认证方案。当服务器收到请求时，它验证`Authorization`头中的凭证，并让请求通过管道。

服务器可以提供多种身份验证方案，客户端可以从中进行选择以进行身份验证。从图 [8-1](#Fig1) 所示的流程中，我们看到服务器正在使用`Basic`认证方案。以下是一些其他身份验证方案:

*   虽然匿名方案不能归类为认证方案，但它仍然是一个不包含任何认证信息的空方案。它主要用于授予每个人访问权限。

*   基本身份验证方案是最古老且最常用的用户身份验证方案之一，因为它提供了简单的身份验证流程。该方案需要一个字符串，该字符串由用户名和密码与冒号(:)连接而成，然后编码为 Base64 字符串。例如，包含用户名为 awesomeuser、密码为 awesomepassword 的基本身份验证方案的典型`Authorization`头可能是这样的:

    ```cs
    Authorization: Basic YXdlc29tZXVzZXI6YXdlc29tZXBhc3N3b3Jk
    ```

    注意，基本身份验证方案中的凭证是经过编码的，而不是加密的，并且是以纯文本形式通过网络发送的。不建议使用基本身份验证方案来保护资源，但是强烈建议您在没有其他选择的情况下考虑使用 SSL。

*   摘要式身份验证方案是基本身份验证方案的替代方案。服务器向客户端发送一个随机字符串作为质询。这个随机的字符串被称为随机数。客户端通过发送包含用户名、密码和随机数以及其他潜在信息的散列来验证它们。

*   载体认证是最流行和最安全的认证方案之一。它通过使用承载令牌来访问 OAuth 2.0 保护的资源。任何拥有不记名令牌的人都可以获得对相关资源的访问。无记名令牌通常是短暂的，在特定时间点后到期。下面是一个包含不记名令牌的`Authorization`报头的例子:

    ```cs
    Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.e30.3u5UwreDwHRgVR4roifZDnacpsa3hkX5_hqhp6tLnV0
    ```

*   NTLM 验证方案是 NT LAN Manager 的缩写，是一种比摘要方案更安全的挑战响应方案。此方案使用 Windows 凭据来转换质询数据，而不是使用编码的凭据。

*   协商方案自动在 NTLM 身份验证方案和 Kerberos 协议之间进行选择，Kerberos 协议比 NTLM 快。

> Note
> NTLM 和协商身份验证方案特定于 Windows 操作系统。

在决定使用哪种身份验证方案时，需要考虑一些事情。在实现安全性时，考虑您要保护什么，以及受保护的资源是否真的需要保护。将 HTTP 身份验证添加到组合中会增加请求和响应的开销，降低与客户端的互操作性。

当安全性是必须的时，考虑具有适当保护级别的认证方案；基本方案提供的安全性最低，协商方案最强。

服务器永远不应该提供它不支持或没有正确实现的`WWW-Authenticate`方案来保护特定的资源。客户端最终可以在服务器提供的方案中进行选择。

借助 ASP.NET Core，我们有一系列身份认证提供商可供选择来实施安全性。ASP.NET Core 身份是一个会员系统，用于为应用添加登录功能，并为用户提供一种通过凭据或使用第三方(如脸书、Twitter、谷歌、微软等)登录应用的机制。

> Note
> ASP.NET Core 身份通常用于由用户界面组成的 web 应用，而不是 web APIs。ASP.NET Core 的这一特征被认为超出了本文献的范围。

当在云中托管应用时，我们可以利用 Azure Active Directory (AAD)的功能来充当保护安全资源的看门人。ASP.NET Core 通过使用承载认证与 AAD 进行了本地集成。Azure 还提供 Azure Active Directory B2C(Azure AD B2C)，这是一种针对 web 应用的云身份管理解决方案，这些应用具有针对社交、企业和本地帐户进行身份验证的最低配置。

> Note
> 阅读更多关于 Azure AD B2C 的内容，并在此探索 ASP.NET Core 2.0 的示例实现: [`https://azure.microsoft.com/en-gb/resources/samples/active-directory-b2c-dotnetcore-webapi`](https://azure.microsoft.com/en-gb/resources/samples/active-directory-b2c-dotnetcore-webapi) 。

社区中也有很好的第三方 OSS 认证提供者，比如 `AspNet.Security.OpenIdConnect.Server`(ASOS)、`IdentityServer4` 和 `OpenIddict`，这是用于 ASP.NET Core 的 OpenID Connect 服务器框架，以及 `PwdLess`，这是一种用于在 ASP.NET Core 中进行身份验证的简单无状态机制，无需使用密码。

既然我们对身份验证、授权和相关技术有了更广泛的理解，那么让我们通过使用载体身份验证方案在 API 上实现安全性。对于这个实现，我们将利用 JSON Web 令牌(`JWTs`)，这是一个开放的行业标准，用于表示各方之间的声明。

`JWT` 标准提供了一种紧凑且独立的方式，以 JSON 对象的形式在双方之间传输信息。`jwt` 是用 `HMAC` 秘密或 `RSA` 公钥和私钥对签名的。`JWT` 由三部分组成，即报头、有效载荷和签名，并使用以下伪代码呈现:

```cs
[X=base64(header)].[Y=base64(payload)].[sign([X].[Y])]
```

得到的 `JWT` 令牌是一个字符串，由点(.)分隔。前两部分是 JSON 对象的头和有效负载部分的 Base64 编码字符串，最后一部分是前两个 Base64 字符串的组合，用点(.)并签名。

图 [8-2](#Fig2) 解释了在载体认证方案中使用 `JWT` 令牌时的典型流程。

![A459256_1_En_8_Fig2_HTML.jpg](img/A459256_1_En_8_Fig2_HTML.jpg)

图 8-2：A typical flow of Bearer authentication using JWT

> Note
> 你可以在这里阅读更多关于 JSON Web Tokens 的内容: [`https://jwt.io/introduction`](https://jwt.io/introduction) 。

以下示例基于 ASP.NET Core 中的标准 Web API 模板，并包含值 API。要开始在这个 API 上实现承载认证，我们需要将认证中间件添加到 ASP.NET Core，并将其配置为使用 JWT 承载认证。下面是来自`Startup`类的摘录:

```cs
public class Startup
{
    //...

    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)

            .AddJwtBearer(options =>

            {

                var serverSecret = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["JWT:ServerSecret"]));

                options.TokenValidationParameters = new TokenValidationParameters

                {

                    IssuerSigningKey = serverSecret,

                    ValidIssuer = Configuration["JWT:Issuer"],

                    ValidAudience = Configuration["JWT:Audience"]

                 };

            });

        services.AddMvc();
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseAuthentication();

        app.UseMvc();
    }
}
```

当通过调用`AddAuthentication`添加认证中间件时，我们将默认的认证方案配置为`Bearer`。通过进一步配置认证，我们调用`AddJwtBearer`函数并指定`JwtBearerOptions`，其中`IssuerSigningKey`、`ValidIssuer`和`ValidAudience`是从`appSettings.json`配置文件中获得的值分配的。

在`Configure`函数中，我们需要记住调用`UseAuthentication`，它为认证流做好了一切准备。

### 注意

在`AddMvc`和`UseMvc`之前调用`AddAuthentication`和`UseAuthentication`方法，以便在管道早期处理认证。

在运行应用之前，我们需要用`[Authorize]`属性来修饰`ValuesController`，以便使用我们的认证机制来保护它。

运行应用并尝试请求`/api/values`后，返回以下响应:

```cs
HTTP/1.1 401 Unauthorized
...
WWW-Authenticate: Bearer
```

正如我们所看到的，状态是`401`，这意味着我们没有被授权访问，`WWW-Authenticate`响应报头暗示我们应该使用承载方案。

现在让我们添加发布 JWT 令牌的端点。我们创建了一个名为`AuthenticateController`的新`Controller`，并在`Post`动作中添加了 JWT 生成逻辑。这里，我们想要验证客户端凭证以生成 JWT 令牌。

使用基本安全性将凭证发送到`/api/authenticate`端点，将`Authorization`头设置为 Base64 编码的值`awesome-user:awesome-password`。

下面的代码片段显示了`AuthenticateController`类的内容:

```cs
[Route("api/authenticate")]
public class AuthenticateController: Controller
{
    //...
    public IActionResult Post()
    {
        var authorizationHeader = Request.Headers["Authorization"].First();
        var key = authorizationHeader.Split(' ')[1];
        var credentials = Encoding.UTF8.GetString(Convert.FromBase64String(key)).Split(':');
        var serverSecret = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["JWT:ServerSecret"]));

        if (credentials[0] == "awesome-username" && credentials[1] == "awesome-password")
        {
            var result = new
            {
                token = GenerateToken(serverSecret)
            };
            return Ok(result);
        }
        return BadRequest();
    }

    //...
```

在解析了`Authorization`头之后，验证凭证，如果它们有效，我们就调用`GenerateToken`函数，该函数使用来自`appSettings.json`配置文件的给定服务器秘密生成 JWT 令牌:

```cs
private string GenerateToken(SecurityKey key)
{
    var now = DateTime.UtcNow;
    var issuer = Configuration["JWT:Issuer"];
    var audience = Configuration["JWT:Audience"];
    var identity = new ClaimsIdentity();
    var signingCredentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
    var handler = new JwtSecurityTokenHandler();
    var token = handler.CreateJwtSecurityToken(issuer, audience, identity, now, now.Add(TimeSpan.FromHours(1)), now, signingCredentials);
    var encodedJwt = handler.WriteToken(token);
    return encodedJwt; 

}
```

`GenerateToken`方法使用多个变量，比如配置文件中的发行者和受众，并生成一个一小时内有效的新 JWT 令牌。运行应用后，我们可以调用以下请求:

```cs
POST /api/authenticate HTTP/1.1
...
Authorization: Basic YXdlc29tZS11c2VybmFtZTphd2Vzb21lLXBhc3N3b3Jk
```

然后将返回以下响应:

```cs
HTTP/1.1 200 OK
{
    "token": "..."
}
```

现在我们有了一个有效的 JWT 令牌，让我们通过对一个受保护的资源执行与我们在本节前面所做的相同的请求来尝试一下，但是这次它将在`Authorization`头中发送不记名令牌:

```cs
GET /api/values HTTP/1.1
...
Authorization: Bearer ...
```

执行前面的请求将返回一个包含预期结果的`200 OK`响应。

现在，我们更熟悉添加载体身份验证，我们将把重点从保护受保护的资源转移到保护敏感数据。

## 保护敏感数据

有时有必要存储敏感数据，我们需要一种使用可靠且健壮的机制来安全地保护其内容的方法，因为存储机制可能不那么安全。Windows 提供的数据保护 API 非常适合保护桌面应用上的敏感数据，但不适合 web 应用。

ASP.NET Core 数据保护堆栈是 ASP.NET 早期版本中使用的旧加密模型的长期替代品，旨在更好地适应开箱即用的现代安全要求。

### 注意

数据保护堆栈提供的 API 并不是正式用于安全数据的无限期存储，而是可以根据场景和开发人员的判断来使用。其他技术，如 Azure 权限管理，更适合敏感数据的无限存储，因为它们支持更强的密钥管理功能。

让我们看一个基本示例，看看我们如何保护 ASP.NET Core 应用中的敏感数据。这里，我们有一个简单的程序，它不断地要求输入敏感数据，并输出原始输入的受保护和不受保护的版本:

```cs
using System;
using Microsoft.AspNetCore.DataProtection;
using Microsoft.Extensions.DependencyInjection;

public class Program
{
    public static void Main(string[] args)
    {
        var services = new ServiceCollection()
            .AddDataProtection()

            .Services.BuildServiceProvider();

        var protecterProvider = services.GetService<IDataProtectionProvider>();
        var protector = protecterProvider.CreateProtector("AwesomePurpose");

        while (true)
        {
            Console.Write($"Type something sensitive: ");
            var input = Console.ReadLine();
            var protectedInput = protector.Protect(input);

            Console.WriteLine($"Protected: {protectedInput}");
            var unprotectedInput = protector.Unprotect(protectedInput);

            Console.WriteLine($"Unprotected: {unprotectedInput}");
            Console.WriteLine();
        }
    }
}
```

前面的代码以最简单的形式展示了数据保护 API 的用法。为了使用数据保护 API，我们需要通过调用 `AddDataProtection` 扩展方法将它添加到 `IServicesCollection` 中。这样做将允许注入一个 `IDataProtectionProvider` 实例。

给定一个 `purpose` 字符串，我们使用 `IDataProtectionProvider` 实例为特定目的创建一个 `IDataProtector`。`purpose` 字符串不一定要保密，因为它用于创建一个独特的数据保护机制来指定用途。

> **Tip**
>
> 一个 `IDataProtector` 可以定义多个目的和子目的。

在读取用户输入后，我们调用 `IDataProtector` 实例上的 `Protect` 方法，该方法从原始数据创建一个混淆的字符串。在实例上调用 `Unprotect` 方法将产生一个新的字符串，它等于初始的未受保护的输入。

图 [8-3](#Fig3) 显示了保护和取消保护“安全的东西”字符串的四次尝试的结果。

![A459256_1_En_8_Fig3_HTML.jpg](img/A459256_1_En_8_Fig3_HTML.jpg)

图 8-3

A sample program for protecting and unprotecting a given string

一个有趣的观察是，同一个字符串被保护了四次，每次都有不同的受保护有效载荷，但当它们不受保护时，它等同于原始字符串。

另一个简洁的功能是能够让受保护的数据在指定时间后过期。通过使用一个特殊的 `IDataProtector`，我们可以限制任何先前受保护的有效载荷的有效性。`ITimeLimitedDataProtector` 继承自 `IDataProtector`，并允许为特定的数据保护动作指定到期时间。

让我们稍微修改一下代码，看看如何在十秒钟后启用消息的数据保护过期:

```cs
public static void Main(string[] args)
{
    var services = new ServiceCollection()
        .AddDataProtection()
        .Services.BuildServiceProvider();

    var protecterProvider = services.GetService<IDataProtectionProvider>();
    var protector = protecterProvider.CreateProtector("AwesomePurpose").ToTimeLimitedDataProtector();

    DateTimeOffset expiryDate;

    Console.Write($"Type something sensitive: ");
    var input = Console.ReadLine();
    var protectedInput = protector.Protect(input, TimeSpan.FromSeconds(10));

    while (true)
    {
        try
        {
            Console.Clear();
            Console.WriteLine($"Protected: {protectedInput}");
            var unprotectedInput = protector.Unprotect(protectedInput, out expiryDate);
            Console.WriteLine($"Unprotected: {unprotectedInput}");
            Console.WriteLine($"This message will self-destruct in {(expiryDate - DateTime.Now).Seconds} second(s).");
        }
        catch (CryptographicException ex)
        {
            Console.WriteLine(ex.Message);
        }
        finally
        {
            Thread.Sleep(1000);
        }
    }
}
```

我们调用保护器上的 `ToTimeLimitedDataProtector` 扩展方法来创建一个 `ITimeLimitedDataProtector`，这将允许我们指定一个 `TimeSpan` 值，表示受保护的有效载荷数据在到期之前的有效时间。到期时，抛出一个 `CryptographicException`。图 [8-4](#Fig4) 显示了添加数据保护到期支持后的程序输出。

![A459256_1_En_8_Fig4_HTML.jpg](img/A459256_1_En_8_Fig4_HTML.jpg)

图 8-4

Protected payload expiration

## 实施 SSL

到目前为止，我们已经介绍了如何获得对安全资源的访问以及如何保护应用的数据，但是客户端和服务器之间的通信呢？安全套接字层(SSL)是一种通过 web 传输私人数据的协议。通过实施 SSL，我们为我们的解决方案增加了一个安全层，使其不易受到攻击。

> **Tip**
>
> 建议在应用组件之间的整体通信中实施 SSL，因为这将降低中间人攻击的风险(MITM)。在这里阅读更多关于 MITM 的内容: [`https://en.wikipedia.org/wiki/Man-in-the-middle_attack`](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) 。

使用 MVC 时，我们可以在所有需要 SSL 的地方应用 `[RequireHttps]` 属性。在全局级别实施 SSL 是一种安全最佳实践，可以通过向 MVC 过滤器集合添加一个新的 `RequireHttpsAttribute` 实例来实现:

# ASP.NET Core 中的 HTTPS、CORS 和请求速率限制

```cs
public void ConfigureServices(IServiceCollection services)
{
    services.Configure<MvcOptions>(options =>
    {
        options.Filters.Add(new RequireHttpsAttribute());

    });
    //...
}
```

当向服务发出请求时，`RequireHttpsAttribute`将需要使用 SSL 协议。为了通过 HTTPS 自动重定向所有请求，我们需要实现一个重写器来将所有请求重定向到它们随后的 HTTPS 变体。HTTPS 重写器可以通过使用`AddRedirectToHttps`扩展方法来实现:

```cs
public void Configure(IApplicationBuilder app)
{
    //...

    var options = new RewriteOptions()
       .AddRedirectToHttps();

    app.UseRewriter(options);
}
```

> **Note**
> 要使用 SSL，用户需要拥有由证书颁发机构颁发的有效证书。有可能从 Let's Encrypt 获得免费的 SSL 证书；在这里访问他们: [`https://letsencrypt.org`](https://letsencrypt.org) 。

## 跨来源请求

大多数浏览器都有内置的安全机制，可以防止网页向不同于当前网站或应用的其他域发出 AJAX 请求。这种限制称为同源策略，有助于保护网站免受来自其他网站的敏感数据的恶意访问。

在现代 API 环境中，应用组件之间有不同域的可能性很大，有时需要让站点对各种 web APIs 进行跨域调用。跨源资源共享(CORS)是一个 W3C 标准，它通过允许放松同源策略来解决这个问题。

通过使用 CORS，服务器可以明确地允许特定的跨来源请求，这比以前试图解决跨来源问题的技术要安全得多。请求的来源是方案、主机和端口的组合。以下示例端点 URL 具有相同的来源:

```cs
https://api.awesome.com/customers
https://api.awesome.com/customers/2/orders
https://api.awesome.com/orders/2/history
```

第一个端点 URL 可能有以下不同的来源:

```cs
https://api.awesome.com/customers
http://api.awesome.com/customers
http://api.awesome.com:8080/customers
http://awesome.com/api/customers
```

CORS 不仅仅限制来源，还可以配置为允许或拒绝 HTTP 方法和 HTTP 头。

支持 CORS 的浏览器会为跨源请求自动设置特殊的头，由在后端实现 CORS 的服务器进行验证。如果验证失败，将导致 AJAX 请求失败，因此即使响应成功，也不会向客户端提供响应。

在 ASP.NET Core 中，我们可以通过在`ConfigureServices`方法中注册 CORS 中间件并在`Startup`类的`Configure`方法中全局启用它来实现 CORS。以下示例将 CORS 添加到只允许来自 [`http://awesome.com`](http://awesome.com) 的请求的应用中:

```cs
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddCors();

        //...
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseCors(config => config.WithOrigins("http://awesome.com"));

    //...
    }
}
```

> **Note**
> 指定源 URL 时，请记住排除可能的尾随斜杠(/)字符，因为这将导致源验证失败。

### CORS 策略

为了使 CORS 正确生效，在请求管道中任何其他已定义的组件之前启用 CORS 非常重要。我们还可以创建将在应用的不同位置应用的 CORS 策略，如下面的代码片段所示:

```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddCors(options=>
    {
        options.AddPolicy("AwesomePolicy", builder => builder.WithOrigins("http://awesome.com"));
    });

    //...
}
```

然后，我们可以在使用 CORS 中间件的整个应用上使用特定的 CORS 策略:

```cs
public void Configure(IApplicationBuilder app)
{
    app.UseCors("AwesomePolicy");

    //...
}
```

### 在 MVC 中使用 CORS

如果我们使用 MVC，我们可以在不同的层次上进一步实现 CORS。例如，下面的代码片段显示了通过将`CorsAuthorizationFilterFactory`添加到全局过滤器集合中，在 MVC 中全局使用的`AwesomePolicy` CORS 策略:

```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
    services.Configure<MvcOptions>(options =>
    {
        options.Filters.Add(new CorsAuthorizationFilterFactory("AwesomePolicy"));

    });
}
```

或者，我们也可以通过使用`EnableCorsAttribute`为每个控制器级别和动作级别添加 CORS:

```cs
[Route("api/[controller]")]

[EnableCors("AwesomePolicy")]

public class AwesomeController : Controller
{
    [EnableCors("AnotherAwesomePolicy")]

    public IEnumerable<string> Get()
    {
        //...
    }

    [DisableCors]

    public string Post()
    {
        //...
    }

    //...
}
```

在前面的代码片段中，`AwesomePolicy`应用于整个`AwesomeController`类，而且`Get`动作方法还包含了`AnotherAwesomePolicy` CORS 策略。要在特定级别上免除 CORS 策略，我们可以使用`DisableCorsAttribute`，如`Post`操作方法所示。

## 请求速率限制

当应用一次处理太多请求时，可能会导致系统故障，甚至对底层基础设施产生负面影响。我们可以通过对应用实施请求速率限制来防止潜在的停机时间，这也有助于防范 DoS 和 DDoS 攻击。

实现请求速率限制器非常简单，只需在请求管道中添加策略中间件来验证传入的请求，然后根据验证过程的结果接受或拒绝它们。下面是一个简单的请求速率限制的例子，它将请求限制为每三十秒五个请求，就像在`AwesomeRateLimiterMiddleware`类中实现的那样:

```cs
public class AwesomeRateLimiterMiddleware
{
    private const int limit = 5;
    private readonly RequestDelegate next;
    private readonly IMemoryCache requestStore;

    public AwesomeRateLimiterMiddleware(RequestDelegate next, IMemoryCache requestStore)
    {
        this.next = next;
        this.requestStore = requestStore;
    }

    public async Task Invoke(HttpContext context)
    {
        var requestKey = $"{context.Request.Method}-{context.Request.Path}";
        int hitCount = 0;
        var cacheEntryOptions = new MemoryCacheEntryOptions()
        {
            AbsoluteExpiration = DateTime.Now.AddSeconds(30)
        };

        if (requestStore.TryGetValue(requestKey, out hitCount))
        {
            if (hitCount < limit)
            {
                await ProcessRequest(context, requestKey, hitCount, cacheEntryOptions);
            }
            else
            {
                context.Response.Headers["X-Retry-After"] = cacheEntryOptions.AbsoluteExpiration?.ToString();
                await context.Response.WriteAsync("Quota exceeded");
            }
        }
        else
        {
            await ProcessRequest(context, requestKey, hitCount, cacheEntryOptions);
        }
    }

    private async Task ProcessRequest(HttpContext context, string requestKey, int hitCount, MemoryCacheEntryOptions cacheEntryOptions)
    {
        hitCount++;
        requestStore.Set(requestKey, hitCount, cacheEntryOptions);
        context.Response.Headers["X-Rate-Limit"] = limit.ToString();
        context.Response.Headers["X-Rate-Limit-Remaining"] = (limit - hitCount).ToString();
        await next(context);
    }
}
```

通过学习前面的类，我们可以看到，当调用中间件时，会尝试读取特定请求键的请求数，该请求键可以是任何唯一的字符串值。在这个场景中，关键是 HTTP 方法和请求路径的组合。

如果找到一个值，则执行检查以查看请求数量是否大于 5。如果请求的数量大于 5，它会立即发回一个响应，指出已经超过了速率限制。如果请求的数量仍然小于 5，那么它允许请求通过管道，并增加内存中请求存储中特定请求的请求数量。

作为最佳实践，通过使用指示当前速率限制是多少的响应报头`X-Rate-Limit`以及指示在请求被速率限制之前有多少请求可用于特定请求的响应报头`X-Rate-Limit-Remaining`，请求速率限制的统计数据与响应一起被发送。此外，当速率限制生效时，会发送一个特定的`X-Retry-After`报头，指示何时可以重试请求，而不会受到速率限制。

为了在我们的应用中使用`AwesomeRateLimiterMiddleware`中间件，我们需要确保将`IMemoryCache`的实现添加到服务集合中，并在请求管道中尽早注册中间件:

```cs
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMemoryCache();
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseMiddleware<AwesomeRateLimiterMiddleware>();

        app.Run(async (context) =>
        {
            await context.Response.WriteAsync("Hello World!");
        });
    }
}
```

现在，当我们运行我们的应用并在 30 秒的时间跨度内执行请求超过 5 次时，我们将得到一个响应，表明当前请求是速率受限的。

Tip

上述代码仅用于概念性目的。社区中有许多优秀的第三方请求限制实现。Stefan Prodan 的 `AspNetCoreRateLimit` 就是这样一个实现，它可以在这里找到: [`https://github.com/stefanprodan/AspNetCoreRateLimit`](https://github.com/stefanprodan/AspNetCoreRateLimit) 。

## 总结

我们已经到达了 ASP.NET Core 的现代 API 设计之旅的又一个篇章的终点。在学习了所有关于身份验证和授权的知识之后，我们实现了基本的 JWT 身份验证来保护我们的应用免受未经授权的进入。

我们了解了 ASP.NET 数据保护堆栈，以及我们如何利用它来保护和取消保护用于特定目的的数据有效负载。我们还讨论了如何实施 SSL 来帮助保证客户机和服务器之间的安全通信。

在本章的最后，我们介绍了更高级的安全概念，比如对跨来源请求使用 CORS，以及限制请求速率，以帮助防止系统在潜在的攻击中因请求而过载。

在下一章，我们将继续我们的现代 API 设计之旅，看看更多的概念和技术来帮助实现奇妙的 API。