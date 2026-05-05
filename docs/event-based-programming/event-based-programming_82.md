# 第 13 章 ■ 案例研究 3：分布式工作流系统

```csharp
public delegate ArrayList GetOptionsHandler(string theModel, string theStyle); 
public event GetOptionsHandler OnGetOptions;

ArrayList FireGetOptions(string theModel, string theStyle)
{
    if (OnGetOptions == null)
        return null;
    return OnGetOptions(theModel, theStyle);
}

public delegate void SubmitOrderHandler(string theModel, string theStyle, Color theColor, PricedItem[] theOptions);
public event SubmitOrderHandler OnSubmitOrder;

void FireSubmitOrder(string theModel, string theStyle,
    Color theColor, PricedItem[] theOptions)
{
    if (OnSubmitOrder != null)
        OnSubmitOrder(theModel, theStyle, theColor, theOptions);
}

public delegate decimal ComputeCostOfOptionsHandler(PricedItem[] theOptionsSelected); 
public event ComputeCostOfOptionsHandler OnComputeCostOfOptions; 

decimal FireComputeCostOfOptions(PricedItem[] theOptionsSelected)
{
    if (OnComputeCostOfOptions == null)
        return 0;
    return OnComputeCostOfOptions(theOptionsSelected);
}
```

```csharp
// 类 CoordinatorOrderEntry
public class CoordinatorOrderEntry
{
    public Color[] GetColors(string theModel, string theStyle)
    {
        return FireGetColors(theModel, theStyle);
    }

    // 返回的 ArrayList 中的每个条目都是一个 PriceItem[]
    public ArrayList GetOptions(string theModel, string theStyle)
    {
        return FireGetOptions(theModel, theStyle);
    }

    public string[] GetStyles(string theModel)
    {
        return FireGetStyles(theModel);
    }

    public void SubmitOrder(string theModel, string theStyle, Color theColor, PricedItem[] theOptions)
    {
        FireSubmit(theModel, theStyle, theColor, theOptions);
    }

    public decimal ComputeCostOfOptions(PricedItem[] theOptions)
    {
        decimal totalPrice = 0;
        foreach (PricedItem option in theOptions)
            totalPrice += option.Cost;
        return totalPrice;
    }

    public delegate string[] GetStylesHandler(string theModel);
    public event GetStylesHandler OnGetStyles;

    string[] FireGetStyles(string theModel)
    {
        if (OnGetStyles == null)
            return null;
        return OnGetStyles(theModel);
    }

    public delegate Color[] GetColorsHandler(string theModel, string theStyle); 
    public event GetColorsHandler OnGetColors;

    Color[] FireGetColors(string theModel, string theStyle)
    {
        if (OnGetColors == null)
            return null;
        return OnGetColors(theModel, theStyle);
    }

    // 返回的 ArrayList 中的每个条目都是一个 PriceItem[]
    public delegate ArrayList GetOptionsHandler(string theModel, string theStyle); 
    public event GetOptionsHandler OnGetOptions;

    ArrayList FireGetOptions(string theModel, string theStyle)
    {
        if (OnGetOptions == null)
            return null;
        return OnGetOptions(theModel, theStyle);
    }

    public delegate void SubmitHandler(string theModel, string theStyle, Color theColor, PricedItem[] theOptions);
    public event SubmitHandler OnSubmit;

    void FireSubmit(string theModel, string theStyle, Color theColor, PricedItem[] theOptions)
    {
        if (OnSubmit != null)
            OnSubmit(theModel, theStyle, theColor, theOptions);
    }
}
```

```csharp
// 类 Router
public class Router
{
    OrderProcessor.OrderSystem orderSystem;

    public Router()
    {
        EstablishConnectionToServer();
    }

    void EstablishConnectionToServer()
    {
        try
        {
            string configFile = System.Windows.Forms.Application.ExecutablePath + ".config";
            RemotingConfiguration.Configure(configFile);
            orderSystem = (OrderProcessor.OrderSystem)Activator.GetObject(
                typeof(OrderProcessor.OrderSystem),
                "tcp://localhost:8011/AsapOrders");
        }
        catch (Exception ex)
        {
            throw new Exception("无法连接到订单处理服务器。详细信息：\n\n" + ex.Message);
        }
    }

    public void SubmitOrder(string theModel, string theStyle,
        Color theColor, PricedItem[] theOptions)
    {
        orderSystem.SubmitOrder(theModel, theStyle, theColor, theOptions);
    }

    public string[] GetModels()
    {
        return orderSystem.GetModels();
    }

    public string[] GetStyles(string theModel)
    {
        return orderSystem.GetStyles(theModel);
    }
}
```


```csharp
public Color[] GetColors(string theModel, string theStyle)
{
    return orderSystem.GetColors(theModel, theStyle);
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**584**

## 第 13 章 ■ 案例研究 3：分布式工作流系统

```csharp
// 返回数组中的每个条目都是一个 PricedItem[]
public ArrayList GetOptions(string theModel, string theStyle)
{
    return orderSystem.GetOptions(theModel, theStyle);
}
```

### OrderEntry 测试夹具组件

```csharp
public class FormMain : System.Windows.Forms.Form
{
    Asap.Cars.OrderEntry.WorkerOrderEntry workerOrderEntry;
    Asap.Cars.OrderEntry.CoordinatorOrderEntry coordinatorOrderEntry;

    public FormMain()
    {
        InitializeComponent();

        // 构建所有内容
        workerOrderEntry = new Asap.Cars.OrderEntry.WorkerOrderEntry();
        coordinatorOrderEntry = new Asap.Cars.OrderEntry.CoordinatorOrderEntry();

        // 绑定所有内容
        workerOrderEntry.OnGetColors +=
            new GetColorsHandler(coordinatorOrderEntry.GetColors);
        workerOrderEntry.OnGetOptions +=
            new WorkerOrderEntry.GetOptionsHandler(coordinatorOrderEntry.GetOptions);
        workerOrderEntry.OnGetStyles +=
            new WorkerOrderEntry.GetStylesHandler(coordinatorOrderEntry.GetStyles);
        workerOrderEntry.OnSubmitOrder +=
            new WorkerOrderEntry.SubmitOrderHandler(coordinatorOrderEntry.SubmitOrder);
        workerOrderEntry.OnComputeCostOfOptions +=
            new WorkerOrderEntry.ComputeCostOfOptionsHandler(
                coordinatorOrderEntry.ComputeCostOfOptions);

        coordinatorOrderEntry.OnGetColors +=
            new CoordinatorOrderEntry.GetColorsHandler(
                coordinatorOrderEntry.OnGetColors);
        coordinatorOrderEntry.OnGetOptions +=
            new CoordinatorOrderEntry.GetOptionsHandler(
                coordinatorOrderEntry.OnGetOptions);
        coordinatorOrderEntry.OnGetStyles +=
            new CoordinatorOrderEntry.GetStylesHandler(
                coordinatorOrderEntry.OnGetStyles);
        coordinatorOrderEntry.OnSubmit +=
            new CoordinatorOrderEntry.SubmitHandler(coordinatorOrderEntry.OnSubmit);

        // 设置 UI 元素
        Controls.Add(workerOrderEntry.panelMain);
        string[] models = new string[] {"型号 1", "型号 2", "型号 3"};
        workerOrderEntry.PopulateModels(models);
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**585**

```csharp
    // ...

    [STAThread]
    static void Main()
    {
        Application.Run(new FormMain());
    }

    private string[] coordinatorOrderEntry.OnGetModels()
    {
        string[] models = new string[] {"型号 1", "型号 2", "型号 3"};
        return models;
    }

    private Color[] coordinatorOrderEntry.OnGetColors(string theModel, string theStyle)
    {
        Color[] colors = new Color[] {Color.White, Color.Navy, Color.Lavender};
        return colors;
    }

    private ArrayList coordinatorOrderEntry.OnGetOptions(string theModel, string theStyle)
    {
        ArrayList options = new ArrayList();
        ArrayList category1 = new ArrayList();
        PricedItem[] category1Items = new PricedItem[] {
            new PricedItem("类别 1", 0),
            new PricedItem("选项 1", 111),
            new PricedItem("选项 2", 222),
            new PricedItem("选项 3", 333)};
        options.Add(category1Items);

        ArrayList category2 = new ArrayList();
        PricedItem[] category2Items = new PricedItem[] {
            new PricedItem("类别 2", 0),
            new PricedItem("选项 11", 777),
            new PricedItem("选项 22", 888),
            new PricedItem("选项 33", 999)};
        options.Add(category2Items);

        return options;
    }

    private string[] coordinatorOrderEntry.OnGetStyles(string theModel)
    {
        string[] styles = new string[] {"样式 1", "样式 2", "样式 3"};
        return styles;
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**586**

```csharp
    private void coordinatorOrderEntry.OnSubmit(string theModel, string theStyle,
        Color theColor,
        PricedItem[] theOptions)
    {
        string s = string.Format("型号=[{0}] 样式=[{1}] 颜色=[{2}]", theModel, theStyle, theColor);
        for (int i = 0; i < theOptions.Length; i++)
            s += string.Format(" 选项[{0}]=[{1}]", i, theOptions[i].Name);
        MessageBox.Show(s, "订单已提交");
    }
}
```

## VB .NET 代码

### OrderEntry 组件

**' App.config**

```xml
<configuration>
    <system.runtime.remoting>
        <application>
            <service>
                <wellknown
                    type="OrderProcessor.OrderSystem, OrderProcessor"
```


```xml
<configuration>
  <system.runtime.remoting>
    <application>
      <service>
        <wellknown mode="Singleton" url="tcp://localhost:8011/AsapOrders" />
      </service>
    </application>
  </system.runtime.remoting>
</configuration>

**`FormMain` 类**

```vb
Public Class FormMain
    Inherits System.Windows.Forms.Form

    Private workerOrderEntry As WorkerOrderEntry
    Private coordinatorOrderEntry As CoordinatorOrderEntry
    Private router As Router

    Sub Build()
        workerOrderEntry = New WorkerOrderEntry
        coordinatorOrderEntry = New CoordinatorOrderEntry
        router = New Router
    End Sub

    Sub Bind()
        workerOrderEntry.OnGetColors = AddressOf coordinatorOrderEntry.GetColors '委托
        workerOrderEntry.OnGetOptions = AddressOf coordinatorOrderEntry.GetOptions '委托
        workerOrderEntry.OnGetStyles = AddressOf coordinatorOrderEntry.GetStyles '委托
        AddHandler workerOrderEntry.OnSubmitOrder, AddressOf coordinatorOrderEntry.SubmitOrder '事件
        workerOrderEntry.OnComputeCostOfOptions = AddressOf coordinatorOrderEntry.ComputeCostOfOptions '委托
        coordinatorOrderEntry.OnGetColors = AddressOf router.GetColors '委托
        coordinatorOrderEntry.OnGetOptions = AddressOf router.GetOptions '委托
        coordinatorOrderEntry.OnGetStyles = AddressOf router.GetStyles '委托
        AddHandler coordinatorOrderEntry.OnSubmit, AddressOf router.SubmitOrder '事件
    End Sub

    Sub SetupUi()
        Controls.Add(workerOrderEntry.PanelMain)
        PopulateModels()
    End Sub

    Sub PopulateModels()
        Try
            Dim models As String() = router.GetModels()
            workerOrderEntry.PopulateModels(models)
        Catch ex As Exception
            Dim msg As String = String.Format("启动订单录入程序前，必须确保服务器正在运行。" +
                "要运行服务器，请启动 OrderProcessingHostProgram.exe。\n" +
                "异常详细信息：[{0}]", ex.Message)
            MessageBox.Show(msg, "连接服务器时发生异常")
            Throw ex
        End Try
    End Sub

    Public Sub New()
        MyBase.New()
        '此调用是 Windows 窗体设计器所必需的。
        InitializeComponent()
        Build()
        Bind()
        SetupUi()
    End Sub
    ' …
End Class
```

**`WorkerOrderEntry` 类**

```vb
Public Class WorkerOrderEntry
    Inherits System.Windows.Forms.UserControl

    Public Sub New()
        MyBase.New()
        '此调用是 Windows 窗体设计器所必需的。
        InitializeComponent()
    End Sub
    ' …

    Private Sub ComboBoxModel_SelectedIndexChanged(
        ByVal sender As Object, e As System.EventArgs) Handles ComboBoxModel.SelectedIndexChanged
        ComboBoxStyle.Items.Clear()
        Dim model As String = ComboBoxModel.Text
        Dim styles As String() = FireGetStyles(model)
        If styles Is Nothing Then Return
        If styles.Length = 0 Then Return
        ComboBoxStyle.Items.AddRange(styles)
        ComboBoxStyle.SelectedIndex = 0
    End Sub

    Private Sub ComboBoxStyle_SelectedIndexChanged(
        ByVal sender As Object, ByVal e As System.EventArgs) Handles ComboBoxStyle.SelectedIndexChanged
        TreeViewOptions.Nodes.Clear()
        Dim model As String = ComboBoxModel.Text
        Dim style As String = ComboBoxStyle.Text
        Dim options As ArrayList = FireGetOptions(model, style)
        If Not options Is Nothing Then
            PopulateOptions(options)
        End If

        Dim colors As Color() = FireGetColors(model, style)
        ComboBoxColor.Items.Clear()
        If colors Is Nothing Then Return
        If colors.Length = 0 Then Return
        For Each clr As Color In colors
            ComboBoxColor.Items.Add(clr.ToKnownColor().ToString())
        Next
        ComboBoxColor.SelectedIndex = 0
    End Sub
    ' Options 中的每个条目都是一个 PricedItem 数组。在每个数组中，
    ' 第一个元素是选项类别，其余元素是该类别下的具体选项。
End Class
```

**共享 `Sub Main()`**

```vb
Shared Sub Main()
    Dim formMain As FormMain = Nothing
    Try
        formMain = New FormMain
    Catch ex As Exception
        ' 异常通常发生在客户端无法连接到服务器时
        MessageBox.Show(ex.Message, "发生异常")
        Return
    End Try
    Application.Run(formMain)
End Sub
```



```vb
Sub PopulateOptions(ByVal theOptions As ArrayList)

    If theOptions Is Nothing Then Return

    For Each options As PricedItem() In theOptions

        PopulateOption(options)

    Next

    TreeViewOptions.ExpandAll()

End Sub

' 第一项是类别，其余项是选项

Sub PopulateOption(ByVal theOptions As PricedItem())

    If theOptions.Length = 0 Then Return

    Dim category As PricedItem = theOptions(0)

    Dim categoryNode As New TreeNode(category.Name)

    categoryNode.Tag = category

    TreeViewOptions.Nodes.Add(categoryNode)

    For i As Integer = 1 To theOptions.Length - 1

        Dim opt As PricedItem = theOptions(i)

        Dim node As New TreeNode(opt.Name)

        node.Tag = opt

        categoryNode.Nodes.Add(node)

    Next

End Sub

Sub PopulateOption(ByVal theNode As TreeNode, ByVal theOptions As PricedItem())

    For Each opt As PricedItem In theOptions

        Dim node As New TreeNode(opt.Name)

        theNode.Nodes.Add(node)

    Next

End Sub

Public Sub PopulateModels(ByVal theModels As String())

    ComboBoxModel.Items.Clear()

    If theModels Is Nothing Then Return

    If theModels.Length = 0 Then Return

    ComboBoxModel.Items.AddRange(theModels)

    ComboBoxModel.SelectedIndex = 0

End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**590**

第 13 章 ■ 案例研究 3：分布式工作流系统

```vb
Private Sub TreeViewOptions_AfterCheck(

    ByVal sender As Object,

    ByVal e As System.Windows.Forms.TreeViewEventArgs)

    Handles TreeViewOptions.AfterCheck

    Dim node As TreeNode = e.Node

    If node Is Nothing Then Return

    If IsCategoryNode(node) Then

        ' 选中或取消选中所有子选项

        For Each childNode As TreeNode In node.Nodes

            childNode.Checked = node.Checked

        Next

    Else

        ' 必须是选项节点

        UpdateOptionsCost()

    End If

End Sub

Function IsCategoryNode(ByVal theNode As TreeNode) As Boolean

    ' 类别节点位于根级别

    Return theNode.Parent Is Nothing

End Function

Sub UpdateOptionsCost()

    Dim optionsSelected As New ArrayList

    ' 获取所有已选选项的列表

    For Each categoryNode As TreeNode In TreeViewOptions.Nodes

        For Each optionNode As TreeNode In categoryNode.Nodes

            If optionNode.Checked Then

                optionsSelected.Add(optionNode.Tag)

            End If

        Next

    Next

    ' 计算选项总成本并显示结果

    Dim options As PricedItem() =

        DirectCast(optionsSelected.ToArray(GetType(PricedItem)), PricedItem())

    Dim totalPrice As Decimal = FireComputeCostOfOptions(options)

    LabelTotalPrice.Text = totalPrice.ToString("C") ' 以货币格式显示

End Sub

Private Sub ButtonSubmit_Click(ByVal sender As Object,

    ByVal e As System.EventArgs)

    Handles ButtonSubmit.Click

    Dim options As New ArrayList

    For Each categoryNode As TreeNode In TreeViewOptions.Nodes

        For Each optionNode As TreeNode In categoryNode.Nodes

            If optionNode.Checked Then

                options.Add(optionNode.Tag)

            End If

        Next

    Next
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 13 章 ■ 案例研究 3：分布式工作流系统

**591**

```vb
    Dim items As PricedItem() = DirectCast(options.ToArray(GetType(PricedItem)), PricedItem())

    Dim clr As Color = Color.FromName(ComboBoxColor.Text)

    FireSubmitOrder(ComboBoxModel.Text, ComboBoxStyle.Text, clr, items)

End Sub

Public Delegate Function GetStylesHandler(ByVal theModel As String) As String()

Public OnGetStyles As GetStylesHandler

Function FireGetStyles(ByVal theModel As String) As String()

    If OnGetStyles Is Nothing Then Return Nothing

    Return OnGetStyles(theModel)

End Function

Public Delegate Function GetColorsHandler(ByVal theModel As String,

    ByVal theStyle As String) As Color()

Public OnGetColors As GetColorsHandler

Function FireGetColors(ByVal theModel As String,

    ByVal theStyle As String) As Color()

    If OnGetColors Is Nothing Then Return Nothing

    Return OnGetColors(theModel, theStyle)

End Function

Public Delegate Function GetOptionsHandler(ByVal theModel As String,

    ByVal theStyle As String) As ArrayList

Public OnGetOptions As GetOptionsHandler

Function FireGetOptions(ByVal theModel As String,

    ByVal theStyle As String) As ArrayList

    If OnGetOptions Is Nothing Then Return Nothing

    Return OnGetOptions(theModel, theStyle)

End Function

Public Event OnSubmitOrder(ByVal theModel As String,
```



```vbnet
ByVal theStyle As String,
ByVal theColor As Color,
ByVal theOptions As PricedItem() )

Sub FireSubmitOrder(ByVal theModel As String,
ByVal theStyle As String,
ByVal theColor As Color,
ByVal theOptions As PricedItem() )

RaiseEvent OnSubmitOrder(theModel, theStyle, theColor, theOptions)
End Sub

Public Delegate Function ComputeCostOfOptionsHandler(
ByVal theOptionsSelected As PricedItem() ) As Decimal

Public OnComputeCostOfOptions As ComputeCostOfOptionsHandler
Function FireComputeCostOfOptions(ByVal theOptionsSelected As PricedItem()) As Decimal
If OnComputeCostOfOptions Is Nothing Then Return Nothing
Return OnComputeCostOfOptions(theOptionsSelected)
End Function

End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**592**

第 13 章 ■ 案例研究 3：分布式工作流系统

**' 类 CoordinatorOrderEntry**

```vbnet
Public Class CoordinatorOrderEntry

Public Function GetColors(ByVal theModel As String,
ByVal theStyle As String) As Color()
Return FireGetColors(theModel, theStyle)
End Function

' 返回的 ArrayList 中的每个条目都是一个 PriceItem[]
Public Function GetOptions(ByVal theModel As String,
ByVal theStyle As String) As ArrayList
Return FireGetOptions(theModel, theStyle)
End Function

Public Function GetStyles(ByVal theModel As String) As String()
Return FireGetStyles(theModel)
End Function

Public Sub SubmitOrder(ByVal theModel As String,
ByVal theStyle As String,
ByVal theColor As Color,
ByVal theOptions As PricedItem() )
FireSubmit(theModel, theStyle, theColor, theOptions)
End Sub

Public Function ComputeCostOfOptions(ByVal theOptions As PricedItem() ) As Decimal
Dim totalPrice As Decimal = 0
For Each opt As PricedItem In theOptions
totalPrice += opt.Cost
Next
Return totalPrice
End Function

Public Delegate Function GetStylesHandler(ByVal theModel As String) As String()
Public OnGetStyles As GetStylesHandler
Function FireGetStyles(ByVal theModel As String) As String()
If OnGetStyles Is Nothing Then Return Nothing
Return OnGetStyles(theModel)
End Function

Public Delegate Function GetColorsHandler(ByVal theModel As String,
ByVal theStyle As String) As Color()
Public OnGetColors As GetColorsHandler
Function FireGetColors(ByVal theModel As String,
ByVal theStyle As String) As Color()
If OnGetColors Is Nothing Then Return Nothing
Return OnGetColors(theModel, theStyle)
End Function
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 13 章 ■ 案例研究 3：分布式工作流系统

**593**

' 返回的 ArrayList 中的每个条目都是一个 PriceItem

```vbnet
Public Delegate Function GetOptionsHandler(ByVal theModel As String,
ByVal theStyle As String) As ArrayList
Public OnGetOptions As GetOptionsHandler
Function FireGetOptions(ByVal theModel As String,
ByVal theStyle As String) As ArrayList
If OnGetOptions Is Nothing Then Return Nothing
Return OnGetOptions(theModel, theStyle)
End Function

Public Event OnSubmit(ByVal theModel As String,
ByVal theStyle As String,
ByVal theColor As Color,
ByVal theOptions As PricedItem() )
Sub FireSubmit(ByVal theModel As String,
ByVal theStyle As String,
ByVal theColor As Color,
ByVal theOptions As PricedItem() )
RaiseEvent OnSubmit(theModel, theStyle, theColor, theOptions)
End Sub

End Class
```

**' 类 Router**

```vbnet
Public Class Router
Private orderSystem As OrderProcessor.OrderSystem

Public Sub New()
EstablishConnectionToServer()
End Sub

Sub EstablishConnectionToServer()
Try
Dim configFile As String =
System.Windows.Forms.Application.ExecutablePath + ".config"
RemotingConfiguration.Configure(configFile)
orderSystem =
DirectCast(Activator.GetObject(GetType(OrderProcessor.OrderSystem),
"tcp://localhost:8011/AsapOrders"),
OrderProcessor.OrderSystem)
Catch ex As Exception
Throw New Exception("无法连接到订单处理服务器。 " +
"详细信息：\n\n" + ex.Message)
End Try
End Sub

Public Sub SubmitOrder(ByVal theModel As String,
ByVal theStyle As String,
ByVal theColor As Color,
ByVal theOptions As PricedItem() )
orderSystem.SubmitOrder(theModel, theStyle, theColor, theOptions)
End Sub
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

**594**

# 第 13 章 ■ 案例研究 3：分布式工作流系统

```
Public Function GetModels() As String()
    Return orderSystem.GetModels()
End Function

Public Function GetStyles(ByVal theModel As String) As String()
    Return orderSystem.GetStyles(theModel)
End Function

Public Function GetColors(ByVal theModel As String, ByVal theStyle As String) As Color()
    Return orderSystem.GetColors(theModel, theStyle)
End Function

' 返回数组中的每个条目都是一个 PricedItem[]
Public Function GetOptions(ByVal theModel As String, ByVal theStyle As String) As ArrayList
    Return orderSystem.GetOptions(theModel, theStyle)
End Function

End Class
```

### OrderEntry 测试夹具组件

```
Public Class FormMain
    Inherits System.Windows.Forms.Form

    Private workerOrderEntry As WorkerOrderEntry
    Private coordinatorOrderEntry As CoordinatorOrderEntry

    Public Sub New()
        MyBase.New()
        '此调用由 Windows 窗体设计器要求。
        InitializeComponent()

        ' 构建所有内容
        workerOrderEntry = New WorkerOrderEntry
        coordinatorOrderEntry = New CoordinatorOrderEntry

        ' 绑定所有内容
        workerOrderEntry.OnGetColors = _
            AddressOf coordinatorOrderEntry.GetColors '委托
        workerOrderEntry.OnGetOptions = _
            AddressOf coordinatorOrderEntry.GetOptions '委托
        workerOrderEntry.OnGetStyles = _
            AddressOf coordinatorOrderEntry.GetStyles '委托
        AddHandler workerOrderEntry.OnSubmitOrder, _
            AddressOf coordinatorOrderEntry.SubmitOrder '事件
        workerOrderEntry.OnComputeCostOfOptions = _
            AddressOf coordinatorOrderEntry.ComputeCostOfOptions '委托
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**595**

```
        coordinatorOrderEntry.OnGetColors = _
            AddressOf coordinatorOrderEntry OnGetColors '委托
        coordinatorOrderEntry.OnGetOptions = _
            AddressOf coordinatorOrderEntry OnGetOptions '委托
        coordinatorOrderEntry.OnGetStyles = _
            AddressOf coordinatorOrderEntry OnGetStyles '委托
        AddHandler coordinatorOrderEntry.OnSubmit, _
            AddressOf coordinatorOrderEntry OnSubmit '事件

        ' 设置 UI 元素
        Controls.Add( workerOrderEntry.PanelMain)
        Dim models As String() = New String() {"Model 1", "Model 2", "Model 3"}
        workerOrderEntry.PopulateModels(models)
    End Sub

    ' …
    Private Function coordinatorOrderEntry OnGetModels() As String()
        Dim models As String() = New String() {"Model 1", "Model 2", "Model 3"}
        Return models
    End Function

    Private Function coordinatorOrderEntry OnGetColors( _
        ByVal theModel As String, _
        ByVal theStyle As String) As Color()
        Dim colors As Color() = New Color() {Color.White, Color.Navy, Color.Lavender}
        Return colors
    End Function

    Private Function coordinatorOrderEntry OnGetOptions( _
        ByVal theModel As String, _
        ByVal theStyle As String) As ArrayList
        Dim options As New ArrayList
        Dim category1 As New ArrayList
        Dim category1Items() As PricedItem = New PricedItem() _
            {New PricedItem("Category 1", 0), _
             New PricedItem("Option 1", 111), _
             New PricedItem("Option 2", 222), _
             New PricedItem("Option 3", 333)}
        options.Add(category1Items)
        Dim category2 As New ArrayList
        Dim category2Items() As PricedItem = New PricedItem() _
            {New PricedItem("Category 2", 0), _
             New PricedItem("Option 11", 777), _
             New PricedItem("Option 22", 888), _
             New PricedItem("Option 33", 999)}
        options.Add(category2Items)
        Return options
    End Function
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**596**

```
    Private Function coordinatorOrderEntry OnGetStyles(ByVal theModel As String) As String()
        Dim styles As String() = New String() {"Style 1", "Style 2", "Style 3"}
        Return styles
    End Function

    Private Sub coordinatorOrderEntry OnSubmit(ByVal theModel As String, ByVal theStyle As String, _
        ByVal theColor As Color, _
        ByVal theOptions As PricedItem() )
        Dim s As String = String.Format("Model=[{0}] Style=[{1}] Color=[{2}]", theModel, theStyle, theColor)
        For i As Integer = 0 To theOptions.Length 1
            s += String.Format(" Option[{0}]=[{1}]", i, theOptions(i).Name)
        Next
        MessageBox.Show(s, "Order submitted")
    End Sub
```



## 服务器端组件

系统的服务器端由四个主要组件构成，如图 13-3 中的耦合图所示。我将逻辑分布在四个不同的组件中，因为在实际系统中，每个组件可能运行在局域网或广域网环境中的不同计算机上。客户端直接访问的唯一服务器组件称为`Order Processing`。它包含一个名为`OrderSystem`的类，客户端通过.NET 远程处理 TCP/IP 连接调用该类。其他服务器组件对客户端是隐藏的。每个组件都关联着自己的 MSMQ 队列。图 13-10 展示了与每个服务器组件相关的队列。

**消息队列**

**零件调度**

**订单处理器**

队列：`AsapOrders`

`AsapVehiclesToAssemble`

**消息队列**

**开票**

**消息队列**

**车辆装配**

队列：`AsapVehiclesToInvoice`

**图 13-10.** *服务器端组件与消息队列*

整个流程类似于一个管道，消息在处理后从一个消息队列流向下一个消息队列。所有服务器组件都作为独立的独立程序实现，但`Order Processor`组件除外，它是以 DLL 形式实现的。之所以采用 DLL 形式，是因为`Order Processor`是通过.NET 远程处理从远程客户端使用 RPC 调用的，这要求服务器组件打包为 DLL。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 13 章 ■ 案例研究 3：分布式工作流系统

**597**

**实现说明** 代码中使用了嵌入的队列路径字面量。队列路径除了队列名称外，还标识了队列所在计算机的名称。要运行代码，你需要在你的计算机或计算机集群上创建 MSMQ 队列，并在源代码中相应地设置嵌入的计算机名称。我使用嵌入字面量是为了保持代码简洁。生产系统可能会使用目录服务来存储各种队列路径。

每个独立的服务器组件通过消息队列通知来获知传入的消息。下面我们来详细查看每个组件。

### 订单处理器组件

`Order Processor`组件的工作是处理客户端提交的订单，创建一个描述订单的`WorkOrder`对象，并将该对象发布到`AsapOrders`队列。`WorkOrder`类是一个用户定义类型，包含在`CommonTypes`组件中。该类封装了所订购汽车的型号、款式、颜色和选装配置。该类是可序列化的，因此你可以将其作为通知负载传递给每个服务器组件的消息队列。`WorkOrder`还包含每个订单的唯一标识符。虽然这个简化的案例研究没有使用数据库，但实际系统可能会将所有与汽车订单相关的数据保存在数据库中。然后它会使用`WorkOrder` ID 来标识与该订单关联的数据库元素，例如零件清单、油漆颜色代码、供应商信息等。如前所述，`Order Processor`以 DLL 形式实现，以便远程客户端组件能够使用.NET 远程处理框架对其进行调用。图 13-11 展示了`Order Processor`系统的接线图。

**订单处理器**

**MSMQ**

`GetModels`

`GetStyles`

`GetColors`

`GetAllQueuedMessages`

`GetAllMessages`

`ClearQueuedMessages`

`Purge`

`GetOptions`

`Purge`

`SubmitOrder`

`Send`

`Send`

`SubmitOrder`

**订单**

**AsapOrders**

**系统**

**路由器**

**队列**

来自客户端

**图 13-11.** *订单处理器系统的接线图*

你可以通过运行一个名为`Order Processor Host Program`的独立可执行程序来加载`Order Processor` DLL，该程序还充当管理控制台，显示正在运行的`Order Processor`组件的详细信息。该主机程序的主要目的是为客户端在使用.NET 远程处理 RPC 时建立通信通道。图 13-12 展示了主机程序的用户界面。

[www.it-ebooks.info](http://www.it-ebooks.info/)



# 598

## 第 13 章 ■ 案例研究 3：分布式工作流系统

**图 13-12.** *订单处理器主机程序的用户界面*

该用户界面被刻意设计得非常简洁。主机程序未使用`.NET`远程处理来访问`Order Processor`组件，因为主机程序与`Order Processor`运行在同一台机器上。

### 测试夹具

`Order Processor`组件有五个需要测试的主要方法：`GetModels`、`GetStyles`、`GetColors`、`GetOptions`和`SubmitOrder`。测试夹具项目通过对`Order Processor`组件的`OrderSystem`类进行本地调用来执行服务器方法。图 13-13 展示了测试夹具的用户界面。

**图 13-13.** *订单处理器测试夹具用户界面*

由于订单保存在消息队列中，测试夹具也会显示队列的内容。当用户点击`Submit Order`按钮时，新订单会出现在`Queued Messages`列表中。列表下方有两个按钮，一个用于清空队列，另一个用于刷新显示队列内容。

# 599

## C# 代码

### OrderProcessor 组件

```
// class OrderSystem
public class OrderSystem: MarshalByRefObject
{
    static int ordersReceived;
    static public int OrdersReceived
    {
        get {return ordersReceived;}
    }
    public OrderSystem()
    {
    }
    Router router;
    public Router Router
    {
        get
        {
            if (router == null)
                router = new Router();
            return router;
        }
    }
    public string[] GetModels()
    {
        // 以下数据可能从数据库中获取
        string[] models = new string[] {"Model 1", "Model 2", "Model 3"};
        return models;
    }
    public string[] GetStyles(string theModel)
    {
        // 以下数据可能从数据库中获取
        string[] styles = new string[] {"Style 1", "Style 2", "Style 3"};
        return styles;
    }
    public Color[] GetColors(string theModel, string theStyle)
    {
        // 以下数据可能从数据库中获取
        Color[] colors = new Color[] {Color.White, Color.Navy, Color.Lavender};
        return colors;
    }
}
```

# 600

```
// 返回数组中的每个条目都是一个 PricedItem[]
public ArrayList GetOptions(string theModel, string theStyle)
{
    // 以下数据可能从数据库中获取
    ArrayList options = new ArrayList();
    ArrayList category1 = new ArrayList();
    PricedItem[] category1Items = new PricedItem[] {
        new PricedItem("Category 1", 0),
        new PricedItem("Option 1", 111),
        new PricedItem("Option 2", 222),
        new PricedItem("Option 3", 333)};
    options.Add(category1Items);
    ArrayList category2 = new ArrayList();
    PricedItem[] category2Items = new PricedItem[] {
        new PricedItem("Category 2", 0),
        new PricedItem("Option 11", 777),
        new PricedItem("Option 22", 888),
        new PricedItem("Option 33", 999)};
    options.Add(category2Items);
    return options;
}
public void SubmitOrder(string theModel, string theStyle, Color theColor, PricedItem[] theOptions)
{
    WorkOrder workOrder = new WorkOrder(theModel, theStyle, theColor, theOptions);
    Router.SubmitOrder(workOrder);
    ordersReceived++;
}
public System.Messaging.Message[] GetAllQueuedMessages()
{
    return Router.GetAllQueuedMessages();
}
public void ClearQueuedMessages()
{
    Router.ClearQueuedMessages();
}
```

```
// class Router
public class Router : System.ComponentModel.Component
{
    public System.Messaging.MessageQueue messageQueueOrders;
    // …
}
```

# 601

```
public void SubmitOrder(WorkOrder theWorkOrder)
{
    messageQueueOrders.Send(theWorkOrder);
}
public System.Messaging.Message[] GetAllQueuedMessages()
{
    return messageQueueOrders.GetAllMessages();
}
public void ClearQueuedMessages()
{
    messageQueueOrders.Purge();
}
```

### OrderProcessor 测试夹具组件


```csharp
public class FormMain : System.Windows.Forms.Form
{
    // …
    OrderSystem orderSystem = new OrderSystem();

    public FormMain()
    {
        InitializeComponent();
        comboBoxColors.Items.Add("White");
        comboBoxColors.SelectedIndex = 0;
        columnHeaderOptions.Width = 2; // 自动调整最后一列宽度
        DisplayQueuedMessages();
    }

    [STAThread]
    static void Main()
    {
        Application.Run(new FormMain());
    }

    private void buttonGetModels_Click(object sender, System.EventArgs e)
    {
        string[] models = orderSystem.GetModels();
        comboBoxModels.Items.Clear();
        if (models == null) return;
        foreach (string model in models)
            comboBoxModels.Items.Add(model);
        comboBoxModels.SelectedIndex = 0;
    }

    private void buttonGetStyles_Click(object sender, System.EventArgs e)
    {
        string[] styles = orderSystem.GetStyles(comboBoxModels.Text);
        comboBoxStyles.Items.Clear();
        if (styles == null) return;
        foreach (string style in styles)
            comboBoxStyles.Items.Add(style);
        comboBoxStyles.SelectedIndex = 0;
    }

    private void buttonGetColors_Click(object sender, System.EventArgs e)
    {
        Color[] colors = orderSystem.GetColors(comboBoxModels.Text, comboBoxStyles.Text);
        comboBoxColors.Items.Clear();
        if (colors == null) return;
        foreach (Color color in colors)
            comboBoxColors.Items.Add(color.Name);
        comboBoxColors.SelectedIndex = 0;
    }

    ArrayList options = new ArrayList();

    private void buttonGetOptions_Click(object sender, System.EventArgs e)
    {
        options = orderSystem.GetOptions(comboBoxModels.Text, comboBoxStyles.Text);
        textBoxOptions.Text = "";
        if (options == null) return;
        ArrayList items = new ArrayList();
        foreach (PricedItem[] pricedItems in options)
            foreach (PricedItem pricedItem in pricedItems)
                items.Add(pricedItem);
        // 在文本框中显示选项
        string[] lines = new string[items.Count];
        for (int i = 0; i < items.Count; i++)
            lines[i] = (items[i] as PricedItem).Name;
        textBoxOptions.Lines = lines;
    }

    private void buttonSubmitOrder_Click(object sender, System.EventArgs e)
    {
        PricedItem[] requestedOptions;
        if (options.Count > 0)
        {
            // 将 PriceItem 数组的数组转换为 PricedItem 数组
            ArrayList items = new ArrayList();
            foreach (PricedItem[] pricedItems in options)
                foreach (PricedItem pricedItem in pricedItems)
                    items.Add(pricedItem);
            requestedOptions = items.ToArray(typeof(PricedItem)) as PricedItem[];
        }
        else
            requestedOptions = new PricedItem[] { new PricedItem("Option1", 11), new PricedItem("Option2", 22) };

        Color color = Color.FromName(comboBoxColors.Text);
        orderSystem.SubmitOrder(comboBoxModels.Text, comboBoxStyles.Text, color, requestedOptions);
        DisplayQueuedMessages();
    }

    private void DisplayQueuedMessages()
    {
        listViewQueuedMessages.Items.Clear();
        System.Messaging.Message[] messages = orderSystem.GetAllQueuedMessages();
        System.Messaging.XmlMessageFormatter formatter;
        formatter = new System.Messaging.XmlMessageFormatter(new Type[] { typeof(WorkOrder) });
        foreach (System.Messaging.Message message in messages)
        {
            message.Formatter = formatter;
            WorkOrder workOrder = message.Body as WorkOrder;
            ListViewItem item = new ListViewItem(workOrder.Model);
            item.SubItems.Add(workOrder.Style);
            item.SubItems.Add(workOrder.Color);
            string options = string.Empty;
            foreach (PricedItem option in workOrder.Options)
                options += option.Name + ";";
            item.SubItems.Add(options);
            listViewQueuedMessages.Items.Add(item);
        }
    }

    private void buttonClearQueue_Click(object sender, System.EventArgs e)
    {
        orderSystem.ClearQueuedMessages();
        DisplayQueuedMessages();
    }

    private void buttonRefreshList_Click(object sender, System.EventArgs e)
    {
        DisplayQueuedMessages();
    }
}
```

### OrderProcessor 托管组件

**// app.config**

```xml
<configuration>
  <system.runtime.remoting>
    <application>
      <service>
        <wellknown type="OrderProcessor.OrderSystem,
```


```xml
<configuration>
  <system.runtime.remoting>
    <application>
      <service>
        <service type="OrderProcessor" mode="Singleton"/>
        <wellknown url="tcp://localhost:8011/AsapOrders"/>
      </service>
    </application>
  </system.runtime.remoting>
</configuration>

```csharp
// class FormMain
public class FormMain : System.Windows.Forms.Form
{
    public FormMain()
    {
        InitializeComponent();
        // 配置服务器组件以监听订单
        TcpChannel channel = new TcpChannel(8011);
        ChannelServices.RegisterChannel(channel);
        RemotingConfiguration.RegisterWellKnownServiceType(
            typeof(OrderSystem),
            "AsapOrders",
            WellKnownObjectMode.Singleton);
    }

    // ...

    [STAThread]
    static void Main()
    {
        Application.Run(new FormMain());
    }

    private void timerOrdersReceived_Tick(object sender, System.EventArgs e)
    {
        UpdateOrdersReceived();
    }

    int ordersReceived;
    void UpdateOrdersReceived()
    {
        int c = OrderSystem.OrdersReceived;
        if (c == ordersReceived) return;
        labelTotalOrdersReceived.Text = c.ToString();
        ordersReceived = c;
    }
}
```

**VB .NET 代码**

OrderProcessor 组件

```vbnet
' class OrderSystem
Public Class OrderSystem
    Inherits MarshalByRefObject

    Private Shared ordersReceived As Integer

    Public Shared ReadOnly Property OrdersReceived() As Integer
        Get
            Return ordersReceived
        End Get
    End Property

    Public Sub New()
    End Sub

    Private router As Router

    Public ReadOnly Property Router() As Router
        Get
            If router Is Nothing Then
                router = New Router
            End If
            Return router
        End Get
    End Property

    Public Function GetModels() As String()
        ' 以下数据可能从数据库中获取
        Dim models As String() = New String() {"Model 1", "Model 2", "Model 3"}
        Return models
    End Function

    Public Function GetStyles(ByVal theModel As String) As String()
        ' 以下数据可能从数据库中获取
        Dim styles As String() = New String() {"Style 1", "Style 2", "Style 3"}
        Return styles
    End Function

    Public Function GetColors(ByVal theModel As String,
                              ByVal theStyle As String) As Color()
        ' 以下数据可能从数据库中获取
        Dim colors As Color() = New Color() {Color.White, Color.Navy, Color.Lavender}
        Return colors
    End Function

    ' 返回数组中的每个条目都是一个 PricedItem[]
    Public Function GetOptions(ByVal theModel As String,
                               ByVal theStyle As String) As ArrayList
        ' 以下数据可能从数据库中获取
        Dim options As New ArrayList
        Dim category1 As New ArrayList
        Dim category1Items As PricedItem() = New PricedItem() _
            {New PricedItem("Category 1", 0),
             New PricedItem("Option 1", 111),
             New PricedItem("Option 2", 222),
             New PricedItem("Option 3", 333)}
        options.Add(category1Items)

        Dim category2 As New ArrayList
        Dim category2Items As PricedItem() = New PricedItem() _
            {New PricedItem("Category 2", 0),
             New PricedItem("Option 11", 777),
             New PricedItem("Option 22", 888),
             New PricedItem("Option 33", 999)}
        options.Add(category2Items)

        Return options
    End Function

    Public Sub SubmitOrder(ByVal theModel As String, ByVal theStyle As String,
                           ByVal theColor As Color, ByVal theOptions As PricedItem())
        Dim wo As New WorkOrder(theModel, theStyle, theColor, theOptions)
        Router.SubmitOrder(wo)
        ordersReceived += 1
    End Sub

    Public Function GetAllQueuedMessages() As System.Messaging.Message()
        Return Router.GetAllQueuedMessages()
    End Function

    Public Sub ClearQueuedMessages()
        Router.ClearQueuedMessages()
    End Sub
End Class
```

```vbnet
' class Router
Public Class Router
    Inherits System.ComponentModel.Component

    Public Sub SubmitOrder(ByVal theWorkOrder As WorkOrder)
        MessageQueueOrders.Send(theWorkOrder)
    End Sub

    Public Function GetAllQueuedMessages() As System.Messaging.Message()
        Return MessageQueueOrders.GetAllMessages()
    End Function

    Public Sub ClearQueuedMessages()
        MessageQueueOrders.Purge()
    End Sub

    '...
End Class
```

OrderProcessor 测试夹具组件



#### 公共类 FormMain

```vb
Public Class FormMain
    Inherits System.Windows.Forms.Form

    Private orderSystem As New OrderSystem

    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()
        ComboBoxColors.Items.Add("White")
        ComboBoxColors.SelectedIndex = 0
        columnHeaderOptions.Width = 2 ' auto size last column
        DisplayQueuedMessages()
    End Sub

    ' …

    Private Sub ButtonGetModels Click(ByVal sender As Object,
        ByVal e As System.EventArgs)
        Handles ButtonGetModels.Click
        Dim models As String() = orderSystem.GetModels()
        ComboBoxModels.Items.Clear()
        If models Is Nothing Then Return
        For Each model As String In models
            ComboBoxModels.Items.Add(model)
        Next
        ComboBoxModels.SelectedIndex = 0
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**608**

第 13 章 ■ 案例研究 3：分布式工作流系统

```vb
    Private Sub ButtonGetStyles Click(ByVal sender As Object,
        ByVal e As System.EventArgs)
        Handles ButtonGetStyles.Click
        Dim styles As String() = orderSystem.GetStyles(ComboBoxModels.Text)
        ComboBoxStyles.Items.Clear()
        If styles Is Nothing Then Return
        For Each style As String In styles
            ComboBoxStyles.Items.Add(style)
        Next
        ComboBoxStyles.SelectedIndex = 0
    End Sub

    Private Sub ButtonGetColors Click(ByVal sender As Object,
        ByVal e As System.EventArgs)
        Handles ButtonGetColors.Click
        Dim colors As Color() = orderSystem.GetColors(ComboBoxModels.Text, ComboBoxStyles.Text)
        ComboBoxColors.Items.Clear()
        If colors Is Nothing Then Return
        For Each clr As Color In colors
            ComboBoxColors.Items.Add(clr.Name)
        Next
        ComboBoxColors.SelectedIndex = 0
    End Sub

    Private options As New ArrayList

    Private Sub ButtonGetOptions Click(ByVal sender As Object,
        ByVal e As System.EventArgs)
        Handles ButtonGetOptions.Click
        options = orderSystem.GetOptions(ComboBoxModels.Text, ComboBoxStyles.Text)
        TextBoxOptions.Text = ""
        If options Is Nothing Then Return
        Dim items As New ArrayList
        For Each pItems As PricedItem() In options
            For Each pItem As PricedItem In pItems
                items.Add(pItem)
            Next
        Next
        ' show options in the textbox
        Dim lines(items.Count) As String
        For i As Integer = 0 To items.Count - 1
            lines(i) = DirectCast(items(i), PricedItem).Name
        Next
        TextBoxOptions.Lines = lines
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 13 章 ■ 案例研究 3：分布式工作流系统

**609**

```vb
    Private Sub ButtonSubmitOrder Click(ByVal sender As Object,
        ByVal e As System.EventArgs)
        Handles ButtonSubmitOrder.Click
        Dim requestedOptions As PricedItem()
        If options.Count > 0 Then
            ' convert an array of PriceItem arrays into a PricedItem array
            Dim items As New ArrayList
            For Each pItems As PricedItem() In options
                For Each pItem As PricedItem In pItems
                    items.Add(pItem)
                Next
                requestedOptions = DirectCast(items.ToArray(GetType(PricedItem)), PricedItem())
            Next
        Else
            requestedOptions = New PricedItem() {New PricedItem("Option1", 11), New PricedItem("Option2", 22)}
        End If
        Dim clr As Color = Color.FromName(ComboBoxColors.Text)
        orderSystem.SubmitOrder(ComboBoxModels.Text, ComboBoxStyles.Text, clr, requestedOptions)
        DisplayQueuedMessages()
    End Sub

    Private Sub DisplayQueuedMessages()
        ListViewQueuedMessages.Items.Clear()
        Dim messages As System.Messaging.Message() = orderSystem.GetAllQueuedMessages()
        Dim formatter As System.Messaging.XmlMessageFormatter
        formatter = New System.Messaging.XmlMessageFormatter(
            New Type() {GetType(WorkOrder)})
        For Each message As System.Messaging.Message In messages
            message.Formatter = formatter
            Dim wo As WorkOrder = DirectCast(message.Body, WorkOrder)
            Dim item As New ListViewItem(wo.Model)
            item.SubItems.Add(wo.Style)
            item.SubItems.Add(wo.Color)
            Dim options As String = String.Empty
            For Each opt As PricedItem In wo.Options
                options += opt.Name + ";"
            Next
            item.SubItems.Add(options)
            ListViewQueuedMessages.Items.Add(item)
        Next
    End Sub

    Private Sub ButtonClearQueue Click(ByVal sender As Object,
        ByVal e As System.EventArgs)
        Handles ButtonClearQueue.Click
        orderSystem.ClearQueuedMessages()
        DisplayQueuedMessages()
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**610**

第 13 章 ■ 案例研究 3：分布式工作流系统

```vb
    Private Sub ButtonRefreshList Click(ByVal sender As Object,
        ByVal e As System.EventArgs)
        Handles ButtonRefreshList.Click
        DisplayQueuedMessages()
    End Sub
End Class
```

### OrderProcessor 托管组件

**' app.config**

```xml
<configuration>
    <system.runtime.remoting>
        <application>
            <service>
                <wellknown type="OrderProcessor.OrderSystem,
                    OrderProcessor" mode="Singleton"
                    url="tcp://localhost:8011/AsapOrders"/>
            </service>
        </application>
    </system.runtime.remoting>
</configuration>
```

**' class FormMain**

```vb
Public Class FormMain
    Inherits System.Windows.Forms.Form

    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()
        'configure the server component to listen for orders
        Dim channel As New TcpChannel(8011)
        ChannelServices.RegisterChannel(channel)
        RemotingConfiguration.RegisterWellKnownServiceType(
            GetType(OrderSystem),
            "AsapOrders",
            WellKnownObjectMode.Singleton)
    End Sub

    ' …

    Private Sub TimerOrdersReceived Tick(ByVal sender As Object, ByVal e As System.EventArgs)
        Handles TimerOrdersReceived.Tick
        UpdateOrdersReceived()
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 13 章 ■ 案例研究 3：分布式工作流系统

**611**

```vb
    Private ordersReceived As Integer

    Sub UpdateOrdersReceived()
        Dim c As Integer = OrderSystem.OrdersReceived
        If c = ordersReceived Then Return
        LabelTotalOrdersReceived.Text = c.ToString()
        ordersReceived = c
    End Sub
End Class
```

### 零件调度组件

当 `WorkOrder` 被发布到 `AsapOrders` 队列时，MSMQ 会向零件调度队列发送一条通知。通知的有效载荷包含一个 `WorkOrder` 对象。零件调度组件使用 `WorkOrder` 来确定制造车辆需要哪些零件。类 `ScheduledPart` 包含一个 `WorkOrder` 对象和一个日期，该日期指示给定零件何时可用。图 13-14 显示了 `ScheduledPart`、`WorkOrder` 和 `PricedItem` 类的详细信息。

当订单到达零件调度队列时，零件调度器将订单放入本地 `Hashtable` 中，以订单 ID 作为键，以 `ArrayList` 作为值。`ArrayList` 包含与该订单相关的所有零件。参见图 13-15。

**WorkOrder** | **ScheduledPart** | **PricedItem**
--- | --- | ---
workOrder | options | model
#### part | ### name | style
deliveryDate | cost | id
* | |

**图 13-14.** *WorkOrder 和 PricedItem 类*

**String** | WorkOrder ID
--- | ---
-keys | *
**WorkerPartsList** | partsList
**Hashtable** | **ScheduledPart**
-values | ## -part



##### `-deliveryDate`

**图 13-15.** *用于管理待处理零件`WorkOrder`的数据结构*  
示例代码假设每个订单包含三个零件，并硬编码了交货日期。

从调度角度来看，你只需关心最后交付零件的交货日期。只有当该零件到达时，系统才能安排车辆进行组装。这个日期就是车辆组装日期。我假设当所有零件都交付后，车辆可以立即进行组装。为了加快测试速度，每个零件的交货日期都被硬编码为近期的一个时间点。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 21](img/index-615_1.png)

**612**  
第 13 章 ■ 案例研究 3：分布式工作流系统

`Parts Scheduler` 运行一个后台线程，持续监控零件列表，以检测何时有 `WorkOrder` 准备好进行组装。当它发现一个准备就绪的 `WorkOrder` 时，会将其写入 `AsapVehiclesToAssembly` 队列，随后该队列将被下一个工作流流程（即 `VehicleAssembly` 组件）拾取。图 13-16 展示了 `Parts Scheduling` 组件的用户界面。

**图 13-16.** *`Parts Scheduling` 组件的用户界面*  
图 13-17 展示了 `Parts Scheduling` 系统的连接图。

**MSMQ**  
**Parts Scheduling**  
`ReceiveCompleted`  
`ReceiveCompleted`  
`OrderReceived`  
`Mes`  
`NumberOf`  
`BeginReceive`  
`WorkOrders`  
`BeginReceive`  
`sag`  
`EndReceive`  
`e`  
`Message`  
`EndReceive`  
`Q`  
`HandleOrder`  
`AddPart`  
`ueu`  
**AsapOrders**  
**Queue**  
`e`  
`Remove`  
**Worker**  
`rtsLista`  
**Parts**  
`Me`  
`GetDeliveryDate`  
**List**  
`ss`  
`kerP`  
`ag`  
`SubmitFor`  
`Ro`  
**Assembly**  
`uter`  
`Wor`  
`Send`  
`GetWork`  
`eQ`  
`ToAssemble`  
`ueue`  
`TotalNumberOf`  
`ScheduledParts`  
**AsapVehicles**  
**ToAssemble**  
**Queue**  
**Router**  
**FormMain**

**图 13-17.** *`Parts Scheduling` 系统的连接图*  
系统使用 `Router` 类来封装对远程消息队列的访问。`Router` 不包含任何业务逻辑。当一条传入消息被发布到 `AsapOrders` 队列时，`Router` 会向 `FormMain` 触发一个事件。该事件通知在后台线程上发送，并包含一个 `WorkOrder` 作为有效载荷。`FormMain` 将 `WorkOrder` 交给 `WorkerPartsList`，后者将该订单存储在一个 `Hashtable` 中。

`FormMain` 运行一个间隔为一秒的计时器。在每个计时周期，`FormMain` 会检查 `WorkerPartsList` 中是否有新订单。如果发现新订单，它们会被添加到 `FormMain` 右侧的 `ListView` 中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**613**  
第 13 章 ■ 案例研究 3：分布式工作流系统

C# 代码

```csharp
// class FormMain
public class FormMain : System.Windows.Forms.Form
{
    // …
    // manages connections to incoming and outgoing message queues
    Router router;
    // manages a list of scheduled parts
    WorkerPartsList partsList = new WorkerPartsList();

    public FormMain()
    {
        InitializeComponent();
        System.Threading.Thread.CurrentThread.Name = "User Interface";
        router = new Router();
        router.OnMessage += new Router.MessageHandler(HandleOrder);
        Thread partsListMonitor = new Thread(new ThreadStart(CheckPartsList));
        partsListMonitor.IsBackground = true;
        partsListMonitor.Name = "PartsListMonitor";
        partsListMonitor.Start();
        DisplayScheduledParts();
        ShowVehiclesReadyForAssembly();
    }

    bool removingPartsFromPartsList;

    void CheckPartsList()
    {
        while (true)
        {
            ArrayList workOrdersReady = partsList.GetWorkToAssemble();
            if (workOrdersReady == null)
            {
                Thread.Sleep(100);
                continue;
            }
            else
            {
                // lock out DisplayScheduledParts from running temporarily
                removingPartsFromPartsList = true;
                // send all ready WorkOrders to next queue
                foreach (WorkOrder workOrder in workOrdersReady)
                {
                    partsList.Remove(workOrder);
                    router.SubmitForAssembly(workOrder);
                }
                removingPartsFromPartsList = false;
            }
        }
    }

    // …

    [STAThread]
    static void Main()
    {
        Application.Run(new FormMain());
    }

    private void HandleOrder(WorkOrder theWorkOrder)
    {
        // a WorkerOrder has arrived. Add three parts for it, with
        // hard coded delivery dates
        if (theWorkOrder == null) return;
        // pretend the work order has three parts
        partsList.AddPart(theWorkOrder, "Part 1", DateTime.Now.AddSeconds(3));
        partsList.AddPart(theWorkOrder, "Part 2", DateTime.Now.AddSeconds(6));
        partsList.AddPart(theWorkOrder, "Part 3", DateTime.Now.AddSeconds(9));
    }

    private void timerUpdatePartsScheduled Tick(object sender, System.EventArgs e)
    {
        DisplayScheduledParts();
        ShowVehiclesReadyForAssembly();
    }

    int scheduledPartsDisplayed = 0;

    private void DisplayScheduledParts()
    {
        if (removingPartsFromPartsList)
            return; // can't display the list while it's being changed
        if (scheduledPartsDisplayed == partsList.TotalNumberOfScheduledParts)
            return;
        listViewPartsSchedule.Items.Clear();
        foreach (ArrayList parts in partsList.List.Values)
        {
            foreach (ScheduledPart part in parts)
            {
                ListViewItem item = new ListViewItem(part.workOrder.Id);
                item.SubItems.Add(part.part);
                item.SubItems.Add(part.deliveryDate.ToString("yyyy MM dd HH:mm:ss"));
                listViewPartsSchedule.Items.Add(item);
            }
        }
        scheduledPartsDisplayed = partsList.TotalNumberOfScheduledParts;
    }

    int vehiclesToAssembleDisplayed = 0;

    void ShowVehiclesReadyForAssembly()
    {
        System.Messaging.Message[] messages = router.GetVehicleAssemblyMessages();
        if (vehiclesToAssembleDisplayed == messages.Length)
            return;
        System.Messaging.XmlMessageFormatter formatter;
        formatter = new System.Messaging.XmlMessageFormatter(new Type[]
    }
}
```



```csharp
{typeof(WorkOrder)} );

listViewVehiclesToAssemble.Items.Clear();

foreach (System.Messaging.Message message in messages)
{
    message.Formatter = formatter;
    WorkOrder workOrder = message.Body as WorkOrder;
    ListViewItem item = new ListViewItem(workOrder.Id);
    listViewVehiclesToAssemble.Items.Add(item);
}

vehiclesToAssembleDisplayed = messages.Length;
```

```csharp
// 类 ScheduledPart
public class ScheduledPart
{
    public WorkOrder workOrder;
    public string part;
    public DateTime deliveryDate;

    public string Id
    {
        get { return workOrder.Id; }
    }

    public ScheduledPart(WorkOrder theWorkOrder, string thePart, DateTime theDeliveryDate)
    {
        workOrder = theWorkOrder;
        part = thePart;
        deliveryDate = theDeliveryDate;
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**616**

第 13 章 ■ 案例研究 3：分布式工作流系统

```csharp
// 类 WorkerPartsList
public class WorkerPartsList
{
    // 键是 WorkOrder ID，值是一个包含 ScheduledPart 的 ArrayList
    Hashtable partsList = new Hashtable();

    public Hashtable List
    {
        get { return partsList; }
    }

    // 等待零件的 WorkOrder 数量
    public int NumberOfWorkOrders
    {
        get { return partsList.Count; }
    }

    // 等待零件的 WorkOrder 数量
    public int TotalNumberOfScheduledParts
    {
        get
        {
            int count = 0;
            foreach (ArrayList scheduledParts in partsList.Values)
                count += scheduledParts.Count;
            return count;
        }
    }

    public void AddPart(WorkOrder theWorkOrder, string thePart, DateTime theDeliveryDate)
    {
        ScheduledPart part = new ScheduledPart(theWorkOrder, thePart, theDeliveryDate);
        // 检查该 WorkOrder 是否已有待处理的零件
        ArrayList pendingParts = partsList[theWorkOrder.Id] as ArrayList;
        if (pendingParts == null)
        {
            // 没有：创建一个新列表并添加到列表中
            pendingParts = new ArrayList();
            partsList.Add(theWorkOrder.Id, pendingParts);
        }
        pendingParts.Add(part);
    }

    public void Remove(WorkOrder theWorkOrder)
    {
        partsList.Remove(theWorkOrder.Id);
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 13 章 ■ 案例研究 3：分布式工作流系统

**617**

```csharp
    // 查找给定 WorkOrder 最晚交付的零件日期
    public DateTime GetDeliveryDate(string theWorkOrderId)
    {
        ArrayList scheduledParts = partsList[theWorkOrderId] as ArrayList;
        if (scheduledParts == null) return DateTime.MinValue;
        DateTime latestDate = DateTime.MinValue;
        foreach (ScheduledPart part in scheduledParts)
        {
            if (part.deliveryDate > latestDate)
                latestDate = part.deliveryDate;
        }
        return latestDate;
    }

    // 返回一个 ArrayList，包含所有零件已可用的 WorkOrder
    public ArrayList GetWorkToAssemble()
    {
        ArrayList workOrdersReady = null;
        foreach (string workOrderId in partsList.Keys)
        {
            DateTime deliveryDate = GetDeliveryDate(workOrderId);
            if (deliveryDate == DateTime.MinValue) continue;
            if (deliveryDate <= DateTime.Now)
            {
                // WorkOrder 已就绪
                if (workOrdersReady == null)
                    workOrdersReady = new ArrayList();
                ArrayList parts = partsList[workOrderId] as ArrayList;
                if (parts.Count > 0)
                {
                    // 如果至少有一个已排程的零件，获取其 WorkOrder
                    // 父对象。所有零件都属于同一个 WorkOrderID
                    ScheduledPart part = parts[0] as ScheduledPart;
                    workOrdersReady.Add(part.workOrder);
                }
            }
        }
        return workOrdersReady;
    }
}
```

```csharp
// 类 Router
public class Router : System.ComponentModel.Component
{
    private System.Messaging.MessageQueue messageQueueVehiclesToAssemble;
    private System.Messaging.MessageQueue messageQueueOrders;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**618**

第 13 章 ■ 案例研究 3：分布式工作流系统

```csharp
    // …
    public Router(System.ComponentModel.IContainer container)
    {
        // …
        // 开始等待第一条传入消息
        messageQueueOrders.BeginReceive();
    }

    public Router()
    {
        InitializeComponent();
        // 开始等待第一条传入消息
        messageQueueOrders.BeginReceive();
    }

    private void InitializeComponent()
    {
        this.messageQueueVehiclesToAssemble = new System.Messaging.MessageQueue();
        this.messageQueueOrders = new System.Messaging.MessageQueue();
        //
        // messageQueueVehiclesToAssemble
        //
    }
}
```



```csharp
this.messageQueueVehiclesToAssemble.Path =
    "alessandra\\Private$\\AsapVehiclesToAssemble";

//
// messageQueueOrders
//

this.messageQueueOrders.Path = "alessandra\\Private$\\AsapOrders";
this.messageQueueOrders.ReceiveCompleted +=
    new System.Messaging.ReceiveCompletedEventHandler(this.OrderReceived);
}

public void SubmitForAssembly(WorkOrder theWorkOrder)
{
    messageQueueVehiclesToAssemble.Send(theWorkOrder);
}

public System.Messaging.Message[] GetVehicleAssemblyMessages()
{
    return messageQueueVehiclesToAssemble.GetAllMessages();
}

private void OrderReceived(object sender,
    System.Messaging.ReceiveCompletedEventArgs e)
{
    System.Messaging.XmlMessageFormatter formatter =
        new System.Messaging.XmlMessageFormatter(new Type[] {typeof(WorkOrder)});
    System.Messaging.Message msg = messageQueueOrders.EndReceive(e.AsyncResult);
    msg.Formatter = formatter;
    WorkOrder workOrder = msg.Body as WorkOrder;

    // 开始等待下一条消息
    messageQueueOrders.BeginReceive();
    FireMessage(workOrder);
}

public delegate void MessageHandler(WorkOrder theWorkOrder);
public event MessageHandler OnMessage;

void FireMessage(WorkOrder theWorkOrder)
{
    if (OnMessage != null)
        OnMessage(theWorkOrder);
}
```

## VB .NET 代码

```vb
' 类 FormMain
Public Class FormMain
    Inherits System.Windows.Forms.Form

    ' 管理传入和传出消息队列的连接
    Private router As Router

    ' 管理已排期部件的列表
    Private partsList As New WorkerPartsList
    Private removingPartsFromPartsList As Boolean

    Private Sub CheckPartsList()
        While (True)
            Dim workOrdersReady As ArrayList = partsList.GetWorkToAssemble()
            If workOrdersReady Is Nothing Then
                System.Threading.Thread.Sleep(100)
            Else
                ' 临时锁定 DisplayScheduledParts 的运行
                removingPartsFromPartsList = True
                ' 将所有就绪的 WorkOrder 发送到下一个队列
                For Each wo As WorkOrder In workOrdersReady
                    partsList.Remove(wo)
                    router.SubmitForAssembly(wo)
                Next
                removingPartsFromPartsList = False
            End If
        End While
    End Sub

    Private Sub HandleOrder(ByVal theWorkOrder As WorkOrder)
        ' 一个 WorkerOrder 已到达。为其添加三个部件，并附带硬编码的交货日期
        If theWorkOrder Is Nothing Then Return

        ' 假设该工单包含三个部件
        partsList.AddPart(theWorkOrder, "部件 1", DateTime.Now.AddSeconds(3))
        partsList.AddPart(theWorkOrder, "部件 2", DateTime.Now.AddSeconds(6))
        partsList.AddPart(theWorkOrder, "部件 3", DateTime.Now.AddSeconds(9))
    End Sub

    Public Sub New()
        MyBase.New()
        'Windows 窗体设计器需要此调用
        InitializeComponent()

        System.Threading.Thread.CurrentThread.Name = "用户界面"
        router = New Router
        AddHandler router.OnMessage, AddressOf HandleOrder

        Dim partsListMonitor As New System.Threading.Thread(AddressOf CheckPartsList)
        partsListMonitor.IsBackground = True
        partsListMonitor.Name = "PartsListMonitor"
        partsListMonitor.Start()

        DisplayScheduledParts()
        ShowVehiclesReadyForAssembly()
    End Sub

    ' …
    Private Sub TimerUpdatePartsScheduled Tick(
        ByVal sender As Object,
        ByVal e As System.EventArgs) Handles TimerUpdatePartsScheduled.Tick
        DisplayScheduledParts()
        ShowVehiclesReadyForAssembly()
    End Sub

    Private scheduledPartsDisplayed As Integer = 0

    Private Sub DisplayScheduledParts()
        If removingPartsFromPartsList Then
            Return ' 列表正在被修改时无法显示
        End If
        If scheduledPartsDisplayed = partsList.TotalNumberOfScheduledParts Then
            Return
        End If

        ListViewPartsSchedule.Items.Clear()
        For Each parts As ArrayList In partsList.List.Values
            For Each part As ScheduledPart In parts
                Dim item As New ListViewItem(part.workOrder.Id)
                item.SubItems.Add(part.part)
                item.SubItems.Add(part.deliveryDate.ToString("yyyy MM dd HH:mm:ss"))
                ListViewPartsSchedule.Items.Add(item)
            Next
        Next
    End Sub
```



