# 为 Web 服务创建代理

要使用 Visual Studio 为 Web 服务创建代理，你必须首先创建客户端应用程序，因为代理始终驻留在客户端。虽然任何类型的应用程序都可以充当 Web 服务的客户端，但作为示例，我们将创建一个使用 `EmployeeManager` Web 服务的 Windows Forms 应用程序。

向当前 Visual Studio 解决方案添加一个新的 Windows Forms 项目。在解决方案资源管理器中，右键单击此项目的 `References` 文件夹，然后选择“添加服务引用”快捷菜单选项（见图 9-15）。

![A160895_2_En_9_Fig15_HTML.jpg](img/A160895_2_En_9_Fig15_HTML.jpg)

图 9-15. 添加服务引用菜单选项

执行此操作将打开“添加服务引用”对话框，如图 9-16 所示。

![A160895_2_En_9_Fig16_HTML.jpg](img/A160895_2_En_9_Fig16_HTML.jpg)

图 9-16. 添加服务引用对话框

单击“发现”按钮将列出“服务”部分下的所有服务（包括 `EmployeeManager.asmx`）。选择 `EmployeeManager.asmx` 将在“地址”区域显示其 URL。如果你的服务在解决方案外部，你需要在此处手动输入其 URL。

“命名空间”文本框允许你为正在生成的代理类指定一个命名空间名称。在此文本框中输入 `EmployeeManagerReference`，然后单击“确定”按钮。这将为你的 Web 服务生成一个“WCF 风格”的代理，并将其放置在 `Service References` 文件夹下（见图 9-17）。

![A160895_2_En_9_Fig17_HTML.jpg](img/A160895_2_En_9_Fig17_HTML.jpg)

图 9-17. `EmployeeManagerReference` 被放置在 `Service References` 文件夹内

还有一种通过相同的“添加服务引用”选项生成代理的替代方法——使用 Web 引用。让我们看看它是如何工作的。打开同一个“添加服务引用”对话框。对话框底部有一个“高级”按钮。单击它会打开“服务引用设置”对话框，如图 9-18 所示。

![A160895_2_En_9_Fig18_HTML.jpg](img/A160895_2_En_9_Fig18_HTML.jpg)

图 9-18. 服务引用设置对话框

此对话框底部（在“兼容性”部分下）有一个“添加 Web 引用”按钮。单击它会打开另一个对话框——“添加 Web 引用”（见图 9-19）。

![A160895_2_En_9_Fig19_HTML.jpg](img/A160895_2_En_9_Fig19_HTML.jpg)

图 9-19. 使用“添加 Web 引用”对话框生成代理

你可以导航到 `EmployeeManager` Web 服务，指定一个 Web 引用名称（命名空间名称），然后单击“添加引用”按钮。Web 引用存储在 `Web References` 文件夹下。需要注意的是，Web 引用是一种较旧的生成代理的方式。仅当需要向后兼容时才应使用它。

无论您是通过服务引用还是 Web 引用生成代理，都可以通过在解决方案资源管理器中右键单击代理，然后分别选择`更新服务引用`或`更新 Web 引用`快捷菜单选项来更新代理。另请注意，生成代理还会在应用程序的配置文件中添加某些标记。除非您确定所做的更改，否则不应篡改此配置。

## 创建调用 Web 方法的窗体

为了演示如何调用 Web 方法，您需要创建一个窗体，用于在`Employees`表中添加、修改和删除员工。该窗体应如图 9-20 所示。

![A160895_2_En_9_Fig20_HTML.jpg](img/A160895_2_En_9_Fig20_HTML.jpg)

图 9-20. 调用 Web 方法的应用程序

该窗体在下拉列表中显示现有`EmployeeID`的列表。如果您从下拉列表中选择一个`EmployeeID`，其详细信息（如名字、姓氏、家庭电话和备注）将显示在相应的文本框中。然后，您可以修改详细信息并单击`更新`按钮，或者通过单击`删除`按钮删除该员工。要添加新员工，您需要在相应字段中填写详细信息（`EmployeeID`是标识列，因此将由数据库自动生成）。单击`插入`按钮会将新员工详细信息保存到数据库中。Web 方法返回的成功消息将显示在按钮下方的标签中。

下拉列表在窗体的`Load`事件中填充现有`EmployeeID`的列表。清单 9-14 展示了如何实现这一点。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    EmployeeManagerSoapClient proxy = new EmployeeManagerSoapClient();
    Employee[] data = proxy.SelectAll();
    foreach(Employee emp in data)
    {
        comboBox1.Items.Add(emp.EmployeeID);
    }
}
```

清单 9-14. 在下拉列表中填充 EmployeeID

该代码创建了代理类 `EmployeeManagerSoapClient` 的一个实例。此类（以及客户端应用程序中的 `Employee` 类）来自 `EmployeeWebServiceClient.EmployeeManagerReference` 命名空间，因此在使用此类之前需要导入该命名空间。请注意，我们讨论了两种生成代理的方式。此处代码使用“WCF 风格”的代理来调用 Web 服务。生成的代理类的名称是通过将 `SoapClient` 附加到原始 Web 服务类（`EmployeeManager`）的末尾形成的。

然后，代码调用代理上的 `SelectAll()` 方法。Web 服务的 `SelectAll()` 方法返回一个 `Employee` 对象的 `List`。该列表在客户端代码中作为数组接收。您可以在生成代理时（在“高级设置”对话框中）微调此行为。此处我们将坚持使用默认设置，因为它们足以演示 Web 服务的功能。一个 `foreach` 循环遍历该数组，并用所有 `EmployeeID` 值填充下拉列表。

选择 `EmployeeID` 后，其详细信息将填充到其他文本框中。这是通过调用 `SelectByID()` Web 方法，在下拉列表的 `SelectedIndexChanged` 事件中完成的（参见清单 9-15）。

```csharp
private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    EmployeeManagerSoapClient proxy = new EmployeeManagerSoapClient();
    Employee data = proxy.SelectByID((int)comboBox1.SelectedItem);
    textBox1.Text = data.FirstName;
    textBox2.Text = data.LastName;
    textBox3.Text = data.HomePhone;
    textBox4.Text = data.Notes;
    label6.Text = "";
}
```

清单 9-15. 调用 `SelectByID()` Web 方法

该代码像之前一样创建了一个代理对象。然后，它通过传递选定的 `EmployeeID` 来调用代理上的 `SelectByID()` 方法。`SelectByID()` 方法返回一个 `Employee` 对象。员工的详细信息（如 `FirstName`、`LastName`、`HomePhone` 和 `Notes`）将填充到相应的文本框中。

要添加新员工，您需要用相应的值填充所有文本框，然后单击`插入`按钮。`插入`按钮的 `Click` 事件处理程序随后会调用 `Insert()` Web 方法。如清单 9-16 所示。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    EmployeeManagerSoapClient proxy = new EmployeeManagerSoapClient();
    Employee data = new Employee();
    data.FirstName = textBox1.Text;
    data.LastName = textBox2.Text;
    data.HomePhone = textBox3.Text;
    data.Notes = textBox4.Text;
    label6.Text = proxy.Insert(data);
}
```

清单 9-16. 调用 `Insert()` Web 方法

该代码创建了一个代理对象和一个新的`Employee`对象。此`Employee`对象表示要添加到数据库中的新员工。诸如`FirstName`、`LastName`、`HomePhone`和`Notes`等属性被设置为相应文本框中输入的值。最后，调用代理上的`Insert()`方法来添加员工。`Insert()`方法返回一条成功消息（假设没有异常），该消息随后显示在`Label`中。

要修改员工详细信息，您需要从下拉列表中选择`EmployeeID`，然后更改文本框中的值。添加更改后，单击“更新”按钮会尝试通过调用`Update()` Web 方法来保存修改后的详细信息。如清单 9-17 所示。

```
private void button1_Click(object sender, EventArgs e)
{
    EmployeeManagerSoapClient proxy = new EmployeeManagerSoapClient();
    Employee data = new Employee();
    data.EmployeeID = (int)comboBox1.SelectedItem;
    data.FirstName = textBox1.Text;
    data.LastName = textBox2.Text;
    data.HomePhone = textBox3.Text;
    data.Notes = textBox4.Text;
    label6.Text=proxy.Update(data);
}
```
清单 9-17. 调用`Update()` Web 方法

该代码与前面讨论的`insert`操作几乎相同。唯一的区别是它从下拉列表（而不是文本框）中获取`EmployeeID`（因为正在修改现有员工）。并且在分配了`Employee`对象的所有属性后，调用代理上的`Update()`方法。

删除员工很简单。您只需从下拉列表中选择一个`EmployeeID`，然后单击“删除”按钮。删除员工的代码如清单 9-18 所示。

```
private void button3_Click(object sender, EventArgs e)
{
    EmployeeManagerSoapClient proxy = new EmployeeManagerSoapClient();
    int id = (int)comboBox1.SelectedItem;
    label6.Text = proxy.Delete(id);
}
```
清单 9-18. 调用`Delete()` Web 方法

该代码简单地通过传递要删除的`EmployeeID`来调用代理上的`Delete()`方法。

至此，客户端应用程序完成。运行应用程序并测试 CRUD 操作是否按预期工作。为了更好地理解执行流程，您可以在各种事件处理程序以及 Web 方法中设置断点。

## 理解 SOAP

在上一节中，您了解到 SOAP 是一种基于 XML 的轻量级协议，是 Web 服务基础设施的构建块之一。您还了解了 Web 服务请求和响应是如何以 SOAP 格式编码的。现在是时候更详细地探究 SOAP 内部了。请查看清单 9-19。

```
POST /WebServiceDemos/Service.asmx HTTP/1.1
Host: localhost
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/HelloWorld"
```
清单 9-19. SOAP 请求

你可能已经猜到，清单 9-20 展示了一个 SOAP 请求。如果仔细观察这个标记，你会发现请求由信封（`<soap:Envelope>`）和正文（`<soap:Body>`）组成。实际上，一个 SOAP 请求或响应可以包含四个可能的部分。表 9-1 描述了这些部分。

**表 9-1. SOAP 消息的组成部分**

| 部分 | 描述 |
| --- | --- |
| 信封 | 包裹 SOAP 请求或响应。它是 SOAP 消息的根元素，由`<soap:Envelope>`标记标签表示。所有 SOAP 消息都必须有一个信封。 |
| 头部 | SOAP 消息的可选部分。用于在 Web 服务及其客户端之间传递任意数据。例如，可以使用它们向 Web 服务传递身份验证信息。SOAP 头部由`<soap:Header>`标记标签表示。 |
| 正文 | SOAP 消息的必需部分。它包含 XML 格式的实际请求或响应数据。SOAP 正文由`<soap:Body>`标记标签表示。 |
| 错误 | SOAP 消息的可选部分。当 Web 服务中出现运行时异常时，它就会出现。异常详情包含在`<soap:Fault>`标签中，并发送回客户端应用程序。 |

## 使用 SOAP 头部

在本节中，你将修改`EmployeeManager` Web 服务和客户端应用程序以使用 SOAP 头部。假设为了成功调用`EmployeeManager` Web 服务，客户端需要向 Web 服务发送一个密钥。每次调用 Web 方法时，Web 服务都需要检查是否存在有效的密钥。

现在的问题是——如何将密钥从客户端传递到服务？一种选择是将其包含在所有 Web 方法的签名中。但这会使 Web 方法复杂化，并使未来的更改变得困难。更好的替代方案是通过自定义 SOAP 头部传递密钥。Web 服务将根据此 SOAP 头部对调用进行身份验证，并且仅在密钥验证通过后才返回请求的数据。

要开始修改，在`Services`文件夹中添加一个名为`EmployeeManagerHeader`的类（如果你愿意，也可以将其放在任何其他文件夹中）。此类封装了密钥，并且只包含一个属性：`ClientKey`。清单 9-20 展示了完整的`User`类。

```
public class EmployeeManagerHeader:SoapHeader
{
    public string ClientKey { get; set; }
}
```
清单 9-20. 创建一个继承自`SoapHeader`类的类

请注意，`EmployeeManagerHeader`类继承自`SoapHeader`基类，该基类位于`System.Web.Services.Protocols`命名空间中，并表示一个基本的 SOAP 头部。所有自定义 SOAP 头部类都必须直接或间接继承自`SoapHeader`类。在创建`User`类之前，请确保已导入`System.Web.Services.Protocols`命名空间。

`User`类仅包含一个字符串属性——`ClientKey`。创建`EmployeeManagerHeader`类后，修改`EmployeeManager` Web 服务，如清单 9-21 所示。

```
public class EmployeeManager : System.Web.Services.WebService
{
    public EmployeeManagerHeader Header;
    [WebMethod]
    [SoapHeader("Header", Direction = SoapHeaderDirection.In)]
    public List<Employee> SelectAll()
    {
        if (Header==null)
        {
            throw new SoapHeaderException("SOAP header was not found!", SoapException.ClientFaultCode);
        }
        if(Header.ClientKey != "KEY001")
        {
            throw new SoapException("Invalid client key!", SoapException.ClientFaultCode);
        }
        using (Northwind db = new Northwind())
        {
            return db.Employees.OrderBy(e => e.EmployeeID).ToList();
        }
    }
    ....
    ....,
}
```
清单 9-21. 使用 SOAP 头部

仔细检查 Web 服务类。在顶部，它声明了一个`EmployeeManagerHeader`类型的变量。`SelectAll()` Web 方法现在附加了一个名为`[SoapHeader]`的额外属性。这就是指定 SOAP 头部信息的方式。

`[SoapHeader]`属性指定了一个参数和一个属性。第一个参数指定了我们想要使用的 SOAP 头部成员的名称。在我们的示例中，`EmployeeManagerHeader`变量的名称是`Header`，因此这就是我们传递给 Web 方法的内容。此成员必须在 Web 服务类中公开可用。`Direction`属性指示`SoapHeader`的方向，并且是`SoapHeaderDirection`枚举类型。`SoapHeaderDirection`枚举的可能值如下：

**SOAP 头部方向**

*   `In`：`In`方向表示 SOAP 头部从客户端传递到 Web 服务。
*   `Out`：`Out`方向表示 SOAP 头部从 Web 服务传递到客户端。
*   `InOut`：`InOut`方向表示 SOAP 头部在 Web 服务及其客户端之间双向传递。
*   `Fault`：`Fault`方向表示当 Web 方法抛出异常时，将 SOAP 头部发送给客户端。

在`SelectAll()` Web 方法内部，我们检查 SOAP 头部是否为空。如果为空，则表示未发送客户端密钥，因此代码会引发`SoapHeaderException`。`SoapHeaderException`类用于表示 SOAP 头部中的错误。`SoapHeaderException`构造函数的第一个参数是错误消息，第二个参数是客户端调用的 SOAP 错误代码。

然后，代码检查 SOAP 头部的`ClientKey`属性。如果客户端密钥不正确，则会引发`SoapException`。`SoapException`类用于表示 SOAP 请求处理过程中的错误。`SoapException`的构造函数接受与`SoapHeaderException`类相同的两个参数。

注意：为简单起见，代码对客户端密钥使用了硬编码的字符串值。在更实际的情况下，你会根据某个数据存储来检查密钥。并且出于安全原因，密钥可能会被加密。此外，这里我们将`[SoapHeader]`属性添加到了`SelectAll()` Web 方法。对`EmployeeManager` Web 服务的所有其他 Web 方法重复相同的过程。

要成功使用刚刚修改的`EmployeeManager` Web 服务，你还需要修改客户端应用程序。清单 9-22 展示了如何从客户端应用程序传递`SelectAll()` Web 方法所需的 SOAP 头部。

```csharp
private void Form2_Load(object sender, EventArgs e)
{
EmployeeManagerSoapClient proxy = new EmployeeManagerSoapClient();
EmployeeManagerHeader header = new EmployeeManagerHeader();
header.ClientKey = "KEY001";
try
{
Employee[] data = proxy.SelectAll(header);
foreach (Employee emp in data)
{
comboBox1.Items.Add(emp.EmployeeID);
}
}
catch(Exception ex)
{
MessageBox.Show(ex.Message);
}
}
// Listing 9-22. Passing a SOAP Header from the Client Application
```

在编写此代码之前，请确保通过右键单击代理并选择“更新服务引用”选项来更新代理。这是必需的，因为我们现在已将 Web 服务更改为使用 SOAP 头部。并且代理应该知道这些详细信息。

请注意以粗体标记的代码。第一行粗体代码创建了一个`EmployeeManagerHeader`对象并设置了其`ClientKey`属性。此类在代理生成期间在客户端创建，并放置在与代理相同的命名空间中。

第二行以粗体字母调用代理上的`SelectAll()`方法。这次，SOAP 头对象——`header`——作为方法参数传递。这样，`SelectAll()` Web 方法将从客户端接收它。虽然这里我们只讨论`SelectAll()`方法，但你应该修改客户端应用程序中的所有其他事件处理程序以使用 SOAP 头。

要测试客户端应用程序，请运行它并检查 CRUD 操作是否能够像以前一样执行。现在，停止应用程序并显式地将`EmployeeManagerHeader`对象设置为`null`。然后再次运行应用程序。你应该会看到一个消息框，如图 9-21 所示，该消息框通知你有关`SoapHeaderException`的信息。

![A160895_2_En_9_Fig21_HTML.jpg](img/A160895_2_En_9_Fig21_HTML.jpg)
图 9-21. 捕获 SoapHeaderException

停止应用程序并恢复将标头设置为 null 的代码。将`ClientKey`属性设置为某个无效键。再次运行应用程序。这次，消息框（见图 9-22）应通知你正在抛出的`SoapException`。

![A160895_2_En_9_Fig22_HTML.jpg](img/A160895_2_En_9_Fig22_HTML.jpg)
图 9-22. 捕获 SoapException

注意：在我们刚刚讨论的示例中，假设你正在使用服务引用。如果你改用 Web 引用，则 SOAP 头的传递方式略有不同。我们在此不讨论这些差异，但你可以借助 Visual Studio IntelliSense 轻松解决。

## 自定义 XML 序列化

在上一章中提到，Web 服务使用`XmlSerializer`来序列化 Web 服务通信中涉及的 XML 数据。这也意味着你可以使用诸如`[XmlRoot]`和`[XmlElement]`之类的属性来自定义序列化结果。虽然我们不会深入探讨此自定义过程的细节，但一个简单的示例将让你有所了解。

考虑清单 9-23 中所示的`Employee`类。

```csharp
[XmlRoot(ElementName ="EmployeeRoot")]
public partial class Employee
{
[XmlElement(ElementName ="EmpCode")]
public int EmployeeID { get; set; }
[XmlElement(ElementName = "LName")]
public string LastName { get; set; }
[XmlElement(ElementName = "FName")]
public string FirstName { get; set; }
[XmlIgnore]
public string HomePhone { get; set; }
[XmlElement(ElementName = "Remarks")]
public string Notes { get; set; }
}
// Listing 9-23. 在 Web 服务中自定义 XML 序列化
```

这是同一个`Employee`类，但这次添加了诸如`[XmlRoot]`和`[XmlElement]`之类的属性来自定义 XML 元素名称。`HomePhone`属性使用`[XmlIgnore]`进行修饰，以便在序列化过程中忽略它。

如果你使用帮助页面调用`SelectByID()` Web 方法，你应该会看到类似于图 9-23 的内容。

![A160895_2_En_9_Fig23_HTML.jpg](img/A160895_2_En_9_Fig23_HTML.jpg)
图 9-23. 自定义用于序列化的元素名称

如你所见，序列化后的`Employee`对象现在使用的元素名称如`<EmployeeRoot>`、`<FName>`、`<LName>`和`<Remarks>`。没有`HomePhone`条目，因为我们使用`[XmlIgnore]`忽略了它。

## 理解 WSDL 文档

在本章开发第一个 Web 服务时，你了解到 WSDL 是一种 XML 词汇表，它根据公开的 Web 方法、其参数、数据类型和返回值来描述 Web 服务。虽然你很少会自己修改或构造 WSDL（至少在使用 Visual Studio 时），但理解 WSDL 文档的内部结构是有帮助的。这样，你对 Web 服务元数据的理解将会拓宽。在学习 Windows Communication Foundation 服务（在第 12 章中介绍）时，你也会发现 WSDL 知识很有用。

让我们看看本章最初创建的简单 Hello World Web 服务的 WSDL。我们将仅将此 Web 服务用作示例。以下讨论适用于任何其他 WSDL 文档。前面提到的`EmployeeManager` Web 服务的 WSDL，在浏览器中显示，如图 9-24 所示。

![A160895_2_En_9_Fig24_HTML.jpg](img/A160895_2_En_9_Fig24_HTML.jpg)
图 9-24. EmployeeManager Web 服务的 WSDL

如果你观察此 WSDL 标记，可以识别出文档的六个主要部分。这六个部分是任何 WSDL 文档的核心元素，并列于表 9-2 中。

表 9-2. WSDL 的组成部分

| 部分 | 描述 |
| :--- | :--- |
| `types` | `<wsdl:types>`元素包含 Web 服务中的所有类型定义。 |
| `message` | 在 Web 服务及其客户端之间传输的 XML 数据。`<wsdl:message>`元素表示此消息。 |

| `portType` | `<wsdl:portType>`部分定义了 Web 服务公开的一组操作（Web 方法）。你可以将其视为包含一系列`<wsdl:operation>`元素的接口。 |

| `binding` | `portType`使用的协议和格式。它由`<wsdl:binding>`标记表示。 |

| `port` | Web 服务通信的端点。它由`<wsdl:port>`标记表示。 |

| `service` | 一个或多个端口的集合。它由`<wsdl:service>`标记表示。 |

让我们更详细地了解每个部分。

### 消息

你之前了解到，Web 服务通信基于请求和响应模型工作。Web 服务请求和响应都由 SOAP 数据组成。此 SOAP 数据称为 SOAP 消息。每个 Web 方法都有一个表示对该 Web 方法请求的消息和一个表示来自该 Web 方法响应的消息。因此，我们的`SelectAll()` Web 方法将有两个消息：

*   请求消息的名称形式为`XXXXSoapIn`，其中`XXXX`是 Web 方法的名称。

*   类似地，响应消息的名称形式为`XXXXSoapOut`，其中`XXXX`是 Web 方法的名称。

WSDL 消息元素提供了 Web 服务公开的所有消息的合并列表。此列表提供的消息名称在 WSDL 文档的其他任何地方使用。

### 类型定义

Web 服务中的每条消息都有特定的结构或架构。此架构由 WSDL 文档的`types`元素指定。如果你观察前面提到的 WSDL 中的 types 部分，你会发现它为所有消息指定了一个架构。你还会注意到参数和返回值的数据类型在此处指定。此架构与你之前章节中学到的 XSD 架构非常匹配。

### 端口类型

一个 Web 服务由一个或多个操作组成。简单来说，操作类似于函数或方法。每个操作都有一个输入消息（请求）和一个输出消息（响应）。Web 服务的所有操作都列在`portType`部分下。端口名称的形式为`XXXXSoap`，其中`XXXX`是 Web 服务类的名称。`EmployeeManager` Web 服务有五个操作。每个操作由两条消息组成——输入消息和输出消息。请记住，消息是在 message 部分定义的。

### 绑定

绑定指定每个端口类型的消息格式和协议。例如，在我们的 Web 服务中，为`EmployeeManagerSoap`端口类型定义了一个绑定。绑定和端口类型之间的链接是`<wsdl:binding>`元素的`type`属性。绑定名称的形式为`XXXXSoap`，其中`XXXX`是 Web 服务类的名称。

### 服务