# `Device` 类和探测客户端

`Device` 类还提供了 `IgnoreLocalClientRequest` 属性。如果你需要在同一台机器上调试 DPWS .NET Micro Framework 设备和客户端，请将此属性设置为 `false`。在实际设备上，将其设置为 `true` 可以通过阻止 DPWS 堆栈处理自身的多播消息来获得一点性能提升。

#### 探测客户端

现在，你将学习如何编写一个客户端，用于探测提供 `SimpleServiceType2` 类型服务的设备（参见清单 6-7），该服务使用 `http://schemas.sample.org/SimpleSevice2` 命名空间和 `simple2` 前缀。对于一个客户端项目，你需要添加对 `MFWsStack.dll` 和 `MFDpwsClient.dll` 程序集的引用。此示例还使用了位于 `MFDpwsExtensions.dll` 程序集中的 `System.Ext.Guid` 类。

首先，你需要实现自己的客户端，该类派生自 `DpwsClient` 类，因为你需要使用 `DpwsClient` 类的受保护属性 `DiscoveryClient` 来获取用于探测的 `DiscoveryClient` 类的实例。

为了探测设备，你需要调用 `DiscoveryClient` 类的 `Probe` 方法。`Probe` 方法接受一个 `DpwsServiceType` 对象列表，该列表指定了要查找的服务类型。如果设备的主机服务或其托管服务类型之一（使用服务的 `ServiceTypeName` 属性定义）与列表中的请求类型之一匹配，则设备会发送一个探测匹配。探测匹配会直接发送回探测请求的发送者。

```
DpwsServiceType serviceType = new DpwsServiceType(
    "SimpleServiceType2", // 类型名称
    "http://schemas.sample.org/SimpleService2"); // 命名空间 URI
DpwsServiceTypes filters = new DpwsServiceTypes();
filters.Add(serviceType);

// 探测设备
DpwsServiceDescriptions probeMatches = this.DiscoveryClient.Probe(filters);
if (probeMatches != null)
{
    ...// 找到匹配
}
```

如果你想获取网络中的所有设备，则需要将 `null` 作为过滤器参数传递给 `Probe` 方法。

清单 6-8 显示了完整的客户端代码。

**清单 6-8.** *一个探测设备的客户端*

```
using System;
using Microsoft.SPOT;
using Dpws.Client;
using Dpws.Client.Discovery;

namespace MFProbingClientSample
{
    public class ProbingClient : DpwsClient
    {
        public void PrintProbeMatchInfo()
        {
            Debug.Print("正在发现服务设备...");

            // 定义搜索条件
            DpwsServiceType serviceType = new DpwsServiceType(
                "SimpleServiceType2", // 类型名称
                "http://schemas.sample.org/SimpleService2"); // 命名空间 URI
            DpwsServiceTypes filters = new DpwsServiceTypes();
            filters.Add(serviceType);

            // 探测设备
            DpwsServiceDescriptions probeMatches =
                this.DiscoveryClient.Probe(filters);
            if (probeMatches != null)
            {
                for (int i = 0; i < probeMatches.Count; ++i)
                {
                    DpwsServiceDescription probeMatch = probeMatches[i];

                    // 打印探测匹配信息
                    Debug.Print("");
                    Debug.Print("探测匹配:");
                    Debug.Print("端点地址 = " +
                        probeMatch.Endpoint.Address.AbsoluteUri);
                    Debug.Print("类型:");
                    for (int t = 0; t < probeMatch.ServiceTypes.Count; ++t)
                    {
                        DpwsServiceType matchType = probeMatch.ServiceTypes[t];
                        Debug.Print("\t 名称 = " + matchType.TypeName);
                        Debug.Print("\t 命名空间 = " + matchType.NamespaceUri);
                        Debug.Print("");
                    }
                    Debug.Print("XAddrs:");
                    foreach (string xaddr in probeMatch.XAddrs)
                        Debug.Print("\t 传输地址 = " + xaddr);
                    Debug.Print("元数据版本 = " + probeMatch.MetadataVersion);
                }
            }
            else
                Debug.Print("未找到服务设备。");
        }
    }
}
```

在应用程序的入口点，你应该创建客户端的一个实例，并调用 `PrintProbeMatchInfo` 方法，以便在 Visual Studio 的输出窗口中查看探测匹配结果。

```
public static void Main()
{
    using (ProbingClient client = new ProbingClient())
    {
        client.PrintProbeMatchInfo();
    }
}
```

#### 探测匹配

要发现设备，你需要先启动设备（参见清单 6-7），然后启动探测客户端（参见清单 6-8）。你可以在 PC 上的 Visual Studio 模拟器中同时运行设备和客户端项目。因此，请确保设备将 `Device` 类的 `IgnoreLocalClientRequest` 属性设置为 `false`。

> **注意：** 你可以在本章目录的 Web Services 子目录中找到简单设备和探测客户端示例项目。

如果客户端找到了清单 6-7 中的设备，它会打印出以下探测匹配结果：

```
探测匹配:
端点地址 = urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159
类型:
名称 = Device
前缀 = wsdp
命名空间 = http://schemas.xmlsoap.org/ws/2006/02/devprof
名称 = SimpleServiceType1
前缀 = simple1
命名空间 = http://schemas.sample.org/SimpleService1
XAddrs:
传输地址 = http://127.0.0.1:8084/c5201073-fa27-c8c9-9634-0000001dd159
元数据版本 = 1
```

每个设备都有一个名为 `Device` 的服务，你会在每次探测匹配中获得它。尽管我们探测的是包含 `SimpleService2` 服务的设备，但探测匹配却包含了关于 `SimpleService1` 服务的信息。这是因为探测匹配不包含设备的所有服务，只包含主机服务的信息（如果设备有主机服务的话）。

无论你探测的是哪种服务，情况都是如此。请注意，探测匹配返回的是设备的传输地址，而不是任何服务 ID。要获取特定服务的服务 ID 以便访问它，你需要请求设备的元数据，这将在后面讨论。

一个设备可能返回多个传输地址（通过 `XAddrs` 集合），因为它可能提供多种连接方式。.NET Micro Framework 仅支持 IP 版本 4 寻址。你可以使用 `MFDpwsExtensions.dll` 程序集中的 `System.Ext.Uri` 类来检查 `XAddrs` 集合是否包含有效的 IP 版本 4 传输地址：

**清单 6-9.** *验证 IP 版本 4 传输地址*

```
Uri uri = new Uri(xAddr);
if(uri.HostNameType == UriHostNameType.IPv4)
{
    // 有效的 IPv4 传输地址，可用于 .NET Micro Framework。
}
```

在输出中，你还可以看到元数据版本号，因为 `Device` 类提供了一个 `MetadataVersion` 属性。如果你没有在设备代码中设置元数据版本号，则其默认值为 `1`。每当设备更改其元数据时，你需要增加元数据版本号，以提示缓存了元数据的客户端刷新描述。我们将在以下部分讨论获取设备信息的更多方法。

#### SOAP 消息传递

你将在 Visual Studio 输出窗口中看到客户端和设备之间发送的实际 SOAP 消息。

与常见的 Web 服务一样，DPWS 堆栈使用 SOAP 格式的消息进行通信和数据交换。SOAP 格式是万维网联盟（W3C，www.w3.org/TR/soap）远程方法调用机制的协议标准，它基于 XML，因此具有可读性、灵活性、开放性和平台无关性。



尽管 .NET Micro Framework 的 DPWS 栈在自动解析和构建 SOAP 消息时完成了大部分工作，但有时仍需自行解析和构建 SOAP 消息。来自双向请求的远程方法调用结果的格式既未定义也未约束，因此只要结果是有效的 XML 并放置在消息体中，格式可由你自行决定。因此，你需要自行构建并提取 SOAP 响应消息的结果。为此，我们将更深入地了解通过 DPWS 栈在后台发送的 SOAP 消息。

整个消息嵌入在 `Envelope` 根标签内。每条消息至少包含一个消息头，其中包含地址信息、唯一消息 ID 以及消息的用途。添加唯一消息标识符是为了让其他设备能够响应并精确引用此消息。所有消息寻址信息都包含在消息头中，以实现消息内容与传输层的解耦。

特定于某条消息的参数数据，以及供应商和领域特定的高级协议数据，则放置在消息体中。

#### 使用 SOAP 消息进行探测

清单 6-10 展示了客户端通过 UDP 多播发送探测消息（如清单 6-8 所示）时可能的样子。`Action` 标签表明这是一条探测消息。探测消息是多播的，因此你不会在 `To` 部分找到物理目标地址。消息体中的 `Probe` 标签包含搜索条件。

**清单 6-10.** *SOAP 格式的探测消息*

```xml
<?xml version='1.0' encoding='UTF-8' ?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing"
               xmlns:wsd="http://schemas.xmlsoap.org/ws/2005/04/discovery"
               xmlns:simple2="http://schemas.sample.org/SimpleService2">
  <soap:Header>
    <wsa:To>urn:schemas-xmlsoap-org:ws:2005:04:discovery</wsa:To>
    <wsa:Action>http://schemas.xmlsoap.org/ws/2005/04/discovery/Probe</wsa:Action>
    <wsa:MessageID>urn:uuid:52f964b0-fdcf-c8c9-b9c7-0000006a39c7</wsa:MessageID>
  </soap:Header>
  <soap:Body>
    <wsd:Probe>
      <wsd:Types>simple2:SimpleServiceType2</wsd:Types>
    </wsd:Probe>
  </soap:Body>
</soap:Envelope>
```

清单 6-11 展示了清单 6-7 中设备的探测匹配可能的样子。你可以看到，探测匹配是对清单 6-10 中探测消息的响应，因为 `RelatesTo` 标签指向了探测消息的消息 ID。消息体包含探测匹配的详细信息，例如设备的主机服务和传输地址。

**清单 6-11.** *SOAP 格式的探测匹配*

```xml
<?xml version='1.0' encoding='UTF-8'?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:wsdp="http://schemas.xmlsoap.org/ws/2006/02/devprof"
               xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing"
               xmlns:wsd="http://schemas.xmlsoap.org/ws/2005/04/discovery"
               xmlns:simple2="http://schemas.sample.org/SimpleService2">
  <soap:Header>
    <wsa:To>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</wsa:To>
    <wsa:Action>http://schemas.xmlsoap.org/ws/2005/04/discovery/ProbeMatches</wsa:Action>
    <wsa:MessageID>urn:uuid:fe7d7b1b-fd58-c8c9-aadf-0000005f697a</wsa:MessageID>
  </soap:Header>
</soap:Envelope>
```



<wsa:RelatesTo>`urn:uuid:52f964b0-fdcf-c8c9-b9c7-0000006a39c7`</wsa:RelatesTo>

<wsd:AppSequence InstanceId="1195981003" SequenceId="urn:uuid:c883e4a8-9af4-4bf4-aaaf-06394151d6c0" MessageNumber="4" />

</soap:Header>

<soap:Body>

<wsd:ProbeMatches>

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm 第 140 页 2008 年 3 月 26 日星期三 下午 12:42

**140** 第 6 章 ■ 网络通信

<wsd:ProbeMatch>

<wsa:EndpointReference>

<wsa:Address>`urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159`</wsa:Address>

</wsa:EndpointReference>

<wsd:Types>`wsdp:Device simple1:SimpleDeviceType1`</wsd:Types>

<wsd:XAddrs>[`127.0.0.1:8084/c5201073-fa27-c8c9-9634-0000001dd159`](http://127.0.0.1:8084/c5201073-fa27-c8c9-9634-0000001dd159)</wsd:XAddrs>

<wsd:MetadataVersion>1</wsd:MetadataVersion>

</wsd:ProbeMatch>

</wsd:ProbeMatches>

</soap:Body>

</soap:Envelope>

#### 直接探测

如果你已经知道包含设备 IP 地址的传输地址（例如，`http://192.168.0.1:8084/c5201073-fa27-c8c9-9634-0000001dd159`），则可以使用`DirectProbe`方法来探测该设备。此方法不会发送 UDP 多播，而是直接向设备发送探测消息。该方法返回的结果与`Probe`方法返回的结果类似。稍后，在捕获新接入网络的设备所发出的公告消息时，我们将应用直接探测。

#### 解析设备

你可能知道某个已知设备的唯一 ID（端点地址或逻辑地址），但不知道其传输地址，尤其是在你已经发现了一个设备并将其 ID 存储在应用程序设置中的情况下。解析功能允许你通过端点地址获取设备信息（包括其传输地址），从而定位一个已知设备。要使用端点地址解析客户端，你需要调用`Resolve`方法（见代码清单 6-12）。如果设备无法解析，你将得到一个解析匹配结果，或者什么也得不到（`null`）。解析匹配结果包含的信息与探测匹配结果类似。如前所述，探测匹配结果是一个`DpwsServiceDescriptions`对象，它是`DpwsServiceDescription`对象的集合。而解析匹配结果则是一个单独的`DpwsServiceDescription`对象。

**代码清单 6-12.** *使用端点地址解析已知设备*

```
using System;
using Microsoft.SPOT;
using Dpws.Client;
using Dpws.Client.Discovery;

namespace MFResolvingClientSample
{
    public class ResolvingClient : DpwsClient
    {
        public void PrintResolveMatchInfo()
        {
            Debug.Print("正在解析设备...");
            string endpointAddr = "urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159";
            DpwsServiceDescription resolveMatch =
                this.DiscoveryClient.Resolve(endpointAddr);
            if (resolveMatch != null)
            {
                // 打印解析匹配信息
                Debug.Print("");
                Debug.Print("解析匹配结果:");
                Debug.Print("端点地址 = " +
                    resolveMatch.Endpoint.Address.AbsoluteUri);
                Debug.Print("类型:");
                for (int t = 0; t < resolveMatch.ServiceTypes.Count; ++t)
                {
                    DpwsServiceType matchType = resolveMatch.ServiceTypes[t];
                    Debug.Print("\t 名称 = " + matchType.TypeName);
                    Debug.Print("\t 命名空间 = " + matchType.NamespaceUri);
                    Debug.Print("");
                }
                Debug.Print("XAddrs:");
                foreach (string xaddr in resolveMatch.XAddrs)
                    Debug.Print("\t 传输地址 = " + xaddr);
                Debug.Print("元数据版本 = " +
                    resolveMatch.MetadataVersion);
            }
            else
                Debug.Print("无法解析设备。");
        }
    }
}
```

> **注意** 你可以在本章目录的 Web Services 子目录中找到`MFResolvingClientSample`项目。

#### 通过“Hello”和“Bye”消息检测新接入的设备



为了避免轮询，当服务设备加入网络时，它会发送一条多播公告消息。通过监听此消息，客户端可以检测到新可用的服务设备，而无需重复探测。

当设备加入网络时，它总是会发送一条多播`Hello`消息；当它离开网络时，它可能会发送一条可选的`Bye`消息。设备可能无法发送`Bye`消息，例如，当它被断电重启时。

清单 6-13 展示了一个捕获新可用设备的`Hello`事件的客户端。它还会监听`Bye`消息，以便在设备离开网络时得到通知。您可以通过订阅`DpwsClient`类的事件处理程序来监听`Hello`和`Bye`消息：

```
DpwsClient client = new DpwsClient();
client.HelloEvent += new HelloEventHandler(client_HelloEvent);
client.ByeEvent += new ByeEventHandler(client_ByeEvent);
```

要接收这些`Hello`和`Bye`事件，客户端必须保持活动状态。为了防止客户端终止，您需要将主线程暂停无限长的时间（参见清单 6-13）。DPWS 栈（UDP 和 HTTP 服务）会在一个单独的线程中持续运行。要测试此示例，您需要先启动客户端，然后再启动设备。如果您在 PC 的模拟器上同时运行客户端和设备项目，则需要将客户端的`IgnoreRequestFromThisIP`属性设置为`false`，以便客户端能够接收`Hello`和`Bye`消息，就像您为监听探测和解析的设备所做的那样（使用`IgnoreLocalClientRequest`属性）。

新设备的`Hello`消息提供的信息类似于探测或解析匹配。同样，与探测和解析匹配类似，`Hello`事件处理程序的参数是一个`DpwsServiceDescription`对象，该对象包含设备的`Device`服务，并可选择包含其主机服务。

与探测或解析匹配不同，`Hello`事件最多提供一个字符串形式的传输地址。出于安全原因，传输地址是可选的，因为`Hello`消息是通过 UDP 进行多播的。探测或响应匹配是单播给调用者的。除了使用 .NET Micro Framework 的 DPWS 栈之外，其他 DPWS 栈可能永远不会暴露会泄露私有网络 IP 地址的传输地址。DPWS 栈实现也不应将 IP 版本 6 地址发送给 IP 版本 4 的客户端。因此，您不应依赖来自`Hello`消息的传输地址。相反，应使用端点地址（`helloEventArgs.Endpoint.Address`）来解析设备的传输地址。

设备需要显式启动，如清单 6-7 所示。每当设备通过`Device`类的`Start`方法启动时，它都会发送一条公告（`Hello`）消息。`Device`类还有一个`Stop`方法，该方法将关闭 DPWS 栈及其所有监听线程，并广播一个`Bye`事件。

**清单 6-13.** *捕获 Hello 和 Bye 事件*

```
using System;
using System.Threading;
using Microsoft.SPOT;
using Dpws.Client;
using Dpws.Client.Discovery;
using Ws.Services.Utilities;

namespace MFHelloByeEventCatchingClient
{
    public class Program
    {
        public static void Main()
        {
            using (DpwsClient client = new DpwsClient()) // initializing
            {
                // Set this client property if you want to
                // ignore this devices request
                client.IgnoreRequestFromThisIP = false;
                client.HelloEvent += new HelloEventHandler(client_HelloEvent);
                client.ByeEvent += new ByeEventHandler(client_ByeEvent);

                // Keep the client alive
                Thread.Sleep(Timeout.Infinite);
            }
        }

        private static void client_HelloEvent(object obj,
            DpwsServiceDescription helloEventArgs)
        {
            // Print Hello event information
            Debug.Print("");
            Debug.Print("Hello Event:");
```


```csharp
Debug.Print("终结点地址 = " +
    helloEventArgs.Endpoint.Address.AbsoluteUri);
Debug.Print("类型:");
for (int t = 0; t < helloEventArgs.ServiceTypes.Count; ++t)
{
    DpwsServiceType serviceType = helloEventArgs.ServiceTypes[t];
    Debug.Print("\t 名称 = " + serviceType.TypeName);
    Debug.Print("\t 命名空间 = " + serviceType.NamespaceUri);
    Debug.Print("");
}
Debug.Print("XAddrs:");
foreach (string xaddr in helloEventArgs.XAddrs)
    Debug.Print("\t 传输地址 = " + xaddr);
Debug.Print("元数据版本 = " +
    helloEventArgs.MetadataVersion);
}

private static void client_ByeEvent(object obj,
    DpwsServiceDescription byeEventArgs)
{
    // 打印 Bye 事件信息
    Debug.Print("");
    Debug.Print("Bye 事件:");
    Debug.Print("终结点地址 = " +
        byeEventArgs.Endpoint.Address.AbsoluteUri);
    Debug.Print("XAddrs:");
    foreach (string xaddr in byeEventArgs.XAddrs)
        Debug.Print("\t 传输地址 = " + xaddr);
}
```

> **注意** 你可以在本章目录的 Web Services 子目录中找到 `MFHelloByeEventCatchingClientSample` 项目。

#### 查看 Hello 和 Bye 事件的 SOAP 消息

清单 6-14 和 6-15 展示了设备以 SOAP 格式发送的假设性 Hello 和 Bye 消息。你可以看到标识消息的消息 ID，以及指示 Hello 或 Bye 消息的 `Action` 标签。`To` 标签不指向单个设备地址，因为 Hello 或 Bye 消息是作为多播 UDP 消息发送的。

消息正文包含一个终结点，以及可选的传输地址。对于 Hello 消息，如果存在主机服务，正文还包含该服务的详细信息以及当前元数据版本。

**清单 6-14.** *Hello 消息*

```xml
<?xml version='1.0' encoding='UTF-8'?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:wsdp="http://schemas.xmlsoap.org/ws/2006/02/devprof"
               xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing"
               xmlns:wsd="http://schemas.xmlsoap.org/ws/2005/04/discovery"
               xmlns:simple1="http://schemas.sample.org/SimpleService1">
    <soap:Header>
        <wsa:To>urn:schemas-xmlsoap-org:ws:2005:04:discovery</wsa:To>
        <wsa:Action>http://schemas.xmlsoap.org/ws/2005/04/discovery/Hello</wsa:Action>
        <wsa:MessageID>urn:uuid:e8a359d5-ff30-c8c9-adff-00000067adff</wsa:MessageID>
        <wsd:AppSequence InstanceId="1196184014"
                         SequenceId="urn:uuid:c883e4a8-9af4-4bf4-aaaf-06394151d6c0"
                         MessageNumber="1"/>
    </soap:Header>
    <soap:Body>
        <wsd:Hello>
            <wsa:EndpointReference>
                <wsa:Address>urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159</wsa:Address>
            </wsa:EndpointReference>
            <wsd:Types>wsdp:Device simple1:SimpleServiceType1</wsd:Types>
            <wsd:XAddrs>http://169.254.2.2:8084/c5201073-fa27-c8c9-9634-0000001dd159</wsd:XAddrs>
            <wsd:MetadataVersion>1</wsd:MetadataVersion>
        </wsd:Hello>
    </soap:Body>
</soap:Envelope>
```

**清单 6-15.** *Bye 消息*

```xml
<?xml version='1.0' encoding='UTF-8'?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:wsdp="http://schemas.xmlsoap.org/ws/2006/02/devprof"
               xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing"
               xmlns:wsd="http://schemas.xmlsoap.org/ws/2005/04/discovery">
    <soap:Header>
        <wsa:To>urn:schemas-xmlsoap-org:ws:2005:04:discovery</wsa:To>
        <wsa:Action>http://schemas.xmlsoap.org/ws/2005/04/discovery/Bye</wsa:Action>
        <wsa:MessageID>urn:uuid:ea5861d2-ff30-c8c9-be73-000000ad338c</wsa:MessageID>
        <wsd:AppSequence InstanceId="1196184014"
                         SequenceId="urn:uuid:c883e4a8-9af4-4bf4-aaaf-06394151d6c0"
                         MessageNumber="2"/>
    </soap:Header>
    <soap:Body>
        <wsd:Bye>
            <wsa:EndpointReference>
                <wsa:Address>urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159</wsa:Address>
            </wsa:EndpointReference>
            <wsd:XAddrs>http://169.254.2.2:8084/c5201073-fa27-c8c9-9634-0000001dd159</wsd:XAddrs>
        </wsd:Bye>
    </soap:Body>
</soap:Envelope>
```

本节关于发现的内容说明了如何使用不同的发现机制在网络中查找和定位设备。你现在知道了如何在探测、解析或监听新可用设备时使用设备过滤器。每种发现技术都会为你提供一些关于设备的信息，例如其主机服务类型、元数据版本以及终结点和传输地址。在下一节中，我们将探讨如何获取关于设备及其托管服务的更多信息。

#### 描述

在本节中，你将学习如何获取关于设备的更多信息，就像你在探测和解析匹配以及公告事件中所做的那样。本节介绍如何编写向客户端提供元数据的自描述设备。

##### 元数据

一旦你通过探测后的解析或 Hello 消息获取了设备的传输地址，你就能进一步了解该设备的特性及其托管的服务。例如，你需要请求设备的描述（元数据）来获取所需服务的服务 ID，以便访问该设备上的服务。客户端可以直接向设备发送 `Get Metadata` 消息，以获取设备的详细描述。

`Get Metadata` 请求将返回以下描述：

- `ThisModel` 元数据提供设备类型信息，例如制造商名称、型号名称和型号编号。
- `ThisDevice` 元数据提供设备本身的信息，例如友好名称、序列号和固件版本。
- `Relationship` 元数据是设备托管的服务列表，包含服务 ID（终结点）和每个托管服务的类型。

##### 提供元数据的自描述设备

你可以通过以下静态属性为描述设备型号的 `ThisModel` 实例设置元数据，其中可能包括制造商和型号名称：

```csharp
Device.ThisModel.Manufacturer = "Apress, Inc.";
Device.ThisModel.ManufacturerUrl = "http://www.apress.com";
Device.ThisModel.ModelName = "MetadataProvidingModel";
Device.ThisModel.ModelNumber = "12345";
Device.ThisModel.ModelUrl = "http://www.apress.com";
Device.ThisModel.PresentationUrl = "http://www.apress.com";
```

通过 `ThisModel` 类的 `Any` 属性，你可以以 XML 数据的形式包含其他任意信息，并将其提供给客户端。

你可以使用 `ThisDevice` 属性提供设备本身的描述，该属性返回 `ThisDevice` 类的一个实例：

```csharp
Device.ThisDevice.FriendlyName = "提供元数据的描述性设备";
Device.ThisDevice.FirmwareVersion = "demo";
Device.ThisDevice.SerialNumber = "12345678";
```

所有属性都接受字符串值。`ThisDevice` 类也提供了一个 `Any` 属性用于存放任意数据。
```


每当 `ThisModel` 或 `ThisDevice` 数据发生变化时，你都需要增加设备的元数据版本号。设备的元数据版本会随探测匹配、解析匹配或 Hello 消息一起发送，以告知已缓存该设备元数据的客户端它们是否拥有最新版本。

清单 6-16 展示了一个假设的自描述设备的完整代码。

**清单 6-16.** *一个提供元数据的自描述设备*

```
using System;
using System.Threading;
using Ws.Services.Xml;
using Ws.Services.Utilities;
using Dpws.Device;
using Dpws.Device.Services;

namespace MFMetadataProvidingDeviceSample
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
                new WsXmlNamespace("simple1",
                "http://schemas.sample.org/SimpleService1");
            service1.ServiceID = "urn:uuid:cf16db78-02c9-c8ca-b37b-0000004071f6";

            // 将该服务设置为主机服务
            Device.Host = service1;

            //
            // 添加第二个服务作为托管服务
            DpwsHostedService service2 = new DpwsHostedService();
            service2.ServiceTypeName = "SimpleServiceType2";
            service2.ServiceNamespace =
                new WsXmlNamespace("simple2",
                "http://schemas.sample.org/SimpleService2");
            service2.ServiceID = "urn:uuid:ec499d62-02c9-c8ca-b7ee-0000000bf3dd";

            // 将该服务添加为托管服务
            Device.HostedServices.Add(service2);

            // 让客户端识别此设备
            Device.EndpointAddress =
                "urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159";

            // 如果希望忽略此客户端的请求，请设置此设备属性
            Device.IgnoreLocalClientRequest = false;

            // 元数据

            // ThisModel
            Device.ThisModel.Manufacturer = "Apress, Inc.";
            Device.ThisModel.ManufacturerUrl = "http://www.apress.com";
            Device.ThisModel.ModelName = "MetadataProvidingModel";
            Device.ThisModel.ModelNumber = "12345";
            Device.ThisModel.ModelUrl = "http://www.apress.com";
            Device.ThisModel.PresentationUrl = "http://www.apress.com";

            // ThisDevice
            Device.ThisDevice.FriendlyName =
                "提供元数据的描述性设备";
            Device.ThisDevice.FirmwareVersion = "demo";
            Device.ThisDevice.SerialNumber = "12345678";

            // 启动设备
            Device.Start();

            // 保持设备运行
            Thread.Sleep(Timeout.Infinite);
        }
    }
}
```

> **注意** 你可以在本章目录的 Web Services 子目录中找到 `MFMetadataProvidingDeviceSample` 项目。

在下一节中，你将学习客户端如何获取设备的描述信息（元数据）。

#### 获取设备元数据

要获取设备的元数据，你需要知道设备的传输地址。`DpwsMexClient` 类负责获取设备的元数据。首先，你需要创建一个 `DpwsMexClient` 对象，并使用目标设备的传输地址调用 `Get` 方法，如清单 6-17 所示。`Get` 方法将返回一个提供描述的 `DpwsMetadata` 对象，如果无法获取元数据，则返回 `null`。

**清单 6-17.** *查询元数据*

```
DpwsMexClient mexClient = new DpwsMexClient();
DpwsMetadata metadata = mexClient.Get(deviceTransportAddr);

if (metadata != null)
{
    // 已获取元数据
}
```



`DpwsMetdata`类（参见清单 6-18）提供了`Get`方法，并包含`ThisModel`和`ThisDevice`描述，以及通过`Relationship`属性（该属性是`DpwsRelationship`实例）提供的关于设备的主机服务和托管服务的信息。

**清单 6-18.** `Dpws.Client.Discovery.DpwsMetadata`类

```
using System;
using System.Xml;

namespace Dpws.Client.Discovery
{
    public class DpwsMetadata
    {
        public readonly DpwsThisModel ThisModel;
        public readonly DpwsThisDevice ThisDevice;
        public readonly DpwsRelationship Relationship;

        public DpwsMetadata(XmlReader reader);
    }
}
```

`DpwsRelationship`类的`Host`属性为您提供主机服务描述。

首先，您需要通过将`Host`属性值与`null`进行比较，来检查设备是否具有主机服务。其`ServiceID`属性提供服务端点（逻辑）地址，而服务的传输地址（物理设备地址后跟逻辑服务地址）可以通过`host.EndpointRefs[0].Address.AbsoluteUri`获取。

每个服务还提供其关联的服务类型命名空间列表。该列表仅包含`DpwsHostedService`对象的`ServiceNamespace`属性值以及服务命名空间的前缀。您可以通过元数据描述从`ServiceTypes`集合中获取所有项。

以下代码将打印设备主机服务的元数据：
```
DpwsMexService host = metadata.Relationship.Host;
if (host != null)
{
    Debug.Print("Host:");
    Debug.Print("\tServiceID: " + host.ServiceID);
    Debug.Print("\tAddress: " + host.EndpointRefs[0].Address.AbsoluteUri);
    Debug.Print("\tTypes:");
    for (int t = 0; t < host.ServiceTypes.Count; ++t)
    {
        DpwsServiceType serviceType = host.ServiceTypes[t];
        Debug.Print("\t\tName = " + serviceType.TypeName);
        Debug.Print("\t\tNamespace = " + serviceType.NamespaceUri);
        Debug.Print("");
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm Page 150 Wednesday, March 26, 2008 12:42 PM

**150**

第 6 章 ■ 网络编程

■**注意** 如果您使用`Address.AbsoluteUri`属性来获取主机服务或托管服务的传输地址（如前面代码所示），则需要在项目中添加对`MFDpwsExtensions.dll`的引用。

托管服务的描述与主机服务的描述类似。`HostedServices`属性提供`DpwsMexService`对象的列表。每个`DpwsMexService`提供服务 ID、传输地址以及服务类型命名空间的集合。

```
DpwsMexServices hostedServices = metadata.Relationship.HostedServices;
if (hostedServices != null)
{
    Debug.Print("HostedServices:");
    for (int i = 0; i < hostedServices.Count; i++)
    {
        DpwsMexService hostedService = hostedServices[i];
        Debug.Print("\tService ID: " + hostedService.ServiceID);
        Debug.Print("\tAddress: " +
            hostedService.EndpointRefs[0].Address.AbsoluteUri);
        Debug.Print("\tTypes:");
        for (int t = 0; t < hostedService.ServiceTypes.Count; ++t)
        {
            DpwsServiceType serviceType = hostedService.ServiceTypes[t];
            Debug.Print("\t\tName = " + serviceType.TypeName);
            Debug.Print("\t\tNamespace = " + serviceType.NamespaceUri);
            Debug.Print("");
        }
    }
}
```

■**注意** 您可以在本章目录的 Web Services 子目录中找到`MFMetadataGettingClientSample`项目。

#### 使用 SOAP 消息交换元数据

让我们仔细看看用于元数据交换的 SOAP 消息。客户端发送以请求设备元数据的消息看起来相当简单。您可以在清单 6-19 中看到一个示例。该消息的消息体中没有参数；标头指示目标设备的端点地址；`Action`标签指示这是一个元数据请求。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm Page 151 Wednesday, March 26, 2008 12:42 PM

第 6 章 ■ 网络编程

**151**

**清单 6-19.** *用于请求设备元数据的 SOAP 消息*

```
<?xml version='1.0' encoding='UTF-8'?>
```



```xml
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing">
<soap:Header>
<wsa:To>urn:uuid:bde0943a-0516-c8ca-80a6-000000b525ed</wsa:To>
<wsa:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</wsa:Action>
<wsa:ReplyTo>
<wsa:Address>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</wsa:Address>
</wsa:ReplyTo>
<wsa:MessageID>urn:uuid:864528bb-045a-c8ca-a007-0000001463b9</wsa:MessageID>
</soap:Header>
<soap:Body>
</soap:Body>
</soap:Envelope>
```

设备发回给客户端的包含描述信息的响应则要复杂得多（参见清单 6-20）。`RelatesTo` 标签表明这是对元数据请求消息的响应。消息体包含一个 `Metadata` 标签，其中嵌入了三个 `MetadataSection` 标签。`MetadataSection` 的 `Dialect` 参数指定了用途，例如 `ThisModel`、`ThisDevice` 或 `Relationship`。关系部分由零个或一个 `Host` 标签以及零个或多个 `Hosted` 部分组成，这些部分包含关于主机服务和托管服务的信息。

**清单 6-20.** *元数据响应*

```xml
<?xml version='1.0' encoding='UTF-8'?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
xmlns:wsdp="http://schemas.xmlsoap.org/ws/2006/02/devprof"
xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing"
xmlns:wsx="http://schemas.xmlsoap.org/ws/2004/09/mex"
xmlns:wsd="http://schemas.xmlsoap.org/ws/2005/04/discovery"
xmlns:simple2="http://schemas.sample.org/SimpleService2">
<soap:Header>
<wsa:To>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</wsa:To>
<wsa:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/GetResponse</wsa:Action>
<wsa:MessageID>urn:uuid:85fa1e49-045a-c8ca-b307-000000783a18</wsa:MessageID>
<wsa:RelatesTo>urn:uuid:864528bb-045a-c8ca-a007-0000001463b9</wsa:RelatesTo>
<wsd:AppSequence InstanceId="1196751381"
SequenceId="urn:uuid:c883e4a8-9af4-4bf4-aaaf-06394151d6c0"
MessageNumber="3"
/>
</soap:Header>
<soap:Body>
<wsx:Metadata>
<wsx:MetadataSection
Dialect="http://schemas.xmlsoap.org/ws/2006/02/devprof/ThisModel">
<wsdp:ThisModel>
<wsdp:Manufacturer>Apress, Inc.</wsdp:Manufacturer>
<wsdp:ManufacturerUrl>http://www.apress.com/</wsdp:ManufacturerUrl>
<wsdp:ModelName>MetadataProvidingModel</wsdp:ModelName>
<wsdp:ModelNumber>12345</wsdp:ModelNumber>
<wsdp:ModelUrl>http://www.apress.com/</wsdp:ModelUrl>
<wsdp:PresentationUrl>http://www.apress.com/</wsdp:PresentationUrl>
<wsdp:ModelName>MetadataProvidingModel</wsdp:ModelName>
</wsdp:ThisModel>
</wsx:MetadataSection>
<wsx:MetadataSection
Dialect="http://schemas.xmlsoap.org/ws/2006/02/devprof/ThisDevice">
<wsdp:ThisDevice>
<wsdp:FriendlyName>提供元数据的描述设备</wsdp:FriendlyName>
<wsdp:FirmwareVersion>demo</wsdp:FirmwareVersion>
<wsdp:SerialNumber>12345678</wsdp:SerialNumber>
</wsdp:ThisDevice>
</wsx:MetadataSection>
<wsx:MetadataSection
```



`Dialect="http://schemas.xmlsoap.org/ws/2006/02/devprof/Relationship"`

```
<wsdp:Relationship
Type="http://schemas.xmlsoap.org/ws/2006/02/devprof/host"
>
<wsdp:Host>
<wsa:EndpointReference>
<wsa:Address>
http://127.0.0.1:8084/cf16db78-02c9-c8ca-b37b-0000004071f6
</wsa:Address>
</wsa:EndpointReference>
<wsdp:Types>simple1:SimpleServiceType1</wsdp:Types>
<wsdp:ServiceId>
urn:uuid:cf16db78-02c9-c8ca-b37b-0000004071f6
</wsdp:ServiceId>
</wsdp:Host>
<wsdp:Hosted>
<wsa:EndpointReference>
<wsa:Address>
http://127.0.0.1:8084/ec499d62-02c9-c8ca-b7ee-0000000bf3dd
</wsa:Address>
</wsa:EndpointReference>
<wsdp:Types>simple2:SimpleServiceType2</wsdp:Types>
<wsdp:ServiceId>
urn:uuid:ec499d62-02c9-c8ca-b7ee-0000000bf3dd
</wsdp:ServiceId>
</wsdp:Hosted>
</wsdp:Relationship>
</wsx:MetadataSection>
</wsx:Metadata>
</soap:Body>
</soap:Envelope>
```

#### 控制

现在你已经能够发现并定位带有特定服务的设备，接下来你将学习如何在设备上实现服务操作，以便从客户端控制该设备。你还将了解单向请求和双向请求之间的区别。

#### 服务操作

一旦客户端定位到提供合适服务的设备，它就可以充当控制设备；它能够对受控设备施加控制。要调用设备服务上的某个操作，控制设备（客户端）会直接向服务端点发送一条控制消息。根据服务操作的不同，它可能会返回一条包含命令特定信息的响应消息。

一个服务可以提供零个或多个供客户端调用的服务操作。服务操作可以看作是一种方法调用。操作可以接受调用者的输入参数，也可以不接受；可以向调用者返回数据，也可以不返回。不返回响应消息的操作是单向请求，而提供结果的操作则是双向请求。

#### 单向请求

当你不需要远程操作调用的任何反馈和结果时，单向请求可能是最佳选择。

##### 实现服务

要实现一个提供单向操作的服务的设备，你可以使用清单 6-7 和清单 6-16 中的设备作为基础。这次，你必须在托管服务集合中添加一个可工作的服务，而不是像我们在发现示例中使用的空虚拟服务。因此，你应该从 `DpwsHostedService` 派生一个自定义服务，并将其添加到设备中，如下所示：

`Device.HostedServices.Add(new OneWayOperationService());`

你可以在自定义服务类的构造函数中初始化服务的 `ServiceTypeName`、`ServiceNamespace` 和 `ServiceID` 属性。到目前为止，具有功能性服务的设备并没有什么特别之处。

现在，你将学习如何实现一个接受一个整数参数且不向调用者返回任何内容的服务操作。

在构造函数中，你需要向设备添加一个服务操作。一个服务可以为客户端提供零个或多个操作。服务操作通过一个由命名空间和方法名称组成的限定名称来唯一描述。

```
// 添加单向服务操作
WsServiceOperation operation =
    new ServiceOperation(this.ServiceNamespace.NamespaceURI, // 命名空间
                        "MyOneWayOperation");               // 方法名称
this.ServiceOperations.Add(operation);
```

接下来，你需要实现实际的操作方法。方法名称必须与你想要提供的操作名称一致。由于当前 2.5 版本的限制，操作方法必须声明为 `public`。每个服务操作方法都有以下签名：

```
public byte[] MyOneWayOperation(WsWsaHeader header,
                                XmlReader reader)
{
    …
}
```

该方法接受 SOAP 请求的头部和一个 `XmlReader` 对象来访问消息体，然后你可以从中提取该方法的参数。DPWS 栈不使用发送到服务以调用操作的 SOAP 消息中的 body 元素。因此，你可以将服务操作的任何额外输入信息放入消息体中。清单 6-21 展示了一个假设的 SOAP 请求，用于调用我们服务上的 `MyOneWayOperation` 操作。该消息从客户端直接发送到服务端点。你可以在消息头部的 `To` 标签中看到目标传输地址。该地址由设备的 IP 地址和之前定义的服务 ID 组成。`Action` 标签指示了服务操作的限定名称。此外，我们自定义的整数参数也在消息体中传递。

**清单 6-21.** *调用 MyOneWayOperation 的 SOAP 请求*

```
<?xml version='1.0' encoding='UTF-8'?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing"
               xmlns:oneWay="http://schemas.sample.org/OneWayOperationService"
>
<soap:Header>
<wsa:To>http://169.254.2.2:8084/93252386-0724-c8ca-bd31-000000732d93</wsa:To>
<wsa:Action>
http://schemas.sample.org/OneWayOperationService/MyOneWayOperation
</wsa:Action>
<wsa:From>
<wsa:Address>urn:uuid:431e8a55-0a6a-c8ca-bc42-000000879b6c</wsa:Address>
</wsa:From>
<wsa:MessageID>urn:uuid:4330f29f-0a6a-c8ca-b037-000000757037</wsa:MessageID>
</soap:Header>
<soap:Body>
<oneWay:MyOneWayRequest>
<oneWay:A>99</oneWay:A>
</oneWay:MyOneWayRequest>
</soap:Body>
</soap:Envelope>
```

以下代码展示了一个服务操作的实现，该操作从清单 6-21 的 SOAP 请求消息体中提取整数参数。你可以通过将节点名称 `MyOneWayRequest` 和服务的命名空间 URI 传递给 `ReadStartElement` 方法，来移动到包含参数值的 XML 节点。然后，你可以使用 `ReadElementString` 方法从节点 `A` 读取参数值。`ReadElementString` 方法返回节点值的字符串表示形式。你可以使用 `DpwsExtension.dll` 程序集中的 `Convert.ToInt32` 方法从 XML 字符串中提取整数值。

```
public byte[] MyOneWayOperation(WsWsaHeader header, XmlReader reader)
{
    reader.ReadStartElement("MyOneWayRequest", this.ServiceNamespace.NamespaceURI);
    // 从 SOAP 消息体中提取参数 A
    string str = reader.ReadElementString("A", this.ServiceNamespace.NamespaceURI);
    int a = System.Ext.Convert.ToInt32(str);
    Debug.Print("MyOneWayOperation with A=" + a + " executed.");
    return null; // 无响应，因为这是一个单向操作
}
```

你应该返回 `null` 作为响应，因为该操作是单向的。

##### 实现客户端


# 排版后的内容

现在您已拥有一个提供单向操作服务的设备，我们将探讨如何实现调用该设备操作的客户端。最佳实践是将所有控制代码分离到`DpwsClient`子类中。这样，您就可以像使用应用程序中的普通本地类一样使用这个控制器类，从而隐藏所有远程处理细节。例如，调用控制器类上的方法将生成一条 SOAP 消息，将其发送到服务端点，并在服务设备上调用该方法。您甚至可以实现内部调用服务端点 get 和 set 方法的属性。

要使用服务，您需要获取服务端点的传输地址。因此，您需要定义搜索条件，并探测具有特定服务的设备。

例如，提供单向操作的服务属于自定义类型`OneWayOperationServiceType`。由于您正在寻找具有`OneWayOperationServiceType`服务的设备，因此需要探测此服务类型，以返回所有拥有该服务的已连接设备。接下来，您需要获取第一个设备的传输地址，并请求该设备的元数据。收到元数据后，您需要找到所需的`OneWayOperationServiceType`服务。此时，您已知发现的设备具有`OneWayOperationServiceType`服务，但需要找到该服务（设备可能拥有多个服务）。因此，您需要检查主机服务和托管服务的元数据。找到所需服务后，您需要记住服务传输地址（设备 IP 地址后跟服务 ID），并在创建可用的控制器对象时将其传递给自定义服务控制器的构造函数。清单 6-22 中的静态`FindFirst`方法采用了这种方法，并提供了一个可重用的类，用于在远程设备上找到合适的服务时获取服务的传输地址。`FindFirst`方法接受要查找的服务的类型名称和命名空间 URI。

**清单 6-22.** *获取第一个可用设备的传输地址*

```csharp
using System;
using Microsoft.SPOT;
using Dpws.Client;
using Dpws.Client.Discovery;

namespace MFOneWayOperationClientSample
{
    public class MyClient : DpwsClient
    {
        /// <summary>
        /// 查找托管由类型和命名空间标识的服务的设备。
        /// 返回第一个匹配服务的传输地址。
        /// </summary>
        public string FindFirst(string serviceTypeName, string namespaceUri)
        {
            if (serviceTypeName == null)
                throw new ArgumentNullException();
            if (namespaceUri == null)
                throw new ArgumentNullException();

            Debug.Print("正在发现服务设备...");

            // 定义搜索条件
            DpwsServiceType serviceType = new DpwsServiceType(serviceTypeName,
                                                              namespaceUri);
            DpwsServiceTypes filters = new DpwsServiceTypes();
            filters.Add(serviceType);

            // 探测设备
            DpwsServiceDescriptions probeMatches =
                this.DiscoveryClient.Probe(filters);
            if (probeMatches != null && probeMatches.Count > 0)
            {
                // 记住第一个设备的传输地址
                string deviceTransportAddress = probeMatches[0].XAddrs[0];

                // 请求元数据以获取所需服务及其 ID
                DpwsMexClient mexClient = new DpwsMexClient();
                DpwsMetadata metadata = mexClient.Get(deviceTransportAddress);

                // 检查主机服务
                DpwsMexService host = metadata.Relationship.Host;
                if (host != null) // 存在主机服务
                {
                    if (host.ServiceTypes[serviceTypeName] != null)
                        return host.EndpointRefs[0].Address.AbsoluteUri;
                }

                // 检查托管服务
                DpwsMexServices hostedServices =
                    metadata.Relationship.HostedServices;
                if (hostedServices != null)
                {
                    for(int i = 0; i < hostedServices.Count; ++i)
                    {
                        // ... (代码继续)
                    }
                }
            }
        }
    }
}
```


```csharp
DpwsMexService hostedService = hostedServices[i];
if (hostedService.ServiceTypes[serviceTypeName] != null)
{
    return
        hostedService.EndpointRefs[0].Address.AbsoluteUri;
}
```

```csharp
Debug.Print("No service found.");
return null;
```

这个静态的 `FindFirst` 方法将返回目标服务的传输地址，你可以通过将该传输地址传递给控制器的构造函数来创建一个 `OneWayOperationServiceController` 对象。你可以通过调用控制器的 `MyOneWayOperation` 方法来调用服务上的实际操作。该方法（见清单 6-23）将向服务端点发送一个 SOAP 请求，以使用 `MFDpwsClient.dll` 程序集中 `Dpws.Client.Transport.DpwsHttpClient` 类的 `SendRequest` 方法在客户端上调用该操作。该方法接受一个包含 SOAP 消息的字节缓冲区以及目标服务的传输地址。此外，它还接受一个标志，指示该方法是否应等待结果。将 `isOneWay` 参数设置为 `true` 将在请求发送后立即关闭 HTTP 会话，而不等待任何响应。应将 `isChunked` 参数设置为 `false`。目标服务的传输地址是通过 `FindFirst` 方法（见清单 6-22）获取的，并在创建控制器时传递给了控制器的构造函数。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm Page 158 Wednesday, March 26, 2008 12:42 PM

**158** 第 6 章 ■ 网络通信

**清单 6-23.** *使用单向请求调用服务操作*

```csharp
public void MyOneWayOperation(int a)
{
    // 创建 HttpClient 并发送请求
    Debug.Print("Sending Request:");
    byte[] request = BuildMyOneWayRequest(a);
    Debug.Print(new string(Encoding.UTF8.GetChars(request)));
    DpwsHttpClient httpClient = new DpwsHttpClient();
    httpClient.SendRequest(request, // soap 消息
                          this.serviceTransportAddress,
                          true, // 是否为单向？
                          false // 是否为分块？
                          );
}
```

SOAP 请求消息是在 `BuildMyOneWayRequest` 方法中构建的。要调用服务上的 `MyOneWayOperation` 方法，你需要构建一个类似于清单 6-21 中的请求消息。清单 6-24 演示了如何以编程方式构建 SOAP 请求消息。

**清单 6-24.** *构建 SOAP 消息*

```csharp
private byte[] BuildMyOneWayRequest(int a)
{
    MemoryStream soapStream = new MemoryStream();
    XmlWriter xmlWriter = XmlWriter.Create(soapStream);
    // 写入处理指令和根元素
    xmlWriter.WriteProcessingInstruction("xml", "version='1.0' encoding='UTF-8'");
    xmlWriter.WriteStartElement("soap", "Envelope",
                                WsWellKnownUri.SoapNamespaceUri);
    // 写入命名空间
    xmlWriter.WriteAttributeString("xmlns", "wsa", null,
                                   WsWellKnownUri.WsaNamespaceUri);
    // 写入我们的命名空间
    xmlWriter.WriteAttributeString("xmlns", c_namespacePrefix, null, c_namespaceUri);
    // 写入标头
    xmlWriter.WriteStartElement("soap", "Header", null);
    xmlWriter.WriteStartElement("wsa", "To", null);
    xmlWriter.WriteString(this.serviceTransportAddress);
    xmlWriter.WriteEndElement(); // 结束 To
    // Action 指示要执行的所需操作
    xmlWriter.WriteStartElement("wsa", "Action", null);
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm Page 159 Wednesday, March 26, 2008 12:42 PM

第 6 章 ■ 网络通信 **159**

```csharp
    xmlWriter.WriteString(c_namespaceUri + "/" + "MyOneWayOperation");
    xmlWriter.WriteEndElement(); // 结束 Action
    xmlWriter.WriteStartElement("wsa", "From", null);
    xmlWriter.WriteStartElement("wsa", "Address", null);
    xmlWriter.WriteString(this.EndpointAddress); // 客户端端点地址
    xmlWriter.WriteEndElement(); // 结束 Address
    xmlWriter.WriteEndElement(); // 结束 From
    xmlWriter.WriteStartElement("wsa", "MessageID", null);
    xmlWriter.WriteString("urn:uuid:" + Guid.NewGuid());
    xmlWriter.WriteEndElement(); // 结束 MessageID
    xmlWriter.WriteEndElement(); // 结束 Header
    // 写入正文
    xmlWriter.WriteStartElement("soap", "Body", null);
    // 这是我们的数据容器
```


```csharp
xmlWriter.WriteStartElement(c_namespacePrefix, "MyOneWayRequest", null);

// 实际参数值
xmlWriter.WriteStartElement(c_namespacePrefix, "A", null);
xmlWriter.WriteString(a.ToString());
xmlWriter.WriteEndElement(); // 结束 A
xmlWriter.WriteEndElement(); // 结束 MyOneWayRequest
xmlWriter.WriteEndElement(); // 结束 Body
xmlWriter.WriteEndElement();

// 创建返回缓冲区并关闭写入器
xmlWriter.Flush();
byte[] soapBuffer = soapStream.ToArray();
xmlWriter.Close();
return soapBuffer;
}
```

#### 双向请求

双向请求与单向请求类似，但双向操作的方法*必须*返回一个包含调用方结果信息的有效 SOAP 消息。

清单 6-25 展示了一个接受两个整数参数并返回它们商的操作。提取两个参数的方式与之前的单向操作相同。

**清单 6-25.** *一个接受两个整数并返回商的双向操作*

```csharp
public byte[] MyTwoWayOperation(WsWsaHeader header, XmlReader reader)
{
    reader.ReadStartElement("MyTwoWayRequest", this.ServiceNamespace.NamespaceURI);

    // 从 SOAP 消息体中提取参数 A
    string strA = reader.ReadElementString("A", this.ServiceNamespace.NamespaceURI);
    int a = System.Ext.Convert.ToInt32(strA);

    // 从 SOAP 消息体中提取参数 B
    string strB = reader.ReadElementString("B", this.ServiceNamespace.NamespaceURI);
    int b = System.Ext.Convert.ToInt32(strB);

    Debug.Print("MyTwoWayOperation with A=" + a + " / B=" + b + " executed.");
    int quotient = a / b;
    Debug.Print("Operation returns " + quotient + ".");

    return BuildMyTwoWayResponse(header, quotient);
}
```

该方法返回一个使用 `BuildMyTwoWayReponse` 方法（见清单 6-26）构建的 SOAP 响应消息。`BuildMyTwoWayReponse` 方法接受要返回给调用方的商值以及请求消息的消息头。你需要拥有请求消息的消息头，因为它包含要插入到 `RelatesTo` 标签中的请求消息 ID，以便调用方知道这是对其请求的响应。此外，`To` 标签将获取请求 `From` 标签的值，以将响应路由回发送方。你可以为操作响应的 `Action` 标签设置任意值，因为 DPWS 堆栈会忽略它，而 `RelatesTo` 值已经指明了来源。在清单 6-27 中，你可以看到一个响应消息的示例。

**清单 6-26.** *构建 SOAP 响应*

```csharp
public byte[] BuildMyTwoWayResponse(WsWsaHeader header, int quotient)
{
    MemoryStream soapStream = new MemoryStream();
    XmlWriter xmlWriter = XmlWriter.Create(soapStream);

    // 写入处理指令和根元素
    xmlWriter.WriteProcessingInstruction("xml", "version='1.0' encoding='UTF-8'");
    xmlWriter.WriteStartElement("soap", "Envelope",
        WsWellKnownUri.SoapNamespaceUri);

    // 写入命名空间
    xmlWriter.WriteAttributeString("xmlns", "wsa", null,
        WsWellKnownUri.WsaNamespaceUri);
    xmlWriter.WriteAttributeString("xmlns", "twoWay", null, c_namespaceUri);

    // 写入消息头
    xmlWriter.WriteStartElement("soap", "Header", null);
    xmlWriter.WriteStartElement("wsa", "To", null);
    xmlWriter.WriteString(header.From.Address.AbsoluteUri);
    xmlWriter.WriteEndElement();

    xmlWriter.WriteStartElement("wsa", "Action", null);
    xmlWriter.WriteString(c_namespaceUri + "/TwoWayOperationResponse");
    xmlWriter.WriteEndElement();

    xmlWriter.WriteStartElement("wsa", "RelatesTo", null);
    xmlWriter.WriteString(header.MessageID);
    xmlWriter.WriteEndElement(); // 结束 RelatesTo

    xmlWriter.WriteStartElement("wsa", "MessageID", null);
    xmlWriter.WriteString("urn:uuid:" + Guid.NewGuid());
    xmlWriter.WriteEndElement(); // 结束 MessageID

    xmlWriter.WriteEndElement(); // 结束 Header
}
```



```csharp
xmlWriter.WriteStartElement("soap", "Body", null);
xmlWriter.WriteStartElement("twoWay", "MyTwoWayResponse", null);
xmlWriter.WriteStartElement("twoWay", "Quotient", null);
xmlWriter.WriteString(quotient.ToString());
xmlWriter.WriteEndElement(); // 结束 Quotient
xmlWriter.WriteEndElement(); // 结束 MyTwoWayResponse
xmlWriter.WriteEndElement(); // 结束 Body
xmlWriter.WriteEndElement();

// 创建返回缓冲区并关闭写入器
xmlWriter.Flush();
byte[] soapBuffer = soapStream.ToArray();
xmlWriter.Close();
return soapBuffer;
```

**清单 6-27.** *一个 SOAP 响应示例*

```xml
<?xml version='1.0' encoding='UTF-8'?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing"
               xmlns:twoWay="http://schemas.sample.org/TwoWayOperationService">
  <soap:Header>
    <wsa:To>urn:uuid:f888d660-0c33-c8ca-b05b-000000270d0d</wsa:To>
    <wsa:Action>http://schemas.sample.org/TwoWayOperationService/TwoWayOperationResponse</wsa:Action>
    <wsa:RelatesTo>urn:uuid:f89a159f-0c33-c8ca-a738-000000d9e738</wsa:RelatesTo>
    <wsa:MessageID>urn:uuid:f875bf65-0c33-c8ca-b19b-00000046666e</wsa:MessageID>
  </soap:Header>
  <soap:Body>
    <twoWay:MyTwoWayResponse>
      <twoWay:Quotient>5</twoWay:Quotient>
    </twoWay:MyTwoWayResponse>
  </soap:Body>
</soap:Envelope>
```

在调用双向操作的客户端上，使用 `DpwsHttpClient` 的 `SendRequest` 方法时，必须指明这是一个双向操作。为此，可以将 `isOneWay` 参数设置为 `false`（参见清单 6-28），这会使客户端等待响应，并保持 HTTP 会话处于活动状态，直到响应传输完成。将 `isOneWay` 参数设置为 `false` 非常重要；如果不这样做，`SendRequest` 每次都会返回 `null`。

**清单 6-28.** *调用双向操作并解析响应*

```csharp
public int MyTwoWayOperation(int a, int b)
{
    // 创建 HttpClient 并发送请求
    Debug.Print("发送请求:");
    byte[] request = BuildMyTwoWayRequest(a, b);
    Debug.Print(new string(Encoding.UTF8.GetChars(request)));

    DpwsHttpClient httpClient = new DpwsHttpClient();
    DpwsSoapResponse response =
        httpClient.SendRequest(request, // soap 消息
                               this.serviceTransportAddress,
                               false, // 是否为单向？
                               false  // 是否为分块？
                              );

    if (response == null)
        throw new InvalidOperationException("双向响应为空。");

    try
    {
        return ParseTwoWayResponse(response.Reader);
    }
    finally
    {
        response.Reader.Close();
    }
}
```

#### 处理错误

有时，您可能需要通知操作的调用方，方法执行过程中发生了错误。对于本地方法，一旦发生错误就会抛出异常。DPWS 规范使用错误（fault）来进行错误处理。错误由以下四个文本属性描述：

- Code（代码）
- Subcode（子代码）
- Reason（原因）
- Detail（详细信息）

通过向双向请求的发送方返回一个 SOAP 响应来指示错误，该响应的头部中 `Action` 标签被设置为 `http://schemas.xmlsoap.org/ws/2004/08/addressing/fault`，而不是特定于操作的响应。

例如，如果您尝试调用服务上不存在的操作，您将收到类似清单 6-29 所示的错误消息。

**清单 6-29.** *一个错误响应示例*

```xml
<?xml version='1.0' encoding='UTF-8'?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope"
               xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing">
```



`xmlns:Ws[="http://schemas.xmlsoap.org/ws/2006/02/devprof"](http://schemas.xmlsoap.org/ws/2006/02/devprof)`

```
<soap:Header>
  <wsa:To>urn:schemas-xmlsoap-org:ws:2004:08:fault</wsa:To>
  <wsa:Action>http://schemas.xmlsoap.org/ws/2004/08/addressing/fault</wsa:Action>
  <wsa:RelatesTo>urn:uuid:27561cba-0c41-c8ca-8662-000000ddc662</wsa:RelatesTo>
  <wsa:MessageID>urn:uuid:27455d7e-0c41-c8ca-8a6d-0000003fc392</wsa:MessageID>
</soap:Header>
<soap:Body>
  <wsa:Fault>
    <wsa:Code>
      <wsa:Value>soap:Sender</wsa:Value>
      <wsa:Subcode>
        <wsa:Value>wsa:DestinationUnreachable</wsa:Value>
      </wsa:Subcode>
    </wsa:Code>
    <wsa:Reason>
      <wsa:Text lang="en">
        无法确定到达 WS-Addressing To 所定义的目标角色的路由。
      </wsa:Text>
    </wsa:Reason>
    <Ws:Detail>
    </Ws:Detail>
  </wsa:Fault>
</soap:Body>
</soap:Envelope>
```

#### 指示故障条件

如果在执行服务操作期间发生错误，你需要通过返回故障响应（而非正常响应）来向调用方指示错误情况。你可以从头开始构建 SOAP 故障响应消息，但 .NET Micro Framework 提供了 `WsFaultException` 类来为你完成此操作。

`WsFaultException` 使你能够通过指定故障类型和故障消息来创建并返回故障。

你可以使用以下代码返回故障响应：

```
throw new WsFaultException(header, WsFaultType.Exception, "在此处描述详细信息。");
```

`WsFaultException` 构造函数接受先前请求的消息头，以便它能够构建恰好针对此请求的响应。此外，你需要指定异常类型和详细描述。`WsFaultType` 枚举允许你指定以下异常类型之一：

- `Exception`
- `ArgumentException`
- `ArgumentNullException`
- `InvalidOperationException`
- `XmlException`

此枚举还包含一些前面未提及的其他故障类型，这些类型由 DPWS 堆栈内部使用，用于指示寻址和事件处理故障。

清单 6-30 展示了来自清单 6-25 的双向操作方法，并增加了故障处理。该方法检测输入参数是否缺失，并在调用方尝试除以零时返回故障响应。

**清单 6-30.** *具有故障处理的服务操作*

```
public byte[] MyTwoWayOperation(WsWsaHeader header, XmlReader reader)
{
  try
  {
    reader.ReadStartElement("MyTwoWayRequest",
      this.ServiceNamespace.NamespaceURI);
    // 从 SOAP 消息体中提取参数 A
    string strA = reader.ReadElementString("A",
      this.ServiceNamespace.NamespaceURI);
    int a = System.Ext.Convert.ToInt32(strA);
    // 从 SOAP 消息体中提取参数 B
    string strB = reader.ReadElementString("B",
      this.ServiceNamespace.NamespaceURI);
    int b = System.Ext.Convert.ToInt32(strB);
    if (b == 0)
      throw new WsFaultException(header, WsFaultType.ArgumentException,
        "除数为零。参数 B 不能为零。");
    Debug.Print("MyTwoWayOperation 已执行，A=" + a + " / B=" + b + "。");
    int quotient = a / b;
    Debug.Print("操作返回 " + quotient + "。");
    return BuildMyTwoWayResponse(header, quotient);
  }
  catch (XmlException ex)
  {
    throw new WsFaultException(header, WsFaultType.XmlException, ex.Message);
  }
  catch (WsFaultException)
  {
    throw; // 重新抛出故障异常，保持原样
  }
  catch (Exception ex) // 所有其他异常类型
  {
    throw new WsFaultException(header, WsFaultType.Exception, ex.Message);
  }
}
```

在双向服务操作中抛出的所有 `WsFaultException` 实例都将返回给该方法的远程调用方（客户端）。



列表中的第一个异常处理程序捕获所有 `XmlException` 实例，然后向调用方返回一个包含异常消息的 XML 错误。第二个处理程序捕获方法中已抛出的 `WsFaultException` 对象，例如当 `b` 参数为零时。最后一个处理程序捕获所有其他异常类型，并返回一个包含异常消息的错误。如果你想提供比异常消息更多的信息，可以使用 `ToString` 获取更多信息，并将其传递给 `WsFaultException` 构造函数。

#### 检测和处理错误

一旦客户端收到响应消息，它需要检查该消息是否为错误响应。对于错误消息，SOAP 消息头中的 `Action` 标签的值为 `http://schemas.xmlsoap.org/ws/2004/08/addressing/fault`。`Subcode` 标签指示错误类型，你可以用它来获取异常类型。`Reason` 标签根据错误类型提供描述，而 `Detail` 标签包含自定义的错误描述，你可以将其传递给 `RaiseFault` 方法。

例如，假设一个服务操作返回一个使用以下代码构建的错误响应：

```
throw new WsFaultException(header, WsFaultType.ArgumentException,
"Division by zero. Argument B must not be zero.");
```

你将通过错误响应获得以下信息：

- **Code**：`soap:Receiver`
- **Subcode**：`Ws:ArgumentException`
- **Reason**：提供给方法的参数之一无效。
- **Detail**：除零错误。参数 B 不能为零。

建议检测错误然后抛出异常，因为这是在 .NET 平台上处理错误的常见方式。这意味着客户端调用服务设备上的远程操作。如果在执行服务方法期间发生错误，服务会向调用方返回一个错误响应。客户端检测响应中的错误并（在客户端）抛出异常。这种方法允许你在应用程序中像调用本地方法一样调用远程方法。

清单 6-31 中的代码展示了可重用的 `CheckFaultResponse` 方法，该方法允许你检查响应是否为错误响应。如果发生错误，此方法会抛出异常。异常消息包含错误原因、详细信息以及子代码中指示的异常类型。你需要调用 `CheckFaultResponse` 方法，并在从 `DpwsHttpClient` 类的 `SendRequest` 方法收到 `DpwsSoapResponse` 响应后立即将响应传递给它。

### 清单 6-31. 用于检查响应是否为错误的可重用方法

```
private void CheckFaultResponse(DpwsSoapResponse response)
{
    if (response == null)
        throw new Exception("Response was null.");

    // 检查是否为错误消息
    if (response.Header.Action ==
        "http://schemas.xmlsoap.org/ws/2004/08/addressing/fault")
    {
        // 解析错误消息
        response.Reader.ReadStartElement("Fault", WsWellKnownUri.WsaNamespaceUri);
        response.Reader.ReadStartElement("Code", WsWellKnownUri.WsaNamespaceUri);
        string code = response.Reader.ReadElementString("Value",
            WsWellKnownUri.WsaNamespaceUri);
        response.Reader.ReadStartElement("Subcode", WsWellKnownUri.WsaNamespaceUri);
        string subcode = response.Reader.ReadElementString("Value",
            WsWellKnownUri.WsaNamespaceUri);
        response.Reader.ReadEndElement();
        response.Reader.ReadEndElement();
        response.Reader.ReadStartElement("Reason", WsWellKnownUri.WsaNamespaceUri);
        string reason = response.Reader.ReadElementString("Text",
            WsWellKnownUri.WsaNamespaceUri);
        response.Reader.ReadEndElement();
        string detail = response.Reader.ReadElementString("Detail",
            WsWellKnownUri.WsdpNamespaceUri);

        Debug.Print("收到错误响应：");
        Debug.Print("Code: " + code);
        Debug.Print("Subcode: " + subcode);
        Debug.Print("Reason: " + reason);
        Debug.Print("Detail: " + detail);
    }
}
```



```csharp
string exceptionMessage = reason + "\n" + detail +
    "\nCode: " + code +
    "\nSubcode: " + subcode;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm 第 167 页 2008 年 3 月 26 日星期三 12:42

# 第 6 章 ■ 网络

**167**

```csharp
// 根据子代码抛出异常
switch (subcode)
{
    case "Ws:Exception":
        throw new Exception(exceptionMessage);
    case "Ws:ArgumentException":
        throw new ArgumentException(exceptionMessage);
    case "Ws:ArgumentNullException":
        throw new ArgumentNullException(exceptionMessage);
    case "Ws:InvalidOperationException":
        throw new InvalidOperationException(exceptionMessage);
    case "Ws:XmlException":
        throw new XmlException(exceptionMessage);
    default:
        throw new Exception(exceptionMessage);
}
```

### 事件

DPWS 标准定义了一种事件机制，允许设备向已订阅特定事件的通知客户端发送通知。DPWS 事件机制可与 .NET Framework 中的事件相类比，即一个或多个客户端可以订阅一个事件。DPWS 事件机制提供了一种异步通知机制，例如，允许打印机设备通知客户端纸张已用完或打印作业已完成，或者使便携式电池供电设备能够通知客户端其电池电量不足。

事件通知与控制消息一样，仅仅是 SOAP 消息。客户端提供一个端点事件处理方法，该方法类似于服务操作端点。事件通知作为单向消息发送，因此事件处理程序不会返回响应。使用 DPWS 事件机制，客户端（称为事件接收器）需要注册对接收来自服务（事件源）的事件（通知）消息的兴趣（即订阅）。订阅由事件源提供给事件接收器，并且可能随时间过期，但事件接收器可以续订订阅。DPWS 标准提供了三个内置操作来管理事件订阅：`Subscribe`、`Renew` 和 `Unsubscribe`。还有 `GetStatus` 操作用于查询事件订阅的状态。如果订阅有效且未过期，您将收到一条响应消息。

如果事件源意外终止订阅，事件源应向客户端发送一条 `Subscription End` SOAP 消息。如果事件订阅过期，则不会发送此消息。

#### 在设备上实现事件源

要在服务上添加事件源，您需要创建一个 `DpwsWseEventSource` 对象，并使用前缀、命名空间和事件名称对其进行描述。与操作一样，事件名称是客户端事件处理方法的名称。您必须将 `DpwsWseEndpoint` 对象添加到服务的 `EventSources` 集合中。一个合适的添加位置是服务的构造函数（参见清单 6-32）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm 第 168 页 2008 年 3 月 26 日星期三 12:42

**168** 第 6 章 ■ 网络

**清单 6-32.** *添加事件源*

```csharp
DpwsWseEventSource eventSource =
    new DpwsWseEventSource(this.ServiceNamespace.Prefix,
                           this.ServiceNamespace.NamespaceURI,
                           "SimpleEvent"); // 事件名称
this.EventSources.Add(eventSource);
```

接下来，您需要实现一个触发事件的方法。为了针对特定事件源触发事件，您需要拥有一个事件源实例。您可以在构造函数中将其添加到事件源集合时记住该实例，或者通过事件名称从事件源集合中获取它。订阅管理器提供了一个触发事件的方法。该方法接受触发事件的服务的实例、一个事件源以及用于事件通知消息的 SOAP 消息头和消息体。您负责构建可能包含其他参数的消息体。清单 6-33 中的代码展示了一个触发带有整数参数的事件的方法示例。

**清单 6-33.** *触发事件*

```csharp
public void FireSimpleEvent(int a)
{
    DpwsWseEventSource eventSource = this.EventSources["SimpleEvent"];
    WsWsaHeader header = new WsWsaHeader(c_namespaceUri + "/SimpleEvent", null, null, null, null, null);
    Device.SubscriptionManager.FireEvent(this, // 托管服务
                                         eventSource,
                                         header,
                                         BuildSimpleEventMessageBody(a)
                                        );
    Debug.Print("Simple event was fired with param a=" + a + ".");
}
```

事件通知 SOAP 消息看起来类似于控制消息。它可以像调用服务操作一样，向事件处理程序（事件接收器）提供参数（参见清单 6-34）。唯一的区别是事件通知可以发送给多个事件接收器。

**清单 6-34.** *构建包含参数的 SOAP 事件消息体*

```csharp
private string BuildSimpleEventMessageBody(int a)
{
    return "<evnt:SimpleEvent xmlns:evnt='" + c_namespaceUri + "'>" +
           "<evnt:A>" + a + "</evnt:A>" +
           "</evnt:SimpleEvent>";
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm 第 169 页 2008 年 3 月 26 日星期三 12:42

**169** 第 6 章 ■ 网络

#### 在客户端上实现事件接收器

在本节中，您将学习如何在客户端实现事件处理程序以及如何订阅事件。

要在开发 PC 的模拟器上使用服务和客户端测试事件场景，您需要在客户端的构造函数中将客户端的 `IgnoreRequestFromThisIP` 属性设置为 `false`。否则，客户端将忽略来自同一台 PC 上设备的事件通知。

接下来，您需要在客户端的构造函数中注册事件处理方法（参见清单 6-35），就像在设备上注册服务操作一样。事件接收器由前缀、命名空间和事件名称描述。事件名称必须与事件处理方法的方法名称相同。

**清单 6-35.** *注册事件接收器*

```csharp
this.ServiceOperations.Add(
    new WsServiceOperation(c_namespaceUri, // 命名空间
                           "SimpleEvent") // 事件（方法）名称
);
```

接下来，您需要订阅一个事件（参见清单 6-36）。事件客户端提供了一个 `Subscribe` 方法来执行此操作。该方法接受一个订阅类型，该类型由命名空间前缀、命名空间和事件名称组成。此外，它还接受事件源的传输地址和事件接收器的地址。您还可以指定过期时间和事件标识符，或者如果订阅永不过期，则可以为 `expires` 参数指定 `null`。对于事件标识符，如果您只有一个事件并且不需要区分多个事件，则可以传递 `null`。

**清单 6-36.** *订阅事件*

```csharp
DpwsServiceType subscriptionType = new DpwsServiceType("SimpleEvent", c_namespaceUri);
DpwsSubscribeRequest request =
    new DpwsSubscribeRequest(subscriptionType,          // 订阅类型
                             serviceTransportAddress,   // 事件源地址
                             this.TransportAddress,     // 通知目标地址
                             null,                      // 过期时间
                             null                       // 事件标识符
                            );
this.EventingClient.Subscribe(request);
```

`expires` 参数以 `PYMDTHMS` 格式的字符串形式接受。它必须以 "P" 开头。例如，值 `PT1H` 指定订阅在一小时后过期。对于 DPWS 规范，.NET Micro Framework DPWS 堆栈仅支持相对持续时间，不支持绝对过期时间。

除了 `Subscribe` 方法之外，事件客户端还提供了 `Renew`、`Unsubscribe` 和 `GetStatus` 方法。`Subscribe` 方法返回一个包含订阅 ID 的 `DpwsSubscribeResponse` 对象。在续订或取消订阅时，您需要使用此信息来标识您的订阅。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm 第 170 页 2008 年 3 月 26 日星期三 12:42

**170** 第 6 章 ■ 网络



实际的事件处理方法看起来像服务操作方法。它具有相同类型的签名，并且你可以像处理服务操作一样，从 SOAP 消息体中提取输入参数。事件处理程序应始终返回一个空字节数组（`new byte[0]`），因为事件处理程序不提供响应。你**不能**返回 `null`，因为这将导致当前 2.5 DPWS 堆栈版本出错。

```
private byte[] SimpleEvent(WsWsaHeader header, XmlReader reader)
{
    reader.ReadStartElement("SimpleEvent", c_namespaceUri);
    // 从 SOAP 消息体中提取参数 Quotient
    string str = reader.ReadElementString("A", c_namespaceUri);
    int a = System.Ext.Convert.ToInt32(str);
    Debug.Print("Simple event notification was received with A=" +
        a + ".");
    // 事件处理程序不提供响应（但不要返回 null）。
    return new byte[0];
}
```

`DpwsClient` 类为订阅结束事件（`SubscriptionEndEvent`）提供了一个事件处理程序。

### 了解更多关于 DPWS 的信息

使用以下资源来了解更多关于 DPWS 的信息：

- *DPWS*：[`specs.xmlsoap.org/ws/2006/02/devprof`](http://specs.xmlsoap.org/ws/2006/02/devprof)
- *WS-Discovery*：[`schemas.xmlsoap.org/ws/2005/04/discovery`](http://schemas.xmlsoap.org/ws/2005/04/discovery)
- *WS-MetadataExchange*：[`schemas.xmlsoap.org/ws/2004/09/mex`](http://schemas.xmlsoap.org/ws/2004/09/mex)
- *WS-Addressing*：[www.w3.org/Submission/ws-addressing](http://www.w3.org/Submission/ws-addressing)
- *WS-Eventing*：[www.w3.org/Submission/WS-Eventing](http://www.w3.org/Submission/WS-Eventing)
- *设备上的 Web Services*：[`msdn2.microsoft.com/en-us/library/aa826001.aspx`](http://msdn2.microsoft.com/en-us/library/aa826001.aspx)

### 总结

在本章中，你学到了很多关于网络的知识。

前半部分涵盖了底层套接字编程，并演示了如何编写客户端和服务器，以及如何让它们通过基于连接的 TCP/IP 和无连接的 UDP 进行通信。它还展示了如何获取设备网络能力的信息以及如何以编程方式配置设备。

后半部分探讨了设备上的 Web Services。你了解了 DPWS 堆栈的工作原理，如何使用 .NET Micro Framework 构建一个向客户端提供服务的设备，以及客户端如何使用设备的服务。本章定义了逻辑地址和物理地址，以及主机服务与托管服务之间的区别。它还涵盖了设备的动态发现和检测新可用设备。你现在知道了如何探测设备、解析设备以及交换元数据。你还了解了控制和事件的工作方式，以及如何使用 .NET Micro Framework 实现它们。现在，你已经准备好使用这项前景广阔的技术来构建复杂的通信场景。

下一章将描述并比较各种无线通信技术。你将学习如何无线使用以太网网络，并了解更多关于其他无线通信方法的知识。

[www.it-ebooks.info](http://www.it-ebooks.info/)

---

## 第 7 章：无线通信

如果微控制器需要与 PC、PDA、其他微控制器或传感器等其他设备进行无线通信，无线 LAN、蓝牙、Z-Wave 以及较新的 ZigBee 是可用于实现这种通信的四种主要技术。这些技术中最适合哪一种取决于你的应用，因为所有技术都是为了特定目的而构思并针对其进行了优化的。

在上一章中，你学习了如何编写网络应用程序。你可以利用这些知识来处理无线 LAN 通信。本章将向你展示如何使用原始设备制造商（OEM）模块为你的 .NET Micro Framework 硬件添加无线功能。在本章末尾，我将比较这些技术，以帮助你决定哪种技术最适合你的应用。

### 无线 LAN

无线局域网（WLAN）是有线以太网 LAN 技术的无线版本；该技术也称为 Wi-Fi（Wireless Fidelity）。WLAN 由 IEEE 802.11 系列的行业标准定义，其中 IEEE 802.11b 子类型最为常用。

IEEE 802.11b 在 2.4 GHz 频率上传输，带宽高达每秒 11 兆比特。商用设备在开阔的室外区域覆盖范围可达 100 米，通过外部天线可增加到 300 米。WLAN 是一种通用标准，目前在许多 PDA、笔记本电脑和 PC 上得到支持。由于传输速度高，WLAN 是 PC 网络、无线互联网和视频流等应用的最佳选择。

为了能够在 .NET Micro Framework 设备上使用 WLAN，WLAN 必须集成在设备上。你可以在第 2 章中找到有关可用设备及其功能的更多信息。

WLAN 的编程方式与通过以太网 LAN 进行网络编程的方式相同——即使用网络套接字。因此，请参阅第 6 章（网络）以获取更多信息。

> **注意** 在很长一段时间内，Digi Connect 设备是唯一支持网络的设备。Digi Connect 设备使用由 Digi 实现的内置 TCP/IP 堆栈来提供网络支持。当时，网络编程是通过 .NET Micro Framework 基类库中的类和方法完成的，这些类和方法在底层使用 Digi 堆栈的服务。然而，微软为 .NET Micro Framework 实现了自己的 TCP/IP 堆栈，该堆栈自 .NET Micro Framework 2.5 固件起可用并内置于其中。自那以后，将有更多支持（无线）网络的平台出现。

### 蓝牙

蓝牙技术源于爱立信公司 1994 年的一项研究，该研究旨在寻找电缆连接的替代方案。由于研究结果，爱立信、诺基亚、IBM、东芝和英特尔等公司将该规范采纳为行业标准 IEEE 802.15.2。

其名称来源于丹麦维京国王哈拉尔·蓝牙（Harald Blatand，英文为“Bluetooth”），他在 10 世纪几乎统一了整个斯堪的纳维亚半岛。蓝牙这个名字是为了纪念斯堪的纳维亚半岛在开发过程中的高度参与。此外，它也寄托了有朝一日所有移动设备都能统一并相互通信的希望。

蓝牙技术被开发为一种廉价的电缆替代方案，用于连接移动和固定设备。大量手机、PDA 和一些笔记本电脑已经集成了蓝牙。此外，通过 USB 蓝牙模块，可以简单且廉价地为 PC 或笔记本电脑改造此技术。

与 WLAN 一样，IEEE 802.15.2 在 2.4 GHz 频率上发送数据。蓝牙 1.0、1.0B、1.1 和 1.2 版本的有效净传输速率为每秒 730 千比特，而具有增强数据速率（EDR）传输的蓝牙 2.1 版本的有效净传输速率高达每秒 2.1 兆比特。具有 EDR 的 2.1 版本与早期版本向后兼容。



### 蓝牙

蓝牙标准规定了设备如何相互发现并建立连接，以及如何执行数据通信并确保其安全。蓝牙设备分为三个功率等级，对应三种不同的发送距离和功耗率，如表 7-1 所示。

**表 7-1.** *蓝牙功率等级*

| 类型 | 发送距离 | 发送功率 |
|------|----------|----------|
| 3 类设备 | 10 米 | 1 毫瓦 (mW) |
| 2 类设备 | 20 米 | 2 mW |
| 1 类设备 | 100 米 | 100 mW |

蓝牙定义了多种配置文件；每种配置文件描述了设备的不同预期用途或不同特性。因此，有用于访问打印机的配置文件、用于耳机的配置文件、用于串行数据交换的配置文件，以及更多其他配置文件。

.NET Micro Framework 不直接支持蓝牙。然而，市面上有几种蓝牙-串行适配器，可作为 OEM 模块提供。这些模块连接到设备的串行端口，并将所有串行数据通过无线方式转发。

此外，还有一些用于与 `SPI` 或 `I2C` 总线接口的模块。

这些模块大多是被动模块（接收方）；换句话说，它们无法检测其他设备，也无法发起连接。这些模块只能被其他设备检测到，并由其他设备发起连接。此外，这些适配器仅支持串行端口配置文件（`SPP`）。

要配置此类蓝牙适配器，有两种方法可使其进入配置模式。首先，你可以驱动一个控制引脚。当适配器处于配置模式时，它会监听配置命令。另一种设置适配器的方法是向其发送特殊的 `AT` 命令，这样数据交换和配置就不会相互干扰。命令是以 `AT`（Attention，注意）开头的文本行，这告诉适配器后面跟着一条配置命令。例如，你可以使用配置来设置与微控制器接口的波特率，或者为设备指定一个友好名称，以便其他设备能够看到它。带有蓝牙适配器的微控制器可以被远程 PDA 或 PC 检测和识别，然后它们可能会建立连接。在 PC 或 PDA 上，每个支持 `SPP` 的远程蓝牙设备都会被分配到一个虚拟 COM 端口。因此，你可以非常轻松地在两个蓝牙设备之间交换数据。无论是在使用 .NET Micro Framework 的微控制器上，还是在远程端，数据交换的方式与两个设备通过串行电缆连接时完全相同。

此外，还有一些蓝牙-串行适配器，例如 Promi SD，可以检测其他蓝牙设备。Promi SD 能够连接到其他模块（充当发起方）。为此，你需要通过串行端口向设备发送特殊的 `AT` 命令。通过这种方式，两个微控制器可以相互通信。

### ZigBee

ZigBee 是一种非常新的无线通信技术。ZigBee 由 ZigBee 联盟（[www.zigbee.org](http://www.zigbee.org)）定义，该联盟由飞利浦、西门子、三星、摩托罗拉和德州仪器等公司组成。ZigBee 由行业标准 IEEE 802.15.4 描述。“ZigBee”这个名字来源于蜜蜂在蜂巢中与其他蜜蜂交流时使用的“之”字形舞蹈。

ZigBee 特别专注于连接和控制家庭设备。通过 ZigBee，你可以在短距离内访问和控制家用电器、传感器和执行器。具体的应用例如，监控烟雾探测器或自动控制家中的电灯开关。

与其他两种无线技术一样，ZigBee 技术在 2.4 GHz 频率范围内发送。ZigBee 的主要目标之一是为极低功耗设备工作。因此，传感器的电池寿命可以持续数月或数年。ZigBee 的数据速率相对较小，为每秒 20 到 25 千比特。在这项技术中，低功耗要求优先于带宽。此外，要远程控制电灯开关，你不需要高传输速率。IEEE 802.15.4 的覆盖范围是 20 到 100 米。一个 ZigBee 网络最多可由 250 个设备组成（而蓝牙网络只能由 7 个设备组成）。

ZigBee 像 WLAN 一样工作在 2.4 GHz 频段，可能会与 WLAN 相互干扰，这在家庭自动化控制中可能是一个问题，因为 WLAN（包括 IP 语音电话）正变得越来越流行。

ZigBee 网络中可能包含以下设备类型：

- *网络协调器* 了解并管理整个网络。协调器是最复杂的设备变体，其资源需求也最大。每个网络只有一个协调器。
- *全功能设备 (FFD)* 根据标准实现完整的功能范围。`FFD` 设备可以与其他设备通信，并可以作为网络路由器或协调器。
- *精简功能设备 (RFD)* 拥有缩减的功能范围，仅具备作为网络节点与网络协调器通信所必需的功能。这是最简单、最便宜的设备类型。

.NET Micro Framework 不直接支持 ZigBee。然而，已经有用于与串行端口或 `SPI` 总线接口的 OEM 模块。这些 OEM 模块大多用于网络终端，并且仅支持 `RFD` 标准。

### Z-Wave

Z-Wave 是由丹麦公司 Zensys 和 Z-Wave 联盟开发的一种无线通信标准。Z-Wave 联盟由超过 160 个成员组成，这些成员正在或计划创建家庭自动化设备。主要成员包括 Leviton、Intermatic 和 Honeywell。

Z-Wave 是一种专有无线协议，面向住宅控制和自动化市场。Zensys 提供了一款与 Z-Wave 协议栈相结合的集成电路 (IC)。

与竞争技术 ZigBee 相比，Z-Wave 也专注于家庭自动化控制，但其设计目标是低数据速率、小协议栈体积、低成本和低功耗。Z-Wave 设备可以在工业、科学和医疗 (ISM) 频段的 900 MHz 单一频率上工作，因此在用于家庭自动化控制时，它们不会与 WLAN（包括 IP 语音电话）相互干扰。Z-Wave 的数据速率约为每秒 10 千比特。每个 Z-Wave 网络最多可包含 232 个节点，并由两组节点组成：控制器和从设备。Z-Wave 的发送距离范围从 10 米（室内）到 75 米（室外）。Z-Wave 的使用很广泛，并且已经存在多种用于住宅控制的设备。

.NET Micro Framework 不直接支持 Z-Wave。然而，已经有用于与串行端口接口的 OEM 模块。ControlThink 公司开发了一个名为 `ThinkRemote` 的库，用于通过 .NET Micro Framework 访问 Z-Wave。它用于支持 SideShow 的遥控器，因为 SideShow 是基于 .NET Micro Framework 实现和运行的。

### 无线技术比较



表 7-2 展示了本章介绍的所有四种无线技术，并对这些技术的若干特性进行了比较。可以看出，`WLAN`功能最强大，但也是资源需求最高、成本最昂贵的技术。最简单、成本最低但功耗也最低的技术是`Z-Wave`。此表将帮助您以最低的硬件成本和能耗，找到最适合您无线应用的技术。

**表 7-2.** *WLAN、蓝牙、ZigBee 和 Z-Wave 的比较*

| 特性 | WLAN | 蓝牙 | ZigBee | Z-Wave |
| --- | --- | --- | --- | --- |
| 最大带宽 (Mb/s) | 11 兆比特/秒 | 1 / 2.1 Mb/s | 0.2 Mb/s | 0.1 Mb/s |
| 功耗（电池寿命） | 高（1–3 小时） | 中（4–8 小时） | 极低（2–3 年） | 超低（数年） |
| 最大距离 | 100/300 米 | 10/20/100 米（Class 3/2/1） | 20–100 米 | 10–75 米 |
| 硬件成本 | 高 | 中 | 低 | 极低 |
| 协议栈占用空间 | >100 千字节 (KB) | 约 100 KB | 约 32 KB | 32 KB |
| 行业标准 | IEEE 802.11 a、b 和 g | IEEE 802.15.2 | IEEE 802.15.4 | Zensys 专有技术 |
| 频率 | 2.4 GHz | 2.4 GHz | 2.4 GHz | 900 MHz |
| 最大网络节点数 | 几乎无限制 | 7（通常使用 2 个） | 65535 | 232 |
| 普及程度 | 高（PC、笔记本电脑、PDA） | 高（笔记本电脑、PC、PDA、智能手机和移动电话） | 低（传感器和执行器） | 高（传感器和执行器） |
| 应用示例 | PC 联网、无线互联网和视频流 | 替代线缆、作为无线 USB 使用、驱动耳机、无线打印和文件传输 | 家庭自动化、工业控制、遥控器、传感器、开关和烟雾探测器 | 家庭自动化 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book 第 178 页 2008 年 3 月 25 日，星期二，下午 3:47

**178**

## 第 7 章 ■ 无线通信

### 蓝牙、ZigBee 和 Z-Wave OEM 模块链接

以下列表向您展示了在哪里可以找到一些 OEM 模块，用于连接串行端口，以便在您的 .NET Micro Framework 设备上使用蓝牙、ZigBee 或 Z-Wave 无线通信。

- 蓝牙-串行 OEM 模块：
  - *LinTech 的蓝牙工业适配器*：[www.lintech.de/index.php?index=19&pc=4](http://www.lintech.de/index.php?index=19&pc=4)
  - *Blue Serial 的 OEM 模块*：[www.blueserial.com](http://www.blueserial.com)
  - *BTWin BM6001*：[www.widecastint.com/english/PIB-OEM_serial_board.asp](http://www.widecastint.com/english/PIB-OEM_serial_board.asp)
  - *Amber Wireless 的 BlueNiceCom*：[www.amber-wireless.de/en/produkte/bluetooth/index.php](http://www.amber-wireless.de/en/produkte/bluetooth/index.php)
  - *Socket 的 KwikBlue BC02*：[www.socketmobile.com/products/oem-embedded-hardware/bluetooth-wireless-technology/?Subject=KwikBlueBC02Modules](http://www.socketmobile.com/products/oem-embedded-hardware/bluetooth-wireless-technology/?Subject=KwikBlueBC02Modules)
  - *A7 Engineering 的 EmbeddedBlue 模块*：[www.a7eng.com/products/embeddedblue/embeddedblue.htm](http://www.a7eng.com/products/embeddedblue/embeddedblue.htm)
- ZigBee-串行 OEM 模块：
  - *Enustech 的 EZBee-001 和 EZBee-100*：[www.widecastint.com/download_main/EZBee_module_manual1.2.pdf](http://www.widecastint.com/download_main/EZBee_module_manual1.2.pdf)
  - *Meshnetics 的 ZigBit OEM 模块*：[www.meshnetics.com/wsn-hardware/zigbee-module/](http://www.meshnetics.com/wsn-hardware/zigbee-module/)
- Z-Wave-串行 OEM 模块：
  - *Zensys 的 Z-Wave 开发套件 4.x 版*：[www.zen-sys.com/index.php?page=9](http://www.zen-sys.com/index.php?page=9)

### 本章小结

本章介绍了多种无线通信技术——无线局域网、蓝牙、ZigBee 和 Z-Wave——您可以将它们添加到您的 .NET Micro Framework 设备中。本章还对这些技术进行了比较，可帮助您决定哪种技术最适合您的应用。最后，您了解了可以在网上哪里找到关于 OEM 模块的更多信息。

在第 5 章（关于访问硬件）中，您学习了如何访问串行端口。请利用这些信息来帮助您与蓝牙、ZigBee 和 Z-Wave OEM 模块进行接口连接。

对于 WLAN 通信，请参考第 6 章，您在其中学习了如何使用套接字编程网络连接。



## 第 8 章：密码学

在下一章中，我们将进入密码学的领域，以确保你的网络和无线通信安全。

.NET Micro Framework 提供了两种加密算法：对称加密算法 `XTEA`（扩展微型加密算法），它使用相同的密钥进行编码和解码；以及常见的非对称方法 `RSA`，它使用公钥和私钥进行操作。

此外，你可以使用 .NET Micro Framework 验证已签名的数据。但遗憾的是，目前还没有方法可以通过 .NET Micro Framework 应用程序对数据进行签名。

每当需要通过网络、WLAN、蓝牙、ZigBee 或串行接口与其他设备（如 PC、PDA、智能手机或其他 .NET Micro Framework 设备）交换数据时，加密都是必不可少的。

数据签名通常用于许可证文件或验证消息发送者：只有拥有私钥的用户才能创建和签署许可证文件或消息。但任何拥有公钥的用户都可以根据公钥验证数据。发送者验证用于检查数据是否来自预期的发送者。

在前面的章节中，你学习了如何通过网络进行通信，以及如何与其他设备进行无线通信。本章将探讨密码学，并演示如何使用 .NET Micro Framework 的对称和非对称加密及身份验证来保护这些通信的安全。它还将解释如何与运行完整 .NET 或 .NET Compact Framework 的其他设备（如 PC、PDA 或智能手机）进行安全通信。

### XTEA：一种对称算法

`XTEA`（扩展微型加密算法）由剑桥计算机实验室的 David Wheeler 和 Roger Needham 于 1997 年开发。顾名思义，`XTEA`（未申请专利）源自 `TEA`，并修复了 `TEA` 的一些弱点。`XTEA` 是一种基于块的加密方法，块大小为 8 字节，密钥长度为 16 字节（128 位）。

该算法使用对称密钥，这意味着使用相同的密钥对数据进行加密和解密。这种方法实现简单，性能相对较好。

.NET Micro Framework 中该算法的实现使用了密码块链接（`CBC`）和密码字节窃取（`CBS`）。使用 `CBC` 时，块被依次加密，并且在加密之前，每个块都会与前一个已加密的块进行 `XOR` 操作（即进行异或运算）。第一个块与一个初始化向量进行异或运算。

解码以相同的方式反向进行。如果要加密的数据长度不能被块长度（8 字节）整除，则使用 `CBS`，将最后一个不完整的块用前一个完整块的字节填充，使其成为一个恰好 8 字节长的块。填充不完整块后，交换最后两个块，并修剪最后一个块，使消息恢复其原始长度。因此，加密数据的长度与原始数据相同。`CBC` 和 `CBS` 可以防止已知明文攻击。

#### 使用 XTEA

`XTEA` 在完整的 .NET Framework 中不存在，但在 .NET Micro Framework 中，它由 `Microsoft.SPOT.Native.dll` 程序集中 `Microsoft.SPOT.Cryptography` 命名空间下的 `Key_TinyEncryptionAlgorithm` 类表示。

以下代码片段展示了使用 `XTEA` 进行加密和解密：

```csharp
byte[] key = new byte[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16 };
byte[] iv = new byte[] { 1, 2, 3, 4, 5, 6, 7, 8 };

Key_TinyEncryptionAlgorithm xtea = new Key_TinyEncryptionAlgorithm(key);

string plainText = "Hello World!"; //原始消息，最小长度为 8 字节
byte[] plainBytes = System.Text.Encoding.UTF8.GetBytes(plainText);

//加密
byte[] cipherBytes = xtea.Encrypt(plainBytes, 0, plainBytes.Length, iv);

//解密
byte[] restoredBytes = xtea.Decrypt(cipherBytes, 0, cipherBytes.Length, iv);
```

创建算法类的实例时，将密钥传递给构造函数。密钥不能为 `null`。如果使用的密钥短于 16 字节，则会在末尾用零字节填充。如果密钥长于 16 字节，则仅使用前 16 个字节。

加密通过 `Encrypt` 方法完成，解密通过 `Decrypt` 方法完成。你应该考虑到，要加密或解密的数据的最小长度必须等于一个块的长度，即 8 字节。如果数据少于 8 字节，不会抛出异常，数据也不会用零字节扩展，而是会返回一个包含 8 个零字节的数组。

对于加密和解密，都需要指定一个初始化向量，并且你自然需要在两个操作中使用相同的初始化向量。因此，初始化向量使用 8 字节（一个块的长度）用于第一个块的 `XOR` 操作。如果传递了零个或少于 8 个字节，则要么使用 8 个零字节，要么在块末尾用零字节填充。如果超过 8 个字节，则只有前 8 个字节是重要的。零字节在 `XOR` 操作中完全不会改变数据。

`Key_TinyEncryptionAlgorithm` 类拥有以下方法：

```csharp
public String GetActivationString (ushort region, ushort model)
```

通过该方法，可以简单地创建 16 个字符（数字和大写字母）的密码。如果你使用 `Encoding.UTF8.GetBytes` 将这些密码转换为字节数组，就可以将该数组用作 `XTEA` 密钥。密码的字符是基于区域代码和硬件或系统模型 ID 生成的。

#### 用于完整 .NET 和 .NET Compact Framework 的 XTEA

遗憾的是，`XTEA` 加密和解密仅适用于 .NET Micro Framework。因此，只有 .NET Micro Framework 设备能够相互交换加密数据，这严重限制了 `XTEA` 的使用：你可能需要与 PC、笔记本电脑、PDA 或智能手机进行通信。因此，我为完整的 .NET Framework 实现了带有 `CBC` 和 `CBS` 的 `XTEA` 算法，作为一个具有相同加密和解密接口的类。该类还可以与 .NET Compact Framework 一起使用。你可以在本章的源代码目录中找到该类的源代码，因此，与上述设备进行安全通信已无任何障碍。

### RSA：一种非对称算法

除了用于 .NET Micro Framework 的 `XTEA` 之外，还提供了 `RSA` 加密。`RSA` 是一种非对称加密算法，能够对数据进行加密和数字签名。

`RSA` 以其发明者 Ronald L. Rivest、Adi Shamir 和 Leonard Adleman 的名字命名。它使用公钥和私钥：私钥用于解密和数据签名。使用公钥可以加密数据或验证签名。

如果私钥保持机密，那么从公钥计算出私钥即使可能，也需要付出巨大的努力。

#### 常见的密钥对场景

本节演示了使用公钥/私钥对（如 `RSA` 所使用的）进行非对称加密的一些常见场景。在学习如何使用 .NET Micro Framework 进行 `RSA` 加密之前，你需要学习如何使用密钥对并理解加密流程。

请记住以下规则：

- *公钥*用于*加密*和*验证签名*。
- *私钥*用于*解密*和*签署数据*。

##### 使用密钥对进行安全通信



假设有人——我们称他为马雷克——想要与另一个人——我们称她为莱奥妮——进行安全通信，他们需要使用自己的公钥/私钥对，具体流程如下所述：

1. 马雷克需要知道莱奥妮的公钥，莱奥妮也需要获取马雷克的公钥。他们各自需要拥有自己的私钥和对方的公钥。
2. 马雷克使用莱奥妮的公钥加密一条发给她的消息，并将其发送给她。
3. 莱奥妮使用自己的私钥解密马雷克的消息。
4. 莱奥妮回复消息。她使用马雷克的公钥加密消息，并将其发送给他。
5. 马雷克使用自己的私钥解密莱奥妮的消息。
6. 马雷克回复消息。他使用莱奥妮的公钥加密消息，并将其发送给她。他们可以无限期地重复这种加密消息的流程。

#### 加密的混合方法

`RSA` 非常慢。要加密大量数据，建议将 `XTEA` 等对称算法与 `RSA` 结合使用。首先，一方通信者创建一个随机的 `XTEA` 密钥，用公钥 `RSA` 加密后，发送给另一方通信者。

另一方用私钥 `RSA` 解密收到的 `XTEA` 密钥，然后就能使用该 `XTEA` 密钥进行快速的数据加密和解密。

假设马雷克和莱奥妮很久没见面了，所以他们有很多事情要聊。以下加密流程展示了使用密钥对进行混合方法的过程：

1. 马雷克需要知道莱奥妮的公钥，莱奥妮也需要获取马雷克的公钥。他们各自需要拥有自己的私钥和对方的公钥。
2. 马雷克生成一个随机的对称 `XTEA` 密钥。
3. 马雷克用莱奥妮的公钥 `RSA` 加密这个对称 `XTEA` 密钥，并将其发送给她，通常是在一条消息中。
4. 莱奥妮使用自己的私钥 `RSA` 解密马雷克的消息，现在她知道了这个对称 `XTEA` 密钥。
5. 莱奥妮和马雷克使用对称 `XTEA` 密钥交换加密数据。

#### 使用密钥对进行身份验证

非对称密钥允许你对数据进行数字签名。由于莱奥妮的公钥可以被许多人使用，莱奥妮如何确定马雷克确实为她写了一条消息，并用她的公钥加密了呢？马雷克需要用他的私钥对消息进行签名，这样莱奥妮就能验证签名。如果签名有效，莱奥妮就知道消息一定来自马雷克，因为只有马雷克能用他的私钥生成签名。以下步骤说明了发送方身份验证的加密流程。为简化起见，在此示例中，马雷克和莱奥妮将使用已签名但未加密的数据，尽管将加密和签名结合起来当然是可行的。

1. 马雷克需要知道莱奥妮的公钥，莱奥妮也需要获取马雷克的公钥。他们各自需要拥有自己的私钥和对方的公钥。
2. 马雷克用自己的私钥对发给莱奥妮的消息进行签名，并将其发送给她。
3. 莱奥妮使用马雷克的公钥验证马雷克的签名消息。现在，他们可以确定消息是否来自马雷克。
4. 莱奥妮回复消息，用自己的私钥签名后发送给他。
5. 马雷克使用莱奥妮的公钥验证莱奥妮的签名消息。
6. 马雷克回复消息，用自己的私钥签名后发送给她。他们可以继续以这种方式发送签名消息，直到把分别期间的所有事情都聊完。

#### 创建私钥和公钥

`RSA` 编码在 .NET Micro Framework 中通过 `Microsoft.SPOT.Key_RSA` 类实现。



虽然完整的 .NET 和 .NET Compact Framework 也包含一个用于 RSA 加密的类，其底层算法相同，但这些类彼此并不兼容。密钥以不同的格式存储，且加密数据使用不同的字节顺序。

你无法通过 .NET Micro Framework 应用程序创建私钥和公钥。

你需要在 PC 上使用 `MetaDataProcessor.exe` 控制台应用程序为 .NET Micro Framework 创建 RSA 密钥，然后将这些密钥实现到你的 .NET Micro Framework 应用程序代码中。你可以在 .NET Micro Framework SDK 的 `Tools` 子目录中找到此工具。使用 `-?` 命令行选项可以查看可用命令行参数的概览。其中大部分参数由 Visual Studio 在生成过程中使用。

你需要在命令行提示符下输入以下命令来创建公钥和私钥对：

```
cd "C:\Program Files\Microsoft .NET Micro Framework\v2.0.3036\Tools"
metadataprocessor -create_key_pair c:\private.bin c:\public.bin
metadataprocessor -dump_key c:\private.bin >> c:\private.txt
metadataprocessor -dump_key c:\public.bin >> c:\public.txt
```

之后，`private.txt` 文件包含模数和私钥指数，`public.txt` 文件包含模数和公钥指数。实际上，你只需要 `private.txt` 文件，因为一对密钥中私钥和公钥的模数是相同的，并且公钥指数始终是相同的常量。对于私钥和公钥，模数和指数始终为 128 字节。清单 8-1 展示了 `private.txt` 文件内容可能的样子。由于密钥是随机生成的且具有唯一性，你得到的结果肯定会不同。

**清单 8-1.** *private.txt 中的私钥*

```
//typedef struct tagRSAKey
//{
//   DWORD exponent_len;
//   RSABuffer module;
//   RSABuffer exponent;
//} RSAKey, *PRSAKey;

RSAKey myKey =
{
   0x00000020,
   {
      0x0d, 0x42, 0x27, 0x57, 0xed, 0xbb, 0xdf, 0xe1, 0x51, 0x27, 0xe2, 0x62, 0xd5, 0x60, 0x75, 0x6c, 0x2b, 0x63, 0xd3, 0x45, 0xe3, 0x63, 0x3d, 0x15, 0xf5, 0x4a, 0x38, 0xa7, 0xc9, 0x58, 0x92, 0xac, 0x58, 0xf4, 0x77, 0xc6, 0x68, 0x1f, 0xa8, 0x0b, 0xa6, 0x4a, 0x68, 0xe3, 0xeb, 0xed, 0x89, 0xf4, 0x26, 0x19, 0x92, 0x42, 0x92, 0xd8, 0xec, 0x93, 0xfb, 0xc4, 0x6d, 0x56, 0x16, 0x58, 0xba, 0xf7, 0xc9, 0x87, 0xcc, 0x07, 0x45, 0x57, 0x25, 0xef, 0xb8, 0xeb, 0xbb, 0xa7, 0x2b, 0x83, 0xca, 0x9b, 0xbc, 0xcf, 0x0b, 0x60, 0xd7, 0x8f, 0x7e, 0xdd, 0x28, 0xc5,
      0x08, 0x1a, 0xd2, 0x2c, 0x25, 0x70, 0xc8, 0x01, 0x20, 0xc8, 0xc4, 0xaa, 0xf5, 0x65, 0x14, 0x1b, 0xf0, 0x22, 0x25, 0x9e, 0x0e, 0x21, 0xd0, 0xa3, 0xac, 0xb7, 0xaf, 0x35, 0x31, 0x04, 0xb0, 0xfb, 0xdd, 0x09, 0x86, 0xe7, 0x25, 0xcf,
   },
   {
      0x41, 0xcd, 0x1d, 0xd3, 0xa7, 0x96, 0xe8, 0xbe, 0xc6, 0x23, 0x42, 0x48, 0x80, 0xc5, 0x62, 0x62, 0x77, 0xac, 0x5c, 0x7c, 0xb9, 0x22, 0xd7, 0x9f, 0xfb, 0x40, 0x59, 0xf2, 0x04, 0xf4, 0xab, 0xa1, 0xf2, 0xba, 0x19, 0xda, 0x51, 0x23, 0x5a, 0x49, 0xf9, 0x22, 0x67, 0x8e, 0xc0, 0x6a, 0x9e, 0x45, 0xc7, 0x20, 0xfa, 0xf3, 0x6d, 0xb9, 0x6e, 0x54, 0x60, 0xff, 0x17, 0xa0, 0x66, 0x71, 0xfb, 0xfa, 0x1b, 0xe2, 0xb2, 0xf2, 0xf9, 0xce, 0xd5, 0x15, 0xaf, 0xf1, 0xb8, 0xfb, 0x36, 0x72, 0x43, 0x07, 0x00, 0xb1, 0xd8, 0xb2, 0x4d, 0x23, 0xc4, 0xc9, 0xac, 0xed, 0xc8, 0xe0, 0xc6, 0x03, 0x7d, 0xc7, 0x1d, 0x1b, 0x73, 0xea, 0xe7, 0x36, 0xc9, 0x4f, 0x7e, 0x28, 0xb8, 0xc4, 0x7c, 0x3f, 0x4d, 0x1c, 0x2d, 0x4f, 0x42, 0xab, 0x8e, 0x4d, 0xac, 0xa3, 0x56, 0x1f, 0xfd, 0x69, 0x13, 0x7e, 0x2f, 0x16,
   },
};
```

现在，你可以通过剪贴板将十六进制格式的字节复制并粘贴到 C# 源代码文件中，这样整个文件的代码看起来就像清单 8-2 所示。

**清单 8-2.** *C# 代码文件中的私钥*

```
byte[] modulus = new byte[] {
   0x0d, 0x42, 0x27, 0x57, 0xed, 0xbb, 0xdf, 0xe1,
   0x51, 0x27, 0xe2, 0x62, 0xd5, 0x60, 0x75, 0x6c,
   0x2b, 0x63, 0xd3, 0x45, 0xe3, 0x63, 0x3d, 0x15,
```



```java
byte[] privateExponent = new byte[] {
    0x41, 0xcd, 0x1d, 0xd3, 0xa7, 0x96, 0xe8, 0xbe,
    0xc6, 0x23, 0x42, 0x48, 0x80, 0xc5, 0x62, 0x62,
    0x77, 0xac, 0x5c, 0x7c, 0xb9, 0x22, 0xd7, 0x9f,
    0xfb, 0x40, 0x59, 0xf2, 0x04, 0xf4, 0xab, 0xa1,
    0xf2, 0xba, 0x19, 0xda, 0x51, 0x23, 0x5a, 0x49,
    0xf9, 0x22, 0x67, 0x8e, 0xc0, 0x6a, 0x9e, 0x45,
    0xc7, 0x20, 0xfa, 0xf3, 0x6d, 0xb9, 0x6e, 0x54,
    0x60, 0xff, 0x17, 0xa0, 0x66, 0x71, 0xfb, 0xfa,
    0x1b, 0xe2, 0xb2, 0xf2, 0xf9, 0xce, 0xd5, 0x15,
    0xaf, 0xf1, 0xb8, 0xfb, 0x36, 0x72, 0x43, 0x07,
    0x00, 0xb1, 0xd8, 0xb2, 0x4d, 0x23, 0xc4, 0xc9,
    0xac, 0xed, 0xc8, 0xe0, 0xc6, 0x03, 0x7d, 0xc7,
    0x1d, 0x1b, 0x73, 0xea, 0xe7, 0x36, 0xc9, 0x4f,
    0x7e, 0x28, 0xb8, 0xc4, 0x7c, 0x3f, 0x4d, 0x1c,
    0x2d, 0x4f, 0x42, 0xab, 0x8e, 0x4d, 0xac, 0xa3,
    0x56, 0x1f, 0xfd, 0x69, 0x13, 0x7e, 0x2f, 0x16
};

byte[] publicExponent = new byte[] {
    0x01, 0x00, 0x01, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
    0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00
};
```

如前所述，公钥指数始终相同。除了第一个和第三个字节外，其余 128 个字节均为零。为了避免因初始化而徒增 .NET Micro Framework 程序集的大小，以下代码行执行了与清单 8-2 完全相同的初始化，但不会浪费存储空间：

```java
byte[] publicExponent = new byte[128];
publicExponent[0] = 0x01;
publicExponent[2] = 0x01;
```

#### 使用 RSA 进行加密和解密

`Key_RSA` 类和 `Key_TinyEncryptionAlgorithm` 类都派生自公共基类 `Key`，该类公开了 `Encrypt` 和 `Decrypt` 两个方法。对于 RSA 加密，不会使用 CBC；因此，对于初始化向量，应向 `Encrypt` 和 `Decrypt` 方法传递 `null` 值。清单 8-3 演示了如何使用 RSA 对数据进行加密和解密。

**清单 8-3.** *使用 RSA 进行加密和解密*

```java
byte[] modulus = new byte[] { ... };
byte[] privateExponent = new byte[] { ... };
byte[] publicExponent = new byte[128];
publicExponent[0] = 0x01;
publicExponent[2] = 0x01;

string plainText = "Hello World!";
byte[] plainBytes = Encoding.UTF8.GetBytes(plainText);

// 加密
Key_RSA encryptor = new Key_RSA(modulus, publicExponent);
byte[] cipherBytes = encryptor.Encrypt(plainBytes, 0, plainBytes.Length, null);

// 解密
Key_RSA decryptor = new Key_RSA(modulus, privateExponent);
byte[] restoredBytes = decryptor.Decrypt(cipherBytes, 0, cipherBytes.Length, null);
```



■**警告** RSA 加密后的数据长度会超过原始数据。解密后，恢复数据的字节数组长度不再是原始数据的长度，而是加密数据的长度，末尾会填充零字节。此处长度变化很可能属于非预期行为。

#### 创建和验证签名

如前所述，使用 .NET Micro Framework 时，你只能验证签名，而无法创建签名。你需要通过 .NET Micro Framework SDK 中的 `MetaDataProcessor.exe` 控制台程序在 PC 上创建签名。使用 `-sign_file` 选项可以对文件进行签名，使用 `-verify_signature` 选项可以验证已签名文件的签名。

在命令提示符下执行以下命令，将为 `HelloWorld.txt` 文件创建签名，并将其写入 `RsaSignature.bin` 文件：

```
cd "C:\Program Files\Microsoft .NET Micro Framework\v2.0.3036\Tools"
metadataprocessor -sign_file c:\helloworld.txt c:\private.bin c:\RsaSignature.bin
```

签名以二进制格式存储，并且没有像密钥那样简单的方法将二进制签名转换为可读格式。因此，`RsaSignature.bin` 文件作为二进制资源嵌入到 .NET Micro Framework 应用程序中。清单 8-4 展示了如何使用 .NET Micro Framework 验证签名。

**清单 8-4.** *验证 RSA 签名*

```
byte[] modulus = new byte[] { … };
byte[] publicExponent = new byte[128];
publicExponent[0] = 0x01;
publicExponent[2] = 0x01;
byte[] signature = Resources.GetBytes(Resources.BinaryResources.RsaSignature);
string messageText = "Hello World!";
byte[] messageBytes = Encoding.UTF8.GetBytes(messageText);

//验证签名
Key_RSA rsa = new Key_RSA(modulus, publicExponent);
bool valid = rsa.VerifySignature(messageBytes, 0, messageBytes.Length,
    signature, 0, signature.Length);

if (valid)
    Debug.Print("签名有效。")
else
    Debug.Print("签名无效。");
```

### 总结

你现在了解了如何在 .NET Micro Framework 中使用对称和非对称加密。本章阐述了如何在不同场景下使用密钥对，并提供了一种以高性能方式交换大量数据的解决方案。由于在网络通信和无线通信中可能需要安全的数据交换，本章还展示了如何使用 XTEA 与 PC、PDA 和智能手机等其他设备进行安全通信。

下一章将进入高级主题，如多线程和二进制序列化。

---

## 第 9 章：高级 .NET Micro Framework 编程

**本**章涵盖多线程和线程同步等高级主题。你还将了解弱委托和执行约束，包括如何使用它们以及何时使用。

本章还将教你如何有效使用二进制序列化，以及如何使用扩展弱引用将数据持久化存储在闪存中。

### 多线程与同步

在 .NET 中，可以使用多个线程实现并行程序执行。线程是一条独立的代码路径，可以与其他线程并行运行。使用线程，你可以同时处理多个任务。

线程比进程更轻量级；这意味着系统可以在线程之间更快地切换。在 .NET Micro Framework 中，一次只能运行一个应用程序（进程），因此对于 .NET Micro Framework 的并行程序执行，仅适用线程。



#### .NET 应用程序与线程

.NET 应用程序以单个线程（即主线程）启动。主线程由运行时环境自动创建。一个应用程序可由多个线程组成，不同线程可以访问公共数据。因此，需要同步不同线程对共享资源的访问。

线程在单处理器系统上运行，与 .NET Micro Framework 的所有平台一样，它们实际上并非并行执行，而是运行时环境在线程之间交替切换，为每个线程分配处理器时间。通过设置每个线程的优先级，可以更精确地控制计算时间的分配。这样，重要任务的处理速度可以快于后台的某些监控任务。线程优先级表示一个线程相对于其他线程能获得多少处理器时间。

**提示：** 关于 .NET Framework 的多线程和同步，可以在 [www.albahari.com/threading/threading.pdf](http://www.albahari.com/threading/threading.pdf) 找到非常详细的描述。

#### 使用线程

在 .NET Micro Framework 中，线程的编程方式与完整的 .NET Framework 类似。当然，功能已缩减到最低限度。尽管如此，最必要的方法和属性仍然可用。线程由 `System.Threading.Thread` 类表示，如清单 9-1 所示。

**清单 9-1.** *`System.Threading.Thread` 类*

```
using System;

namespace System.Threading
{
    public sealed class Thread
    {
        public Thread(ThreadStart start);
        public static Thread CurrentThread { get; }
        public bool IsAlive { get; }
        public ThreadPriority Priority { get; set; }
        public ThreadState ThreadState { get; }
        public void Abort();
        public static AppDomain GetDomain();
        public void Join();
        public bool Join(int millisecondsTimeout);
        public bool Join(TimeSpan timeout);
        public void Resume();
        public static void Sleep(int millisecondsTimeout);
        public void Start();
        public void Suspend();
    }
}
```

**注意：** `Thread` 类的静态 `Sleep` 方法已在多个示例程序中使用过。你应该考虑到，调用该方法的线程总是会被暂停。这意味着，从主线程调用 `Sleep` 方法会暂停主线程，而从后台线程执行的代码中调用该方法则会暂停后台线程。

现在你将学习如何创建和启动一个线程。清单 9-2 展示了具体做法。你需要向构造函数传递一个指向无参数方法的指针，该方法包含你想要处理的任务。这个方法被称为回调方法或线程方法，可以是静态方法，也可以属于某个对象实例。之后，你需要通过线程的 `Start` 方法启动它。一旦线程工作方法执行完毕，线程即终止。

**清单 9-2.** *创建和启动线程*

```
public class Program
{
    public static void Main()
    {
        Thread myThread = new Thread(MyThreadMethod);
        myThread.Start();
        //主线程在此处继续执行
        …
    }

    private static void MyThreadMethod()
    {
        //在此处执行一些工作
    }
}
```

在继续执行应用程序之前，可以等待另一个线程完成或终止，这通过调用你想要等待的线程的 `Join` 方法来实现。该方法有三种重载形式（参见清单 9-1）：无参数版本会无限期阻塞并等待线程终止。另外两个变体接受一个超时参数，表示最大等待时间。如果线程在指定时间内终止，这些方法返回 `true`；如果线程仍然存活，则返回 `false`。

#### 同步



当多个线程访问共享资源时，可能会发生冲突，因此需要同步对共享数据的访问。

**注意**：中断端口的中断方法（`interrupt`）和定时器的定时器方法（`timer`）各自在单独的线程上下文中被调用。对这些方法内部资源的访问也必须进行同步。

.NET Framework 提供了多种同步方式。防止一个方法被多个线程同时执行的一种简单方法是，通过添加以下特性将该方法标记为同步：

```
[MethodImpl(MethodImplOptions.Synchronized)]
private void MySynchronizedMethod()
{
    //…
}
```

一旦某个线程进入同步方法，该方法将被锁定，其他线程尝试执行此方法时会被阻塞，直到锁定线程从该方法返回。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC09.fm Page 192 Friday, March 28, 2008 8:57 AM

**192**

第 9 章 ■ 高级 .NET Micro Framework 编程

在上述示例中，方法在整个线程执行期间都会被锁定，即使关键资源仅在整个方法的一小部分中被访问。

更好的做法是仅在执行关键部分时锁定方法。这种对对象的访问可以通过 `System.Threading` 命名空间中的 `Monitor` 类进行同步：

```
private static MyThreadMethod1()
{
    ...
    Monitor.Enter(myCriticalObject);
    //访问共享数据
    Monitor.Exit(myCriticalObject);
    ...
}

private static MyThreadMethod2()
{
    ...
    Monitor.Enter(myCriticalObject);
    //访问共享数据
    Monitor.Exit(myCriticalObject);
    ...
}
```

两个线程方法同时执行，并且同时访问相同的数据。调用 `Enter` 方法后，其他到达 `Enter` 的线程将被阻塞，直到锁定线程调用 `Exit` 方法。应将 `Exit` 调用放在异常处理程序的 `finally` 块中，这样在发生异常时锁会被释放，从而避免其他线程被永久阻塞。为简化此情况，可以使用 C# 关键字 `lock`。

```
lock(myCriticalObject)
{
    //访问数据
}
```

上述构造会被 C# 编译器编译为以下代码：

```
try
{
    Monitor.Enter(myCriticalObject);
    //访问数据
}
catch(Exception)
{
    Monitor.Exit(myCriticalObject);
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC09.fm Page 193 Friday, March 28, 2008 8:57 AM

第 9 章 ■ 高级 .NET Micro Framework 编程

**193**

`System.Threading` 命名空间中的 `Interlocked` 类提供了将整数变量递增或递减 1，或交换两个变量值的功能，这些操作作为原子操作执行，不可中断。原子操作总是完整执行，因此在执行期间不会被其他线程中断。

**事件**

除了使用 `Monitor` 类或 `lock` 构造来同步对共享资源的访问外，还可以使用事件。事件允许向其他等待的线程发出信号，表明某个操作（如任务完成）已发生。还可以等待多个事件。

用于同步的事件有两个类：`ManualResetEvent` 和 `AutoResetEvent`。这两个类的区别仅在于，发出事件信号后，必须手动重置 `ManualResetEvent` 的状态。这两个类都在 `System.Threading` 命名空间中，并且都继承自抽象类 `WaitHandle`，该类拥有清单 9-3 中所示的方法。.NET Micro Framework SDK 的文档不正确，仅描述了该类的两个成员。

**清单 9-3.** *`ManualResetEvent` 和 `AutoResetEvent` 的基类 `System.Threading.WaitHandle`*

```
namespace System.Threading
{
    public abstract class WaitHandle : MarshalByRefObject
    {
        public const int WaitTimeout = 258;
        protected WaitHandle();
        public static bool WaitAll(WaitHandle[] waitHandles);
```



`public static bool WaitAll(WaitHandle[] waitHandles, int millisecondsTimeout, bool exitContext);`

`public static int WaitAny(WaitHandle[] waitHandles);`

`public static int WaitAny(WaitHandle[] waitHandles, int millisecondsTimeout, bool exitContext);`

`public virtual bool WaitOne();`

`public virtual bool WaitOne(int millisecondsTimeout, bool exitContext);`

两个事件类 `ManualResetEvent` 和 `AutoResetEvent` 拥有 `Set` 和 `Reset` 方法。创建事件类的实例时，可以将初始状态传递给构造函数。`AutoResetEvent` 对象被设置后，它会保持终止状态，直到另一个线程等待此事件（此时，它会自动重置）。

在清单 9-4 中，你可以看到如何使用 `AutoResetEvent` 类。主线程创建一个新线程，启动它，然后等待直到创建的线程发出此事件信号。

**清单 9-4.** *使用 AutoResetEvent*

```
using System;
using System.Threading;
using Microsoft.SPOT;

namespace ThreadingEventSample
{
    public class Program
    {
        private static AutoResetEvent ev = new AutoResetEvent(false);

        static void Main()
        {
            Thread thr = new Thread(WaitForEvent);
            thr.Start();
            Debug.Print("等待中...");
            ev.WaitOne(); //等待通知
            Debug.Print("已通知");
        }

        private static void WaitForEvent()
        {
            Thread.Sleep(1000); //休眠以模拟执行某些操作
            ev.Set(); //唤醒其他线程
        }
    }
}
```

**弱委托**

只要 .NET Framework 中的某个对象以某种方式被引用，垃圾回收器就不会将其释放。对象不仅可以通过变量引用，还可以通过委托引用。

`type1.MyEvent += type2.MyEventRaised;`

即使在前面的示例中没有变量引用 `type2` 对象，但由于注册了回调方法，`type2` 对象仍然被 `type1` 引用。只有当 `type1` 被释放后，`type2` 对象才能被释放。

如果你希望在没有任何变量指向 `type2` 时就能立即释放它，而无需使用减号运算符（`-=`）手动移除事件处理程序，请使用 `WeakDelegate` 类。此类仅在 .NET Micro Framework 中可用，因此位于 `Microsoft.SPOT` 命名空间中。对于使用弱委托的类的用户来说，接口上没有任何可见的变化。你只需要更改 `Type1` 类中事件的实现。为了使用弱委托而不是强委托，`Type1` 必须如清单 9-5 所示。

**清单 9-5.** *一个包含弱委托的类*

```
internal sealed class Type1
{
    //MyEvent 回调方法的原型
    public delegate void MyEventHandler(Object sender, String s);

    //用于（弱）委托的私有字段
    private MyEventHandler myEvent;

    //弱委托
    public event MyEventHandler MyEvent
    {
        [MethodImpl(MethodImplOptions.Synchronized)]
        Add
        {
            //Combine 将 value 引用的委托转换为弱委托
            this.myEvent = (MyEventHandler)WeakDelegate.Combine(this.myEvent, value);
        }

        [MethodImpl(MethodImplOptions.Synchronized)]
        Remove
        {
            //Remove 从委托链中删除 value 引用的委托
            this.myEvent = (MyEventHandler)WeakDelegate.Remove(this.myEvent, value);
        }
    }
}
```

当从具有链接事件处理程序的列表中注册和移除回调方法时，你必须调用 `WeakDelegate` 类的静态方法 `Combine` 和 `Remove`。

> **提示** .NET Micro Framework SDK 中包含的 `WeakDelegates` 示例项目演示了弱委托的使用。

**执行约束**

执行约束使你能够监控某个操作是否在确定的时间内完成。执行时间由一个后台线程监控。

操作完成后，通过卸载执行约束来停止监控。

执行约束由 `Microsoft.SPOT.ExecutionConstraint` 类表示。

你可以使用静态方法 `Install` 安装并激活一个执行约束。`Install` 方法期望以毫秒为单位的最大可接受时间。此外，优先级整数参数指定了一个线程优先级。然而，运行时环境似乎并未使用此参数，因此你可以放心地传递 `0`。

在监控的操作完成后，你需要通过调用 `Install` 方法并将超时参数设置为 `-1` 来卸载执行约束。

如果被监控的操作持续时间超过强制时间，则会抛出 `Microsoft.SPOT.ConstraintException`。卸载执行约束时不会分析已用时间，但后台线程会在强制时间到期时立即抛出异常。

清单 9-6 中的示例演示了执行约束的使用。检查了两个操作。两个操作都必须在最多 100 毫秒内完成。与操作类似，`Thread.Sleep` 分别执行一次 50 毫秒和一次 100 毫秒。

第一个操作在允许的时间内成功执行，并输出了调试消息。对于第二个操作，抛出了 `ConstraintException`。

**清单 9-6.** *使用执行约束*

```
using System;
using Microsoft.SPOT;
using System.Threading;

namespace ExecutionConstraintSample
{
    public class Program
    {
        public static void Main()
        {
            const int timeout = 100; // 100 ms = 操作的最大可接受持续时间

            ExecutionConstraint.Install(timeout, 0); //安装以检查约束
            //执行某些必须少于超时时间的操作
            Thread.Sleep(50); //操作在更短的时间内执行完毕
            //操作结束
            ExecutionConstraint.Install(-1, 0); //卸载

            Debug.Print("第一个操作成功执行。");

            ExecutionConstraint.Install(timeout, 0); //安装以检查约束
            //执行某些必须少于超时时间的操作
            //操作耗时超过强制时间，
            //因此将在超时毫秒后抛出异常
            Thread.Sleep(150);
            //操作结束
            ExecutionConstraint.Install(-1, 0); //卸载

            Debug.Print("第二个操作成功执行。");
        }
    }
}
```

> **注意** 在 .NET Micro Framework 2.5 版本中，执行约束（以及清单 9-6）无法按预期工作，尽管它们在 2.0 版本中运行良好。此错误预计将通过 2.5 版本的服务包修复。

**二进制序列化**

对象的“二进制序列化”一词指的是将类和结构的状态，更确切地说，是字段（变量）的值，带入定义的顺序并将其格式化为字节序列的过程。反序列化会创建类的实例并从字节数组中恢复状态。还有其他的序列化类型，例如将对象转换为 XML 格式。然而，在 .NET Micro Framework 中，仅实现了二进制序列化。

完整的 .NET Framework 提供了一种二进制序列化，可以在 `System` 命名空间中找到。



### .NET Micro Framework 中的二进制序列化

完整的 .NET Framework 中包含 `Runtime.Serialization.Formatters.Binary` 类。相比之下，.NET Micro Framework 提供了一种二进制序列化，可以在 `Microsoft.SPOT.Native.dll` 程序集的 `Microsoft.SPOT.Reflection` 命名空间中找到。这两种二进制序列化互不兼容。这意味着，你无法使用完整的 .NET Framework 从由 .NET Micro Framework 创建的字节流中反序列化对象，反之亦然。.NET Micro Framework 中的序列化提供了非常精确的配置，并且数据可以非常紧凑地存储。

序列化是通用实现的；也就是说，任何类和结构都可以被序列化。你可以通过指定特性（attributes）来配置序列化。借助反射，可以确定并访问类或结构的元数据，并且根据特性中的信息以及字段的数据类型，运行时知道如何存储该值。

本节将详细讨论 .NET Micro Framework 中的二进制序列化，因为这种方法提供了一种简单高效的数据存储方式。如果你确切了解 .NET Micro Framework 中二进制序列化的工作原理，就可以通过直接配置将序列化数据的存储大小降至最低。

通过二进制序列化，你可以将对象转换为字节数组，从而仅用一行代码就能轻松地将数据存储在文件中、存储在 RAM 中，或者通过串行接口或套接字进行传输。在 .NET Micro Framework 中，二进制序列化对于使用扩展弱引用也很重要。通过扩展弱引用，类可以被持久化序列化到闪存中，并且在设备断电重启后能够恢复。

#### 用法

使用 `Reflection` 类中的 `Serialize` 方法，你可以将对象转换为字节数组，而 `Deserialize` 方法则会将其恢复（参见代码清单 9-7）。

**代码清单 9-7.** *二进制序列化与反序列化*

```
SerializableClass1 o = new SerializableClass1(1, "2", 3, MyEnum.B, 3.1f);
byte[] buffer1 = Reflection.Serialize(o, typeof(SerializableClass1));

SerializableClass1 restored =
    (SerializableClass1)Reflection.Deserialize(buffer1, typeof(SerializableClass1));
```

对于 `Serialize` 和 `Deserialize` 这两个方法，你都需要指定要序列化或反序列化的类或结构的类型。你要序列化的对象必须完全是指定的类型，不允许是指定类型的派生类。当然，序列化和反序列化时指定的类型必须相同。理论上，对于 `Serialize` 方法，运行时环境也可以从要序列化的对象中确定类型。例如，代码清单 9-7 中的变量 `o` 是 `SerializableClass1` 类型，再次将 `o` 的类型作为第二个参数传递给 `Deserialize` 方法（值为 `typeof(SerializableClass1)`）似乎没有必要。但很可能在 .NET Micro Framework 的未来版本中，将能够序列化一个是指定类型派生类的对象，就像在完整的 .NET Framework 中一样。届时，只会存储基类的字段，而新添加的字段将不会被考虑。使用 `Deserialize` 时，将创建基类的一个实例。

`Deserialize` 方法返回一个 `object` 类型的实例。因此，你必须将返回值强制转换为所需的数据类型。要序列化一个类或结构，你必须为其提供 `System.SerializableAttribute` 特性。如果你序列化一个未使用此特性标记为可序列化的类，`Serialize` 方法将返回 `null` 而不是字节数组。

所有字段——即 public、private、protected、internal 或 protected internal 字段——都会被序列化。定义为 `readonly` 的字段也会被序列化。声明为 `readonly` 的字段通常用于在声明时或构造函数中直接初始化，并且之后不会更改。

代码清单 9-8 中的可序列化类 `MySerializableClass` 拥有一些不同数据类型的 public 和 protected 字段。这些字段在构造函数中被初始化，`ToString` 方法则显示这些字段的值。

**代码清单 9-8.** *MySerializableClass，一个可序列化类的示例*

```
using System;
using Microsoft.SPOT;

namespace BinarySerializationSample
{
    public enum MyEnum : short { A, B, C };

    [Serializable]
    public class MySerializableClass
    {
        public int a;
        public string b;
        private byte c;
        private MyEnum d;
        private float e;
        private DateTime dt;

        public MySerializableClass(int a, string b, byte c, MyEnum d, float e)
        {
            this.a = a;
            this.b = b;
            this.c = c;
            this.d = d;
            this.e = e;
            this.dt = new DateTime(2007, 1, 22);
        }

        public override string ToString()
        {
            return "a=" + a.ToString() + ", b=" + b + ", c=" + c.ToString() +
                ", d=" + d.ToString() + ", e=" + e.ToString();
        }
    }
}
```

代码清单 9-9 中的程序序列化了 `MySerializableClass` 类的一个实例，并从字节数组中重新创建了一个内容相同的新实例。

**代码清单 9-9.** *序列化与反序列化 MySerializableClass*

```
using System;
using Microsoft.SPOT;

namespace BinarySerializationSample
{
    public class Program
    {
        public static void Main()
        {
            MySerializableClass original =
                new MySerializableClass(1, "ABCD", 3, MyEnum.B, 0.1f);
            Debug.Print("original: " + original.ToString());

            byte[] buffer = Reflection.Serialize(original,
                typeof(MySerializableClass));

            MySerializableClass restored =
                (MySerializableClass)Reflection.Deserialize(buffer,
                    typeof(MySerializableClass));

            Debug.Print("restored: " + restored.ToString());
            Debug.Print("Number of bytes: " + buffer.Length.ToString());
            Debug.Print(BufferToString(buffer));
        }

        #region diagnostics helpers
        private static string ByteToHex(byte b)
        {
            const string hex = "0123456789ABCDEF";
            int lowNibble = b & 0x0F;
            int highNibble = (b & 0xF0) >> 4;
            string s = new string(new char[] { hex[highNibble], hex[lowNibble] });
            return s;
        }

        private static string BufferToString(byte[] buffer)
        {
            if (buffer == null)
                throw new ArgumentNullException("buffer");

            string s = string.Empty;
            for(int i = 0; i < buffer.Length; i++)
            {
                s += ByteToHex(buffer[i]) + " ";
                if (i > 0 && i % 16 == 0)
                    s += "\n";
            }
            return s;
        }
        #endregion
    }
}
```

代码清单 9-9 中的应用程序在调试窗口中产生以下输出：

```
original: a=1, b=ABCD, c=3, d=1, e=0.1
restored: a=1, b=ABCD, c=3, d=1, e=0.1
Number of bytes: 24
00 00 00 01 04 41 42 43 44 03 00 01 3D CC CC CD 08
C9 0B CF 64 D3 C0 00
```

如果你不希望某个字段被序列化，可以使用 `System.NonSerializedAttribute` 特性将其排除在序列化之外。

如果一个字段不是原始类型，那么该数据类型必须具有 `System.SerializableAttribute` 特性，这样该字段才能被序列化。原始类型包括所有整数类型和浮点类型，以及 `bool` 和 `enum`。该特性是不可继承的；也就是说，即使一个类继承自某个可序列化的类，派生类也始终需要拥有该特性。这意味着，如果你希望一个可序列化类的子类也可序列化，你需要再次用 `Serializable` 特性标记该子类。

#### 存储格式与配置



# 高级 .NET Micro Framework 编程

在本节中，你将了解某些数据类型以何种格式进行序列化，下一节你将学习如何优化标准行为以获得更紧凑的存储。类型的各个字段按声明顺序进行序列化。.NET Micro Framework 中的二进制序列化始终先写入最高有效字节。配置具有位粒度，并且可以精确到位级别。第一位是最高有效位。

#### 默认存储格式

以下列表概述了各个数据类型的存储格式：

- **序数类型**：
  - `bool`：布尔值默认存储为 1 个字节。该字节的最高有效位表示逻辑状态。将第一位（最高有效位）赋值为 0 表示 `false`，赋值为 1 表示 `true`。例如，字节 `0x80` 对应 `true`。
  - `byte` 和 `sbyte`：默认情况下，这些类型恰好写入 1 个字节（8 位）。
  - `short` 和 `ushort`：默认情况下，这些类型恰好写入 2 个字节（16 位）。
  - `int` 和 `uint`：默认情况下，这些类型恰好写入 4 个字节（32 位）。
  - `long` 和 `ulong`：默认情况下，这些类型恰好写入 8 个字节（64 位）。
  - `char`：默认情况下，此类型恰好写入 2 个字节（16 位）。
  - `enum`：默认情况下，此类型写入 1、2、4 或 8 个字节（8 到 64 位），具体取决于枚举的底层整数类型。

> **提示**：对于枚举，你可以在 C# 中指定底层整数类型。可能的类型有 `byte`、`sbyte`、`short`、`ushort`、`int`、`uint`、`long` 和 `ulong`，例如 `public enum MyEnum: byte {A, B, C};`。如果不指定类型，枚举基于 32 位有符号整数 (`int`)。根据底层类型，会序列化 1 到 8 个字节。

- **被视为序数类型的类型**：
  - `DateTime`：此类型将时钟周期数存储为无符号 64 位值 (`ulong`)。
  - `TimeSpan`：此类型将时钟周期数存储为有符号 64 位值 (`long`)。

- **浮点数**：
  - `float`：默认情况下，此类型恰好写入 4 个字节（32 位）。
  - `double`：默认情况下，此类型恰好写入 8 个字节（64 位）。
  - `decimal`：此类型不适用于 .NET Micro Framework。

- **字符串**：字符串以 UTF8 格式存储。UTF8 表示形式的长度放在字符串前面。字节数作为压缩的无符号整数写入。根据字符串的长度，压缩整数占用 1、2 或 4 个字节。值为 `null` 的字符串字段由字节 `0xFF` 表示。

- **数组**：数组中的元素数量以压缩无符号整数的形式放在实际项目数据之前。

- **数组列表**：`ArrayList` 的存储方式与数组类似，项目数量位于数据之前。

#### 使用特性配置序列化

借助 `Microsoft.SPOT` 命名空间中的 `SerializationHintsAttribute` 特性，你可以配置和优化序列化。通过指明已知信息，可以实现更紧凑的存储，因为这些信息无需在每次序列化时与数据一起存储。例如，如果你知道一个数组总是恰好包含四个元素，则可以使用该特性指明数组长度。这样，就无需在实际元素数据之前写入数组长度。

### `SerializationHintsAttribute` 类的属性

以下部分介绍如何使用 `SerializationHintsAttribute` 类配置和优化序列化。

#### `int BitPacked`

`BitPacked` 指示要为序数类型存储的位数。如果 `BitPacked` 为 0，则使用数据类型的默认大小（例如，`int` 为 4 个字节，`byte` 类型为 1 个字节）。例如，如果你为布尔字段指定 `BitPacked` 为 1，那么对于布尔值，仅存储 1 位，这对于表示 `true` 和 `false` 完全足够。或者，例如，如果你知道你的 `byte` 字段只能取 0 到 32 之间的值，则可以通过为 `BitPacked` 指定 5 位（32 等于 2⁵）来减少其存储大小。对于有符号数字类型，符号由一位表示，因此在计算值范围时需要考虑这一点。在一个字节内，存储从最高有效位开始。

此外，你可以将 `BitPacked` 应用于数组和 `ArrayList` 类。在这种情况下，写入数据之前的项目数量将不会作为压缩的无符号整数写入。相反，如果数组或列表包含整数，则会写入具有指定位宽的非压缩整数。这意味着你可以使用 `BitPacked` 属性控制整数数组或列表项目的位宽。

对于字符串，不能使用 `BitPacked`；长度始终作为压缩整数写在字符串数据之前。

#### `long RangeBias`

`RangeBias` 可应用于除 `bool` 之外的所有序数类型。它允许你减少要写入的值，从而使其需要更少的位。在存储之前，从序数值中减去 `RangeBias` 中指示的值。例如，如果你的字段只有 500 到 550 之间的值，则该字段的数据类型必须是 16 位整数，因为 `byte` 的 8 位不够用。了解这一点后，可以使用 `BitPacked` 将所需的位宽从 16 位减少到 6 位。

`RangeBias` 的值为 500 会导致在序列化之前从实际值中减去 500。之后，剩余的 0 到 50 的值范围只需要 6 位。默认情况下，会序列化 16 位，但使用 `RangeBias` 为 500 和 `BitPacked` 为 6，只需要序列化 6 位。`RangeBias` 值也允许为负值。

> **提示**：使用 `DateTime` 值，你可以存储绝对时间点值。通过减去过去某个时间点的时钟周期数，可以减少要序列化的字节数。例如，如果你减去 2007 年 1 月 1 日的时钟周期数 (`RangeBias=0x8C8FB4EEA270000`)，则可以在 7 个字节 (`BitPacket=56`) 内序列化直到 2235 年 5 月 5 日的时间点。这样，与未指定的默认行为相比，你可以恰好节省一个字节（使用 7 个字节而不是 8 个字节）。

#### `ulong Scale`

与 `RangeBias` 类似，`Scale` 有助于在序列化值时节省位数。在序列化之前，字段值除以 `Scale` 的值。如果字段只包含奇数或只包含偶数值，则通过使用缩放因子 2 (`Scale=2`) 可以将值范围减半。`RangeBias` 和 `Scale` 也可以组合使用。但是，这里必须考虑操作的顺序。序列化的有效公式为：

```
y = (x - RangeBias) / Scale
```

反序列化时，使用以下公式：

```
x = y * Scale + RangeBias
```

> **注意**：`BitPacked` 选项仅适用于序数类型、`DateTime` 和 `TimeSpan`。`RangeBias` 和 `Scale` 同样适用于序数类型、`DateTime` 和 `TimeSpan`。但是，`RangeBias` 和 `Scale` 不适用于 `bool`。

#### `int ArraySize`

如果数组的大小是固定且已知的，则可以使用 `ArraySize` 指示固定大小，这样在每次序列化数组时，无需将大小放在项目之前。



`ArraySize` 不能为 `ArrayList` 实例和字符串指定。如果你要序列化的类仅包含一个简单数据类型的数组且没有其他字段，则可以为 `ArraySize` 指定 `–1`。这样，数组的长度可以是可变的，并且数组长度不得放在前面。在反序列化时，元素的数量可以根据缓冲区的长度和已知的简单数据类型大小来确定。

## `SerializationFlags` 标志

`SerializationFlags` 枚举提供了一些额外的提示来配置序列化，并包含以下成员：

- `DemandTrusted`：此标志适用于你可能序列化的类或结构，表示此类型的对象包含安全相关数据，并且在某些情况下可能无法进行序列化。不过，此标志似乎被 CLR 忽略了。
- `PointerNeverNull`：`PointerNeverNull` 可应用于引用类型的字段，包括类。此标志向系统指示某个字段永远不会为 null，因此无需在存储中反复保存相应的标记。数组也是类，可以为 null；因此，此指示也适用于数组字段。对于字符串，`PointerNeverNull` 没有效果，因为放在字符串前面的长度可以明确表明该字符串是否为 null。
- `FixedType`：`FixedType` 同样仅适用于指向类的字段，它表示该字段始终指向字段类型的实例，而绝不会指向其派生类的实例。对于密封类，此指示不是必需的，因为对于密封类，你已确定不可能存在派生类。对于数组，此标志没有意义。如果没有此标志，会在实际数据之前存储一个用于所使用类的内部标识符。此类型标识符是 .NET Micro Framework 可用类型内部列表中的一个类型编号。

以下附加标志是 `SerializationFlags` 的成员，可以应用，但在 .NET Micro Framework 2.0 和 2.5 版本中未使用：

- `Compressed`
- `ElementsNeverNull`
- `Encrypted`
- `Optional`

在清单 9-10 中，你可以看到如何使用属性优化二进制序列化过程。

**清单 9-10.** *使用属性优化二进制序列化*

```
using System;
using Microsoft.SPOT;
using System.Collections;

namespace BinarySerializationSample2
{
    public enum MyEnum { A, B, C };
    public interface IMyInterface
    {
        void SomeMethod();
    }

    [Serializable]
    public class MyClass : IMyInterface
    {
        public byte b = 0xAA;

        #region IMyInterface Members
        public void SomeMethod()
        {
        }
        #endregion
    }

    [Serializable]
    public sealed class MySealedClass
    {
        public byte b = 0xAA;
    }

    [Serializable]
    public struct MyStruct
    {
        public int a;
    }

    [Serializable]
    [SerializationHints(Flags = SerializationFlags.DemandTrusted)]
    public class MySerializableClass2
    {
        [SerializationHints(BitPacked = 1)]
        public readonly bool a;

        [SerializationHints(BitPacked = 3)]
        private byte b; //用于 0 - 7 的值

        [SerializationHints(BitPacked = 2)]
        private MyEnum c; //只有 3 个成员，因此 2 位就足够了

        [SerializationHints(BitPacked = 4, RangeBias = 10)]
        public uint d = 25; //用于 10 - 25 的值

        [SerializationHints(BitPacked = 4, RangeBias = 10, Scale = 2)]
        public uint e = 40; //用于 10 - 40 的偶数值

        public string f;
        private float g;

        //从 2007 年 1 月 1 日到 2235 年 5 月 5 日，需要 7 个字节而不是 8 个字节
        [SerializationHints(BitPacked = 56, RangeBias = 0x8C8FB4EEA270000)]
        private DateTime h = DateTime.Now;

        [SerializationHints(Flags = SerializationFlags.PointerNeverNull |
                             SerializationFlags.FixedType)]
    }
}
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XC09.fm` 第 206 页 2008 年 3 月 28 日星期五 上午 8:57

**206**

第 9 章 ■ 高级 .NET 微框架编程

```
private MyClass i = new MyClass();

[SerializationHints(Flags = SerializationFlags.PointerNeverNull)]
private MySealedClass j = new MySealedClass();

private IMyInterface k; //需要存储类型 ID

public MyStruct l;

[SerializationHints(ArraySize = 10,
    Flags = SerializationFlags.PointerNeverNull)]
public byte[] m = new byte[10];

//对于 4 位数组大小，可包含 0 到 15 个元素
[SerializationHints(BitPacked = 4,
    Flags = SerializationFlags.PointerNeverNull)]
public byte[] n = new byte[5];

[SerializationHints(Flags = SerializationFlags.PointerNeverNull)]
public ArrayList o = new ArrayList();
```

**注意事项、提示和经验教训**

如果要序列化包含类类型项的数组，则应将那些类定义为密封类，否则必须为每个项存储一个数据类型标识符。不存在像 `ElementFixedType` 这样的提示标志。

只有密封类类型的项才可能具有 `null` 值。在这种情况下，所有字段都会写入零字节，反序列化将返回一个未初始化的对象。对于非密封类中的 `null` 元素，尝试序列化时会出错。

如果将 `BitPacked` 应用于 `ArrayList` 字段，则如前所述，项的数量会以 `BitPacked` 指定的位宽放置在元素数据之前，而不是以压缩无符号整数的形式存储项的数量。例如，如果 `ArrayList` 包含整数项，则会以指定的位宽写入这些整数。

如果写入 `Type` 类型的字段，则会写入一个内部类型标识符。如前所述，此类型标识符是来自所有可用数据类型内部列表的类型编号。此列表仅包含应用程序中（直接）引用的类型，并且因应用程序而异。

**与其他设备交换数据**

遗憾的是，.NET 微框架的二进制序列化是特定的，因此在完整的 .NET Framework 和 .NET Compact Framework 中不可用，因此只有 .NET 微框架设备可以相互交换序列化数据。这极大地限制了其使用。

尽管如此，您可能还需要以简单的方式与 PC、笔记本电脑、PDA 或智能手机交换数据。

因此，我为完整的 .NET Framework 实现了二进制序列化，作为一个具有相同序列化和反序列化接口的类。该类也可用于 .NET Compact Framework，并且可以在本章目录下的 `BinarySerializationdesktopSample` 项目中找到。因此，您可以轻松地与前面提到的设备交换序列化数据。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 45](img/index-231_1.png)

`Kuhner_973-XC09.fm` 第 207 页 2008 年 3 月 28 日星期五 上午 8:57

第 9 章 ■ 高级 .NET 微框架编程

**207**

但是，原始版本的全部功能并未实现，因此您需要考虑一些限制：

- 带有类型 ID 的内部类型列表是另一个通信伙伴（例如，一台不为人熟知的 PC）的。因此，`Type` 数据类型的字段不可用。
- 由于内部类型 ID 未知，接口类型的字段不可用。
- 此外，您只能序列化密封类或带有 `FixedType` 提示标志的类的字段。
- 未实现数组和 `ArrayList` 类的序列化。
- 对于 `BitPacked`，您必须指定完整的字节，因此可能的值为 8、16、24、32、40、48、56 和 64 位。
- 未实现 `RangeBias` 和 `Scale`。

**将数据永久存储在闪存中**



### 扩展弱引用在 .NET Micro Framework 中的应用

借助 .NET Micro Framework 中的扩展弱引用，您可以将可序列化类型的对象紧凑且持久地存储在闪存中，这样即便设备断电重启，数据依然可用。

要使用此功能，您的设备必须支持在闪存中进行持久化存储。

若要在模拟器上执行，您需要先创建 .NET Micro Framework SDK 提供的独立示例模拟器项目 `EWRSampleEmulator`。模拟器编译完成后会自动注册，之后您可以在 .NET Micro Framework 应用程序的项目属性中，于 Micro Framework 选项卡页面上将其选为模拟器（参见图 9-1）。该模拟器在终止时会将其闪存内容存储到文件中，并在启动时加载该文件。

**图 9-1.** *选择 EWRSampleEmulator*

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC09.fm Page 208 Friday, March 28, 2008 8:57 AM

**208**

第 9 章 ■ 高级 .NET Micro Framework 编程

通常，在 .NET 中，对象一旦不再被引用，就会被垃圾回收器回收。被静态字段引用的对象永远不会被垃圾回收器回收和释放，它们会一直驻留在内存中，直到应用程序终止。使用弱引用，一方面可以引用对象（例如，通过静态字段），另一方面，如果内存不足，可以让垃圾回收器回收它们。

`ExtendedWeakReference` 类继承自 `System.WeakReference` 类（该类在完整 .NET Framework 中也可用），并位于 `Microsoft.SPOT` 命名空间中。`ExtendedWeakReference` 类是 .NET Micro Framework 特有的，它通过添加在闪存中持久化对象的能力来扩展 `System.WeakReference` 类。当将数据对象分配给 `ExtendedWeakReference` 时，数据会被紧凑地二进制序列化到闪存中，但仍会存在于 RAM 内存中。当系统内存不足时，垃圾回收器将回收 RAM 内存中的数据。如果之后（在断电重启后）再次需要该数据，可以随时从闪存中恢复。通过指定优先级，您可以告知垃圾回收器对象的重要性，并帮助垃圾回收器决定首先回收哪些对象。

现在，您将学习如何记录设备或模拟器的启动次数，以及如何使用 `ExtendedWeakReference` 将当前次数永久持久化到闪存中。首先，您需要声明一个 `ExtendedWeakReference` 类型的静态字段：

```
private static ExtendedWeakReference bootInfoExtendedWeakReference;
```

该字段必须是静态的，这样扩展弱引用就不会被垃圾回收器过早释放。否则，整个方法将无法工作。

此外，您需要一个可序列化的类，如清单 9-11 所示，该类包含要存储的数据。

**清单 9-11.** *保存要存储数据的可序列化类*

```
//the class to be stored into flash memory, the class must be serializable

[Serializable]

internal sealed class MyBootInfo

{

    private int bootCount;

    public MyBootInfo(int bootCount)

    {
        this.bootCount = bootCount;
    }

    public int BootCount

    {
        get { return this.bootCount; }
    }

}
```

此外，您需要一个唯一的选择器类来标识您的数据：

```
private static class MyUniqueSelectorType { }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC09.fm Page 209 Friday, March 28, 2008 8:57 AM

第 9 章 ■ 高级 .NET Micro Framework 编程

**209**

在您了解了所有声明之后，您将获得实际的完整程序代码，如清单 9-12 所示。

**清单 9-12.** *使用 Microsoft.SPOT.ExtendedWeakReference 类在闪存中持久化对象*

```
using System;

using Microsoft.SPOT;

namespace ExtendedWeakReferenceSample

{

    public class Program

    {

        //the weak reference, must be a static reference to work properly

        private static ExtendedWeakReference bootInfoExtendedWeakReference;

        //this the selector class to identify the data

        private static class MyUniqueSelectorType { }

        public static void Main()

        {

            //try to recover the data or create the weak reference

            bootInfoExtendedWeakReference =

                ExtendedWeakReference.RecoverOrCreate(

                    //unique type to prevent other code from accessing our data

                    typeof(MyUniqueSelectorType),

                    0, //id that refers to the data we care about

                    ExtendedWeakReference.c_SurvivePowerdown |

                    ExtendedWeakReference.c_SurviveBoot);

            //set how important the data is

            bootInfoExtendedWeakReference.Priority =

                (int)ExtendedWeakReference.PriorityLevel.Important;

            //try to get the persisted data

            //if we get the data, then putting it in the field myBootInfo creates a

            //strong reference to it, preventing the GC from collecting it

            MyBootInfo myBootInfo =

                (MyBootInfo)bootInfoExtendedWeakReference.Target;

            if (myBootInfo == null)

            {

                //the data could not be obtained

                Debug.Print("This is the first time the device booted " +

                    "or the data was lost.");

                myBootInfo = new MyBootInfo(1); //first initialization

            }

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC09.fm Page 210 Friday, March 28, 2008 8:57 AM

**210**

第 9 章 ■ 高级 .NET Micro Framework 编程

            else

            {

                //the data could be obtained, display info

                Debug.Print("Number of boots = " + myBootInfo.BootCount);

                //increment number of boots

                myBootInfo = new MyBootInfo(myBootInfo.BootCount + 1);

            }

            //setting the Target property causes to write the data to flash memory

            bootInfoExtendedWeakReference.Target = myBootInfo;

            //give the system time to save it to flash

            System.Threading.Thread.Sleep(2000);

        }

    }

}
```

首先，使用 `ExtendedWeakReference` 的静态方法 `RecoverOrCreate`，要么从闪存中读取并恢复已存储的扩展弱引用，要么创建一个新的扩展弱引用。

`RecoverOrCreate` 的第一个参数是选择器，其数据类型为 `System.Type`。在此示例中，将提供已声明的私有内嵌类 `MyUniqueSelectorType` 作为选择器；此内嵌类仅在其定义的类中可访问和可知。第二个参数是一个整数标识符。选择器和 ID 的组合唯一地描述了 `ExtendedWeakReference`。如果您在应用程序的多个部分或其他引用的程序集中使用扩展弱引用，则可以保证这些不同的引用不会被混淆，因为所使用的选择器类只有有限的可见性。因此，选择器与将要序列化的类或结构无关。

您也可以使用 `MyBootInfo` 类型作为选择器。如果 `MyBootInfo` 类可以从其他位置访问并且在那里可见，那么您的数据将不再是唯一的。

最后，`RecoverOrCreate` 方法接受 `flags` 参数，该参数描述了 `ExtendedWeakReference` 数据的持久性。如果数据在设备关闭后仍然存在，则必须指定常量 `ExtendedWeakReference.c_SurvivePowerdown`。如果数据在重新启动后仍可恢复，则必须指定 `ExtendedWeakReference.c_SurviveBoot`。

您可以组合这两个标志。这样，数据将在设备关闭和重启后仍然存在。

> **注意** 我不知道为什么需要使用常量来描述 `flags` 参数，而不能使用枚举。根据微软的说法，序列化起源于 SPOT（智能个人对象技术），即当今 .NET Micro Framework 的前身。



`ExtendedWeakReference` 公开了一个 `Priority` 属性，用于指示数据的重要性。`Priority` 是一个整数属性。然而，`ExtendedWeakReference` 类包含一个内嵌的 `PriorityLevel` 枚举（参见清单 9-13），其中已预定义了优先级的取值。因此，垃圾回收器会首先处理优先级为 `OkayToThrowAway` 的数据，然后是 `NiceToHave` 的数据，依此类推。

**清单 9-13.** *优先级*

```
public enum PriorityLevel
{
    OkayToThrowAway = 1000,
    NiceToHave = 500000,
    Important = 750000,
    Critical = 1000000,
    System = 10000000,
}
```

使用该枚举时，必须先将枚举值转换为整数，然后才能将其赋值给 `Priority` 属性。

引用的序列化数据可通过 `Target` 属性访问，该属性以对象形式公开数据实例。要访问数据，你需要一个与数据类型相同的强引用 `MyBootInfo`。数据通过 `Target` 属性被接收并赋值给强引用。如果闪存中尚未存储任何数据（例如首次启动时），且无法恢复数据，则 `Target` 返回 `null` 值。

如果 `myBootInfo` 字段的值为 `null`，则表示没有可用数据。这种情况可能发生在首次启动时，或者数据丢失时，此时计数器会被初始化为 `1`。如果 `myBootInfo` 不为 `null`，则表示存储的数据已成功恢复。在这种情况下，计数器会递增并打印输出。

随后，`myBootInfo` 包含当前的计数器值，通过将更新后的数据赋值给 `Target` 属性，该值将被持久化到闪存中。将数据赋值给 `Target` 属性会触发序列化操作，将数据写入闪存。

由于示例程序在序列化后会立即终止，你需要暂停应用程序，以便运行时环境（CLR）有足够的时间将数据写入闪存。

基于 `myBootInfo` 局部变量的强引用方法是必要的，因为如果不将其赋值给 `Target`，数据将不会被写入闪存。

### 总结

在本章中，你学习了如何编写多线程应用程序以执行并行任务。本章还介绍了在需要访问共享资源时同步线程的各种方法。你现在知道了如何使用弱委托来改善内存使用并避免内存泄漏。本章讨论了执行约束，以及如何使用它们来监控特定任务的执行时间。此外，你还了解了关于 .NET Micro Framework 二进制序列化的许多知识，以及如何使用特性来减小存储大小。

本章的源代码提供了一个 .NET Micro Framework 二进制序列化在完整 .NET Framework 和 .NET Compact Framework 上的实现，用于这些平台之间的简单数据交换。本章进一步描述了如何使用二进制序列化和扩展弱引用将数据永久存储在闪存中。

下一章将为你提供关于如何编写面向国际市场的全球化与本地化应用程序的信息。

---

## 第 10 章：全球化与本地化

**本**章首先关注的是 .NET Micro Framework 可以使用哪些类型的资源，以及如何使用它们。之后，你将学习如何在小设备上编写面向国际市场的多语言 .NET Micro Framework 应用程序。本章将介绍区域性，以及如何向 .NET Micro Framework 应用程序添加更多区域性。你将学习如何打印适合特定区域性的日期、时间和数字（称为全球化），以及如何使用附属程序集来隔离和嵌入已翻译的资源（称为本地化）。

### 资源

在 .NET Framework 中，资源用于将补充数据嵌入和部署到应用程序中，并隔离和嵌入应用程序的翻译内容。例如，你可以将图像、文本或整个文件嵌入到程序集中。你可以为特定语言或区域性创建资源，并且根据所选的当前区域性，应用程序可以加载相应的文本或图像。由于使用 .NET Micro Framework 的小型设备上不存在文件系统，因此额外的资源为应用程序部署补充数据提供了一种优雅的方式。

Visual Studio 为处理资源提供了出色的支持。

.NET Micro Framework 提供以下类型的资源：

- 字符串
- 图像
- 字体
- 二进制数据

.NET Micro Framework 支持以下图像格式：

- 位图
- JPEG
- GIF

不支持使用索引调色板的图像（例如 16 色和 256 色图像）。同样不支持的还有 PNG 和 TIFF 格式的图像，以及图标。

字体必须以特殊格式（`.tinyfnt` 文件格式）存在于 .NET Micro Framework 中。这种特殊格式使用固定大小的位图作为渲染字体的更简单方式。在 .NET Micro Framework 安装目录的 `Fonts` 子目录中，包含了两个示例 `.tinyfnt` 字体。要创建适合你应用程序的大小、样式和语言的其他字体，你可以使用 .NET Micro Framework SDK 中的 `TFConvert` 工具，从 TrueType 或 OpenType 字体文件创建 `.tinyfnt` 字体。要在应用程序中使用 `.tinyfnt` 字体，你需要将此类字体文件作为资源嵌入到程序集中。一旦创建了 `.tinyfnt` 字体文件，其大小和样式就无法再更改；它是固定的。要使用不同的大小和样式，你需要创建并使用不同的字体。

任何未被识别为文本、图像或字体的内容都将作为二进制资源存储。

#### 创建和编辑资源

使用项目模板创建的新 .NET Micro Framework 项目已经包含一个资源文件。你可以使用 Visual Studio 的菜单命令 `项目 ➤ 添加新项 ➤ 资源文件` 来添加新的资源文件（参见图 10-1）。

**图 10-1.** *添加新的资源文件*

你可以在解决方案资源管理器中双击以 `.resx` 结尾的条目，打开用于添加和编辑资源的设计器（参见图 10-2）。

在资源设计器中，你可以通过单击左侧的标题列来显示不同类型的资源（参见图 10-3）。

**图 10-2.** *资源设计器*

**图 10-3.** *显示不同的资源类型*

通过单击 `添加资源`（参见图 10-4），你可以从文件中添加现有资源，例如位图、.NET Micro Framework 字体或二进制文件。你也可以在此处添加新的字符串或位图。

**图 10-4.** *添加资源*



■**注意** 在 Visual Studio 中直接创建新的图像资源后，必须将颜色数从不受支持的 256 色更改为真彩色。

对于项目中的每个资源文件，都会生成一个源代码文件。该文件包含一个强类型资源类，用于简化对特定资源类型的访问。类型化资源类（参见清单 10-1）通过资源管理器和 `ResourceUtility` 类封装了对资源的访问。资源类会通过资源设计器与修改保持同步。单个资源的标识通过枚举进行，该枚举也是自动生成的。

**清单 10-1.** *自动生成的强类型资源类*

```
//------------------------------------------------------------------------------
// <auto-generated>
//     此代码由工具生成。
//     运行时版本:2.0.50727.312
//
//     对此文件的更改可能导致不正确的行为，并且如果
//     重新生成代码，这些更改将会丢失。
// </auto-generated>
//------------------------------------------------------------------------------

namespace ResourceSample
{
    internal class Resources
    {
        private static System.Resources.ResourceManager manager;

        // 创建并返回一个资源管理器对象。
        // 该对象仅创建一次。
        internal static System.Resources.ResourceManager ResourceManager
        {
            get
            {
                if ((Resources.manager == null))
                {
                    Resources.manager =
                        new System.Resources.ResourceManager(
                            // 限定资源名称
                            "ResourceSample.Resources",
                            // 包含资源的程序集
                            typeof(Resources).Assembly
                        );
                }
                return Resources.manager;
            }
        }

        // 根据给定的位图资源 ID，使用资源管理器访问位图资源的访问方法。
        internal static Microsoft.SPOT.Bitmap GetBitmap(
            Resources.BitmapResources id
        )
        {
            return
                ((Microsoft.SPOT.Bitmap)
                (Microsoft.SPOT.ResourceUtility.GetObject(ResourceManager, id)));
        }

        // 获取字体资源
        internal static Microsoft.SPOT.Font GetFont(Resources.FontResources id)
        {
            return
                ((Microsoft.SPOT.Font)
                (Microsoft.SPOT.ResourceUtility.GetObject(ResourceManager, id)));
        }

        // 获取字符串资源
        internal static string GetString(Resources.StringResources id)
        {
            return
                ((string)
                (Microsoft.SPOT.ResourceUtility.GetObject(ResourceManager, id)));
        }

        // 获取二进制资源
        internal static byte[] GetBytes(Resources.BinaryResources id)
        {
            return
                ((byte[])
                (Microsoft.SPOT.ResourceUtility.GetObject(ResourceManager, id)));
        }

        // 自动生成的字符串资源 ID
        // 数字没有固定的顺序
        [System.SerializableAttribute()]
        internal enum StringResources : short
        {
            HelloWorld = 3229,
            Copyright = 14498,
        }

        // 自动生成的二进制资源 ID
        [System.SerializableAttribute()]
        internal enum BinaryResources : short
        {
            MyPDF = 7905,
        }

        // 自动生成的字体资源 ID
        [System.SerializableAttribute()]
        internal enum FontResources : short
        {
            small = 13070,
        }

        // 自动生成的位图资源 ID
        [System.SerializableAttribute()]
        internal enum BitmapResources : short
        {
            MFsnowflake = 25406,
        }
    }
}
```

**使用资源**

为了检索资源数据，必须在应用程序中使用类型化资源类，如清单 10-2 所示。

资源类公开了以下用于类型化访问资源的方法：

- `string GetString()`
- `Microsoft.SPOT.Bitmap GetBitmap()`
- `Microsoft.SPOT.Font GetFont()`
- `byte[] GetBytes()`

**清单 10-2.** *使用资源*

```
using System;
using Microsoft.SPOT;
```



```csharp
namespace ResourceSample
{
    public class Program
    {
        public static void Main()
        {
            Debug.Print(
                Resources.GetString(Resources.StringResources.HelloWorld));
            Debug.Print(
                Resources.GetString(Resources.StringResources.Copyright));
            Bitmap bmp =
                Resources.GetBitmap(Resources.BitmapResources.MFsnowflake);
            Font font = Resources.GetFont(Resources.FontResources.small);
            byte[] buffer =
                Resources.GetBytes(Resources.BinaryResources.MyPDF);
        }
    }
}
```

### 区域性

在编程语境下，应用程序的全球化意味着让应用程序为国际市场做好准备。为此，需要进行多种准备工作；例如，必须正确解析和打印日期、时间、数字和货币。

因此，全球化应用程序必须处理并适配不同的区域性。区域性由语言定义，并可选择性地由区域定义。仅针对某种语言定义而不指定区域的区域性称为**非特定区域性**。

德语的非特定区域性为 `de`。德国境内的德语为 `de-DE`，奥地利境内的德语为 `de-AT`。如果你的应用程序支持这两种区域性，并且你尝试将 `de-CH`（瑞士德语）设为当前区域性，则该区域性不可用，因此如果可用，则会改用非特定区域性 `de`。如果你请求一个不可用的区域性，且该语言也没有对应的非特定区域性，则会使用名称为空（`""`）的**固定区域性**。这种方法称为资源回退机制。

在 .NET Micro Framework 中，与完整 .NET Framework 一样，区域性由 `System.CultureInfo` 类表示。在 Windows 下，几乎所有你能想到的区域性都已预定义，并且 .NET 应用程序可以确定并使用它们。在 .NET Micro Framework 中，只有两种区域性已预定义并可用，即固定区域性（`""`）和英语的非特定区域性（`en`）。不过，你可以创建并安装其他自定义区域性。

#### 创建和安装自定义区域性

在 .NET Micro Framework 中，区域性定义了日期、时间的格式化输出以及数字格式化的相关信息。格式信息以字符串参数形式指定。在表 10-1、10-2 和 10-3 中，你可以看到固定区域性的所有可用参数，分别展示了数字、日期和时间值。

**表 10-1.** *固定区域性的数字值*

| 名称 | 值 |
|------|-------|
| `NumberDecimalSeparator` | `.` |
| `NumberGroupSeparator` | `,` |
| `NumberGroupSizes` | `3` |
| `NegativeSign` | `-` |
| `PositiveSign` | `+` |

**表 10-2.** *固定区域性的日期值*

| 名称 | 值 |
|------|-------|
| `DateSeparator` | `/` |
| `LongDatePattern` | `dddd, dd MMMM yyyy` |
| `ShortDatePattern` | `MM/dd/yyyy` |
| `YearMonthPattern` | `yyyy MMMM` |
| `MonthDayPattern` | `MMMM dd` |
| `MonthNames` | `January|February|March|April|May|June|July|August|September|October|November|December` |
| `AbbreviatedMonthNames` | `Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec` |
| `DayNames` | `Sunday|Monday|Tuesday|Wednesday|Thursday|Friday|Saturday` |
| `AbbreviatedDayNames` | `Sun|Mon|Tue|Wed|Thu|Fri|Sat` |

**表 10-3.** *固定区域性的时间值*

| 名称 | 值 |
|------|-------|
| `TimeSeparator` | `:` |
| `LongTimePattern` | `HH:mm:ss` |
| `ShortTimePattern` | `HH:mm` |
| `AMDesignator` | `AM` |
| `PMDesignator` | `PM` |

区域性的参数数据作为资源字符串嵌入在一个或多个单独的程序集中。包含区域性资源的程序集名称必须以 `mscorlib` 开头，并且该程序集必须由主程序集引用。只有当应用程序引用区域性程序集时，它才会被部署。

如果你决定每个程序集只嵌入一个区域性，则必须将区域性名称附加到 `mscorlib` 之后，并用点号分隔。因此，你需要将 `de-DE` 区域性存储在 `mscorlib.de-DE` 资源程序集中。你可以将德语的一个非特定区域性和多个区域子区域性放入名为 `mscorlib.de` 的程序集中。你也可以将多个不同的区域性存储在 `mscorlib.resources` 程序集中。搜索顺序始终相同。

为了查找区域性定义，会检查应用程序引用的所有程序集。首先，在程序集中搜索 `mscorlib.<语言>-<区域>`，然后是 `mscorlib.<语言>`、`mscorlib.resources`，最后是 `mscorlib` 本身。

你不需要为每个区域性指定所有参数，因为资源使用了回退机制。如果某个区域性未指定某个参数，则会（如果可用）在其具有相应语言的非特定父区域性下查找，然后在固定区域性下查找。

你需要为区域性命名资源文件，使其名称与要存储的区域性名称完全相同，并且需要将该资源文件放置在 `System.Globalization.Resources.CultureInfo` 命名空间中。

要添加区域性，请遵循以下步骤：

1.  首先，你需要为 .NET Micro Framework 类库程序集创建一个新项目。如前所述，你必须为类库项目命名。新项目中自动创建的 `Class1.cs` 文件是不需要的，因此你应该将其删除。

2.  接着，你需要在项目属性的“应用程序”选项卡页面上，将项目的默认命名空间更改为 `System.Globalization.Resources.CultureInfo`（参见图 10-5）。

3.  现在，添加一个新的资源文件，其名称为所需的区域性（例如 `de` 或 `de-DE`）。通过单击菜单项“项目” ➤ “添加新项” ➤ “资源文件”来完成此操作。在解决方案资源管理器中，你可以看到扩展名为 `.resx` 的新资源文件。图 10-6 显示了一个包含多个混合区域性的解决方案。

4.  对于新的资源文件，会自动创建一个类型化的资源类，并作为子项添加在其下方。此类是不需要的，应予以删除。为了确保每次更改资源后不会重新创建此类，你需要在“属性”窗口中清除参数 `自定义工具` 的值，该值当前为 `ResXFileCodeGenerator`（参见图 10-7）。

5.  在解决方案资源管理器中双击新创建的资源，将打开资源设计器，如图 10-8 所示。在这里，可以创建和编辑上述参数作为资源字符串。



然而，每次为新的区域性收集文化信息、创建资源文件并添加所有资源字符串是一项非常繁琐的工作。因此，我编写了一个名为 `CultureViewer` 的工具（见图 10-9），用于自动化此过程。该应用程序会列出 Windows 下所有可用的区域性，并显示其所有参数及对应值。如果这还不够，它还能让你将选定的区域性（包括所有参数值）导出为包含字符串资源的资源文件。你唯一需要做的就是把导出的 `.resx` 文件添加到项目中，这样新的区域性就可以使用了。

你可以在本章目录的 `CultureViewer` 项目中找到 `CultureViewer` 工具。

**图 10-9.** *区域性查看器*

> **提示** `CultureViewer` 工具始终导出完整的参数集。那些与其父区域性（如果存在）或内置的固定区域性中相同的参数值，可以手动删除，因为它们可以通过资源回退机制从上级区域性中确定。

### 格式化日期、时间和数字

现在你已经了解了如何创建区域性，接下来将学习如何使用它们。清单 10-3 演示了区域性的用法。日期、时间和数字会按照各自区域性的典型格式进行格式化并输出。

**清单 10-3.** *使用区域性*

```
using System;
using Microsoft.SPOT;
using System.Threading;
using System.Globalization;

namespace CultureSample
{
    public class Class1
    {
        public static void Main()
        {
            Debug.Print(string.Empty);
            ListAvailableCultures();
            PrintSamples(CultureInfo.CurrentUICulture);
            PrintSamples(new CultureInfo("en"));
            PrintSamples(new CultureInfo("de-DE"));
            PrintSamples(new CultureInfo("de-AT"));
            PrintSamples(new CultureInfo("fr-FR"));

            CultureInfo culture;
            culture = new CultureInfo("de-CH");
            Debug.Print("Culture de-CH will fallback to '" + culture.Name + "'");
            culture = new CultureInfo("fr-BE");
            Debug.Print("Culture fr-BE will fallback to '" + culture.Name + "'");
            Debug.Print(string.Empty);
        }

        private static void ListAvailableCultures()
        {
            CultureInfo[] cultures =
                CultureInfo.GetCultures(CultureTypes.AllCultures);
            Debug.Print("Available cultures:");
            foreach (CultureInfo culture in cultures)
                Debug.Print("Culture='" + culture.Name + "'");
            Debug.Print(string.Empty);
        }

        private static void PrintSamples(CultureInfo culture)
        {
            ResourceUtility.SetCurrentUICulture(culture);
            DateTime dt = DateTime.Now;
            Debug.Print("Requested Culture '" + culture.Name + "'");
            Debug.Print("Current Culture '" +
                CultureInfo.CurrentUICulture.Name + "'");
            Debug.Print("FullDateTime=LongDate+LongTime: " + dt.ToString("F"));
            Debug.Print("GeneralLongTime=ShortDate+LongTime: " +
                dt.ToString("F"));
            Debug.Print("LongDate: " + dt.ToString("D"));
            Debug.Print("ShortDate: " + dt.ToString("d"));
            Debug.Print("LongTime: " + dt.ToString("T"));
            Debug.Print("ShortTime: " + dt.ToString("t"));
            Debug.Print("YearMonth: " + dt.ToString("y")); //or Y
            Debug.Print("MonthDay: " + dt.ToString("m")); // or M
            Debug.Print((-1234567.89).ToString());
            Debug.Print(string.Empty);
        }
    }
}
```

首先，会列出所有可用的区域性。它们通过以下方法收集：

```
CultureInfo[] cultures = CultureInfo.GetCultures(CultureTypes.AllCultures);
```

在进行任何输出之前，你需要通过编程方式将所需的区域性选为当前区域性。当前区域性会被全局使用，所有格式化方法都会引用它。你可以通过 `ResourceUtility` 类的 `SetCurrentUICulture` 方法来设置当前区域性。

之后的所有输出都会考虑当前区域性。



你不能像在完整版 .NET Framework 中那样，将单个 `Culture` 或 `IFormatProvider` 传递给 `ToString` 方法。

在代码末尾，将演示回退机制的功能。如果你尝试创建一个不存在的区域性的实例，则会创建一个下一个可能的更通用区域性的对象。清单 10-3 中的应用程序将生成以下输出：

```
Available cultures:
Culture='en'
Culture=''
Culture='nl-NL'
Culture='es'
Culture='fr-FR'
Culture='de-AT'
Culture='de-DE'
Culture='de'
```

```
Requested Culture ''
Current Culture ''
FullDateTime=LongDate+LongTime: Wednesday, 07 February 2007 00:10:53
GeneralLongTime=ShortDate+LongTime: Wednesday, 07 February 2007 00:10:53
LongDate: Wednesday, 07 February 2007
ShortDate: 02/07/2007
LongTime: 00:10:53
ShortTime: 00:10
YearMonth: 2007 February
MonthDay: February 07
-1234567.89

Requested Culture 'en'
Current Culture 'en'
FullDateTime=LongDate+LongTime: Wednesday, February 07, 2007 12:10:53 AM
GeneralLongTime=ShortDate+LongTime: Wednesday, February 07, 2007 12:10:53 AM
LongDate: Wednesday, February 07, 2007
ShortDate: 2/7/2007
LongTime: 12:10:53 AM
ShortTime: 12:10 AM
YearMonth: February, 2007
MonthDay: February 07
-1234567.89

Requested Culture 'de-DE'
Current Culture 'de-DE'
FullDateTime=LongDate+LongTime: Mittwoch, 7. Februar 2007 00:10:53
GeneralLongTime=ShortDate+LongTime: Mittwoch, 7. Februar 2007 00:10:53
LongDate: Mittwoch, 7. Februar 2007
ShortDate: 07.02.2007
LongTime: 00:10:53
ShortTime: 00:10
YearMonth: Februar 2007
MonthDay: 07 Februar
-1234567,89

Requested Culture 'de-AT'
Current Culture 'de-AT'
FullDateTime=LongDate+LongTime: Mittwoch, 07. Februar 2007 00:10:53
GeneralLongTime=ShortDate+LongTime: Mittwoch, 07. Februar 2007 00:10:53
LongDate: Mittwoch, 07. Februar 2007
ShortDate: 07.02.2007
LongTime: 00:10:53
ShortTime: 00:10
YearMonth: Februar 2007
MonthDay: 07 Februar
-1234567,89

Requested Culture 'fr-FR'
Current Culture 'fr-FR'
FullDateTime=LongDate+LongTime: mercredi 7 février 2007 00:10:53
GeneralLongTime=ShortDate+LongTime: mercredi 7 février 2007 00:10:53
LongDate: mercredi 7 février 2007
ShortDate: 07/02/2007
LongTime: 00:10:53
ShortTime: 00:10
YearMonth: février 2007
MonthDay: 7 février
-1234567,89
```

`Culture de-CH` 将回退到 `'de'`

`Culture fr-BE` 将回退到 `''`

**注意** 在 .NET Micro Framework 中，以 `"N"` 格式输出浮点数时仍存在一个 bug。如果小数分隔符是逗号，千位分隔符是句点（这在德国很常见），那么，例如，`1234567.89` 会输出为 `1,234.567.89`，而不是 `1.234.567,89`。

`NumberGroupSizes` 参数描述了数字分组的规模。在大多数情况下，数字分组以千位分组的形式形成。在某些区域性中，分组也可以具有不同的大小，例如在印度就很常见。对于这种区域性，`NumberGroupSizes` 的值为 `"3|2"`。

不同大小的分组虽然在完整版 .NET Framework 中是可能的，但在 .NET Micro Framework 中会导致错误。

### 持久化当前区域性

当你为嵌入式应用程序更改了当前区域性后，你可能希望在设备断电重启后持久化这些更改。使用 `ResourceUtility.SetCurentUICulture` 方法，你可以永久设置当前区域性。`ResourceUtility` 类通过使用 `ExtendedWeakReference` 将当前区域性永久存储在闪存中来保留它，正如第 9 章关于扩展弱引用的讨论中所述，前提是你的设备支持此功能。

### 多语言应用程序

在以下部分中，你将学习如何创建和使用附属程序集来隔离和嵌入已翻译的资源，并且你将看到如何在运行时更改语言。

#### 附属程序集

应用程序使用初始语言的文本和消息进行开发。需要稍后翻译的文本、图片和其他资源必须作为资源存储。应用程序的翻译内容存储在附属程序集中。你可以为可执行文件 (`.exe`) 和库程序集 (`.dll`) 创建附属程序集，并且一个附属程序集包含恰好一个区域性的翻译。你可以为更多语言添加附属程序集，而无需更改应用程序代码，但只有包含所选语言或区域性必要翻译的相应附属程序集才会被加载到内存中。

附属程序集始终具有文件扩展名 `.dll`，并且通常不包含程序代码。在完整版 .NET Framework 中，附属程序集放置在以相应区域性命名的单独子目录中；程序集和资源文件的名称与原始文件相同。但是 .NET Micro Framework 没有文件系统，因此区域性名称会附加到程序集名称之后。

翻译内容通过资源回退机制方法进行查找。例如，对于名为 `MyAssembly.exe` 的程序集，其区域性 `de-DE` 的资源会依次在程序集 `MyAssembly.de-DE.dll`、`MyAssembly.de.dll`、`MyAssembly.resources.dll` 以及最终的 `MyAssembly.exe` 本身中搜索。

#### 创建附属程序集

现在，你将通过一个具体示例学习如何创建附属程序集。你可以在本章目录中找到 `LocalizationSample` 示例项目的源代码。此应用程序的主要或默认语言是英语。这意味着应用程序显示的所有文本都是英文，并作为字符串资源存储在可执行文件中，并且没有附属程序集时，只能看到英文文本。该示例演示了如何添加德语翻译，以便在选择此语言后，文本以德语或区域性显示。附属程序集包含中性区域性 `de` 的文本，因此对于区域性 `de-DE`、`de-AT`、`de-CH` 等，将通过资源回退机制方法加载此附属程序集。

创建附属程序集的过程类似于添加新的区域性。正如你已经了解的，区域性的定义同样作为字符串资源添加到附属程序集中。

要创建新的附属程序集，你需要完成以下步骤：

1. 通过选择 **文件 ➤ 新建项目**，为附属程序集向你的应用程序解决方案中添加一个新的 .NET Micro Framework 类库项目。你必须像这样命名新程序集：`<要翻译的程序集名称>.<区域性名称>`。对于此示例，你需要将其命名为 `LocalizationSample.de`。

2. 自动添加的 `Class1.cs` 源文件是不需要的，你可以安全地将其删除。

3. 你必须将附属程序集的默认命名空间设置为与原始程序集相同的值。对于我们的示例，它是 `LocalizationSample`。为此，请在项目属性的 **应用程序** 选项卡页面上，将默认命名空间更改为 `LocalizationSample`。



**4.** 现在，你需要为原始程序集的每个资源文件添加一个同名的新的资源文件。你可以通过菜单命令 `Project ➤ New Item ➤ Resource File` 来执行此操作。请注意，一个程序集可能包含多个资源文件。使用 .NET Micro Framework 应用程序项目模板创建的应用程序，默认会有一个名为 `Resources.resx` 的资源文件。你可以在解决方案资源管理器中看到新创建的资源文件；它们将以 `.resx` 文件扩展名标识。

**5.** 每个新的资源文件都会自动生成一个对应的强类型资源类。你不需要这个类，应该手动将其删除。为了避免在更改资源文件后自动重新创建此类，你需要在属性窗口中清除资源的 `Custom Tool` 参数，该参数的值为 `ResXFileCodeGenerator`。

**6.** 在解决方案资源管理器中双击其中一个新创建的资源文件，以打开资源设计器。在此设计器中，你可以将翻译后的文本作为资源字符串添加和编辑。资源字符串的名称必须与原始应用程序中的名称相同。

翻译资源不仅限于文本；可以对所有可能的资源类型进行本地化。如果你没有向附属程序集添加资源，由于原始应用程序的资源回退机制，该资源仍会被加载。

**7.** 最后，要部署附属程序集，主应用程序必须引用它。

如果应用程序和附属程序集在同一个解决方案中，你可以添加项目引用；参见图 10-10。

如果你部署并启动新应用程序，文本仍将以英语显示；默认情况下，会选择固定区域性。在首次访问资源之前，必须更改当前区域性。在我们的示例中，通过以下方法调用来更改当前区域性：

`ResourceUtility.SetCurrentUICulture(new CultureInfo("de-DE"));`

如果缺少 `de-DE` 区域性，并且只有中性区域性 `de` 可用，则运行时环境会将当前区域性设置为 `de`。当然，也可以通过以下方法调用直接选择德语的中性区域性：

`ResourceUtility.SetCurrentUICulture(new CultureInfo("de"));`

切换语言后，你将看到本地化为德语的文本。

### 在运行时更改语言

当通过自动创建的强类型资源类首次访问资源时，会为当前区域性创建并分配一个新的资源管理器（参见清单 10-4）。资源类会忽略后续的区域性更改，因为资源管理器仍然为旧的区域性存在。

**清单 10-4.** *资源类的 ResourceManager 属性*

```
internal class Resources
{
    private static System.Resources.ResourceManager manager;

    internal static System.Resources.ResourceManager ResourceManager
    {
        get
        {
            if ((Resources.manager == null))
            {
                Resources.manager = new System.Resources.ResourceManager(
                    "LocalizationSample.Resources",
                    typeof(Resources).Assembly);
            }
            return Resources.manager;
        }
    }
    …
}
```

此问题的一个解决方案是手动创建你自己的资源管理器。但你必须放弃强类型资源类带来的便利。另一种方法是通过将 `manager` 字段赋值为 `null` 来重置资源管理器，这样在下次访问资源时，会再次实例化一个新的资源管理器对象。不幸的是，`manager` 字段是私有的，并且其属性是只读的。因此，无法从资源类外部修改该字段。向资源类添加一个重置该成员的方法也不是正确的方法，因为每次通过 Visual Studio 修改资源后，资源类都会自动重新生成，并且资源自身的代码扩展将会丢失。

解决这个问题的关键是反射。通过反射，你可以动态访问私有字段等成员（参见清单 10-5）。

**清单 10-5.** *使用反射访问私有字段*

```
FieldInfo fieldInfo =
    typeof(Resources).GetField("manager",
    BindingFlags.NonPublic | BindingFlags.Static);
fieldInfo.SetValue(null, null);
```

当再次访问资源时，会为在此期间已更改的区域性初始化一个新的资源管理器，并且所有文本和其他资源都将再次从新的区域性中获取（参见清单 10-6）。

**清单 10-6.** *一个支持运行时语言切换的多语言应用程序*

```
using System;
using System.Globalization;
using System.Reflection;
using Microsoft.SPOT;

namespace LocalizationSample
{
    public class Program
    {
        public static void Main()
        {
            ResourceUtility.SetCurrentUICulture(new CultureInfo("de-DE"));
            Debug.Print("Current UI Culture='" +
                CultureInfo.CurrentUICulture.Name +
                "'");
            Debug.Print(
                Resources.GetString(Resources.StringResources.HelloWorld));

            ResourceUtility.SetCurrentUICulture(new CultureInfo("en"));
            Debug.Print("Current UI Culture='" +
                CultureInfo.CurrentUICulture.Name +
                "'");

            //我们需要重置资源管理器
            //因为语言在运行时被更改了
            ResetResourceManager();

            Debug.Print(
                Resources.GetString(Resources.StringResources.HelloWorld));
        }

        private static void ResetResourceManager()
        {
            FieldInfo fieldInfo =
                typeof(Resources).GetField("manager",
                BindingFlags.NonPublic |
                BindingFlags.Static);
            fieldInfo.SetValue(null, null);
        }
    }
}
```

### 总结

在本章中，你学到了很多关于资源的知识。你现在知道了 .NET Micro Framework 支持哪些类型的资源，以及如何在应用程序中嵌入和使用它们。

本章介绍了区域性，以及如何向 .NET Micro Framework 应用程序添加更多区域性。它还介绍了一个自动生成区域性定义的工具，并演示了如何使用这些定义来添加自定义区域性。你学习了如何打印适合特定区域性的日期、时间和数字。你现在知道了什么是附属程序集，资源回退机制是如何工作的，以及如何利用资源和区域性为国际市场创建多语言应用程序。本章还描述了如何持久化当前区域性以使其在断电后仍然有效，以及如何在运行时更改区域性（语言）。

本章的知识对于下一章（涵盖图形和图形用户界面）非常有用。



# 图形与图形用户界面

许多资源受限的设备并不需要复杂的图形显示。它们通过按钮和 LED 指示灯或简单的文本显示来提供直观的用户界面。然而，对于需要提供带有详细图形显示的复杂用户界面的设备，需求正在日益增长。如果你的设备配有彩色 LCD 显示屏，.NET Micro Framework 提供了对它的内置支持。

在本章中，我们将探讨如何使用 .NET Micro Framework 创建图形和图形用户界面，以便在 LCD 显示屏上呈现。你将首先学习如何使用 `Bitmap` 类直接在显示屏上绘图，随后在本章后面部分，你将学习如何使用一种为 .NET Micro Framework 定制的精简版 Windows Presentation Foundation (WPF) 来创建复杂的图形用户界面和交互。本章的这一部分将介绍各种内置组件，并描述何时以及如何使用它们。例如，你将学习如何构建丰富的列表框菜单、构建文本和图像显示、响应用户输入，以及实现自定义用户界面元素。

由于图像是作为资源嵌入到程序集中的，因此你应该已经阅读过第 10 章中关于资源的部分。

即使你不直接操作位图，而是使用更丰富的表示类来编写图形应用程序，你也应该熟悉本章第一部分介绍的位图信息，因为表示类在内部使用位图进行绘制；这些信息也有助于派生自定义控件。

## 使用 `Bitmap` 类在显示屏上绘图

`Bitmap` 类支持设置特定像素以及绘制图形元素，例如线条、矩形和椭圆。你还可以使用它来绘制其他图像以及使用不同字体的文本。我们将在本章后面详细探讨这些功能中的大部分。

你可以在 `Microsoft.SPOT.Graphics.dll` 程序集的 `Microsoft.SPOT` 命名空间中找到 `Bitmap` 类。为了让你概览其功能，清单 11-1 展示了 `Bitmap` 类。

> **注意** `Bitmap` 类还拥有未在清单 11-1 中列出的其他成员，因为它们已被标记为过时。你不需要它们，因为它们只提供了其他不灵活的重载。这些方法似乎是为微软智能个人对象技术（SPOT）手表的黑白显示屏设计的，因为大多数过时的方法都缺少颜色参数。

### 清单 11-1. `Microsoft.SPOT.Bitmap` 类

```
using Microsoft.SPOT.Presentation.Media;
using System;

namespace Microsoft.SPOT
{
    public sealed class Bitmap : MarshalByRefObject
    {
        // 常量
        public const ushort OpacityOpaque = 256;
        public const ushort OpacityTransparent = 0;

        // 静态属性
        public static readonly int CenterX;
        public static readonly int CenterY;
        public static readonly int MaxHeight;
        public static readonly int MaxWidth;

        // 构造函数
        public Bitmap(byte[] imageData, Bitmap.BitmapImageType type);
        public Bitmap(int width, int height);

        // 确定尺寸
        public int Height { get; }
        public int Width { get; }

        // 擦除位图
        public void Clear();

        // 绘制像素
        public Color GetPixel(int xPos, int yPos);
        public void SetPixel(int xPos, int yPos, Color color);

        // 绘制线条
        public void DrawLine(Color color, int thickness,
            int x0, int y0, int x1, int y1);

        // 绘制矩形
        public void DrawRectangle(Color colorOutline, int thicknessOutline,
            int x, int y, int width, int height,
            int xCornerRadius, int yCornerRadius,
            Color colorGradientStart,
            ...
        );
    }
}
```



`int xGradientStart, int yGradientStart,`

`Color colorGradientEnd,`

`int xGradientEnd, int yGradientEnd,`

`ushort opacity);`

**// 绘制椭圆**

`public void DrawEllipse(Color colorOutline,`

`int x, int y,`

`int xRadius, int yRadius);`

`public void DrawEllipse(Color colorOutline,`

`int thicknessOutline,`

`int x, int y,`

`int xRadius, int yRadius,`

`Color colorGradientStart,`

`int xGradientStart, int yGradientStart,`

`Color colorGradientEnd,`

`int xGradientEnd, int yGradientEnd,`

`double opacity);`

**// 绘制其他图像**

`public void DrawImage(int xDst, int yDst,`

`Bitmap bitmap,`

`int xSrc, int ySrc, int width, int height);`

`public void DrawImage(int xDst, int yDst,`

`Bitmap bitmap,`

`int xSrc, int ySrc, int width, int height,`

`ushort opacity);`

`public void StretchImage(int xDst, int yDst, Bitmap bitmap,`

`int width, int height, ushort opacity);`

**// 绘制文本**

`public void DrawText(string text, Font font, Color color, int x, int y);`

`public void DrawTextInRect(string text, int x, int y, int width, int height, uint dtFlags, Color color, Font font);`

`public bool DrawTextInRect(ref string text,`

`ref int xRelStart, ref int yRelStart,`

`int x, int y, int width, int height,`

`uint dtFlags, Color color, Font font);`

**// 将内容刷新到显示设备**

`public void Flush();`

`public void Flush(int x, int y, int width, int height);`

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm Page 238 Tuesday, March 25, 2008 3:40 PM

**238**

第 11 章 ■ 图形与图形用户界面

**// 设置透明度**

`public void MakeTransparent(Color color);`

**// 裁剪**

`public void SetClippingRectangle(int x, int y, int width, int height);`

`public enum BitmapImageType`

`{`

`TinyCLRBitmap = 0,`

`Gif = 1,`

`Jpeg = 2,`

`Bmp = 3,`

`}`

`}`

`}`

#### 使用位图

在 .NET Micro Framework 项目中使用位图时，无需创建 .NET Micro Framework 窗口应用程序。这类应用程序适用于更复杂但更丰富的表示类。要使用位图，只需创建一个简单的控制台应用程序，但需要在项目中添加对 `Microsoft.SPOT.Graphics.dll` 库的引用。

你可以使用 .NET Micro Framework 附带的示例模拟器轻松测试应用程序。该模拟器配备了一个彩色 QVGA（320×240）显示屏，颜色深度为每像素 16 位。你将在下一章（涵盖硬件模拟）中了解如何配置模拟器显示。

`Bitmap` 类提供了两个构造函数。一个基于指定的二进制图像数据创建位图，另一个创建特定大小的空位图。以下代码创建了一个与显示屏大小相同的空位图：

```
ScreenMetrics metrics = ScreenMetrics.GetMetrics();
Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);
```

显示屏的分辨率在运行时通过 `ScreenMetrics` 类确定，该类位于 `Microsoft.SPOT.Graphics.dll` 的 `Microsoft.SPOT.Hardware` 命名空间中。

新位图的颜色为黑色，此时你还看不到它显示出来：位图保存在内存中，因此你可以先在其上绘制，然后再显示。图形坐标以像素为单位指定，原点坐标为 `(0, 0)`，位于左上角。以下代码将在位图上从左上角到右下角绘制一条白色线条：

```
bmp.DrawLine(Microsoft.SPOT.Presentation.Media.Color.White, // 颜色
1, // 线条粗细
0, 0, // 起点
bmp.Width, bmp.Height); // 终点
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 56](img/index-263_1.png)

![Image 57](img/index-263_2.png)

Kuhner_973-XC11.fm Page 239 Tuesday, March 25, 2008 3:40 PM

第 11 章 ■ 图形与图形用户界面

**239**

> **注意** 当前版本的 .NET Micro Framework 未使用粗细参数。这意味着不支持绘制粗细大于 1 像素的线条。

#### 将位图刷新到显示屏

上述绘制操作不会自动将线条显示到你的显示屏上。



绘制操作是在内存中的位图缓冲区上进行的。你需要调用位图的`Flush`方法，才能将其显示在屏幕上。

调用`bmp.Flush()`方法会将整个位图复制到显示屏上，如图 11-1 所示。

**图 11-1.** *刷新整个位图*

还有另一种`Flush`方法，允许你仅将位图的一部分复制到显示屏上。使用以下代码片段代替之前的代码，将只复制一个矩形区域到显示屏上，如图 11-2 所示：

```
bmp.Flush(bmp.Width / 2 - 50, //left
          bmp.Height / 2 - 50, //top
          100,                 //width
          100);                //height
```

**图 11-2.** *刷新部分位图*

也可以从不同的源位图刷新到你的屏幕。

> **注意** 为了将位图刷新到显示屏上，你需要创建一个与显示屏尺寸完全相同的源位图，即使你只将部分内容刷新到显示屏上也是如此。

**使用颜色**

在前面的示例中，你看到了如何绘制一条白线。在.NET Micro Framework 中，颜色通过`Microsoft.SPOT.Presentation.Media.Color`枚举类型来表示，该枚举位于`Microsoft.SPOT.Graphics.dll`库中。这个枚举只有`Black`和`White`两个成员。

但是，你可以使用`Microsoft.SPOT.Presentation.Media.ColorUtility`类，根据红、绿、蓝（RGB）强度值创建自定义颜色。该类有一个静态方法`ColorFromRGB`，用于根据指定的 RGB 强度分量创建自定义颜色。表 11-1 列出了完整.NET Framework 中的已知颜色及其 RGB 强度值。你可以使用该表中的 RGB 值与`ColorUtility.ColorFromRGB`方法。例如，要创建黄色，你需要使用以下代码：

```
Color yellowColor = ColorUtility.ColorFromRGB(0xFF, 0xFF, 0x00);
```

黄色是红色和绿色的混合。红、绿、蓝强度值以字节形式接受，范围从 0 到 255（十六进制为`0xFF`）。颜色值实际上是一个 32 位整数，使用 24 位来存储 RGB 值。可以直接将一个整数强制转换为颜色值：`Color pinkColor = (Color)0xCBC0FF; // BBGGRR (R=0xFF, G=0xC0, B=0xCB)`

`ColorUtility`类有三个辅助方法——`GetRValue`、`GetGValue`和`GetBValue`——用于将颜色分解为红、绿、蓝分量。

`ScreenMetrics`类提供了`BitsPerPixel`属性，用于确定硬件配置所支持的色彩深度。

要为单个像素设置颜色，你可以使用`Bitmap`类的`SetPixel`方法。该方法接受 x 和 y 坐标以及新的颜色值。`GetPixel`方法将返回位图上特定像素的颜色值。

**表 11-1.** *已知颜色及其 RGB 值*

| 名称 | 红色 | 绿色 | 蓝色 |
| :--- | :--- | :--- | :--- |
| AliceBlue | `0xF0` | `0xF8` | `0xFF` |
| AntiqueWhite | `0xFA` | `0xEB` | `0xD7` |
| Aqua | `0x00` | `0xFF` | `0xFF` |
| Aquamarine | `0x7F` | `0xFF` | `0xD4` |
| Azure | `0xF0` | `0xFF` | `0xFF` |
| Beige | `0xF5` | `0xF5` | `0xDC` |
| Bisque | `0xFF` | `0xE4` | `0xC4` |
| Black | `0x00` | `0x00` | `0x00` |
| BlanchedAlmond | `0xFF` | `0xEB` | `0xCD` |
| Blue | `0x00` | `0x00` | `0xFF` |
| BlueViolet | `0x8A` | `0x2B` | `0xE2` |
| Brown | `0xA5` | `0x2A` | `0x2A` |
| BurlyWood | `0xDE` | `0xB8` | `0x87` |
| CadetBlue | `0x5F` | `0x9E` | `0xA0` |
| Chartreuse | `0x7F` | `0xFF` | `0x00` |
| Chocolate | `0xD2` | `0x69` | `0x1E` |
| Coral | `0xFF` | `0x7F` | `0x50` |
| CornflowerBlue | `0x64` | `0x95` | `0xED` |
| Cornsilk | `0xFF` | `0xF8` | `0xDC` |
| Crimson | `0xDC` | `0x14` | `0x3C` |
| Cyan | `0x00` | `0xFF` | `0xFF` |
| DarkBlue | `0x00` | `0x00` | `0x8B` |
| DarkCyan | `0x00` | `0x8B` | `0x8B` |
| DarkGoldenrod | `0xB8` | `0x86` | `0x0B` |
| DarkGray | `0xA9` | `0xA9` | `0xA9` |
| DarkGreen | `0x00` | `0x64` | `0x00` |
| DarkKhaki | `0xBD` | `0xB7` | `0x6B` |
| DarkMagenta | `0x8B` | `0x00` | `0x8B` |
| DarkOliveGreen | `0x55` | `0x6B` | `0x2F` |
| DarkOrange | `0xFF` | `0x8C` | `0x00` |
| DarkOrchid | `0x99` | `0x32` | `0xCC` |
| DarkRed | `0x8B` | `0x00` | `0x00` |
| DarkSalmon | `0xE9` | `0x96` | `0x7A` |
| DarkSeaGreen | `0x8F` | `0xBC` | `0x8B` |
| DarkSlateBlue | `0x48` | `0x3D` | `0x8B` |
| DarkSlateGray | `0x2F` | `0x4F` | `0x4F` |



# 深青色

| 名称 | 红色 | 绿色 | 蓝色 |
|------|-----|-------|------|
| 深青色 | `0x00` | `0xCE` | `0xD1` |
| 深紫罗兰色 | `0x94` | `0x00` | `0xD3` |
| 深粉色 | `0xFF` | `0x14` | `0x93` |

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 242 页 2008 年 3 月 25 日星期二 下午 3:40

**242** 第 11 章 ■ 图形与图形用户界面

**表 11-1.** *已知颜色及其 RGB 值（续）*

| **名称** | **红色** | **绿色** | **蓝色** |
|----------|---------|----------|---------|
| 天蓝色 | `0x00` | `0xBF` | `0xFF` |
| 暗灰色 | `0x69` | `0x69` | `0x69` |
| 道奇蓝 | `0x1E` | `0x90` | `0xFF` |
| 耐火砖色 | `0xB2` | `0x22` | `0x22` |
| 花白色 | `0xFF` | `0xFA` | `0xF0` |
| 森林绿 | `0x22` | `0x8B` | `0x22` |
| 紫红色 | `0xFF` | `0x00` | `0xFF` |
| 庚斯博罗灰 | `0xDC` | `0xDC` | `0xDC` |
| 幽灵白 | `0xF8` | `0xF8` | `0xFF` |
| 金色 | `0xFF` | `0xD7` | `0x00` |
| 金菊色 | `0xDA` | `0xA5` | `0x20` |
| 灰色 | `0x80` | `0x80` | `0x80` |
| 绿色 | `0x00` | `0x80` | `0x00` |
| 绿黄色 | `0xAD` | `0xFF` | `0x2F` |
| 蜜露色 | `0xF0` | `0xFF` | `0xF0` |
| 热粉色 | `0xFF` | `0x69` | `0xB4` |
| 印度红 | `0xCD` | `0x5C` | `0x5C` |
| 靛蓝色 | `0x4B` | `0x00` | `0x82` |
| 象牙色 | `0xFF` | `0xFF` | `0xF0` |
| 卡其色 | `0xF0` | `0xE6` | `0x8C` |
| 薰衣草色 | `0xE6` | `0xE6` | `0xFA` |
| 薰衣草腮红 | `0xFF` | `0xF0` | `0xF5` |
| 草坪绿 | `0x7C` | `0xFC` | `0x00` |
| 柠檬绸色 | `0xFF` | `0xFA` | `0xCD` |
| 浅蓝色 | `0xAD` | `0xD8` | `0xE6` |
| 浅珊瑚色 | `0xF0` | `0x80` | `0x80` |
| 浅青色 | `0xE0` | `0xFF` | `0xFF` |
| 浅金菊黄 | `0xFA` | `0xFA` | `0xD2` |
| 浅绿色 | `0x90` | `0xEE` | `0x90` |
| 浅灰色 | `0xD3` | `0xD3` | `0xD3` |
| 浅粉色 | `0xFF` | `0xB6` | `0xC1` |
| 浅鲑鱼色 | `0xFF` | `0xA0` | `0x7A` |

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 243 页 2008 年 3 月 25 日星期二 下午 3:40

第 11 章 ■ 图形与图形用户界面 **243**

**表 11-1.** *已知颜色及其 RGB 值（续）*

| **名称** | **红色** | **绿色** | **蓝色** |
|----------|---------|----------|---------|
| 浅海绿色 | `0x20` | `0xB2` | `0xAA` |
| 浅天蓝色 | `0x87` | `0xCE` | `0xFA` |
| 浅石板灰 | `0x77` | `0x88` | `0x99` |
| 浅钢蓝色 | `0xB0` | `0xC4` | `0xDE` |
| 浅黄色 | `0xFF` | `0xFF` | `0xE0` |
| 酸橙色 | `0x00` | `0xFF` | `0x00` |
| 酸橙绿 | `0x32` | `0xCD` | `0x32` |
| 亚麻色 | `0xFA` | `0xF0` | `0xE6` |
| 品红色 | `0xFF` | `0x00` | `0xFF` |
| 栗色 | `0x80` | `0x00` | `0x00` |
| 中碧绿色 | `0x66` | `0xCD` | `0xAA` |
| 中蓝色 | `0x00` | `0x00` | `0xCD` |
| 中兰花色 | `0xBA` | `0x55` | `0xD3` |
| 中紫色 | `0x93` | `0x70` | `0xDB` |
| 中海绿色 | `0x3C` | `0xB3` | `0x71` |
| 中板岩蓝 | `0x7B` | `0x68` | `0xEE` |
| 中春绿色 | `0x00` | `0xFA` | `0x9A` |
| 中绿松石色 | `0x48` | `0xD1` | `0xCC` |
| 中紫罗兰红 | `0xC7` | `0x15` | `0x85` |
| 午夜蓝 | `0x19` | `0x19` | `0x70` |
| 薄荷奶油色 | `0xF5` | `0xFF` | `0xFA` |
| 雾玫瑰色 | `0xFF` | `0xE4` | `0xE1` |
| 鹿皮色 | `0xFF` | `0xE4` | `0xB5` |
| 纳瓦霍白 | `0xFF` | `0xDE` | `0xAD` |
| 海军蓝 | `0x00` | `0x00` | `0x80` |
| 旧蕾丝色 | `0xFD` | `0xF5` | `0xE6` |
| 橄榄色 | `0x80` | `0x80` | `0x00` |
| 橄榄褐色 | `0x6B` | `0x8E` | `0x23` |
| 橙色 | `0xFF` | `0xA5` | `0x00` |
| 橙红色 | `0xFF` | `0x45` | `0x00` |
| 兰花色 | `0xDA` | `0x70` | `0xD6` |
| 浅金菊色 | `0xEE` | `0xE8` | `0xAA` |

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 244 页 2008 年 3 月 25 日星期二 下午 3:40

**244** 第 11 章 ■ 图形与图形用户界面

**表 11-1.** *已知颜色及其 RGB 值（续）*

| **名称** | **红色** | **绿色** | **蓝色** |
|----------|---------|----------|---------|
| 浅绿色 | `0x98` | `0xFB` | `0x98` |
| 浅绿松石色 | `0xAF` | `0xEE` | `0xEE` |
| 浅紫罗兰红 | `0xDB` | `0x70` | `0x93` |
| 木瓜色 | `0xFF` | `0xEF` | `0xD5` |
| 桃色 | `0xFF` | `0xDA` | `0xB9` |
| 秘鲁色 | `0xCD` | `0x85` | `0x3F` |
| 粉色 | `0xFF` | `0xC0` | `0xCB` |
| 李子色 | `0xDD` | `0xA0` | `0xDD` |
| 粉蓝色 | `0xB0` | `0xE0` | `0xE6` |
| 紫色 | `0x80` | `0x00` | `0x80` |
| 红色 | `0xFF` | `0x00` | `0x00` |
| 玫瑰棕色 | `0xBC` | `0x8F` | `0x8F` |
| 皇家蓝 | `0x41` | `0x69` | `0xE1` |
| 马鞍棕色 | `0x8B` | `0x45` | `0x13` |
| 鲑鱼色 | `0xFA` | `0x80` | `0x72` |
| 沙棕色 | `0xF4` | `0xA4` | `0x60` |
| 海绿色 | `0x2E` | `0x8B` | `0x57` |
| 海贝壳色 | `0xFF` | `0xF5` | `0xEE` |
| 赭色 | `0xA0` | `0x52` | `0x2D` |
| 银色 | `0xC0` | `0xC0` | `0xC0` |
| 天蓝色 | `0x87` | `0xCE` | `0xEB` |
| 板岩蓝 | `0x6A` | `0x5A` | `0xCD` |
| 石板灰 | `0x70` | `0x80` | `0x90` |
| 雪白色 | `0xFF` | `0xFA` | `0xFA` |
| 春绿色 | `0x00` | `0xFF` | `0x7F` |
| 钢蓝色 | `0x46` | `0x82` | `0xB4` |
| 茶色 | `0xD2` | `0xB4` | `0x8C` |
| 水鸭色 | `0x00` | `0x80` | `0x80` |
| 蓟色 | `0xD8` | `0xBF` | `0xD8` |
| 番茄色 | `0xFF` | `0x63` | `0x47` |

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 245 页 2008 年 3 月 25 日星期二 下午 3:40

第 11 章 ■ 图形与图形用户界面 **245**

**表 11-1.** *已知颜色及其 RGB 值（续）*

| **名称** | **红色** | **绿色** | **蓝色** |
|----------|---------|----------|---------|
| 绿松石色 | `0x40` | `0xE0` | `0xD0` |
| 紫罗兰色 | `0xEE` | `0x82` | `0xEE` |
| 小麦色 | `0xF5` | `0xDE` | `0xB3` |
| 白色 | `0xFF` | `0xFF` | `0xFF` |
| 白烟色 | `0xF5` | `0xF5` | `0xF5` |
| 黄色 | `0xFF` | `0xFF` | `0x00` |

### 绘制矩形

`Bitmap` 类允许你绘制矩形。为此，它提供了一个 `DrawRectangle` 方法，该方法接受相当多的参数，以实现一些令人印象深刻的图形效果。

#### 绘制实心填充矩形

清单 11-2 中的 `DrawRectangle` 方法类将绘制一个简单的白色实心填充矩形。

在此示例中，不会绘制轮廓，因此代码使用的轮廓厚度为 0 像素。起始颜色和结束颜色均设置为白色，这会导致矩形完全填充为相同的颜色。

**清单 11-2.** *绘制白色实心填充矩形*

```
bmp.DrawRectangle(Color.White, // 轮廓颜色
```



0, // 轮廓粗细

100, 100, // 左上角的 x 和 y 坐标

200, 100, // 宽度和高度

0, 0, // 圆角的 x 和 y 半径

`Color.White`, // 渐变起始颜色

0, 0, // 渐变起始坐标

`Color.White`, // 渐变结束颜色

0, 0, // 渐变结束坐标

`Bitmap.OpacityOpaque`); // 不透明度

#### 绘制矩形边框

要绘制矩形边框，需要将不透明度设置为 `Bitmap.OpacityTransparent`（参见清单 11-3），这样会绘制一个未填充的矩形，仅带有选定边框颜色和粗细的边框。无论不透明度值如何，边框始终以边框颜色完全不透明地绘制；不透明度值仅影响填充。

**清单 11-3.** *绘制矩形边框*

```
bmp.DrawRectangle(
Color.White, // 轮廓颜色
1, // 轮廓粗细
100, 100, // 左上角的 x 和 y 坐标
200, 100, // 宽度和高度
0, 0, // 圆角的 x 和 y 半径
Color.White, // 渐变起始颜色
0, 0, // 渐变起始坐标
Color.White, // 渐变结束颜色
0, 0, // 渐变结束坐标
Bitmap.OpacityTransparent); // 不透明度
```

#### 绘制具有不透明度的矩形

使用不透明度参数时，可以获得相当有趣的效果。不透明度值的范围是 0 到 256，其中 0（或常量 `Bitmap.OpacityTransparent`）不绘制任何像素，而值 256（或 `Bitmap.OpacityOpaque`）则完全覆盖底层内容（SDK 文档指出 `0xFF` 或 255 为不透明，但这并不正确）。图 11-3 展示了降低不透明度值可能产生的效果；该示例以 for 循环级联绘制了三个不同颜色的填充矩形，并绘制了重叠的方框。清单 11-4 展示了绘制此图形的代码。

**图 11-3.** *使用降低的不透明度值绘制的填充重叠方框*

**清单 11-4.** *以降低的不透明度绘制填充重叠方框*

```
using System;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;
using Microsoft.SPOT.Presentation.Media;

namespace OpacityWithRectanglesSample
{
    class Program
    {
        static void Main(string[] args)
        {
            ScreenMetrics metrics = ScreenMetrics.GetMetrics();
            Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);

            //绘制白色背景
            bmp.DrawRectangle(Color.White, // 轮廓颜色
                0, // 轮廓粗细
                0, 0, // x 和 y 坐标
                bmp.Width, bmp.Height, // 宽度和高度
                0, 0, // 圆角的 x 和 y 半径
                Color.White, // 渐变起始颜色
                0, 0, // 渐变起始坐标
                Color.White, // 渐变结束颜色
                0, 0, // 渐变结束坐标
                Bitmap.OpacityOpaque); // 降低的不透明度

            Color[] colors = new Color[] {
                ColorUtility.ColorFromRGB(0xFF, 0, 0), // 红色
                ColorUtility.ColorFromRGB(0, 0xFF, 0), // 绿色
                ColorUtility.ColorFromRGB(0, 0, 0xFF) // 蓝色
            };

            for (int i = 0; i < colors.Length; ++i)
            {
                Color color = colors[i];
                bmp.DrawRectangle(color, // 轮廓颜色
                    0, // 轮廓粗细
                    50 + i * 20, // x
                    50 + i * 20, // y
                    200, 100, // 宽度和高度
                    0, 0, // 圆角的 x 和 y 半径
                    color, // 渐变起始颜色
                    0, 0, // 渐变起始坐标
                    color, // 渐变结束颜色
                    0, 0, // 渐变结束坐标
                    64); // 降低的不透明度
            }

            bmp.Flush();
            Thread.Sleep(-1); //不终止应用程序以查看结果
        }
    }
}
```

#### 绘制圆角矩形

在前面的示例中，每个矩形的圆角半径值都设置为 0，因此绘制的矩形没有圆角。图 11-4 显示了一个圆角矩形，其 x 和 y 的圆角半径均为 30 像素。图 11-5 所示的矩形使用了不同的 x 和 y 圆角半径值。

**图 11-4.** *x 和 y 圆角半径均为 30 像素的矩形*

**图 11-5.** *x 半径为 10 像素、y 半径为 30 像素的矩形*

> **注意** 当前版本的 .NET Micro Framework 不允许同时使用圆角和矩形填充。如果指定的圆角半径大于零，矩形将仅以边框形式绘制。

#### 绘制带有颜色渐变的矩形

在前面的示例中，所有填充矩形都完全用一种颜色填充。通过为起始颜色和结束颜色指定不同的值，可以实现有趣的色彩渐变效果。清单 11-5 中的代码生成了一个矩形，其填充了从矩形左上角白色到右下角黑色的对角线颜色渐变，如图 11-6 所示。

**图 11-6.** *对角线颜色渐变*

**清单 11-5.** *绘制对角线颜色渐变*

```
bmp.DrawRectangle(Color.White, // 轮廓颜色
    1, // 轮廓粗细
    100, 100, // 左上角的 x 和 y 坐标
    200, 100, // 宽度和高度
    0, 0, // 圆角的 x 和 y 半径
    Color.White, // 渐变起始颜色
    100, 100, // 渐变起始坐标
    Color.Black, // 渐变结束颜色
    100 + 200, 100 + 100, // 渐变结束坐标
    Bitmap.OpacityOpaque); // 不透明度
```

通过为渐变起始颜色和结束颜色指定相同的 x 坐标，可以实现垂直颜色渐变，如图 11-7 所示。为起始颜色和结束颜色使用相同的 y 坐标，将产生水平颜色渐变。

渐变起始和结束坐标以屏幕坐标指定，它们可以位于矩形之外。这会导致系统从起始点开始以起始颜色产生颜色渐变，到结束点以结束颜色结束，但仅显示矩形内的部分。

**图 11-7.** *垂直颜色渐变*

### 绘制椭圆

`Bitmap` 类公开了 `DrawEllipse` 方法，允许您绘制椭圆。该方法接受一个中心点以及 x 和 y 半径：

```
public void DrawEllipse(Color colorOutline,
    int x, int y,
    int xRadius,
    int yRadius);
```

> **注意** `DrawEllipse` 方法还有第二个重载，它接受轮廓粗细、颜色渐变设置和不透明度值。在当前版本的 .NET Micro Framework 中，这些附加参数均不起作用。您不应使用此方法。这意味着，目前您无法绘制填充的圆形或椭圆。如果需要渲染填充的椭圆，一个不错但灵活性较差的方法是创建一个位图，将其作为资源添加到应用程序中，然后将其渲染到屏幕上，我们将在下一节中讨论。

### 绘制图像

在以下各节中，您将学习如何使用不同的方法和技术在一个位图上绘制另一个位图。

#### 绘制全尺寸图像

`Bitmap` 类提供了一个 `DrawImage` 方法，该方法允许一个位图在其自身上绘制另一个位图的部分或全部内容。



# 图形与图形用户界面

清单 11-6 中的代码从资源中获取位图，如第 10 章关于全球化和本地化的讨论所述。然后，使用`DrawImage`方法以原始尺寸渲染整个球体位图（见图 11-8）。此方法允许你通过改变源坐标和尺寸来绘制整个源图像或仅绘制其一部分。这种绘制方式不执行任何缩放；图像缩放将在下一节讨论。使用不透明度参数，可以将整个源图像与目标图像混合。本章稍后部分将讨论如何渲染具有透明背景的图像。

**清单 11-6.** *渲染全尺寸球体图像*

```
ScreenMetrics metrics = ScreenMetrics.GetMetrics();

Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);

Bitmap soccerBall = Resources.GetBitmap(Resources.BitmapResources.SoccerBall);
bmp.DrawImage(100, 50, // 目标坐标
    soccerBall, // 源图像
    0, 0, // 源坐标
    soccerBall.Width, // 源宽度
    soccerBall.Height, // 源高度
    Bitmap.OpacityOpaque); // 不透明度

bmp.Flush();
```

![Image 63](img/index-275_1.png)

![Image 64](img/index-275_2.png)

**图 11-8.** *全尺寸球体图像*

#### 绘制缩放图像

`Bitmap`类还提供了一个`StretchImage`方法，该方法允许一个位图通过将图像缩放以适配指定的目标矩形，从而将另一个位图全部绘制到自身上。你不能绘制源图像的一部分；此绘制方法始终会以新尺寸渲染整个源图像。清单 11-7 中的代码将渲染整个球体图像，并执行水平收缩和垂直拉伸操作，以将图像适配到宽度为源图像一半、高度为源图像两倍的目标矩形中（见图 11-9）。

**清单 11-7.** *图像缩放*

```
ScreenMetrics metrics = ScreenMetrics.GetMetrics();

Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);

Bitmap soccerBall = Resources.GetBitmap(Resources.BitmapResources.SoccerBall);
bmp.StretchImage(100, 50, // 目标坐标
    soccerBall, // 源图像
    soccerBall.Width / 2, // 一半宽度
    soccerBall.Height * 2, // 两倍高度
    Bitmap.OpacityOpaque); // 不透明度

bmp.Flush();
```

**图 11-9.** *将球体图像缩放至一半宽度和两倍高度*

#### 绘制具有透明背景的图像

通过不透明度参数，你可以选择将整个位图渲染为透明、不透明或介于两者之间的状态。相比之下，`MakeTransparent`方法允许你选择一种透明颜色进行绘制，例如，绘制具有透明背景的球体图像。`MakeTransparent`方法接受一个颜色值。在渲染此类位图时，该颜色的每个像素将不会覆盖其绘制目标图像下方的像素。

对于球体图像，我们将获取左上角像素的颜色，并将其选为透明颜色（见清单 11-8）。

**清单 11-8.** *选择透明颜色*

```
ScreenMetrics metrics = ScreenMetrics.GetMetrics();

Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);

Bitmap soccerBall = Resources.GetBitmap(Resources.BitmapResources.SoccerBall);

//使球体背景透明
//使用左上角像素的颜色
soccerBall.MakeTransparent(soccerBall.GetPixel(0, 0));

bmp.DrawImage(100, 50, // 目标坐标
    soccerBall, // 源图像
    0, 0, // 源坐标
    soccerBall.Width, // 源宽度
    soccerBall.Height, // 源高度
    Bitmap.OpacityOpaque); // 不透明度

bmp.Flush();
```



# .NET Micro Framework 图像处理

`.NET Micro Framework`不支持在创建`Bitmap`类型的图像后对其进行修改。如果从位图文件将图像资源嵌入到应用程序中，对此类图像调用`MakeTransparent`方法将导致错误。对于`JPEG`图像，不会引发异常，但图像不会以透明方式呈现。对于`GIF`图像，系统行为符合预期。因此，如果使用位图或`JPEG`资源，需要创建图像的副本，然后使其透明（参见清单 11-9）。最佳选择是使用`GIF`图像，然后通过选择一种透明颜色使其透明。

**清单 11-9.** *使用位图或 JPEG 文件的透明背景*

```
Bitmap soccerBall = Resources.GetBitmap(Resources.BitmapResources.SoccerBall);

// 创建副本
Bitmap soccerBallTransparent = new Bitmap(soccerBall.Width, soccerBall.Height);
soccerBallTransparent.DrawImage(0, 0, // 目标坐标
    soccerBall, // 源图像
    0, 0, // 源坐标
    soccerBall.Width, // 源宽度
    soccerBall.Height, // 源高度
    Bitmap.OpacityOpaque); // 不透明度

// 使球的背景透明
// 使用左上角像素的颜色
soccerBallTransparent.MakeTransparent(soccerBallTransparent.GetPixel(0, 0));
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 65](img/index-277_1.png)

清单 11-10 演示了如何编程实现一个移动的球，当它到达屏幕边界时会反弹。球以透明背景渲染到颜色渐变背景上，如图 11-10 所示。在此示例中，移动的精灵使用双缓冲技术无闪烁地绘制。这意味着在将每一帧刷新到显示器之前，先在内存图像缓冲区中完全准备好。

在刷新之前，代码首先从资源中加载嵌入的精灵位图，并初始化背景和保存当前屏幕的缓冲区位图。在无限循环中，应用程序移动精灵。精灵的当前屏幕位置（由精灵的左上角定义）存储在`x`和`y`变量中。变量`xOfs`和`yOfs`描述精灵的移动方向和速度。每次球碰到边界时，两个方向都会反转。应用程序以相等的绝对值改变水平和垂直位置，这导致球以 45 度角移动和反弹。

**图 11-10.** *颜色渐变背景上的移动球*

**清单 11-10.** *编程精灵*

```
using System;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;
using Microsoft.SPOT.Presentation.Media;

namespace BouncingBallSample
{
    public class Program
    {
        public static void Main()
        {
            ScreenMetrics metrics = ScreenMetrics.GetMetrics();

            // 准备带有颜色渐变的背景
            Bitmap backgroundImg = new Bitmap(metrics.Width, metrics.Height);
            backgroundImg.DrawRectangle(
                Color.White, // 轮廓颜色
                0, // 轮廓厚度
                0, 0, // 左上角的 x 和 y 坐标
                backgroundImg.Width, // 宽度
                backgroundImg.Height, // 高度
                0, 0, // x 和 y 角半径
                Color.White, // 渐变起始颜色
                0, 0, // 渐变起始坐标
                Color.Black, // 渐变结束颜色
                backgroundImg.Width, // 渐变结束 x 坐标
                backgroundImg.Height, // 渐变结束 y 坐标
                Bitmap.OpacityOpaque); // 不透明度

            // 准备工作缓冲区，用于在刷新到显示之前保存图形
            Bitmap bufferImg = new Bitmap(metrics.Width, metrics.Height);

            // 我们的球
            Bitmap soccerBallImg =
                Resources.GetBitmap(Resources.BitmapResources.SoccerBall);

            // 使球的背景透明
            // 使用左上角像素的颜色
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



`soccerBallImg.MakeTransparent(soccerBallImg.GetPixel(0, 0));`

```
int x = 100;
int y = 50;
int xOfs = 1;
int yOfs = 1;

while (true)
{
    //将背景复制到缓冲区
    bufferImg.DrawImage(0, 0, backgroundImg, 0, 0,
        backgroundImg.Width, backgroundImg.Height);

    //绘制移动的精灵对象
    bufferImg.DrawImage(x, y, // 目标坐标
        soccerBallImg, // 源图像
        0, 0, // 源坐标
        soccerBallImg.Width, soccerBallImg.Height,
        Bitmap.OpacityOpaque);

    bufferImg.Flush(); //刷新缓冲区以显示
    Thread.Sleep(10);

    //如果球碰到墙壁则反转方向
    if (x <= 0 || x >= metrics.Width - soccerBallImg.Width)
        xOfs = -xOfs;
    if (y <= 0 || y >= metrics.Height - soccerBallImg.Height)
        yOfs = -yOfs;

    //计算新坐标
    x += xOfs;
    y += yOfs;
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 255 页 2008 年 3 月 25 日星期二 下午 3:40

## 第 11 章 ■ 图形与图形用户界面

**255**

#### 绘制文本

本节介绍使用字体渲染文本的各种方法。

#### 使用字体

.NET Micro Framework 使用 `.tinyfnt` 文件格式来处理字体。这种特殊格式使用固定大小的位图，以更简单的方式渲染字体。在 .NET Micro Framework 安装目录的 `Fonts` 子目录中，包含两个示例 `.tinyfnt` 字体。要创建其他尺寸、样式和语言（针对您的应用定制）的字体，您可以使用 `TFConvert` 工具，从 TrueType 或 OpenType 字体文件创建 `.tinyfnt` 字体。这使您能够选择字符集，甚至可以创建用于显示西里尔文和中文字符的字体。要获取有关使用 `TFConvert` 工具创建 `.tinyfnt` 字体的更多信息，请参阅第 3 章中的 `TFConvert` 部分（其中包含有用的网络链接）以及 .NET Micro Framework SDK 文档，其中对此进行了详细描述。

.NET Micro Framework SDK 提供了一组示例 OpenType 字体，您可以使用它们创建 `.tinyfnt` 字体，以便在应用程序中使用。这些字体位于 .NET Micro Framework 安装目录的 `\Tools\Fonts\TrueType` 子目录中。示例字体根据 Ascender Corporation 的许可提供。这些字体支持一个较小的字符集，该字符集是 Ascender 提供的完整字体的子集。

要在应用程序中使用 `.tinyfnt` 字体，您需要按照前面所述，将此类字体文件作为资源嵌入到程序集中。一旦创建了 `.tinyfnt` 字体文件，其大小和样式便无法再更改；它是固定的。要使用不同的大小和样式，您需要创建并使用不同的字体。用于渲染文本的方法接受字体值和颜色值。

#### 绘制文本

`Bitmap` 类提供了 `DrawText` 方法，您可以使用它将文本放置到显示屏上。该方法接受要绘制的文本，以及要使用的字体、颜色和文本放置的位置。坐标指定要绘制文本的左上角。

清单 11-11 演示了如何创建一个与显示屏大小相同的位图，获取嵌入的字体资源，并使用该字体绘制白色文本（见图 11-11）。

**清单 11-11.** *绘制文本*

```
ScreenMetrics metrics = ScreenMetrics.GetMetrics();
Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);
Font font = Resources.GetFont(Resources.FontResources.NinaB);
bmp.DrawText("Hello world.", // 文本
    font, // 字体
    Color.White, // 颜色
    20, 20); // 左上角的 x 和 y 坐标
bmp.Flush();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 66](img/index-280_1.png)

Kuhner_973-XC11.fm 第 256 页 2008 年 3 月 25 日星期二 下午 3:40

**256** 第 11 章 ■ 图形与图形用户界面

**图 11-11.** *绘制文本*

#### 计算文本范围

您可能希望在绘制之前计算特定文本块的大小，以确保文本能够正确适配或进行对齐。`Font` 类拥有一个 `ComputeExtent` 方法，使您能够实现此目的。



以下代码片段将计算使用指定字体显示文本所需的矩形尺寸。该方法返回计算出的宽度和高度两个参数。由于方法返回两个参数，它需要使用`out`参数结构来传递结果，而不是单个函数返回值。

```
Font myFont = Resources.GetFont(Resources.FontResources.NinaB);
int width, height;
myFont.ComputeExtent("Hello world.", out width, out height);
```

#### 在矩形中绘制文本

`DrawText`方法允许你在显示器的特定位置放置文本。如果你想绘制一个文本块并将其对齐和适配到一个框内，`DrawTextInRect`方法可以为你完成此操作。

```
ScreenMetrics metrics = ScreenMetrics.GetMetrics();
Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);
Font font = Resources.GetFont(Resources.FontResources.NinaB);
bmp.DrawTextInRect("Using the DrawTextInRect method allows you " +
    "to draw a text block and align and fit it " +
    "within a box.",
    20, 20, // x and y (rectangle top left)
    200, 300, // width and height of rectangle
    Bitmap.DT_AlignmentLeft | Bitmap.DT_WordWrap, // flags
    Color.White, // color
    font); // font
bmp.Flush();
```

`DrawTextInRect`方法接受不同的对齐和修剪标志，这些标志可以组合使用以实现不同效果。在这种情况下，这些标志并非如你所想的枚举类型，而是`Bitmap`类的常量成员。图 11-12 至图 11-15 展示了使用不同标志组合绘制的文本。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 67](img/index-281_1.png)
![Image 68](img/index-281_2.png)
![Image 69](img/index-281_3.png)
![Image 70](img/index-281_4.png)

Kuhner_973-XC11.fm Page 257 Tuesday, March 25, 2008 3:40 PM

第 11 章 ■ 图形与图形用户界面

**257**

**图 11-12.** *左对齐 (DT_AlignmentLeft)*

**图 11-13.** *左对齐并自动换行 (DT_AlignmentLeft | DT_WordWrap)*

**图 11-14.** *居中对齐并自动换行 (DT_AlignmentCenter | DT_WordWrap)*

**图 11-15.** *右对齐并自动换行 (DT_AlignmentRight | DT_WordWrap)*

你可以组合以下可能的对齐和修剪标志：

- `DT_AlignmentCenter`
- `DT_AlignmentLeft`
- `DT_AlignmentMask`
- `DT_AlignmentRight`
- `DT_IgnoreHeight`
- `DT_None`
- `DT_TrimmingCharacterEllipsis`
- `DT_TrimmingMask`
- `DT_TrimmingNone`
- `DT_TrimmingWordEllipsis`
- `DT_TruncateAtBottom`
- `DT_WordWrap`

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 71](img/index-282_1.png)

Kuhner_973-XC11.fm Page 258 Tuesday, March 25, 2008 3:40 PM

**258**

第 11 章 ■ 图形与图形用户界面

`DrawTextInRect`方法还有另一个重载。该方法带有输入字符串以及`x`和`y`绘制位置的引用参数。绘制文本后，该方法会更新`x`和`y`坐标，以告知你在显示器上文本绘制结束的位置。这允许你使用不同的颜色或字体绘制文本的一部分。此外，如果方法无法在指定矩形内显示完整文本，它会返回剩余文本。在这种情况下，方法返回`false`以指示存在一些无法显示的文本。更新后的`x`和`y`坐标以及剩余文本通过`out`参数返回给调用者。这使你能够构建一个跨多页显示文本的显示界面。

清单 11-12 将显示单词“Hello”为白色，“world”为蓝色（见图 11-16）。

更新后的文本位置是相对于矩形而非屏幕坐标表示的。

**图 11-16.** *以不同颜色显示的文本*

**清单 11-12.** *以不同颜色显示文本*

```
ScreenMetrics metrics = ScreenMetrics.GetMetrics();
Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);
Font font = Resources.GetFont(Resources.FontResources.NinaB);
int x = 0;
int y = 0;
string text = "Hello ";
bmp.DrawTextInRect(ref text,
    ref x, ref y, // relative x and y text position in rectangle
    20, 20, // x and y (rectangle top left)
    200, 300, // width and height of rectangle
    Bitmap.DT_AlignmentLeft | Bitmap.DT_WordWrap,
    Color.White, // color
    font); // font
Color blueColor = ColorUtility.ColorFromRGB(0x0, 0x0, 0xFF);
text = "world";
bmp.DrawTextInRect(ref text,
    ref x, ref y, // relative x and y text position in rectangle
    20, 20, // x and y (rectangle top left)
    200, 300, // width and height of rectangle
    Bitmap.DT_AlignmentLeft | Bitmap.DT_WordWrap,
    blueColor, // color
    font); // font
bmp.Flush();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 72](img/index-283_1.png)
![Image 73](img/index-283_2.png)

Kuhner_973-XC11.fm Page 259 Tuesday, March 25, 2008 3:40 PM

第 11 章 ■ 图形与图形用户界面

**259**

> **注意** 文本开头的空格将被修剪，不会打印。文本末尾的空格将保留。因此，你需要将分隔两个单词的空格附加到“Hello”后面（不要将其添加到“world”之前）。

你可能需要向用户呈现大量文本，以至于无法容纳在一页内。在这种情况下，你可以逐页显示信息，并让用户滚动浏览页面。`DrawTextInRect`方法帮助你构建分页文本显示（见清单 11-13）。图 11-17 显示了分页文本显示的第一页，图 11-18 显示了第二页。

**图 11-17.** *分页文本显示的第一页*

**图 11-18.** *分页文本显示的第二页*

**清单 11-13.** *分页文本显示*

```
using System;
using System.Threading;
using Microsoft.SPOT;
using Microsoft.SPOT.Hardware;
using Microsoft.SPOT.Presentation.Media;

namespace PagedTextDisplaySample
{
    public class Program
    {
        public static void Main()
        {
            ScreenMetrics metrics = ScreenMetrics.GetMetrics();
            Bitmap bmp = new Bitmap(metrics.Width, metrics.Height);
            Font font = Resources.GetFont(Resources.FontResources.NinaB);
            string text = "There is another overload of the DrawTextInRect " +
                "method. That method comes along with reference " +
                "parameters for the input string and the x and y " +
                "drawing positions. After drawing text, the " +
                "method updates the x and y positions to tell you " +
                "where on the display the drawing of the text " +
                "finished. This allows you to draw parts of the text " +
                "with a different color or font. Also, if the method " +
                "cannot display the complete text within the specified " +
                "rectangle, it returns the remaining text. " +
                "In this case, the method returns false to indicate " +
                "that there is some text left that could not be" +
                "displayed. This enables you to build up a display " +
                "to show text over multiple pages.";
            bool completed;
            do
            {
                int x = 0;
                int y = 0;
                //draw frame around text and clear old contents
                bmp.DrawRectangle(Color.White, 1, 20, 20, 150, 150,
                    0, 0, Color.Black, 0, 0, Color.Black, 0, 0,
                    Bitmap.OpacityOpaque);
                completed = bmp.DrawTextInRect(
                    ref text,
                    ref x, ref y, // x and y text position
                    20, 20, // x and y (rectangle top left)
                    150, 150, // width and height of rectangle
                    Bitmap.DT_AlignmentLeft | Bitmap.DT_WordWrap,
                    Color.White, // color
                    font); // font
                bmp.Flush();
                Thread.Sleep(3000); //display each page for three seconds
            } while (!completed);
            Thread.Sleep(-1);
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm Page 261 Tuesday, March 25, 2008 3:40 PM

第 11 章 ■ 图形与图形用户界面

**261**



在本章的第一部分中，我们探讨了如何在位图上绘制图形元素（如像素、线条、矩形、圆形和文本），并将其刷新到 LCD 显示屏上。你还学习了如何编程实现颜色渐变、精灵和分页文本显示。现在，你已经准备好进入本章的第二部分，学习如何使用.NET Micro Framework 的 Windows Presentation Foundation（WPF）类构建丰富的用户界面，并响应用户输入和事件。

### 创建具有交互功能的复杂用户界面

接下来，我们将探索.NET Micro Framework 的表示类，并学习如何创建能够响应用户输入的复杂用户界面。

#### WPF

Windows Presentation Foundation（WPF）是为 PC 创建用户界面的最新方式。自.NET Framework 3.0 起，WPF 组件就已发布。在 PC 平台上，基于 XML 的可扩展应用程序标记语言（XAML）使您能够将 WPF 用户界面的描述与程序代码分离。然而，XAML 只是描述用户界面的一种额外方式；您也可以使用程序代码构建用户界面。

.NET Micro Framework 的表示组件是桌面版 WPF 的一个子集，其架构相似，且组件的类、方法和属性与桌面版保持一致。尽管有许多相似之处，但这两个实现并不相同。虽然它们具有相似的行为和名称，但内部实现细节有所不同。完整.NET Framework 和.NET Micro Framework 的显示组件位于不同的命名空间中：桌面类位于`System.Windows`中，而对于嵌入式设备，表示资源位于`Microsoft.SPOT.TinyCore.dll`程序集的`Microsoft.SPOT.Presentation`命名空间中。.NET Micro Framework 不支持 XAML；您需要使用程序代码创建和配置组件。这实际上并不是一个很大的限制，因为小型、资源受限的嵌入式设备的用户界面不会像大型系统上的那样复杂。

#### 您的第一个 WPF 应用程序

.NET Micro Framework SDK 为 Visual Studio 安装了一个.NET Micro Framework 窗口应用程序的项目模板。要创建一个新的.NET Micro Framework WPF 应用程序，请选择“文件” ➤ “新建项目”，然后选择“Micro Framework” ➤ “窗口应用程序”（见图 11-19）。

清单 11-14 显示了一个使用 WPF 项目模板创建的应用程序的代码文件。

这个项目只是一个简单的“Hello World”应用程序，如图 11-20 所示。它有一个主窗口，上面显示了一个带有文本的标签。WPF 不使用位图进行绘制。相反，WPF 使用 WPF 文本元素将文本打印到屏幕上（见清单 11-14）。新项目已经包含了对`Microsoft.SPOT.TinyCore.dll`程序集的引用，以便使用所有 GUI 类。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 74](img/index-286_1.png)

![Image 75](img/index-286_2.png)

Kuhner_973-XC11.fm Page 262 Tuesday, March 25, 2008 3:40 PM

**262**

第 11 章 ■ 图形与图形用户界面

**图 11-19.** *为.NET Micro Framework 创建新的 WPF 项目* **图 11-20.** *为.NET Micro Framework 创建的新 WPF 项目*

**清单 11-14.** *使用窗口应用程序项目模板创建的简单“Hello World”WPF 应用程序*

```
using System;

using Microsoft.SPOT;

using Microsoft.SPOT.Input;

using Microsoft.SPOT.Presentation;

using Microsoft.SPOT.Presentation.Controls;

namespace MFWindowApplication1

{

    public class Program : Microsoft.SPOT.Application

    {

        [www.it-ebooks.info](http://www.it-ebooks.info/)

        Kuhner_973-XC11.fm Page 263 Tuesday, March 25, 2008 3:40 PM

        第 11 章 ■ 图形与图形用户界面

        **263**

        public static void Main()

        {

            Program myApplication = new Program();
```



`Window mainWindow = myApplication.CreateWindow();`

`// 创建用于将 GPIO 引脚配置为按钮的对象。`

`GPIOButtonInputProvider inputProvider =`

`new GPIOButtonInputProvider(null);`

`// 启动应用程序`

`myApplication.Run(mainWindow);`

`}`

`private Window mainWindow;`

`public Window CreateWindow()`

`{`

`// 创建一个窗口对象，并将其大小设置为显示屏幕的大小。`

`mainWindow = new Window();`

`mainWindow.Height = SystemMetrics.ScreenHeight;`

`mainWindow.Width = SystemMetrics.ScreenWidth;`

`// 创建一个文本控件。`

`Text text = new Text();`

`text.Font = Resources.GetFont(Resources.FontResources.small);`

`text.TextContent =`

`Resources.GetString(Resources.StringResources.String1);`

`text.HorizontalAlignment =`

`Microsoft.SPOT.Presentation.HorizontalAlignment.Center;`

`text.VerticalAlignment =`

`Microsoft.SPOT.Presentation.VerticalAlignment.Center;`

`// 将文本控件添加到窗口中。`

`mainWindow.Child = text;`

`// 为所有按钮连接按钮处理程序。`

`mainWindow.AddHandler(Buttons.ButtonUpEvent,`

`new ButtonEventHandler(OnButtonUp), false);`

`// 将窗口可见性设置为可见。`

`mainWindow.Visibility = Visibility.Visible;`

`// 将按钮焦点附加到窗口。`

`Buttons.Focus(mainWindow);`

`return mainWindow;`

`}`

`private void OnButtonUp(object sender, ButtonEventArgs e)`

`{`

`// 将按钮代码输出到 Visual Studio 输出窗口。`

`Debug.Print(e.Button.ToString());`

`}`

`}`

`}`

#### Application 类

每个 WPF 应用程序都需要一个 `Application` 对象，该对象拥有程序的主窗口和其他窗口。`Application` 类位于 `Microsoft.SPOT.TinyCore.dll` 程序集的 `Microsoft.SPOT` 命名空间中。首先，它会显示主窗口并进入消息循环。一旦通过 `Run` 方法进入消息循环，该方法将不会返回，直到最后一个窗口关闭。你可能从 WinForms 应用程序中了解过这种行为。清单 11-15 展示了一个带有空窗口的最小 WPF 应用程序。`Application` 类的成员如清单 11-16 所示。

**清单 11-15.** *一个最小的 WPF 应用程序*

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation;

namespace MFWindowApplication7
{
    public class Program
    {
        public static void Main()
        {
            Application app = new Application();
            Window mainWindow = new Window();
            app.Run(mainWindow);
        }
    }
}
```

**清单 11-16.** *Microsoft.SPOT.Application 类*

```
using Microsoft.SPOT.Presentation;
using System;

namespace Microsoft.SPOT
{
    public class Application : DispatcherObject
    {
        public Application();
        public static Application Current { get; }
        public Window MainWindow { get; set; }
        public ShutdownMode ShutdownMode { get; set; }
        public WindowCollection Windows { get; }
        public event EventHandler Exit;
        public event EventHandler Startup;
        protected virtual void OnExit(EventArgs e);
        protected virtual void OnStartup(EventArgs e);
        public void Run();
        public void Run(Window window);
        public void Shutdown();
    }
}
```

#### 显示元素层次结构

所有显示组件都派生自 `Microsoft.SPOT.Presentation` 命名空间中的 `UIElement` 类（见清单 11-17）。该类具有所有元素共有的属性，例如用于管理元素可见性和大小的属性，并提供了用于渲染和排列的方法。接下来是形状和控件。形状是简单的图形，如线条、多边形、矩形和椭圆，它们继承自抽象的 `Microsoft.Presentation.Shapes.Shape` 类。控件是允许你通过背景和前景画笔以及字体来配置其外观的元素。控件可分为以下三类：



- **静态控件**：静态控件，如`Text`和`Bitmap`控件，不包含子元素。
- **内容控件**：内容控件，如`Border`和`ListBoxItem`，可以恰好包含一个填充控件区域的子元素。
- **面板控件**：最后，面板控件，如`Canvas`和`Panel`组件，可以包含多个子元素。面板负责定位和布局其子元素。

图 11-21 展示了 WPF 显示元素的类层次结构。

**图 11-21.** *显示元素类层次结构*

**清单 11-17.** *`Microsoft.SPOT.Presentation.UIElement`类*

```
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation.Media;
using System;

namespace Microsoft.SPOT.Presentation
{
    public abstract class UIElement : DispatcherObject
    {
        protected HorizontalAlignment _horizontalAlignment;
        protected VerticalAlignment _verticalAlignment;

        public UIElement();

        public int ActualHeight { get; }
        public int ActualWidth { get; }
        public int Height { get; set; }
        public HorizontalAlignment HorizontalAlignment { get; set; }
        protected EventHandlersStore InstanceEventHandlersStore { get; }
        public bool IsArrangeValid { get; }
        public bool IsEnabled { get; set; }
        public bool IsFocused { get; }
        public bool IsMeasureValid { get; }
        public bool IsVisible { get; }
        protected UIElementCollection LogicalChildren { get; }
        public UIElement Parent { get; }
        public UIElement RootUIElement { get; }
        public VerticalAlignment VerticalAlignment { get; set; }
        public Visibility Visibility { get; set; }
        public int Width { get; set; }

        public event PropertyChangedEventHandler IsEnabledChanged;
        public event PropertyChangedEventHandler IsVisibleChanged;

        public void AddHandler(RoutedEvent routedEvent, Delegate handler, bool handledEventsToo);
        public void AddToEventRoute(EventRoute route, RoutedEventArgs args);
        public void Arrange(int finalRectX, int finalRectY, int finalRectWidth, int finalRectHeight);
        protected virtual void ArrangeOverride(int arrangeWidth, int arrangeHeight);
        public void GetDesiredSize(out int width, out int height);
        public void GetLayoutOffset(out int x, out int y);
        public void GetMargin(out int left, out int top, out int right, out int bottom);
        public void GetRenderSize(out int width, out int height);
        public void Invalidate();
        public void InvalidateArrange();
        public void InvalidateMeasure();
        public void Measure(int availableWidth, int availableHeight);
        protected virtual void MeasureOverride(int availableWidth, int availableHeight, out int desiredWidth, out int desiredHeight);
        protected virtual void OnButtonDown(ButtonEventArgs e);
        protected virtual void OnButtonUp(ButtonEventArgs e);
        protected virtual void OnChildDesiredSizeChanged(UIElement child);
        protected internal virtual void OnChildrenChanged(UIElement added, UIElement removed, int indexAffected);
    }
}
```



`protected virtual void OnGotFocus(FocusChangedEventArgs e);`

`protected virtual void OnLostFocus(FocusChangedEventArgs e);`

`protected virtual void OnPreviewButtonDown(ButtonEventArgs e);`

`protected virtual void OnPreviewButtonUp(ButtonEventArgs e);`

`public virtual void OnRender(DrawingContext dc);`

`public void RaiseEvent(RoutedEventArgs args);`

`public void SetMargin(int length);`

`public void SetMargin(int left, int top, int right, int bottom);`

`public void UpdateLayout();`

`}`

`}`

#### 使用面板容器布局元素

现在，你将学习如何使用面板容器在显示屏上排列元素。面板可以容纳多个子元素（这些元素派生自 `UIElement`），并负责对它们进行排列。`Panel` 类为更复杂的子类 `StackPanel` 和 `Canvas` 提供了基础面板。

##### Panel 类

简单的 `Panel` 类不会定位其子元素，这一点与 `ContentControl` 类似。但一个面板可以容纳多个子元素。`Panel` 的大小由其子元素的最大范围决定。你可以使用 `Panel` 元素来叠加多个元素，例如在底层图像上绘制文本（见图 11-22）。第一个子元素将最先渲染。因此，你需要先将图像添加到面板中，再添加文本，如清单 11-18 所示。

**清单 11-18.** *使用 Panel 类叠加元素*

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;

namespace PanelSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();

            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象，并将其大小设置为
            // 显示屏的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            // 创建一个单一的面板控件。
            Panel panel = new Panel();

            Image image =
                new Image(Resources.GetBitmap(Resources.BitmapResources.Racer));
            image.HorizontalAlignment = HorizontalAlignment.Center;
            image.VerticalAlignment = VerticalAlignment.Center;
            panel.Children.Add(image);

            Font font = Resources.GetFont(Resources.FontResources.small);
            Text text = new Text(font, "I am a racer.");
            text.ForeColor = Colors.Red;
            text.HorizontalAlignment = HorizontalAlignment.Center;
            text.VerticalAlignment = VerticalAlignment.Center;
            panel.Children.Add(text);

            // 将文本控件添加到窗口。
            mainWindow.Child = panel;

            // 将窗口可见性设置为可见。
            mainWindow.Visibility = Visibility.Visible;

            return mainWindow;
        }
    }
}
```

**图 11-22.** *使用 Panel 类叠加元素*

##### StackPanel

现在，我们将探讨从 `Panel` 基类派生的 `StackPanel` 类。堆栈面板可以容纳多个元素（这些元素派生自 `UIElement`），并根据 `Orientation` 属性（水平或垂直）将它们彼此上下或左右排列。

清单 11-19 中的代码示例将创建一个窗口，其子元素是一个垂直堆栈面板。该堆栈面板将包含文本、一个图像和一个矩形形状。堆栈面板中的第一个项目将显示在顶部。清单 11-19 的显示结果如图 11-23 所示。


# 第 11 章 ■ 图形与图形用户界面

**图 11-23.** *使用垂直堆叠面板排列的元素*

**清单 11-19.** *使用垂直堆叠面板排列元素*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Shapes;
using Microsoft.SPOT.Presentation.Media;

namespace StackPanelSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();
            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象，并将其尺寸设置为显示器的尺寸。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            StackPanel panel = new StackPanel(Orientation.Vertical);

            // 创建一个文本控件并添加到面板中
            Font font = Resources.GetFont(Resources.FontResources.small);
            Text text = new Text(font, "I am a racer.");
            text.HorizontalAlignment = HorizontalAlignment.Left;
            panel.Children.Add(text);

            // 创建一个图像并添加到面板中
            Bitmap racer = Resources.GetBitmap(Resources.BitmapResources.Racer);
            Image image = new Image(racer);
            image.HorizontalAlignment = HorizontalAlignment.Left;
            panel.Children.Add(image);

            // 创建一个矩形形状并添加到面板中
            Rectangle rect = new Rectangle();
            rect.HorizontalAlignment = HorizontalAlignment.Left;
            rect.Fill = new SolidColorBrush(Colors.Blue);
            rect.Width = 100;
            rect.Height = 50;
            panel.Children.Add(rect);

            // 将面板添加到窗口中。
            mainWindow.Child = panel;

            // 将窗口可见性设置为可见。
            mainWindow.Visibility = Visibility.Visible;

            return mainWindow;
        }
    }
}
```

对于文本和图像元素，我们没有显式指定特定的宽度和高度。因此，这些控件将覆盖其垂直父级堆叠面板的整个宽度。垂直堆叠面板中元素的高度取决于内容（此处为文本和位图文件），并计算为显示文本或位图所需的最小高度。在这些情况下，元素的高度等于文本或位图的高度。

在清单 11-14 的“hello world”示例中，一个`Text`元素作为子元素直接添加到主窗口中。`Window`类继承自`ContentControl`，该类可以包含一个离散的子元素，该子元素将被扩展并覆盖窗口的整个客户区。在清单 11-19 中，垂直堆叠面板是窗口的子元素，并覆盖了窗口的整个客户区。

所有元素都对齐到垂直堆叠面板的左侧，因为这三个元素的`HorizontalAlignment`属性都设置为`HorizontalAlignment.Left`。

`HorizontalAlignment`属性由`UIElement`类提供，它描述了当元素宽度大于其内容宽度时，元素内容应如何对齐。`HorizontalAlignment`枚举的可能值为`Left`、`Right`、`Center`和`Stretch`。`Stretch`与`Center`非常相似，并且不会拉伸文本、图像或形状元素的内容。如果垂直堆叠面板小于（例如）图像，则`Stretch`的行为类似于`Left`，并将图像对齐到左侧而不是居中。

当显示水平堆叠面板时，需要使用`VerticalAlignment`属性。`VerticalAlignment`枚举的可能值为`Top`、`Bottom`、`Center`和`Stretch`。



图 11-24 展示了一个水平堆叠面板，其中包含顶部对齐的文本、居中的图像以及底部对齐的形状。

**图 11-24.** *使用水平堆叠面板排列具有不同垂直对齐方式的元素*

你可以通过为每个单独的元素设置边距来进一步控制对齐方式。一个元素可以拥有左、右、上、下四个方向的边距。这将在元素之间或元素与堆叠面板边框之间添加间距。你可以使用从 `UIElement` 继承的 `SetMargin(int length)` 方法将所有四个边距设置为相同的值，也可以使用 `SetMargin(int left, int right, int top, int bottom)` 重载方法分别设置每个边距。让我们回到所有元素在垂直堆叠面板中左对齐的示例。如果你将图像的左、右、上、下边距都设置为 20 像素，你将得到如图 11-25 所示的显示效果。

**图 11-25.** *使用水平堆叠面板排列元素，其中图像的左、右、上、下边距均为 20 像素*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 80](img/index-297_1.png)

![Image 81](img/index-297_2.png)

在前面的示例中，没有明确指定元素的宽度和高度。对于垂直堆叠面板中的元素，其宽度被设置为堆叠面板的宽度，而高度则由内容的尺寸计算得出。你可以为垂直堆叠面板中的元素明确指定高度，但其宽度将等于面板的客户区宽度。对于水平堆叠面板，你可以设置子元素的宽度。图 11-26 展示了在垂直堆叠面板中，将图像高度明确设置为 200 像素时的效果。图 11-27 展示了图像高度为 50 像素时的效果。

**图 11-26.** *图像高度明确设置为 200 像素*

**图 11-27.** *图像高度明确设置为 50 像素*

##### 使用画布精确放置组件

堆叠面板使用屏幕分辨率来布局元素。但你无法在像素级别精确控制元素放置的位置。如果你需要指定子元素的精确像素位置，则应使用 `Canvas` 面板。`Canvas` 派生自 `Panel`，可以像 `StackPanel` 一样使用，但它允许你通过 `SetTop` 和 `SetLeft` 方法为各个子元素设置精确的像素位置。清单 11-20 演示了如何使用画布精确放置元素，如图 11-28 所示。

**清单 11-20.** *使用画布精确放置元素*

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Shapes;
using Microsoft.SPOT.Presentation.Media;

namespace CanvasSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();
            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象并将其大小设置为
            // 显示屏幕的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            Canvas canvas = new Canvas();

            // 创建一个文本控件并将其添加到画布
            Font font = Resources.GetFont(Resources.FontResources.small);
            Text text = new Text(font, "I am a racer.");
            Canvas.SetLeft(text, 50);
            Canvas.SetTop(text, 200);
            canvas.Children.Add(text);

            // 创建一个图像并将其添加到画布
            Bitmap racer = Resources.GetBitmap(Resources.BitmapResources.Racer);
            Image image = new Image(racer);
            Canvas.SetLeft(image, 10);
            Canvas.SetTop(image, 10);
            canvas.Children.Add(image);

            // 创建一个矩形形状并将其添加到画布
            Rectangle rect = new Rectangle();
            rect.Fill = new SolidColorBrush(Colors.Blue);
            rect.Width = 100;
            rect.Height = 50;
            Canvas.SetLeft(rect, 200);
            Canvas.SetTop(rect, 50);
            canvas.Children.Add(rect);

            // 将画布添加到窗口。
            mainWindow.Child = canvas;

            // 将窗口可见性设置为可见。
            mainWindow.Visibility = Visibility.Visible;

            return mainWindow;
        }
    }
}
```

**图 11-28.** *使用画布精确放置*

元素的左侧和顶部位置是通过 `Canvas` 的静态方法 `SetLeft` 和 `SetTop` 设置的，而不是像你可能认为的那样，通过 `System.Windows.Forms` 框架中属于元素自身的属性来设置。`SetLeft` 和 `SetTop` 方法接受要放置的 `UI` 元素，以及相对于画布左上角的左侧或顶部像素位置。它会将隐藏的位置信息与元素关联起来，从而使画布能够将元素放置在画布客户区内的指定位置。

这里你不需要指定水平或垂直对齐方式，因为使用画布时，所有元素都会自动调整大小以适应其内容（如果没有设置明确的宽度和高度）。

只有在确实需要像素级控制时，才应使用画布来排列元素。因此，你需要了解最终硬件的显示分辨率，以便针对该分辨率优化屏幕布局。对于其他分辨率，你的布局可能看起来不理想。而堆叠面板在布局 UI 元素以使其最佳适配你的显示器方面表现出色。

#### 使用画笔为控件设置背景

控件元素可以拥有自己独立的背景。本节演示如何使用画笔绘制背景，并介绍 .NET Micro Framework 支持的不同类型的画笔。

`Control` 类提供了 `Background`、`Foreground` 和 `Font` 属性。`Background` 和 `Foreground` 属性的类型是 `Brush`。指定背景画笔允许控件填充其背景。`Foreground` 属性不能与任何内置控件一起使用，但你可以将其用于自定义控件。

每个控件都可以拥有自己独立的背景，默认情况下背景被完全填充为白色。如果你将背景设置为 `null`，则不会为控件绘制背景（它将变为透明），你将看到其父控件的背景。

.NET Micro Framework 提供了以下派生自 `Control` 的类：`Window`、`Border`、`ListBox`、`ListBoxItem`、`ScrollViewer` 和 `ContentControl`（参见图 11-21 中的类层次结构）。

##### 画笔

画笔可用于填充矩形区域，例如控件的背景，或填充形状元素，例如矩形。在 `Microsoft.Presentation.Media` 命名空间中，有三种派生自抽象 `Brush` 类的画笔：`SolidColorBrush`、`LinearGradientBrush` 和 `ImageBrush`。`Brush` 类提供了一个 `Opacity` 属性，允许你控制底层像素如何与新像素混合。

##### SolidColorBrush

最简单的画笔是 `SolidColorBrush`，它只接受一个颜色值，并继承自 `Brush` 类的 `Opacity` 属性。此画笔将使用所选颜色填充控件的整个背景。



如果我们采用清单 11-20 中的代码（其中一些元素被放置在画布上），并添加指令 `mainWindow.Background = new SolidColorBrush(Colors.Gray);`，那么主窗口的背景将完全填充为灰色，如图 11-29 所示。

画布的子元素——`Text`、`Image` 和 `Rectangle`——并非控件，因此它们无法拥有独立的背景。`Colors` 类位于 `Microsoft.SPOT.TinyCore.dll` 程序集的 `Microsoft.SPOT.Presentation.Media` 命名空间中，并提供了预定义的颜色 `Black`、`White`、`Gray`、`Red`、`Green` 和 `Blue`。

**图 11-29.** *灰色背景的主窗口*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 84](img/index-301_1.png)

##### LinearGradientBrush

也可以使用颜色渐变来渲染控件或窗口的背景；本章前面已经讨论过颜色渐变。`LinearGradientBrush` 接受起始颜色和结束颜色，以及渐变的起始和结束位置。

现在，将以下指令添加到清单 11-20 的代码中：

```
mainWindow.Background =
    new LinearGradientBrush(Colors.White, // 起始颜色
                            Colors.Red,   // 结束颜色
                            0,            // 起始 x
                            0,            // 起始 y
                            SystemMetrics.ScreenWidth,  // 结束 x
                            SystemMetrics.ScreenHeight  // 结束 y
                           );
```

显示结果如图 11-30 所示。

**图 11-30.** *具有颜色渐变背景的主窗口*

##### ImageBrush

`ImageBrush` 允许你用位图填充矩形区域。位图可以拉伸以适配矩形的整个区域，也可以不缩放并相对于矩形的左上角对齐。`Stretch` 属性允许你控制是否拉伸位图。默认情况下，位图会被拉伸。

现在，我们将以下代码添加到清单 11-20 中：

```
ImageBrush imageBrush =
    new ImageBrush(Resources.GetBitmap(Resources.BitmapResources.Racer));
imageBrush.Stretch = Stretch.Fill;
mainWindow.Background = imageBrush;
```

你可以在图 11-31 中看到拉伸后的背景图像，而在图 11-32 中，则是使用 `imageBrush.Stretch = Stretch.None;` 的未缩放图像。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 85](img/index-302_1.png)

![Image 86](img/index-302_2.png)

**图 11-31.** *拉伸后的背景图像*

**图 11-32.** *未缩放的背景图像*

#### 在元素周围绘制边框

没有任何元素直接支持在其周围绘制边框。然而，从 `ContentControl` 派生的 `Border` 类可以在特定内容周围显示边框。你可以将一个元素嵌入到边框控件中，然后 `Border` 控件会为你围绕子元素绘制边框。`Border` 内容控件只能包含一个离散的子元素。要在多个元素周围绘制边框，你需要将一个面板元素（`Panel`、`StackPanel` 或 `Canvas`）作为子元素添加到边框元素中，然后将多个子元素放置在该面板元素内。

清单 11-21 演示了如何在窗口周围绘制边框。清单 11-21 中的代码将一个 `Border` 控件作为子元素添加到窗口中，然后将一个文本元素嵌入到边框内；图 11-33 显示了窗口的边框。你可以使用任何画笔来绘制边框。在此示例中，使用了从白色到蓝色的线性渐变画笔（`LinearGradientBrush`）。边框厚度可以通过 `SetBorderThickness` 方法设置；你可以为左、右、上、下边框设置相等的值，也可以使用该方法的四参数重载单独设置每个边框的厚度。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 87](img/index-303_1.png)



**279**

**图 11-33.** *窗口周围的颜色渐变边框*

**清单 11-21.** *绘制窗口周围的颜色渐变边框*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;

namespace WindowBorderSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();
            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象，并将其大小设置为
            // 显示屏幕的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 88](img/index-304_1.png)

Kuhner_973-XC11.fm 第 280 页 2008 年 3 月 25 日星期二 下午 3:40

**280**

第 11 章 ■ 图形与图形用户界面

```csharp
            // 创建一个文本控件。
            Text text = new Text();
            text.Font = Resources.GetFont(Resources.FontResources.small);
            text.TextContent = Resources.GetString(Resources.StringResources.String1);
            text.HorizontalAlignment = Microsoft.SPOT.Presentation.HorizontalAlignment.Center;
            text.VerticalAlignment = Microsoft.SPOT.Presentation.VerticalAlignment.Center;

            Border border = new Border();
            border.SetBorderThickness(10); // 为上下左右设置 10 像素的边框
            border.BorderBrush = new LinearGradientBrush(Colors.White,
                                                         Colors.Blue,
                                                         0, 0,
                                                         SystemMetrics.ScreenWidth,
                                                         SystemMetrics.ScreenHeight);
            border.Child = text; // 将文本元素添加到边框控件中

            // 将边框控件添加到窗口。
            mainWindow.Child = border;

            // 将窗口可见性设置为可见。
            mainWindow.Visibility = Visibility.Visible;

            return mainWindow;
        }
    }
}
```

你甚至可以为特定元素绘制边框（见图 11-34）。清单 11-22 展示了将带边框的文本添加到画布的代码；包含文本元素的 `Border` 控件被添加到画布的指定位置。`Border` 控件使用 `SolidColorBrush` 将整个边框绘制为蓝色。该示例使用了不同的边框厚度。

**图 11-34.** *带有蓝色边框的文本元素*

**清单 11-22.** *显示带有蓝色边框的文本元素*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 281 页 2008 年 3 月 25 日星期二 下午 3:40

第 11 章 ■ 图形与图形用户界面

**281**

```csharp
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Shapes;
using Microsoft.SPOT.Presentation.Media;

namespace ElementBorderSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();
            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象，并将其大小设置为
            // 显示屏幕的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            Canvas canvas = new Canvas();

            // 为文本创建一个边框
            Border textBorder = new Border();
            textBorder.SetBorderThickness(1, 5, 1, 5);
            textBorder.BorderBrush = new SolidColorBrush(Colors.Blue);
            Canvas.SetLeft(textBorder, 20);
            Canvas.SetTop(textBorder, 150);

            // 创建一个文本控件并将其添加到画布
            Font font = Resources.GetFont(Resources.FontResources.NinaB);
            Text text = new Text(font, "带边框的文本");
            textBorder.Child = text; // 将文本添加到边框

            // 将边框添加到画布
            canvas.Children.Add(textBorder);

            // 将画布添加到窗口。
            mainWindow.Child = canvas;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 282 页 2008 年 3 月 25 日星期二 下午 3:40

**282**



# 第 11 章 ■ 图形与图形用户界面

```csharp
// 将窗口可见性设置为可见。
mainWindow.Visibility = Visibility.Visible;
return mainWindow;
```

使用颜色渐变画笔渲染边框时需要格外小心，因为在创建 `LinearGradientBrush` 实例时，需要传入渐变在屏幕坐标中的起始和结束位置才能看到完整的渐变效果。但这可能是个挑战：你并不总能确切知道图形引擎会在显示器的哪个位置以及以多大尺寸绘制边框。在前面的示例中，我们已知主窗口的位置和尺寸，因此能够在那里绘制渐变边框。

`Border` 元素派生自 `Control`，因此它也提供了 `Background` 属性。设置背景画笔后，你的文本元素将同时拥有边框和自定义背景。默认情况下，背景为白色。指定 `null` 可使边框控件以透明背景渲染。如果不需要边框而仅需背景，则应使用更轻量级的 `ContentControl` 类来嵌入元素（`Border` 是 `ContentControl` 的直接子类）。

#### 显示形状

你已经在之前的示例中见识过 `Rectangle` 形状的实际应用。.NET Micro Framework 提供了以下形状元素：`Line`、`Rectangle`、`Polygon` 和 `Ellipse`。这些内置形状位于 `Microsoft.SPOT.Presentation` 命名空间中。你可以从公共抽象基类 `Shape` 派生自定义形状。`Shape` 类提供了描边画笔和填充画笔，但*没有*像 `Control` 类那样的背景画笔属性。

`Line` 元素根据 `Direction` 属性，在其客户区中渲染一条从左上角到右下角或从左下角到右上角的对角线。

该类通过构造函数接收右下角位置。虽然 `Line` 元素继承了 `Fill` 画笔属性，但它不支持任何形式的填充。`Stroke` 描边属性描述线条的颜色。线条粗细将被忽略，因为线条始终为 1 像素粗细。

`Rectangle` 元素在显示器上渲染一个矩形。你需要指定宽度和高度。`Fill` 属性用于设置填充画笔，`Stroke` 属性用于绘制外边框。如果不想让矩形填充，请为 `Fill` 指定 `null`；如果不想让矩形有边框，请为 `Stroke` 属性指定 `null`。描边画笔还指示外边框的粗细和颜色。

`Polygon` 形状使用描边画笔描述的颜色渲染一个封闭多边形。

线条始终为 1 像素粗细（无论指定何种画笔），且不会填充。多边形点的坐标使用一维整数数组描述。x 坐标位于偶数索引，y 坐标位于奇数索引。

`Ellipse` 形状绘制一个具有特定 x 和 y 半径的椭圆。`Ellipse` 元素不支持填充，外边框线条粗细始终为 1 像素。

这些形状在内部使用 `Bitmap` 类进行渲染，该类存在的局限性已在本章第一部分指出。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm Page 283 Tuesday, March 25, 2008 3:40 PM

第 11 章 ■ 图形与图形用户界面

**283**

#### 文本元素

显示简单文本是显示器最常见的任务之一。让我们看看 `Text` 类（参见清单 11-23）。

`Text` 元素允许你在显示器上显示简单文本，并支持多行文本。`TextContent` 属性保存要显示的文本。`Font` 和 `ForeColor` 属性描述文本的外观。要打印多行文本，需要将 `TextWrap` 属性设置为 `true`。

**清单 11-23.** *Microsoft.Presentation.Controls.Text 类*

```csharp
using Microsoft.SPOT;
```


```csharp
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Media;
using System;

namespace Microsoft.SPOT.Presentation.Controls
{
    public class Text : UIElement
    {
        protected Font _font;
        protected string _text;

        public Text();
        public Text(string content);
        public Text(Font font, string content);
        public Font Font { get; set; }
        public Color ForeColor { get; set; }
        public int LineHeight { get; }
        public TextAlignment TextAlignment { get; set; }
        public string TextContent { get; set; }
        public bool TextWrap { get; set; }
        public TextTrimming Trimming { get; set; }
        protected override void MeasureOverride(int availableWidth, int availableHeight, out int desiredWidth, out int desiredHeight);
        public override void OnRender(DrawingContext dc);
    }
}
```

如果元素大于文本内容，可以使用 `HorizontalAlignment` 和 `VerticalAlignment` 属性，采用本章前面介绍的布局元素相同的方法来对齐文本内容。此外，多行文本可以通过 `TextAlignment` 属性进行格式化。不要将此属性与从 `UIElement` 继承的 `HorizontalAlignment` 和 `VerticalAlignment` 属性混淆。`TextAlignment` 属性的有效值为 `Center`、`Left` 和 `Right`。文本元素使用元素的整个可用宽度来显示多行文本。较短的文本行将根据文本对齐设置在外围矩形内对齐。

#### TextFlow 元素

有时，您可能需要使用不同的字体和颜色打印多行文本，或者希望逐页显示大量文本或使其可滚动。针对此类需求，.NET Micro Framework 提供了 `TextFlow` 元素。

`TextFlow` 元素包含一个 `TextRun` 定义列表，这些定义描述了具有特定字体和颜色的文本。

您可以通过 `TextRuns` 属性的 `Add` 方法向列表中添加文本运行。重复执行该命令将在同一行的现有文本之后添加另一个文本运行，并且您可以更改字体和颜色。要换行，您需要将预定义的静态行尾文本运行 `TextRun.EndOfLine` 传递给 `Add` 方法的第二个重载。

清单 11-24 展示了如何构建多行文本显示，图 11-35 展示了输出结果。

**清单 11-24.** *使用不同字体和颜色构建多行文本显示*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;

namespace TextFlowSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();
            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象并将其大小设置为显示屏幕的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            Font font = Resources.GetFont(Resources.FontResources.NinaB);
            Font smallFont = Resources.GetFont(Resources.FontResources.small);

            TextFlow textFlow = new TextFlow();
            textFlow.TextRuns.Add("Hello world.", font, Colors.Black);
            textFlow.TextRuns.Add(" Hello world.", smallFont, Colors.Red);
            textFlow.TextRuns.Add(TextRun.EndOfLine);
            textFlow.TextRuns.Add("Hello world.", font, Colors.Green);

            // 将文本流添加到窗口。
            mainWindow.Child = textFlow;

            // 将窗口可见性设置为可见。
            mainWindow.Visibility = Visibility.Visible;

            return mainWindow;
        }
    }
}
```

**图 11-35.** *使用 TextFlow 元素的文本输出*

#### 分页与可滚动文本

如果空间不足以显示所有文本，`TextFlow` 元素还允许您滚动文本。有两种滚动模式：逐行滚动和逐页滚动。

`TextFlow` 元素会为您处理滚动。因此，您只需使用 `Buttons.Focus(textFlow);` 将输入焦点设置到您的 `TextFlow` 元素上，该元素即可接收并处理用户的输入。`TextFlow` 元素*不会*渲染滚动条或箭头来指示它可以进一步滚动，并且 .NET Micro Framework 不提供独立的滚动条控件。

`TextFlow` 是此处介绍的第一个交互式组件（我们将在后面讨论其他交互式组件以及处理用户交互和事件）。对于清单 11-25 中的示例，它会产生如图 11-36 所示的显示效果，您只需知道如何将焦点设置到文本流元素上，以便您可以使用设备或模拟器的向上和向下按钮滚动文本。该代码还创建了一个输入提供程序实例，用于将硬件按钮的 GPIO 引脚映射到用户界面元素的按钮事件。

**清单 11-25.** *构建一个可滚动的文本显示，允许用户使用 GPIO 按钮滚动*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;

namespace TextFlowScrollingSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();

            // 创建将 GPIO 引脚配置为按钮的对象。
            GPIOButtonInputProvider inputProvider = new GPIOButtonInputProvider(null);

            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象并将其大小设置为显示屏幕的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            Font normalFont = Resources.GetFont(Resources.FontResources.NinaB);
            Font smallFont = Resources.GetFont(Resources.FontResources.small);

            TextFlow textFlow = new TextFlow();
            textFlow.ScrollingStyle = ScrollingStyle.LineByLine;

            // 添加文本
            Color[] colors = new Color[] { Colors.Black, Colors.Gray, Colors.Red, Colors.Green, Colors.Blue};

            for (int i = 0; i < 100; ++i)
            {
                Font font = (i % 2 == 0) ? normalFont : smallFont;
                Color color = colors[i % colors.Length];
                textFlow.TextRuns.Add("Hello world. ", font, color);
                if (i % 2 == 0)
                    textFlow.TextRuns.Add(TextRun.EndOfLine);
            }

            // 将文本流添加到窗口。
            mainWindow.Child = textFlow;

            // 将窗口可见性设置为可见。
            mainWindow.Visibility = Visibility.Visible;

            // 允许用户使用按钮滚动文本
            Buttons.Focus(textFlow);

            return mainWindow;
        }
    }
}
```

**图 11-36.** *可滚动的文本显示*

#### ScrollViewer 元素


在上一节中，您学习了如何创建可滚动的文本显示。对于其他场景，您可能需要向用户呈现无法完全显示在屏幕上的内容。因此，.NET Micro Framework 提供了`ScrollViewer`类（参见清单 11-26）。`ScrollViewer`是`ContentControl`的子类，允许您添加一个独立的子元素，并让用户使用上、下、左、右硬件按钮滚动内容，类似于`TextFlow`元素。与`TextFlow`元素一样，`ScrollViewer`不显示滚动条或箭头。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**288**

第 11 章 ■ 图形和图形用户界面

**清单 11-26.** *Microsoft.SPOT.Presentation.Controls.ScrollViewer 类*

```
using Microsoft.SPOT.Input;
using System;

namespace Microsoft.SPOT.Presentation.Controls
{
    public class ScrollViewer : ContentControl
    {
        public ScrollViewer();
        public int ExtentHeight { get; }
        public int ExtentWidth { get; }
        public int HorizontalOffset { get; set; }
        public int VerticalOffset { get; set; }
        public ScrollingStyle ScrollingStyle { get; set; }
        public int LineHeight { get; set; }
        public int LineWidth { get; set; }
        public event ScrollChangedEventHandler ScrollChanged;
        protected override void ArrangeOverride(int arrangeWidth, int arrangeHeight);
        protected override void MeasureOverride(int availableWidth, int availableHeight, out int desiredWidth, out int desiredHeight);
        protected override void OnButtonDown(ButtonEventArgs e);
        public void LineDown();
        public void LineLeft();
        public void LineRight();
        public void LineUp();
        public void PageDown();
        public void PageLeft();
        public void PageRight();
        public void PageUp();
    }
}
```

清单 11-27 中的示例创建了一个滚动查看器，并向其中添加了一个画布作为子元素。该画布包含几个超出屏幕尺寸的圆形形状（参见图 11-37）。滚动查看器被配置为逐行滚动。`ScrollViewer`控件支持垂直和水平滚动，并在获得输入焦点时响应左、右、上、下硬件按钮。您可以使用`LineWidth`和`LineHeight`属性配置每次按键时内容水平和垂直滚动的像素数（假设您处于逐行滚动模式，而非逐页滚动模式）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**289**

第 11 章 ■ 图形和图形用户界面

`ScrollViewer`会根据其子内容自动确定其延伸的最大行数或页数。清单 11-27 中的`ScrollViewer`元素包含一个`Canvas`元素。嵌入的`Canvas`面板不会计算并提供其所需大小；其提供的所需大小始终为零。因此，您需要显式设置画布的宽度和高度。

`ScrollChange`事件处理程序会在内容滚动时通知您。您可以让控件响应用户输入，或使用`LineXXX`或`PageXXX`方法允许手动滚动。此外，您还可以直接以编程方式设置水平和垂直滚动偏移量。滚动偏移量以像素为单位接受。

**清单 11-27.** *滚动任意内容，例如包含形状的画布*

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Shapes;
using Microsoft.SPOT.Presentation.Media;

namespace ScrollViewerSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();

            // 创建配置 GPIO 引脚为按钮的对象。
            GPIOButtonInputProvider inputProvider = new GPIOButtonInputProvider(null);

            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;
    }
}
```



```csharp
public Window CreateWindow()
{
    // 创建一个窗口对象，并将其尺寸设置为显示器的尺寸。
    mainWindow = new Window();
    mainWindow.Height = SystemMetrics.ScreenHeight;
    mainWindow.Width = SystemMetrics.ScreenWidth;

    // 创建一个滚动查看器
    ScrollViewer scrollViewer = new ScrollViewer();
    scrollViewer.Background = new SolidColorBrush(Colors.Gray);

    // 逐行滚动，每行 10 像素
    scrollViewer.ScrollingStyle = ScrollingStyle.LineByLine;
    scrollViewer.LineWidth = 10;
    scrollViewer.LineHeight = 10;

    // 创建一个画布并添加椭圆形状
    Canvas canvas = new Canvas();
    for (int x = 0; x <= 20; ++x)
    {
        for (int y = 0; y <= 20; ++y)
        {
            Ellipse ellipse = new Ellipse(10, 10);
            ellipse.Stroke = new Pen(Colors.White);
            canvas.Children.Add(ellipse);
            Canvas.SetLeft(ellipse, x * 30);
            Canvas.SetTop(ellipse, y * 30);
        }
    }

    // 我们需要显式设置画布的大小
    // 因为它不会根据其内容自动计算所需尺寸
    canvas.Width = 20 * 30 + 10 * 2;
    canvas.Height = 20 * 30 + 10 * 2;

    scrollViewer.Child = canvas;

    // 将滚动查看器添加到窗口中。
    mainWindow.Child = scrollViewer;

    // 将窗口可见性设置为可见。
    mainWindow.Visibility = Visibility.Visible;

    // 将按钮焦点附加到滚动查看器
    // 以便能够使用上、下、右、左按钮进行滚动
    Buttons.Focus(scrollViewer);

    return mainWindow;
}
```

**图 11-37.** *画布上的形状，可使用滚动查看器进行滚动*

#### 列表框菜单

在本节中，你将学习如何使用 .NET Micro Framework 的 `ListBox` 类创建菜单。列表框包含一个可选项目的集合，并将它们垂直堆叠。每次只能选择一个项目，并且列表框控件会在必要时自动处理项目的垂直滚动。

##### 添加简单文本项

列表框的项目由 `ListBoxItem` 类或其子类表示。`ListBoxItem` 类是另一个 `ContentControl` 的子类，可以包含一个独立的子元素，这使你能够在列表框项目中放置和呈现任何内容。

首先，我们将创建一个包含简单文本条目的列表。要添加一个文本项，你需要使用以下语句：

```csharp
listBox.Items.Add(new Text("Hello world."));
```

`Add` 方法的这个重载接受一个 `UIElement` 对象，并创建并添加一个包含该 UI 元素的 `ListBoxItem` 实例。上述语句与使用 `Add` 方法的第二个重载（接受一个 `ListBoxItem` 对象）的以下语句功能完全相同：

```csharp
ListBoxItem item = new ListBoxItem();
item.Child = new Text("Hello world.");
listBox.Items.Add(item);
```

##### 在选定项更改或按下时获取通知

清单 11-28 显示了创建包含文本项的列表框所需的完整代码。为了让用户能够使用上、下键更改选定项，你需要将焦点设置到你的列表框。如果你希望在选定项更改时收到通知，则需要以下代码：

```csharp
listBox.SelectionChanged +=
    new SelectionChangedEventHandler(listBox_SelectionChanged);
```

你可能希望将列表框用作一种菜单，用户可以通过选择键点击选定的菜单项。因此，你需要订阅以下事件处理程序，以便收到通知并能够执行某些命令：

```csharp
listBox.AddHandler(Buttons.ButtonDownEvent,
    new ButtonEventHandler(listBox_ButtonDown),
    false);
```



### 清单 11-28. *创建包含文本项的列表框*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;

namespace ListBoxWithTextItemsSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();

            // 创建将 GPIO 引脚配置为按钮的对象。
            GPIOButtonInputProvider inputProvider =
                new GPIOButtonInputProvider(null);

            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象，并将其大小设置为
            // 显示屏的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            Font font = Resources.GetFont(Resources.FontResources.NinaB);

            // 创建一个列表框控件并添加文本项
            ListBox listBox = new ListBox();

            for (int i = 0; i < 10; ++i)
            {
                string str = "Item " + i.ToString() + ". Hello World.";
                listBox.Items.Add(new Text(font, str));
            }

            // 将文本控件添加到窗口。
            mainWindow.Child = listBox;

            // 将窗口可见性设置为可见。
            mainWindow.Visibility = Visibility.Visible;

            // 允许用户使用向上和向下按钮选择项。
            Buttons.Focus(listBox);

            // 在所选项目更改时获取通知。
            listBox.SelectionChanged +=
                new SelectionChangedEventHandler(listBox_SelectionChanged);

            // 当使用选择按钮按下所选项目时
            // 获取通知。
            listBox.AddHandler(Buttons.ButtonDownEvent,
                new ButtonEventHandler(listBox_ButtonDown), false);

            return mainWindow;
        }

        private void listBox_SelectionChanged(object sender,
            SelectionChangedEventArgs args)
        {
            Debug.Print("Item " + args.SelectedIndex + " was selected.");
        }

        private void listBox_ButtonDown(object sender, ButtonEventArgs args)
        {
            ListBox listBox = (ListBox)sender;

            if(args.Button == Button.Select)
                Debug.Print("Item " + listBox.SelectedIndex + " was pressed.");
        }
    }
}
```

图 11-38 显示了文本列表框。清单 11-28 中的代码有一个很大的缺点：你无法在屏幕上看到哪个项目被选中。因此，你需要更改所选项目的视觉外观，以向用户指示当前项目；我们将在下一节讨论如何实现。

![Image 93](img/index-318_1.png)
![Image 94](img/index-318_2.png)

**图 11-38.** *一个文本列表框*

##### 高亮显示所选项目

`ListBox` 和 `ListBoxItem` 类是为非常通用的用途而设计的，因此没有提供对高亮显示所选项目的内置支持。你需要自己实现这一点。本节介绍的方法提供了高度的灵活性。

你可以在 `ListBox` 类的 `SelectionChanged` 处理程序中更改新选项目和先前选项目的外观。更好的方法是派生一个能够自行高亮显示的自定义列表框项。`ListBoxItem` 类提供了一个虚拟的 `OnIsSelectedChanged` 方法，你可以重写该方法，以便在项目被选中或取消选中时更改其外观。

清单 11-29 显示了自定义 `HighlightableListBoxItem` 类的实现。

该项目在被选中时将背景更改为蓝色。当未被选中时，不绘制背景，因此它是透明的，并显示列表框的背景。该列表框项同样可以接受任何 `UIElement` 作为其子内容，因此它提供了一个允许你直接传递内容的构造函数。你可以将清单 11-29 中的自定义列表框项与清单 11-28 一起使用，只需对代码进行少量更改，即可看到高亮显示的所选列表框项，如图 11-39 所示。

```csharp
ListBox listBox = new ListBox();

for (int i = 0; i < 10; ++i)
{
    string str = "Item " + i.ToString() + ". Hello World.";
    ListBoxItem item = new HighlightableListBoxItem(new Text(font, str));
    listBox.Items.Add(item);
}
```

**图 11-39.** *高亮显示所选项目*

### 清单 11-29. *一个通用的、可高亮显示的列表框项*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;
using Microsoft.SPOT.Presentation;

namespace Kuehner.SPOT.Presentation.Controls
{
    public class HighlightableListBoxItem : ListBoxItem
    {
        public HighlightableListBoxItem()
        {
            this.Background = null;
        }

        public HighlightableListBoxItem(UIElement content)
        {
            this.Child = content;
            this.Background = null;
        }

        protected override void OnIsSelectedChanged(bool isSelected)
        {
            if (isSelected)
            {
                Color selectionColor = ColorUtility.ColorFromRGB(0x00, 0x94, 0xFF);
                this.Background = new SolidColorBrush(selectionColor);
            }
            else
                this.Background = null;
        }
    }
}
```

我们可以进行进一步的改进。首先，将列表框项稍微分开一些看起来更好。为此，你需要为包含的文本内容添加外边距。不要将外边距添加到外部的父级列表框项，因为那样会显示一个小的、高亮背景。

另一个改进是，当项目被高亮显示时，将文本颜色更改为白色。

由于显示包含文本项的列表框是一种常见场景，因此派生一个自定义的 `HighLightableTextListBoxItem` 来为我们完成所有这些工作是一个好主意（参见清单 11-30）。

### 清单 11-30. *HighlightableTextListBoxItem*

```csharp
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;
using Microsoft.SPOT.Presentation;

namespace Kuehner.SPOT.Presentation.Controls
{
    public class HighlightableTextListBoxItem : HighlightableListBoxItem
    {
        private readonly Text text;

        public HighlightableTextListBoxItem(Font font, string content) : base()
        {
            // 根据给定的字体和文本内容创建并记住一个文本元素
            this.text = new Text(font, content);
            this.text.SetMargin(2); // 为文本设置外边距
            this.Child = this.text; // 添加为子内容
        }

        protected override void OnIsSelectedChanged(bool isSelected)
        {
            if (isSelected)
            {
                Color selectionColor = ColorUtility.ColorFromRGB(0x00, 0x94, 0xFF);
                this.Background = new SolidColorBrush(selectionColor);
                this.text.ForeColor = Color.White;
            }
            else
            {
                this.Background = null;
                this.text.ForeColor = Color.Black;
            }
        }
    }
}
```

现在你有了一个可重用的文本列表框项，它可以创建一个外观漂亮的文本列表框（参见图 11-40）。

![Image 95](img/index-321_1.png)

**图 11-40.** *使用 HighlightableTextListBoxItem*

##### 显示分隔项

你可能希望将项目分组到用分隔符分隔的列表中（参见图 11-41）。



分隔符是一种无法被选中的列表框项。`ListBoxItem` 类提供了 `IsSelectable` 属性，用于配置项是否可被选中。你可以通过向列表框项中添加一个高度为 1 像素的 `Rectangle` 形状来轻松添加分隔符。你应该为矩形形状或列表框项添加边距。在这种情况下，选择哪个添加边距并不重要，因为该项将不可选中且永远不会被高亮显示。你应该将分隔符设为灰色，以表明其不可选中。最好将所有这些封装到一个名为 `SeparatorListBoxItem` 的自定义列表框项中（参见清单 11-31），以形成一个可复用的组件。

**清单 11-31.** *一个可复用的分隔符列表框项*

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Shapes;
using Microsoft.SPOT.Presentation.Media;

namespace Kuehner.SPOT.Presentation.Controls
{
    public class SeparatorListBoxItem : ListBoxItem
    {
        public SeparatorListBoxItem()
        {
            Rectangle rect = new Rectangle();
            rect.Height = 1;
            rect.Stroke = new Pen(Colors.Gray);
            this.Child = rect;
            this.IsSelectable = false;
            this.SetMargin(2);
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 96](img/index-322_1.png)

![图片 97](img/index-322_2.png)

Kuhner_973-XC11.fm 第 298 页 2008 年 3 月 25 日星期二 下午 3:40

**298**

第 11 章 ■ 图形与图形用户界面

**图 11-41.** *带分隔符的列表*

##### 带背景的列表框

在上一章中，你学习了如何创建带背景的控件，以及如何通过将背景设置为 `null` 来创建透明控件。

`ListBox` 类派生自 `ContentControl`，并提供了自己的背景。为了创建带背景的列表框，你需要为列表框的父控件（例如窗口）添加背景，并将列表框的背景设置为 `null`，或者直接设置列表框的背景。

此外，你需要将列表框项的背景设置为 `null`，因为 `ListBoxItem` 是一个内容控件，因此它有自己的背景，默认设置为白色。

`HighlightableListBoxItem` 元素在未选中时具有透明背景。

重要的是，在 `OnIsSelectedChanged` 方法中使背景透明，并在构造函数开头就进行此操作。

但这还不够。`ListBox` 类内部嵌入了一个 `ScrollViewer` 控件，该控件容纳所有列表框项。`ScrollViewer` 是一个内容控件，因此默认提供自己的白色背景。`ScrollViewer` 没有相关属性，但你可以通过列表框的 `Child` 属性获取 `ScrollViewer` 实例。

清单 11-32 演示了如何创建具有渐变颜色背景的列表框，图 11-42 展示了其效果。

**图 11-42.** *带渐变颜色背景的列表*

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 299 页 2008 年 3 月 25 日星期二 下午 3:40

第 11 章 ■ 图形与图形用户界面

**299**

**清单 11-32.** *创建带渐变颜色背景的列表*

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Kuehner.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;

namespace ListBoxBackgroundSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();

            // 创建将 GPIO 引脚配置为按钮的对象。
            GPIOButtonInputProvider inputProvider =
                new GPIOButtonInputProvider(null);

            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象，并将其大小设置为
            // 显示屏的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;
```



// 为窗口添加渐变颜色背景

`mainWindow.Background = new LinearGradientBrush(Colors.White, Colors.Red, 0, 0, mainWindow.Width, mainWindow.Height);`  
`Font font = Resources.GetFont(Resources.FontResources.NinaB);`

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 300 页 2008 年 3 月 25 日，星期二，下午 3:40

**300**  
第 11 章 ■ 图形与图形用户界面

// 创建一个列表框控件并添加文本项

`ListBox listBox = new ListBox();`

// 使列表框透明

`listBox.Background = null;`

// 使内部的滚动查看器也透明  
// 我们通过子属性获取滚动查看器，但  
// 需要将其转换为 Control 才能清除背景

`((Control)listBox.Child).Background = null;`

```
for (int i = 0; i < 10; ++i)
{
    string str = "Item " + i.ToString() + ". Hello World.";
    ListBoxItem item = new HighlightableTextListBoxItem(font, str);
    listBox.Items.Add(item);
    if (i > 0 && i % 4 == 0)
        listBox.Items.Add(new SeparatorListBoxItem());
}
```

// 将文本控件添加到窗口。

`mainWindow.Child = listBox;`

// 将窗口可见性设置为可见。

`mainWindow.Visibility = Visibility.Visible;`

// 允许用户使用上下按钮选择项目。

`Buttons.Focus(listBox);`

// 当所选项目更改时获取通知。

`listBox.SelectionChanged += new SelectionChangedEventHandler(listBox_SelectionChanged);`

// 当使用选择按钮按下所选项目时获取通知。

`listBox.AddHandler(Buttons.ButtonDownEvent, new ButtonEventHandler(listBox_ButtonDown), false);`

`return mainWindow;`

```
private void listBox_SelectionChanged(object sender, SelectionChangedEventArgs args)
{
    Debug.Print("Item " + args.SelectedIndex + " was selected.");
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 98](img/index-325_1.png)

Kuhner_973-XC11.fm 第 301 页 2008 年 3 月 25 日，星期二，下午 3:40

第 11 章 ■ 图形与图形用户界面

**301**

```
private void listBox_ButtonDown(object sender, ButtonEventArgs args)
{
    ListBox listBox = (ListBox)sender;
    if (args.Button == Button.Select)
        Debug.Print("Item " + listBox.SelectedIndex + " was pressed.");
}
```

##### 全尺寸列表框与居中文本

如果在实例化列表框后，将以下代码行添加到清单 11-32 的代码中，你将看到一个如图 11-43 所示的、填满整个屏幕宽度的列表框：  
`listBox.Child.Width = mainWindow.Width;`

你必须设置的不是列表框的宽度，而是列表框子元素（即内部的滚动查看器）的宽度。列表框总是根据嵌入的滚动查看器来计算其所需大小。

**图 11-43.** *一个全尺寸列表框*

如果你的列表框需要像图 11-44 那样显示居中文本，可以将以下代码行添加到 `HighlightableTextListBoxItem` 的构造函数中：  
`this.text.HorizontalAlignment = HorizontalAlignment.Center;`

除了在构造函数中实现此功能外，你也可以为每个项目单独设置对齐方式。创建项目后，你可以设置其子元素的水平对齐方式。对于 `HighlightableTextListBoxItem` 实例，文本元素作为子元素嵌入：  
`ListBoxItem item = new HighlightableTextListBoxItem(font, str);`  
`item.Child.HorizontalAlignment = HorizontalAlignment.Center;`

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 99](img/index-326_1.png)  
![图片 100](img/index-326_2.png)

Kuhner_973-XC11.fm 第 302 页 2008 年 3 月 25 日，星期二，下午 3:40

**302**  
第 11 章 ■ 图形与图形用户界面

**图 11-44.** *一个带有居中文本的全尺寸列表框*

##### 创建包含复杂内容的项目

现在你已经学习了如何创建和配置列表框，以及如何为通用或特殊目的（例如高亮显示所选项目或特殊文本项目）派生自定义列表框项目，你可以利用在前几节中学到的关于用户界面元素的所有知识，来创建包含复杂内容的列表框。



要在列表框项中创建多列，应添加一个水平堆叠面板，并用不同元素（如文本和图像）填充它。你可以为这些元素设置边距以分隔它们，并为每列使用不同的对齐方式。

清单 11-33 中的示例构建了一个相当复杂的列表框（如图 11-45 所示）。前两项是简单的文本项，后面跟着一个分隔符。对于简单的文本项，我们不使用`HighlightableTextListBoxItem`；而是手动创建文本，以便完全控制布局，例如设置边距。我们也可以修改`HighlightableTextListBoxItem`，使其接受一个`Text`元素对象。在简单文本项和一个带图标的文本项之后，列表包含使用垂直堆叠面板的多列项。第一列是右对齐文本，然后是一个图标，接着是左对齐文本。接下来的两项使用文本流元素呈现多行文本。

**图 11-45.** *复杂的列表框内容*

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 303 页 2008 年 3 月 25 日星期二 下午 3:40

第 11 章 ■ 图形与图形用户界面

**303**

**清单 11-33.** *构建复杂列表框*

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Presentation;
using Microsoft.SPOT.Presentation.Controls;
using Kuehner.SPOT.Presentation.Controls;
using Microsoft.SPOT.Presentation.Media;

namespace ComplexListBoxSample
{
    public class Program : Microsoft.SPOT.Application
    {
        public static void Main()
        {
            Program myApplication = new Program();
            Window mainWindow = myApplication.CreateWindow();

            // 创建配置 GPIO 引脚以连接按钮的对象。
            GPIOButtonInputProvider inputProvider =
                new GPIOButtonInputProvider(null);

            // 启动应用程序
            myApplication.Run(mainWindow);
        }

        private Window mainWindow;

        public Window CreateWindow()
        {
            // 创建一个窗口对象，并将其大小设置为
            // 显示屏幕的大小。
            mainWindow = new Window();
            mainWindow.Height = SystemMetrics.ScreenHeight;
            mainWindow.Width = SystemMetrics.ScreenWidth;

            // 为窗口添加渐变颜色背景
            mainWindow.Background = new LinearGradientBrush(Colors.White,
                Colors.Red,
                0, 0,
                mainWindow.Width,
                mainWindow.Height);
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 304 页 2008 年 3 月 25 日星期二 下午 3:40

**304**

第 11 章 ■ 图形与图形用户界面

```
            Font normalFont = Resources.GetFont(Resources.FontResources.NinaB);
            Font smallFont = Resources.GetFont(Resources.FontResources.small);

            // 创建一个列表框控件并添加文本项
            ListBox listBox = new ListBox();

            // 设置宽度使其填满整个屏幕
            listBox.Child.Width = mainWindow.Width;

            // 使列表框透明
            listBox.Background = null;

            // 同时使内部的滚动查看器透明
            // 我们通过子属性获取滚动查看器，但
            // 需要将其转换为 Control 以清除背景
            ((Control)listBox.Child).Background = null;

            // 添加简单文本项
            for (int i = 0; i < 2; ++i)
            {
                string str = "简单文本项";
                Text text = new Text(normalFont, str);
                text.SetMargin(2);
                ListBoxItem item = new HighlightableListBoxItem(text);
                listBox.Items.Add(item);
            }

            // 添加一个分隔符
            listBox.Items.Add(new SeparatorListBoxItem());

            // 添加一个带图标的文本项
            {
                // 创建堆叠面板以对齐元素
                StackPanel stackPanel = new StackPanel(Orientation.Horizontal);

                // 图标
                Bitmap bmp = Resources.GetBitmap(Resources.BitmapResources.Clock);

                // 使用左上角像素的颜色使位图透明。
                // 因此图像不应采用 Bitmap 和 Jpeg 格式，
                // 因为这两种格式需要创建副本才能使其透明。
                // 请改用 Gif 格式。
                bmp.MakeTransparent(bmp.GetPixel(0, 0));

                Image image = new Image(bmp);
                image.SetMargin(2); // 设置边距以分隔图像

                // 在项内垂直居中图标
                image.VerticalAlignment = VerticalAlignment.Center;

                stackPanel.Children.Add(image);
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 305 页 2008 年 3 月 25 日，星期二，下午 3:40

# 第 11 章 ■ 图形与图形用户界面

**305**

```
// 文本
Text text = new Text(normalFont, "带图标和文本的项");
text.SetMargin(2); // 设置边距以分隔文本
// 在项内垂直居中图标
text.VerticalAlignment = VerticalAlignment.Center;
stackPanel.Children.Add(text);

// 创建一个可高亮的列表框项
ListBoxItem item = new HighlightableListBoxItem(stackPanel);
listBox.Items.Add(item);
}

// 添加一个分隔符
listBox.Items.Add(new SeparatorListBoxItem());

// 添加两个多列项
// 使用 i 为第一列添加右对齐的数字
for(int i = 0; i <= 100; i += 50)
{
// 创建堆栈面板以对齐元素
StackPanel stackPanel = new StackPanel(Orientation.Horizontal);

// 添加右对齐文本
Text text1 = new Text(normalFont, i.ToString());
text1.Width = 30;
text1.SetMargin(2); // 设置边距以分隔文本
text1.TextAlignment = TextAlignment.Right;
// 在项内垂直居中图标
text1.VerticalAlignment = VerticalAlignment.Center;
stackPanel.Children.Add(text1);

// 图标
Bitmap bmp = Resources.GetBitmap(Resources.BitmapResources.Audio);
// 使用左上角像素的颜色使位图透明。
// 因此图像不应采用 Bitmap 和 Jpeg 格式，
// 因为需要创建副本才能使其透明。
// 请改用 Gif 格式。
bmp.MakeTransparent(bmp.GetPixel(0, 0));
Image image = new Image(bmp);
image.SetMargin(2); // 设置边距以分隔图像
// 在项内垂直居中图标
image.VerticalAlignment = VerticalAlignment.Center;
stackPanel.Children.Add(image);
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 306 页 2008 年 3 月 25 日，星期二，下午 3:40

**306**

# 第 11 章 ■ 图形与图形用户界面

```
// 文本
Text text = new Text(normalFont, "多列项");
text.SetMargin(2); // 设置边距以分隔文本
// 在项内垂直居中图标
text.VerticalAlignment = VerticalAlignment.Center;
stackPanel.Children.Add(text);

// 创建一个可高亮的列表框项
ListBoxItem item = new HighlightableListBoxItem(stackPanel);
listBox.Items.Add(item);
}

// 添加一个分隔符
listBox.Items.Add(new SeparatorListBoxItem());

// 添加两个多行文本项
for (int i = 0; i < 2; ++i)
{
TextFlow textFlow = new TextFlow();
textFlow.TextRuns.Add("这是第一行。",
normalFont,
Colors.Black);
textFlow.TextRuns.Add(TextRun.EndOfLine);
textFlow.TextRuns.Add("第二行。", normalFont, Colors.Green);
textFlow.TextRuns.Add(TextRun.EndOfLine);
textFlow.TextRuns.Add("第三行。", smallFont, Colors.Red);
textFlow.SetMargin(2);
ListBoxItem item = new HighlightableListBoxItem(textFlow);
listBox.Items.Add(item);
}

// 将文本控件添加到窗口。
mainWindow.Child = listBox;

// 将窗口可见性设置为可见。
mainWindow.Visibility = Visibility.Visible;

// 让用户使用上下按钮选择项。
Buttons.Focus(listBox);

// 当所选项目发生更改时获得通知。
listBox.SelectionChanged +=
new SelectionChangedEventHandler(listBox_SelectionChanged);

// 当使用选择按钮按下所选项目时获得通知。
listBox.AddHandler(Buttons.ButtonDownEvent,
new ButtonEventHandler(listBox_ButtonDown),
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC11.fm 第 307 页 2008 年 3 月 25 日，星期二，下午 3:40

# 第 11 章 ■ 图形与图形用户界面

**307**

```
false);

return mainWindow;
}

private void listBox_SelectionChanged(object sender,
SelectionChangedEventArgs args)
{
Debug.Print("项目 " + args.SelectedIndex + " 已被选中。");
}

private void listBox_ButtonDown(object sender, ButtonEventArgs args)
{
ListBox listBox = (ListBox)sender;
if (args.Button == Button.Select)
Debug.Print("项目 " + listBox.SelectedIndex + " 已被按下。");
}
}
}
```


本节展示了如何构建复杂的列表框。你可以在此基础上进行扩展，甚至使用堆栈面板在屏幕上放置多个列表框或其他附加元素。

下一节将介绍如何处理用户输入（例如按钮点击事件），以构建一个能够响应用户输入的交互式显示界面。

#### 处理用户输入和事件

用户与设备交互的常见方式是通过设备上的 GPIO 硬件按钮。WPF 控件可以处理按钮事件并响应用户输入。你已经了解了 .NET Micro Framework 中所有内置的、可直接使用的交互式元素，例如 `ListBox`、`ScrollViewer` 和 `TextFlow`。本节将介绍如何将硬件事件绑定到 WPF 元素，以及事件路由的工作原理。

如果你创建一个全新的 .NET Micro Framework WPF 窗口应用程序项目，它会自动生成一个 `GPIOButtonInputProvider` 类。该类在程序的主方法中实例化，位置就在主消息循环启动和主窗口显示之前。

```
public static void Main()
{
    Program myApplication = new Program();
    Window mainWindow = myApplication.CreateWindow();

    // 创建将 GPIO 引脚配置为按钮的对象。
    GPIOButtonInputProvider inputProvider = new GPIOButtonInputProvider(null);

    // 启动应用程序
    myApplication.Run(mainWindow);
}
```

该类负责将 GPIO 输入信号映射为按钮事件，并将其提供给 WPF 组件（参见清单 11-34）。GPIO 信号通过 `InterruptPort` 类捕获，映射为 WPF 的按钮事件，并传递给获得焦点的元素。

如果获得焦点的元素未处理该按钮事件，则该事件会向上冒泡到其每个父元素，直到有某个元素处理它为止。

### 清单 11-34. GPIO 按钮输入提供程序

```
using System;
using Microsoft.SPOT;
using Microsoft.SPOT.Input;
using Microsoft.SPOT.Hardware;
using Microsoft.SPOT.Presentation;

namespace ComplexListBoxSample
{
    // 此类将来自模拟 GPIO 引脚 (0-4) 的输入事件分派为
    // Input.Button 事件。它特定于 SDK 的示例模拟器；
    // 如果你使用此代码，请更新此类以反映你的硬件设计。
    public sealed class GPIOButtonInputProvider
    {
        public readonly Dispatcher Dispatcher;
        private ButtonPad[] buttons;
        private ReportInputCallback callback;
        private InputProviderSite site;
        private PresentationSource source;

        private delegate bool ReportInputCallback(InputReport inputReport);

        // 此类将 GPIO 映射为可由
        // Microsoft.SPOT.Presentation 处理的按钮
        public GPIOButtonInputProvider(PresentationSource source)
        {
            // 设置输入源。
            this.source = source;

            // 将我们的对象注册为输入管理器的输入源，
            // 并返回一个 InputProviderSite 对象，该对象将
            // 输入报告转发给输入管理器，
            // 然后输入管理器将输入放入暂存区域。
            site = InputManager.CurrentInputManager.RegisterInputProvider(this);

            // 创建一个委托，引用 InputProviderSite
            // 对象的 ReportInput 方法
            callback = new ReportInputCallback(site.ReportInput);

            Dispatcher = Dispatcher.CurrentDispatcher;

            // 分配按钮板并将（模拟的）硬件引脚分配为
            // 特定按钮的输入。
            ButtonPad[] buttons = new ButtonPad[]
            {
                // 将按钮关联到模拟器/硬件中设置的引脚
                new ButtonPad(this, Button.Left , Cpu.Pin.GPIO_Pin0),
                new ButtonPad(this, Button.Right , Cpu.Pin.GPIO_Pin1),
                new ButtonPad(this, Button.Up , Cpu.Pin.GPIO_Pin2),
                new ButtonPad(this, Button.Select, Cpu.Pin.GPIO_Pin3),
                new ButtonPad(this, Button.Down , Cpu.Pin.GPIO_Pin4),
            };
            this.buttons = buttons;
        }

        // 模拟设备提供了一个包含五个按钮的按钮板
        // 用于用户输入。此类表示该按钮板。
        internal class ButtonPad
        {
            private Button button;
            private InterruptPort port;
            private GPIOButtonInputProvider sink;

            // 构造对象。设置此类以处理模拟
            // 硬件的按钮中断。
            public ButtonPad(GPIOButtonInputProvider sink,
                             Button button,
                             Cpu.Pin pin)
            {
                this.sink = sink;
                this.button = button;

                // 当此 GPIO 引脚为 true 时，调用 Interrupt 方法。
                port = new InterruptPort(pin, true, Port.ResistorMode.PullUp,
                                         Port.InterruptMode.InterruptEdgeBoth);
                port.OnInterrupt += new GPIOInterruptEventHandler(this.Interrupt);
            }

            void Interrupt(Cpu.Pin port, bool state, TimeSpan time)
            {
                RawButtonActions action = state ?
                    RawButtonActions.ButtonUp : RawButtonActions.ButtonDown;
                RawButtonInputReport report = new RawButtonInputReport(sink.source,
                                                                       time,
                                                                       button,
                                                                       action);

                // 将按钮按下事件排队到输入提供程序站点。
                sink.Dispatcher.BeginInvoke(sink.callback, report);
            }
        }
    }
}
```

这个 `GPIOButtonInputProvider` 类使用一个按钮板将引脚关联到按钮。默认情况下，此类使用模拟器的引脚配置。你需要根据设备手册的描述，将设备的特定引脚关联到按钮。模拟器的按钮引脚关联如下所示：

```
ButtonPad[] buttons = new ButtonPad[]
{
    // 将按钮关联到模拟器/硬件中设置的引脚
    new ButtonPad(this, Button.Left , Cpu.Pin.GPIO_Pin0),
    new ButtonPad(this, Button.Right , Cpu.Pin.GPIO_Pin1),
    new ButtonPad(this, Button.Up , Cpu.Pin.GPIO_Pin2),
    new ButtonPad(this, Button.Select, Cpu.Pin.GPIO_Pin3),
    new ButtonPad(this, Button.Down , Cpu.Pin.GPIO_Pin4),
};
```

你的设备表面上的按钮数量可能多于或少于此处列出的数量；清单 11-35 中 `Button` 枚举所表示的按钮是适用的。

### 清单 11-35. 可能的按钮

```
namespace Microsoft.SPOT.Input
{
    public enum Button
    {
        None = 0,
        Menu = 1,
        Select = 2,
        Up = 3,
        Down = 4,
        Left = 5,
        Right = 6,
        Play = 7,
        Pause = 8,
        FastForward = 9,
        Rewind = 10,
        Stop = 11,
        Back = 12,
        Last = 13,
        Home = 13,
    }
}
```

内置的可滚动组件仅响应 `Up`、`Down`、`Right` 和 `Left`。你已经学习了如何为 `Select` 按钮注册事件处理程序，以便在按下选中的列表框项时收到通知。此外，你可以在点击 `Menu` 按钮时为页面显示一个菜单；点击 `Back` 按钮时返回上一个菜单页面；或者使用 `Home` 按钮转到你的起始屏幕。这要求你在设备表面提供这些按钮，并将它们连接到 GPIO 输入引脚。你需要通过自定义输入提供程序将 GPIO 输入引脚映射到预定义的按钮命令。这意味着，使用 WPF 时，你安装的事件处理程序不是针对特定引脚，而是针对按钮，例如 `Button.Menu` 或 `Button.Up`。

为了在你获得焦点的文本流元素被点击按钮时收到通知，你需要添加以下代码行：

```
textFlow.AddHandler(Buttons.ButtonDownEvent,
                    new ButtonEventHandler(textFlow_ButtonDown),
                    false // handledEventsToo
);
```



您也可以将处理程序添加到主窗口而非特定元素，以便无论哪个子元素获得焦点都能接收到事件。此外，还可以触发 `ButtonUpEvent` 来在按钮释放时获得通知。在上述代码中，有一个名为 `handledEventsToo` 的布尔参数。此标志指示您是否也想获取已处理的事件。如果此参数为 `false`，您将不会收到 `TextFlow` 元素的 `Up`、`Down`、`Right` 和 `Left` 事件，因为该元素会处理这些事件（即使它不需要滚动，也会将这些事件标记为已处理）。`Select` 键不会被处理，因此您始终能收到它。如果您想获取所有事件，请将此参数设置为 `true`。

以下代码展示了 `ButtonDownEvent` 的事件处理程序：

```
private void textFlow_ButtonDown(object sender, ButtonEventArgs args)
{
    Debug.Print("Button: " + args.Button);
}
```

您可以通过 `args.Button` 确定点击了哪个按钮。`sender` 参数描述的不是获得焦点的元素：它是添加了事件处理程序的元素，例如 `TextFlow` 对象或主窗口。当前拥有输入焦点的元素可以通过 `Buttons.FocusedElement` 来确定。

#### 创建自定义 UI 元素

以下章节描述了如何通过扩展内置元素或从头编写元素，来创建满足特定需求的自定义 WPF 用户界面元素。

##### 选择正确的基类

要创建自定义用户界面元素，您可以扩展现有元素，也可以从头编写自定义元素。在开始之前，您应该清楚元素的显示和行为方式，以便选择合适的基类。您应该从尽可能轻量级的 `UIElement` 类派生自绘元素；从层次结构的顶部开始选择类。如果您的自绘元素需要渲染背景，请选择 `Control` 作为基类。如果您的元素需要有子元素，并且不需要子元素排列，请选择 `ContentControl`。使用 `Panel` 类或其子类来使用或实现自定义子元素定位。

##### 测量和排列元素

在布局过程中，会为每个元素调用虚拟的 `MeasureOverride` 方法，以告知元素可用的占用空间大小，并允许元素请求其期望的尺寸。此方法接受可用的宽度和高度，并返回元素的期望大小。`Text` 元素实现此方法来计算并返回显示其文本所需的大小，而 `Image` 元素则返回图像的大小。`ContentElement` 对象通过调用其子元素的 `MeasureOverride` 方法来返回子元素的期望大小。要让您的元素填满整个可用空间，请将期望大小设置为可用大小：

```
protected virtual void MeasureOverride(int availableWidth,
    int availableHeight,
    out int desiredWidth,
    out int desiredHeight);
```

系统知道元素的期望大小后，会调用虚拟的 `ArrangeOverride` 方法，让元素知道为此组件分配的最终大小。例如，`Panel` 组件将使用此方法来排列其子元素。您可以像这样进一步分配和初始化依赖于元素大小的对象：

```
protected virtual void ArrangeOverride(int arrangeWidth, int arrangeHeight);
```

##### 渲染自绘元素

所有元素都经过测量和排列后，需要在显示器上渲染。这是通过虚拟方法 `OnRender` 完成的：

```
public virtual void OnRender(DrawingContext dc);
```

该方法接受一个 `DrawingContext` 对象（参见清单 11-36），使您能够在元素的客户区进行绘制。元素的左上角坐标为 (0, 0)。您可以通过 `ActualWidth` 和 `ActualHeight` 属性或 `void GetRenderSize(out int width, out int height)` 方法获取渲染大小。

以下代码展示了一个 `OnRender` 实现，它将在元素的客户区渲染一个椭圆：

```
public override void OnRender(DrawingContext dc)
{
    base.OnRender(dc);
    dc.DrawEllipse(null, // brush: filling not supported
        new Pen(Colors.Blue), // pen
        this.ActualWidth / 2, // x
        this.ActualHeight / 2, // y
        this.ActualWidth / 2, // x radius
        this.ActualHeight / 2); // y radius
}
```

**清单 11-36.** *`Microsoft.SPOT.Presentation.Media.DrawingContext` 类*

```
using Microsoft.SPOT;
using System;

namespace Microsoft.SPOT.Presentation.Media
{
    public class DrawingContext : DispatcherObject
    {
        public DrawingContext(Bitmap bmp);
        public DrawingContext(int width, int height);
        public Bitmap Bitmap { get; }
        public int Height { get; }
        public int Width { get; }
        public void BlendImage(Bitmap source, int destinationX, int destinationY,
            int sourceX, int sourceY,
            int sourceWidth, int sourceHeight,
            ushort opacity);
        public void Clear();
        public void DrawEllipse(Brush brush, Pen pen, int x, int y,
            int xRadius, int yRadius);
        public void DrawImage(Bitmap source, int x, int y);
        public void DrawImage(Bitmap source, int destinationX, int destinationY,
            int sourceX, int sourceY,
            int sourceWidth, int sourceHeight);
        public void DrawLine(Pen pen, int x0, int y0, int x1, int y1);
        public void DrawPolygon(Brush brush, Pen pen, int[] pts);
        public void DrawRectangle(Brush brush, Pen pen, int x, int y,
            int width, int height);
        public void DrawText(string text, Font font, Color color, int x, int y);
        public bool DrawText(ref string text, Font font, Color color, int x, int y, int width, int height,
            TextAlignment alignment, TextTrimming trimming);
        public void GetClippingRectangle(out int x, out int y,
            out int width, out int height);
        public void PopClippingRectangle();
        public void PushClippingRectangle(int x, int y, int width, int height);
        public void SetPixel(Color color, int x, int y);
        public void Translate(int dx, int dy);
    }
}
```

##### 更新元素属性

您的自定义元素可能会提供一些用于配置的属性。如果为需要元素重绘的属性分配新值，则需要调用 `Invalidate` 方法来通知元素需要重绘。

```
public Color TextColor
{
    get{ return this.textColor; }
    set
    {
        this.textColor = value;
        Invalidate();
    }
}
```

如果更改属性会影响元素的大小（例如字体或文本内容属性），则需要调用 `InvalidateMeasure` 来告知组件及其父级期望大小已更改。

更改组件排列方式的属性（例如 `HorizontalAlignment` 属性）需要调用 `InvalidateArrange` 来告知组件及其子元素布局已更改。

##### 处理事件

`UIElement` 类提供了两个虚拟方法，您可以在自定义元素中重写它们以处理来自用户的按钮事件：`OnButtonDown` 和 `OnButtonUp`。如果您处理了一个事件，应将其标记为已处理，以避免不必要的事件进一步路由，并让父元素知道该事件已被处理。

```
protected override void OnButtonDown(ButtonEventArgs e)
{
    if(e.Button == Button.Left)
    {
        ...
        e.Handled = true; // 标记为已处理以避免冒泡
    }
}
```

### 总结



## 第 11 章：图形与图形用户界面

本章分为两个部分。第一部分介绍了如何获取屏幕分辨率，以及如何使用`Bitmap`类在显示器上渲染常见的图形基元、位图和带有不同颜色、不透明度及字体的文本。

第二部分介绍了 WPF，并描述了如何构建能够响应用户输入的丰富用户界面。本章的这一部分展示了各种用户界面元素，你学习了何时以及如何使用、测量和排列这些元素。现在你已经了解了形状、控件、内容控件和面板之间的区别。本章向你展示了如何显示具有透明或渐变颜色背景的元素，我们制作了丰富的列表框菜单，并派生出了满足我们需求的自定义列表框项。你现在还知道了如何将 GPIO 按钮映射到按钮事件，以及如何注册按钮事件来处理用户输入，并且理解了事件路由的工作原理。最后，本章演示了如何派生自定义元素，你应该能够选择正确的基类来满足特定需求。

现在，你已经能够在具有不同屏幕分辨率和颜色深度的显示器上的不同.NET Micro Framework 平台上编写图形用户界面——尽管目前这两个平台仅支持 QVGA（320×240 像素）分辨率的显示。WPF 尤其有助于你编写与屏幕分辨率无关的应用程序，这些应用程序能够动态地利用所有可用的显示尺寸。

既然你已经对整个.NET Micro Framework 基类库有了很好的理解，我们将进入最后一章，该章将向你展示如何使用、配置和扩展.NET Micro Framework 的硬件模拟器，以实现快速原型开发，这种方式在以往的嵌入式编程中是无法实现的。

# 第 12 章：硬件模拟

在本章中，你将学习如何使用.NET Micro Framework 的可扩展模拟器，通过软件描述你的硬件平台来模拟物理硬件。你将学习如何编写和使用自定义模拟器。我们将使用代码和 XML 模拟器配置文件来配置模拟器，并对这两种方法进行比较。本章描述了所有丰富的配置功能；包括详细的配置文件，涵盖了调试自定义模拟器，并描述了高级配置选项。

## 为什么要使用硬件模拟？

可扩展硬件模拟器随.NET Micro Framework 一起提供，允许你在开发 PC 上使用软件模拟不同的硬件平台。这种方法为你提供了一种快速原型机制，并使得你能够在完整硬件可用之前很久就开始开发软件。基于可扩展硬件模拟器的原型也必将影响最终物理平台及外围设备的设计。.NET Micro Framework 的可扩展硬件模拟器为嵌入式开发开辟了全新的可能性。

## 哪些硬件可以被模拟？

模拟器内置支持可通过.NET Micro Framework 访问的硬件组件。你可以模拟通信组件，如 GPIO 端口、SPI 设备、I2C 设备和串行端口。此外，你还可以模拟 LCD、RAM 和闪存、电池单元，以及配置处理器速度等等。

## 模拟器的用户界面

模拟器是一个 PC 应用程序，其图形用户界面是任意的。通常，模拟器有一个使用.NET 中的 Windows Forms 为 Microsoft Windows 编程的图形用户界面。同样，模拟器也可能是一个控制台应用程序。模拟的硬件不需要看起来与真实硬件相同，也不需要与原始硬件拥有完全相同的用户界面。你还可以向模拟器的用户界面添加一些你可能不想包含在真实设备中的模拟器组件；例如，你可以提供用于调试目的的额外组件，例如显示信息或数据输入。

## 可扩展模拟器

正如我所说，.NET Micro Framework 的硬件模拟器由一个用于 Microsoft Windows 的.NET PC 应用程序组成。该应用程序在必要时创建用户界面，并在其自己的线程中启动模拟器。一个模拟器由各种模拟器组件组成。最必要的组件由模拟器自动加载，你可以配置它们或用自定义组件替换现有的组件。此外，.NET Micro Framework SDK 还提供了内置且可配置的组件。你的自定义组件可以扩展提供的组件，也可以从头开始创建。自定义组件的配置和注册通过模拟器配置文件中的 XML 进行；该配置文件由配置引擎解析。使用代码进行编程注册和配置组件也是可能的。然而，更灵活的 XML 配置更可取，因为你可以轻松地对配置文件进行更改，而无需重新编译模拟器应用程序。

模拟器最好使用 Visual Studio 作为.NET 应用程序来开发。在构建模拟器应用程序时，模拟器会自动在注册表中注册。其他.NET Micro Framework 应用程序可以在项目属性中选择该模拟器（而不是真实设备）来在此模拟器上执行和调试应用程序。

## 模拟器入门

对于一个最小的模拟器，你不需要太多；一个.NET Windows 控制台应用程序就足够了。项目必须引用`Microsoft.SPOT.Emulator.dll`程序集，才能使用位于`Microsoft.SPOT.Emulator`命名空间中的`Emulator`类。在模拟器应用程序的`Main`方法（入口点）中，将创建并启动模拟器。仅此而已。该最小模拟器的代码如代码清单 12-1 所示。

**代码清单 12-1.** *控制台应用程序中的最小模拟器*

```
using System;
using Microsoft.SPOT.Emulator;

namespace MinimalConsoleEmulator
{
    class Program
    {
        static void Main()
        {
            new Emulator().Start();
        }
    }
}
```

运行此项目时，你会遇到一个错误，就像执行一个需要可执行文件才能运行的库项目时一样。错误消息告诉你，模拟器没有要运行的.NET Micro Framework 应用程序。当你在 Visual Studio 中为.NET Micro Framework 项目选择一个已注册的模拟器时，Visual Studio 会启动所选注册的模拟器来运行当前的.NET Micro Framework 应用程序项目。

在本章后面，你将看到如何指定一个要在模拟器上运行的.NET Micro Framework 应用程序，这是调试自定义模拟器项目所需的能力。

## 模拟器项目模板



# .NET Micro Framework 硬件仿真

#### 仿真器项目模板

幸运的是，`.NET Micro Framework SDK`提供并安装了一个用于 Visual Studio 的仿真器项目模板（见图 12-1）。该模板会创建一个仿真器项目（见图 12-2），该项目是一个 Windows Forms 应用程序，包含一个空白主窗体以及启动仿真器的代码，如清单 12-2 所示。

**图 12-1.** *选择仿真器项目模板*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 102](img/index-344_1.png)

Kuhner_973-X.book Page 320 Tuesday, March 25, 2008 3:47 PM

**320**

第 12 章 ■ 硬件仿真

**图 12-2.** *使用仿真器项目模板创建的仿真器项目*

**清单 12-2.** *仿真器项目模板创建的`Emulator`类*

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.Threading;
using Microsoft.SPOT.Emulator;

namespace MFEmulator1
{
    class Program : Emulator
    {
        public override void SetupComponent()
        {
            base.SetupComponent();
        }

        public override void InitializeComponent()
        {
            base.InitializeComponent();

            // Start the UI in its own thread.
            Thread uiThread = new Thread(StartForm);
            uiThread.SetApartmentState(ApartmentState.STA);
            uiThread.Start();
        }

        public override void UninitializeComponent()
        {
            base.UninitializeComponent();
            // The emulator is stopped. Close the WinForm UI.
            Application.Exit();
        }

        private void StartForm()
        {
            // Some initial setup for the WinForm UI
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            // Start the WinForm UI. Run() returns when the form is closed.
            Application.Run(new Form1(this));
            // When the user closes the WinForm UI, stop the emulator.
            Stop();
        }

        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        static void Main()
        {
            (new Program()).Start();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book Page 321 Tuesday, March 25, 2008 3:47 PM

第 12 章 ■ 硬件仿真

**321**

一个全新的仿真器项目包含以下文件：

*   `Program.cs`：包含仿真器应用程序的入口点（`Main`方法）以及继承自基类`Emulator`的`Program`类
*   `Form1.cs`（以及`Form1.Designer.cs`）：包含作为`System.Windows.Forms`窗体的仿真器图形用户界面
*   `Emulator.config`：XML 仿真器配置文件

构建项目时，仿真器会自动以项目名称注册到注册表中，然后可供其他`.NET Micro Framework`应用程序使用。注册的具体工作原理以及如何自定义注册将在后面讨论。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book Page 322 Tuesday, March 25, 2008 3:47 PM

**322**

第 12 章 ■ 硬件仿真

> **注意** 编译后的仿真器可执行文件的路径也会存储在注册表中。例如，当您在调试（Debug）和发布（Release）编译之间切换时，此可执行文件路径会发生变化。由于打开`.NET Micro Framework`项目时会收集所有已注册仿真器的信息，因此当仿真器的注册信息发生更改时，必须关闭并重新打开已打开的`.NET Micro Framework`项目。如果正在使用的仿真器是新编译的，则无需执行此步骤，因为可执行文件路径和仿真器名称没有改变。

当然，仿真器 XML 配置文件也会被纳入仿真器项目中。该文件名为`Emulator.config`，在构建项目时，构建过程会将该文件复制到输出目录，并重命名为`<仿真器可执行文件名>.emulatorconfig`。

虽然实现自己的仿真器类并非必需，但自定义仿真器类允许进行额外的配置。您自己的仿真器类需要继承自`Microsoft.SPOT.Emulator.Emulator`类。它是一个仿真器组件，并继承自`Microsoft.SPOT.Emulator.EmulatorComponent`。因此，您可以重写虚方法`SetupComponent`、`InitializeComponent`和`UninitializeComponent`来添加自定义代码。

### 仿真器组件

用于`.NET Micro Framework`的硬件仿真器是一个仿真器组件，它包含用于各种硬件模块和系统组件的附加仿真器组件。仿真器组件方法使仿真器模块化，与物理硬件完全相同。

有三种使用仿真器组件的方式：

*   **使用和配置现有组件**：如果要仿真的硬件系统包含通用硬件模块，您可以使用并配置`.NET Micro Framework`提供的仿真器组件。在这种情况下，您在仿真器的 XML 配置文件中描述类型名称，并且如果需要，可以指定进一步的初始化和配置信息。然后，仿真器应用程序会加载并解析该配置文件。读取指示的仿真器组件的类型名称，并根据配置文件中的参数加载、创建和初始化相应的组件。

*   **扩展现有组件**：您可以通过简单地从中派生一个子类并实现新功能来扩展现有组件。然后，像内置组件一样，通过 XML 配置文件添加和参数化扩展后的组件。

*   **从头开始编程组件**：如果没有可用的或可扩展的现有仿真器组件，您可以从头开始编写一个仿真器组件。您的新自定义仿真器组件继承自`EmulatorComponent`类，并且可以使用现有内置硬件组件的服务。例如，您可能需要一个用于测量设备的仿真器组件，该设备通过串行端口进行接口连接。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book Page 323 Tuesday, March 25, 2008 3:47 PM

第 12 章 ■ 硬件仿真

**323**

## `EmulatorComponent`类

所有仿真器组件都是抽象基类`EmulatorComponent`的子类（见清单 12-3）。通过 XML 配置文件加载的仿真器组件必须拥有一个无参数的默认构造函数。此构造函数必须执行所有必要的初始化，以便即使配置文件中没有用于初始化组件的其他参数，组件也能处于有效状态。

仿真器组件可以通过其`ComponentId`属性唯一标识。此 ID 在仿真器内必须是唯一的。如果配置文件中没有为组件指定此属性，则默认情况下，它将是组件的类名后跟一个随机的全局唯一标识符（GUID）。仿真器组件的 ID 只能分配一次。第二次尝试为`ComponentId`属性分配 ID 将导致异常。

`EmulatorComponent`类拥有五个虚方法，您可以重写这些方法以进行进一步的自定义配置。如果您需要对组件的 XML 部分进行完全自定义解析，可以重写`Configure`方法。默认实现会导致数据由配置引擎解析。在大多数情况下，这种干预是不必要的，因为配置引擎已经非常高效，并提供了丰富的配置机制。

组件的`SetupComponent`方法在组件被加载、初始化并添加到仿真器之后调用。

组件的`InitializeComponent`方法在*所有*组件都正确设置（即加载、初始化并添加到仿真器）后立即调用。

在`UninitializeComponent`方法中，您可以添加清理代码，这些代码将在组件不再使用时执行，即在从仿真器中移除组件之后（例如，当仿真器关闭时）。



`IsReplaceableBy`方法控制仿真器中已存在的组件是否可以被另一个组件替换。如果在`Emulator`类中重写了`LoadDefaultComponents`方法，则可以在分析配置文件之前手动添加组件。`EmulatorComponent`类的`IsReplaceableBy`的标准实现返回`false`。.NET Micro Framework SDK 提供的大多数组件允许相应组件被相同类型或其子类的另一个组件替换。例如，一个仿真器只能有一个内存管理器，因此在`LoadDefaultComponents`的默认实现中创建的内存管理器可以通过 XML 配置被任何内存管理器或其子类的组件替换。

**列表 12-3.** `Microsoft.SPOT.Emulator.EmulatorComponent`类

```
using System;
using System.Xml;

namespace Microsoft.SPOT.Emulator
{
    public abstract class EmulatorComponent
    {
        public EmulatorComponent();

        public string ComponentId { get; set; }
        public Emulator Emulator { get; }
        public bool InvokeRequired { get; }

        public IAsyncResult BeginInvoke(Delegate method);
        public IAsyncResult BeginInvoke(Delegate method, params object[] args);
        public virtual void Configure(XmlReader reader);
        public object EndInvoke(IAsyncResult asyncResult);
        public virtual void InitializeComponent();
        public object Invoke(Delegate method);
        public object Invoke(Delegate method, params object[] args);
        public virtual bool IsReplaceableBy(EmulatorComponent ec);
        public virtual void SetupComponent();
        protected void ThrowIfNotConfigurable();
        protected void ThrowIfNotSetup();
        public virtual void UninitializeComponent();
    }
}
```

如果调用`ThrowIfNotConfigurable`方法，当仿真器及其所有组件已经配置完成时，将抛出异常。通过此方法，可以在属性的 setter 方法中确保在仿真器配置后，属性值在运行时不再被更改。

`Invoke`方法的重载使您能够同步不同线程中仿真器组件的数据访问。对于具有图形用户界面（GUI）的仿真器，GUI 和仿真器在两个不同的线程中运行。在讨论各种仿真器组件时，您将看到具体的示例。

**共享可重用的仿真器组件**

有多个位置可以放置共享的仿真器组件。首先，.NET Micro Framework 提供了内置组件，它们位于`Microsoft.SPOT.Emulator.dll`程序集中，路径为`C:\Program Files\Microsoft .NET Micro Framework\v2.0.3036\Tools`（取决于框架和 Windows 语言版本）。由于每个仿真器都必须引用此程序集，因此它总是自动复制到仿真器目录中。

自定义仿真器组件可以放置在共享库程序集中。包含仿真器组件的共享程序集是 Windows 的类库，并使用完整的 .NET Framework 编译。您需要将它们放置在仿真器所在的目录中，或放入全局程序集缓存（GAC）中。为了能够将程序集放入 GAC，您必须使用强名称工具（`sn.exe`）使用密钥对对其进行签名，然后使用`GacUtil`工具将其复制到 GAC 中。GAC 中的组件可以被广泛使用。

此外，您可以将自定义组件编译到仿真器的可执行主程序集中，在这种情况下，它们不能与其他仿真器一起使用。仅当组件与特定仿真器紧密绑定且无需共享和分发时，才推荐使用此方法。



#### 为仿真器组件创建新的库项目

组件库是一个面向完整 .NET Framework 的类库程序集，其中包含一个或多个仿真器组件。

创建新项目时，需要选择 **Windows 类库**作为项目类型（见图 12-3）。包含仿真器组件的程序集用于仿真器，而仿真器是面向完整 .NET Framework 的 Windows 应用程序。因此，仿真器所引用的程序集（例如包含仿真器组件的程序集）也必须是 Windows 类库。

**图 12-3.** *为仿真器组件创建新的库项目* 无论如何，必须将 `C:\Program Files\Microsoft .NET Micro Framework\v2.0.3036\Tools` 目录（取决于框架版本和 Windows 语言版本）中的 `Microsoft.SPOT.Emulator.dll` 程序集添加为项目的引用。该程序集中包含 .NET Micro Framework 提供的所有组件，你可以将其用作自定义组件的基础。对于每个自定义仿真器组件，你需要添加一个类，该类直接继承自 `EmulatorComponent` 或其派生类。

```
using System;
using System.Threading;
using Microsoft.SPOT.Hardware;
using Microsoft.SPOT.Emulator;
using Microsoft.SPOT.Emulator.Time;
using Microsoft.SPOT.Emulator.Gpio;
```

```
namespace Kuehner.SPOT.Emulator
{
    public sealed class Oscillator : GpioPort
    {
        ...
    }
}
```

> **注意** 组件库必须始终与仿真器位于同一目录中，或位于全局程序集缓存 (GAC) 中。如果该库未被仿真器引用，则需要手动确保其位于正确的目录或 GAC 中，因为在构建仿真器时，该库不会自动进行本地复制。通过 XML 仿真器配置，可以在不使仿真器静态引用该程序集的情况下，使用该程序集中的组件。

#### XML 配置

在接下来的章节中，我们将探讨 XML 配置，你将了解为何以及如何使用 XML 配置文件来描述你的仿真器组件。

#### 编程配置与 XML 配置

描述仿真器组件有两种方式：你可以使用程序代码配置仿真器组件，或者使用仿真器配置文件（一个 XML 文件，其中包含要加载到仿真器中的组件列表）进行配置。此外，该文件还可以包含其他组件的配置部分，例如 GPIO 端口的引脚编号以及组件的其他属性。XML 配置由配置引擎解析。

清单 12-4 展示了通过 XML 配置文件描述组件的方式，清单 12-5 则展示了通过程序代码进行配置的方式，以供对比。

**清单 12-4.** *仿真器组件的 XML 配置*

```
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
    <ComPort>Kuehner.SPOT.Emulator.ComPortToPhysicalPcSerialPort, ComPortEmulatorComponents</ComPort>
    <MemoryManager>Microsoft.SPOT.Emulator.Memory.MemoryManager</MemoryManager>
    <RamManager>Microsoft.SPOT.Emulator.Memory.RamManager</RamManager>
  </Types>
  <EmulatorComponents>
    <GpioPort id="myGpio">
      <Pin>5</Pin>
      <ModesAllowed>OutputPort</ModesAllowed>
      <ModesExpected>OutputPort</ModesExpected>
    </GpioPort>
    <ComPort>
      <ComPortHandle>Usart1</ComPortHandle>
      <Baudrate>9600</Baudrate>
      <PhysicalPortName>COM3</PhysicalPortName>
    </ComPort>
    <MemoryManager id="myMemManager">
      <RamManager type="RamManager" id="myRamManager">
        <Size format="HexNumber">200000</Size>
      </RamManager>
    </MemoryManager>
  </EmulatorComponents>
</Emulator>
```

**清单 12-5.** *使用代码配置组件*

```
using System;
using System.Windows.Forms;
using System.Threading;
using System.Globalization;
using Microsoft.SPOT.Hardware;
using Microsoft.SPOT.Emulator;
using Microsoft.SPOT.Emulator.Gpio;
using Microsoft.SPOT.Emulator.Com;
using Microsoft.SPOT.Emulator.Memory;
using Kuehner.SPOT.Emulator;

namespace MFEmulator1
{
    class Program : Emulator
    {
        public override void SetupComponent()
        {
            GpioPort gpioPort = new GpioPort();
            gpioPort.ComponentId = "myGpio";
            gpioPort.Pin = (Cpu.Pin)5;
            gpioPort.ModesAllowed = GpioPortMode.InputOutputPort;
            gpioPort.ModesExpected = GpioPortMode.InputOutputPort;
            RegisterComponent(gpioPort);

            ComPortToPhysicalPcSerialPort comPort = new ComPortToPhysicalPcSerialPort();
            comPort.ComPortHandle = new ComPortHandle(TransportType.Usart, 1);
            comPort.Baudrate = 9600;
            comPort.PhysicalPortName = "COM3";
            RegisterComponent(comPort);

            MemoryManager memoryManager = new MemoryManager();
            memoryManager.ComponentId = "myMemManager";
            RamManager ramManager = new RamManager();
            ramManager.ComponentId = "myRamManager";
            ramManager.Size = uint.Parse("200000", NumberStyles.HexNumber);
            memoryManager.RamManager = ramManager;
            RegisterComponent(memoryManager);

            base.SetupComponent();
        }
        ...
    }
}
```

你可以看到，使用 XML 配置时，上级元素引用相应的类型声明，子元素则对应组件的公共属性。配置文件中的所有组件都会在仿真器启动时被加载、配置并注册。这些组件可以像通过程序代码创建的组件一样使用。

配置文件提供了一个中心位置来描述系统的组件。某些组件可以轻松替换，或者仿真器可以通过不同的配置文件表现出不同的行为，其中每个配置可以代表例如硬件的另一个库存单位 (SKU)。诸如处理器速度、内存容量和布局、引脚配置等属性可以轻松更改，而无需拥有多个不同的仿真器程序集，也无需每次都重新编译仿真器。

#### 注册组件

一个 XML 文件包含两个部分（见清单 12-6）。首先是 `Types` 部分，其中包含用于解析类型的信息（完全限定的类型名称，以及可选的程序集名称）。在 `EmulatorComponents` 部分中，列出了仿真器组件并进行了描述。

**清单 12-6.** *包含 Types 和 EmulatorComponents 部分的示例 XML 配置文件*

```
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
  <Types>
    <Display>Microsoft.SPOT.Emulator.Lcd.LcdDisplay</Display>
  </Types>
  <EmulatorComponents>
    <Display id="mydisplay">
      <Width>320</Width>
      <Height>240</Height>
      <BitsPerPixel>16</BitsPerPixel>
    </Display>
  </EmulatorComponents>
</Emulator>
```

在清单 12-6 的配置文件中，`Types` 部分指明仿真器组件类 `Microsoft.SPOT.Emulator.Lcd.LcdDisplay` 可以在 `EmulatorComponents` 部分中作为 `Display` 被引用和配置。`Display` 标识符是任意的——不必将其命名为组件的类型名称；只需在两个部分中保持一致即可，类似于局部变量。

> **提示** 理想情况下，`Types` 部分中的组件类型声明不应包含前导和尾随空格以及换行符；它们可能会阻止类型被解析。



在`EmulatorComponents`部分，注册并配置了一个带有`Display`标签的新仿真器组件。即使没有可配置的属性，或者您不打算指定进一步的配置，也必须指定该标签，以便创建并注册该组件。空的`<Display/>`标签将创建该组件，并将所有属性初始化为默认值。`id`参数对于所有组件必须是唯一的。如果缺少此 ID，组件将获得一个随机但唯一的 ID，该 ID 由类名和 GUID 组成。

在配置后，您可以通过已知的 ID`mydisplay`从仿真器应用程序中寻址清单 12-6 中的组件。

像内存管理器这样的基础组件，已经由仿真器类的默认实现在`LoadDefaultComponents`虚方法中注册，这确保了即使没有配置文件，仿真器也能正常工作。当使用配置文件注册新组件时，会调用每个已注册组件的`IsReplaceableBy`方法，以检查现有组件是否可以被新组件替换。这保证了仿真器不会拥有多个应该只存在一次的竞争组件，例如内存管理器。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book Page 330 Tuesday, March 25, 2008 3:47 PM

**330**

第 12 章 ■ 硬件仿真

可选地，您可以在 XML 文件中进一步配置组件。在前面的示例（清单 12-6）中，指定了 LCD 的分辨率和颜色深度。如果您查看`Microsoft.SPOT.Emulator.Lcd.LcdDisplay`类（见清单 12-7），来自`Microsoft.SPOT.Emulator.dll`程序集，您可以看到可配置的参数（来自清单 12-6）正好引用了具有读写访问权限的公共属性。类的默认构造函数必须确保，如果在 XML 配置文件中未指定配置，则属性被正确初始化，从而使组件始终处于有效状态。

**清单 12-7.** *`Microsoft.SPOT.Emulator.Lcd.LcdDisplay`类*

```csharp
using Microsoft.SPOT.Emulator;
using System;

namespace Microsoft.SPOT.Emulator.Lcd
{
    public class LcdDisplay : EmulatorComponent
    {
        public LcdDisplay();
        protected LcdDisplay(int w, int h, int bpp);
        public int BitsPerPixel { get; set; }
        public int Height { get; set; }
        public int Width { get; set; }
        public event OnDevicePaintEventHandler OnDevicePaint;
        public override bool IsReplaceableBy(EmulatorComponent ec);
        public override void SetupComponent();
    }
}
```

■**注意** 您不得通过其`ComponentId`属性在配置文件中设置仿真器组件的 ID。您需要始终通过`id`参数设置组件 ID。

`Types`部分需要更深入的了解；请参见清单 12-8。此部分负责解析组件类型。

**清单 12-8.** *使用来自`Microsoft.SPOT.Emulator.dll`程序集的默认组件*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
    </Types>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book Page 331 Tuesday, March 25, 2008 3:47 PM

第 12 章 ■ 硬件仿真

**331**

```xml
    <EmulatorComponents>
        <GpioPort id="Pin_Left">
            <Pin>0</Pin>
            <ModesExpected>InputOutputPort</ModesExpected>
            <ModesAllowed>InputOutputPort</ModesAllowed>
        </GpioPort>
        <GpioPort id="Pin_Right">
            <Pin>1</Pin>
            <ModesExpected>InputOutputPort</ModesExpected>
            <ModesAllowed>InputOutputPort</ModesAllowed>
        </GpioPort>
    </EmulatorComponents>
</Emulator>
```

如您在清单 12-8 中所见，您可以在后续的`EmulatorComponents`部分多次使用和引用在`Types`中定义的类型。在那里，您可以注册和配置多个相同类型的组件，只要它们具有不同的 ID。

在两个示例中，都使用了来自`Microsoft.SPOT.Emulator.dll`程序集的现有组件。因此，在`Types`部分仅指示完全限定的类型名称（包括命名空间）就足够了。

现在，如果您需要加载自定义组件（这些组件必须位于另一个程序集或仿真器程序集中），您还需要指定程序集名称——即使组件位于仿真器应用程序程序集中。清单 12-9 演示了如何使用配置文件加载自定义仿真器组件。

**清单 12-9.** *使用配置文件加载自定义仿真器组件*

```xml
<Emulator>
    <Types>
        <TMP100>I2CTemperatureSensorSampleEmulator.TMP100Sensor,
            I2CTemperatureSensorSampleEmulator</TMP100>
    </Types>
    <EmulatorComponents>
        <TMP100 id="TMP100">
            <Address>72</Address>
        </TMP100>
    </EmulatorComponents>
</Emulator>
```

对于程序集名称，您不得附加文件扩展名（`.exe`或`.dll`）。程序集名称通常与文件名对应，但您可以在项目属性的“应用程序”页面上更改它；请参见图 12-4。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 104](img/index-356_1.png)

Kuhner_973-X.book Page 332 Tuesday, March 25, 2008 3:47 PM

**332**

第 12 章 ■ 硬件仿真

**图 12-4.** *更改程序集的名称*

通过指示版本号、区域性和公钥令牌，可以更精确地描述程序集。因此，加载仿真器组件类型的类型信息可能如下所示：

`<namespace>.<type name>, <assembly name>, [Version=1.0.0.0], [Culture=neutral], [PublicKeyToken=1270f5f21e7f4192]`

在仿真器中查找和加载数据类型和程序集，是通过标准的.NET 加载机制进行的，该机制使用`Type`类的`GetType`方法和已加载的`Microsoft.SPOT.Emulator`程序集的`GetType`方法。关于物理内存位置的要求，已在前面关于共享可重用仿真器组件库的章节中描述过。组件本身可以放置在以下位置之一：

*   `Microsoft.SPOT.Emulator.dll`程序集
*   仿真器的可执行程序集
*   仿真器目录中的库程序集
*   GAC 中的程序集

对于在`Microsoft.SPOT.Emulator.dll`程序集中提供的组件（因此，在`Types`部分不需要指示程序集名称），您也可以直接指定数据类型。这允许您省略`Types`部分中的声明。例如，代替以下几行：

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book Page 333 Tuesday, March 25, 2008 3:47 PM

第 12 章 ■ 硬件仿真

**333**

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <Types>
        <GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>
    </Types>
    <EmulatorComponents>
        <GpioPort id="Pin_Left">
            <Pin>0</Pin>
            <ModesExpected>InputOutputPort</ModesExpected>
            <ModesAllowed>InputOutputPort</ModesAllowed>
        </GpioPort>
    </EmulatorComponents>
</Emulator>
```

以下写法也是可行的：

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
    <EmulatorComponents>
        <Microsoft.SPOT.Emulator.Gpio.GpioPort id="Pin_Left">
            <Pin>0</Pin>
            <ModesExpected>InputOutputPort</ModesExpected>
            <ModesAllowed>InputOutputPort</ModesAllowed>
        </Microsoft.SPOT.Emulator.Gpio.GpioPort>
    </EmulatorComponents>
</Emulator>
```

由于第二个示例不适用于您的自定义组件，仅适用于来自`Microsoft.SPOT.Emulator.dll`程序集的组件，因此建议始终在`Types`部分声明类型。

**删除或更新现有组件**

在上一节中，您了解了组件如何通过仿真器配置文件注册，以及在哪些情况下它们可以替换现有组件。现在，您将学习如何通过指定其 ID 来删除或更新现有组件。



在默认仿真器实现的 `LoadDefaultComponents` 方法中，通过编程方式创建的组件各自拥有一个随机的唯一 ID。以下示例演示了如何使用这些 ID 删除和更新现有组件；因此，你需要在 `LoadDefaultComponents` 方法中，以编程方式创建并注册一个具有已知 ID 的组件。自定义组件与 .NET Micro Framework 提供的内置组件之间没有区别。要注册具有指定 ID 的组件，你需要在继承自默认 `Emulator` 类的自定义仿真器类中重写 `LoadDefaultComponents` 方法。在以下示例中，将注册一个新的电池组件。不要忘记调用 `LoadDefaultComponents` 的基类实现，以便加载基础组件。

```
protected override void LoadDefaultComponents()
{
    base.LoadDefaultComponents();
    BatteryCell battery = new BatteryCell();
    battery.ComponentId = "myBattery";
    RegisterComponent(battery);
}
```

现在，该组件已通过程序代码添加到仿真器中，接下来你将学习如何使用配置文件将其移除：

```
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
    <Types>
        <Battery>Microsoft.SPOT.Emulator.Battery.BatteryCell</Battery>
    </Types>
    <EmulatorComponents>
        <Battery removes="myBattery" />
    </EmulatorComponents>
</Emulator>
```

尽管正在移除该组件，但你仍需指定一个有效的类型。在此例中，`Battery` 被定义为 `Microsoft.SPOT.Emulator.Battery.BatteryCell`，与将要移除的组件类型一致。有效类型可以是待移除组件的数据类型，也可以是它的子类。

现有的电池组件也可以更新，并且稍后可以通过配置文件更改组件的属性，而无需注册新组件。配置文件中未指定的属性将保留其原始值。

```
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
    <Types>
        <Battery>Microsoft.SPOT.Emulator.Battery.BatteryCell</Battery>
    </Types>
    <EmulatorComponents>
        <Battery updates="myBattery">
            <Voltage>5123</Voltage>
            <StateOfCharge>35</StateOfCharge>
        </Battery>
    </EmulatorComponents>
</Emulator>
```

也可以在配置文件中更改已注册组件的 ID。你可以通过以下 XML 片段实现：

```
<EmulatorComponents>
    <Battery updates="myBattery" id="myUpdatedBattery">
        <Voltage>5123</Voltage>
        <StateOfCharge>35</StateOfCharge>
    </Battery>
</EmulatorComponents>
```

**注意：** 实际上，你应该也能够使用 `replaces` 属性，通过指定现有组件和新组件的 ID 来替换已存在的组件。然而，由于配置引擎中的一个错误，此功能目前无法正常工作。

#### 具有简单类型的组件属性

如前所述，组件类的所有公共属性都可以通过 XML 配置文件进行配置。因此，这些属性必须实现为可读可写。

在以下示例中，你将详细了解组件属性的各种数据类型是如何通过 XML 进行配置的。

字符串数据直接从 XML 中应用：

```
<MyComponent>
    <MyStringProperty>这是要分配给属性的文本</MyStringProperty>
</MyComponent>
```

布尔属性可以是 `true` 或 `false`；值的大小写无关紧要。

```
<MyComponent>
    <MyBooleanProperty>true</MyBooleanProperty>
</MyComponent>
```

`byte`、`sbyte`、`ushort`、`short`、`uint`、`int`、`ulong` 和 `long` 类型的整数属性默认使用十进制表示法进行配置：

```
<MyComponent>
    <MyIntegerProperty>1234</MyIntegerProperty>
</MyComponent>
```

此外，你也可以使用十六进制表示法指定整数：

```
<MyComponent>
    <MyIntegerProperty format="HexNumber">AAAA</MyIntegerProperty>
</MyComponent>
```

与传统 XML 不同，配置引擎会根据当前区域性解析仿真器配置文件中的组件属性。对于目前介绍的数据类型，区域性无关紧要。但是，对于具有浮点数的属性，小数点分隔符取决于区域性。默认情况下，.NET 应用程序将底层操作系统的区域性作为当前区域性。因此，在德语版 Windows 上，值 `123,45` 的解释方式与英语版不同。

**警告：** 在仿真器配置文件中使用浮点数时，仿真器依赖于操作系统的语言版本。

为避免转换问题，应避免在属性中使用浮点数。这正是微软在 SDK 提供的内置组件中所做的。例如，对于电池组件，电压以毫伏（整数）而非伏特来描述。

当无法避免时，有一种方法可以解决转换问题。你需要重写仿真器的 `Configure` 方法。在分析配置文件之前，需要设置固定区域性，并在配置完成后立即将其恢复为原始区域性（参见清单 12-10）。之后，你的仿真器将无差别地解释配置文件（针对不同区域性）；固定区域性等同于美国英语区域性。

**清单 12-10.** *配置文件的区域性不变解析*

```
class Program : Emulator
{
    public override void Configure(System.Xml.XmlReader reader)
    {
        Thread.CurrentThread.CurrentCulture = CultureInfo.InvariantCulture;
        base.Configure(reader);
        Thread.CurrentThread.CurrentCulture = CultureInfo.InstalledUICulture;
    }
}
```

枚举属性直接以枚举值的名称来描述；名称的大小写无关紧要。例如，枚举 `MyEnum {NameA, NameB, NameC};` 在 XML 文件中的使用方式如下：

```
<MyComponent>
    <MyEnumProperty>NameB</MyEnumProperty>
</MyComponent>
```

此外，你也可以指定枚举成员的整数值。例如，在描述 GPIO 端口的 `Cpu.Pin` 类型属性时，就会用到这一点。

如果你没有为枚举成员显式指定特定的整数值，则从第一个成员开始，按顺序从 0 开始编号。因此，`NameA` 的值为 0，`NameB` 的值为 1，`NameC` 的值为 2。因此，以下两个 C# 声明是等价的：`MyEnum {NameA, NameB, NameC};` 和 `MyEnum {NameA = 0, NameB = 1, NameC = 2};`。

在 XML 配置中，你可以指定值 `1` 来代替写入 `NameB`：

```
<MyComponent>
    <MyEnumProperty>1</MyEnumProperty>
</MyComponent>
```

对于带有 `Flags` 属性的枚举，你可以使用 OR 运算符组合多个选项。设想以下带有 `Flags` 属性的枚举：

```
[Flags]
MyEnum {NameA = 1, NameB = 2, NameC = 4};
```

在 XML 配置中，你可以列出多个以逗号分隔的成员。你可以按以下方式在 XML 中使用前面的枚举：

```
<MyComponent>
    <MyEnumProperty>NameB, NameC</MyEnumProperty>
</MyComponent>
```

这对应于以下程序代码：`myComponent.MyEnumProperty = NameB | NameC`。



同样，使用 `Flag` 枚举时，你可以直接指定一个整数值，但无法使用逗号分隔的表示法。你只能计算并写入组合标志的直接整数值。因此，以下示例的结果与上一个相同，因为 `2 | 4`（或 `2 + 4`）得到的值为六：

```
<MyComponent>
  <MyEnumProperty>6</MyEnumProperty>
</MyComponent>
```

#### 解析属性值

本节详细描述了如何将 XML 转换为组件属性的数据类型，以及如何将这种转换用于自定义数据类型。

对于字符串属性，无需转换；文本直接从 XML 中获取并分配给属性。

枚举的解析方式与其余大多数数据类型几乎相同，但并非完全一致。`Enum` 类为静态 `Parse` 方法提供了两个重载。配置引擎内部使用以下方法进行 XML 与枚举的转换：`MyEnum myEnum = (MyEnum)Enum.Parse(typeof(MyEnum), "NameA", false);` 除字符串和枚举之外的所有简单数据类型都拥有各种静态 `Parse` 方法。

在这些重载中，有一个重载恰好接受一个字符串参数。该方法解释字符串参数并返回该类型的一个实例。对于 `int` 和/或 `System.Int32` 类，带有字符串参数的 `Parse` 方法的签名如下所示：`public static int Parse(string s);`

配置引擎通过反射为每个属性查找此 `Parse` 方法，并调用它来转换 XML 数据并将值分配给该属性。例如，Microsoft 在 `ComPort` 类及其 `Microsoft.SPOT.Emulator.Com.ComPortHandle` 类型的 `ComPortHandle` 属性中使用了这种方法。在那里，该方法从字符串 `Usart1` 中提取传输类型和 COM 端口号，并创建和返回一个 `ComPortHandle` 对象。由于这种方法非常通用，你也可以将其用于自定义数据类型。因此，自定义数据类型只需实现带有 `String` 参数的静态方法，并从提供的字符串数据中返回该数据类型的一个实例。这种方法适用于类和结构体。代码片段清单 12-11 演示了自定义解析。

**清单 12-11.** *自定义解析*

```
public class MyType
{
    …
    public static MyType Parse(string s)
    {
        …
    }
    …
}

public class MyEmulatorComponent : EmulatorComponent
{
    private MyType myProperty;
    …
    public MyType MyProperty
    {
        get { return this.myProperty; }
        set { this.myProperty = value; }
    }
    …
}
```

清单 12-12 展示了一个模拟器配置文件的 XML 片段，演示了自定义解析的使用。

**清单 12-12.** *用于自定义属性解析的 XML*

```
<EmulatorComponents>
  <MyEmulatorComponent id="myComponent">
    <MyProperty>ValueToParse</MyProperty>
  </MyEmulatorComponent>
</EmulatorComponents>
```

配置引擎读取 XML 配置文件（清单 12-12）中的 `MyProperty` 标签后，它会通过反射在模拟器组件（清单 12-11 中的 `MyEmulatorComponent` 类）中查找名为 `MyProperty` 的属性。之后，它确定属性类型（清单 12-11 中的 `MyType` 类）并搜索 `Parse` 方法。最后，它调用找到的 `MyType.Parse` 静态方法，并将 XML 文件中的属性值（清单 12-12 中的 `ValueToParse`）传递给它。`Parse` 方法根据字符串参数返回一个 `MyType` 对象。这个新对象将被分配给属性 `MyEmulatorComponent.MyProperty`（参见清单 12-11）。

#### 格式说明符

你已经了解了如何通过在配置文件中使用 `format = "HexNumber"` 说明符来以十六进制表示法配置整数属性；这是我所知的唯一使用格式参数的情况。但这同样是一种通用方法，因此你可以使用 format 属性实现自定义解析。以下是使用 format 属性的示例：

```
<MyComponent>
  <MyIntegerProperty format="HexNumber">AAAA</MyIntegerProperty>
</MyComponent>
```

如果你查看像 `byte`、`sbyte`、`ushort`、`short`、`uint`、`int`、`ulong` 和 `long` 这样的简单整数数据类型，你会发现所有类型都公开了一个具有以下参数的静态解析方法：`public static int Parse(string s, NumberStyles style);`

前面 XML 配置中 format 属性的 `HexNumber` 值是 `NumberStyles` 枚举的一个成员。因此，前面的 XML 片段对应于以下代码：

```
myComponent.MyIntegerProperty = int.Parse("AAAA", NumberStyles.HexNumber);
```

具体来说，其工作方式如下：如果在属性的 XML 配置中指定了 format，配置引擎会检查属性类型是否提供了一个带有字符串参数和任意枚举参数的静态方法。对于解释，适用与枚举属性配置相同的规则。

#### 复杂数据类型

如清单 12-13 所示的具有多个属性的复杂数据类型，或者没有 `Parse` 方法的数据类型，也可以通过 XML 配置为组件属性。

**清单 12-13.** *具有复杂属性的类*

```
using System;
using Microsoft.SPOT.Emulator;

namespace ConfigurationSampleEmulator
{
    public class MyClass
    {
        public bool B;
        private int i;

        public int I
        {
            get { return this.i; }
            set { this.i = value; }
        }
    }

    public sealed class MyComp : EmulatorComponent
    {
        private MyClass complexProp;

        public MyClass ComplexProp
        {
            get { return this.complexProp; }
            set { this.complexProp = value; }
        }
    }
}
```

模拟器组件拥有 `MyClass.MyClass` 类型的 `ComplexProp` 属性。`MyClass.MyClass` 包含一个公共属性 `I` 和一个公共字段 `B`。XML 配置文件如清单 12-14 所示。

**清单 12-14.** *配置复杂属性*

```
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <MyComp>ConfigurationSampleEmulator.MyComp, ConfigurationSampleEmulator</MyComp>
  </Types>
  <EmulatorComponents>
    <MyComp id="MyComp">
      <ComplexProp>
        <B>true</B>
        <I>5</I>
      </ComplexProp>
    </MyComp>
  </EmulatorComponents>
</Emulator>
```

在清单 12-14 的配置文件中，你可以看到 `ComplexProp` 组件属性及其公共字段 `B` 和公共属性 `I` 的配置。

只有作为公共属性公开的组件属性才能被配置。另一方面，你可以使用 XML 配置复杂组件属性的公共属性和公共字段（参见清单 12-14）。然而，将成员公开为公共成员并不是一个好做法，因为可能会缺少验证。

如果组件属性的数据类型没有 `Parse` 方法，则会使用无参默认构造函数创建一个实例。在该构造函数中，需要使用有意义的数值初始化属性和字段，以便对象处于有效状态。XML 中属性和字段的配置是可选的。在这种情况下，必须通过构造函数正确初始化实例，以便即使没有指定属性和字段，它也能处于有效状态。在 C# 中，如果没有实现构造函数（如 `MyClass` 类），编译器会自动添加一个空的默认构造函数。

#### 类型说明符



通常，要配置的组件属性的数据类型是通过反射基于相应的仿真器组件类来确定的。然后，配置引擎会检查该属性类型是否具有`Parse`方法。如果不存在，则通过调用默认构造函数来创建一个对象。使用 XML 配置时，您还可以通过`type`属性更改属性类型。

这具体意味着，`Parse`方法会在新类型（由`type`属性指定）中搜索。指定的新类型不必可赋值给原始类型，但`Parse`方法返回的对象必须可赋值给该属性。

如果未找到`Parse`方法，则会创建新数据类型的一个实例并将其赋值给该属性，并且所指示的数据类型必须可赋值给原始属性类型。

如果某个属性是接口，则必须指定一个新的数据类型，因为无法在接口中搜索静态`Parse`方法，也无法创建接口的实例。如果属性类型没有`Parse`方法且被定义为抽象类，则同样必须指定一个可赋值的新数据类型，以便能够创建实例。

属性的新数据类型必须在 XML 文件的`Types`部分中定义（参见清单 12-15），这样配置引擎才能解析该类型。其适用规则与有效组件类型的规则相同。如果所需的数据类型位于`mscorlib.dll`或`Microsoft.SPOT.Emulator.dll`这两个程序集中，则可以省略`Types`部分中的声明，并在`type`属性中指定完全限定的类型名称（包括命名空间）。

**清单 12-15.** *使用类型说明符*

```xml
<?xml version="1.0" encoding="utf-8" ?>

<Emulator>

<Types>

<MyComp>ConfigurationSampleEmulator.MyComp, ConfigurationSampleEmulator</MyComp>

<SomeType1>ConfigurationSampleEmulator.SomeType1,

ConfigurationSampleEmulator</SomeType1>

<SomeType2>ConfigurationSampleEmulator.SomeType2,

ConfigurationSampleEmulator</Sometype2>

</Types>

<EmulatorComponents>

<MyComp id="MyComp">

**<B type="System.Boolean">true</B>**

<ComplexProp type="SomeType1">

**<B type="SomeType2">true</B>**

<I>5</I>

</ComplexProp>

</MyComp>

</EmulatorComponents>

</Emulator>
```

清单 12-16 展示了`type`属性的一个常见应用，而清单 12-17 则展示了使用直接类型指定的相同应用。

**清单 12-16.** *类型说明符的实际应用示例*

```xml
<?xml version="1.0" encoding="utf-8"?>

<Emulator>

<Types>

<MemoryManager>Microsoft.SPOT.Emulator.Memory.MemoryManager</MemoryManager>

**<RamManager>Microsoft.SPOT.Emulator.Memory.RamManager</RamManager>**

</Types>

<EmulatorComponents>

<MemoryManager>

**<RamManager type="RamManager">**

<Size format="HexNumber">2000000</Size>

</RamManager>

</MemoryManager>

</EmulatorComponents>

</Emulator>
```

清单 12-17 中的示例之所以有效，仅仅是因为`RamManager`类是`Microsoft.SPOT.Emulator.dll`程序集中的内置组件。如果您有自定义组件和类型位于其他程序集中，则必须使用第一个示例并指定程序集。

**清单 12-17.** *使用直接类型指定的类型说明符实际应用示例*

```xml
<?xml version="1.0" encoding="utf-8"?>

<Emulator>

<EmulatorComponents>

<MemoryManager>

**<RamManager type="Microsoft.SPOT.Emulator.Memory.RamManager">**

<Size format="HexNumber">2000000</Size>

</RamManager>

</MemoryManager>

</EmulatorComponents>

</Emulator>
```

`type`参数可用于仿真器组件和属性的属性。

**数组属性**



可以使用 XML 配置组件及其子属性的数组属性。对于每个元素，需要指定元素的数据类型。指定的类型必须可赋值给数组元素的类型。有效类型包括数组元素类型本身或其子类型。只要所有类型都可赋值给数组元素类型，就可以混合使用不同的类型。

清单 12-18 中的示例展示了如何使用 XML 填充整数数组；`System.Int32` 数据类型位于 `mscorlib.dll` 程序集中，因此可以直接指定，无需在 `Types` 节中声明。

**清单 12-18.** *使用 XML 填充整数数组*

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <MyComp>ConfigurationSampleEmulator.MyComp, ConfigurationSampleEmulator</MyComp>
  </Types>
  <EmulatorComponents>
    <MyComp id="MyComp">
      <IntegerArrayProp>
        <System.Int32>1</System.Int32>
        <System.Int32>2</System.Int32>
        <System.Int32>3</System.Int32>
        <System.Int32>4</System.Int32>
      </IntegerArrayProp>
    </MyComp>
  </EmulatorComponents>
</Emulator>
```

清单 12-19 中的示例演示了如何使用自定义数据类型作为数组元素。`SomeType1` 和 `SomeType2` 必须可赋值给数组元素的数据类型。该数组填充了两个不同类型的元素。

**清单 12-19.** *填充包含不同自定义元素类型的数组*

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Emulator>
  <Types>
    <MyComp>ConfigurationSampleEmulator.MyComp, ConfigurationSampleEmulator</MyComp>
    <SomeType1>ConfigurationSampleEmulator.SomeType1, ConfigurationSampleEmulator</SomeType1>
    <SomeType2>ConfigurationSampleEmulator.SomeType1, ConfigurationSampleEmulator</SomeType2>
  </Types>
  <EmulatorComponents>
    <MyComp id="MyComp">
      <ArrayProp>
        <SomeType1>data to parse</SomeType1>
        <SomeType2>
          <Prop>123</Prop>
        </SomeType2>
      </ArrayProp>
    </MyComp>
  </EmulatorComponents>
</Emulator>
```

内置的 `FlashManager` 模拟器组件拥有一个 `FlashSectors` 数组属性，该属性包含 `FlashSector` 项。`FlashSector` 类位于 `Microsoft.SPOT.Emulator.dll` 中。清单 12-20 展示了如何使用 `Types` 节填充此数组，而清单 12-21 则使用了直接类型指定。

**清单 12-20.** *使用 Types 节填充 FlashSectors 数组属性*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
  <Types>
    <MemoryManager>Microsoft.SPOT.Emulator.Memory.MemoryManager</MemoryManager>
    <FlashManager>Microsoft.SPOT.Emulator.Memory.FlashManager</FlashManager>
    <FlashSector>Microsoft.SPOT.Emulator.Memory.FlashSector</FlashSector>
  </Types>
  <EmulatorComponents>
    <MemoryManager>
      <FlashManager type="FlashManager">
        <FlashSectors>
          <FlashSector>
            <Length format="HexNumber">10000</Length>
            <Usage>Bootstrap</Usage>
            <Partition>Start</Partition>
            <Block>StartEnd</Block>
          </FlashSector>
          <FlashSector>
            <Length format="HexNumber">10000</Length>
            <Usage>Config</Usage>
            <Partition>None</Partition>
            <Block>StartEnd</Block>
          </FlashSector>
          <FlashSector>
            <Length format="HexNumber">10000</Length>
            <Usage>Code</Usage>
            <Partition>None</Partition>
            <Block>StartEnd</Block>
          </FlashSector>
          ...
        </FlashSectors>
      </FlashManager>
    </MemoryManager>
  </EmulatorComponents>
</Emulator>
```

**清单 12-21.** *使用直接类型指定填充 FlashSectors 数组属性*

```xml
<?xml version="1.0" encoding="utf-8"?>
<Emulator>
  <Types>
    <MemoryManager>Microsoft.SPOT.Emulator.Memory.MemoryManager</MemoryManager>
    <FlashManager>Microsoft.SPOT.Emulator.Memory.FlashManager</FlashManager>
  </Types>
  <EmulatorComponents>
    <MemoryManager>
      <FlashManager type="FlashManager">
        <FlashSectors>
          <Microsoft.SPOT.Emulator.Memory.FlashSector>
            <Length format="HexNumber">10000</Length>
```



```xml
<Usage>Bootstrap</Usage>

<Partition>Start</Partition>

<Block>StartEnd</Block>

`</Microsoft.SPOT.Emulator.Memory.FlashSector>`

`<Microsoft.SPOT.Emulator.Memory.FlashSector>`

<Length format="HexNumber">10000</Length>

<Usage>Config</Usage>

<Partition>None</Partition>

<Block>StartEnd</Block>

`</Microsoft.SPOT.Emulator.Memory.FlashSector>`

`<Microsoft.SPOT.Emulator.Memory.FlashSector>`

<Length format="HexNumber">10000</Length>

<Usage>Code</Usage>

<Partition>None</Partition>

<Block>StartEnd</Block>

`</Microsoft.SPOT.Emulator.Memory.FlashSector>`

…

`</FlashSectors>`

</FlashManager>

</MemoryManager>

</EmulatorComponents>

</Emulator>

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book 第 346 页 2008 年 3 月 25 日星期二 下午 3:47

**346**

第 12 章 ■ 硬件仿真

在前面的每个示例中，创建的数组元素数量与通过 XML 添加的元素数量完全一致。通过使用 `length` 参数，你可以指定数组的维度大小，并且通过 XML 添加的元素数量不能超过该指定值。如果待添加的元素少于 `length` 属性指定的数量，则数组末尾会用值为 `null` 的未初始化元素填充。

在清单 12-22 的配置文件中，创建了一个维度为十个元素的整数数组，但实际只会添加四个元素。

**清单 12-22.** *使用 length 参数预定义数组维度*

```xml
</Emulator>

<?xml version="1.0" encoding="utf-8" ?>

<Emulator>

<Types>

<MyComp>ConfigurationSampleEmulator.MyComp, ConfigurationSampleEmulator</MyComp>

</Types>

<EmulatorComponents>

<MyComp id="MyComp">

<IntegerArrayProp length="10">

<System.Int32>1</System.Int32>

<System.Int32>2</System.Int32>

<System.Int32>3</System.Int32>

<System.Int32>4</System.Int32>

</IntegerArrayProp>

</MyComp>

</EmulatorComponents>
```

**组件集合**

`Microsoft.SPOT.Emulator.EmulatorComponentCollection` 抽象类为仿真器组件集合提供了基类型。组件集合是其他仿真器组件的列表。该类继承自 `EmulatorComponent`，因此需要以与其他仿真器组件相同的方式进行注册。在派生其自定义子类时，你可以在构造函数中定义集合的元素类型。组件集合的一个示例是 `GpioCollection` 类，它负责持有并管理所有可用的 GPIO 端口。

组件集合的特殊之处在于，待添加的元素可以在配置文件的 `EmulatorComponents` 部分（最高层级）中作为仿真器组件进行注册和配置。在所有组件注册完成后，所有可赋值给集合元素类型的组件都会被自动收集并添加到该集合中。

清单 12-23 中类型为 `Microsoft.SPOT.Emulator.Gpio.GpioCollection` 的 `GpioPortCollection` 组件集合最终将包含三个指定的 `GpioPort` 组件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book 第 347 页 2008 年 3 月 25 日星期二 下午 3:47

第 12 章 ■ 硬件仿真

**347**

**清单 12-23.** *使用 GpioPortCollection 示例演示组件集合*

```xml
<?xml version="1.0" encoding="utf-8"?>

<Emulator>

<Types>

<GpioPort>Microsoft.SPOT.Emulator.Gpio.GpioPort</GpioPort>

<GpioPortCollection>Microsoft.SPOT.Emulator.Gpio.GpioCollection

</GpioPortCollection>

</Types>

<EmulatorComponents>

<GpioPortCollection>

<MaxPorts>128</MaxPorts>

</GpioPortCollection>

<GpioPort id="S4_PB9">

<Pin>41</Pin>

<ModesExpected>InputOutputPort</ModesExpected>

<ModesAllowed>InputOutputPort</ModesAllowed>

</GpioPort>

<GpioPort id="S6_PB17">

<Pin>49</Pin>

<ModesExpected>InputOutputPort</ModesExpected>

<ModesAllowed>InputOutputPort</ModesAllowed>

</GpioPort>

<GpioPort id="S7_PB16">

<Pin>48</Pin>

<ModesExpected>InputOutputPort</ModesExpected>

<ModesAllowed>InputOutputPort</ModesAllowed>

</GpioPort>

</EmulatorComponents>

</Emulator>
```



`EmulatorComponentCollection`抽象类如清单 12-24 所示。

**清单 12-24.** `Microsoft.SPOT.Emulator.EmulatorComponentCollection`抽象类

```
using System;
using System.ComponentModel;

namespace Microsoft.SPOT.Emulator
{
    public abstract class EmulatorComponentCollection : EmulatorComponent
    {
        protected EmulatorComponentCollection(Type collectionType);
        public Type CollectionType { get; }
        public event CollectionChangeEventHandler CollectionChanged;
        public override bool IsReplaceableBy(EmulatorComponent ec);
        public virtual void Register(EmulatorComponent ec);
        public virtual void Unregister(EmulatorComponent ec);
    }
}
```

在`ComponentCollection`的派生子类中，需要将集合中元素的类型传递给基类构造函数。元素通过`Register`方法添加到集合中，通过`Unregister`方法移除。您无需自行调用这两个方法或将组件注册到集合中，配置引擎会在所有组件配置完成后自动完成此操作。您可以通过订阅`CollectionChanged`事件处理程序来监听集合的更改。派生子类可以提供并实现特殊的访问方法和索引器，这些方法将在后续章节中详细解释各个类时进行说明。

在这些关于配置文件的章节中，您已经了解到 XML 配置文件提供了灵活多样的方式来描述系统的硬件组件。在每种情况下，配置文件都比使用代码进行程序化配置更优。本章描述的一些配置功能非常高级，对于简单的模拟器可能不需要全部使用。然而，深入理解配置引擎及其功能将对下一章非常有帮助，届时您将学习如何配置现有组件并为各种硬件模块编写自定义模拟器组件。

## 关于模拟器的更多内容

在以下章节中，您将了解更多关于模拟器及其工作原理的内容。

### 模拟器类的成员

`Emulator`类（见清单 12-25）如前所述，继承自`EmulatorComponent`类。在下一节中，您将了解模拟器启动时其方法的调用顺序。

**清单 12-25.** `Microsoft.SPOT.Emulator.Emulator`类

```
using Microsoft.SPOT.Emulator.Battery;
using Microsoft.SPOT.Emulator.Gpio;
using Microsoft.SPOT.Emulator.I2c;
using Microsoft.SPOT.Emulator.Lcd;
using Microsoft.SPOT.Emulator.Memory;
using Microsoft.SPOT.Emulator.Serial;
using Microsoft.SPOT.Emulator.Spi;
using Microsoft.SPOT.Emulator.Time;
using System;
using System.Threading;
using System.Xml;

namespace Microsoft.SPOT.Emulator
{
    public class Emulator : EmulatorComponent, IDisposable
    {
        public Emulator();

        //components
        public BatteryCell Battery { get; }
        public GpioCollection GpioPorts { get; }
        public I2cBus I2cBus { get; }
        public LcdDisplay LcdDisplay { get; }
        public MemoryManager MemoryManager { get; }
        public SerialPortCollection SerialPorts { get; }
        public SpiBus SpiBus { get; }
        public TimingServices TimingServices { get; }

        //component management methods
        protected virtual void LoadDefaultComponents();
        public void RegisterComponent(EmulatorComponent component);
        public void RegisterComponent(EmulatorComponent component, EmulatorComponent linkedBy);
        public void UnregisterComponent(EmulatorComponent component);
        public EmulatorComponent FindComponentById(string componentId);

        //inherited from emulator component
        public override void Configure(XmlReader reader);
    }
}
```


```csharp
public override void SetupComponent();
public override void InitializeComponent();
public override void UninitializeComponent();

// 仿真器控制
public void LoadAssembly(string asm);
public virtual void Run();
public void Start();
public virtual void Start(string[] args);
public void Stop();
public ConfigurationEngine ConfigurationEngine { get; }
public bool IsShuttingDown { get; }
public Emulator.EmulatorState State { get; }
public ManualResetEvent ShutdownHandle { get; }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-X.book 第 350 页 2008 年 3 月 25 日星期二 下午 3:47

**350**

第 12 章 ■ 硬件仿真

```csharp
public enum EmulatorState
{
    Configuration = 0,
    Setup = 1,
    Initialize = 2,
    Running = 3,
    ShutDown = 4,
    Uninitialize = 5,
}
```

#### 仿真器启动过程

当仿真器启动时，会执行以下操作：

- **配置仿真器状态**：执行仿真器的 `LoadDefaultComponents` 虚拟方法，以创建基本的默认组件。通过配置文件，您可以配置、删除或替换这些组件，并且 `Emulator` 类拥有访问这些默认组件的属性。读取 XML 仿真器配置文件，并创建、配置和注册其中描述的仿真器组件。调用仿真器和组件的 `Configure` 虚拟方法。

- **设置仿真器状态**：现在系统的所有组件都已正确配置。调用仿真器和组件的 `SetupComponent` 虚拟方法。通过重写组件的 `SetupComponent` 方法，您可以注册它们关联的子组件。例如，此时 `MemoryManager` 组件会从其 `RamManager` 和 `FlashManager` 属性中注册其 `RamManager` 和 `FlashManager` 组件。由于组件现在才被注册，您可以根据配置文件用自定义实现替换这些属性值。此外，在此阶段，仿真器组件会被排序到相应的组件集合中。例如，`GpioPort` 会被排序到 `GpioPortCollection` 中。

- **初始化仿真器状态**：在所有组件正确设置后，调用仿真器及其所有组件的 `InitializeComponent` 虚拟方法。在这里，您可以在仿真器运行前进行一些最后的初始化。同时，所有通过命令行传入的 .NET Micro Framework 程序集现在也会被加载。

- **运行仿真器状态**：仿真器正在运行。

#### 链接组件

通过代码进行编程式注册是通过两个 `Register` 方法重载之一完成的。仅带一个参数（要注册的组件）的方法由配置引擎使用。除了要注册的组件外，第二个重载还期望将该组件的父组件作为参数。组件可以拥有子组件，子组件需要由父组件创建和注册。注册后，子组件会链接到其父组件。当使用 `UnregisterComponent` 方法移除一个组件时，其所有链接的子组件也会被自动移除。

例如，.NET Micro Framework SDK 提供的默认 `MemoryManager` 组件拥有 `RamManager` 和 `FlashManager` 组件。这两个子组件都是由 `MemoryManager` 通过编程方式创建的。当 `MemoryManager` 被移除时，这两个子组件也会被一并移除。这一点很重要，例如，当您用自定义的内存管理器替换默认管理器时，它可以确保没有不需要的僵尸组件保持活动状态。

#### 寻址已注册的组件

已注册的仿真器组件可以通过仿真器的 `FindComponentById` 方法进行寻址。

```csharp
GpioPort gpioDown = this.emulator.FindComponentyById("Pin_Down") as GpioPort;
```

如果指定的组件不存在，该方法返回 `null`。

如果仿真器使用并依赖于某些通过配置文件添加的组件，您应尽快检查这些组件是否存在。一个合适的检查位置是在仿真器的 `InitializeComponent` 方法中。

```csharp
public override void InitializeComponent()
{
    base.InitializeComponent();

    if (FindComponentById("Pin_Down") == null)
        throw new Exception("仿真器需要组件 'Pin_Down'。");

    // 在单独的线程中启动 UI。
    Thread uiThread = new Thread(StartForm);
    uiThread.Start();
}
```

通过以下代码片段，您不仅可以验证组件是否存在，还可以验证其类型——不仅检查 ID 为 `Pin_Down` 的组件是否存在，还检查它是否为 `GpioPort` 组件：

```csharp
if (FindComponentById("Pin_Down") as GpioPort == null)
    throw new Exception("仿真器需要组件 'Pin_Down'。");
```

#### 调试仿真器

如果您编写自己的仿真器，它当然不会从一开始就毫无错误。有些错误只能通过调试器来发现和修复。为此，您必须启动一个调试器，并在仿真器上运行一个 .NET Micro Framework 应用程序。本节将讨论调试仿真器的两种方法。

要调试仿真器，您需要使用 Visual Studio 打开将从 .NET Micro Framework 应用程序执行的项目。在项目属性中，选择您要调试的仿真器作为应用程序的仿真器（见图 12-5）。仿真器必须已经构建并注册，您才能选择它。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 105](img/index-376_1.png)
![Image 106](img/index-376_2.png)

Kuhner_973-X.book 第 352 页 2008 年 3 月 25 日星期二 下午 3:47

**352**

第 12 章 ■ 硬件仿真

**图 12-5.** *选择要在其上运行应用程序的仿真器*

接下来，在仿真器上运行您的应用程序。这一步是必要的，因为此时，如图 12-6 所示，启动仿真器和运行应用程序所需的命令会出现在 Visual Studio 的输出窗口中。现在，选择 `/waitfordebugger` 之后的所有文本（但不包括最后的单引号），并将其复制到剪贴板。

**图 12-6.** *在仿真器上构建和调试应用程序时输出窗口中的文本*

作为参考，以下是您复制到剪贴板的文本：

```
使用命令行启动仿真器： ➥
'C:\Projects\MFEmulator\MFEmulator\bin\Debug\MFEmulator.exe "/waitfordebugger" ➥
"/load:C:\Projects\MFConsoleApplication\ ➥
MFConsoleApplication\bin\Debug\MFConsoleApplication.pe" ➥
"/load:C:\Program Files\Microsoft .NET Micro Framework\v2.0.3036\Assemblies\ ➥
Microsoft.SPOT.Native.pe" ➥
"/load:C:\Program Files\Microsoft .NET Micro Framework\v2.0.3036\Assemblies\ ➥
mscorlib.pe"'
```

现在，您需要切换到包含仿真器项目的 Visual Studio，并在项目属性的“调试”页面上，将复制的文本粘贴到“命令行参数”字段中（见图 12-7）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 107](img/index-377_1.png)
![Image 108](img/index-377_2.png)

Kuhner_973-X.book 第 353 页 2008 年 3 月 25 日星期二 下午 3:47

第 12 章 ■ 硬件仿真

**353**

**图 12-7.** *粘贴用于调试仿真器的命令行参数*

当启动仿真器的调试版本时，仿真器也会以调试模式启动，并且所需的 .NET Micro Framework 应用程序会在其上运行。


