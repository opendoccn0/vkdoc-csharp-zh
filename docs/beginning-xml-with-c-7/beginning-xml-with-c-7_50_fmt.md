# Visual Studio 设计器中的 MainWindow.xaml

你可以尝试使用设计器来熟悉一下操作，并尝试设计一个如前文所示的应用程序用户界面。这里我们不会深入探讨 UI 设计过程的细节。负责用户界面的 XAML 标记如代码清单 12-1 所示（为节省篇幅，清单中省略了部分标记）。

```
....
.... ....

代码清单 12-1.
负责用户界面的 XAML 标记
```

虽然我们不会从 WPF 的角度去理解这些标记，但让我们快速从 XML 的角度审视一下。

该标记包含一个 `Window` 根元素，表明它是一个窗口。其中包含 WPF 应用程序使用的一些命名空间。有两个命名空间值得了解，因为你会在每个 WPF XAML 文档中看到它们：

- `http://schemas.microsoft.com/winfx/2006/xaml/presentation` 是主要的 WPF 命名空间。它包含所有 WPF 类，包括用户界面上使用的控件。如你所见，它是整个 XAML 文档的默认命名空间。
- `http://schemas.microsoft.com/winfx/2006/xaml` 是 XAML 命名空间。它的命名空间前缀为 `x`。它包含所有应用程序所需的各种 XAML 功能。

`x:Class` 属性指定一个名为 `MainWindow` 的 C# 类将包含事件处理程序等代码。`MainWindow` 类继承自 `Window` 类（由 `<Window>` 元素指示）。这个类通常被称为代码隐藏类。

`<Grid>` 部分充当窗口中 WPF 控件容器的布局方案。内部包含诸如 `<ComboBox>`、`<Label>`、`<TextBox>` 和 `<Button>` 等标记元素，它们分别代表相应的用户界面元素。每个元素都有自己的一组属性（例如 `Content`、`Text`、`HorizontalAlignment`、`VerticalAlignment` 和 `Margin`）。

这些元素实际上映射到 WPF 框架定义的某些类，通常被称为后备类型。例如，`<Button>` 元素映射到 `System.Windows.Controls.Button` 类。`<Button>` 元素的 `Margin` 和 `FontSize` 属性分别对应 `Button` 类的 `Margin` 和 `FontSize` 属性。

到目前为止一切顺利。现在，让我们看看如何向按钮添加事件处理程序。双击任意一个 `Button` 控件，打开 `MainWindow` 类（`MainWindow.xaml.cs` 文件）以及该按钮的 `Click` 事件处理程序。`button1`（添加）的 `Click` 事件处理程序如代码清单 12-2 所示。

```
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }
    private void button1_Click(object sender, RoutedEventArgs e)
    {
        //your code here
    }
}
代码清单 12-2.
按钮控件的 Click 事件处理程序
```

`button1_Click()` 方法代表按钮的 `Click` 事件处理程序。生成这个空的事件处理程序后，再次查看 XAML 标记。

如你所见，`Click` 属性已被添加到 `<Button>` 元素中，该属性指向 `Click` 事件处理程序。

如前所述，我们不会讨论使此应用程序正常工作的代码，因为它与你之前在第 2 章开发的示例非常相似。你可以从本书的源代码下载中获取完整的源代码。你甚至可以将事件处理程序代码复制并粘贴到你的项目中，以使应用程序按预期工作。

当你编译应用程序时，XAML 标记会被转换为 CLR 类型，并与代码隐藏类（注意代码隐藏类是一个分部类）合并，形成一个单一的代码单元。现在你可以运行应用程序，看看它是否按预期工作。

## 在 WPF 应用程序中显示 XML 数据

在前面的章节中，你已经了解到 WPF 使用 XAML 来定义其用户界面元素。不过，更有趣的是了解如何在 WPF 应用程序中显示 XML 数据。为了演示如何实现，你将构建另一个 WPF 应用程序，如图 12-5 所示。

![A160895_2_En_12_Fig5_HTML.jpg](img/A160895_2_En_12_Fig5_HTML.jpg)

**图 12-5.** 在网格中显示的员工 XML 数据

该应用程序的用户界面包含一个 `DataGrid`，用于显示来自 `Employees.xml` 文件的 XML 数据。`DataGrid` 有五列，分别显示 `EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes`。

要开发此应用程序，请像之前一样创建一个新的 WPF 项目，并在其上拖放一个 `Grid` 控件。然后为网格配置一个资源（不要与 `DataGrid` 混淆），如清单 12-3 所示。

```
清单 12-3. 配置 XmlDataProvider
```

资源是你在应用程序中经常使用的对象。此处你将 `XmlDataProvider` 配置为一个资源。`XmlDataProvider` 对象可以指向一个 XML 文件，也可以包含内联 XML 数据。在我们的示例中，员工数据存储在 `Employees.xml` 文件中，因此 `XmlDataProvider` 的 `Source` 属性被设置为 `Employees.xml`。`Key` 属性指定了资源的标识名称，此处为 `EmployeeData`。`XPath` 属性指定了一个 XPath 查询，用于获取所需数据。在本例中，我们希望用 `<employee>` 节点中的数据填充网格行。因此，XPath 查询被设置为 `/employees/employee`。

从工具箱中拖放一个 `DataGrid` 控件，并修改其 XAML（你可以使用设计器的 XAML 编辑器窗格进行修改），使其与清单 12-4 类似。

```
清单 12-4. DataGrid 列绑定到 XML 数据
```

`DataGrid` 的 `DataContext` 属性被设置为 `XmlDataProvider`（静态资源意味着该资源在加载时而非运行时被解析）。

另外请注意，`DataGrid` 有五列，由 `DataGridTextColumn` 元素定义。`EmployeeID` 列绑定到 `<employee>` 元素的 `employeeid` 属性，因此其绑定属性配置为使用 XPath 查询 `@employeeid`。类似地，其他四列分别数据绑定到 `firstname`、`lastname`、`homephone` 和 `notes` 元素。

> **注意：** 如果你之前没有使用过 WPF，WPF 使用的数据绑定语法可能看起来有些奇怪。虽然本书不会深入探讨此语法的细节，但你可以阅读 MSDN 文档以了解更多信息。

一旦 XAML 标记准备就绪，运行应用程序，查看 `DataGrid` 是否已填充员工数据。

## 在 ASP.NET 中使用 XML

ASP.NET 是一个用于构建动态和数据驱动的 Web 应用程序的框架。在 ASP.NET 中，网页被称为 Web 窗体。Web 窗体使用 `.aspx` 扩展名，包含 HTML 标记、服务器控件标记，以及可选的代码。每个 Web 窗体都是一个直接或间接继承自 `System.Web.UI.Page` 基类的类。

> **注意：** 你的 ASP.NET 应用程序可能使用 Web 窗体或 MVC。你也可以使用新框架——ASP.NET Core——来构建 Web 应用程序。以下章节讨论和示例使用的是 ASP.NET Web 窗体。我的目的仅仅是向你展示 ASP.NET 如何在多个地方使用 XML 和基于 XML 的语法。因此，当我提到 ASP.NET 时，我指的是 ASP.NET Web 窗体。

服务器控件是传统 HTML 元素的面向对象封装。它们在服务器端由 ASP.NET 处理，这就是它们被称为服务器控件的原因。与传统的 HTML 控件相比，它们提供了许多优势，包括丰富的功能、数据绑定、面向对象特性等。一个 ASP.NET 网站是 Web 窗体及相关资源（如图像、JavaScript 文件和编译后的组件）的集合。

### XML 与 ASP.NET

ASP.NET 在多个地方使用 XML。XML 被广泛使用的一些主要领域如下：

- 服务器控件标记
- XML 数据源控件
- 导航控件，例如 `TreeView`、`Menu` 和 `SiteMap`
- XML 控件
- 网站配置

你将在以下章节中了解所有这些功能。

### 服务器控件标记

# ASP.NET Web 窗体服务器控件

如前所述，ASP.NET Web 窗体主要由 HTML 和服务器控件标记组成。服务器控件标记实际上是 XML 的一种特殊词汇。每个服务器控件都有一个预定义的标签名、标签前缀和属性。一些服务器控件是空元素（它们不包含任何子元素），而其他控件则可以包含标记或文本。

为了更好地理解服务器控件，你将开发一个包含 Web 窗体的 ASP.NET 网站。该 Web 窗体代表一个典型的“联系我们”页面。最终用户将使用该页面就你的网站提出问题、反馈或评论。

### 创建网站

要使用 Visual Studio 创建新网站，你需要选择 **文件 ➤ 新建 ➤ 网站** 菜单选项。此选项将打开 **新建网站** 对话框，如图 12-6 所示。

![A160895_2_En_12_Fig6_HTML.jpg](img/A160895_2_En_12_Fig6_HTML.jpg)

**图 12-6.** 创建新网站

**ASP.NET Web 窗体网站** 模板允许你创建一个网站。**Web 位置** 下拉列表指示将创建网站的目标位置。可能的位置包括文件系统、Web 服务器 (HTTP) 和 FTP 文件夹 (FTP)。在我们的示例中，我们将选择文件系统。**位置** 下拉列表后指定的路径是网站将创建的目标文件夹。确保选择 **Visual C#** 作为语言。单击 **确定** 按钮创建网站。Visual Studio 将创建一个具有特定文件夹结构的网站，并且还会有一个名为 `Default.aspx` 的 Web 窗体。

> **注意：** 在我们的大多数示例中，我们不需要默认项目模板创建的各种项目。你可以简单地将它们从项目中移除以减少杂乱。你也可以使用 **ASP.NET 空网站** 项目模板创建一个空项目，并根据需要添加项目。

### 设计 Web 窗体

下一个任务是设计“联系我们”Web 窗体。为此，请切换到 **设计** 视图，从菜单中选择 **表格 ➤ 插入表格**，并在默认 Web 窗体中插入一个 11 行 2 列的表格。现在，你需要拖放各种控件并将它们排列在此表格的单元格中，具体步骤如下。图 12-7 显示了设计完成后的 `Default.aspx`。

![A160895_2_En_12_Fig7_HTML.jpg](img/A160895_2_En_12_Fig7_HTML.jpg)

**图 12-7.** 设计 Web 窗体

该 Web 窗体包含许多服务器控件，例如 `Label`、`TextBox`、`DropDownList`、`RadioButtonList`、`Button`、`RequiredFieldValidator`、`RegularExpressionValidator` 和 `ValidationSummary`。要开始设计 Web 窗体，请使用以下步骤：

1.  将一个 `Label` 控件拖放到表格的第一行。将其 `Text` 属性设置为 **联系我们**。将其 `Font` 属性设置为你喜欢的样式。另外，在 **联系我们** 标签下方拖放一个 **水平线** HTML 控件。

2.  在第二行拖放一个 `ValidationSummary` 控件。`ValidationSummary` 控件位于工具箱的 **验证** 节点中，用于显示当前 Web 窗体中验证错误的汇总列表。

3.  在第 3 行到第 9 行拖放七个 `Label` 控件。分别将其 `Text` 属性设置为 **您的姓名：**、**您的邮箱：**、**联系目的：**、**主题：**、**消息内容：**、**网站（可选）：** 和 **您代表：**。

4.  分别在 **您的姓名**、**您的邮箱**、**主题**、**消息内容** 和 **网站（可选）** 标签之后拖放一个 `TextBox` 控件。将 **消息内容** 文本框的 `TextMode` 属性设置为 `MultiLine`。

5.  在 **联系目的** 标签之后拖放一个 `DropDownList` 控件。

6.  在“您代表”标签后拖放一个 `RadioButtonList` 控件。

7.  将一个 `Button` 控件拖放到第 10 行，并将其 `Text` 属性设置为 `Submit`。

8.  将一个 `Label` 控件拖放到第 11 行，并将其 `Text` 属性设置为空字符串。此标签将用于向用户显示成功消息。

9.  选中 `DropDownList` 控件。打开其属性窗口，找到 `Items` 属性。在 `DropDownList` 中添加四个项：`请选择`、`销售报价`、`技术问题` 和 `其他`。

10. 选中 `RadioButtonList` 控件。打开其属性窗口，找到 `Items` 属性。在 `RadioButtonList` 中添加两个项：`个人` 和 `公司`。

11. 在接收姓名、电子邮件、联系原因、主题和消息的控件前各拖放一个 `RequiredFieldValidator` 控件。`RequiredFieldValidator` 控件用于验证其所附加的控件是否包含值。将所有 `RequiredFieldValidator` 控件的 `ControlToValidate` 属性设置为相应文本框或 `DropDownList` 的 `ID` 属性。

12. 将附加到“联系原因”下拉列表的 `RequiredFieldValidator` 控件的 `InitialValue` 属性设置为 `请选择`。这样，用户将需要选择一个除 `请选择` 以外的选项。

13. 在接收电子邮件和网站的控件前各拖放一个 `RegularExpressionValidator` 控件。`RegularExpressionValidator` 控件用于验证输入值是否符合特定模式。该模式通过正则表达式语法设置。将两个 `RegularExpressionValidator` 控件的 `ControlToValidate` 属性设置为相应文本框的 `ID` 属性。将第一个 `RegularExpressionValidator` 控件的 `ValidationExpression` 属性设置为 `Internet Email Address`。同样，将第二个 `RegularExpressionValidator` 控件的 `ValidationExpression` 属性设置为 `Internet URL`。

14. 将所有验证控件（`RequiredFieldValidator` 和 `RegularExpressionValidator`）的 `Text` 属性设置为 `*`。每当出现验证错误时，此文本将显示在验证控件的位置。同时，将所有验证控件的 `ErrorMessage` 属性设置为有意义的错误消息。当发生任何验证错误时，`ErrorMessage` 将显示在 `ValidationSummary` 控件中。

至此，我们的 Web 表单设计完成。在 Web 表单设计器的底部，您会找到一个名为 `Source` 的选项卡。点击它以查看为我们的 Web 表单生成的标记。`Default.aspx` 的相关标记如代码清单 12-5 所示。

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:Label ID="Label1" runat="server" Text="联系我们" Font-Bold="True" Font-Size="Large"></asp:Label>
        <br />
        <hr />
        <br />
        <asp:ValidationSummary ID="ValidationSummary1" runat="server" />
        <table style="width:100%;">
            <tr>
                <td>您的姓名：</td>
                <td><asp:TextBox ID="txtName" runat="server"></asp:TextBox>
                    <asp:RequiredFieldValidator ID="rfvName" runat="server" ControlToValidate="txtName" ErrorMessage="姓名不能为空" Text="*"></asp:RequiredFieldValidator>
                </td>
            </tr>
            <tr>
                <td>您的邮箱：</td>
                <td><asp:TextBox ID="txtEmail" runat="server"></asp:TextBox>
                    <asp:RequiredFieldValidator ID="rfvEmail" runat="server" ControlToValidate="txtEmail" ErrorMessage="邮箱不能为空" Text="*"></asp:RequiredFieldValidator>
                    <asp:RegularExpressionValidator ID="revEmail" runat="server" ControlToValidate="txtEmail" ErrorMessage="邮箱格式不正确" ValidationExpression="\w+([-+.']\w+)*@\w+([-.]\w+)*\.\w+([-.]\w+)*" Text="*"></asp:RegularExpressionValidator>
                </td>
            </tr>
            <tr>
                <td>联系目的：</td>
                <td><asp:DropDownList ID="ddlPurpose" runat="server">
                    <asp:ListItem>请选择</asp:ListItem>
                    <asp:ListItem>销售报价</asp:ListItem>
                    <asp:ListItem>技术问题</asp:ListItem>
                    <asp:ListItem>其他</asp:ListItem>
                </asp:DropDownList>
                    <asp:RequiredFieldValidator ID="rfvPurpose" runat="server" ControlToValidate="ddlPurpose" InitialValue="请选择" ErrorMessage="请选择联系目的" Text="*"></asp:RequiredFieldValidator>
                </td>
            </tr>
            <tr>
                <td>主题：</td>
                <td><asp:TextBox ID="txtSubject" runat="server"></asp:TextBox>
                    <asp:RequiredFieldValidator ID="rfvSubject" runat="server" ControlToValidate="txtSubject" ErrorMessage="主题不能为空" Text="*"></asp:RequiredFieldValidator>
                </td>
            </tr>
            <tr>
                <td>消息内容：</td>
                <td><asp:TextBox ID="txtMessage" runat="server" TextMode="MultiLine"></asp:TextBox>
                    <asp:RequiredFieldValidator ID="rfvMessage" runat="server" ControlToValidate="txtMessage" ErrorMessage="消息不能为空" Text="*"></asp:RequiredFieldValidator>
                </td>
            </tr>
            <tr>
                <td>网站（可选）：</td>
                <td><asp:TextBox ID="txtWebsite" runat="server"></asp:TextBox>
                    <asp:RegularExpressionValidator ID="revWebsite" runat="server" ControlToValidate="txtWebsite" ErrorMessage="网站格式不正确" ValidationExpression="http(s)?://([\w-]+\.)+[\w-]+(/[\w- ./?%&amp;=]*)?" Text="*"></asp:RegularExpressionValidator>
                </td>
            </tr>
            <tr>
                <td>您代表：</td>
                <td><asp:RadioButtonList ID="rblRepresents" runat="server">
                    <asp:ListItem>个人</asp:ListItem>
                    <asp:ListItem>公司</asp:ListItem>
                </asp:RadioButtonList>
                </td>
            </tr>
            <tr>
                <td colspan="2" style="text-align:center">
                    <asp:Button ID="btnSubmit" runat="server" Text="Submit" OnClick="btnSubmit_Click" />
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <asp:Label ID="lblSuccess" runat="server" Text=""></asp:Label>
                </td>
            </tr>
        </table>
    </div>
    </form>
</body>
</html>
```

**代码清单 12-5.** 来自 `Default.aspx` 的服务器控件标记

仔细查看标记。顶部有一个名为 `@Page` 的指令。指令向 ASP.NET 处理引擎提供关于某个实体的信息。`@Page` 指令提供当前 Web 表单的详细信息，例如编码语言、代码文件名以及代表此 Web 表单的代码文件中的类。

接下来，有一个 `<!DOCTYPE>` 声明，表明此文档是一个 HTML5 文档。

如果进一步观察，您会注意到每个服务器控件都由特殊的 XML 标记表示。例如，`Label` 控件由 `<asp:Label>` 标签表示，`TextBox` 控件由 `<asp:TextBox>` 标签表示。冒号（`:`）之前的部分——即 `asp`——称为标签前缀。冒号之后的部分——`Label` 或 `TextBox`——称为标签名称。

每个服务器控件的 `ID` 属性都设置为唯一值。控件的 `ID` 用于以编程方式访问它。同样，每个服务器控件都有一个 `runat` 属性，其值必须为 `server`，表示该标签是服务器控件标记。您还会注意到，通过属性窗口设置的所有属性在服务器控件标记中要么表示为属性，要么表示为子元素。因此，ASP.NET 服务器控件标记是 XML 的一种特殊词汇。

## 编写代码

在本节中，您将编写一些代码，以便当用户输入有效数据并点击 `Submit` 按钮时，数据会通过电子邮件发送给您。为实现此需求，您需要处理 `Submit` 按钮的 `Click` 事件。双击 `Submit` 按钮，您将进入代码隐藏文件（`Default.aspx.cs`），在此处可以编写代码。代码清单 12-6 显示了 Web 表单类和 `Click` 事件处理程序的框架。接下来我们将填充它。

```
public partial class _Default : System.Web.UI.Page
{
    protected void Button1_Click(object sender, EventArgs e)
    {
    }
}
```
代码清单 12-6. Web 表单类和 Click 事件处理程序

代码隐藏文件包含一个名为`_Default`的局部类，该类继承自`System.Web.UI.Page`基类，该基类为您的 Web 表单提供基本功能。请记住，`@Page`指令有一个名为`Inherits`的属性，它引用了这个类。`_Default`类被标记为`partial`，因为只有当标记文件（`.aspx`）和代码隐藏文件（`.cs`）合并时，才会生成完整的类。这种合并发生在运行时，是ASP.NET 框架的工作。另外，请注意代码隐藏文件顶部导入的几个命名空间。所有以`System.Web`开头的命名空间都物理上位于程序集`System.Web.dll`中。这是 ASP.NET Web 表单的主要程序集。

**注意**

对 ASP.NET 服务器控件及相关概念的深入讨论超出了本书的范围。如果您对使用 Web 表单进行 ASP.NET Web 应用程序开发感兴趣，请访问 [https://www.asp.net/web-forms](https://www.asp.net/web-forms) 了解更多信息。

为了实现该功能，您需要导入两个命名空间：`System.Net`和`System.Net.Mail`。后一个命名空间提供了用于发送电子邮件的类。代码清单 12-7 显示了添加必要代码后的`Click`事件处理程序。

```csharp
protected void Button1_Click(object sender, EventArgs e)
{
    SmtpClient client = new SmtpClient("localhost");
    client.Credentials = CredentialCache.DefaultNetworkCredentials;
    MailMessage msg = new MailMessage();
    msg.From = new MailAddress(TextBox2.Text);
    msg.To.Add("user@localhost");
    msg.Subject = TextBox3.Text;
    msg.Body =
        "[" + DropDownList1.SelectedItem.Text + "]" + TextBox4.Text + "\r\n" +
        TextBox1.Text + "\r\n" + TextBox5.Text;
    client.Send(msg);
    Label9.Text = "您的消息已发送。谢谢！";
}
```
代码清单 12-7. 从代码隐藏文件发送电子邮件

该代码声明了一个`SmtpClient`类的对象。`SmtpClient`类允许您基于简单邮件传输协议（SMTP）发送电子邮件。`SmtpClient`类的构造函数接受用于 SMTP 操作的机器的 IP 地址或名称。在我们的示例中，假设您使用本地安装的 IIS 来发送电子邮件，因此将`localhost`作为参数传递。`SmtpClient`类的`Credentials`属性表示用于验证发件人身份的用户网络凭据。`CredentialCache`类的`DefaultNetworkCredentials`属性表示当前 Windows 用户的身份验证凭据。

设置凭据后，会创建一个新的`MailMessage`对象。`MailMessage`类代表一封电子邮件。该类的`From`和`To`属性分别表示发件人和收件人，其类型为`MailAddress`（请确保更改电子邮件地址以适配你的设置）。`Subject`和`Body`属性分别表示电子邮件的主题和正文。所有这些属性都通过使用各种 Web 窗体控件中输入的值进行赋值。最后，`SmtpClient`类的`Send()`方法将提供的`MailMessage`发送给一个或多个收件人。成功消息会显示在一个标签中，告知用户消息已收到。

## 运行 Web 应用程序

要运行你刚刚完成的 Web 应用程序，你需要选择“调试”➤“启动调试”菜单选项（或直接按 F5 键）。Visual Studio 将在后台启动开发 Web 服务器，并将你的网站托管在其中。它还会打开一个浏览器并加载`Default.aspx`。图 12-8 显示了浏览器中的`Default.aspx` Web 窗体。

![A160895_2_En_12_Fig8_HTML.jpg](img/A160895_2_En_12_Fig8_HTML.jpg)

**图 12-8.** 浏览器中的`Default.aspx`

如果你尝试在不输入任何值的情况下单击“提交”按钮，你应该会看到验证错误消息，如图 12-9 所示。

![A160895_2_En_12_Fig9_HTML.jpg](img/A160895_2_En_12_Fig9_HTML.jpg)

**图 12-9.** 显示验证错误的 Web 窗体

请注意`ValidationSummary`如何显示错误消息的汇总列表，而各个验证控件的位置则显示一个星号。如果你在控件中输入有效值并单击“提交”，代码将向你的电子邮件地址发送一封电子邮件，并显示一条成功消息，如图 12-10 所示。

![A160895_2_En_12_Fig10_HTML.jpg](img/A160895_2_En_12_Fig10_HTML.jpg)

**图 12-10.** Web 窗体成功执行

> **注意：** 由于这是第一个 ASP.NET 示例，我概述了开发和运行应用程序所需的所有步骤。既然你已经熟悉了网站项目，后续示例将专注于讨论的主要主题，跳过这些步骤的详细说明。

## XML 数据源控件

服务器控件的优势之一是其能够与关系数据或分层数据执行数据绑定。ASP.NET 数据源控件是一组 Web 服务器控件，它们可以自动执行常见的数据访问任务，例如获取记录并将其显示在其他数据绑定控件中。所有这些都无需开发人员编写任何代码即可实现。由于本书正在探讨 XML，我们感兴趣的是 XML 数据源控件。当你使用诸如TreeView等本质上显示分层数据的服务器控件时，此控件非常有用。让我们看看如何将 XML 数据源控件与 TreeView 控件一起使用。

首先，通过 Visual Studio 创建一个新的网站。使用“添加新项”对话框向你的网站添加一个新的 XML 文件，并将其命名为`Navigation.xml`。`Navigation.xml`文件包含表示网站导航结构的 XML 标记。`Navigation.xml`中的 XML 标记如代码清单 12-8 所示。

```xml
代码清单 12-8. Navigation.xml 文件中的 XML 标记
```

文档的根标签是`<node>`，它进一步包含各种`<node>`标签。每个`<node>`元素代表 TreeView 控件的一个节点，并具有两个属性：`text`和`url`：

*   `text`属性指定要在 TreeView 节点中显示的文本。

*   `url`属性指向用户应导航到的 URL。

`<node>`元素的嵌套决定了所呈现的 TreeView 的嵌套结构。因此，TreeView 的根节点将是“主页”。主页节点将有四个直接子节点：产品、服务、关于我们和联系我们。类似地，产品和服务节点将各有三个子节点。

现在，从工具箱中将一个`XmlDataSource`控件拖放到 Web 窗体设计器上。将其`DataFile`属性设置为`Navigation.xml`。`DataFile`属性指向一个 XML 文件，该文件将为 XML 数据源控件提供数据。接下来，将一个 TreeView 控件拖放到 Web 窗体上，并将其`DataSourceID`属性设置为你刚刚配置的`XmlDataSource`控件的 ID。现在，找到 TreeView 的`DataBindings`属性，并打开 TreeView 数据绑定编辑器（参见图 12-11）。

![A160895_2_En_12_Fig11_HTML.jpg](img/A160895_2_En_12_Fig11_HTML.jpg)

**图 12-11.** TreeView 数据绑定编辑器

在“可用数据绑定”区域，你将看到 XML 文件中每一层的所有节点。选择每一层的节点并单击“添加”按钮。现在，“选定数据绑定”区域中将有三个条目。选择第一个数据绑定，并将其`TextField`和`NavigateUrlField`属性分别设置为`text`和`url`。你可能已经猜到，`text`和`url`是`<node>`元素的属性。`DataMember`属性指示提供数据的 XML 文档中元素的名称，并自动设置为`node`。对其余两个数据绑定重复相同的过程。代码清单 12-9 显示了`Default.aspx`的完整标记。

无标题页面

代码清单 12-9. 包含 `XmlDataSource` 和 `TreeView` 的标记

如你所见，XML 数据源控件和 TreeView 控件分别由 `<asp:XmlDataSource>` 和 `<asp:TreeView>` 标记表示。每个 TreeView 节点绑定由一个 `<asp:TreeNodeBinding>` 标记表示。`TreeNodeBinding` 元素的 `DataMember`、`NavigateUrlField` 和 `TextField` 属性代表你之前分配的属性。

现在像之前一样运行网站，看看 TreeView 控件如何根据 `Navigation.xml` 文件中指定的结构呈现各个节点。图 12-12 显示了 Web 窗体的一个示例运行。

![A160895_2_En_12_Fig12_HTML.jpg](A160895_2_En_12_Fig12_HTML.jpg)

图 12-12. 使用 XML 数据源控件填充的 TreeView

## 应用转换

在前面的示例中，你将 XML 文件原样提供给 XML 数据源控件。如果你想对 XML 文件应用 XSLT 转换，然后再将其绑定到 TreeView，该怎么办？幸运的是，XML 数据源控件内置了实现此功能的方法：`TransformFile` 属性，它指向一个 XSLT 文件。在将 XML 数据提供给其他控件（如 TreeView）之前，XSLT 样式表会应用于 XML 数据，然后传递转换后的数据。假设你将一个 TreeView 控件绑定到一个 XML 文档，如代码清单 12-10 所示。

代码清单 12-10. 要绑定到 TreeView 的 XML 文档

如你所见，此 XML 文档使用 `<MenuItem>` 元素来表示 TreeView 节点。`Title` 和 `URL` 属性代表各个 TreeView 节点的 `Text` 和 `NavigateUrlField` 属性。现在假设由于某种原因，你想将同一个 TreeView 绑定到另一个 XML 文档，如代码清单 12-11 所示。

代码清单 12-11. 新 XML 文件中的 XML 标记

您可能已经注意到，这与我们在前一个示例中使用的 XML 文件相同。为了适应这一变化，您需要重新配置 `TreeView` 节点的数据绑定，以匹配新的 XML 文档。如果底层数据绑定具有复杂的嵌套结构，这可能不是一项容易的任务。如果您对清单 12-11 中的 XML 应用一个 XSLT 样式表，并将其转换为与清单 12-10 中的 XML 相匹配，则可以避免这种情况。能够执行此转换的 XSLT 样式表如清单 12-12 所示。

代码清单 12-12.

一个用于转换新 XML 标记的 XSLT 样式表

该样式表将 `<node>` 元素转换为 `<MenuItem>` 元素。此外，它还将 `text` 和 `url` 属性分别转换为 `Title` 和 `URL` 属性。

要测试 `TransformFile` 属性的工作方式，您需要按照以下步骤修改前面的示例：

1. 向网站添加一个名为 `Navigation.xslt` 的新 XSLT 文件。

2. 输入清单 12-12 中所示的标记。

3. 将 XML 数据源控件的 `TransformFile` 属性设置为 `Navigation.xslt`。

4. 打开 `TreeView` 的 `DataBindings Editor`，并修改数据绑定，以使用 `MenuItem` 节点作为 `DataMember`，`Title` 作为 `TextField`，`URL` 作为 `NavigateUrlField`。

此时，`TreeView DataBindings Editor` 看起来如图 12-13 所示。

![A160895_2_En_12_Fig13_HTML.jpg](A160895_2_En_12_Fig13_HTML.jpg)

图 12-13. `TreeView DataBindings Editor` 显示转换后的节点

您会观察到，尽管 `DataFile` 属性仍然是 `Navigation.xml`，但显示的数据绑定是根据 XSLT 样式表中指定的转换进行的。如果您再次运行 Web 窗体，输出应与前面的图 12-12 相同。

## 使用 XPath 表达式过滤数据

有时您可能希望过滤源 XML 文件中的数据，并将过滤后的数据绑定到其他控件。这就是 XML 数据源控件的 `XPath` 属性的用武之地。`XPath` 属性接受一个有效的 XPath 表达式，并将其应用于源 XML 数据。

例如，假设您只想在 `TreeView` 中显示与产品相关的节点。您可以通过将 XML 数据源的 `XPath` 属性设置为 `/node/node[@text="Products"]` 来实现这一点。这样，只有与产品相关的节点（Products、Product 1、Product 2 和 Product 3）会被过滤出来。`TreeView` 将只有两级嵌套（Products 作为顶级节点，其他三个节点作为子节点）。图 12-14 显示了设置 `XPath` 属性后同一 Web 窗体的示例运行结果。

![A160895_2_En_12_Fig14_HTML.jpg](A160895_2_En_12_Fig14_HTML.jpg)

图 12-14. 应用 XPath 过滤器后的 `TreeView`

## 将 XML 数据源绑定到 Menu 控件

在前面的示例中，您使用了 `TreeView` 来显示由 XML 数据源控件提供的数据。ASP.NET 还提供了一个 `Menu` 控件，可用于显示分层数据。`Menu` 控件在 XML 数据绑定方面与 `TreeView` 控件非常相似。但是，它的外观和感觉有所不同。`Menu` 控件在您的 Web 窗体中呈现动态下拉菜单，类似于传统的 Windows 应用程序。让我们看一个如何使用它的示例。

在 Visual Studio 中创建一个新的网站。使用“添加现有项”对话框，将您之前创建的 `Navigation.xml` 文件添加到网站。将一个 `XmlDataSource` 控件拖放到默认的 Web 窗体上，并将其 `DataFile` 属性设置为 `Navigation.xml`。现在，将一个 `Menu` 控件拖放到窗体上，并将其 `DataSourceID` 属性设置为您刚刚配置的 `XmlDataSource` 控件的 ID。

现在，找到 `Menu` 控件的 `DataBindings` 属性。与 `TreeView` 类似，`Menu` 控件会打开菜单数据绑定编辑器，您可以在其中配置数据绑定。

配置数据绑定的过程与之前完全相同。您需要选择所需的数据绑定，并分别将其 `DataMember`、`TextField` 和 `NavigateUrl` 属性设置为 `node`、`text` 和 `url`。图 12-15 显示了已添加所需数据绑定的菜单数据绑定编辑器。

![A160895_2_En_12_Fig15_HTML.jpg](A160895_2_En_12_Fig15_HTML.jpg)

图 12-15. 菜单数据绑定编辑器

Web 窗体的完整标记如代码清单 12-13 所示。

代码清单 12-13. `Menu` 控件的标记

如您所见，`Menu` 控件由 `<asp:Menu>` 标记标签表示。`<DataBindings>` 部分定义了一个或多个数据绑定，每个数据绑定由一个 `<asp:MenuItemBinding>` 元素表示。运行 Web 窗体应呈现如图 12-16 所示的菜单。

![A160895_2_En_12_Fig16_HTML.jpg](A160895_2_En_12_Fig16_HTML.jpg)

图 12-16. 运行中的 Menu 控件

## 使用站点地图

站点地图是一个 XML 文件，详细描述了您网站的总体导航布局。然后，您可以根据需要消费此站点地图文件。站点地图文件的扩展名为 `.sitemap`。让我们通过一个示例来了解站点地图文件。请看图 12-17。

![A160895_2_En_12_Fig17_HTML.jpg](A160895_2_En_12_Fig17_HTML.jpg)

图 12-17. 网站结构

图 12-17 显示了一个示例网站的目录结构。主页（`Default.aspx`）和联系我们页面（`contact.aspx`）位于网站的根文件夹中。有两个名为 `Products` 和 `Services` 的子文件夹。它们分别包含两个 Web 窗体——`Product1.aspx` 和 `Product2.aspx`，以及 `Service1.aspx` 和 `Service2.aspx`。现在，让我们使用站点地图来表示这个网站结构。

使用 Visual Studio 创建一个新网站。使用“添加新项”对话框（见图 12-18）添加一个新的站点地图文件。将站点地图文件命名为 `Web.sitemap`。

![A160895_2_En_12_Fig18_HTML.jpg](img/A160895_2_En_12_Fig18_HTML.jpg)

图 12-18. 添加新的站点地图

现在，将代码清单 12-14 中显示的 XML 标记输入到`Web.sitemap`文件中。

```
代码清单 12-14. Web.sitemap 文件的内容
```

站点地图文件包含一组预定义的标签和属性。站点地图文件的根节点是`<siteMap>`。根据您的网站结构，它进一步包含多个`<siteMapNodes>`标签。`<siteMapNode>`标签有四个重要属性。它们列于表 12-1 中。

表 12-1. 站点地图节点的属性

| 属性 | 描述 |
| --- | --- |
| `title` | 指示页面的标题。导航控件通常使用此属性来显示 URL 的标题。 |
| `url` | 指示此节点所代表的页面的 URL。 |
| `description` | 指定目标页面的描述。您可以使用此描述来显示工具提示。 |
| `roles` | 在使用安全修整时，此属性指定允许访问此页面的角色。 |

> **注意：** 安全修整是一项功能，它通过仅呈现当前用户允许访问的节点来实现基于角色的安全性。换句话说，只有当用户的角色在`<siteMapNode>`元素的`roles`属性中指定时，该用户才能访问特定的`<siteMapNode>`。

站点地图文件通常用于呈现某种导航结构。消费您刚刚创建的站点地图文件有两种常见方式：

* 在`SiteMapPath`控件中
* 在`SiteMapDataSource`控件中

在以下部分中，您将看到这两种方式。

### 使用 SiteMapPath 控件

`SiteMapPath`控件允许您呈现通常所说的面包屑导航。图 12-19 展示了什么是面包屑导航。

![A160895_2_En_12_Fig19_HTML.jpg](img/A160895_2_En_12_Fig19_HTML.jpg)

图 12-19. 面包屑导航

`SiteMapPath`控件显示不同级别的导航。您可以单击父级或根级别以导航回上一级或顶级。在我们深入细节之前，首先创建所需的目录结构和 Web 窗体。首先，向网站添加两个名为`Products`和`Services`的文件夹。按表 12-2 所示添加 Web 窗体。

表 12-2. 文件夹和 Web 窗体

| Web 窗体名称 | 文件夹 |
| --- | --- |
| `Default.aspx` | 根文件夹 |
| `Contact.aspx` | 根文件夹 |
| `Product1.aspx` | `Products` |
| `Product2.aspx` | `Products` |
| `Service1.aspx` | `Services` |
| `Service2.aspx` | `Services` |

现在，将`SiteMapPath`控件拖放到每个 Web 窗体上。在浏览器中运行`Service2.aspx`，您应该会看到类似于图 12-19 的内容。`SiteMapPath`控件会根据当前 Web 窗体在站点地图文件中的位置，自动为其呈现面包屑导航。

### 使用 SiteMapDataSource 控件

站点地图的使用不仅限于`SiteMapPath`控件。您还可以将站点地图附加到诸如`TreeView`之类的导航控件。在此示例中，我们将使用相同的站点地图文件绑定到`TreeView`。

使用 Visual Studio 创建一个新网站。将相同的`Web.sitemap`文件添加到其中。这次，将`SiteMapDataSource`控件拖放到 Web 窗体上。`SiteMapDataSource`控件会自动拾取`Web.sitemap`文件并将其提供给其他控件。接着，拖放一个`TreeView`控件，并将其`DataSourceID`属性设置为`SiteMapDataSource`的 ID 属性。就这样。运行 Web 窗体，它应该类似于图 12-20。

![A160895_2_En_12_Fig20_HTML.jpg](img/A160895_2_En_12_Fig20_HTML.jpg)

图 12-20. 绑定到 SiteMapDataSource 控件的 TreeView

## 使用 XML 控件

在第 6 章中，您学习了如何将 XSLT 样式表应用于 XML 数据，并将其从一种词汇表转换为另一种词汇表。您通过创建`XslCompiledTransform`类的实例实现了这一点。然后，您使用其`Load()`方法将 XSLT 样式表加载到其中。最后，您使用其`Transform()`方法完成了转换。ASP.NET 为这种手动编码提供了一种简单的替代方案：XML 控件。XML 控件接受一个 XML 文档和一个 XSLT 样式表。然后，它将样式表应用于 XML 数据，并在网页上呈现内容。XML 控件最常见的用途是将 XML 数据转换为 HTML，当然，它不一定是 HTML。

为了说明 XML 控件的使用，创建一个新网站。添加一个名为`Employees.xml`的新 XML 文件，并输入代码清单 12-15 中显示的标记。

```
Nancy
Davolio
(206) 555-9857

Andrew
Fuller
(206) 555-9482

Janet
Leverling
(206) 555-3412

代码清单 12-15. 为 XML 控件提供数据的 XML 文件
```

类似地，添加一个名为`Employees.xsl`的新 XSLT 样式表，并输入代码清单 12-16 中显示的标记。

```
Employee Listing

Employee ID
First Name
Last Name
Home Phone
Notes

代码清单 12-16. 要应用的 XSLT 样式表
```

> **注意：** 这些与您在第 6 章中使用的文件相同。如果需要，您可以将它们添加到您的网站，而无需重新创建。

现在，将一个 XML 控件拖放到默认的 Web 窗体上。将其 `DocumentSource` 属性设置为 `Employees.xml`，`TransformSource` 属性设置为 `Employees.xsl`。前者指向要转换的 XML 文件，后者指向要应用于 `DocumentSource` 的 XSLT 样式表。现在运行该 Web 窗体，你应该会看到类似于图 12-21 的内容。

![A160895_2_En_12_Fig21_HTML.jpg](img/A160895_2_En_12_Fig21_HTML.jpg)

图 12-21. 使用 XML 控件将 XML 数据转换为 HTML

## 使用 .NET Framework 配置系统

.NET Framework 的配置系统严重依赖 XML 文件。有两个不同的 XML 文件用于存储 .NET Framework 的配置：

* 计算机配置文件
* 应用程序配置文件

当你在计算机上安装 .NET Framework 时，会在 `<installation_path>/Config` 文件夹中创建一个名为 `Machine.config` 的 XML 文件。`Machine.config` 文件是主配置文件，包含应用于该计算机上所有 .NET 应用程序的配置设置。

虽然此文件是 XML 格式并且可以直接编辑，但你应该谨慎操作。因为对此文件所做的任何更改都会影响该计算机上运行的所有应用程序。图 12-22 显示了示例安装中 `Machine.config` 的位置。

![A160895_2_En_12_Fig22_HTML.jpg](img/A160895_2_En_12_Fig22_HTML.jpg)

图 12-22. `Machine.config` 的位置

要覆盖 `Machine.config` 文件中指定的设置，你需要创建应用程序配置文件。应用程序配置文件也是包含特殊 XML 标记的 XML 文件。对于基于 Windows 的应用程序，应用程序配置文件的形式为 `<exe_name>.exe.config`，其中 `exe_name` 是应用程序可执行文件的名称。

> **注意：** 在 Visual Studio 中开发 Windows 应用程序时，你会发现项目根文件夹中有一个 `App.config` 文件。此文件保存开发时的应用程序配置。`<exe_name>.exe.config` 可以在 `Bin\Debug` 或 `Bin\Release` 文件夹中找到。你应该将 `<exe_name>.exe.config` 与应用程序一起部署，而不是 `App.config` 文件。

对于 Web 应用程序，应用程序配置文件名必须为 `web.config`。在接下来的章节中，你将进一步了解 `web.config` 文件及其使用的 XML 词汇。

> **注意：** 还有一些安全配置文件，用于存储代码访问安全相关的配置。这些文件应使用代码访问安全策略工具（`Caspol.exe`）进行更改。建议你只有在了解这些文件对安全策略可能产生的影响时才修改它们。本书不会深入讨论安全配置文件的任何细节。

## `web.config` 文件的结构

清单 12-17 展示了 `web.config` 文件的一般结构轮廓。

```
清单 12-17. web.config 的结构轮廓
```

如你所见，`web.config` 文件的根节点是 `<configuration>`，并且有三个主要子部分：

* `<appSettings>` 部分用于指定应用程序配置设置。
* `<connectionStrings>` 部分用于存储一个或多个数据库连接字符串。
* `<system.web>` 部分包含适用于 Web 应用程序的所有设置。

所有这些部分都是可选的。然而，在大多数实际情况下，你至少会包含 `<system.web>` 部分。

> **注意：** `web.config` 文件包含许多配置部分。这里不可能涵盖所有部分。我将仅讨论一些常用的部分。

## `Web.config` 继承

`web.config` 文件表现出通常所说的继承行为。在单个 Web 应用程序中，不同文件夹中可能存在一个或多个 `web.config` 文件。一个 `web.config` 文件的设置会应用于其所在的文件夹及其所有子文件夹。但是，如果子文件夹包含自己的 `web.config`，则该 `web.config` 中指定的设置具有更高优先级。

## 使用 `Web.config` 进行常见配置任务

现在我们对 `web.config` 的工作原理有了基本了解，让我们看看如何执行一些常见的配置任务。我们将简要介绍以下任务：

* 如何存储和检索应用程序配置设置
* 如何存储和检索数据库连接字符串
* 如何使用表单身份验证
* 如何处理会话状态
* 如何在网站中提供自定义错误页面

### 存储和检索应用程序配置设置

避免硬编码值是许多实际应用程序中的强制性要求。在本章前面，我们开发了一个“联系我们”Web 窗体，用于将用户的消息发送到指定的电子邮件地址。在该示例中，我们在代码隐藏文件中硬编码了一个电子邮件地址。如果部署后电子邮件地址发生变化怎么办？显然，你需要更改源代码以匹配新的电子邮件地址并重新部署应用程序。对于实际应用程序来说，这不是推荐的做法。如果我们能够将电子邮件地址与应用程序隔离，将其存储在外部位置，然后在代码中检索它，那岂不是很好？在 .NET Framework 之前，开发人员通过使用 `.INI` 文件或注册表来实现这一点。在 .NET 中，你有一个很好的替代方案：配置文件的应用程序配置部分。

`web.config` 的 `<appSettings>` 部分允许你存储此类特定于应用程序的设置。然后你可以在源代码中读取这些设置。如果在部署应用程序后设置发生变化，你只需更改 `web.config` 文件，而无需更改源代码。让我们修改我们的“联系我们”Web 窗体以使用应用程序配置设置。

> **注意：** 虽然此处讨论的示例在 Web 应用程序中使用了 `<appSettings>` 部分，但 `<appSettings>` 同样适用于 Windows 应用程序。

通过菜单选择“文件”>“打开”>“网站”来打开同一个网站。打开 `web.config` 文件并修改 `<appSettings>` 部分，如清单 12-18 所示。

```
清单 12-18. 在 <appSettings> 部分中存储值
```

`<appSettings>` 部分可以包含一个或多个 `<add>` 元素。`<add>` 元素有两个属性：

* `key` 属性定义了一个键，代码将通过该键访问值。
* `value` 属性指定该键的实际值。

在我们的示例中，我们定义了两个键：`host` 和 `email`。前者存储 SMTP 主机的值，后者存储你的电子邮件地址。现在打开 Web 窗体的代码隐藏文件，并修改“提交”按钮的 `Click` 事件处理程序，如清单 12-19 所示。

```
protected void Button1_Click(object sender, EventArgs e)
{
    string host = ConfigurationManager.AppSettings["host"];
    string email = ConfigurationManager.AppSettings["email"];
    SmtpClient client = new SmtpClient(host);
    client.Credentials = CredentialCache.DefaultNetworkCredentials;
    MailMessage msg = new MailMessage();
    msg.From = new MailAddress(TextBox2.Text);
    msg.To.Add(email);
    msg.Subject = TextBox3.Text;
    msg.Body =
        "[" + DropDownList1.SelectedItem.Text + "]" + TextBox4.Text + "\r\n" +
        TextBox1.Text + "\r\n" + TextBox5.Text;
    client.Send(msg);
    Label9.Text = "您的消息已发送。谢谢！";
}
清单 12-19. 从 <appSettings> 部分检索值
```

观察代码中标记为粗体的部分。该代码使用了一个名为 `ConfigurationManager` 的类，该类位于 `System.Configuration` 命名空间中。默认情况下，`System.Configuration` 已在代码隐藏文件中导入。`ConfigurationManager` 类的 `AppSettings` 属性将整个 `<appSettings>` 节公开为一个 `NameValueCollection`。你可以通过索引或键名访问单个值，但更常见的方式是通过键名访问。

该代码检索了两个键（`host` 和 `email`）的值，并将它们存储在一个字符串变量中。`SmtpClient` 类的构造函数现在接受存储在 `host` 字符串变量中的值，而不是硬编码的值。类似地，`Add()` 方法接受存储在 `email` 字符串变量中的值，而不是硬编码的值。如果你运行该应用程序，应该会得到与之前相同的结果，但现在你可以自由更改主机名和电子邮件地址，而无需修改源代码。

### 存储和检索数据库连接字符串

将数据库连接字符串存储在源代码之外可能是最常见的配置任务。配置文件有一个名为 `<connectionStrings>` 的特殊节，用于存储数据库连接字符串。`<connectionStrings>` 节允许你存储一个或多个数据库连接字符串，这些字符串可以在代码中稍后检索。要检索存储在 `<connectionStrings>` 节中的连接字符串，你仍然需要使用 `ConfigurationManager` 类。

为了说明 `<connectionStrings>` 节的用法，你将开发一个简单的员工列表 Web 窗体。该 Web 窗体将在 `GridView` 控件中显示员工列表。首先，像之前一样使用 Visual Studio 创建一个新网站。

> **注意**
> 尽管此处讨论的示例在 Web 应用程序中使用了 `<connectionStrings>` 节，但 `<connectionStrings>` 同样适用于 Windows 应用程序。

在 IDE 中打开 `web.config` 文件，并修改 `<connectionStrings>` 节，如清单 12-20 所示。

```
清单 12-20. 向 <connectionStrings> 节添加连接字符串
```

`<connectionStrings>` 节可以包含一个或多个 `<add>` 元素，每个元素定义一个数据库连接字符串：

* `<add>` 元素的 `name` 属性为该连接字符串定义一个名称。此名称稍后用于访问该连接字符串。
* `connectionString` 属性指定实际的数据库连接字符串。
* 最后，`providerName` 属性指示可用于与数据库通信的.NET 数据提供程序。

现在打开默认的 Web 窗体，并将一个 `GridView` 控件拖放到其上。然后在 Web 窗体的 `Page_Load` 事件中输入清单 12-21 所示的代码。

# 数据绑定与 Forms 身份验证

## 数据绑定示例

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    string strConn = ConfigurationManager.ConnectionStrings["northwind"].ConnectionString;
    SqlDataAdapter da = new SqlDataAdapter("SELECT EmployeeID, FirstName, LastName FROM Employees", strConn);
    DataSet ds = new DataSet();
    da.Fill(ds, "employees");
    GridView1.DataSource = ds;
    GridView1.DataBind();
}
```

清单 12-21. 检索连接字符串

该代码使用`ConfigurationManager`类来检索连接字符串的值。`ConnectionStrings`集合可以通过索引或连接字符串名称进行访问。在我们的示例中，我们使用名称进行访问。

存储在`<connectionStrings>`节中的每个连接字符串都由一个`ConnectionStringSettings`类表示，该类的`ConnectionString`属性返回实际的连接字符串。该连接字符串随后用作`SqlDataAdapter`构造函数的第二个参数，第一个参数是`SELECT`查询。

然后，通过`SqlDataAdapter`类的`Fill()`方法填充一个`DataSet`。这样创建的`DataSet`充当`GridView`控件的`DataSource`。`GridView`控件的`DataBind()`方法将数据从`DataSet`绑定到`GridView`。如果你在编写代码后运行该 Web 窗体，应该会看到类似于图 12-23 的内容。

![A160895_2_En_12_Fig23_HTML.jpg](img/A160895_2_En_12_Fig23_HTML.jpg)

图 12-23. 显示员工列表的 Web 窗体

## 使用 Forms 身份验证

在开发网站时，你可能需要确保只有应用程序的有效用户才能访问页面。此外，你可能希望只允许属于特定角色（例如，管理员）的用户访问页面。后者通常称为基于角色的安全性。要实现此类安全功能，你需要使用身份验证和授权。

身份验证是一个确定某人是否为应用程序有效用户的过程。通常，这种有效性由用户名和密码的组合来确定。授权是一个确定已验证用户是否可以访问特定页面或功能的过程。授权用户的常见方法是将他们添加到一个或多个角色中。

`web.config`文件有两个节——`<authentication>`和`<authorization>`——允许你为网站配置各自的安全方面。作为示例，让我们构建一个简单的网站，该网站对用户进行身份验证，并在成功登录后显示欢迎消息。

> **注意**
>
> 为简单起见，我们不会在此示例中实现数据库驱动的身份验证和基于角色的安全性。在实际情况下，你可以使用 ASP.NET 成员资格和角色，或者更好的是，使用 ASP.NET Identity 来为你的网站开发一个完整的身份验证和授权方案。

像之前一样使用 Visual Studio 创建一个新网站。然后在 IDE 中打开`web.config`文件，并添加`<authentication>`和`<authorization>`节，如清单 12-22 所示。

```
<authentication mode="Forms">
  <forms loginUrl="~/Login.aspx" defaultUrl="~/Default.aspx" />
</authentication>
<authorization>
  <deny users="?" />
</authorization>
```

清单 12-22. 配置 Forms 身份验证

清单 12-22 中所示的标记将`<authentication>`节的`mode`属性设置为`Forms`。`mode`属性可以取以下值之一：`None`、`Forms`、`Windows`、`Passport`和`Federated`。`Forms`身份验证是一种非常常见的身份验证形式，其中向用户呈现一个登录页面，用户输入一些用户名和密码，然后根据某个数据存储（例如 SQL Server）验证这些凭据。

`<authentication>`节包含配置`Forms`身份验证的`<forms>`元素。`<forms>`标签的`loginUrl`属性指示`Login.aspx`是应用程序的登录页面。如果任何用户未先登录就尝试访问其他页面，他将被重定向到此页面。`<forms>`标签的`defaultUrl`属性指示在成功登录后，用户可以被重定向到默认页面。

`<authorization>`节包含`<deny>`元素。`<deny>`标签的`users`属性设置为`?`，表示不允许匿名用户访问该网站。

现在向项目添加两个 Web 窗体——`Default.aspx`和`Login.aspx`。然后打开`Login.aspx`，并从工具箱中将一个`Login`控件拖放到其上。你可能已经猜到，`Login`控件允许你轻松捕获用户的用户名和密码。在此阶段，`Login.aspx`应该看起来像图 12-24。

![A160895_2_En_12_Fig24_HTML.jpg](img/A160895_2_En_12_Fig24_HTML.jpg)

图 12-24. 带有 Login 控件的 Login.aspx

现在，双击 `Login` 控件进入其 `Authenticate` 事件处理程序。`Authenticate` 事件处理程序是编写验证用户凭据代码的地方。在实际应用中，这里会涉及数据库访问。为简单起见，我们的示例使用了硬编码的用户名和密码。`Authenticate` 事件处理程序如代码清单 12-23 所示。

```csharp
protected void Login1_Authenticate(object sender, AuthenticateEventArgs e)
{
    if(Login1.UserName=="admin" && Login1.Password=="password")
    {
        FormsAuthentication.SetAuthCookie(Login1.UserName, Login1.RememberMeSet);
        e.Authenticated = true;
        Response.Redirect(FormsAuthentication.DefaultUrl);
    }
    else
    {
        e.Authenticated = false;
    }
}
```

代码清单 12-23. `Authenticate` 事件处理程序

`Authenticate` 事件处理程序检查 `Login` 控件的 `UserName` 和 `Password` 属性。如果它们分别是 `admin` 和 `password`，则调用 `FormsAuthentication` 类（位于 `System.Web.Security` 命名空间）的 `SetAuthCookie()` 方法。`Forms` 身份验证默认借助 Cookie 工作。请求中带有此 Cookie 表示用户是经过身份验证的用户。缺少此 Cookie 则表示用户尚未通过身份验证。`SetAuthCookie()` 方法将此 Cookie 颁发给用户。`SetAuthCookie()` 方法的两个参数分别是 `username` 和是否在关闭浏览器后仍记住登录状态（持久性 Cookie）。

颁发身份验证 Cookie 后，代码将用户重定向到默认页面。请注意如何使用 `FormsAuthentication` 类的 `DefaultUrl` 属性来检索之前在配置文件中设置的 `defaultUrl`。

如果用户名和密码与指定的值不匹配，则将 `AuthenticateEventArgs` 类的 `Authenticated` 属性设置为 `false`。这样，`Login` 控件会向用户显示一条错误消息。

接下来，打开 `Default.aspx` 文件，并在其上拖放两个 `Label` 控件和一个 `Button` 控件。将 `Button` 的 `Text` 属性设置为 `Logout`。默认页面将向用户显示一条欢迎消息。要指定此消息，请在 `Page_Load` 事件处理程序中编写如代码清单 12-24 所示的代码。

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    Label1.Text = $"欢迎 {Page.User.Identity.Name}!";
    if (Request.IsAuthenticated)
    {
        Label2.Text = "您是经过身份验证的用户。";
    }
}
```

代码清单 12-24. 检索用户名

该代码使用 `Page.User.Identity.Name` 检索当前登录用户的名称，并据此形成一条欢迎消息。然后，代码检查 `Request` 对象的 `IsAuthenticated` 属性。此属性指示请求是否已通过身份验证。如果请求已通过身份验证，则在第二个 `Label` 中显示一条消息。

现在，双击 `Button` 控件进入其 `Click` 事件处理程序。在 `Click` 事件处理程序中编写如代码清单 12-25 所示的代码。

```markdown
## 配置会话状态

ASP.NET 会话允许您存储任意信息片段。会话状态是按每个用户维护的。会话作为一个内部对象——`Session`——公开，该对象以键值对的形式存储数据。要配置会话的行为，`web.config` 包含 `<sessionState>` 元素。使用 `<sessionState>` 元素，您可以微调会话的各个方面，例如其存储模式、超时和无 Cookie 特性。

要了解如何使用 `<sessionState>`，请像之前一样创建一个新的 ASP.NET 网站。打开 `web.config` 文件并添加 `<sessionState>` 元素，如代码清单 12-26 所示。

```xml
<sessionState mode="InProc" timeout="2" cookieless="true" />
```
**代码清单 12-26.** `<sessionState>` 元素

代码清单 12-26 中显示的 `<sessionState>` 元素将 `mode` 属性设置为 `InProc`。`mode` 属性控制会话数据的存储位置。可能的值有 `Off`、`InProc`、`StateServer`、`SQLServer` 和 `Custom`。如果将 `mode` 设置为 `Off`，则会话被关闭，您无法在会话中存储任何数据。`InProc` 值表示会话数据存储在托管应用程序的 Web 服务器的内存中。`StateServer` 和 `SQLServer` 模式允许您将会话状态存储在 Web 服务器之外（本书不讨论这些模式）。

`timeout` 属性设置空闲时间（以分钟为单位），超过此时间会话将被清空。值为 2 意味着，如果您在会话中存储了一些数据，之后 2 分钟内未使用应用程序，则这些数据将从会话中移除。默认会话超时时间为 20 分钟。

默认情况下，会话需要在客户端浏览器上启用 Cookie。此 Cookie 通常存储会话的 ID。如果出于某种原因您不想使用 Cookie，`cookieless` 属性会派上用场。将 `cookieless` 设置为 `true` 意味着会话不会使用 Cookie；相反，ASP.NET 会向 URL 添加一些内容（您稍后会看到）。

现在，打开 `Default.aspx` 并在其上拖放一个 `Label` 控件。然后将代码清单 12-27 中所示的代码添加到 `Page_Load` 事件处理程序中。

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if(Session["timestamp"]==null)
    {
        Session["timestamp"] = DateTime.Now.ToString();
    }
    Label1.Text = Session["timestamp"].ToString();
}
```
**代码清单 12-27.** `Page_Load` 事件处理程序

`Page_Load` 事件处理程序首先检查 `Session` 是否包含名为 `timestamp` 的键。如果此键不存在（值为 `null`），则将当前日期和时间值存储到会话中。然后将时间戳值分配给 `Label`。

运行网站；您的 Web 窗体应类似于图 12-26。

![A160895_2_En_12_Fig26_HTML.jpg](img/A160895_2_En_12_Fig26_HTML.jpg)

**图 12-26.** 从会话显示的时间戳

如果刷新浏览器，您会发现时间戳没有变化。这表明在页面首次运行期间存储在会话中的值按预期被使用。现在，让浏览器窗口空闲 3-4 分钟，然后再次刷新它。您会发现时间戳已更改。这是由于 2 分钟的超时值所致。空闲 2 分钟后，`timestamp` 键从会话中移除，因此存储了一个新的时间戳。

还要注意浏览器的地址栏。您会看到 URL 中插入了一些字符串片段。这是将 `cookieless` 属性设置为 `true` 的结果。由于此设置，ASP.NET 将会话 ID 添加到 URL 中，而不是将其存储在 Cookie 中。

## 显示自定义错误页面
```

```markdown
### 注销用户

```csharp
protected void Button1_Click(object sender, EventArgs e)
{
    FormsAuthentication.SignOut();
    Response.Redirect(FormsAuthentication.LoginUrl);
}
```
**代码清单 12-25.** 注销用户

该代码调用 `FormsAuthentication` 类的 `SignOut()` 方法。`SignOut()` 方法会移除之前颁发的身份验证 Cookie。一旦 Cookie 被移除，用户就会被带回登录页面。这是通过将控件重定向到 `FormsAuthentication` 的 `LoginUrl` 属性所指示的页面来实现的。

如果运行应用程序，您将进入之前显示的登录页面。如果输入有效的凭据，将显示默认页面，如图 12-25 所示。

![A160895_2_En_12_Fig25_HTML.jpg](img/A160895_2_En_12_Fig25_HTML.jpg)

**图 12-25.** 显示欢迎消息的默认页面

如您所见，欢迎消息显示了用户名。您可以单击 `Logout` 按钮注销并返回登录页面。
```