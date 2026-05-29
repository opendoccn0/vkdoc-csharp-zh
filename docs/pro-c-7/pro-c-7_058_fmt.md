# 理解 WCF 绑定

一旦你在服务库中定义并实现了一个协定（或一组协定），下一个逻辑步骤就是为 WCF 服务本身构建一个宿主代理。如前所述，你有多种可能的宿主可供选择，所有这些宿主都必须指定远程调用方用于访问服务类型功能的绑定。

WCF 提供了许多绑定选择，每种绑定都针对特定需求进行了定制。如果现成的绑定都不符合要求，你可以通过扩展 `CustomBinding` 类型来创建自己的绑定（本章不会涉及）。WCF 绑定可以指定以下特性：

-   用于移动数据的传输层（HTTP、MSMQ、命名管道、REST、WebSockets 和 TCP）
-   传输层使用的通道（单向、请求-回复和双工）
-   用于处理数据本身的编码机制，例如 XML 或二进制
-   任何受支持的 Web 服务协议（如果绑定允许），例如 WS-Security、WS-Transactions、WS-Reliability 等

让我们看看你的基本选择。

## 基于 HTTP 的绑定

`BasicHttpBinding`、`WSHttpBinding`、`WSDualHttpBinding` 和 `WSFederationHttpBinding` 选项旨在通过 HTTP/SOAP 协议公开协定类型。如果你需要服务具有最广泛的覆盖范围（例如，多种操作系统和多种编程架构），你应该关注这些绑定，因为所有这些绑定类型都基于 XML 表示对数据进行编码，并在线路上使用 HTTP。

表 23-3 展示了如何在代码中（使用 `System.ServiceModel` 命名空间中的类类型）或作为 `*.config` 文件中定义的 XML 属性来表示 WCF 绑定。

**表 23-3.** 以 HTTP 为中心的 WCF 绑定

| 绑定类 | 绑定元素 | 用途说明 |
|---|---|---|
| `BasicHttpBinding` | `<basicHttpBinding>` | 用于构建符合 WS-Basic Profile（WS-I Basic Profile 1.1）的 WCF 服务。此绑定使用 HTTP 作为传输协议，并使用 Text/XML 作为默认消息编码。 |
| `WSHttpBinding` | `<wsHttpBinding>` | 与 `BasicHttpBinding` 类似，但提供更多 Web 服务功能。此绑定增加了对事务、可靠消息传递和 WS-Addressing 的支持。 |
| `WSDualHttpBinding` | `<wsDualHttpBinding>` | 与 `WSHttpBinding` 类似，但旨在用于双工协定（例如，服务和客户端可以来回发送消息）。此绑定仅支持 SOAP 安全，并且需要可靠消息传递。 |
| `WSFederationHttpBinding` | `<wsFederationHttpBinding>` | 这是一种安全且可互操作的绑定，支持 WS-Federation 协议，使联合组织能够高效地对用户进行身份验证和授权。 |