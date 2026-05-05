# 排版后的内容

尽管 DPWS 堆栈的实现已包含在 .NET Micro Framework 2.5 SDK 版本中，但它仍处于测试版阶段。因此，后续的 SDK 版本可能会带来一些细微的破坏性变更。DPWS 库在 .NET Micro Framework SDK 中默认不会安装。安装 SDK 时，你需要选择 `Install All`（全部安装）选项，或者选择 `Custom Installation`（自定义安装）选项并勾选 `DPWS`。

> **注意** 我建议你阅读 .NET Micro Framework SDK 安装目录中的发行说明（`Micro Framework Release Notes.txt`）。该文档描述了几个与网络相关的问题及其解决方案。

### Sockets

编写访问网络的应用程序原本是一件复杂的事情，但有了 .NET Framework，情况就不同了。.NET Framework 提供了多个类，极大地简化了复杂的网络编程。这些类位于 `System.dll` 程序集的 `System.Net` 和 `System.Net.Sockets` 命名空间中。

网络编程中最重要的类是 `System.Net.Sockets.Socket`。`Socket` 类抽象并实现了 Socket API 和/或 Berkeley socket 接口标准。Socket API 是在 20 世纪 80 年代初，由加州大学伯克利分校为伯克利软件发行版（BSD）UNIX 开发的。

套接字是连接的一个端点。通过套接字，你可以在客户端和服务器端从网络读取数据以及向网络发送数据。要通过套接字发送或接收数据，你需要知道另一个通信伙伴（端点）的 IP 地址以及一个双方约定的端口号，该端口号可能因应用程序用途而异。因此，客户端应用程序必须知道服务器的 IP 地址，并在特定端口上与服务器建立连接。服务器则在约定的一个或多个端口上监听，并接受来自一个或多个客户端的传入连接。

#### Socket 类

自然地，.NET Micro Framework 中的 `Socket` 类（参见清单 6-1）并未提供完整 .NET Framework 的全部功能；例如，用于异步数据交换的方法就被省略了。不过，它仍然拥有相当数量的成员。

**清单 6-1.** *`System.Net.Sockets.Socket` 类*

```
namespace System.Net.Sockets
{
    public class Socket : IDisposable
    {
        public Socket(AddressFamily addressFamily, SocketType socketType,
            ProtocolType protocolType);
        public int Available { get; }
        public EndPoint LocalEndPoint { get; }
        public EndPoint RemoteEndPoint { get; }
        public Socket Accept();
        public void Bind(EndPoint localEP);
        public void Close();
        public void Connect(EndPoint remoteEP);
        protected virtual void Dispose(bool disposing);
        public object GetSocketOption(SocketOptionLevel optionLevel,
            SocketOptionName optionName);
        public void GetSocketOption(SocketOptionLevel optionLevel,
            SocketOptionName optionName,
            byte[] val);
        public void Listen(int backlog);
        public bool Poll(int microSeconds, SelectMode mode);
        public int Receive(byte[] buffer);
        public int Receive(byte[] buffer, SocketFlags socketFlags);
        public int Receive(byte[] buffer, int size, SocketFlags socketFlags);
        public int Receive(byte[] buffer, int offset, int size,
            SocketFlags socketFlags);
        public int ReceiveFrom(byte[] buffer, ref EndPoint remoteEP);
        public int ReceiveFrom(byte[] buffer, SocketFlags socketFlags,
            ref EndPoint remoteEP);
        public int ReceiveFrom(byte[] buffer, int size, SocketFlags socketFlags,
            ref EndPoint remoteEP);
        public int ReceiveFrom(byte[] buffer, int offset, int size,
            SocketFlags socketFlags, ref EndPoint remoteEP);
        public int Send(byte[] buffer);
        public int Send(byte[] buffer, SocketFlags socketFlags);
        public int Send(byte[] buffer, int size, SocketFlags socketFlags);
    }
}
```


```csharp
public int Send(byte[] buffer, int offset, int size,
    SocketFlags socketFlags);

public int SendTo(byte[] buffer, EndPoint remoteEP);

public int SendTo(byte[] buffer, SocketFlags socketFlags,
    EndPoint remoteEP);

public int SendTo(byte[] buffer, int size, SocketFlags socketFlags,
    EndPoint remoteEP);

public int SendTo(byte[] buffer, int offset, int size,
    SocketFlags socketFlags, EndPoint remoteEP);

public void SetSocketOption(SocketOptionLevel optionLevel,
    SocketOptionName optionName, bool optionValue);

public void SetSocketOption(SocketOptionLevel optionLevel,
    SocketOptionName optionName,
    byte[] optionValue);

public void SetSocketOption(SocketOptionLevel optionLevel,
    SocketOptionName optionName, int optionValue);
```

要实例化一个套接字，你需要向构造函数传递三个参数。

第一个参数是 `addressFamily`，它属于 `AddressFamily` 类型，用于描述地址解析方案。用于互联网或局域网的套接字应用程序需要使用 `InterNetwork`。

`AddressFamily.InterNetwork` 值表示当套接字连接到端点时，期望使用 IP 版本 4 地址。当前版本的 .NET Micro Framework 不支持 IP 版本 6 地址。

`socketType` 参数属于 `SocketType` 类型，用于指示套接字的类型。最常见的套接字类型可能是 `Stream`，它支持基于连接的可靠双向数据流。另一个可选值是 `Dgram`，用于无连接的数据传输，这种方式不可靠但速度更快。

`protocolType` 参数指定套接字通信时将使用的底层协议。可选值为 `Tcp` 和 `Udp`；你将在后续章节中了解更多相关信息。

如果不再需要某个套接字，应调用其 `Close` 方法，或将套接字访问包含在 `using` 语句中以释放资源。

> **注意：** 要在 .NET Micro Framework 应用程序中使用 `Socket` 类，你需要在项目中添加对 `System.dll` 和 `Microsoft.SPOT.Net.dll` 程序集的引用。

#### TCP

当你需要一种可靠的、基于连接的双向通信，确保数据包按正确顺序接收，且不会丢失或重复传输时，TCP/IP 连接是合适的选择。你可以通过以下代码创建 TCP/IP 套接字：

```csharp
Socket socket = new Socket(AddressFamily.InterNetwork,
    SocketType.Stream,
    ProtocolType.Tcp);
```

##### 作为客户端连接到服务器

创建套接字对象后，你可以通过套接字的 `Connect` 方法发起与（远程）服务器的连接。此时，你的 .NET Micro Framework 应用程序即为客户端应用程序。连接建立过程是同步进行的，因此你的客户端应用程序将被阻塞，直到连接可用。

```csharp
public void Connect(EndPoint remoteEP);
```

请注意 `Connect` 方法签名中 `remoteEP` 参数的类型为抽象类型 `System.Net.EndPoint`。对于 IP 连接，你需要将 `System.Net.IPEndPoint` 类的实例传递给 `Connect` 方法。`IPEndPoint` 包含 IP 地址和通信端口，它派生自 `EndPoint`。

你可以通过以下两个构造函数之一创建 `IPEndPoint` 对象：

```csharp
public IPEndPoint(long address, int port)
public IPEndPoint(IPAddress address, int port)
```

##### 地址寻址

IP 版本 4 地址编码为 4 字节整数值，但通常以更易读的点分十进制表示法显示，例如 `192.168.101.100`。在创建 `IPEndPoint` 和 `IPAddress` 类的实例时，你需要将地址指定为 `long` 类型的编码值。

你不能直接使用 `IPAddress` 的 `Parse` 方法从字符串解析 IP 地址，因为


你可以使用完整的 .NET Framework；.NET Micro Framework 并未为 `IPAddress` 提供 `Parse` 方法。你可以通过 `System.Net.Dns` 类间接进行解析，但首先，请看下面的代码片段，它演示了如何将点分十进制 IP 地址转换为 `long` 类型的 IP 地址。

```csharp
public static long DottedDecimalToIp(byte a1, byte a2, byte a3, byte a4)
{
    return (long)((ulong)a4 << 24 | (ulong)a3 << 16 | (ulong)a2 << 8 | (ulong)a1);
}
```

使用上述代码片段，你可以轻松地使用易读的十进制表示法创建端点：`IPEndPoint ep = new IPEndPoint(DottedDecimalToIp(192, 168, 101, 100), 80);` 如我所说，有一种方法可以通过 `System.Net.Dns` 类来转换 IP 地址，该类允许你使用互联网域名系统（DNS）。`Dns` 类负责解析服务器名称。服务器地址可以指定为十进制表示法，也可以指定为像 `www.microsoft.com` 这样的服务器名称。`GetHostEntry` 方法返回在 DNS 数据库中找到的条目集合。如果你传入一个十进制表示法的特定地址，你总会得到一个 `IPAddress` 对象形式的条目：

```csharp
IPHostEntry entry = Dns.GetHostEntry("192.168.101.100");
IPAddress ipAddr = entry.AddressList[0];
IPEndPoint ep = new IPEndPoint(ipAddr, 80);
```

向 `GetHostEntry` 方法传入空字符串（`""`）将返回设备的本地 IP 地址。

`IPAddress` 类拥有两个预定义的静态地址属性：`IPAddress.Loopback` 和 `IPAddress.Any`。`IPAddress.Loopback` 描述地址 `127.0.0.1`，当客户端和服务器位于同一台 PC 或设备上时使用。`IPAddress.Any` 是 `0.0.0.0`，对客户端应用程序没有意义；我们将在后面结合服务器应用程序详细讨论该参数。

例如，要连接到地址为 `192.168.101.100`、端口为 `80` 的服务器，你需要以下代码：

```csharp
Socket clientSocket = new Socket(Addressfamily.InterNetwork,
                                SocketType.Stream,
                                ProtocolType.Tcp);
IPEndPoint serverEndPoint = new IPEndPoint(DottedDecimalToIp(192, 168, 101, 100), 80); // 端口号
clientSocket.Connect(serverEndPoint);
```

当连接可用时，你可以通过 `RemoteEndPoint` 和 `LocalEndPoint` 属性获取套接字的两个端点。将这些端点转换为 `IPEndPoint` 对象后，可以通过 `Address` 属性获取 IP 地址。

你可以使用 `GetAddressBytes` 方法确定 IP 地址的各个字节，该方法返回一个字节数组。对于 IP 版本 4，`GetAddressBytes` 返回一个包含 4 个字节的字节数组。

此外，`ToString` 方法提供一个以点分十进制表示法显示 IP 地址的字符串。

```csharp
IPEndPoint remoteIPEndPoint = (IPEndPoint)communicationSocket.RemoteEndPoint;
byte[] addressBytes = remoteIPEndPoint.Address.GetAddressBytes();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

Kuhner_973-XC06.fm Page 122 Wednesday, March 26, 2008 12:42 PM

**122**

第 6 章 ■ 网络编程

##### 使用套接字传输数据

一旦建立连接，你可以通过套接字的 `Send` 方法同步发送数据：`clientSocket.Send(Encoding.UTF8.GetBytes("Hello World!"));`

你也可以使用 `Receive` 方法接收数据。`Receive` 方法读取的最大字节数受指定缓冲区容量的限制。该方法返回实际读取的字节数：

```csharp
byte[] inBuffer = new byte[100];
int count = clientSocket.Receive(inBuffer);
char[] chars = Encoding.UTF8.GetChars(inBuffer);
string str = new string(chars, 0, count);
Debug.Print(str);
```

你可以轮询套接字以测试是否已接收到数据。第一个轮询参数指定你希望应用程序等待响应的时间，单位为微秒。将其设置为 `-1` 或 `System.Threading.Timeout.Infinite` 可以让应用程序无限期等待：

```csharp
if (communicationSocket.Poll(-1, // 超时时间，单位为微秒（-1 表示无限等待）
                             SelectMode.SelectRead))
{
    //...在此处读取数据
}
```



使用 `Socket` 类的 `Available` 属性，你可以在接收数据前确定可读取的字节数，从而在读取数据前分配一个能容纳所有可用字节的缓冲区。

#### 使用服务器接受客户端连接

现在，你将学习 .NET Micro Framework 应用程序如何充当服务器并接受来自客户端的连接。创建套接字实例与设置客户端类似。

创建完成后，你需要告知套接字应接受来自哪些客户端的连接。

因此，你必须调用套接字的 `Bind` 方法，并传入一个 `IPEndPoint` 对象。`EndPoint` 描述了可以接受哪些客户端地址，以及服务器套接字应在哪个端口上监听客户端。服务器可以监听特定地址的客户端，也可以监听任意客户端。要让服务器接受任意客户端，你需要将 `IPAddress.Any` 指定为 IP 地址。若只接受来自本地 PC 或与服务器同一设备的连接，则需要使用 `IPAddress.Loopback`，并指定服务器应监听的特定端口。

通过 `Listen` 方法，你可以将服务器套接字设置为监听模式。此方法不会阻塞。之后，你需要调用 `Accept` 方法，该方法会阻塞程序执行，直到有客户端连接，然后返回一个仅用于与指定客户端通信的套接字对象。`Accept` 方法可以被多次调用，你必须为每个客户端调用一次，以获取一个能够进行通信的客户端套接字实例。`Listen` 方法需要一个额外的参数 `backLog`。`backLog` 值表示应缓冲的最大连接请求数。假设你将 backlog 设置为 1，并且在服务器调用 `Listen` 方法之后、调用 `Accept` 方法之前，有两个或更多客户端想要连接，那么只有第一个客户端请求会被缓冲，所有后续请求都会被立即拒绝。然而，如果在第一个客户端被接受并连接后，有额外的客户端请求到来，则该请求可以通过第二次调用 `Accept` 方法被接受。

```
Socket listeningSocket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);

EndPoint endPoint = new IPEndPoint(IPAddress.Any, 80);

listeningSocket.Bind(endPoint);

listeningSocket.Listen(1);

Socket communicationSocket = listeningSocket.Accept();
```

连接建立后，你可以像在客户端那样，使用 `Socket` 类的 `Send` 和 `Receive` 方法通过通信套接字传输数据。

#### TCP/IP 客户端与服务器示例

清单 6-2 展示了一个适用于 .NET Micro Framework 的 TCP/IP 客户端，清单 6-3 展示了一个服务器实现。连接建立后，客户端会向服务器发送一条消息。

服务器会等待直到有响应可用，然后读取该响应。

**清单 6-2.** *一个 TCP/IP 客户端*

```
using System;
using Microsoft.SPOT;
using System.Net;
using System.Net.Sockets;
using System.Text;
using System.Threading;

namespace SocketTcpClientSample
{
    public class Program
    {
        private const string dottedServerIPAddress = "127.0.0.1";
        private const int port = 2000;

        public static void Main()
        {
            using (Socket clientSocket = new Socket(AddressFamily.InterNetwork,
                                                    SocketType.Stream,
                                                    ProtocolType.Tcp))
            {
                // 寻址
                IPHostEntry entry = Dns.GetHostEntry(dottedServerIPAddress);
                IPAddress ipAddress = entry.AddressList[0];
                IPEndPoint serverEndPoint = new IPEndPoint(ipAddress, port);

                // 连接
                Debug.Print("正在连接到服务器 " + serverEndPoint + "。");
                clientSocket.Connect(serverEndPoint);
                Debug.Print("已连接到服务器。");

                // 发送
            }
        }
    }
}
```



`byte[] messageBytes = Encoding.UTF8.GetBytes("Hello World!");`

`clientSocket.Send(messageBytes);`

`}`// 此处将关闭套接字

`}`

`}`

`}`

**列表 6-3.** *一个 TCP/IP 服务器*

```
using System;
using System.Net.Sockets;
using System.Net;
using System.Text;
using Microsoft.SPOT;

namespace SocketTcpServerSample
{
    public class Program
    {
        private const int port = 2000;
        public static void Main()
        {
            using (Socket listeningSocket = new Socket(AddressFamily.InterNetwork,
                SocketType.Stream,
                ProtocolType.Tcp))
            {
                listeningSocket.Bind(new IPEndPoint(IPAddress.Any, port));
                Debug.Print("正在监听客户端...");
                listeningSocket.Listen(1);
                using (Socket communicationSocket = listeningSocket.Accept())
                {
                    Debug.Print("已连接到客户端。");
                    //无限等待以获取响应
                    if (communicationSocket.Poll(-1, //超时时间（微秒）
                        SelectMode.SelectRead))
                    {
                        byte[] inBuffer = new byte[communicationSocket.Available];
                        int count = communicationSocket.Receive(inBuffer);
                        string message =
                            new string(Encoding.UTF8.GetChars(inBuffer));
                        Debug.Print("收到 '" + message + "'。");
                    }
                }
            }
        }
    }
}
```

列表 6-2 和 6-3 中展示的客户端和服务器代码并非 .NET Micro Framework 所特有。你可以使用它们为完整的 .NET Framework 或 .NET Compact Framework 编写客户端或服务器，不过在这些框架中，你还可以使用静态的 `IPAddress.Parse` 方法，从以点分十进制表示 IP 地址的字符串中获取 IP 地址对象。

> **注意：** 你可以在本章目录的 `Sockets` 子目录中找到 TCP/IP 服务器和客户端的示例项目。

在 .NET Micro Framework SDK 中，`SocketServer` 示例项目实现了一个简单的 .NET Micro Framework Web 服务器。该服务器能够接收来自客户端 Internet 浏览器的 HTTP 请求，进行响应，并发送相应的网站内容。

.NET Micro Framework SDK 还提供了一个网络客户端的示例项目（`SocketClient`）。该客户端应用程序通过发送 HTTP 请求来请求 `www.msn.com` 的网页。

为了请求一个网站，你需要连接到托管该网站的服务器（端口 80），并发送一个针对所需页面的 HTTP 请求，该请求可能如下所示：`"GET / HTTP/1.1\r\nHost: www.apress.com\r\nConnection: Close\r\n\r\n"`。

#### UDP

UDP 是一种无连接协议，它比 TCP 更轻量、速度更快，但容易出错，因为数据可能在传输过程中丢失或重复到达。UDP 用于流媒体服务，例如 IP 语音（VoIP），在这些场景中实时性至关重要，而丢包只会影响音质。

使用 UDP 的另一个优势是能够在网络上广播或多播数据。用于解析 Internet 地址的 DNS 服务以及 Web 服务设备配置文件（Device Profile for Web Services）的发现服务都利用了 UDP 的广播特性。

使用 UDP 时，客户端无需连接到服务器。无连接传输通过 `SendTo` 和 `ReceiveFrom` 方法进行。`ReceiveFrom` 返回一个填充了实际发送方信息的终结点对象。列表 6-4 展示了一个 UDP 客户端，列表 6-5 展示了一个 UDP 服务器。它们演示了无连接端到端传输的用法，但未使用广播功能。

如果你想发送一条理论上所有网络节点都能收到的广播消息，可以使用 IP 地址 `255.255.255.255`。与完整的 .NET Framework 不同，这里没有预定义的广播地址（如 `Any` 或 `Loopback`）。你也可以使用 `new IPAddress(0xFFFFFFFF);` 创建一个广播 IP 地址对象。

**列表 6-4.** *一个 UDP 客户端*

```
using System;
using Microsoft.SPOT;
using System.Net;
using System.Net.Sockets;
using System.Text;
```



### 代码示例与网络配置

#### UDP 客户端示例

```csharp
using System.Threading;

namespace SocketUdpClientSample
{
    public class Program
    {
        private const string dottedServerIPAddress = "127.0.0.1";
        //use 255.255.255.255 for a broadcast
        private const int port = 2000;

        public static void Main()
        {
            using (Socket clientSocket = new Socket(AddressFamily.InterNetwork,
                SocketType.Dgram,
                ProtocolType.Udp))
            {
                // Addressing
                IPHostEntry entry = Dns.GetHostEntry(dottedServerIPAddress);
                IPAddress ipAddress = entry.AddressList[0];
                IPEndPoint serverEndPoint = new IPEndPoint(ipAddress, port);

                // Sending
                byte[] messageBytes = Encoding.UTF8.GetBytes("Hello World!");
                clientSocket.SendTo(messageBytes, serverEndPoint);
            }// the socket will be closed here
        }
    }
}
```

**清单 6-5.** *一个 UDP 服务器*

```csharp
using System;
using System.Net.Sockets;
using System.Net;
using System.Text;
using Microsoft.SPOT;

namespace SocketUdpServerSample
{
    public class Program
    {
        private const int port = 2000;

        public static void Main()
        {
            using (Socket serverSocket = new Socket(AddressFamily.InterNetwork,
                SocketType.Dgram,
                ProtocolType.Udp))
            {
                EndPoint remoteEndPoint = new IPEndPoint(IPAddress.Any, port);
                serverSocket.Bind(remoteEndPoint);

                if (serverSocket.Poll(-1, //timeout in microseconds
                    SelectMode.SelectRead))
                {
                    byte[] inBuffer = new byte[serverSocket.Available];
                    int count = serverSocket.ReceiveFrom(inBuffer,
                        ref remoteEndPoint);
                    string message = new string(Encoding.UTF8.GetChars(inBuffer));
                    Debug.Print("Received '" + message + "'.");
                }
            }
        }
    }
}
```

> **注意：** 你可以在本章目录下的 `Sockets` 子目录中找到 UDP 服务器和客户端的示例项目。

#### 网络配置

本节将教你如何获取设备网络能力的信息，以及如何以编程方式配置设备。

### `NetworkInterface` 类

`Microsoft.SPOT.dll` 程序集在 `Microsoft.SPOT.NetworkInformation` 命名空间中提供了 `NetworkInterface` 类（见清单 6-6）。该类提供了关于设备网络能力的信息。

**清单 6-6.** *`Microsoft.SPOT.Net.NetworkInformation.NetworkInterface` 类*

```csharp
using System;

namespace Microsoft.SPOT.Net.NetworkInformation
{
    public class NetworkInterface
    {
        public string[] DnsAddresses { get; }
        public string GatewayAddress { get; }
        public string IPAddress { get; }
        public bool IsDhcpEnabled { get; }
        public bool IsDynamicDnsEnabled { get; }
        public NetworkInterfaceType NetworkInterfaceType { get; }
        public byte[] PhysicalAddress { get; set; }
        public string SubnetMask { get; }

        public void EnableDhcp();
        public void EnableDynamicDns();
        public void EnableStaticDns(string[] dnsAddresses);
        public void EnableStaticIP(string ipAddress,
            string subnetMask,
            string gatewayAddress);
        public static NetworkInterface[] GetAllNetworkInterfaces();
        public void ReleaseDhcpLease();
        public void RenewDhcpLease();
    }
}
```

静态方法 `GetAllNetworkInterfaces` 返回一个包含所有可用网络适配器的数组。

##### MAC 地址

媒体访问控制（MAC）地址是网络适配器在其网络上的全局唯一标识符。你可以通过 `NetworkInterface` 实例的 `PhysicalAddress` 属性获取它。虽然可以更改物理地址，但你应该使用默认提供的唯一标识符，并且应确保网络上的所有设备都具有唯一的标识符。

##### 子网掩码

子网是整个地址空间的一部分。子网掩码用于指示设备属于哪个子网。常见的子网掩码是 `255.255.255.0`，它表示 IP 地址的最后一个字节包含主机信息。你可以通过只读属性 `SubnetMask` 以字符串形式获取实际的子网掩码。你也可以使用 `EnableStaticIP` 方法显式设置子网掩码。



## 第 6 章：网络

##### 网关地址

当你向本地子网之外的端点发送 IP 数据包时，该数据包必须经过网关（通常是路由器）。你可以在`EnableStaticIP`调用中显式设置网关地址，或者让 DHCP（动态主机配置协议）服务自动配置它，下一节将对此进行说明。

##### DHCP

你无需显式设置 IP 地址、网关地址和子网掩码。如果你的本地网络提供了可访问的 DHCP 服务，你可以让 DHCP 服务自动配置这些参数。`EnableDhcp`方法用于启用 DHCP 服务，这是默认设置。

或者，调用`EnableStaticIP`将停用 DHCP 的使用。

动态 IP 地址是临时分配的。你可以使用`ReleaseDhcpLease`释放动态 IP 地址，或使用`RenewDhcpLease`续租它。`IsDhcpEnabled`属性指示当前是否启用了 DHCP。

##### DNS

DNS 能够将诸如`www.apress.com`之类的服务器名称转换为真实的 IP 地址，并且它可以像在完整版.NET Framework 中一样，通过静态的`System.Net.Dns`类在.NET Micro Framework 中使用。

动态 DNS 默认启用，它会尝试自动发现 DNS 服务器。你可以通过检查只读属性`IsDynamicDnsEnabled`来验证动态 DNS 是否已启用。你也可以使用`EnableStaticDns`方法在你的网络上显式指定一个 DNS 服务器 IP 地址列表。

> **注意** `NetworkInterface`类的`EnableDynamicDNS`方法在当前版本（2.5）的.NET Micro Framework TCP/IP 协议栈中尚未实现，如果从托管应用程序调用该方法，将会引发异常。动态 DNS 地址分配是通过在将静态 DNS 地址设置为`0.0.0.0`后启用 DHCP 来完成的。有关此问题以及与 DNS 和 DHCP 相关的其他问题的详细说明和解决方案，请参阅.NET Micro Framework 发行说明文件。

### 深入了解套接字

如果你想了解更多关于使用套接字管理客户端和服务器连接的信息，请查阅以下资源：

- *TCP/IP Sockets in C#*，作者：David Makofske、Michael J. Donahoo 和 Kenneth L. Calvert（Morgan Kaufmann Publishers，2004 年）
- *Professional .NET Network Programming*，作者：Andrew Krowczyk、Vinod Kumar 和 Nauman Laghari（Wrox Press，2002 年）
- *Network Programming in .NET*，作者：Fiach Reid（Digital Press，2004 年）

### 设备 Web 服务

设备 Web 服务配置文件（DPWS）最初由微软于 2004 年 5 月发布。它实现了 Web 服务规范的一个子集，但增加了一种机制，使客户端能够轻松发现设备。一旦发现设备，客户端就可以检索该设备上托管的服务描述并使用这些服务。Microsoft Windows Vista 通过一个名为 Microsoft Web Services on Devices API（WSDAPI）的协议栈原生集成了 DPWS，以便使用设备上的服务或向其他设备提供服务。

DPWS 专注于支持以太网（支持 LAN 或 WLAN）、资源受限的设备，其意图与通用即插即用（UPnP）类似。你可以将 DPWS 视为一种用于以太网的 USB，但它完全符合 Web 服务规范。它建立在核心 Web 服务标准之上，但是一种轻量级协议，支持动态发现、单向和双向控制消息传递以及事件通知。DPWS 不定义特定的应用程序消息；这些留给设备制造商自行定义。

设备是连接到网络的单元，可能包含零个或多个服务。一个设备可以为其他网络节点提供服务，和/或使用其他设备的服务。例如打印机、扫描仪、投影仪、相机和视频系统。

DPWS 使你能够通过 WLAN 在投影仪上展示演示文稿，而无需处理线缆。你也可以设想家中那些可以从自动化中受益的设备。你下一代冰箱的温度水平可以通过遥控器、PDA、手机或个人电脑来控制。或者，洗衣机可以将其进度信息发送到你的手机上。有许多应用场景，这项技术提供了许多我们目前可能尚未想到的可能性。.NET Micro Framework 使资源受限的小型设备也能使用设备 Web 服务配置文件。

已有一些设备可以相互通信，但它们的通信方法是专有的。DPWS 定义了一个标准，使得不同硬件供应商的设备可以连接起来。一些现有的标准，如 Java 智能网络基础设施（JINI）、UPnP 和家庭音视频互操作性（HAVi），运行得令人满意，但没有一个可以用于多个领域。

#### DPWS 架构

图 6-1 展示了构成 DPWS 协议栈的核心组件。核心传输组件是 UDP（其多播消息用于发现）和用于数据交换的 TCP/IP。消息通过位于 TCP/IP 之上的 HTTP 协议在客户端和服务器之间发送。所有消息都采用简单对象访问协议（SOAP）格式，该格式基于 XML，并用于常见的 Web 服务。接下来，还有一些来自 Web 服务技术的核心标准，如 WS-Addressing、WS-Security 和 WS-Policy。

在这些基本组件之上，是用于发现、元数据交换和事件通知的标准。这些组件和标准提供了一种足够灵活的通用通信解决方案，可用于多个领域，因为你能够构建自定义的供应商或领域特定协议。

**图 6-1.** *DPWS 协议栈的架构*

```
应用层
供应商或领域特定协议
WS-Discovery
WS-MetadataExchange
WS-Eventing
Web 服务层
WS-Addressing, WS-Security, WS-Policy
SOAP, WSDL, XML-Schema
HTTP
UDP
传输层
TCP
IPv4/IPv6
```

客户端与服务设备之间的通信通常遵循以下模式：

1. 发现
2. 描述
3. 控制
4. 事件

客户端和服务设备都需要引用包含标准 Web 服务组件的`MFWsStack.dll`程序集。

此外，设备需要引用`MFDpwsDevice.dll`程序集，该程序集包含特定于 DPWS 的类，特别是用于托管服务的设备。客户端需要使用`MFDpwsClient.dll`程序集，该程序集为 DPWS 客户端提供类。

此外，在构建和解析 SOAP 消息时，你需要使用`System.Xml.dll`和`MFDpwsExtensions.dll`中的类。

当前.NET Micro Framework DPWS 协议栈中省略的功能包括 WS-Policy、WS-Security 以及对 IP 版本 6 的支持（仅支持 IP 版本 4）。

#### 发现

在以下部分中，你将了解设备的动态发现以及检测新可用设备。这是 DPWS 为 Web 服务标准增加的一个非常重要的功能。

##### 端点地址与传输地址

在我们探讨发现机制之前，你需要理解寻址，并了解端点地址和传输地址之间的区别。

端点地址（也称为逻辑地址）是一种与传输无关的独特机制，用于定义服务和消息寻址，如下例所示：

```
urn:uuid:c5201073-fa27-c8c9-9634-0000001dd159
```



