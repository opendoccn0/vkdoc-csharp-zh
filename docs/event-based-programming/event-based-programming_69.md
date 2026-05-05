# 第 11 章 ■ 案例研究 1：系统浏览器

**493**

在代码清单中，加粗的行显示了线程切换发生的位置。在.NET Windows Forms 中，所有 UI 控件都派生自`System.Windows.Forms.Control`类，该类包含`Control.Invoke`方法。此方法需要一个委托作为参数。`uiControl`变量是对 UI 线程上创建的任何 UI 控件的引用。在`SystemBrowser`中，使用了`FormMain`，但你可以使用任何其他窗体或 UI 元素。切换到 UI 线程后，`Control.Invoke`会调用委托所引用的方法。为其他组件平台（如 JavaBeans 或 Delphi）开发的系统，有各自在用户界面线程上运行方法的方式。实现细节不同，但概念是相同的。

## 用例

`SystemBrowser`的其余细节最好通过用例来描述。我将使用带有编号信号的接线图为每个用例建模。请参见图 11-15 至图 11-23。

W2

**ContentFileList**

1. `FolderChanged`

`Populate`

W1

**FormMenuToolBar**

W4

2. `FolderChanged`

`ShowAddress`

**NavigatorFolders**

1,2 `FolderChanged`

W6

`OnFolderChanged`

**StatusBar**

3. `Message`

`OnMessage`

`Message`

显示文件夹路径。

**图 11-15.** *用例：用户更改在文件夹导航器中选择的文件夹。*

W2

W4

**ContentFileList**

**NavigatorFolders**

`FolderDoubleClicked`

`OnFolderDoubleClicked`

`SelectFolder`

如果所选文件夹发生更改

此处将发送前一个用例中的信号。

**图 11-16.** *用例：用户在文件夹内容窗格中双击一个文件夹。*

[www.it-ebooks.info](http://www.it-ebooks.info/)

**494**

第 11 章 ■ 案例研究 1：系统浏览器

W2

W6

**ContentFileList**

**StatusBar**

`Message`

`OnMessage`

`Message`

显示所选文件的大小。

**图 11-17.** *用例：用户在文件夹内容窗格中单击一个文件。*

W2

W6

**ContentSearchResults**

**StatusBar**

`Message`

`OnMessage`

`Message`

显示所选文件的大小。

**图 11-18.** *用例：用户在搜索结果窗格中选择一个文件。*

W1

W2

**FormMenuToolBar**

**FormMain**

`ViewFolders`

`OnViewFolders`

`ShowFolders`

**图 11-19.** *用例：用户单击工具栏上的“文件夹”按钮。*

W1

W2

**FormMenuToolBar**

**FormMain**

`ViewSearch`

`OnViewSearch`

`ShowSearch`

**图 11-20.** *用例：用户单击工具栏上的“搜索”按钮。*

W1

W5

**FormMenuToolBar**

**NavigatorFolders**

`ParentSelected`

`OnUpSelected`

`SelectParentFolder`

**图 11-21.** *用例：用户单击工具栏上的“向上”按钮。*

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 11 章 ■ 案例研究 1：系统浏览器

**495**

W3

**ContentFileList**

W1

1. `ViewIcons`

`ShowIcons`

**FormMenuToolBar**

W4

1,2 `ViewIcons`

`OnViewIcons`

**ContentSearchResults**

2. `ViewIcons`

`ShowIcons`

**图 11-22.** *用例：用户选择“查看”* ➤ *“图标”菜单命令。*

W3

**ContentFileList**

W1

1. `ViewDetails`

`ShowDetails`

**FormMenuToolBar**

W4

1,2 `ViewDetails`

`OnViewDetails`

**ContentSearchResults**

2. `ViewDetails`

`ShowDetails`

**图 11-23.** *用例：用户选择“查看”* ➤ *“详细信息”菜单命令。*

## 测试系统

`SystemBrowser`的四个部分足够复杂，需要有自己的测试夹具：`NavigatorFolders`、`ContentFileList`、`NavigatorSearch`和`ContentSearchResults`。由于`ContentFileList`与`ContentSearchResults`非常相似，我将不展示后者的测试夹具。

尽管我是在展示了`SystemBrowser`的大部分实现之后才呈现测试夹具，但在*开发过程中*使用测试夹具非常重要。随着功能被添加到类或组件中，你很可能会想到可能需要测试的特殊情况，例如参数的边界条件、时序问题和线程问题。每当你认识到一个可能需要特殊处理的情况时，就应该扩展测试夹具来测试该情况。你应该并行开发测试夹具和要测试的类，这样当你将最终代码交付给源代码控制系统时，它包含了最终的测试夹具代码。

### NavigatorFolders 测试夹具

让我们从`NavigatorFolders`测试夹具开始。你需要测试对象的输入和输出。

输入是公共方法，输出是事件。`NavigatorFolders`有三个公共方法：`Populate`、`SelectFolder`和`SelectParentFolder`。该类还有三个事件：`OnFolderChanged`、`OnMessage`和`OnProgress`。我将创建一个简单的 Windows 应用程序作为测试夹具，该应用程序托管`NavigatorFolders`，调用其输入并处理其事件。图 11-24 显示了测试夹具的用户界面。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 12](img/index-499_1.png)

**496**

第 11 章 ■ 案例研究 1：系统浏览器

**图 11-24.** *NavigatorFolders 测试夹具 UI*

UI 的中心部分包含`NavigatorFolders`控件。图 11-25 中的接线图显示了测试夹具的主窗体如何连接到`NavigatorFolders`。

**NavigatorFolders**

**TestFixtureNavigatorFolders.FormMain**

Na

`Populate`

vi

`Populate`

ga

`SelectFolder`

to

`SelectFolder`

rFo

`SelectParentFolder`

lde

`SelectParentFolder`

rs

`FolderChanged`

`OnFolderChanged`

`ShowFolderPath`

`Message`

`OnMessage`

`ShowMessage`

`OnProgress`

`Progress`

`UpdateProgress`

**图 11-25.** *NavigatorFolders 测试夹具的接线图*

测试夹具的主窗体通过`NavigatorFolders`接口调用`NavigatorFolders`的输入，因此图中显示了静态绑定的引脚。`NavigatorFolders`触发的三个事件被连接到在屏幕上显示通知负载的方法。`FolderChanged`负载显示在`FormMain`的顶部。`Message`负载显示在底部。`Progress`负载是一个完成百分比值，显示在状态栏右侧的进度条中。清单 11-19 显示了 C#和 VB .NET 中测试夹具的主要代码。

**清单 11-19.** *测试夹具的主要代码*

C#

```csharp
public class FormMain : System.Windows.Forms.Form
{
    NavigatorFolders navigatorFolders;

    public FormMain()
    {
        InitializeComponent();
        navigatorFolders = new NavigatorFolders();
        panelFolders.Controls.Add(navigatorFolders);
        navigatorFolders.Dock = DockStyle.Fill;
        navigatorFolders.OnFolderChanged +=
            new SystemBrowser.NavigatorFolders.FolderChangedHandler(ShowFolderPath);
        navigatorFolders.OnMessage +=
            new SystemBrowser.NavigatorFolders.MessageHandler(ShowMessage);
        navigatorFolders.OnProgress +=
            new SystemBrowser.NavigatorFolders.ProgressHandler(UpdateProgress);
    }

    private void ShowFolderPath(string theFolderPath)
    {
        labelFolderPath.Text = theFolderPath;
    }

    private void ShowMessage(string theMessage)
    {
        labelMessages.Text = theMessage;
    }

    private void UpdateProgress(int thePercentComplete)
    {
        progressBar1.Value = thePercentComplete;
        progressBar1.Update();
    }

    private void textBoxFolderToSelect_KeyPress(object sender, KeyPressEventArgs e)
    {
        if (e.KeyChar != '\r') return;
        e.Handled = true; // 防止 TextBox 发出蜂鸣声
        navigatorFolders.SelectFolder(textBoxFolderToSelect.Text);
    }

    private void buttonPopulate_Click(object sender, System.EventArgs e)
    {
        navigatorFolders.Populate(@"C:\");
    }

    private void buttonSelectParentFolder_Click(object sender, System.EventArgs e)
    {
        navigatorFolders.SelectParentFolder();
    }
}
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

**498**

## 第 11 章 ■ 案例研究 1：系统浏览器

### VB .NET

```vb.net
Public Class FormMain

Inherits System.Windows.Forms.Form

Private navigatorFolders As NavigatorFolders

Private Sub ShowFolderPath(ByVal theFolderPath As String)

labelFolderPath.Text = theFolderPath

End Sub

Private Sub ShowMessage(ByVal theMessage As String)

labelMessages.Text = theMessage

End Sub

Private Sub UpdateProgress(ByVal thePercentComplete As Integer) progressBar1.Value = thePercentComplete

progressBar1.Update()

End Sub

Private Sub textBoxFolderToSelect KeyPress(ByVal sender As Object, ByVal e As System.Windows.Forms.KeyPressEventArgs)

Handles textBoxFolderToSelect.KeyPress

If e.KeyChar <> vbCr Then Return

e.Handled = True ' 防止文本框发出蜂鸣声

navigatorFolders.SelectFolder(textBoxFolderToSelect.Text)

End Sub

Private Sub buttonPopulate Click(ByVal sender As System.Object, ByVal e As System.EventArgs)

Handles buttonPopulate.Click

navigatorFolders.Populate("C:\")

End Sub

Private Sub buttonSelectParentFolder Click(ByVal sender As System.Object, ByVal e As System.EventArgs)

Handles buttonSelectParentFolder.Click

navigatorFolders.SelectParentFolder()

End Sub

Public Sub New()

MyBase.New()

'Windows 窗体设计器需要此调用。

InitializeComponent()

navigatorFolders = New NavigatorFolders

panelFolders.Controls.Add( navigatorFolders)

navigatorFolders.Dock = DockStyle.Fill

AddHandler navigatorFolders.OnFolderChanged, AddressOf ShowFolderPath AddHandler navigatorFolders.OnMessage, AddressOf ShowMessage AddHandler navigatorFolders.OnProgress, AddressOf UpdateProgress End Sub

End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 13](img/index-502_1.png)

## 第 11 章 ■ 案例研究 1：系统浏览器

**499**

### ContentFileList 测试夹具

`ContentFileList` 将文件夹的内容显示为文件夹和文件的列表。图 11-26 展示了该测试夹具的用户界面。

**图 11-26.** *ContentFileList 测试夹具的用户界面* `ContentFileList` 有四个输入和两个输出。输入是公共方法 `Populate`、`Add`、`ShowIcons` 和 `ShowDetails`。输出是事件 `OnFolderDoubleClicked` 和 `OnMessage`。

测试夹具上的两个按钮分别连接到 `ContentFileList.Populate` 和 `ContentFileList.Add`。

当用户双击一个文件夹时，会触发 `OnFolderDoubleClicked` 事件并由测试夹具处理。被双击的文件夹名称显示在窗体的中间位置。测试夹具还处理 `OnMessage` 事件。其负载是一条消息，显示在窗体的底部。图 11-27 展示了测试夹具的接线图。

**ContentFileList**

**TestFixtureContentFileList.FormMain**

`ContentFileList`

`Populate`

`Add`

`ShowIcons`

`ShowDetails`

`FolderDoubleClicked`

`OnFolderDoubleClicked`

`ShowFolderPath`

`Message`

`OnMessage`

`ShowMessage`

**图 11-27.** *ContentFileList 测试夹具的接线图* 清单 11-20 展示了该测试夹具在 C# 和 VB .NET 中的关键代码。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**500**

## 第 11 章 ■ 案例研究 1：系统浏览器

**清单 11-20.** *测试夹具的关键代码* ### C#

```csharp
public class FormMain : System.Windows.Forms.Form

{

ContentFileList contentFileList;

public FormMain()

{

InitializeComponent();

contentFileList = new ContentFileList();

contentFileList.OnFolderDoubleClicked +=

new ContentFileList.FolderDoubleClickedHandler(ShowFolderPath); contentFileList.OnMessage +=

new ContentFileList.MessageHandler(ShowMessage);

panelContent.Controls.Add(contentFileList);

contentFileList.Dock = DockStyle.Fill;

contentFileList.Populate(textBoxFolder.Text);

}

void ShowFolderPath(string thePath)

{

labelFolderDoubleClicked.Text = thePath;

}

private void ShowMessage(string theMessage)

{

labelMessages.Text = theMessage;

}

private void textBoxFolder KeyPress(object sender,

System.Windows.Forms.KeyPressEventArgs e)

{

if (e.KeyChar == '\r') // 回车键

{

contentFileList.Populate(textBoxFolder.Text);

e.Handled = true; // 防止文本框发出蜂鸣声

}

}

private void buttonPopulate Click(object sender, System.EventArgs e)

{

contentFileList.Populate(textBoxFolder.Text);

}

private void buttonAdd Click(object sender, System.EventArgs e)

{

contentFileList.Add(textBoxFileToAdd.Text);

}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 11 章 ■ 案例研究 1：系统浏览器

**501**

```csharp
private void radioButtonShowIcons CheckedChanged(object sender, System.EventArgs e)

{

SetMode();

}

private void radioButtonShowDetails CheckedChanged(object sender, System.EventArgs e)

{

SetMode();

}

void SetMode()

{

if (radioButtonShowIcons.Checked)

contentFileList.ShowIcons();

else

contentFileList.ShowDetails();

}

}
```

### VB .NET

```vb.net
Public Class FormMain

Inherits System.Windows.Forms.Form

Private contentFileList As ContentFileList

Public Sub New()

MyBase.New()

contentFileList = New ContentFileList

'Windows 窗体设计器需要此调用。

InitializeComponent()

AddHandler contentFileList.OnFolderDoubleClicked, AddressOf ShowFolderPath AddHandler contentFileList.OnMessage, AddressOf ShowMessage panelContent.Controls.Add( contentFileList)

contentFileList.Dock = DockStyle.Fill

End Sub

Sub ShowFolderPath(ByVal thePath As String)

labelFolderDoubleClicked.Text = thePath

End Sub

Private Sub ShowMessage(ByVal theMessage As String)

labelMessages.Text = theMessage

End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**502**

## 第 11 章 ■ 案例研究 1：系统浏览器

```vb.net
Private Sub textBoxFolder KeyPress(ByVal sender As Object,

ByVal e As System.Windows.Forms.KeyPressEventArgs)

Handles textBoxFolder.KeyPress

If e.KeyChar = vbCr Then ' 回车键

contentFileList.Populate(textBoxFolder.Text)

e.Handled = True ' 防止文本框发出蜂鸣声

End If

End Sub

Private Sub buttonPopulate Click(ByVal sender As System.Object, ByVal e As System.EventArgs)

Handles buttonPopulate.Click

contentFileList.Populate(textBoxFolder.Text)

End Sub

Private Sub buttonAdd Click(ByVal sender As System.Object,

ByVal e As System.EventArgs)

Handles buttonAdd.Click

contentFileList.Add(textBoxFileToAdd.Text)

End Sub

Private Sub radioButtonShowIcons CheckedChanged(ByVal sender As System.Object, ByVal e As System.EventArgs)

Handles radioButtonShowIcons.CheckedChanged

SetMode()

End Sub

Private Sub radioButtonShowDetails CheckedChanged(ByVal sender As System.Object, ByVal e As System.EventArgs)

Handles radioButtonShowDetails.CheckedChanged

SetMode()

End Sub

Sub SetMode()

If radioButtonShowIcons.Checked Then

contentFileList.ShowIcons()

Else

contentFileList.ShowDetails()

End If

End Sub

End Class
```

### NavigatorSearch 测试夹具

`NavigatorSearch` 测试夹具是最复杂的一个，因此我将其放在最后介绍。

由于搜索功能分布在两个类（`NavigatorSearch` 和 `CoordinatorSearch`）中，该测试夹具将这两个类放在一起测试。图 11-28 展示了该测试夹具的用户界面。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 14](img/index-506_1.png)

## 第 11 章 ■ 案例研究 1：系统浏览器

**503**

**图 11-28.** *运行搜索后的 NavigatorSearch 测试夹具用户界面* 图 11-29 展示了该测试夹具的接线图。

**NavigatorSearch**

**CoordinatorSearch**

**TestFixtureNavigatorSearch.**

**FormMain**

`SearchRequested`

`SearchRequested`

`OnSearchRequested`

`StartSearch`

`OnSearchRequested`

`ClearList`

`ItemFound`

`ItemFound`

`OnItemFound`

`ItemFound`

`OnItemFound`

`AddToList`

`Message`

`Message`

`OnMessage`

`FireMessage`

`OnMessage`

`ShowMessage`

`SearchStart`

`Start`

`OnSearchStart`



**图 11-29.** *`NavigatorSearch` 测试夹具的接线图* 当用户点击搜索按钮时，`NavigatorSearch` 会触发一个 `OnSearchRequested` 事件，该事件由 `CoordinatorSearch.StartSearch` 处理。后者方法会创建一个后台线程并触发一个连接到 `NavigatorSearch.Start` 的 `OnSearchStart` 事件。`FormMain` 处理三个 `CoordinatorSearch` 事件：`OnSearchRequested`、`OnItemFound` 和 `OnMessage`。第一个事件会清除窗体顶部的列表框。第二个事件会向列表框添加一个条目。第三个事件会向窗体底部的标签添加一条消息。清单 11-21 展示了该测试夹具在 C# 和 VB .NET 中的关键代码。

**清单 11-21.** *`NavigatorSearch` 的关键测试夹具代码* C#

```csharp
public class FormMain : System.Windows.Forms.Form
{
    CoordinatorSearch coordinatorSearch;
    NavigatorSearch navigatorSearch;

    public FormMain()
    {
        InitializeComponent();
        navigatorSearch = new NavigatorSearch();
        coordinatorSearch = new CoordinatorSearch(navigatorSearch);
        coordinatorSearch.OnSearchRequested +=
            new CoordinatorSearch.SearchRequestedHandler(ClearList);
        coordinatorSearch.OnSearchStart += new ThreadStart(navigatorSearch.Start);
        coordinatorSearch.OnItemFound +=
            new CoordinatorSearch.ItemFoundHandler(AddToList);
        coordinatorSearch.OnMessage +=
            new CoordinatorSearch.MessageHandler(ShowMessage);
        navigatorSearch.OnSearchRequested +=
            new NavigatorSearch.SearchRequestedHandler(coordinatorSearch.StartSearch);
        navigatorSearch.OnItemFound +=
            new NavigatorSearch.ItemFoundHandler(coordinatorSearch.ItemFound);
        navigatorSearch.OnMessage +=
            new NavigatorSearch.MessageHandler(coordinatorSearch.FireMessage);
        panelSearch.Controls.Add(navigatorSearch);
        navigatorSearch.Dock = DockStyle.Fill;
    }

    private void ShowItemFound(string thePath, int theCurrentCount)
    {
        listBoxItemsFound.Items.Add(thePath);
    }

    private void ShowMessage(string theMessage)
    {
        labelMessages.Text = theMessage;
    }

    private void ClearList()
    {
        listBoxItemsFound.Items.Clear();
    }

    private void AddToList(string theText, int theCount)
    {
        listBoxItemsFound.Items.Add(theText);
    }
}
```

VB .NET

```vbnet
Public Class FormMain
    Inherits System.Windows.Forms.Form

    Private coordinatorSearch As CoordinatorSearch
    Private navigatorSearch As NavigatorSearch

    Private Sub ShowItemFound(ByVal thePath As String,
                              ByVal theCurrentCount As Integer)
        listBoxItemsFound.Items.Add(thePath)
    End Sub

    Private Sub ShowMessage(ByVal theMessage As String)
        labelMessages.Text = theMessage
    End Sub

    Private Sub ClearList()
        listBoxItemsFound.Items.Clear()
    End Sub

    Private Sub AddToList(ByVal theText As String, ByVal theCount As Integer)
        listBoxItemsFound.Items.Add(theText)
    End Sub

    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()
        navigatorSearch = New NavigatorSearch
        coordinatorSearch = New CoordinatorSearch(Me)
        AddHandler coordinatorSearch.OnSearchRequested,
            AddressOf ClearList
        coordinatorSearch.OnSearchStart =
            AddressOf navigatorSearch.Start
        AddHandler coordinatorSearch.OnItemFound,
            AddressOf AddToList
        AddHandler coordinatorSearch.OnMessage,
            AddressOf ShowMessage
        AddHandler navigatorSearch.OnSearchRequested,
            AddressOf coordinatorSearch.StartSearch
        AddHandler navigatorSearch.OnItemFound,
            AddressOf coordinatorSearch.ItemFound
        AddHandler navigatorSearch.OnMessage,
            AddressOf coordinatorSearch.FireMessage
        panelSearch.Controls.Add(navigatorSearch)
        navigatorSearch.Dock = DockStyle.Fill
    End Sub
End Class
```

**总结**

在测试 UI 控件时，自动化单元测试通常并不实用。为什么？因为要验证 UI 控件是否正常工作，通常需要查看屏幕并判断其显示是否正确。查看屏幕通常不仅仅意味着检查各个字段是否包含正确的数据。控件之间往往存在交互、焦点问题或绘制瑕疵，这些问题人类比无脑的单元测试程序更容易察觉。别误会我的意思：对于*没有*用户界面的代码，使用 NUnit 和 JUnit 这类系统进行自动化单元测试绝对是值得推荐的。

你可以从 Apress 网站（www.apress.com）的源代码区域下载 SystemBrowser 的完整源代码。

## 第 12 章 案例研究 2：一个流水线式 HTTP 服务

在本案例研究中，我将描述一个支持流水线式 HTTP 操作的组件。本研究的目的是展示如何使用基于事件的方法来实现高性能、多线程且没有用户界面的组件。在查看细节之前，有必要先简短地介绍一下 HTTP。

什么是 HTTP？如果你没听说过它，那么你要么是刚从长达 15 年的昏迷中醒来，要么是长期处于单独监禁状态。在这两种情况下，本章以及本书的其余部分对你来说可能都太难了。回到这个问题，简短的回答是：HTTP 是目前互联网上使用的主要应用层协议。互联网流量中绝大部分都来自 HTTP。蒂姆·伯纳斯-李于 1996 年向互联网工程任务组（IETF）提交了 RFC 19451。该 RFC 定义了 HTTP 1.0，这是一种用于客户端-服务器交互的简单文本协议。1.0 版源自 0.9 版，后者自 1990 年起就已投入使用。HTTP 是构建在 TCP/IP 之上的应用层协议；它支持无状态的客户端-服务器交互模型。在标准的 HTTP 交互模型中，客户端发起与服务器的交互。服务器始终是被动的，旨在响应客户端请求。HTTP 服务器有一个监听服务，用于等待传入的请求。当客户端需要从服务器获取信息时，客户端必须与服务器建立套接字连接。一旦连接建立，客户端向服务器发送请求，并在假设没有发生错误的情况下，以响应的形式获取信息。

大多数 HTTP 流量与 HTML 文档相关，而大多数与 HTML 相关的客户端应用程序是 Web 浏览器。在 1.1 版之前的 HTTP 版本中，客户端在连接到主机后只能发出一个请求。在返回响应后，主机会关闭连接。每次请求都打开和关闭主机连接是一种简单的技术，但对于复杂的 HTML 文档来说效果不佳。为什么？因为当一个符合 HTTP 1.0 标准的 Web 浏览器被要求检索一个 HTML 文档时，它首先下载该文档的 HTML 文本，然后扫描 HTML 代码并编译文档中嵌入的所有图像的列表。对于每个图像，浏览器都会与托管该图像的服务器建立一个新的套接字连接，下载图像，然后关闭连接。这种连接-断开开销很快成为网络流量的瓶颈，因为建立 TCP 套接字连接需要三次握手，这在网络使用方面相当昂贵。它也非常慢，在正常的互联网流量条件下需要超过 200 毫秒。当 HTML 文档中嵌入的图像与文档位于同一台服务器上时，为获取每个图像而关闭并重新打开连接是非常浪费的。



