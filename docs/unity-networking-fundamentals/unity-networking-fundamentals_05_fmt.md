# 4. TCP 连接

在第 3 章中，你使用了 `UnityWebRequest` 类作为客户端来访问网站（服务器）上存储的数据。`UnityWebRequest` 类处理了与 Web 服务器之间的所有底层通信，包括使用 HTTP（超文本传输协议）来格式化消息以及解构从服务器返回的数据。

HTTP 是一种相当重量级的协议，除了用于获取排行榜或更新玩家存档到云服务之外，不建议在游戏中使用。本章将探讨如何创建自己的协议来实现客户端/服务器游戏；你将使用传输控制协议（TCP）来完成这一目标。

请记住，TCP 是一种面向连接的协议。这意味着客户端和服务器之间传递的消息是按顺序且完整的。所有这些都在 TCP 层面处理；它如何建立连接以及如何维护数据的完整性，取决于客户端和服务器同步和确认数据的方式。

## TCP 三次握手

TCP 是一种面向连接的协议，因此它有一种方法来跟踪并确保发送的数据能被远程方接收。它通过一种称为*序列号和确认号*的系统来实现这一点。

-   客户端与远程机器建立连接。它发送一个带有序列号的同步消息（`SYN`），告知远程机器客户端已准备就绪。

-   服务器向客户端回复一个同步/确认消息（`SYN-ACK`）。`ACK` 包含客户端 `SYN` 消息中的下一个序号，而 `SYN` 则持有用于启动后续消息的序列号。

-   客户端使用服务器 `SYN` 消息中的下一个序号来确认（`ACK`）服务器的响应。

三次握手完成后，本地机器（客户端）和远程机器（服务器）就可以开始实际的数据传输过程。如图 4-1 所示。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig1_HTML.jpg](img/504537_1_En_4_Fig1_HTML.jpg)

图 4-1

TCP 三次握手示意图，展示了 SYN/ACK 序列号

## TCP 客户端-服务器连接

`System.Net.Sockets` 命名空间中的 `TcpListener` 类为你提供了一种简单的方法，允许在你的游戏中建立传入的 TCP 连接。`TcpListener` 可以接受传入的 *socket* 或 *TcpClient*。它提供了同步和异步两种方法来接受连接。

一旦服务器创建完成，远程机器就可以尝试连接它。这些请求将被放入一个由底层网络框架处理的队列中。这不需要你担心！但是，在使用同步调用时要小心。当队列为空时，主线程将被阻塞，等待客户端连接或接收消息。

注意

同步方法调用是阻塞调用。这意味着主线程在等待方法返回值或完成任务期间无法执行任何操作。另一方面，异步调用允许你在事件发生时提供一个回调（另一个要调用的方法）。可以将它们视为事件驱动的网络编程。异步调用允许主线程继续处理——移动角色、更新动画等。缺点是接收到的消息位于另一个线程上。这将在后面讨论。

## Socket 连接

请记住，伯克利网络套件使用文件描述符范式抽象了网络编程。Socket 是用于网络的文件描述符，它代表一个 IP 地址和一个端口号。与远程服务器的任何通信都可以通过 `Socket` 类进行。

可以使用底层 `Socket` 类建立与远程服务器的连接。由于此类实现了 `IDisposable`，我建议将其包装在 `using()` 块中，如代码清单 4-1 所示。

```
using (var socket = new Socket(SocketType.Stream, ProtocolType.Tcp))
{
    // 发送和接收数据，然后关闭 socket
    socket.Close();
}
```

代码清单 4-1

创建一个包装在 `using()` 块中的 TCP Socket

Socket 类型和协议在构造函数中传递给 socket。Socket 类型是 `Stream`，这代表一种面向连接的服务；协议类型是 TCP，因为这是你用来建立连接的协议。

注意

你应该始终在 `Socket` 类上调用 `Close()` 方法。

### 建立 Socket 连接

要连接到远程服务器，请使用 `Connect()` 方法。它接受两个参数。第一个是远程服务器的 IP 地址，第二个是服务运行的端口。代码清单 4-2 展示了客户端连接到本地机器上运行在端口 9021 的服务。

```
try
{
    socket.Connect(IPAddress.Parse("127.0.0.1"), 9021);
}
catch (SocketException e)
{
    print(e);
}
```

代码清单 4-2

连接到运行在端口 9021 的本地服务

由于 `Connect()` 方法可能抛出异常，最好将其包装在 `try/catch` 块中，如本例所示。

### 接受 Socket 连接

使用 `TcpListener` 接受传入的 socket 连接有两种方式——`AcceptSocket()`（同步）和 `BeginAcceptSocket()`（异步）。

代码清单 4-3 展示了如何同步接受 socket 连接。本书不会使用这种方法。这是一个阻塞调用，最好不要阻塞主线程。

```
var listener = new TcpListener(IPAddress.Any, 9021);
listener.Start()
Socket = listener.AcceptSocket();
```

代码清单 4-3

同步接受 Socket

更好的选择是使用 `BeginAcceptSocket()` 方法，它接受两个参数：

-   回调方法

-   状态对象

状态对象可以是任何东西或 null，但我建议传入监听器。它可以通过回调的 `IAsyncResult` 参数的 `AsyncState` 属性访问。

代码清单 4-4 展示了如何创建一个 `TcpListener` 实例，监听本地机器上使用任意 IP 的端口 9021，并在远程机器建立连接时发出信号。

```
var listener = new TcpListener(IPAddress.Any, 9021);
listener.Start();
listener.BeginAcceptSocket(Socket_Connected, _listener);
```

代码清单 4-4

异步接受 Socket 连接

代码清单 4-5 展示了 `Socket_Connected` 事件的代码。请注意，`AsyncState` 被访问为 `TcpListener`，因为这就是你传入 `BeginAcceptSocket()` 调用的状态对象。

```
private void Socket_Connected(IAsyncResult ar)
{
    if (ar.IsCompleted)
    {
        var socket = (ar.AsyncState as TcpListener)
            .EndAcceptSocket(ar);
        // 待办：对 socket 进行处理
    }
}
```

代码清单 4-5

完成接受传入的 Socket 连接

### 发送数据

使用 `Send()` 或 `BeginSend()` 将数据发送到远程服务器。`Send()` 方法是同步调用，`BeginSend()` 是异步调用。

与所有通过 socket 传输的数据一样，数据采用字节数组的形式。字节数组将成为你序列化/反序列化例程的一部分。不过，目前这些示例将只使用纯 ASCII 文本，并在字节数组之间进行转换。

#### 同步发送

清单 4-6 演示了如何使用 `byte[]` 数组向远程服务器发送一条简单的 ASCII 消息。

```
byte[] msgOut = Encoding.ASCII.GetBytes("Hello, World!");
int bytesOut = socket.Send(msgOut);
```

清单 4-6

使用阻塞调用发送简单消息

`Send()` 方法会返回已发送的字节数。如果已发送的字节数少于消息的总字节数，则需要向前移动指针并再次发送。可以使用简单的 `while` 循环来实现，如清单 4-7 所示。接收方也需要一个缓冲区来接收传入的数据。接收方必须维护已接收字节的计数，以确保完整消息已被接收。缓冲区可以定期写入磁盘或其他存储介质，例如内存流。

```
int sizeOfBuffer = buffer.Length;
int offset = 0;
int sent = socket.Send(buffer,
offset,
buffer.Length,
SocketFlags.None);
while (sent < sizeOfBuffer)
{
sizeOfBuffer = Mathf.Max(0, sizeOfBuffer - sent);
offset += sent;
sent = socket.Send(buffer,
offset,
buffer.Length - offset,
SocketFlags.None);
}
```

清单 4-7

通过多次发送发送大量数据

清单 4-7 中的 `Send()` 方法接受四个参数：

- 包含待发送消息的缓冲区
- 缓冲区中待发送数据的起始偏移量
- 待发送消息的大小
- 套接字标志

偏移量用于指向数组中下一个要开始发送数据的元素。例如，如果你有一个 100 字节的缓冲区，每次发送 10 字节，那么偏移量将依次设置为 0、10、20、30，以此类推，直到缓冲区的每个部分都被填充并发送给接收方。

#### 异步发送

通过 `BeginSend()` 方法可以实现异步发送数据。异步回调接受一个 `IAsyncResult` 对象，该对象包含一个 `AsyncState` 属性。可以通过将状态参数传递给 `BeginState()` 来填充此属性。我建议你传入套接字，如清单 4-8 所示。

```
void Start()
{
var socket = new Socket(SocketType.Stream,
ProtocolType.Tcp);
socket.Connect(IPAddress.Parse("127.0.0.1"), 9021);
var msg = Encoding.ASCII.GetBytes("Hello, from Client!");
socket.BeginSend(msg,
0,
msg.Length,
SocketFlags.None,
Send_Complete,
socket);
}
void Send_Complete(IAsyncResult ar)
{
if (ar.IsCompleted)
{
var socket = ar.AsyncState as Socket;
var bytesSent = socket.EndSend(ar);
print($"{bytesSent} bytes sent");
}
}
清单 4-8
使用 TCP 套接字异步发送数据
```

`BeginSend()` 方法接受六个参数：

- 包含待发送消息的缓冲区
- 缓冲区中待发送数据的起始偏移量
- 消息的长度
- 套接字标志
- 异步结果回调
- 状态对象

> **注意：** 状态对象可以为 null，但对于 `BeginSend()`，我建议使用 `Socket` 实例。

### 接收数据

客户端和服务器都会接收数据；客户端在接收来自服务器的结果时，服务器在接收来自客户端的请求时。为了从远程机器接收数据，你必须有一个地方来存储传入的消息。在 C# 中，这是一个字节数组。

与发送数据类似，你可以使用 `Receive()` 方法同步接收，也可以使用 `BeginReceive()` 方法异步接收。

#### 同步接收

清单 4-9 演示了如何使用套接字将消息接收到缓冲区中。该代码假设 `socket` 是一个有效的 `Socket` 实例。

```
byte[] buffer = new byte[1024];
var bytesReceived = socket.Receive(buffer);
var recv = Encoding.ASCII.GetString(buffer, 0, bytesReceived);
print(recv);
清单 4-9
使用套接字从远程机器接收数据到缓冲区
```

可以将较大的文件接收到较小的缓冲区中。发送方最好能发送关于所传输数据的信息，包括文件大小。如果你要编写一个文件传输程序，你可能希望将文件大小作为传输的第一部分发送，然后将文件内容作为剩余部分发送。

然后，接收方会读取前四个字节，并将其作为已接收字节数的计数器。清单 4-10 包含接收字节数组的代码。前四个字节表示一个整数，指示传输的大小。`BitConverter.ToInt32()` 可以轻松地将字节转换为整数，而消息的剩余字节则只是一个算术问题。

```
byte[] superBuffer;
var buffer = new byte[1024];
var recv = client.Receive(buffer);
int length = BitConverter.ToInt32(buffer, 0);
superBuffer = new byte[length];
recv -= 4;
int sbOffset = recv;
int bytesRemaining = length - recv;
Array.Copy(buffer, 4, superBuffer, 0, sbOffset);
while (bytesRemaining > 0)
{
Array.Clear(buffer, 0, buffer.Length);
recv = client.Receive(buffer);
bytesRemaining -= recv;
Array.Copy(buffer, 0, superBuffer, sbOffset, recv);
sbOffset += recv;
}
清单 4-10
使用套接字通过 TCP 接收大文件
```

这是一个接收通过网络发送的文件的程序的一部分。接收到的文件的前四个字节是文件的长度。这四个字节被转换为一个整数，其余字节被添加到一个将包含整个文件的缓冲区中。

消息被接收到一个大小为 1024 字节的临时字节数组中，该数组名为 `buffer`。`superBuffer` 根据实际文件的长度（即接收数据的前四个字节）创建。`buffer` 的内容被复制到 `superBuffer` 中。重复此过程，直到没有更多字节需要复制，即 `bytesRemaining` 为零。

#### 异步接收

与同步的 `Receive()` 类似，任何接收到的消息都会进入一个缓冲区。由于涉及回调，如果缓冲区是在本地创建的，访问起来会很困难。因此，我建议创建一个状态对象，该对象不仅可以保存发送消息的套接字，还可以保存缓冲区。清单 4-11 展示了这样一个类。

```
using System.Net.Sockets;
public class StateObject
{
public byte[] Buffer { get; }
public Socket Socket { get; }
public StateObject(Socket socket, int bufferSize = 1024)
{
Buffer = new byte[bufferSize];
Socket = socket;
}
}
清单 4-11
一个包含套接字和缓冲区属性的状态对象示例
```

`StateObject` 可用于通过 `IAsyncResult.AsyncState` 属性将信息传递给回调。例如，当套接字连接时，你可以开始在该套接字上接收数据，如清单 4-12 所示。

```
private void Socket_Connected(IAsyncResult ar)
{
if (ar.IsCompleted)
{
var socket = (ar.AsyncState as TcpListener)
.EndAcceptSocket(ar);
var state = new StateObject(socket);
socket.BeginReceive(state.Buffer,
0,
state.Buffer.Length,
SocketFlags.None,
Socket_Received,
state);
}
}
清单 4-12
Socket_Connected 回调设置异步接收
```

`BeginReceive()` 方法接受六个参数：

- 用于接收消息的缓冲区
- 该缓冲区内的偏移量
- 可以接收的字节数
- 套接字标志
- 接收回调
- 状态对象

操作完成时会调用接收回调。清单 4-13 展示了如何完成一次接收。

```
private void Socket_Received(IAsyncResult ar)
{
if (ar.IsCompleted)
{
var state = ar.AsyncState as StateObject;
var bytesIn = state.Socket.EndReceive(ar);
var newState = new StateObject(state.Socket);
state.Socket.BeginReceive(state.Buffer,
0,
state.Buffer.Length,
SocketFlags.None,
Socket_Received,
newState);
}
}
清单 4-13
在 TCP 套接字上完成一次接收
```

完成一次接收后，如果你希望允许客户端发送多条消息，或者在一个较大的消息中尚未接收到正确的字节数，则必须再次调用 `BeginReceive()`。接收到的字节数会通过 `bytesIn` 返回。请检查此变量。你可能需要像清单 4-10 那样进行循环处理。

### 使用 TCP 套接字的 Hello World 示例

在此示例中，你将创建一个 Unity 项目，该项目重新创建经典的“Hello, World”程序，但使用 `TcpListener` 和 `Socket`。要创建此项目，请按照以下步骤操作：

1.  在 Unity 中创建一个新的 2D 项目。
2.  在 `Assets` 文件夹内创建一个 `Scripts` 文件夹。

3. 在 `Scripts` 文件夹内创建一个名为 `TcpSocketAsyncBehaviour` 的 C# 脚本文件。

4. 在 `Scripts` 文件夹内创建一个名为 `TcpListenSocketBehaviour` 的 C# 脚本文件。

5. 在 `Scripts` 文件夹内创建一个名为 `StateObject` 的 C# 脚本文件。

6. 将 `TcpListenSocketBehaviour` 脚本拖放到场景视图中的 `MainCamera` 上。

7. 将 `TcpSocketAsyncBehaviour` 脚本拖放到场景视图中的 `MainCamera` 上。

8. 将场景保存为 `AsyncSockets`。

现在，你应该拥有一个如图 4-2 所示的项目层级结构。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig2_HTML.jpg](img/504537_1_En_4_Fig2_HTML.jpg)

图 4-2

Async Sockets 项目的层级结构

在你的 IDE 中打开 `StateObject` 脚本文件，并将文本更改为清单 4-14 的内容。完成后请务必保存此文件。

```csharp
using System.Net.Sockets;
public class StateObject
{
public byte[] Buffer { get; }
public Socket Socket { get; }
public StateObject(Socket socket, int bufferSize = 1024)
{
Buffer = new byte[bufferSize];
Socket = socket;
}
}
```

清单 4-14 `StateObject` 脚本文件

`StateObject` 类由 `TcpListenSocketBehaviour` 类使用。在你的 IDE 中打开 `TcpListenSocketBehaviour` 脚本文件，并将文本更改为清单 4-15 的内容。完成后保存文件。

```csharp
using System;
using System.Net;
using System.Net.Sockets;
using System.Text;
using UnityEngine;
public class TcpListenSocketBehaviour : MonoBehaviour
{
private TcpListener _listener;
[HideInInspector]
public bool _isReady;
[Tooltip("服务运行的端口")]
public int _port = 9021;
void Start()
{
_listener = new TcpListener(IPAddress.Any, _port);
_listener.Start();
_listener.BeginAcceptSocket(Socket_Connected,
_listener);
_isReady = true;
}
private void OnDestroy()
{
_listener?.Stop();
_listener = null;
}
private void Socket_Connected(IAsyncResult ar)
{
if (ar.IsCompleted)
{
var socket = (ar.AsyncState as TcpListener)
.EndAcceptSocket(ar);
var state = new StateObject(socket);
socket.BeginReceive(state.Buffer,
0,
state.Buffer.Length,
SocketFlags.None,
Socket_Received,
state);
}
}
private void Socket_Received(IAsyncResult ar)
{
if (ar.IsCompleted)
{
var state = ar.AsyncState as StateObject;
var bytesIn = state.Socket.EndReceive(ar);
if (bytesIn > 0)
{
var msg = Encoding.ASCII
.GetString(state.Buffer,
0,
bytesIn);
print($"来自客户端: {msg}");
}
var newState = new StateObject(state.Socket);
state.Socket.BeginReceive(state.Buffer,
0,
state.Buffer.Length,
SocketFlags.None,
Socket_Received,
newState);
}
}
}
```

清单 4-15 `TcpListenSocketBehaviour` 脚本文件

最后，`TcpSocketAsyncBehaviour` 如清单 4-16 所示。打开 `TcpSocketAsyncBehaviour` 脚本文件并输入清单 4-16 中的文本。完成后保存文件。

```csharp
using System;
using System.Collections;
using System.Net;
using System.Net.Sockets;
using System.Text;
using UnityEngine;
[RequireComponent(typeof(TcpListenSocketBehaviour))]
public class TcpSocketAsyncBehaviour : MonoBehaviour
{
private Socket _socket;
[Tooltip("服务运行的端口")]
public int _port = 9021;
IEnumerator Start()
{
var listener =
GetComponent<TcpListenSocketBehaviour>();
while (!listener._isReady)
{
yield return null;
}
_socket = new Socket(SocketType.Stream,
ProtocolType.Tcp);
_socket.Connect(IPAddress.Parse("127.0.0.1"), _port);
var msg = Encoding.ASCII.GetBytes("Hello, from Client!");
_socket.BeginSend(msg,
0,
msg.Length,
SocketFlags.None,
Send_Complete,
_socket);
}
private void Send_Complete(IAsyncResult ar)
{
if (ar.IsCompleted)
{
var socket = ar.AsyncState as Socket;
var bytesSent = socket.EndSend(ar);
print($"已发送 {bytesSent} 字节");
}
}
}
```

清单 4-16 `TcpSocketAsyncBehaviour` 脚本

检查你的输入，如果尚未保存文件，请保存。运行程序。`TcpListenSocketBehaviour` 是服务器。它正在等待套接字连接并开始通信。`TcpSocketAsyncBehaviour` 是客户端。它连接到服务器并发送一条简单的 `"Hello, from Client!"` 消息。

该消息被转换为字节数组，并通过 TCP 发送到服务器。它被接收并放入本地字节缓冲区。可以从这个字节数组中提取文本并显示在屏幕上，如图 4-3 所示。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig3_HTML.jpg](img/504537_1_En_4_Fig3_HTML.jpg)

图 4-3

Async Sockets Unity 项目的输出

## 简易网络复制器

为了演示同步网络调用，我创建了一个能将文件从本地机器复制到远程设备的程序。当我想在两台电脑间复制文件，又不想搭建 FTP 服务器或网络共享时，发现这个工具非常方便。

这是一个命令行工具，但如果你需要类似功能，也很容易将其适配到 Unity 中。请按以下步骤创建项目：

1. 在 Visual Studio 中使用 `latest .net` 框架新建一个控制台应用程序。

2. 创建一个名为 `Config.cs` 的类文件。

3. 创建一个名为 `Receiver.cs` 的类文件。

4. 创建一个名为 `Sender.cs` 的类文件。

现在，连同 `Program.cs`，你应该拥有与图 4-4 相同的解决方案层级结构。解决方案文件和项目的名称可能不同；图中分别为 `NetCopy` 和 `ncp`，但这无关紧要。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig4_HTML.jpg](img/504537_1_En_4_Fig4_HTML.jpg)

图 4-4

网络复制器项目层级结构

这是一个命令行工具。你需要打开 DOS/命令提示符来运行它。要以服务器模式（接收文件）运行程序，请使用以下命令行格式。文件名是必需的，这是文件将被复制到的目标文件名。

```
$ ncp -p 9021 mypicture.png
```

端口选项可以省略。如果未指定，默认使用 9021 端口：

```
$ ncp mypicture.png
```

发送文件时，使用以下命令行格式：

```
$ ncp -ip 127.0.0.1 -port 9021 mypicture.png
```

IP 是服务器的 IP 地址。端口是服务运行的端口号。最后一个参数是要复制到远程服务器的本地文件。

你将要查看的第一个类是`Config`类。该类解析命令行参数，用于以下参数：

- `Filename`（文件名）
- `Port`（端口，默认值为`9021`）
- `IsServer`（是否为服务器，默认值为`True`）
- `Debug`（调试，布尔值）
- `ServerIP`（服务器 IP，默认值为`IPAddress.Any`）
- `AskForHelp`（请求帮助，布尔值）

打开`Config.cs`文件，输入代码清单 4-17 中的代码；保存文件。

```csharp
using System.Linq;
using System.Net;
namespace SloanKelly.Networking.NetCopy
{
class Config
{
public string Filename { get; }
public int Port { get; } = 9021;
public bool IsServer { get; } = true;
public bool Debug { get; }
public IPAddress ServerIP { get; }
public bool AskForHelp { get; }
public Config(string[] args)
{
ServerIP = IPAddress.Any;
if (args.Length ==0)
{
return;
}
int index = 0;
while (index  s == leftHand.ToLower());
return !string.IsNullOrEmpty(match);
}
}
}
```

代码清单 4-17
Config 命令行解析器

`Sender`类将文件发送到远程机器。它通过将文件内容读取为字节数组，并将该字节数组发送到服务器来实现。在发送文件内容之前，它会先发送一个整数（四个字节）。这个整数包含文件的长度。这一点很重要，因为在你告知之前，服务器不知道有效载荷有多大。

注意

协议的核心在于制定规则，例如“前四个字节代表正在发送的文件大小。”

打开`Sender.cs`文件，输入代码清单 4-18 中的代码。完成后保存文件。

```csharp
using System;
using System.IO;
using System.Net;
using System.Net.Sockets;
namespace SloanKelly.Networking.NetCopy
{
class Sender
{
private IPAddress _serverIP;
private int _port;
private string _filename;
private bool _debug;
public Sender(IPAddress serverIP, int port, string filename, bool debug)
{
_serverIP = serverIP;
_port = port;
_filename = filename;
_debug = debug;
}
public void Run()
{
var contents = File.ReadAllBytes(_filename);
var offset = 0;
var length = contents.Length;
var socket = Create(_serverIP, _port);
if (socket == null)
return;
socket.Send(BitConverter.GetBytes(contents.Length));
while (length > 0)
{
var sent = socket.Send(contents,
offset,
length,
SocketFlags.None);
length -= sent;
offset += sent;
Console.WriteLine($"Sent {sent} byte(s)");
socket.Send(contents,
offset,
length,
SocketFlags.None);
}
Console.WriteLine("Finished!");
socket.Close();
socket.Dispose();
}
private Socket Create(IPAddress ip, int port)
{
try
{
var socket = new Socket(SocketType.Stream,
ProtocolType.Tcp);
socket.Connect(ip, port);
return socket;
}
catch (Exception e)
{
Console.WriteLine(e);
}
return null;
}
}
}
```

代码清单 4-18
用于向远程服务器发送数据的 Sender 类

`Receiver`类接收来自远程客户端的数据。如前所述，它使用两个缓冲区。第一个是用于存储整个文件的主缓冲区。第二个是较小的接收缓冲区，大小为 1KB（1024 字节）。

在 IDE 中打开`Receiver.cs`文件，输入代码清单 4-19 中的代码。完成后保存文件。

```
using System;
using System.IO;
using System.Net;
using System.Net.Sockets;
namespace SloanKelly.Networking.NetCopy
{
class Receiver
{
private IPAddress _serverIP;
private int _port;
private string _fileName;
private bool _debug;
public Receiver(IPAddress serverIP, int port, string fileName, bool debug)
{
_serverIP = serverIP;
_port = port;
_fileName = fileName;
_debug = debug;
}
public void Run()
{
Console.WriteLine("Listening for connection");
var contents = ReceiveContents();
if (contents == null || contents.Length == 0)
{
return;
}
else
{
File.WriteAllBytes(_fileName, contents);
}
}
private byte[] ReceiveContents()
{
byte[] superBuffer;
var listener = new TcpListener(_serverIP, _port);
listener.Start();
var socket = listener.AcceptSocket();
var buffer = new byte[1024];
var recv = socket.Receive(buffer);
recv -= 4;
int length = BitConverter.ToInt32(buffer, 0);
superBuffer = new byte[length];
Console.WriteLine($"Size of file received is {length} byte(s)");
if (_debug)
Console.WriteLine($"Received {recv} byte(s)");
int sbOffset = recv;
int bytesRemaining = length - recv;
Array.Copy(buffer, 4, superBuffer, 0, sbOffset);
while (bytesRemaining > 0)
{
Array.Clear(buffer, 0, buffer.Length);
recv = socket.Receive(buffer);
bytesRemaining -= recv;
if (_debug)
Console.WriteLine($"Received {recv} byte(s). {bytesRemaining} left.");
Array.Copy(buffer,
0,
superBuffer,
sbOffset,
recv);
sbOffset += recv;
}
socket.Close();
socket.Dispose();
listener.Stop();
return superBuffer;
}
}
}
```

代码清单 4-19 用于接收数据的 `Receiver` 类

最后是`Program`类。这是应用程序的入口点。它根据命令行传入的参数内容创建将要使用的类。这些参数通过`Config`类进行解析。如果用户请求帮助，或者传入的参数有误，则会显示帮助信息。

打开`Program.cs`文件，输入代码清单 4-20 中的代码。完成后保存文件。

```
using System;
namespace SloanKelly.Networking.NetCopy
{
class Program
{
static void Main(string[] args)
{
var config = new Config(args);
if (config.AskForHelp || string.IsNullOrEmpty(config.Filename))
{
Console.WriteLine("NetCopy - Sloan Kelly 2020");
Console.WriteLine("提供一种简单的点对点复制方式，用于在两台机器之间传输文件");
Console.WriteLine("用法");
Console.WriteLine("\t 发送\tncp [-ip 服务器 IP] [-p 端口] 文件名");
Console.WriteLine("\t 接收\tncp [-p 端口] 文件名");
}
else if (config.IsServer)
{
var server = new Receiver(config.ServerIP,
config.Port,
config.Filename,
config.Debug);
server.Run();
}
else
{
var sender = new Sender(config.ServerIP,
config.Port,
config.Filename,
config.Debug);
sender.Run();
}
}
}
}
```

代码清单 4-20 `Program` 是应用程序的入口点

在运行程序之前，需要更改可执行文件的名称。请按照以下步骤操作：

1. 在解决方案资源管理器中右键单击项目文件。
2. 单击“属性”。这将打开项目属性窗口。
3. 单击“应用程序”选项卡。
4. 将程序集名称更改为 `ncp`。
5. 单击“全部保存”图标。

图 4-5 显示了项目属性窗口。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig5_HTML.jpg](img/504537_1_En_4_Fig5_HTML.jpg)

图 4-5 程序集名称为 `ncp` 的项目属性窗口

要试用此程序，您需要从命令行运行它。需要两个命令提示符窗口——一个用于服务器，另一个用于客户端。

要接收图片，在一个命令提示符窗口中，发送图片后的输出可能如下所示：

```
$ ncp troncopy2.jpg
正在监听连接
接收到的文件大小为 2330429 字节
```

在客户端，输出可能如下所示：

```
$ ncp -ip 127.0.0.1 -port 9021 tron.jpg
已发送 2330429 字节
完成！
```

`TcpListener` 和 `Socket` 类简化了操作，但为了更加简便，.Net 框架还提供了另一个名为 `TcpClient` 的类。该类将 `Socket` 类封装成一个简洁的包。接下来，您将了解如何使用 `TcpClient` 与 `TcpListener` 进行通信。

## TcpClient 连接

`TcpClient` 类用于连接到远程服务器，并在服务器端用于引用来自另一台机器的远程连接。`TcpClient` 类公开了一个 `NetworkStream`，用于读写数据。

虽然确实可以对 `TcpClient` 使用同步方法，但本书将避免使用它们，而倾向于使用异步版本。

`TcpClient` 封装了 `Socket` 类，并包含一个内部缓冲区。由于您使用的是异步方法，该缓冲区将在读取操作完成时返回。

### Socket 与 TcpClient 和 TcpListener 的对比

何时选择使用 `Socket` 还是 `TcpClient`/`TcpListener` 类，很大程度上取决于客户端和服务器将如何连接。如果您使用 TCP，那么使用 `TcpClient` 和 `TcpListener` 是合理的。它们充当 `Socket` 类的包装器，并通过 IPv4 或 IPv6 使用 TCP。

`Socket` 并非特定于协议。这就是为什么在创建 `Socket` 时，您会获得更多关于 `Socket` 类型和协议类型的选项。一个 `Socket` 可以是 UDP 或 TCP。详情请参阅 `Socket` 类的构造函数。

### 使用 TcpClient 连接到服务器

要连接到运行面向连接 TCP 服务的服务器，您应该使用 `TcpClient` 类。`Connect()` 方法用于连接到服务器。该方法接受一个端点，或者一个以字符串形式表示的独立 IP 地址和一个端口号（整数）。`EndPoint` 类包含组合在一起的 IP 地址和端口号。代码清单 4-21 展示了客户端如何连接到本地机器上运行在端口 9021 的服务器。

```
var client = new TcpClient();
client.Connect("127.0.0.1", _port);
```

代码清单 4-21 连接到本地机器上运行在端口 9021 的服务

### 使用 TcpClient 发送数据

数据通过客户端的网络流发送到客户端。可以在客户端的`NetworkStream`上使用`BinaryReader`和`BinaryWriter`，但这需要两个线程——一个用于读取，一个用于写入。更简单的方法是使用`NetworkStream`上的异步方法`BeginWrite`，如代码清单 4-22 所示。

```csharp
var stream = client.GetStream();
var msg = Encoding.ASCII.GetBytes("要发送的消息");
client.GetStream()
.BeginWrite(msg, 0, msg.Length, Send_Complete, client);
```

代码清单 4-22 使用`NetworkStream`的`BeginWrite()`方法向远程服务器写入数据

`BeginWrite()`方法接受五个参数：

- 包含要发送消息的字节数组缓冲区
- 缓冲区中的偏移量
- 要发送的字节数
- 回调方法
- 状态对象。这可以是任何内容，但建议至少将客户端作为状态对象使用

代码清单 4-23 显示了操作结束时将调用的`Send_Complete`方法的内容。

```csharp
void Send_Complete(IAsyncResult ar)
{
    if (ar.IsCompleted)
    {
        var client = ar.AsyncState as TcpClient;
        client.GetStream()
        .EndWrite(ar);
    }
}
```

代码清单 4-23 用于完成事务的回调方法`Send_Complete`

状态对象包含在`IAsyncResult`的`AsyncState`属性中。由于您传入了`TcpClient`，因此可以直接在此处使用它来获取用于结束写入事务的`NetworkStream`。

### 使用`TcpClient`读取数据

`TcpClient`用于表示与远程机器的连接。这意味着`TcpClient`既会在实际请求数据的机器（客户端）上使用，也会在服务器端作为与客户端连接的引用使用。客户端和服务器都会使用`TcpClient`来接收消息。

清单 4-24 展示了如何使用`NetworkStream`的`BeginRead()`异步方法接收消息。

```csharp
var state = new StateObject(client, buffer);
client.GetStream()
.BeginRead(buffer,
0,
State.Buffer.Length,
Client_Received,
state);
```

清单 4-24 使用`TcpClient`异步接收消息

`BeginRead()`方法接受五个参数：

- 用于存储传入消息的缓冲区
- 缓冲区中接收新消息的偏移量
- 要接收的字节数
- 回调函数
- 状态对象

状态对象`StateObject`（如清单 4-25 所示）包含`TcpClient`和用于接收数据的缓冲区。这是必需的，因为回调函数会同时使用`TcpClient`实例和缓冲区。由于只能有一个状态对象，因此需要构造一个新类来持有对`TcpClient`和接收缓冲区的引用。

```csharp
using System.Net.Sockets;
public class StateObject
{
    public TcpClient Client { get; }
    public NetworkStream Stream => Client.GetStream();
    public byte[] Buffer { get; }
    public ClientStateObject(TcpClient client,
    int bufferSize = 1024)
    {
        Client = client;
        Buffer = new byte[bufferSize];
    }
}
```

清单 4-25 `StateObject`类

由于缓冲区是状态的一部分，因此它在构造函数中创建。清单 4-26 展示了使用`StateObject`的`Client_Received`回调函数。

```csharp
private void Client_Received(IAsyncResult ar)
{
    if (ar.IsCompleted)
    {
        var state = ar.AsyncState as StateObject;
        var bytesIn = state.Stream.EndRead(ar);
        if (bytesIn > 0)
        {
            var msg = Encoding.ASCII
            .GetString(state.Buffer,
            0,
            bytesIn);
            print($"From client: {msg}");
        }
        var newState = new StateObject(state.Client);
        state.Stream
        .BeginRead(state.Buffer,
        0,
        state.Buffer.Length,
        Client_Received,
        newState);
    }
}
```

清单 4-26 `Client_Received`回调函数

状态对象从`IAsyncResult`的`AsyncState`属性中读取。通过调用`EndRead()`方法完成网络流读取，该方法返回接收到的字节数。

与之前的套接字示例类似，这可能不是完整的消息，你需要继续监听更多数据。这就是为什么在此方法的末尾会再次调用`BeginRead()`。

### `TcpListener`：接受`TcpClient`连接

与之前使用套接字的示例类似，`TcpListener`也允许来自`TcpClient`的传入连接。`BeginAcceptTcpClient()`方法接受两个参数：

- 建立连接时要调用的回调函数
- 一个状态对象

建议至少将`TcpListener`本身作为状态对象使用。清单 4-27 展示了`TcpListener`如何开始接受传入的`TcpClient`连接。

```csharp
var Listener = new TcpListener(IPAddress.Any, 9021);
listener.Start();
listener.BeginAcceptTcpClient(Socket_Connected, listener);
```

清单 4-27 `TcpListener`接受异步传入的`TcpClient`连接

清单 4-28 展示了一个客户端连接时的回调示例。在该方法的末尾，会再次调用接受传入连接的方法。如果没有这一步，其他客户端将无法连接到你的服务。

```csharp
private void Socket_Connected(IAsyncResult ar)
{
    if (ar.IsCompleted)
    {
        var listener = (ar.AsyncState as TcpListener);
        var client = listener.EndAcceptTcpClient(ar);
        // 待办：对客户端进行处理
        listener.BeginAcceptTcpClient(Socket_Connected,
        listener);
    }
}
```

清单 4-28 接受 TCP 客户端的回调示例

**注意**

如果你想接受多个连接，则必须在客户端连接时重新调用`BeginAcceptTcpClient()`。

不用担心时序问题。客户端在连接时会被缓冲到一个队列中，并逐个呈现给你。这也是由操作系统自动处理的。

## 使用`TcpClient`和`TcpListener`的 Hello World 示例

在本节中，你将了解如何使用`TcpClient`和`TcpListener`创建一个 Hello World 示例。你将重新访问本章前面提到的 Unity 项目。请按照以下步骤操作：

1. 在项目中创建一个新场景。
2. 在`Scripts`文件夹中，创建一个名为`TcpListenClientBehaviour`的新 C# 脚本文件。
3. 在`Scripts`文件夹中，创建一个名为`TcpClientAsyncBehaviour`的新 C# 脚本文件。
4. 在`Scripts`文件夹中，创建一个名为`ClientStateObject`的新 C# 脚本文件。
5. 将`TcpClientAsyncBehaviour`脚本文件拖放到场景中的`MainCamera`上。
6. 将`TcpListenClientBehaviour`脚本文件拖放到场景中的`MainCamera`上。
7. 将场景保存为`AsyncClients`。

现在，你应该拥有如图 4-6 所示的项目层次结构。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig6_HTML.jpg](img/504537_1_En_4_Fig6_HTML.jpg)

图 4-6 完成添加`TcpClient`脚本文件步骤后的项目层次结构

完成这些步骤后，你将填充刚刚创建的脚本文件。清单 4-29 是 `ClientStateObject` 类的完整脚本。这个类是在从客户端接收数据时使用的状态对象。它包含对 `TcpClient` 的引用以及接收数据的缓冲区。用清单 4-29 替换 `ClientStateObject` 脚本的当前内容。

```csharp
using System.Net.Sockets;
public class ClientStateObject
{
    public TcpClient Client { get; }
    public NetworkStream Stream => Client.GetStream();
    public byte[] Buffer { get; }
    public ClientStateObject(TcpClient client,
        int bufferSize = 1024)
    {
        Client = client;
        Buffer = new byte[bufferSize];
    }
}
```

清单 4-29 `ClientStateObject` 脚本

保存脚本文件。`TcpListenClientBehaviour` 类将包含 `TcpListener`。它将用于接受传入的客户端连接。默认情况下，服务器将在端口 9021 上的任何 IP 地址上运行。可以通过更改 `_port` 的值或在 Unity 编辑器的 Inspector 中更改此设置。

用清单 4-30 中的代码替换 `TcpListenClientBehaviour` 脚本文件的内容。

```csharp
using System;
using System.Net;
using System.Net.Sockets;
using System.Text;
using UnityEngine;
public class TcpListenClientBehaviour : MonoBehaviour
{
    private TcpListener _listener;
    [HideInInspector]
    public bool _isReady;
    [Tooltip("服务运行的端口")]
    public int _port = 9021;
    void Start()
    {
        _listener = new TcpListener(IPAddress.Any,
            _port);
        _listener.Start();
        _listener.BeginAcceptTcpClient(Socket_Connected,
            _listener);
        _isReady = true;
    }
    private void OnDestroy()
    {
        _listener?.Stop();
        _listener = null;
    }
    private void Socket_Connected(IAsyncResult ar)
    {
        if (ar.IsCompleted)
        {
            var client = (ar.AsyncState as TcpListener)
                .EndAcceptTcpClient(ar);
            var state = new ClientStateObject(client);
            client.GetStream()
                .BeginRead(state.Buffer,
                    0,
                    state.Buffer.Length,
                    Client_Received,
                    state);
        }
    }
    private void Client_Received(IAsyncResult ar)
    {
        if (ar.IsCompleted)
        {
            var state = ar.AsyncState as ClientStateObject;
            var bytesIn = state.Stream.EndRead(ar);
            if (bytesIn > 0)
            {
                var msg = Encoding.ASCII
                    .GetString(state.Buffer,
                        0,
                        bytesIn);
                print($"From client: {msg}");
            }
            var newState = new ClientStateObject(state.Client);
            state.Stream
                .BeginRead(state.Buffer,
                    0,
                    state.Buffer.Length,
                    Client_Received,
                    newState);
        }
    }
}
```

清单 4-30 `TcpListenClientBehaviour` 脚本

保存文件。最后，清单 4-31 包含了 `TcpClientAsyncBehaviour` 的内容。用清单 4-31 中的代码替换 `TcpClientAsyncBehaviour` 脚本文件的当前内容。假设客户端正在连接到本地运行在端口 9031 上的服务器，但这些值可以在代码中或通过 Unity 编辑器的 Inspector 进行更改。不要忘记保存文件。

```csharp
using System;
using System.Collections;
using System.Net.Sockets;
using System.Text;
using UnityEngine;
[RequireComponent(typeof(TcpListenClientBehaviour))]
public class TcpClientAsyncBehaviour : MonoBehaviour
{
    private TcpClient _client;
    [Tooltip("The server's IP address")]
    public string _ipAddress = "127.0.0.1";
    [Tooltip("The port the service is running on")]
    public int _port = 9021;
    IEnumerator Start()
    {
        var listener = GetComponent<TcpListenClientBehaviour>();
        while (!listener._isReady)
        {
            yield return null;
        }
        _client = new TcpClient();
        _client.Connect(_ipAddress, _port);
        var msg = Encoding.ASCII.GetBytes("Hello, from TcpClient!");
        _client.GetStream()
            .BeginWrite(msg,
                0,
                msg.Length,
                Send_Complete,
                _client);
    }
    private void Send_Complete(IAsyncResult ar)
    {
        if (ar.IsCompleted)
        {
            var client = ar.AsyncState as TcpClient;
            client.GetStream()
                .EndWrite(ar);
        }
    }
}
```

清单 4-31：`TcpClientAsyncBehaviour` 类

当你在 Unity 中运行程序时，控制台应显示从客户端接收到的消息，如图 4-7 所示。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig7_HTML.jpg](img/504537_1_En_4_Fig7_HTML.jpg)

图 4-7：运行包含 `TcpClient` 示例的场景后的控制台输出

## 井字棋

井字棋——也称为“圈叉棋”或“X 和 O”——是一种在 3x3 网格上进行的游戏。目标是在网格上率先将三个棋子连成一线。每位玩家轮流在空白网格方格中放置自己的棋子——X 或 O。这款游戏很受欢迎，因为规则简单，只需要一个平面和画形状的工具。图 4-8 展示了一局进行中的典型游戏。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig8_HTML.jpg](img/504537_1_En_4_Fig8_HTML.jpg)

图 4-8：在纸上进行的一局井字棋游戏。X 即将获胜

游戏可以以两种方式之一结束；X 或 O 可以通过在水平、垂直或对角线上创建一排棋子来获胜。游戏也可以以平局结束，有时称为“猫的游戏”。这意味着没有赢家，且没有更多可走的步数，即棋盘已满。

在本章的剩余页面中，你将创建一个客户端-服务器网络版的井字棋，你可以与其他人通过他们的设备进行游戏。图 4-9 展示了与之前相同的游戏，但正在你将要构建的完成版井字棋客户端-服务器版本中进行。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig9_HTML.jpg](img/504537_1_En_4_Fig9_HTML.jpg)

图 4-9：在网络游戏中进行的一局井字棋。X 即将获胜

该项目将使用 `TcpClient` 和 `TcpListener` 类来构建客户端-服务器应用程序。为了增加更多功能，这些类将被封装在位于 `NetLib` 文件夹中的一些自定义类中。这些类将帮助你维护连接到服务器的客户端列表、消息事件以及序列化/反序列化。你也可以选择不编写这些额外的类，并将所有代码直接写入井字棋游戏本身。抽象网络层提供了一种更好的方式，将游戏与网络类分离。

为了在客户端和服务器之间传递数据，你将使用一个简单的序列化协议。传递的消息将是简单的文本消息。第一行将包含一个带有有效负载大小的头部。有效负载是实际发送的消息。有效负载包含棋盘状态、当前玩家以及一个命令，用于通知客户端应用程序应处于什么状态。

客户端和服务器将使用一个小型有限状态机（FSM）来控制程序的当前状态。有关有限状态机的更多详细信息，请参见[`https://en.wikipedia.org/wiki/Finite-state_machine`](https://en.wikipedia.org/wiki/Finite-state_machine)。

井字棋游戏将允许一名玩家充当服务器，并允许另一名玩家连接。运行服务器的玩家也将通过网络连接，但这对于玩家来说是透明的。

游戏开始时，玩家会看到标题页面，如图 4-10 所示。它包含两个选项——启动或加入服务器。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig10_HTML.jpg](img/504537_1_En_4_Fig10_HTML.jpg)

图 4-10：显示“启动服务器”、“加入”和 IP 地址控件的标题屏幕

当服务器启动时，会自动创建一个客户端并加入服务器。第一个加入的客户端始终是 X。第二个客户端将是另一台设备上运行的另一个玩家。当第二个客户端加入时，游戏开始，X 进行第一步。然后是 O，依此类推，直到游戏结束。当另一个玩家正在选择其网格方格时，无法点击方格。

客户端上的每个单元格或按钮点击都会向服务器发送一条消息。这将导致一条消息被发送回所有客户端。

客户端只能向服务器发送命令，服务器只能向客户端发送更新。图 4-11 展示了一个客户端的循环，但在实际应用中，更新将发送给两个客户端。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig11_HTML.jpg](img/504537_1_En_4_Fig11_HTML.jpg)

图 4-11：客户端发送命令，服务器向每个客户端广播更新后的棋盘、游戏状态和当前玩家

### 入门文件

一个如此规模的项目需要一些前期工作。本章及其他章节的源代码可通过本书的产品页面在 GitHub 上获取，地址为[`https://www.apress.com/us/book/9781484273579`](https://www.apress.com/us/book/9781484273579)。

#### 开始使用

该项目使用 Canvas 和 UI 控件来构建游戏及其各种状态。要创建入门项目，请按照以下步骤操作：

1.  在 Unity 中创建一个名为`Tic-Tac-Toe`的新 2D 项目。

2.  从本书的 GitHub 仓库下载`tictactoe-starter.unitypackage`文件。

3.  双击该包以将其安装到打开的项目中。

你现在应该有一个名为`StartHere`的场景和资产列表，如图 4-12 所示。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig12_HTML.jpg](img/504537_1_En_4_Fig12_HTML.jpg)

图 4-12：导入`tictactoe-starter.unitypackage`后的项目层次结构

### 游戏架构

游戏使用 Unity 提供的 Canvas/UI `MonoBehaviours`来创建一系列嵌套在`TicTacToeUI`游戏对象下的面板：

*   `Title` – 一个包含“启动服务器”和“加入”按钮的面板

*   `WaitForOpponent` – 当服务器等待对手加入时显示的面板

*   `WaitForServer` – 当客户端连接到服务器时显示的面板

*   `Error` – 用于向玩家显示错误消息（如“未找到服务器”）的面板

*   `Play` – 显示井字棋棋盘并允许玩家相互交互的面板

目前缺少的是游戏的网络部分，这是你需要的！你还需要一种将 UI 与网络连接起来的方法。

#### 客户端

井字棋游戏采用客户端-服务器模型构建。图 4-13 展示了游戏客户端使用的一些类，以及它们如何在内部相互通信以及与服务器通信。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig13_HTML.jpg](img/504537_1_En_4_Fig13_HTML.jpg)

图 4-13

`TicTacToeClientBehaviour` 类及其与 UI 的内部通信方式，以及通过 `TcpClient` 与服务器之间的通信方式

`TicTacToeClientBehaviour` 提供了 UI（游戏网格和按钮）与网络通信之间的粘合代码。

尽管客户端处理事件，但它不会直接响应这些事件，而是等待服务器对操作的确认。这确保了游戏状态的完整性。

每当玩家点击 UI 中的按钮时，该操作会被转换为一个事件。`TicTacToeClientBehaviour` 上的事件处理器会调用 `TicTacToeClient` 的一个方法，该方法进而向服务器发送一条消息。当从服务器接收到消息时，这些消息会被放入一个队列，并在 `TicTacToeClientBehaviour` 的 `Update()` 方法中逐一处理。这些消息会更新游戏的视觉状态，从而完成一个循环。

> **注意：** 永远不要信任客户端！在服务器上确认所有操作，以确保游戏公平进行。

##### 客户端事件

`TicTacToeClientBehaviour` 订阅了 `BoardController` 类公开的三个事件：

*   `CellClicked` – 当玩家点击井字棋网格中的单元格时触发

*   `PlayAgainClicked` – 当玩家点击“再玩一次”按钮时触发

*   `ReturnToTitleClick` – 当玩家点击“返回标题”按钮时触发

在每种情况下，事件处理器都会调用 `TicTacToeClient` 上的方法，这些方法将向服务器发送一条消息。在这些事件处理器中不会执行任何 UI 更新。

要连接到服务器，将创建一个新的游戏对象，并将 `TicTacToeClientBehaviour` 组件附加到该对象上。

> **注意：** 整个应用程序将使用标准的 .Net 事件来解耦各个类。在网络端，这些事件将用于在收到消息时通知订阅者。

##### TicTacToeClient

`TicTacToeClient` 为 `TicTacToeClientBehaviour` 提供了多项服务：

*   处理向服务器发送消息。向 `TicTacToeClientBehaviour` 公开了发送这些消息的方法，使其无需明确知道如何格式化消息。

*   处理来自服务器的传入消息。

*   提供事件处理器，`TicTacToeClientBehaviour` 可以订阅这些处理器来开始游戏、切换活动玩家、显示获胜者屏幕以及退出返回标题界面。

`TicTacToeClient` 包含一个 `NetworkClient` 类的实例。该类将提供底层的网络访问。

##### NetworkClient

`NetworkClient` 类将 .Net 的 `TcpClient` 类和一个缓冲区封装到一个单独的类中。这使得与客户端之间的数据接收和传输更加容易。在内部，有一个 `MessageBuffer` 类，用于存储从服务器接收的大消息。一旦接收到完整的消息，任何订阅了 `MessageReceived` 事件的订阅者都会收到通知。

需要注意的是，任何接收到的消息都将位于非主线程的线程上。必须有一种方法将消息从远程机器发送到主线程。在游戏中，这将通过一个非常简单的消息队列来实现。

##### 消息队列

`TicTacToeClientBehaviour` 的核心部分是消息队列。使用 `TcpClient` 的 `BeginRead()` 异步方法接收到的消息不在主线程上接收。为了将它们放到主线程上，我们将采用一个使用操作的简单消息队列。代码清单 4-32 展示了使用 `Queue<T>` 类实现的一个简单消息队列，并演示了将项目放入队列、取出并逐一执行的过程。

```
var _actions = new Queue();
// 将一个操作放入队列
Action action = () => print("你好！");
lock (_actions)
{
_actions.Enqueue(action);
}
// 循环处理队列中的操作，
// 一次执行一个
lock(_actions)
{
while (_actions.Count > 0)
{
_actions.Dequeue().Invoke();
}
}
```

代码清单 4-32  

实现一个简单的消息队列

每次与队列交互时，都必须锁定它。这可以防止在入队/出队操作时其他线程访问消息队列。

> **注意：** 使用 `lock()` 模式来确保其他线程不能同时访问数据。

### 服务器

`TicTacToeServer` 基于 `NetworkServer<T>` 类，该类包含一个 `TcpListener` 实例。`TicTacToeServer` 类处理网络流量，而 `TicTacToeGameServer` 类充当网络流量（入站和出站）与游戏逻辑之间的桥梁。图 4-14 展示了服务器类如何在内部以及向连接的客户端传递消息。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig14_HTML.jpg](img/504537_1_En_4_Fig14_HTML.jpg)

图 4-14

游戏服务器部分使用的类之间的关系

`AppController` 类继承自 `MonoBehaviour`，并包含指向 `PanelController` 的链接；它处理用户与标题屏幕的交互，其中包括“加入”和“启动服务器”按钮的事件处理器。

`NetworkServer<T>` 类包含一个 `TcpListener` 实例，并使用 `NetworkClientCollection` 类维护一个客户端列表。每当有客户端连接时，就会触发一个事件。该类还可以限制可以连接的最大客户端数量。你将在本应用程序中使用此功能，因为只有两个人可以玩井字棋。该类是泛型的，因为当收到消息时，它会被反序列化为正确的类/结构体实例。

### 序列化

为了最大限度地减少序列化/反序列化过程中的错误，将创建一个名为 `GameSerialization` 的工厂类。该类将包含以正确格式生成消息的函数，并提供将字节数组反序列化为消息的方法。

消息类为 `GameMessage`，包含三个字段：

- `messageType` – 一个枚举，表示所传递消息的类型

- `playerId (int)` – 当前活跃的玩家

- `boardState (int[])` – 一个整数值数组，表示棋盘当前状态。这意味着该数组中始终有九个值；每个格子对应一个值

`boardState` 中的每个格子将包含三种可能值之一：

- `0` – 格子未被占用

- `1` – 格子中放置了 X

- `2` – 格子中放置了 O

从服务器发送到客户端的消息将始终包含游戏的当前状态。

从客户端发送到服务器的消息将为服务器提供玩家 ID（可在服务器端进行验证）；如果 `messageType` 为 `MessageType.ClientMakeMove`，则 `boardState` 值包含一个仅含单个整数的数组，该整数表示移动。从客户端到服务器的所有其他消息将包含一个仅含单个 0（零）的数组，因为这些命令不需要额外信息。

有效载荷格式使用简单的冒号分隔列表，格式如下：

```
messageType:playerId:gridState
```

其中 `messageType` 是正在传输的消息类型，`playerId` 是控制棋盘的玩家 ID（1 – 第一位玩家，2 – 第二位玩家），`gridState` 是一个逗号分隔的值列表，表示棋盘状态。例如，以下消息将让客户端知道轮到谁了，同时指示棋盘状态。棋盘左上角被 X（玩家 1）占据：

```
Size: 38
ServerTogglePlayer:2:1,0,0,0,0,0,0,0,0
```

请注意，整个消息包含头部。头部将被剥离，反序列化器将单独读取有效载荷。

### NetLib 类

为了将网络代码与井字棋游戏的主要逻辑分离，你将围绕 `TcpClient` 和 `TcpListener` 创建一些包装类。这些类将为你提供通过网络传递消息以及维护客户端连接的方法。请按照以下说明为新的 NetLib 类创建脚本文件：

1.  在 `Scripts/NetLib` 文件夹中创建一个名为 `MessageBuffer` 的新 C# 脚本文件。

2.  在 `Scripts/NetLib` 文件夹中创建一个名为 `NetworkClient` 的新 C# 脚本文件。

3.  在 `Scripts/NetLib` 文件夹中创建一个名为 `NetworkClientConnection` 的新 C# 脚本文件。

4.  在 `Scripts/NetLib` 文件夹中创建一个名为 `NetworkServer` 的新 C# 脚本文件。

5.  在 `NetLib` 文件夹内创建一个名为 `Events` 的新文件夹。

6.  在 `Scripts/NetLib/Events` 文件夹中创建一个名为 `MessageReceivedEventArgs` 的新 C# 脚本文件。

7.  在 `Scripts/NetLib/Events` 文件夹中创建一个名为 `NetworkClientEventArgs` 的新 C# 脚本文件。

8.  在 `Scripts/NetLib/Events` 文件夹中创建一个名为 `PayloadEventArgs` 的新 C# 脚本文件。

创建完所有这些文件后，你的 `NetLib` 文件夹内应具有如图 4-15 所示的层次结构。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig15_HTML.jpg](img/504537_1_En_4_Fig15_HTML.jpg)

图 4-15 – 完成任务后的 NetLib 脚本层次结构

创建完所有这些文件后，就可以开始添加代码了。这些类已按逻辑划分，以便对其用途以及如何在此项目之外使用它们提供一些见解。

#### MessageBuffer 类

`MessageBuffer` 类位于 `NetLib` 文件夹中。它用于存储来自远程设备的大型传入消息。完成后，将设置 `IsComplete` 属性。清单 4-33 显示了 `MessageBuffer` 类的内容。打开 `MessageBuffer.cs` 文件，并将其内容替换为清单 4-33 中的代码。

```
using System;
public class MessageBuffer
{
    private int _currentOffset;
    public byte[] Buffer { get; }
    public bool IsComplete => _currentOffset == Buffer.Length;
    public int Length => Buffer.Length;
    public MessageBuffer(int size)
    {
        Buffer = new byte[size];
    }
    public void Append(byte[] source, int length = -1)
    {
        var len = length > 0 ? length : source.Length;
        Array.Copy(source, 0, Buffer, _currentOffset, len);
        _currentOffset += len;
    }
}
```

清单 4-33 – `MessageBuffer` 类

当收到消息时，应通知订阅者。`MessageReceivedEventArgs` 将与事件处理程序一起使用，为订阅者提供所需信息。清单 4-34 包含 `MessageReceivedEventArgs` 类的内容。打开 `NetLib/Events/MessageReceivedEventArgs` 脚本文件，并将其内容替换为清单 4-34 中的代码。

```
using System;
public class MessageReceivedEventArgs : EventArgs
{
    public byte[] Data { get; }
    public MessageReceivedEventArgs(byte[] data, int length)
    {
        Data = new byte[length];
        Array.Copy(data, Data, length);
    }
}
```

清单 4-34 – `MessageReceivedEventArgs` 类

#### NetworkClient 类

`NetworkClient` 类由客户端（毫不意外！）和服务器使用，以实现客户端和服务器之间的双向通信。它包含一个 `TcpClient` 实例以提供网络功能，以及一个 `MessageBuffer` 以保存较大的消息。

它基于一个简单的基于文本的协议，该协议包含一个描述有效载荷大小的头部和有效载荷本身。头部和有效载荷由单个 `\n`（换行符）分隔。

头部的格式如下：

```
Size: size-of-header
```

其中 `size-of-header` 是一个整数，表示有效载荷的字节长度。假设传入的消息格式正确。为简单起见，没有错误检查，这可以在以后添加。

当消息完全接收后，将触发 `MessageReceived` 事件。这使用了你之前创建的 `MessageReceivedEventArgs` 类。

清单 4-35 包含 `NetworkClient` 的完整代码。打开 `NetLib` 文件夹中的 `NetworkClient` 脚本文件，并将其替换为以下代码。

```csharp
using System;
using System.Net.Sockets;
using System.Text;
using System.Text.RegularExpressions;

public class NetworkClient
{
    public const int DefaultBufferSize = 4096;
    private readonly byte[] _buffer;
    private TcpClient _client;
    private MessageBuffer _store;

    private bool ClientCanRead
    {
        get
        {
            return _client != null &&
                   _client.Connected &&
                   _client.GetStream().CanRead;
        }
    }

    private bool ClientCanWrite
    {
        get
        {
            return _client != null &&
                   _client.Connected &&
                   _client.GetStream().CanWrite;
        }
    }

    public event EventHandler MessageReceived;

    public NetworkClient(TcpClient client, int bufferSize = DefaultBufferSize)
    {
        _client = client;
        _buffer = new byte[bufferSize];
        _client.GetStream().BeginRead(_buffer, 0, _buffer.Length, Remote_ReceivedMessage, null);
    }

    public NetworkClient(int bufferSize = DefaultBufferSize)
    {
        _buffer = new byte[bufferSize];
        _client = new TcpClient(AddressFamily.InterNetwork);
        _client.GetStream().BeginRead(_buffer, 0, _buffer.Length, Remote_ReceivedMessage, null);
    }

    public void Close()
    {
        _client.Close();
        _client.Dispose();
        _client = null;
    }

    public void Send(byte[] message)
    {
        if (!ClientCanWrite)
        {
            return;
        }

        var header = $"Size: {message.Length}\n";
        var headerBytes = Encoding.ASCII.GetBytes(header);
        var fullMessage = new byte[message.Length + header.Length];
        Array.Copy(headerBytes, fullMessage, headerBytes.Length);
        Array.Copy(message, 0, fullMessage, headerBytes.Length, message.Length);
        _client.GetStream().BeginWrite(fullMessage, 0, fullMessage.Length, Write_Callback, null);
    }

    private void Remote_ReceivedMessage(IAsyncResult ar)
    {
        if (ar.IsCompleted && ClientCanRead)
        {
            var bytesReceived = _client.GetStream().EndRead(ar);
            if (bytesReceived > 0)
            {
                if (_store != null)
                {
                    AppendToStore(bytesReceived);
                }
                else
                {
                    ReadBuffer(bytesReceived);
                }
                Array.Clear(_buffer, 0, _buffer.Length);
                _client.GetStream().BeginRead(_buffer, 0, _buffer.Length, Remote_ReceivedMessage, null);
            }
        }
    }

    private void ReadBuffer(int bytesReceived)
    {
        var text = Encoding.ASCII.GetString(_buffer, 0, bytesReceived);
        var sizeMatch = new Regex("^[S|s]ize:\\s");
        var match = sizeMatch.Match(text);
        if (match.Success)
        {
            var startOfLength = match.Index + match.Length;
            var endOfLine = text.IndexOf('\n', startOfLength);
            var lengthStr = text.Substring(startOfLength, endOfLine - startOfLength);
            var length = int.Parse(lengthStr);
            var payloadSoFar = text.Substring(endOfLine + 1, text.Length - (endOfLine + 1));
            var payload = Encoding.ASCII.GetBytes(payloadSoFar);
            if (payloadSoFar.Length == length)
            {
                var args = new MessageReceivedEventArgs(payload, payload.Length);
                MessageReceived?.Invoke(this, args);
            }
            else
            {
                _store = new MessageBuffer(length);
                _store.Append(payload);
            }
        }
    }

    private void AppendToStore(int bytesReceived)
    {
        _store.Append(_buffer, bytesReceived);
        if (_store.IsComplete)
        {
            var args = new MessageReceivedEventArgs(_store.Buffer, _store.Length);
            MessageReceived?.Invoke(this, args);
            _store = null;
        }
    }

    private void Write_Callback(IAsyncResult ar)
    {
        if (ar.IsCompleted)
        {
            _client.GetStream().EndWrite(ar);
        }
    }
}
```

**列表 4-35** `NetworkClient` 类

> **注意：** 在输入代码时，别忘了保存文件！

在服务器端，客户端被存储在一个 `NetworkClientCollection` 类中。该类将客户端集中管理，并提供一个单一的 `MessageReceived` 事件处理程序，供订阅者挂钩。订阅者还会收到发送消息的 `NetworkClient` 实例。

打开 `NetLib` 文件夹中的 `NetworkClientCollection`，将其替换为列表 4-36 中的代码。

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

public class NetworkClientCollection : IEnumerable
{
    private readonly List _clients = new List();

    public int Count => _clients.Count;
    public event EventHandler MessageReceived;

    public void Add(NetworkClient client)
    {
        _clients.Add(client);
        client.MessageReceived += Client_MessageReceived;
    }

    public IEnumerator GetEnumerator()
    {
        return _clients.GetEnumerator();
    }

    public void DisconnectAll()
    {
        foreach (var client in _clients)
        {
            client.Close();
        }
        _clients.Clear();
    }

    private void Client_MessageReceived(object sender, MessageReceivedEventArgs e)
    {
        MessageReceived?.Invoke(sender, e);
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }
}
```

**列表 4-36** `NetworkClientCollection` 类

### `NetworkServer`

`NetworkServer` 类位于 `NetLib` 文件夹中；它负责处理传入的连接，并维护一个已连接客户端的列表。允许连接的最大客户端数量可在运行时设置。`NetworkServer` 是 `TcpListener` 类的封装器。它为订阅者提供了四个事件：

- `ClientConnected` – 每当有客户端连接时，通知订阅者。
- `ConnectionOverflow` – 当客户端尝试连接但已超过最大连接数时，通知订阅者。
- `PayloadReceived` – 当从某个客户端接收到有效负载时，通知订阅者。
- `ClientListFull` – 当已连接客户端数量达到最大值时触发。该事件在当前客户端连接且已连接客户端数等于最大允许值时触发。

`NetworkServer` 类是一个抽象类。每个游戏需要提供自己的子类，并实现一个方法 `CreatePayload()`。子类可以选择性地重写 `OnClientConnected()` 方法。

在创建 `NetworkServer` 类之前，你需要先创建剩余的两个事件参数类——`NetworkClientEventArgs` 和 `PayloadEventArgs`。

打开 `NetLib`/`Events` 文件夹中的 `NetworkClientEventArgs` 脚本文件。将现有代码替换为列表 4-37 中的内容。保存文件。

```csharp
using System;

public class NetworkClientEventArgs : EventArgs
{
    public NetworkClient { get; }

    public NetworkClientEventArgs(NetworkClient networkClient)
    {
        NetworkClient = networkClient;
    }
}
```

**列表 4-37** `NetworkClientEventArgs` 类

现在打开 `NetLib`/`Events` 文件夹中的 `PayloadEventArgs` 脚本文件。将现有代码替换为列表 4-38 中的内容。保存文件。

```csharp
public class PayloadEventArgs
{
    public T Payload { get; }

    public PayloadEventArgs(T payload)
    {
        Payload = payload;
    }
}
```

**列表 4-38** `PayloadEventArgs` 类

完成这两个类之后，你现在可以完成 `NetworkServer` 类了。它是一个泛型类，接受一个表示有效负载的类型。对于本游戏而言，该类型将是 `GameMessage` 类。稍后你会看到，`TicTacToeServer` 继承了 `NetworkServer` 并提供了这个泛型参数。

打开位于 `NetLib` 文件夹中的 `NetworkServer` 脚本文件。将该文件的内容替换为列表 4-39 中的代码，并保存文件。

```csharp
using System;
using System.Net;
using System.Net.Sockets;

public abstract class NetworkServer
{
    private readonly NetworkClientCollection _clients = new NetworkClientCollection();
    private readonly TcpListener _listener;
    private readonly int _maxConnections;

    public event EventHandler ClientConnected;
    public event EventHandler ConnectionOverflow;
    public event EventHandler<PayloadEventArgs> PayloadReceived;
    public event EventHandler ClientListFull;

    public NetworkServer(int port, int maxConnections = 16)
    {
        _listener = new TcpListener(IPAddress.Any, port);
        _maxConnections = maxConnections;
        _clients.MessageReceived += Client_MessageReceived;
    }

    public void Start()
    {
        _listener.Start();
        _listener.BeginAcceptTcpClient(Listener_ClientConnected, null);
    }

    public void Stop()
    {
        _clients.DisconnectAll();
        _listener.Stop();
    }

    private void Listener_ClientConnected(IAsyncResult ar)
    {
        if (ar.IsCompleted)
        {
            var client = _listener.EndAcceptTcpClient(ar);
            var networkClient = new NetworkClient(client);

            if (_clients.Count == _maxConnections)
            {
                ConnectionOverflow?.Invoke(this, new NetworkClientEventArgs(networkClient));
            }
            else
            {
                _clients.Add(networkClient);
                OnClientConnected(networkClient);

                if (_clients.Count == _maxConnections)
                {
                    ClientListFull?.Invoke(this, EventArgs.Empty);
                }
                else
                {
                    _listener.BeginAcceptTcpClient(Listener_ClientConnected, null);
                }
            }
        }
    }

    private void Client_MessageReceived(object sender, MessageReceivedEventArgs e)
    {
        var payload = CreatePayload(e.Data);
        PayloadReceived?.Invoke(sender, new PayloadEventArgs(payload));
    }

    protected abstract T CreatePayload(byte[] message);

    protected void Broadcast(byte[] message)
    {
        foreach (var c in _clients)
        {
            c.Send(message);
        }
    }

    protected virtual void OnClientConnected(NetworkClient networkClient)
    {
        ClientConnected?.Invoke(this, new NetworkClientEventArgs(networkClient));
    }
}
```

*列表 4-39：`NetworkServer` 抽象类*

### 客户端与服务器类

你刚刚添加到 `NetLib` 中的这些类具有足够的通用性，几乎可以在任何项目中使用。它们提供了一种轻量级的基于 TCP 的协议（小头部和有效载荷），易于使用。但为了获得本游戏所需的功能，你必须构建位于其之上的游戏专用类。

请按照以下说明构建你需要的类。创建脚本文件后，即可开始填充它们。

1.  在 `Scripts` 文件夹中创建一个名为 `TicTacToeNetworking` 的新文件夹。

2.  在 `Scripts/TicTacToeNetworking` 中创建一个名为 `Events` 的新文件夹。

3.  在 `Scripts/TicTacToeNetworking/Events` 中创建一个名为 `GameMessageEventArgs` 的新 C# 脚本文件。

4.  在 `Scripts/TicTacToeNetworking` 中创建一个名为 `GameMessage` 的新 C# 脚本文件。

5.  在 `Scripts/TicTacToeNetworking` 中创建一个名为 `GameSerialization` 的新 C# 脚本文件。

6.  在 `Scripts/TicTacToeNetworking` 中创建一个名为 `MessageType` 的新 C# 脚本文件。

7.  在 `Scripts/TicTacToeNetworking` 中创建一个名为 `TicTacToeClient` 的新 C# 脚本文件。

8.  在 `Scripts/TicTacToeNetworking` 中创建一个名为 `TicTacToeClientBehaviour` 的新 C# 脚本文件。

9.  在 `Scripts/TicTacToeNetworking` 中创建一个名为 `TicTacToeGameServer` 的新 C# 脚本文件。

10. 在 `Scripts/TicTacToeNetworking` 中创建一个名为 `TicTacToeServer` 的新 C# 脚本文件。

11. 在 `Scripts/UI` 中创建一个名为 `AppController` 的新 C# 脚本文件。

#### 消息

游戏消息通过标准的 .NET 事件处理程序在类之间发送。每个 `GameMessage` 包含三个元素：

- 消息类型，即 `MessageType` 中的枚举值

- 玩家 ID

- 井字棋网格的状态，以整数数组表示

打开 `MessageType` 脚本文件。用列表 4-40 替换该文件的内容并保存。

```csharp
public enum MessageType
{
    ServerStartGame,
    ServerTogglePlayer,
    ServerShowPodium,
    ClientMakeMove,
    ClientPlayAgain,
    ClientQuit
}
```

*列表 4-40：`MessageType` 枚举*

打开 `GameMessage` 脚本文件。用列表 4-41 替换 `GameMessage` 脚本文件的内容并保存。

```csharp
public struct GameMessage
{
    public MessageType messageType;
    public int playerId;
    public int[] boardState;
}
```

*列表 4-41：`GameMessage` 结构体*

`GameMessage` 实例通过一个发出 `GameMessageEventArgs` 实例的 `EventHandler` 进行传递。打开 `GameMessageEventArgs` 脚本文件。用列表 4-42 替换该文件的内容。

```csharp
using System;

public class GameMessageEventArgs : EventArgs
{
    public GameMessage Message { get; }

    public GameMessageEventArgs(GameMessage message)
    {
        Message = message;
    }
}
```

*列表 4-42：`GameMessageEventArgs`*

为了更轻松地将游戏消息序列化为字节数组以及从字节数组反序列化为 `GameMessage` 实例，需要创建一个名为 `GameSerialization` 的工厂类。打开 `GameSerialization` 脚本文件，并用列表 4-43 替换该文件的内容。不要忘记保存你到目前为止所做的工作。

```csharp
using System;
using System.Linq;
using System.Text;

public static class GameSerialization
{
    public static byte[] CreateMove(int playerId, int cellIndex)
    {
        return CreateMessage(playerId, MessageType.ClientMakeMove, new int[1] { cellIndex });
    }

    public static byte[] CreatePlayAgain()
    {
        return CreateMessage(0, MessageType.ClientPlayAgain);
    }

    public static byte[] CreateClientQuit()
    {
        return CreateMessage(0, MessageType.ClientQuit);
    }

    public static byte[] CreatePodium(int currentPlayer, int[] boardState)
    {
        return CreateMessage(currentPlayer, MessageType.ServerShowPodium, boardState);
    }

    public static byte[] CreateMessage(int playerId, MessageType type, int[] boardState = null)
    {
        var state = boardState == null || boardState.Length == 0 ? new int[1] { 0 } : boardState;
        var message = new GameMessage
        {
            boardState = state,
            messageType = type,
            playerId = playerId
        };
        return ToBytes(message);
    }

    public static GameMessage FromBytes(byte[] message)
    {
        var str = Encoding.ASCII.GetString(message);
        var split = str.Split(":".ToCharArray());
        var messageType = (MessageType)Enum.Parse(typeof(MessageType), split[0]);
        var playerId = int.Parse(split[1]);
        var payload = split[2].Split(',').Select(int.Parse);
        return new GameMessage
        {
            boardState = payload.ToArray(),
            messageType = messageType,
            playerId = playerId
        };
    }

    public static byte[] ToBytes(GameMessage message)
    {
        var str = $"{message.messageType}:{message.playerId}:{string.Join(",", message.boardState)}";
        return Encoding.ASCII.GetBytes(str);
    }
}
```

*列表 4-43：`GameSerialization` 工厂类有助于序列化和反序列化 `GameMessage` 实例*

### 客户端类

游戏使用了两个客户端类——`TicTacToeClient` 和 `TicTacToeClientBehaviour`。

`TicTacToeClient` 是 `NetworkClient` 的封装类，并公开了多个可供订阅者挂钩的事件。当从服务器收到消息时，会触发这些事件：

- `StartGame` – 服务器已指示游戏开始

- `TogglePlayer` – 当前活动玩家已变更

- `ShowPodium` – 显示获胜者领奖台

- `ReturnToTitle` – 游戏应返回标题画面

`TicTacToeClientBehaviour` 在主持游戏的玩家启动服务器或远程玩家加入服务器时创建。它使用 `TicTacToeClient` 上的方法向服务器发送消息。

打开 `TicTacToeClient` 脚本文件，并将其内容替换为代码清单 4-44 中所示的代码。

```
using System;
public class TicTacToeClient
{
    private readonly NetworkClient _client;
    public event EventHandler StartGame;
    public event EventHandler TogglePlayer;
    public event EventHandler ShowPodium;
    public event EventHandler ReturnToTitle;
    public TicTacToeClient(NetworkClient client)
    {
        _client = client;
        _client.MessageReceived += MessageReceived;
    }
    public void PlayAgain()
    {
        _client.Send(GameSerialization.CreatePlayAgain());
    }
    public void ReturnToLobby()
    {
        _client.Send(GameSerialization.CreateClientQuit());
    }
    public void MakeMove(int index)
    {
        _client.Send(GameSerialization.CreateMove(0, index));
    }
    public void Cleanup()
    {
        _client.MessageReceived -= MessageReceived;
    }
    private void MessageReceived(object sender, MessageReceivedEventArgs e)
    {
        var data = new byte[e.Data.Length];
        Array.Copy(e.Data, data, e.Data.Length);
        var message = GameSerialization.FromBytes(data);
        switch (message.messageType)
        {
            case MessageType.ServerStartGame:
                StartGame?.Invoke(this, new GameMessageEventArgs(message));
                break;
            case MessageType.ServerTogglePlayer:
                TogglePlayer?.Invoke(this, new GameMessageEventArgs(message));
                break;
            case MessageType.ServerShowPodium:
                ShowPodium?.Invoke(this, new GameMessageEventArgs(message));
                break;
            case MessageType.ClientQuit:
                ReturnToTitle?.Invoke(this, EventArgs.Empty);
                break;
        }
    }
}
```

代码清单 4-44 `TicTacToeClient` 脚本文件

打开 `TicTacToeClientBehaviour` 脚本文件，并将其内容替换为代码清单 4-45 中所示的代码。此类将在 `AppController` 类中实例化。

```
using System;
using System.Collections.Generic;
using System.Net.Sockets;
using UnityEngine;
public class TicTacToeClientBehaviour : MonoBehaviour
{
    private int _playerID;
    private NetworkClient _networkClient;
    private TicTacToeClient _client;
    public AppController _app;
    public BoardController _board;
    private Queue _actions;
    void Awake()
    {
        _actions = new Queue();
    }
    void Update()
    {
        lock(_actions)
        {
            while (_actions.Count > 0)
            {
                _actions.Dequeue().Invoke();
            }
        }
    }
    private void OnDestroy()
    {
        lock (_actions)
        {
            _actions.Clear();
        }
        _client.ShowPodium -= Client_ShowPodium;
        _client.StartGame -= Client_StartGame;
        _client.TogglePlayer -= Client_TogglePlayer;
        _client.ReturnToTitle -= Client_ReturnToTitle;
        _board.CellClicked -= BoardCell_Clicked;
        _board.PlayAgainClicked -= PlayAgain_Clicked;
        _board.ReturnToTitleClicked -= ReturnToTitle_Clicked;
        _client.Cleanup();
    }
    public void Connect(TcpClient tcpClient)
    {
        _networkClient = new NetworkClient(tcpClient);
        _client = new TicTacToeClient(_networkClient);
        _client.ShowPodium += Client_ShowPodium;
        _client.StartGame += Client_StartGame;
        _client.TogglePlayer += Client_TogglePlayer;
        _client.ReturnToTitle += Client_ReturnToTitle;
        _board.CellClicked += BoardCell_Clicked;
        _board.PlayAgainClicked += PlayAgain_Clicked;
        _board.ReturnToTitleClicked += ReturnToTitle_Clicked;
    }
    private void Client_ReturnToTitle(object sender, EventArgs e)
    {
        Action action = () => _app.StopServer();
        lock (_actions)
        {
            _actions.Enqueue(action);
        }
    }
    private void ReturnToTitle_Clicked(object sender, EventArgs e)
    {
        _client.ReturnToLobby();
    }
    private void PlayAgain_Clicked(object sender, EventArgs e)
    {
        _client.PlayAgain();
    }
    private void BoardCell_Clicked(object sender, CellClickedEventArgs e)
    {
        _client.MakeMove(e.CellIndex);
    }
    private void Client_TogglePlayer(object sender, GameMessageEventArgs e)
    {
        lock (_actions)
        {
            _actions.Enqueue(() =>
            {
                _board.ToggleCellButtons(_playerID == e.Message.playerId);
                _board.UpdateBoard(e.Message.boardState);
            });
        }
    }
    private void Client_StartGame(object sender, GameMessageEventArgs e)
    {
        Action action = () =>
        {
            _playerID = e.Message.playerId 
            {
                _board.UpdateBoard(e.Message.boardState);
                _board.ToggleCellButtons(false);
                _board.ToggleActionButtons(true);
                _board.BoardWinner(e.Message.playerId);
            };
            lock (_actions)
            {
                _actions.Enqueue(action);
            }
        }
    }
}
```

代码清单 4-45 `TicTacToeClientBehaviour` 类

**注意**

由于 `TicTacToeClientBehaviour` 提供了网络消息与 UI 之间的连接，因此必须使用消息队列在主线程上处理这些消息。

### 服务器类

有两个服务器类——`TicTacToeServer`是网络组件，`TicTacToeGameServer`是将网络代码与井字棋游戏引擎对接的部分。`TicTacToeGameEngine`类不需要知道它正在运行一个联网的井字棋游戏。`TicTacToeGameServer`提供了一些代码来桥接来自客户端和游戏的动作。

`TicTacToeServer`继承自`NetworkServer`，并为其提供泛型参数——`GameMessage`，这是你之前声明的结构体。打开`TicTacToeServer`脚本文件，并将其替换为清单 4-46 中的代码。

```csharp
using System.Collections.Generic;
public class TicTacToeServer : NetworkServer
{
private readonly List _players = new List();
public TicTacToeServer(int port)
: base(port, 2)
{
}
public void StartGame()
{
SetCurrentPlayer(1, new int[9], MessageType.ServerStartGame);
}
public void QuitToTitle()
{
_players.ForEach((p) => p.Send(GameSerialization.CreateClientQuit()));
}
public void SetCurrentPlayer(int currentPlayer, int[] boardState, MessageType type = MessageType.ServerTogglePlayer)
{
for (int i = 0; i < _players.Count; i++)
{
var player = (i + 1 == currentPlayer) ? currentPlayer : -1;
var message = GameSerialization
.CreateMessage(player, type, boardState);
_players[i].Send(message);
}
}
public bool IsCurrentPlayer(NetworkClient client, int currentPlayer)
{
return (_players.IndexOf(client) + 1) == currentPlayer;
}
public void ShowPodium(int currentPlayer, int[] cells)
{
Broadcast(GameSerialization.CreatePodium(currentPlayer, cells));
}
protected override GameMessage CreatePayload(byte[] message)
{
return GameSerialization.FromBytes(message);
}
protected override void OnClientConnected(NetworkClient networkClient)
{
base.OnClientConnected(networkClient);
_players.Add(networkClient);
}
}
```

清单 4-46 `TicTacToeServer` 类

正如你所注意到的，这些是封装网络调用的方法。`TicTacToeGameServer`使用这些方法与客户端交互。打开`TicTacToeGameServer`脚本文件，并将其内容替换为清单 4-47。保存文件。

```csharp
using System;
public class TicTacToeGameServer
{
private readonly TicTacToeServer _server;
private readonly TicTacToeGameEngine _engine;
public TicTacToeGameServer(TicTacToeServer server)
{
_server = server;
_server.PayloadReceived += Server_PayloadReceived;
_server.ClientListFull += StartTheRound;
_engine = new TicTacToeGameEngine();
}
private void StartTheRound(object sender, EventArgs e)
{
_engine.Reset();
_server.StartGame();
}
private void MakeMove(int[] boardState)
{
var cellIndex = boardState[0];
var state = _engine.MakeMove(cellIndex);
if (state == TicTacToeGameState.Podium)
{
_server.ShowPodium(_engine.Winner, _engine.Cells);
}
else
{
_server.SetCurrentPlayer(_engine.CurrentPlayer, _engine.Cells);
}
}
private void Server_PayloadReceived(object sender, PayloadEventArgs e)
{
var client = (NetworkClient)sender;
switch (_engine.State)
{
case TicTacToeGameState.Playing:
if (_server.IsCurrentPlayer(client, _engine.CurrentPlayer))
{
if (e.Payload.messageType == MessageType.ClientMakeMove)
{
MakeMove(e.Payload.boardState);
}
}
break;
case TicTacToeGameState.Podium:
if (e.Payload.messageType == MessageType.ClientPlayAgain)
{
StartTheRound(this, EventArgs.Empty);
}
else if (e.Payload.messageType == MessageType.ClientQuit)
{
_server.QuitToTitle();
}
break;
}
}
}
```

清单 4-47 `TicTacToeGameServer` 类

### AppController

最后一个类是`AppController`类。该类提供了用于创建游戏视觉效果的 UI 面板之间的链接，以及服务器和客户端的实例化。其主要功能是等待玩家点击“Start Server”或“Join”按钮。此操作将触发一系列事件，从而启动服务器并连接客户端，或者在“Join”的情况下，尝试加入一个服务器。

打开`AppController`脚本文件，并将其内容替换为清单 4-48。保存文件。

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Net;
using System.Net.Sockets;
using UnityEngine;
public class AppController : MonoBehaviour
{
public PanelController _panels;
private TicTacToeGameServer _gameController;
private TicTacToeServer _server;
private List _clients;
[Tooltip("The port number the Tic Tac Toe server is running")]
public int _port = 9021;
void Start()
{
_clients = new List();
_panels.GetPanel().StartServerClicked += StartServer;
_panels.GetPanel().JoinServerClicked += JoinServer;
_panels.GetPanel().CancelClicked += CancelServer;
}
private void OnDestroy()
{
_panels.GetPanel().StartServerClicked -= StartServer;
_panels.GetPanel().JoinServerClicked -= JoinServer;
}
private void ShowError(string error)
{
_panels.GetPanel()._text.text = error;
StartCoroutine(ShowErrorPanel());
}
private void JoinServer(object sender, EventArgs e)
{
CreateClient();
}
private void CancelServer(object sender, EventArgs e)
{
StopServer();
}
private void StartServer(object sender, EventArgs e)
{
if (_server == null)
{
_server = new TicTacToeServer(_port);
_gameController = new TicTacToeGameServer(_server);
_server.Start();
}
CreateClient(true);
_panels.ShowPanel(PanelType.StartServer);
}
public void StopServer()
{
_server?.Stop();
_gameController = null;
_server = null;
_panels.ShowPanel(PanelType.Title);
ClearClients();
}
private void ClearClients()
{
foreach (var c in _clients)
{
Destroy(c.gameObject);
}
_clients.Clear();
}
private void CreateClient(bool local = false)
{
var go = new GameObject("Client");
var client = go.AddComponent();
client._app = this;
client._board = FindObjectOfType();
var address = IPAddress.Parse("127.0.0.1");
if (!local)
{
var userEnteredAddress = _panels.GetPanel().ServerAddress;
address = GetAddress(userEnteredAddress);
}
if (address == IPAddress.None)
{
ShowError("Invalid IP Address!");
}
else
{
var tcpClient = new TcpClient();
tcpClient.Connect(address, _port);
client.Connect(tcpClient);
}
_clients.Add(client);
}
public IPAddress GetAddress(string ipAddress)
{
try
{
var address = IPAddress.Parse(ipAddress);
return address;
}
catch (FormatException)
{
return IPAddress.None;
}
}
private IEnumerator ShowErrorPanel(float duration = 3)
{
_panels.ShowPanel(PanelType.Error);
yield return new WaitForSeconds(duration);
_panels.ShowPanel(PanelType.Title);
}
}
```

清单 4-48 `AppController` 类

`CreateClient()` 方法在玩家本地运行服务器或远程连接时被调用。你需要知道服务器的 IP 地址。如果你在本地运行服务器，则使用默认的回环地址 `127.0.0.1`。

现在你已经有了这个类的代码，应该将其添加到场景中。按照以下说明将 `AppController` 添加到场景：

1.  在场景层级中，创建一个名为 `AppController` 的新 `GameObject`。

2.  将 `AppController` 脚本文件拖放到 `AppController` 游戏对象上。

3.  选中 `AppController` 对象后，将 `TicTacToeUI` 游戏对象拖放到 Inspector 中 `AppController` 的 `Panels` 字段。

你现在应该拥有如图 4-16 所示的对象层级结构。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig16_HTML.jpg](img/504537_1_En_4_Fig16_HTML.jpg)

**图 4-16** 创建 `AppController` 对象后的场景层级结构

选中后，`AppController` 对象的 Inspector 应如图 4-17 所示。你的位置数据可能不同，但应该有一个 `AppController` 脚本附加到该对象上。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig17_HTML.jpg](img/504537_1_En_4_Fig17_HTML.jpg)

图 4-17 显示附加到 `AppController` 游戏对象上的组件的 Inspector

现在所有代码都已编写完毕，是时候玩一局井字棋了！

### 运行游戏

为了调试游戏，你需要运行两个版本。为此，你必须构建一个游戏版本，并用它来连接到编辑器下运行的那个版本。

第一步是选择构建平台。选择 **文件** ➤ **构建设置** 以打开如图 4-18 所示的“构建设置”窗口。如果当前场景不在列表中，请单击“添加打开的场景”按钮。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig18_HTML.jpg](img/504537_1_En_4_Fig18_HTML.jpg)

图 4-18 “构建设置”窗口

选择 **PC、Mac 和 Linux 独立平台**，然后单击“构建”按钮。系统会提示你指定一个位置。然后构建将开始。

首先运行编辑器。这将充当游戏的服务端。你刚刚构建的应用程序将充当客户端。运行客户端。你可能需要使用 `Alt+Tab`（也称为“酷炫切换”）在运行的游戏和 Unity 编辑器之间切换焦点。

图 4-19 显示了在双显示器上运行的游戏布局。左侧是客户端，右侧是在 Unity 编辑器中运行的服务端。一旦应用程序并排放置，就很容易看到正在发生的事情并玩游戏。

![../images/504537_1_En_4_Chapter/504537_1_En_4_Fig19_HTML.jpg](img/504537_1_En_4_Fig19_HTML.jpg)

图 4-19 客户端和服务端在同一台机器上以并排窗口运行。左侧的客户端是一个独立的可执行文件，右侧显示在 Unity 编辑器内运行的服务端

请注意，点击网格后屏幕更新并不需要很长时间，即使更新是通过网络连接进行的。这是因为客户端和服务端都在同一台机器上运行，使用的是回环地址 `127.0.0.1`。即使在局域网内进行游戏，你也不应该看到明显的延迟。

如果遇到任何问题，可以尝试以下几个故障排除点：

*   更改服务端的端口号。可以通过更改`AppController`游戏对象上的端口号字段来实现。默认值为`9021`。

*   确保你的防火墙没有阻止你选择的端口。

*   检查各个类，确保所有内容都输入正确。

没有快速更改客户端端口号的方法，但我把这个留作练习，亲爱的读者！在给定的程序中，你需要更改端口号并重新编译。

## 总结

.Net 框架以`Socket`的形式提供了一个底层套接字连接类。它可以用于使用多种套接字类型（例如数据报和流）和协议（包括 TCP）建立连接。然而，在使用 TCP 时，使用更高级别的类`TcpClient`和`TcpListener`会更简单。

提供了同步（阻塞）和异步（非阻塞）方法来读取、写入和等待连接。使用非阻塞方法总是更好的选择。这确实意味着，为了完成操作，你还必须编写一个回调。这是避免游戏卡顿或完全冻结所付出的小小代价。

`TcpClient`使用`NetworkStream`来读写数据。例如，可以使用`BinaryWriter`写入数据，使用`BinaryReader`从该流中读取数据。使用`BeginWrite()`和`BeginRead()`方法通常更简单。这些方法允许传递一个状态对象，以便在回调中建立上下文。例如，当结束一次`write`操作时，状态对象就是执行该`write`操作的客户端。

读取或写入大量数据可能需要多次操作。这可以通过使用一个较小的接收缓冲区并填充一个较大的缓冲区来实现。你需要在协议中加入某种方式，告知接收方你打算发送的有效负载大小。

在本章末尾，你利用所学知识，使用`TcpClient`和`TcpListener`类创建了一个双人 TCP 版本的井字棋游戏。你使用了包装器来抽象客户端连接和服务端，使游戏代码更容易与底层网络代码交互。