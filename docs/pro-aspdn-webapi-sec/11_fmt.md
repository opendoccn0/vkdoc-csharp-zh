# 十一、使用实时连接 API 的 OAuth 2.0

WS-*（读作 WS-STAR）是用于统称为基于 SOAP 的 web 服务而构建的规范的名称。WS-Trust 就是这样一个规范，它为请求、发布和验证安全令牌提供了一个框架。我在第 7 章中介绍了 WS-Trust。WS-*家族的另一个成员是 WS-Security，这是一个描述如何在 SOAP 消息中包含安全令牌的规范，这些安全令牌将由客户端应用作为身份验证和授权的凭证提供给 web 服务。WS-Trust 和 WS-Security 相结合，为客户端应用提供了一种标准的方法来请求和获取安全令牌，然后将其作为身份验证的凭证提供给依赖方基于 SOAP 的 web 服务。

在 ASP.NET Web API 所属的 REST 世界中，OAuth 是可与 WS-Trust 和 WS-Security 相媲美的规范。基本上，OAuth 代表开放授权。OAuth 框架使客户端应用能够以两种方式之一访问 web API：通过协调用户和底层 web 应用之间的批准交互来代表最终用户，这通常被称为三脚 OAuth，以及通过允许客户端应用代表自己访问 web API，这通常被称为两条腿 OAuth。

OAuth 规范的核心是访问令牌。OAuth 指定客户端应用如何从授权服务器请求访问令牌，并将令牌提供给资源服务器（读取 web API）以访问受保护的资源。

OAuth 1.0 是 2006 年末创建的初始版本。它演变成了当前的 OAuth 2.0，没有对 OAuth 1.0 的向后兼容性。在本书中，我将覆盖范围限制在 OAuth 2.0。我们主要从使用 web API 的客户端的角度开始探索。Microsoft Live Connect 实现了 OAuth 2.0 协议来对用户进行身份验证，我在本章中使用 Live Connect API 来演示 OAuth 2.0。

## OAuth 的用例：应用到应用的数据共享

OAuth 解决了一个 web 应用试图代表一个用户访问另一个 web 应用而不必共享凭证的问题。假设我拥有一家小型专业零售店。我有一个电子邮件 web 应用，我在其中维护我所有的客户联系信息，不仅仅是我通过电子邮件与之交流的客户，而是所有人。在我做任何有用的事情之前，应用要求我用我的用户 ID 和密码登录，这对于任何面向公众的 web 应用来说都是非常典型的。

我使用另一个面向公众的 web 应用 Promotion Manager 来管理我的促销、优惠和交易。当我有一个促销活动准备开始时，我需要 Promotion Manager 检索联系人列表，并根据给定的标准列出联系人名单，然后开始发送电子邮件。为此，促销经理需要我的电子邮件应用中的联系信息。

我可以将我的电子邮件应用凭证交给 Promotion Manager web 应用，但是我不喜欢这个选项。Promotion Manager web 应用是一个公共 web 应用。如果我与它共享凭据，它很可能会有意或无意地将凭据存储或记录在某个地方。因此，该组织中的某个人可以将我的凭据发送给我的竞争对手，然后他可以获得我的整个客户群的详细信息。这对我的生意会是毁灭性的。也许 Promotion Manager 的开发者遵循了良好的安全实践，但我不能指望这一点。太多的利害攸关，甚至考虑共享证书。

幸运的是，还有另一种选择。假设推广经理需要访问我的联系信息。它不需要我的凭证，而是将我重定向到电子邮件 web 应用，在那里我可以放心地输入我的凭证并同意共享我的联系信息的子集。电子邮件 web 应用向促销经理发出一个临时令牌，并将我放回促销经理网页。促销经理使用令牌，提取联系信息，并将信息显示给我。我查看列表，一旦满意，就点击一个按钮，开始向列表上的人发送电子邮件。在这种情况下，我从不需要与 Promotion Manager 应用共享电子邮件应用凭据。我很开心！

这就是 OAuth 如何帮助我避开必须向另一个应用提供我的联系人应用的凭证这一令人不快的情况。在前面的场景中，Promotion Manager web 应用很可能不会从电子邮件应用发出对某个网页的请求，而是通过 web 抓取技术从 HTML 中提取数据。这里的交流很可能是通过某种 web API，这是可编程 web 的标志，也是 Web 2.0 的关键部分。你在这里！在走了一点弯路之后，我们又回到了 web APIs 的正轨上。

OAuth 场景的最佳现实类比是 OAuth 规范的前主要作者和编辑 Eran Hammer 提供的代客泊车类比。你给服务员代客钥匙，但不是“真正的”钥匙，代表你停车。专用钥匙可以点火，但不能打开杂物箱或行李箱。因此，在前面的示例中，由电子邮件 web 应用发出的临时令牌就是代客钥匙。它不能代替真正的钥匙。代客钥匙只能执行真正钥匙的一部分功能。类似地，通过使用令牌，Promotion Manager web 应用只能检索联系信息的子集，但不能自由访问电子邮件 web 应用中的每一位信息。

## OPENID 诉 oauth 案

OpenID 和 OAuth 是两回事，虽然它们是有联系的。它们都是开放标准，这应该解释了为什么它们都以字母“o”开头。OAuth 与授权有关，而 OpenID 与身份验证有关。但它们都属于安全领域。

许多 web 用户试图重用他们的凭据，主要是密码，从安全角度来看，这是一种糟糕的做法。如果你很勤奋，你需要保持至少 10 或 20 个证书，这取决于你在日常生活中拥抱网络的程度。OpenID 试图通过描述统一数字身份的标准来解决这个问题。

例如，假设您使用 OpenID 提供商（如 Google）创建了一个身份，并使用相同的身份登录到另一个 web 应用。即使您使用相同的身份，您也不需要在另一个 web 应用中输入您的 Google 凭据。当 web 应用要求您进行身份验证时，它不会向您显示输入凭据的登录页面；相反，它会将你重定向到 OpenID 提供商 Google 托管的页面。因为您是在 Google 域内的页面上，所以您可以放心地输入您的 Google 凭据。当 Google 成功验证您的身份时，您将被视为以给定 OpenID 指定的身份登录到依赖方 web 应用。

## OAuth 2.0 角色

OAuth 2.0 定义了四个角色。这个术语对于理解 OAuth 非常重要。您可以通过 URL `http://tools.ietf.org/html/rfc6749` 在 OAuth 2.0 规范征求意见稿（RFC）6749“OAuth 2.0 授权框架”中找到更多信息。

1.  资源所有者— 通常是授权访问受保护资源的最终用户。在前面的例子中，我讨论了电子邮件应用和 Promotion Manager web 应用之间的交互，资源所有者是我，资源是联系人列表。

2.  资源服务器— 托管受保护资源的服务器，能够接受访问令牌并为请求提供服务。在前面的示例中，运行电子邮件 web 应用的服务器是资源服务器。

3.  客户端—需要访问受保护资源的应用。在前面的示例中，客户端是 Promotion Manager web 应用。

4.  授权服务器— 在对资源所有者进行身份验证并获得资源所有者的授权后，向客户端应用颁发访问令牌的服务器。在前面的场景中，资源服务器和授权服务器是相同的。它们也可以是分开的。

电子邮件应用有两个组成部分：web 应用和 web API。资源服务器托管 web API，比如说 `www.my-email.com/api/contacts`。授权服务器托管 web 页面 `www.my-email.com/oauth`，我在其中输入我的凭证并同意授予访问权限。在这种情况下，`www.my-email.com` 既是授权服务器又是资源服务器，但是 web 应用代表授权服务器，web API 代表资源服务器。

![image](img/sq.jpg) **注意** 从保护 ASP.NET Web API 的角度来看，OAuth 2.0 定义的资源服务器对应的是你的 ASP.NET Web API 需要保护。OAuth 2.0 规范定义的客户端是使用 ASP.NET Web API 的客户端应用。客户端应用从授权服务器获取一个访问令牌，并将其提供给 ASP.NET Web API，作为访问资源服务器托管的受保护资源的凭证。

## OAuth 2.0 客户端类型

OAuth 2.0 定义了两种客户端类型：

1.  **保密客户** — 能够对其凭证保密的客户。这可以是在服务器上运行的 web 应用，例如 ASP.NET MVC web 应用，其中服务器端代码（例如充当客户端的控制器）是机密客户端。在这种情况下，最终用户即使是资源所有者，也无法访问授权服务器颁发的任何密钥、机密或令牌。

2.  **公众客户** — 无法对其凭证保密的客户。公共客户端的例子有在客户端机器上运行的 Windows Presentation Foundation（WPF）应用、在浏览器中运行 JQuery 的网页、或者在浏览器中运行的插件（例如 Silverlight）。

## OAuth 2.0 客户端配置文件

在上述电子邮件应用和促销经理应用的场景中，客户端是一个 web 应用。OAuth 2.0 规范将这种类型的客户端应用称为客户端配置文件，并定义了三种这样的配置文件。

# OAuth 2.0 授权类型

1.  **网络应用**—网络应用是运行在网络服务器上的机密客户端。在 OAuth 2.0 的上下文中，这是指在 web 服务器中执行的服务器端代码，例如 `ASP.NET MVC` 中的控制器动作方法，甚至是视图中的 C# 代码，而不是 JavaScript 代码，即使它是 `ASP.NET MVC` Web 应用的一部分。

2.  **基于用户代理的应用**—在 web 浏览器环境下运行的公共客户端，如 `JQuery` 或 `Silverlight` 插件。

3.  **原生应用**—在资源所有者使用的设备上的客户端安装并执行的公共客户端。这包括运行在笔记本电脑或台式机上的 `WPF` 或 `WinForms` 应用，运行在 `Surface` 上的微软 Windows 8 应用，或者运行在 `iPhone` 或 `iPad` 上的本地应用。与基于用户代理的应用配置文件不同，本机应用没有完整的浏览器功能。

授权许可是代表资源所有者同意允许或授予对受保护资源的访问的凭证。客户端应用使用授权许可来获得访问令牌，该令牌是表示由资源所有者授予客户端的授权的字符串。`OAuth 2.0` 规范定义了四种现成的授权类型，并提供了一种用于添加额外授权类型的扩展机制。

1.  授权代码
2.  隐形的
3.  资源所有者密码
4.  客户端凭据

## 授权码授予

授权代码授权适用于 web 应用配置文件，即在服务器中执行的代码。顾名思义，授权码与授权类型相关联。这种授权类型包括两个主要步骤。

1.  一旦资源所有者授予对受保护资源的访问权，授权服务器通过将浏览器重定向到请求中指定的回调 URI 以及查询字符串中的授权代码，将授权代码返回给客户端。
2.  作为客户端的 web 应用将这个授权代码与授权服务器交换一个访问令牌。授权服务器可以选择性地向客户端返回刷新令牌。

这个两步过程旨在确保访问和刷新令牌都被限制在客户端 web 应用(服务器端)中，并且永远不会被传递给浏览器。甚至资源所有者也无法看到令牌。只有授权代码对浏览器和资源所有者可见。`OAuth 2.0` 规范用来限制令牌泄漏到浏览器中，从而落入资源所有者或恶意用户手中的秘密武器是客户端秘密。

对于任何人来说，要用授权码交换访问令牌，都需要两样东西:客户机 ID 和客户机秘密。只有客户端应用知道客户端秘密。资源所有者不知道这个秘密，因此他们自己不能获得访问令牌，即使浏览器有可用的授权码。因此，通过这种授权类型获得的令牌绝不会泄露给浏览器，因此授权服务器可以选择返回一个刷新令牌。刷新令牌是一种长期存在的令牌，客户端应用可以使用它来获取新的访问令牌，而无需再次经过获得用户同意的步骤。我将在本章后面介绍刷新令牌。

![image](img/sq.jpg) **注**这听起来可能是显而易见的，但这里有一点需要澄清。最终用户是资源所有者或生产中应用的实际用户。如果您将自己，即开发人员，误认为是最终用户，您可能会认为您知道客户端的秘密，并且您可以获得令牌。在遵循正确安全程序的 IT 组织中，即使是创建应用的开发团队也不会知道在生产环境中运行的应用的客户端机密。只有系统管理员会将这些值复制到加密的配置文件中，您的代码会从该文件中读取这些值。

## 隐性资助

隐式授权适用于基于用户代理的应用，例如在 web 浏览器环境下运行的 `JavaScript`。这是授权码授权的简化版本。资源所有者一授予对受保护资源的访问权，访问权标就立即在回调 URI 的散列片段中返回给客户机应用。不涉及任何代码的交换。因为访问令牌可供浏览器使用，因此最终用户也可以使用，所以刷新令牌不适用于此授权类型。如果访问令牌过期，则没有刷新令牌供客户端应用自动获取新的访问令牌。客户端应用必须再次经历请求用户同意并随后获得新的访问令牌的原始步骤。

## 资源所有者密码授权

资源所有者密码授权听起来可能有点矛盾，因为客户端在收到资源所有者(最终用户)的密码后，会用资源所有者密码来交换访问令牌。这种授权类型可能会给你这样的印象，即它违背了 OAuth 的基本前提，即不要将一个应用的凭证与另一个共享。然而，这种授权类型确实有用例。它用于用户可以信任的客户端以及授权服务器。例如，如果我试图使用 `Google` 提供的 web API，我会很轻松地在 `Google` 托管的网页上输入我的 `Google` 凭据。如果客户端应用本身是由谷歌创建的，比如谷歌创建的在我的手机上运行的应用，我应该同样可以放心地将它输入到客户端应用中。

值得注意的是，设计用于这种授权类型的客户端应用不会在任何地方保存凭据。它是从终端用户处获得的，并立即被交换为访问令牌。客户端应用不能记录凭据或将其存储在某个地方供以后使用。

使用这种授权类型可以提高性能。在没有这种授权类型的情况下，唯一可用的选项是在调用 web API 时将最终用户凭证(用户 ID 和密码)直接发送到资源服务器。作为每个请求的一部分，资源服务器(或 web API)需要验证凭证。这通常意味着访问数据存储。通过使用资源所有者密码授权，凭据被交换为令牌，令牌可以包含足够的信息来建立身份而无需身份验证。

举个简单的例子，假设一个令牌只包含用户 ID 和一些额外的数据，所有数据都经过加密，并且可能使用 `HMAC` 进行签名。只要 web API 能够解密和验证 `HMAC`，它就可以从令牌中获取数据并建立身份，而无需访问数据存储。如果资源服务器和授权服务器(通常来自同一个组织)共享相同的加密和签名密钥，这很容易实现。只要 web API 能够解密和验证 `HMAC`，就证明该令牌是可信的。身份可以在此基础上建立。

## 客户端凭据授予

利用客户端凭证授权，客户端应用用其自己的凭证交换访问令牌。这种类型的授权适用于受保护资源不属于特定用户的情况。在我在本章前面提供的场景中，资源是“我的”联系人列表。我是拥有该列表的特定用户。相反，如果某个资源不是特定于某个用户的，而是所有用户共有的，则可以使用客户端凭据授权。一个很好的例子是应用首选项或类似的东西，它们可以通过资源服务器公开的 API 进行修改。这些首选项并不特定于任何单个最终用户，而是仅适用于客户端应用。

当用户同意提供对 OAuth 流之外的受保护资源的访问时，这种类型的授权也是适用的，可能通过带外过程，并且期望客户端无缝地访问受保护资源，而不需要每次都麻烦她进行授权。与这种授权类型相关联的流被称为两条腿的，因为客户端与资源服务器进行交互，而没有用户的参与。

明显的缺点是这种授权类型不适合个人用户拥有的受保护资源。此外，这种授权类型仅取决于客户端 ID 和客户端机密。如果这两者都受到威胁，任何人都可以获得访问令牌并使用 web API。

通过保持接受通过客户端凭证授权获得的令牌的 API 的数量尽可能少，可以最大限度地减少攻击的范围。此外，您可以通过使用预共享密钥在这个流的基础上构建额外的安全性。

## 访问令牌

在前面涉及电子邮件应用和促销管理器应用的场景中，我们看到作为促销管理器应用的客户端获得了一个令牌。更准确地说，令牌是由授权服务器发布的访问令牌，基于资源所有者或我授予的授权。客户端通过向资源服务器提供访问令牌来访问受保护的资源，即联系人列表。资源服务器验证访问令牌的新鲜度和范围。

一个访问令牌只是一个字符串，表示授予客户端的授权。因为访问令牌是由授权服务器发布并由资源服务器使用的，所以令牌的内容对于客户端来说通常是不透明的。`OAuth 2.0` 规范既没有定义必须如何构造或格式化访问令牌，也没有定义必须如何验证令牌。这取决于资源服务器(消费者)和授权服务器(生产者)。可以根据一些其他规范来构建访问令牌；例如，访问令牌可以是简单的 Web 令牌(`SWT`)或 JSON Web 令牌(`JWT`)。`OAuth 2.0` 规范确实引用了配套规范 `RFC 6750`，“`OAuth 2.0` 授权框架:承载令牌使用”，它描述了如何在 HTTP 请求中使用承载令牌来访问 `OAuth 2.0` 保护的资源。

在第 9 章中，我们简要介绍了不记名令牌与密钥持有者令牌的概念，以及 `AD FS` 发行的 `SAML` 令牌。简而言之，不记名令牌就像现金一样:谁发现谁保管，不问所有权问题。密钥持有者令牌需要支持的加密材料(如对称或不对称的密钥)来证明令牌所有权。

`OAuth 1.0` 支持加密签名，这在没有 `HTTPS` 或 `SSL`/`TLS`(传输安全)的情况下是必须的。`OAuth Web Resource Authorization Profiles`(`WRAP`)(`OAuth 2.0` 的前身)放弃了签名要求，转而支持传输安全性，并引入了不记名令牌，使得 `TLS` 成为此类令牌的强制要求。

### 作为承载令牌的接入令牌

`OAuth 2.0` 基本上为不同类型的客户端指定了从授权服务器获取访问令牌的方式，并将令牌提供给资源服务器以获得对受保护资源的访问，在我们的示例中，受保护资源是 web API。可以通过以下三种方式向 web API 呈现访问令牌。

1.  HTTP 头，使用授权 HTTP 请求头，如 `RFC 2617`“HTTP 认证:基本和摘要访问认证”所定义，我们在[第 4 章](04.html)中看到，以发送访问令牌。
2.  消息体，使用 HTTP 请求实体体。`RFC 6750` 规定了在请求正文中使用访问令牌必须满足的几个条件。一个值得注意的条件是整个请求体只能包含 ASCII 字符。此外，在 HTTP GET 中没有请求体。

3. 查询字符串，使用 HTTP 请求 URI。RFC 6750 规定只有在前两种方法都不可行的情况下才使用这种方法，因为在查询字符串中传递令牌存在安全缺陷，比如令牌被记录等等。

给定这三个选项，首选方法是使用 HTTP 授权头，因为它可以一致地用于所有 HTTP 方法，并且 XML、JSON 和头的请求内容类型不会被缓存或记录。事实上，像 SWT 和 JWT 这样的 web 令牌努力保持令牌在 HTTP 授权请求头中的紧凑性，以便于传输。SAML 标记是 XML，不是为更小的尺寸设计的；正如我们在第 10 章中看到的，这是 web 令牌在 RESTful web APIs 世界中受到青睐的原因之一。

当访问令牌在 HTTP 授权请求报头中时，所使用的对应方案是承载方案。[清单 11-1](#list1) 显示了一个使用承载方案的请求头的例子。

[***清单 11-1。***](#_list1) HTTP 授权头承载方案

```cs
GET /api/employees/12345 HTTP/1.1
Host: my-server.com
Authorization: Bearer DFJQNC694GisUrPVZap5pdyWLohFK==
```

## 刷新令牌

授权服务器将刷新令牌与访问令牌一起发布给客户端。刷新令牌的目的是让客户端应用向授权服务器提供刷新令牌，并在当前访问令牌无效时获得新的访问令牌。像访问令牌一样，刷新令牌只是表示授予客户端的授权的字符串，刷新令牌的内容对客户端是不透明的。然而，与访问令牌不同的是，刷新令牌从不呈现给资源服务器，并且只用于授权服务器。

刷新令牌是授权码授权的区别属性，适用于 web 应用(机密客户端)。与隐式授权相比，授权码授权有点复杂。还有一个额外的步骤是将代码换成令牌。像 OAuth 这样的规范是由一群聪明人创建的，经过了大量的思考和深思熟虑！他们没有无缘无故地增加一个额外的步骤。这个额外的步骤，或者说抽象，是为了确保令牌只存在于 web 应用的服务器端。如前一节所述，用户代理或最终用户所能看到的只是授权码，授权码本身没有任何价值，除非它与客户机机密一起发送，以换取令牌。因此，即使是授予资源访问权限的资源所有者也无法访问令牌。

为什么要小心确保令牌不会被传递给浏览器或最终用户呢？原因是刷新令牌。刷新令牌是长期令牌，而访问令牌的寿命很短。然而，使用刷新令牌，可以从授权服务器获得有效的访问令牌，而无需获得用户对共享受保护资源的同意。因此，刷新令牌是一个珍贵的财产。由于刷新令牌的寿命很长，因此客户端 web 应用可以保存它以供以后使用。由于与刷新令牌相关的安全隐患，它们不具有隐式授权，这不具有授权码交换的抽象步骤。

为什么要有额外的刷新令牌？为什么不只是让访问令牌长期存在呢？正如 Eran Hammer 在一个论坛上回答这类问题时所说的，原因是为了安全和性能。

1. 从安全的角度来看: 对于不记名令牌，TLS (HTTPS)是必须的。但即便如此，它也不如拥有加密备份的钥匙持有者令牌好。为了便于讨论，假设一个令牌落到了一个恶意用户的手中。如果令牌通过加密和使用带外共享密钥的签名实现了消息安全性，则中间人或非预期接收者对此无能为力，因为消息安全性确保了端到端的安全性。传输安全是一个很好的选择，不可能将令牌从传输通道中取出，但它不能保证端到端的安全性。因此，由于不记名令牌相对较弱，赋予它较短的生命周期可以减少恶意用户滥用的机会。

2. 从性能的角度来看: 为了撤销授予的访问权限，授权提供者通常会提供一个网站。要被撤销，令牌必须被无效。这意味着授权提供者必须将访问令牌存储在某个持久存储中，并针对每个 web API 请求访问该令牌，以查看授权是否已被撤销或是否仍然有效。出于性能原因，没有人愿意这样做。相反，它们只是将访问令牌的生命周期保持得相对较短，并在先前授予的访问被撤销时，让它自然死亡。

但是，授权提供者必须存储刷新令牌，因为随后的请求可以基于它获得新的访问令牌。但是这些请求不像实际的 API 调用那样频繁，当访问被撤销时，它们可以从数据存储中删除刷新令牌。

## 使用 Live Connect APIs

到目前为止，我们已经有了很多关于 OAuth 2.0 的理论。我们现在来看一下`如何使用` OAuth 2.0 来使用来自 ASP.NET MVC 应用的 Live Connect APIs。 Live Connect 是微软提供的基于 REST 的 API 集合，这样我们就可以将任何应用与 SkyDrive、Hotmail 和 Messenger 等服务集成在一起。

我可以写一页又一页的理论，但是除非你通过几个例子看到 OAuth 的实际操作，否则很难理解这个理论。在这一点上，我们是在桌子的另一边。也就是说，我们是尝试使用 Live Connect APIs 的客户端。我们还没有到可以在我们的 ASP.NET Web API 中实现授权的地步。一旦我们在桌子的这一边感到舒适，我们就会移到桌子的另一边！

### 在 Live Connect 门户中注册您的应用

在使用 Live Connect 进行任何操作之前，您必须在 Microsoft Live 应用管理门户中为您的应用创建一个条目。网址是`https://manage.dev.live.com`。当然，您甚至需要一个 Live ID 来登录管理门户。以下步骤显示了如何注册您的应用。

1.  After logging into the portal, you will land on a page, as shown in [Figure 11-1](#Fig1). Give a name to the application and click I accept.

    ![9781430257820_Fig11-01.jpg](img/9781430257820_Fig11-01.jpg)

    [图 11-1。](#_Fig1)在应用管理门户注册

2.  That creates the application and puts you on the next screen, shown in [Figure 11-2](#Fig2). On this page, we are interested in the client ID and client secret. We will use them in our code. In the Redirect domain text box, you must enter a valid domain. You cannot use `http://localhost`, for example. The portal is unforgiving and needs a valid domain name. If you own one, you can go ahead and use your domain name, such as `http://www.my-server.com`. If you don’t have a valid domain, you can trick the browser on your computer into thinking that it is going to `www.my-server.com` by making an entry in the hosts file. You can find the file in `C:\Windows\System32\drivers\etc`. The file name is hosts, without any extension. Just add an entry, `127.0.0.1` `www.my-server.com`, to the file. If you now ping `www.my-server.com`, it will ping 127.0.0.1\. In other words, Live Connect is happy that you have provided a proper domain name, and your browser will be happy because it will be able to resolve the server address to an IP, which happens to be your loopback IP. Leave the No radio button selected for Mobile client app.

    ![9781430257820_Fig11-02.jpg](img/9781430257820_Fig11-02.jpg)

    [图 11-2。](#_Fig2) API 设置

### 使用隐式授权访问 Live Connect

现在我们可以看到 OAuth 2.0 的运行了。我们先来看看隐式授权，因为这是最简单的流程。您可能还记得前面的章节，隐式授权类型适用于基于用户代理的应用，比如在 web 浏览器环境下运行的 JavaScript，并且不需要交换授权代码，这对于初学者来说很简单。

我使用一个基本的 ASP.NET MVC 应用进行说明。我在`HomeController`里面用了两个动作方法:`Index`和`Parse`。作为对应于`Index`动作方法的视图的一部分，我有 JavaScript 代码向 Live Connect 授权端点`https://login.live.com/oauth20_authorize.srf`发出令牌请求，将另一个动作方法`/Home/Parse`指定为回调 URI。Live Connect 将浏览器重定向到回调 URI，在哈希片段中传递令牌。由`/Home/Parse`呈现的 JavaScript 获取这个令牌，调用 Live Connect，并显示 API 返回的数据，在本例中是用户名。以下步骤总结了作为隐式授权流程一部分的流程。

## 以下步骤总结了作为隐式授权流程一部分的流程

1.  客户端应用(在本例中是 ASP.NET MVC 应用)通过将用户的浏览器定向到 Live Connect 授权端点、传入客户端 ID、范围、重定向 URL 和查询字符串中 `response_type` 的令牌值来启动流程。

2.  系统会提示用户输入其 Live Connect 凭据，在身份验证之后，用户会同意或拒绝客户端的访问请求。

3.  Live Connect 将浏览器重定向到初始请求中指定的 URI。作为 URI 的一部分，在 URI 片段中传递一个访问令牌，如下所示:`http://www.my-server.com/OAuthLiveAPI/Home/Parse#access_token=<token>`。

4.  浏览器通过向服务器发出请求来遵循重定向。在我们的例子中，GET 请求被发送到`/Home/Parse`，`Parse`操作方法运行，相应的视图被发送回浏览器。URI 碎片不会发送到服务器。

5.  作为`/Home/Parse`视图呈现结果返回给浏览器的 HTML 包含读取片段和提取令牌所需的 JavaScript。在我们的例子中，`location.hash.slice(1)`是实现它的代码，尽管它太简单了，无法处理任何其他返回的元素或错误。

提取令牌后，可以使用令牌调用 API。[图 11-3](#Fig3) 说明了获得访问令牌的隐式授权流程的前面步骤。

![9781430257820_Fig11-03.jpg](img/9781430257820_Fig11-03.jpg)

[图 11-3。](#_Fig3)隐性授予

## 以下详细步骤显示了使用隐式授权流从 Live Connect 获取访问令牌，并随后调用 Live Connect API，将令牌呈现为凭证

1.  Launch Microsoft Visual Studio as an administrator and create a basic ASP.NET MVC project with the name `OAuthLiveAPI`. We will limit our changes to only the views. There is no real need for an MVC project here, but it will make life a bit easier because Visual Studio can create a virtual directory for us in local IIS. You can create static HTML pages and put them in a virtual folder if you would like.

    在 IIS 上运行

    我使用本地 IIS 服务器来运行这个应用，这样我就不需要处理端口了。若要打开本书附带的代码示例，必须以管理员身份运行 Visual Studio，并打开解决方案文件，以便正确加载项目。提醒一下，您可以在位于`www.apress.com`的 Apress 网站的源代码/下载区找到代码示例。

    如果您运行 IIS 7.0 或 IIS 7.5，您的 IIS 可能很难处理 ASP.NET MVC 和 web API 常见的无扩展名 URL。您可以安装一个 hot fix (`http://support.microsoft.com/kb/980368`)来解决此问题，也可以在 `web.config` 文件中设置`runAllManagedModulesForAllRequests="true"`，如下所示。

    ```cs
    <system.webServer>
            . . .
    <modules runAllManagedModulesForAllRequests="true"/>
    </system.webServer>
    ```

    有关路由的更多信息，请参考 Thomas Marquardt 在 MSDN 的博客文章“ASP.NET MVC 路由如何工作及其对静态请求性能的影响”

2.  添加一个`HomeController`并为`/Home/Index`创建视图。在 Visual Studio 中右键单击`Index`操作方法，并选择 Add View…来创建视图。删除视图的全部内容，复制并粘贴[清单 11-2](#list2) 中的代码。它只是运行 JavaScript 用一堆查询字符串格式化一个 URL，并把你重定向到那个 URL。值得注意的是，查询字符串字段名来自规范。您需要使用规范中定义的具有正确值的完全相同的名称，这样协议才能工作。

    *   a.客户端标识符是从应用管理门户复制和粘贴的。

    *   b.在获得用户同意后，Live Connect 会将我们放回重定向 URI。它以`/Home/Parse`的形式给出。为此，我们需要提供一个`/Home/Parse`控制器动作方法。

    *   c.范围定义了用户希望授权您访问的内容。这里的列表是硬编码的，但是它通常基于用户同意授权的内容。

    *   d. The response type is hard-coded to “token.”

        [***清单 11-2。***](#_list2) 指标视图

        ```cs
        @section scripts{
        <script type="text/javascript">
                $(document).ready(function () {
                    var clientId = 'copy paste your client id here';
                    var redirectUri = ' http://www.my-server.com/OAuthLiveAPI/Home/Parse ';
                    var scope = 'wl.signin%20wl.basic';

        var url = ' https://login.live.com/oauth20_authorize.srf ';
        url += '?response_type=token&redirect_uri=' + redirectUri;
                    url += '&client_id=' + clientId + '&scope=' + scope;

                    document.location.href = url;

                });
        </script>
        }
        ```

3.  Create a new action method `Parse` that does nothing but returns the view - `public ActionResult Parse() { return View(); }`. In the view, shown in [Listing 11-3](#list3), extract the access token from the hash and simply stick the access token in the query string of the URL of the API. The code is ultra-simple. It neither handles the case of a user denying access nor other extra fields coming as part of the location hash. After you put the token into the URL, use JQuery to make a GET to the API and show the name of the user in a div. Use `getJSON()`for this because Live Connect returns a JSON response.

    [***清单 11-3。***](#_list3) 解析视图

```markdown
# 使用 ASP.NET MVC 与 Live Connect 集成

## 隐式授权

```cs
@section scripts{
<script type="text/javascript">
    $(document).ready(function () {
        var url = 'https://apis.live.net/v5.0/me?' + location.hash.slice(1);

        $.getJSON(url, function (data) {
            $('#data').html(data.name);
        });
    });
</script>
}

<div id="data"></div>
```

![image](img/sq.jpg)

**注意**：`parse.cshtml` Razor 视图使用 jQuery `getJSON` 方法从 Live Connect 获取 API 响应。我们正试图从运行在 `my-server.com` 环境下的 JavaScript 访问 `https://apis.live.net`，这违反了我们在[第 5 章](05.html)中看到的同源策略。因为 `XDomainRequest` 对象必须与 Internet Explorer 一起使用才能进行跨站点脚本编写，所以我们必须使用类似 Mozilla Firefox 的替代浏览器来运行这段代码。如果你必须使用 Internet Explorer 9.0 或更低版本，那就有点棘手了。你肯定必须使用 XDR，但是它需要请求者 URI 和请求者 URI 使用相同的方案。因为 `apis.live.net` 在 HTTPS，所以您必须在启用了 HTTPS 的 IIS 中运行这个 MVC 应用，这样 XDR 才能工作。或者您可以包含 `$.support.cors = true;` 并简单地启用跨域请求。

### 测试 ASP.NET MVC 应用

如果运行 MVC 应用，将从 `/Home/Index` 开始。除了返回相应的视图之外，控制器中没有要执行的代码。然而，在视图中，您使用 JavaScript 重定向到 Live Connect 授权端点 `/oauth20_authorize.srf`。

如果您没有登录，Live Connect 将提示您输入用户 ID 和密码。这里需要注意的重要一点是，您只在 Live Connect 中提供凭证，而不是在 JavaScript 的任何地方。接下来，它会要求您授予授权权限，如图[图 11-4](#Fig4) 所示。因为我们用过 `wl.signin` 和 `wl.basic`，Live Connect 要求对这两件事进行许可。单击“是”按钮授予访问权限。

![9781430257820_Fig11-04.jpg](img/9781430257820_Fig11-04.jpg)

[图 11-4。](#_Fig4) 实时连接要求用户授权访问

授予权限后，Live Connect 会发回一个与该范围对应的访问令牌。它将您置于重定向 URI 中，即 `/Home/Parse`，并在位置散列中发送令牌，看起来像这样：`http://www.my-server.com/OAuthLiveAPI/Home/Parse#access_token=<token>`。对应于此 GET，`Parse` 方法运行并呈现 JavaScript 以从 URI 片段中获取令牌。然后它调用 Live Connect API 以 JSON 的形式获取用户名，并在页面中显示出来。

## 使用授权码授权访问 Live Connect

与隐式授权类似，我使用 ASP.NET MVC 应用作为客户端应用，该应用使用授权代码授权从 Live Connect 获取访问令牌。与隐式授权不同，客户端应用必须是一个 web 应用，这是一个机密客户端。我在 `HomeController` 里面用了两个动作方法：`Login` 和 `Exchange`。`Login` 方法通过服务器端重定向将浏览器重定向到 Live Connect 授权端点，请求授权代码。Live Connect 通过重定向到请求中指定的回调 URI，在查询字符串中返回授权代码。回调 URI 对应于第二个动作方法，也就是 `Exchange` 方法。它检索令牌并调用 Live Connect API。与我们为隐式授权编写的代码形成鲜明对比的是，所有工作都在客户端完成，这里我们在服务器端（控制器）编写所有代码。下面的过程是授权码授权流程的一部分。

客户端是 ASP.NET MVC 应用，它通过将最终用户的浏览器定向到 Live Connect 授权端点，传入客户端 ID、作用域、重定向 URI 和查询字符串中 `response_type` 字段的 `"code"` 值来启动流程。

1.  Live Connect 向用户显示登录屏幕，验证输入的凭据，并要求用户同意共享受保护的资源。
2.  当用户授予访问权限时，Live Connect 会将浏览器重定向到初始请求中指定的重定向 URI，即 `/Home/Exchange`。Live Connect 使用授权代码指定查询字符串。
3.  浏览器进入 URI `/Home/Exchange?code=authzcode`。
4.  `Exchange` 动作方法有一个名为 `code` 的参数，MVC 框架将授权代码绑定到这个参数。使用代码、客户端 ID、客户端机密、之前使用的重定向 URI 和 `authorization_code` 的 `grant_type`，客户端 MVC 应用向 Live Connect 授权端点发送一个 POST。
5.  Live Connect 验证输入——授权码、客户机 ID、客户机机密等——并返回包含访问和刷新令牌的 JSON 响应。刷新令牌被存储以供将来使用。

使用访问令牌，MVC web 应用向传入访问令牌的 Live Connect web API 发出请求。[图 11-5](#Fig5) 说明了获得访问令牌的授权码授权流程的前述步骤。

![9781430257820_Fig11-05.jpg](img/9781430257820_Fig11-05.jpg)

[图 11-5。](#_Fig5) 授权码授予流程

以下是详细的步骤，向您展示了如何使用授权代码授权流从 Live Connect 获取访问令牌，并随后调用 Live Connect API，将令牌呈现为凭据。

1.  以管理员身份启动 Microsoft Visual Studio。
2.  使用我们在上一节创建的关于隐式授权的同一个 ASP.NET MVC 应用。
3.  向 `HomeController` 添加一个动作方法 `Login`，如[清单 11-4](#list4) 所示。逻辑非常简单，如以下步骤所示。
    *   a. 基于我们一直在做的同一个授权端点构建一个 URI：`https://login.live.com/oauth20_authorize.srf`。
    *   b. 查询字符串参数与我们在隐式授权中使用的参数完全相同，除了一点不同：字段 `response_type` 的值是 `"code"`，代表授权代码。
    *   c. 指定另一个动作方法 `Exchange`，作为重定向 URI。
    *   d. 为授权端点传入一个新的作用域 `wl.offline_access` 以返回一个刷新令牌。关于使用刷新令牌的细节将在后面的章节中介绍。
    *   e. 最后，重定向到 Live Connect 授权端点的 URI。

[**清单 11-4。**](#_list4) 登录操作方法
```

# OAuth 2.0 授权代码流实现

```cs
public ActionResult Login()
{
    string clientId = "your client Id";
    string redirectUri = " http://www.my-server.com/OAuthLiveAPI/Home/Exchange ";
    string scope = "wl.signin%20wl.basic%20wl.offline_access";

    string url = " https://login.live.com/oauth20_authorize.srf ";
    url += "?response_type=code&redirect_uri={0}&client_id={1}&scope={2}";

    url = String.Format(url, redirectUri, clientId, scope);

    return Redirect(url);
}
```

![image](img/sq.jpg) **注意** 因为`/Home/Index`操作方法已经用于隐式授权流，所以您需要对`App_Start`文件夹中的`RouteConfig.cs`进行更改，使`Login`方法成为默认操作。您需要这样做，以便当您运行应用时，它以`/Home/Login`启动，从而启动授权代码流。编辑`routes.MapRoute()`设置默认值如下：`defaults: new { controller = "Home", action = "Login", id = UrlParameter.Optional }`。

## 4. 添加操作方法 `Exchange`

添加操作方法 `Exchange`，如[清单 11-5](#list5)所示。Live Connect 发送的授权代码通过名为 `code` 的参数提供给您。如果您不熟悉 ASP.NET MVC，这里有一个关于绑定的简要介绍：MVC 将操作方法参数绑定到传入的数据、表单字段或查询字符串；通过绑定，它从这些元素中提取值并放入参数中。这非常方便！

[***清单 11-5。***](#_list5) 交换动作法

```cs
public ActionResult Exchange(string code)
{
    string result = String.Empty;

    // Remainder of the code goes here - look at the following steps
}
```

## 5. 使用授权代码换取令牌

使用授权代码，并通过 `HttpClient` 类的实例向授权端点发送 HTTP POST 请求，如[清单 11-6](#list6)所示。在 HTTP POST 中需要注意的一个重要点是传递了客户端密钥。如前一节所述，这是只有客户端应用程序知道的“秘方”，确保除了客户端应用程序之外，没有其他实体可以获取访问令牌。除了客户端密钥，请求体中还发送了其他参数，如客户端 ID、重定向 URI、此操作方法作为参数接收的授权代码，以及授权类型“authorization_code”。

[***清单 11-6。***](#_list6) 用代码换取令牌

```cs
using (HttpClient client = new HttpClient())
{
    var postData = new List<KeyValuePair<string, string>>();
    postData.Add(new KeyValuePair<string, string>("client_id", "your client id"));
    postData.Add(new KeyValuePair<string, string>("redirect_uri",
                                                " http://www.my-server.com/OAuthLiveAPI/Home/Exchange "));
    postData.Add(new KeyValuePair<string, string>("client_secret", "your client secret"));
    postData.Add(new KeyValuePair<string, string>("code", code)); // retrieved from query string
    postData.Add(new KeyValuePair<string, string>("grant_type", "authorization_code"));

    HttpContent content = new FormUrlEncodedContent(postData);

    var tokenResponse = client.PostAsync(" https://login.live.com/oauth20_token.srf ", content)
                                                    .Result;

    if (tokenResponse.IsSuccessStatusCode)
    {
        // Use the token - look at the following steps
    }
}
```

![image](img/sq.jpg) **注意** 在[清单 11-6](#list6) 中，客户端 ID 和客户端秘密在消息体中发送。OAuth 2.0 允许这两者分别作为使用基本方案的 HTTP 授权请求头中的用户 ID 和密码发送。

## 6. 处理 JSON 响应

Live Connect 返回一个 JSON 响应，如[清单 11-7](#list7)所示。令牌已为简洁起见而截断。

[***清单 11-7。***](#_list7) JSON 响应来自 Live Connect

```cs
{
    "token_type":"bearer",
    "expires_in":3600,
    "scope":"wl.signin wl.basic wl.offline_access",
    "access_token":"EwAw. . .YAAA=",
    "refresh_token":"CicFtyZ. . .pl7UCp",
    "authentication_token":"eyJh. . .3Rhg1C80E"
}
```

## 解析 JSON 响应并提取访问令牌

7.  使用 `System.Json` 解析 JSON 响应并提取访问令牌。你需要通过 NuGet 获取它。在 Visual Studio 的解决方案资源管理器中，右键单击项目的“引用”，然后单击“管理 NuGet 包”。单击“联机” ![image](img/arrow.jpg) “全部”，搜索 ‘System.Json’，并安装它（参见 [图 11-6](#Fig6)）。

    ![9781430257820_Fig11-06.jpg](img/9781430257820_Fig11-06.jpg)

    [图 11-6。](#_Fig6) `System.Json` NuGet

8.  提取令牌后，调用 `Live Connect API` 并传递令牌，然后获取返回的结果，该结果同样是 JSON。参见 [清单 11-8](#list8)。

    [***清单 11-8。***](#_list8) 提取令牌并调用 `Live Connect API`

    ```cs
    var token = tokenResponse.Content.ReadAsStringAsync().Result;

    JsonValue value = JsonValue.Parse(token);
    string accessToken = (string)value["access_token"];

    var apiResponse = client
                        .GetAsync(" https://apis.live.net/v5.0/me?access_token =" + accessToken)
                            .Result;

    if (apiResponse.IsSuccessStatusCode)
    {
        result = apiResponse.Content.ReadAsStringAsync().Result;
    }
    ```

9.  解析来自 `Live Connect API` 的响应 JSON，检索名称，并将其作为文本输出返回。操作方法没有关联的视图。返回的文本值仅由浏览器渲染。参见 [清单 11-9](#list9)。

    [***清单 11-9。***](#_list9) 返回 API 响应视图

    ```cs
    if (String.IsNullOrEmpty(result))
        return new EmptyResult();
    else
        return Content((string)JsonValue.Parse(result)["name"]);
    ```

## 测试 ASP.NET MVC 应用

如果您运行 MVC 应用，您将从 `/Home/Login` 开始，因为 `Login` 现在被配置为默认操作。此时，用户（即资源所有者）被重定向到 `Live Connect` 登录屏幕，以输入凭据。一旦 `Live Connect` 对用户进行了身份验证，就会向用户显示一个请求同意的屏幕，如 [图 11-7](#Fig7) 所示。

![9781430257820_Fig11-07.jpg](img/9781430257820_Fig11-07.jpg)

[图 11-7。](#_Fig7) `Live Connect` 要求用户授予访问权限

在隐式授权的前面部分中，发送的作用域是 `wl.signin` 和 `wl.basic`。对于授权代码授权，还传递了 `wl.offline_access` 的附加作用域。图 11-7 中的截图显示了当 `Live Connect` 请求用户同意共享时，与请求中的范围相对应的三个条目。这个额外作用域的重要性在于，`Live Connect` 返回该作用域的刷新令牌。我将在后面的小节中介绍如何使用刷新令牌来获取访问令牌。

当用户单击 Yes 按钮时，浏览器被重定向到 `http://www.my-server.com/OAuthLiveAPI/Home/Exchange?code=<authz code>`。授权码在查询字符串中发送。`Exchange` 动作方法接收代码，将其交换为访问令牌，并随后调用传递令牌的 `Live Connect API`。

![image](img/sq.jpg) **注意** 与隐式授权不同，授权码授权从不向浏览器暴露访问和刷新令牌。甚至资源所有者也无法看到令牌。只有授权代码对浏览器和资源所有者可见。

## 使用刷新令牌来获得访问令牌

当客户端向授权服务器请求用授权码交换访问令牌时，刷新令牌与授权码授权中的访问令牌一起被发送。刷新令牌可用于获得新的访问令牌，而无需再次请求用户同意，我在这里展示了这一点。

在上一节中，我向您展示了如何使用 `System.Json` 解析来自授权服务器的 JSON 响应并提取访问令牌。[清单 11-10](#list10) 显示了我们在 [清单 11-8](#list8) 中看到的相同代码，但是做了修改以获得刷新令牌。额外的代码行以粗体显示。使用硬编码的关键字“userId”将刷新令牌添加到字典中。这样做主要是为了说明如何使用刷新令牌。实际上，刷新令牌存储在持久性存储中，因为它们是长期存在的。

[***清单 11-10。***](#_list10) 提取刷新令牌

```cs
var token = tokenResponse.Content.ReadAsStringAsync().Result;

JsonValue value = JsonValue.Parse(token);
string accessToken = (string)value["access_token"];
string refreshToken = (string)value["refresh_token"];

tokens["userId"] = refreshToken;

var apiResponse = client
                        .GetAsync(" https://apis.live.net/v5.0/me?access_token =" + accessToken)
                            .Result;

if (apiResponse.IsSuccessStatusCode)
{
    result = apiResponse.Content.ReadAsStringAsync().Result;
}
```

当然，需要客户端 ID 和客户端密码，但是用户不必同意这个刷新过程，因为它是自动完成的。话虽如此，`Live Connect` 确实在第一次征求用户同意的点上询问了用户（见 [图 11-7](#Fig7) 中的第三项）。

现在让我们看看如何从刷新令牌获取访问令牌。参见 [清单 11-11](#list11)。该逻辑类似于获取访问令牌的逻辑。请注意，在将授权代码交换为访问令牌时，使用“刷新令牌”作为授权类型，而不是“授权代码”。出于显而易见的原因，必须发送刷新令牌。另外，请注意，这需要客户端机密，就像代码到令牌的交换一样。来自 `Live Connect` 的响应包含提取出来的访问令牌，类似于前面代码到令牌交换的代码。

[***清单 11-11。***](#_list11) 访问令牌来自刷新令牌

## 撤销拨款

一旦资源所有者或用户授予访问权限，它就不是一成不变的了。存在用户想要撤销授权的情况。为此，Microsoft 提供了一个门户，资源所有者提供的授权可以在其中撤销。网址是`https://consent.live.com`。参见[图 11-8](#Fig8)。

![9781430257820_Fig11-08.jpg](img/9781430257820_Fig11-08.jpg)

[图 11-8。](#_Fig8)撤销授权

要撤销授予的访问权限，请选中所有复选框，然后单击撤销访问权限。这使刷新令牌无效，并且基于刷新令牌的新访问令牌的任何请求都将失败。

## 使用资源所有者密码授权

Live Connect 不支持资源所有者密码授予类型。如果是这样，流程将与下面的步骤列表相同。

1.  客户端应用通常是由拥有资源服务器的同一组织创建的本地应用，它向用户显示一个屏幕，在该屏幕上可以输入凭证。

2.  用户直接在客户端应用中输入凭证，完全知道她正在客户端应用中输入凭证。用户确信客户端应用也来自托管资源的同一实体，因此是值得信任的。

3.  客户端向授权端点发送一个 POST，发送凭证和密码 `grant_type`。

4.  授权服务器验证请求并返回访问令牌。

[图 11-9](#Fig9) 说明了这个过程。

![9781430257820_Fig11-09.jpg](img/9781430257820_Fig11-09.jpg)

[图 11-9。](#_Fig9)资源所有者密码授予

如果您编写代码来使用资源所有者密码授权从 Live Connect 获得访问令牌，它将类似于清单 11-12 中所示的内容。密码的授权类型(`grant_type`)在请求中与其他常见元素一起传递，如客户端 ID 和客户端机密。资源所有者的凭证在消息体中发送，客户机 ID 和客户机机密在 HTTP 授权头中发送。根据实现的不同，所有内容都可以在消息体中发送。不管实现如何，这些调用有一点是肯定的，即它们必须利用传输安全性。

[***清单 11-12。***](#_list12) 资源所有者密码授予

```cs
using (HttpClient client = new HttpClient())
{
    string creds = String.Format("{0}:{1}", "your client id", "your client secret");
    byte[] bytes = Encoding.UTF8.GetBytes(creds);
    var header = new AuthenticationHeaderValue("Basic", Convert.ToBase64String(bytes));
    client.DefaultRequestHeaders.Authorization = header;

    var postData = new List<KeyValuePair<string, string>>();
    postData.Add(new KeyValuePair<string, string>("username", "jqhuman"));
    postData.Add(new KeyValuePair<string, string>("password", "p@ssw0rd"));
    postData.Add(new KeyValuePair<string, string>("grant_type", "password"));
    postData.Add(new KeyValuePair<string, string>("scope", "wl.signin wl.basic"));

    HttpContent content = new FormUrlEncodedContent(postData);

    var httpMessage = client.PostAsync("https://authorizationserver.com/endpoint", content).Result;

    if(httpMessage.IsSuccessStatusCode)
        Console.WriteLine(httpMessage.Content.ReadAsStringAsync().Result);
}
```

## 使用客户端凭证授权

Live Connect 不支持客户端凭据授予。但是，流程非常简单，如下步骤所示。

```cs
public ActionResult Refresh()
{
    string result = String.Empty;

    using (HttpClient client = new HttpClient())
    {
        var postData = new List<KeyValuePair<string, string>>();
        postData.Add(new KeyValuePair<string, string>("client_id", "your client id"));
        postData.Add(new KeyValuePair<string, string>("redirect_uri",
                         "http://www.my-server.com/OAuthLiveAPI/Home/Exchange"));
        postData.Add(new KeyValuePair<string, string>("client_secret", "your client secret"));
        postData.Add(new KeyValuePair<string, string>("refresh_token", tokens["userId"]));
        postData.Add(new KeyValuePair<string, string>("grant_type", "refresh_token"));

        HttpContent content = new FormUrlEncodedContent(postData);

        var tokenResponse = client.PostAsync("https://login.live.com/oauth20_token.srf", content)
                                 .Result;

        if (tokenResponse.IsSuccessStatusCode)
        {
            var token = tokenResponse.Content.ReadAsStringAsync().Result;

            JsonValue value = JsonValue.Parse(token);
            string accessToken = (string)value["access_token"];

            var apiResponse = client.GetAsync("https://apis.live.net/v5.0/me?access_token=" +
                                              accessToken).Result;
            if (apiResponse.IsSuccessStatusCode)
            {
                result = apiResponse.Content.ReadAsStringAsync().Result;
            }
        }
    }

    if (String.IsNullOrEmpty(result))
        return new EmptyResult();
    else
        return Content("Refreshed " + (string)JsonValue.Parse(result)["name"]);
}
```

![image](img/sq.jpg) `注意`授权码授权确保访问和刷新令牌只限于客户端 web 应用的服务器端组件。我用的是 ASP.NET 的 MVC 应用，所有代码都是在服务器端实现的。现在，如果在客户端用 JQuery 实现授权代码 `grant` 会怎么样？没有人可以检查您是如何从服务器端程序或客户端程序向端点发出请求的。但是 OAuth 2.0 规范是有原因的。您可以直接打破标准，但是在这种情况下，您的实现不仅不符合 OAuth 2.0，还会使您的实现容易受到攻击。

## 客户端凭证授权

1.  客户端应用向授权服务器端点发送 POST，发送客户端 ID、客户端机密和客户端凭证的 `grant_type`。

2.  在验证客户端 ID 和客户端秘密之后，授权服务器返回访问令牌。

[清单 11-13](#list13) 显示了使用客户端凭证授权来获取访问令牌的代码。

### 清单 11-13。委托人凭证授予

```cs
using (HttpClient client = new HttpClient())
{
    string creds = String.Format("{0}:{1}", "your client id", "your client secret");
    byte[] bytes = Encoding.UTF8.GetBytes(creds);
    var header = new AuthenticationHeaderValue("Basic",
Convert.ToBase64String(bytes));
    client.DefaultRequestHeaders.Authorization = header;

    var postData = new List<KeyValuePair<string, string>>();
    postData.Add(new KeyValuePair<string, string>("grant_type", "client_credentials"));

    HttpContent content = new FormUrlEncodedContent(postData);

var httpMessage = client.PostAsync(
" https://authorizationserver.com/endpoint ", content)
.Result;

    if(httpMessage.IsSuccessStatusCode)
        Console.WriteLine(httpMessage.Content.ReadAsStringAsync().Result);
}
```

如前面的示例所示，在某些实现中，客户端 ID 和客户端机密(分别为 `client_id` 和 `client_secret`)可以在消息体中传递，这与在 HTTP 授权头中传递不同。

## 摘要

对于基于 SOAP 的 web 服务，WS-Trust 和 WS-Security 为客户端应用提供了一种标准的方法来请求和获取安全令牌，然后将它作为身份验证的凭据提供给依赖方。在 ASP.NET Web API 所属的 REST 世界中，OAuth 是可与 WS-Trust 和 WS-Security 相媲美的规范。OAuth 1.0 是在 2006 年创建的最初版本，后来演变成了今天的 OAuth 2.0，没有向后兼容 OAuth 1.0。本书中关于 OAuth 的内容仅限于 OAuth 2.0 (RFC 6749，“OAuth 2.0 授权框架”)。

OAuth 代表开放授权。OAuth 规范的核心是访问令牌。OAuth 指定了客户端应用如何通过自身或者通过协调资源所有者或最终用户与底层 web 应用之间的批准交互，向授权服务器请求访问令牌。授权许可是代表资源所有者同意允许或授予对受保护资源的访问的凭证。客户端应用使用授权许可来获得访问令牌。OAuth 2.0 规范定义了四种现成的授权类型。

1.  授权代码授权，适用于 web 应用配置文件，即在服务器中执行的代码。

2.  隐式授权，适用于基于用户代理的应用，如在 web 浏览器环境下运行的 JavaScript。

3.  资源所有者密码授权，只能用于用户可以信任的客户端以及授权服务器。

4.  客户端凭据授予，适用于受保护资源不属于特定用户而是属于客户端应用本身的情况。

OAuth 2.0 规范参考配套规范 RFC 6750，“OAuth 2.0 授权框架:承载令牌使用”，它描述了如何在授权 HTTP 请求报头中使用访问令牌作为承载令牌来访问 OAuth 2.0 保护的资源。

Microsoft Live Connect 实施 OAuth 2.0 协议来验证用户。我在本章中使用了 Live Connect API 来演示 OAuth 2.0。