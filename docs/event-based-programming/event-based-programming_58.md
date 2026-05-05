# 第 10 章 ■ 功能角色

## Worker 示例

让我们来看一些你可能用到 Worker 的有趣场景。第一个示例展示了如何使用 Worker 来实现用户界面元素。这个示例最显著的特点是 Worker *不*做什么，而是利用 Coordinator 来处理某些事务。第二个示例展示了复合 Worker 如何通过内部 Coordinator 来管理并发问题，从而协调多个从属 Worker。

### 作为 Worker 的用户界面元素

在将用户界面实现为 Worker 时，首先要回答这个问题：“Worker 应该实现哪些业务规则？” UI 元素有两个主要任务：

- 渲染数据
- 捕获用户操作

第一个任务可以通过在设计环境中使用可视化设计器来布局 UI 控件来部分完成。对于面向屏幕的界面，将控件放置在表单、对话框或窗口元素上。对于面向打印机的界面，通常将控件放置在报表元素上，该元素在运行时处理打印机布局细节。可视化设计器允许你以满足业务需求的方式布局 UI 控件。这些需求可能很简单，比如“屏幕需要看起来像某某样子……”或者“屏幕必须允许最终用户执行此操作和彼操作……”更深入的需求则会详细说明每个控件的精确外观和行为。

第二个任务是捕获用户操作。Worker 应处理那些仅需对界面进行简单外观更改的操作，例如显示或隐藏某些内容。需要获取新数据的操作通常应通过触发由 Coordinator 处理的事件来完成。

一旦将 Coordinator 引入场景，就需要明确谁负责什么。Coordinator 和 Worker 之间的分工很直接：Coordinator 负责*显示什么*——换句话说，就是获取数据——而 Worker 决定*如何显示*，这包括在 UI 上布局控件以及格式化数据以供呈现。

作为一个实际示例，考虑一个可能在房地产搜索程序中使用的简单 UI，允许人们搜索房屋。系统必须让用户能够在多个城市中搜索不同类型的房产。假设系统有一个搜索表单，在设计时看起来像图 10-3。

业务要求 UI 允许用户在租房和买房之间进行选择。然后用户输入价格、城市和州，接着运行搜索，返回一个房产列表。UI Worker 可以使用一个单一的类来实现，该类由一个包含嵌入式 UI 控件的表单组成。

“付款模式”分组框显示两个面板，用虚线边框表示。在运行时，根据选中的单选按钮，这两个面板中只有一个可见。中间的分组框显示两个下拉列表，分别显示房地产系统支持的州和城市。底部的分组框包含用户点击“搜索”按钮后找到的房产列表。

让我们看看系统的非可视化部分是如何处理的。当用户点击“租房”或“买房”单选按钮时，唯一需要的操作是显示或隐藏面板。此操作不需要检索任何新数据，因此 Worker 可以直接处理。

当搜索表单首次显示时，它必须包含州和城市的列表。检索列表不是数据呈现问题，因此应将其委托给另一个对象。在此示例中，可以使用 Coordinator 来获取列表，这些列表将是字符串数组。Coordinator *将*州列表*交给* Worker，然后 Worker 将州放入相应的下拉列表中，并选择一个初始州。接着，Worker 需要获取所选州的城市列表。Worker 向 Coordinator 触发一个事件，指定当前选中的是哪个州。然后 Coordinator 检索城市列表，并像之前一样将其交给 Worker。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 4](img/index-342_1.png)

![Image 5](img/index-342_2.png)

**339**

**图 10-3.** *一个作为 Worker 实现的简单 UI 的设计时外观*

在 UI 中两个下拉列表的正下方，是一个显示日期的文本字段。将确定显示什么日期的任务分配给 Coordinator。然后 Worker 根据业务需求格式化并显示该日期。

底部的分组框包含满足搜索条件的房产列表。当用户点击“搜索”按钮时，Worker 向 Coordinator 触发一个事件，Coordinator 检索相应的房产。它将房产交给 Worker，Worker 格式化数据并将其显示在屏幕底部的列表中。图 10-4 显示了运行搜索后系统可能的样子。

**图 10-4.** *UI 组件的运行时外观*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**340**

图 10-4 显示“成本”列包含一些数据格式，例如美元符号、千位分组逗号、小数点以及两位小数。Worker 处理此数据格式。业务需求表明用户必须能够通过点击列标题对列表进行排序。Worker 应处理排序操作，因为无需检索数据。

最后一个设计说明是关于鼠标光标的。谁应该控制它？当长时间操作正在进行时，鼠标光标通常显示为沙漏。Coordinator 负责检索数据。Worker 不知道检索是否需要很长时间，因此它不知道何时显示忙碌光标。一种选择是让 Worker 在触发任何事件之前显示忙碌光标，并在事件完成时恢复为正常光标。

或者，Coordinator 可以控制光标。由于 Coordinator 没有用户界面而 Worker 有，因此 Coordinator 需要在长时间检索操作期间控制 Worker 的光标。同理，如果存在状态栏，Coordinator 也可能控制 Worker 的状态栏，以便在长时间操作进行期间显示消息。图 10-5 至图 10-7 中的交互图显示了系统的基本用例。

Coordinator

Worker

`ShowDialog()`

`Create()`

`Bind()`

`Set Initial Values()`

**图 10-5.** *实例化并连接 Worker 的 Coordinator*

Worker

Worker

`Select Rent or Buy()`

`SortPropertiesFound()`

`Show/Hide Panels()`

`Sort Properties()`

**图 10-6.** *Worker 可以自行处理的用户操作*

Worker

Coordinator

Worker

Coordinator

`Select State()`

`StateChanged()`

`Search()`

`SearchToBuyOrRent()`

`Update Cities`

`Update Properties Found()`

**图 10-7.** *处理涉及 Coordinator 的用户操作*

请注意，图 10-7 显示了对 Worker 的重入调用。`Update Cities` 和 `Update Properties Found` 通知是可重入的。当 Worker 在发送 `Update Cities` 通知后被阻塞时，Coordinator 获取城市列表并回调 Worker。如果重入是

[www.it-ebooks.info](http://www.it-ebooks.info/)

**341**


```markdown
当`Worker`触发`StateChanged`事件时，它可能会提供一个信封，`Coordinator`可以将城市列表放入其中。清单 10-1 和清单 10-2 展示了`Coordinator`和`Worker`的 C#和 VB .NET 实现。

**清单 10-1.** *UI 示例的 C#实现*

```csharp
// Coordinator.cs

using System;

using System.Windows.Forms;

using System.Threading;

namespace UserInterfaceExample

{

public class Coordinator

{

FormWorker worker;

public void ShowDialog()

{

if (worker == null)

{

worker = new FormWorker();

worker.OnStateChanged +=

new FormWorker.StateChangedHandler(worker_OnStateChanged);

worker.OnSearchToBuy +=

new FormWorker.SearchToBuyHandler(worker_OnSearchToBuy);

worker.OnSearchToRent +=

new FormWorker.SearchToRentHandler(worker_OnSearchToRent);

worker.States = new string[ ] {"California", "Texas", "New York"}; worker.DateOfLastUpdate = DateTime.Now;

}

worker.ShowDialog();

}

private void worker_OnStateChanged(string theState)

{

worker.Cursor = Cursors.WaitCursor;

switch (theState)

{

case "California":

worker.Cities = new string[ ] {"Los Angeles", "San Francisco"}; break;

case "Texas":

worker.Cities = new string[ ] {"Dallas", "Austin"}; break;

case "New York":

worker.Cities = new string[ ] {"New York City", "Albany"}; break;

default:

worker.Cities = null;

break;

}

Thread.Sleep(500); // simulate a lengthy operation

worker.Cursor = Cursors.Default;

}

private void worker_OnSearchToBuy(string theState, string theCity, float theMonthlyRent)

{

worker.Cursor = Cursors.WaitCursor;

worker.PropertiesFound = new PropertyFound[ ]

{

new PropertyFound(600000, 2200, "3 bedrooms, 4 bathrooms"), new PropertyFound(850000, 2100, "3 bedrooms, 3 bathrooms"), new PropertyFound(1000000, 3300, "4 bedrooms, 4 bathrooms"), new PropertyFound(1200000, 4000, "5 bedrooms, 5 bathrooms")

};

Thread.Sleep(500); // simulate a lengthy operation

worker.Cursor = Cursors.Default;

}

private void worker_OnSearchToRent(string theState, string theCity, float theMonthlyRent)

{

worker.Cursor = Cursors.WaitCursor;

worker.PropertiesFound = new PropertyFound[ ]

{

new PropertyFound(950, 900, "3 bedrooms, 3 bathrooms"), new PropertyFound(1200, 1200, "3 bedrooms, 2 bathrooms"), new PropertyFound(1400, 1100, "3 bedrooms, 3 bathrooms"), new PropertyFound(1750, 1800, "4 bedrooms, 3 bathrooms")

};

Thread.Sleep(500); // simulate a lengthy operation

worker.Cursor = Cursors.Default;

}

}

}
```

```csharp
// FormWorker.cs

using System;

using System.Drawing;

using System.Collections;

using System.ComponentModel;

using System.Windows.Forms;

namespace UserInterfaceExample

{

public class FormWorker : System.Windows.Forms.Form

{

// declare all the controls

private System.Windows.Forms.RadioButton radioButtonRent;

private System.Windows.Forms.RadioButton radioButtonBuy;

// …

public FormWorker()

{

InitializeComponent();

radioButtonRent.Checked = true;

}

#region Windows Form Designer generated code

// …

#endregion

public string[ ] States

{

set

{

comboBoxState.Items.Clear();

comboBoxState.Items.AddRange(value);

comboBoxState.SelectedIndex = 0;

}

}

public string[ ] Cities

{

set

{

comboBoxCity.Items.Clear();

if (value == null) return;

comboBoxCity.Items.AddRange(value);

comboBoxCity.SelectedIndex = 0;

}

}

public DateTime DateOfLastUpdate

{

// date only, e.g. "2006 12 19"

set {labelDate.Text = value.Date.ToString("d");}

}

public PropertyFound[ ] PropertiesFound

{

set

{

listViewPropertiesFound.Items.Clear();

if (value == null) return;

foreach (PropertyFound property in value)

{

// display cost as a currency

ListViewItem item = new ListViewItem(property.Cost.ToString("C")); item.SubItems.Add(property.Size.ToString());

item.SubItems.Add(property.Description);

listViewPropertiesFound.Items.Add(item);

}

}

}

}
```



```csharp
private void comboBoxState_SelectedIndexChanged(object sender, System.EventArgs e)
{
    if (comboBoxState.SelectedIndex >= 0)
        FireStateChanged(comboBoxState.Text);
}

private void radioButtonRent_CheckedChanged(object sender, System.EventArgs e)
{
    panelRent.Visible = radioButtonRent.Checked;
    panelBuy.Visible = !radioButtonRent.Checked;
}

private void radioButtonBuy_CheckedChanged(object sender, System.EventArgs e)
{
    panelRent.Visible = !radioButtonBuy.Checked;
    panelBuy.Visible = radioButtonBuy.Checked;
}

private void buttonSearch_Click(object sender, System.EventArgs e)
{
    if (radioButtonRent.Checked)
        FireSearchToRent(comboBoxState.Text, comboBoxCity.Text,
            (float)numericUpDownMontlyRent.Value);
    else
        FireSearchToBuy(comboBoxState.Text, comboBoxCity.Text,
            (float)numericUpDownPrice.Value);
}

private void listViewPropertiesFound_ColumnClick(object sender, System.Windows.Forms.ColumnClickEventArgs e)
{
    // 设置排序器并重新排序列表视图
    listViewPropertiesFound.ListViewItemSorter = new PropertyComparer(e.Column);
}

public delegate void StateChangedHandler(string theState);
public event StateChangedHandler OnStateChanged;

void FireStateChanged(string theState)
{
    if (OnStateChanged == null) return;
    OnStateChanged(theState);
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 10 章 ■ 功能角色**

**345**

```csharp
public delegate void SearchToRentHandler(string theState,
    string theCity,
    float theMonthlyRent);
public event SearchToRentHandler OnSearchToRent;

void FireSearchToRent(string theState, string theCity, float theMonthlyRent)
{
    if (OnSearchToRent == null) return;
    OnSearchToRent(theState, theCity, theMonthlyRent);
}

public delegate void SearchToBuyHandler(string theState,
    string theCity,
    float thePrice);
public event SearchToBuyHandler OnSearchToBuy;

void FireSearchToBuy(string theState, string theCity, float thePrice)
{
    if (OnSearchToBuy == null) return;
    OnSearchToBuy(theState, theCity, thePrice);
}
}
```

```csharp
// PropertyFound.cs
using System;
using System.Collections;
using System.Windows.Forms;
using System.Globalization;

namespace UserInterfaceExample
{
    public class PropertyFound
    {
        public float Cost;
        public float Size;
        public string Description;

        public PropertyFound(float theCost, float theSize, string theDescription)
        {
            Cost = theCost;
            Size = theSize;
            Description = theDescription;
        }
    }

    // 用于按列排序“已找到的房产”列表视图
    class PropertyComparer : IComparer
    {
        private int column;

        public PropertyComparer(int theColumn)
        {
            column = theColumn;
        }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**346**

**第 10 章 ■ 功能角色**

```csharp
        public int Compare(object x, object y)
        {
            string s1 = ((ListViewItem)x).SubItems[column].Text;
            string s2 = ((ListViewItem)y).SubItems[column].Text;

            if (column == 2)
                // 第 2 列是字符串
                return string.Compare(s1, s2);
            else
            {
                // 第 0 列和第 1 列是浮点数
                NumberStyles currencyStyle =
                    NumberStyles.AllowCurrencySymbol |
                    NumberStyles.AllowThousands |
                    NumberStyles.AllowDecimalPoint;
                float a = float.Parse(s1, currencyStyle);
                float b = float.Parse(s2, currencyStyle);
                return a.CompareTo(b);
            }
        }
    }
}
```

**清单 10-2.** *UI 示例的 VB .NET 实现*

```vb
'Coordinator.vb
Imports System.Threading

Public Class Coordinator
    Private worker As FormWorker

    Public Sub ShowDialog()
        If worker Is Nothing Then
            worker = New FormWorker
            AddHandler worker.OnStateChanged, AddressOf worker_OnStateChanged
            AddHandler worker.OnSearchToBuy, AddressOf worker_OnSearchToBuy
            AddHandler worker.OnSearchToRent, AddressOf worker_OnSearchToRent
            worker.States = New String() {"California", "Texas", "New York"}
            worker.DateOfLastUpdate = DateTime.Now
        End If
        worker.ShowDialog()
    End Sub

    Private Sub worker_OnStateChanged(ByVal theState As String)
        worker.Cursor = Cursors.WaitCursor
        Select Case theState
            Case "California"
                worker.Cities = New String() {"Los Angeles", "San Francisco"}
            Case "Texas"
                worker.Cities = New String() {"Dallas", "Austin"}
            Case "New York"
                worker.Cities = New String() {"New York City", "Albany"}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 10 章 ■ 功能角色**

**347**


```vb
Case Else
    worker.Cities = Nothing
End Select

Thread.Sleep(500) ' 模拟耗时操作
worker.Cursor = Cursors.Default
End Sub

Private Sub worker_OnSearchToBuy(ByVal theState As String,
                                 ByVal theCity As String,
                                 ByVal theMonthlyRent As Single)
    worker.Cursor = Cursors.WaitCursor
    Dim properties() As PropertyFound = New PropertyFound() {
        New PropertyFound(600000, 2200, "3 间卧室，4 间浴室"),
        New PropertyFound(850000, 2100, "3 间卧室，3 间浴室"),
        New PropertyFound(1000000, 3300, "4 间卧室，4 间浴室"),
        New PropertyFound(1200000, 4000, "5 间卧室，5 间浴室")
    }
    worker.PropertiesFound = properties
    Thread.Sleep(500) ' 模拟耗时操作
    worker.Cursor = Cursors.Default
End Sub

Private Sub worker_OnSearchToRent(ByVal theState As String,
                                 ByVal theCity As String,
                                 ByVal theMonthlyRent As Single)
    worker.Cursor = Cursors.WaitCursor
    Dim properties() As PropertyFound = New PropertyFound() {
        New PropertyFound(950, 900, "3 间卧室，3 间浴室"),
        New PropertyFound(1200, 1200, "3 间卧室，2 间浴室"),
        New PropertyFound(1400, 1100, "3 间卧室，3 间浴室"),
        New PropertyFound(1750, 1800, "4 间卧室，3 间浴室")
    }
    worker.PropertiesFound = properties
    Thread.Sleep(500) ' 模拟耗时操作
    worker.Cursor = Cursors.Default
End Sub

End Class

'FormWorker.vb
Public Class FormWorker
    Inherits System.Windows.Forms.Form

#Region " Windows 窗体设计器生成的代码 "
    Public Sub New()
        MyBase.New()
        'Windows 窗体设计器要求调用此方法。
        InitializeComponent()
        RadioButtonRent.Checked = True
    End Sub

    '声明所有控件
    Friend WithEvents RadioButtonBuy As RadioButton
    Friend WithEvents RadioButtonRent As RadioButton
    ' ...
#End Region

#Region "Windows 窗体设计器生成的代码"
    ' …
#End Region

    Public WriteOnly Property States() As String()
        Set(ByVal Value As String())
            ComboBoxState.Items.Clear()
            ComboBoxState.Items.AddRange(Value)
            ComboBoxState.SelectedIndex = 0
        End Set
    End Property

    Public WriteOnly Property Cities() As String()
        Set(ByVal Value As String())
            comboBoxCity.Items.Clear()
            If Value Is Nothing Then Return
            comboBoxCity.Items.AddRange(Value)
            comboBoxCity.SelectedIndex = 0
        End Set
    End Property

    Public WriteOnly Property DateOfLastUpdate() As DateTime
        Set(ByVal Value As DateTime)
            ' 仅显示日期，例如 "2006 12 19"
            LabelDate.Text = Value.Date.ToString("d")
        End Set
    End Property

    Public WriteOnly Property PropertiesFound() As PropertyFound()
        Set(ByVal Value As PropertyFound())
            ListViewPropertiesFound.Items.Clear()
            If Value Is Nothing Then Return
            For Each p As PropertyFound In Value
                ' 将成本显示为货币格式
                Dim item As New ListViewItem(p.Cost.ToString("C"))
                item.SubItems.Add(p.Size.ToString())
                item.SubItems.Add(p.Description)
                ListViewPropertiesFound.Items.Add(item)
            Next
        End Set
    End Property

    Private Sub ComboBoxState_SelectedValueChanged(ByVal sender As Object, ByVal e As System.EventArgs) Handles ComboBoxState.SelectedValueChanged
        If ComboBoxState.SelectedIndex >= 0 Then
            FireStateChanged(ComboBoxState.Text)
        End If
    End Sub

    Private Sub RadioButtonRent_CheckedChanged(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles RadioButtonRent.CheckedChanged
        PanelRent.Visible = RadioButtonRent.Checked
        PanelBuy.Visible = Not RadioButtonRent.Checked
    End Sub

    Private Sub RadioButtonBuy_CheckedChanged(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles RadioButtonBuy.CheckedChanged
        PanelRent.Visible = Not RadioButtonBuy.Checked
        PanelBuy.Visible = RadioButtonBuy.Checked
    End Sub

    Private Sub ButtonSearch_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles ButtonSearch.Click
        If (RadioButtonRent.Checked) Then
            FireSearchToRent(ComboBoxState.Text, ComboBoxCity.Text,
                             CType(NumericUpDownMontlyRent.Value, Single))
        Else
            FireSearchToBuy(ComboBoxState.Text, ComboBoxCity.Text,
                            CType(NumericUpDownPrice.Value, Single))
        End If
    End Sub
End Class
```

```vb
Private Sub ListViewPropertiesFound_ColumnClick(ByVal sender As Object, ByVal e As System.Windows.Forms.ColumnClickEventArgs)
    Handles ListViewPropertiesFound.ColumnClick
    ' 设置排序器并重新排序列表视图
    ListViewPropertiesFound.ListViewItemSorter = New PropertyComparer(e.Column)
End Sub

Public Event OnStateChanged(ByVal theState As String)

Sub FireStateChanged(ByVal theState As String)
    RaiseEvent OnStateChanged(theState)
End Sub

Public Event OnSearchToRent(ByVal theState As String, ByVal theCity As String, ByVal theMonthlyRent As Single)

Sub FireSearchToRent(ByVal theState As String, ByVal theCity As String, ByVal theMonthlyRent As Single)
    RaiseEvent OnSearchToRent(theState, theCity, theMonthlyRent)
End Sub

Public Event OnSearchToBuy(ByVal theState As String, ByVal theCity As String, ByVal theMonthlyRent As Single)

Sub FireSearchToBuy(ByVal theState As String, ByVal theCity As String, ByVal theMonthlyRent As Single)
    RaiseEvent OnSearchToBuy(theState, theCity, theMonthlyRent)
End Sub

End Class

' PropertyFound.vb
Imports System.Globalization

Public Class PropertyFound
    Public Cost As Single
    Public Size As Single
    Public Description As String

    Public Sub New(ByVal theCost As Single, ByVal theSize As Single, ByVal theDescription As String)
        Cost = theCost
        Size = theSize
        Description = theDescription
    End Sub
End Class

' 用于在“已找到属性”列表视图中按列排序
Class PropertyComparer
    Implements IComparer

    Private column As Integer

    Public Sub New(ByVal theColumn As Integer)
        column = theColumn
    End Sub

    Public Function Compare(ByVal x As Object, ByVal y As Object) As Integer Implements IComparer.Compare
        Dim s1 As String = CType(x, ListViewItem).SubItems(column).Text
        Dim s2 As String = CType(y, ListViewItem).SubItems(column).Text
        If (column = 2) Then
            ' 第 2 列为字符串
            Return String.Compare(s1, s2)
        Else
            ' 第 0 列和第 1 列为浮点数
            Dim currencyStyle As NumberStyles = NumberStyles.AllowCurrencySymbol Or NumberStyles.AllowThousands Or NumberStyles.AllowDecimalPoint
            Dim a As Single = Single.Parse(s1, currencyStyle)
            Dim b As Single = Single.Parse(s2, currencyStyle)
            Return a.CompareTo(b)
        End If
    End Function
End Class
```

为保持示例简洁，我没有使用单独的 `Binder` 对象来连接 `Coordinator` 和 `Worker`。`Coordinator` 直接实例化 `Worker` 并自行完成连接，因此 `Coordinator` 与 `Worker` 之间存在类型耦合。在本例中，这种耦合不会带来特殊问题。

`Worker` 仅通过无类型对象调用通知与 `Coordinator` 通信，因此 `Worker` 与 `Coordinator` 之间没有任何耦合。因此，你可以将 `Worker` 与 `Coordinator` 分开开发和测试。

## 数据绑定用户界面

许多用户界面包含*数据绑定*控件，这些控件与数据库结果集绑定。数据绑定控件显示结果集中包含的值。数据绑定控件有两种基本类型：简单绑定和复杂绑定。前者仅显示结果集中当前选中行的一个字段。后者显示结果集中多行的多个字段。在处理数据绑定控件时，应如何在 `Coordinator` 和 `Worker` 之间分配工作负载？基本指导原则与之前相同，但可以重新表述如下：

- `Coordinator` 负责检索数据。
- `Worker` 负责向用户呈现数据。

该指导原则并不意味着协调器总是直接自行检索数据。在许多情况下，协调器需要向其他协调器触发事件以获取所需数据，有时甚至会引发一系列活动。一旦协调器获得请求的信息，它们就会将其交给 `Worker`。对于数据绑定控件，信息以结果集的形式提供。

用户界面通常提供一种方式，让用户更改结果集中的*当前行*。所有绑定到给定结果集的 UI 控件都应能够更新其显示的值，而无需调用协调器。有时，更改结果集的当前行需要检索其他数据。例如，如果结果集是主从关系中的主表，则更改选中的主表行需要检索新的子表行。在这种情况下，应直接或间接使用协调器来获取新的子表行。

## 并发 Worker

在许多情况下，Worker 可能需要异步处理请求，例如为不同的客户端提供服务或同时执行多项任务。与其采用单一 Worker 设计，不如将系统拆分为多个部分，如图 10-2 所示。顶层 `Worker` 处理传入的请求，并将其分派给在独立线程上运行的下级 Worker。线程管理任务被分配给协调器，以便 Worker 可以专注于完成工作，而无需担心时序问题。

例如，假设你需要构建一个服务，用于处理来自客户端应用程序的并发请求。所有客户端都与同一个服务交互，该服务公开一个 `ProcessRequest` 方法。该服务必须能够同时处理任意数量的请求。你可以使用三个类来设计该系统，如图 10-8 所示。

名为 `WorkerRequestDispatcher` 的类负责处理传入的客户端请求。当请求到达时，调度器调用 `Coordinator.Run`，后者创建一个 `WorkerRequestHandler` 并在独立线程上运行它，如图 10-9 所示。

该设计涉及顶层 `Worker`（`WorkerRequestDispatcher`）与 `Coordinator` 之间的异步盲交互。之所以称为盲交互，是因为顶层 `Worker` 不会从下级 Worker 收到完成反馈。要添加反馈，最简单的解决方案是让 `WorkerRequestHandler` 触发一个完成事件，该事件连接回 `WorkerRequestDispatcher`。

**WorkerRequestDispatcher**
+ProcessRequest()

协调器

**Coordinator**
**WorkerRequestHandler**
+Run(in theHandler : WorkerRequestHandler)
*
+Process()

**图 10-8.** *并发 Worker 系统的类图*

WorkerRequestDispatcher
Coordinator
WorkerRequestHandler
线程

ProcessRequest()
Run()
Create()
Create()
异步调用
Run()

**图 10-9.** *顶层 Worker 如何使用 Coordinator 并发运行下级 Worker*

虽然这种方法本身没有根本性错误，但需要指出的是，顶层 `Worker` 中的事件处理程序将在下级 `Worker` 的线程上执行。如果顶层 `Worker` 不是线程安全的——这种情况比人们预期的更为常见——就会引发问题。在许多具有 UI 的软件系统中，很大一部分代码通常会在 UI 线程上执行。如果调度器在 UI 线程上运行，并且在 `Worker` 完成事件触发时尝试更新 UI 以响应下级通知，则可能会出现问题。

为什么？因为 GUI 操作系统通常期望只有运行在 UI 线程上的代码才能更新 UI。从其他线程执行的更新可能会导致奇怪的行为或竞态条件。



这意味着，你不应该让下属工作线程在自己的后台线程上向调度器触发事件。任何到达调度器的通知都必须在调度器所在的 UI 线程上运行。由于所有工作线程都不应包含任何与线程相关的代码，你必须在通知传递期间使用一个独立的对象来进行线程切换管理。图 10-9 所示的设计使用了一个`Coordinator`来创建线程，以运行下属工作线程。同样地，使用`Coordinator`来处理完成通知的线程切换逻辑也是合理的。`Coordinator`充当了下属工作线程与顶层工作线程之间的中介。与 UI 线程的同步是一个依赖于操作系统的操作。在 .NET Framework 中，这是通过`Control.Invoke`方法实现的。`Control`类是所有 UI 控件的基类。该方法接受两个参数：一个方法引用和一个对象数组。`Control.Invoke`在 UI 线程上调用所引用的方法，并将对象数组作为参数传递给该方法。图 10-10 展示了事件通知序列。

[www.it-ebooks.info](http://www.it-ebooks.info/)

C H A P T E R 1 0 ■ F U N C T I O N A L R O L E S

**353**

`WorkerRequestDispatcher`

`WorkerRequestHandler`

`Coordinator`

`Control`

`RequestCompleted()`

此调用执行

`Invoke()`

线程切换

发生在 UI 线程上

`RequestComplete()`

**Figure 10-10.** *使用 Coordinator 将下属 Worker 的完成反馈通知切换到 UI 线程*

图中所示的`Control`类可以是系统中的任何 UI 控件，因为给定程序的所有 UI 元素都在同一个 UI 线程上运行。`Control.Invoke`内部所做的是将对所引用方法的调用注入到应用程序的消息队列中。`Control.Invoke`会阻塞，直到所引用的方法返回。

清单 10-3 和清单 10-4 展示了调度器类的 C# 和 VB .NET 实现。

**Listing 10-3.** *顶层调度器 Worker 的 C# 实现*
```
using System;
using System.Windows.Forms;

namespace ConcurrentWorkers
{
    public class WorkerRequestDispatcher
    {
        Coordinator coordinator;

        public WorkerRequestDispatcher(Control theUiControl)
        {
            coordinator = new Coordinator(theUiControl);
            coordinator.OnRequestCompleted +=
                new Coordinator.RequestCompletedHandler(RequestCompletedHandler);
        }

        public void ProcessRequest()
        {
            coordinator.Run();
        }

        public void Stop()
        {
            coordinator.Stop();
        }

        private void RequestCompletedHandler()
        {
            FireRequestCompleted();
        }

        [www.it-ebooks.info](http://www.it-ebooks.info/)

        **354**

        C H A P T E R 1 0 ■ F U N C T I O N A L R O L E S

        public delegate void EventRequestCompleted();
        public event EventRequestCompleted OnRequestCompleted;

        public void FireRequestCompleted()
        {
            if (OnRequestCompleted == null) return;
            OnRequestCompleted();
        }
    }
}
```

**Listing 10-4.** *顶层调度器 Worker 的 VB .NET 实现*
```
Public Class WorkerRequestDispatcher
    Private coordinator As Coordinator

    Public Sub New(ByVal theUiControl As Control)
        coordinator = New Coordinator(theUiControl)
        'we can't use AddHandler here, because
        'OnRequestCompleted is a Delegate, not an Event
        coordinator.OnRequestCompleted = AddressOf RequestCompletedHandler
    End Sub

    Public Sub ProcessRequest()
        coordinator.Run()
    End Sub

    Public Sub [Stop]()
        coordinator.Stop()
    End Sub

    Private Sub RequestCompletedHandler()
        FireRequestCompleted()
    End Sub

    Public Event OnRequestCompleted()

    Public Sub FireRequestCompleted()
        RaiseEvent OnRequestCompleted()
    End Sub

End Class
```

顶层`Worker`的构造函数期望一个`Control`对象作为参数。这个对象稍后将在`Coordinator`中用于切换到 UI 线程，以便向下属工作线程的完成反馈事件触发给调度器。清单 10-5 和清单 10-6 展示了下属`Worker`类的 C# 和 VB .NET 实现。

**Listing 10-5.** *下属 Worker 的 C# 实现*
```
using System;
using System.Threading;

namespace ConcurrentWorkers
{




```csharp
public class WorkerRequestHandler
{
    // used to generate a variable execution time
    static Random random = new Random();

    public void Process()
    {
        DoProcess();
        FireRequestCompleted();
    }

    void DoProcess()
    {
        // determine a random execution time (< 5 seconds)
        int delay = random.Next(50);
        if (delay < 1)
            delay = 1;

        // pretend we're doing something...
        while (delay > 0)
        {
            Thread.Sleep(100);
            delay--;
        }
    }

    public delegate void EventRequestCompleted(WorkerRequestHandler theHandler);
    public event EventRequestCompleted OnRequestCompleted;

    public void FireRequestCompleted()
    {
        if (OnRequestCompleted == null) return;
        OnRequestCompleted(this);
    }
}
```

**列表 10-6.** *从属工作线程的 VB .NET 实现*

```vb
Imports System.Threading

Public Class WorkerRequestHandler
    ' used to generate a variable execution time
    Shared random As New Random

    Public Sub Process()
        DoProcess()
        FireRequestCompleted()
    End Sub

    Private Sub DoProcess()
        ' determine a random execution time (< 5 seconds)
        Dim delay As Integer = random.Next(50)
        If delay < 1 Then
            delay = 1
        End If

        ' pretend we're doing something...
        While (delay > 0)
            Thread.Sleep(100)
            delay = 1
        End While
    End Sub

    Public Event OnRequestCompleted(ByVal theHandler As WorkerRequestHandler)
    Public Sub FireRequestCompleted()
        RaiseEvent OnRequestCompleted(Me)
    End Sub
End Class
```

方法 `DoProcess` 是从属工作线程完成其主要处理任务的地方。该示例只是随机休眠一段时间。当从属工作线程完成请求处理后，它会向协调器触发一个 `RequestCompleted` 事件。列表 10-7 和列表 10-8 展示了协调器的 C# 和 VB .NET 实现。

**列表 10-7.** *协调器的 C# 实现*

```csharp
using System;
using System.Collections;
using System.Windows.Forms;
using System.Threading;

namespace ConcurrentWorkers
{
    public class Coordinator
    {
        Control uiControl;
        // key is WorkerRequestHandler, value is Thread
        Hashtable threads = new Hashtable();

        public Coordinator(Control theUiControl)
        {
            uiControl = theUiControl;
        }

        public void Run()
        {
            lock(this)
            {
                WorkerRequestHandler handler = new WorkerRequestHandler();
                Thread thread = new Thread(new ThreadStart(handler.Process));
                handler.OnRequestCompleted +=
                    new WorkerRequestHandler.EventRequestCompleted(HandlerCompleted);
                threads.Add(handler, thread);
                thread.Start();
            }
        }

        public void Stop()
        {
            lock(this)
            {
                foreach (Thread thread in threads.Values)
                    thread.Abort();
                threads.Clear();
            }
        }

        public void HandlerCompleted(WorkerRequestHandler theHandler)
        {
            lock(this)
            {
                threads.Remove(theHandler);
            }
            FireRequestCompleted();
        }

        public delegate void RequestCompletedHandler();
        public event RequestCompletedHandler OnRequestCompleted;

        public void FireRequestCompleted()
        {
            if (OnRequestCompleted == null) return;
            // fire event on the UI thread
            lock(this)
            {
                uiControl.Invoke(OnRequestCompleted);
            }
        }
    }
}
```

**列表 10-8.** *协调器的 VB .NET 实现*

```vb
Imports System.Threading

Public Class Coordinator
    Private uiControl As Control
    ' key is WorkerRequestHandler, value is Thread
    Dim threads As New Hashtable

    Public Sub New(ByVal theUiControl As Control)
        uiControl = theUiControl
    End Sub

    Public Sub Run()
        SyncLock (Me)
            Dim handler As New WorkerRequestHandler
            Dim thread As New Thread(AddressOf handler.Process)
            AddHandler handler.OnRequestCompleted, AddressOf HandlerCompleted
            threads.Add(handler, thread)
            thread.Start()
        End SyncLock
    End Sub

    Public Sub [Stop]()
        SyncLock (Me)
            For Each t As Thread In threads.Values
                t.Abort()
            Next
            threads.Clear()
        End SyncLock
    End Sub

    Public Sub HandlerCompleted(ByVal theHandler As WorkerRequestHandler)
        SyncLock (Me)
            threads.Remove(theHandler)
        End SyncLock
        FireRequestCompleted()
    End Sub

    Public Delegate Sub RequestCompletedHandler()
End Class
```



```vb
Public OnRequestCompleted As RequestCompletedHandler

Public Sub FireRequestCompleted()

    ' 在 UI 线程上触发事件
    SyncLock (Me)
        uiControl.Invoke(OnRequestCompleted)
    End SyncLock

End Sub

End Class
```

`Coordinator` 是系统中唯一包含线程同步逻辑的类。在此示例中，各个类之间存在类型耦合，如图 10-11 所示。

**WorkerRequestDispatcher**

vT

**Coordinator**

**WorkerRequestHandler**

vT

**图 10-11.** *示例实现中各类之间的耦合关系* 所有类都位于同一组件中，因此这种耦合不会造成任何部署问题。然而，这种耦合会阻止你单独测试 `WorkerRequestHandler` 和 `Coordinator`。在本章后面的“绑定器”部分，我将展示如何使用绑定器来消除类型耦合。

[www.it-ebooks.info](http://www.it-ebooks.info/)

