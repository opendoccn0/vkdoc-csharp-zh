# 选择 `ServiceHost` 类型的成员

## 成员

| 成员 | 含义 |
| --- | --- |
| `Authorization` | 此属性获取所托管服务的授权级别。 |
| `AddDefaultEndpoints()` | 此方法用于以编程方式配置 WCF 服务主机，使其使用框架提供的任意数量的预构建终结点。 |
| `AddServiceEndpoint()` | 此方法允许您以编程方式向主机注册终结点。 |
| `BaseAddresses` | 此属性获取当前服务已注册的基址列表。 |
| `BeginOpen()` / `BeginClose()` | 这些方法允许您使用标准的异步 .NET 委托语法异步打开和关闭 `ServiceHost` 对象。 |
| `CloseTimeout` | 此属性允许您设置和获取服务关闭所允许的时间。 |
| `Credentials` | 此属性获取当前服务使用的安全凭据。 |
| `EndOpen()` / `EndClose()` | 这些方法是 `BeginOpen()` 和 `BeginClose()` 的异步对应方法。 |
| `OpenTimeout` | 此属性允许您设置和获取服务启动所允许的时间。 |
| `State` | 此属性获取一个值，该值指示通信对象的当前状态，由 `CommunicationState` 枚举表示（例如 `opened`、`closed` 和 `created`）。 |

您可以通过更新 `Program` 类来查看 `ServiceHost` 的一些其他方面，如下所示，添加一个打印主机使用的每个终结点的 ABC 的新静态方法：

```csharp
static void DisplayHostInfo(ServiceHost host)
{
    Console.WriteLine();
    Console.WriteLine("***** Host Info *****");
    foreach (System.ServiceModel.Description.ServiceEndpoint se
    in host.Description.Endpoints)
    {
        Console.WriteLine("Address: {0}", se.Address);
        Console.WriteLine("Binding: {0}", se.Binding.Name);
        Console.WriteLine("Contract: {0}", se.Contract.Name);
    }
    Console.WriteLine("**********************");
}
```

现在，假设您在打开主机后从 `Main()` 内部调用此新方法：

```csharp
using (ServiceHost serviceHost = new ServiceHost(typeof(MagicEightBallService)))
{
    // Open the host and start listening for incoming messages.
    serviceHost.Open();
    DisplayHostInfo(serviceHost);
    ...
}
```

将显示以下统计信息作为输出：

```
***** Console Based WCF Host *****
***** Host Info *****
Address: http://localhost:8080/MagicEightBallService
Binding: BasicHttpBinding
Contract: IEightBall
**********************
The service is ready.
Press the Enter key to terminate service.
```

注意：在本章中运行主机（或客户端）时，请确保在 Visual Studio 中真正“运行”程序（Ctrl+F5），而不是调试（F5）程序，以确保主机和客户端进程可以独立运行。