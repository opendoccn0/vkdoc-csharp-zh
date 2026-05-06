# 演示视图状态

首先，创建一个名为 ViewStateApp 的新空网站，并插入一个名为 `Default.aspx` 的新 Web 窗体。右键单击项目名称，然后选择管理 NuGet 包。添加 `Microsoft.CodeDom.Providers.DotNetCompilerPlatform` NuGet 包，它为你的网站提供 C# 6 功能。在你的 `*.aspx` 页面上，添加一个名为 `myListBox` 的 ASP.NET `ListBox` Web 控件和一个名为 `btnPostback` 的 `Button` 控件。

![图片](img/image01664.jpeg) **注意** 对于本章中的所有示例，你需要添加 `Microsoft.CodeDom.Providers.DotNetCompilerPlatform` NuGet 包以支持 C# 6 功能。

现在，使用 Visual Studio 属性窗口，访问 `Items` 属性，并使用关联的对话框向 `ListBox` 添加四个 `ListItem`。生成的标记应如下所示：

```
<asp:ListBox ID="myListBox" runat="server">
  <asp:ListItem>项目一</asp:ListItem>
  <asp:ListItem>项目二</asp:ListItem>
  <asp:ListItem>项目三</asp:ListItem>
  <asp:ListItem>项目四</asp:ListItem>
</asp:ListBox>
```

请注意，你直接在 `*.aspx` 文件中硬编码了 `ListBox` 中的项目。如你所知，ASP.NET Web 窗体中的所有 `<asp:>` 定义在最终 HTTP 响应之前都会自动呈现回其 HTML 表示形式（前提是它们具有 `runat="server"` 属性）。

`<%@Page%>` 指令有一个可选属性 `EnableViewState`，默认情况下设置为 `true`。要禁用此行为，只需按如下方式更新 `<%@Page%>` 指令：

```
<%@ Page Language="C#" AutoEventWireup="true"
         CodeFile="Default.aspx.cs" Inherits="_Default"
         EnableViewState ="false" %>
```

那么，禁用视图状态到底意味着什么？答案是，这取决于具体情况。根据前面对该术语的定义，你可能会认为，如果为 `*.aspx` 文件禁用了视图状态，那么 `ListBox` 中的值在回发到 Web 服务器时将不会被记住。



然而，如果你直接按原样运行这个应用程序，你可能会惊讶地发现，无论你向页面回传多少次，`ListBox` 中的信息都会被保留。实际上，如果你检查返回给浏览器的 HTML 源代码（在浏览器中右键点击页面并选择“查看源代码”），你可能会更惊讶地发现隐藏的 `__VIEWSTATE` 字段*仍然存在*。

```
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" 
       value="/wEPDwUKLTM4MTM2MDM4NGRkqGC6gjEV25JnddkJiRmoIc10SIA=" />
```

然而，假设你的 `ListBox` 是在代码隐藏文件中动态填充的，而不是在 HTML `<form>` 定义中。首先，从当前的 `*.aspx` 文件中移除 `<asp:ListItem>` 声明。

```
<asp:ListBox ID="myListBox" runat="server"> </asp:ListBox>
```

接下来，在代码隐藏文件的 `Load` 事件处理程序中填充列表项，如下所示：

```
protected void Page_Load(object sender, EventArgs e) {
  if (!IsPostBack)
  {
    // 动态填充 ListBox！
    myListBox.Items.Add("项目一");
    myListBox.Items.Add("项目二");
    myListBox.Items.Add("项目三");
    myListBox.Items.Add("项目四");
  }
}
```

如果你回传这个更新后的页面，你会发现浏览器第一次请求页面时，`ListBox` 中的值存在且正确。然而，在回传后，`ListBox` 突然变空了。ASP.NET 视图状态的第一条规则是：只有当控件值是通过代码动态生成时，其效果才会体现。如果你在 `*.aspx` 文件的 `<form>` 标签中硬编码值，那么这些项的状态在回传过程中始终会被记住（即使你对某个页面将 `EnableViewState` 设置为 `false`）。

如果为整个 `*.aspx` 文件禁用视图状态的想法显得有点过于激进，那么请注意，`System.Web.UI.Control` 基类的每个派生类都继承了 `EnableViewState` 属性，这使得逐个控件地禁用视图状态变得非常简单。

```
<asp:GridView id="myHugeDynamicallyFilledGridOfData" runat="server"
 EnableViewState="false"> </asp:GridView>
```

![Image](img/image01664.jpeg) **注意** 从 .NET 4.0 开始，大型视图状态数据值会被自动压缩，以帮助减小这个隐藏表单字段的大小。

## 添加自定义视图状态数据

除了 `EnableViewState` 属性之外，`System.Web.UI.Control` 基类还提供了一个名为 `ViewState` 的受保护属性。在底层，这个属性提供了对 `System.Web.UI.StateBag` 类型的访问，该类型代表了 `__VIEWSTATE` 字段中包含的所有数据。使用 `StateBag` 类型的索引器，你可以通过一组名称/值对将自定义信息嵌入到隐藏的 `VIEWSTATE` 表单字段中。下面是一个简单的例子：

```
protected void btnAddToVS_Click(object sender, EventArgs e) {
  ViewState["CustomViewStateItem"] = "一些用户数据";
  lblVSValue.Text = (string)ViewState["CustomViewStateItem"];
}
```

由于 `System.Web.UI.StateBag` 类型被设计为对 `System.Object` 类型进行操作，当你想要访问某个键的值时，应该显式地将其转换为正确的底层数据类型（在本例中为 `System.String`）。但请注意，放置在 `__VIEWSTATE` 字段中的值不能是任意对象。具体来说，唯一有效的类型是 `String`、`Integer`、`Boolean`、`ArrayList`、`Hashtable` 或这些类型的数组。

因此，鉴于 `*.aspx` 页面可以将自定义信息片段插入到 `__VIEWSTATE` 字符串中，下一个合乎逻辑的步骤是弄清楚何时需要这样做。大多数情况下，自定义视图状态数据最适合用于特定于用户的偏好设置。例如，你可以建立视图状态数据来指定用户希望如何查看 `GridView` 的 UI（例如排序顺序）。

然而，视图状态数据并不适合存储完整的用户数据，例如购物车中的商品或缓存的 `DataSet`。当你需要存储这类复杂信息时，必须使用会话或应用程序数据。但在讨论这一点之前，你需要了解 `Global.asax` 文件的作用。

![Image](img/image01664.jpeg) **源代码** ViewStateApp 网站包含在第 33 章子目录中。

## Global.asax 文件的作用

至此，一个 ASP.NET 应用程序可能看起来只不过是一组 `.aspx` 文件及其各自的 Web 控件。虽然你可以通过简单地链接一组相关的网页来构建一个 Web 应用程序，但你很可能需要一种与整个 Web 应用程序交互的方式。为此，ASP.NET 应用程序可以选择通过 WebSite ![image](img/image01665.jpeg) 添加新项菜单选项（如图 33-2 所示）来包含一个可选的 `Global.asax` 文件。（注意，你正在选择全局应用程序类图标。）

![9781484213339_Fig33-02.jpg](img/image02055.jpeg)

图 33-2. `Global.asax` 文件

简而言之，`Global.asax` 几乎是在 ASP.NET 世界中你能得到的最接近传统可双击的 `*.exe` 文件的东西，这意味着这种类型代表了网站本身的运行时行为。当你将一个 `Global.asax` 文件插入到 Web 项目中时，你会看到它只不过是一个包含一组事件处理程序的 `<script>` 块，如下所示：

```
<%@ Application Language="C#" %>

<script runat="server">
  void Application_Start(object sender, EventArgs e)
  {
    // 应用程序启动时运行的代码。
  }

  void Application_End(object sender, EventArgs e)
  {
    // 应用程序关闭时运行的代码。
  }

  void Application_Error(object sender, EventArgs e)
  {
    // 发生未处理错误时运行的代码。
  }
  void Session_Start(object sender, EventArgs e)
  {
    // 新会话启动时运行的代码。
  }
  void Session_End(object sender, EventArgs e)
  {
    // 会话结束时运行的代码。
    // 注意：仅当 web.config 文件中的 sessionstate mode
    // 设置为 InProc 时，才会引发 Session_End 事件。如果会话模式设置为
    // StateServer 或 SQLServer，则不会引发该事件。
  }
</script>
```

然而，外表可能具有欺骗性。在运行时，这个 `<script>` 块中的代码会被组装成一个派生自 `System.Web.HttpApplication` 的类类型。因此，在任何提供的事件处理程序中，你可以通过 `this` 或 `base` 关键字访问父类成员。

如前所述，`Global.asax` 内部定义的事件处理程序允许你与应用程序级别（和会话级别）的事件进行交互。表 33-1 记录了每个成员的作用。

表 33-1. `System.Web` 命名空间的核心类型

| 事件处理程序 | 含义 |
| --- | --- |
| `Application_Start()` | 此事件处理程序在 Web 应用程序首次启动时被调用。因此，此事件在 Web 应用程序的整个生命周期中只会触发一次。它是定义整个 Web 应用程序中使用的应用程序级别数据的理想位置。 |
| `Application_End()` | 此事件处理程序在应用程序关闭时被调用。当最后一个用户超时或你通过 IIS 手动关闭应用程序时，会发生此情况。 |
| `Session_Start()` | 此事件处理程序在新用户访问你的应用程序时触发。在这里，你可以建立任何你想要在回传过程中保留的特定于用户的数据点。 |
| `Session_End()` | 此事件处理程序在用户会话终止时触发（通常通过预定义的超时）。 |
| `Application_Error()` | 这是一个全局错误处理程序，当 Web 应用程序抛出未处理的异常时会被调用。 |



