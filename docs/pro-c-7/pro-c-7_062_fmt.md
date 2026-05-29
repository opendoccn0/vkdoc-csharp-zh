# `<system.serviceModel>` 元素的详细信息

与任何 XML 元素一样，`<system.serviceModel>` 可以定义一组子元素，每个子元素都可以使用各种属性进行限定。虽然您应该查阅 .NET Framework 4.7 SDK 文档以了解可能的属性集的完整详细信息，但这里是一个列出一些（但不是全部）有用的子元素的骨架：

您将在本章中看到更多奇特的配置文件；但是，您可以在表 23-9 中看到每个子元素的要点。

**表 23-9.** `<system.serviceModel>` 的选定子元素

| 子元素 | 含义 |
| --- | --- |
| `behaviors` | WCF 支持各种终结点和服务行为。简而言之，行为允许您进一步限定主机、服务或客户端的功能。 |
| `bindings` | 此元素允许您微调每个 WCF 提供的绑定（例如 `basicHttpBinding` 和 `netMsmqBinding`），以及指定主机使用的任何自定义绑定。 |
| `Client` | 此元素包含客户端用于连接到服务的终结点列表。显然，这在主机的 `*.config` 文件中不是特别有用。 |
| `comContracts` | 此元素定义为 WCF 和 COM 互操作性启用的 COM 合约。 |
| `commonBehaviors` | 此元素只能在 `machine.config` 文件中设置。您可以使用它来定义给定机器上每个 WCF 服务使用的所有行为。 |
| `Diagnostics` | 此元素包含 WCF 诊断功能的设置。用户可以启用/禁用跟踪、性能计数器和 WMI 提供程序；用户还可以添加自定义消息过滤器。 |
| `services` | 此元素包含主机公开的 WCF 服务集合。 |