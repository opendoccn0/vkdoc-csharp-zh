# 十六、在 ASP.NET 应用中使用数据控件

本章重点介绍 web 应用开发背后的概念和 web 环境的关键组件，并向您展示如何在开发 web 应用时使用 ASP.NET 网站项目。（详细讨论 ASP.NET 框架超出了本书的范围。）

通常，一个功能完整的 web 项目需要在计算机上安装和配置 Internet 信息服务 (IIS)。但是在本章中，为了简单起见，并帮助您理解使用数据控件的 ASP.NET 网站项目的基本原理，IIS 不是必需的。但是，如果您有它，您不需要卸载它。

在本章中，我将介绍以下内容:

- 理解 Web 功能
- 了解 ASP.NET 和网页
- 了解 Visual Studio 2012 网站类型
- 了解 ASP.NET 网站的布局
- 了解 ASP.NET 网络应用的软件工程师
- 使用 `Repeater` 控件

## 了解网络功能

当你在 .NET 框架，您使用 ASP.NET Web 窗体来构建 Web 应用。Web 窗体技术在 ASP.NET 环境中工作，并接受来自任何 .NET 兼容的语言，如 C#。

在深入研究 web 表单和学习如何开发 Web 应用之前，您需要了解是什么组件驱动了这项技术，以及这些组件如何服务于运行在 Web 上的各种应用。

基本上，有三个关键因素使所有的 web 应用发挥作用：web 服务器、web 浏览器和超文本传输协议 (HTTP)。我们来看看他们的沟通过程：

1.  web 浏览器向 web 服务器发起对资源的请求。
2.  HTTP 向 web 服务器发送 GET 请求，web 服务器处理该请求。web 服务器发起响应；HTTP 将响应发送到 web 浏览器。
3.  网络浏览器处理响应并在网页上显示结果。
4.  用户输入数据或执行某些操作，迫使数据再次发送到 web 服务器。
5.  HTTP 将数据发送回 web 服务器，web 服务器处理这些数据。
6.  HTTP 将响应发送到 web 浏览器。
7.  网络浏览器处理响应并在网页上显示结果。

现在，您已经对沟通过程有了大致的了解，让我们更仔细地看一下每个关键组件。

### 网络服务器

web 服务器负责通过 HTTP 接收和处理来自浏览器的所有请求。收到请求后，web 服务器将处理该请求并将响应返回给浏览器。在这之后，通常 web 服务器会关闭它与数据库的连接，并释放所有资源、打开的文件、网络连接等等，这些都成为 web 服务器上要处理的请求的一部分。

web 服务器完成所有这些数据、资源等的清理，以达到无状态。术语*状态*指的是在发送给服务器的请求和发送给浏览器的响应之间存储的数据。

当今的大多数网站都是作为应用运行的，并且由许多网页组成，一个网页上的数据通常负责将在下一个网页上显示的输出。在这种情况下，无状态就违背了这类网站的全部目的；因此，维护状态变得很重要。

为了有状态，web 服务器将通过预期来自 web 浏览器的额外请求，在一段时间内保持连接和资源活动。ASP.NET 提供了各种技术来应对无状态行为，比如 cookie、视图状态、查询字符串、会话和应用状态等等。

### 网络浏览器和 HTTP

web 浏览器是显示网页的客户端应用。web 浏览器使用 HTTP 向 web 服务器发送请求，然后 web 服务器使用用户想要查看或使用的数据来响应 web 浏览器或 web 客户端的请求。

HTTP 是一种通信协议，用于从 web 服务器请求网页，然后将响应发送到 web 浏览器。

## 了解 ASP.NET 和网页

所有人都可以去 ASP.NET .NET 开发者，因为它是微软的 .NET 框架。ASP.NET 提供了一个 web 开发模型，通过使用任何 .NET 兼容的语言，如 C#。ASP.NET 代码是编译的而不是解释的，它支持 .NET 框架，如强类型、性能优化等等。在编译完代码后，.NET CLR 将进一步将 ASP.NET 代码编译成本机代码，从而提高性能。

网页为您的 Web 应用提供用户界面。ASP.NET 为网页增加了可编程性。ASP.NET 使用代码实现应用逻辑，这些代码将被发送到服务器端执行。ASP.NET 的网页有以下特点:

- 基于 Microsoft ASP.NET 技术，运行在服务器上的代码动态生成网页并输出到浏览器或客户端设备。
- 它们与任何支持的 .NET 公共语言运行时语言兼容，包括 Microsoft Visual Basic 和 Microsoft Visual C#。
- 它们基于 Microsoft .NET 框架。这提供了框架的所有好处，包括托管环境、类型安全和继承。

网页由服务于用户请求的应用代码组成；为此，ASP.NET 将代码编译到程序集中。`程序集`是包含应用元数据的文件，文件扩展名为`.dll`。代码编译后被翻译成一种独立于语言、独立于 CPU 的格式，称为`微软中间语言` (MSIL)，也称为`中间语言` (IL)。运行网站时，MSIL 在 .NET 并被翻译成 CPU 特定的指令，供运行 web 应用的 PC 上的处理器使用。

## 了解 Visual Studio 2012 网站类型

Visual Studio 2012 提供了多种创建 web 项目或网站的方法。尽管网站只适用于 Internet 或 intranets，但 Visual Studio 2012 根据位置有三种类型，可以作为 web 开发人员工作的任何网站的基础。拥有这些选项的目的是它们真正简化了开发人员机器上的系统需求。

如果你曾经使用过经典的 ASP 应用（不是 ASP.NET）。回想一下 Visual Studio 6.0 的时代，那时开发人员需要使用 Internet 信息服务 (IIS) 来处理和测试 ASP web 应用。随着 Visual Studio 的发展，这个问题已经得到解决；现在，您可以在计算机上不安装 IIS 的情况下开发网站。

![Image](img/square.jpg) **注意** IIS 是一个灵活、安全、易于管理的网络服务器，Windows 可以在网上托管任何东西。IIS 为其内部托管的 web 应用提供了完整的 web 管理工具。

通过访问 `文件` > `新建` > `网站`，可以在 Visual Studio 2012 IDE 中构建一个新的网站项目。

让我们来看看 Visual Studio 2012 提供的网站类型。

![Image](img/square.jpg) **注** 在下面的部分中，我在可用的项目模板列表中选择了 `ASP.NET 空网站`。以下部分（关于文件系统、HTTP 和 FTP 网站）适用于列表中所有可用的网站模板，如图 16-1 所示。

### 文件系统网站

基于文件系统的网站像任何其他文件夹结构一样存储在计算机上。这种类型的网站的主要特点是，它使用一个非常轻量级的 ASP.NET 开发服务器，该服务器是 Visual Studio 2012 的一部分，因此它不要求 IIS 在开发人员的本地计算机上可用。

为了查看或测试文件系统网站，ASP.NET 开发服务器充当 web 服务器的角色。ASP.NET 开发服务器是一个在您的 Windows 计算机上本地运行的服务器，为 ASP.NET 网页提供服务，这使它适合于测试您的基于文件系统的 web 应用。

图 16-1 显示新建网站对话框，网站位置设置为文件系统；还要注意存储该网站的文件夹的路径：磁盘上的本地路径。

![Image](img/9781430242604_Fig16-01.jpg)

**图 16-1。** 指定文件系统网站

### FTP 网站

基于文件传输协议 (FTP) 的网站可以帮助您在本地计算机和远程网站之间管理和传输文件。FTP 网站提供了一个类似 Windows 资源管理器的界面，并公开了文件夹结构，文件、文档等保存在该结构中以供共享。

您可以访问 FTP 站点，将文件从远程 FTP 站点共享、传输或下载到本地计算机，也可以将文件上载到远程 FTP 站点。

若要查看或测试 FTP 网站，服务器计算机必须有一个可浏览的位置，即指向与 FTP 站点相同的文件的 HTTP URL。

图 16-2 显示了新网站对话框，其中网站位置设置为 FTP。

![Image](img/9781430242604_Fig16-02.jpg)

***图 16-2。**指定一个 FTP 网站*

![Image](img/square.jpg) **注意**建立 FTP 站点需要用户的凭证通过。通常没有匿名的 FTP 站点；您应该使用`ftp://user:pwd@ftpaddress:port`语法指定 FTP 地址。

## http 网站

基于超文本传输协议(HTTP)的网站更适合于构建基于 web 的商业和企业产品。HTTP 网站需要开发人员本地计算机上的 IIS，因为它被配置为 IIS 虚拟目录中的应用。

![Image](img/square.jpg) **注意** IIS Express 是包含在 Visual Studio 2012 中的 IIS 的简化版。IIS Express 服务器为 IIS Express 中的 web 应用带来了大量管理功能。

图 16-3 显示了网站位置设置为 HTTP 的新建网站对话框。

![Image](img/9781430242604_Fig16-03.jpg)

***图 16-3。**指定 HTTP 网站*

### 了解 ASP.NET 网站的布局

当您选择 Visual Studio 提供的模板而不是 ASP.NET 空网站时，Visual Studio 2012 提供了大多数大型 Web 应用所需的许多表单和组件。为了使事情简单并帮助您保持专注，让我们使用一个空网站，向它添加一个 web 表单，并探索它的布局。

打开 Visual Studio 2012 IDE，选择文件![Image](img/U001.jpg)新建![Image](img/U001.jpg)网站。在新建网站对话框中，选择 ASP.NET 空网站作为项目模板，然后选择文件系统作为位置，Visual C# 作为语言，如图图 16-1 所示。在“Web location”下拉框旁边的文本框中，将路径修改为目录路径，这表示您将在文件系统上创建一个名为 Chapter16 的网站。单击确定。创建项目后，它将会打开，如图 16-4 中的所示。

![Image](img/9781430242604_Fig16-04.jpg)

***图 16-4。**空文件系统网站的布局*

这个空的 web 应用加载时只有一个组件，那就是`web.config`文件，下面将会解释。

### web.config 文件

`web.config`文件是一个 web 项目非常重要的文件。该文件通过提供一个中心位置来帮助开发人员，在该位置可以设置各种操作(如数据库连接、调试模式等)所需的所有设置，并且这些设置将在整个项目中应用和访问。

![Image](img/square.jpg) **注意**如果选择文件系统作为存储位置，`web.config`文件不会自动添加到 ASP.NET 网站项目中。

`web.config`文件的另一个特性是它很容易读写，就像记事本文件一样，因为它是 XML 格式的。

`web.config`文件有许多预定义的标签，帮助您组织 web 应用的配置设置。需要记住的最重要的事情是，所有的标签都需要嵌入到父标签`<Configuration> </Configuration>`中。

## 了解 ASP.NET Web Apps 的 Web UI

ASP.NET 应用或网站的 UI 是一个带有扩展名`.aspx`的 web 表单或网页，这意味着活动服务器页面。

每个 web 表单或网页都将包含 HTML 格式的 UI 设计或表示，以及相关联的代码隐藏文件中的代码功能，扩展名为`.cs`。因此，如果你的表单是`Default.aspx`，这代表演示文稿，而`Default.aspx.cs`文件代表代码。您将在本章的后面使用这些文件。与被称为经典 ASP 的 ASP 的旧版本不同，这种方法有助于将表示与逻辑分开，并使开发人员易于使用。

此外，如前几章所示，ASP。基于. NET 的应用能够包含多个页面。您将一个表单作为加载应用的默认页面，然后在页面之间移动。与 Windows 窗体不同，ASP.NET 使用不同的机制在确认事件后切换到另一个窗体。该机制被称为*重定向*，这在 ASP.NET 的`Response`对象下可用。在本章的后面，你将看到这些最广泛使用的函数和对象是如何一起工作的。

### 试试看:使用 Web 表单

在本练习中，您将向项目中添加一个带有基本控件的 web 窗体，然后向控件中添加所需的功能。

1.  导航到 Solution Explorer，选择 Chapter16 项目，右键单击它，并选择 Add New Item。

2.  在“添加新项”对话框中，修改窗体名称以显示为 Login，并确保“语言”下拉列表显示 Visual C#。单击 OK 将登录表单添加到您的项目中。

3.  Right-click the `Login.aspx` web form, and select the View Designer option; this will open the `Login.aspx` page in the Design view, where you can drag and drop controls onto the web page, as shown in Figure 16-5. ![Image](img/9781430242604_Fig16-05.jpg)

    ***图 16-5。**新增网页的设计视图*

4.  In the Toolbox, from the Standard bar, drag a Label control (named Label1) onto the form inside the area titled div, as shown in Figure 16-5. Select the Label control, and if the Properties window is not shown already, press F4\. Go to the properties of the Label control, and set its Id property to lblUserName and its Text property to Enter User Name.

    ![Image](img/square.jpg) **注意**就像 Windows 窗体和 Windows 控件的 Name 属性一样，ASP.NET 有一个控件名称的 Id 属性。

5.  将一个 TextBox 控件(Id 为 TextBox1)拖到窗体上，并将其放在 Label 控件旁边。选择 TextBox，并将其 Id 属性更改为 txtUserName。

6.  Drag a Button control (named Button1) onto the form, and place it next to the TextBox control. Select the Button control, and set its Id property to btnLogin and its Text property to Login. All three controls should appear in one line, as shown in Figure 16-6. ![Image](img/9781430242604_Fig16-06.jpg)

    ***图 16-6。**添加控件后登录表单的设计视图*

7.  现在，让我们像在步骤 2 中那样向应用添加一个 web 表单，并将该表单命名为 WebDataForm。

8.  Your web project will now have two forms, Login and WebDataForm, as shown in Figure 16-7. ![Image](img/9781430242604_Fig16-07.jpg)

    ***图 16-7。**展示两个 web 表单的项目*

9.  Now let’s add the functionality. Open `Login.aspx` in the Design view by selecting it, right-clicking, and choosing View Designer. It will open as shown in Figure 16-6. Double-click the Login button, which will open the blank template for the `btnLogin_click` event. Modify the `btnLogin_click` event to look like Listing 16-1.

    ***清单 16-1。**T4`Login.aspx.cs`*

    ```
    protected void btnLogin_Click(object sender, EventArgs e)
    {
        if (txtUserName.Text == "agarwal")
        {
    ```

## 它是如何工作的

首先，验证您是否有一个成功的日志。

`if (txtUserName.Text == "agarwal")`

一旦这个条件为真，您希望用户能够自动导航到`WebDataForm.aspx`。为此，您使用了ASP.NET的`Response`对象和它的`Redirect`函数，它接受你想重定向到的页面名称。

`Response.Redirect("WebDataForm.aspx");`

如果登录不正确，我们还会向用户显示一条错误消息。为了显示这个错误，我们使用了`Response`对象的`Write`方法，该方法获取您想要在页面上显示的字符串。

`Response.Write("Invalid User Name, please try again!");`

10. 构建项目并通过按`Ctrl+F5`运行应用程序。`Login.aspx`表单将出现在浏览器中。在提供的文本框中输入一个名称，然后单击登录按钮。如果您输入除Agarwal之外的任何其他字符串，您应该收到一个类似于图16-8所示的“Invalid User Name, please try again!”错误。
    ![Image](img/9781430242604_Fig16-08.jpg)
    **图 16-8。** 运行并测试登录表单

11. 理想情况下，输入Agarwal后，会被带到`WebDataForm.aspx`。但在我们尝试之前，让我们首先向`WebDataForm`表单添加功能。

## 使用中继器控制

`Repeater`控件是一个ASP.NET特定的控件；换句话说，它不存在于Windows窗体中。`Repeater`控件用作容器控件，它允许您创建自定义列表以在网页上显示数据。`Repeater`控件的另一个特性是它没有自己的内置呈现，这意味着web开发人员必须借助模板为`Repeater`控件提供布局。`Repeater`控件能够使用各种类型模板，如`ItemTemplate`、`HeaderTemplate`、`SeperatorTemplate`和`FooterTemplate`。

当网页加载`Repeater`控件时，`Repeater`控件遍历数据源中的数据行，并为找到的每条记录呈现数据。

与`ListBox`、`GridView`、`TextBox`等在前面章节中用于数据库的控件不同，`Repeater`控件没有默认外观；因此，它非常灵活和强大，可用于任何类型的列表，包括表格布局、逗号分隔的列表或XML格式的列表。

现在你已经有一半的应用准备好并开始工作了，如图16-8所示。下一个任务是向`WebDataForm`添加功能；为此，您将使用ASP.NET特定的数据控件称为`Repeater`控件，如前所述。

## 试试看：使用中继器控制

在本练习中，您将向web窗体添加一个`Repeater`控件，然后编写所需的功能，用数据库中的数据填充该控件。

1. 导航到解决方案资源管理器。右键单击`WebDataForm.aspx` web表单，选择视图设计器选项；这将在设计视图中打开`WebDataForm.aspx`页面，在这里您可以将控件拖放到web页面上。
2. 导航到工具箱，展开`Data`选项卡，然后将`Repeater`控件拖到`WebDataForm.aspx`，将其定位在表单的左上角。
3. 现在按`F4`打开属性窗口。选择`Repeater`控件，导航到属性窗口，并将`Id`属性设置为`RepData`。您的`WebDataForm`现在将如图16-9所示。
    ![Image](img/9781430242604_Fig16-09.jpg)
    **图 16-9。** 带有`Repeater`控件的`WebDataForm`的设计视图
4. 现在您需要将数据访问代码绑定到`WebDataForm`。像在Windows窗体应用中一样，双击`WebDataForm`的空白图面。这将打开`Page_Load`事件。
5. 修改`WebDataForm.aspx.cs`的`Page_Load`事件，使其如清单16-2所示。

    **清单 16-2。** `WebDataForm.aspx.cs`

    ```csharp
    using System.Data;
    using System.Data.SqlClient;

    protected void Page_Load(object sender, EventArgs e)
    {
        // Connection string
        string connString = @"server=.\sql2012;database=AdventureWorks;
                               Integrated Security=true";
        // Query
        string query = @" SELECT Title, BirthDate
                          FROM HumanResources.Employee";
        DataTable dt = new DataTable();
        try
        {
            SqlDataAdapter da = new SqlDataAdapter(query, connString);
            da.Fill(dt);
        }
        catch (Exception ex)
        {
            Response.Write(ex.Message.ToString());
        }
        // Populate Repeater control with data
        RepData.DataSource = dt;
        RepData.DataBind();
    }
    ```

6. 通过按`Ctrl+Shift+B`保存项目并构建代码。应该会成功构建。
7. 因为添加了数据访问代码，所以需要启用`Repeater`控件来访问这些数据。为此，您需要调整`WebDataForm`的HTML。
8. 关闭（如果已打开）`WebDataForm.aspx.cs`。转到解决方案资源管理器，右键单击`WebDataForm`，然后选择“查看标记”；您应该看到`WebDataForm.aspx`的HTML，如图16-10所示。
    ![Image](img/9781430242604_Fig16-10.jpg)
    **图 16-10。** web data form的标记视图
9. 修改`<body>` HTML代码段，使其如清单16-3所示。

    **清单 16-3。** `WebDataForm.aspx`的HTML代码

    ```html
    <body>
        <form id="form1" runat="server">
        <h3>HumanResources - Employee data</h3>
          <p>
          <asp:Repeater id="RepData" runat="server">
             <HeaderTemplate>
    ```

<table border=1>
  <tr>
    <td><b>Title</b></td>
    <td><b>BirthDate</b></td>
  </tr>
</HeaderTemplate>
<ItemTemplate>
  <tr>
    <td>
      <%# DataBinder.Eval(Container.DataItem, "Title") %>
    </td>
    <td>
      <%# DataBinder.Eval(Container.DataItem, "BirthDate") %>
    </td>
  </tr>
</ItemTemplate>
<FooterTemplate>
  </table>
</FooterTemplate>
</asp:Repeater>
<p>
</form>
</body>`

## 10. 保存项目，并按 Ctrl+Shift+B 构建项目。成功构建后，按 Ctrl+F5 运行 web 应用。

项目将加载`Login.aspx`，如图 16-8 所示，但这次你将输入正确的用户名 `agarwal`，它被硬编码在登录按钮的`if`条件中。输入用户名后，点击登录按钮；你将被重定向到`WebDataForm.aspx`，如图 16-11 所示。

![Image](img/9781430242604_Fig16-11.jpg)

图 16-11. 运行和测试 WebDataForm

### 它是如何工作的

首先，您必须向`WebDataForm.aspx.cs`添加数据访问代码，这将构建查询，然后加载数据表。

```
//Query
string query = @" SELECT  Title, BirthDate
                  FROM    HumanResources.Employee";
DataTable dt = new DataTable();
```

构建数据表后，使用这个`DataTable`对象填充`DataAdapter`对象。

```
try
{
    SqlDataAdapter da = new SqlDataAdapter(query, connString);
    da.Fill(dt);
}
```

接下来，用数据填充 Repeater 控件。

```
//Populate Repeater control with data
RepData.DataSource = dt;
RepData.DataBind();
```

### 总结

在这一章中，你学习了一些关于叫做 ASP.NET 的网络技术的基础知识。您还了解了可以在 Visual Studio 2012 中创建的各种类型的网站。您了解了如何处理 web 页面，然后使用数据访问代码和 Repeater 控件。在下一章，你将学习如何处理文本和二进制数据。