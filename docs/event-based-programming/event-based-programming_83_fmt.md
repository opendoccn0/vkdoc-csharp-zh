# 第 13 章 ■ 案例研究 3：分布式工作流系统

**621**

```vb
Next

scheduledPartsDisplayed = partsList.TotalNumberOfScheduledParts
Next

End Sub

Private vehiclesToAssembleDisplayed As Integer = 0

Sub ShowVehiclesReadyForAssembly()

    Dim messages As System.Messaging.Message() =
        router.GetVehicleAssemblyMessages()

    If (vehiclesToAssembleDisplayed = messages.Length) Then
        Return
    End If

    Dim formatter As System.Messaging.XmlMessageFormatter
    formatter = New System.Messaging.XmlMessageFormatter(
        New Type() {GetType(WorkOrder)})

    ListViewVehiclesToAssemble.Items.Clear()

    For Each message As System.Messaging.Message In messages
        message.Formatter = formatter
        Dim wo As WorkOrder = DirectCast(message.Body, WorkOrder)
        Dim item As New ListViewItem(wo.Id)
        ListViewVehiclesToAssemble.Items.Add(item)
    Next

    vehiclesToAssembleDisplayed = messages.Length

End Sub

End Class
```

## 类 ScheduledPart

```vb
Public Class ScheduledPart

    Public workOrder As WorkOrder
    Public part As String
    Public deliveryDate As DateTime

    Public ReadOnly Property Id() As String
        Get
            Return workOrder.Id
        End Get
    End Property

    Public Sub New(ByVal theWorkOrder As WorkOrder, ByVal thePart As String, ByVal theDeliveryDate As DateTime)
        workOrder = theWorkOrder
        part = thePart
        deliveryDate = theDeliveryDate
    End Sub

End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**622**

第 13 章 ■ 案例研究 3：分布式工作流系统

## 类 WorkerPartsList

```vb
Public Class WorkerPartsList

    ' key is WorkOrder ID, value is an ArrayList of ScheduledParts
    Private partsList As New Hashtable

    Public ReadOnly Property List() As Hashtable
        Get
            Return partsList
        End Get
    End Property

    ' number of WorkOrders that are waiting for parts
    Public ReadOnly Property NumberOfWorkOrders() As Integer
        Get
            Return partsList.Count
        End Get
    End Property

    ' number of WorkOrders that are waiting for parts
    Public ReadOnly Property TotalNumberOfScheduledParts() As Integer
        Get
            Dim count As Integer = 0
            For Each scheduledParts As ArrayList In partsList.Values
                count += scheduledParts.Count
            Next
            Return count
        End Get
    End Property

    Public Sub AddPart(ByVal theWorkOrder As WorkOrder, ByVal thePart As String, ByVal theDeliveryDate As DateTime)
        Dim part As New ScheduledPart(theWorkOrder, thePart, theDeliveryDate)
        ' see if this WorkOrder already has pending parts
        Dim pendingParts As ArrayList =
            DirectCast(partsList(theWorkOrder.Id), ArrayList)
        If pendingParts Is Nothing Then
            ' no: create a new list and add it to the list
            pendingParts = New ArrayList
            partsList.Add(theWorkOrder.Id, pendingParts)
        End If
        pendingParts.Add(part)
    End Sub

    Public Sub Remove(ByVal theWorkOrder As WorkOrder)
        partsList.Remove(theWorkOrder.Id)
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**623**

```vb
' find the date of the latest part to
' be delivered for a given WorkOrder
Public Function GetDeliveryDate(ByVal theWorkOrderId As String) As DateTime
    Dim scheduledParts As ArrayList =
        DirectCast(partsList(theWorkOrderId), ArrayList)
    If scheduledParts Is Nothing Then Return DateTime.MinValue

    Dim latestDate As DateTime = DateTime.MinValue
    For Each part As ScheduledPart In scheduledParts
        If DateTime.op_GreaterThan(part.deliveryDate, latestDate) Then
            latestDate = part.deliveryDate
        End If
    Next
    Return latestDate
End Function

' returns an ArrayList of WorkOrders whose parts are available now
Public Function GetWorkToAssemble() As ArrayList
    Dim workOrdersReady As ArrayList = Nothing
    For Each workOrderId As String In partsList.Keys
        Dim deliveryDate As DateTime = GetDeliveryDate(workOrderId)
        If DateTime.op_GreaterThan(deliveryDate, DateTime.MinValue) AndAlso
           DateTime.op_LessThanOrEqual(deliveryDate, DateTime.Now) Then
            ' WorkOrder is ready
            If workOrdersReady Is Nothing Then
                workOrdersReady = New ArrayList
            End If
            Dim parts As ArrayList = DirectCast(partsList(workOrderId), ArrayList)
            If (parts.Count > 0) Then
                ' if there is at least one scheduled part, get its WorkOrder
                ' 父级。所有部件均对应同一个 `WorkOrderID`
                Dim part As ScheduledPart = DirectCast(parts(0), ScheduledPart)
                workOrdersReady.Add(part.workOrder)
            End If
        End If
    Next
    Return workOrdersReady
End Function
End Class
```

`' 类 Router`

```vb
Public Class Router
    Inherits System.ComponentModel.Component
    Public Sub SubmitForAssembly(ByVal theWorkOrder As WorkOrder)
        MessageQueueVehiclesToAssemble.Send(theWorkOrder)
    End Sub

    Public Function GetVehicleAssemblyMessages() As System.Messaging.Message()
        Return MessageQueueVehiclesToAssemble.GetAllMessages()
    End Function

    Public Sub New(ByVal Container As System.ComponentModel.IContainer)
        MyClass.New()
        'Required for Windows.Forms Class Composition Designer support
        Container.Add(Me)
        ' start waiting for the first incoming message
        MessageQueueOrders.BeginReceive()
    End Sub

    Public Sub New()
        MyBase.New()
        'This call is required by the Component Designer.
        InitializeComponent()
        ' start waiting for the first incoming message
        MessageQueueOrders.BeginReceive()
    End Sub

    Private Sub InitializeComponent()
        Me.MessageQueueOrders = New System.Messaging.MessageQueue
        Me.MessageQueueVehiclesToAssemble = New System.Messaging.MessageQueue
        '
        'MessageQueueOrders
        '
        Me.MessageQueueOrders.Path = "alessandra\Private$\AsapOrders"
        '
        'MessageQueueVehiclesToAssemble
        '
        Me.MessageQueueVehiclesToAssemble.Path = "alessandra\Private$\AsapVehiclesToAssemble"
    End Sub
#End Region

    Private Sub MessageQueueOrders_ReceiveCompleted(
        ByVal sender As Object,
        ByVal e As System.Messaging.ReceiveCompletedEventArgs)
        Handles MessageQueueOrders.ReceiveCompleted
        Dim formatter As New System.Messaging.XmlMessageFormatter(
            New Type() {GetType(WorkOrder)})
        Dim msg As System.Messaging.Message =
            MessageQueueOrders.EndReceive(e.AsyncResult)
        msg.Formatter = formatter
        Dim wo As WorkOrder = DirectCast(msg.Body, WorkOrder)
        ' start waiting for the next message
        MessageQueueOrders.BeginReceive()
        FireMessage(wo)
    End Sub

    Public Event OnMessage(ByVal theWorkOrder As WorkOrder)

    Private Sub FireMessage(ByVal theWorkOrder As WorkOrder)
        RaiseEvent OnMessage(theWorkOrder)
    End Sub
End Class
```

**车辆装配组件**

当 `WorkOrder` 被发布到 `AsapVehiclesToAssemble` 队列时，会向车辆装配组件发送通知。在生产系统中，车辆装配组件与制造车间交互，将指令下载到装配机器人。完成车辆装配后，`WorkOrder` 会被发送到工作流流程中的下一站，以生成客户发票。在本案例研究中，我忽略了物理车辆装配的细节，直接将 `WorkOrder` 传递到 `AsapVehiclesToInvoice` 队列。与零件调度组件类似，车辆装配组件使用 `Router` 与 MSMQ 消息队列交互。图 13-18 展示了简单车辆装配系统的设计。

`MSMQ`

`车辆装配`

`ReceiveCompleted`

`Order`

`Message`

`ReceiveCompleted`

`HandleOrder`

`Received`

`BeginReceive`

`Me`

`BeginReceive`

`ss`

`EndReceive`

`ag`

`EndReceive`

`eQueu`

`AsapVehiclesTo`

`e`

`AssembleQueue`

`Me`

`ss`

`ag`

`SubmitFor`

`Rout`

`Send`

`开票`

`Send`

`eQ`

`er`

`ue`

`ue`

`AsapVehiclesTo`

`InvoiceQueue`

`Router`

`FormMain`

**图 13-18.** *车辆装配系统的接线图* `FormMain` 是车辆装配的 UI 组件。在生产系统中，UI 会显示车辆装配过程的所有细节。在此示例中，UI 只是一个空白窗体。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**626**

第 13 章 ■ 案例研究 3：分布式工作流系统

C# 代码

**// 类 FormMain**

```csharp
public class FormMain : System.Windows.Forms.Form
{
    // …
    // manages connections to incoming and outgoing message queues
    Router router;
    public FormMain()
    {
        InitializeComponent();
        router = new Router();
        router.OnMessage += new Router.MessageHandler(HandleOrder);
    }

    private void HandleOrder(WorkOrder theWorkOrder)
    {
        // 工作订单已到达。跳过实际的车辆
        // 组装细节，直接开具发票
        router.SubmitForInvoicing(theWorkOrder);
    }

    // …
}
```

**// 类 Router**

```csharp
public class Router : System.ComponentModel.Component
{
    private System.Messaging.MessageQueue messageQueueVehiclesToAssemble;
    private System.Messaging.MessageQueue messageQueueVehiclesToInvoice;

    // …

    public Router()
    {
        // …
        messageQueueVehiclesToAssemble.BeginReceive();
    }

    private void InitializeComponent()
    {
        this.messageQueueVehiclesToAssemble = new System.Messaging.MessageQueue();
        this.messageQueueVehiclesToInvoice = new System.Messaging.MessageQueue();

        //
        // messageQueueVehiclesToAssemble
        //
        this.messageQueueVehiclesToAssemble.Path =
            "FormatName:DIRECT=OS:alessandra\\private$\\asapvehiclestoassemble";
        this.messageQueueVehiclesToAssemble.ReceiveCompleted +=
            new System.Messaging.ReceiveCompletedEventHandler(this.OrderReceived);

        //
        // messageQueueVehiclesToInvoice
        //
        this.messageQueueVehiclesToInvoice.Path =
            "FormatName:DIRECT=OS:alessandra\\private$\\asapvehiclestoinvoice";
    }

    public void SubmitForInvoicing(WorkOrder theWorkOrder)
    {
        messageQueueVehiclesToInvoice.Send(theWorkOrder);
    }

    private void OrderReceived(object sender,
        System.Messaging.ReceiveCompletedEventArgs e)
    {
        System.Messaging.XmlMessageFormatter formatter =
            new System.Messaging.XmlMessageFormatter(new Type[]
            {typeof(WorkOrder) } );
        System.Messaging.Message msg =
            messageQueueVehiclesToAssemble.EndReceive(e.AsyncResult);
        msg.Formatter = formatter;
        WorkOrder workOrder = msg.Body as WorkOrder;

        // 开始等待下一条消息
        messageQueueVehiclesToAssemble.BeginReceive();
        FireMessage(workOrder);
    }

    public delegate void MessageHandler(WorkOrder theWorkOrder);
    public event MessageHandler OnMessage;

    void FireMessage(WorkOrder theWorkOrder)
    {
        if (OnMessage != null)
            OnMessage(theWorkOrder);
    }
}
```

## 发票处理组件

当车辆装配组件将一条 `WorkOrder` 消息发布到 `AsapVehiclesToInvoice` 队列时，会向发票处理组件发送一个通知。在生产系统中，该组件将生成发票、打印并发送给客户。在这个简化的案例研究中，发票处理组件仅将订购车辆的部分信息显示在屏幕上，如图 13-19 所示。

![Image 22](img/index-633_1.png)

### 图 13-19. 发票处理组件的用户界面

关于实际生成发票的细节在此并非重点，因此已省略。发票处理组件的设计相当直接，并且与车辆装配系统有许多共同之处，您可以从图 13-20 的接线图中看出这一点。

### 图 13-20. 发票处理组件的接线图

```vbnet
' 类 FormMain
Public Class FormMain
    Inherits System.Windows.Forms.Form

    ' 管理传入和传出消息队列的连接
    Private router As Router

    Public Sub New()
        MyBase.New()
        'Windows 窗体设计器需要此调用。
        InitializeComponent()
        router = New Router
        AddHandler router.OnMessage, AddressOf HandleOrder
    End Sub

    Private Sub HandleOrder(ByVal theWorkOrder As WorkOrder)
        ' 工作订单已到达。跳过实际的车辆
        ' 组装细节，直接开具发票
        router.SubmitForInvoicing(theWorkOrder)
    End Sub

    ' …
End Class

' 类 Router
Public Class Router
    Inherits System.ComponentModel.Component

    Public Sub New(ByVal Container As System.ComponentModel.IContainer)
        MyClass.New()
        'Windows 窗体类组合设计器需要此调用
        Container.Add(Me)
        MessageQueueVehiclesToAssemble.BeginReceive()
    End Sub

    Public Sub New()
        MyBase.New()
        '组件设计器需要此调用。
        InitializeComponent()
        MessageQueueVehiclesToAssemble.BeginReceive()
    End Sub

    ' …

    Private Sub InitializeComponent()
        Me.MessageQueueVehiclesToInvoice = New System.Messaging.MessageQueue
        Me.MessageQueueVehiclesToAssemble = New System.Messaging.MessageQueue

        '
        'MessageQueueVehiclesToInvoice
        '
        Me.MessageQueueVehiclesToInvoice.Path = "FormatName:DIRECT=OS:alessandra\private$\asapvehiclestoinvoice"
        '
        'MessageQueueVehiclesToAssemble
        '
        Me.MessageQueueVehiclesToAssemble.Path = "FormatName:DIRECT=OS:alessandra\private$\asapvehiclestoassemble"
    End Sub

    #End Region

    Public Sub SubmitForInvoicing(ByVal theWorkOrder As WorkOrder)
        MessageQueueVehiclesToInvoice.Send(theWorkOrder)
    End Sub
```

```vb
Private Sub MessageQueueVehiclesToAssemble_ReceiveCompleted(
    ByVal sender As Object,
    ByVal e As System.Messaging.ReceiveCompletedEventArgs)
    Handles MessageQueueVehiclesToAssemble.ReceiveCompleted

    Dim formatter As New System.Messaging.XmlMessageFormatter(
        New Type() {GetType(WorkOrder)})
    Dim msg As System.Messaging.Message =
        MessageQueueVehiclesToAssemble.EndReceive(e.AsyncResult)
    msg.Formatter = formatter
    Dim wo As WorkOrder = DirectCast(msg.Body, WorkOrder)

    ' 开始等待下一条消息
    MessageQueueVehiclesToAssemble.BeginReceive()
    FireMessage(wo)
End Sub

Public Event OnMessage(ByVal theWorkOrder As WorkOrder)

Private Sub FireMessage(ByVal theWorkOrder As WorkOrder)
    RaiseEvent OnMessage(theWorkOrder)
End Sub

End Class
```

### C# 代码

# 第 13 章 ■ 案例研究 3：分布式工作流系统

```csharp
// class FormMain
public class FormMain : System.Windows.Forms.Form
{
    // ...
    // 管理传入和传出消息队列的连接
    Router router;

    public FormMain()
    {
        InitializeComponent();
        System.Threading.Thread.CurrentThread.Name = "用户界面";

        router = new Router();
        router.OnMessage += new Router.MessageHandler(HandleOrder);
    }

    delegate void WorkOrderHandler(WorkOrder theWorkOrder);

    private void HandleOrder(WorkOrder theWorkOrder)
    {
        // 在 UI 线程上处理订单
        this.Invoke(new WorkOrderHandler(DoHandleOrder), new object[] {theWorkOrder});
    }

    int invoiceCount = 0;

    private void DoHandleOrder(WorkOrder theWorkOrder)
    {
        // 仅更新显示的信息
        invoiceCount++;
        labelInvoicesGenerated.Text = invoiceCount.ToString();
        labelModel.Text = theWorkOrder.Model;
        labelStyle.Text = theWorkOrder.Style;
        labelColor.Text = theWorkOrder.Color;

        string options = string.Empty;
        for (int i = 0; i < theWorkOrder.Options.Length; i++)
            options += string.Format("{0};", theWorkOrder.Options[i].Name);
        labelOptions.Text = options;
    }

    [STAThread]
    static void Main()
    {
        Application.Run(new FormMain());
    }
}

// class Router
public class Router : System.ComponentModel.Component
{
    private System.Messaging.MessageQueue messageQueueVehiclesToInvoice;
    // ...

    public Router(System.ComponentModel.IContainer container)
    {
        // ...
        messageQueueVehiclesToInvoice.BeginReceive();
    }

    public Router()
    {
        // ...
        messageQueueVehiclesToInvoice.BeginReceive();
    }

    private void InitializeComponent()
    {
        this.messageQueueVehiclesToInvoice = new System.Messaging.MessageQueue();

        //
        // messageQueueVehiclesToInvoice
        //
        this.messageQueueVehiclesToInvoice.Path =
            "FormatName:DIRECT=OS:alessandra\\private$\\asapvehiclestoinvoice";
        this.messageQueueVehiclesToInvoice.ReceiveCompleted +=
            new System.Messaging.ReceiveCompletedEventHandler(this.OrderReceived);
    }

    private void OrderReceived(object sender,
        System.Messaging.ReceiveCompletedEventArgs e)
    {
        System.Messaging.XmlMessageFormatter formatter =
            new System.Messaging.XmlMessageFormatter(new Type[] {typeof(WorkOrder)});
        System.Messaging.Message msg =
            messageQueueVehiclesToInvoice.EndReceive(e.AsyncResult);
        msg.Formatter = formatter;
        WorkOrder workOrder = msg.Body as WorkOrder;
        // 开始等待下一条消息
        messageQueueVehiclesToInvoice.BeginReceive();
        FireMessage(workOrder);
    }

    public delegate void MessageHandler(WorkOrder theWorkOrder);
    public event MessageHandler OnMessage;

    void FireMessage(WorkOrder theWorkOrder)
    {
        if (OnMessage != null)
            OnMessage(theWorkOrder);
    }
}
```

## VB .NET 代码

```vb
' 类 FormMain
Public Class FormMain
    Inherits System.Windows.Forms.Form

    ' 管理传入和传出消息队列的连接
    Private router As Router

    Public Sub New()
        MyBase.New()
        '此调用由 Windows 窗体设计器要求。
        InitializeComponent()
        router = New Router
        AddHandler router.OnMessage, AddressOf HandleOrder
    End Sub

    Private Sub HandleOrder(ByVal theWorkOrder As WorkOrder)
        ' 已收到一个 WorkerOrder。跳过实际的车辆
        ' 组装细节，直接开具发票
        router.SubmitForInvoicing(theWorkOrder)
    End Sub

    ' …
End Class

' 类 Router
Public Class Router
    Inherits System.ComponentModel.Component

    Public Sub New(ByVal Container As System.ComponentModel.IContainer)
        MyClass.New()
        'Required for Windows.Forms Class Composition Designer support
        Container.Add(Me)
        MessageQueueVehiclesToAssemble.BeginReceive()
    End Sub

    Public Sub New()
        MyBase.New()
        '此调用由组件设计器要求。
        InitializeComponent()
        MessageQueueVehiclesToAssemble.BeginReceive()
    End Sub

    ' …
    Private Sub InitializeComponent()
        Me.MessageQueueVehiclesToInvoice = New System.Messaging.MessageQueue
        Me.MessageQueueVehiclesToAssemble = New System.Messaging.MessageQueue
        '
        'MessageQueueVehiclesToInvoice
        '
        Me.MessageQueueVehiclesToInvoice.Path = "FormatName:DIRECT=OS:alessandra\private$\asapvehiclestoinvoice"
        '
        'MessageQueueVehiclesToAssemble
        '
        Me.MessageQueueVehiclesToAssemble.Path = "FormatName:DIRECT=OS:alessandra\private$\asapvehiclestoassemble"
    End Sub

    Public Sub SubmitForInvoicing(ByVal theWorkOrder As WorkOrder)
        MessageQueueVehiclesToInvoice.Send(theWorkOrder)
    End Sub

    Private Sub MessageQueueVehiclesToAssemble_ReceiveCompleted(
        ByVal sender As Object,
        ByVal e As System.Messaging.ReceiveCompletedEventArgs) Handles MessageQueueVehiclesToAssemble.ReceiveCompleted
        Dim formatter As New System.Messaging.XmlMessageFormatter(New Type() {GetType(WorkOrder)})
        Dim msg As System.Messaging.Message = MessageQueueVehiclesToAssemble.EndReceive(e.AsyncResult)
        msg.Formatter = formatter
        Dim wo As WorkOrder = DirectCast(msg.Body, WorkOrder)
        ' 开始等待下一条消息
        MessageQueueVehiclesToAssemble.BeginReceive()
        FireMessage(wo)
    End Sub

    Public Event OnMessage(ByVal theWorkOrder As WorkOrder)

    Private Sub FireMessage(ByVal theWorkOrder As WorkOrder)
        RaiseEvent OnMessage(theWorkOrder)
    End Sub
End Class
```

## 系统中使用的通用类型

ASAP Cars 系统与大多数系统一样，依赖于一系列在多个组件中使用的 `UDT`（用户定义类型）。在本案例研究中只有两个这样的 `UDT`，但一个典型系统会包含更多。所有这些类型都打包在一个名为 `CommonTypes` 的组件中，如图 13-21 所示。

通过将所有常用类型打包到单个组件中，整个系统的耦合度得以保持在最低水平。图 13-22 中的耦合图显示了与 `CommonTypes` 存在类型耦合的组件。