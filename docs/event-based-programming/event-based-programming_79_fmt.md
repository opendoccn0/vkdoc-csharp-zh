# 第 12 章：案例研究 2：流水线化 HTTP 服务

## 测试系统

在运行时，`HttpService` 位于客户端和远程服务器之间，如图 12-1 所示。为了测试 `HttpService`，你需要构建一个客户端和一个远程服务器。

### 客户端测试夹具

虽然构建一个多线程的远程服务器来测试 `HttpService` 听起来是一项相当复杂的任务，但实际上并非如此。图 12-12 展示了客户端测试夹具的用户界面。

**图 12-12.** *客户端测试夹具的用户界面*

客户端需要支持流水线化请求，因此你知道客户端必须是多线程的。当用户点击“发送”按钮时，客户端程序必须发送用户指定数量的并发请求。每个请求包含一个简单的字符串，指示当前时间。`HttpService` 为每个请求标记一个序列号，该序列号会显示在用户界面中。远程服务器的地址被硬编码为 `localhost`，表示客户端正在运行的机器。

实现客户端的两个类是：`Worker` 和 `Coordinator`。前者是一个承载用户界面的 `Form` 类。后者是一个处理所有线程逻辑的类。图 12-13 展示了程序的耦合图。

**客户端**

**HttpService**

v

v

**FormMain**

T

**Coordinator**

T

**RequestHandler**

**图 12-13.** *测试夹具的耦合图*

图 12-14 展示了客户端的时序图。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**图 12-14.** *客户端程序的时序图*

清单 12-21 和清单 12-22 展示了 C# 和 VB .NET 中 `FormMain` 实现的主要部分。

**清单 12-21.** *客户端主窗体的主要代码（C#）*

```csharp
public class FormMain : System.Windows.Forms.Form
{
    Coordinator coordinator;
    int numberOfRequestsInProgress;

    public FormMain()
    {
        // ...
        coordinator = new Coordinator(this);
        coordinator.OnRequestSent +=
            new Coordinator.RequestSentHandler(RequestSent);
        coordinator.OnResponseReceived +=
            new Coordinator.ResponseReceivedHandler(ResponseReceived);
    }

    private void buttonSend Click(object sender, System.EventArgs e)
    {
        coordinator.Send(
            (int) numericUpDownNumberOfPipelinedRequests.Value);
    }

    private void RequestSent()
    {
        numberOfRequestsInProgress++;
        labelRequestsInProgress.Text =
            numberOfRequestsInProgress.ToString();
        labelRequestsInProgress.Update();
        Cursor = Cursors.WaitCursor;
    }

    private void ResponseReceived(int theSequenceNumber,
        string theResponse,
        TimeSpan theProcessingTime)
    {
        string s = DateTime.Now.ToString("HH:mm:ss.ffff");
        ListViewItem item = new ListViewItem(s);
        s = ((int) theProcessingTime.TotalMilliseconds).ToString();
        item.SubItems.Add(s + " ms");
        item.SubItems.Add(theSequenceNumber.ToString());
        item.SubItems.Add(theResponse);
        listViewResponses.Items.Add(item);
        numberOfRequestsInProgress--;
        labelRequestsInProgress.Text =
            numberOfRequestsInProgress.ToString();
        if (numberOfRequestsInProgress == 0)
            Cursor = Cursors.Default;
    }
}
```

**清单 12-22.** *客户端主窗体的主要代码（VB .NET）*

```vbnet
Public Class FormMain
    Inherits System.Windows.Forms.Form

    Private coordinator As Coordinator
    Private numberOfRequestsInProgress As Integer

    Public Sub New()
        MyBase.New()
        ' ...
        coordinator = New Coordinator(Me)
        AddHandler coordinator.OnRequestSent,
            AddressOf RequestSent
        AddHandler coordinator.OnResponseReceived, AddressOf ResponseReceived
    End Sub

    Private Sub ButtonSend_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles ButtonSend.Click
        coordinator.Send(CInt(NumericUpDownNumberOfPipelinedRequests.Value))
    End Sub

    Private Sub RequestSent()
        numberOfRequestsInProgress += 1
        LabelRequestsInProgress.Text = numberOfRequestsInProgress.ToString()
        LabelRequestsInProgress.Update()
        Cursor = Cursors.WaitCursor
    End Sub

    Private Sub ResponseReceived(ByVal theSequenceNumber As Integer, ByVal theResponse As String, ByVal theProcessingTime As TimeSpan)
        Dim s As String = DateTime.Now.ToString("HH:mm:ss.ffff")
        Dim item As New ListViewItem(s)
        s = CInt(theProcessingTime.TotalMilliseconds).ToString()
        item.SubItems.Add(s + " ms")
        item.SubItems.Add(theSequenceNumber.ToString())
        item.SubItems.Add(theResponse)
        listViewResponses.Items.Add(item)
        numberOfRequestsInProgress -= 1
        LabelRequestsInProgress.Text = numberOfRequestsInProgress.ToString()
        If numberOfRequestsInProgress = 0 Then
            Cursor = Cursors.Default
        End If
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**546**

## 第 12 章 ■ 案例研究 2：一个流水线化的 HTTP 服务

## 第 12 章 ■ 案例研究 2：一个流水线化的 HTTP 服务

`End Class`

`FormMain` 仅处理与 UI 相关的逻辑。尽管程序使用多线程发送流水线请求，但 `FormMain` 完全不包含任何线程逻辑。线程管理问题被委托给了 `Coordinator`，而它相当简单。对于每个请求，`Coordinator` 都会创建一个新线程。清单 12-23 和清单 12-24 展示了 `Coordinator` 的 C#和 VB .NET 实现。

### 清单 12-23. 客户端程序中使用的 Coordinator 的 C#实现

```csharp
public class Coordinator
{
    // 用于与 UI 线程同步事件的对象
    Control uiControl;

    // 待测试的组件
    HttpService.CoordinatorRequestHandler requestHandler;

    public Coordinator(Control theUiControl)
    {
        uiControl = theUiControl;
        requestHandler = HttpService.CoordinatorRequestHandler.Singleton;
    }

    public void Send(int theNumberOfPipelinedRequests)
    {
        for (int i = 0; i < theNumberOfPipelinedRequests; i++)
        {
            Thread thread = new Thread(new ThreadStart(SendRequest));
            thread.Name = string.Format("Request{0}", i);
            thread.IsBackground = true;
            thread.Start();
        }
    }

    // 此方法在后台线程上运行
    void SendRequest()
    {
        DateTime startTime = DateTime.Now;
        FireRequestSent();

        // RequestHandler.Send 会阻塞直到收到响应
        int sequenceNumber;
        string response = requestHandler.Send(
            "http://localhost",
            startTime.ToString("HH:mm:ss.ffffff"),
            out sequenceNumber);

        TimeSpan responseTime = DateTime.Now.Subtract(startTime);
        FireResponseReceived(sequenceNumber, response, responseTime);
    }

    #region 事件

    // 以下事件在 UI 线程上触发
    public delegate void RequestSentHandler();
    public event RequestSentHandler OnRequestSent;

    void FireRequestSent()
    {
        if (OnRequestSent != null)
            uiControl.Invoke(OnRequestSent);
    }

    public delegate void ResponseReceivedHandler(
        int theSequenceNumber,
        string theResponse,
        TimeSpan theProcessingTime);
    public event ResponseReceivedHandler OnResponseReceived;

    void FireResponseReceived(int theSequenceNumber,
        string theResponse,
        TimeSpan theProcessingTime)
    {
        if (OnResponseReceived != null)
            uiControl.Invoke(OnResponseReceived, new object[]
                {theSequenceNumber, theResponse, theProcessingTime});
    }

    #endregion
}
```

### 清单 12-24. 客户端程序中使用的 Coordinator 的 VB .NET 实现

```vb
Public Class Coordinator

    ' 用于与 UI 线程同步事件的对象
    Private uiControl As Control

    ' 待测试的组件
    Private requestHandler As HttpService.CoordinatorRequestHandler

    Public Sub New(ByVal theUiControl As Control)
        uiControl = theUiControl
        requestHandler = HttpService.CoordinatorRequestHandler.Singleton
    End Sub

    Public Sub Send(ByVal theNumberOfPipelinedRequests As Integer)
        For i As Integer = 0 To theNumberOfPipelinedRequests - 1
            Dim thread As New Thread(AddressOf SendRequest)
            thread.Name = String.Format("Request{0}", i)
            thread.IsBackground = True
            thread.Start()
        Next
    End Sub

    ' 此方法在后台线程上运行
    Sub SendRequest()
        Dim startTime As DateTime = DateTime.Now
        FireRequestSent()

        ' RequestHandler.Send 会阻塞，直到收到响应
        Dim sequenceNumber As Integer
        Dim response As String = requestHandler.Send(
            "http://localhost",
            startTime.ToString("HH:mm:ss.ffffff"),
            sequenceNumber)

        Dim responseTime As TimeSpan = DateTime.Now.Subtract(startTime)
        FireResponseReceived(sequenceNumber, response, responseTime)
    End Sub

    #Region "事件"

    ' 以下事件在 UI 线程上触发
    Public Delegate Sub RequestSentHandler()
    Public Event OnRequestSent As RequestSentHandler

    Sub FireRequestSent()
        uiControl.Invoke(New RequestSentHandler(AddressOf DoFireRequestSent))
    End Sub

    Sub DoFireRequestSent()
        RaiseEvent OnRequestSent()
    End Sub

    Public Delegate Sub ResponseReceivedHandler(
        ByVal theSequenceNumber As Integer,
        ByVal theResponse As String,
        ByVal theProcessingTime As TimeSpan)
    Public Event OnResponseReceived As ResponseReceivedHandler

    Sub FireResponseReceived(ByVal theSequenceNumber As Integer,
        ByVal theResponse As String,
        ByVal theProcessingTime As TimeSpan)
        uiControl.Invoke(New ResponseReceivedHandler(AddressOf DoFireResponseReceived),
            New Object() {theSequenceNumber, theResponse, theProcessingTime})
    End Sub

    Sub DoFireResponseReceived(ByVal theSequenceNumber As Integer,
        ByVal theResponse As String,
        ByVal theProcessingTime As TimeSpan)
        RaiseEvent OnResponseReceived(theSequenceNumber, theResponse, theProcessingTime)
    End Sub

    #End Region

End Class
```

当响应返回到 `Coordinator` 时，它会在请求线程上到达。`Coordinator` 使用事件来通知 `FormMain` 已发送的请求和已接收的响应。由于 `Coordinator` 负责系统中的所有线程处理，事件会在 UI 线程上触发，因此 `FormMain` 无需任何线程同步逻辑即可处理这些事件。为了在 UI 线程上触发事件，`Coordinator` 使用了一个名为 `uiControl` 的字段，该字段引用了一个在 UI 线程上创建的任意控件。通过此控件，`Coordinator` 调用 `Control.Invoke`，.NET Framework 使用它在 UI 线程上传递方法调用。在 VB .NET 代码中，`Fire` 方法分为两部分，因为 VB 不允许同时调用 `RaiseEvent` 和 `Control.Invoke`。在清单 12-24 中，`Fire` 方法使用 `Control.Invoke` 来调用 `DoFire` 方法，然后由 `DoFire` 方法调用 `RaiseEvent`。`DoFire` 方法从 `Fire` 方法内部在 UI 线程上被调用。

```vb
Public Event OnResponseReceived As ResponseReceivedHandler

Sub FireResponseReceived(ByVal theSequenceNumber As Integer, ByVal theResponse As String,
    ByVal theProcessingTime As TimeSpan)
    uiControl.Invoke(
        New ResponseReceivedHandler(AddressOf DoFireResponseReceived), New Object()
        {theSequenceNumber, theResponse, theProcessingTime})
End Sub

Sub DoFireResponseReceived(
    ByVal theSequenceNumber As Integer,
    ByVal theResponse As String,
    ByVal theProcessingTime As TimeSpan)
    RaiseEvent OnResponseReceived(theSequenceNumber, theResponse, theProcessingTime)
End Sub

#End Region
End Class
```

### HostEmulator 测试夹具

`HttpService` 测试环境的最后一部分是一个充当远程服务器的程序。该程序需要运行一个套接字监听器，并在辅助线程上处理请求，从而允许监听器在处理其他请求的同时接受新请求。我将这个程序称为 `HostEmulator`。图 12-15 显示了其用户界面。

**图 12-15.** *HostEmulator 程序的用户界面*

一个名为 `FormMain` 的类负责处理用户界面。一个 `Coordinator` 团队负责处理所有传入的流量，并在单独的线程上处理请求。图 12-16 显示了 `HostEmulator` 的基本类图。

**Coordinator 团队**

```
ConnectionListener
+Listen()
listener
FormMain
CoordinatorIncomingTraffic
ConnectionProcessor
incomingTraffic
connection
+Run()
+WaitForRequests()
request
RequestProcessor
+HandleRequest()
```

**图 12-16.** *HostEmulator 的基本类图*

`Coordinator` 团队右侧的三个类是工作者。`ConnectionListener` 是等待客户端连接的类。当连接到达时，`ConnectionListener` 向 `Coordinator` 触发一个事件。`Coordinator` 通过创建一个新的 `ConnectionProcessor` 并在单独的线程上运行它来做出响应。然后 `ConnectionProcessor` 在给定的连接上等待传入数据。

当数据到达时，`ConnectionProcessor` 向 `Coordinator` 触发一个事件，`Coordinator` 通过创建一个 `RequestProcessor` 对象来做出响应，该对象在另一个线程上运行。为每个 `RequestProcessor` 使用单独的线程允许同一连接在正在处理未完成的请求时继续接收其他请求。`RequestProcessor` 的任务是处理单个请求并返回响应。响应必须具有与请求相同的序列号。解析请求以从 HTTP 标头中提取序列号的任务被交给一个名为 `HttpRequest` 的小类，该类未在类图中显示。图 12-17 显示了 HostEmulator 的信号图。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

**551**

```
er
ic
aff
Tr
Listen
g
Listen
in
Listen
m
Run
ection
nco
**Connection**
tor
Conn
a
**Listener**
rdin
Idle
WaitForTenMs
OnIdle
Coo
ClientConnect
ClientConnected
OnClientConnect
**Coordinator**
**FormMain**
**IncomingTraffic**
cessor
ClientConnected
WaitForRequests
ClientConnected
OnClientConnect
WaitForRequests
ctionPro
RequestStarted
RequestStarted
OnRequestStarted
nne
**Connection**
Co
RequestProcessed
**Processor**
RequestProcessed
OnRequestProcessed
Idle
WaitForTenMs
OnIdle
RequestStarted
RequestStarted
OnRequestStarted
r
HandleRequest
ocesso
HandleRequest
tPr
uesq
**Request**
Re
**Processor**
Idle
SimulateProcessingTime
OnIdle
RequestProcessed
FireRequestProcessed
OnRequestProcessed
```

**图 12-17.** *HostEmulator 的信号图*

图中显示 `Coordinator` 对右侧的三个 Worker 对象进行静态绑定调用，这导致了 `Coordinator` 与 Worker 之间的类型耦合。为了消除这种耦合，你可以让 `Coordinator` 使用事件通知与 Worker 通信。这种方法会稍微复杂一些，因为你需要一个 JIT BuilderBinder，因为 `ConnectionProcessor` 和 `RequestProcessor` 是在客户端连接并发送请求时动态创建的。清单 12-25 和清单 12-26 展示了 `FormMain` 在 C# 和 VB .NET 中的实现要点。

**清单 12-25.** *FormMain 实现要点 (C#)*

```csharp
public class FormMain : System.Windows.Forms.Form
{
    int numberOfActiveConnections;
    int numberOfRequestsReceived;
    int numberOfRequestsInProgress;
    CoordinatorIncomingTraffic incomingTraffic;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**552**

第 12 章 ■ 案例研究 2：流水线化 HTTP 服务

```csharp
    public `FormMain`()
    {
        //...
        `ListenForRequests`();
    }

    void `ListenForRequests`()
    {
        `incomingTraffic` = new `CoordinatorIncomingTraffic`(this);
        `incomingTraffic`.`OnClientConnected` +=
            new `CoordinatorIncomingTraffic`.`ClientConnectedHandler`(`ClientConnected`);
        `incomingTraffic`.`OnRequestStarted` +=
            new `CoordinatorIncomingTraffic`.`RequestStartedHandler`(`RequestStarted`);
        `incomingTraffic`.`OnRequestProcessed` +=
            new `CoordinatorIncomingTraffic`.`RequestProcessedHandler`(`RequestProcessed`);
        `incomingTraffic`.`Run`();
    }

    private void `ClientConnected`()
    {
        `numberOfActiveConnections`++;
        `labelActiveConnections`.`Text` =
            `numberOfActiveConnections`.`ToString`();
    }

    public void `RequestStarted`()
    {
        `numberOfRequestsReceived`++;
        `labelRequestsReceived`.`Text` = `numberOfRequestsReceived`.`ToString`();
        `numberOfRequestsInProgress`++;
        `labelRequestsInProgress`.`Text` =
            `numberOfRequestsInProgress`.`ToString`();
    }

    public void `RequestProcessed`(`string` `theRequest`,
        `theSequenceNumber`,
        `int` `theDuration`, `string` `theResponse`)
    {
        `numberOfRequestsInProgress`--;
        `labelRequestsInProgress`.`Text` =
            `numberOfRequestsInProgress`.`ToString`();
        `ListViewItem` `item` =
```