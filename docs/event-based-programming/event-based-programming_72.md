# 第 12 章 案例研究 2：流水线化 HTTP 服务

**517**

**清单 12-4.** *VB .NET 中`CoordinatorConnectionPool`的实现*

```vb
Public Class CoordinatorConnectionPool

    Private idleConnectionMonitorThread As Thread

    Private pool As New Hashtable ' key is host address,
                                   ' value is ConnectionCoordinator

    Public Sub New()
        idleConnectionMonitorThread = New Thread(AddressOf RemoveIdleConnections)
        idleConnectionMonitorThread.IsBackground = True
        idleConnectionMonitorThread.Start()
    End Sub

    Sub RemoveIdleConnections()
        While True
            SyncLock(Me)
                DoRemoveIdleConnections()
            End SyncLock
            Thread.Sleep(10000) ' wait for 10 seconds
        End While
    End Sub

    Private Sub DoRemoveIdleConnections()
        ' Removing items from a collection during iteration
        ' is not allowed, so we create a clone of the original
        ' collection. We then iterate over the clone, but
        ' remove items from the original collection
        Dim clonedHashtable As Hashtable = DirectCast(pool.Clone(), Hashtable)
        For Each hostAddress As String In clonedHashtable.Keys
            Dim coordinator As CoordinatorConnection = _
                DirectCast(clonedHashtable(hostAddress), CoordinatorConnection)
            If coordinator.IsIdle Then
                pool.Remove(hostAddress)
                coordinator.Disconnect()
            End If
        Next
    End Sub

    Private rxTimeout As New TimeSpan(0, 0, 20) ' twenty seconds

    'get an existing connection or create a new one
    Public Function GetConnection(ByVal theHostAddress As String) As CoordinatorConnection
        Dim coordinator As CoordinatorConnection
        SyncLock(Me) 'don't let other threads in
            If pool.Contains(theHostAddress) Then
                coordinator = DirectCast(pool(theHostAddress), CoordinatorConnection)
            Else
                coordinator = New CoordinatorConnection(theHostAddress, rxTimeout)
                pool.Add(theHostAddress, coordinator)
            End If
        End SyncLock 'let other threads in
        Return coordinator
    End Function

End Class
```

**518**

`Coordinator`有两个重要职责，均与线程相关：

1. 创建一个线程来运行`RemoveIdleConnections`
2. 保护连接池免受并发更改

如果两个客户端同时调用`GetConnection`，或者`ConnectionPool.GetConnection`和`ConnectionPool.RemoveIdleConnections`同时被调用，则可能发生对池的并发更改。为确保并发调用被正确处理（即一次一个），请使用`Monitor`保护对`ConnectionPool`的调用。

## 连接团队

连接协调团队负责建立与远程服务器的连接、发送请求和获取响应的主要任务。当请求以流水线模式发送时（即在任何响应返回之前发送多个请求），连接协调团队还负责处理将响应与请求匹配的过程。图 12-9 显示了该团队的基本活动图。

连接协调团队由`CoordinatorConnection`领导，它处理所有线程逻辑。该团队的操作如下：`CoordinatorRequestHandler`从连接池获取一个`CoordinatorConnection`，并使用一个序列号调用`Coordinator`。`Coordinator`创建一个`HttpRequest`对象，并使用它向服务器发送请求。然后请求线程被阻塞，一个引用该线程的信号量被存储在`blockedRequests`集合中，使用序列号作为键。该信号量实际上是`ThreadSemaphore`类的对象。图 12-10 显示了类图。

当响应到达时，它包含一个序列号。然后检查`blockedRequests`集合中是否存在具有该序列号的`ThreadSemaphore`。响应线程随后将响应存储在`ThreadSemaphore`对象中，并解除请求线程的阻塞。

**519**

创建连接

等待响应

创建 HTTP 请求



### 使用序列号发送请求

获取响应的序列号

将线程添加到阻塞请求队列

查找请求线程

返回响应

**图 12-9.** *连接协调器团队的主要活动图* **ThreadSemaphore**

`requestEvent`

`sequenceNumber`

`request`

`response`

`inUse`

`startTime`

`+Wait()`

`+Signal()`

**图 12-10.** *用于同步请求和响应线程的类*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**520**

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

在请求线程和响应线程的交互中，`ThreadSemaphore`的两个字段尤为重要：`requestEvent`和`response`。前者是`ManualResetEvent`类型，这是一个用于阻塞和恢复请求线程的进程同步类。后者是`string`类型，由响应线程用于存储响应消息。当请求线程恢复时，被唤醒的`Send`方法从`ThreadSemaphore`中获取响应并返回给调用者。图 12-11 展示了连接协调器团队的类图。

**RequestQueue**

`+Add()`

`+Remove()`

`+Get()`

`blockedRequests`

**CoordinatorConnection**

**Receiver**

`receiver`

`+Run()`

`+Send()`

`+Stop()`

`+Disconnect()`

`connection`

**Connection**

`HostAddress`

`IsIdle`

`LastActivity`

`response`

`request`

`+Connect()`

`+Disconnect()`

**HttpRequest**

`+Post()`

**HttpResponse**

`SequenceNumber`

`Body`

`Header`

`+Get()`

**图 12-11.** *连接协调器团队的类图* 右侧的五个 Worker 类彼此独立。当某个 Worker 需要向协调器发送信息时，会使用事件。清单 12-5 和清单 12-6 展示了协调器的 C#和 VB .NET 实现。

**清单 12-5.** *CoordinatorConnection 的 C#实现*

```
public class CoordinatorConnection
{
    RequestQueue blockedRequests; // 阻塞发送线程的队列
    Receiver receiver; // 监听传入流量
    Connection connection; // 发送请求并处理响应
    TimeSpan rxTimeout; // 等待响应的时间
    Thread receiverThread; // 后台接收线程
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**521**

```
    public bool IsIdle
    {
        get {return connection.IsIdle;}
    }

    public CoordinatorConnection(string theHostAddress, TimeSpan theRxTimeout)
    {
        rxTimeout = theRxTimeout;
        blockedRequests = new RequestQueue();
        connection = new Connection(theHostAddress);
        connection.OnConnected +=
            new HttpService.Connection.ConnectedHandler(ConnectHandler);
        connection.OnDisconnected +=
            new HttpService.Connection.DisconnectedHandler(DisconnectHandler);
    }

    // 返回响应
    public string Send(string theLocalPath, int theSequenceNumber, string theMessage)
    {
        ThreadSemaphore semaphore = null;
        lock(this)
        {
            // 此处使用锁，防止并发请求在发送过程中混淆
            connection.Connect();
            connection.LastActivity = DateTime.Now;
            HttpRequest request = new HttpRequest(connection.Socket);
            request.Post(theLocalPath, theSequenceNumber, theMessage);
            semaphore = blockedRequests.Add(theSequenceNumber, theMessage);
        }
        // 阻塞直到响应到达或超时
        if (!semaphore.Wait(rxTimeout))
            throw new Exception("未收到响应");
        // 从信号量获取响应
        byte[] response = semaphore.response;
        blockedRequests.Remove(theSequenceNumber);
        return Encoding.UTF8.GetString(response);
    }

    public void Disconnect()
    {
        connection.Disconnect();
    }

    void HandleResponse(Socket theSocket)
    {
        // 读取响应
        HttpResponse response = new HttpResponse(theSocket);
        response.Get();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**522**

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

```
        // 获取阻塞请求线程的信号量
        ThreadSemaphore semaphore =
            blockedRequests.Get(response.SequenceNumber);
        if (semaphore == null)
            throw new Exception("未找到响应对应的待处理请求");
        // 将响应保存到信号量中
```



```csharp
semaphore.response = response.Body;

// 解除等待此响应的请求线程的阻塞
semaphore.Signal();
}

private void ConnectHandler(Socket theSocket)
{
    receiver = new Receiver(theSocket);
    receiver.OnIdle += new HttpService.Receiver.IdleHandler(ReceiverIdle);
    receiver.OnResponse += new HttpService.Receiver.ResponseHandler(HandleResponse);
    receiverThread = new Thread(new ThreadStart(receiver.Run));
    receiverThread.Name = "Receiver";
    receiverThread.IsBackground = true;
    receiverThread.Start();
}

private void DisconnectHandler()
{
    receiver.Stop();
    receiverThread.Join(); // 等待线程停止
    receiver = null;
}

void ReceiverIdle()
{
    Thread.Sleep(10);
}
```

**列表 12-6.** `CoordinatorConnection` 的 VB .NET 实现

```vbnet
Public Class CoordinatorConnection
    Private blockedRequests As RequestQueue ' 被阻塞的请求线程
    Private receiver As Receiver ' 监听传入流量
    Private connection As Connection ' 处理请求和响应
    Private rxTimeout As TimeSpan ' 等待响应的超时时间
    Private receiverThread As Thread ' 后台接收线程

    Public ReadOnly Property IsIdle() As Boolean
        Get
            Return connection.IsIdle
        End Get
    End Property

    Public Sub New(ByVal theHostAddress As String, ByVal theRxTimeout As TimeSpan)
        rxTimeout = theRxTimeout
        blockedRequests = New RequestQueue
        connection = New Connection(theHostAddress)
        AddHandler connection.OnConnected, AddressOf ConnectHandler
        AddHandler connection.OnDisconnected, AddressOf DisconnectHandler
    End Sub

    ' 返回响应
    Public Function Send(ByVal theLocalPath As String,
                         ByVal theSequenceNumber As Integer,
                         ByVal theMessage As String) As String
        Dim semaphore As ThreadSemaphore = Nothing
        SyncLock (Me)
            ' 此处使用锁，防止并发请求在发送过程中混淆
            connection.Connect()
            connection.LastActivity = DateTime.Now
            Dim request As New HttpRequest(connection.Socket)
            request.Post(theLocalPath, theSequenceNumber, theMessage)
            semaphore = blockedRequests.Add(theSequenceNumber, theMessage)
        End SyncLock

        ' 阻塞直到收到响应或发生超时
        If Not semaphore.Wait(rxTimeout) Then
            Throw New Exception("未收到响应")
        End If

        ' 从信号量获取响应
        Dim response As Byte() = semaphore.response
        blockedRequests.Remove(theSequenceNumber)
        Return Encoding.UTF8.GetString(response)
    End Function

    Public Sub Disconnect()
        connection.Disconnect()
    End Sub

    Sub HandleResponse(ByVal theSocket As Socket)
        ' 读取响应
        Dim response As New HttpResponse(theSocket)
        response.Get()

        ' 获取被阻塞请求线程的信号量
        Dim semaphore As ThreadSemaphore =
            blockedRequests.Get(response.SequenceNumber)
        If semaphore Is Nothing Then
            Throw New Exception("未找到响应对应的待处理请求")
        End If

        ' 将响应保存到信号量中
        semaphore.response = response.Body

        ' 解除等待此响应的请求线程的阻塞
        semaphore.Signal()
    End Sub

    Private Sub ConnectHandler(ByVal theSocket As Socket)
        receiver = New Receiver(theSocket)
        AddHandler receiver.OnIdle, AddressOf ReceiverIdle
        AddHandler receiver.OnResponse, AddressOf HandleResponse
        receiverThread = New Thread(AddressOf receiver.Run)
        receiverThread.Name = "Receiver"
        receiverThread.IsBackground = True
        receiverThread.Start()
    End Sub

    Private Sub DisconnectHandler()
        receiver.Stop()
        receiverThread.Join() ' 等待线程停止
        receiver = Nothing
    End Sub

    Sub ReceiverIdle()
        Thread.Sleep(10)
    End Sub
End Class
```

接下来，我们来看看连接协调器团队中几个重要的 Worker 对象，首先从 `Connection` 开始。这个类仅负责处理 TCP 套接字连接的打开和关闭。当连接打开或关闭时，它会触发一个事件。列表 12-7 和列表 12-8 展示了 C# 和 VB .NET 的实现。



### **清单 12-7.** *连接类的 C# 实现*

```csharp
public class Connection
{
    Socket socket;
    public Socket Socket
    {
        get { return socket; }
    }

    string hostAddress;
    public string HostAddress
    {
        get { return hostAddress; }
        set { hostAddress = value; }
    }

    public bool Connected
    {
        get { return socket != null; }
    }

    DateTime lastActivity = DateTime.Now;
    public DateTime LastActivity
    {
        get { return lastActivity; }
        set { lastActivity = value; }
    }

    // theHostAddress can be an IP or a DNS Address
    public Connection(string theHostAddress)
    {
        hostAddress = theHostAddress;
    }

    TimeSpan TwentyMinutes = new TimeSpan(0, 20, 0);
    public bool IsIdle
    {
        get { return (DateTime.Now - LastActivity) > TwentyMinutes; }
    }

    public void Connect()
    {
        if (Connected) return;
        socket = new Socket(AddressFamily.InterNetwork,
                            SocketType.Stream, ProtocolType.Tcp);
        IPHostEntry hostEntry = Dns.GetHostByName(hostAddress);
        IPEndPoint endPoint =
            new IPEndPoint(hostEntry.AddressList[0], 8020);
        socket.Connect(endPoint);
        FireConnected(socket);
    }

    public void Disconnect()
    {
        if (socket == null) return;
        socket.Close();
        socket = null;
        FireDisconnected();
    }

    public delegate void ConnectedHandler(Socket theSocket);
    public event ConnectedHandler OnConnected;
    void FireConnected(Socket theSocket)
    {
        if (OnConnected != null)
            OnConnected(theSocket);
    }

    public delegate void DisconnectedHandler();
    public event DisconnectedHandler OnDisconnected;
    void FireDisconnected()
    {
        if (OnDisconnected != null)
            OnDisconnected();
    }
}
```

### **清单 12-8.** *连接类的 VB .NET 实现*

```vbnet
Public Class Connection
    Private socket As Socket
    Public ReadOnly Property Socket() As Socket
        Get
            Return socket
        End Get
    End Property

    Private hostAddress As String
    Public Property HostAddress() As String
        Get
            Return hostAddress
        End Get
        Set(ByVal Value As String)
            hostAddress = Value
        End Set
    End Property

    Public ReadOnly Property Connected() As Boolean
        Get
            Return Not Socket Is Nothing
        End Get
    End Property

    Private lastActivity As DateTime = DateTime.Now
    Public Property LastActivity() As DateTime
        Get
            Return lastActivity
        End Get
        Set(ByVal Value As DateTime)
            lastActivity = Value
        End Set
    End Property

    ' theHostAddress can be an IP or a DNS Address
    Public Sub New(ByVal theHostAddress As String)
        hostAddress = theHostAddress
    End Sub

    Private TwentyMinutes As TimeSpan = New TimeSpan(0, 20, 0)
    Public ReadOnly Property IsIdle() As Boolean
        Get
            Return TimeSpan.op_GreaterThan(
                DateTime.Now.Subtract(LastActivity), TwentyMinutes)
        End Get
    End Property

    Public Sub Connect()
        If Connected Then Return
        socket = New Socket(AddressFamily.InterNetwork,
                            SocketType.Stream, ProtocolType.Tcp)
        Dim hostEntry As IPHostEntry = Dns.GetHostByName(HostAddress)
        Dim endPoint As New IPEndPoint(hostEntry.AddressList(0), 8020)
        Socket.Connect(EndPoint)
        FireConnected(Socket)
    End Sub

    Public Sub Disconnect()
        If socket Is Nothing Then Return
        socket.Close()
        socket = Nothing
        FireDisconnected()
    End Sub

    Public Event OnConnected(ByVal theSocket As Socket)
    Sub FireConnected(ByVal theSocket As Socket)
        RaiseEvent OnConnected(theSocket)
    End Sub

    Public Event OnDisconnected()
    Sub FireDisconnected()
        RaiseEvent OnDisconnected()
    End Sub
End Class
```

一旦打开连接，`Coordinator` 就会发送一个请求，并启动一个监听线程，等待来自服务器的传入消息。清单 12-9 和清单 12-10 展示了 `HttpRequest` 的 C# 和 VB .NET 实现。

### **清单 12-9.** *HttpRequest 类的 C# 实现*

```csharp
public class HttpRequest
{
    Socket socket;
    public HttpRequest(Socket theSocket)
    {
        socket = theSocket;
    }
}
```



```csharp
public void Post(string theLocalPath, int theSequenceNumber, string theMessage)
{
    IPEndPoint endPoint = socket.RemoteEndPoint as IPEndPoint;
    string header = string.Format("POST {0} HTTP/1.1\r\n" +
        "Host: {1}:{2}\r\n" +
        "Sequence Number: {3}\r\n" +
        "Connection: Keep Alive\r\n" +
        "Content Length: {4}\r\n",
        theLocalPath, endPoint.Address,
        endPoint.Port, theSequenceNumber,
        theMessage.Length);
    string message = string.Format("{0}\r\n{1}", header, theMessage);
    byte[] bytes = Encoding.UTF8.GetBytes(message);
    NetworkStream stream = new NetworkStream(socket);
    stream.Write(bytes, 0, bytes.Length);
}
```

**列表 12-10.** `HttpRequest` 类的 VB .NET 实现

```vbnet
Public Class HttpRequest
    Private socket As Socket

    Public Sub New(ByVal theSocket As Socket)
        socket = theSocket
    End Sub

    Public Sub Post(ByVal theLocalPath As String,
                    ByVal theSequenceNumber As Integer,
                    ByVal theMessage As String)
        Dim endPoint As IPEndPoint =
            DirectCast(socket.RemoteEndPoint, IPEndPoint)
        Dim header As String = String.Format("POST {0} HTTP/1.1" +
            ControlChars.NewLine +
            "Host: {1}:{2}" +
            ControlChars.NewLine +
            "Sequence Number: {3}" +
            ControlChars.NewLine +
            "Connection: Keep Alive" +
            ControlChars.NewLine +
            "Content Length: {4}" +
            ControlChars.NewLine,
            theLocalPath, endPoint.Address,
            endPoint.Port, theSequenceNumber,
            theMessage.Length)
        Dim message As String = String.Format("{0}{1}{2}", header, ControlChars.NewLine, theMessage)
        Dim bytes As Byte() = Encoding.UTF8.GetBytes(message)
        Dim stream As New NetworkStream(socket)
        stream.Write(bytes, 0, bytes.Length)
    End Sub
End Class
```

`HttpRequest` 通过在待发送的请求前附加一个 HTTP 头部来创建 HTTP 消息。请注意头部中的 `SequenceNumber` 字段。稍后，当检测到响应时，我将向你展示如何使用该字段将响应与正确的请求进行匹配。`HttpService` 使用一个监听线程来处理响应。该代码包含在 `Receiver` 类中，其 C# 和 VB .NET 实现分别如列表 12-11 和列表 12-12 所示。

**列表 12-11.** `Receiver` 类的 C# 实现

```csharp
public class Receiver
{
    bool stopRequested;
    Socket socket;

    public Receiver(Socket theSocket)
    {
        socket = theSocket;
    }

    public void Stop()
    {
        stopRequested = true;
    }

    public void Run()
    {
        stopRequested = false;
        while (!stopRequested)
            CheckForIncomingTraffic();
    }

    void CheckForIncomingTraffic()
    {
        if (socket.Available == 0)
            FireIdle();
        else
            FireResponse(socket);
    }

    public delegate void ResponseHandler(Socket theSocket);
    public event ResponseHandler OnResponse;

    void FireResponse(Socket theSocket)
    {
        if (OnResponse != null)
            OnResponse(theSocket);
    }

    public delegate void IdleHandler();
    public event IdleHandler OnIdle;

    void FireIdle()
    {
        if (OnIdle != null)
            OnIdle();
    }
}
```

**列表 12-12.** `Receiver` 类的 VB .NET 实现

```vbnet
Public Class Receiver
    Private stopRequested As Boolean
    Private socket As Socket

    Public Sub New(ByVal theSocket As Socket)
        socket = theSocket
    End Sub

    Public Sub [Stop]()
        stopRequested = True
    End Sub

    Public Sub Run()
        stopRequested = False
        While Not stopRequested
            CheckForIncomingTraffic()
        End While
    End Sub

    Sub CheckForIncomingTraffic()
        If socket.Available = 0 Then
            FireIdle()
        Else
            FireResponse(socket)
        End If
    End Sub

    Public Event OnResponse(ByVal theSocket As Socket)

    Sub FireResponse(ByVal theSocket As Socket)
        RaiseEvent OnResponse(theSocket)
    End Sub

    Public Event OnIdle()

    Sub FireIdle()
        RaiseEvent OnIdle()
    End Sub
End Class
```

`Receiver` 在其 `Run` 方法中运行一个循环。为了避免占用过多的 CPU 时间，该类在每次循环迭代后进入空闲状态。空闲状态通过触发一个事件来实现，`Coordinator` 通过让线程休眠一段时间来处理该事件。一旦在接收器的套接字上检测到传入数据，就会触发一个事件。`Coordinator` 使用 `HandleResponse` 方法处理该事件。



