# 排版后的内容

`new ListViewItem(DateTime.Now.ToString("HH:mm:ss.fff"));`

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 12 章 ■ 案例研究 2：管道化 HTTP 服务

**553**

`item.SubItems.Add(theDuration.ToString());`

`item.SubItems.Add(theSequenceNumber.ToString());`

`item.SubItems.Add(theResponse);`

`listViewResponses.Items.Add(item);`

```
private void buttonClearList Click(object sender,
    System.EventArgs e)
{
    numberOfRequestsReceived = 0;
    labelRequestsReceived.Text = numberOfRequestsReceived.ToString();
    listViewResponses.Items.Clear();
}
```

**清单 12-26.** *FormMain 实现的关键部分（VB .NET）*

```
Public Class FormMain
    Inherits System.Windows.Forms.Form

    Private numberOfActiveConnections As Integer
    Private numberOfRequestsReceived As Integer
    Private numberOfRequestsInProgress As Integer
    Private incomingTraffic As CoordinatorIncomingTraffic

    Public Sub New()
        MyBase.New()
        '…
        ListenForRequests()
    End Sub

    Sub ListenForRequests()
        incomingTraffic = New CoordinatorIncomingTraffic(Me)
        AddHandler incomingTraffic.OnClientConnected,
            AddressOf ClientConnected
        AddHandler incomingTraffic.OnRequestStarted,
            AddressOf RequestStarted
        AddHandler incomingTraffic.OnRequestProcessed,
            AddressOf RequestProcessed
        incomingTraffic.Run()
    End Sub

    Private Sub ClientConnected()
        numberOfActiveConnections += 1
        LabelActiveConnections.Text = numberOfActiveConnections.ToString()
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**554**

```
    Public Sub RequestStarted()
        numberOfRequestsReceived += 1
        LabelRequestsReceived.Text = numberOfRequestsReceived.ToString()
        numberOfRequestsInProgress += 1
        LabelRequestsInProgress.Text = numberOfRequestsInProgress.ToString()
    End Sub

    Public Sub RequestProcessed(ByVal theRequest As String,
                                ByVal theSequenceNumber As Integer,
                                ByVal theDuration As Integer,
                                ByVal theResponse As String)
        numberOfRequestsInProgress = 1
        LabelRequestsInProgress.Text =
            numberOfRequestsInProgress.ToString()
        Dim item As
            New ListViewItem(DateTime.Now.ToString("HH:mm:ss.fff"))
        item.SubItems.Add(theDuration.ToString())
        item.SubItems.Add(theSequenceNumber.ToString())
        item.SubItems.Add(theResponse)
        ListViewResponses.Items.Add(item)
    End Sub

    Private Sub ButtonClearList Click(ByVal sender As System.Object,
                                      ByVal e As System.EventArgs)
        Handles ButtonClearList.Click
        numberOfRequestsReceived = 0
        LabelRequestsReceived.Text = numberOfRequestsReceived.ToString()
        ListViewResponses.Items.Clear()
    End Sub
End Class
```

`清单 12-27`和`清单 12-28`展示了`CoordinatorIncomingTraffic`的 C#和 VB .NET 实现，这是系统中的关键类。它将所有部分整合在一起，并处理所有线程逻辑。

**清单 12-27.** *CoordinatorIncomingTraffic 的实现（C#）*

```
public class CoordinatorIncomingTraffic
{
    Control uiControl; // 用于通过事件进行线程同步
    ConnectionListener listener;
    int basicProcessingTime; // 单位：毫秒
    int processingTime; // 单位：毫秒
    Random random = new Random(); // 用于改变处理时间

    public CoordinatorIncomingTraffic(Control theUiControl)
    {
        uiControl = theUiControl;
        basicProcessingTime = 2000; // 2 秒
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**555**

```
        listener = new ConnectionListener();
        listener.OnClientConnect += new
            ConnectionListener.ClientConnectHandler(ClientConnected);
        listener.OnIdle += new
            HostEmulator.ConnectionListener.IdleHandler(WaitForTenMs);
    }

    public void Run()
    {
        Thread listenerThread =
            new Thread(new ThreadStart(listener.Listen) );
        listenerThread.IsBackground = true;
        listenerThread.Name = "ConnectionListener";
        listenerThread.Start();
    }

    void ClientConnected(Socket theSocket)
    {
        // 分配一个线程来处理已连接套接字上的所有请求
        ConnectionProcessor connection =
            new ConnectionProcessor(theSocket);
        connection.OnRequestStarted += new
            ConnectionProcessor.RequestStartedHandler(RequestStarted);
        connection.OnRequestProcessed += new
```



```csharp
ConnectionProcessor.RequestProcessedHandler(FireRequestProcessed); 
connection.OnIdle += new ConnectionProcessor.IdleHandler(WaitForTenMs);

Thread thread = new Thread(new ThreadStart(connection.WaitForRequests));
thread.IsBackground = true;
thread.Name = "ConnectionProcessor";
thread.Start();

FireClientConnected();
}

void RequestStarted(Socket theSocket)
{
    FireRequestStarted();
    HttpRequest httpRequest = new HttpRequest(theSocket);
    httpRequest.Get(); // 获取整个传入请求

    RequestProcessor request = new RequestProcessor(theSocket, httpRequest);
    request.OnRequestProcessed += new RequestProcessor.RequestProcessedHandler(FireRequestProcessed);
    request.OnIdle += new RequestProcessor.IdleHandler(SimulateProcessingTime);

    // 在单独的线程上处理请求，以允许传入请求进行流水线处理
    Thread thread = new Thread(new ThreadStart(request.HandleRequest));
    thread.IsBackground = true;
    thread.Name = "RequestProcessor";
    thread.Start();
}

int GetNextProcessingTime()
{
    lock(this)
    {
        processingTime = random.Next(basicProcessingTime - 1000, basicProcessingTime + 1000);
        return processingTime;
    }
}

private void WaitForTenMs()
{
    Thread.Sleep(10);
}

private void SimulateProcessingTime()
{
    int duration = GetNextProcessingTime();
    Thread.Sleep(duration);
}

#region Events
// ***********************************************************
// 以下 Fire 方法在触发事件前会切换到 UI 线程
// ***********************************************************

public delegate void ClientConnectedHandler();
public event ClientConnectedHandler OnClientConnected;
public void FireClientConnected()
{
    if (OnClientConnected != null)
        uiControl.Invoke(OnClientConnected, null);
}

public delegate void RequestStartedHandler();
public event RequestStartedHandler OnRequestStarted;
public void FireRequestStarted()
{
    if (OnRequestStarted != null)
        uiControl.Invoke(OnRequestStarted);
}

public delegate void RequestProcessedHandler(string theRequest, int theSequenceNumber, int theDuration, string theResponse);
public event RequestProcessedHandler OnRequestProcessed;
public void FireRequestProcessed(string theRequest, int theSequenceNumber, int theDuration, string theResponse)
{
    if (OnRequestProcessed != null)
        uiControl.Invoke(OnRequestProcessed, new object[] { theRequest, theSequenceNumber, theDuration, theResponse });
}
#endregion
```

**列表 12-28.** *CoordinatorIncomingTraffic 的实现 (C#)*

```vbnet
Public Class CoordinatorIncomingTraffic
    Private uiControl As Control ' 用于与事件进行线程同步
    Private listener As ConnectionListener
    Private basicProcessingTime As Integer ' 以毫秒为单位
    Private processingTime As Integer ' 以毫秒为单位
    Private random As New Random ' 用于改变处理时间

    Public Sub New(ByVal theUiControl As Control)
        uiControl = theUiControl
        basicProcessingTime = 2000 ' 2 秒
        listener = New ConnectionListener
        AddHandler listener.OnClientConnect, AddressOf ClientConnected
        AddHandler listener.OnIdle, AddressOf WaitForTenMs
    End Sub

    Public Sub Run()
        Dim listenerThread As New Thread(AddressOf listener.Listen)
        listenerThread.IsBackground = True
        listenerThread.Name = "ConnectionListener"
        listenerThread.Start()
    End Sub

    Sub ClientConnected(ByVal theSocket As Socket)
        ' 分派一个线程来处理已连接套接字上的所有请求
        Dim connection As New ConnectionProcessor(theSocket)
        AddHandler connection.OnRequestStarted, AddressOf RequestStarted
        AddHandler connection.OnRequestProcessed, AddressOf FireRequestProcessed
        AddHandler connection.OnIdle, AddressOf WaitForTenMs

        Dim thread As New Thread(AddressOf connection.WaitForRequests)
        thread.IsBackground = True
        thread.Name = "ConnectionProcessor"
        thread.Start()

        FireClientConnected()
    End Sub

    Sub RequestStarted(ByVal theSocket As Socket)
        FireRequestStarted()
        Dim httpRequest As New HttpRequest(theSocket)
        httpRequest.Get() ' 获取整个传入请求

        Dim request As New RequestProcessor(theSocket, httpRequest)
        AddHandler request.OnRequestProcessed, AddressOf FireRequestProcessed
        AddHandler request.OnIdle, AddressOf SimulateProcessingTime

        ' 在单独的线程上处理请求，以允许传入请求进行流水线处理
        Dim thread As New Thread(AddressOf request.HandleRequest)
        thread.IsBackground = True
        thread.Name = "RequestProcessor"
        thread.Start()
    End Sub

    Function GetNextProcessingTime() As Integer
        SyncLock Me
            processingTime = random.Next(basicProcessingTime - 1000, basicProcessingTime + 1000)
            Return processingTime
        End SyncLock
    End Function

    Private Sub WaitForTenMs()
        Thread.Sleep(10)
    End Sub

    Private Sub SimulateProcessingTime()
        Dim duration As Integer = GetNextProcessingTime()
        Thread.Sleep(duration)
    End Sub

#Region "Events"
    ' ***********************************************************
    ' 以下 Fire 方法在触发事件前会切换到 UI 线程
    ' ***********************************************************

    Public Delegate Sub ClientConnectedHandler()
    Public Event OnClientConnected As ClientConnectedHandler
    Public Sub FireClientConnected()
        If OnClientConnected IsNot Nothing Then
            uiControl.Invoke(OnClientConnected)
        End If
    End Sub

    Public Delegate Sub RequestStartedHandler()
    Public Event OnRequestStarted As RequestStartedHandler
    Public Sub FireRequestStarted()
        If OnRequestStarted IsNot Nothing Then
            uiControl.Invoke(OnRequestStarted)
        End If
    End Sub

    Public Delegate Sub RequestProcessedHandler(ByVal theRequest As String, ByVal theSequenceNumber As Integer, ByVal theDuration As Integer, ByVal theResponse As String)
    Public Event OnRequestProcessed As RequestProcessedHandler
    Public Sub FireRequestProcessed(ByVal theRequest As String, ByVal theSequenceNumber As Integer, ByVal theDuration As Integer, ByVal theResponse As String)
        If OnRequestProcessed IsNot Nothing Then
            uiControl.Invoke(OnRequestProcessed, New Object() {theRequest, theSequenceNumber, theDuration, theResponse})
        End If
    End Sub
#End Region
End Class
```



```vb
thread.Name = "ConnectionProcessor"

thread.Start()

FireClientConnected()

End Sub

Sub RequestStarted(ByVal theSocket As Socket)

FireRequestStarted()

Dim httpRequest As New HttpRequest(theSocket)

HttpRequest.Get() ' 获取整个传入请求

Dim request As New RequestProcessor(theSocket, httpRequest)

AddHandler request.OnRequestProcessed,

AddressOf FireRequestProcessed

AddHandler request.OnIdle, AddressOf SimulateProcessingTime

' 在单独的线程上处理请求，以允许传入请求进行流水线处理

Dim thread As New Thread(AddressOf request.HandleRequest)

Thread.IsBackground = True

Thread.Name = "RequestProcessor"

Thread.Start()

End Sub

Function GetNextProcessingTime() As Integer

SyncLock (Me)

processingTime = random.Next(

basicProcessingTime 1000,

basicProcessingTime + 1000)

Return processingTime

End SyncLock

End Function

Private Sub WaitForTenMs()

Thread.Sleep(10)

End Sub

Private Sub SimulateProcessingTime()

Dim duration As Integer = GetNextProcessingTime()

Thread.Sleep(duration)

End Sub

#Region "Events"

' ***********************************************************

' 以下 Fire 方法在触发事件前切换到 UI 线程

' ***********************************************************

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**559**

Public Delegate Sub ClientConnectedHandler()

Public Event OnClientConnected As ClientConnectedHandler

Public Sub FireClientConnected()

uiControl.Invoke(New ClientConnectedHandler(

AddressOf DoFireClientConnected))

End Sub

Public Sub DoFireClientConnected()

RaiseEvent OnClientConnected()

End Sub

Public Delegate Sub RequestStartedHandler()

Public Event OnRequestStarted As RequestStartedHandler

Public Sub FireRequestStarted()

uiControl.Invoke(

New RequestStartedHandler(AddressOf DoFireRequestStarted))

End Sub

Public Sub DoFireRequestStarted()

RaiseEvent OnRequestStarted()

End Sub

Public Delegate Sub RequestProcessedHandler(

ByVal theRequest As String,

ByVal theSequenceNumber As Integer,

ByVal theDuration As Integer,

ByVal theResponse As String)

Public Event OnRequestProcessed As RequestProcessedHandler

Public Sub FireRequestProcessed(ByVal theRequest As String,

ByVal theSequenceNumber As Integer,

ByVal theDuration As Integer,

ByVal theResponse As String)

uiControl.Invoke(New RequestProcessedHandler(

AddressOf DoFireRequestProcessed),

New Object()

{theRequest, theSequenceNumber, theDuration, theResponse})

End Sub

Public Sub DoFireRequestProcessed(

ByVal theRequest As String,

ByVal theSequenceNumber As Integer,

ByVal theDuration As Integer,

ByVal theResponse As String)

RaiseEvent OnRequestProcessed(theRequest, theSequenceNumber, theDuration, theResponse)

End Sub

#End Region

End Class

清单 12-29 和清单 12-30 展示了 ConnectionListener 的 C# 和 VB .NET 实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**560**

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**清单 12-29.** *ConnectionListener 的 C# 实现* public class ConnectionListener

{

TcpListener listener;

public void Listen()

{

IPAddress ipAddress = Dns.Resolve("localhost").AddressList[0]; listener = new TcpListener(ipAddress, 8020); // 监听端口 8020

listener.Start();

while (true)

{

// 等待客户端连接

if (!listener.Pending() )

{

FireIdle();

continue;

}

// 处理客户端

Socket socket = listener.AcceptSocket();

FireClientConnected(socket);

}

}

public delegate void ClientConnectHandler(Socket theSocket); public event ClientConnectHandler OnClientConnect;

public void FireClientConnected(Socket theSocket)

{

if (OnClientConnect != null)

OnClientConnect(theSocket);

}

public delegate void IdleHandler();

public event IdleHandler OnIdle;

public void FireIdle()

{

if (OnIdle != null)

OnIdle();

}

}

**清单 12-30.** *ConnectionListener 的 VB .NET 实现* Public Class ConnectionListener

Dim listener As TcpListener

Public Sub Listen()

Dim ipAddress As IPAddress =

Dns.Resolve("localhost").AddressList(0)
```



`listener = New TcpListener(ipAddress, 8020)` ' 监听端口 8020

`listener.Start()`

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**561**

```
While True
    ' 等待客户端连接
    If Not listener.Pending() Then
        FireIdle()
    Else
        ' 处理客户端
        Dim socket As Socket = listener.AcceptSocket()
        FireClientConnected(socket)
    End If
End While
End Sub

Public Event OnClientConnect(ByVal theSocket As Socket)
Public Sub FireClientConnected(ByVal theSocket As Socket)
    RaiseEvent OnClientConnect(theSocket)
End Sub

Public Event OnIdle()
Public Sub FireIdle()
    RaiseEvent OnIdle()
End Sub
End Class
```

`清单 12-31` 和 `清单 12-32` 展示了 `ConnectionProcessor` 的 C# 和 VB .NET 实现。

**清单 12-31.** *ConnectionProcessor 的 C# 实现*

```
public class ConnectionProcessor
{
    Socket socket;
    public ConnectionProcessor(Socket theSocket)
    {
        socket = theSocket;
    }
    public void WaitForRequests()
    {
        while (true)
        {
            if (socket.Available > 0)
                FireRequestStarted(socket);
            FireIdle();
        }
    }
    public delegate void RequestStartedHandler(Socket theSocket);
    public event RequestStartedHandler OnRequestStarted;
    public void FireRequestStarted(Socket theSocket)
    {
        if (OnRequestStarted != null)
            OnRequestStarted(theSocket);
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**562**

```
    public delegate void RequestProcessedHandler(
        string theRequest,
        int theSequenceNumber,
        int theDuration,
        string theResponse);
    public event RequestProcessedHandler OnRequestProcessed;
    public void FireRequestProcessed(string theRequest,
        int theSequenceNumber,
        int theDuration,
        string theResponse)
    {
        if (OnRequestProcessed != null)
            OnRequestProcessed(theRequest, theSequenceNumber,
                theDuration, theResponse);
    }
    public delegate void IdleHandler();
    public event IdleHandler OnIdle;
    public void FireIdle()
    {
        if (OnIdle != null)
            OnIdle();
    }
}
```

**清单 12-32.** *ConnectionProcessor 的 VB .NET 实现*

```
Public Class ConnectionProcessor
    Private socket As Socket
    Public Sub New(ByVal theSocket As Socket)
        socket = theSocket
    End Sub
    Public Sub WaitForRequests()
        While True
            If socket.Available > 0 Then
                FireRequestStarted(socket)
            End If
            FireIdle()
        End While
    End Sub
    Public Event OnRequestStarted(ByVal theSocket As Socket)
    Public Sub FireRequestStarted(ByVal theSocket As Socket)
        RaiseEvent OnRequestStarted(theSocket)
    End Sub
    Public Event OnRequestProcessed(ByVal theRequest As String,
        ByVal theSequenceNumber As Integer,
        ByVal theDuration As Integer,
        ByVal theResponse As String)
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**563**

```
    Public Sub FireRequestProcessed(ByVal theRequest As String,
        ByVal theSequenceNumber As Integer,
        ByVal theDuration As Integer,
        ByVal theResponse As String)
        RaiseEvent OnRequestProcessed(theRequest, theSequenceNumber, theDuration, theResponse)
    End Sub
    Public Event OnIdle()
    Public Sub FireIdle()
        RaiseEvent OnIdle()
    End Sub
End Class
```

`清单 12-33` 和 `清单 12-34` 展示了 `RequestProcessor` 的 C# 和 VB .NET 实现。

**清单 12-33.** *RequestProcessor 的 C# 实现*

```
public class RequestProcessor
{
    Socket socket;
    HttpRequest httpRequest;
    public RequestProcessor(Socket theSocket,
        HttpRequest theHttpRequest)
    {
        socket = theSocket;
        httpRequest = theHttpRequest;
    }
    public void HandleRequest()
    {
        DateTime startTime = DateTime.Now;
        FireIdle(); // 模拟处理时间
        TimeSpan duration = DateTime.Now.Subtract(startTime);
        SendResponse((int) duration.TotalMilliseconds);
    }
    private void SendResponse(int theProcessingTime)
    {
        IPEndPoint endPoint = socket.RemoteEndPoint as IPEndPoint;
        string body = string.Format("Response {0}",
            DateTime.Now.ToString("ffffff"));
        string header = string.Format("HTTP/1.1 200 OK\r\n" +
            "Sequence Number: {0}\r\n" +
            "Content Length: {1}\r\n",
            httpRequest.SequenceNumber,
            body.Length);
        string message = string.Format("{0}\r\n{1}", header, body);
        byte[] bytes = Encoding.UTF8.GetBytes(message);
```



`NetworkStream stream = new NetworkStream(socket);`

`stream.Write(bytes, 0, bytes.Length);`

[www.it-ebooks.info](http://www.it-ebooks.info/)

**564**

## 第 12 章 ■ 案例研究 2：管道化 HTTP 服务

`string requestBody = Encoding.UTF8.GetString(httpRequest.Body);` `FireRequestProcessed(requestBody, httpRequest.SequenceNumber, theProcessingTime, body);`

```
public delegate void RequestProcessedHandler(
    string theRequest,
    int theSequenceNumber,
    int theDuration,
    string theResponse);

public event RequestProcessedHandler OnRequestProcessed;

public void FireRequestProcessed(string theRequest,
    int theSequenceNumber,
    int theDuration,
    string theResponse)
{
    if (OnRequestProcessed == null) return;
    OnRequestProcessed(theRequest, theSequenceNumber,
        theDuration, theResponse);
}

public delegate void IdleHandler();
public event IdleHandler OnIdle;

public void FireIdle()
{
    if (OnIdle != null)
        OnIdle();
}
```

**代码清单 12-34.** *RequestProcessor 的 VB .NET 实现*

```
Public Class RequestProcessor
    Private socket As Socket
    Private httpRequest As HttpRequest

    Public Sub New(ByVal theSocket As Socket,
        ByVal theHttpRequest As HttpRequest)
        socket = theSocket
        httpRequest = theHttpRequest
    End Sub

    Public Sub HandleRequest()
        Dim startTime As DateTime = DateTime.Now
        FireIdle() ' 模拟处理时间
        Dim duration As TimeSpan = DateTime.Now.Subtract(startTime)
        SendResponse(CInt(duration.TotalMilliseconds))
    End Sub

    Private Sub SendResponse(ByVal theProcessingTime As Integer)
        Dim endPoint As IPEndPoint = DirectCast(
            socket.RemoteEndPoint, IPEndPoint)
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 12 章 ■ 案例研究 2：管道化 HTTP 服务

**565**

```
        Dim body As String =
            String.Format("Response {0}", DateTime.Now.ToString("ffffff"))
        Dim header As String =
            String.Format("HTTP/1.1 200 OK" +
                ControlChars.NewLine +
                "Sequence Number: {0}" +
                ControlChars.NewLine +
                "Content Length: {1}" +
                ControlChars.NewLine,
                httpRequest.SequenceNumber,
                body.Length)
        Dim message As String = String.Format("{0}{1}{2}", header, ControlChars.NewLine, body)
        Dim bytes As Byte() = Encoding.UTF8.GetBytes(message)
        Dim stream As New NetworkStream(socket)
        stream.Write(bytes, 0, bytes.Length)
        Dim requestBody As String =
            Encoding.UTF8.GetString(httpRequest.Body)
        FireRequestProcessed(requestBody, httpRequest.SequenceNumber, theProcessingTime, body)
    End Sub

    Public Event OnRequestProcessed(ByVal theRequest As String,
        ByVal theSequenceNumber As Integer,
        ByVal theDuration As Integer,
        ByVal theResponse As String)

    Public Sub FireRequestProcessed(ByVal theRequest As String,
        ByVal theSequenceNumber As Integer,
        ByVal theDuration As Integer,
        ByVal theResponse As String)
        RaiseEvent OnRequestProcessed(theRequest, theSequenceNumber, theDuration, theResponse)
    End Sub

    Public Event OnIdle()

    Public Sub FireIdle()
        RaiseEvent OnIdle()
    End Sub
End Class
```

当`RequestProcessor`收到要处理的请求时，它会触发一个`OnIdle`事件，让`Coordinator`模拟处理时间。`Coordinator`使用随机数生成器将请求线程暂停 1 到 3 秒。我本可以轻松地将线程暂停代码放在`RequestProcessor`中，但由于这个类是一个工作类，我选择将线程相关代码从中分离出来，放到它所属的`Coordinator`中。

客户端程序允许用户同时运行最多 200 个请求。这个上限更多是由硬件而非软件决定的。`HttpService`使用一个包含 500 个`ThreadSemaphores`的内部数组，因此支持最多 500 个并发请求，但数组的大小是任意的。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**566**

## 第 12 章 ■ 案例研究 2：管道化 HTTP 服务

## 总结

通过这个案例研究，你了解了如何使用事件和协调器团队来实现一个多线程服务组件。我还向你展示了如何使用事件和协调器团队来创建支持性的测试程序。通过将`HttpService`开发为一个与其他组件无耦合的组件，`HttpService`可以独立部署。此外，由于其工作类也与其他类完全解耦，这些工作类相对易于测试且易于重用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 13 章

■ ■ ■

