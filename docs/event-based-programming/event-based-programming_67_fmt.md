# 第 11 章：案例研究 1：系统浏览器

## 清单 11-15. NavigatorSearch 的 C# 实现

```csharp
public class NavigatorSearch : System.Windows.Forms.UserControl
{
    int itemsFound;
    bool searching;
    bool stopRequested;

    public NavigatorSearch()
    {
        // This call is required by the Windows.Forms Form Designer.
        InitializeComponent();
    }

    public void Start()
    {
        Cursor = Cursors.WaitCursor;
        itemsFound = 0;
        buttonSearch.Text = "Stop";
        stopRequested = false;
        searching = true;
        DoSearch(textBoxLookIn.Text);
        searching = false;
        SearchFinished();
        Cursor = Cursors.Default;
    }

    // recursive method
    void DoSearch(string theFolder)
    {
        if (!Directory.Exists(theFolder)) return;

        // search this folder
        string pattern = textBoxFilename.Text;
        foreach (string filePath in Directory.GetFiles(theFolder, pattern))
        {
            itemsFound++;
            FireItemFound(filePath, itemsFound);
        }

        // search all subdirectories
        foreach (string directory in Directory.GetDirectories(theFolder))
        {
            DoSearch(directory);
            if (stopRequested)
            {
                FireMessage(string.Format("{0} items found", itemsFound));
                return;
            }
        }
    }

    void SearchFinished()
    {
        buttonSearch.Text = "Search";
        Cursor = Cursors.Default;
    }

    void StartSearch(string theFolderPath)
    {
        FireSearchRequested(theFolderPath);
        Cursor = Cursors.WaitCursor;
    }

    void StopSearch()
    {
        stopRequested = true;
        Cursor = Cursors.Default;
    }

    #region Event Handlers
    private void buttonSearch_Click(object sender, System.EventArgs e)
    {
        if (!searching)
            StartSearch(textBoxLookIn.Text);
        else
            StopSearch();
    }

    private void buttonBrowse_Click(object sender, System.EventArgs e)
    {
        if (folderBrowserDialog1.ShowDialog() == DialogResult.OK)
            textBoxLookIn.Text = folderBrowserDialog1.SelectedPath;
    }
    #endregion

    #region Events
    public delegate void SearchRequestedHandler(string theFolderPath);
    public event SearchRequestedHandler OnSearchRequested;

    void FireSearchRequested(string theFolderPath)
    {
        if (OnSearchRequested != null)
            OnSearchRequested(theFolderPath);
    }

    public delegate void ItemFoundHandler(string thePath, int theCurrentCount);
    public event ItemFoundHandler OnItemFound;

    void FireItemFound(string thePath, int theCurrentCount)
    {
        if (OnItemFound != null)
            OnItemFound(thePath, theCurrentCount);
    }

    public delegate void MessageHandler(string theMessage);
    public event MessageHandler OnMessage;

    void FireMessage(string theMessage)
    {
        if (OnMessage != null)
            OnMessage(theMessage);
    }
    #endregion
}
```

## 清单 11-16. NavigatorSearch 的 VB .NET 实现

```vbnet
Public Class NavigatorSearch
    Inherits System.Windows.Forms.UserControl

    Private itemsFound As Integer
    Private searching As Boolean
    Private stopRequested As Boolean

    Public Sub Start()
        Cursor = Cursors.WaitCursor
        itemsFound = 0
        buttonSearch.Text = "Stop"
        stopRequested = False
        searching = True
        DoSearch(textBoxLookIn.Text)
        searching = False
        SearchFinished()
        Cursor = Cursors.Default
    End Sub

    #Region " Windows Form Designer generated code "
    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()
    End Sub
    ' …
    #End Region

    ' recursive method
    Sub DoSearch(ByVal theFolder As String)
        If Not Directory.Exists(theFolder) Then Return

        ' search this folder
        Dim pattern As String = textBoxFilename.Text
        For Each filePath As String In Directory.GetFiles(theFolder, pattern)
            itemsFound += 1
            FireItemFound(filePath, itemsFound)
        Next

        ' search all subdirectories
        For Each dir As String In Directory.GetDirectories(theFolder)
            DoSearch(dir)
            If stopRequested Then
                FireMessage(String.Format("{0} items found", itemsFound))
                Return
            End If
        Next
    End Sub

    Sub SearchFinished()
        buttonSearch.Text = "Search"
        Cursor = Cursors.Default
    End Sub

    Sub StartSearch(ByVal theFolderPath As String)
        FireSearchRequested(theFolderPath)
    End Sub
End Class
```

`Cursor = Cursors.WaitCursor`

`End Sub`

`Sub StopSearch()`

`stopRequested = True`

`Cursor = Cursors.Default`

`End Sub`

`#Region "Event Handlers"`

`Private Sub buttonSearch_Click(ByVal sender As System.Object, ByVal e As System.EventArgs)`

`Handles buttonSearch.Click`

`If Not searching Then`

`StartSearch(textBoxLookIn.Text)`

`Else`

`StopSearch()`

`End If`

`End Sub`

`Private Sub buttonBrowse_Click(ByVal sender As System.Object, ByVal e As System.EventArgs)`

`Handles buttonBrowse.Click`

`If folderBrowserDialog1.ShowDialog() = DialogResult.OK Then`

`textBoxLookIn.Text = folderBrowserDialog1.SelectedPath`

`End If`

`End Sub`

`#End Region`

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 11 章 ■ 案例研究 1：系统浏览器

**491**

`#Region "Events"`

`Public Event OnSearchRequested(ByVal theFolderPath As String) Sub FireSearchRequested(ByVal theFolderPath As String)`

`RaiseEvent OnSearchRequested(theFolderPath)`

`End Sub`

`Public Event OnItemFound(ByVal thePath As String,`

`ByVal theCurrentCount As Integer)`

`Sub FireItemFound(ByVal thePath As String, ByVal theCurrentCount As Integer) RaiseEvent OnItemFound(thePath, theCurrentCount)`

`End Sub`

`Public Event OnMessage(ByVal theMessage As String)`

`Sub FireMessage(ByVal theMessage As String)`

`RaiseEvent OnMessage(theMessage)`

`End Sub`

`#End Region`

`End Class`

每次 `NavigatorSearch` 找到与搜索表达式匹配的文件时，都会触发一个 `OnItemFound` 事件。`ItemFound` 信号被连接到 `CoordinatorSearch.ItemFound`。该通知的目的是显示文件名和已找到的文件数量，这需要更新 UI。由于 `NavigatorSearch.ItemFound` 信号是在后台线程上发送的，`CoordinatorSearch` 必须在将 `ItemFound` 转发给 `ContentSearchResults` 之前切换到 UI 线程。清单 11-17 和清单 11-18 展示了详细信息。

清单 11-17.`CoordinatorSearch 在将通知转发给 UI 元素之前切换到 UI 线程的方式（C# 代码）`

# 第 11 章 ■ 案例研究 1：系统浏览器

```csharp
public class CoordinatorSearch
{
    Control uiControl;
    public CoordinatorSearch(Control theUiControl)
    {
        uiControl = theUiControl;
    }
    public void ItemFound(string thePath, int theCurrentCount)
    {
        FireItemFound(thePath, theCurrentCount);
        if (theCurrentCount == 1)
            FireMessage("1 item found");
        else
            FireMessage(string.Format("{0} items found", theCurrentCount));
    }
    public delegate void ItemFoundHandler(string thePath, int theCurrentCount);
    public event ItemFoundHandler OnItemFound;
    void FireItemFound(string thePath, int theCurrentCount)
    {
        if (OnItemFound != null)
            uiControl.Invoke(OnItemFound, new object[] {thePath, theCurrentCount});
    }
```

[`www.it-ebooks.info`](http://www.it-ebooks.info/)

**492**

```csharp
    public delegate void MessageHandler(string theMessage);
    public event MessageHandler OnMessage;
    private void FireMessage(string theMessage)
    {
        if (OnMessage != null)
            uiControl.Invoke(OnMessage, new object[] {theMessage});
    }
}
```

## 清单 11-18. `CoordinatorSearch` 在将通知转发给 UI 元素之前切换到 UI 线程的方式（VB .NET 代码）

```vb
Public Class CoordinatorSearch
    Private uiControl As Control
    Public Sub New(ByVal theUiControl As Control)
        uiControl = theUiControl
    End Sub
    Public Sub ItemFound(ByVal thePath As String, ByVal theCurrentCount As Integer)
        FireItemFound(thePath, theCurrentCount)
        If (theCurrentCount = 1) Then
            FireMessage("1 item found")
        Else
            FireMessage(String.Format("{0} items found", theCurrentCount))
        End If
    End Sub
    Public Delegate Sub ItemFoundHandler(ByVal thePath As String, ByVal theCurrentCount As Integer)
    Public Event OnItemFound As ItemFoundHandler
    Sub FireItemFound(ByVal thePath As String, ByVal theCurrentCount As Integer)
        uiControl.Invoke(New ItemFoundHandler(AddressOf DoFireItemFound), _
                         New Object() {thePath, theCurrentCount})
    End Sub
    Sub DoFireItemFound(ByVal thePath As String, ByVal theCurrentCount As Integer)
        RaiseEvent OnItemFound(thePath, theCurrentCount)
    End Sub
    Public Delegate Sub MessageHandler(ByVal theMessage As String)
    Public Event OnMessage As MessageHandler
    Public Sub FireMessage(ByVal theMessage As String)
```