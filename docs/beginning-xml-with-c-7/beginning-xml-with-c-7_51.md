# 即便在编码阶段格外谨慎

即便在编码阶段格外谨慎，网站运行时仍可能出现错误。用户可能在页面 URL 中输入错误，尝试访问受限区域，网络故障也可能发生，等等。作为一种稳健的编程实践，你应该做好捕获所有此类意外错误的准备。为此，ASP.NET 允许你在`web.config`文件中指定所谓的自定义错误页面。这是通过使用`web.config`的`<customErrors>`元素来实现的。让我们看看具体怎么做。

在 Visual Studio 中创建一个新网站。在其中添加一个名为`Admin`的新文件夹。该文件夹应包含管理页面，且用户无权访问。添加表 12-3 中列出的五个 Web 窗体。

**表 12-3.** Web 窗体安排

| Web 窗体 | 文件夹 | 描述 |
| --- | --- | --- |
| `Default.aspx` | 根目录 | 网站的默认页面 |
| `FileNotFound.aspx` | 根目录 | 针对 HTTP 错误代码 404 显示的自定义错误页面 |
| `UnAuthorized.aspx` | 根目录 | 针对 HTTP 错误代码 403 显示的自定义错误页面 |
| `GlobalErrorPage.aspx` | 根目录 | 针对代码中或其他任何未处理的错误显示的自定义错误页面 |
| `Default.aspx` | `Admin` | 代表`Admin`文件夹的默认页面 |

现在设计根文件夹中的`Default.aspx`，使其外观如图 12-27 所示。

![A160895_2_En_12_Fig27_HTML.jpg](img/A160895_2_En_12_Fig27_HTML.jpg)

**图 12-27.** `Default.aspx`的设计

`Default.aspx`包含两个超链接控件，标题分别为**转到管理文件夹**和**转到不存在的文件**。将这些超链接控件的`NavigateUrl`属性分别设置为`∼/admin/default.aspx`和`∼/notexists.aspx`。请注意，我们故意将第二个超链接的`NavigateUrl`设置为一个不存在的文件。现在拖放一个`LinkButton`控件，并将其`Text`属性设置为**抛出异常**。在其`Click`事件处理程序中添加清单 12-28 所示的代码。

```
protected void LinkButton1_Click(object sender, EventArgs e)
{
    throw new Exception("Unexpected Error");
}
```

**清单 12-28.** 抛出一个异常

该代码简单地抛出一个新异常。由于这是一个未处理的异常，我们将有机会通过使用自定义错误页面来捕获它。现在，在`FileNotFound.aspx`、`UnAuthorized.aspx`和`GlobalErrorPage.aspx`上各添加一个`Label`控件和一个`HyperLink`控件。将`Label`控件的`Text`属性设置为友好的错误消息。将`HyperLink`指向`Default.aspx`，以便用户可以轻松导航回主页。

在`Admin/Default.aspx` Web 窗体的`Page_Load`事件中添加清单 12-29 所示的代码。

```
protected void Page_Load(object sender, EventArgs e)
{
    throw new HttpException(403, "Unauthorized");
}
```

**清单 12-29.** 抛出一个`HttpException`

该代码引发一个状态码为 403 且带有字符串消息的`HttpException`。`HttpException`类代表一个 HTTP 特定的异常。通过这种方式，我们触发了一个状态码为 403（未授权访问）的异常。

现在在 IDE 中打开`web.config`，并在`<system.web>`部分下添加清单 12-30 所示的标记。

```
<customErrors mode="On" defaultRedirect="GlobalErrorPage.aspx">
    <error statusCode="403" redirect="UnAuthorized.aspx"/>
    <error statusCode="404" redirect="FileNotFound.aspx"/>
</customErrors>
```

**清单 12-30.** 指定自定义错误页面

`<customErrors>`部分允许你为网站指定自定义错误页面。`mode`属性有三个可能的值：

*   如果`mode`为`On`，则为所有浏览网站的机器启用自定义错误页面。
*   如果`mode`为`Off`，则为所有机器禁用自定义错误页面。
*   如果`mode`为`RemoteOnly`，则仅为浏览网站的远程机器启用自定义错误，但对本地浏览器关闭。

在开发过程中，你的 Web 服务器和浏览器通常运行在同一台机器上，因此应将模式设置为`On`。

`defaultRedirect`属性指向一个网页，当发生任何应用程序范围的未处理错误时，将显示该页面。

`<customErrors>`部分可以包含多个`<error>`标签。`<error>`标签的`statusCode`属性指定 Web 服务器级别的 HTTP 错误代码。`redirect`属性指定在发生该错误时要显示的网页。在我们的示例中，我们配置了两个自定义错误页面：一个用于状态码 403（`UnAuthorized.aspx`），另一个用于状态码 404（`FileNotFound.aspx`）。

现在运行`Default.aspx`，并逐一单击所有三个链接。你会注意到，这次 ASP.NET 没有显示默认错误页面，而是显示了`web.config`中指定的自定义错误页面。图 12-28 显示了网站的一个示例运行。

![A160895_2_En_12_Fig28_HTML.jpg](img/A160895_2_En_12_Fig28_HTML.jpg)

**图 12-28.** 状态码 403 的自定义错误页面

