# 案例研究 3：分布式工作流系统

**本**案例研究展示了一个分布式系统如何利用消息服务，以基于事件的方式实现工作流系统。该系统是一个假设的汽车制造商订单系统，我将其称为 ASAP Cars，该公司采用准时制（JIT）方式制造车辆。ASAP Cars 并非使用预测来决定生产哪些车型，而是在收到订单时制造一辆 JIT 汽车。在真正的 JIT 制造系统中，所有主要子组件都会准时到达制造车间，在需要时恰好抵达装配线。JIT 方法使制造商能够省去存放零件或子组件库存的大型仓库，从而大幅降低成本。JIT 制造商不再需要巨大的停车场来存放待售车辆。另一方面，维持 JIT 制造系统顺畅运行的规划物流工作十分艰巨，需要协调流程中的每一个步骤。一个分布式信息系统指导着所有流程的工作流。

这个案例研究最有趣的地方不在于服务器组件实现的业务逻辑，而在于这些组件如何连接在一起，以及它们如何通过集中式消息服务，利用事件通知进行通信。本章的所有代码都可以在 Apress 网站（www.apress.com）的源代码区域找到。要实际运行代码，你需要在环境中运行 Microsoft Message Queuing（MSMQ）。有关设置 MSMQ 的说明，请参见本章末尾的“测试完整系统”部分。

## 功能需求

ASAP Cars 需要一个系统，该系统连接到其每个业务和运营中心，以管理传入订单并生产定制汽车。为了使这个案例研究简单明了，我将抽象掉汽车制造的许多底层细节，而专注于协调运行系统的高级工作流。ASAP Cars 简化的业务模型使用以下步骤：

1. 接受传入订单。
2. 创建工作订单。
3. 安排所有零件的 JIT 交付。
4. 组装车辆。
5. 生成客户发票。

**567**

[www.it-ebooks.info](http://www.it-ebooks.info/)

**568**

## 第 13 章 ■ 案例研究 3：分布式工作流系统

该系统由客户端和服务器端组成。客户端实现了一个供经销商使用的订单录入系统。服务器端接收经销商订单，并使用工作流流程处理这些订单，该流程对客户端不可见。从客户端的角度来看，系统如图 13-1 所示。

**客户端** **服务器端**

vT

**********订单录入** **订单处理器**

**图 13-1.** *从客户端视角看到的系统客户端-服务器结构*

客户端和服务器之间的连接基于 RPC，使用.NET 远程处理实现。由于客户端通过接口调用服务器，因此客户端与服务器组件存在类型耦合。就客户端而言，服务器端仅由一个组件组成——`订单处理器`。实际上，服务器端有多个组件协同工作来处理订单。

图 13-2 显示了整个系统的顶级 UML 活动图。

录入订单

处理订单

安排零件交付

生成发票

组装汽车



### **图 13-2.** *系统的活动图*

图中的每个方框代表一个活动。系统的服务器部分包含从`Handle Order`到`Generate Invoice`的所有活动。服务器活动之间的转换通过`MSMQ`消息队列进行控制。`MSMQ`是微软的一种消息传递服务，在第 5 章中简要讨论过。再看图 13-2 中的图表，当一个活动完成时，它会以发送到`MSMQ`的消息形式触发一个事件。系统为每个活动使用一个独立的消息队列。当队列收到消息时，它会通知下一个活动。

系统的架构允许你将所有组件（包括`MSMQ`）部署在不同的计算机上。当每个服务器组件启动时，它会连接到`MSMQ`。一旦系统初始化完成，`MSMQ`消息队列中消息的到达方式决定了系统的运行方式。图 13-3 展示了系统主要服务器端组件的耦合图，并强调了消息传递组件作为通知服务的核心作用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### **第 13 章 ■ 案例研究 3：分布式工作流系统**

**569**

**订单处理器**

**零件调度**

vL

vL

**MSMQ**

**消息传递**

**服务**

vL

vL

**开票**

**车辆装配**

### **图 13-3.** *主要服务器端组件的耦合图*

图中熟悉的星形模式表明，虽然服务器端组件与消息传递服务耦合，但它们彼此之间是解耦的。你可以完全独立于其他组件来开发和测试所有主要组件。与消息传递服务的耦合类型是逻辑耦合——准确地说，是字面逻辑耦合——因为每个组件都包含一个硬编码的字面量，用于定义它在消息传递服务中访问的每个消息队列的路径。

### **项目配置**

`ASAP Cars`包含多个组件，其中一些位于客户端空间，一些位于服务器端空间。客户端空间包括在汽车经销商办公室运行的组件。服务器端空间包括所有其他组件。尽管这个案例研究相对简单，但它由九个组件组成。为了便于实现，我将使用`Visual Studio Enterprise Template Projects (ETPs)`来组织各个项目。`ETPs`实际上只是常规项目的容器。

`ETPs`在`Solution Explorer`中显示为`Solution`节点下的子节点，其内部包含`Project`节点，如图 13-4 所示。

在图 13-4 中，`Enterprise Template Project`节点被高亮显示。`Visual Studio`允许你递归地嵌套这些节点，在图中你可以看到`Order Processor System`模板嵌套在`Server Side`模板内部。在接下来的章节中，我将讨论每个组件的设计和实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 17](img/index-573_1.png)

![Image 18](img/index-573_2.png)

**570**

### **第 13 章 ■ 案例研究 3：分布式工作流系统**

### **图 13-4.** *Visual Studio 解决方案资源管理器，展示了企业模板项目的使用*

### **客户端组件**

系统的客户端由一个简单的用户界面组成，允许经销商输入新的汽车订单。图 13-5 显示了订单输入界面。

### **图 13-5.** *订单输入组件的用户界面*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**571**

### **第 13 章 ■ 案例研究 3：分布式工作流系统**

每当用户更改下拉列表中的车型时，`Style`下拉列表会根据车型填充。样式列表是通过对`Order Processor`组件进行远程调用来获取的。每当下拉列表中的样式发生更改时，`Color`下拉列表和`Options`树会根据样式重新填充。同样，颜色和选项列表也是通过调用`Order Processor`组件获取的。每个选项都与一个成本相关联。当用户在某个选项旁打勾时，`Total Price of Options`字段会更新以反映所有已勾选的选项。

我将通过使用两个名为`FormMain`和`WorkerOrderEntry`的类来设计客户端用户界面，如图 13-6 所示。

```
WorkerOrderEntry

车型:

样式:

颜色:

FormMain

选项:

WorkerOrderEntry

选项总价: $ 0.00

提交订单
```

### **图 13-6.** *客户端的两个用户界面类*

`FormMain`类托管`WorkerOrderEntry`，后者包含所有用户界面控件。`FormMain`的作用是作为客户端应用程序的入口点和构建器。当用户对`WorkerOrderEntry`中的控件进行操作时，该类会向一个名为`CoordinatorOrderEntry`的`Coordinator`类触发事件。`Coordinator`处理部分工作通知，但在大多数情况下，会将通知转发给一个负责与服务器端组件交互的`Router`类。图 13-7 显示了客户端系统的耦合图。

```
WorkerOrderEntry

vT

FormMain

CoordinatorOrderEntry

vT

Router

vT
```

### **图 13-7.** *客户端系统的耦合图*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**572**

### **第 13 章 ■ 案例研究 3：分布式工作流系统**

承担大部分工作的类是`Coordinator`和`Worker`。`Worker`负责用户界面控件的布局。`Worker`还有以下两个职责：

- 将`Total Price of Options`显示为货币值
- 管理`Options`树中的勾选标记

第一个选项要求货币金额以美元符号和两位小数显示。第二个选项稍微复杂一些。`Options`树显示一个类别列表。每个类别包含一个选项列表。如果用户为某个类别添加/移除勾选标记，则该类别中的所有选项都必须被勾选/取消勾选。

对于所有用户操作，`Worker`都会向`Coordinator`触发事件。`Coordinator`只负责一项任务：当用户在`Options`树中点击某个选项时，计算`Total Price of Options`。对于所有其他工作通知，`Coordinator`通过将它们转发给`Router`来做出响应。

只有`Router`包含与远程`Order Processor`组件交互的逻辑。

由于最重要的客户端类彼此完全解耦，查看类图几乎无法了解客户端的工作方式。你需要看到的是各个客户端对象是如何连接在一起的，如图 13-8 所示。

```
W1

C1

R1

WorkerOrderEntry

Coordinator

Router

OrderEntry

GetStyles

OnGetStyles

GetStyles

GetStyles

OnGetStyles

GetColors

OnGetColors

GetColors

GetColors

OnGetColors

GetOptions

OnGetOptions

GetOptions

GetOptions

OnGetOptions

SubmitOrder

OnSubmitOrder

SubmitOrder

SubmitOrder

OnSubmitOrder

ComputeCostOfOptions

OnComputeCostOfOptions

ComputeCostOfOptions

GetStyles

OnGetStyles

GetStyles

GetColors

OnGetColors

GetColors

GetOptions

OnGetOptions

GetOptions

SubmitOrder 4

OnSubmitOrder

SubmitOrder

订单输入

客户端系统

发送至 OrderProcessor
```


**图 13-8.** *客户端组件的接线图* 客户端逻辑包含在一个名为 `OrderEntry` 的组件中。`WorkerOrderEntry` 的五个输出信号各自代表一个不同的用例。该图的布局使得 `WorkerOrderEntry` 的所有通知都从左向右流动，从工作者到协调器，再到路由器，最后到服务器。例如，当用户更改所选汽车款式时，一个 `GetColors` 信号会通过协调器传递到路由器，再到服务器。该信号会检索一个颜色列表，然后工作者将其放入 `Colors` 下拉列表中。表 13-1 至 13-3 显示了图 13-8 中每个主要对象的引脚图例。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 13 章 ■ 案例研究 3：分布式工作流系统

**573**

**表 13-1.** *WorkerOrderEntry 的引脚图例*

| **对象** | **引脚** | **方向** | **名称** | **参数** | **返回值** |
| --- | --- | --- | --- | --- | --- |
| W1 | 输出 | `GetStyles` | `String model` | `String[] styles` |
| W1 | 输出 | `GetColors` | `String model` `String style` | `Color[] colors` |
| W1 | 输出 | `GetOptions` | `String model` `String style` | `ArrayList options` |
| W1 | 输出 | `SubmitOrder` | `String model` `String style` `ArrayList options` | |
| W1 | 输出 | `ComputeCostOfOptions` | `PricedItem[] options` | `Decimal cost` |

**表 13-2.** *CoordinatorOrderEntry 的引脚图例*

| **对象** | **引脚** | **方向** | **名称** | **参数** | **返回值** |
| --- | --- | --- | --- | --- | --- |
| C1 | 输入 | `GetStyles` | `String model` | `String[] styles` |
| C1 | 输入 | `GetColors` | `String model` `String style` | `Color[] colors` |
| C1 | 输入 | `GetOptions` | `String model` `String style` | `ArrayList options` |
| C1 | 输入 | `SubmitOrder` | `String model` `String style` | `PricedItem[] options` |
| C1 | 输入 | `ComputeCostOfOptions` | `PricedItem[] options` | `Decimal cost` |
| C1 | 输出 | `GetStyles` | `String model` | `String [] styles` |
| C1 | 输出 | `GetColors` | `String model` `String style` | `Color[] colors` |
| C1 | 输出 | `GetOptions` | `String model` `String style` | `ArrayList options` |
| C1 | 输出 | `SubmitOrder` | `String model` `String style` | `PricedItem[] options` |

[www.it-ebooks.info](http://www.it-ebooks.info/)

**574**

## 第 13 章 ■ 案例研究 3：分布式工作流系统

**表 13-3.** *路由器的引脚图例*

| **对象** | **引脚** | **方向** | **名称** | **参数** | **返回值** |
| --- | --- | --- | --- | --- | --- |
| R1 | 输入 | `GetStyles` | `String model` | `String [] styles` |
| R1 | 输入 | `GetColors` | `String model` `String style` | `Color[] colors` |
| R1 | 输入 | `GetOptions` | `String model` `String style` | `ArrayList options` |
| R1 | 输入 | `SubmitOrder` | `String model` `String style` | `PricedItem[] options` |
| R1 | 输出 | `GetStyles` | `String model` | `String [] styles` |
| R1 | 输出 | `GetColors` | `String model` `String style` | `Color[] colors` |
| R1 | 输出 | `GetOptions` | `String model` `String style` | `ArrayList options` |
| R1 | 输出 | `SubmitOrder` | `String model` `String style` | `PricedItem[] options` |

要测试 `OrderEntry` 系统，请创建一个简单的测试夹具，其中包含一个承载 `WorkerOrderEntry` 的主窗体。该测试夹具将 `WorkerOrderEntry` 和 `CoordinatorOrderEntry` 一起测试，但采用独立配置，不包含服务器组件。测试夹具的主窗体类为所有 `Coordinator` 事件提供处理程序，模拟 `Router` 的存在。测试夹具的主窗体与 `OrderEntry` 主窗体非常相似，只是多了处理程序方法。

**实现说明** 测试夹具位于与 `OrderEntry` 不同的目录中，并使用文件链接来引用 `WorkerOrderEntry` 和 `CoordinatorOrderEntry` 类。文件链接是 Microsoft Visual Studio .NET 的一种方式，用于在项目中包含位于不同目录中的类。使用 Visual Studio .NET 时，在向项目添加文件时创建文件链接。在“添加现有项”对话框中，选择一个文件，然后单击“打开”按钮上的下拉箭头，并从列表中选择“链接文件”选项。

客户端系统在方法调用中仅使用一种用户定义的类型。该类名为 `PricedItem`，定义在一个名为 `CommonTypes` 的组件中。`OrderEntry` 客户端组件中的大多数类都与 `CommonTypes` 存在类型耦合。图 13-9 显示了详细信息。


以下章节展示了客户端组件中关键的 C# 和 VB .NET 代码。本案例研究省略了构建器和绑定器，以避免引入额外的复杂性和类。每个项目中的 `FormMain` 类同时扮演了构建器和绑定器的角色。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 13 章 ■ 案例研究 3：分布式工作流系统

**575**

`WorkerOrderEntry`

vT

`CoordinatorOrderEntry`

v

`PricedItem`

T

`Router`

vT

`CommonTypes`

`OrderEntry`

**图 13-9.** *与包含系统通用用户定义类型的组件相关的耦合关系*

## C# 代码

### OrderEntry 组件

**// App.config**

```
<configuration>
<system.runtime.remoting>
<application>
<service>
<wellknown
type="OrderProcessor.OrderSystem, OrderProcessor"
mode="Singleton"
url="tcp://localhost:8011/AsapOrders"/>
</service>
</application>
</system.runtime.remoting>
</configuration>
```

**// class FormMain**

```
public class FormMain : System.Windows.Forms.Form
{
    WorkerOrderEntry workerOrderEntry;
    CoordinatorOrderEntry coordinatorOrderEntry;
    Router router;

    public FormMain()
    {
        InitializeComponent();
        Build();
        Bind();
        SetupUi();
    }

    void Build()
    {
        workerOrderEntry = new WorkerOrderEntry();
        coordinatorOrderEntry = new CoordinatorOrderEntry();
        router = new Router();
    }

    void Bind()
    {
        workerOrderEntry.OnGetColors +=
            new WorkerOrderEntry.GetColorsHandler(coordinatorOrderEntry.GetColors);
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
            new CoordinatorOrderEntry.GetColorsHandler(router.GetColors);
        coordinatorOrderEntry.OnGetOptions +=
            new CoordinatorOrderEntry.GetOptionsHandler(router.GetOptions);
        coordinatorOrderEntry.OnGetStyles +=
            new CoordinatorOrderEntry.GetStylesHandler(router.GetStyles);
        coordinatorOrderEntry.OnSubmit +=
            new CoordinatorOrderEntry.SubmitHandler(router.SubmitOrder);
    }

    void SetupUi()
    {
        Controls.Add(workerOrderEntry.panelMain);
        PopulateModels();
    }

    void PopulateModels()
    {
        try
        {
            string[] models = router.GetModels();
            workerOrderEntry.PopulateModels(models);
        }
        catch (Exception ex)
        {
            string msg = string.Format(
                "The server must be running before starting the Order Entry program. " +
                "To run the server, start OrderProcessingHostProgram.exe.\n" +
                "Exception Details: [{0}]", ex.Message);
            MessageBox.Show(msg, "An exception occurred while connecting to server");
            throw ex;
        }
    }

    // …

    [STAThread]
    static void Main()
    {
        FormMain formMain = null;
        try
        {
            formMain = new FormMain();
        }
        catch (Exception ex)
        {
            // exceptions typically occur if the client can't connect to the server
            MessageBox.Show(ex.Message, "An exception occurred");
            return;
        }
        Application.Run(formMain);
    }
}
```

**// class WorkerOrderEntry**

```
public class WorkerOrderEntry : System.Windows.Forms.UserControl
{
    // …

    public WorkerOrderEntry()
    {
        // This call is required by the Windows.Forms Form Designer.
        InitializeComponent();
    }

    // …

    private void comboBoxModel_SelectedIndexChanged(object sender, System.EventArgs e)
    {
        comboBoxStyle.Items.Clear();
        string model = comboBoxModel.Text;
        string[] styles = FireGetStyles(model);
        if (styles == null) return;
        if (styles.Length == 0) return;
        comboBoxStyle.Items.AddRange(styles);
        comboBoxStyle.SelectedIndex = 0;
    }
}
```



```csharp
private void comboBoxStyle_SelectedIndexChanged(object sender, System.EventArgs e)
{
    treeViewOptions.Nodes.Clear();
    string model = comboBoxModel.Text;
    string style = comboBoxStyle.Text;
    ArrayList options = FireGetOptions(model, style);
    if (options != null)
        PopulateOptions(options);
    Color[] colors = FireGetColors(model, style);
    comboBoxColor.Items.Clear();
    if (colors == null) return;
    if (colors.Length == 0) return;
    foreach (Color color in colors)
        comboBoxColor.Items.Add(color.ToKnownColor().ToString());
    comboBoxColor.SelectedIndex = 0;
}
```

// Options 中的每一项都是一个 PricedItem 数组。在每个数组中，
// 第一个元素是选项类别，其余元素是该类别下的选项

```csharp
void PopulateOptions(ArrayList theOptions)
{
    if (theOptions == null) return;
    foreach (PricedItem[] options in theOptions)
        PopulateOption(options);
    treeViewOptions.ExpandAll();
}
```

// 第一项是类别，其余项是选项

```csharp
void PopulateOption(PricedItem[] theOptions)
{
    if (theOptions.Length == 0) return;
    PricedItem category = theOptions[0];
    TreeNode categoryNode = new TreeNode(category.Name);
    categoryNode.Tag = category;
    treeViewOptions.Nodes.Add(categoryNode);
    for (int i = 1; i < theOptions.Length; i++)
    {
        PricedItem option = theOptions[i];
        TreeNode node = new TreeNode(option.Name);
        node.Tag = option;
        categoryNode.Nodes.Add(node);
    }
}
```

```csharp
void PopulateOption(TreeNode theNode, PricedItem[] theOptions)
{
    foreach (PricedItem option in theOptions)
    {
        TreeNode node = new TreeNode(option.Name);
        theNode.Nodes.Add(node);
    }
}
```

```csharp
public void PopulateModels(string[] theModels)
{
    comboBoxModel.Items.Clear();
    if (theModels == null) return;
    if (theModels.Length == 0) return;
    comboBoxModel.Items.AddRange(theModels);
    comboBoxModel.SelectedIndex = 0;
}
```

```csharp
private void treeViewOptions_AfterCheck(object sender,
    System.Windows.Forms.TreeViewEventArgs e)
{
    TreeNode node = e.Node;
    if (node == null) return;
    if (IsCategoryNode(node))
    {
        // 选中或取消选中所有子选项
        foreach (TreeNode childNode in node.Nodes)
            childNode.Checked = node.Checked;
    }
    else
        // 必须是选项节点
        UpdateOptionsCost();
}
```

```csharp
bool IsCategoryNode(TreeNode theNode)
{
    // 类别节点位于根级别
    return theNode.Parent == null;
}
```

```csharp
void UpdateOptionsCost()
{
    ArrayList optionsSelected = new ArrayList();
    // 获取所有已选选项的列表
    foreach (TreeNode categoryNode in treeViewOptions.Nodes)
        foreach (TreeNode optionNode in categoryNode.Nodes)
            if (optionNode.Checked)
                optionsSelected.Add(optionNode.Tag);
    // 计算选项总成本并显示结果
    PricedItem[] options =
        optionsSelected.ToArray(typeof(PricedItem)) as PricedItem[];
    decimal totalPrice = FireComputeCostOfOptions(options);
    labelTotalPrice.Text = totalPrice.ToString("C"); // 显示为货币格式
}
```

```csharp
private void buttonSubmit_Click(object sender, System.EventArgs e)
{
    ArrayList options = new ArrayList();
    foreach (TreeNode categoryNode in treeViewOptions.Nodes)
        foreach (TreeNode optionNode in categoryNode.Nodes)
            if (optionNode.Checked)
                options.Add(optionNode.Tag);
    PricedItem[] items = options.ToArray(typeof(PricedItem)) as PricedItem[];
    Color color = Color.FromName(comboBoxColor.Text);
    FireSubmitOrder(comboBoxModel.Text, comboBoxStyle.Text, color, items);
}
```

```csharp
public delegate string[] GetStylesHandler(string theModel);
public event GetStylesHandler OnGetStyles;
string[] FireGetStyles(string theModel)
{
    if (OnGetStyles == null)
        return null;
    return OnGetStyles(theModel);
}
```

```csharp
public delegate Color[] GetColorsHandler(string theModel, string theStyle);
public event GetColorsHandler OnGetColors;
Color[] FireGetColors(string theModel, string theStyle)
{
    if (OnGetColors == null)
        return null;
    return OnGetColors(theModel, theStyle);
}
```



