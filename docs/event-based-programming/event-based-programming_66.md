# 第 11 章 ■ 案例研究 1：系统浏览器

**465**

**清单 11-6.** *Binder 的 VB .NET 实现*

```vbnet
Public Class Binder

    Private builder As Builder

    ' 仅在启动期间使用此处理程序，
    ' 用于在启动画面上显示进度
    Private progressUpdater As NavigatorFolders.ProgressHandler

    Public Sub New(ByVal theBuilder As Builder)
        builder = theBuilder
        progressUpdater = AddressOf builder.formSplash.UpdateProgress
    End Sub

    Public Sub Bind()
        AddHandler builder.formMenuToolBar.OnViewFolders,
            AddressOf builder.formMain.ShowFolders
        AddHandler builder.formMenuToolBar.OnViewFolders,
            AddressOf builder.userSettings.ShowFolders
        AddHandler builder.formMenuToolBar.OnViewSearch,
            AddressOf builder.formMain.ShowSearch
        AddHandler builder.formMenuToolBar.OnViewSearch,
            AddressOf builder.userSettings.ShowSearch
        AddHandler builder.formMenuToolBar.OnViewIcons,
            AddressOf builder.contentFolders.ShowIcons
        AddHandler builder.formMenuToolBar.OnViewIcons,
            AddressOf builder.contentSearch.ShowIcons
        AddHandler builder.formMenuToolBar.OnViewDetails,
            AddressOf builder.contentFolders.ShowDetails
        AddHandler builder.formMenuToolBar.OnViewDetails,
            AddressOf builder.contentSearch.ShowDetails
        AddHandler builder.formMenuToolBar.OnUpSelected,
            AddressOf builder.navigatorFolders.SelectParentFolder
        AddHandler builder.formMenuToolBar.OnAddressChanged,
            AddressOf builder.navigatorFolders.SelectFolder
        AddHandler builder.navigatorFolders.OnFolderChanged,
            AddressOf builder.contentFolders.Populate
        AddHandler builder.navigatorFolders.OnFolderChanged,
            AddressOf builder.formMenuToolBar.ShowAddress
        AddHandler builder.navigatorFolders.OnMessage,
            AddressOf builder.statusBar.Message
        AddHandler builder.contentFolders.OnMessage,
            AddressOf builder.statusBar.Message
        AddHandler builder.contentFolders.OnFolderDoubleClicked,
            AddressOf builder.navigatorFolders.SelectFolder
        AddHandler builder.coordinatorSearch.OnSearchRequested,
            AddressOf builder.contentSearch.Clear

        '以下是一个委托，而非事件
        builder.coordinatorSearch.OnSearchStart =
            AddressOf builder.navigatorSearch.Start

        AddHandler builder.coordinatorSearch.OnItemFound,
            AddressOf builder.contentSearch.Add
        AddHandler builder.coordinatorSearch.OnMessage,
            AddressOf builder.statusBar.Message
        AddHandler builder.navigatorSearch.OnSearchRequested,
            AddressOf builder.formMenuToolBar.ShowAddress
        AddHandler builder.navigatorSearch.OnSearchRequested,
            AddressOf builder.coordinatorSearch.StartSearch
        AddHandler builder.navigatorSearch.OnItemFound,
            AddressOf builder.coordinatorSearch.ItemFound
        AddHandler builder.navigatorSearch.OnMessage,
            AddressOf builder.coordinatorSearch.FireMessage
        AddHandler builder.contentSearch.OnMessage,
            AddressOf builder.statusBar.Message
    End Sub

    Public Sub BindFormSplash()
        AddHandler builder.navigatorFolders.OnProgress, progressUpdater
    End Sub

    Public Sub UnbindFormSplash()
        RemoveHandler builder.navigatorFolders.OnProgress, progressUpdater
    End Sub

End Class
```

**菜单与工具栏**



在许多桌面应用程序中，工具栏包含菜单命令的快捷方式，因此将菜单和工具栏的处理代码放在同一位置是合理的。`SystemBrowser`使用名为`FormMenuToolBar`的表单在设计时承载菜单和工具栏。该表单还包含菜单和工具栏的事件处理代码。在运行时，`Builder`会将菜单和工具栏移动到`FormMain`。清单 11-7 和清单 11-8 展示了`FormMenuToolBar`的 C#和 VB .NET 实现。

**清单 11-7.** *`FormMenuToolBar`的 C#实现*

```csharp
public class FormMenuToolBar : System.Windows.Forms.Form
{
    public FormMenuToolBar()
    {
        // Required for Windows Form Designer support
        InitializeComponent();
    }

    public void SelectFolders()
    {
        toolBarButtonFolders.Pushed = true;
        toolBarButtonSearch.Pushed = false;
        menuItemViewFolders.Checked = true;
        menuItemViewSearch.Checked = false;
        FireViewFolders();
    }

    public void SelectSearch()
    {
        toolBarButtonFolders.Pushed = false;
        toolBarButtonSearch.Pushed = true;
        menuItemViewFolders.Checked = false;
        menuItemViewSearch.Checked = true;
        FireViewSearch();
    }

    public void ShowAddress(string theAddress)
    {
        if (theAddress == null) theAddress = string.Empty;
        textBoxAddress.Text = theAddress;
        textBoxAddress.SelectionStart = textBoxAddress.Text.Length;
    }

    protected override void Dispose( bool disposing )
    {
        //...
    }

    #region Windows Form Designer generated code
    // ...
    #endregion

    #region Event Handlers
    private void menuItemFileExit_Click(object sender, System.EventArgs e)
    {
        Application.Exit();
    }

    private void menuItemViewFolders_Click(object sender, System.EventArgs e)
    {
        SelectFolders();
    }

    private void menuItemViewSearch_Click(object sender, System.EventArgs e)
    {
        SelectSearch();
    }

    private void menuItemViewIcons_Click(object sender, System.EventArgs e)
    {
        menuItemViewIcons.Checked = true;
        menuItemViewDetails.Checked = false;
        FireViewIcons();
    }

    private void menuItemViewDetails_Click(object sender, System.EventArgs e)
    {
        menuItemViewIcons.Checked = false;
        menuItemViewDetails.Checked = true;
        FireViewDetails();
    }

    private void menuItemHelpAbout_Click(object sender, System.EventArgs e)
    {
        FormAbout formAbout = new FormAbout();
        formAbout.ShowDialog();
    }

    private void toolBar1_ButtonClick(object sender, ToolBarButtonClickEventArgs e)
    {
        if (e.Button == toolBarButtonUp)
        {
            SelectFolders();
            FireUpSelected();
        }
        else if (e.Button == toolBarButtonFolders)
        {
            SelectFolders();
        }
        else if (e.Button == toolBarButtonSearch)
        {
            SelectSearch();
        }
    }

    private void buttonGo_Click(object sender, System.EventArgs e)
    {
        FireAddressChanged(textBoxAddress.Text);
    }

    private void textBoxAddress_KeyPress(object sender, KeyPressEventArgs e)
    {
        if (e.KeyChar == '\r')
        {
            e.Handled = true; // to prevent Windows from beeping
            FireAddressChanged(textBoxAddress.Text);
        }
    }
    #endregion

    #region Events
    public delegate void UniversalHandler();
    public event UniversalHandler OnViewFolders;
    void FireViewFolders()
    {
        if (OnViewFolders != null)
            OnViewFolders();
    }

    public event UniversalHandler OnViewSearch;
    void FireViewSearch()
    {
        if (OnViewSearch != null)
            OnViewSearch();
    }

    public event UniversalHandler OnViewIcons;
    void FireViewIcons()
    {
        if (OnViewIcons != null)
            OnViewIcons();
    }

    public event UniversalHandler OnViewDetails;
    void FireViewDetails()
    {
        if (OnViewDetails != null)
            OnViewDetails();
    }

    public event UniversalHandler OnUpSelected;
    void FireUpSelected()
    {
        if (OnUpSelected != null)
            OnUpSelected();
    }

    public delegate void AddressChangedHandler(string theNewAddress);
    public event AddressChangedHandler OnAddressChanged;
    void FireAddressChanged(string theNewAddress)
    {
        if (OnAddressChanged != null)
            OnAddressChanged(theNewAddress);
    }
    #endregion
}
```



### **清单 11-8.** `FormMenuToolBar` 的 VB .NET 实现

```vbnet
Public Class FormMenuToolBar

    Inherits System.Windows.Forms.Form

    Public Sub SelectFolders()
        toolBarButtonFolders.Pushed = True
        toolBarButtonSearch.Pushed = False
        menuItemViewFolders.Checked = True
        menuItemViewSearch.Checked = False
        FireViewFolders()
    End Sub

    Public Sub SelectSearch()
        toolBarButtonFolders.Pushed = False
        toolBarButtonSearch.Pushed = True
        menuItemViewFolders.Checked = False
        menuItemViewSearch.Checked = True
        FireViewSearch()
    End Sub

    Public Sub ShowAddress(ByVal theAddress As String)
        If theAddress Is Nothing Then theAddress = String.Empty
        textBoxAddress.Text = theAddress
        textBoxAddress.SelectionStart = textBoxAddress.Text.Length
    End Sub

#Region " Windows Form Designer generated code "

    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()
        'Add any initialization after the InitializeComponent() call
    End Sub

    'other initialization…

#End Region

#Region "Event Handlers"

    Private Sub menuItemFileExit_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles menuItemFileExit.Click
        Application.Exit()
    End Sub

    Private Sub menuItemViewFolders_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles menuItemViewFolders.Click
        SelectFolders()
    End Sub

    Private Sub menuItemViewSearch_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles menuItemViewSearch.Click
        SelectSearch()
    End Sub

    Private Sub menuItemViewIcons_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles menuItemViewIcons.Click
        menuItemViewIcons.Checked = True
        menuItemViewDetails.Checked = False
        FireViewIcons()
    End Sub

    Private Sub menuItemViewDetails_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles menuItemViewDetails.Click
        menuItemViewIcons.Checked = False
        menuItemViewDetails.Checked = True
        FireViewDetails()
    End Sub

    Private Sub menuItemHelpAbout_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles menuItemHelpAbout.Click
        Dim formAbout As New FormAbout
        formAbout.ShowDialog()
    End Sub

    Private Sub toolBar_ButtonClick(ByVal sender As Object,
                                    ByVal e As System.Windows.Forms.ToolBarButtonClickEventArgs) Handles toolBar.ButtonClick
        If e.Button Is toolBarButtonUp Then
            SelectFolders()
            FireUpSelected()
        ElseIf e.Button Is toolBarButtonFolders Then
            SelectFolders()
        ElseIf e.Button Is toolBarButtonSearch Then
            SelectSearch()
        End If
    End Sub

    Private Sub buttonGo_Click(ByVal sender As System.Object,
                               ByVal e As System.EventArgs) Handles buttonGo.Click
        FireAddressChanged(textBoxAddress.Text)
    End Sub

    Private Sub textBoxAddress_KeyPress(ByVal sender As Object,
                                        ByVal e As System.Windows.Forms.KeyPressEventArgs) Handles textBoxAddress.KeyPress
        If e.KeyChar = vbCr Then
            e.Handled = True ' to prevent Windows from beeping
            FireAddressChanged(textBoxAddress.Text)
        End If
    End Sub

#End Region

#Region "Events"

    Public Event OnViewFolders()
    Sub FireViewFolders()
        RaiseEvent OnViewFolders()
    End Sub

    Public Event OnViewSearch()
    Sub FireViewSearch()
        RaiseEvent OnViewSearch()
    End Sub

    Public Event OnViewIcons()
    Sub FireViewIcons()
        RaiseEvent OnViewIcons()
    End Sub

    Public Event OnViewDetails()
    Sub FireViewDetails()
        RaiseEvent OnViewDetails()
    End Sub

    Public Event OnUpSelected()
    Sub FireUpSelected()
        RaiseEvent OnUpSelected()
    End Sub

    Public Event OnAddressChanged(ByVal theNewAddress As String)
    Sub FireAddressChanged(ByVal theNewAddress As String)
        RaiseEvent OnAddressChanged(theNewAddress)
    End Sub

#End Region

End Class
```

### 持久化用户设置



用户设置用于追踪用户所做的选择和偏好。`SystemBrowser` 只有一个设置项，但它仍然有助于展示用户设置管理的基础架构。`UserSettings` 类包含两个方法：`Load` 和 `Save`，这两个方法负责将数据读写到持久化存储中，在本示例中，该存储只是一个 XML 文件。`UserSettings` 将每个设置项都公开为类型化字段，因此系统的其余部分无需了解持久化数据的 XML 格式。虽然你可以将 `UserSettings` 视为基础架构的一部分（就像 `Builder` 和 `Binder` 一样），但也可以将其视为一个工作者：它的任务是持久化所选设置，并使这些设置可供系统的其余部分使用。

`清单 11-9` 和 `清单 11-10` 展示了 `UserSettings` 的 C# 和 VB .NET 实现。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 11 章 ■ 案例研究 1：系统浏览器

**473**

**清单 11-9.** *UserSettings 的 C# 实现*

```
public class UserSettings
{
    private string persistentFilePath;
    private bool showFoldersNavigator; // ShowFolders if true, ShowSearch if false
    public bool ShowFoldersNavigator
    {
        get {return showFoldersNavigator;}
        set {showFoldersNavigator = value;}
    }
    public void ShowFolders()
    {
        ShowFoldersNavigator = true;
    }
    public void ShowSearch()
    {
        ShowFoldersNavigator = false;
    }
    public UserSettings()
    {
        persistentFilePath = string.Format(@"{0}\settings.xml", Application.StartupPath);
        // set default values for all settings (we only have one!)
        ShowFoldersNavigator = true;
    }
    public void Save()
    {
        try
        {
            StreamWriter writer = new StreamWriter(persistentFilePath);
            writer.WriteLine("<?xml version='1.0' encoding='UTF 8'?>");
            writer.WriteLine("<settings>");
            writer.WriteLine(string.Format("<ShowFolders>{0}</ShowFolders>", showFoldersNavigator));
            writer.WriteLine("</settings>");
            writer.Close();
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.ToString(), "Couldn't save settings");
        }
    }
    public void Load()
    {
        try
        {
            if (!File.Exists(persistentFilePath)) return;
            XmlDocument xmlDoc = new XmlDocument();
            xmlDoc.Load(persistentFilePath);
            XmlNode node = xmlDoc.SelectSingleNode("//ShowFolders");
            if (node == null) return;
            showFoldersNavigator = Boolean.Parse(node.InnerText.ToString());
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.ToString(), "Couldn't load settings");
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**474**

## 第 11 章 ■ 案例研究 1：系统浏览器

**清单 11-10.** *UserSettings 的 VB .NET 实现*

```
Public Class UserSettings
    Private persistentFilePath As String
    ' ShowFolders if true, ShowSearch if false
    Private showFoldersNavigator As Boolean
    Public Property ShowFoldersNavigator() As Boolean
        Get
            Return showFoldersNavigator
        End Get
        Set(ByVal Value As Boolean)
            showFoldersNavigator = Value
        End Set
    End Property
    Public Sub ShowFolders()
        ShowFoldersNavigator = True
    End Sub
    Public Sub ShowSearch()
        ShowFoldersNavigator = False
    End Sub
    Public Sub New()
        persistentFilePath = String.Format("{0}\settings.xml", Application.StartupPath)
        ' set default values for all settings (we only have one!)
        ShowFoldersNavigator = True
    End Sub
    Public Sub Save()
        Try
            Dim writer As New StreamWriter( persistentFilePath)
            writer.WriteLine("<?xml version='1.0' encoding='UTF 8'?>")
            writer.WriteLine("<settings>")
            writer.WriteLine(String.Format("<ShowFolders>{0}</ShowFolders>", ShowFoldersNavigator))
            writer.WriteLine("</settings>")
            writer.Close()
        Catch ex As Exception
            MessageBox.Show(ex.ToString(), "Couldn't save settings")
        End Try
    End Sub
    Public Sub Load()
        Try
            If Not File.Exists( persistentFilePath) Then Return
            Dim xmlDoc As New XmlDocument
            xmlDoc.Load( persistentFilePath)
            Dim node As XmlNode = xmlDoc.SelectSingleNode("//ShowFolders")
            If node Is Nothing Then Return
            ShowFoldersNavigator = Boolean.Parse(node.InnerText.ToString())
        Catch ex As Exception
            MessageBox.Show(ex.ToString(), "Couldn't load settings")
        End Try
    End Sub
End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**475**

## 第 11 章 ■ 案例研究 1：系统浏览器

**文件夹导航器**



## 文件夹导航器

`Folders` 导航器是一个 UI 控件，用于显示本地 `C:` 硬盘的文件夹（目录）。

该导航器在名为 `NavigatorFolders` 的类中实现，并公开了两个方法：`Populate` 和 `SelectFolder`。前者显示 `C:` 盘上的顶级目录，并在启动时调用。后者用子文件夹填充选定的文件夹。

当显示一个文件夹时，系统必须已经知道它是否有子文件夹，因此 `Populate` 方法会搜索根级文件夹及其直接子文件夹。为什么？因为包含子文件夹的文件夹必须显示一个“+”号，用户可以点击该符号查看子文件夹。`CoordinatorStartup` 调用 `Populate` 方法，该方法使用一种带有推送反馈的透明交互，如图 11-13 中的序列图所示。

```
CoordinatorStartup          NavigatorFolders          FormSplash
      |                           |                       |
      |        Run()              |                       |
      |-------------------------->|                       |
      |                           |     Populate()        |
      |                           |---------------------->|
      |                           |                       |
      |                           |   UpdateProgress()    |
      |                           |<----------------------|
      |                           |                       |
      |                           |   Updates Are Sent    |
      |                           |   While Populate      |
      |                           |   Is Running.         |
      |                           |                       |
```

**图 11-13.** *在启动时查找 `C:` 盘的根级文件夹*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**476**

第 11 章 ■ 案例研究 1：系统浏览器

反馈路径有点不寻常，因为它不是发送给 `Coordinator`，而是发送给另一个对象（启动画面）。如果反馈源自后台线程，或者需要在每次进度更新时管理多个对象，则反馈需要发送给 `Coordinator`。如果反馈源自后台线程，则 `Coordinator` 负责在将反馈转发给系统其余部分之前切换到 UI 线程。由于 `SystemBrowser` 在 UI 线程上运行 `Populate` 方法，并且除了启动画面之外没有其他对象参与进度更新处理，因此反馈可以直接发送到启动画面。

当启动过程完成时，`SystemBrowser` 启动并显示已填充的 `Folders` 导航器。清单 11-11 和清单 11-12 展示了 `NavigatorFolders` 的 C# 和 VB .NET 实现。

**清单 11-11.** *`NavigatorFolders` 的 C# 实现*

```csharp
public class NavigatorFolders : System.Windows.Forms.UserControl
{
    string folderSelected;

    // ImageList indexes
    const int ImageFolder = 0;
    const int ImageFolderOpened = 1;
    const int ImageHardDrive = 2;

    public NavigatorFolders()
    {
        // This call is required by the Windows.Forms Form Designer.
        InitializeComponent();
    }

    public void Populate(string theFolder)
    {
        Cursor = Cursors.WaitCursor;
        treeViewFolders.BeginUpdate();
        treeViewFolders.Nodes.Clear();

        int percentComplete = 0;

        // strip off trailing backslash
        string name = theFolder;
        if (name.EndsWith(@"\"))
            name = name.Substring(0, name.Length - 1);

        TreeNode rootNode = new TreeNode(name, ImageHardDrive, ImageHardDrive);
        rootNode.Tag = theFolder; // save the directory's full path
        treeViewFolders.Nodes.Add(rootNode);

        int i = 0;
        string[] directories = Directory.GetDirectories(theFolder);
        int totalFiles = directories.Length;

        foreach (string directory in directories)
        {
            AddNode(rootNode.Nodes, directory);
            percentComplete = (i * 100) / totalFiles;
            FireProgress(percentComplete);
            i++;
        }

        treeViewFolders.EndUpdate();
        rootNode.Expand();
        FireProgress(100);
        Cursor = Cursors.Default;
    }

    public void SelectFolder(string thePath)
    {
        if (thePath == null) return;
        if (treeViewFolders.Nodes.Count == 0) return;

        if (thePath.EndsWith("\\"))
        {
            // root folder
            treeViewFolders.SelectedNode = treeViewFolders.Nodes[0];
            return;
        }

        string[] directories = thePath.Split(new char[] {'\\'});
        TreeNode node = treeViewFolders.Nodes[0];

        foreach (string directory in directories)
        {
            node = FindNodeFor(node, directory);
            if (node == null) return;
        }

        AddChildren(node);
        treeViewFolders.SelectedNode = node;
    }

    public void SelectParentFolder()
    {
        TreeNode currentNode = treeViewFolders.SelectedNode;
        if (currentNode == null) return;

        string currentDirectory = currentNode.Tag as string;
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 11 章 ■ 案例研究 1：系统浏览器

**477**



```csharp
DirectoryInfo parentDirectory = Directory.GetParent(currentDirectory); if (parentDirectory == null) return;

SelectFolder(parentDirectory.FullName);

}

#region 组件设计器生成的代码

// …

#endregion

void AddNode(TreeNodeCollection theParentCollection, string theDirectory)

{

string name = Path.GetFileName(theDirectory);

TreeNode node = new TreeNode(name, ImageFolder, ImageFolderOpened); node.Tag = theDirectory; // 保存目录的完整路径

theParentCollection.Add(node);

string[] subdirectories = null;

try

{

subdirectories = Directory.GetDirectories(theDirectory);

}

catch

{

return; // 忽略受限目录

}

if (subdirectories == null) return;

if (subdirectories.Length == 0) return;

// 如果目录有子目录，则仅添加 1 个子目录，以便

// 在节点旁显示一个 '+' 符号

name = Path.GetFileName(subdirectories[0]);

TreeNode subNode = new TreeNode(name, ImageFolder, ImageFolder); subNode.Tag = string.Format(@"{0}\{1}", theDirectory, name); node.Nodes.Add(subNode);

}

void AddChildren(TreeNode theNode)

{

treeViewFolders.BeginUpdate();

theNode.Nodes.Clear(); // 移除之前添加的单个子目录 string directory = theNode.Tag as string;

foreach (string subdirectory in Directory.GetDirectories(directory)) AddNode(theNode.Nodes, subdirectory);

treeViewFolders.EndUpdate();

}

void UpdateStatusBar()

{

FireMessage(folderSelected);

}

TreeNode FindNodeFor(TreeNode theStartingNode, string theDirectory)

{

if (theStartingNode.Text.ToLower() == theDirectory.ToLower()) return theStartingNode;

// 搜索直接子节点

foreach (TreeNode node in theStartingNode.Nodes)

if (node.Text.ToLower() == theDirectory.ToLower())

return node;

return null;

}

#region 事件处理程序

private void treeViewFolders BeforeExpand(object sender,

TreeViewCancelEventArgs e)

{

AddChildren(e.Node);

}

private void treeViewFolders AfterSelect(object sender, TreeViewEventArgs e)

{

if (e.Node == null) return;

folderSelected = e.Node.Tag as string;

FireFolderChanged(folderSelected);

UpdateStatusBar();

}

private void treeViewFolders Enter(object sender, System.EventArgs e)

{

UpdateStatusBar();

}

#endregion

#region 事件

public delegate void FolderChangedHandler(string theFolderPath); public event FolderChangedHandler OnFolderChanged;

void FireFolderChanged(string theFolderPath)

{

if (OnFolderChanged != null)

OnFolderChanged(theFolderPath);

}

public delegate void MessageHandler(string theMessage);

public event MessageHandler OnMessage;

void FireMessage(string theMessage)

{

if (OnMessage != null)

OnMessage(theMessage);

}

public delegate void ProgressHandler(int percentComplete);

public event ProgressHandler OnProgress;

void FireProgress(int percentComplete)

{

if (OnProgress != null)

OnProgress(percentComplete);

}

#endregion

}

**清单 11-12.** *NavigatorFolders 的 VB .NET 实现* Public Class NavigatorFolders

Inherits System.Windows.Forms.UserControl

Private folderSelected As String

' ImageList 索引

Const ImageFolder As Integer = 0

Const ImageFolderOpened As Integer = 1

Const ImageHardDrive As Integer = 2

Public Sub Populate(ByVal theFolder As String)

Cursor = Cursors.WaitCursor

treeViewFolders.BeginUpdate()

treeViewFolders.Nodes.Clear()

Dim percentComplete As Integer = 0

' 去除尾部反斜杠

Dim name As String = theFolder

If name.EndsWith("\") Then

name = name.Substring(0, name.Length 1)

End If

Dim rootNode As New TreeNode(name, ImageHardDrive, ImageHardDrive) rootNode.Tag = theFolder ' 保存目录的完整路径

treeViewFolders.Nodes.Add(rootNode)

Dim i As Integer = 0

Dim directories As String() = Directory.GetDirectories(theFolder) Dim totalFiles As Integer = directories.Length

For Each directory As String In directories
```


```vbnet
AddNode(rootNode.Nodes, directory)

percentComplete = CInt((i * 100) / totalFiles)

FireProgress(percentComplete)

i += 1

Next

treeViewFolders.EndUpdate()

rootNode.Expand()

FireProgress(100)

Cursor = Cursors.Default

End Sub

Public Sub SelectFolder(ByVal thePath As String)
    If thePath Is Nothing Then Return
    If treeViewFolders.Nodes.Count = 0 Then Return
    If thePath.EndsWith("\") Then
        ' 根文件夹
        treeViewFolders.SelectedNode = treeViewFolders.Nodes(0)
        Return
    End If

    Dim directories As String() = thePath.Split(New Char() {"\"c})
    Dim node As TreeNode = treeViewFolders.Nodes(0)

    For Each directory As String In directories
        node = FindNodeFor(node, directory)
        If node Is Nothing Then Return
    Next

    AddChildren(node)
    treeViewFolders.SelectedNode = node
End Sub

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 11 章 ■ 案例研究 1：系统浏览器

**481**

Public Sub SelectParentFolder()
    Dim currentNode As TreeNode = treeViewFolders.SelectedNode
    If currentNode Is Nothing Then Return
    Dim currentDirectory As String = CStr(currentNode.Tag)
    Dim parentDirectory As DirectoryInfo = Directory.GetParent(currentDirectory)
    If parentDirectory Is Nothing Then Return
    SelectFolder(parentDirectory.FullName)
End Sub

#Region " Windows 窗体设计器生成的代码 "

Public Sub New()
    MyBase.New()
    '此调用是 Windows 窗体设计器所必需的。
    InitializeComponent()
    '在 InitializeComponent() 调用之后添加任何初始化代码
End Sub

' 其他初始化代码 …

#End Region

Sub AddNode(ByVal theParentCollection As TreeNodeCollection, ByVal theDirectory As String)
    Dim name As String = Path.GetFileName(theDirectory)
    Dim node As New TreeNode(name, ImageFolder, ImageFolderOpened)
    node.Tag = theDirectory ' 保存目录的完整路径
    theParentCollection.Add(node)

    Dim subdirectories As String() = Nothing
    Try
        subdirectories = Directory.GetDirectories(theDirectory)
    Catch
        Return ' 忽略受限目录
    End Try

    If subdirectories Is Nothing Then Return
    If subdirectories.Length = 0 Then Return

    ' 如果目录有子目录，则仅添加 1 个子目录，以
    ' 使节点旁边显示一个“+”号
    name = Path.GetFileName(subdirectories(0))
    Dim subNode As New TreeNode(name, ImageFolder, ImageFolder)
    subNode.Tag = String.Format("{0}\{1}", theDirectory, name)
    node.Nodes.Add(subNode)
End Sub

[www.it-ebooks.info](http://www.it-ebooks.info/)

**482**

第 11 章 ■ 案例研究 1：系统浏览器

Sub AddChildren(ByVal theNode As TreeNode)
    treeViewFolders.BeginUpdate()
    theNode.Nodes.Clear() ' 移除之前添加的单个子目录
    Dim dir As String = CStr(theNode.Tag)
    For Each subdirectory As String In Directory.GetDirectories(dir)
        AddNode(theNode.Nodes, subdirectory)
        treeViewFolders.EndUpdate()
    Next
End Sub

Sub UpdateStatusBar()
    FireMessage(folderSelected)
End Sub

Function FindNodeFor(ByVal theStartingNode As TreeNode,
                     ByVal theDirectory As String) As TreeNode
    If theStartingNode.Text.ToLower() = theDirectory.ToLower() Then
        Return theStartingNode
    End If

    ' 搜索直接子节点
    For Each node As TreeNode In theStartingNode.Nodes
        If node.Text.ToLower() = theDirectory.ToLower() Then
            Return node
        Next
    Return Nothing
End Function

#Region "事件处理程序"

Private Sub treeViewFolders_BeforeExpand(ByVal sender As Object, ByVal e As System.Windows.Forms.TreeViewCancelEventArgs)
    Handles treeViewFolders.BeforeExpand
    AddChildren(e.Node)
End Sub

Private Sub treeViewFolders_AfterSelect(ByVal sender As Object, ByVal e As System.Windows.Forms.TreeViewEventArgs)
    Handles treeViewFolders.AfterSelect
    If e.Node Is Nothing Then Return
    folderSelected = CStr(e.Node.Tag)
    FireFolderChanged(folderSelected)
    UpdateStatusBar()
End Sub

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 11 章 ■ 案例研究 1：系统浏览器

**483**

Private Sub treeViewFolders_Enter(ByVal sender As Object,
                                  ByVal e As System.EventArgs)
    Handles treeViewFolders.Enter
    UpdateStatusBar()
End Sub

#End Region

#Region "事件"

Public Event OnFolderChanged(ByVal theFolderPath As String)

Sub FireFolderChanged(ByVal theFolderPath As String)
```


`RaiseEvent OnFolderChanged(theFolderPath)`

`End Sub`

`Public Event OnMessage(ByVal theMessage As String)`

`Sub FireMessage(ByVal theMessage As String)`

`RaiseEvent OnMessage(theMessage)`

`End Sub`

`Public Delegate Sub ProgressHandler(ByVal percentComplete As Integer) Public Event OnProgress As ProgressHandler`

`Sub FireProgress(ByVal percentComplete As Integer)`

`RaiseEvent OnProgress(percentComplete)`

`End Sub`

`#End Region`

`End Class`

**搜索导航器**

搜索导航器负责处理文件和文件夹的搜索，并通过名为 `NavigatorSearch` 的类实现。该导航器在功能上是一个工作器，必须在后台线程中运行搜索。工作器由一个协调器控制，该协调器处理所有线程细节，如图 11-14 的连接示意图所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**484**

第 11 章 ■ 案例研究 1：系统浏览器

**图 11-14.** *搜索系统的连接示意图*

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 11 章 ■ 案例研究 1：系统浏览器

**485**

如前所述，阴影区域中的信号在后台线程上运行。尽管搜索由 `NavigatorSearch` 内部的代码执行，但该类不包含任何线程逻辑。让我们看看后台线程管理的一些细节。当 `Binder` 将 `CoordinatorSearch.OnSearchStart` 连接到 `NavigatorSearch.Start` 时，`Binder` 使用清单 11-13 所示的代码，将线程的入口点传递给 `CoordinatorSearch`。

**清单 11-13.** *Binder 用于将线程入口点传递给 CoordinatorSearch 的代码* C#

```csharp
public class Binder
{
    public void Bind()
    {
        //..
        coordinatorSearch.OnSearchStart += new ThreadStart(navigatorSearch.Start);
    }
    //..
}
```

VB .NET

```vbnet
Public Class Binder
    Public Sub Bind()
        ' ...
        builder.coordinatorSearch.OnSearchStart = 
            AddressOf builder.navigatorSearch.Start 'a delegate, not an event
        ' ...
    End Sub
End Class
```

当用户在界面上点击“搜索”按钮时，`NavigatorSearch` 会请求 `CoordinatorSearch` 启动搜索，并触发一个 `SearchRequested` 事件，该事件连接到 `CoordinatorSearch.StartSearch`。

协调器会检查是否有先前的搜索正在进行。如果有，则中止该搜索。`FireSearchStart` 方法会检查 `OnSearchStart` 事件是否有可用的处理程序。如果有，协调器会创建一个后台线程并在其上运行搜索。清单 11-14 展示了 C# 和 VB .NET 的实现。

**清单 11-14.** *CoordinatorSearch 用于在后台线程上运行搜索的代码* C#

```csharp
public class CoordinatorSearch
{
    Thread searchThread;
    public void StartSearch(string theFolderPath)
    {
        if (searchThread != null)
            if (searchThread.IsAlive)
                searchThread.Abort();
        [www.it-ebooks.info](http://www.it-ebooks.info/)
        **486**
        第 11 章 ■ 案例研究 1：系统浏览器
        FireMessage("Searching...");
        FireSearchRequested();
        StartBackgroundSearch();
    }
    // a reference to the search entry point.
    // We call this method on a background thread
    public ThreadStart OnSearchStart;
    // start the search on a background thread
    void StartBackgroundSearch()
    {
        if (OnSearchStart == null) return;
        searchThread = new Thread(OnSearchStart);
        searchThread.Start();
    }
    //…
}
```

VB .NET

```vbnet
Public Class CoordinatorSearch
    Private searchThread As Thread
    Public Sub StartSearch(ByVal theFolderPath As String)
        If Not searchThread Is Nothing Then
            If searchThread.IsAlive Then
                searchThread.Abort()
            End If
        End If
        FireMessage("Searching...")
        FireSearchRequested()
        StartBackgroundSearch()
    End Sub
    ' a reference to the search entry point.
    ' We call this method on a background thread
    Public OnSearchStart As ThreadStart
    ' start the search on a background thread
    Sub StartBackgroundSearch()
        If OnSearchStart Is Nothing Then Return
        searchThread = New Thread(OnSearchStart)
        searchThread.Start()
    End Sub
    ' …
End Class
```

`Coordinator.OnSearchStart` 事件连接到 `NavigatorSearch.Start`，后者执行实际的搜索。清单 11-15 和清单 11-16 展示了 `NavigatorSearch` 的 C# 和 VB .NET 实现的摘要。



