# 服务配置与消费指南

## 服务配置

来自`<services>`部分的每个服务都通过`<service>`部分进行配置：

*   `name`属性指定服务类型的完全限定名称（在我们的例子中是`EmployeeWCFService.EmployeeManager`）。
*   `behaviorConfiguration`属性指向在`<serviceBehaviors>`部分中定义的服务行为名称。
*   `<endpoint>`元素详细说明服务可用的一个或多个端点。
*   `<endpoint>`元素的`address`属性指定服务的地址。
*   `binding`属性指定用于通信的协议。两种常用的绑定是用于 TCP 的`net.tcp`和用于 HTTP 的`basicHttpBinding`。还提供了其他几种绑定，例如`netMsmqBinding`、`netNamedPipeBinding`等。
*   最后，`contract`属性指定提供服务契约的接口的完全限定名称（在我们的例子中是`IEmployeeManager`）。

在我们的示例中，我们为基于 HTTP 的通信创建了一个端点。

`<serviceBehaviors>`部分包含一个或多个`<behavior>`元素：

*   `<behavior>`元素的`name`属性指定该行为的名称。此名称用于`<service>`元素的`behaviorConfiguration`属性。
*   `<serviceMetadata>`元素指示可以通过使用 HTTP `GET`请求来检索服务的元数据。您会发现此功能类似于 Web 服务，您可以通过查询字符串（即`GET`请求）检索 WSDL。

## 托管服务

现在打开控制台应用程序的`Main()`方法，并输入清单 10-5 中所示的代码。

```csharp
static void Main(string[] args)
{
try
{
Type t = typeof(EmployeeManager);
Uri http = new Uri("http://localhost:8000/EmployeeWCFService");
ServiceHost host = new ServiceHost(t, tcp, http);
host.Open();
Console.WriteLine("Employee Manager Service Published.");
Console.ReadLine();
host.Close();
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
Console.ReadLine();
}
}
```
*清单 10-5. 托管 WCF 服务*

该代码通过使用`typeof()`表达式检索服务类型类的`Type`。然后，它创建一个指向要发布服务的基于 HTTP 的 URL 的`Uri`类实例。请注意端口号如何设置为 8000。您可以使用任何端口号，但需确保它未被任何其他应用程序使用且未被网络阻止。

然后创建`ServiceHost`类的实例。`ServiceHost`类通过在指定的 URI 上发布服务类型来托管服务。请注意，`ServiceHost`类的构造函数接受一个 URI 参数数组。在我们的示例中，我们传递了两个，但如果您愿意，可以传递更多。以下构造函数签名将使其清晰：

```csharp
public ServiceHost (Type serviceType, params Uri[] baseAddresses)
{
...
}
```

然后调用`ServiceHost`类的`Open()`方法。此方法实际上根据配置信息托管服务。只要宿主应用程序处于活动状态，服务就会保持发布状态。这就是调用`Console`类的`ReadLine()`方法的原因。它使应用程序保持活动状态，直到用户按下 Enter 键。最后，调用`ServiceHost`类的`Close()`方法。这样就完成了宿主应用程序。

> **注意**：在开发过程中，您也可以使用 Visual Studio 内置的 WCF 服务主机，完全跳过宿主应用程序。但是，为了清楚理解所涉及的所有步骤，我们在此示例中不会使用内置主机。

## 消费服务

在本节中，您将创建一个消费我们之前创建的`EmployeeWCFService`的客户端应用程序。首先，您需要创建一个名为`EmployeeWCFServiceClient`的 Windows 应用程序，如图 10-5 所示。

![A160895_2_En_10_Fig5_HTML.jpg](img/A160895_2_En_10_Fig5_HTML.jpg)
*图 10-5. 消费 WCF 服务的客户端*

该应用程序包含一个包含所有员工列表的列表框。单击特定员工将在下方的文本框中显示其详细信息。您可以更改诸如名字、姓氏、家庭电话和备注等详细信息。单击“更新”按钮将更改保存到数据库。还会使用标签向用户显示成功消息。

在消费服务之前，您应该为其创建一个代理。运行您之前开发的宿主应用程序（确保在 Visual Studio 外部运行该应用程序，以便您可以完成下一步）。然后右键单击客户端应用程序项目，然后选择“添加服务引用”菜单选项。这将打开一个对话框，如图 10-6 所示。

![A160895_2_En_10_Fig6_HTML.jpg](img/A160895_2_En_10_Fig6_HTML.jpg)
*图 10-6. 添加服务引用*

输入 WCF 服务的 HTTP 端点地址（即`http://localhost:8000/EmployeeWCFService`），并将`EmployeeWCFServiceReference`作为代理类的命名空间名称。

这将为服务创建一个服务引用。添加到项目的所有服务引用都列在解决方案资源管理器中，如图 10-7 所示。

![A160895_2_En_10_Fig7_HTML.jpg](img/A160895_2_En_10_Fig7_HTML.jpg)
*图 10-7. 解决方案资源管理器中显示的服务引用*

添加服务引用还会在客户端的应用程序配置文件中添加一些标记。现在您可以从客户端代码调用服务。清单 10-6 显示了窗体的`Load`事件处理程序。

```csharp
private string endPoint = "BasicHttpBinding_IEmployeeManager";
private void Form1_Load(object sender, EventArgs e)
{
EmployeeManagerClient proxy = new EmployeeManagerClient(endPoint);
EmployeeDataContract[] data = proxy.SelectAll();
foreach(EmployeeDataContract emp in data)
{
comboBox1.Items.Add(emp.EmployeeID);
}
proxy.Close();
}
```
*清单 10-6. 检索员工列表*

该代码声明了一个局部变量`endPoint`来存储服务端点的名称。您可以从客户端的应用程序配置文件中找出端点配置名称。

然后，该代码创建代理类的新实例。请注意代理类如何命名为`XXXXClient`（在我们的例子中是`EmployeeManagerClient`），其中`XXXX`是原始服务类的名称。在代理类的构造函数中，您传递所需的端点配置名称。

然后，该代码调用代理对象上的`SelectAll()`方法来检索所有员工的详细信息。请注意，在代理上调用的`SelectAll()`方法返回一个`EmployeeDataContract`对象数组。然后，`foreach`循环将`EmployeeIDs`填充到组合框中。最后，通过调用代理的`Close()`方法来关闭底层通信通道。

当用户单击组合框中列出的任何员工时，该员工的详细信息将显示在其他文本框中。这是在组合框的`SelectedIndexChanged`事件处理程序中完成的（参见清单 10-7）。



```csharp
private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    EmployeeManagerClient proxy = new EmployeeManagerClient(endPoint);
    EmployeeDataContract data = proxy.SelectByID((int)comboBox1.SelectedItem);
    textBox1.Text = data.FirstName;
    textBox2.Text = data.LastName;
    textBox3.Text = data.HomePhone;
    textBox4.Text = data.Notes;
    label6.Text = "";
    proxy.Close();
}
```
*代码清单 10-7. 检索员工详细信息*

这段代码与你之前看到的非常相似。这次，它通过传递选定的 `EmployeeID` 来调用代理上的 `SelectByID()` 方法。`SelectByID()` 方法返回一个填充了所需详细信息的 `EmployeeDataContract` 对象。然后，`EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes` 等详细信息会显示在相应的文本框中。

一旦员工的详细信息显示在文本框中，你就可以修改它们，然后单击“更新”按钮将其保存到数据库。更新按钮的 `Click` 事件处理程序如代码清单 10-8 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    EmployeeManagerClient proxy = new EmployeeManagerClient(endPoint);
    EmployeeDataContract data = new EmployeeDataContract();
    data.EmployeeID = (int)comboBox1.SelectedItem;
    data.FirstName = textBox1.Text;
    data.LastName = textBox2.Text;
    data.HomePhone = textBox3.Text;
    data.Notes = textBox4.Text;
    label6.Text = proxy.Update(data);
    proxy.Close();
}
```
*代码清单 10-8. 将修改保存到数据库*

这段代码很直接——它像之前一样创建了一个代理对象。这次，它还创建了一个新的 `EmployeeDataContract` 对象，并用修改后的员工详细信息填充它。然后调用代理的 `Update()` 方法，尝试将更改保存到数据库。一个标签控件会显示 `Update()` 方法返回的成功消息。

## 测试宿主和客户端

现在你已经编写了所有三个部分（服务、宿主和客户端），让我们来测试它们。首先，编译解决方案中的所有项目。然后运行宿主控制台应用程序。如果一切顺利，你应该会看到一个类似图 10-8 所示的命令提示符。

![A160895_2_En_10_Fig8_HTML.jpg](img/A160895_2_En_10_Fig8_HTML.jpg)

*图 10-8. 运行宿主应用程序*

接下来，打开浏览器并在地址栏中输入服务终结点的 URL（`http://localhost:8000/EmployeeWCFService`）。你应该会得到一个类似图 10-9 所示的网页。

![A160895_2_En_10_Fig9_HTML.jpg](img/A160895_2_En_10_Fig9_HTML.jpg)

*图 10-9. 测试服务是否正确托管*

如果你看到这个页面，说明服务已正确托管。点击网页顶部指定的 URL，你应该会看到服务的 WSDL，如图 10-10 所示。

![A160895_2_En_10_Fig10_HTML.jpg](img/A160895_2_En_10_Fig10_HTML.jpg)

*图 10-10. 服务的 WSDL*

你会发现这种机制与 Web 服务非常相似，在 Web 服务中，你只需指定 `wsdl` 查询字符串参数即可检索 Web 服务的 WSDL。

现在运行客户端应用程序，你应该会看到组合框中填充了所有员工的列表。点击单个员工姓名，他们的详细信息将显示在各个文本框中。还要测试一下，点击“更新”按钮后，对员工详细信息的修改是否保存到了数据库中。

## 在 IIS 中托管 WCF 服务

在前面的示例中，我们使用控制台应用程序来托管服务。但是，你也可以使用 IIS（或 Visual Studio 开发 Web 服务器）来托管 WCF 服务。这样，当 IIS 应用程序启动时，你的服务会自动启动，并且你的服务也能获得 IIS 的所有安全特性。

首先，向当前解决方案添加一个新的 ASP.NET Web 应用程序项目（见图 10-11）。

![A160895_2_En_10_Fig11_HTML.jpg](img/A160895_2_En_10_Fig11_HTML.jpg)

*图 10-11. 添加一个新的 ASP.NET Web 应用程序*

创建项目时，选择“空”项目模板，如图 10-12 所示。

![A160895_2_En_10_Fig12_HTML.jpg](img/A160895_2_En_10_Fig12_HTML.jpg)

*图 10-12. 基于空模板的项目*

这样，你将得到一个只包含基本项目项（如 `web.config`）的项目。接下来，像之前示例中那样，添加对 `EmployeeWCFService` 程序集的引用。现在，使用“添加新项”对话框向项目添加一个新的 WCF 服务（见图 10-13）。

![A160895_2_En_10_Fig13_HTML.jpg](img/A160895_2_En_10_Fig13_HTML.jpg)

*图 10-13. 添加一个新的 WCF 服务*

这将向项目添加一个新的 `.svc` 文件及其代码隐藏文件。`.svc` 文件包含有关所公开的 WCF 服务的信息。你可以删除代码隐藏文件，因为我们的服务已经打包在一个程序集中。

然后，在 Visual Studio 文本编辑器中打开 `EmployeeManager.svc` 文件。你会发现 `.svc` 文件包含 `@ServiceHost` 指令。按代码清单 10-9 所示修改此指令。

```
代码清单 10-9. 添加 ServiceHost 指令
```

`@ServiceHost` 指令表明该文件是一个 WCF 服务宿主。`Service` 属性指定了服务类型的完全限定名称。现在，向网站添加一个 `web.config` 文件，并输入代码清单 10-10 中所示的标记。

```
代码清单 10-10. 配置宿主
```

这基本上与你为控制台宿主指定的标记相同。唯一的区别是 `<endpoint>` 元素的 `address` 属性是一个空字符串。这是因为对于 IIS 托管的服务，地址与托管服务的 `.svc` 文件的 URI 相同。

要访问托管在 IIS 中的 `EmployeeService`，终结点 URL 将是 `http://localhost:49303/EmployeeManager.svc`（请将端口号改为你自己的）。请注意，该 URL 指向 `.svc` 文件。你还可以附加 `wsdl` 查询字符串参数来提取其 WSDL。图 10-14 显示了在浏览器中运行 `.svc` 文件的示例。

![A160895_2_En_10_Fig14_HTML.jpg](img/A160895_2_En_10_Fig14_HTML.jpg)

*图 10-14. 在浏览器中导航到 .svc 文件*

你可以将此 URL 提供给代理生成器，代理将为你生成。代理创建和调用服务的整体过程与前面的示例相同。

## 理解 XML 在 WCF 服务中的作用

根据你目前所学的内容，很明显 WCF 使用 XML 来配置服务的各个部分。然而，事情远不止如此。

在你刚刚开发的前一个示例中，来自 `EmployeeManager` 服务的员工数据神奇地出现在客户端应用程序中。但是，这是如何发生的呢？数据是如何在网络上发送的呢？就基本 HTTP 绑定而言，数据作为 SOAP 消息在网络上序列化。这意味着以 SOAP 信封形式的 XML 数据被发送到客户端。

> **注意：** 基于 SOAP 的通信由于其庞大的特性可能会导致性能损失。然而，当互操作性对你的应用程序更重要时，SOAP 是一个自然的选择。WCF 还允许你通过 TCP 使用二进制通信。这种通信可以为你的应用程序带来性能优势。这些细节的讨论超出了本书的范围。

为了理解刚才所说的内容，请转到 `EmployeeWCFService` 项目并按 F5。这样做将打开 WCF 测试客户端，如图 10-15 所示。

![A160895_2_En_10_Fig15_HTML.jpg](img/A160895_2_En_10_Fig15_HTML.jpg)

*图 10-15. 在 WCF 测试客户端中观察消息*



