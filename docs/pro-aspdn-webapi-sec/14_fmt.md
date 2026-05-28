# 十四、双因素认证

系统通过用户标识符（通常缩写为用户 ID）来识别用户。系统确认用户确实是用户所声称的那个人的过程称为身份验证。我们在[第 5 章](05.html)中看到，用户可以通过三种类型的凭证进行身份验证：知识因素（用户知道什么）、所有权因素（用户拥有什么）和继承因素（用户是什么）。

当您的身份认证机制利用其中两个因素的组合时，它被称为双因素身份认证（TFA、T-FA 或 2FA）。TFA 现实生活中的一个例子是自动取款机（ATM）。在您使用 ATM 进行交易之前，您需要通过提供您的借记卡和 PIN 来进行身份验证。借记卡是你拥有的东西（所有权因素），PIN 是你知道的东西（知识因素）。您需要使用有效的借记卡和相应的 PIN 码进行交易。因为这个认证过程基于两个因素，所以它是一个 TFA。TFA 的另一个例子是需要使用硬件令牌或 USB 加密狗以及用户 ID 和密码组合的企业网络。

不言而喻，从安全角度来看，TFA 比单一因素身份验证更健壮。在这一章中，我将向你展示如何通过实现 TFA 来保护 `ASP.NET Web API`。

## 实现 TFA 的两种方式

在第 2 章中，我们看了无状态约束，这是服务被称为 RESTful 服务必须满足的约束之一。在 `ASP.NET Web API` 所属的无状态世界中，服务器端会话的概念并不存在。在典型的基于 UI 的应用中，认证只在用户开始使用应用时发生一次，与此不同，认证通常发生在 RESTful 服务的每个服务调用中。一般来说，这是设计 RESTful 服务身份验证的一个关键考虑因素。

使用由 `RSA SecurID` 等令牌生成的认证码在 TFA 实现中非常常见。`RSA` 令牌（不要与我们在[第 5 章](05.html)中看到的声明容器安全令牌相混淆）生成一个代码，该代码在固定的持续时间后改变，通常是一分钟。每分钟都会生成一个新代码，当应用提示输入代码时，用户必须输入令牌显示的代码。如果用户输入正确的代码，就向应用证明用户拥有令牌。这些实施中的知识因素通常是除 `RSA` 代码之外还需要输入的密码。

在 `ASP.NET Web API` 支持的 RESTful 服务的情况下，用一个随时间不断变化的凭证（如由令牌生成的代码的凭证）来实现 TFA 是不实际的。在基于 UI 的应用中，用户可以在登录时参考令牌并输入生成的代码，但是同一用户在每次调用 web API 时都输入令牌生成的代码是不现实的。因此，对于所有 API 调用，您将无法使用时间敏感的凭据来实现 `ASP.NET Web API` 的 TFA。您可以只使用不随时间变化的凭证来为所有呼叫实现 TFA。

然而，可以利用令牌生成的认证码来为一些选择性的、偶尔但重要的呼叫实现双因素安全性。通常，应用使用一个因素来验证服务调用，比如密码这样的知识因素。当用户请求执行敏感操作时，web API 将安全需求提升到双因素安全，并要求令牌生成的身份验证代码作为所有权因素，以及用户 ID 和密码的基础知识因素。

让我们以一个银行应用为例。当您试图做一些重要的事情时，比如为资金转移添加一个新的收款人，相应的 API 调用可以要求一个额外的所有权因子，而对于其他典型的请求则接受一个单一的因子。添加收款人总是很重要，因为拥有您的凭证的恶意用户可以将自己添加为收款人，并耗尽您的帐户。因此 TFA 对这种类型的请求总是有意义的。

在其他一些情况下，根据输入或其他一些参数，甚至对于选择性的动作，也将需要 TFA。这种情况的一个例子是资金转移。如果您转账 50 美元，您将不会想要伸手到令牌获取验证码来完成转账。用例的双因素安全性成为一个棘手的问题。然而，如果你转账 5 万美元，你无疑会想要 TFA 提供的额外保护。

考虑到前面提到的与用 `ASP.NET Web API` 实现 TFA 相关的几点，我将我在本章中介绍的 TFA 技术分为以下两类。

1.  **一揽子 TFA:** 所有的 `ASP.NET Web API` 调用都需要 TFA。因为最终用户为每个调用提供凭据是不可行的，所以客户端应用必须获得一次凭据，并在所有后续调用中重复使用相同的凭据。不随时间变化的凭证对于实施这种类型的 TFA 是至关重要的。通过结合我在前面关于基于知识和基于所有权的安全性的章节中介绍的身份验证因素，我说明了这种类型的 TFA 的实现。对于示例实现，我采用 HTTP 基本身份验证方案中呈现给 `ASP.NET Web API` 的密码的知识因素和 X.509 客户端证书的所有权因素。

2.  **按请求 TFA:** `ASP.NET Web API` 通常基于一个因素进行认证，即密码的知识因素。对于一些重要的 API 调用，`ASP.NET Web API` 将安全性提升到双因素安全性，并要求一个额外的所有权因素来成功地验证和服务请求。我使用一个名为 `Google Authenticator` 的应用来实现这种类型的 TFA。`Google Authenticator` 是一个基于移动设备的应用，旨在作为一个软件令牌，为 TFA 生成认证码。必须对客户端应用进行编程，以解释来自 web API 的响应，并为某些操作要求额外的凭据。在这种类型的 TFA 中，应用注册时输入到 `Google Authenticator` 中的对称密钥是所有权因素（而不是移动电话）。每请求 TFA 可以进一步分为两种类型：
    *   a. 不变的 TFA，这里的 `ApiController` 总是需要 TFA 的具体行动方法。
    *   b. 按需 TFA，其中 `ApiController` 的特定动作方法需要基于请求或一些其他参数的按需 TFA。

## 用 ASP.NET Web API 实现一揽子 TFA

为了对 `ASP.NET Web API` 的所有 API 调用实现 TFA，我使用了 HTTP 基本身份验证方案中密码的知识因素和 X.509 客户端证书的所有权因素。这两个凭证都不会随时间而改变，客户端应用可以从最终用户那里获得一次凭证，并在合理的时间内使用相同的凭证进行后续的 API 调用。我选择将基本身份验证和客户端证书结合起来还有一个原因。他们都需要 HTTPS，因此是被选为 TFA 个体因素的良好候选人。

在第 9 章的[中，我介绍了](09.html)设置 HTTPS、生成并使用客户端 X.509 证书作为凭证所需的步骤。这里不重复这些步骤。我只展示了可以用来实现 TFA 逻辑的消息处理程序。该逻辑基本上是我们在第 9 章的[中看到的 X.509 客户端证书和第 8 章](09.html)的[中看到的基本认证的组合。](08.html)

为消息处理程序创建一个新类，并记住通过在 `App_Start` 文件夹下的 `WebApiConfig.cs` 中创建一个条目，将处理程序插入处理程序列表。清单 14-1 显示了 `TwoFactorAuthenticationHandler`，它是一个消息处理程序，可以插入到 `ASP.NET Web API` 管道中，对每个进来的请求执行 TFA。消息处理器首先使用在 `HttpRequestMessage` 的 `System.Net.Http` 名称空间中定义的 `GetClientCertificate` 扩展方法从请求中提取客户端证书。`X509Chain` 类用于通过构建链来验证证书。我忽略了撤销列表，但是在生产中，这一行必须被注释掉。我还确保客户机证书的颁发者是 `CN=WebApiCA`。

[***清单 14-1。***](#_list1) `TwoFactorAuthenticationHandler`

## 双因素认证处理程序

```cs
public class TwoFactorAuthenticationHandler : DelegatingHandler
{
    private const string SCHEME = "Basic";

    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request,
                                                                   CancellationToken cancellationToken)
    {
        X509Certificate2 cert = request.GetClientCertificate();

        if (cert != null)
        {
            X509Chain chain = new X509Chain();
            chain.ChainPolicy.RevocationMode =
                          X509RevocationMode.NoCheck; // Not production strength

            if (chain.Build(cert) && cert.Issuer.Equals("CN=WebApiCA"))
            {
                var headers = request.Headers;

                if (headers.Authorization != null && SCHEME.Equals(headers.Authorization.Scheme))
                {
                    Encoding encoding = Encoding.GetEncoding("iso-8859-1");

                    string credentials = encoding.GetString(
                                                    Convert.FromBase64String(
                                                        headers.Authorization.Parameter));
                    string[] parts = credentials.Split(':');
                    string userId = parts[0].Trim();
                    string password = parts[1].Trim();

                    string subjectName = cert.Subject.Substring(3); // ignoring CN=

                    // Perform the validation of user ID and password here
                    // For illustration purposes, the factor is considered valid,
                    // if user ID and password are the same

                    bool areTwoFactorsValid = !String.IsNullOrWhiteSpace(userId) &&
                                            userId.Equals(password) &&
                                                userId.Equals(subjectName);

                    if (areTwoFactorsValid)
                    {
                        var claims = new List<Claim>
                        {
                                new Claim(ClaimTypes.Name, userId)
                        };

                        var principal = new ClaimsPrincipal(new[] { new ClaimsIdentity(claims, "2FA") });
                        Thread.CurrentPrincipal = principal;

                        if (HttpContext.Current != null)
                            HttpContext.Current.User = principal;

                   }
                }
            }
        }

        var response = await base.SendAsync(request, cancellationToken);

        if (response.StatusCode == HttpStatusCode.Unauthorized)
        {
            response.Headers.WwwAuthenticate.Add(
                        new AuthenticationHeaderValue(SCHEME));
        }

        return response;
    }
}
```

对于知识因素，验证很简单。只需从授权请求头中提取用户 ID 和密码并验证它们。在前面的示例中，我检查了用户 ID 和密码是否相等，以确保知识因素被认为是可信的。在实际的生产系统中，这意味着根据成员资格存储(如数据库)来验证凭证。

如果这两个因素都有效，并且证书主题名称与授权头中的用户 id 相同，那么就建立了经过身份验证的身份。

为了测试前面的 TFA，我们不需要特殊的测试工具，因为我们是在 HTTP 规范中定义的机制范围内工作的。我们可以使用类似 `Internet Explorer` 的浏览器直接向 web API 发出请求，并执行 2FA 相关的代码。只要客户端证书已经安装并准备好使用，`Internet Explorer` 就知道如何发送客户端证书，如[第 9 章](09.html)所示。

当发送回 `401-未授权` 响应时，我们使用基本方案发送 `WWW-Authenticate` 报头。因此，`Internet Explorer` 知道它必须弹出一个窗口来收集用户的用户 ID 和密码，并在发出后续请求之前将它们打包到基本方案的 HTTP 授权头中。

## 谷歌认证器

要实现基于请求的 TFA，可以使用前面的 HTTP 基本身份验证和 X.509 客户端证书的组合。然而，我选择使用 `Google Authenticator` 实现基于请求的 TFA。`Google Authenticator` 是由 Google 开发的一个基于移动设备的应用，旨在作为一个软令牌来为 Google 服务的 TFA 的实现生成认证码。它会生成一个六位数字，除了用户名和密码之外，用户还必须提供该数字才能登录谷歌服务。六位数的有效期只有 30 秒。之后，会生成并显示一个新的数字。将这样一个时间敏感的凭证作为第二个因素来使用 ASP.NET Web API 为所有调用实现 TFA 是不可行的。令牌是按请求 TFA 的绝佳候选。因此，我选择使用基于令牌的机制来实现基于请求的 TFA。

我选择 `Google Authenticator` 作为令牌有两个主要原因:

1.  `Google Authenticator` 是一个软令牌。它可以安装在手机上，现在我们大多数人都拥有并随身携带手机。没有加密狗随身携带，移动电话充当令牌。`Google Authenticator` 在移动设备上生成认证码，而不依赖于任何外部因素，比如互联网连接。

2.  `Google Authenticator` 使用 `RFC 4226` 中规定的基于 HMAC 的一次性密码(`HOTP`)算法和 `RFC 6238` 中规定的基于时间的一次性密码(`TOTP`) 算法。谷歌认证器实现的算法不是专有的。如果您喜欢自己实现它们，而不依赖于 `Google Authenticator`，那么这样做很容易。

# Google Authenticator 与双因素认证

Google 为 iOS、BlackBerry 和 Android 提供了认证器实现。`Google Authenticator` 可以被任何应用用来实现双因素安全性，在传统的用户 ID 和密码身份验证之上，这是一种知识因素身份验证。

谷歌认证器在手机上运行，手机是你拥有的东西。通过在手机上运行 `Google Authenticator` 并输入它生成的代码，你就证明了所有权。正如我们将在下面的章节中看到的，你所证明的所有权不是你的手机的所有权，而是你和应用之间预先共享的秘密。秘方就是我们在[第九章](09.html)中考察过的预共享密钥(`PSK`)。`Google Authenticator` 可在 `Google Code` 的以下网址获得：`https://code.google.com/p/google-authenticator`。

## 从用户角度看 Google Authenticator 的工作原理

我将从一个名为 Alice 的终端用户的角度向您展示 `Google Authenticator` 如何融入 `TFA` 方案。Alice 使用托管在 `www.company.com`（我在这里使用的是一个虚构的名字，不要与使用这个名字的真实站点混淆）的客户端应用，该应用使用我们的 `ASP.NET Web API`。以下是 Alice 执行的步骤。

1.  Alice 向客户端应用 `www.company.com` 注册。用户配置文件是用用户 ID `alice.work@company.com` 和密码创建的，该密码用于爱丽丝使用客户端应用 `alice.work@company.com`，该密码用于爱丽丝使用客户端应用。

2.  作为注册过程的一部分，客户端应用生成一个密钥，比如 `wxbyy 3 dpezpk 3 esh`，并在屏幕上以密钥本身或图像形式的 `QR` 码向用户显示，Alice 可以扫描该图像，而不是手动输入密钥。

3.  客户端应用通过带外进程与 `ASP.NET Web API` 共享生成的密钥，通知 `Web API` 这个密钥是给用户 Alice 的。如果客户端应用是底层应用，其功能通过 `web API` 公开，则 `web API` 本身可以直接访问 Alice 的用户简档中的密钥，从而消除了对任何密钥共享过程的需要。

4.  Alice 将创建的帐户添加到运行在她手机上的 `Google Authenticator` 中。参见[图 14-1](#Fig1)了解截图。她提供帐户名称 `alice.work@company.com`，并手动输入上一步生成的密钥，选择密钥类型为基于时间。她点击保存按钮以保存帐户条目。

    ![9781430257820_Fig14-01.jpg](img/9781430257820_Fig14-01.jpg)

    [图 14-1。](#_Fig1)使用谷歌认证器添加账户

5.  虽然密钥是 `Google Authenticator` 最重要的方面，但帐户名称也很重要，因为它更容易记住，也更人性化。例如，Alice 在 `Google Authenticator` 中针对她的用户帐户 `alice.work@company.com` 注册了由客户端应用生成的加密代码。从那时起，她就不需要担心钥匙了。

6.  Alice 使用她从注册过程（第一步）中获得的凭证开始使用客户端应用。客户端应用不断调用 `ASP.NET Web API`，每次调用都传递一个基于知识的密码凭据。该密码可以与 Alice 在客户端应用中使用的密码相同，也可以不同。对我们来说，细节并不重要。

7.  Alice 来到客户端应用的一个屏幕，她需要在这里执行一个敏感的操作。客户端应用调用的相应 `web API` 调用需要一个额外的所有权凭证来进行身份验证，然后才能继续。`ASP.NET Web API` 会向客户端应用返回一个错误代码来表明这一点。

8.  客户端应用要求 Alice 输入 `Google Authenticator` 生成的代码。

9.  Alice 打开 `Google Authenticator` 并输入它在那一刻针对 `alice.work@company.com` 显示的六位数代码。虽然底层的所有权因素是 `PSK`，但 Alice 确实需要随身携带她的手机才能看到代码并将其输入到应用程序中。然而，这种 `TFA` 机制的用户友好之处在于，Alice 不再需要从某处检索神秘的密钥并输入它，而只需要输入一个相对较小、更简单的六位数代码 `838610`，如[图 14-2](#Fig2)所示。

    ![9781430257820_Fig14-02.jpg](img/9781430257820_Fig14-02.jpg)

    [图 14-2。](#_Fig2)谷歌认证码

10. 客户端应用立即将这段代码作为附加的所有权凭证发送给 `ASP.NET Web API`。

11. `ASP.NET Web API` 对这个新凭据进行身份验证，如果通过验证，就继续处理执行敏感操作的请求。

从你的角度来看，最后一步是最重要的一步。当前代码 `838610` 的有效期可能还有 10 秒，一个与该代码完全无关的新代码将出现在 `Google Authenticator` 中。30 秒后，将生成另一个新代码，以此类推。当客户端应用请求该代码时，Alice 立即在手机上的 `Google Authenticator` 应用中查找该代码，并将其输入到应用中，以完成需要额外凭据的交易。`ASP.NET Web API` 怎么可能知道这个快速变化的代码来验证爱丽丝是否正确地输入了代码呢？为了得到这个问题的答案，你需要打开 `Google Authenticator` 闪亮的引擎盖，看看里面发生了什么。

![image](img/sq.jpg) `注意`使用谷歌认证器并不意味着与之相关的数据，如你的账户用户 ID 或密钥，会通过谷歌服务器。在你和“你的”服务器之间传递的，不是谷歌服务器，只是那个六位数的代码。

## 在谷歌认证器的引擎盖下

谷歌认证器有两种工作模式：基于计数器和基于时间。它分别使用 `RFC 4226` 中规定的 `HOTP` 算法和 `RFC 6238` 中规定的 `TOTP` 算法来生成代码。在这一章中，我只使用基于时间的模式，因为它是最方便的。缺点是，从技术上来说，你手机中运行 `Google Authenticator` 的时间和运行 `ASP.NET Web API` 的服务器中的时间必须在合理的范围内同步。因为所有时间计算都基于 `UTC`，所以与用户所在的时区相比，您不需要担心服务器所在的时区，例如夏令时所在的时区。

`HOTP` 算法根据 `HMAC (SHA-1)` 生成一次性密码。`HMAC-SHA-1` 的输出是 160 位。对于任何人来说，将这些数据输入屏幕都是不实际的，不仅因为这是一项繁重的任务，而且因为手动输入这些数据非常容易出错。

`HOTP` 从这个散列中生成一个容易输入的数字，比如一个六位数，来代替长的加密值。如果 `C` 是一个计数器值（它只是一个数字）并且 `K` 是密钥，一个 `HOTP` 算法可以被表示为 `HOTP值= Truncate(HMAC-SHA-1(K，C)) mod 1000000`。一百万这个神奇的数字是 10 的 6 次方，其中 6 是我们希望在 `HOTP` 电码中出现的位数。

`TOTP` 建立在 `HOTP` 算法的基础上。`HOTP` 算法的输入是计数器值和密钥。假设计数器保持不变，则不管时间的流逝，为秘密生成的 `HOTP` 码保持不变。`TOTP` 引入了一个基于时间的移动因素。如果我们以某种方式从当前的日期和时间中导出一个数，并用它作为计数器来创建 `HOTP` 码，它将开始随时间不断变化。

当您开始考虑根据日期和时间导出一个数字时，根据前面的章节，应该立即想到的一件事是我们一直使用的机制以及表示到期的令牌，它计算自 1970 年 1 月 1 日午夜以来经过的秒数。

如果我们把这个数字代入，产生的 `HOTP` 每秒都会不同。这种形式不会很有用，因为它变化很快。如果我们生成与当前分钟的 00 秒相对应的数字，并让它在接下来的 30 秒内保持不变，它就变得可用了。即使是非常慢的用户也可以在这段时间内看到六位数字代码并将其输入到屏幕中。

假设当前时间是 08:37:00(小时:分钟:秒)。在精确的 00 秒时，我们计算从 `epoch` 开始经过的秒数，并将其插入 `HOTP` 以获得代码。这样计算出的代码在 8:37:29 之前一直有效。我们在 08:37:30 再次计算代码，该代码一直有效到 08:38:00，以此类推。换句话说，`TOTP` 代码每 30 秒刷新一次。

现在，我们已经对 `HOTP` 和 `TOTP` 有了一个简单的了解，让我们看看 Google Authenticator 如何生成六位数代码，以及 ASP.NET Web API 或任何相关服务如何在接收到与附加所有权凭证相同的代码时验证该代码。以下步骤展示了 Google Authenticator 如何生成代码。

1.  正如我们在上一节中看到的，Google Authenticator 最重要的输入是密钥。这是一个 80 位的密钥。用户以 `base32` 编码格式输入密钥。第一步是解码。我将在后面的章节中详细介绍这种 `base32` 编码。

2.  Google Authenticator 从运行它的手机上获取当前的日期和时间。它将时间向下舍入到当前分钟之前经过的 00 秒或 30 秒，并为该时间计算相应的 `UNIX` 时间。例如，如果当前时间是 08:00:07，它会将时间作为 08:00:00。如果时间是 08:00:31，则取时间为 08:00:30。

3.  Google Authenticator 使用 80 位密钥通过 `SHA-1` 算法创建 `UNIX` 时间的 `HMAC`。

4.  Google Authenticator 截断这样生成的散列，并做一个 mod 10 的 6 次方(一百万)。然后，它将 0 填充到这样生成的数字的左边，使其成为六位数字。那是 Google Authenticator 显示的代码。

当 ASP.NET Web API 收到这段代码时，它基本上重复这些步骤。因为它从用户 ID 和密码的第一个因素中知道了用户 ID，所以它可以获取相应的共享密钥并精确地执行前面的步骤。如果这样生成的代码与客户端应用发送的代码匹配，ASP.NET Web API 也会认为基于所有权的凭据是可信的。

![image](img/sq.jpg) **注**所有权因子是 80 位密钥。当然，你可以在多部手机上注册同一个账号和组合键。它仍然会工作，因为秘制酱是关键而不是手机。Google Authenticator 做了两件事来使密钥对人友好。首先，它将密钥存储在用户携带的手机上，其次，它使用 `TOTP` 算法将大的加密密钥简化为六位数字代码，当应用请求时，可以很容易地从手机上读取并输入到任何应用中。

[清单 14-2](#list2) 显示了 Google Authenticator 用来生成六位数代码的伪代码。

[清单 14-2。](#_list2) 谷歌验证码生成

```cs
function GenerateCode(string secret) // secret coming in is base32 encoded string
     key = base32decode(secret)
     message = current Unix time ÷ 30
     hash = HMAC-SHA1(key, message)
     offset = last nibble of hash
     truncatedHash = hash[offset..offset+4]  //4 bytes starting at the offset
     Set the first bit of truncatedHash to zero  //remove the most significant bit
     code = truncatedHash mod 1000000
     pad code with 0 until length of code is 6
     return code
```

## Base32 编解码

在我们开始用 C# 实现清单 14-2 中的伪代码之前，我们必须了解 `base32` 编码以及它是如何被 Google 使用的。`Base32` 编码是 RFC 4648“Base16、Base32 和 Base64 数据编码”中描述的编码方案之一 Base 32 编码使用一组有限的符号，便于人们使用。选择 `base32` 的字母表是为了避免相似的符号。例如，不包括数字 1、8 和 0，因为它们可能与字母 I、B 和 o 混淆。因此，它基本上使用从 A 到 Z 的 26 个英文字母和数字 2 到 7。[表 14-1](#Tab1) 显示了 `base32` 的 32 个字母。

[表 14-1](#_Tab1) 。Base32 字母表

![image](img/Table14-1.jpg)

Google Authenticator 使用 `base32` 编码来帮助用户在注册过程中手动输入密钥。用户可以输入键的单个字符而不会有任何混淆，例如当他们必须输入 I 时输入 1，或者当他们必须输入 O 时输入 0，等等。

Google 使用一个 80 位的密钥，因此产生的 `base32` 编码的字符串有 16 个字符长:5 位被分组并映射到一个字母表。客户端应用必须生成 80 位密钥，并在与用户共享之前对其进行 `base32` 编码，以便添加到 Google Authenticator 中。但是，没有转换。`ToBase32` 或 `Convert.FromBase32` 函数在。NET 框架。所以我们必须写它，但是它很容易。

要生成一个随机的 10 字节(80 位)，使用`RNGCryptoServiceProvider`，就像我们在本书其他章节中一直使用的那样。见清单 14-3 。

[清单 14-3。](#_list3) 密钥生成和 Base32 编码

```cs
byte[] key = new byte[10]; // 80 bits

using (var rngProvider = new RNGCryptoServiceProvider())
{
        rngProvider.GetBytes(key);
}
```

以下步骤展示了如何对我们在清单 14-3 中生成的字节数组进行 `base32` 编码。

1.  从字节数组中取出一个单独的字节，并将其转换为位形式。

2.  通过用前导 0 位填充，确保有 8 位。

3.  对字节数组中的其他字节执行前两步。现在你有 80 位。

4.  将它们分成 16 组，每组 5 位。十进制中 5 位能代表的最大数是 11111，也就是 31。因此，这种编码是 `base32`。

5.  参考[表 14-1](#Tab1) 获得这 16 组中每一组对应的 `base32` 字母表。现在您得到了 16 个字符串，这是我们生成的 10 个字节(或 80 位)的 `base32` 编码表示。

[图 14-3](#Fig3) 展示了一个示例字节数组`byte[] { 72, 101, 108, 108, 111, 33, 222, 173, 190, 239 }`的 `base32` 编码过程。

![9781430257820_Fig14-03.jpg](img/9781430257820_Fig14-03.jpg)

[图 14-3。](#_Fig3) Base32 编码

我们将在`byte[]`上编写一个扩展方法来实现 `base32` 编码逻辑。见清单 14-4 。

[清单 14-4。](#_list4)to base 32 字符串扩展方法

```markdown
## 在控制台应用中实现 TOTP 算法

我们现在将在用 C# 编写的控制台应用中实现 Google Authenticator 使用的 HOTP 和 TOTP 算法。秘密是 80 位，产生的 HOTP 码是 6 位数字。清单 14-6 显示了生成 HOTP 的代码。虽然我在这一章中使用了 TOTP，但我在这里向你们展示了 HOTP，因为 TOTP 在内部使用了 HOTP，正如你们将在这一节中看到的。以下是生成 HOTP 的步骤。

1.  HOTP 生成函数的两个输入是秘密和计数器。秘密是一个 base32 编码的字符串。计数器只是一个数字。

2.  使用`BitConverter`获取计数器对应的字节。这里有一个小问题，Windows 在存储字节时使用 little endian 约定，我们需要通过调用`Reverse method t`来反转字节数组，以我们想要的方式获得它。

3.  解码 base32 编码的秘密。为此，使用扩展方法，我们在[清单 14-5](#list5) 中看到过。

4.  使用 base32 解码的秘密作为密钥，创建步骤 2 中的字节数组的 HMAC SHA-1。

5.  截断哈希。为此，我使用直接取自 RFC 4226 第 5.4 节示例的逻辑。截断的散列模数 10 的 6 次方(一百万)是 HOTP。

6.  最后一步，确保代码是六位数字，以零为前缀，并以字符串形式返回。

[***清单 14-6。***](#_list6) HOTP 发电机

```cs
public static string GetHotp(string base32EncodedSecret, long counter)
{
    byte[] message = BitConverter.GetBytes(counter)
                                .Reverse().ToArray(); // Assuming Intel machine (little endian)

    byte[] secret = base32EncodedSecret.ToByteArray();

    HMACSHA1 hmac = new HMACSHA1(secret, true);

    byte[] hash = hmac.ComputeHash(message);

    int offset = hash[hash.Length - 1] & 0xf;
    int truncatedHash = ((hash[offset] & 0x7f) << 24) |
                                        ((hash[offset + 1] & 0xff) << 16) |
                                            ((hash[offset + 2] & 0xff) << 8) |
                                                (hash[offset + 3] & 0xff);

    int hotp = truncatedHash % 1000000; // 6-digit code and hence 10 power 6, that is a million

    return hotp.ToString().PadLeft(6, '0');
}
```

现在，让我们转到解码部分。正如您在[清单 14-2](#list2) 中看到的，Google Authenticator 首先解码向它注册的 base32 编码的字符串，并使用它来生成代码。类似地，如果我们的 ASP.NET Web API 必须生成 TOTP 代码，我们必须对这个秘密进行 base32 解码。

解码只是编码的逆过程。我们取第一个字符并从地图中获取值。所以，如果是 J，我们取 9，写出 9 的位表示，就是 1001。然后，我们通过在它前面加一个零来确保它至少有 5 位宽。现在我们有了 01001。我们对每隔一个字符都这样做，并连接所有的位。然后，我们将这个巨大的串联位串按 8 位(一个字节)分组，这样我们就得到一个字节数组，这就是共享密钥。因为 Google 生成的密钥是 16 个字符宽，我们将得到 80 位，因此最终得到一个`byte[10]`。

图 14-4 展示了 JBSWY3DPEHPK3PXP 的一个 base32 编码的字符串如何被解码回一个字节数组。

![9781430257820_Fig14-04.jpg](img/9781430257820_Fig14-04.jpg)

[图 14-4。](#_Fig4) Base32 解码

![image](img/sq.jpg) `注意`你在[清单 14-4](#list4) 中看到的编码逻辑和你即将在[清单 14-5](#list5) 中看到的解码逻辑是为 Google Authenticator 量身定制的。谷歌使用 80 位密钥，精确地分为 16 组，每组 5 位。我们的逻辑不能处理任何其他长度。

清单 14-5 显示了 base32 解码的 C# 代码，完全按照刚才列出的步骤。这可能不是最有效的实现，但是为了便于理解，代码完全模仿了前面的步骤。

[***清单 14-5。***](#_list5) Base32 解码

```cs
public static byte[] ToByteArray(this string secret)
{
    var bits = secret.ToUpper().ToCharArray().Select(c =>
                                                Convert.ToString(alphabet.IndexOf(c), 2)
                                                    .PadLeft(5, '0'))
                                                        .Aggregate((a, b) => a + b);

    return Enumerable.Range(0, bits.Length / 8)
                                .Select(i => Convert.ToByte(bits.Substring(i * 8, 8), 2))
                                    .ToArray();
}
```

`Convert.ToString(int, 2)`给出字符串表示中相应的位。所以，`Convert.ToString(9, 2)`是 1001。`PadLeft`添加前缀，LINQ 聚合运算符只是将填充的位串连接成一个巨大的字符串。下一行代码将这个巨大的比特串分成 8 个比特的块，然后`Convert.ToByte(string, 2)`将这些比特串转换成一个字节。因此，`Convert.ToByte("01001000", 2)`返回一个值为 72 的字节。

```cs
public static class StringHelper
{
        private static string alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567";

        public static string ToBase32String(this byte[] secret)
        {
            var bits = secret.Select(b => Convert.ToString(b, 2)
                                             .PadLeft(8, '0'))
                                             .Aggregate((a, b) => a + b);

            return Enumerable.Range(0, bits.Length / 5)
                            .Select(i => alphabet.Substring(
                                                    Convert.ToInt32(
                                                        bits.Substring(i * 5, 5), 2), 1))
                                .Aggregate((a, b) => a + b);
        }
}
```
```

我们现在在 HOTP 实现的基础上实现 TOTP 算法。清单 14-7 显示了代码。TOTP 生成器使用 HOTP 生成器来生成代码。这里没有计数器参数，因为它是从当前日期和时间推导出来的。自 UTC 1970 年 1 月 1 日午夜以来经过的秒数除以 30，并向下舍入到最接近的整数。这个数字被用作 HOTP 逻辑的输入，结果代码作为 TOTP 返回。

## 清单 14-7。TOTP 发电机

```cs
public static string GetTotp(string base32EncodedSecret)
{
    DateTime epochStart = new DateTime(1970, 01, 01, 0, 0, 0, 0, DateTimeKind.Utc);

    long counter = (long)Math.Floor((DateTime.UtcNow - epochStart).TotalSeconds / 30);

    return GetHotp(base32EncodedSecret, counter);
}
```

最后，清单 14-8 显示了控制台应用的 `Main` 方法的代码，它使用我们的 TOTP 生成器来生成代码。我每三秒钟打印一次 TOTP 电码。

## 清单 14-8。测试程序

```cs
static void Main(string[] args)
{
    string secret = "JBSWY3DPEHPK3PXP";

    while (true)
    {
        Console.WriteLine("{0} {1}", DateTime.Now, GetTotp(secret));
        Thread.Sleep(1000 * 3);
    }
}
```

控制台应用的输出如图 14-5 所示。正如你所看到的，生成的 TOTP 码在 30 秒内有效。当它是分钟的 0 秒或 30 秒时，会生成一个新代码。

![9781430257820_Fig14-05.jpg](img/9781430257820_Fig14-05.jpg)

图 14-5。输出

在这一点上，我们的逻辑符合 Google Authenticator。如果你有一部运行 iOS、BlackBerry 或 Android 的手机，你可以获得 Google Authenticator 应用，并使用一些 mail ID 和 `JBSWY3DPEHPK3PXP` 的密钥添加一个帐户。

一旦使用这个密钥添加了一个帐户，Google Authenticator 为该帐户和我们的小控制台应用生成的代码在任何给定的时刻都将完全相同。当 Google Authenticator 在秒变到 0 或 30 时显示一个新代码，我们的控制台应用也将打印相同的代码，就像变魔术一样！

你现在看到的是使用 Google Authenticator 的双因素安全背后的基本思想。在任何时间点，任何实现 TOTP 算法的应用和 Google Authenticator 应用将显示相同的 TOTP 代码，只要在 Google Authenticator 和该应用中使用相同的密钥。

如果你没有兼容的手机，有几个第三方实现可用，包括一个 Windows Phone。如果你根本不想使用任何手机进行测试，Github 中甚至有一个基于 HTML 5 的实现。如果你有谷歌 Chrome 浏览器，同样的 HTML 5 实现可以在 Chrome 网上商店作为一个插件 GAuth Authenticator 获得。

参见图 14-6 中显示 TOTP 代码的 Chrome 插件截图。因为我对 `alice@google.com` 的使用了这个附加程序使用的相同秘密，所以在任何给定的时间点，附加程序和控制台应用生成的代码都是完全相同的。

![9781430257820_Fig14-06.jpg](img/9781430257820_Fig14-06.jpg)

图 14-6。谷歌 Chrome 高斯认证器附加组件

现在，我们已经测试了我们的 TOTP 生成逻辑，我们对它生成的代码与 Google Authenticator 完全相同感到满意，让我们继续用 ASP.NET Web API 实现 TFA。

## 实现恒定的每请求 TFA

现在，我将向您展示如何使用 ASP.NET Web API，使用由 Google Authenticator 生成的 TOTP 代码来实现我称之为“按请求持续 TFA”的功能。ASP.NET Web API 通常基于一个因素进行身份验证，即在 HTTP 身份验证标头基本方案中发送的密码的知识因素。对于一些重要的 API 调用，ASP.NET Web API 将安全性提升到双因素安全性，并要求 TOTP 代码作为附加的所有权因素来成功地验证和服务请求。

在 `TransfersController` 类中处理 HTTP POST 的动作方法是我们试图使用 TFA 来保护的。因为我们需要有选择地保护动作方法，所以我选择子类化 `Authorize` 过滤器来实现 TFA。此筛选器希望客户端应用在名为 `X-TOTP` 的自定义 HTTP 请求标头中发送 TOTP 代码。所有 API 调用都需要密码的知识因素。因此，相应的认证逻辑将在消息处理器中实现。下面是为 `TransfersController` 类的 HTTP POST 操作方法实现恒定的每请求 TFA 的步骤。

1.  打开 Visual Studio 2012，使用 Web API 模板创建一个新的 ASP.NET MVC 4 Web 应用，并将其命名为 `GoogleAuthWebApi`。

2.  创建一个名为 `Infrastructure` 的文件夹。

3.  创建一个新的消息处理程序类，如清单 14-9 所示。这与我们在第 8 章实现基本身份验证时看到的消息处理程序相同。

    ## 清单 14-9。基本认证委托处理程序

### 4. 添加消息处理程序

通过在 `WebApiConfig.cs` 中的 `App_Start` 文件夹下创建一个条目，将消息处理程序添加到消息处理程序列表中：`config.MessageHandlers.Add(new BasicAuthenticationHandler());`

### 5. 添加扩展方法

为 `HttpRequestMessage` 类添加一个扩展方法，如 [清单 14-10](#_list10) 所示。在 `Helpers` 文件夹中创建一个名为 `RequestHelper` 的新静态类。请在创建类之前先创建文件夹。逻辑很简单。如果 `X-TOTP` 头中存在 TOTP 码，该方法会检索它。然后，它调用 `Totp` 类上的静态方法 `GetPastCurrentFutureOtp`，该方法返回三个 TOTP 码，分别对应于过去 30 秒区块、当前 TOTP 和下一个 30 秒区块对应的 TOTP。例如，假设运行此代码的时间是上午 08:35:07。列表中返回的三个 TOTP 码将分别如下：

*   a. 对应于上午 08:34:30 至上午 08:34:59 时间段的 TOTP 代码（过去）。
*   b. 对应于 08:35:00AM–08:35:29AM（当前）时间段的 TOTP 代码。
*   c. 对应于 08:35:30AM–08:35:59AM（未来）时间段的 TOTP 代码。

[清单 14-10。](#_list10) TOTP 码验证

```cs
public static class RequestHelper
{
    public static bool HasValidTotp(this HttpRequestMessage request, string key)
    {
        if (request.Headers.Contains("X-TOTP"))
        {
            string totp = request.Headers.GetValues("X-TOTP").First();

            // We check against the past, current, and future TOTP
            if (Totp.GetPastCurrentFutureOtp(key).Any(p => p.Equals(totp)))
                return true;
        }

        return false;

    }
}
```

### 6. TOTP 验证逻辑

如果传入的 TOTP 与三者之一匹配，则认为身份验证成功。稍微复杂一点的原因是为了适应运行这段代码的服务器和手机时钟之间的时钟偏差，用户输入的 TOTP 是在手机上由 Google Authenticator 生成的。通过看过去和未来，我们对用户有点放心了。他们确实需要一点时间来输入密码。如果他们在到期前几秒钟输入代码，当请求到达 ASP.NET Web API 时，我们很可能是下一个 TOTP。如果我们拒绝用户输入，用户很可能不会意识到发生了什么，除非用户了解 TOTP 如何工作、网络延迟等等。对于一个典型的最终用户来说，这只是一个糟糕的系统。所以我们尽量通融一点。

### 7. 创建 Totp 类

在 `Infrastructure` 文件夹中，创建另一个名为 `Totp` 的类。[清单 14-11](#list11) 显示了 `Totp` 类。清单中仅显示了 `GetPastCurrentFutureOtp` 的新方法。请从 [清单 14-6](#list6) 复制并粘贴 `GetHotp` 方法。

## 清单 14-11。`Totp` 类

```cs
public class Totp
{
    public static IList<string> GetPastCurrentFutureOtp(string base32EncodedSecret)
    {
        DateTime epochStart = new DateTime(1970, 01, 01, 0, 0, 0, 0, DateTimeKind.Utc);

        long counter = (long)Math.Floor((DateTime.UtcNow - epochStart).TotalSeconds / 30);

        var otps = new List<string>();
        otps.Add(GetHotp(base32EncodedSecret, counter - 1)); // previous OTP
        otps.Add(GetHotp(base32EncodedSecret, counter)); // current OTP
        otps.Add(GetHotp(base32EncodedSecret, counter + 1)); // next OTP

        return otps;
    }

    private static string GetHotp(string base32EncodedSecret, long counter)
    {
        // Same logic we saw in Listing 14-6
    }
}
```

8.  用我们在清单 14-4 和清单 14-5 中看到的两个扩展方法 `ToByteArray` 和 `ToBase32String` 复制并粘贴包含静态类 `StringHelper` 的 `StringHelper.cs` 文件。

9.  在 `Infrastructure` 文件夹中创建 `TwoFactorAttribute` 类，通过扩展 `System.Web.Http.AuthorizeAttribute`，如清单 14-12 所示。此过滤器基于一个假设：在管道中更早运行的委托处理程序将基于密码的知识因子建立已验证的身份。

    *   a. 覆盖 `IsAuthorized` 方法，从 `Thread.CurrentPrincipal` 中提取用户名，这是由消息处理程序建立的。
    *   b. 获取该用户的密钥。清单 14-12 中没有实现这个步骤。我只是用硬编码的钥匙。
    *   c. 使用扩展方法 `HasValidTotp`，验证传入的 TOTP，如果传入的 TOTP 有效，则返回 `true`。否则，返回 `false`。
    *   d. 在这里返回 `false` 将导致响应状态代码 401–未授权。连同 401 一起，发回一个原因短语，说明重写 `HandleUnauthorizedRequest` 方法需要 TOTP。

## 清单 14-12。双因素属性

```cs
public class TwoFactorAttribute : AuthorizeAttribute
{
    protected override bool IsAuthorized(HttpActionContext context)
    {
        IIdentity identity = Thread.CurrentPrincipal.Identity;
        if (identity.IsAuthenticated && !String.IsNullOrWhiteSpace(identity.Name))
        {
            // TODO - Using a hard-coded key for illustration
            // Get the key corresponding to identity. Name from the membership store
            string key = "JBSWY3DPEHPK3PXP";

            if (context.Request.HasValidTotp(key))
            {
                return true;
            }
        }

        return false;
    }

    protected override void HandleUnauthorizedRequest(HttpActionContext actionContext)
    {
        actionContext.Response = new HttpResponseMessage(HttpStatusCode.Unauthorized)
                                        {
                                            ReasonPhrase = "TOTP code required"
                                        };
    }
}
```

10. 创建一个新的 Web API 控制器，名称为 `TransfersController`，如清单 14-13 所示。在 `Post` 动作方法上应用 `TwoFactor` 过滤器。该动作过滤器确保请求包含一个带有有效 TOTP 的 `X-TOTP` 头。如果没有，则返回 401 – 未授权状态代码。使用此过滤器可以实现的粒度是动作方法级别，这正是我们实现按请求 TFA 所需要的。

## 清单 14-13。传送控制器 API 控制器

```cs
[TwoFactor]
public HttpResponseMessage Post(AccountTransfer transfer)
{
        // Transfer logic goes here
}
public class AccountTransfer
{
        public decimal Amount { get; set; }
}
```

这就完成了我们的按需 TFA 实现。我使用了一个资金转移的例子，因为我将在下一节讨论随需应变 TFA 时使用同一个例子。然而，对于这种恒定的每请求 TFA 场景，一个更好的例子是用户添加一个收款人，该收款人始终需要更高的安全性，而不管输入或任何其他参数。如果您转账的金额很小，您将不会想要伸手到您的手机来完成转账。用例的双因素安全性成为一个棘手的问题。如果你转的金额更大，确实有意义。在下一节中，我们将看到如何修改我们的方法来满足这种随需应变的 TFA 需求。

### 实现按需逐请求 TFA

使用基于 Google Authenticator 的 TOTP 代码的基本思想保持不变，根据正在处理的数据按需实现双因素安全性。我们仍然将第一个因素作为用户 ID 和密码，并使用在消息处理程序中完成的基本身份验证。这一部分保持不变。我们不使用动作过滤器，而是使用另一个消息处理程序。以下是步骤。

1.  随着我们沿着拥有两个处理器的路径前进，您需要意识到验证 TOTP 的处理器必须仅在基本身份验证处理器之后运行。这非常容易实现：我们注册配置的顺序决定了调用顺序。除了 `BasicAuthenticationHandler` 之外，我们还有一个 `TotpHandler`。这两个处理器必须在 `App_Start` 文件夹中的 `WebApiConfig` 中注册，如[清单 14-14](#list14) 所示。

    [清单 14-14。](#_list14) 处理器注册

    ```cs
    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );

            config.MessageHandlers.Add(new BasicAuthenticationHandler());

            // Must be after BasicAuthenticationHandler
            config.MessageHandlers.Add(new TotpHandler());
       }
    }
    ```

2.  在上一节使用的项目的 `Infrastructure` 文件夹中添加一个新的消息处理器。将其命名为 `TotpHandler`，并复制粘贴[清单 14-15](#list15) 中所示的代码。此处理器适用于所有请求。但是，如果 `X-TOTP` 头部不存在，它将不执行任何操作。如果存在，它将通过调用 `HasValidTotp` 方法，按照我们在上一节中执行验证的方式精确验证 TOTP。如果 TOTP 有效，则向由 `BasicAuthenticationHandler` 建立的基于声明的身份添加一个新的自定义声明，类型为 `http://badri/claims/totp`，值为 `true`。

    [清单 14-15。](#_list15) TotpHandler

    ```cs
    public class TotpHandler : DelegatingHandler
    {
        protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request,
                                                                    CancellationToken cancellationToken)
        {
            var headers = request.Headers;

            IIdentity identity = Thread.CurrentPrincipal.Identity;
            if (request.Headers.Contains("X-TOTP") &&
                             identity.IsAuthenticated &&
                                      !String.IsNullOrWhiteSpace(identity.Name))
            {
                // TODO - Using a hard-coded key for illustration
                // Get the key corresponding to identity.Name from the membership store
                string key = "JBSWY3DPEHPK3PXP";

                if (request.HasValidTotp(key))
                {
                    ClaimsIdentity claimsIdentity = identity as ClaimsIdentity;

                    if (identity != null)
                        claimsIdentity.AddClaim(new Claim(" http://badri/claims/totp ", "true"));
                }
            }

            return await base.SendAsync(request, cancellationToken);
        }
    }
    ```

3.  有了这个机制，整个事情现在就变成了在 ASP.NET Web API 中实现基于声明的授权，这是我们在[第 5 章](05.html)中所做的。我们将子类化 `ClaimsAuthorizationManager` 并在那里实现我们的声明检查逻辑。子类实现请参见[清单 14-16](#list16)。`ClaimsAuthorizationManager` 子类查找类型为 `http://badri/claims/TransferValue` 的资源声明。只有当值超过 50,000 时，它才会检查由 `TotpHandler` 添加的用户声明，即类型为 `http://badri/claims/totp` 且值可解析为布尔值 `true` 的声明。对于小额转账，不进行任何检查。

    [清单 14-16。](#list16) `ClaimsAuthorizationManager` 子类

```markdown
## 4. 实现授权检查

```cs
public class AuthorizationManager : ClaimsAuthorizationManager
{
    public override bool CheckAccess(AuthorizationContext context)
    {
        var resource = context.Resource;
        var action = context.Action;

        string resourceName = resource.First(c => c.Type == ClaimTypes.Name).Value;
        string actionName = action.First(c => c.Type == ClaimTypes.Name).Value;

        if (resourceName == "Transfer" && actionName == "Post")
        {
            ClaimsIdentity identity = (context.Principal.Identity as ClaimsIdentity);
            if (!identity.IsAuthenticated)
                return false;

            var claims = identity.Claims;

            string claimValue = resource
                                  .First(c =>
                                  c.Type == "http://badri/claims/TransferValue")
                                  .Value;
           decimal trasferValue = Decimal.Parse(claimValue);
            if (transferValue > 50000M)
            {
                if (claims.Any(c => c.Type == " http://badri/claims/totp " && Boolean.Parse(c.Value)))
                    return true;
            }
            else
                return true;
        }

        return false;
    }
}
```

With this, the action method in `ApiController` must call `CheckAccess()` passing in the resource claim, which is the transfer amount. The `AccountTransfer` class is very simple and has one property of `Amount` for the web API to bind the incoming value. Based on the return value of the method `CheckAccess`, transfer processing is continued or dropped. The action method is shown in [清单 14-17](#list17).

### 清单 14-17。动作方法

```cs
public HttpResponseMessage Post(AccountTransfer transfer)
{
    // Based on ID, retrieve employee details and create the list of resource claims
    var transferClaims = new List<Claim>()
    {
        new Claim(" http://badri/claims/TransferValue ", transfer.Amount.ToString())
    };

    if (User.CheckAccess("Transfer", "Post", transferClaims))
    {
        //repository.MakeTransfer(transfer);
        return new HttpResponseMessage(HttpStatusCode.OK);
    }
    else
        return new HttpResponseMessage(HttpStatusCode.Unauthorized)
        {
                ReasonPhrase = "TOTP code required" };
        }
}
```

## 5. 将我们的自定义实现`ClaimsAuthorizationManager`插入到索赔处理管道中，以及`IPrincipal`接口上`CheckAccess`方法的扩展方法都在[第五章](05.html)中有所涉及。我在这里不重复这个过程。通过这种实现方式，转账可以在正常的安全级别下进行，通常金额较小。双因素安全只对较大的金额起作用，并且除了已经认证的知识因素之外，所有权因素也被认证。从最终用户的角度来看，要进行大额转账，他们必须拿出手机，将 Google Authenticator 显示的代码输入到使用我们 web API 的应用中。当 API 被调用时，应用会将代码转发回我们的 API。这对最终用户来说是一件好事。对于大额转账，有一个额外的保护级别，只有在需要时才起作用，不会打扰他们。

为了测试随需应变的 TFA，这里有一个简单的 JQuery 支持的 UI(见[清单 14-18](#list18) )。将以下代码复制并粘贴到`/Home/Index`视图中。

### 清单 14-18。指标视图
```

# 通过手机实现双重安全保护

```cs
@section scripts{
    <script type="text/javascript">
        $(document).ready(function () {
            $('#transfer').click(function () {
                $('#result').empty();

                // Basic authorization hard-coded for jqhuman:jqhuman
                $.ajax({
                    type: "POST",
                    headers: {
                        "X-TOTP": $("#otp").val(),
                        "Authorization": "Basic anFodW1hbjpqcWh1bWFu"
                    },
                    url: " http://localhost:19927/api/transfers ",
                    data: { "Amount": "50001" },
                    success: function (data) {
                        $('#result').html("Transfer successful");
                    },
                    error: function (error) {
                        alert(error);
                        $('#result').val("Transfer failed " + error);
                    }
                });
            });
        });
    </script>
}
<h2>Transfer amount exceeds $50,000\. Enter the code from Google Authenticator</h2>
<div>
    <div>
        <input type="text" id="otp" />
        <input id="transfer" type="button" value="Transfer" />
    </div>
    <div id="result"/>
</div>
```

在这一章中，我介绍了通过使用 `Google Authenticator` 生成的 `TOTP` 码实现的 `TFA`。所有权因素不是运行 `Google Authenticator` 的移动电话，而是由客户端应用生成并与 web API 和 `Google Authenticator` 共享的密钥。因为用户很难输入又长又难懂的 `PSK`，所以 `TOTP` 算法生成一个与 `PSK` 相对应的六位数代码，这对于用户来说更容易输入。`Google Authenticator` 只是一种便捷的方法，可以查看 `TOTP` 算法产生的六位数代码，用于 `PSK` 和与该时间点对应的 30 秒间隔。

需要注意的重要一点是，`Google Authenticator` 并不绑定到特定的手机。您可以在任何受支持的手机上安装 `Google Authenticator`，并使用共享密钥添加帐户。它将开始生成正确的 `TOTP`。因此，手机不是所有权因素。

然而，使用移动电话作为第二所有权因素来实现双因素安全性是可能的。例如，如果 web API 可以生成一个小代码，并以 `SMS` 消息的形式发送到手机号码，它就可以期望输入这个号码来完成交易。这是一种双因素安全性，移动电话充当所有权因素。

在注册时，用户将她的手机号码输入到应用中。通常，支持注册功能的应用从用户处收集电话号码，并通过 `SMS` 向移动电话发送一次性 `PIN` 或密码(`OTP`)来立即验证用户是否拥有具有该号码的电话。用户必须输入 `OTP` 来完成注册。通过输入系统已经发送的 `OTP`，用户向系统证明她确实是移动电话的所有者。

将来，对于任何需要提高安全性的交易，web API 可以简单地生成一个新的 `OTP`，并将其发送到已经注册的电话号码。如果用户通过发送移动电话中接收到的 `OTP` 来重试交易，并且该 `OTP` 与 web API 存储在系统中的 `OTP` 相匹配，则交易继续。

在这种方法中，不使用 `TOTP`。web API 生成一个代码，通常是一个 4 到 6 位数的较小的代码，并在 `SMS` 中发送。在发送之前，代码会针对用户存储在持久性存储中，以便进行比较。存储的代码将由于一次或多次不正确的尝试或时间的流逝而失效。

因此，这种基于 `SMS` 的方法在两个主要方面不同于 `Google Authenticator` 方法：(1)没有基于时间的逻辑，生成的代码可以是任何随机代码，以及(2)当代码在请求中返回时，生成的代码必须持久化，以便随后进行验证。但是对于这两个基本差异，其余的逻辑可以保持不变。

从 web API 的角度来看，所需的附加功能是发送 `SMS` 消息。当然，有一些提供商可以为应用提供 `SMS` 功能，但需要付费。从技术角度来看，`SMS` 功能可以作为 `REST API` 供我们的 `ASP.NET Web API` 使用和发送 `SMS`。

与通过 `Google Authenticator` 实现的基于 `HOTP` 的方法相比，基于移动电话的双因素安全性有利有弊。与 `Google Authenticator` 不同，用户必须等待短信中的代码到达。然而，这种方法的优点是不需要像 `Google Authenticator` 这样的额外应用，并且 `SMS` 可以发送到任何手机，而不仅仅是能够运行 `Google Authenticator` 的智能手机。

谷歌认证器不与手机绑定。用户不必注册电话号码。从隐私的角度来说是一件很棒的事情。一个重视隐私的普通用户不会愿意分享他的手机号码。在基于移动电话/`SMS` 的方法的情况下，常见的链接是移动号码本身，而对于 `Google Authenticator` 方法，它只是一个 80 位随机生成的密钥。

## 摘要

系统确认用户确实是用户所声称的那个人的过程称为身份验证。有三种类型的凭证可以用来对用户进行身份验证：知识因素（用户知道什么）、所有权因素（用户拥有什么）和继承因素（用户是什么）。当您的身份验证机制利用了其中两个因素的组合时，它被称为双因素身份验证。

`RESTful` 服务是无状态的。在典型的基于 UI 的应用中，认证只在用户开始使用应用时发生一次，与此不同，认证通常发生在 `RESTful` 服务的每个服务调用中。在 `ASP.NET Web API` 支持的 `RESTful` 服务的情况下，使用随时间不断变化的凭证（如 `RSA SecurID` 等令牌生成的代码）来实现 `TFA` 是不现实的。尽管在基于 UI 的应用中，用户在登录时参考令牌并输入生成的代码是可行的，但是同一用户在每次调用 web API 时都输入令牌生成的代码是不现实的。因此，对于所有 API 调用，您将无法使用时间敏感的凭据来实现 `ASP.NET Web API` 的 `TFA`。您可以只使用不随时间变化的凭证来为所有呼叫实现 `TFA`。

但是，可以利用令牌生成的身份验证代码来为一些选择性的重要呼叫实现双因素安全性。通常，应用使用一个因素，比如一个知识因素，比如密码，来认证服务调用。当用户请求执行敏感操作时，web API 将安全需求提升到双因素安全，并要求令牌生成的身份验证代码作为所有权因素，以及用户 ID 和密码的基本知识因素。考虑到前面提到的与用 `ASP.NET Web API` 实现 `TFA` 相关的几点，我将我在本章中涉及的 `TFA` 技术分为以下两类。

1.  所有 `ASP.NET` 的 Web API 调用都需要 `TFA`。不随时间变化的凭证对于实施这种类型的 `TFA` 是至关重要的。通过结合我在前面关于基于知识的安全性和基于所有权的安全性的章节中介绍的身份验证因素——分别使用 `HTTP` 基本身份验证和 `X.509` 客户端证书的密码——我演示了这种类型的 `TFA` 的实现。

2.  **每请求 TFA:** `ASP.NET Web API` 通常基于一个因素进行认证，即密码的知识因素。对于一些重要的 API 调用，`ASP.NET Web API` 将安全性提升到 `TFA`，并要求一个额外的所有权因素来成功地验证和服务请求。我使用了一个名为 `Google Authenticator` 的应用来实现这种类型的 `TFA`。`Google Authenticator` 是一个基于移动设备的应用，设计为一个软件令牌，使用 `HOTP` 和 `TOTP` 算法为 `TFA` 生成认证码。在这种类型的 `TFA` 中，在应用注册时输入到 `Google Authenticator` 中的对称密钥是所有权因素（而不是移动电话）。每请求 `TFA` 可以进一步分为两种类型:
    *   a.不变的 `TFA`，其中一个具体的行动方法总是需要 `TFA`。

*   b.按需 TFA，其中特定的操作方法需要基于请求或一些其他参数的按需 TFA。

在本章的最后，我们简要介绍了如何使用手机实现双重安全，手机提供一次性 PIN 或通过替代方式(即 SMS)传输的密码。