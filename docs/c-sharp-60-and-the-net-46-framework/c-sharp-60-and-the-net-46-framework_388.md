# 简单状态页面的用户界面

设置按钮（名为 `btnSetCar`）的服务器端 `Click` 事件处理程序允许用户将 `string` 成员变量赋值为 `TextBox`（名为 `txtFavCar`）中的值，代码如下：

```
protected void btnSetCar_Click(object sender, EventArgs e) {
  // 将喜爱的汽车存入成员变量。
  userFavoriteCar = txtFavCar.Text;
}
```

获取按钮（`btnGetCar`）的 `Click` 事件处理程序会在页面的 `Label` 控件（`lblFavCar`）中显示成员变量的当前值，如下所示：

```
protected void btnGetCar_Click(object sender, EventArgs e) {
  // 显示成员变量的值。
  lblFavCar.Text = userFavoriteCar;
}
```

如果你正在构建一个 Windows GUI 应用程序，你可能会理所当然地认为，一旦用户设置了初始值，该值将在桌面应用程序的整个生命周期内被记住。遗憾的是，当你运行这个 Web 应用程序时，你会发现每次回发到 Web 服务器（通过单击任一按钮）时，`userFavoriteCar` 字符串变量的值都会重置为初始值“Yugo”。因此，`Label` 的文本始终固定不变。

再次强调，鉴于 HTTP 在发送 HTTP 响应后不知道如何自动记住数据，因此 `Page` 对象几乎会立即被销毁。结果，当客户端回发到 `*.aspx` 文件时，会构造一个新的 `Page` 对象，该对象将重置所有页面级成员变量。这显然是一个重大问题。想象一下，如果每次回发到 Web 服务器时，你之前输入的所有信息（例如你想购买的商品）都被丢弃，那么在线购物将变得毫无用处。当你想要记住有关登录到你网站的用户的信息时，你需要使用各种状态管理技术。

![图片](img/image01664.jpeg) **注意** 这个问题绝不仅限于 ASP.NET。Java Web 应用程序、CGI 应用程序、经典 ASP 应用程序和 PHP 应用程序都必须应对状态管理这个棘手的问题。

为了在回发之间记住 `userFavoriteCar` 字符串类型的值，一种方法是将该字符串类型的值存储在*会话变量*中。你将在后续页面中详细了解会话状态。不过，为了完整起见，以下是当前页面所需的更新（请注意，你不再使用私有的 `string` 成员变量，因此可以随意注释掉或完全删除其定义）：

```
public partial class _Default : System.Web.UI.Page {
  // 状态数据？
  // private string userFavoriteCar = "Yugo";

  protected void Page_Load(object sender, EventArgs e)
  {
  }

  protected void btnSetCar_Click(object sender, EventArgs e)
  {
    // 将要记住的值存储在会话变量中。
    Session["UserFavCar"] = txtFavCar.Text;
  }

  protected void btnGetCar_Click(object sender, EventArgs e)
  {
    // 获取会话变量的值。
    lblFavCar.Text = (string)Session["UserFavCar"];
  }
}
```

现在，如果你运行该应用程序，由于通过继承的 `Session` 属性间接操作的 `HttpSessionState` 对象，你喜爱的汽车的值将在回发之间得以保留。会话数据（本章稍后将更详细地介绍）只是在你的网站中“记住”信息的一种方式。在接下来的几页中，你将了解 ASP.NET 支持的每个主要选项。

![图片](img/image01664.jpeg) **源代码** SimpleStateExample 网站包含在第 33 章子目录中。

