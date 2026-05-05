# 提示

**提示** 终结点地址是一个全局唯一标识符 (GUID)。.NET Micro Framework 在位于 `MFDpwsExtensions.dll` 程序集中的 `System.Ext.Guid` 命名空间内提供了 `Guid` 结构。

调用静态 `NewGuid` 方法可创建新的 GUID。

传输地址（也称为物理地址）定义了如何访问设备。它通常由 IP 地址、端口号和终结点地址组成，如下例所示：

`http://192.168.0.1:8084/c5201073-fa27-c8c9-9634-0000001dd159`

#### 主机服务与托管服务

能够区分主机服务和托管服务同样非常重要。

每个服务设备可以有零个或一个主机服务，以及零个或多个托管服务。主机服务可被视为设备的主要服务，并与设备直接关联。它在发现过程中扮演重要角色，可能是提供基本控制的最通用服务。你可以进一步将更具体的服务添加为托管服务。如果你的设备只提供一个服务，你可以将其设置为主机服务。

托管服务主要提供功能。除了自定义的托管服务外，DPWS 标准还定义了一组内置服务来管理发现、元数据交换和事件处理。

稍后，在探测提供特定服务的设备时，该服务是主机服务还是托管服务并不重要。唯一的区别在于，探测匹配将仅包含主机服务的详细信息；你不会看到托管服务。我们将在下一节讨论匹配。

#### 探测设备

为了找到特定设备（例如打印机），客户端通过 UDP 的多播功能发送一条探测消息。在探测消息中，客户端定义其正在寻找的设备类型，并包含一个指定所需服务类型的筛选器。客户端筛选或搜索的不是特定设备，而是设备上的主机服务或托管服务等特定服务。

每个设备都会监听探测消息，如果某个设备托管了客户端正在搜索的服务，该设备会以探测匹配作为响应。

探测匹配包含设备的类型名称、带前缀的命名空间、终结点地址和传输地址。

在下一节中，你将学习如何构建一个简单的设备。再下一节将演示一个用于探测服务的简单客户端；你将学习如何使用该示例客户端动态发现客户端。

#### 构建一个简单的服务设备

现在，我们将探讨如何构建一个简单的服务设备。每个设备都需要一个唯一的终结点地址，以便客户端能够识别该设备。拥有逻辑地址使你能够在一个硬件平台上运行多个服务设备。你可以通过以下代码行为设备分配一个唯一的终结点地址：

`Device.EndpointAddress = "urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159";`

如果你不分配终结点地址，你不会获得随机地址；而是会得到默认地址（例如 `urn:uuid:3cb0d1ba-cc3a-46ce-b416-212ac2419b51`）。

接下来，你可以设置主机服务。每个服务都需要派生自 `DpwsHostedService`，无论它是主机服务还是托管服务。以下代码将创建一个没有任何操作和事件的新功能服务，并将其设置为设备的主机服务：

```
DpwsHostedService service1 = new DpwsHostedService();
service1.ServiceTypeName = "SimpleServiceType1";
service1.ServiceNamespace =
    new WsXmlNamespace("simple1", // 前缀
    "http://schemas.sample.org/SimpleService1");
service1.ServiceID = "urn:uuid:cf16db78-02c9-c8ca-b37b-0000004071f6";

// 将该服务设置为主机服务
Device.Host = service1;
```

你需要使用服务类型名称、命名空间前缀和命名空间唯一资源标识符 (URI) 来描述每个服务。这些属性与探测机制一起使用，以便筛选和搜索服务。

要访问设备的各个服务，每个服务都需要一个全局唯一的服务 ID。

最后，你需要通过将服务分配给 `Device` 类的静态 `Host` 属性，将其设置为主机服务。

要向设备添加托管服务，你需要创建 `DpwsHostedService` 类或其子类的对象。以下代码将创建一个没有任何操作和事件的新服务，并将其作为托管服务添加到设备中：

```
DpwsHostedService service2 = new DpwsHostedService();
service2.ServiceTypeName = "SimpleServiceType2";
service2.ServiceNamespace =
    new WsXmlNamespace("simple2", // 前缀
    "http://schemas.sample.org/SimpleService2");
service2.ServiceID = "urn:uuid:ec499d62-02c9-c8ca-b7ee-0000000bf3dd";

// 将该服务添加为托管服务
Device.HostedServices.Add(service2);
```

`Device` 类的静态 `HostedServices` 属性持有一个列表，其中包含设备上的所有托管服务。

清单 6-7 展示了一个简单的服务设备，它有一个简单的主机服务（服务 1）和一个简单的托管服务（服务 2）。此项目要求你包含对 `MFWsStack.dll` 和 `MFDpwsDevices.dll` 程序集的引用。

**清单 6-7.** *一个简单的服务设备*

```
using System;
using System.Threading;
using Ws.Services.Xml;
using Ws.Services.Utilities;
using Dpws.Device;
using Dpws.Device.Services;

namespace MFSimpleDeviceSample
{
    public class Program
    {
        public static void Main()
        {
            // *** 关系（服务） ***
            // 设置一个没有任何操作和事件的简单服务作为主机服务
            DpwsHostedService service1 = new DpwsHostedService();
            service1.ServiceTypeName = "SimpleServiceType1";
            service1.ServiceNamespace =
                new WsXmlNamespace("simple1", // 前缀
                "http://schemas.sample.org/SimpleService1");
            service1.ServiceID = "urn:uuid:cf16db78-02c9-c8ca-b37b-0000004071f6";

            // 将该服务设置为主机服务
            Device.Host = service1;

            // 添加第二个服务作为托管服务
            DpwsHostedService service2 = new DpwsHostedService();
            service2.ServiceTypeName = "SimpleServiceType2";
            service2.ServiceNamespace =
                new WsXmlNamespace("simple2", // 前缀
                "http://schemas.sample.org/SimpleService2");
            service2.ServiceID = "urn:uuid:ec499d62-02c9-c8ca-b7ee-0000000bf3dd";

            // 将该服务添加为托管服务
            Device.HostedServices.Add(service2);

            // 让客户端识别此设备
            Device.EndpointAddress =
                "urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159";

            // 如果你想忽略此客户端的请求，请设置此设备属性
            Device.IgnoreLocalClientRequest = false;

            // 启动设备
            Device.Start();

            // 保持设备运行
            Thread.Sleep(Timeout.Infinite);
        }
    }
}
```

要使设备在网络中可用，你需要使用 `Device` 类的静态 `Start` 方法启动它，该方法将启动所有监听客户端消息和命令的后台监听器（UDP 服务主机、HTTP 服务主机和事件订阅管理器）。要优雅地将设备从网络中断开，你需要调用 `Stop` 方法。

启动设备将多播一条“Hello”消息，而停止设备将发送一条“Bye”消息。Hello 和 Bye 事件将在后面详细讨论。



